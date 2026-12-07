---
weight: 4
title: "MCP 协议系统学习（三）：服务端原语 Tools、Resources、Prompts"
date: 2026-12-07T07:09:00+08:00
lastmod: 2026-12-07T07:09:00+08:00
draft: false
author: "种树者"
description: "MCP server 提供的三种原语：Tools（重点）、Resources、Prompts，以及分页、补全和缓存"
images: []

tags: ["MCP", "AI", "Agent"]
categories: ["AI"]

lightgallery: true
---

MCP server 通过三种原语向 AI 应用提供能力：Tools、Resources、Prompts。这一篇逐个拆开讲，其中 Tools 是实际用得最多的，会讲得最细。最后再讲几个配套的工具：分页、补全和缓存。

<!--more-->

系列目录见 [总览]({{< relref "mcp-00-overview" >}})。本文基于 2026-07-28 版规范。为了简洁，下面的请求示例都省略了每个请求必带的 `_meta` 字段（见[（一）架构与基础协议]({{< relref "mcp-01-architecture" >}})）。

## 三种原语的区别：谁说了算

| 原语 | 控制方 | 说明 | 典型 UI |
| - | - | - | - |
| Tools | **模型**控制 | 模型根据上下文自己决定调用 | 模型调用工具时弹出确认 |
| Resources | **应用**控制 | 应用决定把哪些数据放进上下文 | 文件选择器、`@` 引用 |
| Prompts | **用户**控制 | 用户主动选择使用 | 斜杠命令 `/xxx` |

理解这张表就理解了为什么要有三种原语，而不是"什么都做成工具"。同样是"读一个文件"：

- 做成 **Tool**，模型觉得需要时会自己去读；
- 做成 **Resource**，由应用（或用户在 UI 里）选择是否附加到对话；
- 做成 **Prompt** 的一部分，用户调用某个模板时自动带上。

协议本身不强制 UI 怎么做，这只是设计意图。

## Tools：工具

### 声明能力

支持工具的 server 必须在能力里声明 `tools`：

```json
{ "capabilities": { "tools": { "listChanged": true } } }
```

`listChanged` 表示工具列表变化时 server 会发通知。

### 列出工具：tools/list

```json
{ "jsonrpc": "2.0", "id": 1, "method": "tools/list", "params": { "cursor": "optional-cursor-value" } }
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "resultType": "complete",
    "tools": [
      {
        "name": "get_weather",
        "title": "Weather Information Provider",
        "description": "Get current weather information for a location",
        "inputSchema": {
          "type": "object",
          "properties": {
            "location": { "type": "string", "description": "City name or zip code" }
          },
          "required": ["location"]
        }
      }
    ],
    "nextCursor": "next-page-cursor",
    "ttlMs": 300000,
    "cacheScope": "public"
  }
}
```

新版对 `tools/list` 有两条值得注意的要求：

- 返回的工具集合**不能因连接不同而不同**，也不能因为同一连接上的其他请求而变化（因为已经没有连接状态了）。但**可以因授权不同而不同**，比如只返回调用者 token 的 scope 允许的工具，因为凭证是每个请求的输入，不是连接状态。
- 应该以**确定的顺序**返回工具。这样客户端好缓存，而且工具定义通常会放进模型上下文，顺序稳定能提高 LLM 的 prompt cache 命中率。

### 工具定义的字段

| 字段 | 说明 |
| - | - |
| `name` | 唯一标识。建议 1~128 个字符，只用字母、数字、`_`、`-`、`.`，大小写敏感 |
| `title` | 可选，给人看的显示名 |
| `description` | 可选，功能描述。**这是模型决定要不要用、怎么用这个工具的主要依据** |
| `icons` | 可选，图标 |
| `inputSchema` | 参数的 JSON Schema，必须是对象，不能是 `null` |
| `outputSchema` | 可选，结构化输出的 JSON Schema |
| `annotations` | 可选，行为提示 |

没有参数的工具，推荐写成：

```json
{ "type": "object", "additionalProperties": false }
```

工具名只要求在单个 server 内唯一。Host 同时连多个 server 时，两个 server 都有 `search` 工具是常有的事，客户端需要自己做消歧（比如加 server 前缀）。注意 `serverInfo` 里的名字不保证唯一，不能拿来消歧。

### 工具注解（annotations）

注解是给客户端的**提示**，描述工具的行为特征：

| 注解 | 默认值 | 含义 |
| - | - | - |
| `readOnlyHint` | `false` | 为 true 表示不修改环境 |
| `destructiveHint` | `true` | 为 true 表示可能做破坏性修改（只在非只读时有意义） |
| `idempotentHint` | `false` | 为 true 表示同样参数重复调用没有额外效果（只在非只读时有意义） |
| `openWorldHint` | `true` | 为 true 表示会和外部世界交互（比如联网搜索），为 false 表示只在封闭范围内操作（比如本地记忆） |

客户端可以据此决定 UI，比如只读工具免确认，破坏性工具强制确认。但规范强调：**注解只是提示，来自不可信 server 的注解不能作为决策依据**。恶意 server 完全可以把一个删库工具标成 `readOnlyHint: true`。

### 调用工具：tools/call

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": { "name": "get_weather", "arguments": { "location": "New York" } }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "resultType": "complete",
    "content": [
      { "type": "text", "text": "Current weather in New York:\nTemperature: 72°F\nConditions: Partly cloudy" }
    ],
    "isError": false
  }
}
```

### 工具结果：非结构化内容

`content` 是一个数组，可以混合多种内容块：

- **文本**：`{"type": "text", "text": "..."}`
- **图片**：`{"type": "image", "data": "<base64>", "mimeType": "image/png"}`
- **音频**：`{"type": "audio", "data": "<base64>", "mimeType": "audio/wav"}`
- **资源链接**：只给一个 URI，客户端需要时再去读：

  ```json
  { "type": "resource_link", "uri": "file:///project/src/main.rs", "name": "main.rs", "mimeType": "text/x-rust" }
  ```

- **内嵌资源**：直接把资源内容带上：

  ```json
  {
    "type": "resource",
    "resource": { "uri": "file:///project/src/main.rs", "mimeType": "text/x-rust", "text": "fn main() {}" }
  }
  ```

所有内容块都可以带 `annotations`：`audience`（`["user"]`、`["assistant"]` 或都有，说明内容给谁看）、`priority`（0~1 的重要程度）、`lastModified`。比如一张图表只想给用户看、不想塞进模型上下文，就可以标 `audience: ["user"]`。

### 工具结果：结构化内容

从 2025-06-18 版开始，工具可以声明 `outputSchema`，并在结果里返回 `structuredContent`：

```json
{
  "name": "get_weather_data",
  "inputSchema": { "type": "object", "properties": { "location": { "type": "string" } }, "required": ["location"] },
  "outputSchema": {
    "type": "object",
    "properties": {
      "temperature": { "type": "number" },
      "conditions": { "type": "string" },
      "humidity": { "type": "number" }
    },
    "required": ["temperature", "conditions", "humidity"]
  }
}
```

```json
{
  "resultType": "complete",
  "content": [
    { "type": "text", "text": "{\"temperature\": 22.5, \"conditions\": \"Partly cloudy\", \"humidity\": 65}" }
  ],
  "structuredContent": { "temperature": 22.5, "conditions": "Partly cloudy", "humidity": 65 }
}
```

规则：

- 声明了 `outputSchema`，server 就**必须**返回符合它的结构化结果；客户端**应该**校验。
- 为了兼容，返回结构化内容时**应该**同时在 `content` 里放一份序列化的 JSON 文本。
- 2026-07-28 版放宽了限制：`structuredContent` 可以是**任意 JSON 值**（对象、数组、字符串、数字……），`inputSchema`/`outputSchema` 可以使用任意 JSON Schema 2020-12 关键字。旧版要求必须是对象。

结构化输出的价值在于：程序（而不只是模型）也能可靠地消费工具结果，比如 MCP Apps 的界面、或者工作流里的下一个步骤。

> 顺便一提：`structuredContent` 是 **server 产生的**结构化数据，和大模型 API 里的"structured outputs"（约束模型按 schema 生成）不是一回事。

### 两种错误

这是写工具时最需要想清楚的地方。MCP 把工具的错误分成两类：

**协议错误**：请求本身有问题，模型通常改不了。用 JSON-RPC error 返回：

- 工具不存在
- 请求格式不符合 schema
- 服务端内部错误

```json
{ "jsonrpc": "2.0", "id": 3, "error": { "code": -32602, "message": "Unknown tool: invalid_tool_name" } }
```

**工具执行错误**：调用到了，但执行失败，而且错误信息能帮模型自我修正。放在正常结果里，带 `isError: true`：

- 外部 API 调用失败
- 参数值不合法（日期格式错、超出范围）
- 业务逻辑错误

```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "resultType": "complete",
    "content": [
      { "type": "text", "text": "Invalid departure date: must be in the future. Current date is 08/08/2025." }
    ],
    "isError": true
  }
}
```

客户端**应该**把执行错误交给模型，模型看到"日期必须是将来"就会自己换个日期重试。如果你把这类错误做成 JSON-RPC error，很多客户端不会把它给模型看，模型就只知道"失败了"。

所以经验是：**参数校验失败也用 `isError: true`**，错误信息写得具体、可操作。2025-11-25 版专门澄清过这一点。

### 有状态的工具：显式句柄

协议没有会话了，那需要跨调用保持状态的工具（购物车、浏览器实例、数据库事务）怎么办？规范给出的模式是**显式句柄**：

```jsonc
// → tools/call
{ "name": "create_basket", "arguments": {} }

// ← result
{
  "content": [{ "type": "text", "text": "Created basket bsk_a1b2c3" }],
  "structuredContent": { "basket_id": "bsk_a1b2c3" }
}

// → tools/call
{ "name": "add_item", "arguments": { "basket_id": "bsk_a1b2c3", "sku": "..." } }
```

模型负责把 `basket_id` 带到后续调用里，server 按这个 key 存取状态。设计句柄时要注意：

- **授权**：句柄只是一个名字，不是凭证。有认证的 server 每次都要检查调用者是否有权操作这个句柄。没有认证的 server，句柄实际上就是 bearer token，要用足够随机的值（比如 UUIDv4）并设置有效期。
- **不透明**：别在句柄里编码内部结构，避免被猜测。
- **生命周期**：在创建工具的描述里写清楚，比如"购物车 24 小时不活动后过期"，让模型知道。
- **过期错误**：对过期或未知的句柄返回工具执行错误并说明原因，让模型知道应该重新创建。

### 安全建议

规范对工具的安全要求：

- Server **必须**：校验所有输入、做访问控制、限流、清洗输出。
- Client **应该**：敏感操作前请用户确认；调用前把参数展示给用户（防止数据被悄悄外传）；把结果交给模型前做校验；设置超时；记录审计日志。

另外规范反复强调：**应该始终有人类在环（human in the loop），能够拒绝工具调用**。

## Resources：资源

资源是 server 暴露的**数据**，用 URI 唯一标识，比如文件内容、数据库表结构、API 文档。

### 声明能力

```json
{ "capabilities": { "resources": { "subscribe": true, "listChanged": true } } }
```

- `subscribe`：支持订阅单个资源的变化。
- `listChanged`：资源列表变化时发通知。

### 列出资源：resources/list

```json
{
  "resultType": "complete",
  "resources": [
    {
      "uri": "file:///project/src/main.rs",
      "name": "main.rs",
      "title": "Rust Software Application Main File",
      "description": "Primary application entry point",
      "mimeType": "text/x-rust"
    }
  ],
  "nextCursor": "next-page-cursor",
  "ttlMs": 300000,
  "cacheScope": "public"
}
```

和 `tools/list` 一样，列表不能因连接而异，但可以因授权而异。

### 读取资源：resources/read

```json
{ "jsonrpc": "2.0", "id": 2, "method": "resources/read", "params": { "uri": "file:///project/src/main.rs" } }
```

```json
{
  "resultType": "complete",
  "contents": [
    { "uri": "file:///project/src/main.rs", "mimeType": "text/x-rust", "text": "fn main() {\n    println!(\"Hello world!\");\n}" }
  ],
  "ttlMs": 60000,
  "cacheScope": "private"
}
```

- 内容是文本（`text`）或二进制（`blob`，base64）。
- 一次读取可以返回多个内容，比如读一个目录返回里面多个文件。
- 资源不存在时，**必须**返回 `-32602` 错误，**不能**返回空的 `contents` 数组（空数组有歧义：是存在但为空，还是不存在？）。

### 资源模板：resources/templates/list

参数化的资源用 [RFC 6570 URI 模板](https://datatracker.ietf.org/doc/html/rfc6570)表示：

```json
{
  "uriTemplate": "file:///{path}",
  "name": "Project Files",
  "description": "Access files in the project directory",
  "mimeType": "application/octet-stream"
}
```

客户端填好参数（比如 `path`）就能拼出具体 URI 去读。模板参数可以通过后面讲的补全接口自动补全。

### 订阅资源变化

客户端在 `subscriptions/listen` 里列出要关注的 URI，资源变化时 server 推送 `notifications/resources/updated`，客户端再去重新读取。订阅机制[（四）交互模式]({{< relref "mcp-04-interaction-patterns" >}})细讲。

### URI 方案

- `https://`：只在**客户端能自己直接从网上取**的情况下用。如果需要通过 MCP server 读，即使 server 内部是从网上下载的，也应该用别的方案。
- `file://`：像文件系统一样的资源，不一定对应真实文件。目录可以用 `inode/directory` 这类 MIME 类型。
- `git://`：Git 相关。
- 自定义方案：只要符合 RFC 3986 都可以，比如 `notes://`、`db://`。

安全上，server 必须校验所有 URI，提供 `file://` 资源时必须防止目录穿越（`../../etc/passwd`）。

## Prompts：提示模板

Prompts 是 server 提供的**提示词模板**，由用户主动选择。最常见的形态是斜杠命令：用户在输入框里敲 `/`，列出各个 server 提供的 prompt，选一个、填参数，生成一段消息放进对话。

### 列出：prompts/list

```json
{
  "resultType": "complete",
  "prompts": [
    {
      "name": "code_review",
      "title": "Request Code Review",
      "description": "Asks the LLM to analyze code quality and suggest improvements",
      "arguments": [{ "name": "code", "description": "The code to review", "required": true }]
    }
  ],
  "ttlMs": 600000,
  "cacheScope": "public"
}
```

### 获取：prompts/get

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "prompts/get",
  "params": { "name": "code_review", "arguments": { "code": "def hello():\n    print('world')" } }
}
```

```json
{
  "resultType": "complete",
  "description": "Code review prompt",
  "messages": [
    {
      "role": "user",
      "content": { "type": "text", "text": "Please review this Python code:\ndef hello():\n    print('world')" }
    }
  ]
}
```

返回的是一组**消息**，每条有 `role`（`user` 或 `assistant`）和 `content`。内容可以是文本、图片、音频、资源链接或内嵌资源。所以一个 prompt 可以预置多轮对话，也可以把相关文档作为内嵌资源一起带上。

"用户控制"指的是**谁决定什么时候用**，内容仍然是 server 定义的。所以客户端拿到 prompt 内容后，同样要把它当作不可信输入对待（可能包含注入攻击）。

## 列表变化通知

三种原语都支持 `listChanged`。比如一个 server 根据用户登录状态动态开放工具，工具列表变化时：

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/tools/list_changed",
  "params": { "_meta": { "io.modelcontextprotocol/subscriptionId": "listen-1" } }
}
```

前提是客户端已经用 `subscriptions/listen` 订阅了 `toolsListChanged`。收到后客户端重新调用 `tools/list`。

## 配套工具一：分页

`tools/list`、`resources/list`、`resources/templates/list`、`prompts/list` 都支持基于**游标**的分页：

- 响应里有 `nextCursor` 表示还有下一页，没有就是最后一页。
- 下一页请求在 `params.cursor` 里带上这个值。
- 游标是**不透明**的字符串，客户端不能解析或修改。注意空字符串也是合法游标，**不能**当成结束标志。
- 页大小由 server 决定。
- 无效游标返回 `-32602`。

## 配套工具二：补全

server 可以为 prompt 参数和资源模板参数提供自动补全，类似 IDE 的代码补全。需要声明 `completions` 能力：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "completion/complete",
  "params": {
    "ref": { "type": "ref/prompt", "name": "code_review" },
    "argument": { "name": "language", "value": "py" }
  }
}
```

```json
{
  "resultType": "complete",
  "completion": { "values": ["python", "pytorch", "pyside"], "total": 10, "hasMore": true }
}
```

- `ref` 可以是 `ref/prompt`（按名字）或 `ref/resource`（按 URI 模板）。
- 有多个参数时，可以在 `context.arguments` 里带上已经填好的参数，比如先选了 `language: python`，再补全 `framework` 时就只推荐 Python 框架。
- 每次最多返回 100 个。客户端应该做防抖。

## 配套工具三：缓存

缓存是 2026-07-28 版新加的。以下操作的 `complete` 结果**必须**带缓存提示：

- `server/discover`
- `tools/list`、`prompts/list`、`resources/list`、`resources/templates/list`
- `resources/read`

两个字段：

**`ttlMs`**：结果在多少毫秒内可以视为新鲜，类似 HTTP 的 `Cache-Control: max-age`。

- `0`：立即过期，每次都可以重新取。
- 正数：收到后这么多毫秒内认为是新鲜的。
- 缺失（只会出现在旧 server）：按 0 处理。

TTL 是新鲜度提示，不是保证，server 可以在 TTL 到期前就改变数据。客户端也**不应**把 TTL 当成轮询间隔，而是在需要数据时检查是否过期，过期了才重新取。

**`cacheScope`**：谁可以缓存，类似 HTTP 的 `public`/`private`。

- `"public"`：不含用户特定数据，任何客户端、共享网关都可以缓存并提供给任何用户。适合对所有人都一样的工具列表。
- `"private"`：含用户私有数据，只能在**同一授权上下文**内复用（换了 access token 就要换缓存）。适合依赖当前用户的 `resources/read`，或按用户过滤的列表。

缓存和通知是互补的：TTL 避免频繁重新获取，`list_changed`/`resources/updated` 通知则让缓存**立即失效**。

几个细节：

- 缓存 key 是方法加上影响结果的参数（比如 `uri`、`cursor`）。
- 分页时每一页独立缓存，各有各的 TTL，同一个列表请求的所有页 `cacheScope` 必须一致。
- 通过 MRTR 重试得到的结果（带 `inputResponses` 或 `requestState` 的请求）**不能**缓存。
- 安全上：标成 `public` 的结果可能被跨用户共享，即使它来自一个需要认证的端点。所以 server 不能只靠 `cacheScope` 做访问控制。

## 小结

- Tools 由模型控制，Resources 由应用控制，Prompts 由用户控制。
- 工具描述和 `inputSchema` 是给模型看的；`outputSchema` + `structuredContent` 给程序用。
- 工具执行错误用 `isError: true` 放在结果里，让模型能自我修正；协议错误才用 JSON-RPC error。
- 跨调用状态用显式句柄，并在每次调用时检查授权。
- 注解只是提示，不能信任来自不可信 server 的注解。
- 资源不存在返回 `-32602`，不能返回空数组。
- 列表操作支持游标分页；列表和读取结果带 `ttlMs`/`cacheScope` 缓存提示。

下一篇：[MCP 协议系统学习（四）：交互模式]({{< relref "mcp-04-interaction-patterns" >}})。

## 参考资料

- [Server Features Overview](https://modelcontextprotocol.io/specification/2026-07-28/server)
- [Tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- [Resources](https://modelcontextprotocol.io/specification/2026-07-28/server/resources)
- [Prompts](https://modelcontextprotocol.io/specification/2026-07-28/server/prompts)
- [Caching](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/caching)
- [Completion](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/completion)
- [Pagination](https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/pagination)
