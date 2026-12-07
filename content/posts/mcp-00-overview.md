---
weight: 4
title: "MCP 协议系统学习（零）：总览"
date: 2026-12-07T07:00:00+08:00
lastmod: 2026-12-07T07:00:00+08:00
draft: false
author: "种树者"
description: "MCP 系列的开篇：MCP 要解决什么问题、核心概念地图、一次完整调用的全过程，以及整个系列的阅读路线"
images: []

tags: ["MCP", "AI", "Agent"]
categories: ["AI"]

lightgallery: true
---

这是「MCP 协议系统学习」系列的开篇（编号为零）。这一篇不追求细节，而是先把 MCP 的全貌画出来：它要解决什么问题、有哪些角色、能传递什么东西、一次调用在线上到底长什么样。后面的每一篇再分别深入一个部分。

<!--more-->

{{< admonition note "关于版本" >}}
本系列以 **2026-07-28** 版规范为准（这是写作时，即 2026 年 12 月的当前版本）。这一版改动很大：去掉了 `initialize` 握手和会话，协议变成了无状态的。网上很多资料还是按旧版（2025-11-25 及更早）写的，读的时候要注意区分。遇到新旧版差异的地方，我会特别标出来。
{{< /admonition >}}

## 系列目录

| 篇目 | 内容 |
| - | - |
| （零）总览 | 本篇 |
| [（一）架构与基础协议]({{< relref "mcp-01-architecture" >}}) | JSON-RPC 消息、`_meta`、无状态、`server/discover`、版本协商、错误码 |
| [（二）传输层]({{< relref "mcp-02-transports" >}}) | stdio 与 Streamable HTTP，以及旧传输的兼容 |
| [（三）服务端原语]({{< relref "mcp-03-server-primitives" >}}) | Tools、Resources、Prompts，以及分页、补全、缓存 |
| [（四）交互模式]({{< relref "mcp-04-interaction-patterns" >}}) | MRTR、Elicitation、订阅、进度与取消，以及被废弃的 Sampling/Roots/Logging |
| [（五）授权与安全]({{< relref "mcp-05-auth-security" >}}) | OAuth 2.1 授权流程和常见攻击 |
| [（六）扩展机制]({{< relref "mcp-06-extensions" >}}) | Extensions 框架，Tasks、MCP Apps、Skills、Events 等官方扩展 |
| [（七）动手实践]({{< relref "mcp-07-hands-on" >}}) | 用 Python SDK 写一个 server，用 Inspector 调试，接入 Claude Code |

如果你只想快速上手，可以读完本篇直接跳到[（七）动手实践]({{< relref "mcp-07-hands-on" >}})；如果想真正理解协议，建议按顺序读。

## MCP 要解决什么问题

大模型本身只会"读文字、写文字"。要让它查数据库、读文件、调 GitHub API，就得由应用（Claude Desktop、Claude Code、Cursor、VS Code 等）帮它把这些能力接进来。

没有统一标准的时候，情况是这样的：有 M 个 AI 应用、N 个外部系统，每个应用都要给每个系统单独写一遍集成，总共 M×N 份代码。每个应用定义工具的格式不一样，同一个"GitHub 集成"要写好几遍。

MCP（Model Context Protocol，模型上下文协议）做的事情很简单：**定义一个标准接口**。外部系统只要实现一次 MCP server，所有支持 MCP 的应用都能用；应用只要实现一次 MCP client，就能连所有 MCP server。M×N 变成 M+N。

{{< mermaid >}}
graph LR
    subgraph "没有 MCP：M×N"
        A1[Claude] --- G1[GitHub]
        A1 --- D1[数据库]
        A2[IDE] --- G1
        A2 --- D1
        A3[其他应用] --- G1
        A3 --- D1
    end
{{< /mermaid >}}

{{< mermaid >}}
graph LR
    subgraph "有 MCP：M+N"
        B1[Claude] --- P((MCP))
        B2[IDE] --- P
        B3[其他应用] --- P
        P --- S1[GitHub server]
        P --- S2[数据库 server]
    end
{{< /mermaid >}}

官方常用的比喻是"AI 应用的 USB-C 接口"。如果你熟悉编辑器生态，另一个更贴切的类比是 LSP（Language Server Protocol）：LSP 让"每种语言 × 每个编辑器"的组合问题变成了"每种语言写一个 language server"。MCP 对 AI 应用和外部能力做的是同一件事。

MCP 由 Anthropic 在 2024 年 11 月开源发布，之后被 OpenAI、Google、Microsoft 等厂商的产品广泛采用，现在由 Linux 基金会旗下的 Agentic AI Foundation（AAIF）托管，按社区流程（SEP，Specification Enhancement Proposal）演进。

## 三个角色：Host、Client、Server

MCP 里有三个角色，初学时最容易混淆的是 Host 和 Client：

- **Host（宿主）**：用户直接使用的 AI 应用，比如 Claude Desktop、Claude Code、VS Code。它负责和大模型打交道、管理用户授权、决定把哪些上下文交给模型。
- **Client（客户端）**：Host 内部的一个连接器组件。**每个 Client 只连一个 Server**，Host 要连三个 server 就会创建三个 Client。
- **Server（服务端）**：对外提供能力的程序，比如文件系统 server、GitHub server、数据库 server。它可以是本机的一个子进程（本地 server），也可以是远程的 HTTP 服务（远程 server）。

{{< mermaid >}}
graph TB
    subgraph "Host：AI 应用（如 Claude Code）"
        LLM[大模型调用]
        C1[Client 1]
        C2[Client 2]
        C3[Client 3]
    end
    C1 -->|stdio| S1[文件系统 server<br/>本地子进程]
    C2 -->|stdio| S2[Git server<br/>本地子进程]
    C3 -->|Streamable HTTP| S3[Sentry server<br/>远程服务]
{{< /mermaid >}}

这个设计有一个重要的安全含义：**server 之间互相看不见，也看不到完整对话**。只有 Host 知道全部上下文，由它决定给每个 server 看什么。规范把这一点写进了设计原则里。

## 协议分两层

- **数据层（Data layer）**：基于 JSON-RPC 2.0，定义"说什么"：有哪些方法（`tools/list`、`tools/call`……）、参数和返回值长什么样、版本和能力怎么声明。
- **传输层（Transport layer）**：定义"怎么传"：消息怎么分帧、怎么取消请求、HTTP 下怎么做授权。标准传输有两种：
  - **stdio**：Host 把 server 作为子进程启动，通过标准输入输出逐行交换 JSON。适合本地 server。
  - **Streamable HTTP**：每条消息是一个 HTTP POST，响应可以是一个 JSON，也可以是一个 SSE 流。适合远程 server。

同一套数据层消息，在两种传输上语义完全一样。[（一）架构与基础协议]({{< relref "mcp-01-architecture" >}})讲数据层，[（二）传输层]({{< relref "mcp-02-transports" >}})讲传输层。

## Server 能提供什么：三大原语

MCP server 通过三种"原语"（primitive）向 Host 提供能力。区分它们的关键是**谁来决定什么时候用**：

| 原语 | 由谁控制 | 是什么 | 例子 |
| - | - | - | - |
| **Tools（工具）** | 模型 | 可以被模型调用的函数，可能有副作用 | 查天气、发 PR、执行 SQL |
| **Resources（资源）** | 应用 | 用 URI 标识的数据，供应用挑选放进上下文 | 文件内容、数据库表结构 |
| **Prompts（提示模板）** | 用户 | 预先写好的提示词模板，用户主动选择 | 斜杠命令，如 `/code_review` |

表里说 Tools“可能有副作用”，这里的**副作用（side effect）**沿用编程里的说法：调用除了返回一个结果，还会**改变外部世界的状态**。比如“发 PR”会在 GitHub 上真的创建一个 PR，“执行 SQL”可能改掉数据库里的数据，“发邮件”发出去就收不回来。相反，“查天气”只是读数据，调用多少次都不会改变任何东西，就是没有副作用的。

这个区别很重要：没有副作用的工具，模型调错了也没什么损失；有副作用的工具一旦调错，后果可能无法撤销。所以 Host 通常会在调用有副作用的工具前让用户确认，规范也为工具定义了 `readOnlyHint`、`destructiveHint` 这类注解来标明这一点，详见[（三）服务端原语]({{< relref "mcp-03-server-primitives" >}})。相比之下，Resources 只用来读数据，按设计就不应该有副作用。

实际上 Tools 是用得最多的。很多人说"给 Claude 装一个 MCP"，指的基本就是给它加一组工具。[（三）服务端原语]({{< relref "mcp-03-server-primitives" >}})会详细讲这三种原语。

## Client 能提供什么

反过来，server 有时也需要 client 帮忙。当前规范里，client 侧的主要能力是：

- **Elicitation（征询）**：server 在处理请求时，请 client 向用户要一些信息，比如"确定要删除吗？"或者"请选择部署环境"。

旧版规范里还有 **Sampling**（server 借用 client 的大模型生成文本）和 **Roots**（client 告诉 server 哪些目录是工作区），在 2026-07-28 版中都被标为**废弃**，[（四）交互模式]({{< relref "mcp-04-interaction-patterns" >}})会讲为什么。

## 一次完整的调用长什么样

假设用户在 Claude Code 里说"帮我查一下北京明天的天气"，而 Claude Code 连着一个天气 MCP server。整个过程如下：

{{< mermaid >}}
sequenceDiagram
    participant U as 用户
    participant H as Host (含 Client)
    participant M as 大模型
    participant S as 天气 MCP Server

    H->>S: server/discover（可选）
    S-->>H: 支持的版本、能力
    H->>S: tools/list
    S-->>H: 工具列表（这里只有 get_forecast 一个工具）
    U->>H: 北京明天天气怎么样？
    H->>M: 用户消息 + 可用工具列表
    M-->>H: 我要调用 get_forecast(city="北京")
    H->>S: tools/call get_forecast
    S-->>H: 结果：晴，-3~8℃
    H->>M: 工具结果
    M-->>H: 北京明天晴，气温 -3 到 8 度……
    H-->>U: 显示回答
{{< /mermaid >}}

注意几点：

1. **大模型并不直接和 MCP server 通信**。模型只是"说"它想调用哪个工具，真正发请求的是 Host 里的 Client。所以 Host 可以在中间加一道"用户确认"。
2. **工具的描述和 `inputSchema` 是给模型看的**。模型能不能用对工具，很大程度上取决于 server 作者把描述写得好不好。

   `tools/list` 返回的是一个**工具列表**，server 有几个工具，列表里就有几项。每一项是一个工具的**定义**，最主要的三个字段是：`name`（工具名，调用时用它指定工具）、`description`（自然语言说明，告诉模型这个工具做什么、什么时候该用）、`inputSchema`（一个 JSON Schema，规定调用时 `arguments` 应该长什么样）。这三样是在**调用之前**就拿到的“说明书”，不是调用 `get_forecast` 的结果；调用的结果见下面的 `tools/call`。天气 server 对 `tools/list` 的响应大致如下：

   ```json
   {
     "jsonrpc": "2.0",
     "id": 1,
     "result": {
       "resultType": "complete",
       "tools": [
         {
           "name": "get_forecast",
           "description": "查询某个城市未来几天的天气预报。用户问到天气、气温、是否下雨时使用。",
           "inputSchema": {
             "type": "object",
             "properties": {
               "city": {
                 "type": "string",
                 "description": "城市名，如 北京、上海"
               },
               "days": {
                 "type": "integer",
                 "description": "预报天数，默认 1（只看明天）",
                 "minimum": 1,
                 "maximum": 7
               }
             },
             "required": ["city"]
           }
         }
       ]
     }
   }
   ```

   这个 `inputSchema` 说的是：参数是一个对象，`city` 是必填的字符串，`days` 是可选的 1 到 7 之间的整数。Host 把它连同描述一起交给模型，模型就知道该生成 `{"city": "北京"}` 这样的参数；如果模型生成了 `{"days": 30}`（缺 `city`、`days` 超范围），Client 或 server 可以按 schema 直接判定参数不合法。
3. 在线上，`tools/call` 就是一个普通的 JSON-RPC 请求。下面是它的真实样子（2026-07-28 版）：

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "get_forecast",
    "arguments": { "city": "北京" },
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": { "name": "ExampleClient", "version": "1.0.0" },
      "io.modelcontextprotocol/clientCapabilities": {}
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "resultType": "complete",
    "content": [{ "type": "text", "text": "北京明天：晴，-3~8℃" }],
    "isError": false
  }
}
```

`_meta` 里那几个字段是 2026-07-28 版新加的：**每个请求都自带协议版本和客户端能力**，这就是"无状态"的含义。[（一）架构与基础协议]({{< relref "mcp-01-architecture" >}})会详细解释。

## 版本演进

MCP 的版本号是日期，表示"最后一次做不兼容修改的日期"。主要版本：

| 版本 | 主要变化 |
| - | - |
| 2024-11-05 | 首个公开版本。stdio 和 HTTP+SSE 两种传输；tools/resources/prompts；sampling、roots |
| 2025-03-26 | 引入 **Streamable HTTP** 取代 HTTP+SSE；引入基于 OAuth 2.1 的授权框架；工具注解（annotations） |
| 2025-06-18 | 工具**结构化输出**（`outputSchema`/`structuredContent`）；引入 **Elicitation**；强化授权（MCP server 作为 OAuth 资源服务器） |
| 2025-11-25 | URL 模式 Elicitation；Client ID Metadata Documents；实验性的 Tasks；图标等 |
| **2026-07-28** | **无状态**：去掉 `initialize` 握手和会话，新增 `server/discover`；引入 Multi Round-Trip Requests（MRTR）；`subscriptions/listen`；缓存提示；正式的 Extensions 框架；废弃 Sampling/Roots/Logging |

旧版本里最核心的流程是"先 `initialize` 握手、协商版本和能力，然后在一个会话里收发消息"。2026-07-28 版把这一套整个拿掉了。如果你看到的资料里有 `initialize`、`Mcp-Session-Id`、`notifications/initialized`，那就是旧版。

为什么要改成无状态？简单说是为了**好部署**。有会话的协议要求同一个客户端的请求总是落到同一台服务器（粘性会话，sticky session，也叫 session affinity），或者在多台服务器之间共享会话状态，这在负载均衡、Serverless、多地域部署时都很麻烦。去掉会话之后，任何一台服务器都能独立处理任何一个请求，远程 MCP server 就能像普通的无状态 HTTP API 一样水平扩展。这一点贯穿了新版规范的几乎所有改动，后面几篇会反复看到。

## 小结

- MCP 是 AI 应用和外部能力之间的标准接口，把 M×N 的集成问题变成 M+N。
- 三个角色：Host（AI 应用）、Client（Host 里的连接器，1:1 连 server）、Server（能力提供方）。
- 两层：数据层（JSON-RPC 2.0）和传输层（stdio / Streamable HTTP）。
- Server 提供三种原语：Tools（模型控制）、Resources（应用控制）、Prompts（用户控制）。
- 当前版本 2026-07-28 是无状态协议：每个请求自带版本和能力，没有握手和会话。

下一篇：[MCP 协议系统学习（一）：架构与基础协议]({{< relref "mcp-01-architecture" >}})。

## 参考资料

- [MCP 规范 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28)
- [Architecture overview](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture)
- [Key Changes（2026-07-28 变更日志）](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
