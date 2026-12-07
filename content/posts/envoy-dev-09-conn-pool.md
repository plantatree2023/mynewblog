---
weight: 4
title: "Envoy 开发者指南（九）：连接池"
date: 2026-12-07T08:27:00+08:00
lastmod: 2026-12-07T08:27:00+08:00
draft: false
author: "种树者"
description: "Envoy 上游连接池按 worker、host、优先级和 hash key 的组织方式，ConnPoolImplBase 与 ActiveClient 状态机，HTTP/1、HTTP/2、HTTP/3 与 ALPN 自动协商、preconnect、连接回收，以及线上常见的连接池问题"
images: []

tags: ["Envoy", "Envoy 源码"]
categories: ["云原生"]

lightgallery: true
---

上一篇讲到 LB 选出了一个 host，接下来 router 要拿一条到这个 host 的连接来发请求。连接池决定了：复用哪条连接、什么时候新建连接、什么时候关闭连接。它直接影响延迟、上游连接数和很多"莫名其妙的 503"。这一篇讲连接池的组织方式和实现。

<!--more-->

## 连接池是按什么组织的

先回答一个常见问题："Envoy 到某个上游 host 一共会建几个连接池？"

连接池存在 worker 的 `ThreadLocalClusterManagerImpl` 里（`host_http_conn_pool_map_` 和 `host_tcp_conn_pool_map_`），组织方式是：

```
每个 worker
└── 每个 host（HostConstSharedPtr）
    └── ConnPoolsContainer
        └── 按优先级（DEFAULT / HIGH）
            └── 按 hash key
                └── 一个连接池实例
```

**hash key** 是一个字节数组，由以下内容拼接而成（`ClusterEntry::httpConnPoolImpl` 里计算）：

1. 上游协议列表（HTTP/1、HTTP/2、HTTP/3）。
2. 上游 socket 选项：继承自下游连接的 socket 选项，以及 filter 通过 `addUpstreamSocketOptions()` 加的选项。
3. 上游 transport socket 选项：比如按请求设置的 SNI（`auto_sni`）、SAN 校验、ALPN 覆盖，以及**被标记为共享给上游的 filter state**。
4. 如果集群开启了 `connection_pool_per_downstream_connection`，再加上下游连接的 ID。

**hash key 不同，就是不同的连接池，连接不能复用。** 这一点对理解连接数非常关键：

- 开启了 `auto_sni`，访问同一个 host 的请求如果 `:authority` 各不相同，每个 SNI 一个连接池。
- 某个 filter 把一个请求级的对象标记为"共享给上游"（`StreamSharingMayImpactPooling::SharedWithUpstreamConnection`），如果每个请求的值都不同，那几乎每个请求都要新建连接。
- 上游连接数 ≈ worker 数 × host 数 × hash key 的种类数 × 每个池里的连接数。

连接池在变空闲后会被回收：池上注册了 idle callback，池里没有连接和请求时，cluster manager 把它删掉。

## 连接池接口

HTTP 连接池接口（`envoy/http/conn_pool.h`）：

```cpp
class Instance : public Envoy::ConnectionPool::Instance, public Event::DeferredDeletable {
public:
  // 申请一个 stream。可能立即回调 onPoolReady，也可能返回一个可取消的句柄稍后回调。
  virtual Cancellable* newStream(Http::ResponseDecoder& response_decoder, Callbacks& callbacks,
                                 const Instance::StreamOptions& options) PURE;
  virtual bool hasActiveConnections() const PURE;
  // 继承的：drainConnections(DrainBehavior)、addIdleCallback()、maybePreconnect() 等
};

class Callbacks {
  virtual void onPoolFailure(PoolFailureReason reason, absl::string_view transport_failure_reason,
                             Upstream::HostDescriptionConstSharedPtr host) PURE;
  virtual void onPoolReady(RequestEncoder& encoder, Upstream::HostDescriptionConstSharedPtr host,
                           StreamInfo::StreamInfo& info, std::optional<Http::Protocol> protocol) PURE;
};
```

使用模式和其他异步操作一样："发起 + 回调 + 可取消"：

- `newStream()` 返回非空的 `Cancellable*` 表示请求在排队，之后会回调；返回 `nullptr` 表示**已经同步回调过了**（成功或失败）。
- 调用方销毁前（比如下游断开），必须对未完成的 `Cancellable` 调用 `cancel()`。
- 失败原因 `PoolFailureReason`：`Overflow`（熔断）、`LocalConnectionFailure`、`RemoteConnectionFailure`、`Timeout`（连接超时，集群的 `connect_timeout` 默认 5 秒）。

TCP 连接池（`envoy/tcp/conn_pool.h`）结构类似，`onPoolReady` 返回的是一个 `ConnectionData`，调用方拿到整条连接的独占使用权，用完后交还或关闭。

## ConnPoolImplBase 与 ActiveClient

所有连接池共用一个基类 `Envoy::ConnectionPool::ConnPoolImplBase`（`source/common/conn_pool/conn_pool_base.{h,cc}`），HTTP 连接池在其上再加一层 `Http::HttpConnPoolImplBase`（`source/common/http/conn_pool_base.cc`），各协议的实现在 `http1/conn_pool.cc`、`http2/conn_pool.cc`、`http3/conn_pool.cc`。

基类维护：

- **pending streams**：在等连接的请求队列。
- **ActiveClient 列表**：每个 `ActiveClient` 是一条上游连接（包装了 `CodecClient`），按状态分在不同的列表里。

`ActiveClient` 的状态机：

{{< mermaid >}}
stateDiagram-v2
    [*] --> Connecting
    Connecting --> ReadyForEarlyData: 支持 0-RTT 时
    Connecting --> Ready: 连接建立
    ReadyForEarlyData --> Ready: 握手完成
    Ready --> Busy: 达到并发 stream 上限
    Busy --> Ready: 有 stream 结束
    Ready --> Draining: 达到最大请求数/存活时间，或被 drain
    Busy --> Draining
    Draining --> Closed: 所有 stream 结束
    Connecting --> Closed: 连接失败或超时
    Ready --> Closed: 远端关闭或空闲超时
    Closed --> [*]
{{< /mermaid >}}

- `Connecting`：TCP 连接或 TLS 握手中。
- `ReadyForEarlyData`：QUIC 0-RTT 时，握手完成前就可以发送幂等请求。
- `Ready`：可以分配新 stream。
- `Busy`：并发 stream 数达到上限，不能再分配。
- `Draining`：不再分配新 stream，等现有 stream 结束后关闭。
- `Closed`：已关闭，等待 deferred delete。

`newStream()` 的逻辑大致是：有 `Ready` 的连接就直接在上面开 stream（`attachStreamToClient`）；没有的话把请求放进 pending 队列，并判断是否需要新建连接（`tryCreateNewConnection`）；连接建立后（`onUpstreamReady`）从 pending 队列里取请求分配上去。

### 每个协议的 stream 容量

| 协议 | 每条连接的并发 stream |
| - | - |
| HTTP/1.1 | 1。一条连接同一时间只处理一个请求，Envoy 不做 pipelining。并发 N 个请求就需要 N 条连接 |
| HTTP/2 | `min(集群配置的 max_concurrent_streams, 对端 SETTINGS 里的值)`。Envoy 这一侧的配置默认 1024 |
| HTTP/3 | 类似 HTTP/2，由 QUIC 的 stream 限制决定 |

另外每条连接还受 `max_requests_per_connection`（总请求数）和 `max_connection_duration`（存活时间）限制，到达后进入 `Draining`。

### 新建连接的时机

不是每个 pending 请求都会触发新建连接。基类会计算"已有连接加上正在建立的连接能承载多少 stream"，只有容量不足时才新建。对 HTTP/2，一条正在建立的连接就能承载很多 stream，所以并发请求突增时只会建很少的连接。

**preconnect** 可以让连接池提前建连接：

- `per_upstream_preconnect_ratio`：比如 1.5，表示连接容量保持在当前 stream 需求的 1.5 倍。适合 HTTP/1 这种一条连接一个请求的场景，减少请求等待建连的延迟。
- `predictive_preconnect_ratio`：在整个集群层面预测下一个会被选中的 host，提前给它建连接。

## 协议选择

集群用哪种协议连上游，由集群的 `typed_extension_protocol_options` 里的 `envoy.extensions.upstreams.http.v3.HttpProtocolOptions` 决定：

- `explicit_http_config`：固定用 HTTP/1、HTTP/2 或 HTTP/3。
- `use_downstream_protocol_config`：和下游请求用同一种协议。这种情况下同一个 host 会同时有 HTTP/1 和 HTTP/2 两个连接池。
- `auto_config`：通过 TLS ALPN 自动协商 HTTP/1 或 HTTP/2，实现是 `HttpConnPoolImplMixed`：先建一条连接，根据协商结果决定这个池后续按哪种协议工作。如果同时配置了 HTTP/3 和 alternate protocols cache，则使用 `ConnectivityGrid`。

### ConnectivityGrid

`ConnectivityGrid`（`source/common/http/conn_pool_grid.cc`）是一个"连接池的连接池"：它内部有一个 HTTP/3 池和一个 TCP（HTTP/2 或 HTTP/1）池，新请求先尝试 HTTP/3，在一定时间内没有成功就同时尝试 TCP（类似 Happy Eyeballs），哪个先成功用哪个。它还会记住某个上游 HTTP/3 是否可用（`Http3StatusTracker`），HTTP/3 失败过一段时间内就不再尝试。

上游是否支持 HTTP/3 的信息来自响应的 `Alt-Svc` 头或 DNS 的 HTTPS 记录，存在 alternate protocols cache 里。

## 连接的回收

连接在这些情况下被关闭：

- 上游主动关闭（HTTP/1 响应带 `Connection: close`、HTTP/2 GOAWAY、TCP FIN）。
- 空闲超时：集群的 `common_http_protocol_options.idle_timeout`，默认 1 小时。
- 达到 `max_requests_per_connection` 或 `max_connection_duration`。
- host 被移除或者健康检查失败（可以配置 `close_connections_on_host_health_failure`）。
- 集群更新。
- 被 `drainConnections()` 主动 drain。

drain 有两种行为（`DrainBehavior`）：`DrainExistingConnections`（不再给现有连接分配新 stream，等它们空了关闭）和 `DrainAndDelete`（同时把池标记为待删除）。

## 线上常见的连接池问题

### 上游 keepalive 竞争导致的 503

现象：低频请求偶尔 503，response flag 是 `UC`（上游连接断开），`%UPSTREAM_TRANSPORT_FAILURE_REASON%` 为空。

原因：上游服务（比如 Nginx、Node.js）的 keepalive 超时比 Envoy 的上游空闲超时短。上游关闭空闲连接的同时，Envoy 恰好在这条连接上发出了新请求，请求发出去后连接就断了。

解决：

- 把集群的 `idle_timeout` 设得**比上游的 keepalive 超时短**，让 Envoy 先关连接。
- 对幂等请求配置 `retry_on: reset`（或包含它的 `5xx`），被断开的请求自动重试。

### 连接数爆炸

现象：到上游的连接数远超预期，上游报连接数过多。

排查方向：

- worker 数：每个 worker 有独立的连接池。
- HTTP/1 上游：并发请求数直接等于连接数，考虑上游改用 HTTP/2。
- hash key 种类：`auto_sni`、共享给上游的 filter state、`connection_pool_per_downstream_connection`。
- `use_downstream_protocol_config`：同一个 host 会有多个协议的池。

### 熔断导致的 503

现象：并发高时出现 503，response flag 是 `UO`。

原因：连接池在申请新连接或排队时会检查熔断阈值（`max_connections`、`max_pending_requests`、`max_requests`），默认都是 1024。超过时 `newStream` 直接以 `Overflow` 失败。

### HTTP/2 单连接瓶颈

HTTP/2 上游时，同一个 worker 到同一个 host 通常只有一条连接，所有请求复用它。如果上游单连接的处理能力有限（比如某些 gRPC 服务端每个连接只用一个线程），会出现吞吐瓶颈。可以调低 `max_concurrent_streams` 迫使 Envoy 建更多连接。

## 写代码时的注意事项

1. **永远处理 `newStream()` 同步回调的情况**：返回 `nullptr` 时回调已经发生过了。
2. **调用方销毁前要 `cancel()`**，否则回调会访问已销毁的对象。`cancel()` 有一个 `CancelPolicy` 参数，决定是否同时关闭为这个请求新建的连接。
3. **不要持有连接池指针**。连接池可能在空闲时被回收，每次从 `ThreadLocalCluster` 重新获取。
4. **影响连接复用的状态要放进 hash key**。如果你写了一个 transport socket 扩展或者 socket option，它会让连接有不同的属性，就必须实现 `hashKey()`，否则不同属性的请求会错误地复用同一条连接（这可能是安全问题，比如用错误的身份连接上游）。
5. **反过来，不要无谓地让 hash key 变得唯一**，否则连接无法复用。

## 小结

- 连接池按 worker × host × 优先级 × hash key 组织，hash key 包含协议、socket 选项、transport socket 选项和共享的 filter state。
- `ConnPoolImplBase` 管理 pending 队列和 `ActiveClient`，后者有 Connecting、Ready、Busy、Draining、Closed 等状态。
- HTTP/1 一条连接一个请求，HTTP/2 按 `max_concurrent_streams` 复用；`auto_config` 用 ALPN 协商，HTTP/3 通过 `ConnectivityGrid` 带 TCP 回退。
- 上游 keepalive 比 Envoy 空闲超时短，是低频 503 的经典原因。

## 参考资料

- [Connection pooling（官方文档）](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/connection_pooling)
- [Circuit breaking](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/circuit_breaking)
- 源码：`envoy/http/conn_pool.h`、`source/common/conn_pool/conn_pool_base.cc`、`source/common/http/conn_pool_base.cc`、`source/common/http/conn_pool_grid.cc`、`source/common/upstream/cluster_manager_impl.cc`

上一篇：[Envoy 开发者指南（八）：集群、负载均衡与健康检查]({{< relref "envoy-dev-08-cluster" >}})
下一篇：[Envoy 开发者指南（十）：xDS]({{< relref "envoy-dev-10-xds" >}})
