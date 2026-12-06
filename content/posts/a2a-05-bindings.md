---
weight: 5
title: "A2A 协议（五）：协议绑定、版本协商、错误与扩展"
date: 2026-12-07T07:20:00+08:00
lastmod: 2026-12-07T07:20:00+08:00
draft: false
author: "种树者"
description: "A2A 协议系列第五篇：JSON-RPC、gRPC、HTTP+JSON 三种绑定对照，A2A-Version 版本协商，错误模型，以及 Extensions 扩展机制"
images: []

tags: ["A2A", "AI Agent", "gRPC"]
categories: ["AI"]

lightgallery: true
---

本文是 A2A 协议系列的第五篇。前面几篇都在讲抽象的操作和数据模型，这一篇落到"线上"：同一个 `SendMessage`，在网络上到底长什么样？版本怎么协商？出错怎么表示？协议不够用了怎么扩展？

## 为什么要有三种绑定

[第一篇]({{< ref "a2a-01-overview.md" >}})讲过，A2A 规范分三层，最下面一层是协议绑定。v1.0 官方定义了三种：

| 绑定 | `protocolBinding` 取值 | 特点 | 适合 |
| --- | --- | --- | --- |
| **JSON-RPC 2.0** | `JSONRPC` | 单一端点，方法名放在请求体里；流式用 SSE | 最常用；和 MCP 风格接近，Python/JS 生态现成工具多 |
| **gRPC** | `GRPC` | Protocol Buffers + HTTP/2，强类型，服务端流 | 内部微服务、高吞吐、多语言强类型 |
| **HTTP+JSON/REST** | `HTTP+JSON` | 资源化 URL + HTTP 动词；流式用 SSE | 习惯 REST 的团队、网关和缓存友好 |

三种绑定承载的是**同一个数据模型、同一组操作**。规范对同时提供多种绑定的 Agent 有"功能等价"的硬性要求：

- 提供相同的操作和能力；
- 对相同请求返回语义等价的结果；
- 错误映射一致；
- 支持相同的认证方案。

客户端从 Agent Card 的 `supportedInterfaces` 里按顺序选第一个自己支持的绑定（见[第二篇]({{< ref "a2a-02-agent-card.md" >}})）。

## 方法对照表

| 功能 | JSON-RPC 方法 | gRPC 方法 | REST 端点 |
| --- | --- | --- | --- |
| 发送消息 | `SendMessage` | `SendMessage` | `POST /message:send` |
| 流式发送 | `SendStreamingMessage` | `SendStreamingMessage` | `POST /message:stream` |
| 查询任务 | `GetTask` | `GetTask` | `GET /tasks/{id}` |
| 列出任务 | `ListTasks` | `ListTasks` | `GET /tasks` |
| 取消任务 | `CancelTask` | `CancelTask` | `POST /tasks/{id}:cancel` |
| 订阅任务 | `SubscribeToTask` | `SubscribeToTask` | `POST /tasks/{id}:subscribe` |
| 创建推送配置 | `CreateTaskPushNotificationConfig` | 同左 | `POST /tasks/{id}/pushNotificationConfigs` |
| 查询推送配置 | `GetTaskPushNotificationConfig` | 同左 | `GET /tasks/{id}/pushNotificationConfigs/{configId}` |
| 列出推送配置 | `ListTaskPushNotificationConfigs` | 同左 | `GET /tasks/{id}/pushNotificationConfigs` |
| 删除推送配置 | `DeleteTaskPushNotificationConfig` | 同左 | `DELETE /tasks/{id}/pushNotificationConfigs/{configId}` |
| 获取扩展名片 | `GetExtendedAgentCard` | `GetExtendedAgentCard` | `GET /extendedAgentCard` |

v1.0 把三种绑定的方法名统一成了 gRPC 风格的 PascalCase，REST 路径则遵循 Google API 设计规范（AIP）里的自定义方法写法（`资源:动作`）。

{{< admonition note "旧版对照" >}}
v0.3 的 JSON-RPC 方法名是 `message/send`、`message/stream`、`tasks/get`、`tasks/cancel`、`tasks/resubscribe`、`tasks/pushNotificationConfig/set` 这种斜杠风格，REST 路径也带 `/v1/` 前缀。v1.0 统一改成了上表的形式。如果一个 Agent 同时要服务新老客户端，可以在 `supportedInterfaces` 里分别声明 `0.3` 和 `1.0` 两个接口。
{{< /admonition >}}

## 同一个请求，三种写法

以"发一条消息"为例。

### JSON-RPC 2.0

所有方法共用一个端点（就是 `supportedInterfaces` 里声明的 `url`），方法名放在 `method` 字段：

```http
POST /a2a/v1 HTTP/1.1
Host: agent.example.com
Content-Type: application/json
A2A-Version: 1.0
Authorization: Bearer eyJhbGciOi...

{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "SendMessage",
  "params": {
    "message": {
      "messageId": "m-1",
      "role": "ROLE_USER",
      "parts": [{"text": "你好"}]
    }
  }
}
```

响应：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "task": {
      "id": "t-1",
      "contextId": "c-1",
      "status": {"state": "TASK_STATE_COMPLETED"},
      "artifacts": [{"artifactId": "a-1", "parts": [{"text": "你好！有什么可以帮你？"}]}]
    }
  }
}
```

`params` 就是 `SendMessageRequest` 的 JSON 形式，`result` 是 `SendMessageResponse`（`task` 和 `message` 二选一）。

### HTTP+JSON/REST

操作体现在 URL 和 HTTP 动词上，请求体就是 `SendMessageRequest` 本身：

```http
POST /a2a/json/message:send HTTP/1.1
Host: agent.example.com
Content-Type: application/json
A2A-Version: 1.0
Authorization: Bearer eyJhbGciOi...

{
  "message": {
    "messageId": "m-1",
    "role": "ROLE_USER",
    "parts": [{"text": "你好"}]
  }
}
```

响应体就是 `SendMessageResponse`，不再有 JSON-RPC 的外壳。GET/DELETE 请求的参数放在路径和查询串里，参数名同样用 camelCase：

```http
GET /a2a/json/tasks/t-1?historyLength=10 HTTP/1.1
```

多租户时，路径前面加上租户：`POST /{tenant}/message:send`。

### gRPC

gRPC 直接使用规范里的 `a2a.proto`，服务定义节选：

```protobuf
package lf.a2a.v1;

service A2AService {
  rpc SendMessage(SendMessageRequest) returns (SendMessageResponse);
  rpc SendStreamingMessage(SendMessageRequest) returns (stream StreamResponse);
  rpc GetTask(GetTaskRequest) returns (Task);
  rpc ListTasks(ListTasksRequest) returns (ListTasksResponse);
  rpc CancelTask(CancelTaskRequest) returns (Task);
  rpc SubscribeToTask(SubscribeToTaskRequest) returns (stream StreamResponse);
  rpc CreateTaskPushNotificationConfig(TaskPushNotificationConfig) returns (TaskPushNotificationConfig);
  rpc GetTaskPushNotificationConfig(GetTaskPushNotificationConfigRequest) returns (TaskPushNotificationConfig);
  rpc ListTaskPushNotificationConfigs(ListTaskPushNotificationConfigsRequest) returns (ListTaskPushNotificationConfigsResponse);
  rpc DeleteTaskPushNotificationConfig(DeleteTaskPushNotificationConfigRequest) returns (google.protobuf.Empty);
  rpc GetExtendedAgentCard(GetExtendedAgentCardRequest) returns (AgentCard);
}
```

（实际文件里每个 rpc 还带有 `google.api.http` 注解，REST 绑定的 URL 就是从这些注解来的。）

客户端用生成的 stub 调用，A2A 的服务参数通过 gRPC metadata 传递（下面是 Go 的示意代码，`a2a` 是由 `a2a.proto` 生成的包）：

```go
md := metadata.Pairs(
    "authorization", "Bearer token",
    "a2a-version", "1.0",
)
ctx := metadata.NewOutgoingContext(context.Background(), md)
resp, err := client.SendMessage(ctx, &a2a.SendMessageRequest{
    Message: &a2a.Message{
        MessageId: "m-1",
        Role:      a2a.Role_ROLE_USER,
        Parts:     []*a2a.Part{{Content: &a2a.Part_Text{Text: "你好"}}},
    },
})
```

流式方法直接用 gRPC 的服务端流，不需要 SSE。

### JSON 序列化的统一规则

JSON-RPC 和 REST 两种 JSON 绑定共享同一套序列化规则，都遵循 ProtoJSON：

- 字段名用 **camelCase**（proto 里的 `context_id` → JSON 里的 `contextId`）；
- 枚举用**枚举名字符串**（`"TASK_STATE_COMPLETED"`、`"ROLE_USER"`）；
- 时间戳用 **ISO 8601 UTC** 字符串，建议毫秒精度，如 `"2026-12-07T08:30:00.000Z"`，只能用 `Z`，不能带其他时区偏移；
- `bytes` 类型（如 Part 的 `raw`）用 base64；
- 不认识的字段**应该忽略**，保证向前兼容。

规范还注册了一个专门的媒体类型 `application/a2a+json`，也可以用普通的 `application/json`。

## 服务参数与版本协商

除了请求体，A2A 还有一类"横切"的参数，叫**服务参数（Service Parameters）**。HTTP 系绑定里用 HTTP 头传，gRPC 里用 metadata 传。目前规范定义了两个：

| 名称 | 说明 |
| --- | --- |
| `A2A-Version` | 客户端使用的协议版本，如 `1.0` |
| `A2A-Extensions` | 客户端想启用的扩展 URI 列表，逗号分隔 |

### 版本规则

- 协议版本只看 `主版本.次版本`（如 `1.0`），补丁号不影响兼容性，**不应该**出现在请求、响应和 Agent Card 里。
- 客户端**必须**在每个请求里带 `A2A-Version` 头（也可以用同名查询参数）。
- 服务端**必须**按请求的版本语义处理；不支持就返回 `VersionNotSupportedError`。
- **没带版本头的请求按 `0.3` 处理。** 这是为了兼容 v1.0 之前的老客户端，所以新客户端一定要记得带头，否则可能被服务端按老语义处理。
- 一个 Agent 可以用相同或不同的 URL 暴露多个版本的接口。
- SDK 应该帮客户端做版本和传输的协商；需要新特性的客户端应该锁定版本，**不要自动回退**到旧版本，以免功能悄悄丢失。

{{< mermaid >}}
sequenceDiagram
    participant C as Client（支持 1.0 和 0.3）
    participant S as Agent
    C->>S: GET /.well-known/agent-card.json
    S-->>C: supportedInterfaces: [JSONRPC 1.0 @ /a2a/v1, JSONRPC 0.3 @ /a2a/legacy]
    Note over C: 选第一个自己支持的：JSONRPC 1.0
    C->>S: POST /a2a/v1（A2A-Version: 1.0）
    S-->>C: 按 1.0 语义处理并响应
{{< /mermaid >}}

## 错误模型

### 抽象的错误

规范先在抽象层定义了错误必须包含的信息：错误码（机器可读）、错误消息（人可读）、可选的错误详情。然后定义了一组 A2A 专属错误：

| 错误 | 含义 |
| --- | --- |
| `TaskNotFoundError` | 任务不存在或无权访问 |
| `TaskNotCancelableError` | 任务已处于终态，不能取消 |
| `PushNotificationNotSupportedError` | Agent 不支持 Push 通知 |
| `UnsupportedOperationError` | 不支持的操作，比如没声明流式却调用流式、给终态任务发消息 |
| `ContentTypeNotSupportedError` | 不支持请求里的媒体类型 |
| `InvalidAgentResponseError` | Agent 返回了不符合规范的响应 |
| `ExtendedAgentCardNotConfiguredError` | 声明了扩展名片但没配置 |
| `ExtensionSupportRequiredError` | 有必需的扩展，客户端没声明支持 |
| `VersionNotSupportedError` | 不支持请求的协议版本 |

### 各绑定的映射

| A2A 错误 | JSON-RPC | gRPC | HTTP |
| --- | --- | --- | --- |
| `TaskNotFoundError` | `-32001` | `NOT_FOUND` | 404 |
| `TaskNotCancelableError` | `-32002` | `FAILED_PRECONDITION` | 409 |
| `PushNotificationNotSupportedError` | `-32003` | `UNIMPLEMENTED` | 400 |
| `UnsupportedOperationError` | `-32004` | `UNIMPLEMENTED` | 400 |
| `ContentTypeNotSupportedError` | `-32005` | `INVALID_ARGUMENT` | 415 |
| `InvalidAgentResponseError` | `-32006` | `INTERNAL` | 502 |
| `ExtendedAgentCardNotConfiguredError` | `-32007` | `FAILED_PRECONDITION` | 400 |
| `ExtensionSupportRequiredError` | `-32008` | `FAILED_PRECONDITION` | 400 |
| `VersionNotSupportedError` | `-32009` | `UNIMPLEMENTED` | 400 |

JSON-RPC 的标准错误码（`-32700` 解析错误、`-32600` 无效请求、`-32601` 方法不存在、`-32602` 参数无效、`-32603` 内部错误）照常使用，A2A 专属错误占用 `-32001` 到 `-32099` 区间。

### 错误长什么样

v1.0 统一采用 Google 的 `google.rpc.ErrorInfo` 来携带结构化错误详情：`reason` 是去掉 `Error` 后缀的大写下划线形式（如 `TASK_NOT_FOUND`），`domain` 固定为 `a2a-protocol.org`。

JSON-RPC：

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "error": {
    "code": -32001,
    "message": "Task not found",
    "data": [
      {
        "@type": "type.googleapis.com/google.rpc.ErrorInfo",
        "reason": "TASK_NOT_FOUND",
        "domain": "a2a-protocol.org",
        "metadata": {"taskId": "nonexistent-task-id"}
      }
    ]
  }
}
```

REST（遵循 AIP-193 的错误格式）：

```http
HTTP/1.1 404 Not Found
Content-Type: application/json

{
  "error": {
    "code": 404,
    "status": "NOT_FOUND",
    "message": "The specified task ID does not exist or is not accessible",
    "details": [
      {
        "@type": "type.googleapis.com/google.rpc.ErrorInfo",
        "reason": "TASK_NOT_FOUND",
        "domain": "a2a-protocol.org",
        "metadata": {"taskId": "task-123"}
      }
    ]
  }
}
```

gRPC 则用标准的 `google.rpc.Status`，`ErrorInfo` 放在 `details` 里。

一个安全相关的细节：对于"不存在"和"无权访问"，服务端**不应该**区分，统一返回 not found，避免泄露别人的任务是否存在。

## Extensions：扩展机制

核心协议刻意保持精简，但实际业务总有特殊需求：地理位置、引用来源、链路追踪、支付……A2A 提供了标准的扩展机制，让这些能力可以"按需开启"而不破坏兼容性。

### 扩展的身份：URI

每个扩展用一个 **URI** 标识，例如 `https://standards.org/extensions/citations/v1`。规范建议 URI 里带上版本号，**破坏性变更必须换一个新 URI**。

### 声明、激活、使用

{{< mermaid >}}
sequenceDiagram
    participant C as Client
    participant A as Agent
    C->>A: GET agent-card.json
    A-->>C: capabilities.extensions: [{uri: .../geolocation/v1, required: false}]
    C->>A: SendMessage<br/>A2A-Extensions: .../geolocation/v1<br/>message.metadata[".../geolocation/v1"] = {lat, lng}
    A-->>C: 响应<br/>A2A-Extensions: .../geolocation/v1（回显已激活的扩展）
{{< /mermaid >}}

1. **声明**：Agent 在 Agent Card 的 `capabilities.extensions` 里列出支持的扩展，每项有 `uri`、`description`、`required`、`params`（扩展自己的配置）。
2. **激活**：客户端在请求头 `A2A-Extensions` 里列出想启用的扩展。扩展**默认不激活**，不认识扩展的客户端得到的就是基础体验。Agent 不支持的扩展直接忽略。
3. **回显**：Agent **应该**在响应头里用 `A2A-Extensions` 回显实际激活了哪些扩展。
4. **携带数据**：扩展的数据放在 `metadata` 里，**以扩展 URI 作为键**；同时在 Message 或 Artifact 的 `extensions` 字段里列出用到的扩展。

```http
POST /message:send HTTP/1.1
A2A-Extensions: https://example.com/extensions/geolocation/v1

{
  "message": {
    "messageId": "m-1",
    "role": "ROLE_USER",
    "parts": [{"text": "找一下附近的餐厅"}],
    "extensions": ["https://example.com/extensions/geolocation/v1"],
    "metadata": {
      "https://example.com/extensions/geolocation/v1": {
        "latitude": 37.7749,
        "longitude": -122.4194
      }
    }
  }
}
```

### 必需扩展

如果 Agent 把某个扩展标为 `required: true`，意思是"不按这个扩展来的请求我处理不了"。客户端没有激活它，Agent 必须返回 `ExtensionSupportRequiredError`。官方建议：只影响 Agent Card 展示信息的"纯数据扩展"不要标为必需。

客户端请求了 Agent 不支持的扩展版本时，Agent 应该忽略它继续处理（除非是必需扩展），并且**不能**自动回退到旧版本的扩展。

### 扩展能做什么、不能做什么

官方文档列举的几类用途：

- **纯数据扩展**：在 Agent Card 里提供额外的结构化信息，比如 GDPR 合规说明，不影响请求流程。
- **Profile 扩展**：在核心协议上加约束，比如要求所有消息都用符合某个 schema 的 `data` Part；也可以用 metadata 给状态加"子状态"，比如在 `WORKING` 时用 `metadata["generating-image"]` 表示正在生成图片。
- **方法扩展**：增加全新的 RPC 方法，比如一个历史搜索扩展加一个任务搜索方法。

不能做的事：

- **不能修改核心数据结构**：不能给核心对象加字段或删必填字段，自定义属性一律放 `metadata`；
- **不能给枚举加新值**：比如不能发明一个新的 TaskState，要用已有状态加 metadata 表达。

这样设计保证了不认识扩展的客户端和 Agent 依然能正常解析所有消息。

## 自定义绑定

除了三种官方绑定，规范也允许自定义（比如基于 WebSocket 或消息队列）。自定义绑定需要说明：数据类型怎么映射、服务参数怎么传、错误怎么映射、流式怎么支持、认证怎么集成，并且在 Agent Card 的 `supportedInterfaces` 里用一个清晰的名字声明它，比如 `"protocolBinding": "WEBSOCKET"`，同时提供完整绑定说明的文档链接。大多数情况下用三种官方绑定就够了。

## 小结

- 三种官方绑定：JSON-RPC（单端点 + SSE）、gRPC（proto + HTTP/2 流）、HTTP+JSON（资源化 URL + SSE），功能必须等价。
- v1.0 方法名统一为 PascalCase，JSON 统一用 camelCase 字段名、枚举名字符串、ISO 8601 UTC 时间戳。
- 每个请求都要带 `A2A-Version`，不带会被当作 `0.3`。
- A2A 专属错误有统一的码表，详情用 `google.rpc.ErrorInfo` 携带。
- 扩展用 URI 标识，在 Agent Card 中声明，通过 `A2A-Extensions` 头激活，数据放在以 URI 为键的 `metadata` 里；扩展不能改核心结构或加枚举值。

下一篇专门讲安全：[A2A 协议（六）：认证、授权与安全实践]({{< ref "a2a-06-security.md" >}})。

## 参考资料

- [A2A Specification §5 Protocol Binding Requirements、§9 JSON-RPC、§10 gRPC、§11 HTTP+JSON/REST、§4.6 Extensions](https://a2a-protocol.org/latest/specification/)
- [Extensions in A2A](https://a2a-protocol.org/latest/topics/extensions/)
- [JSON-RPC 2.0 Specification](https://www.jsonrpc.org/specification)
- [AIP-193: Errors](https://google.aip.dev/193)
- [ProtoJSON Format](https://protobuf.dev/programming-guides/json/)
