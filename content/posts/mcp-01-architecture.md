---
weight: 4
title: "MCP 协议系统学习（一）：架构与基础协议"
date: 2026-12-07T07:03:00+08:00
lastmod: 2026-12-07T07:03:00+08:00
draft: false
author: "种树者"
description: "MCP 的数据层：JSON-RPC 2.0 消息、_meta 字段、无状态设计、server/discover、版本协商与错误码"
images: []

tags: ["MCP", "AI", "Agent"]
categories: ["AI"]

lightgallery: true
---

本篇讲 MCP 的"数据层"，也就是消息本身长什么样、双方怎么知道对方支持什么。这一层和用 stdio 还是 HTTP 传输无关。

<!--more-->

系列目录见 [总览]({{< relref "mcp-00-overview" >}})。本文基于 2026-07-28 版规范。

## 基于 JSON-RPC 2.0

MCP 的所有消息都是 [JSON-RPC 2.0](https://www.jsonrpc.org/specification) 格式，编码必须是 UTF-8。JSON-RPC 只有三种消息：

### 请求（Request）

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/list",
  "params": { "...": "..." }
}
```

- `id` 必须是字符串或整数。和标准 JSON-RPC 不同，MCP **不允许 `id` 为 `null`**。
- 同一个发送方，`id` 不能和自己还没收到响应的其他请求重复。

### 响应（Response）

成功时带 `result`，失败时带 `error`，二者必有其一，`id` 和请求一致：

```json
{ "jsonrpc": "2.0", "id": 1, "result": { "resultType": "complete", "tools": [] } }
```

```json
{ "jsonrpc": "2.0", "id": 1, "error": { "code": -32602, "message": "Unknown tool: foo" } }
```

### 通知（Notification）

没有 `id`，接收方**不能**回复。用于单向告知，比如进度更新、取消请求：

```json
{ "jsonrpc": "2.0", "method": "notifications/progress", "params": { "progressToken": "abc", "progress": 50 } }
```

{{< admonition tip "旧版差异" >}}
2025-03-26 版曾加入 JSON-RPC 批处理（一次发一个数组），2025-06-18 版又把它删掉了。现在每条消息都是单个对象。
{{< /admonition >}}

## 谁能发什么：只有客户端发起

2026-07-28 版有一条很重要的规则：**所有交互都由客户端发起**。

- 客户端发送请求和通知；
- 服务端回复响应，在回复之前可以发一些**和这个请求相关的**通知（比如进度）；
- **服务端不能主动发起 JSON-RPC 请求**，客户端也不发送 JSON-RPC 响应。

这和旧版很不一样。旧版里 server 可以主动给 client 发 `sampling/createMessage`、`elicitation/create`、`roots/list`、`ping` 等请求，协议是真正"双向"的。新版把这些都改成了"server 在响应里说'我需要更多输入'，client 带着输入重试"，这就是 [MRTR]({{< relref "mcp-04-interaction-patterns" >}})。

规范把所有交互归结为三种**消息模式**：

{{< mermaid >}}
sequenceDiagram
    participant C as Client
    participant S as Server

    Note over C,S: ① 请求-响应
    C->>S: request
    S-->>C: notifications/progress（可选，零到多条通知）
    S-->>C: response（有且只有一条）

    Note over C,S: ② 多轮请求（MRTR）
    C->>S: request (id: 1)
    S-->>C: InputRequiredResult（我还需要用户输入）
    C->>S: request (id: 2，原参数 + inputResponses)
    S-->>C: response

    Note over C,S: ③ 订阅-通知
    C->>S: subscriptions/listen
    S-->>C: notifications/subscriptions/acknowledged
    S-->>C: notifications/*（持续推送）
{{< /mermaid >}}

所有核心功能都由这三种模式组合而成。

注意①里 server 到 client 有两个箭头，但它们不是同一种消息，server 并不会回复两次。每个请求**有且只有一个响应**，就是最后那条 `response`，它的 `id` 和请求相同。前面的 `notifications/progress` 是**通知**：没有 `id`，不需要回复，只是在长操作的中途报告进度。它是可选的，server 可以发零条、一条或多条，而且只有客户端在请求里带了 `progressToken` 才会发。日志通知 `notifications/message` 也是这一类，下文会举例。

## resultType：结果的类型

新版要求**每个成功的结果都带 `resultType` 字段**。这里的“结果”指 JSON-RPC 响应里的 `result` 对象；出错的响应里是 `error` 对象，没有 `result`，也就没有 `resultType`。取值有：

- `"complete"`：正常完成，`result` 里就是最终内容。
- `"input_required"`：还没完成，需要客户端补充输入（MRTR）。
- 扩展可以定义新的值，比如 Tasks 扩展定义了 `"task"`。

客户端遇到不认识的 `resultType` 必须视为无效。为了兼容旧服务端，**没有这个字段时按 `"complete"` 处理**。

## 无状态：每个请求都是自包含的

这是 2026-07-28 版最核心的变化。规范原文是：

> MCP is a **stateless protocol**: all the information needed to process a request is contained in the request itself.

具体要求：

- 服务端**不能**依赖同一连接上之前的请求来确定上下文（比如能力、协议版本、客户端身份）。这些信息每个请求都要自己带上。
- 服务端**不应**要求客户端用同一个连接或进程来做相关的操作。
- 一个打开的连接（比如一个 stdio 子进程）**不等于**一个对话或会话，客户端可以在同一个连接上交错发送互不相关的请求。
- 需要跨请求保持的状态（长任务、购物车之类），必须用一个**显式的标识符**，由客户端在每次请求里传回去。

### 旧版是怎么做的

对比一下就能理解为什么这是一个大改动。旧版（2025-11-25 及之前）的连接有明确的生命周期：

{{< mermaid >}}
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: initialize（协议版本、客户端能力、clientInfo）
    S-->>C: 选定的版本、服务端能力、serverInfo
    C->>S: notifications/initialized
    Note over C,S: 会话建立，之后的请求都依赖这次协商的结果
    C->>S: tools/list
    C->>S: tools/call
{{< /mermaid >}}

在 HTTP 上，服务端还会分配一个 `Mcp-Session-Id`，后续请求都要带上。这意味着服务端必须记住"这个会话协商的是什么版本、客户端支持哪些能力"。部署多实例时，要么做粘性会话（sticky session），要么把会话存到共享存储里。

### 新版的做法：`_meta` 里的固定字段

新版里，客户端在**每个请求**的 `params._meta` 中携带这些信息：

| 键 | 是否必填 | 含义 |
| - | - | - |
| `io.modelcontextprotocol/protocolVersion` | 必填 | 本次请求使用的协议版本，如 `"2026-07-28"` |
| `io.modelcontextprotocol/clientCapabilities` | 必填 | 处理本次请求时可能用到的客户端能力，比如是否支持征询（`{"elicitation": {"form": {}}}`）、支持哪些扩展（`{"extensions": {"io.modelcontextprotocol/tasks": {}}}`）。什么都不支持就写 `{}`。详见下文“能力声明” |
| `io.modelcontextprotocol/clientInfo` | 建议 | 客户端名字和版本 |
| `io.modelcontextprotocol/logLevel` | 可选 | 希望服务端为本请求输出的最低日志级别，如 `"warning"`。不带这个字段，服务端就**不能**为这个请求发日志通知（Logging 功能已废弃，但还能用） |

缺少必填字段的请求被视为格式错误，服务端必须返回 `-32602`（Invalid params），HTTP 上状态码是 400。

服务端则应在**每个结果**的 `_meta` 中带上 `io.modelcontextprotocol/serverInfo`。

一个完整的请求：

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "get_weather",
    "arguments": { "location": "New York" },
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": { "name": "ExampleClient", "version": "1.0.0" },
      "io.modelcontextprotocol/clientCapabilities": {
        "elicitation": { "form": {} }
      },
      "io.modelcontextprotocol/logLevel": "warning",
      "traceparent": "00-0af7651916cd43dd8448eb211c80319c-00f067aa0ba902b7-01"
    }
  }
}
```

逐个看 `_meta` 里的字段：

- `protocolVersion`：这个请求按 2026-07-28 版的规则来处理。
- `clientInfo`：客户端自报家门，只用于显示和日志。
- `clientCapabilities`：这次客户端声明支持**表单模式的征询**。所以如果 `get_weather` 处理时需要问用户（比如有好几个叫 New York 的地方要用户选），server 可以返回 `input_required` 让客户端弹表单。如果这里写的是 `{}`，server 就知道这次不能问用户。
- `logLevel`：客户端想看 `warning` 及以上级别的日志。日志级别沿用 syslog（RFC 5424）的八级，从低到高是 `debug`、`info`、`notice`、`warning`、`error`、`critical`、`alert`、`emergency`。设成 `warning` 后，server 可以在返回最终结果**之前**，在这个请求的响应流上发这样的日志通知：

  ```json
  {
    "jsonrpc": "2.0",
    "method": "notifications/message",
    "params": {
      "level": "warning",
      "logger": "weather-api",
      "data": "上游天气 API 超时，返回的是 10 分钟前的缓存数据"
    }
  }
  ```

  而 `info`、`debug` 级别的日志就不会发。
- `traceparent`：OpenTelemetry 的链路追踪上下文，下一节讲。

{{< admonition warning "clientInfo / serverInfo 不可信" >}}
`clientInfo` 和 `serverInfo` 都是对方自己报的，协议不做任何验证。规范明确说它们只用于显示、日志和调试，**不应**据此改变行为，更不能用于安全决策。
{{< /admonition >}}

## `_meta` 字段的命名规则

`_meta` 是请求、响应、通知里都可以带的一个"元数据口袋"。它的键名有一套规则：

- 格式是 `前缀/名字`，前缀可选。
- 前缀是用点分隔的标签，建议用反向域名，比如 `com.example/`。这样做是为了避免撞名：域名是全球唯一的，各家用自己拥有的域名做前缀，不同组织定义的键就不会冲突（和 Java 包名 `com.google.xxx` 是同一个思路）。
- **第二个标签是 `modelcontextprotocol` 或 `mcp` 的前缀保留给 MCP 官方**。所以 `io.modelcontextprotocol/`、`dev.mcp/` 都是保留的，但 `com.example.mcp/` 不是（第二个标签是 `example`）。

除了上面那几个 `io.modelcontextprotocol/*` 键，规范还保留了：

- `progressToken`：请求进度通知（[（四）交互模式]({{< relref "mcp-04-interaction-patterns" >}})讲）。
- `io.modelcontextprotocol/subscriptionId`：标识通知属于哪个订阅。
- `traceparent`、`tracestate`、`baggage`：OpenTelemetry 链路追踪上下文，格式遵循 W3C Trace Context。这是唯一不带前缀的例外，为了和现有 OpenTelemetry 实现兼容。

## 能力声明（Capabilities）

MCP 用"能力"来表达双方支持哪些可选功能。

**客户端能力**放在每个请求的 `_meta` 里，键是 `io.modelcontextprotocol/clientCapabilities`。它的值是一个对象，每个键代表客户端支持的一项可选功能。2026-07-28 版定义了这些：

| 能力 | 含义 |
| - | - |
| `elicitation` | 支持征询：server 可以通过客户端向用户要输入。子字段 `form` 表示支持表单模式（客户端弹一个表单），`url` 表示支持 URL 模式（让用户打开一个网页完成操作，比如 OAuth 登录、付款）。只写 `{}` 等于只支持表单模式 |
| `extensions` | 支持哪些扩展，键是扩展名，值是这个扩展的设置 |
| `sampling` | 支持 server 借用客户端的大模型（已废弃） |
| `roots` | 支持告诉 server 工作区目录（已废弃） |
| `experimental` | 非标准的实验性能力 |

一个完整的例子：客户端在一次 `tools/call` 里声明，它支持表单和 URL 两种征询模式，还支持 Tasks 扩展。

```json
{
  "jsonrpc": "2.0",
  "id": 7,
  "method": "tools/call",
  "params": {
    "name": "deploy_service",
    "arguments": { "service": "web", "env": "production" },
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientCapabilities": {
        "elicitation": { "form": {}, "url": {} },
        "extensions": { "io.modelcontextprotocol/tasks": {} }
      }
    }
  }
}
```

server 读到这些能力，就知道处理这次部署时：可以弹表单让用户确认“真的要部署到生产环境吗”，必要时可以让用户打开一个网页去登录授权；如果部署很慢，还可以把它转成一个 Task 异步执行，不必让客户端一直等着。反过来，如果客户端发的是 `"clientCapabilities": {}`，server 就既不能问用户，也不能转成 Task。

**服务端能力**在 `server/discover` 的响应里返回。例如：

```json
{
  "tools": { "listChanged": true },
  "resources": { "subscribe": true, "listChanged": true },
  "prompts": { "listChanged": true },
  "completions": {},
  "extensions": { "io.modelcontextprotocol/tasks": {} }
}
```

双方都必须尊重对方声明的能力：

- 服务端实现了哪个功能，就必须在能力里声明。
- 服务端**不能**依赖客户端没声明的能力。如果处理一个请求必须用到客户端没声明的能力（比如需要征询用户但客户端没声明 `elicitation`），服务端必须返回 `MissingRequiredClientCapability` 错误（`-32021`），并在 `data.requiredCapabilities` 里列出缺少的能力。

`extensions` 字段用来协商可选扩展，[（六）扩展机制]({{< relref "mcp-06-extensions" >}})会讲。

## server/discover：发现服务端

旧版的版本和能力是在 `initialize` 里协商的。新版没有握手了，取而代之的是 `server/discover`。服务端**必须**实现它，客户端**可以**调用它：

```json
{
  "jsonrpc": "2.0",
  "id": "discover-1",
  "method": "server/discover",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": { "name": "ExampleClient", "version": "1.0.0" },
      "io.modelcontextprotocol/clientCapabilities": {}
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": "discover-1",
  "result": {
    "resultType": "complete",
    "supportedVersions": ["2026-07-28"],
    "capabilities": { "tools": {}, "resources": {} },
    "_meta": {
      "io.modelcontextprotocol/serverInfo": { "name": "ExampleServer", "version": "1.0.0" }
    },
    "instructions": "This server provides weather and resource utilities.",
    "ttlMs": 3600000,
    "cacheScope": "public"
  }
}
```

这个结果在规范里的类型名叫 **`DiscoverResult`**。返回的内容：

- `supportedVersions`：服务端支持的协议版本列表。
- `capabilities`：服务端能力。
- `instructions`：可选，给大模型看的自然语言说明，告诉模型怎么用好这个 server。Host 通常会把它放进系统提示。
- `ttlMs`、`cacheScope`：缓存提示（[（三）服务端原语]({{< relref "mcp-03-server-primitives" >}})讲缓存）。

注意，调用 `server/discover` 是**可选的**。客户端完全可以直接发 `tools/list`，如果版本不对再处理错误。它主要用于两个场景：一是想一次拿到服务端的身份和能力用来展示；二是在 stdio 上探测对方是新版还是旧版（见下文）。

所以实际中常见的顺序是：Host 连上一个 server 时先发一次 `server/discover`，把版本、能力和 `instructions` 缓存起来，然后再发 `tools/list` 等请求。但这只是惯例，不是协议要求，跳过 discover 直接发 `tools/list` 也完全合法。唯一的例外是 stdio 上要兼容旧式 server 的客户端，规范建议（SHOULD）先发 discover 做探测。

## 版本协商

没有握手之后，版本协商变成了"每个请求各自协商"：

{{< mermaid >}}
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: 请求（_meta 里写着 protocolVersion）
    alt 服务端支持这个版本
        S-->>C: 正常结果
    else 不支持
        S-->>C: UnsupportedProtocolVersionError（附上支持的版本列表）
        Note over C: 从列表里选一个双方都支持的版本，重试
    end
{{< /mermaid >}}

错误长这样：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32022,
    "message": "Unsupported protocol version",
    "data": {
      "supported": ["2026-07-28", "2025-11-25"],
      "requested": "1900-01-01"
    }
  }
}
```

一个实现可以同时支持多个版本。

### 新旧两代的兼容

规范把版本分成两代：

- **Modern（新式）**：2026-07-28 及以后，每个请求自带元数据。
- **Legacy（旧式）**：2025-11-25 及以前，靠 `initialize` 握手建立会话。
- **Dual-era（双代）**：两种都支持的实现。

新旧怎么互相识别？取决于传输：

- **stdio**：客户端先发一个 `server/discover` 探测。返回正常的 `DiscoverResult`（就是上文 server/discover 一节里那个带 `supportedVersions` 的结果）说明对方是新式；返回 `UnsupportedProtocolVersionError` 等可识别的新式错误，说明是新式但版本不匹配，应该换版本重试，**不要**退回 `initialize`；返回其他错误或超时，说明是旧式，退回 `initialize` 握手。
- **Streamable HTTP**：直接发一个新式请求。如果返回 400，先看响应体：是可识别的新式 JSON-RPC 错误就说明对方是新式；否则退回 `initialize`。

规范给了一张完整的兼容矩阵，结论很好记：**新式客户端连旧式服务端会失败，旧式客户端连新式服务端也会失败，只要有一方是双代实现就能通。** 所以过渡期里，SDK 和主流客户端大多是双代实现。

另外，探测结果是服务端的属性，不是单个请求的属性。客户端应该在服务端进程（stdio）或源站（HTTP）的生命周期内缓存这个结果。

## 错误码

MCP 使用 JSON-RPC 的标准错误码：

| 错误码 | 含义 |
| - | - |
| `-32700` | Parse error，JSON 解析失败 |
| `-32600` | Invalid Request |
| `-32601` | Method not found |
| `-32602` | Invalid params（参数错误，也用于"资源不存在"） |
| `-32603` | Internal error |

JSON-RPC 把 `-32000` 到 `-32099` 留给实现自定义。MCP 2026-07-28 版把这个区间又分成两段：

- `-32000` 到 `-32019`：历史遗留区，各家实现之前已经在用了。新代码**不应**再用。
- `-32020` 到 `-32099`：保留给 MCP 规范，实现**不能**自己往里加码。

目前 MCP 定义的错误码：

| 错误码 | 名字 | 场景 |
| - | - | - |
| `-32020` | `HeaderMismatch` | HTTP 头和请求体里的值不一致（[（二）传输层]({{< relref "mcp-02-transports" >}})讲） |
| `-32021` | `MissingRequiredClientCapability` | 处理请求需要客户端没声明的能力 |
| `-32022` | `UnsupportedProtocolVersion` | 不支持请求的协议版本 |

一个历史变化值得注意：旧版里"资源不存在"用的是 `-32002`，新版改成了 `-32602`（Invalid params），和 JSON-RPC 对齐。客户端为了兼容旧服务端，仍然应该接受 `-32002`。

自定义的业务错误码建议放在 JSON-RPC 保留区间（`-32768` 到 `-32000`）**之外**。

还要区分**协议错误**和**工具执行错误**。工具执行失败（比如 API 调用失败、参数值不合法）不应该返回 JSON-RPC error，而是返回一个正常的结果，带上 `isError: true`，这样模型能看到错误信息并自我修正。这一点在[（三）服务端原语]({{< relref "mcp-03-server-primitives" >}})讲 Tools 时细说。

## JSON Schema

MCP 大量使用 JSON Schema，比如工具的 `inputSchema`、`outputSchema`，以及征询的 `requestedSchema`。规则是：

- 没有 `$schema` 字段时，默认按 **JSON Schema 2020-12** 解释。这里的 2020-12 是 **JSON Schema 规范自己的版本号**（2020 年 12 月发布的那一版），和 MCP 的版本无关。JSON Schema 的版本也用日期或草案编号命名，更早常见的还有 draft-07（2018 年）。
- 可以用 `$schema` 显式指定其他方言（比如 draft-07），实现至少要支持 2020-12。
- 安全要求：实现**不能**自动解析指向网络地址的 `$ref`（防 SSRF）；对 `anyOf`、`oneOf` 等组合关键字应该设置深度或数量上限，防止恶意 schema 拖垮校验器。

## 小结

- MCP 消息是 JSON-RPC 2.0 的请求、响应、通知，`id` 不能为 null。
- 2026-07-28 版只有客户端发起请求，服务端需要输入时用 MRTR。
- 协议是无状态的：每个请求在 `_meta` 里自带 `protocolVersion` 和 `clientCapabilities`，没有握手和会话。
- `server/discover` 取代了 `initialize`，返回支持的版本、能力和 `instructions`，但调用是可选的。
- 版本按请求协商，不支持时返回 `-32022` 和支持列表。
- MCP 自己的错误码在 `-32020` 到 `-32099` 区间。

下一篇：[MCP 协议系统学习（二）：传输层]({{< relref "mcp-02-transports" >}})。

## 参考资料

- [Base Protocol Overview](https://modelcontextprotocol.io/specification/2026-07-28/basic)
- [Architecture](https://modelcontextprotocol.io/specification/2026-07-28/architecture)
- [Versioning and Compatibility](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning)
- [Discovery](https://modelcontextprotocol.io/specification/2026-07-28/server/discover)
