---
weight: 3
title: "A2A 协议（三）：Task、Message、Part 与 Artifact"
date: 2026-12-07T07:10:00+08:00
lastmod: 2026-12-07T07:10:00+08:00
draft: false
author: "种树者"
description: "A2A 协议系列第三篇：核心数据模型、任务状态机、Message 与 Task 的选择、contextId 与多轮对话"
images: []

tags: ["A2A", "AI Agent"]
categories: ["AI"]

lightgallery: true
---

本文是 A2A 协议系列的第三篇。[上一篇]({{< ref "a2a-02-agent-card.md" >}})讲了客户端怎么找到 Agent，这一篇讲找到之后双方交换的到底是什么：**Message、Part、Task、Artifact** 四个核心对象，以及任务的状态机和多轮对话机制。这是整个协议最核心的一部分。

先给一张对象关系图：

{{< mermaid >}}
classDiagram
    class Task {
        id
        contextId
        status: TaskStatus
        artifacts: Artifact[]
        history: Message[]
        metadata
    }
    class TaskStatus {
        state: TaskState
        message: Message
        timestamp
    }
    class Message {
        messageId
        role: ROLE_USER / ROLE_AGENT
        parts: Part[]
        contextId
        taskId
        referenceTaskIds
        extensions
        metadata
    }
    class Artifact {
        artifactId
        name
        description
        parts: Part[]
        extensions
        metadata
    }
    class Part {
        content: text / raw / url / data
        mediaType
        filename
        metadata
    }
    Task --> TaskStatus
    Task --> "*" Artifact
    Task --> "*" Message : history
    TaskStatus --> Message
    Message --> "1..*" Part
    Artifact --> "1..*" Part
{{< /mermaid >}}

## Part：最小内容单元

不管是消息还是产出物，内容都由一个或多个 **Part** 组成。v1.0 的 Part 是一个"四选一"结构，靠**出现的是哪个字段**来区分类型：

| 内容字段 | 类型 | 用途 |
| --- | --- | --- |
| `text` | 字符串 | 文本 |
| `raw` | 字节（JSON 中为 base64 字符串） | 内联的文件内容 |
| `url` | 字符串 | 指向文件的链接 |
| `data` | 任意 JSON 值 | 结构化数据 |

另外每个 Part 都可以带这些公共字段：

| 字段 | 说明 |
| --- | --- |
| `mediaType` | 媒体类型，如 `text/markdown`、`image/png`、`application/json` |
| `filename` | 文件名（文件类内容时有用） |
| `metadata` | 任意附加信息 |

四种 Part 的例子：

```json
[
  {"text": "帮我分析这张图里有几个人"},
  {"raw": "iVBORw0KGgoAAAANSUhEUgAA...", "filename": "photo.png", "mediaType": "image/png"},
  {"url": "https://storage.example.com/report.pdf", "filename": "report.pdf", "mediaType": "application/pdf"},
  {"data": {"origin": "SFO", "destination": "JFK", "date": "2026-12-20"}, "mediaType": "application/json"}
]
```

几个实践上的考虑：

- **小文件用 `raw`，大文件用 `url`。** 内联 base64 会让请求体膨胀约三分之一，几 MB 以上的文件建议放对象存储，传带签名的临时链接。
- **结构化数据用 `data`，别塞进 `text`。** 比如表单、查询参数、机器可读的结果，用 `data` 对方可以直接解析，不用再从自然语言里抽取。
- 一条消息可以混合多种 Part，比如"一段文字说明 + 一张图片 + 一份结构化参数"。

{{< admonition note "旧版对照：kind 字段没了" >}}
这是 v1.0 最大的破坏性变更之一。v0.3 里每个 Part 都有 `kind` 字段区分类型，文件还要再包一层：

```json
{"kind": "text", "text": "Hello"}
{"kind": "file", "file": {"name": "a.png", "mimeType": "image/png", "bytes": "iVBOR..."}}
{"kind": "data", "data": {"k": "v"}}
```

v1.0 去掉了 `kind`，改为"字段名即类型"，文件也拍平了：`{"raw": "...", "filename": "a.png", "mediaType": "image/png"}`。这和 Protocol Buffers 的 `oneof` 语义一致，生成强类型代码更方便。如果你在看旧教程或旧 SDK 的代码，看到 `kind` 就知道是 v0.3 及以前。
{{< /admonition >}}

## Message：一轮通信

**Message** 是客户端和 Agent 之间的一轮通信。

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `messageId` | 是 | 消息唯一 ID，由发送方生成。Agent 可以用它做去重（幂等） |
| `role` | 是 | `ROLE_USER`（客户端发的）或 `ROLE_AGENT`（Agent 发的） |
| `parts` | 是 | 至少一个 Part |
| `contextId` | 否 | 所属会话 |
| `taskId` | 否 | 关联的任务 |
| `referenceTaskIds` | 否 | 引用的其他任务，用于"基于之前那个任务的结果再做点什么" |
| `extensions` | 否 | 这条消息用到的扩展 URI |
| `metadata` | 否 | 附加信息 |

注意 `role` 只有两种。哪怕客户端本身也是一个 Agent，它发出的消息角色仍然是 `ROLE_USER`，因为在这次交互里它扮演的是"委托方"。

### Message 的用途和"不该做的事"

规范对 Message 的定位说得很明确，它用于：

- **发起任务**：客户端发消息给 Agent；
- **澄清**：Agent 在创建任务前回一条消息询问细节；
- **状态说明**：Agent 在任务状态里附一条消息，说明进度或请求输入；
- **任务交互**：客户端给进行中的任务补充信息。

而**任务的产出物不应该用 Message 返回，应该用 Artifact**。消息是"沟通"，Artifact 是"交付物"，这个区分很重要：

- 消息不保证可靠送达。流式连接断开重连时，中间的状态消息可能丢失；也不保证所有消息都会进 `history`。
- Artifact 是挂在 Task 上的，任何时候 `GetTask` 都能拿到。

所以如果你写的 Agent 把最终报告放在一条 `ROLE_AGENT` 消息里返回，客户端掉线后可能就拿不到了，正确做法是放进 Artifact。

## Task：有状态的工作单元

**Task** 是 A2A 的核心抽象，代表一件需要被追踪的工作。

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `id` | 是 | 任务 ID，**由服务端生成** |
| `contextId` | 否 | 所属会话 |
| `status` | 是 | 当前状态（`TaskStatus`） |
| `artifacts` | 否 | 产出物列表 |
| `history` | 否 | 交互过的消息历史 |
| `metadata` | 否 | 附加信息 |

`TaskStatus` 包含三个字段：`state`（状态枚举）、`message`（可选，Agent 对当前状态的说明）、`timestamp`（状态时间，ISO 8601 UTC）。

### 任务状态机

`TaskState` 一共有 8 个有效值（外加一个占位用的 `TASK_STATE_UNSPECIFIED`），分成三类：

| 状态 | 类别 | 含义 |
| --- | --- | --- |
| `TASK_STATE_SUBMITTED` | 进行中 | 已提交，Agent 已确认收到 |
| `TASK_STATE_WORKING` | 进行中 | 正在处理 |
| `TASK_STATE_INPUT_REQUIRED` | **中断** | 需要客户端（用户）提供更多信息 |
| `TASK_STATE_AUTH_REQUIRED` | **中断** | 需要额外的授权才能继续 |
| `TASK_STATE_COMPLETED` | **终态** | 成功完成 |
| `TASK_STATE_FAILED` | **终态** | 出错失败 |
| `TASK_STATE_CANCELED` | **终态** | 被取消 |
| `TASK_STATE_REJECTED` | **终态** | Agent 拒绝执行（可能在创建时就拒绝，也可能执行中途判断做不了） |

用一张图看典型的流转（示意，规范只规定了状态的分类，具体路径由 Agent 决定）：

{{< mermaid >}}
stateDiagram-v2
    [*] --> SUBMITTED
    SUBMITTED --> WORKING
    SUBMITTED --> REJECTED
    WORKING --> INPUT_REQUIRED : 需要补充信息
    INPUT_REQUIRED --> WORKING : 客户端发来新消息
    WORKING --> AUTH_REQUIRED : 需要授权
    AUTH_REQUIRED --> WORKING : 拿到凭证
    WORKING --> COMPLETED
    WORKING --> FAILED
    WORKING --> REJECTED
    WORKING --> CANCELED : CancelTask
    INPUT_REQUIRED --> CANCELED : CancelTask
    COMPLETED --> [*]
    FAILED --> [*]
    CANCELED --> [*]
    REJECTED --> [*]
{{< /mermaid >}}

理解这张图要抓住两个概念：

**中断状态（interrupted）**：`INPUT_REQUIRED` 和 `AUTH_REQUIRED`。任务没结束，但卡住了，等外部动作。这时：

- 阻塞式的 `SendMessage` 会在进入中断状态时返回（不会一直挂着）；
- 客户端带上同一个 `taskId` 再发消息，任务就能继续。

**终态（terminal）**：`COMPLETED`、`FAILED`、`CANCELED`、`REJECTED`。一旦进入终态，**任务不可再重启**：

- 再往这个任务发消息，会得到 `UnsupportedOperationError`；
- 再取消它，会得到 `TaskNotCancelableError`；
- 流式连接会在任务进入终态时关闭。

{{< admonition question "终态任务想改一改结果怎么办？" >}}
在同一个 `contextId` 下**开一个新任务**，并用 `referenceTaskIds` 指向原任务。这就是规范里说的"任务不可变（Task Immutability）"原则。好处是：每个任务的输入和输出一一对应，便于追溯；每次改进都是独立的工作单元，便于统计和编排；实现者也不用纠结"该重启旧任务还是开新任务"。
{{< /admonition >}}

{{< admonition note "旧版对照" >}}
v0.3 里状态值是小写短横线形式，如 `"submitted"`、`"input-required"`；v1.0 按 ProtoJSON 规则序列化为枚举名，如 `"TASK_STATE_SUBMITTED"`、`"TASK_STATE_INPUT_REQUIRED"`。角色也从 `"user"` / `"agent"` 变成了 `"ROLE_USER"` / `"ROLE_AGENT"`。v0.3 里还有一个 `unknown` 状态，v1.0 中没有对应的有效状态了。
{{< /admonition >}}

## Artifact：任务的产出物

**Artifact** 是任务的交付物：一份文档、一张图、一段结构化数据……

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `artifactId` | 是 | 产出物 ID，在任务内唯一 |
| `name` | 否 | 名称 |
| `description` | 否 | 描述 |
| `parts` | 是 | 内容，至少一个 Part |
| `extensions` | 否 | 用到的扩展 |
| `metadata` | 否 | 附加信息 |

一个任务可以有多个 Artifact，比如"写一份报告并配三张图"可以产出一个 Markdown Artifact 和三个图片 Artifact。

在流式模式下，Artifact 还可以**分块**送达：`TaskArtifactUpdateEvent` 里的 `append: true` 表示内容追加到同一个 `artifactId` 的已有内容后面，`lastChunk: true` 表示这是最后一块。这样大模型边生成边输出的效果就能透传给客户端，[第四篇]({{< ref "a2a-04-update-delivery.md" >}})会细讲。

关于 Artifact 的版本管理，官方的建议是：**由客户端负责**。Agent 在改进一份产出物时，应该沿用一致的 `name`，客户端自己记录各个版本、决定哪个是"最新可接受的版本"，并在后续请求里明确引用。协议本身不追踪 Artifact 的修改历史。

## 回 Message 还是创建 Task？

`SendMessage` 的返回值是"二选一"：要么是一个 `Task`，要么是一条直接回复的 `Message`。Agent 可以自己决定。

```json
// 情况一：直接回复（无状态，适合简单问答）
{"message": {"messageId": "m-2", "role": "ROLE_AGENT", "parts": [{"text": "1 美元约等于 7.1 人民币"}]}}

// 情况二：创建任务（有状态，可追踪）
{"task": {"id": "task-1", "contextId": "ctx-1", "status": {"state": "TASK_STATE_WORKING"}}}
```

官方把 Agent 分成三种风格：

| 风格 | 做法 | 适合 |
| --- | --- | --- |
| **只回消息** | 永远返回 Message，用 `contextId` 串起对话 | 简单包装一个 LLM 或几个工具的 Agent |
| **只建任务** | 永远返回 Task，哪怕是简单回答也包装成一个已完成的任务 | 想要统一处理、方便追踪的场景，代价是简单交互也会产生任务对象 |
| **混合** | 先用消息和客户端协商需求、确认范围，确定要干活了再创建 Task | 复杂 Agent，最灵活 |

无论哪种，有一条规则：**一旦创建了 Task，后续针对这个任务的回复都应该是 Task，不再返回 Message。**

## contextId 与多轮对话

### 两个 ID 的分工

- **`taskId`** 标识一件具体的工作，**只能由服务端生成**。客户端不能自己指定一个新的 taskId 来创建任务，客户端带 `taskId` 时，必须是一个已存在的任务，否则返回 `TaskNotFoundError`。
- **`contextId`** 标识一个会话，把多个相关的 Task 和 Message 归在一起。Agent（特别是基于 LLM 的）通常用它来管理内部的对话历史或 LLM 上下文。

`contextId` 的规则稍微多一点：

- 客户端第一次发消息时可以不带 `contextId`，Agent 可以生成一个新的，并且**必须**在响应里返回；
- 客户端后续带上这个 `contextId`，表示"还是刚才那件事"；
- 只带 `taskId` 不带 `contextId` 时，Agent 必须从任务推断出 `contextId`；
- `taskId` 和 `contextId` 对不上时，Agent 必须拒绝；
- 客户端一般**不应该**自己编一个 `contextId` 传给服务端，除非知道服务端怎么处理；服务端生成的 `contextId` 对客户端来说是不透明的。

### 三种多轮模式

**模式一：补充信息（同一个任务）**

任务进入 `INPUT_REQUIRED` 后，客户端带同一个 `taskId` 回复：

{{< mermaid >}}
sequenceDiagram
    participant C as Client
    participant A as 机票 Agent
    C->>A: SendMessage("帮我订机票")
    A-->>C: Task(id=t1, ctx=c1, INPUT_REQUIRED, "从哪飞到哪？哪天？")
    C->>A: SendMessage(taskId=t1, "12月20日 上海飞纽约")
    A-->>C: Task(id=t1, ctx=c1, COMPLETED, artifacts=[订单])
{{< /mermaid >}}

**模式二：追问 / 改进（同一个会话，新任务）**

任务完成后想调整，在同一个 `contextId` 下发新消息，并引用原任务：

```json
{
  "message": {
    "messageId": "m-5",
    "contextId": "c1",
    "referenceTaskIds": ["t1"],
    "role": "ROLE_USER",
    "parts": [{"text": "改成 12 月 21 日"}]
  }
}
```

Agent 会创建一个新任务 `t2`。如果 Agent 搞不清客户端指的是哪个产出物，应该进入 `INPUT_REQUIRED` 问清楚，而不是瞎猜。

**模式三：并行任务（同一个会话，多个任务）**

同一个 `contextId` 下可以同时跑多个任务，而且后面的任务可以依赖前面任务的结果。官方的例子：

- 任务 1：订去赫尔辛基的机票
- 任务 2：基于任务 1，订酒店
- 任务 3：基于任务 1，订雪地摩托活动
- 任务 4：基于任务 2，给酒店加一个 SPA 预约

客户端可以分别追踪每个任务，一个前置任务完成就立刻发起依赖它的任务。

## 一个完整的 Task 示例

把上面的东西放在一起，一个跑完的任务长这样：

```json
{
  "id": "t1",
  "contextId": "c1",
  "status": {
    "state": "TASK_STATE_COMPLETED",
    "timestamp": "2026-12-07T08:30:00.000Z"
  },
  "history": [
    {"messageId": "m-1", "role": "ROLE_USER",  "parts": [{"text": "帮我订机票"}]},
    {"messageId": "m-2", "role": "ROLE_AGENT", "parts": [{"text": "从哪飞到哪？哪天？"}]},
    {"messageId": "m-3", "role": "ROLE_USER",  "parts": [{"text": "12月20日 上海飞纽约"}]}
  ],
  "artifacts": [
    {
      "artifactId": "a-1",
      "name": "机票订单",
      "parts": [
        {"data": {"pnr": "ABC123", "flight": "MU587", "date": "2026-12-20"}, "mediaType": "application/json"},
        {"text": "已为您预订 12 月 20 日 MU587 上海浦东—纽约肯尼迪。"}
      ]
    }
  ]
}
```

查询时可以用 `historyLength` 控制返回多少历史：不传表示由服务端决定（可能全部返回），`0` 表示不要历史，正数表示最多返回最近 N 条。

## 小结

- **Part** 是内容的最小单元，四选一：`text`、`raw`、`url`、`data`。v1.0 去掉了 `kind`，用字段名区分类型。
- **Message** 用于沟通，**Artifact** 用于交付。产出物不要放在消息里。
- **Task** 有 8 个有效状态，分为进行中、中断（`INPUT_REQUIRED`、`AUTH_REQUIRED`）、终态（`COMPLETED`、`FAILED`、`CANCELED`、`REJECTED`）。终态任务不可重启，要改进就在同一会话里开新任务。
- `taskId` 由服务端生成；`contextId` 把多个任务串成一个会话，支持补充信息、追问改进、并行任务三种多轮模式。

下一篇讲任务跑起来以后，客户端怎么拿到进度和结果：[A2A 协议（四）：轮询、流式与 Push 通知]({{< ref "a2a-04-update-delivery.md" >}})。

## 参考资料

- [A2A Specification §3.4 Multi-Turn Interactions、§3.7 Messages and Artifacts、§4.1 Core Objects](https://a2a-protocol.org/latest/specification/)
- [Life of a Task](https://a2a-protocol.org/latest/topics/life-of-a-task/)
- [a2a.proto](https://github.com/a2aproject/A2A/blob/main/specification/a2a.proto)
