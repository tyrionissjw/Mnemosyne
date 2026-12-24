---
title: "第17章 Flow 操作符"
source: "Kotlin in Action (2nd Edition) (Good Converted) (Sebastian Aigner, Roman Elizarov etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf"
author: "Sebastian Aigner, Roman Elizarov"
book: "Kotlin in Action 2nd"
tags:
  - 编程语言
  - Kotlin
  - 复习笔记
date: 2026-10-03
type: review-note
pages: "557-571"
status: 精读完成
rating: 核心必复习
source_chars: 25535
---

# 第17章 Flow 操作符

> [!abstract] 全章主线（p557-571）
> 第 16 章给了你 [[Flow]] 的两种形态（冷流 / 热流）；本章讲**让 flow 真正强大的东西——操作符（operators）**，用法与[[集合]]、[[序列]]的操作符高度相似：
> 1. **17.1 用 flow 操作符操纵 flow** —— 操作符分**中间（intermediate）**与**末端（terminal）**两类，与集合/序列一致。
> 2. **17.2 [[中间操作符]]：作用于上游 flow，返回下游 flow** —— [[map]]、`transform`（一对多 / 零到多）、[[take]] 家族（能**取消**上游）、`onStart`/`onEach`/`onCompletion`/`onEmpty`（生命周期钩子）、[[buffer]]（缓冲解耦）、[[conflate]]（丢弃中间值）、[[debounce]]（超时过滤）、[[flowOn]]（切换[[协程上下文]]）。
> 3. **17.3 自定义中间操作符** —— 用 `flow` 构建器 + `collect` 手写扩展函数。
> 4. **17.4 [[末端操作符]]执行上游 flow 并可能计算出一个值** —— [[collect]]、`toList`、`first`、`fold`、`launchIn` 等；框架还会提供自己的自定义操作符。
>
> **一句话记忆**：**中间操作符 = "惰性变换 + 返回新 flow"；末端操作符 = "触发执行 + 挂起直到出结果"**。`take` 会取消上游，`buffer` 解耦收发速度，`flowOn` 只影响它**上游**的执行上下文。

> [!tip] 复习路线建议
> - 先默背一张**操作符语义对比表**（`map` / `transform` / `filter` / `take` / `zip` / `onEach` …），这是派单要求的重点。
> - 中间操作符里**唯一能取消上游**的是 `take` 家族；**唯一切换上下文**的是 `flowOn`；**唯一丢中间值**的是 `conflate`。
> - 17.4 要能区分：`collect`（逐元素、挂起）vs `toList`/`first`/`fold`（算出值返回）vs `launchIn`（不挂起，交给作用域）。

---

## 章节结构概览

| 小节 | 标题 | 页码 | 一句话核心 |
|---|---|---|---|
| 17.1 | Manipulating flows with flow operators | p557 | 用操作符操纵 flow |
| 17.2 | Intermediate operators: applied to upstream, return downstream | p558 | 中间操作符：吃上游、吐下游 |
| 17.2.1 | `transform`：为每个上游元素发射任意值 | p559 | 一对一变**多对多** |
| 17.2.2 | The `take` operator family can cancel a flow | p560 | `take(n)` 收集 n 个后**取消上游** |
| 17.2.3 | `onStart` / `onEach` / `onCompletion` / `onEmpty` | p560 | 生命周期阶段钩子 |
| 17.2.4 | `buffer`：为下游缓冲元素 | p562 | 解耦上下游速度 |
| 17.2.5 | `conflate`：丢弃中间值 | p566 | 只关心最新值 |
| 17.2.6 | `debounce`：按超时过滤值 | p567 | 防抖 |
| 17.2.7 | `flowOn`：切换 flow 执行的协程上下文 | p568 | 只影响**上游** |
| 17.3 | Creating custom intermediate operators | p569 | 手写自定义中间操作符 |
| 17.4 | Terminal operators execute the upstream flow and may compute a value | p570 | 末端操作符 |
| 17.4.1 | Frameworks provide custom operators | p570 | 框架自定义操作符 |

---

## 17.1 用 flow 操作符操纵 flow（p557）

> [!abstract] 本节主线
> 上一章认识了 flow —— 让你利用 Kotlin 并发机制处理随时间到来的多个顺序值的**高层抽象**。本章讨论如何**操纵与变换（manipulate and transform）**它们。

> [!note] 本章覆盖清单（原文 "This chapter covers"，p557）
> - 用于**变换**和**处理** flow 的操作符
> - **中间操作符**与**末端操作符**
> - **构建自定义** flow 操作符

### 中间 vs 末端（与第 6 章[[序列]]完全类比，p557-558）

| 类别 | 返回值 | 是否执行 flow 的代码 |
|---|---|---|
| **中间操作符（intermediate）** | 返回**另一个、被修改过的 flow** | **不运行任何代码**（返回的 flow 仍是冷的） |
| **末端操作符（terminal）** | 返回一个**实际结果**：一个集合 / 流中的某个元素 / 一个计算值 / **或什么都不返回** | **会收集该 flow 并执行实际代码** |

> [!info] 建议复习原书图表：第 558 页 - 图 17.1 中间操作符与末端操作符的区分
> 核心结论：**中间操作符返回一个"被修改后的 flow"，末端操作符返回一个"实际结果"**——而后者是通过**执行 flow 中的代码**来做到这一点的。

> [!tip] 复习提示
> Kotlin 为集合（第 5、6 章）提供了大量操作符；**flow 也有同样的一套**。本章重点放在**flow 特有的、超出你已有知识**的操作符上。

---

## 17.2 中间操作符作用于上游 flow 并返回下游 flow（p558）

> [!abstract] 本节主线
> 中间操作符**被施加到一个 flow 上，并且自身也返回一个 flow**。为了便于描述操作符与 flow 的关系，通常用两个名字：
> - **upstream flow（上游流）**：**被施加操作符的那个 flow**
> - **downstream flow（下游流）**：**中间操作符返回的那个 flow**
>
> 而这个下游流又可以作为**下一个操作符**的上游流，如此链式延伸。

> [!info] 建议复习原书图表：第 558 页 - 图 17.2 upstream / downstream 的链式关系
> 核心结论（原文举例）：**`flow` 是 `map` 的上游；`filter` 是 `map` 的下游；`onEach` 是 `collect` 的上游**，依此类推。这两个术语描述的是"某个中间操作符在操作符链中所处的位置"。

> [!note] 关键考点
> 就像序列一样，**在 flow 上调用中间操作符不会运行任何代码：返回的 flow 是冷的（the returned flow is cold）**。

> [!warning] 原文 Note（易错点）：把中间操作符用在**热流**上会怎样？
> 你可能会疑惑：对**热流**施加中间操作符会发生什么？
> 答案是：**即便如此，你的操作符定义的行为也不会被执行，直到调用 `collect` 之类的末端操作符去订阅这个热流。**
> （即：**热流的"活跃"指的是生产端活跃，但操作符链依然要等订阅才建立**。）

> [!note] 好消息
> 序列里的**大部分中间操作符**在 Kotlin flow 里同样可用，包括最流行的 **`map`、[[filter]]、`onEach`** 等。它们的行为**与你在集合/序列上习惯的完全一致**，只是作用在 flow 的元素上。
> 本章聚焦**flow 特有的**那些。

---

## 17.2.1 为每个上游元素发射任意值：`transform` 函数（p559）

> [!abstract] 本节主线
> `map` 是**一对一**：取上游 flow，修改元素，返回一个新下游 flow —— 对上游的每个元素**发射一个新元素**给下游。
> 当你需要**一个上游元素发射多个下游元素**（甚至零个）时，用 **`transform`**：它允许你**为上游流中的每个元素，向下游流发射任意多个元素**。

### Listing 17.1 映射一个 flow（p559）

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.flow.*

fun main() {
    val names = flow {
        emit("Jo")
        emit("May")
        emit("Sue")
    }
    val uppercasedNames = names.map {
        it.uppercase()
    }
    runBlocking {
        uppercasedNames.collect { print("$it ")}
    }
    // JO MAY SUE
}
```

### Listing 17.2 变换一个 flow（p559-560）

```kotlin
import kotlinx.coroutines.flow.*

fun main() {
    val names = flow {
        emit("Jo")
        emit("May")
        emit("Sue")
    }
    val upperAndLowercasedNames = names.transform {
        emit(it.uppercase())
        emit(it.lowercase())
    }
    runBlocking {
        upperAndLowercasedNames.collect { print("$it ")}
    }
    // JO jo MAY may SUE sue
}
```

> [!note] 关键结论
> 3 个输入 → **6 个输出**（`JO jo MAY may SUE sue`）：`transform` 打破了 `map` 的"一对一"约束。

### 中间操作符语义对比表（本节 + 序列已有知识汇总）

| 操作符 | 上游:下游 元素数 | 是否可挂起 | 语义 | 备注 |
|---|---|---|---|---|
| `map` | **1 : 1** | 是（lambda 可挂起） | 把每个元素变换成另一个元素 | 与[[集合]]/`Sequence` 的 `map` 一致 |
| `transform` | **1 : 任意（0…n）** | 是 | 对每个上游元素**自行决定发射几个**值 | **flow 特有能力**，`map` 做不到 |
| `filter` | 1 : 0 或 1 | 是 | 按谓词保留/丢弃元素 | 与序列一致 |
| `onEach` | 1 : 1（**透传**） | 是 | 对每个元素**执行副作用**，然后**原样发射**给下游 | 不修改元素 |

### 便捷构建器 `flowOf`（p560）

> [!note] 关键考点
> 如果你的初始 flow 只是发射一组固定的值、然后再用操作符做变换，可以用简写构建器函数 **`flowOf`**：
> ```kotlin
> val names = flowOf("Jo", "May", "Sue")
> ```

---

## 17.2.2 `take` 操作符家族可以取消 flow（p560）

> [!abstract] 本节主线
> 第 6 章讲序列时见过的 `takeWhile` 等函数可以同样使用。值得注意的是：**当操作符指定的条件不再成立时，上游 flow 会被取消（gets cancelled），不再发射更多元素**。

### Listing 17.3 `take` 在收集 n 次发射后取消上游 flow（p560）

```kotlin
    val temps = getTemperatures()
    temps
        .take(5)       ❶
        .collect {
            log(it)
        }
}

// 37 [main @coroutine#1] 7
// 568 [main @coroutine#1] 9
// 1123 [main @coroutine#1] 2
// 1640 [main @coroutine#1] -6
// 2148 [main @coroutine#1] 7
```
❶ **5 次发射之后取消**该 flow

> [!note] 关键结论
> `getTemperatures()`（第 16 章声明的那个每 500ms 读一次传感器的**无限**冷流）被 `take(5)` 截断：**收集到第 5 个元素（2148ms）后上游被取消**，程序正常结束。
> 除了 16.2.3 学过的"取消收集者所在协程作用域"，**`take` 是另一种以受控方式（in a controlled manner）取消 flow 收集的手段**。

> [!warning] 高频考点
> **`take` 家族是中间操作符里唯一会"取消上游"的一族**——这也是它能安全处理**无限流**的原因。

---

## 17.2.3 用 `onStart`、`onEach`、`onCompletion`、`onEmpty` 挂钩 flow 的各个阶段（p560）

> [!abstract] 本节主线
> 想确认 Listing 17.3 的 flow 确实在收集 5 个元素后就完成了，可以用 **`onCompletion`** 操作符：它提供一个 lambda，在 flow **正常终止、被取消、或因异常终止**之后执行（异常处理详见**第 18 章**）。你可以**通过 lambda 的参数访问终止原因（cause）**以便进一步处理。

### 示例：正常完成 or 出错都通知用户（p560-561）

```kotlin
fun main() = runBlocking {
    val temps = getTemperatures()
    temps
        .take(5)
        .onCompletion { cause ->
            if (cause != null) {
                println("An error occurred! $cause")
            } else {
                println("Completed!")
            }
        }
        .collect {
            println(it)
        }
}
```

### 四个生命周期钩子对照表（p561）

| 操作符 | 触发时机 | 说明 |
|---|---|---|
| **`onStart`** | flow **开始被收集时**，甚至在**第一次发射之前** | 最先执行 |
| **`onEach`** | 上游 flow**每个元素被发射时**，在把它发射给下游**之前** | 做副作用，元素原样透传 |
| **`onCompletion`** | flow **正常终止 / 被取消 / 因异常终止**之后 | 通过 `cause` 参数区分（**`cause == null` 表示正常**） |
| **`onEmpty`** | flow **一个元素都没发射就终止** | 可以执行额外逻辑或**发射一些默认元素** |

### Listing 17.4 在 flow 的不同阶段执行逻辑（p561-562）

```kotlin
    flow
        .onEmpty {
            println("Nothing - emitting default value!")
            emit(0)
        }
        .onStart {
            println("Starting!")
        }
        .onEach {
            println("On $it!")
        }
        .onCompletion {
            println("Done!")
        }
        .collect()
}
```

用非空流与空流分别调用（p562）：

```kotlin
fun main() {
    runBlocking {
        process(flowOf(1, 2, 3))
        // Starting!
        // On 1!
        // On 2!
        // On 3!
        // Done!
        process(flowOf())
        // Starting!
        // Nothing - emitting default value!
        // On 0!
        // Done!
    }
}
```

> [!note] 关键结论：执行顺序 = flow 生命周期顺序
> **非空流**：`Starting!` → `On 1!` `On 2!` `On 3!` → `Done!`
> **空流**：`Starting!` → `Nothing - emitting default value!` → **`On 0!`** → `Done!`
> 注意：**`onStart` 在 `onEmpty` 之前执行**（它在第一次发射之前就跑），而 `onEmpty` 补发的默认元素 **0** 会**继续流向下游**被 `onEach` 处理。

> [!warning] 易错点：操作符在链上的**位置**决定行为
> 如果把 `onEmpty` 的调用**往链的下游挪**（例如紧贴 `collect` 之前），你就**看不到 `On 0!`** 这条消息了。
> 因为那样一来 **`onEach` 就成了 `onEmpty` 的上游** —— **上游操作符收不到下游操作符发出的元素**。
> **这些中间操作符是把元素发射到它们的"下游流"里的——方向只有一个：从上到下。**

---

## 17.2.4 为下游操作符与收集者缓冲元素：`buffer` 操作符（p562）

> [!abstract] 本节主线
> 真实应用代码常在 flow 里做重活：收集元素、或用 `onEach` 之类操作符处理时，你经常会调用**需要一些时间才能完成的挂起函数**。

### 示例设定：慢数据库 + 更慢的网络（p562-563）

```kotlin
fun getAllUserIds(): Flow<Int> {
    return flow {
        repeat(3) {
            delay(200.milliseconds) // Database latency
            log("Emitting!")
            emit(it)
        }
    }
}

suspend fun getProfileFromNetwork(id: Int): String {
    delay(2.seconds) // Network latency
    return "Profile[$id]"
}
```

> [!note] 关键考点：冷流的**默认**行为
> 开箱即用时，处理上面这种冷流，**值的生产者在收集者处理完前一个元素之前会挂起自己的工作（the producer of values suspends its work until the collector has finished processing the previous element）**。

### 不加 `buffer` 的输出（p563）

```kotlin
fun main() {
    val ids = getAllUserIds()
    runBlocking {
        ids
            .map { getProfileFromNetwork(it) }
            .collect { log("Got $it") }
    }
}

// 310 [main @coroutine#1] Emitting!
// 2402 [main @coroutine#1] Got Profile[0]
// 2661 [main @coroutine#1] Emitting!
// 4732 [main @coroutine#1] Got Profile[1]
// 5007 [main @coroutine#1] Emitting!
// 7048 [main @coroutine#1] Got Profile[2]
```

> [!note] 关键结论
> ID 的**发射**与 profile 的**请求**是**交织（intertwined）**、严格串行的：一个元素被发射后，**生产者代码不会继续**，直到下游处理完这个元素。
> 本例中**处理单个元素约需 1.2 秒**（200ms 数据库 + 约 1000ms… 原文给的表述是"处理单个元素约 1.2 秒"），三个元素总计约 **7 秒**（最后一条日志在 7048ms）。

> [!info] 建议复习原书图表：第 564 页 - 图 17.3 无缓冲时的串行交织
> 核心结论：**当 `getAllUserIds` 的 flow 发射一个元素时，生产者代码不会继续，直到下游 flow 处理完这个元素。**

### 加 `buffer(3)` 之后（p564-565）

```kotlin
fun main() {
    val ids = getAllUserIds()
    runBlocking {
        ids
            .buffer(3)
            .map { getProfileFromNetwork(it) }
            .collect { log("Got $it") }
    }
}

// 304 [main @coroutine#2] Emitting!
// 525 [main @coroutine#2] Emitting!
// 796 [main @coroutine#2] Emitting!
// 2373 [main @coroutine#1] Got Profile[0]
// 4388 [main @coroutine#1] Got Profile[1]
// 6461 [main @coroutine#1] Got Profile[2]
```

> [!note] 关键结论（注意协程编号变化）
> 加了 buffer 后：**3 次 `Emitting!` 在 304/525/796ms 一口气全部完成**（生产者不再被下游阻塞），然后收集者按自己的节奏在 2373/4388/6461ms 取得结果。
> 对比：**总耗时从 7048ms 降到 6461ms**；更重要的是**生产者提前把 3 个 ID 全部放进缓冲区**，发射与消费被**解耦（decouple）**。
> 另外注意：日志的协程号变成了 **coroutine#2（生产）** 与 **coroutine#1（收集）**两个 —— 无缓冲时两者都是 `coroutine#1`。

> [!info] 建议复习原书图表：第 565 页 - 图 17.4 buffer 解耦上下游
> 核心结论：**`buffer` 把上游 flow 的执行与下游 flow 的执行解耦**：`getAllUserIds` 返回的 flow 可以持续往缓冲区里发射，而收集者（用取到的 ID 调 `getProfileFromNetwork`）可以**按自己的速度**在元素可用时处理。

### `buffer` 的参数与背压策略（p566）

| 参数 | 说明 |
|---|---|
| `capacity`（size） | 缓冲区容量，如 `buffer(3)` |
| **`onBufferOverflow`** | 当**缓冲区容量耗尽**时的行为，三选一：见下表 |

| `onBufferOverflow` 取值 | 行为 |
|---|---|
| **`SUSPEND`** | **生产者挂起**（默认风格：等缓冲区有空位） |
| **`DROP_OLDEST`** | **丢弃缓冲区中最旧的值**，生产者**不挂起** |
| **`DROP_LATEST`** | **丢弃正要加入的最新值**，生产者不挂起 |

> [!tip] 何时加 buffer
> 尤其当**发射与处理元素所需的时间波动不定时**（例如读取并处理**大小与复杂度各异**的输入数据），在操作符链里引入 buffer 可以**提高系统吞吐**。

---

## 17.2.5 丢弃中间值：`conflate` 操作符（p566）

> [!abstract] 本节主线
> 另一种保证"生产者不被拖慢"的办法是：**干脆丢弃收集者忙不过来期间发射的所有元素**。在 Kotlin flow 里用 **`conflate`**。

### Listing 17.5 用 `conflate` 忽略中间值（p566-567）

```kotlin
    runBlocking {
        val temps = getTemperatures()
        temps
            .onEach {
                log("Read $it from sensor")
            }
            .conflate()
            .collect {
                log("Collected $it")
                delay(1.seconds)
            }
    }
}

// 43 [main @coroutine#2] Read 20 from sensor
// 51 [main @coroutine#1] Collected 20
// 558 [main @coroutine#2] Read -10 from sensor
// 1078 [main @coroutine#2] Read 3 from sensor
// 1294 [main @coroutine#1] Collected 3
// 1579 [main @coroutine#2] Read 13 from sensor
// 2153 [main @coroutine#2] Read 26 from sensor
// 2556 [main @coroutine#1] Collected 26
```

> [!note] 关键结论（对比 `conflate` 上下游的日志）
> - 上游（传感器，每 500ms 读一次）**读到了全部 5 个值**：20 / -10 / 3 / 13 / 26。
> - 下游（收集者，每次处理要 1 秒）**只收集到 3 个**：**20 → 3 → 26**，**中间被覆盖掉的 -10 与 13 被丢弃了**。
> - 与 `buffer` 类似，**`conflate` 也解耦了上游 flow 与任何下游操作符的执行**。
> - 适用判断：**当你的 flow 的值"很快就会过期"、会被后续发射的元素取代时**，conflation 能让慢收集者**只处理最新的元素**从而跟得上。

> [!warning] `buffer` vs `conflate`
> | | `buffer(capacity)` | `conflate()` |
> |---|---|---|
> | 慢下来时 | 元素**排队**，生产者最终挂起或按策略丢弃 | **直接丢弃**中间值，只留最新 |
> | 是否丢数据 | 默认**不丢**（`SUSPEND`） | **必丢**中间值 |
> | 语义 | 提高吞吐 | 只关心**最新值**（类似状态语义） |

---

## 17.2.6 按超时过滤值：`debounce` 操作符（p567）

> [!abstract] 本节主线
> 有些场景下，**等一会儿再处理 flow 里的值**会更有用。典型例子：**搜索框输入**。

### 示例：模拟用户输入（p567-568）

```kotlin
val searchQuery = flow {
    emit("K")
    delay(100.milliseconds)
    emit("Ko")
    delay(200.milliseconds)
    emit("Kotl")
    delay(500.milliseconds)
    emit("Kotlin")
}
```

> [!note] 动机
> 许多应用追求 **"instant search（即时搜索）"**：用户一边打字就能看到结果，**不需要额外按一个 Search 按钮**。
> 但如果直接收集这个 flow，**每一次按键都会发起一次新的搜索请求**。
> 常用策略是：**先等一会儿再真正开始搜索** —— 用户还在打字时不发无谓的请求，**一旦停止打字一段时间**，就自动显示结果。

### `debounce` 的用法与语义（p568）

> [!note] 精确语义（必背）
> **`debounce` 只有在上游在一段时间内没有发射任何元素（超时已过）时，才把元素发射到下游。**

```kotlin
fun main() = runBlocking {
    searchQuery
        .debounce(250.milliseconds)
        .collect {
            log("Searching for $it")
        }
}

// 644 [main @coroutine#1] Searching for Kotl
// 876 [main @coroutine#1] Searching for Kotlin
```

> [!note] 关键结论（对着时间戳推一遍）
> | 元素 | 之后停顿 | ≥250ms？ | 是否下发 |
> |---|---|---|---|
> | `"K"` | 100ms | 否 | ❌ 被后续元素取消 |
> | `"Ko"` | 200ms | 否 | ❌ |
> | `"Kotl"` | 500ms | 是 | ✅ 在 100+200+250=**550ms 左右**下发（日志 644ms） |
> | `"Kotlin"` | 之后无元素 | 是 | ✅ 在 800+250=**1050ms 左右**下发（日志 876ms） |
>
> 结果：**4 次输入只触发 2 次搜索**。

---

## 17.2.7 切换 flow 执行所在的协程上下文：`flowOn` 操作符（p568）

> [!abstract] 本节主线
> 当 flow 操作符里**用到阻塞式 IO** 或**需要与 UI 线程打交道**时，适用与常规协程相同的考量：**协程上下文决定 flow 的逻辑在哪里执行**。
> **默认：整个收集过程发生在调用 `collect` 的那个上下文里。** 但你构建的数据处理流水线可能很复杂，会希望**某些部分跑在不同的 dispatcher 或不同的协程上下文上** —— **`flowOn` 就是干这个的**，就像第 14 章学过的 **`withContext`**，它调整协程上下文。

### Listing 17.6 用 `flowOn` 切换 dispatcher（p568-569）

```kotlin
    runBlocking {
        flowOf(1)
            .onEach { log("A") }
            .flowOn(Dispatchers.Default)
            .onEach { log("B") }
            .flowOn(Dispatchers.IO)
            .onEach { log("C") }
            .collect()
    }
}

// 36 [DefaultDispatcher-worker-3 @coroutine#3] A
// 44 [DefaultDispatcher-worker-1 @coroutine#2] B
// 44 [main @coroutine#1] C
```

> [!warning] 高频易错点：`flowOn` **只影响上游**
> **`flowOn` 只影响上游 flow 的 dispatcher** —— 即**在 `flowOn` 调用之前**的那个 flow（以及其间的所有中间操作符）。**下游 flow 完全不受影响**，因此这个操作符也被称为 **context preserving（保持上下文）**。
> 落到本例：
> | 日志 | 由哪个 `flowOn` 决定 | 实际跑在 |
> |---|---|---|
> | **A** | 其后的 `flowOn(Dispatchers.Default)` | `DefaultDispatcher-worker-3` |
> | **B** | 其后的 `flowOn(Dispatchers.IO)` | `DefaultDispatcher-worker-1`（IO 池） |
> | **C** | **不受前面任何 `flowOn` 影响** | `main`（即 `runBlocking` 的上下文 = `collect` 所在的上下文） |

---

## 17.2 中间操作符语义总表（17.2.1–17.2.7 汇总）

> [!abstract] 一表速查（派单要求的语义对比表）

### A. 原文本章明确讲解的中间操作符

| 操作符 | 上游:下游 | 是否可挂起 | 语义 | 关键副作用 / 考点 | 页码 |
|---|---|---|---|---|---|
| `map` | 1 : 1 | 是 | 把每个元素变换成另一个元素 | 与序列一致；`it.uppercase()` 例 | p559 |
| `transform` | **1 : 任意（0…n）** | 是 | 对每个上游元素自行决定发射几个值 | `map` 做不到的"一对多" | p559 |
| `onEach` | 1 : 1（透传） | 是 | 对每个元素执行副作用后**原样**发给下游 | 位置决定是否能看到下游补发的元素 | p560 |
| `take(n)` / `takeWhile` | 1 : 1（**截断**） | — | 收集 n 个（或条件失效）后**取消上游** | 唯一能取消上游的中间操作符家族 | p560 |
| `onStart` | 1 : 1 | 是 | **收集开始时**（首次发射前）执行 | 生命周期最先 | p561 |
| `onCompletion` | 1 : 1 | 是 | flow 正常/取消/**异常**终止后执行 | `cause == null` 表示正常 | p561 |
| `onEmpty` | 0 : **0 或 n** | 是 | 流空时执行逻辑 / **发射默认值** | 补发的元素会流向下游 | p561 |
| `buffer(capacity)` | 1 : 1 | — | 引入缓冲区，**解耦**上下游速度 | `onBufferOverflow`：`SUSPEND`/`DROP_OLDEST`/`DROP_LATEST` | p562 |
| `conflate()` | 1 : 1（**丢中间值**） | — | 收集者忙时丢弃中间元素，只留最新 | 适合"值很快过期"的流 | p566 |
| `debounce(timeout)` | n : m（**按停顿过滤**） | — | 上游**停顿超过 timeout** 才把该元素下发 | 搜索框防抖，4 次输入 → 2 次搜索 | p567 |
| `flowOn(context)` | 1 : 1 | — | 切换**上游**执行的协程上下文 | **context preserving**：不影响下游 | p568 |

### B. 序列同源、flow 中可直接使用的常用中间操作符

> [!info] 说明
> 原文 p558 明确说明：**序列的大部分中间操作符在 flow 里同样可用，包括最流行的 `map`、`filter`、`onEach`，行为与集合/序列上完全一致**。下表含 **`zip`** 等派单点名要求掌握的操作符；**其中 `zip`、`drop`、`distinctUntilChanged`、`scan`、`flatMapConcat` 等在本次语料（p557-571）中未出现专门讲解**，语义依据 kotlinx.coroutines 通用行为补充，**原文此处未展开，复习时以官方 API 文档为准**。

| 操作符 | 上游:下游 | 语义 | 与[[集合]]/[[序列]]版本的差异 |
|---|---|---|---|
| `filter` | 1 : 0/1 | 按谓词保留元素 | lambda 可**挂起** |
| `zip` | **n + m : min(n,m)** | **两两配对**：把两个流的第 i 个元素组合成一个元素，任一方结束则结束 | 序列版同步；flow 版**异步等待双方各自的下一个元素** |
| `drop(n)` | n : n−m | 丢弃前 n 个 | 同序列 |
| `distinctUntilChanged()` | n : n−重复 | 过滤掉**连续重复**的值 | 同序列；常与[[StateFlow]]的 conflation 语义对照 |
| `flatMapConcat` | 1 : n（**串行**展开） | 把每个元素展开成一个 flow，**按顺序**拼接 | 无序列对应 |
| `flatMapMerge` | 1 : n（**并发**展开） | 展开为多个 flow 并**并发**收集 | 无序列对应 |
| `scan` | n : n(+初值) | 累积中间结果（带初值的"前缀归约"） | 序列有 `scan`，flow 同样可用 |
| `withIndex` | n : n | 包装成 `IndexedValue` | 同序列 |

> [!note] 中间操作符的三条通性（贯穿全节）
> 1. **惰性**：调用中间操作符**不执行任何代码**，返回的 flow 仍然是**冷的**。
> 2. **方向性**：元素只会从**上游流向下游**；上游操作符**收不到**下游补发的元素（见 17.2.3 的 `onEmpty` 位置实验）。
> 3. **对热流同样成立**：即使施加在热流上，**也要等末端操作符（如 `collect`）订阅后才开始执行**。

---

## 17.3 创建自定义中间操作符（p569）

> [!abstract] 本节主线
> 协程库自带了大量操作符；那么它们**内部是怎么工作的**，你又如何**创建自己的自定义中间操作符**？
> **一般规律：一个中间操作符同时充当"收集者"与"发射者"** —— 它**从上游 flow 收集元素**，执行**变换、副作用或其他自定义行为**，然后**把新元素发射到下游 flow**。

### 实现套路（p569）

> [!note] 关键考点（三步）
> 1. 用 **`collect`** 从上游 flow 收集元素；
> 2. 用 **`flow` 构建器函数**创建一个新的下游 flow；
> 3. **只在 flow 构建器内部**对上游调用 `collect` → **保证这个操作符仍然是冷的**：只有外部对你的操作符返回的 flow 调用 `collect` 时，才会触发对上游 flow 的收集。

### 示例：`averageOfLast(n)` —— 最近 n 个元素的平均值（p569）

```kotlin
fun Flow<Double>.averageOfLast(n: Int): Flow<Double> =
    flow {
        val numbers = mutableListOf<Double>()
        collect {
            if (numbers.size >= n) {
                numbers.removeFirst()
            }
            numbers.add(it)
            emit(numbers.average())
        }
    }
```

像任何其他中间操作符一样使用（p569-570）：

```kotlin
fun main() = runBlocking {
    flowOf(1.0, 2.0, 30.0, 121.0)
        .averageOfLast(3)
        .collect {
            print("$it ")
        }
}
// 1.0 1.5 11.0 51.0
```

> [!note] 关键结论（逐项验算，务必会算）
> | 输入 | 窗口 | 输出 |
> |---|---|---|
> | 1.0 | [1.0] | **1.0** |
> | 2.0 | [1.0, 2.0] | **1.5** |
> | 30.0 | [1.0, 2.0, 30.0] | **11.0** |
> | 121.0 | [2.0, 30.0, 121.0]（`removeFirst()` 丢掉 1.0） | **51.0** |
>
> 要点：自定义操作符写成 **`Flow<T>` 上的扩展函数**，返回 `Flow<R>`；内部状态（`numbers`）在**每次 collect 时重新创建**，符合冷流语义。

> [!tip] 补充（原文 p570）
> Kotlin 协程库里的**大多数标准操作符都遵循类似的模式**，只是通常还会为**性能优化**添加额外代码（让多个链式操作符执行得更高效）。
> **这纯粹是实现细节**——这些优化**完全发生在底层，不改变你代码的行为**。

---

## 17.4 末端操作符执行上游 flow 并可能计算出一个值（p570）

> [!abstract] 本节主线
> 中间操作符把 flow 变换成另一个 flow，**但它们自己不执行任何代码**——执行由**末端操作符**触发。
> 末端操作符要么**计算出一个值或一组值**，要么**仅仅触发 flow 的执行**（执行其中指定的计算与副作用）。

### `collect` 与 `onEach` 的等价关系（p570）

> [!note] 关键考点
> 你已经见过最常见的末端操作符 **`collect`**：它提供有用的简写——**指定一个会在 flow 每个元素上执行的 lambda**。
> 现在学了中间操作符后可以推断：**`collect { ... }` 等价于在调用无参 `collect()` 之前先调 `onEach`：**

```kotlin
fun main() = runBlocking {
    getTemperatures()
        .onEach {
            log(it)
        }
        .collect()
}
```

### 末端操作符的两条通性（p570）

| 通性 | 说明 |
|---|---|
| **总是挂起函数** | 因为末端操作符**负责执行上游 flow** |
| **可能取消上游** | 调用 `collect` **总是挂起，直到整个 flow 被收集完**（或直到调用 `collect` 的协程作用域被取消）；而 `first` / `firstOrNull` 之类**在收到一个元素后就能取消上游**，正如 17.2.2 里中间操作符的做法 |

### 只要单个读数：`first` / `firstOrNull`（p570）

```kotlin
fun main() = runBlocking {
    getTemperatures()
        .first()
}
```

> [!note] 关键结论
> 如果你只关心温度传感器的**一次**读数，用 **`first`** 末端操作符或其兄弟函数 **`firstOrNull`** 取得单个值——它们**拿到元素后就取消上游**（对无限流尤其重要）。

### 末端操作符对比表（含常用补充）

> [!info] 说明
> 下表 **`collect` / `first` / `firstOrNull`** 为原文本节明确讲解；**`toList`、`fold`、`launchIn`** 等派单点名的操作符**在本次语料 p557-571 中未出现专门讲解**，按 kotlinx.coroutines 通用行为补充，**复习时以官方 API 文档为准**。

| 末端操作符 | 返回值 | 是否挂起 | 语义 | 是否取消上游 |
|---|---|---|---|---|
| `collect { }` | `Unit` | **挂起直到收集完** | 对每个元素执行 lambda | 否（除非作用域被取消） |
| `collect()`（无参） | `Unit` | 挂起 | 只触发执行，元素处理交给上游的 `onEach` | 否 |
| `first()` / `firstOrNull()` | 单个元素（无元素时 `first` 抛异常 / `firstOrNull` 返回 `null`） | 挂起 | 取第一个元素 | **是**（拿到就取消） |
| `toList()` / `toSet()` | `List<T>` / `Set<T>` | 挂起直到流结束 | 收集全部元素成集合 | 否（需流能结束） |
| `fold(initial) { }` / `reduce { }` | 单个累积值 | 挂起直到流结束 | 归约（fold 带初值 / reduce 不带） | 否 |
| `count()` | `Int` | 挂起 | 元素个数 | 否 |
| `single()` / `singleOrNull()` | 单个元素 | 挂起 | 期望**恰好一个**元素，否则报错 / 返回 null | 部分实现会提前取消 |
| `launchIn(scope)` | `Job` | **不挂起** | 在给定 `CoroutineScope` 上**启动**收集，立即返回 `Job` | 否（可用返回的 Job 取消） |

> [!warning] `collect` vs `launchIn`（高频对比）
> - **`collect`**：**挂起**当前协程直到流结束 —— 用在已经处于挂起上下文的地方。
> - **`launchIn(scope)`**：**不挂起**，它把收集**交给一个新建的协程**，返回 `Job` 供你取消 —— 用在**不能挂起**的场合（例如在非挂起函数里启动收集）。
> - 二者都能通过**取消**来停止收集（前者取消所在协程，后者取消返回的 `Job`）。

---

## 17.4.1 框架提供自定义操作符（p570-571）

> [!abstract] 本节主线
> Kotlin 生态中的**某些框架也提供与 flow 的直接集成**，并暴露**自定义操作符与转换函数**。

> [!note] 例子：Jetpack Compose / Compose Multiplatform（p571）
> - 来源：**Google 的 Android UI 框架 Jetpack Compose** 及其兄弟项目 **JetBrains 的 Compose Multiplatform**。
> - 能力：允许你把 Kotlin flow 转换成 **`State` 对象** —— UI 框架机制用它来**触发用户界面的重组（recomposition）**，重绘发生变化的元素。
> - 函数：**`collectAsState`**。
> - **就像状态流一样，Compose 的 `State` 对象也要求一个初始值**；你可以把它设为 **`null` 表示"没有值"**。

```kotlin
@Composable fun TemperatureDisplay(temps: Flow<Int>) {
    val temperature = temps.collectAsState(null)
    Box {
        temperature.value?.let {
            Text("The current temperature is $it!")
        }
    }
}
```

> [!tip] 承上启下（p571）
> Flow 是你"基于协程的工具箱"里一个强大的补充，你已经看到它如何帮你写出**优雅地处理随时间到来的值**的代码。
> **下一章**将审视：**错误如何在基于协程的应用中传播与处理**，并更仔细地看看**如何测试你的并发代码**。

---

## Summary 原文总结（p571）

> [!abstract] 章末总结（逐条对照复习）
> 1. **中间操作符**用于把 flow 变换成其他 flow；它们**作用于上游 flow、返回下游 flow**。**中间操作符是冷的**——在末端操作符被调用之前不会被执行。
> 2. **序列可用的大部分中间操作符，也可以直接用于 flow**。flow 还提供额外的中间操作符，让你能：做变换（**`transform`**）、管理 flow 执行的上下文（**`flowOn`**）、以及在 flow 执行的特定阶段运行代码（**`onStart`、`onCompletion`** 等）。
> 3. **末端操作符（如 `collect`）运行 flow 的代码**，或者在热流的情况下**负责订阅该 flow**。
> 4. **你可以通过"在另一个 flow 构建器里收集一个 flow、并发射变换后的元素"来构建自己的操作符。**
> 5. 若干外部框架，如 **Jetpack Compose** 与 **Compose Multiplatform**，提供与 Kotlin flow 的直接集成。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 中间操作符与末端操作符在"返回值"和"是否执行 flow 代码"上的区别？
> 2. 什么是 upstream flow / downstream flow？图 17.2 的链式关系怎么描述？
> 3. 把中间操作符施加到**热流**上，行为什么时候才执行？（原文 Note）
> 4. `map` 与 `transform` 的元素数比例差异？`transform` 能做什么 `map` 做不到的事？
> 5. `flowOf("Jo","May","Sue")` 用在什么场合？
> 6. `take(5)` 之后上游 flow 会怎样？除了 `take`，还有什么办法停止收集（16.2.3）？
> 7. `onStart` / `onEach` / `onCompletion` / `onEmpty` 各自的触发时机？`onCompletion` 的 `cause` 参数怎么判断正常/异常？
> 8. Listing 17.4 里，把 `onEmpty` 挪到 `collect` 之前会发生什么？为什么看不到 `On 0!`？
> 9. 无 `buffer` 时，生产者和收集者的执行关系是什么？加上 `buffer(3)` 后，两组日志时间戳和协程号有什么变化？
> 10. `onBufferOverflow` 的三个取值 `SUSPEND` / `DROP_OLDEST` / `DROP_LATEST` 分别什么意思？
> 11. `conflate()` 与 `buffer()` 的区别？Listing 17.5 里上游读到 5 个值、下游只收集到 3 个，被丢掉的是哪两个？
> 12. `debounce(250ms)` 对 `"K"/"Ko"/"Kotl"/"Kotlin"`（停顿 100/200/500ms）会下发哪几个？为什么？
> 13. `flowOn` 影响的是上游还是下游？Listing 17.6 里 A/B/C 分别跑在哪个 dispatcher 上？为什么叫 context preserving？
> 14. 自定义中间操作符的三步套路是什么？为什么必须在 `flow` 构建器内部才对上游 `collect`？
> 15. `averageOfLast(3)` 对 `flowOf(1.0, 2.0, 30.0, 121.0)` 的输出是什么？逐项验算。
> 16. `collect { }` 等价于哪两个调用的等价形式？
> 17. 末端操作符为什么"总是挂起函数"？`first()` 为什么会取消上游？
> 18. `collect` 与 `launchIn` 在"是否挂起、返回值、如何取消"上的区别？
> 19. Compose 的 `collectAsState(null)` 把 flow 转成了什么？为什么需要初始值？
> 20. 中间操作符的三条通性（惰性、方向性、对热流同样成立）能口述吗？

## 相关笔记

- [[Kotlin]]
- [[协程]]
- [[Flow]]
- [[StateFlow]]
- [[SharedFlow]]
- [[Channel]]
- [[结构化并发]]
- [[挂起函数]]
- [[序列]]
- [[集合]]
- [[第15章 结构化并发]]
- [[第16章 Flow]]

