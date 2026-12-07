---
weight: 4
title: "MCP 协议系统学习（二）：传输层"
date: 2026-12-07T07:06:00+08:00
lastmod: 2026-12-07T07:06:00+08:00
draft: false
author: "种树者"
description: "MCP 的两种标准传输：stdio 和 Streamable HTTP，包括请求头、SSE 响应流、取消、安全要求，以及为什么去掉了会话"
images: []

tags: ["MCP", "AI", "Agent"]
categories: ["AI"]

lightgallery: true
---

上一篇讲了 MCP 的消息长什么样，这一篇讲这些消息怎么在客户端和服务端之间传递。

<!--more-->

系列目录见 [总览]({{< relref "mcp-00-overview" >}})。本文基于 2026-07-28 版规范。

## 传输只是"绑定"

规范对传输层的定位很清楚：传输是一种**绑定（binding）**，它只规定消息怎么分帧、怎么投递、请求元数据怎么携带、怎么取消和终止，**不改变消息的含义**。同一条 `tools/call`，走 stdio 还是走 HTTP，语义完全一样。

不管哪种传输，消息方向只有四种：

- 客户端 → 服务端：请求、通知
- 服务端 → 客户端：响应、通知

没有"服务端发请求"这个方向（这是 2026-07-28 版的规定，见上一篇）。

标准传输有两种：**stdio** 和 **Streamable HTTP**。

## stdio：本地子进程

stdio 是最简单的传输，本地 MCP server 几乎都用它。

### 工作方式

客户端把 server 当作**子进程**启动，然后：

- 客户端往 server 的 `stdin` 写消息，从 `stdout` 读消息。
- **每行一条 JSON-RPC 消息**，用换行分隔，消息内部**不能**有换行符。
- server 可以往 `stderr` 写任意日志。客户端可以收集、转发或忽略，且**不应**把 stderr 输出当成出错。
- server 的 `stdout` 上**只能**出现合法的 MCP 消息。

最后一条是新手最常踩的坑：在 stdio server 里随手 `print()` 一下调试信息，就会把协议流弄坏，客户端解析失败。Python 里用 `logging`（默认写 stderr），Node.js 里用 `console.error`。

一次交互在线上大概是这样（`>>>` 是客户端写入 stdin，`<<<` 是从 stdout 读出）：

```text
>>> {"jsonrpc":"2.0","id":1,"method":"tools/list","params":{"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientCapabilities":{}}}}
<<< {"jsonrpc":"2.0","id":1,"result":{"resultType":"complete","tools":[...],"ttlMs":0,"cacheScope":"private"}}
```

### 单一通道

stdio 上所有消息共用 stdout 这一条通道，没有"每个请求一个流"的概念。server 往 stdout 写的有三类：

1. 对请求的**响应**，靠 JSON-RPC `id` 对应；
2. 和某个进行中请求相关的**通知**，如 `notifications/progress`；
3. 某个 `subscriptions/listen` 订阅推送的**通知**，客户端靠 `_meta` 里的 `io.modelcontextprotocol/subscriptionId` 区分属于哪个订阅。

### 取消

因为没有单独的流可以关，stdio 上取消请求要发一个通知：

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/cancelled",
  "params": { "requestId": "123", "reason": "User requested cancellation" }
}
```

### 关闭和重启

推荐的关闭顺序：

1. 客户端关闭 server 的 stdin；
2. 等 server 自己退出；
3. 超时还没退出，就强制结束（POSIX 上先 `SIGTERM` 再 `SIGKILL`）。

server 读到 stdin EOF 时应该尽快退出，这是唯一可移植的优雅关闭信号。

如果 server 意外退出，客户端应该重启它。因为协议是无状态的，进行中的请求丢了就重发，订阅重新建立就行，不需要恢复任何会话。

还有一条值得注意的建议：客户端**不应**把某个任务或对话当作 stdio 进程的生命周期边界。也就是说，一个 server 进程可以同时服务多个对话的请求。

### 不只是标准流

stdio 的线格式本质上是"可靠双向字节流上的换行分隔 JSON-RPC"。所以规范建议：如果你要在 Unix domain socket 或 TCP 上做自定义传输，直接复用 stdio 的分帧方式，只需要替换进程启停相关的部分。

## Streamable HTTP：远程服务

远程 MCP server 用 Streamable HTTP。它在 2025-03-26 版引入，取代了更早的 HTTP+SSE 传输，2026-07-28 版又做了大幅简化。

### 一句话概括

- 服务端只暴露**一个 HTTP 端点**（称为 MCP endpoint），比如 `https://example.com/mcp`，只用 POST。
- 客户端发送的**每条消息都是一个独立的 HTTP POST**。
- 服务端对每个请求回复**一个 JSON 对象**，或者一个**只属于这个请求的 SSE 流**（先推若干条相关通知，最后推最终响应）。

### 发送消息

客户端发送时：

1. 必须用 POST。
2. `Accept` 头必须同时列出 `application/json` 和 `text/event-stream`。
3. 必须带上请求元数据头（见下文）。
4. 请求体是**一条** JSON-RPC 请求或通知。

服务端的回复：

- 如果请求体是**通知**：接受就返回 `202 Accepted`，没有响应体；不接受返回 4xx。
- 如果请求体是**请求**：返回 `Content-Type: application/json`（一个 JSON 对象）或 `Content-Type: text/event-stream`（SSE 流）。客户端两种都必须支持。

{{< mermaid >}}
sequenceDiagram
    participant C as Client
    participant S as Server

    Note over C,S: 简单响应
    C->>S: POST tools/call
    S-->>C: 200 OK, application/json<br/>JSON-RPC 响应

    Note over C,S: 流式响应
    C->>S: POST tools/call
    Note over S: 打开只属于这个请求的 SSE 流
    S-->>C: SSE: notifications/progress
    S-->>C: SSE: notifications/progress
    S-->>C: SSE: JSON-RPC 响应
    Note over C,S: 流关闭
{{< /mermaid >}}

什么时候用 SSE？当处理时间较长、需要推送进度时。服务端开 SSE 流时应该加上 `X-Accel-Buffering: no`，防止 nginx 之类的反向代理把事件缓冲起来。

### 请求头：让网关不解析 body 也能路由

2026-07-28 版要求客户端把请求体里的一些关键字段**镜像到 HTTP 头**里，这样负载均衡、API 网关、WAF、可观测性工具不用解析 JSON 就能路由和检查请求：

| 头 | 来源 | 什么时候必须带 |
| - | - | - |
| `MCP-Protocol-Version` | `_meta` 里的 `protocolVersion` | 所有 POST |
| `Mcp-Method` | `method` | 所有请求 |
| `Mcp-Name` | `params.name` 或 `params.uri` | `tools/call`、`resources/read`、`prompts/get` |

一个完整的 `tools/call` 请求：

```http
POST /mcp HTTP/1.1
Host: example.com
Content-Type: application/json
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: get_weather

{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "get_weather",
    "arguments": { "location": "Seattle, WA" },
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": { "name": "ExampleClient", "version": "1.0.0" },
      "io.modelcontextprotocol/clientCapabilities": {}
    }
  }
}
```

**请求体才是权威来源**。如果头和体对不上，服务端必须返回 `400 Bad Request` 和 `HeaderMismatch`（`-32020`）错误。这是为了防止"网关按头路由、server 按体执行"带来的安全漏洞，比如攻击者把 `Mcp-Name` 写成一个无害的工具名骗过网关的策略检查，体里却调用另一个工具。

我用官方 Python SDK 起了一个 server 实际试了一下，故意把 `Mcp-Name` 写错：

```text
HTTP/1.1 400 Bad Request
content-type: application/json

{"jsonrpc":"2.0","id":1,"error":{"code":-32020,"message":"mcp-name header does not match the request body's 'name' parameter"}}
```

其他相关的状态码：

- 不支持请求的协议版本：`400` + `UnsupportedProtocolVersionError`。
- 不支持请求的方法：`404` + JSON-RPC `-32601`。带 JSON-RPC 错误体，是为了和"这里根本不是 MCP 端点"的 404 区分开。

### 把工具参数映射到 HTTP 头：`x-mcp-header`

服务端还可以在工具的 `inputSchema` 里给某个参数标上 `x-mcp-header`，客户端调用这个工具时就**必须**把参数值放进 `Mcp-Param-{名字}` 头里。比如按区域路由 SQL 请求：

```json
{
  "name": "execute_sql",
  "inputSchema": {
    "type": "object",
    "properties": {
      "region": { "type": "string", "x-mcp-header": "Region" },
      "query": { "type": "string" }
    },
    "required": ["region", "query"]
  }
}
```

调用时客户端会加上 `Mcp-Param-Region: us-west1`，网关就能把请求路由到对应区域的后端。

一些规则：

- 只能标在原始类型（string、integer、boolean）的参数上，`number` 不行；只能标在从根出发只经过 `properties` 就能到达的属性上，不能在数组、`oneOf`、`$ref` 里面。
- 值里有非 ASCII 字符、控制字符或首尾空格时，要用 Base64 编码，格式是 `=?base64?{编码后的值}?=`。比如 `"Hello, 世界"` 编码成 `=?base64?SGVsbG8sIOS4lueVjA==?=`。`Mcp-Name` 遇到不安全的值也用同样的编码。
- 不合规的工具定义，客户端必须把它从工具列表里剔除（并记录警告），而不是让整个列表失败。
- **不要**把密码、token、个人信息这类敏感参数标成 `x-mcp-header`，因为头对所有中间节点可见。
- stdio 客户端可以忽略这个标注。

### 取消：关掉流就行

HTTP 上取消请求**不需要**发 `notifications/cancelled`，客户端直接关闭这个请求的响应流（断开连接）就行。服务端必须把断开视为取消。因为每个请求都有自己的流，这个信号没有歧义。

实际上，在 2026-07-28 版的核心协议里，HTTP 上客户端根本没有需要发的通知。

### 长连接通知：subscriptions/listen

旧版里，客户端可以 GET MCP 端点打开一个独立的 SSE 流，接收服务端主动推送的消息。新版**去掉了 GET 端点**，改成客户端 POST 一个 `subscriptions/listen` 请求，它的响应就是一个一直开着的 SSE 流：

{{< mermaid >}}
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: POST subscriptions/listen（要订阅哪些通知）
    S-->>C: SSE: notifications/subscriptions/acknowledged
    Note over C,S: 流保持打开
    S-->>C: SSE: notifications/tools/list_changed
    S-->>C: SSE: notifications/resources/updated
    Note over C,S: 直到某一方关闭
{{< /mermaid >}}

注意，进度和日志这类**和某个请求相关的**通知不走这个流，只走对应请求自己的响应流。订阅的细节在[（四）交互模式]({{< relref "mcp-04-interaction-patterns" >}})讲。

长时间没消息时，服务端最好定期发一行 SSE 注释（以冒号开头，比如 `:`）作为心跳，防止被中间代理或客户端超时断开。

### 不再支持断点续传

旧版 SSE 流支持用 `Last-Event-ID` 头断线重连、重放丢失的消息。新版**去掉了**这个机制：响应流断了，这个请求就丢了，客户端必须用一个**新的请求 ID** 重新发。这同样是为了让服务端不需要保存任何每连接的状态。

真正需要"断线后还能拿到结果"的长任务，应该用 Tasks 扩展（[（六）扩展机制]({{< relref "mcp-06-extensions" >}})）。

### 安全要求

Streamable HTTP 有几条必须遵守的安全规则：

1. 服务端**必须**校验 `Origin` 头，防 DNS rebinding 攻击。`Origin` 存在但不合法时，返回 `403 Forbidden`。
2. 本地运行时，**应该**只绑定 `127.0.0.1`，不要绑 `0.0.0.0`。
3. 应该对所有连接做认证（[（五）授权与安全]({{< relref "mcp-05-auth-security" >}})讲授权）。

第一条很容易被忽视。如果你在本机起了一个 HTTP 的 MCP server 又没校验 `Origin`，你浏览器里打开的任意恶意网页都可能通过 DNS rebinding 访问它。

## 为什么去掉会话

把新旧 Streamable HTTP 对比一下：

| 机制 | 2025-03-26 ~ 2025-11-25 | 2026-07-28 |
| - | - | - |
| 会话 | 服务端可分配 `Mcp-Session-Id`，客户端用 DELETE 结束 | 没有 |
| 服务端主动推送 | 客户端 GET 端点打开独立 SSE 流 | `subscriptions/listen` 请求的响应流 |
| 服务端向客户端发请求 | 可以在 SSE 流里发 | 不允许，改用 MRTR |
| 断线续传 | `Last-Event-ID` | 不支持，重新发请求 |
| 请求元数据头 | 只有 `MCP-Protocol-Version` | 加上 `Mcp-Method`、`Mcp-Name`、`Mcp-Param-*` |

旧设计的问题在于：远程 MCP server 一旦要部署多个实例，会话状态、GET 推送流、等待客户端回复的服务端请求、可续传的事件 ID，全都需要在实例之间共享或者靠粘性路由。新设计里每个 POST 都能被任意一个实例独立处理，远程 MCP server 终于可以像普通的 REST API 一样放在负载均衡后面横向扩展、跑在 Serverless 上了。

那原来依赖会话的功能怎么办？

- 版本和能力：每个请求自己带。
- 服务端需要问用户：MRTR，把要问的东西放进响应，客户端带着答案重试。
- 跨调用的业务状态（购物车、浏览器会话）：由工具返回一个显式的句柄（handle），之后的调用把句柄作为普通参数传回去（[（三）服务端原语]({{< relref "mcp-03-server-primitives" >}})）。

新服务端收到旧客户端的流量时，规范建议：对 GET 和 DELETE 返回 `405 Method Not Allowed`；忽略 `Mcp-Session-Id` 头，也不要生成会话 ID；忽略 `Last-Event-ID`。

## 旧的 HTTP+SSE 传输

2024-11-05 版的远程传输叫 HTTP+SSE：客户端先 GET 一个 SSE 端点，服务端推一个 `endpoint` 事件告诉客户端往哪个 URL POST 消息，之后请求走 POST、响应走 SSE。它从 2025-03-26 版起就被废弃了，2026-07-28 版把它正式列入"已废弃"登记表，未来会删除。

如果你的客户端还要兼容这种老服务端：先按新方式 POST；如果返回 400、404 或 405，而且响应体不是可识别的新式 JSON-RPC 错误，再尝试 GET 这个 URL，看第一个事件是不是 `endpoint`。

## 自定义传输

规范允许实现自定义传输，只要保留 JSON-RPC 消息格式、三种消息模式和每请求元数据模型，并且最好写清楚连接建立、分帧和取消方式。

## 小结

- 传输只是绑定，不改变消息语义。
- **stdio**：子进程，每行一条 JSON，stdout 只能写协议消息，日志写 stderr；取消靠 `notifications/cancelled`。
- **Streamable HTTP**：单个端点，每条消息一个 POST，响应是 JSON 或请求专属的 SSE 流；关流即取消。
- 新版 HTTP 要求 `MCP-Protocol-Version`、`Mcp-Method`、`Mcp-Name` 头，头和体不一致返回 `-32020`；可以用 `x-mcp-header` 把参数映射成头。
- 新版去掉了会话、GET 推送流、服务端请求和断点续传，换来了真正的无状态和横向扩展。
- 服务端必须校验 `Origin`，本地只绑 localhost。

下一篇：[MCP 协议系统学习（三）：服务端原语]({{< relref "mcp-03-server-primitives" >}})。

## 参考资料

- [Transports Overview](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports)
- [stdio](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio)
- [Streamable HTTP](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http)
- [Cancellation](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/cancellation)
