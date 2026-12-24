---
title: "第2章 Kotlin 基础"
source: "Kotlin in Action (2nd Edition) (Good Converted) (Sebastian Aigner, Roman Elizarov etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf"
author: "Sebastian Aigner, Roman Elizarov"
book: "Kotlin in Action 2nd"
tags:
  - 编程语言
  - Kotlin
  - 复习笔记
date: 2026-10-03
type: review-note
pages: "54-95"
status: 精读完成
rating: 核心必复习
source_chars: 78505
---

# 第2章 Kotlin 基础

> [!info] 单章全览（p54-95）
> 本篇已把原先的上/下半篇合并为一篇：**前半篇 p54-74**，**后半篇 p75-95**。原有小节、代码块、Callout、页码标注与图表索引全部保留。


> [!abstract] 本篇主线（p54-74）
> 第 2 章讲**写出第一个能跑的 Kotlin 程序所需的基本构件**。本篇覆盖到 **2.3.2 末尾 + 2.3.3 开头**，主线是「**自下而上搭积木**」三层：
> 1. **2.1 基本元素：函数与变量（p54-64）** —— 函数声明语法、**表达式体 vs 块体**、[[类型推断]]、[[表达式与语句]] 的区别（**Kotlin 里 `if`/`when`/`try` 都是表达式，只有循环不是**）、`val` / `var`、[[字符串模板]]。
> 2. **2.2 用类与属性封装行为与数据（p64-70）** —— POJO → `class Person(val name: String)` 一行；[[属性]] 是一等语言特性（**彻底取代 field + getter/setter**）、自定义访问器、包名与目录结构**不必**一一对应。
> 3. **2.3 表达与处理选择：枚举与 `when`（p71-74）** —— `enum class`（含属性与方法，且**必须写分号**）、`when` 作为有返回值的表达式、**不需要 break**、可合并分支、可用 `import X.*` 后不带限定的常量名。
>
> **一句话记忆**：如果说第 1 章回答「为什么用 Kotlin」，那第 2 章回答「怎么用最低的语法成本写对」——**所有「显得啰嗦」的东西（分号、getter/setter、显式类型、运算符三元式）在 Kotlin 里都能省掉或合并**，而省掉的前提是**它们是表达式、可被编译器推断**。

> [!tip] 复习路线建议
> - **必背三个分数常量/反例**：① `2.1.2` 的 `max` 从块体 → 表达式体 → 再省返回类型的三步演进；② `2.1.5` 的 `val` 引用只读但**指向的对象可变**；③ `2.2.1` 的属性 **`is` 前缀的 getter/setter 命名例外**。
> - 本章出现**两个明确的跨章指针**，复习时要回头核对：**section 8.1**（数字类型）、**section 8.2.2**（可变与只读对象）。
> - 本篇包含本书**唯一强制写分号的地方**（枚举常量列表后要定义方法时），务必记住。

---

## 本篇结构概览

| 编号 | 小节标题 | 页码 | 一句话核心 |
|---|---|---|---|
| Ch.2 | Kotlin basics（章导言 + idiomatic Kotlin 插问） | p54 | 函数/变量/类/枚举/属性、控制结构、智能转换、异常 |
| 2.1 | Basic elements: Functions and variables | p54 | 每个 Kotlin 程序的基本构件 |
| 2.1.1 | Writing your first Kotlin program | p55 | `fun main()` 顶层、无参、`println`、省分号 |
| 2.1.2 | Declaring functions with parameters and return values | p55-57 | `fun max(a: Int, b: Int): Int`；`if` 是表达式；**表达式 vs 语句** |
| 2.1.3 | Making function definitions more concise: expression bodies | p57-59 | `= if (...)`；**仅表达式体可省返回类型** |
| 2.1.4 | Declaring variables to store data | p59-60 | 显式类型可写可省；延迟赋值必须写类型 |
| 2.1.5 | Marking a variable as read only or reassignable | p60-62 | `val` 只读引用；**引用只读 ≠ 对象不可变**；`var` 类型固定 |
| 2.1.6 | Easier string formatting: String templates | p62-64 | `$name` / `${expr}` / `\$` 转义；JVM 1.8 vs 9+ 的编译差异 |
| 2.2 | Encapsulating behavior and data: Classes and properties | p64 | POJO 一行写法；第 4 章深化 |
| 2.2.1 | Properties | p65-68 | 属性是**一等语言特性**；Java 侧看到的 getter/setter 命名规则 |
| 2.2.2 | Computing properties: Custom accessors | p67-68 | 自定义 `get()`；属性 vs 成员函数的取舍 |
| 2.2.3 | Kotlin source code layout: Directories and packages | p68-70 | 目录结构**不必**跟随包结构；星号导入 |
| 2.3 | Representing and handling choices: Enums and when | p71 | `when` 取代 `switch`；[[智能转换]] |
| 2.3.1 | Declaring enum classes and enum constants | p71-72 | `enum class`；`enum` 是**软关键字**；分号必需的场景 |
| 2.3.2 | Using the when expression to deal with enum classes | p72-74 | 有返回值、**无 break**、可合并分支、`import Color.*` |
| 2.3.3 | Capturing the subject of a when expression in a variable | p74 | 仅开篇；subject 可捕获为变量，作用域限于 `when` 体内 |

---

### 第 2 章 Kotlin 基础 Kotlin basics（p54）

> [!abstract] 本章导言
> 本章的目标是让你学会写出**第一个能工作的 Kotlin 程序**。

**本章覆盖（chapter covers，4 条）**：

| # | 条目 | 展开位置 |
|---|---|---|
| 1 | Declaring **functions, variables, classes, enums, and properties** | 2.1 / 2.2 / 2.3.1 / 2.2.1 |
| 2 | **Control structures** in Kotlin | 2.3（`when`），其余见后续章节 |
| 3 | **Smart casts** | 2.3 起（本节提到概念，详见 **section 2.3.6**） |
| 4 | **Throwing and handling exceptions** | `try/catch` 在 2.1.2 作为表达式示例出现 |

> [!note] 本章的知识边界（原文自述）
> - 你会遇到遍布 Kotlin 程序的**基本构建块**，如 **变量与函数**；也会熟悉用 **enums**、**类及其属性** 表示数据的不同方式。
> - 控制结构给你**条件逻辑与循环迭代**的工具；你还会学到**这些构造相比 Java 等其他语言有什么特别之处**。
> - 也会引入基本的类型机制，从 **smart cast** 的概念开始 —— 一个**把类型检查与类型转换合并成一个操作**的运算；你会看到它如何**在不牺牲安全性的前提下消除代码冗余**。
> - 还会**简要**谈异常处理与 Kotlin 背后的哲学。
> - 章末目标：把这些基本零件组合起来写自己的 Kotlin 代码，**即使它可能不是最 idiomatic 的**。

#### 什么是 idiomatic Kotlin？（p54）

> [!abstract] 高频概念的官方定义
> 讨论 Kotlin 代码时，**idiomatic Kotlin** 这个短语**反复出现**。原文建议搞清楚它的含义。

| 维度 | 原文定义 |
|---|---|
| 字面义 | **how a "native Kotlin speaker" writes code**——像「母語者」那样写代码，**在恰当处使用语言特性与语法糖** |
| 组成 | 由 **idioms** 构成：即**可辨识的结构**，用来**以「Kotlin 的方式」解决你要解决**的问题 |
| 风格标准 | 符合**社区普遍接受的编程风格**，并**遵循语言设计者的推荐（recommendations of the language designers）** |
| 习得方式 | Like any skill —— **需要时间与练习**；随着本书推进、检查示例代码、自己动手写，你会**逐渐形成直觉**，并获得**独立应用这些所学**的能力 |

> [!tip] 为什么把这段放在章首
> 因为它给后续所有「为什么要这样写」提供了评判标准：**当两种写法都能编译时，选社区公认、语言设计者推荐的那一版**。后文 2.1.5 的「默认用 `val`」、2.1.3 的「表达式体」都是具体的 idiomatic 建议。

---

#### 2.1 基本元素：函数与变量 Basic elements: Functions and variables（p54-55）

> [!abstract] 本节主线
> 本节介绍**每个 Kotlin 程序都由它们构成的基本元素：函数与变量**。三点目标：
> ① 写出你的**第一个 Kotlin 程序**；② 看到 Kotlin 如何让你**省略很多类型声明**；③ 学到它如何鼓励你**尽可能避免使用可变数据**，以及**为什么这是件好事**。

---

##### 2.1.1 编写第一个 Kotlin 程序："Hello, world!"（p55）

> [!abstract] 本节主线
> 从一个经典例子开始：打印 "Hello, world!" 的程序。在 Kotlin 里，**它只是一个函数**（figure 2.1）。

```kotlin
fun main() {
    println("Hello, world!")
}
```

> [!info] 建议复习原书图表：**第 55 页 - Figure 2.1 "Hello World!" in Kotlin**
> 核心结论：这最短的一段 Kotlin 程序**没有任何类壳（class wrapper）**——证明 Kotlin 的入口就是一个**顶层函数 `main`**；这是与 Java「必须有 `class` + `public static void main`」最直观的差异。

![[Pasted image 20261008075512.png]]

**从这个片段能观察到的语言特性（原文五点，逐条背）**：

| # | 观察 | 原文说明 |
|---|---|---|
| 1 | **`fun` 关键字**用于声明函数 | The `fun` keyword is used to declare a function.（原文还玩了个梗：Programming in Kotlin is lots of **fun**, indeed!） |
| 2 | 函数可以声明在**任何 Kotlin 文件的顶层** | **you don't need to put it in a class** → [[顶层函数]] |
| 3 | `main` 作为入口可以**在顶层、且不带额外参数** | 其他语言可能**要求你总是接受一个命令行参数数组**（other languages may require you to always accept an array of command-line parameters） |
| 4 | Kotlin 强调简洁 | 只需写 **`println`** 就能把文本显示到控制台；**Kotlin 标准库为标准 Java 库函数（如 `System.out.println`）提供了许多包装（wrappers），语法更简洁，`println` 就是其中一个** |
| 5 | 可以（**而且应该**）省略行尾分号 | You can (and **should**) omit the semicolon from the end of a line，就像许多其他现代语言一样 |

> [!tip] 语气提示
> 第 5 条是原文少见的强建议（should）。写 Kotlin 不要习惯性加分号——它是「可有可无的杂波」而不是语法要求（唯一例外见 2.3.1 的枚举）。

---

##### 2.1.2 声明带参数与返回值的函数 Declaring functions with parameters and return values（p55-57）

> [!abstract] 本节主线
> 第一个函数没有返回有意义的值；但**函数的目的常常是计算并返回某种结果**。例子：写一个简单的 `max` 函数，接收两个整数 `a` 与 `b`，返回较大者。

**函数声明语法拆解（Listing 2.x 对应原文代码块）**：

```kotlin
fun max(a: Int, b: Int): Int {
    return if (a > b) a else b
}
```

| 语法位置 | 写法 | 原文说明 |
|---|---|---|
| 起始 | **`fun` 关键字** + 函数名（`max`） | 声明以 `fun` 开头，后跟函数名 |
| 参数列表 | `(a: Int, b: Int)` | 在 Kotlin 里**先写参数名，再写类型，用冒号分隔**（与其他语言的顺序相反） |
| 返回类型 | `: Int` | 返回类型在**参数列表之后**，用**冒号**与参数列表分隔 |

> [!info] 建议复习原书图表：**第 56 页 - Figure 2.2（Kotlin 函数的基本结构）**
> 原文图注要点：Kotlin 函数由 `fun` 引入；**参数名与类型用冒号分隔**；返回类型写在参数列表结束之后。
> 核心结论：**「名字在前、类型在后」是 Kotlin 语法的统一约定**——参数如此，变量也如此（见 2.1.4）；这条一致性是快速阅读 Kotlin 代码的关键。

![[Pasted image 20261008075613.png]]

> [!note] 关键考点：`if` 是**带结果值的表达式**
> 在 Kotlin 里 **`if` 是一个 expression，它有结果值**。你可以把它想成**从两个分支之一返回值**。
> 因此它**类似于其他语言（如 Java）里的三元运算符**：同样的构造在 Java 里可能写成 **`(a > b) ? a : b`**。

**调用方式与入口（p56）**：

```kotlin
fun main() {
    println(max(1, 2))
    // 2
} 
```

> [!note] 调用规则
> 通过**函数名 + 括号里的实参**来调用函数。调用 Kotlin 函数的不同方式见 **section 3.2.1**。

###### main 函数的参数与返回类型（p56-57）

| 事实 | 原文说明 |
|---|---|
| 入口 | **every Kotlin program 的入口点就是它的 `main` 函数** |
| 两种签名 | ① **不带参数**；② **带一个字符串数组作为实参（`args: Array<String>`）** |
| 后者语义 | **数组中的每个元素对应传给应用的一个命令行参数** |
| 返回 | **无论如何，`main` 函数不返回任何值** |

###### 表达式与语句的区别 The difference between expressions and statements（p57）

> [!abstract] 核心定义（必背）
> - **表达式（expression）有值**，可以**作为另一个表达式的一部分**被使用。
> - **语句（statement）** 在它的**外层块里永远是顶层元素**，**没有自己的值**。

> [!note] 关键考点：Kotlin vs Java 的分界线
> **In Kotlin, most control structures, except the loops (`for`, `while`, and `do`/`while`), are expressions** —— 这是它区别于 Java 等语言的要点。
>
> | 控制结构 | 在 Kotlin 里是不是表达式 |
> |---|---|
> | `if` | ✅ 表达式 |
> | `when` | ✅ 表达式 |
> | `try` | ✅ 表达式 |
> | `for` / `while` / `do`-`while` | ❌ 不是（是语句） |

**前瞻性示例（原文给出的三段 sneak peek，代码原样保留）**：

```kotlin
val x = if (myBoolean) 3 else 5
val direction = when (inputString) {
    "u" -> UP
    "d" -> DOWN
    else -> UNKNOWN
}
val number = try {
    inputString.toInt()
} catch (nfe: NumberFormatException) {
    -1
}
```

> [!warning] 反直觉点：赋值**永远**是语句（Kotlin 刻意如此）
> Kotlin **强制赋值始终是 statement**——也就是说，**给变量赋值这个操作本身不返回值**。
> 这可以避免**比较（comparisons）与赋值（assignments）之间的混淆**；在那些把它们当表达式的语言里（**如 Java 或 C/C++**），这是常见的错误来源。因此下面这段**不是**合法 Kotlin 代码：
>
> ```kotlin
> val number: Int
> val alsoNumber = i = getNumber()
> // ERROR: Assignments are not expressions,
> // and only expressions are allowed in this context
> ```
>
> 把这一点和 C/C++/Java 里 `if (a = b)` 误写成 `if (a == b)` 的经典 bug 对照记忆，就能理解 Kotlin 的取舍。

---

##### 2.1.3 用表达式体让函数定义更简洁 Making function definitions more concise by using expression bodies（p57-59）

> [!abstract] 本节主线
> `max` 还可以更简洁：因为它的**函数体由单个表达式（`if (a > b) a else b`）构成**，可以把这个表达式当作**整个函数体**，去掉花括号与 `return`，**把它放在等号 `=` 后面**。

**三步演进（务必能默写出每一步）**：

| 版本 | 代码 | 特征 |
|---|---|---|
| ① 块体 | `fun max(a: Int, b: Int): Int { return if (a > b) a else b }` | **block body** |
| ② 表达式体 | `fun max(a: Int, b: Int): Int = if (a > b) a else b` | **expression body**，返回类型仍显式 |
| ③ 再省返回类型 | `fun max(a: Int, b: Int) = if (a > b) a else b` | 返回类型由编译器推断 |

```kotlin
fun max(a: Int, b: Int): Int = if (a > b) a else b
```

> [!note] 关键术语：block body vs expression body
> - **block body**：函数体写在**花括号**里。
> - **expression body**：函数**直接返回一个表达式**。
> 这一对术语全书反复出现，包括**属性 getter**（见 2.2.2）。

###### 在 IntelliJ IDEA 与 Android Studio 里来回转换（p58）

| IDE 动作 | 作用 |
|---|---|
| **Convert to Expression Body** | 块体 → 表达式体 |
| **Convert to Block Body** | 表达式体 → 块体 |
| 入口 | **光标放在函数上**，点**灯泡图标（lightbulb icon）**，或用快捷键 **Alt-Enter**（macOS 为 **Option-Return**） |

> [!note] 表达式体函数的两类适用场景（p58-59）
> 1. **函数恰好是一个 one-liner**：想给某个条件检查或常用操作一个**好记的名字**。
> 2. **函数只求值一个更复杂的表达式**，如 **`if`、`when`、或 `try`** —— 本章后面讲 `when` 构造时就会看到这类函数。

> [!warning] 易错点：省略返回类型**只对表达式体函数合法**
> 原文用设问方式引出痛点：函数是返回值但没有声明类型，看起来很怪 —— **Kotlin 是静态类型语言，难道不是要求每个表达式在编译期都有类型吗？**
> 答案是：**每个变量与每个表达式都有类型，每个函数都有返回类型**；但对于**表达式体函数**，**编译器可以分析作为函数体的表达式，并把它的类型当作函数返回类型**，即使没有显式指定。这种分析通常称为 **[[类型推断]] type inference**。
> **但：**
>
> | 函数体类型 | 能否省略返回类型 |
> |---|---|
> | **expression body** | ✅ 可以省略 |
> | **block body** 且返回值 | ❌ **必须显式指定返回类型并显式写 `return` 语句** |
>
> 原文的动机说明（务必记住这是**深思熟虑的选择，不是疏漏**）：**现实中的函数往往很长，且包含多个 return 语句；把返回类型与 return 语句显式写出来，能帮助你快速掌握「什么可能被返回」**。

###### 写库时请保留显式返回类型 Keep your return types explicit when writing a library（p59）

> [!tip] 面向库作者的建议
> 如果你在编写**别人依赖的库**，建议**不要**让**公共 API** 的函数使用推断返回类型。
> - 理由：**显式指定函数类型**，可以**避免意外的签名变化**，避免**在你库的使用者代码里引发错误**。
> - Kotlin 提供了相应工具：可以**自动检查你是否显式指定了返回类型的编译器选项**。这种 **explicit API mode** 详见 **section 4.1.3**。

---

##### 2.1.4 声明变量来存储数据 Declaring variables to store data（p59-60）

> [!abstract] 本节主线
> 变量声明以关键字 **`val` 或 `var`** 开头，**后跟变量名**。虽然很多时候可以省略类型（**依赖强大的类型推断，见 2.1.3**），但**你总可以把类型显式放在变量名之后**。

**示例：把最著名的问题与它的答案存进变量（代码原样保留）**：

```kotlin
val question: String =
    "The Ultimate Question of Life, the Universe, and Everything"
val answer: Int = 42
```

也可以省略类型声明，使例子更简洁：

```kotlin
val question =
    "The Ultimate Question of Life, the Universe, and Everything"
val answer = 42
```

> [!note] 推断机制
> 与表达式体函数一样：**如果不指定类型，编译器分析初始化表达式并把它的类型作为变量类型**。这里 initializer 是 `42`，类型为 `Int`，所以 `answer` 也是 `Int`。

```kotlin
val yearsToCompute = 7.5e6     ❶
❶ 7.5 × 10^6 = 7,500,000.0
```

> [!warning] 易错点：浮点常量 → `Double`
> 如果你使用**浮点常量**，变量的类型是 **`Double`**。
> 上例中 `7.5e6` = **7.5 × 10⁶ = 7,500,000.0**。
> **Number types 及其他基础类型在 section 8.1 更深入地讨论。**

> [!note] 延迟赋值必须显式写类型（p60）
> 如果你**不立即初始化**变量，而是**稍后再赋值**，**编译器无法推断它的类型**，此时**必须显式指定类型**：
>
> ```kotlin
> fun main() {
>     val answer: Int
>     answer = 42
> }
> ```

---

##### 2.1.5 把变量标记为只读或可重新赋值 Marking a variable as read only or reassignable（p60-62）

> [!abstract] 本节主线
> 为控制「变量何时能被赋新值」，Kotlin 提供两个关键字：

| 关键字 | 词源 | 语义 | Java 对应 |
|---|---|---|---|
| **`val`** | from **value** | 声明**只读引用（read-only reference）**：**只能被赋值一次**，初始化后**不能再赋不同的值** | **`final`** 修饰符 |
| **`var`** | from **variable** | 声明**可重新赋值的引用**：即使初始化之后，**也可以赋其他值** | 普通的、**非 final** 变量 |

> [!note] 关键实践建议（idiomatic）
> **By default, you should strive to declare all variables in Kotlin with the `val` keyword; change it to `var` only if necessary.**
> 理由：**使用只读引用、不可变对象、无副作用的函数**，让你得以享受**函数式编程风格带来的好处**（优点在 **section 1.2.3** 已简略提及，将在 **chapter 5** 回头讨论）。

> [!note] 关键考点：`val` 必须「恰好」初始化一次
> 一个 `val` 变量**在它所在块的执行过程中必须被恰好初始化一次（exactly once）**。
> 但**你可以根据条件用不同的值初始化它**，只要**编译器能确保只有其中一条初始化语句会被执行**。
>
> ```kotlin
> fun canPerformOperation(): Boolean {
>     return true
> }
>  
> fun main() {
>     val result: String
>     if (canPerformOperation()) {
>         result = "Success"
>     } else {
>         result = "Can't perform operation"
>     }
> }
> ```
>
> 因为编译器**足够聪明地知道两条潜在赋值中恰好有一条会被执行**，所以 `result` 仍可声明为 `val`（只读引用）。

> [!warning] 必考陷阱：`val` 引用只读 ≠ 对象不可变
> 即使 `val` 引用本身只读、**赋值后不能改变**，**它指向的对象仍然可能是可变的**。例如**向一个被只读引用引用的可变列表里添加元素，是完全 OK 的**：
>
> ```kotlin
> fun main() {
>     val languages = mutableListOf("Java")     ❶
>     languages.add("Kotlin")                   ❷
> }
> ❶ Declares a read-only reference
> ❷ Mutates the object pointed to by the reference by adding an element
> ```
>
> 记忆法：**`val` 管的是「引用指向谁」，不管理「被指向的那个对象内部长什么样」**。可变 / 只读**对象**的详细讨论在 **section 8.2.2**。

> [!warning] 易错点：`var` 能改值，但**类型固定**（p61-62）
> ```kotlin
> fun main() {
>     var answer = 42
>     answer = "no answer"     ❶
> }
> ❶ Error: type mismatch
> ```
> - 报错位置：**字符串字面量上**，因为它的类型（`String`）**不是期望的**（`Int`）。
> - 原因：**编译器只从 initializer 推断变量类型，确定类型时不会把后续赋值纳入考虑**。
> - 若确实要存不同类型的值，**必须手动转换或强制（convert or coerce）**；**数字转换见 section 8.1.4**。

---

##### 2.1.6 更简单的字符串格式化：字符串模板 Easier string formatting: String templates（p62-64）

> [!abstract] 本节主线
> 回到本节开头的 Hello World，加上一些 Kotlin 程序里常见的特性：**让程序按名字问候用户**。用户若通过标准输入提供了名字就用它，**没有输入就问候整个 Kotlin**。

**Listing 2.1 Using string templates（代码原样保留）**：

```kotlin
fun main() {
    val input = readln()
    val name = if (input.isNotBlank()) input else "Kotlin"
    println("Hello, $name!")        ❶
}
❶ Prints “Hello, Kotlin!” or “Hello, Bob!” if you enter “Bob” via stdin (e.g., your terminal)
```

| 步骤 | 代码 | 说明 |
|---|---|---|
| 读输入 | `readln()` | 从**标准输入流**读取输入；它和别的一样**在任何 Kotlin 文件里都可用** |
| 处理 | `val name = if (input.isNotBlank()) input else "Kotlin"` | 用 **`if` 表达式** 初始化变量：输入存在且非 blank → `input`；否则 `"Kotlin"` |
| 输出 | `println("Hello, $name!")` | 在传给 `println` 的**字符串字面量**里使用它 |

> [!note] 关键考点：`$` 前缀变量引用
> 像许多脚本语言一样，Kotlin 允许你在字符串字面量里**把 `$` 字符放在变量名前**来引用**局部变量**。
> - 它**等价于 Java 的字符串拼接 `"Hello, " + name + "!"`，但更紧凑且同样高效（just as efficient）**。
> - 而且**表达式是静态检查的**：如果你试图引用一个**不存在的变量**，**代码不会编译通过**。

> [!info] 编译期实现差异（原文 Note，p63）
> | 目标平台 | 编译结果 |
> |---|---|
> | **JVM 1.8** 目标 | 编译后的代码会**创建一个 `StringBuilder`**，并把常量部分与变量值 **append** 进去 |
> | **JVM 9 及以上** | 字符串拼接被编译成**更高效的动态调用 —— via `invokedynamic`** |

**要输出字面的 `$` 时用反斜杠转义（代码原样保留）**：

```kotlin
fun main() {
    println("\$x")     ❶
    // $x
}
❶ Doesn’t interpret x as a variable reference
```

> [!note] 关键考点：`${...}` 可以放任意表达式
> Kotlin 的字符串模板**不限于引用单个变量**。把表达式**包在花括号里**即可：
>
> ```kotlin
> fun main() {
>     val name = readln()
>     if (name.isNotBlank()) {
>         println("Hello, ${name.length}-letter person!")     ❶
>     }
>     // Blank input: (no output)
>     // "Seb" input: Hello, 3-letter person!
> }
> ❶ Uses the ${} syntax to insert the length property of the name variable to the greeting string
> ```
>
> 更进一步 —— 因为**你已经知道 `if` 是表达式**，可以把条件**直接写在字符串模板里**：

```kotlin
fun main() {
    val name = readln()
    println("Hello, ${if (name.isBlank()) "someone" else name}!")
    // Blank input: Hello, someone!
    // "Seb" input: Hello, Seb!
}
```

> [!warning] 易错点：模板里的表达式可以再包含双引号字符串
> 原文特意提醒：注意在字符串模板内部，**你仍然可以使用一个本身包含双引号字符串的表达式**！表达式求值时**返回 `someone` 或提供的 name**，并把它插入外层模板。
> （**strings 与它们的更多玩法见 section 3.5**。）

> [!tip] 本节收尾（承上启下）
> 到此处你已经掌握了写 Kotlin 程序的最基本构件：**函数与变量**。下一步（2.2）是**在层级上再升一级**，看**类**如何帮你以面向对象方式封装与组织相关数据 —— 而且这一次**会借助 Java-to-Kotlin converter** 来帮你上手新语言特性。

---

#### 2.2 封装行为与数据：类与属性 Encapsulating behavior and data: Classes and properties（p64）

> [!abstract] 本节主线
> 与其他面向对象语言一样，Kotlin 提供**类**这一抽象。这方面的概念你会很熟悉，**但你会发现许多常见任务用远比别的面向对象语言少的代码就能完成**。本节介绍声明类的基本语法，**更多细节在第 4 章**。

**先看一个只有一个属性 `name` 的 POJO（plain old Java object）—— Listing 2.2 Simple Java class Person（代码原样保留）**：

```java
/* Java */
public class Person {
    private final String name;
 
    public Person(String name) {
        this.name = name;
    }
 
    public String getName() {
        return name;
    }
}
```

> [!note] Java 版本的问题（原文批评）
> 在 Java 里这需要**相当冗长（quite lengthy）的代码**：
> - **构造器体完全是重复的**——它只是把同名参数赋给字段；
> - 按照约定，为了访问 `name` 字段，类还应提供 **getter 函数 `getName`**，而它也**只是返回字段内容**。
> **这种重复在 Java 里经常发生。** 而在 Kotlin 里，这段逻辑**不需要这么多样板**就能表达。

**用 converter 转换后的结果 —— Listing 2.3 Person class converted to Kotlin（代码原样保留）**：

```kotlin
class Person(val name: String)
```

| 对比维度 | Java 版本（Listing 2.2） | Kotlin 版本（Listing 2.3） |
|---|---|---|
| 行数 | 11 行 | **1 行** |
| 字段声明 | `private final String name;` | 合并进主构造器参数 `val name: String` |
| 构造器体 | 手写 `this.name = name;` | **无**（2.4 详述的 §4 章节会讲显式构造器） |
| getter | 手写 `getName()` | **自动生成** |
| `public` 修饰符 | 显式写 `public class` | **消失** |

> [!note] 关键考点：`public` 是 Kotlin 的默认可见性
> 注意在从 Java 转换到 Kotlin 的过程中，**`public` 修饰符消失了**。因为**在 Kotlin 里 `public` 是默认可见性，所以可以省略**。
> 另外，原文提到这类**只含数据不含代码的类**，其对应关系会与 **Java 14 及以上的 `records`** 做对比 —— **见第 4 章**。

---

##### 2.2.1 把数据与类关联并让它可访问：属性 Properties（p65-68）

> [!abstract] 本节主线
> **类的思想是把数据与操作这些数据的代码封装成一个单一实体**。
> - **Java 的做法**：数据存在 **fields（字段）**里，通常是 private；若要让类的使用者访问数据，就提供 **accessor methods：一个 getter，可能还有一个 setter**。setter 里还可以包含**校验传入值、发送变更通知**等额外逻辑。在 Java 里，**字段 + 其访问器**的组合常被称为 **property**，**很多框架大量使用这个概念**。
> - **Kotlin 的做法**：**properties are a first-class language feature that entirely replaces fields and accessor methods（属性是头等的语言特性，彻底取代字段与访问器方法）**。

> [!note] 关键考点：属性声明语法 = 变量声明语法
> 在类里声明属性，**和声明变量的方式一样：用 `val` 与 `var` 关键字**。
> - **`val` 属性 → 只读（read only）**
> - **`var` 属性 → 可变，可修改（mutable）**

**Listing 2.4 Declaring a mutable property in a class（代码原样保留）**：

```kotlin
class Person(
    val name: String,         ❶
    var isStudent: Boolean    ❷
)
❶ Read-only property—generates a field and a trivial getter
❷ Writable property—a field, getter, and setter
```

| 属性声明 | 生成的东西 |
|---|---|
| `val name: String` | **一个 field + 一个 trivial getter** |
| `var isStudent: Boolean` | **一个 field + getter + setter** |

> [!note] 默认访问器是 trivial 的；可替换为自定义实现（p66）
> 基本上，声明属性时你**同时声明了对应的访问器**；**默认情况下这些访问器的实现是 trivial 的**：创建一个 field 存值，getter 返回该 field 的值，setter 更新它。
> **但你也可以声明自定义的访问器**，用不同的逻辑来**计算或更新**属性值（详见 2.2.2）。

> [!note] 关键结论：这份精简声明背后与原始 Java 代码**底层实现相同**
> Listing 2.4 里 `Person` 的简洁声明，**隐藏了与原 Java 代码完全相同的底层实现**：它是一个**带 private 字段、在构造器中初始化、并通过对应 getter 访问的类**。
> 因此**无论这个类是用 Java 还是 Kotlin 声明的，你都可以同样地使用它 —— 使用方式看起来完全一致**。

**Listing 2.5 Using the Person class from Java（代码原样保留）**：

```java
public class Demo {
    public static void main(String[] args) {
        Person person = new Person("Bob", true);
        System.out.println(person.getName());
        // Bob
        System.out.println(person.isStudent());
        // true
        person.setStudent(false); // Graduation!
        System.out.println(person.isStudent());
        // false
    }
}
```

> [!warning] 必考细节：属性 → getter/setter 的**命名规则及其例外**
> - 一般规则：Kotlin 的 `name` 属性对 Java **暴露为一个叫 `getName` 的 getter 方法**。
> - **例外（exception）**：如果**属性名以 `is` 开头**，则
>   - getter **不再添加额外前缀** → `isStudent()`；
>   - setter 里 **`is` 被替换成 `set`** → `setStudent()`。
> - 结果：从 Java 里你可以调用 **`isStudent()` 与 `setStudent()`** 来访问 `isStudent` 属性。

**把 Listing 2.5 转成 Kotlin —— Listing 2.6 Using the Person class from Kotlin（代码原样保留）**：

```kotlin
fun main() {
    val person = Person("Bob", true)          ❶
    println(person.name)                      ❷
    // Bob
    println(person.isStudent) )               ❷
    // true
    person.isStudent = false // Graduation!   ❸
    println(person.isStudent)
    // false
}
❶ Call the constructor without the new keyword.
❷ You access the property directly, but the getter is invoked.
❸ You assign the property directly, but the setter is invoked.
```

> [!note] 关键考点：Kotlin 侧的「看起来直接访问」不是真的直接访问
> - **不再显式调用 getter，而是直接引用属性** —— **逻辑不变，但代码更简洁**。
> - setter 同理：Java 里用 `person.setStudent(false)` 表示毕业；Kotlin 里**直接用属性语法写 `person.isStudent = false`**。
> - 批注 ❷ 是标准答案口径：**You access the property directly, but the getter is invoked.**

> [!warning] 原文疑似排版笔误（照录并标注，不替它圆过去）
> Listing 2.6 第 5 行原文为 `println(person.isStudent) )` —— **多了一个右括号 `)`**。按 Kotlin 语法应为 `println(person.isStudent)`。这是原书代码清单的一处笔误。

> [!tip] 反向同样成立（原文 tip，p66-67）
> 对**定义在 Java 里的类**，你也可以**使用 Kotlin 的属性语法**：
> - Java 类里的 **getter → 可作为 `val` 属性**访问；
> - **getter + setter 成对 → 可作为 `var` 属性**访问。
>
> | Java 里定义的方法 | 对应的 Kotlin 属性名 |
> |---|---|
> | `getName` / `setName` | **`name`** |
> | `isStudent` / `setStudent` | **`isStudent`** |

> [!note] 幕后字段 backing field（p67）
> **大多数情况下，属性有一个对应的 backing field 简单存储属性值**（backing fields 的更多内容见 **section 4.2.4**）。
> **但如果这个值可以即时计算出来**（例如由其他属性派生），你就可以用**自定义 getter** 来表达（见下一小节）。

---

##### 2.2.2 计算属性而非存储其值：自定义访问器 Custom accessors（p67-68）

> [!abstract] 本节主线
> 常见场景：**某个属性是对象里其他属性的直接结果**。例子：`Rectangle` 存 `width` 与 `height`，可以提供 `isSquare` 属性，当二者相等时为 true。
> 因为它是属性，你可以**随时「on the go」检查、在访问时计算**，**不必把这份信息存成单独的字段**。做法是**提供一个自定义 getter，其实现在每次访问该属性时都重新计算矩形的「squareness」**。

```kotlin
class Rectangle(val height: Int, val width: Int) {
    val isSquare: Boolean
        get() {                     ❶
            return height == width
        }
}
❶ Property getter declaration
```

> [!note] 关键考点：getter 也可以用表达式体
> 注意**不必使用带花括号的完整语法**。就像其他函数一样，你可以**用在 2.1.3 学过的表达式体语法**定义 getter，写成：
>
> ```kotlin
> val isSquare get() = height == width
> ```
>
> 而且可以看到，**表达式体语法还允许你省略显式指定属性类型**，让编译器替你推断。

> [!note] 调用方视角不变
> **无论你选哪种语法，`isSquare` 这样的属性的调用方式都保持不变**：
>
> ```kotlin
> fun main() {
>     val rectangle = Rectangle(41, 43)
>     println(rectangle.isSquare)
>     // false
> }
> ```
>
> **如果需要从 Java 访问这个属性，你仍然像以前一样调用 `isSquare` 方法。**

> [!warning] 易错点：自定义 getter 属性 vs 成员函数，怎么选？
> 原文承认二者很相似：**实现与性能上没有任何区别（no difference in implementation or performance），区别只在可读性**。判别原则：
>
> | 你在描述的東西 | 应该写成 |
> |---|---|
> | 类的**特征 / characteristic（属性）** | **property**（声明为属性） |
> | 类的**行为 / behavior** | **member function（method）** |

> [!tip] 承上启下
> **第 4 章**会看到更多使用类、属性、成员函数的例子，以及**显式声明构造器的语法**。如果很急、又熟悉 Java 对应物，可以先用 **Java-to-Kotlin converter** 偷跑。

---

##### 2.2.3 Kotlin 源码布局：目录与包 Kotlin source code layout: Directories and packages（p68-70）

> [!abstract] 本节主线
> 随着程序复杂度上升（函数、类及其他语言构造越来越多），你**不可避免地要思考如何组织源码**，让项目保持**可维护与可导航**。

**包（packages）机制**：

| 规则 | 原文说明 |
|---|---|
| 组织单位 | Kotlin 用 **packages** 来组织类（**与你熟悉的 Java 类似**） |
| `package` 语句 | 每个 Kotlin 文件**开头可以有一条 package 声明**；**文件里定义的所有声明（类、函数、属性）都会被放进那个包** |

**Listing 2.7 Putting a class and a function declaration in a package（代码原样保留）**：

```kotlin
package geometry.shapes      ❶
 
class Rectangle(val height: Int, val width: Int) {
    val isSquare: Boolean
        get() = height == width
}
 
fun createUnitSquare(): Rectangle {
    return Rectangle(1, 1)
}
❶ Package declaration
```

> [!note] 导入规则（Listing 2.8）
> - **同一个包**里其他文件定义的声明 → **可以直接使用**；
> - **不同包** → 需要 **`import`**，写在**文件开头、紧挨 `package` 指令下面**。
> - Kotlin **不区分导入类还是函数**，允许用同一个 `import` 关键字导入**任何类型的声明**。

**Listing 2.8 Importing the function from another package（代码原样保留）**：

```kotlin
package geometry.example
 
import geometry.shapes.Rectangle          ❶
import geometry.shapes.createUnitSquare   ❷
 
fun main() {
    println(Rectangle(3, 4).isSquare)
    // false
    println(createUnitSquare().isSquare)
    // true
}
❶ Imports the Rectangle class by name
❷ Imports the createUnitSquare function by name
```

> [!note] 星号导入（wildcard import）
> 你也可以在包名后写 `.\*`，**导入某个包里定义的所有声明**。
> 注意这种 **star import（wildcard import）** 会让**包里的一切都可见 —— 不只是类，还包括顶层函数与属性**。在 Listing 2.8 里，**写成 `import geometry.shapes.*` 代替显式导入，代码同样能正确编译**。

> [!info] 建议复习原书图表：**第 70 页 - Figure 2.3 / Figure 2.4（Java vs Kotlin 的目录布局）**
> | 图 | 原文图注 | 核心结论 |
> |---|---|---|
> | **Figure 2.3** | In Java, **the directory hierarchy duplicates the package hierarchy**. | Java 里**目录层级必须复制包层级**：每个类一个同名文件，存在同名目录里 |
> | **Figure 2.4** | **Your package hierarchy doesn't need to follow the directory hierarchy**. | Kotlin 里**不受此约束**：可把多个类放同一文件、文件名任意；例如把 `geometry.shapes` 全部内容放进 `shapes.kt`，放在 `geometry` 文件夹下而**不必**另建 `shapes` 文件夹 |

![[Pasted image 20261009075102.png]]

![[Pasted image 20261009075125.png]]

> [!note] 关键结论：约束放开，但建议仍按 Java 布局
> - **Kotlin 不强加任何磁盘上源码布局的限制** —— 你可以用任意目录结构组织文件。
> - **但在大多数情况下，仍然建议按包结构组织目录、遵循 Java 的目录布局**。
> - **尤其在 Kotlin 与 Java 混合的项目里**必须坚持这种结构 —— 这样允许你**渐进地迁移代码而不引入意外**。
> - 但**不要犹豫把多个类拉进同一个文件**，**尤其当这些类很小的时候**（而**在 Kotlin 里它们常常很小**）。

---

#### 2.3 表达与处理选择：枚举与 when Representing and handling choices: Enums and when（p71）

> [!abstract] 本节主线
> 本节看**在 Kotlin 里声明枚举的例子**，并讨论 **`when` 构造** —— 后者可以被认为是 **Java 里 `switch` 构造的更强大、更常用的替代品**。此外还会讨论 **smart casts**（**把类型检查与类型转换合并**的概念）。

---

##### 2.3.1 声明枚举类与枚举常量 Declaring enum classes and enum constants（p71-72）

> [!abstract] 本节主线
> 本节用「给本书加点颜色」的例子：一个**颜色常量的 enum**。

**Listing 2.9 Declaring a simple enum class（代码原样保留）**：

```kotlin
package ch02.colors
 
enum class Color {
    RED, ORANGE, YELLOW, GREEN, BLUE, INDIGO, VIOLET
}
```

> [!note] 关键考点：这是 Kotlin 罕见地「比 Java 多按键」的地方
> 这是一个**罕见情形：Kotlin 声明用的关键字比 Java 多** —— **`enum class`** 对 Java 里单纯的 **`enum`**。

###### enum 是软关键字 enum is a soft keyword（p71）

| 类型 | 说明 | 例子 |
|---|---|---|
| **soft keyword（软关键字）** —— **`enum`** | 只有在**位于 `class` 之前**时才有特殊含义；**在其他地方可以当作普通名字**用（例如**函数名、变量名或参数名**） | 可以有 `val enum = 1` 这样的名字 |
| **hard keyword（硬关键字）** —— **`class`** | **不能用作标识符**；必须换个写法，比如 **`clazz`** 或 **`aClass`** | 不能写 `val class = 1` |

**为枚举常量加上属性与方法 —— Listing 2.10 Declaring an enum class with properties（代码原样保留；注意代码跨页）**：

```kotlin
package ch02.colors
 
enum class Color(
    val r: Int,                                     ❶
    val g: Int,                                     ❶
    val b: Int                                      ❶
) {
    RED(255, 0, 0),                                 ❷
    ORANGE(255, 165, 0),
    YELLOW(255, 255, 0),
    GREEN(0, 255, 0),
    BLUE(0, 0, 255),
    INDIGO(75, 0, 130),
    VIOLET(238, 130, 238);                          ❸
    val rgb = (r * 256 + g) * 256 + b               ❹
    fun printColor() = println("$this is $rgb")     ❺
}
 
fun main() {
    println(Color.BLUE.rgb)
    // 255
    Color.GREEN.printColor()
    // GREEN is 65280
}
❶ Declares properties of enum constants
❷ Specifies property values when each constant is created
❸ The semicolon here is required.
❹ Defines a property on the enum class
❺ Defines a method on the enum class
```

| 批注 | 含义 |
|---|---|
| ❶ | 声明**枚举常量的属性**（`r`/`g`/`b`）—— **枚举常量使用与普通类相同的构造器与属性声明语法** |
| ❷ | **在创建每个常量时指定属性值** |
| ❸ | **这里的分号是必需的** |
| ❹ | 在**枚举类**上定义属性（`rgb`：由分量组合出的数值颜色值） |
| ❺ | 在**枚举类**上定义方法（`printColor`） |

> [!warning] 必考点：Kotlin 语法里**唯一强制写分号**的地方
> 注意这个例子展示了 **Kotlin 语法中唯一要求你使用分号的地方**：**如果你在 enum 类里定义了任何方法，分号用于把「枚举常量列表」与「方法定义」分隔开**。
> 记忆法：**「有方法才必须有分号」—— 只用常量列表（Listing 2.9）时不需要。**

> [!note] 关键考点：`rgb` 的计算公式
> **`val rgb = (r * 256 + g) * 256 + b`**
> 即按 256 进制把 RGB 三原色分量打包成一个整数。验证两个例子：
>
> | 常量 | `(r, g, b)` | 计算 | 结果 |
> |---|---|---|---|
> | **BLUE** | (0, 0, 255) | `(0*256+0)*256+255` | **255**（原文 main 的输出） |
> | **GREEN** | (0, 255, 0) | `(0*256+255)*256+0` | **65280**（原文 `GREEN is 65280`） |

---

##### 2.3.2 用 when 表达式处理枚举类（p72-74）

> [!abstract] 本节主线
> 问题背景（原文很有画面感）：还记得孩子们用来**记住彩虹颜色**的那些助记短语吗？书里给的一条是：**Richard Of York Gave Battle In Vain!**
> 假设你需要一个函数，为每种颜色给出它的**助记词**（**并且你不想把这些信息存在 enum 里**）。在 Java 里你可以用 **switch 语句，或自 Java 13 起的 switch 表达式**；**Kotlin 里对应的构造是 `when`**。

> [!note] 关键考点：像 `if` 一样，`when` 也是**有返回值的表达式**
> 因此你可以**写一个带表达式体的函数，直接返回 `when` 表达式**。本章开头讲函数时**承诺过的「多行函数 + 表达式体」示例**，就在下面这份清单里。

**Listing 2.11 Using when for choosing the right enum value（代码原样保留）**：

```kotlin
fun getMnemonic(color: Color) =      ❶
    when (color) {                   ❷
        Color.RED -> "Richard"
        Color.ORANGE -> "Of"
        Color.YELLOW -> "York"
        Color.GREEN -> "Gave"
        Color.BLUE -> "Battle"
        Color.INDIGO -> "In"
        Color.VIOLET -> "Vain"
    }
 
fun main() {
    println(getMnemonic(Color.BLUE))
    // Battle
}
❶ Returns a when expression directly
❷ Returns the corresponding string if the color equals the enum constant
```

> [!warning] 易错点：`when` 的分支**不需要 `break`**
> 原文解释：代码**找到与传入 color 值对应的分支**；注意**你不需要为每个分支写 `break` 语句**。
> **（在 Java 里，switch 语句里漏掉 break 常常是 bug 的成因。）** 如果匹配成功，**只有对应的分支会被执行**。

> [!note] 关键考点：多个值可以合并到同一分支，用逗号分隔
> 于是你可以按**颜色的「暖度」**把枚举常量在 `when` 表达式里相应分组。

**Listing 2.12 Combining options in one when branch（代码原样保留；注意代码跨页）**：

```kotlin
fun measureColor() = Color.ORANGE
// as a stand-in for more complex measurement logic
 
fun getWarmthFromSensor(): String {
    val color = measureColor()
    return when(color) {
        Color.RED, Color.ORANGE, Color.YELLOW -> "warm (red = ${color.r})"
        Color.GREEN -> "neutral (green = ${color.g})"
        Color.BLUE, Color.INDIGO, Color.VIOLET -> "cold (blue = ${color.b})"
    }
}
 
fun main() {
    println(getWarmthFromSensor())
    // warm (red = 255)
}
```

| 分支 | 常量 | 输出模板 |
|---|---|---|
| 暖 | `Color.RED, Color.ORANGE, Color.YELLOW` | `"warm (red = ${color.r})"` |
| 中性 | `Color.GREEN` | `"neutral (green = ${color.g})"` |
| 冷 | `Color.BLUE, Color.INDIGO, Color.VIOLET` | `"cold (blue = ${color.b})"` |

> [!tip] 验证一次输出
> `measureColor()` 返回 **`Color.ORANGE`**（原文注明这是**更复杂测量逻辑的替身 stand-in**）→ 走暖分支 → `${color.r}` 是 ORANGE 的 `r = 255` → 打印 **`warm (red = 255)`**。

**Listing 2.13 Importing enum constants to access them without a qualifier（代码原样保留）**：

```kotlin
import ch02.colors.Color.*                   ❶
 
fun measureColor() = ORANGE
 
fun getWarmthFromSensor(): String {
    val color = measureColor()
    return when (color) {
        RED, ORANGE, YELLOW ->               ❷
            "warm (red = ${color.r})"
        GREEN ->                             ❷
            "neutral (green = ${color.g})"
        BLUE, INDIGO, VIOLET -> 2((CO14-4))  ❷
            "cold (blue = ${color.b})"
    }
}
❶ Explicitly imports enum constants to use them by name
❷ Uses imported constants by name
```

> [!note] 关键考点：枚举常量可以星号导入后不带限定地使用
> 前面几个例子使用**枚举常量的全名**（每次引用都带上 `Color` 枚举类名）。**通过导入常量值**，可以简化代码、**省掉重复**：
> - `import ch02.colors.Color.*` —— **显式导入枚举常量以便按名字使用**；
> - 之后分支里可直接写 **`RED, ORANGE, YELLOW ->`**。

> [!warning] 语料 OCR 异常标注（如实标注，不脑补）
> Listing 2.13 冷色分支中出现了无法识别的乱码标记 **`2((CO14-4))`**（原文作 `BLUE, INDIGO, VIOLET -> 2((CO14-4))`）。
> 该 token **显然不是合法 Kotlin 代码**，判定为 **PDF 抽取/排版标注残留**。对照 Listing 2.12 的同名分支，此处应只有 `"cold (blue = ${color.b})"` 这一结果表达式；**但语料未给出可确认内容，故此处不予补写**。

---

##### 2.3.3 把 when 表达式的主体捕获到变量里（p74）

> [!abstract] 本节仅开篇（前半篇到此为止）
> 在前面的例子里，**`when` 表达式的 subject 是 `color` 变量**，它是通过调用 `measureColor()` 函数得到的。
> 为了避免**用多余的变量（如这里的 `color`）把周边代码搞乱**，`when` 表达式**也可以把它的 subject 捕获到一个变量里**。
> 此时，**被捕获变量的作用域被限制在 `when` 表达式体内**，同时**在 `when` 的各个分支里依然可以访问它的属性**。

> [!warning] 本篇边界说明（如实标注）
> 前半篇（p54-74）在 **2.3.3 的这一段导语处结束**，**未包含 `when` subject 捕获的代码清单、2.3.4 之后的迭代循环、`in` 检查、以及 **section 2.3.6 的 [[智能转换]] 详解** 等内容。这些内容属于后续片段，请接续后半篇。

---

## 本篇小结（速查）

| 主题 | 结论（合上书要能复述） |
|---|---|
| 入口 | 顶层 `fun main()`，**不带参数或 `args: Array<String>`**，**不返回值** |
| 函数语法 | `fun` + 名 + `(名: 类型)` + `: 返回类型`；**名字在前、类型在后** |
| 表达式体 | `= expr`；**只有表达式体可省返回类型**；块体返回值必须显式写类型与 `return` |
| 表达式 vs 语句 | `if`/`when`/`try` 是表达式；**循环不是**；**赋值永远是语句** |
| 变量 | `val` 只读引用（`final` 类比）/ `var` 可重赋值；**默认优先 `val`** |
| 陷阱 | `val` 指向的对象**仍可变**；`var` 的**类型由 initializer 固定** |
| 字符串模板 | `$name` / `${expr}` / `\$` 转义；**静态检查**；JVM 1.8 用 `StringBuilder`，JVM 9+ 用 `invokedynamic` |
| 类与属性 | POJO → 一行；属性取代 field+accessor；**`is` 前缀属性的 getter/setter 例外**；可从 Java 侧照常调用 |
| 自定义访问器 | `get() { ... }` 或 `get() = ...`；**与成员函数实现/性能相同，只差可读性** |
| 包与目录 | Kotlin **不要求**目录层级跟随包层级；混合 Java 项目建议仍按 Java 布局 |
| 枚举 | `enum class`；**`enum` 是软关键字**，**`class` 是硬关键字**；**有方法时常量列表后必须写分号** |
| `when` | 是表达式、有返回值、**不需要 break**、逗号可合并分支、`import Color.*` 后可免限定名 |

---

---


> [!abstract] 本段主线（p75-95）
> 这一段是《Kotlin in Action 2nd》第 2 章的后半：**从「怎么表达选择」走到「怎么表达重复」，最后落到「怎么表达失败」**。
> 1. **2.3 枚举 + `when`** —— `when` 不是 switch 的语法糖，而是**可以带任意对象做分支条件、可以没有参数、可以做类型检查**的表达式；只要它的结果被当成返回值使用，编译器就强制它**穷尽（exhaustive）**；
> 2. **智能转换 [[智能转换]]** —— `is` 检查通过后编译器自动把变量变成该类型，省掉显式 `as` 强转；代价是「被检查的东西必须不会再变」（`val` 且无自定义访问器）；
> 3. **2.4 迭代** —— 没有 C 风格 `for(int i=0;i<n;i++)`，用**区间 [[区间]] / 数列（progression）**顶替；`for` 覆盖集合、[[Map 遍历]]、区间；`in` 既驱动迭代也做成员判定（底层是 `contains` 约定）；
> 4. **2.5 异常** —— Kotlin 的 `throw` 是**表达式**，`try/catch/finally` 也是**表达式**，可以直接赋值；并且**没有 checked exception**，不强迫你写 `throws`。
>
> **一句话记忆**：Kotlin 里几乎所有控制结构（`if`/`when`/`try`/`throw`）都是**有值的表达式**，而这个"值"要成立，就必须**穷尽所有分支**。

> [!tip] 复习路线建议
> - 先把「**什么时候编译器会强迫我写 `else`**」这件事想清楚（答案：`when`/`if` 的结果被使用 + 编译器推不出 **[[穷尽性]]**），后面第 3 章的 [[密封类]] 和 `when` 配合还会再考一次。
> - 代码块里的 `❶❷❸` 是原书序号标记，复习时按序号对回去看注释。
> - 本段语料**从 p75 的中段开始**（第 2.3.3 节最后一个 Listing 2.14），2.3.1-2.3.2 属于前半篇范围。

## 后半篇结构概览（p75-95）
| 小节 | 标题 | 页码 | 核心问题 |
|---|---|---|---|
| 2.3.3 | 把 `when` 的主体捕获到变量（语料自本节中段开始） | p75 | `when (val x = ...)` 的作用域有多大？ |
| 2.3.4 | `when` 使用任意对象做分支条件 | p75 | 为什么 `setOf(a,b)` 能当分支条件？ |
| 2.3.5 | 不带参数的 `when` | p76 | 无参 `when` 换来了什么、牺牲了什么？ |
| 2.3.6 | 智能转换：类型检查与转换合二为一 | p77 | 什么时候 `is` 之后还需要 `as`？ |
| 2.3.7 | 重构：用 `when` 取代 `if` 级联 | p81 | 三元的替代品是什么？ |
| 2.3.8 | 用代码块作为 `if` / `when` 的分支 | p82 | 块里的最后一个表达式为什么能当结果？ |
| 2.4 | 迭代：`while` 与 `for` 循环 | p83 | Kotlin 为什么没有 C 风格 for？ |
| 2.4.1 | 条件为真时重复执行：`while` | p83 | 嵌套循环如何 `break`/`continue` 到外层？ |
| 2.4.2 | 迭代数字：区间与数列 | p85 | `1..10` 是闭区间还是半开？ |
| 2.4.3 | 迭代 map | p87（待展开） | map 的 key/value 怎么解构进 `for`？ |
| 2.4.4 | 用 `in` 检查集合与区间成员 | p89（待展开） | `in` 背后调用了什么？ |
| 2.5 | 在 Kotlin 中抛出与捕获异常 | p91（待展开） | Kotlin 有没有 checked exception？ |
| 2.5.1 | 用 `try`、`catch`、`finally` 处理与恢复错误 | p92（待展开） | `finally` 会不会影响返回值？ |
| 2.5.2 | 把 `try` 当表达式用 | p94（待展开） | `try` 的返回值如何受异常分支影响？ |

---

### 2.3 表达和处理选择：枚举与 `when`（承接上文，p75）

> [!note] 关键结论
> 这一节的 `Color` [[枚举类]] 在上半段定义过了，本段沿用：`RED, ORANGE, YELLOW, GREEN, BLUE, INDIGO, VIOLET`，其中 `RED/ORANGE/YELLOW` 属于 warm，有 `r` 属性；`GREEN` 有 `g`；`BLUE/INDIGO/VIOLET` 有 `b`。复习时**先在纸上默一遍这个枚举**，否则后面所有例子都看不懂。

##### 2.3.3 把 `when` 的主体捕获到变量（p75）

> [!warning] 语料起点说明
> 本段语料**不是**从 2.3.3 的节标题开始，而是从该节的最后一个代码清单（Listing 2.14）切入的，因此 2.3.3 的节标题文字未出现在语料中，此处不补写标题原文。

原书 Listing 2.14 演示的是「把 `when` 的 subject（主体表达式）绑到一个变量上」：

```kotlin
Listing 2.14 Assigning the subject of a when to a variable
import ch02.colors.Color.*                                   ❶
 
fun measureColor() = ORANGE
 
fun getWarmthFromSensor() =
    when (val color = measureColor()) {                      ❷
        RED, ORANGE, YELLOW -> "warm (red = ${color.r})"     ❸
        GREEN -> "neutral (green = ${color.g})"
        BLUE, INDIGO, VIOLET -> "cold (blue = ${color.b}"
    }
❶ Imports the constants (RED, ORANGE, etc.)
❷ Captures the subject of the when expression in a variable called color, whose scope is restricted to the when body
❸ We can access the properties of the captured variable.
```

逐条拆开：

| 序号 | 写法 | 要点 |
|---|---|---|
| ❶ | `import ch02.colors.Color.*` | 一次性导入枚举的全部常量，这样分支里才能直接写裸名 `RED` 而不是 `Color.RED` |
| ❷ | `when (val color = measureColor())` | `measureColor()` 只调用一次，结果绑到 `color`，**作用域严格限制在 `when` 的花括号内**，外面访问不到 |
| ❸ | `${color.r}` | 捕获到的变量带着**完整的静态类型**（这里是 `Color`），所以能直接点出 `r`/`g`/`b` 属性 |

> [!note] 核心考点：为什么要捕获 subject？
> 不捕获的话，你要么在分支里重新调用一次 `measureColor()`（多一次调用、还可能拿到不同的值），要么在 `when` 外面先声明一个变量（作用域泄漏到外面）。捕获写法同时解决这两个问题：**调用一次 + 作用域最小**。

> [!warning] 易错点：原文此处疑似 OCR 丢字
> Listing 2.14 最后一个分支写作 `BLUE, INDIGO, VIOLET -> "cold (blue = ${color.b}"`，**字符串插值 `${color.b` 缺少右花括号 `}`**（对比前两行 `${color.r}` / `${color.g}`）。按 Kotlin 语法这里必须是 `${color.b}`，判断为原书排版/OCR 丢字，照此标注，不替原文改写代码块。

> [!warning] 核心考点：穷尽性（exhaustiveness）
> 原文明确：**只要 `when` 被当作表达式使用**（结果用于赋值或作为返回值），编译器就强制它**穷尽**——所有可能路径都必须返回一个值。
> 上面这个例子因为覆盖了 `Color` 的全部常量，所以天然穷尽，**不需要 `else`**；
> 而一旦编译器无法推导出"所有分支都被覆盖"，它就**强迫你补一个默认分支 `else`**。下一个 2.3.4 就是这种情形。
>
> 反过来说：**如果 `when` 只当作语句**（结果没人用），就不要求穷尽——这也是很多新手困惑「为什么我这个 `when` 不报错」的原因。

> [!tip] 记忆钩子
> 后续例子会**省略 `import` 语句**直接使用短枚举名（原书原话：_"In future examples, we'll use the short enum names but omit the explicit imports for simplicity."_）。

##### 2.3.4 `when` 使用任意对象做分支条件（p75）

`when` 的分支条件**不限于常量、不限于枚举**，可以是**任意对象**——匹配方式是拿 `when` 的实参和分支条件做**相等性（`equals`）检查**。

```kotlin
Listing 2.15 Using different objects in when branches
fun mix(c1: Color, c2: Color) =
        when (setOf(c1, c2)) {                        ❶
            setOf(RED, YELLOW) -> ORANGE              ❷
            setOf(YELLOW, BLUE) -> GREEN
            setOf(BLUE, VIOLET) -> INDIGO
            else -> throw Exception("Dirty color")    ❸
        }
```

```kotlin
 
fun main() {
    println(mix(BLUE, YELLOW))
    // GREEN
}
❶ An argument of the when expression can be any object. It's checked for equality with the branch conditions.
❷ Enumerates pairs of colors that can be mixed
❸ Executed if none of the other branches were matched
```

机制拆解（这是本节最该记住的一段推理）：

| 步骤 | 内容 |
|---|---|
| 1 | 标准库函数 `setOf(...)` 创建一个 [[集合]]（`Set`） |
| 2 | `Set` 是**无序**集合：**只要包含相同元素，两个 set 就相等**（顺序无所谓） |
| 3 | 因此 `setOf(c1, c2) == setOf(RED, YELLOW)` 等价于「`c1` 是 RED 且 `c2` 是 YELLOW，**或者反过来**」——正好覆盖 `(RED,YELLOW)` 两种排列 |
| 4 | `when` 拿实参**按分支书写顺序**逐个比较，命中第一个相等的分支即停止 |
| 5 | 全都没命中 → 求值 `else` 分支 |

> [!note] 核心考点：为什么这里必须有 `else`
> 编译器**无法推导**「所有可能的颜色组合集都被覆盖了」（它不知道 `Color` 只有 7 个值组合后一定能命中），而 `when` 的结果被用作 `mix` 的返回值 → **必须给默认分支**才能保证穷尽。
> 这就是 2.3.3 那条规则的具体落地：**穷尽性不是"你觉得覆盖了"就算，是"编译器能证明"才算**。

> [!tip] 写法评价
> 用一个 `Set` 表达"无序的一对"，是非常 Kotlin 的味道：**把对称关系用无序集合表达，省掉 `(a==RED && b==YELLOW) || (a==YELLOW && b==RED)` 这种穷举**。代价见下一节。

##### 2.3.5 不带参数的 `when`（p76）

Listing 2.15 虽然好看，但有**性能瑕疵**：每次调用 `mix` 都会创建若干 `Set` 实例，而这些对象唯一的用途就是做一次"两对颜色是否相等"的比较，用完立刻等待 GC 回收。被调用不频繁时无所谓，但**高频调用**就值得改写。

```kotlin
Listing 2.16 Using when without an argument
fun mixOptimized(c1: Color, c2: Color) =
    when {                                       ❶
```

```kotlin
        (c1 == RED && c2 == YELLOW) ||
        (c1 == YELLOW && c2 == RED) ->
            ORANGE
 
        (c1 == YELLOW && c2 == BLUE) ||
        (c1 == BLUE && c2 == YELLOW) ->
            GREEN
 
        (c1 == BLUE && c2 == VIOLET) ||
        (c1 == VIOLET && c2 == BLUE) ->
            INDIGO
 
        else -> throw Exception("Dirty color")   ❷
    }
 
fun main() {
    println(mixOptimized(BLUE, YELLOW))
    // GREEN
}
❶ No argument for when
❷ Used as an expression, the when statement needs to be exhaustive.
```

两个版本的取舍：

| 维度 | `mix`（2.3.4，用 `setOf`） | `mixOptimized`（2.3.5，无参 `when`） |
|---|---|---|
| 分支条件形态 | 任意对象，按 `equals` 匹配 | **任意布尔表达式**（`Boolean`） |
| 是否有 `when` 实参 | 有（`setOf(c1,c2)`） | **无**（`when { ... }`） |
| 每次调用的对象分配 | 若干临时 `Set` 实例 | **零额外对象** |
| 可读性 | 高（列表式的配对，一目了然） | 低（要手写两种排列的 `||`） |
| `else` 是否必须 | 是 | 是（原文批注写明：作为表达式使用必须穷尽） |

> [!note] 核心考点：无参 `when` 的本质
> 没有实参时，每个分支条件退化为一个**布尔表达式**，谁先为真就走谁——它等价于一个"更好读的 `if - else if` 链"，但因为是表达式所以能直接作为函数体返回。
> 下一节 2.4.2 的 Fizz-Buzz 例子会再次用到这个形态（`when { i % 15 == 0 -> ... }`）。

> [!warning] 反直觉：可读性 vs 性能的显式权衡
> 原书直接承认：_"The code is less readable, but that's the price you often have to pay to achieve better performance."_
> **不要把它当成通用最佳实践**：只有确认这里是热点路径才做这种降级改写。

##### 2.3.6 智能转换：把类型检查和类型转换合二为一（p77）

示例场景：求值一个**只含加法**的算术表达式树，例如 `(1 + 2) + 4`。

建模方式（传统做法是树形结构）：每个节点要么是 `Sum`（求和操作），要么是 `Num`（数字）。`Num` 永远是**叶子节点**；`Sum` 节点有**两个孩子**，分别是加法的左右操作数。

```kotlin
Listing 2.17 Expression class hierarchy
interface Expr
class Num(val value: Int) : Expr                     ❶
class Sum(val left: Expr, val right: Expr) : Expr    ❷
❶ A simple class with one property, value, implementing the Expr interface
❷ The argument of a Sum operation can be any Expr: either Num or another Sum.
```

要点：

- `Expr` 接口**不声明任何方法**，只是个**标记接口（marker interface）**，用来给不同的表达式种类提供公共类型；
- 用冒号 `:` 后跟接口名表示实现某个接口（接口细节见 **section 4.1.1**）；
- `Sum` 的两个参数是 `Expr` 类型，所以**可以是 `Num`，也可以是另一个 `Sum`**——这就是树的递归结构。

> [!note] 嵌套表示
> 表达式 `(1 + 2) + 4` 在内存中的结构是：`Sum(Sum(Num(1), Num(2)), Num(4))`。这张 class 图和树形表示就是原书的两张图。

> [!info] 建议复习原书图表：第 78 页 - 图 2.5
> 核心结论：`Num` 和 `Sum` 共同实现标记接口 `Expr`，而 `Sum` 又**关联**到 `left`/`right` 两个操作数，它们的类型**再次是 `Expr`** —— 这条自引用正是「表达式可以任意嵌套」的类型学来源。

> [!info] 建议复习原书图表：第 79 页 - 图 2.6
> 核心结论：该图给出 `Sum(Sum(Num(1), Num(2)), Num(4))` 的树形展开，说明求值函数的输入是一棵**二叉树**，因此算法必然是**递归**的（不是迭代）。

求值两条规则：

1. 如果表达式是数字 → 直接返回它的值；
2. 如果是求和 → **递归求值**左右两个子表达式，返回二者之和。

先写一个"像 Java 风格"的版本，再重构成地道的 Kotlin：

```kotlin
Listing 2.18 Evaluating expressions with an if cascade
```

```kotlin
fun eval(e: Expr): Int {
    if (e is Num) {
        val n = e as Num                         ❶
        return n.value
    }
    if (e is Sum) {
        return eval(e.right) + eval(e.left)      ❷
    }
    throw IllegalArgumentException("Unknown expression")
}
 
fun main() {
    println(eval(Sum(Sum(Num(1), Num(2)), Num(4))))
    // 7
}
❶ This explicit cast to Num is redundant.
❷ The variable e is smart cast.
```

**`is` 是什么：**

| 语言背景 | 对应写法 |
|---|---|
| C# 开发者 | `is` 你可能直接就熟 |
| Java 开发者 | 等价于 `instanceof` |

Kotlin 的 `is` 额外带来一个便利：**一旦你检查了变量属于某类型，之后就不需要再强转**，可以直接当作该类型使用——编译器替你插入了转换，这一机制叫 **[[智能转换]]（smart cast）**。

具体到 `eval`：

| 位置 | 写法 | 说明 |
|---|---|---|
| `if (e is Num) { ... }` 内部 | 可直接 `e.value` | 无需 `(e as Num).value` |
| `if (e is Sum) { ... }` 内部 | 可直接 `e.right` / `e.left` | 无需任何显式转换 |
| ❶ 处 `val n = e as Num` | **冗余**（原书批注原话 "This explicit cast to Num is redundant"） | 显式强转写法是 `val n = e as Num`，这里属于多余 |

> [!info] 建议复习原书图表：第 80 页 - 图 2.7
> 核心结论：IntelliJ IDEA / Android Studio 会**给经过智能转换的值加背景色高亮**，一眼能看出"这个值刚才做过类型检查"——**电子书版本**里才看得到颜色，纸质版看不到（原文注明 "visible in the e-book version"）。

> [!warning] 核心考点：智能转换的成立条件
> 智能转换**只在"检查之后变量不可能再变化"时生效**。
> 落到类的属性上：**必须是 `val`，且不能有自定义访问器（custom accessor）**。
> 原因很直白：如果属性可能被改、或者每次读都可能经过自定义 getter 返回不同东西，编译器就无法保证"每一次访问都返回同一个值/同一个类型"，转换就不安全。
> （后续还会看到：智能转换同样作用于 [[可空性]] —— 第 7 章详述；以及 Kotlin 的 **final-by-default** 类 —— section 4.1.2。）

##### 2.3.7 重构：用 `when` 表达式取代 `if`（p81）

回顾 2.1.2 的前提：**`if` 在 Kotlin 里是表达式**。正因为它能返回值，Kotlin **不需要三元运算符**（`?:` 三元）——这也是本节第一句的原话。

第一步重构：用表达式体语法消掉 `return` 和花括号。

```kotlin
Listing 2.19 Using if expressions that return values
fun eval(e: Expr): Int =
    if (e is Num) {
        e.value
    } else if (e is Sum) {
        eval(e.right) + eval(e.left)
    } else {
        throw IllegalArgumentException("Unknown expression")
    }
 
fun main() {
    println(eval(Sum(Num(1), Num(2))))
    // 3
}
```

第二步：**分支里只有一条表达式时，花括号是可省的**（带块体的 `if` 分支则以块内最后一个表达式作为结果）。于是级联 `if` 可以压成：

```kotlin
fun eval(e: Expr): Int =
    if (e is Num) e.value
    else if (e is Sum) eval(e.right) + eval(e.left)
    else throw IllegalArgumentException("Unknown expression")
```

第三步：用 2.3.2 学过的 `when`（**[[when 表达式]]** 的完整用法到这一步才见全）。这里用到了 `when` 的另一种分支形态——**不是判相等，而是判类型**；类型检查同样附带智能转换，所以依然无需额外强转。

```kotlin
Listing 2.20 Using a when instead of an if cascade
fun eval(e: Expr): Int =
    when (e) {
        is Num -> e.value                          ❶
        is Sum -> eval(e.right) + eval(e.left)     ❶
        else -> throw IllegalArgumentException("Unknown expr")
    }
❶ when branches that check and smart cast the argument type
```

`eval` 四版演进对照：

| 版本 | 形态 | 行数感 | 是否有 return/花括号 |
|---|---|---|---|
| 2.18 | 块体 `if` 级联 | 最啰嗦 | 有 `return`、有冗余 `as` |
| 2.19 | 表达式体 + `if` 级联 | 中等 | 无 `return` |
| 简写 | 无花括号 `if` 级联 | 较紧凑 | 无 `return`、无块 |
| 2.20 | `when` 实参形式 | 最地道 | 无 `return`，靠 `when` 返回值 |

> [!warning] 易错点（原书两处文案差异，照实标注）
> 2.18 / 2.19 抛的异常消息是 `"Unknown expression"`，而 2.20 里写的是 `"Unknown expr"`。两处文案不一致，行为一致（都是越界兜底），**不替原文统一**。

> [!note] 迁移口诀
> 判定少量离散值 → `when(值)`；判定类型 → `when(值) { is T -> ... }`；**每分支是复合布尔条件** → 无参 `when { ... }`（2.3.5）。
> 见到自己代码里的 `if - else if - else if` 长链，默认先想能不能换成 `when`。

##### 2.3.8 用代码块作为 `if` 和 `when` 的分支（p82）

`if` 和 `when` 的分支**都可以是代码块**；此时**块的最后一个表达式就是该分支的结果**。

例子：给 `eval` 加 `println` 日志，观察计算顺序。

```kotlin
Listing 2.21 Using when with compound actions in branches
fun evalWithLogging(e: Expr): Int =
    when (e) {
        is Num -> {
            println("num: ${e.value}")
            e.value                             ❶
        }
        is Sum -> {
            val left = evalWithLogging(e.left)
            val right = evalWithLogging(e.right)
            println("sum: $left + $right")
            left + right                        ❷
```

```kotlin
        }
        else -> throw IllegalArgumentException("Unknown expression")
    }
❶ This is the last expression in the block and is returned if e is of type Num.
❷ This expression is returned if e is of type Sum.
```

运行日志:

```kotlin
fun main() {
    println(evalWithLogging(Sum(Sum(Num(1), Num(2)), Num(4))))
    // num: 1
    // num: 2
    // sum: 1 + 2
    // num: 4
    // sum: 3 + 4
    // 7
}
```

日志顺序说明求值确实是**后序（post-order）**展开：先把 `Num(1)`、`Num(2)` 求出来并打印，再打印它们的和 `1 + 2`，然后处理右侧 `Num(4)`，最后是顶层 `3 + 4`。

> [!note] 核心考点：块-最后表达式规则的两个边界
> **适用的地方**：`if`/`when` 分支、`try` 体与 `catch` 子句（见 2.5.2）、[[Lambda 表达式]]（见 section 5.1.3）。
> **不适用的地方**：**普通函数**。按 2.1.3 的说法，函数体二选一——要么是**表达式体**（不能是块），要么是**块体**（块内必须用显式 `return`）。
> 换句话说：**有 `=` 的函数体不能是 `{ }` 块，因为有 `{ }` 就必须自己 `return`**。

### 2.4 迭代万物：`while` 与 `for` 循环（p83）

> [!abstract] 本节主线
> Kotlin 的迭代与 Java / C# 高度接近：`while` 沿用传统形式，`for` 写成 `for (<item> in <elements>)`，形似 Java 的 for-each。
> **真正的差异是**：Kotlin **没有** C 风格 `for(int i = 0; i < 10; i++)`，它的常见用途由**区间 [[区间]]** 接管。

##### 2.4.1 条件为真时重复执行：`while` 循环（p83）

Kotlin 有 `while` 和 `do-while`，语法与其他语言一致，快速过一遍：

```kotlin
while (condition) {             ❶
    /*...*/
    if (shouldExit) break       ❷
}
 
do {
    if (shouldSkip) continue    ❸
    /*...*/
} while (condition)             ❹
❶ The body is executed while the condition is true.
❷ break terminates the enclosing loop.
❸ continue proceeds to the next loop step.
❹ The body is executed for the first time unconditionally. After that, it's executed while the condition is true.
```

| 关键字 | 语义 |
|---|---|
| `break` | 终止**所在的那层**循环 |
| `continue` | 跳到**所在那层**循环的下一轮 |
| `do { } while` | **第一次无条件执行**，之后才按条件判断是否继续 |

嵌套循环需要**跳出/继续外层**时，用 **标签（label）**：标签 = 标识符 + `@`。

```kotlin
outer@ while (outerCondition) {          ❶
    while (innerCondition) {
        if (shouldExitInner) break       ❷
        if (shouldSkipInner) continue    ❷
        if (shouldExit) break@outer      ❸
        if (shouldSkip) continue@outer   ❸
        // ...
    }
    // ...
}
❶ Marks the loop with the label outer
❷ break and continue without labels always operate on the closest enclosing loop.
❸ break and continue with labels break out of the specified loop.
```

> [!note] 核心考点：标签规则
> **不带标签**的 `break` / `continue` 永远作用于**最近的那一层**循环；
> **带标签**时（`break@label` / `continue@label`）作用于标签指定的那一层。
> 注意 `@` 的位置：定义时是 `标签名@` 前缀（如 `outer@ while`），使用时是**后缀**（`break@outer`）。

##### 2.4.2 迭代数字：区间与数列（p85）

> [!note] 核心考点
> Kotlin **没有** C 风格 for 循环（那种「初始化变量 → 每轮更新 → 达到边界退出」的 `int i = 0; i < 10; i++`）。它最常见的用途交给 **区间（range）** 来完成。

**[[区间]] 的定义**：本质上就是**两个值之间的间隔**（通常是数字），有起点和终点，用 `..` 运算符书写：

```kotlin
val oneToTen = 1..10
```

> [!warning] 易错点：`..` 是**闭区间**
> Kotlin 的区间是 **closed / inclusive（闭区间）**，**第二个值一定是区间的一部分**。所以 `1..10` 会产出 10 个值（含 10），不是 9 个。从 Java 的 `for (i=0; i<10; i++)` 心智迁移过来时这里最容易多/少一次。

**数列（progression）**：如果一个区间里的所有值**都能被逐个迭代**，这样的区间就叫数列。

Fizz-Buzz 示例（有趣的背景信息：长途车上玩的游戏，也是**编程面试高频题**）——规则：从 1 递增报数，能被 3 整除的报 fizz，能被 5 整除的报 buzz，同时被 3 和 5 整除的报 Fizz-Buzz。

```kotlin
Listing 2.22 Using when to implement the Fizz-Buzz game
fun fizzBuzz(i: Int) = when {
    i % 15 == 0 -> "FizzBuzz "     ❶
    i % 3 == 0 -> "Fizz "          ❷
    i % 5 == 0 -> "Buzz "          ❸
    else -> "$i "                  ❹
}
 
fun main() {
    for (i in 1..100) {            ❺
        print(fizzBuzz(i))
    }
    // 1 2 Fizz 4 Buzz Fizz 7 ...
}
❶ If i is divisible by 15, it returns FizzBuzz. % is the remainder operator.
```

```kotlin
❷ If i is divisible by 3, it returns Fizz.
❸ If i is divisible by 5, it returns Buzz.
❹ else returns the number itself.
❺ Iterates over the integer range 1..100
```

注意这里用的是**无参 `when`**（2.3.5 的形态）：因为每个分支都是一条独立的布尔条件，而且**顺序很重要**——`i % 15` 必须排在 `i % 3` / `i % 5` 之前，否则 15 的倍数会先命中 3 或 5 的分支。

变式：从 100 **倒着**数，并且**只要偶数**：

```kotlin
Listing 2.23 Iterating over a range with a step
fun main() {
    for (i in 100 downTo 1 step 2) {
        print(fizzBuzz(i))
    }
    // Buzz 98 Fizz 94 92 FizzBuzz 88 ...
}
```

| 片段 | 含义 |
|---|---|
| `100 downTo 1` | 生成**向后**（倒序）的数列，隐含 **step = -1** |
| `step 2` | 把 step 的**绝对值**改成 2，**保留方向**不变 → 实际变成 **step = -2** |

> [!note] 核心考点：`step` 的语义
> `step` 只改 step 的**绝对值**，**方向由原数列决定**；step 可以为负，为负时数列向后走。所以上面这行等价于从 100 每次减 2 直到 1：`100, 98, 96, ...`。

**半开区间**：因为 `..` 总包含终点，很多场景（尤其是搭配 `size`）更适合半开区间，用 **`..<`** 运算符：

```kotlin
for (x in 0..<size)
```

等价写法对比：

| 写法 | 是否包含终点 | 备注 |
|---|---|---|
| `0..size-1` | 含 `size-1` | 传统写法，需要手算减一 |
| `0..<size` | **不含 `size`** | 语义更直白（原书评价 "_expresses the idea somewhat more clearly_"） |

> [!tip] 关于 `downTo` / `step` 的语法本质
> 它们看起来像关键字，原书指明：**详情见 section 3.4.3**（即它们其实是 **[[中缀调用]]** / 约定，不是语言关键字）。复习到 3.4.3 时回来对照。

##### 2.4.3 迭代 map（p87）

最常见的 `for (x in y)` 场景就是遍历集合——对输入集合的每个元素执行一次，循环体内用 `for` 声明的那个名字（这里是 `color`）引用当前元素：

```kotlin
Listing 2.24 Iterating over a map with a for loop
```

```kotlin
fun main() {
    val collection = listOf("red", "green", "blue")
    for (color in collection) {
        print("$color ")
    }
    // red green blue
}
```

更有意思的是**遍历 map**。示例程序打印字符的二进制表示，用来手工破译像 `1000100 1000101 1000011 1000001 1000110` 这样的二进制编码文本（这些二进制串存在 map 里仅作演示）：

```kotlin
Listing 2.25 Initializing and iterating over a map
fun main() {
    val binaryReps = mutableMapOf<Char, String>()      ❶
    for (char in 'A'..'F') {                           ❷
        val binary = char.code.toString(radix = 2)     ❸
        binaryReps[char] = binary                      ❹
    }
 
    for ((letter, binary) in binaryReps) {             ❺
        println("$letter = $binary")
    }
    // A = 1000001    D = 1000100
    // B = 1000010    E = 1000101
    // C = 1000011    F = 1000110
    // (output split into columns for conciseness)
}
❶ Mutable maps preserve element iteration order in Kotlin.
❷ Iterates over the characters from A to F, using a range of characters
❸ Converts ASCII code to binary
❹ Stores the value in a map by the c key
```

```kotlin
❺ Iterates over a map, assigning the map key to letter and the associated value to binary
```

逐条要点：

| 序号 | 要点 |
|---|---|
| ❶ | **Kotlin 的 mutable map 保持元素的迭代顺序**（这点和 Java 的 `HashMap` 心智不同，别默认"遍历顺序随机"） |
| ❷ | `..` 不只用于数字，**也适用于字符**：`'A'..'F'` 是字符区间，含首尾（所以会产出 A-F 六个字符） |
| ❸ | `Char.code` 取字符编码，`toString(radix = 2)` 转成**二进制字符串** |
| ❹ | 用下标语法写入：`binaryReps[char] = binary` |
| ❺ | **[[解构声明]]**：`for ((letter, binary) in map)` 把键值对（一个 pair）**拆包**到两个变量——`letter` 拿 key，`binary` 拿 value |

> [!info] 建议复习原书图表：Listing 2.25 的输出分栏说明
> 核心结论：注释 `// (output split into columns for conciseness)` 说明 **A/B/C 与 D/E/F 的两列输出是为了排版压缩**，不是代码行为——`println` 实际一行一个，顺序为 `A, B, C, D, E, F`（印证 ❶ 的保序性）。

> [!note] 核心考点：map 的读写下标语法
> 不用调 `get` / `put`，直接 `map[key]` 读、`map[key] = value` 写。
> 对比：Java 风格写法是 `binaryReps.put(char, binary)`，Kotlin 写法 `binaryReps[char] = binary` 更优雅但完全等价。
> 详细语法见 **section 9.4**（解构声明）。

同样的解构写法还能用来**边遍历边带下标**，不必自己维护一个 index 变量并手动 `++`——用 **`withIndex()`**：

```kotlin
fun main() {
    val list = listOf("10", "11", "1001")
    for ((index, element) in list.withIndex()) {    ❶
        println("$index: $element")
    }
    // 0: 10
    // 1: 11
    // 2: 1001
}
❶ Iterates over a collection with an index
```

> [!tip] 后续交叉引用
> `withIndex` 的详情在 **section 3.3**（第 3 章会讲它的来源与相关扩展函数集合）。

##### 2.4.4 用 `in` 检查集合与区间的成员关系（p89）

除了驱动迭代，**`in` 还可以做成员判定**；`!in` 是它的否定形式。典型用途是校验用户输入：判断某个字符是不是字母、或者排除数字。

```kotlin
Listing 2.26 Checking range membership using in
```

```kotlin
fun isLetter(c: Char) = c in 'a'..'z' || c in 'A'..'Z'
fun isNotDigit(c: Char) = c !in '0'..'9'
 
fun main() {
    println(isLetter('q'))
    // true
    println(isNotDigit('x'))
    // true
}
```

> [!note] 核心考点：`in` 的底层没什么魔法
> 表面简单，底层依旧是**拿字符编码和首尾字符的编码做比较**，只是这段逻辑被**标准库的区间类实现**优雅地藏起来了：

```kotlin
c in 'a'..'z'    ❶
❶ Transforms to 'a' <= c && c <= 'z'
```

`in` / `!in` **也可以直接当 `when` 的分支条件**，当你有多个不同区间要判定时非常方便：

```kotlin
Listing 2.27 Using in checks as when branches
fun recognize(c: Char) = when (c) {
    in '0'..'9' -> "It's a digit!"                ❶
    in 'a'..'z', in 'A'..'Z' -> "It's a letter!"  ❷
    else -> "I don't know..."
}
 
fun main() {
    println(recognize('8'))
    // It's a digit!
}
❶ Checks whether the value is in the range from 0 to 9
❷ You can combine multiple ranges.
```

注意 ❷：**一个分支里可以用逗号并列多个区间**（这里的语义是"小写字母区间 **或** 大写字母区间"）。这也是 `when` 同一个实参下，把「值相等」「类型 `is`」「区间 `in`」三类条件混着用的例子。

**区间不限于字符**：

| 条件 | 结论 |
|---|---|
| 任意实现了 **`kotlin.Comparable`** 接口（**[[Comparable]]**，见 section 9.2.2）的类 | 都能创建该类型的区间 |
| 这样的对象区间 | **无法枚举**区间的全部成员（反问：你能列举出所有字母序介于 Java 和 Kotlin 之间的字符串吗？不能） |
| 但这样的区间 | **仍可用 `in` 做归属判定** |

```kotlin
fun main() {
    println("Kotlin" in "Java".."Scala")       ❶
    // true
}
❶ The same as “Java” <= “Kotlin” && “Kotlin” <= “Scala”
```

> [!note] 为什么结果是 true
> 字符串按**字母序（alphabetical）**比较，这正是 `String` 实现 `Comparable` 的方式：字母序里 `"Java"` 在 `"Kotlin"` 之前，`"Kotlin"` 在 `"Scala"` 之前，所以 `"Kotlin"` 落在两者构成的区间内。

同样的 `in` 判定也适用于**集合**：

```kotlin
fun main() {
    println("Kotlin" in setOf("Java", "Scala"))     ❶
    // false
}
❶ This set doesn't contain the string "Kotlin".
```

> [!warning] 易错点：`in` 在**区间**和**集合**上的语义不同（原书未明说，此处按代码推断，注意区分）
> - 区间上：`in` 展开为**两次比较**（`'a' <= c && c <= 'z'`，或 `"Java" <= x && x <= "Scala"`）—— O(1)；
> - 集合上：`in` 走的是 `contains` 约定——对 `Set` 是哈希/结构查找，对 `List` 是线性扫描。
> 两者都读起来是 `in`，但**成本模型完全不同**，别在长 `List` 的热路径里用 `in` 做成员测试。

> [!tip] 后续交叉引用
> 如何在**自定义数据类型**上使用区间和数列、以及 `in` 检查到底能作用于哪些对象：见 **section 9.3.2**。

### 2.5 在 Kotlin 中抛出与捕获异常（p91）

> [!abstract] 本节主线
> Kotlin 的异常处理与 Java 及多数语言相似：**函数可以正常结束，也可以在出错时抛出异常**；调用方可以捕获并处理，**若不处理，异常就沿调用栈继续向上抛**。

抛异常用 `throw` 关键字——下面的例子用来表明调用函数传入了一个非法的百分比值：

```kotlin
if (percentage !in 0..100) {
    throw IllegalArgumentException(
```

```kotlin
if (percentage !in 0..100) {
    throw IllegalArgumentException(
        "A percentage value must be between 0 and 100: $percentage"
    )
}
```

> [!note] 核心考点：创建异常**没有 `new` 关键字**
> 原书特意提醒：_"Kotlin doesn't have a `new` keyword. Creating an exception instance is no different."_ —— 即：
> **Kotlin 没有 `new`**，创建异常实例和创建普通对象完全一样（`IllegalArgumentException("...")`）。

**`throw` 本身是表达式**，因此可以嵌进别的表达式里：

```kotlin
val percentage =
    if (number in 0..100)
        number
    else
        throw IllegalArgumentException(       ❶
            "A percentage value must be between 0 and 100: $number"
        )
❶ throw is an expression.
```

| 情形 | 行为 |
|---|---|
| 条件满足 | 程序正常，`percentage` 被初始化为 `number` |
| 条件不满足 | 抛出异常，`percentage` **根本不会被初始化** |

> [!tip] 后续交叉引用
> `throw` 作为其他表达式一部分时的**技术细节（尤其是它的返回类型）**，见 **section 8.1.7**（那里会揭示 `throw` 为什么能当任意类型的值用——指向 `Nothing`）。

##### 2.5.1 处理异常与从错误中恢复：`try`、`catch`、`finally`（p92）

站在"我是调用方，我要恢复错误"这一边，就用 `try` 加 `catch` / `finally`。示例函数从 `BufferedReader` 读一行文本、尝试解析成数字，成功返回数字，失败返回 `null`：

```kotlin
Listing 2.28 Using try the same way you would in Java
import java.io.BufferedReader
import java.io.StringReader
 
fun readNumber(reader: BufferedReader): Int? {    ❶
    try {
        val line = reader.readLine()
        return Integer.parseInt(line)
    } catch (e: NumberFormatException) {          ❷
        return null
    } finally {                                   ❸
        reader.close()
    }
}
 
fun main() {
    val reader = BufferedReader(StringReader("239"))
    println(readNumber(reader))
    // 239
}
❶ You don't explicitly specify exceptions that can be thrown from a function in Kotlin.
❷ The exception type is on the right.
❸ finally works just as it does in Java.
```

语法扫一眼：

| 位置 | 要点 |
|---|---|
| 函数返回值 `Int?` | 用**可空类型 [[可空性]]** `Int?` 表达"可能没有数字" |
| `catch (e: NumberFormatException)` | 异常类型写在**冒号右边**（和 Kotlin 声明变量的 `name: Type` 顺序一致） |
| `finally` | 语义与 Java 完全一致 |

> [!note] 核心考点：**Kotlin 没有 `throws` 子句**
> 这是与 Java 最重要的差别。同样这个函数用 Java 写，必须在函数声明后面显式写 `throws IOException`：

```kotlin
Listing 2.29 In Java, checked exceptions are part of the method signature
Integer readNumber(BufferedReader reader) throws IOException
```

为什么 Java 必须写？因为 `readLine` 和 `close` 都可能抛 `IOException`，而它在 Java 里属于 **checked exception** —— 必须**显式**处理：你要么声明自己会抛，要么处理掉调用目标抛出的受检异常。

> [!note] Kotlin 的设计取舍（这段是理解 Kotlin 哲学的关键）
> 和很多现代 [[JVM]] 语言一样，**Kotlin 不区分 checked / unchecked 异常**：
> - 不必声明函数会抛什么异常；
> - 异常你爱处理就处理，不处理也不报错。
>
> **理由（原书原话的要点）**：Java 受检异常的实践经验表明，那套规则**常常逼你写大量无意义的重抛或忽略代码**，而且**并不能一贯地保护你免于错误**。
>
> 落到 Listing 2.28 这个例子上：
>
> | 异常 | Java 里受检吗 | 后果 |
> |---|---|---|
> | `NumberFormatException` | **否**（unchecked） | Java 编译器不强制你捕获 —— 但**非法输入是常见场景，理应优雅处理**，于是很容易在运行时炸给你看（原书评价 "_This is unfortunate_"） |
> | `BufferedReader.close()` 抛的 `IOException` | **是**（checked） | 必须处理 —— 但**多数程序在关闭流失败时采取不了任何有意义的动作**，于是这些 catch 全是模板代码（boilerplate） |
>
> **结论**：该管的没被强制管，不该管的被强制管 —— 受检异常的强制 *错配* 了真实价值。所以 Kotlin 把选择权交还给开发者：**你自己决定处理哪些异常**。

代价是可以完全不写 try-catch：

```kotlin
Listing 2.30 In Kotlin, the compiler does not force you to handle exceptions
fun readNumber(reader: BufferedReader): Int {
    val line = reader.readLine()
    reader.close()
    return Integer.parseInt(line)
}
```

注意和 2.28 的差别：返回值从 `Int?` 变成 **`Int`**（不再用 null 表示失败），并且没有任何 `try-catch`。

> [!warning] 易错点：这个版本**不是**推荐写法
> 它的作用是演示"编译器允许你什么都不处理"。实际风险有两处：**注解里会觉得 `Int` 永远有值但运行时会抛异常**；**`reader.close()` 没有放在 `finally` 里，一旦 `parseInt` 抛异常，流就泄漏了**。复习时不要把 Listing 2.30 当成模板，它是教材里的"反面演示"。

> [!info] try-with-resources 去哪了？
> Kotlin **没有** Java `try-with-resources` 的专门语法，它被实现为一个**库函数**（详情在**第 10 章**）。见到 `use { }` 时回来对照这一点。

##### 2.5.2 把 `try` 当作表达式（p94）

到此为止见到的 `try` 都是当作**语句**用的。但既然 `try` 是表达式（和 `if`、`when` 一样），就可以把整个 `try` 表达式的值赋给变量。为简洁起见先去掉 `finally`（原书俏皮地补了一句：_"only because you've already seen how this works—don't use it as an excuse to not close your streams!"_），再加一段打印读到数字的代码：

```kotlin
Listing 2.31 Using try as an expression
fun readNumber(reader: BufferedReader) {
    val number = try {
        Integer.parseInt(reader.readLine())   ❶
    } catch (e: NumberFormatException) {
        return
    }
 
    println(number)
}
 
fun main() {
    val reader = BufferedReader(StringReader("not a number"))
    readNumber(reader)                        ❷
}
❶ Becomes the value of the try expression
❷ Nothing is printed.
```

> [!note] 核心考点：`try` 的花括号**不可省**
> 原书明确："_unlike with `if`，you always need to enclose the statement body in curly braces_" —— `try` 的语句体**必须**用 `{}` 包起来。
> 并且延续 2.3.8 那条通用规则：如果体里有多个表达式，**整个 `try` 表达式的值 = 最后一个表达式的值**。

上面 Listing 2.31 的 `catch` 里放了一个 `return`，于是**捕获异常后函数直接返回，不再往下执行**。若希望继续执行，`catch` 子句也必须**有值**（同样是块内最后一个表达式的值）：

```kotlin
Listing 2.32 Returning a value in catch
fun readNumber(reader: BufferedReader) {
    val number = try {
        Integer.parseInt(reader.readLine())     ❶
    } catch (e: NumberFormatException) {
        null                                    ❷
    }
 
    println(number)
}
 
fun main() {
    val reader = BufferedReader(StringReader("not a number"))
    readNumber(reader)
    // null                                     ❸
}
❶ This value is used when no exception happens.
❷ The null value is used in case of an exception.
❸ An exception is thrown, so the function prints null.
```

> [!note] 核心规则一句话
> **`try` 块正常走完 → 结果是 try 块最后一个表达式；异常被某 `catch` 捕获 → 结果是那个 `catch` 块最后一个表达式。**
> Listing 2.32 中，捕获到 `NumberFormatException` 时结果就是 `null`。

> [!warning] 易错点：`try` 表达式的类型是各分支类型的公共父类型
> 由此可以推断 `val number` 的推断类型是 `Int?`：try 分支给 `Int`，catch 分支给 `null`，二者汇合成 `Int?`。**如果 catch 分支最后是 `return` 或 `throw`（Listing 2.31 的情形），该分支不贡献类型**，结果就是 `Int`（所以 2.31 里 `number` 是非空的 `Int`）——这一点原文没有显式写明，是按前述类型合并规则推出的，**复习到 8.1.7 时用 `Nothing` 把它坐实**。

> [!note] `try` 表达式的两个收益
> 1. 少引入中间变量（不用先在块外声明 `var result: Int?` 再赋值）；
> 2. 很容易给**兜底值**，或者干脆从外层函数返回。

> [!tip] 本章的收尾语气
> 原书在这里说：到此你已经可以用这些基础积木写 Kotlin 程序了；随着阅读推进，你会继续改变 habitual ways of thinking，学会用满 Kotlin 的能力。

### Summary 本章小结（p94）

> [!note] 核心考点：这一页 Summary 就是第 2 章的"最小必要回忆清单"
> 原文 9 条，逐条对应本文的外观：

| # | Summary 要点 | 对应小结 |
|---|---|---|
| 1 | `fun` 声明函数；`val` / `var` 分别声明**只读**与**可变**变量 | 2.1.2 / 2.1.3（前半篇） |
| 2 | **`val` 引用只读，但它指向的对象本身仍可变** | 2.1.3（前半篇） |
| 3 | **字符串模板**避免噪音式拼接：变量名前缀 `$`，或 `${}` 包住表达式注入值 | 2.1.4（前半篇） |
| 4 | Kotlin 里类可以**非常简洁**地表达 | 2.2（前半篇） |
| 5 | 熟悉的 **`if` 现在是带返回值的表达式** | 2.1.2 / 2.3.7（本文 p81） |
| 6 | **`when` 表达式**类似 Java 的 `switch`，但更强大 | 2.3.3-2.3.8（本文 p75-83） |
| 7 | 检查过类型后**无需显式强转**：编译器用 **smart cast** 替你转 | 2.3.6（本文 p77） |
| 8 | `for` / `while` / `do-while` 与 Java 对应物相似，但 **`for` 更方便**，尤其遍历 map 或**带下标**遍历集合 | 2.4.1-2.4.3（本文 p83-88） |
| 9 | 简洁语法 **`1..5`（以及 `1..<5`）**创建区间；区间和数列让 `for` 循环使用统一语法，并与 `in` / `!in` 运算符协作 | 2.4.2 / 2.4.4（本文 p85 / p89） |
| 10 | 异常处理与 Java 非常相似，**唯一差别是不要求声明函数可能抛出的异常** | 2.5 / 2.5.1（本文 p91-93） |

> [!warning] 易错点：第 2 条是最常考的陷阱
> **"`val` 只读"指的是引用（reference）只读，不是对象只读。** 例：`val list = mutableListOf(1); list.add(2)` 合法。
> 想要真的不可变，要分两头：`val` + **不可变集合**（如 `listOf`）。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. Kotlin 的 Hello World 里能观察到哪 5 个语言特性？`main` 必须写参数吗？它返回值吗？
> 2. 写出 `max` 的三个版本（块体 / 表达式体 / 省略返回类型），并说明哪个版本才能省返回类型、为什么块体不能省。
> 3. Kotlin 里哪些控制结构是**表达式**，哪些**不是**？ `for` / `while` / `do-while` 属于哪一类？
> 4. 为什么 Kotlin 把「赋值」规定为语句而不是表达式？它要避免的是哪类经典 bug？
> 5. 在 IDEA / Android Studio 里，块体与表达式体互转的动作名是什么？快捷键（Windows / macOS）分别是什么？
> 6. 为什么写**公共 API** 时不建议省略返回类型？Kotlin 提供了什么工具来强制？在哪一节讲？
> 7. `val yearsToCompute = 7.5e6` 的类型是什么？数值是多少？浮点常量的默认类型是什么？
> 8. 什么情况下**必须**给变量显式写类型？
> 9. `val` 与 `var` 分别来自哪个单词？各自对应 Java 里的什么？
> 10. `val result: String` 在 `if/else` 两个分支里各赋值一次，合法吗？依据是什么？
> 11. `val languages = mutableListOf("Java")`，`languages.add("Kotlin")` 能编译吗？为什么？这说明 `val` 管的是什么？
> 12. `var answer = 42` 之后 `answer = "no answer"` 会怎样？报错原因原文怎么解释？
> 13. `$name`、`${name.length}`、`\$x` 三种写法分别做什么？字符串模板是静态检查的吗（引用不存在的变量会怎样）？字符串模板在 JVM 1.8 与 JVM 9+ 上分别怎么编译？
> 14. 从 Java 的 POJO `Person` 转出来的 Kotlin 代码是什么？为什么 `public` 消失了？它与 Java 14 的什么概念相呼应？
> 15. `val name: String` 与 `var isStudent: Boolean` 在类里分别生成什么？
> 16. 属性 `isStudent` 在 Java 侧要通过哪两个方法访问？这条命名规则的**例外**是什么？
> 17. Kotlin 里 `person.name` 与 Java 里 `person.getName()` 的关系是什么？原文批注怎么说的？
> 18. Java 类定义了 `getName`/`setName` 时，在 Kotlin 里怎么访问？`isStudent`/`setStudent` 呢？
> 19. 自定义 getter 的两种写法分别是什么？属性与成员函数该如何取舍？
> 20. Kotlin 的目录结构是否必须与包结构一致？什么情况下**必须**坚持 Java 布局？
> 21. `enum` 与 `class` 谁是软关键字、谁是硬关键字？硬关键字不能做标识符时，原文建议怎么改写？
> 22. Kotlin 语法里**唯一强制写分号**的地方在哪里？触发条件是什么？
> 23. 计算 `Color.BLUE.rgb` 与 `Color.GREEN` 的 `rgb`（写出公式与结果）。
> 24. `when` 相比 Java `switch` 的三个差别是什么（返回值 / break / 分支合并）？
> 25. 想让 `Color.RED` 简写成 `RED`，要写什么 import？
> 1. `when (val color = measureColor()) { ... }` 里 `color` 的作用域到哪为止？这样写相对"外面先声明一个变量"好在哪？
> 2. 什么时候编译器**强迫**你在 `when` 里写 `else`？当 `when` 只当语句用时呢？
> 3. Listing 2.15 为什么能用 `setOf(c1, c2)` 当 `when` 的实参和分支条件匹配？两个 `Set` 相等的条件是什么？
> 4. `mix` 与 `mixOptimized` 在**对象分配**和**可读性**两个维度上各有什么取舍？无参 `when` 的分支条件是什么形态？
> 5. 说出 [[智能转换]] 生效的**前提条件**（针对类的属性要额外满足什么），并解释为什么。
> 6. `Expr` / `Num` / `Sum` 这三个类型里，为什么 `Expr` 不声明任何方法？`Sum` 的两个孩子为什么是 `Expr` 而不是 `Num`？
> 7. `eval` 从 if 级联（2.18）演进到 `when`（2.20）一共经历了哪几步重构？表达式体函数为什么不能有块体。
> 8. `when` 的分支可以有哪三类条件？
> 9. 「块的最后一个表达式就是结果」这条规则适用于什么、不适用于什么？
> 10. 嵌套循环里不带标签的 `break` 作用于哪一层？带标签时 `@` 写在什么位置？
> 11. Kotlin 为什么没有 C 风格 `for`？替代物叫什么？
> 12. `1..10` 包不包含 10？`100 downTo 1 step 2` 的实际步长是多少、方向如何？
> 13. 想写 `for (i = 0; i < size; i++)` 的等价形式，用哪种写法更清晰？写出代码。
> 14. Kotlin 的 mutable map 遍历顺序有什么保证？map 读写值用什么语法？
> 15. `for ((letter, binary) in binaryReps)` 依赖什么语言特性？带下标遍历用什么函数？
> 16. `c in 'a'..'z'` 底层展开成什么？`in` 用在**区间**和用在**集合**上时，成本模型有何不同？
> 17. 为什么 `"Kotlin" in "Java".."Scala"` 是 true？这个区间能被 `for` 迭代吗？为什么？
> 18. Kotlin 里创建异常对象为什么不用 `new`？`throw` 能否出现在表达式中间、为什么能。
> 19. Kotlin 与 Java 在异常上的唯一差别是什么？原书给出的设计理由是哪两条观察？
> 20. `try` 作为表达式的结果取值规则是什么？为什么 Listing 2.31 和 2.32 里 `number` 的类型不同？

## 相关笔记

- [[Kotlin]]
- [[第1章 Kotlin 是什么与为什么]]
- [[顶层函数]]
- [[表达式体函数]]
- [[类型推断]]
- [[表达式与语句]]
- [[字符串模板]]
- [[属性]]
- [[自定义访问器]]
- [[幕后字段]]
- [[枚举类]]
- [[when 表达式]]
- [[智能转换]]
- [[不可变对象]]
- [[数据类]]
- [[Java 互操作]]
- [[软关键字]]
- [[显式 API 模式]]
- [[第3章 函数的定义与调用]]
- [[区间]]
- [[可空性]]
- [[集合]]
- [[Map 遍历]]
- [[Lambda 表达式]]
