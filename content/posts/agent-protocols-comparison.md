---
title: "Agent 协议横向对比：MCP、A2A、AG-UI、AP2 们各管什么"
date: 2026-12-07T07:40:00+08:00
lastmod: 2026-12-07T07:40:00+08:00
draft: false
author: "种树者"
description: "把 MCP、A2A、AG-UI、A2UI、Agent Client Protocol、ANP、AP2、Agentic Commerce Protocol、UCP 放在一张图里，看清每个协议解决的是哪一层的问题"
images: []

tags: ["AI Agent", "MCP", "A2A", "协议"]
categories: ["AI"]

lightgallery: true
---

过去两年，围绕 AI Agent 冒出了一大批"协议"：MCP、A2A、AG-UI、ACP、ANP、AP2……名字很像，缩写还会撞车（光是 ACP 就有三个）。这篇文章不深入任何一个协议的细节，而是把它们放在一起比较：**每个协议站在哪两个参与方之间、解决什么问题、现在发展到什么程度**。读完之后，你应该能在看到一个新协议时，迅速判断它属于哪一层、和谁是竞争关系、和谁是互补关系。

{{< admonition note "时效说明" >}}
本文的信息截至 **2026 年 12 月**。这个领域变化很快，版本号、治理归属这类事实请以各协议官网为准，文末附有链接。
{{< /admonition >}}

## 一句话总结

如果只记一句话：

> **MCP 管 Agent 怎么用工具和数据；A2A（以及 ANP）管 Agent 和 Agent 之间怎么协作；AG-UI / A2UI / MCP Apps 管 Agent 怎么把东西展示给人；Agent Client Protocol 管编辑器怎么接入编程 Agent；AP2、Agentic Commerce Protocol、UCP 管 Agent 怎么替人买东西、付钱。**

区分这些协议，最好用的问题是：**这条连线的两端分别是谁？**

## 一张图看懂分层

{{< mermaid >}}
flowchart LR
    User(["👤 用户"])
    subgraph Front["前端 / 界面"]
        App["Web / App 前端"]
        IDE["代码编辑器<br/>Zed · JetBrains"]
    end
    Agent["🤖 你的 Agent"]
    Tools[("工具 / 数据 / API")]
    Other["🤖 其他 Agent<br/>（别的团队 / 别的公司）"]
    Merchant["🏪 商家 / 支付网络"]

    User --- App
    User --- IDE
    App <-->|"AG-UI（事件流）<br/>A2UI（界面描述）"| Agent
    IDE <-->|"Agent Client Protocol"| Agent
    Agent <-->|"MCP<br/>（含 MCP Apps）"| Tools
    Agent <-->|"A2A（企业内/间）<br/>ANP（开放互联网）"| Other
    Agent <-->|"UCP / Agentic Commerce Protocol（交易）<br/>AP2（授权与支付）"| Merchant
{{< /mermaid >}}

把这张图按方向拆开看：

| 方向 | 两端 | 协议 |
| --- | --- | --- |
| **向下**：Agent 调用能力 | Agent ↔ 工具/数据 | MCP |
| **横向**：Agent 之间协作 | Agent ↔ Agent | A2A（已吸收 IBM ACP）、ANP |
| **向上**：Agent 面向人 | Agent ↔ 前端界面 | AG-UI、A2UI、MCP Apps |
| **向上**：Agent 接入开发工具 | Agent ↔ 代码编辑器 | Agent Client Protocol |
| **向外**：Agent 参与交易 | Agent ↔ 商家/支付方 | UCP、Agentic Commerce Protocol、AP2 |

## 总览表

| 协议 | 发起方 | 首次发布 | 连接的两端 | 传输/格式 | 治理现状（2026-12） | 成熟度 |
| --- | --- | --- | --- | --- | --- | --- |
| **MCP** | Anthropic | 2024-11 | Agent ↔ 工具/数据 | JSON-RPC 2.0；stdio、Streamable HTTP | Linux Foundation 下的 Agentic AI Foundation (AAIF) | 事实标准，当前版本 `2026-07-28` |
| **A2A** | Google | 2025-04 | Agent ↔ Agent | JSON-RPC、gRPC、HTTP+JSON | Linux Foundation，2026-08 起归入 AAIF | v1.0 |
| **IBM ACP** | IBM（BeeAI） | 2025-03 | Agent ↔ Agent | REST | 2025-08 并入 A2A，停止独立开发 | 已归档 |
| **ANP** | 开源社区 | 2024 | Agent ↔ Agent（开放互联网） | HTTP + DID | W3C AI Agent Protocol 社区组孵化 | 草案/早期 |
| **AG-UI** | CopilotKit | 2025-05 | Agent ↔ 前端 | 事件流（SSE、WebSocket 等） | CopilotKit 主导的开源项目 | 被多家大厂框架采用 |
| **A2UI** | Google | 2025 | Agent ↔ 前端 | 声明式 JSON 界面描述 | Apache 2.0 开源 | v0.8 / v0.9 |
| **MCP Apps** | Anthropic + OpenAI | 2026-01 | MCP Server ↔ 聊天界面 | `ui://` 资源 + 沙箱 iframe | MCP 官方扩展 | 已在 Claude、ChatGPT 等落地 |
| **Agent Client Protocol** | Zed | 2025-08 | 编辑器 ↔ 编程 Agent | JSON-RPC over stdio（远程在完善中） | Zed + JetBrains 共同推进 | 有官方 Agent 注册表 |
| **AP2** | Google | 2025-09 | Agent ↔ 商家/支付方 | A2A / MCP 扩展，可验证凭证 | 2026 年捐给 FIDO Alliance | v0.2 |
| **Agentic Commerce Protocol** | OpenAI + Stripe | 2025-09 | Agent ↔ 商家 | REST | OpenAI、Stripe 维护，Apache 2.0 | 旗舰落地场景已收缩 |
| **UCP** | Google + Shopify | 2026-01 | Agent ↔ 商家（全购物流程） | REST、JSON-RPC，可绑定 MCP / A2A | 多家零售与支付公司共建 | 快速扩张中 |

下面按层逐个介绍。

## 向下：MCP —— Agent 怎么用工具

**MCP（Model Context Protocol）** 解决的是"M×N 集成"问题：M 个 AI 应用要接 N 个工具，以前要写 M×N 套胶水代码，有了 MCP 之后，工具方写一个 MCP Server，应用方实现一个 MCP Client，两边就都能互通。它常被比作"AI 的 USB-C 接口"。

核心概念：

- **Server 提供三种能力**：Tools（可调用的函数）、Resources（可读取的数据）、Prompts（提示模板）。
- **传输**：基于 JSON-RPC 2.0，本地用 stdio，远程用 Streamable HTTP。
- **关键特征**：Agent 是主动方，工具是被动方。工具没有自己的"思考"，它只是执行调用、返回结果。

2026 年 MCP 有几件大事：

1. **治理中立化**：2025 年 12 月，Anthropic 把 MCP 捐给 Linux Foundation 下新成立的 Agentic AI Foundation（AAIF）。
2. **MCP Apps**：2026 年 1 月发布的第一个官方扩展，让工具可以返回一个交互式 HTML 界面，在聊天窗口里以沙箱 iframe 渲染（后文"向上"一节还会提到）。
3. **`2026-07-28` 版规范**：这是 MCP 发布以来最大的一次改版。它去掉了 `initialize` 握手和会话 ID，变成无状态协议，每个请求在 `_meta` 里自带协议版本和能力信息，这样服务端可以直接放在普通负载均衡器后面。Roots、Sampling、Logging 被标记为废弃。

MCP 的细节（三种原语、传输层、授权、安全）在本博客的 **MCP 系列**里会逐篇展开。

## 横向：Agent 和 Agent 怎么协作

### A2A —— 企业里的 Agent 协作标准

**A2A（Agent2Agent）** 由 Google 在 2025 年 4 月发布。它和 MCP 的根本区别在于：**对面不是工具，而是另一个有自主能力的 Agent**。对面的 Agent 可能需要几分钟甚至几小时才能完成任务，可能中途需要追问，也不愿意暴露自己内部用了什么模型和工具。

所以 A2A 的核心概念和 MCP 很不一样：

- **Agent Card**：一个 JSON 文档（通常放在 `/.well-known/agent-card.json`），像名片一样声明"我是谁、能做什么、怎么认证"。v1.0 起支持用 JWS 签名。
- **Task（任务）**：有状态、有生命周期（提交、处理中、需要输入、完成、失败……），天然支持长时间运行。
- **Message / Part / Artifact**：多轮消息和最终产出物，可以是文本、文件或结构化数据。
- **传输**：v1.0 以 `a2a.proto` 为规范来源，同时支持 JSON-RPC、gRPC 和 HTTP+JSON 三种绑定，流式更新用 SSE，长任务还可以用推送通知。

治理上，A2A 2025 年 6 月捐给 Linux Foundation，2026 年发布 v1.0，同年 8 月归入 AAIF，和 MCP 成了"同门"。

一个常见误解是"A2A 和 MCP 是竞争关系"。其实两者是上下游：**一个 Agent 对外用 A2A 接活，对内用 MCP 调工具**。A2A 的细节见本博客的 **A2A 系列**。

### IBM ACP —— 已并入 A2A

**ACP（Agent Communication Protocol）** 是 IBM 在 2025 年 3 月随 BeeAI 项目推出的，同样解决 Agent 之间的通信，风格更偏 REST，强调"不用 SDK、用 curl 也能调"。2025 年 8 月，ACP 宣布并入 A2A，团队转向为 A2A 贡献代码，ACP 本身停止独立开发。

现在看到 ACP，主要是在阅读 2025 年的资料时需要知道这段历史，新项目直接选 A2A 即可。

### ANP —— 面向开放互联网的 Agent 网络

**ANP（Agent Network Protocol）** 来自开源社区，目标是成为"Agent 互联网时代的 HTTP"。它和 A2A 的出发点不同：

- A2A 默认的场景是**企业内部或企业之间**，双方大多已经有业务关系，认证沿用 OAuth、API Key 这类成熟方案。
- ANP 设想的是**开放互联网上互不认识的 Agent** 直接发现彼此并通信，所以它把身份放在第一位，用 W3C 的 **DID（去中心化身份）**，具体是自己定义的 `did:wba` 方法，让任何 Agent 不依赖中心化平台就能证明"我是我"。

ANP 分三层：身份与加密通信层、**元协议协商层**（两个 Agent 先用自然语言商量好用什么格式通信）、应用协议层。

现状：ANP 的发起人在 W3C 牵头成立了 **AI Agent Protocol 社区组**（2025 年 5 月），至今仍在推进草案，2026 年还在讨论身份认证流程、Agent 发现、端到端加密等问题。它的思路很有前瞻性，但目前离大规模落地还有距离。

## 向上：Agent 怎么把东西展示给人

Agent 不只是返回一段文字。它要流式输出、展示工具调用进度、让用户确认操作，有时还要弹出一个表单或图表。这一层目前有三种思路，它们**更多是互补而不是互斥**。

### AG-UI —— Agent 和前端之间的"管道"

**AG-UI（Agent-User Interaction Protocol）** 由 CopilotKit 在 2025 年 5 月发布。它定义了一套标准事件（十几种），Agent 后端通过 SSE、WebSocket 等方式把事件流推给前端：

- 生命周期事件：运行开始、结束、出错；
- 文本消息事件：流式输出一段回复；
- 工具调用事件：开始调用、参数流、调用结束；
- 状态事件：前后端共享状态的快照和增量更新。

它的价值在于**解耦**：前端只要会处理 AG-UI 事件，后端换成 LangGraph、Mastra、Google ADK、AWS Strands 还是 Microsoft Agent Framework 都不用改前端。2026 年 CopilotKit 宣布，Google、Microsoft、Amazon、Oracle 等都已经在各自的框架里支持 AG-UI。

### A2UI —— 用 JSON 描述界面

**A2UI** 是 Google 提出的声明式 UI 规范：Agent 不发送 HTML，而是发送一份 JSON"界面蓝图"（这里有个卡片，卡片里有个按钮……），由宿主应用用**自己的组件库和样式**渲染。好处是界面风格统一，也更安全，因为不执行对方的代码。

A2UI 官方的说法很直白：**用 AG-UI 当管道，用 A2UI 当内容**。

### MCP Apps —— 工具自带界面

**MCP Apps** 是 MCP 的扩展。它走的是另一条路：MCP Server 直接提供一个完整的 HTML 应用（以 `ui://` 资源的形式），宿主在沙箱 iframe 里运行它。好处是工具方可以完全掌控界面体验，代价是样式可能和宿主不一致，还有 iframe 带来的性能和安全开销。

三者对比：

| | AG-UI | A2UI | MCP Apps |
| --- | --- | --- | --- |
| 本质 | 事件传输协议 | 声明式界面格式 | 嵌入式 Web 应用 |
| 谁决定界面长什么样 | 前端自己 | 宿主按描述渲染 | 工具/Server 方 |
| 典型场景 | 自建 Agent 应用的前后端通信 | 跨平台、风格统一的动态界面 | 在 Claude / ChatGPT 里嵌入第三方小应用 |

## 向上：编辑器怎么接入编程 Agent

### Agent Client Protocol —— Agent 版的 LSP

**Agent Client Protocol** 由 Zed 在 2025 年 8 月发布（注意：它的缩写也是 ACP，但和 IBM 的 ACP、OpenAI 的 ACP 都无关）。

它的灵感来自 **LSP（Language Server Protocol）**。当年 LSP 让"每个编辑器都要为每种语言单独写插件"变成"语言写一个 Language Server，所有编辑器通用"。Agent Client Protocol 想对编程 Agent 做同样的事：Claude Code、Gemini CLI、Codex 这类 Agent 只要实现一次协议，就能在 Zed、JetBrains、Neovim 等任何支持它的编辑器里使用。

技术要点：

- 本地 Agent 作为编辑器的子进程运行，通过 **stdio 上的 JSON-RPC** 通信（远程 Agent 支持还在完善中）；
- 尽量复用 MCP 的 JSON 数据结构，并补充了编程场景特有的类型，比如展示 diff；
- 编辑器也可以把自己配置好的 MCP Server 转交给 Agent 使用。

进展：2025 年 10 月 JetBrains 宣布和 Zed 共同推进该协议；2026 年 1 月两家联合上线了 **ACP Agent 注册表**，Agent 注册一次，所有兼容的编辑器都能一键安装。

它和 AG-UI 都属于"Agent 面向人"这一层，区别在于：AG-UI 面向通用的 Web/App 前端，Agent Client Protocol 专门面向代码编辑器，深度绑定文件、终端、diff 这些编程概念。

## 向外：Agent 怎么替人买东西

当 Agent 开始替用户下单付款，一个新问题就出现了：**商家和支付网络怎么确认"这笔钱真的是用户授权 Agent 花的"？** 出了纠纷算谁的？这一层目前有三个主角，它们处在不同的层次。

### AP2 —— 授权与支付层

**AP2（Agent Payments Protocol）** 由 Google 在 2025 年 9 月联合数十家支付和金融机构发布，是 **A2A 的扩展**（也可以配合 MCP 使用）。它的核心是 **Mandate（授权书）**：一种可验证数字凭证（Verifiable Digital Credential），用密码学签名记录用户授权了什么。

- 早期版本定义了 Intent Mandate（意图，例如"帮我在 100 元以内买一双跑鞋"）、Cart Mandate（确认的购物车）、Payment Mandate（支付授权）三种，形成一条可审计的授权链。
- v0.2 调整为 Checkout Mandate 和 Payment Mandate，每种都分"开放阶段"（用户设定的约束，如预算）和"关闭阶段"（针对具体订单的最终授权），并加入了 **"Human Not Present"** 场景，也就是用户不在场时，Agent 按事先授权自主下单，比如抢限量门票。

AP2 不绑定支付方式，信用卡、银行转账、稳定币都可以。2026 年，Google 把 AP2 捐给了 **FIDO Alliance**（就是制定 Passkey 标准的那个组织），由其 Agentic 认证与支付工作组继续标准化。

### Agentic Commerce Protocol —— OpenAI 与 Stripe 的结账协议

**Agentic Commerce Protocol**（又一个 ACP）由 OpenAI 和 Stripe 在 2025 年 9 月发布，最初用于 ChatGPT 的 **Instant Checkout**：用户在 ChatGPT 里直接下单，商家通过协议接收订单，付款信息通过 Stripe 的 **Shared Payment Token** 安全传递，Agent 本身拿不到卡号。

它关注的是**结账流程**本身（创建结账会话、更新、完成），比 AP2 更偏商业编排而不是授权证明。

需要注意：据多家媒体报道，OpenAI 在 2026 年 3 月收缩了 Instant Checkout，转向让商家通过 Apps 在 ChatGPT 中提供购物体验。协议本身仍以 Apache 2.0 开源，但它最重要的落地场景已经降温。

### UCP —— 覆盖完整购物流程

**UCP（Universal Commerce Protocol）** 由 Google 和 Shopify 在 2026 年 1 月的 NRF 零售大会上发布，覆盖面最广：商品目录检索、购物车、结账、账户关联（OAuth 2.0）、订单跟踪和退货。共建方包括 Etsy、Wayfair、Target、Walmart 以及多家支付公司。

UCP 和前两者的关系是：它本身支持 REST 和 JSON-RPC，可以通过 MCP 或 A2A 暴露给 Agent，支付环节用 AP2 的 Mandate 证明用户授权。可以理解为：**UCP 管"买什么、怎么买"，AP2 管"凭什么能付钱"**。Agentic Commerce Protocol 则和 UCP 在结账这一段有直接竞争。

## 最容易混淆的几组

### 三个 ACP

| 全称 | 发起方 | 解决什么 | 现状 |
| --- | --- | --- | --- |
| Agent Communication Protocol | IBM | Agent ↔ Agent | 已并入 A2A |
| Agent Client Protocol | Zed | 编辑器 ↔ 编程 Agent | 活跃，有注册表 |
| Agentic Commerce Protocol | OpenAI + Stripe | Agent ↔ 商家结账 | 开源，主要落地场景已收缩 |

看到"ACP"时，一定先看上下文是哪一个。

### MCP vs A2A

| | MCP | A2A |
| --- | --- | --- |
| 对面是谁 | 工具、数据源（被动） | 另一个 Agent（自主） |
| 交互单位 | 一次工具调用 | 一个可能持续很久的 Task |
| 对面是否透明 | 透明：参数和返回值都由 Schema 定义 | 不透明：只看到 Agent Card 和结果，不知道内部实现 |
| 状态 | 2026-07-28 版起无状态 | 有状态（Task 生命周期） |
| 典型用法 | 让 Agent 能查数据库、调 GitHub API | 让采购 Agent 把任务委托给供应商的报价 Agent |

一个实用的判断标准：**如果对面只需要"执行"，用 MCP；如果对面需要"思考和决策"，用 A2A**。

### A2A vs ANP

两者都是 Agent 之间的协议，差别在信任模型：A2A 假设双方已经有业务关系、可以用 OAuth 等方式互相认证；ANP 假设双方互不认识，用去中心化身份解决"陌生 Agent 之间怎么建立信任"。在今天的企业场景里，A2A 是更务实的选择。

## 怎么选

如果你在做一个 Agent 应用，可以按顺序问自己：

1. **我的 Agent 需要调用外部工具或数据吗？** → MCP。这几乎是必选项。
2. **我需要把任务委托给别的团队或别的公司的 Agent 吗？** → A2A。
3. **我要做一个自己的前端界面吗？** → 后端到前端的通信用 AG-UI；需要动态生成界面时考虑 A2UI。
4. **我的工具想在 Claude、ChatGPT 里直接展示交互界面吗？** → MCP Apps。
5. **我在做编程 Agent，想让它进各种编辑器吗？** → Agent Client Protocol。
6. **我的 Agent 要替用户下单付款吗？** → 交易流程看 UCP（或 Agentic Commerce Protocol），支付授权看 AP2。
7. **我在研究开放互联网上的 Agent 网络吗？** → 关注 ANP 和 W3C 社区组的进展。

## 其他值得关注的

除了上面这些，还有几个经常一起出现的名字，这里只简单提一下：

- **x402**：Coinbase 发起，复用 HTTP 的 `402 Payment Required` 状态码，让 Agent 用稳定币按次付费调用 API，常和 AP2 搭配出现。
- **AGENTS.md**：OpenAI 发起，是给编程 Agent 看的项目说明文件约定，不是通信协议，但和 MCP 一样是 AAIF 的创始项目。
- **Verifiable Intent**：Google 和 Mastercard 共同提出、和 AP2 一起捐给 FIDO 的标准，用于记录用户授权 Agent 的操作。

## 小结

这些协议看起来很多，但大部分并不互相竞争，而是在各自的层上补齐 Agent 生态的一块拼图：

- **工具层**基本已经收敛到 MCP；
- **Agent 协作层**的主流是 A2A，IBM ACP 已经并入，ANP 在探索开放互联网的方向；
- **界面层**还在演化，AG-UI、A2UI、MCP Apps 各有侧重，可以组合使用；
- **编辑器层**由 Agent Client Protocol 占据；
- **商业支付层**最新也最不稳定，UCP 和 AP2 是 Google 阵营的组合，Agentic Commerce Protocol 的前景还要观察。

值得注意的一个趋势是治理的集中：MCP 和 A2A 都已归入 Linux Foundation 下的 Agentic AI Foundation，AP2 进入 FIDO Alliance。协议正在从"某家公司的项目"变成"行业的公共基础设施"。

## 参考资料

- MCP 规范与版本说明：<https://modelcontextprotocol.io/specification/versioning>
- Anthropic：[Donating the Model Context Protocol and establishing the Agentic AI Foundation](https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation)
- A2A 协议官网：<https://a2a-protocol.org/latest/>
- A2A v1.0 变更说明：<https://a2a-protocol.org/latest/whats-new-v1/>
- AAIF：[A2A joins AAIF](https://aaif.io/blog/a2a-joins-aaif)
- AG-UI 介绍：[Introducing AG-UI](https://dev.to/copilotkit/introducing-ag-ui-the-protocol-where-agents-meet-users-10gp)
- A2UI 生态对比：<https://a2ui.org/introduction/agent-ui-ecosystem/>
- Google：[A2UI + MCP Apps](https://developers.googleblog.com/en/a2ui-and-mcp-apps/)
- Agent Client Protocol：<https://agentclientprotocol.com/overview/introduction>
- Zed：[The ACP Registry is Live](https://zed.dev/blog/acp-registry)
- W3C AI Agent Protocol 社区组邮件列表：<https://lists.w3.org/Archives/Public/public-agentprotocol/>
- AP2 官网：<https://ap2-protocol.org/>
- Google：[Donating AP2 to the FIDO Alliance](https://blog.google/products-and-platforms/platforms/google-pay/agent-payments-protocol-fido-alliance/)
- Agentic Commerce Protocol：<https://www.agenticcommerce.dev/>
- OpenAI：[Buy it in ChatGPT](https://openai.com/index/buy-it-in-chatgpt/)
- UCP 官网：<https://ucp.dev/>
