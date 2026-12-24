---
title: "第2章 可读性 Readability（Item 11-18）"
source: "Effective Kotlin Best Practices (Marcin Moskala) (z-library.sk, 1lib.sk, z-lib.sk).pdf"
author: "Marcin Moskala"
book: "Effective Kotlin"
tags:
  - 编程语言
  - Kotlin
  - 最佳实践
  - 复习笔记
date: 2026-10-03
type: review-note
pages: "94-135"
status: 精读完成
rating: 核心必复习
source_chars: 45507
---

# 第2章 可读性 Readability（Item 11-18）

> [!abstract] 全章主线（p94-135）
> 本章开篇即纠正一个流行误解：**[[Kotlin]] 从来不以「极致简洁」为目标 —— 它被设计成一门「可读」的语言。**
> 引子（Martin Fowler, *Refactoring: Improving the Design of Existing Code*, p.15）：
> > **Any fool can write code that a computer can understand. Good programmers write code that humans can understand.**
>
> 作者用 **APL**（John Conway 的 **Game of Life** 实现）和 **J**（一行 `life=:[:+/(3 4=/[:+/(,/,"0/~i:1)|.])*.1,:]`）举例：它们是 code golf 冠军，也**荒谬地难读** —— 连世上那为数不多的资深 APL 开发者都很难懂。
> Kotlin 比流行语言简洁，来自它**消除了大量噪声（noise）—— 样板代码与重复结构**，目的是让开发者**专注于重要的东西**，从而**更可读**。
>
> 本章 8 个 Item：
> **Item 11 为可读性而设计（p96）→ Item 12 运算符语义应与函数名一致（p103）→ Item 13 避免返回或操作 `Unit?`（p108）→ Item 14 类型不明确时显式声明变量类型（p110）→ Item 15 考虑显式引用接收者（p112）→ Item 16 属性应表示状态而非行为（p120）→ Item 17 考虑使用命名参数（p126）→ Item 18 遵守编码规范（p133）**。

> [!tip] 复习路径建议
> - 先记住总纲：**编程主要是「读」而不是「写」**（Item 11 的认知负荷论证是所有后续 Item 的理论依据）。
> - Item 12-15 是**具体运算符/类型的可读陷阱**；Item 16-18 是**API 设计层面的可读性**。
> - 每看到一个建议，反问「它降低了谁的认知负荷」—— 这样能串起来。

---

## 全章结构概览

| Item | 主题 | 起始页 | 一句话规则 |
|---|---|---|---|
| Item 11 | Design for readability 为可读性设计 | p96 | 减少认知负荷：优先更少代码，**更要优先更通用的结构** |
| Item 12 | Operator meaning should be consistent with its function name 运算符语义应与函数名一致 | p103 | 重载 `plus` 就得真做加法；语义不一致就是坑 |
| Item 13 | Avoid returning or operating on `Unit?` 避免返回或操作 `Unit?` | p108 | `Unit?` 是「用 null 当 Boolean」的怪胎，改掉 |
| Item 14 | Specify the variable type when it is not clear 类型不明确时显式声明 | p110 | 看不出类型就写出来（呼应 Item 4） |
| Item 15 | Consider referencing explicitly receivers 考虑显式引用接收者 | p112 | 嵌套多个隐式 receiver 时用 `this@X` 标注清楚 |
| Item 16 | Properties should represent state, not behavior 属性表示状态而非行为 | p120 | 属性 = 状态/快的/幂等的；否则用函数 |
| Item 17 | Consider naming arguments 考虑使用命名参数 | p126 | 多参同类型、布尔标志、含默认值时用命名参数 |
| Item 18 | Respect coding conventions 遵守编码规范 | p133 | 遵循官方 style guide，别自创风格 |

---

## 第 2 章开篇：Kotlin 追求的是 readable，不是 concise（p94-95）

> [!info] 建议复习原书图表：第 94 页 - APL 版 Game of Life 插图
> 核心结论：作者用它证明 **「最短的代码 ≠ 最好的代码」** —— APL/J 之所以能在 code golf 里称王，恰恰是因为它们牺牲了人类可读性；而 Kotlin 的简洁是**消除噪声（样板代码、重复结构）的副产物**。

> [!note] 本章定位（原文）
> Kotlin 允许程序员设计**干净且有意义的代码与 API**，其特性让我们可以**隐藏或突出**任何想隐藏/突出的东西。
> 本章讲**如何明智地使用这些工具** —— 它是一篇导论，给出一组通用建议；**同时引入「可读性」这个概念，全书后面都会引用它**，尤其是 **Part 2: Abstraction design**（深入讨论类与函数设计）。

---

### Item 11: Design for readability 为可读性而设计（p96）

> [!abstract] Item 11 主线
> **实证观察**：开发者**读代码远多于写代码**。常见的估计是 —— **每写 1 分钟代码，要花 10 分钟读代码**（这个比例由 **Robert C. Martin 在《Clean Code》**中普及）。
> 作者的三条佐证：
> 1. **找 bug 时**：几乎每个程序员都有过「找了几周，最后改一行搞定」的经历；
> 2. **学新 API 时**：往往是通过**读代码**学的；
> 3. **理解逻辑 / 实现时**：我们总是在读。
>
> **结论（背下来）**：**Programming is mostly about reading, not writing.**（编程主要是关于读，而不是写。）

#### 11.1 降低[[认知负荷]] cognitive load：A / B 两个实现（p96-99）

```kotlin
// Implementation A
if (person != null && person.isAdult) {
    view.showPerson(person)
} else {
    view.showError()
}

// Implementation B
person?.takeIf { it.isAdult }
    ?.let(view::showPerson)
    ?: view.showError()
```

> [!question] 哪个更好？（先自己答，再看结论）
> **「行数少的就是好的」是幼稚的推理** —— 你完全可以把 A 的换行删掉，那不会让它更可读。
> **真正的判据**：我们能**多快理解**它。而这**很大程度取决于我们的大脑被训练了多少次来理解这个惯用法（idiom）**。

| 维度 | 实现 A | 实现 B |
|---|---|---|
| 使用的惯用法 | **通用惯用法**：`if/else`、`&&`、方法调用 | **Kotlin 特有**：safe call `?.`、`takeIf`、`let`、[[Elvis 运算符]] `?:`、**绑定函数引用** `view::showPerson` |
| 新手可读性 | **明显更高** | 低 |
| 资深 Kotlin 开发者 | 更快 | 也都认识（这些惯用法在 Kotlin 里很常见） |
| 修改成本 | 低 | 高（见下） |
| 调试难度 | **简单**（调试工具就是为这种基础结构设计的） | 难 |

> [!note] 四条反对过度依赖 B 的理由（原文）
> 1. **我们不只是给资深开发者写代码**：你招的那个 junior（在苦寻 senior 数月无果之后）很可能不知道 `let`、`takeIf`、绑定引用是什么，也极可能没见过这样用的 Elvis —— **他可能一整天都在琢磨这一小块代码**。
> 2. **即使资深 Kotlin 开发者，Kotlin 也不是他们唯一的语言** —— 大脑总要额外花点时间去识别 Kotlin 特有的惯用法。**作者自述：写了多年 Kotlin 之后，理解 A 依然比理解 B 快得多。**
> 3. **每个不那么常见的惯用法都引入一点复杂度**；当它们被摆在**同一条语句**里、要求你**几乎同时全部理解**时，**复杂度会迅速增长**。
> 4. **没那么常见、「创造性」的结构通常更不灵活、也不被工具很好地支持**。

**修改能力的对比**（假设要在 `if` 里加一个操作）：

```kotlin
if (person != null && person.isAdult) {
    view.showPerson(person)
    view.hideProgressWithSuccess()
} else {
    view.showError()
    view.hideProgress()
}

person?.takeIf { it.isAdult }
    ?.let {
        view.showPerson(it)
        view.hideProgressWithSuccess()
    } ?: run {
        view.showError()
        view.hideProgress()
    }
```

> **B 的代价**：加了操作后**用不了函数引用**了；往 else 分支（Elvis 右侧）加东西更麻烦 —— 必须用 `run`（或别的函数）才能在 Elvis 右边塞进**多于一个表达式**。

**加第三个分支的场景**：用 A，**IntelliJ 的重构**能轻松把 `if/else` 变成 `when`，再加分支很容易；同样的改动作用在 B 上会很痛苦，**大概得整个重写**。

> [!warning] 全章最值得一提的陷阱：A 和 B **行为并不等价**
> 原文直接问读者 Have you noticed that implementation A and B do not even work the same way?
> **差别在于：`let` 会返回 lambda 的结果。**
> 所以 —— **如果 `showPerson` 返回 `null`，那么 B 会连 `showError()` 也一起调用！**（A 完全不会。）
> **这条极其不明显**，它教会我们：**当我们使用不那么熟悉的结构时，更容易落进意外行为，而且自己也看不出来。**

> [!note] 本节的一般规则（Reduce cognitive load）
> 大脑靠**识别模式**来建立对程序如何工作的理解。谈可读性，就是要**缩短这段距离**。
> 我们偏好**更少的代码**，但**更偏好更通用的结构**；我们之所以认得出熟悉的模式，是因为**见得足够多**；我们总是**偏好在其它领域（disciplines）里也熟悉的结构**。

#### 11.2 不要走极端：`let` 也有好用法（p99-100）

> [!tip] 作者的自平衡
> 前面讲了 `let` 怎么被误用，**这不意味着 `let` 就该被彻底避免** —— 它是流行的惯用法，在很多合理语境下确实让代码更好。

**最正当的场景：可空的可变属性**（[[智能转换]] 用不了 —— 因为可变属性可能被别的线程修改）：

```kotlin
class Person(val name: String)
var person: Person? = null

fun printName() {
    person?.let {
        print(it.name)
    }
}
```

**另外两类合理用例 + 示例（两者还额外用到了函数引用）**：

```kotlin
students
    .filter { it.result >= 50 }
    .joinToString(separator = "\n") {
        "${it.name} ${it.surname}, ${it.result}"
    }
    .let(::print)

var obj = FileInputStream("/file.gz")
    .let(::BufferedInputStream)
    .let(::ZipInputStream)
    .let(::ObjectInputStream)
    .readObject() as SomeObject
```

| 用例 | 说明 |
|---|---|
| **把操作移到参数计算之后**（move operation after its argument calculation） | 第一个例子：先把整串拼好，再 `.let(::print)` |
| **用 decorator 包装对象** | 第二个例子：`FileInputStream` → `BufferedInputStream` → `ZipInputStream` → `ObjectInputStream` |

> [!warning] 原文存疑处（如实标注）
> 第二个例子写的是 **`var obj = FileInputStream(...)`**，上下文并无后续重新赋值，疑为 **`val obj`** 的笔误；此处如实保留原文写法，不替原文改正。

> [!note] 权衡收尾（原文）
> 这些例子中**我们都付出了代价** —— 代码更难调试，资浅 Kotlin 开发者更难理解。**但我们是「为了某些东西」而付费，看起来是一笔公平交易。**
> 真正的问题是：**当我们毫无理由地引入大量复杂度时**。
> 关于「什么时候这么做有意义」永远会有争论，**平衡这是一种艺术**。
> **关键认知**：要分辨不同结构**如何引入复杂度、又如何澄清事物** —— 尤其要记住：**当两个结构一起使用时，它们的复杂度通常远大于各自复杂度之和。**

#### 11.3 约定（Conventions）：Kotlin 里最糟糕的写法（p101-102）

> 背景：作者在**旧金山**的一次 workshop 上被问到「在 Kotlin 里能做出的最糟糕的事是什么」，他的答案是：

```kotlin
val abc = "A" { "B" } and "C"
print(abc) // ABC
```

让它成为可能只需要：

```kotlin
operator fun String.invoke(f: ()->String): String =
    this + f()

infix fun String.and(s: String) = this + s
```

**这段代码违反的四条规则**（本章后续会展开）：

| # | 违反的规则 |
|---|---|
| 1 | **违反了运算符含义** —— `invoke` **不该这样用**。**一个 String 是不能被调用的**（A String cannot be invoked） |
| 2 | **「lambda 作为最后一个参数」这一约定在这里令人困惑** —— 放在普通函数后面没问题，但**用在 `invoke` 运算符上要非常小心** |
| 3 | **`and` 显然是糟糕的 infix 方法名** —— 用 **`append` 或 `plus`** 会好得多 |
| 4 | **[[字符串拼接]] 语言早就提供了**，应该用它而不是重新发明轮子 |

> [!note] 承上启下
> 这些建议背后都有**守卫良好 Kotlin 风格的更一般的规则**。本章会从**第一个、聚焦运算符重载**的 Item 开始，覆盖最重要的那几条 —— 也就是 **Item 12**。

> [!question] 自测（Item 11）
> 1. 「编程主要是阅读而非书写」的比例估计是多少？出自谁的书？
> 2. A 与 B 不等价的具体差别是什么？（`let` 返回 lambda 结果 → `showPerson` 返回 null 时会怎样）
> 3. 反对过度使用 Kotlin 特有惯用法的 4 条理由？
> 4. 「两个结构一起使用时，复杂度通常___」？（填：远大于各自之和）
> 5. `let` 的三个合理用例？
> 6. `"A" { "B" } and "C"` 违反了哪四条规则？`invoke` 这个名字该怎么起才不违反？

---

### Item 12: Operator meaning should be consistent with its function name 运算符语义应与函数名一致（p103）

> [!abstract] Item 12 主线
> [[运算符重载]] Operator overloading 是一个强大的特性，**而且像多数强大特性一样危险**。
> 作者的话：**with great power comes great responsibility**（能力越大责任越大）。
> 作为 trainer，他常看到人们**初次发现运算符重载时就忘乎所以（get carried away）**。

#### 12.1 反面教材：把 `not` 当成阶乘（p103-104）

**正常实现（阶乘扩展函数）**：

```kotlin
fun Int.factorial(): Int = (1..this).product()

fun Iterable<Int>.product(): Int =
    fold(1) { acc, i -> acc * i }
```

因为是对 `Int` 的扩展函数，用起来很方便：

```kotlin
print(10 * 6.factorial()) // 7200
```

> 数学家知道阶乘有专门记号 —— **数字后一个感叹号**：`10 * 6!`
> Kotlin 不支持这种运算符。于是有 workshop 学员想到：用 **`not`** 来凑：
> ```kotlin
> operator fun Int.not() = factorial()
>
> print(10 * !6) // 7200
> ```

> [!warning] 答案：能做，但不该做（"We can do this, but should we? The simplest answer is NO."）
> 理由：**只需要读一眼函数声明就会发现，这个函数的名字是 `not`。**
> 这个名字意味着它是**逻辑运算**，而不是数值阶乘 —— **这样的用法会让人困惑并产生误导**。

#### 12.2 底层事实：运算符只是语法糖（p104-105）

> [!note] 核心考点
> **在 [[Kotlin]] 中，所有运算符都只是「具有具体名字的函数」的语法糖**（见下面那张表）。
> **每个运算符永远都可以改写成函数调用：** → `print(10 * 6.not()) // 7200`

> [!info] 建议复习原书图表：第 103-104 页 - 表「What each operator translates to in Kotlin」
> 核心结论：**这张表确立了 Kotlin 的一条重要设计决策 —— 每个运算符的「含义永远不变」**，它们一一对应到具有具体名称的函数（`plus`、`times`、`not`、`equal` 等），因此**读者永远可以从函数名反推语义**。
> 对比：像 **Scala** 这样的语言给予**无限的运算符重载能力**，这种自由度**已知被部分开发者严重滥用** —— 阅读使用陌生库的代码时，若运算符被赋予只有熟悉**范畴论（category theory）**的开发者才知道的含义，你必须先单独理解每个运算符、记住它在特定上下文里的意思，再把它们全部记在脑子里串起来才能读懂整条语句。

**例子：`x + y == z` 的等价展开**

```kotlin
x.plus(y).equal(z)
```

若 `plus` 声明了**可空返回类型**，则等价于：

```kotlin
(x.plus(y))?.equal(z) ?: (z === null)
```

> 这些是**有具体名字的函数**，而我们**期望所有函数都做它名字所指示的事**。这一点**极大地限制了每个运算符能用来干什么**。
> **用 `not` 返回阶乘，是对这一约定的明显破坏（a clear breach），永远不该发生。**

#### 12.3 语义不明确的情形（p105-107）

> [!question] 先看题，再看结论
> 「把一个函数 triple（乘三）」是什么意思？**不同人有不同理解**，而这就是最大的问题：**分不清某种用法是否满足约定。**

**理解一：生成另一个函数，它把原函数重复执行 3 次**

```kotlin
operator fun Int.times(operation: () -> Unit): ()->Unit =
{ repeat(this) { operation() } }

val tripledHello = 3 * { print("Hello") }

tripledHello() // Prints: HelloHelloHello
```

**理解二：直接把这个函数调用 3 次**

```kotlin
operator fun Int.times(operation: ()->Unit) {
    repeat(this) { operation() }
}

3 * { print("Hello") } // Prints: HelloHelloHello
```

> [!info] 原文脚注 17：两者的本质差别
> **第一个是「产出（producing）一个函数」，第二个是「调用（calling）一个函数」** —— 第一种乘法的结果是 **`()->Unit`**，第二种是 **`Unit`**。

**正例 1：改用描述性的扩展函数；想保持类运算符语法就加 `infix`（p106）**

```kotlin
infix fun Int.timesRepeated(operation: ()->Unit) = {
    repeat(this) { operation() }
}

val tripledHello = 3 timesRepeated { print("Hello") }
tripledHello() // Prints: HelloHelloHello
```

**正例 2：有时顶层函数更好 —— 「重复 3 次」标准库已经有了（p107）**

```kotlin
repeat(3) { print("Hello") } // Prints: HelloHelloHello
```

#### 12.4 什么时候可以破坏这条规则？（p107）

> [!tip] 唯一重要例外：**设计 [[DSL]] Domain Specific Language 时**
> 经典的 HTML DSL：
> ```kotlin
> body {
>     div {
>         +"Some text"
>     }
> }
> ```
> 为了往元素里加文本，这里用到了 **`String.unaryPlus`**。
> **这是可以接受的**，因为它**清楚地属于某个 DSL 的一部分** —— 在这个特定上下文中，「不同规则适用」**对读者而言并不意外**。

#### 12.5 Item 12 总结（p107）

- **谨慎地使用运算符重载**；
- **函数名必须与行为一致（coherent with its behavior）；**
- **避免语义不明确的用法** —— 改用具名描述性的**普通函数**来澄清；
- 若想要更像运算符的语法，用 **`infix` 修饰符**或**顶层函数**。

> [!question] 自测（Item 12）
> 1. `x + y == z` 展开成什么？如果 `plus` 可空呢？
> 2. `operator fun Int.not() = factorial()` 为什么违反约定？作者给的唯一合理例外是什么？
> 3. `Int.times(() -> Unit)` 的两种理解分别返回什么类型？推荐怎么改写？
> 4. Kotlin 与 Scala 在运算符重载自由度上的设计差异带来了什么后果？

---

### Item 13: Avoid returning or operating on Unit? 避免返回或操作 `Unit?`（p108）

> [!abstract] Item 13 主线
> 缘起：作者的一位好友在招聘流程中被问到 —— **「为什么有人会想让函数返回 `Unit?`？」**
> **理论答案**：`Unit?` **只有 2 个可能的值：`Unit` 或 `null`**，就像 `Boolean` 只有 `true` / `false`。因此**这两种类型是同构的（isomorphic），可以互换使用**。
> 那为什么用 `Unit?` 而不是 `Boolean`？作者说，**除了「能用 [[Elvis 运算符]] 或 safe call」之外，他想不出别的答案**：
>
> **不用 `Boolean`：**（p108）
> ```kotlin
> fun keyIsCorrect(key: String): Boolean = //...
>
> if(!keyIsCorrect(key)) return
> ```
> **用 `Unit?`：**
> ```kotlin
> fun verifyKey(key: String): Unit? = //...
>
> verifyKey(key) ?: return
> ```

> [!warning] 面试官漏掉的、远为重要的问题：**「但我们应该这么做吗？」**
> 作者的评价：**这个技巧在我们写代码的当下看着漂亮，但读代码时则未必。**
> 用 `Unit?` 表示逻辑值**具有误导性，并会导致难以察觉的错误**。
> 例证就是 Item 11 讨论过的那句：
> ```kotlin
> getData()?.let{ view.showData(it) } ?: view.showError()
> ```
> —— **当 `showData` 返回 null、而 `getData` 返回非空时，`showData` 和 `showError` 会被双双调用。**

**对比两种写法（p109）**：

```kotlin
if(!keyIsCorrect(key)) return

verifyKey(key) ?: return
```

> [!note] 结论性考点（作者原话）
> **I have never found even a single case when `Unit?` is the most readable option.**（我从未找到哪怕一个「`Unit?` 是最可读选项」的场合。）
> 它是**误导性且令人困惑的**，**几乎总应该用 `Boolean` 替代**。
> **因此一般规则是：我们应该避免返回或操作 `Unit?`。**

> [!question] 自测（Item 13）
> 1. `Unit?` 与 `Boolean` 为什么说是同构的？
> 2. 用 `Unit?` 的唯一表面收益是什么？作者的反例是什么？
> 3. 「几乎总应替换成 Boolean」的前提是什么？

---

### Item 14: Specify the variable type when it is not clear 类型不明确时显式声明变量类型（p110）

> [!abstract] Item 14 主线
> [[Kotlin]] 有很好的 [[类型推断]] 系统，**当类型对开发者来说很明显时**，允许我们省略：
> ```kotlin
> val num = 10
> val name = "Marcin"
> val ids = listOf(12, 112, 554, 997)
> ```
> 它不仅提升开发速度，**当类型从上下文已经清楚、额外写反而冗余且杂乱**时，它也提升可读性。
>
> **但是，当类型不明确时不应过度省略：**
> ```kotlin
> val data = getSomeData()
> ```

#### 14.1 为什么要把类型写出来（p110-111）

> [!note] 三条论证
> 1. **我们是为可读性而设计代码的，不该隐藏对读者可能重要的信息。**
> 2. **「读者可以跳转到函数声明去看类型」这个理由不成立** ——
>    - 那里的类型**也可能是推断出来的**，用户会一层层**越挖越深**；
>    - 用户可能在 **GitHub** 或**不支持跳转的环境**里读这段代码；
>    - 即便能跳，**我们的工作记忆都非常有限**，这样浪费它不是好主意。
> 3. 因此：**类型就是重要信息 —— 只要它不够清楚，就应该写出来。**
>    ```kotlin
>    val data: UserData = getSomeData()
>    ```

> [!tip] 还有安全维度的理由（跨章呼应）
> 提升可读性**不是**指定类型的唯一用途 —— 它同样关乎**安全性**，如第 1 章：
> - **Item 3: Eliminate platform types as soon as possible**（平台类型要立刻显式化）
> - **Item 4: Do not expose inferred types**（不要暴露推断类型）
>
> **类型对开发者和对编译器都是重要信息。只要它重要，就不要犹豫去写 —— 成本低，帮助大。**

> [!question] 自测（Item 14）
> 1. 哪些情况下省略类型反而是好的？
> 2. 「可以跳转去看」这个反驳为什么被作者否定？给出三条理由。
> 3. Item 14 与 Item 3 / Item 4 的关系？

---

### Item 15: Consider referencing receivers explicitly 考虑显式引用接收者（p112）

> [!abstract] Item 15 主线
> 有一种常见场合，我们**宁可选择更长的写法来把某件事显式化**：当我们想**强调某个函数/属性是来自接收者（receiver）**，而不是局部变量或顶层变量时。
> 最基本的情形就是**引用该方法所属的类**：
> ```kotlin
> class User: Person() {
>     private var beersDrunk: Int = 0
>
>     fun drinkBeers(num: Int) {
>         // ...
>         this.beersDrunk += num
>         // ...
>     }
> }
> ```

#### 15.1 扩展接收者的显式引用：以 Quicksort 为例（p112-113）

**不显式写 receiver 的版本**：

```kotlin
fun <T : Comparable<T>> List<T>.quickSort(): List<T> {
    if (size < 2) return this
    val pivot = first()
    val (smaller, bigger) = drop(1)
        .partition { it < pivot }
    return smaller.quickSort() + pivot + bigger.quickSort()
}
```

**显式写 receiver 的版本**：

```kotlin
fun <T : Comparable<T>> List<T>.quickSort(): List<T> {
    if (this.size < 2) return this
    val pivot = this.first()
    val (smaller, bigger) = this.drop(1)
        .partition { it < pivot }
    return smaller.quickSort() + pivot + bigger.quickSort()
}
```

> 两个版本**用法完全相同**：
> ```kotlin
> listOf(3, 2, 5, 1, 6).quickSort() // [1, 2, 3, 5, 6]
> listOf("C", "D", "A", "B").quickSort() // [A, B, C, D]
> ```

#### 15.2 多个 receiver：`apply` 的经典陷阱（p113-115）

> [!warning] 本节是全章最容易出事故的地方
> **当我们处于「多于一个 receiver」的作用域中时，显式 receiver 格外有用。**
> 使用 **`apply` / `with` / `run`** 这类 [[作用域函数]] scope functions 时常遇到这种情况 —— **这种情形是危险的，我们应当避免**。**更安全的是用显式 receiver 来引用对象。**

** Puzzle（p113-114）**：这段代码的输出是什么？（先自己答）

```kotlin
class Node(val name: String) {

    fun makeChild(childName: String) =
        create("$name.$childName")
            .apply { print("Created ${name}") }

    fun create(name: String): Node? = Node(name)
}

fun main() {
    val node = Node("parent")
    node.makeChild("child")
}
```

> [!info] 原文脚注 18（保留）
> 这个 puzzler 最初由 **Roman Dawydkin** 添加到 **Dmitry Kandalov** 的题库中，后来由 **Anton Keks** 在 **KotlinConf** 上展示。

> [!note] 答案与原理（必背）
> **期望输出**：`Created parent.child` —— **实际输出**：`Created parent`。
> **为什么**：`apply` 的接收者类型在这里是 **`Node?`**（因为 `create` 返回 `Node?`），所以在里面**无法直接 `this.name`**；而**不带限定符**写的那个 `name`，被解析到了**外层的 `Node` receiver** —— 于是打印出父亲的 name。
> **验证方式**：加上显式 receiver **会直接编译报错**：
> ```kotlin
> class Node(val name: String) {
>
>     fun makeChild(childName: String) =
>         create("$name.$childName")
>             .apply { print("Created ${this.name}") }
>     // Compilation error
>
>     fun create(name: String): Node? = Node(name)
> }
> ```
> 报错原因：**`apply` 里 `this` 的类型是 `Node?`，不能直接用它的方法** —— 必须先解包（例如 safe call），之后结果才终于正确：
> ```kotlin
> class Node(val name: String) {
>
>     fun makeChild(childName: String) =
>         create("$name.$childName")
>             .apply { print("Created ${this?.name}") }
>
>     fun create(name: String): Node? = Node(name)
> }
>
> fun main() {
>     val node = Node("parent")
>     node.makeChild("child")
>     // Prints: Created parent.child
> }
> ```

**正例：改用 `also`（p115）**

> 作者定性：**这是 `apply` 的一个误用示例。** 如果改用 **`also`**、并在参数上调用 `name`，就根本不会有这个问题 —— **因为 `also` 强制我们显式引用接收者（效果和显式 receiver 一样）**。
> **一般规则：`also` 和 `let` 在做「额外操作」或「操作可空值」时是更好的选择。**

```kotlin
class Node(val name: String) {

    fun makeChild(childName: String) =
        create("$name.$childName")
            .also { print("Created ${it?.name}") }

    fun create(name: String): Node? = Node(name)
}
```

> [!note] receiver 的总规则（背下来）
> - **当 receiver 不明确时**，要么**避免使用它**，要么**用显式 receiver 澄清**；
> - **不带标签使用 receiver = 指的是最近的那个（closest）**；
> - **想用外层 receiver → 必须使用标签（label）**。

**同时使用两者的示例（p116）**：

```kotlin
class Node(val name: String) {

    fun makeChild(childName: String) =
        create("$name.$childName").apply {
            print("Created ${this?.name} in "+
                " ${this@Node.name}")
        }

    fun create(name: String): Node? = Node(name)
}

fun main() {
    val node = Node("parent")
    node.makeChild("child")
    // Created parent.child in parent
}
```

> **这样直接写明 receiver，就能澄清我们指的是哪一个** —— 这不仅是重要信息，既能**防错**，也能**提升可读性**。

#### 15.3 [[DslMarker]]：DSL 里的外层 receiver 滥用（p116-119）

> [!tip] 场景
> 有一种上下文我们**常常在非常嵌套的作用域里操作不同 receiver，而且完全不需要显式 receiver** —— 就是 **Kotlin [[DSL]]**。因为 DSL 就是被设计成这样的。
> **但是**，在 DSL 里**意外用到外层作用域的函数尤其危险**。

**正常的 HTML table DSL（p117）**：

```kotlin
table {
    tr {
        td { +"Column 1" }
        td { +"Column 2" }
    }
    tr {
        td { +"Value 1" }
        td { +"Value 2" }
    }
}
```

**被「搞乱」的用法** —— 因为**默认情况下每个作用域都可以调用外层 receiver 的方法**，于是 `tr` 里再嵌 `tr` 竟然能通过：

```kotlin
table {
    tr {
        td { +"Column 1" }
        td { +"Column 2" }
        tr {
            td { +"Value 1" }
            td { +"Value 2" }
        }
    }
}
```

> [!note] 解法：元注解 `@DslMarker`
> 为了限制这种用法，Kotlin 提供了专门的**元注解（meta-annotation，即「注解的注解」）**，用来**限制外层 receiver 的隐式使用** —— 它就是 **[[DslMarker]]**。
> **把它用在一个注解上，再用这个注解去标注充当 builder 的类 —— 在这个 builder 内部，隐式 receiver 的使用就会被禁止。**
> ```kotlin
> @DslMarker
> annotation class HtmlDsl
>
> fun table(f: TableDsl.() -> Unit) { /*...*/ }
>
> @HtmlDsl
> class TableDsl { /*...*/ }
> ```
> 于是**隐式使用外层 receiver 被禁止**：
> ```kotlin
> table {
>     tr {
>         td { +"Column 1" }
>         td { +"Column 2" }
>         tr { // COMPILATION ERROR
>             td { +"Value 1" }
>             td { +"Value 2" }
>         }
>     }
> }
> ```
> **但显式指定后依然可用**（这正是我们想要的：想跨层调用必須写清楚）：
> ```kotlin
> table {
>     tr {
>         td { +"Column 1" }
>         td { +"Column 2" }
>         this@table.tr {
>             td { +"Value 1" }
>             td { +"Value 2" }
>         }
>     }
> }
> ```

> [!warning] 作者的收尾提醒（别过度）
> DSL marker 是一个**非常重要的机制**，用来**强制「要么使用最近的 receiver，要么显式使用 receiver」**。
> 但是 —— **总的来说，在 DSL 里最好还是不要显式用 receiver**。**尊重 DSL 的设计，按它的意图去用。**

#### 15.4 Item 15 总结（p119）

- **不要因为你「能」就改作用域 receiver** —— 太多 receiver 都能给你方法，会让人困惑。**显式参数或显式引用通常更好**；
- 当确实要改 receiver 时，**显式 receiver 能提升可读性**，因为它澄清了函数来自哪里；
- **receiver 多的时候甚至可以用 label** 来澄清；
- 若想**强制**对外层 receiver 使用显式写法，用 **[[DslMarker]] 元注解**。

> [!question] 自测（Item 15）
> 1. Quicksort 两个版本的差别？用法是否变化？
> 2. `create(...).apply { print("Created ${name}") }` 实际输出什么？为什么？加 `this.` 会怎样？
> 3. 为什么 `also` / `let` 比 `apply` 更适合处理可空 receiver 的额外操作？
> 4. 不带标签的 receiver 指的是哪一个？想用外层的怎么办？
> 5. `this@Node.name` 在那个混合示例里代表什么？输出是什么？
> 6. `@DslMarker` 是几级注解？它的效果是什么？在 DSL 里作者建议怎么用？

---

### Item 16: Properties should represent state, not behavior 属性应表示状态，而非行为（p120）

> [!abstract] Item 16 主线
> [[Kotlin]] 的 **property（属性）** 看起来像 [[Java]] 的 **field（字段）**，但**实际上代表完全不同的概念**：
>
> ```kotlin
> // Kotlin property
> var name: String? = null
>
> // Java field
> String name = null;
> ```
>
> 即使它们能一样地用来**存数据**，我们必须记住：**属性的能力强得多** —— 首先它们**永远可以有自定义的 setter 和 getter**：
> ```kotlin
> var name: String? = null
>     get() = field?.toUpperCase()
>
>     set(value) {
>         if(!value.isNullOrBlank()) {
>             field = value
>         }
>     }
> ```

#### 16.1 backing field 与 derived property（p120-121）

> [!note] `field` 标识符是什么
> 代码里的 **`field`** 是对 **backing field（幕后字段）** 的引用，属性靠它真正「持有数据」。
> **backing field 默认会被生成** —— 因为默认的 setter / getter 实现会使用它。
> **我们也可以实现不使用 field 的自定义访问器，那种属性根本没有幕后字段。**

**只读属性 `val` 只用 getter 定义**：

```kotlin
val fullName: String
    get() = "$name $surname"
```

> [!note] derived property（派生属性）+ 为什么 Kotlin 属性默认被封装
> 对 `var` 可以同时定义 getter 和 setter，这类属性叫 **derived properties**，并不少见 —— **它们是 Kotlin 所有属性默认被封装（encapsulated）的主要原因**。
> **作者的真实故事**：假设你用 Java stdlib 的 `Date` 存一个日期属性；某天由于**序列化问题**或**把对象提到公共模块**，它不能再存这种类型了 —— 而这个属性**已经被全项目引用**。
> 在 Kotlin 里这不再是问题：**你可以把数据挪到一个独立的 `millis` 属性里，然后让 `date` 属性不再持有数据，而是去「包装/解包」那个属性：**
> ```kotlin
> var date: Date
>     get() = Date(millis)
>     set(value) {
>         millis = value.time
>     }
> ```

#### 16.2 属性 = 访问器，所以能做这些事（p121-122）

> **属性不需要 field。它们在概念上代表的是访问器（accessors）** —— `val` = getter，`var` = getter + setter。由此衍生四种能力：

| 能力 | 示例 |
|---|---|
| **可以在 interface 中定义** | `interface Person { val name: String }` —— 这个接口**承诺有一个 getter** |
| **可以被覆写** | ```open class Supercomputer { open val theAnswer: Long = 42 }<br>class AppleComputer : Supercomputer() { override val theAnswer: Long = 1_800_275_2273 }``` |
| **可以被委托** | `val db: Database by lazy { connectToDb() }`（详见 Item 21: Use property delegation to extract common property patterns） |
| **可以做成扩展属性** | 因为属性本质就是函数 |

**扩展属性示例（Android 场景）**：

```kotlin
val Context.preferences: SharedPreferences
    get() = PreferenceManager
        .getDefaultSharedPreferences(this)

val Context.inflater: LayoutInflater
    get() = getSystemService(
        Context.LAYOUT_INFLATER_SERVICE) as LayoutInflater

val Context.notificationManager: NotificationManager
    get() = getSystemService(Context.NOTIFICATION_SERVICE)
        as NotificationManager
```

#### 16.3 反例：用属性表示算法行为（p122-123）

```kotlin
// DON’T DO THIS!
val Tree<Int>.sum: Int
    get() = when (this) {
        is Leaf -> value
        is Node -> left.sum + right.sum
    }
```

> [!warning] 为什么不行
> 这个 **`sum` 属性要遍历所有元素**，因此它**代表算法行为**。于是它具有误导性：**对大集合求答案可能是计算密集的，而这对于一个 getter 是完全不被期待的。**
> **它应当是函数，而不是属性：**
> ```kotlin
> fun Tree<Int>.sum(): Int = when (this) {
>     is Leaf -> value
>     is Node -> left.sum() + right.sum()
> }
> ```

#### 16.4 判断口诀与「不该用属性」的 5 种情形（p123-124）

> [!tip] 启发式口诀（Heuristic）
> **如果我要把这个属性定义成函数，我会给它加上 `get` / `set` 前缀吗？**
> **如果不会 —— 它多半就不该是属性。**

| # | 不该用属性的情形 | 原因 |
|---|---|---|
| 1 | **操作计算昂贵，或复杂度高于 O(1)** | 用户不预期读属性会昂贵；改用函数能传达「可能昂贵」，促使用户**省着用（parsimonious）**，开发者也可能考虑**缓存** |
| 2 | **涉及业务逻辑（how the application acts）** | 读代码时我们不预期属性会做比**打日志、通知 listeners、更新绑定元素**这类简单动作更多的事 |
| 3 | **不是确定性的（deterministic）** | 连续调用两次会得到不同结果 |
| 4 | **它是一种类型转换，如 `Int.toDouble()`** | 这是约定：**转换应当是成员/扩展函数**。用属性会像是「引用某个内部部件」，而不是「包装整个对象」 |
| 5 | **getter 不应改变属性状态** | 我们期望能**自由使用 getter** 而不用操心属性状态被改 |

**例子：求元素之和**

> 求所有元素之和**需要遍历所有元素**（这是 behavior，不是 state），而且**是线性复杂度**。因此它**不该是属性** —— 标准库里就是作为函数定义的：
> ```kotlin
> val s = (1..100).sum()
> ```

**反例 vs 正例：别自己写 getName/setName（p124-125）**

```kotlin
// DON’T DO THIS!
class UserIncorrect {
    private var name: String = ""

    fun getName() = name

    fun setName(name: String) {
        this.name = name
    }
}

class UserCorrect {
    var name: String = ""
}
```

> [!note] Item 16 一句话总结（p125）
> **A simple rule of thumb is that a property describes and sets state, while a function describes behavior.**
> （**一条简单的经验法则：属性描述并设置「状态」，函数描述「行为」。**）
> 我们用属性来表示与设置状态，**若日后需要改，就用自定义 getter / setter**，而不是一开始就写成 getName/setName。

> [!question] 自测（Item 16）
> 1. Kotlin property 与 Java field 的本质差异？`field` 标识符是做什么的？
> 2. 什么叫 derived property？为什么它导致 Kotlin 属性默认被封装？用 `date` / `millis` 的例子说明。
> 3. 属性 = 访问器带来的四种能力？
> 4. `Tree<Int>.sum` 为什么不该是属性？该是什么？
> 5. 判断口诀是什么？不该用属性的 5 种情形？

---

### Item 17: Consider naming arguments 考虑使用命名参数（p126）

> [!abstract] Item 17 主线
> **读代码时参数的含义常常不清楚。** 例子：
> ```kotlin
> val text = (1..10).joinToString("|")
> ```
> **`"|"` 是什么？** 如果你熟悉 `joinToString`，知道它是 separator —— **但它同样也可能是 prefix。这一点都不清楚¹⁹。**
>
> **正例：用 [[命名参数]] named arguments 澄清**
> ```kotlin
> val text = (1..10).joinToString(separator = "|")
> ```
>
> **备选：给变量起个名字** —— 但**命名参数更可靠**：
> ```kotlin
> val separator = "|"
> val text = (1..10).joinToString(separator)
> ```
> **为什么不够**：变量名只说明了**开发者的意图**，**不保证正确性** —— 万一他把变量放错位置？万一**参数顺序变了**？
> **命名参数能防住这些情况，而命名值不能。** 所以即便已经有命名好的值，用命名参数仍然是合理的：
> ```kotlin
> val separator = "|"
> val text = (1..10).joinToString(separator = separator)
> ```
>
> ¹⁹ IntelliJ 现在会在函数实参为字面量时显示提示，但这个提示**可以被关掉，使用者也可能换别的 IDE**。

#### 17.1 什么时候用命名参数（p126-129）

> [!note] 两条优势（代价：更长）
> 1. **名字本身指示了期望的值是什么**；
> 2. **更安全 —— 不依赖顺序。**
>
> 参数名对**使用函数的开发者**是重要信息，对**阅读调用处的人**同样重要。

**例子：`sleep(100)` 到底睡多久？** 100 毫秒？100 秒？

```kotlin
sleep(timeMillis = 100)
```

| 澄清手段（都可以，但侧重点不同） | 示例 |
|---|---|
| **命名参数** | `sleep(timeMillis = 100)` |
| **用类型表达单位**（静态类型语言的第一道防线就是参数类型） | `sleep(Millis(100))` |
| **扩展属性做 DSL 式语法** | `sleep(100.ms)` |

> [!tip] 关于效率担忧
> 类型是传达这类信息的好办法。**如果你担心 [[内联类]] inline classes 的效率问题，使用 inline classes**（见 Item 46）。它们**帮助提升参数安全性，但解决不了所有问题** —— **有些实参仍会含糊、仍会放错位置**。
> 所以作者仍然建议考虑命名参数，**尤其是以下三类参数**：
> 1. **有默认值的参数（with default arguments）**
> 2. **与其它参数同类型的参数**
> 3. **函数类型的参数，且它不是最后一个参数**

> [!warning] 原文存疑处（如实标注）
> p128 的指针写作「use inline classes as described in **Item 46: Use inline modifier for functions with parameters of functional types**」—— **Item 标题（关于 `inline` 函数修饰符）与「inline classes」主题不符**，疑似原书交叉引用笔误；此处如实保留，不做推测性修正。

#### 17.2 情形一：有默认值的参数（p128）

> **当一个参数有默认值时，几乎总应该用名字传它。**
> 理由：**可选参数比必需参数更容易被改动** —— 我们不想错过这种改动。
> **函数名通常指示了它的非可选参数是什么，但不指示可选参数是什么**，所以**给可选参数命名更安全、也更干净²⁰**。
>
> ²⁰ 不同语言的一些最佳实践甚至建议**总是命名可选参数**。一个流行的例子是 **Brett Slatkin 的《Effective Python》Item 19: Provide Optional Behavior with Keyword Arguments**。

#### 17.3 情形二：多个同类型参数（p128-129）

> 正如前面所说，**参数类型不同时，一般不会因为放错位置而出事**；**但只要有若干参数类型相同，就没有这种保障**：

```kotlin
fun sendEmail(to: String, message: String) { /*...*/ }
```

```kotlin
sendEmail(
    to = "contact@kt.academy",
    message = "Hello, ..."
)
```

#### 17.4 情形三：函数类型参数（p129）

> [!note] Kotlin 里函数类型参数有一个「特权位置」：**最后一个位置**
> 有时函数名本身就描述了那个函数类型的参数：
> - 看到 **`repeat`** → 后面的 lambda 自然就是**要被重复的代码块**；
> - 看到 **`thread`** → 后面的块直观地就是**新线程的 body**。
>
> **但这些名字只描述了「处于最后位置」的那个函数。**
> ```kotlin
> thread {
>     // ...
> }
> ```
> **所有其它位置的函数类型参数都应该被命名**，因为**很容易误解它们**。

**反例：view DSL 里两个 lambda 分不清（p129-130）**

```kotlin
val view = linearLayout {
    text("Click below")
    button({ /* 1 */ }, { /* 2 */ })
}
```

> **哪个函数是 builder 的一部分？哪个是 onClick listener？**
> **正例：命名 listener，并把 builder 的那部分移到参数外面**
> ```kotlin
> val view = linearLayout {
>     text("Click below")
>     button(onClick = { /* 1 */ }) {
>         /* 2 */
>     }
> }
> ```

#### 17.5 尤其危险：多个可选的函数类型参数（p130）

```kotlin
fun call(before: ()->Unit = {}, after: ()->Unit = {}){
    before()
    print("Middle")
    after()
}

call({ print("CALL") }) // CALLMiddle
call { print("CALL") }
// MiddleCALL
```

> [!warning] 注意上面两个调用的语义差别
> `call({ ... })` → 落到 **`before`** → 输出 **`CALLMiddle`**
> `call { ... }`（尾闭包）→ 落到 **`after`** → 输出 **`MiddleCALL`**
> **为了杜绝这种情形：当没有一个「具有特殊含义的函数类型参数」时，把所有这类参数都命名：**
> ```kotlin
> call(before = { print("CALL") }) // CALLMiddle
> call(after = { print("CALL") })
> // MiddleCALL
> ```

#### 17.6 响应式库的例子：RxJava（p130-132）

> 订阅 `Observable` 时可设置三个函数：**每个收到的 item**、**出错时**、**observable 结束时**。

**Java 写法 —— 靠注释标明每个 lambda 是哪个回调**：

```java
// Java
observable.getUsers()
    .subscribe((List<User> users) -> { // onNext
        // ...
    }, (Throwable throwable) -> { // onError
        // ...
    }, () -> { // onCompleted
        // ...
    });
```

**Kotlin 写法 —— 直接用命名参数**：

```kotlin
observable.getUsers()
    .subscribeBy(
        onNext = { users: List<User> ->
            // ...
        },
        onError = { throwable: Throwable ->
            // ...
        },
        onCompleted = {
            // ...
        })
```

> [!warning] 关键细节：为什么函数名从 `subscribe` 变成了 `subscribeBy`？
> 因为 **RxJava 是用 Java 写的 —— 调用 Java 函数时无法使用命名参数**（**Java 不保留函数参数名的信息**）。
> 因此，**为了能用命名参数，我们常常需要给这些函数写 Kotlin wrapper**（作为这些函数的替代品的**扩展函数**）。

#### 17.7 Item 17 总结（p132）

- **命名参数不只是「要跳过某些默认值」时才有用** —— 它是**给读代码的开发者的重要信息**，并且能**提升代码安全性**；
- 尤其应当考虑使用命名参数的场景：**多个同类型参数**、**函数类型参数**、**可选参数**；
- **当有多个函数类型参数时，几乎总应该命名**；
- **例外：最后一个函数参数具有特殊含义时（如 DSL）**，可以不命名。

> [!question] 自测（Item 17）
> 1. `joinToString("|")` 里 `"|"` 为什么含糊？两种澄清方式？哪种更可靠、为什么？
> 2. 命名参数的两条优势？
> 3. 哪三类参数尤其该用命名参数？
> 4. `call({ ... })` 与 `call { ... }` 的输出分别是？怎么修？
> 5. 为什么 Kotlin 调用 Java 写的 `subscribe` 用不了命名参数？常规解法是什么？

---

### Item 18: Respect coding conventions 遵守编码规范（p133）

> [!abstract] Item 18 主线
> Kotlin 有一套**成熟的编码规范（coding conventions）**，写在文档里一个恰如其分的章节 **“Coding Conventions”²¹** 中。
> ²¹ 链接：`https://kotlinlang.org/docs/reference/coding-conventions.html`
>
> **作者的态度很务实**：这些规范**并非对所有项目都最优**，但**作为社区，让所有项目都遵守同一套规范，对我们是最优的**。它带来四点收益：
> 1. **更容易在项目之间切换**；
> 2. **对外部开发者也更具可读性**；
> 3. **更容易猜到代码是怎么工作的**；
> 4. **日后更容易把代码合并进公共仓库，或把某部分代码从一个项目搬到另一个项目。**
>
> 开发者应该熟悉这些规范（如文档所述），并且**当它们发生变化时也应遵守**（规范随时间会有一定程度的演变）。

#### 18.1 两个帮助落地的工具（p133）

| 工具 | 用法 | 备注 |
|---|---|---|
| **IntelliJ formatter** | 配置它**按官方 Coding Conventions 自动格式化**：**Settings \| Editor \| Code Style \| Kotlin** → 右上角点 **“Set from…”** 链接 → 菜单里选 **“Predefined style / Kotlin style guide”** | IDE 内置 |
| **ktlint²²** | 流行的 linter，**分析代码并告知所有编码规范违规** | ²² 链接：`https://github.com/pinterest/ktlint` |

> [!note] 观察
> 看 Kotlin 项目，作者发现**大多数项目在大部分规范上凭直觉就是一致的**。原因可能是：**Kotlin 大体沿袭了 Java 编码规范，而今天多数 Kotlin 开发者都是从 Java 过来的（post-Java developers）。**

#### 18.2 最常被违反的一条：类与函数的格式化（p133-135）

> [!tip] 规则
> **主构造器很短的类可以写成一行：**
> ```kotlin
> class FullName(val name: String, val surname: String)
> ```
> **参数很多的类则应当格式化成「每个参数各占一行²³，且第一行不放任何参数」：**
> ```kotlin
> class Person(
>     val id: Int = 0,
>     val name: String = "",
>     val surname: String = ""
> ) : Human(id, name) {
>     // body
> }
> ```
> ²³ 原文脚注：**确实可以让 `x` 和 `y` 这种强相关的参数放在同一行，不过作者本人不赞成这样做。**

**长函数的格式化同理**：

```kotlin
public fun <T> Iterable<T>.joinToString(
    separator: CharSequence = ", ",
    prefix: CharSequence = "",
    postfix: CharSequence = "",
    limit: Int = -1,
    truncated: CharSequence = "...",
    transform: ((T) -> CharSequence)? = null
): String {
    // ...
}
```

> [!warning] 注意：这与「第一个参数留在同一行、其余参数缩进对齐」那种惯例**非常不同** —— 那正是 Kotlin 社区要避免的写法：

```kotlin
// Don’t do that
class Person(val id: Int = 0,
    val name: String = "",
    val surname: String = "") : Human(id, name){
    // body
}
```

**这样写的两个问题**：

| # | 问题 |
|---|---|
| 1 | **每个类的参数起始缩进由类名长度决定** —— 而且**一旦改类名，就要调整所有主构造器参数的缩进** |
| 2 | **这样定义的类往往还是太宽** —— 宽度等于 **`class` 关键字 + 类名 + 最长的那个主构造器参数**（或者最后一个参数再叠加父类和接口） |

> [!note] 团队可以有自己的微调
> 有些团队可能决定用**略微不同的规范** —— **这没问题**，但**这套规范必须在整个项目中被一致遵守**。
> **每个项目都应该看起来像是一个人写的，而不是一群人在互相打架。**

**全Item 收尾（p135）**：编码规范常被开发者不够重视，但它们很重要 —— **一本最佳实践书里专门讲可读性的章节，不能不至少留一小段给它们**。
**读它们、用静态检查工具保持一致性、在项目中应用它们。通过遵守编码规范，我们让 Kotlin 项目对我们所有人都更好。**

> [!question] 自测（Item 18）
> 1. 遵守统一规范的 4 条收益？
> 2. 两个落地工具与各自的入口/链接？
> 3. 短主构造器的类怎么排版？参数多的类怎么排版？
> 4. 「第一个参数同行 + 后续缩进对齐」的写法有哪两个问题？
> 5. 团队用了自定义规范时，唯一的底线要求是什么？

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 第 2 章开头用什么例子证明「Kotlin 追求 readable 而非极致 concise」？APL / J 的问题是什么？
> 2. 「每写 1 分钟代码要花 10 分钟读代码」出自谁的书？作者给的三条佐证是什么？
> 3. Item 11 的实现 A / B，哪个更复杂？说出 4 条理由。
> 4. **关键的隐藏 bug**：如果 `showPerson` 返回 `null`，实现 B 会发生什么？
> 5. 「两个结构一起使用时，复杂度通常___」？（填：远大于各自复杂度之和）
> 6. `let` 的三个合理用例是什么？Mark 的 `"A" { "B" } and "C"` 违反了哪四条规则？
> 7. Item 12：`x + y == z` 展开成什么？`plus` 可空时又是什么？
> 8. `operator fun Int.not() = factorial()` 为什么是 clear breach？唯一被认可的场景是什么？
> 9. `Int.times(() -> Unit)` 的两种理解分别返回什么？推荐改写方式（两种）？
> 10. Item 13：`Unit?` 与 `Boolean` 为什么同构？作者的结论原话是什么？
> 11. Item 13 的那个经典陷阱：`getData()?.let { view.showData(it) } ?: view.showError()` 何时会两个都调用？
> 12. Item 14：为什么「读者可以跳转去看类型」这个反驳不成立？三条理由？
> 13. Item 14 与第 1 章哪两个 Item 呼应？
> 14. Item 15：`create(...).apply { print("Created ${name}") }` 实际输出什么？为什么？加 `this.` 会怎样？加 `this?.` 呢？
> 15. Item 15：为什么 `also` / `let` 比 `apply` 更适合「可空 receiver 上的额外操作」？
> 16. Item 15：不带标签的 receiver 指哪一个？用外层的怎么办？示例输出是什么？
> 17. Item 15：`@DslMarker` 是什么级别的注解？效果和最后的建议？
> 18. Item 16：Kotlin property vs Java field？`field` 标识符是什么？
> 19. Item 16：什么是 derived property？为什么它导致 Kotlin 属性默认被封装？
> 20. Item 16：属性 = 访问器带来的 4 种能力？
> 21. Item 16：判断「该不该用属性」的口诀？不该用属性的 5 种情形？
> 22. `UserIncorrect`（getName/setName）vs `UserCorrect` 说明什么？
> 23. Item 17：命名参数的 2 条优势？哪 3 类参数尤其该用？例外是什么？
> 24. Item 17：`call({ ... })` 与 `call { ... }` 的输出分别是什么？
> 25. Item 17：为什么 Kotlin 调 Java 的 `subscribe` 不能用命名参数？怎么解决？
> 26. Item 18：统一规范的 4 条收益？2 个工具（含配置路径/链接）？
> 27. Item 18：类与函数排版的两条规则？「第一个参数同行」写法的 2 个问题？

## 相关笔记

- [[Kotlin]]
- [[第1章 安全性 Safety(Item 1-10)]]
- [[运算符重载]]
- [[类型推断]]
- [[Elvis 运算符]]
- [[命名参数]]
- [[DSL]]
- [[DslMarker]]
- [[智能转换]]
- [[委托属性]]
- [[字符串拼接]]
- [[内联类]]
- [[不可变性]]
