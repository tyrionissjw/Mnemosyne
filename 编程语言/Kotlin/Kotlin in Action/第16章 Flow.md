---
title: "第16章 Flow"
source: "Kotlin in Action (2nd Edition) (Good Converted) (Sebastian Aigner, Roman Elizarov etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf"
author: "Sebastian Aigner, Roman Elizarov"
book: "Kotlin in Action 2nd"
tags:
  - 编程语言
  - Kotlin
  - 复习笔记
date: 2026-10-03
type: review-note
pages: "529-556"
status: 精读完成
rating: 核心必复习
source_chars: 48681
---

# 第16章 Flow

> [!abstract] 全章主线（p529-556）
> 上一章（第 15 章 [[结构化并发]]）给了你管理**多个并发任务**的工具；本章要解决的问题是：**如何建模"随时间陆续到来的多个值"**。答案就是 [[Flow]]：
> 1. **16.1 Flow 建模顺序的值流** —— 与 `Collection`（一次性全给）/ `Sequence`（同步逐个给）不同，[[Flow]] 是**异步**的值流，允许你**在元素被发出的同时就处理它**；Kotlin 里 Flow 有多种类型。
> 2. **16.2 冷流** —— `flow { ... }` 构建器 + [[emit]]；**在被 collect 之前不做任何事**；每个收集者触发**一次全新的执行**（冷流语义）；收集可以被取消；底层靠**回调 + 状态机**实现；`channelFlow` 可以做**并发**发射。
> 3. **16.3 热流** —— [[SharedFlow]] 向**所有订阅者广播**（`MutableSharedFlow`、[[shareIn]]），[[StateFlow]] 保存**单一最新状态**（`MutableStateFlow`、`stateIn`）；二者与 [[Channel]] 的定位对比；最后给出**选型表**。
>
> **一句话记忆**：**冷流 = 每个收集者一份独立的数据流（按需生产）；热流 = 一份数据流被所有收集者共享（生产独立于收集）**。冷流是"函数"，热流是"变量"。

> [!tip] 复习路线建议
> - 先默画三种"多值"抽象的对比表：`Collection` / `Sequence` / `Flow`（同步 vs 异步，一次性 vs 逐个）。
> - 冷流的**两条硬性质**必须能背：**不 collect 就不干活**、**每次 collect 都重跑一遍**。用 `userFlow` 打印 "Emitting..." 的例子来回忆。
> - 热流部分抓两张表：**SharedFlow vs StateFlow**（16.3.3）、**与 Channel 的对比**（含"事件/状态"语义）。
> - 本章操作符只做铺垫，**第 17 章**才系统讲 `map/filter/transform/take/zip` 与末端操作符。

---

## 章节结构概览

| 小节 | 标题 | 页码 | 一句话核心 |
|---|---|---|---|
| 16.1 | Flows model sequential streams of values | p529 | Flow = 顺序值流的建模工具 |
| 16.1.1 | Flows allow you to work with elements as they are emitted | p530 | 元素**一发出就能处理**，不必等全部就绪 |
| 16.1.2 | Different types of flows in Kotlin | p531 | Kotlin 中存在多种 Flow 类型 |
| 16.2 | Cold flows | p531 | 冷流 |
| 16.2.1 | Creating a cold flow with the `flow` builder function | p532 | `flow { emit(...) }` 构建器 |
| 16.2.2 | Cold flows don't do any work until collected | p533 | 不 collect 就不干活；每个收集者一次独立执行 |
| 16.2.3 | Cancelling the collection of a flow | p536 | 收集可被取消 |
| 16.2.4 | Cold flows under the hood | p537 | 底层：回调 + 状态机 |
| 16.2.5 | Concurrent flows with channel flows | p539 | `channelFlow` 并发发射 |
| 16.3 | Hot flows | p541 | 热流 |
| 16.3.1 | Shared flows broadcast values to subscribers | p542 | `MutableSharedFlow` / `shareIn` 广播给订阅者 |
| 16.3.2 | Keeping track of state in your system: State flow | p548 | `MutableStateFlow` / `stateIn` 保存最新状态 |
| 16.3.3 | Comparing state flows and shared flows | p552 | StateFlow 与 SharedFlow 对比 |
| 16.3.4 | Hot, cold, shared, state: When to use which flow | p555 | 选型表 |

---

## 16.1 Flow 建模顺序的值流（p529）

> [!abstract] 本节主线
> 第 14 章说过：**[[挂起函数]]可以暂停执行**（一次或多次），但它**只能返回单个值**（一个基本类型、一个对象、或一个对象集合）。当你要"**随时间产出多个值**"时，就需要 [[Flow]]。

> [!note] 本章覆盖清单（原文 "This chapter covers"，p529）
> - 把 flow 当作**顺序值流（sequential streams of values）**的模型来使用
> - **冷流与热流**的用例与差异

> [!tip] 定位
> Flow 是**构建在协程之上的更高层抽象**（a higher-level abstraction built on top of coroutines），让你在**利用 Kotlin 并发机制**的同时处理随时间到来的多个顺序值。本章讨论 Flow 的**类型**，以及如何**创建、转换（transform）、消费（consume）**它们（转换与消费的系统讲解在第 17 章）。

### Listing 16.1 挂起函数不返回中间值（p529-530）

```kotlin
import kotlinx.coroutines.delay
import kotlinx.coroutines.runBlocking
import kotlin.time.Duration.Companion.seconds

suspend fun createValues(): List<Int> {
    return buildList {          ❶
        add(1)
        delay(1.seconds)
        add(2)
        delay(1.seconds)
        add(3)
        delay(1.seconds)
    }
}

fun main() = runBlocking {
    val list = createValues()
    list.forEach {
        log(it)                  ❷
    }
}

// 3099 [main @coroutine#1] 1
// 3107 [main @coroutine#1] 2
// 3107 [main @coroutine#1] 3
```
❶ 挂起，直到整个 list 构建好，然后返回
❷ 所有值都要等 **3 秒**之后才被打印

> [!warning] 关键痛点（这是 Flow 存在的理由）
> 看 `createValues` 的实现：**元素 1 实际上是瞬时可用的**，元素 2 在 1 秒后本就可获得，以此类推。
> 但三个日志的时间戳是 **3099 / 3107 / 3107** —— 三个值几乎同时打印，用户白等了 3 秒。
> 在"函数**在一段时间内计算多个值**"的场景里，你会希望**值一可用就异步返回**，而不是等函数整体执行完。

### Flow 的设计渊源（p530）

> [!note] 关键结论
> 在 Kotlin 中，**flow 是一种基于协程的抽象**，让处理**随时间出现的值**成为可能。
> 它的总体设计**松散地受到 Reactive Streams 的启发（loosely inspired by Reactive Streams）**；JVM 上两个流行的 Reactive Streams 实现是：
> - **RxJava**（https://reactivex.io/）
> - **Project Reactor**（https://projectreactor.io/）
>
> 与 Reactive Streams 一样，flow 是**通用抽象**，可用于实现：
> | 场景 | 说明 |
> |---|---|
> | **渐进式加载（progressive loading）** | 边加载边显示 |
> | **处理事件流（streams of events）** | UI 事件、消息流 |
> | **建模订阅式 API（subscription-style APIs）** | 发布/订阅 |

---

## 16.1.1 Flow 让你能在元素被发出的同时就处理它（p530）

> [!abstract] 本节主线
> 把 Listing 16.1 重写成 Flow：用 **`flow` 构建器**代替 `buildList`，用 **`emit`** 添加元素，用 **`collect`** 迭代流中的元素。（`flow` 构建器详见 16.2.1，`collect` 详见 16.2.2。）

### Listing 16.2 创建并收集一个 flow（p530-531）

```kotlin
import kotlinx.coroutines.delay
import kotlinx.coroutines.runBlocking
import kotlinx.coroutines.flow.*
import kotlin.time.Duration.Companion.milliseconds

fun createValues(): Flow<Int> {
    return flow {
        emit(1)                           ❶
        delay(1000.milliseconds)
        emit(2)
        delay(1000.milliseconds)
        emit(3)
        delay(1000.milliseconds)
    }
}

fun main() = runBlocking {
    val myFlowOfValues = createValues()
    myFlowOfValues.collect { log(it) }    ❷
}

// 29 [main @coroutine#1] 1
// 1100 [main @coroutine#1] 2
// 2156 [main @coroutine#1] 3
```
❶ 每次发射**立即**传给收集者
❷ 值**一发出就被打印**

> [!note] 对比实验（16.1 vs 16.1.1，必须记住这两组时间戳）
> | 版本 | 输出时间戳 | 结论 |
> |---|---|---|
> | `buildList`（挂起函数返回 List） | 3099 / 3107 / 3107 | 等**全部算完**才一次性拿到 |
> | `flow` + `collect` | **29 / 1100 / 2156** | 值**一算出来就收到**，无需等待整批 |
>
> **Flow 的核心**：**能在值被计算出来时就立刻处理它**，而不必等整批元素创建完。这是 Kotlin flow 的核心抽象，贯穿全章。

---

## 16.1.2 Kotlin 中不同类型的 Flow（p531）

> [!abstract] 本节主线
> Kotlin 中所有 flow 都暴露**一致的 API** 来处理随时间出现的值，但要区分**两大类**：**冷流（cold flows）** 与 **热流（hot flows）**。

### 冷流 vs 热流（定义照抄原文，p531）

| 类别 | 原文定义 | 中文解读 |
|---|---|---|
| **冷流 [[冷流]]** | represent asynchronous data streams that **only start emitting items when their items are being consumed by an individual collector** | 只有在**某个收集者**消费时才开始发射；**每个收集者各自一份** |
| **热流 [[热流]]** | **produce items independently of whether the items are actually being consumed**, operating in a **broadcast** fashion | 不管有没有人消费都生产；以**广播**方式运作 |

> [!tip] 复习提示
> 原文也承认这个描述"此刻可能有点抽象（may seem a bit abstract at this point）"——**先把结论记住，16.2 讲冷流、16.3 讲热流**，学完再回来看这张表会豁然开朗。

---

## 16.2 冷流（p531）

> [!abstract] 本节主线
> 16.1.1 里你已经用过了第一个冷流（随时间计算出的异步数字流）。本节详细讨论冷流的方方面面：**如何创建、何时/如何工作、如何被取消、如何在其中使用并发**。

---

## 16.2.1 用 `flow` 构建器函数创建冷流（p532）

> [!abstract] 本节主线
> 创建新冷流很直接：就像集合一样，有一个构建器函数 **`flow`**。在构建器块里调用特殊函数 **`emit`**，它**把一个值提供给 flow 的收集者，并挂起构建器的执行直到该值被收集者处理完**——可以把它想成一种**异步的 `return`**。

### `flow` 构建器的三条性质

| 性质 | 说明 |
|---|---|
| `emit` 会挂起 | 把值 offer 给收集者，**挂起**直到值被处理完 → 类似**异步 return** |
| 块带 `suspend` 修饰 | 因为 `flow` 的签名用 `suspend` 声明了块，所以**可以在构建器内调用其他挂起函数**（如 `delay`） |
| 构建器**不触发**任何工作 | 返回的只是 `Flow<T>` 对象，一个**顺序值流的表示** |

### Listing 16.3 从 flow 构建器里调用挂起函数（p532）

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.flow.*
import kotlin.time.Duration.Companion.milliseconds

fun main() {
    val letters = flow {
        log("Emitting A!")
        emit("A")                 ❶
        delay(200.milliseconds)
        log("Emitting B!")
        emit("B")
    }
}
```
❶ `emit` 把一个值提供给 flow 的收集者

> [!warning] 关键考点：跑这段代码**不会有任何输出**！
> 因为构建器函数返回的是一个 **`Flow<T>` 类型的对象**——一个顺序值流的**表示（representation）**。
> 就像 [[序列]]（Sequence）一样，**这个 flow 最初是惰性的（inert）**：**直到在 flow 上调用末端操作符（terminal operator）**，才会启动构建器中定义的计算以及之前的所有中间操作符（中间操作符见 **17.2**，末端操作符见 **17.4**）。
> **这就是为什么它叫"冷"（cold）：默认惰性，直到被 collect 才活。**

### 两个实用推论（p532-533）

1. **可以在"普通"非挂起代码里构建 flow** —— 因为调用 `flow` 构建器**不触发任何工作**。实践中你常会写**非挂起签名、但通过冷流随时间返回多个值**的函数：
   ```kotlin
   import kotlinx.coroutines.flow.*

   fun getElementsFromNetwork(): Flow<String> {
       return flow {
           // suspending network call here
       }
   }
   ```
2. **可以定义并返回"无限 flow"** —— 因为构建器里的代码**只有被 collect 时才会执行**，就像第 6 章见过的序列一样。

### Listing 16.4 创建无限 flow（p533）

```kotlin
val counterFlow = flow {
    var x = 0
    while (true) {
        emit(x++)
        delay(200.milliseconds)
    }
}
```

> [!note] 关键结论
> 这个 `while(true)` 循环**只会在 flow 真正被收集时才开始运行**——定义无限流是安全的。

---

## 16.2.2 冷流在被收集之前不做任何工作（p533）

> [!abstract] 本节主线
> 在 `Flow` 上调用 **[[collect]]** 才会运行它的逻辑；负责收集的代码称为 **collector（收集者）**。

### `collect` 的三条性质（p533）

| 性质 | 说明 |
|---|---|
| 它是**挂起函数** | 因为收集 flow 实际会执行 flow 内部的挂起代码；**它挂起直到 flow 结束** |
| 传入的 lambda **也可以挂起** | 所以收集者可以调更多挂起函数，例如**写数据库**或**基于收到的值发 HTTP 请求** |
| 每次发射**调用一次** lambda | lambda 在每个 emission 上被调用 |

### 示例代码与输出（p533-534）

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.flow.*
import kotlin.time.Duration.Companion.milliseconds

val letters = flow {
    log("Emitting A!")
    emit("A")
    delay(200.milliseconds)
    log("Emitting B!")
    emit("B")
}

fun main() = runBlocking {
    letters.collect {
        log("Collecting $it")
        delay(500.milliseconds)
    }
}

// 27 [main @coroutine#1] Emitting A!
// 38 [main @coroutine#1] Collecting A
// 757 [main @coroutine#1] Emitting B!
// 757 [main @coroutine#1] Collecting B
```

### 事件序列（原文三步，p534）

1. **收集者触发** flow 构建器里定义的逻辑，造成**第一次发射**；
2. 与收集者关联的 **lambda 被调用**，打印消息并 `delay` **500 毫秒**；
3. 然后 **flow lambda 继续执行**，再 `delay` **200 毫秒**，之后发生发射（及对应的收集）。

> [!note] 关键结论：为什么 A 与 B 相隔约 700ms？
> **500ms（收集者的 delay）+ 200ms（flow 构建器里的 delay）= 约 700ms**。这再次证明：**收集者负责驱动（running）flow 的逻辑**——生产者和消费者是**交替、交织（intertwined）**执行的。

> [!info] 建议复习原书图表：第 535 页 - 图 16.1 收集者与 flow 构建器交错执行
> 核心结论：第一次发射 → 收集者 lambda（log + delay 500ms）→ 回到 flow lambda（delay 200ms + log）→ 控制流再回到收集者收集第二个元素（delay 500ms）。**这些操作相互交织，但全部运行在同一个协程上（all run on the same coroutine）。**

### 冷流语义：多次 collect = 多次执行（p535）

> [!warning] 高频考点
> 就像**序列每调用一次末端操作符就重新求值**一样，**在冷流上多次调用 `collect` 也会多次触发其代码执行**。
> 如果你的 flow 有**副作用**（例如**发起网络请求**），**它们会被执行多次**。（避免这一行为的办法见 **16.3**。）

### Listing 16.5 多次收集同一个 flow（p535-536）

```kotlin
import kotlinx.coroutines.flow.*
import kotlinx.coroutines.*
import kotlin.time.Duration.Companion.milliseconds

fun main() = runBlocking {
    letters.collect {
        log("(1) Collecting $it")
        delay(500.milliseconds)
    }
    letters.collect {
        log("(2) Collecting $it")
        delay(500.milliseconds)
    }
}

// 23 [main @coroutine#1] Emitting A!
// 33 [main @coroutine#1] (1) Collecting A
// 761 [main @coroutine#1] Emitting B!
// 762 [main @coroutine#1] (1) Collecting B
// 1335 [main @coroutine#1] Emitting A!
// 1335 [main @coroutine#1] (2) Collecting A
// 2096 [main @coroutine#1] Emitting B!
// 2096 [main @coroutine#1] (2) Collecting B
```

> [!note] 关键结论
> `"Emitting A!"` / `"Emitting B!"` **各打印了两次**（第二次收集在 1335ms 与 2096ms 又各打印一次）——**每个收集者得到一份独立的数据流**，flow 的构建器代码被**完整重跑**了一遍。
> 这正是"冷"的含义：**不共享、不缓存、按需重算**。

---

## 16.2.3 取消 flow 的收集（p536）

> [!abstract] 本节主线
> 第 15 章学到的**取消协程的机制同样适用于 flow 的收集者**：**取消收集者所在的协程**，就能**在下一个取消点**停止 flow 的收集。

### Listing 16.6 取消 flow 的收集（p536-537）

```kotlin
import kotlinx.coroutines.flow.*
import kotlinx.coroutines.*
import kotlin.time.Duration.Companion.seconds

fun main() = runBlocking {
    val collector = launch {
        counterFlow.collect {
            println(it)
        }
    }
    delay(5.seconds)
    collector.cancel()
}

// 1 2 3 ... 24
```

> [!note] 关键结论
> - `counterFlow` 每 200ms 发一个数；5 秒后取消 → 输出停在 **24**（5s / 200ms ≈ 25 个）。
> - 原文 Note：**"Like other built-in suspending functions, `emit` acts as a cancellation and suspension point for your code."**（像其他内建挂起函数一样，**`emit` 本身就是代码里的取消点与挂起点**。）
> - 后续讲中间/末端操作符时会看到更多取消 flow 执行的办法，其中之一就是 **`take` 操作符**（第 17 章）。

> [!warning] 何时必须主动取消？
> `collect` **挂起直到 flow 的所有元素都被处理完**；而 16.2.1 说过 flow 可能**有无穷多个元素**——那样 `collect` 会**无限期挂起**。要在所有元素处理完之前停下，就得取消。

---

## 16.2.4 冷流的内部原理（p537）

> [!abstract] 本节主线
> Flow 是构建在 Kotlin 协程机制（更准确说是**挂起函数**）之上的抽象。理解内部实现**不是使用 flow 的必要条件**，但能帮你**建立对冷流及其机理更牢固的理解**。

### 核心：只有两个接口，各只有一个函数（p537）

```kotlin
interface Flow<out T> {
    suspend fun collect(collector: FlowCollector<T>)
}

interface FlowCollector<in T> {
    suspend fun emit(value: T)
}
```

> [!note] 关键结论（原文原文照抄要点）
> Kotlin 中的冷流是**挂起函数**与**带接收者的 lambda（lambdas with receivers）**的巧妙组合——这两项语言特性前几章都学过。
> **协程对冷流的定义实际只有几行，只需要两个接口：`Flow` 与 `FlowCollector`。它们各只定义一个函数：`collect` 与 `emit`。**

### 两个 lambda 互相调用（p537）

- 用 `flow` 构建器定义流时，你提供的 lambda **接收者类型是 `FlowCollector`** —— 这就是为什么能在构建器里调用 `emit`。
- **`emit` 函数调用传给 `collect` 的那个 lambda**。效果上就是**两个 lambda 互相调用**：
  1. 调用 `collect` → **执行 flow 构建器函数体**；
  2. 这段代码调用 `emit` → 转而**调用传给 `collect` 的 lambda**，参数是传给 `emit` 的值；
  3. lambda 执行完 → 返回构建器函数体内**继续执行**（回到第 2 步循环）。

### 图 16.2 对应的代码片段（p538）

```kotlin
val letters = flow {
    delay(300.milliseconds)
    emit("A")
    delay(300.milliseconds)
    emit("B")
}

letters.collect { letter ->
    println(letter)
    delay(200.milliseconds)
}
```

> [!info] 建议复习原书图表：第 538 页 - 图 16.2 collect 与 flow 构建器 lambda 的互相调用
> 核心结论：调用 `collect` 执行 flow 构建器 lambda（此处挂起 300ms）→ `emit` 执行传给 `collect` 的 lambda 并**跑到完成**（打印 + 挂起 200ms）→ 控制流回到 flow 构建器 lambda，重复第二轮 → 最后返回，`collect` 调用结束。
> **关键：这些全都只是普通的函数调用（just regular function calls），所有代码都在单个协程内执行。**

> [!note] 价值判断
> 原文：常规冷流里**活动的部件（moving parts）并不多**，却提供了一个**极其有用且可扩展**的抽象来写"处理值流"的代码，同时**保持轻量（lightweight）**。

---

## 16.2.5 用 channel flow 实现并发流（p539）

> [!abstract] 本节主线
> 到目前为止用 `flow` 构建器创建的冷流**全是顺序的**：代码块像一个挂起函数体那样**作为单个协程运行**，因此 `emit` 的调用也是顺序执行的。多数情况这已经够用，但当 flow 里有**若干可以彼此独立运行的计算**时，**顺序性会变成瓶颈（bottleneck）**。

### Listing 16.7 常规冷流是顺序执行的（p539-540）

```kotlin
import kotlinx.coroutines.flow.*
import kotlinx.coroutines.*
import kotlin.random.Random
import kotlin.time.Duration.Companion.milliseconds

suspend fun getRandomNumber(): Int {
    delay(500.milliseconds)
    return Random.nextInt()
}

val randomNumbers = flow {
    repeat(10) {
        emit(getRandomNumber())
    }
}

fun main() = runBlocking {
    randomNumbers.collect {
        log(it)
    }
}

// 583 [main @coroutine#1] 1514439879
// 1120 [main @coroutine#1] 1785211458
// 1693 [main @coroutine#1] -996479986
// ...
// 5463 [main @coroutine#1] -2047597449
```

> [!note] 关键结论
> 收集这个 flow 要花**5 秒多一点**（10 × 500ms），因为每次 `getRandomNumber()` **一个接一个**执行。
> 而这些"生成随机数"的操作**彼此独立**，是并发（甚至并行）的理想候选——就像第 14 章的 `async`，理想情况下可以把 10 个元素的总耗时**压到约 500 毫秒**。

> [!info] 建议复习原书图表：第 540 页 - 图 16.3 常规冷流完全顺序地生成并发射随机数
> 核心结论：使用常规冷流时，每个随机数都是**生成 → 发射 → 再生成下一个**，**完全顺序**；所有计算跑在**同一个协程**上。

### 错误尝试：从其他协程 `emit`（p540）

```kotlin
val randomNumbers = flow {
    coroutineScope {
        repeat(10) {
            launch { emit(getRandomNumber()) }   ❶
        }
    }
}
```
❶ **错误**：`emit` 不能从不同的协程调用。

> [!warning] 必背报错信息
> 你会收到这条错误消息：
> **"Flow invariant is violated: Emission from another coroutine is detected. FlowCollector is not thread-safe and concurrent emissions are prohibited."**
> （Flow 不变式被破坏：检测到来自另一个协程的发射。`FlowCollector` **不是线程安全的**，**禁止并发发射**。）
> 原因：**基本的冷流抽象只允许从同一个协程调用 `emit`。**

### 正解：`channelFlow`（p540-541）

> [!note] 关键结论
> 需要的是一个**允许从多个协程发射**的 flow 构建器，Kotlin 里叫 **channel flow**，用 **[[channelFlow]] 构建器函数**构造。
> - **channel flow 是一种特殊类型的冷流（a special type of cold flow）**。
> - 它**不提供**用于顺序发射的 `emit`；取而代之，**多个协程可以用 `send` 提供值**。
> - **收集者仍然按顺序接收**这些值，`collect` lambda 照常工作。
> - 就像 `coroutineScope` 函数一样，**`channelFlow` 的 lambda 提供一个协程作用域**，你可以在上面启动后台协程。

### Listing 16.8 并发地向 channel flow 发送元素（p540-541）

```kotlin
import kotlinx.coroutines.flow.channelFlow
import kotlinx.coroutines.launch

val randomNumbers = channelFlow {     ❶
    repeat(10) {
        launch {
            send(getRandomNumber())   ❷
        }
    }
}
```
❶ 创建一个新的 channel flow
❷ `send` **可以**从不同的协程调用

输出（p541）：

```text
553 [main] -1927966915
568 [main] 222582016
...
569 [main] 1827898086
```

> [!note] 关键结论（性能证据）
> 用同样的方式收集，但改用 channel flow 后：`getRandomNumber` 确实**并发执行**了，**整个执行在约 500 毫秒内完成**（原来是 5463ms）——时间戳几乎挤在 553~569ms。

> [!info] 建议复习原书图表：第 541 页 - 图 16.4 channel flow 可以启动其他协程并发地 send
> 核心结论：**channel flow 能启动多个协程并并发地发送元素**，而收集侧仍保持顺序接收。

### 选型：常规冷流 vs channel flow（p542）

| 维度 | 常规冷流（`flow`） | Channel flow（`channelFlow`） |
|---|---|---|
| 执行方式 | **严格顺序**，不能启动新协程 | 专为**并发操作**设计，可在其中 `launch` |
| 接口复杂度 | 极简，**只有一个函数 `emit`** | 接口整体更复杂（`send` 是 [[Channel]] 接口的一部分） |
| 创建成本 | **最便宜（most performant）**，无额外部件与开销 | 没那么便宜，因为**底层要管理另一个并发原语：channel** |
| 适用场景 | **默认选择** | **只有当你需要在 flow 内部启动新协程时**才选 |

> [!tip] 决策规则（原文明确）
> **"only pick channel flows if you need to launch new coroutines from inside your flow. Otherwise, choosing regular cold flows is the way to go."**
> [[Channel]] 是**用于跨协程通信的、相对更低层（lower-level）的抽象**。

> [!note] 承上启下（p542）
> 冷流是处理"随时间计算出的值"的有用抽象（第 17 章讲如何施加进一步变换）。但**冷流总是与它的收集者直接绑定：每个收集者独立执行 flow 的代码**。
> 下一节学第二类 flow —— 用于**跨协程广播式通信**、以及**在并发系统中管理状态**：**热流**。

---

## 16.3 热流（p541）

> [!abstract] 本节主线
> 热流**仍然遵循"发射—收集"的总体结构**，但有一系列性质使其区别于冷流。

### 热流的定义性特征（p541）

| 特征 | 说明 |
|---|---|
| **在多个收集者之间共享** 已发射的元素 | 这些收集者称为 **subscribers（订阅者）** |
| **不是**每个收集者各自触发一次 flow 逻辑的执行 | 与冷流相反 |
| 适合**事件 / 状态变化**的广播 | 这些事件**独立发生**、**不依赖某个收集者是否在场** |
| **名字由来** | **不管有没有订阅者在场，这些"始终活跃"的热流里都可能发生发射** |

### Kotlin 协程开箱提供的两种热流实现（p541）

| 类型 | 用途 |
|---|---|
| **Shared flows（共享流）** | 用于**广播值**（broadcasting values） |
| **State flows（状态流）** | 用于**传递状态**（communicating state）这一特殊情况 |

> [!tip] 复习提示
> 实践中你**用 state flow 的机会可能比 shared flow 更多**（16.3.3 会讲：用 shared flow 写的代码**往往可以改写成用 state flow**），但理解两者如何工作仍然有用。先讲 shared flow，再讲 state flow。

---

## 16.3.1 共享流向订阅者广播值（p542）

> [!abstract] 本节主线
> 共享流以**广播方式**运作——**不管订阅者（shared flow 的收集者）是否在场，发射都可以发生**。

> [!info] 建议复习原书图表：第 542 页 - 图 16.5 共享流的广播语义
> 核心结论：**当一个元素被发射进共享流时，当前正在收集该流的"所有"订阅者都会收到这次发射**。

### 原书比喻：数字电台（numbers station，p542-543）

> [!note] 背景（了解即可）
> 原文用一个现实中的广播发射器作比喻：**numbers station（数字电台）** —— 真实存在的神秘广播电台，通过公开频率向世界各地的间谍发送加密消息（参考文献：*"The Spooky World of the 'Numbers Stations,'" Sorrel-Dejerine, 2014, https://www.bbc.com/news/magazine-24910397*）。
> 因为"我们没有间谍手册在手"，示例代码就**真的生成随机数**来模拟。

### Listing 16.9 用 `SharedFlow` 广播值（p543-544）

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.flow.*
import kotlin.random.*
import kotlin.time.Duration.Companion.milliseconds

class RadioStation {
    private val _messageFlow = MutableSharedFlow<Int>()  ❶
    val messageFlow = _messageFlow.asSharedFlow()        ❷

    fun beginBroadcasting(scope: CoroutineScope) {
        scope.launch {
            while(true) {
                delay(500.milliseconds)
                val number = Random.nextInt(0..10)
                log("Emitting $number!")
                _messageFlow.emit(number)                ❸
            }
        }
    }
}
```
❶ 定义一个新的**可变**共享流，作为 **private 属性**
❷ 提供该共享流的**只读视图**
❸ 从一个协程向可变共享流**发射**值

> [!note] 关键考点：热流的构造方式与冷流完全不同
> 构造热流（如 `SharedFlow`）**不使用 flow 构建器**，而是**拿到该流的可变版本的引用**。
> 因为**发射独立于订阅者是否在场**，所以**你有责任自己启动一个协程来做实际发射**。
> 这也意味着**可以有不止一个协程**向同一个可变共享流发射值，没有任何额外麻烦。

### 命名约定：为什么用下划线 `_messageFlow`？（p544-545）

> [!note] 高频考点（原文专门开了一小节解释）
> 你可能会问：为什么 shared flow（和 state flow）都遵循"**定义一个以下划线开头的 private 变量 + 一个不以下划线开头的 public 变量**"这种模式？
> - 原因：**截至写作时，Kotlin 不支持为 private 与 public 变量指定不同类型**。
> - 做法：把**可变版本定义为 private**，只暴露一个类型为 **`SharedFlow<T>`（只读）** 的属性 → 防止把可变版本暴露给消费方，这符合**封装与信息隐藏（encapsulation and information hiding）**——毕竟你的类的使用者通常只应**订阅**这个流，而不是往里发射元素。
> - 未来：**"根据属性是从类内部还是外部访问，为其指定不同类型"** 已计划在 **Kotlin 2.x** 范围内加入语言（*"Support Having a 'Public' and a 'Private' Type for the Same Property," Isakova, https://youtrack.jetbrains.com/issue/KT-14663*）。

### 无订阅者时广播照常进行（p544-545）

```kotlin
fun main() = runBlocking {
    RadioStation().beginBroadcasting(this)    ❶
}

// 575 [main @coroutine#2] Emitting 2!
// 1088 [main @coroutine#2] Emitting 10!
// 1593 [main @coroutine#2] Emitting 4!
// ...
```
❶ 在 `runBlocking` 的协程作用域上启动协程

> [!note] 关键结论
> **即使没有任何订阅者，`Emitting ...` 也在持续打印** —— 这就是"热"：**生产独立于消费**。

### Listing 16.10 延迟订阅共享流（p545）

```kotlin
fun main(): Unit = runBlocking {
    val radioStation = RadioStation()
    radioStation.beginBroadcasting(this)
    delay(600.milliseconds)
    radioStation.messageFlow.collect {
        log("A collecting $it!")
    }
}
```

输出（p545）：

```text
611 [main @coroutine#2] Emitting 8!
1129 [main @coroutine#2] Emitting 9!
1131 [main @coroutine#1] A collecting 9!
1647 [main @coroutine#2] Emitting 1!
1647 [main @coroutine#1] A collecting 1!
```

> [!warning] 关键考点：订阅者**只能收到订阅开始之后**发出的值
> 611ms 处发射的 **8** 没有被订阅者收到（订阅者在 600ms 才开始 `collect`，且此处无 replay）——输出里第一条被收集的是 **9**。
> **添加订阅者的方式与收集冷流完全一样：直接调用 `collect`**，你提供的 lambda 会在每次有值发射时执行。

### 多个订阅者收到**同样的**值（p545-546）

```kotlin
launch {
    radioStation.messageFlow.collect {
        log("B collecting $it!")
    }
}
```

> [!note] 关键结论（与冷流的分水岭）
> 第二个订阅者会收到**与同一共享流的其他所有订阅者相同的值** —— 数字电台在向所有人广播。
> **与冷流不同：收集者不负责触发流中元素的实际发射，它们只是"有新元素被发射时会收到通知"的订阅者。**

### 为订阅者重放值：`replay` 参数（p546）

> [!note] 关键考点
> 默认情况下，使用共享流时订阅者**只能收到它们调用 `collect` 开始订阅之后发生的发射**。
> 如果希望订阅者收到**先前已发射的元素**，可以在构造 `MutableSharedFlow` 时使用 **`replay` 参数**，为**新订阅者**建立一个**缓存最近若干个值**的缓存：

```kotlin
private val _messageFlow = MutableSharedFlow<Int>(replay = 5)
```

加了 replay 之后的输出（p546）：

```text
560 [main @coroutine#2] Emitting 6!
635 [main @coroutine#1] A collecting 6!
1080 [main @coroutine#2] Emitting 10!
1081 [main @coroutine#1] A collecting 10!
```

> [!note] 关键结论
> 即使收集者在 **600 毫秒**之后才启动，它们**仍然能收到订阅之前最多 5 个元素**——本例中订阅者看到了 **560ms 处发射的 6**。
> 这是一种方便的做法，**确保订阅者在首次订阅时手上总有几个最近的值可用**。

### 用 `shareIn` 把冷流变成共享流（p546-547）

**动机（Listing 16.11）**：假设有一个函数提供值流——例如每 500 毫秒从传感器读一次温度——它以**冷流**形式返回：

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.flow.*
import kotlin.random.*
import kotlin.time.Duration.Companion.milliseconds

fun querySensor(): Int = Random.nextInt(-10..30)

fun getTemperatures(): Flow<Int> {
    return flow {
        while(true) {
            emit(querySensor())
            delay(500.milliseconds)
        }
    }
}
```

**问题**：如果你多次 `collect`（例如一次输出摄氏、一次输出华氏），**每个收集者都会独立地去查询传感器**：

```kotlin
fun celsiusToFahrenheit(celsius: Int) =
    celsius * 9.0 / 5.0 + 32.0

fun main() {
    val temps = getTemperatures()
    runBlocking {
        launch {
            temps.collect {           ❶
                log("$it Celsius")
            }
        }
        launch {
            temps.collect {           ❶
                log("${celsiusToFahrenheit(it)} Fahrenheit")
            }
        }
    }
}
```
❶ **两次**触发了 flow 的收集

> [!note] 核心动机
> 无论是**与传感器交互、发网络请求还是查数据库**，通常都应该**避免不必要的重复访问外部系统或重复执行耗时计算**；而应该**在两个收集者之间共享这个 flow —— 让它们收到同样的元素**。

### Listing 16.12 用 `shareIn` 把冷流转换为热共享流（p547-548）

```kotlin
fun main() {
    val temps = getTemperatures()
    runBlocking {
        val sharedTemps = temps.shareIn(this, SharingStarted.Lazily)
        launch {
            sharedTemps.collect {
                log("$it Celsius")
            }
        }
        launch {
            sharedTemps.collect {
                log("${celsiusToFahrenheit(it)} Fahrenheit")
            }
        }
    }
}

// 45 [main @coroutine#3] -10 Celsius
// 52 [main @coroutine#4] 14.0 Fahrenheit
// 599 [main @coroutine#3] 11 Celsius
// 599 [main @coroutine#4] 51.8 Fahrenheit
```

> [!warning] 关键考点：为什么 `shareIn` 需要 scope？
> **从冷到热的转换会导致 flow 的代码被执行**，所以这个函数**需要跑在一个协程上**——为此 `shareIn` 接受一个 **`CoroutineScope` 类型的 `scope` 参数**，协程就在这个作用域上启动。

### `shareIn` 的第二个参数 `started`（p548）

| 取值 | 行为 |
|---|---|
| **`Eagerly`** | **立即**开始收集该 flow |
| **`Lazily`** | 只在**第一个订阅者出现时**开始收集 |
| **`WhileSubscribed`** | 只在第一个订阅者出现时开始收集，并且**当最后一个订阅者消失时取消**对该 flow 的收集 |

> [!note] 关键结论（最佳实践 + 结构化并发）
> - Kotlin 里一个常见模式是：**"随时间计算多个值"的操作直接以冷流形式暴露**，由**应用代码在需要时**把这些冷流**转换成热流**。
> - 因为 **`shareIn` 通过它的协程作用域参与[[结构化并发]]**，所以你可以确信：**当你的应用不再需要这个共享流的信息时，它的内部逻辑会随着外层协程作用域被取消而一起被取消**。

---

## 16.3.2 跟踪系统中的状态：状态流（p548）

> [!abstract] 本节主线
> 并发系统中一个常见特例是：**跟踪某个可能随时间变化的值**，换句话说就是**某个值的状态**（例如前面例子中温度传感器读到的值 = 系统里的当前温度状态）。
> Kotlin 协程为此提供了专门的抽象：**state flow（状态流）** —— **一种特殊版本的共享流**，让你**特别容易地跟踪一个变量随时间的状态变化**。

### 本节要探索的四个主题（原文罗列，p549）

| 主题 | 说明 |
|---|---|
| 1 | 状态流如何被**创建**并**暴露给订阅者** |
| 2 | 状态流的值如何**被安全地更新**（即使被并行访问） |
| 3 | **基于相等性的合并（equality-based conflation）** —— 只在值真的变化时才发射 |
| 4 | 如何把**冷流转换成状态流** |

### Listing 16.13 使用状态流的基础版访问计数器（p549）

```kotlin
import kotlinx.coroutines.flow.*
import kotlinx.coroutines.*

class ViewCounter {
    private val _counter = MutableStateFlow(0)    ❶
    val counter = _counter.asStateFlow()

    fun increment() {
        _counter.update { it + 1 }
    }
}

fun main() {
    val vc = ViewCounter()
    vc.increment()
    println(vc.counter.value)
    // 1
}
```
❶ 创建一个**初始值为 0** 的可变状态流

> [!note] 关键考点：与 SharedFlow 的构造差异
> 创建状态流的方式与共享流**类似**：创建 **`MutableStateFlow`** 作为类的 private 属性（[[StateFlow]] 的**可变**版本），并暴露同一变量的只读 **`StateFlow`** 变体（用 `asStateFlow()`）。
> 但因为**状态流表示一个可随时读取、可能随时间变化的值**，所以**必须给构造函数提供一个初始值**（此处是 0 次访问）。
> **更新不用 `emit`，而用 `update`。**
> 通过 `value` 属性可以访问可变状态流所表示的**当前状态**；**无需挂起**，这个属性就能让你**安全地读取**它的值。

### 用 `update` 安全地写入状态流（p549-550）

> [!warning] 反例：`_counter.value++` 不是原子的
> 细看会发现 **`value` 属性其实是读写属性**，你也可以给它赋值，于是很容易想用经典的 `++` 运算符实现 `increment`：
> ```kotlin
> fun increment() {
>     _counter.value++
> }
> ```
> **问题：这些递增操作不是原子（not atomic）的。**

### Listing 16.14 从 10,000 个协程递增状态流的值（p550）

```kotlin
fun main() {
    val vc = ViewCounter()
    runBlocking(Dispatchers.Default) {
        repeat(10_000) {
            launch { vc.increment() }
        }
    }

    println(vc.counter.value)
    // 4103
}
```

> [!warning] 关键结论（真实数值，务必记住）
> 结果远低于 10,000 —— **输出是 `4103`**（每次跑会不一样，但必然**远小于 10000**）。
> 原因：用 `runBlocking(Dispatchers.Default)` 保证这些协程**分布在多个线程上**；递增以**非原子的方式分多步执行**：
> **① 读取当前值 → ② 计算新值 → ③ 写入新值**。
> **如果两个线程同时读到同一个当前值，那么其中一个递增操作实际上就被丢弃了。**

### 正解：`update`（p550）

> [!note] 关键考点：`update` 如何做到原子
> 状态流提供 **`update` 函数**，帮助你**原子地更新**状态流的值：
> - 你提供一个 lambda，描述**给定旧值如何计算新值**（对访问计数器就是 `it + 1`）。
> - **如果两次 update 并行发生，它就用一个刷新过的（refreshed）旧值重新执行一遍 update 函数**，从而**保证没有操作丢失**。
> - 用 Listing 16.13 的实现重跑 Listing 16.14 的测试代码 → **得到正确结果（10000）**。

### 状态流只在值真的变化时发射：基于相等性的合并（p550-551）

```kotlin
import kotlinx.coroutines.flow.*
import kotlinx.coroutines.*

enum class Direction { LEFT, RIGHT }

class DirectionSelector {
    private val _direction = MutableStateFlow(Direction.LEFT)
    val direction = _direction.asStateFlow()

    fun turn(d: Direction) {
        _direction.update { d }
    }
}
```

```kotlin
fun main() = runBlocking {
    val switch = DirectionSelector()
    launch {
        switch.direction.collect {
            log("Direction now $it")
        }
    }
    delay(200.milliseconds)
    switch.turn(Direction.RIGHT)
    delay(200.milliseconds)
    switch.turn(Direction.LEFT)
    delay(200.milliseconds)
    switch.turn(Direction.LEFT)
}

// 37 [main @coroutine#2] Direction now LEFT
// 240 [main @coroutine#2] Direction now RIGHT
// 445 [main @coroutine#2] Direction now LEFT
```

> [!note] 关键考点：为什么三次 `turn` 只打印了三条、而连续两次 LEFT 只触发一次？
> 尽管 `turn` 被**连续两次**以 `LEFT` 为参数调用，**订阅者只被调用了一次**。
> 原因：**状态流执行"基于相等性的合并（equality-based conflation）"—— 只有当值真的发生变化时才向收集者发射。如果旧值与新值相同，就不发生发射。**
> 理由很直白：**如果你观察某个值两次，两次都是同一个值，那么概念上什么都没有改变。**

> [!info] 建议复习原书图表：第 552 页 - 图 16.6 状态流的基于相等性的合并
> 核心结论：**当被赋予与已设定值相同的值时，不会发射新元素。**

### 用 `stateIn` 把冷流变成状态流（p552-553）

```kotlin
import kotlinx.coroutines.flow.*
import kotlinx.coroutines.*
import kotlin.time.Duration.Companion.milliseconds

fun main() {
    val temps = getTemperatures()
    runBlocking {
        val tempState = temps.stateIn(this)
        println(tempState.value)
        delay(800.milliseconds)
        println(tempState.value)
        // 18
        // -1
    }
}
```

> [!note] 关键考点（与 `shareIn` 的差异，高频对比点）
> - 拿到一个提供**冷流**的 API（如 Listing 16.11 的 `getTemperatures()`）时，可以用 **`stateIn`** 把它转换成**状态流**，从而**总是能读到原流最新发射的值**。
> - 就像共享流一样，**添加多个收集者或多次访问 `value` 属性都不会重复执行上游 flow**。
> - **与 16.3.1 的共享流不同：`stateIn` 不提供任何启动策略（doesn't provide any starting strategies）。** 它**总是在给定的协程作用域里启动**该 flow，并持续通过 `value` 属性向订阅者提供最新值，**直到该协程作用域被取消**。
> - 对比记忆：`shareIn(scope, started)` 有 `Eagerly` / `Lazily` / `WhileSubscribed`；**`stateIn(scope)` 没有这个参数**。

---

## 16.3.3 状态流与共享流的对比（p552）

> [!abstract] 本节主线
> 两种开箱可用的热流**都允许发射独立于订阅者是否在场**而发生，但**用途不同**。

### 核心差异表（p552-553）

| 维度 | SharedFlow（共享流） | StateFlow（状态流） |
|---|---|---|
| 语义 | **广播事件（broadcast events）**，订阅者可来可去 | 表示**任意种类的状态（state）** |
| 订阅者收到什么 | **只在订阅期间**发生的发射 | 依赖**基于相等性的合并**：只有值真的变化才发射 |
| API 复杂度 | 较复杂：你有责任**确保在期望收到发射的时刻订阅者确实在场** | **更简单**：只表示单一值 |
| 复用性 | — | 许多 shared flow 的问题**可以改用 state flow 重写**（见下） |

> [!tip] 原文建议
> 既然 state flow 的 API 更简单，那么**值得花点时间尝试把"你正打算用 shared flow 解决的问题"重新表述（reframe）一遍，看看能不能改用 state flow**。

### Listing 16.16 反例：在第一个订阅者出现之前就把消息全发了（p553-554）

```kotlin
import kotlinx.coroutines.flow.*
import kotlinx.coroutines.*
import kotlin.time.Duration.Companion.milliseconds

class Broadcaster {
    private val _messages = MutableSharedFlow<String>()
    val messages = _messages.asSharedFlow()
    fun beginBroadcasting(scope: CoroutineScope) {
        scope.launch {
            _messages.emit("Hello!")
            _messages.emit("Hi!")
            _messages.emit("Hola!")
        }
    }
}

fun main(): Unit = runBlocking {
    val broadcaster = Broadcaster()
    broadcaster.beginBroadcasting(this)
    delay(200.milliseconds)
    broadcaster.messages.collect {
        println("Message: $it")
    }
}

// No values are collected, nothing is printed
```

> [!warning] 关键结论
> **一条消息都没收集到，什么都没打印。**
> 因为**订阅者出现得比消息广播晚**（晚了 200ms），它就**收不到任何消息**（默认 `replay = 0`）。
> 当然，你已经知道可以**微调共享流的 replay 缓存**；但也可以换用一个**更简单的抽象：状态流**。

### Listing 16.17 用状态流存储完整消息历史（p554-555）

```kotlin
import kotlinx.coroutines.flow.*
import kotlinx.coroutines.*
import kotlin.time.Duration.Companion.milliseconds

class Broadcaster {
    private val _messages = MutableStateFlow<List<String>>(emptyList())
    val messages = _messages.asStateFlow()
    fun beginBroadcasting(scope: CoroutineScope) {
        scope.launch {
            _messages.update { it + "Hello!" }
            _messages.update { it + "Hi!" }
            _messages.update { it + "Hola!" }
        }
    }
}

fun main() = runBlocking {
    val broadcaster = Broadcaster()
    broadcaster.beginBroadcasting(this)
    delay(200.milliseconds)
    println(broadcaster.messages.value)
}
// [Hello!, Hi!, Hola!]
```

> [!note] 关键结论（重构思路要能口述）
> **不要一条条 emit 消息，而是用状态流把"整个消息历史"作为一个 `List` 存起来**，这样订阅者就能轻松访问**所有先前的消息**。
> 好处：**用更简单的 API**，并且**让后来加入的收集者看到完整的更新历史**（不再依赖 replay 缓存大小的调优）。
> 注意这里 `update { it + "Hello!" }` 全程是**原子**更新，也不会因为值相同而丢更新（每次 list 都不一样，所以每次都会发射）。

---

## 16.3.4 热、冷、共享、状态：什么时候用哪种 flow（p555）

> [!abstract] 本节主线
> 表 16.1 再次列出 flow 的关键性质，方便查阅。

### 表 16.1 冷流 vs 热流（原文对照，p555）

| Cold flow（冷流） | Hot flow（热流） |
|---|---|
| **Inert by default**（默认惰性，由收集者触发） | **Active by default**（默认活跃） |
| Has **a collector**（有一个收集者） | Has **multiple subscribers**（有多个订阅者） |
| **Collector gets all emissions**（收集者收到**全部**发射） | **Subscribers get emissions from the start of subscription**（订阅者只收到**订阅开始之后**的发射） |
| **Potentially completes**（可能完成） | **Doesn't complete**（不会完成） |
| Emissions happen from **a single coroutine**（除非用了 `channelFlow`） | Emissions can happen from **arbitrary coroutines**（可从任意协程发射） |

> [!note] 经验法则（rule of thumb，原文 p555）
> **提供服务的函数**（例如**发起网络请求**或**读数据库**）应当**用冷流声明**。
> 使用这些流的**其他类和函数**可以：
> 1. **直接 collect** 它们；或
> 2. 在适用时**把它们转换成状态流 / 共享流**，以把这些信息暴露给系统的其他部分。

### 与 [[Channel]] 的对比（补充，原文在 16.2.5 与 16.3 中给出的定位）

> [!info] 说明
> 原文对 Channel 的定位是：*"Channels are a comparatively lower-level abstraction for cross-coroutine communication. The send function is part of the overall more complicated interface exposed by channels."*
> 下表为**依据原文表述整理的对比**（Channel 本身的详细语义不在本章范围）：

| 维度 | 冷 flow（`flow`） | `channelFlow` | `SharedFlow` | `StateFlow` | `Channel` |
|---|---|---|---|---|---|
| 抽象层次 | 高层（flow 抽象） | 高层，但**底层用 channel** | 高层（热流） | 高层（热流·特殊共享流） | **较低层（lower-level）**的跨协程通信原语 |
| 冷/热 | 冷 | **冷**（特殊类型） | 热 | 热 | 热（有缓冲/ rendezvous） |
| 生产驱动者 | **收集者**（不 collect 不生产） | 收集者 | 生产者（自有协程） | 生产者（自有协程） | 生产者 |
| 发射 API | `emit`（**同协程**，禁止并发） | **`send`**（**可从多个协程**） | `emit` / `tryEmit` | `update` / `value` | `send` / `receive` |
| 发射端约束 | 单协程、顺序 | 可并发 | 可多协程 | 可多协程（原子 update） | 多生产/多消费 |
| 元素是否被共享 | 否（每个收集者一份） | 否 | **是（广播给所有订阅者）** | **是（共享最新状态）** | **否（一个元素只被一个接收者消费）** |
| 新订阅者能否看到历史 | 能（重跑一遍） | 能 | 仅 replay 缓存内的 | 能（当前值 / 由你维护的历史） | 不适用 |
| 是否会重复执行上游 | 会（每次 collect） | 会 | 否 | 否 | 不适用 |

> [!warning] 一句话区分 SharedFlow 与 Channel
> **SharedFlow 是广播：一个值给所有订阅者；Channel 是单播：一个值只给一个接收者。** 需要"多个消费者都能看到同一份数据"时用 SharedFlow/StateFlow，需要"工作队列 / 点对点传递"时才用 Channel。

### 与其他 Reactive Streams 实现的互操作（p555）

> [!note] 关键结论
> 如果你的项目已经在用别的响应式流抽象 —— **Project Reactor**（https://projectreactor.io/）、**RxJava**（https://reactivex.io/）、或 **Reactive Streams**（https://www.reactive-streams.org/）—— 可以使用**内建的转换函数**把它们的表示**与 Kotlin flow 互相转换**，从而把 flow **无缝集成**到你现有的代码里。
> 更多细节参见文档：https://kotlinlang.org/api/kotlinx.coroutines/

> [!tip] 承上启下（p556）
> 冷流与热流本身就已经是处理"随时间出现的值"的有用抽象；但**它们真正的力量来自 flow 操作符**——**下一章的主题**，操作符帮你操纵 flow，就像你已经见过的[[集合]]与[[序列]]那样。

---

## Summary 原文总结（p556）

> [!abstract] 章末总结（逐条对照复习）
> 1. 在 Kotlin 中，**flow 是一种基于协程的抽象**，让处理**随时间出现的值**成为可能。
> 2. 区分两类 flow：**热流（hot flows）** 与 **冷流（cold flows）**。
> 3. **冷流默认惰性**，并且**与单个收集者关联**；冷流用 **`flow` 构建器函数**构造。
> 4. 使用 **`emit` 函数**可以**异步地**提供值。
> 5. **Channel flow 是一种特殊类型的冷流**，允许**多个协程**通过 **`send` 函数**发射值。
> 6. **热流始终活跃**，并与**多个收集者（称为订阅者）**关联；**共享流与状态流都是热流的实例**。
> 7. **共享流**可用于**跨协程的广播式值通信**。
> 8. 共享流的订阅者收到**其订阅开始之后**的发射，以及**被该共享流 replay 的那些值**。
> 9. **状态流**可用于**在你的并发系统中管理状态**。
> 10. 状态流执行**基于相等性的合并**：**只在值真的变化时发射**，而不是"赋了多次相同的值就发射多次"。
> 11. **冷流可以通过 `shareIn` 与 `stateIn` 函数转换成热流**。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. Listing 16.1 的 `buildList` 版本输出时间戳是 3099/3107/3107，问题在哪？Flow 版（29/1100/2156）解决了什么？
> 2. Flow 的设计受什么启发？JVM 上两个流行的 Reactive Streams 实现是什么？Flow 适合哪三类场景？
> 3. 冷流与热流的定义（原文两句话）分别是什么？
> 4. 为什么 Listing 16.3 里的 `flow { emit("A") ... }` 跑起来**没有任何输出**？"冷"这个名字由此而来？
> 5. 为什么说 `emit` 像"异步的 return"？为什么可以在 `flow` 构建器里调用 `delay`？
> 6. 为什么可以安全地定义**无限** flow？`counterFlow` 什么时候才真正开始跑？
> 7. 为什么 Listing 16.5 里 "Emitting A!" 被打印了两次？这对有副作用（网络请求）的 flow 意味着什么？
> 8. 时序题：`letters` flow 构建器里 `delay(200ms)`、收集 lambda 里 `delay(500ms)`，为什么 A 与 B 相隔约 700ms？这些代码跑在几个协程上？
> 9. 取消 flow 收集的办法是什么？为什么 `emit` 本身就是一个取消点？除 `cancel()` 外还有什么办法（提示：`take`）？
> 10. 冷流的底层只有哪两个接口？各定义了哪个函数？"两个 lambda 互相调用"的三步是什么？
> 11. 为什么在 `flow` 里 `launch { emit(...) }` 会报错？报错原文是什么？
> 12. `channelFlow` 与 `flow` 的四点差异？什么情况下才该用 `channelFlow`？性能从多少 ms 降到多少 ms？
> 13. `Random.nextInt(0..10)` 与 state flow 里的 `update` 无关；但要能说出：为什么 `_counter.value++` 在 10,000 协程下只得到 4103？`update` 如何保证原子？
> 14. 为什么 `_messageFlow` 要以下划线开头、并用 `asSharedFlow()` / `asStateFlow()` 暴露只读视图？Kotlin 2.x 计划加入什么特性？
> 15. 为什么 Listing 16.10 的订阅者**没收到** 611ms 处发射的 8？怎么让它收到（`replay = 5` 的效果）？
> 16. `shareIn` 为什么要传 scope？`Eagerly` / `Lazily` / `WhileSubscribed` 三种启动策略的区别？
> 17. `stateIn` 与 `shareIn` 在**启动策略**上的差异是什么？
> 18. 什么叫 **equality-based conflation**？为什么连续两次 `turn(Direction.LEFT)` 只触发一次收集？
> 19. Listing 16.16 为什么"一条消息都收不到"？Listing 16.17 用状态流存储消息历史是怎么解决的（为什么不丢）？
> 20. 表 16.1 的六行对比（惰性/活跃、单收集者/多订阅者、全部发射/订阅后发射、可能完成/不完成、单协程/任意协程发射）能默出来吗？
> 21. 经验法则：提供服务的函数（网络请求/读数据库）应该声明成什么流？消费者可以怎么用它们？
> 22. SharedFlow 与 Channel 的核心区别（广播 vs 单播）是什么？

## 相关笔记

- [[Kotlin]]
- [[协程]]
- [[Flow]]
- [[Channel]]
- [[结构化并发]]
- [[挂起函数]]
- [[协程作用域]]
- [[序列]]
- [[集合]]
- [[第15章 结构化并发]]
- [[第17章 Flow 操作符]]


