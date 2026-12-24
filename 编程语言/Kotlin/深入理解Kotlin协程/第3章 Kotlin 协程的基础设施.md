---
title: "第3章 Kotlin 协程的基础设施"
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
pages: "43-62"
status: 精读完成
rating: 核心必复习
source_chars: 20010
---

# 第3章 Kotlin 协程的基础设施

> [!abstract] 本章主线
> 本章从「**怎么造出一个协程**」讲到「**Kotlin 协程到底属于哪一类协程**」，是全书理解 Kotlin 协程实现原理的地基。主线如下：
> 1. **3.1 协程的构造** —— `createCoroutine` / `startCoroutine` 两组 API、返回值 `Continuation` 的真实身份（`SafeContinuation` 只是「马甲」，`delegate` 才是协程体）、带 Receiver 的协程体、`@RestrictsSuspension` 限制、可挂起的 `main` 函数（`runSuspend`）；
> 2. **3.2 函数的挂起** —— 挂起函数的两种形态（同步返回 / 异步返回）、**挂起点**的判定、**[[CPS 转换]]**（Continuation-Passing-Style Transformation）如何把挂起点信息塞进 [[Continuation]] 对象；
> 3. **3.3 协程的上下文** —— [[CoroutineContext]] 的「**类似 List / Map 的不可变集合**」本质、`Key` 的寻址机制、`CoroutineName` / `CoroutineExceptionHandler` 等元素、拦截器作为上下文元素；
> 4. **3.4 拦截器与状态机** —— [[状态机]] 的状态流转（图 3-2）、`ContinuationInterceptor` 的拦截点（图 3-3）、拦截后的 `delegate` 变化；
> 5. **3.5 Kotlin 协程的分类** —— 调用栈维度（广义/狭义之争，图 3-4）与调度方式维度（**非对称与对称的对立统一**）。
>
> **一句话记忆**：Kotlin 协程 = **一个编译器生成的匿名内部类（状态机）** + **一个上下文（携带拦截器/名字/异常处理器）** + **一个通过 CPS 传进来的 [[Continuation]]**；挂起与否取决于 `resume` 与挂起函数**是否在同一个调用栈**上。

> [!tip] 复习路线建议 & 派单主题映射
> - 本章最容易卡住的地方是 **3.1.2**：为什么 `continuation.resume(Unit)` 就能触发协程体执行？答案是**返回的 `Continuation` 本身就「套了几层马甲的协程体」**。
> - 第二个坎是 **3.2.3**：`suspend fun notSuspend()` 明明没参数，为什么能拿到 `Continuation`？答案是**编译器做了 CPS 变换，偷偷加了一个参数**。
> - 派单给出的主题清单与原书小节编号的对应关系（**笔记正文一律沿用原书编号**）：
>
> | 派单主题 | 对应原书小节 |
> |---|---|
> | 3.1 `suspend` 关键字与挂起函数 | **3.2.1 挂起函数**（p47）+ 3.1.1 协程体（p42） |
> | 3.2 [[Continuation]] 与状态机（CPS 转换、续体传递） | **3.2.2 挂起点**（p48）+ **3.2.3 CPS 变换**（p49）+ **3.4.1**（p54） |
> | 3.3 协程上下文与拦截器 | **3.3 协程的上下文**（p51，含 3.3.1-3.3.3）+ **3.4 拦截器**（p54，含 3.4.1-3.4.3） |
> | 3.4 编译器生成的字节码要点 | **3.1.2**（p43，反编译看到的 `SuspendLambda` 匿名内部类命名）+ **3.2.3**（p49，用 Java 代码 / 反射窥探签名） |
> | 3.5 Kotlin 协程所属类别（调用栈广义狭义、调度关系对立统一） | **3.5**（p57，含 3.5.1 调用栈、3.5.2 调度方式） |

---

## 本章结构概览

| 小节 | 标题 | 页码 | 一句话核心 |
|---|---|---|---|
| — | 第 3 章引言：基础设施层 vs 业务框架层 | p41 | 简单协程 / 复合协程的划分 |
| 3.1 | 协程的构造 | p41 | 想进协程世界，先构造出协程实例 |
| 3.1.1 | 协程的创建 | p42 | `createCoroutine` 的 Receiver/参数/返回值 |
| 3.1.2 | 协程的启动 | p42 | `resume(Unit)` 为何能触发协程体 |
| 3.1.3 | 协程体的 Receiver | p44 | 带 Receiver 的协程体、`launchCoroutine`、`@RestrictsSuspension` |
| 3.1.4 | 可挂起的 main 函数 | p46 | `suspend fun main` 背后的 `runSuspend` |
| 3.2 | 函数的挂起 | p47 | 协程的挂起本质就是挂起函数的挂起 |
| 3.2.1 | 挂起函数 | p47 | 函数分两派；可同步返回也可异步返回 |
| 3.2.2 | 挂起点 | p48 | 是否真的挂起取决于是否发生异步调用 |
| 3.2.3 | CPS 变换 | p49 | 挂起点信息存进 Continuation 对象 |
| 3.3 | 协程的上下文 | p51 | 类似 List / Map 的不可变集合 |
| 3.3.1 | 协程上下文的结构 | p51 | 元素、Key、`+` 运算符 |
| 3.3.2 | 上下文元素的定义 | p52 | `CoroutineContext.Element` 与 `Key` |
| 3.3.3 | 上下文元素的添加 | p53 | `CoroutineName` / `CoroutineExceptionHandler` |
| 3.4 | （拦截器 / 状态机） | p54 | 状态机流转、拦截器拦截时机 |
| 3.4.1 | 状态机的状态流转 | p54 | 恢复次数 = 挂起点个数（+1） |
| 3.4.2 | 拦截器的使用 | p55 | 把拦截器放进上下文 |
| 3.4.3 | 拦截器的工作原理 | p56 | 协程体在挂起点处先被拦截器拦截 |
| 3.5 | （Kotlin 协程的分类） | p57 | 调用栈与调度方式两个维度再审视 |
| 3.5.1 | 按调用栈分类 | p57 | 广义 / 狭义之争（图 3-4） |
| 3.5.2 | 按调度方式分类 | p58 | 非对称与对称的**对立统一** |
| 3.6 | 本章小结 | p59 | — |

---

## 正文

### 第3章 Kotlin 协程的基础设施（p41）

> [!note] 核心考点：Kotlin 协程的两个层次（章首，p41）
> 相比其他语言，**Kotlin 的协程实现分为两个层次**：
>
> | 层次 | 内容 | 本书位置 |
> |---|---|---|
> | **基础设施层** | **标准库的协程 API**，主要对协程提供了**概念和语义上最基本的支持** | **本章的主要内容** |
> | **业务框架层** | 协程的上层框架支持 | **第 5 章**详细介绍 |
>
> 另外两条重要约定：
> 1. **从本章开始，之后的「协程」特指 Kotlin 中的协程实现**（如无特别说明）；
> 2. **命名约定**：通过 Kotlin 协程的**基础设施**创建的协程称为**简单协程**；基于简单协程、由各种**业务层封装**之后得到的协程称为**复合协程**。

> [!tip] 章节分工（作者的路线图）
> - **第 3 章**：探讨 Kotlin 协程的基本概念和**简单协程**的用法；
> - **第 4 章**：介绍如何运用简单协程，**参照 2.3 节中提到的几种常见协程 API 来实现对应的 Kotlin 版的复合协程**（Python Generator / Lua / JS Promise 风格）；
> - **第 5 章**：参照 Kotlin 官方协程框架，尝试**设计实现一套类似的复合协程**；
> - **第 6 章**：讲解**官方协程框架提供的复合协程**的功能特性和使用方法。
>
> → 所以：**第 3 章是「原材料」，第 4 章是「用原材料仿制别人的轮子」，第 5-6 章是「造官方那样的轮子」**。

> [!info] 语料说明
> 本章引言与 **3.1 协程的构造 / 3.1.1 协程的创建 / 3.1.2 协程的启动的开头**位于 **p41-42**，落在片段 `kt004_029_042.txt` 的尾部；本笔记已将该部分内容一并纳入，保证 3.1 完整不缺。

#### 3.1 协程的构造（p41）

> [!abstract] 本节主线
> **「要想进入协程的世界，首先需要做的就是构造出一个协程的实例。」** 本节给出 4 组 API 与 2 个工程化封装：
> `createCoroutine` / `startCoroutine`（无 Receiver）→ 带 Receiver 版本 → 自定义 `launchCoroutine`（协程构造器）→ `suspend fun main`（`runSuspend`）。

##### 3.1.1 协程的创建（p42）

**代码清单 3-1：创建 Kotlin 协程（p42）**

```kotlin
val continuation= suspend {
    println("In Coroutine. ")
    5
}.createCoroutine(object : Continuation<Int> {
    override fun resumeWith(result: Result<Int>) {
        pri ntln("Coroutine End: $result")
    }
    override val context = EmptyCoroutineContext
})
```

> [!note] `createCoroutine` 的声明（必背）
> ```kotlin
> fun <T> (suspend () ➔ T) .createCoroutine(
>     completion: Continuation<T>
> ): Continuation<Unit>
> ```
>
> | 组成部分 | 含义 |
> |---|---|
> | **Receiver** | `suspend () -> T`，**一个被 `suspend` 修饰的挂起函数，这也是协程的执行体，不妨称它为协程体** |
> | **参数 `completion`** | **会在协程执行完成后调用，实际上就是协程的完成回调** |
> | **返回值** | 一个 [[Continuation]] 对象；**由于现在协程仅仅被创建出来，因此需要通过这个值在之后触发协程的启动** |
>
> **注意：通过这个 API 创建的协程并不会立即执行。**

> [!warning] 易错点：`createCoroutine` 返回的是 `Continuation<Unit>` 而不是 `Continuation<T>`
> 返回值是 `Continuation<Unit>`（用来「启动」），而完成回调是 `Continuation<T>`（用来「收结果」）。**两个 Continuation 的泛型参数不同、职责不同**，别混淆：`continuation.resume(Unit)` 是**点火**，`completion.resumeWith(Result<T>)` 是**收尾**。

> [!note] 协程体的返回值如何传出
> **作为参数传入的 `completion` 就如同回调一样，协程体的返回值会作为 `resumeWith` 的参数传入**：
> - 正常结束 → `Result.success(5)`（代码清单 3-1 中协程体最后一行是 `5`）；
> - 协程体内出现异常 → **`Result.failure(exception)`**。

##### 3.1.2 协程的启动（p42）

> [!note] 启动方式
> **调用 `continuation.resume(Unit)` 之后，协程体会立即开始执行。**
>
> 运行结果（原样保留）：
> ```
> In Coroutine.
> Corouti ne End: Success(S)
> ```
> （`Success(S)` 为 OCR 误识别，实际为 `Success(5)`；`pri ntln` / `Corouti ne` 亦为 OCR 空格插入）

> [!note] 核心问题：`resume` 为什么能触发协程体？（本节最重要）
> 通过阅读 `createCoroutine` 的源码或直接打断点调试可以得知：
> 1. `continuation` 是 **`SafeContinuation`** 的实例；
> 2. 但 **「可不要被它安全的外表骗了，它其实只是一个『马甲』」**；
> 3. 它有一个名为 **`delegate`** 的属性，**这个属性才是 `Continuation` 的本体**；
> 4. 而这个本体（p43）的类名类似 **`<FileName>Kt$<FunctionName>$continuation$1`**，其中 `<FileName>` / `<FunctionName>` 指代码所在的文件名与函数名；
> 5. 熟悉 Java 字节码中**匿名内部类**命名方式的话就会猜到 —— 这指代了**某一个匿名内部类**；
> 6. 答案：**这个匿名内部类就是我们的协程体，那个用以创建协程的 `suspend` Lambda 表达式**。编译器编译后「**对它稍微加了一些『魔法』，生成了一个匿名内部类**」，这个类继承自 **`SuspendLambda` 类**，而 `SuspendLambda` 又是 **`Continuation` 接口的实现类**。
>
> **结论：创建协程返回的 `Continuation` 实例就是套了几层马甲的协程体，因而调用它的 `resume` 就可以触发协程体的执行。**

> [!note] Suspend Lambda 如何编译成一个类？（回答「一个函数如何对应一个类」）
> **`SuspendLambda` 有一个抽象函数 `invokeSuspend`（这个函数在它的父类 `BaseContinuationImpl` 中声明），编译生成的匿名内部类中这个函数的实现就是我们的协程体。**
> → 协程体 = `invokeSuspend()` 的方法体；状态机的 `label` 与局部变量就作为这个匿名内部类的**字段**保存。这是 [[无栈协程]] 状态保存的具体落点。

> [!info] 建议复习原书图表：第 43 页 - 图 3-1 协程体的实现关系（UML 类图）
> 核心结论：`«abstract» SuspendLambda(invokeSuspend())` ← `«anonymous» anonymous(invokeSuspend())`，而 **`SafeContinuation` 内部包含的对象（`-delegate: Continuation`）就是编译生成的匿名内部类**，这个匿名内部类同时又是 **`SuspendLambda` 的子类**。
> → 一句话：**`SafeContinuation` 只是壳，`delegate` → `anonymous(SuspendLambda 子类)` → 才是真正的协程体。**

> [!warning] 伏笔：这里的 `delegate` 还可能是拦截器的产物
> 原文注释：**「在了解了拦截器之后，你还会发现这里的 `delegate` 实际上是拦截器拦截之后的结果，通常来讲这也是一层『马甲』，不过我们这里还没有添加拦截器，所以它就是协程体本身。」**
> → 3.4.3 会回到这里：**加了拦截器之后，`delegate` 就不再是协程体本身，而是被拦截器包过一层的结果。**

> [!note] 一步到位的 API：`startCoroutine`
> 一般来讲，**创建协程后就会立即让它开始执行**，因此标准库提供了 **`startCoroutine`**。**它与 `createCoroutine` 除了返回值类型不同之外，剩下的完全一致**：
> ```kotlin
> fun <T> (suspend () ➔ T).startCoroutine(completion: Continuation<T>)
> ```
>
> | API | 返回值 | 是否立即执行 |
> |---|---|---|
> | `createCoroutine` | `Continuation<Unit>`（需手动 `resume(Unit)`） | **否** |
> | `startCoroutine` | （无返回值 / Unit） | **是** |

##### 3.1.3 协程体的 Receiver（p44）

> [!note] 第二组 API：带 Receiver 的协程体
> 与协程的创建和启动相关的 API 一共有**两组**，除了前两节探讨的一组以外，还有一组：
> ```kotlin
> fun <R, T> (suspend R. () ➔ T).createCoroutine (
>     receiver: R,
>     completion: Continuation<T>
> ): Continuation <Unit>
>
> fun <R, T> (suspend R. (）➔ T).startCoroutine (
>     receiver : R,
>     completion: Continuation<T>
> )
> ```
>
> **差异点仅仅在于协程体自身的类型** —— 这一组 API 的协程体**多了一个 Receiver 类型 `R`**。

**Receiver 的作用（对照表）**

| 作用 | 说明 |
|---|---|
| **提供作用域** | 「这个 `R` 可以为协程体提供一个作用域，**在协程体内我们可以直接使用作用域内提供的函数或者状态等**」 |
| **提供函数支持** | 例如 `ProducerScope` 里可以直接调用 `produce(...)` |
| **增加限制** | 配合 `@RestrictsSuspension` 注解，**限制协程体内只能调用作用域自己的挂起函数** |

> [!warning] 语法坑：Kotlin 没有直接声明「带 Receiver 的 Lambda 表达式」的语法
> 因此作者封装了一个 `launchCoroutine` 来绕开它 —— **第二个参数的 Receiver 类型实际上是编译器帮我们推导出来的，正好解决了无法直接声明带有 Receiver 的 Lambda 表达式的问题**。

**代码清单 3-2：`launchCoroutine` 的定义（p45）**

```kotlin
fun <R, T> launchCoro utine(receiver : R, block: suspend R. () ~ T) {
    block .startCoroutine(receiver, object : Continuation<T> {
        override fun resumeWith(result: Result<T>) {
        })
    }
    println("Coroutine End: $result")
    }
    override val context= EmptyCoroutineContext
```

> [!warning] 语料/OCR 说明（代码清单 3-2）
> 语料中该代码块的**括号与缩进明显错乱**（`println("Coroutine End: $result")` 与 `override val context` 被抽出到对象表达式之外，`resumeWith`/`}` 顺序异常）。**以上按语料原样保留未做重排**，正确语义应为：`block.startCoroutine(receiver, object : Continuation<T> { override val context = EmptyCoroutineContext; override fun resumeWith(result: Result<T>) { println("Coroutine End: $result") } })`。

**代码清单 3-3：启动带有 Receiver 的协程（p45）**

```kotlin
class ProducerScope<T> {
    suspend fun produce (value: T){... }
}
fun cal UaunchCoroutine () {
    launchCoroutine(ProducerScope <Int>()) {
        println("In Coroutine .")
        produce(102t,)
        delay(1000)
        produce(20t,8)
```

> [!note] 代码清单 3-3 的两个要点
> 1. 由于添加了作用域 **`ProducerScope` 作为 Receiver**，示例中**可以在协程体中直接调用 `produce` 函数**；
> 2. **`delay` 函数是我们在 `ProducerScope` 外部定义的挂起函数，在协程体内也可以自由调用**。
>
> （`produce(102t,)` / `produce(20t,8)` / `cal UaunchCoroutine` 均为 OCR 错字，语义应为 `produce(1024)` / `produce(2048)` / `callLaunchCoroutine`。）

> [!note] 概念：协程的构造器（原书明确命名）
> **类似 `launchCoroutine` 这样用以简化协程创建和启动的函数后面还会封装很多，它们的作用就是构造协程，因而通常也将具有类似功能的函数称为「协程的构造器」（注意，不要与类的构造器混淆）。**
> → 这是第 5 章 `launch` / `async` 等 API 的雏形。

**`@RestrictsSuspension`：用作用域反过来做限制（p45-46）**

```kotlin
@RestrictsSuspension
class RestrictProducerScope<T> {
    suspend fun produce (value: T) {
    . .. }
}
fun cal l launchCoroutineRestricted () {
    launchCoroutine (RestrictProducerScope <I nt > ()) {
        println("In Corouti ne . ")
        prc duce(1024 )
        del a y ( 1EJ00)
        ／／错误，不能调用外部的挂起函数
        pr oduce (2048)
```

> [!note] 注解的作用与价值
> - **为 Receiver 对应的类型增加 `@RestrictsSuspension` 注解，那么在它的作用下，协程体内就无法调用外部的挂起函数了**；
> - 示例里 `RestrictProducerScope` 的作用下**协程体内部无法调用外部的挂起函数 `delay`**；
> - 价值：**「这个特性对于不少在特定场景下创建的协程体有非常大的帮助，可以避免无效甚至危险的挂起函数的调用。」**
> - **标准库中的序列生成器（`SequenceBuilder`）就使用了这个注解，参见 4.1.2 节。**
>
> → 复习联结点：`sequence { ... }` 里为什么不能 `delay()`？根因就是这个注解（见 [[第4章 Kotlin 协程的拓展实践]]）。

##### 3.1.4 可挂起的 main 函数（p46）

> [!note] 特性描述
> **Kotlin 从 1.3 版本开始添加了一个非常有趣的特性：`main` 可以直接被声明为挂起函数，只需要在 `main` 函数的声明前加 `suspend` 关键字即可。这意味着 Kotlin 程序从程序入口处就可以获得一个协程，而我们所有的程序都将在这个协程体里面运行。**

> [!warning] 关键反问：这是假的入口
> **「首先可以确定的是这个可挂起的 `main` 函数并不会是真正的程序入口，毕竟 JVM 根本不知道什么是 Kotlin 协程，这里一定有『魔法』。」**
> → 复习要点：**JVM 字节码层面不存在 `suspend` 概念**，一切都是 Kotlin 编译器的语法糖。

**代码清单 3-5：模拟可挂起的 main 函数（p46）**

```kotlin
suspend fun suspendMain(){
}
／／真正的程序入口
fun main() {
    runSuspend {
        suspendMain ()
```

**代码清单 3-6：`runSuspend` 函数的定义（p47）**

```kotlin
internal fun runSuspend(block: suspend( ）➔ Unit) {
    val run = Run Suspend()
    叭ock.startCoroutine(run)
    run.await()
}
```

> [!note] `runSuspend` 的三步（拆解）
> 1. `val run = RunSuspend()` —— 创建一个 `RunSuspend` 实例；
> 2. `block.startCoroutine(run)` —— **直接用传入的 Lambda 表达式启动了一个协程**，把 `run` 作为 `completion`；
> 3. `run.await()` —— 阻塞等待整个协程跑完（否则 JVM 的 `main` 线程会直接退出）。
>
> **`RunSuspend` 类是 `Continuation` 的实现，作为整个程序运行的完成回调，当程序运行完成之后，它的 `resume` 函数就会被调用。**（其实现细节与工作机制原书「留给大家自行分析」，此处不做补写。）

> [!warning] OCR 说明（代码清单 3-5 / 3-6）
> `叭ock` 应为 `block`；`Run Suspend` 应为 `RunSuspend`；`suspend( ）➔` 中的 `➔` 为箭头 `->` 的 OCR 变形。代码按语料原样保留。另：代码清单 3-5 的 `fun main()` 与代码清单 3-6 在语料中均**缺少收尾大括号**，原文此处缺失，不做补写。

#### 3.2 函数的挂起（p47）

> [!abstract] 本节主线
> **「Kotlin 协程的挂起和恢复能力本质上就是挂起函数的挂起和恢复」**，本节就探讨 Kotlin 是如何做到这一点的。三个递进的问题：
> **什么是挂起函数（3.2.1）→ 什么时候真的挂起（3.2.2 挂起点）→ 挂起点的信息怎么传递出去（3.2.3 CPS 变换）**。

##### 3.2.1 挂起函数（p47）

> [!note] 定义与调用规则（必背）
> - **使用 `suspend` 关键字修饰的函数叫作挂起函数**；
> - **挂起函数只能在协程体内或其他挂起函数内调用**；
> - 因此整个 Kotlin 语言体系内的函数**分为两派**：
>
> | 函数派别 | 能调用谁 |
> |---|---|
> | **挂起函数** | 可以调用**任何**函数（普通函数 + 挂起函数） |
> | **普通函数** | **只能调用普通函数** |

**代码清单 3-7：挂起函数（p47-48）**

```kotlin
suspend fun suspendFunc01(a: Int){
    return
}
suspend fun suspendFunc02(a: String, b: String)
= suspendCoroutine<Int> { continuation ➔
    thread {
        continuation. resumeWith (Result. success (5)) //... CD
```

> [!note] 两个例子说明的两种形态
>
> | 例子 | 形态 | 说明 |
> |---|---|---|
> | `suspendFunc01` | **像普通函数一样同步返回** | 有 `suspend` 修饰但**没有真正挂起** |
> | `suspendFunc02` | **处理异步逻辑** | 内部用 `suspendCoroutine<Int>` 拿到 `Continuation`，在**新线程**里 `resumeWith(Result.success(5))` |
>
> 二者的**函数类型**依次为 **`suspend (Int) -> Unit`** 和 **`suspend (String, String) -> Int`**（注意类型前面也要带 `suspend`）。

> [!note] `suspendFunc02` 的执行过程
> 在 `suspendFunc02` 的定义中**再次用到了 `suspendCoroutine<T>` 获取当前所在协程体的 `Continuation<T>` 的实例作为参数，将挂起函数当成异步函数来处理**；在代码清单 3-8 的 ① 处**新创建线程执行 `Continuation.resumeWith` 操作**，因此**协程调用 `suspendFunc02` 无法同步执行，会进入挂起状态，直到结果返回**。

> [!warning] 本章最反直觉的一句话（必背）
> **「所谓协程的挂起其实就是程序执行流程发生异步调用时，当前调用流程的执行状态进入等待状态，请注意，挂起函数不一定真的会挂起，只是提供了挂起的条件。」**
> → 所以下一个小节的问题就是：**什么情况下才会真正挂起？**

##### 3.2.2 挂起点（p48）

> [!note] 挂起点的定义
> - 一个函数想要让自己挂起，**所需要的无非就是一个 `Continuation` 实例**，可以通过 **`suspendCoroutine`** 函数获取到它；
> - 这个 `Continuation` 来自哪里？—— **我们的协程体本身就是一个 `Continuation` 实例，正因如此挂起函数才能在协程体内运行**；
> - **在协程内部挂起函数的调用处被称为「挂起点」**；
> - **挂起点如果出现异步调用，那么当前协程就被挂起，直到对应的 `Continuation` 的 `resume` 函数被调用才会恢复执行。**

> [!note] `suspendCoroutine` 拿到的是什么
> **通过 `suspendCoroutine` 函数获得的 `Continuation` 是一个 `SafeContinuation` 的实例，与创建协程时得到的、用来启动协程的 `Continuation` 实例没有本质上的差别。**
> **`SafeContinuation` 类的作用也非常简单：它可以确保只有发生异步调用时才会挂起。**

**代码清单 3-8：不会挂起的挂起函数（p48）**

```kotlin
suspend fun notSuspend() = suspendCoroutine<Int> { continuation ~
    cont i nuation.resume(100)
```

> [!note] 代码清单 3-8 的结论
> 该例**虽然也有 `resume` 函数的调用，但协程并不会真正挂起**。

> [!note] 判定「是否真的挂起」的准则（核心，必背）
> **「异步调用是否发生，取决于 `resume` 函数与对应的挂起函数的调用是否在相同的调用栈上。」** 切换函数调用栈的方法有两类：
>
> | 类别 | 做法 | 例子 |
> |---|---|---|
> | **切换线程** | 切换到其他线程上执行（**前者比较容易理解**） | 代码清单 3-7 的 `thread { ... resumeWith }` |
> | **不切换线程，但延迟到当前函数返回之后的某一时刻再执行** | **先将 `Continuation` 的实例保存下来，在后续合适的时机再调用** | **存在事件循环的平台**很容易做到这一点：第 7 章讲到的 **Android 平台的主线程 `Looper`**、9.1.2 节讲到的 **JavaScript 运行环境的主线程事件循环**；此外 **Lua 这类依赖开发者主动调用 API 在单线程上实现协程挂起和恢复的也属于这一类** |
>
> → 作者预告：**「我们将在 4.3 节基于 Kotlin 的简单协程实现的 Lua 风格的复合协程自然也属于这种类型。」**

> [!info] 术语约定（原书注释，影响后续行文）
> **Kotlin 的 `Continuation` 类有一个 `resumeWith` 函数可以接收 `Result` 类型的参数**：
>
> | 场景 | 写法 A | 写法 B（扩展函数） |
> |---|---|---|
> | 成功获取结果 | `resumeWith(Result.success(value))` | **`resume(value)`** |
> | 出现异常 | `resumeWith(Result.failure(throwable))` | **`resumeWithException(throwable)`** |
>
> **为了行文方便，后续一律称作「`Continuation` 的恢复调用」。**

##### 3.2.3 CPS 变换（p49）

> [!note] CPS 的定义（必背）
> **CPS 变换（Continuation-Passing-Style Transformation），是通过传递 `Continuation` 来控制异步调用流程的。**
>
> 逻辑链条：
> 1. **程序被挂起时，最关键的是要做什么？是保存挂起点。**（线程也类似：它被中断时，中断点就是被保存在调用栈中的。）
> 2. **Kotlin 协程挂起时就将挂起点的信息保存到了 `Continuation` 对象中。**
> 3. **`Continuation` 携带了协程继续执行所需要的上下文，恢复执行的时候只需要执行它的恢复调用并且把需要的参数或者异常传入即可。**
> 4. **作为一个普通的对象，`Continuation` 占用内存非常小，这也是无栈协程能够流行的一个重要原因。**

> [!question] 本节要回答的核心疑问
> 挂起函数如果需要挂起，则需要通过 `suspendCoroutine` 来获取 `Continuation` 实例。**我们已经知道它是协程体，但是这个实例是怎么传进来的呢？**
> 以代码清单 3-8 为例，**`notSuspend` 函数看起来没有接收任何参数，Kotlin 语法似乎不会告诉我们任何真相了**。想要刨根问底有两种方法：
>
> | 方法 | 风险 |
> |---|---|
> | **看字节码，或者用 Java 代码直接调用它** | **这两个行为几乎都可以认为是在违反 Kotlin 语法了，仅做研究学习使用，生产环境中千万不要这么写** |
> | **使用 Kotlin 反射** | 同上 |

**代码清单 3-9：用 Java 代码调用挂起函数（p49-50）**

```java
Object result = SnippetKt. notSuspend (new Continuation<Integer> () {
    @Override
    public CoroutineContext getContext () {
        return EmptyCoroutineContext.INSTANCE;
    }
    @Override
    public void resumeWith(@NotNull Object o) {
    });
```

> [!note] 代码清单 3-9 揭示的真相（核心考点）
> **`suspend () -> Int` 类型的函数 `notSuspend`，在 Java 语言看来实际上是 `(Continuation<Integer>) -> Object` 类型。**
> 这正好与我们经常写的**异步回调**方法类似 —— **传一个回调进去等待结果返回就好了**。
>
> 用表格再确认一次 CPS 变换前后的签名差异：
>
> | 视角 | 函数签名 |
> |---|---|
> | **Kotlin 源码** | `suspend fun notSuspend(): Int`（看起来**无参数**） |
> | **编译器 / Java / 字节码视角** | `Object notSuspend(Continuation<Integer>)`（**多了一个 Continuation 参数**，返回值变成 `Object`） |

> [!warning] 为什么返回值是 `Object` 而不是 `Int`？（易错点，必背）
> 「通常我们写的回调方法是不会有返回值的」，**这里的返回值 `Object` 有两种情况**：
>
> | 情况 | 返回值含义 | 说明 |
> |---|---|---|
> | **① 挂起函数同步返回** | **函数的实际返回值就是它作为挂起函数的返回值** | **作为参数传入的 `Continuation` 的 `resumeWith` 不会被调用**。`notSuspend` 尽管看起来似乎调用了 `resumeWith`，**不过调用对象是 `SafeContinuation`**，因此它的实现属于**同步返回** |
> | **② 挂起函数挂起，执行异步逻辑** | **函数的实际返回值是一个「挂起标志」** | **通过这个标志，外部协程就可以知道该函数需要挂起等待异步逻辑执行** |
>
> 这个标志是**一个常量，定义在 `Intrinsics.kt` 当中**：
> ```kotlin
> public val COROUTINE_SUSPENDED: Any
>     get () = CoroutineSingletons. COROUTINE_SUSPENDED
> internal enum class CoroutineSingletons {
>     COROUTINE_SUSPENOED, UNDECIDED, RESUMED
> ```
>
> → 三个枚举值的含义（语料未展开，按命名推断处已标注）：**`COROUTINE_SUSPENDED` = 已挂起**、`UNDECIDED` = 未决（初始态）、`RESUMED` = 已恢复。这是 `SafeContinuation` 实现「**只有发生异步调用时才挂起**」的**状态依据**。
>
> **OCR / 语料说明**：`COROUTINE_SUSPENOED` 为语料中的拼写（应为 `COROUTINE_SUSPENDED`）；该代码段**缺少结尾的 `}`**，原文此处缺失，不补写。

> [!note] 由此解释「为什么挂起函数能调普通函数，反之不行」
> **「现在大家知道了原来挂起函数就是普通函数的参数中多了一个 `Continuation` 实例，难怪挂起函数总是可以调用普通函数，普通函数却不可以调用挂起函数。」**
> → 本质：**调用挂起函数需要额外提供一个 `Continuation` 实参**，普通函数的作用域里没有这个隐含参数，所以编不过。

**代码清单 3-10：使用 Kotlin 反射调用挂起函数（p50-51）**

```kotlin
val ref= :: notSuspend
val r es ult = ref.call (object: Continuation<Int>{
    override val context = EmptyCoroutineContext
    overri de fun r esumeWith(result: Res ult<I nt> ) {
        println ("resumeWi th: ${result. getOrNull ()}")
    }
} )
```

> [!note] 反射验证的要点
> - **我们虽然没有办法直接在普通函数中调用挂起函数，但可以拿到它的函数引用，用反射调用它**；
> - **调用的时候如果你不传入参数，运行时就会提示你它需要一个参数，这个参数正是 `Continuation`。**

> [!note] 全章最重要的一句话（必背，回答「为什么要有协程体」）
> **「为什么 Kotlin 语法要求挂起函数一定要运行在协程体内或者其他挂起函数中呢？答案就是，任何一个协程体或者挂起函数中都有一个隐含的 `Continuation` 实例，编译器能够对这个实例进行正确传递，并将这个细节隐藏在协程的背后，让我们的异步代码看起来像同步代码一样。」**
>
> → 这句话是理解**「异步代码同步化写法」**的总纲：**不是运行时真的同步了，而是编译器把回调链（CPS）藏起来了**。

> [!warning] 版本注意事项（原书注释）
> **通过反射在普通函数中直接调用挂起函数的写法在 Kotlin 1.3.60 中仍然可以通过编译，但不排除将来被禁用。**（本笔记成文时该写法已不可依赖，仅作研究手段。）

#### 3.3 协程的上下文（p51）

> [!abstract] 本节主线
> **`Continuation` 除了可以通过恢复调用来控制执行流程的异步返回以外，还有一个重要的属性 `context`，即协程的上下文。**
> 本节把 [[CoroutineContext]] 当成一个**集合**来讲：**空集合（3.3.1）→ 元素怎么定义（3.3.2）→ 元素怎么用（3.3.3）**。

##### 3.3.1 协程上下文的集合特征（p51）

> [!note] 先建立直觉：什么是「上下文」
> 上下文很容易理解也很常见，例如：
>
> | 场景 | 上下文 | 共同职责 |
> |---|---|---|
> | Android | **`Context`** | 主要承载**资源获取、配置管理**等工作，是**执行环境相关的通用数据资源的统一提供者** |
> | Spring | **`ApplicationContext`** | 同上 |
> | 协程 | **`CoroutineContext`** | 同上；**「它的数据结构的特征甚至更加显著」** |

> [!note] 核心考点：协程上下文 ≈ 一个不可变的 List（内部实现是单链表）
> **其实现与 `List`、`Map` 这些我们耳熟能详的集合非常类似。**

**代码清单 3-11：List 与协程上下文的空值（p51）**

```kotlin
var list: List<Int> = emp-tylist ()
var coroutineContext: CoNJuti neContext = EmptyCoroutineContext
```

> [!note] `EmptyCoroutineContext`
> **`EmptyCoroutineContext` 是一个标准库已经定义好的 `object`，表示一个空的协程上下文，里面没有数据。**
> （OCR 说明：`emp-tylist ()` 应为 `emptyList()`；`CoNJuti neContext` 应为 `CoroutineContext`。代码按语料原样保留。）

**代码清单 3-12：List 添加元素（p52）**

```kotlin
list += 0 //... CD
list += listOf(l, 2, 3) //... ®
```

> [!note] 两个动作的含义
> - **① 处** = **添加单个元素**，得到**一个新的 `List<Int>` 实例**赋值给 `list`；
> - **② 处** = **添加另外一个 `List<Int>` 的所有元素**，得到**一个新的 `List<Int>` 实例**赋值给 `list`。
>
> → 关键词是「**新的实例**」：协程上下文**不可变**，每次 `+=` 都产生新对象（与 `List` 一致）。

> [!warning] 语料笔误标注
> 原文在解释代码清单 3-12 时写的是「**代码清单 3-13 的 ① 处**」「**(2)处**」，而实际引用的是**代码清单 3-12**。此处为**原书笔误**，按语义应为代码清单 3-12 的 ①、② 处。

**那么协程上下文的元素类型是什么？**

```kotlin
interface Element : CoroutineContext {
    public val key: Key<*>
    ...
    ／／省略部分逻辑
```

> [!note] `Element` 的两个重点（原书明确说「重点有两个」）
>
> | # | 重点 | 解释 |
> |---|---|---|
> | ① | **`Element` 本身也实现了 `CoroutineContext` 接口** | 「这看上去就好像 **`Int` 实现了 `List<Int>` 接口**一样，这很奇怪」——**其实这主要是为了 API 设计方便**；**`Element` 中是不会存放除了它自己以外的其他数据的** |
> | ② | **`Element` 接口中有一个属性 `key`，这个属性很关键** | `List` 中的元素都有一个 **`index`** 表示元素的索引；**协程上下文元素的 `key` 就是协程上下文这个集合中元素的索引**。不同之处是**这个索引「长」在了数据里面**，这意味着**协程上下文的数据在「出生」时就找到了自己的位置** |

> [!info] 为什么拿 List 类比而不是 Map？（原书注释，易被忽略但很关键）
> 「通过前面对协程上下文的介绍，可能读者会觉得它与 **`Map`** 的定义似乎更接近。那么本节为什么要用协程上下文与 **`List`** 做类比呢？」
>
> | 理由 | 说明 |
> |---|---|
> | ① **Key 类型** | **`List` 的 Key 类型是固定的 `Int`，`Map` 的 Key 类型可以有多种** |
> | ② **内部实现** | **协程上下文的内部实现实际上是一个单链表**，这也正反映出它与 `List` 之间的关系 |
>
> → 复习结论：**`CoroutineContext` = 用「单链表」实现的、「自带 Key 的元素」组成的不可变集合**；`+` 运算本质是**链表合并，相同 Key 的元素会被覆盖（后者胜）**。

##### 3.3.2 协程上下文元素的实现（p52）

> [!note] 用抽象类简化实现
> 「现在我们只知道接口，实际上它还有一个抽象类，能让我们在实现协程上下文的元素时更加方便」：
> ```kotlin
> abstract class AbstractCoroutineContextElement(
>     public override val key : Key<*>
> ) : Element
> ```
> **创建元素不难，提供对应的 `Key` 即可。**

**代码清单 3-13：协程名的实现（p53）**

```kotlin
class CoroutineName(val name: String) : AbstractCoroutineContextElement(Key) {
    companion object Key: CoroutineContext.Key<CoroutineName>
}
```

**代码清单 3-14：协程异常处理器的实现（p53）**

```kotlin
class CoroutineExceptionH:andler(val onErrorAction: (Throwable) ➔ Unit)
: AbstractCoroutineContextElement(Key) {
    companion object Key: CoroutineContext.Key<CoroutineExceptionHandler>
    fun onError(error: Throwable) {
        error. printStackTrace ()
        onErrorAction(error)
```

> [!note] 两个标准元素的用途（原书强调「这两类元素并不是我们随便定义的，后面会有它们各自的用处」）
>
> | 元素 | 用途 |
> |---|---|
> | **`CoroutineName`** | **允许我们为协程绑定一个名字** |
> | **`CoroutineExceptionHandler`** | **允许我们在启动协程时安装一个统一的异常处理器** |
>
> （OCR 说明：`CoroutineExceptionH:andler` 应为 `CoroutineExceptionHandler`；`➔` 为 `->`；代码**缺少收尾的 `}`**，语料缺失，不补写。）

> [!note] 写法模式小结（自定义上下文元素的固定套路）
> 1. 继承 `AbstractCoroutineContextElement(Key)`；
> 2. 在 `companion object` 中定义一个**同名的 `Key` 对象**，类型为 `CoroutineContext.Key<自身类型>`；
> 3. 用 `companion object Key : ...` 的写法，**让「类名」既能当类型又能当 Key 用**（这正是 `context[CoroutineName]` 能工作的原因，见 3.3.3）。

##### 3.3.3 协程上下文的使用（p53）

**代码清单 3-15：向协程上下文中添加元素（p53）**

```kotlin
coroutineContext += Corout ineName("co-01")
coroutineContext += Corout ineExceptionHandler {
    ...
    II省略
    e rrorAction
    的逻揖
}
```

当然也可以这样（**一次性添加多个**）：

```kotlin
coroutineContext += Corout i neName("co-01 ") + CoroutineExceptionHanctler {
    ...
    II省略
    errorActio n
    的逻辑
}
```

> [!note] 为什么第二种写法合法
> **「这里类似于 `list += listOf(1, 2, 3)`，因为等号右边得到的实际上是一个 `CoroutineContext` 类型。」**
> → `CoroutineName(...) + CoroutineExceptionHandler {...}` 先用 `+` 合并成一个 **`CoroutineContext`**，再 `+=` 进去。**这正是 3.3.1 里「`Element` 自身也是 `CoroutineContext`」这一设计的直接收益。**

**代码清单 3-16：为协程添加上下文（p54）**

```kotlin
suspend {
    ...
    II省略协程体
}.startCoroutine(object: Continuation<Int> {
    ...
    II省略其他逻辑
    overr ide val context= coroutineContext
})
```

> [!note] 绑定方式
> **把这个定义好的上下文赋值给作为完成回调的 `Continuation` 实例，这样就可以将它绑定到协程上了。**
> **「绑定了协程上下文，我们的协程就初步成型了。」**

**代码清单 3-17：使用异常处理器处理未捕获的异常（p54）**

```kotlin
override fun resumeWith(result: Result<Int>) {
    result. onFailure {
        context[CoroutineExceptionHandler] ?.onError(it)
    }
}
```

> [!note] 代码清单 3-17 的四个要点
> 1. **不管结果如何，`Continuation<T>` 的 `resumeWith` 一定会被调用**；
> 2. 如果有异常出现，**就从协程上下文中找到我们设置的 `CoroutineExceptionHandler` 的实例，调用 `onError` 来处理异常**；
> 3. **我们也有可能没设置 `CoroutineExceptionHandler`，因此 `context[CoroutineExceptionHandler]` 的结果是可空类型**（所以要用 `?.`）；
> 4. **注意：`context[CoroutineExceptionHandler]` 中的 `CoroutineExceptionHandler` 实际上是异常处理类的伴生对象，也就是它在协程上下文中的 `Key`。**

**代码清单 3-18：在协程内部获取上下文（p54-55）**

```kotlin
suspend {
    println("In Coroutine [${coroutineContext[CoroutineName]} ]." )
    100
}. startCoroutine (object : Continuation<Int> {... }
```

> [!note] 协程内部取上下文的方式
> **在协程内部可以通过 `coroutineContext` 这个全局属性直接获取当前协程的上下文，它也是标准库中的 API。**
> → 复习联结点：这就是第 5-6 章里 `coroutineContext[Job]`、`coroutineContext[ContinuationInterceptor]` 等写法的由来；`coroutineContext` 能「凭空」拿到上下文，靠的正是 3.2.3 说的**那个被编译器隐藏传递的隐含 `Continuation`**（它的 `context` 属性）。

#### 3.4 协程的拦截器（p55）

> [!abstract] 本节主线 —— 回答「协程如何处理线程的调度」
> 已知三件事：**① 可以调用挂起函数实现挂起；② 可以通过 `Continuation` 的恢复调用实现恢复；③ 可以通过绑定上下文来设置数据丰富协程的能力**。
> 那么最关心的问题来了：**协程如何处理线程的调度？**
> → 答案组件：**在 `Continuation` 和协程上下文的基础上，标准库又提供了一个叫作拦截器（Interceptor）的组件，它允许我们拦截协程异步回调时的恢复调用。既然可以拦截恢复调用，那么想要操纵协程的线程调度应该不是什么难事。**
> （**有关线程调度的话题见 5.4 节**，本节只讲拦截器的工作机制及使用方法。）

##### 3.4.1 拦截的位置（p55）

**代码清单 3-19：挂起点与恢复调用的关系（p55）**

```kotlin
suspend {
    suspendFunc02 ("Hello", "Kotlin")
    suspendFunc02 ("Hello", "Coroutine")
}.startCoroutine(object  Continuation<Int> {
    ...
    II省略
})
```

> [!note] 问题：这个过程中发生了几次恢复调用？
> 启动了一个协程，并在其中调用了**两次**挂起函数 `suspendFunc02`，「这个挂起函数每次执行都会异步挂起（见代码清单 3-8）」。
>
> | 恢复调用的来源 | 次数 |
> |---|---|
> | **协程启动时调用一次** —— 通过恢复调用来开始执行**协程体从开始到下一次挂起之间**的逻辑 | **1** |
> | **挂起点处如果异步挂起，则在恢复时会调用一次** —— 这个过程中有**两次**挂起 | **n = 2** |
>
> **结论（必背公式）：恢复调用的次数为 `1 + n` 次，其中 `n` 是协程体内真正挂起执行异步逻辑的挂起点的个数。**

> [!info] 建议复习原书图表：第 56 页 - 图 3-2 协程执行状态流转
> 核心结论：图中 ①、② 表示协程执行过程中**遇到挂起函数调用**，两条分支路径的性质完全不同：
>
> | 路径 | 触发条件 | 名称 |
> |---|---|---|
> | **① 挂起函数直接同步返回** | 其原因可能是**提前启动的异步任务已经执行完成，结果已经存在** | **快路径（fast path）** |
> | **② 异步任务的结果尚未就绪，因此需要挂起** | 在异步任务完成时**结果通过 `Continuation` 的恢复调用返回** | **慢路径（slow path）** |
>
> → 一句话：**有没有真正挂起，决定于走 fast path 还是 slow path；只有 slow path 才计入恢复次数 `n`。**

> [!warning] 易错点：完成回调的那次恢复**不算**在 `1+n` 里
> **「协程结束之后，作为完成回调传入的 `Continuation` 实例也会存在恢复调用，不过它不属于当前协程内部的 `Continuation`，因此不算在调用次数中。事实上，完成回调的恢复调用是发生在最后一次协程体自身的恢复调用当中的。」**
> → 即：**完成回调的 `resumeWith` 是被「最后一次协程体恢复调用」顺带触发的**，不是独立的一次。

##### 3.4.2 拦截器的使用（p56）

> [!note] 核心考点：拦截器本身就是一类上下文元素
> **「挂起点恢复执行的位置都可以在需要的时候添加拦截器来实现一些 AOP 操作。拦截器也是协程上下文的一类实现」** ——
> **定义拦截器只需要实现拦截器的接口，并添加到对应的协程的上下文中即可。**

**代码清单 3-20：打印日志的拦截器（p56）**

```kotlin
class Loginterceptor: Continuationinterceptor {
    override val key= Continuationinterceptor
    override fun <T> interceptContinuation(continuation: Continuation<T>)
    = LogContinuation(continuation)
}
class LogContinuation<T>(private val continuation: Continuation<T>)
: Continuation<T> by continuation {
    override fun resumeWith(result: Result<T>) {
        println("before resumeWith: $result")
        con t inuation.resumeWith(result)
        println("after resumeWith.")
    }
}
```

> [!note] 拦截器实现三要素（拆解代码清单 3-20）
>
> | 要素 | 写法 | 说明 |
> |---|---|
> | ① 实现接口 | `class LogInterceptor : ContinuationInterceptor` | 拦截器 = 上下文元素的一种 |
> | ② 固定 Key | `override val key = ContinuationInterceptor` | **「拦截器的 Key 是一个固定的值 `ContinuationInterceptor`，协程执行时会通过这个 Key 拿到拦截器并实现对 `Continuation` 的拦截」** |
> | ③ 关键拦截函数 | `override fun <T> interceptContinuation(continuation: Continuation<T>): Continuation<T>` | **「拦截器的关键拦截函数是 `interceptContinuation`，可以根据需要返回一个新的 `Continuation` 实例」** |
>
> `LogContinuation` 用 **`by continuation`（类委托）** 实现 `Continuation<T>`，只重写 `resumeWith` 前后各打一条日志 —— 这是**装饰器模式**的典型写法，也是 `Dispatcher` 实现线程切换的同一套路。

**代码清单 3-21：添加打印日志的拦截器（p57）**

```kotlin
suspend {
    ...
    II省略
}.startCoroutine(object : Continuation<Int> {
    override val context = Loglnterceptor()
    ...
    II省略
    resumeWith
})
```

**运行结果（原样保留）**

```
before resumeWi th: Success (kotlin. Unit) //... <D
after resumeWith.
before resumeWith: Success(S)
after resumeWith.
before resumeWith: Success(S)
Coroutine End: Success(S)
after resumeWith.
```

> [!note] 输出解读（对照 3.4.1 的 `1+n` 公式）
>
> | 输出行 | 对应哪次拦截 |
> |---|---|
> | ① 处 `before resumeWith: Success(kotlin.Unit)` | **协程启动执行的第一次拦截**（作者提示：**回想 3.1.2 节中启动时的 `Continuation` 的结果类型** —— 启动用的是 `Continuation<Unit>`，所以这里结果是 `Unit`） |
> | 中间两组 `before/after` | **协程执行中，拦截器在两次挂起函数的恢复调用处又分别执行了两次拦截**（对应代码清单 3-19 的两次 `suspendFunc02`） |
> | 最后 `Coroutine End: Success(S)` 前夹着的 `before` 与其后的 `after` | 完成回调（`completion`）的那次恢复调用**也被拦截**了（它发生在最后一次协程体恢复调用当中） |
>
> → 由此可数出：**拦截器拦到了 1（启动）+ 2（挂起点恢复）+ 1（完成回调）= 4 次**，而协程**内部**的恢复调用次数仍是 `1 + n = 3`（完成回调那次不计入，见 3.4.1 的警告）。

> [!info] 建议复习原书图表：第 58 页 - 图 3-3 协程体的实现关系（含拦截器，UML 类图）
> 核心结论：`«anonymous» anonymous(invokeSuspend())` → 被 `LogContinuation(-continuation: Continuation)` 包住 → 再被 `SafeContinuation(-delegate: Continuation)` 包住。
> **即：协程体在挂起点处先被拦截器拦截，再被 `SafeContinuation` 保护了起来；想要让协程体真正恢复执行，先要经过这两个过程** —— **「这也为协程支持更加复杂的调度逻辑提供了基础。」**

##### 3.4.3 拦截器的执行细节（p57）

> [!note] 核心考点：`SafeContinuation.delegate` 的真实身份随拦截器改变
> - 前面讨论中提到的「马甲」**`SafeContinuation`**，其内部有个叫作 **`delegate`** 的成员，**之前称之为协程体**；
> - **之所以可以这么讲，主要是因为之前没有在协程中添加拦截器**；
> - **而添加了拦截器之后，`delegate` 其实就是拦截器拦截之后的 `Continuation` 实例了** —— 例如**在代码清单 3-20 中，`delegate` 其实就是拦截之后的 `LogContinuation` 的实例**。

> [!note] 恢复一条挂起的协程要经过哪几层？（结论版顺序）
> 1. `Continuation.resumeWith(...)` → 命中 **`SafeContinuation`**（马甲）；
> 2. `SafeContinuation` 判断状态（`UNDECIDED` / `COROUTINE_SUSPENDED` / `RESUMED`），决定是否真的算挂起；
> 3. 转交 **`delegate`** → 即**拦截器返回的 `LogContinuation`**（若无拦截器则直接是协程体那个匿名内部类）；
> 4. 最终到达**协程体匿名内部类的 `invokeSuspend()`**，由 [[状态机]] 的 `label` 决定跳到哪个挂起点继续执行。
>
> → **这是「线程调度」能被插进来的根本原因**：只要把 `LogContinuation.resumeWith` 里的 `println` 换成「切到某个线程池执行」，就得到了 [[Dispatchers]] 的雏形（详见 5.4 节）。

> [!note] 拦截器的其他用途
> **「除了打印日志，拦截器的作用还有很多，最常见的就是控制线程的切换，相关内容请参考后续调度器实现的内容。」**

#### 3.5 Kotlin 协程所属的类别（p58）

> [!abstract] 本节立场（先讲方法论，再讲结论）
> **「我们将按调用栈、对称性对协程进行分类，但这个分类并不是绝对的。同时，分类的目的是提供一个审视协程的角度和思路，而非分类本身。因此如果过分追求分类的结果，反而本末倒置。」**
> → 复习时不要背「Kotlin = 无栈非对称」这句话当教条，要能说出**为什么两种说法都成立**。

##### 3.5.1 调用栈的广义和狭义（p58）

> [!note] 先提出问题
> 按调用栈分类，**主要是考虑协程有无自己的调用栈以提供在任意嵌套层次都可以挂起恢复的能力**。
> **`async/await` 中的 `async` 函数或者 Kotlin 协程中的 `suspend` 函数都是可以在任意嵌套层次中挂起的**，那么我们**为什么也把它们归类为无栈协程的实现呢？**
> → **因为它们只能在自己类别的函数内任意嵌套，普通函数内却不行。**

> [!note] 关键在「调用栈」怎么定义（核心对比表）
> **「确定协程是否有栈，关键在于我们如何定义『调用栈』。」**
>
> | 视角 | 「调用栈」的定义 | 推论 | Kotlin 协程的结论 |
> |---|---|---|---|
> | **狭义** | **调用栈是用以存储子例程运行数据的数据结构；函数是一种子例程，因而通常狭义上讲，调用栈就表示线程的函数调用栈** | **既然无法在任意层次「普通函数」调用内实现挂起** | **可将 Kotlin 协程视为「无栈协程」的实现** |
> | **广义** | **子例程指的是一段程序指令序列，涵盖的范围比较宽泛，我们也可以认为它是一种特殊的协程**；**如果协程当中存在某种数据结构可以在挂起时保存协程的执行状态，并在后续能够以此恢复协程的执行，那么实际上这就是协程的调用栈了** | **只要调用栈存在，协程就可以在任意层次函数嵌套内实现挂起**；以 Kotlin 为例，其**能够在任意层挂起函数的调用内实现挂起** | **也可以将 Kotlin 协程视为一种「有栈协程」的实现** |

> [!info] 建议复习原书图表：第 59 页 - 图 3-4 Roman Elizarov 关于 Kotlin 协程是否有栈的分析（StackOverflow 回答截图，p59）
> 核心结论（作者引用 **Kotlin 协程主要设计者和开发者之一 Roman Elizarov** 在 StackOverflow 上的回答）：
> - 按照 **“Revisiting Coroutines”** 中的定义，**Kotlin 协程的实现似乎更接近有栈协程**；
> - 但 **Elizarov 更倾向于认为：有栈和无栈协程因为概念界定不是特别清晰而经常被人混淆，因此不用过于纠结分类问题**；
> - 原话要点（语料为 OCR 抽取的英文，**保留原文，错字未改**）：
>
> ```
> 3 • Frankly, I don't know what the term 伸stackful coroutine" means. I have not seen any formal/technical
> 严 definition of this term and I've seen different people using it in completely contradictory ways. I'd avoid using
> the term "stackful coroutine" altogether. What I can say for sure, and what is easy to verify, is that Kotlin
> coroutines are way closer to Quasar and are vey much unlike C#. Putting Kotlin corutines into the same bin
> as C# async does not seem right regardless of your particular definition of the word
> 鹹stackful coroutine" - Roman Elizarov Mar 27'17 at t9:41
> 8 .._ I'd classify coroutines in various languages in the following way: C#, JS, etc have future/promise-based
> 卢 coroutines. Any asynchronous computation in these languages must return some kind of future-like objecl It
> is not really fair to call them stackless. You can exp 「ess async computations of any depth, it is just
> syntactically and implementatio尸wise inefficient with them. Kotlin, Quasar, etc have
> suspension/continuation-bas的coroutines. They are strictly more powerful, because they can be used with
> future-like objects or without them, using suspending functions alone. - Roman Elizarov Ma 「27'17 at 20:01
> ```
>
> **把这段英文的要点提炼成表格（便于复习）：**
>
> | 分类 | 代表语言 | 特征 | Elizarov 的评价 |
> |---|---|---|---|
> | **future/promise-based coroutines** | **C#、JS** 等 | **任何异步计算都必须返回某种 future-like 对象**；说它们 stackless **「并不公平」**，因为**你可以表达任意深度的异步计算，只是在语法和实现上比较低效** | — |
> | **suspension/continuation-based coroutines** | **Kotlin、Quasar** 等 | 基于**挂起 / 续体** | **「严格来讲更强大（strictly more powerful）」，因为它们既可以与 future-like 对象一起使用，也可以完全不用，仅靠挂起函数就够了** |
>
> 另外两句关键判断：**「Kotlin 协程way closer to Quasar and are very much unlike C#」**；**无论你怎么定义 "stackful coroutine"，把 Kotlin 协程和 C# async 归为一类都是不合适的。**

> [!warning] OCR 说明（图 3-4）
> 该段英文为扫描件 OCR 结果，存在大量错字（`伸stackful` / `鹹stackful` / `vey` / `corutines` / `objecl` / `exp 「ess` / `implementatio尸wise` / `continuation-bas的` / `Ma 「27'17` / `t9:41` 等）。**以上按语料原样保留未做修正**，阅读时请对照 StackOverflow 原回答（2017-03-27）理解。

> [!note] 3.5.1 的最终结论（一句话背下来）
> **狭义上 Kotlin 协程是无栈协程（普通函数不能挂起）；广义上它可以被视为有栈协程（任意层次 `suspend` 函数嵌套内都能挂起）。** 两种说法都成立，取决于「调用栈」的定义。

##### 3.5.2 调度关系的对立与统一（p59）

> [!note] 两种调度关系各自的性格（对比表）
>
> | 类别 | 特点 | 关键词 | 心智模型 |
> |---|---|---|---|
> | **非对称协程** | **通常来讲，非对称的协程 API 设计更符合我们的思维习惯** | **「调用有来有回，形成闭环」** | 函数调用式：`resume` 出去、`yield` 回来，成对出现 |
> | **对称协程** | **更能体现出协程的独立性和协作性** | **独立性**：各协程之间**不会因调用关系而存在从属关系**；**协作性**：对称的协程尤其需要**明晰自身职责**，**就像生产线上的不同环节一样有序配合** | 流水线式：每个环节各司其职，权力在环节之间流动 |

> [!note] 为什么多数语言只提供非对称协程 API？（原书给出的理由，值得背）
> **「实践中，多数语言仅支持非对称的协程，这并不是因为对称协程的实现比较困难，而是因为即便提供了对称协程的 API，开发者在使用它们构建程序时仍然会倍感头疼。」**
> → **难点在「用」，不在「实现」。**

> [!note] 对立统一：非对称是底座，对称是上层封装
> - **作为理论探讨，通过非对称协程来进一步封装实现一套对称协程的 API 也并非难事**；
> - **尽管很明显 Kotlin 的挂起函数是非对称调用的例子，Kotlin 一样可以有自己的对称协程的实现（见 4.3.2 节）**。
>
> → 复习联结点：**Kotlin 的 `Channel` 正是这一思路的产物**（见第 2 章 2.2.2 与 [[第4章 Kotlin 协程的拓展实践]] 4.3.2）。

#### 3.6 本章小结（p60）

> [!abstract] 小结要点
> - 本章**对 Kotlin 协程的基础设施做了详细介绍**；
> - **「协程，就是一个支持挂起和恢复的程序，而 Kotlin 协程是基于 `Continuation` 来实现挂起和恢复的。」**（本章的中心句）
> - 后续章节将**运用协程的基础设施来设计和实现不同风格的复合协程**，逐步加深对协程基本原理的认识和理解，为生产环境实践奠定基础。

> [!info] 语料跨章提示
> 本篇 p61-62 的尾部内容已切入**第 4 章《Kotlin 协程的拓展实践》**（章首引言 + **4.1 序列生成器** 开头 + **4.1.1 仿 Python 的 Generator 实现** 的开篇与代码清单 4-1）。该部分归入 [[第4章 Kotlin 协程的拓展实践]] 笔记，此处不重复展开。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. Kotlin 协程的两个层次是什么？「简单协程」与「复合协程」如何定义？（基础设施层=标准库 API / 业务框架层=第 5 章；基础设施创建的=简单协程，业务层封装后的=复合协程）
> 2. `createCoroutine` 的 Receiver、参数、返回值分别是什么？创建后会不会立即执行？（`suspend () -> T` 协程体 / `completion: Continuation<T>` 完成回调 / 返回 `Continuation<Unit>`；**不会立即执行**）
> 3. 协程体的返回值与异常如何传出？（`Result.success(5)` / `Result.failure(exception)`）
> 4. 为什么 `continuation.resume(Unit)` 能触发协程体执行？（返回的 `Continuation` 是**套了几层马甲的协程体**；`SafeContinuation` 是马甲，`delegate` 才是本体）
> 5. 编译生成的匿名内部类类名长什么样？继承自谁？协程体对应哪个方法？（`<FileName>Kt$<FunctionName>$continuation$1`；继承 `SuspendLambda`；对应 **`invokeSuspend()`**，该方法声明在父类 **`BaseContinuationImpl`**）
> 6. `startCoroutine` 与 `createCoroutine` 的差异？（除返回值类型外完全一致；前者立即执行）
> 7. 带 Receiver 的协程体 API 多了什么？`R` 的两个作用？（`receiver: R`；**提供作用域（可用其函数/状态）** 与 **增加限制**）
> 8. 为什么需要自己封装 `launchCoroutine`？（**Kotlin 没有直接声明带 Receiver 的 Lambda 表达式的语法**，靠编译器推导 Receiver 类型来绕开）
> 9. `@RestrictsSuspension` 的作用与标准库用例？（协程体内**无法调用外部的挂起函数**；**标准库的 `SequenceBuilder` 用了这个注解**，见 4.1.2）
> 10. `suspend fun main` 的真相是什么？（**不是真正的程序入口，JVM 不懂 Kotlin 协程**；编译器生成真正的 `main`，内部调用 **`runSuspend`**）
> 11. `runSuspend` 做了哪三步？`RunSuspend` 是什么？（`val run = RunSuspend()` → `block.startCoroutine(run)` → `run.await()`；`RunSuspend` 是 `Continuation` 实现，作为整个程序的完成回调）
> 12. 挂起函数的调用规则？两派函数各能调谁？（挂起函数只能在协程体或其他挂起函数内调用；挂起函数可调用任何函数，普通函数只能调普通函数）
> 13. **「挂起函数不一定真的会挂起」** 是什么意思？（它只是**提供了挂起的条件**；真正挂起取决于是否发生异步调用）
> 14. 判定是否真挂起的准则是什么？（**`resume` 与对应挂起函数的调用是否在相同的调用栈上**；两类做法：切换线程 / 不切线程但保存 `Continuation` 延后调用（事件循环，如 Android `Looper`、JS 主线程事件循环、Lua 风格））
> 15. `Continuation` 恢复调用的四种写法？（`resumeWith(Result.success(v))` / `resume(v)` / `resumeWith(Result.failure(t))` / `resumeWithException(t)`）
> 16. CPS 变换是什么？挂起点信息被保存到哪里？（通过传递 `Continuation` 来控制异步调用流程；**保存到 `Continuation` 对象中**，作为普通对象占用内存非常小）
> 17. `suspend () -> Int` 在 Java 看来是什么签名？（**`(Continuation<Integer>) -> Object`**）
> 18. 返回值 `Object` 的两种情况分别是什么？挂起标志常量定义在哪？（同步返回=实际返回值；挂起=返回**挂起标志 `COROUTINE_SUSPENDED`**，定义在 **`Intrinsics.kt`**；枚举 `CoroutineSingletons { COROUTINE_SUSPENDED, UNDECIDED, RESUMED }`）
> 19. **为什么挂起函数必须运行在协程体或挂起函数中？**（因为那里**有一个隐含的 `Continuation` 实例**，编译器能对其正确传递并隐藏细节，让异步代码看起来像同步代码）
> 20. `CoroutineContext` 像什么集合？内部实现是什么？（**像 `List`（也像 `Map`）**；内部实现是**单链表**，不可变，`+=` 产生新实例）
> 21. `Element` 的两个重点？（① `Element` 本身也实现 `CoroutineContext`（为 API 方便，不存别的数据）；② `key` 属性 = 元素的索引，**「长」在数据里面**）
> 22. 为什么用 List 而不是 Map 类比？（List 的 Key 类型固定为 `Int`、Map 的 Key 类型可多种；**协程上下文内部实现是单链表**）
> 23. 自定义上下文元素的固定套路？（继承 `AbstractCoroutineContextElement(Key)` + `companion object Key : CoroutineContext.Key<自身>`）
> 24. `context[CoroutineExceptionHandler]` 里的 `CoroutineExceptionHandler` 是什么？结果为什么可空？（是**异常处理类的伴生对象 = 它在上下文中的 Key**；因为**可能没设置过**，所以结果可空，需 `?.`）
> 25. 协程内部怎么拿上下文？（通过标准库全局属性 **`coroutineContext`**）
> 26. 拦截器解决什么问题？它的 Key 是什么？关键拦截函数是什么？（**线程调度**问题；Key 是固定的 **`ContinuationInterceptor`**；**`interceptContinuation`**，返回一个新的 `Continuation`）
> 27. 恢复调用次数的公式？（**`1 + n`**，n = 真正挂起的挂起点个数；完成回调那次**不算在内**，它发生在最后一次协程体恢复调用当中）
> 28. 快路径 / 慢路径分别指什么？（**fast path**：挂起函数直接同步返回（异步任务已完成、结果已存在）；**slow path**：结果未就绪需挂起，完成后通过恢复调用返回）
> 29. 加了拦截器之后 `SafeContinuation.delegate` 变成了什么？（**拦截器拦截之后的 `Continuation` 实例**，如 `LogContinuation`）恢复一层协程要经过哪两层？（**先被拦截器拦截，再被 `SafeContinuation` 保护**）
> 30. Kotlin 协程在调用栈维度上为什么两种说法都成立？（狭义词 = 无栈（普通函数内不能挂起）；广义词 = 有栈（任意层 `suspend` 函数内可挂起））
> 31. Roman Elizarov 把协程分成哪两类？Kotlin 属于哪一类、为什么更强大？（**future/promise-based**（C#、JS）与 **suspension/continuation-based**（Kotlin、Quasar）；后者更强大：**可带也可不带 future-like 对象，仅靠挂起函数就够**）
> 32. 为什么多数语言只提供非对称协程 API？（**不是因为对称难实现，而是因为即便提供了，开发者用起来仍然头疼**）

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
- [[第2章 协程的基本概念]]
- [[第4章 Kotlin 协程的拓展实践]]
[[JVM]]
[[Dispatcher]]
[[协程]]
[[Flow]]
