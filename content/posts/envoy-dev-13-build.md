---
weight: 4
title: "Envoy 开发者指南（十三）：用 Bazel 构建 Envoy"
date: 2026-12-07T08:39:00+08:00
lastmod: 2026-12-07T08:39:00+08:00
draft: false
author: "种树者"
description: "Envoy 的构建体系：bzlmod 与 Envoy Bazel registry、hermetic Clang 工具链、CI Docker 镜像与 do_ci.sh、常用编译模式和 config、裁剪扩展、树外构建、compile db、sanitizer，以及提速技巧"
images: []

tags: ["Envoy", "Envoy 源码", "Bazel"]
categories: ["云原生"]

lightgallery: true
---

Envoy 是一个很大的 C++ 项目：几百个第三方依赖、上万个源文件，冷编译一次在普通笔记本上要一两个小时。构建系统是 Envoy 开发者绕不开的一关。这一篇讲 Envoy 的构建体系，以及日常开发里最常用的命令和技巧。

<!--more-->

{{< admonition note "构建系统近期变化很大" >}}
最近一两年 Envoy 的构建做了几次大的迁移：依赖管理从 `WORKSPACE` 迁到了 **bzlmod**（`MODULE.bazel`），默认工具链从"使用本机安装的 Clang"变成了 **Bazel 自动下载的 hermetic Clang**，原来的 `--config=clang`、`--config=libc++`、`bazel/setup_clang.sh` 这一套已经不再需要。网上很多教程是旧的，以仓库里的 `bazel/README.md` 和 `ci/README.md` 为准。本文对照写作时的 main 分支（Bazel 9.x）。
{{< /admonition >}}

## 整体结构

| 文件或目录 | 作用 |
| - | - |
| `.bazelversion` | 固定 Bazel 版本，用 bazelisk 会自动下载对应版本 |
| `MODULE.bazel` | 根模块：声明所有依赖（`bazel_dep`）和模块扩展 |
| `MODULE.bazel.lock` | 依赖解析的锁文件 |
| `.bazelrc`、`ci.bazelrc` | 各种 `--config` 的定义 |
| `user.bazelrc` | 个人配置，已被 `.gitignore`，`.bazelrc` 会 `try-import` 它 |
| `bazel/` | Envoy 自己的 Bazel 规则（`envoy_build_system.bzl`）、依赖元数据（`deps.yaml`）、工具链配置 |
| `api/MODULE.bazel`、`mobile/MODULE.bazel` | `api/` 和 `mobile/` 是独立的 Bazel 模块 |

依赖通过 [Envoy Bazel registry](https://github.com/envoyproxy/bazel-registry) 解析：Envoy 维护了一个自己的 registry，对第三方依赖的补丁也放在那里，而不是放在 Envoy 仓库里。升级依赖的流程是：先更新 registry，再更新 `MODULE.bazel` 里的 `bazel_dep` 版本和 `bazel/deps.yaml`，最后用 `./ci/do_ci.sh registry` 或 `lockfiles` 重新生成锁文件。

## 两种构建方式

### 方式一：CI Docker 镜像（推荐）

和 CI 完全一致的环境，不用关心本机装了什么：

```bash
# 进入交互式 shell
./ci/run_envoy_docker.sh bash

# 构建 fastbuild 版本的二进制并跑所有测试
./ci/run_envoy_docker.sh './ci/do_ci.sh dev'

# 只构建 debug 版本的二进制
./ci/run_envoy_docker.sh './ci/do_ci.sh debug.server'

# 只跑某个目录的测试
./ci/run_envoy_docker.sh './ci/do_ci.sh debug //test/common/http/...'

# 构建 release 二进制
./ci/run_envoy_docker.sh './ci/do_ci.sh release.server_only'
```

产物默认在宿主机的 `/tmp/envoy-docker-build/envoy/source/exe/` 下，可以用 `ENVOY_DOCKER_BUILD_DIR` 改位置。

`do_ci.sh` 的常用目标：

| 目标 | 含义 |
| - | - |
| `dev` / `dev.server` / `dev.test` | `-c fastbuild` 构建和/或测试 |
| `debug` / `debug.server` / `debug.test` | `-c dbg` |
| `release` / `release.server_only` | `-c opt` |
| `asan`、`tsan`、`msan` | 带 sanitizer 跑测试 |
| `coverage` | 覆盖率，报告在 `generated/coverage/coverage.html` |
| `fuzz` | fuzz 测试 |
| `format` | 全部格式和 lint 检查 |
| `check_proto_format` / `fix_proto_format` | API proto 的格式检查和修复 |
| `clang-tidy` | clang-tidy 检查 |
| `docs` | 构建文档 |
| `cto.*` | 各种编译期选项组合的测试 |

每个目标后面都可以跟 Bazel 的目标模式，只构建或测试一部分。

### 方式二：本机直接用 Bazel

Linux 上只需要很少的系统依赖（`bazel/README.md` 里列了 Ubuntu 和 Fedora 的包列表，主要是 `libxml2-dev`、`libtool`、`autoconf`、`patch`、`python3-pip` 等），再装好 Go（构建 BoringSSL 和 buildifier 需要）和 bazelisk：

```bash
bazel build envoy                       # 等价于 //source/exe:envoy
bazel build -c opt envoy                # 优化构建
bazel build -c dbg envoy                # 调试构建
bazel test //test/common/http:conn_manager_impl_test
```

编译器是 Bazel 自动下载的 hermetic Clang（配 libc++），**不需要任何 `--config`**。这是官方唯一推荐的配置。另外支持 `--config=gcc`（hermetic GCC + libstdc++，仅 Linux x86_64），主要用来保证代码能被 GCC 编译。Clang 配 libstdc++ 这种组合已经不受支持。

macOS 上需要完整的 Xcode，用 Apple Clang，debug 构建还要加 `--spawn_strategy=local --features=oso_prefix_is_pwd`。

## 编译模式

- `-c fastbuild`（默认）：不优化，不带完整调试信息。编译最快，适合跑测试。
- `-c dbg`：不优化，带完整调试信息，**`ASSERT` 生效**。调试和跑测试的首选。
- `-c opt`：优化，`ASSERT` 不生效（`RELEASE_ASSERT` 依然生效）。性能测试、发布用。

注意 `ASSERT` 只在 debug 构建里检查。所以**写完代码要用 `-c dbg` 跑一遍测试**，否则一些断言失败在 fastbuild 或 opt 下是发现不了的。（`cto.asserts` 目标测试的就是"release 模式下开启断言"的组合。）

## 常用的 config

| config | 作用 |
| - | - |
| `--config=asan` | AddressSanitizer + UBSan，检测内存错误 |
| `--config=tsan` | ThreadSanitizer，检测数据竞争 |
| `--config=msan` | MemorySanitizer，检测未初始化内存 |
| `--config=coverage` | 覆盖率插桩 |
| `--config=gcc` | 用 GCC 构建 |
| `--config=openssl` | 用 OpenSSL（通过兼容层）替代 BoringSSL，会关闭 HTTP/3 |
| `--config=rbe`、`--config=remote-cache` | CI 用的远程执行和远程缓存（定义在 `ci.bazelrc`，需要相应的凭据） |
| `--config=docker-clang` | 在 Docker 沙箱里执行构建动作 |
| `--config=sizeopt` | 优化二进制大小 |

`AGENTS.md` 里特别提醒：sanitizer、coverage 这类构建非常耗资源，没有必要时不要在本机跑，交给 CI。

## 裁剪和定制扩展

Envoy 默认编译了几百个扩展。如果你只需要其中一部分（比如嵌入式场景要减小二进制），有几种方式：

1. **命令行开关单个扩展**：

   ```bash
   bazel build envoy --//source/extensions/filters/http/kill_request:enabled           # 打开默认关闭的
   bazel build envoy --//source/extensions/wasm_runtime/v8:enabled=false               # 关闭默认打开的
   ```

2. **覆盖整个扩展列表**：建一个目录，放空的 `MODULE.bazel`、空的 `BUILD` 和一份修改过的 `extensions_build_config.bzl`，然后：

   ```bash
   bazel build envoy \
     --override_repository=+envoy_build_config_ext+envoy_build_config=/path/to/my_build_config
   ```

   注意这里用的是 bzlmod 下的**规范仓库名**（`+envoy_build_config_ext+envoy_build_config`），而不是以前的 `@envoy_build_config`。可以把这行写进 `user.bazelrc`。

3. **Wasm 引擎**：`--@proxy-wasm-cpp-host//bazel:engine=wasmtime`（可选 `v8`、`wamr`、`wasmtime`、`null`、`disabled`）。以前的 `--define wasm=...` 已经不支持，会直接报错。

## 树外构建

很多公司需要在 Envoy 之外维护自己的扩展。bzlmod 下的做法是建一个自己的 Bazel 模块，把 Envoy 作为依赖：

```python
# MODULE.bazel
module(name = "my_envoy")

bazel_dep(name = "envoy", version = "1.41.0-dev")
bazel_dep(name = "envoy_api", version = "1.41.0-dev")

# 指向本地的 Envoy 源码（或者用 git_override 指向某个 commit）
local_path_override(module_name = "envoy", path = "/path/to/envoy")
local_path_override(module_name = "envoy_api", path = "/path/to/envoy/api")
```

然后在自己的 BUILD 里用 Envoy 的规则（`@envoy//bazel:envoy_build_system.bzl`）定义扩展，链接一个包含 Envoy 主程序和自己扩展的二进制。Envoy 仓库里的 `bazel/tests/external/` 是一个在 CI 中持续测试的树外构建示例，比网上的旧教程可靠。官方的 [envoy-filter-example](https://github.com/envoyproxy/envoy-filter-example) 也可以参考，但要注意它的构建方式是否已经跟上了 bzlmod。

树外构建的一个现实问题是**跟随上游**：Envoy 的内部 C++ 接口没有稳定性承诺，每次升级 Envoy 都可能要改扩展代码。这也是 Dynamic Modules 越来越受欢迎的原因（见（十一））。

## 写 BUILD 文件

规则在 `bazel/DEVELOPER.md`，要点：

- 用 Envoy 的宏：`envoy_cc_library`、`envoy_cc_test`、`envoy_cc_mock`、`envoy_cc_extension`、`envoy_extension_cc_test`，不要用原生的 `cc_library`、`cc_test`。这些宏会加上 Envoy 统一的编译选项、可见性规则和测试设置。
- **每个 `#include` 都要有对应的 `deps`**。缺了 deps 可能在本地碰巧编译通过（因为传递依赖），但 CI 的 layering check 会报错。
- `envoy/` 下的接口目标以 `_interface` 结尾，`source/` 下的实现以 `_lib` 结尾，测试以 `_test` 结尾，mock 以 `_mocks` 结尾。
- BUILD 文件的格式用 buildifier 检查，`bazel run //tools/code_format:check_format -- fix` 会一起处理。

## Compile db 与 IDE

在 Envoy 里靠 grep 读代码效率很低。生成 `compile_commands.json` 之后，用 clangd（VS Code、Neovim、Emacs 等都支持）可以精确跳转、查找引用、看类型：

```bash
TEST_TMPDIR=/tmp tools/gen_compilation_database.py
```

- 设置 `TEST_TMPDIR` 是为了让生成数据库时用的 Bazel 输出不被后续的 `bazel build` 清掉。
- macOS 上可以加 `--exclude_contrib` 减少目标。
- 生成需要先把相关目标编译一遍（主要是生成 protobuf 的头文件），第一次比较慢。

VS Code 用户可以直接用仓库里的 `.devcontainer` 配置，在容器里开发。

## 提速技巧

1. **磁盘和内存要够**。完整构建需要几十 GB 的磁盘，链接 Envoy 主二进制时单个进程就需要好几 GB 内存。机器内存不够时用 `--jobs=N` 限制并行度，否则会被 OOM killer 杀掉。
2. **用远程缓存**。本地可以跑一个 [bazel-remote](https://github.com/buchgr/bazel-remote)，配置 `--remote_cache=http://127.0.0.1:28080/`。在不同分支、不同编译模式之间切换时，缓存命中能省下大量时间。团队可以共享一个远程缓存。
3. **只构建和测试你改动的部分**。`bazel test //test/extensions/filters/http/my_filter/...` 而不是 `//test/...`。
4. **`--test_output=streamed`** 看实时输出，`--test_arg="-l trace"` 打开测试里 Envoy 的 trace 日志（注意前面要先加一个 `--test_arg="--"`）。
5. **`--runs_per_test=100`** 复现偶发失败的测试（flaky）。
6. **`bazel build -s`** 看实际执行的命令，`--explain=file.txt` 看为什么要重新构建。
7. **不要随便 `bazel clean --expunge`**，它会删掉所有缓存，下次是一次完整的冷构建。

## 格式与 lint

提交前必须通过格式检查，这是 CI 最常见的失败原因：

```bash
tools/local_fix_format.sh            # 检查并修复未提交的改动
tools/local_fix_format.sh -main      # 检查相对 main 的所有改动
bazel run //tools/code_format:check_format -- fix         # C++、BUILD、.bzl、proto
bazel run //tools/spelling:check_spelling_pedantic -- fix # 拼写检查（注释里的单词也查）
./tools/proto_format/proto_format.sh fix                  # api/ 下的 proto
```

格式工具用的是仓库固定版本的 clang-format，本机装的 clang-format 版本不同可能会给出不同的结果，所以尽量用这些 Bazel 目标。拼写检查会检查注释，专有名词要加进 `tools/spelling/spelling_dictionary.txt`。

## 小结

- 依赖用 bzlmod 管理，通过 Envoy 自己的 Bazel registry 解析；工具链是 hermetic Clang + libc++，不需要任何 `--config`。
- 最省心的方式是用 `./ci/run_envoy_docker.sh` 和 `./ci/do_ci.sh`，和 CI 环境完全一致。
- 写完代码用 `-c dbg` 跑测试，因为 `ASSERT` 只在 debug 构建里生效。
- 裁剪扩展用命令行开关或覆盖 `envoy_build_config` 仓库；树外构建参考 `bazel/tests/external/`。
- 用 compile db + clangd 读代码，用远程缓存加速构建，提交前跑格式检查。

## 参考资料

- [bazel/README.md](https://github.com/envoyproxy/envoy/blob/main/bazel/README.md)
- [bazel/DEVELOPER.md](https://github.com/envoyproxy/envoy/blob/main/bazel/DEVELOPER.md)
- [bazel/EXTERNAL_DEPS.md](https://github.com/envoyproxy/envoy/blob/main/bazel/EXTERNAL_DEPS.md)
- [ci/README.md](https://github.com/envoyproxy/envoy/blob/main/ci/README.md)
- [AGENTS.md](https://github.com/envoyproxy/envoy/blob/main/AGENTS.md)：给 AI 代理的说明，但对人类开发者同样是一份很好的速查表

上一篇：[Envoy 开发者指南（十二）：Stats、日志与 Admin]({{< relref "envoy-dev-12-observability" >}})
下一篇：[Envoy 开发者指南（十四）：测试]({{< relref "envoy-dev-14-testing" >}})
