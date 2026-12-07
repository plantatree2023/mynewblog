---
weight: 4
title: "Envoy 开发者指南（八）：集群、负载均衡与健康检查"
date: 2026-12-07T08:24:00+08:00
lastmod: 2026-12-07T08:24:00+08:00
draft: false
author: "种树者"
description: "Envoy 的 ClusterManager 与线程局部集群、集群类型、PrioritySet 与 HostSet、优先级与 locality、负载均衡策略扩展、主动健康检查、异常检测与熔断"
images: []

tags: ["Envoy", "Envoy 源码"]
categories: ["云原生"]

lightgallery: true
---

router 决定了"发给哪个集群"，接下来的问题是"发给集群里的哪个 host"、"哪些 host 是健康的"、"上游扛不住时怎么办"。这一篇讲 Envoy 的上游管理：ClusterManager、集群类型、host 的组织方式、负载均衡、健康检查、异常检测和熔断。

<!--more-->

## ClusterManager：主线程与 worker 两份视图

集群管理的核心是 `ClusterManagerImpl`（`source/common/upstream/cluster_manager_impl.{h,cc}`）。按（一）讲的线程模型，它分成两层：

- **主线程**：`ClusterManagerImpl` 持有每个集群的主副本（`Cluster` 对象），负责集群的创建、更新、删除，以及 DNS 解析、EDS 更新、健康检查等。
- **每个 worker**：`ThreadLocalClusterManagerImpl` 持有该 worker 的集群视图，每个集群一个 `ClusterEntry`（实现 `ThreadLocalCluster` 接口），里面有该 worker 的 host 副本、负载均衡器实例和连接池。

{{< mermaid >}}
graph TB
    subgraph Main[主线程]
        CMI[ClusterManagerImpl]
        CL[Cluster 主副本<br/>PrioritySet]
        HC[健康检查器]
        OD[异常检测器]
        CMI --> CL
        CL --- HC
        CL --- OD
    end
    subgraph Worker[每个 worker]
        TLCM[ThreadLocalClusterManagerImpl]
        CE[ClusterEntry<br/>ThreadLocalCluster]
        PS[worker 的 PrioritySet 副本]
        LB[LoadBalancer 实例]
        POOLS[连接池们]
        TLCM --> CE
        CE --> PS
        CE --> LB
        CE --> POOLS
    end
    CL -- "host 变更 post 到每个 worker" --> CE
{{< /mermaid >}}

filter 或 network filter 使用集群的标准方式：

```cpp
auto& cm = context.serverFactoryContext().clusterManager();
// 在 worker 上调用，拿到本 worker 的视图。集群不存在返回 nullptr。
Upstream::ThreadLocalCluster* cluster = cm.getThreadLocalCluster("my_cluster");
if (cluster == nullptr) {
  // 集群不存在：可能还没下发，也可能被删除了
}
```

**不要缓存 `ThreadLocalCluster*`**。集群可能随时被 CDS 删除或更新，指针随之失效。每次使用时重新获取；或者用 `ClusterUpdateCallbacks`（`addThreadLocalClusterUpdateCallbacks`）监听集群的增删。

集群的静态信息（名字、超时、熔断配置、协议选项、stats 等）在 `ClusterInfo` 里。它是不可变对象，所有 worker 共享，用 `cluster->info()` 拿到。

## 集群类型

| 类型 | 端点来源 | 说明 |
| - | - | - |
| `STATIC` | 配置里写死 | 最简单 |
| `STRICT_DNS` | 持续 DNS 解析 | 每个解析出的 IP 都是一个 host，DNS 结果变化时 host 跟着变 |
| `LOGICAL_DNS` | 持续 DNS 解析 | 只有一个逻辑 host，新连接用最新解析出的第一个 IP。适合大规模的外部服务（比如访问一个 CDN 域名），避免 host 频繁变化导致连接池抖动 |
| `EDS` | xDS 的 ClusterLoadAssignment | 服务网格最常用的类型 |
| `ORIGINAL_DST` | 连接的原始目的地址 | 透明代理，host 按需创建 |

除此之外，`cluster_type` 字段可以指定扩展集群类型（`source/extensions/clusters/`）：`aggregate`（把多个集群组合成一个，按顺序故障转移）、`dynamic_forward_proxy`（按请求的 host 动态解析和创建 host，做正向代理）、`redis`（Redis Cluster 拓扑发现），以及较新的 `dns`（统一了 strict 和 logical 两种 DNS 集群的配置）等。

实现自定义集群类型时，继承 `ClusterImplBase`（或者 `BaseDynamicClusterImpl`），工厂继承 `ConfigurableClusterFactoryBase`，在合适的时候调用 `priority_set_.updateHosts(...)` 更新 host，初始化完成后调用 `onPreInitComplete()`。

## Host 的组织：PrioritySet → HostSet → Host

```
PrioritySet
└── HostSet（priority 0）
│   ├── hosts()              全部 host
│   ├── healthyHosts()       健康的
│   ├── degradedHosts()      降级的
│   ├── excludedHosts()      被排除的（比如正在主动健康检查的首轮中）
│   ├── hostsPerLocality()   按 locality（region/zone/sub_zone）分组
│   └── localityWeights()
└── HostSet（priority 1）
└── ...
```

- **Host**（`HostImpl`）代表一个上游端点，有地址、权重、元数据、locality、健康标志、自己的 stats，以及异常检测器的状态。Host 对象在所有 worker 间**共享**（`HostSharedPtr`），所以它上面的状态（健康标志、stats）用的是原子变量。
- **HostSet** 是同一个优先级的 host 集合。
- **PrioritySet** 是所有优先级的集合，LB 在其上工作。

### 优先级

EDS 可以给端点分优先级（priority 0 最高）。正常情况下所有流量都去 priority 0；当 priority 0 的健康比例下降时，流量按比例溢出到 priority 1：

- 每个优先级的"健康度" = 健康 host 比例 × **超额配置因子**（`overprovisioning_factor`，默认 1.4）。所以 priority 0 有 72% 以上的 host 健康时（72% × 1.4 ≈ 100%），依然承接全部流量。
- 健康度不足 100% 的部分溢出到下一个优先级。

这是实现"同机房优先、跨机房兜底"的标准方式。

### Locality

同一个优先级内，host 按 locality 分组。两种 locality 相关的负载分配：

- **Locality weighted LB**：EDS 给每个 locality 一个权重，先按权重选 locality，再在 locality 内选 host。
- **Zone aware routing**：根据本地 Envoy 所在 zone 和上游各 zone 的 host 数量，尽量把流量留在同 zone，同时保证上游各 zone 不被打爆。需要配置本地集群（`local_cluster_name`）。

### Panic threshold

如果一个优先级里健康 host 的比例低于 **panic threshold**（默认 50%），LB 会进入 panic 模式：**忽略健康状态，在所有 host 中负载均衡**。理由是：健康检查本身可能有问题，或者剩下的少数健康 host 承担全部流量会被打垮，不如把流量分摊到所有 host 上。

这是一个经常让人意外的行为：明明健康检查失败了一半以上的 host，流量还是被发了过去。`cluster.<name>.lb_healthy_panic` 计数器能看到它是否发生。

## 负载均衡

### 线程模型

LB 也遵循"主线程构建、worker 使用"的模式：

- `ThreadAwareLoadBalancer` 在主线程上创建，负责构建共享的数据结构（比如一致性哈希环），并提供一个 `LoadBalancerFactory`。
- 每个 worker 用这个 factory 创建自己的 `LoadBalancer` 实例。
- host 变化时，主线程重建共享数据结构，worker 重新创建 LB 实例（或增量更新）。

所以有状态的算法（round robin 的游标、least request 的随机数）都是**每个 worker 各自独立**的。比如 round robin，每个 worker 各自轮询，整体上近似均匀，但不是严格的全局轮询。

### 内置策略

负载均衡策略现在以扩展的形式实现（`source/extensions/load_balancing_policies/`），通过集群的 `load_balancing_policy` 字段配置（老的 `lb_policy` 枚举字段仍然支持）：

| 策略 | 说明 |
| - | - |
| `round_robin` | 加权轮询（权重不同时用 EDF 调度器） |
| `least_request` | 默认"两次随机选择"（P2C，`choice_count` 默认 2）选活跃请求少的那个；权重不同时按权重和活跃请求数综合计算 |
| `random` | 随机 |
| `ring_hash` | 一致性哈希（Ketama），按路由的 `hash_policy` 计算 hash |
| `maglev` | Maglev 一致性哈希，查找表大小默认 65537，比 ring hash 更均匀、查找更快，但 host 变化时的扰动略大 |
| `client_side_weighted_round_robin` | 根据上游在响应里上报的负载（ORCA）动态调整权重 |
| `wrr_locality` | 先按 locality 加权，再在 locality 内用子策略 |
| `subset` | 按 host 元数据把 host 分成子集，请求按路由的 `metadata_match` 选子集，子集内再负载均衡 |
| `override_host` | 按请求里指定的 host 地址直接选择（比如有状态会话） |
| `cluster_provided` | 由集群类型自己提供 LB（比如 `original_dst`、`dynamic_forward_proxy`） |

还有一个通用的**慢启动**（`slow_start_config`）：新加入的 host 的权重在一段时间内逐渐增加，避免冷启动的服务一上来就被打满。round robin 和 least request 支持它。

### LoadBalancerContext

LB 选 host 时，router 会传入一个 `LoadBalancerContext`，提供：

- `computeHashKey()`：一致性哈希的 key，由路由的 `hash_policy` 算出。
- `metadataMatchCriteria()`：subset LB 用的元数据条件。
- `shouldSelectAnotherHost()`：重试时的 host 谓词（比如避开上次失败的 host）。
- `overrideHostToSelect()`：指定要选的 host。
- `downstreamConnection()`、`downstreamHeaders()` 等。

自己写 LB 扩展时，实现 `TypedLoadBalancerFactory`：`loadConfig()` 解析配置，`create()` 返回 `ThreadAwareLoadBalancer`。

## 主动健康检查

主动健康检查（`source/common/upstream/health_checker_impl.cc`、`source/extensions/health_checkers/`）：

- **运行在主线程**。主线程按 `interval` 定期给每个 host 发探测请求（HTTP、TCP、gRPC 健康检查协议，或者自定义扩展如 Redis、Thrift）。
- 连续 `unhealthy_threshold` 次失败标记为不健康，连续 `healthy_threshold` 次成功恢复健康。
- 结果写到 host 的健康标志上，并触发集群的 host 更新回调，post 到所有 worker，worker 更新自己的 `healthyHosts()`。
- **每个 Envoy 都会对每个 host 做健康检查**。一千个 Envoy 实例、一千个上游 host，就是一百万个健康检查。大规模部署时要注意健康检查的开销，可以用 `interval_jitter`、`no_traffic_interval`（没有流量时降低频率），或者依赖 EDS 下发的健康状态（`health_status` 字段），由控制面集中做健康检查。
- `healthy_edge_interval`、`unhealthy_edge_interval` 控制状态刚变化时的检查频率。

EDS 的健康状态和主动健康检查同时存在时，两者要都认为健康才算健康。

## 异常检测（被动健康检查）

异常检测（outlier detection，`source/common/upstream/outlier_detection_impl.cc`）根据**真实流量**的结果判断 host 是否异常：

- **连续 5xx**（`consecutive_5xx`，默认 5 次）
- **连续网关错误**（502/503/504，`consecutive_gateway_failure`）
- **连续本地错误**（连接失败、超时，需要开启 `split_external_local_origin_errors`）
- **成功率**：host 的成功率显著低于集群平均水平（基于标准差）
- **失败百分比**：host 的失败率超过固定阈值

被判定异常的 host 被**驱逐**（eject）一段时间，驱逐时间 = `base_ejection_time`（默认 30 秒）× 被驱逐的次数（上限 `max_ejection_time`）。同时被驱逐的 host 不超过 `max_ejection_percent`（默认 10%）。

线程模型上：worker 在请求结束时调用 `host->outlierDetector().putResult(...)`，更新 host 上的原子计数器；达到阈值时，把事件 post 到主线程，由主线程上的 `DetectorImpl` 做驱逐决策，再像健康检查一样把结果同步到所有 worker。

## 熔断（Circuit breaking）

熔断限制的是**对一个集群的并发量**，防止故障扩散：

| 阈值 | 默认 | 含义 |
| - | - | - |
| `max_connections` | 1024 | 到集群所有 host 的最大连接数 |
| `max_pending_requests` | 1024 | 等待连接池分配连接的最大请求数 |
| `max_requests` | 1024 | 最大并发请求数（主要对 HTTP/2 有意义） |
| `max_retries` | 3 | 最大并发重试数 |
| `max_connection_pools` | 不限 | 最大连接池数 |

几个要点：

- 阈值是**按优先级**（`DEFAULT` 和 `HIGH` 两个路由优先级）分别配置的。
- 计数是**集群级、跨 worker 共享**的（原子变量），不是每个 worker 一份。
- 触发熔断时，请求立即失败返回 503，response flag 是 `UO`，`cluster.<name>.upstream_rq_pending_overflow` 等计数器增加。
- 默认值 1024 对高并发服务来说可能太小。一个经典问题是"压测时 Envoy 莫名返回 503"，原因就是熔断的默认阈值。
- `max_connections` 也可以按 host 设置（`per_host_thresholds`）。

## 写上游相关代码时的注意事项

1. **不要缓存 `ThreadLocalCluster*`**，每次用的时候重新拿。
2. **`HostSharedPtr` 可以持有**，host 被删除后对象依然有效，只是不会再被 LB 选中。但不要长期持有大量 host 指针，它们会让已删除的 host 无法释放。
3. **host 的元数据是不可变的**。EDS 更新元数据时，会创建一个新的 host 对象（或更新它的元数据指针），读取时要在每次请求时从 host 读，不要缓存。
4. **不要在 worker 上直接修改 `PrioritySet`**，只有主线程能更新 host。
5. 选 host 的逻辑如果需要额外信息，优先通过 `LoadBalancerContext` 传递，而不是去改 router。

## 小结

- ClusterManager 主线程持有主副本，每个 worker 有自己的 `ThreadLocalCluster`，host 变化通过 post 同步。
- host 按 PrioritySet → HostSet（优先级）→ locality 组织。优先级之间按健康度溢出，超额配置因子默认 1.4；健康比例低于 50% 进入 panic 模式。
- LB 是线程感知的：共享结构在主线程构建，每个 worker 有自己的 LB 实例，round robin 是每个 worker 各自轮询。
- 主动健康检查在主线程运行；异常检测基于真实流量，驱逐决策在主线程做。
- 熔断计数是集群级的，默认阈值 1024 经常需要调大。

## 参考资料

- [Cluster manager（官方文档）](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/cluster_manager)
- [Load balancing](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/load_balancing)
- [Health checking](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/health_checking)
- [Outlier detection](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/outlier)
- [Circuit breaking](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/circuit_breaking)
- 源码：`envoy/upstream/upstream.h`、`envoy/upstream/load_balancer.h`、`source/common/upstream/cluster_manager_impl.cc`、`source/extensions/load_balancing_policies/`

上一篇：[Envoy 开发者指南（七）：路由与 Router Filter]({{< relref "envoy-dev-07-router" >}})
下一篇：[Envoy 开发者指南（九）：连接池]({{< relref "envoy-dev-09-conn-pool" >}})
