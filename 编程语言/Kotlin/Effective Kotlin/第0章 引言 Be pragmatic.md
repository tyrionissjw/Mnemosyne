---
title: "第0章 引言 Be pragmatic"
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
pages: "4-19"
status: 精读完成
rating: 核心必复习
source_chars: 20672
---

# 第0章 引言 Be pragmatic

> [!abstract] 本章主线
> 引言部分不教语法，而是先立**价值观**：
> 1. **Kotlin 的身世与其他语言不同** —— JavaScript/Scala/Java 都是「**为别的目的而生、后来跑偏**」的语言；Kotlin 从一开始就**为通用、大型应用而设计**，且**用了 6 年才从 2010 年走到 2016 年 2 月的首个稳定版**。
> 2. **Kotlin 哲学的核心是「务实」（pragmatism）** —— 一切设计决策都要服务**业务需求**：生产力、可扩展性、可维护性、可靠性、效率；落到语言设计层面则参考 **Safety / Readability / Reusability / Tool friendliness / Interoperability（+ Efficiency）**。
> 3. **IDE 与语言的深度合作** —— IntelliJ / Eclipse 的代码分析**用的就是编译代码的那同一个编译器**，所以 Kotlin 能自由引入更先进的[[智能转换]]与[[类型推断]]而**无需 IDE 跟着改**。
> 4. **本书目的** —— 光知道语言特性和[[标准库]]**不够**，本书讲**如何用 Kotlin 特性写出安全、可读、可扩展且高效的代码**；它不同于经典 *Effective Java*，因为**许多 Java 的内部坑在 Kotlin 里已被消除**。
>
> **一句话记忆**：Kotlin 是一门**有意克制、拒绝学术实验**的务实语言——「不追求新概念，只把别人验证过的概念做得更好」。

> [!tip] 复习建议
> - 把「**5 项业务需求 → 6 项语言设计价值**」这张映射表背下来，它是全书 52 个 Item 的分类依据（Part 1 Good code / Part 2 Code design / Part 3 Efficiency）。
> - 记住那三个「语言起源故事」（JS 10 天 / Scala 大学 / Java 机顶盒），它们是「Kotlin 不一样」的论据。
> - 记住 **2010 起、2016 年 2 月首个稳定版、beta 近 6 年**这三个时间点。

---

## 本章结构概览

| 小节 | 主题 | 页码 | 核心问题 |
|---|---|---|---|
| Contents | 全书目录（Parts / Chapters / Items） | p4-6 | 这本书由哪几部分组成？ |
| Introduction | Be pragmatic | p7 | Kotlin 与其他语言的身世有何不同？ |
| — | 语言起源故事 | p7 | JS / Scala / Java 当初是为啥造的？ |
| — | Kotlin 故事的两个不同点 | p7-8 | 通用定位 + 慢工出细活 |
| — | 务实语言定位 / IDE 与语言合作 | p8 | 为什么不搞学术实验？IDE 为何能免适配？ |
| The philosophy of Kotlin | Kotlin 的哲学 | p8-10 | 业务需求与语言设计价值各是什么？ |
| The purpose of this book | 本书目的 | p10-19 | 与经典 Effective X 书有何不同？ |

---

## Contents（p4-6）

> [!abstract] 全书骨架
> 全书共 **3 个 Part、8 个 Chapter、52 个 Item**，外加一个 **Dictionary（p427）**。三大 Part 依次是：**Good code（好代码）→ Code design（代码设计）→ Efficiency（效率）**。

### Part 1: Good code（p4-5，起始页 13）

| Chapter | 起始页 | Items | 主题 |
|---|---|---|---|
| **Chapter 1: Safety** | 14 | Item 1-10 | 安全性：可变性、作用域、平台类型、类型推断、前置条件、标准错误、null / Failure、资源关闭、单元测试 |
| **Chapter 2: Readability** | 88 | Item 11-18 | 可读性：为可读性设计、操作符含义、`Unit?`、显式类型、显式 receiver、属性表状态、命名参数、编码规范 |

**Chapter 1 的 10 个 Item 明细（p4）**：

| Item | 标题 | 页 |
|---|---|---|
| 1 | Limit mutability | 15 |
| 2 | Minimize the scope of variables | 35 |
| 3 | Eliminate platform types as soon as possible | 42 |
| 4 | Do not expose inferred types | 50 |
| 5 | Specify your expectations on arguments and state | 53 |
| 6 | Prefer standard errors to custom ones | 64 |
| 7 | Prefer null or Failure result when the lack of result is possible | 66 |
| 8 | Handle nulls properly | 70 |
| 9 | Close resources with use | 81 |
| 10 | Write unit tests | 84 |

**Chapter 2 的 8 个 Item 明细（p4-5）**：

| Item | 标题 | 页 |
|---|---|---|
| 11 | Design for readability | 90 |
| 12 | Operator meaning should be consistent with its function name | 97 |
| 13 | Avoid returning or operating on `Unit?` | 102 |
| 14 | Specify the variable type when it is not clear | 104 |
| 15 | Consider referencing receivers explicitly | 106 |
| 16 | Properties should represent state, not behavior | 114 |
| 17 | Consider naming arguments | 120 |
| 18 | Respect coding conventions | 127 |

### Part 2: Code design（p5-6，起始页 130）

| Chapter | 起始页 | Items | 主题 |
|---|---|---|---|
| **Chapter 3: Reusability** | 131 | 19-25 | 复用：不重复知识/算法、[[委托属性]]、[[泛型]]、型变、跨平台公共模块 |
| **Chapter 4: Abstraction design** | 178 | 26-32 | 抽象设计：单一抽象层级、用抽象抵御变化、API 稳定性、包装外部 API、可见性、文档契约 |
| **Chapter 5: Object creation** | 234 | 33-35 | 对象创建：工厂函数、主构造函数 + 命名可选参数、复杂对象的 [[DSL]] |
| **Chapter 6: Class design** | 274 | 36-44 | 类设计：组合优于继承、`data` 修饰符、函数类型替代接口、 tagged class、`equals`/`hashCode`/`compareTo` 契约、扩展 |

**Item 19-44 明细（p5-6）**：

| Item | 标题 | 页 |
|---|---|---|
| 19 | Do not repeat knowledge | 133 |
| 20 | Do not repeat common algorithms | 142 |
| 21 | Use property delegation to extract common property patterns | 147 |
| 22 | Use generics when implementing common algorithms | 154 |
| 23 | Avoid shadowing type parameters | 158 |
| 24 | Consider variance for generic types | 160 |
| 25 | Reuse between different platforms by extracting common modules | 173 |
| 26 | Each function should be written in terms of a single level of abstraction | 183 |
| 27 | Use abstraction to protect code against changes | 190 |
| 28 | Specify API stability | 206 |
| 29 | Consider wrapping external API | 210 |
| 30 | Minimize elements visibility | 212 |
| 31 | Define contract with documentation | 217 |
| 32 | Respect abstraction contracts | 231 |
| 33 | Consider factory functions instead of constructors | 235 |
| 34 | Consider a primary constructor with named optional arguments | 251 |
| 35 | Consider defining a DSL for complex object creation | 262 |
| 36 | Prefer composition over inheritance | 275 |
| 37 | Use the `data` modifier to represent a bundle of data | 289 |
| 38 | Use function types instead of interfaces to pass operations and actions | 297 |
| 39 | Prefer class hierarchies to tagged classes | 302 |
| 40 | Respect the contract of `equals` | 309 |
| 41 | Respect the contract of `hashCode` | 323 |
| 42 | Respect the contract of `compareTo` | 333 |
| 43 | Consider extracting non-essential parts of your API into extensions | 337 |
| 44 | Avoid member extensions | 342 |

### Part 3: Efficiency（p6，起始页 346）

| Chapter | 起始页 | Items | 主题 |
|---|---|---|---|
| **Chapter 7: Make it cheap** | 347 | 45-48 | 降低成本：避免不必要的对象创建、`inline` 修饰符、内联类、消除过期对象引用 |
| **Chapter 8: Efficient collection processing** | 398 | 49-52 | 集合处理效率：`Sequence`、限制操作数量、基本类型数组、可变集合 |

| Item | 标题 | 页 |
|---|---|---|
| 45 | Avoid unnecessary object creation | 349 |
| 46 | Use `inline` modifier for functions with parameters of functional types | 364 |
| 47 | Consider using inline classes | 380 |
| 48 | Eliminate obsolete object references | 389 |
| 49 | Prefer `Sequence` for big collections with more than one processing step | 402 |
| 50 | Limit the number of operations | 419 |
| 51 | Consider Arrays with primitives for performance-critical processing | 422 |
| 52 | Consider using mutable collections | 425 |

> [!info] 建议复习原书图表：第 4-6 页 - 全书 Contents（目录）
> 核心结论：目录本身就是一张**「价值 → 章节」映射图**——**Part 1 安全与可读**、**Part 2 设计**、**Part 3 效率**，对应引言里提出的语言设计价值；末页还有 **Dictionary（p427）** 术语表，可当复习索引。

---

## Introduction: Be pragmatic（p7）

> [!abstract] 本节主线
> 流行编程语言的起源故事往往很迷人，而它们的共同点是：**许多语言最初是为完全不同的目的设计的，很多起源于实验，这一点至今仍能在它们身上看到**。Kotlin 的故事有两点不同。

### 语言起源故事（p7）

| 语言 | 起源 | 当初的目的 / 结果 |
|---|---|---|
| **JavaScript** | 原型叫 **Mocha**，**只用了 10 天**造出来 | 创造者起初考虑用 Java，但想为 **Web 设计师**做一门**更简单**的语言 |
| **Scala** | 由**科学家 Martin Odersky 在大学里**创造 | 想把**函数式编程的一些概念**搬进 **Java 的 OOP 世界**；结果证明这两个世界是**可连通的** |
| **Java** | 90 年代初由 Sun 的 **“The Green Team”** 团队设计 | 最初为**交互式电视与机顶盒**设计；当时对数字有线电视业来说**过于先进**，最终反而**革新了通用编程** |

> [!note] 原文脚注出处（可按需延伸阅读）
> ¹ JavaScript：`www.en.wikipedia.org/wiki/JavaScript`、`www.2ality.com/2011/03/javascript-how-it-all-began.html`
> ² Scala：`https://www.artima.com/scalazine/articles/origins_-of_scala.html`
> ³ Java：`https://bit.ly/36LMw2z`

### Kotlin 故事的两个不同点（p7-8）

| # | 不同点 | 细节 |
|---|---|---|
| **1** | **从一开始**就是被创造、被设计成一门**通用（general-purpose）编程语言**，**适合大型应用** | 与上面三种语言的「跑偏」形成对比 |
| **2** | **创造者不着急（taking their time）** | **2010 年**开始开发，**2016 年 2 月**发布**第一个官方稳定版**。在此期间变化巨大：**早期提案里的代码看起来几乎完全不像今天的 Kotlin** |

### 务实（pragmatic）的语言定位（p8）

> [!note] 核心定位
> Kotlin 是**为实际应用而造的务实语言**，这一点**反映在它的设计中**。与**学术型或业余爱好型**语言相反：
>
> | 对比 | 学术 / 爱好型语言 | Kotlin |
> |---|---|---|
> | 对新概念的态度 | 乐于实验 | **从没有**拿新概念做实验的野心（never had ambitions to experiment with new concepts） |
> | 引入新概念 | 多 | **只引入了少数几个**（例如**属性委托 property delegation**） |
> | 设计方法 | — | 团队**非常谨慎（conscientious）**，更愿意**分析既有概念在其他语言中如何协作、如何工作**，始终试图理解其他语言的**长处与短处**并在其上构建 |

> [!tip] 为什么 JetBrains 特别适合干这件事
> JetBrains 是**最大的集成开发环境（IDE）创造者**：他们**有大量关于各种语言如何被使用的数据与知识**，还有**理解每一种语言的专家**。

### IDE 与语言的合作达到新高度（p8）

> [!note] 核心机制（必背）
> **IntelliJ 或 Eclipse 中的代码分析，使用的是与编译代码相同的那一个编译器。**
>
> 由此带来的三项后果：
> 1. Kotlin 可以**自由引入越来越先进的智能转换（smart casting）与类型推断（type inference）**，而**不需要 IDE 做适配调整**；
> 2. Kotlin 团队通过**持续改进 IntelliJ 的警告与 lint** 来支持开发者；
> 3. 正因为这套机制，**大多数经典的性能优化提示不需要被收集进书或文章里**——它们可以**在恰好需要的地方以「不显眼的警告（discrete warnings）」形式提供**。

> [!warning] 易错点：别把 IDE 警告当「建议」
> 在 Kotlin 里，**IDE 警告就是语言/编译器给出的官方提示通道**。很多在 Java 世界里要读书才知道的优化，在 Kotlin 里**由 IDE 就地给出**。这也是本书偏重「实践规则」而非「性能冷知识」的原因之一。

---

## The philosophy of Kotlin（p8）

> [!abstract] 本节主线
> 每种语言都有自己的哲学来决定设计决策。**Kotlin 哲学的中心点是「务实」（pragmatism）**——这意味着**最终所有选择都必须服务于业务需求**。

### 五项业务需求（p8-9）

| 需求 | 原文释义 |
|---|---|
| **Productivity**（生产力） | **应用的生产**是快速的 |
| **Scalability**（可扩展性） | 随着应用增长，**开发不会变得更昂贵**，甚至可能**变得更便宜** |
| **Maintainability**（可维护性） | **维护**是容易的 |
| **Reliability**（可靠性） | 应用**行为符合预期**，**错误更少** |
| **Efficiency**（效率） | 应用**跑得快**、需要的**资源更少**（内存、处理器等） |

### 编程社区已积累的工具与规则（p9）

> [!note] 我们为满足这些需求已经努力了很久，形成了工具与技法
> - **工具/技法示例**：**自动测试（automatic testing）**非常重要——它能防止「有人改了 A 功能，却意外把错误带进 B 功能」。
> - **规则示例**：[[SOLID]] 中的**单一职责原则（Single Responsibility Principle）**解决的是同一类问题。
> - 本书会**提到许多这样的规则**。

> [!info] 脚注
> ⁴ SOLID 是一套流行的 **OOP 原则集**，由 **Robert C. Martin** 提出并推广。

### 语言设计的价值取向（p9-10）

社区还发现，从程序员视角看，有一些**不那么抽象的价值**支撑着更高层的业务需求。Kotlin 团队**收集了那些在语言设计上重要的价值**，并把它们**作为所有设计决策的参考点**：

| 价值 | 说明 |
|---|---|
| **Safety**（安全性） | — |
| **Readability**（可读性） | — |
| **Powerful code reusability**（强大的代码复用能力） | — |
| **Tool friendliness**（对工具友好） | — |
| **Interoperability with other languages**（与其他语言的互操作性） | — |
| **Efficiency**（效率） | **作者补充**：这一点通常不被列入，但**可以在许多决策中看到** |

> [!tip] 记忆映射：需求 → 价值 → 全书 Part
> - **Safety / Readability** → **Part 1 Good code**（Ch1 Safety、Ch2 Readability）
> - **Reusability / 抽象设计 / 对象与类设计** → **Part 2 Code design**（Ch3-Ch6）
> - **Efficiency** → **Part 3 Efficiency**（Ch7、Ch8）
> - **Tool friendliness / Interoperability** → 贯穿全书（如 Item 3 平台类型、Item 43/44 扩展）

### 这些要求一直延续到今天（p10）

> [!note] 关键事实
> 这些要求**并非只存在于最初**，它们**伴随 Kotlin 直到今天**，**每一次改动都会带着它们被权衡**。作者将展示它们**都强烈地反映在 Kotlin 的设计中**。
>
> 之所以能做到这一点，得益于：**Kotlin 被有意地保持在 beta 状态近 6 年**。在此期间它在**各个层面**都在变化。**把一门编程语言的设计塑造成能反映高层价值，需要大量时间**——Kotlin 的创造者在这件事上做得很好。

---

## The purpose of this book（p10）

> [!abstract] 本节主线
> 要真正**释放出 Kotlin 的优势**，我们需要**正确地使用它**。**只知道语言特性和标准库（stdlib）是不够的**。
> **本书的主要目标**：解释**如何使用不同的 Kotlin 特性**来达成**安全（safe）、可读（readable）、可扩展（scalable）、高效（efficient）**的代码。

### 本书的知识来源（p10）

因为本书是为了**帮开发者把代码写得更好**，它也**触及许多面向程序员的通用规则**。你能找到这些编程经典的影响：

| 来源 | 类型 |
|---|---|
| **Clean Code** | 编程经典 |
| **Effective Java** | 编程经典 |
| **Structure and Implementation of Computer Programs**（SICP） | 编程经典 |
| **Code Complete** | 编程经典 |
| 以及更多 | — |
| **演讲（presentations）与 Kotlin 论坛** | 社区来源 |

> [!note] 定位
> 本书试图**尽可能多地汇编关于 Kotlin 最佳实践的知识，无论这些知识源自何处**。你可以把它称为**最佳实践的集合**；不过**因为 Kotlin 自身的特性，它不同于经典的 “Effective X” 书**。

### 与经典 “Effective X” 书的三点差异（p10-11）

| 对比维度 | *Effective Java* | *Effective Kotlin* |
|---|---|---|
| 内容重心 | 包含大量关于 **Java 内部问题的警告** | 这些问题**大多已被 Kotlin 团队消除** |
| 对「废弃」的态度 | Java 对弃用很谨慎 | **Kotlin 不担心弃用某些东西并在将来修正它**（最坏情况下，Kotlin 团队掌控着一个**强大到几乎能完成任何迁移**的 IDE） |
| 「用 A 而非 B」式提示 | 多数 “Effective X” 书会大量给出 | 这类建议在 Kotlin 中**很少有用**，因为**大多数已在 IntelliJ 里有警告或提示**；作者**只保留了少数几条**这样的 item |

> [!note] 本书的差异化定位（原文结论）
> **这本书不一样**：它**专注于更高层级的良好实践**，这些实践来自**权威、Kotlin 创造者**，以及作者作为**面向国际公司的开发者、顾问与培训师**的经验。

> [!info] 脚注
> ⁵ **KotlinConf 2018 keynote by Andrey Breslav**（关于 Kotlin 不惧弃用的出处）。

---

## For whom is this book written?（p11）

> [!abstract] 本节主线
> **本书不教基础。** 它**假定你已有足够的知识与技能来做 Kotlin 开发**。

| 你的情况 | 建议 |
|---|---|
| 基础不足 | 先从**面向初学者的资源**开始 |
| 作者推荐的两份入门资源 | **《Kotlin in Action》**（Dmitry Jemerov 与 Svetlana Isakova）／ Coursera 课程 **《Kotlin for Java Developers》**（Andrey Breslav 与 Svetlana Isakova） |
| 有经验的 Kotlin 开发者 | **Effective Kotlin 正是为你写的** |

> [!note] 作者的折中：部分概念仍会讲解
> 作者假定**即使是有经验的开发者也可能不了解某些特性**，因此会解释以下概念：
> **Property（属性）**、**Platform type（平台类型）**、**Named arguments（命名参数）**、**Property delegation（属性委托）**、**DSL creation（DSL 创建）**、**Inline classes and functions（内联类与内联函数）**。
>
> 目标：让本书成为 Kotlin 开发者**「如何成为一名出色的 Kotlin 开发者」的完整指南**。

---

## Book design（p11-13）

> [!abstract] 本节主线
> 书中的概念被**组织成三个部分（parts）**，每个 part 分 chapters，chapter 再分 items。

### 三个 Part 的定位对比（p12-13）

| Part | 面向谁 | 内容 | 特点 |
|---|---|---|---|
| **Good code**（好代码） | **每一个 Kotlin 开发者**，无论项目多大 | 关于**做出高质量代码的更通用规则**；先讲 **safety**，后讲 **readability** | 第一章讲安全**不是巧合**——作者认为**程序正确性（program correctness）通常具有最高优先级**；可读性另成一章，因为**代码不只是给编译器的，也是给程序员的**（即使独自工作，我们也想要**可读、自解释**的代码） |
| **Code design**（代码设计） | **与他人共同开发项目的人**，或**创建库的人** | 关于**约定（conventions）与设定契约（contracts）** | 开头**略偏抽象**，正因如此能探讨**代码质量类书籍中常被略过的主题**；也是关于**让我们的代码为增长做好准备**——**大量 item 都在讲为将来的变化做好准备**，因此对**做大型项目的开发者尤其重要** |
| **Efficiency**（效率） | **关心代码效率的开发者** | 效率规则 | **这里给出的大部分规则并不以开发时间或可读性为代价**，因此**适合所有人**；但对**实现高性能应用、库，或面向百万级用户的应用**的开发者**尤其重要** |

### Part → Chapter 的完整映射（p12-13）

| Part | Chapters |
|---|---|
| **Part 1: Good code** | Chapter 1: Safety；Chapter 2: Readability |
| **Part 2: Code design** | Chapter 3: Reusability；Chapter 4: Design abstractions；Chapter 5: Objects creation；Chapter 6: Class design |
| **Part 3: Efficiency** | Chapter 7: Make it cheap；Chapter 8: Efficient collection processing |

> [!warning] 原文不一致标注：Chapter 4 的标题有两个版本
> - **目录页（p5）**写作 **“Chapter 4: Abstraction design”**；
> - **Book design 章节列表（p13）**写作 **“Chapter 4: Design abstractions”**；
> - 后文 p17 的致谢里又写作 **“Chapter 4: Abstractions design”**。
>
> 三种写法并存，属**原文自身不一致**，此处如实标注，不代为统一。

### Item 的设计哲学（p13）

> [!note] Item 即「规则」
> 每一章包含若干 **items**，**它们就像规则（rules）**。其设计概念是：
> - item 是**大多数情况下需要解释**的规则；
> - 但**一旦概念清楚了，光靠这个标题就能被触发（triggered just by this title）**。
>
> **例子**：第一条规则 **“Limit mutability”** 对第一次见到它的人可能**费解**，但对**熟悉本书的人来说，（这个标题）已经足够清楚，可以直接写进 code review 的评论里**。
>
> **最终目标**：这样设计出来的一组建议 + 它们的解释，应能给出**如何写出好的、地道的（idiomatic）Kotlin 代码的清晰指引**。

---

## Chapters organization（p13-14）

> [!abstract] 本节主线
> 章节组织有两条规律：**开头放最重要的、被后续 item 使用的概念**；**结尾放一个与其余部分关联较弱、但必须收录的重要概念**。

### 规律一：开头是最重要的概念（p13-14）

| Chapter | 首条 Item | 说明 |
|---|---|---|
| Chapter 2: Readability | **Item 11: Design for readability** | 最明显的例子 |
| Chapter 7: Make it cheap | **Item 45: Avoid unnecessary object creation** | 同规律 |
| Chapter 3: Reusability | **Item 19: Do not repeat knowledge** | 同规律 |
| Chapter 1: Safety | **Item 1: Limit mutability** | 同规律 |

### 规律二：结尾是与本章关联较弱但重要的概念（p14）

| Chapter | 末条 Item |
|---|---|
| Chapter 1: Safety | **Item 10: Write unit tests** |
| Chapter 2: Readability | **Item 18: Respect coding conventions** |
| Chapter 3: Reusability | **Item 25: Reuse between different platforms by extracting common modules** |

> [!tip] 复习用法
> 每章**第一条**= 该章的**地基概念**；**最后一条**= 该章的**补充议题**。复习一章时先看首条、再看末条，就能框住整章边界。

---

## How should this book be read?（p14）

> [!abstract] 本节主线（作者原话）
> **你想怎么读就怎么读（The way you like it）。**

| 建议 | 原文要点 |
|---|---|
| **可以跳章** | 别为在章节之间跳来跳去而顾虑；**在一定程度上章节之间有依赖关系**，但知识的呈现方式使得**各章应能独立于其他章被理解** |
| **但章内要从头读** | 话虽如此，**你应该从开头开始读每一章**，因为**章节的构造是为了形成一个连贯的流（flow）** |
| **可以挑章入门** | 选任何你想开始的一章，其他的**以后再回来看** |
| **无聊就跳过** | 如果你对某个 item 或某章感到无聊，**跳过它** |

> [!note] 收尾一句
> **写这本书是带着乐趣写的，读它也应该用同样的方式（it should be read in the same way）。**

---

## Labels（p14-15）

> [!abstract] 本节主线
> **不可能写出一本适合所有人的书。** 本书主要面向**有经验的 Kotlin 开发者**；他们中许多人**已经熟悉通用的编程最佳实践**，只是在找**Kotlin 专属的建议**。
> 尽管如此，作者仍**决定收录一些并非 Kotlin 专属、或对有经验开发者而言可能显得基础**的 item。为了**标明哪些是这类 item**，作者在这些 item 的**开头加上了标签**。

| 标签 | 含义 | 该标签的 items |
|---|---|---|
| **Not Kotlin-specific** | 该 item **没有 Kotlin 专属建议**；类似的论点**可应用于其他 OOP 语言**，如 Java、C# 或 Swift。**如果你只想看 Kotlin 专属内容，跳过这些 item** | **10, 19, 26, 27, 36** |
| **Basics** | 所提建议**对有经验的 Kotlin 开发者可能显得基础**（已被其他最佳实践书覆盖，且似乎已被社区理解）。**如果标题对你来说已经很清楚，跳过该 item** | **10, 18, 19, 20, 25, 26, 27** |
| **Edu** | 该 item **不太讲最佳实践**，而是**专门讲授对有经验的 Kotlin 开发者有用的高级 Kotlin 特性**。**如果你已懂这些特性，跳过这些 item** | **21, 22, 24, 32** |

> [!warning] 易错点：item 10 与 19 同时带两个标签
> **Item 10（Write unit tests）** 与 **Item 19（Do not repeat knowledge）** 既在 **Not Kotlin-specific** 列表里，又在 **Basics** 列表里；**Item 26、27** 同样同时出现在这两个列表。这是**原文的有意设计**（一个 item 可带多个标签），不是笔误。

---

## Suggestions（p15）

> [!note] 反馈渠道
> 如果你对本书有任何**建议或勘误（suggestions or corrections）**，发送至：**contact@marcinmoskala.com**

---

## Acknowledgments（p16-18）

> [!abstract] 本节主线
> 作者致谢所有**通过建议与评论深刻影响本书的评审者（reviewers）**，名单**按活跃度从高到低**排列。

### 主要评审者与贡献（p16-18）

| 评审者 | 简介要点 | 对本书的贡献 |
|---|---|---|
| **Márton Braun** | 自 **Kotlin 1.0** 起的 Kotlin 爱好者；AutSoft 的 Android 开发者、自称 Kotlin 布道者；RayWenderlich.com 的 Android/Kotlin 技术编辑；BME-VIK 计算机工程学生兼 Kotlin/Android 讲师；**MaterialDrawerKt** 与 **Krate** 库的作者；偶尔沉迷 StackOverflow | **尤其深刻影响了第 1-6 章**；建议**修改章节名称**、支持**书籍重组**、贡献了许多重要想法 |
| **David Blanc** | 法国 INSA 计算机科学毕业；**8 年 Java 工程师**；2012 年转向 iOS/Android 移动开发；2015 年专注 Android，加入 BPCE 银行集团 IT 部门 i-BP 任 Android 专家；自 **1.0** 起热衷 Kotlin | 给出**大量切中要害的修正**，**几乎为所有章**修正措辞；提出了一些好例子与有用的想法 |
| **Jordan Hansen** | 10 岁起断续编程，犹他大学毕业后全职开发；自 **0.6** 起评估 Kotlin、**0.8** 起以其为主要语言；是把 Kotlin 带入其整个组织的有影响力的团队成员 | **影响了本书的大部分内容**，对**代码片段与标题**也留下大量修正与建议；建议**深入解释 DSL**，以及**如何精简讲单元测试的 item**；**维护了正确的技术措辞** |
| **Juan Ignacio Vimberg** | — | 在**最难的部分 Part 3: Efficiency** 中最活跃的评审者；也深刻影响**第 1-4 章**；建议**展示正确的基准测试**，并**描述语义化版本（Semantic Versioning）** |
| **Kirill Bubochkin** | — | 全书范围内留下**极其切中要害、经过深思熟虑**的评论 |
| **Fabio Collini** | — | 出色的评审，**尤其是第 4 章与第 5 章**；提出**工厂方法可以是 `inline` 而构造函数不行**、以及**配置可以存放在 [[data class]] 中**等有启发的观点 |
| **Bill Best** | — | 影响**第 6-8 章**的重要评审者，留下重要修正 |
| **Geoff Falk** | — | 帮助改进**语言、语法与部分代码片段**，尤其是**第 2 章与第 5 章** |
| **Danilo Herrera** | — | 影响**第 3 章**，并**深刻影响第 4 章：Abstractions design** |
| **Allan Caine** | — | **深刻影响第 5 章：Objects creation** |
| **Edward Smith** | — | **深刻影响第 6 章：Class design** |
| **Juan Manuel Rivero** | — | 评审了**第 6、7、8 章** |

### 其他致谢（p18）

| 对象 | 致谢事由 |
|---|---|
| **Nicola Corti** | 出色的建议与措辞改进 |
| **Marta Raźniewska** | 绘制了**每一部分开头的插画（drawings）** |
| **最活跃的 alpha 测试者** | **Pablo Guardiola、Hubert Kosacki、Carmelo Iriti、Maria Antonietta Osso** |
| **所有人** | 通过**传播本书消息**或**分享反馈与感受**来帮助本书的人 |

> [!info] 建议复习原书图表：第 16-18 页 - 评审者照片与简介
> 核心结论：评审者阵容覆盖**全书三个 Part 与各章**（Márton 主导 1-6 章、Juan Ignacio 主导 Part 3、Bill Best 主导 6-8 章），说明本书**各部分都经过该领域实践者的审阅**；插画由 Marta Raźniewska 绘制，用于分隔各 Part。

---

## Part 1: Good code（p19）

> [!note] 引言结尾 / 正文起点
> 第 19 页是 **Part 1: Good code** 的**分隔页（页码标为 13，即书籍内部页码）**，引言到此结束，正文从 **Chapter 1: Safety（p14 / 书籍内部页码）** 开始。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. JavaScript、Scala、Java 三门语言**当初**分别是为什么目的被创造出来的？各自的關鍵细节（10 天 / 大学 / Green Team）是什么？
> 2. 作者说 Kotlin 的故事有**哪两点不同**？请说出具体年份（2010 / 2016 年 2 月）。
> 3. 为什么早期提案里的 Kotlin 代码「看起来几乎完全不像今天的 Kotlin」？
> 4. Kotlin 对「新概念」的态度是什么？它引入了哪个少数新概念作为例子？
> 5. 为什么 JetBrains 特别适合设计 Kotlin（两条理由）？
> 6. IntelliJ / Eclipse 的代码分析用的是**什么编译器**？这带来了哪三项后果？
> 7. 为什么「经典优化提示不需要写进书里」？
> 8. Kotlin 哲学的中心点是什么？请列出**五项业务需求**（中英文）。
> 9. 自动测试解决的是什么具体问题？[[SOLID]] 与单一职责原则分别由谁提出/推广？
> 10. 请列出 Kotlin 团队用作设计决策参考点的**五项价值**，以及**作者自己补充的那一项**。
> 11. Kotlin 被有意保持在 **beta 多久**？为什么要这么久？
> 12. 本书的主要目标是什么？为什么「只知道特性和标准库不够」？
> 13. 本书受哪些编程经典影响（至少说出 4 本/类）？
> 14. 与 *Effective Java* 相比，本书有**哪三点不同**？「Kotlin 不担心弃用」的底气来自什么？
> 15. 本书不教什么？作者推荐的两份入门资源分别是什么（含作者名）？
> 16. 作者假定即使是资深开发者也可能不懂、因而会讲解的**六个概念**是什么？
> 17. 三个 Part 各自面向谁、讲什么？为什么第一章讲 Safety「不是巧合」？
> 18. 为什么「代码不只是给编译器的」？这句话支撑哪一章？
> 19. Part 2 Code design 为什么**开头略偏抽象**？它为哪类开发者尤其重要？
> 20. Part 3 Efficiency 的规则**是否以开发时间或可读性为代价**？谁最需要它？
> 21. Item 的设计哲学是什么？请以 “Limit mutability” 为例说明「标题即触发」的含义。
> 22. 章节组织的**两条规律**分别是什么？请各举两个例子。
> 23. 作者建议**怎么读**这本书？「可以跳章」与「章内要从头读」这两条如何不矛盾？
> 24. 三个标签（Not Kotlin-specific / Basics / Edu）分别是什么意思？各自对应哪些 item 编号？
> 25. 哪些 item **同时带有两个标签**？为什么这不是笔误？
> 26. 读者反馈该发到哪个邮箱？
> 27. 主要评审者中，谁主导第 1-6 章、谁主导 Part 3 Efficiency、谁主导第 6-8 章？
> 28. Fabio Collini 提出的有启发观点是什么（`inline` 工厂方法 / `data class` 存配置）？谁绘制了各 Part 开头的插画？

## 相关笔记

- [[Kotlin]]
- [[JetBrains]]
- [[智能转换]]
- [[类型推断]]
- [[标准库]]
- [[SOLID]]
- [[单一职责原则]]
- [[属性委托]]
- [[委托属性]]
- [[泛型]]
- [[DSL]]
- [[data class]]
- [[内联函数]]
- [[序列]]
- [[Effective Kotlin]]
- [[Kotlin in Action 2nd]]
- [[单元测试]]
- [[平台类型]]
- [[命名参数]]
- [[最佳实践]]