---
weight: 4
title: "Envoy 开发者指南（二）：启动与生命周期"
date: 2026-12-07T08:06:00+08:00
lastmod: 2026-12-07T08:06:00+08:00
draft: false
author: "种树者"
description: "Envoy 从 main() 到开始接收流量的完整启动顺序、Init Manager 与 warming、监听器更新与 drain、热重启，以及 Overload Manager"
images: []

tags: ["Envoy", "Envoy 源码"]
categories: ["云原生"]

lightgallery: true
---

这一篇讲 Envoy 进程和配置对象的"生老病死"：进程如何启动、什么时候才开始接流量、配置更新时新旧对象如何交接、进程如何优雅退出和热重启，以及过载时如何自保。这些逻辑大多在 `source/server/` 下，写普通 filter 时不常碰到，但一旦涉及"新配置何时生效""为什么 listener 一直不 ready"这类问题，就必须懂。

<!--more-->

## 启动顺序

入口是 `source/exe/main.cc`，它调用 `MainCommon`，后者解析命令行、创建 `Server::InstanceImpl`（基类 `InstanceBase`，在 `source/server/server.cc`）。从 `main()` 到 worker 开始接流量，大致是下面这些步骤：

{{< mermaid >}}
graph TD
    A[解析命令行 Options] --> B[加载 bootstrap 配置]
    B --> C[创建 stats store、runtime、admin、ThreadLocal]
    C --> D[创建 ClusterManager<br/>加载静态集群，primary 集群开始初始化]
    D --> E[创建 ListenerManager<br/>加载静态 listener，订阅 LDS]
    E --> F[进入主线程事件循环 run]
    F --> G[primary 集群初始化完成]
    G --> H[RTDS 就绪]
    H --> I[secondary 集群初始化（EDS）]
    I --> J[CDS 首次响应处理完成]
    J --> K[ClusterManager initialized<br/>init_manager.initialize]
    K --> L[所有 init target 就绪<br/>listener warming 完成、RDS 等就绪]
    L --> M[startWorkers：worker 开始 accept]
{{< /mermaid >}}

几个关键点：

1. **worker 是最后才启动的**。在所有初始配置就绪之前，Envoy 不接任何业务流量。这是为了避免"listener 已经在监听，但路由表还没到"导致请求被 404。代码在 `RunHelper` 里：等 cluster manager 初始化完，再初始化 server 的 init manager，等它的 watcher 回调后才 `startWorkers()`。
2. **admin 在最早期就可用**。启动卡住时，可以先访问 admin 的 `/server_info` 看 `state` 字段（`PRE_INITIALIZING`、`INITIALIZING`、`LIVE`），用 `/init_dump` 看还在等哪些 init target。
3. **集群分 primary 和 secondary 两个阶段初始化**。STATIC、STRICT_DNS 等不依赖 xDS 的集群是 primary；EDS 集群是 secondary，因为它们的端点要通过 xDS 拿，而 xDS 服务器本身通常是一个 primary 集群。primary 先完成，xDS 通道就可用了，再初始化 secondary。
4. **RTDS 夹在中间**。runtime 可能影响集群的初始化行为，所以 secondary 集群要等 RTDS（如果配置了）先就绪。

### 生命周期回调

扩展如果需要在某个阶段做事情，可以用 `ServerLifecycleNotifier` 注册回调（`context.serverFactoryContext().lifecycleNotifier()`），阶段有：

- `Startup`：主事件循环刚开始运行。
- `PostInit`：所有 init target 就绪、worker 即将启动。
- `ShutdownExit`：进程即将退出，可以用带 completion 的回调做异步收尾。

bootstrap 扩展（`envoy.bootstrap.*`）则有 `onServerInitialized()` 和 `onWorkerThreadInitialized()` 两个钩子，适合做进程级的初始化。

## Init Manager：等待异步依赖

### 问题

很多配置对象创建后不能立即使用，要等某个异步操作完成：

- listener 里的 HCM 用 RDS 拿路由表，要等第一次 RDS 响应。
- 集群用了 SDS 拿证书，要等证书到达。
- 某个 filter 的配置里引用了一个远程的 WASM 模块，要等下载完成。

如果不等，listener 一接流量就会因为没有路由、没有证书而失败。

### Init::Manager、Target、Watcher

Envoy 用 `Init::Manager`（`envoy/init/manager.h`，实现 `source/common/init/`）统一处理这类等待：

- **Target**：一个需要异步初始化的东西。它向 manager 注册自己，manager 初始化时调用它的 `initialize()`，它完成后调用 `ready()`。
- **Manager**：管理一组 target。`initialize(watcher)` 依次启动所有 target，等它们全部 ready 后通知 watcher。
- **Watcher**：等待 manager 完成的一方。

```cpp
// 在扩展里注册一个 init target
init_target_ = std::make_unique<Init::TargetImpl>("my_ext", [this]() {
  // manager 调用这里时开始异步工作
  startFetching();
});
context.initManager().add(*init_target_);

void onFetchDone() {
  init_target_->ready();   // 通知 manager：我好了
}
```

`TargetImpl` 和 `WatcherImpl` 内部用 `weak_ptr` 做了保护，target 或 manager 先销毁都不会出问题。

### 有哪些 init manager

**init manager 不止一个**，这一点很多人第一次读代码时会搞混：

| Init manager | 属于谁 | 等待什么 |
| - | - | - |
| Server 的 init manager | `InstanceBase::init_manager_` | 启动阶段创建的所有 listener 的 warming，以及启动阶段注册的其他 target。全部就绪后才启动 worker |
| Listener 的 init manager | 每个 `ListenerImpl` 一个 | 这个 listener 依赖的 RDS、SDS、ECDS 等。全部就绪后 listener 才从 warming 变成 active |
| 集群的 init | 集群自己的初始化流程 | EDS 首次响应、DNS 首次解析、健康检查首轮结果（可配） |

扩展拿到的 `context.initManager()`，在 listener 配置里就是那个 listener 的 init manager。所以**在 filter 配置里注册的 init target，会阻塞这个 listener 的 warming**。如果 target 永远不 ready，listener 就永远处于 warming 状态，在 `/listeners` 里看不到它的地址，在 `config_dump` 的 `dynamic_warming_listeners` 里才能看到。

这引出一个常见坑：init target 必须在**任何情况下**最终都调用 `ready()`，包括失败的时候。失败时可以用默认配置或者拒绝请求，但不能让 warming 永远挂着。很多 xDS 相关的 target 还会配一个 `initial_fetch_timeout`，超时后即使没拿到配置也放行。

## 监听器的更新与 drain

### Warming

通过 LDS 新增或修改一个 listener 时：

1. 主线程创建新的 `ListenerImpl`，放进 **warming** 列表，初始化它的 init manager（触发 RDS 订阅等）。
2. warming 完成后，新 listener 被加到每个 worker 上（通过 `post`）。
3. 如果是修改已有 listener，旧 listener 进入 **draining** 状态：不再接新连接，已有连接继续服务，并逐步被关闭。

### Filter chain 级别的增量更新

如果一个 listener 的更新只改了 filter chain（地址、socket 选项、listener filter 都没变），Envoy 会做 **filter chain 级别的更新**：只有被修改或删除的 filter chain 上的连接需要 drain，没变的 filter chain 上的连接不受影响。这对长连接业务（比如 gRPC 流）非常重要。

开发者要注意：filter chain 是按**内容**（protobuf 的 hash）判断有没有变化的。一个 filter chain 里任何一个字段变了，它下面的所有连接都会被 drain。

### Drain 的实现

Drain 由 `DrainManager` 和 `DrainDecision` 接口驱动：

- **listener 级别**的 drain 在 `--drain-time-s`（默认 600 秒）内完成。默认策略是 `gradual`：随着时间推移，`drainClose()` 返回 true 的概率从 0 逐渐升到 1，避免所有连接同时断开造成惊群。
- **HCM** 在处理每个请求的响应时检查 `drainClose()`：为 true 时，HTTP/1 加上 `Connection: close`，HTTP/2/3 发送 GOAWAY。
- **tcp_proxy** 等 L4 filter 在 drain 时不能主动打断字节流，只能等连接自然结束或者 drain 时间到期后被强制关闭。

写 network filter 时，如果你的协议有"优雅关闭"的概念（比如 Redis、Thrift），可以在合适的时机检查 `drainClose()` 主动关闭连接。

## 热重启（Hot Restart）

Envoy 支持在不丢连接的情况下替换二进制或者重新加载完整配置，这就是热重启。流程是：

1. 外部启动新进程，带上 `--restart-epoch N+1`（`restarter/hot-restarter.py` 是官方提供的包装脚本）。
2. 新老进程通过 Unix domain socket 通信。新进程初始化时，向老进程**按地址和 worker 下标请求 listen socket**，老进程把 fd 发过来，新进程直接复用。所以监听地址不会出现空窗期，也不会有端口冲突。
3. 新进程启动 worker 后，通知老进程开始 drain：老进程停止 accept，现有连接进入 drain 流程。
4. 在 `--parent-shutdown-time-s`（默认 900 秒）之后，新进程通知老进程退出。
5. counter 和 gauge 的值通过 RPC 从老进程传给新进程（gauge 要在创建时指定 `ImportMode` 决定是否累积），所以热重启后 counter 不会归零。histogram 不传。

开发者要注意的地方：

- 热重启有一个兼容性版本号（`--hot-restart-version` 可以打印），新老进程的 hot restart 协议版本必须兼容。
- 如果新加了一个 gauge，要想清楚它在热重启时应该是 `Accumulate`（新老进程的值相加，比如"活跃连接数"）还是 `NeverImport`（比如某个配置版本号）。
- 在 Kubernetes 等环境里，更常见的做法是滚动更新 Pod，而不是热重启。但热重启的 socket 传递机制和 listener 更新共用了同一套 `ListenSocketFactory` 代码，理解它有助于理解 listener 的实现。

## 优雅退出

收到 `SIGTERM` 时，Envoy 调用 `shutdown()`，退出主事件循环，然后依次关闭 listener、停止 worker、销毁集群管理器等。默认情况下 `SIGTERM` 不会先 drain，直接关闭。要优雅下线，常见做法是：

1. 先调用 admin 的 `POST /drain_listeners?graceful`（或者 `/healthcheck/fail` 让上游负载均衡把自己摘掉）。
2. 等待一段时间。
3. 再发 `SIGTERM`。

Kubernetes 里通常用 `preStop` hook 做第 1、2 步。

另外几个信号：`SIGUSR1` 让 Envoy 重新打开 access log 文件（配合 logrotate），`SIGHUP` 被忽略（Envoy 不支持 SIGHUP 重载配置，要用 xDS 或热重启）。

## Overload Manager

Envoy 作为基础设施，过载时宁可拒绝部分请求，也不能被打挂。Overload Manager（`source/server/overload_manager_impl.cc`）由三部分组成：

1. **Resource monitor**：度量某种资源的压力，输出 0 到 1 之间的值。内置的有 `fixed_heap`（堆内存）、`cgroup_memory`、`cpu_utilization`、`downstream_connections`（全局下游连接数）等，在 `source/extensions/resource_monitors/` 下。
2. **Trigger**：把压力值映射为动作的强度。`threshold` trigger 是开关式的（超过阈值就触发），`scaled` trigger 在一个区间内线性缩放。
3. **Action**：要执行的动作。

| Action | 效果 |
| - | - |
| `envoy.overload_actions.stop_accepting_requests` | HCM 对新请求直接回 503 |
| `envoy.overload_actions.disable_http_keepalive` | 响应时关闭连接 |
| `envoy.overload_actions.stop_accepting_connections` | listener 停止 accept |
| `envoy.overload_actions.reject_incoming_connections` | accept 后立即关闭 |
| `envoy.overload_actions.reduce_timeouts` | 按比例缩短 scaled timer（比如 idle timeout） |
| `envoy.overload_actions.reset_high_memory_stream` | 重置占用 buffer 最多的 stream |
| `envoy.overload_actions.shrink_heap` | 让 tcmalloc 把空闲内存还给操作系统 |
| `envoy.overload_actions.close_idle_http_connections` | 关闭空闲的 HTTP 连接 |

worker 通过 `ThreadLocalOverloadState` 读取每个 action 的当前状态，同样是主线程计算、ThreadLocal 分发、worker 无锁读取。

启动时如果没有配置 `envoy.resource_monitors.global_downstream_max_connections`，Envoy 会打一条 warning：没有全局连接数上限。生产环境建议配置。

开发者相关的点：

- 你的扩展如果有可能占用大量内存（比如缓存），可以注册对 overload action 的响应，或者把自己的内存记到 buffer account 上，让 `reset_high_memory_stream` 能找到它。
- 有些 listener 需要在过载时也能接受连接（比如 admin、健康检查端口），可以用 listener 的 `bypass_overload_manager` 字段绕过。

## 小结

- worker 在所有初始配置就绪后才启动。集群分 primary 和 secondary 两个阶段初始化，中间夹着 RTDS。
- Init Manager 用 Target/Watcher 模型等待异步依赖。server 和每个 listener 各有一个 init manager，target 必须最终调用 `ready()`。
- listener 更新时，新 listener 先 warming，再替换旧 listener，旧 listener drain。只改 filter chain 时只 drain 受影响的 filter chain。
- 热重启通过 UDS 传递 listen socket 和 stats，实现不丢连接地替换进程。
- Overload Manager 由 resource monitor、trigger、action 组成，过载时有梯度地降级。

## 参考资料

- [Envoy 初始化（官方文档）](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/operations/init)
- [Draining](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/operations/draining)
- [Hot restart](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/operations/hot_restart)
- [Overload manager](https://www.envoyproxy.io/docs/envoy/latest/configuration/operations/overload_manager/overload_manager)
- 源码：`source/server/server.cc`、`source/common/init/`、`source/common/upstream/cluster_manager_impl.h`（`ClusterManagerInitHelper`）、`source/common/listener_manager/`

上一篇：[Envoy 开发者指南（一）：线程模型与事件循环]({{< relref "envoy-dev-01-threading" >}})
下一篇：[Envoy 开发者指南（三）：监听器、连接与 L4 过滤器]({{< relref "envoy-dev-03-listener" >}})
