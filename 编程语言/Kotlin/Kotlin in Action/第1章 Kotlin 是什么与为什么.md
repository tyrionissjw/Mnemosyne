---
title: "第1章 Kotlin 是什么与为什么"
source: "Kotlin in Action (2nd Edition) (Good Converted) (Sebastian Aigner, Roman Elizarov etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf"
author: "Sebastian Aigner, Roman Elizarov"
book: "Kotlin in Action 2nd"
tags:
  - 编程语言
  - Kotlin
  - 复习笔记
date: 2026-10-03
type: review-note
pages: "31-53"
status: 精读完成
rating: 核心必复习
source_chars: 54817
---

# 第1章 Kotlin 是什么与为什么

> [!info] 单章全览（p31-53）
> 本篇已把原先的上/下半篇合并为一篇：**前半篇 p31-42**，**后半篇 p43-53**。原有小节、代码块、Callout、页码标注与图表索引全部保留。


> [!abstract] 本篇主线（p31-42）
> 本篇覆盖 **Part 1 开篇 + 第 1 章前三分之一**。主线是回答两个问题：**Kotlin 是什么** 的语言画像，**以及为什么值得用它**。
> 1. **Part 1 开篇（p31）** —— 交代本书 Part 1 的学习路线：第 1 章讲 Kotlin 的通用特质；第 2-4 章把**语句 / 函数 / 类 / 类型**这些编程基础概念映射到 Kotlin；第 5 章 [[lambda 表达式]] 消代码重复；第 6 章函数式处理集合；第 7 章 [[可空类型]]；第 8 章类型系统 basics（`Any` / `Nothing`、只读 vs 可变集合、数组）。
> 2. **1.1 Kotlin 初体验（p32-34）** —— 一个 12 行的 `Listing 1.1`，一次性塞进 11 个语言特性，是全书的「预告片」。
> 3. **1.2 Kotlin 的五大主要特质（p34-40）** —— 目标平台广泛、**[[静态类型]]**（性能/可靠/可维护/工具支持）、**面向对象 + 函数式多范式**、**[[协程]] 带来结构化的异步并发**、**免费开源**。
> 4. **1.3 常见应用领域（p39-42）** —— 服务端（[[Spring]] / [[Ktor]] / http4k）与 Android；本篇仅读到 **1.3.1 服务端** 为止。
>
> **一句话记忆**：Kotlin 是「更好的 Java」起家的现代语言，靠 **空安全 + [[类型推断]] + 函数式 + 协程** 四件套，在保持 Java 生态 100% 互操作的前提下，把静态类型的啰嗦成本压到接近动态语言的水平。

> [!tip] 复习定位与建议
> - 这一篇是**全书的地基**：后面所有章节的知识点几乎都能在 `Listing 1.1` 里找到伏笔。复习时先**默写出 `Listing 1.1`** 再往下拉，是最高效的自检方式。
> - `Listing 1.1` 可以直接贴到 **<https://play.kotlinlang.org/>** 运行（原文给的在线运行地址），无需本地装环境。
> - 本篇**不含** 1.3.2 Android 及之后内容，属于 p43 以后片段（见本整理另一篇「第1章（2）」）。

---

## 本篇结构概览

| 编号 | 小节标题 | 页码 | 一句话核心 |
|---|---|---|---|
| Part 1 | Introducing Kotlin 开篇 | p31 | Part 1 的目标：让你能用已有 API 写出**productive 的 Kotlin 代码** |
| Ch.1 | Kotlin: What and why（本章导言） | p32 | Kotlin = JVM 及更远处的现代通用语言：**简洁、安全、务实** |
| 1.1 | A taste of Kotlin | p32-34 | 一段 `Listing 1.1` 演示 11 个特性 |
| 1.2 | Kotlin's primary traits | p34 | 多范式 + 静态类型 + 异步能力的语言画像 |
| 1.2.1 | Kotlin use cases | p34-35 | Android / 服务端 / 任何 Java 能跑的地方 / [[Kotlin Multiplatform]] |
| 1.2.2 | Static typing | p35-36 | 静态类型的 4 大收益 + [[类型推断]] 消除啰嗦 |
| 1.2.3 | Functional + object-oriented | p36-37 | 函数式三大概念、三大收益、Kotlin 的 5 类支撑特性 |
| 1.2.4 | Concurrent with coroutines | p37-39 | `suspend` 顺序写异步、`async/await` 并发、[[结构化并发]] |
| 1.2.5 | Free, open source | p39-40 | Apache 2 许可、GitHub 开源、参与方式、免费 IDE |
| 1.3 | Areas Kotlin is often used | p40 | 两大主战场：服务端 + Android |
| 1.3.1 | Server-side development | p40-42 | [[Spring]] 互操作、[[Ktor]] 的 [[DSL]] 路由、http4k |

---

## 第 1 部分 Introducing Kotlin（p31）

> [!abstract] Part 1 开篇（p31）
> 本部分目标是让你** productive 地写出使用已有 API 的 Kotlin 代码**。两条加速器：
> ① 可以直接依赖你**已有的面向对象语言经验**（尤其 Java）；② 直接使用**工具能力**，如 IDE 编码辅助与 **Java-to-Kotlin converter**。

| 章 | 内容 | 能力产出 |
|---|---|---|
| **Ch.1** | Kotlin 的通用特质（本篇） | 知道这门语言大致长什么样 |
| **Ch.2-4** | 基础概念映射：statements / functions / classes / types | 能把已有语言知识平移过来 |
| **Ch.5** | [[lambda 表达式]] 如何帮你避免重复 | 抽公共逻辑、解决常见编程任务 |
| **Ch.6** | 函数式风格优雅地操作集合 | 集合处理 |
| **Ch.7** | Kotlin 的招牌：[[可空类型]] 与 null 处理 | 消灭 NPE |
| **Ch.8** | 类型系统基础：数字、`Any`、`Nothing` | 类型系统全景 |
| — | 集合类型（只读 / 可变 两版）与数组 | Ch.8 一并覆盖 |

> [!note] 关键考点：为什么 Ch.7 会被称为「招牌」
> 原文把「dealing with null values」明确称为 **one of the key Kotlin specialties**——[[可空类型]] 不是语法糖，而是 Kotlin 最核心的差异化能力之一，单独占一整章（Ch.7）。

---

### 第 1 章 Kotlin：是什么、为什么（p32）

> [!abstract] 本章导言
> Kotlin 是运行在 **[[Java 虚拟机]]（JVM）及更远处** 的现代编程语言，定位为 **general-purpose（通用）、concise（简洁）、safe（安全）、pragmatic（务实）**。

**本章覆盖（chapter covers，共 7 条）**：

| # | 英文条目 | 复习要点 |
|---|---|---|
| 1 | A basic demonstration of Kotlin | 1.1 的 `Listing 1.1` |
| 2 | The main traits of the Kotlin language | 1.2 静态类型 / 多范式 / 协程 / 开源 |
| 3 | Possibilities for server-side and Android development | 1.3 两大主战场 |
| 4 | A glimpse into Kotlin Multiplatform | 跨平台：desktop / iOS / Android / 浏览器 |
| 5 | What distinguishes Kotlin from other languages | 与其他语言的差异点 |
| 6 | Writing and running code in Kotlin | play.kotlinlang.org 等运行方式 |

> [!note] 关键结论：Kotlin 的「出身」与「成年」
> - **起点**：作为「a better Java」——改善开发者工程体验（developer ergonomics）、阻止常见错误类别、拥抱现代语言设计范式，同时**保住「Java 能用的地方它都能用」**。
> - **十年后**：证明了自己是**务实的**（pragmatic）选择。两个硬指标：
>   - **Android 现在是 Kotlin first** —— 大部分 Android 开发用 Kotlin。
>   - **服务端**成为 Java 的有力替代：主流框架有原生且文档完善的 Kotlin 支持（如 [[Spring]]），也有榨干语言潜力的纯 Kotlin 框架（如 [[Ktor]]）。
> - **用户广度**：independent programmers、small software shops、large enterprises；**数百万开发者**在写移动 App、服务端应用、桌面软件等。

> [!info] 三个务必背下来的 URL / 名词
> | 名称 | 原文标识符 | 用途 |
> |---|---|---|
> | Kotlin 官网 | <https://kotl.in/> | 其他 Kotlin 应用的详细信息 |
> | 在线运行平台 | <https://play.kotlinlang.org/> | 免安装运行 Kotlin 片段 |
> | 协程 | coroutines | Kotlin 对异步编程的**创新**方案 |

---

#### 1.1 Kotlin 初体验 A taste of Kotlin（p32-34）

> [!abstract] 本节主线
> 用一个小例子演示 Kotlin 长什么样。**即使在这第一段短代码里**，原文列出了 11 个特性（跨 p32-33 两页），这些都是全书后续章节的展开对象。

**Listing 1.1 里能看到的 11 个特性（p32-33，原文顺序）**：

| # | 原文特性描述 | 对应具体语法 | 后续章节 |
|---|---|---|---|
| 1 | Defining a `Person` data class with properties **without the need to specify a body** | `data class Person(...)` 无 `{}` body | Ch.4 |
| 2 | Declaring **read-only properties**（`name` / `age`）with the `val` keyword | `val name: String` | Ch.2 |
| 3 | Providing **default values** for arguments | `age: Int? = null` | Ch.3 |
| 4 | Explicit work with **nullable values**（`Int?`）in the type system，avoiding the *billion-dollar mistake* of `NullPointerException` | `Int?` | Ch.7 |
| 5 | **Top-level function** definitions without nesting them inside classes | `fun main()` 直接写在文件里 | Ch.2 |
| 6 | **Named arguments** when invoking functions and constructors | `age = 29` | Ch.3 |
| 7 | Using **trailing commas** | `Person("Bob"),` 末尾逗号 | Ch.3 |
| 8 | Using **collection operations with lambda expressions** | `listOf(...)` / `maxBy { }` | Ch.5-6 |
| 9 | Providing fallback values when a variable is null via the **Elvis operator**（`?:`） | `it.age ?: 0` | Ch.7 |
| 10 | Using **string templates** as an alternative to manual concatenation | `"The oldest is: $oldest"` | Ch.3 |
| 11 | Using **autogenerated functions for data classes**, such as `toString` | 输出 `Person(name=Alice, age=29)` | Ch.4 |

**Listing 1.1 An early taste of Kotlin（p33，代码原样保留）**：

```kotlin
data class Person(                                    ❶
    val name: String,                                 ❷
    val age: Int? = null                              ❸
)
 
fun main() {                                          ❹
    val persons = listOf(
        Person("Alice", age = 29),                    ❺
        Person("Bob"),                                ❻
    )
    val oldest = persons.maxBy {                      ❼
        it.age ?: 0                                   ❽
    }
    println("The oldest is: $oldest")                 ❾
}
 
// The oldest is: Person(name=Alice, age=29)          ❿
❶ Data class
❷ Read-only property
❸ Nullable type (Int?)—the default value for the argument
❹ Top-level function
❺ Named argument
❻ Trailing comma
❼ Lambda expression
❽ Null-coalescing Elvis operator
```

> [!note] p34 上剩余的两条批注（跨页被截断，承接上表）
> `❾ String template` —— 字符串模板；`❿ Autogenerated toString` —— data class 自动生成的 `toString`。
> **这是全书的第一个陷阱：小结列表被印在两页上（p32-33），最后一行的两个特性编号 ❾❿ 的注解直到 p34 才给出。**

**这段代码干了什么（原文解释重构为 4 步）**：

| 步骤 | 原文叙述 | 关键机制 |
|---|---|---|
| ① 建集合 | create a collection，fill it with some `Person` objects | `listOf(...)` |
| ② 比大小 | find the **oldest** person in the collection | `maxBy { it.age ?: 0 }` |
| ③ 缺省值 | 创建列表时**省略了 Bob 的 age**，于是 `null` 被用作默认值 | `Person("Bob")` → `age = null` |
| ④ 兜底 | Elvis 运算符在 `age` 为 `null` 时返回 `0`；Bob 变 0 → **Alice 赢** | `it.age ?: 0` |

> [!warning] 易错点：`maxBy` 的 lambda 与 `it`
> 传给 `maxBy` 的 lambda 只接收**一个参数**，默认隐式命名为 **`it`**（当然你也可以给它指定别的名字）。
> 另外要注意：**`Int?` 不可直接参与比较**，所以必须先用 `?:` 兜底成非空的 `Int`——这不是「可有可无的好习惯」，而是**类型系统强制**的。

> [!warning] 易错点：Bob 拿到的是 `null` 而不是 `0`
> `Person("Bob")` 走的是 `age` 的**默认值 `null`**。真正让 age 变 0 的是后面的 Elvis 运算符。
> 换句话说：**默认值 = null，兜底值 = 0，两者发生在不同阶段**，别混为一谈。

> [!tip] 自己跑一遍
> 原文给的最简方式：打开 **<https://play.kotlinlang.org/>**，粘进去，点 **Run**，代码就会被执行。
> 原文结语总结寄托：`We hope that soon you'll see such code in your own projects, not only in this book.`

> [!tip] 本节到下一节的衔接
> [[可空类型]] 在本书被反复铺垫：p32 的 `Listing 1.1` 是 `Int?`，本节末再次预告会在 **section 1.4.3** 回头、**chapter 7** 详述并对比其他语言的 null 方案。
> 复习时把这三处串成一条线：**1.1 → 1.2.2 → 1.4.3 → Ch.7**。

---

#### 1.2 Kotlin 的主要特质 Kotlin's primary traits（p34）

> [!abstract] 本节主线
> **Kotlin 是一门多范式（multiparadigm）语言**。原文给出的四条画像：
>
> | 性质 | 原文表述 | 直接后果 |
> |---|---|---|
> | **多范式 multiparadigm** | 结合面向对象 + 函数式语言的思想 | 写出优雅代码，使用更多强有力的抽象 |
> | **静态类型 statically typed** | many errors can be caught **at compile time** instead of at run time | 提前暴露错误 |
> | **强大的异步写法** | provides a powerful way to write asynchronous code | 对许多开发领域都很重要 |
> | **目标广泛** | 应用场景覆盖广 | 见 1.2.1 |

> [!tip] 本节的行文顺序（按此顺序默背最顺）
> **先看 Kotlin 能做什么（1.2.1 应用场景）→ 再看它作为语言的品质（1.2.2 静态类型 → 1.2.3 多范式 → 1.2.4 协程 → 1.2.5 开源）**。
> 原文在 1.2 开头说得很直白：看完这几句短描述，你可能已经对 Kotlin 是什么类型的语言有了直觉；接下来就是**逐条放大这些 key attributes**。

---

##### 1.2.1 Kotlin 的应用场景：Android、服务端，任何 Java 能跑的地方，以及更远处（p34-35）

> [!abstract] 本节主线
> Kotlin 的目标**相当宽**（target is quite broad）：它**不聚焦单一问题域**，也不针对软件开发者面临的某一类特定挑战；而是给开发过程中出现的所有任务提供 **across-the-board（全面的）生产力提升**，并与支撑特定领域或编程范式的库保持 excellent 级别的集成。

**常见的 Kotlin 使用场景（原文枚举）**：

| 场景 | 具体形态 |
|---|---|
| 移动应用 | Building mobile applications that run on **Android** devices |
| 服务端代码 | Building **server-side code**（典型就是 Web 应用的后端 backends） |

> [!note] 关键结论：最初目标 = 「所有 Java 能用的地方」都要能用 Kotlin
> Kotlin 的初始目标是提供一个 **更简洁、更 productive、更安全** 的 Java 替代品，且 **suitable in all contexts Java can be used**。
> 环境跨度极宽：**从小型边缘设备（small edge devices）到最大的数据中心（largest data centers）**。
> 在这些 use case 里 Kotlin 都 fit perfectly，开发者能用 **less code、fewer annoyances** 完成工作。

> [!note] 关键结论：[[Kotlin Multiplatform]] 是「不止于 JVM」的出口
> - 用 Kotlin Multiplatform 可以创建**跨平台应用**：**desktop、iOS、Android —— 甚至在浏览器里运行 Kotlin**。
> - 其他 Kotlin 应用的详细信息见官网 <https://kotl.in/>。
> - **本书范围声明（务必记住）**：本书聚焦 **语言本身** 与 **JVM target 的复杂性**；其他平台的应用需要看官网资料。

> [!warning] 易错点：分清「Kotlin 的目标平台」和「本书的范围」
> 本书**不是** Kotlin Multiplatform 教程。遇到 iOS / 浏览器 / desktop 相关 API 问题时，原文的立场是「超出本书范围，去官网」。复习时不要把跨平台 API 当成必考内容，但 **"Kotlin 能编译到哪些目标"** 本身要答得出来：**JVM、Android、iOS/desktop（Native）、浏览器（JS/Wasm 方向由 Multiplatform 承载）**。

---

##### 1.2.2 静态类型让 Kotlin 高性能、可靠、可维护 Static typing makes Kotlin performant, reliable, and maintainable（p35-36）

> [!abstract] 本节主线
> 静态类型语言在性能、可靠性、可维护性、工具支持上的优势，全部源自一条：**程序中每个表达式的类型在编译期已知**。

**静态类型的核心机制**：

| 环节 | 原文定义 | 落到具体行为 |
|---|---|---|
| key advantage | the type of **every expression** in a program is **known at compile time** | 编译期知道每个表达式的类型 |
| 编译器能力 | Kotlin compiler can validate that the **methods and fields** you're trying to access on an object **actually exist** | 访问不存在的成员 → 编译失败 |
| 消除的错误类别 | rather than **crash at run time**，字段缺失或函数调用返回类型不符预期时，**你会在编译期看到这些问题** | 更早修复（earlier in the development cycle） |

**静态类型的四大收益（逐条背诵）**：

| 收益 | 原文定义 | 具体机制 |
|---|---|---|
| **Performance** 性能 | Calling methods is faster | **无需在运行期决定该调用哪个方法**（no need to determine which method needs to be called at run time） |
| **Reliability** 可靠性 | The compiler uses types to verify the **consistency** of the program | fewer chances for crashes at run time |
| **Maintainability** 可维护性 | Working with unfamiliar code is easier | 因为你能**看到代码在操作什么类型** |
| **Tool support** 工具支持 | Static typing enables ... | **可靠的重构（reliable refactorings）、精确的代码补全（precise code completion）** 及其他 IDE 功能 |

> [!note] 对比：动态类型语言（Python / JavaScript）
> 动态语言允许定义**能存储或返回任意类型数据**的变量与函数，并**在运行期解析（resolve）方法与字段引用**。
>
> | 维度 | 动态类型（Python / JS） | 静态类型（Kotlin） |
> |---|---|---|
> | 代码长度 | **shorter code** | 需写类型（但被推断抵消） |
> | 数据结构灵活性 | **greater flexibility** | 受类型约束 |
> | 拼错的字段名 | 编译期**检测不出** | 编译期报错 |
> | 传给函数的非法参数 | 编译期**检测不出** | 编译期报错 |
> | 后果 | 上述问题 leads to **run-time errors** | 开发周期更早被发现修复 |

> [!warning] 反直觉点：「每个表达式的类型编译期已知」≠「每个变量都要手写类型」
> 原文明确把这两件事分开：**type of every expression needs to be known at compile time**，但 **Kotlin doesn't require you to specify the type of every variable explicitly**。
> 多数情况下，变量类型可以**从上下文自动判定**，因此**允许省略类型声明**。

**类型推导的最简例子（p35，代码原样保留）**：

```kotlin
val x: Int = 1    ❶
val y = 1         ❷
❶ You can specify the variable type explicitly.
❷ But often, you don't have specify it.
```

> [!note] 关键考点：[[类型推断]] type inference
> 声明变量时，**因为它用整数值初始化，Kotlin 自动判定其类型为 `Int`**。
> 编译器从上下文判定类型的能力就叫 **type inference**。
> 它带来的直接效果是：**静态类型附带的大部分啰嗦消失了**（most of the extra verbosity associated with static typing disappears）。

> [!note] p36 追加：Java 开发者的迁移体验
> - 细看 Kotlin 类型系统，你会发现**许多在其他面向对象语言里熟悉的概念**：例如 **类与接口（classes and interfaces）工作方式如你所料**。
> - 如果你恰好是 **Java 开发者**，知识迁移**尤其容易**，**包括 [[泛型]]（generics）这类主题**。
> - 可能让你眼前一亮（stand out）的是 Kotlin 对 **[[可空类型]] nullable types** 的支持：在编译期检测出可能的空指针异常，而不是在运行期以崩溃的形式体验它们 → 见 **1.4.3**，详述见 **Ch.7**（还会对比你可能熟悉的其他 null 方案）。
> - Kotlin 类型系统还有 **first-class 的 [[函数类型]] function types** 支持 → 下一节据此展开函数式。

> [!warning] 原文笔误（照录，不做修饰）
> 上面代码 ❷ 的英文注解原文为 `But often, you don't have specify it.` —— **缺了 to**（规范写法应为 `don't have to specify it`）。语义清楚，属原书小笔误。

---

##### 1.2.3 函数式 + 面向对象的结合让 Kotlin 既安全又灵活（p36-37）

> [!abstract] 本节主线
> 作为多范式语言，Kotlin 把**面向对象**方法与**函数式编程风格**结合起来。理解本节的关键是三件事：**函数式三大概念 → 三大收益 → Kotlin 提供的五类支撑特性**。

**第一层：函数式编程的三大关键概念（务必原句背）**：

| 概念 | 原文定义 | 在 Kotlin 里的样子 |
|---|---|---|
| **First-class functions** 一等函数 | You work with functions（pieces of behavior）**as values**——可以存在变量里、作为参数传入、或从别的函数返回 | [[函数类型]] / [[高阶函数]] |
| **Immutability** 不可变性 | You work with **immutable objects**，guarantees their state **can't change after their creation** | `val`、只读集合、`data class` |
| **No side effects** 无副作用 | You write **pure functions**：给定相同输入返回相同结果，且**不修改其他对象的状态、不与外部世界交互** | 便于测试与推理 |

**第二层：函数式风格的三大收益**：

| # | 收益 | 原文论证链 |
|---|---|---|
| ① | **Conciseness 简洁** | 相比命令式写法，函数式代码更 elegant 与 succinct：不用 **mutating variables + loops + conditional branching**，而是用 functions as values 获得**更强的抽象能力** |
| ② | **Avoid duplication 消除重复** | 若有相似代码片段做相似任务、只在小细节上不同 → 抽出公共部分成函数，把不同部分作为参数传入；**这些参数本身可能就是函数**，Kotlin 用简洁的 [[lambda 表达式]] 语法表达 |
| ③ | **Safe concurrency 安全并发** | 多线程程序最大的错误来源之一：**多个 actor（常为多个线程）在缺乏恰当同步的情况下修改同一份数据**。若使用**不可变数据结构 + 纯函数**，就能确定这类不安全修改不会发生，也**不必设计复杂的同步方案** |

> [!note] 第三层收益（p37，跨页承接）：**Easier testing 更易测试**
> - **Functions without side effects can be tested in isolation**，无需大量 setup 代码去构造它们依赖的整个环境。
> - 当函数不与外部世界交互时，你也更容易**推理代码、验证行为**，而不必时刻在脑中维护一个更大更复杂的系统。

> [!note] 关键结论：不是「所有语言都能轻松写函数式」
> 原文的态度很务实：**函数式风格原则上可以在很多语言里用**，且它的很多部分被倡导为良好编程风格；**但并非所有语言都提供了能让你 effortless 使用它的语法与库支持**。
> Kotlin **从一开始就（from the get-go）** 提供了丰富特性支撑函数式。

**Kotlin 支撑函数式的五类特性（p37，逐条背诵）**：

| # | 特性（英文原文） | 作用 |
|---|---|---|
| 1 | **Function types** | 允许函数**接收函数作参数**或**返回函数** |
| 2 | **Lambda expressions** | 让你以**最小样板（minimum boilerplate）** 传递代码块 |
| 3 | **Member references** 成员引用 | 允许把函数当值用，例如**直接作为参数传递** |
| 4 | **Data classes** | 提供简洁语法创建**持有不可变数据**的类 |
| 5 | **Standard library APIs** | 标准库里丰富的 API，用于以**函数式风格**操作对象与集合 |

**链式操作示例（p37，代码原样保留）**：

```kotlin
messages
    .filter { it.body.isNotBlank() && !it.isRead }
    .map(Message::sender)
    .distinct()
    .sortedBy(Sender::name)
```

这个链条要解决的问题（原文题面）：给定一段 `messages` 序列，找出 **「all unique senders of non-empty unread messages sorted by their names」** —— 即**所有非空未读消息的、去重后按名字排序的发送者**。

| 环节 | 调用 | 使用的机制 |
|---|---|---|
| 筛 | `.filter { it.body.isNotBlank() && !it.isRead }` | lambda 表达式，隐式参数 `it` |
| 变换 | `.map(Message::sender)` | **成员引用 member reference** |
| 去重 | `.distinct()` | 标准库集合函数 |
| 排序 | `.sortedBy(Sender::name)` | 标准库函数 + **成员引用** |

> [!tip] 记忆点：这一小段里有「两种 lambda 替代写法」
> `filter` 用的是 lambda 表达式花括号；`map` / `sortedBy` 用的是 **`Message::sender`、`Sender::name` 成员引用**。
> 二者都是把「一段行为」当值传出去，效果等价、写法不同——见到 `::` 就应想到 member reference。

> [!note] 关键结论：可以混用，不必二选一（p37 原文收尾）
> Kotlin 允许你**同时使用面向对象与函数式两种手段**，选最适合当前问题的工具：**你拥有 Kotlin 里函数式编程的全部威力，而当你需要时，也可以使用可变数据、写有副作用的函数，并且无需跳过任何额外的圈（without jumping through extra hoops）**。
> 同时，使用基于**接口与类继承体系**的框架，也**和你预期的一样容易**。

> [!info] 建议在 p37 脑内重建的「概念图」
> 本节没有正式 Figure，但可以用一张心智图串起来：**一等函数 / 不可变 / 无副作用（三大概念）→ 简洁 / 无重复 / 安全并发 / 易测试（四大收益）→ 函数类型 / lambda / 成员引用 / data class / 标准库（五项支撑）**。

---

##### 1.2.4 协程让并发与异步代码变得自然、结构化（p37-39）

> [!abstract] 本节主线
> Kotlin 用 **suspendable computations called coroutines**（可挂起计算）来解决并发与异步问题：**代码可以挂起（suspend）执行，并在之后某个时点恢复（resume）工作**。

**为什么躲不开并发（p37-38 原文列举的三类场景）**：

| 场景 | 并发需求 |
|---|---|
| 长时间计算在后台跑 | **UI 需要保持响应**（User interfaces need to remain responsive） |
| 与互联网服务交互 | 应用常常**同时发出多个请求**（make more than one request at a time） |
| 服务端 | 即便某个请求耗时远超平常，也要**持续处理进来的请求**（keep serving incoming requests） |

> [!note] 关键结论：并发方案谱系
> 历史上有很多种并发途径：**threads、callbacks、futures、promises、reactive extensions，等等**。
> Kotlin 的选择是 **[[协程]] coroutines**。

**示例一：顺序写异步（p38，代码原样保留）**：

```kotlin
suspend fun processUser(credentials: Credentials) {
    val user = authenticate(credentials)                       ❶
    val data = loadUserData(user)                              ❷
    val profilePicture = loadImage(data.imageID)               ❸
    // ...
}
 
suspend fun authenticate(c: Credentials): User { /* ... */ }   ❹
suspend fun loadUserData(u: User): Data { /* ... */ }
suspend fun loadImage(id: Int): Image { /* ... */ }
❶ Even long-running operations . . .
❷ . . . can be specified sequentially, top down . . .
❸ . . . without blocking the application.
❹ The suspend keyword makes it possible.
```

> [!note] 关键机制：`suspend` 到底发生了什么
> - 网络请求可能**耗时任意长**。每次网络请求执行时，`processUser` 函数的执行在等待结果期间被 **suspended（挂起）**。
> - 但**这段代码所在的线程（进而整个应用）并未被阻塞（isn't blocked）**：等待 `processUser` 结果期间，线程可以去干别的事，比如响应用户输入。
> - **`suspend` 关键字使这一切成为可能**。挂起函数的细节见 **section 14.1**（全文第三部分的 Ch.14 起）。

> [!warning] 对比：三种写法的代价（原文在 p38 的结论）
> | 写法 | 结果 |
> |---|---|
> | 命令式地一个个调用、顺序写、**但是不挂起** | **会使底层线程阻塞**——你没法这样顺序写而不阻塞线程 |
> | **callbacks / reactive streams** | 这样简单的连续逻辑会**变得复杂得多**（much more complicated） |
> | **Kotlin 挂起函数**（本例） | 保持**自上而下的顺序写法**，同时**不阻塞应用** |

**示例二：并发加载两张图片后合成（p38-39，代码原样保留；注意代码块跨页）**：

```kotlin
suspend fun loadAndOverlay(first: String, second: String): Image =
    coroutineScope {
        val firstDeferred = async { loadImage(first) }                  ❶
        val secondDeferred = async { loadImage(second) }                ❷
        combineImages(firstDeferred.await(), secondDeferred.await())    ❸
    }
❶ Starts loading the first image in a new coroutine
❷ Starts loading the second image in yet another coroutine
❸ When both images are loaded, it overlays them and returns the resulting image.
```

| 环节 | 元素 | 要点 |
|---|---|---|
| 启动 1 | `async { loadImage(first) }` | 在**新的协程**里开始加载第一张图 |
| 启动 2 | `async { loadImage(second) }` | 在**又一个协程**里开始加载第二张图 |
| 等待合成 | `firstDeferred.await()` / `secondDeferred.await()` | 两张都加载完才 `combineImages`（例如一张叠在另一张上）并返回结果 |
| `async` 出处 | section **14.6.3** | 本书后续详述 |

> [!note] 关键考点：[[结构化并发]] structured concurrency（p39）
> - 主题章节：**chapter 15**。
> - 作用：**帮你管理协程的生命周期（manage the lifetime of your coroutines）**。
> - 本例中两个加载过程**以结构化的方式启动（来自同一个 [[协程作用域]] coroutine scope）**；这保证：**如果其中一个加载失败，另一个会被自动取消（automatically canceled）**。

> [!note] 关键结论：协程很轻 + 与 [[Flow]] 配合
> - **Very lightweight abstraction**：可以启动 **millions 个并发作业**（millions of concurrent jobs）而**没有显著性能损耗**。
> - 与 **cold and hot flows**（冷流/热流，详见 **chapter 16**）这类抽象结合，Kotlin 协程成为构建并发应用的强力工具。
> - **全书第三部分（Part 3）整块**用于学习协程的方方面面（ins and outs），以及如何最好地把它们应用到你的用例里。

> [!info] 本节涉及的三处跨章索引（复习时按图索骥）
> | 主题 | 位置 |
> |---|---|
> | 挂起函数细节 suspending functions | section **14.1** |
> | `async` 详解 | section **14.6.3** |
> | 结构化并发 | **chapter 15** |
> | 冷流与热流 cold/hot flows | **chapter 16** |

---

##### 1.2.5 Kotlin 可用于任何目的：免费、开源、开放贡献（p39-40）

> [!abstract] 本节主线
> Kotlin 语言（含**编译器、库与所有相关工具链**）**完全开源、免费用于任何用途**。许可为 **Apache 2**，开发过程在 **GitHub** 上公开进行。

| 事实项 | 原文数值 / 内容 |
|---|---|
| 许可 | **Apache 2 license** |
| 仓库 | **<http://github.com/jetbrains/kotlin>** |
| 范围 | language + **compiler** + **libraries** + **all related tooling**，entirely open source and free |

**参与 Kotlin 及其社区发展的四种方式**：

| # | 方式 | 原文描述 |
|---|---|---|
| 1 | **代码贡献** | 项目欢迎针对 **Kotlin 编译器及其相关工具链**的新特性与修复的代码贡献（code contributions） |
| 2 | **提 bug 与反馈** | By providing **bug reports and feedback**，你可以改善所有人使用 Kotlin 开发的体验 |
| 3 | **参与语言特性讨论** | 潜在的新语言特性会在 **Kotlin community** 里被**充分讨论（discussed at length）**，像你这样的 Kotlin 开发者的意见在推动语言演进（driving forward and evolving the language）中**扮演重要角色** |
| 4 | **选择开源 IDE** | 开发 Kotlin 应用有多个开源 IDE 可选 |

> [!note] 关键考点：官方支持的 IDE 清单（p39-40）
> - **IntelliJ IDEA Community Edition** —— fully supported（开源免费）
> - **Android Studio** —— fully supported（开源免费）
> - **IntelliJ IDEA Ultimate** —— 原文括号补一句：**Of course, IntelliJ IDEA Ultimate works as well.**

> [!tip] 过渡句
> 原文在 1.2.5 结尾说：**Now that you understand what kind of language Kotlin is, let's see how the benefits of Kotlin work in specific practical applications.** —— 由此进入 **1.3「实践中的落地领域」**。

---

#### 1.3 Kotlin 的常见应用领域 Areas in which Kotlin is often used（p39-40）

> [!abstract] 本节主线
> 如前所述（p32、1.2.1），Kotlin 的两个主要应用领域是 **server-side（服务端）** 与 **Android 开发**。本节**依次（in turn）**考察这两个领域，回答「为什么 Kotlin 适合它们」。

| 领域 | 小节 | 页码 | 本篇是否覆盖 |
|---|---|---|---|
| 服务端 | 1.3.1 Powering backends | p40-42 | ✅ 本篇覆盖 |
| Android | （紧随服务端之后） | p42 之后 | ❌ 超出本篇语料范围（属 p43 以后片段） |

> [!warning] 本篇边界说明（如实标注，不脑补）
> 前半篇（p31-42，21 页语料）在 **1.3.1 服务端** 末尾、p42 页面底部结束，**未包含 Android 小节**。
> 因此本文件不涉及 Android 的具体内容；后续内容见配套的另一篇笔记《第1章 Kotlin 是什么与为什么（2）》（p43-53）。

---

##### 1.3.1 驱动后端：用 Kotlin 做服务端开发 Powering backends: Server-side development（p40-42）

> [!abstract] 本节主线
> 服务端编程是个**相当宽泛的概念（fairly broad concept）**。原文用了三条理由论证 Kotlin 在这类场景里如鱼得水：**（1）JVM 积累深厚 → （2）Kotlin 与 Java 无缝互操作 → （3）类型系统带来更强可靠性**；并给出 [[Spring]] 与 [[Ktor]]（外加 http4k）两个具体落点。

**第一步：服务端编程涵盖哪些应用形态（p40 列举，并说 much more）**：

| 形态 | 原文描述 | 典型协议 / 数据格式 |
|---|---|---|
| Web 应用 | return **HTML pages** to a browser | HTTP + HTML |
| 移动 / 单页应用的后端 | Backends for mobile or single-page applications that **expose a JSON API over HTTP** | HTTP + JSON |
| 微服务 | Microservices that communicate with other microservices over an **RPC protocol or message bus** | RPC / message bus |

**第二步：为什么「无缝互操作」在这里特别值钱（p40）**：

| 观察 | 原文论证 |
|---|---|
| JVM 生态年限 | 开发者已经在 **JVM** 上构建这类应用**很多年**，积累了**庞大的框架与技术栈**（a huge stack of frameworks and technologies） |
| 项目不是从零开始 | 这类应用**通常不是孤立开发或从头起步**：几乎总有**一个正在被扩展、改进或替换的既有系统**，新代码必须与**可能写于多年前**的既有部分集成 |
| Kotlin 的位置 | 在这种环境下，Kotlin 尤其受益于它与既有 Java 代码的 **seamless interoperability（无缝互操作）** |
| 迁移成本 | 无论你是**编写新组件**还是**把既有服务代码迁移到 Kotlin**，Kotlin 都能 fit right in；当你需要**在 Kotlin 里继承 Java 类**，或以某种方式**给类的字段与方法加注解**时，**都不会遇到麻烦** |
| 收益 | 系统代码会变得 **more compact（更紧凑）、more reliable（更可靠）、easier to maintain（更易维护）** |

> [!note] 关键结论：第二个大优势 —— **Better reliability（更强可靠性）**
> Kotlin 的类型系统对 **null 值有精确追踪（precise tracking of null values）**，使 **NPE 问题不再那么紧迫（much less pressing）**。
> **关键句**：*Most of the code that would lead to a `NullPointerException` at run time in Java **fails to compile in Kotlin*** —— 由此确保**在应用进入生产环境之前**你就修掉了这个错误。

**第三步：[[Spring]] 的支持（p40-41）**：

> [!note] Spring 的两层支持
> - 现代框架（如 Spring，**<https://spring.io/>**）提供 **out of the box 的 first-class Kotlin 支持**。
> - 除了无缝互操作，这些框架还包含**额外的扩展（additional extensions）**，并使用各种技巧，让人感觉它们**仿佛从一开始就是为 Kotlin 设计的**（as if they were designed for Kotlin in the first place）。

**Listing 1.2 Writing Spring Boot applications in Kotlin（p40-41，代码原样保留；注意代码块跨页）**：

```kotlin
@SpringBootApplication                               ❶
class DemoApplication
 
fun main(args: Array<String>) {
    runApplication<DemoApplication>(*args)
}
 
@RestController
class GreetingResource {
    @GetMapping
    fun index(): List<Greeting> = listOf(            ❷
        Greeting(1, "Hello!"),
        Greeting(2, "Bonjour!"),
        Greeting(3, "Guten Tag!"),
    )
}
 
data class Greeting(val id: Int, val text: String)   ❷
❶ Use framework functionality like annotations . . .
❷ . . . while using the expressive power of Kotlin.
```

| 要素 | 说明 |
|---|---|
| 功能 | 一个简单的 **Spring Boot** 应用，把一组 `Greeting` 对象（**由一个 ID 与一段文本组成**）以 **JSON via HTTP** 提供出去 |
| 注解 | `@SpringBootApplication`、`@RestController`、`@GetMapping` —— **与 Java 里用的一模一样**，Spring 的概念**直接迁移到 Kotlin** |
| Kotlin 表现力 | `listOf(...)` + 尾随逗号 + 表达式体函数 `fun index(): List<Greeting> = listOf(...)` + `data class Greeting` |

> [!info] 建议复习原书图表：**第 40-41 页 - Figure 1.1**
> 原文图注：**Figure 1.1 By combining Kotlin with industry-proven frameworks, like Spring, writing an application that serves JSON via HTTP only takes two dozen lines of code.**
> 核心结论：**「把 Kotlin 与产业验证过的框架（如 Spring）结合」的效果是量化的**——一个能通过 HTTP 提供 JSON 的应用，**只要两打代码（two dozen lines，约 24 行）** 就能写出来。复习时要能把这个结论和 `Listing 1.2` 对上号。

> [!tip] 延伸资料
> 想看更多 Spring + Kotlin 的信息，原文指向 Kotlin 或 Spring 官网：<https://kotlinlang.org/docs/jvm-get-started-spring-boot.html>。

**第四步：自有的 Kotlin 库生态 —— [[Ktor]]（p42）**：

| 事实项 | 原文内容 |
|---|---|
| 定位 | **Kotlin 自有且不断成长的库生态**（ever-growing ecosystem of its own libraries），包含服务端框架 |
| 代表 | **Ktor（<https://ktor.io/>）** —— 一个 JetBrains 建造的 **connected applications framework** |
| 用途 | 构建**服务端应用**，并在 **client 与 mobile 应用**里**发起网络请求** |
| 实战背书 | 支撑 **JetBrains Space**（<https://jetbrains.space>）与 **Toolbox**（<https://jetbrains.com/toolbox>）产品；被 **Adobe** 等公司采用 |

> [!note] 关键结论：Ktor 作为纯 Kotlin 框架的价值
> Ktor **充分利用（makes full use of）语言的能力**。最显著的体现：**它定义了一个定制的 [[DSL]]（domain-specific language）来声明 HTTP 请求如何在应用里被路由**。
> 你**不是用注解或 XML 文件配置应用**，而是用 Ktor 的 DSL 配置服务端路由——其中的构造**看起来像是 Kotlin 语言的一部分**，但对框架而言完全是自定义的。
> **自己动手写这种 DSL 的方法在第 13 章教给你。**（原文明示：something you'll learn how to do yourself in chapter 13）

**Listing 1.3 A Ktor app uses a DSL to route HTTP requests（p42，代码原样保留）**：

```kotlin
fun main() {
    embeddedServer(Netty, port = 8000) {
        routing {                                     ❶
            get ("/world") {                          ❷
                call.respondText("Hello, world!")
            }
            route("/greet") {
                get { /* . . . */ }
                post("/{entityId}") { /* . . . */ }   ❸
            }
        }
    }.start(wait = true)
}
❶ Defines how Ktor handles incoming HTTP requests . . .
❷ . . . using a DSL that looks like it is built-in Kotlin functionality . . .
❸ . . . and that is easily composable
```

| 路由 | DSL 构造 | 说明 |
|---|---|---|
| `/world` | `get("/world") { ... }` | GET，返回 `"Hello, world!"` |
| `/greet` | `route("/greet") { get { ... } }` | 嵌套 `get` |
| `/greet/{entityId}` | `post("/{entityId}") { ... }` | POST，带路径参数 `{entityId}` |
| 服务器 | `embeddedServer(Netty, port = 8000) { ... }.start(wait = true)` | 使用 **Netty** 引擎，端口 **8000** |

> [!note] 关键考点：[[DSL]] 用在哪儿
> DSL 灵活地结合了 Kotlin 的语言特性，常用于三类任务：**配置（configuration）；复杂对象的构造（construction of complex objects）；对象关系映射（ORM，object-relational mapping）——把对象翻译成数据库表示以及反向翻译**。

> [!note] 第五步：其他 Kotlin 服务端框架 —— http4k（p42 末）
> - **http4k（<https://http4k.org/>）**：**强烈拥抱（strongly embrace）Kotlin 代码的函数式本质**，为**请求与响应**提供**简单且统一的抽象**。
> - 一句话总结（原文收尾）：无论你是要为下一个大项目找一个**久经考验的产业标准框架（battle-tested industry standard framework）**，还是为下一个微服务找一个**轻量框架（lightweight framework）**，都可以放心——**Kotlin 庞大的生态里有一个框架正等着你**。

> [!warning] 易错点：别混淆三种框架的「Kotlin 化」路线
> | 框架 | 出身 | Kotlin 化方式 | 关键名字 |
> |---|---|---|---|
> | **[[Spring]]** | Java 生态的事实标准 | 保留注解体系 + 加 Kotlin 扩展，做到 out of the box 支持 | `@SpringBootApplication` / `@RestController` / `@GetMapping` |
> | **[[Ktor]]** | JetBrains 自家、纯 Kotlin | 用**自定义 DSL** 替代注解 / XML | `embeddedServer` / `routing` / `get` / `post` / `route` |
> | **http4k** | Kotlin | 走**函数式**路线，统一 request/response 抽象 | — |

---

## 本篇小结（速查）

| 维度 | 结论（合上书要能复述） |
|---|---|
| 语言定位 | JVM 及更远处；通用、**concise / safe / pragmatic**；origin as **a better Java** |
| 类型系统 | [[静态类型]] + [[类型推断]]；[[可空类型]] 在编译期挡住 NPE；first-class [[函数类型]] |
| 范式 | multiparadigm：面向对象 + 函数式可混用，无需额外 hoop |
| 并发 | [[协程]] + [[挂起函数]] 保持顺序写法不阻塞；`async/await` 做并发；[[结构化并发]] 管生命周期；可起百万级 job |
| 许可 / 工具 | **Apache 2**、GitHub 开源、**IntelliJ IDEA CE / Android Studio** 免费且 fully supported |
| 服务端 | [[Spring]]（two dozen lines 出 JSON API）与 [[Ktor]]（[[DSL]] 路由，第 13 章教你自己写） |

---

---


> [!abstract] 本篇主线（p43-53）
> 本篇是第 1 章的**后半段**，承接前半篇（p31-42，写到 1.3.1 服务端为止）。主线是「**落地 → 哲学 → 工具**」三段式：
> 1. **1.3.2 Android（p43-44）** —— Android 已经 **Kotlin first**：2017 官方支持 → 2019 成为**新建应用的默认选择**；[^1] 收益用**一个量化数字**钉住：Google Home App 改用 Kotlin 后 **NPE 崩溃下降 30%**。
> 2. **1.3.3 多平台（p44-45）** —— 除 [[Java 虚拟机]] 外还有三大目标：**JS**、**[[Kotlin/Native]]**、**[[Kotlin/Wasm]]**；共享代码的机制叫 **[[expect/actual]]**，用来避免「**最低公分母**」困境。
> 3. **1.4 Kotlin 的设计哲学（p45-49）** —— 四个形容词，一字不差要背：**pragmatic（务实）、concise（简洁）、safe（安全）、interoperable（可互操作）**。这是本章**最核心的答题点**。
> 4. **1.5 Kotlin 工具链（p49-53）** —— 在线 playground、**IDEA / Android Studio 插件**、**Java-to-Kotlin converter**；以及**编译流程**（`kotlinc` 两条命令、`-include-runtime`、`[[Kotlin 运行时]]` vs `[[Kotlin 标准库]]`、[[Gradle]] / [[Maven]]）。
> 5. **Summary（p52-53）** —— 11 条官方总结，等于本章的**<｜hy_place▁holder▁no▁813｜>式答案**。
>
> **一句话记忆**：Kotlin 的取舍哲学是「**用最小的标注成本换最大的安全收益**」——最典型证据是「标记一个类型可空只要**一个字符**：末尾的问号」。

[^1]: 原文时间线：2017 年 Android 开始**官方支持** Kotlin 作为写应用的语言；仅 2 年后的 **2019 年**，在开发者大量正面反馈之后，Android 变成 **Kotlin first**，使其成为新建应用的默认选择。

> [!tip] 复习路线建议
> - 本篇的**必背三块**：① 1.4 的四个形容词及其各自论据；② 1.4.3 的两个代码示例（`String?` 编译失败、`is` 智能转换）；③ 1.5.2 的两条命令与「运行时 vs 标准库」的区别。
> - 本篇与前半篇是**同一个 1.3 节的两半**：1.3.1 服务端在前半篇，1.3.2 / 1.3.3 在本篇。复习时请按文档顺序把前后两半连起来看。
> - 全部 URL 都收录在下文的表格里，不要自己编造链接。

---

## 后半篇结构概览（p43-53）
| 编号 | 小节标题 | 页码 | 一句话核心 |
|---|---|---|---|
| 1.3.2 | Mobile Development: Android is Kotlin first | p43-44 | 2017 支持 / 2019 Kotlin first；NPE 崩溃降 30% |
| 1.3.3 | Multiplatform | p44-45 | JS / Native / Wasm 三大额外目标 + `expect/actual` |
| 1.4 | The philosophy of Kotlin | p45 | pragmatic / concise / safe / interoperable |
| 1.4.1 | Kotlin is a pragmatic language | p45 | 非研究型语言；新特性长期 experimental；工具与编译器同步开发 |
| 1.4.2 | Kotlin is concise | p45-46 | 读代码的时间 > 写代码；省略样板，但**不许自定义运算符** |
| 1.4.3 | Kotlin is safe | p46-48 | 消灭 NPE（`String?`）、消灭 ClassCastException（`is` + [[智能转换]]）；`val` 与不可变类 |
| 1.4.4 | Kotlin is interoperable | p48-49 | 双向互操作；集合直接用 Java 类扩展；IDE 跨语言导航/调试/重构 |
| 1.5 | Using the Kotlin tools | p49 | 环境搭建与编译运行总览 |
| 1.5.1 | Setting up and running the Kotlin code | p49-50 | playground / IDEA 插件 / Java-to-Kotlin converter |
| 1.5.2 | Compiling Kotlin code | p50-52 | 4 类编译目标；Kotlin/JVM 构建流程；Figure 1.3 |
| — | Summary（章末总结） | p52-53 | 11 条结论 |

---

## 第 1 章 Kotlin：是什么、为什么（承接 p32-42）

> [!abstract] 承接说明
> 本篇从 **1.3.2** 起步，**1.3 本身的导言（p40）在前半篇**。1.3 的立论是：Kotlin 的两个主要应用领域是**服务端**与 **Android**，本节依次考察它们为什么适合 Kotlin。

### 1.3.2 移动开发：Android is Kotlin first（p43-44）

> [!abstract] 本节主线
> 世界上使用最多的移动操作系统 Android，**2017 年**开始官方支持 Kotlin 作为构建应用的语言；**2019 年**成为 **Kotlin first** —— Kotlin 成为**新建应用的默认选择**。此后 Google 的开发工具、**Jetpack 库**、**samples、文档、培训内容**都**主要聚焦 Kotlin**。

**时间线与配套资源（原文事实罗列）**：

| 时间 | 事件 |
|---|---|
| **2017** | Android 开始 **officially supporting Kotlin** 作为构建 App 的语言 |
| **2019**（仅 2 年后） | 在开发者大量正面反馈后，Android 变成 **Kotlin first**，Kotlin 成为**新 App 的默认选择** |
| 此后至今 | Google 开发工具、**Jetpack 库**、samples、documentation、training content **primarily focus on Kotlin** |

**官方资源清单（原文给出 URL）**：

| 资源 | URL | 说明 |
|---|---|---|
| Jetpack libraries | <https://developer.android.com/jetpack> | Google 的开发库 |
| **Android KTX** | <https://developer.android.com/kotlin/ktx> | Android 团队构建，给**大量标准 Android API** 加上 **Kotlin-friendly adapters**，进一步改善体验 |
| **[[Jetpack Compose]]** | <https://developer.android.com/jetpack/compose> | 构建 Android 原生 UI 的工具包，**designed for Kotlin from the ground up** |

> [!note] 关键结论：为什么 Kotlin 适合移动应用
> 这类应用通常需要**快速交付（delivered quickly）**，同时要在**大量不同设备上保证可靠运行**。
> Kotlin 的语言特性让 Android 开发变成**更 productive、更愉悦**的体验；**常见的开发任务可以用少得多的代码完成（Common development tasks can be accomplished with much less code）**。

> [!note] 关键结论：Jetpack Compose 的三个「更」
> 原文原句：It **embraces Kotlin's language features** and gives you the ability to write **less, simpler, and easier-to-maintain** code when building the UI of your mobile applications.

**Jetpack Compose 示例（p43-44，代码原样保留；注意注解与批注跨页）**：

```kotlin
@Composable
fun MessageCard(modifier: Modifier, message: Message) {
    var isExpanded by remember { mutableStateOf(false) }          ❶
    Column(modifier.clickable { isExpanded = !isExpanded }) {     ❷
        Text(message.body)                                        ❸
        if (isExpanded) {                                         ❹
            MessageDetails(message)                               ❺
        }
    }
}
 
@Composable
fun MessageDetails(message: Message) { /* ... */ }
❶ Remembering whether the message card should be expanded
❷ Expands or hides the card details on click
❸ Composes a library function to show text
❹ Regular Kotlin syntax
❺ A custom composable function
```

| 批注 | 概念 | 复习要点 |
|---|---|---|
| ❶ | `var isExpanded by remember { mutableStateOf(false) }` | `by` 是**[[委托属性]]** 语法；`remember` 负责**跨重组记住状态**；初始 `false` |
| ❷ | `modifier.clickable { isExpanded = !isExpanded }` | trailing lambda 里**取反**切换展开态 |
| ❸ | `Text(message.body)` | 调用库提供的 composable 函数显示文本 |
| ❹ | `if (isExpanded) { ... }` | **regular Kotlin syntax** —— 普通 `if` 表达式就能做条件 UI |
| ❺ | `MessageDetails(message)` | **自定义的 composable 函数** |

> [!note] 关键结论：UI 可以完全用 Kotlin 写（p44 原文解释）
> - 你可以用 Kotlin 写**整个 UI**，并使用**普通 Kotlin 语法**，比如 **if 表达式或循环（loops）**。
> - 本例中：**只有当用户点击了卡片以得到展开视图时**，才显示代表额外细节的 UI 元素。
> - 你可以把代表 UI 不同部分的自定义逻辑**抽取成函数**（如 `MessageDetails`），从而得到更优雅的代码。

> [!note] 关键结论：可靠性收益是被量化过的
> - 在 Android 上拥抱 Kotlin 意味着 **more reliable code、fewer `NullPointerException`s**，以及**更少的 "Unfortunately, process has stopped." 提示**。
> - **具体数据**：Google 把 **Google Home app** 新特性的开发切换到 Kotlin 之后，**NPE 崩溃数量减少了 30%**。

> [!note] 关键结论：用 Kotlin 没有兼容性 / 性能代价（原文四个论据）
> | 关切点 | 原文回应 |
> |---|---|
> | 兼容性 | **fully compatible with Java 8 and above** |
> | 执行效率 | the code generated by the compiler is **executed efficiently** |
> | 包体积 | Kotlin 使用的 **runtime 相当小（fairly small）**，所以**不会出现编译后应用包体积的大幅增长** |
> | lambda 开销 | 使用 lambda 时，**许多 Kotlin 标准库函数会把它们 inline（内联）**；内联 lambda **保证不会创建新对象**，应用**不会因额外 GC 暂停而受损** |

> [!warning] 易错点：`inline` lambda 与 GC 的因果链
> 原文逻辑是：**标准库函数内联 lambda → 不产生新对象 → 没有额外 GC 暂停**。这是 Kotlin 在 Android 上「既有高级抽象又不掉性能」的关键论据，答题时要能顺着说出这**三层因果**，而不是只写一个「内联比较快」。

> [!tip] 一句话总结本节后半
> 原文收尾：**You'll benefit from all the cool new language features of Kotlin, and your users will still be able to run your application on their devices, even if they don't run the latest version of Android.** —— 新语法特性是编译期的事，用户的老设备照样能跑。

---

### 1.3.3 多平台：在 iOS、JVM、JS 及更远处共享业务逻辑、最小化重复劳动（p44-45）

> [!abstract] 本节主线
> Kotlin 也是一门**多平台（multiplatform）语言**。除 JVM 之外还支持以下目标：

**Kotlin 的三大额外编译目标（务必逐条复述）**：

| 目标 | 原文定义 | 能跑在哪 |
|---|---|---|
| **JavaScript** | It can be **compiled to JavaScript** | **浏览器**里运行 Kotlin 代码，以及 **Node.js** 这类 runtime |
| **[[Kotlin/Native]]** | 编译成 **native binaries（原生二进制）** | 以此靶向 **iOS** 及其他平台，产出 **self-contained programs（自包含程序）** |
| **[[Kotlin/Wasm]]** | 编译时该书写作时**仍在开发中**（still being developed at the time of writing） | 编译到 **[[WebAssembly]] binary instruction format**，跑在**现代浏览器与其他 runtime 内置的 WebAssembly 虚拟机**上 |

> [!note] 关键结论：[[expect/actual]] 机制
> - Kotlin 允许你**非常细粒度地**指定软件的哪些部分**在不同 target 之间共享**、哪些部分**有平台专属实现**。
> - 正因为这个控制非常 **fine-grained**，你可以 **mix and match（自由搭配）** 公共代码与平台专属代码的**最佳组合**。
> - 这个机制 Kotlin 称之为 **expect/actual**，让你**从 Kotlin 代码里利用平台专属功能**。

> [!info] 「最低公分母」问题（原文给的反面参照）
> 原文说 expect/actual **effectively mitigates（有效缓解）** 跨平台工具包常面对的经典问题：**targeting the lowest common denominator**——即**你被限制在所有目标平台都支持的那部分操作的子集里**。
> 核心结论：**Kotlin Multiplatform 的解法不是「取交集砍功能」，而是「共享该共享的、把差异化下沉到 actual 实现」**。

> [!note] 关键结论：两个典型共享场景
> | 场景 | 收益 |
> |---|---|
> | 同时面向 **Android 与 iOS** 的移动应用（a major use case） | 业务**逻辑只写一次**，却能在 iOS 与 Android 两个 target 上**以完全原生的方式使用**，甚至可以调用各自平台的 **API、工具包与能力** |
> | 服务端服务 ↔ 浏览器里的 JS 应用之间共享代码 | **减少重复劳动（reduce duplicate work）**、**保持校验逻辑同步（keep validation logic in sync）** 等 |

> [!tip] 超出本书范围，官方入口
> 想了解这些额外平台的细节、Kotlin 的代码共享与多平台编程支持，看 Kotlin 官网的 "Kotlin Multiplatform"：<https://kotlinlang.org/docs/multiplatform.html>。
> 原文在此处的过渡句：**Now that we've looked at a selection of things that make Kotlin great, let's examine Kotlin's philosophy — the main characteristics that distinguish Kotlin from other languages.**

---

### 1.4 Kotlin 的设计哲学 The philosophy of Kotlin（p45）

> [!abstract] 本节主线（本章最核心的答题点）
> 谈到 Kotlin，原文喜欢这样说：它是 **a pragmatic, concise, and safe language with a focus on interoperability**。
> 本节**逐个（look at each of them in turn）**解释这四个词的含义。**做题时被问「Kotlin 与其他语言的根本区别是什么」，答案就在这四个词里。**

| 关键词 | 一句话立场 | 小节 |
|---|---|---|
| **pragmatic 务实** | 解决实际问题的实用语言；不是研究型语言；不强制某种范式；极度重视工具 | 1.4.1 |
| **concise 简洁** | 语法清晰表达意图，**不用样板掩盖**；同时**不追求字符数最少** | 1.4.2 |
| **safe 安全** | 设计上阻止某些类别的错误；重点消灭 **NPE** 与 **ClassCastException** | 1.4.3 |
| **interoperable 可互操作** | 与 Java **双向**互操作；重用 Java 库；工具链支持混合语言工程 | 1.4.4 |

---

#### 1.4.1 Kotlin 是一门务实的语言（p45）

> [!abstract] 本节主线
> **pragmatic 的含义很简单：Kotlin 是一门为解决真实世界问题而设计的实用语言。** 从三个层面论证：**经验来源 → 非研究型 → 不强制范式 + 重视工具**。

**论据一：基于多年工业经验（p45）**：

| 论点 | 原文表述 |
|---|---|
| 设计来源 | Its design is based on **many years of industry experience creating large-scale systems** |
| 特性取舍 | its features are chosen to **address use cases encountered by many software developers** |
| 社区验证 | 全球开发者使用 Kotlin 已**大约十年（roughly a decade）**；他们**持续的反馈塑造了语言的每个发布版本** |
| 结论 | 这让作者有信心说：**Kotlin helps solve problems in real projects** |

**论据二：它不是一门研究型语言（Not a research language）**：

| 做法 | 原文表述 | 收益 |
|---|---|---|
| 借鉴成熟特性 | It **mostly relies on features and solutions that have already appeared in other programming languages and have proven to be successful** | **降低语言复杂度（reduces the complexity）**、**更容易学（relying on familiar concepts）** |
| 新特性长期实验 | When new features are introduced, they **remain in an experimental state for quite a long time** | 让语言设计团队**收集反馈**，使特性的最终设计在被作为 stable 部分加入前**可被 tweak and fine-tune** |

**论据三：不强制任何编程风格或范式**：

> [!note] 学习曲线设计
> - Kotlin **doesn't enforce** using any **particular programming style or paradigm**。
> - 开始学习时，**你可以用熟悉的风格与技术**；之后再逐步发现更强大的特性。
> - 原文点名的「更强大特性」及其位置：
>
> | 特性 | 章节位置 |
> |---|---|
> | **扩展函数 extension functions** | **section 3.3** |
> | **富有表现力的类型系统 expressive type system** | **chapters 7 and 8** |
> | **高阶函数 higher-order functions** | **chapter 10** |
> | 以及 many more | — |

**论据四：对工具的重视（Tooling Focus）**：

> [!note] 关键结论：编译器与 IDE 插件同步开发
> - 一个智能的开发环境对开发者生产力的**重要性不亚于一门好语言**，因此**把 IDE 支持当作事后想法（afterthought）是不可接受的**。
> - 在 Kotlin 的例子里：**IntelliJ IDEA plug-in is developed in lockstep with the compiler**（插件与编译器步伐一致地开发），而且**语言特性的设计始终 considering tooling in mind**。
> - IDE 支持还在**帮你发现 Kotlin 特性**上扮演重要角色：**工具会自动检测出常见的、可以被更简洁构造替代的代码模式，并提出替你修正代码**。通过研究自动修复所用的语言特性，你也能学会在自己的代码里应用它们。

> [!tip] 复习要点
> 本节出现两个可作为「Kotlin 务实主义 slogan」的原句，建议背下来：
> ① **Kotlin is a practical language designed to solve real-world problems.**
> ② **A smart development environment is just as essential for a developer's productivity as a good language.**

---

#### 1.4.2 Kotlin 是简洁的 Kotlin is concise（p45-46）

> [!abstract] 本节主线
> 立论前提：**开发者花在阅读既有代码上的时间，比写新代码更多（common knowledge）**。因此**代码越简单、越简洁，你理解它的速度就越快**。

**原文的「读 vs 写」论证链（重构为步骤）**：

| 步骤 | 原文场景 |
|---|---|
| ① | 你是大项目团队的一员，要加新特性或修 bug |
| ② | 你先**寻找需要改动的确切代码段**，然后才实现修复 |
| ③ | 你**读大量代码**来搞清楚要做什么 |
| ④ | 这些代码可能是同事最近写的，**也可能是一个早已不在项目里的人写的——或者是很久以前的你自己写的** |
| ⑤ | **只有理解了周边代码，你才能做必要的修改** |

**「什么是简洁的语言」（原文定义，务必背）**：

> The language is concise if its syntax **clearly expresses the intent of the code you read** and **doesn't obscure it with boilerplate** required to specify **how** the intent is accomplished.

即：**语法清楚表达「做什么」，而不用说明「怎么做」的样板把意图糊住。**

> [!note] 影响可读性的三个因素（原文并列）
> 1. **good design**（良好设计）
> 2. **expressive names**（有表达力的命名）——确保变量、函数、类**被其名字准确描述**
> 3. **语言的选择与它的简洁度**

**Kotlin 消除样板的具体手段**：

| 样板来源 | Kotlin 的做法 |
|---|---|
| **getters / setters** | **implicit in Kotlin**，不写也不污染源码 |
| 构造器参数赋值给字段的逻辑 | 同上，implicit |
| **分号 semicolons** | **可以省略（can also be omitted）**，去掉一点杂波 |
| 显式类型声明 | 强大的 **[[类型推断]]** 让你在**编译器能从上下文推断**的地方免于显式写类型 |
| 冗长重复的段落 | **丰富的标准库**让你用库方法调用替代 |
| 小段代码的传递 | 对 **lambda 与匿名函数**（*function literals that are used like expressions*）的支持，让你轻松把小代码块传给库函数；**库封装公共部分，用户代码只留独特的、与任务相关的部分** |

> [!warning] 反直觉点：简洁 ≠ 字符数最少
> 原文明确说：**Kotlin doesn't try to collapse the source code to the smallest number of characters possible**。
> 证据是**运算符重载**的设计取向：
>
> | 允许 | 不允许 |
> |---|---|
> | 重载**固定的一组**运算符：`+`、`-`、`in`、`[]`（为其提供自定义实现） | **用户不能定义自己的自定义运算符** |
>
> 理由：这防止开发者**把方法名替换成晦涩的标点序列**——那样**更难读**，而且在文档系统里**比使用有表达力的名字更难查找**。

> [!tip] 本节尾句（可直接用作答题收尾）
> **More concise code takes less time to write and, more important, less time to read and comprehend. This improves your productivity and empowers you to get things done faster.**

---

#### 1.4.3 Kotlin 是安全的 Kotlin is safe（p46-48）

> [!abstract] 本节主线
> 说一门语言安全，是指**它的设计阻止程序里某几类错误的发生**。但原文先泼了两盆冷水：① **这不是绝对性质**，没有语言能阻止所有可能的错误；② **阻止错误通常有代价**——你必须**给编译器更多关于程序预期行为的信息**，编译器才能验证信息是否与程序实际行为匹配。因此**安全等级与「为了写更详细的标注而损失的生产力」之间永远有权衡（tradeoff）**。

**Kotlin 已有的三层安全底座**：

| 层级 | 保障 | 原文说明 |
|---|---|---|
| 1 | **JVM 层面的安全保证** | 例如 **memory safety**、**防止缓冲区溢出（preventing buffer overflows）**，以及其他由**不正确使用动态分配内存**导致的问题 |
| 2 | **静态类型带来的类型安全** | As a **statically typed language on the JVM**，Kotlin also ensures the **type safety** of your applications |
| 3 | **不可变性带来的多线程安全** | Kotlin 让**定义只读变量（`val`）很容易**，并**快速把它们组织成不可变的 `data class`**，从而为多线程应用带来额外安全 |

> [!note] 核心考点 1：把 NPE 从程序里赶出去
> Kotlin 的做法是：**在编译期做检查（performing checks during compile time）**，以此**预防运行期发生的错误**。其中最重要的目标是 **strives to remove the `NullPointerException` from your program**。
> - 机制：**Kotlin 的类型系统追踪哪些值可以 / 不可以为 null**，并**禁止那些会在运行期导致 NPE 的操作**。
> - **成本极低（重复考点）**：标记一个类型为可空，**只需要一个字符——末尾的问号**。

**示例一：可空类型与非空类型的对比（p47，代码原样保留）**：

```kotlin
fun main() {
    var s: String? = null    ❶
    var s2: String = ""      ❷
 
    println(s.length)        ❸
    println(s2.length)       ❹
}
❶ May be null
❷ May not be null
❸ Won't compile, saving you from a crash
❹ Will work as expected
```

| 变量 | 声明 | 访问 `.length` 的结果 |
|---|---|---|
| `s` | `var s: String? = null` | **编译不过（Won't compile）** —— 于是**救你免于一次崩溃** |
| `s2` | `var s2: String = ""` | **正常工作（Will work as expected）** |

> [!warning] 必背细节：是 `println(s.length)` 编译失败，不是运行崩溃
> 原文批注 ❸ 明确写的是 **Won't compile**。这是「安全」的本质：**把运行期崩溃提前转译成编译期错误**。
> 注意 `s` 是 `var`（不是 `val`），说明**此处的安全性与只读无关，纯粹来自 `String?` 的 null 追踪**。

> [!note] 原文补充：配套的便利手段
> **To complement this, Kotlin provides many convenient ways to handle nullable data.** 这极大地帮助**消除应用崩溃（eliminating application crashes）**。
> （具体手段分布全书，重点在 **Ch.7**，详见本系列第 1 篇的伏笔：1.1 → 1.2.2 → 1.4.3 → Ch.7。）

> [!note] 核心考点 2：消灭 ClassCastException（p47）
> - 问题：当你**没有先检查对象的类型就做类型转换**时，会发生 **class cast exception**。
> - Kotlin 的解法：**把 check 与 cast 合并成一个操作**。含义是：**一旦你检查过类型，就可以直接引用该类型的成员，无需额外的 cast、重声明或再次检查**。

**示例二：`is` 检查 + 智能转换（p47-48，代码原样保留；注意批注跨页）**：

```kotlin
fun modify(value: Any) {
    if (value is String) {            ❶
        println(value.uppercase())    ❷
    }
}
❶ Checks the type
❷ Uses a method callable on String without further casts
```

| 批注 | 内容 | 说明 |
|---|---|---|
| ❶ | `value is String` | 对 `value` 做**类型检查**；`value` 的类型**可能是 `Any`** |
| ❷ | `value.uppercase()` | **编译器知道：在条件的 true 分支里，`value` 必然是 `String` 类型**，因此可以**安全地允许调用该类型的方法** |

> [!note] 关键术语：[[智能转换]] smart cast
> 原文把这个编译器行为称作 **a so-called smart-cast**，并说明**将在 section 2.3.6 更详细地认识它**。
> 判断标准很简单：**`if (x is T)` 之后，`x` 在 true 分支里自动具有 `T` 的成员可见性**。

> [!question] 本节自测小问
> 如果 `if` 的 true 分支里编译器自动把 `value` 当成了 `String`，那么**它叫什么名字**？这个优化**发生在编译期还是运行期**？→ [[智能转换]]，编译期（因此不产生额外字节码检查）。

---

#### 1.4.4 Kotlin 是可互操作的 Kotlin is interoperable（p48-49）

> [!abstract] 本节主线
> 谈互操作，你的第一个顾虑大概是：**「我能用我现有的库吗？」** 原文的回答是：**「Yes, absolutely.」**
> 本节从四个层面展开：**能用 Java API → 反向也能被调用 → 直接扩展 Java 类而非包装 → 工具链全面支持混合语言**。

**层面一：从 Kotlin 使用既有库（p48）**：

| 能力 | 原文肯定清单 |
|---|---|
| 调用 **Java 方法** | ✅ you can call Java methods |
| **继承 Java 类** | ✅ extend Java classes |
| **实现 Java 接口** | ✅ implement interfaces |
| **应用 Java 注解** | ✅ apply Java annotations to your Kotlin classes |
| 概括句 | **Regardless of the kind of APIs the library requires, you can work with them from Kotlin.** |

**层面二：从 Java 调用 Kotlin（这是 Kotlin 超出其他 JVM 语言的地方）**：

> [!note] 关键结论：双向互操作，且不用耍花招
> - 不同于某些其他 JVM 语言，Kotlin 在互操作上走得更远：**让从 Java 调用 Kotlin 代码也变得 effortless**。
> - **No tricks are required**：Kotlin 的类与方法**可以像普通的 Java 类和方法一样被调用**。
> - 收益：给你**终极灵活性**，可以在**项目的任何地方混用 Java 与 Kotlin 代码**。
> - 迁移友好：**当你开始在 Java 项目中采用 Kotlin 时，可以对代码库中的任何单个类运行 Java-to-Kotlin converter，而其余代码无需任何修改，将继续编译并正常工作。**（原文强调：**这与你转换的那个类承担什么角色无关**，将在 **section 1.5.1** 细看）

**层面三：最大程度复用既有 Java 库（这是「零成本」的关键）**：

> [!note] 关键结论：Kotlin 集合 = Java 集合类 + 扩展函数
> - Kotlin 的**集合几乎完全依赖 Java 标准库的类**，**通过增加额外的函数来扩展它们**，以便 Kotlin 里用起来更顺手（该机制的细节见 **section 3.3**）。
> - 直接后果：**从 Kotlin 调用 Java API（或反过来）时，你永远不需要 wrap 或 convert 对象**。
> - **All the API richness provided by Kotlin comes at no cost at run time.**（Kotlin 提供的所有 API 丰富性，运行期零成本。）

**层面四：工具链对跨语言工程的全面支持（p48-49）**：

| 能力 | 说明 |
|---|---|
| 编译任意混合 | It can compile **an arbitrary mix of Java and Kotlin source files**，**regardless of how they depend on each other**（无论彼此如何依赖） |
| 自由导航 | **Navigate freely** between Java and Kotlin source files |
| 跨语言调试 | **Debug mixed-language projects** and **step between code written in different languages**（在不同语言写就的代码间单步跳） |
| 双向重构 | **Refactor your Java methods and have their use in Kotlin code correctly updated, and vice versa** |
| 载体 | IntelliJ IDEA 与 Android Studio 的 IDE 功能**跨语言生效** |

> [!info] 建议复习原书图表：**第 49 页 - Figure 1.2**
> 原文图注：**Figure 1.2 When using the Find Usages action in IntelliJ IDEA, it finds results across Kotlin and Java files in the same project. Other IDE features, such as refactorings and navigation, work just as smoothly across both languages.**
> 核心结论：**Find Usages 是跨语言边界的**——在同一个混合 Kotlin/Java 工程里能同时找到两侧的引用；这证明 Kotlin 的互操作不是「能编译」而已，而是**重构、导航、查找这类 IDE 语义级能力全部打通**，这也是「渐进式迁移到 Kotlin」在工程上可行的基础。

---

### 1.5 使用 Kotlin 工具链 Using the Kotlin tools（p49）

> [!abstract] 本节主线
> 原文过渡句（p49）：**Hopefully, by now, we've convinced you to give Kotlin a try. But how can you start using it?**
> 本节总览 Kotlin 工具链：**首先讨论如何搭建环境来运行 Kotlin 代码**（1.5.1），**然后讨论如何编译**（1.5.2）——**既可以从命令行，也可以用不同的工具**。

---

#### 1.5.1 搭建环境并运行 Kotlin 代码 Setting up and running the Kotlin code（p49-50）

> [!abstract] 本节主线
> 你可以**在线运行小片段**，也可以**安装 IDE**。最佳体验来自 **IntelliJ IDEA 或 Android Studio**。
> 原文声明：这里只提供**基本信息**，**最新最好的教程在 Kotlin 官网**；需要环境搭建细节或不同编译目标的信息，请看 Getting Started：<https://kotlinlang.org/docs/getting-started.html>。

##### 免安装试用：Kotlin online playground（p49-50）

| 事实项 | 原文内容 |
|---|---|
| 入口 | **<https://play.kotlinlang.org/>** |
| 能力 | **write, compile, and run small Kotlin programs** |
| 附带内容 | **code samples（演示 Kotlin 特性的代码示例）** + **a series of exercises（一系列练习，用于交互式地学习 Kotlin）** |
| 同伴资源 | Kotlin 文档 **<https://kotlinlang.org/docs>** 里也有**若干可直接在浏览器运行的 interactive samples** |

> [!warning] 易错点：playground 的三项「做不到」
> 原文明确：这是跑短片段最快的方式，**但**它提供的协助与引导较少（*they provides less assistance and guidance*），缺若干便利功能：
>
> | 缺失 | 原文表述 |
> |---|---|
> | 自动补全 / 检查 | missing several convenient features, such as **autocomplete** or **inspections**（后者能告诉你如何改进代码） |
> | 标准输入交互 | 网页版**不支持通过 standard input stream 与用户交互** |
> | 文件与目录操作 | 网页版**不支持 working with files and directories** |
>
> 但这些在 **IntelliJ IDEA 与 Android Studio** 里都很方便地可用。
> （另注：原文此处有一处主谓不一致的小笔误 `they provides less assistance`，应为 `It provides`。）

##### IntelliJ IDEA 与 Android Studio 插件（p50）

> [!note] 关键结论：插件与语言同步诞生
> - The IntelliJ IDEA plug-in for Kotlin **has been developed in parallel with the language**（与语言并行开发），是一个 **full-featured** 的 Kotlin 开发环境。
> - 它 **mature and stable**，提供**完整的 Kotlin 开发工具集**。
> - **开箱即带**：插件包含在 IntelliJ IDEA 与 Android Studio 中，**无需额外配置（no additional setup is necessary）**。

| IDE 选项 | 性质 | 使用方式 |
|---|---|---|
| **IntelliJ IDEA Community Edition** | 免费、开源 | 在 **New Project 对话框里选择 Kotlin**，然后 you're good to go |
| **Android Studio** | 免费、开源 | **只需创建一个新项目**，即可立刻开始写 Kotlin |
| **IntelliJ IDEA Ultimate** | 商业版 | 同样可用（原文：three options 之一） |

> [!tip] 官方图文教程
> **"Get started with Kotlin/JVM"**：<https://kotlinlang.org/docs/jvm-get-started.html> —— 含**详细说明与截图**，教你如何在 IntelliJ IDEA 里创建项目。

##### Java-to-Kotlin 转换器 The Java-to-Kotlin converter（p50）

> [!abstract] 定位
> 上手一门新语言从来不是毫不费力的（**never effortless**）。幸运的是，作者们造了一个 nice little shortcut：**让你依赖既有的 Java 知识，来加速学习与采用**。
> 这个工具就是 **automated Java-to-Kotlin converter**。

**两种典型用法**：

| 用法 | 操作路径 | 结果预期 |
|---|---|---|
| **学语法 / 想不起写法** | 先用 Java 写出相应片段 → **粘贴到一个 Kotlin 文件里** → converter 会**自动提出把代码翻译成 Kotlin** | **结果不一定最 idiomatic，但会是可工作的代码（it will be working code）**，让你能推进任务 |
| **把 Kotlin 引入既有 Java 项目** | ① 要写新类 → **从一开始就用 Kotlin 写**；② 要改动一个既有类且改动很大 → **先把它转成 Kotlin，再加改动**，从而享受现代语言的所有好处 | 渐进迁移 |

> [!note] 关键考点：在 IntelliJ IDEA 里怎么用它
> 用法极简单（**extremely easy**），两条路径：
> 1. **复制一段 Java 代码片段 → 粘贴进 Kotlin 文件**
> 2. 需要转换整个文件时，调用 **Convert Java File to Kotlin File** action

> [!tip] 与 1.4.4 呼应
> 1.4.4 里提到：**对代码库里任何一个类运行 converter，其余代码无需任何修改即可继续编译运行**。所以这是一个**可以按类为单位逐步推进**的迁移工具。

---

#### 1.5.2 编译 Kotlin 代码 Compiling Kotlin code（p50-52）

> [!abstract] 本节主线
> **Kotlin is a compiled language** —— 在运行 Kotlin 代码之前必须先编译它。如 **1.3.3** 所述，Kotlin 代码可以编译到不同的目标。

**四类编译目标（p51，务必逐条背）**：

| # | 目标形态 | 原文描述 | 运行处 |
|---|---|---|---|
| 1 | **JVM bytecode**（存放在 `.class` 文件里） | **to run on the JVM** | JVM |
| 2 | **JVM bytecode**（**进一步转换**后） | **to be further transformed and run on Android** | Android |
| 3 | **Native targets** | **to run natively on different operating systems** | 不同操作系统原生运行 |
| 4 | **JavaScript（and WebAssembly）** | **to run in a browser** | 浏览器 |

> [!note] 关键结论：目标 1 与 2 对编译器没区别
> 对 Kotlin 编译器而言，**产出的 JVM bytecode 最终是跑在 JVM 上，还是被进一步转换后跑在 Android 上，并不重要**。
> **Android Runtime（ART）** 会把 **JVM bytecode 转换成 Dex bytecode** 并运行后者。
> 更多细节见 Android 官方文档：<https://source.android.com/devices/tech/dalvik>。

> [!tip] 本书范围
> **本书主目标是 Kotlin/JVM**，因此本节只详述 Kotlin/JVM 的编译过程；其他目标的信息见 Kotlin 官网。

##### Kotlin/JVM 的编译过程（p51-52）

| 环节 | 原文说明 |
|---|---|
| 源码扩展名 | Kotlin 源码通常存放在扩展名为 **`.kt`** 的文件里 |
| 编译产出 | 针对 JVM 目标编译时，编译器**分析源码并生成 `.class` 文件**——**就像 Java 编译器做的那样** |
| 打包执行 | 生成的 `.class` 文件随后被**打包**，并**按你开发的应用类型所对应的标准流程来执行** |

**最简情况：命令行两步（p51，命令原样保留）**：

```bash
kotlinc <source file or directory> -include-runtime -d <jar name>
java -jar <jar name>
```

> [!note] 关键考点：为什么必须加 `-include-runtime`
> - **JVM 可以运行由 Kotlin 代码编译出的 `.class` 文件，而不需要知道它们最初是用 Java 写的还是 Kotlin 写的。**
> - 但是，**Kotlin 的内建类及其 API 与 Java 的不同**；为了正确运行编译后的代码，**JVM 需要额外的信息作为依赖：Kotlin runtime library（Kotlin 运行时库）**。
> - 命令行编译时，原文**显式调用 `-include-runtime`**，就是**把这个运行时库打进最终的 JAR 文件里**。

> [!note] 关键考点：[[Kotlin 运行时]] 里到底装了什么
> **Kotlin runtime library 必须随你的应用一起分发**，它包含：
> 1. **Kotlin 基础类的定义**，例如 **`Int`** 与 **`String`**；
> 2. **Kotlin 加到标准 Java API 上的一些扩展（extensions）**。
>
> 一个简化版的 Kotlin 构建过程见 **figure 1.3**（见下方图表索引）。

> [!info] 建议复习原书图表：**第 52 页 - Figure 1.3（Kotlin build process）**
> 原文图注：**Figure 1.3 Kotlin build process**
> 核心结论：这张图传达的是「**`.kt` 源码 → 编译 → `.class` 字节码 → 连同 Kotlin runtime 一起打包 → 在 JVM 上运行**」的主干链路；其中最容易被忽略的一环是 **Kotlin runtime library 必须与你的应用一起分发**，否则 JVM 无法正确执行编译产物。

![[Pasted image 20261008075009.png]]


> [!warning] 易错点：运行时库 ≠ 标准库（本节最容易混淆的一对概念）
>
> | 名称 | 必须性 | 内容 | 谁帮你加 |
> |---|---|---|---|
> | **Kotlin runtime library** 运行时库 | **必须随应用分发** | Kotlin 基础类的定义（`Int`、`String`）＋ 对标准 Java API 的扩展 | 命令行需 `-include-runtime` 显式打进 JAR；Maven / Gradle 会自动加为依赖 |
> | **Kotlin standard library** 标准库 | **实践上永远需要**（理论上不写也可能） | **`List`、`Map`、`Sequence`** 等基础类的定义，以及**大量操作它们的方法** | Maven / Gradle **（最新版本）** 会自动加为依赖 |
>
> 原文结语：**All the API richness provided by Kotlin comes at no cost at run time.** 指的是「Kotlin 标准库对 Java 类的扩展不会带来包装/转换对象的开销」。

**构建系统的支持（p52）**：

| 事实 | 原文表述 |
|---|---|
| 现实做法 | In most real-life cases, you'll be using **a build system such as Gradle or Maven** to compile your code |
| 兼容性 | **Kotlin is compatible with these build systems** |
| 混合语言 | 这些构建系统**都支持**在同 codebase 里混合 Kotlin 与 Java |
| 依赖管理 | Maven 与 Gradle 会**负责把 Kotlin runtime library 与（最新版本的）Kotlin standard library 作为你应用的依赖加进来**，所以**你不需要显式地包含它们** |
| 官方文档 | Gradle：<https://kotlinlang.org/docs/gradle.html>；Maven：<https://kotlinlang.org/docs/maven.html> |
| 快速上手 | **you can simply create a new project，系统会为你生成带所需依赖的正确构建文件** |

> [!tip] 官方口径
> The best and most up-to-date way to check the details of how to set up the project with the build system of your choice is reviewing the following sections of the Kotlin documentation —— 即上表两个 URL。
> 快速起步时**不必了解所有细节（peculiarities）**。

---

## 本章小结 Summary（p52-53）

> [!abstract] 章末总结
> 以下是原文 **Summary（跨 p52-53）** 的 **11 条结论**。这不是「摘要的摘要」，而是**官方给出的标准答案口径**，复习时应以此为准逐条默写。

| # | 结论 | 对应小节 |
|---|---|---|
| 1 | Kotlin 是**静态类型**的，并支持**[[类型推断]]**，因此能在**保持源码简洁**的同时维持**正确性（correctness）与性能** | 1.2.2 / 1.4.2 |
| 2 | Kotlin 同时支持**面向对象与函数式**风格：通过**一等函数**实现更高层抽象；通过支持**不可变值**简化**测试与多线程开发** | 1.2.3 |
| 3 | **[[协程]] 是线程的轻量替代**：它让你写出**形似顺序代码的逻辑**从而使异步代码显得自然，并把并发代码**组织成父子关系（parent-child relationships）** | 1.2.4 |
| 4 | Kotlin 很适合服务端：既有 **Kotlin-first 的框架（[[Ktor]]、http4k）**，也**完全支持所有既有 Java 框架（如 Spring Boot）** | 1.3.1 |
| 5 | **Android is Kotlin first**：开发工具、库、samples 与文档**主要聚焦 Kotlin** | 1.3.2 |
| 6 | **[[Kotlin Multiplatform]]** 把你的 Kotlin 代码带到 **JVM 之外的目标**，包括 **iOS 与 web** | 1.3.3 |
| 7 | Kotlin **免费且开源**，并支持**多种构建系统与 IDE** | 1.2.5 / 1.5 |
| 8 | **IntelliJ IDEA 与 Android Studio** 让你在 **Kotlin 与 Java 两种代码之间顺畅导航** | 1.4.4 |
| 9 | **Kotlin playground（<https://play.kotlinlang.org>）** 是**无需任何配置**快速试用 Kotlin 的方式 | 1.5.1 |
| 10 | **自动化的 Java-to-Kotlin converter** 让你把**既有代码与知识**带到 Kotlin | 1.5.1 |
| 11 | Kotlin 是 **pragmatic、safe、concise、interoperable** 的：即专注用**成熟方案解决常见任务**、**阻止常见错误（如 NPE）**、支持**紧凑易读的代码**、并**提供与 Java 的无限制集成** | 1.4 全节 |

> [!note] Summary 第 3 条里的隐藏考点
> 「把并发代码**结构化为父子关系（parent-child relationships）**」是总结对 **[[结构化并发]]** 的另一种说法。答题时如果能补出这个别名，说明确实理解了 Ch.15 的核心。

---

## 后半篇小结（速查）

| 维度 | 结论（合上书要能复述） |
|---|---|
| Android | 2017 官方支持 → **2019 Kotlin first**；Android KTX 提供 Kotlin-friendly adapters；**Jetpack Compose** 从零为 Kotlin 设计；NPE 崩溃 **-30%**；兼容 **Java 8+**；runtime 小；lambda 被**内联**所以无额外 GC |
| Multiplatform | 额外目标：**JS / [[Kotlin/Native]] / [[Kotlin/Wasm]]**；共享机制 **[[expect/actual]]**；破解**最低公分母**困境 |
| pragmatic | 不是研究型语言；新特性长期 experimental；**不强制范式**；**IDE 插件与编译器 lockstep 开发** |
| concise | **读 > 写**；不用样板掩盖意图；**但允许自定义运算符 = 否** |
| safe | 三层底座（JVM / 静态类型 / 不可变）；`String?` 让 `.length` **编译失败**；`is` + **[[智能转换]]** 消灭 ClassCastException |
| interoperable | 双向、**no tricks**；集合**直接扩展 Java 类**（机制详见 section 3.3）；混合编译 + 跨语言导航/调试/重构 |
| 工具 | playground（<https://play.kotlinlang.org/>）/ IDEA+AS 内置插件 / **Java-to-Kotlin converter** |
| 编译 | `kotlinc ... -include-runtime -d <jar>` + `java -jar <jar>`；**runtime 必带**，**stdlib 实践必带**；Gradle/Maven 自动处理 |

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. `Listing 1.1` 里一共体现了哪 11 个 Kotlin 特性？能把 `❶`~`❿` 的代码批注一一对上吗？
> 2. `Person("Bob")` 没传 age，Bob 拿到的到底是什么值？`maxBy { it.age ?: 0 }` 又在哪一步把它变成了什么？最终谁赢？
> 3. 「billion-dollar mistake」在本章指什么？Kotlin 用哪个语言机制在编译期解决它？
> 4. lambda 的默认隐式参数名是什么？`Message::sender` 这种写法叫什么？
> 5. 静态类型的四大收益分别是什么？「Performance」那一条的**具体机制**怎么说？
> 6. 「每个表达式类型编译期已知」是否意味着必须给每个变量手写类型？[[类型推断]] 抵消了什么？
> 7. 函数式编程的**三大关键概念**是什么？各自的原文定义能否复述？
> 8. 函数式风格的四大收益（含跨页那条）是什么？「安全并发」那条的论证链是什么？
> 9. Kotlin 为支撑函数式提供了哪五类特性？
> 10. `suspend` 关键字让什么成为可能？挂起期间**线程**发生了什么？
> 11. 为什么原文说「不用回调/响应式流」？用 callback 写同样的连续逻辑会怎样？
> 12. `loadAndOverlay` 里靠什么实现两张图**并发**加载？靠什么保证「一个失败另一个自动取消」？这个保证叫什么名字、在哪一章讲？
> 13. 协程为什么能起 millions 个并发作业？冷流热流在第几章？
> 14. Kotlin 的开源许可与仓库地址分别是什么？
> 15. 官方支持且免费的 Kotlin IDE 有几个？分别叫什么？
> 16. 服务端编程涵盖哪三种应用形态？
> 17. 为什么「存在既有系统、要集成多年前的老代码」这个事实，反而让 Kotlin 的 Java 互操作成为优势？
> 18. `Figure 1.1` 传达的量化结论是什么（多少行代码能做什么）？
> 19. Ktor 的路由用什么方式声明？相比于 Spring 的注解/XML，它的 DSL 好在哪？自己写 DSL 在第几章学？
> 20. http4k 的技术倾向是什么？它为请求与响应提供了什么？
> 1. Android 官方支持 Kotlin 是哪一年？变成 **Kotlin first** 是哪一年？中间隔了几年？
> 2. Android KTX 与 Jetpack Compose 各自解决什么问题？Compose 的设计立场原句怎么说？
> 3. 关于 NPE，原文给出的**具体量化证据**是什么（哪个 App、降了多少百分比）？
> 4. 为什么用 lambda 不会带来额外 GC 暂停？把这条因果链从头说到尾。
> 5. 除 JVM 外，Kotlin 还有哪三个编译目标？各自能跑在哪？哪个在写作时仍在开发中？
> 6. `expect/actual` 解决的是什么问题？「targeting the lowest common denominator」是什么意思？
> 7. 说出 Kotlin 哲学的**四个英文形容词**及各自的中文对应词。
> 8. 「pragmatic」的四条论据分别是什么？（经验来源 / 非研究型 / 不强制范式 / 工具）
> 9. 扩展函数、富有表现力的类型系统、高阶函数分别在第几章/第几节？
> 10. 「concise」的原文定义是什么？为什么 Kotlin **不允许**用户自定义运算符？
> 11. 安全性的代价是什么？「安全 vs 生产力」的 tradeoff 具体指什么？
> 12. `var s: String? = null; println(s.length)` 会发生什么？原文批注怎么写的？标记可空的成本是几个字符？
> 13. `if (value is String) value.uppercase()` 背后的机制叫什么？在哪个小节详述？
> 14. 互操作「层面三」说了什么？为什么从 Kotlin 调 Java API **不需要 wrap/convert 对象**？
> 15. 从 Java 调用 Kotlin 需要 tricks 吗？原文怎么表述这种模式？
> 16. playground 的**三项做不到的能力**分别是什么？`IntelliJ IDEA CE` / `Android Studio` / `IDEA Ultimate` 是否都可用？
> 17. Java-to-Kotlin converter 的**两种用法**是什么？在 IDEA 里触发它的两条路径是什么？转换结果的质量预期是什么？
> 18. Kotlin 的四个编译目标里，哪两个对**编译器**来说不构成区别？Android Runtime 做了什么转换？
> 19. 命令行编译的两条命令是什么？`-include-runtime` 不加会怎样？
> 20. **Kotlin runtime library 与 Kotlin standard library 的区别**（内容 + 谁负责引入）？两者都必须吗？
> 21. Summary 第 3 条所说的「把并发代码组织成 parent-child relationships」指的是哪个概念？
> 22. Summary 里提到的 Kotlin-first 框架有哪两个？完全支持的 Java 框架举了哪个例子？

## 相关笔记

- [[Kotlin]]
- [[第2章 Kotlin 基础]]
- [[Java 虚拟机]]
- [[静态类型]]
- [[类型推断]]
- [[可空类型]]
- [[函数类型]]
- [[高阶函数]]
- [[lambda 表达式]]
- [[协程]]
- [[挂起函数]]
- [[结构化并发]]
- [[协程作用域]]
- [[Flow]]
- [[Kotlin Multiplatform]]
- [[Spring]]
- [[Ktor]]
- [[DSL]]
- [[Jetpack Compose]]
- [[Kotlin/Native]]
- [[Kotlin/Wasm]]
- [[WebAssembly]]
- [[expect/actual]]
- [[委托属性]]
- [[智能转换]]
- [[运算符重载]]
- [[Kotlin 运行时]]
- [[Kotlin 标准库]]
- [[Gradle]]
- [[内联函数]]
