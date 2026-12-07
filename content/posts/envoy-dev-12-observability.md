---
weight: 4
title: "Envoy 开发者指南（十二）：Stats、日志与 Admin"
date: 2026-12-07T08:36:00+08:00
lastmod: 2026-12-07T08:36:00+08:00
draft: false
author: "种树者"
description: "Envoy 的 stats 模型、SymbolTable 与 StatName、stats 宏的用法、tag 提取与 stats 裁剪、日志宏与组件日志级别、admin 接口常用端点，以及 tracing 的接入点"
images: []

tags: ["Envoy", "Envoy 源码"]
categories: ["云原生"]

lightgallery: true
---

Envoy 的可观测性做得非常细：几千个 stats、按组件可调的日志、功能丰富的 admin 接口。作为开发者，一方面要用好它们定位问题，另一方面在写新代码时也要按照同样的标准提供可观测性，并且不能让它拖慢数据面。这一篇讲 stats、日志和 admin 的实现与用法。

<!--more-->

## Stats

### 四种类型

`source/docs/stats.md` 是这部分最权威的文档：

| 类型 | 含义 | 热重启时 |
| - | - | - |
| Counter | 只增的 64 位整数 | 保留 |
| Gauge | 可增可减的 64 位整数 | 按 `ImportMode` 决定是否累加 |
| Histogram | 数值分布，桶范围自动调整 | 不保留 |
| TextReadout | 字符串 | 不保留 |

### 线程模型

数据面上更新 stats 必须是无锁的：

- **Counter 和 Gauge** 是原子变量，任何线程都可以直接 `inc()`、`set()`。
- **Histogram** 每个 worker 有一份线程局部的副本（`ThreadLocalHistogram`），worker 只写自己的副本。主线程定期（stats flush 时）把所有 worker 的副本合并成区间（interval）和累计（cumulative）两份统计。为了不加锁，每个线程局部 histogram 内部有两份数据交替使用：主线程先通知所有 worker 切换到另一份，再合并不再被写入的那一份。
- **Scope** 的查找结果在每个线程有缓存。第一次在某个线程上按名字取 stat 时要查中央存储（加锁），之后走线程局部缓存。

所以**正确的用法是在初始化时创建 stats、保存引用，在数据面只调用 `inc()`/`set()`/`recordValue()`**。在每个请求里按字符串名字去创建或查找 stat，是性能问题的常见来源。

### SymbolTable 与 StatName

一个大型 Envoy 可能有几十万个 stat，名字像 `cluster.outbound|8080||reviews.default.svc.cluster.local.upstream_rq_200`，大量重复的片段。为了节省内存，Envoy 不直接存字符串，而是：

- 把名字按 `.` 切成 token，每个 token 在 **SymbolTable** 里分配一个整数 symbol。
- `StatName` 是 symbol 序列的紧凑编码（每个 token 通常 1 到 2 个字节），而不是字符串。
- 所有 stat 共享同一个 SymbolTable。

代价是：**把字符串变成 `StatName` 需要锁住 SymbolTable**（因为可能分配新的 symbol）。在 worker 上频繁地这样做会造成锁竞争。对应的工具：

- `StatNamePool`：在初始化时把一批名字转换好，存成 `StatName` 成员。
- `StatNameSet`：名字来自请求数据但取值范围有限（比如 HTTP 方法、Redis 命令、TLS cipher）时，初始化时用 `rememberBuiltin()` 预先登记，运行时查找不加锁。
- `StatNameDynamicPool` / `StatNameDynamicStorage`：名字确实是运行时才知道的，用它们生成不进 SymbolTable 的"动态" `StatName`，不加锁，但占用更多内存。

### 用宏定义 stats

大部分组件用一组宏定义 stats（`envoy/stats/stats_macros.h`）：

```cpp
#define ALL_MY_FILTER_STATS(COUNTER, GAUGE, HISTOGRAM)                                             \
  COUNTER(denied)                                                                                  \
  COUNTER(allowed)                                                                                 \
  GAUGE(active_checks, Accumulate)                                                                 \
  HISTOGRAM(check_latency, Milliseconds)

struct MyFilterStats {
  ALL_MY_FILTER_STATS(GENERATE_COUNTER_STRUCT, GENERATE_GAUGE_STRUCT, GENERATE_HISTOGRAM_STRUCT)
};

// 在配置对象构造时创建
MyFilterStats stats_{ALL_MY_FILTER_STATS(POOL_COUNTER_PREFIX(scope, prefix),
                                         POOL_GAUGE_PREFIX(scope, prefix),
                                         POOL_HISTOGRAM_PREFIX(scope, prefix))};

// 数据面
stats_.denied_.inc();
stats_.check_latency_.recordValue(ms);
```

- 宏里的行按 COUNTER、GAUGE、HISTOGRAM 分组、各组内按字母排序（格式检查会要求）。
- Gauge 的第二个参数是 `ImportMode`：`Accumulate`（热重启时新旧进程的值相加，比如活跃连接数）、`NeverImport`（不继承，比如配置的版本号）。
- Histogram 的第二个参数是单位：`Unspecified`、`Bytes`、`Nanoseconds`、`Microseconds`、`Milliseconds`、`Percent`。

如果配置对象会被频繁地重新创建（比如每次 xDS 更新都会重建），用 `MAKE_STAT_NAMES_STRUCT` 先在长生命周期的对象里把名字符号化一次，再用 `MAKE_STATS_STRUCT` 在每次创建时快速生成 stats，避免反复锁 SymbolTable。集群的 stats 就是这么做的。

### Scope 与前缀

stats 创建在某个 **Scope** 里，scope 带有名字前缀。filter 里拿到的 scope 通常已经带了 HCM 的前缀：HTTP filter 用 `UnifiedFactoryBase` 时，`context.scope()` 是 `http.<stat_prefix>.` scope，所以 filter 只需要再加自己的前缀（比如 `ext_authz.`），最终名字是 `http.ingress_http.ext_authz.denied`。

scope 由调用者拥有，scope 被销毁时，它下面的 stats 在没有其他引用后也会被释放。所以**不要在 scope 销毁后继续使用从它创建的 stats 引用**，一般做法是让 stats 和 scope 由同一个配置对象持有。

### Tag 提取

Envoy 的 stat 名字是扁平的字符串，但 Prometheus 等系统需要带标签的指标。Envoy 用 **tag 提取**把名字里的一部分变成标签：

- 内置了一批默认规则（`use_all_default_tags`，默认开启），比如从 `cluster.<name>.upstream_rq_200` 里提取 `envoy_cluster_name` 和 `envoy_response_code`。
- 可以在 bootstrap 的 `stats_config.stats_tags` 里自定义正则规则或固定标签。
- 新代码里如果引入了"名字中嵌入可变部分"的 stats（比如按某个配置项名字分组），应该同时考虑加一条默认的 tag 提取规则（`source/common/config/well_known_names.cc`），否则 Prometheus 用户看到的会是大量不同名字的指标。

### Stats 的裁剪和输出

- **裁剪**：stats 太多会占内存、拖慢输出。`stats_config.stats_matcher` 可以按前缀、后缀、正则排除或只包含部分 stats。被排除的 stat 依然可以在代码里 `inc()`，只是一个空操作。
- **Sinks**：`stats_sinks` 配置把 stats 推送到外部系统（statsd、DogStatsD、metrics service、OpenTelemetry 等），按 `stats_flush_interval`（默认 5 秒）刷新。
- **拉取**：admin 的 `/stats`（文本或 JSON）、`/stats/prometheus`（Prometheus 格式）。

## 日志

### 组件 logger

Envoy 用 spdlog，每个组件有自己的 logger，日志级别可以分别调整。组件 ID 定义在 `source/common/common/logger.h` 的 `ALL_LOGGER_IDS` 里，比如 `admin`、`config`、`connection`、`conn_handler`、`filter`、`http`、`http2`、`pool`、`router`、`runtime`、`upstream` 等。

类通过继承 `Logger::Loggable<Logger::Id::xxx>` 选择 logger：

```cpp
class MyFilter : public Http::PassThroughFilter, Logger::Loggable<Logger::Id::filter> {
  void doSomething() {
    ENVOY_LOG(debug, "processing {} items", count);
  }
};
```

### 常用宏

| 宏 | 用途 |
| - | - |
| `ENVOY_LOG(level, fmt, ...)` | 用类的组件 logger 打日志 |
| `ENVOY_LOG_MISC(level, fmt, ...)` | 不在 `Loggable` 类里时，用 `misc` logger |
| `ENVOY_CONN_LOG(level, fmt, connection, ...)` | 自动加上 `[Cxxx]` 连接 ID 前缀 |
| `ENVOY_STREAM_LOG(level, fmt, stream, ...)` | 自动加上 `[Cxxx][Syyy]` 连接和 stream ID 前缀 |
| `ENVOY_LOG_FIRST_N`、`ENVOY_LOG_ONCE`、`ENVOY_LOG_EVERY_POW_2`、`ENVOY_LOG_PERIODIC` | 限频，防止日志刷屏 |
| `ENVOY_TAGGED_LOG` 等 | 结构化的键值标签 |

几条规则：

- **数据面上的日志一律用 `debug` 或 `trace` 级别**。线上默认是 `info`，一个请求一条 `info` 日志会严重影响性能，也会刷爆磁盘。可能由外部流量触发的警告，用限频宏。
- **用 `ENVOY_CONN_LOG` / `ENVOY_STREAM_LOG`**，带上连接和 stream ID，排查时可以用 `[C123][S456]` 把一个请求的所有日志串起来。
- 日志参数在级别不满足时不会被求值（宏会先检查级别），但不要在参数里写有副作用或很重的表达式。
- 格式字符串用 `fmt` 语法（`{}`），不是 printf 语法。

### 调整日志级别

- 启动参数：`-l debug` 设置全局级别，`--component-log-level upstream:debug,connection:trace` 按组件设置。
- 运行时：admin 的 `POST /logging?level=debug`、`POST /logging?http=trace`。
- `--enable-fine-grain-logging` 开启细粒度模式：不再按组件，而是可以**按源文件**设置级别（`POST /logging?paths=source/common/http/*:trace`），调试特定文件时很有用。它和 `--component-log-level` 不能同时使用。

### 日志格式

`--log-format` 自定义格式，默认是 `[%Y-%m-%d %T.%e][%t][%l][%n] [%g:%#] %v`，其中 `%t` 是线程 ID，`%n` 是组件名，`%g:%#` 是源文件和行号。调试多线程问题时，线程 ID 能帮你确认代码运行在哪个 worker 上。

## Admin 接口

admin 是一个单独的 HTTP 服务（bootstrap 的 `admin` 配置），由主线程处理。常用端点：

| 端点 | 作用 |
| - | - |
| `/stats`、`/stats?filter=<regex>`、`/stats?usedonly` | 查看 stats |
| `/stats/prometheus` | Prometheus 格式 |
| `/clusters` | 每个集群的 host、健康状态、连接和请求统计 |
| `/config_dump` | 当前所有配置（见（十）） |
| `/listeners` | listener 和它们的地址 |
| `/server_info` | 版本、启动参数、运行状态、uptime |
| `/ready` | 是否处于 LIVE 状态，可以用于就绪探针 |
| `/runtime`、`/runtime_modify` | 查看和修改 runtime 值 |
| `/logging` | 查看和修改日志级别 |
| `/memory`、`/memory/tcmalloc` | 内存使用 |
| `/heapprofiler`、`/cpuprofiler`、`/heap_dump`、`/allocprofiler` | 性能剖析（需要相应的构建选项） |
| `/certs` | 加载的证书和过期时间 |
| `/init_dump` | 尚未就绪的 init target |
| `/healthcheck/fail`、`/healthcheck/ok` | 让 HTTP 健康检查 filter 返回失败或成功，用于下线 |
| `/drain_listeners` | drain listener |
| `/reset_counters` | 清零 counter，调试用 |
| `/quitquitquit` | 退出进程 |
| `/contention` | 锁竞争统计（需要 `--enable-mutex-tracing`） |
| `/stats/recentlookups` | 最近按字符串查找 stat 的记录，用来发现"在数据面上按名字查 stat"的代码 |

**admin 接口没有任何鉴权，绝对不能暴露到外网**。生产环境通常只监听在 localhost 或 Unix socket 上。

扩展可以注册自己的 admin 端点：`context.serverFactoryContext().admin()->addHandler(prefix, help, callback, removable, mutates_state)`。admin handler 在主线程上执行，要访问 worker 上的数据，需要 post 过去再汇总。

## Tracing

HCM 的 `tracing` 配置开启分布式追踪，tracer 是扩展（`source/extensions/tracers/`），包括 OpenTelemetry、Zipkin、Datadog、SkyWalking 等。

- HCM 为每个请求创建一个 span，router 为每次上游请求创建一个子 span。
- filter 可以通过 `callbacks->activeSpan()` 拿到当前 span，加 tag 或创建子 span。
- 发出的外部调用（`AsyncClient`）可以带上父 span，让外部服务的调用也出现在链路里。
- 采样决策由 HCM 的 `random_sampling`、`client_sampling`、`overall_sampling` 和 request ID 扩展共同决定。

## 写新代码时的可观测性清单

1. **每个重要的决策分支都有 counter**：比如允许、拒绝、出错、超时、降级。
2. **每个 local reply 有唯一的 `details`**。
3. **stats 在初始化时创建**，数据面只做原子操作。
4. **数据面日志用 debug/trace**，带连接和 stream ID；可能被外部触发的警告要限频。
5. **需要在 access log 里看到的信息，放进 filter state 或 dynamic metadata**，并实现序列化。
6. **降级模式要有 stat 和 warn 日志**（`STYLE.md` 的要求）。

## 小结

- Counter、Gauge 是原子变量，Histogram 是线程局部的副本由主线程合并，数据面上更新 stats 无锁。
- stat 名字用 SymbolTable 符号化以节省内存，但符号化需要加锁，所以要在初始化时完成；运行时才知道的名字用 `StatNameSet` 或动态 `StatName`。
- 用 stats 宏定义 stats，gauge 要选对 `ImportMode`。
- 每个组件有自己的 logger，数据面日志用 debug/trace 并带连接和 stream ID。
- admin 接口功能强大但没有鉴权，只能本地访问。

## 参考资料

- [source/docs/stats.md](https://github.com/envoyproxy/envoy/blob/main/source/docs/stats.md)
- [source/docs/logging.md](https://github.com/envoyproxy/envoy/blob/main/source/docs/logging.md)
- [Statistics（官方文档）](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/observability/statistics)
- [Administration interface](https://www.envoyproxy.io/docs/envoy/latest/operations/admin)
- 源码：`envoy/stats/stats_macros.h`、`source/common/stats/thread_local_store.cc`、`source/common/stats/symbol_table.h`、`source/common/common/logger.h`

上一篇：[Envoy 开发者指南（十一）：扩展机制与写一个 HTTP Filter]({{< relref "envoy-dev-11-extensions" >}})
下一篇：[Envoy 开发者指南（十三）：用 Bazel 构建 Envoy]({{< relref "envoy-dev-13-build" >}})
