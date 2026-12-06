---
title: "AG-UI（二）：Agent 的界面层该放在哪？AG-UI、MCP Apps 与 A2UI"
date: 2026-12-07T07:20:00+08:00
lastmod: 2026-12-07T07:20:00+08:00
draft: false
author: "种树者"
description: "AG-UI、MCP Apps、A2UI 都和“agent 的界面”有关，但解决的是不同的问题。本文比较三者的定位、机制和取舍，并讨论“单独一层 UI 协议还有没有必要”这个争议"
images: []

tags: ["AI Agent", "AG-UI", "MCP", "A2UI", "协议"]
categories: ["AI"]

lightgallery: true
---

[上一篇]({{< relref "ag-ui-1-events.md" >}})讲了 AG-UI 的事件模型。这一篇讨论一个更大的问题：**agent 的界面层应该放在协议栈的哪里？**

这个问题之所以值得讨论，是因为 2025 年底到 2026 年，围绕"agent 的界面"冒出了好几个规范，名字和定位都很容易混淆：

- **AG-UI**：CopilotKit 发起的 agent ↔ 前端应用交互协议；
- **MCP Apps**：MCP 的官方扩展，让 MCP 服务器给自己的工具附带一个交互式界面；
- **A2UI**：Google 发起的声明式"生成式 UI"规范，agent 描述界面，客户端用自己的原生组件渲染。

Thoughtworks 技术雷达在 2026 年 4 月评价 AG-UI 时也提到了这个张力：AG-UI 是"解耦前端体验和后端编排的可靠选择"，但随着越来越多的 UI 被直接打包进 MCP 服务器，单独一层 UI 协议还有没有必要，值得团队评估。

{{< admonition note "时效说明" >}}
本文信息截至 2026 年 12 月：AG-UI 为 1.0，MCP Apps 规范版本为 2026-01-26（Stable），A2UI 为 v1.0。
{{< /admonition >}}

## 先分清两类东西：运行时协议 vs. UI 描述格式

理解这三者的关键，是先区分两类完全不同的东西：

1. **运行时交互协议**：agent 和前端之间的"管道"。规定一次运行怎么开始和结束、文字怎么流式传输、工具调用怎么往返、状态怎么同步、中断怎么恢复。**它不关心界面长什么样。**
2. **UI 描述格式**（也常被称为"生成式 UI 规范"）：规定 agent 怎么告诉前端"画一个什么样的界面"。**它不关心消息怎么传过去。**

AG-UI 的官方文档专门强调过：**AG-UI 不是生成式 UI 规范**，而是一个用户交互协议，提供 agent 和应用之间的双向运行时连接。A2UI 和 MCP Apps 则都属于第二类（MCP Apps 还顺带定义了界面和宿主之间的通信）。

所以它们之间**不是三选一**。AG-UI 可以作为管道，里面传输 A2UI 的界面描述，或者展示一个 MCP Apps 的界面。AG-UI 官方也列出了对 A2UI、MCP Apps 等规范的支持。

{{< mermaid >}}
graph TB
    subgraph 前端应用
      R[渲染层：原生组件 / iframe]
    end
    subgraph 传输与交互
      AGUI[AG-UI 事件流]
    end
    subgraph Agent 侧
      AG[Agent]
      MCP[MCP 服务器<br/>带 ui:// 资源]
    end
    AG -- "A2UI 界面描述（作为数据）" --> AGUI
    AGUI --> R
    AG -- MCP --> MCP
    MCP -. "MCP Apps 的 HTML 界面" .-> R
{{< /mermaid >}}

下面分别看三者是怎么工作的。

## MCP Apps：工具自带界面

MCP Apps 是 MCP 的第一个官方扩展（扩展 ID `io.modelcontextprotocol/ui`），2026 年 1 月发布稳定版规范。它融合了社区项目 MCP-UI 和 OpenAI Apps SDK 的做法，作者来自 Anthropic、OpenAI 和 MCP-UI 社区。

核心机制有三点：

**1. 界面是一个 `ui://` 资源。** MCP 服务器像声明普通资源一样声明一个 HTML 界面，MIME 类型是 `text/html;profile=mcp-app`。

**2. 工具通过 `_meta.ui` 关联界面。**

```json
{
  "name": "get_weather",
  "description": "Get current weather for a location",
  "inputSchema": { "type": "object", "properties": { "location": { "type": "string" } } },
  "_meta": {
    "ui": {
      "resourceUri": "ui://weather-server/dashboard-template",
      "visibility": ["model", "app"]
    }
  }
}
```

`visibility` 很有意思：`model` 表示模型可以调用这个工具，`app` 表示界面可以调用。只给 `app` 的工具对模型不可见，比如界面上的"刷新"按钮背后的工具。

**3. 界面跑在沙箱 iframe 里，用 MCP 的 JSON-RPC 和宿主通信。** 宿主调用工具时，同时把关联的 HTML 渲染进一个 iframe。iframe 通过 `postMessage` 和宿主通信，消息格式就是 MCP 的 JSON-RPC：界面先发 `ui/initialize`，宿主把工具的输入和结果通过 `ui/notifications/tool-input`、`ui/notifications/tool-result` 推给界面；界面可以反过来请求宿主调用工具、往对话里发消息（`ui/message`）、打开链接（`ui/open-link`）。宿主还会把主题变量（颜色、字体）传给界面，让它看起来和宿主风格一致。

**特点**：

- **界面跟着工具走**。写一个 MCP 服务器的人可以顺手提供界面，所有支持 MCP Apps 的宿主（Claude、ChatGPT、VS Code 的 Copilot、Goose 等）都能直接显示，不需要宿主为这个工具写任何前端代码。
- **代价是 iframe**。界面是服务器提供的任意 HTML，宿主只能把它关进沙箱。它和宿主的原生界面是隔离的，风格一致性靠主题变量"尽量对齐"，无障碍和性能也受限于 iframe。
- **它不管 agent 本身怎么和前端交互**。MCP Apps 解决的是"某个工具的结果怎么展示和交互"，不涉及 agent 的文字怎么流式输出、运行怎么中断恢复。

## A2UI：agent 描述界面，客户端用原生组件画

A2UI 走的是另一条路：**agent 不发代码，只发数据**。

- 客户端预先注册一个**组件目录（catalog）**，比如 Card、Button、TextField、Row、Column、List；
- agent 发送 JSON 消息，说"创建一个界面（surface），里面放这些组件，绑定这份数据模型"；
- 客户端用**自己的原生组件**渲染。同一条 agent 消息，可以在 Web（React、Lit、Angular）、移动端（Flutter、SwiftUI、Jetpack Compose）甚至终端里各自用原生方式画出来。

主要的消息类型有 `createSurface`（创建界面）、`updateComponents`（更新组件树）、`updateDataModel`（更新数据）、`deleteSurface`（删除界面），用户在界面上的操作再以消息的形式发回 agent。

**特点**：

- **安全**：agent 只能使用目录里预先批准的组件，没有任意代码执行，适合跨信任边界的场景，比如第三方 agent 给你的应用画界面。
- **原生一致**：界面完全是宿主自己的组件，风格、无障碍、性能都由宿主掌控。
- **表达力受限于目录**：目录里没有的组件就画不出来。需要高度定制的交互，还是 iframe 更灵活。
- **它也不是传输协议**。A2UI 消息可以通过 A2A、AG-UI 等不同通道传输。

## AG-UI：管道本身

回到 AG-UI。它在这个图景里的角色是**运行时管道**：

- 文字、推理、工具调用的**流式传输**；
- **前端工具**（agent 调用应用提供的功能）和**中断恢复**（人在回路中）；
- agent 和应用之间的**共享状态**（快照 + JSON Patch）；
- 运行的生命周期、取消、token 用量、子 agent 归属。

这些都是 MCP Apps 和 A2UI **不管**的事情。反过来，AG-UI 也不规定界面长什么样：你可以用 AG-UI 的前端工具和共享状态自己画界面（CopilotKit 的做法），也可以在 AG-UI 的流里传 A2UI 消息，或者展示 MCP Apps 的界面。

## 三者对比

| | AG-UI | MCP Apps | A2UI |
| - | - | - | - |
| 本质 | 运行时交互协议 | MCP 扩展：工具附带的交互界面 | 声明式 UI 描述格式 |
| 发起方 | CopilotKit | MCP 社区（Anthropic、OpenAI、MCP-UI） | Google |
| 连接的两端 | agent 后端 ↔ 前端应用 | MCP 服务器的界面 ↔ 宿主 | agent ↔ 渲染器 |
| 界面从哪来 | 不规定 | 服务器提供的 HTML，iframe 沙箱 | 客户端组件目录，原生渲染 |
| 传输 | HTTP + SSE / Protobuf | 界面与宿主间用 `postMessage` 上的 JSON-RPC | 不规定（A2A、AG-UI 等） |
| 最适合 | 自己做 agent 应用的前端 | 让工具在各种 AI 宿主里都有界面 | 跨平台、跨信任边界的原生界面 |

## 那么，单独一层 UI 协议还有必要吗？

回到 Thoughtworks 提出的问题。我的看法是：**要看你站在哪一边。**

**如果你是工具或服务的提供方**，想让自己的功能出现在 Claude、ChatGPT、Copilot 这些现成的 AI 宿主里，那 MCP + MCP Apps 基本就够了。宿主已经负责了 agent 和用户之间的一切，你只需要提供工具和它的界面。这正是 Thoughtworks 说的"UI 和工具一起打包进 MCP"的趋势，它确实让很多场景不再需要单独的 UI 协议。

**如果你在做自己的 agent 应用**，也就是说你自己就是那个"宿主"，情况就不一样了。你需要：

- 把某个框架（LangGraph、ADK、Mastra……）写的 agent 接到自己的前端；
- 流式展示文字和推理；
- 让 agent 调用前端功能、在关键步骤暂停等用户确认；
- 让 agent 和用户在同一份状态上协作。

这些恰恰是 MCP Apps 不管的部分，而 AG-UI 正是为它设计的。MCP 描述的是"agent 怎么用工具"，它的宿主（Claude Desktop、ChatGPT）内部怎么把 agent 接到界面上，MCP 并不规定。AG-UI 填的就是这个空白：**它是"自建宿主"的协议**。

换句话说，MCP Apps 让"工具的界面"标准化，AG-UI 让"agent 的界面连接"标准化，A2UI 让"界面的描述"标准化。三者的重叠比名字看起来小得多。

真正值得观察的是两个趋势：

1. **A2UI 和 MCP Apps 代表了生成式 UI 的两种路线**：声明式数据 + 原生组件，还是任意 HTML + 沙箱。前者安全一致但表达力有限，后者灵活但和宿主隔离。很可能长期共存：通用宿主用 iframe 兼容一切，品牌要求高的应用用声明式组件。
2. **AG-UI 能否成为"自建 agent 应用"的事实标准**。从 1.0 规范、主流框架的集成、AWS 和微软的支持来看，它目前在这个位置上没有明显的竞争对手。

## 小结

- AG-UI 是**管道**，MCP Apps 和 A2UI 是**界面**。不是三选一，可以组合使用。
- MCP Apps：工具自带 HTML 界面，跑在宿主的 iframe 沙箱里，适合让工具出现在各种现成的 AI 宿主中。
- A2UI：agent 只发声明式数据，客户端用原生组件渲染，安全、一致，但受限于组件目录。
- AG-UI：如果你在自己搭 agent 应用的前端，它解决的流式、前端工具、中断恢复、共享状态这些问题，其他两个规范都不管。

## 参考

- [AG-UI：MCP, A2A, and AG-UI](https://docs.ag-ui.com/agentic-protocols)
- [AG-UI：Generative UI](https://docs.ag-ui.com/concepts/generative-ui-specs)
- [SEP-1865：MCP Apps](https://modelcontextprotocol.io/seps/1865-mcp-apps-interactive-user-interfaces-for-mcp)
- [MCP Apps 规范（2026-01-26）](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx)
- [MCP Apps 发布博客](https://blog.modelcontextprotocol.io/posts/2025-11-21-mcp-apps/)
- [A2UI 官网](https://a2ui.org) / [A2UI Messages](https://a2ui.org/concepts/messages/)
- [Thoughtworks 技术雷达：AG-UI](https://www.thoughtworks.com/radar/platforms/ag-ui-protocol)
