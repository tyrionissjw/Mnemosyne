---
title: Scala 教程（22 章全本精读）
source: "5a72b0ec80fb2786.txt; ea95fff62ad1896a.txt; 66a429d3b86000b3.txt; 8f3598b389822f2f.txt; 45c9b33b02abf047.txt; 27c9bc20f1a1d4f8.txt; 8f8957b9629f13c4.txt; 2457bdc3fb8622bd.txt; 97928499e68fdc4c.txt; 7f5866a7539a8fde.txt; 78ec058893bc4411.txt; bc0bbab1871793b5.txt; 1b08599d2b0cef1d.txt; d88a25a693fea491.txt; 5f45114e34dbf229.txt; 400af7fa9b1e6106.txt; 0472834f4b874d32.txt; 5887ec509492436d.txt; 630ece8545362964.txt; f2657df4500a8cf4.txt; a426e7cc7db56802.txt; 820712eb23211e43.txt"
author: ""
tags:
  - 大数据与云原生
  - Scala
  - JVM
  - 函数式编程
  - 并发编程
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 128730
---

# Scala 教程（22 章全本精读）

> [!abstract] 全书主线
> 这是一本**以代码为主、边跑边学**的 [[Scala]] 教程，22 章串起来的主线是：
> **语法地基**（1-4 章：REPL、**控制结构**与函数、**数组**与映射）→ **面向对象骨架**（5-8 章：类、**对象**与伴生、**包与引入**、**继承**）→ **实用与抽象工具**（9-11 章：**文件与正则**、**特质**、**操作符**）→ **函数式核心**（12-14 章：**高阶函数**、**集合**、**模式匹配**与**样例类**）→ **类型系统深水区**（15-18 章：**注解**、[[XML]]、**类型参数**、**高级类型**）→ **并发与元编程**（19-22 章：**解析**、**Actor**、**隐式转换**、**定界延续**）。
> 全书真正的"隐藏主角"是**用类型 + 函数把样板代码压到最少**：`apply/update` 省构造、`case class` 省样板、**隐式转换**省胶水、`for` 表达式省循环、**Actor 用消息代替共享内存**。

> [!tip] 复习建议
> 本书是**代码驱动**的，光看记不住。建议每条主线都在 `scala` REPL 里重打一遍：
> `scala` 启动 → `:paste` 粘多行 → `:load file.scala` 加载脚本 → `:quit` 退出。
> 每章末尾的「练习」是本书特意留的自测点，本文已逐条保留。

---

## 目录概览

| 章 | 主题 | 一句话要点 |
|---|---|---|
| 1 | 基础 | Scala 解释器、`val`/`var`、9 种基本类型、`apply`/`update`、Scaladoc |
| 2 | 控制结构和函数 | `if` 有值、块有值、`for` 推导式、默认/变长参数、过程、懒值、异常 |
| 3 | 数组相关操作 | 定长/变长数组、遍历、`yield`、常用算法、多维数组、与 Java 互操作 |
| 4 | 映射和元组 | `Map`/`zip`/`Tuple`、拉链操作 |
| 5 | 类 | 字段/方法、构造器、`apply`、嵌套类 |
| 6 | 对象 | 单例、伴生对象、`extends App`、`apply` 工厂、`Enumeration` |
| 7 | 包和引入 | 包嵌套、引入选择器、重命名、隐式引入 |
| 8 | 继承 | `override`、`final`、抽象类、超类构造、匿名子类 |
| 9 | 文件和正则表达式 | `Source.fromFile`、`Regex`、序列化 |
| 10 | 特质 | trait 叠加、字段、构造顺序、`self type` |
| 11 | 操作符 | 中缀/一元操作符、`apply`/`update`/`unapply` |
| 12 | 高阶函数 | 函数值、闭包、柯里化、`return`、控制抽象 |
| 13 | 集合 | 13 大 `Traversable` 子 trait、List/Set/Map 各实现、并行集合 |
| 14 | 模式匹配和样例类 | 守卫、类型/数组/列表模式、`case class`、密封类、`Option` |
| 15 | 注解 | `@deprecated`、Java 注解、用于优化的注解 |
| 16 | XML 处理 | XML 字面量、`Elem`/`Node`、XPath 式 `\` 与 `\\` |
| 17 | 类型参数 | 泛型类/函数、边界、视图界定、**协变与逆变** |
| 18 | 高级类型 | 单例类型、类型投影、结构类型、存在类型、自身类型 |
| 19 | 解析 | 解析器组合子、`|` / `~` / `rep` / `opt` |
| 20 | Actor | `Actor` 模型、`!` / `!!` / `receive` / `react`、远程 Actor |
| 21 | 隐式转换 | 隐式函数/参数/类、转换规则 |
| 22 | 定界延续 | `shift` / `reset` 与 CPS |

---

## 第一部分 语法地基

### 第 1 章 基础

> [!abstract] 本章主线
> 第 1 章只做一件事：让你在 REPL 里跑起来，并建立 **「Scala 里一切皆对象、一切操作符皆方法」** 的世界观。
> 两个必须刻进肌肉记忆的结论：**`val` 是常量、`var` 才可变**；**`a + b` 就是 `a.+(b)`**。

#### 1.1 Scala 解释器

**上手三步**：

1. 确保安装的 Scala 的 `bin` 目录在 `PATH` 下。
2. 打开 cmd，键入 `scala`，即可以运行 Scala 解释器。
3. 直接输入表达式求值。

REPL 交互（原样保留）：

```scala
scala> 8+5
res0: Int = 13
```

- 答案被命名为 **`res0`**，可以在以后使用这个名称：

```scala
scala> res0+7
res1: Int = 20
```

- 解释器**同时会显示结果的类型**（上例为 `Int`）。
- 解释器有 **Tab 补全**功能。

> [!note] 核心考点：Scala 严格说不是"解释器"
> 从技术上讲，Scala 程序**并不是一个解释器**。实际发生的是：**输入的内容被快速编译成字节码，然后这段字节码交给 Java 虚拟机执行**。
> 这个过程称作 **读取-求值-打印-循环，即 REPL**。
> 推论：REPL 里跑的是**真字节码**，性能行为与编译后一致；但这也意味着 REPL 里定义的东西有编译单元的边界（后面写脚本时会遇到）。

> [!tip] 复习建议
> 把 `:paste`（粘多行）、`:load`（加载文件）、`:quit`（退出）这几个 REPL 命令记牢，第 2 章之后的例子基本都要靠它们跑。

#### 1.2 声明值和变量

**自己定义名称**：

```scala
scala> val answer=8+5
answer: Int = 13
```

| 声明 | 语义 | 能否重赋值 |
|---|---|---|
| `val` | 定义的**值实际上是一个常量** | ❌ 无法改变它 |
| `var` | 声明**可变的变量** | ✅ |

- **不需要给出变量的类型**——类型由编译器推断。不过有时也可以显式指定：

```scala
scala> val greeting:String = null
greeting: String = null

scala> val greeting: Any="Hello"
greeting: Any = Hello
```

- **分号可以不用**，仅当一行代码中有多条语句时才需要使用。

> [!warning] 原文笔误（必须记住正确结论）
> 语料 1.2 节第 3 点写作「**鼓励使用 var**」。**这是明显笔误**——本节的整个上下文是"`val` 定义的值实际上是常量，无法改变它"，且函数式风格的核心是**不可变**。
> 正确结论：**鼓励使用 `val`**，只在确实需要可变状态时才用 `var`。
>
> 此外 REPL 示例中连续两次出现 `anwser=0`（应为 `answer`），报错信息是：
>
> ```scala
> scala> anwser=0
> <console>:12: error: not found: value anwser
> val $ires4 = anwser
> ```
>
> 报错原因是**拼错了变量名导致 `not found`**，而**不是**"`val 不能重新赋值"。
> 如果真写 `answer = 0`（名字正确），报错会是 `error: reassignment to val`。**这两个错误不要混淆。**

#### 1.3 常用类型

| 类别 | 类型 |
|---|---|
| **7 种数值类型** | `Byte`、`Char`、`Short`、`Int`、`Long`、`Float`、`Double` |
| **1 个布尔类型** | `Boolean` |

（本书在此处写"7 种数值类型 + 1 个 Boolean"，未把 `Unit` 计入"常用类型"。本书目录概览里常说的"9 种基本类型"即这 8 个再加 `Unit`。）

**与 Java 的根本差异**：

| 对比项 | Java | Scala |
|---|---|---|
| 类型本质 | 区分**基本类型**和**引用类型** | **这些类型是类**，Scala **并不区分**基本类型和引用类型 |
| 后果 | `int` 不能点方法 | **可以对数字直接执行方法** |
| 包装 | 需手工 `Integer` 装箱 | **不需要包装类型**；基本类型和包装类型之间的转换是**由 Scala 编译器完成**的 |

```scala
scala> 1.toString()
res2: String = 1
```

> [!note] 关键解析：为什么 `Int` 数组还是 `int[]`
> 编译器负责转换，所以**如果你创建一个 `Int` 的数组，最终在 VM 中得到的仍是一个 `int[]` 数组**。
> 即：**语法层面是对象，运行时层面没有装箱开销**。这是 Scala 能在保持"一切皆对象"的同时不牺牲 JVM 性能的关键。

**字符串的增强机制**：

- Scala 用底层的 **`java.lang.String`** 类表示字符串。
- 但通过 **`StringOps`** 类给字符串**追加了上百种操作**。例如 `intersect` 方法输出两个字符串**共通的一组字符**：

```scala
scala> "Hello".intersect("World")
// "Hello" 被隐式转换成 StringOps 对象
```

- 同类地，Scala 还提供 **`RichInt`、`RichDouble`、`RichChar`** 等，分别提供 `Int`、`Double`、`Char` 等不具备的简便方法。

> [!info] 这条线要一直牵到第 21 章
> `"Hello".intersect(...)` 之所以能工作，是因为 **`String` 被隐式转换成了 `StringOps`**。
> 这就是全书的伏笔：**隐式转换 让你"给一个 sealed/final 的类加上新方法"**——见第 21 章。

#### 1.4 算术和操作符重载

**核心结论**：**操作符都是方法**。

```scala
a + b
```

是如下方法调用的简写：

```scala
a.+(b)
```

`+` 是方法名，**Scala 并不介意对方法名中使用非字母或数字**。

**通用简写规则**：可以用 `a.方法(b)` 作为 `a 方法 b` 的等价写法：

```scala
1.to(10)     // 完整写法
1 to 10      // 简写
```

> [!warning] 易错点：Scala 没有 `++` / `--`
> Scala **并没有提供 `++` 或 `--` 操作符**，需要使用 `+= 1` 或 `-= 1`：`counter += 1`。
> **没实现的原因**：**无法简单实现一个名为 `++` 的方法**——因为 **`Int` 类是不可变的**，这样一个方法**并不能改变某个整数类型的值**。
> 对比：Java/C 里 `i++` 是"读-改-写"的语法糖，而 Scala 坚持"操作符=方法"，不可变类型上就实现不了。

**`BigInt` / `BigDecimal`**：可以使用常规方式使用那些数学操作符：

```scala
scala> val x: BigInt=1234
x: BigInt = 1234

scala> x*x*x
res2: scala.math.BigInt = 1879080904
```

在 Java 中，同样的操作需要写成 `x.multiply(x)...`。

- 另外，**Scala 允许自己定义操作符**（详见第 11 章）。

#### 1.5 调用函数和方法

**相比 Java，在 Scala 中使用数学函数更简单**——不需要从某个类调用它的静态方法：

```scala
scala> import scala.math._
import scala.math._

scala> min(3,4)
res5: Int = 3
```

| 要点 | 说明 |
|---|---|
| ① | 这些数学函数是在 **`scala.math._`** 中定义的 |
| ② | 使用 `scala.` 开头的包时**可以省去 `scala` 前缀**：`import math._` **等同于** `import scala.math._` |

**无参方法的调用约定**：不带参数的 Scala 方法**通常不使用圆括号**。例如 `StringOps` 类的 API 显示它有一个 **`distinct`** 方法，**不带 `()`**，其作用是**获取字符串中不重复的字符**：

```scala
"Hello".distinct
```

> [!note] 约定（影响代码风格）
> **空参方法省略括号**；只有**会修改对象状态**的方法才保留 `()`（如 `StringBuilder` 的一些方法）。
> 这条约定在调用 Java 类时会让你困惑——第 11 章会给出更完整的判别规则。

#### 1.6 apply 方法

**核心用法**：Scala 中通常都会使用**类似函数调用的语法**。例如，如果 `s` 是一个字符串，那么 **`s(i)` 就是该字符串的第 `i` 个字符**：

```scala
scala> "Hello"(4)  // 将产出 'o'
```

| 要点 | 说明 |
|---|---|
| 本质 | 可以把这种做法当做 **`()` 操作符的重载形式** |
| 背后 | 它背后使用一个 **`apply` 方法**，即上述例子等价于 **`"Hello".apply(4)`** |
| 工厂用途 | `BigInt("123456")` 可以产生一个新的对象，而**不用使用 `new BigInt("123456")`** |

> [!note] 核心考点
> **`apply` 是 Scala 最重要的"语法糖接口"**，第 6 章（伴生对象的 `apply` 工厂）和第 11 章（`apply` / `update` / `unapply`）都会回到这里。
> 记住它的三个角色：**① 取下标 `s(i)` ② 省 `new` 的工厂 ③ 函数调用 `f(x)` 本身**。

> [!info] 语料边界说明
> 本章语料（2325 字符）到 `1.6 apply 方法` 结束，**后续小节（如 Scaladoc 文档查阅等）在语料中缺失**，此处如实标注，不做补全。

---

### 第 2 章 控制结构和函数

> [!abstract] 本章主线
> 第 2 章的核心命题是 **「Scala 的控制结构几乎都有值」**：`if/else` 有值、`{}` 块有值、`for` 能 `yield` 出集合。
> 由此推导出一条实践原则：**少用循环、少用 `var`，多用表达式和高阶函数**。
> 后半章进入函数：默认参数、变长参数、`lazy val`、异常，以及一段"方法 vs 函数"的硬核辨析。

#### 2.1 条件表达式

**`if/else` 是有值的表达式**（与 Java 最大的区别）：

```scala
if (x > 0) 1 else -1
```

上述表达式的值是 `1` 或 `-1`，取决于 `x`。可以把它赋给变量：

```scala
val s = if (x>0) 1 else -1
```

等价于：

```scala
if (x>0) s=1 else s=-1
```

> [!note] 关键解析
> 在第二种写法中 **`s` 必须是 `var`**（因为要被重新赋值）。
> 这正是第 1 章"鼓励使用 `val`"的落点：**用 `if` 表达式直接初始化 `val`，比先声明 `var` 再分支赋值更符合 Scala 风格。**

**混合类型表达式**：

```scala
if (x>0) "positive" else -1
```

- 上述表达式的类型是**两个分支类型的公共超类型**。本例 `String` 与 `Int` 的公共类型是 **`Any`**。

**`else` 缺失的处理**——引入 `Unit`：

- 由于 Scala 中**每种表达式都应该有某种值**，如果 `else` 缺失了，需要引入一个 **`Unit`** 类，写作 `()`。

```scala
if (x>0) 1          // 不带 else 的 if 语句
// 等同于
if (x>0) 1 else ()
```

| 对比 | Java `void` | Scala `Unit` |
|---|---|---|
| 是否有值 | **没有值** | **有一个表示"无值"的值**，即 `()` |
| 定位 | 关键字 | 类型（类） |

> [!warning] 易错点：REPL 里换行会把 `else` 判成语法错误
> 这种写法：
>
> ```scala
> if (x>0) 1
> else if (x==0) 0 else -1
> ```
>
> **REPL 会先执行 `if (x>0) 1`，然后显示结果。后面见到 `else...`，会认为语法错误。**
> 想在 `else` 前换行，用花括号包住：
>
> ```scala
> if (x>0) { 1
> else if (x==0) 0 else -1
> }
> ```
>
> 实践建议：**直接在 REPL 里用 `:paste` 模式粘贴多行**，比手改括号更省事。

#### 2.2 语句终止

- **行尾的分号不用写**，单行中多个语句才需要分号。
- `if (n>0) {r=r; n=-1}` —— `n=-1` 后面也不需要分号，**有 `}` 隔开**。

#### 2.3 块表达式和赋值

**块有值**：`{}` 块包含一系列表达式，其结果也是一个表达式。**块中最后一个表达式的值就是块的值**。

```scala
var distance = {val dx=x-x0; val dy=y-y0; sqrt(dx*dy)}
```

`distance` 的值是 `sqrt(dx*dy)`。

> [!warning] 易错点：赋值动作本身没有值（是 `Unit`）
> 在 Scala 中，**赋值动作（`r = -1`）本身是没有值的，或者说它们的值是 `Unit` 类型**。
> 因此**别把赋值语句串接在一起**：
>
> ```scala
> x = y = 1     // y=1 的值是 ()，这样就会把一个 Unit 类型的值赋给 x
> ```
>
> 对比 Java：`x = y = 1` 是合法的链式赋值。**Scala 里这条会静默地把 `x` 变成 `Unit`，而不是报错**——非常隐蔽的坑。

#### 2.4 输入和输出

| 用途 | API |
|---|---|
| 输出 | `print()`、`println()` |
| 读取一行 | `readLine` |
| 读取数字/布尔/字符 | `readInt`、`readDouble`、`readByte` 等 |

REPL 交互：

```scala
scala> println("aa")
aa

scala> val name=readLine("your name: ")
your name: name: String = aa
```

> [!info] 版本提示（原文未提及，据 Scala 实际演进补充标注）
> 语料中的 `readLine`/`readInt` 是 **`scala.Console` 上的便捷方法**；在 Scala 2.11+ 中这些已被标记为废弃，推荐改用 **`scala.io.StdIn.readLine()` / `StdIn.readInt()`**。第 9 章的 `scala.io.Source` 是文件侧的现代替代。

#### 2.5 循环

**`while` / `do`**：与 Java 一样。

**`for`**：Scala **没有与 Java 一样的 `for(;;)` 循环结构**，它长这样：

```scala
for (i <- 1 to n)
  r = r * i
```

| 要点 | 说明 |
|---|---|
| ① `1 to n` | 这个调用返回**数字 1 到数字 n**（含 n） |
| ② `for (i <- 表达式)` | 让变量 `i` 遍历 `<-` 右边表达式的**所有值**。`i` **并没有提前指定**，其类型是**集合的元素类型** |
| 作用域 | 循环变量的作用域**一直持续到循环结束** |

**`until` vs `to`**：遍历字符串或数组时通常需要使用**从 0 到 n-1 的区间**，这时用 `until` 方法而不是 `to`。**`until` 返回一个并不包含上限的区间**。

```scala
var s = "Hello"
var sum = 0
for (i <- 0 until s.length)
  sum += s(i)
// i 的最后一个值是 s.length - 1
```

> [!warning] 原文笔误
> 语料此处两次把 **`until` 写成 `util`**（`for (i <- 0 util s.length)`、「util 方法返回一个并不包含上限的区间」）。
> 正确方法名是 **`until`**。`util` 不是 Scala 的方法名（`scala.util` 是包名）。

> [!note] 核心考点：为什么 Scala 不常用循环
> Scala 中**对循环的使用并没有那么频繁**。通常可以通过**对序列中的所有值应用某个函数**的方式来处理它们，而完成这项工作**只需要一次方法调用即可**。
> 这就是第 12、13 章的伏笔：`map / filter / reduce` 取代手写 `for`。

**没有 `break` / `continue`** —— Scala **并没有提供 `break` 或 `continue` 语句退出循环**。三种替代方案：

| 方案 | 做法 |
|---|---|
| ① | 使用 **`Boolean` 控制变量** |
| ② | 使用**嵌套函数**，从函数中 `return` |
| ③ | 使用 **`Breaks` 对象中的 `break`** |

方案 ③ 代码：

```scala
import scala.util.control.Breaks._
breakable {
  for (...) {
    if (...) break;   // 退出 breakable 块
  }
}
```

> [!note] 关键解析：`break` 的实现原理
> `break` 并**不是语言特性**，而是 **抛异常 + `breakable` 捕获**实现的一个库函数。
> 所以 `break` **只能退出最内层包裹它的 `breakable` 块**。这是它和 Java `break` 的本质区别。

#### 2.6 高级 for 循环和 for 推导式

**① 多个生成器**——以 `变量 <- 表达式` 的形式提供多个，用分号隔开：

```scala
for (i <- 1 to 2; j <- 1 to 2) print (100*i+j)
// 101 102 201 202
```

**② 守卫**——每个生成器都可以带一个守卫，是**以 `if` 开头的 Boolean 表达式**：

```scala
for (i <- 1 to 3; j <- 1 to 3 if i != j) print(10*i+j)
// 注意：if 之前没有分号
```

**③ 循环中定义变量**——可以使用任意多的定义，引入可以在循环中使用的变量：

```scala
for (i <- 1 to 3; from = 4-i; j <- from to 3) print(10*i+j)
```

**④ `for` 推导式（for comprehension）**——如果 `for` 循环体**以 `yield` 开始**，则该循环会**构造出一个集合**，每次迭代生成集合中的一个值：

```scala
for (i <- 1 to 10) yield i % 3
```

> [!note] 核心考点：`yield` 出的集合类型由**第一个生成器**决定
> **`for` 推导式生成的集合与它的第一个生成器是类型兼容的**。语料给了对照实验：
>
> ```scala
> for (c <- "Hello"; i <- 0 to 1) yield (c+i).toChar
> // 生成 "HIeflmlmop"（第一个生成器是 String → 结果是 String）
>
> for ( i <- 0 to 1; c <- "Hello") yield (c+i).toChar
> // 生成 Vector {'H', 'e', 'l', 'o'...}（第一个生成器是 Range → 结果是 Vector）
> ```
>
> **换一下生成器顺序，结果类型就变了**。这是最容易踩的坑，也是第 13 章集合框架"同一操作在不同集合上返回不同类型"的预演。

**⑤ 花括号写法**——可以将生成器、守卫和定义包含在花括号当中，以换行而不是分号隔开：

```scala
for { i <- 1 to 3
      from = 4-i
      j <- from to 3
    }
```

> [!tip] 实践建议
> 一旦生成器超过 2 个、或带守卫，就用**花括号写法**。分号写法在 `if` 守卫处极易出错（守卫前**不能**加分号，生成器之间**必须**加分号——这两条规则不一致）。

#### 2.7 函数

**方法 vs 函数的定位**：Scala **除了方法外还支持函数**。**方法对对象进行操作，函数不是。**

**定义函数**——需要给出函数的名称、参数和函数体：

```scala
def abs(x: Double) = if (x>0) x else -x
```

| 规则 | 说明 |
|---|---|
| 参数类型 | **必须给出所有参数的类型** |
| 返回类型 | **只要函数不是递归的，就不需要指定**；Scala **通过 `=` 符号右侧的表达式的类型推断出返回类型** |
| 多表达式体 | 用代码块，**块中最后一个表达式的值就是函数的返回值** |

```scala
def fac(n: Int) = {
  var r = 1
  for (i <- 1 to n)
    r = r * i
  r
}
```

- **不需要 `return` 语句**，不过也可以使用。

> [!warning] 易错点：递归函数必须写返回类型
> ```scala
> def fac(n: Int): Int = if (n<=0) 1 else n * fac(n-1)
> ```
> **如果没有返回类型，Scala 编译器无法校验 `n * fac(n-1)` 的类型是 `Int`。**
> 这是 Scala 类型推断的经典边界：**推断只在"定义点之前已经完整知道的信息"范围内进行，递归调用自身时该信息还不存在。**

#### 2.8 默认参数和带名参数

```scala
def decorate(str: String, left: String = "[", right: String = "]") = left + str + right
```

| 调用方式 | 结果 |
|---|---|
| `decorate("Hello")` | 使用默认值 |
| `decorate("Hello", "<<", ">>")` | 不使用默认值 |
| `decorate("Hello", ">>>[")` | **默认参数从后往前逐个应用** → `>>>[Hello]` |
| `decorate(left="<<<", str="Hello", right=">>>")` | **带参数名并不需要和参数列表一致** |
| `decorate("Hello", right="]<<<")` | 混用，等价于 `decorate("Hello", "[", "]<<<")` |

> [!note] 混用规则（必记）
> 可以混用未命名参数和带名称参数，**只要那些未命名的参数是排在前面的即可**。

#### 2.9 变长参数

**定义**：

```scala
def sum(args: Int*) = {
  for (arg <- args) print(arg)
}
```

可以用任意多的参数调用：`sum(1, 4, 5, 6)`。

> [!warning] 易错点：不能直接把区间传给变长参数
> 如果 `sum` 函数被调用时传入的是**单个参数**，那么该参数必须是**单个整数**，而**不是一个整数区间**：
>
> ```scala
> val s = sum(1 to 5)      // 错误
> val s = sum(1 to 5: _*)  // 正确：将 1 to 5 当做参数序列处理
> ```
>
> **`:_*` 这个符号组合要默写下来**——它的含义是"把这个序列**展开**成参数序列"，而不是当成一个参数。

**递归定义中的应用**：

```scala
def recursiveSum(args: Int*): Int = {
  if (args.length == 0)
    0
  else
    args.head + recursiveSum(args.tail: _*)
}
```

- 注意这里 `args` 的实际类型是 **`Seq[Int]`**，所以才有 `.head` / `.tail` / `.length`。

#### 2.10 过程

**过程（procedure）**：Scala 对于**不返回值的函数**有特殊表示法。如果**函数体包含在花括号当中但没有前面的 `=`**，那么**返回类型就是 `Unit`**。这样的函数被称为**过程**。

```scala
def box(s: String) {
  print(s)
}
```

或显式写成：

```scala
def box(s: String): Unit = {
  print(s)
}
```

> [!warning] 易错点：漏写 `=` 是最隐蔽的 bug
> `def box(s: String) { print(s) }` 少了 `=` 就变成过程，返回 `Unit`。
> **编译器不会报错**（Scala 2 中仅给出 deprecation 警告），但调用方拿不到返回值。
> 现代 Scala 风格：**永远写 `=`**，需要 `Unit` 就显式写 `: Unit =`。

#### 18.8.1 方法和函数的区别

> [!info] 编号说明
> 语料把这一节编号为 **`18.8.1`**，但内容出现在第 2 章语料中（紧接 2.10 过程之后）。此处**保留原文编号**并放在第 2 章下，因为它是 2.7「函数」的延伸。第 18 章条目下不再重复。

**① 方法不能作为最终表达式，函数可以**：

```scala
scala> def m(x: Int) = 2*x
m: (x: Int)Int

scala> val f = (x: Int) => 2*x
f: Int => Int = <function1>

scala> m
<console>:9: error: missing arguments for method m;
follow this method with `_' if you want to treat it as a partially applied function
              m
              ^

scala> f
res9: Int => Int = <function1>
```

**② 无参方法可以作为最终表达式出现**——其实这属于**方法调用**，Scala 规定无参函数的调用可以省略括号：

```scala
scala> def m1() = 1+2
m1: ()Int

scala> m1
res10: Int = 3
```

**③ 参数列表对于方法是可选的，对函数是强制的**：

```scala
scala> def m2 = 100;     // 方法可以没有参数列表
m2: Int

scala> def m3() = 100    // 方法可以有一个空的参数列表
m3: ()Int

scala> var f1 =  => 100  // 函数必须有参数列表，否则报错
<console>:1: error: illegal start of simple expression
       var f1 =  => 100
                 ^

scala> var f2 = () => 100   // 函数也可以有一个空的参数列表
f2: () => Int = <function0>
```

**④⑤ 方法名意味着方法调用，函数名只代表函数自身**：

```scala
scala> f2          // 得到函数自身，不会发生函数调用
res13: () => Int = <function0>

scala> f2()        // 调用函数
res14: Int = 100
```

**⑥ 为什么在函数出现的地方可以提供一个方法 —— ETA expansion**：

```scala
scala> myList.map((x) => 2*x)
res15: List[Int] = List(6, 112, 2, 8, 144)

scala> myList.map(m4)     // 传方法，正常运行
res17: List[Int] = List(9, 168, 3, 12, 216)
```

> [!note] 核心考点
> **如果期望出现函数的地方我们提供了一个方法，该方法就会自动被转换成函数。该行为被称为 ETA expansion。**

**⑦ 如何强制把一个方法变成函数**——在方法名后加 `_`：

```scala
scala> val f4 = m4 _
f4: Int => Int = <function1>

scala> f4(2)
res20: Int = 6
```

**方法与函数对照表**：

| 维度 | 方法（`def`） | 函数（`val f = ...`） |
|---|---|---|
| 归属 | 操作对象 | 独立值 |
| 能否作为最终表达式 | **不能**（带参） | **能** |
| 参数列表 | **可选**（可无，可空 `()`） | **强制**（可为空 `() => ...`） |
| 名字的语义 | 写名字 = **调用它** | 写名字 = **函数自身**，要调用须加 `()` |
| 传给 `map/filter` | 自动 **ETA expansion** 成函数 | 本来就是函数 |

#### 2.11 懒值

当 `val` 被声明为 **`lazy`** 时，**它的初始化将被推迟，直到首次对它取值**：

```scala
lazy val words = scala.io.Source.fromFile("/usr/share/dict/words").mkString
```

- 如果**程序从不访问 `words`，那么文件也不会被打开**。
- 用途：**对开销比较大的初始化语句十分有用**；还可以应对**循环依赖**等初始化问题。

**三种定义方式的取值时机对比（必背）**：

```scala
// 在 words 被定义时即被取值
val words = scala.io.Source.fromFile("/usr/share/dict/words").mkString

// 在 words 首次使用时取值（且只算一次）
lazy val words = scala.io.Source.fromFile("/usr/share/dict/words").mkString

// 在每一次 words 被使用时取值
def words = scala.io.Source.fromFile("/usr/share/dict/words").mkString
```

> [!question] 自测：三者区别？
> `val` = 定义时算一次；`lazy val` = 首次用时算一次（之后缓存）；`def` = **每次调用都重算**。
> 注意 `lazy val` 有**线程安全开销**（双重检查锁），Hot path 上不要滥用。

#### 2.12 异常

**与 Java 的差异**：

| 对比项 | Java | Scala |
|---|---|---|
| 异常类型 | 抛出的异常必须是 `Throwable` 的子类 | **同**（都必须是 `Throwable` 子类） |
| 受检异常 | 有 checked exception，`throws` 声明 | **Scala 没有受检异常**，**不需要声明说函数或方法可能会抛出某种异常** |

**`throw` 的类型是 `Nothing`**——这在 `if/else` 表达式中很有用。**如果一个分支的类型是 `Nothing`，那么 `if/else` 表达式的类型就是另一个分支的类型**：

```scala
if (x >= 0) {
  sqrt(x)
} else throw new IllegalArgumentException()
```

- 第一个分支类型是 `Double`，第二个分支类型是 `Nothing`。

> [!warning] 原文笔误（此处结论写反了）
> 语料写「因此 if/else 类型就是 **Nothing**」——**这是错的**。
> 正确结论：**`if/else` 表达式的类型是 `Double`**（即"另一个分支的类型"）。
> 这正是 `Nothing` 作为**所有类型的子类型**（bottom type）的意义：它不干扰公共超类型的计算。
> 若按语料所说类型是 `Nothing`，那么这段代码就无法赋给 `Double` 变量了，与本节前文"类型是另一个分支类型"自相矛盾。

**捕获异常用的是模式匹配语法**：

```scala
try {
  ...
} catch {
  case _: MalformedURLException => println("xxx")
  case ex: IOException => ex.printStackTrace()
}
```

- 如果**不需要使用捕获的异常对象，可以使用 `_` 来替代变量名**。

**`try/finally` 释放资源**：

```scala
var in = new URL("http://xxx").openStream()
try {
  process(in)
} finally {
  in.close()
}
```

**组合使用**：`try {...} catch {...} finally {...}`

> [!note] 关键解析
> Scala 的 `catch` 块**不是 Java 的 `catch(E e)` 语法，而是一个偏函数字面量**——所以它天然支持第 14 章的 **模式匹配**、守卫、类型模式。
> 反过来，`try/catch` 也**返回一个值**（同 `if`），可以写成 `val x = try {...} catch {...}`。

---

### 第 3 章 数组相关操作

> [!abstract] 本章主线
> 三个递进层次：**定长 `Array` → 变长 `ArrayBuffer` → 转换与算法**。
> 贯穿全章的原则是 **Scala 里"转换"默认不修改原集合，而是产生新集合**（与 Java 的 `Collections.sort` 就地排序形成鲜明对比）。

> [!info] 编号说明
> 语料从 `3.5 常用算法` 直接跳到 `3.7 多维数组`，**没有 3.6**。如实标注原文缺口，不做补全。

#### 3.1 定长数组

长度不变的数组，使用 Scala 中的 **`Array`**：

```scala
// 10 个整数的数组，所有元素初始化为 0
val nums = new Array[Int](10)

// 长度为 2 的 Array[String]，使用 s(0) 而不是 s[0] 访问元素
val s = Array("Hello", "World")
```

- **在 JVM 中，Scala 的 `Array` 以 Java 数组方式实现**，不同类型对应 Java 中不同类型的数组。

> [!warning] 原文笔误 + 关键考点：下标用 `()` 不是 `[]`
> 语料写的是 `val s = new Array("Heloo", "WOlrd");` —— **两处问题**：
> ① `new Array(...)` 少了类型参数，正确写法是 **`Array("Hello", "World")`**（走 `apply` 工厂，不用 `new`；用了 `new` 就必须写 `new Array[String](2)`）；
> ② 字符串拼写有误（`Heloo` / `WOlrd`）。
> **真正要记住的结论**：**Scala 用 `s(0)` 访问元素，不是 `s[0]`**——因为 `s(i)` 就是 `s.apply(i)`（回看 1.6 节）。

#### 3.2 变长数组：数组缓冲

| 语言 | 变长数组 |
|---|---|
| Java | `ArrayList` |
| Scala | **`ArrayBuffer`** |

```scala
import scala.collection.mutable.ArrayBuffer

val b = ArrayBuffer[Int]()   // 一个空的数组缓冲，准备存放整数

b += 1                       // 用 += 在尾端添加元素
b += (1, 2, 3, 4)            // 此时 b 为 1 1 2 3 4（在尾端添加多个元素，以括号包起来）
b ++= Array(8, 13, 21)       // 用 ++= 追加任何集合
b.trimEnd(5)                 // 移除最后 5 个元素 → 此时 b 为 1 1 2
```

**性能要点**：

- **在数组尾端添加或移除元素是一个高效的操作**（均摊 O(1)）。
- 可以在任意位置插入或移除元素，但**这并不高效**——**所有在那个位置之后的元素都必须被平移**（O(n)）。

```scala
b.insert(2, 6)        // 在下标 2 之前插入 → 1 1 6 2
b.insert(2, 7, 8, 9)  // 插入任意多元素
b.remove(2)           // 删除下标 2 的元素
b.remove(2, 3)        // 从下标 2 开始删除 3 个元素
```

**Array ↔ ArrayBuffer 互转**：

- 有时需要构建一个 `Array`，但**不知道最终要装多少元素**。此时先构建一个**数组缓冲**，最后调用 `b.toArray`。
- 反过来，**`a.toBuffer`** 可以将一个数组转换为数组缓冲。

#### 3.3 遍历数组和数组缓冲

**统一性**：在 Java 中，数组和数组列表语法不同。**Scala 更统一，可以使用相同的代码处理这两种数据结构**。

```scala
for (i <- 0 until a.length)
  println(i + ": " + a(i))
// 变量 i 的取值从 0 到 a.length - 1
```

| 要点 | 说明 |
|---|---|
| `until` 的来源 | 是 **`RichInt`** 的用法，返回**所有小于（但不包括）上限**的数字 |
| 本质 | `0 until 10` 实际上是一个方法调用 **`0.until(10)`** |
| 步长遍历 | `0 until (a.length, 2)` —— 每两个元素取一条 |
| 反向遍历 | `(0 until a.length).reverse` —— 从数组尾端开始 |

> [!note] 核心考点
> `until` 属于 `RichInt`，是第 1 章"**Scala 通过 `RichInt`/`StringOps` 给基础类型追加方法**"的具体兑现。
> `1 to n` 与 `1 until n` 的区别只有一个字：**`to` 含上限，`until` 不含上限**。

#### 3.4 数组转换

**核心原则**：从一个数组（或数组缓冲）出发进行转换，**这些转换不会修改原始数组，而是产生一个全新的数组**。

```scala
val a = Array(2, 3, 5, 7, 11)
val result = for (elem <- a) yield 2 * elem
// 结果 4 6 10 14 22
```

> [!note] 关键结论（承接 2.6 节）
> **`for(...) yield` 创造了一个类型与原始集合类型相同的新集合**：
> **如果是数组得到数组，如果是数组缓冲得到数组缓冲**。
> 这正好补完了 2.6 节"结果类型由第一个生成器决定"的规则——当只有一个生成器时，结果类型 = 源集合类型。

**带守卫的转换**：

```scala
for (elem <- a if elem % 2 == 0) yield 2 * elem
```

**实战：移除除第一个负数之外的所有负数**

方案一（**传统做法，不推荐**）——遇到第一个负数时置一个标记，然后移除后续出现的负数元素：

```scala
var first = true
var n = a.length
var i = 0
while (i < n) {
  if (a(i) >= 0) i += 1
  else {
    if (first) { first = false; i += 1 }
    else { a.remove(i); n -= 1 }
  }
}
```

> [!warning] 为什么不推荐方案一
> **从数组缓冲中移除元素并不高效**（每次 `remove` 都要平移后面的元素，整体 O(n²)）。
> **把非负数值拷贝到前端要好得多。**

方案二（**推荐**）——先收集需要保留的下标，再将元素移到该去的位置并截断末尾：

```scala
var first = true
val indexes = for (i <- 0 until a.length if first || a(i) >= 0) yield {
  if (a(i) < 0) first = false
  i
}
for (j <- 0 until indexes.length) a(j) = a(indexes(j))
a.trimEnd(a.length - indexes.length)
```

> [!warning] 原文笔误：变量名前后不一致
> 语料先写 `var indexs = ...`，紧接着下一行写成 `indexes.length` / `indexes(j)`。
> **同一个变量两个名字**，正确写法应统一为 **`indexes`**。
> 另外这里的 `indexes` 是 `val`（不可变引用），语料写 `var indexs` 也应改为 **`val indexes`**。

> [!question] 自测：为什么方案二更快？
> 方案二全程只在**尾端**做 `trimEnd`，中间只做 O(n) 的搬移，**没有任何一次中间位置 `remove`**。把 O(n²) 降为 O(n)。

#### 3.5 常用算法

| 操作 | 代码 | 说明 |
|---|---|---|
| 求和 | `Array(1,7,2,9).sum` | **对 `ArrayBuffer` 同样适用** |
| 最大/最小 | `ArrayBuffer("Mary","had","a").max` | `min` / `max` 输出数组或数组缓冲中最小/最大的元素 |

- **要使用 `sum` 方法，元素类型必须是数值类型**：要么是整型，要么是浮点或 `BigInteger`。
- 对于 `min`、`max`，元素类型必须支持比较操作——**包括数字、字符串以及其他带有 `Ordered` 特质的类型**。

**排序（两类，别混）**：

```scala
// ① 返回新集合，不修改原集合；Array 和 ArrayBuffer 都能用
val b = ArrayBuffer(1, 7, 2, 9)
val bSorted = b.sorted            // b 没有被改变

// ② 就地排序，只能用于 Array，不能对数组缓冲排序
val a = Array(1, 7, 2, 9)
scala.util.Sorting.quickSort(a)   // 直接对数组 a 排序
```

> [!warning] 原文笔误：排序方向和结果注释自相矛盾
> 语料写 `val bSorted = b.sortWith(_>_)`，注释却说 `bSorted` 是 **`ArrayBuffer(1,2,7,9)`**（升序）。
> **`_ > _` 是降序比较器，结果应是 `ArrayBuffer(9,7,2,1)`**。
> 两处只能对一处：要么比较器写成 `_ < _`，要么注释写成降序。**原文矛盾，如实标注。**

**`mkString` 输出**：想要显示数组或数组缓冲的内容，用 `mkString`，它允许指定元素之间的分隔符；另一重载版本可指定**前缀和后缀**。

```scala
a.mkString(" and ")        // 输出 1 and 2 and 7 and 9
a.mkString("<", ",", ">")  // 输出 <1,2,7,9>
```

| 调用 | 结果 |
|---|---|
| `a.toString`（Array） | **调用了 Java 的 `toString`，打印 `"[I@b73e5"`** —— 毫无用处 |
| `b.toString`（ArrayBuffer） | 走 Scala 的 `toString`，可读 |

> [!note] 记忆锚点
> **`Array` 的 `toString` 是 Java 的（打印 `[I@哈希`），`ArrayBuffer` 的是 Scala 的**。
> 想在 Array 上得到可读输出，**必须显式用 `mkString`**（或用 `a.toSeq` 包一层）。这个坑几乎每个 Scala 新手都踩过。

#### 3.7 多维数组

**实现**：和 Java 一样，多维数组是**通过数组的数组**实现的。`Double` 的二维数组类型为 **`Array[Array[Double]]`**。

```scala
// 三行四列
val matrix = Array.ofDim[Double](3, 4)

// 访问其中元素
matrix(row)(column) = 42
```

**不规则数组**（每一行长度不相同）：

```scala
val triangle = new Array[Array[Int]](10)
for (i <- 0 until triangle.length)
  triangle(i) = new Array[Int](i + 1)
```

> [!warning] 原文笔误
> 语料写 `val matrix = Array.ofDim([Double](3,4))` —— **`ofDim` 用的是方括号类型参数，不是圆括号**。
> 正确写法：**`Array.ofDim[Double](3, 4)`**。
> 同理 `Array[Array[Int]](10)` 作为构造应写成 **`new Array[Array[Int]](10)`**（不带 `new` 的 `Array[Array[Int]](10)` 会被理解为"用元素 10 构造一个嵌套数组"，语义完全不同）。

#### 3.8 与 Java 互操作

**前提**：由于 **Scala 数组是用 Java 数组实现的**，可以在 Java 和 Scala 之间来回传递。

**机制**：引入 **`scala.collection.JavaConversions`** 里的**隐式转换方法**，就可以在代码中使用 Scala 数组缓冲，**在调用 Java 方法时这些对象会被自动包装成 Java 列表**。

**Scala → Java**（以 `java.lang.ProcessBuilder` 为例，它有一个 `List<String>` 参数的构造器）：

```scala
import scala.collection.JavaConversions.bufferAsJavaList
import scala.collection.mutable.ArrayBuffer

val command = ArrayBuffer("ls", "-al", "/home/cay")
val pb = new ProcessBuilder(command)   // 从 Scala 到 Java 的转换
// Scala 数组缓冲被包装成一个实现了 java.util.List 接口的 Java 对象
```

**Java → Scala**：当 Java 方法返回 `java.util.List` 时，可以让它转换成 Scala 缓冲：

```scala
import scala.collection.JavaConversions.asScalaBuffer
import scala.collection.mutable.Buffer

val cmd: Buffer[String] = pb.command()   // Java 到 Scala 的转换
// 不能使用 ArrayBuffer，包装起来的对象仅能保证是个 Buffer
```

- `cmd == command` 返回 **`true`**（包装是**视图**，底层是同一个对象，不是拷贝）。

> [!warning] 原文笔误 + 知识点
> 语料写 `import import scala.collection...` —— **重复了 `import` 关键字**，正确应为一个 `import`。
> 另外注意：**`JavaConversions` 在 Scala 2.13 中已被废弃**，现代写法是 `scala.jdk.CollectionConverters._` + `xxx.asJava` / `xxx.asScala`（**显式调用，不再隐式**）。原因是隐式全局转换容易引起歧义。

---

### 第 4 章 映射和元组

> [!abstract] 本章主线
> 两件事：**`Map` 的构造/查询/更新/迭代/排序**（4.1-4.6）+ **元组与 `zip` 拉链**（4.7-4.8）。
> 核心心法：**映射 = 对偶（pair）的集合；对偶 = 最简单的元组**。理解了这一句，`zip`、`toMap`、模式匹配取元组就全通了。

#### 4.1 构造映射

```scala
val scores = Map("Alice" -> 10, "Bob" -> 3, "Cindy" -> 8)
```

- 上述代码构造出一个**不可变的 `Map[String, Int]`**，其值不能改变。
- 如果想要**可变**的映射：

```scala
var scores = scala.collection.mutable.Map("Alice" -> 10, "Bob" -> 3, "Cindy" -> 8)
```

- 想从**空映射**开始，需要选定一个映射实现并给出类型参数：

```scala
val scores = new scala.collection.mutable.HashMap[String, Int]
```

> [!note] 核心考点：映射是对偶的集合
> Scala 中，**映射是对偶的集合**。**对偶是两个值构成的组，这两个值并不一定是同一个类型**，比如 `("Alice", 10)`。
> **`->` 操作符创建对偶**：`"Alice" -> 10` 产出的值是 **`("Alice", 10)`**。
> （`->` 的实现是 `Predef` 里对 `Any` 的隐式类 `ArrowAssoc`，最终调用 `->` 方法返回二元组。）

另一种定义方式：

```scala
val scores = Map(("Alice", 10), ("Bob", 3), ("Cindy", 8))
```

> [!note] 关键解析
> 两种写法**完全等价**。区别在于可读性与意图：**`->` 强调"键值映射"，`(k, v)` 强调"对偶集合"**。
> 语料原文一句"区别在于通常的函数计算值，而映射只是做查询"表述含糊——**本意是**：函数会**计算**，`Map` 只做**查表**，所以 `Map` 可以用不可变的对偶集合直接表达。

> [!warning] 原文笔误
> 语料 4.1 的示例中 `"Bod" -> 3` 应为 **`"Bob" -> 3`**（拼写错误，4.2 节及后续均写作 `Bob`）。

#### 4.2 获取映射中的值

```scala
val bobsScore = scores("Bob")   // 类似于 Java 中的 scores.get("Bob")
```

> [!warning] 易错点：`scores(key)` 找不到键会**抛异常**
> **如果映射并不包含请求中使用的键，则会抛出异常**（Java 的 `get` 返回 `null`，Scala 抛 `NoSuchElementException`）。
> 这在 Scala 里是刻意设计——**鼓励你显式处理缺失情况**。

三种写法对比（**必背**）：

| 写法 | 代码 | 适用 |
|---|---|---|
| 先检查 | `val bobsScore = if (scores.contains("Bob")) scores("Bob") else 0` | 啰嗦 |
| **快捷写法（推荐）** | `val bobScore = scores.getOrElse("Bob", 0)` | 有默认值时 |
| 直接 `apply` | `scores("Bob")` | 确定键一定存在 |

> [!info] 延伸（原文未展开，第 14 章正式讲）
> 现代 Scala 更推荐 `scores.get("Bob")` 返回 **`Option[Int]`**（`Some` / `None`），再用 `getOrElse` / `match` / `for` 处理。见第 14 章 **模式匹配** 与 **样例类** 章节的 `Option` 部分。

#### 4.3 更新映射中的值

**可变映射**——在 `=` 号左侧使用 `()`：

```scala
scores("Bob") = 10      // 更新 Bob 对应的值
scores("Fred") = 7      // 增加新的键/值对偶到 scores

scores += ("Bob" -> 10, "Fred" -> 7)   // 用 += 添加多个关系
scores -= "Alice"                       // 用 -= 移除某个键和对应的值
```

**不可变映射**——无法更新，但可以**获取一个包含所需更新的新映射**：

```scala
val newScore = scores + ("Bob" -> 10, "Fred" -> 7)   // 更新过的新映射
// newScore 包含与 scores 相同的映射关系，此外 "Bob" 被更新，"Fred" 被添加进来

scores = scores - "Alice"   // 获取一个去掉该键的新映射（注意 scores 本身须是 var）
```

> [!note] 关键解析：为什么不可变映射也"效率不低"
> **老的和新的映射共享大部分结构**（之所以可行，是因为它们**不可变**），因此这种方式创建映射**效率不低**。
> 这叫 **持久化数据结构（persistent data structure）/ 结构共享**，底层是 **Hash Array Mapped Trie**——每次"修改"只复制路径上的 O(log n) 个节点。第 13 章讲 `Vector` 时会回到这个思想。

#### 4.4 迭代映射

```scala
for ((k, v) <- 映射) 处理 k 和 v        // 遍历所有键/值对偶
for (v <- scores.values) println(v)     // 只访问值；values 返回一个 iterator
```

- 如果只需要访问键或值，可以用**类似 Java 的 `keySet` 和 `values` 方法**。
- **反转映射**（交换键和值的位置）：

```scala
for ((k, v) <- 映射) yield (v, k)
```

> [!note] 关键解析
> `for ((k, v) <- 映射)` 之所以能写，是因为**循环变量那里其实是一个模式**（元组模式），不是普通变量。这正是第 14 章 **模式匹配** 在 `for` 中的应用。

#### 4.5 已排序映射

**选型**：操作映射时需要选定一个实现——**一个哈希表或一个平衡树**。

| 场景 | 选择 | 代码 |
|---|---|---|
| 默认 | **哈希表**（Scala 默认给的就是哈希表） | `Map(...)` |
| 键没有好的哈希函数 / **需要顺序访问所有键** | **树形映射** | `scala.collection.immutable.SortedMap(...)` |
| **按插入顺序**访问所有键 | **`LinkedHashMap`** | `scala.collection.mutable.LinkedHashMap(...)` |

```scala
val scores = scala.collection.immutable.SortedMap("Alice" -> 10, "Fred" -> 7, "Bob" -> 3)
val months = scala.collection.mutable.LinkedHashMap("Alice" -> 10, "Fred" -> 7, "Bob" -> 3)
```

> [!warning] 原文笔误 + 版本信息
> ① 语料写 **`scala.collections.immutable.SortedMap`** —— 包名是 **`scala.collection`**（单数），没有 `collections`。
> ② **「Scala (2.9) 并没有可变的树形映射」** —— 这是 **Scala 2.9 时代**的结论，语料明确标注了版本。现代 Scala 有 `mutable.TreeMap`，此结论**已过期**。

#### 4.6 与 Java 的互操作

**Java Map → Scala Map**：只需要增加如下引用语句，**然后通过指定 Scala 映射类型来触发转换**：

```scala
import scala.collection.JavaConversions.mapAsScalaMap

val scores: scala.collection.mutable.Map[String, Int] = new java.util.TreeMap[String, Int]
```

- 这对**需要操作 Scala 并未提供的可变树形映射**的情况很有用（呼应 4.5）。
- 还可以得到从 **`java.util.Properties` 到 `Map[String, String]`** 的转换：

```scala
import scala.collection.JavaConversions.mapAsScalaMap
val props: scala.collection.mutable.Map[String, String] = System.getProperties()
```

**Scala Map → Java Map**（把 Scala 映射传给预期 Java 映射的方法），提供**相反的隐式转换**即可：

```scala
import scala.collection.JavaConversions.mapAsJavaMap
import java.awt.font.TextAttribute._

val attrs = Map(FAMILY -> "Serif", SIZE -> 12)   // Scala 映射
val font = new java.awt.Font(attrs)              // 该方法预期一个 Java 映射
```

> [!warning] 原文笔误（三处，务必看清）
> ① 语料把包名写成 **`JavaCollections`**，正确是 **`JavaConversions`**（4.6 全节 3 处均错）。
> ② 4.6 第 2 段标题是"Scala → Java"，却写 `import ...mapAsScalaMap` —— **应为 `mapAsJavaMap`**。
> ③ `System.getProperties()` 赋给 `Map[String, Int]` —— **类型不匹配**，应为 `Map[String, String]`，原文此处类型参数写错。
>
> 补充：同 3.8 节，**`JavaConversions` 在 Scala 2.13 后废弃**，改用 `scala.jdk.CollectionConverters._` 的显式 `.asScala` / `.asJava`。

#### 4.7 元组

**定义**：映射是键/值对偶的集合。**对偶是元组（tuple）的最简单形态——元组是不同类型的值的聚集**。元组的值是通过将单个的值包含在圆括号中构成的：

```scala
(1, 3.14, "Fred")   // 类型为 Tuple3[Int, Double, java.lang.String]
```

**访问组元**：

```scala
val t = (1, 3.14, "Fred")

val second = t._2    // 将 second 设为 3.14
val second = t _2    // 等价写法，有个空格
```

> [!warning] 易错点：元组下标从 **1** 开始，不是 0
> **元组从 1 开始，而不是 0**。即 `_1`、`_2`、`_3`。
> 这是 Scala 从 ML/Haskell 家族继承的约定，与数组/列表的 `0` 起始不一致，**极易记错**。

**用模式匹配获取组元**：

```scala
val (first, second, third) = t   // first=1, second=3.14, third="Fred"
val (first, second, _) = t       // 不需要的部件位置用 _
```

**典型用途**：元组用于**函数需要返回不止一个值**的情况。例如 `StringOps` 的 `partition` 方法返回**一对字符串**，分别包含满足和不满足某条件的字符：

```scala
"New York".partition(_.isUpper)   // 输出对偶 ("NY", "ew ork")
```

#### 4.8 拉链操作

**动机**：使用元组的原因之一是把多个值绑在一起，以便它们能够被一起处理，这通常可以用 **`zip`** 方法完成。

```scala
val symbols = Array("<", "-", ">")
val counts  = Array(2, 10, 2)
val pairs   = symbols.zip(counts)
// 输出对偶的数组：Array(("<", 2), ("-", 10), (">", 2))

for ((s, n) <- pairs) Console.print(s * n)
// 打印 <<---------->>
```

- `zip` 的结果长度 = **两个集合较短的那个**（多余元素被丢弃）。
- **`toMap`** 可将对偶的集合转换成映射。如果有一个键的集合和一个与之平行的值的集合：

```scala
keys.zip(values).toMap
```

> [!warning] 原文笔误
> 语料写 `val pairs = sysmbols.zip(counts)` —— 变量名 **`symbols`** 被拼成 **`sysmbols`**（多了一个 `s`）。
> 另外 `for ((s, n) <- pairs) Console.print(s * n)` 的输出，语料写作 `<<--------------->>`（15 个 `-`）。
> 按 `counts` 为 `10` 计算，`-` 应为 **10 个**（`"-" * 10`），**与语料注释不符，原文矛盾，如实标注**。

> [!question] 自测：本章三个"集合转换"API
> `zip`（两列合成对偶数组）→ `toMap`（对偶集合转 Map）→ `partition`（按谓词一分为二）。
> 能否不看书写出 `keys.zip(values).toMap`？

---

### 第 5 章 类

> [!abstract] 本章主线
> Scala 的类机制围绕一条铁律展开：**你没有 `getXxx/setXxx`，你只有"字段"，编译器自动合成访问器**。
> 顺着这条线走完 9 节：**简单类 → 属性（getter/setter）→ 只读属性 → 私有粒度 → BeanProperty → 构造器 → 嵌套类 → 用 trait 做 AOP**。
> 最高频考点：**主构造器的参数形态表（5.7 第 6 点）** 和 **`private[this]` 对象私有（5.4）**。

#### 5.1 简单类和无参方法

Scala 类最简单的形式：

```scala
class Counter {
  private var value = 0          // 必须初始化字段
  def increment() { value += 1 } // 方法默认是公有的
  def current() = value
}
```

| 要点 | 说明 |
|---|---|
| 可见性 | Scala 类**并不声明为 `public`**。**Scala 源文件可以包含多个类**，这些类**都具有公有可见性** |
| 字段初始化 | **必须初始化字段**（否则是抽象类才允许） |
| 方法默认可见性 | **公有** |

**使用该类**：

```scala
val myCounter = new Counter    // 或 new Counter()
myCounter.increment()
println(myCounter.current())   // 调用无参方法，也可以写成 myCounter.current
```

**风格强约束**：也可以通过**不带 `()` 的方式声明** `current` 来**强制**使用 `myCounter.current` 这种风格，此时**不能写成 `myCounter.current()`**：

```scala
class Counter {
  def current = value   // 定义中不带 ()
}
```

**占位符初始化**：非 `abstract` 类的成员变量必须被赋值：

```scala
var id: Int = _   // 占位符也算赋值；只有 var 才能使用占位符
```

> [!warning] 原文笔误 + 易错点
> ① 语料把关键字写成大写 **`Class Counter`**，Scala 关键字是小写 **`class`**（5.7 处同样出现 `Class Person`）。
> ② **`_` 占位符只能用于 `var`**。`val x: Int = _` 是非法的——因为 `val` 之后无法再赋予真正的初值。
> ③ `_` 的实际语义是"**该类型的零值**"：`Int`→`0`、`Double`→`0.0`、`Boolean`→`false`、**引用类型→`null`**。

#### 5.2 带 getter 和 setter 的属性

**Scala 对每个字段都提供 getter 和 setter 方法**。定义一个公有字段：

```scala
class Person {
  var age = 0
}
```

- Scala 生成面向 JVM 的类，其中有**一个 `age` 字段**以及**相应的 getter 和 setter 方法**。
- **这两个方法是公有的**，因为我们并没有将 `age` 声明为 `private`。
- **如果 `age` 字段是私有的，getter 和 setter 也是私有的。**

> [!note] 核心考点：命名规则
> 在 Scala 中，**getter 和 setter 分别叫做 `age` 和 `age_=`**：
>
> ```scala
> println(fred.age)    // 调用 fred.age() 方法
> fred.age = 21        // 将调用 fred.age_=(21)
> ```
>
> 注意 setter 名字里的 **下划线 `age_=`** —— 整个 `age_=` 是方法名（含等号），可以加空格写成 `age_= (21)` 但**不能写成 `age =_`**。

**自定义 getter/setter** ——任何时候都可以重新定义：

```scala
class Person {
  private var privateAge = 0        // 变成私有并改名
  def age = privateAge
  def age_=(newValue: Int) {
    if (newValue > privateAge) privateAge = newValue;  // 只允许年龄变大
  }
}
```

仍然可以使用 `age` 访问：`fred.age = 21` / `println(fred.age)`。

> [!note] 关键解析：这是 Scala 优于 Java 的地方
> Java 里 `person.age` 是**字段访问**，`person.setAge()` 是**方法调用**——两者语法不同，一旦从字段改成方法，调用方代码全要改（**统一访问原则被破坏**）。
> Scala 里 **`fred.age` 永远是方法调用**，所以从"自动合成的 getter"无缝升级到"带校验逻辑的 getter"，**调用方代码一行不用改**。

#### 5.3 只带 getter 的属性

**① 只读属性**：如果属性的值在对象构建完成后就不再改变，则可以使用 **`val`** 字段：

```scala
class Message {
  val timeStamp = new java.util.Date
  ...
}
```

Scala 会生成一个**私有的 `final` 字段**和一个 **getter 方法**，但**没有 setter**。

**② "不可随意改、但会通过其他方式改变"的属性**：counter 有一个 `current` 属性，当 `increment` 被调用时更新，但**并没有对应的 setter**。

> [!warning] 不能用 `val` 实现这种属性
> **不能通过 `val` 来实现这样一个属性——`val` 永不改变。**
> 正确做法是**提供一个私有字段和一个属性的 getter 方法**（没有 setter）：
>
> ```scala
> class Counter {
>   private var value = 0
>   def increment() { value += 1 }
>   def current = value
> }
> ```

**③ 实现属性的四种选择（必背表格）**：

| # | 声明 | Scala 自动合成 |
|---|---|---|
| ① | **`var` foo** | 一个 getter **和一个 setter** |
| ② | **`val` foo** | 一个 getter |
| ③ | 由你来定义 **`foo` 和 `foo_=`** 方法 | 无（你自己写） |
| ④ | 由你来定义 **`foo` 方法** | 无（你自己写） |

> [!warning] 原文笔误
> 语料 5.3 总结第 ① 条写作「**val** foo: Scala 自动合成一个 getter 和一个 setter」——**应为 `var` foo**。
> 因为第 ② 条已经是 `val foo: 一个 getter`，两条重复且结论矛盾。
> **修正后**：① `var` → getter + setter；② `val` → 只有 getter。

> [!note] 核心考点
> **在 Scala 中不能实现"只写属性"，即仅带 setter 但不带 getter 的属性。**

#### 5.4 对象私有字段

**① 类私有**：在 Scala 中，**方法可以访问该类的所有对象的私有字段**（类似 Java）：

```scala
class Counter {
  private var value = 0
  def increment() { value += 1 }
  def isLess(other: Counter) = value < other.value   // 可以访问另一个对象的私有字段 other.value
}
```

**② 对象私有**：Scala 可以定义更严格的访问限制，通过 **`private[this]`** 修饰符实现：

```scala
private[this] var value = 0   // 类似 某个对象.value 这样的访问将不被允许
```

- 这样，`Counter` 类**只能访问当前对象的 `value` 字段**，而**不能访问同样是 `Counter` 类型的其他对象的该字段**。

**编译层面的差异（重要）**：

| 修饰符 | Scala 生成的访问器 |
|---|---|
| `private`（类私有） | 生成**私有的 getter 和 setter** |
| **`private[this]`（对象私有）** | **根本不会生成 getter 或 setter 方法**（直接字段访问） |

**③ 指定类可见**：Scala 允许你将访问权赋予指定的类。**`private[类名]`** 修饰符可以定义**仅有指定类的方法可以访问给定的字段**。

- 这里的**类名必须是当前定义的类，或者是包含该类的外部类**。
- 这种情况下，**编译器会生成辅助的 getter 和 setter 方法**允许外部类访问该字段。
- **这些方法将会是公有的**——因为 **JVM 并没有更细粒度的访问控制系统**；并且**名称也会随着 JVM 实现不同而不同**。

> [!note] 记忆锚点：可见性粒度由宽到严
> 公有 → `private[包名/外部类名]` → `private`（类私有）→ **`private[this]`（对象私有）**。
> 只有 `private[this]` 是**零访问器、零开销**的，性能敏感字段首选。

#### 5.5 BeanProperty（JavaBean 属性）

> [!warning] 原文小节标题有误
> 语料本节标题写作「**5.5 Boolean 属性**」，但正文讲的是 **`@BeanProperty`**。
> 应为「**Bean 属性**」（`Boolean` 与 `Bean` 形近致误）。另外 5.7 表格中的 `@Boolean` 同样应为 **`@BeanProperty`**。

当你将 Scala 字段标注为 **`@BeanProperty`** 时，JavaBean 风格的方法会自动生成：

```scala
import scala.reflect.BeanProperty
class Person {
  @BeanProperty var name: String = _
}
```

**将会生成四个方法**：

| # | 方法 | 备注 |
|---|---|---|
| ① | `name: String` | 公有的 Scala 版 getter |
| ② | `name_=(newValue: String): Unit` | Scala 版 setter（**仅限于 `var`**） |
| ③ | `getName(): String` | JavaBean 版 getter |
| ④ | `setName(newValue: String): Unit` | JavaBean 版 setter（**仅限于 `var`**） |

> [!tip] 什么时候用它
> 只在**需要对接要求 JavaBean 规范的框架**时用（如 JPA/Hibernate、Jackson、Spring Bean 绑定）。纯 Scala 代码不需要。
> 注：Scala 2.11+ 之后 `scala.reflect.BeanProperty` 已废弃，实际使用 **`scala.beans.BeanProperty`**。

#### 5.6 辅助构造器

**Scala 也可以有多个构造器**。但是 Scala 类有**一个构造器比其他所有构造器都更为重要，它就是主构造器**。除了主构造器外，类还可以有**任意多的辅助构造器**。

**辅助构造器和 Java 类似，只有两处不同**：

| # | 差异 |
|---|---|
| ① | 辅助构造器的**名称为 `this`** |
| ② | **每一个辅助构造器都必须以一个对先前定义的其他辅助构造器或主构造器的调用开始** |

```scala
class Person {
  private var name = ""
  private var age = 0

  def this(name: String) {          // 一个辅助构造器
    this()                          // 调用主构造器
    this.name = name
  }

  def this(name: String, age: Int) { // 另一个辅助构造器
    this(name)                       // 调用一个辅助构造器
    this.age = age
  }
}
```

- **一个类如果没有显式定义主构造器，则自动拥有一个无参的主构造器。**

**三种方式构建对象**：

```scala
val p1 = new Person             // 主构造器
val p2 = new Person("Fred")     // 第一个辅助构造器
val p3 = new Person("Fred", 42) // 第二个辅助构造器
```

> [!warning] 易错点
> 辅助构造器**第一行必须是 `this(...)`**，这点和 Java 的 `this(...)` 一致，但 Scala **强制**（Java 不强制，只是建议）。
> 违反了会直接编译失败："`this` constructor must be the first statement"。

#### 5.7 主构造器

**核心特征**：在 Scala 中，**每个类都有主构造器**。主构造器**并不以 `this` 方法定义，而是与类定义交织在一起**。

**① 参数直接放在类名之后**：

```scala
class Person(val name: String, val age: Int) {
  ...
}
```

- 主构造器的参数**被编译成字段**，其值被初始化为构造时传入的参数。`name` 和 `age` 成为 `Person` 的字段。
- `new Person("Fred", 42)` 这样的构造器调用将设置 `name` 和 `age` 字段，并**生成对应的 getter 和 setter**。

**② 主构造器会执行类定义中的所有语句**：

```scala
class Person(val name: String, val age: Int) {
  def description = name + " is " + age + " years old"
}
```

当你需要在构造过程中配置某个字段时这个特别有用：

```scala
class MyProg {
  private val props = new Properties
  props.load(new FileReader("myprog.properties"))   // 这行是主构造器体的一部分，构造时执行
}
```

- **如果类名之后没有参数，则该类具有一个无参主构造器**。这样一个构造器**仅仅是简单执行类体中的所有语句而已**。

**③ 主构造器可以采用任意形态**：

```scala
class Person(val name: String, private var age: Int)
```

这段代码将声明并初始化如下字段：

```scala
val name: String
private var age: Int
```

**④⑤ 不带 `val`/`var` 的普通参数**：这样的参数如何处理**取决于它们在类中如何被使用**。

| 情形 | 处理 |
|---|---|
| ① 至少被一个方法所使用 | **它将被提升为字段** |
| ② 没有被任何方法使用 | **不被保存为字段**，仅仅是一个可以被主构造器中的代码访问的普通参数 |

```scala
class Person(name: String, age: Int) {
  def description = name + " is " + age + " years old"
}
```

- 这两个字段是**私有的**，类似 **`private[this] val`** 字段的效果。

**⑥ 主构造器参数 → 生成的字段和方法（本章最重要的一张表，必背）**：

| 主构造器参数 | 生成的字段 / 方法 |
|---|---|
| `name: String` | **对象私有字段**。如果没有方法使用 `name`，则**没有该字段** |
| `private val/var name: String` | **私有字段**，私有 getter/setter 方法 |
| `val/var name: String` | **私有字段**，公有的 getter/setter 方法 |
| `@BeanProperty val/var name: String` | **私有字段**，公有的 **Scala 版和 JavaBean 版**的 getter/setter 方法 |

> [!note] 记忆口诀
> **字段永远是私有的**（JVM 层面），变的只是**访问器的可见性**。
> `val` 只有 getter；`var` 有 getter + setter；什么都不写 = 尽量不生成。

#### 5.8 嵌套类

**Scala 的嵌套自由度**：在 Scala 中，几乎可以在任何语法结构中内嵌套任何语法结构。**可以在函数中定义函数，在类中定义类**。

```scala
import scala.collection.mutable.ArrayBuffer
class Network {
  class Member(val name: String) {
    val contacts = new ArrayBuffer[Member]
  }

  private val members = new ArrayBuffer[Member]

  def join(name: String) = {
    val m = new Member(name)
    members += m
    m
  }
}
```

> [!note] 核心考点（Scala vs Java 的关键差异）
> **在 Scala 中，每个实例都有自己的 `Member` 类**，就和它们有自己的 `Member` 字段一样。也就是说，**`chatter.Member` 和 `myFace.Member` 是不同的两个类**。
> **Java 中内部类从属于类，Scala 中内部类从属于对象。**

```scala
val chatter = new Network
val myFace  = new Network

val fred  = chatter.join("Fred")
val wilma = chatter.join("Wilma")
fred.contacts += wilma           // ✅ 同为 chatter.Member

val barney = myFace.join("Barney")   // 类型为 myFace.Member
fred.contacts += barney              // ❌ 不能将 myFace.Member 添加到 chatter.Member 元素缓冲中
```

**解决方案：类型投影 `Network#Member`**——其含义是"**任何 `Network` 的 `Member`**"：

```scala
class Network {
  class Member(val name: String) {
    val contacts = new ArrayBuffer[Network#Member]
  }
  ...
}
```

> [!warning] 原文笔误
> 语料 `join` 方法里写 **`member += m`**，字段名是复数 **`members`**（定义处为 `private val members`）。应为 **`members += m`**。

> [!info] 与第 18 章的连接
> **`Network#Member` 就是"类型投影"**，第 18 章会正式定义它，并区别 `Network#Member`（类型投影）与 `chatter.Member`（路径依赖类型）。

#### 5.9 AOP 实现

用 **trait + `abstract override` + `super` + `with` 混入**实现"方法拦截"（典型的 AOP 雏形）：

```scala
trait Action {
  def doAction
}

trait TBeforeAction extends Action {
  abstract override def doAction {
    println("Initialization")
    super.doAction
    println("Destroy")
  }
}

class Work extends Action {
  override def doAction = println("work...")
}

object Test {
  def main(args: Array[String]): Unit = {
    val work = new Work with TBeforeAction
    work.doAction
  }
}
```

**打印结果**：

```
Initialization
work...
Destroy
```

> [!note] 关键解析：为什么需要 `abstract override`
> `TBeforeAction` 里的 `super.doAction` 在被混入之前**根本不知道 `super` 是谁**（它只是个 trait，没有具体实现）。
> 所以 `doAction` 在 trait 里是**抽象的**；但又要给出实现体去调 `super` —— 这两个矛盾的要求合并起来就是 **`abstract override`**。
> 混入 `new Work with TBeforeAction` 之后，`super` 被绑定到 `Work`，调用链才闭合。**详见第 10 章特质。**

---

### 第 6 章 对象

> [!abstract] 本章主线
> **Scala 没有 `static`** —— 这一条设计决定催生了整个第 6 章：**单例对象 → 伴生对象 → 可扩展类的对象 → `apply` 工厂 → 应用程序对象 → 枚举**。
> 最重要的一句话：**伴生对象 = 一个 Singleton + 一个同名类，两者可以互相访问私有成员，且在字节码层面合二为一。**

#### 6.1 单例对象

**Scala 没有静态方法或静态字段**，可以用 **`object`** 这个语法结构来达到同样的目的。**对象定义了某个类的单个实例**，包含了你想要的特性：

```scala
object Accounts {
  private var lastNumber = 0
  def newUniqueNumber() = { lastNumber += 1; lastNumber }
}
```

使用 `object` 定义，当你在应用程序中需要一个新的唯一账号时，调用 `Accounts.newUniqueNumber()` 即可。

| 要点 | 说明 |
|---|---|
| **构造时机** | **对象的构造器在该对象第一次被使用时调用**。`Accounts` 的构造器在 `Accounts.newUniqueNumber()` 的**首次调用时**执行 |
| **惰性** | **如果一个对象从未被使用，那么其构造器也不会被执行** |
| **能力** | 对象的本质**可以拥有类的所有特性**，它甚至可以**扩展其他类或特质** |
| **唯一例外** | **你不能提供构造器参数** |

> [!warning] 原文命名笔误
> 语料 6.1 中对象名前后不一致：定义处写 `object Accouts`，正文又称 `Account.newUniqueNumber()`、"Accounts 的构造器"。
> 三处应为同一名字 **`Accounts`**。6.2 节同理（`deposite` 应为 **`deposit`**，`newUnqiueNumber` 应为 **`newUniqueNumber`**）。

> [!note] 关键解析：单例对象是"懒加载的"
> 它不是类加载时就初始化，而是**首次被引用时**初始化（实现上是一个静态字段 + 静态初始化块）。
> 与 2.11 节的 `lazy val` 语义一致，但**对象由语言保证线程安全**。

#### 6.2 伴生对象

**动机**：通常会用到**既有实例方法又有静态方法**的类。在 Scala 中，可以通过**类和与类同名的"伴生"对象**来达到同样的目的：

```scala
class Account {
  val id = Account.newUniqueNumber()
  private var balance = 0.0
  def deposit(amount: Double) { balance += amount }
  ...
}

object Account {   // 伴生对象
  private var lastNumber = 0
  private def newUniqueNumber() = { lastNumber += 1; lastNumber }
}
```

**两条铁律**：

| # | 规则 |
|---|---|
| ① | **类和它的伴生对象可以互相访问私有特性** |
| ② | **它们必须存在于同一个源文件中** |

> [!warning] 易错点：伴生对象不在作用域内
> **类的伴生对象可以被访问，但并不在作用域中。**
> 例如，`Account` 类**必须通过 `Account.newUniqueNumber()` 而不是直接用 `newUniqueNumber()`** 来调用伴生对象的方法。
> （对比 Java：静态方法在类体内可以直接用名字调用。Scala 不行——**必须带对象名**，除非 `import Account._`。）

**为什么取消 `static`**：Scala 没有 `static`，**取消 `static` 是一种进取的表现，这样得以保证了其面向对象模型的完整性**。有时候还是需要类一级的属性和操作的——**在 Scala 里，这就是伴生对象（Companion Object）的作用**。

```scala
object Companion {
  def show = println("I am a companion")
}

class Companion {
  def shout = Companion.show
}
```

> [!note] 核心考点：伴生对象 vs 单例对象
> **伴生对象本身就一个 Singleton**，不同之处是**它有一个与之同名的类，二者可以相互访问彼此的私有成员**。

**字节码层面的真相（重要）**：

```bash
scalac Companion.scala
```

同 Singleton 一样，得到**两个文件**：**`Companion.class` 和 `Companion$.class`**。

```bash
javap Companion
```

```
public class Companion extends java.lang.Object implements scala.ScalaObject{
    public static final void show();
    public Companion();
    public void shout();
}
```

**结论（必背）**：

| 层面 | 表现 |
|---|---|
| Scala 源码层面 | `class` 和 `object` **分开写**，代码组织更清晰 |
| **Java 字节码层面** | **合二为一**（都进了 `Companion` 类）：**`class` 的成员成了实例成员，`object` 的成员成了 `static` 成员** |
| `static` 成员的本质 | 只是一个**简单的 wrapper**，封装了实际的操作（真正干活的是 `Companion$` 单例） |

> [!info] 记忆锚点
> 反编译产物固定是 **两个 class**：`X.class`（含 static 转发方法）和 **`X$.class`**（真正的单例，含 `MODULE$`）。
> 调用 `X.foo()` → 编译成 `X$.MODULE$.foo()`。

#### 6.3 扩展类或特质的对象

**一个 `object` 可以扩展类以及一个或多个特质**，其结果是一个**扩展了指定类以及特质的类的对象**，同时**拥有在对象定义中给出的所有特性**。

**典型场景：给出可被共享的缺省对象**。考虑程序中引入一个可撤销动作的类：

```scala
abstract class UndoableAction(val description: String) {
  def undo(): Unit
  def redo(): Unit
}
```

默认情况下什么都不做。对于这个行为**只需要一个实例即可**：

```scala
object DoNothingAction extends UndoableAction("Do nothing") {
  override def undo() {}
  override def redo() {}
}
```

- **`DoNothingAction` 对象可以被所有需要这个缺省行为的地方共用。**

> [!tip] 这是"空对象模式"（Null Object Pattern）
> 用 `object DoNothingAction extends UndoableAction(...)` 替代 `null`，可以**消除调用方的空判断**。
> 因为只有一个实例，所以**无状态、可共享、线程安全**——这正是 `object` 比 `class` 更合适的理由。

#### 6.4 apply 方法

**触发时机**：通常会定义和使用对象的 `apply` 方法，**当遇到如下形式的表达式时，`apply` 方法就会被调用**：

```scala
Object(arg1, ..., argN)
```

通常，**这样一个 `apply` 方法返回的是伴生类的对象**。

**以 `Array` 为例**：`Array` 对象定义了 `apply` 方法，让我们可以用下面这样的表达式来创建数组：

```scala
Array("Mary", "had", "a", "little", "lamb")
```

> [!note] 关键解析：为什么不用构造器
> **对于嵌套表达式而言，省去 `new` 关键字方便很多**：
>
> ```scala
> Array(Array(1, 7), Array(2, 9))    // 对比 new Array[Array[Int]](...) 清爽得多
> ```

> [!warning] 本章头号易错点：`Array(100)` vs `new Array(100)`
> ```scala
> Array(100)        // 调用的是 apply(100)     → 输出一个单元素（整数 100）的 Array[Int]
> new Array(100)    // 调用的是构造器 this(100) → 结果是 Array[Nothing]，包含 100 个 null 元素
> ```
> **一个是"含 100 这个元素"，一个是"含 100 个空位"**，语义完全相反。**必须分清。**

**工厂模式的 `apply` 示例**：

```scala
class Account private (val id: Int, initialBalance: Double) {   // 注意 private 主构造器
  private var balance = initialBalance
  ...
}

object Account {
  def apply(initialBalance: Double) = new Account(newUniqueNumber(), initialBalance)
  def newUniqueNumber() = { lastNumber += 1; lastNumber }
}
```

这样就可以用如下代码构造 `Account`：

```scala
val acct = Account(1000.0)   // 不用 new
```

> [!note] 关键解析
> `class Account private (...)` 把**主构造器私有化**，强制所有实例只能通过伴生对象的 `apply` 创建——**经典的静态工厂模式**，且能隐藏 ID 生成逻辑。

**类的 `apply`（实例上的 apply）**：

```scala
class ApplyTest {
  def apply() = println("I am into Spark so much!!!")

  def haveTry {
    println("Have a try on apply!")
  }
}

val a = ApplyTest()      // 注意：这里实际走的是伴生对象的 apply（若存在）或直接 new
println(a())             // 打印 I am into Spark so much!!!
```

> [!warning] 易错点
> **通过这种方式调用类的 `apply` 方法，不加括号是对象的地址。**
> 即：**`a` 是对象引用，`a()` 才是调用 `apply`**。写 `println(a)` 打印的是 `toString`（默认对象地址）。

#### 6.5 应用程序对象

**① 传统 `main` 方法**：每个 Scala 程序都必须有一个对象的 `main` 方法开始，这个方法的类型为 **`Array[String] => Unit`**：

```scala
object Hello {
  def main(args: Array[String]) {
    println("Hello, World")
  }
}
```

> [!warning] 易错点：object 体里的语句会全部执行
> 如果 `object` 中**直接写代码**，例如：
>
> ```scala
> object Hello {
>   var line = ""
>   do {
>     println("Please input")
>     line = readLine()
>     println("Read: " + line)
>   } while (line != "")
> }
> ```
>
> **则每次运行都会调用这些代码，即使 `main` 方法什么都没调用**——因为它们都是**对象构造器体的一部分**（回想 6.1：对象首次使用时构造器执行）。

**② 扩展 `App` 特质**：除了每次都要提供自己的 `main` 方法外，也可以**扩展 `App` 特质**，然后将代码放入构造器方法体内：

```scala
object Hello extends App {
  println("Hello, World")
}
```

需要命令行参数，则可以通过 **`args` 属性**得到：

```scala
object Hello extends App {
  if (args.length > 0)
    println(args(0))
}
```

**③ 显示运行时间**：如果在调用该应用程序时设置了 **`scala.time`** 选项，程序退出时会显示逝去的时间：

```bash
$ scalac Hello.scala
$ scala -Dscala.time Hello Fred
Hello.Fred
[total 4ms]
```

**④ `App` 背后的机制（重要）**：

> [!note] 核心考点
> **`App` 特质扩展自另一个特质 `DelayedInit`，编译器对该特质有特殊处理。**
> **所有带有该特质的类，其初始化方法都会被挪到 `delayedInit` 方法中。**
> **`App` 特质的 `main` 方法捕获到命令行参数，调用 `delayedInit` 方法，并且还可以根据要求打印出逝去的时间。**
>
> 这就是"为什么写在 `object ... extends App` 里的裸语句会被当作程序体执行"的答案——**它们不是立即执行，而是被 `delayedInit` 收集起来，等 `main` 启动时才跑。**

> [!info] 版本提示
> **`DelayedInit` 与 `App` 的这套机制在 Scala 3 中已被移除**（Scala 3 改用 `@main` 注解的静态方法）。语料描述的是 Scala 2 的行为。

#### 6.6 枚举

**与 Java 不同，Scala 并没有枚举类型**。不过，标准类库提供了一个 **`Enumeration` 助手类**，可以用于产生枚举。

**定义**：定义一个扩展 `Enumeration` 类的对象，并以 **`Value` 方法调用初始化枚举中的所有可选值**：

```scala
object TrafficLightColor extends Enumeration {
  val Red, Yellow, Green = Value
}
```

- 这里定义了 `Red`、`Yellow` 和 `Green`，然后用 `Value` 调用它们初始化。
- 上述是如下代码的**简写**：

```scala
val Red = Value
val Yellow = Value
val Green = Value
```

- **每次调用 `Value` 方法都返回内部类的新实例，该内部类也叫做 `Value`。**

**指定 ID 和名称**：也可以向 `Value` 方法传入 **ID、名称、或两个参数都传**：

```scala
val Red    = Value(0, "Stop")   // ID = 0，名称 = "Stop"
val Yellow = Value(10)          // ID = 10，名称为 "Yellow"（缺省名称 = 字段名）
val Green  = Value("Go")        // 名称为 "Go"，ID = 11（前一个基础上加一）
```

**缺省规则（必背）**：

| 未指定的项 | 缺省值 |
|---|---|
| **ID** | **在将前一个枚举值基础上加一，从 0 开始** |
| **名称** | **字段名** |

**引用**：定义完成后，就可以用 `TrafficLightColor.Red`、`TrafficLightColor.Yellow` 等来引用枚举值。如果这些变得冗长繁琐，可以：

```scala
import TrafficLightColor._
```

> [!note] 核心考点：枚举的**类型**是什么
> **记住枚举的类型是 `TrafficLightColor.Value` 而不是 `TrafficLightColor`** —— **后者是握有这些值的对象**。
> 有人推荐增加一个**类型别名**：
>
> ```scala
> object TrafficLightColor extends Enumeration {
>   type TrafficLightColor = Value
>   val Red, Yellow, Green = Value
> }
> ```
>
> 现在枚举的类型变成了 **`TrafficLightColor.TrafficLightColor`**，但**仅当你使用 `import` 语句时这样做才显得有意义**：
>
> ```scala
> import TrafficLightColor._
> def doWhat(color: TrafficLightColor) = {
>   if (color == Red) "stop"
>   else if (color == Yellow) "hurry up"
>   else "go"
> }
> ```

**取值**：

| 需求 | 方法 |
|---|---|
| 枚举值的 **ID** | **`.id` 方法** |
| 枚举值的 **名称** | **`.toString` 方法** |
| 遍历所有值 | `TrafficLightColor.values` |

```scala
for (c <- TrafficLightColor.values) println(c.id + ":" + c)
```

> [!warning] 原文笔误（多处拼写）
> 语料中：① `object TraficLightColor` 少一个 `f`，应为 **`TrafficLightColor`**；② `val Red, Yello, Green = Value` 中的 **`Yello` 应为 `Yellow`**（下一行简写里已写作 `Yellow`）。
> 另外注意 6.6 第 2 点示例里 `val Yellow = Value(10)` 之后 `val Green = Value("Go")` 的 ID 是 **11**——因为 `Value("Go")` 只给了名称，**ID 沿用"前一个 +1"= 11**。

---

### 第 7 章 包和引入

> [!abstract] 本章主线
> 前半（7.1-7.6）讲**包**：嵌套包语法、作用域规则、串联式包语句、文件顶部标记法、**包对象**、包可见性。
> 后半（7.7-7.10）讲**引入**：选择器、重命名、隐藏、**任何地方都能 import**、以及三条隐式引入。
> 全章最大的坑：**Scala 的包名是相对的**（不像 Java 是绝对的），这会导致嵌套包同名时"意外遮蔽"——解法是 `_root_` 或串联式包语句。

#### 7.1 包

**Scala 的包和 Java 中包的目的是相同的。**

**① 嵌套式包语法**：要增加条目到包中，可以将其包含在语句中：

```scala
package com {
  package horstman {
    package impatient {
      class Employee
      ...
    }
  }
}
```

这样一来类名 `Employee` 就可以在任意位置以 **`com.horstman.impatient.Employee`** 访问到了。

**② 同一个包可以定义在多个文件中**（与对象或类定义不同）：

- 前面的代码可能出现在文件 `Employee.scala` 中，而另一个名为 `Manager.scala` 的文件可能会包含：

```scala
package com {
  package horstman {
    package impatient {
      class Manager
      ...
    }
  }
}
```

**③ 目录与包没有强制关联**：

> [!note] 核心考点
> **源文件的目录和包之间并没有强制的关联关系。**
> 不需要将 `Employee.scala` 和 `Manager.scala` 放在 `com/horstman/impatient` 文件夹中。
> （这是 Scala 与 Java 的显著差异。实践中**建议**还是按目录放，方便查找——但**语言不强制**。）

**④ 同一个文件可以为多个包贡献内容**：`Employee.scala` 文件可以包含两个互不相关的包树：

```scala
package com {
  package horstman {
    package impatient {
      class Employee
      ...
    }
  }
}
package org {
  package bigjava {
    class Counter
    ...
  }
}
```

**⑤ 用包把"接口定义 / 测试 / 实现"分开**：

```scala
package spark.navigation {
  abstract class Navigator {
    def act
  }

  package tests {
    class NavigatorSuite
  }

  package impls {
    // Navigator package name is: com.test.spark.navigation
    class Action extends Navigator {
      val testnav = new spark.navigation.tests.NavigatorSuite
      override def act = println("test")
    }
  }
}
```

**⑥ 编译后自动生成物理文件包路径。**

> [!info] 原文批注存疑
> 语料注释写 `// Navigator package name is: com.test.spark.navigation`，但代码里定义的包是 `spark.navigation`（并**没有** `com.test` 前缀）。**注释与代码不一致，如实标注。**

> [!warning] 原文笔误
> 7.1 第 4 点把路径写作 **`com/horstman/impatiemnt`** —— `impatient` 被拼成 **`impatiemnt`**（多一个 `e`）。
> 另外示例中包名有时写作 `horstman`（单 n），有时写作 `horstmann`（双 n，见 7.2 起）——**原文前后不一致**，实际是同一示例的不同笔误。

#### 7.2 作用域规则

**① 包支持嵌套，可以访问上层作用域中的名称**：

> [!note] 核心考点
> **在 Scala 中，包的作用域比 Java 更加前后一致。Scala 中的包和其他作用域一样支持嵌套，可以访问上层作用域中的名称。**

```scala
package com {
  package horstmann {
    object Utils {
      def percentOf(value: Double, rate: Double) = value * rate / 100
      ...
    }
    package impatient {
      class Employee {
        ...
        def giveRaise(rate: scala.Double) {
          salary += Utils.percentOf(salary, rate)
        }
      }
    }
  }
}
```

- `Utils.percentOf` 定义于父包，**所有父包中的内容都在作用域内**，因此**没必要**使用 `com.horstmann.Utils.percentOf`。

> [!warning] 原文笔误
> 语料此处写 `def giveRaise(rate: Scala.Double)` —— **`Scala` 首字母大写**，应为 **`scala.Double`**（包名小写）。

**② 这里有一个"瑕疵"（本章头号陷阱）**：

```scala
package com {
  package horstmann {
    package impatient {
      class Manager {
        val subordinates = new collection.mutable.ArrayBuffer[Employee]
        ...
      }
    }
  }
}
```

- **`scala` 包总是被默认引入，因此 `collection` 包实际上指定的是 `scala.collection`。**

**假如加入如下包（可能位于另一个文件）**：

```scala
package com {
  package horstmann {
    package collection {
      ...
    }
  }
}
```

> [!warning] 致命后果 + 根因
> **这下 `Manager` 类将不能再通过编译。** 原因：**编译器尝试在 `com.horstmann.collection` 包中查找 `mutable` 成员未果**。
> `Manager` 类的本意是要使用**顶级的 `scala` 包中的 `collection` 包**，而不是随便什么存在于可访问作用域中的子包。
>
> **根因对比**：
>
> | 语言 | 包名性质 | 后果 |
> |---|---|---|
> | **Java** | **包名总是绝对的**，从包层级的最顶端开始 | **不会发生这个问题** |
> | **Scala** | **包名是相对的**，就像内部类的名称一样 | 会被同名的嵌套包遮蔽 |
>
> 为什么内部类通常不会遇到这个问题？因为**所有代码都在同一个文件当中，由负责该文件的人直接控制**。
> **但包不一样——任何人都可以在任何时候向任何包添加内容。**

**③ 解决方法**：

| 方案 | 代码 |
|---|---|
| 使用**绝对包名**，以 `_root_` 开始 | `val subordinates = new _root_.scala.collection.mutable.ArrayBuffer[Employee]` |
| 实践做法 | **大多数用法都是使用完整包名，即不添加 `_root_` 前缀** |

> [!tip] 只要大家都避免用 `scala`、`java`、`com`、`org` 等名称来命名嵌套的包，就是安全的。

#### 7.3 串联式包语句

**包语句可以包含一个"串"，或者说路径区段**：

```scala
package com.horstmann.impatient {
  // com 和 com.horstmann 的成员在这里不可见
  package people {
    class Person
    ...
  }
}
```

> [!note] 关键解析：为什么这就解决了 7.2 的问题
> **这样的包语句限定了可见的成员。**
> 现在 **`com.horstmann.collection` 包不再能够以 `collection` 访问到了**（因为 `com.horstmann` 的成员被排除在作用域外），也就不会出现上面的情况。
> 可以直接使用 `collection.mutable.....`，**它引用的是 `scala` 包下的**那个。

#### 7.4 文件顶部标记法

除了使用嵌套标记法，也可以使用**类似 Java 的文件顶部标记法**：

```scala
package com.horstmann.impatient
package people
class Person
...
```

**这等同于**：

```scala
package com.horstmann.impatient {
  package people {
    class Person
    ...
  } // 直到文件末尾
}
```

- **文件的所有内容都属于 `com.horstmann.impatient.people`**，但 **`com.horstmann.impatient` 包的内容是可见的，可以被直接引用**。

> [!warning] 原文笔误
> 语料把关键字写成 **`pacakge`**（字母换位），正确拼写是 **`package`**。

> [!note] 与串联式包语句的区别（易混）
> - **串联式**：`package a.b.c { ... }` → `a`、`a.b` 的成员**不可见**（作用域被限定）。
> - **顶部标记法（多个 package 语句）**：`package a.b` 换行 `package c` → **`a.b` 的成员可见**。
> 这是两种写法的**关键差异**。

#### 7.5 包对象

**动机**：包可以包含**类、对象和特质**，但**不能包含函数或变量的定义**（因为 **JVM 的限制**）。但**把工具函数或常量添加到包而不是某个 `Utils` 对象，是合理的做法**——**包对象的出现正是为了解决这个局限**。

**定义规则**：**每个包可以有一个包对象**，需要**在父包中定义它**，且**名称与子包一样**：

```scala
package com.horstmann.impatient
// 包对象
package object people {
  val defaultName = "John Q. Public"
}
package people {
  class Person {
    var name = defaultName   // 从包对象拿到的常量
  }
}
```

| 要点 | 说明 |
|---|---|
| 访问 | **注意 `defaultName` 不需要加限定词**，因为它位于一个包内 |
| 外部访问 | 在其他地方，这个常量可以用 **`com.horstmann.impatient.people.defaultName`** 访问到 |
| 字节码 | 在幕后，**包对象被编译成带有静态方法和字段的 JVM 类，名为 `package.class`，位于相应包下** |

> [!tip] 命名习惯
> **对源文件使用相同的命名规则是好习惯**：可以把包对象放到文件 **`com/horstmann/impatient/people/package.scala`**。
> 这样一来，**任何人想要对包增加函数或变量的话，都可以很容易找到相应的包对象**。

> [!note] 记忆锚点
> 包对象名 = 子包名，文件固定命名 **`package.scala`**，产物固定命名 **`package.class`**。
> 这就是 Scala 在 JVM 限制（不能有顶层函数/变量）下给出的"容器"。

#### 7.6 包可见性

**背景**：在 Java 中，**没有被声明为 `public`、`private` 或 `protected` 的类成员在包含该类的包中可见**。在 Scala 中，可以通过修饰符达到同样的效果。

**① 在自己包中可见**：

```scala
package com.horstmann.impatient.people
class Person {
  private[people] def description = "A person with name " + name
  ...
}
```

**可以将可见度延展到上层包**：

```scala
private[impatient] def description = ...
```

**② 综合示例（各种粒度，必背）**：

```scala
package spark {
  package navigation  {
    // spark 包任何成员可见
    private[spark] class Navigator {
      // 对 navigation 包任何成员可见
      protected[navigation] def useStarChart() {}
      class Leg {
        // 对 Navigator 的任何成员可见
        private[Navigator] val distance = 100
      }
      // 当前对象所属
      private[this] var speed = 200
    }
  }

  package launch {
    import navigation._
    object Vehicle {
      // Navigator 对 spark 包任何成员可见，因此可直接引用
      private[launch] val guide = new Navigator
    }
  }
}
```

**可见性粒度汇总表**：

| 写法 | 可见范围 |
|---|---|
| `private[spark]` | `spark` 包的任何成员可见 |
| `protected[navigation]` | `navigation` 包的任何成员可见（且子类可见） |
| `private[Navigator]` | `Navigator` 类（**类名也可以作为限定词**）的任何成员可见 |
| `private[this]` | **仅当前对象** |

> [!warning] 原文笔误（7.6 示例里两处）
> ① `protected[navigator]` —— 包名是 **`navigation`**（代码里 `package navigation`），应为 **`protected[navigation]`**。
> ② `object Vechicle` —— 应为 **`Vehicle`**。
> ③ 方法名 `userStarChat` 应为 **`useStarChart`**（字母顺序错乱）。

#### 7.7 引入

**引入语句可以使用更短的名称而不是原来较长的名称**：

| # | 写法 | 效果 |
|---|---|---|
| ① | `import java.awt.Color` | 代码中可以写 `Color` 而不是 `java.awt.Color` |
| ② | `import java.awt._` | 引入某个包的**全部成员**（**类似 Java 中通配符 `*`**） |
| ③ | `import java.awt.Color._` | **引入类或对象的所有成员**（**就像 Java 中的 `import static`**） |
| ④ | `import java.awt._` 后可用 `event.ActionEvent` | 一旦引入了某个包，**就可以用较短的名称访问其子包** |

```scala
import java.awt.Color._
val c1 = RED              // Color.RED
val c2 = decode("#ff000") // Color.decode

import java.awt._
def handler(evt: event.ActionEvent) {   // 即 java.awt.event.ActionEvent
  ...
}
// event 是 java.awt 包的成员，因此引入语句把它带进了作用域
```

> [!note] 关键解析
> Java 的 `import java.awt.*` 只导入**类**，不导入子包。Scala 的 `_` **把子包名也带进作用域**——所以 `event.ActionEvent` 才能用。

#### 7.8 任何地方都可以声明引入

> [!note] 核心考点
> **在 Scala 中，`import` 语句可以出现在任何地方，并不仅限于文件顶部**。**`import` 语句的效果一直延伸到包含该语句的块末尾。**

```scala
class Manager {
  import scala.collection.mutable._
  val subordinates = new ArrayBuffer[Employee]
  ...
}
```

- **这样可以减少因为通配符引起的冲突**（作用域收窄了）。

#### 7.9 重命名和隐藏方法

**① 选择器（选取多个成员）与重命名**：

```scala
import java.awt.{Color, Font}               // 选择器：只引入这两个

import java.util.{HashMap => JavaHashMap}   // 重命名
import scala.collection.mutable._
// 这样 JavaHashMap 和 Scala 中的 HashMap 就不冲突了
```

**② 隐藏某个成员**：选择器 `HashMap => _` 将**隐藏**某个成员**而不是重命名**它，**这仅在你需要引入其他成员时有用**：

```scala
import java.util.{HashMap => _}
import scala.collection.mutable._
// HashMap 无二义地指向 scala.collection.mutable.HashMap，java.util.HashMap 被隐藏起来了
```

> [!note] 三种选择器语法对照（必背）
>
> | 语法 | 含义 |
> |---|---|
> | `import p.{A, B}` | 只引入 A、B |
> | `import p.{A => B}` | 引入 A 并**改名**为 B |
> | `import p.{A => _}` | **隐藏** A（引入其余全部） |
> | `import p.{A => _, _}` | 隐藏 A 并引入其余全部 |

#### 7.10 隐式引入

**每个 Scala 程序都隐式以如下代码开始**：

```scala
import java.lang._
import scala._
import Predef._
```

| 引入 | 说明 |
|---|---|
| `java.lang._` | 和 Java 程序一样，**`java.lang` 总是被引入** |
| `scala._` | 接下来 `scala` 包也被引入，**不过方式有些特殊**：**不像所有其他引入，这个引入被允许可以覆盖之前的引入** |
| `Predef._` | **`Predef` 对象被引入，它包含了相当多有用的函数** |

> [!note] 关键解析：`scala._` 的特殊之处
> 举例来说，**`scala.StringBuilder` 会覆盖 `java.lang.StringBuilder` 而不是冲突**。
> 正常 `import` 同名成员会报歧义错误，但 `scala._` 是"**后引入者优先覆盖**"——这是语言为它开的特例。

**实用推论**：由于 `scala` 包被默认引入，**对于那些以 `scala` 开头的包，完全不需要写全这个前缀**：

```scala
collection.mutable.HashMap    // 即 scala.collection.mutable.HashMap
```

> [!tip] 这也是 1.5 节那句话的根据
> 「使用 `scala.` 开头的包时可以省去 `scala` 前缀，`import math._` 等同于 `import scala.math._`」——根子就在这里。

---

### 第 8 章 继承

> [!abstract] 本章主线
> Java 程序员最容易翻车的三处：**`override` 是强制的**、**重写字段有一套限制规则**、**超类构造器中不能依赖子类重写的 `val`**。
> 全章以"怎样安全地在 Scala 里做继承"为线索：`extends` → 重写方法 → 类型转换 → `protected` → 超类构造 → 重写字段 → 匿名子类 → 抽象 → 构造顺序 → **继承层级图** → 相等性。
> 必背的两张图：**8.11 的 Scala 继承层级** 与 **8.10 的构造器执行 7 步**。

#### 8.1 扩展类

Scala 扩展类的方式和 Java 一样，使用 **`extends`**：

```scala
class Employee extends Person {
  var salary = 0.0
}
```

- 和 Java 一样，**可以重写，或将类声明为 `final`，它就不能被扩展**。
- 还可以将**单个字段或方法声明为 `final`**，以确保它们不能被重写。

> [!warning] 易错点：`final` 的含义与 Java 不同
> **这里的 `final` 和 Java 不同**：
>
> | 语言 | `final` 字段的含义 |
> |---|---|
> | Java | **`final` 字段是不可变的**，类似 Scala 中的 **`val`** |
> | Scala | **`final` 仅保证其不能被重写**（不影响可变性） |
>
> 所以 Scala 里 `final var x` 是合法的——**它是个"不能被子类重写、但值可以改"的字段**。

#### 8.2 重写方法

**在 Scala 中重写一个非抽象方法必须使用 `override` 修饰符**：

```scala
class Person {
  ...
  override def toString = getClass.getName + "[name=" + name + "]"
}
```

**`override` 修饰符可以在多个常见情况下给出有用的错误提示**：

| # | 场景 |
|---|---|
| ① | 当你**拼错了要重写的方法名** |
| ② | 当你**不小心在新方法中使用了错误的参数类型** |
| ③ | 当你在**超类中引入新的方法，而这个新的方法与子类的方法相抵触** |

**第 ③ 种情况的经典场景（脆基类问题 / fragile base class）**：

> [!info] 场景复盘
> 程序员 **Alice** 定义了一个 `Person` 类；程序员 **Bob** 定义了一个子类 `Student`，和一个名为 **`id`** 的方法，返回**学生 ID**。
> 后来，**Alice 也定义了一个 `id` 方法**，对应**该人员的身份证 ID**。
> 当 Bob 拿到这个修改后，**Bob 的程序可能会出问题**，因为 **`Student` 对象返回的不是预期的 `id`**。
> **在 Java 中，解决方式建议将该方法声明为 `final`**——但这只是"建议"，编译器不会帮你。
> **在 Scala 中，`override` 让编译器在 Bob 重新编译时直接报错**，把问题暴露在编译期。

**调用超类方法**：在 Scala 中调用超类的方法和 Java 完全一样，使用 **`super`** 关键字：

```scala
class Employee extends Person {
  ...
  override def toString = super.toString + "[salary=" + salary + "]"
}
```

> [!warning] 原文笔误（8.2 两处）
> ① 语料两个示例都写作 **`public class Person` / `public class Employee`** —— **Scala 没有 `public` 关键字**（回看 5.1），应为 `class`。
> ② `super.toString + "[salary="+salary="]"` 末尾多了一个 ** stray 的 `="`**，正确应为 **`+ "[salary=" + salary + "]"`**。

#### 8.3 类型检查和转换

```scala
if (p.isInstanceOf[Employee]) {
  val s = p.asInstanceOf[Employee]   // s 的类型为 Employee
  ...
}
```

| 情况 | 结果 |
|---|---|
| `p` 指向 `Employee` 类**以及其子类**的对象 | `p.isInstanceOf[Employee]` **成功** |
| `p` 是 `null` | `p.isInstanceOf[Employee]` 返回 **`false`**；`p.asInstanceOf[Employee]` 返回 **`null`** |
| `p` 不是 `Employee` | `p.asInstanceOf[Employee]` **抛出异常** |

**精确类型测试**（排除子类）：如果想测试 `p` 指向的是**一个 `Employee` 对象但又不是其子类**，可以用：

```scala
if (p.getClass == classOf[Employee])
```

- **`classOf` 定义在 `scala.Predef` 对象中，因此会被自动引入**（呼应 7.10）。

> [!note] 核心考点：优先用模式匹配
> **与类型检查和转换相比，模式匹配通常是更好的选择**：
>
> ```scala
> p match {
>   case s: Employee => ...   // 将 s 作为 Employee 处理
>   case _ =>                 // p 不是 Employee
> }
> ```
>
> 原因：模式匹配**一步完成"测试 + 转换 + 绑定"**，不会忘记提前 `isInstanceOf`，也没有 `asInstanceOf` 的崩溃风险。详见第 14 章 **模式匹配**。

> [!warning] 原文笔误
> 语料把方法名写成 **`asInstnaceOf`**（8.3 第 1 点与标题），正确是 **`asInstanceOf`**（`Instance` 拼写错位）。

#### 8.4 受保护字段和方法

1. 可以将字段或方法声明为 **`protected`**。这样**成员可以被任何子类访问，但不能从其他位置看到**。
2. **与 Java 不同，`protected` 的成员对于类所属的包而言，是不可见的。**

> [!note] Scala vs Java 的 `protected` 对照
>
> | 语言 | `protected` 成员的可见范围 |
> |---|---|
> | Java | 子类 **+ 同包** |
> | Scala | **仅子类**（不含同包） |
>
> 想让同包可见，Scala 需要显式写 `protected[包名]`（见 7.6）。

#### 8.5 超类的构造

**① 辅助构造器的限制**：

> [!note] 核心考点
> **辅助构造器永远不可能直接调用超类的构造器。** 它要么：
> - 调用**主构造器**，主构造器调用超类的构造器；要么
> - 调用**其他辅助构造器**，其他辅助构造器再调用主构造器，主构造器调用超类的构造器。
>
> 一句话：**只有主构造器才能调 `super(...)`，辅助构造器只能通过主构造器间接触达。**

**② 主构造器与超类构造交织**：主构造器和类定义交织在一起，**调用超类构造器的方式也同样交织在一起**：

```scala
class Employee(name: String, age: Int, val salary: Double) extends Person(name, age)
```

- **将类和构造器交织在一起可以得到更精简的代码。**
- 注意：`Employee` 的 `name`、`age` **不带 `val`/`var`**，因为它们只是要**透传给超类构造器**的参数（回想 5.7：不带 `val/var` 且不被方法使用时，不生成字段）。

#### 8.6 重写字段

**机制**：Scala 字段由**一个私有字段和 getter/setter 方法**组成，**可以用另一个同名 `val` 字段重写一个 `val`（或不带参数的 `def`）**。子类有一个私有字段和一个公有的 getter 方法，**而这个 getter 方法重写了超类的 getter 方法**。

```scala
class Person(val name: String) {
  override def toString = getClass.getName + "[name=" + name + "]";
}
class SecretAgent(codename: String) extends Person(codename) {
  override val name = "secret"
  override val toString = "secret"
}
```

**重写规则（必背表格）**：

| 声明 | 可以重写什么 |
|---|---|
| **`def`** | **只能重写另一个 `def`** |
| **`val`** | **只能重写另一个 `val` 或不带参数的 `def`** |
| **`var`** | **只能重写另一个抽象的 `var`** |

> [!warning] 为什么 `var` 的限制最严
> `var` 随时可以用 getter/setter 来重新实现，**不过，扩展类就没得选，它们不能用 getter/setter 对重写 `var`**。
> 换句话说，**如果你给的是 `var`，所有的子类都只能被动接受**。
> 原因：`var` 会生成**一对** `getter` + `setter`，而重写必须整体替换——语义上无法用不同实现"部分替换"。

#### 8.7 匿名子类

可以通过**带有定义或重写的代码块**的方式创建一个匿名的子类：

```scala
val alien = new Person("Fred") {
  def greeting = "Greetings, Earthling!"
}
```

- 它创造出一个**结构类型**的对象，该类型标记为 **`Person{def greeting: String}`**。
- **可以用这个类型作为参数类型的定义**：

```scala
def meet(p: Person{def greeting: String}) {
  println(p.name + p.greeting)
}
```

> [!info] 与第 18 章的连接
> `Person{def greeting: String}` 就是**结构类型（structural type）**——"只要你有这个方法，我就认你"。
> 第 18 章会正式讲它，并指出其**底层靠反射实现，性能较差**，Hot path 上慎用。

#### 8.8 抽象类

可以用 **`abstract`** 关键字标记不能被实例化的类，通常是因为**它们的某些方法没有被完整定义**：

```scala
abstract class Person(val name: String) {
  def id: Int   // 没有方法体 --- 这是一个抽象方法
}
```

- 每个人都有一个 ID，不过并不知道如何计算它。**每个具体的 `Person` 子类都需要给出 `id` 方法。**
- **不需要对抽象方法使用 `abstract` 关键字，只是省去其方法体。**
- **如果某个类存在至少一个抽象方法，则该类必须声明为 `abstract`。**

**在子类中重写超类的抽象方法时，不需要使用 `override` 关键字**：

```scala
class Employee(name: String) extends Person(name) {
  def id = name.hashCode   // 不需要 override 关键字
}
```

> [!note] 记忆锚点
> `override` 只在**重写一个已有具体实现**时**必须**；重写**抽象**成员时可省（因为没有任何实现可能被意外覆盖）。

#### 8.9 抽象字段

除了抽象方法，类还可以拥有**抽象字段**。**抽象字段就是一个没有初始值的字段**：

```scala
abstract class Person {
  val id: Int        // 没有初始化 -- 这是一个带有抽象的 getter 方法的抽象字段
  var name: String   // 另一个抽象字段 -- 带有抽象的 getter 和 setter 方法
}
```

- 该类为 `id` 和 `name` 字段定义了**抽象的 getter 方法**，为 `name` 字段定义了**抽象的 setter 方法**。
- **生成的 Java 类并不带字段。**

**具体子类必须提供具体的字段**：

```scala
class Employee(val id: Int) extends Person {  // 子类有具体的 id 属性
  var name = ""                                // 和具体的 name 属性
}
```

- 和方法一样，**子类中重写超类中的抽象字段时，不需要 `override` 关键字**。

**随时用匿名类型定制抽象字段**：

```scala
var fred = new Person {
  val id = 1729
  var name = "Fred"
}
```

#### 8.10 构造顺序和提前定义

> [!warning] 本章最反直觉的一节
> **当你在子类中重写 `val` 并且在超类的构造器中使用该值的话，其行为并不那么显而易见。**

```scala
class Creature {
  val range: Int = 10
  val env: Array[Int] = new Array[Int](range)
}
class Ant extends Creature {
  override val range = 2
}
```

- **`range` 值在超类的构造器中用到了，而超类的构造器先于子类运行。**

**构造器执行 7 步（必背）**：

| 步 | 发生了什么 |
|---|---|
| ① | `Ant` 的构造器在做它自己的构造之前，**调用 `Creature` 的构造器** |
| ② | `Creature` 的构造器**将它的 `range` 字段设为 10** |
| ③ | `Creature` 的构造器为了初始化 `env` 数组，**调用 `range()` 取值器** |
| ④ | **该方法被重写**以输出（**还未初始化的**）`Ant` 类的 `range` 字段值 |
| ⑤ | **`range` 方法返回 0**（这是对象被分配空间时所有整型字段的初始值） |
| ⑥ | **`env` 被设为长度为 0 的数组** |
| ⑦ | `Ant` 构造器继续执行，**将其 `range` 字段设为 2** |

**结论**：虽然 `range` 字段最终被设成了 2，但是 **`env` 被设成了长度为 0 的数组**。**构造器内不应该依赖 `val` 的值。**

**三种解决方式**：

| # | 方案 | 评价 |
|---|---|---|
| ① | 将 `val` 声明为 **`final`** | 这样很安全**但并不灵活** |
| ② | 在超类中将 `val` 声明为 **`lazy`** | 这样很安全**但并不高效** |
| ③ | 在子类中使用**提前定义（early definition）语法** | 推荐 |

**提前定义语法**——让你可以在**超类的构造器执行之前**初始化子类的 `val` 字段：

```scala
class Ant extends {
  override val range = 2
} with Creature
```

> [!note] 关键解析
> - **`extends` 后面先跟一个块 `{}`，再用 `with` 接超类的类名**。**超类的类名前的 `with` 关键字，这个关键字通常用于指定用到的特质。**
> - **提前定义的等号右侧只能引用之前已有的提前定义，而不能使用类中的其他字段或方法。**
> - 即：`extends { val a = 1; val b = a + 1 } with Creature` ✅；`extends { val b = a + 1 } with Creature`（`a` 是普通字段）❌。

#### 8.11 Scala 继承层级

> [!info] 建议复习原书图表：第 8 章继承层级图
> 语料以 ASCII 图给出。**核心结论**：**`Any` 是整个层次的唯一根节点**，`AnyVal`（值类型）与 `AnyRef`（引用类型）是它的两个直接分支；`Null` 是**所有 `AnyRef` 的子类**，`Nothing` 是**所有类型的子类**（在图的另一端）。

**ASCII 图（按语料原样重排）**：

```
                    <<trait>>
                      Nothing
                         ↓                    <<trait>>
                       Any                      Null
                        ↑                        ↓
|-----------------------↑----------------------|   ↓
|                                              |   ↓
AnyVal                    <<trait>>          AnyRef
<<trait>>                ScalaObject            ↑
                             ↑              |----↑-----|
                             ↑              |          |
                             ↑----------Scala       Java
                                        classes     classes
```

**七条要点（逐条必背）**：

| # | 要点 |
|---|---|
| ① | **与 Java 中基本类型相对应的类，以及 `Unit` 类型，都扩展自 `AnyVal`** |
| ② | **所有其他类都是 `AnyRef` 的子类，`AnyRef` 是 Java 中 `Object` 的同义词** |
| ③ | **`AnyVal` 和 `AnyRef` 都继承自 `Any` 类，而 `Any` 类是整个继承层次的根节点** |
| ④ | **`Any` 类定义了 `isInstanceOf`、`asInstanceOf` 方法，以及用于相等性判断和哈希码的方法** |
| ⑤ | **`AnyVal` 并没有追加任何方法。它只是所有值类型的一个标记** |
| ⑥ | **`AnyRef` 类追加了来自 `Object` 类的监视方法 `wait` 和 `notify`/`notifyAll`，同时提供了一个带函数参数的方法 `synchronized`** |
| ⑦ | **所有 Scala 类都实现 `ScalaObject` 这个标记接口** |

第 ⑥ 条的 `synchronized` 用法：

```scala
account.synchronized { account.balance += amount }
```

> [!note] 关键解析
> 这个方法**等同于 Java 中的 `synchronized` 块**，但它是**带函数参数的方法**——所以能写成 `obj.synchronized { ... }` 这种看起来像语言关键字的形式。
> 这是第 12 章「控制抽象」的经典例子：**用高阶函数模拟语言结构**。

**继承层次的另一端：`Nothing` 和 `Null`**：

| 类型 | 说明 |
|---|---|
| **`Null`** | **唯一实例是 `null` 值**。可以将 `null` 赋值给**任何引用**，但**不能赋值给值类型的变量**——**不能将 `Int` 设为 `null`** |
| **`Nothing`** | **没有实例**，它对于**泛型结构**十分常用 |

**`Nothing` vs `Unit` vs Java `void`（易混三兄弟）**：

> [!warning] 核心考点
> **`Nothing` 类型和 Java 中的 `void` 不同。`void` 由 `Unit` 类型表示**，该类型**只有一个值，即 `()`**。
> **`Unit` 不是任何其他类型的超类**，但**编译器依然允许任何值被替换成 `()`**：
>
> ```scala
> def printAny(x: Any)  { println(x) }
> def printUnit(x: Unit) { println(x) }
>
> printUnit("Hello")   // 可以将 "Hello" 替换成 ()，打印出 ()
> ```
>
> 三者定位：**`Unit` = "有一个值 `()`"（对应 void）；`Null` = "有一个值 `null`"；`Nothing` = "没有任何值"（bottom type，是所有类型的子类型）**。
> 回看 2.12 节：`throw` 的类型就是 `Nothing`，正因如此它才能和 `Double` 分支共存。

> [!warning] 原文笔误
> 语料写作「另一端是 `Nothing` 和 **`NUull`** 类型」—— 应为 **`Null`**。

#### 8.12 对象相等性

**`eq` vs `equals`**：

| 方法 | 定义位置 | 语义 |
|---|---|---|
| **`eq`** | `AnyRef` | **检查两个引用是否指向同一个对象**（引用相等，等价于 Java 的 `==`） |
| **`equals`** | `AnyRef` | **默认调用 `eq`**；实现类时**应该重写 `equals`**，以提供一个与实际情况相称的相等性判断 |

```scala
final override def equals(other: Any) = {
  val that = other.asInstanceOf[Item]
  if (that == null) false
  else description == that.description && price == that.price
}
```

> [!warning] 易错点
> **确保 `equals` 参数类型为 `Any`，否则无法覆盖 `AnyRef` 的 `equals` 方法。**
> 写成 `def equals(other: Item)` 不会报错，但那是**重载（overload）而非重写（override）**——`Map`/`Set` 里查找时会走不到你的实现。**这是 Scala 里最常见的 equals bug。**

**`hashCode` 契约**：**当定义 `equals()` 时，记得同时也定义 `hashCode`。只使用相等性测试时使用的字段定义 `hashCode`**：

```scala
final override def hashCode = 13 * description.hashCode + 17 * price.hashCode
```

> [!note] 关键解析
> 上面用了 **13 和 17 两个质数**做乘法因子——这是《Effective Java》推荐的写法，能减少哈希碰撞。
> 注意这里的 `equals`/`hashCode` 都标了 **`final`**（回看 8.1：Scala 的 `final` = 不可被重写），防止子类破坏契约。
> 顺带一提：Scala 的 **`==` 就是 `equals`**（对引用类型），它已经帮你做了 `null` 检查；想做引用相等请用 **`eq`**。

---

### 第 9 章 文件和正则表达式

> [!abstract] 本章主线
> 一句话概括 Scala 的文件 I/O 哲学：**读有 `scala.io.Source`，写和二进制一律用 Java 类库**。
> 后面三节是 Scala 独有风味：**进程控制（`!` / `!!` / `#|` / `#>`）**、**序列化**、**正则表达式 + 模式匹配**。
> 额外的隐藏彩蛋：**9.7 第 0 点系统总结了 `_` 的 6 种含义** —— 这是全书的"下划线大全"，必须背。

#### 9.1 读取行

要读取文件中的所有行，可以调用 **`scala.io.Source`** 对象的 **`getLines`** 方法：

```scala
import scala.io.Source

// 第二个参数缺省的话使用当前平台缺省的字符编码
val source = Source.fromFile("myFile.txt", "UTF-8")
val lineIterator = source.getLines
```

- 结果是一个**迭代器**，它可以用于逐条处理这些行：`for (l <- lineIterator) 处理 l`
- 也可以对迭代器应用 **`toArray` 或 `toBuffer`** 方法，将这些行放到数组或数组缓冲当中：

```scala
val lines = source.getLines.toArray
```

- 想把整个文件读取成一个字符串，更简单：`val contents = source.mkString`
- **需要 `close` `Source` 对象。**

> [!warning] 易错点：`Source` 必须关闭
> `Source.fromFile` 返回的 `BufferedSource` **持有文件句柄**，不 `close()` 会**泄漏文件描述符**。
> 注意 `source.getLines` 是**惰性迭代器**——**必须在使用完迭代结果之后再 close**，否则会读到空。

#### 9.2 读取字符

**`Source` 本身就是 `Iterator[Char]`**——要从文件中读取单个字符，可以直接把 `Source` 对象当做迭代器，因为 **`Source` 类扩展自 `Iterator[Char]`**：

```scala
for (c <- source) 处理 c
```

**" peek 但不消费"**：如果想查看某个字符又不处理掉它，调用 `Source` 的 **`buffered`** 方法。这样就可以用 **`head`** 方法查看下一个字符，但同时**并不把它当做是已处理的字符**：

```scala
val source = Source.fromFile("myfile.txt", "UTF-8")
val iter = source.buffered
while (iter.hasNext) {
  if (iter.head 是符合预期的)
    处理 iter.next
  else
    ...
}
source.close()
```

- 或者，如果你的文件不是很大，也可以把它读成一个字符串进行处理：`val contents = source.mkString`

#### 9.3 读取词法单元和数字

**读取源文件所有以空格隔开的词法单元**：

```scala
val tokens = source.mkString.split("\\S+")
```

> [!warning] 原文笔误：`\S+` 应为 `\s+`
> 语料写的是 **`split("\\S+")`**。**`\S` 表示"非空白字符"，`\s` 表示"空白字符"**——大小写完全相反。
> 想"以空格隔开切分"，正确写法是 **`split("\\s+")`**。用 `\S+` 会切出一堆空串/错乱结果。

**把字符串转换成数字**，可以用 **`toInt` 或 `toDouble`** 方法。如果有一个包含了浮点数的文件，则可以将它们统统读取到数组中：

```scala
val numbers = for (w <- tokens) yield w.toDouble
// 或者
val numbers = tokens.map(_.toDouble)
```

**从控制台读取数字**：`var age = readInt()`

#### 9.4 从 URL 或其他源读取

`Source` 对象有读取**非文件源**的方法：

```scala
val source1 = Source.fromURL("http://horstmann.com", "UTF-8")
val source2 = Source.fromString("Hello,World")
val source3 = Source.stdin      // 从标准输入读取
```

> [!warning] 原文笔误
> 语料 URL 写作 **`http://horstamnn.com`** —— 应为 **`horstmann.com`**（全书作者的域名，多了一个 `n`；9.10 与 9.9 中同样出现）。

#### 9.5 读取二进制文件

> [!note] 核心考点
> **Scala 没有提供读取二进制文件的机制。需要使用 Java 类库。**

```scala
val file = new File(filename)
val in = new FileInputStream(file)
val bytes = new Array[Byte](file.length.toInt)
in.read(bytes)
in.close()
```

> [!warning] 注意 `file.length.toInt`
> `File.length` 返回 **`Long`**，而数组长度必须是 `Int`——所以必须 **`.toInt`**。
> 若文件 > 2GB，`toInt` 会溢出成负数 → `NegativeArraySizeException`。**大文件别这么写。**

#### 9.6 写文件

> [!note] 核心考点
> **Scala 没有内建的对写入文件的支持。要写入文本文件，可使用 `java.io.PrintWriter`。**

```scala
val out = new PrintWriter("numbers.txt")
for (i <- 1 to 100) out.println(i)
out.close()
```

**格式化输出**：当传递数字给 `println` 时，**编译器要求将 `i` 转换成 `AnyRef` 类型**，为了避免这个麻烦，可以使用 **`String` 类的 `format`**：

```scala
out.println("%6d %10.2f".format(quantity, price))
```

> [!note] 关键解析
> `println(x: Any)` 接受 `Any`，传 `Int` 时会触发**装箱**（`Int → java.lang.Integer`，即 `AnyRef`）。
> 用 `format` 先转成 `String` 可以**避免这次装箱**，这在写大文件时是可观的开销节省。

#### 9.7 访问目录

##### 9.7.0 `_` 的含义（本章隐藏重点，全书最实用的一张表）

| # | 含义 | 示例 |
|---|---|---|
| ① | 作为**"通配符"**，类似 Java 中的 `*` | `import scala.math._` |
| ② | **`:_*`** 作为一个整体，告诉编译器**你希望将某个参数当作参数序列处理** | `val s = sum(1 to 5: _*)` |
| ③ | **指代一个集合中的每个元素**（匿名函数占位符） | `a.filter(_ % 2 == 0).map(2 * _)` |
| ④ | 在元组中，用方法 **`_1`、`_2`、`_3`** 访问组员 | `a._2`（**其中句点可以用空格替代**） |
| ⑤ | 使用**模式匹配**获取元组组员时，不需要的部件位置上使用 `_` | `val (first, second, _) = t` |
| ⑥ | **下划线 `_` 代表某一类型的默认值** | `Int` → **`0`**；`Double` → **`0.0`**；**引用类型 → `null`** |

> [!warning] 原文笔误
> 语料 ③ 的第二个例子 **`val bSorted = b.sorted(_`** —— **代码不完整，括号没闭合，且 `sorted` 不接受参数**。
> 结合 3.5 节的上下文，本意应为 **`val bSorted = b.sortWith(_ > _)`**（带比较器的排序）。如实标注原文此处缺失。

##### 9.7.1 遍历目录

**Scala 中没有"正式的"用来访问某个目录中的所有文件，或者递归遍历所有目录的类。** 一些替代方案：

```scala
import java.io.File
def subdirs(dir: File): Iterator[File] = {
  val children = dir.listFiles.filter(_.isDirectory)
  children.toIterator ++ children.toIterator.flatMap(subdirs _)
}
```

利用这个函数，可以像这样访问所有子目录：

```scala
for (d <- subdirs(dir)) ...
```

> [!note] 关键解析
> - `subdirs _` 是 **2.10/18.8.1 节的"方法转函数"**写法，因为 `flatMap` 需要一个函数参数。
> - **`children.toIterator` 被用了两次**（一次直接 `++`，一次 `flatMap`）——这是因为 `Iterator` **只能消费一次**，第二次必须重新生成。**直接复用同一个 Iterator 会导致第二次读到空。**

#### 9.8 序列化

**声明一个可序列化的类**：

```scala
@SerialVersionUID(42L) class Person extends Serializable {}
```

- **`Serializable` 在 `scala` 包中，不需要显式引入。**
- **如果能接受缺省的 ID，也可以略去 `@SerialVersionUID`。**

**序列化和反序列化（按常规方式）**：

```scala
val fred = new Person(...)
import java.io._

val out = new ObjectOutputStream(new FileOutputStream("/tmp/test.obj"))
out.writeObject(fred)
out.close()

val in = new ObjectInputStream(new FileInputStream("/tmp/test.obj"))
val savedFred = in.readObject().asInstanceOf[Person]
```

- **Scala 集合类都是可序列化的，可以把它用作序列化类的成员。**

#### 9.9 进程控制

**设计目标**：Scala 的设计目标之一就是**能在简单的脚本化任务和大型程序之间保持良好的伸缩性**。**`scala.sys.process` 包提供了用于与 shell 交互的工具，可以用 Scala 编写 shell 脚本**。

```scala
import scala.sys.process._
"ls -al .." !        // 执行结果被打印到标准输出
```

> [!note] 关键解析
> **`sys.process` 包含了一个字符串到 `ProcessBuilder` 对象的隐式转换。`!` 操作符执行的就是这个 `ProcessBuilder` 对象。**
> 即：`"ls -al .."` 是 `String`，被**隐式转换**（第 21 章 **隐式转换**）成 `ProcessBuilder`，然后 `!` 才是它的方法。

**操作符总表（必背）**：

| 操作符 | 含义 |
|---|---|
| **`!`** | 执行命令，**输出到标准输出**；**返回结果是被执行程序的返回值：程序执行成功的话就是 0，否则就是显示错误的非 0 值** |
| **`!!`** | 输出**以字符串形式返回**：`val result = "ls -al .." !!` |
| **`#\|`** | **管道**：`"ls -al .." #\| "grep sec" !` |
| **`#>`** | **重定向输出到文件**（覆盖）：`"ls -al ..." #> new File("output.txt") !` |
| **`#>>`** | **追加**到文件末尾而不是从头覆盖：`"ls -al .." #>> new File("output.txt") !` |
| **`#<`** | 把某个文件的内容**作为输入**：`"grep sec" #< new File("output.txt") !` |
| **`#&&`** | `p #&& q`：**如果 p 成功，则执行 q** |

**从 URL 重定向到输入**：

```scala
"grep Scala" #< new URL("http://horstmann.com/index.html") !
```

> [!note] 记忆锚点
> **进程库使用 shell 操作符 `|` `>>` `<<` `<` `&&` `||`，只不过给它们加上前缀 `#`。**
> 为什么加 `#`？因为 **`|`、`&&` 等符号已被 Scala 用作标识符/方法名**，直接冲突，加 `#` 规避。

**自定义目录和环境变量**：如果你需要在不同的目录下运行进程，或者使用不同的环境变量，用 **`Process` 对象的 `apply` 方法**构造 `ProcessBuilder`，给出**命令和起始目录**，以及**一串 `(key, value)` 对偶**来设置环境变量：

```scala
val p = Process(cmd, new File(dirName), ("LANG", "en_US"))
"echo 42" #| p !      // 用 ! 操作符执行它
```

> [!warning] 原文笔误
> 语料中出现中文引号 **`”ls -al .." #>> ...`**（左引号是全角 `”`），应为半角 `"`。

#### 9.10 正则表达式

**完整示例（原样保留）**：

```scala
object RegExpressOps {
  def main(args: Array[String]) {
    // regex 的类型是 scala.util.matching.Regex
    val regex = "[0-9]+".r

    for (matchString <- regex.findAllIn("aaa, bbb")) println(matchString)

    // 找到首个匹配项
    for (matchString <- regex.findFirstIn("aaa, bbb")) println(matchString)

    val numPattern = """([0-9]+) ([a-z]+)""".r
    val line = "9242 spark"
    line match {
      case numPattern(num, blog) => println(num + "\t" + blog)
      case _ => println("none..")
    }
  }
}
```

**要点拆解**：

| 要点 | 说明 |
|---|---|
| 构造 `Regex` | **字符串 `.r`**（`StringOps`/`StringContext` 提供的方法），类型是 **`scala.util.matching.Regex`** |
| 找所有匹配 | **`findAllIn`** —— 返回 `MatchIterator` |
| 找首个匹配 | **`findFirstIn`** —— 返回 `Option[String]`（所以用 `for` 遍历 0 或 1 次） |
| 分组提取 | **`"""([0-9]+) ([a-z]+)""".r`** 带捕获组，配合模式匹配 `case numPattern(num, blog)` 绑定 |
| 三引号 | **`"""..."""`** 是原始字符串，**正则里的 `\` 不用转义** |

> [!warning] 原文示例的一个逻辑问题
> `regex` 是 `[0-9]+`（匹配数字），但 `findAllIn("aaa, bbb")` / `findFirstIn("aaa, bbb")` 的输入串里**没有任何数字**——**这两个循环不会打印任何东西**。
> 若要演示效果，输入应类似 `"99 bottles, 98 bottles"`。如实标注：语料示例的**模式与输入不匹配**。

> [!note] 核心考点：正则 + 模式匹配
> `case numPattern(num, blog) =>` 这一行的底层机制是 **`Regex` 的 `unapplySeq`**——即**提取器**。
> 这正是第 11 章 `unapply` 和第 14 章 **模式匹配** 的交叉点：**任何带 `unapply`/`unapplySeq` 的对象都能出现在 `case` 后面**。

---

### 第 10 章 特质

> [!abstract] 本章主线
> **特质**（trait）是 Scala 对"多重继承"给出的答案：**用线性化（linearization）代替多重继承**。
> 全章的关键是 **10.5 叠加在一起的 trait** —— `super.log` 在 trait 里**不是**"调父类"，而是"**调线性化链条上的下一个**"，**顺序由 `with` 的书写顺序从右往左决定**。
> 三个必考点：**`abstract override`（10.6）**、**构造顺序与提前定义（10.10/10.11）**、**自身类型 `this: T =>`（10.13）**。

> [!info] 编号说明
> 语料从 `10.3 带有具体实现的特质` 直接跳到 `10.5 叠加在一起的特质`，**没有 10.4**。如实标注原文缺口。

#### 10.1 为什么没有多重继承

1. **Scala 也不提供多重继承。**
2. Scala 提供**"特质"而非接口**，**特质可以同时拥有抽象方法和具体方法，而类可以实现多个特质**。

> [!note] trait vs Java interface 一句话区别
> Java 接口（Java 8 前）**只能有抽象方法**；**trait 可以既有抽象方法又有具体方法**，且**可带字段**——**比起 Java 接口，特质跟类更像**。

#### 10.2 当做接口使用的特质

**声明一个特质**：

```scala
trait Logger {
  def log(msg: String)   // 这是个抽象方法
}
```

- **不需要将方法声明为 `abstract`，特质中未被实现的方法默认是抽象的。**

**子类给出实现**：

```scala
class ConsoleLogger extends Logger {
  def log(msg: String) { println(msg) }   // 不需要 override
}
```

- 注意：**实现 trait 的抽象方法时不需要 `override`**（同 8.8 抽象类的规则）。

**多个特质用 `with`**：如果你需要的特质不止一个，可以用 **`with`** 关键字添加额外的特质：

```scala
class ConsoleLogger extends Logger with Cloneable with Serializable
```

- **`Cloneable` 和 `Serializable` 是 Java 接口，所有 Java 接口都可以作为 Scala 特质使用。**

> [!warning] 原文笔误
> 语料写作 **`Conleable`**（应为 **`Cloneable`**）和 **`Scacla`**（应为 **`Scala`**）。

#### 10.3 带有具体实现的特质

**在 Scala 中，特质方法并不需要一定是抽象的**，可以把 `ConsoleLogger` 变成一个特质：

```scala
trait ConsoleLogger {
  def log(msg: String) { println(msg) }
}
```

**使用它**：

```scala
class SavingAccount extends Account with ConsoleLogger {
  def withdraw(amount: Double) {
    if (amount > balance) log("Insufficient")
    else balance -= amount
  }
}
```

> [!warning] 核心考点：具体 trait 的代价
> **让特质拥有具体行为存在一个弊端：当特质改变时，所有混入该特质的类都必须被重新编译。**
> （对比：只有抽象方法的接口不会传递实现，二进制兼容性更好。）

#### 10.5 叠加在一起的特质

**可以为类或对象添加多个互相调用的特质，从最后一个开始**——对于**需要分阶段加工处理某个值**的场景很有用。

```scala
trait Logged {
  def log(msg: String) {}
}

trait TimestampLogger extends Logged {      // Logged 也是一个特质，有 log 方法
  override def log(msg: String) {
    super.log(new java.util.Date() + " " + msg)
  }
}
```

> [!note] 本章最核心的一句话
> **对于特质来说，`super.log` 并不同类那样的含义。`super.log` 调用的是特质层级中的下一个特质，具体是哪一个，要根据特质添加的顺序来决定。**
> **一般来说，特质从最后一个开始被处理。**

```scala
val acct1 = new SavingAccount with ConsoleLogger with TimestampLogger with ShortLogger
val acct2 = new SavingAccount with ConsoleLogger with ShortLogger with TimestampLogger
```

从 `acct1` 取款，得到这样一条信息：

```
Sun Feb 06 17:45:15 ICT 2011 Insufficient ...
```

- **`ShortLogger` 的 `log` 方法先执行，然后它的 `super.log` 调用 `TimestampLogger`。**

> [!warning] 难点：无法从源码判断 `super.xxx` 会执行哪里
> **对特质而言，无法从源码判断 `super.xxx` 会执行哪里的方法，确切的方法依赖于使用这些特质的对象或类给出的顺序。**
> **这使得 `super` 相比在传统的继承关系中灵活得多**（也是它难读的原因）。
> 记忆口诀：**从右往左**（最后 `with` 的先执行）。

**显式指定调用哪一个特质**——要控制具体哪一个特质的方法被调用，则可以在**方括号**中给名称：

```scala
super[ConsoleLogger].log(...)
```

- **这里给出的类型必须是直接超类，无法使用继承层次级中更远的特质或类。**

#### 10.6 在特质中重写抽象方法

**问题**：用时间特质来扩展一个只有抽象方法的 trait：

```scala
trait Logger {
  def log(msg: String)   // 这是个抽象方法
}
trait TimestampLogger extends Logger {
  override def log(msg: String) {          // 重写抽象方法
    super.log(new java.util.Date() + " " + msg)   // super.log 定义了吗？
  }
}
```

> [!warning] 这段代码**不能编译**
> **`TimestampLogger` 不能编译了，编译器将 `super.log` 调用标记为错误。**
> 原因：**Scala 认为 `TimestampLogger` 依旧是抽象的，它需要混入一个具体的 `log` 方法。**
> `super.log` 指向的 `Logger.log` 是**抽象的**，无从调用。

**解决：必须给方法打上 `abstract` 关键字以及 `override` 关键字**：

```scala
abstract override def log(msg: String) {
  super.log(new java.util.Date() + " " + msg)
}
```

> [!note] 核心考点：`abstract override` 的语义
> - **`abstract`** = 本方法在本 trait 里**仍然不完整**（要等混入具体 `log` 后才完整）。
> - **`override`** = 我确实在重写超类的 `log`。
> - 二者合起来的效果：**声明"我实现了这个方法，但我的实现依赖一个稍后才被混入的 `super` 实现"。**
> 这正是 5.9 节 **AOP 实现** 里 `abstract override def doAction` 的原理。

> [!warning] 原文笔误
> 语料把 trait 名写成 **`TimsstampLogger`**（10.5 与 10.6 两处），应为 **`TimestampLogger`**。

#### 10.7 当做富接口使用的特质

**特质可以包含大量工具方法，这些工具方法可以依赖一些抽象方法来实现**：

```scala
trait Logger {
  def log(msg: String)                            // 唯一的抽象方法
  def info(msg: String)   { log("INFO: " + msg) }  // 以下都是"富"方法
  def warn(msg: String)   { log("WARN: " + msg) }
  def severe(msg: String) { log("SEVERE: " + msg) }
}
```

**使用特质的类**——只需实现那个抽象方法，就白得一堆工具方法：

```scala
class SavingAccount extends Account with Logger {
  def withdraw(amount: Double) {
    if (amount > balance) severe("Insufficient")
    else balance -= amount
  }

  override def log(msg: String) { println(msg); }   // 只需实现 log
}
```

> [!note] 关键解析
> 这是 **模板方法模式** 的天然实现：trait 定义"骨架 + 大量便利方法"，留下一个抽象钩子 `log`。
> 对比 Java 8 的 default method：Scala 的 trait **从一开始**就这么设计，且**能带状态**。

#### 10.8 特质中的具体字段

**特质中的字段可以是具体的，也可以是抽象的。如果你给出了初始值，那么字段就是具体的**：

```scala
trait ShortLogger extends Logged {
  val maxLength = 15   // 具体字段
}
```

- 使用该特质的类**自动获得一个 `maxLength` 字段**。
- **这些字段不是被继承的，它们只是简单被加入到子类。**

```scala
class SavingAccount extends Account with ConsoleLogger with ShortLogger {
  var interest = 0.0
  def withdraw(amount: Double) {
    if (amount > balance) log("Insufficient")
    else ...
  }
}
```

> [!note] 关键解析：内存布局
> 假设 `Account` 有一个字段 `balance`，`interest` 是子类的一个字段。
> **`SavingAccount` 对象由超类的字段，以及任何子类中定义的字段构成。`maxLength` 被作为子类的一个字段，而不是从超类继承的。**
> 即：trait 的字段被**"平铺"进最终类**，这正是 10.14 讲的 `$init$` 机制。

> [!warning] 原文笔误
> 语料多处把 `amount` 写成 **`amout`**、`Insufficient` 写成 **`Insufficnt`**、`interest` 写成 **`insert`**。

#### 10.9 特质中的抽象字段

**特质中未被初始化的字段在具体子类中必须被重写**：

```scala
trait ShortLogger extends Logged {
  val maxLength: Int   // 抽象字段
  override def log(msg: String) {
    super.log( if (msg.length <= maxLength) msg else msg.substring(0, maxLength - 3) )
  }
}
```

**使用该特质的类必须实现 `maxLength` 字段**：

```scala
class SavingAccount extends Account with ConsoleLogger with ShortLogger {
  val maxLength = 20   // 不需要 override
  ...
}
```

> [!note] 对比 10.8
> **给了初始值 = 具体字段（子类白得）；没给初始值 = 抽象字段（子类必须补）。**
> 子类补充时**不需要 `override`**（因为是抽象字段，同 8.9）。

#### 10.10 特质构造顺序

**特质也有构造器**：

```scala
trait FileLogger extends Logger {
  val out = new PrintWriter("app.log")          // 这是特质构造器的一部分
  out.println("# " + new Date().toString)       // 同样是特质构造器的一部分

  def log(msg: String) { out.println(msg); out.flush() }
}
```

- **这些语句在任何混入该特质的对象在构造时都会被执行。**

**构造器执行顺序（五条，必背）**：

| # | 顺序规则 |
|---|---|
| ① | **首先调用超类的构造器** |
| ② | **特质构造器在超类构造器之后、类构造器之前执行** |
| ③ | **特质由左到右被构造** |
| ④ | **每个特质中，父特质先被构造** |
| ⑤ | **如果多个特质共有一个父特质，而那个父特质已经被构造，则不会被再次构造** |

> [!note] 注意 ③ 与 10.5 的"从右往左"不矛盾
> - **构造顺序**：**从左到右**（`with A with B` → 先 A 后 B）。
> - **方法调用（`super.xxx`）顺序**：**从右到左**（最后 `with` 的先被调用）。
> 这两条方向相反，**极易混淆，必须分开记**。

#### 10.11 初始化特质中的字段

**根本限制**：**特质不能有构造器参数。每个特质都有一个无参数的构造器。**

> [!note] 核心考点
> **缺少构造器参数是特质与类的唯一差别。**
> 即不能这样：
>
> ```scala
> val acct = new SavingAccount with FileLogger("myapp.log")   // ❌ 非法
> ```

**替代方案（有坑）**：

```scala
trait FileLogger extends Logger {
  val filename: String
  val out = new PrintStream(filename)
  def log(msg: String) { out.println(msg); out.flush() }
}
```

使用该特质的类可以重写 `filename` 字段。**不过这样的方案不行**：

```scala
val acct = new SavingAccount with FileLogger {
  val filename = "myapp.log";
}
```

> [!warning] 会抛运行期异常（NPE）
> **这个代码会报运行异常。**
> 原因：**`FileLogger` 的构造器先于子类构造器执行。**
> `new` 语句构造的其实是一个**扩展自 `SavingAccount` 并混入了 `FileLogger` 特质的匿名类的实例**。
> **`filename` 的初始化只发生在这个匿名子类中**；**在轮到子类前，`FileLogger` 的构造器就会抛出一个空指针异常**（此时 `filename` 还是 `null`）。
> 这与 8.10 的 `Ant`/`Creature` 是**同一个问题**。

**解决方案一：提前定义**：

```scala
val acct = new {
  val filename = "myapp.log"
} with SavingAccount with FileLogger
```

- **提前定义发生在常规的构造序列之前，在 `FileLogger` 被构造时，`filename` 已经是初始化过的了。**

**解决方案二：懒值**：

```scala
trait FileLogger extends Logger {
  val filename: String
  lazy val out = new PrintStream(filename)
  def log(msg: String) { out.println(msg) }
}
```

- **`out` 字段在初次被使用时才会初始化**。在那个时候，`filename` 字段应该已经被设置好值了。
- **不过，由于懒值在每次使用前都会检查是否已经初始化，它们并不是那么高效。**

**两种方案对比**：

| 方案 | 优点 | 缺点 |
|---|---|---|
| 提前定义 `new { val ... } with ...` | **零运行时开销** | 语法怪异，只能引用之前的提前定义 |
| `lazy val` | 写法自然 | **每次访问都要检查**（有同步开销） |

#### 10.12 扩展类的特质

**特质也可以扩展类，这个类将自动成为所有混入该特质的超类**：

```scala
trait LoggedException extends Exception with Logged {
  def log() { log(getMessage()) }
}
```

- **`log` 方法调用了从 `Exception` 超类继承下来的 `getMessage()` 方法。**

**创建一个混入该特质的类**：

```scala
class UnhappyException extends LoggedException {   // 该类扩展自一个特质
  override def getMessage() = "argh"
}
```

- **特质的超类也成为 `UnhappyException` 类的超类。**

**如果我们的类已经扩展了另一个类怎么办？只要那是特质的超类的一个子类即可**：

```scala
class UnhappyException extends IOException with LoggedException
```

- 这里的 `UnhappyException` 扩展自 `IOException`，而这个 `IOException` 已经扩展自 `Exception` 了，**混入该特质时，它的超类已经在那里了，因此不需要额外再添加**。

**如果类扩展自不相关的类，就不能再混入该特质了**：

```scala
class UnhappyFrame extends JFrame with LoggedException   // 报错
```

> [!note] 规则总结
> 混入 trait 时，**trait 的超类必须已经存在于该类的继承链上**（或者是同一个类）。
> 否则会出现"**多重继承**"——这正是 Scala 要禁止的。

#### 10.13 自身类型

**动机**：当特质扩展类时，编译器能确保的一件事是**所有混入该特质的类都认这个类作超类**。**Scala 还有另一套机制可以保证这一点——自身类型（self type）。**

**语法**：当特质以如下代码开始定义时：

```scala
this: 类型 =>
```

**它便只能被混入指定类型的子类。**

**给 `LoggedException` 用上这个特性**：

```scala
trait LoggedException extends Logged {
  this: Exception =>
  def log() { log(getMessage()) }
}
```

- **它只能被混入 `Exception` 的子类。**
- **在特质方法中，可以调用该自身类型的任何方法**。举例来说，`log` 方法中的 `getMessage()` 调用就是合法的，**因为我们知道 `this` 必定是一个 `Exception`**。

**违反约束会报错**：

```scala
val f = new JFrame with LoggedException
// 错误：JFrame 不是 Exception 的子类型，而 Exception 是 LoggedException 的自身类型
```

> [!note] 自身类型 vs 超类型（10.12 vs 10.13）
> **带有自身类型的特质和带有超类型的特质很相似，两种情况都能确保混入该特质的类能够使用某个特定类型的特性。**
>
> | 方式 | 写法 | 效果 |
> |---|---|---|
> | 扩展类 | `trait T extends Exception with Logged` | **`Exception` 成为混入类的超类**（**强制改变继承链**） |
> | **自身类型** | `trait T extends Logged { this: Exception => ... }` | **不改变继承链**，只是**约束"混入者必须已经是 `Exception`"** |
>
> 自身类型是**依赖注入 / Cake Pattern** 的基石——第 18 章会再见到它。

#### 10.14 背后发生了什么

**Scala 需要将特质翻译成 JVM 的类和接口**。不需要知道怎么做的，但**了解背后的原理对于理解特质会有帮助**。

**① 只有抽象方法的特质 → 简单地变成一个 Java 接口**：

```scala
trait Logger {
  def log(msg: String)
}
```

被翻译成：

```java
public interface Logger {
  void log(String msg);
}
```

**② 有具体方法的特质 → 接口 + 伴生类（伴生类用静态方法存放特质的方法）**：

```scala
trait ConsoleLogger extends Logger {
  def log(msg: String) { println(msg) }
}
```

被翻译成：

```java
public interface ConsoleLogger extends Logger {
  void log(String msg);
}

public class ConsoleLogger$class {   // 生成 Java 的伴生类
  public static void log(ConsoleLogger self, String msg) {
    println(msg);
  }
  ...
}
```

> [!note] 关键解析
> 具体方法被放进 **静态方法**，并把 **`this` 变成一个名为 `self` 的显式参数**。
> 实现类里那个 `log` 方法体只有一行：**转发调用 `ConsoleLogger$class.log(this, msg)`**。
> 这解释了为什么 **trait 的具体方法不能有 `super` 之外的"状态"依赖**——状态在实现类里。

**③ 特质中的字段 → 接口的抽象 getter/setter + 伴生类的 `$init$`**：

```scala
trait ShortLogger extends Logger {
  val maxLength = 15   // 具体的字段
}
```

被翻译成：

```java
public interface ShortLogger extends Logger {
  public abstract int maxLength();
  public abstract void weird_prefix$maxLength_$eq(int);
}
```

- **这些伴生类不会有任何字段，特质中的字段对应到接口的抽象 getter/setter。**
- **当某个类实现该特质，字段被自动加入。**
- **这里以 `weird` 开头的 setter 方法是需要的，用来初始化该字段**，初始化发生在伴生类的一个初始化方法内：

```java
public class ShortLogger$class {
  public void $init$(ShortLogger self) {
    self.weird_prefix$maxLength_$eq(15)
    ...
  }
}
```

- **当特质被混入类时，类将会得到一个带有 getter/setter 的 `maxLength` 字段。那个类的构造器会调用伴生类的一个初始化方法。**

**④ 如果特质扩展自某个超类，则伴生类并不继承这个超类。该超类会被任何实现该特质的类继承。**

> [!warning] 原文笔误（10.14）
> ① 语料把"伴生类"写作 **"半生类"**（10.14 第 2、3 点）——应为 **伴生类**（companion class）。
> ② Java 代码示例写作 **`vaoid log(Stri0ng msg)`** —— 应为 **`void log(String msg)`**（`void` 拼成 `vaoid`，`String` 中混入了数字 `0`）。
> ③ `def log() (log(getMessage()))` —— 括号错位，应为 **`def log() { log(getMessage()) }`**。
> ④ setter 名一处写 `weird_prefix`、一处写 `weired` 开头 —— **前后不一致**，按 10.14 主体应为 `weird_prefix`。

---

### 第 11 章 操作符

> [!abstract] 本章主线
> 一句话：**Scala 没有真正的"操作符"，一切都是方法**。
> 所以本章讲的全是"**如何给一个方法起个像操作符的名字，并让它按你期望的优先级/结合性工作**"。
> 后半章是重头戏：**`apply` / `update`（11.7）让 `f(x)` 和 `f(x)=v` 可用于任意对象**；**`unapply` / `unapplySeq`（11.8-11.10）是 **模式匹配** 的引擎**——第 14 章完全建立在这上面。

#### 11.1 标识符

**变量、函数、类等的名称统称为标识符。字母、数字、下划线和特殊符号都能作为标识符。**

> [!note] 关键解析
> 这就是 Scala 能"自定义操作符"的语言基础：**`+`、`*`、`->`、`::`、`#|` 这些符号本身就只是合法的方法名。**

#### 11.2 中置操作符

**写法**：

```scala
a 标识符 b
```

其中**标识符代表一个带有两个参数的方法**（**一个隐式的参数和一个显式的参数**）。

```scala
1 to 10          // 实际上是一个方法调用 1.to(10)
1 -> 10          // 等同于方法 1.->(10)
```

> [!note] 核心考点
> - 这样的表达式称作**中置（infix）表达式**，因为**操作符位于两个参数之间**。
> - 操作符**可以包含字母**（就像 `to`），**也可以包含操作符字符**（如 `->`）。
> - "一个隐式参数"= **接收者 `a`**（即方法调用的目标），"一个显式参数"= **括号里的 `b`**。

**自定义操作符**：要在自己定义的类中定义操作符，**用操作符名称来定义一个方法即可**：

```scala
class Fraction(n: Int, d: Int) {
  private val num = ...
  private val den = ...
  ...
  def * (other: Fraction) = new Fraction(num * other.num, den * other.den)
}
```

以上定义了操作符 `*`。

> [!warning] 原文笔误
> 语料在 Scala 类里写 **`private int num`** —— 这是 **Java 语法**，Scala 应为 **`private val num: Int`**（或 `private var`）。

#### 11.3 一元操作符

**中置操作符是二元的**（有两个参数）。**只有一个参数的操作符称为一元操作符**。

**后置操作符**：如果它出现在参数之后，就是一个后置操作符：

```scala
a 标识符        // 等同于方法调用 a.标识符()
1 toString      // 等同于 1.toString()
```

**前置操作符**：**这四个操作符 `-`、`+`、`!`、`~` 可作为前置操作符**，出现在参数之前，它们**被转换成对名为 `unary_操作符` 的方法调用**：

```scala
-a              // 等同于 a.unary_-
```

> [!note] 关键考点
> **只有 `-`、`+`、`!`、`~` 四个符号能当前置操作符**，其他符号（如 `*`、`#`）不行——编译器只会去找 `unary_*` 吗？不会，**只允许这四个**。
> 命名必须严格：定义一个前置取反操作符，方法名必须是 **`unary_-`**。

#### 11.4 赋值操作符

**形式**：`操作符=`。以下表达式：

```scala
a 操作符= b      // 等同于 a = a 操作符 b
a += b
```

> [!warning] 两条排除规则（必背）
> ① **`<=`、`>=` 和 `!=` 不是赋值操作符**。
> ② **以 `=` 开头的操作符不是赋值操作符**（`==`、`===`、`=/=` 等）。
>
> 即：判断标准是"**`=` 必须是最后一个字符，且不是第一个字符**"。
> 特例：如果 `a` 上**没有** `+=` 方法，且 `a` 是 `var`，编译器才会回退到 `a = a + b` 的展开。

#### 11.5 优先级

> [!note] 核心规则
> **后置操作符优先级低于中置操作符。**

（语料本节仅此一条。完整优先级由**操作符首字符**决定，本书此处未展开，如实标注语料仅给出上述结论。）

#### 11.6 结合性

**在 Scala 中，所有操作符都是左结合的**（即当相同优先级的操作符出现时，操作符的结合性决定了是从左到右求值还是从右到左求值），**除了**：

| # | 例外 |
|---|---|
| ① | **以冒号（`:`）结尾的操作符** |
| ② | **赋值操作符** |

> [!note] 核心考点：为什么 `::` 是右结合的
> **尤其值得一提的是，用于构造列表的 `::` 操作符是右结合的**（因为它以 `:` 结尾）。
>
> ```scala
> 1 :: 2 :: Nil     // 的意思是 1 :: (2 :: Nil)
> ```
>
> 这不只是语法糖——**`::` 是 `List` 的方法（右操作数调用）**。
> `1 :: (2 :: Nil)` 实际是 **`(2 :: Nil).::(1)`**，即**右边的列表把自己 prepend 上 1**。
> 如果 `::` 是左结合，`1 :: 2` 会变成 `1.::(2)`——而 **`Int` 上没有 `::` 方法**，直接编译失败。**这就是为什么它必须右结合。**

#### 11.7 apply 和 update 方法

**Scala 允许你将如下的函数调用语法扩展到可以应用于函数之外的值**：

```scala
f(arg1, arg2, ...)
```

- **如果 `f` 不是函数或方法，那么这个表达式就等同于调用 `f.apply(arg1, arg2, ...)`**
- **除非它出现在赋值语句的等号左侧**。表达式：

```scala
f(arg1, arg2, ...) = value
```

对应如下调用：

```scala
f.update(arg1, arg2, ..., value)
```

**以上机制被用于数组和映射**：

```scala
val scores = new scala.collection.mutable.HashMap[String, Int]

scores("Bob") = 100          // 等价于 scores.update("Bob", 100)
val bobScore = scores("Bob") // 等价于 scores.apply("Bob")
```

**`apply` 也被经常用在伴生对象中，用来构造对象而不用显式使用 `new`**：

```scala
class Fraction(n: Int, d: Int) {
  ...
}

object Fraction {
  def apply(n: Int, d: Int) = new Fraction(n, d)
}
```

因为有了 `apply` 方法，可以用 **`Fraction(3, 4)`** 构造一个分数。

> [!note] 三种语法糖统一表（承接 1.6）
>
> | 写法 | 实际调用 | 场景 |
> |---|---|---|
> | `s(i)` | `s.apply(i)` | 取下标 |
> | `s(i) = v` | `s.update(i, v)` | 赋值下标 |
> | `Fraction(3,4)` | `Fraction.apply(3,4)` | 工厂，省 `new` |
> | `f(x)` | `f.apply(x)` | 函数调用本身 |
>
> **注意**：`update` 的 value **追加在最后一个参数位**。

> [!warning] 原文笔误
> 语料写作"**半生对象**"，应为 **伴生对象**（同 10.14 的错误）。

#### 11.8 提取器

> [!note] 核心定义
> **所谓提取器就是一个带有 `unapply` 方法的对象，其中 `unapply` 是 `apply` 方法的反向操作。**
> - **`apply` 方法接受构造参数，然后将它们变成对象。**
> - **`unapply` 方法接受一个对象，然后从中提取值，这些值就是当初用来构造该对象的值。**

**在变量定义中使用它**：

```scala
var Fraction(a, b) = Fraction(3, 4) * Fraction(2, 5)
```

**`unapply` 方法返回一个 `Option`，它包含一个元组，每个匹配的变量各有一个值与之对应**。本例中，返回一个 **`Option[(Int, Int)]`**：

```scala
object Fraction {
  def unapply(input: Fraction) =
    if (input.den == 0) None else Some((input.num, input.den))
}
```

**可以用提取器从任何类型中提取信息**：

```scala
val author = "Cay Horstmann"
val Name(first, last) = author
```

提供一个对象 `Name`，其 `unapply` 方法返回一个 **`Option[(String, String)]`**。如果匹配成功，返回名字和姓氏的对偶：

```scala
object Name {
  def unapply(input: String): Option[(String, String)] = {
    val pos = input.indexOf(" ")
    if (pos == -1) None
    else Some((input.substring(0, pos), input.substring(pos + 1)))
  }
}
```

> [!note] 关键解析
> **并没有定义 `Name` 类。`Name` 对象是针对 `String` 对象的一个提取器。**
> 这是提取器最重要的性质：**提取器不需要和任何类配套**，它只是"一个能把值拆开的 `unapply`"。

> [!warning] 原文笔误（11.8）
> ① `def unapply(intpuit: String)` —— 参数名 **`intpuit`** 应为 **`input`**（下一行用的就是 `input`）；且**缺少返回类型与 `=`**。
> ② `val author = "Catr by"` —— 语料此处文本明显**乱码/残缺**（推测原为 `"Cay Horstmann"` 之类的人名），**如实标注原文不可辨**。

#### 11.9 带单个参数或无参数的提取器

**① 提取单值**：**在 Scala 中，并没有只带一个组件的元组。** 如果 `unapply` 方法要提取单值，则**它应该返回一个目标类型的 `Option`**：

```scala
object Number {
  def unapply(input: String): Option[Int] =
    try {
      Some(Integer.parseInt(input.trim))
    } catch {
      case ex: NumberFormatException => None
    }
}
```

用这个提取器可以从字符串中提取数字：

```scala
val Number(n) = "1729"
```

> [!warning] 易错点：不要返回 `Option[(Int)]`
> 单值提取时**返回 `Option[Int]` 而不是 `Option[(Int,)]`**（后者根本不存在）。
> 这也是"Scala 没有一元元组"这条规则的直接后果。

**② 只测试不提取**：提取器也可以只测试其输入而不真的将值提取出来，**`unapply` 方法应返回 `Boolean`**：

```scala
object IsCompound {
  def unapply(input: String) = input.contains(" ")
}
```

**三种 `unapply` 返回类型对照（必背）**：

| 用途 | 返回类型 | 例子 |
|---|---|---|
| 提取**多个**值 | `Option[(A, B, ...)]` | `Fraction`、`Name` |
| 提取**单个**值 | `Option[A]` | `Number` |
| **只判断**不提取 | `Boolean` | `IsCompound` |

> [!warning] 原文笔误
> 语料写 **`NumberFormatExcetpion`**，正确拼写是 **`NumberFormatException`**。

#### 11.10 unapplySeq 方法

**要提取任意长度的值的序列，应该用 `unapplySeq` 来命名我们的方法。它返回一个 `Option[Seq[A]]`，其中 `A` 是被提取的值的类型。**

`Name` 提取器可以产出名字中所有组成部分的序列：

```scala
object Name {
  def unapplySeq(input: String): Option[Seq[String]] =
    if (input.trim == "") None else Some(input.trim.split("\\s+"))
}
```

**这样一来就能匹配到任意数量的变量了**：

```scala
author match {
  case Name(first, last) =>
  case Name(first, middle, last) =>
  case Name(first, "van", "der", last) =>   // 中间还可以用常量模式匹配
}
```

> [!note] 核心考点
> **`unapplySeq` 让你用一个提取器同时支持 2 个、3 个、4 个……模式的匹配**，甚至在序列中间嵌入**常量模式**（`"van"`、`"der"`）。
> 第 14 章的"列表模式"（`case List(a, b, c)`）正是靠 `List` 的 `unapplySeq` 实现的。
> 另外，**`case Name(first, rest @ _*)`** 这样"绑定剩余部分"的写法也依赖 `unapplySeq`。

> [!warning] 原文笔误
> 语料写 `if (input.trim == " ")`（判断是否为**一个空格**），**逻辑上应为 `""`（空串）**——判断"没有内容"才对。
> 按原文，输入 `"x"` 也能通过。如实标注原文此处存疑。

---

### 第 12 章 高阶函数

> [!abstract] 本章主线
> **函数是"头等公民"** —— 从这一句推出全章：**函数能存进变量（12.1）、能不命名（12.2）、能当参数（12.3）、能当返回值（12.3）、类型能推断（12.4）**。
> 后半章三件套：**闭包（12.6）**、**柯里化（12.8）**、**抽象控制（12.9）**——其中"抽象控制"是 Scala 最迷人的地方：**用函数模拟语言关键字**（`until`）。
> 压轴的 12.10 讲清了 **`return` 只从"带名函数"返回**（这是闭包 + 控制抽象组合起来最反直觉的坑）。

#### 12.1 作为值的函数

**在 Scala 中，函数是"头等公民"，和数字一样，可以在变量中存放函数**：

```scala
import scala.math._
val num = 3.14
val fun = ceil _
```

- 这段代码将 `fun` 设为 `ceil` 函数，**`ceil` 函数后的 `_` 意味着确实指的是这个函数**。
- **`_` 将 `ceil` 方法转换成函数。在 Scala 中，你无法直接操作方法，而只能直接操作函数**（呼应 18.8.1 的 ETA expansion）。

- `fun` 的类型被报告为 **`(Double) => Double`**，即**接收并返回 `Double` 的函数**。

**能对函数做什么**：

| # | 能做的事 |
|---|---|
| ① | **调用它** |
| ② | **传递它**，存放在变量中，或者**作为参数传递给另一个函数** |

```scala
fun(num)   // 4.0 —— 用的是普通的函数调用语法
```

> [!note] 关键解析
> 唯一区别是，**`fun` 是一个包含函数的变量，而不是一个固定的函数**。
> 也就是说 `fun(num)` 实际是 **`fun.apply(num)`**（`Function1` 的 `apply`）。

**将 `fun` 传递给另一个函数**：

```scala
Array(3.14, 1.42, 2.0).map(fun)
```

- **`map` 接收一个函数参数，将它应用到数组中的所有值，然后返回结果的数组。**

**本地函数**（内部函数，体现高内聚低耦合）：

```scala
def processData(filename: String, width: Int) {
  def processLine(line: String) {
    if (line.length > width)
      println(filename + ": " + width)
  }

  val source = Source.fromFile(filename)
  for (line <- source.getLines)
    processLine(line)
}
```

> [!note] 关键解析
> `processLine` 定义在 `processData` 内部，**可以直接引用外层的 `filename` 和 `width`**——这就是**闭包**（12.6）。
> 语料注释点明其价值：**"内部函数，体现高内聚低耦合"**。

> [!warning] 原文笔误
> 语料写 **`Source.FromFile`**（`F` 大写），正确是 **`Source.fromFile`**。

#### 12.2 匿名函数

**在 Scala 中，不需要给每个函数命名**。以下是一个匿名函数：

```scala
(x: Double) => 3 * x
```

也可以将其存放在变量中：

```scala
val triple = (x: Double) => 3 * x
// 等同于
def triple(x: Double) = 3 * x
```

**匿名函数也能直接传递给另一个函数**：

```scala
Array(3.14, 1.42, 2.0).map((x: Double) => 3 * x)
```

**花括号写法**：可以将函数参数包括在花括号中而不是圆括号中：

```scala
Array(3.14, 1.42, 2.0).map{ (x: Double) => 3 * x }
```

> [!note] 什么时候用花括号
> **在使用中置表示法时，这样的写法比较常见**：
>
> ```scala
> Array(3.14, 1.42, 2.0) map { (x: Double) => 3 * x }
> ```
>
> 效果：看起来就像 `if` / `while` 这样的语言结构——这正是 12.9 **抽象控制** 的视觉基础。

#### 12.3 带函数参数的函数

**定义一个接受另一个函数作为参数的函数**：

```scala
def valueAtOneQuarter(f: (Double) => Double) = f(0.25)
```

- 这里的参数可以是**任何接受 `Double` 并返回 `Double` 的函数**，`valueAtOneQuarter` 将在那个函数中计算：

```scala
valueAtOneQuarter(ceil _)   // 1.0
```

**类型写法**：因为 `valueAtOneQuarter` 是一个带有单个参数的函数，它的类型写做：

```
(参数类型) => 结果类型
```

- 参数类型是函数头部，结果类型是 `Double`，因此 `valueAtOneQuarter` 的类型为：

```
( (Double) => Double ) => Double
```

> [!note] 核心定义
> **由于 `valueAtOneQuarter` 是一个接受函数参数的函数，因此它被称为高阶函数（higher-order function）。**

**高阶函数也可以产出另一个函数**：

```scala
def mulBy(factor: Double) = (x: Double) => factor * x
```

- `mulBy(3)` **返回函数 `(x: Double) => 3 * x`**：

```scala
val quintuple = mulBy(3)
quintuple(20)
```

- 该函数的类型为：

```
Double => ( (Double) => Double )
```

##### 12.3.1 偏函数（部分应用函数）

```scala
val data = List(1, 2, 3, 4, 5, 6)

/*
  println 与 _ 有个空格，_ 占用的是整个参数列表，这就是一种偏函数。
  它是一种值类型的表达式
  是第二种写法的更简写的方式
*/
data.foreach(println _)
data.foreach(x => println(x))

def sum(a: Int, b: Int, c: Int) = a + b + c

println(sum(1, 2, 3))   // 打印 6

/*
  因为偏函数是一种值类型的表达式，它可以被赋值给变量或常量
  内部会生成一个类
*/
val fp_a = sum _

/*
  实际是调用后面这一行，因为生成一个类，因此会有 apply 方法
*/
println(fp_a(1, 2, 3))
println(fp_a.apply(1, 2, 3))

// 可以传递部分的值
val fp_b = sum(1, _: Int, 3)
// 此时只缺失一个参数，因此传递 2
println(fp_b(2))

// 最优化的编程方式
data.foreach(println)
```

> [!note] 核心考点
> - **`sum _`** = 把方法转成函数值（ETA expansion），**编译器生成一个类**，该类有 `apply` 方法——所以 `fp_a(1,2,3)` 与 `fp_a.apply(1,2,3)` **完全等价**。
> - **`sum(1, _: Int, 3)`** = **部分应用**：固定第 1、3 个参数，留下第 2 个。**缺失参数必须显式标注类型**（`_: Int`）。
> - `data.foreach(println)` 是"**最优化的编程方式**"——**连 `_` 都省了**，因为 `foreach` 的期望类型已明确，编译器自动做 ETA expansion。

#### 12.4 参数（类型）推断

**当你将一个匿名函数传递给另一个函数或方法时，Scala 会尽可能帮你推断出类型信息。**

**四级简化（必背）**：

| 级别 | 写法 |
|---|---|
| 完整 | `valueAtOneQuarter((x: Double) => 3 * x)` // 0.75 |
| ① 省类型 | `valueAtOneQuarter((x) => 3 * x)` // 0.75 |
| ② 省括号（单参数） | `valueAtOneQuarter(x => 3 * x)` |
| ③ 用 `_`（参数在 `=>` 右侧只出现一次） | `valueAtOneQuarter(3 * _)` // 表示一个将某值乘以 3 的函数 |

- 由于 `valueAtOneQuarter` 知道你会传入一个类型为 `(Double) => Double` 的函数，因此可以推断。

> [!warning] 易错点：脱离上下文无法推断
> **简写方式仅在参数类型已知的情况下有效**：
>
> ```scala
> val fun = 3 * _   // 错误，无法推断出类型
> ```
>
> 在 `val` 定义中没有期望类型，编译器无从知道 `_` 是什么类型。
> 补上类型即可：`val fun: Double => Double = 3 * _` ✅

#### 12.5 一些有用的高阶函数

**Scala 集合库中的高阶函数**：

| # | 函数 | 说明 |
|---|---|---|
| ① | **`map`** | **将一个函数应用到某个集合的所有元素并返回结果** |
| ② | **`foreach`** | **不返还任何值，只是简单将函数应用到每个元素而已** |
| ③ | **`filter`** | **输出所有匹配某个特定条件的元素** |
| ④ | **`reduceLeft`** | **接收一个二元的函数**（带有两个参数的函数），**并将它应用到序列中的所有元素，从左到右** |

```scala
(1 to 9).map(0.1 * _)   // 快速产出包含 0.1, 0.2, ..., 0.9 的集合的方式

// 如果将函数传递给 map，就是一种高阶函数，也可以换成 println 没有 _，和 println _ 一样
(1 to 9).map("*" * _).foreach(println _)

(1 to 9).filter(_ % 2 == 0)   // 2, 4, 6, 8

(1 to 9).reduceLeft(_ * _)
// 等同于 1*2*3*4*5*6*...
```

**再看一个完整例子**：

```scala
val fun = ceil _
val num = 3.14
fun(num)
```

> [!note] 关键解析：`reduceLeft` 的 `_ * _`
> 两个 `_` **依次代表**二元函数的**第 1 个、第 2 个**参数。
> `reduceLeft(_ * _)` 等价于 `reduceLeft((a, b) => a * b)`。
> 注意：**`_` 出现的顺序 = 参数顺序**，所以 `reduceLeft(_ - _)` 和 `reduceLeft((a,b) => b - a)` 完全不同。

#### 12.6 闭包

**在 Scala 中，可以在任何作用域内定义函数：包、类甚至是另一个函数或方法。在函数体内，可以访问到相应作用域内的任何变量。**

> [!note] 关键性质
> **函数可以在变量不再处于作用域内时被调用。**

```scala
def mulBy(factor: Double) = (x: Double) => factor * x

val triple = mulBy(3)
val half   = mulBy(0.5)
println(triple(14) + " " + half(14))
```

- **每一个返回的函数（`mulBy`）都有自己的 `factor` 设置。这样一个函数称为闭包。**
- **闭包由代码和代码用到的任何非局部变量定义构成。**
- **这些函数实际上是以类的对象方式实现的，该类有一个实例变量 `factor` 和一个包含函数体的 `apply` 方法。**

> [!info] 记忆锚点
> 闭包 = **代码 + 捕获的环境**。语料点破了实现：**编译成一个类，被捕获的变量成为实例字段**。
> 这也解释了为什么闭包能"在变量不再处于作用域内时被调用"——**变量被搬进了对象里**。

#### 12.7 SAM 转换

**背景**：**Java 不支持函数。其通常做法是将动作放在一个实现某接口的类中，然后将该类的一个实例传递给另一个方法。**

- **很多时候，这些接口都只有单个抽象方法，在 Java 中它被称作 SAM 类型**（Single Abstract Method）。

**传统写法（样板代码多）**：

```scala
var counter = 0
val button = new JButton()
button.addActionListener(new ActionListener {
  override def actionPerformed(event: ActionEvent) {
    counter += 1
  }
});
```

**理想写法**：如果可以只传一个函数给 `addActionListener` 就好了：

```scala
button.addActionListener((event: ActionEvent) => counter += 1)
```

**实现方式：提供一个隐式转换**。下面这个隐式转换**将会把一个函数转换成一个 `ActionListener` 实例**：

```scala
implicit def makeAction(action: (ActionEvent) => Unit) =
  new ActionListener {
    override def actionPerformed(event: ActionEvent) { action(event) }
  }
```

- **可以在所有预期 `ActionListener` 对象的地方传入任何 `(ActionEvent) => Unit` 函数**：

```scala
button.addActionListener((event: ActionEvent) => { counter += 1 })
```

> [!note] 价值
> **这样的好处是只需要关心具体的业务逻辑（`counter += 1`），而不需要关心其他的代码。**
> 这是 **隐式转换**（第 21 章）在互操作上的典型应用。
> 注：**Scala 2.12+ 已原生支持 SAM 转换**（无须手写 implicit），Scala 3 则进一步优化。语料描述的是 Scala 2.11 及之前的做法。

> [!warning] 原文笔误
> 语料多处把 **`ActionListener`** 写成 **`ActionListerner`**，把 **`actionPerformed`** 写成 **`actionPerfomed`**（12.7 全节共 5 处）。

#### 12.8 柯里化

**定义**：**它指的是将原来接受两个参数的函数变成新的接受一个参数的函数的过程。新的函数返回一个以原有第二个参数作为参数的函数。**

```scala
def mul(x: Int, y: Int) = x * y          // 原函数：接受两个参数
def mulX(x: Int) = (y: Int) => x * y     // 手动柯里化：接受一个参数，生成另一个接收单个参数的函数
mulX(5)(6)                                // 要计算乘积，这样调用
```

**Scala 支持简写定义这样的柯里化函数**：

```scala
def mulX(x: Int)(y: Int) = x * y
```

**柯里化的实际用途**：有时候可以用柯里化**把某个函数参数单独拎出来，以提供更多用于类型推断的信息**。

```scala
val a = Array("Hello", "World")
val b = Array("hello", "world")
a.corresponds(b)(_.equals(_))
```

> [!note] 关键解析（这段很重要）
> **`_.equals(_)` 是以一个经过柯里化的参数的形式传递的。它原本应该是 `p: (A, B) => Boolean` 的形式。**
> 为什么必须柯里化？因为**如果写成 `corresponds(b, _.equals(_))`（一个参数列表里两个参数），编译器无法从 `b` 推出 `A`、`B` 是什么**；
> 分成**两个参数列表**后，第一个列表 `b` 先确定类型，第二个列表再推断 `_.equals(_)` 的类型——**类型信息从左向右流动**。

**好处（语料原文）**：

> 使用 Scala 柯里化风格可以**简化主函数的复杂度，提高主函数的自闭性，提高功能上的可扩张性**。
> （事实证明：**流水化生产式最高效和安全的，代码编写也一样，一个函数实现维护一个功能的完成处理**（逻辑处理、相关异常处理等），也是极简设计、优秀代码体验的追求。）

#### 12.9 抽象控制

**在 Scala 中，可以将一系列语句归组成不带参数也没有返回值的函数**：

```scala
def runInThread(block: () => Unit) {
  new Thread {
    override def run() { block() }
  }.start()
}
```

- 这段代码以类型为 **`() => Unit`** 的函数形式给出。不过，当调用该函数时，**需要写一段不美观的 `=>`**：

```scala
runInThread { () => println("Hi"); Thread.sleep(); println("Bye") }
```

**省掉 `=>`：使用换名调用表示法**——**在参数声明和函数调用的地方略去 `()`，但保留 `=>`**：

```scala
def runInThread(block: => Unit) {
  new Thread {
    override def run() { block }
  }.start()
}
```

这样调用变为：

```scala
runInThread { println("Hi"); Thread.sleep(); println("Bye") }
```

> [!note] 核心考点
> **Scala 可以构建控制抽象，即实现编程语言关键字的函数。**

**自己造一个 `until`**——工作原理类似 `while`，只不过把条件反过来用：

```scala
def until(condition: => Boolean)(block: => Unit) {
  if (!condition) {
    block
    until(condition)(block)
  }
}
```

**使用 `until`**：

```scala
var x = 10
until (x == 0) {
  x -= 1
  println(x)
}
```

> [!note] 关键解析（重点）
> - **`x == 0` 不会被求值，而是当做无参数的函数被传递下去。这样的函数参数叫做换名调用参数（by-name parameter）。**
> - **`until` 是柯里化的**，函数**首先处理 `condition`，然后把 `block` 当做完全独立的另一个参数**。
> - **如果没有柯里化，调用就变成这个样子**：`until(x == 0, { ... })` —— **花括号的"语句块"观感消失，不像语言结构了**。
> **这就是 12.8 柯里化的第二个价值：让最后一个参数列表能写成 `{ ... }`，从而伪装成关键字。**

> [!warning] 注意 `until` 的递归
> 这个 `until` 是**递归实现**，靠 Scala 的**尾递归优化**才不会栈溢出（因为 `until(condition)(block)` 是最后一个操作）。
> 实际项目中请用 `@tailrec` 注解**（第 15 章 **注解**）**让编译器帮你验证。

#### 12.10 return 表达式

**① 基本规则**：在 Scala 中，**不需要用 `return` 语句来返回函数值。函数的返回值就是函数体的值。**

**② `return` 在匿名函数中的语义（本章最难的一点）**：

> [!note] 核心考点
> **可以用 `return` 来从一个匿名函数中返回值给包含这个匿名函数的带名函数。**

```scala
def indexOf(str: String, ch: Char): Int = {
  var i = 0
  until (i == str.length) {
    if (str(i) == ch) return i
    i += 1
  }
  return -1;
}
```

- 匿名函数 `{ if (str(i) == ch) return i; i += 1 }` 被传给 `until`。
- **当 `return` 表达式执行时，包含它的带名函数 `indexOf` 终止并返回。**

> [!warning] 这是非局部返回（non-local return），实现靠异常
> `return` 从**匿名函数**里跳出，却结束了**外层带名函数** `indexOf`——跨越了调用栈。
> Scala 的实现是**抛一个 `NonLocalReturnControl` 异常，由带名函数捕获**。
> 后果：如果那个匿名函数**被存起来、在 `indexOf` 返回之后才被调用**（例如存进集合、或跨线程），**这个 `return` 会抛异常而无人捕获**。
> **Scala 3 已移除非局部 `return`。**

**③ 返回类型必须显式给出**：

> [!warning] 易错点
> **如果你要在带名函数中使用 `return`，需要给出其返回类型。**
> 在上述 `indexOf` 函数中，**编译器没法推断出它会返回 `Int`**（因为 `return` 破坏了"最后一行即返回值"的推断路径）。
> 对比 2.7：**递归函数也必须写返回类型**——两者的原因本质相同（推断信息不完整）。

> [!warning] 原文笔误
> 语料 12.10 写「匿名函数…被传给 **`util`**」——应为 **`until`**（12.9 定义的那个）。

---

### 第 13 章 集合

> [!abstract] 本章主线（全书篇幅最大的一章，15378 字符）
> 三层结构：**① 继承层次与可变/不可变选型（13.1-13.2）** → **② 具体集合：Seq/List/Set/Map/Queue/Stack（13.3-13.7）** → **③ 通用操作：map/折叠/zip/迭代器/流/视图/并行（13.9-13.17）**。
> 两条决策线贯穿始终：**不可变优先**；**操作返回新集合而非就地修改**。
> 三张必背表：**13.7 的操作符总表**、**13.10 的 reduce/fold/scan**、**13.17 的并行集合限制**。

> [!info] 编号说明
> 语料从 `13.7 用于添加或去除元素的操作符` 直接跳到 `13.9 将函数映射到集合`，**没有 13.8**。如实标注原文缺口。

#### 13.1 主要的集合特性

**Scala 集合继承层次（语料 ASCII 图）**：

```
            <<trait>>
            Iterable
                |
    |-----------|------------|
<<trait>>   <<trait>>   <<trait>>
  Seq          Set         Map
   |            |           |
  <<trait>>   <<trait>>   <<trait>>
IndexedSeq  SortedSet   SortedMap
```

| # | 特性 | 说明 |
|---|---|---|
| ① | **`Iterable`** | **指的是能生成用来访问集合中所有元素的 `Iterator` 的集合** |
| ② | **`Seq`** | **是一个有先后次序的值的序列**，比如数组或列表 |
| ③ | **`IndexedSeq`** | **允许通过整型的下标快速访问任意元素**。例：**`ArrayBuffer` 是带下标的，但链表不是** |
| ④ | **`Set`** | **是一组没有先后顺序的值**；在 `SortedSet` 中，**元素以某种排过序的顺序被访问** |
| ⑤ | **`Map`** | **是一组对偶**；`SortedMap` 按照键的排序访问其中的实体 |
| ⑥ | **重要** | **`IndexedSeq` 是数组的超类型，而不是列表的超类型** |
| ⑦ | **伴生对象** | **每个 Scala 集合特质或类都有一个带有 `apply` 方法的伴生对象，这个 `apply` 方法可以用来构建该集合中的实例** |

**遍历集合的基本操作**：

```scala
val col = ...
val iter = col.iterator
while (iter.hasNext)
  iter.next()   // 执行某种操作
```

**用伴生对象的 `apply` 构建集合**：

```scala
Iterable(0xFF, 0xFF00, 0xFF000)
Set(Color.RED, Color.GREEN)
```

#### 13.2 可变和不可变集合

**Scala 同时支持可变和不可变的集合。不可变的集合从不改变，因此可安全共享其引用。**

| 包 | 类型 | 性质 |
|---|---|---|
| `scala.collection.immutable.Map` | 映射 | **不可变** |
| `scala.collection.mutable.Map` | 映射 | **可变** |
| `scala.collection.Map` | 共有超类型 | **这个超类没有定义任何操作** |

**Scala 优先采用不可变集合**：

- **`scala.collection` 包中的伴生对象产出不可变的集合**。即 **`scala.collection.Map("Hello" -> 42)` 是一个不可变集合**。

**得到可变集合**：

```scala
import scala.collection.mutable
// 用 mutable.Map 可得到可变集合
```

**不可变集合在递归中的价值**：

```scala
def digits(n: Int): Set[Int] =
  if (n < 0) digits(-n)
  else if (n < 10) Set(n)
  else digits(n / 10) + (n % 10)
```

> [!note] 关键解析
> 这个方法**从包含单个数字开始，每一步添加另一个数字**。
> **`numbers + 9` 是一个包含 `numbers` 和 9 的新集合。如果 9 已经在 `numbers` 中，得到的就是指向老集合 `numbers` 的引用。**
> **添加某个数字不会改变原有的集合，而是构造出一个新的集合**——**这在递归中非常有用**（每一层递归看到的都是自己那份"快照"）。

> [!warning] 原文笔误
> 语料把"伴生对象"写作 **"半生对象"**（13.2 第 2 点），应为 **伴生对象**。

#### 13.3 序列

##### 13.3.1 不可变序列

```
                       <<trait>>
                          Seq
                           ↑
        |------------------↑------|--------|----------|------------|
      <<trait>>                 List     Stream    Stack       Queue
     IndexedSeq
    -------|--------
    |              |
  Vector        Range
```

| 集合 | 要点 |
|---|---|
| **`Vector`** | **`ArrayBuffer` 的不可变版本**：一个带下标的序列，**支持快速随机访问**。**`Vector` 是以树形结构形式实现，每个节点可以有不超过 32 个子节点** |
| **`Range`** | **表示一个整数序列**，比如 `0,1,2,3,4` 或 `10,20,30`。**`Range` 对象并不存储所有值，而只是起始值、结束值和增值**。**可以用 `to` 和 `until` 方法来构造 `Range` 对象** |

> [!note] 关键解析：`Vector` 为什么快（必背数字）
> **对于一个有 100 万个元素的向量而言，只需要 4 层节点。访问这样一个列表只需要跳 4 次，而在链表中，至少需要 500000 次。**
> 计算依据：$32^4 = 1\,048\,576 \approx 10^6$，所以 100 万元素 → **4 层**；链表平均查找 $\frac{10^6}{2} = 500000$ 次。
> **这就是"不可变也能 O(1) 随机访问"的答案**（思想同 4.3 的结构共享）。

##### 13.3.2 可变序列

```
                       <<trait>>
                          Seq
                           ↑
        |------------------↑------|--------|----------|---------------------|
      <<trait>>                Stack    Queue   PriorityQueue        LinkedList
     IndexedSeq
    -------|--------
             |
        ArrayBuffer
```

（可变序列多出 `PriorityQueue` 与 `LinkedList`；`IndexedSeq` 下主要是 **`ArrayBuffer`**。）

#### 13.4 列表

##### 13.4.1 列表的结构

**在 Scala 中，列表要么是 `Nil`（即空表），要么是一个 `head` 元素加上一个 `tail`，而 `tail` 又是一个列表。**

```scala
val digits = List(4, 2)

digits.head        // 4
digits.tail        // List(2)
digits.tail.head   // 2
digits.tail.tail   // Nil
```

**`::` 操作符从给定的头和尾创建一个新的列表**：

```scala
9 :: List(4, 2)        // 就是 List(9, 4, 2)
9 :: 4 :: 2 :: Nil     // 也可以将这个列表写成这样
```

> [!note] 关键解析
> **`::` 是右结合的，上述从末端开始构建**：`9 :: (4 :: (2 :: Nil))`。
> （呼应 11.6：`::` 以 `:` 结尾所以右结合；且 `::` 是**右侧列表的方法**。）

##### 13.4.2 用递归遍历链表

**Scala 中使用递归遍历链表更自然**，如下函数计算整型链表中所有元素之和：

```scala
def sum(lst: List[Int]): Int =
  if (lst == Nil) 0 else lst.head + sum(lst.tail)
```

- **递归之所以自然，是因为列表的尾部又正好是一个列表。**

##### 13.4.3 List 的排序方法（插入排序）

```scala
def sortList(list: List[Int]): List[Int] = list match {
  case List() => List()
  case head :: tail => compute(head, sortList(tail))
}

def compute(data: Int, dataSet: List[Int]): List[Int] = dataSet match {
  case List() => List()
  case head :: tail => if (data <= head) data :: dataSet else head :: compute(data, tail)
}
```

##### 13.4.4 一阶函数代码实战

```scala
// 返回 List(1, 2, 3, 4, 4, 5, 6, 7, 8, 10, 11)，通过 ::: 将列表链接，右集合
println(List(1,2,3,4) ::: List(4,5,6,7,8) ::: List(10,11))

// length 效率很低
println(List(1,2,3,4).length)

val bigData = List("Hadoop", "Spark", "Kafka")
println(bigData.last)

// List 不可变，每次操作都产生一个新的 list
println(bigData.reverse)
// 因此依旧打印
println(bigData)

// 只去前两个元素
println(bigData take 2)
// 拿掉第一个元素
println(bigData drop 1)
// 取第二个元素，等价于 bigData(2)
println(bigData apply 2)
// 取出所有元素的索引
println(bigData.indices)
// 将两个集合进行拉链操作
println(bigData zip data)
// 将集合内容和其对应的索引做拉链
println(bigData.zipWithIndex)
// 按照新的方式输出 List，以 [ ...,...,..., ] 这种方式得到
println(bigData.mkString("[", ",", "]"))
// 元素间以空格分割
println(bigData.mkString("   "))
// 将结果存入 buffer，以 ( ...;;...;;...;; ) 这种方式得到
val buffer = new StringBuilder
data addString (buffer, "(", ";;", ")")
// 将 List 内容拷贝到数组中
val new_Array = new Array[Char](10)
data.copyToArray(new_Array, 3)
new_Array.foreach(print)
// iterator
val iter = data.iterator
println(iter.next)
println(iter.next)
```

> [!warning] 原文笔误与注意点
> ① **`println(List(1,2,3,4).length)` 的注释是「length 效率很低」**——因为 **`List` 是单向链表，`length` 是 O(n)**（要一路走到尾）。`Vector`/`Array` 的 `length` 才是 O(1)。
> ② 语料注释写「取第二个元素等价于 `bigData(2)`」——**`apply(2)` 取的是下标 2，即第三个元素**。注释与代码不符，如实标注。
> ③ 语料 `"kaffka"` 应为 **`"Kafka"`**。

##### 13.4.5 List 的归并排序（mergeSort）

```scala
def mergeSort[T](less: (T, T) => Boolean)(input: List[T]): List[T] = {
  def merge(xList: List[T], yList: List[T]): List[T] = (xList, yList) match {
    case (Nil, _) => yList
    case (_, Nil) => xList
    case (x :: xtail, y :: ytail) =>
      if (less(x, y)) x :: merge(xtail, yList) else y :: merge(xList, ytail)
  }
  val n = input.length / 2
  if (n == 0) input
  else {
    val (x, y) = input splitAt n      // 平均分成两个列表
    merge(mergeSort(less)(x), mergeSort(less)(y))   // 先后对两个列表归并排序
  }
}

// 输出 3,5,7,9
println(mergeSort((x: Int, y: Int) => x < y)(List(3, 7, 9, 5)))
```

> [!note] 关键解析
> - **柯里化**（12.8）在这里的用途：**`less` 单独一个参数列表**，这样 `mergeSort(less)` 可以**部分应用**后递归传递。
> - `merge` 用**元组模式匹配** `(xList, yList) match {...}` 一次匹配两个列表——第 14 章 **模式匹配** 的典型用法。
>
> [!warning] 原文笔误
> 语料写 **`val (x,y) = input SplitAt`** —— **缺少参数 `n`**，正确为 `input splitAt n`（语料注释说"平均分成两个列表"）。
> 另 `mergeSort((x:Int, y, Int) => x<y)` 中的 **`y, Int`** 应为 **`y: Int`**。

##### 13.4.6 List 的其他函数

```scala
// map 的参数是函数，将函数作用在 List 的每个元素上，返回结果仍然是 List
List(1,2,3,4,5,6) map (_ + 1)        // 等价于 List(1,2,3,4,5,6) map (item => item + 1)

// 获取每个元素的 length
List("Scala", "Hadoop") map (_.length)

val data = List("Scala", "Hadoop", "Spark")
// 如果是 data.map(_.toList) 则返回 List(List(S,c,a,l,a), List(H,a,d,o,o,p), ...)
// flatMap 返回 List(S,c,a,l,a,H,a...)
println(data.flatMap(_.toList))

List(1,2,3,4,5) filter (_ % 2 == 0)

// 返回 Unit 结果的函数
List(1,2,3) foreach (sum += _)

// 对 List 按某种条件分类，满足条件的分成一个 List，其他的分成另一个 List
println(List(1,2,3,4,5) partition (_ % 2 == 0))   // (List(2,4), List(1,3,5))

// 找出集合中第一个满足条件的元素
println(List(1,2,3,4,5) find (_ % 2 == 0))        // Some(2)，找不到时为 None

// 最小程度地把符合条件的元素都拿出
println(List(1,2,3,4,5) takeWhile(_ < 4))          // List(1,2,3)

// 最大程度地把符合条件的元素都剪切掉
println(List(1,2,3,4,5) dropWhile(_ < 4))          // List(4,5)

// 复合条件的分成一部分，其他的是一部分
println(List(1,2,3,4,5) span (_ < 4))              // (List(1,2,3), List(4,5))

// forall：所有元素都满足条件才返回 true
// exists：只要有一个元素满足条件就返回 true
def hasTotallyZeroRow(m: List[List[Int]]) = m exists (row => row forall (_ == 0))
val m = List(List(1,0,0), List(0,1,0), List(0,0,0))
println(hasTotallyZeroRow(m))   // true
```

**`foldLeft` 的源码实现（语料给出，必看）**：

```scala
def foldLeft[B](z: B)(f: (B, A) => B): B = {
  var acc = z
  var these = this
  while (!these.isEmpty) {
    acc = f(acc, these.head)
    these = these.tail
  }
  acc
}
```

```scala
println((1 to 100).foldLeft(0)(_ + _))        // 0 + 1 + 2 + 3 + 4 + ...
println((0 /: (1 to 100))(_ + _))             // 等价写法
```

> [!note] 关键解析
> 源码里用的是 **`var acc` + `while`** —— **内部用可变状态实现，但对外表现出纯函数接口**。
> 这是 Scala 集合库的一贯手法：**"内部可变，外部不可变"**，兼顾性能与安全性。

> [!warning] 原文笔误（13.4.6 多处）
> `pirntln` / `printnl` → **`println`**；`dorpWhile` → **`dropWhile`**；`hastotallyZeroRow` 定义与调用处**拼写不一致**（定义 `hasTotallyZeroRow` vs 调用 `hastotallyZeroRow`）。
> 另外 `List(1,2,3) foreach (sum += _)` 中 `sum` 是 `var`——**`foreach` 返回 `Unit`，是典型的"副作用"用法**。

##### 13.4.7 List 伴生对象的方法

```scala
println(List.make(3, 5))                       // 返回 List(5,5,5)
println(List.range(1, 5))                      // 返回 List(1,2,3,4)
println(List.range(9, 1, -3))                  // 返回 List(9,6,3)

// zip 的反操作，返回两个 List(List(...), List(...))
println(List.unzip(...))
// 把内部所有的集合元素构成一个大的集合
println(List(List(1,2,3), List(4)).flatten)
// 将所有集合链接
println(List.concat(List(), List('b'), List('c')))
// map2 对两个集合的元素分别应用传入的函数参数，返回 List(100, 200)
println(List.map2(List(10,20), List(10,10)) (_ * _))
```

> [!warning] 原文笔误 + 版本提示
> ① 语料写 **`flattern`**（应为 **`flatten`**）、**`List.contact`**（应为 **`concat`**）、**`List.unzip`** 写成了无参调用（应为 `List.unzip(listOfPairs)`）。
> ② **`List.make`、`List.map2`、`List.unzip` 作为伴生对象方法在 Scala 2.13 中已被移除/改名**（现代写法是 `List.fill(3)(5)`、`list.unzip`、`xs.lazyZip(ys).map(...)`）。语料描述的是较老的 API。

##### 13.4.8 List 继承体系

```scala
sealed abstract class List[+A] extends AbstractSeq[A] with LinearSeq[A] with Product with ...
```

> [!note] 核心考点
> **`List` 是一个抽象类，它有两个子类：`Nil`（空的）和 `::`（含有元素的 List 的子类）。需要覆盖它的 `head` 和 `tail` 方法。**

```scala
// 因为没有任何元素，可以是全局唯一对象
case object Nil extends List[Nothing] {
  ...
}

// 因为在 scala 包中，所以 private[scala] 表示在该包中其他类型才可以访问它
final case class ::[B](private var hd: B, private[scala] var tl: List[B]) extends List[B] {
  // 可以看出传入的参数是方法，即属性是方法
  override def head: B = hd
  override def tail: List[B] = tl
}
```

- **`Nil` 是 `case object`** —— 因为**没有任何元素，可以是全局唯一对象**（单例，呼应第 6 章）。
- **`::` 是 `final case class`** —— 类名就叫 `::`，所以 `9 :: List(4,2)` 本质是 `::(9, List(4,2))`。
- `head`/`tail` **被实现为读取 `hd`/`tl` 的方法**——语料注释点明"**传入的参数是方法，即属性是方法**"（呼应 5.7 主构造器参数升为字段）。

> [!warning] 原文笔误
> 语料写 `extends List[]` —— **类型参数缺失**，应为 **`extends List[B]`**。

#### 13.5 可变列表

**`LinkedList`**：可变的 `LinkedList` 和不可变的 `List` 相似。只不过可以**通过对 `elem` 引用赋值来修改其头部，对 `next` 引用赋值修改其尾部**。

**例 1：把所有负值改成 0**

```scala
val lst = scala.collection.mutable.LinkedList(1, -2, 7, -9)
var cur = lst
while (cur != Nil) {
  if (cur.elem < 0) cur.elem = 0
  cur = cur.next
}
```

**例 2：去除每两个元素中的一个**

```scala
var cur = lst
while (cur != Nil && cur.next != Nil) {
  cur.next = cur.next.next
  cur = cur.next
}
```

| # | 要点 |
|---|---|
| ① | 除 `LinkedList` 外，Scala 还提供一个 **`DoubleLinkedList`**，区别是**它多带一个 `prev` 引用** |
| ② | **如果想把列表中的某个节点变成列表中最后一个节点，应该将 `next` 设为 `LinkedList.empty` 而不是将引用设为 `Nil`** |
| ③ | **`ListBuffer`、`ArrayBuffer` 也是可变的** |

```scala
import scala.collection.mutable.ListBuffer
val listBuffer = new ListBuffer[Int]
listBuffer += 1
listBuffer += 2

import scala.collection.mutable.ArrayBuffer
val arrayBuffer = new ArrayBuffer[Int]
arrayBuffer += 1
arrayBuffer += 2
```

**不可变的 Queue**：

```scala
val empty  = new Queue[Int]()
val queue1 = empty.enqueue(1)
val queue2 = queue1.enqueue(List(2, 3, 4, 5))
// 返回第一个元素和剩下的元素：1, Queue(2,3,4,5)
val (element, left) = queue2.dequeue
```

**可变 Queue**：

```scala
import scala.collection.mutable.Queue
val queue = Queue[String]()
queue += "a"
queue ++= List("b", "c")
```

**可变 Stack**：

```scala
import scala.collection.mutable.Stack
val stack = new Stack[Int]
stack.push(1)
stack.push(2)
stack.push(3)
println(stack.top)   // 不会弹出
println(stack.pop)   // 弹出
```

> [!note] 关键解析：不可变 Queue 的 `enqueue` 返回新队列
> 注意 `val queue1 = empty.enqueue(1)` —— **`enqueue` 返回新队列，`empty` 本身没变**（不可变）。
> `dequeue` 返回**一个二元组** `(element, left)`，正好可以用元组模式匹配解构（4.7）。
> 而**可变** `Queue` 的 `+=`、`++=` 是**就地修改**（返回 `this`）。

#### 13.6 集

**集是不重复元素的集合**。

1. **尝试将已有元素加入没有效果**：`Set(2,0,1) + 1` 和 `Set(2,0,1)` 是一样的。
2. **和列表不同，集不保留元素的插入顺序。缺省情况下，集是以哈希集实现的，其元素根据 `hashCode` 方法的值进行组织。**
3. **在哈希集中查找元素比在数组或列表中快得多。**

| 需求 | 选择 |
|---|---|
| **记住元素被插入的顺序** | **链式哈希集**——它会**维护一个链表**来达到这个目的：`scala.collection.mutable.LinkedHashSet("Mo","Tu","We","Th")` |
| **按已排序的顺序访问元素** | **已排序的集**：`scala.collection.mutable.SortedSet("Mo","Tu","We","Th")` |

> [!note] 性能要点
> 哈希集查找 **O(1)**；数组/列表查找 **O(n)**。
> 但**哈希集无序**——要顺序就得付额外代价（`LinkedHashSet` 多一个链表，`SortedSet` 是 O(log n) 的红黑树）。

#### 13.7 用于添加或去除元素的操作符

**操作符总表（必背）**：

| 操作符 | 描述 | 集合类型 |
|---|---|---|
| `coll :+ elem`<br>`elem +: coll` | **有 `elem` 被追加到尾部或头部的与 `coll` 类型相同的集合** | `Seq` |
| `coll + elem`<br>`coll + (e1, e2, ...)` | **添加了给定元素的与 `coll` 类型相同的集合** | `Set`、`Map` |
| `coll - elem`<br>`coll - (e1, e2, ...)` | **给定元素被移除的与 `coll` 类型相同的集合** | `Set`、`Map`、`ArrayBuffer` |
| `coll ++ coll2`<br>`coll2 ++: coll` | **与 `coll` 类型相同的集合，包含了两个集合的元素** | `Iterable` |
| `coll -- coll2` | **移除了 `coll2` 中元素的与 `coll` 类型相同的集合** | `Set`、`Map`、`ArrayBuffer` |
| `elem :: lst`<br>`lst2 ::: lst` | **被向前追加了元素或给定列表的列表**。和 `+:` 以及 `++:` 的作用相同 | `List` |
| `list ::: list2` | **等同于 `list ++: list2`** | `List` |
| `set \| set2`<br>`set & set2`<br>`set &~ set2` | **并集、交集和两个集的差异**。`\|` 等同于 `++`，`&~` 等同于 `--` | `Set` |

**记忆规则**：

> [!note] 核心规律
> **一般而言，`+` 用于将元素添加到无先后次序的集合，而 `+:` 和 `:+` 则是将元素添加到有先后次序的集合的开头或末尾。**
> **`+:` 都是右结合的，是右侧操作元的方法。**（呼应 11.6：**以 `:` 结尾 → 右结合**）

**可变集合的就地修改**：

- **这些操作符都返回新的集合，不会修改原有的集合。**
- **而可变集合有 `+=` 操作符用于修改左侧操作元**：

```scala
val numbers = ArrayBuffer(1, 2, 3)
numbers += 5
```

**汇总（语料给出的 8 条实践建议，照抄保留）**：

1. 向后 `:+` 或向前 `+:` 追加元素到序列当中
2. 添加 `(+)` 元素到无先后次序的集合中
3. 用 `-` 移除元素
4. 用 `++` 和 `--` 来批量添加和移除元素
5. **对于列表，优先使用 `::` 和 `:::`**
6. 改值操作有 `+=`、`++=`、`-=` 和 `--=`
7. **对于集合，我更喜欢 `++`、`&` 和 `--`**
8. **尽量不用 `++:`、`+=:` 和 `++=:`**

> [!note] 记忆锚点
> **`:` 永远在"集合那一侧"**——`elem +: coll`（`:` 靠 coll）、`coll :+ elem`（`:` 靠 coll）。
> 所以 `: ` 的位置告诉你**谁是接收者**：**`:` 挨着谁，谁就是方法调用的目标**。

#### 13.9 将函数映射到集合

**① `map`**：可能想对集合中的所有元素进行变换。**`map` 方法可以将某个函数应用到集合中的每个元素并产出其结果的集合**：

```scala
val names = List("Peter", "Paul", "Mary")
names.map(_.toUpperCase)
```

和下面的代码效果一致：

```scala
for (n <- names) yield n.toUpperCase
```

**② `flatMap`**：**如果函数产出一个集合而不是单个值的话，将所有的值串接在一起。如果有这个要求，则用 `flatMap`。**

```scala
def ulcase(s: String) = Vector(s.toUpperCase(), s.toLowerCase())

names.map(ulcase)
// List(Vector("PETER", "peter"), Vector("PAUL", "paul"), Vector("MARY", "mary"))

names.flatMap(ulcase)
// List("PETER", "peter", "PAUL", "paul", ...)
```

**③ `collect`**——**用于偏函数，那些并没有对所有可能的输入值进行定义的函数。它产出被定义的所有参数的函数值的集合**：

```scala
"-3+4".collect { case '+' => 1; case '-' => -1 }   // Vector(-1, 1)
```

> [!note] 关键解析
> `collect` 与 `map` + `filter` 的区别：**`collect` 接受的是偏函数（PartialFunction）**，未定义的输入**被自动跳过**。
> 上例中 `'3'` 和 `'4'` 在偏函数里没定义 → 直接跳过 → 结果是 `Vector(-1, 1)`。
> 若用 `map` 遇到未定义输入会**抛 `MatchError`**。

**④ `foreach`**——**如果只是应用函数到元素而不关心函数值的话**：

```scala
names.foreach(println)
```

| 方法 | 用途 | 返回 |
|---|---|---|
| `map` | 一对一变换 | 新集合 |
| `flatMap` | 一对多变换 + 扁平化 | 新集合（少一层嵌套） |
| `collect` | 偏函数变换（自动跳过未定义） | 新集合 |
| `foreach` | 只做副作用 | **`Unit`** |

> [!warning] 原文笔误
> 语料中函数名前后不一致：`def uclase(s: String)` 定义处是 **`uclase`**，调用处是 **`ulcase`**——应为同一名字 **`ulcase`**。
> 另外 `s.toLowerCae()` 应为 **`s.toLowerCase()`**。

#### 13.10 化简、折叠和扫描

**① `reduceLeft` / `reduceRight`**——**二元函数来组合集合中的元素**：

```scala
List(1, 7, 2, 9).reduceLeft(_ - _)
// ((1-7) - 2) - 9 = -17

// reduceRight 从集合的尾部开始
// 1 - (7 - (2 - 9))
```

**② `foldLeft` / `foldRight`**——**以不同于集合首元素的初始元素开始计算通常很有用**：

```scala
List(1, 7, 2, 9).foldLeft(0)(_ - _)
// 0 - 1 - 7 - 2 - 9 = -19
```

> [!note] 关键解析：为什么 `foldLeft` 是柯里化的
> **初始值和操作符是两个分开定义的"柯里化"参数，这样 Scala 能用初始值的类型来推断操作符的类型定义。**
>
> ```scala
> List(1,7,2,9).foldLeft("")(_ + _)
> ```
>
> **初始值是一个字符串，因此操作符必定是一个类型定义为 `(String, Int) => String` 的函数。**
> （同 12.8 `corresponds` 的道理：**类型信息从左向右流动**。）

**③ `/:` 与 `\:` 简写**：

```scala
(0 /: List(1, 7, 2, 9)) (_ - _)     // 等价于 foldLeft
// 初始值是第一个操作元
```

**④ 折叠替代循环：统计字母频率**

> [!info] 建议复习原书图表：13.10 的折叠流程图
> 语料以 ASCII 图给出折叠的数据流。**核心结论**：**左操作元是一个部分填充的映射，右操作元是新字母，结果是扩编后的映射**；该映射又被作为下一个 `op` 调用的输入，**最后的结果是包含所有计数的映射**。

```
                            op
                  op-------|------|
        op-----|------|        's'
    |-----|-----|       'i'
empty map    'M'
```

```scala
(Map[Char, Int]() /: "Mississippi") {
  (m, c) => m + (c -> (m.getOrElse(c, 0) + 1))
}
```

> [!note] 关键解析
> **方式之一是访问每个字母，然后更新一个可变映射；另一种方式，将频率映射和新遇到的字母结合在一起，产出一个新的频率映射。**
> 后者**全程无可变状态**——每步产出新 Map，靠 4.3 讲的结构共享保证效率。

**⑤ `scanLeft` / `scanRight`**——**将折叠和映射操作集合在一起，得到的是包含所有中间结果的集合**：

```scala
(1 to 10).scanLeft(0)(_ + _)
// 所有中间结果和最后的和
// Vector(0,1,3,6,10,15,21,28,36,45,55)
```

**三者对比（必背）**：

| 方法 | 初始值 | 返回 |
|---|---|---|
| `reduceLeft(op)` | **无**（用首元素） | **单个值** |
| `foldLeft(init)(op)` | **有** | **单个值** |
| `scanLeft(init)(op)` | **有** | **集合（含所有中间结果）** |

> [!warning] 原文笔误
> 语料示例字符串写作 **`"Mississppi"`**（多一个 `s`），`Mississippi` 正确拼写为 **M-i-s-s-i-s-s-i-p-p-i**。

#### 13.11 拉链操作

**前一节的方法是将操作应用到同一个集合中相邻元素。假设有两个集合，想把相互对应的元素结合在一起**：

```scala
val prices     = List(5.0, 20.0, 8.45)
val quantities = List(10, 2, 1)

prices zip quantities
// 得到一个 List[(Double, Int)]：List((5.0, 10), (20.0, 2), ...)
```

**对每个对偶应用函数很容易**：

```scala
(prices zip quantities) map { p => p._1 * p._2 }
// List(50.0, 40.0, 9.95)
```

**所有物件的总价**：

```scala
((prices zip quantities) map { p => p._1 * p._2 }) sum
```

| 规则 / 方法 | 说明 |
|---|---|
| 长度不等 | **如果一个集合比另一个短，那么结果中对偶数量和较短的那个集合的元素数量相同**。`List(5.0, 20.0, 9.85) zip List(10, 2)` → `List((5.0, 10), (20.0, 2))` |
| **`zipAll`** | **允许指定较短列表的缺省值**：`List(5.0, 20.0, 9.85) zipAll (List(10, 2), 1)` |
| **`zipWithIndex`** | **返回对偶的列表，其中每个对偶中第二个组成部分是每个元素的下标** |

```scala
"Scala".zipWithIndex
// Vector(('S',0), ('c',1), ('a',2), ('l',3), ('a',4))

// 得到最大编码的值的下标为：
"Scala".zipWithIndex.max._2
```

> [!warning] 原文笔误
> 语料 `zipWithIndex` 的结果写作 **`('1', 3)`** —— `Scala` 的第 4 个字符是小写字母 **`l`**，不是数字 `1`。应为 **`('l', 3)`**。

#### 13.12 迭代器

**① 何时用**：可以用 **`iterator` 方法**从集合获取一个迭代器，**通常用于完整构造需要很大开销的集合**。

- **`Source.fromFile` 产出一个迭代器，因为整个文件都读取到内存不是高效的做法。**
- **`Iterable` 中有一些方法可以产出迭代器，比如 `grouped` 和 `sliding`。**

**② 遍历**：

```scala
while (iter.hasNext)
  iter.next()
// 也可以用 for 循环
for (elem <- iter)
```

> [!warning] 核心考点：迭代器是一次性的
> **上述两种方式都会将迭代器移动到集合的末尾，在此之后它就不能再用了。**

**③ 迭代器方法与集合方法同名，但副作用不同**：

- **迭代器有与集合使用起来完全相同的方法。**
- **在调用了如 `map`、`filter`、`count`、`sum` 甚至是 `length` 方法后，迭代器将位于集合的尾端，你不能再继续使用它。**
- **对于其他方法，如 `find` 或 `take`，迭代器位于已找到元素或已取得元素之后。**

> [!warning] 原文笔误
> 语料写 **`Source.FromFile`**，正确是 **`Source.fromFile`**（与方法名一致，首字母小写）。

#### 13.13 流

**① 动机**：**迭代器只有在需要时才去取元素，如果不需要更多元素，则不会付出计算剩余元素的代价。**

**② 流（Stream）**：**是迭代器的替代品，它是一个尾部被懒计算的不可变列表，只有当你需要时它才会被计算。**

```scala
def numsFrom(n: BigInt): Stream[BigInt] = n #:: numsFrom(n + 1)
// #:: 构建的是一个流

val ten = numsFrom(10)      // 得到一个被显示为 Stream(10, ?) 的流对象
ten.tail.tail.tail          // Stream(13, ?) —— 其尾部是未被求值的
```

**③ 流的方法是懒执行的**：

```scala
val squares = numsFrom(1).map(x => x * x)   // 将产出 Stream(1, ?)
// 需要调用 squares.tail 强制对下一个元素求值
```

**④ 取多个值 + 强制求值**：

```scala
squares.take(5).force   // Stream(1,4,9,16,25)
squares.force           // 尝试对一个无穷流的所有值进行求值，引发 OutOfMemory
```

**⑤ 从迭代器构造流**：**用迭代器每一行只能访问一次，而流将缓存访问过的行，允许重新访问它们**：

```scala
val words = Source.fromFile("/usr/share/dict/words").getLines.toStream
words      // Stream(A, ?)
words(5)   // Aachen
words      // Stream(A, A's, AOL, AOL's, Aachen, ?)
```

**迭代器 vs 流（必背对比）**：

| 维度 | `Iterator` | `Stream` |
|---|---|---|
| 能否重新访问 | ❌ **一次性** | ✅ **缓存访问过的元素，可重访** |
| 是否可变 | 有状态（游标） | **不可变列表** |
| 求值 | 懒 | **尾部懒计算** |
| 内存 | O(1) | **O(已访问元素数)**（会增长） |

> [!warning] 原文笔误
> 语料写 **`squqres.tail`**，应为 **`squares.tail`**。

#### 13.14 懒视图

**可以对其他集合应用 `view` 方法得到流的类似效果，该方法产出一个其方法总是被懒执行的集合**：

```scala
val powers = (0 until 1000).view.map(pow(10, _))
// 将产出一个未被求值的集合（不像流，这里连第一个元素都未被求值）

powers(100)
// pow(10, 100) 被计算，但其他值没被计算
```

> [!note] 关键解析：view 与 Stream 的关键差别
> **和流不同，这些视图不缓存任何值，如果再次调用 `powers(100)` 将重新计算。**

**强制求值**：**和流一样，用 `force` 方法可以对懒视图强制求值。将得到与原集合相同类型的新集合。**

**价值：避免大型中间集合**：

```scala
// 前者：先构造 10^n 的集合，再对每个值求倒数 —— 两个大型中间集合
(0 to 1000).map(pow(10, _)).map(1 / _)

// 后者：产出的是记住两个 map 操作的视图；强制求值时，对每个元素两个操作被同时执行
(0 to 1000).view.map(pow(10, _)).map(1 / _).force
```

> [!note] 记忆锚点（三者对比）
> | | 求值时机 | 缓存 | |
> |---|---|---|---|
> | **`Iterator`** | 懒 | 否 | 一次性 |
> | **`Stream`** | 懒 | **是** | 可重访，尾部未求值 |
> | **`view`** | 懒 | **否** | 每次都重算，需 `force` |

#### 13.15 与 Java 集合的互操作

**① 机制**：构建一个 Scala 集合，传递给 Java 方法。**`JavaConversions` 对象提供了用于在 Scala 和 Java 集合之间来回转换的一组方法。**

**② 触发方式：给目标显式指定一个类型**：

```scala
import scala.collection.JavaConversions._
val props: scala.collection.mutable.Map[String, String] = System.getProperties()
```

- **如果你担心那些不需要的隐式转换也被引入的话，只引入需要的即可**：

```scala
import scala.collection.JavaConversions.propertiesAsScalaMap
```

**③ 关键性质：这些转换产出的是包装器（视图，不是拷贝）**：

> [!note] 核心考点
> **注意这些转换产出的包装器，让你可以用目标接口来访问原来的值。**
> 例如 `props` 就是一个**包装器**，**其方法将调用底层的 Java 对象**：
>
> ```scala
> props("com.horstmann.scala") = "impatient"
> ```
>
> **那么包装器调用底层 `Properties` 对象的 `put("com.horstmann.scala", "impatient")`。**
> 即：**改 Scala 侧 = 改 Java 侧**，两边是同一个对象。

> [!warning] 原文笔误
> 语料全节写作 **`JavaConversion`**（单数），正确包名是 **`JavaConversions`**（复数，13.15 共 3 处）。
> 同 3.8 / 4.6：**Scala 2.13 起该包废弃**，改用 `scala.jdk.CollectionConverters._` 的显式 `.asJava` / `.asScala`。

#### 13.16 线程安全集合

**Scala 提供 6 个特质，可以将它们混入集合，让集合的操作变成同步的**：

| 特质 |
|---|
| `SynchronizedBuffer` |
| `SynchronizedMap` |
| `SynchronizedPriorityQueue` |
| `SynchronizedQueue` |
| `SynchronizedSet` |
| `SynchronizedStack` |

**如下代码构建出的就是一个带有同步操作的映射**：

```scala
val scores = new scala.collection.mutable.HashMap[String, Int]
  with scala.collection.mutable.SynchronizedMap[String, Int]
```

> [!warning] 本书给出的建议（反直觉，务必记住）
> **最好使用 `java.util.concurrent` 包中的集合，如 `ConcurrentHashMap`，然后再将它们转换成 Scala 集合。因为同步集合更高效。**
> 即：**"混入 `Synchronized*` 特质"是粗粒度全表锁，性能差**；`ConcurrentHashMap` 的分段锁/CAS 才是正解。
> 这是本章少数"**Scala 推荐用 Java 方案**"的地方。

#### 13.17 并行集合

**① 基本用法**：假设 `coll` 是一个大型集合：

```scala
coll.par.sum          // 并行对 coll 求和
coll.par.count(_ % 2 == 0)
```

- **`par` 方法产出当前集合的一个并行实现，该实现会尽可能并行地执行集合中的方法。**
- `coll.par.count(...)`：**并行地对偶集合求取前提表达式，然后将结果集合组合在一起，得出所有偶数的数量。**

**② 并行遍历**：

```scala
for (i <- (0 until 100).par) print(i + " ")
// 数字是按照作用于该任务的线程产出的顺序输出的（顺序不确定）
```

**③ 类型体系与陷阱**：

> [!warning] 核心考点（三条）
> 1. **如果并行计算修改了共享的变量，则结果无法预知。即不要更新一个共享的计数器：**
>
>    ```scala
>    var count = 0
>    for (c <- coll.par) { if (c % 2 == 0) count += 1 }   // ❌ 结果不可预知
>    ```
>
> 2. **`par` 方法返回的并行集合的类型扩展自 `ParSeq`、`ParSet` 或 `ParMap` 特质的类型，所有这些特质都是 `ParIterable` 子类型。**
>    **这些并不是 `Iterable` 的子类型，所以不能将并行集合传递给 `Iterable`、`Seq`、`Set` 等。**
>    **可以用 `seq` 方法将并行集合转换为串行。**
> 3. **不是所有方法都可以转换为并行。操作符必须是可自由结合的才可转换**——**如加法可以，但减法就不行**：`(a-b)-c != a-(b-c)`。
>    **`reduceLeft` 和 `reduceRight` 要求每个操作符必须按照先后顺序被应用**（所以它们**不适合**并行化）。

> [!note] 判断口诀
> **能并行 = 满足结合律 + 无共享可变状态 + 顺序无关。**
> 求和 ✅（`+` 可结合）；求差 ❌（`-` 不可结合）；共享计数器 ❌（有副作用）。
> 需要"顺序无关"时用 **`reduce`（而非 `reduceLeft`/`reduceRight`）**，它才允许并行重排。

> [!warning] 原文笔误
> 语料写 **`ParIteratble`**（应为 **`ParIterable`**），并写"可以用 **`ser`** 方法"——**应为 `seq` 方法**（`ParIterable.seq` 转回串行集合，`ser` 不存在）。

---

### 第 14 章 模式匹配和样例类

> [!abstract] 本章主线
> **模式匹配** 是 Scala 的"瑞士军刀"，本章从最朴素的 `match`（更好的 switch）一路铺到 **`Option`**：
> `match` → 守卫 → 变量模式 → 类型模式 → 数组/列表/元组模式 → **提取器（回扣第 11 章）** → 变量声明与 `for` 中的模式 → **样例类（case class）** → `copy` → 中置表示法 → 嵌套结构 → 密封类 → 模拟枚举 → `Option`。
> 一句话总结样例类：**`case class` = `val` 参数 + 伴生 `apply` + 免费 `toString/equals/hashCode/copy` + 提取器**，专为模式匹配优化。

#### 14.1 更好的 switch

```scala
var sign = ...
val ch: Char = ...

ch match {
  case '+' => sign = 1
  case '-' => sign = -1
  case _   => sign = 0
}
```

| 要点 | 说明 |
|---|---|
| 默认分支 | **与 `default` 等效的是捕获所有的 `case _` 模式** |
| 无匹配时 | **如果没有模式能匹配，抛出 `MatchError`** |
| `break` | **Scala 中不需要对每个分支使用 `break`**（不会 fall-through） |
| 表达式性 | **与 `if` 类似，`match` 也是表达式而不是语句** |
| 类型 | **可以在 `match` 表达式中使用任何类型，而不仅仅是数字** |

**`match` 是表达式（可以赋值）**：

```scala
sign = ch match {
  case '+' => 1
  case '-' => -1
  case _   => 0
}
```

**匹配任何类型**：

```scala
color match {
  case Color.RED => ...
  case Color.BLACK => ...
  ...
}
```

> [!warning] 原文笔误
> 语料小节标题写作 **`14.1 更好的 swtich`** —— 应为 **`switch`**（字母换位）。

#### 14.2 守卫

**场景**：假设想要扩展实例以匹配所有数字。可以简单添加多个标签，例如 `case '0'`：`case '1'`…`case '9'`。**在 Scala 中，需要给模式添加守卫**：

```scala
ch match {
  case '+' => sign = 1
  case '-' => sign = -1
  case _ if Character.isDigit(ch) => digit = Character.digit(ch, 10)   // 给 case _ 添加守卫
  case _ => sign = 0
}
```

- **守卫可以是任何 Boolean 条件。**

> [!note] 关键解析
> 守卫的形式是 **`case 模式 if 条件 =>`**。匹配流程：**先匹配模式，再检查守卫**；守卫不通过就继续往下找下一个 `case`。
> 所以上例中 `case _ if Character.isDigit(ch)` 必须排在裸 `case _` **之前**，否则永远轮不到它。

#### 14.3 模式中的变量

**如果 `case` 关键字后面跟着一个变量，那么匹配的表达式会被赋值给那个变量**：

```scala
str(i) match {
  case '+' => sign = 1
  case '-' => sign = -1
  case ch  => digit = Character.digit(ch, 10)
}
```

- **可以将 `case _` 看做这个特性的特殊情况，只不过变量名是 `_` 罢了。**
- **如果变量名是 `_`，那么在 `=>` 后使用 `_` 是不行的。**

**可以在守卫中使用变量**：

```scala
str(i) match {
  case ch if Character.isDigit(ch) => digit = Character.digit(ch, 10)
}
```

**变量模式 vs 常量模式的冲突与判别规则（必背）**：

```scala
import scala.math._
x match {
  case Pi => ...   // 这是常量还是变量？
  ...
}
```

> [!note] 判别规则
> **Scala 如何知道 `Pi` 是常量而不是变量？规则是：变量必须以小写开头。**
> - **大写开头** → 被当作**常量**（去查找 `Pi` 这个标识符的值）。
> - **小写开头** → 被当作**变量模式**（绑定新变量，遮蔽同名常量）。
>
> **如果有一个小写字母开头的常量，则需要将它包含在反引号中**：
>
> ```scala
> import scala.math._
> x match {
>   case `test` => ...   // 反引号 → 强制当常量用
>   ...
> }
> ```

#### 14.4 类型模式

**可以对表达式的类型进行匹配**：

```scala
obj match {
  case x: Int => x
  case s: String => Integer.parseInt(s)
  case _: BigInt => Int.MaxValue
  case _ => 0
}
```

- **在 Scala 中，更倾向于使用这样的模式匹配，而不是 `isInstanceOf` 操作符**（呼应 8.3）。
- 第一个模式中，**匹配到的值被当做 `Int` 绑到 `x`**；第二个模式中，**值被当做 `String` 绑到 `s`**。

> [!warning] 易错点：匹配类型时必须给出变量名
> ```scala
> obj match {
>   case _: BigInt => Int.MaxValue   // 匹配任何类型为 BigInt 的对象
>   case BigInt    => -1             // 匹配类型为 Class 的 BigInt 对象（即伴生对象本身！）
> }
> ```
> **否则，将会拿对象本身来进行匹配**——`case BigInt` 不带 `_:`，就变成"**匹配值等于 `BigInt` 这个对象**"，语义完全不同。

**泛型擦除（必考）**：

> [!warning] 核心考点：类型擦除
> **匹配发生在运行期，JVM 中的泛型信息是被擦掉的。因此，不能用类型来匹配特定的 `Map` 类型。**
>
> ```scala
> case m: Map[String, Int] => ...   // don't do this（类型参数被擦除，等价于 Map[_, _]）
> case m: Map[_, _] => ...          // ok，可以匹配通用的映射
> ```
>
> **但对于数组而言，元素类型信息是完好的。可以匹配到 `Array[Int]`。**
> 原因：**JVM 中数组是 reified 的（运行时保留元素类型），泛型不是。**

#### 14.5 匹配数组、列表和元组

**匹配数组**——在模式中使用 `Array` 表达式：

```scala
arr match {
  case Array(0)     => "0"
  case Array(x, y)  => x + " " + y
  case Array(0, _*) => "0 ..."
  case _            => "something else"
}
```

| 模式 | 匹配 |
|---|---|
| `case Array(0)` | **包含 0 的数组**（长度 1） |
| `case Array(x, y)` | **任何带有两个元素的数组**，并将这两个元素绑定到 `x` 和 `y` |
| `case Array(0, _*)` | **任何以 0 开始的数组** |

**匹配列表**——可以用同样的方式：

```scala
lst match {
  case 0 :: Nil      => "0"
  case x :: y :: Nil => x + " " + y
  case 0 :: tail     => "0..."
}
```

**匹配元组**——在模式中使用元组表示法：

```scala
pair match {
  case (0, _) => "0.."
  case (y, 0) => y + " 0"
  case _      => "neither is 0"
}
```

> [!note] 关键解析
> - 列表模式用的是 **`::`** 这个 `case class` 的**中置表示法**（14.11 会讲）。
> - `_*` 表示"**剩余任意多个元素**"，是 `unapplySeq` 的产物。
> - 语料原文一句"**Scala 进行模式匹配的时候会擦除类型，因此第三行使用占位符**"表述含混——**本意**是：`Array(0, _*)` 里用 `_*` 占位表示"后面还有任意个元素"。

#### 14.6 提取器

**上述 14.5 这些功能背后是提取器机制**——**带有从对象中提取值的 `unapply` 和 `unapplySeq` 方法的对象**。

- **`unapply` 方法用于提取固定数量的对象**；
- **`unapplySeq` 提取的是一个序列，可长可短。**

```scala
arr match {
  case Array(0, x) => "0"
  ...
}
```

> [!note] 关键解析（回扣 11.8 / 11.10）
> **`Array` 伴生对象就是一个提取器，它定义了一个 `unapplySeq` 方法。**
> **该方法被调用时，是以被执行匹配动作的表达式作为参数**，而**不是模式中看上去像是参数的表达式**。
> 即：**`Array.unapplySeq(arr)` 产出一个序列的值**（数组中的值）。
> **第一个值与 0 进行比较，而第二个值被赋值给 `x`。**
>
> 这个"参数是 `arr` 而不是模式里的东西"的澄清非常重要——**提取器的输入永远是 `match` 左边的那个值**。

> [!warning] 原文笔误
> 语料写 **"`Array` 半生对象"**，应为 **伴生对象**（同 10.14、13.2 的错误）。

#### 14.7 变量声明中的模式

**模式是可以带变量的，也可以在变量声明中使用这样的模式**：

```scala
val (x, y) = (1, 2)     // 同时把 x 定义为 1，把 y 定义为 2
```

- **对于使用那些返回对偶的函数而言很有用**：

```scala
val (q, r) = BigInt(10) /% 3
// /% 方法返回包含商数和余数的对偶，而这两个值分别被变量 q 和 r 捕获到
```

**同样的语法可以用在任何带有变量的模式**：

```scala
val Array(first, second, _*) = arr
// 将数组 arr 中的第一个和第二个元素分别赋值给 first 和 second
```

> [!warning] 变量声明中的模式匹配**可能失败**
> 如果 `arr` 只有 1 个元素，`val Array(first, second, _*) = arr` 会**抛 `MatchError`**（因为没有 `match` 的"其他分支"可兜底）。
> 所以这种写法**只在你确信结构一定匹配时用**。

#### 14.8 for 表达式中的模式

**`for` 推导式中使用带变量的模式。对每一个遍历到的值，这些变量都会被绑定。可以方便地遍历映射**：

```scala
import scala.collection.JavaConversions.propertiesAsScalaMap
for ((k, v) <- System.getProperties())
  println(k + " -> " + v)
// 对映射中的每一个对偶，k 被绑定到键，v 被绑定到值
```

**在 `for` 推导式中，失败的匹配将被忽略**——如下循环将**打印出所有值为空白的键，跳过其他键**：

```scala
for ((k, "") <- System.getProperties())
  println(k)
```

**也可以使用守卫**：

```scala
for ((k, v) <- System.getProperties() if v == "")
  println(k)
```

> [!warning] 原文笔误
> 语料写 `for ((k, "") <- System.getProperties() if v == "")` —— **模式里没有绑定 `v`**（用了常量 `""`），守卫里却引用 `v`，**代码无法编译**。
> 正确写法应绑定变量：**`for ((k, v) <- ... if v == "")`**。

> [!note] 关键解析："失败的匹配被忽略"是怎么做到的
> `for` 推导式会被翻译成对 `withFilter` 的调用——**模式匹配失败的元素被过滤掉，而不是抛异常**。
> 这与 14.7 的 `val` 声明形成对比：**`for` 里的模式是"过滤"，`val` 里的模式是"断言"。**

#### 14.9 样例类

**样例类是一种特殊的类，它们经过优化以被用于模式匹配**。有两个扩展自常规（非样例）类的样例类：

```scala
abstract class Amount
case class Dollar(value: Double) extends Amount
case class Currency(value: Double, unit: String) extends Amount
```

- **也可以有针对单例对象的样例类**：

```scala
case object Nothing extends Amount
```

**用模式匹配匹配类型并绑定属性值**：

```scala
amt match {
  case Dollar(v)   => "$" + v
  case Currency(_, u) => "Oh noes, I got " + u
  case Nothing     => " "
}
```

> [!note] 核心考点：声明样例类时自动得到的四样东西（必背）
> | # | 自动获得 |
> |---|---|
> | ① | **构造器中的每一个参数都成为 `val`**，除非它被显式声明为 `var` |
> | ② | **在伴生对象中提供 `apply` 方法**，让你不用 `new` 关键字就能构造出相应对象，比如 **`Dollar(29.95)`** |
> | ③ | **将生成 `toString`、`equals`、`hashCode` 和 `copy` 方法**，除非显式定义这些方法 |
> | ④ | （补充，见 14.6）**伴生对象同时获得 `unapply`/`unapplySeq`**——所以才能出现在 `case` 后面 |
>
> **除上述之外，样例类和其他类完全一样。可以添加方法和字段，扩展它们。**

> [!warning] 原文笔误
> 语料 `abstract class Amout` 与 `extends Amount` **拼写不一致**（`Amout` / `Amount`），应为 **`Amount`**（14.14 同样出现 `Amout`）。

#### 14.10 copy 方法和带名参数

**样例类的 `copy` 方法创建一个与现有对象值相同的新对象**：

```scala
val amt = Currency(29.95, "EUR")
val price = amt.copy()
```

- **`Currency` 对象不可变，所以该方法用处不大**（复制出来一模一样）。
- **不过可以用带名参数修改某些属性**（呼应 2.8）：

```scala
val price = amt.copy(value = 19.95)
// 或
val price = amt.copy(unit = "CHF")
```

> [!note] 关键解析
> `copy` + 带名参数 = **不可变对象的"部分更新"**。
> Java 里要写 `new Currency(19.95, amt.getUnit())`；Scala 里 `amt.copy(value = 19.95)`——**字段多了以后优势巨大**（不用管其他字段）。

#### 14.11 case 语句中的中置表示法

**如果 `unapply` 方法产生一个对偶，可以在 `case` 语句中使用中置表示法。尤其是，对于有两个参数的样例类，可以使用中置表示法来表示它**：

```scala
amt match { case a Currency u => ... }   // 等同于 case Currency(a, u)
```

> [!note] 关键解析
> - 这里 **`Currency` 出现在中间**，左右各一个绑定变量 `a`、`u`——**看起来像中置操作符**（呼应 11.2）。
> - 底层：`Currency` 伴生对象的 `unapply` 返回 `Option[(Double, String)]`（正好是个**对偶**），所以能写成中置。
> - 实际最常见的例子就是 **`case head :: tail`**（`::` 的 `unapply` 返回 `(head, tail)` 对偶）——14.5 的列表模式就用到了它。

#### 14.12 匹配嵌套结构

**样例类经常被用于嵌套结构**：

```scala
abstract class Item
case class Article(desc: String, price: Double) extends Item
case class Bundle(desc: String, discount: Double, items: Item*) extends Item
```

**因为可以不用 `new`，很容易给出嵌套对象定义**：

```scala
Bundle("Father's day special", 20.0,
  Article("Scala for the Impatient", 39.5),
  Bundle("Other", 3.42, Article("aaa", 32)))
```

**模式可以匹配到特定的嵌套**：

```scala
case Bundle(_, _, Article(descr, _), _*) => ...
// 上述代码将 descr 绑定到 Bundle 的第一个 Article 的描述
```

**也可以用 `@` 表示法将嵌套的值绑定到变量**：

```scala
case Bundle(_, _, art @ Article(_, _), rest @ _*) => ...
// art 是 Bundle 中的第一个 Article，而 rest 是剩余 Item 的序列
```

> [!warning] `rest @ _*` 中的 `_*` 是必需的
> 以下模式：
>
> ```scala
> case Bundle(_, _, art @ Article(_, _), rest @ _) => ...
> ```
>
> **将只能匹配到那种只有一个 Article + 有一个 Item 的 Bundle**，而**这个 Item 被绑定到 `rest` 变量**（`_` 只匹配"恰好一个"）。
> 对比：`rest @ _*` 匹配"**零个或多个**"。

> [!note] `@` 表示法记忆
> **`变量 @ 模式`** = "**按右边的模式匹配，同时把整个匹配到的值绑到左边的变量**"。
> 这是 Scala 模式匹配的"**既要拆开看、又要留整体**"的标准写法。

> [!warning] 原文笔误（14.12 多处）
> `Ariticle` → **`Article`**（3 处）；`desr` → **`descr`**；`"Father's day sepcial"` → **`special`**；`"asd"` 明显是占位乱码。

#### 14.13 样例类是"险恶"的吗？

**适用条件**：**样例类适用于那种标记不会改变的结构。**

> [!note] 核心例子：`List` 本身就是样例类实现的
> **Scala 的 `List` 就是用样例类实现的。列表从本质上讲是**：
>
> ```scala
> abstract class List
> case object Nil extends List
> case class ::(head: Any, tail: List) extends List
> ```
>
> **列表要么是空的，要么有一头一尾（尾部可能是空的，也可能是非空的）。没人会增加一个新的样例。**
> （呼应 13.4.8 的真实源码：`case object Nil extends List[Nothing]`、`final case class ::[B](...)`。）

**在合适的地方用样例类，十分简便的，理由三条**：

| # | 理由 |
|---|---|
| ① | **模式匹配通常比继承更容易把我们引向更精简的代码** |
| ② | **构造时不需要用 `new` 的复合对象更加易读** |
| ③ | **免费得到 `toString`、`equals` 等方法** |

> [!question] 那"险恶"在哪？
> 标题里的"险恶"（原文用"邪恶/险恶"之意）指的是：**`case class` 把你的内部表示"公开"了**（`val` 参数 + `unapply` + 结构化的 `equals`）。
> 一旦外部代码依赖了你的字段结构，**以后改字段就是破坏性变更**。
> 所以：**稳定的值对象（DTO/AST/消息）用 case class；有封装需求的可变实体用普通 class。**

> [!warning] 原文笔误
> 语料写 **`case Object Nil extends List`** —— 应为 **`case object Nil`**（关键字小写）。

#### 14.14 密封类

**动机**：**当你用样例类做模式匹配时，可能想让编译器帮助确保已经列出了所有可能的选择。要达到这个目的，需要将样例类的通用超类声明为 `sealed`**：

```scala
sealed abstract class Amount
case class Dollar(value: Double) extends Amount
case class Currency(value: Double, unit: String) extends Amount
```

> [!note] 核心考点（两条）
> 1. **密封类的所有子类都必须在该密封类相同的文件中定义。** 如果要添加一个类，则必须声明在 `Amount` 声明的文件中：
>
>    ```scala
>    case class Euro(value: Double) extends Amount
>    ```
> 2. **如果某个类是密封的，那么在编译期所有子类都是可知的，因而编译器可以检查模式语句的完整性。**
>
> **让所有（同一组）样例类扩展某个密封的类或特质是个好的做法。**

> [!tip] 实际收益
> 加了 `sealed` 之后，漏写一个 `case` 分支，编译器会给出 **`match may not be exhaustive`** 警告。
> 这是把"运行期 `MatchError`"提前到"编译期警告"的关键手段。

#### 14.15 模拟枚举

**样例类可以在 Scala 中模拟出枚举类型**：

```scala
sealed abstract class TrafficLightColor
case object Red    extends TrafficLightColor
case object Yellow extends TrafficLightColor
case object Green  extends TrafficLightColor

color match {
  case Red    => "stop"
  case Yellow => "hurry up"
  case Green  => "go"
}
```

- **也可以用 `Enumeration` 助手类实现**（见 6.6）。

**两种枚举方案对比**：

| 方案 | 优点 | 缺点 |
|---|---|---|
| **`Enumeration`**（6.6） | 有 `values` 可遍历、有 `id` | **类型是 `X.Value`**，模式匹配支持弱 |
| **`sealed` + `case object`**（14.15） | **模式匹配 + 编译期穷尽检查**、可扩展字段和方法 | 要枚举所有值需自己维护一个 `List` |

#### 14.16 Option 类型

**标准库中的 `Option` 类型用样例类表示那种可能存在、也可能不存在的值**。

| 组成 | 说明 |
|---|---|
| **`Some`**（样例子类） | **包装了某个值**，例如 `Some("Fred")` |
| **`None`**（样例对象） | **表示没有值**。这比使用空字符串更有意义 |

- **`Option` 支持泛型**，`Some("Fred")` 的类型为 **`Option[String]`**。
- **`Map` 类的 `get` 方法返回一个 `Option`。** 如果对于给定的键没有对应的值，则返回 `None`；如果有值，就会将该值包在 `Some` 中返回。

**分析 `Option` 的三种方法**：

```scala
// ① 模式匹配
scores.get("Alice") match {
  case Some(score) => println(score)
  case None        => println("No score")
}

// ② getOrElse
println(scores.get("Alice").getOrElse("No score"))
scores.getOrElse("Alice", "No score")   // Map 类也提供了 getOrElse 方法（见 4.2）

// ③ for 推导式：如果想略过 None 值
for (score <- scores.get("Alice")) println(score)
// 如果 get 方法返回 None，什么都不发生
```

> [!note] 关键解析：为什么 `for (score <- scores.get("Alice"))` 能工作
> `Option` **本身就是一个集合**（有 `map`、`flatMap`、`filter`、`foreach`）——`Some(x)` 是"**只含一个元素的集合**"，`None` 是"**空集合**"。
> 所以 14.8 的"`for` 里失败的匹配被忽略"规则在这里同样适用：**`None` 就是 0 次迭代**。
> 这正是 **`Option` 能链式组合**（`flatMap`）而 `null` 不能的根本原因。

**`Option` 的源码声明**：

```scala
sealed abstract class Option[+A] extends Product with Serializable
```

- **其中 `Some` 和 `None` 都继承自 `Option`**。
- **`sealed` 关键字表示 `Option` 下定义的子类都必须在同一个文件中。**
- **这样的好处是当使用模式匹配 `match` 时，编译器会去检查所有的选项是否列出。**

> [!warning] 原文笔误
> ① 语料写 `extends Produce with Serializable` —— 应为 **`Product`**（`Produce` 是错字）。
> ② 语料多处把 `scores` 写成 **`soces`** / **`socres`**。

> [!tip] 复习建议：`Option` 的正确姿势
> 不要用 `opt.get`（会抛 `NoSuchElementException`，等于把 `null` 问题换了个马甲）。
> 优先用 `getOrElse`、`fold`、`match`、或 `for` 推导式链式组合。

---

### 第 15 章 注解

> [!abstract] 本章主线
> 两条线：**语法（15.1-15.4）** 与 **用途（15.5-15.6）**。
> 用途分两类：**① 与 Java 互操作**（修饰符、标记接口、受检异常、变长参数、JavaBean）；**② 编译器优化**（尾递归、跳转表/内联、可省略方法、@specialized）。
> 最实用的一条：**`@tailrec` —— 你以为的尾递归，编译器未必认为是**。

#### 15.1 什么是注解

1. **可以在 Scala 中使用 Java 注解。**
2. **Scala 中注解可影响编译过程。**

> [!note] 关键解析
> 与 Java 注解主要作用于运行期反射不同，**Scala 注解最常作用于编译期**——`@tailrec`（强制检查）、`@switch`（检查跳转表）、`@elidable`（直接删代码）、`@specialized`（生成重载版本）**都是编译期的**。

#### 15.2 什么可以被注解

**① 可为类、方法、字段、局部变量和参数添加注解**：

```scala
@Entity class Credentials
@BeanProperty var username = _
```

**② 可以同时添加多个注解，先后次序没影响**：

```scala
@BeanProperty @Id var username = _
```

**③ 给主构造器添加注解**——需要**将注解放置在构造器之前，并加上一对圆括号**：

```scala
class Credentials @Inject() (var username: String, var password: String)
```

**④ 为表达式添加注解**——需要在**表达式后添加冒号，然后是注解本身**：

```scala
(myMap.get(key): @unchecked) match { ... }
// 为表达式 myMap.get(key) 添加注解
```

**⑤ 可以为类型参数添加注解**：

```scala
class MyContainer[@Specialized T]
```

**可注解目标汇总**：

| 目标 | 写法 |
|---|---|
| 类 | `@Entity class Credentials` |
| 字段 | `@BeanProperty var username = _` |
| 主构造器 | `class C @Inject() (...)` |
| 表达式 | `(expr: @unchecked) match {...}` |
| 类型参数 | `class MyContainer[@Specialized T]` |
| 局部变量 / 参数 | 同样支持 |

> [!warning] 原文笔误
> ① 语料把示例类名写作 **`Crenditials` / `Crendentials`**，正确拼写是 **`Credentials`**（15.2 与 15.4 共 3 处）。
> ② `class Crendentials @Inject() {var username: String, var password: String}` —— 主构造器参数应该用**圆括号 `()` 而不是花括号 `{}`**，应为 `class Credentials @Inject() (var username: String, var password: String)`。

#### 15.3 注解参数

**Scala 注解参数可以是任何类型。**

> [!note] 对比 Java
> Java 注解参数**只能是**：基本类型、`String`、`Class`、枚举、注解、以及这些类型的数组。
> Scala 放宽了限制——但**能传给 Java 注解的仍受 JVM 限制**，所以"可以是任何类型"主要指 **Scala 自己的注解**。

#### 15.4 注解实现

**① 注解必须扩展 `Annotation` 特质**：

```scala
class unchecked extends annotation.Annotation
```

**② 两种特质的选择**：注解可以选择扩展 **`StaticAnnotation`** 或 **`ClassfileAnnotation`** 特质。

| 特质 | 语义 |
|---|---|
| **`StaticAnnotation`** | **在编译单元中可见，它将放置 Scala 特有的元数据到类文件中** |
| **`ClassfileAnnotation`** | **本意是在类文件中生成 Java 注解元数据** |

- **一个编写的新的 Java 注解也可以在 Scala 类中实现该注解。**

**③ Scala 字段定义会引出多个 Java 特性，而它们都有可能被添加注解**：

```scala
class Credentials(@NotNull @BeanProperty var username: String)
```

> [!note] 核心考点：一个字段 = 6 个可注解目标（必背）
> 在这里，**总共有 6 个可以被注解的目标**：
>
> | # | 目标 |
> |---|---|
> | 1 | **构造器参数** |
> | 2 | **私有的实例字段** |
> | 3 | **取值器方法 `username`** |
> | 4 | **改值器方法 `username_=`** |
> | 5 | **bean 取值器方法 `getUsername`** |
> | 6 | **bean 改值器方法 `setUsername`** |
>
> **默认：构造器参数注解仅会被应用到参数自身，而字段注解只能应用到字段。**
> **元注解 `@param`、`@field`、`@getter`、`@setter`、`@beanGetter` 和 `@beanSetter` 将使得注解被附在别处。**

> [!warning] 原文笔误
> 语料示例写 **`class unckecked extends annotation.Annotation`** —— 应为 **`unchecked`**（`n` 与 `c` 换位）。

#### 15.5 针对 Java 特性的注解

**Scala 类库提供一组用于与 Java 交互的注解。**

##### 15.5.1 Java 修饰符

**对于那些不是很常用的 Java 特性，Scala 使用注解而不是修饰符关键字**：

```scala
@volatile var done = false   // @volatile 关键字将字段标记为易失的，在 JVM 中将成为 volatile 字段
@transient ...               // @transient 标记为瞬态的
```

**`@strictfp`**：**对应 Java 中的 `strictfp` 修饰符，该方法使用 IEEE 的 double 值进行浮点运算，而不是使用 80 位扩展精度**。

- **计算结果更慢，但代码可移植性更高。**

```scala
@strictfp def calc(x: Double) ...
```

> [!warning] 原文笔误
> ① 语料写 **"@volatile 关键字"** —— **`@volatile` 是注解，不是关键字**（本节开头明明说"Scala 使用注解而不是修饰符关键字"）。
> ② `@volatile var done = false` 的注释写 **"volatitle"**，应为 **`volatile`**。
> ③ 示例写作 **`@strictftp def cal(x: Double)`** —— 应为 **`@strictfp def calc(x: Double)`**（`strictfp` 拼错，`cal` 应为 `calc`）。
> ④ 注解名大小写：正文写作 **`@Specialized`**（15.2）而 15.6.4 写作 **`@specialized`** —— **正确应为小写 `@specialized`**，与 `@volatile`/`@transient`/`@strictfp` 一致。

##### 15.5.2 标记接口

**Scala 用 `@cloneable` 和 `@remote` 而不是 `Cloneable` 和 `java.rmi.Remote` 标记接口来标记可被克隆和远程的对象**：

```scala
@cloneable class Employee
```

- **`@serializable` 注解已经过时。使用扩展 `scala.Serializable` 特质**（呼应 9.8）。
- **对于可序列化的类，可以使用 `@SerialVersionUID` 注解指定序列化版本**：

```scala
@SerialVersionUID(6123243643L)
class Employee
```

##### 15.3 受检异常

> [!warning] 原文编号错误
> 语料把这一节编号为 **`15.3 受检异常`**，但按上下文（夹在 15.5.2 与 15.5.4 之间）**应为 `15.5.3`**。**此处按原文保留编号并标注。**

**背景**：**和 Scala 不同，Java 编译器会跟踪受检查异常。如果你从 Java 代码中调用 Scala 中的方法，其签名应包含那些可能被抛出的受检查异常。**

**用 `@throws` 注解生成正确的签名**：

```scala
class Book {
  @throws(classOf[IOException]) def read(filename: String) { ... }
}
```

Java 版的签名为：

```java
void read(String filename) throws IOException
```

> [!warning] 核心考点
> **如果没有 `@throws` 注解，Java 代码将不能捕获该异常**（Scala 侧没有受检异常声明，Java 编译器认为不会抛）：
>
> ```java
> try {
>   book.read("war-and-peace.txt");
> } catch (IOException ex) {   // 如果没有声明 @throws 注解，该代码编译错误
>   ...
> }
> ```

##### 15.5.4 变长参数

**`@varargs` 注解让你可以从 Java 调用 Scala 的带有变长参数的方法。**

默认情况：

```scala
def process(args: String*)
```

**Scala 编译器将会把变长参数翻译成序列**：

```scala
def process(args: Seq[String])
```

- **这样的方法签名在 Java 中很难用**（Java 侧得自己构造一个 `Seq`）。

**加上 `@varargs`**：

```scala
@varargs def process(args: String*)
```

则编译器将生成如下 Java 方法（**桥接方法**）：

```java
void process(String... args)
```

- **该方法将 `args` 数组包装在 `Seq` 中，然后调用那个实际的 Scala 方法。**

##### 15.5.5 JavaBeans

**如果你给一个字段添加上了 `@scala.reflect.BeanProperty` 注解，编译器将生成 JavaBean 风格的 getter 和 setter**：

```scala
class Person {
  @BeanProperty var name: String = _
}
```

上述定义**除了生成 Scala 版的 getter 和 setter**，还将生成如下方法：

```scala
getName(): String
setName(newValue: String): Unit
```

- **`@BooleanBeanProperty` 生成带有 `is` 前缀的 getter 方法，用于 `Boolean`。**

> [!note] 呼应 5.5
> 5.5 节讲过 `@BeanProperty` 生成 4 个方法（Scala 版 getter/setter + JavaBean 版 getter/setter）。
> 本节补充：**对 `Boolean` 字段要用 `@BooleanBeanProperty`，才会生成 `isXxx()` 而不是 `getXxx()`** —— 这是 JavaBean 规范对布尔字段的特殊约定。

#### 15.6 用于优化的注解

**Scala 类库中的有些注解可以控制编译器优化。**

##### 15.6.1 尾递归

**递归调用时能被转化成循环，这样能节约栈空间。在函数式编程中，这是很重要的——我们通常会使用递归方法来遍历集合。**

```scala
object Util {
  def sum(xs: Seq[Int]): BigInt =
    if (xs.isEmpty) 0 else xs.head + sum(xs.tail)
}
```

> [!warning] 这个方法**无法**被优化
> **因为计算过程的最后一步是加法，而不是递归调用。**

**稍微调整变换一下就可被优化了**（引入累加器）：

```scala
def sum2(xs: Seq[Int], partial: BigInt): BigInt =
  if (xs.isEmpty) partial else sum2(xs.tail, xs.head + partial)
```

- **`partial` 被作为参数传递，用 `sum2(xs, 0)` 的方式调用该方法。**
- **由于计算过程的最后一步是递归调用同一个方法，因此它可以被变换成跳回到方法顶部的循环。**
- **Scala 编译器会自动对第二个方法应用"尾递归"优化。**
- 如果你调用 `sum(1 to 10000000)` 会得到一个**栈溢出错误**；不过调用 `sum2(1 to 100000, 0)` 会得到正确值。

> [!note] 核心考点：`@tailrec`
> **Scala 编译器进行尾优化可能不能正常进行，需要加上 `@tailrec` 注解强制尾优化——这样如果编译器无法应用尾优化，它就会报错。**
>
> 用法：`@annotation.tailrec def sum2(...) = ...`
> 价值：**把"我以为它是尾递归"变成"编译器证明它是尾递归"**。典型失效场景：递归调用被包在 `try` 里、或者是某个对象的虚方法（可被重写）。
> 呼应 12.9 的 `until`：**它是尾递归，但最好加 `@tailrec` 验证。**

> [!warning] 原文笔误
> 语料把累加器参数写作 **`partital`**（3 处），应为 **`partial`**。
> 另外"调用 `sum2(1 to 100000, 0)`"里的数字是 **10 万**，而前面栈溢出的例子是 **1000 万**——两者数量级不同（原文如此，非矛盾，但对比时要注意）。

##### 15.6.2 跳转表生成与内联

**① `@switch`**：**Scala 中 `switch` 语句通常可以被编译成跳转表，更高效。`@switch` 注解让你检查 Scala 的 `match` 语句是不是真的被编译成了跳转表。**

**将注解应用到 `match` 语句前的表达式**：

```scala
(n: @switch) match {
  case 0 => "Zero"
  case 1 => "One"
  case _ => "?"
}
```

- 若没能编译成跳转表（比如 case 里用的是字符串比较或类型判断），**编译器会给出警告**。

**② `@inline` / `@noinline`**：**另一个常见的优化方法是内联——将方法调用语句替换成被调用的方法体。**

- **可以将方法标记为 `@inline` 来建议编译器做内联，或标记为 `@noinline` 来告诉编译器不要内联。**
- **通常，内联发生在 JVM 内部，它的"即时"编译器不需要我们用注解告诉它该怎么做，也可能有很好的效果。**
- **可以用 `@inline` 和 `@noinline` 来告诉 Scala 编译器要不要内联，如果有必要。**

> [!note] 关键解析
> 注意措辞是"**建议**"（`suggest`）——JVM 的 JIT 会自己做内联决策，Scala 的 `@inline` 只是给 **Scala 编译器**的提示，**不是强制**。

> [!warning] 原文笔误
> 语料本节写作 **`@swtich`**（两处）与"Scala 中 **`swtich`** 语句"——应为 **`@switch`** / **`switch`**。
> 另：Scala **没有 `switch` 语句**，本节说的是 `match` 表达式被编译成跳转表。

##### 15.6.3 可省略方法

**`@elidable` 注解给那些可以在生产代码中移除的方法打上标记**：

```scala
@elidable(500) def dump(props: Map[String, String]) { ... }
```

如果用如下命令编译：

```bash
scalac -Xelide-below 800 myprog.scala
```

**上述代码不会被生成**（500 < 800，被省略）。

**`@elidable` 对象定义的数值常量（必背）**：

| 常量 | 值 |
|---|---|
| **`MAXIMUM` 或 `OFF`** | **`Int.MaxValue`** |
| **`ASSERTION`** | **2000** |
| **`SEVERE`** | **1000** |
| **`WARNING`** | **900** |
| **`INFO`** | **800** |
| … | （还有更低的级别，如 `CONFIG`、`FINE`、`FINER`、`FINEST`） |

**可以在注解中使用这些常量**：

```scala
import scala.annotation.elidable._
@elidable(FINE) def dump(props: Map[String, String]) { ... }
```

**也可以在命令行中使用这些名称**：

```bash
scalac -Xelide-below INFO myprog.scala
```

> [!note] 缺省行为（必背）
> **如果不指定 `-Xelide-below` 标志，那些被注解的值低于 1000 的方法会被省略，剩下 `SEVERE` 的方法和断言，但会去掉所有警告。**

**`assert` 就是这么实现的**：**`Predef` 模块定义了一个可被忽略的 `assert` 方法**：

```scala
def dump(props: Map[String, String]) {
  assert(keys.length == values.length, "lengths don't match")
  ...
}
```

- **如果我们用不匹配的两个参数来调用该方法，则 `assert` 抛出 `AssertionError`。**
- **如果要禁用断言，可以用 `-Xelide-below 2001` 或 `-Xelide-below MAXIMUM`。**
- **注意在缺省情况下断言不会被禁用。**

> [!warning] 原文笔误
> ① 语料写"抛出 **`AssertError`**" —— 正确类名是 **`AssertionError`**（`java.lang.AssertionError`）。
> ② **`scalac -Xelide-below 800 myporg.scala`** —— 文件名 **`myporg`** 应为 **`myprog`**（15.6.3 末尾处写作 `myprog.scala`）。

##### 15.6.4 基本类型的特殊化

**动机**：**打包和解包基本类型的值是不高效的，但在泛型代码中很常见。**

```scala
def allDifferent[T](x: T, y: T, z: T) = x != y && x != z && y != z
```

- **如果你调用了 `allDifferent(3, 4, 5)`，在方法被调用之前，每个整数值都被包装成一个 `java.lang.Integer`。**
- 当然了，**可以给出一个重载的版本 `def allDifferent(x: Int, y: Int, z: Int) = ...` 以及其他七个方法，分别对应其他基本类型**——但手写太累。

**解决：让编译器自动生成这些方法，具体做法是给类型参数添加 `@specialized` 注解**：

```scala
def allDifferent[@specialized T](x: T, y: T, z: T) = ...
```

**可以将特殊化限定在所有可选类型的子集**：

```scala
def allDifferent[@specialized(Long, Double) T](x: T, y: T, z: T) = ...
```

> [!note] 9 种可选类型（必背）
> **在注解构造器中，可以用如下类型的任意子集：`Unit`、`Boolean`、`Byte`、`Short`、`Char`、`Int`、`Long`、`Float`、`Double`。**
> 这正好是 1.3 节讲的"7 种数值类型 + `Boolean` + `Unit`"共 9 个 **`AnyVal`** 子类。

> [!warning] 代价
> `@specialized` 会**生成指数级数量的变体**（每个类型参数的每种组合一份），**类文件体积膨胀**。
> 所以才要支持"限定子集"（上面只特化 `Long`、`Double` 两种）。**只对真正 Hot 的数值泛型代码用。**

---

### 第 16 章 XML 处理

> [!abstract] 本章主线
> Scala 是**唯一把 XML 做成字面量（first-class 语法）的主流 JVM 语言**——本章讲的就是这套内建支持的完整用法：
> **字面量（16.1）→ 节点类型（16.2）→ 属性（16.3）→ 内嵌 `{}` 表达式（16.4-16.5）→ 用 XML 字面量做模式匹配（16.8）→ 不可变拷贝式修改（16.9）→ `RewriteRule` 变换（16.10）→ 加载/保存（16.11）**。
> 核心心法：**XML 节点不可变，修改 = `copy` 出一份新的**。

> [!info] 编号说明
> 语料从 `16.5 在属性中使用表达式` 直接跳到 `16.8 模式匹配`，**没有 16.6、16.7**。如实标注原文缺口。

#### 16.1 XML 字面量

**Scala 对 XML 有内建支持。可以定义 XML 字面量，直接用 XML 代码即可**：

```scala
val doc = <html><head><title>Fred's Memories</title></head><body>...
// doc 就成为类型为 scala.xml.Elem 的值，表示一个 XML 元素
```

**XML 字面量也可以是一系列的节点**：

```scala
val items = <li>Fred</li><li>Wilma</li>
// 上述代码将产出 scala.xml.NodeSeq
```

> [!warning] 易错点：`<` 会被误认为 XML 字面量开头
> **编译器会错误地识别 XML 字面量**，例如：
>
> ```scala
> val (x, y) = (1, 2)
> x < y    // ok（`<` 后有空格）
> x <y     // 错误，未结束的 XML 字面量
> ```
>
> **解决方法：`<` 后添加一个空格。**
> 这是 Scala 2 独有的坑（**Scala 3 已移除 XML 字面量语法**）。

#### 16.2 XML 节点

**`Node` 类是所有 XML 节点类型的祖先。它的两个最主要的子类是 `Text` 和 `Elem`。**

**节点类型层次（语料 ASCII 图重排）**：

```
                    Seq[Node]
                        |
                    NodeSeq
        |---------------|------------|
    Document                        Node
                                    |-------|-----------|
                                  Elem              SpecialNode
                                                        |
                                |----------|---------------|------------|
                              Atom        EntityRef       ProcInstr      Comment
                                |
                        |-----|-----------|
                      Text    PCData     Unparsed
```

**`Elem` 类描述的是 XML 元素**：

```scala
val elem = <a href="http://...">The <em>Scala</em> language</a>
```

- **`label` 属性产出标签的名称**（本例是 `"a"`）
- **`child` 对应的后代是一个 `NodeSeq` 序列**

**要遍历节点序列，只需要简单使用 `for` 循环即可**：

```scala
for (n <- elem.child) 处理 n
```

**以编程方式构建节点序列 —— `NodeBuffer`**（它是 **`ArrayBuffer[Node]` 的子类**）：

```scala
val items = new NodeBuffer
items += <li>Fred</li>
items += <li>Wilma</li>
val nodes: NodeSeq = items
```

> [!warning] 关键注意
> **`NodeBuffer` 是一个 `Seq[Node]`，它可以被隐式转化为 `NodeSeq`。一旦完成转化，需要小心别再继续修改它——因为 XML 节点序列应该是不可变的。**

> [!warning] 原文笔误
> 语料图中 `ProcIntr` 应为 **`ProcInstr`**（Processing Instruction 的缩写）。

#### 16.3 元素属性

**要处理某个元素的属性键和值，可以用 `attributes` 属性。它将产出一个类型为 `MetaData` 的对象**——**该对象几乎就是但又不完全等同于从一个属性键到属性值的映射**。

**用 `()` 操作符访问给定键的值**：

```scala
val elem = <a href="http://scala.com"> The Scala </a>
val url = elem.attributes("href")
```

> [!warning] 易错点：属性值不是 `String`
> **这样的调用产出的是一个节点序列，而不是字符串，因为 XML 的属性可以包含实体引用**（如 `&amp;`）。

**转成字符串**：**如果肯定在属性中不存在未被解析的实体，则可以简单调用 `text` 方法**：

```scala
val url = elem.attributes("href").text
```

**缺失属性的处理**：

| 调用 | 属性不存在时 |
|---|---|
| `elem.attributes("href")` | **`()` 操作符将返回 `null`** |
| `elem.attributes.get("href")` | **返回 `Option[Seq[Node]]`** |

- **如果你不喜欢处理 `null`，可以用 `get` 方法，它返回的是一个 `Option[Seq[Node]]`。**
- **可惜 `MetaData` 类并没有 `getOrElse` 方法**，不过你可以**对 `get` 方法返回的 `Option` 应用 `getOrElse`**：

```scala
val url = elem.attributes.get("href").getOrElse(Text(""))
```

**遍历所有属性**：

```scala
for (attr <- elem.attributes)
  处理 attr.key 和 attr.value.text
```

也可以调用 **`asAttrMap`** 方法：

```scala
val image = <img alt="TODO" src="hamster.jpeg" />
val map = image.attributes.asAttrMap   // Map("alt" -> "TODO", "src" -> "hamster.jpeg")
```

> [!warning] 原文笔误
> 语料写 `attr.value.txt` —— 应为 **`attr.value.text`**（`text` 方法，与前文一致）。

#### 16.4 内嵌表达式

**可以在 XML 字面量中包含 Scala 代码块，动态计算元素内容**：

```scala
<ul><li>{item(0)}</li><li>{item(1)}</li></ul>
```

- **每段代码块都会被求值，其结果会被拼接到 XML 树中。**

**插入规则**：

> [!note] 核心考点
> - **如果代码块产出的是一个节点序列，序列中的节点会被直接添加到 XML。**
> - **所有其他值都会被放到一个 `Atom[T]` 中**，这是一个针对类型 `T` 的容器。**通过这种方式，可以在 XML 树中存放任何值。可以通过 `Atom` 节点的 `data` 属性取回这些值。**

**`Atom` vs `Text` 的陷阱（必考）**：

> [!warning] 易错点：内嵌的字符串不是 `Text` 节点
> **在很多情况下，并不关心从原子中获取条目。在 XML 文档保存时，每个原子都会通过对 `data` 属性调用 `toString` 方法转换成字符串。**
> **内嵌的字符串并不会被转化成 `Text` 节点，而是会被转成 `Atom[String]` 节点**（**`Text` 是 `Atom[String]` 的子类**）。
> **这对于保存文档没问题；如果打算以 `Text` 节点的模式对它做匹配，匹配会失败。**
> **这种情况应该插入 `Text` 而不是字符串**：
>
> ```scala
> <li>{Text("aaa")}</li>
> ```
>
> 即：`Atom[String]` 是父类，`Text` 是子类——**模式 `case Text(x)` 匹配不到 `Atom[String]`**。

**嵌套**：**不但可以在 XML 字面量中包含 Scala 代码，被内嵌的 Scala 代码还可以继续包含 XML 字面量**：

```scala
<ul>{for (i <- items) yield <li>{i}</li>}</ul>
```

> [!warning] 原文笔误
> ① 语料两处把"**字面量**"写作 **"字母量"**（16.4 第 1、4 点）。
> ② 示例写作 **`><li>{Text{"aaa"}}</li>`** —— ① 开头多了一个 **`>`**；② **`Text{"aaa"}` 用的是花括号**，正确应为 **`Text("aaa")`**（圆括号，构造调用）。

#### 16.5 在属性中使用表达式

**Scala 表达式可以计算属性值**：

```scala
<img src={makeURL(filename)} />
// src 的属性为 makeURL 函数返回的字符串
```

> [!warning] 加引号就变成字面字符串了
> **如果这样写 `<img src="{makeURL{filename}}" />`，则 `src` 属性为 `"{makeURL{filename}}"`**（即大括号被当成纯文本）。
> 关键区别：**属性值外面有没有双引号**。

**内嵌的代码块也可以产出一个节点序列**——如果想在属性中包含实体引用：

```scala
<a id={new Atom(1)} ... />
```

**返回 `null` 或 `None` 的属性不会被设置**：

```scala
<img alt={if (description == "TODO") null else description} ... />
// 如果 description 是字符串 "TODO" 或 null 的话，该元素就不会带 alt 属性
```

> [!warning] 原文笔误
> 语料写 **`{new Atom{1}}`**（花括号）与 **`{if {description == "TODO"} null else description}`**（`if` 条件用花括号）——
> 均应为**圆括号**：**`{new Atom(1)}`** 与 **`{if (description == "TODO") null else description}`**。

#### 16.8 模式匹配

**可以在模式匹配表达式中使用 XML 字面量**：

```scala
node match {
  case <img/> => ...
  ...
}
// 如果 node 是一个带有任何属性、没有后代的 img 元素，则第一个匹配会成功
```

**匹配后代**：

```scala
case <li>{_}</li> => ...      // 匹配单个后代
```

> [!warning] 只匹配"恰好一个"后代
> **如果 `li` 元素有多于一个的后代，比如 `<li>An<em>important</em>item</li>`，那么匹配就会失败。**
> **要匹配任意多的项，需要使用：**
>
> ```scala
> case <li>{_*}</li> => ...
> ```

**绑定变量**：**除了通配符，可以使用变量名，成功匹配到的内容会被绑定到该变量上**：

```scala
case <li>{child}</li> => child.text
```

**匹配文本节点**：**可以用如下这样的样例类匹配**：

```scala
case <li>{Text(item)}</li> => item
```

**把节点序列绑定到变量**（`@` 表示法，呼应 14.12）：

```scala
case <li>{children @ _*}</li> => for (c <- children) yield c
// children 是一个 Seq[Node] 而不是 NodeSeq
```

**四条限制（必背）**：

| # | 限制 |
|---|---|
| ① | **在 `case` 语句中，只能用一个节点。** 如下代码是非法的：`case <p>{_*}</p></br> => ...` |
| ② | **XML 模式不能有属性。** `case <img alt="TODO" /> => ...` **不合法** |
| ③ | **要匹配到属性，得用守卫**：`case n @ <img/> if (n.attributes("alt").text == "TODO") => ...` |
| ④ | （承接 16.4）**`Text(item)` 匹配 `Text` 节点，不匹配 `Atom[String]`** |

#### 16.9 修改元素和属性

> [!note] 核心前提
> **在 Scala 中，XML 节点和节点序列是不可变的。如果要编辑一个节点，必须创建一个拷贝，给出需要做的修改，然后拷贝被显式修改的部分。**

**① 拷贝 `Elem` 节点用 `copy` 方法。它有 5 个带名参数**：

| 参数 | 含义 |
|---|---|
| `label` | 标签名 |
| `attributes` | 属性 |
| `child` | 后代 |
| `prefix` | **用于命名空间的**前缀 |
| `scope` | 命名空间作用域 |

- **任何不指定的参数都会从原来的元素拷贝过来。**

```scala
val list = <ul><li>Fred</li><li>Wilma</li></ul>
val list2 = list.copy(label = "ol")
// 创建一个 list 的拷贝，将标签从 ul 修改为 ol
// 新旧两个列表的后代是共享的，没问题，因为节点序列不可变
```

**② 添加一个后代**：

```scala
list.copy(child = list.child ++ <li>Another item</li>)
```

**③ 添加或修改一个属性 —— 用 `%` 操作符**：

```scala
val image = <img src="hamster.jpg" />
val image2 = image % Attribute(null, "alt", "An image of hamster", Null)
```

`Attribute` 的参数含义：

| 位置 | 含义 |
|---|---|
| 第 1 个参数 | **命名空间**（本例 `null` 表示无） |
| 第 2 个 | 属性键 `"alt"` |
| 第 3 个 | 属性值 |
| 最后一个 | **额外的元数据列表** |

**添加多个属性 —— 拼接**：

```scala
val image3 = image % Attribute(null, "alt", "An image of hamster", Null,
                                      Attribute(null, "src", "frog.jpeg", Null))
```

> [!warning] 两个易错点
> 1. **`scala.xml.Null` 是一个空的属性列表，它并不是 `scala.Null` 类型**（同名不同物，注意 import）。
> 2. **用相同的键添加属性会替换掉已有的那一个** —— `image3` 元素**只有一个键为 `"src"` 的属性，它的值为 `"frog.jpg"`**（原始的 `"hamster.jpg"` 被覆盖了）。

#### 16.10 XML 变换

**需求**：**需要重写所有满足某个特定条件的后代。XML 类库提供了一个 `RuleTransformer` 类，该类可以将一个或多个 `RewriteRule` 实例应用到某个节点及其后代。**

**步骤 1：定义 `RewriteRule` 并重写 `transform` 方法**（想把某个文档中所有的 `ul` 节点都修改成 `ol`）：

```scala
val rule1 = new RewriteRule {
  override def transform(n: Node) = n match {
    case e @ <ul>{_*}</ul> => e.asInstanceOf[Elem].copy(label = "ol")
    case _ => n
  }
}
```

**步骤 2：对某个 XML 树进行变换**：

```scala
val transformed = new RuleTransformer(rule1).transform(root)
```

**可以在 `RuleTransformer` 的构造器中给出多个规则**：

```scala
val transformer = new RuleTransformer(rule1, rule2, rule3);
```

> [!note] 关键解析
> **`transform` 方法遍历给定节点的所有后代，应用所有规则，最后返回经过变换的树。**
> 注意 `case e @ <ul>{_*}</ul>` 中的 **`e @ ...`** —— 用 `@` 把整个匹配到的节点绑到 `e`，再 `.copy(label = "ol")`。
> 因为匹配到的是 `Node`，所以要 **`asInstanceOf[Elem]`** 才能调 `copy`。

#### 16.11 加载和保存

**① 从文件加载**：

```scala
import scala.xml.XML
val root = XML.loadFile("myfile.xml")
```

**也可以从 `java.io.InputStream` 或 `URL` 加载**：

```scala
val root2 = XML.load(new FileInputStream("myfile.xml"))
val root3 = XML.load(new URL("http://host/myfile.xml"))
```

- **文档是使用 Java 类库中标准的 SAX 解析器加载的。**

**② 保留注释/CDATA/空白的解析器**：**Scala 还提供另一个解析器，可以保留注释、CDATA 和空白**：

```scala
import scala.xml.parsing.ConstructingParser
import java.io.File

val parser = ConstructingParser.fromFile(new File("myfile.xml"), preserveWS = true)
val doc = parser.document
val root = doc.docElem   // 返回根节点
```

**③ 保存到文件**：

```scala
XML.save("myfile.xml", root)
```

**`save` 的三个可选参数**：

| 参数 | 说明 |
|---|---|
| **`enc`** | 指定**字符编码**（**默认 `"ISO"`**） |
| **`xmlDecl`** | 指定输出中最开始**是否要生成 XML 声明**（`<?xml ... ?>`），**缺省为 `false`** |
| **`doctype`** | 是样例类 **`scala.xml.dtd.DocType`** 的对象 |

**写入 XHTML 的例子**：

```scala
XML.save("my.xhtml", root, enc = "UTF-8", xmlDecl = true, doctype = DocType("html", ...))
```

**也可以保存到 `java.io.Writer`**：

```scala
XML.save(writer, root)
```

**④ 自结束标签与排版**：

```scala
// 默认：<img src="xx"></img>  （没有内容的元素不会被写成自结束标签）
// 想要 <img src="xx"/>，用：
val str = xml.Utility.toXML(node, minimizeTags = true)

// 排版更好：
val printer = new PrettyPrinter(width = 100, step = 4)
val str = printer.formatNodes(nodeSeq)
```

> [!warning] 原文笔误（16.11 三处）
> ① **`ConstrutingParser`** → 应为 **`ConstructingParser`**（漏了 `c`）。
> ② **`perserveWS`** → 应为 **`preserveWS`**（字母换位）。
> ③ URL 示例写作 **`http://hosr/myfile.xml`** —— **`hosr` 应为 `host`**。

---

### 第 17 章 类型参数

> [!abstract] 本章主线
> 全章围绕一个问题展开：**"给泛型加约束"到底有几种写法？**
> 四种界定逐一登场：**上界 `<:` / 下界 `>:`（17.3）** → **视图界定 `<%`（17.4）** → **上下文界定 `:`（17.5）** → **`Manifest` / `ClassTag`（17.6）**。
> 压轴是 **17.9 协变与逆变**：**`+T` 协变、`-T` 逆变**，以及那条硬规则 —— **"参数位置逆变，返回值位置协变"**。

> [!info] 编号说明
> 语料从 `17.7 多重界定` 直接跳到 `17.9 型变`，**没有 17.8**；末尾的「类型约束」（`=:=` / `<:<`）**没有编号**。如实标注原文缺口，编号照原文保留。

#### 17.1 泛型类

**Scala 用方括号定义类型参数**：

```scala
class Pair[T, S](val first: T, val second: S)
```

- 以上将定义一个**带有两个类型参数 `T` 和 `S` 的类**。在类的定义中，**可以用类型参数定义变量、方法参数、以及返回值的类型**。
- **带有一个或多个类型参数的类是泛型的。如果把类型参数替换成实际的类型，将得到一个普通的类**，比如 `Pair[Int, String]`。

**类型推断**：

```scala
val p  = new Pair(42, "String")        // Scala 会从构造参数推断出实际类型 → Pair[Int, String]
val p2 = new Pair[Any, Any](42, "String")   // 也可以自己指定类型
```

##### 17.1（附）Spark 中的 `ClassTag`

```scala
abstract class RDD[T: ClassTag] {
  ...
}
```

> [!note] 核心考点：`ClassTag` 是什么
> **`ClassTag` 是一个 trait，保存了被泛型擦除后的原始类型 `T`，提供给运行时的。**
>
> ```scala
> trait ClassTag[T] extends ...
> // ClassTag 存储运行时指定、在编译时无法确定的类型信息
>
> def mkArray[T: ClassTag](elems: T*) = Array[T](elems: _*)
> // 等价于
> def mkArray[T](elems: T*)(implicit m: ClassTag[T]) = Array[T](elems: _*)
>
> mkArray(42, 43).foreach(println)
> ```
>
> 用途：**让 `new Array[T](n)` 在运行时知道 `T` 到底是什么**，从而造出真正的 `int[]` 而不是 `Object[]`。

> [!warning] 原文笔误
> 语料把变长参数写成 **`elems: *T`**（`*` 在 `T` 前）—— 正确语法是 **`elems: T*`**（呼应 2.9）。
> 另：`ClassTag` 在 **Scala 2.10+** 取代了 17.6 讲的 `Manifest`。

#### 17.2 泛型函数

**函数和方法也可以带类型参数**（**需要把泛型参数放到方法名后**）：

```scala
def getMiddle[T](a: Array[T]) = a(a.length / 2)
```

- **Scala 会从调用该方法使用的实际参数推断出类型**：`getMiddle(Array("My", "Had"))`
- **如果必要也可以指定类型**：

```scala
val f = getMiddle[String] _   // 这是具体的函数，保存在 f 中
```

- **泛型方法可以直接使用泛型类中的类型。**

> [!note] 关键解析
> `getMiddle[String] _` 里的 `_` 是**把方法转成函数值**（呼应 12.1 / 18.8.1）。
> 为什么这里必须显式写 `[String]`？因为 `val f = ...` 没有期望类型，编译器无从推断 `T`。

#### 17.3 类型变量界定

**问题**：需要对类型变量进行限制。考虑这样一个 `Pair` 类型，它要求它的两个组件类型相同：

```scala
class Pair[T](val first: T, val second: T) {
  def smaller = if (first.compareTo(second) < 0) first else second   // 错误
}
```

- **因为并不知道 `first` 是否有 `compareTo` 方法。**

**① 上界 `<:`**：要解决这个问题，可以添加一个**上界 `T <: Comparable[T]`**：

```scala
class Pair[T <: Comparable[T]](val first: T, val second: T) {
  def smaller = if (first.compareTo(second) < 0) first else second
}
```

- **这意味着 `T` 必须是 `Comparable[T]` 的子类型。这样就可以实例化 `Pair[String]` 而不能实例化 `Pair[File]`。**

**② 下界 `>:`**：也可以为类型指定一个下界。假定想要定义一个方法，用另一个值替换对偶的第一个组件。**对偶是不可变的，因此需要返回一个新的对偶**：

```scala
class Pair[T](val first: T, val second: T) {
  def replaceFirst(newFirst: T) = new Pair[T](newFirst, second)
}
```

> [!note] 需求场景
> 假设有一个 `Pair[Student]`，**应该允许用一个 `Person` 替换第一个组件**。这样**做的结果将会是一个 `Pair[Person]`**。
> **替换进来的类型必须是原类型的超类型**，因为 **`Person` 可以干的事，`Student` 都可以**。

```scala
def replaceFirst[R >: T](newFirst: R) = new Pair[R](newFirst, second)
// 也可以写成
def replaceFirst[R >: T](newFirst: R) = new Pair(newFirst, second)
// 返回值被正确推断为 new Pair[R]
```

> [!note] 上下界的相对性（必背）
> **从 `T` 的角度看，`R` 是 `T` 的上界；从 `R` 的角度看，`T` 是 `R` 的下界。**
> 即：`R >: T` 这一个写法，同时表达了两件事。

> [!warning] 原文笔误
> ① 语料把下界写作 **`R :> T`**（冒号在前）—— 正确语法是 **`R >: T`**（17.3 共 2 处）。
> ② 参数名写作 **`new First`**（带空格），但方法体里用的是 **`newFirst`** —— 应为 **`newFirst`**。
> ③ 语料把"上界"写成 **"上届"**、把"下界"写成 **"下届"**（17.3 与 17.7 多处），正确术语是**上界/下界**。

#### 17.4 视图界定

**问题**：有了 `class Pair[T <: Comparable[T]]`，**如果使用 `new Pair(4, 2)`，编译器会抱怨 `Int` 不是 `Comparable[Int]` 的子类型。**

- **Scala 使用 `RichInt` 实现了 `Comparable[Int]`，同时还有一个从 `Int` 到 `RichInt` 的隐式转换**（呼应 1.3）。

**解决方法：使用"视图界定"（view bound）**：

```scala
class Pair[T <% Comparable[T]]
// <% 意味着 T 可以被隐式转换成 Comparable[T]
```

> [!note] 核心定义
> **视图界定 `T <% V` 要求必须存在一个从 `T` 到 `V` 的隐式转换。**

**`Ordered` vs `Comparable`**：**`Ordered[T]` 在 `Comparable[T]` 的基础上提供了比较符号**（`<`、`>`、`<=` 等）。

```scala
class Pair[T <% Ordered[T]](val first: T, val second: T) {
  def bigger = if (first > second) first else second   // > 该符号在 Ordered（trait）中定义
}
```

> [!warning] 原文表述矛盾（必须标注）
> 语料 17.4 第 2 点写着：**"上述定义要求必须存在一个类型为 `Ordering[T]` 的隐式值"**。
> **这是错的**——`Ordering[T]` 是 17.5 **上下文界定**用的；**视图界定 `<% Ordered[T]` 要求的是"（隐式）转换函数 `T => Ordered[T]`"**，不是 `Ordering[T]` 隐式值。
> 另外，紧跟着的"当声明一个使用隐式值的方法时，需要添加一个'隐式参数'"这句，讲的其实是 **17.5 上下文界定**的内容，**语料在这里把两节混在一起了**。如实标注。

> [!info] 版本提示
> **视图界定 `<%` 在 Scala 2.13 中已被废弃**，现代写法是**上下文界定 + 隐式转换**，或直接用一个隐式参数 `(implicit ev: T => Ordered[T])`。

#### 17.5 上下文界定

**`[T: Ordering]` 表示存在一个隐式的值，其类型为 `Ordering[T]`**（语料原话："存在一个隐式的值 `T` 也是 `Ordering` 类型的"）。

- **`Ordering` 是一个 trait，它实现 `Comparator[T]`**：`trait Ordering extends Comparator[T] ...`

```scala
class Pair_Ordering[T: Ordering](val first: T, val second: T) {
  def bigger(implicit ordered: Ordering[T]) = {
    if (ordered.compare(first, second) > 0) first else second
  }
}
```

**四种界定的对照表（本章核心，必背）**：

| 写法 | 名称 | 要求的证据 |
|---|---|---|
| `T <: Comparable[T]` | **上界** | `T` 是 `Comparable[T]` 的**子类型** |
| `R >: T` | **下界** | `R` 是 `T` 的**超类型** |
| `T <% Ordered[T]` | **视图界定** | 存在**隐式转换** `T => Ordered[T]` |
| `T: Ordering` | **上下文界定** | 存在**隐式值** `Ordering[T]` |

#### 17.6 Manifest 上下文界定

**问题**：**要实例化一个泛型 `Array[T]`，需要一个 `Manifest[T]` 对象。想让基本类型的数组正常工作，这是必须的。**

- **如果 `T` 是 `Int`，会希望虚拟机对应的是一个 `int[]` 数组。**
- **在 Scala 中，`Array` 只不过是类库提供的一个类，编译器不会对它做特殊处理。因此如果要编写一个泛型函数来构造泛型数组的话，需要传入 `Manifest` 对象帮忙。**

**由于它是构造器的隐式参数，可以用 `Manifest` 上下文界定**：

```scala
// 有一个 Manifest 类型的隐式值 T
def makePair[T: Manifest](first: T, second: T) = {
  val r = new Array[T](2)
  r(0) = first
  r(1) = second
  r
}
```

- **`Manifest` 存储 `T` 的实际类型，因此在运行时可以获取 `T` 的实际类型。**

**两种写法等价**：

```scala
def manif[T](x: List[T])(implicit m: Manifest[T]) = {
  ...
}
// 等价于
def manif[T: Manifest](x: List[T]) = {
  ...
}
// 调用时，会隐式传入 Manifest["String"] 类型的参数
manif(List("Spark", "Hadoop"))
```

**运行期发生了什么（重要）**：

> [!note] 核心考点
> **如果调用 `makePair(4, 9)`，编译器将定位到隐式的 `Manifest[Int]`，并实际上调用 `makePair(4, 9)(intManifest)`。**
> **该方法调用的就是 `new Array(2)[intManifest]`，返回基本类型数组 `int[2]`。**
> 即：**有了 `Manifest`，泛型代码才能在运行时重建被擦除的类型信息**（呼应 14.4 的类型擦除）。

> [!warning] 原文笔误（17.6 多处）
> ① `def makePair[T : Manifest](frist: T, second : T)` —— 参数名 **`frist`** 应为 **`first`**（函数体里用的就是 `first`）。
> ② 语料写 `def mainif[T](x: List[T])...`，调用处却写 **`manif(List("Spark", "Hadoop"))`** —— 同一个函数两个名字，应统一为 **`manif`**。
> ③ `makePair` 函数体**缺少 `=`**（`def makePair[T: Manifest](first: T, second: T) {`），按 2.10 它会变成**过程（返回 `Unit`）**，与"返回数组"的意图矛盾。
> ④ **`Manifest` 已在 Scala 2.10 被 `ClassTag` 取代**（见 17.1 附），并在 2.13 中废弃。

#### 17.7 多重界定

**① 同时有上界和下界**（写法为）：

```scala
T >: Lower <: Upper
```

**② 不能同时有多个上界和下界**，不过**可以要求一个类型实现多个特质**这种方式来实现由多个上界或下界：

```scala
T <: Comparable[T] with Serializable with Cloneable
```

**③ 定义多个视图界定**：

```scala
T <% Comparable[T] <% String
```

#### 17.9 型变（Variance）

**问题**：假设有一个函数对 `Pair[Person]` 做处理，`def makeFriends(p: Pair[Person])`。

> [!warning] 默认情况：不存在型变关系
> 如果 `Student` 是 `Person` 的子类，那么可以用 `Pair[Student]` 作为参数调用 `makeFriends` 吗？
> **缺省情况下这种调用是错误的——尽管 `Student` 是 `Person` 的子类，但 `Pair[Person]` 和 `Pair[Student]` 之间没有任何关系。**
> （这就是 Java 泛型的"不变 invariant"行为，**Java 中没有协变**。）

##### 17.9.1 协变 `+T`

**如果想要这么做，必须在定义 `Pair` 时标明这一点**：

```scala
class Pair[+T] ...
```

- **`+` 意味着该类型是与 `T` 协变的，它与 `T` 按同样的方向型变。**
- **由于 `Student` 是 `Person` 的子类型，`Pair[Student]` 也就是 `Pair[Person]` 的子类型了。这个叫做协变。**
- **如果继承 `Pair[+T]` 类型，则具体子类也必须是协变的。**

```scala
class S[+T] extends Pair[T]
```

> [!warning] 原文笔误
> 语料写 **`class S[+T] extends Pair[+T]`** —— **`extends` 后面的类型参数不带 `+`**（型变标注只在**定义**时写）。正确为 **`class S[+T] extends Pair[T]`**。

##### 17.9.2 逆变 `-T`

**也可以有另一个方向的型变**。有泛型 `Friend[T]`，希望与类型 `T` 的人成为朋友：

```scala
trait Friend[-T] {
  def befriend(someone: T)
}
```

现在假定有一个函数：

```scala
def makeFriendWith(s: Student, f: Friend[Student]) { f.befriend(s) }

class Person extends Friend[Person]
class Student extends Person

val susan = new Student
val fred  = new Person
makeFriendWith(susan, fred)   // 可以吗？
```

> [!note] 核心考点
> **类型的变化方向和子类型方向是相反的：`Student` 是 `Person` 的子类型，但 `Friend[Student]` 是 `Friend[Person]` 的超类型。**
> **这种情况需要将参数声明为逆变的**：
>
> ```scala
> trait Friend[-T] {
>   def befriend(someone: T)
> }
> ```
>
> 直觉解释：**一个"能跟任何人做朋友的人"（`Friend[Person]`），当然也能跟学生做朋友**——所以它能被当作 `Friend[Student]` 使用。

##### 17.9.3 函数的位置规则（本章最难也是最重要的一条）

> [!note] 核心结论
> **函数在参数上是逆变的，在返回值上是协变的。**

```scala
// 这种声明会出错，因为 var 参数在该位置需要是逆变的
class P[+T](var first: T, var second: T)

// 修改为
class P[+T](val first: T, val second: T)
```

> [!warning] 为什么 `var` 不行、`val` 就行
> - **`var first: T` 会生成一个 setter `first_=(x: T)`** —— **`T` 出现在了参数（输入）位置**，而协变类要求输入位置是逆变的 → **矛盾，编译失败**。
> - **`val first: T` 只有 getter `first: T`** —— **`T` 只出现在返回值（输出）位置** → **协变合法**。
>
> 一句话记忆：**有进（参数/setter/var）就不能协变；只有出（返回值/val）才能协变。**

**型变速查表**：

| 标注 | 名称 | 关系 | 典型位置 |
|---|---|---|---|
| `T`（无标注） | **不变** | 无子类型关系 | Java 泛型默认 |
| **`+T`** | **协变** | `S <: T` ⟹ `C[S] <: C[T]` | **返回值、不可变容器**（`List[+A]`） |
| **`-T`** | **逆变** | `S <: T` ⟹ `C[T] <: C[S]` | **参数、消费者**（`Function1[-T, +R]`） |

#### 类型约束（语料未编号）

| 约束 | 含义 |
|---|---|
| **`A =:= B`** | **表示 `A` 类型等同于 `B` 类型** |
| **`A <:< B`** | **表示 `A` 类型是 `B` 类型的子类型**（**比 `<:` 更严格的限定，在编译器就限制**） |

> [!note] 关键解析
> `=:=` 与 `<:<` 是 **`Predef` 里的类**（不是关键字），作为**隐式参数**传入，用来**在方法内部"证明"两个类型的关系**。
> 典型用途：类型级编程中"**只有满足某条件才允许调用本方法**"。它们与 17.3 的 `<:` 的区别：`<:` 是**声明处约束**（编译期检查），`<:<` 是**一个可传递的证据对象**（能在方法体内使用）。

---

### 第 18 章 高级类型

> [!abstract] 本章主线
> 第 18 章是 Scala 类型系统的"深水区"，八种高级类型工具依次登场：
> **单例类型（18.1）→ 类型投影（18.2）→ 路径（18.3）→ 类型别名（18.4）→ 结构类型（18.5）→ 复合类型（18.6）→ 中置类型（18.7）→ 存在类型（18.8）**，
> 然后是两个重量级应用：**自身类型 + 依赖注入（18.10-18.11，Cake Pattern）**，最后以**抽象类型 vs 类型参数（18.12）**收尾。
> 全章最实用的一条：**`this.type` 让链式调用在继承体系中不"掉类型"**。

> [!info] 编号说明
> 语料在 `18.8 存在类型` 之后是 `18.8.1 方法和函数的区别`，再跳到 `18.10 自身类型`，**没有 18.9**。如实标注原文缺口。
> 另：**`18.8.1 方法和函数的区别` 的内容与第 2 章语料中的同一节完全重复**（已在第 2 章完整展开），此处不再重复正文，仅做交叉引用。

#### 18.1 单例类型

**给定任何引用 `v`，可以得到类型 `v.type`。它有两个可能的值：`v` 和 `null`。**

**① 返回 `this` 的方法——通过这种方式可以把方法调用串接起来（链式调用）**：

```scala
class Document {
  def setTitle(title: String)  = { ...; this }
  def setAuthor(author: String) = { ...; this }
}
article.setTitle("xxx").setAuthor("xxx")
```

**如果还有子类**：

```scala
class Book extends Document {
  def addChapter(chapter: String) = { ...; this }
}
val book = new Book()
book.setTitle("Scala for the Impatient").addChapter(chapter1)   // 错误
```

> [!warning] 为什么会错？（本章第一条必考）
> **① 因为 `setTitle` 返回的是 `this`，Scala 将返回类型推断为 `Document`，但 `Document` 没有 `addChapter` 方法。**
> **② 解决方法：声明 `setTitle` 的返回类型是 `this.type`：**
>
> ```scala
> def setTitle(title: String): this.type = { ...; this }
> ```
>
> **这样 `book.setTitle` 返回的是 `book.type`，由于 `book` 有一个 `addChapter` 方法，则成功。**

> [!note] 关键解析
> **`this.type` 是"当前这个对象专属的类型"，而不是"当前类的类型"。**
> 所以 `book.setTitle(...)` 的静态类型是 **`book.type`**（只可能是 `book` 或 `null`），编译器就知道它上面有 `addChapter`。
> 对比：推断成 `Document` 就丢掉了子类信息——**这就是链式调用在继承体系中"掉类型"的经典 bug**。

**② 给函数传入单例类型**（注意：**是类型而不是单例对象**）：

```scala
object Title   // 单例对象

def set(obj: Title.type): this.type = { useNextArgAs = obj; this }
def to(arg: String) = if (useNextArgAs == Title) title = arg; else ...
```

> [!warning] 不能用 `def set(obj: Title)`
> **注意 `Title.type` 参数，不能用 `def set(obj: Title) ...` // 错误**
> **因为 `Title` 指单例对象，而不是类型。**
> 即：**`Title` 是值（那个对象），`Title.type` 才是类型**（且只有一个实例 `Title`）。

**③ 链式调用的完整示例**：

```scala
class Animal { def breathe: this.type = this }
class Cat extends Animal { def eat = this }
object Singleton_Types {
  val cat = new Cat
  cat.breathe.eat   // 编译错误：eat 不是 Animal 的成员
}
```

**修改后代码**：

```scala
class Animal { def breathe: this.type = this }
class Cat extends Animal { def eat: this.type = this }
object Singleton_Types {
  val cat = new Cat
  cat.breathe.eat   // ✅
}
```

> [!warning] 原文笔误（18.1 多处）
> ① `artic.setTitle(...)` —— 变量名应为 **`article`**。
> ② `def setTitle(title: String): this.type = {...; this.type}` —— **返回值应写 `this`（对象）而不是 `this.type`（类型）**。
> ③ 示例中 `cat.breath.eat` —— 方法名是 **`breathe`**，不是 `breath`（3 处）。
> ④ `def eat = this` 在修改后版本中应补 **`this.type`** 返回类型标注（否则会退回推断成 `Cat`，碰巧也能过，但与说明不符）。

#### 18.2 类型投影

**嵌套类从属于包含它的外部对象**（呼应 5.8）：

```scala
import scala.collection.mutable.ArrayBuffer
class Network {
  class Member(val name: String) {
    val contacts = new ArrayBuffer[Member]
  }

  private val members = new ArrayBuffer[Member]

  def join(name: String) = {
    val m = new Member(name)
    members += m
    m
  }
}
```

**考虑有如下两个网络**：

```scala
val chatter = new Network
val myFace  = new Network
```

> [!note] 核心考点（与 5.8 相同，此处是类型视角的复述）
> **在 Scala 中，每个实例都有自己的 `Member` 类**，就和它们有自己的 `Member` 字段一样。就是说，**`chatter.Member` 和 `myFace.Member` 是不同的两个类**。
> **Java 中内部类从属于类，Scala 中内部类从属于对象。**

```scala
val fred  = chatter.join("Fred")
val wilma = chatter.join("Wilma")
fred.contacts += wilma            // ✅

val barney = myFace.join("Barney")   // 类型为 myFace.Member
fred.contacts += barney              // ❌ 不能将 myFace.Member 添加到 chatter.Member 元素缓冲中
```

**两种修改方式**：

| # | 方式 | 说明 |
|---|---|---|
| ① | **把 `Member` 类型直接挪到 `Network` 之外** | **最佳实践是挪到 `Network` 的伴生对象中**（这样只有一个 `Member` 类型，且命名空间整洁） |
| ② | **用类型投影 `Network#Member`** | **表示"任何 `Network` 的 `Member`"** |

```scala
class Network {
  class Member(val name: String) {
    val contacts = new ArrayBuffer[Network#Member]
  }
  ...
}
```

> [!warning] 原文笔误
> 语料 `join` 方法里再次写作 **`member += m`**，应为 **`members += m`**（同 5.8 的错误）。

#### 18.3 路径

**如下类型**：

```
com.horstman.impatient.chatter.Member
```

**或者，将 `Member` 嵌套在伴生对象当中的话**：

```
com.horstman.impatient.Network.Member
```

**这样的表达式称之为路径。**

**两条限制（必背）**：

| # | 限制 | 原因 |
|---|---|---|
| ① | **路径组成部分不能是类** | **嵌套的内部类并不是单个类型，而是每个实例都留出各自独立的一套类型**，因此组成部分不是类 |
| ② | **类型也不能是 `var`** | **因为可能将不同的值赋给 `chatter`，编译器无法对类型 `chatter.Member` 做出明确解读** |

```scala
var chatter = new Network
val fred = new chatter.Member   // 错误，chatter 不稳定（unstable）
```

> [!note] 记忆锚点
> **路径必须"稳定"（stable）**：只能是 **`val`** 或 **`object`**。
> `var` 会让路径在运行时指向不同对象，类型就会变——**编译器拒绝为它建立类型**。

#### 18.4 类型别名

**对于复杂类型，可以用 `type` 创建一个简单的别名**：

```scala
class Book {
  import scala.collection.mutable._
  type Index = HashMap[String, (Int, Int)]
  ...
}
```

- **这样就可以使用 `Book.Index` 而不是更笨重的类型 `scala.collection.mutable.HashMap[String, (Int, Int)]`。**

> [!warning] 位置限制
> **类型别名必须嵌套在类或对象中，它不能出现在 Scala 文件的顶层。**
> **不过在 REPL 中可以在顶层声明 `type`，因为 REPL 中的所有内容都隐式包含在一个顶层对象中。**
> （注：**Scala 3 已允许顶层 `type`**；语料描述的是 Scala 2 的限制。另见 6.6：枚举那里用的 `type TrafficLightColor = Value` 正是包对象里的类型别名。）

#### 18.5 结构类型

**所谓"结构类型"指的是一组关于抽象方法、字段和类型的规格说明，这些抽象方法、字段和类型是满足该规格的类型必须具备的。**

```scala
def appendLines(target: { def append(str: String): Any }, lines: Iterable[String]) {
  for (l <- lines) { target.append(l); target.append("\n") }
}
```

- **可以对任何具备 `append` 方法的类的实例调用 `appendLines` 方法。**
- **在幕后，Scala 使用反射调用 `target.append(...)`。**

**价值与代价**：

| 维度 | 说明 |
|---|---|
| ✅ 价值 | **结构类型可以安全方便地做反射调用。这比定义一个 `Appendable` 特质更灵活，因为可能并不总是能够将该特质添加到使用的类上** |
| ❌ 代价 | **反射开销过大。应该只在需要抓住那些无法共享一个特质的类的共通行为的时候才使用结构类型** |

> [!note] 这就是"鸭子类型"
> "如果它叫起来像鸭子（有 `append` 方法），那我就当它是鸭子"。
> 呼应 8.7 的匿名子类 `Person{def greeting: String}`——那也是结构类型。

> [!warning] 原文笔误
> 语料 18.6 中的结构类型写作 **`{def append{str: String}: Any}`** —— 应为 **`{def append(str: String): Any}`**（参数列表用圆括号）。

#### 18.6 复合类型

**复合类型的定义形式如下**：

```scala
T1 with T2 with T3 ...
```

- **其中 `T1`、`T2`、`T3` 等是类型。要想成为该复合类型的实例，某个值必须满足每一个类型的要求才行。**
- **因此，这样的类型也被称作交集类型（intersection type）。**

**可以用复合类型来操作那些必须提供多个特质的值**：

```scala
val image = new ArrayBuffer[java.awt.Shape with java.io.Serializable]
// 可以用 for (s <- image) g.draw(s) 绘制这个 image 对象，也可以序列化这个 image 对象
```

**只能向 `ArrayBuffer` 中添加既是形状又是可被序列化的对象**：

```scala
val rect = new Rectangle(5, 10, 20, 30)
image += rect
```

**可以把结构类型声明添加到简单类型或复合类型**：

```scala
Shape with Serializable { def contains(p: Point): Boolean }
// 该类型的实例必须既是 Shape 的子类型也是 Serializable 的子类型，并且必须有一个带 Point 参数的 contains 方法
```

**两种简写（必背）**：

> [!note] 核心考点
> **从技术上讲，如下结构类型 `{def append(str: String): Any}` 是 `AnyRef {def append(str: String): Any}` 的简写。**
> **复合类型 `Shape with Serializable` 是 `Shape with Serializable {}` 的简写。**
> 即：**任何类型声明都可以看成"复合类型 + 空的结构规格"**，起点默认是 `AnyRef`。

> [!warning] 原文笔误
> 语料把"**序列化**"写成 **"序列号"**（18.6 第 2 点）。

#### 18.7 中置类型

**中置类型是一个带有两个类型参数的类型，以"中置"语法表示，类型名称写在两个类型参数之间**：

```scala
String Map Int      // 而不是 Map[String, Int]
```

**优先级与结合性**：

> [!note] 核心考点
> **所有中置类型操作符都拥有相同的优先级，它们是左结合的，除非它们的名称以 `:` 结尾。**
>
> ```scala
> String * Int * Int   // 代表 ((String, Int), Int)
> ```
>
> **该类型与 `(String, Int, Int)` 相似但不同，后者不能在 Scala 中用中置表示法写出。**
> （呼应 11.6 的"以 `:` 结尾 → 右结合"规则——**类型层面同样适用**。）

#### 18.8 存在类型

**存在类型被加入 Scala 是为了与 Java 的类型通配符兼容。存在类型的定义方式是在类型表达式之后加入 `forSome {...}`，花括号中包含了 `type` 和 `val` 的声明**：

```scala
Array[T] forSome { type T <: JComponent }
```

**Scala 的通配符是存在类型的"语法糖"**：

| 通配符写法 | 等价的存在类型 |
|---|---|
| **`Array[_]`** | **`Array[T] forSome { type T }`** |
| **`Map[_, _]`** | **`Map[T, U] forSome { type T; type U }`** |

**`forSome` 可以表达通配符表达不了的关系**：

```scala
Map[T, U] forSome { type T; type U <: T }
```

> [!note] 关键解析
> 上面这个例子**要求 `U` 是 `T` 的子类型**——这是 Java 通配符 `Map<?, ?>` **完全无法表达**的。
> 这就是"存在类型比通配符更强"的证明。

**也可以在 `forSome` 中声明 `val`**，因为 `val` 有自己的嵌套类型：

```scala
n.Member forSome { val n: Network }
// 上面可以使用 Network#Member 代替
```

> [!note] 记忆锚点
> **`forSome { val n: Network }` ≈ `Network#Member`（类型投影）**——本章把 18.2 与 18.8 串起来了。

#### 18.8.1 方法和函数的区别

> [!info] 与第 2 章重复
> 语料在本章重复出现了 `18.8.1 方法和函数的区别`，**内容与第 2 章语料中的该节逐字相同**（`def m(x: Int)` / `val f = (x: Int) => 2*x` / ETA expansion / `val f4 = m4 _` 等）。
> **完整笔记见本文件「第 2 章 → 18.8.1 方法和函数的区别」，此处不重复。**
> 一句话回顾：**方法不能作为最终表达式，函数可以；期望函数的地方给方法会自动 ETA expansion；`m _` 强制方法转函数。**

#### 18.10 自身类型

**使用自身类型的声明定义特质**：

```scala
trait Logged {
  def log(msg: String)
}

trait LoggedException extends Logged {
  this: Exception =>
    def log() { log(getMessage()) }
    // 可以调用 getMessage，因为 this 是一个 Exception
}
```

- **`LoggedException` 特质只能被混入扩展自 `Exception` 的类。**
- **如果尝试将该特质混入不符合自身类型要求的类，报错**：

```scala
val f = new JFrame with LoggedException
```

**如果想要提出多个类型要求，可以用复合类型**：

```scala
this: T with U with ... =>
```

> [!note] 呼应 10.13
> 语法 **`this: 类型 =>`** 在 10.13 已介绍；本节补充的是**多个约束用 `with` 组合**（`this: T with U =>`），这正是 18.6 讲的**复合类型**。

#### 18.11 依赖注入

**可以通过特质和自身类型达到一个简单的依赖注入。**

**① 第一版：直接混入（不太合理）**

```scala
// 日志功能
trait Logger { def log(msg: String) }
// 对该特质有两个实现：ConsoleLogger 和 FileLogger

// 用户认证特质有一个对日志功能的依赖，用于记录认证失败：
trait Auth {
  this: Logger =>
    def login(id: String, password: String): Boolean
}

// 应用逻辑有赖于上述两个特质：
trait App {
  this: Logger with Auth =>
}

// 之后就可以这样来组装应用：
object MyApp extends App with FileLogger("test.log") with MockAuth("user.txt")
```

> [!warning] 为什么这样设计不符合逻辑
> **因为一个应用程序并非是认证器和文件日志器的合体。它拥有这些组件。**
> **更好的方式是使用实例变量表示组件。**

**② 第二版：Cake Pattern（组件特质 + 自身类型）**

> [!note] 核心模式（四条，必背）
> **对每个服务都提供一个组件特质，该特质包含：**
>
> | # | 内容 |
> |---|---|
> | ① | **任何所依赖的组件，以自身类型表述** |
> | ② | **描述服务接口的特质** |
> | ③ | **一个抽象 `val`，该 `val` 将被初始化成服务的一个实例** |
> | ④ | **可以有选择性地包含服务接口的实现** |

```scala
trait LoggerComponent {
  trait Logger { ... }
  val logger: Logger
  class FileLogger(file: String) extends Logger { ... }
  ...
}

trait AuthComponent {
  this: LoggerComponent =>   // 可以访问日志器
  trait Auth { ... }
  val auth: Auth
  class MockAuth(file: String) extends Auth { ... }
  ...
}
```

- **由于使用自身类型，上述代码表明认证组件依赖于日志器组件。**
- **这样一来，组件配置就可以在一个集中的地方完成**：

```scala
object AppComponents extends LoggerComponent with AuthComponent {
  val logger = new FileLogger("test.log")
  val auth   = new MockAuth("user.txt")
}
```

**③ 为什么比 XML 配置好**：

> [!note] 核心结论
> **上述两种方式都比在 XML 文件中组装组件要好，因为编译器可以校验模块间的依赖是被满足的。**
> （对比 Spring 的 XML：**依赖缺失只有运行时才知道**；Cake Pattern：**编译期就报错**。）

> [!warning] 原文笔误
> ① **`object AppCompoennts`** —— 应为 **`AppComponents`**（少一个 `n`、多一个 `o`）。
> ② **`class MockAuth(file: String) extend Auth`** —— 关键字应为 **`extends`**。
> ③ 18.11 第 1 点示例 `with FileLogger("test.log")` —— **trait 不能有构造器参数**（见 10.11），此处只是示意伪代码，实际需改用抽象 `val`（即第二版的做法）。如实标注。

#### 18.12 抽象类型

**类或特质可以定义一个在子类中具体化的抽象类型**：

```scala
trait Reader {
  type Contents
  def read(fileName: String): Contents
}
// 类型 Contents 是抽象的，具体的子类需要指定这个类型：

class StringReader extends Reader {
  type Contents = String
  def read(fileName: String) = Source.fromFile(fileName, "UTF-8").mkString
}
```

**同样的效果也可以通过类型参数实现**：

```scala
trait Reader[C] {
  def read(fileName: String): C
}
class StringReader extends Reader[String] {
  def read(fileName: String) = Source.fromFile(fileName, "UTF-8").mkString
}
```

**哪种方式更好**：

| # | 判断准则 |
|---|---|
| ① | **如果类型是在类被实例化时给出，则使用类型参数**（比如构造 `HashMap[String, Int]`） |
| ② | **如果类型是在子类中给出，则使用抽象类型** |

**抽象类型的优势：避免一长串类型参数**：

```scala
trait Reader {
  type In
  type Contents
  def read(in: In): Contents
}

class ImageReader extends Reader {
  type In = File
  type Contents = BufferedImage
  def read(file: In) = ImageIO.read(file)
}
```

- **用类型参数的话，`ImageReader` 需要扩展自 `Reader[File, BufferedImage]`。**
- **在构建子类时使用类型参数也没什么不好；当有多个类型依赖时，抽象类型使用起来更方便。**

**抽象类型也可以有类型界定，就和类型参数一样**：

```scala
trait Listener {
  type Event <: java.util.EventObject
  ...
}
// 子类必须给出一个兼容类型
```

> [!warning] 原文笔误
> 语料写 **`def read(in: In): Cotents`** —— 应为 **`Contents`**（漏了 `n`）。

**抽象类型 vs 类型参数（速查）**：

| 维度 | 抽象类型 `type T` | 类型参数 `class C[T]` |
|---|---|---|
| 指定时机 | **子类中** | **实例化时** |
| 写法 | `class X extends Reader { type Contents = String }` | `class X extends Reader[String]` |
| 多类型依赖 | **清爽**（多个 `type` 成员） | **冗长**（一长串参数） |
| 客户端是否要关心 | 否（被封装在类内部） | 是（要写出来） |

---

### 第 19 章 解析

> [!abstract] 本章主线
> 最短的一章（1668 字符），只讲两件事：**文法（grammar）是什么**（19.1）与 **Scala 的解析器组合子怎么用**（19.2）。
> 核心思想：**把 BNF 文法里的 `|`、`?`、`*` 直接翻译成 Scala 的 `|`、`opt`、`rep`，再配上 `~` 串联——文法即代码。**

> [!warning] 语料严重不全
> 语料只有 `19.1 文法`、`19.2 组合解析器操作`，**`19.3 解析器结果变换` 的正文完全缺失**（只有标题，无内容），且整章在第 53 行后全部为空白。
> 如实标注：**19.3 及之后内容原文缺失，不做编造。**（全书"把 `Parser[Any]` 变成有用的 `Parser[Int]`"的 `^^` / `~>` / `<~` 运算符就在这一节。）

#### 19.1 文法

**文法指的是一组用于产出所有遵循某个特定结构的字符串的规则。** 可以说某个算术表达式由以下规则给出：

| # | 规则 |
|---|---|
| ① | **每个整数都是一个算术表达式** |
| ② | **`+`、`-`、`*` 是操作符** |
| ③ | **如果 `left` 和 `right` 是算术表达式，而 `op` 是操作符，则 `left op right` 也算是算术表达式** |
| ④ | **如果 `expr` 是算术表达式，则 `(expr)` 也算是算术表达式** |

- 根据这些规则：**`3+)` 或 `3^4` 或 `3+x` 都不是算术表达式。**

**BNF 表示法**：文法通常是以一种以 BNF 表示法编写的：

```
op   ::= "+" | "-" | "*"
expr ::= number | expr op expr | "(" expr ")"

digit  ::= "0" | "1" | ...
number ::= digit | digit number
```

**词法分析**：**在实际操作中，更高效的做法是在解析开始之前就收集好数字，这个单独的步骤叫做词法分析。**

- **词法分析器会丢掉空白和注释并形成词法单元**（标识符、数字或符号）。
- 本例中的**词法单元为 `number` 和符号 `+`、`-`、`*`、`(`、`)`**。

**终结符号 vs 非终结符号（必背）**：

> [!note] 核心考点
> **注意 `op` 和 `expr` 不是词法单元，它们是结构化元素，目的是产出正确的词法单元序列。这样的符号被称为非终结符号。**
> **其中有个非终结符号位于层级的顶端，就是 `expr`。这个非终结符号也被称为起始符号。**
> **要产出正确格式的字符串，应该从起始符号开始，持续应用文法规则，直到所有的非终结符号都被替换掉，只剩下词法单元。**

**推导示例**（表明 `3+4` 是一个合法的表达式）：

```
expr → expr op expr → number op expr → number "+" expr → number "+" number
```

**重复与可选的两种写法**：**一个逗号分隔数字列表可以用以下文法描述**：

```
numberList ::= number ("," numberList)?      // 递归写法
// 或
numberList ::= number ("," number)*          // 重复写法
```

> [!note] 这两条会直接对应 19.2 的 `opt` 与 `rep`
> - `?`（可选）→ **`opt`**
> - `*`（重复）→ **`rep`**
> - `|`（选择）→ **`|`**
> - 串联 → **`~`**

#### 19.2 组合解析器操作

**为了使用 Scala 解析库，需要使用一个扩展自 `Parsers` 特质的类，并定义那些由基本操作组合起来的解析操作。**

**五个基本操作（必背）**：

| # | 基本操作 |
|---|---|
| ① | **匹配一个词法单元** |
| ② | **在两个操作之间做选择（`|`）** |
| ③ | **依次执行两个操作（`~`）** |
| ④ | **重复一个操作（`rep`）** |
| ⑤ | **可选择执行一个操作（`opt`）** |

**完整示例：识别算术表达式的解析器**

> [!note] 关键解析
> 它扩展自 **`RegexParsers`**，这是 **`Parsers` 的一个子特质**，**可以用正则表达式来匹配词法单元**。
> **用正则 `"[0-9]+".r` 来表达 `number`**（呼应 9.10 的 `.r`）。

```scala
class ExprParsers extends RegexParsers {
  val number = "[0-9]+".r

  def expr: Parser[Any]   = term ~ opt(("+" | "-") ~ expr)
  def term: Parser[Any]   = factor ~ rep("*" ~ factor)
  def factor: Parser[Any] = number | "(" ~ expr ~ ")"
}
```

- **用 `~` 操作符组合各个部分，并使用 `opt` 和 `rep` 取代 `?` 和 `*`。**

**运行解析器**——可以调用继承的 **`parse`** 方法：

```scala
val parser = new ExprParsers
val result = parser.parseAll(parser.expr, "3-4*5")
if (result.successful) println(result.get)
```

- **`parseAll` 方法接受两个参数：要调用的解析方法和要解析的字符串。**

**输出**：

```
((3~List())) ~Some((-~((4~List((*~5)))~None)))
```

**文法 → 代码的逐行对照（本章核心，必背）**：

| 文法符号 | Scala 解析器组合子 | 例子 |
|---|---|---|
| 串联（空格） | **`~`** | `term ~ opt(...)` |
| 选择 `\|` | **`\|`** | `"+" \| "-"` |
| 可选 `?` | **`opt`** | `opt(("+"\|"-") ~ expr)` |
| 重复 `*` | **`rep`** | `rep("*" ~ factor)` |
| 终结符 | **字符串字面量** 或 **正则 `.r`** | `"("`、`"[0-9]+".r` |

> [!warning] 核心缺陷：`Parser[Any]` 不实用
> **每个函数的返回类型都是 `Parser[Any]`，这个类型并不十分有用。**
> 上面的输出 `(3~List()) ~ Some(...)` 是一堆 `~` 串起来的嵌套结构，**不是你想要的计算结果**（比如 `-17`）。
> **解决办法就在缺失的 19.3「解析器结果变换」里**：用 **`^^`**（映射结果）、**`~>` / `<~`**（只保留一侧）把 `Parser[Any]` 变成 `Parser[Int]`。
> **语料在此截止，如实标注原文缺失。**（补充提示：`^^` 的语义与第 12 章的 `map` 一致——**解析器是"函数式"的，可以被映射**。）

> [!info] 版本提示
> `scala.util.parsing.combinator` 在 **Scala 2.13 之后被移出标准库**，成为独立模块 `scala-parser-combinators`。
> 现代 Scala 项目做解析多用 **fastparse** 或直接用 **`Regex`**（第 9 章）+ 手写递归下降。

---

### 第 20 章 Actor

> [!abstract] 本章主线（全书第二长的一章，14599 字符）
> **Actor 模型 = 用消息传递代替锁和共享状态**。
> 前半（20.1-20.7）是标准库 `scala.actors` 的用法：**创建/启动 → 发送 `!` → 接收 `receive` → 回复 `sender` → 消息通道 → 同步 `!?` / Future `!!` → `react` 共享线程**。
> 后半（20.8-20.10）是工程实践：**生命周期、链接与监管、8 条设计原则**，最后附 **Akka 的 WordCount 完整案例**。
> 三条最重要的结论：**① 邮箱串行化，所以 actor 内部不用加锁；② 不要用 `!?`（容易死锁）；③ `react` 通过"不返回 + 抛异常清栈"实现线程复用。**

> [!info] 版本提示（语料未提，务必知道）
> **`scala.actors` 在 Scala 2.11 后被 Akka 取代，Scala 2.13 中已从标准库移除。**
> 本章的 `Actor` 特质、`!`、`!!`、`!?`、`receive`、`react`、`Channel`、`link`、`exit` **都是旧版 API**；
> Akka 中的对应物是 `ActorRef` + `tell`/`ask` + `receive`/`become`。**概念仍完全适用，API 名要换。**

#### 20.1 创建和启动 Actor

**Actor 提供了并发程序中与传统的基于锁的结构不同的另一种选择。通过尽可能避免锁和共享状态，actor 更容易设计出正确、没有死锁或争用状态的程序。Scala 类库提供一个 actor 的简单实现，更高级的实现是 Akka。**

**① actor 是扩展自 `Actor` 特质的类。该特质有一个抽象方法 `act`。可以重写这个方法来指定该 actor 的行为。通常，`act` 方法带有一个消息循环**：

```scala
import scala.actors.Actor

class HiActor extends Actor {
  def act() {
    while (true) {
      receive {
        case "Hi" => println("Hello")
      }
    }
  }
}
```

- **`act` 方法与 Java 的 `Runnable` 接口的 `run` 方法类似。不同 actor 的 `act` 方法也是并行运行的。**

**② 要启动一个 actor，需要构造一个实例，并调用 `start` 方法**：

```scala
val actor1 = new HiActor
actor1.start
```

**③ 有时需要临时创建 actor 而不是定义一个类。`Actor` 伴生对象带有一个 `actor` 方法来创建和启动 actor**：

```scala
import scala.actors.Actor._

val actor2 = actor {
  while (true) {
    receive {
      case "Hi" => println("Hello")
    }
  }
}
```

- **一个匿名的 actor 需要向另一个 actor 发送指向自己的引用，这个引用可以通过 `self` 属性获得。**

**④⑤ 两条底层事实**：

> [!note] 核心考点：`receive` 是一个偏函数
> **`receive` 是一个偏函数，它有一个通用方法 `apply`，用于解析消息。另外，还有另一个函数 `isDefinedAt` 用于判断消息是否已经被 `case` 包含。**
> **当消息传递给 `receive` 时，只有在 `isDefinedAt` 返回 `true` 时，`receive` 才会处理该消息**，把该消息传递给 `apply`；**否则忽略掉该消息。**
> （呼应 13.9 的 `collect`：`collect` 正是靠偏函数的 `isDefinedAt` 跳过不匹配的输入。）
>
> 另外：**`Actor` 对应一个或多个线程。**

> [!warning] 原文笔误
> 语料写 **"`Actor` 半生对象"** —— 应为 **伴生对象**（同 10.14、13.2、14.6 的错误）。

#### 20.2 发送消息

**actor 是一个处理异步消息的对象。向某个 actor 发送消息，该 actor 处理消息，或许还会向其他 actor 发送消息做进一步处理。**

- **消息可以是任何对象。**
- **要发送消息，可以用 actor 定义的 `!` 操作符**：

```scala
actor1 ! "Hi"
```

- **消息被送往该 actor，当前线程继续执行。这样的做法是"发后即忘"（fire-and-forget）**，可以等待一个回复（但不常见）。

**好的做法：使用样例类作为消息**——**这样 actor 就可以用模式匹配处理消息**：

```scala
case class Charge(creditCardNumber: Long, merchant: String, amount: Double)
// 把该样例类的一个对象发送给 actor
fraudControl ! Charge(41111, "aaa", 19.95)
```

假定该 actor 的 `act` 方法包含一个如下形式的语句：

```scala
receive {
  case Charge(ccnum, merchant, amt) => ...
}
```

- **这样值就可以通过变量 `ccnum`、`merchant`、`amt` 取到**（即 14.9 的样例类提取器）。

> [!note] 为什么用样例类而不是字符串
> ① **可携带多个字段**；② **模式匹配可绑定**；③ **类型安全**（编译期能查）；④ **不可变**（无共享可变状态）。
> 用 `"Hi"` 这种裸字符串做消息，一旦拼错就永远收不到——**而且没有任何编译期提示**。

> [!warning] 原文笔误
> 语料 `case class Charge(..., amout: Double)` 的 **`amout`** 应为 **`amount`**；`faudControl ! Charge(...)` 的 **`faudControl`** 应为 **`fraudControl`**（风控）。

#### 20.3 接收消息

**发送到 actor 的消息被存放在一个"邮箱"（mailbox）中。`receive` 方法从邮箱获取下一条消息并将它传递给它的参数，该参数是一个偏函数**：

```scala
case class Deposit(amount: Double)
case class Withdraw(amount: Double)

receive {
  case Deposit(amount)  => ...
  case Withdraw(amount) => ...
}
```

**关键机制**：

> [!note] 核心考点
> **`receive` 方法的参数**（即上面那个 `{ case ... }` 代码块）**被转换成一个类型为 `PartialFunction[Any, T]` 的对象**，其中 **`T` 是 `case` 语句 `=>` 操作符右边的表达式的计算结果类型**。
> **这是个"偏"函数，因为它只对那些能够匹配其中一个 `case` 语句的参数有定义。`receive` 方法将从邮箱中收来的消息传递给这个偏函数。**

**六条行为规则（必背）**：

| # | 规则 |
|---|---|
| ① | **消息的投递过程是异步的，不要依赖任何特定的消息投递顺序** |
| ② | **如果在 `receive` 方法被调用时没有消息，则该调用会阻塞，直到有消息抵达** |
| ③ | **如果没有任何消息可以被偏函数处理，则对 `receive` 方法的调用也会被阻塞，直到一个可以匹配的消息到达** |
| ④ | **邮箱可能被那些不与任何 `case` 语句匹配的消息占满。可以添加一个 `case _` 语句来处理任意的消息** |
| ⑤ | **邮箱会串行化** |
| ⑥ | **actor 运行在单个线程中，它会先接收一条消息，然后接收下一条** |

**结论（Actor 模型最大的卖点）**：

```scala
class AccountActor extends Actor {
  private var balance = 0.0
  def act() {
    while (true) {
      receive {
        case Deposit(amount)  => balance += amount
        case Withdraw(amount) => balance -= amount
      }
    }
  }
}
```

> [!note] 核心结论
> **不会有将增值和减值掺在一起的危险。**
> **`balance` 是普通的 `var`，没有任何 `synchronized` / `volatile` / `Atomic` —— 但它是安全的**，因为**邮箱串行化**保证同一时刻只处理一条消息。
> **actor 可以安全修改自己的数据；但如果修改了不同 actor 间共享的数据，可能引起争用。**
> **不要在不同 actor 中共享对象，除非知道这个对象的访问是线程安全的。**

> [!warning] 原文笔误
> 语料把 `receive` 写成 **`recevie`**（20.3 示例），把 `PartialFunction` 写成 **`PartitalFunction`**。

#### 20.4 向其他 Actor 发送消息

**当运算被拆分到不同 actor 来并行处理问题的各个部分时，这些处理结果需要被收集在一起。**

- actor 可以将结果存入到一个线程安全的数据结构中，比如一个并发的哈希映射，**但 actor 模型并不鼓励使用共享数据**。
- **因而当 actor 计算出结果后，应该向另一个 actor 发送消息。**

**一个 actor 如何知道往哪发送消息？有四个设计选择（必背）**：

| # | 方案 | 评价 |
|---|---|---|
| ① | **可以有一些全局的 actor** | **不过，当 actor 数量很多时，这个方案的伸缩性并不好** |
| ② | **actor 可以构造时带有指向一个或多个 actor 的引用** | 常用 |
| ③ | **actor 可以接收带有指向另一个 actor 的引用的消息** | **在请求中提供一个 actor 引用是很常见的**：`actor ! Compute(data, continue)`，这里的 **`continue` 是另一个 actor**，当结果被计算出来的时候应该调用该 actor |
| ④ | **actor 可以返回消息给发送方** | **`receive` 方法会把 `sender` 字段设为当前消息的发送方** |

> [!warning] 铁律：只发消息，不要调方法
> **当 actor 有另一个 actor 的引用时，它只应该使用这个引用来发送消息，而不是调用方法。**
> **如果这样做，违背 actor 的设计理念，并且同时引发争用。**
> 原因：**直接调方法 = 在调用方的线程里执行 = 绕过了目标 actor 的邮箱串行化 → 数据竞争。**

**主线程作为 actor 的用法**（**事件编程模型会常用：主线程 actor 发送消息到业务 actor，业务 actor 处理完成后返回给主线程 actor**）：

```scala
case class Person(name: String, age: Int)

class HelloActor extends Actor {
  def act() {
    while (true) {
      receive {
        case Person(name, age) => {
          println()
          sender ! "Echo"
        }
      }
    }
  }
}

object ... {
  def main(args: Array[String]) {
    // 会一直阻塞
    self.receive { case msg => println(msg) }
    // receiveWithin 表示在超时时间内
    self.receiveWithin(1000) { case msg => println(msg) }
  }
}
```

#### 20.5 消息通道

**除了在应用中共享 actor 引用的做法，可以共享消息通道给它们。有两个好处**：

| # | 好处 |
|---|---|
| ① | **消息通道是类型安全的，只能发送或接收某个特定类型的消息** |
| ② | **不会不小心通过消息通道调用某个 actor 方法** |

**三种通道**：

| 类型 | 具备 |
|---|---|
| **`OutputChannel`** | **带有 `!` 方法** |
| **`InputChannel`** | **带有 `receive` 或 `react` 方法** |
| **`Channel`** | **同时扩展 `OutputChannel` 和 `InputChannel` 特质** |

**构造一个消息通道，需要提供一个 actor**：

```scala
val channel = new Channel[Int](someActor)
// 如果不提供构造参数，那么消息通道就会绑定到当前执行的这个 actor 上
```

**通常，需要告诉某个 actor 发送结果到一个输出消息通道**：

```scala
case class Compute(input: Seq[Int], result: OutputChannel[Int])

class Computer extends Actor {
  def act() {
    while (true) {
      receive {
        case Compute(input, out) => { val answer = ... ; out ! answer }
      }
    }
  }
}

actor {
  val channel = new Channel[Int]
  val computeActor: Computer = ...
  val input: Seq[Double] = ...
  computeActor ! Compute(input, channel)
  channel.receive {
    case x => ...   // 已知 x 是一个 Int
  }
}
```

> [!note] 关键解析
> **这里调用的是 `channel` 的 `receive` 而不是 actor 自己的。**
> **如果想通过 actor 自己来接收响应，可以匹配一个 `!` 样例类的实例**：
>
> ```scala
> receive {
>   case !(channel, x) => ...
> }
> ```
>
> 即：**`!` 本身在标准库里也是一个样例类**，所以"消息 + 通道"这个组合可以被模式匹配出来。

> [!warning] 原文笔误（20.5 多处，务必看清）
> ① `case class Compute(...)` 与 **`class Compute extends Actor`** **同名冲突**——接收端类名应为 **`Computer`**（后面 `val compute: Computer = ...` 用的就是 `Computer`）。
> ② **`public void act()`** —— 这是 **Java 语法**，Scala 应为 **`def act()`**。
> ③ `val input: Seq[Double]` 与 `case class Compute(input: Seq[Int], ...)` **类型不匹配**（`Double` vs `Int`）。
> ④ `val compute: Computer` 与 `computeActor ! Compute(...)` **变量名不一致**（`compute` vs `computeActor`）。

#### 20.6 同步消息和 Future

**① 同步发送 `!?`**——**actor 可以发送一个消息并等待回复，用 `!?` 操作符即可**：

```scala
val reply = account !? Deposit(1000)
reply match {
  case Balance(bal) => println("Current Balance: " + bal)
}
```

- **要想上述代码工作，接收方必须返回一个消息给发送方**：

```scala
receive {
  case Deposit(amount) => { balance += amount; sender ! Balance(balance) }
  ...
}
// 除了用 sender ! Balance(balance)，也可以写成 reply(Balance(balance))
```

> [!warning] 核心警告：不要用同步消息
> **同步消息很容易引发死锁。通常而言，最好避免在 actor 的 `act` 方法里执行阻塞调用。**
> （死锁场景：A `!?` 等 B，B `!?` 等 A，两边都阻塞在邮箱上，谁也收不到谁。）

**② 超时等待 `receiveWithin`**——**在一个健壮的系统当中，可能不想对一个回复永远等下去。在这个时候，可以用 `receiveWithin` 方法来指定要等待多少毫秒的时间。**

- **如果在指定的时间内没有收到消息，将会收到一个 `Actor.TIMEOUT` 对象。**

```scala
actor {
  worker ! Task(data, self)
  receiveWithin(seconds * 1000) {
    case Result(data) => ...
    case TIMEOUT => log(...)
  }
}
```

**③ Future `!!`**——**除了等待返回结果之外，也可以选择接收一个 future，这是一个将在结果可用时产出结果的对象，使用 `!!` 方法即可做到**：

```scala
val replyFuture = account !! Deposit(1000)
// isSet 方法会检查结果是否已经可用
// 要接收该结果，使用函数调用的表达法：
val reply = replyFuture()   // 这个调用将会阻塞，直到回复被发送
```

**三种发送方式对比（必背）**：

| 操作符 | 语义 | 阻塞？ | 建议 |
|---|---|---|---|
| **`!`** | 发后即忘 | 否 | ✅ **首选** |
| **`!!`** | 返回 `Future` | 取结果时才阻塞 | ✅ 需要结果时用 |
| **`!?`** | 同步等待回复 | **立即阻塞** | ❌ **易死锁，慎用** |

> [!warning] 原文笔误
> ① 语料写"要等待多少**毫米**的时间" —— 应为 **毫秒**（翻译/输入错误）。
> ② `Deposite(1000)`（20.6 两处）应为 **`Deposit(1000)`**。
> ③ `receiveWithin(second * 1000)` 中的 `second` 应为 **`seconds`**（或某个具体秒数变量）。

#### 20.7 共享线程

**① 动机**：**有些程序包含的 actor 是如此之多，以至于要为每个 actor 创建单独的线程开销会很大。**

> [!note] 核心思路
> **假定 actor 的大部分时间用于等待消息。与其让每个 actor 在单独的线程中阻塞，不如用一个线程来执行多个 actor 的消息处理函数。**
> **这样做的前提是每个消息处理函数只需做比较小规模的工作，然后继续等待下一条消息。**

**② 基于线程 vs 基于事件（重要对比）**：

| 维度 | 基于线程的 Actor | 基于事件的 Actor |
|---|---|---|
| 优势 | **如果 Actor 内部存在大量计算、或者 I/O 类阻塞操作，其他 Actor 可以继续执行** | **不会为每个 Actor 分配线程**，它们运行在**一个线程之上**，**能够允许非常大数量的 Actor 存在** |
| 劣势 | **线程作为 Actor 的内存和调度开销比较大** | **由于所有的 Actor 在同一个线程中执行，不能保证公平** |
| 问题 | — | **"控制反转"**：**假定一个 actor 首先预期接收一个类型的消息，然后是另一个类型的消息。与直接编写顺序化的代码不同，事件处理器需要跟踪记录哪些消息已经被接收** |

> [!note] 实践建议（语料原话）
> **多个 Actor 在同一个线程中重用是极端的情况，一般尽量使用 `react`，也会使用 `receive`。**

**③ `react` 的机制（本章最难的一段）**：

> [!note] 核心考点
> **Scala 中 `react` 方法接受一个偏函数，并将它添加到邮箱，然后退出。**
>
> ```scala
> react {                          // 偏函数 f1
>   case Withdraw(amount) =>
>     react {                      // 偏函数 f2
>       case Confirm() => println(...)
>     }
> }
> ```
>
> **如何线程重用？因为 `react` 方法没有返回，则不会保留当前线程的堆栈，所以达到线程重用的目的。**

**执行流程**：

1. **第一个 `react` 的调用将 `f1` 与 actor 的邮箱关联起来，然后退出。**
2. **当 `Withdraw` 消息抵达时，`f1` 被调用。`f1` 也调用了 `react`，这把 `f2` 与 actor 的邮箱关联起来，然后退出。**
3. **当 `Confirm()` 消息到达时，`f2` 被调用。**

**④ 为什么不能把 `react` 放进 `while` 循环**：

```scala
def act() {
  while (true) {
    react {                        // 偏函数 f1
      case Withdraw(amount) => println("Hello")
    }
  }
}
```

> [!warning] 这段代码是错的
> **当 `act` 调用时，对 `react` 的调用将 `f1` 与邮箱关联起来，然后退出。**
> **当 `f1` 被调用时，它将会处理这条消息。不过，`f1` 没有任何办法返回到循环中，它只不过是一个小小的函数**：
>
> ```scala
> { case Withdraw(amount) => println("Hello") }
> ```
>
> **与第一个 `react` 关联的偏函数不会返回一个值，它执行某些工作，返回执行下一个 `react`，这就造成它自己退出。退出意味着返回到协调 actor 的方法中。因为 `react` 会退出，不能简单放到循环中。**

**⑤ 解决方法：在消息处理器中再次调用 `act`（尾递归）**：

```scala
def act() {
  while (true) {
    react {                        // 偏函数 f1
      case Withdraw(amount) => println("Hello")
      act()
    }
  }
}
```

> [!note] 关键解析
> **这个递归调用不会占用很大的栈空间——每次对 `react` 的调用都会抛出异常，从而清空栈。**
> 即：**`react` 用抛异常的方式"放弃"当前调用栈（因为不需要返回），于是线程可以去做别的事，栈也被清空，递归就不涨栈了。**

**⑥ 控制流转组合子（推荐写法）**：

```scala
// loop 组合子可以制作一个无穷循环
def act() {
  loop {
    react {
      case Withdraw(amount) => process(amount)
    }
  }
}

// 如果需要一个循环条件，可以用 loopWhile
def act() {
  loopWhile(count < max) {
    react {
      case Withdraw(amount) => process(amount)
    }
  }
}
```

> [!tip] 记忆锚点
> **`receive` + `while(true)`** 或 **`loop` + `react`** —— 后者能共享线程，是高并发场景的正确姿势。

#### 20.8 Actor 的生命周期

**actor 的 `act` 方法在 actor 的 `start` 方法被调用时开始执行。通常，actor 接下来做的事情是进入某个循环**：

```scala
def act() {
  while (有更多事情) {
    receive {
      ...
    }
  }
}
```

**actor 在如下情形之一会终止执行**：

| # | 情形 |
|---|---|
| ① | **`act` 方法返回** |
| ② | **`act` 方法由于异常被终止** |
| ③ | **actor 调用 `exit` 方法** |

**`exit` 方法**：

- **`exit` 是一个 `protected` 方法，它只能在 `Actor` 的子类中被调用**：

```scala
val actor1 = actor {
  while (true) {
    receive {
      ...
      case "Bye" => exit()
    }
  }
}
```

- **另一个 `exit` 方法的重载版本接收一个参数，用来描述退出原因。**

**因异常终止时的退出原因 = `UncaughtException` 样例类的一个实例，该实例有如下属性**：

| # | 属性 | 说明 |
|---|---|---|
| ① | **`actor`** | **抛出异常的 actor** |
| ② | **`message`** | **`Some(msg)`，其中 `msg` 是该 actor 处理的最后一条消息；或 `None`，如果 actor 还没来得及处理任何消息前就挂掉** |
| ③ | **`sender`** | **`Some(channel)`，其中 `channel` 代表最后一条消息的发送方的输出消息通道；或者 `None`，如果 actor 还没来得及处理任何消息前就挂掉** |
| ④ | **`thread`** | **actor 退出时所在的线程** |
| ⑤ | **`cause`** | **相应的异常** |

**自定义异常处理**：

> [!note] 核心考点
> **默认情况下，所有未处理的异常都会造成 actor 以一个 `UnhandledException` 的原因退出。这个缺省的行为在大多数时候都讲得通。**
> **不过，你也可以改变这个行为，做法是重写 `exceptionHandler` 方法。该方法应该产出一个 `PartialFunction[Exception, Unit]`。**
> **如果这个偏函数对异常有效，它将被调用，actor 将以 `'normal'` 原因退出。**

```scala
// 如果不把非受检查异常当做非正常的话，可以提供如下处理器：
override def exceptionHandler = {
  case e: RuntimeException => log(e)
}
```

> [!warning] 原文笔误
> 语料写"**产出一个 `PartialException[Exception, Unit]`**" —— 应为 **`PartialFunction[Exception, Unit]`**（`Exception` 与 `Function` 混淆）。

#### 20.9 将多个 Actor 链接在一起

**① `link`**：**如果你将多个 actor 链接在一起，则每个都会在另一个终止执行的时候得到通知。要建立这个关联关系，以另一个 actor 的引用调用 `link` 方法即可**：

```scala
def act() {
  link(master)
  ...
}
```

**典型场景**：**如果监管 actor 在数个工作 actor 中分发工作任务，那么当某个工作 actor 挂掉的时候，监管 actor 应该知道，以便相应的工作任务可以被重新指派。反过来，如果监管 actor 挂掉了，工作 actor 也应该知道，以便可以停止工作。**

> [!warning] 易错点：`link` 不是对称的
> **尽管链接是双向的，但 `link` 方法不是对称的。不能将 `link(worker)` 替换成 `worker.link(self)`——该方法必须由请求链接的 actor 调用。**

**② `trapExit`**：

- **默认，只要当前 actor 链接到的 actor 中有一个以非 `'normal'` 原因退出，当前 actor 就会终止。在这种情况下，退出原因和链接到的那个 actor 的退出原因相同。**
- **actor 可以改变这个行为，做法是设置 `trapExit` 为 `true`。这样修改后，actor 会接收到一个类型为 `Exit` 的消息，该消息包含了那个正在终止的 actor 和退出原因。**

```scala
override def act() {
  trapExit = true
  link(worker)
  while (...) {
    receive {
      ...
      case Exit(linked, UncaughtException(_, _, _, cause)) => ...
      case Exit(linked, reason) => ...
    }
  }
}
```

**③ 监管模式（Let-it-crash）**：

> [!note] 核心理念
> **在操作 actor 时，允许它们挂掉是很正常的。只需要把每个 actor 链接到一个"监管"actor，由它来处理失败的 actor**（例如，将它们的工作重新分派，或重新启动它们）。
> **在较大的系统中，可以将 actor 分组，每一个组有一个自己的监管 actor。**

**④ 重启**：**当一个 actor 终止时，它仍然带有内部状态和邮箱。如果要获取这些信息，调用已终止的 actor 的 `restart` 方法。**

- **这样做之前，可能需要设置一个标志表明该 actor 正在以修复模式运行。**
- **另外还需要重新建立链接，因为终止时链接被移除。**

> [!warning] 原文笔误
> 语料代码示例中 `UncaughtException(_, _, _, casue)` 的 **`casue`** 应为 **`cause`**（20.8 属性表里是正确的）；`case Exit(linked, rease)` 的 **`rease`** 应为 **`reason`**。

#### 20.10 Actor 的设计

**八条设计原则（必背，逐条）**：

| # | 原则 | 说明 |
|---|---|---|
| ① | **避免使用共享状态** | **actor 不应该访问自身的实例变量之外的任何数据。任何它需要的数据都应该通过该消息交给它。** 小心消息中的可变状态——**如果 actor 将指向可变对象的引用发送给另一个 actor，则这两个 actor 共享这个引用**。如果必须这么做，**发送方的 actor 应立即清除自己握有的引用，通过这种方式把对象转移到接收方 actor** |
| ② | **不要调用 actor 的方法** | **如果 actor 调用另一个 actor 的方法，将面临与传统并发编程同样的、需要锁来解决的头痛问题。考虑使用消息通道** |
| ③ | **保持每个 actor 简单** | — |
| ④ | **将上下文数据包含在消息中** | **actor 应该能单独理解任何一个消息，而不需要跟踪相关消息**。例：**如果将工作拆分成 n 块，最好指明某项工作任务是 n 项中的第 i 项** |
| ⑤ | **最小化给发送方的回复** | **actor 本意不是要做远程过程调用。你的工作任务应该被分发下去，流过一个由 actor 组成的网络，每个 actor 计算出部分答案，然后发送给另一些知道怎么合并出最终答案的 actor** |
| ⑥ | **最小化阻塞调用** | **当 actor 阻塞时，不能接收任何其他消息，导致消息阻塞在 actor 的邮箱中**。对那些 I/O 活动，**考虑使用非阻塞（或异步）I/O，比如 Java 中的异步通道。避免使用同步调用，会阻塞** |
| ⑦ | **尽可能使用 `react`** | **使用 `react` 的 actor 可以共享线程** |
| ⑧ | **建立失败区** | **actor 失败是 OK 的，只要它指派另一个 actor 可以做清理工作。将相关的 actor 分组到不同区域，对每个区域提供一个监管 actor。监管 actor 应该只负责管理失败的 actor** |

> [!warning] 原文笔误
> 语料第 ② 条写"**需要锁来解决的通天不问题**" —— 应为 **"头痛问题"**（文字识别错误）。
> 第 ⑤ 条中 "**acotr**" 应为 **`actor`**。

#### AKKA（分布式消息并发框架）

> [!info] 语料说明
> 这一节**没有章节编号**，是第 20 章末尾的附录式补充，且**示例全部是 Java 代码**（Akka 的 Java API）。此处如实保留。

##### AKKA 1：Let-it-crash（监督层级）

**语料 ASCII 图（重排）**：

```
Supervisor                        S0
Actor0                             |
                                   |
Supervisor      |------------------|--------------------|
Actor1             S1                                  S2
                    |                                   |
                    |                                   |
              |-----|------|                      |-----|------|
Subordinate   1     2      3                      4     5      6
Actors
```

> [!note] 核心结论
> **监督者（Supervisor）分层，每个组有自己的监管 actor；下属 actor 挂掉由监管者处理（重启/重派工作）。**
> 这与 20.9 的 `link` + `trapExit` + 监管模式是**同一思想在 Akka 中的制度化**——即 **Let-it-crash / 监督策略**。

##### AKKA 2：Word Count

**① 架构（语料 ASCII 图重排）**：

```
                                        |<-------String(最终结果)----
               Master Actor |--------Result(空对象)------> Aggregate Actor
   ↓---------------↓   ↑   ↓      ↑   |---------ReduceData-------->
   ↓    ↑-------------↑    ↓      ↑
String  ↑                  MapData  ReduceData
   ↓    ↑                     ↓      ↑
Map Actor                  Reduce Actor
(1...N)                      (1...N)
```

**数据流**：`String` → **MapActor**（1…N 个）→ `MapData` → **ReduceActor**（1…N 个）→ `ReduceData` → **AggregateActor**（全局累加）→ Master 发 `Result`（空对象）触发打印最终 `String`。

**② 消息类（Java，原样保留）**：

```java
public class WordCount {
  private String word;
  private Integer count;
  // getter & setter
}

public class MapData {
  private List<WordCount> dataList;
  public List<WordCount> getDataList() { return dataList; }
  public MapData(List<WordCount> dataList) { this.dataList = dataList; }
}

public class ReduceData {
  private HashMap<String, Integer> reduceDataList;
  public HashMap<String, Integer> getReduceDataList() { return reduceDataList; }
  public ReduceData(HashMap<String, Integer> reduceDataList) { this.reduceDataList = reduceDataList; }
}

// 无需任何内容
public class Result {
}
```

**③ Actor 实现（Java，原样保留）**：

```java
public class MapActor extends UntypedActor {
  // 接收消息，消息是从 MasterActor 发送过来的
  public void onReceive(Object message) throws Exception {
    if (message instanceof String) {
      String work = (String) message;
      MapData data = evaluateExpression(work);
      // reduceActor 在 MasterActor 中构建，发送给 reduceActor
      reduceActor.tell(data);
    } else {
      unhandled(message);
    }
  }

  public MapData evaluateExpression(String line) {
    ...
  }
}

public class ReduceActor extends UntypedActor {
  private ActorRef aggregateActor = null;

  public ReduceActor(ActorRef aggregateActor) {
    this.aggregateActor = aggregateActor;
  }

  @Override
  public void onReceive(Object message) throws Exception {
    if (message instanceof MapData) {
      MapData mapData = (MapData) message;
      ReduceData reduceData = reduce(mapData.getDataList());
      // 转向到 aggregate actor 而不是 Master actor，效率更高
      aggregateActor.tell(reduceData);
    } else {
      unhandled(message);
    }
  }

  private ReduceData reduce(List<WordCount> dataList) {
    HashMap<String, Integer> reduceMap = new HashMap<String, Integer>();
    for (WordCount wordCount : dataList) {
      if (reduceMap.containsKey(wordCount.getWord())) {
        Integer value = reduceMap.get(wordCount.getWord());
        value++;
        reduceMap.put(wordCount.getWord(), value);
      } else {
        reduceMap.put(wordCount.getWord(), Integer.valueOf(1));
      }
    }
    return new ReduceData(reduceMap);   // 语料此处缺失 return，见下方标注
  }
}

// 对所有 Reduce Actor 产出结果进行全局累加的 Actor
public class AggregateActor extends UntypedActor {
  private Map<String, Integer> finalReduceMap = new HashMap<String, Integer>();

  @Override
  public void onReceive(Object message) throws Exception {
    if (message instanceof ReduceData) {
      ReduceData reduceData = (ReduceData) message;
      aggregateInMemoryReduce(reduceData.getReduceDataList());
    } else if (message instanceof Result) {
      System.out.println(finalReduceMap.toString());
    } else {
      unhandled(message);
    }
  }

  private void aggregateInMemoryReduce(Map<String, Integer> reducedList) {
    Integer count = null;
    for (String key : reducedList.keySet()) {
      if (finalReduceMap.containsKey(key)) {
        count = reducedList.get(key) + finalReduceMap.get(key);
        finalReduceMap.put(key, count);
      } else {
        finalReduceMap.put(key, reducedList.get(key));
      }
    }
  }
}
```

**④ MasterActor（调度器，Java，原样保留）**：

```java
/*
  作用
  1. 实例化 Map actor、Reduce actor、Aggregate actor
  2. 调度器
*/
public class MasterActor extends UntypedActor {
  // 得到 AggregateActor 的引用，创建 AggregateActor 的实例是由 AKKA 系统创建的
  private ActorRef aggregateActor = getContext().actorOf(new Props(AggregateActor.class), "aggregate");

  private ActorRef reduceActor = getContext().actorOf(new Props(new UntypedActorFactory() {
    public UntypedActor create() {
      return new ReduceActor(aggregateActor);
    }
  }), "reduce");

  private ActorRef mapActor = getContext().actorOf(new Props(new UntypedActorFactory() {
    public UntypedActor create() {
      return new MapActor(reduceActor);
    }
  }), "map");

  @Override
  public void onReceive(Object message) throws Exception {
    if (message instanceof String) {
      mapActor.tell(message);
    } else if (message instanceof Result) {
      aggregateActor.tell(message);
    } else {
      unhandled(message);
    }
  }
}
```

**⑤ 启动（Java，原样保留）**：

```java
public class HelloAkka {
  public static void main(String[] args) {
    // 类似一个 Container
    ActorSystem _system = ActorSystem.create("HelloAkka");
    ActorRef master = _system.actorOf(new Props(MasterActor.class), "master");

    master.tell("Hi");
    master.tell("Hi1");
    master.tell("Hi2");
    Thread.sleep(500);

    master.tell(new Result());

    _system.shutdown();
  }
}
```

> [!warning] 原文笔误（AKKA 部分，数量较多，逐一列出）
> ① **`public MapActor extends UntypedActor`** / **`public ReduceActor extends UntypedActor`** —— 少了 **`class`** 关键字。
> ② **`new HashMap<~>()`**（ReduceActor 与 AggregateActor 各一处）—— **泛型参数缺失**，应为 `new HashMap<String, Integer>()`。
> ③ **`ReduceActor.reduce(...)` 方法没有 `return` 语句**，却声明返回 `ReduceData` —— **无法编译**，应为 `return new ReduceData(reduceMap);`。
> ④ **`finalReduceMap` 与 `finalReducedMap` 混用**（定义处 `finalReduceMap`，`aggregateInMemoryReduce` 里用 `finalReducedMap`）—— 同一字段两个名字。
> ⑤ **`finalReducedMap.contains(key)`** —— `Map` 的方法是 **`containsKey`**，不是 `contains`。
> ⑥ **`getContext().actrOf(...)`**（3 处）与 **`AggregateAcotr.class`** —— 应为 **`actorOf`** 与 **`AggregateActor.class`**。
> ⑦ **`onReceive(Obejct message)`** —— 应为 **`Object`**；**`mapActor.tell(mssage)`** —— 应为 **`message`**。
> ⑧ **`_system.shutDown()`** —— Akka 的方法是 **`shutdown()`**（小写 d）。
> ⑨ **MasterActor 里创建 `reduceActor` 的工厂返回了 `new MapActor(aggregateActor)`** —— **应为 `new ReduceActor(aggregateActor)`**（否则 reduce 环节缺了 aggregate 引用）。
> ⑩ **`public void onReceive(object message)`**（MapActor 处）—— `object` 应为大写 **`Object`**。
> ⑪ `public void onReceive` **缺少 `@Override`**（MapActor 处，其他类都有）。
> ⑫ 类名 **`HelloAka`** —— 与文件内 `ActorSystem.create("HelloAkka")` 不一致，推测应为 **`HelloAkka`**。

> [!note] 这个 WordCount 案例的价值
> 它是 **MapReduce 的 Actor 版实现**：
> **MapActor 并行分词 → ReduceActor 并行归并 → AggregateActor 全局累加 → `Result` 空对象作为"打印信号"**。
> 注意两个设计细节：
> ① **ReduceActor 直接把结果发给 AggregateActor（而不是绕回 Master）**——语料注释点明"**效率更高**"。
> ② **`Result` 是一个空类**，只作为"**触发打印**"的信号——这正是 20.2「用样例类做消息」在 Java 侧的等价做法。

---

### 第 21 章 隐式转换

> [!abstract] 本章主线
> **隐式转换** 是 Scala 最具争议也最强大的特性。三条主线：
> **① 隐式转换函数**（21.1-21.4）——给已有类型"凭空加上"方法（如 `File.read`）；
> **② 隐式参数**（21.5-21.6）——让编译器自动注入配置/证据；
> **③ 上下文界定**（21.7）——`T: Ordering` 的语法糖。
> 三条硬规则必背：**能编译就不转换、不链式转换、二义性报错**（21.4 第 2 点）。

#### 21.1 隐式转换

**所谓隐式转换函数指的是那种以 `implicit` 关键字声明的、带有单个参数的函数。这样的函数将被自动应用，将值从一个类型转换为另一个类型。**

```scala
def display(input: String): Unit = println(input)
implicit def typeConvertor(input: Int): String = input.toString

// 就可以做如下表达式求值
display(12)
```

> [!note] 关键解析
> **`display` 函数的定义只接受 `String` 类型的入参**，如果调用 `display(1)` 这样的入参不是 `String` 类型的话，**编译会出错**。
> **想让 `display` 函数也能够支持 `Int` 类型的入参**，除了重新定义一个 `def display(input: Int): Unit = println(input)` 这样的函数以外，**还可以在相同的作用域内用 `implicit` 关键字定义一个隐式转换函数**。
> 即：**不用改 `display` 的源码，就能让它接受新类型**——这是 Scala 版的"开放类扩展"。

**命名约定**：**可以给转换函数起任何名字，由于并不显式调用它**，因此可能会想用比较短的名字。**建议使用 `source2Target` 这样约定俗成的命名方式**（本例的 `file2RichFile`、`int2Fraction` 都是如此）。

#### 21.2 利用隐式转换丰富类库的功能

**场景**：**如果希望某个类型有某个方法**，例如 **如果 `java.io.File` 有 `read` 方法读取文件**：

```scala
val content = new File("xxx").read
```

**在 Scala 中，可以定义一个经过丰富的类型，提供想要的功能**：

```scala
class RichFile(val from: File) {
  def read = Source.fromFile(from.getPath).mkString
}
```

**然后，再提供一个隐式转换来将原来的类型转换到这个新的类型**：

```scala
implicit def file2RichFile(from: File) = new RichFile(from)
```

- **这样一来，就可以在 `File` 对象上调用 `read` 方法了，它被隐式转换成一个 `RichFile`。**

> [!note] 这就是 "Pimp My Library" 模式
> 呼应 1.3：**`"Hello".intersect(...)` 之所以能工作，正是因为 `String` 被隐式转换成了 `StringOps`**；
> `1.to(10)` 之所以能写，是因为 `Int` 被转成 **`RichInt`**。**本章揭示的正是第 1 章那些"魔法"的实现原理。**
> （现代 Scala 推荐用 **`implicit class`** 来写，语义等价但更简洁；Scala 3 用 **`extension`**。）

#### 21.3 引入隐式转换

**Scala 会考虑如下隐式转换函数**：

| # | 来源 |
|---|---|
| ① | **位于源或目标类型的伴生对象中的隐式函数** |
| ② | **位于当前作用域、可以以单个标识符指代的隐式函数**（通过导入包引入 `import xxx.xxx._`） |

> [!warning] 必须"单个标识符可指代"
> **不能使用 `import com.horstman.FractionConversions`** —— **因为这样引入的是 `FractionConversions` 对象本身**，
> 而 **`int2Fraction` 方法只能以 `FractionConversions.int2Fraction` 形式被任何想要显式调用它的人使用**；
> **不加限定词，编译器不会使用它。**
> 即：**必须 `import ...FractionConversions._`（导入成员）而不是导入对象本身。**

**① 局部化引入，避免不想要的转换**：

```scala
object Main extends App {
  import com.horstman.impatient.FractionConversions._
  val result = 3 * Fraction(4, 5)   // 使用引入的转换
  println(result)
}
```

**② 选择特定的转换**：假定有另一个转换：

```scala
object FractionConversions {
  ...
  implicit def fraction2Double(f: Fraction) = f.num * 1.0 / f.den
}
```

如果你想要的是这一个转换而不是 `int2Fraction`，则可以直接引入它：

```scala
import com.horstman.FractionConversions.fraction2Double
val result = 3 * Fraction(4, 5)   // 2.4
```

**③ 排除某个转换**：**如果某个特定的隐式转换给你带来麻烦，也可以将它排除在外**：

```scala
// 引入除 fraction2Double 外的所有成员
import com.horstman.FractionConversions.{fraction2Double => _, _}
```

> [!note] 呼应 7.9
> `{A => _, _}` 正是第 7 章讲的**隐藏选择器**语法——它在隐式转换管理中非常实用。

> [!warning] 原文笔误
> 语料多处把包名/对象名写错：**`com.hosrtman`**（应为 **`com.horstman`**）、**`com.hosrtman.impatitent`**（应为 **`impatient`**）、**`FractionConversations`**（应为 **`FractionConversions`**，21.3 第 2 点）。
> 另：21.3 出现了**两个编号 2**（"2、可以将引入局部化…"与"2、甚至可以选择想要的特定转换…"）。

#### 21.4 隐式转换规则

**隐式转换在如下三种不同的情况会被考虑（必背）**：

| # | 触发时机 | 例子 |
|---|---|---|
| ① | **当表达式的类型与预期类型不同时** | `sqrt(Fraction(1, 4))` —— **将调用 `fraction2Double`，因为 `sqrt` 预期的是一个 `Double`** |
| ② | **当对象访问一个不存在的成员时** | `new File("README").read` —— **将调用 `file2RichFile`，因为 `File` 没有 `read` 方法** |
| ③ | **当对象调用某个方法，而该方法的参数声明与传入参数不匹配时** | `3 * Fraction(4, 5)` —— **将调用 `int2Fraction`，因为 `Int` 的 `*` 方法不接受 `Fraction` 作为参数** |

**下面这三种情况编译器不会尝试使用隐式转换（同样必背）**：

| # | 规则 | 例子 |
|---|---|---|
| ① | **如果代码能够在不使用隐式转换的前提下通过编译，则不会使用隐式转换** | **如果 `a * b` 能够编译，那么编译器不会尝试 `a * convert(b)` 或者 `convert(a) * b`** |
| ② | **编译器不会尝试同时执行多个转换** | 不会做 **`convert1(convert2(a)) * b`** |
| ③ | **存在二义性的转换是个错误** | **如果 `convert1(a) * b` 和 `convert2(a) * b` 都是合法的，编译器将会报错** |

> [!note] 三条规则的实际意义
> - ① **隐式转换是"最后的补救"，不是"首选路径"** —— 保证原有代码行为不被改变。
> - ② **只做一步** —— 限制了隐式转换的滥用，也让你排查时只需找一层。
> - ③ **宁可报错也不猜** —— 避免了"意外选了一个不该选的转换"。

#### 21.5 隐式参数

**函数或方法可以带有一个标记为 `implicit` 的参数列表。这种情况下，编译器会查找缺省值，提供给该函数或方法。**

```scala
case class Delimiters(left: String, right: String)

def quote(what: String)(implicit delims: Delimiters) =
  delims.left + what + delims.right
```

**两种调用方式**：

```scala
quote("adasda")(Delimiters("<<", ">>"))   // 可以用一个显式的 Delimiters 对象来调用（该函数是柯里化的）
quote("adasda")                            // 也可以略去隐式参数列表
```

**编译器去哪找隐式值**？**此时，编译器会查找一个类型为 `Delimiters` 的隐式值。这必须是一个被声明为 `implicit` 的值**，编译器将会在如下两个地方查找这样的一个对象：

| # | 查找位置 |
|---|---|
| ① | **在当前作用域所有可用单个标识符指代的、满足类型要求的 `val` 和 `def`** |
| ② | **与所有要求类型相关联的类型的伴生对象。相关联的类型包括所要求类型本身，以及它的类型参数** |

**提供一个对象供引入**：

```scala
object FrenchPunctuation {
  implicit val quoteDelimiters = Delimiters("<<", ">>")
  ...
}
```

```scala
import FrenchPunctuation._                  // 引入所有的值
import FrenchPunctuation.quoteDelimiters    // 或特定的值
```

> [!warning] 不要用常用类型做隐式参数
> **使用常用类型的隐式参数并不是一个好主意**：
>
> ```scala
> def quote(what: String)(implicit left: String, right: String)   // don't do this
> ```
>
> **因为调用者没法提供两个不同的字符串**——`String` 太常见了，作用域里任何一个 `implicit val s: String` 都会被卷进来，**极易产生二义性或意外匹配**。
> 实践做法：**为隐式参数定义一个专门的类型**（本例的 `Delimiters`），就像"带标签的类型"。

> [!warning] 原文笔误
> ① `def quote(what: String)(implicit delimis: Delimiters)` 的参数名 **`delimis`** 应为 **`delims`**（方法体里用的是 `delims`）。
> ② **`object FrechPunctuation`** 应为 **`FrenchPunctuation`**（漏了 `n`）；**`implicit val qutoDelimiters`** 应为 **`quoteDelimiters`**（下一行的 import 用的是正确拼写）。

#### 21.6 利用隐式参数进行隐式转换

**隐式的函数参数也可以被用于隐式转换。** 例如泛型函数：

```scala
def smaller[T](a: T, b: T) = if (a < b) a else b
```

- **编译器不会接收这个函数，因为它并不知道 `a` 和 `b` 属于一个带有 `<` 操作符的类型。**

**可以提供一个转换函数来达到目的**：

```scala
def smaller[T](a: T, b: T)(implicit order: T => Ordered[T]) =
  if (order(a) < b) a else b
```

- **由于 `Ordered[T]` 特质有一个接受 `T` 作为参数的 `<` 操作符，因此这个版本正确。**

**关键机制**：

> [!note] 核心考点
> **`order` 是一个带有单个参数的函数，并且有一个以单个标识符出现的名称。因此，它不仅是一个隐式参数，还是一个隐式转换。**
> **因此调用时可以省略 `order` 的显式调用**：
>
> ```scala
> def smaller[T](a: T, b: T)(implicit order: T => Ordered[T]) =
>   if (a < b) a else b     // 编译器自动插入 order(a)
> ```
>
> 一句话：**一个 `implicit` 的函数类型参数，同时具备"隐式参数"和"隐式转换"双重身份**——既能被自动填充，又能被自动应用。

**使用条件**：**如果想要调用 `smaller(Fraction(1, 7), Fraction(2, 9))`，就需要定义一个 `Fraction => Ordered[Fraction]` 的函数**（并将其声明为 `implicit`）。

> [!warning] 原文笔误
> ① 语料写 **`Orderd[T]`**，应为 **`Ordered[T]`**。
> ② 语料写 **`smaller(Fraction[1,7], Fraction(2,9))`** —— 方括号应为**圆括号**：**`smaller(Fraction(1, 7), Fraction(2, 9))`**。

#### 21.7 上下文界定

**类型参数可以有一个形式为 `T: M` 的上下文界定，其中 `M` 是另一个泛型类型。它要求作用域中存在一个类型为 `M[T]` 的隐式值。**

```scala
class Pair[T: Ordering]   // 要求存在一个类型为 Ordering[T] 的隐式值
```

**该隐式值可以被用在该类的方法中**：

```scala
class Pair[T: Ordering](val first: T, val second: T) {
  def smaller(implicit ord: Ordering[T]) =
    if (ord.compare(first, second) < 0) ...
}
```

> [!note] 关键解析：运行时发生了什么
> **如果用 `new Pair(40, 2)`，编译器将推断出需要一个 `Ordering[Int]`；由于 `Predef` 作用域中有一个类型为 `Ordering[Int]` 的隐式值，这个 `Ordering[Int]` 就成为该类型的一个字段，被传入需要该值的方法当中。**
>
> 即：**`[T: Ordering]` ≈ 一个隐式的 `Ordering[T]` 字段 + 一个隐式参数列表**。这就是它被称为"上下文界定"的原因——**它把"上下文里的一个隐式值"绑定到类型上**。

**本章三种"界定/隐式"的对照（终版，必背）**：

| 写法 | 章节 | 编译器做的事 |
|---|---|---|
| `T <: Comparable[T]` | 17.3 | 编译期检查：**`T` 是子类型** |
| `T <% Ordered[T]` | 17.4 / 21.6 | 要求一个**隐式转换函数** `T => Ordered[T]` |
| `T: Ordering` | 17.5 / 21.7 | 要求一个**隐式值** `Ordering[T]`，并作为字段保存 |
| `(implicit ord: T => Ordered[T])` | 21.6 | **显式版**的视图界定（既是隐式参数又是隐式转换） |

> [!tip] 贯穿全书的隐式转换清单（复习时串一遍）
> 1.3 `String → StringOps`、`Int → RichInt`｜1.5 `import math._`｜3.8 / 4.6 / 13.15 **Java↔Scala 集合互转**｜9.9 进程 `"ls" !` 的 `String → ProcessBuilder`｜12.7 **SAM 转换**｜17.6 `Manifest` / 17.1 `ClassTag`｜21.x 本章。
> **隐式转换是 Scala 的"胶水层"，几乎每一处"看起来不合理但能编译"的地方都有它。**

---

### 第 22 章 定界延续

> [!abstract] 本章主线（全书最短的一章，600 字符）
> 一句话：**延续（continuation）让你"回到程序中之前的一个点"**。
> Scala 的实现叫**定界延续（delimited continuation）**，两个关键字：**`shift` 捕获延续，`reset` 划定边界**。
> 核心事实：**延续被捕获成一个函数 `k`，调用 `k` 就会从 `shift` 处继续执行，直到 `reset` 块的末尾。**

> [!warning] 语料极不完整 + 版本提示
> 语料只有 `22.1 捕获并执行延续` 一节（共 22 行），**后续小节全部缺失**。如实标注原文缺口。
> 另外：**定界延续在 Scala 中一直是 `-P:continuations:enable` 编译器插件（Scala 2.12 及之前），Scala 2.13 起该插件已不再随标准库发布，Scala 3 中不可用。**
> 本章的**概念价值（CPS）远大于实用价值**——它是理解 `async/await`、Kotlin 协程、`for` 推导式底层的一把钥匙。

#### 22.1 捕获并执行延续

**延续是这样一个机制，它让你回到程序中之前的一个点。**

**动机场景**：

```scala
contents = scala.io.Source.fromFile(filename).mkString
```

- **如果文本不存在，抛出异常，捕获异常要求用户提供一个新文件名。如何重新读取文件呢？**
- **如果能直接跳回重试该多好——延续允许这么做。**

> [!note] 关键解析：为什么常规手段不够
> 异常被 `catch` 之后，**栈已经展开（unwound）了**，原来的执行上下文没了。
> 用循环重试就得把"读文件 + 失败处理"写进同一个循环体；用延续则可以**把"接下来要做的事"打包成一个函数**，随时重新调用。

**① 捕获延续 —— `shift`**：

**首先，需要捕获一个延续，做法是使用 `shift` 结构。在 `shift` 当中，必须讲明当一个延续被交给你后，你想要做些什么——通常会把它保存下来，之后再使用它。**

```scala
var cont: (Unit => Unit) = null
...
shift { k: (Unit => Unit) =>   // 延续被传递给 shift
  cont = k;                     // 保存下来，以便之后能使用
}
```

**② 延续的类型与调用**：

> [!note] 核心考点
> **这里的延续是一个不带参数也不带返回值的函数**（类型 **`(Unit => Unit)`**）。
> **要跳回到 `shift` 那一点，需要执行这个延续——做法就是简单地调用 `cont`。**

**③ 定界 —— `reset`**：

**Scala 中，延续是定界的（delimited），它只能延展到给定的边界，这个边界由 `reset { ... }` 标出**：

```scala
reset {
  ...
  shift { k: (Unit => Unit) =>
    cont = k
  }   // 对 cont 的调用从此开始
  ...
}     // 调用到此结束
```

> [!note] 核心结论（必背）
> **当调用 `cont` 时，执行将从 `shift` 处开始，并一直延展到 `reset` 块的边界。**
>
> 即：
> - **`shift` 捕获的是"`shift` 之后、直到 `reset` 结束"的全部剩余计算**，把它变成函数 `k`。
> - **调用 `k()` = 执行这段剩余计算。**
> - **`reset` 之外的代码不属于延续**——这就是"**定界**"（delimited）的含义（对比 Scheme 的 `call/cc` 是**无界**的，会捕获整个程序剩下的部分）。

**`shift` / `reset` 速查表**：

| 结构 | 作用 | 类比 |
|---|---|---|
| **`reset { ... }`** | **划定延续的边界** | 类似 `try` 的作用域 |
| **`shift { k => ... }`** | **捕获"从这里到 reset 末尾"的剩余计算，绑定为 `k`** | 类似 `catch` 拿到异常对象 |
| **调用 `k(v)`** | **跳回 `shift` 处，继续执行剩余计算** | 类似"重试" |

> [!note] 与本书其他章节的连接
> - **`shift` 的 `k` 就是 CPS（Continuation-Passing Style）里的那个"后续函数"**。
> - 第 13.14 的**懒视图**、第 20 章的 **`react`（靠抛异常清栈实现线程复用）**、以及 `async/await` 的底层，**都是同一族思想**：**把"接下来做什么"显式化成一个可保存、可重放的对象**。

> [!warning] 原文笔误
> 语料写 **`scala.io.Source.FromFile(filename)`** —— 应为 **`fromFile`**（首字母小写；同 12.1、13.12 的错误）。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. **`val` / `var` 的区别？** 语料 1.2 写"鼓励使用 var"是笔误，正确结论是什么？
> 2. **Scala 为什么没有 `++` / `--`？** 根本原因是什么？
> 3. `Array(100)` 与 `new Array(100)` 分别得到什么？（6.4 头号陷阱）
> 4. **`val` / `lazy val` / `def` 三种定义的取值时机**有何不同？
> 5. **`x = y = 1` 在 Scala 里会怎样？** 为什么不能链式赋值？
> 6. **`:_*` 是干什么用的？** `sum(1 to 5)` 与 `sum(1 to 5: _*)` 的区别？
> 7. **`for ... yield` 的结果类型由什么决定？** 举出语料里那个"换顺序就换类型"的例子。
> 8. **方法与函数的四点区别**？什么是 **ETA expansion**？如何强制把方法转成函数？
> 9. **`_`（下划线）在 Scala 里有哪 6 种含义？**（9.7.0）
> 10. **`private[this]` 与 `private` 的编译产物有何不同？** 可见性粒度由宽到严排个序。
> 11. **主构造器参数的 4 种形态**分别生成哪些字段和方法？（5.7 表格）
> 12. **`Array` 的 `toString` 为什么打印 `[I@b73e5`？** 想可读输出该用什么？
> 13. **伴生对象在字节码层面是什么？** 为什么 `javap` 会看到 `Companion$`？
> 14. **Scala 的包名是相对的还是绝对的？** 由此产生什么陷阱？两种解法？
> 15. **包对象（package object）解决什么问题？** 文件与产物分别叫什么？
> 16. **`override` 什么时候必须写、什么时候可省？** 脆基类问题是什么？
> 17. **`def` / `val` / `var` 各自能重写什么？**（8.6 表格）
> 18. **8.10 的 `Ant`/`Creature` 例子里，`env` 最终长度是多少？** 三种解法是什么？
> 19. **`Nothing` / `Null` / `Unit` 三者的区别？** Java 的 `void` 对应哪个？
> 20. **重写 `equals` 时参数类型必须是什么？** 写成 `equals(other: Item)` 会怎样？
> 21. **trait 的 `super.log` 与类的 `super.log` 有何不同？** 执行顺序如何确定？
> 22. **`abstract override` 是什么语义？** 为什么 5.9 的 AOP 需要它？
> 23. **trait 的构造顺序（从左到右 / 从右到左）分别对应什么？**
> 24. **trait 为什么不能有构造器参数？** 两种 workaround 及各自代价？
> 25. **自身类型 `this: Exception =>` 与 `trait T extends Exception` 有何区别？**
> 26. **Scala 有哪些前置一元操作符？** 方法名怎么写？
> 27. **为什么 `::` 必须是右结合的？** 如果左结合会发生什么？
> 28. **`apply` / `update` 的语法糖分别对应什么调用？**
> 29. **提取器 `unapply` 的三种返回类型**分别用于什么场景？
> 30. **`unapply` 与 `unapplySeq` 的区别？** 举例说明。
> 31. **闭包的实现原理是什么？** 为什么变量离开作用域后还能访问？
> 32. **柯里化的两个实际用途**？（提示：`corresponds` 的类型推断 + `{...}` 块语法）
> 33. **换名调用参数（`block: => Unit`）与 `() => Unit` 的调用写法差别？**
> 34. **在匿名函数里写 `return` 会发生什么？** 底层实现是什么？为什么必须显式写返回类型？
> 35. **`Vector` 为什么能在不可变的前提下支持快速随机访问？**（说出 32 和 4 这两个数字）
> 36. **`map` / `flatMap` / `collect` / `foreach` 的区别？** `collect` 用的是什么函数？
> 37. **`reduceLeft` / `foldLeft` / `scanLeft` 三者返回什么？** `/:` 是哪个的简写？
> 38. **`Iterator` / `Stream` / `view` 三者在"缓存"和"可重访"上的差别？**
> 39. **并行集合 `par` 的三条限制？** 为什么 `reduceLeft` 不适合并行？
> 40. **为什么本书建议用 `ConcurrentHashMap` 而不是混入 `SynchronizedMap`？**
> 41. **模式匹配中如何区分常量模式与变量模式？** 小写常量怎么办？
> 42. **`case m: Map[String, Int]` 为什么不可靠？** 但 `Array[Int]` 为什么可以？
> 43. **`case class` 自动获得哪四样东西？**
> 44. **`sealed` 的作用是什么？** 它带来什么编译期收益？
> 45. **`Option` 为什么能被 `for` 推导？** 它与 `null` 的本质区别？
> 46. **`@BeanProperty` 与 `@BooleanBeanProperty` 生成的方法有何不同？**
> 47. **`@tailrec` 的价值？** 什么样的递归无法被尾递归优化？
> 48. **`@specialized` 能特化哪 9 种类型？** 代价是什么？
> 49. **XML 字面量里 `{...}` 插入字符串会变成什么节点？** 为什么 `case Text(x)` 会匹配失败？
> 50. **视图界定 `<%` 与上下文界定 `:` 分别要求什么？** 各举一例。
> 51. **协变 `+T` / 逆变 `-T` 的定义？** 为什么 `class P[+T](var first: T)` 编译不过？
> 52. **`this.type` 解决了什么问题？** 举例说明链式调用"掉类型"的场景。
> 53. **类型投影 `Network#Member` 表示什么？** 与 `chatter.Member` 有何区别？
> 54. **结构类型的代价是什么？** 何时该用它？
> 55. **Cake Pattern 的组件特质包含哪四部分？** 它比 XML 配置好在哪？
> 56. **抽象类型 vs 类型参数：如何选择？**
> 57. **解析器组合子里，BNF 的 `|`、`?`、`*` 分别对应 Scala 的什么？**
> 58. **为什么 `receive` 的 `PartialFunction` 能保证 actor 内部无需加锁？**
> 59. **`!` / `!!` / `!?` 三个操作符的语义与风险？** 哪个应该避免？
> 60. **`react` 为什么能共享线程？** 为什么不能放进 `while(true)`？用什么组合子替代？
> 61. **actor 的三种终止方式？** `trapExit` 的作用？
> 62. **actor 设计的 8 条原则，能说出至少 5 条吗？**
> 63. **隐式转换在哪些情况会被触发？哪些情况不会（三条）？**
> 64. **隐式值的查找位置有哪两处？** 为什么不能用 `String` 做隐式参数？
> 65. **定界延续中 `shift` 捕获的是什么？`reset` 划定的是什么？**

> [!tip] 优先级建议
> 若时间有限，优先复习：**1、2、3、6、7、8、11、13、14、18、19、20、21、22、26、27、28、29、31、35、37、41、43、44、45、51、52、58、59、60、63** —— 这些是面试与实际编码最高频的考点。

## 相关笔记

- [[Scala]]
- **模式匹配**
- **样例类**
- **隐式转换**
- **高阶函数**
- **Actor**
- **特质**
- **协变与逆变**
- **集合**
- **控制结构**
- **类型参数**
- **高级类型**
- **注解**
- **并发编程**
- **JVM**
- **函数式编程**

> [!info] 本笔记的覆盖情况
> **22 章全部覆盖**（第 1 章 → 第 22 章，无遗漏）。
> 语料本身的缺口已如实标注：**3.6、10.4、13.8、16.6、16.7、17.8、18.9、19.3（整节正文为空）、22.2 及之后**。
> 语料中发现的笔误、矛盾、乱码均已在对应小节用 `> [!warning]` 显式标注，未做"圆场"式修改。
