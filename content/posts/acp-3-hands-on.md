---
title: "Agent Client Protocol（三）：用 Python 标准库写一个 ACP agent"
date: 2026-12-07T07:10:00+08:00
lastmod: 2026-12-07T07:10:00+08:00
draft: false
author: "种树者"
description: "不依赖任何 SDK，用 200 行 Python 实现一个能接进 Zed 的 ACP agent，再用官方 TypeScript SDK 验证它"
images: []

tags: ["AI Agent", "ACP", "协议", "Python"]
categories: ["AI"]

lightgallery: true
---

前两篇讲了 [ACP 是什么]({{< relref "acp-1-overview.md" >}}) 和 [协议的细节]({{< relref "acp-2-protocol.md" >}})。这一篇动手写一个 agent。

为了看清协议本身，我们**不用任何 SDK**，只用 Python 标准库直接收发 JSON-RPC。写完之后再用官方的 TypeScript SDK 当 Client 来驱动它，验证它确实符合协议。最后把它接进 Zed。

## 目标

做一个"TODO 扫描 agent"。它不调用 LLM（为了让例子能离线跑），但走完一个真实 agent 的全部流程：

1. 回应 `initialize` 和 `session/new`；
2. 收到 prompt 后，先推送一个**执行计划**；
3. 报告一个**工具调用**（读取所有 Python 文件），并在执行前**请求用户授权**；
4. 用户同意后，通过 Client 的 **`fs/read_text_file`** 读文件，这样能读到编辑器里没保存的内容；
5. 更新工具调用状态，带上找到的位置，让编辑器可以跳转；
6. 用**流式文本**汇报结果，最后返回 stop reason；
7. 支持**取消**。

把第 2 到 5 步里"找 TODO"换成"调用 LLM，按模型的要求执行工具"，就是一个真正的编程 agent 的骨架。

## 第一步：双向 JSON-RPC

ACP 的难点不在消息格式，而在**双向**：agent 既要响应 Client 的请求，又要在处理 `session/prompt` 的过程中向 Client 发请求（授权、读文件）并等待回复。

所以连接层要做三件事：

- 读到一条消息，判断它是**对方的请求**、**对方的通知**，还是**对我方请求的回复**（没有 `method` 字段的就是回复）；
- 对方的请求放到单独的任务里处理，这样处理 `session/prompt` 时还能继续读后续的消息；
- 自己发请求时记下 `id`，用一个 Future 等回复。

```python
#!/usr/bin/env python3
"""一个最小的 ACP agent：扫描工作目录里的 TODO 注释。

只用 Python 标准库，通过 stdin/stdout 说 ACP v1（换行分隔的 JSON-RPC 2.0）。
"""
import asyncio
import itertools
import json
import os
import sys
import uuid

PROTOCOL_VERSION = 1


class Connection:
    """负责收发 JSON-RPC 消息。双方都可以发请求，所以要自己维护请求 id。"""

    def __init__(self, reader):
        self.reader = reader
        self.ids = itertools.count(1)
        self.pending = {}  # 我们发出去、还在等回复的请求

    def _send(self, msg):
        # 一条消息一行，stdout 上不能出现任何其他内容（日志请写到 stderr）
        sys.stdout.write(json.dumps(msg, ensure_ascii=False) + "\n")
        sys.stdout.flush()

    def notify(self, method, params):
        self._send({"jsonrpc": "2.0", "method": method, "params": params})

    def reply(self, msg_id, result):
        self._send({"jsonrpc": "2.0", "id": msg_id, "result": result})

    def reply_error(self, msg_id, code, message):
        self._send({"jsonrpc": "2.0", "id": msg_id,
                    "error": {"code": code, "message": message}})

    async def request(self, method, params):
        msg_id = next(self.ids)
        fut = asyncio.get_running_loop().create_future()
        self.pending[msg_id] = fut
        self._send({"jsonrpc": "2.0", "id": msg_id, "method": method, "params": params})
        return await fut

    async def serve(self, agent):
        while line := await self.reader.readline():
            msg = json.loads(line)
            if "method" not in msg:  # 这是对我们某个请求的回复
                fut = self.pending.pop(msg["id"])
                if "error" in msg:
                    fut.set_exception(RuntimeError(msg["error"]["message"]))
                else:
                    fut.set_result(msg["result"])
            elif "id" in msg:  # 对方发来的请求
                asyncio.create_task(agent.handle_request(msg))
            else:  # 对方发来的通知
                agent.handle_notification(msg)
```

`serve` 里用 `asyncio.create_task` 处理请求是关键。如果直接 `await`，处理 `session/prompt` 时就读不到 Client 对授权请求的回复，整个程序会卡死。

另外注意 `_send` 里的注释：**stdout 是协议通道，只能写合法的 ACP 消息**。调试信息一律写到 stderr。

## 第二步：agent 逻辑

```python
class TodoAgent:
    def __init__(self):
        self.conn = None
        self.client_caps = {}
        self.sessions = {}  # sessionId -> cwd
        self.cancelled = set()

    async def handle_request(self, msg):
        method, params, msg_id = msg["method"], msg.get("params", {}), msg["id"]
        try:
            if method == "initialize":
                self.client_caps = params.get("clientCapabilities", {})
                result = {
                    "protocolVersion": PROTOCOL_VERSION,
                    "agentCapabilities": {"loadSession": False},
                    "agentInfo": {"name": "todo-agent", "version": "0.1.0"},
                    "authMethods": [],
                }
            elif method == "session/new":
                session_id = "sess_" + uuid.uuid4().hex[:8]
                self.sessions[session_id] = params["cwd"]
                result = {"sessionId": session_id}
            elif method == "session/prompt":
                result = await self.prompt(params["sessionId"])
            else:
                self.conn.reply_error(msg_id, -32601, f"Method not found: {method}")
                return
            self.conn.reply(msg_id, result)
        except Exception as e:  # 出错时按 JSON-RPC 规范回一个 error
            self.conn.reply_error(msg_id, -32603, str(e))

    def handle_notification(self, msg):
        if msg["method"] == "session/cancel":
            self.cancelled.add(msg["params"]["sessionId"])

    def update(self, session_id, update):
        self.conn.notify("session/update", {"sessionId": session_id, "update": update})

    def say(self, session_id, text):
        self.update(session_id, {
            "sessionUpdate": "agent_message_chunk",
            "content": {"type": "text", "text": text},
        })

    async def read_file(self, session_id, path):
        # 客户端支持 fs/read_text_file 时优先用它，这样能读到编辑器里还没保存的内容
        if self.client_caps.get("fs", {}).get("readTextFile"):
            resp = await self.conn.request("fs/read_text_file",
                                           {"sessionId": session_id, "path": path})
            return resp["content"]
        with open(path, encoding="utf-8") as f:
            return f.read()

    async def prompt(self, session_id):
        cwd = self.sessions[session_id]
        self.cancelled.discard(session_id)

        # 1. 先告诉客户端我们打算怎么做
        self.update(session_id, {"sessionUpdate": "plan", "entries": [
            {"content": "列出工作目录里的 Python 文件", "priority": "high", "status": "in_progress"},
            {"content": "读取文件并查找 TODO", "priority": "high", "status": "pending"},
        ]})

        files = sorted(
            os.path.join(root, name)
            for root, _, names in os.walk(cwd)
            for name in names if name.endswith(".py")
        )

        # 2. 报告一个工具调用，并在执行前请求用户许可
        call_id = "call_" + uuid.uuid4().hex[:6]
        self.update(session_id, {
            "sessionUpdate": "tool_call",
            "toolCallId": call_id,
            "title": f"读取 {len(files)} 个 Python 文件",
            "kind": "read",
            "status": "pending",
            "locations": [{"path": p} for p in files],
        })
        decision = await self.conn.request("session/request_permission", {
            "sessionId": session_id,
            "toolCall": {"toolCallId": call_id},
            "options": [
                {"optionId": "allow", "name": "允许这一次", "kind": "allow_once"},
                {"optionId": "reject", "name": "拒绝", "kind": "reject_once"},
            ],
        })
        outcome = decision["outcome"]
        if outcome["outcome"] == "cancelled" or session_id in self.cancelled:
            return {"stopReason": "cancelled"}
        if outcome.get("optionId") != "allow":
            self.update(session_id, {"sessionUpdate": "tool_call_update",
                                     "toolCallId": call_id, "status": "failed"})
            self.say(session_id, "好的，不读取文件。")
            return {"stopReason": "end_turn"}

        # 3. 执行工具，过程中更新状态
        self.update(session_id, {"sessionUpdate": "tool_call_update",
                                 "toolCallId": call_id, "status": "in_progress"})
        todos = []
        for path in files:
            if session_id in self.cancelled:
                return {"stopReason": "cancelled"}
            text = await self.read_file(session_id, path)
            for lineno, line in enumerate(text.splitlines(), start=1):
                if "TODO" in line:
                    todos.append((path, lineno, line.strip()))
        self.update(session_id, {
            "sessionUpdate": "tool_call_update",
            "toolCallId": call_id,
            "status": "completed",
            "content": [{"type": "content",
                         "content": {"type": "text", "text": f"找到 {len(todos)} 处 TODO"}}],
            "locations": [{"path": p, "line": n} for p, n, _ in todos],
        })
        self.update(session_id, {"sessionUpdate": "plan", "entries": [
            {"content": "列出工作目录里的 Python 文件", "priority": "high", "status": "completed"},
            {"content": "读取文件并查找 TODO", "priority": "high", "status": "completed"},
        ]})

        # 4. 用流式文本汇报结果
        self.say(session_id, f"共找到 {len(todos)} 处 TODO：\n\n")
        for path, lineno, line in todos:
            self.say(session_id, f"- `{os.path.relpath(path, cwd)}:{lineno}` {line}\n")
        return {"stopReason": "end_turn"}


async def main():
    loop = asyncio.get_running_loop()
    reader = asyncio.StreamReader(limit=16 * 1024 * 1024)
    await loop.connect_read_pipe(lambda: asyncio.StreamReaderProtocol(reader), sys.stdin)
    agent = TodoAgent()
    agent.conn = Connection(reader)
    await agent.conn.serve(agent)


if __name__ == "__main__":
    asyncio.run(main())
```

对照上一篇的协议细节，看几个地方：

- **`initialize`** 里记下 Client 的能力。之后读文件时先检查 `fs.readTextFile`，Client 没声明就自己读磁盘。这是 ACP 的硬性规则：没声明的能力一律当作不支持。
- **工具调用**先以 `pending` 状态报告，带上 `locations`，Client 可以在授权弹窗里列出要读的文件。
- **授权**的回复有两种：`selected` 加上 `optionId`，或者 `cancelled`。代码里只有明确选了 `allow` 才继续，其他情况都不执行，这也是规范的安全建议：不认识的结果不能当作同意。
- **取消**是一个通知，不需要回复。agent 记下被取消的会话，在下一个检查点停下，用 `cancelled` 作为 stop reason 返回。
- **计划**每次都发完整列表，Client 整体替换。

## 第三步：手动驱动一下

agent 就是一个读 stdin、写 stdout 的程序，可以直接用管道喂消息：

```bash
printf '%s\n' \
  '{"jsonrpc":"2.0","id":0,"method":"initialize","params":{"protocolVersion":1,"clientCapabilities":{}}}' \
  '{"jsonrpc":"2.0","id":1,"method":"session/new","params":{"cwd":"/tmp/acpproj","mcpServers":[]}}' \
  | python3 todo_agent.py
```

输出：

```json
{"jsonrpc": "2.0", "id": 0, "result": {"protocolVersion": 1, "agentCapabilities": {"loadSession": false}, "agentInfo": {"name": "todo-agent", "version": "0.1.0"}, "authMethods": []}}
{"jsonrpc": "2.0", "id": 1, "result": {"sessionId": "sess_d0a0e48d"}}
```

再往下发 `session/prompt` 就需要回答授权请求了，手动敲不太方便，所以下一步写一个 Client。

## 第四步：用官方 SDK 当 Client 验证

官方 TypeScript SDK（`@agentclientprotocol/sdk`）同时提供了 agent 端和 client 端。用它写一个测试 Client：启动 agent 子进程，处理授权请求和读文件请求，打印收到的更新。

```bash
npm install @agentclientprotocol/sdk
```

```js
// client.mjs
import { spawn } from "node:child_process";
import { Readable, Writable } from "node:stream";
import * as acp from "@agentclientprotocol/sdk";

const cwd = process.argv[2];
const answer = process.argv[3] ?? "allow";
const proc = spawn("python3", ["todo_agent.py"], { stdio: ["pipe", "pipe", "inherit"] });
const stream = acp.ndJsonStream(Writable.toWeb(proc.stdin), Readable.toWeb(proc.stdout));

const app = acp
  .client({ name: "test-client" })
  .onRequest(acp.methods.client.session.requestPermission, async ({ params }) => {
    console.log("[permission]", params.toolCall.toolCallId, params.options.map((o) => o.kind));
    return { outcome: { outcome: "selected", optionId: answer } };
  })
  .onRequest(acp.methods.client.fs.readTextFile, async ({ params }) => {
    const fs = await import("node:fs/promises");
    console.log("[fs/read_text_file]", params.path);
    return { content: await fs.readFile(params.path, "utf8") };
  })
  .onNotification(acp.methods.client.session.update, ({ params }) => {
    const u = params.update;
    if (u.sessionUpdate === "agent_message_chunk") process.stdout.write(u.content.text);
    else console.log("[update]", u.sessionUpdate, u.status ?? "", u.title ?? "");
  });

await app.connectWith(stream, async (ctx) => {
  const init = await ctx.request(acp.methods.agent.initialize, {
    protocolVersion: acp.PROTOCOL_VERSION,
    clientCapabilities: { fs: { readTextFile: true, writeTextFile: false } },
  });
  console.log("[initialize]", JSON.stringify(init));
  const { sessionId } = await ctx.request(acp.methods.agent.session.new, { cwd, mcpServers: [] });
  const res = await ctx.request(acp.methods.agent.session.prompt, {
    sessionId,
    prompt: [{ type: "text", text: "帮我找找 TODO" }],
  });
  console.log("\n[prompt result]", JSON.stringify(res));
});
proc.kill();
```

准备一个测试目录，里面放两个带 TODO 的文件：

```bash
mkdir -p /tmp/acpproj/pkg
printf 'def a():\n    # TODO: handle errors\n    pass\n' > /tmp/acpproj/main.py
printf 'x = 1  # TODO remove\n' > /tmp/acpproj/pkg/util.py
```

运行 `node client.mjs /tmp/acpproj`，用户选择"允许"时的输出：

```text
[initialize] {"protocolVersion":1,"agentCapabilities":{"loadSession":false},"agentInfo":{"name":"todo-agent","version":"0.1.0"},"authMethods":[]}
[update] plan
[update] tool_call pending 读取 2 个 Python 文件
[permission] call_85e38a [ 'allow_once', 'reject_once' ]
[update] tool_call_update in_progress
[fs/read_text_file] /tmp/acpproj/main.py
[fs/read_text_file] /tmp/acpproj/pkg/util.py
[update] tool_call_update completed
[update] plan
共找到 2 处 TODO：

- `main.py:2` # TODO: handle errors
- `pkg/util.py:1` x = 1  # TODO remove

[prompt result] {"stopReason":"end_turn"}
```

消息的顺序和上一篇的时序图完全一致：计划 → 工具调用（pending）→ 授权 → 执行中 → agent 反过来读文件 → 完成 → 流式文字 → stop reason。

运行 `node client.mjs /tmp/acpproj reject`，模拟用户拒绝：

```text
[update] plan
[update] tool_call pending 读取 2 个 Python 文件
[permission] call_b4c0ee [ 'allow_once', 'reject_once' ]
[update] tool_call_update failed
好的，不读取文件。
[prompt result] {"stopReason":"end_turn"}
```

我还测了取消：在授权回调里先发 `session/cancel` 通知，再回复 `{ outcome: { outcome: "cancelled" } }`，agent 返回 `{"stopReason":"cancelled"}`，和规范要求一致。

{{< admonition tip "官方还有兼容性测试" >}}
ACP 提供了一个 [Test Compatibility Kit](https://agentclientprotocol.com/libraries/testing)，可以系统地检查一个 agent 实现是否符合协议。真要发布自己的 agent，建议用它跑一遍。
{{< /admonition >}}

## 第五步：接进 Zed

在 Zed 的设置（`settings.json`）里加一个自定义 agent：

```json
{
  "agent_servers": {
    "TODO Agent": {
      "type": "custom",
      "command": "python3",
      "args": ["/absolute/path/to/todo_agent.py"],
      "env": {}
    }
  }
}
```

也可以从 Agent 设置页的 External Agents 里点 Add Agent → Add Custom Agent，Zed 会帮你生成这段配置。

然后在 Agent 面板里新建一个 "TODO Agent" 的会话，随便发一句话，就能看到计划清单、授权弹窗、工具调用卡片和最终结果，点击结果里的位置还能跳到对应的行。

调试时在命令面板运行 `dev: open acp logs`，可以看到 Zed 和 agent 之间收发的每一条消息。

## 从玩具到真正的 agent

这个例子省掉了真实 agent 最核心的部分：调用 LLM。要把它变成一个真正的编程 agent，大致需要：

1. **接入模型**：在 `prompt()` 里把用户消息和历史发给 LLM，把模型的流式输出转成 `agent_message_chunk`，思考过程转成 `agent_thought_chunk`；
2. **工具循环**：模型要求调用工具时，发 `tool_call`，需要时请求授权，执行后把结果发回模型，直到模型不再调用工具；
3. **编辑文件**：改文件时在工具调用的 `content` 里带上 `diff`，让编辑器展示可审阅的修改；能力允许时用 `fs/write_text_file` 写入；
4. **连接 MCP**：在 `session/new` 里拿到 `mcpServers`，作为 MCP client 去连接它们，把它们的工具交给模型；
5. **会话管理**：保存历史，实现 `session/load`。

这时候手写 JSON-RPC 就不划算了，直接用官方 SDK：

- Python：`pip install agent-client-protocol`，提供 Pydantic 模型和异步基类；
- TypeScript：`npm install @agentclientprotocol/sdk`，用 `agent()` 和 `client()` 注册处理函数；
- 另外还有 Rust、Kotlin、Java 的官方库。

如果想看一个完整的生产级实现，官方推荐读 Gemini CLI 的 ACP 集成代码。

## 系列小结

- **第一篇**：ACP 把"编辑器 × 编程 agent"的 M × N 问题变成 M + N，结构上照搬 LSP，和 MCP 是上下游关系。
- **第二篇**：一次交互就是初始化、开会话、一轮轮 prompt turn。agent 用 `session/update` 推送一切，需要授权和文件时反过来请求编辑器。v2 让 prompt 响应只代表"已接收"，并把文件和终端交还给 MCP。
- **第三篇**：200 行标准库代码就能实现一个可用的 ACP agent，关键是正确处理双向 JSON-RPC。

## 参考

- [ACP Libraries：Python](https://agentclientprotocol.com/libraries/python) / [TypeScript](https://agentclientprotocol.com/libraries/typescript)
- [ACP Transports](https://agentclientprotocol.com/protocol/v1/transports)
- [Zed：External Agents](https://zed.dev/docs/ai/external-agents)
- [Gemini CLI 的 ACP 实现](https://github.com/google-gemini/gemini-cli)
