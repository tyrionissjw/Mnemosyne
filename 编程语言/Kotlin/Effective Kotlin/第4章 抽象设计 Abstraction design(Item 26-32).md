---
title: "第4章 抽象设计 Abstraction design（Item 26-32）"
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
pages: "184-239"
status: 精读完成
rating: 核心必复习
source_chars: 70235
---

# 第4章 抽象设计 Abstraction design（Item 26-32）

> [!info] 单章全览（p184-239）
> 本篇已把原先的上/下半篇合并为一篇：**前半篇 p184-211**，**后半篇 p212-239**。原有小节、代码块、Callout、页码标注与图表索引全部保留。


> [!abstract] 本章主线（p184）
> **抽象（abstraction）是编程世界里最重要的概念之一**：
> - 在 [[OOP]]（面向对象编程）中，它与**封装（encapsulation）、继承（inheritance）**并列为**三大核心概念**之一；
> - 在函数式编程社区，常有人说「**我们在编程中做的一切，就是抽象与组合（abstraction and composition）**」（脚注 35：Bartosz Milewski《Category Theory for Programmers》）。
>
> 作者采用 Wikipedia 的定义：
> **Abstraction is a process or result of generalization, removal of properties, or distancing of ideas from objects.**
> （抽象是**泛化**、**移除属性**、或**使概念远离具体对象**的过程或结果。）
>
> 换言之：**抽象是一种用来隐藏复杂性的简化形式**。编程中最基础的例子是 **interface** —— 它是类的抽象，因为**只表达了类的一部分特征**（具体说，一组方法与属性）。
>
> **一句话记忆**：抽象必然要**决定隐藏什么、暴露什么** —— 这是抽象不可分割的特性；**不存在唯一的抽象**，同一个实例可以有多种抽象（多个 interface、多个父类）。

> [!tip] 复习路线建议
> - 本章**偏高层、规则较抽象**；第 5 章（Object creation）与第 6 章（Class design）会**建立在本章之上**，深入到类的实现与使用。
> - 先记住**「汽车隐喻」**（见下），本章后面会反复引用它。
> - 本章三条主线：① 抽象**隐藏复杂性**（第 3 章已讲）；② 抽象**组织代码**（Item 26）；③ 抽象**给创造者变更的自由**（Item 27 起）。

---

## 本篇结构概览

| 部分 | 主题 | 起始页 | 核心问题 |
|---|---|---|---|
| 章首 | What is abstraction / Car metaphor | p184 | 抽象是什么？为什么需要它？ |
| Item 26 | Each function should be written in terms of a single level of abstraction | p189 | 函数为什么要**只在一个抽象层次**上说话？ |
| Item 27 | Use abstraction to protect code against changes | p193 | 抽象怎么帮我们抵御变更？ |

> [!info] 语料说明
> 前半篇（p184-211）内**实有的 Item 为 Item 26 与 Item 27**；Item 28-32 位于后续页（本篇不涉及）。

---

## 第4章开篇：Abstraction in programming（p184-188）

### 抽象无处不在（p185）

> [!note] 核心考点
> 我们常常忘了**自己做的一切有多抽象**：
> - 敲下一个数字时，容易忘了它实际由 **0 和 1** 表示；
> - 敲下一个 `String` 时，容易忘了它是个复杂对象 —— **每个字符由某个既定字符集（如 UTF-8）表示**。

### 定义函数本身就是抽象（p186）

> [!note] 定义
> 设计抽象**不只是**拆分模块或库。**每当你定义一个函数，你就把它的实现藏在了这个函数签名之后 —— 这就是抽象！**

**思想实验：如果 `maxOf` 不能定义**

```kotlin
fun maxOf(a: Int, b: Int) = if (a > b) a else b
```

不定义它当然也能活 —— 每次都写完整表达式：

```kotlin
val biggest = if (x > y) x else y

val height =
    if (minHeight > calculatedHeight) minHeight
    else calculatedHeight
```

> [!warning] 但这会带来严重劣势（p186）
> 这会**迫使我们永远只能在「语言碰巧提供的原子操作」（此处是 comparison）这一层上工作**，而不是在**更高层的操作**上工作。
> 后果：**程序能算出哪个数更大，但语言丧失了表达「取较大者」这个概念的能力。**

**这个问题一点也不抽象 —— Java 8 之前的例子（p186-187）**

```java
// Java
List<String> names = new ArrayList<>();
for (User user : users) {
    names.add(user.getName());
}
```

Kotlin 从一开始就能用一个简单函数表达：

```kotlin
val names = users.map { it.name }
```

> [!note] 还有一个至今无法表达的例子
> **惰性属性初始化（lazy property initialization）模式在 Java 里仍无法表达**；Kotlin 用属性委托解决：

```kotlin
val connection by lazy { makeConnection() }
```

> [!warning] 认识论上的提醒（p187）
> **谁知道还有多少我们不知道如何抽取、如何直接表达的概念。**
> **一门强大语言应有的特性之一，就是能通过「给常见模式命名」来构建抽象**（脚注 36：Abelson & Sussman《Structure and Interpretation of Computer Programs》）。
> 最朴素的形式就是我们抽取**函数、委托、类**等 —— 之后我们就能**直接在这些抽象上工作**。

### 汽车隐喻 Car metaphor（p187-188）

> [!note] 隐喻内容
> 开车时引擎、发电机、悬挂等部件协同工作。如果**要求驾驶员实时理解并跟踪每一个部件**，开车会有多难？幸好不需要 ——
> 作为驾驶员，我们只需要知道**汽车的接口（car interface）**：**方向盘、换挡杆、踏板**。
> **引擎盖下面的一切都可以变**：技师可以把汽油改成天然气、再改成柴油，**而我们甚至不会察觉**。汽车引入越来越多电子元件和专用系统的同时，**接口大体保持不变**。这些改动会影响车的性能，但**我们照样能开**。

| 汽车部件 | 它抽象了什么 |
|---|---|
| 方向盘 | 左右方向改变 |
| 换挡杆 | 前后方向改变 |
| 油门踏板 | 加速 |
| 刹车 | 减速 |

> [!note] 结论（p188）
> 汽车有**定义良好的接口**，尽管内部极其复杂，使用却很简单。用户**不需要知道任何汽车构造**，只需知道怎么开。
> 同理，**造车者或车迷可以改车里的一切，只要「驾驶方式不变」就没问题**。
> **请记住这个隐喻，本章会反复引用它。**

**编程中我们使用抽象的三个目的（p188）**

| # | 目的 | 本章安排 |
|---|---|---|
| 1 | **隐藏复杂性（Hide complexity）** | 第 3 章 Reusability 已讲（抽取函数/类/委托以复用通用逻辑或通用算法） |
| 2 | **组织代码（Organize our code）** | **Item 26** |
| 3 | **给创造者变更的自由（Give creators the freedom to change）** | **Item 27** 起 |

> [!tip] 章节定位（p188）
> 本章相当**高层**，规则也**更抽象**；紧接着的**第 5 章 Object creation** 与**第 6 章 Class design** 会讲更具体的 OOP 设计，深入类的实现与使用，**但两者都建立在本章之上**。

---

### Item 26: Each function should be written in terms of a single level of abstraction（p189）

> [!abstract] 本节主线
> 计算机极其复杂，我们能与之协作，靠的是**把复杂性切分到不同层次（layers）的不同元素里**。
> **规则（Single Level of Abstraction principle）**：**每个函数都应当只用「单一抽象层次」的术语来写。**

#### 26.1 为什么：计算机科学的分层（p189-190）

从程序员视角的**自下而上**金字塔：

| 层次 | 说明 |
|---|---|
| **硬件（hardware）** | 最低抽象层 |
| **处理器控制指令** | 为可读性用一种与该指令**一对一翻译**的简单语言表达 → 这就是 **Assembly（汇编）** |
| **编译器** | 把一种语言翻译成另一种（通常是更底层的）语言的程序；**最早的编译器用汇编写成**，把文本代码翻译成汇编指令 → 由此产生**第一批高级语言** |
| **C、C++ 等高级语言** | 用高级语言再写更好的语言的编译器，层层上升 |
| **抽象机 / 解释型语言** | 后来发明的概念；**Java、JavaScript 很难在这个金字塔上定位**，但「抽象层」这个观念保留了下来 |

> [!note] 分层的好处（p189-190）
> - 在某一层上工作时，**可以依赖下层按预期工作，无需理解其全部细节** —— 我们**不懂汇编、不懂 [[JVM]] 字节码也能编程**，非常方便。
> - 反过来，**汇编或 JVM 字节码需要变化时，也不必担心应用**，只要创造者调整上层（原生语言或 Java 被编译到的目标）即可。
> - **程序员只在单一层次上操作**，常常是为上层构建。这是开发者需要知道的全部，非常便利。

#### 26.2 Level of abstraction 的含义（p190）

> [!note] 定义
> 计算机科学里**层层叠层**，于是大家开始区分「**多高层（how high-level）**」：
> - **越高层 → 离物理越远**；编程里说，**越高层 → 离处理器越远**；
> - **越高层 → 需要操心的细节越少**；
> - **代价**：你用**简单性换来了控制力的缺失**。

| 语言 | 内存管理 |
|---|---|
| C | **内存管理是你工作的重要部分** |
| Java | **Garbage Collector（[[垃圾回收]]）自动处理**，但**优化内存使用变得困难得多** |

#### 26.3 Single Level of Abstraction 原则（p190-191）

正如计算机科学的问题被抽到独立层次，**我们也能在代码里创建抽象，而最基本的工具就是函数**。同理，**我们倾向于一次只在单一抽象层次上操作** —— 这就是该原则的由来。

#### 26.4 反例：一个几百行的 makeCoffee（p191）

要做一台「一个按钮出咖啡」的咖啡机，用单个 `makeCoffee` 函数把全部逻辑塞进去：

```kotlin
// 反例
class CoffeeMachine {

    fun makeCoffee() {
        // Declarations of hundreds of variables
        // Complex logic to coordinate everything
        // with many low-level optimizations
    }
}
```

> [!warning] 为什么不可接受（p191）
> 这种函数**可能有几百行**（作者：「相信我，我见过，尤其在老程序里」），**绝对不可读**：
> 1. **很难理解函数的总体行为** —— 读的时候注意力被细节不断打断；
> 2. **很难找到任何东西** —— 若被要求做个小改动（比如**改水温**），你大概得**先理解整个函数**，荒谬地困难。
>
> **我们的记忆是有限的，不该让程序员把时间浪费在不必要的细节上。**

#### 26.5 正例：把高层步骤抽成独立函数（p192）

```kotlin
class CoffeeMachine {

    fun makeCoffee() {
        boilWater()
        brewCoffee()
        pourCoffee()
        pourMilk()
    }

    private fun boilWater() {
        // ...
    }

    private fun brewCoffee() {
        // ...
    }

    private fun pourCoffee() {
        // ...
    }

    private fun pourMilk() {
        // ...
    }
}
```

> [!note] 收益（p192）
> - 现在**一眼就能看清这个函数的总体流程**；
> - 这些 private 函数**就像书里的章节** → 要改哪里，**直接跳到它的实现**；
> - 我们**抽出了更高层的过程**，极大简化了对原过程的理解；若有人想看更底层，跳进去读即可。
> - **通过抽取非常简单的抽象，我们提升了可读性。**

> [!note] 递归式的通则（p192-193）
> 按这条规则，**这些新函数本身也应该同样简单**。
> 通则：**函数应当小、且职责最少**（脚注 37）；**若其中一个较复杂，就应抽取中间层抽象**（脚注 38）。
> 结果：**得到许多小而可读的函数，各自定位于单一抽象层次**。在每个层次上，我们操作的是抽象术语（方法与类）；想澄清就跳进定义（**IntelliJ / Android Studio 里按住 Ctrl（Mac 上 Command）点击函数名即可跳转**）。
> **抽取这些函数我们什么也没损失，却让代码更易读。**

> [!note] 额外红利（p193）
> 这样抽出来的函数**更容易复用和测试**。

#### 26.6 复用与测试的收益：makeEspressoCoffee（p193）

现在需要一个单独的函数做**意式浓缩**（差别是**不加奶**）。步骤已抽出 → 轻松复用：

```kotlin
fun makeEspressoCoffee() {
    boilWater()
    brewCoffee()
    pourCoffee()
}
```

也可以**单独对 `boilWater`、`brewCoffee` 这类小函数做单元测试**，而不是去测 `makeCoffee`、`makeEspressoCoffee` 这种更复杂的函数。

#### 26.7 架构中的抽象层（p193-194）

> [!note] 层次概念同样适用于比函数更高的层次
> 我们分离抽象，以**隐藏子系统的细节，实现关注点分离（separation of concerns），从而促进互操作性（interoperability）与平台独立性**。
> 这意味着**用问题领域（problem-domain）的术语来定义更高的层次**（脚注 39：Steve McConnell《Code Complete》2nd Edition, Section 34.6）。

**模块化系统中的层次定位（p194）**

| 模块类型 | 层次 | 例子 |
|---|---|---|
| **输入/输出** | **低层模块** | 前端的 **views**、后端的 **HTTP request handlers** |
| **用例与业务逻辑** | **高层** | use cases、business logic（脚注 40：Robert C. Martin《Clean Architecture》） |

> [!note] 分层良好 = stratified（p194）
> 层次分离良好的项目称为 **stratified**。在**分层良好的项目里，你可以在任意单一层次上观察系统，并得到一致的视图**（脚注 41：《Code Complete》Section 5.2）。**程序通常都希望做到分层（stratification）。**

#### 26.8 Summary（p195）

> [!note] 本节总结（原文要点重排）
> - 建立**独立的抽象层**是编程中的常用观念：帮我们**组织知识**、**隐藏子系统细节**、**分离关注点**、**促进互操作与平台独立**。
> - 分离抽象的手段多样：**函数、类、模块**。
> - **不要让任何一层太大** —— 更小的、只操作单一层次的抽象更容易理解。
> - **抽象层次的一般判据**：**越接近具体动作、处理器或输入/输出，层次越低**。
> - 在**较低抽象层**，我们为更高的一层或几层**定义一套术语语言（API）**。

---

### Item 27: Use abstraction to protect code against changes（p196）

> [!abstract] 本节主线
> 开篇引语（Edward V Berard，《Essays on object-oriented software engineering》p.46）：
> **"Walking on water and developing software from a specification are easy if both are frozen."**
> （**在水上行走**和**照着规格说明书开发软件**，只要**两者都冻住**，就都很容易。）
>
> **规则**：把真实代码藏在**函数或类**这类抽象之后，**不仅保护了使用者免于面对细节，也给了我们自己日后修改这段代码的自由** —— 常常**用户甚至不会察觉**。
> 例：把排序算法抽成函数后，你**可以后续优化它的性能，而不改变它的使用方式**。
> 回到**汽车隐喻**：厂商与技师可以改变引擎盖下的一切，**只要操作方式不变，用户就不会察觉** —— 这让厂商有自由去造更环保的车、或加更多传感器让车更安全。
>
> 本 Item 会看**三种实际案例**（constant → function → class，最后还有 interface/更高层），最后讨论**抽象数量的平衡**。从最简单的抽象开始：**常量值**。

#### 27.1 Constant 常量（p196-197）

> [!note] 为什么字面常量有问题
> **字面常量值（literal constant values）很少能自我解释**，而且**在代码中重复出现时尤其麻烦**。把值移入常量属性**不仅赋予了它有意义的名字**，还**帮我们更好地管理「何时该改它」**。

**反例（p197）**

```kotlin
fun isPasswordValid(text: String): Boolean {
    if(text.length < 7) return false
    //...
}
```

**正例**

```kotlin
const val MIN_PASSWORD_LENGTH = 7

fun isPasswordValid(text: String): Boolean {
    if(text.length < MIN_PASSWORD_LENGTH) return false
    //...
}
```

> [!note] 收益
> - 改最小密码长度更容易：**不必理解校验逻辑，只改这个常量**。
> - 因此**被多次使用的值尤其该抽出来**，例如**可同时连接数据库的最大线程数**：

```kotlin
val MAX_THREADS = 10
```

> **想象一下：如果这个数字散落在整个项目里，改起来会有多难。**

**抽取常量的两个结果（p197）**：① **命名它**；② **便于日后改值**。
作者预告：**其他种类的抽象也会看到类似的结果。**

#### 27.2 Function 函数（p198）

场景：应用里**经常需要给用户显示 toast 消息**，程序化写法是：

```kotlin
Toast.makeText(this, message, Toast.LENGTH_LONG).show()
```

**正例：抽成扩展函数（p199）**

```kotlin
fun Context.toast(
    message: String,
    duration: Int = Toast.LENGTH_LONG
) {
    Toast.makeText(this, message, duration).show()
}

// Usage
context.toast(message)

// Usage in Activity or subclasses of Context
toast(message)
```

> [!note] 收益与边界
> 这个改动**抽出了一个通用算法**，不必每次都记住 toast 怎么显示；**若「显示 toast 的方式」整体发生变化**（虽然可能性不大），也能帮上忙。
> **但有些变化我们并没有准备好 ——** 见下。

#### 27.3 反例：从 toast 换成 snackbar（p199-200）

假如必须把消息显示方式**从 toast 改成 snackbar**。简单回答：既然功能已抽出，**改函数内部实现并重命名**即可：

```kotlin
fun Context.snackbar(
    message: String,
    length: Int = Toast.LENGTH_LONG
) {
    //...
}
```

> [!warning] 这个方案远非完美（p200，两条硬伤）
> 1. **重命名可能是危险的，即使它只在内部使用**（脚注 42：当函数是**外部 API** 的一部分时，我们**无法轻易调整调用**，所以**至少在一段时间内会被旧名字卡住** —— 见 **Item 28: Specify API stability**）。**尤其当其他模块依赖这个函数时**。
> 2. **参数无法如此轻松地自动改变** → 我们**仍然被 toast 的 API 绑住**来声明消息时长。这非常麻烦：**显示 snackbar 时不该依赖 `Toast` 的字段**；而把所有调用点改成用 `Snackbar` 的 enum 也很麻烦。

```kotlin
fun Context.snackbar(
    message: String,
    duration: Int = Snackbar.LENGTH_LONG
) {
    //...
}
```

#### 27.4 正例：退到更抽象的一层 showMessage（p201）

> [!note] 关键洞察
> 当我们**知道「消息显示方式可能会变」**，就该意识到：真正重要的**不是消息怎么显示**，而是**「我们想向用户显示一条消息」这个事实**。
> 我们需要一个**更抽象的显示消息的方法** —— 把 toast 显示藏在更高层的 `showMessage` 之后，**让它独立于 toast 这个概念**。

```kotlin
fun Context.showMessage(
    message: String,
    duration: MessageLength = MessageLength.LONG
) {
    val toastDuration = when(duration) {
        SHORT -> Toast.LENGTH_SHORT
        LONG -> Toast.LENGTH_LONG
    }
    Toast.makeText(this, message, toastDuration).show()
}

enum class MessageLength { SHORT, LONG }
```

> [!note] 最大的改动是名字 —— 而名字极其重要（p201）
> 有些开发者会轻视这个改动，说「名字只是个标签，无所谓」。
> **这个视角从编译器角度成立，从开发者角度不成立**：
> **一个函数代表一个抽象，而这个函数的签名告诉我们它是什么抽象。有意义的名字非常重要。**

#### 27.5 Class 类（p202）

> [!note] 函数的局限 → 类的价值
> 函数是非常简单的抽象，但**也非常有限**：
> - **函数不持有状态（state）**；
> - **函数签名的变化往往会影响所有调用点**。
>
> **把实现抽象掉的更强力方式是使用类。**

```kotlin
class MessageDisplay(val context: Context) {

    fun show(
        message: String,
        duration: MessageLength = MessageLength.LONG
    ) {
        val toastDuration = when(duration) {
            SHORT -> Toast.LENGTH_SHORT
            LONG -> Toast.LENGTH_LONG
        }
        Toast.makeText(context, message, toastDuration)
            .show()
    }
}

enum class MessageLength { SHORT, LONG }

// Usage
val messageDisplay = MessageDisplay(context)
messageDisplay.show("Message")
```

#### 27.6 类为什么更强（p202-203）

> [!note] 关键原因
> **类可以持有状态（hold a state），并暴露许多函数（类的成员函数称为方法）**。
> 此例中 **`context` 处于类的状态里，并通过构造器注入**。使用**依赖注入框架**可以把类的创建委托出去：

```kotlin
@Inject lateinit var messageDisplay: MessageDisplay
```

**类的三个衍生好处（p203）**

| 好处 | 说明 / 代码 |
|---|---|
| **可 mock** | 可以 mock 这个类来测试依赖它的其他类：`val messageDisplay: MessageDisplay = mockk()` |
| **可加更多配置方法** | 例如 `messageDisplay.setChristmasMode(true)` |
| **更多自由** | 见下 |

> [!warning] 类仍有局限（p203）
> - 当类是 **final** 时，**我们明确知道该类型下的确切实现**；
> - **open** 类自由多一点（可以用子类替代），但**这个抽象依然与该类型强绑定**。
> → **要获得更多自由，就该更抽象一步：把类藏在 interface 之后。**

#### 27.7 Interface 接口（p203-204）

> [!note] 观察标准库：几乎一切都是接口
> - `listOf` 返回 **`List`，而 `List` 是接口**（其他工厂方法同理，见 **Item 33: Consider factory methods instead of constructors**）；
> - **集合处理函数是 `Iterable` / `Collection` 上的扩展函数**，返回 `List`、`Map` 等 —— **全是接口**；
> - **[[委托属性]]藏在 `ReadOnlyProperty` / `ReadWriteProperty` 这两个接口之后**，实际类**常常是 private 的**；`lazy` 函数也把返回类型声明为接口 **`Lazy`**。

> [!note] 库作者为什么这么做（p204）
> 库作者**限制内部类的可见性、只通过接口暴露**，是有充分理由的：这样他们**确信用户不会直接使用这些类**，于是**只要接口保持不变，就能无忧地修改实现**。
> **这正是本 Item 的核心思想 —— 把对象藏在接口之后，就抽象掉了任何具体实现，并强制使用者只依赖这个抽象。如此我们降低了耦合（reduce coupling）。**

> [!info] Kotlin 里还有一个额外理由（p204）
> **Kotlin 是多平台语言**：同一个 `listOf` 在 **Kotlin/JVM、Kotlin/JS、Kotlin/Native** 上返回**不同的 list 实现**。这是一种**优化** —— Kotlin 通常使用**平台原生的集合**。这没问题，因为**它们都遵守 `List` 接口**。

**正例：把 MessageDisplay 做成接口（p204-205）**

```kotlin
interface MessageDisplay {
    fun show(
        message: String,
        duration: MessageLength = LONG
    )
}

class ToastDisplay(val context: Context): MessageDisplay {

    override fun show(
        message: String,
        duration: MessageLength
    ) {
        val toastDuration = when(duration) {
            SHORT -> Toast.LENGTH_SHORT
            LONG -> Toast.LENGTH_LONG
        }
        Toast.makeText(context, message, toastDuration)
            .show()
    }
}

enum class MessageLength { SHORT, LONG }
```

**接口带来的自由（p205）**

| 收益 | 说明 |
|---|---|
| 运行时替换实现 | 可以注入「**平板上用 toast、手机上用 snackbar**」的类 |
| 跨平台共享 | `MessageDisplay` 可以放在 **Android / iOS / Web 共享的 common module** 里，各平台给不同实现（iOS/Web 上可以是 **alert**） |
| 测试更简单 | **伪造（fake）一个接口比 mock 一个类简单，而且不需要任何 mock 库**：`val messageDisplay: MessageDisplay = TestMessageDisplay()` |
| 声明与用法解耦 | 于是**改实际类（如 `ToastDisplay`）的自由更大** |

> [!warning] 代价（p205）
> 反过来，**若想改「它被使用的方式」，就必须改 `MessageDisplay` 接口，以及所有实现它的类。**

#### 27.8 Next ID 例子：逐步加抽象（p205-207）

**起点（反例，p206）**

```kotlin
var nextId: Int = 0

// Usage

val newId = nextId++
```

> [!warning] 看到这种用法散布在代码里就该警觉（p206）
> 这个方案**远非完美**：
> 1. **每次冷启动程序都从 0 开始**；
> 2. **不是线程安全的（not thread-safe）**。

**中间形态：抽成函数（p206）**

```kotlin
private var nextId: Int = 0
fun getNextId(): Int = nextId++

// Usage
val newId = getNextId()
```

> [!note] 它保护的范围有限
> 这个方案**只保护我们免受「ID 生成方式变化」的影响**，仍有许多变化我们暴露在外。
> **最大的一个是「ID 类型的变化」** —— 某天需要把 ID 存成 `String` 怎么办？
> 而且，别人看到 ID 是 `Int`，**就可能使用依赖该类型的操作**（例如**用比较来判断哪个 ID 更老**）。**这类假设可能导致严重问题。**

**更强形态：抽成类（p207）**

```kotlin
data class Id(private val id: Int)

private var nextId: Int = 0
fun getNextId(): Id = Id(nextId++)
```

> [!note] 反复出现的权衡（p207）
> 再一次印证：**抽象越多，自由越多，但定义与使用也更难写、更难懂。**

#### 27.9 Abstractions give freedom：抽象手段清单（p207）

| # | 手段 | 获得的自由 |
|---|---|---|
| 1 | **抽取常量** | 命名 + 便于改值 |
| 2 | **把行为包成函数** | 隐藏实现、可优化、免于重复记忆用法 |
| 3 | **把函数包成类** | 持有状态、多方法、可注入、可 mock |
| 4 | **把类藏在接口之后** | 解耦、可替换实现、跨平台、易伪造 |
| 5 | **把通用对象包成专用对象（specialistic）** | 如 `data class Id` 隐藏底层类型 |

**还有更多工具（p207）**：使用**泛型类型参数**、抽取**内部类**、**限制创建方式**（例如强制通过**工厂方法**创建对象，脚注 43：详见 Chapter 4: Objects creation）。

> [!info] 原文笔误标注
> 脚注 43 写的是 "More about it in **Chapter 4: Objects creation**"，而正文 p188 说的是 **Chapter 5: Object creation**。此处**原书章节号不一致**，按原文保留，不替它圆过去。

#### 27.10 Problems with abstraction 抽象的代价（p208-210）

> [!warning] 代价一：学习成本
> **每加一个抽象，就要求代码的读者去学习（或已经熟悉）这个特定的概念。** 定义另一个抽象 = 项目里**又多了一件需要被理解的东西**。
> 当然，**限制抽象可见性**（**Item 30: Minimize elements visibility**）或**只用于具体任务的抽象**，问题会小一些。
> **这就是大型项目里模块化如此重要的原因。** 必须认识到**定义抽象是有成本的，不该默认把一切都抽象化**。

> [!warning] 代价二：无限抽象的荒谬 —— FizzBuzz Enterprise Edition（p208-209）
> 我们可以**无限地抽取抽象，但很快弊大于利**。这一点被 **FizzBuzz Enterprise Edition** 项目**戏仿**（github.com/EnterpriseQualityCoding/FizzBuzzEnterpriseEdition）：
> 即便只是 **Fizz Buzz** 这么简单的问题（脚注 45：1 到 100，被 3 整除打印 Fizz、被 5 整除打印 Buzz、被 15 整除打印 FizzBuzz、否则打印数字本身），也能抽出**荒谬数量**的抽象，让它**极难使用和理解**。
> **在本书写作时，该项目有 61 个类和 26 个接口** —— 而这个问题通常**不到 10 行代码**就能解决。
> 当然，在任何层次上做改动都很轻松；但反过来，**理解这段代码在做什么、怎么做到的，却极其困难**。

> [!info] 建议复习原书图表：第 209 页 - FizzBuzz Enterprise Edition 类结构图
> 语料中无该图（仅存图注文字）。核心结论：**该项目自嘲是「按企业级软件的高质量标准构建 FizzBuzz 的示例」** —— 它用夸张的类结构证明**过度抽象会让「改起来容易、懂起来极难」**。

> [!warning] 代价三：抽象会「藏住后果」（p209-210）
> 抽象能藏很多东西。**一方面**，要考虑的东西变少，开发更容易；**另一方面**，用太多抽象后，**理解自己行为的后果更难**：
> - 有人用着 `showMessage`，**以为它还在显示 toast**，结果它显示了 **snackbar** —— 会感到惊讶；
> - 有人看到一个**意料之外的 toast**，会去搜 `Toast.makeText`，**却找不到**，因为它是通过 `showMessage` 显示的。
>
> **抽象太多会让代码更难理解，也会在我们不确定后果时让我们焦虑。**

> [!tip] 缓解办法（p210）
> **理解抽象，例子非常有帮助**。**单元测试**或**文档中展示该元素如何被使用的示例**，能让抽象变得更真实。
> 出于同样原因，作者在这本书里**为大多数观点都配了具体示例** —— **抽象的描述很难理解，也很容易被误解。**

#### 27.11 Where is the balance? 平衡点在哪（p210-211）

> [!note] 经验法则（rule of thumb，p210）
> **每一层复杂性都给我们更多自由、并把代码组织得更好，但也让「项目里到底发生了什么」更难理解。两个极端都糟糕；最佳解总在中间某处**，具体位置取决于：
> **团队规模（team size）、团队经验（team experience）、项目规模（project size）、功能集（feature set）、领域知识（domain knowledge）**。
> **我们在每个项目里都在不断寻找平衡；找到恰当的平衡近乎一门艺术**，需要**数百甚至数千小时**做架构与编码所获得的直觉。

**作者的几条具体建议（p210-211）**

| 情境 | 倾向 |
|---|---|
| **更大的项目 + 更多开发者** | 事后改对象的创建与使用**难得多** → **偏好更抽象的方案**；**模块或各部分之间的分离尤其有用** |
| **使用依赖注入框架** | 我们**不那么在意「创建有多难」**，因为创建大概**只需定义一次** |
| **需要测试或做不同应用变体** | 可能会**迫使**我们使用某些抽象 |
| **项目小且处于试验阶段** | 可以**享受直接改动的自由**，不必应付抽象；**但当它变严肃时，尽快改过来** |

> [!note] 还要持续思考的（p211）
> **什么可能变、每种变化的发生概率是多少。**
> 例：**toast 显示的 API 会变 —— 概率极小**；但**我们需要改变「显示消息的方式」—— 概率相当可观**。
> 需要 mock 这套机制吗？某天需要更通用的机制吗？需要**平台无关**的机制吗？
> **这些概率都不是 0，那它们到底有多大？** —— **观察事物如何随岁月变化，会让我们有越来越好的直觉。**

#### 27.12 Summary（p211）

> [!note] 本节总结
> - 抽象**不只是**用来消除冗余、组织代码的 —— **当我们需要改代码时，它们同样帮得上忙**。
> - 但**使用抽象更难**：它们是需要我们去学习和理解的东西；使用抽象结构时，**理解后果也更难**。
> - 我们必须同时理解**使用抽象的重要性与风险**，并在**每个项目里寻找平衡** —— **抽象太多或太少都不理想**。

---

---


> [!abstract] 全章主线
> 本篇承接第 4 章前半部分，从 Item 28 开始讨论抽象一旦交付给调用方，怎样让它长期可信：用 [[Semantic Versioning]] 与弃用流程说明 [[API 稳定性]]，用 [[包装器]] 隔离外部依赖，用 [[可见性修饰符]] 缩小变化面并守住 [[类不变量]]，再通过文档、命名与类型定义可执行的 [[抽象契约]]。核心不是“多写一层”，而是控制调用方能够依赖什么、这些承诺如何演进，以及违约时谁承担迁移成本。

> [!tip] 复习定位
> 每个 Item 都按“规则 → 为什么 → 反例 → 正例 → 例外与取舍”复习。判断设计是否稳健时，连续追问：**公开了承诺吗？变化被隔离了吗？状态仍由对象自己负责吗？调用方能从名称、类型与文档预测行为吗？**

## 后半篇结构概览（p212-239）
| Item | 起始页 | 设计规则 | 复习抓手 |
|---|---:|---|---|
| Item 28 | p212 | Specify API stability | SemVer、experimental、deprecation、迁移窗口 |
| Item 29 | p216 | Consider wrapping external API | 把不稳定依赖收口到单一适配边界 |
| Item 30 | p218 | Minimize elements visibility | 最小 API、访问器可见性、模块边界、不变量 |
| Item 31 | p224 | Define contract with documentation | 用文档说明不能由名称与类型表达的契约 |
| Item 32 | p232 | Respect abstraction contracts | 依赖公开契约，不依赖当前实现细节 |

## 第4章 抽象设计（续）（p212-239）

### Item 28：Specify API stability（明确 API 稳定性）（p212）

> [!note] 规则
> 对外提供 [[API]] 时，必须明确哪些部分稳定、哪些仍可能变化；稳定 API 的不兼容变更不能突然发生，而要通过版本号、文档、实验性标记和长期 [[弃用]] 流程完成迁移。

#### 28.1 为什么稳定接口如此重要（p212）

**为什么**

稳定性影响的不只是一次编译修复，而是调用方是否敢升级：

| 变化成本 | 对调用方的具体影响 | 长期后果 |
|---|---|---|
| 修改已有调用 | API 的每个使用点都可能要手工调整；调用点可能散落在不熟悉的模块，甚至属于其他团队 | 小改动扩散成全代码库迁移 |
| 公共库无法代改 | 库作者不能进入用户项目替他们修复 | 迁移成本完全转嫁给用户 |
| 重新学习 | 使用者必须学习新 API，还要“覆盖”旧知识 | 团队倾向继续使用旧版本 |
| 延迟升级 | 用户担心稳定版本仍破坏兼容性 | 错过 bug fix 与 vulnerability correction，甚至停留在已停止支持的版本 |

汽车的驾驶接口之所以可学，是因为关键操作稳定且大体通用；编程接口也是如此。调用方不会愿意反复学习“短命接口”。API 的可预测性本身就是产品能力。

**反例：稳定接口无预告地改签名**

```kotlin
// v1：调用方已经广泛依赖
fun loadUsers(): List<User>

// v1.1：直接改成不兼容签名
suspend fun loadUsers(limit: Int): List<User>
```

这会同时破坏返回调用方式、协程上下文要求和参数列表。即使新设计更好，也不能把迁移工作伪装成普通的小版本更新。

**正例：先保留旧入口，再发布可迁移的新入口**

```kotlin
suspend fun loadUsers(): List<User> {
    // ...
}

@Deprecated(
    message = "Use suspending loadUsers instead",
    replaceWith = ReplaceWith("loadUsers()")
)
fun loadUsers(callback: (List<User>) -> Unit) {
    // ...
}
```

> [!warning] 易错点
> “稳定”不等于“永远不能改”。它表示变更要与已经做出的承诺相匹配：先告知、给替代方案、留出迁移期，并在明确的不兼容版本边界上移除旧 API。若用户害怕每次升级，说明版本号已经失去沟通作用。

**例外与取舍**

- 内部原型、短期实验代码可以快速变化，但必须让使用者知道它没有稳定承诺。
- 设计质量与发布速度有张力：过早稳定会冻结缺陷；长期实验会减慢采用。正确做法是明确阶段，而不是假装稳定。
- 影响范围越大、用户越多，迁移窗口越应保守；广泛使用的 API 往往需要以“年”计的过渡期。

#### 28.2 用 Semantic Versioning 表达稳定性（p213）

> [!note] 核心考点：`MAJOR.MINOR.PATCH`
> [[Semantic Versioning]]（SemVer）把公开 API 的变化编码进三个非负整数。版本号不是装饰，而是库作者向依赖方发出的兼容性信号。

| 位置 | 递增条件 | 例子 | 递增后的归零规则 |
|---|---|---|---|
| `MAJOR` | incompatible API changes | `1.8.4 → 2.0.0` | `MINOR`、`PATCH` 归零 |
| `MINOR` | backward-compatible functionality | `1.8.4 → 1.9.0` | `PATCH` 归零 |
| `PATCH` | backward-compatible bug fixes | `1.8.4 → 1.8.5` | 无更低位需要归零 |

SemVer 还允许在 `MAJOR.MINOR.PATCH` 后附加 pre-release 与 build metadata 标签。最重要的特殊规则是：

```text
0.y.z = initial development
```

当 `MAJOR` 为 `0` 时，任何部分都可能随时变化，公开 API 不应被视为稳定。Kotlin 花了五年多才达到 `1.0`，这段时间正用于让语言经历大量必要变化。

**反例：用版本号掩盖破坏性更新**

```text
1.4.2 -> 1.4.3
```

如果该更新删除公开函数或改变既有语义，`PATCH` 版本会错误暗示“向后兼容 bug fix”，自动更新工具和用户都会被误导。

**正例：让版本级别与兼容性一致**

```text
1.4.2 -> 1.5.0   # 新增向后兼容能力
1.5.0 -> 2.0.0   # 删除旧入口或进行不兼容重设计
```

> [!warning] 易错点
> 不能只看“代码改动很小”就决定版本级别。对库作者是一行删除，对成千上万调用点可能是破坏性变更。SemVer 衡量的是**公开 API 的兼容影响**，不是 diff 大小。

**例外与取舍**

- `0.y.z` 明确允许快速演进，但仍应通过 release notes 或文档说明变化，不能把“未稳定”当作无沟通的借口。
- SemVer 近似行业标准，但它依赖团队准确界定 public API；若实际行为、序列化格式或错误语义也是契约，仅比较函数签名仍不够。

#### 28.3 用 experimental 与 deprecation 管理 API 生命周期（p214）

> [!note] 生命周期
> 新 API 先保持实验性；稳定 API 需要调整时，先弃用并提供替代；给用户足够长的迁移时间；最后只在合适的 major release 中移除。

**阶段 1：实验性发布**

原书使用 `Experimental` meta-annotation：

```kotlin
@Experimental(level = Experimental.Level.WARNING)
annotation class ExperimentalNewApi

@ExperimentalNewApi
suspend fun getUsers(): List<User> {
    //...
}
```

标记后的元素仍然可见、可试用，但使用时会按所设级别产生 warning 或 error。它把“可以使用”和“已经稳定”分开：早期用户可以反馈，普通调用方不会误以为签名已冻结。

**反例：新 API 一合并就当作稳定承诺**

```kotlin
suspend fun getUsers(): List<User> = TODO()
```

没有 experimental 标记、文档警告或版本信号时，调用者只能把公开入口理解为正式契约；后续重命名、改返回类型都将成为意外破坏。

**阶段 2：弃用旧 API**

原书示例：

```kotlin
@Deprecated("Use suspending getUsers instead")
fun getUsers(callback: (List<User>)->Unit) {
    //...
}
```

如果存在直接替代，使用 `ReplaceWith` 让 IDE 能执行自动迁移：

```kotlin
@Deprecated("Use suspending getUsers instead",
ReplaceWith("getUsers()"))
fun getUsers(callback: (List<User>)->Unit) {
    //...
}
```

标准库示例：

```kotlin
@Deprecated("Use readBytes() overload without "+
"estimatedSize parameter",
ReplaceWith("readBytes()"))
public fun InputStream.readBytes(
estimatedSize: Int = DEFAULT_BUFFER_SIZE
): ByteArray {
//...
}
```

迁移链路可以记为：

```text
实验分支验证
  → 合入主分支并标记 experimental
  → 设计稳定后发布正式 API
  → 旧 API 标记 @Deprecated
  → message 解释原因，ReplaceWith 给出机械替换
  → 经过足够长的迁移窗口
  → 在 major release 移除
```

> [!warning] 易错点
> `@Deprecated` 不是“马上删除”的同义词；它是迁移期的起点。`ReplaceWith` 也不是随便放一段字符串：表达式必须能在真实调用上下文中正确替换，涉及 suspend、返回值或 lambda 语义变化时尤其要验证。

**例外与取舍**

- experimental 保持过久会降低采用率，但能延长真实反馈期，通常比仓促冻结坏接口更可控。
- 若没有一对一替代，至少在 deprecation message 与文档中写清迁移方向；不要伪造无法自动完成的 `ReplaceWith`。
- 安全漏洞等紧急情况可能压缩迁移期，但仍应清楚说明影响与替代方案。

#### 28.4 Item 28 小结（p215）

> [!abstract] 结论
> 用户必须知道 API 是否稳定。稳定 API 最糟糕的失败不是“不够漂亮”，而是发生未预期变化。版本名、文档、annotation 和长期 deprecation process 共同构成库作者与调用方之间的演进协议。

复习时把本 Item 压缩成四句话：

1. **状态可见**：稳定、实验、弃用必须让调用方看得见。
2. **版本可信**：不兼容变更提升 `MAJOR`，兼容新增提升 `MINOR`，兼容修复提升 `PATCH`。
3. **迁移可执行**：弃用原因和替代入口应具体，能自动替换时提供 `ReplaceWith`。
4. **时间要充足**：公开 API 的调用方有自己的工作，不能假设他们会立刻迁移。

### Item 29：Consider wrapping external API（考虑包装外部 API）（p216）

> [!note] 规则
> 当外部库的 API 明确不稳定，或你无法信任其稳定性时，考虑用项目自己的类或函数包装它，把第三方调用集中在一处，并让业务逻辑依赖内部接口。

#### 29.1 包装带来的隔离能力（p216）

**为什么**

直接在项目各处调用不稳定依赖，会让第三方变更与业务代码形成多对多耦合；包装后，依赖变化被收口到一个 [[适配器]] 边界。

| 直接依赖外部 API | 通过内部 wrapper |
|---|---|
| 每个调用点都认识第三方类型与命名 | 只有 wrapper 认识第三方细节 |
| 升级时全局搜索并逐点修改 | 通常只修改 wrapper 内的一处映射 |
| 业务代码被迫采用第三方风格 | 内部 API 可遵循项目命名、错误与模型规范 |
| 更换库时业务层大面积改写 | 保持内部契约，替换 wrapper 实现 |
| 第三方对象行为难以统一调整 | 可在边界统一转换、约束或补充行为 |

```mermaid
flowchart LR
    B1[业务模块 A] --> P[项目内部 API]
    B2[业务模块 B] --> P
    B3[业务模块 C] --> P
    P --> W[Wrapper / Adapter]
    W --> E[External API]
```

**反例：业务代码到处泄漏第三方 API**

```kotlin
class CheckoutService {
    fun pay(order: Order) {
        ExternalPaymentClient().createCharge(order.id, order.total)
    }
}

class RefundService {
    fun refund(order: Order) {
        ExternalPaymentClient().createRefund(order.id, order.total)
    }
}
```

当第三方构造方式、金额类型或方法名变化时，所有服务都要一起迁移。

**正例：以项目语义包装依赖**

```kotlin
interface PaymentGateway {
    fun charge(orderId: String, amount: Money)
    fun refund(orderId: String, amount: Money)
}

class ExternalPaymentGateway(
    private val client: ExternalPaymentClient
) : PaymentGateway {
    override fun charge(orderId: String, amount: Money) {
        client.createCharge(orderId, amount.value)
    }

    override fun refund(orderId: String, amount: Money) {
        client.createRefund(orderId, amount.value)
    }
}
```

业务层只依赖 `PaymentGateway`；外部 API 改变时，主要调整 `ExternalPaymentGateway`。这也是 [[依赖倒置]] 在第三方边界上的具体应用。

> [!warning] 易错点
> 包装不是把第三方每个方法机械复制一遍。若内部 wrapper 与外部 API 一一同形，它只增加样板代码，却没有隔离项目语义。有效包装应隐藏第三方类型、命名与变化点，让业务侧看到的是稳定的领域操作。

#### 29.2 是否包装：收益与成本一起判断（p216-217）

> [!note] 决策启发式
> 版本号与用户规模可作为稳定性线索：通常使用者越多，维护者越会谨慎处理破坏性改动；刚出现且用户很少的库风险最高，更值得包装。

**包装的成本**

- 必须定义和维护额外类、函数及映射代码。
- 内部 API 只服务本项目，新成员要额外学习。
- 外部库通常有课程、文档和 Stack Overflow 答案；内部 wrapper 没有这些公共学习资源。
- 若 wrapper 隐藏过度，使用者可能无法利用第三方库的关键能力。

**决策表**

| 信号 | 更倾向包装 | 更倾向直接使用 |
|---|---|---|
| 稳定性声明 | `0.y.z`、experimental、频繁破坏性变更 | 稳定 major、清晰兼容政策 |
| 用户规模 | 新库、用户少 | 广泛使用、生态成熟 |
| 调用分布 | 多模块、多业务路径 | 单一局部调用点 |
| 替换可能 | 供应商风险高、存在多个候选实现 | 技术与数据模型深度绑定 |
| 项目语义差异 | 外部模型与领域模型差异大 | 外部 API 已自然符合项目风格 |

**例外与取舍**

- 成熟、标准化且非常稳定的 API 不必为了“架构纯洁”一律包装。
- 只有一个局部调用点时，该调用点本身已经形成自然边界，额外接口可能没有收益。
- 包装应聚焦高风险面，而不是复制整套第三方 SDK；先覆盖项目实际使用的能力。
- 包装允许改变外部对象行为，但必须负责任：不能让内部名称暗示一种语义，实际却悄悄改变另一种关键语义。

### Item 30：Minimize elements visibility（最小化元素可见性）（p218）

> [!note] 规则
> 若没有充分理由让元素更可见，就使用尽可能严格的 [[封装]] 与可见性。公开元素会成为 API 承诺；状态写入口尤其应被限制，使对象能维护自己的 [[不变量]]。

#### 30.1 为什么小接口更易理解、维护与演进（p218）

**为什么**

1. **学习面更小**：一个类只有少量可做之事，比暴露几十个入口更容易形成准确心智模型。
2. **维护面更小**：修改类时，需要理解、测试和保持兼容的公开元素更少。
3. **演进更可逆**：以后新增公开入口容易；把已经公开的入口重新隐藏很难。
4. **责任更清晰**：外部无法任意改状态时，类才能对自身不变量负责。
5. **并发更可控**：状态变化点越少，越容易追踪线程间的修改与竞态条件。

公开时间越长，潜在外部使用点越多。将 `public` 改成 `private` 不只是修改一个关键字：你必须逐个识别调用方、理解多年以前的业务需求，并提供替代方案；公共库还会把这项成本直接施加给用户。因此，最稳妥的策略是在一开始就强迫调用方使用更小的 API。

**反例：外部可破坏对象状态**

```kotlin
class CounterSet<T>(
    val innerSet: MutableSet<T> = mutableSetOf()
) {
    var elementsAdded: Int = 0
}
```

调用者既可以绕过计数器直接修改 `innerSet`，也可以把 `elementsAdded` 改成任意值；类从此不能保证“它代表曾尝试加入的元素数”。

**正例：隐藏实现集合，仅开放计数读取**

```kotlin
class CounterSet<T>(
private val innerSet: MutableSet<T> = mutableSetOf\
()
) : MutableSet<T> by innerSet {

var elementsAdded: Int = 0
private set


override fun add(element: T): Boolean {
elementsAdded++
return innerSet.add(element)
}


override fun addAll(elements: Collection<T>): Boolean {
elementsAdded += elements.size
return innerSet.addAll(elements)
}
}
```

这里 `elementsAdded` 的 getter 仍可公开读取，只有 setter 被设为 `private`。这是 Kotlin 很实用的精细封装方式：无需把整个属性隐藏，也能确保写操作只经过类内受控路径。`MutableSet<T> by innerSet` 使用 [[接口委托]] 暴露集合能力，而自定义 `add` / `addAll` 维护计数逻辑。

> [!warning] 易错点
> `elementsAdded` 统计的是传给 `add` / `addAll` 的元素数量，而不是集合最终增加的唯一元素数；重复元素也会增加计数。复习时不要把属性名自行解释成 `size`。

**依赖属性必须共同受控**

原书的 `MutableLazyHolder` 中，`initialized == true` 意味着 `value` 已保存一个 `T`。若外部能单独修改 `initialized`，`get()` 中的强制类型转换就可能在另一个位置才爆炸：

```kotlin
class MutableLazyHolder<T>(val initializer: () -> T) {
private var value: Any? = Any()
private var initialized = false

fun get(): T {
if (!initialized) {
value = initializer()
initialized = true
}
return value as T
}

fun set(value: T) {
this.value = value
initialized = true
}
}
```

两个字段都保持 `private`，类通过 `get()` 和 `set()` 原子地维护它们的逻辑关系。可见性越严格，越容易列出所有状态变化点；这一点在 [[并发编程]] 中尤其关键。

**反例：把依赖状态拆成公开写入口**

```kotlin
class MutableLazyHolder<T> {
    var value: Any? = Any()
    var initialized: Boolean = false
}

val holder = MutableLazyHolder<String>()
holder.initialized = true
val text = holder.value as String // 远离破坏点的位置抛出异常
```

**例外与取舍**

- 数据对象并非所有字段都要有私有 setter；是否需要限制取决于对象是否承担不变量维护责任。
- 只读公开视图配合私有写入口常比“属性整体 private + 手写 getter”更直接。
- 限制可见性不是减少测试：恰恰是让测试聚焦稳定行为，而不绑定内部实现。

#### 30.2 Using visibility modifiers（使用可见性修饰符）（p220）

> [!note] 选择原则
> 从最严格的可见性开始，只有出现真实调用需求时才向外放宽。Kotlin 默认 `public`，因此“不写修饰符”也是一项需要审视的 API 决策。

**类成员的四种可见性**

| 修饰符 | 类成员可见范围 | 典型用途 |
|---|---|---|
| `public`（默认） | 所有能看到声明类的客户端 | 稳定、明确承诺给调用方的 API |
| `private` | 仅当前类内部 | 实现细节、内部状态与辅助操作 |
| `protected` | 当前类及其子类 | 专门为继承扩展点设计的成员 |
| `internal` | 当前 module 内，且客户端能看到声明类 | 模块内部协作，不对其他模块承诺 |

**top-level 元素的三种可见性**

| 修饰符 | top-level 可见范围 |
|---|---|
| `public`（默认） | 所有位置 |
| `private` | 同一文件内 |
| `internal` | 同一 module 内 |

Kotlin 的 [[模块]]（module）不是 package。它是一组一起编译的 Kotlin sources，可能对应：

- 一个 Gradle source set；
- 一个 Maven project；
- 一个 IntelliJ IDEA module；
- 一次 Ant task 调用所编译的一组文件。

**反例：把 package 当成 `internal` 边界**

```kotlin
// 未写修饰符，实际是 public
fun rebuildSearchIndex() {
    // module 内部维护操作
}
```

把函数放进名为 `internal` 的 package 不会自动限制访问；其他 module 仍可能调用它。

**正例：按真实使用边界选择修饰符**

```kotlin
internal fun rebuildSearchIndex() {
    // 仅当前 module 使用
}

private fun normalizeKey(raw: String): String = raw.trim().lowercase()

open class Parser {
    protected open fun onToken(token: Token) {
        // 只为子类扩展
    }
}
```

决策顺序可以记为：

```text
仅当前类使用？      → private member
仅当前文件使用？    → private top-level
仅类与子类使用？    → protected
仅当前编译模块使用？→ internal
确实是外部契约？    → public
```

> [!warning] 易错点
> `internal` 不是“同 package 可见”，而是“同一编译 module 可见”。构建边界变化时，可见范围也可能变化；审查 API 时必须结合 Gradle source set、Maven project 或 IDE module 的实际划分。

**数据模型例外**

原书明确提醒：不能把“未在当前代码中使用”机械地等同于“应该隐藏”。主要用于承载数据的 data model / [[DTO]]，其属性就是数据契约的一部分。例如服务器返回年龄且客户端决定解析它，即使当前业务暂未读取，也无需仅因 IDE 显示未使用就把它设为 private：

```kotlin
class User(
val name: String,
val surname: String,
val age: Int
)
```

如果该字段根本不需要，删除属性比保留一个无法使用的私有数据字段更诚实。

**例外与取舍**

- `protected` 只应服务刻意设计的继承点；不要为了“也许子类会用”而扩大可见性。
- `internal` 适合多文件协作，但 module 边界过大时仍可能暴露过多。
- DTO、序列化模型和框架反射入口可能需要公开属性；此时可见性服务于数据/框架契约，而非普通业务封装。

#### 30.3 继承会阻止你收紧可见性（p222）

> [!warning] 继承的可见性约束
> 覆盖继承来的成员时，子类不能把该成员改得比父类更不可见。因为任何子类实例都能被当作父类使用，父类公开的契约必须继续成立。这也是 Item 36 主张“[[组合优于继承]]”的原因之一。

**反例：试图在子类中隐藏父类 API**

```kotlin
open class Repository {
    open fun clear() {}
}

class ReadOnlyRepository : Repository() {
    private override fun clear() {} // 不允许降低可见性
}
```

即使设计者希望 `ReadOnlyRepository` 不提供 `clear()`，调用方仍可把它赋给 `Repository` 变量并按照父类契约调用。问题出在继承选择，而不是缺少某种 Kotlin 语法。

**正例：以组合只暴露真正需要的能力**

```kotlin
class ReadOnlyRepository(
    private val repository: Repository
) {
    fun get(id: String): Item? = repository.get(id)
}
```

包装对象没有继承 `Repository` 的公开面，因此可以只声明读取能力。

**例外与取舍**

- 如果子类确实满足父类的完整契约，继承仍然适合；不能收紧可见性正是 [[里氏替换原则]] 的必然结果。
- 若需求是“复用实现但缩小接口”，优先考虑组合或接口委托，而不是继承后再尝试隐藏成员。

#### 30.4 Item 30 小结（p222）

> [!abstract] 结论
> 元素的可见性应尽可能严格。可见元素组成公开 API；小接口更易学习与维护、从隐藏到公开比从公开到隐藏更安全、受控写入口让类能够维护状态，而更少的变化点也更容易追踪。

快速审查清单：

1. 未显式标注的声明是否因 Kotlin 默认值意外成为 `public`？
2. 属性是否只需公开 getter，却错误地公开了 setter？
3. top-level helper 是否可以降为文件级 `private`？
4. 跨文件但不跨 module 的声明是否应为 `internal`？
5. `protected` 成员是否真的是稳定的继承扩展点？
6. 公开的 mutable state 是否允许外部破坏不变量？
7. 是否因为继承了过大的 API，导致无法再收紧可见性？

### Item 31：Define contract with documentation（用文档定义契约）（p223）

> [!note] 规则
> 名称和类型不能完整表达行为时，要用 [[KDoc]] 描述调用方可以依赖的结果、边界与责任；文档定义的是 [[契约式设计|契约]]，不是当前实现的逐行解说。

#### 31.1 文档应保护抽象，而不是泄漏实现（p223）

Item 27 将“显示消息”抽象成 `showMessage`，目的是让项目以后可以从 Toast 改为其他展示方式。原始实现如下：

```kotlin
fun Context.showMessage(
message: String,
length: MessageLength = MessageLength.LONG
) {
val toastLength = when(length) {
SHORT -> Toast.LENGTH_SHORT
LONG -> Toast.LENGTH_LONG
}
Toast.makeText(this, message, toastLength).show()
}


enum class MessageLength { SHORT, LONG }
```

**为什么需要文档**

虽然函数名刻意没有出现 `Toast`，另一个开发者仍可能阅读实现后，错误地把“当前使用 Toast”当作永久保证。若测试、调用流程或 UI 假设依赖 Toast，未来替换成 Snackbar 就会造成隐性破坏。抽象只有在调用方知道“什么可依赖、什么不可依赖”时才真正成立。

**反例：根据实现补出不存在的契约**

```kotlin
fun notifySaved(context: Context) {
    context.showMessage("Saved")
    // 错误假设：此处一定创建 Toast，且一定持续 Toast.LENGTH_LONG
}
```

函数的名称只承诺“显示消息”，并没有承诺具体 Android 控件。直接读实现并依赖它，等于绕过抽象边界。

**正例：用 KDoc 声明高层行为**

```kotlin
/**
* Universal way for the project to display a short
* message to a user.
* @param message The text that should be shown to
* the user
* @param length How long to display the message.
*/
fun Context.showMessage(
message: String,
duration: MessageLength = MessageLength.LONG
) {
val toastDuration = when(duration) {
SHORT -> Toast.LENGTH_SHORT
LONG -> Toast.LENGTH_LONG
}
Toast.makeText(this, message, toastDuration).show()
}


enum class MessageLength { SHORT, LONG }
```

这份 KDoc 承诺的是“项目统一的短消息展示方式”、文本内容和展示时长，没有承诺 Toast。实现仍可自由变化。

> [!warning] 原书代码细节
> KDoc 的标签写的是 `@param length`，函数参数却名为 `duration`。这是原书示例中的不一致；KDoc 参数名必须与实际声明同步，否则生成文档无法正确关联，也会误导调用方。

**例外与取舍**

- 若名称、参数和返回类型已经无歧义，重复描述同一事实的注释只会制造噪声。
- 若具体实现确实属于必须保持的行为，就应明确写进契约；不能一边允许调用方依赖，一边又把它称为“实现细节”。
- 文档越具体，未来实现自由越少；只承诺调用方真正需要的行为。

#### 31.2 `powerset`：契约既给保证，也保留自由（p224）

> [!note] 核心考点
> 文档要说清不易从名称推断的概念，同时避免承诺无关细节。最小但充分的契约，既让用户安全依赖，也让作者能优化实现。

`powerset` 是定义明确但并非所有开发者都熟悉的数学概念，需要说明结果包含接收集合的所有子集、集合自身与空集：

```kotlin
/**
* Powerset returns a set of all subsets of the receiver
* including itself and the empty set
*/
fun <T> Collection<T>.powerset(): Set<Set<T>> =
if (isEmpty()) setOf(emptySet())
else take(size - 1)
.powerset()
.let { it + it.map { it + last() } }
```

这份说明没有承诺子集的顺序。调用方因此不应依赖迭代顺序；作者则可以把递归实现改成带累加器的 tail-recursive 版本，而不改变对外契约：

```kotlin
/**
* Powerset returns a set of all subsets of the receiver
* including itself and empty set
*/
fun <T> Collection<T>.powerset(): Set<Set<T>> =
powerset(this, setOf(setOf()))


private tailrec fun <T> powerset(
left: Collection<T>,
acc: Set<Set<T>>
): Set<Set<T>> = when {
left.isEmpty() -> acc
else -> {
val head = left.first()
val tail = left.drop(1)
powerset(tail, acc + acc.map { it + head })
}
}
```

**为什么两种实现可以互换**

| 对外可观察行为 | 契约是否承诺 | 改实现时能否变化 |
|---|---|---|
| 返回所有子集 | 是 | 否 |
| 包含原集合自身 | 是 | 否 |
| 包含空集 | 是 | 否 |
| 返回类型为 `Set<Set<T>>` | 由类型声明 | 否 |
| 子集产生/迭代顺序 | 否 | 可以 |
| 使用递归还是 accumulator | 否 | 可以 |
| 内部时间、空间实现细节 | 文档未说明 | 可以，但若性能是公共要求则应另行契约化 |

**反例：调用未承诺的顺序**

```kotlin
val subsets = setOf(1, 2, 3).powerset().toList()
check(subsets.first().isEmpty()) // 契约没有保证 empty set 排第一
```

**正例：只验证契约明确保证的性质**

```kotlin
val subsets = setOf(1, 2, 3).powerset()
check(emptySet<Int>() in subsets)
check(setOf(1, 2, 3) in subsets)
check(subsets.size == 8)
```

> [!warning] 易错点
> 当前实现“碰巧稳定”的顺序、具体集合类、缓存方式或遍历策略，都不会自动升级为契约。测试若锁死这些细节，也会反向阻塞合理重构。

**例外与取舍**

- 如果调用方确实需要稳定顺序，就必须通过返回类型、名称或文档明确承诺，不能让用户猜。
- 性能约束有时也是契约的一部分，例如延迟上限或复杂度保证；一旦写入文档，优化和替换实现都必须继续满足它。

#### 31.3 Contract（契约）（p225）

> [!note] 定义
> 对元素行为的所有明确描述，都会被用户当作 promise；这些可期待的行为合起来，就是该元素的 contract。稳定后，提供方应持续遵守它。

契约让创建者和使用者能够独立工作：

| 角色 | 有契约时 | 无契约时 |
|---|---|---|
| 使用者 | 只依赖约定行为，不必理解内部实现 | 阅读源码并猜测哪些细节可靠 |
| 创建者 | 只要满足契约，就能重写内部实现 | 不知道用户依赖了什么，修改时要么被锁死，要么冒险破坏调用方 |
| 协作关系 | 双方共同依赖抽象 | 双方通过偶然实现细节耦合 |

可把边界画成：

```text
调用方期望 ──依赖──> [名称 + 类型 + 文档 = 契约]
                          ↑
实现方代码 ──必须满足─────┘
```

**反例：没有契约，只能猜实现**

```kotlin
fun UserCache.users(): List<User> = internalUsers
```

调用方无法从声明判断：结果是否为只读视图、是否为快照、顺序是否稳定、能否跨线程使用。它可能查看当前实现后依赖 `internalUsers` 的身份或实时变化，但作者并不知道这些依赖。

**正例：明确调用方需要的最小保证**

```kotlin
/**
 * Returns a read-only snapshot of cached users in insertion order.
 */
fun UserCache.users(): List<User> = internalUsers.toList()
```

> [!warning] 易错点
> “没有写契约”不会产生自由，反而会促使使用者把当前实现当作事实。作者越不说清楚，越无法知道哪些改动会破坏外部代码。

**例外与取舍**

- 契约不只来自注释；标准数学名称、参数/返回类型和成熟类型的既有职责也会形成预期。
- 一旦某行为被公开承诺，就应按 Item 28 的稳定性流程演进，不能悄悄撤回。

#### 31.4 Defining a contract（定义契约的三种渠道）（p226）

> [!note] 三个来源
> 契约通过 **names、comments/documentation、types** 共同表达。优先让名称与类型承担可静态表达的部分，再用文档补足语义、边界和责任。

| 渠道 | 能表达什么 | 示例 | 局限 |
|---|---|---|---|
| 名称（names） | 与通用概念关联的行为预期 | `sum` 表示求和 | 生僻概念或上下文语义可能不清楚 |
| 注释与文档 | 几乎所有需要说明的行为、限制和责任 | 是否包含空集、是否可序列化 | 可能过时，且编译器通常不验证自然语言 |
| 类型（types） | 参数、返回值、可用方法与类型自身职责 | `Set<Set<T>>` 表示去重的集合结构 | 不能完整表达顺序、性能、线程安全等语义 |

**反例：名称、类型和行为互相冲突**

```kotlin
fun sum(values: List<Int>): Int = values.maxOrNull() ?: 0
```

名称建立了数学求和契约，类型声明也没有提示特殊语义，实现却返回最大值。即使没有 KDoc，这仍然违反使用者的合理预期。

**正例：让三种渠道分工**

```kotlin
/** Returns all subsets, including this set and the empty set. */
fun <T> Set<T>.powerset(): Set<Set<T>> = TODO()
```

- `powerset` 给出概念名称；
- `Set<T> → Set<Set<T>>` 给出输入输出结构；
- KDoc 补充“包含自身与空集”这一复习时最容易漏掉的边界。

> [!warning] 易错点
> 可读名称并不能替代所有文档；详尽文档也不能挽救误导性命名和错误类型。三者是互补关系，而非任选其一。

#### 31.5 Do we need comments?（我们需要注释吗）（p227）

> [!note] 平衡原则
> 先写可读代码，再用元素之前的文档描述更高层契约。不要走“每行都解释”或“所有注释都应删除”这两个极端。

原书回顾了两种历史倾向：早期的 literate programming 强调用注释解释一切；后来以 *Clean Code* 等观点为代表，社区又强烈主张用可读代码替代注释。健康做法不是站队，而是区分两种信息：

- **代码如何做（how）**：优先通过命名、提取函数和结构表达。
- **调用方可期待什么（what / contract）**：必要时由 KDoc 明确，并可自动生成项目文档，成为 source of truth。

**无需注释的自解释函数**

```kotlin
fun List<Int>.product() = fold(1) { acc, i -> acc * i }
```

`product` 是程序员通常熟悉的数学概念，参数和返回值也清楚。下面的注释只重复名称，属于噪声：

```kotlin
// Product of all numbers in a list
fun List<Int>.product() = fold(1) { acc, i -> acc * i }
```

> [!warning] 易错点
> “函数短”不自动意味着契约完整。例如空列表的乘积在此实现中为 `1`；若团队或领域对此可能有不同预期，边界仍值得文档化或测试化。原书的重点是删除显而易见的复述，而不是禁止说明边界。

**用函数替代实现内部的分段注释**

反例中的注释只是在给两段代码命名：

```kotlin
fun update() {
// Update users
for (user in users) {
user.update()
}


// Update books
for (book in books) {
updateBook(book)
}
}
```

这说明两段逻辑可以提取为处于同一 [[抽象层次]] 的函数：

```kotlin
fun update() {
updateUsers()
updateBooks()
}


private fun updateBooks() {
for (book in books) {
updateBook(book)
}
}


private fun updateUsers() {
for (user in users) {
user.update()
}
}
```

改写后，`update()` 只陈述高层步骤；循环细节留在私有函数中。它与 Item 26 “Each function should be written in terms of a single level of abstraction” 呼应。

**仍然需要注释的情况**

- 公共函数需要定义稳定契约。
- 行为无法仅从名称与类型准确推断。
- 需要声明边界条件、异常、线程/资源责任或平台差异。
- 需要链接示例，让用户知道正确调用方式。

Kotlin 标准库的 `listOf` 展示了“最小而充分”的公共契约：

```kotlin
/**
* Returns a new read-only list of given elements.
* The returned list is serializable (JVM).
* @sample samples.collections.Collections.Lists.
readOnlyList
*/
public fun <T> listOf(vararg elements: T): List<T> =
if (elements.size > 0) elements.asList()
else emptyList()
```

它只承诺：返回新 `read-only` list；在 [[JVM]] 上可 serializable。它**没有**承诺 immutable，也没有承诺具体实现类。样例链接帮助使用者学习，又不扩大行为保证。

**例外与取舍**

- 对 private、局部且自解释的实现，KDoc 往往没有收益。
- 公共 API 文档应稳定而克制；把具体类名、算法步骤等无必要细节写入，会无意中冻结实现。
- 自动生成文档提高了注释权威性，也提高了同步责任；签名变更时必须一起更新 KDoc。

#### 31.6 KDoc format（KDoc 格式）（p230）

> [!note] 格式
> KDoc comment 以 `/**` 开始、以 `*/` 结束，中间各行通常以 `*` 开头，正文使用 KDoc Markdown。第一段是 summary description，第二部分是 detailed description，之后可用 tags 引用和说明元素。

本段出现的 KDoc 标签：

| 标签 | 作用 |
|---|---|
| `@param <name>` | 记录函数的 value parameter，或类、属性、函数的 type parameter |
| `@return` | 记录函数返回值 |
| `@constructor` | 记录类的 primary constructor |
| `@receiver` | 记录 extension function 的 receiver |
| `@property <name>` | 记录类的属性，常用于 primary constructor 中定义的 property |
| `@throws <class>` / `@exception <class>` | 记录方法可能抛出的 exception |
| `@sample <identifier>` | 把指定 qualified name 的函数体嵌入当前文档，作为可执行式用法示例 |

**反例：只有标签，没有行为摘要**

```kotlin
/**
 * @param query query
 * @return result
 */
fun search(query: String): List<Result> = TODO()
```

这类 KDoc 只改写类型信息，没有说明搜索范围、结果保证或边界行为。

**正例：先摘要契约，再补参数与返回值**

```kotlin
/**
 * Finds visible entries whose title contains [query].
 * Matching is case-insensitive; result order is unspecified.
 *
 * @param query non-empty text to match against entry titles
 * @return all matching visible entries
 */
fun search(query: String): List<Result> = TODO()
```

> [!warning] 易错点
> 标签不是越多越专业。只记录真实存在且调用方需要知道的信息；`@throws` 尤其不能漏掉调用方必须处理的异常，也不能列出实现实际上不会抛出的异常。

**其余标签与链接语法（p231）**

| 标签 | 作用 |
|---|---|
| `@see <identifier>` | 添加到指定 class 或 method 的链接 |
| `@author` | 指定被记录元素的作者 |
| `@since` | 指定该元素首次引入的软件版本 |
| `@suppress` | 从生成文档中排除该元素；适用于必须对外可见、但并非 module 官方 API 的元素 |

KDoc 描述和 tag 文本都能链接 class、method、property 或 parameter。显示名相同用方括号；需要自定义显示文本时使用“两段方括号”的链接形式：

```kotlin
/**
* This is an example descriptions linking to [element1],
* [com.package.SomeClass.element2] and
* [this element with custom description][element3]
*/
```

这些标签由 Kotlin 文档生成工具理解；官方工具是 [[Dokka]]，它能生成可在线发布、面向外部使用者的文档文件。

**完整类文档示例**

```kotlin
/**
* Immutable tree data structure.
*
* Class represents immutable tree having from 1 to
* infinitive number of elements. In the tree we hold
* elements on each node and nodes can have left and
* right subtrees...
*
* @param T the type of elements this tree holds.
* @property value the value kept in this node of the tree.
* @property left the left subtree.
* @property right the right subtree.
*/
class Tree<T>(
val value: T,
val left: Tree<T>? = null,
val right: Tree<T>? = null
) {
/**
* Creates a new tree based on the current but with
* [element] added.
* @return newly created tree with additional element.
*/
operator fun plus(element: T): Tree { ... }
}
```

该示例把类的高层性质（immutable tree）、类型参数和构造器属性放在类 KDoc 中，把 `plus` 的行为与返回结果放在成员 KDoc 中。文档不必描述每个显然的语法事实；最佳文档应短而切中不清楚之处。

> [!warning] 原书代码保留说明
> 示例原样写成 `operator fun plus(element: T): Tree { ... }`，其中 `Tree` 缺少类型参数，`...` 也是文档中的占位内容，不能直接编译；这里不擅自补成可执行实现。类描述中的 “infinitive number” 亦为原文措辞。

#### 31.7 Type system and expectations（类型系统与预期）（p232）

> [!note] 类型层次也是契约
> interface 不只是“必须实现的方法列表”。类与接口还携带行为预期；子类型必须继续保证父类型承诺，这就是 [[Liskov substitution principle]]（LSP）。

LSP 的原书表述可概括为：若 `S` 是 `T` 的 subtype，那么程序中类型 `T` 的对象应能替换为类型 `S` 的对象，而不改变程序所期望的性质。原因很直接：任何子类都能被当作父类使用；若子类的行为不符合父类预期，调用方会得到意外失败。

**反例：只有方法，没有可执行的行为标准**

```kotlin
interface Car {
fun setWheelPosition(angle: Float)
fun setBreakPedal(pressure: Double)
fun setGasPedal(pressure: Double)
}


class GasolineCar: Car {
// ...
}


class GasCar: Car {
// ...
}


class ElectricCar: Car {
// ...
}
```

这个接口留下关键问题：`angle` 使用什么单位、正负方向是什么、允许范围是什么；两个 `pressure` 的数值范围是什么；不同汽车实现是否必须呈现一致效果。仅凭 `Float` / `Double` 不能回答。

**正例：为 open contract 定义单位、范围与效果**

```kotlin
interface Car {
/**
* Changes car direction.
*
* @param angle Represents position of wheels in
* radians relatively to car axis. 0 means driving
* straight, pi/2 means driving maximally right,
* -pi/2 maximally left.
* Value needs to be in (-pi/2, pi/2)
*/
fun setWheelPosition(angle: Float)


/**
* Decelerates vehicle speed until 0.
*
* @param pressure The percentage of brake pedal use.
* Number from 0 to 1 where 0 means not using break
* at all, and 1 means maximal pedal pedal use.
*/
fun setBreakPedal(pressure: Double)


/**
* Accelerates vehicle speed until max speed possible
* for user.
*
* @param pressure The percentage of gas pedal use.
* Number from 0 to 1 where 0 means not using gas at
* all, and 1 means maximal gas pedal use.
*/
fun setGasPedal(pressure: Double)
}
```

所有实现现在共享同一标准：方向角相对车轴，以 radians 表示；`0` 为直行，`pi/2` 为最右，`-pi/2` 为最左，取值必须位于 `(-pi/2, pi/2)`；踏板压力在 `0..1` 之间，并分别表达减速与加速效果。

> [!warning] 易错点与原文措辞
> 原书方法名是 `setBreakPedal`，文档中也出现 “break” 与 “maximal pedal pedal use”；按代码原样保留。按通常英语语义，制动踏板应为 `brake pedal`。更重要的设计问题是：一旦公开了这个拼写，它也会成为 API 名称的一部分，修正时需要按稳定性流程处理。

**为什么 open function 尤其需要契约**

1. 调用方只看到父类型，依据父契约编程。
2. 各实现者可能使用完全不同的内部机制。
3. 若单位、范围和副作用不清楚，不同实现会产生不兼容行为。
4. 明确父契约后，调用方可替换 `GasolineCar`、`GasCar`、`ElectricCar`，而不重写控制逻辑。

**例外与取舍**

- 类型可以进一步收紧错误空间，例如把裸 `Double` 包装为受限的 `PedalPressure`；但文档仍需说明领域含义。
- 子类可以提供更强保证，但不能破坏父类已承诺的性质。
- popular libraries 与 Kotlin stdlib 的父类型通常已有明确 contract；覆盖方法前应先读父文档，而不是只看签名。

#### 31.8 Leaking implementation（实现泄漏）（p235）

> [!note] 核心结论
> 实现细节总会以某种方式泄漏，但只要语言或 API 仍满足契约，差异就是可接受的。设计目标不是幻想“零泄漏”，而是用 [[封装]] 尽可能阻止调用方依赖不受保证的细节。

汽车即使有统一驾驶契约，不同发动机仍会带来不同感受；这不违反契约。程序也一样：通过 [[反射]] 调用函数通常比普通调用显著更慢（除非被编译器优化），性能差异会暴露实现路径，但语言承诺的功能仍然成立。

可把封装理解为：

> “You can do what I allow, and nothing more.”

封装越强，内部修改自由越大，因为作者无需为所有偶然可观察细节维持兼容。

**反例：文档承诺内部算法**

```kotlin
/** Finds an item by scanning the backing ArrayList from index 0. */
fun find(id: Id): Item? = items.firstOrNull { it.id == id }
```

若调用方真正需要的只是“按 id 查找”，文档把 `ArrayList` 与线性扫描也写成了承诺，未来改用 map 或索引都会显得像违约。

**正例：只描述可观察结果**

```kotlin
/** Returns the item with [id], or null when no such item exists. */
fun find(id: Id): Item? = items.firstOrNull { it.id == id }
```

> [!warning] 易错点
> “实现细节未写进文档”不代表可以忽略所有现实差异。若延迟、内存、线程安全或副作用对调用方是否正确至关重要，它们就应被提升为契约，而不能继续当作内部细节。

#### 31.9 Item 31 小结（p235-236）

> [!abstract] 结论
> 定义元素，尤其是 external API 时，应通过 names、documentation/comments 与 types 定义 contract。契约告诉用户元素能做什么、该怎样使用；它让用户相信当前及未来行为，也让作者自由改变契约没有规定的部分。双方都尊重这份协议，抽象才真正有效。

Item 31 的复习口诀：

```text
名称给直觉 → 类型缩空间 → 文档补语义
只承诺必要行为 → 子类型继承承诺 → 封装未承诺细节
```

### Item 32：Respect abstraction contracts（遵守抽象契约）（p237）

> [!note] 规则
> 技术上能够绕过 visibility 或 contract，不代表这样做是正确的。调用方只应依赖抽象公开承诺；实现者覆盖类与接口时，也必须履行继承来的契约。

#### 32.1 不要用技术手段绕过封装（p237）

契约与可见性都是开发者之间的 agreement，而不是绝对物理屏障。同一项目里的代码几乎总能被“hack”；例如 reflection 可以打开 private member：

```kotlin
class Employee {
private val id: Int = 2
override fun toString() = "User(id=$id)"


private fun privateFunction() {
println("Private function called")
}
}


fun callPrivateFunction(employee: Employee) {
employee::class.declaredMemberFunctions
.first { it.name == "privateFunction" }
.apply { isAccessible = true }
.call(employee)
}


fun changeEmployeeId(employee: Employee, newId: Int) {
employee::class.java.getDeclaredField("id")
.apply { isAccessible = true }
.set(employee, newId)
}


fun main() {
val employee = Employee()
callPrivateFunction(employee)
// Prints: Private function called


changeEmployeeId(employee, 1)
print(employee) // Prints: User(id=1)
}
```

代码确实能调用私有函数并把私有 `id` 从 `2` 改成 `1`，但它强依赖 private property 和 private function 的名字。名称、成员形态和内部存储从未进入公开契约，作者可随时改变；这种依赖就像埋在程序里的 time bomb。

**为什么“能做”仍不该做**

- 编译器已用 `private` 明确表达“不属于调用方 API”。
- 反射字符串绕过重命名检查，普通 refactor 无法可靠更新。
- 内部字段可能被移除、合并或改类型，不需要遵循公开弃用流程。
- 强行写字段会跳过构造器、setter 与校验，直接破坏类不变量。

契约可类比 warranty：按约定使用，保证才保护你；拆开设备自行 hack 后，内部变化造成的故障由越界者承担。

**反例：生产逻辑依赖 private 名称**

```kotlin
fun forceEmployeeId(employee: Employee, id: Int) {
    employee::class.java.getDeclaredField("id")
        .apply { isAccessible = true }
        .set(employee, id)
}
```

**正例：请求或定义公开能力**

```kotlin
class Employee(private var id: Int = 2) {
    fun changeId(newId: Int) {
        require(newId > 0)
        id = newId
    }
}
```

如果业务上合法地需要改变 id，就应由类提供受约束的公开操作；若不应改变，调用方应尊重这一限制，而非绕过。

> [!warning] 易错点
> reflection 不是天然错误；错误在于把未公开实现细节当成稳定 API。框架、测试工具或序列化机制可能合理使用反射，但需要明确的集成契约、集中适配和升级验证，不能散落字符串式私有访问。

**例外与取舍**

- 测试极端场景、框架运行时、迁移工具可能必须触达非公开元素；应限制范围并明确记录脆弱性。
- 若被迫破坏契约，至少在代码与文档中清楚说明，让维护者知道升级风险；这不是把越界行为“合法化”，而是避免隐性炸弹。
- 更好的长期方案通常是推动上游提供正式扩展点，或用 Item 29 的 wrapper 将脆弱访问集中到一处。

#### 32.2 Contracts are inherited（契约会被继承）（p238）

> [!note] 核心考点
> 继承类或实现外部接口时，你的对象必须满足父类型契约。覆盖方法前要检查父声明的 expectations；子类型不仅继承签名，也继承行为责任。

最基础的例子来自 `Any`：所有 Kotlin 类都继承 `equals` 与 `hashCode`，两者有共同契约。若两个对象根据 `equals` 相等，它们必须产生一致的 `hashCode`；否则基于 hash 的集合无法正确工作。

**原书反例：只覆盖 `equals`，没有一致的 `hashCode`**

```kotlin
class Id(val id: Int) {
override fun equals(other: Any?) =
other is Id && other.id == id
}


val mutableSet = mutableSetOf(Id(1))
mutableSet.add(Id(1))
mutableSet.add(Id(1))
print(mutableSet.size) // 3
```

按 `equals`，三个 `Id(1)` 相等；但继承自 `Any` 的 identity-based `hashCode` 可能把它们分到不同 hash bucket，`HashSet` 就无法在预期位置发现重复项，最终 `size` 为 `3`，违反 set 不允许重复元素的抽象预期。

**正例：同时实现一致的 `equals` 与 `hashCode`**

```kotlin
class Id(val id: Int) {
    override fun equals(other: Any?): Boolean =
        other is Id && other.id == id

    override fun hashCode(): Int = id
}

val mutableSet = mutableSetOf(Id(1))
mutableSet.add(Id(1))
mutableSet.add(Id(1))
print(mutableSet.size) // 1
```

也可以让编译器为 value-like model 生成一致实现：

```kotlin
data class Id(val id: Int)
```

这与第 6 章的 class design 主题衔接：`data class`、`equals`、`hashCode`、比较与集合行为都不是孤立语法，而是标准库契约的一部分。

> [!warning] 易错点
> 不要只用普通列表测试 `equals` 就认为实现正确。`HashSet`、`HashMap` 会同时使用 `hashCode` 和 `equals`；契约破坏往往只在 hash-based collection 中出现。

**为什么覆盖前要读父契约**

1. 方法名和签名只能表达部分责任。
2. 父文档可能规定输入范围、顺序、异常、副作用或一致性关系。
3. 调用方以父类型持有对象，只能依据父契约推理。
4. 某个实现若偏离，会破坏所有接受父类型的通用算法。

**例外与取舍**

- 如果确实无法满足父契约，说明该类型不应成为该父类型的子类型；应改用组合或定义新的接口。
- 对外部库的接口，升级时要重新检查 contract 是否变化，不能只依赖编译通过。
- 文档化偏离只能让风险可见，不能恢复 [[多态]] 的可替换性；“已注明不兼容”仍可能意味着建模错误。

#### 32.3 Item 32 小结（p239）

> [!abstract] 结论
> 要让程序稳定，就尊重契约。调用方不要依赖 private member、反射路径或偶然顺序；实现方不要破坏父类、接口和标准方法的行为预期。若确实被迫越界，必须清楚记录，让未来维护者——也可能是几年后的自己——知道这段代码依赖什么脆弱细节。

Item 28-32 形成了一条完整链路：

```text
标注稳定性（Item 28）
  → 隔离不稳定外部 API（Item 29）
  → 缩小公开与可变表面（Item 30）
  → 用名称、类型、文档定义契约（Item 31）
  → 调用方与子类型共同遵守契约（Item 32）
```

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 抽象在 OOP 中的地位？函数式社区的那句名言是什么（abstraction and composition，出自哪本书）？
> 2. 作者采用的 Wikipedia 定义是什么？（generalization / removal of properties / distancing of ideas from objects）
> 3. 为什么说「**不存在唯一的抽象**」？抽象不可分割的特性是什么（决定隐藏什么、暴露什么）？
> 4. 「定义函数本身就是抽象」—— `maxOf` 的思想实验说明了什么损失？Java 8 之前 `map` 的例子写出对照代码。
> 5. 至今**无法在 Java 中表达**的模式是什么？Kotlin 怎么解决？
> 6. **汽车隐喻**：四个部件各自抽象了什么？这个隐喻对应「给创造者变更的自由」这一点。
> 7. 编程中使用抽象的**三个目的**分别由哪部分覆盖（第 3 章 / Item 26 / Item 27）？
> 8. Item 26：计算机的分层从下往上依次是什么？最早的编译器用什么语言写成？Java/JS 为什么难在金字塔上定位？
> 9. 「层次越高」意味着什么（离什么更远）？**代价**是什么？用 C 与 Java 的内存管理举例。
> 10. Single Level of Abstraction 原则的**原文表述**是什么？
> 11. `makeCoffee` 反例的三条缺点是什么？改水温那个例子说明什么？
> 12. 正例中抽出的四个 private 函数是什么？为什么作者说它们「像书里的章节」？
> 13. 通则：函数应当如何？某个函数太复杂该怎么办（脚注 37/38 分别出自哪本书）？IDE 跳转的快捷键是什么？
> 14. 抽取的**额外红利**是什么？`makeEspressoCoffee` 复用与单元测试的例子。
> 15. 架构层面：哪些模块属于**低层**、哪些属于**高层**？什么叫 **stratified**？
> 16. 「抽象层次的一般判据」是什么（越接近什么，层次越低）？低层为高层定义了什么？
> 17. Item 27 的开篇引语是什么（Edward V Berard）？抽象让用户免于细节之外还给了什么？
> 18. 抽取**常量**的两个收益？`MIN_PASSWORD_LENGTH` 与 `MAX_THREADS` 各是什么场景？
> 19. `Context.toast` 扩展函数的写法与两种调用方式？
> 20. 从 toast 换 snackbar 时，**只改名换实现**为什么不够（两条硬伤）？脚注 42 指向哪个 Item？
> 21. `showMessage` 方案的关键洞察是什么？为什么作者说「**最大的改动是名字**」而名字极其重要？
> 22. 函数作为抽象的两条局限是什么？类为什么更强（state + 多方法 + 注入 + mock）？
> 23. final 类与 open 类的自由度差别？要更多自由该怎么办？
> 24. 标准库里哪些东西是接口（`List`、集合扩展函数返回类型、`ReadOnlyProperty`/`ReadWriteProperty`、`Lazy`）？库作者限制内部类可见性的理由？
> 25. **Kotlin 多平台**为什么更倾向返回接口（`listOf` 在各平台返回不同实现）？
> 26. `MessageDisplay` 接口方案带来的**四个收益**是什么？伪造接口为什么比 mock 类简单？对应的**代价**是什么？
> 27. Next ID 例子：起点方案的两个缺陷是什么？抽成函数保护了什么、没保护什么？为什么最终要 `data class Id`？
> 28. 五种引入抽象的手段是什么？另外三种额外工具是什么？
> 29. **FizzBuzz Enterprise Edition** 有多少类、多少接口？原问题通常几行？它证明了什么？
> 30. 抽象「藏住后果」的两个具体例子（以为 showMessage 显示 toast / 搜不到 Toast.makeText）？
> 31. 找平衡时取决于哪五个因素？四条具体建议分别对应什么情境？
> 32. Summary：**抽象太多或太少都不理想** —— 我们要同时理解什么？
> 1. SemVer 的 `MAJOR`、`MINOR`、`PATCH` 各在什么变化下递增，低位如何归零？
> 2. 为什么 `0.y.z` 不应被调用方视为稳定 API？
> 3. experimental API 与 deprecated API 分别处于生命周期的哪个阶段？
> 4. `ReplaceWith` 能解决什么迁移问题，为什么不能随意填写？
> 5. 为什么广泛使用的 API 从弃用到删除可能需要数年？
> 6. 包装外部 API 能隔离哪四类变化？什么情况下 wrapper 反而只是样板代码？
> 7. 为什么公开一个新元素通常比隐藏一个既有公开元素容易？
> 8. `private set` 如何帮助 `CounterSet` 维护 `elementsAdded` 的可信度？
> 9. Kotlin 的 module 与 package 有什么不同？`internal` 的真实边界是什么？
> 10. 为什么子类不能覆盖并降低父类成员的可见性？
> 11. 名称、类型、documentation 分别承担契约表达的哪一部分？
> 12. `powerset` 的文档明确保证了什么，又刻意没有保证什么？
> 13. 什么时候注释只是重复代码，什么时候 KDoc 是不可替代的？
> 14. `@param`、`@return`、`@receiver`、`@throws`、`@sample`、`@since` 各记录什么？
> 15. Liskov substitution principle 对 open function 和子类实现提出什么要求？
> 16. 为什么“实现细节总会泄漏”不等于“可以依赖任何可观察细节”？
> 17. 通过反射访问 private member 为什么会使升级风险转嫁给调用方？
> 18. `equals` 与 `hashCode` 不一致时，为什么 `HashSet` 会保留逻辑重复元素？

## 相关笔记

- [[Kotlin]]
- [[抽象]]
- [[OOP]]
- [[SOLID]]
- [[接口]]
- [[委托属性]]
- [[扩展函数]]
- [[依赖注入]]
- [[泛型]]
- [[JVM]]
- [[垃圾回收]]
- [[Kotlin Multiplatform]]
- [[Clean Architecture]]
- [[单元测试]]
- [[第3章 可复用性 Reusability(Item 19-25)]]
- [[API 设计]]
- [[Semantic Versioning]]
- [[封装]]
- [[可见性修饰符]]
- [[KDoc]]
- [[Dokka]]
- [[里氏替换原则]]
- [[组合优于继承]]
- [[抽象契约]]
