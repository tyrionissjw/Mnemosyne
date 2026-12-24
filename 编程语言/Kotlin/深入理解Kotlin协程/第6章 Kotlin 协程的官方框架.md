---
title: "第6章 Kotlin 协程的官方框架"
source: "深入理解Kotlin协程 (霍丙乾) (z-library.sk, 1lib.sk, z-lib.sk).pdf"
author: "霍丙乾"
book: "深入理解Kotlin协程"
tags:
  - 编程语言
  - Kotlin
  - 协程
  - 并发
  - 复习笔记
date: 2026-10-03
type: review-note
pages: "133-178"
status: 精读完成
rating: 核心必复习
source_chars: 40052
---

# 第6章 Kotlin 协程的官方框架（p133）

> [!abstract] 全章主线
> 第 5 章用 `CoroutineLite` 把官方框架的绝大多数核心功能都亲手实现了一遍，本章开始**正式认识 `kotlinx.coroutines` 本体**及其**生产级功能**。主线是四块：
> 1. **6.1 框架概述** —— 先看框架由哪些子模块构成（core / ui / reactive / integration），再补齐第 5 章没做的几个「开关型」能力：**启动模式 `CoroutineStart`**、**四个预置 `Dispatchers`**、**全局异常处理器（ServiceLoader）**、**取消检查（`isActive` / `yield`）**、**超时取消 `withTimeout`**、**禁止取消 `NonCancellable`**；
> 2. **6.2 Channel** —— [[Channel]]（热数据通道）：本质上是一个**并发安全的队列**，连接不同协程做通信；围绕「容量 / 迭代 / `produce`&`actor` / 关闭 / 广播 / 内部结构」展开；
> 3. **6.3 Flow** —— [[Flow]]（冷数据流）：协程版的响应式编程， responding to RxJava；围绕「与 RxJava 线程切换对比 / 冷流 / 异常处理 / 末端操作符 / 消费与触发分离 / 取消 / 创建方式 / 背压 / 变换」展开；
> 4. **6.4 select 多路复用** + **6.5 并发安全**（`Mutex` / `Semaphore` / `actor` 思路 / `ThreadLocal` 替代等）。
>
> **一句话记忆**：本章解决的是「官方框架拿来怎么**用对**」——什么时候用哪个 `Dispatcher`、什么时候必须手写取消检查、超时怎么设、`Channel` 和 `Flow` 怎么选、多路复用怎么写、并发数据怎么保护。

> [!tip] 复习建议
> - 本章**实践性极强**，建议把每节的「代码清单」当最小的可运行单元逐个验证（书中依赖版本统一为 **`kotlinx-coroutines 1.3.3`**）。
> - 两条最容易混淆的对比，务必做成表格背下来：**4 种启动模式**（表见 6.1.2）、**4 种调度器**（表见 6.1.3）。
> - `Channel` 是**热**的、`Flow` 是**冷**的：前者不消费也生产（ literally 一直在 send），后者**不消费则不生产**。
> - 语料为扫描 PDF 抽取，OCR 丢字较多（如 `l©©`→`100`、`Channel 区Int>`→`Channel<Int>`、`GlobalScope 几aunch`→`GlobalScope.launch`）。代码块已按语义**还原 OCR 乱码**，无法判定的地方显式标注「原文此处缺失 / OCR 不可辨识」。

---

## 本章结构概览

| 编号 | 小节 | 起始页 | 一句话要点 |
|---|---|---|---|
| 6.1 | 协程框架概述 | p132 | 官方框架的「总开关」面板 |
| 6.1.1 | 框架的构成 | p132 | core / ui / reactive / integration 四大块 |
| 6.1.2 | 协程的启动模式 | p134 | `CoroutineStart` 四种模式对比 |
| 6.1.3 | 协程的调度器 | p135 | `Default` / `IO` / `Main` / `Unconfined` 对比 |
| 6.1.4 | 协程的全局异常处理器 | p137 | `META-INF/services` + `ServiceLoader` |
| 6.1.5 | 协程的取消检查 | p138 | CPU 密集代码要自己用 `isActive` / `yield` |
| 6.1.6 | 协程的超时取消 | p140 | `withTimeout` / `withTimeoutOrNull` |
| 6.1.7 | 禁止取消 | p141 | `NonCancellable` + `withContext` |
| 6.2 | 热数据通道 Channel | p142 | 并发安全队列 = 协程间的管道 |
| 6.2.1 | 认识 Channel | p142 | `send` / `receive` 都是挂起函数 |
| 6.2.2 | Channel 的容量 | p144 | `RENDEZVOUS` / `UNLIMITED` / `CONFLATED` / `ArrayChannel` |
| 6.2.3 | 迭代 Channel | p146 | `iterator()` / `for...in` |
| 6.2.4 | `produce` 和 `actor` | p146 | 协程构造器，Channel 随协程结束关闭 |
| 6.2.5 | Channel 的关闭 | p148 | `isClosedForSend` vs `isClosedForReceive` |
| 6.2.6 | BroadcastChannel | p150 | 一对多广播，`openSubscription` |
| 6.2.7 | Channel 版本的序列生成器 | p152 | 比 `sequence` 更强（可并发） |
| 6.2.8 | Channel 的内部结构 | p154 | 双向链表队列 + 锁/挂起节点 |
| 6.3 | 冷数据流 Flow | p156 | 协程版响应式 |
| 6.3.1 | 认识 Flow | p157 | `flow { emit(...) }` + `collect` |
| 6.3.2 | 对比 RxJava 的线程切换 | p158 | `subscribeOn` / `observeOn` vs `flowOn` |
| 6.3.3 | 冷数据流 | p159 | 不消费则不生产，多次消费多次生产 |
| 6.3.4 | 异常处理 | p159 | `catch` 函数 |
| 6.3.5 | 末端操作符 | p161 | `collect` / `first` / `toList` … |
| 6.3.6 | 分离 Flow 的消费和触发 | p161 | `onEach` + `launchIn` |
| 6.3.7 | Flow 的取消 | p162 | Flow 本身没有 `cancel` |
| 6.3.8 | 其他 Flow 的创建方式 | p163 | `emit` 不是线程安全的 |
| 6.3.9 | Flow 的背压 | p163 | 生产快于消费怎么办 |
| 6.3.10 | Flow 的变换 | p165 | `map` / `transform` 等 |
| 6.4 | 多路复用 select | p166 | 哪个先到用哪个 |
| 6.4.1 | 复用多个 await | p166 | `select` + `onAwait` |
| 6.4.2 | 复用多个 Channel | p168 | `select` + `onReceive` |
| 6.4.3 | SelectClause | p169 | 可被 select 的事件类型族 |
| 6.4.4 | 使用 Flow 实现多路复用 | p169 | 多数场景可用 Flow 替代 `select` |
| 6.5 | 并发安全 | p171 | 协程也要防并发 |
| 6.5.1 | 不安全的并发访问 | p171 | 并发计数反例 |
| 6.5.2 | 协程的并发工具 | p172 | `Mutex` / `Semaphore` 等 |
| 6.5.3 | 避免访问外部可变状态 | p173 | 治本之法 |
| 6.6 | 本章小结 | p174 | 偏应用，为后续实战铺垫 |

---

## 6.1 协程框架概述（p132）

> [!abstract] 主线
> 通过参照 `CoroutineLite` 我们已经掌握了 `kotlinx.coroutines` 的**核心功能**，但官方框架在这些功能的实现上**仍有很多细节值得探讨**；同时它还提供了一批第 5 章没做的「开关」：**启动模式、多调度器、全局异常处理器、取消检查、超时取消、禁止取消**。

### 6.1.1 框架的构成（p132）

`kotlinx.coroutines` 是**独立于标准库之外**的、**以生产为目的**的框架，提供丰富的 API 支撑生产环境中异步程序的设计与实现。如图 6-1 所示，它主要由以下几部分构成：

| 组成部分 | 子库 | 作用 |
|---|---|---|
| **core** | — | **框架的核心逻辑**，包括第 5 章讨论的所有功能，以及 **Channel**、**Flow** 等特性 |
| **ui** | `android` / `javafx` / `swing` | 提供**各平台的 UI 调度器**和一些特有逻辑（**例如 Android 平台上的全局异常处理器设置**） |
| **reactive** | `reactive` | 对 **Reactive Streams**（`https://www.reactivestreams.org/`）的协程支持 |
| reactive | `reactor` | 对 **Reactor**（`https://projectreactor.io/`）的协程支持；**Spring 的 WebFlux 就是基于 Reactor 实现的** |
| reactive | `rx2` | 对 **RxJava 2.x**（`https://github.com/ReactiveX/RxJava`）版本的协程支持 |
| **integration** | `jdk8` | 对 **`CompletableFuture`** 的协程 API 支持 |
| integration | `guava` | 对 **`ListenableFuture`** 的协程 API 支持 |
| integration | `slf4j` | 提供 **`MDCContext` 作为协程上下文的元素**，使协程中使用 slf4j 打印日志时**能够读取对应的 MDC 中的键值对** |
| integration | `play-services` | 对 **Google Play 服务中的 `Task`** 的协程 API 支持 |

> [!info] 建议复习原书图表：第 133 页 - 图 6-1 官方协程框架的结构
> 核心结论：**core 是地基、ui 是平台适配、reactive 是与响应式世界的桥、integration 是与各种异步回调生态的桥** —— 也就是说，**凡是别家已有的异步原语（`Future` / `Task` / `Publisher` / `Observable`），官方都给了「转成挂起函数」的适配层**，这就是选型时优先选官方框架的现实理由。

这些库的命名方式均为 **`kotlinx-coroutines-<?>`**，按需要添加依赖：

```text
org.jetbrains.kotlinx:kotlinx-coroutines-core:1.3.3
// 添加 Android 的支持
org.jetbrains.kotlinx:kotlinx-coroutines-android:1.3.3
// 添加 Java 8 的支持
org.jetbrains.kotlinx:kotlinx-coroutines-jdk8:1.3.3
```

### 6.1.2 协程的启动模式（p134）

> [!note] 为什么会有启动模式？
> 第 5 章研发的 `CoroutineLite` 覆盖了大量官方基础功能，但**因篇幅有限有些特性没有涉及，启动模式就是其中之一**。官方的 `launch` 等 API 都多了一个参数 **`start`**，类型是 **`CoroutineStart`**，如**代码清单 6-1**：

```kotlin
// 代码清单 6-1 官方框架中的 launch 函数的定义
fun CoroutineScope.launch(
    context: CoroutineContext = EmptyCoroutineContext,
    start: CoroutineStart = CoroutineStart.DEFAULT,
    block: suspend CoroutineScope.() -> Unit
): Job { ... }
```

启动模式总共有 **4 种**：

| 模式 | 行为 | 是否会一定执行 | 响应取消的时机 |
|---|---|---|---|
| **`DEFAULT`** | 协程创建后**立即开始调度** | 否（执行前可能被取消） | **调度前若被取消，直接进入取消响应的状态** |
| **`ATOMIC`** | 立即开始调度，**执行到第一个挂起点之前不响应取消** | **是**（调度与执行合二为一，如原子操作） | 第一个挂起点之后才响应 |
| **`LAZY`** | **只有被需要时**（主动调用 `start` / `join` / `await`）才开始调度 | 取决于是否被需要 | 调度前被取消 → **直接进入异常结束状态** |
| **`UNDISPATCHED`** | 创建后**立即在当前函数调用栈中执行**，直到遇到第一个真正挂起的点 | **是** | 挂起点之后（同 ATOMIC） |

> [!note] 先弄清一件事：**立即调度 ≠ 立即执行**
> **立即调度**表示协程的调度器**立即接收调度指令**，但**具体执行的时机以及在哪个线程上执行还要看调度器的具体情况** —— 即「立即调度」到「立即执行」之间**通常会有一段时间**。

由此得到三条判据：

1. **`DEFAULT` 虽然是立即调度，但也有可能在执行前被取消**；
2. **`UNDISPATCHED` 是立即执行，因此协程一定会执行**；
3. **`ATOMIC` 虽然是立即调度，但把调度和执行两步合二为一了**，就像它的名字一样**保证调度和执行是原子操作**，因此协程也一定会执行。

> [!warning] `UNDISPATCHED` vs `ATOMIC`（最容易混）
> 二者**都保证协程一定执行**，但在**第一个挂起点之前**：
> - **`UNDISPATCHED` 运行在「协程创建时所在的线程」**；
> - **`ATOMIC` 会调度到「指定的调度器所在的线程」上执行**。

> [!tip] 实践建议
> 这些启动模式主要是为**应对某些特殊场景**设计的，**业务开发实践中使用 `DEFAULT` 和 `LAZY` 就足够了**。
> 对账 CoroutineLite：虽然我们没实现启动模式，但**自己写的 `launch` 启动协程的效果等价于使用了 `ATOMIC` 模式**（因为 `startCoroutine` 是直接在当前线程执行到第一个挂起点）。

### 6.1.3 协程的调度器（p135）

> [!abstract] 主线
> 调度器的实现机制我们已经非常清楚（第 5 章的拦截器）。官方框架**预置了 4 个调度器**，通过 `Dispatchers` 对象访问。

| 调度器 | 定位 | 关键特征 |
|---|---|---|
| **`Default`** | **默认调度器**，适合处理**后台计算** | 是一个 **CPU 密集型**任务调度器 |
| **`IO`** | **IO 调度器**，适合执行 **IO 相关操作** | 是一个 **IO 密集型**任务调度器 |
| **`Main`** | **UI 调度器** | 根据平台不同被初始化为**对应的 UI 线程的调度器**；例如 Android 上会把协程调度到 UI 事件循环中执行，**即通常在主线程上执行** |
| **`Unconfined`** | **「无所谓」调度器** | **不要求协程执行在特定线程上**。协程以它为调度器时，**在挂起点恢复执行时会在「恢复所在的线程」上直接执行**；如果嵌套创建以它为调度器的协程，这些协程会在启动时被调度到**协程框架内部的事件循环**上，**以避免出现 `StackOverflow`** |

使用场景选择：

| 场景 | 选择 | 理由 / 示例 |
|---|---|---|
| 协程内**访问 UI 资源** | **`Main`** | 为确保对 UI 读写的**并发安全性**，必须让相关协程在 UI 线程上执行 |
| **单纯计算任务**（存续时间短） | **`Default`** | CPU 密集 |
| **包含 IO 操作**（存续时间长、无须连续占据 CPU） | **`IO`** | IO 密集 |

```kotlin
// 代码清单 6-2 Main 调度器
GlobalScope.launch(Dispatchers.Main) {
    val user = getUserSuspend()
    nameView.text = user.name
}
```

> [!warning] 易错点：`Default` 和 `IO` 背后是**同一个线程池**！
> 如果仔细阅读两者的实现会发现它们背后**实际上是同一个线程池**，那为什么使用上有差异？
> 因为 **IO 任务通常会阻塞实际执行任务的线程**；阻塞过程中线程虽然**不占用 CPU，却占用了大量内存**，这段时间被 IO 任务占据线程实际上是**资源使用不合理**的表现。所以 IO 调度器做了两件事：
> 1. **对 IO 任务的并发量做了限制**，避免过多 IO 任务并发占用过多系统资源；
> 2. 在调度时为任务打上 **`PROBABLY_BLOCKING`** 标签，以方便线程池在执行任务调度时对**阻塞任务和非阻塞任务区别对待**。

> [!info] 跨平台提示
> **JavaScript 和 Native 平台上的调度器将在第 9 章讨论。**

自定义调度器（两种情况）：

**① 实现 `CoroutineDispatcher` 接口**（不多见），**代码清单 6-3**：

```kotlin
class MyDispatcher : CoroutineDispatcher() {
    override fun dispatch(context: CoroutineContext, block: Runnable) {
        ...
    }
}
```

**② 更常见：把自己定义好的线程池转成调度器**，**代码清单 6-4**：

```kotlin
Executors.newSingleThreadExecutor()
    .asCoroutineDispatcher()
    .use { dispatcher ->
        val result = GlobalScope.async(dispatcher) {
            delay(100)
            "Hello World"
        }.await()
    }
```

> [!warning] 线程泄露陷阱
> 用扩展函数 **`asCoroutineDispatcher`** 可以把 `Executor` 转成调度器，但**这个调度器需要在使用完毕后主动关闭，以免造成线程泄露**。本例用 **`use`** 在协程执行完成后主动关闭它。

另一个高频 API **`withContext`**，把上面例子简化成 **代码清单 6-5**：

```kotlin
Executors.newSingleThreadExecutor()
    .asCoroutineDispatcher()
    .use { dispatcher ->
        val result = withContext(dispatcher) {
            delay(100)
            "Hello World"
        }
    }
```

> [!note] `withContext` 三条要点
> 1. 它把**参数中的 Lambda 表达式调度到对应的调度器上**执行；
> 2. 它**自己本身就是一个挂起函数，返回值为 Lambda 表达式的值** → 作用**几乎等价于 `async { ... }.await()`**；
> 3. **与 `async { ... }.await()` 相比，`withContext` 的内存开销更低** → **对于 `async` 之后立即 `await` 的情况，应当优先使用 `withContext`**。

### 6.1.4 协程的全局异常处理器（p137）

> [!abstract] 主线
> `CoroutineLite` 里实现了「用异常处理器处理协程未捕获异常」的机制；**官方框架还支持全局的异常处理器**：**在根协程未设置异常处理器时，未捕获异常会优先传递给全局异常处理器处理，之后再交给所在线程的 `UncaughtExceptionHandler`**。

| 特性 | 说明 |
|---|---|
| 覆盖范围 | 可以获取到**所有协程未处理的未捕获异常** |
| 能力边界 | **并不能对异常进行捕获**（不能阻止程序崩溃） |
| 价值 | 在**程序调试和异常上报**等场景中非常有用 |

定义方式与普通异常处理器没区别，**代码清单 6-6**：

```kotlin
class GlobalCoroutineExceptionHandler : CoroutineExceptionHandler {
    override val key = CoroutineExceptionHandler
    override fun handleException(
        context: CoroutineContext,
        exception: Throwable
    ) {
        println("Global Coroutine exception: $exception")
    }
}
```

> [!warning] 关键之处：走 Java 的 `ServiceLoader` 机制
> 需要在 **classpath 下创建 `META-INF/services` 目录**，并在其中创建一个名为 **`kotlinx.coroutines.CoroutineExceptionHandler`** 的文件，文件内容就是全局异常处理器的**全类名**。本例中该文件内容为：
>
> ```text
> com.bennyhuo.kotlin.coroutine.ch06.exceptionhandler.GlobalCoroutineExceptionHandler
> ```

测试效果，**代码清单 6-7**：

```kotlin
GlobalScope.launch {
    throw ArithmeticException("Hey!")
}.join()
```

运行结果：

```text
Global Coroutine exception: java.lang.ArithmeticException: Hey!
Exception in thread "<... >" java.lang.ArithmeticException: Hey!
	at com.bennyhuo.kotlin.<...>.GlobalCoroutineExceptionHandlerKt$main$2.invokeSuspend(GlobalCoroutineExceptionHandler.kt:18)
```

> [!note] 两个重要结论
> 1. 如果**尝试在 Android 设备上运行**该程序，**部分机型可能只能看到全局异常处理器输出的异常信息**；
> 2. 换言之，**不配置全局异常处理器时，在 `Default` 或 `IO` 调度器上遇到未捕获异常，极有可能发生「程序闪退却没有任何异常信息」的情况** —— 此时配置全局异常处理器**就显得格外有用**。
>
> 限制：**全局异常处理器不适用于 JavaScript 和 Native 平台。**

### 6.1.5 协程的取消检查（p138）

> [!abstract] 问题
> 我们已经知道挂起函数可以通过 **`suspendCancellableCoroutine`** 响应所在协程的取消状态，异步任务的**取消响应点可能就在这些挂起点处**。**如果没有挂起点呢？**

例子：用 Java BIO 实现一个文件复制函数，其中不需要调用任何挂起函数，**代码清单 6-8 流复制函数的实现**（Kotlin 标准库扩展）：

```kotlin
public fun InputStream.copyTo(
    out: OutputStream,
    bufferSize: Int = DEFAULT_BUFFER_SIZE
): Long {
    var bytesCopied: Long = 0
    val buffer = ByteArray(bufferSize)
    var bytes = read(buffer)
    while (bytes >= 0) {
        out.write(buffer, 0, bytes)
        bytesCopied += bytes
        bytes = read(buffer)
    }
    return bytesCopied
}
```

> [!warning] 直接放进协程的后果
> 把这段程序直接放入协程后，**你会发现协程的取消状态对它没有丝毫影响**（因为循环里没有挂起点）。

**方案一：手工检查 `isActive`**，**代码清单 6-9 支持取消响应的流复制函数的实现**：

```kotlin
@UseExperimental(InternalCoroutinesApi::class)
suspend fun InputStream.copyToSuspend(
    out: OutputStream,
    bufferSize: Int = DEFAULT_BUFFER_SIZE
): Long {
    val job = coroutineContext[Job]
    ...
    while (bytes >= 0) {
        job?.let {
            it.takeIf { it.isActive } ?: throw job.getCancellationException()
        }
        ...
    }
    return bytesCopied
}
```

> [!note] 逻辑拆解
> - **如果 `job` 为空** → 说明所在协程是一个**简单协程**，这种情况**不存在取消逻辑**；
> - **如果 `job` 不为空且 `isActive != true`** → 说明当前协程被取消了，**抛出它对应的取消异常即可**。
> - `getCancellationException` 被标记为**内部 API**，因此需要添加注解 **`@UseExperimental(InternalCoroutinesApi::class)`** 才可编译通过。

> [!warning] 方案一的问题
> 目的能达到，但**看上去有些烦琐**，对协程内部逻辑了解不多的话**很容易出错**。

**方案二（推荐）：用官方提供的 `yield` 函数**，**代码清单 6-10 使用 yield 函数支持取消响应**：

```kotlin
suspend fun InputStream.copyToSuspend(
    out: OutputStream,
    bufferSize: Int = DEFAULT_BUFFER_SIZE
): Long {
    ...
    while (bytes >= 0) {
        yield()
        ...
    }
    return bytesCopied
}
```

> [!note] `yield()` 的两个作用
> 1. **主要作用：检查所在协程的状态，如果已经取消，则抛出取消异常予以响应**；
> 2. 此外还会**尝试出让线程的执行权，给其他协程提供执行机会**。

> [!info] 更易错的对比：协程 `yield` vs 线程 `yield`
> `yield` 操作在**线程的 API 中同样存在**，调用时会尝试提示线程的调度器「当前线程希望出让自己的执行权」。**在出让调度权方面，线程和协程的 `yield` 设计思路基本一致**；
> 但**线程的 `yield` 不会抛出中断异常**，因而我们知道**它不会检查线程的中断状态** —— 这是**线程的 `yield` 与协程的 `yield` 之间一个较大的差异**。

### 6.1.6 协程的超时取消（p140）

> [!abstract] 场景
> 发网络请求通常都会设超时（**所有网络框架如 OkHttp 都提供这样的参数**）。但如果某个特定请求用户等不了太久，**比如要求 5s 内没响应就要取消**，为此单独改网络库的超时配置并不方便。

手工做法（两个子协程互相卷），**代码清单 6-11 异步任务的超时取消**：

```kotlin
GlobalScope.launch {
    val userDeferred = async {
        getUserSuspend()
    }
    val timeoutJob = launch {
        delay(5000)
        userDeferred.cancel()
    }
    val user = userDeferred.await()
    timeoutJob.cancel()
    println(user)
}
```

> [!note] 手工做法的原理与缺点
> 启动两个子协程：一个请求数据、一个设置超时，**二者中任何一个成功执行都会取消另一个，最终只有一个可以正常结束**。
> 缺点：**没什么问题，只是不够简洁，甚至还有些令人迷惑**。

官方 API，**代码清单 6-12 使用 withTimeout 实现超时取消**：

```kotlin
GlobalScope.launch {
    val user = withTimeout(5000) {
        getUserSuspend()
    }
    println(user)
}.join()
```

| API | 超时后的行为 |
|---|---|
| **`withTimeout(timeMillis)`** | 若第二个参数 `block` 运行超时，**该 block 会被取消**，超时后 **`withTimeout` 直接抛出取消异常** |
| **`withTimeoutOrNull(timeMillis)`** | **不希望抛出取消异常时用这个** —— 超时的情况下**返回 `null`** |

### 6.1.7 禁止取消（p141）

> [!abstract] 一个真实的研究场景
> 作者在做示例时希望**用 `delay` 模拟耗时任务**，再在外部取消它来观察协程的取消响应效果。**代码清单 6-13 yield 函数功能的测试用例**：

```kotlin
GlobalScope.launch {
    val job = launch {
        listOf(1, 2, 3, 4).forEach {
            yield()
            delay(it * 100L)
        }
    }
    delay(200)
    job.cancelAndJoin()
}.join()
```

> [!warning] 问题：实验被干扰
> 本意是研究 `yield` 的作用，但**运行过程中响应协程取消的不一定是 `yield`** —— 因为 **`delay` 函数自身也可以响应取消**，甚至**由于它执行时挂起的时间跨度更大，反而非常容易干扰试验结果**。
> 一时又找不到更好的模拟耗时的 API，怎么办？

答案：官方提供了一个名为 **`NonCancellable`** 的上下文实现，**它的作用就是禁止作用范围内的协程被取消**。**代码清单 6-14 禁止 delay 函数响应取消**：

```kotlin
yield()
withContext(NonCancellable) {
    delay(it * 100L)
}
```

> [!warning] 使用约束（必须答得出）
> **`NonCancellable` 需要与 `withContext` 配合使用**，**不应当作为 `launch` 这样的协程构造器的上下文传入**，因为**这样做没有任何意义**。

---

## 6.2 热数据通道 Channel（p142）

> [!abstract] 主线
> Kotlin 协程框架也提供了**类似于 Go routine 的 Channel**，本节详细探讨它的工作机制和使用方法。

### 6.2.1 认识 Channel（p142）

> [!note] 一句话定义
> **Channel 实际上就是一个并发安全的队列，它可以用来连接协程，实现不同协程的通信。**

**代码清单 6-15 Channel 的基本使用**：

```kotlin
val channel = Channel<Int>()
val producer = GlobalScope.launch {
    var i = 0
    while (true) {
        delay(1000)
        channel.send(i++)
    }
}
val consumer = GlobalScope.launch {
    while (true) {
        val element = channel.receive()
        println(element)
    }
}
producer.join()
consumer.join()
```

> [!note] 例子要点
> - 构造了 `producer` / `consumer` 两个协程，**没有为它们明确指定调度器**，所以它们的调度器都是默认的 —— **在 Java 平台上就是基于线程池实现的 `Default`**；
> - 它们**可以运行在不同的线程上，也可以运行在同一个线程上**；
> - `producer` 中**每隔 1s 向 Channel 发送一个数字**，`consumer` 一直在读取并打印；显然**发送端比接收端更慢**；
> - **在没有值可以读到的时候，`receive` 是挂起的，直到有新元素到达** —— 所以 **`receive` 一定是挂起函数**。

> [!info] 建议复习原书图表：第 143 页 - 图 6-2 Channel 的基本示例执行流程
> 核心结论：两个协程（可能跨线程）通过中间的 Channel 队列解耦，**消费者与生产者的节奏完全独立**；图中体现的关键点是「receive 会让消费者协程挂起等待，而不是轮询或阻塞线程」。

### 6.2.2 Channel 的容量（p144）

> [!question] 为什么 `send` 也是挂起函数？
> 以熟知的 `BlockingQueue` 为例：往其中添加元素时，**元素在队列里实际上是占用了空间的**。如果队列空间不足，再添加元素就会出现两种情况：
> 1. **阻塞**，等待队列腾出空间；
> 2. **抛异常**，拒绝添加元素。
>
> `send` 也面临同样的问题：**Channel 本质上就是一个队列，队列中一定存在缓冲区**；一旦缓冲区满了且一直没人调用 `receive` 取走元素，**`send` 就需要挂起，等待接收者取走数据之后再写入 Channel**。

缓冲区的定义，**代码清单 6-16 Channel 的缓冲区设置**：

```kotlin
public fun <E> Channel(capacity: Int = RENDEZVOUS): Channel<E> =
    when (capacity) {
        RENDEZVOUS -> RendezvousChannel()
        UNLIMITED -> LinkedListChannel()
        CONFLATED -> ConflatedChannel()
        else -> ArrayChannel(capacity)
    }
```

| 容量常量 | 实现类 | 语义 |
|---|---|---|
| **`RENDEZVOUS`（默认值 0）** | `RendezvousChannel` | 本意是描述**「不见不散」**的场景：**如果不调用 `receive`，`send` 就会一直挂起等待** |
| **`UNLIMITED`** | `LinkedListChannel` | **来者不拒**；与 `LinkedBlockingQueue` 有异曲同工之妙 |
| **`CONFLATED`** | `ConflatedChannel` | 字面是「合并」，实际是**「置换」** —— **只有 1 个元素大小的缓冲区，新元素替换旧元素**（发 1、2、3、4、5 后接收端只能收到 5） |
| **具体数值 N** | `ArrayChannel(N)` | 效果类似于 **`ArrayBlockingQueue`** |

> [!note] 工厂函数的小陷阱（Kotlin 惯用法）
> 构造 Channel 时调用的是一个名为 **`Channel` 的函数** —— 虽然两个「Channel」看起来一样，但它**确实不是 Channel 的构造函数**。在 Kotlin 中我们经常**定义一个顶级函数来伪装成同名类型的构造器，这本质上就是工厂函数**。

> [!warning] `CONFLATED` 不是「合并成一个集合」
> 书中明确纠正了这个望文生义的误解：发送端发 1、2、3、4、5，**接收端并不会收到 `[1,2,3,4,5]` 这样的集合**，而是**只保留最后一个元素**（收到 5）。这是**置换**，不是合并。

**代码清单 6-17 send 函数挂起的情形**（故意放慢接收端节奏）：

```kotlin
val producer = GlobalScope.launch {
    var i = 0
    while (true) {
        delay(1000)
        i++ // 为了方便输出，我们将自增放到前面
        println("before send $i")
        channel.send(i)
        println("after send $i")
    }
}
val consumer = GlobalScope.launch {
    while (true) {
        delay(2000) // receive 之前延迟 2s
        val element = channel.receive()
        println("receive $element")
    }
}
```

输出（印证「send 挂起直到 receive 之后才继续往下执行」）：

```text
before send 1
  1000 ms later
receive 1
after send 1
  1999 ms later
before send 2
  1000ms later
receive 2
after send 2
```

> [!info] 建议复习原书图表：第 145 页 - 图 6-3 发送端挂起的执行流程
> 核心结论：`after send N` 出现在 **`receive N` 之后**，直观证明了 `RENDEZVOUS` 容量下 **`send` 是一个「等待接收方到达」的挂起点**（双向 rendezvous，不是单向投递）。

### 6.2.3 迭代 Channel（p146）

前面用 `while(true)` 做读写。Channel 本身有些像序列，可以依次读取，所以也可以直接获取它的 **`iterator`**，**代码清单 6-18**：

```kotlin
val consumer = GlobalScope.launch {
    val iterator = channel.iterator()
    while (iterator.hasNext()) {   // 挂起点
        val element = iterator.next()
        println(element)
        delay(2000)
    }
}
```

> [!note] **`iterator.hasNext()` 是挂起函数** —— 在**判断是否有下一个元素的时候就需要去 Channel 中读取元素**了。

自然可以简化成 `for...in`，**代码清单 6-19**：

```kotlin
val consumer = GlobalScope.launch {
    for (element in channel) {
        println(element)
        delay(2000)
    }
}
```

### 6.2.4 produce 和 actor（p146）

> [!abstract] 问题
> 前面是在协程**外部**定义 Channel 并在协程里访问它。有没有便捷的构造器直接构造生产者 / 消费者协程？当然是有的。

**代码清单 6-20 构造生产者协程**：

```kotlin
val receiveChannel: ReceiveChannel<Int> = GlobalScope.produce {
    repeat(100) {   // OCR 乱码处，原文形如 repeat(l©©)，按上下文还原为 100
        delay(100)  // OCR 乱码处，原文形如 delay(lEIEJB)，语义为延时
        send(it)
    }
}
```

**代码清单 6-21 构造消费者协程**：

```kotlin
val sendChannel: SendChannel<Int> = GlobalScope.actor<Int> {
    while (true) {
        val element = receive()
        println(element)
    }
}
```

> [!note] 类型关系（必背）
> **`ReceiveChannel` 和 `SendChannel` 都是 `Channel` 的父接口**：前者定义 **`receive`**，后者定义 **`send`**；**`Channel` 也因此既可以使用 `receive` 又可以使用 `send`**（继承了两边）。

> [!note] 三条要点
> 1. **与 `launch` 一样，`produce` 和 `actor` 也都被称为协程构造器**；
> 2. 通过这两个构造器启动的协程**与返回的 Channel 自然地绑定到了一起**，因此**协程结束时返回的 Channel 也会被立即关闭**；
> 3. 内部实现以 `produce` 为例：构造出一个 **`ProducerCoroutine`** 对象，该对象**也是 `Job` 的实现类之一**。

**代码清单 6-22 生产者协程构造器的内部实现**：

```kotlin
internal open class ProducerCoroutine<E>(
    parentContext: CoroutineContext, channel: Channel<E>
) : ChannelCoroutine<E>(parentContext, channel, active = true), ProducerScope<E> {
    override fun onCompleted(value: Unit) {
        _channel.close()          // 协程完成时
    }
    override fun onCancelled(cause: Throwable, handled: Boolean) {
        val processed = _channel.close(cause)   // 协程取消时
        if (!processed && !handled) handleCoroutineException(context, cause)
    }
}
```

> [!note] 注意：在**协程完成**和**取消**这两个方法调用中，**对应的 `_channel` 都会被关闭** —— 这就是「Channel 随协程结束而关闭」的实现位置。

> [!warning] API 稳定度警告（书中明确）
> `produce` 和 `actor` 这两个构造器看上去都很有用，不过目前前者仍被标记为 **`ExperimentalCoroutinesApi`**，后者则被标记为 **`ObsoleteCoroutinesApi`**，后续仍可能有较大改动。
> `actor` 文档中提到的 **issue #87**（`https://github.com/Kotlin/kotlinx.coroutines/issues/87`）也说明：相比基于 actor 模型的并发框架，**Kotlin 协程提供的这个 `actor` API 不过就是一个「返回 `SendChannel`」的协程构造器而已，功能相对简单，仍需要进一步设计和完善**。

### 6.2.5 Channel 的关闭（p148）

> [!abstract] 主线
> `produce` / `actor` 返回的 Channel **都会随着对应协程执行完毕而关闭**。而正因为有「关闭」这个概念，**Channel 才被称为热数据流**，与 6.3 节的 Flow 正好相反。

对于调用了 `close` 的 Channel：

| 属性 | 何时返回 true |
|---|---|
| **`isClosedForSend`** | **立即** —— 调用 `close` 后它立即停止接收新元素 |
| **`isClosedForReceive`** | **要等缓冲区里的元素全部被读取之后**才返回 true |

**代码清单 6-23 Channel 的关闭**（缓冲区大小为 3）：

```kotlin
val channel = Channel<Int>(3)
val producer = GlobalScope.launch {
    List(3) {
        channel.send(it)
        println("send $it")
    }
    channel.close()
    println("""close channel.
        | - ClosedForSend: ${channel.isClosedForSend}
        | - ClosedForReceive: ${channel.isClosedForReceive}""".trimMargin())
}
val consumer = GlobalScope.launch {
    for (element in channel) {
        println("receive $element")
        delay(1000)
    }
    println("""After Consuming.
        | - ClosedForSend: ${channel.isClosedForSend}
        | - ClosedForReceive: ${channel.isClosedForReceive}""".trimMargin())
}
```

输出（注意两个属性的时间差）：

```text
send 0
receive 0
send 1
send 2
close channel.
 - ClosedForSend: true
 - ClosedForReceive: false
  1000ms later
receive 1
  1000 ms later
receive 2
  1000 ms later
After Consuming.
 - ClosedForSend: true
 - ClosedForReceive: true
```

**关闭的意义**：

| 问题 | 回答 |
|---|---|
| 不关闭会不会资源泄露？ | 说到「关闭」容易想到 I/O，**不关闭 I/O 可能造成资源泄露**；但 **Channel 内部的资源其实就是个缓冲区**，不关闭它**并不会造成系统资源的泄露** |
| 那为什么要关？ | 因为不关闭会**让接收端一直处于挂起等待的状态** —— 所以**一定要在适当的时机关闭 Channel** |
| 由谁来关？ | **单向通信**：推荐**由发送端处理关闭**（类比「领导讲话，讲完说散会」，不能听众没听完就先说「我走了」）；**双向通信**：技术上两端对等，但**业务场景下通常不是**，建议**由主导的一方实现关闭** |
| 一对多 / 多对多？ | 这些情况中**仍然存在主导的一方**，**Channel 的生命周期最好由主导方来维护** |

### 6.2.6 BroadcastChannel（p150）

> [!abstract] 问题
> Channel 中存在一对多的情形，但从数据处理本身来讲，**虽然有多个接收端，同一个元素只会被一个接收端读到**（互斥）。**广播则不然，多个接收端不存在互斥行为。**

创建方式与普通 Channel 几乎没区别：

```kotlin
val broadcastChannel = broadcastChannel<Int>(5)
```

订阅与退订：

```kotlin
val receiveChannel = broadcastChannel.openSubscription()  // 订阅，得到一个 ReceiveChannel
// 获取订阅的消息：调用它的 receive 函数
// 取消订阅：调用 cancel 函数
```

完整例子，**代码清单 6-24 收发广播**（发送 0、1、2，启动 3 个协程同时接收；OCR 乱码处已按上下文还原）：

```kotlin
val broadcastChannel = BroadcastChannel<Int>(Channel.BUFFERED)
val producer = GlobalScope.launch {
    List(3) {          // 原文此处 OCR 乱码（形如 `List UH`），据「发送 0、1、2」还原为 List(3)
        delay(100)
        broadcastChannel.send(it)
    }
    broadcastChannel.close()
}
List(3) { index ->
    GlobalScope.launch {
        val receiveChannel = broadcastChannel.openSubscription()
        for (i in receiveChannel) {
            println("[#$index] received: $i")
        }
    }
}.joinAll()
```

输出：

```text
[#0] received: 0
[#2] received: 0
[#1] received: 0
  100ms later
[#2] received: 1
[#0] received: 1
[#1] received: 1
  100ms later
[#0] received: 2
[#2] received: 2
[#1] received: 2
```

> [!note] 结论：**广播时每一个接收端协程都可以读取每一个元素**（每个订阅者各拿到一份完整数据）。
> 注意观察输出：**接收顺序（#0/#1/#2）是不确定的**，这正是并发消费的体现。

> [!warning] 广播的一个「坑」：没有订阅者时数据会被丢弃
> 如果把发送端的 `delay(100)` 去掉，**你可能会发现什么都不会输出，或者说有部分元素接收不到**。一种可能的输出：
> ```text
> [#1] received: 1
> [#2] received: 1
> [#0] received: 1
> [#1] received: 2
> [#2] received: 2
> [#0] received: 2
> ```
> **原因：如果 `BroadcastChannel` 在发送数据时没有订阅者，那么这条数据会被直接丢弃** —— 上述情形就是 **0 被丢弃了**。

除了直接创建，也可以用普通 Channel **转换**，**代码清单 6-25**：

```kotlin
val channel = Channel<Int>()
val broadcast = channel.broadcast(3)   // 参数 3 表示缓冲区的大小
```

> [!note] 级联关系（读源码可知）
> 可以认为得到的 `broadcastChannel` 与原 Channel 是**级联关系**。**代码清单 6-26 直接创建用于发送广播的协程**：

```kotlin
fun <E> ReceiveChannel<E>.broadcast(
    capacity: Int = 1,
    start: CoroutineStart = CoroutineStart.LAZY
): BroadcastChannel<E> =
    GlobalScope.broadcast(Dispatchers.Unconfined,
        capacity = capacity, start = start,
        onCompletion = consumes()
    ) {
        for (e in this@broadcast) {   // 这实际上就是在读取原 Channel
            send(e)
        }
    }
```

> [!warning] 两个注意事项
> 1. 官方也为 `BroadcastChannel` 提供了类似 `produce` / `actor` 的构造器（**`broadcast` 函数**），可以直接启动一个协程并返回 `BroadcastChannel`；
> 2. **从原始 Channel 转换到 BroadcastChannel 其实就是对原 Channel 进行了一次读取操作** —— **如果还有其他协程也在读取这个原始 Channel，就会与 BroadcastChannel 产生互斥关系**（抢元素）。
> 3. **与 `BroadcastChannel` 相关的 API 大部分被标记为 `ExperimentalCoroutinesApi`**，后续也许还会调整，使用时应多加留意。

### 6.2.7 Channel 版本的序列生成器（p152）

> [!abstract] 主线
> 4.1.2 节讲过「序列的生成器」是基于**标准库协程 API** 实现的；**实际上 Channel 本身也可以用来生成序列**。

**代码清单 6-27 使用 Channel 模拟序列生成器**（OCR 乱码已还原）：

```kotlin
val channel = GlobalScope.produce(Dispatchers.Unconfined) {
    println("A")
    send(1)
    println("B")
    send(2)
    println("Done")
}
for (item in channel) {
    println("Got $item")
}
```

> [!note] 为什么传 `Dispatchers.Unconfined`？
> `produce` 创建的协程返回的是一个**缓冲区大小为 0 的 Channel**。为了让问题描述容易些，这里传入了 **`Dispatchers.Unconfined`** —— 这意味着**协程会立即在当前线程执行到第一个挂起点**，所以会**立即输出 A 并在 `send(1)` 处挂起**。

执行顺序拆解（**反直觉，务必看懂**）：

1. 后面的 `for` 循环读第一个值时，实际上就是调用 **`channel.iterator.hasNext()`**；
2. **`hasNext` 函数是挂起函数**，它检查是否有下一个元素，**在检查的过程中会让前面启动的协程从 `send(1)` 挂起的位置继续执行** → 于是**先输出 B**，然后再挂起到 `send(2)` 处；
3. 这时 `hasNext` **结束挂起**，`for` 循环输出第一个元素，以此类推。

> [!warning] 原文输出块 OCR 不可辨识（如实标注，不脑补具体输出）
> 书中该示例的**两段打印输出块在语料中被抽成了乱码**（形如 `12 e tnt ooo ABGOG`、`AGB60`，且推断其中丢失了 `Got`、`ttn`、`ooo` 等行），**无法逐字复原**。
> 但**正文给出的结论明确**，复习时只需记住这两条顺序：
> 1. **Channel 版：`B` 居然比 `Got 1` 先输出，同样 `Done` 也比 `Got 2` 先输出**；
> 2. **`sequence` 版则直观得多：先触发 `hasNext` 才输出 `A`，`yield` 把 1 传出作为第一个元素，随即输出 `Got 1`。**
>
> 书中强调：这**看上去不太符合直觉，但挂起恢复的执行顺序确实如此**，关键点就是 **`hasNext` 会挂起并触发协程内部从挂起点继续执行**。如果选择了其他调度器，**也会有其他合理的输出结果**。

对比标准库的序列生成器写法，**代码清单 6-28/6-32**：

```kotlin
val sequence = sequence {
    println("A")
    yield(1)
    println("B")
    yield(2)
    println("Done")
}
println("before sequence")
for (item in sequence) {
    println("Got $item")
}
```

| 对比项 | Channel 版 | `sequence` 版 |
|---|---|---|
| 是否有调度器概念 | **有**（可指定 `produce(Dispatchers.X)`，也可在内部 `withContext` 切换） | **没有**（甚至**没有办法为它设置协程上下文**） |
| `iterator.hasNext`/`next` 是否挂起函数 | **是（挂起）** | **不是挂起函数**，只是在 `hasNext` 时触发下一个元素的查找并触发生成器内部逻辑执行 |
| 能否调用 `delay` 等挂起函数 | **可以** | **不可以**（见下） |
| 执行顺序是否直观 | 不直观（上面的 B 先于 Got 1） | **直观得多**：先触发 `hasNext` 才输出 A，`yield` 把 1 传出作为第一个元素 → 输出 `Got 1` |
| 线程安全 | **可以胜任并发场景** | **不是线程安全的** |

> [!warning] 序列生成器的硬限制（回顾 3.1.3 / 4.1.2）
> 受 **`@RestrictsSuspension` 注解**的约束，**`delay` 函数不能在 `SequenceScope` 的扩展成员中被调用**，因而也不能在序列生成器的协程体内调用：
> ```kotlin
> val ints = sequence {
>     (1..3).forEach {
>         yield(it)
>     }
>     delay(1000)  // ERROR!
> }
> ```
> 假设不受此限制，调用 `delay` 会导致**后续执行流程的线程发生变化** —— 外部调用者会发现「访问下一个元素居然还会有切换线程的副作用」。不仅如此，**通过指定调度器来限定序列创建所在的线程同样不可以**。

**代码清单 6-29 使用 Channel 模拟序列生成器并切换调度器**：

```kotlin
val channel = GlobalScope.produce(Dispatchers.Unconfined) {
    println("A")
    send(1)
    withContext(Dispatchers.IO) {   // 在生成过程中切换调度器 —— sequence 做不到
        println("B")
        send(2)
        println("Done")
    }
}
```

> [!note] 收尾结论
> 实践中**不会直接将 Channel 当作序列生成器使用，但这个思路非常有意义** —— **Channel 也可以被用来构造 Flow**，后者在形式上更加类似于序列生成器（**见 6.3.8 节**）。

### 6.2.8 Channel 的内部结构（p154）

> [!abstract] 主线
> **支持 Channel 胜任并发场景的是其内部的数据结构**。本小节主要探讨缓冲区分别为**链表**和**数组**的两个版本。

**① 链表版本**（主要在 `AbstractSendChannel` 中），**代码清单 6-30 Channel 内部的链表**：

```kotlin
internal abstract class AbstractSendChannel<E> : SendChannel<E> {
    protected val queue = LockFreeLinkedListHead()
}
```

> [!note]
> - `LockFreeLinkedListHead` **本身其实就是一个双向链表的节点**，Channel 把它**首尾相连形成循环链表**，而这个 `queue` 就是**哨兵（sentinel）节点**；
> - **有新的元素添加时，就在 `queue` 的前面插入**，实际上就相当于**在整个队列的最后插入元素**。

**代码清单 6-31 链表的关键结构**：

```kotlin
public actual open class LockFreeLinkedListNode {
    private val _next = atomic<Any>(this)  // Node | Removed | OpDescriptor
    private val _prev = atomic<Any>(this)  // Node | Removed
}
```

> [!note] `LockFree` 在 Java 平台上的真相
> 所谓 **LockFree 在 Java 平台上其实是通过「原子读写」实现的**；对链表来说，需要修改的无非就是**前后节点的引用**。该实现基于论文 **“Lock-Free and Practical Doubly Linked List-Based Deques Using Single-Word Compare-and-Swap”**。

> [!info] 建议复习原书图表：第 155 页 - 图 6-4 单链表并发插入节点的问题
> 核心结论：**CAS 原子操作通常只能修改一个引用**，对需要同时修改前后引用的场景不适用。单链表 `Head -> A -> B -> C` 在 A、B 之间插入 X 时，需要先改 `X -> B` 再改 `A -> X`；**如果这个过程中 A 被删除，X 可能一并丢失**，得到 `Head -> B -> C`。这就是必须引入 `prev` 辅助的原因。

> [!info] 建议复习原书图表：第 156 页 - 图 6-5 无锁双向链表插入节点的过程
> 核心结论：**移除 A 时不直接断开连接，而是先把 `A.next` 和 `A.prev` 标记为 `Removed`（指向的节点不变）** —— 因此即便同时有节点 X 插入，链表仍有机会**在后续通过 CAS 修复前后节点引用**。这套「标记 + 事后修复」就是无锁双向链表的精髓。

**② 数组版本**（`ArrayChannel`，相对很简单）：

```kotlin
// 缓冲区大于 8，会先分配大小为 8 的数组，再在之后进行扩容
private var buffer: Array<Any?> = arrayOfNulls<Any?>(min(capacity, 8))
```

> [!note] 对这个数组**读写时会直接用 `ReentrantLock` 进行加锁**。
> 书中指出这里**还有优化空间**：对数组元素同样可以进行 **CAS 读写**，有兴趣可参考 **`ConcurrentHashMap`** 的实现 —— **JDK 1.7** 中对**段（Segment）数组**的读写采用了 **`Unsafe` 类的 CAS 读写**操作，**JDK 1.8 则直接放弃了分段**；对**桶（Bucket）**的读写也采用了 `Unsafe` 类的 CAS 读写操作。

> [!info] 跨平台对比
> - **JavaScript**：协程实现**简单得多**，因为它的协程**都只是在单线程上运行，基本不需要处理并发问题**；
> - **Native**：实现**目前仍在不断迭代中**，受限于 Native 的并发模型，**目前只能实现有限的线程切换功能**。

---

## 6.3 冷数据流 Flow（p156）

> [!abstract] 主线
> 随着 RxJava 的流行，响应式编程模型逐步深入人心。**Flow 就是 Kotlin 协程与响应式编程模型结合的产物。**

### 6.3.1 认识 Flow（p157）

先看序列生成器，**代码清单 6-32**：

```kotlin
val ints = sequence {
    (1..3).forEach {
        yield(it)
    }
}
```

> [!note] 每次访问 `ints` 的下一个元素时，序列生成器就执行内部逻辑直到遇到 `yield`。**如果希望在元素之间加个延时怎么办？** —— 做不到（`delay(1000) // ERROR!`，原因见 6.2.7）。

于是有了 Flow。**它的 API 与序列生成器极为相似**，**代码清单 6-34 创建 Flow**：

```kotlin
val intFlow = flow {
    (1..3).forEach {
        emit(it)
        delay(100)
    }
}
```

> [!note] 两条要点
> 1. **新元素由 `emit` 函数提供**；
> 2. **Flow 的执行体内部也可以调用其他挂起函数**，这样就可以在每次提供一个新元素后再延时 100ms。

Flow 也可以设定运行时所使用的调度器：

```kotlin
intFlow.flowOn(Dispatchers.IO)
```

> [!warning] `flowOn` 的作用范围（高频考点）
> **通过 `flowOn` 设置的调度器只对它之前的操作有影响** —— 因此这里意味着 **`intFlow` 的构造逻辑会在 IO 调度器上执行**。

最终消费要调用 **`collect`**（也是挂起函数），**代码清单 6-35 消费 Flow**：

```kotlin
GlobalScope.launch(myDispatcher) {
    intFlow.flowOn(Dispatchers.IO)
        .collect { println(it) }
}.join()
```

为方便区分，这里给协程设了一个自定义调度器（把协程调度到名叫 **`MyThread`** 的线程），结果：

```text
[MyThread] 1
[MyThread] 2
[MyThread] 3
```

> [!note] 结论：**生产在 IO（由 `flowOn` 决定），消费在 MyThread（由 `collect` 所在协程的调度器决定）** —— 这正是下一节与 RxJava 对比的基础。

### 6.3.2 对比 RxJava 的线程切换（p158）

RxJava 也是基于响应式编程模型的异步框架，它提供两个切换调度器的 API：**`subscribeOn` 和 `observeOn`**。**代码清单 6-36 RxJava 的调度器切换**：

```kotlin
Observable.create<Int> {
    (1..3).forEach { e ->
        it.onNext(e)
    }
    it.onComplete()
}.subscribeOn(Schedulers.io())
    .observeOn(Schedulers.from(myExecutor))
    .subscribe {
        println(it)
    }
```

> [!note] 其中 **`subscribeOn` 指定的调度器影响「前面」的逻辑，`observeOn` 影响「后面」的逻辑** —— 所以 `it.onNext(e)` 在 **`io` 调度器**上执行，而最后的 `println(it)` 在**通过 `myExecutor` 创建出来的调度器**上执行。

| RxJava | Flow（协程） | 说明 |
|---|---|---|
| `subscribeOn` | **`flowOn`** | **看似只有 `flowOn` 与 `subscribeOn` 对应** |
| `observeOn` | **`collect` 函数所在协程的调度器** | **`collect` 所在的协程自然就是订阅者，它运行在哪个调度器上由它自己指定** |

> [!tip] 为什么 Flow 更不容易混淆？
> 在学习和使用 RxJava 的过程中，**`subscribeOn` 和 `observeOn` 经常被混淆**；而在 Flow 中，**消费端就是一个普通协程，调度器由你自己显式指定**，订阅端在哪跑一目了然 —— **非常容易区分**。

### 6.3.3 冷数据流（p159）

> [!note] 定义
> **在一个 Flow 创建出来之后，不消费则不生产，多次消费则多次生产，生产和消费总是相对应的。**

**代码清单 6-37 Flow 可以被重复消费**：

```kotlin
GlobalScope.launch(dispatcher) {
    intFlow.collect { println(it) }
    intFlow.collect { println(it) }
}.join()
```

> [!note] `intFlow` 就是本节开头创建的那个 Flow，**消费它会输出 1,2,3；重复消费它会重复输出 1,2,3**。

| 类比对象 | 冷流表现 |
|---|---|
| **序列生成器** | 创建一个序列后去迭代它，**每次迭代都会创建一个新的迭代器从头开始迭代** |
| **RxJava `Observable`** | **每次调用它的 `subscribe` 都会重新消费一次** |
| **Channel（反例）** | **发送端并不依赖于接收端** —— 与冷流正好相反 |

> [!note] **所谓冷数据流，就是只有消费时才会生产的数据流**，这一点与 Channel 正好相反。
> 补充：**RxJava 也存在热数据流**，可以通过一定手段实现冷热数据流的转换；不过相比之下，**冷数据流的应用场景更为丰富**。

### 6.3.4 异常处理（p159）

Flow 的异常处理也比较直接：**直接调用 `catch` 函数**，**代码清单 6-38 捕获 Flow 的异常**：

```kotlin
flow {
    emit(1)
    throw ArithmeticException("Div 0")
}.catch { t: Throwable ->
    println("caught error: $t")
}
```

> [!note] 三条要点
> 1. 在 Flow 中抛出一个异常，**`catch` 函数就可以直接捕获到**；**如果没有调用 `catch`，未捕获的异常会在消费时抛出**；
> 2. **`catch` 函数只能捕获它上游的异常**（位置很重要）；
> 3. 想在 Flow **完成时**执行逻辑，用 **`onCompletion`**（**代码清单 6-39 订阅流的完成**）：

```kotlin
flow {
    emit(1)
    throw ArithmeticException("Div 0")
}.catch { t: Throwable ->
    println("caught error: $t")
}.onCompletion { t: Throwable? ->
    println("finally.")
}
```

> **`onCompletion` 用起来类似于 `try...catch...finally` 中的 `finally`** —— **无论前面是否存在异常，它都会被调用**，参数 `t` 则是前面**未捕获的异常**。

> [!warning] 设计原则：命令式 `try...catch` 违反 Flow 的设计原则
> 这套处理机制的设计初衷是**确保 Flow 操作中异常的透明**。因此 **代码清单 6-40 命令式的异常处理（不推荐）** 是违反原则的：

```kotlin
flow {
    try {
        emit(1)
        throw ArithmeticException("Div 0")
    } catch (t: Throwable) {
        println("caught error: $t")
    } finally {
        println("finally.")
    }
}
```

> **在 Flow 操作内部使用 `try...catch...finally`，这样的写法后续可能会被禁用。**

RxJava 里还有 **`onErrorReturn`** 这类「从异常中恢复」的操作，**代码清单 6-41 RxJava 从异常中恢复**：

```kotlin
val observable = Observable.create<Int> {
    ...
}.onErrorReturn { t ->
    println(t)
    10
}
```

> [!note] 上述代码**捕获异常后，返回 `10` 作为下一个值**（RxJava 的恢复语义）。

在 Flow 中也可以模拟类似操作，**代码清单 6-42 Flow 从异常中恢复**：

```kotlin
flow {
    emit(1)
    throw ArithmeticException("Div 0")
}.catch { t: Throwable ->
    println("caught error: $t")
    emit(10)      // OCR 乱码处，原文形如 emit(l©)，按上下文语义为发一个新值
}
```

> [!note] 关键
> 这里**可以使用 `emit` 重新生产新元素**。细心的读者一定会发现：**`emit` 定义在 `FlowCollector` 中**，因此**只要遇到 Receiver 为 `FlowCollector` 的函数，我们就可以生产新元素**（这正是 `catch { ... }` 里能 `emit` 的原因）。

> [!info] 版本演进提示（书中注明）
> **`onCompletion` 预计在协程框架的 1.4 版本中被重新设计**，之后它的作用类似于 **RxJava 中 `Subscriber` 的 `onComplete`**，即**作为整个 Flow 的完成回调使用，回调的参数也将包含整个 Flow 的未捕获异常** —— 参见 GitHub Issue：**Breaking change: Experimental Flow.onCompletion contract for cause #1732**（`https://github.com/Kotlin/kotlinx.coroutines/pull/1732`）。

### 6.3.5 末端操作符（p161）

> [!note] 前面的例子用 **`collect`** 消费 Flow 的数据 —— **`collect` 是最基本的末端操作符，功能与 RxJava 的 `subscribe` 类似**。

除 `collect` 之外的常见末端操作符大体分为两类：

| 类别 | 操作符 |
|---|---|
| **集合类型转换操作符** | **`toList`**、**`toSet`** 等 |
| **聚合操作符** | 把 Flow 规约到单值的 **`reduce`**、**`fold`** 等 |
| **获取单个元素的操作符** | **`single`**、**`singleOrNull`**、**`first`** 等 |

> [!warning] 判别末端操作符的简便方法（很实用）
> 由于 **Flow 的消费端一定需要运行在协程中**，因此 **末端操作符都是挂起函数** —— 看到一个挂起版本的 Flow 操作符，它就是末端操作符。

### 6.3.6 分离 Flow 的消费和触发（p161）

除了在 `collect` 处消费，还可以通过 **`onEach`** 来消费 —— **这样消费的具体操作就不需要与末端操作符放到一起，`collect` 函数可以放到其他任意位置调用**，如**代码清单 6-43 分离 Flow 的消费和触发**：

```kotlin
fun createFlow() = flow<Int> {
    (1..3).forEach {
        emit(it)
        delay(100)
    }
}.onEach { println(it) }

fun main() {
    GlobalScope.launch {
        createFlow().collect()
    }
}
```

由此衍生出一种新的消费写法，**代码清单 6-44 使用协程作用域直接触发 Flow**：

```kotlin
fun main() {
    createFlow().launchIn(GlobalScope)
}
```

> [!note] **`launchIn` 函数只接收一个 `CoroutineScope` 类型的参数** —— 把「触发」交给作用域，把「消费逻辑」留在 `onEach` 里，二者就此解耦。

### 6.3.7 Flow 的取消（p162）

> [!note] 一句话结论
> **Flow 没有提供取消操作，因为并不需要。** Flow 的消费**依赖 `collect` 这样的末端操作符，而它们又必须在协程中调用**，因此 **Flow 的取消主要依赖于末端操作符所在的协程的状态**。

**代码清单 6-45 Flow 的取消**：

```kotlin
val job = GlobalScope.launch {
    val intFlow = flow {
        (1..3).forEach {
            delay(1000)
            emit(it)
        }
    }
    intFlow.collect { println(it) }
}
delay(2500)
job.cancelAndJoin()
```

> [!note] 上述代码中**每隔 1000ms 生产一个元素，2500ms 以后协程被取消**，因此**最后一个元素生产前 Flow 就已经被取消了**，输出为：

```text
1
  1000ms later
2
```

> **如此看来，想要取消 Flow 只需要取消它所在的协程即可。**

### 6.3.8 其他 Flow 的创建方式（p163）

> [!abstract] 主线
> 我们已经知道了 `flow { ... }` 这种创建方式，**不过在这当中无法随意切换调度器 —— 因为 `emit` 函数不是线程安全的**。**代码清单 6-46 不能在 Flow 中直接切换调度器**（错误示例）：

```kotlin
flow { // BAD!!
    emit(1)
    withContext(Dispatchers.IO) {
        emit(2)
    }
}
```

想要在生成元素时切换调度器，**必须使用 `channelFlow` 函数**：

```kotlin
channelFlow {
    send(1)
    withContext(Dispatchers.IO) {
        send(2)
    }
}
```

此外也可以通过**集合框架**创建 Flow：

```kotlin
listOf(1, 2, 3, 4).asFlow()
setOf(1, 2, 3, 4).asFlow()
flowOf(1, 2, 3, 4)
```

> [!note] 呼应 6.2.7：**`channelFlow` 正是「Channel 可以被用来构造 Flow」的落地形式** —— 用 Channel 做底层缓冲，`send` 是线程安全的，于是可以在任意调度器上生产。

### 6.3.9 Flow 的背压（p163）

> [!abstract] 主线
> **只要是响应式编程，就一定会有背压问题。** 先看看背压究竟是什么：**背压问题在「生产者的生产速率高于消费者的处理速率」的情况下出现**。

为保证数据不丢失，可以考虑**添加缓冲**来缓解，**代码清单 6-47 为 Flow 添加缓冲**：

```kotlin
flow {
    List(100) {
        emit(it)
    }
}.buffer()      // 也可以为 buffer 指定一个容量
```

> [!warning] 缓冲只是治标
> **如果只是单纯地添加缓冲，而不是从根本上解决问题，就会造成数据积压。**
> 出现背压问题的**根本原因是生产和消费速率不匹配**，此时除**直接优化消费者的性能**以外，还可以采用一些**取舍的手段**。

**① `conflate`** —— **与 Channel 的 Conflated 模式一致，新数据会覆盖老数据**，**代码清单 6-48**：

```kotlin
flow {
    List(100) { emit(it) }
}.conflate()
    .collect { value ->
        println("Collecting $value")
        delay(100)
        println("$value collected")
    }
```

输出（**快速发送了 100 个元素，最后接收到的只有 2 个，结果不一定每次都一样**）：

```text
Collecting 1
1 collected
Collecting 99
99 collected
```

**② `collectLatest`** —— **顾名思义只处理最新的数据。看上去似乎与 `conflate` 没区别，其实区别很大**：

> [!warning] `conflate` vs `collectLatest`（高频混淆点）
> - **`conflate`**：**直接用新数据覆盖老数据**（中间数据压根不会被处理）；
> - **`collectLatest`**：**每一个数据都会被处理**（都会进入 lambda 并开始执行），**只不过如果前一个还没处理完、后一个就来了，处理前一个数据的逻辑就会被取消**。

**代码清单 6-49 使用 collectLatest 解决背压问题**：

```kotlin
flow {
    List(100) { emit(it) }
}.collectLatest { value ->
    println("Collecting $value")
    delay(100)
    println("$value collected")
}
```

运行结果：

```text
Collecting 0
Collecting 1
...
Collecting 97
Collecting 98
Collecting 99
  100ms later
99 collected
```

> [!note] 解读
> 前面的 **`Collecting` 输出了 0~99 的所有结果**，而 **`collected` 却只有 99** —— 因为**后面的数据到达时，处理上一个数据的操作正好被挂起了**（请注意其中的 `delay(100)`）。
> 除 `collectLatest` 之外，还有 **`mapLatest`**、**`flatMapLatest`** 等，**因为作用类似，故不再重复**。

### 6.3.10 Flow 的变换（p165）

> [!abstract] 主线
> 我们已非常熟悉集合框架的变换；**Flow 看上去与集合框架极其类似**，这一点**与 RxJava 的 `Observable` 的表现基本一致**。

**代码清单 6-50 Flow 的元素变换**：

```kotlin
flow {
    List(5) { emit(it) }
}.map {
    it * 2
}
```

也可以映射成**其他 Flow**，**代码清单 6-51 Flow 的嵌套**：

```kotlin
flow {
    List(5) { emit(it) }
}.map {
    flow { List(it) { emit(it) } }
}
```

> [!note] 实际上我们得到的是一个**数据类型为 Flow 的 Flow**（`Flow<Flow<Int>>`）。

如果希望把它们**拼接**起来，用 **`flattenConcat`**，**代码清单 6-52 拼接 Flow**：

```kotlin
flow {
    List(5) { emit(it) }
}.map {
    flow { List(it) { emit(it) } }
}.flattenConcat()
    .collect { println(it) }
```

| 拼接操作符 | 行为 | 顺序保证 |
|---|---|---|
| **`flattenConcat`** | **按顺序拼接** | **结果的顺序仍然是生产时的顺序** |
| **`flattenMerge`** | **并发拼接** | **不保证顺序与生产一致** |

---

## 6.4 多路复用 select（p166）

> [!abstract] 主线
> 在 **UNIX 的 IO 多路复用**中我们都接触过 `select`；**其实在协程中，`select` 的作用也与在 UNIX 中类似**（在一组事件里等最先到达的那个）。

### 6.4.1 复用多个 await（p166）

场景：**两个 API 分别从网络与本地缓存获取数据，期望哪个先返回就先用哪个做展示**。**代码清单 6-53 本地和网络获取用户信息**：

```kotlin
fun CoroutineScope.getUserFromApi(login: String) = async(Dispatchers.IO) {
    githubApi.getUserSuspend(login)
}

fun CoroutineScope.getUserFromLocal(login: String) = async(Dispatchers.IO) {
    File(localDir, login).takeIf { it.exists() }
        ?.readText()
        ?.let {
            gson.fromJson(it, User::class.java)
        }
}
```

> [!warning] 朴素写法的问题
> **不管先调用哪个 API，返回的 `Deferred` 的 `await` 都会被挂起**，最终得到的结果**可能并不是最先返回的**，这不符合预期。当然也可以启动两个协程分别 `await`，**不过这样会将问题复杂化**。

`select` 的解法，**代码清单 6-54 使用 select 复用 await**：

```kotlin
GlobalScope.launch {
    val login = "..."
    val localDeferred = getUserFromLocal(login)
    val remoteDeferred = getUserFromApi(login)
    val userResponse = select<Response<User?>> {
        localDeferred.onAwait { Response(it, true) }
        remoteDeferred.onAwait { Response(it, false) }
    }
}.join()
```

> [!note] 要点
> - **我们没有直接调用 `await`，而是调用 `onAwait` 在 `select` 中注册了回调**；
> - **`select` 总是会立即调用「最先返回的事件」的回调**；
> - 由于本地缓存可能不存在，因此 **`select` 的结果类型是 `Response<User?>`**。

> [!info] 建议复习原书图表：第 168 页 - 图 6-6 使用 select 等待异步结果
> 核心结论：图中两个 `Deferred`（`localDeferred` / `remoteDeferred`）竞争，只有 **first arrived** 的那个用来构造 `response` —— **`select` 的语义就是「取最先到达者」，其余分支被丢弃（不会被 await）**。

对于这个案例，**如果先返回的是本地缓存，还需要获取网络结果来展示最终结果**，**代码清单 6-55 完整的用户获取逻辑**：

```kotlin
GlobalScope.launch {
    userResponse.value?.let { println(it) }
    userResponse.isLocal.takeIf { it }?.let {
        val userFromApi = remoteDeferred.await()
        cacheUser(login, userFromApi)
        println(userFromApi)
    }
}.join()
```

### 6.4.2 复用多个 Channel（p168）

复用多个 Channel 的情况与上一节类似，**代码清单 6-56 select 复用多个 Channel**：

```kotlin
val channels = List(10) { Channel<Int>() }
GlobalScope.launch {
    delay(100)
    channels[Random.nextInt(10)].send(200)
}
val result = select<Int?> {
    channels.forEach { channel ->
        channel.onReceive { it }
        // OR
        channel.onReceiveOrNull { it }
    }
}
println(result)
```

| 注册方式 | Channel 被关闭时 |
|---|---|
| **`onReceive`** | **`select` 会直接抛出异常** |
| **`onReceiveOrNull`** | **遇到 Channel 被关闭的情况，`it` 的值就是 `null`** |

### 6.4.3 SelectClause（p169）

> [!question] 怎么知道哪些事件可以被 `select`？
> **其实所有能够被 select 的事件都是 `SelectClauseN` 类型**，包括：

| 类型 | 适用场景 | 示例 |
|---|---|---|
| **`SelectClause0`** | 对应事件**没有返回值**（如 `join` 没有返回值，那么 `onJoin` 就是此类） | **`代码清单 6-57`**：`select<Unit> { job.onJoin { println("Join resumed!") } }` —— `onJoin` 的参数是一个**无参函数** |
| **`SelectClause1`** | 对应事件**有返回值** | 前面的 **`onAwait`** 和 **`onReceive`** 都是此类 |
| **`SelectClause2`** | 对应事件**有返回值，此外还需要一个额外的参数** | **`Channel.onSend`** 有两个参数：**第一个是 Channel 数据类型的值**（表示即将发送的值），**第二个是发送成功时的回调参数** |

**代码清单 6-58 复用两个参数的 send**：

```kotlin
List(100) { element ->
    select<Unit> {
        channels.forEach { channel ->
            channel.onSend(element) { sentChannel ->
                println("sent on $sentChannel")
            }
        }
    }
}
```

> [!note] `onSend` 的第二个参数的形参 **`sentChannel` 表示数据成功发送到的 Channel 对象**。
> **因此，如果大家想要确认挂起函数是否支持 `select`，只需要查看其是否存在对应的 `SelectClauseN` 类型可回调即可。**（这是一条很实用的判断标准。）

### 6.4.4 使用 Flow 实现多路复用（p169）

> [!abstract] 主线
> **多数情况下，我们可以通过构造合适的 Flow 来实现多路复用的效果。** 6.4.1 节对 `await` 的复用方法也可以用 Flow 实现，**代码清单 6-59 使用 Flow 实现对 await 的多路复用**：

```kotlin
coroutineScope {
    val login = "..."
    listOf(::getUserFromApi, ::getUserFromLocal)   // ... ①
        .map { function ->
            ...
        }
}
```

**代码清单 6-59 使用 Flow 实现对 await 的多路复用**（OCR 乱码已还原）：

```kotlin
coroutineScope {
    val login = "..."
    listOf(::getUserFromApi, ::getUserFromLocal)  // ... ①
        .map { function ->
            function.call(login)                  // ... ②
        }
        .map { deferred ->
            flow { emit(deferred.await()) }       // ... ③
        }
        .merge()                                  // ... ④
        .onEach { user ->
            println("Result: $user")
        }.launchIn(this)
}
```

拆解各标号：

| 标号 | 做什么 |
|---|---|
| ① | **创建由两个函数引用组成的 List** |
| ② | **调用这两个函数**，得到各自的 `deferred` |
| ③ | **关键一步**：对于**每一个 `deferred` 创建一个单独的 Flow**，并在 Flow 内部**发送 `deferred.await()` 返回的结果**（即返回的 `User` 对象） |
| ④ | 现在有了两个 Flow 实例，**需要将它们整合成一个 Flow 进行处理，此时调用 `merge` 函数即可** |

> [!info] 建议复习原书图表：第 170 页 - 图 6-7 使用 merge 合并 Flow
> 核心结论：**每个数据源各包成一个 `Flow`，用 `merge` 合成单条流后按到达顺序消费** —— 用「合并流 + 取最先到达」替代 `select` 的竞争语义，写法更函数式、也更易扩展。

`Channel` 的读取复用场景同样可以用 Flow 完成。对照代码清单 6-56，**代码清单 6-60 使用 Flow 实现对 Channel 的复用**：

```kotlin
val channels = List(10) { Channel<Int>() }
val result = channels.map {
    it.consumeAsFlow()
}
    .merge()
    .first()
```

> [!note] **这比使用 `select` 实现的版本看上去更简洁明了**：**每个 Channel 都通过 `consumeAsFlow` 函数被映射成 Flow，再组合成一个 Flow，取第一个元素。**

---

## 6.5 并发安全（p171）

> [!abstract] 主线
> 我们使用线程解决并发问题时总会遇到线程安全问题；而 **Java 平台上的 Kotlin 协程实现免不了存在并发调度的情况**，因此**线程安全同样值得留意**。

### 6.5.1 不安全的并发访问（p171）

**代码清单 6-61 不安全的计数**：

```kotlin
var count = 0
List(1000) {
    GlobalScope.launch { count++ }
}.joinAll()
println(count)
```

运行结果（一次可能的结果）：

```text
990
```

> [!warning] 为什么不安全（两条原因）
> 运行在 Java 平台上，**默认启动的协程会被调度到 `Default` 这个基于线程池的调度器上**，因此 `count++` 是不安全的。**不安全的原因主要有以下两点**：
> 1. **`count++` 不是原子操作**；
> 2. **`count` 的修改不会立即刷新到主存，导致读写不一致**。

解决办法之一是**把 `count` 声明为原子类型，确保自增操作为原子操作**，**代码清单 6-62 确保修改的原子性**：

```kotlin
val count = AtomicInteger(0)
List(1000) {
    GlobalScope.launch {
        count.incrementAndGet()
    }
}.joinAll()
println(count.get())
```

> [!note] 当然，**直接粗暴地加锁也是一种思路，虽然我们都知道这不是一个好的解决方法**。

> [!info] 补充：`kotlinx.atomicfu`
> Kotlin 官方提供了一套原子操作封装 **kotlinx.atomicfu**（`https://github.com/kotlin/kotlinx.atomicfu`），**它的 Java 平台版本是基于 `AtomicXXXFieldUpdater` 来实现的**（`atomicfu` 其实就是 **atomic field updater** 的缩写）。
> **使用 `AtomicXXXFieldUpdater` 比直接使用 `AtomicReference` 在内存上的表现更好。** 值得一提的是，**官方的协程框架内部的状态维护就是基于这个框架实现的**。

### 6.5.2 协程的并发工具（p172）

除了线程中常用的手段，协程框架也提供了一些并发安全工具：

| 工具 | 说明 |
|---|---|
| **`Channel`** | **并发安全的消息通道**，我们已经非常熟悉 |
| **`Mutex`** | **轻量级锁**；它的 `lock` 和 `unlock` 语义上与线程锁比较类似，**之所以轻量是因为它在获取不到锁时不会阻塞线程，而只是挂起等待锁的释放** |
| **`Semaphore`** | **轻量级信号量**；信号量可以有多个，**协程在获取到信号量后即可执行并发操作**。**当 `Semaphore` 的参数为 1 时，效果等价于 `Mutex`** |

**代码清单 6-63 Mutex 使用示例**：

```kotlin
var count = 0
val mutex = Mutex()
List(1000) {
    GlobalScope.launch {
        mutex.withLock {
            count++
        }
    }
}.joinAll()
println(count)
```

**代码清单 6-64 Semaphore 使用示例**：

```kotlin
var count = 0
val semaphore = Semaphore(1)
List(1000) {
    GlobalScope.launch {
        semaphore.withPermit {
            count++
        }
    }
}.joinAll()
println(count)
```

> [!note] 一句话体会
> **与线程相比，协程的 API 在需要等待时挂起即可，因此显得更加轻量**；再加上它更具表现力的异步能力，**只要使用得当，就可以用更少的资源实现更复杂的逻辑**。

### 6.5.3 避免访问外部可变状态（p173）

> [!abstract] 主线
> 前面一直在探讨如何**正面解决**线程安全问题，**实际上多数时候我们并不需要这么做** —— 完全可以**想办法规避因可变状态的共享而引发的安全问题**。
> 上述计数程序出问题的**根源是「启动了多个协程且访问一个公共的变量 `count`」**；**如果我们能避免在协程中访问可变的外部状态，就基本上不用担心并发安全的问题**。

> [!note] 纯函数视角
> 如果编写函数时要求它**不得访问外部状态，只能基于参数做运算，通过返回值提供运算结果** —— 这样的函数不论何时何地调用，**只要传入的参数相同结果就保持不变**，因此它是可靠的，这样的函数也被称为**纯函数**。
> **我们在设计基于协程的逻辑时，应当尽可能编写纯函数，以降低程序出错的风险。**

把前面的计数例子改造一下，**代码清单 6-65 避免并发修改外部变量**：

```kotlin
val count = 0
val result = count + List(1000) {
    GlobalScope.async { 1 }
}.map {
    it.await()
}.sum()
println(result)
```

> [!note] 改造点：**`var count` 被改为 `val count`**，**「直接在协程内部访问外部 count 实现自增」被改为「返回增量结果」**（每个协程各自 `async { 1 }`，最后求和）。

> [!tip] 书中给出的总原则
> 你可能会觉得这个例子过于简单，**然而实际情况也莫过于此**。
> **总而言之：如非必须，则避免访问外部可变状态；如无必要，则避免使用可变状态。**

---

## 6.6 本章小结（p174）

> [!abstract] 小结要点
> - 本章介绍了**官方协程框架的功能特性**，内容**实践性较强，相比之下更偏重应用**；
> - 接下来几章将结合**更加具体的应用场景**来探讨协程的应用（自然过渡到[[第7章 Kotlin 协程在 Android 上的应用]]）。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 官方框架 `kotlinx.coroutines` 由哪几部分构成？`ui` / `reactive` / `integration` 各自包含哪些子库，各解决什么问题？
> 2. `integrations` 里哪个库是干什么的？「协程里用 slf4j 打印时能读到 MDC」靠哪个类？
> 3. `CoroutineStart` 有哪 4 种？「立即调度 vs 立即执行」的区别是什么？哪些模式「一定会执行」？
> 4. `UNDISPATCHED` 与 `ATOMIC` 都会在第一个挂起点前保证执行，它们的线程差异是什么？
> 5. `CoroutineLite` 里自己实现的 `launch` 等价于哪种启动模式？
> 6. 四个预置调度器分别适合什么场景？为什么 `Default` 与 `IO` 共用线程池却要有区别（`PROBABLY_BLOCKING` 标签的作用）？
> 7. `Unconfined` 在什么线程上执行？为什么会提到 `StackOverflow`？
> 8. 把线程池转成调度器用哪个扩展函数？忘记关闭会怎样？用什么方式关闭最省事？
> 9. `withContext` 与 `async { }.await()` 的关系？为什么官方建议优先 `withContext`？
> 10. 全局异常处理器的注册文件放在哪、文件名叫什么、内容是什么？它能「捕获」异常吗？限制是什么？
> 11. 为什么在 Android 上「不配置全局异常处理器，闪退可能没有任何异常信息」？
> 12. 协程里跑 CPU 密集的循环为什么取消不了？两种解决方案分别怎么写？`getCancellationException` 需要什么注解？
> 13. 协程的 `yield` 与线程的 `yield` 有什么异同？最关键的差异是什么？
> 14. 手写超时取消怎么实现？`withTimeout` 与 `withTimeoutOrNull` 的区别？
> 15. `NonCancellable` 的正确用法是什么？为什么不能放进 `launch` 的上下文？
> 16. Channel 的本质是什么？`send` 为什么也是挂起函数？
> 17. Channel 四种容量（`RENDEZVOUS` / `UNLIMITED` / `CONFLATED` / 数值）分别对应什么实现类和语义？`CONFLATED` 到底保留哪个元素？
> 18. `Channel(...)` 是构造函数吗？这是什么惯用法？
> 19. `produce` / `actor` 返回的类型是什么？`SendChannel` / `ReceiveChannel` / `Channel` 三者的继承关系？
> 20. `ProducerCoroutine` 在协程完成和取消时分别做了什么？这两个 API 当前的注解状态如何？
> 21. `isClosedForSend` 与 `isClosedForReceive` 谁先变 true？为什么？Channel 应该由谁来关闭？
> 22. 广播与普通 Channel 的核心区别？「发送时没有订阅者」会发生什么？把普通 Channel 转成广播时要注意什么？
> 23. 用 Channel 模拟序列生成器时，为什么会出现「B 比 Got 1 先输出」？`sequence` 为什么不会？
> 24. 为什么序列生成器里不能调用 `delay`（注解叫什么）？
> 25. Channel 内部链表为什么要用「无锁双向链表」（图 6-4 / 6-5 讲的是什么问题）？数组版本怎么保证并发安全？
> 26. `flowOn` 影响哪一侧的操作？与 RxJava 的 `subscribeOn` / `observeOn` 怎么对应？为什么 Flow 更不容易混淆？
> 27. 「冷数据流」的定义是什么？和 Channel 相比差别在哪？
> 28. `catch` 能捕获哪一侧的异常？`onCompletion` 对应 `try...catch...finally` 里的什么？为什么应避免在 Flow 内部写 `try...catch`？
> 29. 怎么快速判断一个操作符是不是末端操作符？
> 30. `onEach` + `launchIn(scope)` 解决了什么问题？
> 31. 为什么 Flow 不需要提供取消 API？怎么取消它？
> 32. 为什么 `flow { }` 里不能随意切调度器？想要在生成元素时切线程该用什么？
> 33. `conflate` 与 `collectLatest` 的处理策略差别是什么？（中间数据是否被处理）
> 34. `flattenConcat` 与 `flattenMerge` 的顺序保证？
> 35. `select` 的语义是什么？`onReceive` 与 `onReceiveOrNull` 在 Channel 关闭时的行为差别？
> 36. 怎样判断一个挂起函数能否被 `select`？`SelectClause0/1/2` 分别对应什么情形？各举一个例子。
> 37. 如何用 Flow 实现对 `await` / `Channel` 的多路复用（关键函数：`merge`、`consumeAsFlow`、`first`）？
> 38. 1000 个协程 `count++` 为什么结果不等于 1000？两条原因是什么？
> 39. 协程的 `Mutex` 为什么叫「轻量级」？`Semaphore(1)` 等价于什么？
> 40. 「避免访问外部可变状态」这条原则的落地改造长什么样（清单 6-65）？

## 相关笔记

- [[Kotlin]]
- [[协程]]
- [[挂起函数]]
- [[Channel]]
- [[Flow]]
- [[Dispatchers]]
- [[CoroutineContext]]
- [[Job]]
- [[Deferred]]
- [[结构化并发]]
- [[CoroutineScope]]
- [[CancellableContinuation]]
- [[ContinuationInterceptor]]
- [[第5章 Kotlin 协程框架开发初探]]
- [[第7章 Kotlin 协程在 Android 上的应用]]

