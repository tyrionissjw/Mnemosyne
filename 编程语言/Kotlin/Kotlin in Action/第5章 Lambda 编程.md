---
title: "第5章 Lambda 编程"
source: "Kotlin in Action (2nd Edition) (Good Converted) (Sebastian Aigner, Roman Elizarov etc.) (z-library.sk, 1lib.sk, z-lib.sk).pdf"
author: "Sebastian Aigner, Roman Elizarov"
book: "Kotlin in Action 2nd"
tags:
  - 编程语言
  - Kotlin
  - 复习笔记
date: 2026-10-03
type: review-note
pages: "180-211"
status: 精读完成
rating: 核心必复习
source_chars: 55105
---

# 第5章 Lambda 编程

> [!info] 单章全览（p180-211）
> 本篇已把原先的上/下半篇合并为一篇：**前半篇 p180-195**，**后半篇 p196-211**。原有小节、代码块、Callout、页码标注与图表索引全部保留。


> [!abstract] 本段主线（p180-195，覆盖 5.1）
> 这一段的任务只有一个：**把「一段代码」当成「一个值」来传递**。围绕这个中心，原文分六步推进：
> 1. **5.1.1 为什么需要 lambda** —— 先指出旧 Java 用[[匿名对象]]/匿名内部类（anonymous inner class）实现回调的啰嗦，引出「函数作为值」这条[[一等函数]]路线，落到最经典的两个场景：事件监听器、[[集合]]遍历。
> 2. **5.1.2 lambda 与集合** —— 用「找最年长的人」对比手写 `for` 循环（Listing 5.3）与标准库 `maxByOrNull`（Listing 5.4），证明 lambda 不只是短，而是**把意图（intent）直接写出来**；顺手埋下 [[成员引用]] `Person::age`（Listing 5.5）。
> 3. **5.1.3 lambda 语法** —— 从最啰嗦的 `maxByOrNull({ p: Person -> p.age })` 一路简化到 `maxByOrNull { it.age }`，共 **6 步**（图 5.3）；核心是三条语法约定：**花括号包裹**、**无参数括号**、**箭头分隔参数与主体**，外加**最后一个 lambda 参数可以移出圆括号**。
> 4. **5.1.4 作用域访问（捕获）** —— lambda 能访问外层函数的参数与局部变量（这就是 [[闭包捕获]]），并对比 Java 的限制（见下段 p190-192）。
> 5. **5.1.5 成员引用** —— `::` 语法把「访问这个成员」本身变成可传递的值，包括顶层函数、扩展函数、属性、构造器引用对象。
> 6. **5.1.6 绑定 callable 引用** —— `person::age` 这种把接收者**绑死**的写法，与 5.1.5 的未绑定引用（`Person::age`，需额外传入接收者）是一对。
>
> **一句话记忆**：lambda 就是「带上下文的小代码块」，语法上靠**花括号 + 箭头 + it**，运行时靠**编译器生成的对象**，语义上通向[[函数式编程]]的三个标志（一等函数、[[不可变性]]、无副作用）。

> [!tip] 复习路线建议
> - 先记住图示：**`{ 参数 -> 主体 }`**，参数是 `p: Person`（不带小括号），主体最后一行表达式就是返回值（不要写 `return`）。
> - 再记住三条书写习惯：(a) lambda 是**最后一个实参**就移到 `()` 外面；(b) 它是**唯一实参**就把 `()` 整个删掉；(c) 单参数且类型可推断就写 `it`。
> - 最后记住三类坑：**嵌套 lambda 的 `it` 遮蔽**、**存进变量的 lambda 必须显式写参数类型**、**lambda 捕获局部变量会有额外对象开销**（详见 5.1.4）。
> - 本段与 [[第6章 集合与序列]] 直接相连：第 5 章讲语法，第 6 章讲基于这些语法的 `filter/map/groupBy` 等 API。

---

## 本章（本段）结构概览

| 小节 | 标题 | 页码 | 一句话核心问题 |
|---|---|---|---|
| 5.1 | Lambda 表达式与成员引用 | p180 | 代码块怎么变成可传递的值？ |
| 5.1.1 | lambda 简介：作为值的代码块 | p180 | 为什么匿名内部类不够用？ |
| 5.1.2 | lambda 与集合 | p181 | 手写循环 vs 标准库高阶函数差在哪？ |
| 5.1.3 | lambda 表达式的语法 | p183 | 从啰嗦到简化的 6 步是什么？ |
| 5.1.4 | 访问作用域中的变量 | p189 | lambda 捕获外围变量有什么后果？ |
| 5.1.5 | 成员引用 | p192 | `::` 怎么把成员访问变成值？ |
| 5.1.6 | 绑定的 callable 引用 | p194 | 绑定引用与未绑定引用的区别？ |

> [!note] 全章定位
> 第 5 章覆盖目标明确写着三件事：**用 lambda / 成员引用把代码片段传给函数**、**在 Kotlin 里定义[[函数式接口]]并和 Java 的函数式接口互操作**、**使用带接收者的 lambda**。本段只做第一件事（5.1），第二、三件事在 [[第5章 Lambda 编程]]（5.2/5.3/5.4）。

---

### 第 5 章 Lambda 编程（p180）

章节开篇定义：**lambda 表达式（或简称 lambda）本质就是可以传给其他函数的小代码块**。它带来的收益是把「常见代码结构」抽成库函数，**复用更多代码，同时表达力更强**；Kotlin 标准库重度依赖它。

> [!info] 建议复习原书图表：第 180 页 - 章节开篇 "This chapter covers"
> 核心结论：本章三条主线就是 **lambda/member reference → 函数式接口与 Java 互操作 → 带接收者的 lambda**，它们是递进关系，不是并列的三个孤立特性。

---

#### 5.1 Lambda 表达式与成员引用（p180）

> [!note] 核心考点：为什么 Java 8 引入 lambda 被称为「最受期待的语言改动」
> 因为在此之前，想「把一段行为传出去」只能**声明一个类、再传这个类的实例**（匿名内部类）；语法噪音大到把真正想表达的行为埋没了。lambda 让用户直接传代码块，等于把「传递行为」的语法成本降到接近零。

---

##### 5.1.1 lambda 简介：作为值的代码块（p180）

**典型需求的两句话形态**（这是判断「该用 lambda 了」的信号）：

| 需求描述 | 例子 |
|---|---|
| 「当某个事件发生时，运行这段处理逻辑」 | 按钮点击 → `setOnClickListener` |
| 「把这个操作施加到数据结构里的所有元素」 | 遍历列表 → `forEach` / `map` / `filter` |

**函数式编程三大标志**（原文 1.2.3 已讲过，此处作为 refresher 复述，p180-181）：

| 标志 | 含义 | 与 Kotlin 的对应 |
|---|---|---|
| **一等函数**（First-class functions） | 函数（行为片段）被当作值：可存变量、可作参数、可作返回值 | [[一等函数]]；[[Lambda 表达式]]与 [[函数类型]]是 Kotlin 让函数成为一等公民的语言机制 |
| **不可变性**（Immutability） | 对象创建后内部状态不可改变，即不能 mutate | [[不可变性]]；`val` + `data class` 的只读属性、返回新集合而非原地修改 |
| **无副作用**（No side effects） | 同样输入必得同样输出，且不修改外部对象/外部世界状态 | **纯函数**（pure function）；集合 API 的 `map/filter` 设计就建立在这上面 |

> [!warning] 易错点：这三个标志是「理念」不是「编译器保证」
> Kotlin 是**多范式**语言，它**不强制**纯函数、也不强制不可变。写了带副作用的 lambda（比如在 `forEach` 里改外部自增计数器）完全能编译通过——只是你就丢掉了函数式风格带来的好处（可推理、可并行、可缓存）。

**案例一：监听器（Listing 5.1 vs Listing 5.2）**

`OnClickListener` 只有一个方法 `onClick`。用第 4.4.1 节的 **object 声明**实现：

```kotlin
// Listing 5.1 Implementing a listener with an object declaration
button.setOnClickListener(object: OnClickListener {
    override fun onClick(v: View) {
        println("I was clicked!")
    }
})
```

改成 lambda 后：

```kotlin
// Listing 5.2 Implementing a listener with a lambda
button.setOnClickListener {
    println("I was clicked!")
}
```

> [!note] 关键解析
> 两段代码**语义完全相同**，但 Listing 5.2 去掉了 `object:` / 接口名 / `override` / 方法名 / 参数列表这些纯仪式性内容，**只留下「点击时要做什么」**。这里能直接用 lambda 代替接口实现，靠的就是 [[SAM 转换]]（SAM conversion：单个抽象方法的接口可以用 lambda 表达），原文说「细节留在本节后面讨论」。

> [!warning] 易错点：lambda 能替掉哪些 "{{ 匿名对象 }}"
> 只有**单抽象方法**（SAM）接口可以这样写。有两个及以上抽象方法的接口（如 `Comparator` 之外的多方法监听器、`TextWatcher` 的多个回调）**必须**用 `object: Xxx { ... }` 完整实现，不能塞进一个 lambda。

---

##### 5.1.2 lambda 与集合（p181）

**示例数据类**（贯穿第 5、6 章）：

```kotlin
data class Person(val name: String, val age: Int)
```

**对比：手工实现「找最年长的人」**

```kotlin
// Listing 5.3 Searching through a collection manually via a for loop
fun findTheOldest(people: List<Person>) {
    var maxAge = 0                        ❶
    var theOldest: Person? = null         ❷
    for (person in people) {
        if (person.age > maxAge) {        ❸
            maxAge = person.age
            theOldest = person
        }
    }
    println(theOldest)
}

fun main() {
    val people = listOf(Person("Alice", 29), Person("Bob", 31))
    findTheOldest(people)
    // Person(name=Bob, age=31)
}
```

- ❶ Stores the maximum age（保存当前最大年龄）
- ❷ Stores a person of the maximum age（保存该年龄对应的那个人）
- ❸ If the next person is older than the current oldest person, changes the maximum（遇到更年长的就更新两个变量）

改成标准库函数：

```kotlin
// Listing 5.4 Searching through a collection by using the maxByOrNull function
fun main() {
    val people = listOf(Person("Alice", 29), Person("Bob", 31))
    println(people.maxByOrNull { it.age })                        ❶
    // Person(name=Bob, age=31)
}
```

- ❶ Finds the maximum by comparing the ages（按 age 比较取最大值）

> [!note] 核心考点：`maxByOrNull` 的语义
> 它可以在**任何集合**上调用，接受**一个参数**：一个**选择函数**（selector），指明「比较哪个值」来确定最大元素。花括号里的 `{ it.age }` 就是实现这个选择逻辑的 lambda：**接收一个集合元素作参数，返回用来比较的值**。返回值是 `Person?`（可空），因为**空集合没有最大元素**——这也是名字里 `OrNull` 的来源。

> [!warning] 易错点：为什么是 `maxByOrNull` 而不是 `maxBy`
> `maxBy` 在旧版 Kotlin 里存在，但**空集合时会抛异常**，语义不诚实；新版把它拆成了 `maxByOrNull`（返回 `?`）和 `maxOf`（直接返回选择值、空集合抛异常）。看到老代码里的 `maxBy` 要知道它已被重命名/弃用。

**对比表：手写循环 vs 高阶函数**

| 维度 | 手写 `for` 循环（Listing 5.3） | `maxByOrNull { ... }`（Listing 5.4） |
|---|---|---|
| 代码量 | 需 2 个中间变量 + 循环 + 分支 | 一行 |
| 易错点 | **比较方向写反**就变成找最小值（`>` 写成 `<`） | 无（比较逻辑由库保证） |
| 可读性 | 要读完整个循环才知道在干什么 | **函数名 `maxBy` 直接在说「找最大」** |
| 意图表达 | 隐藏在实现细节里 | 明确 —— 原文强调这就是 **communicate your intent**（更清楚表达代码想干嘛） |

**成员引用的第一次露面**：

```kotlin
// Listing 5.5 Searching using a member reference
people.maxByOrNull(Person::age)
```

> [!tip] 记忆锚点
> **规则**：如果 lambda **只是**转发给某个函数或属性（`{ p -> p.age }` 这种没有额外逻辑的），它就可以被 **成员引用** `Person::age` 替换。原文说细节在 **5.1.5**（p192）。

> [!info] 建议复习原书图表：第 181-182 页（无图注的说明段）
> 核心结论：大多数我们日常对集合做的事，都能用「接受 lambda 或成员引用的库函数」简洁表达；**更短 + 更易理解 + 意图更清楚**，这三点就是标准库集合 API 存在的全部理由。第 6 章会对这些 API 逐个展开。

---

##### 5.1.3 lambda 表达式的语法（p183）

> [!info] 建议复习原书图表：第 183-184 页 - 图 5.1 Lambda expression syntax
> 结论：lambda 语法的三要素是 **① 永远被花括号 `{ }` 包裹 ② 参数不带圆括号 ③ 用箭头 `->` 把参数列表与主体（body）分开**。这张图之后所有简化写法的基础。

**语法骨架**：

```kotlin
{ x: Int, y: Int -> x + y }
// └──── 参数 ────┘    └─ body（最后一个表达式即返回值）
```

**lambda 可以存进变量，然后像普通函数一样调用**：

```kotlin
fun main() {
    val sum = { x: Int, y: Int -> x + y }
    println(sum(1, 2))                      ❶
    // 3
}
```

- ❶ Calls the lambda stored in a variable（调用存在变量里的 lambda）

**也可以直接调用**（但不推荐）：

```kotlin
fun main() {
    { println(42) }()
    // 42
}
```

> [!warning] 易错点 / 反直觉点：不要用 `{ ... }()`，用 `run { ... }`
> 原文明确说这种写法**不可读、而且没什么意义**（等价于直接执行 lambda 主体）。如果确实需要把一段代码包成块，用标准库函数 `run`：

```kotlin
fun main() {
    run { println(42) }    ❶
    // 42
}
```

- ❶ Runs the code in the lambda

`run` 真正好用的场景：**在「需要表达式」的位置执行多条语句**，例如顶层变量初始化时要做额外工作：

```kotlin
val myFavoriteNumber = run {
    println("I'm thinking!")
    println("I'm doing some more work...")
    42
}
```

> [!note] 关键考点：`run` 为什么没有运行时开销
> 原文埋了一句：这类调用（与「创建 lambda 再立即 `{...}()` 调用」不同）**没有运行时开销，和内建语言结构一样高效**。原因在 **10.2 节**讲——`run` 是 [[inline 内联函数]]，编译期会被内联展开。（这也是 [[作用域函数]] `run/let/with/apply/also` 的共同底层机制。）

**核心简化：六步走（以 `maxByOrNull` 为例）**

最啰嗦的完整形式：

```kotlin
people.maxByOrNull({ p: Person -> p.age })
```

> [!warning] 易错点：这行为什么难读
> 两个原因：① **标点太多**（一堆括号堆在一起，伤可读性）；② **参数类型可以从上下文推断出来**，写出来是多余的。

**第 1 步 —— 把 lambda 移出圆括号**：Kotlin 的**语法约定（syntactic convention）**：如果 lambda 是函数调用的**最后一个实参**，可以把它挪到括号外。

```kotlin
people.maxByOrNull() { p: Person -> p.age }
```

**第 2 步 —— 删空括号**：当 lambda 是**唯一实参**时，可以把空括号 `()` 也去掉。

```kotlin
people.maxByOrNull { p: Person -> p.age }
```

三种写法**完全等价**，最后一种最好读。

> [!note] 书写风格规范（考试/Code Review 都会问）
> | 情况 | 推荐写法 |
> |---|---|
> | lambda 是**唯一实参** | 一定写在外面，且去掉 `()` —— `f { ... }` |
> | 函数有多个实参，**只有最后一个**是 lambda | Kotlin 良好风格：把 lambda 留在外面 —— `f(a, b) { ... }` |
> | 要传**两个及以上** lambda | **移不出来（只能移出一个）**，所以通常全部留在 `()` 内 —— `f({ ... }, { ... })` |

**多实参场景的两个对照写法（`joinToString`，第 3 章用过）**：
标准库版 `joinToString` 额外接受一个**转换函数**参数，可以自定义元素到字符串的转换，而不必依赖 `toString()`。下面只打印名字：

```kotlin
// Listing 5.6 Passing a lambda as a named argument
fun main() {
    val people = listOf(Person("Alice", 29), Person("Bob", 31))
    val names = people.joinToString(
        separator = " ",
        transform = { p: Person -> p.name }
    )
    println(names)
    // Alice Bob
}
```

```kotlin
// Listing 5.7 Passing a lambda outside of parentheses
people.joinToString(" ") { p: Person -> p.name }
```

> [!note] 关键结论：命名实参 vs 移出括号，怎么选
> **Listing 5.6（具名实参 `transform =`）**：明确说明这个 lambda 是干什么用的，可读性最好。
> **Listing 5.7（移出括号）**：更简洁，但**没有显式说这个 lambda 的用途**，对不熟悉该函数的人反而更难懂。
> 所以：**多个 lambda 或者用途不清时用具名实参；`transform`/`selector` 这种一眼明白的就移出去。**

> [!info] 建议复习原书图表：第 187 页 - 图 5.2 "Move lambda ..." 动作
> 结论：IntelliJ IDEA / Android Studio **可以自动在两种写法之间来回转换**——光标放在 lambda 上，按 <kbd>Alt+Enter</kbd>（macOS <kbd>Option+Return</kbd>）或点黄色灯泡图标，选择 **Move Lambda Argument Out of Parentheses** / **Move Lambda Argument Into Parentheses**。这条在于告诉你：**两种写法没有语义差别，别为风格争论，让 IDE 替你改。**

**第 3-4 步 —— 去掉参数类型（类型推断）**

```kotlin
// Listing 5.8 Omitting the lambda parameter type
people.maxByOrNull { p: Person -> p.age }   ❶
people.maxByOrNull { p -> p.age }           ❷
```

- ❶ Parameter type explicitly written（显式写类型）
- ❷ Parameter type inferred（类型被推断）

> [!note] 核心考点
> 和局部变量一样：**能被推断就不用写**。`maxByOrNull` 的 lambda 参数类型**永远等于集合元素类型**——编译器知道你在 `List<Person>` 上调 `maxByOrNull`，所以它推得出 lambda 参数是 `Person`。
> **简单规则（原文给的）**：永远**先不写类型**，编译器抱怨了再补上。也可以**只给部分参数写类型**（其余只写名字），用于某个类型推断不出来、或显式类型能让代码更清楚的场景。

**第 5 步 —— 用默认参数名 `it`**

```kotlin
// Listing 5.9 Using the default parameter name it
people.maxByOrNull { it.age }    ❶
```

- ❶ `it` is an autogenerated parameter name（`it` 是自动生成参数名）

> [!note] `it` 的生成条件（两条必须同时满足）
> 1. 上下文期望的 lambda **只有一个参数**；
> 2. 该参数的类型**可以被推断**。
> **且**只有当你没有显式给参数命名时才生成。

> [!warning] 易错点（高频）：别滥用 `it`
> 原文给了明确警告：
> - **嵌套 lambda** 时务必给每个参数显式命名，否则很难分清这个 `it` 到底指哪个值，而且编译器会给警告 **"Implicit parameter `it` of enclosing lambda is shadowed"**（外层 lambda 的隐式参数 `it` 被遮蔽了）。
> - 当参数的**含义或类型从上下文看不清楚**时，也应该显式命名。
> `it` 是为了简洁，不是为了降低可读性。

> [!info] 建议复习原书图表：第 187-188 页 - 图 5.3 六步简化流程图
> 结论：这张图把 `maxByOrNull` 的简化过程画成 **6 步**：(1) 把 lambda 移出圆括号 → (2) 删掉空下来的括号 → (3) 不再显式写 `p` 的类型 → (4) 用 Kotlin [[类型推断]] → (5) 用单参数隐式名 `it` → (6) 进一步用 [[成员引用]] `Person::age`。**这六步就是本小节全部语法的全部内容。**

**第 6 步 —— 成员引用**（详见 5.1.5，p192）：

```kotlin
people.maxByOrNull(Person::age)
```

> [!warning] 易错点：把 lambda 存进变量时，类型必须显式写
> 因为**没有上下文可供推断参数类型**：

```kotlin
val getAge = { p: Person -> p.age }
people.maxByOrNull(getAge)
```

对比前面的 `val sum = { x: Int, y: Int -> x + y }` —— 同样是这个原因。这条与 Listing 5.8 的「能推断就不写」形成对照：**有没有上下文（context）是关键分水岭**。

**lambda 主体可以是多条语句**：**最后一条表达式就是返回值**，不需要（也不应该）写 `return`。

```kotlin
fun main() {
    val sum = { x: Int, y: Int ->
       println("Computing the sum of $x and $y...")
       x + y
    }
    println(sum(1, 2))
    // Computing the sum of 1 and 2...
    // 3
}
```

> [!note] 核心考点：多语句 lambda 的「返回值」
> lambda **不受限于单行表达式**；主体多语句时**最后一条表达式 = 结果**。（反过来：如果用 `return`，那是**非局部返回**，只有在 [[inline 内联函数]]的语境下才合法——这是 lambda 里写 `return` 经常编译不过的根因，详见第 8/10 章。）

##### 5.1.4 访问作用域中的变量（p189）

> [!info] 建议复习原书图表：第 189-190 页 - 图 5.4 lambda 捕获外围变量
> 结论：`forEach` 的 lambda 可以访问外层定义的 `prefix` 变量，以及**外围所有作用域**里的其它变量——一路向上直到**外围类作用域**和**文件作用域**。这正是 [[闭包捕获]] 的直观图景。

第一个示例（`forEach`）：

```kotlin
// Listing 5.10 Using function parameters in a lambda
fun printMessagesWithPrefix(messages: Collection<String>, prefix: String) {
    messages.forEach {            ❶
        println("$prefix $it")    ❷
    }
}

fun main() {
    val errors = listOf("403 Forbidden", "404 Not Found")
    printMessagesWithPrefix(errors, "Error:")
    // Error: 403 Forbidden
    // Error: 404 Not Found
}
```

- ❶ Takes as an argument a lambda specifying what to do with each element（接受一个 lambda，指明对每个元素做什么）
- ❷ Accesses the prefix parameter in the lambda（在 lambda 里访问 `prefix` 参数）

> [!note] 核心考点：lambda 与匿名内部类的类比
> 在函数里声明**匿名内部类**时，可以从类内部引用该函数的**参数与局部变量**；lambda **完全一样**。这解释了为什么 Kotlin 里 lambda 能丝滑替代 Java 的匿名类，也解释了为什么 `it` 这个隐式参数名和外围变量同名时会出现遮蔽警告。

> [!tip] `forEach` 的冷静评价（原文原话）
> `forEach` 是最基本的集合操作函数，**做的事就是对每个元素调用给定的 lambda**。它比普通 `for` 循环**稍微简洁一点**，但**没有更多优势**——所以**不必急着把所有循环都改写成 lambda**。这条建议在性能优化（涉及 [[内联函数]] 与迭代器开销量）时尤其重要。

**Kotlin 与 Java 在此处的重大差别**：Kotlin **不限于访问 final 变量**，可以在 lambda 内部**修改**变量。

```kotlin
// Listing 5.11 Changing local variables from a lambda
fun printProblemCounts(responses: Collection<String>) {
    var clientErrors = 0                  ❶
    var serverErrors = 0                  ❶
    responses.forEach {
        if (it.startsWith("4")) {
            clientErrors++                ❷
        } else if (it.startsWith("5")) {
            serverErrors++                ❷
        }
    }
    println("$clientErrors client errors, $serverErrors server errors")
}

fun main() {
    val responses = listOf("200 OK", "418 I'm a teapot",
                           "500 Internal Server Error")
    printProblemCounts(responses)
    // 1 client errors, 1 server errors
}
```

- ❶ Declares variables that will be accessed from the lambda（声明将被 lambda 访问的变量）
- ❷ Modifies variables in the lambda（在 lambda 里修改它们）

> [!note] 关键术语：捕获（capture）
> 被 lambda 访问的外部变量（`prefix`、`clientErrors`、`serverErrors`）称为**被该 lambda 捕获**（captured by the lambda）。

**为什么可以？——生命周期与实现机制**

> [!note] 核心考点（p191）
> 默认情况下，局部变量的**生命周期受限于声明它的那个函数**。但如果它被 lambda 捕获，使用它的那段代码可以被**存起来稍后执行**。两种变量的处理不同：

| 被捕获的是 | 实现 | 对应 Java |
|---|---|---|
| **final 变量**（Kotlin 的 `val`） | **值**被直接复制，和 lambda 代码存在一起 | Java 只能捕获 final 变量，做法相同（复制值） |
| **非 final 变量**（Kotlin 的 `var`） | 值被装进一个**特殊的包装器（wrapper）**，lambda 存的是**这个包装器的引用** | Java 里要手工模拟：声明**单元素数组**，或造一个**包装类实例**来存可变引用 |

手工模拟版（解释底层，实际不用写）：

```kotlin
class Ref<T>(var value: T)           ❶

fun main() {
    val counter = Ref(0)
    val inc = { counter.value++ }    ❷
}
```

- ❶ Class used to simulate capturing a mutable variable（用来模拟捕获可变变量的类）
- ❷ Formally, an immutable variable is captured, but the actual value is stored in a field and can be changed.（形式上捕获的是不可变变量，但实际值存在字段里、可以改变）

真实写法（编译器替你做上面的事）：

```kotlin
fun main() {
    var counter = 0
    val inc = { counter++ }
}
```

> [!note] 关键解析：为什么 `Ref` 方案能成立
> `Ref` 变量本身是 **final 的，很容易被捕获**；而真正要改的值存在它的 `value` 字段里，lambda 改字段不影响「引用不可变」这个前提。这是 Java 时代 ⟶ Kotlin 时代被**编译器自动化**的一个典型 trick。

> [!warning] 易错点（本小节最重要的坑）：异步执行时，修改看不见
> 原文警告：如果 lambda 被当作**事件处理器**或**异步执行**，那么对局部变量的修改**只在 lambda 真正被执行时才发生**。下面这个「统计按钮点击次数」的函数**永远返回 0**：

```kotlin
fun tryToCountButtonClicks(button: Button): Int {
    var clicks = 0
    button.onClick { clicks++ }
    return clicks
}
```

> [!warning] 为什么恒为 0
> `onClick` 处理器确实会改 `clicks`，但你**观察不到**这个修改——因为处理器是在**函数返回之后**才被调用的。正确做法是**不要把计数存在局部变量里**，而存在**函数之外仍可访问的位置**，例如类的属性。
> **推广**：凡是「注册回调 + 立刻读结果」的写法，都是错的；回调的结果必须用**并发/异步原语**（见 [[协程]] 与挂起、回调 → suspend 转换）或**共享状态**来传递。

---

##### 5.1.5 成员引用（p192）

> [!note] 动机
> 如果**你想传的那段代码已经定义成了一个函数**，当然可以传一个「去调用它的 lambda」——但这是**冗余**的。能不能**直接传函数**？答案是 `::` 运算符（和 Java 8 一样）：

```kotlin
val getAge = Person::age
```

> [!info] 建议复习原书图表：第 193 页 - 图 5.5 Member reference syntax
> 结论：**双冒号把「类名」与「成员名（方法或属性）」分开**；这个表达式叫**成员引用**（member reference），它是「创建一个只调用某一个方法 / 只访问某一个属性的函数值」的简写语法。

它等价于：

```kotlin
val getAge = { person: Person -> person.age }
```

> [!warning] 易错点：成员引用后面**不要加圆括号**
> 不管引用的是**函数还是属性**，都**不能**在名字后面写 `()`。因为你不是**调用**（invoke）它，而是在拿它的**引用**（reference）。写成 `Person::age()` 是错的。

> [!note] 核心考点：成员引用与 lambda 类型相同 ⟹ 可互换
> 成员引用的类型和「调用该成员的 lambda」的类型**完全一样**，所以两者可以**随意互换**：

```kotlin
people.maxByOrNull(Person::age)                        ❶
people.maxByOrNull { person: Person -> person.age }    ❶
```

- ❶ These calls are equivalent.（这两次调用等价）

**四种可用 `::` 引用的目标**：

| 目标 | 写法 | 备注 |
|---|---|---|
| 类成员（属性/方法） | `Person::age` | 类名 + `::` + 成员名 |
| **顶层函数**（不属于任何类） | `::salute` | **省略类名，直接以 `::` 开头** |
| **构造器** | `::Person` | 双冒号后面写**类名**，可延迟/保存「创建实例」这个动作 |
| **扩展函数** | `Person::isAdult` | 虽然 `isAdult` 不是 `Person` 的成员，但可以像成员一样通过引用访问 |

1) 顶层函数引用：

```kotlin
fun salute() = println("Salute!")

fun main() {
    run(::salute)    ❶
    // Salute!
}
```

- ❶ Reference to the top-level function（对顶层函数的引用）
> 这里 `::salute` 作为实参传给标准库函数 `run`，由 `run` 去调用它。（呼应 5.1.3：`run` 是 inline，无额外开销。）

2) 多参数函数 —— 用成员引用避免重复参数名和类型：

```kotlin
val action = { person: Person, message: String ->   ❶
    sendEmail(person, message)
}
val nextAction = ::sendEmail                        ❷
```

- ❶ This lambda delegates to a sendEmail function.（这个 lambda 转发给 `sendEmail`）
- ❷ You can use a member reference instead.（可以改用成员引用）
> **收益**：`::sendEmail` 省掉了「把参数一个个搬进搬出」的样板，参数越多收益越大。

3) 构造器引用：

```kotlin
data class Person(val name: String, val age: Int)

fun main() {
    val createPerson = ::Person         ❶
    val p = createPerson("Alice", 29)
    println(p)
    // Person(name=Alice, age=29)
}
```

- ❶ An action of creating an instance of Person is saved as a value.（「创建 `Person` 实例」这个动作被保存为值）

4) 扩展函数引用：

```kotlin
fun Person.isAdult() = age >= 21
val predicate = Person::isAdult
```

> [!note] 关键解析
> `isAdult` 虽然**不是** `Person` 的成员，却能像成员一样被引用来访问——正如你能在实例上像成员一样调用它：`person.isAdult()`。这体现了 Kotlin 里**扩展成员「看起来像成员」**的一致性设计，也说明 `Person::isAdult` 的类型是 `Person.() -> Boolean`（带接收者的函数类型），而非普通 `(Person) -> Boolean`——这正是下一小节与 5.4「带接收者的 lambda」的连接点。

---

##### 5.1.6 绑定的 callable 引用（p194）

前面所有成员引用都**指向「类的某个成员」**（还需要传入实例）。**绑定 callable 引用**（bound callable reference）用同样的语法，去**捕获某个特定对象实例上的方法引用**。

```kotlin
fun main() {
    val seb = Person("Sebastian", 26)
    val personsAgeFunction = Person::age    ❶
    println(personsAgeFunction(seb))        ❷
    // 26
    val sebsAgeFunction = seb::age          ❸
    println(sebsAgeFunction())              ❹
    // 26
}
```

- ❶ A member reference that returns the age of a given person ...（返回「给定某个人」年龄的成员引用）
- ❷ ... takes the Person object as an argument.（……需要一个 `Person` 对象作实参）
- ❸ A bound member reference that returns the age of a specific person ...（返回「某个特定人」年龄的绑定成员引用）
- ❹ ... is bound to a specific object and takes no arguments.（……绑定到特定对象，**不接收参数**）

> [!note] 核心考点：两种引用的对比

| 维度 | 未绑定（unbound）`Person::age` | 绑定（bound）`seb::age` |
|---|---|---|
| 写在哪 | 类名在前 | **实例**在前 |
| 是否绑定接收者 | 否，接收者是**额外参数** | 是，接收者**已固定**为 `seb` |
| 函数类型 | `(Person) -> Int` | `() -> Int` |
| 调用形式 | `personsAgeFunction(seb)` | `sebsAgeFunction()` |
| 等价 lambda | `{ p: Person -> p.age }` | `{ seb.age }` |
| 适用场景 | 需要对任意实例生效（`maxByOrNull(Person::age)`） | 只想盯着某个对象（`button::setText`、把某实例方法挂成回调） |

> [!info] 建议复习原书图表：第 195 页 - 图 5.6 绑定 callable 引用
> 结论：`seb::age` 等价于显式写 `{ seb.age }`，只是**更简洁**；这张图想说明的是**绑定引用不是新特性，只是「lambda 捕获了接收者」的语法糖**。

> [!warning] 易错点：绑定引用的生命周期陷阱
> `seb::age` 会把 **`seb` 这个实例本身**存进引用对象里。若把这个引用长期保存（例如存到全局回调容器），相当于**长期持有该实例的强引用**，可能阻止它被 GC —— 与 [[协程]]里「协程泄漏持有 Activity」是同一类问题。

> [!tip] 本段小结（5.1 收尾）
> 到这里，5.1 的两条主线已经闭合：
> - **语法链**：`{ p: Person -> p.age }` → `() { ... }` → `{ ... }` → `{ p -> ... }` → `{ it.age }`（六步简化）
> - **值化链**：lambda → 成员引用 `Class::member` / `::topLevel` / `::Constructor` / `Class::extension` → **绑定引用** `instance::member`
>
> 下一步 5.2-5.4 会回答一个还没解决的问题：**`button.setOnClickListener { ... }` 为什么能直接实现 Java 的接口？** 答案就是 [[SAM 转换]] 与 Kotlin 的 `fun interface`。

---

---


> [!abstract] 本段主线（p196-211，覆盖 5.2 / 5.3 / 5.4）
> 这一段回答第一章留下来的那个未决问题：**为什么 Kotlin 的 lambda 能直接塞给 Java 的接口参数？** 并顺着这条线走到 Kotlin 自己的重点是：
> 1. **5.2 使用 Java 函数式接口（SAM）** —— 定义「**只有一个抽象方法**的接口」= **函数式接口 / SAM 接口**（`Runnable`、`Callable`、`OnClickListener`）。核心结论：**lambda ⟶ SAM 实例是编译器自动做的**，装入的是**匿名类实例**；是否**每次调用都新建实例**，取决于 lambda 有没有**捕获外围变量**。
> 2. **5.2.1** —— 任何「期望函数式接口」的 Java 方法都能直接传 lambda（`postponeComputation(1000) { println(42) }`）。
> 3. **5.2.2** —— 自动转换不管用时用 **SAM 构造器** `Runnable { ... }` 显式转换：主要在**返回值**、**存变量复用**、**重载歧义**三个场景。
> 4. **5.3 `fun interface`** —— Kotlin 侧自己定义 SAM 接口：**恰好一个抽象方法 + 任意多个非抽象方法**；它比[[函数类型]]强在「能表达更复杂的契约」，还能让 **Java 调用点更干净**（免 `Unit.INSTANCE`）。
> 5. **5.4 带接收者的 lambda** —— `with` / `apply` / `also` 三个[[作用域函数]]：写法上像语言内建结构，本质是「**lambda 体内 `this` 换成另一个对象**」。
>
> **一句话记忆**：SAM 是「**lambda 到 Java 世界的桥**」，`fun interface` 是「Kotlin 版的桥」，[[带接收者的 lambda]] 是「**让 lambda 体内换个 `this`**」——三者串起来正好是本章开篇承诺的第二、三条主线。

> [!tip] 复习路线建议
> - 5.2 抓住两个对照：**匿名类 vs lambda**（语法）、**每次新建实例 vs 复用单例**（运行时）。后者是面试/性能调优的高频点，别搞反。
> - 记住「**lambda 里没有 `this`**」这条：它决定了**能不能在监听器里自我注销**。
> - 5.3 抓住一句话选型规则：**只需规定「哪些入参 + 什么返回值」就用[[函数类型]]；契约复杂、或要被 Java 调用就用 `fun interface`**。
> - 5.4 记住三个函数的区别只需一张表：**返回值**（`with`/`also`/`apply` 各返回什么）+ **上下文对象是 `this` 还是 `it`**。
> - 前置知识：[[第5章 Lambda 编程]]（5.1 lambda 语法与[[成员引用]]）；后续：[[第6章 集合与序列]]，以及 10.1 节的[[函数类型]]、8.1.6 节的 `Unit` 类型。

---

## 后半篇结构概览（p196-211）
| 小节 | 标题 | 页码 | 一句话核心问题 |
|---|---|---|---|
| 5.2 | 使用 Java 函数式接口：单抽象方法（SAM） | p196 | Kotlin lambda 为什么能传给 Java 接口参数？ |
| 5.2.1 | 把 lambda 作为形参传给 Java 方法 | p198 | 编译器具体生成了什么对象？何时复用、何时新建？ |
| 5.2.2 | SAM 构造器：显式把 lambda 转成函数式接口 | p199 | 自动转换失效时怎么办？ |
| 5.3 | 在 Kotlin 中定义 SAM 接口：`fun interface` | p201 | Kotlin 自己怎么写函数式接口？何时用？ |
| 5.4 | 带接收者的 lambda：`with`、`apply`、`also` | p204 | lambda 体内的 `this` 怎么换成别的对象？ |
| 5.4.1 | 对同一对象执行多个操作：`with` | p204 | 为什么「像内建结构」却没有运行时开销？ |
| 5.4.2 | 初始化与配置对象：`apply` | p207 | `apply` 与 `with` 差在哪？ |
| 5.4.3 | 对对象执行附加动作：`also` | p209 | `also` 与 `apply` 的 `this`/`it` 区别？ |

---

### 5.2 使用 Java 函数式接口：单抽象方法（SAM）（p196）

> [!info] 建议复习原书图表：第 196 页 - 图 5.6 常规成员引用 vs 绑定成员引用（承上图表）
> 结论：常规成员引用（`Person::age`）**接收一个对象实例作参数**再取成员值；绑定成员引用（`seb::age`）**不接收参数**、直接返回它被绑定的那个对象的成员值。这张图是上一小节 5.1.6 的收尾图。

> [!note] 背景与定位
> [[JVM]] 生态里已经有大量**用 Kotlin 写**的库，它们可以直接利用 Kotlin 的 lambda；但你很可能也要在项目里用**Java 写的库**。好消息是：**Kotlin 的 lambda 与 Java API 完全互操作**（fully interoperable）。本节就是讲清楚它到底怎么实现。

**回到开篇的例子**：

```kotlin
button.setOnClickListener {     ❶
    println("I was clicked!")
}
```

- ❶ Passes the lambda as an argument（把 lambda 当实参传入）

对应的 Java 声明：

```java
/* Java */
public class Button {
    public void setOnClickListener(OnClickListener l) { ... }
}
```

```java
/* Java */
public interface OnClickListener {
    void onClick(View v);
}
```

**三种写法的演进对比**：

| 语言/版本 | 写法 | 评价 |
|---|---|---|
| Java 8 之前 | 必须 `new OnClickListener() { @Override public void onClick(View v) { ... } }` | 匿名类样板满天飞 |
| Java 8 起 | `button.setOnClickListener(view -> { /* ... */ });` | 可以用 lambda 了 |
| **Kotlin** | `button.setOnClickListener { view -> /* ... */ }` | **直接传 lambda** |

> [!info] 建议复习原书图表：第 197-198 页 - 图 5.7 SAM 接口的方法参数与 lambda 参数一一对应
> 结论：用来实现 `OnClickListener` 的 lambda **恰好有一个 `View` 类型的参数**，与接口里 `onClick` 方法的参数完全对应。这张图说明白的是 **SAM 转换的映射规则：lambda 的参数列表 == 那个唯一的抽象方法（SAM）的参数列表。**

> [!note] 核心定义（要背）
> 之所以能这么干，是因为 `OnClickListener` **只有一个抽象方法**。这类接口被称为 **函数式接口**（functional interfaces），或 **单抽象方法接口**（**single abstract method, SAM** interfaces）。
> Java API 里到处都是：`Runnable`、`Callable`，以及大量接受它们的方法。**Kotlin 允许在调用「期望函数式接口」的 Java 方法时使用 lambda**，从而让你的 Kotlin 代码保持干净、地道（idiomatic）。

> [!warning] 易错点（原文代码笔误，如实标注）
> 原书第 196-197 页 Java 8 之前的示例 `button.setOnClickListener(new OnClickListener() { ... }` **少了一个右括号**：匿名类体闭合后还需要一个 `)` 来闭合 `setOnClickListener(...)` 调用。正确应为 `});`（匿名类 `}` + 方法调用 `)` + 分号）。此处按原文保留，但阅读时请注意。

---

#### 5.2.1 把 lambda 作为形参传给 Java 方法（p198）

**规则**：可以把 lambda 传给**任何**期望函数式接口的 Java 方法。

```java
/* Java */
void postponeComputation(int delay, Runnable computation);
```

```kotlin
postponeComputation(1000) { println(42) }
```

> [!note] 核心考点：编译器到底做了什么
> 说「转换成一个 `Runnable` 实例」，严格意思是：**编译器替你创建一个「实现 `Runnable` 的匿名类」的实例，并把 lambda 作为那个唯一的抽象方法（此处是 `run`）的方法体**。转换是**自动**发生的，你什么都不用写。

等价的显式写法：

```kotlin
postponeComputation(1000, object : Runnable {    ❶
    override fun run() {
        println(42)
    }
})
```

- ❶ Passes an object expression as an implementation of a functional interface（把对象表达式作为函数式接口的实现传入）

**对照表：显式匿名对象 vs lambda（接下来是本节最硬的性能考点）**

| 场景 | 每次调用是否新建实例 | 说明 |
|---|---|---|
| 显式声明 `object : Runnable { ... }` | **每次调用都新建** | 语义上就是「新建一个对象」 |
| lambda **不访问**外围函数里的任何变量（无捕获） | **复用同一个实例** | 编译器在多次调用之间复用同一个匿名类实例 |
| lambda **捕获**了外围作用域的变量 | **每次调用都新建** | 编译器为每次调用创建对象，并把被捕获变量的值存为该对象的字段 |

不捕获 ⟹ 全程序只有一个 `Runnable` 实例：

```kotlin
postponeComputation(1000) { println(42) }   ❶
```

- ❶ One instance of Runnable is created for the entire program.**（整个程序只创建一个 `Runnable` 实例）**

捕获 ⟹ 每次 `handleComputation` 调用都用新的 `Runnable` 实例，`id` 存为它的字段：

```kotlin
fun handleComputation(id: String) {
    postponeComputation(1000) {       ❶
        println(id)                   ❷
    }
}
```

- ❶ Creates a new instance of Runnable on each handleComputation call（每次调用 `handleComputation` 都新建 `Runnable` 实例）
- ❷ Captures the variable id in a lambda（在 lambda 里捕获变量 `id`）

> [!warning] 易错点（范围限定，非常重要）
> 「为 lambda 创建匿名类和实例」这套说法**只适用于「期望函数式接口的 Java 方法」**，**不适用于**用 Kotlin 扩展方法操作集合的场景：
> - 如果你把 lambda 传给被标记为 **`inline`** 的 Kotlin 函数，**根本不会创建匿名类**；
> - **绝大多数标准库函数都是 `inline` 的**（所以 `filter/map/forEach {}` 在 Kotlin 里没有这类对象分配开销）；
> - 原理在 **10.2 节**展开——即 [[内联函数]]。
>
> **记忆法**：**Java 回调 → 匿名类；Kotlin inline 集合操作 → 内联展开（无对象）**。混为一谈就会得出「Kotlin 的 map 比 Java 流还慢」这种错误结论。

---

#### 5.2.2 SAM 构造器：显式把 lambda 转换成函数式接口（p199）

> [!note] 定义
> **SAM 构造器**（SAM constructor）是**编译器生成的函数**，用来把 lambda **显式转换**成「单抽象方法接口」的实例。用在**编译器不会自动做转换**的上下文里。

**必须使用 SAM 构造器的三个场景**：

| 场景 | 为什么不行 | 写法 |
|---|---|---|
| 方法**返回**一个函数式接口实例 | 不能直接 `return` 一个 lambda（没有目标类型可推断） | `return Runnable { ... }` |
| 需要把**由 lambda 生成的接口实例存进变量**（例如多个按钮共用同一个监听器） | 变量声明处要一个明确的类型 | `val listener = OnClickListener { ... }` |
| **重载方法**让编译器选不出正确的重载 | 传 lambda 给重载方法时编译器无法确定 overload | 用 `Runnable { }` / `IntCondition { }` 显式指定类型 |

**场景 1：返回值（Listing 5.12）**

```kotlin
// Listing 5.12 Using a SAM constructor to return a value
fun createAllDoneRunnable(): Runnable {
    return Runnable { println("All done!") }
}

fun main() {
    createAllDoneRunnable().run()
    // All done!
}
```

> [!note] 核心考点：SAM 构造器的签名
> **名字 = 底层函数式接口的名字**；**接受一个实参**（那个用来充当唯一抽象方法体的 lambda）；**返回值 = 实现了该接口的类的实例**。

**场景 2：复用同一个监听器实例（Listing 5.13）**

```kotlin
// Listing 5.13 Using a SAM constructor to reuse a listener instance
val listener = OnClickListener { view ->       ❶
    val text = when (view.id) {                ❷
        button1.id -> "First button"
        button2.id -> "Second button"
        else -> "Unknown button"
    }
    toast(text)                                ❸
}
button1.setOnClickListener(listener)
button2.setOnClickListener(listener)
```

- ❶ Invokes the SAM constructor with a lambda（用 lambda 调用 SAM 构造器）
- ❷ Uses view.id to determine which button was clicked（用 `view.id` 判断点的是哪个按钮）
- ❸ Shows the value of text to the user（把 `text` 展示给用户）

> [!note] 关键解析
> `listener` 通过 `view.id` 判断事件来源再分别处理。**同样的事你也可以用 `object declaration`（`object : OnClickListener { ... }`）来做**，但 SAM 构造器更简洁。原文还提到这段通常是 Android 应用里 `Activity.onCreate` 的一部分。

**「lambda 与增删监听器」——本节最反直觉的一条**

> [!warning] 易错点（高频）：lambda 里没有 `this`
> 与匿名对象不同，**lambda 里没有属于自己的 `this`**——**没有任何办法引用「lambda 被转换成的那个匿名类实例」**。因为在编译器眼里，**lambda 是一段代码块，不是一个对象**，你不能把它当对象引用。lambda 里的 `this` 指向的是**外围的类**。
>
> **直接后果**：如果你的事件监听器需要在处理事件时**把自己注销**（unsubscribe itself），**就不能用 lambda**，必须改用**匿名对象**实现监听器：在匿名对象里，`this` 指向那个对象自己的实例，可以把它传给「移除监听器」的 API。

| 写法 | `this` 指向 | 能否自我注销 |
|---|---|---|
| lambda `{ ... }` | **外围类** | ❌ 不能 |
| 匿名对象 `object : X { ... }` | **该匿名对象实例** | ✅ 能 |

> [!tip] 第三条 SAM 构造器用途（原文一句话，别漏）
> 即便 SAM 转换在**方法调用**中通常自动发生，但当你把 lambda 传给**重载方法**时，**编译器可能无法选出正确的重载**。这时**显式使用 SAM 构造器**是解决编译错误的好办法。

---

### 5.3 在 Kotlin 中定义 SAM 接口：`fun interface`（p201）

> [!note] 定位
> 在 Kotlin 里，多数情况下你可以直接用[[函数类型]]（function types）来表达行为，不必像 Java 那样定义函数式接口。（此外 **11.3.7 节**还会介绍用 **typealias** 给函数类型起更具表达力的名字。）
> 但有时你想写得**更明确**——这时可以在 Kotlin 里声明一个 **`fun interface`**，定义自己的函数式接口。

> [!note] 核心考点：`fun interface` 的结构约束
> Kotlin 的函数式接口**恰好包含（exactly）一个抽象方法**，但**可以额外包含若干个非抽象方法**。这让你能表达「塞不进函数类型签名」的更复杂结构。

```kotlin
// Listing 5.14 A functional interface in Kotlin contains exactly one abstract method
fun interface IntCondition {
    fun check(i: Int): Boolean                        ❶
    fun checkString(s: String) = check(s.toInt())     ❷
    fun checkChar(c: Char) = check(c.digitToInt())    ❷
}

fun main() {
    val isOdd = IntCondition { it % 2 != 0 }
    println(isOdd.check(1))
    // true
    println(isOdd.checkString("2"))
    // false
    println(isOdd.checkChar('3'))
    // true
}
```

- ❶ Exactly one abstract method ...（恰好一个抽象方法）
- ❷ ... and additional non-abstract methods（以及额外的非抽象方法）

> [!note] 关键解析：非抽象方法是「免费加成」
> `checkString` / `checkChar` 只是**基于抽象成员 `check` 派生的便利方法**，它们**不算抽象方法**，所以不破坏「恰好一个抽象方法」的规则。你仍然**只用 SAM 构造器 + 一个 lambda 就用实现了整个接口**，同时白得了两个额外 API。这就是 `fun interface` 比 `typealias (Int) -> Boolean` 更强的地方。

**调用侧：函数式接口被「动态实例化」**

> [!note] 核心考点
> 当一个函数的形参类型是 `fun interface` 时，你依然可以**直接传一个 lambda**，或者**传一个 lambda 的引用**——两种方式都会**动态实例化**（dynamically instantiate）该接口的实现。

```kotlin
// Listing 5.15 The functional interface is dynamically instantiated
fun checkCondition(i: Int, condition: IntCondition): Boolean {
    return condition.check(i)
}

fun main() {
    checkCondition(1) { it % 2 != 0 }                 ❶
    // true
    val isOdd: (Int) -> Boolean =  { it % 2 != 0 }
    checkCondition(1, isOdd)                          ❷
    // true
}
```

- ❶ Either pass a lambda directly ...（或者直接在位置上写 lambda）
- ❷ ... or reference a lambda with a matching signature.（或者传一个签名匹配的 lambda 引用）

> [!warning] 易错点：为什么 `val isOdd: (Int) -> Boolean` 能当 `IntCondition` 用
> 因为 lambda 的类型（`(Int) -> Boolean`）与 SAM 的抽象方法签名一致，Kotlin 会**在调用点**把它包成 `IntCondition` 的实例（这就是「动态实例化」）。**注意**：这种「函数类型 ⟶ `fun interface`」的转换只在**预期类型是 SAM** 时发生，反过来不成立。

**「用函数式接口让 Java 调用点更干净」**

> [!note] 核心考点（p202-203）
> 如果你写的代码**期望同时被 Java 和 Kotlin 调用**，使用 `fun interface` 能改善 **Java 调用点**的整洁度。原因：
> - Kotlin 的**函数类型**在 JVM 上被翻译成「**泛型参数为形参/返回类型**的对象」；
> - 对不返回值的函数，Kotlin 用 **`Unit`** 对应 Java 的 `void`（`Unit` 详见 8.1.6 节）；
> - 于是：**从 Java 调用 Kotlin 函数类型时，调用方必须显式 `return Unit.INSTANCE`**。
> 使用 `fun interface` 就免掉了这个要求。

```kotlin
fun interface StringConsumer {
    fun consume(s: String)
}

fun consumeHello(t: StringConsumer) {
    t.consume("Hello")
}

fun consumeHelloFunctional(t: (String) -> Unit) {
    t("Hello")
}
```

```java
import kotlin.Unit;

public class MyApp {
    public static void main(String[] args) {
        /* Java */
        MainKt.consumeHello(s -> System.out.println(s.toUpperCase()));
        MainKt.consumeHelloFunctional(s -> {
            System.out.println(s.toUpperCase());
            return Unit.INSTANCE;                  ❶
        });
    }
}
```

- ❶ Using Kotlin function types from Java may require you to explicitly return Unit.INSTANCE.**（从 Java 使用 Kotlin 函数类型时，可能需要显式返回 `Unit.INSTANCE`）**

> [!tip] 选型规则（原文给出的 general rule，务必背住）

| 场景 | 选择 |
|---|---|
| 你的 API 只需「接受任意满足某组参数、返回某类型的函数」 | **简单函数类型**（`(Int) -> Boolean`）就够了 |
| 需要表达**更复杂的契约/操作**，塞不进函数类型签名 | 用**函数式接口**（`fun interface`） |
| 需要被 **Java 调用**，且是「无返回值」的行为 | 用 `fun interface`（避免 `Unit.INSTANCE`） |

> [!note] 后续索引
> 函数类型在函数声明中的应用 → **10.1 节**；`typealias` 详见 → **11.3.7 节**。

### 5.4 带接收者的 lambda：`with`、`apply`、`also`（p204）

> [!abstract] 本节主线
> 本节演示标准库的 `with`、`apply`、`also` 三个函数。**即使不理解它们是怎么声明的，也能直接用**（如何自己写这类函数见 **13.2.1 节**）。而本节真正的价值是带你熟悉 Kotlin lambda 的一个**独有特性**（Java 没有）：
> **在 lambda 体内，调用「另一个对象」的方法而不需要任何额外限定符**。这类 lambda 就叫 **带接收者的 lambda**（lambdas with receivers）。

> [!note] 一句话定义
> **带接收者的 lambda** = 在 lambda 体内可以直接对某个**接收者对象（receiver）**调用成员、无需加限定符的 lambda。它的函数类型写作 `StringBuilder.() -> Unit`（对比普通 `(StringBuilder) -> Unit`）。

---

#### 5.4.1 对同一对象执行多个操作：`with`（p204）

> [!note] 核心考点：`with` 不是语言结构，是**库函数**
> 很多语言提供「对同一对象多次操作」的**专用语句**；Kotlin 也有这个能力，但它被实现为一个**名为 `with` 的库函数**，而不是特殊语言构造——这正呼应 5.1.3：「**把最后一个 lambda 移出括号**」的约定让它看起来像内建语法。

**重构前（Listing 5.16）——重复写 `result.`**：

```kotlin
// Listing 5.16 Building the alphabet
fun alphabet(): String {
    val result = StringBuilder()
    for (letter in 'A'..'Z') {
         result.append(letter)
    }
    result.append("\nNow I know the alphabet!")
    return result.toString()
}

fun main() {
    println(alphabet())
    // ABCDEFGHIJKLMNOPQRSTUVWXYZ
    // Now I know the alphabet!
}
```

> 这个例子重复写 `result` 名字还不算糟；但**如果表达式更长、或重复次数更多**，可读性就会崩——这是 `with` 的用武之地。

**改成 `with`（Listing 5.17）**：

```kotlin
// Listing 5.17 Using with to build the alphabet
fun alphabet(): String {
    val stringBuilder = StringBuilder()
    return with(stringBuilder) {                    ❶
        for (letter in 'A'..'Z') {
            this.append(letter)                     ❷
        }
        this.append("\nNow I know the alphabet!")   ❸
        this.toString()                             ❹
    }
}
```

- ❶ Specify the receiver value on which you're calling the methods.（指定要在其上调用方法的**接收者**）
- ❷ `stringBuilder` becomes your `this` ...（`stringBuilder` 变成了 `this`）
- ❸ ... so you can call methods, like `append`, on it.（于是可以直接调它的 `append` 等方法）
- ❹ Return a value from `with`.（从 `with` 返回值）

> [!note] 核心考点：`with` 的真身与返回值
> - **真身**：一个**接受两个实参的函数**——这里是 `stringBuilder`（第一个实参）+ 一个 lambda（第二个实参）。「lambda 移出括号」的约定让它**整个调用看起来像语言自带的能力**。写成 `with(stringBuilder, { ... })` 也可以，但**可读性差**。
> - **机制**：`with` 把它的**第一个实参转换成第二个实参（lambda）的接收者**，可以通过显式 `this` 访问。
> - **返回值**：**lambda 执行的结果**，也就是 **lambda 的最后一个表达式**（此处是 `this.toString()`）。

> [!info] 建议复习原书图表：第 205 页 - 图 5.8 `with` 的接收者
> 结论：在 `with` 的 lambda 内部，**第一个实参成为接收者类型 `this`**；IntelliJ IDEA / Android Studio 可以用 **inlay hint**（在左括号后面显示接收者类型）把这一点可视化。这张图要传达的核心是：**「多了个 `this`」是编译器的知识，不是运行时的包装。**

**进一步：省略显式 `this`（Listing 5.18）**

```kotlin
// Listing 5.18 You don't need to specify this explicitly inside the with lambda
fun alphabet(): String {
    val stringBuilder = StringBuilder()
    return with(stringBuilder) {                 ❶
        for (letter in 'A'..'Z') {               ❶
            append(letter)                       ❶
        }                                        ❶
        append("\nNow I know the alphabet!")     ❶
        toString()                               ❶
    }
}
```

- ❶ You can omit the explicit `this` inside the lambda.（lambda 内可以省略显式 `this`）

> [!note] 关键解析：为什么能省略
> 这和普通 `this` 一样——**可以省略 `this`，直接访问该值的成员**，不需要任何额外限定符。这正是本节开头说的「Kotlin lambda 独有的能力」。

**类比：带接收者的 lambda ⟷ 扩展函数**

> [!note] 核心考点（必背的类比句）
> 在**扩展函数**体内，`this` 指向「被扩展的那个类型的实例」，省略它可以**直接访问接收者的成员**。从某种意义上说，**扩展函数就是一种「带接收者的函数」**。于是：
>
> | 概念 | 类比对象 |
> |---|---|
> | **lambda**（普通） | 类似**普通函数**：定义一段行为 |
> | **带接收者的 lambda** | 类似**扩展函数**：定义一段「挂在某个接收者上」的行为 |

**再进一步：干掉多余的 `stringBuilder` 变量（Listing 5.19）**

```kotlin
// Listing 5.19 Using with and an expression body to build the alphabet
fun alphabet() = with(StringBuilder()) {
    for (letter in 'A'..'Z') {
        append(letter)
    }
    append("\nNow I know the alphabet!")
    toString()
}
```

> [!note] 关键解析
> 现在函数**只返回一个表达式**，于是可以改写成**表达式体（expression body）**语法（`fun f() = ...`）。直接 `new` 一个 `StringBuilder` 作实参传进去，并在 lambda 里**不用显式 `this`** 直接引用它。
> **四版演进小结**：手写循环重复 `result.` → `with` + 显式 `this` → `with` + 省略 `this` → `with` + 表达式体（一行到底）。

**「方法名冲突」——本节唯一的坑**

> [!warning] 易错点：`with` 的接收者和外层类有同名方法时怎么办
> 如果传给 `with` 的对象**和你在其中使用 `with` 的那个类**都有同名方法，可以用**显式标签的 `this`** 指定要调用哪一个：
>
> ```kotlin
> this@OuterClass.toString()
> ```
>
> 假设 `alphabet` 是 `OuterClass` 的一个方法，当你想调用**外层类**定义的 `toString`（而不是 `StringBuilder` 的那个），就用 `this@OuterClass.toString()`。这就是 Kotlin 的 **显式标签 this 表达式**（`this@Label`），在嵌套 lambda / 内部类里同样适用。

> [!note] 转折：下一节的动机
> `with` 的返回值是「lambda 执行的结果」（最后一个表达式）。但**有时你希望调用返回的是「接收者对象本身」**，而不是 lambda 的结果 —— 这就是 `apply`。

---

#### 5.4.2 初始化与配置对象：`apply` 函数（p207）

> [!note] 核心考点：`apply` vs `with`
> `apply` 的工作方式**几乎和 `with` 完全一样**，主要区别只有一条：**`apply` 永远返回「作为实参传给它的那个对象」，也就是接收者对象**。

```kotlin
// Listing 5.20 Using apply to build the alphabet
fun alphabet() = StringBuilder().apply {
    for (letter in 'A'..'Z') {
        append(letter)
    }
    append("\nNow I know the alphabet!")
}.toString()
```

> [!note] 关键解析
> `apply` 是**定义在任意类型上的扩展函数**：调用它的那个对象，变成了「作为实参传入的 lambda」的**接收者**。因为 `apply` 的执行结果是 `StringBuilder`，所以后面再 `.toString()` 把它转成 `String`。

> [!info] 建议复习原书图表：第 207-208 页 - 图 5.9 `apply` 的接收者
> 结论：和 `with` 一样，`apply` 让它被调用的那个对象成为 lambda 内的接收者类型；**但 `apply` 还会返回该对象本身**。IntelliJ / Android Studio 的 inlay hints 能可视化这一点。

**最典型用途：「创建 + 立刻初始化属性」**

> [!note] 核心考点（与 Java 的对比）
> 在 Java 里，这通常要靠一个**专门的 Builder 对象**完成；而在 Kotlin 里，你可以**对任意对象使用 `apply`**，**不需要被使用对象的那个库提供任何特殊支持**。这是 `apply` 相对 Builder 模式的根本优势。

```kotlin
// Listing 5.21 Using apply to initialize a TextView
fun createViewWithCustomAttributes(context: Context) =
    TextView(context).apply {
        text = "Sample Text"
        textSize = 20.0
        setPadding(10, 0, 0, 0)
    }
```

> [!note] 逐步拆解
> 1. 创建一个 `TextView` 实例，立刻交给 `apply`；
> 2. 在传给 `apply` 的 lambda 里，`TextView` 实例成为**接收者**，可以调它的方法、设它的属性；
> 3. lambda 执行完后，`apply` **返回那个已初始化好的实例**，它成为整个 `createViewWithCustomAttributes` 函数的结果。
> 这也让函数能用**紧凑的表达式体**写法。

**由 `with`/`apply` 推广出去的「builder 族」**

> [!note] 核心考点：`buildString` / `buildList` / `buildSet` / `buildMap`
> `with` 和 `apply` 只是「带接收者的 lambda」的**通用泛型例子**。更具体的函数也用同一套模式。它们都是**标准库函数**，接受一个**带接收者的 lambda**：

| 函数 | 接收者类型 | 作用 |
|---|---|---|
| `buildString { }` | 恒为 `StringBuilder` | 帮你创建 `StringBuilder` 并调 `toString`，专门用来「拼字符串」 |
| `buildList { }` | `MutableList` | 构造期间把集合当**可变**用，产出**只读** `List` |
| `buildSet { }` | `MutableSet` | 产出只读 `Set` |
| `buildMap { }` | `MutableMap` | 产出只读 `Map` |

```kotlin
// Listing 5.22 Using buildString to build the alphabet
fun alphabet() = buildString {
    for (letter in 'A'..'Z') {
        append(letter)
    }
    append("\nNow I know the alphabet!")
}
```

> [!tip] 为什么原文说 `buildString` 是 elegant solution
> 它把「创建 `StringBuilder` + 一系列 `append` + 最后 `toString`」这个**模板式套路**封装成一个函数：**你只需要写「要 append 什么」**，样板全部消失。这与 [[集合]]构建器的思路完全一致。

```kotlin
// Listing 5.23 Using buildList, buildSet, and buildMap to create collections
val fibonacci = buildList {
    addAll(listOf(1, 1, 2))
    add(3)
    add(index = 0, element = 3)
}

val shouldAdd = true

val fruits = buildSet {
    add("Apple")
    if (shouldAdd) {
        addAll(listOf("Apple", "Banana", "Cherry"))
    }
}

val medals = buildMap<String, Int> {
    put("Gold", 1)
    putAll(listOf("Silver" to 2, "Bronze" to 3))
}
```

> [!warning] 易错点：构造期可变 vs 结果只读
> 「允许你在构造阶段把集合当可变集合处理」不等于结果是 `MutableList`——**返回的是只读视图**（`List` / `Set` / `Map`）。另外 `buildSet` 会**去重**（`fruits` 里 `Apple` 加两次，最终只有一份），这与 `Set` 语义一致，别当成 bug。

---

#### 5.4.3 对对象执行附加动作：`also`（p209）

> [!note] 核心考点：`also` vs `apply`
> 和 `apply` 一样：`also` **接收一个接收者对象、对它执行某个动作、然后返回该接收者对象**。
> **主要区别**：在 `also` 的 lambda 内部，你**通过「参数」访问接收者对象**——可以给它起个名字，或者用默认名 **`it`**。
> 因此 `also` 适合「**把原始接收者对象本身当作参数**」的动作（而不是去操作对象的属性和函数）。

> [!tip] 读代码的直觉
> 看到代码里的 `also`，可以把它读成「**……并且还要拿这个对象做下面这些事**」（"... and also do the following with the object."）——即**附加副作用**。

> [!info] 建议复习原书图表：第 209-210 页 - 图 5.10 `also` 的参数而非接收者
> 结论：使用 `also` 时，对象**不会**成为 lambda 内的接收者类型（`this`），而是**作为实参（`it`）可用**；`also` 依然返回它被调用的那个对象。这张图与图 5.8/5.9（`with`/`apply` 是 `this`）形成直接对比，是本节最值得对照看的一张。

```kotlin
// Listing 5.24 Using also to perform additional effects
fun main() {
    val fruits = listOf("Apple", "Banana", "Cherry")
    val uppercaseFruits = mutableListOf<String>()
    val reversedLongFruits = fruits
        .map { it.uppercase() }
        .also { uppercaseFruits.addAll(it) }
        .filter { it.length > 5 }
        .also { println(it) }
        .reversed()
    // [BANANA, CHERRY]
    println(uppercaseFruits)
    // [APPLE, BANANA, CHERRY]
    println(reversedLongFruits)
    // [CHERRY, BANANA]
}
```

**链式执行过程拆解（务必能手算）**：

| 步骤 | 输入 | 操作 | 输出 |
|---|---|---|---|
| 起点 | `fruits` | — | `[Apple, Banana, Cherry]` |
| `.map { it.uppercase() }` | `[Apple, Banana, Cherry]` | 转大写 | `[APPLE, BANANA, CHERRY]` |
| `.also { uppercaseFruits.addAll(it) }` | `[APPLE, BANANA, CHERRY]` | **副作用**：全部塞进外部 `uppercaseFruits`；**原样返回** | `[APPLE, BANANA, CHERRY]` |
| `.filter { it.length > 5 }` | `[APPLE, BANANA, CHERRY]` | 长度 > 5（`APPLE` 长 5，不满足） | `[BANANA, CHERRY]` |
| `.also { println(it) }` | `[BANANA, CHERRY]` | **副作用**：打印 `[BANANA, CHERRY]`；**原样返回** | `[BANANA, CHERRY]` |
| `.reversed()` | `[BANANA, CHERRY]` | 反转 | `[CHERRY, BANANA]` |

> [!note] 关键解析：为什么这里必须用 `also` 而不是 `apply`
> `uppercaseFruits.addAll(it)` 和 `println(it)` 都是「**把整个对象当参数传走**」的动作。若用 `apply`，接收者是 `this`，你就得写 `uppercaseFruits.addAll(this)`，既啰嗦又容易和外层 `this` 混淆；用 `it` 则一眼看懂。**这正是原文给的选择标准：操作对象的属性/函数 → `apply`；把对象整体当参数 → `also`。**

**三函数终极对比表（本节收官）**：

| 函数 | 上下文对象如何访问 | 返回值 | 典型场景 | 是否扩展函数 |
|---|---|---|---|---|
| `with` | **`this`**（可省略） | **lambda 最后一个表达式** | 对同一对象做一串操作，并算出某个结果 | ❌ 顶层函数（第一个实参是接收者） |
| `apply` | **`this`**（可省略） | **接收者对象本身** | 创建后立刻配置属性（Builder 风格替代） | ✅ 任意类型上的扩展函数 |
| `also` | **`it`**（或命名参数） | **接收者对象本身** | 链式调用中间插入**附加副作用**（日志、记录、转存） | ✅ 任意类型上的扩展函数 |

> [!note] 后续锚点
> 更多「带接收者的 lambda」的有趣例子在 **13.2 节**（DSL）。带接收者的 lambda 是**构建 [[DSL]] 的利器**；那里会讲怎么用它、以及怎么自己定义「接受带接收者 lambda」的函数。

---

### 本章小结 Summary（p210-211）

> [!note] 全章核心结论（原文 Summary，逐条对应各小节）
> 1. lambda 让你把**代码块当作实参**传给函数，从而轻松抽取公共代码结构 —— 5.1.1
> 2. Kotlin 允许把 lambda 放到**括号外面**，让代码干净简洁 —— 5.1.3
> 3. 若 lambda **只接受一个参数**，可以用隐式名 **`it`** 引用它，省去命名的麻烦 —— 5.1.3
> 4. lambda 可以**捕获外部变量**：可以访问并**修改**包含该调用的函数的变量 —— 5.1.4
> 5. 可以用 **`::` 前缀**创建对**方法、构造器、属性**的引用，代替 lambda 作为简写传参 —— 5.1.5
> 6. 实现**单抽象方法接口（SAM 接口）**时，可以**直接传 lambda**，而不必显式创建实现该接口的对象 —— 5.2
> 7. **带接收者的 lambda** 允许你直接调用某个**特殊接收者对象**的方法；因为它的 body 在与周围代码**不同的上下文**中执行，能帮助更好地组织代码 —— 5.4
> 8. `with` 让你**不必重复写对象引用**就能在同一对象上调用多个方法；`apply` 让你用 **builder 风格 API** 构造并初始化任意对象；`also` 让你对对象**执行附加动作** —— 5.4.1 / 5.4.2 / 5.4.3

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. lambda 的本质定义是什么？它给标准库设计带来了什么能力？
> 2. 函数式编程的三个标志是什么？「同样的输入必得同样的输出，且不修改外部状态」叫什么？
> 3. Listing 5.1 与 Listing 5.2 语义相同，为什么后者更好？这里依赖什么机制才能把 lambda 当成接口实现？
> 4. `maxByOrNull` 接受几个参数？返回类型为什么是可空的？`maxBy` 与 `maxByOrNull` 的区别？
> 5. 手写 `for` 循环求最值时最容易犯的错是什么？高阶函数相对用哪三点胜出？
> 6. 什么时候可以把 lambda 换成成员引用？（一句话规则）
> 7. lambda 语法三要素是什么？把最啰嗦的 `people.maxByOrNull({ p: Person -> p.age })` 到 `people.maxByOrNull { it.age }` 的每一步写出来，共几步？
> 8. 「lambda 是最后一个实参」「lambda 是唯一实参」「要传两个及以上 lambda」三种情况分别推荐怎么写？
> 9. Listing 5.6（具名实参 `transform =`）与 Listing 5.7（移出括号）各自的取舍是什么？
> 10. IntelliJ 里两种写法怎么互相转换？快捷键是什么（Windows / macOS）？
> 11. `{ println(42) }()` 为什么不推荐？应该用什么替代？为什么那个替代品没有运行时开销？
> 12. 多语句 lambda 的返回值怎么确定？能不能写 `return`？为什么经常写 `return` 编译不过？
> 13. 什么情况下 lambda 参数类型**必须**显式写出来？`it` 的生成条件是什么？
> 14. 嵌套 lambda 滥用 `it` 会怎样？编译器给出什么警告？
> 15. Kotlin 与 Java 在「lambda 捕获变量」上的关键差别是什么？
> 16. 捕获 `val` 与捕获 `var` 在实现上各自怎么处理？`Ref<T>` 包装器是怎么绕过 final 限制的？
> 17. `tryToCountButtonClicks` 为什么永远返回 0？正确做法是什么？
> 18. 成员引用能不能加括号？顶层函数、构造器、扩展函数分别怎么写引用？
> 19. `Person::age` 与 `seb::age` 的函数类型分别是什么？各自的等价 lambda 是什么？
> 20. 绑定 callable 引用长期保存会有什么隐患？
> 1. 「函数式接口」和「SAM 接口」是什么关系？Java API 里常见的例子有哪些？
> 2. 图 5.7 说明了什么映射规则？`OnClickListener.onClick(View v)` 对应的 lambda 参数长什么样？
> 3. 把 lambda 传给期望 SAM 的 Java 方法时，编译器到底生成了什么？lambda 充当什么？
> 4. 「显式 `object : Runnable`」「无捕获的 lambda」「有捕获的 lambda」三种情况，各自每次调用是否新建实例？
> 5. 上面这套「匿名类/实例」讨论**不适用于**什么情况？为什么 Kotlin 标准库的 `filter/map` 没有这类开销？
> 6. 什么叫 SAM 构造器？它的名字、参数、返回值分别是什么？
> 7. 必须显式使用 SAM 构造器的三个场景是什么？各自写出一小段代码。
> 8. 为什么「需要在处理事件时把自己注销」的监听器不能用 lambda？`this` 在两种写法里分别指向什么？
> 9. `fun interface` 允许几个抽象方法？允许非抽象方法吗？举例说明非抽象方法的作用。
> 10. 「动态实例化」是什么意思？直接传 lambda 和传 `(Int) -> Boolean` 变量都能工作吗？
> 11. 从 Java 调用 Kotlin 的 `(String) -> Unit` 参数时要多写什么？换成 `fun interface` 为什么就不需要了？
> 12. 什么时候用[[函数类型]]，什么时候用 `fun interface`？（原文的 general rule）
> 13. `with` 是语言结构还是库函数？它的两个实参分别是什么？返回值是什么？
> 14. 从 Listing 5.16 到 Listing 5.19，`alphabet()` 经过了哪四步演进？
> 15. 方法名冲突时怎么指定调用外层类的同名方法？写出语法。
> 16. `with` 与 `apply` 唯一的区别是什么？
> 17. `apply` 相比 Java 的 Builder 模式有什么优势？用 Listing 5.21 举例说明。
> 18. `buildString` / `buildList` / `buildSet` / `buildMap` 的接收者分别是什么类型？产物是只读还是可变？
> 19. `also` 与 `apply` 在「访问上下文对象」上有什么区别？各自的典型场景？
> 20. 手算 Listing 5.24 每一步的中间结果（尤其注意 `APPLE` 为什么被过滤掉、最终打印的三行分别是什么）。
> 21. 原文说「带接收者的 lambda」适合构建什么？相关章节是哪一节？

## 相关笔记

- [[Kotlin]]
- [[Lambda 表达式]]
- [[成员引用]]
- [[函数类型]]
- [[SAM 转换]]
- [[函数式接口]]
- [[第6章 集合与序列]]
- [[作用域函数]]
- [[内联函数]]
- [[闭包捕获]]
- [[类型推断]]
- [[匿名对象]]
- [[一等函数]]
- [[集合]]
- [[带接收者的 lambda]]
- [[Java 互操作]]
- [[Unit 类型]]
- [[DSL]]
