---
weight: 4
title: "Envoy 开发者指南（五）：HTTP 过滤器链 API"
date: 2026-12-07T08:15:00+08:00
lastmod: 2026-12-07T08:15:00+08:00
draft: false
author: "种树者"
description: "深入 Envoy HTTP filter 的接口：生命周期、各种返回状态的准确语义、缓冲与注入数据、异步 filter 的正确写法、per-route 配置、路由缓存、filter state 与 dynamic metadata、upstream filter，以及常见的坑"
images: []

tags: ["Envoy", "Envoy 源码", "Envoy Filter"]
categories: ["云原生"]

lightgallery: true
---

HTTP filter 是 Envoy 开发者写得最多的代码。它的接口看起来不复杂，就是 `decodeHeaders`、`decodeData`、`encodeHeaders` 这几个函数，但返回状态之间的细微差别、异步继续的时机、数据缓冲的归属，每一个弄错都会导致请求卡住、数据丢失或者崩溃。这一篇把这些语义讲清楚。

<!--more-->

## 接口全貌

接口都在 `envoy/http/filter.h`：

```cpp
class StreamFilterBase {
  virtual void onStreamComplete() {}            // stream 结束，access log 之前
  virtual void onDestroy() PURE;                // filter 即将销毁，清理异步资源
  virtual LocalErrorStatus onLocalReply(const LocalReplyData&);  // 任何 local reply 发出前
  // ...
};

class StreamDecoderFilter : public virtual StreamFilterBase {
  virtual FilterHeadersStatus decodeHeaders(RequestHeaderMap& headers, bool end_stream) PURE;
  virtual FilterDataStatus decodeData(Buffer::Instance& data, bool end_stream) PURE;
  virtual FilterTrailersStatus decodeTrailers(RequestTrailerMap& trailers) PURE;
  virtual FilterMetadataStatus decodeMetadata(MetadataMap& metadata_map);
  virtual void setDecoderFilterCallbacks(StreamDecoderFilterCallbacks& callbacks) PURE;
  virtual void decodeComplete() {}
};

class StreamEncoderFilter : public virtual StreamFilterBase {
  virtual Filter1xxHeadersStatus encode1xxHeaders(ResponseHeaderMap& headers) PURE;
  virtual FilterHeadersStatus encodeHeaders(ResponseHeaderMap& headers, bool end_stream) PURE;
  virtual FilterDataStatus encodeData(Buffer::Instance& data, bool end_stream) PURE;
  virtual FilterTrailersStatus encodeTrailers(ResponseTrailerMap& trailers) PURE;
  virtual FilterMetadataStatus encodeMetadata(MetadataMap& metadata_map) PURE;
  virtual void setEncoderFilterCallbacks(StreamEncoderFilterCallbacks& callbacks) PURE;
  virtual void encodeComplete() {}
};

class StreamFilter : public virtual StreamDecoderFilter, public virtual StreamEncoderFilter {};
```

实际写 filter 时，通常继承 `source/extensions/filters/http/common/pass_through_filter.h` 里的 `PassThroughDecoderFilter`、`PassThroughEncoderFilter` 或 `PassThroughFilter`：它们把所有方法默认实现为"直接 Continue"，你只需要覆盖关心的方法。

## 生命周期

一个 filter 实例只服务**一个请求**（一个 stream）：

{{< mermaid >}}
sequenceDiagram
    participant HCM as HCM / FilterManager
    participant F as Filter 实例
    HCM->>F: 工厂回调 FilterFactoryCb 创建实例
    HCM->>F: setDecoderFilterCallbacks / setEncoderFilterCallbacks
    HCM->>F: decodeHeaders
    HCM->>F: decodeData（0 到多次）
    HCM->>F: decodeTrailers（可选）
    HCM->>F: decodeComplete
    HCM->>F: encodeHeaders
    HCM->>F: encodeData（0 到多次）
    HCM->>F: encodeTrailers（可选）
    HCM->>F: encodeComplete
    HCM->>F: onStreamComplete
    Note over HCM: 写 access log
    HCM->>F: onDestroy
    Note over F: deferredDelete，稍后析构
{{< /mermaid >}}

要点：

- **decode 和 encode 不一定严格先后**。上游可能在请求还没发完时就返回响应（比如上游直接回 413），这时 `encodeHeaders` 会在 `decodeData` 还在进行时被调用。filter 不能假设"encode 时请求一定已经收完"。
- **`onDestroy()` 一定会被调用**，无论请求正常结束、被 reset 还是连接断开。这是取消异步操作、释放资源的唯一可靠位置。
- **`onDestroy()` 之后不能再用 callbacks**。即使你的异步回调在 `onDestroy()` 之后才被执行（因为它在 `onDestroy` 之前已经 post 到了队列），也不能再调用 `continueDecoding()` 之类的方法。
- 一个 `StreamFilter` 在 decoder 链和 encoder 链里是**同一个对象**，在 `decodeHeaders` 里保存的成员，`encodeHeaders` 里可以直接用。

## 返回状态的准确语义

这是本篇最重要的部分。

### FilterHeadersStatus

| 返回值 | 含义 |
| - | - |
| `Continue` | headers 继续传给下一个 filter |
| `StopIteration` | headers 停在这里。**后续的 data 仍然会调用本 filter 的 `decodeData`**，由 `decodeData` 的返回值决定是否继续 |
| `StopAllIterationAndBuffer` | headers、data、trailers **都停在本 filter 之前**，本 filter 的 `decodeData` 也不会被调用，data 被 HCM 缓冲。直到调用 `continueDecoding()` |
| `StopAllIterationAndWatermark` | 同上，但缓冲超过 buffer limit 时触发水位反压而不是报错 |
| `ContinueAndDontEndStream` | headers 继续往下传，但即使 `end_stream = true` 也不结束 stream。用于给一个没有 body 的请求加 body，之后要用 `injectDecodedDataToFilterChain()` 注入 |

`StopIteration` 和 `StopAllIteration*` 的区别最容易混淆：

- 返回 `StopIteration` 后，请求 body 到达时**仍然会调用本 filter 的 `decodeData`**。如果 `decodeData` 返回 `Continue`，那么 headers 会**先**被传给下一个 filter，然后才是 data。也就是说，`decodeData` 返回 `Continue` 会隐式地"放行"之前停住的 headers。
- 返回 `StopAllIterationAndBuffer` 后，本 filter 的 `decodeData` 不会被调用，所有数据由 HCM 替你缓冲，**只能**通过 `continueDecoding()` 恢复。

典型用法：

- 等外部鉴权结果、只需要看 headers 的 filter（比如只按 headers 鉴权的 `ext_authz`）：`decodeHeaders` 返回 `StopAllIterationAndWatermark`，结果回来后 `continueDecoding()`。
- 需要看完整 body 才能决定的 filter：`decodeHeaders` 返回 `StopIteration`，`decodeData` 在 `end_stream = false` 时返回 `StopIterationAndBuffer`，在 `end_stream = true` 时处理完整 body。

### FilterDataStatus

| 返回值 | 含义 |
| - | - |
| `Continue` | data 继续往下传。如果 headers 之前停住了，先传 headers。之前缓冲的数据会和本次 data 一起传 |
| `StopIterationAndBuffer` | 本次 data 被 HCM 缓冲，不往下传。下次 `decodeData` 拿到的是**新到达**的数据，不是累积的数据。超过 buffer limit 时，请求方向回 413，响应方向回 500 |
| `StopIterationAndWatermark` | 同样缓冲，但超过 buffer limit 时触发水位反压（暂停读下游），而不是报错。适合"暂时不能处理，但能流式处理"的场景 |
| `StopIterationNoBuffer` | 不往下传，也不缓冲。filter 自己负责保存数据（比如移走了 `data`）|

`StopIterationAndBuffer` 的一个细节：**每次 `decodeData` 的参数 `data` 只是新到的那一块**。要看已经缓冲的全部数据，用 `decoder_callbacks_->decodingBuffer()`。在 `end_stream = true` 时处理完整 body 的标准写法是：

```cpp
Http::FilterDataStatus MyFilter::decodeData(Buffer::Instance& data, bool end_stream) {
  if (!end_stream) {
    return Http::FilterDataStatus::StopIterationAndBuffer;
  }
  // 把这最后一块也加入缓冲，然后处理整个 body
  decoder_callbacks_->addDecodedData(data, false);
  const Buffer::Instance* body = decoder_callbacks_->decodingBuffer();
  process(*body);
  return Http::FilterDataStatus::Continue;
}
```

修改已缓冲的 body 用 `modifyDecodingBuffer([](Buffer::Instance& buf) { ... })`。如果修改了 body 长度，记得同步更新或删除 `content-length` 头（前提是 headers 还没有被放行）。

{{< admonition warning "缓冲语义正在变化" >}}
当前 main 分支有一个默认关闭的 runtime 开关 `envoy.reloadable_features.filter_manager_per_filter_buffer`。开启后，每个 filter 停住的数据会放在**它自己的** buffer 里，而不是整个 stream 共享的 buffer，`decodingBuffer()`/`encodingBuffer()` 只返回调用者自己持有的数据；返回 `StopIterationNoBuffer` 时，留在 frame 里的数据会被丢弃，filter 必须自己把数据移走。源码注释里写着计划在树外扩展适配后把它默认打开。如果你的 filter 依赖"读取别的 filter 缓冲的数据"，现在就要开始适配。
{{< /admonition >}}

### FilterTrailersStatus 与 trailers

- `Continue` / `StopIteration`，语义和 headers 类似。
- **想给一个没有 trailer 的请求加 trailer**，只能在**最后一次** `decodeData`（`end_stream = true`）里调用 `decoder_callbacks_->addDecodedTrailers()`。在其他地方调用会断言失败。
- 如果请求有 trailers，最后一次 `decodeData` 的 `end_stream` 是 `false`，然后会调用 `decodeTrailers`。所以"在 `end_stream` 时处理完整 body"的 filter 要**同时**在 `decodeTrailers` 里处理一次，否则带 trailer 的请求（比如 gRPC）永远等不到 `end_stream = true`。这是一个非常常见的 bug。

### Metadata

`decodeMetadata`/`encodeMetadata` 处理 HTTP/2 的 METADATA 帧（Envoy 的扩展，不是标准协议）。它们**不能**停止迭代，只能返回 `Continue`、`ContinueAll` 或在 local reply 时返回 `StopIterationForLocalReply`。日常开发很少用到。

## 恢复迭代

`continueDecoding()` / `continueEncoding()` 让迭代从**调用者的下一个 filter** 继续，把之前停在这里的 headers、缓冲的 data、trailers 依次传下去。

规则：

1. **只能在 filter 之前返回了 Stop 状态之后调用**。在 Continue 之后调用会触发断言。
2. **不能在 `decodeHeaders` 等回调的同步调用栈里调用自己的 `continueDecoding()`**，然后又返回 Stop。这正是异步 filter 最常见的 bug，见下文。
3. **在 `onDestroy()` 之后不能调用**。

## 修改 headers 的时机

一个经常被问到的问题："我能在 `decodeData` 里根据 body 内容修改请求头吗？"

答案是：**只有在 headers 还没被放行时才行**。headers 一旦被传给下一个 filter（最终被 router 编码发往上游），再修改就没有意义了（修改了内存里的对象，但已经发出去了）。

所以，需要根据 body 改 headers 的 filter：

1. `decodeHeaders` 返回 `StopIteration`（停住 headers，但继续接收 data）。
2. `decodeData` 返回 `StopIterationAndBuffer` 直到 `end_stream`。
3. 在最后一次 `decodeData` 里，通过 `decoder_callbacks_->requestHeaders()` 拿到 headers 修改，然后返回 `Continue`。

响应方向同理。注意这种 filter 会缓冲整个 body，要确认 buffer limit 足够，并考虑大 body 的内存影响。

## Local reply

在 decode 阶段直接返回响应：

```cpp
Http::FilterHeadersStatus MyFilter::decodeHeaders(Http::RequestHeaderMap& headers, bool) {
  if (!isAllowed(headers)) {
    decoder_callbacks_->sendLocalReply(
        Http::Code::Forbidden, "access denied",
        [](Http::ResponseHeaderMap& h) { h.addCopy(Http::LowerCaseString("x-denied-by"), "my_filter"); },
        std::nullopt,                       // gRPC status，nullopt 表示按 HTTP 状态码映射
        "my_filter_denied");                // details，写入 %RESPONSE_CODE_DETAILS%
    return Http::FilterHeadersStatus::StopIteration;
  }
  return Http::FilterHeadersStatus::Continue;
}
```

要点：

- 调用 `sendLocalReply()` 之后，**必须**返回 Stop 状态（headers 返回 `StopIteration`，data 返回 `StopIterationNoBuffer`）。
- `sendLocalReply()` 内部会同步地走 encoder filter 链，所以调用它之后，你的 filter 的 `encodeHeaders` 可能**已经被调用了**（如果你的 filter 也是 encoder）。
- 如果响应已经开始发送（response headers 已经发出），`sendLocalReply()` 不能再发一个新的响应，只能 reset stream。

## 异步 filter 的正确写法

以一个"调用外部服务决定是否放行"的 filter 为例，用 Envoy 的 `Http::AsyncClient`：

```cpp
class AsyncCheckFilter : public Http::PassThroughDecoderFilter,
                         public Http::AsyncClient::Callbacks,
                         Logger::Loggable<Logger::Id::filter> {
public:
  Http::FilterHeadersStatus decodeHeaders(Http::RequestHeaderMap& headers, bool) override {
    state_ = State::Calling;
    initiating_call_ = true;
    request_ = config_->client().send(buildCheckRequest(headers), *this,
                                      Http::AsyncClient::RequestOptions().setTimeout(timeout_));
    initiating_call_ = false;

    if (state_ == State::Complete) {
      // 回调在 send() 内部同步发生了（比如集群不存在），不要返回 Stop
      return allowed_ ? Http::FilterHeadersStatus::Continue
                      : Http::FilterHeadersStatus::StopIteration;  // 已 sendLocalReply
    }
    return Http::FilterHeadersStatus::StopAllIterationAndWatermark;
  }

  // AsyncClient::Callbacks
  void onSuccess(const Http::AsyncClient::Request&, Http::ResponseMessagePtr&& response) override {
    request_ = nullptr;
    state_ = State::Complete;
    allowed_ = Http::Utility::getResponseStatus(response->headers()) == 200;
    if (!allowed_) {
      decoder_callbacks_->sendLocalReply(Http::Code::Forbidden, "", nullptr, std::nullopt,
                                         "async_check_denied");
      return;
    }
    if (!initiating_call_) {
      decoder_callbacks_->continueDecoding();   // 只有异步回来时才 continue
    }
  }

  void onFailure(const Http::AsyncClient::Request&, Http::AsyncClient::FailureReason) override {
    // 同样要区分同步和异步，并决定 fail open 还是 fail close
  }

  void onBeforeFinalizeUpstreamSpan(Tracing::Span&, const Http::ResponseHeaderMap*) override {}

  void onDestroy() override {
    if (request_ != nullptr) {
      request_->cancel();    // 取消后保证回调不会再被调用
      request_ = nullptr;
    }
  }

private:
  enum class State { NotStarted, Calling, Complete };
  State state_{State::NotStarted};
  bool initiating_call_{false};
  bool allowed_{false};
  Http::AsyncClient::Request* request_{};
  // ...
};
```

这段代码体现了三条原则：

1. **处理同步回调**：`send()` 可能在内部同步调用 `onSuccess`/`onFailure`。这时不能调用 `continueDecoding()`（因为 `decodeHeaders` 还没返回，filter 还没处于 Stop 状态），而应该让 `decodeHeaders` 直接返回 `Continue`。
2. **在 `onDestroy()` 里取消**：客户端断开时，filter 会被销毁，必须取消正在进行的请求，否则回调会访问已销毁的对象。
3. **回调在 worker 线程上**：`AsyncClient` 跑在当前 worker 的 dispatcher 上，回调天然在同一个线程，不需要加锁。

## 路由相关

### 读取路由

```cpp
// route() 返回 OptRef<const Router::Route>，没有匹配到路由时为空
auto route = decoder_callbacks_->route();
if (!route.has_value() || route->routeEntry() == nullptr) {
  // 没有路由，或者是 direct response 路由
}
```

第一次调用 `route()` 时 HCM 才会真正做路由匹配，结果会被缓存在 `ActiveStream` 里。

### 清除路由缓存

如果你的 filter **修改了影响路由匹配的请求头**（比如改了 `:path` 或者加了一个路由按它匹配的头），必须让 HCM 重新匹配：

```cpp
headers.setPath("/new/path");
decoder_callbacks_->downstreamCallbacks()->clearRouteCache();
```

注意 `clearRouteCache()` 在 `downstreamCallbacks()` 上，upstream filter 里没有这个能力（upstream filter 运行时路由已经确定了）。另外，在你的 filter **之前**的 filter 如果已经读过 route（比如读了 per-route 配置），它们拿到的是旧路由，不会受影响。所以改路由的 filter 应该尽量放在 filter 链的前面。

### Per-route 配置

filter 可以支持在路由、虚拟主机、路由表三个层级覆盖配置（`typed_per_filter_config`）。工厂里实现 `createRouteSpecificFilterConfig`，filter 里读取：

```cpp
// 取最具体的那一层（route > virtual host > route configuration）
const auto* per_route =
    Http::Utility::resolveMostSpecificPerFilterConfig<MyPerRouteConfig>(decoder_callbacks_);

// 或者取所有层级的配置，自己决定如何合并（从最不具体到最具体排列）
auto all = Http::Utility::getAllPerFilterConfig<MyPerRouteConfig>(decoder_callbacks_);
```

per-route 配置的 key 是 filter 在 HCM 里配置的**名字**（`name` 字段），不是扩展名。同一个扩展配置了两次（名字不同），它们各自读各自的 per-route 配置。

还有一种通用的 per-route 配置：`envoy.config.route.v3.FilterConfig`，它可以在路由上 `disabled: true` 关闭某个 filter，或者对在 HCM 里配置为 `disabled: true` 的 filter 在某些路由上重新打开。这个由 HCM 统一处理，filter 本身不需要实现。

## 在 filter 之间传递信息

### Filter state

`StreamInfo` 上的 filter state 是一个"名字 → 对象"的存储，用来在 filter 之间、在 filter 和 access log 之间、甚至在下游和上游连接之间传递信息：

```cpp
class MyState : public StreamInfo::FilterState::Object {
public:
  explicit MyState(std::string v) : value_(std::move(v)) {}
  std::optional<std::string> serializeAsString() const override { return value_; }
  const std::string& value() const { return value_; }
private:
  std::string value_;
};

// 写
decoder_callbacks_->streamInfo().filterState()->setData(
    "my.filter.key", std::make_shared<MyState>("hello"),
    StreamInfo::FilterState::LifeSpan::Request);

// 读
const auto* s = decoder_callbacks_->streamInfo().filterState()->getDataReadOnly<MyState>(
    "my.filter.key");
```

几个细节：

- **LifeSpan**：`FilterChain`（本 filter 链）、`Request`（跨内部重定向）、`Connection`（整个连接，下游连接级的 filter state 对连接上所有请求可见）。
- **共享给上游**：`setData` 的第四个参数 `StreamSharingMayImpactPooling` 设为共享时，这个对象会被拷贝（按引用）到上游连接的 filter state。注意：**它会影响连接池的选择**，带不同共享对象的请求不能复用同一条上游连接（因为对象是连接级的），这会导致连接数增加。
- **access log**：实现 `serializeAsString()` 或 `serializeAsProto()` 后，可以用 `%FILTER_STATE(my.filter.key)%` 输出。
- 很多内置功能通过 filter state 配置：比如 `envoy.network.transport_socket.original_dst_address` 改写上游目的地址、`envoy.upstream.dynamic_host` 改写动态转发的目标等。用通用的 `set_filter_state` filter 就能设置它们。

### Dynamic metadata

dynamic metadata 是一个"命名空间 → `google.protobuf.Struct`"的映射，比 filter state 更"弱类型"，但可以在配置里直接引用：

```cpp
Protobuf::Struct md;
(*md.mutable_fields())["user"].set_string_value("alice");
decoder_callbacks_->streamInfo().setDynamicMetadata("my.filter", md);
```

路由匹配（`dynamic_metadata` matcher）、RBAC、header mutation 的格式化字符串（`%DYNAMIC_METADATA(my.filter:user)%`）、access log 都能读它。约定命名空间用 filter 的扩展名。

选择哪个：**需要类型安全、需要在 C++ 代码之间传复杂对象，用 filter state；需要让配置引用、让其他扩展通用地读取，用 dynamic metadata。**

## Upstream HTTP filter

除了 HCM 里的 filter 链，router 在每次向上游发请求（包括每次重试）时，还会运行一条 **upstream filter 链**，配置在 router 的 `upstream_http_filters` 或者集群的 `http_protocol_options.http_filters` 里。链尾固定是 `envoy.filters.http.upstream_codec`。

upstream filter 的特点：

- **每次尝试一个实例**。重试时会创建新的 filter 实例，所以适合做"每次尝试都要做的事"，比如给每次请求签名（AWS SigV4）、按选中的 host 加头。
- **能拿到选中的上游 host**：`callbacks->upstreamCallbacks()->upstreamStreamInfo()`，或者注册 `UpstreamCallbacks` 监听 `onHostSelected`、`onUpstreamConnectionEstablished`。
- **不能做的事**：不能清除路由缓存，不能做内部重定向。

同一个 filter 实现如果同时能用在下游和上游，叫做 **dual filter**。用（十一）里讲的 `UnifiedFactoryBase` 写工厂，就自动同时注册成两种 filter；`ExtraFactoryContext::is_upstream` 可以区分当前是哪种。filter 里用 `callbacks->upstreamCallbacks().has_value()` 判断自己运行在哪一侧。

## 动态与组合

- **ECDS（Extension Config Discovery Service）**：HCM 的 filter 配置可以用 `config_discovery` 代替 `typed_config`，从 xDS 动态拿配置。filter 的配置可以独立于 listener 更新。
- **Composite filter + Matcher**：`envoy.filters.http.composite` 配合 `ExtensionWithMatcher`，可以按请求属性在运行时选择执行哪个 filter（比如对不同路径用不同的 ext_proc 配置）。
- **Filter chain filter**：较新的 `envoy.filters.http.filter_chain` 是一个"装 filter 链的 filter"，可以在路由级别定义一组 filter，按"从不具体到具体"的规则合并，用来实现真正的 per-route filter 链。

## 常见的坑

1. **只在 `end_stream` 时处理 body，忘了 trailers**：带 trailer 的请求（gRPC）最后一次 `decodeData` 的 `end_stream` 是 false，要在 `decodeTrailers` 里也处理。
2. **`decodeHeaders` 时 `end_stream = true`**：没有 body 的请求（GET）不会调用 `decodeData`。等 body 的逻辑要处理这种情况。
3. **同步回调里调用 `continueDecoding()`**：见上文异步 filter 的写法。
4. **在 `onDestroy()` 之后访问 callbacks**：异步回调里先判断状态。
5. **修改了路由相关的头，没有 `clearRouteCache()`**。
6. **修改了 body 长度，没有更新 `content-length`**：上游会收到长度不一致的请求。
7. **在 `encodeHeaders` 里依赖 `decodeHeaders` 已经被调用过**：如果在你之前的 filter 在 decode 阶段就发了 local reply，你的 `decodeHeaders` 根本没被调用过，但如果你在它前面，`encodeHeaders` 还是会被调用。要处理成员变量未初始化的情况。
8. **用 `StopIterationAndBuffer` 处理流式数据**：大文件上传会触发 413。能流式处理的就不要缓冲。
9. **per-route 配置按扩展名查找**：实际是按 filter 配置的 `name` 查找的。

## 小结

- 一个 filter 实例服务一个请求，`onDestroy()` 是清理的唯一可靠位置。
- `StopIteration` 停住 headers 但仍然调用自己的 `decodeData`；`StopAllIteration*` 连自己的 `decodeData` 都不调，只能 `continueDecoding()` 恢复。
- `StopIterationAndBuffer` 超限报错，`StopIterationAndWatermark` 超限反压。
- 异步 filter 要处理同步回调、在 `onDestroy()` 里取消、用 Envoy 自己的异步客户端。
- 改路由相关的头要 `clearRouteCache()`；per-route 配置按 filter 的名字查找。
- filter state 适合类型化的 C++ 对象，dynamic metadata 适合给配置和其他扩展读。
- upstream filter 每次尝试一个实例，适合做与选中 host 相关的处理。

## 参考资料

- [HTTP filters（官方文档）](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/http/http_filters)
- [envoy/http/filter.h](https://github.com/envoyproxy/envoy/blob/main/envoy/http/filter.h)：接口注释是最权威的语义说明
- [source/docs/async_http_filters.md](https://github.com/envoyproxy/envoy/blob/main/source/docs/async_http_filters.md)
- [source/docs/upstream_filters.md](https://github.com/envoyproxy/envoy/blob/main/source/docs/upstream_filters.md)
- 本博客：[Envoy 的 ext_proc]({{< relref "envoy-extproc" >}})（一个典型的异步 filter）、[Envoy 的 Header Mutation Filter]({{< relref "envoy-header-mutation-filter" >}})（一个支持 per-route 配置的 dual filter）

上一篇：[Envoy 开发者指南（四）：HTTP 连接管理器与编解码器]({{< relref "envoy-dev-04-hcm-codec" >}})
下一篇：[Envoy 开发者指南（六）：Buffer、水位与流控]({{< relref "envoy-dev-06-flow-control" >}})
