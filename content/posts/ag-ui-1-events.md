---
title: "AG-UI（一）：用一条事件流描述 Agent 的一举一动"
date: 2026-12-07T07:15:00+08:00
lastmod: 2026-12-07T07:15:00+08:00
draft: false
author: "种树者"
description: "AG-UI 1.0 的核心设计：一次请求、一条有序事件流；31 种事件分成 8 个家族；前端工具、状态同步和中断恢复怎么工作，并用 Python 标准库写一个可以跑的 AG-UI agent"
images: []

tags: ["AI Agent", "AG-UI", "协议"]
categories: ["AI"]

lightgallery: true
---

做过 AI 应用前端的人大概都写过这样的代码：后端用 SSE 推一串自定义格式的 JSON，前端写一堆 `if (chunk.type === "xxx")` 去拼文本、渲染工具调用、更新状态。换一个 agent 框架（LangGraph、CrewAI、Mastra……），这套格式就得重来一遍。

**AG-UI（Agent–User Interaction Protocol）就是给"agent 后端 ↔ 面向用户的前端应用"这条连线定的标准。** 它由 CopilotKit 在 2025 年春天发起，2026 年 9 月发布了 1.0 规范。这一篇讲它的核心设计，最后用 Python 标准库写一个能被官方客户端驱动的 AG-UI agent。

{{< admonition note "时效说明" >}}
本文以 **AG-UI 1.0** 规范为准，信息截至 2026 年 12 月。1.0 规范已冻结，后续演进会通过新的草案（draft）规范进行。
{{< /admonition >}}

## 一句话：一个请求进，一条事件流出

AG-UI 的整个模型可以用规范里的一句话概括：

> one request in, one ordered stream of typed events out

- **请求只有一种**：`RunAgentInput`，前端每次想让 agent 干活就发一个；
- **响应是一条有序的事件流**：用户能看到的关于 agent 的一切（文字、工具调用、推理过程、共享状态、进度）都在这条流里，**没有旁路**。

一次请求和它触发的事件流叫一个 **run（运行）**；同一个对话里的多个 run 共享一个 `threadId`，消息和状态在 run 之间累积。

{{< mermaid >}}
sequenceDiagram
    participant App as 前端应用
    participant Agent as Agent 后端
    App->>Agent: RunAgentInput（threadId, runId, messages, tools, state）
    Agent-->>App: RUN_STARTED
    Agent-->>App: …文字、工具调用、状态、进度…
    Agent-->>App: RUN_FINISHED（outcome, usage）
    Note over App: 渲染、执行前端工具、保存状态
    App->>Agent: 下一个 RunAgentInput（同一个 threadId）
{{< /mermaid >}}

这个设计有几个直接的好处：

- **可测试、可回放**：把每次的输入和事件流录下来，就能精确重建界面在任意时刻知道什么；
- **和传输无关**：默认用 HTTP POST + SSE，也有 Protobuf 二进制绑定，语义完全一样；
- **框架无关**：协议里没有任何框架概念。每个框架只要写一个"桥"，把自己的原生事件翻译成 AG-UI 事件，前端就能接任何框架。

## 请求：RunAgentInput

前端发给 agent 的唯一消息。重要字段：

| 字段 | 说明 |
| - | - |
| `threadId` / `runId` | 必填。对话 ID 和这次运行的 ID |
| `messages` | 必填。**完整的**对话历史，agent 不会从别处拿到之前的消息 |
| `tools` | 可选。**前端工具**：由前端应用执行的工具 |
| `context` | 可选。前端希望注入模型上下文的信息，比如"当前用户正在看的页面" |
| `state` | 可选。这次运行开始时的共享状态 |
| `resume` | 可选。对上一次运行中断的回答（后面讲） |
| `forwardedProps` | 可选。应用自定义数据，原样透传 |
| `protocolVersion` | 前端说的协议版本，比如 `"1.0"` |

注意 `messages` 要带完整历史，这意味着**协议本身是无状态的**：agent 不需要记住任何东西，前端每次把需要的上下文都带上。当然 agent 自己存历史也可以。

## 响应：31 种事件，8 个家族

每个事件都是一个 JSON 对象，`type` 字段区分类型。1.0 一共定义了 31 种事件，分成 8 个家族：

| 家族 | 事件 | 谁来消费 |
| - | - | - |
| 运行与步骤 | `RUN_STARTED` `RUN_FINISHED` `RUN_ERROR` `STEP_STARTED` `STEP_FINISHED` | 客户端 SDK 本身 |
| 文本消息 | `TEXT_MESSAGE_START` `_CONTENT` `_END` `_CHUNK` | 界面 |
| 工具调用 | `TOOL_CALL_START` `_ARGS` `_END` `_CHUNK` `_RESULT` | 应用 |
| 推理 | `REASONING_START` `_END` `REASONING_MESSAGE_START` `_CONTENT` `_END` `_CHUNK` `REASONING_ENCRYPTED_VALUE` | 界面 |
| 状态 | `STATE_SNAPSHOT` `STATE_DELTA` `MESSAGES_SNAPSHOT` | 应用的状态存储 |
| 活动 | `ACTIVITY_SNAPSHOT` `ACTIVITY_DELTA` | 界面 |
| 子 agent | `SUBAGENT_STARTED` `SUBAGENT_FINISHED` `SUBAGENT_ERROR` | 客户端 SDK 本身 |
| 透传 | `RAW` `CUSTOM` | 应用（按需） |

看起来很多，但其实只有三种**模式**：

### 模式一：生命周期

一条流**必须**以 `RUN_STARTED`（或者一开始就失败时的 `RUN_ERROR`）开头，以 `RUN_FINISHED` 或 `RUN_ERROR` 结束。中间可以用 `STEP_STARTED` / `STEP_FINISHED` 标出阶段（比如"检索""规划"），界面可以据此显示进度。

**对 agent 来说，只有生命周期事件是必须的**，其他家族都是"有话要说时才用"。一个最小的合法 agent 只需要发 `RUN_STARTED` 和 `RUN_FINISHED`。

`RUN_FINISHED` 在 1.0 里多了一个 `outcome` 字段，说明运行是怎么结束的：

- `success`（或者不填）：正常完成；
- `interrupt`：中断了，在等外部输入（审批、凭据、选择）；
- `cancelled`：被主动停止了，比如用户点了停止。

它还可以带 `usage`，按模型提供商分别报告 token 用量。

### 模式二：流式（开始、内容、结束）

文本、工具调用、推理这三类长内容都按同一个模式流式传输：

```text
TEXT_MESSAGE_START   { messageId: "msg-1", role: "assistant" }
TEXT_MESSAGE_CONTENT { messageId: "msg-1", delta: "Hello, " }
TEXT_MESSAGE_CONTENT { messageId: "msg-1", delta: "world." }
TEXT_MESSAGE_END     { messageId: "msg-1" }
```

规则很简单：用 ID 配对，开了必须关，所有 delta 按到达顺序拼起来就是完整内容。不同的项可以**交错**，比如一条消息还没写完，一个工具调用就开始了。

每个家族还有一个 `*_CHUNK` 简写形式，适合那些拿到什么就转发什么、不方便自己维护开始和结束的 agent，客户端会把它展开成标准的三段式。

工具调用的参数也是流式的（`TOOL_CALL_ARGS` 的 delta 拼起来是一段 JSON 文本），规范要求**在 `TOOL_CALL_END` 之前不能根据参数采取行动**，因为那时只有一个前缀。界面可以边收边显示"正在填写参数"。

### 模式三：快照与增量

会变化的值用"快照 + 增量"同步：

- `STATE_SNAPSHOT`：整体替换状态；
- `STATE_DELTA`：用 **JSON Patch（RFC 6902）** 修改状态，比如 `[{"op": "replace", "path": "/booking/status", "value": "confirmed"}]`。

这就是 AG-UI 的**共享状态**：agent 和前端各持一份状态，agent 改了就推增量，前端下次运行时把当前状态放进 `RunAgentInput.state` 带回去。典型用途是 agent 和用户协作编辑同一个东西，比如一个表单、一份计划、一篇草稿，用户在界面上改，agent 也在改，两边保持一致。

`MESSAGES_SNAPSHOT` 则用来一次性同步整个对话，比如重连后恢复历史。

## 三个关键交互

### 前端工具：agent 提议，应用执行

AG-UI 区分两种工具：

- **后端工具**：定义在 agent 里，agent 自己执行。它的调用过程也可以通过 `TOOL_CALL_*` 事件展示给用户，结果用 `TOOL_CALL_RESULT` 发出。
- **前端工具**：前端在 `RunAgentInput.tools` 里声明，由**前端应用执行**。比如"弹一个确认框""在地图上标点""切换页面"。

前端工具的完整往返是这样的：

{{< mermaid >}}
sequenceDiagram
    participant App as 前端应用
    participant Agent
    App->>Agent: Run 1（tools: [confirm_booking]）
    Agent-->>App: TOOL_CALL_START / ARGS / END（confirm_booking）
    Agent-->>App: RUN_FINISHED（success, pendingToolCallIds）
    Note over App: 弹出确认框，用户点击"确认"
    App->>Agent: Run 2（messages 末尾加上 tool 消息）
    Agent-->>App: 根据结果继续……
{{< /mermaid >}}

agent 调用前端工具后，**这次运行就结束了**（outcome 是 success，用 `pendingToolCallIds` 标出还没回答的调用），前端执行完再发起新一次运行，把结果作为 `role: "tool"` 的消息带回去。规范的说法是：agent proposes, the application disposes。这也是 AG-UI 实现"人在回路中"（human-in-the-loop）的主要方式。

### 中断与恢复

有时 agent 需要的不是"调用一个前端工具"，而是"停下来等一个外部回答"，比如一笔转账需要审批。AG-UI 的做法依然是**不在运行中途等待**：

1. 运行以 `RUN_FINISHED` 结束，`outcome` 是 `{"type": "interrupt", "interrupts": [...]}`，每个中断有 `id`、`reason`、给人看的 `message`，还可以带一个 `responseSchema`，前端据此生成表单；
2. 前端收集回答后发起下一次运行，在 `resume` 里对**每一个**中断给出回答（`status: "resolved"` 加 `payload`）或明确放弃（`status: "cancelled"`）。

"运行要么在跑，要么已经结束"，没有"挂起等待"的中间态，这让协议可以完全跑在无状态的 HTTP 上。

### 推理

1.0 用 `REASONING_*` 家族取代了 0.x 的 `THINKING_*`，用来流式展示模型的思考过程。其中 `REASONING_ENCRYPTED_VALUE` 用于模型提供商返回的加密推理内容：前端看不懂，但要原样保存，下次运行时带回去，让模型能延续之前的推理。

## 传输：HTTP POST + SSE

默认绑定非常朴素：

```text
POST /agent HTTP/1.1
Content-Type: application/json
Accept: text/event-stream

{"threadId":"thr-1","runId":"run-1","messages":[…]}

HTTP/1.1 200 OK
Content-Type: text/event-stream

data: {"type":"RUN_STARTED","threadId":"thr-1","runId":"run-1"}
data: {"type":"TEXT_MESSAGE_START","messageId":"msg-1","role":"assistant"}
data: {"type":"TEXT_MESSAGE_CONTENT","messageId":"msg-1","delta":"Hello."}
data: {"type":"TEXT_MESSAGE_END","messageId":"msg-1"}
data: {"type":"RUN_FINISHED","threadId":"thr-1","runId":"run-1"}
```

几个细节：

- 每个 SSE 事件的 `data` **恰好是一个** AG-UI 事件；
- 运行开始前的错误（JSON 解析失败、鉴权失败）走 HTTP 错误码；**流开始之后**的错误只能在流里发 `RUN_ERROR`，因为 200 已经发出去了。所以前端**不能**只凭 200 就认为成功；
- 没有断线续传。连接断了就是一次被截断的运行，重试就是一次新运行。

## 处理模型：宽进严出

1.0 规范花了很多篇幅写"收到不认识的东西怎么办"，原则是 **tolerant reader, strict writer**：

- 发送方只能发规范定义的东西；
- 接收方遇到**不认识的**事件或字段，要剥掉并给出警告，不能失败；
- 但**认识的**字段值格式不对（比如一个必须是字符串的字段给了数字），是致命错误。

另外，客户端 SDK 的处理管线里，**中间件（middleware）在强制校验之前运行**，这样兼容层可以先把旧版本的事件翻译成新格式。正因为如此，0.x 的 agent 可以和 1.0 的客户端互通，反之亦然。

## 动手：一个可以跑的 AG-UI agent

下面用 Python 标准库写一个"订会议室"的 agent。它不接 LLM，但用到了生命周期、步骤、流式文本、共享状态（快照和增量）、前端工具这几个核心机制：

1. 第一次运行：用 `STATE_SNAPSHOT` 同步一份预订草稿，流式回复找到的会议室，然后调用前端工具 `confirm_booking` 请用户确认；
2. 第二次运行：从 `messages` 末尾的 tool 消息读取用户的选择，用 `STATE_DELTA` 更新状态并回复。

```python
#!/usr/bin/env python3
"""一个最小的 AG-UI agent：帮用户订会议室。只用标准库，走 HTTP + SSE。

第一次运行：同步状态、流式回复、调用前端工具 confirm_booking 让用户确认。
第二次运行（带着工具结果）：根据用户的选择更新状态并回复。
"""
import json
import time
import uuid
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer


def new_id(prefix):
    return f"{prefix}-{uuid.uuid4().hex[:6]}"


class Handler(BaseHTTPRequestHandler):
    def do_POST(self):
        body = self.rfile.read(int(self.headers["Content-Length"]))
        run_input = json.loads(body)

        self.send_response(200)
        self.send_header("Content-Type", "text/event-stream")
        self.send_header("Cache-Control", "no-cache")
        self.end_headers()

        try:
            self.run_agent(run_input)
        except Exception as e:  # 流已经开始，错误只能在流里用 RUN_ERROR 报告
            self.emit({"type": "RUN_ERROR", "message": str(e)})

    def emit(self, event):
        # 每个 SSE 事件的 data 恰好是一个 AG-UI 事件，行尾用 \n
        self.wfile.write(f"data: {json.dumps(event, ensure_ascii=False)}\n\n".encode())
        self.wfile.flush()

    def stream_text(self, text):
        msg_id = new_id("msg")
        self.emit({"type": "TEXT_MESSAGE_START", "messageId": msg_id, "role": "assistant"})
        for i in range(0, len(text), 4):  # 模拟模型一小段一小段地输出
            self.emit({"type": "TEXT_MESSAGE_CONTENT", "messageId": msg_id, "delta": text[i:i + 4]})
            time.sleep(0.02)
        self.emit({"type": "TEXT_MESSAGE_END", "messageId": msg_id})

    def run_agent(self, run_input):
        thread_id, run_id = run_input["threadId"], run_input["runId"]
        messages = run_input["messages"]
        tools = {t["name"] for t in run_input.get("tools", [])}

        self.emit({"type": "RUN_STARTED", "threadId": thread_id, "runId": run_id,
                   "protocolVersion": "1.0"})

        last = messages[-1] if messages else None
        if last and last["role"] == "tool":
            # 第二次运行：前端工具的结果作为 tool 消息回来了
            answer = json.loads(last["content"])
            if answer.get("confirmed"):
                self.emit({"type": "STATE_DELTA", "delta": [
                    {"op": "replace", "path": "/booking/status", "value": "confirmed"}]})
                self.stream_text("已为你预订 3 楼的「银杏」会议室，明天 14:00 到 15:00。")
            else:
                self.emit({"type": "STATE_DELTA", "delta": [
                    {"op": "replace", "path": "/booking/status", "value": "cancelled"}]})
                self.stream_text("好的，这次不订了。")
            self.emit({"type": "RUN_FINISHED", "threadId": thread_id, "runId": run_id})
            return

        # 第一次运行
        self.emit({"type": "STEP_STARTED", "stepName": "search_rooms"})
        self.emit({"type": "STATE_SNAPSHOT", "snapshot": {"booking": {
            "room": "银杏", "floor": 3, "time": "明天 14:00-15:00", "status": "draft"}}})
        self.emit({"type": "STEP_FINISHED", "stepName": "search_rooms"})

        self.stream_text("找到一个空闲的会议室：3 楼「银杏」，明天 14:00 到 15:00。")

        if "confirm_booking" not in tools:
            self.emit({"type": "RUN_FINISHED", "threadId": thread_id, "runId": run_id})
            return

        # 调用前端提供的工具，让用户确认。参数也是流式发出的
        call_id = new_id("call")
        args = json.dumps({"room": "银杏", "time": "明天 14:00-15:00"}, ensure_ascii=False)
        self.emit({"type": "TOOL_CALL_START", "toolCallId": call_id,
                   "toolCallName": "confirm_booking"})
        for i in range(0, len(args), 8):
            self.emit({"type": "TOOL_CALL_ARGS", "toolCallId": call_id, "delta": args[i:i + 8]})
        self.emit({"type": "TOOL_CALL_END", "toolCallId": call_id})

        # 前端工具由应用执行，本次运行到此结束，等下一次运行带回结果
        self.emit({"type": "RUN_FINISHED", "threadId": thread_id, "runId": run_id,
                   "outcome": {"type": "success", "pendingToolCallIds": [call_id]}})

    def log_message(self, *args):  # 安静一点
        pass


if __name__ == "__main__":
    print("AG-UI agent listening on http://127.0.0.1:8000/")
    ThreadingHTTPServer(("127.0.0.1", 8000), Handler).serve_forever()
```

前端用官方的 `@ag-ui/client`（`npm install @ag-ui/client`）。`HttpAgent` 负责发请求、解析事件流、维护消息和状态，我们只需要订阅事件：

```js
// 用官方 @ag-ui/client 驱动 server.py
import { HttpAgent } from "@ag-ui/client";

const confirm = process.argv[2] !== "no";
const agent = new HttpAgent({ url: "http://127.0.0.1:8000/" });
agent.messages = [{ id: "u1", role: "user", content: "帮我订明天下午的会议室" }];

const tools = [{
  name: "confirm_booking",
  description: "向用户展示预订信息并请用户确认",
  parameters: {
    type: "object",
    properties: { room: { type: "string" }, time: { type: "string" } },
    required: ["room", "time"],
  },
}];

const subscriber = {
  onEvent: ({ event }) => {
    if (event.type === "TEXT_MESSAGE_CONTENT") return;
    console.log("[event]", event.type);
  },
  onTextMessageEndEvent: ({ textMessageBuffer }) => console.log("[text]", textMessageBuffer),
  onToolCallEndEvent: ({ toolCallName, toolCallArgs }) =>
    console.log("[tool call]", toolCallName, JSON.stringify(toolCallArgs)),
  onStateChanged: ({ state }) => console.log("[state]", JSON.stringify(state)),
};

// 第一次运行
const first = await agent.runAgent({ tools }, subscriber);
const call = first.newMessages
  .flatMap((m) => m.toolCalls ?? [])
  .find((c) => c.function.name === "confirm_booking");
console.log("--- 前端执行工具：用户点了", confirm ? "确认" : "取消", "---");

// 把工具结果作为 tool 消息加入对话，再运行一次
agent.messages.push({
  id: "t1",
  role: "tool",
  toolCallId: call.id,
  content: JSON.stringify({ confirmed: confirm }),
});
await agent.runAgent({ tools }, subscriber);
console.log("[final state]", JSON.stringify(agent.state));
```

先运行 `python3 server.py`，再运行 `node client.mjs`，输出如下（`TEXT_MESSAGE_CONTENT` 太多，没有打印）：

```text
[event] RUN_STARTED
[event] STEP_STARTED
[event] STATE_SNAPSHOT
[state] {"booking":{"room":"银杏","floor":3,"time":"明天 14:00-15:00","status":"draft"}}
[event] STEP_FINISHED
[event] TEXT_MESSAGE_START
[event] TEXT_MESSAGE_END
[text] 找到一个空闲的会议室：3 楼「银杏」，明天 14:00 到 15:00。
[event] TOOL_CALL_START
[event] TOOL_CALL_ARGS
[event] TOOL_CALL_ARGS
[event] TOOL_CALL_ARGS
[event] TOOL_CALL_ARGS
[event] TOOL_CALL_ARGS
[event] TOOL_CALL_END
[tool call] confirm_booking {"room":"银杏","time":"明天 14:00-15:00"}
[event] RUN_FINISHED
--- 前端执行工具：用户点了 确认 ---
[event] RUN_STARTED
[event] STATE_DELTA
[state] {"booking":{"room":"银杏","floor":3,"time":"明天 14:00-15:00","status":"confirmed"}}
[event] TEXT_MESSAGE_START
[event] TEXT_MESSAGE_END
[text] 已为你预订 3 楼的「银杏」会议室，明天 14:00 到 15:00。
[event] RUN_FINISHED
[final state] {"booking":{"room":"银杏","floor":3,"time":"明天 14:00-15:00","status":"confirmed"}}
```

可以看到：

- `HttpAgent` 自动把流式文本拼好、把工具调用参数解析成对象、把 JSON Patch 应用到状态上；
- 第一次运行的 `newMessages` 里有一条带 `toolCalls` 的 assistant 消息，前端拿到调用 ID，执行完把结果作为 tool 消息加进去，再跑一次；
- 第二次运行时客户端自动把当前状态放进 `RunAgentInput.state`，agent 发来的 `STATE_DELTA` 就是基于它计算的。

也可以不用 SDK，直接用 curl 看原始的事件流：

```bash
curl -N -X POST http://127.0.0.1:8000/ \
  -H 'Content-Type: application/json' -H 'Accept: text/event-stream' \
  -d '{"threadId":"thr-1","runId":"run-1","messages":[{"id":"u1","role":"user","content":"hi"}]}'
```

```text
data: {"type": "RUN_STARTED", "threadId": "thr-1", "runId": "run-1", "protocolVersion": "1.0"}

data: {"type": "STEP_STARTED", "stepName": "search_rooms"}

data: {"type": "STATE_SNAPSHOT", "snapshot": {"booking": {"room": "银杏", "floor": 3, "time": "明天 14:00-15:00", "status": "draft"}}}

data: {"type": "STEP_FINISHED", "stepName": "search_rooms"}

data: {"type": "TEXT_MESSAGE_START", "messageId": "msg-8c0aa2", "role": "assistant"}

data: {"type": "TEXT_MESSAGE_CONTENT", "messageId": "msg-8c0aa2", "delta": "找到一个"}
...
```

实际项目里不需要手写这些。Python 有官方的 `ag-ui-protocol` 包提供事件类型和编码器，而 LangGraph、Pydantic AI、CrewAI、Mastra、Google ADK、Microsoft Agent Framework、AWS Strands、OpenAI Agents SDK、Claude Agent SDK 等框架都已经有现成的 AG-UI 集成，一般几行代码就能把一个 agent 暴露成 AG-UI 端点。前端则可以直接用 CopilotKit 的 React 组件。

## 生态现状

- **规范**：2026 年 9 月发布 1.0 并冻结，配有机器可读的 JSON Schema，官方 TypeScript、Python、.NET SDK 都由它生成。社区还有 Go、Kotlin、Java、Rust、Dart、Ruby 等 SDK。
- **框架**：主流 agent 框架基本都有集成，见上文。
- **平台**：Amazon Bedrock AgentCore Runtime 从 2026 年 3 月起原生支持 AG-UI；微软 Agent Framework 也把它作为前端通信的标准方式。
- **评价**：Thoughtworks 技术雷达在 2026 年 4 月把 AG-UI 放在 Trial 环，认为它是"解耦前端体验和后端编排的可靠选择"，但也提醒大家关注 MCP 生态把 UI 和工具打包在一起的趋势。

最后这一点很值得展开：MCP Apps、A2UI 这些"生成式 UI"规范和 AG-UI 是什么关系？界面层到底该放在哪？这是[下一篇]({{< relref "ag-ui-2-ui-layer.md" >}})的主题。

## 参考

- [AG-UI 1.0 规范](https://docs.ag-ui.com/spec/1.0)
- [AG-UI 1.0 Key Changes](https://docs.ag-ui.com/spec/1.0/changelog)
- [The Event Model](https://docs.ag-ui.com/spec/1.0/basic) / [Run Input](https://docs.ag-ui.com/spec/1.0/basic/run-input)
- [Tool Calls](https://docs.ag-ui.com/spec/1.0/events/tool-calls) / [Interrupts and Resume](https://docs.ag-ui.com/spec/1.0/basic/patterns/interrupt-resume)
- [HTTP + SSE 绑定](https://docs.ag-ui.com/spec/1.0/basic/transports/http-sse)
- [AG-UI 1.0 发布公告](https://github.com/ag-ui-protocol/ag-ui/discussions/2792)
- [AG-UI Integrations](https://docs.ag-ui.com/integrations)
- [Amazon Bedrock AgentCore 支持 AG-UI](https://aws.amazon.com/about-aws/whats-new/2026/03/amazon-bedrock-agentcore-runtime-ag-ui-protocol)
- [Thoughtworks 技术雷达：AG-UI](https://www.thoughtworks.com/radar/platforms/ag-ui-protocol)
