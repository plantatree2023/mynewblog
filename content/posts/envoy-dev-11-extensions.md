---
weight: 4
title: "Envoy 开发者指南（十一）：扩展机制与写一个 HTTP Filter"
date: 2026-12-07T08:33:00+08:00
lastmod: 2026-12-07T08:33:00+08:00
draft: false
author: "种树者"
description: "Envoy 的扩展注册机制、extensions_build_config 与 extensions_metadata、扩展政策，从 proto 到工厂、filter、BUILD、测试完整地写一个 HTTP filter，并对比 Lua、Wasm、ext_proc、Golang 与 Dynamic Modules 等非 C++ 扩展方式"
images: []

tags: ["Envoy", "Envoy 源码", "Envoy Filter"]
categories: ["云原生"]

lightgallery: true
---

前面讲了很多接口，这一篇把它们串起来：Envoy 是如何发现和加载扩展的，一个树内（in-tree）扩展需要哪些文件，然后从头写一个带 per-route 配置和 stats 的 HTTP filter。最后对比几种不用改 Envoy 源码的扩展方式。

<!--more-->

## 扩展是怎么被找到的

### 注册

每个扩展都有一个**工厂**类，实现某个扩展类别的工厂接口（比如 HTTP filter 是 `NamedHttpFilterConfigFactory`），并用宏静态注册：

```cpp
REGISTER_FACTORY(MyFilterFactory, Server::Configuration::NamedHttpFilterConfigFactory);
```

`REGISTER_FACTORY`（`envoy/registry/registry.h`）定义了一个静态对象，在程序启动时（静态初始化阶段）把工厂实例加进该类别的全局注册表。注册表里，工厂可以按两种方式查找：

- **按名字**：`factory.name()`，比如 `envoy.filters.http.header_mutation`。
- **按配置的 type URL**：`factory.createEmptyConfigProto()` 返回的 proto 类型，比如 `envoy.extensions.filters.http.header_mutation.v3.HeaderMutation`。

配置加载时，Envoy 用 `typed_config` 里的 type URL 找工厂（`Config::Utility::getAndCheckFactory`）。也就是说，**配置里的 `name` 字段不参与查找**，它只是实例名。少数情况下（比如 `typed_config` 是 `TypedStruct` 或者没有 `typed_config`），才会回退到按名字查找。

`LEGACY_REGISTER_FACTORY(FACTORY, BASE, DEPRECATED_NAME)` 额外注册一个旧名字，用于兼容历史上改过名的扩展（比如 `envoy.buffer`）。

### 编进二进制

因为是静态注册，**扩展是否可用取决于它是否被链接进了二进制**。这由两个文件控制：

- `source/extensions/all_extensions.bzl`：不能被编译掉的核心扩展（比如 router、HCM 的工厂、`upstream_codec`）。
- `source/extensions/extensions_build_config.bzl`：可以按需裁剪的扩展列表，一行一个：

```python
EXTENSIONS = {
    # ...
    "envoy.filters.http.buffer":          "//source/extensions/filters/http/buffer:config",
    "envoy.filters.http.header_mutation": "//source/extensions/filters/http/header_mutation:config",
    # ...
}
```

自定义构建时可以复制一份这个文件、删掉不要的扩展，通过覆盖 `@envoy_build_config` 仓库来使用（见（十三））。也可以在命令行用 `--//source/extensions/filters/http/kill_request:enabled` 打开默认关闭的扩展，或 `--//source/extensions/wasm_runtime/v8:enabled=false` 关闭默认打开的扩展。

一个常见的困惑："我加了扩展，编译也通过了，运行时却说找不到工厂"。几乎总是因为 `extensions_build_config.bzl` 里漏了这一行，或者 BUILD 里的目标没有用 `envoy_cc_extension`。

### 扩展的元数据和政策

每个扩展在 `source/extensions/extensions_metadata.yaml` 里有一条记录：

```yaml
envoy.filters.http.header_mutation:
  categories:
  - envoy.filters.http
  - envoy.filters.http.upstream
  security_posture: unknown
  status: alpha
  status_upstream: alpha
  type_urls:
  - envoy.extensions.filters.http.header_mutation.v3.HeaderMutation
```

- `status`：`stable`、`alpha`、`wip`。
- `security_posture`：`robust_to_untrusted_downstream`、`robust_to_untrusted_downstream_and_upstream`、`requires_trusted_downstream_and_upstream`、`unknown`、`data_plane_agnostic`。这直接影响安全响应：只有标记为对不可信流量健壮的扩展，其漏洞才会走保密的安全修复流程。
- `categories`：扩展类别，文档和配置校验会用到。

`EXTENSION_POLICY.md` 规定了新增扩展的要求：

- 需要一个**发起人 maintainer**（sponsor）。
- 需要至少两个 reviewer，写进 `CODEOWNERS`。
- 不满足核心扩展要求的，可以放进 `contrib/`：contrib 扩展不进默认的 `envoy` 二进制，只进 `envoy-contrib` 镜像，政策要求宽松一些。

## 动手：写一个 HTTP filter

下面写一个简单但"五脏俱全"的 filter：`envoy.filters.http.sample_tag`，在响应上加一个可配置的头，支持按路由覆盖或关闭，带两个计数器。这些文件放在 Envoy 仓库里（树内扩展）；树外扩展的结构相同，只是 Bazel 的依赖路径不同。

{{< admonition note "接口版本" >}}
HTTP filter 工厂的推荐基类是 `Common::UnifiedFactoryBase`（`source/extensions/filters/http/common/factory_base.h`），它同时注册下游和上游两种 filter。之前常用的 `FactoryBase`、`DualFactoryBase`、`ExceptionFreeFactoryBase` 现在都已经标为 `[[deprecated]]`，只为树外扩展保留迁移时间。下面的代码对照写作时的 main 分支，接口签名请以你的版本为准。
{{< /admonition >}}

### 1. API：proto

`api/envoy/extensions/filters/http/sample_tag/v3/sample_tag.proto`：

```proto
syntax = "proto3";

package envoy.extensions.filters.http.sample_tag.v3;

import "udpa/annotations/status.proto";
import "validate/validate.proto";

option java_package = "io.envoyproxy.envoy.extensions.filters.http.sample_tag.v3";
option java_outer_classname = "SampleTagProto";
option java_multiple_files = true;
option go_package = "github.com/envoyproxy/go-control-plane/envoy/extensions/filters/http/sample_tag/v3;sample_tagv3";
option (udpa.annotations.file_status).package_version_status = ACTIVE;

// [#protodoc-title: Sample tag]
// Adds a configurable header to responses.
// [#extension: envoy.filters.http.sample_tag]

message SampleTag {
  // Name of the response header to add.
  string header_name = 1 [(validate.rules).string = {well_known_regex: HTTP_HEADER_NAME strict: false min_len: 1}];

  // Value of the header.
  string value = 2;
}

message SampleTagPerRoute {
  oneof override {
    option (validate.required) = true;

    // Disable the filter for this route.
    bool disabled = 1 [(validate.rules).bool = {const: true}];

    // Use a different value for this route.
    string value = 2;
  }
}
```

同目录的 `BUILD`（这个文件由 `tools/proto_format/proto_sync.py` 生成，一般不手写）：

```python
load("@envoy_api//bazel:api_build_system.bzl", "api_proto_package")

licenses(["notice"])  # Apache 2

api_proto_package(
    deps = ["@xds//udpa/annotations:pkg"],
)
```

还要把 `//envoy/extensions/filters/http/sample_tag/v3:pkg` 加进 `api/BUILD` 和 `api/versioning/BUILD` 的列表。运行 `./tools/proto_format/proto_format.sh fix` 会自动检查和修复这些。

### 2. Filter

`source/extensions/filters/http/sample_tag/sample_tag.h`：

```cpp
#pragma once

#include "envoy/extensions/filters/http/sample_tag/v3/sample_tag.pb.h"
#include "envoy/router/router.h"
#include "envoy/stats/scope.h"
#include "envoy/stats/stats_macros.h"

#include "source/common/http/header_map_impl.h"
#include "source/extensions/filters/http/common/pass_through_filter.h"

namespace Envoy {
namespace Extensions {
namespace HttpFilters {
namespace SampleTag {

#define ALL_SAMPLE_TAG_STATS(COUNTER)                                                              \
  COUNTER(skipped)                                                                                 \
  COUNTER(tagged)

struct SampleTagStats {
  ALL_SAMPLE_TAG_STATS(GENERATE_COUNTER_STRUCT)
};

// 每个 listener 一份，所有 worker 共享，只读。
class SampleTagConfig {
public:
  SampleTagConfig(const envoy::extensions::filters::http::sample_tag::v3::SampleTag& proto,
                  Stats::Scope& scope)
      : header_name_(proto.header_name()), value_(proto.value()),
        stats_{ALL_SAMPLE_TAG_STATS(POOL_COUNTER_PREFIX(scope, "sample_tag."))} {}

  const Http::LowerCaseString& headerName() const { return header_name_; }
  const std::string& value() const { return value_; }
  SampleTagStats& stats() const { return stats_; }

private:
  const Http::LowerCaseString header_name_;
  const std::string value_;
  mutable SampleTagStats stats_; // 计数器本身是线程安全的
};
using SampleTagConfigSharedPtr = std::shared_ptr<const SampleTagConfig>;

// per-route 配置，同样只读、共享。
class SampleTagRouteConfig : public Router::RouteSpecificFilterConfig {
public:
  explicit SampleTagRouteConfig(
      const envoy::extensions::filters::http::sample_tag::v3::SampleTagPerRoute& proto)
      : disabled_(proto.disabled()), value_(proto.value()) {}

  bool disabled() const { return disabled_; }
  const std::string& value() const { return value_; }

private:
  const bool disabled_;
  const std::string value_;
};

// 每个请求一个实例。
class SampleTagFilter : public Http::PassThroughFilter {
public:
  explicit SampleTagFilter(SampleTagConfigSharedPtr config) : config_(std::move(config)) {}

  // Http::StreamEncoderFilter
  Http::FilterHeadersStatus encodeHeaders(Http::ResponseHeaderMap& headers,
                                          bool end_stream) override;

private:
  const SampleTagConfigSharedPtr config_;
};

} // namespace SampleTag
} // namespace HttpFilters
} // namespace Extensions
} // namespace Envoy
```

`sample_tag.cc`：

```cpp
#include "source/extensions/filters/http/sample_tag/sample_tag.h"

#include "source/common/http/utility.h"

namespace Envoy {
namespace Extensions {
namespace HttpFilters {
namespace SampleTag {

Http::FilterHeadersStatus SampleTagFilter::encodeHeaders(Http::ResponseHeaderMap& headers, bool) {
  absl::string_view value = config_->value();

  const auto* per_route =
      Http::Utility::resolveMostSpecificPerFilterConfig<SampleTagRouteConfig>(encoder_callbacks_);
  if (per_route != nullptr) {
    if (per_route->disabled()) {
      config_->stats().skipped_.inc();
      return Http::FilterHeadersStatus::Continue;
    }
    value = per_route->value();
  }

  headers.setCopy(config_->headerName(), value);
  config_->stats().tagged_.inc();
  return Http::FilterHeadersStatus::Continue;
}

} // namespace SampleTag
} // namespace HttpFilters
} // namespace Extensions
} // namespace Envoy
```

这里体现了 Envoy filter 的标准分层：

| 对象 | 数量 | 生命周期 | 可变性 |
| - | - | - | - |
| `SampleTagConfig` | 每份 filter 配置一个 | 跟随 listener 或 ECDS 配置 | 只读（stats 除外） |
| `SampleTagRouteConfig` | 每个配置了覆盖的路由一个 | 跟随路由表 | 只读 |
| `SampleTagFilter` | 每个请求一个 | 一个请求 | 可变，只在一个 worker 上用 |

重活（解析配置、编译正则、创建 stats）在配置对象里做一次，filter 实例要尽量轻。

### 3. 工厂

`config.h`：

```cpp
#pragma once

#include "envoy/extensions/filters/http/sample_tag/v3/sample_tag.pb.h"
#include "envoy/extensions/filters/http/sample_tag/v3/sample_tag.pb.validate.h"

#include "source/extensions/filters/http/common/factory_base.h"

namespace Envoy {
namespace Extensions {
namespace HttpFilters {
namespace SampleTag {

using ProtoConfig = envoy::extensions::filters::http::sample_tag::v3::SampleTag;
using PerRouteProtoConfig = envoy::extensions::filters::http::sample_tag::v3::SampleTagPerRoute;

class SampleTagFactory : public Common::UnifiedFactoryBase<ProtoConfig, PerRouteProtoConfig> {
public:
  SampleTagFactory() : UnifiedFactoryBase("envoy.filters.http.sample_tag") {}

private:
  absl::StatusOr<Http::FilterFactoryCb>
  createFilterFactoryTyped(const ProtoConfig& proto_config,
                           Server::Configuration::GenericFactoryContext& context) override;

  absl::StatusOr<Router::RouteSpecificFilterConfigConstSharedPtr>
  createRouteConfigTyped(const PerRouteProtoConfig& proto_config,
                         Server::Configuration::GenericFactoryContext& context) override;
};

} // namespace SampleTag
} // namespace HttpFilters
} // namespace Extensions
} // namespace Envoy
```

`config.cc`：

```cpp
#include "source/extensions/filters/http/sample_tag/config.h"

#include "envoy/registry/registry.h"

#include "source/extensions/filters/http/sample_tag/sample_tag.h"

namespace Envoy {
namespace Extensions {
namespace HttpFilters {
namespace SampleTag {

absl::StatusOr<Http::FilterFactoryCb>
SampleTagFactory::createFilterFactoryTyped(const ProtoConfig& proto_config,
                                           Server::Configuration::GenericFactoryContext& context) {
  // context.scope() 已经带上了 HCM 的 stat 前缀，这里只需要加自己的前缀。
  auto config = std::make_shared<const SampleTagConfig>(proto_config, context.scope());
  return [config](Http::FilterChainFactoryCallbacks& callbacks) -> void {
    callbacks.addStreamFilter(std::make_shared<SampleTagFilter>(config));
  };
}

absl::StatusOr<Router::RouteSpecificFilterConfigConstSharedPtr>
SampleTagFactory::createRouteConfigTyped(const PerRouteProtoConfig& proto_config,
                                         Server::Configuration::GenericFactoryContext&) {
  return std::make_shared<const SampleTagRouteConfig>(proto_config);
}

using UpstreamSampleTagFactory = SampleTagFactory;

REGISTER_FACTORY(SampleTagFactory, Server::Configuration::NamedHttpFilterConfigFactory);
REGISTER_FACTORY(UpstreamSampleTagFactory, Server::Configuration::UpstreamHttpFilterConfigFactory);

} // namespace SampleTag
} // namespace HttpFilters
} // namespace Extensions
} // namespace Envoy
```

几个要点：

- `UnifiedFactoryBase` 会把配置从 `Any` 解包并**按 PGV 规则校验**，到 `createFilterFactoryTyped` 时拿到的已经是校验过的强类型 proto。
- 配置错误要**返回 `absl::Status` 错误**，不要抛异常（控制面代码里不鼓励新增异常，见（十五））。返回错误会导致这份配置被拒绝（xDS 下就是 NACK）。
- 工厂返回的 lambda 捕获了 `shared_ptr<const SampleTagConfig>`，每个请求调用一次，创建一个新的 filter 实例。
- `context` 只在这次调用中有效，**不能保存它的引用**。需要的东西（scope、cluster manager、time source 等）在这里取出来存到配置对象里。
- 注册为 `UpstreamHttpFilterConfigFactory` 后，这个 filter 也能用在 upstream filter 链里。如果 filter 不适合在上游运行，就不要注册上游工厂。

### 4. BUILD

`source/extensions/filters/http/sample_tag/BUILD`：

```python
load(
    "//bazel:envoy_build_system.bzl",
    "envoy_cc_extension",
    "envoy_cc_library",
    "envoy_extension_package",
)

licenses(["notice"])  # Apache 2

envoy_extension_package()

envoy_cc_library(
    name = "sample_tag_lib",
    srcs = ["sample_tag.cc"],
    hdrs = ["sample_tag.h"],
    deps = [
        "//envoy/router:router_interface",
        "//envoy/stats:stats_macros",
        "//source/common/http:header_map_lib",
        "//source/common/http:utility_lib",
        "//source/extensions/filters/http/common:pass_through_filter_lib",
        "@envoy_api//envoy/extensions/filters/http/sample_tag/v3:pkg_cc_proto",
    ],
)

envoy_cc_extension(
    name = "config",
    srcs = ["config.cc"],
    hdrs = ["config.h"],
    deps = [
        ":sample_tag_lib",
        "//envoy/registry",
        "//source/extensions/filters/http/common:factory_base_lib",
        "@envoy_api//envoy/extensions/filters/http/sample_tag/v3:pkg_cc_proto",
    ],
)
```

规则（见 `bazel/DEVELOPER.md`）：

- 用 `envoy_cc_library`、`envoy_cc_extension`，不用原生的 `cc_library`。
- **每个 `#include` 都要有对应的 `deps`**，Envoy 的构建对头文件依赖检查很严格（layering check）。
- 目标名约定：`_lib`、`_test`、`_mocks`、`_interface` 后缀；扩展的入口目标叫 `config`。

### 5. 注册到构建和元数据

`source/extensions/extensions_build_config.bzl`：

```python
    "envoy.filters.http.sample_tag":    "//source/extensions/filters/http/sample_tag:config",
```

`source/extensions/extensions_metadata.yaml`：

```yaml
envoy.filters.http.sample_tag:
  categories:
  - envoy.filters.http
  - envoy.filters.http.upstream
  security_posture: robust_to_untrusted_downstream_and_upstream
  status: alpha
  status_upstream: alpha
  type_urls:
  - envoy.extensions.filters.http.sample_tag.v3.SampleTag
  - envoy.extensions.filters.http.sample_tag.v3.SampleTagPerRoute
```

`CODEOWNERS`：

```
/*/extensions/filters/http/sample_tag @reviewer1 @reviewer2
```

### 6. 测试

单元测试（`test/extensions/filters/http/sample_tag/sample_tag_test.cc`）直接构造 filter，用 mock 的 callbacks：

```cpp
class SampleTagFilterTest : public testing::Test {
public:
  void setup(const std::string& yaml) {
    envoy::extensions::filters::http::sample_tag::v3::SampleTag proto;
    TestUtility::loadFromYaml(yaml, proto);
    config_ = std::make_shared<const SampleTagConfig>(proto, *stats_store_.rootScope());
    filter_ = std::make_unique<SampleTagFilter>(config_);
    filter_->setEncoderFilterCallbacks(encoder_callbacks_);
  }

  Stats::IsolatedStoreImpl stats_store_;
  NiceMock<Http::MockStreamEncoderFilterCallbacks> encoder_callbacks_;
  SampleTagConfigSharedPtr config_;
  std::unique_ptr<SampleTagFilter> filter_;
};

TEST_F(SampleTagFilterTest, AddsHeader) {
  setup(R"EOF(
header_name: x-sample-tag
value: hello
)EOF");
  Http::TestResponseHeaderMapImpl headers{{":status", "200"}};
  EXPECT_EQ(Http::FilterHeadersStatus::Continue, filter_->encodeHeaders(headers, true));
  EXPECT_EQ("hello", headers.get_("x-sample-tag"));
  EXPECT_EQ(1, stats_store_.counter("sample_tag.tagged").value());
}

TEST_F(SampleTagFilterTest, PerRouteDisabled) {
  setup(R"EOF(
header_name: x-sample-tag
value: hello
)EOF");
  envoy::extensions::filters::http::sample_tag::v3::SampleTagPerRoute per_route_proto;
  per_route_proto.set_disabled(true);
  SampleTagRouteConfig per_route(per_route_proto);
  ON_CALL(encoder_callbacks_, mostSpecificPerFilterConfig()).WillByDefault(Return(&per_route));

  Http::TestResponseHeaderMapImpl headers{{":status", "200"}};
  filter_->encodeHeaders(headers, true);
  EXPECT_FALSE(headers.has("x-sample-tag"));
  EXPECT_EQ(1, stats_store_.counter("sample_tag.skipped").value());
}
```

还需要：

- 一个**配置测试**，验证工厂能解析配置、能按名字和 type URL 找到。
- 一个**集成测试**，用 `HttpIntegrationTest` 起一个真的 Envoy 验证端到端行为。
- 覆盖率达标（新代码要求 100%，目录有最低阈值）。

测试的写法在（十四）里详细讲。

### 7. 文档和发布说明

- 文档：`docs/root/configuration/http/http_filters/sample_tag_filter.rst`，并加进 `http_filters.rst` 的目录。
- API 文档由 proto 注释自动生成，所以 proto 的注释要写清楚每个字段。
- 发布说明：新建一个片段文件 `changelogs/current/new_features/http__sample-tag-filter.rst`（格式见（十五））。

## 不改 Envoy 源码的扩展方式

树内 C++ 扩展性能最好、能力最全，但要求维护一个 Envoy 的构建，跟随上游升级。很多场景可以用下面这些方式：

| 方式 | 运行位置 | 语言 | 性能 | 能力 | 适合 |
| - | - | - | - | - | - |
| Lua filter | 进程内，LuaJIT | Lua | 较好 | 读写 header/body，发 HTTP 调用，访问部分 metadata | 简单的改写和逻辑 |
| Wasm | 进程内，V8/Wasmtime/WAMR 沙箱 | Rust、C++、Go（TinyGo）等 | 中等，有跨沙箱拷贝开销 | Proxy-Wasm ABI 定义的能力 | 需要隔离和多语言、可动态下发 |
| ext_proc | 进程外，gRPC 服务 | 任意 | 每个请求多一次 RPC | 读写 header/body/trailer，非常灵活 | 复杂逻辑、独立部署和发布 |
| ext_authz | 进程外，gRPC/HTTP 服务 | 任意 | 每个请求多一次 RPC | 鉴权决策，加减 header | 鉴权 |
| Golang filter | 进程内，cgo | Go | 较好 | 接近原生 filter | 想用 Go 写原生 filter（contrib 扩展） |
| Dynamic Modules | 进程内，加载共享库 | Rust、Go、C++（通过 C ABI） | 接近原生 | HTTP/network/listener filter、集群、LB、access log 等多种扩展点 | 想要原生性能又不想维护 Envoy 构建 |

几点补充：

- **Dynamic Modules** 是这几年发展最快的方式：Envoy 定义一套稳定的 C ABI（`source/extensions/dynamic_modules/abi/`），模块编译成 `.so` 由 Envoy 加载，仓库里自带 Rust、Go、C++ 的 SDK。HTTP filter 的 dynamic module 扩展已经是 `stable` 状态，支持的扩展点也从 HTTP filter 扩展到了 network filter、listener filter、集群、负载均衡、access log、bootstrap 等。它的代价是：模块和 Envoy 跑在同一个进程里，模块崩溃 Envoy 也会崩溃；ABI 版本要和 Envoy 版本匹配。
- **ext_proc** 的数据流和使用细节可以参考本博客之前的 [Envoy 的 ext_proc]({{< relref "envoy-extproc" >}})。
- **Wasm** 的沙箱带来了隔离，但跨边界拷贝 header 和 body 有开销，在 body 很大的场景性能不理想。

选择建议：先考虑能否用现有扩展的组合（header mutation、RBAC、Lua 等）解决；需要复杂逻辑且能接受一次 RPC 的延迟，用 ext_proc；需要进程内的性能，优先考虑 Dynamic Modules；只有需要深入 Envoy 内部（比如新的协议、新的集群类型、改 HCM 行为）时，才写树内 C++ 扩展。

## 小结

- 扩展通过 `REGISTER_FACTORY` 静态注册，按 `typed_config` 的 type URL 查找；是否可用取决于是否被编进二进制（`extensions_build_config.bzl`）。
- 每个扩展在 `extensions_metadata.yaml` 里声明状态和安全姿态，新扩展需要 sponsor 和 reviewer。
- 一个树内 HTTP filter 包括：proto、filter、配置对象、工厂（`UnifiedFactoryBase`）、BUILD、构建注册、元数据、CODEOWNERS、测试、文档和发布说明。
- 配置对象只读共享，filter 实例每请求一个；配置错误返回 `absl::Status`，不抛异常。
- 不改源码的方式里，Dynamic Modules 接近原生性能，ext_proc 最灵活。

## 参考资料

- [Extending Envoy for custom use cases](https://www.envoyproxy.io/docs/envoy/latest/extending/extending)
- [EXTENSION_POLICY.md](https://github.com/envoyproxy/envoy/blob/main/EXTENSION_POLICY.md)
- [envoy-filter-example](https://github.com/envoyproxy/envoy-filter-example)
- [Dynamic modules（官方文档）](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/advanced/dynamic_modules)、[dynamic-modules-examples](https://github.com/envoyproxy/dynamic-modules-examples)
- 源码：`envoy/registry/registry.h`、`source/extensions/filters/http/common/factory_base.h`、`source/extensions/filters/http/header_mutation/`（一个完整的参考实现）

上一篇：[Envoy 开发者指南（十）：xDS]({{< relref "envoy-dev-10-xds" >}})
下一篇：[Envoy 开发者指南（十二）：Stats、日志与 Admin]({{< relref "envoy-dev-12-observability" >}})
