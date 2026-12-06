---
weight: 4
title: "A2A 协议（四）：轮询、流式与 Push 通知"
date: 2026-12-07T07:15:00+08:00
lastmod: 2026-12-07T07:15:00+08:00
draft: false
author: "种树者"
description: "A2A 协议系列第四篇：阻塞与非阻塞调用、SSE 流式与订阅、Push 通知 Webhook，以及三种方式怎么选"
images: []

tags: ["A2A", "AI Agent"]
categories: ["AI"]

lightgallery: true
---

本文是 A2A 协议系列的第四篇。[上一篇]({{< ref "a2a-03-task-model.md" >}})讲了 Task 的状态机，这一篇讲客户端怎么**及时知道**任务的状态变化和产出。

A2A 是"异步优先"的协议：任务可能几秒钟完成，也可能跑几个小时，中途还可能停下来等人。针对不同场景，协议提供了三种获取更新的方式：

| 方式 | 机制 | 延迟 | 客户端要求 | 典型场景 |
| --- | --- | --- | --- | --- |
| **轮询** | 反复调用 `GetTask` | 高 | 无 | 简单集成、更新不频繁、客户端在严格防火墙后面 |
| **流式** | SSE / gRPC 流，`SendStreamingMessage`、`SubscribeToTask` | 低 | 能保持长连接 | 交互式应用、实时展示进度、LLM 逐字输出 |
| **Push 通知** | Agent 回调客户端的 Webhook | 中 | 客户端有可被访问的 HTTP 地址 | 服务器之间集成、超长任务、事件驱动架构 |

在讲这三种方式之前，先看最基础的 `SendMessage` 本身的两种调用模式。

## SendMessage：阻塞还是立即返回

`SendMessage` 的请求体是 `SendMessageRequest`，其中 `configuration` 字段控制行为：

```json
{
  "message": { "messageId": "m-1", "role": "ROLE_USER", "parts": [{"text": "生成 Q1 销售报告"}] },
  "configuration": {
    "acceptedOutputModes": ["text/markdown", "application/pdf"],
    "historyLength": 0,
    "returnImmediately": true,
    "taskPushNotificationConfig": { "url": "https://client.example.com/webhook" }
  }
}
```

| 字段 | 说明 |
| --- | --- |
| `acceptedOutputModes` | 客户端能接受的输出媒体类型 |
| `historyLength` | 响应里返回多少条历史消息 |
| `returnImmediately` | 是否立即返回，默认 `false` |
| `taskPushNotificationConfig` | 顺带注册一个 Push 通知配置 |

**默认是阻塞的（`returnImmediately: false`）**：服务端要等到任务进入**终态**（完成、失败、取消、拒绝）**或中断状态**（`INPUT_REQUIRED`、`AUTH_REQUIRED`）才返回，返回时带上最新的状态和所有产出。

**`returnImmediately: true` 时非阻塞**：服务端创建任务后立刻返回，此时任务通常还在 `SUBMITTED` 或 `WORKING`。之后客户端要自己通过轮询、订阅或 Push 来跟进。

`returnImmediately` 在这些情况下不起作用：Agent 直接回了一条 Message（没有任务）；用的是流式接口（本来就实时）；对 Push 通知也没有影响，Push 独立工作。

{{< admonition note "旧版对照" >}}
v0.3 里这个开关叫 `blocking`（设为 `true` 才等待结果）。v1.0 改名为 `returnImmediately`，并明确规定默认就是阻塞的。
{{< /admonition >}}

阻塞调用最简单，但有明显的局限：HTTP 连接要一直挂着，跑十分钟的任务可能被中间的网关或负载均衡超时断掉。所以短任务用阻塞，长任务就要用下面三种方式之一。

## 方式一：轮询

最朴素的方法：非阻塞地发起任务，然后定期 `GetTask`。

```http
GET /tasks/task-42?historyLength=0 HTTP/1.1
Host: agent.example.com
A2A-Version: 1.0
Authorization: Bearer ...
```

返回当前的 Task 对象。客户端看到终态就停止，看到 `INPUT_REQUIRED` 就去找用户要信息。

如果要同时跟踪很多任务，可以用 `ListTasks` 按条件批量查：

```http
GET /tasks?contextId=ctx-7&status=TASK_STATE_WORKING&pageSize=50 HTTP/1.1
```

`ListTasks` 的几个规则值得了解：

- 结果按**状态更新时间倒序**排列；
- 使用**游标分页**（`pageToken` / `nextPageToken`），最后一页时 `nextPageToken` 是空字符串；
- 可以按 `contextId`、`status`、`statusTimestampAfter`（某个时间之后有更新的）过滤，后者很适合做增量轮询；
- 默认不返回 artifacts，需要时传 `includeArtifacts=true`；
- 只返回调用者**有权看到**的任务。

轮询的优点是实现简单、对网络环境没要求；缺点是延迟高、浪费请求。

## 方式二：流式

Agent Card 里声明了 `capabilities.streaming: true` 的 Agent 支持流式。在 JSON-RPC 和 REST 绑定下，流式用的是 **SSE（Server-Sent Events）**；gRPC 绑定下用的是 gRPC 的服务端流。

### SendStreamingMessage

REST 绑定下请求 `POST /message:stream`，请求体和 `SendMessage` 一样，响应是一个 `text/event-stream`：

```http
HTTP/1.1 200 OK
Content-Type: text/event-stream

data: {"task": {"id": "t1", "contextId": "c1", "status": {"state": "TASK_STATE_SUBMITTED"}}}

data: {"statusUpdate": {"taskId": "t1", "contextId": "c1", "status": {"state": "TASK_STATE_WORKING", "message": {"messageId": "s1", "role": "ROLE_AGENT", "parts": [{"text": "正在检索资料..."}]}}}}

data: {"artifactUpdate": {"taskId": "t1", "contextId": "c1", "artifact": {"artifactId": "a1", "name": "report.md", "parts": [{"text": "# 气候变化报告\n\n"}]}}}

data: {"artifactUpdate": {"taskId": "t1", "contextId": "c1", "append": true, "artifact": {"artifactId": "a1", "parts": [{"text": "## 一、背景\n..."}]}}}

data: {"artifactUpdate": {"taskId": "t1", "contextId": "c1", "append": true, "lastChunk": true, "artifact": {"artifactId": "a1", "parts": [{"text": "## 结论\n..."}]}}}

data: {"statusUpdate": {"taskId": "t1", "contextId": "c1", "status": {"state": "TASK_STATE_COMPLETED"}}}

```

每个 `data:` 行是一个 `StreamResponse` 对象，它是一个四选一的包装：

| 字段 | 内容 |
| --- | --- |
| `task` | 完整的 Task 快照 |
| `message` | 一条 Message |
| `statusUpdate` | `TaskStatusUpdateEvent`：`taskId`、`contextId`、`status`、`metadata` |
| `artifactUpdate` | `TaskArtifactUpdateEvent`：`taskId`、`contextId`、`artifact`、`append`、`lastChunk`、`metadata` |

JSON-RPC 绑定下格式相同，只是每条数据外面再包一层 JSON-RPC 响应：

```text
data: {"jsonrpc": "2.0", "id": 1, "result": {"statusUpdate": {...}}}
```

### 流的结构规则

规范对流的形状有明确约束，只有两种合法形式：

1. **只有一条消息的流**：Agent 选择直接回复 Message 时，流里**恰好一个** `message`，然后立即关闭。
2. **任务生命周期流**：第一个事件**必须**是 `task`，后面跟零个或多个 `statusUpdate` / `artifactUpdate`，任务进入终态时关闭。

{{< mermaid >}}
sequenceDiagram
    participant C as Client
    participant A as Agent
    C->>A: POST /message:stream
    A-->>C: data: {task: SUBMITTED}
    A-->>C: data: {statusUpdate: WORKING}
    A-->>C: data: {artifactUpdate: chunk 1}
    A-->>C: data: {artifactUpdate: chunk 2, append}
    A-->>C: data: {artifactUpdate: chunk 3, append, lastChunk}
    A-->>C: data: {statusUpdate: COMPLETED}
    Note over C,A: 进入终态，流关闭
{{< /mermaid >}}

其他要点：

- **事件必须按产生顺序送达**，不允许乱序。
- **Artifact 可以分块**：`append: true` 表示追加到同一 `artifactId` 已收到的内容后面，`lastChunk: true` 表示这个 Artifact 发完了。LLM 逐 token 生成的文字就可以这样透传。
- REST 绑定一节还说明，流会在任务进入终态**或中断状态**时关闭，关闭前 Agent 也可以再发一个完整的 `task` 快照。所以客户端实现时，遇到 `INPUT_REQUIRED` 后连接被关掉是正常的，补充信息后重新发流式请求即可。

{{< admonition note "旧版对照" >}}
v0.3 的流式事件用 `"kind": "status-update"` / `"kind": "artifact-update"` 区分类型，`TaskStatusUpdateEvent` 还有一个 `final` 字段标记最后一个事件。v1.0 改为外层用 `statusUpdate` / `artifactUpdate` 字段名区分，`final` 字段去掉了，以流关闭作为结束信号。
{{< /admonition >}}

### SubscribeToTask：重新订阅

流式连接断了怎么办？或者任务是用非阻塞方式创建的，现在想看实时进度？用 `SubscribeToTask`（REST：`POST /tasks/{id}:subscribe`）。

- 第一个事件**必须**是当前的 Task 快照。这样可以避免"先 GetTask 再订阅"之间的空档期丢事件。
- 之后的事件和 `SendStreamingMessage` 一样。
- 对已经处于终态的任务订阅，会返回 `UnsupportedOperationError`。

另外，一个任务可以**同时有多个流**：多个客户端（或同一客户端的多个连接）都可以订阅同一个任务。规范要求每个流收到相同的事件、相同的顺序，关闭一个流不影响别的流，任务本身的生命周期也和任何一个流无关。典型用途是多人同时盯一个长任务，或者断线重连。

{{< admonition warning "流式不保证不丢消息" >}}
规范明确说了：客户端断线重连期间，可能会错过一些状态更新消息。**关键信息不要只放在状态消息里**，产出要放进 Artifact，重连后通过 Task 快照总能拿到。
{{< /admonition >}}

## 方式三：Push 通知

对于跑几个小时的任务，让客户端一直保持连接不现实，客户端甚至可能是一个按需启动的 Serverless 函数。这时用 **Push 通知**：客户端提供一个 Webhook 地址，任务有变化时 Agent 主动 POST 过去。

前提是 Agent Card 里声明了 `capabilities.pushNotifications: true`，否则相关接口会返回 `PushNotificationNotSupportedError`。

### 注册方式

有两种：

**1. 发消息时顺带注册**，放在 `configuration.taskPushNotificationConfig`：

```json
{
  "message": {
    "messageId": "m-1",
    "role": "ROLE_USER",
    "parts": [{"text": "生成 Q1 销售报告，好了通知我"}]
  },
  "configuration": {
    "returnImmediately": true,
    "taskPushNotificationConfig": {
      "url": "https://client.example.com/webhook/a2a",
      "token": "client-token-for-this-task",
      "authentication": {"scheme": "Bearer", "credentials": "secret-for-webhook"}
    }
  }
}
```

**2. 对已有任务单独管理**，有四个操作：

| 操作 | REST |
| --- | --- |
| `CreateTaskPushNotificationConfig` | `POST /tasks/{id}/pushNotificationConfigs` |
| `GetTaskPushNotificationConfig` | `GET /tasks/{id}/pushNotificationConfigs/{configId}` |
| `ListTaskPushNotificationConfigs` | `GET /tasks/{id}/pushNotificationConfigs` |
| `DeleteTaskPushNotificationConfig` | `DELETE /tasks/{id}/pushNotificationConfigs/{configId}` |

一个任务可以有多个 Push 配置（比如同时通知两个系统）。删除操作是幂等的。

`TaskPushNotificationConfig` 的字段：

| 字段 | 说明 |
| --- | --- |
| `id` | 配置 ID，服务端分配 |
| `taskId` | 所属任务 |
| `url` | Webhook 地址（必填） |
| `token` | 客户端给的、针对这个任务或会话的唯一 token，客户端收到通知时可以用来校验 |
| `authentication` | Agent 调用 Webhook 时要用的认证信息：`scheme`（如 `Bearer`、`Basic`）和 `credentials` |

### 通知内容

通知的请求体和流式事件**完全一样**，就是一个 `StreamResponse`：

```http
POST /webhook/a2a HTTP/1.1
Host: client.example.com
Authorization: Bearer secret-for-webhook
Content-Type: application/a2a+json

{
  "statusUpdate": {
    "taskId": "t1",
    "contextId": "c1",
    "status": {"state": "TASK_STATE_COMPLETED", "timestamp": "2026-12-07T10:30:00.000Z"}
  }
}
```

无论 Agent 用的是哪种协议绑定（哪怕是 gRPC），Webhook 都是普通的 HTTP POST + JSON，格式按 HTTP+JSON 绑定。

客户端收到"任务完成"的通知后，通常再调一次 `GetTask` 拿完整结果。

{{< mermaid >}}
sequenceDiagram
    participant C as Client
    participant W as Client Webhook
    participant A as Agent
    C->>A: SendMessage(returnImmediately, pushConfig)
    A-->>C: Task(SUBMITTED)
    Note over C: 客户端可以下线
    A->>W: POST statusUpdate(WORKING)
    W-->>A: 200
    A->>W: POST statusUpdate(COMPLETED)
    W-->>A: 200
    W->>C: 触发后续处理
    C->>A: GetTask(t1)
    A-->>C: Task(COMPLETED, artifacts)
{{< /mermaid >}}

### 双方的责任

**Agent（调用 Webhook 的一方）：**

- 每个配置**至少投递一次**；
- 可以做指数退避重试，连续失败若干次后可以放弃；
- 请求要设超时（建议 10 到 30 秒）；
- 必须按配置带上认证信息。

**客户端（Webhook 接收方）：**

- 必须返回 2xx 表示收到；
- **要做幂等处理**，因为"至少一次"意味着可能重复；
- 要校验通知的真实性（认证信息、token），并确认 `taskId` 是自己创建的任务。

Webhook 还涉及 SSRF 等安全问题，放到[第六篇·安全]({{< ref "a2a-06-security.md" >}})讲。

## 怎么选

一个简单的决策思路：

{{< mermaid >}}
graph TD
    A[任务预计多久?] -->|几秒内| B[阻塞式 SendMessage]
    A -->|几十秒到几分钟| C{需要实时展示进度<br/>或逐字输出?}
    C -->|是| D[SendStreamingMessage<br/>断线用 SubscribeToTask 重连]
    C -->|否| E[非阻塞 + 轮询 GetTask]
    A -->|很久 / 不确定 / 要等人| F{客户端有可访问的<br/>HTTP 地址?}
    F -->|是| G[Push 通知 + 收到后 GetTask]
    F -->|否| E
{{< /mermaid >}}

实际系统里经常组合使用。比如前端聊天界面用流式实时展示，后端同时注册 Push 通知兜底，用户关掉页面后任务完成了也能收到提醒。

## 小结

- `SendMessage` 默认阻塞，直到任务进入终态或中断状态；`returnImmediately: true` 则立即返回。
- **轮询**：`GetTask` / `ListTasks`，简单但延迟高。
- **流式**：SSE 或 gRPC 流，第一个事件是 Task 快照，后续是 `statusUpdate` / `artifactUpdate`，Artifact 可以分块追加；断线用 `SubscribeToTask` 重连；同一任务可以有多个流。
- **Push 通知**：Webhook 回调，载荷与流式事件同格式，至少投递一次，接收方要幂等。
- 流式不保证不丢状态消息，关键结果一定放 Artifact。

下一篇看这些操作在线上到底长什么样：[A2A 协议（五）：协议绑定、版本与扩展]({{< ref "a2a-05-bindings.md" >}})。

## 参考资料

- [A2A Specification §3.1 Core Operations、§3.2.2 SendMessageConfiguration、§3.5 Task Update Delivery Mechanisms、§4.3 Push Notification Objects](https://a2a-protocol.org/latest/specification/)
- [Streaming & Asynchronous Operations](https://a2a-protocol.org/latest/topics/streaming-and-async/)
- [Server-Sent Events（WHATWG HTML 标准）](https://html.spec.whatwg.org/multipage/server-sent-events.html)
