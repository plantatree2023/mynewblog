---
weight: 4
title: "Envoy 开发者指南（六）：Buffer、水位与流控"
date: 2026-12-07T08:18:00+08:00
lastmod: 2026-12-07T08:18:00+08:00
draft: false
author: "种树者"
description: "Envoy 的 Buffer::Instance 实现、watermark buffer 的高低水位、readDisable 反压链路、HTTP/2 窗口与流控、filter 里的 buffer limit，以及 buffer account 与过载保护"
images: []

tags: ["Envoy", "Envoy 源码", "Streaming"]
categories: ["云原生"]

lightgallery: true
---

代理最怕的一件事是：下游发得快、上游收得慢（或者反过来），中间的代理把数据全都存在内存里，最后 OOM。Envoy 用一整套"buffer 上限 + 水位回调 + 反压"的机制来防止这种情况。这一篇从最底层的 `Buffer::Instance` 讲起，再讲水位、反压链路和 filter 开发者需要遵守的规则。

<!--more-->

本博客之前的 [Envoy 里流式协议的数据流]({{< relref "envoy-streaming" >}}) 从实验的角度观察了流式数据在 Envoy 里的流动，可以和这一篇对照着看。

## Buffer::Instance

Envoy 里几乎所有的字节数据都放在 `Buffer::Instance` 里（接口 `envoy/buffer/buffer.h`，实现 `source/common/buffer/buffer_impl.{h,cc}` 的 `OwnedImpl`）。

### 结构：slice 的队列

`OwnedImpl` 不是一块连续内存，而是一个 **slice 的双端队列**。每个 slice 是一块连续内存，有自己的数据区间。这个设计的好处是：

- **移动数据几乎零拷贝**。`dst.move(src)` 把 src 的 slice 直接挪到 dst 的队列里，不拷贝字节。数据从 socket 读 buffer 到 codec、到 filter、到上游写 buffer，大部分情况下都是在搬 slice。
- **从前面 drain 很便宜**。`drain(n)` 只是移动 slice 的起始偏移，或者丢掉整个 slice。
- **追加很便宜**。往队尾 slice 的剩余空间写，不够了就新开一个 slice。

代价是**数据不连续**。需要连续内存时（比如交给一个只接受 `const char*` 的解析库），要用 `linearize(size)`，它可能需要拷贝。

### 常用操作

```cpp
Buffer::OwnedImpl buf;
buf.add("hello");                       // 追加，拷贝
buf.add(other_buffer);                  // 追加，拷贝 other 的内容
buf.move(other_buffer);                 // 把 other 的所有数据挪过来，other 变空，零拷贝
buf.move(other_buffer, 100);            // 只挪前 100 字节
buf.prepend("prefix");                  // 头部插入
buf.drain(10);                          // 丢掉前 10 字节
uint64_t n = buf.length();
std::string s = buf.toString();         // 拷贝成 string，调试用，热路径慎用
void* p = buf.linearize(64);            // 保证前 64 字节连续
for (const auto& slice : buf.getRawSlices()) {
  // 遍历 slice，零拷贝读取
  absl::string_view chunk(static_cast<const char*>(slice.mem_), slice.len_);
}
ssize_t pos = buf.search("\r\n", 2, 0); // 查找
```

几条经验：

- **能用 `move` 就不要用 `add`**。尤其是把整个 body 从一个 buffer 交给另一个 buffer 时。
- **热路径上不要 `toString()`**。它会把所有 slice 拷贝成一个 string。
- **外部内存可以用 `BufferFragment`**（`addBufferFragment`）零拷贝地挂进 buffer，fragment 的 `done()` 在数据被消费后调用，由你释放内存。
- `Buffer::Instance` **不是线程安全的**，和其他 worker 上的对象一样，只在一个线程上使用。

### Drain tracker 与 account

buffer 还有两个不太显眼的机制：

- **Drain tracker**：`addDrainTracker(cb)` 注册一个回调，当 buffer 里**当前所有数据**都被 drain 掉时调用。可以用来知道"我写进去的数据什么时候真正发出去了"。
- **Buffer memory account**：buffer 可以绑定一个 `BufferMemoryAccount`，slice 分配和释放时向 account 记账。这让 Envoy 能够知道每个 stream 占用了多少 buffer 内存，过载时找到占用最多的 stream 重置（见下文）。

## Watermark buffer

`WatermarkBuffer`（`source/common/buffer/watermark_buffer.h`）是带水位回调的 `OwnedImpl`：

- 设置 `setWatermarks(high)` 后，低水位自动设为 `high / 2`。
- 数据量**超过**高水位时，调用 `above_high_watermark` 回调；之后数据量**降到低水位及以下**时，调用 `below_low_watermark` 回调。
- 高低水位不相等是为了**防止抖动**：如果只有一个阈值，数据量在阈值附近来回波动时，会频繁地暂停和恢复。

需要强调：**watermark 是软上限**。超过高水位时，buffer 并不拒绝写入，只是通知"请让数据源停下来"。数据源停下来之前还在路上的数据，照样会写进来。这就是为什么 Envoy 文档里说 buffer limit 都是 soft limit。

## 反压链路：以 TCP 代理为例

最简单的例子是 `tcp_proxy`。下游写得快，上游读得慢：

{{< mermaid >}}
sequenceDiagram
    participant D as 下游连接
    participant T as tcp_proxy
    participant U as 上游连接
    D->>T: onData（下游读到数据）
    T->>U: upstream->write(data)
    Note over U: 上游写 buffer 超过高水位
    U->>T: onAboveWriteBufferHighWatermark
    T->>D: downstream.readDisable(true)
    Note over D: 不再从 socket 读，内核接收窗口填满，TCP 反压到客户端
    Note over U: 上游写 buffer 降到低水位
    U->>T: onBelowWriteBufferLowWatermark
    T->>D: downstream.readDisable(false)
{{< /mermaid >}}

关键是**最终落到 `readDisable(true)` 上**：Envoy 停止从下游 socket 读数据，内核的接收 buffer 很快被填满，TCP 窗口降为 0，客户端被迫停止发送。反压从 Envoy 的用户态 buffer 一直传导到了客户端。

反方向（上游快、下游慢）完全对称。

## HTTP 的反压链路

HTTP 的情况复杂得多，因为中间多了 codec、filter 链、router、上游 codec。`source/docs/flow_control.md` 把每一条路径都写出来了，这里归纳一下。

### 涉及的 buffer

以请求方向（下游 → 上游）为例，数据可能停留的位置：

1. 下游连接的读 buffer（`Network::ConnectionImpl`）。
2. HTTP/2 codec 的 stream 接收 buffer。
3. **filter 缓冲**：某个 filter 返回 `StopIterationAndBuffer`/`StopIterationAndWatermark` 后，HCM 替它缓冲的数据。
4. router 为重试和 shadow 保留的请求 body 副本。
5. 上游 codec 的 stream 发送 buffer（HTTP/2 中等待对端窗口的数据）。
6. 上游连接的写 buffer。

每一个都有上限，超过时都要把反压传回数据源。

### 请求方向

- **上游写 buffer 满**（第 5、6 步）：上游连接或 stream 的高水位回调 → router 的 `UpstreamRequest` → 调用 `decoder_callbacks_->onDecoderFilterAboveWriteBufferHighWatermark()` → HCM 对**下游 stream** 调用 `readDisable(true)`。
- 下游 stream 的 `readDisable` 在 HTTP/1 上是对整个**连接** `readDisable`（一个连接只有一个 stream）；在 HTTP/2 上是**停止给这个 stream 发 WINDOW_UPDATE**，对端用完窗口后就停止在这个 stream 上发数据，同一连接上的其他 stream 不受影响。
- **filter 缓冲满**（第 3 步）：
  - filter 返回的是 `StopIterationAndWatermark`：HCM 触发下游 `readDisable`，反压。
  - filter 返回的是 `StopIterationAndBuffer`：表示"我必须拿到全部数据"，超过上限没有办法反压，只能报错：请求方向回 **413**。

### 响应方向

- **下游写 buffer 满**：下游连接或 stream 高水位 → HCM 调用所有注册了 `DownstreamWatermarkCallbacks` 的对象（主要是 router）→ router 对**上游 stream** `readDisable(true)`。
- **filter 缓冲满**：`StopIterationAndWatermark` 同样反压到上游；`StopIterationAndBuffer` 超过上限，如果响应头还没发出就回 **500**，否则只能 reset stream。

### HTTP/2 的窗口

HTTP/2 有自己的协议层流控：

- **stream 级窗口**，默认 `initial_stream_window_size` = 16 MiB（当前版本的默认值，以 `protocol.proto` 注释为准）。
- **连接级窗口**，默认 `initial_connection_window_size` = 24 MiB。

Envoy 在 HTTP/2 上的反压方式就是**不发 WINDOW_UPDATE**：stream 被 `readDisable` 后，收到的数据不再"消费"，不消费就不给对端补窗口。等 `readDisable(false)` 后，Envoy 消费积压的数据，补发窗口。

stream 窗口同时也是 Envoy 在 HTTP/2 codec 里每个 stream 最多缓冲多少数据的软上限。调大窗口能提高高延迟链路上的吞吐，但也意味着每个 stream 可能缓冲更多内存。**连接级窗口要大于 stream 级窗口**，否则一个慢 stream 就能把整个连接的窗口占满，导致同一连接上的所有 stream 都卡住（队头阻塞）。

## Buffer limit 从哪里来

HTTP filter 能缓冲多少数据，由以下配置决定：

- listener 的 `per_connection_buffer_limit_bytes`（默认 1 MiB）：下游连接的读写 buffer 上限，**同时也是 HCM 里每个 stream 的默认 buffer limit**。
- 集群的 `per_connection_buffer_limit_bytes`（默认 1 MiB）：上游连接的 buffer 上限。
- 虚拟主机或路由上的 `request_body_buffer_limit`（替代已废弃的 `per_request_buffer_limit_bytes`）：覆盖这个路由的请求 body 缓冲上限。router 为重试和 shadow 缓冲请求 body 时，也以它为限。
- filter 可以调用 `callbacks->setBufferLimit(limit)` 调整当前 stream 的上限，`bufferLimit()` 读取。`flow_control.md` 建议 filter **只增不减**，避免和其他 filter 的需求冲突。

一个常见的线上问题是"大请求偶尔 413"。排查时要看：是哪个 filter 返回了 `StopIterationAndBuffer`（比如 `buffer`、`ext_authz` 开了 `with_request_body`、某个 Lua 脚本读了 body），以及生效的 buffer limit 是多少。

## 重试与 buffer

router 为了能重试，需要保留请求 body 的副本。如果请求 body 超过了 buffer limit：

- router 放弃这个请求的重试能力（`retry_or_shadow_abandoned` 计数加一），请求照常转发，只是失败后不会重试。
- shadow（流量镜像）同理。

这是一个容易忽略的行为：**大请求不会被重试**。

## 写 filter 时的流控规则

1. **能流式处理就流式处理**。逐块处理 data 并返回 `Continue`，不需要考虑 buffer limit。
2. **暂时不能处理但能流式处理**（比如在等一个异步结果，结果回来后可以逐块处理），返回 `StopIterationAndWatermark`，让 HCM 帮你反压。
3. **必须拿到全部数据才能处理**，返回 `StopIterationAndBuffer`，接受超限时 413/500 的行为，并在文档里说明。
4. **filter 自己内部缓冲数据**（不用 HCM 的缓冲，比如移到自己的 buffer 里攒着），超过 `bufferLimit()` 时**必须自己**调用 `onDecoderFilterAboveWriteBufferHighWatermark()`，降下来后调用 `onDecoderFilterBelowWriteBufferLowWatermark()`，两者必须配对。
5. **用 `injectDecodedDataToFilterChain()` 注入大量数据**时，注入的数据会直接进下一个 filter，下游可能会触发水位，filter 需要注册 `DownstreamWatermarkCallbacks`（`addDownstreamWatermarkCallbacks`）在高水位时暂停注入。

## 过载时的兜底：reset 高内存 stream

即使所有 filter 都遵守规则，一万个 stream 每个缓冲 1 MiB 也是 10 GiB。Overload Manager 的 `envoy.overload_actions.reset_high_memory_stream` 处理这种情况：

1. Overload Manager 配置里的 `buffer_factory_config.minimum_account_to_track_power_of_two` 开启 buffer account 跟踪。之后每个 HTTP stream 的 buffer 都记到这个 stream 的 account 上。
2. account 按占用量分桶（2 的幂次），超过一定量的 stream 才被跟踪。
3. 内存压力达到阈值时，Envoy 从占用最多的桶开始 reset stream，释放内存。

对 filter 开发者来说，如果你的 filter 在自己的成员里缓冲大量数据，最好也把这些 buffer 绑到 stream 的 account 上（`callbacks->account()`），否则这部分内存对 Overload Manager 是不可见的。

## 小结

- `Buffer::Instance` 是 slice 的队列，`move` 零拷贝，`linearize` 可能拷贝，热路径避免 `toString()`。
- watermark buffer 有高低两个水位（低水位是高水位的一半），是软上限，超过时通知数据源停下。
- 反压最终落到 `readDisable(true)`：TCP 上停止读 socket，HTTP/2 上停止发 WINDOW_UPDATE。
- filter 的 `StopIterationAndWatermark` 超限时反压，`StopIterationAndBuffer` 超限时报错（413/500）。
- buffer limit 默认来自 listener 和集群的 `per_connection_buffer_limit_bytes`；超过上限的请求 body 不能重试。
- 过载时可以用 buffer account 找到高内存 stream 并重置。

## 参考资料

- [source/docs/flow_control.md](https://github.com/envoyproxy/envoy/blob/main/source/docs/flow_control.md)
- [Flow control（官方文档）](https://www.envoyproxy.io/docs/envoy/latest/faq/configuration/flow_control)
- 源码：`envoy/buffer/buffer.h`、`source/common/buffer/buffer_impl.h`、`source/common/buffer/watermark_buffer.h`
- 本博客：[Envoy 里流式协议的数据流]({{< relref "envoy-streaming" >}})

上一篇：[Envoy 开发者指南（五）：HTTP 过滤器链 API]({{< relref "envoy-dev-05-http-filter" >}})
下一篇：[Envoy 开发者指南（七）：路由与 Router Filter]({{< relref "envoy-dev-07-router" >}})
