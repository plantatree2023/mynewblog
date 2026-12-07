---
weight: 4
title: "Envoy 开发者指南（四）：HTTP 连接管理器与编解码器"
date: 2026-12-07T08:12:00+08:00
lastmod: 2026-12-07T08:12:00+08:00
draft: false
author: "种树者"
description: "HTTP connection manager 如何把字节流变成 HTTP 请求：codec 抽象与 HTTP/1、HTTP/2、HTTP/3 的实现、ActiveStream 与 FilterManager、header map、超时体系、local reply、请求 ID 与 XFF、access log"
images: []

tags: ["Envoy", "Envoy 源码", "HTTP"]
categories: ["云原生"]

lightgallery: true
---

HTTP connection manager（HCM，`envoy.filters.network.http_connection_manager`）是 Envoy 最重要的一个 network filter，它把 L4 字节流变成 L7 的 HTTP 请求，再交给 HTTP filter 链处理。这一篇讲 HCM 本身：codec、stream 对象、header map、超时、local reply 等。HTTP filter 的 API 放在下一篇。

<!--more-->

## HCM 在哪里

虽然 HCM 在配置里是一个 network filter，它的代码却在 `source/common/http/` 下，而不在 `source/extensions/filters/network/` 下（那里只有配置工厂）。原因是 HCM 太核心了，被视为"不可能被编译掉的扩展"。主要文件：

| 文件 | 内容 |
| - | - |
| `conn_manager_impl.{h,cc}` | `ConnectionManagerImpl`：network filter 本体，管理连接上的所有 stream |
| `filter_manager.{h,cc}` | `FilterManager`、`DownstreamFilterManager`：HTTP filter 链的迭代逻辑 |
| `conn_manager_utility.{h,cc}` | 请求头的预处理：XFF、request ID、路径规范化等 |
| `http1/`、`http2/`、`http3/` | 各协议的 codec |
| `header_map_impl.{h,cc}` | header map 实现 |
| `source/extensions/filters/network/http_connection_manager/config.cc` | 配置解析，生成 `HttpConnectionManagerConfig` |

## 总体结构

{{< mermaid >}}
graph LR
    subgraph Conn[一个下游连接]
        NC[Network::Connection] --> CMI[ConnectionManagerImpl<br/>ReadFilter]
        CMI --> CODEC[ServerConnection<br/>codec]
        CODEC -- newStream --> S1[ActiveStream 1]
        CODEC -- newStream --> S2[ActiveStream 2]
        S1 --> FM1[DownstreamFilterManager<br/>HTTP filter 实例链]
        S2 --> FM2[DownstreamFilterManager<br/>HTTP filter 实例链]
    end
{{< /mermaid >}}

- `ConnectionManagerImpl` 每个连接一个，`onData()` 里把字节交给 codec 的 `dispatch()`。
- codec 解析出新请求时，回调 `ServerConnectionCallbacks::newStream(ResponseEncoder&)`，HCM 创建一个 `ActiveStream`，把它作为 `RequestDecoder` 返回给 codec。
- codec 继续解析，依次回调 `RequestDecoder` 的 `decodeHeaders`、`decodeData`、`decodeTrailers`。`ActiveStream` 把它们交给自己的 `FilterManager`，开始跑 HTTP filter 链。
- 响应时，filter 链最终调用 `ResponseEncoder` 的 `encodeHeaders`、`encodeData`，codec 把它们序列化成线上格式写回连接。

HTTP/1.1 一个连接上同时只有一个 stream（pipelining 的请求会排队），HTTP/2 和 HTTP/3 一个连接上可以有很多并发的 stream，每个 stream 一个 `ActiveStream`、一条独立的 filter 链。

## Codec

### 抽象

codec 的接口在 `envoy/http/codec.h`：

- `Connection::dispatch(Buffer::Instance& data)`：喂入字节，返回 `Http::Status`。解析错误不抛异常，而是返回错误状态（`codecProtocolError`、`bufferFloodError` 等），HCM 据此关闭连接。
- `ServerConnectionCallbacks::newStream()`：新请求到来。
- `StreamEncoder` / `StreamDecoder`：一个 stream 两个方向的编解码。
- `Stream`：stream 级的操作，比如 `resetStream()`、`readDisable()`、`addCallbacks()`（监听 reset 事件和水位事件）。

codec 是**协议无关**的抽象：HCM 和 HTTP filter 看到的都是统一的 `RequestHeaderMap`、`Buffer::Instance`、`RequestTrailerMap`，不关心底层是 HTTP/1 还是 HTTP/2。

### 各协议的实现

| 协议 | 实现 | 说明 |
| - | - | - |
| HTTP/1.1 | `http1/codec_impl.cc` + `BalsaParser` | 解析器是 QUICHE 里的 Balsa。早期用的 `http-parser` 已经退役，API 里的 `use_balsa_parser` 字段也已标为废弃 |
| HTTP/2 | `http2/codec_impl.cc` + nghttp2 或 oghttp2 | 默认 nghttp2。oghttp2（QUICHE 里的 HTTP/2 实现）由 `envoy.reloadable_features.http2_use_oghttp2` 控制，目前默认关闭，原因是性能还没追平 nghttp2 |
| HTTP/3 | `source/common/quic/` + QUICHE | QUIC 和 HTTP/3 都来自 QUICHE，Envoy 做了适配层 |

`codec_type: AUTO` 时，HCM 根据连接的前几个字节判断协议：TLS 连接看 ALPN（`h2` 还是 `http/1.1`），明文连接看是否以 HTTP/2 的连接前言（`PRI * HTTP/2.0`）开头。

### 协议之间的差异，filter 开发者要知道的

虽然 codec 屏蔽了大部分差异，但有几处差异会漏到 filter 里：

- **伪头**。所有协议在 Envoy 内部都用 `:method`、`:path`、`:authority`、`:scheme` 表示。HTTP/1 的 `Host` 头会被转换为 `:authority`，响应时再转回来。所以 filter 里应该用 `headers.getHostValue()`（对应 `:authority`），而不是去找 `host` 头。
- **header 名一律小写**。HTTP/1 下的原始大小写默认会丢失。需要保留大小写的场景，要配置 `header_key_format` 的 `stateful_formatter`（比如 `preserve_case`）。
- **`Connection`、`Keep-Alive`、`Transfer-Encoding`、`Upgrade` 等逐跳头**会被 HCM 去掉（或在 HTTP/2 中本来就不允许）。
- **`end_stream` 的位置**。HTTP/1 没有 trailer 时，body 的最后一块带 `end_stream = true`；HTTP/2 可能先收到所有 DATA，最后收到一个空的 END_STREAM DATA 帧，filter 会看到一次 `decodeData(empty_buffer, true)`。所以 filter 不能假设"最后一次 `decodeData` 一定有数据"。
- **CONNECT 和 Upgrade**。WebSocket 在 HTTP/1 上是 `Upgrade: websocket`，在 HTTP/2 上是扩展 CONNECT（`:protocol: websocket`）。Envoy 会在两者之间做转换，filter 看到的形式取决于下游协议。

### Codec 层的防护

codec 是直接面对不可信流量的第一道代码，有很多安全相关的保护：

- **header 大小和数量**：`max_request_headers_kb`（默认 60 KiB）、`max_headers_count`（默认 100）。超出时 HTTP/1 返回 431，HTTP/2 重置 stream。
- **HTTP/2 洪泛保护**：限制出站帧队列（`max_outbound_frames`）、控制帧数量、空 DATA 帧数量、被对端重置的 stream 比例等，防御 Rapid Reset 等攻击。
- **HTTP/1 请求走私**：同时出现 `Content-Length` 和 `Transfer-Encoding` 默认被拒绝；`Transfer-Encoding` 只接受 `chunked`。
- **header 值校验**：非法字符（比如 NUL、CR、LF）会导致请求被拒。

修改 codec 时，任何放宽校验的改动都必须用 runtime 开关保护，并且要经过安全方面的评审。

## ActiveStream 与 FilterManager

### ActiveStream

`ConnectionManagerImpl::ActiveStream` 代表一个下游请求，它实现了：

- `RequestDecoder`：接收 codec 解出来的请求。
- `FilterManagerCallbacks`：给 `FilterManager` 回调，比如"filter 链编码出了响应头，请写给 codec"。
- `Tracing::Config`、`ScopeTrackedObject` 等辅助接口。

`ActiveStream` 持有：

- 一个 `DownstreamFilterManager`，管理 filter 实例链和迭代状态。
- 本次请求的路由缓存（`cached_route_`）和集群信息缓存（`cached_cluster_info_`）。
- 本次请求的路由配置快照（`snapped_route_config_`），**请求开始时拍下快照，整个请求期间不变**。
- `StreamInfo`：请求的所有元信息（时间戳、字节数、上游 host、响应标志、filter state、dynamic metadata），最后被 access log 使用。
- 各种 timer：stream idle timer、request timer、max stream duration timer 等。

### 请求头的预处理

`ActiveStream::decodeHeaders()` 在交给 filter 链之前，会做一系列预处理（大多在 `ConnectionManagerUtility` 里）：

1. **校验**：缺少必需的伪头、HTTP/1.0 没有 Host 等情况直接回 local reply。
2. **路径规范化**：`normalize_path`、`merge_slashes`、`path_with_escaped_slashes_action`。这些对安全至关重要：鉴权 filter 看到的路径必须和路由匹配、上游看到的路径一致，否则会出现绕过。
3. **XFF 和下游地址**：`use_remote_address`、`xff_num_trusted_hops` 决定 Envoy 认为的"客户端真实地址"，结果写进 `StreamInfo` 的 downstream address。下游 RBAC、限流用的都是这个地址。也可以用 `original_ip_detection_extensions` 插件化。
4. **内部请求判断**：根据下游地址判断是不是内部请求，决定是否清理 `x-envoy-*` 头（不可信的外部请求不允许携带 `x-envoy-retry-on` 等控制头）。
5. **request ID**：没有 `x-request-id` 时生成一个（默认是 UUID，由 `request_id_extension` 决定），并据此决定 tracing 采样。
6. **创建 filter 链**：按 HCM 配置的 `http_filters` 列表调用每个 filter 的工厂函数，创建本请求的 filter 实例。

### FilterManager

`FilterManager` 负责 filter 链的迭代：按顺序调用 decoder filter、根据返回状态决定是否继续、在 filter 停止时缓存数据、在 `continueDecoding()` 时从停下的位置继续。它的语义是（五）的核心内容，这里只说结构：

- `decoder_filters_`：所有 decoder filter 的包装（`ActiveStreamDecoderFilter`），按配置顺序。
- `encoder_filters_`：所有 encoder filter 的包装（`ActiveStreamEncoderFilter`），**按配置的逆序**。
- 一个实现了 `StreamFilter`（同时是 decoder 和 encoder）的 filter 会同时出现在两个列表里，但它是**同一个对象**，所以 decode 阶段保存的成员变量在 encode 阶段可以直接用。
- filter 拿到的 `StreamDecoderFilterCallbacks` 就是对应的 `ActiveStreamDecoderFilter` 对象本身。

## Header map

HTTP filter 里最常打交道的就是 header map。实现在 `header_map_impl.cc`，设计文档在 `source/docs/header_map.md`：

- 四种类型：`RequestHeaderMap`、`RequestTrailerMap`、`ResponseHeaderMap`、`ResponseTrailerMap`。
- 内部是一个按插入顺序排列的链表（伪头始终在最前面），超过一定数量后再加一个哈希表做加速。
- **常用头有 O(1) 的直接访问**：比如 `headers.Path()`、`headers.getMethodValue()`、`headers.setReferenceKey(...)`。这些"内联头"在编译时注册，访问时直接拿指针，不需要按名字查找。扩展也可以通过 `CustomInlineHeaderRegistry` 注册自己的内联头。
- **按名字访问**用 `Http::LowerCaseString`：`headers.get(Http::LowerCaseString("x-foo"))` 返回一个 `GetResult`，因为同名头可能有多个。

几个 API 上的细节：

```cpp
// LowerCaseString 构造时会把字符串转小写，有开销。频繁使用的头名应该定义成静态常量：
const Http::LowerCaseString& myHeader() {
  CONSTRUCT_ON_FIRST_USE(Http::LowerCaseString, "x-my-header");
}

// get 返回所有同名头
const auto result = headers.get(myHeader());
if (!result.empty()) {
  absl::string_view v = result[0]->value().getStringView();
}

// 设置
headers.setCopy(myHeader(), "value");          // 替换已有的
headers.addCopy(myHeader(), "value");          // 追加一个新的同名头
headers.setReferenceKey(myHeader(), "value");  // key 引用静态字符串，避免拷贝
headers.remove(myHeader());
```

注意 `setReference*` 系列的 key 或 value 只保存引用，传入的字符串必须比 header map 活得长，通常只用于静态常量。

## 超时体系

HCM 和 router 里的超时很多，经常让人混淆。按作用对象分：

| 超时 | 配置位置 | 默认 | 作用 |
| - | - | - | - |
| `idle_timeout` | HCM `common_http_protocol_options` | 1 小时 | 连接上没有活跃 stream 的时间超过它，关闭连接 |
| `max_connection_duration` | HCM `common_http_protocol_options` | 不限 | 连接最长存活时间，到期后 drain |
| `request_headers_timeout` | HCM | 关闭 | 从连接建立（或上一个请求结束）到收完请求头的时间 |
| `request_timeout` | HCM | 关闭 | 从 stream 开始到收完**整个请求**的时间 |
| `stream_idle_timeout` | HCM，可被路由的 `idle_timeout` 覆盖 | 5 分钟 | stream 上两次事件（收发 header 或 data）之间的最长间隔 |
| `max_stream_duration` | HCM `common_http_protocol_options` 或路由 | 不限 | stream 最长存活时间 |
| `drain_timeout` | HCM | 5 秒 | HTTP/2/3 drain 时，第一个 GOAWAY 和最终 GOAWAY 之间的宽限期 |
| `delayed_close_timeout` | HCM | 1 秒 | `FlushWriteAndDelay` 关闭时的等待时间 |
| 路由 `timeout` | 路由 | 15 秒 | 从请求完全收完到上游响应**完全**返回的时间。流式响应要设成 0 |
| `per_try_timeout` | 路由的重试策略 | 不限 | 每次尝试的超时 |
| `per_try_idle_timeout` | 路由的重试策略 | 不限 | 每次尝试中，上游两次数据之间的最长间隔 |

最常见的坑：**路由的 `timeout` 默认 15 秒**，计时从请求收完开始，到上游响应结束为止。gRPC 服务端流、SSE、大文件下载这类长时间的响应，如果不把它设成 0（或者对 gRPC 用 `grpc-timeout` 头配合 `max_grpc_timeout`），15 秒后就会被 504 掐断。

## Local reply

很多情况下 Envoy 要自己生成响应而不是转发到上游：路由不存在（404）、鉴权失败（403）、上游连接失败（503）、超时（504）等。这些统称为 **local reply**，由 `sendLocalReply()` 生成。

- filter 里调用 `decoder_callbacks_->sendLocalReply(code, body, modify_headers, grpc_status, details)`。
- `details` 是一个简短的字符串（比如 `"ext_authz_denied"`），会写进 `StreamInfo` 的 `responseCodeDetails`，可以在 access log 里用 `%RESPONSE_CODE_DETAILS%` 打出来。**每个 local reply 都应该有一个唯一的 details**，线上排查时，这是区分"同样是 403，到底是哪个 filter、因为什么原因回的"的唯一线索。
- gRPC 请求（`content-type: application/grpc`）的 local reply 会被自动转换成 HTTP 200 + `grpc-status` trailer 的形式（实际是 trailers-only 响应）。
- HCM 配置的 `local_reply_config` 可以按条件统一改写 local reply 的状态码和 body 格式（比如统一成 JSON）。
- filter 可以实现 `onLocalReply()`，在任何 local reply 发出前得到通知，甚至把它变成 stream reset。

**local reply 也要经过 encoder filter 链**。如果 filter A 在 decode 阶段调用了 `sendLocalReply()`，那么这个响应会从 A 开始往回经过 A 之前的 encoder filter（A 之后的 filter 根本还没见过这个请求，所以不会调用它们）。

## Access log

HCM 在 stream 结束时（`ActiveStream` 析构前）调用所有 access log handler。几个细节：

- access log 的数据全部来自 `StreamInfo` 和请求/响应头，所以想在 access log 里输出什么，就在处理过程中写进 filter state 或 dynamic metadata，再用 `%FILTER_STATE(...)%`、`%DYNAMIC_METADATA(...)%` 输出。
- 长连接、长 stream（比如 gRPC 流）只在结束时写一条日志可能不够，HCM 支持 `access_log_flush_interval` 定期写、`flush_access_log_on_new_request` 在请求开始时写。
- filter 本身也可以通过 `FilterChainFactoryCallbacks::addAccessLogHandler()` 注册一个 access log handler，在请求结束时拿到完整的请求信息，这是实现"请求结束后上报"类功能的常用方式。
- 文件 access log 由专门的刷写线程写盘，不会阻塞 worker。但如果磁盘写不过来，内存 buffer 会增长。

## 小结

- HCM 是一个 network filter，代码在 `source/common/http/`。它把字节交给 codec，codec 每解出一个请求就创建一个 `ActiveStream`。
- HTTP/1 用 Balsa，HTTP/2 默认用 nghttp2，HTTP/3 用 QUICHE。codec 统一了伪头和小写的 header 名，但 `end_stream` 的分布、Upgrade 的形式等差异会漏到 filter 里。
- `ActiveStream` 持有 filter 链、路由快照和 `StreamInfo`；decoder filter 正序调用，encoder filter 逆序调用。
- 超时很多，最容易踩坑的是路由默认 15 秒的 `timeout`。
- 每个 local reply 都要有清楚的 `details`。

## 参考资料

- [HTTP connection management](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/http/http_connection_management)
- [HTTP connection manager 配置参考](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_conn_man/http_conn_man)
- [超时的 FAQ](https://www.envoyproxy.io/docs/envoy/latest/faq/configuration/timeouts)
- [source/docs/header_map.md](https://github.com/envoyproxy/envoy/blob/main/source/docs/header_map.md)
- 源码：`envoy/http/codec.h`、`source/common/http/conn_manager_impl.cc`、`source/common/http/filter_manager.cc`

上一篇：[Envoy 开发者指南（三）：监听器、连接与 L4 过滤器]({{< relref "envoy-dev-03-listener" >}})
下一篇：[Envoy 开发者指南（五）：HTTP 过滤器链 API]({{< relref "envoy-dev-05-http-filter" >}})
