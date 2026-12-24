---
title: "第5章 Kotlin 协程框架开发初探"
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
pages: "87-132"
status: 精读完成
rating: 核心必复习
source_chars: 43703
---

# 第5章 Kotlin 协程框架开发初探（p87）

> [!abstract] 全章主线
> 本章是全书**最硬核的一章**：丢开 `kotlinx.coroutines`，只用 **Kotlin 标准库**的协程基础设施（[[Continuation]] / `suspendCoroutine` / `createCoroutine` / `startCoroutine` / [[CoroutineContext]]），按官方框架的设计思路手写一个**迷你协程框架 `CoroutineLite`**（开源地址 `https://github.com/enbandarj/CoroutineLite`，代码量小、优先考虑可读性，**适合学习不适合生产**）。
> 主线是一条**“把裸 ISR 一层层加成能用的框架”**的爬坡路线：
> 1. **5.1 `delay`** —— 用 `suspendCoroutine` + `ScheduledExecutorService` 把「阻塞式 sleep」变成「挂起后定时恢复」，先建立「挂起 ≠ 阻塞」的体感；
> 2. **5.2 协程的描述** —— 定义 `Job` 描述协程本体**，定义三态 `CoroutineState`（`Incomplete` / `Cancelling` / `Complete<T>`），并用 `AtomicReference` + **不可变递归列表 `DisposableList`** 解决「注册回调」与「状态流转」的**原子性**问题，落地到 `AbstractCoroutine<T>`（同时实现 `Job` 与 `Continuation<T>`，自己作为 `completion` 传入）；
> 3. **5.3 协程的创建** —— `launch`（无返回值）和 `async`（`Deferred<T>.await()` 有返回值），核心是 **`invokeOnCompletion` 回调机制** → `resumeWith` 通知 → `join`/`await` 的「回调转协程」；
> 4. **5.4 协程的调度** —— 通过 [[ContinuationInterceptor]] 拦截 Continuation 完成线程切换，实现线程池调度器、UI（Handler/Swing）调度器、默认调度器；
> 5. **5.5 协程的取消** —— `cancel()` 把状态流转为 `Cancelling` 并**通知**已注册的取消回调，引入 `CancellableContinuation` 让挂起点真正能响应取消（`CancellationException`）；
> 6. **5.6 协程的异常处理** —— `CoroutineExceptionHandler` 作为上下文元素，强调**取消异常必须区别对待**；
> 7. **5.7 协程的作用域** —— `CoroutineScope`、父子关系、顶级/协同/主从（`SupervisorJob`）作用域、**异常传播**方向、父协程**必须等待子协程完成**；
> 8. **5.8 小结**。
>
> **一句话记忆**：协程框架 = **「一个能存回调的状态机（`AbstractCoroutine`）」** + **「一个把 Continuation 换线程执行的拦截器（`Dispatcher`）」** + **「一棵能传播取消与异常的父子作用域树」**。

> [!tip] 本章定位与复习建议
> - 本章的价值在于：**看完之后官方框架里每一个类名（`Job` / `Deferred` / `Dispatcher` / `CancellableContinuation` / `CoroutineScope`）都不再是黑魔法**，而是「我当时也会这么写」。
> - 复习顺序建议：先把 **图 5-2 状态流转** 默画出来 → 再默推 `launch` 到 `await` 的调用链 → 最后攻调度器（`interceptContinuation`）与作用域（异常传播方向）。
> - 本章所有代码都是**可选 excerpt**，建议配合 `CoroutineLite` 源码一次跑通，尤其注意 `resumeWith` 只能被**有效调用一次**（重复流转会抛 `IllegalStateException("Already completed!")`）。
> - 本书语料为扫描 PDF 抽取，存在 OCR 丢字（如 `Kotlin` 被抽成 `Katlin` / `Ko山n`，箭头被抽成 `➔`，形参 `block` 被抽成 `叭ock`）。代码块已按语义**还原 OCR 乱码**并在必要处标注，**未做任何逻辑性脑补**。

---

## 本章结构概览

| 编号 | 小节 | 起始页 | 一句话要点 |
|---|---|---|---|
| 5.1 | 开胃菜：实现一个 `delay` 函数 | p85（本篇自 p87 起） | `delay` = 挂起 + 定时 `resume`，不阻塞线程 |
| 5.2 | 协程的描述 | p87 | 必须有类型 `Job` 才能管理协程 |
| 5.2.1 | 协程的描述类 | p88 | `Job` 接口 vs `Thread` 对照 |
| 5.2.2 | 协程的状态 | p89 | `Incomplete` / `Cancelling` / `Complete<T>` |
| 5.2.3 | 支持回调的状态 | p90 | `AtomicReference` + 不可变递归列表 |
| 5.2.4 | 协程的初步实现 | p93 | `AbstractCoroutine<T> : Job, Continuation<T>` |
| 5.3 | 协程的创建 | p94 | `launch` / `async` 两个构造器 |
| 5.3.1 | 无返回值的 `launch` | p94 | `block.startCoroutine(completion, completion)` |
| 5.3.2 | 实现 `invokeOnCompletion` | p95 | 注册回调即「复制状态」 |
| 5.3.3 | 实现 `join` | p99 | 回调转协程，`suspendCoroutine` |
| 5.3.4 | 有返回值的 `async` | p100 | `Deferred<T>` + `await()` 携带结果/异常 |
| 5.4 | 协程的调度 | p92（原文在语料中缺失） | 拦截器 = 线程切换开关 |
| 5.4.1 | 协程的执行调度 | p92（缺失） | 语料缺失，标题据本书目录补记 |
| 5.4.2 | 调度的位置 | p93（缺失） | 语料缺失，标题据本书目录补记 |
| 5.4.3 | 调度器的设计 | p93（缺失） | 语料缺失，标题据本书目录补记 |
| 5.4.4 | 基于线程池的调度器 | p102 | `DefaultDispatcher`，线程数 = CPU 核数 + 1 |
| 5.4.5 | 基于 UI 事件循环的调度器 | p104 | `Handler.post` / `SwingUtilities.invokeLater` |
| 5.4.6 | 为协程添加默认调度器 | p105 | `newCoroutineContext` + `CoroutineName` |
| 5.5 | 协程的取消 | p106 | 取消是**协作式**的，要靠挂起点响应 |
| 5.5.1 | 完善协程的取消逻辑 | p106 | `cancel()` / `invokeOnCancel` |
| 5.5.2 | 支持取消的挂起函数 | p108 | 自己写的挂起函数默认不支持取消 |
| 5.5.3 | `CancellableContinuation` 的实现 | p111 | `invokeOnCancellation` 注册取消回调 |
| 5.5.4 | 改造挂起函数 | p114 | 让所有挂起函数响应取消 |
| 5.6 | 协程的异常处理 | p117 | `try...catch` + 全局异常处理器 |
| 5.6.1 | 定义异常处理器 | p118 | `CoroutineExceptionHandler` |
| 5.6.2 | 处理协程的未捕获异常 | p119 | `handleJobException`，返回 true 表示已处理 |
| 5.6.3 | 区别对待取消异常 | p119 | `CancellationException` 不算未捕获异常 |
| 5.6.4 | 异常处理器的运用 | p121 | 放进协程上下文即可 |
| 5.7 | 协程的作用域 | p121 | 结构化并发的雏形 |
| 5.7.1 | 作用域的概念 | p121 | 域 = 约束 + 额外能力 |
| 5.7.2 | 作用域的声明 | p122 | `CoroutineScope` 接口 |
| 5.7.3 | 建立父子关系 | p124 | 父取消 → 子取消 |
| 5.7.4 | 顶级作用域 | p124 | 打破「鸡生蛋」困局 |
| 5.7.5 | 协同作用域 | p125 | 默认作用域，子异常「连坐」父 |
| 5.7.6 | `suspend fun main` 的作用域 | p127 | main 里直接 `noScope` 会怎样 |
| 5.7.7 | 实现异常的传播 | p128 | 子协程异常向上抛给父 Job |
| 5.7.8 | 主从作用域 | p129 | `SupervisorJob` 式，隔离子异常 |
| 5.7.9 | 完整的异常处理流程 | p129 | 图 5-12 全流程 |
| 5.7.10 | 父协程等待子协程完成 | p130 | 父未完成前不能进入 `Complete` |
| 5.8 | 本章小结 | p131 | 一套相对完善的复合协程实现 |

---

## 5.1 开胃菜：实现一个 delay 函数（p85）

> [!note] 核心考点：`delay` 要满足的两条性质
> 用线程时想延迟执行就调 `Thread.sleep`，它**阻塞当前线程**；协程里也能这么干（代码终究跑在内核线程上），但**不好**——明知协程能挂起却去阻塞线程，等于浪费资源。所以 `delay` 的实现原则只有两条：
> 1. **不需要阻塞线程**；
> 2. **是个挂起函数**，指定时间之后能恢复执行即可。

> [!info] 前情提要（不属于本篇语料）
> 本章开头（约 p84）交代了动机：第 4 章用标准库基础设施仿写过其他语言的复合协程 API；而业务开发通常直接用官方框架 `kotlinx.coroutines`（`https://github.com/Kotlin/kotlinx.coroutines`），它**庞大复杂、容易劝退**。为了让读者「胸有成竹」，本章暂且抛开它，按照官方设计文档（`https://github.com/Kotlin/KEEP/blob/master/proposals/coroutines.md`）的思路，自己实现一个**轻量级版本 `CoroutineLite`**。

### 5.1.1 delay 的四步演进（p85-87）

| 步骤 | 代码清单 | 做法 | 得到什么 |
|---|---|---|---|
| ① 先给声明 | 5-1 | `suspend fun delay(time, unit)`，`time <= 0` 直接 `return` | 明确了「挂起函数 + 时间单位」的签名 |
| ② 制造挂起 | 5-2 | 用 `suspendCoroutine<Unit> { }` 包住 | 挂起点有了，但**还没人可以恢复它** |
| ③ 找定时执行者 | 5-3 | `Executors.newScheduledThreadPool(1)` + 自定义 `ThreadFactory`（线程名 `"Scheduler"`，`isDaemon = true`） | JVM 上的延时回调机制 |
| ④ 到点 `resume` | 5-4 | `executor.schedule({ continuation.resume(Unit) }, time, unit)` | 延时结束后恢复协程 |

代码块按原文粘贴（OCR 乱码已按语义还原）：

```kotlin
// 代码清单 5-1 delay 函数的声明
suspend fun delay(time: Long, unit: TimeUnit = TimeUnit.MILLISECONDS) {
    if (time <= 0) {
        return  // time 不大于 0 表示无须延迟
    }
    ...
}

// 代码清单 5-2 delay 函数的挂起逻辑
suspend fun delay(time: Long, unit: TimeUnit = TimeUnit.MILLISECONDS) {
    suspendCoroutine<Unit> { continuation ->
        ...
    }
}

// 代码清单 5-3 用于执行延时任务的工具
private val executor = Executors.newScheduledThreadPool(1) { runnable ->
    Thread(runnable, "Scheduler").apply { isDaemon = true }
}

// 代码清单 5-4 delay 函数的挂起逻辑的实现
suspendCoroutine<Unit> { continuation ->
    executor.schedule({ continuation.resume(Unit) }, time, unit)
}
```

> [!warning] 易错点：`delay` 结束后恢复在**哪个线程**？
> `executor.schedule` 的回调一定运行在 **那个 `"Scheduler"` 后台线程**上，`continuation.resume` 没有做任何线程切换，所以**恢复后的代码就在 `Scheduler` 线程跑**。这一点在 5.4 引入调度器后会被改写（那时才由调度器决定线程），也是后面「不设置调度器时 `println(1)` 与 `println(2)` 不在同一线程」的根本原因。

### 5.1.2 为什么后台线程被阻塞反而是对的？（p87）

熟悉 `ScheduledExecutorService` 的人会问：它等延时事件时**也阻塞了后台线程**，这不还是浪费吗？书里给了两个理由：

| # | 理由 | 解释 |
|---|---|---|
| 1 | **某些线程地位特殊，不能被阻塞** | 例如 UI 平台的 UI 线程、`Vert.x` 这种事件循环所在的线程。**把阻塞挪到后台线程是有意义的** |
| 2 | **后台一个线程可以承载非常多的延时任务** | 10 个协程调用 `delay`，**只需阻塞一个后台线程**就能实现这 10 个协程的延时执行 → 整体上**提升了线程资源利用率** |

> [!info] 建议复习原书图表：第 87 页 - 图 5-1 delay 的执行流程
> 核心结论：**多个协程（Co-1 / Co-2 / Co-3 …）各自在不同时刻延时不同时长（1s/2s/3s…），但它们的 `delay` 全部由一个后台 Blocking 线程统一 Triggering**——即「N 个协程的延时」被复用到「1 个后台线程的阻塞」上，这就是 `delay` 提升线程利用率的直观证据。

> [!info] 跨平台补充
> Kotlin 协程同时支持其他平台：在 **JavaScript** 上，`delay` 是通过 `setTimeout` 来实现的（同一套 `suspendCoroutine` 模式，换个平台定时器而已）。

---

## 5.2 协程的描述（p87）

> [!abstract] 本节主线
> `startCoroutine` / `createCoroutine` 这组原始 API **不适合直接在业务代码里用**。要降低「创建成本」就用构造器 Builder（像 `async {}` 那样的函数）；要降低「管理成本」就必须**引入一个新类型来描述协程本身**。官方把这件事留给了框架（好处是可自由封装，坏处是初学者懵），本章照官方做法把它命名为 **`Job`**。

### 5.2.1 协程的描述类（p88）

先看标准库创建/启动协程的 API，由此分析「一个协程由哪些部分组成」：

```kotlin
fun <T> (suspend () -> T).createCoroutine(completion: Continuation<T>): Continuation<Unit>
fun <R, T> (suspend R.() -> T).createCoroutine(receiver: R, completion: Continuation<T>): Continuation<Unit>
fun <T> (suspend () -> T).startCoroutine(completion: Continuation<T>)
fun <R, T> (suspend R.() -> T).startCoroutine(receiver: R, completion: Continuation<T>)
```

拆解表：

| 组成部分 | 说明 |
|---|---|
| `receiver`（有无之差） | 两组 API 唯一的差异；**Receiver 通常用于约束和扩展协程体**（第 4 章复合协程实现模式已用到） |
| 协程体 | 那个 `suspend () -> T` |
| `completion` | 协程**完成后的回调**（`Continuation<T>`） |

> [!note] 关键对比：`Job` ≈ `Thread`
> **thread 之所以好理解，是因为 Java 明确给出了线程的类型 `Thread`**，再加上多年操作系统内核线程设计的沉淀，很少有人分辨不清线程。协程缺的就是这样「一个描述自身的类型」，于是有了 `Job`，它的 API 设计与 `Thread` **殊途同归**。

`Job` 的声明如**代码清单 5-5** 所示：

```kotlin
interface Job : CoroutineContext.Element {
    companion object Key : CoroutineContext.Key<Job>
    override val key: CoroutineContext.Key<*> get() = Job
    val isActive: Boolean
    fun invokeOnCancel(onCancel: OnCancel): Disposable
    fun invokeOnCompletion(onComplete: OnComplete): Disposable
    fun cancel()
    fun remove(disposable: Disposable)
    suspend fun join()
}
```

| `Job` 成员 | 对照 `Thread` | 语义 |
|---|---|---|
| `join()` | `Thread.join()` | **挂起**等待协程完成（注意：线程的 join 是**阻塞线程**） |
| `cancel()` | `Thread.interrupt()` | 取消协程 |
| `isActive` | `Thread.isAlive()` | 查询协程是否仍在执行 |
| `key` | — | 让 Job 能**作为 `CoroutineContext.Element` 存入协程上下文**，拿到上下文就能拿到 Job 实例 |
| `invokeOnCancel` | — | 注册**取消时**触发的回调 |
| `invokeOnCompletion` | — | 注册**完成时**触发的回调 |
| `remove` | — | 移除回调 |

> [!warning] `CoroutineLite` 与官方框架的一处差异
> 官方框架的 `Job` 里还有 **`start` 函数**：启动模式为 `Lazy` 时协程创建后**不会立即执行**，要调用 `start` / `join` 才触发。`CoroutineLite` **暂时没有引入启动模式**，因此没有设计 `start`。

### 5.2.2 协程的状态（p89）

状态定义如**代码清单 5-6** 所示：

```kotlin
sealed class CoroutineState {
    class Incomplete : CoroutineState()
    class Cancelling : CoroutineState()
    class Complete<T>(val value: T? = null, val exception: Throwable? = null) : CoroutineState()
}
```

| 状态 | 何时进入 | 含义 |
|---|---|---|
| `Incomplete` | **协程启动后立即进入** | 直到完成或者被取消为止 |
| `Cancelling` | 执行中被 `cancel()` 取消 | **要等待协程体内部的挂起函数调用响应取消**；响应成功后抛 `CancellationException` 完成取消，否则正常执行完成。**两种情况都会调用完成回调的恢复调用把状态流转到 `Complete`，只是结果不同**（详见 5.5） |
| `Complete` | 协程执行完成 | 包括**正常返回**和**异常结束**两种情况 |

> [!info] 建议复习原书图表：第 90 页 - 图 5-2 协程的状态流转
> 核心结论：状态机只有三条主干边——`Created →Incomplete →(body end) Complete`、`Incomplete →(cancel) Cancelling`、`Cancelling →(body end / body cancelled) Complete`；**`Cancelling` 必须再走一次「完成回调」才能到达 `Complete`**，这解释了为什么取消是「协作式」而不是「立刻停」。

> [!warning] 为什么状态类用 `class` 而不是 `object`？
> 除 `Complete` 有成员外，`Incomplete` / `Cancelling` **自身都没有内部状态变化**，看上去声明成 `object` 更合适。但因为 `Job` 需要**添加取消回调、完成回调**，这些回调必须**挂在状态对象上**（见 5.2.3），所以必须声明为 `class`，以便为每个状态实例携带不同的回调列表。

### 5.2.3 支持回调的状态（p90）

**问题：回调注册与状态流转必须原子**。反例（图 5-3）：A 处调 `invokeOnCancel`，读到当前状态是 `Incomplete` 于是准备注册；**但在注册之前 B 处又调用了 `cancel`** —— A 处对此毫不知情 → 状态与回调不一致。

方案选型：

| 方案 | 评价 |
|---|---|
| 加锁 | 能保证原子性，但**开销大** |
| **原子类 `AtomicReference`** | **性能提升明显**，采用之（与第 4 章非对称 API 内部做法类似） |

**代码清单 5-7 状态转移的原子性**：

```kotlin
protected val state = AtomicReference<CoroutineState>()
override fun cancel() {
    val newState = state.updateAndGet { prev ->
        when (prev) {
            ... // 返回新状态
        }
    }
}
```

> [!note] `updateAndGet` 语义（复习重点）
> Lambda 里**读到当前状态并返回目标状态**；如果「读之后、写之前」状态被别的线程改了，**Lambda 会被重新调用**（CAS 重试）。因此 Lambda 必须是**无副作用、幂等**的。

存放已注册回调的容器也必须**并发安全**，书中给出的是一个**递归列表（不可变）**，如**代码清单 5-8**：

```kotlin
sealed class DisposableList {
    object Nil : DisposableList()
    class Cons(
        val head: Disposable,
        val tail: DisposableList
    ) : DisposableList()
}
```

好处：**具备不变性（immutable）**，每次增删都产生**新实例**，天然并发安全（见下方 `with` / `without`）。它的递归遍历如**代码清单 5-9**：

```kotlin
fun DisposableList.remove(disposable: Disposable): DisposableList {
    return when (this) {
        DisposableList.Nil -> this
        is DisposableList.Cons -> {
            if (head == disposable) {
                return tail
            } else {
                DisposableList.Cons(head, tail.remove(disposable))
            }
        }
    }
}

tailrec fun DisposableList.forEach(action: (Disposable) -> Unit): Unit = when (this) {
    DisposableList.Nil -> Unit
    is DisposableList.Cons -> {
        action(this.head)
        this.tail.forEach(action)
    }
}

inline fun <reified T : Disposable> DisposableList.loopOn(crossinline action: (T) -> Unit) = forEach {
    when (it) {
        is T -> action(it)
    }
}
```

> [!note] 三个工具函数的分工
> - `remove`：返回**移除指定元素后的新列表**（不是原地删除）；
> - `forEach`：`tailrec` 优化，避免深列表爆栈；
> - `loopOn<T>`：`reified` 内联，**按类型过滤**后回调——正是后面 `notifyCompletion` / `notifyCancellation` 区分「完成回调」与「取消回调」的手段。

接下来把列表挂到状态上，保证**状态流转时回调不丢失**，如**代码清单 5-10 持有回调的状态**：

```kotlin
sealed class CoroutineState {
    private var disposableList: DisposableList = DisposableList.Nil
    fun from(state: CoroutineState): CoroutineState {
        this.disposableList = state.disposableList
        return this
    }
    fun with(disposable: Disposable): CoroutineState {
        this.disposableList = DisposableList.Cons(disposable, this.disposableList)
        return this
    }
    fun without(disposable: Disposable): CoroutineState {
        this.disposableList = this.disposableList.remove(disposable)
        return this
    }
    fun clear() {
        this.disposableList = DisposableList.Nil
    }
}
```

> [!warning] 使用约定（易错）
> - 创建新状态时用 **`from(prev)` 继承上一个状态的全部回调**；
> - 要添加 / 移除回调，**必须构造新的状态实例**（`with` / `without`），不是在旧状态上改；
> - `loopOn<T>` 靠**类型**筛选回调，所以完成回调与取消回调要用**不同的 Disposable 类型**（后面分别是 `CompletionHandlerDisposable` 和 `CancellationHandlerDisposable`）。

### 5.2.4 协程的初步实现（p93）

状态定义好了，接下来给状态机输入事件。为 `Job` 定义一个抽象子类 `AbstractCoroutine<T>`，如**代码清单 5-11 协程的实现类**：

```kotlin
abstract class AbstractCoroutine<T>(context: CoroutineContext) : Job, Continuation<T> {
    protected val state = AtomicReference<CoroutineState>()

    override val context: CoroutineContext

    init {
        state.set(CoroutineState.Incomplete())
        this.context = context + this
    }

    val isCompleted
        get() = state.get() is CoroutineState.Complete<*>

    override val isActive: Boolean
        get() = when (state.get()) {
            is CoroutineState.Complete<*>,
            is CoroutineState.Cancelling -> false
            else -> true
        }
}
```

> [!note] 三个必须记住的设计点
> 1. **`AbstractCoroutine` 同时实现了 `Continuation<T>`**（图 5-4）—— 它就是启动时传给协程体的那个 **`completion`**，这样协程一完成就会回调它的 `resumeWith`，等于「自己监听自己」；
> 2. 构造时状态被设为 **`Incomplete`**；
> 3. `this.context = context + this` —— **把自己（作为 Job 这个 context element）塞进协程上下文**，于是协程体内部及其他逻辑只要拿到上下文就能取出 Job（`context[Job]`）。

> [!info] 建议复习原书图表：第 94 页 - 图 5-4 协程的实现类
> 核心结论：该图用一个类图说明 **`AbstractCoroutine<T>` 是 `Job` 与 `Continuation<T>` 的双实现**——这正是一切后续能力的支点：对外它是可被 `join` / `cancel` 的 Job，对内它是承接协程体返回值的 completion。

> [!note] `isActive` 判定规则（背下来）
> `Complete` 或 `Cancelling` → **`false`**；其余（即 `Incomplete`）→ **`true`**。注意 `Cancelling` 虽然协程体还没停，但**已经不算 Active** 了。

> [!tip] 过渡到 5.3
> `Job` 接口里的函数在 `AbstractCoroutine` 中先一律用 **`TODO()` 占位**，随后的 5.3 / 5.5 / 5.7 几节逐个补完（`invokeOnCompletion` → `join` → `await` → `cancel` → 异常 → 作用域）。这种「先摆骨架再填肉」的写法本身也值得复习时照着推一遍。

---

## 5.3 协程的创建（p94）

> [!abstract] 本节主线
> 已经知道协程该具备哪些能力（Job），接下来给「创建」这件事做封装：**按返回值有无分成两条路**——返回值是 `Unit` 用 `launch`，有返回值用 `async` + `Deferred<T>`。贯穿两者的是 `invokeOnCompletion` 这套**完成回调机制**。

### 5.3.1 无返回值的 launch（p94）

协程返回值是 `Unit` 就叫它「无返回值」。用法如**代码清单 5-12**：

```kotlin
// 代码清单 5-12 创建协程
launch {
    println(1)
    delay(1000)
    println(2)
}
```

实现只有三步，**代码清单 5-13**：

```kotlin
// 代码清单 5-13 launch 函数的实现
fun launch(
    context: CoroutineContext = EmptyCoroutineContext,
    block: suspend () -> Unit
): Job {
    val completion = StandaloneCoroutine(context)
    block.startCoroutine(completion, completion)
    return completion
}
```

> [!warning] 原文疑点（显式标注，不代为圆过去）
> 5.3.1 的 `launch` 里协程体写作 **`block: suspend () -> Unit`**（无 Receiver），但调用却写作 **`block.startCoroutine(completion, completion)`**（两个实参）。按标准库签名，无 Receiver 版本的 `startCoroutine` 只有 **一个** `completion` 参数；**两个参数是有 Receiver 版本** `(suspend R.() -> T).startCoroutine(receiver, completion)` 的用法。
> 结合 5.7.2（协程体改为 `suspend CoroutineScope.() -> Unit`、`AbstractCoroutine` 实现 `CoroutineScope`）来看，**此处第一个 `completion` 应理解为 receiver、第二个是完成回调**——即 5.3.1 的写法更像是把 5.7.2 的最终形态提前展示（或版本演进导致的笔误）。**此处保留原文写法并标注疑点，不做改动。**
> 无论哪种写法，核心不变：**协程的 both-in-one 对象（既是句柄又是 completion）都由 `StandaloneCoroutine` / `DeferredCoroutine` 充当**。

对应的实现类目前是空实现，**代码清单 5-14**：

```kotlin
// 代码清单 5-14 launch 函数对应的协程的实现类
class StandaloneCoroutine(context: CoroutineContext)
    : AbstractCoroutine<Unit>(context)
```

### 5.3.2 实现 invokeOnCompletion（p95）

想知道协程什么时候结束，要做两件事：
1. **把回调注册进协程**，并且支持**移除**；
2. **在协程完成时通知这些回调**。

先看类型：`typealias OnComplete = () -> Unit`。

> [!question] 为什么 `OnComplete` 不携带结果/异常？
> 因为**结果和异常有更好的获取渠道**（`await` 直接拿值、异常处理器拿异常），所以对外暴露的完成回调**只管通知「完了」**。但**协程内部仍需知道结果**，于是内部另定义了一个 **`doOnCompleted(block: (Result<T>) -> Unit)`** 来注册「带结果的回调」。

**代码清单 5-15 完成回调的注册**：

```kotlin
override fun invokeOnCompletion(onComplete: OnComplete): Disposable {
    return doOnCompleted { _ ->
        onComplete()
    }
}

protected fun doOnCompleted(block: (Result<T>) -> Unit): Disposable {
    val disposable = CompletionHandlerDisposable(this, block)
    val newState = state.updateAndGet { prev ->
        when (prev) {
            is CoroutineState.Incomplete -> {
                CoroutineState.Incomplete().from(prev).with(disposable)
            }
            is CoroutineState.Cancelling -> {
                CoroutineState.Cancelling().from(prev).with(disposable)
            }
            is CoroutineState.Complete<*> -> prev
        }
    }
    (newState as? CoroutineState.Complete<T>)?.let {
        block(
            when {
                it.value !== null -> Result.success(it.value)
                it.exception !== null -> Result.failure(it.exception)
                else -> throw IllegalStateException("Won't happen.")
            }
        )
    }
    return disposable
}
```

> [!note] 注册回调的三步套路（务必能复述）
> 1. 构造一个 **`CompletionHandlerDisposable`**（它有个 `dispose` 用于移除回调）；
> 2. **复制状态**：`Incomplete` / `Cancelling` 都 → **`新实例().from(prev).with(disposable)`**（不在原对象上改，规避并发问题）；已经是 `Complete` → **保持 `prev` 不变**；
> 3. 拿到最终状态后**检查**：如果已是 `Complete`，说明新回调没地方挂了 → **立即补调一次该回调**（否则调用者永远收不到通知）。

> [!info] 建议复习原书图表：第 97 页 - 图 5-5 注册完成回调时的状态流转
> 核心结论：`Incomplete_Prev + onComplete → Incomplete_Next`（**旧实例被丢弃**）、`Cancelling_Prev + onComplete → Cancelling_Next`，而 `Complete` 分支**不产生新实例**、直接 `notify onComplete`。即：**除 `Complete` 外的两种状态都靠「构造新对象」保证并发安全**。

> [!warning] `state.updateAndGet` 的重入不影响正确性
> 它的 Lambda 在并发冲突时会**重复执行几次**，但因为**每次都基于当前 `prev` 构造新状态、从不修改 `prev`**，所以重复执行是无害的。这是「不可变状态 + CAS」组合的精髓。

移除回调只要调 `dispose`。**代码清单 5-16 完成回调的控制对象**：

```kotlin
class CompletionHandlerDisposable<T>(
    val job: Job,
    val onComplete: (Result<T>) -> Unit
) : Disposable {
    override fun dispose() {
        job.remove(this)
    }
}
```

于是关键点落在 `Job.remove`，**代码清单 5-17**：

```kotlin
// [AbstractCoroutine.kt] Job 的 remove 实现
override fun remove(disposable: Disposable) {
    state.updateAndGet { prev ->
        when (prev) {
            is CoroutineState.Incomplete -> {
                CoroutineState.Incomplete().from(prev).without(disposable)
            }
            is CoroutineState.Cancelling -> {
                CoroutineState.Cancelling().from(prev).without(disposable)
            }
            is CoroutineState.Complete<*> -> {
                prev
            }
        }
    }
}
```

> [!info] 建议复习原书图表：第 98 页 - 图 5-6 移除完成回调时的状态流转
> 核心结论：与图 5-5 **完全相反**——`Incomplete_Prev - onComplete → Incomplete_Next`、`Cancelling_Prev - onComplete → Cancelling_Next`，而 `Complete` 分支标注 **Nothing to do**（已完成的状态里回调已通知过了，无需处理）。

最后是「完成事件的通知」。既然 `AbstractCoroutine` 就是协程的 completion，那**协程一结束就会回调它的 `resumeWith`**。**代码清单 5-18 协程的完成状态流转**：

```kotlin
override fun resumeWith(result: Result<T>) {
    val newState = state.updateAndGet { prevState ->
        when (prevState) {
            is CoroutineState.Cancelling,
            is CoroutineState.Incomplete -> {
                CoroutineState.Complete(result.getOrNull(), result.exceptionOrNull())
                    .from(prevState)
            }
            is CoroutineState.Complete<*> -> {
                throw IllegalStateException("Already completed!")
            }
        }
    }
    newState.notifyCompletion(result)
    newState.clear()
}
```

通知逻辑，**代码清单 5-19**：

```kotlin
// [CoroutineState.kt] 通知协程完成的回调
fun <T> notifyCompletion(result: Result<T>) {
    this.disposableList.loopOn<CompletionHandlerDisposable<T>> {
        it.onComplete(result)
    }
}
```

> [!warning] 易错点：重复完成会炸
> 从 `Complete` 再流转到 `Complete` 会**直接抛 `IllegalStateException("Already completed!")`**。这意味着 `resumeWith` **只能被有效调用一次**——自己写 `suspendCoroutine` 时 resume 两次会在这里暴露。调用完 `notifyCompletion` 后紧接 `newState.clear()`，把回调列表清空（回调已一次性通知完毕）。

> [!note] 为什么允许 `Cancelling → Complete`？
> 因为**协程被取消后并不会立即停止执行**，要等内部的挂起点响应，所以从 `Cancelling` 走到 `Complete` 是合法的（只是结果可能带 `CancellationException`）。详见 5.5 节。

### 5.3.3 实现 join（p99）

`join` 是挂起函数，等待协程执行有**两种情况**：

| 情况 | 行为 |
|---|---|
| 被等待的协程**已完成** | `join` **不挂起**，立即返回 |
| 被等待的协程**尚未完成** | `join` **立即挂起**，直到协程完成 |

既然已经支持了「注册完成回调」，那这本质上就是一个**回调转协程**的例子，**代码清单 5-20**：

```kotlin
override suspend fun join() {
    when (state.get()) {
        is CoroutineState.Incomplete,
        is CoroutineState.Cancelling -> return joinSuspend()
        is CoroutineState.Complete<*> -> return
    }
}

private suspend fun joinSuspend() = suspendCoroutine<Unit> { continuation ->
    doOnCompleted { result ->
        continuation.resume(Unit)
    }
}
```

> [!note] `join` 与 `delay` 是一模一样的套路
> **未完成 → `suspendCoroutine` 挂起 → 在回调里 `resume`**；已完成 → 直接走 return 分支不做任何挂起。

> [!warning] 书上埋的第 3 种情况
> 实际上 `join` 本身也是挂起函数，**必须在另一个协程里调用**。如果**它所在的那个协程**（注意不是被等待的协程）被取消，`join` 就需要**立即抛出 `CancellationException` 来响应取消**。这一版还没实现，将在 **5.5 节**继续完善。

### 5.3.4 有返回值的 async（p100）

很多时候我们想拿返回值，于是基于 `Job` 再定义一个接口 `Deferred`，**代码清单 5-21**：

```kotlin
interface Deferred<T> : Job {
    suspend fun await(): T
}
```

`await()` 的语义：

| 情形 | 行为 |
|---|---|
| 协程**已执行完成**（正常） | **立即返回**协程的结果 |
| 协程**已异常结束** | **抛出该异常** |
| 协程**尚未完成** | **挂起**直到协程执行完成（与 `join` 类似） |

实现类 `DeferredCoroutine`，**代码清单 5-22**：

```kotlin
class DeferredCoroutine<T>(context: CoroutineContext)
    : AbstractCoroutine<T>(context), Deferred<T> {
    override suspend fun await(): T {
        val currentState = state.get()
        return when (currentState) {
            is CoroutineState.Incomplete,
            is CoroutineState.Cancelling ->
                awaitSuspend()
            is CoroutineState.Complete<*> -> {
                currentState.exception?.let { throw it }
                currentState.value as T
            }
        }
    }

    private suspend fun awaitSuspend() = suspendCoroutine<T> { continuation ->
        doOnCompleted { result ->
            continuation.resumeWith(result)
        }
    }
}
```

> [!note] `await` vs `join` 的唯一差异
> 思路完全一致，差别在**对结果的处理**：`join` 无论结果一律 `resume(Unit)`；`await` 是 **`continuation.resumeWith(result)`** —— 把 `Result<T>` 原样传回去，由挂起点决定恢复还是抛出异常。

`async` 函数，**代码清单 5-23**：

```kotlin
fun <T> async(
    context: CoroutineContext = EmptyCoroutineContext,
    block: suspend () -> T
): Deferred<T> {
    val completion = DeferredCoroutine<T>(context)
    block.startCoroutine(completion, completion)
    return completion
}
```

用例，**代码清单 5-24 async/await 的应用**：

```kotlin
suspend fun getValue(): String {
    delay(1000L)   // delay 1000ms 模拟结果的延时返回
    return "HelloWorld"
}

suspend fun main() {
    val deferred = async {
        getValue()
    }
    val result = deferred.await()
    println(result)
}
```

> [!tip] 对比记忆：`launch` vs `async`
> | | 返回值 | 完成类 | 拿结果方式 |
> |---|---|---|---|
> | `launch` | `Job` | `StandaloneCoroutine`（`AbstractCoroutine<Unit>`） | 无（只能 `join` 等待） |
> | `async` | `Deferred<T>` | `DeferredCoroutine<T>` | `await(): T`，异常会在此抛出 |

> [!note] 小结：一条完整的调用链（复习时闭眼推一遍）
> `launch/async` → `newCoroutineContext`（5.4.6 才有） → `StandaloneCoroutine/DeferredCoroutine`（构造时 `state = Incomplete`，自己入 context） → `block.startCoroutine(completion)` → 协程体执行 → 遇到 `delay` 挂起 → 定时器 `resume` → 协程体结束 → **`completion.resumeWith(result)`** → `state: Incomplete → Complete` → `notifyCompletion` → 通知此前注册的 `join`/`await` 的挂起点 → 它们 `resume`，调用方继续。

---

## 5.4 协程的调度（p92）

> [!warning] 语料缺失标注（重要）
> 本书**排印页码 p92-p93 整段在本篇语料中缺失**（语料在 p101 结束后直接跳到了 p102 的「代码清单 5-26」）。因此 **`5.4` 节导语、`5.4.1 协程的执行调度`、`5.4.2 调度的位置`、`5.4.3 调度器的设计` 的正文以及**代码清单 5-25** 均不可得**。
> 下表中的小节编号/标题按本书目录（以及本作业派单给出的范围）列出，**内容一律不脑补**，仅在下方可确认处给出能从后文反推的结论，其余标注「原文此处缺失」。

| 小节 | 标题 | 语料情况 |
|---|---|---|
| 5.4.1 | 协程的执行调度 | 原文此处缺失 |
| 5.4.2 | 调度的位置 | 原文此处缺失 |
| 5.4.3 | 调度器的设计 | 原文此处缺失（但其产物**代码清单 5-26 拦截器**在 p102 可见，见 5.4.4 前引） |

> [!abstract] 本节主线（可由后续小节反推的部分）
> 调度的本质只有一句话：**在 Continuation 的 `resumeWith` 之前插一手，把「真正要执行的逻辑」丢到别的线程去跑**。承担这手插入职责的就是 **`ContinuationInterceptor`** —— 它是 `CoroutineContext.Element`，实现 `interceptContinuation`，返回一个代持原始 Continuation 的包装对象。

### 5.4.1 协程的执行调度（p92）

> [!warning] 原文此处缺失
> 本小节正文（含可能的调度时机示意图）在语料中缺失，**不做补写**。可确认的相关结论散见于 5.4.6：调度器的位置是**协程上下文 `CoroutineContext`**，判定依据是 `combined[ContinuationInterceptor] == null`。

### 5.4.2 调度的位置（p93）

> [!warning] 原文此处缺失
> 本小节正文在语料中缺失，**不做补写**。从 5.4.6 的 `newCoroutineContext` 可确认：调度**只在协程创建时统一装配一次**（若上下文中没有 `ContinuationInterceptor` 则补一个默认调度器），不是每次恢复都重新决定。

### 5.4.3 调度器的设计（p93）

> [!warning] 原文此处缺失
> 本小节正文与**代码清单 5-25**（推测为 `Dispatcher` 接口声明，依据 5.4.4/5.4.5 中 `override fun dispatch(block: () -> Unit)` 的写法反推）在语料中缺失，**接口签名不做臆断**。p102 起可见的实现（代码清单 5-26）如下 —— 这是 5.4 节唯一完整保留下来的设计产物。

```kotlin
// 代码清单 5-26 使用拦截器实现调度
open class DispatcherContext(private val dispatcher: Dispatcher)
    : AbstractCoroutineContextElement(ContinuationInterceptor), ContinuationInterceptor {
    override fun <T> interceptContinuation(continuation: Continuation<T>): Continuation<T>
        = DispatchedContinuation(continuation, dispatcher)

    private class DispatchedContinuation<T>(
        val delegate: Continuation<T>,
        val dispatcher: Dispatcher
    ) : Continuation<T> {
        override val context = delegate.context
        override fun resumeWith(result: Result<T>) {
            dispatcher.dispatch {
                delegate.resumeWith(result)
            }
        }
    }
}
```

> [!note] 关键结论：`DispatcherContext` 三层结构（务必理解透彻）
> 1. `DispatcherContext` **本身是协程上下文元素**（继承 `AbstractCoroutineContextElement`，key 为 `ContinuationInterceptor`）；
> 2. 它的 `interceptContinuation` 把传入的 Continuation **包成 `DispatchedContinuation`** 返回 —— 这就是「拦截」的字面意思；
> 3. `DispatchedContinuation.resumeWith` **不直接调用** `delegate.resumeWith`，而是交给 **`dispatcher.dispatch { ... }`** 执行。
>
> 因此「调度的具体过程」= **在 delegate（真正协程恢复时要执行的逻辑）的恢复调用之前，通过 dispatch 把它挪到指定调度器上**。

> [!info] 建议复习原书图表（图号语料未标注，位于 p92-p93 区间）
> 核心结论：调度器不是「协程内部的第 N 个组件」，而是**挂靠在协程上下文上的拦截器**；一旦上下文里有 `ContinuationInterceptor`，标准库在每次恢复时都会自动经过 `interceptContinuation`，这让「切换线程」对协程体完全透明。

### 5.4.4 基于线程池的调度器（p102）

> [!abstract] 主线
> Java 平台上最常见的调度方式就是「切到某些线程上执行」，官方框架的**默认调度器**也正是这样实现的。这里给一个基于线程池的最简实现，**代码清单 5-27 基于线程池的调度器实现**：

```kotlin
object DefaultDispatcher : Dispatcher {
    private val threadGroup = ThreadGroup("DefaultDispatcher")
    private val threadIndex = AtomicInteger(0)
    private val executor = Executors.newFixedThreadPool(
        Runtime.getRuntime().availableProcessors() + 1
    ) { runnable ->
        Thread(threadGroup, runnable,
            "${threadGroup.name}-worker-${threadIndex.getAndIncrement()}"
        ).apply { isDaemon = true }
    }

    override fun dispatch(block: () -> Unit) {
        executor.submit(block)
    }
}
```

> [!note] 两个必须答得出的设计细节
> 1. **线程数 = CPU 核数 + 1**（`availableProcessors() + 1`）。取值取决于线程池用途：这里的默认调度器服务于 **CPU 密集型**程序，**线程数不宜过多**（避免无意义的上下文切换）。这一点与**官方框架的默认调度器作用相同**。
> 2. **通过 `ThreadFactory` 把线程设成守护线程（Daemon Thread / 幽灵线程）**。JVM 里只剩守护线程时会直接退出 —— 目的是**让调度器后台空载时不阻碍虚拟机退出**。

**代码清单 5-28 默认调度器**（用 `Dispatchers` 持有实例）：

```kotlin
object Dispatchers {
    val Default by lazy {
        DispatcherContext(DefaultDispatcher)
    }
}
```

装上调度器后的用法，**代码清单 5-29 使用默认调度器**：

```kotlin
launch(Dispatchers.Default) {
    println(1)
    delay(1000)
    println(2)
}
```

> [!note] 有无调度器的线程差异（高频面试/自测点）
> - **设置了 `Dispatchers.Default`**：`println(1)` 和 `println(2)` **都运行在 Default 调度器对应的线程上**（`delay` 恢复时经过拦截器又被派回线程池）。
> - **不设置调度器**：`println(1)` 运行在 **`launch` 调用所在的线程**（启动协程时的线程），而 `println(2)` 运行在 **`delay` 内部挂起 1000ms 后恢复执行时所在的那个线程**（即前面 5.1 里那个 `"Scheduler"` 后台线程）。
>
> 原因：没有任何拦截器时，恢复调用走的是 delay 自己 executor 的 `resume`，**没有被任何东西接管**。

### 5.4.5 基于 UI 事件循环的调度器（p104）

> [!abstract] 主线
> UI 开发者最关心「怎么把协程切回主线程」。从调度器接口看这一点**并不难** —— 只要有一个「把一段程序 post 到 UI 线程」的机制就行。

Android 版，**代码清单 5-30**：

```kotlin
object AndroidDispatcher : Dispatcher {
    private val handler = Handler(Looper.getMainLooper())
    override fun dispatch(block: () -> Unit) {
        handler.post(block)
    }
}
```

Swing 版，**代码清单 5-31**：

```kotlin
object SwingDispatcher : Dispatcher {
    override fun dispatch(block: () -> Unit) {
        SwingUtilities.invokeLater(block)
    }
}
```

统一挂到 `Dispatchers` 上，**代码清单 5-32 统一管理预置的调度器**：

```kotlin
object Dispatchers {
    val Android by lazy {
        DispatcherContext(AndroidDispatcher)
    }
    val Swing by lazy {
        DispatcherContext(SwingDispatcher)
    }
}
```

用法，**代码清单 5-33 使用 Android 调度器**：

```kotlin
launch(Dispatchers.Android) {
    println(1)
    delay(1000)
    println(2)
}
```

> [!note] 结论：在 Android 上运行清单 5-33，`println(1)` 和 `println(2)` **都会被调度到主线程上**（因为延时的恢复经由拦截器被 post 回 Looper）。
> **这也是第 7 章 Android 应用的基础**：UI 调度器统一由一个「把任务 post 到主线程 Looper」的方法实现。

> [!warning] 与官方框架对账
> 官方协程框架的 UI 调度器通过 **`Dispatchers.Main`** 获取，它会由框架**针对当前平台引入的 UI 组件初始化为对应的 UI 调度器**（参见 **6.1.3 节**）。`CoroutineLite` 里则直接叫 `Dispatchers.Android` / `Dispatchers.Swing`。

### 5.4.6 为协程添加默认调度器（p105）

目前协程创建时**默认没有任何调度器**。统一配置的地方叫 `newCoroutineContext`，**代码清单 5-34**：

```kotlin
fun newCoroutineContext(context: CoroutineContext): CoroutineContext {
    val combined = context +
            CoroutineName("@coroutine#${coroutineIndex.getAndIncrement()}")
    return if (combined !== Dispatchers.Default &&
        combined[ContinuationInterceptor] == null) {
        combined + Dispatchers.Default
    } else combined
}
```

> [!note] 判定逻辑（原文有一处 OCR 歧义，`!==` 处的符号被抽成乱码）
> 语义是：**如果调用者没有在协程上下文中主动配置调度器或拦截器**（`combined[ContinuationInterceptor] == null`），就补一个 `Dispatchers.Default`。这样 `launch` / `async` 的默认行为就有了统一调度。
> `launch` 只需改成：`val completion = StandaloneCoroutine(newCoroutineContext(context))`。

顺便给协程加个名字方便调试，**代码清单 5-35 协程名的实现**：

```kotlin
class CoroutineName(val name: String) : CoroutineContext.Element {
    companion object Key : CoroutineContext.Key<CoroutineName>
    override val key = Key

    override fun toString(): String {
        return name
    }
}
```

> [!note] 每次创建协程时 `coroutineIndex` 都会 +1，名字形如 `@coroutine#1`、`@coroutine#2`，后续调试时能**轻易分辨不同协程**（官方框架也是这套打印格式）。

---

## 5.5 协程的取消（p106）

> [!abstract] 主线
> 第 1 章就点过异步程序设计的两个关键问题：**取消响应**与**异常处理**。这一节先把取消做掉。核心论断：**协程的取消本质上也是协作式的（cooperative）**，这一点与**线程的中断**别无二致 —— 即
> 1. **自身状态需要被置为取消**（`cancel()` 把 `Incomplete` 流转为 `Cancelling`）；
> 2. **协程体的执行逻辑必须能够检查状态变化来响应取消**（靠挂起点抛出 `CancellationException` 来实现）。

### 5.5.1 完善协程的取消逻辑（p106）

截至目前 `Job` 里还有两个函数没实现：`cancel` 和 `invokeOnCancel`。后者与 `doOnCompleted` 类似，**代码清单 5-36 支持取消回调的注册**：

```kotlin
override fun invokeOnCancel(onCancel: OnCancel): Disposable {
    val disposable = CancellationHandlerDisposable(this, onCancel)
    val newState = state.updateAndGet { prev ->
        when (prev) {
            is CoroutineState.Incomplete -> {
                CoroutineState.Incomplete().from(prev).with(disposable)
            }
            is CoroutineState.Cancelling,
            is CoroutineState.Complete<*> -> {
                prev
            }
        }
    }
    (newState as? CoroutineState.Cancelling)?.let {
        onCancel()
    }
    return disposable
}
```

> [!note] 注意它和 `doOnCompleted` 的**两处关键差别**（对比记）
> | | `doOnCompleted` | `invokeOnCancel` |
> |---|---|---|
> | 需要新状态的分支 | `Incomplete`、`Cancelling` | **只有 `Incomplete`** |
> | 注册后补调用的分支 | `Complete`（回调没挂上，立即补调） | **`Cancelling`**（已经被取消了，立即补调） |

由此可推：取消回调**只在协程还没被取消时才有意义**；一旦已在 `Cancelling` / `Complete`，回调直接立即触发或不再登记。

取消回调的控制对象，**代码清单 5-37**：

```kotlin
class CancellationHandlerDisposable(
    val job: Job, val onCancel: OnCancel
) : Disposable {
    override fun dispose() {
        job.remove(this)
    }
}
```

`cancel` 的实现，**代码清单 5-38**：

```kotlin
override fun cancel() {
    val prevState = state.getAndUpdate { prev ->
        when (prev) {
            is CoroutineState.Incomplete -> {
                CoroutineState.Cancelling()
            }
            is CoroutineState.Cancelling,
            is CoroutineState.Complete<*> -> prev
        }
    }
    if (prevState is CoroutineState.Incomplete) {
        prevState.notifyCancellation()
        prevState.clear()
    }
    parentCancelDisposable?.dispose()
}
```

通知，**代码清单 5-39 通知协程取消的回调**：

```kotlin
fun notifyCancellation() {
    disposableList.loopOn<CancellationHandlerDisposable> {
        it.onCancel()
    }
}
```

> [!warning] 为什么这里用 `getAndUpdate`（取旧状态）而不是 `updateAndGet`（取新状态）？
> 因为**允许重复调用 `cancel`**，而协程从第一次 `cancel` 到真正结束之前，**每次 `cancel` 得到的新状态都是 `Cancelling`** —— 只看新状态会产生歧义（`if (newState is Cancelling)` 必然为 true），导致**多次通知回调**。
> 反例**代码清单 5-40 cancel 函数的错误实现**里明确写了：即使第一次通知后清空了回调也不可靠，正确做法是看**旧状态是不是 `Incomplete`**：只有 `Incomplete → Cancelling` 这一次真正的流转才通知。
>
> 附带结论：`cancel` 只把 `Incomplete` 流转为 `Cancelling`；若当前不是 `Incomplete`，**状态不变 → 重复调用 `cancel` 没有任何副作用**。

> [!question] 自测：`cancel()` 之后协程就停了吗？
> **不会。** `cancel()` 只是把状态改成 `Cancelling` 并通知取消回调，**真正的停止要等协程体内的挂起点响应**（见 5.5.2-5.5.4：`CancellableContinuation` 在响应时抛出 `CancellationException`）。这也解释了 5.2.2 里「`Cancelling` 之后还要经过一次完成回调才到 `Complete`」。

> [!info] `parentCancelDisposable?.dispose()`
> 这一行是在**取消时把自己从父协程的取消回调里摘掉** —— 父子关系的拆除，将在 **5.7.3 建立父子关系** 一节详细展开。

> [!note] 补充：为什么「通知 + 清空」也不可靠？
> `notifyCancellation()` 之后立刻 `clear()`，看似能防重复，但**由于可能存在对 `cancel` 的并发调用，仍然会出现对 `Cancelling` 状态的并发访问**，很难保证「通知回调」与「清空回调」两者的原子性。所以必须从源头用 **旧状态** (`getAndUpdate`) 判断。

### 5.5.2 支持取消的挂起函数（p108）

> [!abstract] 主线
> 自己定义挂起函数离不开 `suspendCoroutine`。但**普通 `suspendCoroutine` 写出来的挂起函数不支持取消**——就算所在协程被取消了，也没办法取消它内部的异步任务。解决办法是 `suspendCancellableCoroutine` + `CancellableContinuation`。

**代码清单 5-41 不支持取消的挂起函数**：

```kotlin
suspend fun nonCancellableFunction() = suspendCoroutine<Int> { continuation ->
    val completableFuture = CompletableFuture.supplyAsync { ... }
    completableFuture.thenApply {
        continuation.resume(it)
    }.exceptionally {
        continuation.resumeWithException(it)
    }
}
```

> [!warning] 缺陷
> 这种情况下，**就算所在的协程被取消，我们也没有办法取消内部的异步任务 `CompletableFuture`** —— 异步任务还在跑，成果被丢弃，资源白白消耗。

**代码清单 5-42 支持取消的挂起函数**：

```kotlin
suspend fun cancellableFunction() = suspendCancellableCoroutine<Int> { continuation ->
    val completableFuture = CompletableFuture.supplyAsync { ... }
    continuation.invokeOnCancellation {
        completableFuture.cancel(true)
    }
}
```

> [!note] 机制一句话
> 一旦这里的 `Continuation` 实例所对应的协程被取消，通过 **`invokeOnCancellation`** 注册给它的回调就会被调用，进而去 `cancel(true)` 掉 `CompletableFuture` 实例。**取消是「由挂起点回调到业务资源」的**。

那 `suspendCancellableCoroutine` 怎么实现？先看标准库 `suspendCoroutine`，**代码清单 5-43 标准库中 suspendCoroutine 函数的实现**：

```kotlin
public suspend inline fun <T> suspendCoroutine(
    crossinline block: (Continuation<T>) -> Unit
): T = suspendCoroutineUninterceptedOrReturn { c: Continuation<T> ->
    val safe = SafeContinuation(c.intercepted())
    block(safe)
    safe.getOrThrow()
}
```

> [!note] 这段代码暴露了「挂起点执行的本质」（本章最值得背的一段）
> 1. `suspendCoroutineUninterceptedOrReturn` 的参数是一个函数，这个函数的参数 `Continuation` **就是 3.1.2 节提到的「协程体编译后生成的匿名内部类的实例」**（`SuspendLambda`）；
> 2. **`c.intercepted()`** 返回的**就是被拦截器拦截过之后的 Continuation 对象** —— 这正是 5.4 调度插入的位置；
> 3. **`SafeContinuation` 的作用是确保传入的 Continuation 的恢复调用只被调用一次**。如果在 `block(safe)` 执行过程中就已经调用了恢复，`safe.getOrThrow()` 会直接拿到结果 —— **于是这一次根本不会真正挂起**。
>
> **结论（金句）**：所谓「挂起点一定要切换函数调用栈实现异步才会真正挂起」，这件事就是由 **`SafeContinuation`** 保证的。

改装成支持取消版，**代码清单 5-44 suspendCancellableCoroutine 函数的实现**：

```kotlin
suspend inline fun <T> suspendCancellableCoroutine(
    crossinline block: (CancellableContinuation<T>) -> Unit
): T = suspendCoroutineUninterceptedOrReturn { continuation ->
    val cancellable = CancellableContinuation(continuation.intercepted())
    block(cancellable)
    cancellable.getResult()
}
```

> [!note] 唯一差别：用 `CancellableContinuation` 替换掉了 `SafeContinuation` —— 说明 **`CancellableContinuation` 本质上就是「一个支持取消响应的 `SafeContinuation`」**（多了：取消回调注册、监听协程取消状态）。

> [!info] 建议复习原书图表：第 110 页 - 图 5-8 协程体的实现关系（含取消支持）
> 核心结论：该图把协程体的包装层次补完整了 —— **`SuspendLambda`（匿名内部类，`invokeSuspend()`，持有 `continuation`）→ `InterceptedContinuation`（拦截器返回的实例）→ `SafeContinuation` / `CancellableContinuation`（`-delegate: Continuation`）**。三层职责泾渭分明：**编译产物 → 线程调度 → 单次恢复/取消响应**。

### 5.5.3 CancellableContinuation 的实现（p111）

它需要三项能力：

1. 支持通过 `invokeOnCancellation` **注册回调**；
2. 支持**监听对应协程的取消状态**；
3. **`SafeContinuation` 的功能**（单次恢复）。

状态定义，**代码清单 5-45 CancellableContinuation 的状态**：

```kotlin
sealed class CancelState {
    object Incomplete : CancelState()
    class CancelHandler(val onCancel: OnCancel) : CancelState()
    class Complete<T>(val value: T? = null, val exception: Throwable? = null) : CancelState()
    object Cancelled : CancelState()
}

enum class CancelDecision {
    UNDECIDED, SUSPENDED, RESUMED
}
```

> [!note] 与协程状态 `CoroutineState` 的对照
> | | `CoroutineState`（协程级） | `CancelState`（挂起点级） |
> |---|---|---|
> | 未完成 | `Incomplete`（class，携带 `DisposableList`） | `Incomplete`（object）+ `CancelHandler`（携带**一个**回调） |
> | 完成 | `Complete<T>` | `Complete<T>` |
> | 取消中/已取消 | `Cancelling` | `Cancelled` |
>
> **关键差异**：挂起点的**取消回调只允许注册一个**，所以不需要递归列表，只要一个 `CancelHandler` —— 而 **`CancelHandler` 本质上就是「携带了一个回调的 Incomplete 状态」**（这是很妙的一步棋：注册回调 = 状态流转）。
> 另外新增 **`CancelDecision` 枚举**（`UNDECIDED` / `SUSPENDED` / `RESUMED`）**用来标记对应的挂起函数是否同步返回**。

`CancellableContinuation` 要包装一个 Continuation，实际是一个**静态代理**，只需代理 `resumeWith`；用**接口代理 `by continuation`** 可以省掉对 `context` 的代理。**代码清单 5-46**：

```kotlin
class CancellableContinuation<T>(private val continuation: Continuation<T>)
    : Continuation<T> by continuation {
    private val state = AtomicReference<CancelState>(CancelState.Incomplete)
    private val decision = AtomicReference(CancelDecision.UNDECIDED)

    val isCompleted: Boolean
        get() = when (state.get()) {
            CancelState.Incomplete,
            is CancelState.CancelHandler -> false
            is CancelState.Complete<*>,
            CancelState.Cancelled -> true
        }
}
```

**代码清单 5-47 支持注册取消回调**：

```kotlin
fun invokeOnCancellation(onCancel: OnCancel) {
    val newState = state.updateAndGet { prev ->
        when (prev) {
            CancelState.Incomplete ->
                CancelState.CancelHandler(onCancel)
            is CancelState.CancelHandler ->
                throw IllegalStateException("Prohibited.")
            is CancelState.Complete<*>,
            CancelState.Cancelled -> prev
        }
    }
    if (newState is CancelState.Cancelled) {
        onCancel()
    }
}
```

> [!warning] 易错点：只能注册一次
> 若已经是 `CancelHandler` 状态再注册，会**直接抛 `IllegalStateException("Prohibited.")`**。而 `Complete` / `Cancelled` 保持不变；新状态若是 **`Cancelled`**（说明协程早就被取消了），则**立即补调** `onCancel()`。

**代码清单 5-48 向对应的协程中注册取消回调**：

```kotlin
private fun installCancelHandler() {
    if (isCompleted) return
    val parent = continuation.context[Job] ?: return
    parent.invokeOnCancel {
        doCancel()
    }
}
```

> [!note] 怎么拿到「对应的协程」？ —— **直接通过协程上下文取 `continuation.context[Job]`**，这正是 5.2.1 里给 `Job` 定义 `key` 的意义（Job 存在 context 里）。

**代码清单 5-49 协程取消时调用的 doCancel 函数的实现**：

```kotlin
private fun doCancel() {
    val prevState = state.getAndUpdate { prev ->
        when (prev) {
            is CancelState.CancelHandler,
            CancelState.Incomplete -> {
                CancelState.Cancelled
            }
            CancelState.Cancelled,
            is CancelState.Complete<*> -> {
                prev
            }
        }
    }
    if (prevState is CancelState.CancelHandler) {
        prevState.onCancel()
    }
    resumeWithException(CancellationException("Cancelled."))
}
```

> [!note] 取消发生的三步
> 1. 两种**未完成**状态（`Incomplete` / `CancelHandler`）→ 流转为 **`Cancelled`**；已是终态则保持原状；
> 2. 如果流转前**有回调注册**（`prevState is CancelHandler`），调用 `onCancel()` 通知取消事件（这一步才会去 `cancel` 业务资源）；
> 3. 最后 **`resumeWithException(CancellationException("Cancelled."))`** —— 协程在挂起点处**以异常的方式被唤醒**，从而跳过后面的代码，这就是「挂起点响应取消」的落地方式。

> [!warning] 为什么 `installCancelHandler` 不急着调用？
> 因为**只有挂起点真正挂起时注册回调才有意义**（同步返回的情况下根本不需要响应取消）。所以它没有被放在构造里，而是被放进了 **`getResult`**。

**代码清单 5-50 getResult 函数的实现**：

```kotlin
fun getResult(): Any? {
    installCancelHandler()
    if (decision.compareAndSet(UNDECIDED, SUSPENDED))
        return COROUTINE_SUSPENDED
    return when (val currentState = state.get()) {
        is CancelState.CancelHandler,
        CancelState.Incomplete ->
            COROUTINE_SUSPENDED
        CancelState.Cancelled ->
            throw CancellationException("Continuation is cancelled.")
        is CancelState.Complete<*> -> {
            (currentState as CancelState.Complete<T>).let {
                it.exception?.let { throw it } ?: it.value
            }
        }
    }
}
```

> [!note] `getResult` 的两件事
> 1. **先注册协程的取消回调**（`installCancelHandler`）；
> 2. 再按当前执行状态给结果：
>    - `decision == UNDECIDED`（结果尚未就绪）→ CAS 成 `SUSPENDED`，返回挂起标志位 **`COROUTINE_SUSPENDED`**；
>    - 否则 `decision` 只能是 `RESUMED`（挂起函数没有真正挂起、结果已可获取）→ 走到状态分支：`Cancelled` **抛 `CancellationException("Continuation is cancelled.")`**；`Complete` **有异常抛异常、否则返回值**；仍未完成则返回 `COROUTINE_SUSPENDED`。

最后是 `resumeWith`，**代码清单 5-51 完成时的状态流转**：

```kotlin
override fun resumeWith(result: Result<T>) {
    when {
        decision.compareAndSet(UNDECIDED, RESUMED) -> {
            state.set(CancelState.Complete(result.getOrNull(),
                result.exceptionOrNull()))
        }
        decision.compareAndSet(SUSPENDED, RESUMED) -> {
            state.updateAndGet { prev ->
                when (prev) {
                    is CancelState.Complete<*> -> {
                        throw IllegalStateException("Already completed.")
                    }
                    else -> {
                        CancelState.Complete(result.getOrNull(),
                            result.exceptionOrNull())
                    }
                }
            }
            continuation.resumeWith(result)
        }
    }
}
```

> [!note] 两条分支的含义（`decision` 是这里的交通指挥）
> - `UNDECIDED → RESUMED`：说明**还没等 `getResult` 跑到就已经有了结果** → 只把结果写进状态，**不调用 `continuation.resumeWith`**，让 `getResult` 稍后**同步返回**结果（不真正挂起）；
> - `SUSPENDED → RESUMED`：说明**已经真挂起了** → 写状态 + **`continuation.resumeWith(result)` 真正异步恢复**。此分支下若已经是 `Complete`，**重复恢复会抛 `IllegalStateException("Already completed.")`**（与 `SafeContinuation` 一致）。

> [!info] 建议复习原书图表：第 115 页 - 图 5-9 CancellableContinuation 的状态转移
> 核心结论：状态图里有两条「未完成」路径 —— `Incomplete --invokeOnCancellation--> CancelHandler`，两者都会在 `doCancel` 时汇入 **`Cancelled`**，都会经 `resumeWith` 汇入 **`Complete`**；**「回调注册」本身就被建模成了一次状态流转**，这是全图最值得记的一点。

### 5.5.4 改造挂起函数（p114）

> [!abstract] 主线
> 在引入取消响应之前，**所有的挂起函数都不支持取消**。这一节把它们改造成支持取消的版本（改造前的 `delay` 就是典型例子）。

**1. 改造 delay**

`delay` 的语义是「延迟一段时间再恢复执行」。**如果这期间所在协程被取消，`delay` 应当响应这个状态而不去恢复执行后面的逻辑**。改动很小，**代码清单 5-52 支持取消的 delay 函数的实现**：

```kotlin
suspend fun delay(time: Long, unit: TimeUnit = TimeUnit.MILLISECONDS) {
    if (time <= 0) {
        return
    }
    suspendCancellableCoroutine<Unit> { continuation ->
        val future = executor.schedule({ continuation.resume(Unit) }, time, unit)
        continuation.invokeOnCancellation { future.cancel(true) }
    }
}
```

> [!note] 改造口诀（两步）
> 1. 把 **`suspendCoroutine` 改成 `suspendCancellableCoroutine`**；
> 2. 注册 `invokeOnCancellation`，在回调触发时（即所在协程取消时）**把底层的定时任务 `future.cancel(true)` 掉**。

> [!warning] `time <= 0` 分支不响应取消（且这是有意为之）
> `time` 不大于 0 时 `delay` **直接返回，这种情况下不能响应取消** —— 书中明确说这是**与官方协程框架的设计保持一致**。
> 当然也可以在这里单独检查所在协程是否已取消来响应（做法可参考 `join` 在 `Complete` 分支的做法）。

**2. 改造 join**

`join` 也是挂起函数。若它的 **Receiver 对应的协程**（注意：**不是它调用时所在的协程**）尚未完成，就挂起直到那个协程执行完。这期间**如果 join 函数所在的协程被取消，`join` 也应当响应**。**代码清单 5-53 支持取消的 join 函数的实现**：

```kotlin
private suspend fun joinSuspend() = suspendCancellableCoroutine<Unit> { continuation ->
    val disposable = doOnCompleted { result ->
        continuation.resume(Unit)
    }
    continuation.invokeOnCancellation { disposable.dispose() }
}
```

> [!note] 取消了也不乱：`join` 挂起后若所在协程被取消，会**移除它注册在「被等待的那个协程」处的完成回调**，于是它**不会在已被取消的协程里恢复执行**。

如果 Receiver 对应的协程**已经完成**，正常逻辑是直接返回，但此处可以**主动检查所在协程的状态**，若已取消则抛出取消异常。**代码清单 5-54**：

```kotlin
override suspend fun join() {
    when (state.get()) {
        is CoroutineState.Complete<*> -> {
            val currentCallingJobState = coroutineContext[Job]?.isActive ?: return
            if (!currentCallingJobState) {
                throw CancellationException("Coroutine is cancelled.")
            }
            return
        }
        ...
    }
}
```

> [!note] 这里直接使用**全局属性 `coroutineContext`** 拿到当前协程上下文，进而取出 `Job`（3.3.3 节介绍过：**在任何挂起函数中都可以直接用它来获取所在协程的上下文**）。

> [!warning] 为什么 `join` 响应取消时**只摘回调、不取消对方**？
> 书中特别强调：`join` 响应取消时**仅仅移除了它注册在对应协程中的完成回调，而不是取消了它的 Receiver 对应的协程** —— 因为「等待者协程」和「被等待协程」之间**是否存在关系此时尚不确定**，不能因为等待者取消就把被等待者也取消。协程之间的关系留到 **5.7 节**解决。

**3. 挂起函数实现规则**

> [!note] 挂起函数的背后通常就是一个耗时异步操作，因此实现时应当**仔细考虑是否支持对取消状态的响应**。若需要，做到两点：
> 1. **真正发生挂起时**：用 `suspendCancellableCoroutine` 拿到 `CancellableContinuation` 实例，通过 **`invokeOnCancellation`** 注册回调监听所在协程的取消事件；
> 2. **未发生挂起时**：可直接用挂起属性 **`coroutineContext`** 取到所在协程的 `Job`，检查其状态，**若已取消则直接抛出取消异常**来响应取消。

> [!tip] 练习
> 至此 `join` 改造完成，书中建议读者**自行改造 `await`**（思路完全一致：`awaitSuspend` 换成 `suspendCancellableCoroutine` + `invokeOnCancellation` 摘回调）。

---

## 5.6 协程的异常处理（p117）

> [!abstract] 主线
> 异常处理是异步程序的另一个关键问题。协程体内**无论挂起函数还是普通函数抛出的异常**，都可以用 `try...catch` 捕获；但**未捕获的异常会怎样**？
> 我们一直说协程执行结果包括正常返回和异常结束，然而**即便协程抛出了未捕获异常，目前的实现也拿不到它**。原因在 `AbstractCoroutine.resumeWith`（**代码清单 5-55**）：

```kotlin
override fun resumeWith(result: Result<T>) {
    val newState = state.updateAndGet { prevState ->
        when (prevState) {
            is CoroutineState.Cancelling,
            is CoroutineState.Incomplete -> {
                CoroutineState.Complete(result.getOrNull(),
                    result.exceptionOrNull()).from(prevState)
            }
            is CoroutineState.Complete<*> -> {
                throw IllegalStateException("Already completed!")
            }
        }
    }
    newState.notifyCompletion(result)
    newState.clear()
}
```

> [!warning] 问题所在（一句话）
> **遇到未捕获异常时，我们只是把 `result` 携带的异常存进了最后的完成状态里，对异常没有任何后续操作** —— 没人打印、没人消费、没人传播。

### 5.6.1 定义异常处理器（p118）

**代码清单 5-56 异常处理器的定义**：

```kotlin
interface CoroutineExceptionHandler : CoroutineContext.Element {
    companion object Key : CoroutineContext.Key<CoroutineExceptionHandler>
    fun handleException(context: CoroutineContext, exception: Throwable)
}
```

> [!note] 关键设计
> 异常处理器**实现了协程上下文元素的接口** → **可以通过协程上下文配置它**（这是官方框架里 `CoroutineExceptionHandler` 的唯一装配方式）。

为方便创建，定义一个**同名函数**来模拟 Lambda 对「Kotlin 单一方法接口（SAM）」的转换，**代码清单 5-57**：

```kotlin
inline fun CoroutineExceptionHandler(
    crossinline handler: (CoroutineContext, Throwable) -> Unit
): CoroutineExceptionHandler =
    object : AbstractCoroutineContextElement(CoroutineExceptionHandler),
        CoroutineExceptionHandler {
        override fun handleException(context: CoroutineContext,
                                     exception: Throwable)
            = handler.invoke(context, exception)
    }
```

> [!note] 时代印记
> 书中注明：**Kotlin 将在 1.4 中支持 `fun interface`**，到那时就无须再单独定义这个函数了（这正是后来 `fun interface CoroutineExceptionHandler` 的由来）。

### 5.6.2 处理协程的未捕获异常（p119）

在 `AbstractCoroutine` 中定义一个**子类可见**的函数，子类按需要覆写并实现自己的异常处理逻辑，**返回值为 `true` 表示异常已处理**：

```kotlin
protected open fun handleJobException(e: Throwable) = false
```

`AbstractCoroutine` 目前只有两个子类，策略截然不同：

| 子类 | 由谁启动 | 有无返回值 | 期望的异常行为 |
|---|---|---|---|
| `StandaloneCoroutine` | `launch` | **无返回结果** | 遇到未捕获异常时**调用自身的异常处理器**处理；**若没有异常处理器，则把异常交给 completion 调用时所在线程的 `uncaughtExceptionHandler`** |
| `DeferredCoroutine` | `async` | **有返回结果** | 既然调用者总会通过 `await` 取结果，就**不要主动抛出未捕获异常**，而是**在 `await` 调用时再抛出** |

前者只需覆写 `handleJobException`，**代码清单 5-58**：

```kotlin
override fun handleJobException(e: Throwable): Boolean {
    super.handleJobException(e)
    context[CoroutineExceptionHandler]?.handleException(context, e)
        ?: Thread.currentThread().let {
            it.uncaughtExceptionHandler.uncaughtException(it, e)
        }
    return true
}
```

后者无需再实现 —— 5.3.4 的 `await` 里已经有 `currentState.exception?.let { throw it }`，**异常会在 `await` 时抛出**。

> [!info] 与官方框架对账
> 官方协程框架还提供**全局异常处理器**：**无须针对特定协程配置**，协程异常处理时如果发现自身没有异常处理器，会**在调用全局异常处理器的同时把异常传递给 completion 调用时所在线程的 `uncaughtExceptionHandler`**（参见 **6.1.4 节**）。

### 5.6.3 区别对待取消异常（p119）

> [!note] 为什么必须特殊处理？
> **协程取消时，挂起函数正是通过抛出取消异常来响应取消状态的**，这一点**类似于线程的中断异常**。所以**未捕获异常中不应包含取消异常** —— 否则每次正常取消都会被当成一次崩溃。

于是在传递异常的过程中再定义一个 `tryHandleException` 做分发，**代码清单 5-59**：

```kotlin
private fun tryHandleException(e: Throwable): Boolean {
    return when (e) {
        is CancellationException -> {
            false
        }
        else -> {
            handleJobException(e)
        }
    }
}
```

然后在 `resumeWith` 里调用，**代码清单 5-60**：

```kotlin
override fun resumeWith(result: Result<T>) {
    ...
    (newState as CoroutineState.Complete<T>)
        .exception
        ?.let(this::tryHandleException)
}
```

> [!info] 建议复习原书图表：第 120 页 - 图 5-10 异常处理流程
> 核心结论：`resumeWith` 拿到 `Complete.exception` → 先经 `tryHandleException` 分流：**`CancellationException` 直接放过（返回 false，不上报）**，其余交给 **`handleJobException`**，由子类决定是「交给协程上下文里的 `CoroutineExceptionHandler`」还是「留给 `await` 抛出」。**「取消异常不是异常」这条分支是整个异常体系里最容易被忽略的一环。**

### 5.6.4 异常处理器的运用（p121）

异常处理器是上下文元素，加进上下文即可，**代码清单 5-61 为协程添加异常处理器**：

```kotlin
val exceptionHandler = CoroutineExceptionHandler { coroutineContext, throwable ->
    println("[ExceptionHandler] ${throwable.message}")
}

launch(exceptionHandler) {
    println(1)
    throw ArithmeticException("Div by 0")
    println(2)
}.join()
```

输出：

```
1
[ExceptionHandler] Div by 0
```

> [!note] 结论
> 协程在 `println(2)` **调用之前**抛出异常；**没有配置异常处理器时**，协程会把异常交给 **completion 回调时所在线程的 `uncaughtExceptionHandler`** 处理；本例配置了异常处理器，于是被它拦下并打印。

---

## 5.7 协程的作用域（p121）

> [!abstract] 主线
> 前面给 `join` 加取消响应时留了个悬念：**`join` 所在的协程取消时，不应对被等待的协程造成影响** —— 因为「这两个协程究竟是什么关系」我们还没定义。本节就来定义 **协程之间的关系**，以及不同关系下**取消**与**异常**该怎样传播。

### 5.7.1 作用域的概念（p121）

> [!note] 域 = **约束** + **额外能力**
> 生活中的类比：**公司电脑入域后可以访问公司内网（能力），同时也受到公司 IT 部门的监控（约束）**。前面讲序列生成器和非对称协程 API 时提到的 **`GeneratorScope`** 和 **`CoroutineScope`** 就是作用域的运用。

官方框架的作用域主要用以明确**协程之间的父子关系**，以及**取消 / 异常的传播行为**。共三种：

| 作用域 | 定义 | 异常传播 |
|---|---|---|
| **顶级作用域** | **没有父协程**的协程所在的作用域 | — |
| **协同作用域** | 协程中启动新协程 → 新协程为**子协程**，默认为协同作用域 | 子协程抛出的**未捕获异常都会传递给父协程处理**，**父协程同时也会被取消** |
| **主从作用域** | 父子关系与协同作用域**一致** | 区别：**该作用域下的协程出现未捕获异常时不会向上传递给父协程** |

除了上述三类行为，父子协程之间还有三条通用规则：

1. **父协程被取消 → 所有子协程均被取消**（协同与主从都适用，因为两者都存在父子关系）；
2. **父协程需要等待子协程执行完毕之后才会最终进入完成状态**，不管父协程自身的协程体是否已经执行完；
3. **子协程会继承父协程上下文中的元素**；如果自身有相同 key 的成员，则**覆盖**对应 key，且**覆盖效果仅限自身范围内有效**。

> [!warning] 易错点：第 2 条最容易忘
> 「父协程体执行完了」≠「父协程完成了」。父 Job 必须**等所有子 Job 结束**才能进入 `Complete`（见 5.7.10）。

### 5.7.2 作用域的声明（p122）

作用域的作用：一方面**约束协程的相关函数不能随意调用**，另一方面**为协程提供额外能力**。通用接口，**代码清单 5-62**：

```kotlin
interface CoroutineScope {
    val scopeContext: CoroutineContext
}
```

> [!info] 与官方框架的命名差异
> 官方框架把这个上下文命名为 **`coroutineContext`**；`CoroutineLite` 改成 **`scopeContext`**，目的是**避免与全局属性 `coroutineContext` 冲突**，同时让名字更明确地反映「这是来自作用域的上下文」。

做了两件事把作用域装进协程体系：

**（1）给构造器加 Receiver** —— 不能再随随便便直接 `launch`/`async`，**代码清单 5-63**：

```kotlin
fun CoroutineScope.launch(
    context: CoroutineContext = EmptyCoroutineContext,
    block: suspend CoroutineScope.() -> Unit
): Job {
    ...
}

fun CoroutineScope.newCoroutineContext(context: CoroutineContext): CoroutineContext {
    val combined = scopeContext + context + ...
}
```

> [!note] 两个改动点
> - 添加了 **Receiver `CoroutineScope.`**（就像之前生成器 API 里给协程体加 Receiver 的做法）；
> - `newCoroutineContext` 里把 **`scopeContext` 也一并加到启动协程的上下文中**，这样即将创建的协程就能拿到作用域的上下文。

**（2）谁来做这个 Receiver？** —— 由作为 `completion` 出现的 `AbstractCoroutine` 实例扮演最合适，于是让它**也实现 `CoroutineScope`**，**代码清单 5-64**：

```kotlin
abstract class AbstractCoroutine<T>(...) : ..., CoroutineScope {
    override val scopeContext: CoroutineContext
        get() = context
}
```

`launch` 的最终实现，**代码清单 5-65**：

```kotlin
fun CoroutineScope.launch(
    context: CoroutineContext = EmptyCoroutineContext,
    block: suspend CoroutineScope.() -> Unit
): Job {
    val completion = StandaloneCoroutine(newCoroutineContext(context))
    block.startCoroutine(completion, completion)
    return completion
}
```

> [!note] `startCoroutine(completion, completion)` 在这里终于名副其实：**第一个参数是协程体的 Receiver，第二个是完成回调** —— 因为 `StandaloneCoroutine` 同时是二者。
> 由于 `scopeContext` 的值与原有的 `context` 保持一致，**协程体内可以通过 `scopeContext` 非常便捷地访问自己的上下文**。
> `async` 的实现类似，书中留作练习。

### 5.7.3 建立父子关系（p124）

为了做到「父协程取消 → 子协程也取消」，对 `AbstractCoroutine` 稍作修改，**代码清单 5-66 为协程添加父子关系**：

```kotlin
abstract class AbstractCoroutine<T>(...) : ... {
    protected val parentJob = context[Job]
    private var parentCancelDisposable: Disposable? = null

    init {
        parentCancelDisposable = parentJob?.invokeOnCancel {
            cancel()
        }
    }
}
```

> [!note] 父子关系的建立只需要三步
> 1. **通过协程启动时传入的上下文实例获取父协程**：`context[Job]`；
> 2. **父协程不存在** → 该协程就相当于处于**顶级作用域**中；
> 3. **父协程存在** → 注册监听它的**取消回调**，父协程取消时调用自己的 `cancel()` 确保子协程也进入取消状态。
>
> 这里也补全了 5.5.1 里 `cancel()` 末尾那句 **`parentCancelDisposable?.dispose()`** 的含义：把自己从父协程的取消回调里摘掉。

### 5.7.4 顶级作用域（p124）

> [!warning] 「鸡生蛋」困局
> 改造之后遇到一个大麻烦：**居然没有办法创建协程了** —— 因为**启动协程需要作用域，而作用域本身又是在创建协程过程中产生的**。

既然作用域接口如此简单，给它一个**空上下文实现**即可，**代码清单 5-67 顶级作用域的实现**：

```kotlin
object GlobalScope : CoroutineScope {
    override val scopeContext: CoroutineContext
        get() = EmptyCoroutineContext
}
```

> [!note] 结论
> - 通过 `GlobalScope` 创建的协程**不会有父协程**，也可以称作**根协程**；
> - 由于**根协程的协程体 Receiver 就是作用域实例**，所以可以在它的协程体内部再创建新协程，最终产生一棵**协程树**。

> [!info] 建议复习原书图表：第 125 页 - 图 5-11 协程的父子关系示意
> 核心结论：树形关系由「**在哪里调用 launch/async**」决定，而不是由代码的花括号缩进决定。

**代码清单 5-68 协程的父子关系示意**：

```kotlin
GlobalScope.launch { ... }            // ① 根协程
    launch { ... }                    // ② ① 的子协程
    async { ... }                     // ③ ① 的子协程
```

> [!warning] 反例：**嵌套 ≠ 父子**
> **代码清单 5-69 不存在父子关系的协程**：

```kotlin
GlobalScope.launch {
    GlobalScope.launch { ... }
}
```

> 虽然两个协程在形式上嵌套，但**实际上都是根协程，没有父子关系**（新协程看不到外层协程的 Job）。这一条是判断结构化并发是否成立的关键。

### 5.7.5 协同作用域（p125）

> [!abstract] 主线
> **默认情况**下，在一个协程体内直接创建协程，二者会产生父子关系，且子协程所在的作用域**默认为协同作用域**。
> 实践中**根协程不一定由我们自己创建**：框架或平台如果支持运行挂起函数，我们在挂起函数内部就能直接创建协程，新协程作为协程树的节点也**方便框架/平台维护协程的生命周期**。

典型例子（早期 Android 的 **Anko** 扩展库，`https://github.com/Kotlin/anko`），它为 UI 组件封装了带协程的事件监听，**代码清单 5-70 Anko 中提供了协程作用域的 onClick 函数**：

```kotlin
fun android.view.View.onClick(
    context: CoroutineContext = Dispatchers.Main,
    handler: suspend CoroutineScope.(v: android.view.View?) -> Unit
) {
    setOnClickListener { v ->
        GlobalScope.launch(context, CoroutineStart.DEFAULT) {
            handler(v)
        }
    }
}
```

用法，**代码清单 5-71**：

```kotlin
button.onClick {
    val user = async {
        getUserSync()
    }.await()
    showUser(user)
}
```

> [!note] 关键点
> `onClick` 的参数**带有作用域的 Receiver**（`suspend CoroutineScope.(View?) -> Unit`），因此可以在其中直接创建协程 —— **在 Android 中使用协程不必自己创建和维护根协程**。

> [!warning] 书中明确指出的历史问题
> **Anko 已经停止维护了**；而且 `onClick` 中通过 `GlobalScope` 启动协程后**并没有将根协程与 UI 的生命周期绑定，这实际上是存在问题的** —— 解决方案在**第 7 章**给出。

实践中也有拿不到作用域实例的情况（没有作用域作为 Receiver 的挂起函数），**代码清单 5-72 / 5-73**：

```kotlin
// 清单 5-72 没有显式的协程作用域的情况
suspend fun noScope() {
    ...
}

// 清单 5-73 支持获取当前协程所在的作用域
suspend fun <R> coroutineScope(block: suspend CoroutineScope.() -> R): R =
    suspendCoroutine { continuation ->
        val coroutine = ScopeCoroutine(continuation.context, continuation)
        block.startCoroutine(coroutine, coroutine)
    }

internal open class ScopeCoroutine<T>(
    context: CoroutineContext,
    protected val continuation: Continuation<T>
) : AbstractCoroutine<T>(context) {
    override fun resumeWith(result: Result<T>) {
        super.resumeWith(result)
        continuation.resumeWith(result)
    }
}
```

> [!note] 推理链条（很漂亮的一段）
> 1. 虽然 `noScope` 里**不能直接取到作用域实例**，但它**只能运行在某一个协程当中**；
> 2. 而在现有框架下**创建协程必然存在作用域** —— 所以 `noScope` **并非没有作用域，只是我们看不到**；
> 3. 作用域的**本质作用是提供协程上下文** → 完全可以据此现场构造一个出来；
> 4. `AbstractCoroutine` 已经被改造成了作用域的实现，所以只需**用所在协程的上下文创建这个作用域**即可（`ScopeCoroutine(continuation.context, continuation)`）。

**代码清单 5-74 获取当前的作用域**：

```kotlin
suspend fun noScope() {
    coroutineScope {
        launch { ... }
    }
}
```

### 5.7.6 suspend fun main 的作用域（p127）

如果 `noScope` 跑在 `main` 里会怎样？**代码清单 5-75 没有协程作用域实例的情况**：

```kotlin
suspend fun main() {
    noScope()
}
```

> [!note] 推理
> 这似乎真的没有作用域了 —— 前面介绍过 `suspend fun main` 的运行机制，它背后**实际上是一个简单协程，确实没有实现 `CoroutineScope` 接口的作用域实例**。
> 但换个角度：**虽然不存在作用域实例，我们仍可以用它的上下文创建一个出来。如果它的上下文为空，那么它的作用域就等价于顶级作用域，而它自己则是根协程**。**代码清单 5-76**：

```kotlin
suspend fun main() {
    coroutineScope {
        launch { ... }
        async { ... }
    }
}
```

> [!warning] 书中给出的工程建议
> 这个例子里**根协程自然是 main 函数背后的简单协程**，通过 `coroutineScope` 才有了作用域实例，因此其中的 `launch` / `async` 都可以认为是它的子协程。**如果对这些关系理解不到位，容易产生更多的问题** —— 所以书中建议：**业务开发中避免直接使用简单协程**。

### 5.7.7 实现异常的传播（p128）

父子协程已经实现了「父取消 → 子取消」。接下来实现**子协程的异常向上传播**。

现状：协程出现未捕获异常后会传到 `tryHandleException` 里，非取消异常都交给 `handleJobException` 处理。但**按照协同作用域的设计，协程遇到未捕获异常时应当优先向上传播，没有父协程才自行处理**。于是新增函数，**代码清单 5-77 处理子协程的异常**：

```kotlin
protected open fun handleChildException(e: Throwable): Boolean {
    cancel()
    return tryHandleException(e)
}
```

> [!note] 这个函数**由子协程调用**：**调用时先取消父协程**（注意：是取消，不是单纯通知），**再由父协程尝试进行异常处理**。如果父协程**仍然不是根协程，异常就继续向上传播**。

改造后的 `tryHandleException`，**代码清单 5-78 异常的传播**：

```kotlin
private fun tryHandleException(e: Throwable): Boolean {
    return when (e) {
        is CancellationException -> {
            false
        }
        else -> {
            (parentJob as? AbstractCoroutine<*>)?.handleChildException(e)
                ?.takeIf { it }
                ?: handleJobException(e)
        }
    }
}
```

> [!warning] 两条必须记住的结论
> 1. **父协程的 `handleChildException` 被插到自身 `handleJobException` 之前** → **父协程优先处理**；若父协程已处理（返回 true），自身**不再处理**；
> 2. 由此推出的副作用：**在协同作用域中，异常处理器只有设置给根协程才有意义，子协程的异常处理器永远不会被触发**（因为异常先被父协程吃掉了）。

### 5.7.8 主从作用域（p129）

> [!abstract] 问题
> 协同作用域把父子绑死：**父取消则子取消，子异常则父「连坐」**。有没有办法既保留「父能控制子生命周期」，又**避免子协程的未捕获异常连累父协程**？

答案非常轻巧：**只需覆写 `handleChildException` 并返回 `false`**，父协程就不会对子协程的异常做出响应。**代码清单 5-79 不处理子协程的异常**：

```kotlin
private class SupervisorCoroutine<T>(
    context: CoroutineContext,
    continuation: Continuation<T>
) : ScopeCoroutine<T>(context, continuation) {
    override fun handleChildException(e: Throwable): Boolean {
        return false
    }
}
```

创建作用域也极简单，**代码清单 5-80 主从作用域的实现**：

```kotlin
suspend fun <R> supervisorScope(
    block: suspend CoroutineScope.() -> R
): R = suspendCoroutine { continuation ->
    val coroutine = SupervisorCoroutine(continuation.context, continuation)
    block.startCoroutine(coroutine, coroutine)
}
```

> [!note] 一句话总结主从作用域
> 它与协同作用域**只有一点区别**：**子协程的未捕获异常是否向上传播**。主从作用域**像一道防火墙**阻断了子协程异常向上扩散。
> 书中类比：**像电脑上插了很多 U 盘，任意一个 U 盘坏了都不会影响主机和其他 U 盘。**

> [!info] 适用场景
> 多见于**子协程为独立对等的任务实体**的情况 —— 例如**多协程并发下载器：每个协程承载一个下载任务，任意一个下载任务失败都不应影响其他协程**。（这与第 7 章 Android 下载示例呼应。）

### 5.7.9 完整的异常处理流程（p129）

> [!info] 建议复习原书图表：第 129 页 - 图 5-12 异常在作用域中的处理流程
> 核心结论：流程的关键分叉是判断 **`parentJob` 是不是 `SupervisorCoroutine`（或为 null）** ——
> - 若**是** `SupervisorCoroutine` 或**没有父协程** → 走 **`handleJobException`**（自己处理：交给上下文里的 `CoroutineExceptionHandler` 或留给 `await` 抛）；
> - 若**不是**（普通协同父协程）→ 走 **`parentJob.handleChildException`**：**先 `cancel()` 父协程**，再让父协程重走一遍同样的判断，形成**沿协程树向上的传播链**。
>
> 补充注意：**虽然 `DeferredCoroutine` 中的未捕获异常只在 `await` 调用时才抛出，但这并不影响它将异常向父协程传播。**

### 5.7.10 父协程等待子协程完成（p130）

除了以上能力，作用域还要求**父协程必须等子协程执行完才可以进入完成状态**。具体：**父协程的 `resumeWith` 执行完成之后还需要检查子协程**，如果子协程尚未完成，就**向子协程注册完成回调**，**直到所有子协程的完成回调都触发**，父协程才能把自身状态流转为完成状态并触发自己的完成回调。

> [!info] 建议复习原书图表：第 131 页 - 图 5-13 协程在作用域下的状态流转
> 核心结论：这张图是**图 5-2 的加强版** —— 从 `Created` 出发的终态不再是单纯的 `body end` 到 `Complete`，而是多了一条 **「`children complete`」（所有子协程完成）** 的判据；也就是说，**父协程完成的前提条件 = 自身协程体执行完 AND 全部子协程执行完**。这张图就是「[[结构化并发]]」在状态机层面的全部秘密。

> [!note] 实现提示（书中留作练习）
> 思路并不复杂：**在协程状态中增加一个「等待子协程执行完成」的状态**，并在各处状态流转时加入该状态的判断逻辑即可，读者可自行尝试。

---

## 5.8 本章小结（p131）

> [!abstract] 小结要点
> - 本章**基于 Kotlin 标准库提供的简单协程**，参照官方协程框架，完成了一套**体系相对完善的复合协程实现**；
> - 提供了**协程创建、调度、取消、异常处理、作用域**等功能的实现；
> - 实现过程中**尽可能在还原官方框架特性的同时保持代码的可读性和简洁性**，方便读者更深入地理解协程的概念及其运行机制；
> - 由此，再转去使用官方协程框架时应当更加得心应手（自然过渡到第 6 章）。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. `delay` 的实现要满足哪两条性质？为什么后台那个线程池被阻塞反而是**对的**？
> 2. 不设调度器时，`println(1)` 和 `println(2)` 分别跑在哪个线程？原因是什么？
> 3. `Job` 与 `Thread` 的 API 一一对应表（`join` / `cancel` / `isActive` 各对应什么？本质区别是什么？）
> 4. 协程三态是哪三个？`Cancelling` 之后为什么还要经过一次完成回调才能到 `Complete`？
> 5. 为什么 `Incomplete` / `Cancelling` 要声明为 `class` 而不是 `object`？
> 6. 注册完成回调（图 5-5）时三个状态的分支分别怎么处理？为什么「已是 `Complete` 要立即补调回调」？
> 7. `AbstractCoroutine` 为什么同时实现 `Job` 与 `Continuation<T>`？`context + this` 这一句解决了什么问题？
> 8. `resumeWith` 从 `Complete` 再流转会发生什么？什么情况下应该触发这个异常？
> 9. `join` 与 `await` 的实现思路哪里一样、哪里不一样？（提示：对 `Result<T>` 的处理）
> 10. `invokeOnCancel` 与 `doOnCompleted` 相比，注册的分支和补调的分支分别是什么？
> 11. `cancel()` 为什么必须用 `getAndUpdate`（看旧状态）而不是 `updateAndGet`（看新状态）？重复调用 `cancel` 有副作用吗？
> 12. `DispatcherContext` / `DispatchedContinuation` 三层结构，「调度的具体过程」是哪一步？
> 13. 默认调度器线程数为什么取 **CPU 核数 + 1**？为什么要设为守护线程？
> 14. `newCoroutineContext` 在什么条件下给协程补 `Dispatchers.Default`？`CoroutineName` 起什么作用？
> 15. 标准库 `suspendCoroutine` 的实现里，`c.intercepted()`、`SafeContinuation`、`getOrThrow` 各自的作用是什么？「什么才算真正挂起」由谁保证？
> 16. `CancelState` 比 `CoroutineState` 少了什么、多了什么？为什么说 `CancelHandler` 就是「带回调的 Incomplete」？
> 17. `doCancel` 的三步是什么？挂起点是靠什么机制「跳过后面的代码」的？
> 18. `getResult` 里 `decision` 的两个 CAS 分支分别表示什么？`resumeWith` 里为什么有时**不**调用 `continuation.resumeWith`？
> 19. 改造 `delay` 支持取消只需哪两步？为什么 `time <= 0` 分支不响应取消？
> 20. `join` 响应取消时为什么**只摘回调、不取消被等待的协程**？
> 21. 写支持取消的挂起函数的两条规则是什么（挂起 / 未挂起各一种做法）？
> 22. `StandaloneCoroutine` 与 `DeferredCoroutine` 处理未捕获异常的策略为何不同？
> 23. 为什么 `tryHandleException` 要把 `CancellationException` 单独放行（返回 false）？
> 24. 三种作用域的定义与异常传播差异？父子协程的三条通用规则？
> 25. `coroutineScope` 是怎么「凭空」造出一个作用域的？（`ScopeCoroutine` 的两个构造参数分别是什么）
> 26. `handleChildException` 做了哪两件事？为什么说**协同作用域下异常处理器只有设在根协程才有意义**？
> 27. `supervisorScope` 与 `coroutineScope` 的实现差别有多大？适用场景？
> 28. 父协程进入 `Complete` 的前提条件是什么？（图 5-13）
> 29. 本章全链路：从 `launch` 到 `await` 恢复，中间经过哪些对象？（`SuspendLambda → Intercepted → Safe/Cancellable → AbstractCoroutine`）
> 30. 本章哪些地方明确说明了「与官方框架的设计保持一致 / 存在差异」？（至少说出 4 处）

## 相关笔记

- [[Kotlin]]
- [[协程]]
- [[挂起函数]]
- [[结构化并发]]
- [[Continuation]]
- [[CoroutineContext]]
- [[ContinuationInterceptor]]
- [[Dispatchers]]
- [[Job]]
- [[Deferred]]
- [[CancellableContinuation]]
- [[CoroutineScope]]
- [[Flow]]
- [[Channel]]
- [[第6章 Kotlin 协程的官方框架]]
- [[第7章 Kotlin 协程在 Android 上的应用]]



