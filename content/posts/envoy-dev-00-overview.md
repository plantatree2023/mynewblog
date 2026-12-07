---
weight: 4
title: "Envoy 开发者指南（零）：总览"
date: 2026-12-07T08:00:00+08:00
lastmod: 2026-12-07T08:00:00+08:00
draft: false
author: "种树者"
description: "Envoy 开发者系列的第一篇：核心概念地图、一个请求在 Envoy 里的完整路径、源码目录导读和整个系列的阅读路线"
images: []

tags: ["Envoy", "Envoy 源码"]
categories: ["云原生"]

lightgallery: true
---

这是「Envoy 开发者指南」系列的第一篇。这个系列不是 Envoy 的使用手册，而是写给要改 Envoy 代码、写 Envoy 扩展的人看的：每一篇都会落到源码里的类、接口和约定上，并且尽量把"官方文档里没写、但每个 Envoy 开发者迟早会踩到"的细节写出来。

这一篇先画全貌：Envoy 由哪些部件组成、一个请求从进来到出去经过了哪些代码、源码目录怎么读。后面每一篇再深入一个部件。

<!--more-->

{{< admonition note "关于版本" >}}
本系列以写作时（2026 年 12 月）Envoy `main` 分支为准，版本号是 `1.41.0-dev`，最近的正式版本是 1.40。Envoy 的内部 C++ 接口没有稳定性承诺，几个版本之间就可能改签名。比如 HTTP filter 工厂的推荐基类最近刚换成了 `UnifiedFactoryBase`，构建系统也已经全面迁到了 bzlmod。文中的代码片段都是对照当时源码写的，读者手上的版本如果不同，请以源码为准。
{{< /admonition >}}

## 系列目录

| 篇目 | 内容 |
| - | - |
| （零）总览 | 本篇 |
| [（一）线程模型与事件循环]({{< relref "envoy-dev-01-threading" >}}) | main/worker 线程、Dispatcher、`post`、`deferredDelete`、ThreadLocal slot、watchdog |
| [（二）启动与生命周期]({{< relref "envoy-dev-02-lifecycle" >}}) | 启动顺序、Init Manager、warming、drain、热重启、Overload Manager |
| [（三）监听器、连接与 L4 过滤器]({{< relref "envoy-dev-03-listener" >}}) | socket 分配、连接均衡、listener filter、filter chain 匹配、network filter API |
| [（四）HTTP 连接管理器与编解码器]({{< relref "envoy-dev-04-hcm-codec" >}}) | HCM、HTTP/1/2/3 codec、ActiveStream、超时、local reply、access log |
| [（五）HTTP 过滤器链 API]({{< relref "envoy-dev-05-http-filter" >}}) | 返回状态的语义、异步 filter、per-route 配置、filter state、upstream filter |
| [（六）Buffer、水位与流控]({{< relref "envoy-dev-06-flow-control" >}}) | `Buffer::Instance`、watermark、`readDisable`、HTTP/2 窗口 |
| [（七）路由与 Router filter]({{< relref "envoy-dev-07-router" >}}) | 路由匹配、重试、超时、hedging、shadow、upstream filter 链 |
| [（八）集群、负载均衡与健康检查]({{< relref "envoy-dev-08-cluster" >}}) | ClusterManager、集群类型、优先级与 locality、LB、健康检查、异常检测、熔断 |
| [（九）连接池]({{< relref "envoy-dev-09-conn-pool" >}}) | 连接池的组织方式、ActiveClient 状态机、preconnect、HTTP/3 grid |
| [（十）xDS]({{< relref "envoy-dev-10-xds" >}}) | SotW 与 Delta、ADS、ACK/NACK、更新顺序、内部的 Subscription 与 GrpcMux |
| [（十一）扩展机制与写一个 HTTP Filter]({{< relref "envoy-dev-11-extensions" >}}) | 工厂注册、`UnifiedFactoryBase`、BUILD、Lua/Wasm/ext_proc/Dynamic Modules 对比 |
| [（十二）Stats、日志与 Admin]({{< relref "envoy-dev-12-observability" >}}) | SymbolTable、stats 宏、日志宏、admin 端点 |
| [（十三）用 Bazel 构建 Envoy]({{< relref "envoy-dev-13-build" >}}) | bzlmod、hermetic 工具链、Docker CI 镜像、裁剪扩展、compile db |
| [（十四）测试]({{< relref "envoy-dev-14-testing" >}}) | mock、SimulatedTime、集成测试框架、覆盖率、fuzz |
| [（十五）贡献流程与开发守则]({{< relref "envoy-dev-15-contributing" >}}) | 错误处理与断言宏、runtime guard、changelog、API 规则、常见坑 |

建议的读法：

- 先读本篇和（一）。线程模型是 Envoy 一切设计的出发点，不理解它，后面很多"为什么要这样写"都解释不通。
- 写 HTTP filter 的同学，接着读（四）（五）（六）（十一）（十四）。
- 做上游、负载均衡相关工作的，读（七）（八）（九）。
- 做控制面对接的，读（二）（十）。
- （十三）（十五）是工程实践，第一次提 PR 之前一定要读。

本博客之前还有三篇 Envoy 相关的文章，可以和本系列对照着看：[Envoy 的 ext_proc]({{< relref "envoy-extproc" >}})、[Envoy 里流式协议的数据流]({{< relref "envoy-streaming" >}})、[Envoy 的 Header Mutation Filter]({{< relref "envoy-header-mutation-filter" >}})。

## Envoy 是什么

Envoy 是一个 L3/L4/L7 代理，用 C++ 写成，最初由 Lyft 开发，现在是 CNCF 毕业项目。它既能做边缘网关，也能做服务网格里的 sidecar，还能做纯 L4 的 TCP/UDP 代理。Istio、Envoy Gateway、各家云厂商的负载均衡和 API 网关，底层大量用的都是 Envoy。

从开发者的角度看，Envoy 有几个和其他代理很不一样的设计取向：

1. **一切皆可动态配置**。监听器、路由、集群、端点、证书、运行时开关都可以通过 xDS API 在运行时下发，不需要重启。这决定了 Envoy 内部大量代码都在处理"配置对象的生命周期"：新配置什么时候生效、旧配置什么时候销毁、正在处理的请求用哪份配置。
2. **一切皆可扩展**。L4 filter、L7 filter、集群类型、负载均衡算法、access log、tracer、stats sink、甚至 socket 的 IO 实现都是扩展点。核心代码只定义接口，具体实现以"扩展"的形式注册进来。
3. **多线程、每个线程一个事件循环、线程之间几乎不共享可变状态**。一个连接从被 accept 开始，到关闭为止，只在一个 worker 线程上处理。这让数据面代码几乎不需要加锁。
4. **可观测性是一等公民**。几乎每个组件都有成体系的 stats，配合 admin 接口和 access log，线上问题大多不需要 gdb 就能定位。

## 核心概念地图

先把 Envoy 配置里的几个核心对象和它们在代码里的对应关系列出来。后面的文章会反复提到这些名字。

| 配置对象 | 作用 | 主要代码位置 |
| - | - | - |
| Listener | 监听一个地址，接受下游连接 | `source/common/listener_manager/` |
| Listener filter | 连接刚 accept、还没选定 filter chain 时运行，比如识别 TLS SNI、解析 PROXY protocol | `source/extensions/filters/listener/` |
| Filter chain | 一组 network filter 加上 transport socket（比如 TLS），按连接属性匹配 | `source/common/listener_manager/filter_chain_manager_impl.*` |
| Network filter（L4） | 处理连接上的字节流，比如 `tcp_proxy`、`http_connection_manager` | `source/extensions/filters/network/` |
| HTTP connection manager（HCM） | 一个特殊的 network filter，把字节流解码成 HTTP 请求，跑 HTTP filter 链 | `source/common/http/conn_manager_impl.*` |
| HTTP filter（L7） | 处理 HTTP 请求和响应，比如鉴权、限流、改写 | `source/extensions/filters/http/` |
| Router | HCM 里最后一个 HTTP filter，根据路由表把请求转发到上游 | `source/common/router/` |
| Route configuration | 虚拟主机和路由规则 | `source/common/router/config_impl.*` |
| Cluster | 一组逻辑上等价的上游主机，以及访问它们的策略 | `source/common/upstream/`、`source/extensions/clusters/` |
| Endpoint / Host | 集群里的一个上游地址 | `source/common/upstream/upstream_impl.*` |
| Connection pool | 到某个上游 host 的连接池 | `source/common/conn_pool/`、`source/common/http/*/conn_pool.*` |

它们之间的关系可以画成这样：

{{< mermaid >}}
graph TB
    subgraph DS["下游侧"]
        direction LR
        D[下游客户端] --> L[Listener] --> LF[Listener filters] --> FCM{Filter chain 匹配}
    end
    subgraph L7["连接与 HTTP 处理"]
        direction LR
        FC["Filter chain<br/>transport socket + network filters"] --> HCM[HTTP connection manager] --> HF[HTTP filters] --> R[Router]
        R -.-> RT[(Route table)]
    end
    subgraph US["上游侧"]
        direction LR
        C[Cluster] --> LB[Load balancer] --> CP[Connection pool] --> U[上游 host]
    end
    DS -->|"选中 filter chain"| L7
    L7 -->|"Router 选中 cluster"| US
{{< /mermaid >}}

如果 filter chain 里配置的不是 HCM 而是 `tcp_proxy`，那就没有 HTTP 那一段，`tcp_proxy` 直接选集群、拿 TCP 连接池转发字节。

## 一个请求的一生

下面以最常见的场景为例：一个 HTTP/2 + TLS 的下游请求，经过两个 HTTP filter，转发到一个 HTTP/2 上游。官方文档有一篇 [Life of a Request](https://www.envoyproxy.io/docs/envoy/latest/intro/life_of_a_request) 讲的就是这个过程，这里按代码的视角再走一遍，每一步后面注明对应的文章。

{{< mermaid >}}
sequenceDiagram
    participant C as 下游客户端
    participant K as 内核
    participant W as Worker 线程 Dispatcher
    participant N as Network::ConnectionImpl
    participant H as HCM / FilterManager
    participant F as HTTP filters
    participant R as Router
    participant P as 连接池
    participant U as 上游

    C->>K: TCP SYN
    K->>W: listen socket 可读（SO_REUSEPORT 选中本 worker）
    W->>W: accept，跑 listener filters（tls_inspector）
    W->>N: 选定 filter chain，创建连接和 TLS transport socket
    C->>N: TLS 握手 + HTTP/2 帧
    N->>H: onData：字节交给 HCM
    H->>H: HTTP/2 codec 解出 HEADERS，创建 ActiveStream
    H->>F: decodeHeaders 依次调用每个 filter
    F->>R: decodeHeaders
    R->>R: 匹配路由，选集群，LB 选 host
    R->>P: newStream
    P->>U: 复用已有连接或新建连接
    U-->>R: 响应头和 body
    R-->>F: encodeHeaders/encodeData（逆序）
    F-->>H: 
    H-->>N: codec 编码成 HTTP/2 帧
    N-->>C: 加密写回
{{< /mermaid >}}

1. **Accept**。每个 worker 线程在同一个监听地址上都有自己的 listen socket（Linux 上默认开启 `SO_REUSEPORT`，由内核把新连接分给某个 worker）。连接一旦落到某个 worker，后续所有处理都在这个 worker 上完成。见（一）（三）。
2. **Listener filter**。比如 `tls_inspector` 窥探 ClientHello 拿到 SNI 和 ALPN，`proxy_protocol` 解析 PROXY 头。它们可以停下来等更多数据。见（三）。
3. **选 filter chain**。根据目的端口、SNI、ALPN、源地址等属性选中一条 filter chain，创建 `Network::ConnectionImpl`、transport socket（TLS），并实例化 network filter 链。见（三）。
4. **TLS 握手、读数据**。数据从 socket 读进连接的读 buffer，经过 transport socket 解密，交给 network filter 的 `onData()`。
5. **HCM 解码**。HCM 是一个 network filter，它把字节交给 HTTP codec（HTTP/1 用 Balsa，HTTP/2 默认用 nghttp2，HTTP/3 用 QUICHE）。codec 每解出一个请求，HCM 就创建一个 `ActiveStream`，并按配置创建这个请求的 HTTP filter 链实例。见（四）。
6. **HTTP filter 解码方向**。`decodeHeaders` → `decodeData` → `decodeTrailers` 按配置顺序依次调用每个 filter。任何 filter 都可以停下来（比如等外部鉴权的结果），稍后再继续。见（五）（六）。
7. **Router**。最后一个 filter 是 router。它用请求头匹配路由，拿到目标集群，向该 worker 上的 `ThreadLocalCluster` 要一个连接池，负载均衡器选出 host。见（七）（八）（九）。
8. **连接池**。连接池里有可用连接就直接在上面开一个新 stream，没有就新建连接，请求先挂在 pending 队列里。见（九）。
9. **上游 filter 和 codec**。router 为每次尝试（第一次和每次重试）创建一个 `UpstreamRequest`，它有自己的一条 upstream HTTP filter 链，链尾是 `upstream_codec` filter，负责把请求写进上游 codec。见（七）。
10. **响应回程**。上游响应沿相反方向回来：upstream filter 链 → router → 下游 HTTP filter 的 `encodeHeaders/encodeData`（**逆序**调用）→ HCM → codec 编码 → transport socket 加密 → 写回 socket。
11. **结束**。stream 结束时写 access log，更新 stats，`ActiveStream` 被 `deferredDelete`，在当前事件循环迭代结束后才真正析构。见（一）（十二）。

这一路上有几件事是 Envoy 开发者必须时刻记住的：

- **全程单线程**：上面 1 到 11 步都在同一个 worker 线程里，不需要加锁，但也意味着**任何阻塞操作都会卡住这个 worker 上的所有连接**。
- **全程异步**：每一步都可能"停下来等"：等 socket 可写、等上游连接建好、等外部服务返回。等待期间线程去处理别的连接，回调回来再继续。这就是为什么 filter API 里到处是 `StopIteration` 和 `continueDecoding()`。
- **配置是只读快照**：请求开始时拿到的路由表、集群信息是 `shared_ptr<const ...>`，处理过程中配置更新了，正在处理的请求仍然用旧快照，直到它结束。

## 主线程和 worker 做什么

Envoy 进程里最重要的两类线程：

- **主线程（main thread）**：处理 xDS 更新、启动和关闭、admin 接口、stats 刷新、DNS 解析结果回调、集群健康检查等"控制面"工作。主线程不处理业务流量（admin 监听器除外）。
- **worker 线程**：数量由 `--concurrency` 决定（默认等于 CPU 核数）。每个 worker 运行一个独立的事件循环，处理分到自己身上的连接。

主线程收到新配置后，会构建一份新的只读配置对象，再通过 ThreadLocal 机制把它 post 到每个 worker 上，worker 在自己的事件循环里换上新配置。这一套机制是（一）的主题。

## 源码目录导读

拿到 Envoy 源码，先认识这几个顶层目录（详细说明在仓库的 `REPO_LAYOUT.md`）：

| 目录 | 内容 |
| - | - |
| `api/` | xDS API 的 protobuf 定义，也就是所有配置的 schema。它同时作为独立仓库 `envoyproxy/data-plane-api` 发布 |
| `envoy/` | "公开"接口头文件，几乎全是纯虚类。读代码先从这里的接口开始 |
| `source/common/` | 核心实现，和"作为独立服务运行"无关的部分 |
| `source/server/` | 作为独立服务运行的部分：启动、worker、admin、配置加载 |
| `source/extensions/` | 所有扩展，按类别分目录，比如 `filters/http/`、`clusters/`、`load_balancing_policies/` |
| `source/exe/` | `main()` 和最终二进制的组装 |
| `source/docs/` | 给开发者看的设计文档，比如 `flow_control.md`、`stats.md`、`xds.md`，非常值得一读 |
| `contrib/` | contrib 扩展，不进默认二进制，只进 `envoy-contrib` 镜像 |
| `test/` | 测试，目录结构和 `source/` 对应。`test/mocks/` 是所有接口的 mock，`test/integration/` 是集成测试框架 |
| `bazel/` | 构建规则、依赖、工具链配置 |
| `ci/` | CI 脚本，最常用的是 `ci/run_envoy_docker.sh` 和 `ci/do_ci.sh` |
| `changelogs/` | 发布说明。下一版本的改动以"片段文件"的形式放在 `changelogs/current/` |
| `mobile/` | Envoy Mobile，一个独立的 Bazel module |

几个读代码的小技巧：

1. **先读 `envoy/` 下的接口，再读 `source/` 下的实现**。接口文件的注释质量很高，很多语义（比如某个回调会不会在析构之后被调用）只写在接口注释里。
2. **实现类通常叫 `XxxImpl`**，接口 `envoy/http/filter.h` 里的 `StreamDecoderFilterCallbacks`，实现在 `source/common/http/filter_manager.h` 的 `ActiveStreamDecoderFilter`。
3. **mock 和接口一一对应**。`envoy/http/filter.h` 的 mock 在 `test/mocks/http/mocks.h`。看 mock 的默认行为（`ON_CALL`）能很快知道一个接口"通常"返回什么。
4. **用好 compile db**。Envoy 太大，靠 grep 很难跳转，生成 `compile_commands.json` 之后用 clangd 浏览代码效率高得多，方法见（十三）。
5. **扩展的命名有固定规律**。名字 `envoy.filters.http.header_mutation` 对应目录 `source/extensions/filters/http/header_mutation/`，API 在 `api/envoy/extensions/filters/http/header_mutation/v3/`，测试在 `test/extensions/filters/http/header_mutation/`。

## 几个贯穿全系列的设计原则

最后列几条 Envoy 代码里反复出现的设计原则。后面每篇文章都能找到它们的影子：

- **配置对象不可变**。配置解析一次，生成 `const` 对象，用 `shared_ptr` 共享给所有 worker。要改配置就整体换一份新的。
- **工厂模式**。配置解析的产物通常不是 filter 本身，而是一个"创建 filter 的函数"（`FilterFactoryCb`）。每个新连接或新请求调用它创建新的 filter 实例。重活（解析正则、建索引）在工厂里做一次，per-request 的对象尽量轻。
- **回调优先于阻塞**。所有可能等待的操作都是"发起 + 回调"的形式，并且一般都返回一个可以 `cancel()` 的句柄。
- **对象延迟销毁**。在回调里不能直接 `delete this`，要交给 dispatcher 的 `deferredDelete`。
- **数据面不抛异常**。数据面代码禁止新增异常，错误要优雅处理；不可能发生的错误用断言宏直接崩溃。
- **新行为用 runtime 开关保护**。高风险的行为变更要用 `envoy.reloadable_features.*` 开关包起来，出问题时可以不发版回退。

## 参考资料

- [Envoy 官方文档](https://www.envoyproxy.io/docs/envoy/latest/)
- [Life of a Request](https://www.envoyproxy.io/docs/envoy/latest/intro/life_of_a_request)
- [Envoy 仓库 REPO_LAYOUT.md](https://github.com/envoyproxy/envoy/blob/main/REPO_LAYOUT.md)
- [Envoy 仓库 source/docs 目录](https://github.com/envoyproxy/envoy/tree/main/source/docs)
- [Envoy threading model（Matt Klein 的博客）](https://blog.envoyproxy.io/envoy-threading-model-a8d44b922310)

下一篇：[Envoy 开发者指南（一）：线程模型与事件循环]({{< relref "envoy-dev-01-threading" >}})。
