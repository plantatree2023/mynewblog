---
weight: 4
title: "Envoy 开发者指南（十）：xDS"
date: 2026-12-07T08:30:00+08:00
lastmod: 2026-12-07T08:30:00+08:00
draft: false
author: "种树者"
description: "Envoy 的 xDS API 组织方式、各类资源、SotW 与 Delta 两种协议变体、ADS、ACK/NACK 与 nonce、资源更新顺序与 warming，以及 Envoy 内部 Subscription、GrpcMux、WatchMap 的实现和调试方法"
images: []

tags: ["Envoy", "Envoy 源码", "xDS"]
categories: ["云原生"]

lightgallery: true
---

xDS 是 Envoy 的动态配置协议，也是 Envoy 生态里被复制得最多的设计：gRPC 的无代理服务网格、很多其他代理都实现了 xDS 客户端。这一篇讲 xDS 协议本身，以及 Envoy 作为 xDS 客户端的内部实现。

<!--more-->

## API 的组织

### api/ 目录

所有配置的 schema 都是 protobuf，在仓库的 `api/` 目录下，同时作为 [data-plane-api](https://github.com/envoyproxy/data-plane-api) 仓库单独发布（由 CI 自动同步）。目录结构：

| 目录 | 内容 |
| - | - |
| `api/envoy/config/` | 核心配置：`bootstrap`、`listener`、`route`、`cluster`、`endpoint`、`core` 等 |
| `api/envoy/extensions/` | 每个扩展的配置，路径和扩展名对应 |
| `api/envoy/service/` | xDS 服务定义（`discovery/v3/ads.proto`、`discovery.proto`）以及 ext_authz、ratelimit、ext_proc 等外部服务的 gRPC 定义 |
| `api/envoy/type/` | 通用类型：matcher、percent、range 等 |
| `api/envoy/admin/` | admin 接口的输出格式（比如 config dump） |
| `api/envoy/annotations/` | Envoy 自定义的 proto 注解 |

另外一些更底层的通用类型在 CNCF 的 [xds](https://github.com/cncf/xds) 仓库里（`xds.core.v3`、`xds.type.matcher.v3`、`udpa.annotations` 等），它们是"与具体代理无关"的 xDS 部分。

### 版本

当前只有 **v3** 一个大版本，v2 早已删除。v3 的承诺是**不做破坏性变更**：已有字段不能删除、不能改类型、不能改语义；要替换一个字段，只能新加字段并把旧字段标记为 `deprecated`，旧字段在若干个版本后才会被删除（而且要经过一系列流程，见（十五））。

### 常见注解

读 proto 时会看到很多注解，它们是有含义的：

```proto
message Cluster {
  option (udpa.annotations.versioning).previous_message_type = "envoy.api.v2.Cluster";

  string name = 1 [(validate.rules).string = {min_len: 1}];

  google.protobuf.Duration connect_timeout = 4 [(validate.rules).duration = {gt {}}];

  google.protobuf.UInt32Value per_connection_buffer_limit_bytes = 5
      [(udpa.annotations.security).configure_for_untrusted_upstream = true];

  SomeType old_field = 6 [deprecated = true, (envoy.annotations.deprecated_at_minor_version) = "3.0"];

  // [#not-implemented-hide:]
  SomeType wip_field = 7;
}
```

- `(validate.rules)`：PGV（protoc-gen-validate）校验规则，配置加载时自动校验，不满足就拒绝。
- `(udpa.annotations.security)`：安全相关的提示，文档里会据此给出"面对不可信上下游时应该如何配置"。
- `deprecated` + `deprecated_at_minor_version`：已废弃。使用废弃字段会打 warning 并增加 `runtime.deprecated_feature_use` 计数。
- `[#not-implemented-hide:]`：字段已经加了但还没实现，文档里隐藏。
- `[#extension: ...]`、`[#extension-category: ...]`：把 proto 和扩展名、扩展类别关联起来，文档和扩展注册校验都会用到。

### 扩展的配置：TypedExtensionConfig

扩展点在 API 里统一用 `TypedExtensionConfig` 表示：

```yaml
http_filters:
- name: envoy.filters.http.header_mutation       # 实例名，可以随便起
  typed_config:
    "@type": type.googleapis.com/envoy.extensions.filters.http.header_mutation.v3.HeaderMutation
    mutations: ...
```

Envoy 用 `typed_config` 里的 **type URL**（而不是 `name`）找到对应的扩展工厂（见（十一））。`name` 只是这个实例的名字，用于 stats 前缀、per-route 配置的 key 等。

## 资源类型

| 缩写 | 资源 | type URL 中的类型 |
| - | - | - |
| LDS | Listener | `envoy.config.listener.v3.Listener` |
| RDS | 路由表 | `envoy.config.route.v3.RouteConfiguration` |
| SRDS | Scoped 路由 | `envoy.config.route.v3.ScopedRouteConfiguration` |
| VHDS | 虚拟主机 | `envoy.config.route.v3.VirtualHost` |
| CDS | 集群 | `envoy.config.cluster.v3.Cluster` |
| EDS | 集群的端点 | `envoy.config.endpoint.v3.ClusterLoadAssignment` |
| LEDS | 端点列表（按 locality） | `envoy.config.endpoint.v3.LbEndpoint` |
| SDS | 证书和密钥 | `envoy.extensions.transport_sockets.tls.v3.Secret` |
| RTDS | runtime 层 | `envoy.service.runtime.v3.Runtime` |
| ECDS | 扩展配置（比如单个 HTTP filter） | `envoy.config.core.v3.TypedExtensionConfig` |

除了这些"配置资源"，还有几个相关但独立的服务：LRS（负载上报，Envoy 把每个集群的负载统计报给控制面）、HDS（健康检查委派）、CSDS（客户端状态发现，控制面查询 Envoy 的配置状态）。

一个资源引用另一个资源时用**名字**：listener 里的 HCM 用 `rds.route_config_name` 引用路由表，路由用集群名引用集群，EDS 集群用 `eds_cluster_config.service_name`（默认是集群名）引用 ClusterLoadAssignment。

## 传输方式

配置源（`ConfigSource`）可以是：

- **文件系统**：`path_config_source`，监听文件变化（实际是监听目录里的 move 事件，所以更新文件时要用"写临时文件再 rename"的方式）。
- **REST**：定期轮询 HTTP JSON 接口。
- **gRPC**：双向流，最常用。

gRPC 又有两个维度：

- **SotW（State of the World）vs Delta（增量）**。
- **非聚合 vs 聚合（ADS）**。

四种组合都可以用。Envoy 内部对它们做了统一，订阅方（比如 CDS 的实现）不需要关心具体是哪一种。

## SotW 协议

请求和响应：

```proto
message DiscoveryRequest {
  string version_info = 1;          // 上一次 ACK 的版本
  config.core.v3.Node node = 2;     // Envoy 的身份（id、cluster、metadata、locality）
  repeated string resource_names = 3;  // 订阅哪些资源，空表示通配（LDS/CDS）
  string type_url = 4;
  string response_nonce = 5;        // 回应的是哪一个响应
  google.rpc.Status error_detail = 6;  // 不为空表示 NACK
}

message DiscoveryResponse {
  string version_info = 1;
  repeated google.protobuf.Any resources = 2;
  string type_url = 4;
  string nonce = 5;
}
```

### ACK 和 NACK

{{< mermaid >}}
sequenceDiagram
    participant E as Envoy
    participant C as 控制面
    E->>C: DiscoveryRequest（version="", nonce="", names=[A,B]）
    C->>E: DiscoveryResponse（version="v1", nonce="n1", [A,B]）
    Note over E: 校验并应用成功
    E->>C: DiscoveryRequest（version="v1", nonce="n1"）ACK
    C->>E: DiscoveryResponse（version="v2", nonce="n2", [A,B']）
    Note over E: B' 校验失败
    E->>C: DiscoveryRequest（version="v1", nonce="n2", error_detail=...）NACK
    Note over E: 继续使用 v1
{{< /mermaid >}}

- **ACK**：`version_info` 等于新版本，`response_nonce` 等于响应的 nonce。
- **NACK**：`version_info` 仍是**上一个接受的版本**，`response_nonce` 是被拒绝的响应的 nonce，`error_detail` 带错误信息。
- `response_nonce` 让控制面知道 Envoy 回应的是哪一个响应。改变订阅的资源列表时，请求里也带最近收到的 nonce。

### SotW 的"全量"语义

SotW 的意思是"每个响应都是完整的世界状态"，但对不同资源类型有区别：

- **LDS、CDS**（以及通配订阅的其他类型）：每个响应必须包含**所有**资源。不在响应里的资源会被 Envoy 删除。
- **RDS、EDS** 等按名字订阅的类型：响应只需要包含被请求的资源；对于 EDS，Envoy 根据自己订阅的名字来处理。

这意味着在 SotW 下，集群数量很大时，每次任何一个集群变化，控制面都要下发全部集群。这是引入 Delta 协议的主要动机。

## Delta 协议

```proto
message DeltaDiscoveryRequest {
  config.core.v3.Node node = 1;
  string type_url = 2;
  repeated string resource_names_subscribe = 3;
  repeated string resource_names_unsubscribe = 4;
  map<string, string> initial_resource_versions = 5;  // 重连时告诉控制面我已有哪些版本
  string response_nonce = 6;
  google.rpc.Status error_detail = 7;
}

message DeltaDiscoveryResponse {
  string system_version_info = 1;
  repeated Resource resources = 2;        // 新增或修改的资源，每个带自己的 version
  string type_url = 4;
  repeated string removed_resources = 6;  // 被删除的资源名
  string nonce = 5;
}
```

- 订阅和取消订阅是**增量**的。
- 响应只包含变化的资源和被删除的资源名。
- 每个资源有独立的版本号。
- 重连时，Envoy 通过 `initial_resource_versions` 告诉控制面自己已有的资源版本，控制面只需要补发差异。
- 通配订阅用特殊名字 `*`。

`xdstp://` 结构化命名、按需加载（on-demand CDS、VHDS）等新特性只在 Delta 上支持。

## ADS 与更新顺序

如果 CDS、EDS、LDS、RDS 各自走独立的 gRPC 流（可能连到不同的控制面实例），就无法保证它们之间的顺序。一个典型问题：RDS 先到，路由引用了一个新集群，但 CDS 还没把这个集群下发，请求就会 503（`NC`）。

**ADS（Aggregated Discovery Service）** 把所有资源类型放在同一个 gRPC 流上，控制面可以控制下发顺序。xDS 协议文档建议的"先建后拆"（make-before-break）顺序是：

1. CDS 更新（如果有）。
2. EDS 更新（新集群的端点）。
3. LDS 更新。
4. RDS 更新（新 listener 引用的路由）。
5. VHDS 更新。
6. 删除不再被引用的旧集群和旧端点（再推一次 CDS/EDS）。

### Warming 与 Envoy 的配合

Envoy 这一侧也有配合机制，让顺序问题不那么致命：

- **集群 warming**：新的 EDS 集群在收到第一次 EDS 响应之前处于 warming 状态，不会被 router 使用（但对 router 来说集群"不存在"，请求依然会失败）。
- **listener warming**：新 listener 在它依赖的 RDS 等资源到达之前不会开始接流量（见（二））。
- **CDS 更新时暂停 EDS**：Envoy 在处理 CDS 响应期间会暂停 EDS 请求的发送，等新集群都创建好、都发出了 EDS 订阅，再一起恢复，避免发送多次不完整的 EDS 订阅。代码里的 `xds_manager.pause(...)` 和 `ScopedResume` 就是做这个的。
- **`initial_fetch_timeout`**（默认 15 秒）：等待第一次响应的超时。超时后不再阻塞 warming，以没有配置的状态继续（比如 listener 开始接流量，但路由为空）。设为 0 表示无限等待。

## Envoy 内部实现

`source/docs/xds.md` 有一张架构图。核心组件：

{{< mermaid >}}
graph TB
    CDS[CdsApiImpl] --> S1[Subscription]
    EDS[EdsClusterImpl] --> S2[Subscription]
    RDS[RdsRouteConfigSubscription] --> S3[Subscription]
    S1 --> MUX[GrpcMux]
    S2 --> MUX
    S3 --> MUX
    MUX --> WM[WatchMap<br/>按 type URL 管理 watch]
    MUX --> SS[SubscriptionState<br/>SotW 或 Delta]
    MUX --> GS[GrpcStream]
    GS --> CP[(控制面)]
    XM[XdsManager] -.管理.-> MUX
{{< /mermaid >}}

- **`Subscription`**（`envoy/config/subscription.h`）：订阅方看到的接口。订阅方实现 `SubscriptionCallbacks`：
  - `onConfigUpdate(resources, version_info)`：SotW 风格的全量更新。
  - `onConfigUpdate(added, removed, system_version_info)`：Delta 风格的增量更新。
  - `onConfigUpdateFailed(reason, e)`：拉取失败或配置被拒绝。
  
  无论底层是文件、REST、SotW 还是 Delta，订阅方都通过这个接口收到更新。一般来说 SotW 订阅触发全量版本的回调，Delta 订阅触发增量版本的回调，订阅方两个都要实现。

- **`GrpcMux`**：管理一条 gRPC 流，把多个订阅多路复用在上面。ADS 时所有类型共享一个 mux；非 ADS 时每个订阅一个。当前默认的实现是 `source/extensions/config_subscription/grpc/xds_mux/` 下的统一实现（由 `envoy.reloadable_features.unified_mux` 控制，默认开启），它用 `SotwSubscriptionState`、`DeltaSubscriptionState` 区分两种协议。较早的 `GrpcMuxImpl`（SotW）和 `NewGrpcMuxImpl`（Delta）两套实现仍在代码里，`source/docs/xds.md` 的描述是以它们为准写的。

- **`WatchMap`**：同一类型可能有多个订阅者订阅不同的资源（比如多个 EDS 集群）。`WatchMap` 维护"资源名 → 订阅者"的映射，向控制面订阅所有订阅者的并集，收到更新后分发给对应的订阅者。

- **`XdsManager`**（`source/common/config/xds_manager_impl.cc`）：较新引入的统一入口，管理 ADS mux、xDS 的暂停与恢复，以及多控制面、故障转移（xDS failover）等功能。

- **配置的应用**：订阅方在 `onConfigUpdate()` 里解析资源、做校验，**抛异常或返回错误状态**就会触发 NACK。校验通过后，在主线程构建新的不可变配置对象，再通过 ThreadLocal 分发到 worker。

### 写一个 xDS 订阅方

如果你的扩展需要从 xDS 获取某种资源（比如自定义的配置类型），基本步骤是：

1. 定义资源的 proto。
2. 通过 `context.serverFactoryContext().xdsManager().subscriptionFactory().subscriptionFromConfigSource(...)` 创建订阅（具体签名以源码为准）。
3. 实现 `SubscriptionCallbacks`，在 `onConfigUpdate` 里解析、校验、应用。
4. 注册一个 init target，第一次更新到达（或失败）时调用 `ready()`，否则会阻塞 listener 或 server 的初始化。
5. 处理 `onConfigUpdateFailed`：区分"连接失败"（保留旧配置）和"配置被拒绝"（NACK）。

大多数情况下不需要这么做：如果只是想让某个 filter 的配置能动态更新，直接用 ECDS 就可以了，filter 本身不需要任何改动。

## 调试 xDS

### Admin 接口

- `GET /config_dump`：所有当前生效的配置，按 `static_*`、`dynamic_active_*`、`dynamic_warming_*` 分类，带版本号和最后更新时间。加 `?include_eds` 包含 EDS；`?resource=dynamic_active_clusters` 只看某一类；`?mask=` 只输出部分字段；`?name_regex=` 按名字过滤。
- 被 NACK 的资源在 config dump 里有 `error_state` 字段，记录了最后一次被拒绝的版本和原因。
- `GET /clusters`：每个集群的 host 和健康状态。
- `GET /init_dump`：还没就绪的 init target。

### Stats

每个订阅都有一组 stats（比如 `cluster_manager.cds.*`、`listener_manager.lds.*`、`http.<prefix>.rds.<route_config_name>.*`）：

- `update_attempt`、`update_success`、`update_rejected`（被 NACK）、`update_failure`（拉取失败）
- `update_time`、`update_duration`：最后一次更新的时间和耗时
- `version_text`：当前版本（text readout）
- `init_fetch_timeout`：初始拉取超时的次数

控制面连接状态：`control_plane.connected_state`（gauge，1 表示已连接）、`control_plane.rate_limit_enforced`、`control_plane.pending_requests`。

### 日志

把 `config` 组件的日志级别调到 debug（`/logging?config=debug`），能看到每一个 xDS 请求和响应的摘要。

### 控制面实现

写控制面通常用现成的库：Go 的 [go-control-plane](https://github.com/envoyproxy/go-control-plane)（提供 snapshot cache，同时支持 SotW 和 Delta）、Java 的 java-control-plane。本地调试 Envoy 的 xDS 行为，也可以直接用 go-control-plane 写一个小控制面。

## 小结

- API 在 `api/` 下，只有 v3，不做破坏性变更。扩展配置统一用 `TypedExtensionConfig`，按 type URL 查找工厂。
- SotW 每次下发完整状态（LDS/CDS 必须全量），Delta 只下发变化；`xdstp://` 等新特性只支持 Delta。
- ACK/NACK 通过 `version_info` 和 `response_nonce` 表达，NACK 时 Envoy 继续使用旧配置。
- ADS 用一条流保证顺序，推荐顺序是 CDS → EDS → LDS → RDS，最后删除旧资源。
- Envoy 内部用统一的 `Subscription` 接口屏蔽传输差异，`GrpcMux` 管理流，`WatchMap` 合并多个订阅者。
- 调试用 `/config_dump`（看 `error_state`）、订阅的 stats 和 `config` 组件的 debug 日志。

## 参考资料

- [xDS REST and gRPC protocol](https://www.envoyproxy.io/docs/envoy/latest/api-docs/xds_protocol)
- [xDS API overview](https://www.envoyproxy.io/docs/envoy/latest/configuration/overview/xds_api)
- [source/docs/xds.md](https://github.com/envoyproxy/envoy/blob/main/source/docs/xds.md)
- [api/STYLE.md](https://github.com/envoyproxy/envoy/blob/main/api/STYLE.md)、[api/CONTRIBUTING.md](https://github.com/envoyproxy/envoy/blob/main/api/CONTRIBUTING.md)
- [go-control-plane](https://github.com/envoyproxy/go-control-plane)

上一篇：[Envoy 开发者指南（九）：连接池]({{< relref "envoy-dev-09-conn-pool" >}})
下一篇：[Envoy 开发者指南（十一）：扩展机制与写一个 HTTP Filter]({{< relref "envoy-dev-11-extensions" >}})
