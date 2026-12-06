---
title: "Agent Client Protocol（一）：给编程 Agent 的 LSP"
date: 2026-12-07T07:00:00+08:00
lastmod: 2026-12-07T07:00:00+08:00
draft: false
author: "种树者"
description: "Agent Client Protocol 是什么、为什么需要它、它和 LSP、MCP、A2A 是什么关系，以及现在的生态"
images: []

tags: ["AI Agent", "ACP", "协议"]
categories: ["AI"]

lightgallery: true
---

这是 Agent Client Protocol 系列的第一篇。这一篇不讲细节，只回答三个问题：它要解决什么问题，它在整个 agent 协议版图里站在哪个位置，以及它现在发展到什么程度。

{{< admonition note "先澄清名字" >}}
本系列说的 **ACP** 指 Zed 发起的 **Agent Client Protocol**。IBM 曾经有一个 **Agent Communication Protocol**，也简称 ACP，那是 agent 之间通信的协议，2025 年 8 月已经并入 A2A，和本文无关。OpenAI 和 Stripe 的 **Agentic Commerce Protocol** 有时也被缩写成 ACP，那是支付协议，同样无关。

本文信息截至 2026 年 12 月。
{{< /admonition >}}

## 它要解决什么问题

先回忆一下 LSP（Language Server Protocol）出现之前的世界。每个编辑器想支持 Go 的跳转定义、补全、重命名，就得自己写一套 Go 插件；每种语言想在 N 个编辑器里好用，就得写 N 个插件。M 个编辑器 × N 种语言，就是 M × N 份重复劳动。LSP 把这件事变成了 M + N：语言只要实现一个 language server，编辑器只要实现一个 LSP client，两边就能互通。

编程 agent 正在重演这个故事。Claude Code、Codex CLI、Gemini CLI、GitHub Copilot、各种开源 agent 层出不穷，编辑器也有 VS Code、JetBrains 全家桶、Zed、Neovim、Emacs。没有统一协议的时候：

- 每个 agent 要么只能在终端里用，要么得给每个编辑器单独写插件；
- 每个编辑器想接入一个新 agent，就得针对它的私有接口写适配；
- 用户被锁在"某个 agent 只能配某个编辑器"的组合里。

**Agent Client Protocol 就是给"编辑器 ↔ 编程 agent"这条连线定的标准**。agent 实现一次 ACP，就能在所有支持 ACP 的编辑器里使用；编辑器实现一次 ACP，就能接入所有支持 ACP 的 agent。

## 和 LSP 有多像

非常像，这是有意为之的。官方文档直接说 ACP 是照着 LSP 的结构设计的：

| | LSP | ACP |
| - | - | - |
| 消息格式 | JSON-RPC 2.0 | JSON-RPC 2.0 |
| 典型部署 | 编辑器把 language server 作为子进程启动，走 stdio | 编辑器把 agent 作为子进程启动，走 stdio |
| 握手 | `initialize` 时协商能力 | `initialize` 时协商版本和能力 |
| 谁是"服务端" | language server | agent |
| 典型交互 | 编辑器问"这个符号定义在哪"，server 回答 | 用户发一句话，agent 跑一整轮：流式输出、调用工具、请求授权、改文件 |

最大的区别在最后一行。language server 基本是"一问一答"，而 agent 的一轮工作可能持续几分钟，中间要不停地把进度推给编辑器，还要反过来向编辑器请求东西（"我要执行 `rm -rf build`，用户同意吗？"）。所以 ACP 大量使用两种 JSON-RPC 特性：

- **通知（notification）**：agent 用 `session/update` 通知把文字、思考过程、工具调用状态、计划等实时推给编辑器；
- **双向请求**：不只是编辑器调用 agent，agent 也会调用编辑器，比如 `session/request_permission` 请用户授权、`fs/read_text_file` 读编辑器里还没保存的文件内容。

{{< mermaid >}}
sequenceDiagram
    participant U as 用户
    participant E as 编辑器（ACP Client）
    participant A as Agent（子进程）
    U->>E: 打开 agent 面板
    E->>A: 启动子进程，initialize
    E->>A: session/new（工作目录、MCP 服务器列表）
    U->>E: "帮我修复这个测试"
    E->>A: session/prompt
    A-->>E: session/update（计划、文字、工具调用……）
    A->>E: session/request_permission（要运行 npm test）
    E->>U: 弹出授权
    U->>E: 允许
    E-->>A: 用户选择了"允许"
    A-->>E: session/update（diff、结果）
    A-->>E: session/prompt 的响应（stopReason: end_turn）
{{< /mermaid >}}

## 在协议版图里的位置

把常见的 agent 协议按"连线两端是谁"来分，ACP 的位置就很清楚：

- **MCP**：agent ↔ 工具和数据。
- **A2A**：agent ↔ 另一个独立运行的 agent。
- **AG-UI**：agent ↔ 面向用户的 Web 应用。
- **ACP**：agent ↔ 编辑器（或者其他"驱动 agent 的程序"）。

### ACP 和 MCP：一起用，不是二选一

这是最容易混淆的一点。**MCP 管 agent 能用什么工具，ACP 管谁来驱动 agent**。绝大多数 ACP agent 本身就是 MCP client。两者在几个地方相遇：

1. 编辑器在 `session/new` 时把用户配置的 MCP 服务器列表传给 agent，agent 自己去连这些服务器；
2. 编辑器如果想把自己的能力（比如"获取当前诊断信息"）提供给 agent，可以把自己包装成一个 MCP 服务器放进这个列表；
3. ACP 尽量复用 MCP 的数据结构，比如内容块（content block）的格式，只在编程场景需要的地方加自己的类型，比如 diff、计划、授权请求。

{{< mermaid >}}
graph LR
    E[编辑器] -- ACP --> A[编程 Agent]
    A -- MCP --> M1[GitHub MCP 服务器]
    A -- MCP --> M2[数据库 MCP 服务器]
    A -- 模型 API --> L[LLM]
{{< /mermaid >}}

### ACP 和 A2A：交互方式不同

两者都是"有人在驱动一个 agent"，区别在于驱动方参与的程度：

- **ACP** 是交互式会话。客户端发出 prompt 后，全程盯着这一轮：渲染流式输出、回答授权请求、提供文件和终端。适合"人通过某个界面实时操控 agent"的场景。
- **A2A** 是任务委派。一个 agent 把任务交给另一个（往往由别的组织运营的）agent，对方自己去做，做完交回结果和产物。

有意思的是，ACP 的客户端不一定是编辑器。一个 agent 也可以作为 ACP 客户端，把其他编程 agent 当作子 agent 来驱动。

## 现在发展到什么程度

ACP 从 2025 年 8 月由 Zed 发布以来，增长相当快：

- **治理**：Apache 2.0 开源。JetBrains 很早就加入，2026 年 1 月两家一起推出了 **ACP Registry**，这是一个兼容 agent 的目录，Zed 和 JetBrains IDE 里都可以直接从中安装 agent。
- **编辑器**：Zed 原生支持，2026 年 4 月发布的 Zed 1.0 把它作为主打特性；JetBrains IDE 从 2025.3 开始支持；VS Code、Neovim、Emacs 等有社区插件。
- **Agent**：Claude Code（通过 Claude Agent 适配器）、Codex CLI、Gemini CLI、GitHub Copilot、JetBrains Junie 等主流编程 agent 都已支持。各方统计的数量不一，大致在几十个。
- **SDK**：官方维护 TypeScript、Python、Rust、Kotlin、Java 的库，还有一个测试兼容性套件（Test Compatibility Kit），用来检查 agent 实现是否符合协议。
- **版本**：当前大家用的是 **v1**。**v2** 已经以 Preview 状态发布，改动不小（后面第二篇会讲），官方建议实现方同时支持 v1 和 v2，按连接协商。
- **远程 agent**：目前主流是本地子进程 + stdio。基于 HTTP 和 WebSocket 的远程传输还在 RFD（Request for Dialog，ACP 的提案流程）阶段。

## 为什么值得学

对写代码的人来说，ACP 可能是这批 agent 协议里离日常最近的一个：

1. **你每天都在用它**。如果你在 Zed 或 JetBrains 里用 Claude Code、Codex，背后就是 ACP。理解它，出了问题就知道去看哪里（Zed 里可以用 `dev: open acp logs` 直接看收发的消息）。
2. **它是理解"agent 产品形态"的好窗口**。协议里有哪些消息类型，基本反映了一个编程 agent 需要向用户展示什么：计划、思考、工具调用、diff、授权、终端输出、斜杠命令、会话模式……
3. **自己写一个 agent 的门槛很低**。stdio + JSON-RPC，几百行代码就能跑起来，接进编辑器里马上能看到效果。

## 本系列

1. **ACP 是什么**（本篇）
2. [协议细节：一次对话在协议里长什么样]({{< relref "acp-2-protocol.md" >}})：初始化、会话、prompt turn、工具调用与授权、文件和终端，以及 v2 的变化
3. [动手：用 Python 标准库写一个 ACP agent]({{< relref "acp-3-hands-on.md" >}})：不依赖 SDK，从 JSON-RPC 开始写，再用官方 SDK 验证

## 参考

- [Agent Client Protocol 官网](https://agentclientprotocol.com)
- [ACP and other protocols](https://agentclientprotocol.com/get-started/related-protocols)
- [Zed：ACP 介绍页](https://zed.dev/acp)
- [Zed：ACP 进展报告](https://zed.dev/blog/acp-progress-report)
- [ACP Registry](https://agentclientprotocol.com/get-started/registry)
