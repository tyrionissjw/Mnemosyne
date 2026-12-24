---
title: "第3章 可复用性 Reusability（Item 19-25）"
source: "Effective Kotlin Best Practices (Marcin Moskala) (z-library.sk, 1lib.sk, z-lib.sk).pdf"
book: "Effective Kotlin"
author: "Marcin Moskala"
tags:
  - 编程语言
  - Kotlin
  - 最佳实践
  - 复习笔记
date: 2026-10-03
type: review-note
pages: "137-183"
status: 精读完成
rating: 核心必复习
source_chars: 56853
---

# 第3章 可复用性 Reusability（Item 19-25）

> [!info] 单章全览（p137-183）
> 本篇已把原先的上/下半篇合并为一篇：**前半篇 p137-160**，**后半篇 p161-183**。原有小节、代码块、Callout、页码标注与图表索引全部保留。


> [!abstract] 本章主线（p137-138）
> 本章回答一个问题：**哪些代码该抽出来复用，哪些不该**。
> 1. 开场用 `System.out.print` 说明复用有多值钱 —— 真要从零实现它，得用 C + [[JNI]] 为**每个操作系统各写一遍**（`java.io` 一起消失的话），实现一次已经够可怕，每个项目都实现一遍是噩梦。Android View、HTTP(S) 协议、`Iterable.sorted` 同理。
> 2. 但复用**和它的威力一样危险**：`print` 的一处小改动能击穿无数程序。**从 A 和 B 抽出公共部分后：要同时改两者变容易了，只改其中一个变难且更易出错。**
> 3. Item 19（[[DRY]] / 不重复知识）：区分「同一份知识」与「只是长得像的两份知识」。
> 4. Item 20（不重复通用算法）：不含 [[业务逻辑]] 的算法一律复用，优先 [[标准库]]，缺失的自己写成 [[扩展函数]]。
> 5. Item 21（[[委托属性]]）：用属性委托抽取**属性级别的通用模式**（lazy / observable / 依赖注入 / 视图绑定）。
> 6. Item 22（[[泛型]]）：类型参数化是最强的复用手段之一，配合 Item 23 不遮蔽类型参数、Item 24 型变、Item 25 跨平台公共模块。
>
> **一句话记忆**：本章比全书其他章更偏理论（作者原话：想看具体规则可以跳过），但它是「抽取 or 不抽取」的判据来源 —— **先问「它们会一起改还是分开改」，再决定抽不抽**。

> [!tip] 复习路线建议
> - 本章知识来自「多年实践的观察」，作者明确说：**靠年头积累太慢，本章给出可系统化复用的通用规则**。
> - 复习时抓住两条对立原则的平衡：**DRY（不重复知识）** vs **SRP（单一职责，防误抽）**。
> - 每节都按「规则 → 为什么 → 反例 → 正例 → 例外与取舍」五段式回忆，能默写出[[扩展函数]]与[[委托属性]]的取舍理由即过关。

---

## 本章结构概览（Item 19-25）

| Item | 主题 | 起始页 | 核心问题 |
|---|---|---|---|
| 19 | Do not repeat knowledge | p139 | 什么时候**不该**抽公共代码？ |
| 20 | Do not repeat common algorithms | p148 | 通用算法为什么必须复用？ |
| 21 | Use property delegation | p153 | 属性级别的通用模式怎么抽？ |
| 22 | Use generics when... | p159 | 类型参数化如何提升复用性？ |
| 23 | Avoid shadowing type parameters | p164 | （后半篇）类型参数遮蔽有什么坑？ |
| 24 | Consider variance | p166 | （后半篇）`out`/`in` 型变怎么选？ |
| 25 | Reuse between different platforms | p179 | （后半篇）跨平台如何抽公共模块？ |

> [!info] 章节开篇（p137）语料说明
> 页脚含一条延伸阅读链接：*How System.out.println really works*（`https://luckytoilet.wordpress.com/2010/05/21/how-system-out-println-really-works/`）；另一条脚注指向 Slack 前身游戏 Glitch 的演讲（p141）。均为**原书脚注，非正文考点**。

---

### Item 19: Do not repeat knowledge（p139）

> [!abstract] 本节主线
> **规则**：项目里出现复制粘贴，十有八九做错了。也叫 [[DRY]]（Don't Repeat Yourself，出自《The Pragmatic Programmer》），与 SSOT（Single Source of Truth，单一真相来源）同源；反讽式的说法是 WET 反模式（**We Enjoy Typing / Waste Everyone's Time / Write Everything Twice**）。
> 但 DRY **常被误用和滥用**，所以必须先搞清楚「知识」的定义。

#### 19.1 什么是 knowledge（p139-140）

「知识」在编程里的宽泛定义：**任何一条有意图的信息（any piece of intentional information）**。

| 表达方式 | 说明 |
|---|---|
| 代码 | 最常见 |
| 数据 | 配置、常量 |
| **代码/数据的缺失** | 也算知识 —— 表示**我要用默认行为** |
| 继承但不重写方法 | 等价于声明「该方法行为与父类一致」 |

按这个定义，**项目里的一切都是某种知识**：算法该怎么跑、UI 长什么样、期望得到什么结果；表达手段可以是代码、配置或模板。最终每一小片程序都是能被某个工具、虚拟机或其他程序理解的信息。

> [!note] 两类特别重要的知识（p140）
> 1. **Logic（逻辑）** —— 期望程序如何表现、长什么样。
> 2. **Common algorithms（通用算法）** —— 为达成该表现而实现的算法。
>
> **关键差异**：业务逻辑随时间**频繁变化**；通用算法一旦定义**基本稳定**（只可能被优化或被另一个算法整体替换）。
> 正因这个差异，作者把「算法」留给 Item 20，本 Item 只谈「逻辑」。

#### 19.2 为什么：Everything can change（p140-142）

> [!note] 核心考点
> 编程里唯一的常量是**变化**。10-20 年前的流行应用/网站，有哪一个没变过？Android 2008 发布，Kotlin **第一个稳定版 2016** 发布。不仅技术，语言本身也变得很快。

爱因斯坦的段子（p140-141）：学生抱怨考题和去年一模一样，爱因斯坦回答「题一样，但**答案完全不同**」。→ **连你以为基于法律或科学而恒定不变的东西，某天也会变。没有什么是绝对安全的。**

典型的变更来源：
- 公司对用户需求/习惯了解得更多；
- 设计标准变了；
- 需要适配平台、库、工具的变更。

现在多数项目**每隔几个月**就会改需求和部分内部结构，这常常是我们主动想要的（敏捷流程本就支持需求持续变化）。**Slack 最初是一款叫 Glitch 的游戏**：游戏没成，但客户喜欢它的沟通功能。

> [!warning] 变更最大的敌人 = 知识重复
> 要改的东西如果在很多地方重复：**你得先搜索出所有重复点，然后逐一修改**。搜索本身令人沮丧，而且还有两个真实问题：
> 1. **漏改** —— 忘了某些重复点。
> 2. **无法一致地改** —— 有些副本已被集成进别的功能、已被单独改过，很难用同样方式全改一遍。
>
> 结果：**项目可扩展性变差、更脆弱（less scalable and more fragile）**。

**两个具体例子（p142）**

| 场景 | 重复时的后果 | 单一定义时的做法 |
|---|---|---|
| 全项目通用的 button，外观在每个使用点各写一遍 | 设计师改样式 → 全项目搜索、逐处改 → 还要请测试确认没漏 | 定义**自定义 style / 自定义 view（component）**代表它 |
| 数据库表名改了，SQL 散落在文本里 | 漏改某条 SQL → 极难排查的错误 | 用 **ORM（Hibernate）** 或 **DAO（Exposed）** 把表结构只定义一次 |

> [!info] 与 Item 27 的呼应（p142）
> 上述方案（style / component / ORM / DAO）都是**不同类型的抽象**，各自防住不同种类的冗余；原书把抽象的系统分析放在 **Item 27: Use abstraction to protect code against changes**（见本篇后半篇 / 第 4 章笔记）。

#### 19.3 什么时候**允许**代码重复（p142-143）

> [!note] 判据（全书本章最重要的一句问句）
> **Are they more likely going to change together or separately?**
> （这两块代码更可能**一起改**，还是**分开改**？）
>
> 理由直白：抽出公共部分后「一起改」变容易，「只改一个」变难。这个权衡就是抽取动作最大的后果。

**反例：两个独立 Android App 的构建配置**

两个 App 在同一个项目里，构建工具配置长得像 → 很想抽出来。但抽了会怎样？

- App 相互独立，改配置时**多半只需要改其中一个**；抽出后改动**更难而非更容易**。
- **读配置也更难**：配置本来有样板代码，但开发者已经熟悉；一旦做抽象，等于**设计了一套自己的 API**，使用者还要再学一遍。
- 这正是「**抽了概念上并非同一份知识的东西**」的典型后果。

> [!tip] 一条实用启发式
> 如果业务规则**来自不同来源（different sources）**，就假定它们更可能**独立变化**。对这种情况甚至有一条专门防误抽的规则：**单一职责原则（SRP）**。

#### 19.4 单一职责原则 Single Responsibility Principle（p143-144）

SRP（[[SOLID]] 之一）的经典表述：**A class should have only one reason to change（一个类应该只有一个修改的理由）**。

Robert C. Martin 在《Clean Architecture》里的简化版表述：**不应该出现「两个 actor 需要修改同一个类」的情况**。

- **actor = 变更的来源（a source of change）**。
- 常被人格化为**不同部门、彼此不了解对方领域**的开发者。
- **哪怕项目里只有一个开发者，只要有多个经理，也要当成不同的 actor** —— 那就是两个互不了解彼此领域的变更来源。
- 两个 actor 编辑同一块代码**尤其危险**。

#### 19.5 反例：Student 类被两个部门共用（p144-145）

场景：大学项目里 `Student` 同时被**奖学金部门（Scholarships）**和**认证部门（Accreditations）**使用：

- `isPassing` —— 认证部门加的，回答「这个学生是否通过」。
- `qualifiesForScholarship` —— 奖学金部门加的，回答「分数是否够申请奖学金」。

两者都要算「上学期累计学分」，于是有人抽了个 `calculatePointsFromPassedCourses`：

```kotlin
// 反例：两个 actor 共用一个 private helper
class Student {
    // ...

    fun isPassing(): Boolean =
        calculatePointsFromPassedCourses() > 15

    fun qualifiesForScholarship(): Boolean =
        calculatePointsFromPassedCourses() > 30

    private fun calculatePointsFromPassedCourses(): Int {
        //...
    }
}
```

> [!warning] 事故链条（这是本节最该记住的推理）
> 1. 规则变了：院长决定**不重要的课程不计入奖学金学分**。
> 2. 被派去改动的开发者打开 `qualifiesForScholarship` → 发现它调用 private 方法 `calculatePointsFromPassedCourses` → 直接改这个 private 方法跳过不计分的课程。
> 3. **无意中同时改掉了 `isPassing` 的行为** —— 本该通过的学生被告知**这学期挂了**。
>
> 更麻烦的是：private 函数**极少被一个以上的函数调用**，所以开发者**根本没预期**这个 private 函数还被另一个职责完全不同的属性用着。
> 单元测试（原书 Item 10: Write unit tests）本可拦住它，但本节先不谈这层。

> [!note] 本质问题
> 位于**很近的位置（同一个 class / 同一个 file）**的职责，极易被耦合起来。

#### 19.6 正例：把职责拆到不同模块（p146-147）

思路一（重武器）：拆成 `StudentIsPassingValidator` 与 `StudentQualifiesForScholarshipValidator` 两个类 —— 但**在 Kotlin 里不必动用这种重炮**（详见 Chapter 4: Design abstractions）。

思路二（Kotlin 式）：把 `qualifiesForScholarship` 和 `calculatePointsFromPassedCourses` 定义为 **`Student` 上的扩展函数，放在不同模块里** —— 一个模块由奖学金部门负责，另一个由认证部门负责：

```kotlin
// scholarship module
fun Student.qualifiesForScholarship(): Boolean {
    /*...*/
}

// accreditations module
fun Student.calculatePointsFromPassedCourses(): Boolean {
    /*...*/
}
```

至于「算学分」这段真的要复用怎么办？**两种安全做法**：

1. **放在两个部门共用的模块里，作为公共的 public 函数** —— 既然是公共契约，任何人想改都得改契约并调整所有调用方。
2. **各写各的 helper 函数**，两个部门各自一份。

两者都安全；**不安全的只有「一个 private helper 被两方共用」**这一种。

> [!note] SRP 教给我们的两件事（p146-147）
> 1. 来自**两个不同来源**的知识极可能**独立变化**，应当视为**不同的知识**。
> 2. 必须把不同的知识**分开**，否则**复用那些本不该被复用的部分**的诱惑会一直存在。

#### 19.7 例外与取舍 / Summary（p147）

> [!note] 取舍总结
> - 若一批元素有相似部分，且**很可能需要为所有实例一起改** → **抽出来**，省下全项目搜索 + 逐处更新的时间。
> - 若相似部分**来自不同来源** → **拆开**，防止无意修改。作者强调：**「保护自己不被无意修改」这一面往往更重要**。
> - 两个极端都不健康：作者见过太多人被 DRY 的字面意思吓到，**看到任意两行相似的代码就起疑**。
>
> **设计信息系统是一门艺术（it is an art），需要时间和大量实践。**

---

### Item 20: Do not repeat common algorithms（p148）

> [!abstract] 本节主线
> **规则**：不要重复实现通用算法。这里的「算法」指**不含项目业务逻辑、与项目无关**的模式 —— 可以抽到独立模块甚至独立库里：数学运算、集合处理、任何通用行为。

- 有的算法又长又复杂（**优化过的排序算法**）；
- 也有很多极简的例子，比如**把数值强制限制在范围内（coercion）**。

#### 20.1 反例 → 正例：coerceIn（p148）

```kotlin
// 反例：手写范围钳制
val percent = when {
    numberFromUser > 100 -> 100
    numberFromUser < 0 -> 0
    else -> numberFromUser
}
```

```kotlin
// 正例：stdlib 已提供扩展函数 coerceIn
val percent = numberFromUser.coerceIn(0, 100)
```

#### 20.2 为什么：抽取通用算法的四个收益（p148-149）

| # | 收益 | 原书论证 |
|---|---|---|
| 1 | **编程更快** | 一次调用比一整套算法（一串步骤）短得多 |
| 2 | **有名字** | 认**概念名**即可，不必读实现去辨认。对熟悉者更省力；对新人短期略难，但**学会这些名字是值得的投资** |
| 3 | **消除噪声，更容易发现异常点** | 长算法里极易藏入非典型逻辑。对比 `sortedBy` 与 `sortedByDescending`：**函数体几乎一模一样**，但调用处排序方向一目了然；若每次手写，很容易搞混是自然序还是逆序。**注释也救不了** —— 实践表明开发者改代码不更新注释，久了大家不再信任注释 |
| 4 | **只优化一次，处处受益** | 优化在函数内部完成，所有调用点自动获利 |

> [!note] 记忆锚点
> 收益 3 的论证方式是**「函数体几乎相同但名字不同」**：`sortedBy` / `sortedByDescending` 说明**命名的价值恰恰在于区分那些实现极其相似的算法**。

#### 20.3 学习标准库 Learn the standard library（p149）

> [!note] 核心考点
> **通用算法几乎总是已经被别人实现过了。** 大多数「库」本质上就是通用算法的集合；其中最特殊的是 **stdlib（[[标准库]]）** —— 一个庞大的工具集，**主要以扩展函数的形式定义**。
>
> 学 stdlib 函数**很吃力，但值得**。不学，就会**一遍遍重复发明轮子**。

**实战反例（p150，取自开源项目）**

```kotlin
// 反例：forEach + 手动 new + 逐个赋值 + add
override fun saveCallResult(item: SourceResponse) {
    var sourceList = ArrayList<SourceEntity>()
    item.sources.forEach {
        var sourceEntity = SourceEntity()
        sourceEntity.id = it.id
        sourceEntity.category = it.category
        sourceEntity.country = it.country
        sourceEntity.description = it.description
        sourceList.add(sourceEntity)
    }
    db.insertSources(sourceList)
}
```

**原书的三点批评**：
1. 这里的 `forEach` **毫无用处**，相比普通 `for` 循环看不出任何优势；真正发生的是**从一种类型映射到另一种类型** → 该用 `map`。
2. `SourceEntity` 的构造方式是 **JavaBean 模式，在 Kotlin 里已过时** → 应改用**工厂方法或主构造器**（见 Chapter 5: Objects creation）。
3. 若因故必须保留 JavaBean 写法，**至少**用 `apply` 隐式设置单个对象的全部属性（[[作用域函数]]）。

```kotlin
// 正例：map + apply
override fun saveCallResult(item: SourceResponse) {
    val sourceEntries = item.sources.map(::sourceToEntry)
    db.insertSources(sourceEntries)
}

private fun sourceToEntry(source: Source) = SourceEntity()
    .apply {
        id = source.id
        category = source.category
        country = source.country
        description = source.description
    }
```

> [!warning] 易错点
> 别把 `forEach` 当成「函数式」的标配 —— **识别不出 `map` 这类真实模式时，`forEach` 只是把一个循环写得更啰嗦**。

#### 20.4 自己实现 utils（p151-152）

总有 stdlib 没覆盖的算法，例如**求集合里所有数字的乘积（product）**。它是公认的抽象，适合定义为通用工具函数：

```kotlin
fun Iterable<Int>.product() =
    fold(1) { acc, i -> acc * i }
```

> [!note] 何时可以「只写一次」
> **不必等到第二次使用才抽**：`product` 是**公认的数学概念**，名字对开发者应当清晰，后来者会很高兴它已经存在。
> 但反过来 —— **重复实现同一结果的函数是坏习惯**：每个函数都要被**测试、记住、维护**，都算**成本**。所以**动手之前先搜索是否已存在同名函数**，不要定义用不到的函数。

#### 20.5 为什么首选扩展函数（p151-152）

抽取通用算法的手段很多：顶层函数、[[委托属性]]、类…… 但**扩展函数是很好的选择**，理由：

| 对比对象 | 扩展函数的优势 |
|---|---|
| 一般函数 | **函数不持有状态**，最适合表达行为，**尤其是无副作用时** |
| 顶层函数（top-level） | 扩展函数**只会在具体类型的对象上被提示出来**（IDE 补全更精准） |
| — | 修改**扩展接收者（extension receiver）**比修改参数**更符合直觉** |
| 对象上的方法 | 扩展**更容易被找到**：`"Text".isEmpty()` 比 `TextUtils.isEmpty("Text")` 好找 —— 敲下 `.` 就能看到所有可用扩展；而 `TextUtils` 你得**猜它藏在哪**，还要在一堆不同库的 util 对象里翻 |
| — | 调用**方法**时容易把它和**本类/父类的方法**混淆，而两者预期行为差别很大；**顶层扩展函数没有这个问题**，因为它必须作用在一个对象上被调用 |

> [!note] Summary（p152）
> 不要重复通用算法。**先假设 stdlib 里已有**（所以要学标准库）；若确实缺失、或某个算法你用得特别频繁，**在项目里自己定义**，且**优先实现为扩展函数**。

---

### Item 21: Use property delegation to extract common property patterns（p153）

> [!abstract] 本节主线
> **规则**：用**属性委托（property delegation）**抽取**通用的属性行为模式** —— 这是 Kotlin 引入的、专门支持复用的新特性，提供了一条**通用（universal）**的属性模式抽取路径。
>
> 对照：在**不支持抽取该模式的语言（Java、JavaScript）**里，lazy 属性**每次需要就得重新实现一遍**；Kotlin 用 `by lazy` 一行解决。

#### 21.1 两个开箱即用的模式（p153）

```kotlin
// 模式一：lazy —— 首次使用时才初始化
val value by lazy { createValue() }
```

```kotlin
// 模式二：observable —— 每次变化时做点事
var items: List<Item> by
    Delegates.observable(listOf()) { _, _, _ ->
        notifyDataSetChanged()
    }

var key: String? by
    Delegates.observable(null) { _, old, new ->
        Log.e("key changed from $old to $new")
    }
```

`observable` 的两个真实用途：**列表 adapter 数据变化后重绘**、**记录属性的所有变更日志**。

> [!note] lazy 与 observable 并不特殊（p154）
> 原书脚注 28：**与 Swift、Scala 不同，Kotlin 的 `lazy` 不是内建语言特性**。它们能被抽出来，靠的是更通用的**属性委托机制** —— 同一个机制还能抽出 View / Resource Binding、**依赖注入（严格说是 Service Location）**、Data Binding。
> 这些模式在 **Java 里大多需要注解处理（annotation processing）**，而 Kotlin 可以用**简单、类型安全的属性委托**替代（[[委托属性]] + [[Koin]] 式 Service Location 就是典型组合）。

**同类的委托式 API 一览（p154）**

```kotlin
// View and resource binding example in Android
private val button: Button by bindView(R.id.button)
private val textSize by bindDimension(R.dimen.font_size)
private val doctor: Doctor by argExtra(DOCTOR_ARG)

// Dependency Injection using Koin
private val presenter: MainPresenter by inject()
private val repository: NetworkRepository by inject()
private val vm: MainViewModel by viewModel()

// Data binding
private val port by bindConfiguration("port")
private val token: String by preferences.bind(TOKEN_KEY)
```

#### 21.2 反例：手写的日志 getter/setter（p154-155）

假设要追踪若干属性的使用情况，写自定义 getter/setter：

```kotlin
// 反例：两个属性，类型不同，但行为几乎一模一样
var token: String? = null
    get() {
        print("token returned value $field")
        return field
    }
    set(value) {
        print("token changed from $field to $value")
        field = value
    }

var attempts: Int = 0
    get() {
        print("attempts returned value $field")
        return field
    }
    set(value) {
        print("attempts changed from $field to $value")
        field = value
    }
```

> [!note] 判定
> 两者**类型不同但行为近乎一致** → 是**可重复的模式**，项目里很可能还会再需要 → 该抽。

#### 21.3 为什么：委托的机制（p155）

委托基于一个观念：**属性由其访问器（accessors）定义** —— `val` 只有 getter，`var` 有 getter + setter；而这些方法可以**委托给另一个对象的方法**：

- getter → 委托到 `getValue`
- setter → 委托到 `setValue`
- 把这个对象放在 **`by` 关键字的右侧**

**正例：自定义 LoggingProperty 委托**

```kotlin
var token: String? by LoggingProperty(null)
var attempts: Int by LoggingProperty(0)

private class LoggingProperty<T>(var value: T) {
    operator fun getValue(
        thisRef: Any?,
        prop: KProperty<*>
    ): T {
        print("${prop.name} returned value $value")
        return value
    }

    operator fun setValue(
        thisRef: Any?,
        prop: KProperty<*>,
        newValue: T
    ) {
        val name = prop.name
        print("$name changed from $value to $newValue")
        value = newValue
    }
}
```

#### 21.4 `by` 编译成什么（p156-157）

> [!note] 核心考点（反编译视角）
> 上面那个 `token` 属性会被编译成**类似**下面的代码（脚注 29：**顶层属性时 `this` 处会是 `null`**）：

```kotlin
@JvmField
private val `token$delegate` =
    LoggingProperty<String?>(null)
var token: String?
    get() = `token$delegate`.getValue(this, ::token)
    set(value) {
        `token$delegate`.setValue(this, ::token, value)
    }
```

要点：
1. 委托对象被存成 `` `token$delegate` `` 字段；
2. `getValue` / `setValue` **不只拿到值**，还拿到**属性的绑定引用（bounded reference）**与**上下文（`this`）**；
3. **属性引用**最常用于取属性名（`prop.name`），有时用于读注解信息；
4. **上下文**告诉委托「这个属性被用在什么地方」。

#### 21.5 高级技巧：按上下文重载 getValue（p157-158）

> [!tip] 技巧
> 可以有**多个 `getValue` / `setValue`，只是上下文（context）类型不同** —— 不同场景会自动选中不同的那个。
> 于是可以做出「**在不同种类的 View 里行为不同**」的委托：

```kotlin
class SwipeRefreshBinderDelegate(val id: Int) {
    private var cache: SwipeRefreshLayout? = null

    operator fun getValue(
        activity: Activity,
        prop: KProperty<*>
    ): SwipeRefreshLayout {
        return cache ?: activity
            .findViewById<SwipeRefreshLayout>(id)
            .also { cache = it }
    }

    operator fun getValue(
        fragment: Fragment,
        prop: KProperty<*>
    ): SwipeRefreshLayout {
        return cache ?: fragment.view
            .findViewById<SwipeRefreshLayout>(id)
            .also { cache = it }
    }
}
```

> [!warning] 易错点
> 两个 `getValue` 的**区别只在第一个参数（接收者/上下文）类型**：`Activity` 版用 `activity.findViewById`，`Fragment` 版用 `fragment.view.findViewById`。**忘记写 `fragment.view` 而直接用 `fragment.findViewById` 是 Fragment 场景的经典 bug**。

#### 21.6 最小契约与扩展形式（p158）

成为委托对象的**最低要求**：

| 属性类型 | 需要的 operator |
|---|---|
| `val` | 只需 `getValue` |
| `var` | 需要 `getValue` + `setValue` |

而且这些方法**既可以是成员函数，也可以是扩展函数**。例如 **`Map<String, *>` 可以直接当委托用**：

```kotlin
val map: Map<String, Any> = mapOf(
    "name" to "Marcin",
    "kotlinProgrammer" to true
)
val name by map
print(name) // Marcin
```

之所以可行，是因为 stdlib 里有这个扩展：

```kotlin
inline operator fun <V, V1 : V> Map<in String, V>
    .getValue(thisRef: Any?, property: KProperty<*>): V1 =
    getOrImplicitDefault(property.name) as V1
```

#### 21.7 stdlib 里必须知道的四个委托（p158-159）

| 委托 | 用途 |
|---|---|
| `lazy` | 首次使用时才初始化（**非内建**，靠委托机制实现） |
| `Delegates.observable` | 每次赋值后回调 |
| `Delegates.vetoable` | 可以**否决**这次赋值 |
| `Delegates.notNull` | 非空但延迟赋值的属性 |

> [!note] Summary（p159）
> **属性委托对属性拥有完全控制**，且几乎掌握关于上下文的全部信息 → 理论上**可以抽出任何属性行为**。`lazy` 和 `observable` 只是标准库里的两个例子。
> 属性委托是**抽取属性模式的通用手段**，实践中这类模式**花样繁多**。它是每个 Kotlin 开发者工具箱里**强大而通用的特性**：掌握了它，抽取公共模式、设计更好的 API 就**多了一种选择**。

---

### Item 22: Use generics when implementing common algorithms（p160）

> [!abstract] 本节主线（开篇，p160）
> **规则**：实现通用算法时用[[泛型]]。
> **类比**：正如可以把**值**作为参数传给函数，也可以把**类型**作为**类型参数（type argument）**传进去。接受类型参数（即拥有类型参数）的函数叫**泛型函数**。

```kotlin
// stdlib 的 filter，带类型参数 T
inline fun <T> Iterable<T>.filter(
    predicate: (T) -> Boolean
): List<T> {
    val destination = ArrayList<T>()
    for (element in this) {
        if (predicate(element)) {
            destination.add(element)
        }
    }
    return destination
}
```

> [!note] 类型参数的收益（p160）
> 有了 `T`，编译器能**进一步检查和正确推断类型**，让程序更安全、写起来更舒服。
> 例：用 `filter` 时，编译器**知道 lambda 参数与集合元素同类型**（`predicate` 是一个 [[高阶函数]] 参数）。

**脚注 30（语法位置）**：
- **函数**：类型参数写在 `fun` 关键字与函数名之间的尖括号里；
- **类/接口**：类型参数写在其**名字之后**的尖括号里。

> [!warning] 关键限制（脚注 31）
> 类型参数的**所有好处都是给程序员的，不是给编译后的程序的**。
> **泛型在运行时基本没用，因为受 [[JVM]] 字节码限制，编译期会被[[类型擦除]]（erased）；只有 `reified` 类型不被擦除。**
> → 这是 [[内联函数]] + `reified` 存在的理由，也是「为什么 `list is List<String>` 编译不过」的根因。

> [!info] 续接说明
> Item 22 在前半篇（p160）只开了头，**完整论证与后续 Item 23 / 24 / 25 见后半篇（p161-183）**。

---

---


> [!abstract] 本篇主线（p161-183）
> 承接前半篇（Item 19-21 + Item 22 开篇），本篇把「复用」从**算法层面**推到**类型层面**与**工程层面**：
> 1. **Item 22（续，p161-163）** —— 泛型为什么是通用算法的载体，以及**泛型约束**（`T : Comparable<T>`、`where` 多重上界）。
> 2. **Item 23（p164-165）** —— **不要遮蔽类型参数**：类类型参数被函数类型参数遮蔽后，两者彼此独立，编译器**不会警告**，极易埋雷。
> 3. **Item 24（p166-179）** —— **为泛型考虑型变**：`out`（协变）/ `in`（逆变）/ 默认不变；函数类型天然 `in` 参数 + `out` 返回值；`List` 协变 vs `MutableList` 不变的安全性根源；以及型变修饰符的**位置限制**（协变不能出现在 `in` 位置等）。
> 4. **Item 25（p179-183）** —— **跨平台复用：抽取公共模块**（Kotlin Multiplatform 的 common module 思路）。
>
> **一句话记忆**：泛型是「把类型当参数」，但**擦除**决定了它只服务于编译期；`out` = 生产者（只读输出），`in` = 消费者（只写输入）；跨平台的复用单位是**公共模块**。

> [!tip] 复习路线建议
> - 先复习前半篇 Item 22 的开篇（类型参数写在 `fun` 与名字之间、擦除），再看本篇的约束与型变。
> - Item 24 是本章**最长、最容易有知识盲区**的一节：作者明说「**连有经验的 Kotlin 开发者也常在 variance modifiers 上有缺口**」。
> - 型变要能默画：`Cup<out T>` → `Cup<Puppy>` 是 `Cup<Dog>` 的子类型；`Cup<in T>` → 反过来。

---

## 后半篇结构概览（p161-183）
| Item | 主题 | 起始页 | 核心问题 |
|---|---|---|---|
| 22（续） | Generic constraints | p161 | 类型参数怎么加约束、多重上界怎么写？ |
| 23 | Avoid shadowing type parameters | p164 | 类型参数被遮蔽为什么特别危险？ |
| 24 | Consider variance for generic types | p166 | `out`/`in`/不变怎么选？为什么 `List` 协变而 `MutableList` 不变？ |
| 25 | Reuse between different platforms | p179 | 多平台之间怎么复用代码？ |

> [!info] 语料说明
> 原书 p167 有一张**型变示意图**（"Those variance modifiers are illustrated in the below diagram"），以及 p169 一张**函数类型层级图**；PDF 抽取后**图本身未进入语料**，复习时请回到原书对应页看图。结论见下文 `[!info]` 卡片。

---

### Item 22（续）：Generic constraints 泛型约束（p161-163）

> [!abstract] 本节主线
> 承接 p160：类型参数让编译器**强制**只能传正确类型的元素（往 `MutableList<Int>` 里 add `Int`），也让 `Set<User>` 取出的元素**被推断为 `User`**。
> 作者强调：**Kotlin 的泛型支持很强，但理解得不好** —— 连有经验的开发者也常缺一块，尤其是 **variance modifiers**，所以本 Item + Item 24 专门讲。

#### 22.1 约束的写法（p161-162）

在类型参数后用**冒号 + 超类型**设约束；**这个类型还可以引用前面的类型参数**：

```kotlin
fun <T : Comparable<T>> Iterable<T>.sorted(): List<T> {
    /*...*/
}

fun <T, C : MutableCollection<in T>>
    Iterable<T>.toCollection(destination: C): C {
    /*...*/
}

class ListAdapter<T: ItemAdaper>(/*...*/) { /*...*/ }
```

> [!note] 为什么约束有用
> **加了约束，该类型的实例就能使用这个超类型提供的所有方法。**
> - `T : Iterable<Int>` → 我们知道可以迭代 `T`，且迭代器返回的元素是 `Int`。
> - `T : Comparable<T>` → 我们知道这个类型**可以和自己比较**（这正是 `sorted()` 能成立的前提）。
> - `T : Any` → 常见选择，表示**任意非空类型**（可空类型被排除）。

```kotlin
// R : Any 的经典用途：mapNotNull 的结果列表不含 null
inline fun <T, R : Any> Iterable<T>.mapNotNull(
    transform: (T) -> R?
): List<R> {
    return mapNotNullTo(ArrayList<R>(), transform)
}
```

#### 22.2 多个上界用 where（p162-163）

```kotlin
fun <T: Animal> pet(animal: T) where T: GoodTempered {
    /*...*/
}

// OR
fun <T> pet(animal: T) where T: Animal, T: GoodTempered {
    /*...*/
}
```

> [!warning] 易错点
> 两种写法**等价**：一种把第一个约束写在尖括号里、其余放 `where`；另一种**全部约束都放 `where`**。混用时注意**不要漏约束** —— 漏掉 `GoodTempered` 编译器不会替你补。

> [!note] Summary（p163）
> 类型参数是 Kotlin 类型系统的重要部分，用来写出**类型安全的泛型算法或泛型对象**；类型参数可以被约束为某个具体类型的子类型，**一旦约束，就能安全使用该类型提供的方法**。

---

### Item 23: Avoid shadowing type parameters（p164）

> [!abstract] 本节主线
> **规则**：不要遮蔽（shadow）类型参数。
>
> Kotlin 允许**属性和参数同名**：局部参数遮蔽外层作用域的属性。这种情况**没有警告**，因为它不罕见、而且对开发者来说**相当显眼**。

#### 23.1 无害的遮蔽：普通参数（p164）

```kotlin
class Forest(val name: String) {

    fun addTree(name: String) {
        // ...
    }
}
```

> [!note] 为什么无害
> `addTree(name: String)` 里的 `name` 遮蔽了属性 `name`，但**看得见** —— 开发者一眼能发现。

#### 23.2 有害的遮蔽：类型参数（p164-165）

同样的现象发生在**类类型参数被函数类型参数遮蔽**时，**更隐蔽，会导致严重问题**。作者直言：**这个错误常由不理解泛型机制的开发者犯下**。

```kotlin
// 反例
interface Tree
class Birch: Tree
class Spruce: Tree

class Forest<T: Tree> {

    fun <T: Tree> addTree(tree: T) {
        // ...
    }
}
```

> [!warning] 核心后果
> 现在 **`Forest` 的 `T` 与 `addTree` 的 `T` 彼此完全独立**。于是：

```kotlin
val forest = Forest<Birch>()
forest.addTree(Birch())
forest.addTree(Spruce())   // 竟然编译通过！
```

**`Forest<Birch>` 里被塞进了一棵 `Spruce`** —— 这种情形**很少是我们想要的，而且极度令人困惑**。

#### 23.3 正例一：直接用类的类型参数（p165）

```kotlin
class Forest<T: Tree> {

    fun addTree(tree: T) {
        // ...
    }
}

// Usage
val forest = Forest<Birch>()
forest.addTree(Birch())
forest.addTree(Spruce()) // ERROR, type mismatch
```

#### 23.4 正例二：真的需要新参数，就换个名字（p165）

若确实要引入新类型参数，**最好取不同的名字**；并且**它可以被约束为另一个类型参数的子类型**：

```kotlin
class Forest<T: Tree> {

    fun <ST: T> addTree(tree: ST) {
        // ...
    }
}
```

> [!note] 这里 `ST : T` 的含义
> `ST` 必须是 `T` 的子类型 → `Forest<Birch>` 上调用时，`ST` 只能是 `Birch` 或其子类型，**`Spruce` 被挡住**。

> [!note] Summary（p165）
> **避免遮蔽类型参数；看到类型参数被遮蔽时要格外小心。** 与其他种类的参数不同，它**不直观，可能造成高度困惑**。

---

### Item 24: Consider variance for generic types（p166）

> [!abstract] 本节主线
> **规则**：为泛型类型**认真考虑型变（variance）** —— 默认不变（invariant），需要子类型关系时用 `out`（协变）或 `in`（逆变）。
>
> 作者开场提醒：Kotlin 泛型支持强大但**理解不足**，**连有经验的开发者也常在 variance modifiers 上有知识缺口**。

#### 24.1 默认：不变 invariant（p166）

```kotlin
class Cup<T>
```

`T` 没有任何型变修饰符 → **默认不变**：由这个泛型类生成的任意两个类型之间**没有任何关系**。`Cup<Int>` 与 `Cup<Number>`、`Cup<Any>`、`Cup<Nothing>` 全无关系。

```kotlin
fun main() {
    val anys: Cup<Any> = Cup<Int>() // Error: Type mismatch
    val nothings: Cup<Nothing> = Cup<Int>() // Error
}
```

#### 24.2 协变 out（p166-167）

> [!note] 定义
> `out` 让类型参数**协变（covariant）**：若 `A` 是 `B` 的子类型，且 `Cup` 协变，则 **`Cup<A>` 是 `Cup<B>` 的子类型**。

```kotlin
class Cup<out T>
open class Dog
class Puppy: Dog()

fun main(args: Array<String>) {
    val b: Cup<Dog> = Cup<Puppy>() // OK
    val a: Cup<Puppy> = Cup<Dog>() // Error

    val anys: Cup<Any> = Cup<Int>() // OK
    val nothings: Cup<Nothing> = Cup<Int>() // Error
}
```

#### 24.3 逆变 in（p167）

> [!note] 定义
> `in` 让类型参数**逆变（contravariant）**：若 `A` 是 `B` 的子类型，且 `Cup` 逆变，则 **`Cup<A>` 是 `Cup<B>` 的超类型**（关系**颠倒**）。

```kotlin
class Cup<in T>
open class Dog
class Puppy(): Dog()

fun main(args: Array<String>) {
    val b: Cup<Dog> = Cup<Puppy>() // Error
    val a: Cup<Puppy> = Cup<Dog>() // OK

    val anys: Cup<Any> = Cup<Int>() // Error
    val nothings: Cup<Nothing> = Cup<Int>() // OK
}
```

> [!info] 建议复习原书图表：第 167 页 - 型变示意图
> 原书 p167 有一张图解释 `out` / `in`（"Those variance modifiers are illustrated in the below diagram"），**语料中无图**。
> 核心结论：**`out` 让子类型关系「同向传递」，`in` 让它「反向传递」** —— 记住 `Puppy → Dog` 这一条，就能推出全部 4 种赋值是否合法。

#### 24.4 函数类型的型变（p167-169）

函数类型（深讲见 **Item 35: Consider defining a DSL for complex object creation**）中，参数类型或返回类型不同的函数类型之间存在关系。

```kotlin
fun printProcessedNumber(transition: (Int)->Any) {
    print(transition(42))
}
```

按定义它接受 `(Int)->Any`，但它**同样能接受** `(Int)->Number`、`(Number)->Any`、`(Number)->Number`、`(Any)->Number`、`(Number)->Int` 等：

```kotlin
val intToDouble: (Int) -> Number = { it.toDouble() }
val numberAsText: (Number) -> Any = { it.toShort() }
val identity: (Number) -> Number = { it }
val numberToInt: (Number) -> Int = { it.toInt() }
val numberHash: (Any) -> Number = { it.hashCode() }
printProcessedNumber(intToDouble)
printProcessedNumber(numberAsText)
printProcessedNumber(identity)
printProcessedNumber(numberToInt)
printProcessedNumber(numberHash)
```

> [!note] 规律（p169，本节最重要的一句话）
> 沿着这个层级**往下走**时：
> - **参数类型**朝着**类型系统层级更高**（更抽象）的方向移动；
> - **返回类型**朝着**层级更低**（更具体）的方向移动。
>
> **这不是巧合**：**Kotlin 函数类型里所有参数类型都是逆变的（`in`）**，正如 `in` 这个名字暗示的那样；**所有返回类型都是协变的（`out`）**。
> 即：`(P) -> R` 本质上是 `Function1<in P, out R>`。

> [!info] 建议复习原书图表：第 169 页 - 函数类型层级图
> 语料中无该图。核心结论：**函数类型的子类型关系是「参数逆变 + 返回协变」** —— 需要 `(Int)->Any` 的地方，可以给「吃得更宽（`Number`/`Any`）」且「吐得更窄（`Number`/`Int`）」的函数。

#### 24.5 型变的安全性：从 Java 数组的坑说起（p170）

> [!warning] Java 的经典缺陷
> **Java 的数组是协变的**（据多个来源，动机之一是为了能写出 `sort` 这类对任意类型数组通用的函数）。代价是这段代码**编译无错、运行报错**：

```java
// Java
Integer[] numbers = {1, 4, 2, 1};
Object[] objects = numbers;
objects[2] = "B"; // Runtime error: ArrayStoreException
```

原因：把 `numbers` 向上转型成 `Object[]` **并没有改变结构内部实际使用的类型（仍是 `Integer`）**，所以赋 `String` 就炸了。

> [!note] Kotlin 的修法
> Kotlin 通过让 `Array`（以及 `IntArray`、`CharArray` 等）**不变**来保护我们 —— **从 `Array<Int>` 向上转型到 `Array<Any>` 根本不可能**。

**推导链（p170-171）**
1. 当某处**期望一个参数类型**时，我们可以传它的**任意子类型** → 传参时可以**隐式向上转型（implicit upcasting）**。

```kotlin
open class Dog
class Puppy: Dog()
class Hound: Dog()

fun takeDog(dog: Dog) {}

takeDog(Dog())
takeDog(Puppy())
takeDog(Hound())
```

2. **这与协变合不来**：若一个协变类型参数（`out`）出现在 **in 位置**（例如某个函数的参数类型上），那么「协变 + 向上转型」叠加起来，我们就能**塞进任意类型**。显然不安全 —— 值被定为一个非常具体的类型，当它被定型为 `Dog` 时**装不下 `String`**。

#### 24.6 反例：协变类型参数出现在 public in 位置（p171-172）

```kotlin
class Box<out T> {
    private var value: T? = null

    // Illegal in Kotlin
    fun set(value: T) {
        this.value = value
    }

    fun get(): T = value ?: error("Value not set")
}

val puppyBox = Box<Puppy>()
val dogBox: Box<Dog> = puppyBox
dogBox.set(Hound()) // But I have a place for a Puppy

val dogHouse = Box<Dog>()
val box: Box<Any> = dogHouse
box.set("Some string") // But I have a place for a Dog
box.set(42) // But I have a place for a Dog
```

> [!warning] 为什么不安全
> 转型之后**实际对象没变，只是类型系统用不同方式看待它**。我们试图 set `Int`，但那里**只有一个放 `Dog` 的位置** —— 若可行就会出错。
> 因此 **Kotlin 禁止在 public in 位置使用协变（`out`）类型参数**。

```kotlin
class Box<out T> {
    var value: T? = null // Error

    fun set(value: T) { // Error
        this.value = value
    }

    fun get(): T = value ?: error("Value not set")
}
```

**正例：降到 private 就合法（p172）**

```kotlin
class Box<out T> {
    private var value: T? = null

    private set(value: T) {
        this.value = value
    }

    fun get(): T = value ?: error("Value not set")
}
```

> [!note] 为什么 private 可以
> **在对象内部我们无法用协变去向上转型这个对象** → 上述危险链条在内部不成立。

> [!note] 结论（p172）
> **协变（`out`）用在 public out 位置完全安全，因此不受限制**。所以协变用于**被产出或只被暴露**的类型 —— 常用于 **producer（生产者）**或**不可变数据持有者**。

#### 24.7 经典例子：List 协变 vs MutableList 不变（p173）

> [!note] 核心考点
> **`List<T>` 的 `T` 在 Kotlin 中是协变的** → 函数期望 `List<Any?>` 时，**任何类型的 list 都能直接给它，无需任何转换**。
> **`MutableList<T>` 的 `T` 是不变的**，因为它被用在 **in 位置**，协变不安全：

```kotlin
fun append(list: MutableList<Any>) {
    list.add(42)
}

val strs = mutableListOf<String>("A", "B", "C")
append(strs) // Illegal in Kotlin
val str: String = strs[3]
print(str)
```

> [!warning] 反直觉点
> 注意 `strs[3]` —— 原书此处下标写作 `3`，而列表只有 `"A","B","C"` 三个元素（下标 0-2）。**这是原文笔误**，本意是「append 之后取出的那个元素」。按原文保留，不替它圆过去。

#### 24.8 综合例子：Response<out R, out E>（p173-174）

```kotlin
sealed class Response<out R, out E>
class Success<out R>(val value: R): Response<R, Nothing>()
class Failure<out E>(val error: E): Response<Nothing, E>()
```

> [!note] 型变带来的四条「我们想要的性质」
> 1. 期望 `Response<T>` 时，**`T` 的任意子类型**的 response 都能被接受（期望 `Response<Any>` → 接受 `Response<Int>` 与 `Response<String>`）。
> 2. 期望 `Response<T1, T2>` 时，`T1`、`T2` 的任意子类型都能被接受。
> 3. 期望 `Failure<T>` 时，`T` 的任意子类型都能被接受（期望 `Failure<Number>` → 接受 `Failure<Int>` / `Failure<Double>`；期望 `Failure<Any>` → 接受 `Failure<Int>` / `Failure<String>`）。
> 4. **`Success` 不需要指定潜在错误的类型，`Failure` 不需要指定潜在成功值的类型** —— 这靠**协变 + [[Nothing]] 类型**实现（`Nothing` 是一切类型的子类型）。

#### 24.9 逆变出现在 public out 位置的对称问题（p174-175）

先看清 **out 位置也允许隐式向上转型**：

```kotlin
open class Car
interface Boat
class Amphibious: Car(), Boat

fun getAmphibious(): Amphibious = Amphibious()

val car: Car = getAmphibious()
val boat: Boat = getAmphibious()
```

> [!warning] 与逆变合不来
> 「out 位置的隐式向上转型」+「逆变」组合起来，同样能从一个 box 跳到「期望任何别的东西」：

```kotlin
class Box<in T>(
    // Illegal in Kotlin
    val value: T
)

val garage: Box<Car> = Box(Car())
val amphibiousSpot: Box<Amphibious> = garage
val boat: Boat = garage.value // But I only have a Car

val noSpot: Box<Nothing> = Box<Car>(Car())
val boat: Nothing = noSpot.value
// I cannot produce Nothing!
```

Kotlin 的做法：**禁止在 public out 位置使用逆变（`in`）类型参数**。

```kotlin
class Box<in T> {
    var value: T? = null // Error

    fun set(value: T) {
        this.value = value
    }

    fun get(): T = value // Error
        ?: error("Value not set")
}
```

同样地，**改成 private 就合法**：

```kotlin
class Box<in T> {
    private var value: T? = null

    fun set(value: T) {
        this.value = value
    }

    private fun get(): T = value
        ?: error("Value not set")
}
```

> [!note] 结论
> **逆变（`in`）用于那些只被消费/只被接受的类型参数。** 知名例子是 `kotlin.coroutines.Continuation`：

```kotlin
public interface Continuation<in T> {
    public val context: CoroutineContext
    public fun resumeWith(result: Result<T>)
}
```

（`T` 只出现在 `resumeWith` 的参数里 —— 纯消费位置，所以可以安全逆变。）

#### 24.10 型变修饰符的两种位置（p176）

| 位置 | 说明 | 作用范围 |
|---|---|---|
| **声明处（declaration-side）** | 写在**类/接口声明**上的修饰符（更常见） | 影响**该类或接口被使用的所有地方** |
| **使用处（use-site）** | 写在**某个具体变量**上的型变修饰符 | 只作用于该变量 |

```kotlin
// Declaration-side variance modifier
class Box<out T>(val value: T)
val boxStr: Box<String> = Box("Str")
val boxAny: Box<Any> = boxStr
```

```kotlin
class Box<T>(val value: T)
val boxStr: Box<String> = Box("Str")
// Use-side variance modifier
val boxAny: Box<out Any> = boxStr
```

#### 24.11 使用处型变的典型场景（p176-177）

> [!note] 何时用 use-site
> 当我们**无法为所有实例提供声明处型变**，但**某个变量确实需要**它时。
> 例：`MutableList` **不能有 `in` 修饰符**（否则它就不能返回元素了），但对**单个参数类型**可以让它逆变，从而接受「任何能装下某类型的集合」：

```kotlin
interface Dog
interface Cutie
data class Puppy(val name: String): Dog, Cutie
data class Hound(val name: String): Dog
data class Cat(val name: String): Cutie

fun fillWithPuppies(list: MutableList<in Puppy>) {
    list.add(Puppy("Jim"))
    list.add(Puppy("Beam"))
}

val dogs = mutableListOf<Dog>(Hound("Pluto"))
fillWithPuppies(dogs)
println(dogs)
// [Hound(name=Pluto), Puppy(name=Jim), Puppy(name=Beam)]

val animals = mutableListOf<Cutie>(Cat("Felix"))
fillWithPuppies(animals)
println(animals)
// [Cat(name=Felix), Puppy(name=Jim), Puppy(name=Beam)]
```

> [!warning] 用了型变修饰符后，位置受限（p177，必背）
> | 写法 | `get` | `set` | 原因 |
> |---|---|---|---|
> | `MutableList<out T>` | **可以**，拿到 `T` 类型的实例 | **不可以** —— 它要求你传一个 `Nothing` 类型的实参 | 可能被传入 **T 的任意子类型**的 list，包括 **一切类型的子类型 `Nothing`** |
> | `MutableList<in T>` | 可以，但**返回类型是 `Any?`** | 可以 | 可能被传入 **T 的任意超类型**的 list，包括 **一切类型的超类型 `Any?`** |
>
> **口诀**：**只读（read）→ 用 `out`；只改（modify）→ 用 `in`。**

#### 24.12 Summary（p178）

> [!note] 型变三条定义（原书原文归纳）
> - **默认不变（invariance）**：`Cup<T>` 中 `T` 不变，`A` 是 `B` 的子类型 → `Cup<A>` 与 `Cup<B>` **无任何关系**。
> - **`out` 协变**：`Cup<A>` 是 `Cup<B>` 的**子类型**；协变类型只能用在 **out 位置**。
> - **`in` 逆变**：`Cup<B>` 是 `Cup<A>` 的子类型（**方向颠倒**）；逆变类型只能用在 **in 位置**。

> [!note] Kotlin 标准库里的既成事实（背下来）
> | 类型 | 型变 |
> |---|---|
> | `List` / `Set` 的类型参数 | **协变 `out`**（期望 `List<Any>` 时可传任意 list） |
> | `Map` 的 **value** 类型参数 | **协变 `out`** |
> | `Array` / `MutableList` / `MutableSet` / `MutableMap` | **不变**（无修饰符） |
> | 函数类型 | **参数 `in`（逆变）、返回 `out`（协变）** |
>
> 用法准则：**只被返回（produced/exposed）的类型 → 协变；只被接受的类型 → 逆变。**

---

### Item 25: Reuse between different platforms by extracting common modules（p179）

> [!abstract] 本节主线
> **规则**：通过**抽取公共模块（common modules）**在不同平台之间复用代码。
>
> **前提事实**：公司**极少只为单一平台写应用**。同一产品的多平台实现之间**相似度极高**，**尤其是业务逻辑往往几乎一模一样** —— 这些项目能从共享代码中显著获益。（这也是 [[DRY]] 原则在**工程组织层面**的延伸：复用的单位从函数/类上升到了**模块**。）
>
> 脚注 32：在 Kotlin 视角里，**JVM、Android、JavaScript、iOS、Linux、Windows、Mac，甚至 STM32 这类嵌入式系统，都被视作不同的 platform**。

#### 25.1 为什么：平台间的共同点（p179）

- 客户端与服务端应用**通过网络调用通信** → 既然要通信，就**常有可复用的相似点**；
- 同一产品在不同平台上的实现**相似度更高**，业务逻辑常常近乎一致。

#### 25.2 场景一：全栈 Full-stack development（p179-180）

> [!note] 现状与变化
> - **Web 端 JavaScript 是王者，近乎垄断**；后端**最流行的选项之一是 Java**。两门语言差异极大 → **前后端开发通常是分离的**。
> - **但情况在变**：Kotlin 正成为后端 Java 的流行替代 —— **最流行的 Java 框架 Spring 中，Kotlin 是一等公民**；**在任何框架里 Kotlin 都能替代 Java**；还有 **Ktor** 等一批 Kotlin 后端框架 → 大量后端项目从 Java 迁移到 Kotlin。
> - **Kotlin 还能编译成 JavaScript**：已有大量 Kotlin/JS 库，可以用 **React + Kotlin/JS** 写前端。

> [!note] 关键收益（p180）
> 于是**后端与网站可以全部用 Kotlin 写**；更好的是，**有些部分既能编译成 JVM 字节码，也能编译成 JavaScript** —— 这些就是**共享部分（shared parts）**。
> 可以放进去的东西：**通用工具、API endpoint 定义、公共抽象**等。

#### 25.3 场景二：移动开发 Mobile development（p180-181）

> [!note] 动机
> 移动领域这个能力**更重要**：很少只做 Android；服务端也许能省，但**一般还得有一个 iOS 应用**。两个应用用不同语言、不同工具为不同平台编写，但**同一应用的 Android 版与 iOS 版非常相似** —— 设计可能不同，**内部逻辑却几乎总是相同的**。

**做法（p181）**：
1. 用 **[[Kotlin Multiplatform]]** 把这份逻辑**只实现一次**（构建与依赖靠 [[Gradle]] 组织）；
2. 建一个 **common module**，把**业务逻辑**放进去 —— **业务逻辑本来就应当独立于框架与平台**（[[Clean Architecture]]）；
3. 公共逻辑用**纯 Kotlin** 或**其他公共模块**编写，然后被各平台使用。

| 平台 | 使用方式 |
|---|---|
| **Android** | **直接使用** —— Android 本身就是用 **Gradle** 构建的，体验与「公共部分就在 Android 项目里」类似 |
| **iOS** | 用 **Kotlin/Native** 把公共部分编译成 **Objective-C framework**（Kotlin/Native 通过 **LLVM** 编译成原生代码），然后在 **Xcode 或 AppCode 里用 Swift 调用**；**也可以整个应用都用 Kotlin/Native 实现** |

> [!info] 脚注 33-34（原书名词解释）
> - **LLVM**：与 Swift、Rust 同一条编译路线。
> - **原生代码（native code）**：为**特定处理器**运行而编写的代码；C、C++、Swift、Kotlin/Native 都是原生的，因为**针对每种需要运行的处理器编译成机器码**。

#### 25.4 场景三：库 Libraries（p182）

定义 common module 对**库**同样是强力工具 —— 尤其**不强依赖平台**的库，很容易挪进 common module，从而让用户从**运行在 JVM、JavaScript 或原生**上的**所有语言**使用它：**Java、Scala、JavaScript、CoffeeScript、TypeScript、C、Objective-C、Swift、Python、C#** 等。

#### 25.5 全景：Kotlin 能写什么（p182-183）

| 目标 | 技术栈 |
|---|---|
| 后端 | **Kotlin/JVM**，例如 **Spring** 或 **Ktor** |
| 网站 | **Kotlin/JS**，例如 **React** |
| Android | **Kotlin/JVM** + **Android SDK** |
| iOS | **Kotlin/Native** 产出可被 **Objective-C / Swift** 使用的 Framework |
| 桌面应用 | **Kotlin/JVM**，例如 **TornadoFX** |
| 树莓派 / Linux / Mac OS | **Kotlin/Native** |

> [!info] 建议复习原书图表：第 183 页 - 典型应用结构图
> 原书写道 "Here is a typical application visualized:" 后接一张图，**语料中无图、无图注**。
> 核心结论（据正文归纳）：**一个典型应用 = 各平台各自的外壳 + 共享的 common module（业务逻辑、通用算法、API 定义）**；共享部分是消除冗余的着力点。

> [!note] Summary / 收尾（p183）
> 我们**仍在学习**如何组织代码、才能让代码复用**长期安全且高效**；但知道这套方案提供的可能性是有好处的：**通过 common modules 在不同平台间复用**，是**消除冗余、复用公共逻辑与通用算法的有力工具**。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 复用的两面性：`System.out.print` 的例子说明了什么？为什么「从 A、B 抽出公共部分」会让「只改其中一个」变难？
> 2. 「知识（knowledge）」在编程中的宽泛定义是什么？**代码/数据的缺失**为什么也算知识？举继承不重写方法的例子。
> 3. 两类最重要的知识（Logic vs Common algorithms）**核心差异**是什么？为什么算法更稳定？
> 4. 爱因斯坦考题的段子用来说明什么？列出三条典型变更来源。Slack 的前身是什么？
> 5. 知识重复的两大真实问题是什么？「通用 button」和「数据库表改名」两个例子各自的正解是什么（style/component；ORM/DAO）？
> 6. 决定是否抽取的**那句关键问句**是什么？（change together or separately）
> 7. 为什么两个独立 App 的**构建配置**不该抽？（改动更难 + 读配置更难 + 自造 API 的学习成本）
> 8. SRP 的经典表述与 Robert C. Martin 的简化表述分别是什么？**actor** 指什么？为什么「一个开发者 + 多个经理」也算多 actor？
> 9. Student 案例：改动 `calculatePointsFromPassedCourses` 为什么会波及 `isPassing`？阈值分别是多少？为什么开发者**没预期**到？
> 10. Kotlin 里的**轻量解法**是什么（不用 Validator 类）？两个部门共用逻辑时，哪**两种**做法是安全的？
> 11. Item 20：手写 `when` 钳制范围的正解是哪个 stdlib 函数？写出调用形式。
> 12. 抽取通用算法的**四个收益**分别是什么？收益 3（消除噪声）用哪两个函数举例？为什么注释救不了？
> 13. `saveCallResult` 那段代码的三条批评是什么？`forEach` → `map`、JavaBean → 主构造器/工厂方法、至少要用哪个[[作用域函数]]？
> 14. 什么时候**可以只写一次就抽**（`product` 的例子）？为什么重复定义同功能函数是坏习惯？
> 15. 相比顶层函数与成员方法，**[[扩展函数]]的四条优势**是什么？（提示：状态、IDE 提示精准度、接收者直觉、`"Text".isEmpty()` vs `TextUtils.isEmpty("Text")`、与父类方法混淆）
> 16. `by lazy` 在 Swift/Scala 与 Kotlin 的地位差别是什么？`lazy` 是内建语言特性吗？
> 17. 属性委托的机制：getter 委托到哪个方法？`var` 还需要哪个？委托对象放在哪个关键字右侧？
> 18. `by` 编译后生成什么字段？`getValue` 能拿到哪两样额外信息？属性引用最常用来干什么？
> 19. 怎么让同一个委托在 `Activity` 与 `Fragment` 里行为不同？Fragment 版本必须用什么来 `findViewById`？
> 20. 成为 `val` / `var` 委托的**最低契约**是什么？为什么 `Map<String, *>` 能当委托？
> 21. stdlib 四个该知道的委托是什么？`vetoable` 和 `notNull` 各干什么？
> 22. 泛型：类型参数写在函数与类/接口上的位置差别？**运行时的收益为什么基本没有**（擦除）？哪种类型不被擦除？
> 1. 泛型最初被引入类/接口的**首要动机**是什么？`MutableList<Int>` add、`Set<User>` get 各体现了类型参数的什么价值？
> 2. **约束**怎么写？`T : Comparable<T>` 与 `T : Iterable<Int>` 各自让我们能安全使用什么能力？
> 3. `R : Any` 这个约束的**特殊含义**是什么？在 `mapNotNull` 里起什么作用？
> 4. **多个上界**怎么写？写出 `pet` 的两种等价写法。
> 5. 普通参数遮蔽属性（如 `Forest(val name)` + `addTree(name: String)`）**为什么可以接受**？
> 6. 类型参数被遮蔽的**反例代码**是什么？为什么 `Forest<Birch>().addTree(Spruce())` **能编译通过**？
> 7. 类型参数遮蔽的**两个正解**分别是什么？`fun <ST: T> addTree(tree: ST)` 里的 `ST : T` 起什么作用？
> 8. 默认不变：`Cup<Int>` 与 `Cup<Number>` / `Cup<Any>` / `Cup<Nothing>` 是什么关系？
> 9. `out` 与 `in` 的**定义**各是什么？给出 `Cup<Dog>` / `Cup<Puppy>` 四行赋值中哪些 OK 哪些 Error（两种修饰符各记一遍）。
> 10. 函数类型里**参数与返回值的型变方向**分别是什么？`(Int)->Any` 能接受哪些函数类型？沿着层级往下走时参数/返回类型各自往哪边移动？
> 11. **Java 数组协变**的代价是什么？写出那段 `ArrayStoreException` 的 Java 代码。Kotlin 怎么修的？
> 12. 为什么「协变出现在 public in 位置」不安全？写出 `Box<out T>` 的 `dogBox.set(Hound())` / `box.set("Some string")` 推理链。
> 13. 把 setter 降为 **private** 后为什么就合法了？
> 14. **`List` 协变、`MutableList` 不变**的原因是什么？`append(strs)` 为什么在 Kotlin 里非法？
> 15. `Response<out R, out E>` 的四条期望性质是什么？`Success` / `Failure` 靠什么**不必指定另一侧类型**？
> 16. 逆变出现在 public out 位置的问题：写出 `Box<in T>(val value: T)` 的 `garage.value` / `noSpot.value` 推理。Kotlin 如何禁止？
> 17. `Continuation<in T>` 为什么可以安全逆变？
> 18. **声明处型变 vs 使用处型变**的区别？`Box<out Any>` 这种写法属于哪种？什么时候必须用使用处型变？
> 19. `MutableList<out T>` 为什么**不能 set**（要求传 `Nothing`）？`MutableList<in T>` 的 `get` 返回什么类型、为什么？
> 20. 一句话口诀：**只读用什么？只改用什么？**
> 21. Kotlin 视角里哪些东西算「platform」（脚注 32）？
> 22. 全栈场景：为什么 Kotlin 能同时胜任后端与前端？shared parts 里通常放哪三类东西？
> 23. 移动场景：iOS 侧如何复用 common module（Kotlin/Native → ? → ?）？LLVM 与 native code 各是什么？
> 24. 库作者做 common module 能覆盖哪些下游语言（至少说出 5 个）？

## 相关笔记

- [[Kotlin]]
- [[泛型]]
- [[泛型型变]]
- [[委托属性]]
- [[扩展函数]]
- [[内联函数]]
- [[作用域函数]]
- [[标准库]]
- [[DRY]]
- [[SOLID]]
- [[JVM]]
- [[JNI]]
- [[业务逻辑]]
- [[第4章 抽象设计 Abstraction design(Item 26-32)]]
- [[类型擦除]]
- [[Nothing]]
- [[Kotlin Multiplatform]]
- [[协程]]
- [[Clean Architecture]]
