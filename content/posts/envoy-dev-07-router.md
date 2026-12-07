---
weight: 4
title: "Envoy 开发者指南（七）：路由与 Router Filter"
date: 2026-12-07T08:21:00+08:00
lastmod: 2026-12-07T08:21:00+08:00
draft: false
author: "种树者"
description: "Envoy 的路由表结构与匹配规则、Router filter 转发一个请求的内部流程、UpstreamRequest 与 upstream filter 链、重试、超时、hedging、流量镜像、内部重定向，以及排查问题用的 response flags"
images: []

tags: ["Envoy", "Envoy 源码"]
categories: ["云原生"]

lightgallery: true
---

Router 是 HCM 里最后一个 HTTP filter，也是最复杂的一个：它负责路由匹配、选择上游、建立上游请求、重试、超时、镜像、内部重定向。这一篇先讲路由表，再沿着 router 处理一个请求的流程讲它的内部实现。

<!--more-->

## 路由表

### 结构

```
RouteConfiguration
├── virtual_hosts[]
│   ├── domains[]                 按 :authority 匹配
│   ├── routes[]                  按顺序匹配，第一个命中的生效
│   │   ├── match                 路径、header、query 参数等条件
│   │   └── route / redirect / direct_response / non_forwarding_action
│   ├── retry_policy、hedge_policy、request_body_buffer_limit 等虚拟主机级默认值
│   └── typed_per_filter_config   虚拟主机级的 filter 配置
├── request_headers_to_add / response_headers_to_add 等
└── typed_per_filter_config       路由表级的 filter 配置
```

代码在 `source/common/router/config_impl.{h,cc}`：`ConfigImpl` → `RouteMatcher` → `VirtualHostImpl` → 各种 `RouteEntryImplBase` 的子类（`PrefixRouteEntryImpl`、`PathRouteEntryImpl`、`RegexRouteEntryImpl`、`UriTemplateMatcherRouteEntryImpl` 等）。

### 虚拟主机匹配

`domains` 的匹配优先级是：

1. 精确匹配：`www.example.com`
2. 后缀通配：`*.example.com`（最长的后缀优先）
3. 前缀通配：`www.example.*`（最长的前缀优先）
4. 全通配：`*`

匹配时会忽略 `:authority` 里的端口（如果配置了 `ignore_port_in_host_matching` 或者默认端口规则），这一点在 HTTP/1 下请求带 `Host: example.com:8080` 时容易出问题。一个域名只能出现在一个虚拟主机里，重复会被配置校验拒绝。

### 路由匹配

虚拟主机内的 `routes` **按配置顺序线性匹配，第一个命中的生效**。这意味着：

- 越具体的路由要越靠前，`prefix: "/"` 这种兜底路由放最后。
- 路由很多时匹配是 O(n) 的。几千条正则路由的路由表，每个请求都要逐条尝试，对性能有明显影响。可以考虑用虚拟主机上的 `matcher`（通用 Matcher API，支持前缀树等高效结构）代替 `routes`。

匹配条件（`RouteMatch`）：

- 路径：`prefix`、`path`（精确）、`safe_regex`（RE2）、`path_separated_prefix`（按 `/` 分段的前缀，`/api` 不会匹配 `/apiv2`）、`path_match_policy`（URI 模板，比如 `/users/{id}`）。
- `headers`、`query_parameters`、`grpc`（只匹配 gRPC 请求）、`dynamic_metadata`、`filter_state`、`runtime_fraction`（按比例，常用于灰度）、`tls_context`。
- `case_sensitive`，默认 true。

**正则用的是 RE2**，在配置加载时编译一次。RE2 保证线性时间，不会有回溯爆炸，但复杂的正则编译后程序很大，Envoy 有 `max_program_size` 的检查，超过会拒绝配置。

### 路由动作

- `route`：转发到集群。集群可以是固定的 `cluster`、按权重的 `weighted_clusters`、从请求头里读的 `cluster_header`，或者由 `cluster_specifier_plugin` 扩展计算出来。还可以配置路径改写（`prefix_rewrite`、`regex_rewrite`、`path_rewrite_policy`）、host 改写、超时、重试、镜像、hash 策略（给一致性哈希 LB 用）、限流描述符等。
- `redirect`：返回 3xx 重定向。
- `direct_response`：直接返回固定的状态码和 body。
- `non_forwarding_action`：匹配上但不转发，配合其他 filter 使用。

### 动态路由：RDS、SRDS、VHDS

- **RDS**：HCM 用 `rds` 代替内联的 `route_config`，按名字从 xDS 订阅整张路由表。
- **SRDS（Scoped RDS）**：按请求的某个属性（比如某个 header 的值）先选一个 scope，每个 scope 对应一张路由表。用于多租户的超大路由表拆分。
- **VHDS**：路由表里的虚拟主机按需下发，请求到来发现没有对应的虚拟主机时，才去 xDS 请求。

路由表是不可变对象。RDS 推来新版本时，主线程构建新的 `ConfigImpl`，通过 ThreadLocal 分发到 worker。**正在处理的请求持有的是请求开始时的快照**（`ActiveStream::snapped_route_config_`），不受影响。

## Router 处理一个请求

代码在 `source/common/router/router.cc`（`Filter`）和 `upstream_request.cc`（`UpstreamRequest`）。

{{< mermaid >}}
sequenceDiagram
    participant FM as FilterManager
    participant R as Router::Filter
    participant TLC as ThreadLocalCluster
    participant UR as UpstreamRequest
    participant UF as Upstream filters
    participant P as 连接池
    FM->>R: decodeHeaders
    R->>R: route()、校验、计算超时
    R->>TLC: getThreadLocalCluster(name)
    R->>TLC: chooseHost（LB）
    R->>TLC: httpConnPool(host, ...)
    R->>UR: 创建 UpstreamRequest，acceptHeadersFromRouter
    UR->>UF: 跑 upstream filter 链
    UF->>P: upstream_codec：newStream
    P-->>UF: onPoolReady（可能稍后）
    UF->>P: 编码请求头
    FM->>R: decodeData
    R->>UR: acceptDataFromRouter
    P-->>UR: 上游响应
    UR-->>R: onUpstreamHeaders
    R->>R: 判断是否重试
    R-->>FM: encodeHeaders（交给下游）
{{< /mermaid >}}

### decodeHeaders 里做了什么

1. **取路由**：`callbacks_->route()`。没有路由回 404（`NR`），direct response 路由直接回响应。
2. **取集群**：`cluster_manager.getThreadLocalCluster(cluster_name)`。集群不存在回 503（`NC`）；集群维护模式回 503。
3. **计算超时**：综合路由配置、`x-envoy-upstream-rq-timeout-ms` 头（仅限可信请求）、gRPC 的 `grpc-timeout` 头。
4. **准备请求头**：路径和 host 改写、添加 `x-envoy-expected-rq-timeout-ms`、`x-envoy-attempt-count` 等。
5. **选择上游连接池**：通过集群的 `upstream_config` 扩展创建 `GenericConnPool`。默认是 `envoy.upstreams.http.generic`，根据请求类型选择 HTTP 连接池或 TCP 连接池（CONNECT 请求）；也可以配置为 UDP（CONNECT-UDP）或自定义实现。
6. **选择 host**：负载均衡器的 `chooseHost()`。注意当前版本已经支持**异步选 host**（LB 返回一个可取消的句柄，稍后回调），由 `envoy.reloadable_features.async_host_selection` 控制，默认开启。
7. **创建 `UpstreamRequest`**，把请求头交给它。
8. 如果请求还没结束（有 body），返回 `StopIteration`，后续 data 通过 `decodeData` 进来。router 在需要重试或镜像时会缓冲 body。

### UpstreamRequest 与 upstream filter 链

`UpstreamRequest` 代表**一次上游尝试**。第一次请求一个，每次重试再创建一个新的，hedging 时可能同时存在多个。

每个 `UpstreamRequest` 有自己的一条 upstream HTTP filter 链（由一个 `UpstreamFilterManager` 管理），配置来自集群的 `http_protocol_options.http_filters` 或 router 的 `upstream_http_filters`。链尾固定是 `envoy.filters.http.upstream_codec`（实现在 `source/common/router/upstream_codec_filter.cc`），它负责：

- 在连接池拿到连接后（`onPoolReady`），把请求头、body、trailers 写进上游 codec。
- 把上游 codec 解出来的响应交回 filter 链（encode 方向）。

没有配置任何 upstream filter 时，链上就只有 `upstream_codec`。这个设计让"每次尝试都要做的事"（签名、按 host 加头、上游级的指标）可以用普通 HTTP filter 的写法实现。

### 响应回来之后

`UpstreamRequest` 收到响应头后回调 router 的 `onUpstreamHeaders()`。router 在这里决定：

- **是否重试**：检查重试策略（下文）。如果要重试，丢弃这个响应，安排一次新的尝试。
- **是否内部重定向**：响应是 3xx 且路由配置了 `internal_redirect_policy` 时，router 调用 `recreateStream()`，用新的 URL 在 Envoy 内部重新走一遍整个下游 filter 链，客户端感知不到。
- 否则，把响应头交给下游：`callbacks_->encodeHeaders()`。**一旦响应头发给了下游，就不能再重试了**。

## 重试

### 重试条件

`retry_on` 是逗号分隔的条件列表，常用的：

| 条件 | 含义 |
| - | - |
| `5xx` | 上游返回 5xx，或者连接失败、reset、超时 |
| `gateway-error` | 502、503、504 |
| `reset` | 上游没有响应就断开或 reset |
| `connect-failure` | 连接上游失败 |
| `retriable-4xx` | 409 |
| `refused-stream` | 上游以 REFUSED_STREAM 拒绝 stream（HTTP/2） |
| `retriable-status-codes` | 配置里列出的状态码 |
| `retriable-headers` | 响应头匹配配置的条件 |
| `envoy-ratelimited` | 响应带 `x-envoy-ratelimited` |
| `http3-post-connect-failure` | HTTP/3 连接建立后失败 |

gRPC 有另一组条件（`cancelled`、`deadline-exceeded`、`resource-exhausted`、`unavailable`），通过 `grpc-status` 判断。

### 重试的其他参数

- `num_retries`：默认 1。
- **退避**：默认是指数退避加抖动，基础间隔 25ms，上限是基础间隔的 10 倍，可以用 `retry_back_off` 调整，也可以按响应头里的 `Retry-After` 退避（`rate_limited_retry_back_off`）。
- `per_try_timeout`：每次尝试的超时，**它和路由的总 `timeout` 是两回事**。总超时包含所有重试，所以 `per_try_timeout × (num_retries + 1)` 大于总超时时，后面的重试根本没有机会执行。
- `retry_host_predicate`：比如 `envoy.retry_host_predicates.previous_hosts`，重试时避开已经失败过的 host。**默认重试可能落到同一个 host 上**，这一点很多人不知道。
- `retry_priority`：重试时调整优先级的负载分布。
- 集群的**重试预算**（`retry_budget`）或熔断里的 `max_retries`：限制集群上同时进行的重试数，防止重试风暴。默认 `max_retries` 是 3，超过时重试被放弃（`upstream_rq_retry_overflow` 计数）。

### 可信请求的控制头

下游请求可以用 `x-envoy-retry-on`、`x-envoy-max-retries`、`x-envoy-upstream-rq-timeout-ms` 等头控制重试和超时，但**只对内部请求生效**。外部请求带的这些头会被 HCM 清掉（见（四））。

## Hedging

hedging（对冲请求）是一种降低长尾延迟的技术：`hedge_on_per_try_timeout: true` 时，一次尝试的 `per_try_timeout` 到了但还没有响应，不取消它，而是**同时**再发一个请求，哪个先回来用哪个，另一个被取消。

开发者要注意：hedging 意味着**同一时间可能有多个 `UpstreamRequest`**，upstream filter 也会同时存在多个实例。

## 流量镜像（Shadow）

`request_mirror_policies` 把请求复制一份发到另一个集群，fire-and-forget，不等它的响应：

- 镜像请求的 `:authority` 默认会加上 `-shadow` 后缀（比如 `cluster1` 变成 `cluster1-shadow`），可以用 `disable_shadow_host_suffix_append` 关闭。
- 镜像请求通过 `ShadowWriter` 用 `Http::AsyncClient` 发出，不经过下游的 filter 链。
- 请求 body 超过 buffer limit 时，镜像被放弃。
- 可以用 `runtime_fraction` 只镜像一部分流量。

## 超时回顾

router 相关的超时（完整的超时表在（四））：

- 路由 `timeout`，默认 **15 秒**，从下游请求**完全收完**开始计时，到上游响应**完全结束**。流式响应要设为 0。
- `idle_timeout`（路由级）：覆盖 HCM 的 `stream_idle_timeout`。
- `per_try_timeout`、`per_try_idle_timeout`：每次尝试的超时。
- `max_stream_duration`：stream 的最长时长，也可以从 gRPC 的 `grpc-timeout` 推导（`grpc_timeout_header_max`）。

超时触发时，router 返回 504，response flag 是 `UT`。

## Response flags：排查的第一手资料

router 和 HCM 在处理过程中会在 `StreamInfo` 上设置 response flags，access log 里用 `%RESPONSE_FLAGS%` 输出。线上排查 5xx 时，第一件事就是看它：

| Flag | 含义 |
| - | - |
| `NR` | 没有匹配的路由 |
| `NC` | 集群不存在 |
| `UH` | 集群里没有健康的 host |
| `UF` | 上游连接失败 |
| `UO` | 上游熔断（连接池溢出） |
| `URX` | 重试次数用完 |
| `UT` | 上游请求超时 |
| `UC` | 上游连接中途断开 |
| `LR` | 本地 reset |
| `DC` | 下游连接断开 |
| `UPE` | 上游协议错误 |
| `DPE` | 下游协议错误 |
| `UMSDR` | 达到上游 `max_stream_duration` |
| `RL` | 被本地或全局限流 |
| `UAEX` | 被外部鉴权拒绝 |

配合 `%RESPONSE_CODE_DETAILS%`（更细的原因字符串）和 `%UPSTREAM_TRANSPORT_FAILURE_REASON%`（TLS 握手失败等的原因），大部分问题都能直接定位。

## 写路由相关代码时的注意事项

1. **路由对象是共享的只读对象**。`Route`、`RouteEntry` 被所有 worker 上的所有请求共享，绝对不能在请求处理中修改它们。需要按请求变化的值，存在 filter state 或 filter 成员里。
2. **扩展路由能力优先用扩展点**：`cluster_specifier_plugin`（自定义选集群）、`path_match_policy`/`path_rewrite_policy`（自定义路径匹配和改写）、`retry_host_predicate`、`internal_redirect_predicates`、`early_data_policy` 等。不需要改 router 本身。
3. **如果你的 filter 改了路由**（改了路径或 header 后 `clearRouteCache()`），注意 router 之后看到的是新路由，而之前的 filter 看到的是旧路由。
4. **router 的行为变更几乎都要 runtime 开关保护**，因为它影响所有 HTTP 流量。

## 小结

- 虚拟主机按域名匹配（精确 > 后缀通配 > 前缀通配 > `*`），路由按顺序匹配，第一个命中的生效。
- router 为每次尝试创建一个 `UpstreamRequest`，每个都有自己的 upstream filter 链，链尾是 `upstream_codec`。
- 响应头一旦发给下游，就不能再重试。默认重试可能落到同一个 host，要用 `previous_hosts` 谓词避开。
- 路由 `timeout` 默认 15 秒，包含所有重试。
- 排查问题先看 response flags 和 response code details。

## 参考资料

- [HTTP routing（官方文档）](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/http/http_routing)
- [Router filter](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/router_filter)
- [Access log 格式与 response flags](https://www.envoyproxy.io/docs/envoy/latest/configuration/observability/access_log/usage)
- 源码：`source/common/router/config_impl.cc`、`source/common/router/router.cc`、`source/common/router/upstream_request.cc`、`source/common/router/retry_state_impl.cc`

上一篇：[Envoy 开发者指南（六）：Buffer、水位与流控]({{< relref "envoy-dev-06-flow-control" >}})
下一篇：[Envoy 开发者指南（八）：集群、负载均衡与健康检查]({{< relref "envoy-dev-08-cluster" >}})
