---
title: "Agent Client Protocol（二）：一次对话在协议里长什么样"
date: 2026-12-07T07:05:00+08:00
lastmod: 2026-12-07T07:05:00+08:00
draft: false
author: "种树者"
description: "按时间顺序拆解 ACP v1 的一次完整交互：初始化、会话、prompt turn、工具调用与授权、文件和终端、取消，以及 ACP v2 改了什么"
images: []

tags: ["AI Agent", "ACP", "协议"]
categories: ["AI"]

lightgallery: true
---

[上一篇]({{< relref "acp-1-overview.md" >}})讲了 ACP 是什么。这一篇按时间顺序，把用户在编辑器里和 agent 进行一次对话时，线上实际流动的消息一条条拆开来看。

本文以目前广泛部署的 **ACP v1** 为准，最后一节单独讲 v2 的变化。JSON 示例来自官方规范，个别字段有删减。

{{< admonition note "两个角色" >}}
- **Client**：驱动 agent 的一方，通常是编辑器，比如 Zed、JetBrains IDE。
- **Agent**：使用 LLM 自主修改代码的程序，比如 Claude Code、Codex CLI、Gemini CLI。

Agent 通常作为 Client 的子进程运行。
{{< /admonition >}}

## 0. 传输层：stdio 上的一行一条 JSON

ACP v1 只定义了一种标准传输方式 stdio：

- Client 把 agent 作为子进程启动；
- agent 从 stdin 读消息，往 stdout 写消息；
- **每条消息是一行 JSON，用 `\n` 分隔，消息内部不能有换行**；
- agent 可以往 stderr 写日志，但 stdout 上只能出现合法的 ACP 消息。

最后一条是自己写 agent 时最容易踩的坑：随手一个 `print("debug")` 就会把协议流弄坏。

消息格式是标准的 JSON-RPC 2.0，有两类：

- **请求（method）**：带 `id`，期待对方回一个 `result` 或 `error`；
- **通知（notification）**：不带 `id`，单向发送，不需要回复。

关键在于**双方都会发请求**。Client 调用 agent 的 `session/prompt`，agent 也会反过来调用 Client 的 `session/request_permission`。所以两边都要能同时处理"我发出去的请求的回复"和"对方发过来的请求"。

基于 HTTP 和 WebSocket 的远程传输目前还在提案（RFD）阶段。

## 1. 初始化：协商版本和能力

连接建立后，Client 必须先调用 `initialize`，告诉 agent 自己支持的最新协议版本和能力：

```json
{
  "jsonrpc": "2.0",
  "id": 0,
  "method": "initialize",
  "params": {
    "protocolVersion": 1,
    "clientCapabilities": {
      "fs": { "readTextFile": true, "writeTextFile": true },
      "terminal": true
    },
    "clientInfo": { "name": "my-client", "title": "My Client", "version": "1.0.0" }
  }
}
```

Agent 回复选定的版本和自己的能力：

```json
{
  "jsonrpc": "2.0",
  "id": 0,
  "result": {
    "protocolVersion": 1,
    "agentCapabilities": {
      "loadSession": true,
      "promptCapabilities": { "image": true, "audio": true, "embeddedContext": true },
      "mcpCapabilities": { "http": true, "sse": true }
    },
    "agentInfo": { "name": "my-agent", "title": "My Agent", "version": "1.0.0" },
    "authMethods": []
  }
}
```

几条规则值得记住：

- **版本号是一个整数**，只在有破坏性变更时才加一。Agent 支持 Client 请求的版本就原样返回，否则返回自己支持的最新版本；Client 不认这个版本就应该断开。
- **新增能力不算破坏性变更**。所以双方都必须把对方**没有声明的能力一律当作不支持**。比如 Client 没声明 `fs.readTextFile`，agent 就绝对不能调用 `fs/read_text_file`。
- 能力是双向的：Client 声明自己能提供文件系统、终端；agent 声明自己能否恢复会话、prompt 里能否带图片音频、能连哪种传输方式的 MCP 服务器。
- 如果 agent 需要登录，会在 `authMethods` 里列出登录方式，Client 走完 `authenticate` 之后才能创建会话。

## 2. 会话：一个对话一个 session

初始化之后，Client 用 `session/new` 创建会话，带上两样东西：**工作目录**和**MCP 服务器列表**：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "session/new",
  "params": {
    "cwd": "/home/user/project",
    "mcpServers": [
      { "name": "filesystem", "command": "/path/to/mcp-server", "args": ["--stdio"], "env": [] }
    ]
  }
}
```

```json
{ "jsonrpc": "2.0", "id": 1, "result": { "sessionId": "sess_abc123def456" } }
```

这里能看出 ACP 和 MCP 的分工：**MCP 服务器是用户在编辑器里配的，编辑器只负责把配置交给 agent，由 agent 自己去连**。这样用户在编辑器里配一次 MCP，换哪个 agent 都能用上。

一个连接可以同时开多个会话，也就是在同一个 agent 进程里并行跑几条对话。

如果 agent 声明了 `loadSession` 能力，Client 还可以用 `session/load` 恢复历史会话。agent 会先用 `session/update` 通知把整段历史**重放**一遍，Client 据此重建界面，然后才返回 `session/load` 的响应。

## 3. Prompt turn：一轮对话的完整生命周期

这是协议的核心。一个 prompt turn 从用户发消息开始，到 agent 完成回复结束：

{{< mermaid >}}
sequenceDiagram
    participant C as Client
    participant A as Agent
    C->>A: session/prompt（用户消息）
    loop 直到模型不再调用工具
        A-->>C: session/update（plan）
        A-->>C: session/update（agent_message_chunk）
        opt 模型要求调用工具
            A-->>C: session/update（tool_call, pending）
            opt 需要授权
                A->>C: session/request_permission
                C-->>A: 用户的选择
            end
            A-->>C: session/update（tool_call_update, in_progress）
            A-->>C: session/update（tool_call_update, completed）
        end
    end
    A-->>C: session/prompt 响应（stopReason）
{{< /mermaid >}}

### 3.1 用户消息

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "session/prompt",
  "params": {
    "sessionId": "sess_abc123def456",
    "prompt": [
      { "type": "text", "text": "Can you analyze this code for potential issues?" },
      {
        "type": "resource",
        "resource": {
          "uri": "file:///home/user/project/main.py",
          "mimeType": "text/x-python",
          "text": "def process_data(items):\n    for item in items:\n        print(item)"
        }
      }
    ]
  }
}
```

`prompt` 是一个**内容块（ContentBlock）数组**。ACP 的内容块是 MCP 内容块的超集，可以是文本、图片、音频、资源链接，或者像上面这样直接内嵌文件内容（用户在编辑器里 @ 了一个文件时就是这样）。图片、音频、内嵌资源都需要 agent 在初始化时声明对应的 `promptCapabilities`。

注意，这个请求**会一直挂着，直到这一轮结束**才返回。中间的一切都通过通知传递。

### 3.2 session/update：agent 往界面推的一切

agent 用 `session/update` 通知把各种东西推给 Client，用 `sessionUpdate` 字段区分类型。常用的有：

| `sessionUpdate` | 作用 |
| - | - |
| `agent_message_chunk` | agent 回复的一段流式文本 |
| `agent_thought_chunk` | 模型思考过程的一段流式文本 |
| `user_message_chunk` | 用户消息，主要用于恢复会话时重放 |
| `tool_call` / `tool_call_update` | 新的工具调用 / 工具调用状态或结果的变化 |
| `plan` | agent 的执行计划（一个带状态的待办列表） |
| `available_commands_update` | agent 支持的斜杠命令变了 |
| `current_mode_update` | 会话模式变了，比如从"询问"切到"写代码" |
| `usage_update` | 上下文窗口用量和累计花费 |

还有一些较新的、需要 Client 声明对应能力才能发的类型，比如子 agent、上下文压缩（compaction）、面向用户的提示（notice）等。

一个计划长这样，Client 通常把它渲染成一个带勾选状态的清单：

```json
{
  "jsonrpc": "2.0",
  "method": "session/update",
  "params": {
    "sessionId": "sess_abc123def456",
    "update": {
      "sessionUpdate": "plan",
      "entries": [
        { "content": "Check for syntax errors", "priority": "high", "status": "pending" },
        { "content": "Identify potential type issues", "priority": "medium", "status": "pending" }
      ]
    }
  }
}
```

每次更新计划都要发**完整的列表**，Client 直接整体替换。

### 3.3 工具调用：报告、授权、执行

**ACP 里的工具由 agent 自己执行**，协议只负责让 Client 看见并参与控制。一个工具调用的生命周期是：

**第一步，报告。** 模型决定调用工具时，agent 发一个 `tool_call`：

```json
{
  "sessionUpdate": "tool_call",
  "toolCallId": "call_001",
  "title": "Reading configuration file",
  "kind": "read",
  "status": "pending"
}
```

`kind` 告诉 Client 这是哪一类操作，方便选图标和展示方式：`read`、`edit`、`delete`、`move`、`search`、`execute`、`think`、`fetch`、`switch_mode`、`other`。

**第二步，请求授权（可选）。** 对于有风险的操作，agent 调用 Client 的 `session/request_permission`，给出几个选项：

```json
{
  "jsonrpc": "2.0",
  "id": 5,
  "method": "session/request_permission",
  "params": {
    "sessionId": "sess_abc123def456",
    "toolCall": { "toolCallId": "call_001" },
    "options": [
      { "optionId": "allow-once", "name": "Allow once", "kind": "allow_once" },
      { "optionId": "reject-once", "name": "Reject", "kind": "reject_once" }
    ]
  }
}
```

选项的 `kind` 有四种：`allow_once`、`allow_always`、`reject_once`、`reject_always`。Client 把选项展示给用户，再回复用户的选择：

```json
{ "jsonrpc": "2.0", "id": 5, "result": { "outcome": { "outcome": "selected", "optionId": "allow-once" } } }
```

一个容易误解的设计：**"总是允许"由 agent 记住，而不是 Client**。用户选了 `allow_always` 之后，由 agent 决定这个许可的范围（某个工具、某条命令还是某个目录）和有效期，之后就不再问。`kind` 只是给 Client 的 UI 提示，范围应该写在选项的 `name` 里让用户看清楚。

**第三步，执行并更新状态。** agent 执行工具时发 `tool_call_update`，只需要带变化的字段：

```json
{
  "sessionUpdate": "tool_call_update",
  "toolCallId": "call_001",
  "status": "completed",
  "content": [
    { "type": "content", "content": { "type": "text", "text": "Found 3 configuration files..." } }
  ]
}
```

状态依次是 `pending` → `in_progress` → `completed` 或 `failed`。

工具调用的 `content` 除了普通内容块，还有两种编程场景专用的类型：

- **diff**：给出文件路径、旧内容、新内容，Client 据此渲染一个可审阅的 diff。

  ```json
  { "type": "diff", "path": "/home/user/project/src/config.json",
    "oldText": "{\n  \"debug\": false\n}", "newText": "{\n  \"debug\": true\n}" }
  ```

- **terminal**：引用一个用 `terminal/create` 创建的终端，Client 实时显示它的输出。

另外，工具调用可以带 `locations`（文件路径和行号），Client 可以据此实现"跟随 agent"：agent 读到哪个文件，编辑器就跳到哪里。

### 3.4 结束：stop reason

模型回复完、不再请求工具时，agent 返回最初那个 `session/prompt` 请求的响应：

```json
{ "jsonrpc": "2.0", "id": 2, "result": { "stopReason": "end_turn" } }
```

`stopReason` 有五种：

| 值 | 含义 |
| - | - |
| `end_turn` | 模型正常结束 |
| `max_tokens` | 达到 token 上限 |
| `max_turn_requests` | 这一轮里调用模型的次数超过上限 |
| `refusal` | agent 拒绝继续 |
| `cancelled` | Client 取消了这一轮 |

## 4. Client 提供的能力：文件和终端

agent 一般能自己读写文件、跑命令，为什么还要让 Client 提供？因为编辑器知道 agent 不知道的东西：

- **`fs/read_text_file`** 能读到编辑器里**还没保存**的内容；
- **`fs/write_text_file`** 让编辑器知道哪些文件被 agent 改了，可以实时刷新、记录修改；
- **`terminal/*`** 让命令跑在编辑器的终端里，用户能直接看到输出。

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "fs/read_text_file",
  "params": { "sessionId": "sess_abc123def456", "path": "/home/user/project/src/main.py", "line": 10, "limit": 50 }
}
```

终端是一组方法：`terminal/create` 启动命令，`terminal/output` 取输出，`terminal/wait_for_exit` 等它退出，`terminal/kill` 杀掉进程，`terminal/release` 释放终端。

这些方法都是**可选能力**，agent 调用前必须确认 Client 在 `initialize` 时声明过。另外，协议规定所有文件路径必须是**绝对路径**，行号从 1 开始。

## 5. 取消

用户点了"停止"，Client 发一个 `session/cancel` **通知**（不是请求，没有回复）：

```json
{ "jsonrpc": "2.0", "method": "session/cancel", "params": { "sessionId": "sess_abc123def456" } }
```

之后双方各有责任：

- Client 应该立刻把这一轮所有未完成的工具调用在界面上标为已取消，并且**必须**对所有还挂着的授权请求回复 `cancelled`；
- agent 要尽快停下所有操作，把剩下的更新发完，然后用 `stopReason: "cancelled"` 响应原来的 `session/prompt`。

规范特别强调：底层 API 因为中断而抛出的异常，agent 必须捕获并转成 `cancelled`，而不是返回一个错误。这样 Client 才能可靠地确认"取消成功了"。

## 6. 其他值得知道的功能

- **会话模式（Session Modes）**：agent 可以声明几种模式，比如"只问不改""计划模式""自动写代码"，Client 用 `session/set_mode` 切换。
- **斜杠命令**：agent 通过 `available_commands_update` 告诉 Client 它支持哪些 `/命令`，Client 在输入框里提供补全。
- **会话配置项（Config Options）**：更通用的配置选择器，比如切换模型。
- **Elicitation**：agent 向用户请求结构化输入（表单），概念借鉴自 MCP。
- **扩展机制**：任何对象都可以带 `_meta` 字段放自定义数据；方法名以下划线开头（如 `_myeditor/open_panel`）的是自定义方法；自定义能力也在 `initialize` 时通过 `_meta` 声明。

## 7. ACP v2 改了什么

v2 目前是 **Preview** 状态：可以在上面开发，但还没冻结。官方建议所有实现**同时支持 v1 和 v2**，每个连接在 `initialize` 时协商用哪个。官方 TypeScript SDK 的默认入口仍然是 v1，v2 放在 `experimental/v2` 下。

v2 是一次"整合"版本，迁移指南里总结了最重要的五点：

1. **`session/prompt` 的响应不再代表这一轮结束**。它只表示"用户消息已经插入会话"，返回这条消息的 `messageId`。进度和结束改用新的 `state_update` 通知表示，状态有 `running`、`idle`、`requires_action`。这样一来，排队发消息、多个 Client 看同一个会话、后台任务这些场景都好表达了。
2. **更新变成 upsert**。消息和工具调用都按 ID 打补丁：省略的字段不变，`null` 表示清空，有值表示替换。`tool_call` 被去掉了，第一个 `tool_call_update` 就会创建工具调用。
3. **Client 提供的文件系统、终端执行、会话模式这三组 API 都被删除了**。理由是除了少数 IDE，这些方法实现得很不一致，agent 反正也得自己实现一套。Client 想把文件或命令执行能力提供给 agent，改为通过 `session/new` 传一个 **MCP 服务器**。会话模式合并进了配置项。
4. **能力重新组织**。双方都用统一的 `capabilities` 和 `info` 字段，支持标记从布尔值改成对象。
5. **几乎所有枚举和联合类型都可以扩展**。收到不认识的值时要能容忍，以下划线开头的值留给自定义。

另外，`session/load` 被 `session/resume` 取代，`authenticate` 改名为 `auth/login`。

第 3 点很值得玩味：v1 时 ACP 自己定义了一套"编辑器给 agent 提供工具"的接口，到了 v2 干脆交给 MCP 去做。**ACP 越来越专注于"会话和界面"，把"工具"彻底让给 MCP**，两个协议的边界因此更清楚了。

## 小结

把 ACP v1 的一次交互压缩成一句话：**Client 初始化并开会话，把用户消息发给 agent；agent 用一串 `session/update` 通知把计划、文字、工具调用实时推给 Client，需要授权或文件时反过来请求 Client，最后用 stop reason 结束这一轮。**

[下一篇]({{< relref "acp-3-hands-on.md" >}})我们只用 Python 标准库，从零写一个能接进编辑器的 ACP agent。

## 参考

- [ACP v1 Overview](https://agentclientprotocol.com/protocol/v1/overview)
- [Initialization](https://agentclientprotocol.com/protocol/v1/initialization)
- [Session Setup](https://agentclientprotocol.com/protocol/v1/session-setup)
- [Prompt Turn](https://agentclientprotocol.com/protocol/v1/prompt-turn)
- [Tool Calls](https://agentclientprotocol.com/protocol/v1/tool-calls)
- [File System](https://agentclientprotocol.com/protocol/v1/file-system) / [Terminals](https://agentclientprotocol.com/protocol/v1/terminals)
- [Migrating from v1（v2 迁移指南）](https://agentclientprotocol.com/protocol/v2/migration)
