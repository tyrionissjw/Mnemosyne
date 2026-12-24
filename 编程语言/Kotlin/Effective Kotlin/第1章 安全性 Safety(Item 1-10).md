---
title: "第1章 安全性 Safety（Item 1-10）"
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
pages: "20-93"
status: 精读完成
rating: 核心必复习
source_chars: 85279
---

# 第1章 安全性 Safety（Item 1-10）

> [!info] 单章全览（p20-93）
> 本篇已把原先的上/下半篇合并为一篇：**前半篇 p20-56**，**后半篇 p57-93**。原有小节、代码块、Callout、页码标注与图表索引全部保留。


> [!abstract] 本段主线（p20-56）
> 第 1 章要回答的问题是「**为什么用 Kotlin 而不是 Java / JavaScript / C++**」。作者给出的商业答案是 **safety（安全性）**：Kotlin 的设计消除了大量潜在运行时错误，崩溃更少 = 用户体验 + 开发效率 + 商业价值三重收益。
> 但 Kotlin 再安全，也**需要开发者配合**：本章 10 个 Item 全部服务于同一句话 —— **让代码更不容易出错**。
> 本段覆盖 **Item 1 限制可变性（p21）→ Item 2 最小化变量作用域（p41）→ Item 3 尽快消除平台类型（p48）**，并在 p56 收尾处抵达 **Item 4 不要暴露推断类型** 的标题。
> 一句话记忆：**少用 `var`、别把变量摊得太宽、别让 Java 的 `String!` 溜进你的 API**。

> [!tip] 本段定位与复习建议
> - Item 1 是**全章地基**：可变性 → 状态 → 同步/测试复杂度，后面 Item 2/3 都是它的延伸。
> - 复习时重点看三个「反直觉」结论：① `val` **不等于** immutable；② `val` 可以被 `var` 覆写；③ 有自定义 getter 的 `val` **不能**被 smart cast。
> - 所有 [[Kotlin]] 代码块建议自己敲一遍再编译，尤其是 `platformType` 那个 `TypeCastException` 的例子。

---

## 本段结构概览

| Item | 主题 | 起始页 | 一句话规则 | 出现在 |
|---|---|---|---|---|
| Item 1 | Limit mutability 限制可变性 | p21 | 优先 `val`、优先只读集合、用 `data class` 的 `copy` | 本篇 |
| Item 2 | Minimize the scope of variables 最小化变量作用域 | p41 | 变量只在需要它的最小块内存活；优先 `val` + 局部函数/提取计算 | 本篇 |
| Item 3 | Eliminate platform types as soon as possible 尽快消除平台类型 | p48 | Java 的 `String!` 必须立刻转换，别让它泄漏到 API | 本篇 |
| Item 4 | Do not expose inferred types 不要暴露推断类型 | p56 | （此处仅含标题，正文见下方同名小节） | 仅标题 |

---

## 第 1 章开篇：为什么是 Safety（p20）

> [!note] 核心考点：说服业务的不是「简洁」，是「不崩」
> 开发者被 [[Kotlin]] 吸引通常是因为**简洁（conciseness）**或炫酷特性；但作者调研后发现，**真正能说服业务方的理由是安全性** —— 用户在网站上挑了一小时商品、结账时报错，这种体验任何不懂技术的人都会愤怒。

| 对比维度 | Kotlin 的论据 |
|---|---|
| 开发者视角 | 简洁、特性好 |
| **业务视角** | **更少的崩溃 = 直接商业价值**（审：作者原话 "It provides significant business value"） |
| 作者提醒 | Kotlin 确实安全，但**仍需开发者支持才能真正安全**（"it still needs developer support to be truly safe"） |

> [!warning] 易错点
> 不要把本章读成「Kotlin 天生就安全」。作者明确说 every item in this chapter 的目的是 **produce code that is less prone to errors** —— 安全性是**人和语言共同**的结果。

---

### Item 1: Limit mutability 限制可变性（p21）

> [!abstract] Item 1 主线
> **什么会持有状态**：模块由 class / object / function / type alias / **top-level property** 组成；其中能持状态的，要么是读写属性 `var`，要么内部组合了可变对象 —— 作者开篇给了两行最典型的例子：
> ```kotlin
> var a = 10
> val list: MutableList<Int> = mutableListOf()
> ```
> **核心定义**：当一个元素持有状态时，**它的行为不只取决于你怎么用它，还取决于它的「历史」**。典型的带状态类是银行账户 —— `balance` 会随存取款变化：
> ```kotlin
> class BankAccount {
>     var balance = 0.0
>         private set
>
>     fun deposit(depositAmount: Double) {
>         balance += depositAmount
>     }
>
>     @Throws(InsufficientFunds::class)
>     fun withdraw(withdrawAmount: Double) {
>         if (balance < withdrawAmount) {
>             throw InsufficientFunds()
>         }
>         balance -= withdrawAmount
>     }
> }
>
> class InsufficientFunds : Exception()
> ```
> ```kotlin
> val account = BankAccount()
> println(account.balance) // 0.0
> account.deposit(100.0)
> println(account.balance) // 100.0
> account.withdraw(50.0)
> println(account.balance) // 50.0
> ```

#### 1.1 为什么状态管理难（p22-23）

> [!note] 核心考点：持有状态是「双刃剑」（double-edged sword）
> 有用的一面：**能表达随时间变化的现实系统**。难的一面，作者列了 **5 条**，这是本章必背：

| # | 论点 | 原文要害 |
|---|---|---|
| 1 | **难理解、难调试** | mutating point 越多，越需要理解这些变更之间的**关系**；出错时尤其糟糕 |
| 2 | **难推理** | 不可变元素的状态是**明确的**；可变状态「随时可能变」，你此刻检查过的值**不代表**它现在还一样 |
| 3 | **多线程必须同步** | **每一次 mutation 都是一次潜在的冲突**（Every mutation is a potential conflict） |
| 4 | **难测试** | 要测**每一种可能的状态**；更狠的是 —— 需要测的状态数随同一对象/文件中的 mutation point 数量**指数级增长**（要覆盖所有状态组合） |
| 5 | **需要通知依赖方** | 状态变更后相关类要被通知，例如往**已排序列表**里塞了一个可变元素，元素一变就得**重新排序** |

**反例（多线程丢失写操作）** —— 1000 个线程各 +1，结果是**每次都不同、且几乎不可能是 1000**：

```kotlin
var num = 0
for (i in 1..1000) {
    thread {
        Thread.sleep(10)
        num += 1
    }
}
Thread.sleep(5000)
print(num) // Very unlikely to be 1000
// Every time a different number
```

> [!warning] 易错点：换成 [[协程]] coroutines 也不能免责
> 作者紧接着给了一个 coroutine 版本：**冲突变少了，因为涉及的线程变少，但冲突依然存在（they still occur）**。别以为用了结构化并发就不用管可见性/原子性了。
> ```kotlin
> suspend fun main() {
>     var num = 0
>     coroutineScope {
>         for (i in 1..1000) {
>             launch {
>                 delay(10)
>                 num += 1
>             }
>         }
>     }
>     print(num) // Every time a different number
> }
> ```

**正例（加同步后结果确定）**：

```kotlin
val lock = Any()
var num = 0
for (i in 1..1000) {
    thread {
        Thread.sleep(10)
        synchronized(lock) {
            num += 1
        }
    }
}
Thread.sleep(1000)
print(num) // 1000
```

> [!note] 原文立场（不要记偏）
> 纯函数式语言（作者举的例子是 **Haskell**）**完全不允许状态变更**，但很少用于主流开发 —— 极度受限的可变能力让编程变得很难。
> 作者的建议是：**使用可变性，但要 sparingly（克制地）用，并明智地决定 mutation point 放在哪**。不是「消灭状态」，而是「收窄状态」。

#### 1.2 Kotlin 提供的三大限制可变性的武器（p25）

| 武器 | 作用 |
|---|---|
| **只读属性 `val`** | 属性层面去掉 setter / mutation point |
| **可变集合与只读集合分离** | `List` vs `MutableList`，接口层面就没有修改方法 |
| **`data class` 的 `copy`** | 不改原对象，产出新副本 |

> [!tip] 复习锚点
> 这三样正好对应三个层次：**单个属性 → 集合 → 整个对象**。Item 1 全篇就是按这三节展开的。

#### 1.3 只读属性 `val`（p25-28）

**规则**：能写 `val` 就写 `val`。

```kotlin
val a = 10
a = 20 // ERROR
```

> [!warning] 头号易错点：`val` ≠ immutable，`val` ≠ final
> 这是本章最容易背错的一条。`val` 只意味着**没有 setter**（not mutation point），它的值**可以变**，有三种途径：
> 1. **`val` 持有可变对象**：
>    ```kotlin
>    val list = mutableListOf(1,2,3)
>    list.add(4)
>
>    print(list) // [1, 2, 3, 4]
>    ```
> 2. **`val` 用自定义 getter 定义**，且 getter 依赖另一个属性：
>    ```kotlin
>    var name: String = "Marcin"
>    var surname: String = "Moskała"
>    val fullName
>        get() = "$name $surname"
>
>    fun main() {
>        println(fullName) // Marcin Moskała
>        name = "Maja"
>        println(fullName) // Maja Moskała
>    }
>    ```
> 3. **`val` 由 [[委托属性]] delegate 定义**（后文提到的第三条途径）。

**getter 每次求值 vs 初始化求值一次** —— `fizz` 只算一次，`buzz` 每次访问都重算：

```kotlin
fun calculate(): Int {
    print("Calculating... ")
    return 42
}

val fizz = calculate() // Calculating...
val buzz
    get() = calculate()

fun main() {
    print(fizz) // 42
    print(fizz) // 42
    print(buzz) // Calculating... 42
    print(buzz) // Calculating... 42
}
```

> [!note] 为什么可以「用 `var` 覆写 `val`」？
> 因为 `val` 在底层**只有一个 getter**，而 `var` 是 getter + setter。所以子类/实现类可以向上加能力：
> ```kotlin
> interface Element {
>     val active: Boolean
> }
>
> class ActualElement: Element {
>     override var active: Boolean = false
> }
> ```
> **记忆点**：`val` 不提供 mutation point —— 而这正是需要同步和推理程序时主要的问题来源。所以我们才 general prefer `val` over `var`。

**final 属性（“状态就写在定义旁边”）优先** —— 作者给出的三条理由：

| 理由 | 说明 |
|---|---|
| 更好推理 | 状态就在定义处写明，不用去翻 getter |
| 更好被语言支持 | 例如**可以被 smart cast** |
| 变更时的灵活性是双刃剑 | getter/delegate 给了自由度，不需要时就别用 |

> [!warning] 高频考点：自定义 getter 的 `val` **不能**被 smart cast
> ```kotlin
> val name: String? = "Márton"
> val surname: String = "Braun"
>
> val fullName: String?
>     get() = name?.let { "$it $surname" }
>
> val fullName2: String? = name?.let { "$it $surname" }
>
> fun main() {
>     if (fullName != null) {
>         println(fullName.length) // ERROR
>     }
>
>     if (fullName2 != null) {
>         println(fullName2.length) // Márton Braun
>     }
> }
> ```
> **原因**：`fullName` 由 getter 定义，**判空时求值一次，真正使用时又求值一次**，中间可能有别的线程把 `name` 改了，两次结果可能不同，所以编译器拒绝 [[智能转换]] smart cast。
> **结论（背下来）**：非局部属性只有在 **final 且没有自定义 getter** 时才能被 smart cast。

#### 1.4 可变集合与只读集合的分离（p28-31）

> [!info] 建议复习原书图表：第 28-29 页 - Kotlin 集合接口层级图
> 核心结论：**左侧只读**（`Iterable` / `Collection` / `Set` / `List`），**右侧可变**（`MutableIterable` / `MutableCollection` / `MutableSet` / `MutableList`），且**每个可变接口都 extends 对应的只读接口并追加修改方法**。
> 这跟属性的设计完全同构：**只读属性 = 只有 getter，读写属性 = getter + setter**。

**规则**：对外暴露只读接口（`List`），内部用 `MutableList` 实现。

> [!warning] 易错点：只读集合**不一定是** immutable
> 它们**往往就是可变对象**，只是被**藏在只读接口背后**，从而无法被修改。最典型的例子是标准库的 `map` / `filter` —— 返回的其实是 `ArrayList`（可变），类型却是 `List`（只读接口）。简化实现如下：
> ```kotlin
> inline fun <T, R> Iterable<T>.map(
>     transformation: (T) -> R
> ): List<R> {
>     val list = ArrayList<R>()
>     for (elem in this) {
>         list.add(transformation(elem))
>     }
>     return list
> }
> ```
> **作者的评价**：把集合接口设计成「只读」而不是「真正不可变」，是**极其重要的设计决策** —— 它给了实现充分的自由度（底层可以是任何满足接口的集合，包括**平台特有的集合**），安全性却接近不可变集合。

> [!note] 唯一风险：向下转型（down-casting）"hack the system"
> 这是**唯一的安全缺口**，作者明令：**Kotlin 项目里永远不该出现这种做法**。返回只读列表 = 契约的一部分。
> ```kotlin
> val list = listOf(1,2,3)
>
> // DON’T DO THIS!
> if (list is MutableList) {
>     list.add(4)
> }
> ```
> **在 [[JVM]] 上的实际结果是平台相关的**：`listOf` 返回的是 `Arrays.ArrayList` 实例，它实现 Java `List` 接口（有 `add` / `set`），因此会被翻译成 Kotlin `MutableList`；但它**并未真正实现这些操作**。于是得到：
> ```
> Exception in thread “main” java.lang.UnsupportedOperationException
> at java.util.AbstractList.add(AbstractList.java:148)
> at java.util.AbstractList.add(AbstractList.java:108)
> ```
> **更危险的是**：这只是当前的行为，**一年后不一定是这样**（底层集合可能被替换成 Kotlin 实现的、根本不实现 `MutableList` 的真正不可变集合）—— nothing is guaranteed。

**正例：需要可变时用 `toMutableList()` 复制**

```kotlin
val list = listOf(1, 2, 3)

val mutableList = list.toMutableList()
mutableList.add(4)
```

> 这样既不破坏契约，也让我们**敢放心把东西暴露成 `List`**，因为外面改不了。

#### 1.5 不可变对象的六条额外优势（p31-32）

除了「可变性越少越好」的一般理由，不可变对象（`String`、`Int` 那种）还有自己的好处 —— **必背清单**：

| # | 优势 | 说明 |
|---|---|---|
| 1 | 易推理 | 创建后状态就不变了 |
| 2 | 易并行 | 共享对象之间**不存在冲突** |
| 3 | 可缓存引用 | 因为不会变，引用可以放心缓存 |
| 4 | 无需防御性拷贝 | 就算拷贝也**不需要深拷贝** |
| 5 | 是构造其他对象的最佳材料 | 无论目标是可变还是不可变，都更易操作 |
| 6 | **可以放进 set / 当作 map 的 key** | 可变对象**不该**这么做 —— 因为 [[Kotlin]] / JVM 里 `Set` / `Map` 底层是**哈希表**，修改已入表的元素会导致**分类失效、再也找不到它**（详见 Item 41: Respect the contract of `hashCode`）。**排序集合同理。**`、[[可变性]] 越小，[[线程安全]] 的负担越轻。 |

> [!warning] 原文矛盾一处（如实标注）
> 第 33 页示例中声明的变量是 `val names: SortedSet<FullName> = TreeSet()`，但后面打印时写的是 `print(s)` —— 变量名不一致，属**原书排版/笔误**，阅读时按 `names` 理解。
> ```kotlin
> val names: SortedSet<FullName> = TreeSet()
> val person = FullName("AAA", "AAA")
> names.add(person)
> names.add(FullName("Jordan", "Hansen"))
> names.add(FullName("David", "Blanc"))
>
> print(s) // [AAA AAA, David Blanc, Jordan Hansen]
> print(person in names) // true
>
> person.name = "ZZZ"
> print(names) // [ZZZ AAA, David Blanc, Jordan Hansen]
> print(person in names) // false
> ```
> **结论**：最后一次检查返回 `false`，尽管那个 person **确实在集合里** —— 因为它**位置不对了**，找不到。

#### 1.6 `data class` 的 `copy`（p33-34）

> [!note] 核心思路：不可变对象也要「能变」→ 用「产生变更后的副本」的方法
> `Int` 不可变，但有 `plus` / `minus` 返回**新的** `Int`；`Iterable` 只读，但 `map` / `filter` 返回**新的**集合。我们自己的不可变对象同理 —— 手写一个 `withSurname`：
> ```kotlin
> class User(
>     val name: String,
>     val surname: String
> ) {
>     fun withSurname(surname: String) = User(name, surname)
> }
>
> var user = User("Maja", "Markiewicz")
> user = user.withSurname("Moskała")
> print(user) // User(name=Maja, surname=Moskała)
> ```
> **问题**：每个属性都要写一个，太啰嗦。

**正例：用 `data` 修饰符生成的 `copy`** —— [[data class]] 的能力之一，默认所有主构造器属性照搬旧值，可指定新值：

```kotlin
data class User(
    val name: String,
    val surname: String
)

var user = User("Maja", "Markiewicz")
user = user.copy(surname = "Moskała")
print(user) // User(name=Maja, surname=Moskała)
```

> [!tip] 代价要如实承认
> 作者明说：这种方式**比直接用可变对象效率低**，但它具备不可变对象的全部优势，**应作为默认选择**。（`copy` 及其他 `data` 生成的方法详见 Item 37: Use data modifier to represent a bundle of data。）

#### 1.7 两类 mutation point 的取舍（p35-37）

表达「一个会变的列表」有两条路：

```kotlin
val list1: MutableList<Int> = mutableListOf()
var list2: List<Int> = listOf()
```

两者都能改，但方式不同；写成 `+=` 时**翻译成完全不同的东西**：

```kotlin
list1.add(1)
list2 = list2 + 1

list1 += 1 // Translates to list1.plusAssign(1)
list2 += 1 // Translates to list2 = list2.plus(1)
```

| 方案 | mutation point 在哪 | 优点 | 缺点/风险 |
|---|---|---|---|
| `val list1: MutableList` | 在具体列表**实现内部** | **略快**（slightly faster） | 不能依赖它有同步；可能无法追踪变更 |
| `var list2: List` | 只有**那一个属性** | 安全性更好；可用自定义 setter / [[委托属性]] delegate 追踪每次变更；可以把 setter 设为 `private` | 同步要自己实现；缺同步时**照样丢数据** |

> [!warning] `var list2: List` 也不是线程安全的
> ```kotlin
> var list = listOf<Int>()
> for (i in 1..1000) {
>     thread {
>         list = list + i
>     }
> }
> Thread.sleep(1000)
> print(list.size) // Very unlikely to be 1000,
> // every time a different number, like for instance 911
> ```
> 注释里的典型数字：**911**。

**用 `Delegates.observable` 追踪变更**（这是 `var + 只读集合` 独有的能力）：

```kotlin
var names by Delegates.observable(listOf<String>()) {
    _, old, new ->
    println("Names changed from $old to $new")
}

names += "Fabio"
// Names changed from [] to [Fabio]
names += "Bill"
// Names changed from [Fabio] to [Fabio, Bill]
```

要让 `MutableList` 也能观察变更，就得写专门的 observable 集合实现。而只读集合 + 可变属性只需**一个 setter**：

```kotlin
var announcements = listOf<Announcement>()
    private set
```

> [!note] 一句话总结这一节
> 用可变集合**稍快**；用可变属性（配只读集合）**变更受控**。
> **最糟的做法是两者都用**：`var list3 = mutableListOf<Int>()`（原文标注 `// Don’t do that`）—— 你得同时同步「属性被替换」和「内部状态被改」两条通路，而且 `+=` 会因为**歧义**而无法编译。
> **总规则**：不要创造多余的变更方式。**每一种变更方式都是成本**（需要被理解和维护），我们倾向于限制可变性。

#### 1.8 不要泄漏 mutation point（p37-40）

**反例 —— 把构成内部状态的可变对象直接 `return` 出去**：

```kotlin
data class User(val name: String)

class UserRepository {
    private val storedUsers: MutableMap<Int, String> =
        mutableMapOf()

    fun loadAll(): MutableMap<Int, String> {
        return storedUsers
    }

    //...
}
```

于是外部可以直接改掉 repository 的私有状态：

```kotlin
val userRepository = UserRepository()

val storedUsers = userRepository.loadAll()
storedUsers[4] = "Kirill"
//...

print(userRepository.loadAll()) // {4=Kirill}
```

> [!warning] 尤其危险的是「**无意中**的修改」
> 调用方拿到 `MutableMap` 时通常没有任何恶意，只是顺手赋值 —— 内部状态就这样被改了，而这是最难查的一类 bug。

**正例 1：防御性拷贝（defensive copying）** —— 返回前 `copy()` 一份：

```kotlin
class UserHolder {
    private val user: MutableUser()

    fun get(): MutableUser {
        return user.copy()
    }

    //...
}
```

> [!warning] 原文笔误一处（如实标注）
> 上面这段原书写作 `private val user: MutableUser()`，冒号后缺少 `= MutableUser()`（应为 `private val user: MutableUser = MutableUser()`）。属**原书语法笔误**，不影响「返回防御性副本」这一结论。

**正例 2（更受推荐）：类型向上转型为只读超类型（upcasting）**

```kotlin
data class User(val name: String)

class UserRepository {
    private val storedUsers: MutableMap<Int, String> =
        mutableMapOf()

    fun loadAll(): Map<Int, String> {
        return storedUsers
    }

    //...
}
```

> 这就引出本节的取舍点 —— [[不可变性]] immutability vs 可变性。作者倾向：**只要能限制可变性就用限制的办法**；对集合来说，最轻量的方式就是把返回/暴露类型**向上转型成只读超类型**（`MutableMap` → `Map`）。这里的关键是 [[Java 互操作]] 与 API 契约：调用方拿到 `Map` 即默认「只读」。

> [!note] 两个易混术语：defensive copy vs upcast
> - **[[防御性拷贝]] defensive copying**：真的新建一个副本，外部改不到内部（`user.copy()`）；成本是拷贝开销。
> - **upcasting 到只读超类型**：不拷数据，只是收窄类型（`MutableMap` → `Map`）；成本为零，但**底层仍可能被其他持有引用者修改**。
> 作者更推荐后者（**至于可能限制可变性就用限制的办法**），因为更简单且零开销。

#### 1.9 Item 1 总结：六条规则 + 例外（p39-40）

> [!note] 六条硬规则（原文 Simple rules）
> 1. Prefer `val` over `var`.
> 2. Prefer an immutable property over a mutable one.
> 3. Prefer objects and classes that are immutable over mutable.
> 4. If you need them to change, consider making them immutable **`data class`** and use **`copy`**.
> 5. When you hold state, prefer **read-only** collections over mutable ones.
> 6. **Design your mutation points wisely** and do not produce unnecessary ones; **do not expose mutable objects**.

> [!warning] Item 1 的「例外」（必须知道什么时候可以不守）
> 有时我们**确实偏好可变对象，因为它们更高效（more efficient）**。作者的附加条件是：
> - 这种优化**只允许出现在性能关键部分**（原文指向 Part 3: Efficiency）；
> - 一旦用了，**必须记得可变性在多线程准备上需要更多注意力**；
> - **基线仍然是：限制可变性（The baseline is that we should limit mutability）。**

> [!question] 自测（Item 1）
> 1. `val` 到底保证什么、不保证什么？（提示：不提供 mutation point，但值可变）
> 2. 非局部属性能被 smart cast 的**两个必要条件**是什么？
> 3. 为什么 `if (list is MutableList) list.add(4)` 在 JVM 上会抛 `UnsupportedOperationException`？为什么作者说「一年后行为不保证」？
> 4. `val list1: MutableList` 与 `var list2: List` 各自的 `+=` 翻译成什么？各自的优缺点？
> 5. 列出不可变对象的 6 条优势，并说明「不能把可变对象放 set/作 map key」的机制原因。

---

### Item 2: Minimize the scope of variables 最小化变量作用域（p41）

> [!abstract] Item 2 主线
> 定义状态时，**尽量收紧变量/属性的作用域**，两条手段：
> - **用局部变量代替属性**（local variables instead of properties）
> - **在尽可能窄的作用域里声明变量** —— 例如只在循环里用到的变量，就定义在循环内
>
> **作用域（scope）定义**：程序中该元素**可见**的区域。在 [[Kotlin]] 中作用域**几乎总是由花括号 `{}` 创建**，且**通常可以访问外层作用域的元素**。

#### 2.1 作用域的基本示例（p41）

```kotlin
val a = 1
fun fizz() {
    val b = 2
    print(a + b)
}
val buzz = {
    val c = 3
    print(a + c)
}
// Here we can see a, but not b nor c
```

> [!note] 规则
> `fizz` / `buzz` 内部能访问外层变量 `a`；**反过来不行** —— 外层看不到函数内部的 `b` / `c`。
> 作者补充：作用域里还会嵌作用域（**lambda 套 lambda** 最常见），总之——**在尽可能窄的作用域中定义变量**。

#### 2.2 收紧作用域：循环变量的三种写法（p42）

```kotlin
// Bad
var user: User
for (i in users.indices) {
    user = users[i]
    print("User at $i is $user")
}

// Better
for (i in users.indices) {
    val user = users[i]
    print("User at $i is $user")
}

// Same variables scope, nicer syntax
for ((i, user) in users.withIndex()) {
    print("User at $i is $user")
}
```

| 写法 | `user` 的作用域 | 评价 |
|---|---|---|
| Bad（`var user` 在循环外） | 循环内**和循环外都能访问** | ❌ 作用域外溢，且是 `var` |
| Better（`val user` 在循环内） | **仅限循环体** | ✅ 收紧 + `val` |
| `withIndex()` 解构 | 同上 | ✅ **作用域相同，语法更漂亮** |

#### 2.3 为什么窄作用域更好：三条理由（p42-43）

| # | 理由 | 原文要点 |
|---|---|---|
| 1 | **程序更好追踪、更好管理** | 分析代码时要脑内维护「此刻有哪些元素」，元素越多越难写；**程序越简单，越不容易坏** —— 与「不可变优于可变」同源 |
| 2 | **可变属性的变更更容易跟踪** | 只能在更小范围内被修改时，更容易推理它的变化、更容易改它的行为 |
| 3 | **防止被别人「过度使用」** | 典型滥用：有人在循环外接着用那个迭代变量来做「最后一个元素」的处理 —— 别人为了搞懂里面是什么值，得把整套推理过程读完。这是**无谓的复杂化** |

#### 2.4 变量「声明即初始化」（p43-44）

> [!note] 核心规则
> 无论只读还是读写，**变量最好在定义时就初始化**。不要让读代码的人再去找它是**在哪里**被定义的。
> Kotlin 提供的工具：`if` / `when` / **`try-catch`** / **[[Elvis 运算符]] Elvis operator** —— 它们都可以**作为表达式**使用。

**反例 vs 正例（单个属性）**：

```kotlin
// Bad
val user: User
if (hasValue) {
    user = getValue()
} else {
    user = User()
}

// Better
val user: User = if(hasValue) {
    getValue()
} else {
    User()
}
```

**反例 vs 正例（多个属性 → [[解构声明]] destructuring declaration）**：

```kotlin
// Bad
fun updateWeather(degrees: Int) {
    val description: String
    val color: Int
    if (degrees < 5) {
        description = "cold"
        color = Color.BLUE
    } else if (degrees < 23) {
        description = "mild"
        color = Color.YELLOW
    } else {
        description = "hot"
        color = Color.RED
    }
    // ...
}

// Better
fun updateWeather(degrees: Int) {
    val (description, color) = when {
        degrees < 5 -> "cold" to Color.BLUE
        degrees < 23 -> "mild" to Color.YELLOW
        else -> "hot" to Color.RED
    }
    // ...
}
```

#### 2.5 作用域过宽的真实危险：捕获（Capturing）（p44-47）

> [!warning] 本节是全章最值得做实验的一节 —— 结果非常反直觉
> 背景：作者教 [[协程]] 时的练习 —— 用 **sequence builder** 实现「埃拉托斯特尼筛法」找素数。算法三步：
> 1. 取一列从 **2** 开始的数；
> 2. 取第一个，它是素数；
> 3. 对余下的数，**去掉第一个，并筛掉所有能被该素数整除的数**。

**基础实现（有限范围 2..100）**：

```kotlin
var numbers = (2..100).toList()
val primes = mutableListOf<Int>()
while (numbers.isNotEmpty()) {
    val prime = numbers.first()
    primes.add(prime)
    numbers = numbers.filter { it % prime != 0 }
}
print(primes) // [2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31,
// 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97]
```

**正解：用 [[序列]] `sequence` 生成潜在无限的素数序列（p45-46）**

```kotlin
val primes: Sequence<Int> = sequence {
    var numbers = generateSequence(2) { it + 1 }

    while (true) {
        val prime = numbers.first()
        yield(prime)
        numbers = numbers.drop(1)
            .filter { it % prime != 0 }
    }
}

print(primes.take(10).toList())
// [2, 3, 5, 7, 11, 13, 17, 19, 23, 29]
```

**反例：把 `prime` 提出循环「优化」（原书里几乎每期课都有人这么改）**

```kotlin
val primes: Sequence<Int> = sequence {
    var numbers = generateSequence(2) { it + 1 }

    var prime: Int
    while (true) {
        prime = numbers.first()
        yield(prime)
        numbers = numbers.drop(1)
            .filter { it % prime != 0 }
    }
}
```

结果**不再正确**，前 10 个 yield 出来的数是：

```kotlin
print(primes.take(10).toList())
// [2, 3, 5, 6, 7, 8, 9, 10, 11, 12]
```

> [!note] 为什么会这样？（必背的机理解释）
> 因为**捕获（captured）了变量 `prime`**。
> - [[序列]] 的过滤是**惰性（lazily）**执行的 —— 这是 [[惰性求值]] lazy evaluation 的典型陷阱：每一步都在**叠加越来越多的 filter**；
> - 「优化版」里，每次叠加的 filter **引用的是同一个可变属性 `prime`**，而不是当时的快照；
> - 于是**所有 filter 永远都在拿 `prime` 的最后一次值去做过滤** —— 过滤失效；
> - 只有 `drop` 还在起作用，所以结果退化为「连续数字」（唯一例外是 **4**，因为那时 `prime` 还等于 2）。

> [!tip] 防御手段（作者的结论）
> 一方面**避免可变性**，另一方面**偏好更窄的变量作用域** —— 两者共同防止「意外的捕获」。

#### 2.6 Item 2 总结（p47）

- 出于多种理由，**变量应定义在尽可能接近使用点的最小作用域**；
- **局部变量同样优先 `val` 而非 `var`**；
- 时刻意识到 **变量会被 lambda 捕获**。

> [!question] 自测（Item 2）
> 1. `withIndex()` 解构写法为什么「作用域相同但更漂亮」？
> 2. 需要同时设置多个属性时，用什么语言特性既保证「声明即初始化」又不啰嗦？
> 3. 素数序列那个例子中，为什么正确答案要用 `val prime`（而不是 `var`）？最终输出会退化成什么？

---

### Item 3: Eliminate platform types as soon as possible 尽快消除平台类型（p48）

> [!abstract] Item 3 主线
> [[Kotlin]] 的 **null-safety（[[空安全]] null safety）** 很棒 —— JVM 生态里的 [[Java]] 在社区里以 [[空指针异常]] NPE 闻名，而 Kotlin 的安全机制让 NPE 变得罕见甚至彻底消失。
> **唯一无法完全保护的地方**：和一门**没有扎实 null-safety 的语言**（Java、C）交界的地方。
> **核心定义**：**[[平台类型]] platform type** —— **来自另一种语言、且可空性未知的类型**。记作类型名后加一个感叹号，例如 `String!`。

#### 3.1 为什么不是「默认当作可空」？（p48-49）

**提问**：一个 Java 方法返回 `String`，在 Kotlin 里应该是什么类型？

| Java 侧标注 | Kotlin 侧类型 |
|---|---|
| `@Nullable` | `String?` |
| `@NotNull` | `String` |
| **两者都没有** | **平台类型 `String!`** |

> [!note] 为什么不干脆全当 nullable？（作者的反驳）
> 全当 nullable 理论上是**安全**的（Java 里一切皆可空），但代价很大：
> - 我们**常常知道**某个东西不为 null，于是代码里会到处出现 `!!`；
> - **真正致命的是泛型**：假设 Java 返回完全无标注的 `List<User>`，若 Kotlin 默认可空，你不仅要断言整个 list，还得过滤元素里的 null：
>   ```kotlin
>   // Java
>   public class UserRepo {
>
>       public List<User> getUsers() {
>           //***
>       }
>   }
>
>   // Kotlin
>   val users: List<User> = UserRepo().users!!.filterNotNull()
>   ```
> - 换成 `List<List<User>>` 就更离谱：
>   ```kotlin
>   val users: List<List<User>> = UserRepo().groupedUsers!!
>       .map { it!!.filterNotNull() }
>   ```
> - `List` 好歹还有 `map` 和 `filterNotNull`；**换成别的泛型类型，可空性会更麻烦**。

#### 3.2 平台类型的两条关键性质（p49）

> [!warning] 必背考点 1：`String!` 这个写法**不能写在代码里**
> 平台类型是 **non-denotable（不可指称）** 的 —— 你**无法在语言里显式写出**这个类型。
> 当平台值赋给 Kotlin 变量/属性时，它**只能被推断，不能被显式声明**；我们能做的是**选择自己期望的类型**：要 nullable 就写 `?`，要 non-null 就不写。

```kotlin
// Java
public class UserRepo {
    public User getUser() {
        //...
    }
}

// Kotlin
val repo = UserRepo()
val user1 = repo.user
// Type of user1 is User!
val user2: User = repo.user
// Type of user2 is User
val user3: User? = repo.user // Type of user3 is User?
```

正因为如此，**从 Java 取泛型类型不再是问题**（这就是设计 platform type 的收益）：

```kotlin
val users: List<User> = UserRepo().users
val users: List<List<User>> = UserRepo().groupedUsers
```

> [!warning] 必背考点 2：它仍然危险 —— 「现在不返回 null」不等于「将来不返回 null」
> 原文要害：**即使一个函数现在不返回 null，也不代表以后不会变**。如果设计者**既没用注解指定、也没在注释里说明**，他完全可以**在不改变任何契约的前提下**引入返回 null 的行为。

> [!tip] 对 Java 侧的建议（若能改 Java 代码）
> **在凡是能与 Kotlin 互操作的地方加上 `@Nullable` 和 `@NotNull`**：
> ```java
> // Java
> import org.jetbrains.annotations.NotNull;
>
> public class UserRepo {
>     public @NotNull User getUser() {
>         //...
>     }
> }
> ```
> 这是「支持好 Kotlin 开发者」最重要的步骤之一（**对 Java 开发者也是重要信息**）。
> **真实案例**：Kotlin 成为 Android 一等公民后，Android API 引入的**最重要改动之一**就是给大量暴露类型加注解 —— 这让 Android API 变得对 Kotlin 友好得多。

#### 3.3 支持的注解清单（p51）

| 来源 | 注解 |
|---|---|
| **JetBrains** | `@Nullable`、`@NotNull`（`org.jetbrains.annotations`） |
| **Android** | `@Nullable`、`@NonNull`（`androidx.annotation`、`com.android.annotations`、support library `android.support.annotations`） |
| **JSR-305** | `@Nullable`、`@CheckForNull`、`@Nonnull`（`javax.annotation`） |
| **JavaX** | `@Nullable`、`@CheckForNull`、`@Nonnull`（`javax.annotation`） |
| **FindBugs** | `@Nullable`、`@CheckForNull`、`@PossiblyNull`、`@NonNull`（`edu.umd.cs.findbugs.annotations`） |
| **ReactiveX** | `@Nullable`、`@NonNull`（`io.reactivex.annotations`） |
| **Eclipse** | `@Nullable`、`@NonNull`（`org.eclipse.jdt.annotation`） |
| **Lombok** | `@NonNull`（`lombok`） |

> [!info] 原文脚注链接（保留）
> 当前支持的全部注解清单：`https://bit.ly/2XP5rb2`

**另一种方案：整体默认非空** —— 用 JSR 305 的 `@ParametersAreNonnullByDefault` 声明 Java 中所有类型默认 Notnull。

#### 3.4 为什么必须「尽快消除」：`statedType` vs `platformType`（p52-53）

```kotlin
// Java
public class JavaClass {
    public String getValue() {
        return null;
    }
}

// Kotlin
fun statedType() {
    val value: String = JavaClass().value // NPE
    //...
    println(value.length)
}

fun platformType() {
    val value = JavaClass().value
    //...
    println(value.length) // NPE
}
```

> [!note] 核心考点：**两者都会 NPE，区别在于 NPE 抛在哪里**
> | 版本 | NPE 位置 | 排查难度 |
> |---|---|---|
> | `statedType`（显式写 `String`） | **从 Java 取值的那一行** | 一目了然：错误假设了非空类型，改这里并按新类型调整下游即可 |
> | `platformType`（类型推断） | **把它当非空使用的地方** —— 可能是某个复杂表达式的**中间某处** | 难：这个变量**一会儿被当可空、一会儿被当非空**，可能安全用了好几次之后突然崩 |
>
> 原文结论：平台类型的变量**既可以被当可空也可以被当非空使用**，此时**类型系统不保护我们**。这与 Java 的情形类似 —— **但在 Kotlin 里我们不预期「仅仅使用一个对象」就会 NPE**，所以迟早有人会不安全地用它，然后得到一个**原因不易查找**的运行时异常。

#### 3.5 最危险的形态：平台类型被传播出去（p53-54）

**反例 —— 把平台类型暴露成接口的一部分**：

```kotlin
interface UserRepo {
    fun getUserName() = JavaClass().value
}
```

> [!warning] 这里**推断出来的返回类型是平台类型** —— 意味着**每个使用方都可以自行决定它是否可空**。于是可能出现「定义处当可空、使用处当非空」的分裂：

```kotlin
class RepoImpl: UserRepo {
    override fun getUserName(): String? {
        return null
    }
}

fun main() {
    val repo: UserRepo = RepoImpl()
    val text: String = repo.getUserName() // NPE in runtime
    print("User name length is ${text.length}")
}
```

> [!note] 原文定性（背这句）：**Propagating a platform type is a recipe for disaster.**
> 平台类型很麻烦，出于安全理由，**我们应该总是尽快消除它们，并且不让它们传播**。IntelliJ IDEA 会在此给出 **warning** 帮我们兜底。

#### 3.6 Item 3 总结（p54-55）

- 来自其他语言、可空性未知的类型 = **platform type**，因为危险应**尽快消除**且**不允许传播**；
- 对暴露出去的 Java 构造器、方法、字段，**用 nullability 注解显式指定类型**（对 Java 与 Kotlin 开发者都是宝贵信息）。

> [!question] 自测（Item 3）
> 1. `String!` 能写进代码吗？为什么它是 non-denotable？
> 2. 为什么 Kotlin 不把无标注的 Java 返回值一律当作 `String?`？（举 `List<List<User>>` 的例子说明）
> 3. `statedType` 与 `platformType` 的 NPE 分别在哪一行抛出？哪种更难排查？
> 4. 接口里 `fun getUserName() = JavaClass().value` 为什么会成为灾难？怎么修？

---

### Item 4: Do not expose inferred types 不要暴露推断类型（p56，仅开头）

> [!info] 本段语料边界说明
> 本次片段到 **p56** 结束，此处只出现 **Item 4 的标题与开篇**，正文将在本文档下方的「Item 4（续完，p56-58）」中完整展开。下面先把 p56 已经讲到的**核心前提**记下来。

> [!note] Item 4 开篇核心考点：推断类型是「右侧的精确类型」，不是父类/接口
> [[类型推断]] 是 Kotlin 在 JVM 世界里最受欢迎的特性之一（火到 **Java 10 也引入了类型推断**，尽管相对 Kotlin 受限）。但使用它有风险 —— 首要一条：
> ```kotlin
> open class Animal
> class Zebra: Animal()
>
> fun main() {
>     var animal = Zebra()
>     animal = Animal() // Error: Type mismatch
> }
> ```
> **多数情况下这不是问题**：推断得太窄就显式写出来即可：
> ```kotlin
> open class Animal
> class Zebra: Animal()
>
> fun main() {
>     var animal: Animal = Zebra()
>     animal = Animal()
> }
> ```
> **真正的危险在于**：当我们**不能控制那个库或那个模块**时，暴露推断类型就变得非常危险（原文 "inferred type exposition can be really dangerous"，随后接 car factory 接口示例 —— 超出本段页范围，见后半篇）。

---

---


> [!abstract] 本段主线（p57-93）
> 本段接续前半篇，**完成第 1 章 Safety 的后半** ：
> 1. **Item 4 不要暴露推断类型（p56-58，收尾）** —— [[类型推断]] 出来的类型只是「右侧的精确类型」，一旦暴露到外部 API，会**莫名其妙把 API 收窄**；
> 2. **Item 5 尽早声明你的期望（p59-66）** —— `require` / `check` / `assert` / `Elvis + return|throw` 四件套，把「约定」变成「运行时肯定读得见的检查」，并顺带拿到 [[智能转换]]；
> 3. **Item 6 优先使用标准异常（p70）**；
> 4. **Item 7 缺值时优先 `null` 或 `Failure` 结果（p72）**；
> 5. **Item 8 正确处理 null（p76）**；
> 6. **Item 9 用 `use` 关闭资源（p87）**；
> 7. **Item 10 写单元测试（p90）**。
> 一句话记忆：**把「希望」写成检查，把「异常」写成标准类型，把「可能没有」写成 `null` 或 `Result.Failure`，把「资源」交给 `use`，把「正确性」交给测试。**

> [!tip] 本段定位
> - 前半段（Item 4-5）偏**防御性编程**：让错误**尽早、就地、明确**地抛出来。
> - 后半段（Item 6-10）偏**错误建模与资源/测试**：把错误放进类型系统，把收尾放进语言结构。
> - Item 5 的 `require`+[[契约]] contract 机制是理解后半段的钥匙 —— 它是「检查」与「类型转换」之间的桥。

---

## 后半篇结构概览（p57-93）
| Item | 主题 | 起始页 | 一句话规则 |
|---|---|---|---|
| Item 4 | Do not expose inferred types 不要暴露推断类型 | p56（收尾于 p58） | 外部 API 必须显式写类型，别让推断结果随实现漂移 |
| Item 5 | Specify your expectations on arguments and state 声明你对参数与状态的期望 | p59 | `require`(参数) / `check`(状态) / `assert`(实现自检) / Elvis+`return`/`throw` |
| Item 6 | Prefer standard errors to custom ones 优先标准异常 | p70 | 复用标准库异常而不是自造一堆类 |
| Item 7 | Prefer null or Failure result when the lack of value is possible 缺值时返回 `null` / `Failure` | p72 | 用返回值表达「没有」，别用异常做控制流 |
| Item 8 | Handle nulls properly 正确处理 null | p76 | 明确处理，不靠 `!!` 掩埋问题 |
| Item 9 | Close resources with use 用 `use` 关闭资源 | p87 | `use` 保证 `Closeable` 被关闭 |
| Item 10 | Write unit tests 写单元测试 | p90 | 测试是安全性的最后一道防线 |

---

### Item 4: Do not expose inferred types 不要暴露推断类型（续完，p56-58）

> [!info] 承上说明
> 前半篇已在 **p56** 记录了 Item 4 的开篇（推断类型 = 右侧精确类型）。本段从 **p57** 的 car factory 故事接上，完成 Item 4。

#### 4.1 故事：一个被悄悄收窄掉的 API（p57）

**起点 —— 一个正常的工厂接口**：

```kotlin
interface CarFactory {
    fun produce(): Car
}
```

**作者加了一个「默认车」** —— 因为大多数工厂都产它，于是做成默认实现：

```kotlin
interface CarFactory {
    fun produce() = DEFAULT_CAR
}
```

配合：

```kotlin
val DEFAULT_CAR: Car = Fiat126P()
```

**致命的第二笔**（另一位开发者后来做的事）：他看 `DEFAULT_CAR` 觉得类型也能推断，于是写成

```kotlin
val DEFAULT_CAR = Fiat126P()
```

> [!warning] 灾难结果
> **现在所有工厂只能产出 `Fiat126P` 了。**（"Now, all your factories can only produce Fiat126P. Not good."）
> 关键链条：接口 `produce()` 的**返回类型被推断** → 推断结果等于 `DEFAULT_CAR` 的类型 → `DEFAULT_CAR` 的类型又被推断成 `Fiat126P` → **API 被两级推断悄悄锁死**。

**作者的修复成本分析**：

| 场景 | 后果 |
|---|---|
| 接口是**你自己**定义的 | 问题大概率**很快被发现**，而且容易修 |
| 接口是**外部 API⁸** 的一部分 | 你的第一次通知很可能来自**愤怒的用户** |

> [!note] 原文脚注 8：什么叫 external API⁸（原样保留定义）
> 「可能被**外部模块**或**由不同开发者维护的代码部分**使用的元素（类、函数、对象）。
> 例如，在库中，指的是所有 `public` 和 `protected` 的类、函数和对象声明。」

#### 4.2 为什么还要「为了可读性」显式写类型（p57）

> 除了安全性：**返回类型本身就是重要信息** —— 对不熟悉这个 API 的人来说是首要提示。
> 因此出于可读性，**尤其在从外部可见的那部分 API（即 exposed API）**，应当显式写出类型。

#### 4.3 Item 4 总结（p58）

> [!note] 两条规则
> 1. **通用规则**：**只要我们不能确定类型，就应该把它写出来**。类型是有价值的信息，不该被隐藏（与 Item 14: Specify the variable type when it is not clear 呼应）。
> 2. **安全性规则**：**在外部 API 中，永远显式指定类型**。我们不能让类型被意外地改变 —— **推断出来的类型可能过于受限，也可能随着项目演进而过于容易地变化**。

> [!question] 自测（Item 4）
> 1. `interface CarFactory { fun produce() = DEFAULT_CAR }` 加上 `val DEFAULT_CAR = Fiat126P()` 之后，为什么所有工厂只能产 Fiat126P？
> 2. external API⁸ 的原文定义是什么？举两个例子。
> 3. 除了安全理由，作者还给了什么理由要求显式写类型？

---

#### Item 5: Specify your expectations on arguments and state 尽早声明你对参数与状态的期望（p59）

> [!abstract] Item 5 主线
> **总原则**：When you have expectations, **declare them as soon as possible**（有期望就尽早声明）。
> [[Kotlin]] 提供的四件武器：
>
> | 武器 | 用途 | 抛什么 / 怎么工作 |
> |---|---|---|
> | **`require` block** | 声明**对参数（arguments）**的期望 | 不满足抛 `IllegalArgumentException` |
> | **`check` block** | 声明**对状态（state）**的期望 | 不满足抛 `IllegalStateException` |
> | **`assert` block** | 检查「某件事是真的」的通用方式 | **在 [[JVM]] 上只在 testing 模式下求值**（需 `-ea`） |
> | **[[Elvis 运算符]] + `return` / `throw`** | 处理「值为 null 就提前返回/抛」的一句式写法 | 见 Item 8 |
>
> 综合示例（节选自 `Stack<T>`）：
> ```kotlin
> // Part of Stack<T>
> fun pop(num: Int = 1): List<T> {
>     require(num <= size) {
>         "Cannot remove more elements than current size"
>     }
>     check(isOpen) { "Cannot pop from closed stack" }
>     val ret = collection.take(num)
>     collection = collection.drop(num)
>     assert(ret.size == num)
>     return ret
> }
> ```

> [!note] 重要前提（别理解错）
> 用代码声明期望 **并不能免除你在文档里写清楚这些期望的义务**（"does not free us from the necessity to specify those expectations in the documentation"），但仍然极有帮助 —— 因为**不是人人都会读文档，也不是人人都会读函数体**。

##### 5.1 声明式检查的四条优势（p59-60）

| # | 优势 | 要点 |
|---|---|---|
| 1 | **期望变得可见** | 连**不读文档**的程序员也能看到 |
| 2 | **不满足就抛异常，而不是导致意外行为** | 关键：异常**在状态被修改之前**抛出，所以不会出现「修改只应用了一部分」的情况 |
| 3 | **代码有自检查能力** | 条件已经在代码里被检查，因此**需要写的单元测试变少** |
| 4 | **与 [[智能转换]] 配合** | 上面列出的所有检查都支持 smart-casting，因此**需要的强转变少** |

> [!info] 原文脚注 9：为什么要「原子地」做事（保留原故事）
> 作者回忆 Gameboy 宝可梦游戏里可以在传送途中**恰好断开连接线**来**复制**宝可梦 —— 断开后两台 Gameboy 上都有这只宝可梦。类似「作弊」在很多游戏里都成立，它们通常都依赖**在正确时机关机**。
> **所有这类问题的通用解法**：让相关联的事务**是原子的 —— 要么全都发生，要么全都不发生**。例如「给 A 账户加钱」与「从 B 账户扣钱」必须同时成功。（**大多数数据库都支持原子事务。**）
> → 这正是第 2 条优势强调「在改状态之前抛异常」的工程理由。

##### 5.2 参数检查：`require`（p61-62）

> [!note] 什么时候需要 `require`
> 定义带参函数时，常有**无法用类型系统表达**的期望。原文三个例子：
> - 计算**阶乘**时，要求参数是**正整数**；
> - 做**聚类（clusters）**时，要求点集**非空**；
> - **发邮件**给用户时，要求该用户**有 email**，且这个值**是合法的邮箱地址**（并假定调用者应在调用前自行检查邮箱正确性）。

```kotlin
fun factorial(n: Int): Long {
    require(n >= 0)
    return if (n <= 1) 1 else factorial(n - 1) * n
}

fun findClusters(points: List<Point>): List<Cluster> {
    require(points.isNotEmpty())
    //...
}

fun sendEmail(user: User, message: String) {
    requireNotNull(user.email)
    require(isValidEmail(user.email))
    //...
}
```

**带惰性消息的写法**（消息写在调用之后的 lambda 里，用到才拼接）：

```kotlin
fun factorial(n: Int): Long {
    require(n >= 0) { "Cannot calculate factorial of $n " +
        "because it is smaller than 0" }
    return if (n <= 1) 1 else factorial(n - 1) * n
}
```

> [!note] 为什么放在函数最开头？
> 放在开头，我们就能保证：**参数不对，函数立刻停下，调用者不会漏掉**。
> 而且**抛出的异常是清晰的** —— 对比另一种情形：一个「奇怪的结果」被一路传播到很远的地方才崩掉，排查成本极高。
> 换句话说：**一旦在开头正确声明了对参数的期望，后续代码就可以假定这些期望已经成立。**

##### 5.3 状态检查：`check`（p62-63）

> [!note] 什么时候需要 `check`
> 常见例子：
> - 某些函数要求**对象先被初始化**；
> - 某些操作**只有在用户已登录时**允许；
> - 某些函数要求**对象处于 open 状态**。

```kotlin
fun speak(text: String) {
    check(isInitialized)
    //...
}

fun getUserInfo(): UserInfo {
    checkNotNull(token)
    //...
}

fun next(): T {
    check(isOpen)
    //...
}
```

| 对比 | `require` | `check` |
|---|---|---|
| 检查对象 | **参数 arguments** | **状态 state** |
| 抛出 | `IllegalArgumentException` | `IllegalStateException` |
| 惰性消息 | 支持（`{ "..." }`） | 支持（同 `require`） |
| 放置位置 | 函数开头 | 通常放开头，**一般在 `require` 之后**；但**局部**的状态期望可以在后面再 `check` |

> [!warning] 使用时机（作者明确的两条）
> 1. **当我们怀疑调用者可能破坏契约**、在不该调用的时候调用 —— 与其相信他不会这么做，**不如检查并抛出合适的异常**；
> 2. **当我们不信任自己的实现是否正确管理了状态** —— 不过这种「主要为了测试自己实现而做的检查」，有另一个专门的函数：**`assert`**。

##### 5.4 断言：`assert`（p64-65）

> [!note] 语义定位
> 有些事「**当函数被正确实现时，我们知道它一定为真**」。例如：一个被要求返回 10 个元素的函数，我们就期望它返回 10 个。
> 但这**不代表我们总是对的**：可能是实现本身错了，可能是依赖的函数被人改了，可能是重构之后不再正确。

**先说基线：单元测试才是检查实现正确性的最基本手段** —— 原文给出的测试：

```kotlin
class StackTest {

    @Test
    fun `Stack pops correct number of elements`() {
        val stack = Stack(20) { it }
        val ret = stack.pop(10)
        assertEquals(10, ret.size)
    }

    //...
}
```

> 但作者指出：**「弹出的数量 == 期望的数量」对这个函数是相当普适的性质**，几乎每次 `pop` 调用都值得检查。只在单个用例里查一次是**相当幼稚**的（there might be some edge-cases）。
> **更好的做法：把断言放进函数本身。**

```kotlin
fun pop(num: Int = 1): List<T> {
    //...
    assert(ret.size == num)
    return ret
}
```

> [!warning] 必背考点：`assert` 在生产环境默认不生效
> - 这类条件 **目前仅在 Kotlin/JVM 上启用**，且**除非用 `-ea` JVM 选项开启，否则不会被检查**；
> - **默认情况下生产环境不抛异常；只在跑测试时默认开启**；
> - 作者的评价：「这通常是我们想要的」—— 如果我们犯了个错，**也许更希望用户不要察觉到**；
> - **如果这是严重的、很可能发生的、后果重大的错误 → 用 `check` 而不是 `assert`。**

**把 `assert` 放在函数里（相对放在单元测试里）的 4 条优势**：

| # | 优势 |
|---|---|
| 1 | 让代码**自检**，使测试更高效 |
| 2 | 期望是针对**每一个真实用例**被检查的，而不只是几个具体用例 |
| 3 | 可以在**执行的确切点位**做检查 |
| 4 | 让代码**尽早失败、更接近真正的问题** —— 从而容易定位异常行为从何时何地开始 |

> [!warning] 别误会
> 作者强调：**要让 `assert` 发挥作用，你仍然必须写单元测试**。在标准应用运行中，`assert` **不会抛任何异常**。
> 补充文化差异：**断言在 Python 中是常见实践，在 Java 中不太常见**。在 [[Kotlin]] 里放心用它来让代码更可靠。

##### 5.5 空安全与 [[智能转换]]：`require` / `check` 的契约（p66-67）

> [!note] 核心机制（这是本节最值得记的一条）
> `require` 与 `check` 都带有 **Kotlin [[契约]] contract** —— 声明「**当函数正常返回时，它的 predicate 为真**」：
> ```kotlin
> public inline fun require(value: Boolean): Unit {
>     contract {
>         returns() implies value
>     }
>     require(value) { "Failed requirement." }
> }
> ```
> 因此，**在这些块里检查过的一切，在同一函数后续代码中都会被认为是真的**。这与 smart casting 天然契合。

**类型检查场景**（注意前提：`outfit` 属性必须是 **final**）：

```kotlin
fun changeDress(person: Person) {
    require(person.outfit is Dress)
    val dress: Dress = person.outfit
    //...
}
```

**判空场景**（两行写法）：

```kotlin
class Person(val email: String?)

fun sendEmail(person: Person, message: String) {
    require(person.email != null)
    val email: String = person.email
    //...
}
```

**正例：专用函数 `requireNotNull` / `checkNotNull`**（既能 smart cast，又能当**表达式**「解包」）：

```kotlin
class Person(val email: String?)
fun validateEmail(email: String) { /*...*/ }

fun sendEmail(person: Person, text: String) {
    val email = requireNotNull(person.email)
    validateEmail(email)
    //...
}

fun sendEmail(person: Person, text: String) {
    requireNotNull(person.email)
    validateEmail(person.email)
    //...
}
```

> [!note] 上面这组代码的对比要点
> - **第一个版本**：`requireNotNull` 作为**表达式**用，`email` 被 smart cast 成 `String`；
> - **第二个版本**：只做断言不取值，后面那行的 smart cast 能否成立取决于 `email` 是否 final —— 这里作者用来示范「检查本身会约束后续」。

##### 5.6 Elvis 运算符 + `return` / `throw`（p67-68）

> [!note] 为什么它流行
> 对可空性，还有一个非常流行的写法：**右侧放 `throw` 或 `return` 的 [[Elvis 运算符]]**。
> 它**既高度可读，又在行为选择上更灵活** —— 首当其冲的一点：**可以轻松地用 `return` 让函数停下，而不是抛错**。
> ```kotlin
> fun sendEmail(person: Person, text: String) {
>     val email: String = person.email ?: return
>     //...
> }
> ```
> 如果值为 null 时**要做多件事**（比如打日志），把 `return` / `throw` 包进 `run` 里即可：
> ```kotlin
> fun sendEmail(person: Person, text: String) {
>     val email: String = person.email ?: run {
>         log("Email not sent, no email address")
>         return
>     }
>     //...
> }
> ```

> [!tip] 位置建议
> Elvis + `return`/`throw` 是地道且常用的写法，**不要犹豫用它**。同样地：**尽量把这类检查放在函数开头**，让它们可见、清晰。

##### 5.7 Item 5 总结（p68-69）

> [!note] 为什么要声明期望 —— 四个目的
> 1. **Make them more visible**（更可见）
> 2. **Protect your application stability**（保护应用稳定性）
> 3. **Protect your code correctness**（保护代码正确性）
> 4. **Smart cast variables**（让变量能被智能转换）

**四大机制（原文重述）**：

| 机制 | 说明 |
|---|---|
| `require` block | 声明**参数**期望的通用方式 |
| `check` block | 声明**状态**期望的通用方式 |
| `assert` block | 在 testing 模式下测试某事为真的通用方式 |
| Elvis 运算符 + `return` / `throw` | 处理可空的提前返回/抛出 |

> **补充**：你也可以使用 `throw` 来抛出别的错误（自定义那一档见 Item 6）。

> [!question] 自测（Item 5）
> 1. `require` / `check` / `assert` 各自检查什么、抛什么？`assert` 在生产环境的默认行为？
> 2. 为什么检查要放在修改状态之前？（用宝可梦复制的脚注 9 说明）
> 3. `require` 的惰性消息怎么写？为什么叫「惰性」？
> 4. `requireNotNull` 相比 `require(x != null)` 多给了什么能力？
> 5. 什么时候用 `check` 而不是 `assert`？

---

#### Item 6: Prefer standard errors to custom ones 优先使用标准异常（p70）

> [!abstract] Item 6 主线
> `require` / `check` / `assert` 覆盖了**最常见的** [[Kotlin]] 错误，但还有些意外情形需要表达 —— 这时就轮到 [[异常处理]] 与 [[标准异常]] standard errors 登场。
> 例子：实现一个 **JSON 解析库¹⁰** 时，当 JSON 格式不正确，抛一个 `JsonParsingException` 是合理的：
> ```kotlin
> inline fun <reified T> String.readObject(): T {
>     //...
>     if (incorrectSign) {
>         throw JsonParsingException()
>     }
>     //...
>     return result
> }
> ```
> **规则**：之所以这里用自定义错误，是因为**标准库里没有合适的错误**来表示这种情形。**只要有可能，就应使用标准库异常，而不是自己定义。**

> [!note] 理由（原文）
> 标准库异常**开发者已经认识**，并且应该被复用。**复用那些契约已经确立的知名元素，会让你的 API 更容易学习和理解。**
>
> ¹⁰ 原文脚注：**这只是为了练习**。做 JSON 解析已有很棒的库 —— 它们已经被充分测试、文档化和优化过。

##### 6.1 常用标准异常清单（p70-71）

| 异常 | 何时使用 | 备注 |
|---|---|---|
| **`IllegalArgumentException`** | 参数不合法 | 由 Item 5 的 **`require`** 抛出 |
| **`IllegalStateException`** | 状态不合法 | 由 Item 5 的 **`check`** 抛出 |
| **`IndexOutOfBoundsException`** | **索引参数值超出范围** | 尤其被**集合与数组**使用，例如 `ArrayList.get(Int)` 会抛它 |
| **`ConcurrentModificationException`** | **检测到被禁止的并发修改** | — |
| **`UnsupportedOperationException`** | 声明的**方法不被该对象支持** | 作者提醒：这种情形**应当被避免** —— 一个方法若不支持，**就不该出现在类里**¹¹ |
| **`NoSuchElementException`** | **被请求的元素不存在** | 例如实现 `Iterable` 时，客户端在没有更多元素的情况下调用 `next` |

> [!info] 原文脚注 11：为什么「不支持就别出现」
> 违反的是 **[[接口隔离原则]] Interface Segregation Principle** —— **不应强迫任何使用方依赖它用不到的方法。**

> [!question] 自测（Item 6）
> 1. 什么时候**可以**自定义异常？复用的收益是什么？
> 2. `UnsupportedOperationException` 对应的设计原则是什么？
> 3. `NoSuchElementException` 的典型触发场景？

---

#### Item 7: Prefer null or Failure result when the lack of result is possible 缺结果可能发生时返回 `null` 或 `Failure`（p72）

> [!abstract] Item 7 主线
> **场景**：函数有时**没法产出期望的结果**。原文三例：
> 1. 想从服务器取数据，但**网络连接有问题**；
> 2. 想取**第一个满足条件的元素**，但列表里**没有**；
> 3. 想从文本**解析出对象**，但这段文本**格式错误**。
>
> **两种主要处理机制**：
> - 返回 **`null`** 或 **表示失败的 [[密封类]] sealed class（通常叫 `Failure`）**；
> - **抛异常**。
>
> **一句话规则**：**错误在预期之内 → 返回 `null` / `Failure`；错误不在预期之内 → 抛异常。**

##### 7.1 为什么异常不该被用来传递信息（p72-73）

> [!note] 原文金句（Effective Java by Joshua Bloch）
> **We should use exceptions only for exceptional conditions**（异常只用于异常情形）。
> 因为 **exceptions indicate incorrect, special situations**（异常标示的正是「不正确、特殊的情形」）。

不用异常做信息传递的 **5 条理由**：

| # | 理由 |
|---|---|
| 1 | **异常的传播方式对多数程序员来说可读性更差**，而且在代码里**很容易被漏掉** |
| 2 | **Kotlin 中所有异常都是 unchecked** —— 使用方**既没被强制、也没被鼓励**去处理；它们**常常文档不全**，而且**在使用 API 时并不真的可见** |
| 3 | 因为异常是为异常情形设计的，**JVM 实现者几乎没有动力把它们做得和显式测试一样快** |
| 4 | **把代码放进 `try-catch` 块会抑制编译器本来可以执行的某些优化** |
| 5 | （对比结论）`null` / `Failure` 用来表示**预期内的错误**非常合适：**显式、高效、且能被地道地处理** |

##### 7.2 正例：三个版本的 `readObject`（p73-74）

```kotlin
inline fun <reified T> String.readObjectOrNull(): T? {
    //...
    if (incorrectSign) {
        return null
    }
    //...
    return result
}

inline fun <reified T> String.readObject(): Result<T> {
    //...
    if (incorrectSign) {
        return Failure(JsonParsingException())
    }
    //...
    return Success(result)
}

sealed class Result<out T>
class Success<out T>(val result: T) : Result<T>()
class Failure(val throwable: Throwable) : Result<Nothing>\
()

class JsonParsingException : Exception()
```

> [!warning] 原文不一致处（如实标注，请勿照抄）
> 1. 密封类 `Success` 的属性名是 **`result`**，但下方 `when` 示例却写成了 **`personResult.value.age`** —— 属性名不一致，按原文 `result` 应为 `personResult.result.age`。
> 2. `class Failure(val throwable: Throwable) : Result<Nothing>\ ()` 中的反斜杠换行是 **PDF 排版残留**，实际应写作 `class Failure(val throwable: Throwable) : Result<Nothing>()`。
> 3. ¹² 原文脚注：**在 Kotlin 1.3 时，`kotlin.Result<T>` 还不能用作返回类型**，所以作者自己实现了这个表示 success / failure 的 sum type。（这是本书旧版的历史约束，新版 Kotlin 已放宽，复习时注意版本差异。）

##### 7.3 调用侧：为什么这种方式更好处理（p74）

**返回 `null` 时**，调用方可以任选 null-safety 家族来处理（safe-call / Elvis）：

```kotlin
val age = userText.readObjectOrNull<Person>()?.age ?: -1
```

**返回 union type（`Result`）时**，调用方用 `when` 表达式处理：

```kotlin
val personResult = userText.readObject<Person>()
val age = when(personResult) {
    is Success -> personResult.value.age
    is Failure -> -1
}
```

> [!note] 对比结论（原文）
> - 这种错误处理**不仅比 `try-catch` 更高效，通常也更好用、更显式**；
> - **异常可能被漏掉，并可能让整个应用停下来**；
> - 而 **`null` 值或密封结果类必须被显式处理，但不会打断应用流程**；
> - 选择依据：**需要附带额外失败信息 → 用 `Failure`（记住 `Failure` 可以携带任何你需要的 data）；否则用 `null`。**

##### 7.4 双函数惯例：以 `List` 为例（p74-75）

> [!tip] 一个非常有价值的 API 设计惯例
> 常见做法是**提供两个变体**：一个假定「失败可能发生」，一个把它当作「非预期情形」。
> **`List` 正是如此**：
> | 函数 | 语义 | 失败时 |
> |---|---|---|
> | **`get`** | 我们**期望**该位置有元素 | 抛 `IndexOutOfBoundsException` |
> | **`getOrNull`** | 我们**怀疑**可能越界 | 返回 `null` |
>
> 还有 `getOrDefault` —— 某些时候有用，但作者认为**基本可以用 `getOrNull` + Elvis `?:` 替代**。
>
> **为什么这是好习惯**：如果开发者**确信**自己在安全地取元素，就**不该被迫处理可空值**；反过来，如果他有**任何怀疑**，就该用 `getOrNull` 并**妥善处理缺值**。

> [!question] 自测（Item 7）
> 1. 「预期内错误」与「非预期错误」分别该用什么机制？
> 2. 列举不用异常传递信息的 5 条理由（重点记住 unchecked 与 try-catch 抑制优化）。
> 3. `null` vs `Failure` 的选择依据是什么？
> 4. `get` / `getOrNull` 的分工体现了什么 API 设计哲学？

---

#### Item 8: Handle nulls properly 正确处理 null（p76）

> [!abstract] Item 8 主线
> **`null` 意味着缺少值（a lack of value）**：
> - 对**属性**而言，可能表示**值没有被设置**，或**已被移除**；
> - 对**函数返回值**而言，含义取决于具体函数：
>   - `String.toIntOrNull()` → **`String` 无法被正确解析为 `Int`** 时返回 `null`；
>   - `Iterable<T>.firstOrNull(() -> Boolean)` → **没有元素满足谓词**时返回 `null`。
>
> **核心要求**：`null` 的含义应当**尽可能清晰** —— 因为**可空值必须被处理**，而决定如何处理的人是使用方（API user）。

##### 8.1 四种调用方式与三条总路线（p76）

```kotlin
val printer: Printer? = getPrinter()
printer.print() // Compilation Error

printer?.print() // Safe call
if (printer != null) printer.print() // Smart casting
printer!!.print() // Not-null assertion
```

> [!note] 处理可空值的 **3 条总路线**（先把大方向记住）
> 1. **安全地处理可空性** —— safe call `?.`、smart casting、[[Elvis 运算符]] 等；
> 2. **抛错误**；
> 3. **重构这个函数/属性，让它变成不可空**。

##### 8.2 路线一：安全地处理 null（p77-78）

> [!note] 两个最安全也最流行的手段
> ```kotlin
> printer?.print() // Safe call
> if (printer != null) printer.print() // Smart casting
> ```
> 这两者都保证：**`print` 只在 `printer` 非空时才被调用**。
> 作者评价：**从应用用户的角度看这是最安全的选项**，对程序员也非常舒服 —— 难怪它是最流行的处理方式。

**标准库提供的额外支持（比别的语言广得多）**：

| 工具 | 作用 |
|---|---|
| **Elvis 运算符 `?:`** | 为一个可空类型**提供默认值**；它的**右侧允许任何表达式**，**包括 `return` 和 `throw`**¹³ |
| **`Collection<T>?.orEmpty()`** | 「没有集合」时返回**不可空的 `List<T>`**（而不是 `null`） |
| **`String?` 上的同名函数** | 类似地给可空字符串提供空串兜底 |
| **contracts 支持的 smart cast** | 让 smart casting 能在**函数里**被感知到 |

```kotlin
val printerName1 = printer?.name ?: "Unnamed"
val printerName2 = printer?.name ?: return
val printerName3 = printer?.name ?:
throw Error("Printer must be named")
```

> [!info] 原文脚注 13：为什么 `return` / `throw` 可以出现在 Elvis 右侧
> 因为 **`return` 和 `throw` 都把返回类型声明为 `Nothing`**，而 `Nothing` **是所有类型的子类型**。详见 `https://bit.ly/2Gn6ftO`。

**借助标准库判空函数的 smart cast 示例**：

```kotlin
println("What is your name?")
val name = readLine()
if (!name.isNullOrBlank()) {
    println("Hello ${name.toUpperCase()}")
}

val news: List<News>? = getNews()
if (!news.isNullOrEmpty()) {
    news.forEach { notifyUser(it) }
}
```

> **这些选项 Kotlin 开发者都应当掌握** —— 它们都为「正确处理可空性」提供了有用手段。

##### 8.3 侧栏：[[防御式编程]] vs [[进攻式编程]]（p79）

> [!note] 原文把这两个概念讲得像「阴与阳」，是本节价值观的核心
> | | Defensive programming 防御式编程 | Offensive programming 进攻式编程 |
> |---|---|---|
> | 定义 | 一个统称，指**当代码进入生产环境后提升其稳定性**的各种实践，**常常是对「当前不可能发生」的情况做防御** | 遇到**意外情形就大声抱怨**，去通知造成该情形的开发者，**迫使他纠正** |
> | 适用 | **存在正确处理所有可能情况的办法时**，这是最好的方式 | **不指望它会是 null**、而它偏偏 null 了 —— 这时已**不可能安全地处理**，应当改用进攻式 |
> | 落地 | 正确处理所有可能性（例如 `printer` 为 null 时不用它） | `require` / `check` / `assert`（见 Item 5）就是这一思想的**直接实现** |
>
> **关键理解**：这两种模式**看起来冲突，其实完全不冲突**。它们更像**阴阳（yin and yang）** —— 为了安全性，**程序中两者都需要**，我们必须理解两者并恰当地使用。

##### 8.4 路线二：抛错误（p79-80）

> [!warning] 为什么要抛：**安全地处理 null 有时会把重要信息藏起来**
> 如果 `printer` **偶尔**会是 null，用 `?.` 的结果是：**我们收不到任何通知，只是 `print` 没被调用**。
> 如果我们**期望 `printer` 永远不为 null**，就会惊讶于「为什么 print 没执行」 —— 这类错误**极难排查**。
> **规则**：当我们对某事有**很强的期望**而它没被满足时，**更好的是抛错误**，把意外情形告知程序员。

可用手段：`throw`、`!!`、`requireNotNull`、`checkNotNull`，或其它抛错函数：

```kotlin
fun process(user: User) {
    requireNotNull(user.name)
    val context = checkNotNull(context)
    val networkService =
        getNetworkService(context) ?:
        throw NoInternetConnection()
    networkService.getData { data, userData ->
        show(data!!, userData!!)
    }
}
```

##### 8.5 `!!` 的问题（p80-82）

> [!warning] 本节结论性考点：`!!` 是懒惰的选择
> 原文对 `!!` 的定性：
> - **概念上和 Java 里发生的事类似** —— 我们认为某物非空，猜错了就抛 NPE；
> - 它**抛出一个「什么都不解释」的通用异常**；
> - 它**又短又简单**，因此**容易被滥用或误用**；
> - 常用于「类型是可空的、但我们不认为会 null」的场景 —— **问题是：现在不期望 ≠ 将来不期望**，而 `!!` **只是悄悄地把可空性藏起来**。

**案例 1：求 4 个数最大值**（¹⁴ 标准库里同类函数叫 **`maxOf`**，可比较 2 或 3 个值）

```kotlin
fun largestOf(a: Int, b: Int, c: Int, d: Int): Int =
    listOf(a, b, c, d).max()!!
```

> `max` 返回可空（集合为空时返回 `null`），开发者知道这个 list 不可能为空，于是顺手加了 `!!`。
> **本书审稿人 Márton Braun 指出**：即使这么简单，`!!` 也会导致 NPE —— 有人把它重构成接受任意数量参数，却忽略了「集合不能为空」这个前提已经不成立了：
> ```kotlin
> fun largestOf(vararg nums: Int): Int =
>     nums.max()!!
>
> largestOf() // NPE
> ```
> **结论**：**关于可空性的信息被消音了**，而当它可能重要时，很容易被漏掉。

**案例 2：测试里「稍后才赋值」的属性**

```kotlin
class UserControllerTest {

    private var dao: UserDao? = null
    private var controller: UserController? = null

    @BeforeEach
    fun init() {
        dao = mockk()
        controller = UserController(dao!!)
    }

    @Test
    fun test() {
        controller!!.doSomething()
    }

}
```

> **双重损失**：① 每次用都要解包，**很烦**；② **堵死了这些属性将来真正持有一个有意义的 `null` 的可能性**。
> **正解（本节后面给出）**：使用 **`lateinit`** 或 **`Delegates.notNull`**。

> [!note] 作者的立场（记住这句权衡）
> - **没人能预测代码会如何演进** —— 如果你用了 `!!` 或显式抛错，**就应该假定它总有一天会抛**；
> - 异常是用来表示**意外且不正确**的事情的（呼应 Item 7）；
> - 但是 —— **显式错误比通用 NPE 传达的信息多得多，因此几乎总应优先选择显式错误**；
> - `!!` **确实有意义**的罕见情况：**主要是与那些「可空性表达不正确」的库互操作**的结果。与**为 Kotlin 正确设计的 API** 交互时，这不该成为常态。

> [!tip] 社区实践
> **一般应当避免使用 `!!`**，这一建议在我们的社区里被广泛认可：许多团队有**禁止使用**的政策；有些人把静态分析工具 **Detekt** 配置成「一旦出现就报错」。
> 作者的评价：**这种做法太极端了**，但他同意 `!!` 往往是一种 **code smell**。
> 妙喻收尾：**`!!` 长得像是在尖叫「小心！」或「这里有问题！」，似乎不是巧合。**

##### 8.6 路线三：避免无意义的可空性（p83）

> [!note] 总原则
> **可空性是一种成本**（需要被妥善处理），因此在不需要时应避免它。`null` 可能传递重要信息，但我们**要避免那些对别人来说显得无意义的** `null` —— 否则他们会倾向于用不安全的 `!!`，或被迫重复写一堆只会让代码变乱的通用安全处理。
> **我们要避免对使用方没有意义的可空性。**

**四条最重要的方法**：

| # | 方法 | 说明 |
|---|---|---|
| 1 | **提供函数变体** | 类可以提供「结果被期望」与「缺值被考虑（返回可空或密封结果类）」两种变体 —— 例如 `List<T>` 的 **`get`** 与 **`getOrNull`**（详见 Item 7） |
| 2 | **`lateinit` 属性 / `notNull` 委托** | 当值**一定在使用前被设置、但晚于类创建时**设置 |
| 3 | **不要用 `null` 代替空集合** | 对 `List<Int>?` / `Set<String>?` 这类集合，**`null` 与空集合含义不同**：`null` 表示**根本没有集合**。要表示「没有元素」请用**空集合** |
| 4 | **可空 enum 与 `None` 枚举值是两种不同的消息** | `null` 是需要**单独处理**的特殊消息，但它**不存在于 enum 定义中**，所以可以被加到任何使用侧 |

> [!warning] 第 4 条容易含糊，按原文如实记
> 原文表述为：`Nullable enum and None enum value are two different messages. null is a special message that needs to be handled separately, but it is not present in the enum definition and so it can be added to any use-side you want.`
> 复习要点：**「`enum?` 里的 `null`」与「写进 enum 内部的 `None`」不是同一件事** —— 前者是外部强加、隐式可加的；后者是类型定义的一部分。

##### 8.7 `lateinit` 属性与 `notNull` 委托（p83-85）

**场景**：项目中常有「**不能在类创建时初始化，但一定在首次使用之前被初始化**」的属性。
典型例子：**JUnit 5 的 `@BeforeEach`** 中设置的属性。

**反例（可空 + `!!`）** —— 就是 8.5 案例 2 的那个类：

```kotlin
class UserControllerTest {

    private var dao: UserDao? = null
    private var controller: UserController? = null

    @BeforeEach
    fun init() {
        dao = mockk()
        controller = UserController(dao!!)
    }

    @Test
    fun test() {
        controller!!.doSomething()
    }

}
```

> 每次用时都要从可空转成非空，**极不可取**；而且我们知道这些值在测试前就已被设置，**可空本身是无意义的**。

**正例：`lateinit` 修饰符**（p85）

```kotlin
class UserControllerTest {
    private lateinit var dao: UserDao
    private lateinit var controller: UserController

    @BeforeEach
    fun init() {
        dao = mockk()
        controller = UserController(dao)
    }

    @Test
    fun test() {
        controller.doSomething()
    }
}
```

##### 8.8 `lateinit` 的代价与三条差异（p85-86）

> [!warning] 必背考点：代价
> 如果我们判断错误、**在初始化之前去取值，会抛异常**。听起来可怕，但其实是**我们想要的** —— `lateinit` **只应用在我们确信它会在首次使用前被初始化**的场景；万一我们错了，**我们希望被明确告知**。

**`lateinit` 相对「可空属性」的三点区别**：

| # | 差异 |
|---|---|
| 1 | **不需要每次「解包」**成非空了 |
| 2 | **将来需要时很容易改成可空**，用 `null` 来表示某种有意义的含义 |
| 3 | **一旦被初始化，就不能再回到未初始化状态** |

> [!note] 典型使用场景
> 类**有生命周期**，我们在**最先被调用的几个方法之一**里设置属性，**后续方法**再用它。原文三例：
> - **Android `Activity` 的 `onCreate`**
> - **iOS `UIViewController` 的 `viewDidAppear`**
> - **React `React.Component` 的 `componentDidMount`**

**`lateinit` 用不了的情况 + 正解 `Delegates.notNull`（p86）**

> [!warning] 限制
> 当需要用 **在 [[JVM]] 上映射到基本类型（primitive）** 的类型初始化属性时（如 **`Int`、`Long`、`Double`、`Boolean`**），**不能使用 `lateinit`**。
> 此时用 **`Delegates.notNull`** —— 它**稍慢一点**，但支持这些类型：
> ```kotlin
> class DoctorActivity: Activity() {
>     private var doctorId: Int by Delegates.notNull()
>     private var fromNotification: Boolean by
>         Delegates.notNull()
>
>     override fun onCreate(savedInstanceState: Bundle?) {
>         super.onCreate(savedInstanceState)
>         doctorId = intent.extras.getInt(DOCTOR_ID_ARG)
>         fromNotification = intent.extras
>             .getBoolean(FROM_NOTIFICATION_ARG)
>     }
> }
> ```

**更进一步的方案：用 [[委托属性]] 惰性初始化（p86）**

```kotlin
class DoctorActivity: Activity() {
    private var doctorId: Int by arg(DOCTOR_ID_ARG)
    private var fromNotification: Boolean by
        arg(FROM_NOTIFICATION_ARG)
}
```

> [!note] 为什么委托这么流行
> 属性委托模式详见 **Item 21: Use property delegation to extract common property patterns**。
> 它流行的原因之一正是 —— **它帮助我们安全地避免可空性**。

> [!question] 自测（Item 8）
> 1. 处理可空值的 3 条总路线是什么？
> 2. 为什么 `return` / `throw` 可以放在 Elvis 右侧？（`Nothing` 的角色）
> 3. 防御式编程与进攻式编程的分工？为什么说它们像阴阳？
> 4. `!!` 的四条罪状？作者认可的「极少数合理场景」是什么？
> 5. `max()!!` 那个例子里，重构之后为什么会 NPE？
> 6. `lateinit` 的三个好处、一个代价、一个不支持的场景分别是什么？
> 7. 「不要用 `null` 代替空集合」的理由？

---

#### Item 9: Close resources with use 用 `use` 关闭资源（p87）

> [!abstract] Item 9 主线
> 有些资源**不能被自动关闭**，不再需要时必须调用 `close`，否则就是 [[资源泄漏]] resource leak。我们在 Kotlin/JVM 里使用的 **Java 标准库**包含大量此类资源：
> - **`InputStream` 与 `OutputStream`**
> - **`java.sql.Connection`**
> - **`java.io.Reader`**（`FileReader`、`BufferedReader`、`CSSParser`）
> - **`java.new.Socket`** 与 **`java.util.Scanner`**
>
> 它们都实现了 **`Closeable` 接口**（`Closeable` extends **`AutoCloseable`**）。

> [!warning] 原文存疑处（如实标注）
> 清单中写作 **`java.new.Socket`** —— Java 标准库中实际应为 **`java.net.Socket`**。疑为原书笔误，此处不替原文圆过去。

##### 9.1 为什么需要显式关闭（p87）

这些资源**相当昂贵**，而且**不会自己轻易关闭**（如果不保留引用，GC 最终会处理，但**要花不少时间**）。
所以为了确保不漏掉关闭，**传统做法**是包进 `try-finally`，在 `finally` 里 `close`：

```kotlin
fun countCharactersInFile(path: String): Int {
    val reader = BufferedReader(FileReader(path))
    try {
        return reader.lineSequence().sumBy { it.length }
    } finally {
        reader.close()
    }
}
```

> [!note] 原文对这个结构的评价：**复杂且不正确（complicated and incorrect）**
> 不正确的两点：
> 1. **`close` 自己也可能抛错**，而这个错误**不会被捕获**；
> 2. 如果 **`try` 主体**和 **`finally` 块**都出了错，**只有一个会被正确传播**。
>
> **期望的正确行为**：把**新错误的信息附加（added）到前一个错误上**。

##### 9.2 正例：`use`（p88）

> 正确实现这个逻辑的代码**又长又复杂**，但因为它实在太常见，已经被提取进标准库的 **`use` 函数**。它**可用于任何 `Closeable` 对象**：

```kotlin
fun countCharactersInFile(path: String): Int {
    val reader = BufferedReader(FileReader(path))
    reader.use {
        return reader.lineSequence().sumBy { it.length }
    }
}
```

> **接收者（`reader`）同时作为实参传入 lambda**，所以可以进一步缩短：
> ```kotlin
> fun countCharactersInFile(path: String): Int {
>     BufferedReader(FileReader(path)).use { reader ->
>         return reader.lineSequence().sumBy { it.length }
>     }
> }
> ```

##### 9.3 读文件的专用简便写法：`useLines`（p88-89）

> [!note] 由于「文件处理」和「按行读取」都很常见，标准库还提供了 **`useLines`**：它给出行的 `Sequence<String>`，并在处理完成后关闭底层 reader。

```kotlin
fun countCharactersInFile(path: String): Int {
    File(path).useLines { lines ->
        return lines.sumBy { it.length }
    }
}
```

> [!tip] 关键性质（两条）
> - **适合处理很大的文件** —— 这个 sequence **按需读取**，内存中**一次最多持有一行**；
> - **代价：这个 sequence 只能用一次**。如果需要多次遍历文件的行，**就得多次打开文件**。

**作为表达式使用**：

```kotlin
fun countCharactersInFile(path: String): Int =
    File(path).useLines { lines ->
        lines.sumBy { it.length }
    }
```

> [!info] 延伸（原文指针）
> 以上实现全部使用 [[序列]] sequence 来操作文件，**这是正确的方式** —— 永远只读一行，而不把整个文件内容加载进来。
> 详见 **Item 49: Prefer Sequence for big collections with more than one processing step**。

##### 9.4 Item 9 总结（p89）

- 对实现了 **`Closeable`** 或 **`AutoCloseable`** 的对象，用 **`use`** 操作 —— **安全又简单**；
- 需要操作**文件**时，考虑 **`useLines`**，它产出一个 sequence 用于遍历各行。

> [!question] 自测（Item 9）
> 1. 列出 4 类需要显式关闭的 JVM 资源。
> 2. `try-finally` 手工关闭的两个具体缺陷是什么？正确行为应该是什么？
> 3. `use` 的 lambda 接收者同时也是什么？
> 4. `useLines` 的内存特性与使用次数限制？

---

#### Item 10: Write unit tests 写单元测试（p90）

> [!abstract] Item 10 主线
> 本章讲了很多让代码更安全的方法，但**实现安全的终极手段是各种测试**。
> **第一层：从用户视角**验证应用行为是否正确 —— 这类测试太常被管理层认为是唯一的测试，因为「从外部行为正确」通常是他们的主要目标。这类测试**甚至不需要开发者**：足够多的 tester 就行；长远看**由测试工程师编写自动化测试**通常更好。
>
> **作者的转折**：这类测试对程序员有用，但**并不充分** ——
> - 它们**不能**对系统中**具体某个元素**行为是否正确提供充分保证；
> - 它们也**不能提供开发过程中很有用的快速反馈**。
>
> 因此需要另一种**对开发者更有用、且由开发者编写**的测试：**[[单元测试]] unit tests**。

**示例：验证 `fib`（斐波那契第 n 项）前 5 个数正确**（p90）

```kotlin
@Test
fun `fib works correctly for the first 5 positions`() {
    assertEquals(1, fib(0))
    assertEquals(1, fib(1))
    assertEquals(2, fib(2))
    assertEquals(3, fib(3))
    assertEquals(5, fib(4))
}
```

##### 10.1 单元测试通常检查什么：三类（p90-91）

| 类别 | 说明 | 例子 |
|---|---|---|
| **Common use cases（happy path）** | 期望元素被使用的典型方式 | 测函数对几个小数字是否工作（如上例） |
| **Common error cases / potential problems** | 我们**猜测可能不正确**、或**历史上被证明有问题**的用例 | — |
| **Edge-cases and illegal arguments** | 边界与非法参数 | 对 `Int` 检查 **`Int.MAX_VALUE`** 这种极大的数；对可空对象检查 **`null`** 或**内部填满 null 的对象**；**负数位置没有斐波那契数**，可以测那时函数怎么表现 |

##### 10.2 三条最大优势（p91-92）

| # | 优势 |
|---|---|
| 1 | **测试充分的元素更可靠**。此外还有**心理安全感** —— 元素被充分测试后，我们在其上操作**更有信心** |
| 2 | **不怕重构**。被测好的程序会**越来越好**；反之，在没有测试的程序里，开发者**害怕碰遗留代码**，因为可能**在不知不觉中引入错误** |
| 3 | **用单测验证某物是否正确，往往比手工检查快得多** —— 更快的 feedback-loop 让开发更快、更愉快¹⁶；**发现 bug 越早，修复成本越低** |

> [!note] 为什么单元测积累有价值
> 单测在开发期给出**快速反馈**；测试是**只增不减**的，所以能轻松检查**回归（regression）**；还能覆盖**难以手工测试**的场景。
> 由此衍生出 **[[测试驱动开发]] TDD** —— **先写单测，再写实现**去满足它¹⁵。
> ¹⁵ **TDD 的形式化 3 步**：**Red**（写单测）→ **Green**（只写足够的生产代码让这个失败的测试通过）→ **Refactor**（重构代码使其干净）。然后重复。
> ¹⁶ 作者自嘲式脚注：**我相信没人喜欢等一个项目完整构建并启动**。

##### 10.3 三条劣势 / 成本（p92）

| # | 劣势 | 作者的回应 |
|---|---|---|
| 1 | **写单测要花时间** | **长期看，好的单测反而省时间** —— 后面调试和找 bug 的时间变少；而且**运行单测比手工测试或其它自动化测试快得多** |
| 2 | **为了让代码可测，需要调整代码** | 这类改动往往很难，但通常也会**促使开发者使用良好且成熟（well-established）的架构** |
| 3 | **写好单测很难** | 它需要的技能与理解**与开发的其它部分正交（orthogonal）**；**写得差的单测弊大于利**。每个人都需要学习如何正确地单测 —— **先上一门软件测试或 TDD 的课程会很有用** |

##### 10.4 至少要测哪些部分（p92-93）

> [!note] 最大的挑战是：**获得有效单测的技能，并写出支持单测的代码**。
> 有经验的 [[Kotlin]] 开发者应具备这些能力，并至少为**以下重要部分**写单测：
> 1. **复杂的功能**（Complex functionalities）
> 2. **最可能随时间变化或被重构的部分**
> 3. **业务逻辑**（Business logic）
> 4. **对外 public API 的部分**
> 5. **容易坏的部分**（parts that have a tendency to break）
> 6. **我们修过的生产 bug**（Production bugs that we fixed）

##### 10.5 第 1 章总结（p93）

> [!tip] 全章收尾（原文 Summary）
> 本章从一个反思开始：**我们的第一优先级应当是让程序行为正确**。
> 本章给出的最佳实践能支持这一点，但**在此之上，确保应用行为正确的最好方式是靠测试来检查，尤其是单元测试**。
> 这就是为什么**一个负责任的、讲安全性的章节，至少要有一段关于单元测试的内容** —— **正如一个负责任的商业应用，至少要有一些单元测试。**

> [!question] 自测（Item 10）
> 1. 「用户视角的行为测试」为什么对开发者不充分？（两条）
> 2. 单测通常检查哪三类用例？各举一例。
> 3. TDD 的形式化三步叫什么？
> 4. 单测的三条优势与三条劣势各是什么？
> 5. 至少应对哪 6 类代码写单测？

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 作者认为说服业务方使用 Kotlin 的真正理由是什么？为什么不是「简洁」？
> 2. 持有状态的元素，其行为取决于哪两件事？
> 3. 状态管理难的 5 条理由，逐条说出要点。
> 4. 1000 个线程对同一个 `var num` 各 +1，结果如何？加 `synchronized(lock)` 后结果如何？换成协程呢？
> 5. Kotlin 限制可变性的三大武器分别对应哪个层次？
> 6. `val` 的值可能通过哪几种途径发生改变？
> 7. 非局部属性能被 smart cast 的两个必要条件是什么？给出一个反例。
> 8. 为什么 `if (list is MutableList) list.add(4)` 会抛 `UnsupportedOperationException`？作者为什么说它没有保证？
> 9. 从只读集合变可变集合的正确写法是什么？
> 10. 不可变对象相对可变对象的 6 条优势（尤其第 6 条与哈希表的关系）。
> 11. `data class` 的 `copy` 解决了什么问题？它的代价是什么？
> 12. `val list1: MutableList` 与 `var list2: List` 的 `+=` 分别翻译成什么？最糟的写法是什么？
> 13. 什么是 defensive copying？它与 upcasting 到只读超类型相比，作者更推荐哪个？
> 14. Item 1 的六条 simple rules 与一条例外分别是什么？
> 15. 作用域的定义是什么？[[Kotlin]] 中作用域通常怎么创建？
> 16. 「声明即初始化」可以用哪些语言结构实现？
> 17. `updateWeather` 那个例子如何用解构声明重构？
> 18. 素数 sequence 的例子里，为什么 `var prime` 提取出循环会得到 `[2, 3, 5, 6, 7, 8, 9, 10, 11, 12]`？其中 4 为什么被筛掉了？
> 19. platform type 的定义是什么？为什么它是 non-denotable？
> 20. `statedType` / `platformType` 两种写法各自的 NPE 位置与排查难度？
> 21. 「Propagating a platform type is a recipe for disaster」的具体破坏模式是什么？
> 22. Kotlin 支持哪些来源的 nullability 注解？想让 Java 侧整体默认非空用什么注解？
> 23. Item 4 的核心前提：赋值推断出来的是哪一侧的什么类型？
> 1. Item 4：两级推断如何把 `CarFactory.produce()` 悄悄锁死成 `Fiat126P`？external API⁸ 的定义？
> 2. Item 5：`require` / `check` / `assert` 各自针对什么、抛什么？`assert` 在生产环境的默认行为？开启开关是什么？
> 3. Item 5：为什么要在**修改状态之前**抛异常？用宝可梦复制的脚注解释「原子性」。
> 4. Item 5：`require` 的 [[契约]] contract 是什么内容（`returns() implies value`）？它带来了什么能力？
> 5. Item 5：`requireNotNull` 与 `require(x != null)` 的差别？Elvis + `run { }` 的用途？
> 6. Item 6：什么情况下**可以**自定义异常？列 5 个标准异常及语义。
> 7. Item 6：`UnsupportedOperationException` 违反了哪个 SOLID 原则？
> 8. Item 7：为什么异常不该用来传递信息？说出 5 条理由中的 4 条。
> 9. Item 7：`null` vs `Failure` 的选择依据？
> 10. Item 7：`get` / `getOrNull` / `getOrDefault` 的分工与作者的取舍建议？
> 11. Item 8：`null` 的三种可能含义？为什么 API 设计要让 null 的含义尽可能清晰？
> 12. Item 8：处理可空的 3 条总路线分别是什么？
> 13. Item 8：为什么 `return` / `throw` 可以放在 Elvis 右侧？（`Nothing` 是什么的子类型）
> 14. Item 8：防御式编程 vs 进攻式编程的定义、适用场景、代表工具？
> 15. Item 8：`!!` 的五条问题？`max()!!` 重构后 NPE 的原因？
> 16. Item 8：避免无意义可空性的 4 条方法？
> 17. Item 8：`lateinit` 的 3 个好处、代价、以及不支持 primitive 类型时的替代方案？
> 18. Item 9：哪些资源必须 `close`？手工 `try-finally` 的两个缺陷？
> 19. Item 9：`use` 与 `useLines` 的差异与各自适用场合？`useLines` 的 sequence 能用几次？
> 20. Item 10：单测 vs 「用户视角测试」的核心差异？单测检查哪三类用例？
> 21. Item 10：单测的 3 条优势、3 条劣势？
> 22. Item 10：至少应为哪 6 类代码写单测？
> 23. 通贯全章：第 1 章 Safety 的 Item 4-10，各自一句话规则能否复述出来？

## 相关笔记

- [[Kotlin]]
- [[协程]]
- [[序列]]
- [[委托属性]]
- [[智能转换]]
- [[类型推断]]
- [[空指针异常]]
- [[JVM]]
- [[数据结构/集合]]
- [[第2章 可读性 Readability(Item 11-18)]]
- [[契约]]
- [[防御式编程]]
- [[进攻式编程]]
- [[单元测试]]
- [[测试驱动开发]]
