---
title: "第13章 DSL 构建"
source: "Kotlin in Action (2nd Edition) (Good Converted) (Sebastian Aigner, Roman Elizarov etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf"
book: "Kotlin in Action 2nd"
author: "Sebastian Aigner, Roman Elizarov"
tags:
  - 编程语言
  - Kotlin
  - DSL
  - 复习笔记
date: 2026-10-03
type: review-note
pages: "445-476"
status: 精读完成
rating: 核心必复习
source_chars: 63772
---

# 第13章 DSL 构建

> [!info] 单章全览（p445-476）
> 本篇已把原先的上/下半篇合并为一篇：**前半篇 p445-460**，**后半篇 p461-476**。原有小节、代码块、Callout、页码标注与图表索引全部保留。


> [!abstract] 本段主线（p445-460）
> 本章讲"**如何为你的 Kotlin 类设计出富有表现力、符合惯例的 API**"，终点是 **[[DSL]]（domain-specific language，领域特定语言）**。递进关系：
> 1. **13.1 从 API 到 DSL** —— 先定义什么叫"干净的 API"，再说明 DSL 与普通 API 的分界线是**结构 / 语法（structure or grammar）**；并区分**外部 DSL**（自带语法，如 SQL、正则）与**内部 DSL**（就是普通 Kotlin 代码）；
> 2. **13.2 带接收者的 lambda** —— 建立 DSL 语法的**关键特性**，其类型载体是**扩展函数类型**（如 `StringBuilder.() -> Unit`）；用它做出**类型安全 builder**（HTML builder）；
> 3. **作用域控制** —— 嵌套 lambda 会让外层接收者一直可见、造成误引用，Kotlin 用 **`@DslMarker`** 元注解堵住这个洞。
>
> **一句话记忆**：DSL 的"语言性"来自**结构**；Kotlin 里结构靠 **lambda 嵌套 + 链式调用**；而 lambda 嵌套之所以能改名字解析规则，靠的是**带接收者的 lambda**。

> [!tip] 复习路线建议
> - 先背下 **`StringBuilder.() -> Unit` 与 `(StringBuilder) -> Unit` 的差别**：不是语法糖，**调用方式从 `builderAction(sb)` 变成 `sb.builderAction()`**。
> - **`apply` vs `with`** 的实现要能默出来：`apply` 是**扩展**、返回**接收者**；`with` 把接收者当**第一个参数**、返回 **lambda 结果**。
> - **`@DslMarker` 的规则**要一字不差：同一作用域内**不能有两个隐式接收者**，**且其类型被同一个 `@DslMarker` 注解标记**。
> - 本章另外两个特性（**invoke 约定**、既有 DSL 实例如 [[Kotest]]）在 p461 之后，不在本段范围。

---

## 本段结构概览

| 小节 | 主题 | 起始页 | 核心问题 |
|---|---|---|---|
| 13 导言 | 本章覆盖 | p445 | 为什么需要 DSL？靠哪两个语言特性？ |
| 13.1 | 从 API 到 DSL | p445 | 什么样的 API 算"干净"？ |
| 13.1.1 | 领域特定语言 | p447 | DSL 与通用语言的本质区别是什么？ |
| 13.1.2 | 内部 DSL | p448 | 内部 DSL 相对外部 DSL 好在哪？ |
| 13.1.3 | DSL 的结构 | p449 | DSL 与普通 API 的分界线是什么？ |
| 13.1.4 | 用内部 DSL 构建 HTML | p450 | 为什么用代码生成 HTML 而不是写文本？ |
| 13.2 | 构建结构化 API | p451 | 什么特性支撑 DSL 的语法？ |
| 13.2.1 | 带接收者的 lambda 与扩展函数类型 | p452 | `T.() -> Unit` 是什么？怎么调用？ |
| 13.2.2 | 在 HTML builder 中使用 | p457 | 标签类怎么声明？嵌套接收者怎么控？ |
| — | `@DslMarker` 作用域控制 | p460 | 如何禁止外层接收者被误引用？ |

---

### 第 13 章导言（p445）

**本章覆盖三点**：
1. 构建**领域特定语言**（DSL）；
2. 使用**带接收者的 lambda**（lambdas with receivers）；
3. 应用 **`invoke` 约定**（invoke convention）；
4. 现有 Kotlin DSL 的**实例**。

Kotlin DSL 设计依赖很多语言特性，其中**两个**此前未充分展开：

| 特性 | 之前在哪见过 | 在 DSL 里的作用 |
|---|---|---|
| **带接收者的 lambda** | 第 5 章**简短**提过 | 通过定义**代码块专属**的函数、属性和行为来**创建 DSL 结构** |
| **`invoke` 约定** | **全新** | 让 DSL 代码中 **lambda 与属性赋值的组合**更灵活 |

> [!abstract] 应用面
> DSL 风格的 API 可用于**极其多样**的实际问题：**数据库访问**、**HTML 生成**、**测试**、**编写构建脚本**等等。

#### 13.1 从 API 到 DSL：创建富有表现力的自定义代码结构（p445）

> [!abstract] 本节主线
> 终极目标是**最佳的代码可读性与可维护性**。为此**只盯着单个类不够**——类里的大部分代码都在**与其他类交互**，所以要看的是**交互发生的接口**，也就是**类的 API**。

> [!note] 核心认知：设计好 API 不是库作者的专利（p445）
> 就像库提供编程接口一样，**应用里的每一个类**都在给其他类提供交互可能。**让这些交互易于理解、能清晰表达**，是保持项目可维护的关键——**每个开发者都要做这件事**。

**"干净的 API"包含两层意思**：

| 层面 | 含义 | 靠什么实现 |
|---|---|---|
| ① **清晰** | 读者能看懂代码在干什么 | **好的命名与概念选择**——任何语言都如此 |
| ② **最少仪式** | 代码**没有多余语法**（minimal ceremony and no unnecessary syntax） | **本章的主攻方向**；做到极致时，**干净的 API 可以与语言内置特性难以区分** |

###### 表 13.1 减少语法噪音的 Kotlin 特性（p446）

| 常规写法 | 干净写法 | 用到的特性 |
|---|---|---|
| `StringUtil.capitalize(s)` | `s.capitalize()` | **扩展函数** |
| `1.to("one")` | `1 to "one"` | **中缀调用**（infix call） |
| `set.add(2)` | `set += 2` | **运算符重载** |
| `map.get("key")` | `map["key"]` | **`get` 方法的约定** |
| `file.use({ f -> f.read() })` | `file.use { it.read() }` | **lambda 放在括号外** |
| `sb.append("yes")` / `sb.append("no")` | `with (sb) { append("yes"); append("no") }` | **带接收者的 lambda** |
| `val m = mutableListOf<Int>(); m.add(1); m.add(2); return m.toList()` | `return buildList { add(1); add(2) }` | **带 lambda 的 builder 函数** |

> [!note] 从干净 API 到 DSL 的那一步（p446）
> Kotlin 的 DSL **建立在**这些语法特性之上，并**扩展出"用多次方法调用创造结构"**的能力。因此 DSL 可以**比"由单次方法调用拼成的 API"更有表现力、更好用**。
> 且与其他语言特性一样，**Kotlin DSL 是完全静态类型的**——用 DSL 模式写 API **依然享有静态类型的全部好处**：**编译期错误检查**、**更好的 IDE 支持**。

###### 两个先睹为快的例子（p446-447）

```kotlin
val yesterday = Clock.System.now() - 1.days
```
返回**前一天**的日期（并非真的时光倒流）。

```kotlin
fun createSimpleTable() = createHTML().
    table {
        tr {
            td { +"cell" }
        }
    }
```
生成一个 **HTML 表格**。本章会逐步讲清它们是怎么构造出来的。

##### 13.1.1 领域特定语言（p447）

> [!abstract] 核心区分
> | 类型 | 定义 |
> |---|---|
> | **通用编程语言**（general-purpose） | 能力集**足够完整**，能解决计算机可解决的**任何**问题 |
> | **领域特定语言**（DSL） | **聚焦某个特定任务/领域**，并**舍弃**与该领域无关的功能 |

**最典型、你一定熟悉的两个 DSL**：**SQL**（操纵数据库）与**正则表达式**（处理文本字符串）。它们**无法**用来开发整个应用。

###### DSL 为什么能这么紧凑（p447）

| 语言 | 怎么做到紧凑 |
|---|---|
| **SQL** | 不需要先声明类或函数。**每条语句的第一个关键字**就指明操作类型（`SELECT`、`INSERT`、……），**每种操作**都有**自己的语法与专属关键字** |
| **正则** | 语法更少：**程序直接描述要匹配的文本**，用**紧凑的标点语法**说明文本可以如何变化 |

因此，**一个 DSL 能用远比等价通用语言代码更简洁的方式表达一个领域操作**。

###### 声明式 vs 命令式（p447）

| 风格 | 描述什么 | 代价/好处 |
|---|---|---|
| **命令式**（通用语言常见） | **执行操作所需的确切步骤序列** | 每个实现都得**各自独立优化** |
| **声明式**（DSL 倾向） | **期望的结果**，把执行细节留给**解释它的引擎** | 执行**往往更高效**——必要的优化**只在执行引擎里实现一次** |

> [!note] SQL 的例子
> 写 `DELETE` 查询时，你**不会**手动遍历表中每条记录、抽取字段、决定动作；只**声明**记录被删除需满足的条件，由**查询执行引擎**结合索引、连接等信息生成**最优查询**。

> [!warning] 外部 DSL 的代价（p447）
> 这类（外部）DSL 有一个**缺点：很难与宿主应用结合**。它们**有自己的语法**，**不能直接嵌入**另一种语言的程序中。因此调用 DSL 写的程序只能：
> 1. **存进单独的文件**，或
> 2. **嵌在字符串字面量里**。
>
> 后果有三：**① 难以在编译期校验 DSL 与宿主语言的正确交互；② 难以调试 DSL 程序；③ 编写时难以提供 IDE 代码辅助**。此外**独立语法需要额外学习**，且常常**让代码更难读**。

##### 13.1.2 内部 DSL 无缝融入程序的其余部分（p448）

| 类型 | 语法 | 本质 |
|---|---|---|
| **外部 DSL** | **自有独立语法** | 真正的独立语言 |
| **内部 DSL** | **与通用语言完全相同的语法** | **不是**一门完整独立的语言，而是**使用主语言的一种特定方式**，同时**保留了独立语法 DSL 的关键优势** |

###### 同一个查询：外部 DSL（SQL）vs 内部 DSL（Exposed）（p448）

场景：两张表 `Customer`、`Country`，每个 `Customer` 引用其居住的 `Country`；任务是**查出居住客户最多的国家**。

**外部 DSL —— SQL**：

```sql
SELECT Country.name, COUNT(Customer.id)
      FROM Country
INNER JOIN Customer
        ON Country.id = Customer.country_id
  GROUP BY Country.name
  ORDER BY COUNT(Customer.id) DESC
   LIMIT 1
```

**内部 DSL —— Kotlin + Exposed**（https://github.com/JetBrains/Exposed，JetBrains 的 Kotlin 数据库访问框架）：

```kotlin
(Country innerJoin Customer)
    .slice(Country.name, Count(Customer.id))
    .selectAll()
    .groupBy(Country.name)
    .orderBy(Count(Customer.id), order = SortOrder.DESC)
    .limit(1)
```

| 对比点 | SQL（外部） | Exposed（内部） |
|---|---|---|
| 书写方式 | 通常只能**塞进字符串字面量**，指望 IDE 帮忙写和校验 | **普通 Kotlin 代码** |
| 调用的东西 | 查询语言的语句 | **普通 Kotlin 方法**（`selectAll`、`groupBy`、`orderBy`……） |
| 结果转换 | 需**手动**把结果集转成对象 | **不需要**任何转换，**直接**作为**原生 Kotlin 对象**交付 |
| 实际执行 | — | 执行第二个版本**生成并运行的是与手写完全相同的 SQL 查询** |

> [!note] 为什么叫"内部"DSL（p449）
> **完成特定任务的代码（构造 SQL 查询）被实现为通用语言（Kotlin）中的一个库** —— 这就是 internal 的含义。

##### 13.1.3 DSL 的结构（p449）

> [!warning] 先承认：DSL 与普通 API 之间**没有明确边界**
> 区分常常主观到"**我看见它时就知道它是 DSL**"。DSL 常依赖那些**在其他场合也广泛使用**的语言特性（如中缀调用、运算符重载）。
> **但有一个特征在 DSL 中频繁出现、在其他 API 中通常不存在：结构或语法（structure or grammar）**。

| 对比 | 普通 API（**命令-查询 API**，command-query API） | DSL |
|---|---|---|
| 组成 | 很多方法，客户端**逐个调用** | 方法调用**存在于更大的结构中** |
| 结构 | **没有**嵌套、分组之类的内在结构 | 结构由 **DSL 的语法**定义 |
| 上下文 | **调用之间不维护上下文** | 多次调用**共享同一上下文** |
| Kotlin 中的实现方式 | — | **lambda 的嵌套** 或 **链式方法调用** |

> [!note] "语法"为什么让它配得上"语言"这个名字（p449）
> 类比自然语言（如英语）：**句子由词构成**，**语法规则**规定词如何互相组合。DSL 同理：**一个操作可由多次函数调用组成**，而**类型检查器保证这些调用以有意义的方式组合**。
> 实际效果：**函数名通常充当动词**（`groupBy`、`orderBy`），**它们的实参充当名词**（`Country.name`）。

###### 结构的好处：复用上下文（p449）

以 **Gradle 构建脚本**里声明依赖的 Kotlin DSL 为例：

```kotlin
dependencies {                            ❶
    testImplementation(kotlin("test"))
    implementation("org.jetbrains.exposed:exposed-core:0.40.1")
    implementation("org.jetbrains.exposed:exposed-dao:0.40.1")
}
```
❶ **通过 lambda 嵌套形成结构**

对照**普通命令-查询 API** 的同样操作——**重复多得多**：

```kotlin
project.dependencies.add("testImplementation", kotlin("test"))
project.dependencies.add("implementation",
    "org.jetbrains.exposed:exposed-core:0.40.1")
project.dependencies.add("implementation",
    "org.jetbrains.exposed:exposed-dao:0.40.1")
```

###### 链式调用：另一种结构来源（p450）

链式方法调用**也是**在 DSL 中创造结构、提升可读性的方式。测试框架常用它**把一条断言拆成多次方法调用**，配合**中缀调用**语法尤其好用。

以 **Kotest**（https://github.com/kotest/kotest，第三方 Kotlin 测试框架，13.4.1 详述）为例：

```kotlin
str should startWith("kot")    ❶
```
❶ **通过链式方法调用形成结构**

对照 **JUnit 风格**的普通 API——更嘈杂、可读性更差：

```kotlin
assertTrue(str.startsWith("kot"))
```

##### 13.1.4 用内部 DSL 构建 HTML（p450）

这里的 API 来自 **kotlinx.html** 库（https://github.com/Kotlin/kotlinx.html，含引入项目的说明）。

```kotlin
import kotlinx.html.stream.createHTML
import kotlinx.html.*

fun createSimpleTable() = createHTML().
    table {
        tr {
            td { +"cell" }
        }
    }
```

对应的 HTML 一目了然：

```html
<table>
  <tr>
    <td>cell</td>
  </tr>
</table>
```
`createSimpleTable` 函数**返回包含这段 HTML 片段的字符串**。

> [!note] 为什么用 Kotlin 代码构建 HTML，而不是直接写文本？（p450-451）
> | 理由 | 说明 |
> |---|---|
> | **类型安全** | `td` 标签**只能**用在 `tr` 里，否则**代码编译不过** |
> | **它就是普通代码** | 可以**在定义表格的同一个地方**使用**任何语言结构**——例如**动态生成**表格单元（对应 map 里的元素） |

**动态生成示例（p451）**：

```kotlin
import kotlinx.html.stream.createHTML
import kotlinx.html.*

fun createAnotherTable() = createHTML().table {
    val numbers = mapOf(1 to "one", 2 to "two")
    for ((num, string) in numbers) {
        tr {
            td { +"$num" }
            td { +string }
        }
    }
}
```

生成的 HTML：

```html
<table>
  <tr>
    <td>1</td>
    <td>one</td>
  </tr>
  <tr>
    <td>2</td>
    <td>two</td>
  </tr>
</table>
```

> [!tip] 迁移价值（p451）
> HTML 是**标记语言的典范**，很适合用来说明这个概念，但**同样的方法适用于任何结构相似的语言**，例如 **XML**。

#### 13.2 构建结构化 API：DSL 中带接收者的 lambda（p451）

> [!abstract] 本节主线
> **带接收者的 lambda** 是一项强大的 Kotlin 特性，能让你**构建带结构的 API**。而"**有结构**"正是 **DSL 区别于普通 API 的关键特征之一**（见 13.1.3）。

##### 13.2.1 带接收者的 lambda 与扩展函数类型（p452）

第 5 章讲标准库的 `buildList`、`buildString`、`with`、`apply` 时已**短暂**接触过这个概念。现在以 **`buildString`** 为例看它的**实现**：该函数让你把若干内容加进一个中间的 `StringBuilder` 从而构造字符串。

###### Listing 13.1 先写成"接收普通 lambda"（p452）

```kotlin
fun buildString(
    builderAction: (StringBuilder) -> Unit   ❶
): String {
    val sb = StringBuilder()
    builderAction(sb)                        ❷
    return sb.toString()
}

fun main() {
    val s = buildString {
        it.append("Hello, ")                 ❸
        it.append("World!")
    }
    println(s)
    // Hello, World!
}
```
❶ 声明一个**函数类型**的参数　❷ 把 `StringBuilder` **作为实参**传给 lambda　❸ 用 **`it`** 引用 `StringBuilder` 实例

> [!warning] 问题：噪音
> 代码好懂，但**用起来不够舒服**：lambda 体里**必须**用 `it` 引用 `StringBuilder`（当然可以自己起参数名，但**仍然必须显式**）。而 lambda 的**主要目的就是往 `StringBuilder` 里填文本**，所以想**去掉重复的 `it.` 前缀**，直接调 `StringBuilder` 的方法——把 `it.append` 换成 `append`。

###### Listing 13.2 改成"接收带接收者的 lambda"（p453）

```kotlin
fun buildString(
    builderAction: StringBuilder.() -> Unit   ❶
): String {
    val sb = StringBuilder()
    sb.builderAction()                        ❷
    return sb.toString()
}

fun main() {
    val s = buildString {
        this.append("Hello, ")                ❸
        append("World!")                      ❹
    }
    println(s)
    // Hello, World!
}
```
❶ 声明一个**带接收者的函数类型**参数　❷ 把 `StringBuilder` **作为接收者**传给 lambda　❸ **`this`** 指向 `StringBuilder` 实例　❹ 也可**省略 `this`**，直接引用 `StringBuilder` 的成员

| 变化项 | Listing 13.1 | Listing 13.2 |
|---|---|---|
| 参数类型 | `(StringBuilder) -> Unit` | **`StringBuilder.() -> Unit`** |
| 调用方式 | `builderAction(sb)`（**作为实参**传入） | **`sb.builderAction()`**（像调扩展函数） |
| lambda 体内引用 | `it.append(...)` | **`append(...)`**；完整形式是 `this.append(...)` |
| `this` 何时显式写 | — | 与类的普通成员一样，**通常只为消歧义**才写 |

###### 扩展函数类型：写法与名字（p454）

**写法**：把函数类型**括号里的某一个参数**"**拉出括号**"，放到前面，用**点**与其余类型分隔：

```
(StringBuilder) -> Unit     →     StringBuilder.() -> Unit
```

| 术语 | 含义 |
|---|---|
| **接收者类型**（receiver type） | 被拉到点前面的那个类型（此例 `StringBuilder`） |
| **接收者对象**（receiver object） | 传给 lambda 的那个类型的值 |

> [!info] 建议复习原书图表：第 454 页 - 图 13.1 一个带接收者的扩展函数类型
> 核心结论：图中类型是 **接收者类型 `String` + 两个 `Int` 参数、返回 `Unit`**——即扩展函数类型**可以同时有接收者和普通参数**，写法形如 `String.(Int, Int) -> Unit`。

**为什么叫"扩展"函数类型？（p454）**

"**无需显式限定符就能访问某个外部类型的成员**"这一点会让你想起**扩展函数**（可以给别处定义的类定义自己的方法）。两者的共同点：

| 共同点 | 说明 |
|---|---|
| 都有**接收者对象** | **调用时必须提供**，且在**函数体内可用** |
| 本质 | **扩展函数类型描述的是"可以像扩展函数那样被调用的一段代码"** |

> [!warning] 易错点：调用语法变了，但 `builderAction` 不是成员（p454）
> 从普通函数类型改成扩展函数类型后，**调用该变量的方式也变了**：
> - 普通 lambda：`builderAction(sb)` —— 把对象**作为实参**传；
> - 带接收者的 lambda：**`sb.builderAction()`** —— 像调用扩展函数那样调用。
>
> **重申**：这里的 `builderAction` **不是** `StringBuilder` 类上声明的方法，它只是**一个函数类型的参数**，只不过用了**与调用扩展函数相同的语法**来调用。

> [!info] 建议复习原书图表：第 455 页 - 图 13.2 `buildString` 的实参与形参对应关系
> 核心结论：实参（带接收者的 lambda）对应形参 `builderAction`（扩展函数类型）；**接收者 `sb` 在 lambda 体被调用时变成隐式接收者 `this`**。

###### 扩展函数类型的变量（p455）

```kotlin
val appendExcl: StringBuilder.() -> Unit =      ❶
    { this.append("!") }

fun main() {
    val stringBuilder = StringBuilder("Hi")
    stringBuilder.appendExcl()                  ❷
    println(stringBuilder)
    // Hi!
    println(buildString(appendExcl))            ❸
    // !
}
```
❶ `appendExcl` 是一个**扩展函数类型的值**　❷ 可以**像扩展函数那样调用**它　❸ 也可以**把它作为实参**传给期望带接收者 lambda 的函数

###### lambda 长得一样，怎么知道有没有接收者？（p455-456）

> [!note] 关键结论
> **带接收者的 lambda 在源码里与普通 lambda 看起来完全一样**。要判断一个 lambda **有没有**接收者，必须去看**这个 lambda 被传给哪个函数**——**该函数的签名**会告诉你：
> 1. lambda **是否有**接收者；
> 2. 如果有，**接收者类型是什么**。
>
> 例：查看 `buildString` 的声明（或在 IDE 里查文档），看到它接收 **`StringBuilder.() -> Unit`** 类型的 lambda → 从而断定**在该 lambda 体内可以无限定符调用 `StringBuilder` 的方法**。

> [!info] 建议复习原书图表：第 456 页 - 图 13.3 IntelliJ IDEA / Android Studio 的可选 inlay hints
> 核心结论：**IDE 的 inlay hints（内嵌提示）可以可视化 lambda 的接收者类型**——因为源码本身看不出来，这是最实用的辅助手段。

###### 标准库里的 `buildString` 更短（p456）

Listing 13.2 显式调用 `builderAction`；标准库实现把它**作为实参传给 `apply`**（第 5 章见过），从而**压缩成一行**：

```kotlin
fun buildString(builderAction: StringBuilder.() -> Unit): String =
        StringBuilder().apply(builderAction).toString()
```

`apply` 的作用是：拿**调用它的对象**（此处新建的 `StringBuilder` 实例）作为**隐式接收者**，去调用**作为实参传入的函数或 lambda**（此处 `builderAction`）。

**`apply` 与 `with` 的实现（p456）**：

```kotlin
inline fun <T> T.apply(block: T.() -> Unit): T {
    block()                                                 ❶
    return this                                             ❷
}

inline fun <T, R> with(receiver: T, block: T.() -> R): R =
    receiver.block()                                        ❸
```
❶ 等价于 `this.block()`；**以 `apply` 的接收者作为接收者对象**调用该 lambda　❷ **返回接收者**　❸ **返回调用 lambda 的结果**

| 对比 | `apply` | `with` |
|---|---|---|
| 接收者从哪来 | 声明为**该接收者的扩展**（`T.apply`） | 作为**第一个参数**（`with(receiver, block)`） |
| `block` 的类型 | `T.() -> Unit` | `T.() -> R` |
| 返回值 | **接收者本身**（`this`） | **调用 lambda 的结果** |
| `inline` | 是 | 是 |

> [!note] 二者的可互换性（p456-457）
> **本质上它们做的都是"在给定接收者上调用一个扩展函数类型的实参"**。**若不关心结果，两者实际可互换**：
> ```kotlin
> fun main() {
>     val map = mutableMapOf(1 to "one")
>     map.apply { this[2] = "two"}
>     with (map) { this[3] = "three" }
>     println(map)
>     // {1=one, 2=two, 3=three}
> }
> ```

##### 13.2.2 在 HTML builder 中使用带接收者的 lambda（p457）

| 术语 | 说明 |
|---|---|
| **HTML builder** | Kotlin 的 HTML DSL 通常这么叫 |
| **类型安全 builder**（type-safe builders） | 它代表的更一般的概念 |
| 起源 | builder 概念最初在 **Groovy 社区**流行（https://www.groovy-lang.org/dsls.html#_builders）：提供**声明式创建对象层次**的方式，便于生成标记或描述布局 |
| Kotlin 的改进 | 用**同样的思路**，但 **Kotlin 的 builder 是类型安全的**，因此**更健壮、更好用** |

###### Listing 13.4 用 Kotlin HTML builder 生成简单表格（p457）

```kotlin
fun createSimpleTable() = createHTML().
    table {
        tr {
            td { +"cell" }
        }
    }
```

> [!note] 重申：这只是普通 Kotlin 代码
> **不是**什么特殊的模板语言。`table`、`tr`、`td` **只是函数**，且**每一个都是高阶函数**，接收**带接收者的 lambda** 作为实参。
> 写 `+"cell"` 也**只是调用了一个函数**——HTML DSL **重载了一元加运算符 `unaryPlus`**（第 9 章学过），用来把字符串内容加到外围的 `td` 单元格里。

> [!abstract] 最值得注意的一点：**这些 lambda 改变了名字解析规则**（p458）
> 它们**在自身体内引入了额外的可调用函数**：
>
> | 位置 | 可用 | 外部是否可用 |
> |---|---|---|
> | 传给 `table` 的 lambda 内 | `tr`（创建 `<tr>`） | **不可用**（unresolved） |
> | 传给 `tr` 的 lambda 内 | `td` | 仅 `tr` 内可访问 |
> | 传给 `td` 的 lambda 内 | **一元加**作用于**外围 `td` 标签的接收者** | — |
>
> **API 的设计迫使你遵守 HTML 语言的语法。**

> [!info] 建议复习原书图表：第 458 页 - 图 13.4 inlay hints 可视化各 lambda 的接收者类型
> 核心结论：每个块的**名字解析上下文**由**该 lambda 的接收者类型**定义；IDE 提示能显式展示这些接收者类型（`TABLE` / `TR` / `TD`）。

###### Listing 13.5 标签类的声明（p458-459）

```kotlin
open class Tag

class TABLE : Tag {
    fun tr(init: TR.() -> Unit)   ❶
}

class TR : Tag {
    fun td(init: TD.() -> Unit)   ❷
}

class TD : Tag
```
❶ `tr` 函数期望一个**接收者类型为 `TR`** 的 lambda　❷ `td` 函数期望一个**接收者类型为 `TD`** 的 lambda

| 设计点 | 说明 |
|---|---|
| **为什么全大写命名** | `TABLE` / `TR` / `TD` 是**工具类**，**不应显式出现在代码里**，故用大写命名以示"内部" |
| **共同父类 `Tag`** | 三者都继承 `Tag`；后面会用它**给 DSL 加额外约束** |
| **方法放在哪个类** | 每个类定义**在自己内部允许创建的标签**的方法：`TABLE` 定义 `tr`，`TR` 定义 `td` |
| **`init` 参数的类型** | 是**扩展函数类型** `TR.() -> Unit` / `TD.() -> Unit`——**它们决定了实参 lambda 中接收者的类型**（分别是 `TR` / `TD`） |

> [!tip] 提示：这是**极大简化**后的声明（原文自述 "a greatly simplified view"），真实 kotlinx.html 要复杂得多。

###### Listing 13.6 把接收者显式写出来（p459）

提醒：可以用 **`this@foo`** 访问"作为 `foo` 函数实参"的那个 lambda 的接收者。

```kotlin
fun createSimpleTable() = createHTML().table {
    this@table.tr {           ❶
        this@tr.td {          ❷
            +"cell"           ❸
        }
    }
}
```
❶ `this@table` 的类型是 `TABLE`　❷ `this@tr` 的类型是 `TR`　❸ 此处可用的**隐式接收者**是 `this@td`，类型为 `TD`

> [!note] 为什么 builder 必须用带接收者的 lambda（p459）
> 如果改用**普通 lambda**，语法会**和这个例子一样难读**：你得用 `it` 调用标签创建方法，或**给每个 lambda 都起一个新参数名**。
> **能把接收者变成隐式、把 `this` 藏起来**，正是 builder 语法**好看、且贴近原始 HTML** 的原因。

###### 嵌套导致的问题：外层接收者一直可见（p460）

> [!warning] 易错点 / 难点
> 若一个带接收者的 lambda **嵌在另一个里**（如 Listing 13.6），**外层 lambda 定义的接收者在嵌套 lambda 中仍然可用**。例如在做 `td` 函数实参的那个 lambda 里，**三个接收者全都可用**：`this@table`、`this@tr`、`this@td`。
>
> 处理**深度嵌套结构**时会**引起混淆**：**一个表达式到底调用在哪个接收者上并不一目了然**。例如你可能**不小心从 `img` lambda 内部引用了外围 `a` 标签的 `href` 属性**。

**Listing 13.7 作用域里有多个接收者会导致令人困惑的代码（p460）**

```kotlin
createHTML().body {
    a {
        img {
            href = "https://..."    ❶
        }
    }
}
```
❶ **引用的是 `a` lambda 的接收者**

###### 用 `@DslMarker` 约束外层接收者的可用性（p460）

```kotlin
@DslMarker
annotation class HtmlTagMarker
```

> [!note] `@DslMarker` 是什么
> **`@DslMarker` 是一个元注解（meta-annotation）**——第 12 章认识的那一类，**可以应用到注解类上**。在 **kotlinx.html** 里，这个注解叫 **`HtmlTagMarker`**。

**规则（要一字不差）**：

> **任何被 `@HtmlTagMarker` 注解的声明，其隐式接收者都会受到额外限制。具体地说：在同一作用域内，你永远不能有两个隐式接收者，且它们的类型被同一个 `@DslMarker` 注解所标记。**

因为所有标签都是 `Tag` 的子类，只需把注解加在 `Tag` 上：

```kotlin
@HtmlTagMarker
open class Tag
```

**效果**：`a` lambda 的接收者（`this: A`）在 `img` lambda（`this: IMG`）内部**不再可用**——两者的接收者类型**都被 `@HtmlTagMarker` 标记**。Listing 13.7 的代码**现在编译不过**；在 `img` 块里给 `href` 赋值会报错：

```
var href: String can't be called in this context by implicit
receiver. Use the explicit one if necessary.
```

| 要素 | 内容 |
|---|---|
| 触发条件 | **同一作用域内**存在**两个**隐式接收者，且二者类型**被同一个 `@DslMarker` 标记** |
| 后果 | **禁止**（编译错误），而不是警告 |
| 报错原文 | `... can't be called in this context by implicit receiver. Use the explicit one if necessary.` |
| 逃生舱 | 报错信息本身提示：**改用显式接收者**（如 `this@a.href = ...`） |
| 施加方式 | 把自定义 marker 注解打在**共同父类**（`Tag`）上即可覆盖全部子类 |

> [!tip] 记忆口诀
> **"同域不许两个同标隐式接收者"** —— 同一作用域 + 两个隐式接收者 + 同一个 `@DslMarker` = 编译失败。

> [!info] 本段截止说明
> 语料 p445-460 到 `@DslMarker` 为止。13.2 的后续内容（如 `invoke` 约定、13.3 及之后的既有 DSL 实例、Kotest 等）在 **p461 之后**，不在本篇范围内。

---

---


> [!abstract] 本段主线（p461-476）
> 承接前半篇（p445-460）：p461-463 先把 **HTML builder** 从"只搭结构"补齐到**真正生成 HTML 字符串**；p464-466 讲 **Kotlin builder 的最大红利**——因为 DSL 就是普通代码，所以**抽象与复用（抽函数、抽类）可直接用**，而 SQL/HTML 这类外部 DSL 做不到；p466-470 引入第二个关键特性 **`invoke` 约定**，让同一个 API 同时支持**嵌套块**与**扁平调用**两种语法（Gradle `dependencies` 就是这么做的）；p470-476 进入 **13.4 实践中的 Kotlin DSL**，横评 `Exposed`、[[Kotest]]、`kotlinx.html`、`Ktor`、`Gradle Kotlin DSL`、`kotlinx.coroutines` 等真实库，最后 **Summary** 收束到三条设计原则。
>
> **一句话记忆**：DSL 的"结构"靠**带接收者的 lambda**，`invoke` 约定则让这个结构**可松可紧**（块语法 / 点语法二选一），而内部 DSL 的真正杀手锏是**它就是代码，所以能抽象、能复用、能静态检查**。

> [!tip] 复习路线建议
> - **必背代码**：Listing 13.11 的 `Tag` / `doInit` 模板（`@DslMarker` + `children` + `doInit` + `toString`），15 行能默出来就算过关。
> - **必背结论**：`bavarianGreeter("Dmitry")` 编译成 `bavarianGreeter.invoke("Dmitry")`；`lambda()` 本身就是 `invoke` 约定的一次应用（`FunctionN` 接口里定义 `operator fun invoke`）。
> - **必背区别**：`dependencies.implementation("...")`（成员方法调用）vs `dependencies { implementation("...") }`（`invoke(lambda)`）。
> - **13.4 是速查表**，重点记住每个库属于哪一类（SQL / 测试 / HTML / 服务端 / 构建脚本 / 并发）。

---

## 后半篇结构概览（p461-476）
| 小节 | 主题 | 起始页 | 核心问题 |
|---|---|---|---|
| 13.2（续） | 生成 HTML 字符串 | p461 | builder 怎么把树渲染成 `<table>...`？ |
| 13.2.3 | Kotlin builder：抽象与复用 | p464 | 内部 DSL 相对外部 DSL 的独有优势是什么？ |
| 13.3 | 用 `invoke` 约定实现更灵活的块嵌套 | p466 | 如何让同一 API 同时支持块语法与扁平语法？ |
| 13.3.1 | `invoke` 约定：对象可当函数调用 | p466 | `obj(...)` 编译成什么？ |
| 13.3.2 | DSL 中的 `invoke`：Gradle 依赖声明 | p468 | `dependencies { }` 与 `dependencies.implementation()` 为什么能共存？ |
| 13.4 | 实践中的 Kotlin DSL | p470 | 真实生态里有哪些成熟 DSL？ |
| Summary | 本章小结 | p476 | 三条设计原则分别是什么？ |

---

#### 13.2.2 在 HTML builder 中使用带接收者的 lambda（续）：真正生成 HTML（p461）

> [!abstract] 本小节主线
> 前半篇只搭出了**标签树的结构**，这一小节把它补完：**每个标签存 children**，**递归渲染**成字符串。入口是一个**顶层 `table` 函数**，而不是 `TABLE()` 构造函数。

**Listing 13.9：把 HTML 生成为字符串**（p461）

```kotlin
fun createTable() =
    table {
        tr {
            td {
            }
        }
    }

fun main() {
    println(createTable())
    // <table><tr><td></td></tr></table>
}
```

**入口函数 `table` 的定义**（p461）

```kotlin
fun table(init: TABLE.() -> Unit) = TABLE().apply(init)
```

> [!note] 逐步拆解 `table` 做了什么（p461）
> 1. **创建**一个新的 `TABLE` 标签实例：`TABLE()`
> 2. **初始化**它：把传入的函数（即 `init` 参数）在它身上调用一次 —— `apply(init)`
> 3. **返回**它
>
> 所以 `createTable()` 的返回值是 `TABLE`，而 `println` 之所以能打出 HTML，靠的是后面 `Tag` 覆写的 `toString()`。

**把隐式接收者写全（最显式的等价写法）**（p461）

```kotlin
table(init = { this.tr { ... } })
```

> [!tip] 为什么这行值得背
> 它证明：块里那个看起来"凭空出现"的 `tr`，实际就是 `this.tr { ... }`，其中 `this` 是刚创建的 `TABLE` 实例。换成点号写就是 **`TABLE().tr { ... }`**。所谓"DSL 魔法"只有一层：**省略 `this.`**。

**Listing 13.10：定义标签构建函数 `tr`**（p461-462）

```kotlin
fun tr(init: TR.() -> Unit) {
    val tr = TR()
    tr.init()
    children.add(tr)
}
```

> [!warning] 关键约束（p461）
> 在这个 toy 例子里 `<table>` 是**顶层标签**，其余标签都**嵌套在它里面**。因此 `tr` 函数**不能只初始化** `TR` 实例，还必须**把自己加到外层标签的 children 列表里** —— 否则树是断的，`toString()` 渲染不出来任何东西。

**把公共逻辑上提到父类：`doInit`**（p462）

"初始化给定标签 + 加到外层 children" 这套逻辑对**所有标签通用**，于是抽成 `Tag` 超类的成员 `doInit`，它只干两件事：

| `doInit` 的职责 | 对应代码 |
|---|---|
| **调用**传入的 lambda（初始化子标签） | `child.init()` |
| **存下**子标签的引用 | `children.add(child)` |

各标签函数退化成一行：`doInit(TR(), init)`。

**Listing 13.11：一个简单 HTML builder 的完整实现**（p462-463）

```kotlin
@DslMarker
annotation class HtmlTagMarker

@HtmlTagMarker
open class Tag(val name: String) {
    private val children = mutableListOf<Tag>()                    ❶

    protected fun <T : Tag> doInit(child: T, init: T.() -> Unit) {
        child.init()                                               ❷
        children.add(child)                                        ❸
    }

    override fun toString() =
        "<$name>${children.joinToString("")}</$name>"              ❹
}

fun table(init: TABLE.() -> Unit) = TABLE().apply(init)

class TABLE : Tag("table") {
    fun tr(init: TR.() -> Unit) = doInit(TR(), init)               ❺
}
class TR : Tag("tr") {
    fun td(init: TD.() -> Unit) = doInit(TD(), init)               ❻
}
class TD : Tag("td")

fun createTable() =
    table {
        tr {
            td {
            }
        }
    }

fun main() {
    println(createTable())
    // <table><tr><td></td></tr></table>
}
```

**代码标号释义**（p463）

| 标号 | 含义 |
|---|---|
| ❶ | 存放所有嵌套标签（children 是 `private` 的 `MutableList<Tag>`） |
| ❷ | 初始化子标签（调用带接收者的 lambda） |
| ❸ | 存下子标签的引用 |
| ❹ | 把结果 HTML 作为 `String` 返回 |
| ❺ | 创建 `TR` 实例 → 初始化 → 加入 `TABLE` 的 children |
| ❻ | 把新的 `TD` 实例加入 `TR` 的 children |

> [!note] 渲染机制（p463）
> 每个标签**保存嵌套标签列表**，并**递归渲染自身**：`"<$name>" + 所有 children 的 toString() 拼起来 + "</$name>"`。`children.joinToString("")` 会递归触发子标签的 `toString()`，所以一棵树自然变成嵌套字符串。
>
> 这实际上就是一个手写的**组合模式（Composite）**：`Tag` 是组件，`TABLE`/`TR`/`TD` 是复合节点，渲染靠递归。

> [!warning] 这个 toy 实现的边界（p463）
> 为了代码简洁，它**不支持**：
> - 标签内的**文本**（真实库用 `+"text"` 的 `unaryPlus` 约定实现）
> - 标签**特有属性**（真实库用 `id = "1"` 这类属性赋值实现）
>
> 想看完整实现，去读 **kotlinx.html** 的源码。

**Listing 13.12：用 HTML builder 动态生成标签**（p463）

```kotlin
fun createAnotherTable() = table {
    for (i in 1..2) {
        tr {           ❶
            td {
            }
        }
    }
}

fun main() {
    println(createAnotherTable())
    // <table><tr><td></td></tr><tr><td></td></tr></table>
}
```

❶ 每一次 `tr` 调用都会创建**一个新** `TR` 标签，并加进 `TABLE` 的 children。

> [!note] 核心考点：为什么 DSL 里能直接写 `for`？（p463）
> 因为**标签创建函数会自己把标签挂到父节点上**（副作用封装在 `doInit` 里），所以在 builder 块中**可以任意使用循环、条件、函数调用动态生成标签**。
>
> 这正是**内部 DSL 相对模板字符串/外部 DSL 的根本优势**：不是"拼字符串"，而是**用通用语言的全部控制流去生成结构**。

> [!abstract] 13.2 收束（p464）
> 带接收者的 lambda 之所以是构建 DSL 的利器：**它能在代码块里改变名字解析的上下文**，于是你能给 API 造出**结构**。而"**有结构**"正是 DSL 区别于"一串扁平方法调用"的关键特征之一。
> 下一步问题：把这个 DSL 嵌进一门**静态类型语言**到底带来什么好处？→ 13.2.3。

---

#### 13.2.3 Kotlin builder：让抽象与复用成为可能（p464）

> [!abstract] 本节主线
> 写普通代码时你有一整套**去重与美化**的工具（抽函数、起好名字）。**SQL / HTML 这类外部 DSL 里，这往往很难甚至不可能**。而在 Kotlin 里用**内部 DSL**做同样的事，**重复的块可以直接抽成新函数复用**。

**对比：外部 DSL 的困境 vs 内部 DSL 的解法**（p464）

| | 外部 DSL（SQL / HTML） | Kotlin 内部 DSL |
|---|---|---|
| 去重手段 | 基本没有（复制粘贴、或字符串拼接） | **抽函数、抽类、抽扩展** |
| 命名 | 无 | 可起自解释的名字 |
| 抽象能力 | 受限于 DSL 自身语法 | 拥有**宿主语言的全部**抽象能力 |

**场景**：一个应用要生成"书籍摘要列表页"HTML，**开头带目录（table of contents）**。

**Listing 13.13：手写 HTML（含目录的页面）**（p464）

```html
<body>
  <ul>
    <li><a href="#0">The Three-Body Problem</a></li>
    <li><a href="#1">The Dark Forest</a></li>
    <li><a href="#2">Death’s End</a></li>
  </ul>
  <h2 id="0">The Three-Body Problem</h2>
  <p>The first book tackles...</p>
  <h2 id="1">The Dark Forest</h2>
  <p>The second book starts with...</p>
  <h2 id="2">Death’s End</h2>
  <p>The third book contains...</p>
</body>
```

**Listing 13.14：用 Kotlin HTML builder 复刻同一结构**（p464-465）

```kotlin
fun buildBookList() = createHTML().body {
    ul {
        li { a("#1") { +"The Three-Body Problem" } }
        li { a("#2") { +"The Dark Forest" } }
        li { a("#3") { +"Death’s End" } }
    }

    h2 { id = "1"; +"The Three-Body Problem" }
    p { +"The first book tackles..." }

    h2 { id = "2"; +"The Dark Forest" }
    p { +"The second book starts with..." }

    h2 { id = "3"; +"Death’s End" }
    p { +"The third book contains..." }
}
```

> [!warning] 原文数据不一致（手写 HTML 与 builder 版本对不上）
> **Listing 13.13** 的锚点是 `#0 / #1 / #2`，而 **Listing 13.14 / 13.15** 用的是 `#1 / #2 / #3`。
> 两边**编号基准不同**（一个 0-based，一个 1-based），但正文没有解释。**这是原文自身的笔误**，复习时以「目录锚点必须与 `h2` 的 `id` 一致」这条原则为准，不要去纠结具体数字。

> [!note] Listing 13.14 暴露的维护痛点（p464）
> **同一份"标题 + 摘要"写了两遍**（一遍进 `ul > li > a`，一遍进 `h2 + p`），而且**锚点编号要手工维护对齐**。加一本书要改两处，序号错了链接就断。

**Listing 13.15：抽成辅助函数后的最终形态**（p465）

```kotlin
fun buildBookList() = createHTML().body {
    listWithToc {
        item("The Three-Body Problem", "The first book tackles...")
        item("The Dark Forest", "The second book starts with...")
        item("Death’s End", "The third book contains...")
    }
}
```

> [!note] 改造后的三个收益（p465）
> 1. **不必要的细节被隐藏** —— 调用方看不到 `ul/li/a/h2/p`；
> 2. **不用手工维护"把条目加进目录"** —— 谁调用 `item()` 谁自动进目录；
> 3. **代码好看多了** —— 只剩领域概念：`listWithToc` + `item`。

**问题：`listWithToc` 和 `item` 怎么实现？**

**第一步：定义 `LISTWITHTOC` 类**（p465）

```kotlin
@HtmlTagMarker
class LISTWITHTOC {
    val entries = mutableListOf<Pair<String, String>>()
    fun item(headline: String, body: String) {
        entries += headline to body
    }
}
```

> [!note] 两个设计点（p465）
> - 类上标 **`@HtmlTagMarker`** —— 保证它遵守 **13.2.2 节**讲过的 **`@DslMarker`** 作用域规则（块内不能误引用外层同名接收者）。
> - `entries` 存 `Pair<String, String>`（标题 → 摘要），`item()` 用 `headline to body` 构造 pair 追加。
>
> 这一步是**"先收集、后渲染"**：DSL 块只是往 `entries` 里塞数据，真正的 HTML 由 `listWithToc` 统一生成。

**第二步：提供调用入口 —— 写成 `BODY` 的扩展函数**（p465-466）

```kotlin
fun BODY.listWithToc(block: LISTWITHTOC.() -> Unit) {
    val listWithToc = LISTWITHTOC()
    listWithToc.block()
    ul {
        for ((index, entry) in listWithToc.entries.withIndex()) {
            li { a("#$index") { +entry.first } }
        }
    }
    for ((index, entry) in listWithToc.entries.withIndex()) {
        h2 { id = "$index"; +entry.first }
        p { +entry.second }
    }
}
```

> [!note] 执行时序（p466）
> 1. `listWithToc` **创建** `LISTWITHTOC()` 实例；
> 2. **调用** `block` lambda（把实例作为接收者）—— 块内所有 `item()` 调用被执行，数据进入 `entries`；
> 3. 用算好的 `entries` **生成目录**（`ul > li > a`）；
> 4. 再**遍历一次** `entries` 生成正文（`h2` + `p`）。
>
> 因为它是 **`BODY` 的扩展函数**，函数体里可以像往常一样直接调 `ul`、`li`、`h2`、`p`，把内容追加到**外围标签**上。

> [!info] 原文 Note：接收者类型可以更泛化（p466）
> 示例为了简化用了 **`BODY`** 作为接收者类型。但 **kotlinx.html** 其实还有更通用的类型 **`HtmlBlockTag`**（表示**任意 HTML 块级元素**）。
> 把 `BODY` 换成 `HtmlBlockTag`，`listWithToc` 就**能在任何需要 HTML 块的地方调用**，可复用性更高。
> → 结论：**设计 DSL 函数时，接收者类型要尽量取"能满足需求的最宽类型"**。

> [!abstract] 本节结论 + 过渡（p466）
> 抽象与复用手段能改善代码、提升可读性 —— 这是**内部 DSL 独占**的优势。
> 还有一个工具能让 DSL 支持**更灵活的结构**：**`invoke` 约定**。

---

#### 13.3 用 `invoke` 约定实现更灵活的块嵌套（p466）

> [!abstract] 本节主线
> `invoke` 约定允许你**把自定义类型的对象当函数一样调用**。函数类型的对象本来就能调用；有了这个约定，**你自己的对象也能支持同样的语法**。

> [!warning] 使用纪律（p466）
> 原文明确警告：**这不是一个日常使用的特性**。滥用会写出极难读懂的代码，例如 `1()`。
> 它**只在 DSL 场景中有时非常有用**。先讲约定本身，再讲为什么。

---

##### 13.3.1 `invoke` 约定：对象可以像函数一样被调用（p466）

**回顾：什么是约定（convention）**（p466）

第 9 章详细讲过：约定是**一些特殊命名的函数**，它们**不通过常规方法调用语法**调用，而是用**更简洁的记法**。

| 约定 | 记法 | 编译成 | 定义要求 |
|---|---|---|---|
| `get` | `foo[bar]` | `foo.get(bar)` | `Foo` 的成员或扩展函数 |
| **`invoke`** | **`foo(bar)`** | **`foo.invoke(bar)`** | 必须是**带 `operator` 修饰符**的 `invoke` |

> [!note] 一句话对照（p467）
> `invoke` 做的事和 `get` 完全一样，**只不过把方括号换成了圆括号**。

**Listing 13.16：在类中定义 `invoke` 方法**（p467）

```kotlin
class Greeter(val greeting: String) {
    operator fun invoke(name: String) {     ❶
        println("$greeting, $name!")
    }
}

fun main() {
    val bavarianGreeter = Greeter("Servus")
    bavarianGreeter("Dmitry")               ❷
    // Servus, Dmitry!
}
```

| 标号 | 含义 |
|---|---|
| ❶ | 在 `Greeter` 上定义 `invoke` 方法 |
| ❷ | **把 `Greeter` 实例当函数调用** |

> [!note] 底层没有魔法（p467）
> `bavarianGreeter("Dmitry")` 被编译成方法调用 **`bavarianGreeter.invoke("Dmitry")`**。
> 就是一个普通约定：**用一个更简洁清晰的表达式，替换啰嗦的表达式**。

**`invoke` 的签名自由度**（p467）

| 维度 | 是否受限 |
|---|---|
| 参数个数 | **任意** |
| 返回类型 | **任意** |
| 重载 | **可以定义多个**不同参数类型的 `invoke` 重载 |

调用类实例时，这些签名**全都能用**。

> [!tip] 与前文呼应（p467）
> 其实你早见过 `invoke`：第 10 章讲过，**可空函数类型**的变量要用安全调用 **`lambda?.invoke()`** —— 那里就是显式写出了 `invoke` 这个方法名。

> [!note] 核心认知：调用 lambda 本身就是 `invoke` 约定的应用（p467）
> 现在你应该明白了：平时"调用一个 lambda"（在它后面加括号，如 `lambda()`）**无非就是这个约定在起作用**。
> 原因：**未被内联的 lambda 会被编译成实现 `FunctionN` 接口的类**（`Function1` 等），而这些接口里就定义了**对应参数个数的 `invoke` 方法**：
>
> ```kotlin
> interface Function2<in P1, in P2, out R> {    ❶
>     operator fun invoke(p1: P1, p2: P2): R
> }
> ```
>
> ❶ 这个接口表示**恰好接受两个参数**的函数。
>
> 所以 `lambda(args)` 靠约定被翻译成 **`lambda.invoke(args)`**。

> [!info] 记忆链
> `FunctionN` 的泛型型变也值得复习：`in P1, in P2, out R` —— 参数**逆变**、返回**协变**，这与 [[泛型]] 型变规则一致（详见 [[第11章 泛型]]）。

---

##### 13.3.2 DSL 中的 `invoke` 约定：在 Gradle 里声明依赖（p468）

**回到 Gradle DSL 配置模块依赖的例子**（p468）

```kotlin
dependencies { 
    testImplementation(kotlin("test"))
    implementation("org.jetbrains.exposed:exposed-core:0.40.1")
    implementation("org.jetbrains.exposed:exposed-dao:0.40.1")
}
```

**需求：同一个 API 同时支持两种写法**（p468）

| 形态 | 写法 | 适用场景 |
|---|---|---|
| **嵌套块结构** | `dependencies { implementation("...") }` | 要配**多项** |
| **扁平调用结构** | `dependencies.implementation("...")` | 只配**一项**，更简洁 |

```kotlin
dependencies.implementation("org.jetbrains.exposed:exposed-core:0.40.1")

dependencies {
    implementation("org.jetbrains.exposed:exposed-core:0.40.1")
}
```

> [!note] 设计动机（p468）
> 用户可以**按条目数量自选形态**：多项用块，一项用扁平调用 —— **DSL 的紧度由调用方控制**，这是"灵活块嵌套"的字面含义。

**实现原理**（p468-469）

- 第一种写法：在 `dependencies` 变量上**调用 `implementation` 成员方法**；
- 第二种写法：给 **`dependencies` 定义 `invoke` 方法，让它接受一个 lambda 作为参数**。该调用的完整语法是 **`dependencies.invoke({...})`**。

> [!note] （p469）
> `dependencies` 对象是 **`DependencyHandler` 类的实例**，这个类**同时定义了 `implementation` 和 `invoke`**。
> `invoke` 接受一个**带接收者的 lambda**，而这个 lambda 的**接收者类型还是 `DependencyHandler`**。
> 于是 lambda 体里发生的事你已经很熟了：**手里有 `DependencyHandler` 作接收者，可以直接调 `implementation` 等方法**。

**Listing 13.17：用 `invoke` 支持灵活的 DSL 语法**（p469-470）

```kotlin
class DependencyHandler {
    fun implementation(coordinate: String) {         ❶
        println("Added dependency on $coordinate")
    }

    operator fun invoke(
        body: DependencyHandler.() -> Unit) {        ❷
        body()                                       ❸
    }
}

fun main() {
    val dependencies = DependencyHandler()
    dependencies.implementation("org.jetbrains.kotlinx
    ➥ :kotlinx-coroutines-core:1.8.0")
    // Added dependency on org.jetbrains.kotlinx
       ➥ :kotlinx-coroutines-core:1.8.0
    dependencies {
        implementation("org.jetbrains.kotlinx:kotlinx-datetime:0.5.0")
    }
    // Added dependency on org.jetbrains.kotlinx:kotlinx-datetime:0.5.0
}
```

| 标号 | 含义 |
|---|---|
| ❶ | 定义**常规的命令式 API**（普通成员方法） |
| ❷ | 定义 `invoke` 以**支持 DSL 形态的 API** |
| ❸ | **`this` 表达式 成为 `body` 函数的接收者**（即 `this.body()`） |

**两次调用分别发生了什么**（p469）

| 调用 | 编译/展开结果 |
|---|---|
| 第 1 个依赖：`dependencies.implementation("...")` | **直接调用 `implementation` 方法** |
| 第 2 个依赖：`dependencies { implementation("...") }` | 被翻译成 `dependencies.invoke({ this.implementation("...") })` |

完整展开（p469）：

```kotlin
dependencies.invoke({
    this.implementation("org.jetbrains.kotlinx:kotlinx-datetime:0.5.0")
})
```

> [!note] 逐句理解（p469-470）
> - 你在**把 `dependencies` 当函数一样调用**，并**传一个 lambda 作为参数**；
> - lambda 的**参数类型是带接收者的函数类型**，**接收者类型就是 `DependencyHandler` 自己**；
> - **`invoke` 方法负责调用这个 lambda**；
> - 因为 `invoke` 是 **`DependencyHandler` 类的成员方法**，所以**该类的实例可作为隐式接收者**使用 —— 调用 `body()` 时**不需要显式写出 `this.`**。

> [!abstract] 本节结论（p470）
> **很小的改动**（重新定义一个 `invoke` 方法）**显著提升了 DSL API 的灵活性**。
> 这个**模式是通用的**，你在自己的 DSL 里**几乎不用改动就能复用**。
>
> 至此你已经掌握了 Kotlin 里两个用于构建 DSL 的新特性：**带接收者的 lambda** 与 **`invoke` 约定**。

> [!tip] 记忆模板：想让 `foo { ... }` 和 `foo.bar()` 共存
> ```kotlin
> class Foo {
>     fun bar(x: String) { /* 扁平调用 */ }
>     operator fun invoke(body: Foo.() -> Unit) { body() }   // 块调用
> }
> ```
> 关键三点：**`operator`**、**参数是 `Foo.() -> Unit`**、**函数体只写 `body()`**。

---

#### 13.4 实践中的 Kotlin DSL（p470）

> [!abstract] 本节主线
> 构建 DSL 所需的 Kotlin 特性你现在已经全学完了：有些是**老朋友**（[[扩展函数]]、[[中缀调用]]），有些是**本章才详细展开**的（[[带接收者的 lambda]]、[[invoke 约定]]）。
> 本节用一批**差异很大**的真实案例练手：**测试**、**富日期字面量**、**数据库查询**。

**DSL 语法的"干净"从哪来**（p470）

| 手段 | 作用 | 出处 |
|---|---|---|
| **调用 lambda 的简写语法**（尾随 lambda / 移出括号） | 消掉括号 | 本章详述 |
| **[[中缀调用]]**（infix function calls） | 消掉 `.` 和 `()` | 第 3 章 |

> [!note] 为什么这些特性在 DSL 里特别有用（p470）
> 语法干净是**内部 DSL 的关键特征之一**，而**大多数内部 DSL 本质上就是一串方法调用**。因此**任何能减少方法调用语法噪音的特性**，在 DSL 里都大有用武之地。

---

##### 13.4.1 链式 [[中缀调用]]：测试框架中的 `should` 函数（p470）

**案例：[[Kotest]]（https://github.com/kotest/kotest）**（p470）

**Listing 13.18：用 Kotest DSL 表达断言**（p470）

```kotlin
import io.kotest.matchers.should
import io.kotest.matchers.string.startWith
import org.junit.jupiter.api.Test

class PrefixTest {
    @Test
    fun testKPrefix() {
        val s = "kotlin".uppercase()
        s should startWith("K")
    }
}
```

> [!note] 语义与可读性（p470）
> 测试 `testKPrefix` 会在 **`s` 的值不以 `K` 开头时**因断言失败而报错。
> 注意代码**读起来几乎像英语**："The `s` string should start with this letter."
> 这就是 DSL 的"干净语法"目标：**领域语言 = 自然语言**。

**Listing 13.19：实现 `should` 函数**（p471）

```kotlin
infix fun <T> T.should(matcher: Matcher<T>) = matcher.test(this)
```

要在自己的 DSL 里实现这种语法，只需**给函数加上 `infix` 修饰符**。

| 元素 | 说明 |
|---|---|
| 接收者 | **泛型 `T`** —— 任何值都能 `should` |
| 参数 | `Matcher<T>` —— **对值执行断言的泛型接口** |
| 实现 | `matcher.test(this)` —— 把接收者交给 matcher 去测 |

**Listing 13.20：为 Kotest DSL 定义一个 matcher**（p471）

```kotlin
interface Matcher<T> {
    fun test(value: T)
}

fun startWith(prefix: String): Matcher<String> {
    return object : Matcher<String> {
        override fun test(value: String) {
            if(!value.startsWith(prefix)) {
                throw AssertionError("$value does not start with $prefix")
            }
        }
    }
}
```

> [!info] 原文 Note：示例做了简化（p471）
> 真实的 Kotest DSL 在 `Matcher` 接口里**定义了额外功能**，并让 `test` 函数**返回 `MatcherResult`** 用于处理匹配结果。
> 这里为了简短**简化了签名**。但你**自己实现一个返回 `MatcherResult` 的 `Matcher` 与上面代码非常相似** —— 可以当作练习。

> [!note] 核心考点：infix + object 组合出"语法"（p471）
> 在 DSL 里用中缀调用**简单且能减少噪音**。
> **`infix` 调用 + 对象实例**的组合，让你能为 DSL **构造相当复杂的语法（grammar）**，同时**保持干净的调用语法**。
> 而且 **DSL 依然是全静态类型的**：**函数与对象的错误组合根本编译不过**。

> [!warning] 易错点
> `s should startWith("K")` 里，`startWith("K")` **不是** lambda 或关键字，而是一个**返回 `Matcher<String>` 对象的普通顶层函数**。
> 中缀调用要求：**只有一个参数**、**不能用可变参数/默认参数**、且调用时**两侧对象都要出现**。

---

##### 13.4.2 在基础类型上定义扩展：处理日期（p471）

**回顾本章开头留下的那个 teaser**（p471-472）

```kotlin
val now = Clock.System.now()
val yesterday = now - 1.days
val later = now + 5.hours
```

提供这套日期时间操作 DSL 的是 **kotlinx.datetime** 库（https://github.com/Kotlin/kotlinx-datetime）。

**Listing 13.21：定义日期操作 DSL**（p472）

```kotlin
import kotlin.time.DurationUnit

val Int.days: Duration
    get() = this.toDuration(DurationUnit.DAYS)    ❶

val Int.hours: Duration
    get() = this.toDuration(DurationUnit.HOURS)   ❷
```

| 标号 | 含义 |
|---|---|
| ❶ | **`this` 表达式指向数值常量的值**（这里是 `1`） |
| ❷ | **委托给内置的 `toDuration` 函数**做转换 |

> [!note] 核心考点（p472）
> - `days` 和 `hours` 都是 **`Int` 类型上的[[扩展属性]]**；
> - **Kotlin 对"什么类型能当扩展的接收者"没有限制** —— 你可以**在基础类型上定义扩展，并在常量上调用**；
> - 所以 `1.days` 这种"**富字面量**"（rich literals）语法是纯库实现，**不需要语言支持**。

**自定义度量单位示例：fortnight（两周 = 14 天）**（p472）

```kotlin
val Int.fortnights: Duration get() =
    (this * 14).toDuration(DurationUnit.DAYS)
```

> [!note] 返回值类型（p472）
> 这些扩展属性**全都返回 `Duration`** —— Kotlin 中**表示两个时刻之间时间量**的类型。

> [!tip] 迁移提醒
> 教材这里用的是 **`kotlin.time.Duration`**（Kotlin 1.5+ 标准库）。老代码里常见的 **`java.time.Duration`** 是 [[JVM]] 平台的另一套 API，**不要混用**。

---

##### 13.4.3 成员扩展函数：[[SQL]] 内部 DSL（p472）

> [!abstract] 本节主线
> 扩展函数在 DSL 设计中作用巨大，本节再学一招进阶技巧：**在类内部声明扩展函数/扩展属性**。
> 这样的函数或属性**同时是**：① 其**所在类的成员**；② **对另一个类型的扩展**。Kotlin 称之为**成员扩展（member extensions）**。

**案例：Exposed 框架的 SQL 内部 DSL**（p472-473）

**第一步：声明表结构**（p473）

**Listing 13.22：在 Exposed 中声明一张表**（p473）

```kotlin
object Country : Table() {
    val id = integer("id").autoIncrement()
    val name = varchar("name", 50)
    override val primaryKey = PrimaryKey(id)
}
```

> [!note] 规则（p473）
> Exposed 要求**把 SQL 表声明为继承 `Table` 类的 [[object 对象声明]]**（这里是 `object Country : Table()`）。

**第二步：建表**（p473）

```kotlin
fun main() {
    val db = Database.connect("jdbc:h2:mem:test", driver = "org.h2.Driver")
    transaction(db) {
        SchemaUtils.create(Country)
    }
}
```

**生成的 SQL**（p473）

```sql
CREATE TABLE IF NOT EXISTS Country (
    id INT AUTO_INCREMENT NOT NULL,
    name VARCHAR(50) NOT NULL,
    CONSTRAINT pk_Country PRIMARY KEY (id)
)
```

> [!note] 与 HTML builder 的类比（p473）
> 和生成 HTML 完全同构：**Kotlin 源码里的声明片段，变成生成语句（这里是 SQL）的组成部分**。
> 这就是"**类型安全 builder**"的通用套路：**声明即生成**。

**列的类型**（p473）

| 属性 | 类型 |
|---|---|
| `id` | `Column<Int>` |
| `name` | `Column<String>` |

**`Table` 类提供所有可用的列类型**（p473-474）

```kotlin
class Table {
    fun integer(name: String): Column<Int>
    fun varchar(name: String, length: Int): Column<String>
    // ...
}
```

- `integer` → 创建存**整数**的列
- `varchar` → 创建存**字符串**的列（多一个 `length` 参数）

**第三步：用成员扩展指定列属性**（p474）

```kotlin
val id = integer("id").autoIncrement()
```

> [!note] 链式前提（p474）
> `autoIncrement` 这类方法**可在 `Column` 上调用，并返回它被调用的那个实例** —— 所以能**链式调用**。

**简化声明**（p474）

```kotlin
class Table {
    fun Column<Int>.autoIncrement(): Column<Int>    ❶
    // ...
}
```

❶ **只有整数值才能自增。**

> [!note] 成员扩展的两个价值（p474-475）
> 1. **约束适用范围** —— `autoIncrement` 虽然是 `Table` 的**成员函数**（**不能在类的作用域之外使用**），但它**同时是 `Column<Int>` 的[[扩展函数]]**。
>    → **你无法在"表"的上下文之外指定列的属性**，因为**那些方法根本解析不到**。
> 2. **收窄接收者类型** —— 任何列都能做主键，但**只有数值列能自增**。把 `autoIncrement` 声明为 **`Column<Int>` 上的扩展**就把这条规则写进了 API：**给其他类型的列标自增会编译失败**。

> [!warning] 对比：没有成员扩展会怎样
> 若不用成员扩展，这些函数只能声明为 `Column` 的**普通扩展或成员**，于是**在任何上下文都能调用**，API 的"场合约束"就丢了。

##### 成员扩展依然是成员（p474）

> [!warning] 成员扩展的缺点：缺乏可扩展性（p474-475）
> 它们**属于类**，所以**你没法在"旁边"新增成员扩展**。
>
> 例子：想给 Exposed **加一个新数据库支持**，而这个库支持**某些新的列属性** —— 你**必须去修改 `Table` 类的定义**，把新属性的成员扩展函数加进去。
> **无法做到"不碰原始类"** —— 而普通（非成员）扩展可以。原因是**普通扩展拿不到存放定义所需的那个 `Table` 实例**。

**正在设计中的解决方案：context receivers（上下文接收者）**（p475）

> [!info] 前沿特性（截至写作时）（p475）
> Kotlin 团队正在设计一个能解决此问题的语言特性：**context receivers**。
> 它允许你**为一个函数指定多个接收者类型**。例如 `autoIncrement` 需要同时访问 `Table` 和 `Column<Int>`，就可以声明成**带 `Table` 上下文接收者的 `Column<Int>` 扩展函数**：
>
> ```kotlin
> context(Table)
> fun Column<Int>.autoIncrement(): Column<Int> {
>     // access properties and methods of both `Table` and `Column<Int>`
> }
> ```
>
> 提案仍在打磨，但**原型已可用**。详见对应 **KEEP**（Kotlin Evolution and Enhancement Process）文档：http://mng.bz/67Ge

> [!warning] 时态提醒
> 书里写的是"**正在设计/原型阶段**"。**[[上下文接收者]]（context receivers）后来在 Kotlin 2.x 被替换为 context parameters 方案**，复习时请以当下的官方提案状态为准，**不要假设它是稳定特性**。

**再看一个成员扩展：`SELECT` 查询里的 `eq`**（p475）

**Listing 13.23：在 Exposed 中连接两张表**（p475）

```kotlin
val result = (Country innerJoin Customer)
    .select { Country.name eq "USA" }          ❶
result.forEach { println(it[Customer.name]) }
```

❶ 对应这段 SQL：`WHERE Country.name = "USA"`

> [!note] 结构解读（p475）
> - `select` 可以调用在 **`Table` 上，或两张表的 join 结果**上；
> - 它的**参数是一个 lambda**，用于**指定筛选数据的条件**；
> - `eq` 是一个**[[中缀调用]]**函数，以 `"USA"` 为参数 —— 而且它**又是一个成员扩展**。

**`select` 与 `eq` 的简化声明**（p475-476）

```kotlin
fun Table.select(where: SqlExpressionBuilder.() -> Op<Boolean>) : Query
```

```kotlin
object SqlExpressionBuilder {
    infix fun<T> Column<T>.eq(t: T) : Op<Boolean>
    // ...
}
```

> [!note] `SqlExpressionBuilder` 的作用机制（p476）
> - 这个 **object 声明**定义了**多种表达条件**的方式：**比较值**、**检查 not null**、**算术运算**等等；
> - **你永远不会在代码里显式引用它**，但**每当它成为隐式接收者时，你就在调用它的方法**；
> - `select` 接受一个**带接收者的 lambda**，而 **`SqlExpressionBuilder` 对象正是这个 lambda 的隐式接收者** —— 于是 lambda 体内可以使用该 object 中定义的所有[[扩展函数]]，例如 `eq`。

> [!abstract] 小结：为什么需要成员扩展（p476）
> 你已经看到**两类作用于列的扩展**：① 用于**声明 `Table`** 的；② 用于**在条件中比较值**的。
> 若不用成员扩展，二者都得声明为 `Column` 的扩展或成员，**在任何上下文都能用**。
> **成员扩展给了你控制"可用场合"的手段**。

> [!info] 原文 Note：[[委托属性]] 与 DSL（p476）
> 第 9 章讲"框架中的委托属性"时已经用过 Exposed 的代码。
> **委托属性在 DSL 中经常出现**，Exposed 就是个好例子。这里不重复讨论（已详述）。
> 但如果你**想为自己的需求创建 DSL、或想改进 API 让它更干净**，请**记住[[委托属性]]这个特性**。

---

#### Summary 本章小结（p476）

| # | 结论 | 关联特性 |
|---|---|---|
| 1 | **内部 DSL 是一种 API 设计模式**：用它构建**表现力更强**、由**多个方法调用组成结构**的 API | [[DSL]] |
| 2 | **带接收者的 lambda 用嵌套结构重新定义了方法解析方式**（在 lambda 体内） | [[带接收者的 lambda]] |
| 3 | 接受带接收者 lambda 的**参数类型是扩展函数类型**；**调用函数在调用 lambda 时提供接收者实例** | 扩展函数类型 `T.() -> R` |
| 4 | 用 **Kotlin 内部 DSL** 而非**外部模板/标记语言**的好处：**能复用代码、能创建抽象** | 13.2.3 |
| 5 | **在基础类型上定义扩展**，可以为各类**字面量**造出可读语法（如时长 `1.days`） | [[扩展属性]] |
| 6 | 用 **`invoke` 约定**，你可以**把任意对象当函数一样调用** | [[invoke 约定]] |
| 7 | **kotlinx.html** 提供构建 HTML 页面的内部 DSL，且**可扩展以适配你的应用** | [[类型安全 builder]] |
| 8 | **[[Kotest]]** 提供在单元测试中写**可读断言**的内部 DSL | [[中缀调用]] |
| 9 | **Exposed** 提供**操作数据库**的内部 DSL | 成员扩展、[[委托属性]] |

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 本章覆盖哪三件事？其中哪两个语言特性此前未充分展开？各自此前在哪见过？
> 2. "干净的 API"包含哪两层意思？本章主攻哪一层？做到极致会怎样？
> 3. 表 13.1 里 7 组"常规写法 → 干净写法"分别用了什么特性？请默出至少 5 组。
> 4. Kotlin DSL 是动态类型的吗？它保留了静态类型的哪些好处？
> 5. 通用语言与领域特定语言的定义差别是什么？举两个最典型 DSL。
> 6. 声明式与命令式的差别？为什么说声明式往往更高效？
> 7. 外部 DSL 的三个代价是什么？它为什么难以与宿主语言结合？
> 8. 内部 DSL 与外部 DSL 在"语法"和"本质"上的差别？
> 9. Exposed 版的查询相对手写 SQL 有哪三点优势？
> 10. DSL 与普通（命令-查询）API 的分界特征是什么？普通 API 缺哪三样东西？
> 11. "函数名当动词、实参当名词"是在解释什么？为什么这让 DSL 配得上"语言"？
> 12. 在 Kotlin DSL 中，结构最常见的两种创造方式是什么？各举书中一例。
> 13. 为什么用 Kotlin 代码生成 HTML 比直接写文本好？两条理由。
> 14. `+"cell"` 这个写法背后是什么机制？
> 15. `(StringBuilder) -> Unit` 与 `StringBuilder.() -> Unit` 的差别？调用方式分别怎么写？
> 16. 什么叫接收者类型、接收者对象？扩展函数类型为什么叫"扩展"？
> 17. 源码里如何判断一个 lambda 有没有接收者？IDE 有什么辅助手段？
> 18. 标准库的 `buildString` 为什么能写成一行？
> 19. `apply` 与 `with` 的实现是什么？返回值分别是什么？何时可互换？
> 20. `TABLE` / `TR` / `TD` 为什么用大写命名？它们共同继承什么？继承它的目的是什么？
> 21. `tr(init: TR.() -> Unit)` 中 `init` 的类型决定了什么？
> 22. `this@table` / `this@tr` / `this@td` 各是什么类型？在 `td` 的 lambda 里哪些接收者可见？
> 23. builder 为什么必须用带接收者的 lambda？用普通 lambda 会怎样？
> 24. `@DslMarker` 是元注解吗？自定义 marker 注解怎么声明？
> 25. `@DslMarker` 的禁止规则原文是什么？违反后的报错原文是什么？有没有逃生办法？
---
> 1. 入口函数 `fun table(init: TABLE.() -> Unit) = TABLE().apply(init)` 做了哪三件事？
> 2. 把 `table { tr { } }` 写成最显式的形式是什么？
> 3. `doInit` 的职责是哪两条？为什么它要声明成 `protected fun <T : Tag>`？
> 4. `Tag.toString()` 是怎么把整棵树渲染成字符串的？为什么 `children` 是 `private`？
> 5. 为什么 HTML builder 块里可以直接写 `for` 循环动态生成标签？
> 6. 内部 DSL 相对 SQL/HTML 这类外部 DSL，在"抽象与复用"上的根本优势是什么？
> 7. `listWithToc` 的执行时序四步是什么？为什么它要写成 `BODY` 的扩展函数？
> 8. 把 `BODY` 换成 `HtmlBlockTag` 带来什么收益？
> 9. `bavarianGreeter("Dmitry")` 编译成什么？`invoke` 的签名受哪些限制（参数个数/返回类型/重载）？
> 10. 为什么 `lambda()` 本身也是 `invoke` 约定的应用？`Function2` 接口长什么样？它的泛型型变是什么？
> 11. `dependencies.implementation(...)` 与 `dependencies { implementation(...) }` 分别走哪条路径？
> 12. Listing 13.17 里 `operator fun invoke(body: DependencyHandler.() -> Unit) { body() }` 为什么函数体里 `body()` 不用写 `this.`？
> 13. 写出"让 `foo {}` 与 `foo.bar()` 共存"的通用模板三要素。
> 14. `s should startWith("K")` 中，`should` 与 `startWith` 各自的声明形态是什么？
> 15. `1.days` 是怎么实现的？Kotlin 对扩展属性的接收者类型有限制吗？
> 16. 什么叫成员扩展？用在 Exposed 的 `autoIncrement` 上带来哪两个价值？
> 17. 成员扩展的缺点是什么？为什么加新列属性必须改 `Table` 类？context receivers 想怎么解决？
> 18. `select { Country.name eq "USA" }` 里 `eq` 定义在哪里？`SqlExpressionBuilder` 为什么"从不被显式引用"却能调用它的方法？
> 19. 本章三条最重要结论：DSL 的分界线是什么？结构靠什么造？`invoke` 解决什么问题？
> 20. 书中列举的三个真实 DSL 库及其用途分别是什么？

## 相关笔记

- [[Kotlin]]
- [[DSL]]
- [[带接收者的lambda]]
- [[扩展函数]]
- [[扩展函数类型]]
- [[作用域函数]]
- [[apply]]
- [[with]]
- [[高阶函数]]
- [[lambda]]
- [[运算符重载]]
- [[infix]]
- [[类型安全builder]]
- [[@DslMarker]]
- [[元注解]]
- [[第12章 注解与反射]]
- [[带接收者的 lambda]]
- [[扩展属性]]
- [[中缀调用]]
- [[invoke 约定]]
- [[成员扩展函数]]
- [[委托属性]]
- [[类型安全 builder]]
- [[Kotest]]
- [[SQL]]
- [[上下文接收者]]
