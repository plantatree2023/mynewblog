---
weight: 4
title: "MCP 协议系统学习（六）：扩展机制"
date: 2026-12-07T07:18:00+08:00
lastmod: 2026-12-07T07:18:00+08:00
draft: false
author: "种树者"
description: "MCP 的 Extensions 框架：扩展标识、能力协商、生命周期，以及 Tasks、MCP Apps、Skills、Events、授权扩展等官方扩展"
images: []

tags: ["MCP", "AI", "Agent"]
categories: ["AI"]

lightgallery: true
---

MCP 的核心规范追求"小而稳"：所有实现都必须支持的东西越少越好。但现实需求五花八门：长时间运行的任务、在对话里渲染交互界面、订阅外部事件……这些需求由 **Extensions（扩展）** 来承载。这一篇讲扩展机制本身，以及目前几个重要的官方扩展。

<!--more-->

系列目录见 [总览]({{< relref "mcp-00-overview" >}})。本文基于 2026-07-28 版规范。扩展的演进比核心规范快，具体以 [Extensions Overview](https://modelcontextprotocol.io/extensions/overview) 为准。

## 为什么需要扩展

一个功能进不进核心规范，代价是不一样的：进了核心，所有客户端和服务端都得考虑它，规范也更难学、更难改。上一篇讲到的 Sampling、Roots、Logging 被废弃，正是因为它们进了核心却用的人不多。

扩展提供了另一条路：

- **可选**：不支持的一方可以完全忽略。
- **独立演进**：扩展有自己的维护者和节奏，不用等核心规范发新版本。
- **孵化**：一个想法可以先作为实验性扩展落地，成熟后再提议进入核心。

扩展在 2025 年就已经被一些 SDK 和客户端非正式地使用，2026-07-28 版把它正式写进了规范：`ClientCapabilities` 和 `ServerCapabilities` 都新增了 `extensions` 字段。

## 扩展标识

每个扩展有一个标识，格式是 `{厂商前缀}/{扩展名}`，规则和 `_meta` 键名一样，但前缀是必填的：

- 官方扩展用 `io.modelcontextprotocol/` 前缀，比如 `io.modelcontextprotocol/tasks`、`io.modelcontextprotocol/ui`。
- 第三方扩展用自己拥有的反向域名，比如拥有 `example.com` 就用 `com.example/my-extension`。

## 能力协商

**客户端**在每个请求的 `clientCapabilities.extensions` 里声明自己支持的扩展：

```json
{
  "_meta": {
    "io.modelcontextprotocol/protocolVersion": "2026-07-28",
    "io.modelcontextprotocol/clientCapabilities": {
      "extensions": {
        "io.modelcontextprotocol/ui": { "mimeTypes": ["text/html;profile=mcp-app"] }
      }
    }
  }
}
```

**服务端**在 `server/discover` 结果的 `capabilities.extensions` 里声明：

```json
{
  "capabilities": {
    "tools": {},
    "extensions": { "io.modelcontextprotocol/tasks": {} }
  }
}
```

`extensions` 是一个 map，key 是扩展标识，value 是这个扩展自己定义的设置对象，空对象表示"支持，没有额外设置"。

**优雅降级**：一方支持、另一方不支持时，支持的一方要么退回到核心协议的行为，要么（如果扩展是必需的）返回错误。比如提供 UI 的工具，面对不支持 UI 扩展的客户端时，仍然应该返回有意义的文本内容。

另外，扩展默认**总是关闭**的，在任何阶段都需要开发者显式开启。

扩展还可以：

- 定义新的方法（如 `tasks/get`、`skills/list`）；
- 定义新的 `resultType` 值（如 Tasks 的 `"task"`）；
- 在 `io.modelcontextprotocol/` 或自己的前缀下定义新的 `_meta` 键。

## 扩展的生命周期

每个扩展处于三个阶段之一：

| 阶段 | 允许的变更 | 实现者能期待什么 |
| - | - | - |
| **Experimental（实验）** | 随时可以任意修改 | 什么都不保证，可能改也可能消失 |
| **Beta** | 可以修改，但破坏性变更应该很少，并有记录 | 欢迎真实使用 |
| **Stable（稳定）** | 只能随核心规范的新版本一起改 | 在一个协议版本内行为固定 |

一般路径是 Experimental → Beta → Stable，或者从 Beta 通过 Standards Track SEP 直接**并入核心**。进入 Stable 需要至少两个互通的独立实现（一个客户端、一个服务端）和一致性测试场景。扩展换阶段时标识不变。

官方扩展放在 GitHub 上 `modelcontextprotocol` 组织下以 `ext-` 开头的仓库里，实验性的放在 `experimental-ext-` 开头的仓库里。

## 官方扩展一览

截至写作时（2026 年 12 月）的状态：

| 扩展 | 标识 | 阶段 | 作用 |
| - | - | - | - |
| MCP Apps | `io.modelcontextprotocol/ui` | Stable | 在对话中渲染交互式 UI |
| OAuth Client Credentials | `io.modelcontextprotocol/oauth-client-credentials` | Stable | 机器对机器授权 |
| Enterprise-Managed Authorization | | Stable | 企业 IdP 集中管理授权 |
| Tasks | `io.modelcontextprotocol/tasks` | Beta，目标进入核心 | 长时间运行的异步任务 |
| Skills over MCP | `io.modelcontextprotocol/skills` | Beta | 通过 MCP 分发 Agent Skills |
| Events | `io.modelcontextprotocol/events` | Beta | 订阅上游系统的事件 |
| Server Cards | | Beta | 连接前通过 HTTP 发现 server 的元数据 |

实验性的还有拦截器（interceptors）、文件上传、文件系统操作等。下面挑几个重点讲。

## Tasks：长时间运行的任务

### 解决什么问题

有些工具调用要跑很久：CI 流水线、批量数据处理、等人审批。一直开着连接等结果有很多问题：中间代理会超时断开；客户端崩溃重启后结果就丢了；而且新版 Streamable HTTP 不支持断线续传，流一断请求就没了。

Tasks 的思路是：服务端不阻塞，而是**立即返回一个持久的任务句柄**，客户端之后凭句柄查询状态和结果。

### 历史

Tasks 在 2025-11-25 版作为核心规范的**实验性功能**引入，2026-07-28 版把它**移出核心、改成官方扩展**，并重新设计：

- 去掉了阻塞式的 `tasks/result`，改成用 `tasks/get` 轮询；
- 新增 `tasks/update`，用于在任务进行中向服务端提交输入；
- 去掉了 `tasks/list`；
- 服务端可以自行决定是否返回任务，客户端不需要每次请求都显式要求。

### 工作流程

{{< mermaid >}}
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: tools/call（声明了 tasks 扩展）
    S-->>C: CreateTaskResult（resultType: "task", taskId, status: working）

    loop 轮询直到终态
        C->>S: tasks/get (taskId)
        S-->>C: status: working
    end

    Note over S: 需要用户输入
    C->>S: tasks/get (taskId)
    S-->>C: status: input_required, inputRequests
    C->>S: tasks/update (taskId, inputResponses)
    S-->>C: ack

    C->>S: tasks/get (taskId)
    S-->>C: status: completed, result
{{< /mermaid >}}

1. 客户端在请求的能力里声明 `io.modelcontextprotocol/tasks`，服务端在 `server/discover` 里也声明它。
2. 服务端认为这个请求会很久，就返回 `resultType: "task"` 的 `CreateTaskResult`，里面有 `taskId`、初始状态、TTL 和建议的轮询间隔 `pollIntervalMs`。服务端必须在返回前就把任务持久化。
3. 客户端按建议间隔调用 `tasks/get` 轮询。
4. 任务需要输入时，状态变成 `input_required`，`tasks/get` 的结果里带 `inputRequests`（和 MRTR 里的格式一样），客户端用 `tasks/update` 提交答案。
5. 状态变成 `completed` 时，`result` 字段就是原请求同步执行时会返回的结果；`failed` 时 `error` 字段是 JSON-RPC 错误。
6. 客户端随时可以 `tasks/cancel`，但取消是协作式的，服务端不保证停下。

任务状态：`working`、`input_required`、`completed`、`failed`、`cancelled`，后三个是终态。

客户端应该把 `taskId` 持久化，这样崩溃重启后还能继续轮询。服务端如果支持，客户端也可以通过 `subscriptions/listen` 接收 `notifications/tasks` 推送，省掉轮询。

### 什么时候用

- 操作要几分钟甚至几小时；
- 需要人工审批的流程；
- 服务端包装的 API 本身就是"提交作业、拿作业 ID"的模式（云部署、异步 API）；
- 网络不稳定的客户端（移动端）。

## MCP Apps：对话里的交互界面

### 解决什么问题

工具结果通常是文本、图片或结构化数据。但有时用户需要的是**能交互的界面**：可以点击下钻的图表、要填写的表单、可以拖动的画布。MCP Apps 让 server 返回 HTML 界面，直接渲染在对话里。

和"发一个网页链接"相比，好处是：界面就在对话上下文里；界面可以通过 Host 调用 server 的工具拿新数据，不需要自己再做一套 API 和认证；还能请 Host 帮忙完成一些操作（比如"安排这个会议"，由 Host 路由给用户已经连接的日历能力，需用户同意）。

### 工作方式

MCP Apps 组合了两个已有原语：**工具**和**资源**。

1. 工具定义的 `_meta.ui.resourceUri` 指向一个 `ui://` 开头的资源。Host 可以在工具被调用前就预加载这个资源。
2. Host 通过 `resources/read` 取到这个资源，内容是一个 HTML 页面（通常把 JS、CSS 都打包在里面）。如果需要加载外部脚本，要在 `_meta.ui.csp` 里声明允许的来源。
3. Host 把页面放进一个**沙箱 iframe** 里渲染，页面访问不到宿主页面、偷不到 cookie。需要摄像头、麦克风等额外权限时在 `_meta.ui.permissions` 里申请。
4. 页面和 Host 通过 `postMessage` 上的 JSON-RPC 通信。这是 MCP 的一个"方言"：一部分方法和核心协议共用（比如 `tools/call`），大部分是 `ui/` 开头的新方法。页面可以请求调用工具、发消息、更新模型上下文。

{{< mermaid >}}
sequenceDiagram
    participant U as 用户
    participant H as Host
    participant App as App iframe
    participant S as MCP Server

    U->>H: 给我看各地区的销售数据
    H->>S: tools/call
    S-->>H: 工具结果
    H-->>App: 把结果推给界面
    U->>App: 点击某个地区
    App->>H: tools/call 请求
    H->>S: tools/call（转发）
    S-->>H: 新数据
    H-->>App: 新数据
{{< /mermaid >}}

客户端通过声明 `io.modelcontextprotocol/ui` 扩展（设置里带上支持的 MIME 类型 `text/html;profile=mcp-app`）表示支持。不支持的客户端应该仍然能拿到有意义的文本结果。

## Skills over MCP

Agent Skills 是一种把"做某类事情的方法"打包的格式：一个目录，里面有一个 `SKILL.md`（YAML frontmatter 写名字和描述，正文写操作步骤）和可选的参考文件、脚本。模型根据描述决定什么时候加载，需要时才读正文，这样不会一开始就占满上下文。

Skills 扩展让 MCP server 可以**分发**技能：

- 服务端声明 `resources` 能力和 `io.modelcontextprotocol/skills` 扩展，实现 `skills/list` 和 `skills/get`。
- `skills/list` 返回每个技能的 `SKILL.md` URI、完整 frontmatter，以及文件清单（每个文件的 URI、SHA-256 摘要和大小）。
- 技能文件本身通过普通的 `resources/read` 读取，URI 建议用 `skill://` 方案，比如 `skill://code-review/SKILL.md`。

好处是"怎么用这个服务"的知识和服务本身放在一起维护。比如一个代码审查 server，除了提供工具，还可以附带"团队代码审查清单"这个技能。

安全上，`resources/read` 读到 `SKILL.md` 并不等于激活技能。Host 要通过自己的技能加载流程，校验内容并在需要时请用户批准，才把它放进模型上下文。

## Events：订阅外部事件

MCP 本质上是"有人问、server 答"。但 agent 越来越需要在**没人问的时候**也能行动：来了一封新邮件、仓库有了新的 push、生产环境出了事故。

核心协议里的通知（`list_changed`、`resources/updated`）不够用：它们没有参数和负载，没法表达"服务 X 出了一个 P1 事故"；而且必须有一个打开的 `subscriptions/listen` 流，断线期间发生的事情就丢了。

Events 扩展的做法：

1. 客户端调 `events/list`，拿到事件类型列表，每个类型有名字、订阅参数的 `inputSchema`、负载的 `payloadSchema`、支持的投递方式。
2. 客户端带着参数订阅（比如"只要服务 X 的 P1 事故"），游标为 `null` 表示从现在开始。
3. 每个事件以 `{eventId, name, timestamp, data, cursor}` 的形式到达，客户端保存最新的游标。
4. 断线或重启后，带着保存的游标重新订阅；如果服务端无法从那个位置继续，会返回 `truncated: true` 告诉客户端有事件丢了。

三种投递方式，服务端按事件类型选择支持哪些：

| 方式 | 方法 | 说明 | 适合 |
| - | - | - | - |
| 轮询 | `events/poll` | 客户端按建议间隔拉取，服务端不保存每客户端状态 | 无状态 / Serverless 服务端 |
| 推送 | `events/stream` | 客户端开一个长期请求，服务端以通知推送 | 本地 server、保持连接的客户端 |
| Webhook | `events/subscribe` | 客户端注册 HTTPS 回调，服务端 POST 签名过的事件 | 远程 server、无法保持连接的客户端 |

要注意：事件负载来自外部系统，是**不可信数据**，可能包含提示注入，要像对待工具结果一样处理。

Events 和 Tasks 的区别：等自己发起的长操作的结果用 Tasks；对外部发生的事情做出反应用 Events。

## 授权扩展

上一篇提过，核心授权规范覆盖的是"用户在浏览器里交互式授权"。两个 Stable 的授权扩展覆盖另外两种场景：

- **OAuth Client Credentials**：用 OAuth 2.0 client credentials 流程做机器对机器认证，适合后台服务、守护进程、CI 流水线，没有用户参与。
- **Enterprise-Managed Authorization**：企业已经有统一的身份提供商（IdP），员工通过 IdP 访问各个 MCP server，由企业集中控制谁能用哪些 server，而不是每个员工逐个授权。

## 自己写扩展

如果你要做一个第三方扩展：

1. 用你拥有的反向域名做前缀，比如 `com.example/audit-log`。
2. 定义清楚设置对象的 schema、新增的方法、`_meta` 键和 `resultType`。
3. 写明对方不支持时的降级行为。
4. 做破坏性修改时，在设置对象里加一个 `revision` 字符串，对方看到不认识的 `revision` 就不启用这个扩展。

想让它成为官方扩展，就走 SEP 流程：先在 `experimental-ext-` 仓库里原型验证，再提一个 Extensions Track SEP 进入 Beta，并且要在至少一个官方 SDK 里有参考实现。

## 小结

- 扩展让 MCP 核心保持精简，同时容纳各种可选能力。
- 扩展标识是 `前缀/名字`，官方用 `io.modelcontextprotocol/`；通过 capabilities 的 `extensions` 字段协商，不支持时要优雅降级。
- 扩展分 Experimental、Beta、Stable 三个阶段，也可以并入核心。
- **Tasks**：长任务返回句柄，轮询 `tasks/get`，用 `tasks/update` 提交中途输入。
- **MCP Apps**：工具关联 `ui://` 资源，Host 在沙箱 iframe 里渲染交互界面。
- **Skills**：通过 MCP 发现和读取 Agent Skills。
- **Events**：带参数订阅外部事件，支持轮询、推送、Webhook 三种投递，可凭游标续传。

下一篇：[MCP 协议系统学习（七）：动手实践]({{< relref "mcp-07-hands-on" >}})。

## 参考资料

- [Extensions Overview](https://modelcontextprotocol.io/extensions/overview)
- [Tasks](https://modelcontextprotocol.io/extensions/tasks/overview)
- [MCP Apps](https://modelcontextprotocol.io/extensions/apps/overview)
- [Skills](https://modelcontextprotocol.io/extensions/skills/overview)
- [Events](https://modelcontextprotocol.io/extensions/events/overview)
- [Authorization Extensions](https://modelcontextprotocol.io/extensions/auth/overview)
