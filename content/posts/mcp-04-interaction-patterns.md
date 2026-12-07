---
weight: 4
title: "MCP 协议系统学习（四）：交互模式 MRTR、Elicitation 与订阅"
date: 2026-12-07T07:12:00+08:00
lastmod: 2026-12-07T07:12:00+08:00
draft: false
author: "种树者"
description: "服务端需要用户输入时怎么办（MRTR 与 Elicitation）、怎么订阅变化通知、进度和取消，以及 Sampling/Roots/Logging 为什么被废弃"
images: []

tags: ["MCP", "AI", "Agent"]
categories: ["AI"]

lightgallery: true
---

前面讲的都是最简单的"一问一答"。实际场景要复杂一些：工具执行到一半需要用户确认；客户端想在工具列表变化时得到通知；长操作需要报告进度、需要能取消。这一篇讲 MCP 怎么处理这些交互，重点是 2026-07-28 版新引入的 **Multi Round-Trip Requests（MRTR）**。

<!--more-->

系列目录见 [总览]({{< relref "mcp-00-overview" >}})。本文基于 2026-07-28 版规范。

## 问题：服务端需要客户端的输入

假设有一个 `clear_notes` 工具，删除前需要用户确认。或者一个部署工具，执行时才发现需要用户选择环境。服务端要在处理请求的**中途**向客户端要东西。

### 旧版的做法：服务端发请求

旧版里，服务端可以在处理 `tools/call` 的过程中，主动给客户端发一个 `elicitation/create` 请求，等客户端回复后再继续：

{{< mermaid >}}
sequenceDiagram
    participant C as Client
    participant LB as 负载均衡
    participant A as Server 实例 A
    participant B as Server 实例 B
    C->>LB: tools/call
    LB->>A: tools/call
    A-->>C: (SSE 流上) elicitation/create 请求
    Note over C: 问用户
    C->>LB: elicitation 的响应（新的 HTTP POST）
    LB->>B: 被分到了实例 B！
    Note over A,B: A 还在等，但答案到了 B<br/>需要共享存储或粘性路由
    A-->>C: 最终结果
{{< /mermaid >}}

单机时这没问题，但远程 server 一旦水平扩展就麻烦了：客户端的回复是一个新的 HTTP 请求，负载均衡可能把它分到另一台实例上，而原来那台实例还挂着一个等待中的工具调用。要么做粘性路由，要么在实例之间共享状态。规范作者在 SEP-2322 里指出，绝大多数 MCP 工具其实是"无状态"的（比如查天气、读邮件），却要为这种场景付出复杂的部署代价。

### 新版的做法：MRTR

2026-07-28 版的思路是：**服务端不发请求，而是在响应里说"我还需要这些信息"，客户端拿到信息后带着它重新发一遍原请求。**

{{< mermaid >}}
sequenceDiagram
    participant U as 用户
    participant C as Client
    participant S as Server
    C->>S: tools/call (id: 1)
    Note over S: 需要用户确认
    S-->>C: InputRequiredResult (id: 1)<br/>inputRequests + requestState
    Note over C,S: 第一个请求到此结束
    C->>U: 弹出确认框
    U-->>C: 确认
    C->>S: tools/call (id: 2)<br/>原参数 + inputResponses + requestState
    Note over S: 根据 requestState 恢复上下文
    S-->>C: 最终结果 (id: 2)
{{< /mermaid >}}

两个请求是**完全独立**的，第二个请求可以被任何一台实例处理，因为它自己携带了所需的全部信息。

## MRTR 的三个核心类型

### InputRequiredResult

服务端返回的"还需要输入"结果，`resultType` 是 `"input_required"`：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "resultType": "input_required",
    "inputRequests": {
      "github_login": {
        "method": "elicitation/create",
        "params": {
          "mode": "form",
          "message": "Please provide your GitHub username",
          "requestedSchema": {
            "type": "object",
            "properties": { "name": { "type": "string" } },
            "required": ["name"]
          }
        }
      }
    },
    "requestState": "AEAD-protected blob"
  }
}
```

- `inputRequests`：一个 map，key 是服务端起的名字，value 是要客户端处理的请求。可以一次要多个。
- `requestState`：一个**不透明字符串**，只有服务端自己懂。服务端把"处理到哪一步了"编码进去，客户端原样带回来。
- 两个字段至少要有一个。

`inputRequests` 里的请求只能是三种：`elicitation/create`（征询用户）、`sampling/createMessage`（借用客户端的模型，已废弃）、`roots/list`（获取工作区目录，已废弃）。

### InputResponses

客户端重试时带上的答案，key 和 `inputRequests` 一一对应：

```json
{
  "github_login": {
    "action": "accept",
    "content": { "name": "octocat" }
  }
}
```

### 重试请求

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "get_weather",
    "arguments": { "location": "New York" },
    "inputResponses": {
      "github_login": { "action": "accept", "content": { "name": "octocat" } }
    },
    "requestState": "eyJsb2NhdGlvbiI6Ik5ldyBZb3JrIn0..."
  }
}
```

注意 **`id` 必须和第一次不同**，因为这是两个独立的请求。

## MRTR 的规则

**哪些请求可以返回 `InputRequiredResult`**：只有 `tools/call`、`resources/read`、`prompts/get` 三个。其他请求不行。

**服务端的规则**：

1. 不能发客户端没声明支持的请求。客户端没声明 `elicitation` 能力，就不能在 `inputRequests` 里放 `elicitation/create`。
2. 不能假设客户端一定会处理并重试。
3. 可以多轮：客户端答完一轮后，服务端还可以再返回 `InputRequiredResult` 继续要。客户端漏答了必要信息，应该再要一次而不是直接报错。
4. **必须把 `requestState` 当作攻击者可控的输入**。如果它影响授权、资源访问或业务逻辑，必须做完整性保护（HMAC 或 AEAD），校验失败就拒绝。
5. 为了防重放，应该在受保护的 `requestState` 里放入：已认证的用户身份（拒绝别人拿来用）、较短的过期时间、原始请求的标识（比如方法名和关键参数的摘要，拒绝用在别的请求上）。如果某个状态只能用一次（比如一次性兑换），必须在服务端自己保证。

**客户端的规则**：

1. 收到 `inputRequests`，要先准备好所有答案再重试；没有 `inputRequests` 只有 `requestState` 的话，可以直接重试。
2. `requestState` 必须**原样**带回，不能解析、修改；服务端没给就不能带。
3. `inputRequests` 和 `requestState` 只用于这一次重试，不能用到同时在发的其他请求上。

## 实际跑一遍

我用官方 Python SDK（`mcp` 2.3.0）写了一个需要确认的删除工具（完整代码见[（七）动手实践]({{< relref "mcp-07-hands-on" >}})）：

```python
class Confirm(BaseModel):
    confirm: bool


def ask_confirm(book: str) -> Elicit[Confirm]:
    return Elicit(f"确定要删除《{book}》的全部笔记吗？", Confirm)


@mcp.tool()
def clear_notes(book: str, answer: Annotated[Confirm, Resolve(ask_confirm)]) -> str:
    """删除某本书的全部笔记（会先请用户确认）。"""
    if not answer.confirm:
        return "已取消，笔记保留。"
    removed = len(NOTES.pop(book, []))
    return f"已删除《{book}》的 {removed} 条笔记。"
```

`answer` 参数不是模型填的，而是由 `ask_confirm` 这个"解析器"通过征询用户得到的。SDK 会自动把它变成 MRTR 交互。然后我直接往 stdin 里写 JSON 来观察线上的消息（省略了部分 `_meta`）。

**第一次：客户端没声明 elicitation 能力。** 服务端不能发征询，直接报 `-32021`：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32021,
    "message": "Client did not declare the form elicitation capability required by resolver '__main__:ask_confirm'",
    "data": { "requiredCapabilities": { "elicitation": { "form": {} } } }
  }
}
```

**第二次：声明了 `"elicitation": {"form": {}}`。** 服务端返回 `input_required`：

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "resultType": "input_required",
    "inputRequests": {
      "__main__:ask_confirm": {
        "method": "elicitation/create",
        "params": {
          "mode": "form",
          "message": "确定要删除《围城》的全部笔记吗？",
          "requestedSchema": {
            "type": "object",
            "properties": { "confirm": { "type": "boolean", "title": "Confirm" } },
            "required": ["confirm"]
          }
        }
      }
    },
    "requestState": "v1.gxqIoAlYdHdFhuN0y_5atVfz63wvoYOe9Xt8QuzCTmVf..."
  }
}
```

可以看到 SDK 生成的 `requestState` 是一段加密过的字符串，客户端看不懂也改不了。

**第三次：带着答案和 `requestState` 重试（新的 id）。** 拿到最终结果：

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "resultType": "complete",
    "content": [{ "type": "text", "text": "已删除《围城》的 1 条笔记。" }],
    "isError": false
  }
}
```

## Elicitation：向用户征询信息

MRTR 是"怎么要"的机制，Elicitation 是"要什么"。它是当前规范里客户端唯一一个没有被废弃的能力。

### 声明能力

客户端在每个请求的 `clientCapabilities` 里声明：

```json
{ "elicitation": { "form": {}, "url": {} } }
```

空对象 `"elicitation": {}` 等同于只支持 `form`。

### 表单模式（form）

服务端给一个 `requestedSchema`，客户端据此生成表单。为了让客户端好实现，schema 被限制为**扁平对象**，属性只能是：

- 字符串（可带 `minLength`、`maxLength`、`format`：`email`、`uri`、`date`、`date-time`）
- 数字或整数（可带 `minimum`、`maximum`）
- 布尔
- 枚举：单选用 `enum` 或带标题的 `oneOf`；多选用 `type: "array"` 加 `items.enum` 或 `items.anyOf`

每种都可以有 `default`，客户端应该预填。不支持嵌套对象和一般数组。

### URL 模式（url）

有些信息**不应该经过 MCP 客户端**，比如密码、API key、支付信息、第三方 OAuth 授权。这时服务端给一个 URL，让用户在浏览器里完成：

```json
{
  "method": "elicitation/create",
  "params": {
    "mode": "url",
    "url": "https://mcp.example.com/ui/set_api_key",
    "message": "Please provide your API key to continue."
  }
}
```

客户端返回 `{"action": "accept"}` 只表示**用户同意打开链接**，不表示操作完成了。用户在浏览器里操作完之后，客户端重试原请求，服务端根据 `requestState` 或自己存的状态判断是否完成：完成了就返回结果，没完成就再返回一次 `InputRequiredResult`。

{{< admonition tip "旧版差异" >}}
2025-11-25 版的 URL 模式有一个 `elicitationId` 字段和 `notifications/elicitation/complete` 通知，服务端用它告诉客户端"用户已经完成了"。2026-07-28 版把这两个都删了，因为在 MRTR 下客户端重试一次就知道结果，不再需要服务端主动通知。
{{< /admonition >}}

URL 模式的一个典型用途是：MCP server 需要代表用户访问第三方服务（比如 GitHub），于是让用户通过浏览器完成 GitHub 的 OAuth 授权，token 保存在 MCP server 那边，**不经过 MCP 客户端**。注意这和"客户端访问 MCP server 本身的授权"是两回事，后者见[（五）授权与安全]({{< relref "mcp-05-auth-security" >}})。

### 三种响应动作

| action | 含义 | 例子 |
| - | - | - |
| `accept` | 用户明确同意并提交 | 点了"提交"。表单模式带 `content`，URL 模式不带 |
| `decline` | 用户明确拒绝 | 点了"拒绝" |
| `cancel` | 用户没做选择就关掉了 | 关了对话框、按了 Esc |

服务端要分别处理这三种情况，比如 decline 时提供替代方案，cancel 时稍后再问。

### 安全要求

- 服务端**不能**用表单模式要密码、API key、access token、支付凭证这类敏感信息，**必须**用 URL 模式。（姓名、邮箱这类一般信息不在禁止之列。）
- 客户端必须清楚显示是哪个 server 在要信息，提供拒绝和取消选项；表单模式要让用户提交前能检查修改。
- URL 模式下，客户端**不能**预取 URL，**不能**未经同意就打开，必须完整显示 URL，最好突出显示域名、对 Punycode 等可疑 URL 给出警告；打开方式要保证客户端和模型看不到页面内容（比如 iOS 上用 SFSafariViewController 而不是 WKWebView）。
- 服务端不能在 URL 里放用户的敏感信息，也不能给"预先认证好"的 URL。
- 服务端必须确认打开 URL 的人就是发起请求的那个用户，否则会被钓鱼：攻击者把自己触发的授权链接发给受害者，受害者完成授权后，token 被绑定到攻击者的账户上。规范建议 URL 先指向 MCP server 自己的一个 connect 页面，在那里核对浏览器会话的用户和发起征询的用户是否一致，再跳转到第三方授权页。

## 订阅：subscriptions/listen

另一类交互是**服务端推送变化**：工具列表变了、某个资源更新了。2026-07-28 版用一个统一的 `subscriptions/listen` 请求来处理，取代了旧版的 `resources/subscribe`、`resources/unsubscribe` 和 HTTP 的 GET 推送流。

### 打开订阅

客户端发一个请求，说明要订阅哪些通知：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "subscriptions/listen",
  "params": {
    "_meta": { "...": "..." },
    "notifications": {
      "toolsListChanged": true,
      "resourceSubscriptions": ["file:///project/config.json"]
    }
  }
}
```

可订阅的类型：

| 字段 | 收到的通知 |
| - | - |
| `toolsListChanged` | `notifications/tools/list_changed` |
| `promptsListChanged` | `notifications/prompts/list_changed` |
| `resourcesListChanged` | `notifications/resources/list_changed` |
| `resourceSubscriptions`（URI 数组） | 这些资源的 `notifications/resources/updated` |

服务端**不能**发客户端没订阅的通知类型。

### 确认

服务端的第一条消息必须是确认，里面列出它**实际同意**的订阅（不支持的类型会被去掉）：

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/subscriptions/acknowledged",
  "params": {
    "_meta": { "io.modelcontextprotocol/subscriptionId": 1 },
    "notifications": {
      "toolsListChanged": true,
      "resourceSubscriptions": ["file:///project/config.json"]
    }
  }
}
```

### 接收通知

之后每条通知都带 `subscriptionId`，值就是 `subscriptions/listen` 请求的 JSON-RPC `id`：

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/resources/updated",
  "params": {
    "_meta": { "io.modelcontextprotocol/subscriptionId": 1 },
    "uri": "file:///project/config.json"
  }
}
```

客户端可以同时开多个订阅，靠 `subscriptionId` 区分。在 stdio 上所有消息共用一条通道，这个字段尤其重要。

### 结束订阅

- 客户端取消：HTTP 上关掉 SSE 流，stdio 上发 `notifications/cancelled` 引用订阅请求的 id。
- 服务端主动结束（比如要关机）：应该先对原来的 `subscriptions/listen` 请求回一个正常的完成结果，再关流。这样客户端知道是正常结束，而不是意外断线。
- 底层连接断了：客户端可以视为意外断开并重新订阅。服务端不保存订阅状态，所以断线重连后必须重新发 `subscriptions/listen`。

{{< admonition note "订阅是一个长期请求" >}}
`subscriptions/listen` 仍然是"请求-响应"，只不过响应是一个长期打开的通知流。订阅的状态只属于这个请求本身，不属于底层连接。这和"无状态"并不矛盾。
{{< /admonition >}}

## 进度通知

长时间运行的请求可以报告进度。客户端在请求的 `_meta` 里放一个 `progressToken`：

```json
{ "jsonrpc": "2.0", "id": 1, "method": "tools/call", "params": { "name": "import_data", "_meta": { "progressToken": "abc123" } } }
```

服务端就可以在处理过程中发：

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/progress",
  "params": { "progressToken": "abc123", "progress": 50, "total": 100, "message": "正在导入第 50 条……" }
}
```

规则：

- `progressToken` 由客户端选，在所有进行中的请求里唯一。
- `progress` 必须单调递增，即使 `total` 未知。都可以是浮点数。
- 服务端可以选择不发进度，频率也由它定。请求完成后不能再发。
- 进度通知只走它所属请求的响应流（HTTP 上就是那个请求的 SSE 流），不走订阅流。

## 取消与超时

前面传输层已经讲过：HTTP 上关流即取消，stdio 上发 `notifications/cancelled`。补充几点：

- 双方都应该给请求设超时。超时后发送方取消请求、不再等待。SDK 应该允许按请求配置超时。
- 收到进度通知时**可以**重置超时计时，但仍然应该有一个最大超时，防止对方一直发进度却不结束。
- 取消有竞态：取消通知可能在请求处理完之后才到。双方都要能优雅处理，客户端应该忽略取消之后才到的响应。
- 服务端发的 `notifications/cancelled` 只有一种用途：结束一个 `subscriptions/listen` 订阅。

## 被废弃的三个功能

2026-07-28 版把三个功能标记为**废弃（Deprecated）**。按照新的功能生命周期政策，废弃的功能至少还会保留 12 个月（最早在 2027-07-28 之后的版本里删除），但新实现不应该再采用。

### Sampling（采样）

Sampling 让 server 借用客户端的大模型生成内容：server 发一个 `sampling/createMessage`，客户端调用自己的模型，把结果返回。2025-11-25 版还支持在采样中使用工具。好处是 server 不需要自己的 API key。

废弃原因（SEP-2577）：实现复杂，需要人工审批、模型选择逻辑、安全考虑，还要支持工具循环，导致客户端支持很少；而 server 真需要大模型的话，直接调用模型厂商的 API 更简单，还能完全控制模型、参数和流式输出。

### Roots（根目录）

Roots 让客户端告诉 server "你应该关注这些目录"，比如 IDE 打开的工作区。

废弃原因：支持的客户端很少；语义模糊，规范说它只是"参考"，server 不必遵守；而且有更明确的替代方式：通过工具参数、资源 URI、server 配置或环境变量传递目录。

### Logging（日志）

Logging 让 server 通过协议给客户端发结构化日志（`notifications/message`），客户端设置日志级别。新版里级别改成了每个请求在 `_meta` 的 `io.modelcontextprotocol/logLevel` 中指定，没带这个字段的请求，服务端就不能发日志通知。

废弃原因：stderr 和 OpenTelemetry 已经是成熟的日志和可观测性方案，比在应用协议里塞一个日志通道更合适。替代方案是：stdio server 写 stderr，需要结构化观测的用 OpenTelemetry（MCP 也在 `_meta` 里预留了 `traceparent` 等字段用于链路追踪）。

另外，旧版的 `ping` 请求和 `notifications/roots/list_changed` 通知在 2026-07-28 版中被直接删除了。

## 小结

- 2026-07-28 版的服务端不能主动发请求。需要客户端输入时，返回 `InputRequiredResult`，客户端带着 `inputResponses` 和原样的 `requestState` 重试，这就是 MRTR。
- MRTR 只用于 `tools/call`、`resources/read`、`prompts/get`；`requestState` 必须做完整性保护和防重放。
- Elicitation 有表单和 URL 两种模式，敏感信息必须走 URL 模式；响应分 accept、decline、cancel 三种。
- `subscriptions/listen` 统一了变化通知，每条通知带 `subscriptionId`。
- 进度用 `progressToken` + `notifications/progress`；取消在 HTTP 上关流、在 stdio 上发通知。
- Sampling、Roots、Logging 已废弃，新实现不要再用。

下一篇：[MCP 协议系统学习（五）：授权与安全]({{< relref "mcp-05-auth-security" >}})。

## 参考资料

- [Message Patterns](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns)
- [Multi Round-Trip Requests](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/mrtr)
- [Elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation)
- [Subscriptions](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/subscriptions)
- [Progress](https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/progress)
- [SEP-2322: Multi Round-Trip Requests](https://modelcontextprotocol.io/seps/2322-MRTR)
- [SEP-2577: Deprecate Roots, Sampling, and Logging](https://modelcontextprotocol.io/seps/2577-deprecate-roots-sampling-and-logging)
