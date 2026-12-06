---
weight: 1
title: "A2A 协议（一）：总览——让 Agent 和 Agent 说上话"
date: 2026-12-07T07:00:00+08:00
lastmod: 2026-12-07T07:00:00+08:00
draft: false
author: "种树者"
description: "A2A（Agent2Agent）协议系列第一篇：它要解决什么问题、核心概念全景、一次完整交互的流程，以及它和 MCP 的关系"
images: []

tags: ["A2A", "AI Agent", "MCP"]
categories: ["AI"]

lightgallery: true
---

这是 A2A 协议系列的第一篇，也是总括篇。读完这一篇，你应该能回答三个问题：A2A 解决什么问题，它由哪几块组成，它和 MCP 是什么关系。后面每一篇会把其中一块拆开细讲。

{{< admonition info "关于版本" >}}
本系列以 **A2A v1.0.0** 规范为准（2026 年初发布的第一个稳定版）。网上不少教程还停留在 v0.2/v0.3，字段写法和方法名都有差别，比如旧版的 `message/send`、`"kind": "text"`、`"state": "completed"`，在 v1.0 中分别变成了 `SendMessage`、没有 `kind`、`"TASK_STATE_COMPLETED"`。遇到不一致时以[官方规范](https://a2a-protocol.org/latest/specification/)为准。
{{< /admonition >}}

## 系列导读

| 篇目 | 主题 | 你会学到 |
| --- | --- | --- |
| （一）总览 | 本文 | 问题背景、概念全景、和 MCP 的关系 |
| [（二）Agent Card]({{< ref "a2a-02-agent-card.md" >}}) | 发现 | Agent 怎么"自我介绍"，客户端怎么找到它 |
| [（三）Task 与消息模型]({{< ref "a2a-03-task-model.md" >}}) | 数据模型 | Task / Message / Part / Artifact，任务状态机，多轮对话 |
| [（四）获取结果的三种方式]({{< ref "a2a-04-update-delivery.md" >}}) | 交互模式 | 轮询、SSE 流式、Push 通知 |
| [（五）协议绑定、版本与扩展]({{< ref "a2a-05-bindings.md" >}}) | 线上格式 | JSON-RPC / gRPC / REST，版本协商，错误码，Extensions |
| [（六）安全]({{< ref "a2a-06-security.md" >}}) | 安全 | 认证、授权、任务中授权、Webhook 安全 |
| [（七）动手实践]({{< ref "a2a-07-hands-on.md" >}}) | 实战 | 用 Python 手写 A2A Server/Client，并在 Agent 内部接入 MCP |

## A2A 要解决什么问题

先看一个场景。你在公司里用一个"差旅助手" Agent 订出差行程。它需要：

- 让"机票 Agent"查航班并下单（这个 Agent 是航空公司做的，用 LangGraph 写的）
- 让"酒店 Agent"订酒店（另一家供应商做的，用 Google ADK 写的）
- 让公司内部的"报销 Agent"预先审批预算（公司 IT 部门自己写的）

这几个 Agent 由不同团队、不同框架、不同语言实现，部署在不同的地方。它们之间怎么通信？

在没有标准的情况下，每对 Agent 之间都要约定一套私有接口：请求长什么样、结果怎么返回、长任务怎么查进度、中途要用户补充信息怎么办、怎么鉴权……N 个 Agent 两两对接就是 N² 的集成成本。

**A2A（Agent2Agent）协议就是为这件事定的一套通用语言。** 它由 Google 在 2025 年 4 月发起，同年 6 月捐给 Linux Foundation 托管，2026 年 8 月又转入 Linux Foundation 旗下专门的 Agentic AI Foundation（AAIF），和 MCP 成了同一个基金会里的项目，由社区共同维护。规范给自己定的目标是：

- **互操作**：不同框架、不同厂商的 Agent 能互相调用
- **协作**：Agent 能把任务委托给另一个 Agent，交换上下文和结果
- **发现**：Agent 能动态地找到别的 Agent 并了解它会什么
- **灵活**：支持同步请求、实时流式、异步推送三种交互方式
- **安全**：复用企业里成熟的 Web 安全实践（OAuth2、OIDC、mTLS 等）
- **异步优先**：天然支持跑很久的任务和需要人参与的流程

其中有一条设计原则特别值得记住：**不透明执行（Opaque Execution）**。A2A 里的 Agent 彼此是"黑盒"，协作时只交换声明好的能力和输入输出，不需要也不应该共享各自的内部思考、计划、记忆或工具。这跟人类同事之间的协作很像：你把一件事交给同事，你关心的是他能不能做、做到哪了、结果是什么，而不是他脑子里怎么想的、用了哪些软件。

## 核心概念全景

A2A 里的角色和对象并不多，先用一张图把它们串起来：

{{< mermaid >}}
graph LR
    U[用户] --> C[A2A Client<br/>客户端 Agent]
    C -- "① GET /.well-known/agent-card.json" --> S[A2A Server<br/>远程 Agent]
    S -- "Agent Card" --> C
    C -- "② SendMessage(Message)" --> S
    S -- "Task（状态 + Artifacts）" --> C
    S -. "③ 流式事件 / Push 通知" .-> C
{{< /mermaid >}}

**参与者**

- **User（用户）**：发起需求的人或系统。
- **A2A Client（客户端）**：代表用户向远程 Agent 发请求的应用或 Agent。上面例子里的"差旅助手"就是 Client。
- **A2A Server（远程 Agent）**：暴露 A2A 接口、接收任务并处理的 Agent，比如"机票 Agent"。

注意 Client 和 Server 是**角色**而不是身份：差旅助手对机票 Agent 来说是 Client，但它本身也可以作为 Server 被别人调用。一个 Agent 同时扮演两种角色很常见。

**对象**

| 概念 | 一句话解释 | 详见 |
| --- | --- | --- |
| **Agent Card** | Agent 的"名片"，一个 JSON 文档，写明名字、能力、技能、接口地址和鉴权方式 | 第二篇 |
| **Message** | 一轮对话消息，有角色（`ROLE_USER` 或 `ROLE_AGENT`），包含若干 Part | 第三篇 |
| **Task** | A2A 的基本工作单元，有唯一 ID 和生命周期状态 | 第三篇 |
| **Part** | 最小的内容单元：文本、文件（内联字节或 URL）、结构化数据 | 第三篇 |
| **Artifact** | 任务的产出物，比如一份报告、一张图片、一段 JSON，由 Part 组成 | 第三篇 |
| **Context** | 用 `contextId` 把相关的多个 Task 和 Message 归到同一个会话里 | 第三篇 |
| **Streaming** | 通过 SSE 或 gRPC 流实时推送任务进度 | 第四篇 |
| **Push Notification** | 服务端回调客户端的 Webhook，用于超长任务 | 第四篇 |
| **Extension** | 在核心协议之外扩展能力的机制 | 第五篇 |

### 规范的三层结构

v1.0 规范把协议拆成了三层，这个结构也是理解整个协议的骨架：

{{< mermaid >}}
graph TB
    subgraph L1 ["第一层：数据模型"]
        A[Task] ~~~ B[Message] ~~~ C[AgentCard] ~~~ D[Part] ~~~ E[Artifact] ~~~ F[Extension]
    end
    subgraph L2 ["第二层：抽象操作"]
        G[SendMessage] ~~~ H[SendStreamingMessage] ~~~ I[GetTask] ~~~ J[ListTasks] ~~~ K[CancelTask] ~~~ L[SubscribeToTask]
    end
    subgraph L3 ["第三层：协议绑定"]
        M[JSON-RPC 2.0] ~~~ N[gRPC] ~~~ O[HTTP+JSON/REST]
    end
    L1 --> L2 --> L3
{{< /mermaid >}}

1. **数据模型**：定义所有对象长什么样。v1.0 里唯一权威的定义是一个 Protocol Buffers 文件 `a2a.proto`，JSON Schema 和各语言 SDK 都从它生成。
2. **抽象操作**：定义 Agent 必须支持哪些操作（发消息、查任务、取消任务……），与传输方式无关。
3. **协议绑定**：把抽象操作映射到具体的传输协议上。官方提供三种绑定：JSON-RPC 2.0、gRPC、HTTP+JSON/REST。同一个 Agent 可以同时提供多种，语义必须一致。

这样分层的好处是：讨论"任务状态怎么流转"时不用关心是 gRPC 还是 HTTP；新增一种传输绑定也不用改数据模型。

### 核心操作一览

| 操作 | 作用 |
| --- | --- |
| `SendMessage` | 发一条消息，返回一个 Task 或一条直接回复的 Message |
| `SendStreamingMessage` | 同上，但以流的形式实时返回进度 |
| `GetTask` | 查询某个任务的当前状态和产出 |
| `ListTasks` | 按条件分页列出任务 |
| `CancelTask` | 请求取消任务 |
| `SubscribeToTask` | 对一个进行中的任务重新建立流式订阅（比如断线重连） |
| `Create/Get/List/DeleteTaskPushNotificationConfig` | 管理任务的 Push 通知配置 |
| `GetExtendedAgentCard` | 鉴权后获取更详细的 Agent Card |

可以看到，A2A 的接口面其实很小，核心就是"发消息"和"管任务"两件事。

## 一次完整交互走一遍

用"让报告 Agent 写一份报告"为例，看一次典型交互（以 HTTP+JSON 绑定为例，细节在后续文章展开）。

**第一步：发现。** 客户端从约定的地址拿到 Agent Card：

```http
GET /.well-known/agent-card.json HTTP/1.1
Host: report-agent.example.com
```

```json
{
  "name": "Report Agent",
  "description": "根据主题撰写结构化研究报告",
  "version": "1.0.0",
  "supportedInterfaces": [
    {"url": "https://report-agent.example.com/a2a", "protocolBinding": "HTTP+JSON", "protocolVersion": "1.0"}
  ],
  "capabilities": {"streaming": true, "pushNotifications": false},
  "defaultInputModes": ["text/plain"],
  "defaultOutputModes": ["text/markdown"],
  "skills": [
    {"id": "write-report", "name": "撰写报告", "description": "就给定主题写一份研究报告", "tags": ["report", "research"]}
  ]
}
```

客户端从中得知：这个 Agent 会写报告，支持流式，接口地址在哪、用哪种绑定。

**第二步：发消息，创建任务。**

```http
POST /a2a/message:send HTTP/1.1
Host: report-agent.example.com
Content-Type: application/a2a+json
A2A-Version: 1.0

{
  "message": {
    "messageId": "msg-001",
    "role": "ROLE_USER",
    "parts": [{"text": "写一份关于固态电池产业现状的报告"}]
  }
}
```

**第三步：Agent 发现信息不够，要求补充。** 任务进入 `TASK_STATE_INPUT_REQUIRED` 状态：

```json
{
  "task": {
    "id": "task-42",
    "contextId": "ctx-7",
    "status": {
      "state": "TASK_STATE_INPUT_REQUIRED",
      "message": {
        "messageId": "msg-002",
        "role": "ROLE_AGENT",
        "parts": [{"text": "报告面向什么读者？需要覆盖中国市场还是全球？"}]
      }
    }
  }
}
```

**第四步：客户端补充信息，带上同一个 `taskId`。**

```json
{
  "message": {
    "messageId": "msg-003",
    "taskId": "task-42",
    "role": "ROLE_USER",
    "parts": [{"text": "面向投资人，覆盖全球"}]
  }
}
```

**第五步：任务完成，结果以 Artifact 返回。**

```json
{
  "task": {
    "id": "task-42",
    "contextId": "ctx-7",
    "status": {"state": "TASK_STATE_COMPLETED"},
    "artifacts": [{
      "artifactId": "artifact-1",
      "name": "固态电池产业报告",
      "parts": [{"text": "# 固态电池产业现状\n\n## 一、技术路线...", "mediaType": "text/markdown"}]
    }]
  }
}
```

这五步覆盖了 A2A 最核心的几件事：**发现 → 发消息 → 任务状态流转 → 多轮补充 → 拿到产出**。如果报告要写十分钟，客户端还可以改用流式接口实时看进度，或者注册一个 Webhook 等通知，这是第四篇的内容。

## A2A 和 MCP 是什么关系

学 A2A 的人几乎都会问这个问题，尤其是已经了解 MCP（Model Context Protocol）的话。一句话概括：

> **MCP 让 Agent 会用工具；A2A 让 Agent 能和同伴协作。**

两者不是竞争关系，而是处在不同的层次：

{{< mermaid >}}
graph LR
    User[用户] -- A2A --> A[差旅助手 Agent]
    A -- A2A --> B[机票 Agent]
    A -- A2A --> C[酒店 Agent]
    B -- MCP --> T1[(航班数据库)]
    B -- MCP --> T2[支付 API]
    C -- MCP --> T3[酒店库存 API]
{{< /mermaid >}}

Agent 和 Agent 之间走 A2A，每个 Agent 内部调用自己的工具和数据走 MCP。

更细的对比：

| 维度 | MCP | A2A |
| --- | --- | --- |
| 连接的对象 | 模型/Agent ↔ 工具、数据源、提示模板 | Agent ↔ Agent |
| 对方是什么 | 能力明确、输入输出结构化、通常无状态的"工具" | 会推理、会规划、有自己状态的自治系统 |
| 对方是否透明 | 工具的 schema 完全暴露给调用方，由调用方的模型决定怎么调 | 对方是黑盒，只暴露"技能"描述，怎么做由对方自己决定 |
| 交互粒度 | 一次工具调用（`tools/call`），一般一问一答 | 一个任务（Task），可以多轮、可以跑很久 |
| 核心抽象 | Tool、Resource、Prompt | Agent Card、Task、Message、Artifact |
| 发现方式 | 连接后通过 `tools/list` 等方法列出能力 | 连接前通过 Agent Card（通常在 `/.well-known/agent-card.json`）了解能力 |
| 长任务 | 核心面向短调用；2026-07-28 版规范把长任务放进官方的 Tasks 扩展 | 一等公民：任务状态机、流式、Push 通知、取消都在核心协议里 |
| 协议层状态 | 2026-07-28 版起协议层无状态，去掉了会话握手 | 有状态：Task 和 contextId 由服务端维护 |
| 需要人参与 | 由宿主应用处理 | 协议内置 `INPUT_REQUIRED`、`AUTH_REQUIRED` 状态 |
| 传输 | JSON-RPC 2.0，over stdio 或 Streamable HTTP | JSON-RPC 2.0 / gRPC / HTTP+JSON，均基于 HTTP(S)，流式用 SSE |
| 典型部署 | 本地进程或远程服务，常与宿主在同一信任域 | 跨团队、跨组织的网络服务，天然考虑企业级鉴权 |

几个容易混淆的点：

- **"把 Agent 包装成 MCP 工具不就行了？"** 可以，很多人这么做过，但会丢掉很多东西：多轮补充信息、长任务进度、取消、产出物管理。MCP 的工具调用模型假设"调用方的 LLM 决定怎么用工具"，而 Agent 协作需要"把整件事交给对方，由对方决定怎么做"。A2A 正是为后者设计的。
- **"两者都用 JSON-RPC，是不是很像？"** 底层编码相似，但抽象完全不同。MCP 的核心动词是"调用工具 / 读取资源"，A2A 的核心动词是"发消息 / 管理任务"。
- **"选哪个？"** 不是二选一。对方是一个功能明确的 API 或数据源，用 MCP；对方是一个能独立完成一类工作的 Agent，用 A2A。一个完整的系统里通常两个都有。第七篇会写一个例子：一个 A2A Agent 对外提供服务，内部通过 MCP 调用工具。

## 小结

- A2A 是 Agent 之间通信的开放标准，目标是让不同框架、不同厂商的 Agent 能互相发现、委托任务、交换结果。
- 它把 Agent 当作不透明的黑盒，只交换能力声明和输入输出。
- 规范分三层：数据模型（以 `a2a.proto` 为准）、抽象操作、协议绑定（JSON-RPC / gRPC / REST）。
- 核心流程是：通过 Agent Card 发现 → `SendMessage` 发消息 → Task 在状态机里流转 → 产出以 Artifact 返回。
- MCP 管"Agent 怎么用工具"，A2A 管"Agent 之间怎么协作"，两者互补。

下一篇我们从协作的第一步开始：[A2A 协议（二）：Agent Card 与发现]({{< ref "a2a-02-agent-card.md" >}})。

## 参考资料

- [A2A Protocol Specification（latest）](https://a2a-protocol.org/latest/specification/)
- [A2A 规范源码与 a2a.proto](https://github.com/a2aproject/A2A)
- [A2A and MCP: Detailed Comparison](https://a2a-protocol.org/latest/topics/a2a-and-mcp/)
- [Model Context Protocol](https://modelcontextprotocol.io/)
