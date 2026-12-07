---
weight: 4
title: "MCP 协议系统学习（七）：动手实践"
date: 2026-12-07T07:21:00+08:00
lastmod: 2026-12-07T07:21:00+08:00
draft: false
author: "种树者"
description: "用官方 Python SDK 写一个读书笔记 MCP server，直接观察线上的 JSON-RPC 消息，用 MCP Inspector 调试，并接入 Claude Code"
images: []

tags: ["MCP", "AI", "Agent", "Python"]
categories: ["AI"]

lightgallery: true
---

前面六篇都在讲协议。这一篇动手：用官方 Python SDK 写一个小小的"读书笔记" MCP server，包含工具、资源、提示模板和一个需要用户确认的工具；然后绕开所有客户端，直接往 stdin 里写 JSON，看看线上的消息到底长什么样；最后用 MCP Inspector 调试，并接入 Claude Code。

<!--more-->

系列目录见 [总览]({{< relref "mcp-00-overview" >}})。本文的代码和输出都是我用 `mcp` 2.3.0（Python SDK）在 2026 年 12 月实际跑出来的，对应协议版本 2026-07-28。

## 准备环境

需要 Python 3.10 以上，以及 [uv](https://docs.astral.sh/uv/)（Python 的包管理工具，官方教程用它）。

```bash
# 安装 uv（macOS / Linux）
curl -LsSf https://astral.sh/uv/install.sh | sh

# 新建项目
uv init reading-notes
cd reading-notes
uv add "mcp[cli]"
```

注意官方文档要求 Python SDK **2.0.0 以上**。1.x 版本的 API 不一样（比如服务端类叫 `FastMCP`），网上很多教程是按 1.x 写的。

## 完整代码

新建 `server.py`：

```python
"""一个极简的“读书笔记” MCP server，演示 Tools / Resources / Prompts。"""
import logging
from typing import Annotated

from pydantic import BaseModel
from mcp.server import MCPServer
from mcp.server.mcpserver import Elicit, Resolve
from mcp.server.mcpserver.exceptions import ResourceNotFoundError, ToolError

logging.basicConfig(level=logging.INFO)  # 默认写到 stderr，不会污染 stdout
logger = logging.getLogger(__name__)

mcp = MCPServer("reading-notes")

NOTES: dict[str, list[str]] = {
    "围城": ["婚姻是一座围城，城外的人想进去，城里的人想出来。"],
}


class AddNoteResult(BaseModel):
    book: str
    total_notes: int


@mcp.tool()
def add_note(book: str, note: str) -> AddNoteResult:
    """给某本书添加一条读书笔记。

    Args:
        book: 书名
        note: 笔记内容
    """
    if not note.strip():
        raise ToolError("笔记内容不能为空")
    NOTES.setdefault(book, []).append(note)
    logger.info("added note to %s", book)
    return AddNoteResult(book=book, total_notes=len(NOTES[book]))


class Confirm(BaseModel):
    confirm: bool


def ask_confirm(book: str) -> Elicit[Confirm]:
    return Elicit(f"确定要删除《{book}》的全部笔记吗？", Confirm)


@mcp.tool()
def clear_notes(book: str, answer: Annotated[Confirm, Resolve(ask_confirm)]) -> str:
    """删除某本书的全部笔记（会先请用户确认）。

    Args:
        book: 书名
    """
    if not answer.confirm:
        return "已取消，笔记保留。"
    removed = len(NOTES.pop(book, []))
    return f"已删除《{book}》的 {removed} 条笔记。"


@mcp.resource("notes://{book}")
def read_notes(book: str) -> str:
    """读取某本书的全部笔记。"""
    if book not in NOTES:
        raise ResourceNotFoundError(f"没有《{book}》的笔记")
    return "\n".join(f"- {n}" for n in NOTES[book])


@mcp.prompt()
def summarize_book(book: str) -> str:
    """让模型基于笔记总结一本书。"""
    return f"请阅读资源 notes://{book} 中的笔记，用三句话总结《{book}》给我的启发。"


if __name__ == "__main__":
    mcp.run(transport="stdio")
```

逐段看一下：

- **`MCPServer("reading-notes")`**：创建 server，名字会出现在 `serverInfo` 里。
- **`@mcp.tool()`**：把函数注册成工具。SDK 根据**类型注解**生成 `inputSchema`，根据**返回类型**生成 `outputSchema`，根据 **docstring** 生成 `description`。所以 docstring 不是写给人看的注释，是写给模型看的工具说明，要认真写。
- **返回 Pydantic 模型**：`add_note` 返回 `AddNoteResult`，SDK 会同时生成 `structuredContent` 和一份 JSON 文本放进 `content`，正好符合规范"结构化内容也要附一份文本"的建议。
- **`ToolError`**：抛出它会变成 `isError: true` 的工具执行错误，而不是 JSON-RPC 协议错误，模型能看到错误信息并自我修正。
- **`Resolve` + `Elicit`**：`clear_notes` 的 `answer` 参数不由模型填写，而是由 `ask_confirm` 向用户征询得到。SDK 会自动把它变成[（四）交互模式]({{< relref "mcp-04-interaction-patterns" >}})讲的 MRTR 交互。
- **`@mcp.resource("notes://{book}")`**：URI 里有 `{book}`，所以它是一个**资源模板**。`ResourceNotFoundError` 会变成规范要求的 `-32602` 错误。
- **`@mcp.prompt()`**：注册提示模板，函数返回的字符串会变成一条 `user` 消息。
- **`logging`**：stdio server 绝不能往 stdout 打印东西。`logging` 默认写 stderr，是安全的。

## 不用客户端，直接看线上消息

stdio 传输就是"每行一条 JSON"，所以完全可以手写消息来测试。这是理解协议最直接的方式。写一个小脚本 `probe.py`：

```python
import json
import subprocess
import sys

META = {
    "io.modelcontextprotocol/protocolVersion": "2026-07-28",
    "io.modelcontextprotocol/clientInfo": {"name": "probe", "version": "0.1"},
    "io.modelcontextprotocol/clientCapabilities": {},
}

requests = [
    ("server/discover", {}),
    ("tools/list", {}),
    ("tools/call", {"name": "add_note", "arguments": {"book": "围城", "note": "方鸿渐的一生就是不断进出围城。"}}),
    ("tools/call", {"name": "add_note", "arguments": {"book": "围城", "note": "  "}}),
    ("resources/templates/list", {}),
    ("resources/read", {"uri": "notes://围城"}),
    ("prompts/get", {"name": "summarize_book", "arguments": {"book": "围城"}}),
]

proc = subprocess.Popen(
    [sys.executable, "server.py"],
    stdin=subprocess.PIPE, stdout=subprocess.PIPE, text=True,
)
for i, (method, params) in enumerate(requests, 1):
    msg = {"jsonrpc": "2.0", "id": i, "method": method, "params": {**params, "_meta": META}}
    proc.stdin.write(json.dumps(msg, ensure_ascii=False) + "\n")
    proc.stdin.flush()
    print(f"### {method}")
    print(json.dumps(json.loads(proc.stdout.readline()), ensure_ascii=False, indent=2))
proc.stdin.close()
proc.wait()
```

运行 `uv run probe.py`，下面是输出（每个结果里都有的 `_meta.serverInfo` 我省略了）。

### server/discover

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "cacheScope": "private",
    "capabilities": {
      "prompts": { "listChanged": true },
      "resources": { "listChanged": true, "subscribe": true },
      "tools": { "listChanged": true }
    },
    "resultType": "complete",
    "supportedVersions": ["2026-07-28"],
    "ttlMs": 0
  }
}
```

SDK 根据注册的内容自动声明了三种能力。缓存提示默认是 `ttlMs: 0`、`cacheScope: "private"`，也就是最保守的"不缓存、不共享"。

### tools/list

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "resultType": "complete",
    "tools": [
      {
        "name": "add_note",
        "description": "给某本书添加一条读书笔记。\n\nArgs:\n    book: 书名\n    note: 笔记内容\n",
        "inputSchema": {
          "type": "object",
          "properties": {
            "book": { "title": "Book", "type": "string" },
            "note": { "title": "Note", "type": "string" }
          },
          "required": ["book", "note"],
          "title": "add_noteArguments"
        },
        "outputSchema": {
          "type": "object",
          "properties": {
            "book": { "title": "Book", "type": "string" },
            "total_notes": { "title": "Total Notes", "type": "integer" }
          },
          "required": ["book", "total_notes"],
          "title": "AddNoteResult"
        }
      }
    ],
    "cacheScope": "private",
    "ttlMs": 0
  }
}
```

可以看到类型注解变成了 `inputSchema`，返回类型变成了 `outputSchema`。（这里列表里还会有 `clear_notes`，我省略了。）

### tools/call：成功

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [{ "type": "text", "text": "{\n  \"book\": \"围城\",\n  \"total_notes\": 2\n}" }],
    "isError": false,
    "resultType": "complete",
    "structuredContent": { "book": "围城", "total_notes": 2 }
  }
}
```

### tools/call：执行错误

传一个空白的 `note`，`ToolError` 变成了 `isError: true`，注意它仍然是一个 `result`，不是 `error`：

```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "content": [{ "type": "text", "text": "Error executing tool add_note: 笔记内容不能为空" }],
    "isError": true,
    "resultType": "complete"
  }
}
```

### resources/templates/list 和 resources/read

```json
{
  "resultType": "complete",
  "resourceTemplates": [
    { "name": "read_notes", "uriTemplate": "notes://{book}", "description": "读取某本书的全部笔记。", "mimeType": "text/plain" }
  ]
}
```

```json
{
  "resultType": "complete",
  "contents": [
    {
      "uri": "notes://围城",
      "mimeType": "text/plain",
      "text": "- 婚姻是一座围城，城外的人想进去，城里的人想出来。\n- 方鸿渐的一生就是不断进出围城。"
    }
  ]
}
```

读一本不存在的书，得到规范要求的 `-32602`：

```json
{ "jsonrpc": "2.0", "id": 1, "error": { "code": -32602, "message": "没有《不存在》的笔记", "data": { "uri": "notes://不存在" } } }
```

### prompts/get

```json
{
  "resultType": "complete",
  "description": "让模型基于笔记总结一本书。",
  "messages": [
    {
      "role": "user",
      "content": { "type": "text", "text": "请阅读资源 notes://围城 中的笔记，用三句话总结《围城》给我的启发。" }
    }
  ]
}
```

### 版本不对

把 `protocolVersion` 改成 `1999-01-01`：

```json
{
  "jsonrpc": "2.0",
  "id": 99,
  "error": {
    "code": -32022,
    "message": "Unsupported protocol version",
    "data": { "supported": ["2026-07-28"], "requested": "1999-01-01" }
  }
}
```

### 旧版客户端

这个 SDK 是"双代"实现。如果一个新启动的 server 进程收到的第一条消息是旧版的 `initialize`，它会按 2025-11-25 版的方式握手：

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "protocolVersion": "2025-11-25",
    "capabilities": { "...": "..." },
    "serverInfo": { "name": "reading-notes", "version": "" }
  }
}
```

但如果这个进程已经在用新版协议通信了，再发 `initialize` 就会被拒绝：

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "error": {
    "code": -32022,
    "message": "connection is serving the 2026-07-28 protocol; the initialize handshake is not accepted",
    "data": { "supported": ["2026-07-28"], "requested": "2025-11-25" }
  }
}
```

这和[（一）架构与基础协议]({{< relref "mcp-01-architecture" >}})讲的兼容规则一致：双代 server 根据客户端怎么"开场"来决定用哪一代协议。

### MRTR：需要确认的删除

`clear_notes` 的完整交互已经在[（四）交互模式]({{< relref "mcp-04-interaction-patterns" >}})里展示过了：没声明 `elicitation` 能力时得到 `-32021`；声明了就得到 `resultType: "input_required"` 和一段加密的 `requestState`；带着答案和 `requestState` 用新 id 重试，才得到最终结果。这里不再重复。值得注意的是 server 代码里完全看不到这些细节，SDK 全部处理好了。

## 用 MCP Inspector 调试

手写 JSON 适合理解协议，日常调试用官方的 [MCP Inspector](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector) 更方便。它需要 Node.js（22 以上的较新版本），用 `npx` 直接运行，不用安装：

```bash
# 图形界面（默认），会在浏览器里打开
npx @modelcontextprotocol/inspector uv run server.py

# 命令行模式，适合脚本和 CI
npx @modelcontextprotocol/inspector --cli uv run server.py --method tools/list

# 终端界面
npx @modelcontextprotocol/inspector --tui uv run server.py
```

图形界面里可以浏览工具、资源、提示模板，填参数调用，查看每条原始消息，也能测试征询（会弹出表单让你填）。

## 接入 Claude Code

用 `claude mcp add` 添加一个 stdio server，`--` 之后是启动命令：

```bash
claude mcp add reading-notes -- uv --directory /绝对路径/reading-notes run server.py
```

然后在 Claude Code 里运行 `/mcp` 可以查看连接状态和工具列表。试着说"帮我给《围城》加一条笔记：……"，Claude 会调用 `add_note`；说"把《围城》的笔记都删了"，会触发确认。

如果要接入远程 HTTP server：

```bash
claude mcp add --transport http my-remote https://example.com/mcp
```

Claude Desktop 则是在配置文件 `claude_desktop_config.json` 的 `mcpServers` 里添加：

```json
{
  "mcpServers": {
    "reading-notes": {
      "command": "uv",
      "args": ["--directory", "/绝对路径/reading-notes", "run", "server.py"]
    }
  }
}
```

注意 `command` 可能需要写 `uv` 的绝对路径（用 `which uv` 查看），路径也必须是绝对路径。

## 换成 Streamable HTTP

把最后一行改成：

```python
mcp.run(transport="streamable-http")
```

默认监听 `http://127.0.0.1:8000/mcp`（只绑 localhost，符合[（二）传输层]({{< relref "mcp-02-transports" >}})的安全建议）。用 curl 直接调用：

```bash
curl -s http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2026-07-28' \
  -H 'Mcp-Method: tools/call' \
  -H 'Mcp-Name: add_note' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"add_note","arguments":{"book":"活着","note":"人是为活着本身而活着。"},"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientCapabilities":{}}}}'
```

返回 `200` 和一个 JSON 结果。把 `Mcp-Name` 改成别的值，会得到 `400` 和 `-32020 HeaderMismatch`。注意这里**没有任何会话 ID**，每个请求都是独立的。

真要部署到公网，还需要加上[（五）授权与安全]({{< relref "mcp-05-auth-security" >}})讲的 OAuth 授权，SDK 的 `MCPServer` 也提供了相应的 `auth` 配置。

## 写好一个 MCP server 的几条经验

1. **工具描述是给模型看的**。说清楚工具做什么、什么时候该用、参数的格式和取值范围、有什么副作用。模型用不对工具，十有八九是描述没写好。
2. **工具不要太细也不要太粗**。与其把 REST API 的每个端点一比一映射成工具，不如按用户要完成的任务来设计。工具太多会挤占上下文，也会让模型选错。
3. **错误信息要可操作**。用 `isError: true` 返回"日期必须是 YYYY-MM-DD 格式"，比抛一个异常有用得多。
4. **结果要精简**。工具结果会进入模型上下文，返回几万行日志只会浪费 token。需要大量数据时，考虑分页参数，或者返回资源链接让客户端按需读取。
5. **有副作用的操作加确认**，可以用 Elicitation，也可以依赖 Host 的工具确认机制，同时标好注解（`readOnlyHint`、`destructiveHint`）。
6. **跨调用的状态用显式句柄**，并在每次调用时校验归属。
7. **stdio server 不要打印到 stdout**。

## 系列小结

到这里，MCP 的主要内容就讲完了。回顾一下：

- [（零）总览]({{< relref "mcp-00-overview" >}})：MCP 是 AI 应用和外部能力之间的标准接口，Host / Client / Server 三个角色。
- [（一）架构与基础协议]({{< relref "mcp-01-architecture" >}})：JSON-RPC 2.0，无状态，每个请求自带版本和能力，`server/discover`。
- [（二）传输层]({{< relref "mcp-02-transports" >}})：stdio 和 Streamable HTTP，请求头镜像，没有会话。
- [（三）服务端原语]({{< relref "mcp-03-server-primitives" >}})：Tools、Resources、Prompts，以及分页、补全、缓存。
- [（四）交互模式]({{< relref "mcp-04-interaction-patterns" >}})：MRTR、Elicitation、订阅、进度和取消。
- [（五）授权与安全]({{< relref "mcp-05-auth-security" >}})：OAuth 2.1 流程和常见攻击。
- [（六）扩展机制]({{< relref "mcp-06-extensions" >}})：Tasks、MCP Apps、Skills、Events。

要继续深入，最好的材料就是[规范原文](https://modelcontextprotocol.io/specification/2026-07-28)和 [TypeScript schema](https://github.com/modelcontextprotocol/specification/blob/main/schema/2026-07-28/schema.ts)（规范的唯一权威来源）。也推荐读一读各个 SEP，能看到每个设计背后的讨论和取舍。

## 参考资料

- [Build an MCP server](https://modelcontextprotocol.io/docs/2026-07-28/develop/build-server)
- [Python SDK](https://github.com/modelcontextprotocol/python-sdk)
- [MCP Inspector](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector)
- [Claude Code：连接 MCP](https://code.claude.com/docs/en/mcp)
