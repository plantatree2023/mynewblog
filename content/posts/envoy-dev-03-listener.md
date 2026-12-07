---
weight: 4
title: "Envoy 开发者指南（三）：监听器、连接与 L4 过滤器"
date: 2026-12-07T08:09:00+08:00
lastmod: 2026-12-07T08:09:00+08:00
draft: false
author: "种树者"
description: "Envoy 的 listener 如何创建 socket 并分给 worker、连接均衡、listener filter、filter chain 匹配规则、transport socket、Network::Connection，以及 network filter 的 API 和写法"
images: []

tags: ["Envoy", "Envoy 源码", "Envoy Filter"]
categories: ["云原生"]

lightgallery: true
---

这一篇沿着一个 TCP 连接的生命周期，讲 Envoy 的 L4 部分：listen socket 怎么分给 worker、连接被 accept 后经过哪些阶段、filter chain 怎么选、连接对象提供了哪些能力，以及怎么写一个 network filter。HCM 本身也是一个 network filter，所以这一篇也是理解 HTTP 部分的基础。

<!--more-->

## 从配置到 socket

listener 相关的代码在 `source/common/listener_manager/`（`ListenerManagerImpl`、`ListenerImpl`、`FilterChainManagerImpl`）和 `source/server/`（`ConnectionHandlerImpl`、`ActiveTcpListener`）。

### socket 怎么分给 worker

`source/docs/listener.md` 描述了 socket 的创建规则：

1. listener 创建时，**在主线程为每个 worker 预先创建 socket**。这样 bind 失败、socket 选项不合法等错误能在创建 listener 时就发现。
2. 开启 `enable_reuse_port`（Linux 上默认为 true）时，每个 worker 一个独立的 socket，都 bind 在同一个地址上，由内核按四元组 hash 把新连接分给某个 socket。
3. 关闭 reuse_port 时，只创建一个 socket，其他 worker 拿到的是它的 dup。所有 worker 在同一个 socket 上 accept，谁抢到算谁的。
4. listener 更新（地址不变）和热重启时，socket 都通过 dup 传给新的 listener 或新进程，保证不丢连接。

**reuse_port 的坑**：内核按 hash 分配连接，不看 worker 的负载。连接数少、连接寿命长的场景（比如 sidecar 出向的 gRPC 长连接），可能出现某个 worker 分到大部分连接的情况。这时可以配置连接均衡器：

- `exact_balance`：accept 之后，在用户态把连接交给当前连接数最少的 worker。代价是每次 accept 要加锁。
- `cpu_locality_balance`：较新加入的选项，用 `SO_REUSEPORT` 的 BPF 程序把连接交给运行在接收 CPU 上的 worker，要求同时开启 bootstrap 的 `enable_worker_cpu_affinity`。适合把网卡队列、CPU、worker 对齐的高性能部署。
- `extend_balance`：自定义扩展。

另外，macOS 和 Windows 上 TCP 的 reuse_port 语义和 Linux 不同，Envoy 会强制关闭它并打 warning。在 Mac 上开发调试时，看到的连接分配行为和线上 Linux 不一样是正常的。

### 连接在 worker 上的处理流程

{{< mermaid >}}
graph TD
    A[listen socket 可读] --> B[ActiveTcpListener::onAccept]
    B --> C{全局连接数 / overload 检查}
    C -- 拒绝 --> X[关闭 socket]
    C -- 通过 --> D[ActiveTcpSocket<br/>依次运行 listener filters]
    D -- 需要更多数据 --> D
    D -- 超时 --> X
    D --> E[FilterChainManager::findFilterChain]
    E -- 没有匹配 --> X
    E --> F[创建 transport socket 和 ConnectionImpl]
    F --> G[按 filter chain 创建 network filters]
    G --> H[initializeReadFilters：onNewConnection]
    H --> I[ActiveTcpConnection 开始读写]
{{< /mermaid >}}

## Listener filter

listener filter 运行在 **filter chain 选定之前**，它们的作用通常是从连接最开始的几个字节里提取信息，供 filter chain 匹配使用，或者修改连接的元数据：

| Listener filter | 作用 |
| - | - |
| `tls_inspector` | 窥探 TLS ClientHello，提取 SNI 和 ALPN，设置 transport protocol 为 `tls` |
| `http_inspector` | 窥探前几个字节，判断是不是 HTTP/1.x 或 HTTP/2（h2c），设置 ALPN |
| `proxy_protocol` | 解析 PROXY protocol v1/v2 头，用其中的地址覆盖连接的源地址和目的地址 |
| `original_dst` | 从 `SO_ORIGINAL_DST`（iptables 重定向）读出原始目的地址 |
| `original_src` | 让上游连接使用下游的源地址（透明代理） |
| `local_ratelimit` | 按连接数限流 |

接口（`envoy/network/filter.h`）：

```cpp
class ListenerFilter {
public:
  // 连接刚 accept 时调用。返回 StopIteration 表示需要等待数据或异步操作。
  virtual FilterStatus onAccept(ListenerFilterCallbacks& cb) PURE;

  // 有数据可读时调用。buffer 里是用 MSG_PEEK 窥探到的数据，不会被消费。
  virtual FilterStatus onData(Network::ListenerFilterBuffer& buffer) PURE;

  // 希望最多窥探多少字节。返回 0 表示不需要读数据。
  virtual size_t maxReadBytes() const PURE;

  virtual void onClose() {};
};
```

要点：

- **窥探而不消费**：listener filter 读的数据是用 `MSG_PEEK` 窥探的，后面的 transport socket 还能从头读到这些字节。`proxy_protocol` 是例外，它会 drain 掉 PROXY 头，因为后面的协议不认识它。
- **超时**：所有 listener filter 必须在 `listener_filters_timeout`（默认 15 秒）内完成，否则连接被关闭；设置 `continue_on_listener_filters_timeout: true` 可以改为超时后继续。像 `http_inspector` 这种"客户端不先发数据就永远等不到"的 filter，如果客户端是 server-first 协议（比如 MySQL），就会一直卡到超时，这是线上常见的问题。
- **可以异步**：返回 `StopIteration` 后，稍后调用 `cb.continueFilterChain(true)` 继续，`false` 表示关闭连接。
- **可以写 dynamic metadata 和 filter state**：listener filter 设置的元数据会带到这个连接上，后面的 network filter 和 HTTP filter 都能读到。

## Filter chain 匹配

一个 listener 可以有多个 filter chain，每个 chain 带一个 `filter_chain_match`。匹配按下面的**固定顺序**逐层筛选（`listener_components.proto` 的注释里写得很清楚）：

1. 目的端口
2. 目的 IP
3. Server name（SNI）
4. Transport protocol（`raw_buffer`、`tls`）
5. Application protocols（ALPN）
6. 直连源 IP（`direct_source_prefix_ranges`，PROXY protocol 覆盖源地址前的真实对端）
7. 源类型（本机、外部）
8. 源 IP
9. 源端口

每一层只保留**最具体**的匹配。比如 SNI 是 `www.example.com`，同时存在 `www.example.com`、`*.example.com` 和不限制 SNI 的三个 chain，就只保留第一个进入下一层。注意这是**逐层筛选**，不是"所有条件都比较后选最优"，所以前面层级的具体匹配会压过后面层级。一个反直觉的例子：chain A 指定了目的 IP 但没指定 SNI，chain B 指定了 SNI 但没指定目的 IP，连接目的 IP 匹配 A 时，在第 2 层 B 就被淘汰了，即使 SNI 和 B 完全匹配。

没有匹配上任何 chain 时，用 `default_filter_chain`；也没有配置时，连接直接关闭，`listener.<addr>.no_filter_chain_match` 计数加一。

### Matcher API 方式

`filter_chain_match` 的固定顺序不够灵活。新的方式是在 listener 上配置 `filter_chain_matcher`，用通用的 Matcher API（一棵按网络属性匹配的树）直接输出 filter chain 的名字。配置了它之后，各个 filter chain 上的 `filter_chain_match` 就被忽略了。新写的配置建议直接用这种方式，规则更清楚，性能也可控。

### 匹配发生在什么时候

`findFilterChain()` 在所有 listener filter 跑完之后调用。也就是说，**如果你要按 SNI 匹配，listener 上必须配置 `tls_inspector`**，否则 SNI 是空的。这是新手最常见的配置错误之一。

## Transport socket

filter chain 选定后，Envoy 创建 transport socket。它位于 socket 和 network filter 之间，负责字节流的变换：

- `raw_buffer`：不做变换，明文。
- `tls`：TLS，基于 BoringSSL（也可以用 `--config=openssl` 构建 OpenSSL 版本）。
- `alts`：Google 的 ALTS。
- `proxy_protocol`：上游连接时先发送 PROXY 头。
- `starttls`：先明文，后升级为 TLS（比如 PostgreSQL）。
- `tap`：抓包。
- `internal_upstream`：配合 internal listener，在进程内传递元数据。

接口的核心是 `doRead(Buffer::Instance&)` 和 `doWrite(Buffer::Instance&, bool end_stream)`：`ConnectionImpl` 在 socket 可读时调用 transport socket 的 `doRead`，transport socket 从 IO handle 读出密文、解密后写进读 buffer。

TLS 握手是在 transport socket 内部完成的。对 network filter 来说，`onNewConnection()` 被调用时握手**可能还没完成**；如果 filter 需要读取对端证书信息，应该在 `onData()` 或者收到 `ConnectionEvent::Connected` 之后再读 `connection().ssl()`。

## Network::Connection

`Network::Connection`（`envoy/network/connection.h`，实现 `source/common/network/connection_impl.cc`）是 L4 连接的抽象。network filter 通过 `read_callbacks_->connection()` 拿到它。常用能力：

| 方法 | 说明 |
| - | - |
| `write(data, end_stream)` | 写数据。数据经过 write filter 链，再进写 buffer |
| `close(type)` | 关闭连接，`type` 决定是否 flush，见下文 |
| `readDisable(bool)` | 暂停或恢复读，**带引用计数** |
| `addConnectionCallbacks(cb)` | 监听连接事件（`RemoteClose`、`LocalClose`、`Connected`）和写 buffer 水位事件 |
| `connectionInfoProvider()` | 本地地址、对端地址、SNI、`requestedServerName()` 等 |
| `ssl()` | TLS 信息：对端证书、SAN、协商的协议等 |
| `streamInfo()` | 连接级的 `StreamInfo`，带 filter state 和 dynamic metadata |
| `setBufferLimits(limit)` | 读写 buffer 的软上限，默认来自 listener 的 `per_connection_buffer_limit_bytes`（1 MiB） |
| `dispatcher()` | 这个连接所在 worker 的 dispatcher |

两个必须知道的细节：

**`readDisable` 是引用计数的。** 调用两次 `readDisable(true)`，就必须调用两次 `readDisable(false)` 才能恢复读。多个组件（比如 HCM 的流控和你的 filter）都可能暂停读，计数保证它们互不干扰。反过来，如果你的代码在某个分支上漏了一次 `readDisable(false)`，连接就会永远停读，表现为"请求卡住"，非常难查。

**关闭类型有讲究：**

```cpp
enum class ConnectionCloseType {
  FlushWrite,          // 先把写 buffer 里的数据发完，再关闭
  NoFlush,             // 不等待，立即关闭
  FlushWriteAndDelay,  // flush，并延迟 delayed_close_timeout 再关闭，给对端时间读完响应
  Abort,               // 丢弃待写数据，立即关闭
  AbortReset           // 丢弃待写数据，并尽量用 RST 关闭
};
```

HCM 在发送了错误响应（比如 400）后关闭连接时用 `FlushWriteAndDelay`，避免对端还没读完响应就收到 RST。

## Network filter API

### 接口

```cpp
enum class FilterStatus {
  Continue,       // 继续调用下一个 filter
  StopIteration   // 停止，不调用后面的 filter
};

class ReadFilter {
public:
  // 连接建立时调用一次（实际上是 filter 链初始化时）。
  virtual FilterStatus onNewConnection() PURE;
  // 读到数据时调用。data 是整个连接的读 buffer。
  virtual FilterStatus onData(Buffer::Instance& data, bool end_stream) PURE;
  virtual void initializeReadFilterCallbacks(ReadFilterCallbacks& callbacks) PURE;
};

class WriteFilter {
public:
  // 写数据时调用。
  virtual FilterStatus onWrite(Buffer::Instance& data, bool end_stream) PURE;
  virtual void initializeWriteFilterCallbacks(WriteFilterCallbacks&) {}
};

class Filter : public WriteFilter, public ReadFilter {};
```

### 调用顺序

- **read filter 按配置顺序调用**，**write filter 按配置的逆序调用**。实现上，`FilterManagerImpl` 把 read filter 追加到链表尾部，把 write filter 插到链表头部（源码里 read filter 链叫 `upstream_filters_`，write filter 链叫 `downstream_filters_`，按数据流向命名）。
- **所有 read filter 共用同一个读 buffer**。`onData()` 里的 `data` 就是连接的读 buffer。如果一个 filter 处理了数据但没有 drain，数据会原样传给下一个 filter；如果它 drain 了，下一个 filter 就看不到。终结型 filter（比如 `tcp_proxy`、HCM）会消费掉所有数据。
- 返回 `StopIteration` 后，后续的 filter 这次不会被调用。数据留在 buffer 里，下次有新数据到来时，**从头开始**重新跑整个 read filter 链；或者 filter 调用 `read_callbacks_->continueReading()`，从**下一个** filter 继续。
- 最后一个 filter 必须是**终结 filter**（terminal filter），比如 `tcp_proxy`、`http_connection_manager`、`echo`。工厂通过 `isTerminalFilterByProto()` 声明自己是不是终结 filter，配置校验会检查这一点。

### 一个最小的 network filter

```cpp
class UppercaseFilter : public Network::ReadFilter,
                        Logger::Loggable<Logger::Id::filter> {
public:
  Network::FilterStatus onNewConnection() override { return Network::FilterStatus::Continue; }

  Network::FilterStatus onData(Buffer::Instance& data, bool) override {
    std::string s = data.toString();
    absl::AsciiStrToUpper(&s);
    data.drain(data.length());
    data.add(s);
    ENVOY_CONN_LOG(debug, "uppercased {} bytes", read_callbacks_->connection(), s.size());
    return Network::FilterStatus::Continue;   // 交给下一个 filter（比如 tcp_proxy）
  }

  void initializeReadFilterCallbacks(Network::ReadFilterCallbacks& callbacks) override {
    read_callbacks_ = &callbacks;
  }

private:
  Network::ReadFilterCallbacks* read_callbacks_{};
};
```

对应的工厂（network filter 的工厂基类在 `source/extensions/filters/network/common/factory_base.h`）：

```cpp
class UppercaseConfigFactory
    : public Common::ExceptionFreeFactoryBase<my::v3::Uppercase> {
public:
  UppercaseConfigFactory() : ExceptionFreeFactoryBase("my.filters.network.uppercase") {}

private:
  absl::StatusOr<Network::FilterFactoryCb>
  createFilterFactoryFromProtoTyped(const my::v3::Uppercase&,
                                    Server::Configuration::FactoryContext&) override {
    return [](Network::FilterManager& filter_manager) -> void {
      filter_manager.addReadFilter(std::make_shared<UppercaseFilter>());
    };
  }
};

REGISTER_FACTORY(UppercaseConfigFactory, Server::Configuration::NamedNetworkFilterConfigFactory);
```

工厂注册、BUILD 规则、proto 的写法在（十一）里详细讲。

### 写 network filter 的注意事项

1. **处理半关闭**。`end_stream = true` 表示对端关闭了写方向（收到 FIN）。默认情况下 Envoy 收到 FIN 后会关闭整个连接；需要支持半关闭的协议，要在连接上开启 `enableHalfClose(true)`。
2. **不要假设一次 `onData` 就是一个完整的应用层消息**。TCP 是字节流，一次可能收到半个消息，也可能收到多个消息。协议解析器要能处理分片，未解析完的数据留在 buffer 里（不 drain），返回 `StopIteration` 等下次。
3. **注意 buffer 上限**。如果你一直不 drain 读 buffer，它会超过 buffer limit 触发高水位，连接会被 `readDisable`。这本身是对的（反压），但你要确保最终能消费掉数据。
4. **上游连接**。终结型 filter 通常要连上游：通过 `context.serverFactoryContext().clusterManager().getThreadLocalCluster(name)` 拿到本 worker 上的集群，再用 `tcpConnPool()` 拿连接池。`tcp_proxy` 是最好的参考实现。
5. **连接级 vs 请求级状态**。network filter 的生命周期等于连接的生命周期，一个连接上的多个请求（比如 Redis pipeline）共用同一个 filter 实例。

## UDP 和 QUIC

UDP listener 的模型不同：没有"连接"，数据报到达后交给 `UdpListenerReadFilter`（比如 `udp_proxy`、`dns_filter`）。`udp_proxy` 内部为每个源地址维护一个 session，并且有自己的 session filter 链（`UdpSessionReadFilter`）。

QUIC（HTTP/3）的 listener 也是 UDP listener，但 QUICHE 在其上建立了连接的抽象，Envoy 把每个 QUIC 连接包装成 `Network::Connection`，所以 HCM 能像处理 TCP 连接一样处理它。由于 UDP 没有内核层面的连接，同一个 QUIC 连接的包可能被 reuse_port 分到不同的 worker，Envoy 用 BPF（Linux）或用户态转发把包送回正确的 worker。

## 小结

- listener 在主线程为每个 worker 预建 socket，Linux 上默认 reuse_port，由内核分配连接。需要更均衡时用 `exact_balance` 等连接均衡器。
- 连接 accept 后依次经过 listener filter、filter chain 匹配、transport socket 创建、network filter 链初始化。
- filter chain 匹配是按固定顺序逐层筛选、每层取最具体的。按 SNI 匹配必须配 `tls_inspector`。新配置建议用 `filter_chain_matcher`。
- `readDisable` 带引用计数，关闭连接要选对 `ConnectionCloseType`。
- network filter 的 read 链正序、write 链逆序，所有 read filter 共用一个读 buffer。

## 参考资料

- [Listeners（官方文档）](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/listeners/listeners)
- [Listener filters](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/listeners/listener_filters)
- [Network filters](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/listeners/network_filter_chain)
- [source/docs/listener.md](https://github.com/envoyproxy/envoy/blob/main/source/docs/listener.md)
- 源码：`envoy/network/filter.h`、`envoy/network/connection.h`、`source/common/network/filter_manager_impl.cc`、`source/common/listener_manager/filter_chain_manager_impl.cc`

上一篇：[Envoy 开发者指南（二）：启动与生命周期]({{< relref "envoy-dev-02-lifecycle" >}})
下一篇：[Envoy 开发者指南（四）：HTTP 连接管理器与编解码器]({{< relref "envoy-dev-04-hcm-codec" >}})
