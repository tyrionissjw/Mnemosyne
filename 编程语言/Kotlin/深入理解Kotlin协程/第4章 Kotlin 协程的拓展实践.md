---
title: "第4章 Kotlin 协程的拓展实践"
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
pages: "63-86"
status: 精读完成
rating: 核心必复习
source_chars: 23237
---

# 第4章 Kotlin 协程的拓展实践

> [!abstract] 本章主线
> 第 3 章给了「原材料」（基础设施/简单协程），本章要**用这些原材料去仿造其他语言的协程 API**，从而把「Kotlin 协程设计的独到之处」体会出来。四条主线：
> 1. **4.1 序列生成器** —— 先**仿 Python 的 Generator**（`generator { start -> ... yield(...) }`，用 `sealed class State` 维护 `NotReady/Ready/Done` 三态），再对照**标准库的 `sequence { }`（`SequenceScope` + `@RestrictsSuspension`）**；
> 2. **4.2 Promise 模型** —— 先做**设计对比**（`async/await` 的两个关键字 vs Kotlin 一个 `suspend` 同时具备两种语义），再**仿 JavaScript 的 `async/await`** 用 `suspend` + `Continuation` 实现一套 Promise；
> 3. **4.3 Lua 风格的协程 API** —— 先实现**非对称 API**（`create/resume/yield`，自己维护状态机），再在其上**实现对称 API**（`transfer`，调度权可交给任意协程）；
> 4. **4.4 再谈协程概念** —— 回到定义：**简单协程 vs 复合协程**，并总结**复合协程的实现模式**。
>
> **一句话记忆**：复合协程 = **状态机 + 作用域（Receiver）+ 完成回调（completion）** 三件套；所谓「复合」，就是在简单协程外面**包一层自己维护的状态机作用域**。

> [!tip] 复习路线建议
> - 本章**全部是代码驱动**，复习时请按「**接口定义 → 状态定义 → 作用域/Receiver → 协程创建 → 挂起函数 → 恢复函数 → 完成回调**」这条固定顺序去默画，三个案例（Generator / Promise / Lua）**骨架完全一样**。
> - 最关键的通用结论在 4.4.2：**复合协程的实现模式**——先把本章三个案例各读一遍，最后再回到 4.4 看总结，会豁然开朗。
> - 章首那句话是全章纲领：**「Kotlin 协程虽然被我们归类为『无栈非对称』，但这并不是绝对的，我们完全可以基于 Kotlin 的基础设施实现『有栈对称』的协程」**——4.3.2 的对称 API 就是对这句话的兑现。

---

## 本章结构概览

| 小节 | 标题 | 页码 | 一句话核心 |
|---|---|---|---|
| — | 第 4 章引言：为什么要复合协程 | p61 | 简单协程 API 只够框架设计者用，需要构建上层 API |
| 4.1 | 序列生成器 | p62 | 「序列」是结果，「生成器」是过程 |
| 4.1.1 | 仿 Python 的 Generator 实现 | p62 | `State` 三态 + `GeneratorIterator` 兼作作用域与 completion |
| 4.1.2 | 标准库的序列生成器介绍 | p66 | `sequence { }` / `SequenceScope` / `@RestrictsSuspension` |
| 4.2 | Promise 模型 | p67 | 最常见、最易上手的协程实现 |
| 4.2.1 | `async/await` 与 `suspend` 的设计对比 | p68 | 一个 `suspend` 同时含 `async` 与 `await` 两种语义 |
| 4.2.2 | 仿 JavaScript 的 `async/await` 实现 | p69 | 用 `suspend` + `Continuation` 造 Promise |
| 4.3 | Lua 风格的协程 API | p71 | 教科书式 API 的 Kotlin 版复刻 |
| 4.3.1 | 非对称 API 的实现 | p72 | `create` / `resume` / `yield` + 自己维护状态机 |
| 4.3.2 | 对称 API 的实现 | p77 | `transfer`：把调度权交给任意协程 |
| 4.4 | 再谈协程概念 | p81 | 回到定义 |
| 4.4.1 | 简单协程与复合协程 | p81 | 基础设施 vs 业务封装 |
| 4.4.2 | 复合协程的实现模式 | p82 | 状态机 + 作用域 + 完成回调 |
| 4.5 | 本章小结 | p83 | — |

---

## 正文

### 第4章 Kotlin 协程的拓展实践（p61）

> [!abstract] 章首引言要点（p61）
> 1. **「尽管都离不开挂起和恢复，但不同语言的不同实现风格的 API 在使用上有很大的差别。」**
> 2. **「Kotlin 协程虽然被我们归类为『无栈非对称』，但这并不是绝对的，我们完全可以基于 Kotlin 的基础设施实现『有栈对称』的协程，也可以在 Kotlin 中仿造其他语言常见的协程实现提供类似的协程 API。」**
> 3. **为什么需要本章**：「通过第 3 章的介绍，大家了解了协程可以挂起和恢复，但对于**协程如何使用**可能仍然倍感疑惑，这是因为 **Kotlin 的基础设施作为标准库的一部分，能够创建出来的简单协程仅仅提供了刚好足够且灵活的 API 供上层框架设计者使用**；换言之，如果我们想要将 Kotlin 协程应用于开发实践中，**还需要构建足够友好的上层 API，这就是复合协程**。」
> 4. **本章目标**：「在这一章中，我们将尝试用 Kotlin 的基础设施来构建**各种常见风格的复合协程**，以使大家进一步体会 Kotlin 协程设计的独到之处，也为后续 Kotlin 协程框架的设计和应用奠定基础。」

> [!info] 语料说明
> 本章引言与 **4.1 序列生成器 的开头、4.1.1 仿 Python 的 Generator 实现的开篇与代码清单 4-1** 位于 **p61-62**，落在片段 `kt004_043_062.txt` 的尾部；本笔记已将该部分一并纳入，保证 4.1 / 4.1.1 从头完整。

#### 4.1 序列生成器（p62）

> [!note] 核心考点：「序列」与「生成器」是两件事
> **「序列生成器实际上包含了『序列』和『生成器』两部分。对于使用者而言，作为结果的『序列』更重要；而对于 API 的设计者而言，作为过程的『生成器』的实现才是关键。」**
>
> | 视角 | 关注点 |
> |---|---|
> | **使用者** | 迭代出来的**序列**（结果） |
> | **API 设计者** | **生成器**的挂起/恢复过程（机制） |
>
> **本节目标**：**通过仿写 Python 的 Generator 来熟悉简单协程的用法，同时也理解标准库中的序列生成器的实现机制。**

##### 4.1.1 仿 Python 的 Generator 实现（p62）

> [!note] 回顾 Python Generator 的特征
> 「前面我们讲到 Python 有 Generator 特性，即**在函数中调用 `yield` 就可以将当前函数挂起，并将 `yield` 的参数作为此次调用该函数得到的迭代器的下一个元素**。」
> **「由于调用 `yield` 时只能挂起所在函数，无法实现函数的嵌套挂起，因而被称为『无栈』的协程实现。我们完全可以利用 Kotlin 的简单协程来实现这样的特性。」**

**代码清单 4-1：Generator 实现的使用效果（p62）**

```kotlin
val nums = generator { start: Int ➔
    for (i in 0.. 5) {
        yield(start + i)
    }
}
val gen= nums(l0)
for (j in gen) {
    println(j)
```

> [!note] 用法拆解（三层结构）
>
> | 层级 | 代码 | 说明 |
> |---|---|---|
> | ① 创建「生成器工厂」 | `val nums = generator { start: Int -> ... }` | **通过 `generator` 函数来得到一个新的函数 `nums`** |
> | ② 传入「种子」得到序列 | `val gen = nums(10)` | **调用这个函数并传入一个整型参数，即可得到一个整型的序列生成器** |
> | ③ 迭代 | `for (j in gen)` | 每次取下一个元素 |
>
> **元素来源**：**「序列的元素通过 `yield` 函数的参数来指定，该函数为挂起函数，调用时会立即挂起，待序列生成器读取该元素后，再次尝试获取下一个元素时恢复执行。」**

> [!info] 建议复习原书图表：第 62 页 - 图 4-1 生成器执行过程
> 核心结论：该图展示 **`yield` 挂起 → 外部读取 → 恢复执行 → 再次 `yield`** 的**交替时序**（图中刻度 0/5/10/…/55 对应 `start + i` 的取值）；结论是**生成器的「推进」完全由外部迭代器的 `next()` 驱动**，即**恢复调用是由消费者触发的**。

> [!note] 「种子」参数的设计意图（原书注释）
> **「这里 `nums` 函数的参数类型不一定是整型，它的作用主要是为使用者提供一个序列生成的『种子』，以得到不同的序列。如果你愿意，你也可以将它改成其他类型。」**

**① 接口定义：代码清单 4-2（p63）**

```kotlin
interface Generator<T> {
    operator fun ite rator(): Iterator<T>
}
fun <T> generator(block  suspend Generat orScope <T>. (T) ➔ Unit ): ( T ) ➔ Generator<T> {
    return { parameter : T ➔ Generator!mpl(block, parameter)
    }
```

> [!note] `generator` 的返回值形态（易错点）
> **「这样看来，`generator` 函数应当基于它的参数来返回一个返回 `Generator` 类型的函数」** —— 即 `generator(...)` 的返回类型是 **`(T) -> Generator<T>`**（一个**函数**），而不是 `Generator<T>` 本身。
>
> | API | 返回 | 调用方式 |
> |---|---|---|
> | `generator { ... }` | **`(T) -> Generator<T>`**（工厂函数） | `nums(10)` 才得到生成器 |
> | 标准库 `sequence { ... }` | **直接就是迭代器/序列** | 见 4.1.2 |
>
> （OCR 说明：`ite rator` / `Generat orScope` / `Generator!mpl` 中的空格与 `!` 为 OCR 噪声，对应 `iterator` / `GeneratorScope` / `GeneratorImpl`；`➔` 为 `->`；代码**缺少收尾大括号**，语料缺失不补写。）

**② 内部状态：代码清单 4-3（p63）**

```kotlin
sealed class State {
    class NotReady (val continuati on: Continuat ion<Unit>) : State()
    class Ready <T> (val continuat i on : Continuation<Unit>, val nextValue : T) :
    State()
    ob ject Done : St at e ()
```

> [!note] 三态定义（必背）
> **`Generator` 有个迭代器，调用迭代器的 `hasNext` 和 `next` 都将触发对下一个元素的获取，挂起的逻辑自然也应当属于该迭代器的内部状态。**
>
> | 状态 | 含义 | `Continuation` 的作用 |
> |---|---|---|
> | **`NotReady`** | **下一个元素尚未就绪**，通常是**挂起后尚未恢复执行**时的情况；此时由于生成器函数尚未执行，**后续是否存在新元素仍然未知，需要恢复执行之后确定** | **记录了当前生成器挂起的位置，用于后续恢复生成器的执行** |
> | **`Ready`** | **恢复执行后，再次遇到 `yield` 调用产生新元素时进入该状态，此时生成器挂起** | 同上 |
> | **`Done`** | **生成器已经执行完毕，无新元素产生** | — |

> [!info] 建议复习原书图表：第 64 页 - 图 4-2 状态流转关系
> 核心结论：**`NotReady --resume--> Ready --next()取走元素--> NotReady`** 构成主循环，**协程体执行完 → `Done`**；结论是**「元素是否可用」这个对外语义，被翻译成了一个内部三态状态机**，而状态机的每次跃迁都由一次 `Continuation` 的恢复调用驱动。

**③ 迭代器：代码清单 4-4（p63-64）**

```kotlin
class Generatoriterator<T>(
    private val block : suspend Gene ratorScope<T>.(T) -¾ Unit,
    private val parameter: T
) : GeneratorScope<T>, Iterator<T>, Continuation<Any? > {
    overr ide val context : CoroutineContext = EmptyCo r outineContext
    private var state : State
    init {
        val coroutineBlock: suspend GeneratorScope < T >.( ）➔ U n it = ｛叭ock(paramete r ) }
        val start = co routineBlock . createCoroutine (t his, t his)
        st at e = State. Not Ready(start)
    }
}
```

> [!note] 本小节最重要的结论：`GeneratorIterator` 一身兼三职
> **「该生成器的定义颇有代表性，在后续的框架设计中我们会频繁遇到这样的结构」**——
>
> | 角色 | 实现方式 | 作用 |
> |---|---|---|
> | **返回值（结果载体）** | **`GeneratorIterator` 的泛型参数 `T` 即为元素类型** | **「对于存在结果的协程，一定存在相应的泛型参数声明」** |
> | **状态机（completion）** | **`GeneratorIterator` 实现 `Continuation` 接口**，自身即可**作为协程执行完成之后回调的 `completion` 参数传入**，进而**监听协程的完成情况**；本例中**协程体即为 `generator` 函数的参数（函数类型）**，用作协程的创建和启动，**执行完成之后通过回调可实现生成器的状态流转** | `resumeWith` → `state = State.Done` |
> | **作用域（Receiver）** | **`GeneratorIterator` 实现 `GeneratorScope` 接口**，可以**作为协程体的 Receiver**，令协程体获得相应的扩展函数；本例中 **`GeneratorScope` 中声明了 `yield` 方法用于生成器执行时挂起并生成新元素** | 协程体内可直接 `yield(...)` |
>
> 注意 `createCoroutine(this, this)`：**两个参数都是 `this`** —— 第一个 `this` 是 **Receiver**（`GeneratorScope<T>`），第二个 `this` 是 **completion**（`Continuation<Any?>`）。

> [!warning] `init` 块里的关键点
> - `coroutineBlock` 把 `block(parameter)` 包成一个**无参的 `suspend GeneratorScope<T>.() -> Unit`**（把「种子」参数固化进去）；
> - `createCoroutine` **只创建不启动**，返回的 `start` 被存进 **`State.NotReady(start)`**；
> - 因此**真正的启动被推迟到第一次 `hasNext()`/`next()` 调用** —— 这就是「**懒（lazy）**」序列的由来。

**④ 挂起函数：代码清单 4-5 `yield` 的定义（p65）**

```kotlin
class Generatorlterator<T> (...) :... {
    override suspend fun yield(value: T) = suspendCoroutine<Unit> {
        continuation ➔
    }
    state = when(state) {
        is State.NotReady ➔ State.Ready(continuation, value)
        is State. Ready<*> ➔
        throw IllegalStateException("Cannot yield while ready.")
        State.Done
        一
        throw IllegalStateException("Cannot yield while done.")
    }
```

> [!note] `yield` 的三条要点
> 1. **「`yield` 的作用就是生产新元素，并挂起生成器，因此它一定是一个挂起函数」**；
> 2. **「为方便后续恢复执行，我们将当前挂起点的 `Continuation` 保存于状态中，并将当前状态设置为 `Ready`」**；
> 3. **状态合法性检查**：`Ready` 状态下再 `yield` → `IllegalStateException("Cannot yield while ready.")`；`Done` 状态下 `yield` → `IllegalStateException("Cannot yield while done.")`。

> [!note] 核心论述：状态机是复合协程实现的核心逻辑（必背）
> **「在函数的实现中，我们对当前状态进行了判断，这也是复合协程实现的一个核心逻辑：状态机。无论是何种场景下的协程，都将会有挂起、恢复、结束等相对应的状态需要维护，同时在有对应的事件到达时也需要完成状态的转移。根据不同场景的需要，状态转移在必要时也需考虑原子性。本例中，生成器仅限于单线程使用，因此无需进行并发设计，直接对状态进行判断流转即可。」**
>
> → 三个要点：**① 状态要覆盖挂起/恢复/结束；② 事件到达时转移状态；③ 多线程场景要考虑转移的原子性**（本例单线程，跳过）。

**⑤ 恢复与完成：代码清单 4-6 Generator 的其他状态流转（p65-66）**

```kotlin
cl.ass Generatoriterator<T>(...) :
... {
    private fun resume() {
        when(val currentState = state) {
            is State.NotReady ➔ currentState.continuation.resume(Unit)
        }
    }
    override fun hasNext (): Boolean {
        resume()
        return state -::t= State . Done
    }
    override fun next(): T {
        return when(val currentState = state) {
            is State.NotReady
            今｛
                resume()
                return next()
            }
            is State. Ready<*> ➔ {
                state= State.NotReady(currentState.continuation)
                (currentState as State.Ready<T>).nextValue
            }
            State.Done
            ➔ throw IndexDutOfBoundsException ("No value left .")
        }
    }
    overr ide fun resumeWith(result: Result<Any?>) {
        state= State.Done
        result.getDrThrow()
```

> [!note] 读法拆解（按状态分支）
>
> | 成员 | 逻辑 |
> |---|---|
> | `resume()` | **只在 `NotReady` 时**执行 `currentState.continuation.resume(Unit)`；其他状态什么都不做 |
> | `hasNext()` | 先 `resume()`，**然后判断 `state != State.Done`** |
> | `next()` | **`NotReady`** → `resume()` 后**递归调用 `next()`**（推进直到产生元素或结束）；**`Ready`** → **先把状态改回 `NotReady(currentState.continuation)`，再返回 `nextValue`**；**`Done`** → 抛 `IndexOutOfBoundsException("No value left.")` |
> | `resumeWith(result)` | **协程体执行完毕的回调**：`state = State.Done`，然后 `result.getOrThrow()`（把协程体里的异常抛出来） |
>
> 原书总结：**「其中恢复事件由 `hasNext` 和 `next` 两个函数调用触发，如果恢复事件到达时是 `NotReady` 状态，立即恢复执行直到生成器内部再次挂起或者完成，此时进入 `Ready` 状态（见 `yield` 的实现），完成后调用 `resumeWith` 并将状态转为 `Done`。」**

> [!warning] OCR 说明（代码清单 4-6）
> `cl.ass` 应为 `class`；`state -::t=` 应为 `state !=`；`今｛` 应为 `-> {`；`IndexDutOfBoundsException` 应为 `IndexOutOfBoundsException`；`getDrThrow` 应为 `getOrThrow`；`overr ide` 应为 `override`。**代码按语料原样保留未修改。**

> [!note] 至此 Generator 实现完成 —— 小结这张「复合协程骨架图」
> ```
> generator(block)  ──► (T) -> Generator<T>        // 工厂函数，固化种子参数
> GeneratorIterator<T> : GeneratorScope<T>, Iterator<T>, Continuation<Any?>
>     ├─ context = EmptyCoroutineContext            // 无拦截器、无名字
>     ├─ state : State                              // NotReady / Ready / Done
>     ├─ init { createCoroutine(this, this) }       // Receiver=自己, completion=自己
>     ├─ yield(value) = suspendCoroutine { ... }    // 挂起点：存 Continuation + 转 Ready
>     ├─ resume()/hasNext()/next()                  // 消费者驱动的恢复调用
>     └─ resumeWith(result)                         // 完成回调：转 Done
> ```

##### 4.1.2 标准库的序列生成器介绍（p66）

> [!note] 定位
> **「Kotlin 标准库中提供了类似的生成器实现，通常我们也称它为『懒』序列生成器。」**

**代码清单 4-7：标准库中的序列生成器的使用（p66-67）**

```kotlin
val sequence= sequence {
    yield(l)
    yield(2)
    yield(3)
    yield(4)
    yieldAll(listOf(l,2,3,4))
}
for(element in sequence){
    println(element)
```

> [!note] 与自制 Generator 的对比（原书明确列出两个不同点）
>
> | 对比项 | 自制 `generator { }` | 标准库 `sequence { }` |
> |---|---|---|
> | **参数** | 接收**函数类型参数**，这个参数**即为序列生成器的执行体，实际上也就是协程体** | 同（也是函数类型的协程体） |
> | **`yield`** | 生产单个元素 | **作用与 Generator 中的实现完全一致** |
> | **批量生产** | 无 | **不同之处：支持批量生产元素的函数 `yieldAll`** |
> | **返回值** | **返回的仍然是一个函数**，调用时允许传入一个参数作为**「种子」**来得到不同的迭代器 | **调用后返回的结果直接就是迭代器了**（无种子参数） |

> [!note] 标准库里的特殊地位（必背）
> **「序列生成器是 Kotlin 标准库当中唯一基于简单协程设计实现的复合协程 API」**，在一些相对简单的场景下可以直接使用它来构建序列。

**代码清单 4-8：使用序列生成器实现 Fibonacci 序列（p67）**

```kotlin
val fibonacci = sequence {
    yield(ll) // first Fibonacci number
    var current= ll
    var next= ll
    while (true) {
        yield(next) // next Fibonacci number
        next+= current
        current= next - current
    }
}
fibonacci. take (10). forEach (: : println)
```

> [!note] 要点
> - **「我们得到的 `fibonacci` 实际上就是一个迭代器，迭代结果就是 Fibonacci 序列。在本例中，我们通过 `take(10)` 来取其前 10 个元素并输出。」**
> - 注意 `while (true)` 是**安全的**：因为序列是**懒**的，不取就不会无限执行。
>
> （OCR 说明：`yield(ll)` / `var current= ll` / `var next= ll` 中的 `ll` 为数字 `11` 的误识别；`: : println` 应为 `::println`。代码按语料原样保留。）

> [!warning] 重要联结点：`@RestrictsSuspension`（回到 3.1.3）
> **「顺带提一句，`sequence` 函数的参数的 Receiver 是 `SequenceScope`，这个类被注解 `RestrictsSuspension` 标注，表示所有以 `SequenceScope` 为 Receiver 的扩展挂起函数内部都只能调用自己的挂起函数，也就是说在序列生成器的协程体内能够调用的挂起函数只有 `yield` 和 `yieldAll`。」**
> → **这就是为什么 `sequence { delay(1000) }` 编不过**：`delay` 是外部的挂起函数，被 `@RestrictsSuspension` 挡掉了（参见 [[第3章 Kotlin 协程的基础设施]] 3.1.3）。

#### 4.2 Promise 模型（p67）

> [!note] 定位
> **「Promise 模型（或者说 `async/await`）是目前最常见也最容易理解和上手的协程实现。」**
> **本节同样通过对它的实现，来加深读者对 Kotlin 协程相关特性的认识和理解。**

##### 4.2.1 `async/await` 与 `suspend` 的设计对比（p68）

> [!note] `async/await` 的关键点：把函数分成两种
> 「我们前面讨论 `async/await` 的设计时提到 **`async` 函数内部可以对符合 Promise 协议的异步回调进行 `await`，使得异步逻辑变成了同步代码**。这实际上也是目前主流语言中最受欢迎的一种协程实现，**它的关键点就在于将函数分为两种**：
>
> | 类别 | 能力 |
> |---|---|
> | **普通函数** | **只能够调用普通函数，不存在协程的挂起和恢复逻辑** |
> | **`async` 函数** | **既可以调用普通函数，也可以调用 `async` 函数，且可以将回调通过 `await` 同步化** |
>
> **「`async` 和 `await` 各司其职，实现了协程的挂起和恢复的逻辑，开发者在接触这两个关键字时几乎没有任何上手成本。」**

> [!note] 本节核心结论：一个 `suspend` 同时具备 `async` 和 `await` 两种语义
> **「我们再来看看 Kotlin 的 `suspend` 函数。把前面描述 `async` 函数的内容用 `suspend` 替换之后，我们发现几乎完全适用，也就是说 `suspend` 本身包含了 `async` 的语义；而我们又知道 `suspend` 函数通过隐式传入的 `Continuation` 参数来完成异步回调的同步化，因此它实际上也包含了 `await` 的语义。在实践中，`suspend` 究竟扮演了何种角色，要看分析的角度。」**

**代码清单 4-9：`suspend` 与 `async/await` 的对比（p68）**

```kotlin
fun main() {
    suspend { //... <D
        val user = getUser ()
        println(user)
    }.startCoroutine(completion)
}
suspend fun getUser() : User = suspendCoroutine { //... @
```

> [!note] 代码清单 4-9 的读法（同一处 `suspend`，两种身份）
>
> | 位置 | 相对于谁 | 扮演的角色 | 理由 |
> |---|---|---|---|
> | **① 处 `suspend {}`**（修饰协程体） | **相对于协程体内部** | **`async`** | 它标记了「这里面可以挂起」 |
> | **① 处 `suspend {}`**（修饰协程体） | **相对于 `completion`** | **`await`** | **因为 `completion` 需要等待它执行完并返回结果** |
> | **② 处 `suspend fun getUser()`** | **相对于 `suspendCoroutine` 函数（也是挂起函数）的调用** | **`async`** | 表明自己是一个可挂起的函数 |
> | **② 处 `suspend fun getUser()`** | **从返回结果来讲** | **`await`** | 调用方可以直接拿到异步结果 |

**代码清单 4-10：`suspend` 在不同场景下的作用（p69）**

```kotlin
suspend fun getUser() : User {
    return getUserlocal () ?: getUserRemote ()
}
suspend fun getUserRemote () : User = suspendCoroutine {
}
suspend fun getUserlocal () : User? = suspendCoroutine {
```

> [!note] 代码清单 4-10 的读法
> **「`getUser` 函数可以调用后面的两个挂起函数，这里 `suspend` 充当了 `async` 的角色；`getUser` 直接返回了异步的结果 `User`，这里 `suspend` 扮演了 `await` 的角色。」**

> [!note] 总结（背下来）
> **「从函数的分类上来讲，`suspend` 确定了它的身份，类似于 `async`；从函数的返回结果上来讲，`suspend` 允许返回异步的结果，又类似于 `await`。」**
>
> | 维度 | `suspend` 对应 |
> |---|---|
> | **函数分类 / 身份** | **`async`**（能调用挂起函数） |
> | **返回结果** | **`await`**（直接得到异步结果） |

> [!warning] 原书的客观评价（含作者立场，必看）
> **「不得不说 Kotlin 协程在关键字设计上是用了心思的，Kotlin 协程的基础设施为我们提供了足够的想象空间和发挥的可能，不管你想要什么风格的复合协程 API，几乎都可以基于 Kotlin 协程的基础设施完成。不过客观地讲，Kotlin 协程的设计复杂度和学习曲线远高于其他语言的 `async/await` 实现，如果只是单纯用来同步化异步回调，后者明显更合适，但 Kotlin 协程能做的远不止这些。也正是因为这一点，Kotlin 协程的设计者 Roman 认为 Kotlin 协程实际上更像 Quasar 而不是 JavaScript 或者 C# 的 `async/await`。」**
>
> → 与 [[第3章 Kotlin 协程的基础设施]] 3.5.1 中 Roman Elizarov 的 StackOverflow 回答**互相印证**（Kotlin 更像 Quasar，而不像 C#/JS 的 future/promise-based 协程）。

##### 4.2.2 仿 JavaScript 的 `async/await` 实现（p69）

> [!note] 目标与选型
> **「用 Kotlin 协程实现类似 `async/await` 的复合协程并不是一件困难的事情。我们以 Retrofit 为例」** —— 把 Retrofit 的**回调式** `Call<T>` 转成 **`async { await { ... } }`** 的同步写法。

**① 接口定义：代码清单 4-11（p69）**

```kotlin
i nterface GitHubApi {
    @GET("users ／扛og i n }" )
    fun getUserCallback(@Pat h("l ogin") l ogi n: St ring): Call<User>
}
```

> [!note] 目标效果：代码清单 4-12（p70）
> ```kotlin
> async {
>     val user = await { githubApi. getUserCallback ("bennyhuo") }
>     println(user)
> }
> ```
> **「实现这样的效果，只需要定义 `async` 函数，用来启动协程，并且提供一个 `AsyncScope`」**

**② `async` 的实现：代码清单 4-13（p70）**

```kotlin
interface AsyncScope
fun async(
    context: CoroutineContext = EmptyCoroutineContext,
    bloc k: suspend AsyncScope. () ~ Unit
) {
    val completion= AsyncCoroutine(context)
    bloc l<. .startCoroutine(completion, completion)
}
class AsyncCoroutine(override val context: CoroutineContext = EmptyCoroutineContext):
Continuation<Unit>, AsyncScope {
    overr ide fun resumeWith(result: Result<Unit>) {
        result. getOrThrow()
    }
}
```

> [!note] 拆解（与 4.1.1 的 Generator 骨架对照）
>
> | 组成 | 写法 | 说明 |
> |---|---|
> | **作用域** | `interface AsyncScope`（**空接口**） | **「`AsyncScope` 接口是作用域，它只有一个作用，就是约束 `await` 函数的调用位置，确保只能在 `async` 函数启动的协程内部调用」** |
> | **完成回调兼作用域实现** | `class AsyncCoroutine : Continuation<Unit>, AsyncScope` | **「`async` 启动的协程不需要返回值，因此作为 `completion` 存在的 `AsyncCoroutine` 没有泛型参数」** |
> | **启动** | `block.startCoroutine(completion, completion)` | 两个参数都是 `completion`（**Receiver = `AsyncScope` 实现，completion = `Continuation<Unit>`**） |
> | **异常传播** | `result.getOrThrow()` | 协程体内的异常在这里被抛出 |
> | **上下文** | `context: CoroutineContext = EmptyCoroutineContext` 作为 `async` 的参数 | **「我们在本节的实现过程中预留了协程上下文作为 `async` 函数的参数，因此也可以为 `async` 启动的协程指定一个合适的拦截器来实现线程切换」** |

**③ `await` 的实现：代码清单 4-14（p70-71）**

```kotlin
suspend fun <T> AsyncScope. await (block: () ➔ Cal l<T>) = suspendCoroutine<T> {
    conti.nuation ➔
    val call = block()
    call.enqueue(object : Callback<T>{
        override fun onFailure(call: Call<T>, t: Throwable) {
            continuation.resumeWithException(t)
        }
        override fun onResponse(call: Call<T>, response: Response <T>) {
            if (response . isSuccessful) {
                response. body() ?. let (continuation : : resume)
                ?: continuation.resumeWithException(NullPointerException())
            } else {
                continuation . resumeWi thException(HttpException(response))
            } )
```

> [!note] `await` 的四条分支（回调 → 挂起函数的标准翻译模板）
>
> | Retrofit 回调 | 转成 `Continuation` 的什么调用 |
> |---|---|
> | `onFailure(call, t)` | **`continuation.resumeWithException(t)`** |
> | `onResponse` 且 **`response.isSuccessful`** 且 **`response.body()` 非空** | **`continuation.resume(body)`**（通过 `response.body()?.let(continuation::resume)`） |
> | 响应成功但 **body 为空** | **`continuation.resumeWithException(NullPointerException())`**（`?:` 分支） |
> | **响应不成功** | **`continuation.resumeWithException(HttpException(response))`** |
>
> **「回调转协程使用 `suspendCoroutine`」** —— 这是把**任意回调式 API 包装成挂起函数**的通用范式。

> [!note] 泛型参数的分布（易错点）
> **「`async` 启动的协程不需要返回值，因此作为 `completion` 存在的 `AsyncCoroutine` 没有泛型参数，而 `await` 有个泛型参数 `T` 作为回调的结果类型。」**
> → `async` 是 `Continuation<Unit>`；`await` 是 `suspend fun <T>`。

> [!note] 本例为什么**没有**专门定义状态机？（原书明确说明）
> **「至此，`async/await` 实现完毕。由于它内部的状态非常简单，只有被封装的回调的完成状态，因而我们没有专门提供状态机的定义。」**
> **「在本书后续的探讨过程中，我们为 Kotlin 的协程引入了取消处理、异常处理等逻辑，彼时 `async` 启动的协程的状态机就显得至关重要了。」**
> → 对比 4.1.1 的 Generator（**必须**三态）与 4.3.1 的 Lua 风格（**必须**四态）：**状态机的复杂度取决于你要对外暴露多少控制能力**（是否能 `yield`、是否能 `resume`、是否可取消）。

> [!info] 与官方框架的对比提示
> **「当然，Kotlin 官方协程框架最终的 `async` API 与本节的实现略有不同，大家也可以仔细对比这二者的设计差异，体会 Kotlin 协程框架 API 的设计意图（参见 5.3.4 节）」** —— 关键差异在于：官方的 `async` **返回一个 `Deferred<T>`（有返回值）**，而本节的 `async` **只启动、不返回**。

> [!warning] OCR 说明（4.2.2 各清单）
> `bloc l<.` 应为 `block.`，`~ Unit` 应为 `-> Unit`，`Cal l<T>` 应为 `Call<T>`，`conti.nuation` 应为 `continuation`，`resumeWi thException` 应为 `resumeWithException`，`overr ide` 应为 `override`，`@Pat h` / `l ogi n` / `St ring` 为空格噪声。**代码按语料原样保留未修改。**

#### 4.3 Lua 风格的协程 API（p71）

> [!abstract] 本节主线
> 先抛出一个「缺失感」：**「我们在讨论 Kotlin 协程时，总是说创建了一个简单协程，但却没有看到有哪个类或者对象具体与之对应。」**
> 再给出答案：**「在之前复合协程设计的案例中，我们总是把协程的状态机封装在协程的完成回调 `Continuation` 实例中，随着后续案例的逐步展开，大家就会发现这个实例也会因提供各种协程的能力封装而被当作 Kotlin 的复合协程本身（参见 5.2 节对 `Job` 的讨论）。」**
> → 这句话是 **4.4.1「简单协程 vs 复合协程」** 与第 5 章 **`Job`** 的**概念伏笔**，务必记住。

> [!note] 为什么要仿 Lua
> **「Lua 的 API 比较直接，创建一个协程就好像我们在 Java 中创建了一个线程一样，只需提供一个函数，并得到一个协程的控制类来控制协程的执行（参见 2.3.2 节）。Lua 的协程 API 是比较经典的实现，我们同样可以基于 Kotlin 的简单协程来实现这样一套 API，以此来进一步加深对非对称与对称协程的概念的认识和理解。」**

##### 4.3.1 非对称 API 实现（p71）

> [!note] 与 Lua 的差别
> **「非对称 API 正是 Lua 标准库协程 API 的做法，不同之处在于 Lua 是动态类型语言，因此参数类型无须指定。我们在实现 Kotlin 的版本时需要明确协程的参数和返回值类型」**

**代码清单 4-15：非对称协程 API 的使用效果（p72）**

```kotlin
val producer = Coroutine. create<Unit, Int> (Dispatcher O) {
    for (i in 0.. 3) {
        print1n("serfd $i")
        yie1d(i)
    }
    200
}
val consumer = Coroutine.create<Int, Unit>(Dispatcher()) { param: Int ➔
    println("start $param")
    for (i in 0.. 3) {
        val value= yield(Unit)
        println("receive $value")
    }
}
while (producer.isActive && co nsumer.isActive){
    val r'esul t = producer . res ume (Un 江）
    consu 11er.resume(result)
```

> [!note] 用法要点（对照 Lua 的 `create/resume/yield`）
>
> | 要点 | 说明 |
> |---|---|
> | **创建** | **通过 `Coroutine` 的伴生对象的函数 `create` 来创建协程，参数为协程体**；**协程体的参数类型和返回值类型由泛型参数指定**（`Coroutine.create<P, R>`：`P` = 参数类型，`R` = 返回值类型） |
> | **返回值** | **`create` 的返回值主要用来控制协程的执行**；**结合前面的案例，我们不难想到它就是封装了协程状态机的实例，我们也习惯于将这个实例作为协程的完成回调** |
> | **`yield`** | **类似于序列生成器中 `yield` 的作用，将当前协程挂起并将它的参数作为协程这一次 `resume` 调用的返回值** |
> | **状态观察** | **可以通过调用 `isActive` 来观察协程的状态是否已经执行完** |
> | **第一个参数** | `Dispatcher()` —— 传入**协程上下文**（本例中用于提供调度/拦截器） |
>
> （OCR 说明：`print1n` = `println`，`yie1d` = `yield`，`serfd` 疑为 `send`，`r'esul t` = `result`，`res ume` = `resume`，`Un 江` = `Unit`，`consu 11er` = `consumer`，`Dispatcher O` = `Dispatcher()`。代码按语料原样保留。）

**代码清单 4-16：协程的状态（p72-73）**

```kotlin
sealed class Status {
    class Created(val continuation: Continuation<Unit>): Status()
    class Yielded<P> (val continuation: Continuation <P>) : Status()
    class Resumed<R> (val continuation: Continuation <R>) : Status()
    object Dead: Status()
```

> [!note] 四态定义（必背，注意 `P` / `R` 的方向容易搞反）
>
> | 状态 | 含义 | 泛型参数含义 |
> |---|---|---|
> | **`Created`** | **表示协程创建之后不会立即执行，需要等待 `resume` 函数的调用** | `Continuation<Unit>`（启动用） |
> | **`Yielded`** | **表示协程内部调用 `yield` 函数之后挂起** | **泛型参数 `P` 表示协程的参数类型**；**该类型并非 `yield` 函数的参数类型（`resume` 函数的返回值类型），而是 `resume` 函数的参数类型（`yield` 函数的返回值类型）**，**用 `P` 来指代也是取 Parameter 之意** |
> | **`Resumed`** | **表示协程外部调用 `resume` 函数之后协程继续执行** | **泛型参数 `R` 表示协程的返回值类型，与 `Yielded` 的泛型参数恰好相反，该类型是 `yield` 的参数类型**；**`R` 取 Result 之意** |
> | **`Dead`** | **表示协程已经执行完毕** | — |
>
> → 记忆口诀：**`Yielded<P>` 存的是「等下次 `resume` 给我 `P`」的续体；`Resumed<R>` 存的是「等下次 `yield` 还我 `R`」的续体。**

> [!info] 建议复习原书图表：第 73 页 - 图 4-3 Lua 风格的协程 API 状态转移示意
> 核心结论：**状态的转移与前文中提到的类似，这里的 `Yielded` 等价于之前的 `Suspended`，调用 `yield` 函数之后协程即进入挂起状态**；图中展示了 `yield`/`resume` 驱动下 `Created → Resumed → Yielded → Resumed → … → Dead` 的闭环。
> → 与第 2 章 2.3.2 的 Lua 四状态（CREATED / SUSPENDED / RUNNING / DEAD）**一一对应**：`Yielded ≡ Suspended`，`Resumed ≡ Running`。

**代码清单 4-17：协程的作用域定义（p73）**

```kotlin
interface CoroutineScope<P, R> {
    val parameter: P?
    suspend fun yield(value : R): P
```

> [!note] 作用域的两个成员
> - **`parameter` —— 是协程体启动时的参数**（所以类型是 `P?`，创建时为 `null`，`resume` 时才赋值）；
> - **`yield(value: R): P`** —— **挂起函数**：**传入 `R`（产出值），返回 `P`（下一次 `resume` 传进来的参数）**。
>
> → 这一对签名把「`resume` 的参数 ↔ `yield` 的返回值」「`yield` 的参数 ↔ `resume` 的返回值」的**交叉关系**用类型系统表达清楚了（对比 2.3.2 的 Lua API）。

**代码清单 4-18：协程的描述类定义（p74）**

```kotlin
class Coroutine<P, R> (
    override val context: CoroutineContext = EmptyCoroutineContext,
    private val block: suspend CoroutineScope<P, R>.(P) ➔ R
): Continuation<R> {
    companion object {
        fun <P, R> create(
            context: CoroutineContext = EmptyCoroutineContext,
            block: suspend CoroutineScope<P, R>. (P) ➔ R
        ): Coroutine<P, R> {
            return Coroutine(context, block)
        }
    }
    private val scope= object : CoroutineScope<P, R>{
        override var parameter: P? = null
        override suspend fun yield(value: R): P
        = suspendCoroutine { continuation ➔ }
    }
    privcte val status: AtomicReference<Status>
    val isActive: Boolean
    get() = status. get( ）千 Status.Dead
    init {
        val coroutineBlock: suspend CoroutineScope<P, R>. () ---) R = {
            lllock(parameter!!)
        }
        val start= coroutineBlock.createCoroutine(scope , this )
        status = AtomicReference(Status.Created(start))
    }
```

> [!note] 两个「为什么」（原书明确解释，都是考点）
>
> | 设计 | 原因 |
> |---|---|
> | **不直接让 `Coroutine` 实现 `CoroutineScope`，而是在内部创建一个匿名内部类 `scope`** | **「为了避免协程外部对协程进行 `yield` 调用」** —— 只把 `scope` 作为协程体的 Receiver 传进去，外部拿不到它，就调不了 `yield` |
> | **`status` 用 `AtomicReference<Status>` 而不是普通字段** | **「不同于生成器的协程案例，我们对于 `status` 的定义用到了 `AtomicReference`，这是为了确保状态机的流转在并发环境中仍然能够保证原子性」** |
>
> → 这两点正是 4.1.1 中「状态转移在必要时也需考虑原子性」那句话的**落地**：**Generator 单线程用 → 普通字段；Lua 风格协程要跨线程 `resume` → `AtomicReference`。**

> [!note] 其余要点
> - `isActive` 的实现：**`status.get() != Status.Dead`**；
> - `init` 中 `coroutineBlock` 把 `block(parameter!!)` 包成无参版本，`createCoroutine(scope, this)` —— **Receiver = `scope`，completion = `this`（`Coroutine` 自己，因为它是 `Continuation<R>`）**；
> - `create` 只是 `Coroutine(context, block)` 的工厂（伴生对象里的静态工厂）。

**代码清单 4-19：`yield` 函数的实现（p75）**

```kotlin
private val scope= object : CoroutineScope<P, R> {
    override suspend fun yield(value: R): P = suspendCoroutine {
        continuation ➔
    }
}
val previousStatus = status.getAndUpdate {
    when(it) {
        is Status.Create d ➔ throw IllegalStateException("Never started!")
        is Status.Yielde d <*> ➔ throw IllegalStateException("Already yielded!")
        is Status. Resumed<*> ➔ Status.Yielded(continuation)
        Status.Dead 今 throw IllegalStateException("Already dead!")
    }
}
(previousStatus as? Status.Resumed<R>) ?.continuation?.resume(value)
```

> [!note] `yield` 的三段逻辑（必背）
>
> | 步骤 | 逻辑 |
> |---|---|
> | **① 状态转移** | 调用 **`status.getAndUpdate`** —— **「接收一个参数为上一个状态的函数，并要求返回新的状态」**；**「如果执行后更新状态时发现状态已经改变，该函数可能会被执行多次」**（CAS 语义） |
> | **② 合法性检查** | **「调用 `yield` 执行挂起时，当前状态一定要是 `Resumed` 状态，否则就是非法状态」**：`Created` → `IllegalStateException("Never started!")`；`Yielded<*>` → `"Already yielded!"`；`Dead` → `"Already dead!"`；**只有 `Resumed<*>` → 新状态 `Status.Yielded(continuation)`** |
> | **③ 交还结果** | **「此时我们可以通过 `previousStatus` 获取到上一个状态，如果它确实是 `Resumed`，就调用它的 `continuation.resume`，来恢复此前恢复执行当前协程的协程（也就是其他协程中对当前协程的 `resume` 函数的调用返回并继续执行）」** —— 即 `(previousStatus as? Status.Resumed<R>)?.continuation?.resume(value)` |
>
> → 这一句是**「非对称」最本质的代码体现**：`yield` 把结果交给的，**正是上一个 `resume` 我的那个续体**，而不是任意第三方。

> [!warning] OCR 说明（代码清单 4-18 / 4-19）
> `privcte` 应为 `private`；`status. get( ）千` 应为 `status.get() !=`；`lll ock` 应为 `block`；`---)` 应为 `->`；`Create d` / `Yielde d` / `Resumed<*>` 中的空格为 OCR 噪声；`今` 应为 `->`。**代码按语料原样保留未修改。**

**代码清单 4-20：`resume` 函数的实现（p75-76）**

```kotlin
class Coroutine<P, R> (.. . ): Continuation<R> {
    suspend fun resume(value: P) : R = suspendCoroutine {
        continuation ➔
        val previousStatus = status.getAndUpdate {
            when(it) {
                is Status.Created ➔ {
                    scope.parameter= value
                    Status.Resumed(continuation)
                }
                is Status.Yielded<*> ➔ {
                    Status.Resumed(continuation)
                }
                is Stat u s.Resumed<*> ➔ throw IllegalStateException("Already resumed!")
                Status . Dead-> throw IllegalStateException("Already dead!")
            }
        }
        when(previousStatus){
            is Status.Created ➔ previousStatus . continuation.resume(Unit)
            is Status.Yielded<＊＞➔ (previousStatus as Status.Yielded<P>) .continuation.resume(value)
        }
    }
}
```

> [!note] `resume` 的两条合法入口（原书明确列出）
> **「外部调用 `resume` 恢复执行该协程时，当前状态可能为」**：
>
> | 前置状态 | 含义 | `resume` 做什么 |
> |---|---|---|
> | **`Created`** | **协程只是创建，并未启动** | **先把 `scope.parameter = value` 存下来（作为协程体参数）**，然后 `previousStatus.continuation.resume(Unit)` 启动 |
> | **`Yielded`** | **协程执行时挂起** | `(previousStatus as Status.Yielded<P>).continuation.resume(value)` —— **把 `value` 交给 `yield` 的返回值** |
> | `Resumed` | 已在运行 | `IllegalStateException("Already resumed!")` |
> | `Dead` | 已结束 | `IllegalStateException("Already dead!")` |
>
> **「流转状态时，调用 `status` 持有的 `Continuation` 对象的恢复调用来执行协程即可。」**

> [!warning] 关键细节：`resume` 自己也是 `suspend fun`
> 注意签名：**`suspend fun resume(value: P): R`** —— 因为**外部 `resume` 之后，要一直等到目标协程再次 `yield`（或结束）才能拿到返回值 `R`**，所以它本身就是一个挂起函数，内部用 `suspendCoroutine` 拿到自己的 `Continuation` 存进 `Status.Resumed(continuation)`，等目标协程 `yield` 时用 `continuation.resume(value)` 把它唤醒。
> → 这就是 4.3.1 的**对称式（对偶）设计**：**`yield` 与 `resume` 互为对方的「挂起—恢复」**。

**代码清单 4-21：协程完成时的状态转移（p76-77）**

```kotlin
class Coroutine<P, R> (...): Continuation<R> {
    override fun resumeWith(result: Result<R>) {
        val previousStatus = status.getAndUpdate {
            when(it) {
                is Status. Created ➔ throw IllegalStateException("Never started!")
                i s Status. Yielded<*> ➔ throw IllegalStateException("Already yielded! ")
                is Status.Resumed<*> ➔ { Status.Dead }
                Status.Dead ➔ throw IllegalStateException("Already dead!" )
            }
        }
        (previousStatus as? Status.Resumed<R>) ?. continuation?. resumeWith (result)
    }
}
```

> [!note] 完成回调的语义
> **「这里很容易理解，调用时协程一定已经开始执行，并且不能是挂起状态（`Yielded`），最终状态流转为 `Dead`，并将执行权还给最后一次调用它的 `resume` 函数的外部协程。」**
> → 即：**协程体的返回值 `R`（或异常）通过 `resumeWith(result)` 交还给「最后一次 `resume` 我的那个续体」**。

> [!note] 4.3.1 收尾结论（必背）
> **「本例中，用以承载协程的各项能力的类 `Coroutine` 作为协程的描述类，它的对象指代了一个复合协程的实例。至此，Lua 风格的非对称协程 API 完成。」**
> → 呼应 2.2.1 里「**协程的描述类**」这个概念：**它就是那个「创建时返回的、能控制协程调用流转的实例」的类型**。

##### 4.3.2 对称 API 实现（p77）

> [!abstract] 本节主线：对称 = 非对称 + 一个「特权协程」当控制中心
> **「如果要实现对称协程，那么意味着协程可以任意、平等地传递调度权。传递过程中，调度权转出的协程需要提供目标协程的对象及参数，目标协程应处于挂起状态等待接收调度权，中间应当有一个控制中心来协助完成调度权的转移。」**
>
> **控制中心需要具备的能力（两条）**：
> 1. **在当前协程挂起时接收调度权**；
> 2. **根据目标协程对象来完成调度权的最终转移**。
>
> **「这个控制中心显然可以是一个能够恢复（当前协程挂起时）和挂起（传递调度权给目标协程时）执行的协程，因此对称 API 可以直接基于 4.3.1 节的非对称 API 来实现，只需要『提拔』一个特权协程作为控制中心即可。」**
> → 这正是对第 2 章 2.2.2「**非对称 + 第三方分发中心 = 对称**」的**代码实现**。

**代码清单 4-22：使用对称协程 API 创建协程（p77-78）**

```kotlin
object SymCoroutines {
    val coroutine©: SymCoroutine<Int> = SymCoroutine.create<Int> {
        param: Int->
        println("coroutine-0 $param")
        var result= transfer(coroutine2, 8)
        println ("coroutine-0 1 $result")
        result= transfer(Sy11Coroutine.main, Unit)
        println("coroutine-0 1 $result")
    }
    val coroutine!: SymCoroutine<Int> == SymCoroutine . create {
        param: Int
        一
        println("coroutine-1 $param")
        val result== transfer(coroutine8, 1)
        println("coroutine-1 1 $result")
    }
    val coroutine2: SymCoroutine<Int> = SymCoroutine.create {
        param: Int 今
        p 记ntln("coroutine-2 $param")
        var result= transfer(coroutinel, 2)
        p 亡ntln("coroutine-2 1 $result")
        result= transfer(coroutine0, 2)
        println("coroutine-2 2 $result")
    }
}
```

> [!note] 要点
> **「我们创建了三个对称协程，协程体内部可以通过调用 `transfer` 来完成调度权转移。」**

> [!warning] OCR 说明（代码清单 4-22）
> 语料中协程名被严重破坏：`coroutine©` = `coroutine0`、`coroutine!` = `coroutine1`、`coroutine8` = `coroutine0`、`coroutinel` = `coroutine1`、`Sy11Coroutine` = `SymCoroutine`、`p 记ntln` / `p 亡ntln` = `println`、`==` 应为 `=` / `->`。**代码按语料原样保留未修改。**
> 按语义还原后的**调度权转移链**大致为（**推断，语料图注不清**）：
> `main --transfer(c2,3)--> c2 --transfer(c1,2)--> c1 --transfer(c0,1)--> c0 --transfer(c2,8)--> c2 --transfer(c0,2)--> c0 --transfer(main,Unit)--> main`。

**代码清单 4-23：对称协程的执行入口（p78）**

```kotlin
SymCoroutine.main {
    println("main 0")
    val result= transfer(SymCoroutines.coroutine2, 3)
    println("main end $result")
}
```

> [!note] 执行入口的两个要点
> 1. **「特权协程即 `SymCoroutine.main` 背后的协程，它控制着协程的调度权转移，因而也可以称为控制中心。我们提前将其实例化用于承载程序的主控制流程，通过调用它的 `transfer` 将调度权转移给 `coroutine2`，进而开始了对称协程的调度权的转移过程。」**
> 2. **「由于对称协程需要在自身协程体执行完之前将调度权传出以示执行完成，因此最终调度权又会回到控制中心，程序退出。」**

> [!info] 建议复习原书图表：第 78 页 - 图 4-4 对称协程调度权转移示意图
> 核心结论：图中 `main` / `c0` / `c1` / `c2` 之间由若干条 `transfer(...)` 箭头相连，展示**调度权在多个协程之间任意、平等地转移**；结论是**对称协程的每个协程体在结束前都必须把调度权 `transfer` 出去，最终必然会回到控制中心 `main`，程序才退出**——这是对称协程与「直接 return」最大的不同。

**① `transfer` 的声明：代码清单 4-24（p79）**

```kotlin
interface SymCoroutineScope<T> {
    suspend fun <P> transfer(symCoroutine: SymCoroutine<P>, value: P): T
```

> [!note] 泛型参数与「无返回值」（易错点）
> - **泛型参数 `T` 为对称协程的参数类型**；
> - **`transfer` 函数的泛型参数 `P` 则是目标协程的参数类型**；
> - **「需要注意的是，不同于非对称协程，对称协程自身的定义决定了它不存在返回值」** —— 所以协程体类型是 `suspend SymCoroutineScope<T>.(T) -> Unit`（返回 `Unit`）。
> → 为什么？因为**协程体的「返回值」是通过 `transfer` 交出去的**，它自己永远不会正常 `return` 一个结果给调用者。

**② 描述类与入口：代码清单 4-25（p79-80）**

```kotlin
class SymCoroutine<T>(
    override val context: CoroutineContext = EmptyCoroutineContext,
    private val block: suspend SymCoroutineScope<T>. (T) ➔ Unit
) : Continuation<T> {
    companion object {
        lateinit var main: SymCoroutine<Any?>
        suspend fun main(
            block: suspend SymC o routine Scope<Any? >. （）➔ Unit
        ) {
            SymCoroutine<Any?> {
                叭ock()
            }.also {
                main= it
            }.start(Unit)
        }
        fun <T> create(
            context: CoroutineContext = EmptyCoroutineContext,
            叭ock: suspend SymCoroutineScope<T>. (T) ➔ Unit
        ): SymCoroutine<T> {
            return SymCoroutine (context, block)
        }
    }
    val isMain: Boolean
    get() = this = main
}
```

> [!note] 要点
> - **「调用 `SymCoroutine.main` 时创建一个特权协程作为控制中心，并将其赋值给属性 `main`，以便其他协程在需要时将调度权归还。」**
> - `main` 用 **`lateinit var`** 保存，类型 `SymCoroutine<Any?>`；
> - `isMain` 通过**引用相等**（`this === main`）判断当前协程是不是控制中心。

> [!note] 调度权如何「转出」：用内部非对称协程的 `yield`
> **「接下来我们需要思考下当前协程如何将调度权转出。由于当前协程本质上是由特权协程启动的协程，因此它只需要通过调用内部的非对称协程的 `yield` 来挂起自己，调度权自然就回到了特权协程，特权协程只需要读取它自己的 `resume` 的返回值即可得到目标协程对象及参数。因此 `yield` 的参数类型定义如下」**：
> ```kotlin
> class Parameter<T>(val coroutine: SymCoroutine<T>, val value : T)
> ```
> → **`Parameter<T>` 就是「目标协程 + 给它的参数」的打包**，它作为 `yield` 的参数（= 内部非对称协程的返回值 `R`）传给特权协程。

**③ 内部非对称协程：代码清单 4-26（p80-81）**

```kotlin
class SymCoroutine<T>(...) : Continuation<T> {
    private val coroutine= Coroutine<T, Pa rameter<*»(context) {
        Parameter(this@SymCoroutine, suspend {
            叭ock(body, it)
            if(this@SymCorout ine.isMain) Unit
            孔se {
                throw IllegalStateException("SymCoroutine cannot be dead ." )
            }
        } () as T)
    }
    over r ide fun res umeWith (result: Result<T>) {
        t hrow IllegalSt ate Exce ption("SymCorout i ne can not be dead! ")
    }
    s us pend fun start(val ue : T) {
        coroutine . resume(value)
    }
```

> [!note] 那个「暧昧」的 `Parameter(this@SymCoroutine, ...)`（原书自问自答，考点）
> **「对于内部的非对称协程而言，`yield` 函数的参数类型 `Parameter<T>` 自然就是它的返回值类型，因此我们看到协程体内构造了一个 `Parameter` 的实例。不过请大家留意这个对象的参数，这个写法实际上是非常暧昧的：我们知道 `Parameter` 构造时参数应为目标协程和目标协程的参数，但我们在此处把目标协程设定为了自己。这是为什么呢？」**
>
> **答案（三层推理）**：
> 1. **这是该协程执行完后的最后一行代码**；
> 2. **回想对称协程「在执行完成之前必须交出调度权」的规定**，很容易想到**这段代码只会被特权协程执行**；
> 3. **这一点也在第二个参数的 Lambda 表达式调用中体现出来了** —— **第二个参数实际上是创建了一个 Lambda 表达式并且立即调用了它**，在其中执行 `block` 来触发协程体的执行；**普通的对称协程在 `block` 内部就会通过调用 `transfer` 交出调度权**（所以根本走不到最后一行）。
>
> 另外注意：`resumeWith` 被重写为**直接抛异常 `IllegalStateException("SymCoroutine can not be dead!")`** —— **对称协程不允许「自然死亡」，必须以 `transfer` 交权收尾**。

**④ `transfer` 的实现：代码清单 4-27（p81-82）**

```kotlin
class SymCoroutine<T> (.. . ) : Continuation<T> {
    private val body: SymCoroutineScope<T> = object : SymCoroutineScope<T> { }
    private tailrec suspend fun <P> transferinner(
        symCoroutine: SymCoroutine<P>,
        value: Any?
    ) : T{
        if(this@SymCoroutine.isMain){
            return if(symCoroutine.isMain){
                value as T //... @
            } else {
                val parameter = symCoroutine. coroutine. resume(value as P) //... CD
                transferinner (parameter.coroutine, parameter . value)
            }
        } else {
            coroutine . run {
                return yiel d(Parameter(symCoroutine, value as P)) II... ®
            }
        }
    }
    override suspend fun <P> transfer(symCorouti ne : SymCor outine<P>, value : P): T {
        return transferinne r (symCoroutine , value)
    }
}
```

> [!note] `transferInner` 的两条分支（核心，必背）
>
> | 分支 | 条件 | 行为 |
> |---|---|
> | **特权协程分支** | **`this.isMain == true`** | 若**目标也是 main**（②处）→ **直接把 `value as T` 返回**（交权回控制中心，结束递归）；否则（①处）→ **`symCoroutine.coroutine.resume(value as P)` 启动/恢复目标协程**，拿到它 `yield` 出来的 `Parameter`，然后 **`tailrec` 递归** `transferInner(parameter.coroutine, parameter.value)` 继续转交 |
> | **普通协程分支** | **`this.isMain == false`** | （③处）**调用内部非对称协程的 `yield(Parameter(symCoroutine, value as P))` 把自己挂起**，把「目标协程 + 参数」交回特权协程 |
>
> **注意 `tailrec`**：用尾递归把「多次转交」写成循环，避免栈增长。

> [!note] 执行流程第一步（原书给出的分析开头）
> **「我们按照前面的用例来分析代码清单 4-27 中 `transfer` 的调用逻辑。程序开始执行时，调度权最开始在特权协程手中，调用 `transfer` 将调度权转给 `coroutine2`，那么这时在 ① 处执行 `coroutine2`，并将自己挂起。」**

> [!note] `transfer` 完整调用逻辑（原书逐段分析，重构为步骤表）
>
> | 步骤 | 发生了什么 |
> |---|---|
> | 1 | 程序开始时**调度权在特权协程（main）手中**，调用 `transfer` 将调度权转给 `coroutine2`，**在 ① 处执行 `coroutine2`，并将自己挂起** |
> | 2 | 接下来 `coroutine2` 调用 `transfer` 转给 `coroutine1` 时，**先将调度权交出，实际上就是在 ③ 处调用 `yield` 将自己挂起**；此时**接收调度权的特权协程在 ① 处的 `resume` 函数返回**，**`parameter` 中携带的其实就是 `coroutine1` 和它的参数** |
> | 3 | 此时**在特权协程中递归调用 `transferInner` 并再次进入 ① 处挂起自己**；**由于 `coroutine1` 尚未启动，因此直接开始执行**，直到它调用 `transfer` 转给 `coroutine0`。**转移过程类似** |
> | 4 | **最终，在 `coroutine0` 中将调度权归还给特权协程，`transferInner` 落入 ② 处分支直接返回** |

> [!info] 建议复习原书图表：第 82 页 - 图 4-5 调度权转移内部实现示意
> 核心结论：该图把图 4-4 中**前两个 `transfer` 调用**展开，展示其**内部用非对称 API（`resume` / `yield`）实现调度权转移**的细节；结论是**一次看起来「对等」的 `transfer`，底层其实是「普通协程 `yield` 交回特权协程 → 特权协程 `resume` 目标协程」这两步的组合**——这就是「非对称 + 控制中心 = 对称」的实证。

> [!warning] 原书提醒（难点）
> **「`transfer` 函数的实现相对复杂，主要体现在转移调度权时几个协程分别在不同的位置挂起和恢复，请大家仔细体会。」**

> [!note] 4.3.2 收尾结论
> **「本例中，`SymCoroutine` 作为提供了各种特性封装的类型，充当了复合协程的描述类。至此，基于非对称协程 API 实现的对称协程 API 完成。」**

#### 4.4 再谈协程的概念（p82）

> [!abstract] 本节定位
> **「通过对以上案例的实现，想必大家对于协程的概念有了更进一步的认识，同时对于如何使用简单协程封装和实现复合协程也有了基本的思路。」**

##### 4.4.1 简单协程与复合协程（p83）

> [!note] 定义对比（必背）
>
> | 类别 | 定义 | 能力 | 本书位置 |
> |---|---|---|---|
> | **简单协程** | **协程的基础设施范畴内**的协程 | **本身只有基本的挂起和恢复的能力** | 第 3 章 |
> | **复合协程** | **在把简单协程运用到实践的过程中，基于这些基础设施又实现了更多更易用的功能，这些功能与简单协程本身形成一个整体，进而得到框架层面的复合协程** | 挂起/恢复 + 状态机 + 作用域 + 构造器 + 异常/取消等 | 第 4 章起 |

> [!note] 本章出现的「复合协程的描述类」清单（原书列举，必背）
> **「我们在第 3 章探讨协程的基础设施时，主要讨论的是简单协程的概念和用法，而本章则基于简单协程尝试实现更适用于特定场景的复合协程，其中 `Generator`、`Coroutine`、`SymCoroutine`、`AsyncCoroutine`，以及接下来要讲到的 `Job` 和 `Deferred`，都是复合协程的描述类（见图 4-6）」**
>
> | 描述类 | 来源小节 | 风格 |
> |---|---|---|
> | **`Generator`（`GeneratorIterator`）** | 4.1.1 | 仿 Python Generator（序列） |
> | **`AsyncCoroutine`** | 4.2.2 | 仿 JavaScript `async/await`（Promise） |
> | **`Coroutine`** | 4.3.1 | Lua 风格**非对称** API |
> | **`SymCoroutine`** | 4.3.2 | **对称** API（特权协程作控制中心） |
> | **`Job` / `Deferred`** | 第 5 章 | 官方框架风格 |

> [!info] 建议复习原书图表：第 83 页 - 图 4-6 简单协程与复合协程的实现关系
> 核心结论：**简单协程（基础设施：挂起 + 恢复）位于底层，复合协程位于其上**，`Generator`/`Coroutine`/`SymCoroutine`/`AsyncCoroutine`/`Job`/`Deferred` 等**描述类都是从简单协程「长出来」的**；结论是**复合协程不新增挂起能力，只是在简单协程之上叠加状态机、作用域与业务语义**。

##### 4.4.2 复合协程的实现模式（p83）

> [!note] 本节价值（原书自述）
> **「通过复合协程的实现过程，我们一方面能够从这些例子中体会到 Kotlin 协程基础设施的强大，从而加深对协程的挂起、恢复的本质的理解，另一方面也能够对于复合协程的实现模式有初步的认识。」**
> **「结合前面几个案例的实现，我们可以把复合协程实现模式归纳如下」** —— **以下四条是全章的方法论总结，务必逐条背下来。**

> [!note] 复合协程实现模式 · 四条（必背）
>
> | # | 模式 | 原文要点 | 本章对应实例 |
> |---|---|---|---|
> | ① | **协程的构造器** | **「我们总是需要一套更好更简便的 API 来创建协程」** | **`async { ... }`**、**`Coroutine.create { ... }`**、`generator { }`、`SymCoroutine.main { }` |
> | ② | **协程的返回值** | **「协程可以有返回值，这一点主要是由协程完成时对 `completion` 的调用来保证的」** | `Continuation<T>.resumeWith(Result<T>)`；`GeneratorIterator`（`T`）、`AsyncCoroutine`（`Unit`）、`Coroutine<P, R>`（`R`） |
> | ③ | **协程的状态机** | **「在 Kotlin 协程的基础设施中，协程本身已经存在创建、执行、挂起、完成等状态了，我们通常需要对这些状态进行管理以控制协程的执行逻辑」**；**「简而言之，复合协程的实现基本上就是明确事件输入和状态流转的过程」** | `State{NotReady,Ready,Done}`、`Status{Created,Yielded,Resumed,Dead}`、`async` 无显式状态机 |
> | ④ | **协程的作用域** | **「作用域主要用作协程体的 Receiver，从而令协程体能够方便地获得协程自身的信息或者调用协程体专属的函数（例如 `yield`）」** | `GeneratorScope`、`AsyncScope`、`CoroutineScope<P,R>`、`SymCoroutineScope<T>` |

> [!note] 状态机的并发安全（③ 的补充，考点）
> **「另外，状态流转过程在并发环境下还需要考虑并发安全的问题，我们可以在状态流转时通过加锁来确保这一点，也可以采用更高效的 CAS 算法来确保状态流转的原子性。」**
>
> | 方案 | 本章用例 |
> |---|---|
> | 不加锁（单线程） | 4.1.1 的 Generator —— **「生成器仅限于单线程使用，因此无需进行并发设计」** |
> | **CAS（`AtomicReference.getAndUpdate`）** | 4.3.1 / 4.3.2 的 `Coroutine.status` —— **「用 `AtomicReference` 确保状态机的流转在并发环境中仍然能够保证原子性」** |

> [!info] 原书工程性提醒（关于 `AtomicReference` 的取舍）
> **「示例中我们使用 `AtomicReference` 来确保原子性，但这并非性能上的最优解。同等逻辑下，更换为 `AtomicReferenceFieldUpdater` 可减少内存开销，但代码可读性会大幅度降低。本书中案例采用前者主要是为了便于理解。」**

> [!warning] 类比：为什么协程需要自己维护状态，而线程不用？（原书注释，很好的理解题）
> **「相比之下，线程的调度执行逻辑对开发者而言是无感知的。对于开发者而言，线程只存在创建、执行和完成这几种状态，但实际上线程也会被挂起和恢复，只是这些状态的维护由操作系统负责处理。」**
> → 一句话：**线程的状态机在内核里，协程的状态机在你自己的代码里**——这就是「复合协程 = 自己写状态机」的根本原因。

> [!note] 承上启下
> **「这些内容将在第 5 章得到进一步实践。」** —— 第 5 章将参照官方框架 `kotlinx.coroutines` 实现轻量级框架 **CoroutineLite**。

#### 4.5 本章小结（p84）

> [!abstract] 小结要点
> 1. **「本章的内容除标准库的序列生成器 API 可以直接使用以外，其余均为本书案例，仅供学习参考。」** —— 复习时请分清「**可抄进生产的 API**」（只有 `sequence { }`）与「**教学用案例**」（Generator / async-await / Coroutine / SymCoroutine）。
> 2. **「经过仿写主流风格的 API 设计，想必大家已经对 Kotlin 协程的基础设施有了足够深入的了解和认识，也对各类复合协程实现的优缺点有了自己的心得体会。」**
> 3. **下一章**将参考官方协程框架 **`kotlinx.coroutines`** 继续探索。

> [!info] 语料跨章提示
> 本篇 p85-86 的尾部内容已切入**第 5 章《Kotlin 协程框架开发初探》**（章首引言 + **5.1 开胃菜：实现一个 `delay` 函数** 及代码清单 5-1 ~ 5-4，含 `ScheduledExecutorService` + `suspendCoroutine` 的 delay 实现）。该部分不属于本章范围，此处不展开。
>
> 章首要点备忘（p85）：第 5 章将**抛开官方框架，按照它的设计思路**（`https://github.com/kotlin/KEEP/blob/master/proposals/coroutines.md`），**依赖协程的基础设施实现一个轻量级版本的协程框架 `CoroutineLite`**（已开源：`https://github.com/enbandarj/CoroutineLite`）；**它的代码量很小，在实现方案选型上优先考虑可读性，因此适合学习研究，而不适合线上生产**。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 章首为什么需要「复合协程」？（简单协程只提供**刚好足够且灵活的 API 供上层框架设计者使用**，实践中需构建更友好的上层 API）
> 2. 「序列」与「生成器」分别对应谁的视角？（**序列 = 使用者关心结果；生成器 = API 设计者关心的过程**）
> 3. 自制 `generator { }` 与标准库 `sequence { }` 的返回值有何不同？（前者**返回一个函数**，可传「种子」参数；后者**直接就是迭代器**；后者还多了 **`yieldAll`**）
> 4. 自制 Generator 的三态 `State` 分别是什么？`Continuation` 在其中起什么作用？（`NotReady`（元素未就绪）/ `Ready`（已产出元素并挂起）/ `Done`（执行完毕）；**记录当前挂起位置，用于后续恢复**）
> 5. `GeneratorIterator` 一身兼哪三职？分别通过实现什么接口达成？（**结果载体（`T`）／状态机兼完成回调（`Continuation<Any?>`）／作用域（`GeneratorScope<T>`）**）
> 6. `createCoroutine(this, this)` 的两个 `this` 各是什么？（**第一个 = Receiver（`GeneratorScope`），第二个 = completion（`Continuation`）**）
> 7. 为什么序列是「懒」的？（`init` 里只是 `createCoroutine` 存进 `State.NotReady`，**真正启动推迟到第一次 `hasNext()`/`next()`**）
> 8. `yield` 为什么一定是挂起函数？它在 `Ready` / `Done` 状态下被调用会怎样？（要**生产新元素并挂起生成器**；抛 `IllegalStateException("Cannot yield while ready.")` / `"Cannot yield while done."`）
> 9. `next()` 在 `NotReady` 状态下怎么做？（**`resume()` 后递归调用 `next()`**，推进到产生元素或结束）
> 10. 为什么 `sequence { delay(1000) }` 编不过？（`SequenceScope` 被 **`@RestrictsSuspension`** 标注，协程体内**只能调用 `yield` 和 `yieldAll`**）
> 11. 标准库里基于简单协程实现的复合协程 API 有几个？（**唯一一个：序列生成器**）
> 12. `async/await` 把函数分成哪两种？各自能力？（普通函数：只调普通函数；`async` 函数：可调普通与 `async`，且可用 `await` 把回调同步化）
> 13. Kotlin 的一个 `suspend` 为什么同时具备 `async` 和 `await` 的语义？（**从函数分类/身份看像 `async`；从返回结果看像 `await`**（靠隐式传入的 `Continuation` 完成回调同步化））
> 14. 作者对 Kotlin 协程的客观评价是什么？（**设计复杂度和学习曲线远高于其他语言的 `async/await`**；单纯同步化异步回调时后者更合适，**但 Kotlin 协程能做的远不止这些**；设计者 Roman 认为**更像 Quasar 而非 JS/C#**）
> 15. 仿 `async/await` 时，`AsyncScope` 这个空接口有什么用？（**约束 `await` 的调用位置，确保只能在 `async` 启动的协程内部调用**）
> 16. `await` 里 Retrofit 的四种回调结果分别转成什么？（`onFailure` → `resumeWithException(t)`；成功且 body 非空 → `resume(body)`；成功但 body 空 → `resumeWithException(NullPointerException())`；不成功 → `resumeWithException(HttpException(response))`）
> 17. 为什么本节的 `async` 没有专门定义状态机？什么时候必须有？（**内部状态只有「被封装回调的完成状态」，非常简单**；**引入取消、异常处理等逻辑后，状态机就至关重要**）
> 18. Lua 风格协程的四个状态是什么？`Yielded<P>` 与 `Resumed<R>` 的泛型各指什么？（`Created`/`Yielded`/`Resumed`/`Dead`；**`P` = 协程的参数类型（`resume` 的参数 = `yield` 的返回值，取 Parameter 之意）；`R` = 协程的返回值类型（`yield` 的参数，取 Result 之意）**）
> 19. `Coroutine` 为什么不直接实现 `CoroutineScope`？（**避免协程外部对协程进行 `yield` 调用**，只在内部创建匿名内部类作为 Receiver）
> 20. 为什么 `status` 要用 `AtomicReference`？（**确保状态机流转在并发环境中保证原子性**；对比 Generator 单线程场景直接用普通字段）
> 21. `yield` 时当前状态必须是什么？否则如何？（**必须是 `Resumed`**；`Created` → `"Never started!"`，`Yielded` → `"Already yielded!"`，`Dead` → `"Already dead!"`）
> 22. `yield` 交还结果的那一行代码是什么？它说明了什么？（`(previousStatus as? Status.Resumed<R>)?.continuation?.resume(value)` —— **恢复的是「此前 `resume` 我的那个协程」，这正是非对称的本质**）
> 23. `resume` 为什么自己也是 `suspend fun`？（**外部 `resume` 后要等到目标协程再次 `yield` 或结束才能拿到返回值 `R`**）
> 24. 对称协程的「控制中心」需要哪两条能力？用什么充当？（**① 在当前协程挂起时接收调度权；② 根据目标协程对象完成转移**；**用一个「特权协程」充当**（`SymCoroutine.main`））
> 25. `Parameter<T>` 是什么？为什么在 `SymCoroutine` 内部协程的最后一行把自己设成目标协程？（**「目标协程 + 参数」的打包**，作为 `yield` 的参数交回特权协程；因为**那行只在特权协程（main）执行到结尾时才会走到**，普通对称协程在 `block` 内部就已通过 `transfer` 交权）
> 26. 为什么对称协程的 `resumeWith` 要直接抛异常？（**对称协程不允许「自然死亡」，必须在协程体结束前把调度权 `transfer` 出去**）
> 27. `transferInner` 的两个分支分别做什么？（**特权协程**：目标是 main → 直接返回 `value as T`；否则 `resume` 目标协程并 `tailrec` 递归；**普通协程**：`yield(Parameter(目标协程, 值))` 把自己挂起）
> 28. 一次 `transfer` 底层由哪两步组成？（**普通协程 `yield` 交回特权协程 → 特权协程 `resume` 目标协程**）
> 29. 简单协程与复合协程的定义？本章哪些类是「复合协程的描述类」？（简单协程**只有基本挂起恢复能力**；复合协程**在其上叠加更多易用功能并形成一个整体**。`Generator` / `Coroutine` / `SymCoroutine` / `AsyncCoroutine` / `Job` / `Deferred`）
> 30. 复合协程实现模式的四条是什么？（**① 协程的构造器；② 协程的返回值；③ 协程的状态机；④ 协程的作用域**）
> 31. 状态流转的并发安全有哪两种做法？本书为什么选 `AtomicReference`？（**加锁** 或 **更高效的 CAS**；用 `AtomicReferenceFieldUpdater` 可减少内存开销但**可读性大幅降低**，本书为便于理解选前者）
> 32. 为什么协程要自己维护状态机而线程不用？（**线程也会被挂起和恢复，但那些状态的维护由操作系统负责；对开发者只暴露创建/执行/完成**）
> 33. 本章哪些内容是可以直接用在生产里的？（**只有标准库的序列生成器 API**；其余均为本书案例，仅供学习参考）

## 相关笔记

- [[Kotlin]]
- [[协程]]
- [[挂起函数]]
- [[Continuation]]
- [[CPS 转换]]
- [[CoroutineContext]]
- [[状态机]]
- [[有栈协程]]
- [[无栈协程]]
- [[对称协程]]
- [[非对称协程]]
- [[序列]]
- [[Channel]]
- [[结构化并发]]
- [[第2章 协程的基本概念]]
- [[第3章 Kotlin 协程的基础设施]]
