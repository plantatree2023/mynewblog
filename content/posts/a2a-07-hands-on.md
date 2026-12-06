---
weight: 7
title: "A2A 协议（七）：动手实现一个 A2A Agent，并在内部接入 MCP"
date: 2026-12-07T07:30:00+08:00
lastmod: 2026-12-07T07:30:00+08:00
draft: false
author: "种树者"
description: "A2A 协议系列第七篇：用 Python 从零手写一个符合 A2A v1.0 的最小 Server 和 Client，支持多轮对话和 SSE 流式，并在 Agent 内部通过 MCP 调用工具"
images: []

tags: ["A2A", "AI Agent", "MCP", "Python"]
categories: ["AI"]

lightgallery: true
---

本文是 A2A 协议系列的最后一篇。前六篇讲的都是规范，这一篇动手写代码，把前面的概念串起来跑一遍。我们会实现：

- 一个 **MCP Server**，提供一个 `get_weather` 工具；
- 一个 **A2A Server**（天气 Agent），对外按 A2A v1.0 的 JSON-RPC 绑定提供服务，对内通过 MCP 调用天气工具；
- 一个 **A2A Client**，发现 Agent、发消息、处理追问、接收流式事件。

{{< mermaid >}}
graph LR
    C[a2a_client.py<br/>A2A Client] -- "A2A（JSON-RPC over HTTP）" --> S[a2a_server.py<br/>天气 Agent]
    S -- "MCP（stdio）" --> M[weather_mcp_server.py<br/>MCP Server]
{{< /mermaid >}}

这正是[第一篇]({{< ref "a2a-01-overview.md" >}})里说的分工：**Agent 之间用 A2A，Agent 调用工具用 MCP。**

{{< admonition info "为什么不用官方 SDK" >}}
官方有各语言的 A2A SDK（比如 Python 的 `a2a-sdk`，1.x 版本对应 A2A v1.0），实际项目里应该优先用 SDK，它帮你处理了序列化、版本协商、任务存储、流式等细节。这里刻意**只用 Python 标准库**来写 A2A 部分，目的是让每一个字段、每一个状态变化都摆在明面上，看完代码就知道 SDK 在底下替你做了什么。

为了让例子能直接跑起来，Agent 的"智能"部分用简单的关键词匹配代替了 LLM，天气数据也是写死的。把它换成真实的 LLM 和天气 API，协议层的代码不需要改。
{{< /admonition >}}

## 准备环境

需要 Python 3.10 以上。A2A 部分只用标准库，MCP 部分用官方的 Python SDK：

```bash
mkdir a2a-demo && cd a2a-demo
python3 -m venv .venv && source .venv/bin/activate
pip install "mcp>=2"
```

下面的代码用 `mcp` 2.x 版本测试过（2.x 对应 MCP 2026-07-28 版规范，`FastMCP` 已改名为 `MCPServer`；如果你用的是 1.x，把 `from mcp.server.mcpserver import MCPServer` 换成 `from mcp.server.fastmcp import FastMCP` 即可）。

## 第一步：MCP Server

先写最底层的工具。这个 MCP Server 只有一个工具 `get_weather`，通过 stdio 通信：

```python
"""一个最简单的 MCP Server：提供 get_weather 工具（数据是写死的，仅作演示）。"""
from mcp.server.mcpserver import MCPServer

mcp = MCPServer("weather")

FAKE_WEATHER = {
    "北京": "晴，-3~6°C，西北风 3 级",
    "上海": "多云，8~13°C，东风 2 级",
    "东京": "小雨，9~14°C",
    "纽约": "阴，1~7°C",
}


@mcp.tool()
def get_weather(city: str) -> str:
    """查询指定城市今天的天气。"""
    return FAKE_WEATHER.get(city, f"暂无 {city} 的天气数据")


if __name__ == "__main__":
    mcp.run()  # 默认使用 stdio 传输
```

这部分和 A2A 无关，就是一个标准的 MCP Server。Agent 会把它作为子进程启动，通过标准输入输出和它说 MCP。

## 第二步：A2A Server

这是本文的主体，按功能分块讲。完整代码在本节末尾。

### Agent Card

```python
AGENT_CARD = {
    "name": "Weather Agent",
    "description": "查询城市天气的示例 Agent。内部通过 MCP 调用天气工具。",
    "version": "0.1.0",
    "supportedInterfaces": [
        {"url": f"{BASE_URL}/a2a", "protocolBinding": "JSONRPC", "protocolVersion": "1.0"}
    ],
    "capabilities": {"streaming": True, "pushNotifications": False},
    ...
}
```

对照[第二篇]({{< ref "a2a-02-agent-card.md" >}})：`supportedInterfaces` 只声明了一个 JSON-RPC 1.0 接口；`capabilities` 声明支持流式、不支持 Push 通知。这张名片挂在 `GET /.well-known/agent-card.json` 上。

注意 Agent Card 里的 skill 只是"广告"，不会出现 `get_weather` 这个 MCP 工具的名字或参数。客户端不知道、也不需要知道 Agent 内部用了 MCP，这就是"不透明执行"。

### 任务处理：一个生成器搞定阻塞和流式

核心是 `handle_message` 函数。我把它写成一个**生成器**，每 `yield` 一次就是一个 `StreamResponse` 事件：

1. 先确定任务：消息带了 `taskId` 就找到已有任务（找不到返回 `-32001 TaskNotFound`，已终态返回 `-32004 UnsupportedOperation`，`contextId` 对不上就拒绝）；没带就新建任务，`id` 和 `contextId` 都由服务端生成。
2. `yield {"task": task}`：流的第一个事件必须是 Task（[第四篇]({{< ref "a2a-04-update-delivery.md" >}})讲过的规则）。
3. 从消息历史里找城市名。找不到就进入 `TASK_STATE_INPUT_REQUIRED`，在状态消息里追问，然后结束（流在中断状态时关闭）。
4. 找到了就进入 `TASK_STATE_WORKING`，**通过 MCP 调用 `get_weather`**。
5. 把结果做成一个 Artifact，用 `artifactUpdate` 事件发出，最后进入 `TASK_STATE_COMPLETED`。

```python
def handle_message(params: dict):
    msg = params["message"]
    ...
    yield {"task": task}  # 流的第一个事件必须是 Task

    all_text = "".join(p.get("text", "") for m in task["history"] for p in m["parts"])
    city = next((c for c in KNOWN_CITIES if c in all_text), None)
    if city is None:
        yield set_status(task, "TASK_STATE_INPUT_REQUIRED", "请问要查哪个城市？...")
        return

    yield set_status(task, "TASK_STATE_WORKING", f"正在通过 MCP 查询{city}的天气...")
    weather = asyncio.run(call_mcp_weather(city))
    ...
    yield {"artifactUpdate": {...}}
    yield set_status(task, "TASK_STATE_COMPLETED")
```

有了这个生成器：

- **流式**（`SendStreamingMessage`）就是把每个事件包成 JSON-RPC 响应，写成一行 `data: ...` 发出去；
- **阻塞**（`SendMessage`）就是把生成器跑完，返回最终的 Task。因为默认是阻塞模式，跑到终态或中断状态才返回，正好和生成器结束的时机一致。

注意第 3 步：追问用的是**任务状态里的消息**，而天气结果放在 **Artifact** 里。这对应[第三篇]({{< ref "a2a-03-task-model.md" >}})讲的"消息用于沟通，Artifact 用于交付"。

### 在 Agent 内部调用 MCP

```python
async def call_mcp_weather(city: str) -> str:
    server = StdioServerParameters(command=sys.executable, args=["weather_mcp_server.py"])
    async with Client(server) as mcp_client:
        result = await mcp_client.call_tool("get_weather", {"city": city})
        return result.content[0].text
```

这里 Agent 扮演 **MCP Client** 的角色：启动 MCP Server 子进程，调用 `call_tool`，拿到结果。同一个程序对外是 A2A Server，对内是 MCP Client。

为了简单，每次调用都新起一个子进程。真实项目里通常会让 MCP 连接常驻，或者连接一个远程的 MCP Server（Streamable HTTP）。

### JSON-RPC 分发、版本检查和错误

`do_POST` 做了这几件事：

- 检查 `A2A-Version` 头。规范规定**没带头的请求按 0.3 处理**，而我们只支持 1.0，所以返回 `-32009 VersionNotSupported`；
- 按 `method` 分发到 `SendMessage`、`SendStreamingMessage`、`GetTask`、`CancelTask`，不认识的方法返回 JSON-RPC 标准的 `-32601`；
- A2A 专属错误按[第五篇]({{< ref "a2a-05-bindings.md" >}})的格式，在 `error.data` 里放一个 `google.rpc.ErrorInfo`。

### 完整代码

```python
"""最小 A2A Server（v1.0，JSON-RPC 绑定），只用 Python 标准库 + MCP SDK。"""
import asyncio
import json
import sys
import threading
import uuid
from datetime import datetime, timezone
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

from mcp import Client, StdioServerParameters

HOST, PORT = "localhost", 9999
BASE_URL = f"http://{HOST}:{PORT}"

# ---------- Agent Card ----------
AGENT_CARD = {
    "name": "Weather Agent",
    "description": "查询城市天气的示例 Agent。内部通过 MCP 调用天气工具。",
    "version": "0.1.0",
    "supportedInterfaces": [
        {"url": f"{BASE_URL}/a2a", "protocolBinding": "JSONRPC", "protocolVersion": "1.0"}
    ],
    "capabilities": {"streaming": True, "pushNotifications": False},
    "defaultInputModes": ["text/plain"],
    "defaultOutputModes": ["text/plain"],
    "skills": [
        {
            "id": "weather",
            "name": "天气查询",
            "description": "查询某个城市今天的天气",
            "tags": ["weather"],
            "examples": ["上海今天天气怎么样？"],
        }
    ],
}

# ---------- 任务存储（内存） ----------
TASKS: dict[str, dict] = {}
LOCK = threading.Lock()
TERMINAL = {"TASK_STATE_COMPLETED", "TASK_STATE_FAILED", "TASK_STATE_CANCELED", "TASK_STATE_REJECTED"}
KNOWN_CITIES = ["北京", "上海", "东京", "纽约"]


def now() -> str:
    return datetime.now(timezone.utc).isoformat(timespec="milliseconds").replace("+00:00", "Z")


def agent_msg(text: str, task: dict) -> dict:
    return {"messageId": str(uuid.uuid4()), "role": "ROLE_AGENT", "parts": [{"text": text}],
            "taskId": task["id"], "contextId": task["contextId"]}


def set_status(task: dict, state: str, text: str | None = None) -> dict:
    status = {"state": state, "timestamp": now()}
    if text:
        status["message"] = agent_msg(text, task)
    task["status"] = status
    return {"statusUpdate": {"taskId": task["id"], "contextId": task["contextId"], "status": status}}


# ---------- 通过 MCP 调用工具 ----------
async def call_mcp_weather(city: str) -> str:
    server = StdioServerParameters(command=sys.executable, args=["weather_mcp_server.py"])
    async with Client(server) as mcp_client:
        result = await mcp_client.call_tool("get_weather", {"city": city})
        return result.content[0].text


# ---------- Agent 的业务逻辑：一个生成器，逐个产出 StreamResponse 事件 ----------
class A2AError(Exception):
    def __init__(self, code: int, message: str):
        super().__init__(message)
        self.code, self.message = code, message


def handle_message(params: dict):
    msg = params["message"]
    text = "".join(p.get("text", "") for p in msg.get("parts", []))

    with LOCK:
        if msg.get("taskId"):  # 继续已有任务
            task = TASKS.get(msg["taskId"])
            if task is None:
                raise A2AError(-32001, "Task not found")
            if task["status"]["state"] in TERMINAL:
                raise A2AError(-32004, "Task is in a terminal state")
            if msg.get("contextId") and msg["contextId"] != task["contextId"]:
                raise A2AError(-32602, "contextId does not match task")
        else:  # 新建任务，taskId 和 contextId 由服务端生成
            task = {"id": str(uuid.uuid4()),
                    "contextId": msg.get("contextId") or str(uuid.uuid4()),
                    "history": [], "artifacts": []}
            set_status(task, "TASK_STATE_SUBMITTED")
            TASKS[task["id"]] = task
        task["history"].append(msg)

    yield {"task": task}  # 流的第一个事件必须是 Task

    # 从本轮或历史消息里找城市
    all_text = "".join(p.get("text", "") for m in task["history"] for p in m["parts"])
    city = next((c for c in KNOWN_CITIES if c in all_text), None)
    if city is None:
        yield set_status(task, "TASK_STATE_INPUT_REQUIRED", f"请问要查哪个城市？目前支持：{'、'.join(KNOWN_CITIES)}")
        return

    yield set_status(task, "TASK_STATE_WORKING", f"正在通过 MCP 查询{city}的天气...")
    try:
        weather = asyncio.run(call_mcp_weather(city))
    except Exception as e:  # MCP 调用失败 -> 任务失败
        yield set_status(task, "TASK_STATE_FAILED", f"调用天气工具失败：{e}")
        return

    artifact = {"artifactId": str(uuid.uuid4()), "name": f"{city}天气",
                "parts": [{"text": f"{city}今天：{weather}", "mediaType": "text/plain"}]}
    task["artifacts"].append(artifact)
    yield {"artifactUpdate": {"taskId": task["id"], "contextId": task["contextId"],
                              "artifact": artifact, "lastChunk": True}}
    yield set_status(task, "TASK_STATE_COMPLETED")


# ---------- JSON-RPC 分发 ----------
def rpc_send_message(params):
    # 阻塞模式：把事件全部跑完，即到达终态或中断状态后再返回
    task = None
    for event in handle_message(params):
        task = event.get("task", task)  # 第一个事件是 Task，后续更新都改在同一个对象上
    return {"task": task}


def rpc_get_task(params):
    task = TASKS.get(params["id"])
    if task is None:
        raise A2AError(-32001, "Task not found")
    return task


def rpc_cancel_task(params):
    task = rpc_get_task(params)
    if task["status"]["state"] in TERMINAL:
        raise A2AError(-32002, "Task cannot be canceled")
    set_status(task, "TASK_STATE_CANCELED")
    return task


METHODS = {"SendMessage": rpc_send_message, "GetTask": rpc_get_task, "CancelTask": rpc_cancel_task}


class Handler(BaseHTTPRequestHandler):
    def _json(self, code: int, body: dict):
        data = json.dumps(body, ensure_ascii=False).encode()
        self.send_response(code)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(data)))
        self.end_headers()
        self.wfile.write(data)

    def do_GET(self):
        if self.path == "/.well-known/agent-card.json":
            self._json(200, AGENT_CARD)
        else:
            self._json(404, {"error": "not found"})

    def do_POST(self):
        if self.path != "/a2a":
            return self._json(404, {"error": "not found"})
        req = json.loads(self.rfile.read(int(self.headers["Content-Length"])))
        rid, method, params = req.get("id"), req.get("method"), req.get("params", {})

        def error(code, message):
            reason = {-32001: "TASK_NOT_FOUND", -32002: "TASK_NOT_CANCELABLE",
                      -32004: "UNSUPPORTED_OPERATION", -32009: "VERSION_NOT_SUPPORTED"}.get(code)
            err = {"code": code, "message": message}
            if reason:
                err["data"] = [{"@type": "type.googleapis.com/google.rpc.ErrorInfo",
                                "reason": reason, "domain": "a2a-protocol.org"}]
            self._json(200, {"jsonrpc": "2.0", "id": rid, "error": err})

        # 版本协商：不带头视为 0.3，本服务只支持 1.0
        if self.headers.get("A2A-Version", "0.3") != "1.0":
            return error(-32009, "Only A2A-Version 1.0 is supported")

        if method == "SendStreamingMessage":
            return self._stream(rid, params)
        if method not in METHODS:
            return error(-32601, "Method not found")
        try:
            self._json(200, {"jsonrpc": "2.0", "id": rid, "result": METHODS[method](params)})
        except A2AError as e:
            error(e.code, e.message)

    def _stream(self, rid, params):
        self.send_response(200)
        self.send_header("Content-Type", "text/event-stream")
        self.send_header("Cache-Control", "no-cache")
        self.end_headers()
        try:
            for event in handle_message(params):
                line = json.dumps({"jsonrpc": "2.0", "id": rid, "result": event}, ensure_ascii=False)
                self.wfile.write(f"data: {line}\n\n".encode())
                self.wfile.flush()
        except A2AError as e:
            line = json.dumps({"jsonrpc": "2.0", "id": rid, "error": {"code": e.code, "message": e.message}})
            self.wfile.write(f"data: {line}\n\n".encode())
        self.close_connection = True  # 任务到达终态/中断状态，关闭流

    def log_message(self, *args):
        pass


if __name__ == "__main__":
    print(f"A2A agent listening on {BASE_URL}")
    ThreadingHTTPServer((HOST, PORT), Handler).serve_forever()
```

{{< admonition warning "这只是教学代码" >}}
为了突出协议本身，这个实现省略了很多生产环境必需的东西：没有认证和授权（任何人都能看任何任务，正好是[第六篇]({{< ref "a2a-06-security.md" >}})说的反例），任务只存在内存里，流式模式下的任务没有和取消操作同步，也没有实现 `ListTasks`、`SubscribeToTask`、Push 通知。
{{< /admonition >}}

## 第三步：A2A Client

客户端做三件事：

1. **发现**：读 Agent Card，从 `supportedInterfaces` 里按顺序找第一个自己支持的接口（JSONRPC 1.0）；
2. **阻塞模式 + 多轮**：发消息，如果任务进入 `INPUT_REQUIRED`，就带上同一个 `taskId` 回答，直到任务结束；
3. **流式模式**：发 `SendStreamingMessage`，逐行解析 SSE，按 `StreamResponse` 里出现的字段名区分事件类型。

```python
"""最小 A2A Client：发现 Agent、发消息、处理 INPUT_REQUIRED、流式接收。"""
import json
import sys
import urllib.request
import uuid

AGENT_BASE = "http://localhost:9999"
HEADERS = {"Content-Type": "application/json", "A2A-Version": "1.0"}


def discover() -> str:
    """读取 Agent Card，选第一个我们支持的接口（JSONRPC 1.0）。"""
    with urllib.request.urlopen(f"{AGENT_BASE}/.well-known/agent-card.json") as r:
        card = json.load(r)
    print(f"发现 Agent：{card['name']}，技能：{[s['name'] for s in card['skills']]}")
    for iface in card["supportedInterfaces"]:
        if iface["protocolBinding"] == "JSONRPC" and iface["protocolVersion"] == "1.0":
            return iface["url"]
    raise RuntimeError("没有可用的接口")


def rpc(url: str, method: str, params: dict) -> dict:
    body = json.dumps({"jsonrpc": "2.0", "id": str(uuid.uuid4()), "method": method, "params": params}).encode()
    req = urllib.request.Request(url, data=body, headers=HEADERS)
    with urllib.request.urlopen(req) as r:
        resp = json.load(r)
    if "error" in resp:
        raise RuntimeError(resp["error"])
    return resp["result"]


def user_message(text: str, task_id: str | None = None) -> dict:
    msg = {"messageId": str(uuid.uuid4()), "role": "ROLE_USER", "parts": [{"text": text}]}
    if task_id:
        msg["taskId"] = task_id
    return {"message": msg}


def text_of(parts) -> str:
    return "".join(p.get("text", "") for p in parts)


def chat(url: str, first: str, answers: list[str]):
    """阻塞模式：遇到 INPUT_REQUIRED 就用 answers 里的下一句回复。"""
    task = rpc(url, "SendMessage", user_message(first))["task"]
    while task["status"]["state"] == "TASK_STATE_INPUT_REQUIRED":
        print("Agent 追问：", text_of(task["status"]["message"]["parts"]))
        reply = answers.pop(0)
        print("我回答：", reply)
        task = rpc(url, "SendMessage", user_message(reply, task["id"]))["task"]
    print("任务状态：", task["status"]["state"])
    for a in task.get("artifacts", []):
        print(f"产出 [{a['name']}]：", text_of(a["parts"]))


def stream(url: str, text: str):
    """流式模式：逐个打印 SSE 事件。"""
    body = json.dumps({"jsonrpc": "2.0", "id": "s1", "method": "SendStreamingMessage",
                       "params": user_message(text)}).encode()
    req = urllib.request.Request(url, data=body, headers=HEADERS)
    with urllib.request.urlopen(req) as r:
        for raw in r:
            line = raw.decode().strip()
            if not line.startswith("data:"):
                continue
            event = json.loads(line[5:])["result"]
            kind = next(iter(event))  # task / statusUpdate / artifactUpdate / message
            if kind == "task":
                print("[task]", event["task"]["status"]["state"])
            elif kind == "statusUpdate":
                st = event["statusUpdate"]["status"]
                print("[status]", st["state"], text_of(st.get("message", {}).get("parts", [])))
            elif kind == "artifactUpdate":
                print("[artifact]", text_of(event["artifactUpdate"]["artifact"]["parts"]))


if __name__ == "__main__":
    url = discover()
    print("\n=== 阻塞模式 + 多轮 ===")
    chat(url, "帮我查一下天气", answers=["上海"])
    print("\n=== 流式模式 ===")
    stream(url, "东京今天天气怎么样？")
```

注意 `stream` 函数里区分事件类型的方式：`next(iter(event))` 拿到的是 `task`、`statusUpdate`、`artifactUpdate` 或 `message`。v1.0 去掉了 `kind` 字段，**字段名本身就是类型**。

## 跑起来

开一个终端启动 Agent：

```bash
python a2a_server.py
# A2A agent listening on http://localhost:9999
```

另一个终端运行客户端：

```bash
python a2a_client.py
```

输出：

```text
发现 Agent：Weather Agent，技能：['天气查询']

=== 阻塞模式 + 多轮 ===
Agent 追问： 请问要查哪个城市？目前支持：北京、上海、东京、纽约
我回答： 上海
任务状态： TASK_STATE_COMPLETED
产出 [上海天气]： 上海今天：多云，8~13°C，东风 2 级

=== 流式模式 ===
[task] TASK_STATE_SUBMITTED
[status] TASK_STATE_WORKING 正在通过 MCP 查询东京的天气...
[artifact] 东京今天：小雨，9~14°C
[status] TASK_STATE_COMPLETED
```

第一段是阻塞模式：第一句"帮我查一下天气"没有城市，任务进入 `INPUT_REQUIRED`，Agent 追问；客户端带着同一个 `taskId` 回答"上海"，任务完成，结果在 Artifact 里。

第二段是流式模式：依次收到 Task 快照（`SUBMITTED`）、状态更新（`WORKING`，附带进度说明）、Artifact、最终状态（`COMPLETED`）。

## 用 curl 看线上的报文

用 curl 直接看原始报文，对照前几篇的内容会更直观。

**读取 Agent Card：**

```bash
curl -s localhost:9999/.well-known/agent-card.json
```

**流式请求：**

```bash
curl -sN localhost:9999/a2a \
  -H 'Content-Type: application/json' -H 'A2A-Version: 1.0' \
  -d '{"jsonrpc":"2.0","id":1,"method":"SendStreamingMessage","params":{"message":{"messageId":"m1","role":"ROLE_USER","parts":[{"text":"北京天气"}]}}}'
```

```text
data: {"jsonrpc": "2.0", "id": 1, "result": {"task": {"id": "10ff1199-ae9a-4ed9-842b-c39d9374ee00", "contextId": "ac4e8049-ecfd-4d17-bc81-d7428def194b", "history": [{"messageId": "m1", "role": "ROLE_USER", "parts": [{"text": "北京天气"}]}], "artifacts": [], "status": {"state": "TASK_STATE_SUBMITTED", "timestamp": "2026-12-06T23:52:47.724Z"}}}}

data: {"jsonrpc": "2.0", "id": 1, "result": {"statusUpdate": {"taskId": "10ff1199-ae9a-4ed9-842b-c39d9374ee00", "contextId": "ac4e8049-ecfd-4d17-bc81-d7428def194b", "status": {"state": "TASK_STATE_WORKING", "timestamp": "2026-12-06T23:52:47.724Z", "message": {"messageId": "725c8e42-3334-45ac-bc0f-41de5df22ceb", "role": "ROLE_AGENT", "parts": [{"text": "正在通过 MCP 查询北京的天气..."}], "taskId": "10ff1199-ae9a-4ed9-842b-c39d9374ee00", "contextId": "ac4e8049-ecfd-4d17-bc81-d7428def194b"}}}}}

data: {"jsonrpc": "2.0", "id": 1, "result": {"artifactUpdate": {"taskId": "10ff1199-ae9a-4ed9-842b-c39d9374ee00", "contextId": "ac4e8049-ecfd-4d17-bc81-d7428def194b", "artifact": {"artifactId": "fdb6f857-d08e-4eed-b146-b515f059eb65", "name": "北京天气", "parts": [{"text": "北京今天：晴，-3~6°C，西北风 3 级", "mediaType": "text/plain"}]}, "lastChunk": true}}}

data: {"jsonrpc": "2.0", "id": 1, "result": {"statusUpdate": {"taskId": "10ff1199-ae9a-4ed9-842b-c39d9374ee00", "contextId": "ac4e8049-ecfd-4d17-bc81-d7428def194b", "status": {"state": "TASK_STATE_COMPLETED", "timestamp": "2026-12-06T23:52:48.304Z"}}}}
```

**不带版本头：**

```bash
curl -s localhost:9999/a2a -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"GetTask","params":{"id":"nope"}}'
```

```json
{"jsonrpc": "2.0", "id": 1, "error": {"code": -32009, "message": "Only A2A-Version 1.0 is supported", "data": [{"@type": "type.googleapis.com/google.rpc.ErrorInfo", "reason": "VERSION_NOT_SUPPORTED", "domain": "a2a-protocol.org"}]}}
```

**往已完成的任务继续发消息、取消已完成的任务：**

```json
{"jsonrpc": "2.0", "id": 2, "error": {"code": -32004, "message": "Task is in a terminal state", "data": [{"@type": "type.googleapis.com/google.rpc.ErrorInfo", "reason": "UNSUPPORTED_OPERATION", "domain": "a2a-protocol.org"}]}}
{"jsonrpc": "2.0", "id": 3, "error": {"code": -32002, "message": "Task cannot be canceled", "data": [{"@type": "type.googleapis.com/google.rpc.ErrorInfo", "reason": "TASK_NOT_CANCELABLE", "domain": "a2a-protocol.org"}]}}
```

可以看到，A2A 专属错误都带上了 `ErrorInfo`，`reason` 是去掉 `Error` 后缀的大写下划线形式。

## 回头看：每个概念在代码里的位置

| 概念 | 在哪里 | 对应篇目 |
| --- | --- | --- |
| Agent Card、`supportedInterfaces`、`capabilities` | `AGENT_CARD`、客户端 `discover()` | 第二篇 |
| Task、状态机、`INPUT_REQUIRED` | `handle_message()`、`set_status()` | 第三篇 |
| 服务端生成 `taskId` / `contextId`，终态不可再发消息 | `handle_message()` 开头 | 第三篇 |
| Message 用于沟通，Artifact 用于交付 | 追问放状态消息，结果放 Artifact | 第三篇 |
| 阻塞模式、SSE 流式、第一个事件是 Task | `rpc_send_message()`、`_stream()` | 第四篇 |
| JSON-RPC 绑定、`A2A-Version`、错误码和 `ErrorInfo` | `do_POST()` | 第五篇 |
| 安全（缺失的部分） | 没有认证授权，是反例 | 第六篇 |
| A2A 对外、MCP 对内 | `call_mcp_weather()` | 第一篇 |

## 可以继续尝试的方向

- 用官方 `a2a-sdk` 重写服务端，对比一下 SDK 帮你省掉了哪些代码；
- 把关键词匹配换成真实的 LLM，让它根据 MCP 的 `tools/list` 自己决定调用哪个工具；
- 增加 `SubscribeToTask`，模拟流式中途断线后重连；
- 加上 Bearer Token 认证，并让 `GetTask` 只返回调用者自己的任务；
- 再写一个"出行助手" Agent，它作为 A2A Client 调用这个天气 Agent，体验 Agent 链。

## 系列小结

七篇文章走下来，A2A 的全貌大致是这样：

- **为什么**：让不同框架、不同厂商的 Agent 以黑盒的方式互相协作（第一篇）；
- **找到对方**：Agent Card 和发现机制（第二篇）；
- **交换什么**：Message、Part、Task、Artifact 和任务状态机（第三篇）；
- **怎么拿结果**：阻塞、轮询、流式、Push 通知（第四篇）；
- **线上长什么样**：三种绑定、版本协商、错误、扩展（第五篇）；
- **怎么保证安全**：认证、授权、任务中授权、Webhook 安全（第六篇）；
- **怎么落地**：自己实现一遍，并和 MCP 配合（本篇）。

如果你同时在学 MCP，可以把两者放在一起对照：MCP 关注"一个 Agent 怎么用好工具"，A2A 关注"多个 Agent 怎么一起把事做完"。

## 参考资料

- [A2A Protocol Specification](https://a2a-protocol.org/latest/specification/)
- [A2A Python SDK（a2a-sdk）](https://github.com/a2aproject/a2a-python)
- [A2A 官方示例仓库](https://github.com/a2aproject/a2a-samples)
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk)
