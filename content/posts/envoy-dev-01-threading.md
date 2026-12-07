---
weight: 4
title: "Envoy 开发者指南（一）：线程模型与事件循环"
date: 2026-12-07T08:03:00+08:00
lastmod: 2026-12-07T08:03:00+08:00
draft: false
author: "种树者"
description: "Envoy 的主线程与 worker 线程、Dispatcher 事件循环、post 与 deferredDelete、ThreadLocal slot 的配置分发机制，以及写 Envoy 代码时关于线程的硬性规则"
images: []

tags: ["Envoy", "Envoy 源码"]
categories: ["云原生"]

lightgallery: true
---

线程模型是理解 Envoy 的钥匙。Envoy 里几乎所有"看起来奇怪"的写法，比如回调里不能直接 `delete this`、配置对象都是 `shared_ptr<const T>`、filter 里不能调用阻塞的 RPC，根源都在这里。这一篇把线程模型、事件循环和跨线程通信的几个原语讲清楚。

<!--more-->

## 线程有哪些

一个运行中的 Envoy 进程里，主要有这几类线程：

| 线程 | 数量 | 做什么 |
| - | - | - |
| 主线程（main） | 1 | xDS、admin、启动与关闭、stats 刷新、集群管理、健康检查、DNS 回调 |
| worker | `--concurrency`，默认等于可用 CPU 数 | 处理下游连接和上游连接上的所有流量 |
| 文件刷写线程 | 每个 access log 文件一个 | 把 access log 的内存 buffer 写到磁盘 |
| GuardDog 线程 | 0 到 2 个 | 看门狗，检测主线程或 worker 是否卡死 |
| 其他 | 若干 | 比如 c-ares 之外的 DNS 解析器、某些扩展自己的后台线程 |

**关键约束：一个连接从 accept 到关闭，所有处理都在同一个 worker 上。** 下游连接是这样，为它创建的上游连接也是这样：每个 worker 有自己独立的上游连接池，worker 之间不共享连接。

这个设计的好处是数据面几乎不需要锁，扩展性很好，核数越多吞吐越高。代价是：

- worker 之间负载可能不均衡。长连接多的场景，某个 worker 可能分到明显更多的连接（（三）会讲连接均衡器）。
- 上游连接数会乘以 worker 数。16 个 worker 连同一个上游，最少可能有 16 条连接。
- 任何阻塞操作都会阻塞这个 worker 上的所有连接。

{{< mermaid >}}
graph TB
    subgraph Main[主线程]
        XDS[xDS 订阅]
        ADM[Admin]
        CM[ClusterManager]
        HC[健康检查 / DNS]
    end
    subgraph W1[Worker 1]
        D1[Dispatcher]
        C1[下游连接们]
        P1[上游连接池们]
    end
    subgraph W2[Worker 2]
        D2[Dispatcher]
        C2[下游连接们]
        P2[上游连接池们]
    end
    Main -- "post 新配置快照" --> D1
    Main -- "post 新配置快照" --> D2
    C1 --- P1
    C2 --- P2
{{< /mermaid >}}

## Dispatcher：每个线程一个事件循环

每个线程（主线程和每个 worker）都有一个 `Event::Dispatcher`，接口在 `envoy/event/dispatcher.h`，实现是 `source/common/event/dispatcher_impl.cc`，底层是 libevent。

`Dispatcher` 提供的核心能力：

```cpp
class DispatcherBase {
  virtual void post(PostCb callback) PURE;       // 跨线程安全：把回调扔到这个 dispatcher 的线程上执行
  virtual bool isThreadSafe() const PURE;       // 当前线程是不是这个 dispatcher 所在的线程
};

class Dispatcher : public DispatcherBase, ... {
  virtual FileEventPtr createFileEvent(os_fd_t fd, FileReadyCb cb, FileTriggerType trigger,
                                       uint32_t events) PURE;
  virtual Event::TimerPtr createTimer(TimerCb cb) PURE;
  virtual Event::TimerPtr createScaledTimer(Event::ScaledTimerType timer_type, TimerCb cb) PURE;
  virtual Event::SchedulableCallbackPtr createSchedulableCallback(std::function<void()> cb) PURE;
  virtual void deferredDelete(DeferredDeletablePtr&& to_delete) PURE;
  virtual Network::ClientConnectionPtr createClientConnection(...) PURE;
  virtual TimeSource& timeSource() PURE;
  virtual MonotonicTime approximateMonotonicTime() const PURE;
  virtual void run(RunType type) PURE;
  virtual void exit() PURE;
  // ...
};
```

几个要点：

- **只有 `post()` 是跨线程安全的**。其他方法（创建 timer、创建 file event、`deferredDelete`）都只能在 dispatcher 自己的线程上调用，实现里很多地方都有 `ASSERT(isThreadSafe())`。
- **Timer 用完即弃**。`createTimer()` 返回 `TimerPtr`（`unique_ptr`），`TimerPtr` 析构时 timer 自动取消。这是 Envoy 管理异步资源的通用模式：**持有句柄 = 持有资源，句柄析构 = 取消**。
- **Scaled timer** 是和 Overload Manager 配合的 timer：系统过载时，它的超时会按比例缩短，用来更快地回收空闲连接（`envoy.overload_actions.reduce_timeouts`）。HCM 的 idle timeout 等用的就是它。
- **`approximateMonotonicTime()`** 返回事件循环当前迭代开始时缓存的时间，不调用系统时钟，热路径上需要时间戳又不在乎毫秒级误差时用它。
- **时间一定要通过 `timeSource()` 拿**，不能直接调 `std::chrono::steady_clock::now()`。测试里会把 time source 换成 `SimulatedTimeSystem`，直接调系统时钟的代码没法测（见（十四））。

### 事件循环的一次迭代

一次迭代大致是这样：

1. libevent 等待 IO 事件、timer 到期或被调度的回调。
2. 依次执行就绪的回调：socket 可读可写、timer、`post` 过来的回调（`post` 本质是一个被调度到"本次迭代"的 `SchedulableCallback`，里面把队列里的回调一次性取出执行）。
3. 本次迭代里被 `deferredDelete` 的对象，在一个专门的 schedulable callback 里统一析构。

`post` 有一个容易忽略的语义：**它保证 FIFO**。同一个线程往同一个 dispatcher 上 post 的多个回调，按 post 的顺序执行。ThreadLocal 的配置更新正依赖这个保证。

## deferredDelete：为什么不能直接 delete

想象这样一个调用栈：

```
ConnectionImpl::onReadReady()
  -> FilterManager::onRead()
    -> HCM::onData()
      -> codec->dispatch()
        -> ActiveStream::decodeHeaders()
          -> SomeFilter::decodeHeaders()
            -> callbacks->sendLocalReply(...)   // 发现请求不合法，回 403
              -> ... -> ActiveStream 结束
```

如果 `ActiveStream` 结束时直接 `delete`，那么调用栈回退到 `ActiveStream::decodeHeaders()` 剩下的代码时，访问的就是已经释放的内存。

Envoy 的解决办法是：生命周期在回调里结束的对象，实现 `Event::DeferredDeletable` 接口，结束时调用 `dispatcher.deferredDelete(std::move(ptr))`。对象被挪进 dispatcher 的待删列表，等**当前这一串回调全部返回**，事件循环在稍后执行删除。

```cpp
// source/common/event/dispatcher_impl.cc
void DispatcherImpl::deferredDelete(DeferredDeletablePtr&& to_delete) {
  ASSERT(isThreadSafe());
  if (to_delete != nullptr) {
    to_delete->deleteIsPending();
    current_to_delete_->emplace_back(std::move(to_delete));
    if (current_to_delete_->size() == 1) {
      deferred_delete_cb_->scheduleCallbackCurrentIteration();
    }
  }
}
```

连接（`ConnectionImpl`）、HTTP stream（`ActiveStream`）、上游请求（`UpstreamRequest`）、连接池里的客户端（`ActiveClient`）、连接池本身，都是这样销毁的。

对写 filter 的开发者来说，这条规则的直接后果是：

- filter 的 `onDestroy()` 被调用之后，filter 对象**还活着一小会儿**，直到 deferred delete 执行。所以在 `onDestroy()` 里取消掉的异步操作，即使它的回调已经被 post 到队列里，执行时 filter 对象也还在（但这时不能再使用 callbacks）。
- 不要假设 `onDestroy()` 之后析构函数马上执行。清理逻辑放在 `onDestroy()` 里，不要放在析构函数里（析构时 dispatcher、callbacks 可能都不能用了）。

## ThreadLocal：配置怎么从主线程到达 worker

### 问题

主线程收到一份新的集群配置。所有 worker 都要用上它，但是：

- worker 在处理请求时读配置，主线程在更新配置，直接共享就要加锁，热路径加锁不可接受。
- 正在处理的请求可能还要继续用旧配置。

### 解决办法：Slot + post

Envoy 的 ThreadLocal 系统（接口 `envoy/thread_local/thread_local.h`，实现 `source/common/thread_local/thread_local_impl.cc`）提供一种"每个线程一个副本"的存储：

1. 主线程分配一个 **slot**（本质是一个下标）。
2. 主线程调用 `slot->set(cb)`，`cb` 会被 post 到每个 worker（主线程自己也执行一次），在各个线程上构造出该线程的 `ThreadLocalObject`，存到线程局部的 `data_[index]` 里。
3. worker 在处理请求时用 `slot->get()` 读取**本线程**的副本，不加锁。
4. 配置更新时，主线程调用 `runOnAllThreads(update_cb)`，同样 post 到每个线程，在各自线程上修改本线程的副本。

```cpp
// 简化后的用法
struct ThreadLocalConfig : public ThreadLocal::ThreadLocalObject {
  std::shared_ptr<const MyConfig> config_;
};

// 主线程：初始化
tls_ = ThreadLocal::TypedSlot<ThreadLocalConfig>::makeUnique(context.threadLocal());
tls_->set([initial = initial_config](Event::Dispatcher&) {
  auto obj = std::make_shared<ThreadLocalConfig>();
  obj->config_ = initial;
  return obj;
});

// 主线程：配置更新
void onConfigUpdate(std::shared_ptr<const MyConfig> new_config) {
  tls_->runOnAllThreads([new_config](OptRef<ThreadLocalConfig> obj) {
    obj->config_ = new_config;   // 在每个 worker 上执行，各改各的
  });
}

// worker：处理请求
const MyConfig& cfg = *(*tls_)->config_;
```

几个细节：

- `TypedSlot<T>` 是对 `Slot` 的类型安全包装，新代码应该优先用它。
- 更新时 post 的通常是一个 `shared_ptr<const Config>`。worker 换上新指针后，正在处理的请求如果已经持有旧配置的 `shared_ptr`，旧配置会一直活到这些请求结束。**这就是"配置是只读快照"的实现方式**，本质上是一种 RCU。
- `runOnAllThreads(cb, complete_cb)` 的第二个参数会在所有 worker 都执行完 `cb` 之后，回到主线程执行。需要"确认所有 worker 都切换完了"再做下一步（比如释放旧资源）时用它。
- slot 的回调都通过 `weak_ptr` 包了一层：slot 被销毁后，还在队列里的回调执行时会发现 slot 已经不在了，直接跳过。
- slot 的销毁本身也是 post 到所有线程上清空 `data_[index]`。所以**线程局部对象的析构发生在各自的 worker 线程上**，析构函数里可以安全地使用本线程的 dispatcher。

### 例子：ThreadLocalClusterManager

最典型的应用是集群管理（（八）会详细讲）。主线程上的 `ClusterManagerImpl` 持有所有集群的"主副本"，每个 worker 上有一个 `ThreadLocalClusterManagerImpl`，里面是该 worker 自己的集群视图、负载均衡器实例和连接池。

EDS 推来新的端点列表时：主线程更新主副本的 host set，然后 `runOnAllThreads` 把 host 的增删 post 到每个 worker，worker 各自更新自己的 host set、重建自己的负载均衡器数据结构、清理被删除 host 的连接池。

因为每个 worker 有自己的 LB 实例，像 round robin 这种有状态的算法，"轮询"的范围也是**每个 worker 各自轮询**，不是全局轮询。

## 跨线程的其他机制

除了 ThreadLocal，还有几种跨线程交互方式：

- **Stats**。counter、gauge 是原子变量，可以从任何线程更新；histogram 每个线程有自己的副本，由主线程定期合并。详见（十二）。
- **Runtime**。runtime 快照是不可变对象，主线程更新时通过 ThreadLocal 分发。
- **`Thread::MutexBasicLockable` + `ABSL_GUARDED_BY`**。少数确实需要共享可变状态的地方（比如 stats 的 symbol table、某些全局缓存）会用锁，并且必须用 Abseil 的线程注解标出被保护的成员。
- **`Singleton::Manager`**。进程级单例，在主线程创建。单例对象自己要处理好线程安全。

## 在 filter 里做异步操作

filter 里经常要调用外部服务（鉴权、限流、ext_proc）。正确的方式是**让回调回到 filter 所在的 worker 线程**。`source/docs/async_http_filters.md` 总结了三个同步问题：

1. 回调里访问 filter 成员要线程安全；
2. 回调可能在 `decodeHeaders` 还没返回时就同步触发；
3. filter 可能在回调到来之前就已经被销毁（比如客户端断开）。

推荐的做法：

- **用 Envoy 自己的异步客户端**（`Http::AsyncClient`、`Grpc::AsyncClient`），它们本身就在 worker 的 dispatcher 上运行，回调天然在 filter 的线程上。在 `onDestroy()` 里调用请求句柄的 `cancel()`，保证取消之后回调不会再来。
- **如果必须用别的线程**（比如调用一个只有阻塞 API 的库），在别的线程上做完后，用 `decoder_callbacks_->dispatcher().post(...)` 把结果送回 worker，并用 `weak_ptr` 判断 filter 是否还活着：

```cpp
void MyFilter::startAsyncWork() {
  // filter 需要继承 std::enable_shared_from_this<MyFilter>
  std::weak_ptr<MyFilter> weak_self = weak_from_this();
  Event::Dispatcher& dispatcher = decoder_callbacks_->dispatcher();
  thread_pool_->run([weak_self, &dispatcher]() {
    auto result = doBlockingWork();          // 在别的线程
    dispatcher.post([weak_self, result]() {  // 回到 worker 线程
      if (auto self = weak_self.lock()) {
        self->onWorkDone(result);
      }
    });
  });
}
```

- **注意同步回调**。很多异步客户端在某些情况下（比如目标集群不存在）会在 `send()` 调用内部**同步**调用失败回调。如果你的回调里调用了 `continueDecoding()`，而外层 `decodeHeaders()` 随后又返回了 `StopIteration`，状态就乱了。`ext_authz`、`ratelimit` 等 filter 里都有类似 `state_ == State::Calling` 的状态判断来处理这种情况，写异步 filter 时一定要照着处理。

## Watchdog（GuardDog）

既然 worker 被阻塞是严重问题，Envoy 有一个看门狗来发现它：

- 每个 dispatcher 会定期"摸一下"（touch）自己的 watchdog。
- GuardDog 线程定期检查每个 watchdog 上次被摸的时间，超过阈值就计数：`watchdog_miss`（默认 200ms）、`watchdog_mega_miss`（默认 1s）。
- 配置了 `kill_timeout` 时，超时就直接 abort 进程（并打印栈），用来把"卡死"变成"崩溃重启"。
- 主线程和 worker 的 watchdog 是分开配置的（bootstrap 的 `watchdogs.main_thread_watchdog` 和 `watchdogs.worker_watchdog`），stats 前缀分别是 `main_thread.` 和 `workers.`。

线上如果看到 `workers.watchdog_mega_miss` 在涨，基本可以确定有代码在 worker 上做了阻塞或者极其耗时的操作，比如同步 DNS、读大文件、跑一个病态的正则。

## 写 Envoy 代码时关于线程的硬性规则

1. **worker 上永远不要阻塞**：不做同步网络 IO、不读写文件（access log 有专门的刷写线程）、不 sleep、不等锁等很久。
2. **只在主线程修改共享配置**，通过 ThreadLocal 分发到 worker。代码里可以用 `ASSERT_IS_MAIN_OR_TEST_THREAD()` 表达这个约束。
3. **在回调里结束生命周期的对象，用 `deferredDelete`**。
4. **跨线程只用 `post()`**，并且要考虑目标对象在回调执行时可能已经不在了（`weak_ptr` 或可取消的句柄）。
5. **不要把 worker 上的对象引用交给别的线程**。比如把 `decoder_callbacks_` 的引用捕获进别的线程的 lambda 里直接调用，是经典的 data race。
6. **时间从 `TimeSource` 拿，随机数从 `Random::RandomGenerator` 拿**，方便测试注入。
7. **共享可变状态用锁时，加 `ABSL_GUARDED_BY` 注解**，并确认它不在热路径上。

## 小结

- Envoy 是"每个线程一个事件循环"的模型：主线程管控制面，worker 处理流量，一个连接只属于一个 worker。
- `Dispatcher` 提供 file event、timer、`post`、`deferredDelete`。只有 `post` 是跨线程安全的。
- 生命周期在回调里结束的对象，用 `deferredDelete` 延迟到本轮回调结束后析构。
- ThreadLocal slot + `post` 实现了无锁的配置分发：主线程构造新的只读配置，post 到每个 worker 替换指针，旧配置由 `shared_ptr` 引用计数自然回收。
- 异步 filter 的回调必须回到 worker 线程，并处理"同步回调"和"filter 已销毁"两种情况。

## 参考资料

- [Envoy threading model](https://blog.envoyproxy.io/envoy-threading-model-a8d44b922310)
- [Threading model（官方文档）](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/intro/threading_model)
- 源码：`envoy/event/dispatcher.h`、`source/common/event/dispatcher_impl.cc`、`envoy/thread_local/thread_local.h`、`source/common/thread_local/thread_local_impl.cc`
- [source/docs/async_http_filters.md](https://github.com/envoyproxy/envoy/blob/main/source/docs/async_http_filters.md)

上一篇：[Envoy 开发者指南（零）：总览]({{< relref "envoy-dev-00-overview" >}})
下一篇：[Envoy 开发者指南（二）：启动与生命周期]({{< relref "envoy-dev-02-lifecycle" >}})
