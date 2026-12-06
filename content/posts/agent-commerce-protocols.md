---
title: "Agent 替你买东西，背后有几层协议：UCP、AP2 与 Agentic Commerce Protocol"
date: 2026-12-07T07:25:00+08:00
lastmod: 2026-12-07T07:25:00+08:00
draft: false
author: "种树者"
description: "当 AI agent 替用户下单付款时，谁来证明“用户真的同意了”？本文梳理 agent 电商的三层问题，以及 Google 的 UCP、AP2（现归 FIDO Alliance）和 OpenAI 与 Stripe 的 Agentic Commerce Protocol 各自解决哪一层"
images: []

tags: ["AI Agent", "AP2", "UCP", "协议", "支付"]
categories: ["AI"]

lightgallery: true
---

"帮我买两张周六的电影票，靠中间的位置，总价别超过 200 块。"

让 agent 完成这件事，比让它写代码、查资料难得多。难点不在 agent 够不够聪明，而在于**现有的支付体系是为"人直接操作"设计的**：信用卡风控、3DS 验证、争议处理，全都默认"点下付款按钮的是持卡人本人"。当按钮由 agent 来按，一连串问题就冒出来了：

- **授权**：有什么可验证的证据，说明用户授权了 agent 做**这一笔**购买？
- **意图真实性**：商家怎么确定 agent 的请求准确反映了用户的意思，而不是模型"幻觉"出来的？
- **责任**：买错了、被骗了，谁负责？用户、agent 开发者、商家、还是支付网络？

这篇文章梳理目前围绕这件事的几个主要协议。和前面 ACP、AG-UI 那几篇不同，这个领域**变化非常快**，所以这里不按协议逐个深挖，而是先把问题分层，再看每个协议站在哪一层。

{{< admonition warning "时效说明" >}}
本文信息截至 **2026 年 12 月**。这几个协议都还在快速演进，治理归属、版本号、商业落地情况都可能很快变化，请以各协议官网为准。
{{< /admonition >}}

## 先把问题分成三层

agent 帮用户买东西，大致要经过三个环节：

{{< mermaid >}}
graph LR
    A[1. 发现<br/>有什么商品、什么价格] --> B[2. 结账<br/>组购物车、选配送、算总价、下单]
    B --> C[3. 支付授权<br/>证明用户同意了这笔钱]
{{< /mermaid >}}

1. **发现**：agent 要能查商品目录、库存、价格。这一层很多时候用 MCP 工具就能做。
2. **结账**：agent 和商家之间要有一套标准接口来创建购物车、更新收货地址、选择配送方式、计算税费和总价、最终下单。这一层的代表是 **UCP** 和 **Agentic Commerce Protocol**。
3. **支付授权**：付款时，要有**密码学证据**证明用户同意了这笔交易，并且让卡组织、发卡行、支付机构都能验证。这一层的代表是 **AP2**。

有了这个分层，几个协议的关系就清楚了：**UCP 和 Agentic Commerce Protocol 在结账层有竞争关系；AP2 是支付层的安全机制，可以叠加在结账协议之上。**

## UCP：Google 主导的"通用商务协议"

**Universal Commerce Protocol（UCP）** 由 Google 在 2026 年 1 月发布，和 Shopify、Etsy、Wayfair、Target、Walmart 等一起开发。它的目标是给"平台"（AI agent、App、采购系统）和"商家"之间定一套通用语言，覆盖从发现到下单再到售后的整个流程。

### 核心概念

UCP 有四个角色：**平台**（Platform，消费能力的一方，比如 AI 购物助手）、**商家**（Business，暴露能力的一方，通常是记录商户 Merchant of Record）、**凭证提供方**（Credential Provider，比如数字钱包，负责保管支付凭证和地址）、**支付服务商**（PSP，比如 Stripe、Adyen）。

协议由三种构件组成：

- **能力（Capability）**：协议的"动词"，用反向域名命名，带日期版本。比如：

  | 能力 | 作用 |
  | - | - |
  | `dev.ucp.shopping.checkout` | 创建和完成结账会话 |
  | `dev.ucp.shopping.cart` | 结账前的购物车管理 |
  | `dev.ucp.shopping.catalog.search` | 搜索商品目录 |
  | `dev.ucp.shopping.order` | 订单生命周期事件 |
  | `dev.ucp.common.identity_linking` | 基于 OAuth 的账户关联（会员、积分） |

- **扩展（Extension）**：在某个能力上叠加功能，比如折扣（`discount`）、配送（`fulfillment`）、3DS 验证、分期付款，以及后面要讲的 **AP2 授权（`ap2_mandate`）**。扩展的父能力没有协商成功时，扩展会被自动剪掉。
- **服务（Service）**：同一组能力可以通过多种传输方式提供：REST（OpenAPI）、**MCP**、**A2A**，以及嵌入式集成。

### 发现与协商

商家在 `/.well-known/ucp` 发布一份**档案（profile）**，声明自己支持哪些能力和扩展、各自什么版本。平台读取档案，取双方都支持的交集，之后每次响应都会确认实际使用的能力版本。这种"去中心化发现 + 能力协商"的方式，和 A2A 的 Agent Card、MCP 的能力协商思路一致。

### 发展现状

UCP 这一年的扩张速度很快：

- **治理**：2026 年 4 月 Stripe 加入治理委员会，与 Google、Shopify 并列；技术委员会扩大到 16 席，新成员来自 Amazon、Meta、Microsoft、Salesforce 等。
- **版本**：采用日期版本，2026 年发布了 01-11、01-23、04-08、08-25 几个稳定版。08-25 版加入了 3DS2、多垂直领域支持等。
- **垂直领域**：成立了餐饮（DoorDash、Uber Eats、Square、Toast 等）、酒店住宿（Booking.com、Expedia、Marriott、Hilton、携程等）、支付（Adyen、蚂蚁国际、Coinbase、PayPal、Stripe 等）几个技术委员会，餐饮下单和酒店预订的草案规范已经合入。
- **产品**：Google 在 AI Mode 和 Gemini 里用 UCP 实现原生下单。

可以说，UCP 正在从"购物结账协议"变成一个覆盖多个行业的通用商务协议。

## Agentic Commerce Protocol：OpenAI 和 Stripe 的方案

**Agentic Commerce Protocol** 由 OpenAI 和 Stripe 在 2025 年 9 月发布，Apache 2.0 开源。它和 UCP 处在同一层，但范围更聚焦：**定义 agent 和商家之间的结账接口**。

商家只需要实现几个 REST 端点（也可以通过 MCP 提供）：

| 端点 | 作用 |
| - | - |
| `POST /checkout_sessions` | 创建购物车 |
| `POST /checkout_sessions/{id}` | 更新（数量、地址、配送方式等） |
| `GET /checkout_sessions/{id}` | 查询当前状态 |
| `POST /checkout_sessions/{id}/complete` | 完成支付 |
| `POST /checkout_sessions/{id}/cancel` | 取消 |

设计要点：

- **商家是权威**：每次响应都返回完整的购物车状态（商品、总价、提示信息、配送选项），agent 照着渲染，不需要自己猜。
- **商家仍是记录商户**，自己决定卖什么、怎么履约。
- **支付凭证不经过 agent**：完成支付时，agent 传给商家的是一个**支付令牌**（Stripe 的实现叫 Shared Payment Token），而不是卡号。商家用自己的支付服务商处理。

它的旗舰落地是 ChatGPT 里的 **Instant Checkout**（在对话里直接下单）。不过据 CNBC 等媒体报道，OpenAI 在 **2026 年 3 月**结束了独立的 Instant Checkout 体验，转向"在 ChatGPT 里发现商品、在商家自己的网站结账"。**协议本身仍在维护**，目前主要用于把商家的商品数据带进 ChatGPT 的发现环节。

这件事本身就很说明问题：**结账层的技术标准好定，消费者愿不愿意让 agent 直接付钱、商家愿不愿意让出结账页，才是更难的部分。**

## AP2：证明"用户确实同意了"

**Agent Payments Protocol（AP2）** 由 Google 在 2025 年 9 月发布，首发就有 60 多家合作伙伴，包括 Mastercard、PayPal、Coinbase 等。**2026 年 4 月**，Google 把 AP2 捐给了 **FIDO Alliance**（就是制定 Passkey 等认证标准的那个组织），同时发布了 v0.2。后续的规范工作在 FIDO 进行。

AP2 不管购物车怎么组、订单怎么下，它只解决一件事：**用可验证的密码学凭证，把"用户的意图"和"实际的交易"绑在一起。** 它的核心原则叫 *Verifiable Intent, Not Inferred Action*：交易必须锚定在确定性的、不可抵赖的意图证明上，而不是依赖对模型输出的解读。

### 角色

AP2 定义了五个角色：

- **购物 agent（Shopping Agent）**：发现商品、组装结账、执行购买。**它被假设为不可信的**，因为 LLM 的输出是概率性的，可能出错或被注入。
- **凭证提供方（Credential Provider）**：持有用户的支付凭证，验证 agent 有没有权限使用。
- **商家（Merchant）**：提供并完成结账。
- **商户支付处理方（Merchant Payment Processor）**：处理付款，验证凭证是否被授权用于这笔结账。
- **可信界面（Trusted Surface）**：负责向用户展示内容并获取知情同意的界面，**必须是非 agent 的确定性代码**，比如银行 App、钱包的确认页。

一个关键设计：所有验证都必须在**确定性代码**里完成，不管这个角色本身是不是 agent。

### 两种授权凭证（Mandate）

v0.2 定义了两种 Mandate，格式是 **SD-JWT**（支持选择性披露的 JWT 凭证）：

- **结账授权（Checkout Mandate）**：证明 agent 被授权购买**这一份**结账内容。它里面放着商家签名的结账 JWT 和它的哈希。由商家验证。
- **支付授权（Payment Mandate）**：证明 agent 被授权为**这一份**结账付款，包含收款方、金额、支付工具，并通过结账 JWT 的哈希和具体结账绑定。由凭证提供方、卡组织和支付处理方验证。

因为两份凭证都绑定到同一个结账哈希，agent 既不能偷换商品，也不能篡改金额或把授权挪到别的交易上重放。出了争议，卡组织可以拿用户签名的 Mandate 和争议内容对比，判断责任。

{{< admonition note "版本差异" >}}
AP2 早期（v0.1）的介绍里常见的是 Intent Mandate、Cart Mandate、Payment Mandate 三种凭证。v0.2 调整为 Checkout Mandate 和 Payment Mandate 两种，并用"开放 / 关闭"两种状态来表达用户事先给定的约束。看资料时注意区分版本。
{{< /admonition >}}

### 两种模式：人在场与人不在场

- **人在场（Human Present，直接模式）**：用户在可信界面上直接看到最终的结账内容并确认，签出"关闭"状态的 Mandate。这其实和传统电商很接近。
- **人不在场（Human Not Present，自主模式）**：这是 v0.2 的重点。比如"降到 100 美元以下就帮我买这双鞋"。用户事先在可信界面上签一份"开放"状态的 Mandate，里面写的是**约束条件**：允许的商家、可接受的商品、金额范围、预算、重复频率、执行日期等。之后条件满足时，agent 用自己的密钥签出"关闭"的 Mandate，验证方检查它是否落在用户签过的约束之内。

{{< mermaid >}}
sequenceDiagram
    participant U as 用户
    participant TS as 可信界面
    participant SA as 购物 Agent
    participant M as 商家
    participant CP as 凭证提供方
    U->>SA: "降到 100 美元以下就买"
    SA->>TS: 约束条件
    TS->>U: 展示并请求确认（生物识别等）
    U-->>TS: 确认
    TS-->>SA: 用户签名的开放 Mandate
    Note over SA: ……等待条件满足……
    SA->>M: 组装结账
    M-->>SA: 商家签名的结账 JWT
    SA->>SA: 用 agent 密钥签出关闭 Mandate
    SA->>CP: Payment Mandate（附开放 Mandate）
    CP-->>SA: 支付凭证
    SA->>M: Checkout Mandate + 支付凭证
    M-->>SA: 结账回执
{{< /mermaid >}}

### 支付方式无关

AP2 刻意做成和支付方式无关：信用卡、实时转账、稳定币都可以。Google 还发布了一个把 A2A 和 x402（基于 HTTP 402 状态码的加密货币支付标准）结合起来的参考实现 a2a-x402，并表示会逐步和 AP2 对齐。

## 三者怎么配合

把这几个协议放回最开始的分层：

| | 发现 | 结账 | 支付授权 |
| - | - | - | - |
| **UCP** | ✓（目录搜索、商品查询） | ✓ | 通过 `ap2_mandate` 扩展接入 AP2 |
| **Agentic Commerce Protocol** | 商品数据进入 ChatGPT 发现 | ✓ | 支付令牌（如 Stripe Shared Payment Token） |
| **AP2** | | | ✓（Mandate 凭证） |
| **MCP / A2A** | 作为传输方式承载上面的协议 | | |

UCP 和 AP2 的组合是目前设计得最完整的一条链路。UCP 文档里描述的流程是：

1. 商家在发现文档里声明支持 AP2 扩展；
2. 平台在创建结账会话时启用 AP2；
3. 商家返回结账状态的签名；
4. 用户同意后，平台生成 Checkout Mandate 和 Payment Mandate；
5. 平台把两份 Mandate 提交到商家的完成接口；
6. 商家验证 Checkout Mandate，支付处理方验证 Payment Mandate；
7. 验证通过，扣款下单。

AP2 的 FAQ 里给的建议也很直白：如果你是商家，想在 Google 的 AI Mode 和 Gemini 里支持直接下单，用 UCP；如果要支持 agent 在用户不在场时自主购买，再叠加 AP2 扩展。在 Google 的生态之外，两个 agent 之间的支付流程也可以直接用 AP2。

## 我的看法

1. **"支付授权"这一层最有长期价值**。结账接口怎么定，本质是商业谈判，最后可能像今天的电商 API 一样各家并存。但"用密码学证明用户意图"是 agent 支付绕不过去的基础设施，而且交给 FIDO 这样的中立组织之后，被卡组织和银行采纳的可能性大了很多。
2. **"人不在场"是真正的新东西**。人在场的 agent 购物，本质上就是换了个界面的电商。只有当 agent 可以在用户事先划定的边界内自主下单，才需要一整套新的信任机制，这也是 AP2 v0.2 的重点。
3. **落地比标准慢**。Instant Checkout 的收缩说明，用户对"让 agent 直接花钱"的接受度、商家对"让出结账页"的意愿，都比技术成熟得慢。这个领域值得关注，但不用急着押注某一个协议。

## 参考

- [UCP 官网](https://ucp.dev) / [Core Concepts](https://ucp.dev/documentation/core-concepts/) / [UCP and AP2](https://ucp.dev/documentation/ucp-and-ap2/) / [Announcements](https://ucp.dev/documentation/announcements/)
- [AP2 官网](https://ap2-protocol.org) / [AP2 规范（v0.2）](https://ap2-protocol.org/ap2/specification/) / [AP2 FAQ](https://ap2-protocol.org/faq/)
- [Google：把 AP2 捐给 FIDO Alliance](https://blog.google/products-and-platforms/platforms/google-pay/agent-payments-protocol-fido-alliance/)
- [FIDO Alliance：Google donates Agent Payments Protocol](https://fidoalliance.org/google-donates-agent-payments-protocol-to-fido-alliance/)
- [Agentic Commerce Protocol](https://www.agenticcommerce.dev) / [GitHub](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol)
- [Stripe：Agentic Commerce](https://docs.stripe.com/agentic-commerce)
- [OpenAI Kills Instant Checkout（Enterprise DNA）](https://enterprisedna.co/resources/news/openai-agentic-commerce-protocol-walmart-sparky/)
