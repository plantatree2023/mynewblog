---
weight: 4
title: "Envoy 开发者指南（十五）：贡献流程与开发守则"
date: 2026-12-07T08:45:00+08:00
lastmod: 2026-12-07T08:45:00+08:00
draft: false
author: "种树者"
description: "Envoy 上游贡献的完整流程：错误处理宏与禁止异常的规则、runtime guard、changelog 片段、API 兼容性规则、DCO、PR 模板与标题格式、生成式 AI 政策、扩展政策、安全问题上报，以及一份 Envoy 开发常见坑的清单"
images: []

tags: ["Envoy", "Envoy 源码", "开源贡献"]
categories: ["云原生"]

lightgallery: true
---

前面十四篇讲的都是"代码怎么写"。这最后一篇讲"代码怎么进到上游"：Envoy 对错误处理、行为变更、API 兼容性、提交流程都有明确的规则，不了解这些规则的 PR 往往要来回好几轮才能合并。文章最后整理了一份 Envoy 开发里最常见的坑，可以当作提交前的自查清单。

<!--more-->

## 先看哪些文档

Envoy 仓库根目录有几份文档，开始贡献前值得通读一遍：

| 文档 | 内容 |
| --- | --- |
| `CONTRIBUTING.md` | 贡献流程总纲：沟通、破坏性变更政策、PR 要求、runtime guard、DCO |
| `PULL_REQUESTS.md` | PR 模板里每个字段该怎么填 |
| `STYLE.md` | C++ 风格（在 Google 风格基础上的差异）、错误处理哲学、测试的封闭性要求 |
| `api/STYLE.md`、`api/API_VERSIONING.md`、`api/review_checklist.md` | API（proto）的风格、兼容性规则和评审清单 |
| `EXTENSION_POLICY.md` | 新增和移除扩展的流程，扩展的 status 和 security_posture |
| `SECURITY.md` | 安全漏洞的私下上报流程 |
| `AGENTS.md` | 给 AI 编码助手的说明，但它把上面几份文档的要点浓缩成了一页，人类开发者用来速查也很合适 |

## 错误处理：四个宏和一条铁律

### 铁律：数据面不加异常

`STYLE.md` 写得很明确：**控制面允许异常，但新代码不鼓励；数据面禁止新增异常。** 数据面代码（filter 的 `decodeHeaders` 等回调、codec、连接池）里抛异常，轻则导致请求处理状态错乱，重则让整个 worker 崩溃。

控制面这些年也在逐步"去异常化"：越来越多的配置加载路径改成返回 `absl::Status` / `absl::StatusOr<T>`。写新代码时配合这几个宏（定义在 `envoy/common/exception.h`）：

```cpp
absl::StatusOr<std::unique_ptr<MyConfig>> MyConfig::create(const ProtoConfig& proto) {
  absl::Status creation_status = absl::OkStatus();
  auto config = std::unique_ptr<MyConfig>(new MyConfig(proto, creation_status));
  RETURN_IF_NOT_OK(creation_status);
  return config;
}

// 在仍然允许异常的老路径上，把 Status 转成异常
THROW_IF_NOT_OK(loader().mergeValues(values));
```

构造函数无法返回 Status，所以常见的写法是像上面这样，传一个 `absl::Status&` 给构造函数，再用静态的 `create()` 工厂函数检查它。第十一篇里推荐的 `UnifiedFactoryBase` 也是返回 `absl::StatusOr<Http::FilterFactoryCb>`。

### 四个断言宏

`source/common/common/assert.h` 里定义了 Envoy 的断言体系：

| 宏 | debug 构建 | release 构建 | 用在哪里 |
| --- | --- | --- | --- |
| `ASSERT(cond)` | 失败即 abort | 不检查 | 可证明的内部不变量、前置/后置条件 |
| `RELEASE_ASSERT(cond, msg)` | 失败即 abort | 失败即 abort | 失败后进程无法继续的情况，例如 OOM、死锁 |
| `ENVOY_BUG(cond, msg)` | 失败即 abort | 打日志，`server.envoy_bug_failures` 计数器加一，继续运行 | 复杂、不确定的不变量，需要在生产环境可观测，并且违反后 Envoy 还能安全运行 |
| `PANIC(msg)` | abort | abort | 不可能到达的分支，例如 `PANIC_DUE_TO_CORRUPT_ENUM` |

还有 `IS_ENVOY_BUG(msg)`，相当于 `ENVOY_BUG(false, msg)`，用在"不应该走到这里"的分支上。

`STYLE.md` 给了几条判断原则：

- **不要对外部条件 `ASSERT`**。来自下游或上游流量的数据、扩展返回的值、系统调用的返回码，这些都可能出错，要么正常处理错误（必要时加 `ENVOY_BUG` 便于发现），要么在确实无法恢复时用 `RELEASE_ASSERT`。
- **不要写马上就会以明显方式崩溃的断言**，例如 `ASSERT(foo != nullptr); foo->doSomething();`，下一行解引用空指针本身就会崩溃。
- `ASSERT` 是常态，`RELEASE_ASSERT` 是例外。让进程退出必须有充分的理由。
- 新 filter 遇到"按理说不会发生、但万一发生了也能兜底"的情况，优先用 `ENVOY_BUG`，并写好兜底逻辑。

这四个宏怎么测，上一篇讲过：`EXPECT_DEBUG_DEATH` 测 `ASSERT`，`EXPECT_ENVOY_BUG` 测 `ENVOY_BUG`，`EXPECT_DEATH` 测 `RELEASE_ASSERT` 和 `PANIC`。

## Runtime guard：改行为必须能回退

Envoy 的部署规模和多样性决定了"行为变化"是有风险的，哪怕是修 bug。规则是：**高风险的改动，以及大多数用户可见、又没有配置开关控制的协议处理变化（例如新增或修改 HTTP header、改变 HTTP 的序列化方式），都要加 runtime guard**，新旧两条代码路径并存一段时间。

### 怎么加

在 `source/common/runtime/runtime_features.cc` 里声明：

```cpp
RUNTIME_GUARD(envoy_reloadable_features_my_new_behavior);         // 默认 true
FALSE_RUNTIME_GUARD(envoy_reloadable_features_my_risky_behavior); // 默认 false，要加 TODO 说明何时翻转
```

代码里检查：

```cpp
if (Runtime::runtimeFeatureEnabled("envoy.reloadable_features.my_new_behavior")) {
  // 新代码路径
} else {
  // 旧代码路径
}
```

注意名字的转换：声明时是下划线 `envoy_reloadable_features_xxx`，检查时是点号 `envoy.reloadable_features.xxx`。

### 几个要点

- **`reloadable_features` 必须能在运行时安全地翻转**。如果对象生命周期很短（比如每个连接、每个 HCM 实例），可以在构造时读一次缓存到成员变量里；长生命周期的对象不能这样做，否则翻转 runtime 后旧行为不会消失。
- **新旧两条路径都要 100% 覆盖**，测试里用 `TestScopedRuntime` 分别测 true 和 false。
- 默认值可以在第一个 PR 里就设成 true，也可以过一段时间再翻，由作者和 reviewer 商定。发布新版本时一般会把所有 guard 都打开。
- 重构类的旧路径在一个版本、积累了一些生产运行时间后就可以清理；行为变化类的旧路径，如果六个月内没有用户提出问题，就会被移除。
- changelog 里要写清楚**怎么回退**，见下一节。

## Changelog：每个改动一个片段文件

用户可见的改动，以及影响扩展开发者的改动（例如 filter API 变化），都必须带 release note。现在的 release note 不再是往一个大 yaml 里加条目，而是**每个改动一个独立的 rst 片段文件**，避免多个 PR 之间的合并冲突：

```text
changelogs/current/<section>/<area>__<short-description>.rst
```

`section` 是固定的几个目录：

| section | 含义 |
| --- | --- |
| `behavior_changes` | 不兼容的行为变化，用户可能需要改部署 |
| `minor_behavior_changes` | 可能影响少数用户的行为变化 |
| `bug_fixes` | bug 修复 |
| `removed_config_or_runtime` | 弃用期结束后移除的配置或 runtime guard |
| `new_features` | 新功能 |
| `deprecated` | 新弃用的配置 |

`area` 必须是 `changelogs/changelogs.yaml` 里列出的规范名称（例如 `http`、`router`、`ext_proc`），名字里的 `/` 要写成 `~`。新增 area 需要改这个 yaml 文件。

一个带 runtime guard 的行为变化，片段文件应该同时写清楚变化本身和回退方法：

```rst
HTTP request header validation is now performed before route selection. This behavioral change can
be temporarily reverted by setting runtime guard
``envoy.reloadable_features.http_validate_headers_before_route_selection`` to ``false``.
```

一个改动同时属于多个 section 时，只写在最重要的那个里。例如一个引入了不兼容行为的 bug 修复，写在 `behavior_changes` 里，不要再写进 `bug_fixes`。

## API 兼容性规则

xDS API 不只是 Envoy 在用，gRPC、各种控制面都在消费它，所以兼容性规则比普通 proto 开发更严格（`api/API_VERSIONING.md`）：

- **不能重新编号字段，不能改字段类型**。这是 proto 的通用规则。
- **不能重命名字段和包名**。重命名不影响二进制 wire 格式，但会破坏 YAML/JSON 和 text proto 的加载，而 Envoy 把 YAML/JSON 视为一等输入。
- **不能把单值字段改成 repeated**，因为会改变 JSON 表示。
- **不要用 `oneof` 包住已有字段**，会让 Go 等语言的生成代码大量变动。
- `vNalpha` 包、带 `work_in_progress` 注解的 proto 不受这些限制。

`api/STYLE.md` 里还有很多具体规则，写新扩展的 proto 时最常用到的几条：

- 可能需要非零默认值、或者默认值以后可能改变的字段，用包装类型（`google.protobuf.UInt32Value`、`BoolValue` 等），而不是裸的标量。
- 时间字段用 `google.protobuf.Duration`，并且用 `validate.rules` 限定范围，因为 Duration 可以是负数。
- 用 PGV 注解（`validate.rules`）写清楚字段约束。上一篇提到，新 filter 会自动进入 fuzz 测试，约束写在 proto 里比在构造函数里检查可靠得多。
- 还没有实现的字段用 `[#not-implemented-hide:]` 注释隐藏。
- 每个扩展的配置 proto 要有 `[#extension: envoy.filters.http.xxx]` 注释，和 `extensions_metadata.yaml` 对应。

改了 `api/` 下的任何东西，都要对照 `api/review_checklist.md` 自查，PR 会自动请求 `@envoyproxy/api-shepherds` 评审。

### 弃用流程

弃用一个字段的前提是已经有替代方案。弃用后：

1. 第一个版本周期：使用弃用字段会打警告，并增加 `runtime.deprecated_feature_use` 计数器。
2. 第二个版本周期：使用弃用字段会导致配置加载失败，除非通过 runtime 显式允许。
3. 下一个 API 大版本：彻底删除。

设置 runtime `envoy.features.fail_on_any_deprecated_feature` 可以让所有弃用字段立刻按"加载失败"处理，适合在 CI 里提前发现自己还在用的弃用配置。弃用要在 commit message 里说明，并在 `changelogs/current/deprecated/` 下加片段。

## 提交 PR

### 动手之前

- **大功能先开 issue 讨论**。"大功能"的定义是：除测试外改动超过 100 行，或者改变了用户可见的行为。小补丁和 bug 修复不需要事先沟通。
- **新扩展要找 sponsor**。按 `EXTENSION_POLICY.md`，每个新扩展必须有一位现任 maintainer 做 sponsor，还要指定两位 reviewer 写进 `CODEOWNERS`。扩展的 PR 不能修改核心代码，需要改核心的部分要拆成单独的 PR 走正常评审。
- **扩展要标 status 和 security_posture**。`status` 是 `stable`、`alpha` 或 `wip`；`security_posture` 说明它能否抵御不可信的下游或上游流量（例如 `robust_to_untrusted_downstream`）。这两个字段写在 `source/extensions/extensions_metadata.yaml` 里，第十一篇里的示例有完整写法。
- **安装 git hooks**：`./support/bootstrap`。它会在 commit 时自动加 DCO 签名，并在 push 前跑一些检查。

### DCO

Envoy 要求每个 commit 都有 DCO（Developer Certificate of Origin）签名，即 commit message 末尾的一行：

```text
Signed-off-by: Your Name <you@example.com>
```

用 `git commit -s` 生成，或者装了上面的 hooks 后自动生成。DCO 检查不过的 PR 不会被合并。如果漏签了，需要 `git commit --amend -s` 或 rebase 补签，然后强推，这是 Envoy 里**唯一**推荐强推的情况。

### 标题和模板

PR 标题的格式是 `子系统: 描述`，**两部分都用小写**：

```text
router: add x-envoy-overloaded header
tls: add support for specifying TLS session ticket keys
docs: fix grammar error
```

PR 描述用仓库的模板（`PULL_REQUEST_TEMPLATE.md`），每个字段的含义在 `PULL_REQUESTS.md` 里：

```text
Commit Message:
Additional Description:
Risk Level:
Testing:
Docs Changes:
Release Notes:
Platform Specific Features:
[Optional Runtime guard:]
[Optional Fixes #Issue]
[Optional Fixes commit #PR or SHA]
[Optional Deprecated:]
[Optional API Considerations:]
```

- **Commit Message** 会成为最终合并时的 commit message（Envoy 用 squash merge），所以要写清楚改了什么、修复前后的行为差异、怎么开启。评审过程中改动方向变了，要同步更新这个字段。
- **Risk Level** 只有三档：Low 是小的 bug 修复或可选的小功能；Medium 是默认不开启的新功能（例如新 filter），或者对已有组件的中小改动；High 是流控、关键组件重写这类复杂改动。
- **Testing** 写做了哪些测试：单元测试、集成测试、手动测试。改动风险越高，测试应该越全面。
- **Docs Changes** 和 **Release Notes** 没有就写 N/A。对数据面做了结构性改动的 PR，还要同步更新文档里的 "Life of a Request"。
- 修复 issue 的 PR 以 `Fixes #XXX` 结尾。修复或回滚某个有问题的提交时，加 `Fixes commit #PR`，便于自动化工具追踪。

### 评审中

- **不要以 draft 状态提交**。draft PR 很可能不会被分配 reviewer。
- **评审开始后不要 rebase，不要强推**（补 DCO 除外）。强推会让 GitHub 的界面要求 reviewer 从头再看一遍。要同步 main 就 merge：`git fetch origin main && git merge origin/main`。最终是 squash 合并，提交数量无所谓。
- **PR 超过 7 天没有进展可能会被关闭**，之后可以再打开。
- 核心代码的 PR 一般需要一位 senior maintainer 评审；只改测试、扩展、工具、文档的 PR 由 maintainer 或 senior extension maintainer 评审即可。新扩展和新功能至少要有一位**来自其他公司**的 approver，避免把某家公司专用的捷径塞进上游。

### 生成式 AI 政策

`CONTRIBUTING.md` 里有一节专门讲生成式 AI 的使用规则。允许用 AI 辅助写代码和测试，但要求：

- 你完全理解提交的改动，能回答 reviewer 的问题，能按要求修改，即使 AI 助手做不到。
- 用 AI 起草的回复，要自己编辑校对后再发。
- **在 PR 描述里说明用了 AI**。
- 生成的代码必须能以 Envoy 的许可证发布。
- 只为了方便 AI 理解代码而写的注释，提交前要删掉；只复述代码在做什么的注释没有价值。

明确不允许的是：提交者自己不理解、不愿意负责的 PR，以及随手在别人的 PR 上调用 AI 评审却不跟进。

### 安全问题

**修复任何崩溃或潜在安全问题时，不要直接开 PR。** PR 模板最顶部就写着这条。正确做法是在 GitHub 上开一个 Security Advisory（首选），或者发邮件到 envoy-security 邮件列表，由 Product Security Team 走私下修复和协调披露的流程（见 `SECURITY.md`）。这是因为一个"修复空指针崩溃"的公开 PR，本身就向攻击者暴露了一个可以远程触发的 DoS。

如果你不确定一个崩溃是否能被外部流量触发，按安全问题处理。

### 提交前自查

```bash
tools/local_fix_format.sh -main                            # 格式
bazel test -c dbg //test/extensions/filters/http/my_filter/...  # debug 构建下测试，ASSERT 生效
./ci/run_envoy_docker.sh './ci/do_ci.sh coverage //test/extensions/filters/http/my_filter/...'  # 覆盖率
```

格式检查失败是 CI 最常见的失败原因，第十三篇里有详细说明。

## Envoy 开发常见坑清单

最后，把前面各篇里分散提到的坑集中列在一起。这些问题在 code review 里出现的频率非常高，提交前对照检查一遍能省下很多来回。

### 生命周期

1. **`onDestroy()` 之后不能再碰回调**。filter 发起了异步操作（gRPC 调用、HTTP 调用、定时器），必须在 `onDestroy()` 里取消。否则异步结果回来时，filter 和它的 callbacks 可能已经被销毁了。（第五篇）
2. **lambda 捕获 `this` 要小心**。投递到 dispatcher 的任务、定时器回调、异步客户端回调，执行时 `this` 可能已经不在了。要么保证在析构前取消，要么捕获 `weak_ptr`。
3. **对象在 dispatcher 上延迟删除**。连接、流等对象通过 `deferredDelete` 在本轮事件循环结束后才真正释放，所以在回调里"删除"了对象之后，同一轮里还可能有对它的访问。理解这一点才能读懂很多看起来"多余"的状态检查。（第一篇）
4. **header 的引用在修改后可能失效**。`headers.get(...)` 返回的结果是指向 header map 内部条目的指针，之后删除或替换这个 header（`remove`、`setCopy` 等）会让它变成悬空引用。需要在修改之后继续使用的值，先拷贝出来。

### 线程

5. **worker 线程只访问自己的数据**。跨线程共享状态要么是只读的（配置对象在创建后就不再修改），要么通过 TLS slot 分发，要么用原子变量或加锁并用 `ABSL_GUARDED_BY` 注解。主线程专用的代码用 `ASSERT_IS_MAIN_OR_TEST_THREAD()` 标出来。（第一篇）
6. **不要阻塞 worker 线程**。同步的 DNS 解析、文件 IO、`sleep`、长时间持锁，都会拖住这个 worker 上所有的连接。
7. **配置对象要线程安全**。`FilterConfig` 由所有 worker 共享，构造完成后不要在请求处理路径上修改它；每个请求的状态放在 filter 实例里。

### 热路径性能

8. **不要在请求处理路径上做可以在配置阶段做的事**。正则编译、字符串解析、查表构建都放到配置对象的构造函数里。
9. **不要在请求路径上动态创建 stat**。`scope.counterFromString(...)` 每次都要访问符号表并加锁。固定的 stat 在配置阶段用 `StatNamePool` 或 stats 宏预先创建；名字确实动态的，也要尽量缓存。（第十二篇）
10. **避免不必要的拷贝和分配**。用 `absl::string_view` 而不是 `std::string` 传参；Buffer 用 `move()` 转移而不是复制；不要为了读 body 把整个 buffer `toString()`。

### 流程控制

11. **返回 `StopIteration` 就要负责继续**。filter 返回了 `StopIteration` 或 `StopAllIterationAndBuffer`，之后一定要在某个时刻调用 `continueDecoding()` / `continueEncoding()`，或者发本地回复结束请求，否则请求会挂起直到超时。（第五篇）
12. **发了本地回复要返回 `StopIteration`**。`sendLocalReply()` 之后如果返回 `Continue`，filter manager 会继续往后迭代，导致各种奇怪的错误。
13. **正确处理 `end_stream`**。请求可能只有 header（`end_stream=true`），可能 body 后面还有 trailers，也可能 body 是空的。只处理 body 的 filter 要考虑"根本没有 body"的情况。
14. **`readDisable` 是计数的**。每次 `readDisable(true)` 都要有对应的 `readDisable(false)`，多调或少调都会让连接永远不读或者提前读。（第六篇）
15. **缓存 body 要遵守 buffer limit**。用 callbacks 的 `bufferLimit()` 检查（老的 `decoderBufferLimit()` 已经弃用），超限要返回 413 或者按设计处理，不能无限缓存；自己攒数据的 filter 还要自己触发水位回调。（第六篇）

### 行为变化与兼容

16. **改行为要加 runtime guard，两条路径都要测**。
17. **不要改已发布 API 的字段名、编号、类型**。
18. **不要依赖未文档化的行为**。上游对文档之外的行为不做兼容保证，自己的扩展依赖了某个"碰巧如此"的行为，升级时就可能出问题。
19. **非 POD 的全局或静态变量是禁止的**，包括 `std::string`。需要时用 `CONSTRUCT_ON_FIRST_USE` 宏。

### 测试

20. **测试必须封闭、确定**：端口用 0，路径用 `TestEnvironment` 生成，时间用模拟时间，随机数用 `MockRandomGenerator`，不访问外部网络。
21. **集成测试等待异步结果**，不要在请求结束后立即断言 stats。

## 小结

这个系列从线程模型讲到了贡献流程，覆盖了 Envoy 开发者日常会接触的大部分子系统。回顾一下最核心的几点：

- **线程模型**决定了 Envoy 的一切：每个 worker 是一个单线程的事件循环，跨线程通信靠投递和 TLS。
- **filter chain** 是扩展 Envoy 的主要方式，理解它的迭代、暂停、继续和水位机制，是写出正确 filter 的前提。
- **xDS** 让 Envoy 的配置是动态的，所有配置对象都要考虑热更新和线程安全。
- **测试和规范**是上游贡献的门槛，也是保证代码质量的手段。

Envoy 的代码量很大，但设计非常一致。掌握了这些基础，读任何一个子系统的代码都会顺畅很多。

## 参考资料

- [CONTRIBUTING.md](https://github.com/envoyproxy/envoy/blob/main/CONTRIBUTING.md)
- [PULL_REQUESTS.md](https://github.com/envoyproxy/envoy/blob/main/PULL_REQUESTS.md)
- [STYLE.md](https://github.com/envoyproxy/envoy/blob/main/STYLE.md)
- [api/API_VERSIONING.md](https://github.com/envoyproxy/envoy/blob/main/api/API_VERSIONING.md)
- [api/STYLE.md](https://github.com/envoyproxy/envoy/blob/main/api/STYLE.md)
- [api/review_checklist.md](https://github.com/envoyproxy/envoy/blob/main/api/review_checklist.md)
- [EXTENSION_POLICY.md](https://github.com/envoyproxy/envoy/blob/main/EXTENSION_POLICY.md)
- [SECURITY.md](https://github.com/envoyproxy/envoy/blob/main/SECURITY.md)
- [changelogs/changelogs.yaml](https://github.com/envoyproxy/envoy/blob/main/changelogs/changelogs.yaml)

上一篇：[Envoy 开发者指南（十四）：测试]({{< relref "envoy-dev-14-testing" >}})
回到总览：[Envoy 开发者指南（零）：总览]({{< relref "envoy-dev-00-overview" >}})
