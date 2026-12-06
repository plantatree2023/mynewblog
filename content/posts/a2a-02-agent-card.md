---
weight: 2
title: "A2A 协议（二）：Agent Card 与发现"
date: 2026-12-07T07:05:00+08:00
lastmod: 2026-12-07T07:05:00+08:00
draft: false
author: "种树者"
description: "A2A 协议系列第二篇：Agent Card 的结构、技能与能力声明、发现机制、扩展名片、JWS 签名与缓存"
images: []

tags: ["A2A", "AI Agent"]
categories: ["AI"]

lightgallery: true
---

本文是 A2A 协议系列的第二篇。[第一篇总览]({{< ref "a2a-01-overview.md" >}})里说过，A2A 交互的第一步是"发现"：客户端在调用一个 Agent 之前，先要知道它是谁、会什么、怎么连、要什么凭证。这些信息都写在 **Agent Card** 里。

## Agent Card 是什么

Agent Card 是 A2A Server 发布的一个 JSON 文档，相当于 Agent 的"名片"加"接口说明书"。规范要求每个 A2A Server **必须**提供 Agent Card。客户端拿到它以后，就能回答这些问题：

- 这个 Agent 叫什么、谁提供的、什么版本？
- 它会哪些技能（skills）？每个技能吃什么输入、吐什么输出？
- 它支持流式吗？支持 Push 通知吗？
- 我应该连哪个 URL、用哪种协议绑定、哪个协议版本？
- 我要用什么方式认证？

## 一张完整的 Agent Card

先看一个比较完整的例子，再逐个字段讲：

```json
{
  "name": "GeoSpatial Route Planner Agent",
  "description": "提供路线规划、交通分析和自定义地图生成服务",
  "version": "1.2.0",
  "provider": {
    "organization": "Example Geo Services Inc.",
    "url": "https://www.examplegeoservices.com"
  },
  "iconUrl": "https://georoute-agent.example.com/icon.png",
  "documentationUrl": "https://docs.examplegeoservices.com/georoute-agent/api",
  "supportedInterfaces": [
    {"url": "https://georoute-agent.example.com/a2a/v1",   "protocolBinding": "JSONRPC",   "protocolVersion": "1.0"},
    {"url": "https://georoute-agent.example.com/a2a/grpc", "protocolBinding": "GRPC",      "protocolVersion": "1.0"},
    {"url": "https://georoute-agent.example.com/a2a/json", "protocolBinding": "HTTP+JSON", "protocolVersion": "1.0"}
  ],
  "capabilities": {
    "streaming": true,
    "pushNotifications": true,
    "extendedAgentCard": true,
    "extensions": [
      {
        "uri": "https://standards.org/extensions/citations/v1",
        "description": "为结果提供引用来源",
        "required": false
      }
    ]
  },
  "securitySchemes": {
    "google": {
      "openIdConnectSecurityScheme": {
        "openIdConnectUrl": "https://accounts.google.com/.well-known/openid-configuration"
      }
    }
  },
  "securityRequirements": [
    {"schemes": {"google": {"list": ["openid", "profile", "email"]}}}
  ],
  "defaultInputModes": ["application/json", "text/plain"],
  "defaultOutputModes": ["application/json", "image/png"],
  "skills": [
    {
      "id": "route-optimizer-traffic",
      "name": "Traffic-Aware Route Optimizer",
      "description": "结合实时路况计算两个或多个地点之间的最优驾驶路线",
      "tags": ["maps", "routing", "navigation", "traffic"],
      "examples": [
        "规划从 A 到 B 的路线，避开收费路段",
        "{\"origin\": {\"lat\": 37.422, \"lng\": -122.084}, \"destination\": {\"lat\": 37.7749, \"lng\": -122.4194}}"
      ],
      "inputModes": ["application/json", "text/plain"],
      "outputModes": ["application/json", "application/vnd.geo+json", "text/html"]
    },
    {
      "id": "custom-map-generator",
      "name": "Personalized Map Generator",
      "description": "根据兴趣点和样式偏好生成自定义地图图片",
      "tags": ["maps", "visualization"],
      "inputModes": ["application/json"],
      "outputModes": ["image/png", "image/jpeg"]
    }
  ]
}
```

{{< admonition tip "JSON 字段命名" >}}
A2A v1.0 的权威定义是 Protocol Buffers，proto 里字段是 `snake_case`（如 `default_input_modes`），而 JSON 序列化**必须**用 `camelCase`（如 `defaultInputModes`）。读 proto 和读 JSON 时注意这个转换。
{{< /admonition >}}

## 字段逐个看

### 身份信息

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `name` | 是 | 人类可读的名字 |
| `description` | 是 | 描述 Agent 做什么。会被人看，也会被**客户端的 LLM** 看，用来判断要不要把任务交给这个 Agent，所以要写清楚 |
| `version` | 是 | Agent 自己的版本号（不是协议版本） |
| `provider` | 否 | 提供方的组织名和网址 |
| `iconUrl` / `documentationUrl` | 否 | 图标和文档链接 |

`description` 和后面 skill 的 `description` 值得多花心思。在多 Agent 系统里，"该把这件事交给谁"往往是由一个编排 Agent 的 LLM 根据这些描述来决定的，这和 MCP 里工具描述写得好不好会影响模型调用效果是一个道理。

### `supportedInterfaces`：怎么连

这是 v1.0 里很关键的一个字段。它是一个**有序列表**，每一项是一个 `AgentInterface`：

| 字段 | 说明 |
| --- | --- |
| `url` | 该接口的地址，生产环境必须是 HTTPS |
| `protocolBinding` | 协议绑定，官方的三种是 `JSONRPC`、`GRPC`、`HTTP+JSON`，也允许自定义 |
| `protocolVersion` | 这个接口实现的 A2A 协议版本，只写 `主版本.次版本`，如 `"1.0"`、`"0.3"` |
| `tenant` | 可选，多租户场景下调用时要带上的租户 ID |

规则是：

- 列表**按偏好排序**，第一项是 Agent 最推荐的接口。
- 客户端**必须**从前往后找第一个自己支持的组合来用。
- 同一个 Agent 可以在同一协议上暴露多个版本（比如同时提供 `0.3` 和 `1.0` 的 JSON-RPC 接口），方便老客户端平滑升级。

所以一个只会 JSON-RPC 的客户端看到上面的例子，会选第一项；一个偏好 gRPC 且两种都会的客户端，按规则仍然应该选第一项，因为 Agent 把 JSON-RPC 排在前面。

{{< admonition note "旧版对照" >}}
v0.3 里接口信息分散在顶层的 `url`、`preferredTransport`、`additionalInterfaces`、`protocolVersion` 几个字段。v1.0 统一成了 `supportedInterfaces` 列表，每个接口各自声明协议版本。
{{< /admonition >}}

`tenant` 字段是 v1.0 为多租户加的：一个服务可以托管很多租户的 Agent，客户端调用时把 tenant 带上（例如 REST 绑定下路径变为 `/{tenant}/message:send`），服务端据此路由。

### `capabilities`：支持哪些可选功能

| 字段 | 说明 |
| --- | --- |
| `streaming` | 是否支持流式（`SendStreamingMessage`、`SubscribeToTask`） |
| `pushNotifications` | 是否支持 Push 通知（Webhook） |
| `extendedAgentCard` | 是否提供鉴权后的扩展名片 |
| `extensions` | 支持的扩展列表，每项有 `uri`、`description`、`required`、`params` |

这些都是**可选能力**。规范要求：客户端调用了 Agent 没声明支持的能力时，Agent 必须返回明确的错误，比如没声明 `streaming` 却被调用了流式接口，要返回 `UnsupportedOperationError`；没声明 `pushNotifications` 却被调用了 Push 配置接口，要返回 `PushNotificationNotSupportedError`。反过来，客户端也**应该**在调用前先看 Agent Card，别去试探。

`extensions` 里的 `required: true` 表示"不支持这个扩展的客户端别来调我"，细节放到[第五篇]({{< ref "a2a-05-bindings.md" >}})讲。

### `skills`：会做什么

`skills` 是 Agent Card 的核心内容，每个 `AgentSkill` 描述 Agent 的一项能力：

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `id` | 是 | 技能的唯一标识 |
| `name` | 是 | 人类可读名称 |
| `description` | 是 | 详细描述 |
| `tags` | 是 | 关键词标签，便于检索和分类 |
| `examples` | 否 | 示例请求，可以是自然语言，也可以是结构化输入的样例 |
| `inputModes` / `outputModes` | 否 | 这个技能接受和产出的媒体类型，会覆盖 Agent 级别的默认值 |
| `securityRequirements` | 否 | 这个技能额外的安全要求 |

注意 skill 和 MCP 的 tool 很不一样：

- MCP 的 tool 有严格的 `inputSchema`（JSON Schema），调用方按 schema 构造参数直接调用。
- A2A 的 skill **没有**参数 schema，只有描述、标签、示例和媒体类型。客户端并不能"调用某个 skill"，它只是给 Agent 发一条消息，由 Agent 自己理解意图、决定用哪个技能。

这正是"不透明执行"原则的体现：skill 是**能力广告**，不是**函数签名**。

### `defaultInputModes` / `defaultOutputModes`

Agent 默认接受和产出的媒体类型（MIME type），例如 `text/plain`、`application/json`、`image/png`。客户端发消息时可以通过 `acceptedOutputModes` 告诉 Agent 自己能接受哪些输出格式，Agent 如果处理不了请求里的某种媒体类型，应返回 `ContentTypeNotSupportedError`。

### `securitySchemes` / `securityRequirements`：怎么认证

这两个字段的设计借鉴了 OpenAPI：

- `securitySchemes` 是一个 map，声明有哪些认证方案可用，支持 API Key、HTTP Auth（Bearer/Basic）、OAuth2、OpenID Connect、mTLS 五种。
- `securityRequirements` 声明调用时需要满足哪些方案，以及需要哪些 scope。

上面例子的意思是：用 Google 的 OIDC 登录，需要 `openid profile email` 三个 scope。凭证本身**不会**通过 A2A 协议交换，客户端要在带外（比如走 OAuth 流程）拿到 token，再放到每个请求的 HTTP 头里。这部分在[第六篇·安全]({{< ref "a2a-06-security.md" >}})详细展开。

## 发现机制：客户端怎么找到 Agent Card

规范列了三种方式：

**1. Well-Known URI**

最标准的方式。Agent Card 放在域名下的固定路径：

```text
https://{agent 的域名}/.well-known/agent-card.json
```

这个路径已经按 RFC 8615 的惯例在 IANA 注册。好处是只要知道域名就能发现，适合公开的 Agent。

{{< admonition note "旧版对照" >}}
早期版本（v0.2 及以前）用的是 `/.well-known/agent.json`，后来改名为 `agent-card.json`。
{{< /admonition >}}

**2. 注册中心 / 目录（Registry）**

企业内部或市场里可以有一个"Agent 目录"服务，集中存放 Agent Card，客户端按技能、标签、组织等条件查询。规范**没有**定义注册中心的 API，这是留给生态去做的。

**3. 直接配置**

把 Agent Card 的 URL 或内容直接写进客户端配置。适合内部固定的 Agent 之间的调用，最简单。

## 扩展名片（Extended Agent Card）

有些信息不适合公开：比如只对付费客户开放的高级技能、某个客户专属的配额。A2A 的做法是分两层：

- **公开名片**：放在 well-known 地址，任何人可以看。
- **扩展名片**：客户端认证之后，调用 `GetExtendedAgentCard`（REST 下是 `GET /extendedAgentCard`）获取，内容可以按调用者身份不同而不同。

Agent 在公开名片里用 `capabilities.extendedAgentCard: true` 声明自己提供扩展名片。客户端拿到扩展名片后，**应该**在本次认证会话期间用它替换缓存中的公开名片。

{{< mermaid >}}
sequenceDiagram
    participant C as Client
    participant S as A2A Server
    participant IdP as 身份提供方
    C->>S: GET /.well-known/agent-card.json
    S-->>C: 公开 Agent Card（extendedAgentCard: true）
    C->>IdP: 按 securitySchemes 走 OAuth/OIDC
    IdP-->>C: access token
    C->>S: GetExtendedAgentCard（Authorization: Bearer ...）
    S-->>C: 扩展 Agent Card（更多 skills）
{{< /mermaid >}}

安全上的提醒：扩展名片虽然要认证，但也**不应该**放内部服务地址、明文凭证这类泄漏了会出事的信息。

{{< admonition note "旧版对照" >}}
v0.3 用顶层字段 `supportsAuthenticatedExtendedCard` 声明，方法叫 `agent/getAuthenticatedExtendedCard`。v1.0 改为 `capabilities.extendedAgentCard`，方法名改为 `GetExtendedAgentCard`。
{{< /admonition >}}

## Agent Card 签名

Agent Card 声明了 Agent 的身份和接口地址，如果被篡改（比如中间人把 `url` 改成自己的服务器），后果很严重。HTTPS 只能保证"传输过程中没被改"和"这是 example.com 的服务器"，但如果名片是从注册中心或第三方转发拿到的，就需要更强的保证。

A2A 允许用 **JWS（JSON Web Signature，RFC 7515）** 给 Agent Card 签名，签名放在 `signatures` 数组里：

```json
{
  "name": "...",
  "...": "...",
  "signatures": [
    {
      "protected": "eyJhbGciOiJFUzI1NiIsInR5cCI6IkpPU0UiLCJraWQiOiJrZXktMSIsImprdSI6Imh0dHBzOi8vZXhhbXBsZS5jb20vYWdlbnQvandrcy5qc29uIn0",
      "signature": "QFdkNLNszlGj3z3u0YQGt_T9LixY3qtdQpZmsTdDHDe3fXV9y9-B3m2-XgCpzuhiLt8E0tV6HXoZKHv4GtHgKQ"
    }
  ]
}
```

`protected` 是 base64url 编码的 JWS 头，解码后是：

```json
{"alg":"ES256","typ":"JOSE","kid":"key-1","jku":"https://example.com/agent/jwks.json"}
```

- `alg`：签名算法；`kid`：密钥 ID；`jku`（可选）：公钥集合（JWKS）的地址。

### 签名过程中最容易踩的坑：规范化

JSON 的同一个对象可以有很多种写法（字段顺序、空格、数字格式），签名前必须把它变成**唯一的规范形式**，否则签名方和验证方算出来的字节不一样。A2A 规定用 **JCS（JSON Canonicalization Scheme，RFC 8785）**，并且在规范化之前还要先处理字段存在性：

1. 去掉 `signatures` 字段本身（不能自己签自己）。
2. 处理默认值：
   - 必填字段（REQUIRED）始终保留，哪怕值是空串或空数组；
   - 用 proto `optional` 修饰的字段，显式设置过就保留（哪怕是 `false`），没设置就去掉；
   - 其他字段如果是默认值（空数组、空串、0、false），去掉。
3. 按 RFC 8785 规范化：键按字典序排序、去掉无意义空白、数字和字符串用统一格式。

规范里的例子：

```json
{
  "name": "Example Agent",
  "description": "",
  "capabilities": {"streaming": false, "pushNotifications": false, "extensions": []},
  "skills": []
}
```

处理后：`description` 和 `skills` 是必填，保留；`streaming`、`pushNotifications` 是 `optional` 且显式设置了，保留；`extensions` 是非必填的空数组，去掉。最终规范形式：

```json
{"capabilities":{"pushNotifications":false,"streaming":false},"description":"","name":"Example Agent","skills":[]}
```

然后按标准 JWS 流程签名：签名输入是 `BASE64URL(protected头) + "." + BASE64URL(规范化后的名片)`。

### 验证过程

客户端验证时：

1. 从 `signatures` 里取出签名；
2. 用 `kid` 和 `jku`（或本地信任的密钥库）拿到公钥；
3. 对收到的名片做同样的处理：去默认值、去 `signatures`、JCS 规范化；
4. 验证签名。

`signatures` 是数组，允许多个签名并存，方便密钥轮换。规范建议客户端在信任一张名片前**至少验证一个签名**，公钥要通过 HTTPS 获取，过期或吊销的密钥不能用。

## 缓存

Agent Card 很少变，但客户端可能频繁读取，所以规范建议走标准 HTTP 缓存：

- 服务端**应该**返回 `Cache-Control: max-age=...`，以及基于 `version` 或内容哈希的 `ETag`；
- 客户端**应该**遵守 HTTP 缓存语义，过期后用 `If-None-Match` 做条件请求。

这也意味着：Agent 改了技能或接口，最好同时更新 `version`，让 ETag 跟着变。

## 小结

- Agent Card 是 A2A Server 必须提供的自描述文档，包含身份、接口、能力、技能、认证要求。
- `supportedInterfaces` 是有序列表，客户端选第一个自己支持的接口；每个接口单独声明协议版本。
- skill 是能力广告而不是函数签名，没有参数 schema，这一点和 MCP 的 tool 截然不同。
- 发现方式有三种：`/.well-known/agent-card.json`、注册中心、直接配置。
- 敏感能力放在需要认证的扩展名片里；名片可以用 JWS 签名，签名前要按 RFC 8785 规范化。

下一篇进入 A2A 的核心数据模型：[A2A 协议（三）：Task、Message、Part 与 Artifact]({{< ref "a2a-03-task-model.md" >}})。

## 参考资料

- [A2A Specification §4.4 Agent Discovery Objects、§8 Agent Discovery](https://a2a-protocol.org/latest/specification/)
- [RFC 7515: JSON Web Signature](https://www.rfc-editor.org/rfc/rfc7515)
- [RFC 8785: JSON Canonicalization Scheme](https://www.rfc-editor.org/rfc/rfc8785)
- [RFC 8615: Well-Known URIs](https://www.rfc-editor.org/rfc/rfc8615)
