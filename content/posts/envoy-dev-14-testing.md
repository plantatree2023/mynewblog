---
weight: 4
title: "Envoy 开发者指南（十四）：测试"
date: 2026-12-07T08:42:00+08:00
lastmod: 2026-12-07T08:42:00+08:00
draft: false
author: "种树者"
description: "Envoy 的测试体系：单元测试与 mock、模拟时间、TestScopedRuntime、InjectFactory、集成测试框架（BaseIntegrationTest、FakeUpstream、ConfigHelper、协议参数化）、覆盖率门槛、fuzz 测试、日志与 ENVOY_BUG 断言，以及排查 flaky 测试的方法"
images: []

tags: ["Envoy", "Envoy 源码", "测试"]
categories: ["云原生"]

lightgallery: true
---

Envoy 对测试的要求非常严格：每个 PR 都要带测试，整体覆盖率门槛是 96.1%，大部分目录的门槛还更高。写 Envoy 代码，常常有一半以上的时间花在测试上。这一篇介绍 Envoy 测试框架里最常用的部分：单元测试怎么 mock，时间和 runtime 怎么控制，集成测试框架怎么用，以及 fuzz、覆盖率和 flaky 测试的排查。

<!--more-->

## 测试的分层

Envoy 的测试大致分成四层：

| 类型 | 位置 | 特点 |
| --- | --- | --- |
| 单元测试 | `test/common/...`、`test/extensions/...` 下的 `*_test.cc` | 用 mock 隔离依赖，跑得快，覆盖率主要靠它 |
| 配置测试 | 各扩展目录下的 `config_test.cc` | 验证工厂能从 proto 创建出 filter，非法配置会被拒绝 |
| 集成测试 | `test/integration/`、扩展目录下的 `*_integration_test.cc` | 启动真实的 Envoy server，用真实的 socket 和 codec 收发请求 |
| fuzz 测试 | `*_fuzz_test.cc` + corpus 目录 | 随机输入，找崩溃和断言失败 |

还有一类是 benchmark（`envoy_cc_benchmark_binary` / `envoy_benchmark_test`），用于性能相关的改动，不在本文讨论范围。

每个目录下的 `BUILD` 文件声明测试目标。核心代码用 `envoy_cc_test`，扩展用 `envoy_extension_cc_test`。后者多了一个必填的 `extension_names` 参数，构建系统会据此判断这个扩展是否被编译进来，没有编译的扩展对应的测试会被跳过：

```python
load("//test/extensions:extensions_build_system.bzl", "envoy_extension_cc_test")

envoy_extension_cc_test(
    name = "sample_tag_filter_test",
    srcs = ["sample_tag_filter_test.cc"],
    extension_names = ["envoy.filters.http.sample_tag"],
    deps = [
        "//source/extensions/filters/http/sample_tag:sample_tag_lib",
        "//test/mocks/http:http_mocks",
        "//test/mocks/server:factory_context_mocks",
        "//test/test_common:utility_lib",
    ],
)

envoy_extension_cc_test(
    name = "sample_tag_integration_test",
    size = "large",
    srcs = ["sample_tag_integration_test.cc"],
    extension_names = ["envoy.filters.http.sample_tag"],
    shard_count = 4,
    deps = [
        "//source/extensions/filters/http/sample_tag:config",
        "//test/integration:http_protocol_integration_lib",
    ],
)
```

集成测试一般要设 `size = "large"`，参数化很多的再加 `shard_count` 把用例拆到多个进程并行跑。

## 单元测试与 mock

### test/mocks

Envoy 几乎所有接口在 `test/mocks/` 下都有对应的 gmock 实现，按子系统分目录：`http`、`network`、`upstream`、`server`、`stats`、`runtime`、`event`、`stream_info`、`router` 等。写 HTTP filter 的单元测试，最常用的几个是：

- `Http::MockStreamDecoderFilterCallbacks` / `Http::MockStreamEncoderFilterCallbacks`：filter 的回调。默认 action 已经帮你接好了常用的东西，比如 `dispatcher()`、`streamInfo()`、`route()`、`connection()`，大多数用例不需要再手动 `ON_CALL`。
- `Server::Configuration::MockFactoryContext` / `MockServerFactoryContext`：工厂上下文，里面有 mock 的 cluster manager、runtime、scope、dispatcher 等。
- `Upstream::MockClusterManager`：配合 `thread_local_cluster_` 模拟上游集群。
- `Stats::IsolatedStoreImpl` 或 `Stats::TestUtil::TestStore`：不用 mock，直接用真实的 store 来检查计数器。

一个典型的 filter 单元测试骨架：

```cpp
class SampleTagFilterTest : public testing::Test {
public:
  void setup(const std::string& yaml) {
    envoy::extensions::filters::http::sample_tag::v3::SampleTag proto;
    TestUtility::loadFromYaml(yaml, proto);
    config_ = std::make_shared<SampleTagConfig>(proto, *stats_store_.rootScope());
    filter_ = std::make_unique<SampleTagFilter>(config_);
    filter_->setDecoderFilterCallbacks(decoder_callbacks_);
    filter_->setEncoderFilterCallbacks(encoder_callbacks_);
  }

  Stats::TestUtil::TestStore stats_store_;
  NiceMock<Http::MockStreamDecoderFilterCallbacks> decoder_callbacks_;
  NiceMock<Http::MockStreamEncoderFilterCallbacks> encoder_callbacks_;
  SampleTagConfigSharedPtr config_;
  std::unique_ptr<SampleTagFilter> filter_;
};

TEST_F(SampleTagFilterTest, AddsHeader) {
  setup(R"EOF(
header_name: x-sample-tag
value: v1
)EOF");
  Http::TestRequestHeaderMapImpl headers{{":path", "/"}, {":method", "GET"}};
  EXPECT_EQ(Http::FilterHeadersStatus::Continue, filter_->decodeHeaders(headers, true));
  EXPECT_EQ("v1", headers.get_("x-sample-tag"));
  EXPECT_EQ(1, stats_store_.counter("sample_tag.tagged").value());
}
```

几个经验：

- **`TestRequestHeaderMapImpl`** 和 `TestResponseHeaderMapImpl` 支持初始化列表和 `get_()` 这种测试专用的便捷方法，测试里不要自己拼 `RequestHeaderMapImpl`。
- **`TestUtility::loadFromYaml`** 会做 proto 校验（PGV），和真实加载配置的路径一致，比手动 `set_xxx` 更接近真实场景。
- **默认就是 StrictMock**：`envoy_cc_test` 宏给每个测试二进制加了 `--gmock_default_mock_behavior=2`（见 `bazel/envoy_test.bzl`），所以没有包装的普通 mock 遇到没设期望的调用会直接让测试失败，相当于 `StrictMock`。不关心的依赖要显式包一层 `NiceMock`，关心的交互用 `EXPECT_CALL` 精确验证。从其他项目搬过来的"裸 mock"写法在 Envoy 里经常一跑就挂，原因就在这里。
- 验证 filter 发出本地回复，期望 `decoder_callbacks_.sendLocalReply(...)`；验证暂停后继续，期望 `continueDecoding()`。这两个是 filter 测试里最常写的 `EXPECT_CALL`。

### 模拟时间

任何依赖时间的逻辑，比如超时、定时器、限流窗口、统计的时间戳，都**不要**在测试里 `sleep`。Envoy 提供了模拟时间系统，测试 fixture 继承 `Event::TestUsingSimulatedTime` 这个 mixin 即可：

```cpp
class TimeoutTest : public testing::Test, public Event::TestUsingSimulatedTime {
  ...
};

TEST_F(TimeoutTest, FiresAfterTimeout) {
  // ... 启动一个 5 秒的定时器
  simTime().advanceTimeWait(std::chrono::seconds(5));
  // 或者：在指定 dispatcher 上推进时间并跑一次事件循环
  simTime().advanceTimeAndRun(std::chrono::seconds(5), *dispatcher_,
                              Event::Dispatcher::RunType::NonBlock);
}
```

模拟时间是进程级的单例：一个进程里所有 `SimulatedTimeSystem` 共享同一个时钟。如果测试里混用了真实时间（例如直接用 `Event::GlobalTimeSystem` 或者 `DangerousDeprecatedTestTime`），会和模拟时间打架，所以一个测试二进制要么全用模拟时间，要么全用真实时间。

单元测试里用 mock dispatcher 时，更常见的做法是直接拿到 `Event::MockTimer`，然后手动调用它的回调来模拟"定时器到期"，不需要推进时间：

```cpp
auto* timer = new NiceMock<Event::MockTimer>(&decoder_callbacks_.dispatcher_);
EXPECT_CALL(*timer, enableTimer(std::chrono::milliseconds(200), _));
filter_->decodeHeaders(headers, false);
timer->invokeCallback();   // 模拟超时
```

`MockTimer` 的构造函数会把自己挂到 mock dispatcher 的 `createTimer_` 上，所以要在被测代码创建定时器**之前**构造它。

### TestScopedRuntime

runtime guard 和 runtime 配置在测试里用 `TestScopedRuntime` 改，析构时自动恢复：

```cpp
TEST_F(SampleTagFilterTest, LegacyBehavior) {
  TestScopedRuntime scoped_runtime;
  scoped_runtime.mergeValues({{"envoy.reloadable_features.my_new_behavior", "false"}});
  ...
}
```

**每个新加的 runtime guard 都要测两条路径**：guard 打开的新行为，以及 guard 关闭的旧行为。review 时这一点一定会被问到。如果 filter 用的是 mock 的 `Runtime::MockLoader`（比如 `MockFactoryContext` 里的 runtime），那就直接对 `snapshot_.featureEnabled(...)` 设 `ON_CALL` / `EXPECT_CALL`。

### InjectFactory

有时候需要在测试里替换掉某个已经注册的扩展工厂，例如用一个假的 resolver、假的 tracer，或者故意让工厂创建失败。`Registry::InjectFactory<Base>` 可以在作用域内临时注册一个工厂，析构时恢复原来的：

```cpp
TestFakeFilterFactory factory;
Registry::InjectFactory<Server::Configuration::NamedHttpFilterConfigFactory> registration(factory);
// 在这个作用域里，按 factory.name() 查找会得到 TestFakeFilterFactory
```

如果注入的名字和已有工厂重名，原工厂会被暂时替换掉。集成测试里也常用它注入测试专用的 filter。

### 日志与 ENVOY_BUG 断言

`test/test_common/logging.h` 提供了一组断言日志输出的宏：

```cpp
EXPECT_LOG_CONTAINS("debug", "sample_tag: header too long", filter_->decodeHeaders(headers, false));
EXPECT_LOG_NOT_CONTAINS("warn", "unexpected", doSomething());
EXPECT_LOG_CONTAINS_ALL_OF(Envoy::ExpectedLogMessages({{"info", "a"}, {"info", "b"}}), stmt);
```

`ENVOY_BUG` 在 debug 构建里会 abort，在 release 构建里只打日志并计数。`EXPECT_ENVOY_BUG(statement, message)` 屏蔽了这个差异，两种构建下都能通过。`ASSERT` 则用 `EXPECT_DEBUG_DEATH` 来测。`PANIC`、`RELEASE_ASSERT` 在任何构建下都会终止，用 `EXPECT_DEATH`。这些宏的含义会在下一篇讲开发守则时再总结一次。

## 集成测试

集成测试是 Envoy 测试体系的精华。它在测试进程里启动一个真实的 Envoy server（运行在独立的线程上），用真实的 socket 连接到它，背后再接上测试控制的假上游。

```mermaid
graph LR
    T["测试线程<br/>TEST_P 函数体"] -->|"makeHttpConnection()<br/>发请求"| E["IntegrationTestServer<br/>真实的 Envoy：listener、HCM、<br/>filter chain、router、连接池"]
    E -->|"真实 socket"| U["FakeUpstream<br/>测试控制的上游"]
    T -.->|"waitForNextUpstreamRequest()<br/>encodeHeaders() 回响应"| U
    T -.->|"waitForCounter()<br/>检查 stats"| E
    C["ConfigHelper<br/>bootstrap 修改器"] -->|"initialize() 前生效"| E
```

### 基本骨架

```cpp
#include "test/integration/http_protocol_integration.h"

namespace Envoy {
namespace {

class SampleTagIntegrationTest : public HttpProtocolIntegrationTest {
public:
  void initializeFilter(const std::string& value) {
    config_helper_.prependFilter(fmt::format(R"EOF(
name: envoy.filters.http.sample_tag
typed_config:
  "@type": type.googleapis.com/envoy.extensions.filters.http.sample_tag.v3.SampleTag
  header_name: x-sample-tag
  value: {}
)EOF", value));
    initialize();
  }
};

INSTANTIATE_TEST_SUITE_P(Protocols, SampleTagIntegrationTest,
                         testing::ValuesIn(HttpProtocolIntegrationTest::getProtocolTestParams()),
                         HttpProtocolIntegrationTest::protocolTestParamsToString);

TEST_P(SampleTagIntegrationTest, TagsRequest) {
  initializeFilter("v1");
  codec_client_ = makeHttpConnection(lookupPort("http"));
  auto response = codec_client_->makeHeaderOnlyRequest(default_request_headers_);

  waitForNextUpstreamRequest();
  EXPECT_EQ("v1", upstream_request_->headers()
                      .get(Http::LowerCaseString("x-sample-tag"))[0]
                      ->value()
                      .getStringView());
  upstream_request_->encodeHeaders(default_response_headers_, true);

  ASSERT_TRUE(response->waitForEndStream());
  EXPECT_EQ("200", response->headers().getStatusValue());
  test_server_->waitForCounter("http.config_test.sample_tag.tagged", testing::Ge(1));
}

} // namespace
} // namespace Envoy
```

流程是固定的：

1. **配置阶段**：通过 `config_helper_` 修改 bootstrap。`prependFilter(yaml)` 把 filter 插到 HCM filter 链的最前面，`addConfigModifier(lambda)` 可以修改 bootstrap 或 HCM 的任何字段。这些修改只在 `initialize()` 之前有效。
2. **`initialize()`**：创建 fake upstream，生成最终的 bootstrap，启动 Envoy，等待 listener 就绪。
3. **下游请求**：`makeHttpConnection(lookupPort("http"))` 创建一个连到 Envoy 的 codec client。`lookupPort` 通过名字查找 listener 实际绑定的端口，因为所有端口都是 0（由内核分配）。
4. **上游交互**：`waitForNextUpstreamRequest()` 等上游收到连接和请求，然后通过 `upstream_request_` 检查请求、回响应。
5. **断言**：检查响应和 stats。默认配置下 HCM 的 `stat_prefix` 是 `config_test`，所以 HCM 统计都在 `http.config_test.` 下。

### 协议参数化

`HttpProtocolIntegrationTest::getProtocolTestParams()` 会生成 {IPv4, IPv6} × {下游 HTTP/1、HTTP/2、HTTP/3} × {上游 HTTP/1、HTTP/2、HTTP/3} 的组合（具体组合会根据编译选项裁剪），同一个用例会在每种组合上各跑一遍。filter 的很多 bug 只在特定协议下出现，例如 HTTP/1 下 header 大小写、HTTP/2 下流量控制窗口、HTTP/3 下的连接迁移，所以 **HTTP filter 的集成测试应该优先用协议参数化**。

如果只关心 IP 版本，就继承 `HttpIntegrationTest`，用 IP 版本参数化：

```cpp
INSTANTIATE_TEST_SUITE_P(IpVersions, MyIntegrationTest,
                         testing::ValuesIn(TestEnvironment::getIpVersionsForTest()),
                         TestUtility::ipTestParamsToString);
```

开发机没有 IPv6 时，设置环境变量 `ENVOY_IP_TEST_VERSIONS=v4only`，例如 `bazel test --test_env=ENVOY_IP_TEST_VERSIONS=v4only //test/...`。

### FakeUpstream 和 AutonomousUpstream

`FakeUpstream` 是最常用的上游：测试代码精确控制每一步，例如先回 header、再回一半 body、再 reset。常用方法：

| 方法 | 作用 |
| --- | --- |
| `fake_upstreams_[0]->waitForHttpConnection(...)` | 等 Envoy 和上游建立连接 |
| `fake_upstream_connection_->waitForNewStream(...)` | 等连接上来一个新的流 |
| `upstream_request_->waitForEndStream(...)` | 等上游收完整个请求 |
| `upstream_request_->waitForData(...)` | 等收到指定长度或内容的 body |
| `upstream_request_->encodeHeaders/encodeData/encodeTrailers` | 回响应 |
| `upstream_request_->encodeResetStream()` | 上游 reset 流 |
| `upstream_request_->waitForReset()` | 等 Envoy reset 上游流 |

`waitForNextUpstreamRequest()` 是前三个方法的组合，适合最简单的场景。

当测试只需要"有个上游会自动回 200"时，可以在 `initialize()` 之前设置 `autonomous_upstream_ = true`，改用 `AutonomousUpstream`。它不需要测试代码参与，响应行为由请求头控制，例如 `response_size_bytes` 指定响应大小，`reset_after_request` 让它收完请求后 reset，`no_end_stream` 让它不结束流。大规模、多请求的测试（例如负载均衡、连接池行为）适合用它。

### 等待 stats

集成测试里的 Envoy 运行在独立线程上，stats 的更新是异步的，**不能**在请求完成后立刻断言计数器的值。要用等待函数：

```cpp
test_server_->waitForCounter("cluster.cluster_0.upstream_rq_retry", testing::Ge(1));
test_server_->waitForGauge("cluster.cluster_0.upstream_cx_active", testing::Eq(0));
test_server_->waitForCounterExists("http.config_test.sample_tag.tagged");
```

新版本里 `waitForCounterEq`、`waitForCounterGe`、`waitForGaugeEq` 这一组函数已经被删除，换成了接受 gmock matcher 的 `waitForCounter(name, matcher)` 和 `waitForGauge(name, matcher)`。老代码和网上的示例里还能看到旧写法，现在调用旧函数会直接触发 `static_assert` 编译失败，错误信息会告诉你改用哪个函数。

确定已经稳定的值才可以用 `test_server_->counter(name)->value()` 直接读取。

### 测试 xDS

需要测试动态配置时，测试框架也提供了 fake 的 xDS 服务器。设置 `create_xds_upstream_ = true`，让测试框架额外起一个 gRPC 上游作为 xDS 服务器，然后用 `compareDiscoveryRequest(...)` 检查 Envoy 发出的请求，用 `sendDiscoveryResponse<T>(...)` 或 `sendDeltaDiscoveryResponse<T>(...)` 下发配置。`test/integration/ads_integration_test.cc`、`cds_integration_test.cc` 是很好的参考。很多 xDS 测试继承 `Grpc::DeltaSotwIntegrationParamTest`，再用 `DELTA_SOTW_GRPC_CLIENT_INTEGRATION_PARAMS` 这类宏（定义在 `test/common/grpc/grpc_client_integration.h`）实例化，在 SotW 和 Delta 两种协议、不同 gRPC 客户端实现上各跑一遍。

### 调试集成测试

```bash
# 打开 trace 日志，实时输出
bazel test -c dbg //test/integration:protocol_integration_test \
  --test_output=streamed \
  --test_arg="--" --test_arg="-l trace" \
  --test_filter="*DownstreamProtocols*Http2*Retry*"
```

集成测试的日志里同时有测试代码（fake upstream、codec client）和 Envoy server 的输出，按线程 id 和 `[source/...]` 文件名前缀区分。`-l trace` 下 codec 会打印帧级别的日志，HTTP/2 和 HTTP/3 的流控、reset 问题基本都能从中看出来。

## Fuzz 测试

Envoy 接入了 OSS-Fuzz，`*_fuzz_test` 目标由 `envoy_cc_fuzz_test` 宏声明，需要指定一个 corpus 目录：

```python
envoy_cc_fuzz_test(
    name = "sample_tag_fuzz_test",
    srcs = ["sample_tag_fuzz_test.cc"],
    corpus = "sample_tag_corpus",
    deps = [...],
)
```

fuzz 入口用 `DEFINE_FUZZER`（原始字节）或 `DEFINE_PROTO_FUZZER`（结构化的 proto 输入，配合 libprotobuf-mutator）定义。同一个目标有两种跑法：

- `bazel test //path:sample_tag_fuzz_test`：用 Envoy 自己的驱动程序把 corpus 里的每个文件跑一遍。这是普通 CI 里跑的，本质上是回归测试。
- `bazel run //path:sample_tag_fuzz_test --config asan-fuzzer`：链接 libFuzzer 并开启 ASAN，真正去做随机变异。

HTTP filter 有一个通用的 fuzz 框架，位于 `test/extensions/filters/http/common/fuzz/`。`filter_fuzz_test` 会遍历所有注册的 HTTP filter 工厂，用随机的配置和随机的请求和响应去驱动它们（"uber filter"）。新加的 filter 会自动被纳入，除非它在 `exclusion_list` 里。这意味着**你写的新 filter 很可能在合并之后就开始被 fuzz**，任何对配置做了"不可能发生"假设的地方都可能被打出崩溃。这也是为什么配置校验要写在 proto 的 PGV 规则里，而不是在构造函数里 `ASSERT`。

OSS-Fuzz 报出的崩溃会以 `clusterfuzz-testcase-...` 的文件名出现在 corpus 里。修复的时候，惯例是把这个测试用例一起提交进 corpus，作为回归测试。

## 覆盖率

覆盖率门槛定义在 `test/coverage.yaml`：

```yaml
thresholds:
  total: 96.1
  per_directory: 96.6

directories:
  source/common: 96.4
  source/common/http: 96.5
  ...
```

`total` 是整体门槛，`per_directory` 是没有单独列出的目录的默认门槛，`directories` 里是例外，每个例外后面一般有注释说明为什么达不到默认值。新扩展默认就要满足 96.6%，所以 filter 的每个错误分支、每个配置组合基本都要有测试覆盖。

本地跑覆盖率：

```bash
# 在 CI 镜像里跑，do_ci.sh coverage 后面可以跟具体目标，不跟就是 //test/...（很慢）
./ci/run_envoy_docker.sh './ci/do_ci.sh coverage //test/extensions/filters/http/sample_tag/...'

# 不用 Docker 时，直接调用 toolshed 的覆盖率工具（需要和 Envoy 工具链版本一致的 llvm-cov、llvm-profdata）
bazel run @envoy_toolshed//coverage:run -- \
    --config=test-coverage \
    --validate-target=//tools/coverage:report.validate \
    -- //test/extensions/filters/http/sample_tag/...
```

摘要会打印到标准输出，完整的报告在 `generated/coverage/coverage.html`，可以用浏览器打开看具体哪些行没有覆盖。覆盖率用的是 LLVM 的源码级插桩，确实没法测的单行代码（比如系统调用失败的分支）可以加 `// LCOV_EXCL_LINE` 注释排除，但 reviewer 会仔细看这些排除是否合理，大多数情况下应该想办法用 mock 把分支测到。

## Flaky 测试

Envoy 的 CI 对 flaky 测试零容忍。一个测试本地偶尔失败，到了 CI 上就是阻塞别人的问题。几个排查方法：

```bash
# 同一个测试跑 1000 次，找出偶发失败
bazel test -c dbg //test/extensions/filters/http/sample_tag:sample_tag_integration_test \
  --runs_per_test=1000 --test_output=errors

# 禁用缓存，强制重新跑
bazel test //path:test --cache_test_results=no

# 在 sanitizer 下跑，很多 flaky 来自数据竞争或内存错误
bazel test -c dbg --config=asan //path:test
bazel test -c dbg --config=tsan //path:test
```

集成测试最常见的 flaky 原因：

1. **没等就断言**：stats、访问日志、连接关闭都是异步的，要用 `waitForCounter`、`waitForAccessLog`、`waitForDisconnect` 这类函数。
2. **请求顺序不确定**：多个请求并发时，上游收到的顺序不一定和发出的顺序相同，按请求头区分，不要按顺序假设。
3. **依赖真实时间**：用模拟时间，或者把超时设得足够宽松。
4. **连接复用**：HTTP/2 和 HTTP/3 下多个请求可能共用一个连接，HTTP/1 下则可能新建连接，测试里对"第几个连接"的假设要根据协议参数调整。
5. **端口冲突**：永远用端口 0，不要写死端口号。

## 内存检查

`.bazelrc` 默认给测试设置了 `HEAPCHECK=normal`，`bazel/README.md` 也写着测试默认开启 gperftools 的 heap checker，用 `--test_env=HEAPCHECK=` 关闭，`--test_env=HEAPCHECK=minimal` 降级。

{{< admonition warning "heap checker 不一定在工作" >}}
heap checker 只有在链接 gperftools 时才生效。看 `bazel/BUILD` 里的 `tcmalloc_lib`：在 Linux x86_64 和 aarch64 上，默认链接的是 Google 新版 tcmalloc（`@tcmalloc//tcmalloc`），它没有 heap checker，`HEAPCHECK` 环境变量会被忽略；只有其他平台或者显式加了 `--define tcmalloc=gperftools`（coverage 配置就是这么做的）才会用 gperftools。所以在 Linux 开发机上，**真正可靠的泄漏检查是 `--config=asan`**，它自带 LeakSanitizer，也是 CI 里 asan 任务在做的事。
{{< /admonition >}}

常见的泄漏来源：测试里 `new` 了一个 mock 却没有交给被测对象接管所有权；回调里捕获了 `shared_ptr` 形成环引用；或者被测代码在 dispatcher 上 `deferredDelete` 的对象，在测试结束前没有机会被清理。最后一种情况在单元测试里尤其常见，可以在测试末尾调用 `dispatcher_->clearDeferredDeleteList()`。

## 小结

- 单元测试用 `test/mocks` 下的 mock 隔离依赖。Envoy 的 mock 默认是严格模式，不关心的依赖用 `NiceMock` 包起来，关心的交互用 `EXPECT_CALL` 精确验证。
- 涉及时间的逻辑用 `TestUsingSimulatedTime` 或 `MockTimer`，不要 sleep。runtime guard 用 `TestScopedRuntime` 测新旧两条路径。
- 集成测试的流程是 `config_helper_` 改配置、`initialize()`、下游发请求、`FakeUpstream` 回响应、等待 stats。HTTP filter 优先用 `HttpProtocolIntegrationTest` 做协议参数化。
- 等待计数器用 `waitForCounter(name, matcher)`，旧的 `waitForCounterGe` 等已经删除。
- 新 filter 会自动进入通用 fuzz 框架，配置校验要写在 PGV 规则里。
- 覆盖率默认门槛 96.6%（目录级），flaky 用 `--runs_per_test` 和 sanitizer 排查，内存泄漏在 Linux 上靠 `--config=asan`。

## 参考资料

- [test/README.md](https://github.com/envoyproxy/envoy/blob/main/test/README.md)
- [test/integration/README.md](https://github.com/envoyproxy/envoy/blob/main/test/integration/README.md)
- [test/fuzz/README.md](https://github.com/envoyproxy/envoy/blob/main/test/fuzz/README.md)
- [bazel/README.md 中的测试和调试章节](https://github.com/envoyproxy/envoy/blob/main/bazel/README.md)
- [test/coverage.yaml](https://github.com/envoyproxy/envoy/blob/main/test/coverage.yaml)

上一篇：[Envoy 开发者指南（十三）：用 Bazel 构建 Envoy]({{< relref "envoy-dev-13-build" >}})
下一篇：[Envoy 开发者指南（十五）：贡献流程与开发守则]({{< relref "envoy-dev-15-contributing" >}})
