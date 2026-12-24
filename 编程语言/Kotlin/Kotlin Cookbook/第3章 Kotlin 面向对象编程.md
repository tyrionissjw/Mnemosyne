---
title: "第3章 Kotlin 面向对象编程"
source: "Kotlin Cookbook A Problem-Focused Approach (Ken Kousen) (z-library.sk, 1lib.sk, z-lib.sk).pdf"
author: "Ken Kousen"
book: "Kotlin Cookbook"
tags:
  - 编程语言
  - Kotlin
  - 实战技巧
  - 复习笔记
date: 2026-10-03
type: review-note
pages: "68-95"
status: 精读完成
rating: 重点复习
source_chars: 37630
---

# 第3章 Kotlin 面向对象编程

> [!abstract] 全章主线
> 本章 9 个配方回答的不是「怎么写一个类」，而是**「Kotlin 的 class 语法糖背后，编译器到底替你生成了什么」**。主线四句话：
> 1. **属性 ≠ 字段**（3.1 / 3.2 / 3.4）：Kotlin 类里**不能直接声明字段**，只有 `property`；字段（[[backing field]]）是编译器按需生成的，`field` 标识符**只能**出现在自定义 getter / setter 里。[[const]] 是编译期常量（`const val`，只能顶层 / `object` / `companion object`，且只能是 `String` 或基本类型包装类），`val` 只是「赋值后不可变」，赋值**可以发生在运行期**。
> 2. **生成型语法糖**（3.3）：`data class` 一句话换来 `equals` / `hashCode` / `toString` / `copy` / `componentN`，但 `copy` 是**浅拷贝**，且只有**主构造函数里的属性**参与生成。
> 3. **控制初始化时机**（3.6）：`lateinit` 把「必须初始化」的检查从编译期推迟到运行期，代价是 `lateinit` **不能**用于 `val`、不能用于可空类型和基本类型（Int/Long…），配套 `::prop.isInitialized` 判断。
> 4. **对象层面的三个特殊武器**（3.5 / 3.7 / 3.8 / 3.9）：[[运算符重载]]（`operator fun plus`）、手写 `equals` 的三段式套路（[[安全转换]] `as?` + [[引用相等]] `===` + [[Elvis 运算符]] `?:`）、`object` 关键字做[[单例]]、以及 `Nothing` —— **永远不返回**的函数的返回类型。

> [!tip] 章节定位与复习建议
> - 本章是**「Java 转 Kotlin 最容易写出冗余代码」**的一章：Java 里要手写的 getter/setter/equals/hashCode/toString，在 Kotlin 基本都是编译器生成。
> - 三个必须会背的硬结论：
>   - `const` 是**修饰符**（和 `private`、`inline` 同类），不是关键字，所以必须写 `const val`，不能写成 `const x = 1`；
>   - backing field 生成条件：用了**默认** accessor，或自定义 accessor 里**引用了 `field`** —— 纯派生属性（如 `val isLowPriority get() = priority < 3`）**没有** backing field；
>   - `Nothing` 是**所有类型的子类型**，函数返回 `Nothing` 表示「不可能正常返回」（抛异常 / 无限循环），常用于 `TODO()`、`error()`、以及 Elvis 分支里的 `return`/`throw`。
> - 本章测试全部用 **JUnit 5**（`assertAll`、`assertEquals`、`assertTrue`）与 **Hamcrest**（`` `is` ``、`closeTo`），注意浮点数比较**不用 `==`**。

## 本章结构概览

| 配方 | 标题 | 页码 | 核心 API / 结论 |
|---|---|---|---|
| 3.1 | Understanding the Difference Between `const` and `val` | p68-69 | `const val` 编译期常量；只能 `String` / 基本类型包装类；无自定义 getter |
| 3.2 | Creating Custom Getters and Setters | p70-73 | 属性完整语法、`field` 标识符、[[backing field]] 生成条件 |
| 3.3 | Defining Data Classes | p73-77 | `data class`、`copy` **浅拷贝**、`componentN` 解构、`Pair`/`Triple` |
| 3.4 | The Backing Property Technique | p77-79 | 私有 `_xxx` + 公开 `xxx` getter，控制只读暴露 |
| 3.5 | Overloading Operators | p80-82 | `operator` 修饰符、`plus`/`times`、约定式函数名 |
| 3.6 | Using `lateinit` for Delayed Initialization | p83-85 | `lateinit var`、`::prop.isInitialized`、适用限制 |
| 3.7 | Using Safe Casting, Reference Equality, and Elvis for `equals` | p86-88 | `as?` + `===` + `?:` 三段式手写 `equals` |
| 3.8 | Creating a Singleton | p89-92 | `object` 声明、`companion object`、JVM 静态桥接 |
| 3.9 | Much Ado About Nothing | p93-95 | `Nothing` 类型、`TODO()`、`Nothing?` 与空 `List` 的类型推断 |

---

#### 3.1 Understanding the Difference Between `const` and `val`（p68）

> [!note] 问题（Problem）
> 你需要表明某个值是**编译期常量**，而不是运行期才确定的常量。

**解法（Solution）**：用修饰符 `const` 声明编译期常量；`val` 只表示「一旦赋值就不能再改」，但**赋值的动作可以发生在运行期**。

##### 为什么有了 `val` 还需要 `const`？

| 对比项 | `val` | `const val` |
|---|---|---|
| 性质 | Kotlin **关键字**（keyword） | **修饰符**（modifier），同类还有 `private`、`inline` |
| 写法 | `val x = 3` | 必须写成 `const val x = 3`（`const` 不能替换 `val`） |
| 赋值时机 | **运行期**（runtime）也可以 | **编译期**（compile time）必须已知 |
| 类型限制 | 任意类型 | 只能是 `String` 或**基本类型包装类**：`Byte` / `Short` / `Int` / `Long` / `Float` / `Double` / `Char` / `Boolean` |
| 位置限制 | 任意位置 | 只能是**顶层属性**、或 `object` 声明 / `companion object` 的成员 |
| 自定义 getter | 可以有 | **不允许** |
| 类比 Java | `final` | `static final`（编译期内联） |

> [!warning] 易错点：`const` 的四条硬约束（缺一条就编译不过）
> 1. 必须是**顶层属性**，或 `object` / `companion object` 的成员 —— 普通 `class` 内部（非 companion）**不能**写 `const`；
> 2. 类型必须是 `String` 或上表 8 种基本类型包装类之一；
> 3. **不能**有自定义 getter（`const val x get() = ...` 非法）；
> 4. 必须在**任何函数之外**赋值（包括 `main`），因为值必须在编译期就已知。

##### Example 3-1：编译期常量 + 自定义 setter 的经典组合

```kotlin
class Task(val name: String, _priority: Int = DEFAULT_PRIORITY) {
    companion object {
        const val MIN_PRIORITY = 1                
        const val MAX_PRIORITY = 5                
        const val DEFAULT_PRIORITY = 3            
    }
    var priority = validPriority(_priority)       
        set(value) {
            field = validPriority(value)
        }
    private fun validPriority(p: Int) =           
        p.coerceIn(MIN_PRIORITY, MAX_PRIORITY)
}
```

| 代码标记 | 含义 |
|---|---|
| `const val MIN/MAX/DEFAULT_PRIORITY` | **编译期常量**（按 Kotlin / Java 惯例用全大写命名） |
| `var priority = ...` + `set(value)` | 带**自定义 setter** 的属性 |
| `private fun validPriority(p: Int)` | 私有校验函数，用 `coerceIn` 把值夹进 `[1, 5]` |

> [!tip] 记忆点
> - `const` 是**修饰符**不是关键字（原文原话："`val` is a Kotlin keyword, but `const` is a modifier, like `private`, `inline`, and so on"），所以永远写成 `const val`。
> - 常量按惯例**全大写 + 下划线**命名。
> - 本节末尾 `See also` 指向 Recipe 3.2（自定义 setter）。

---

#### 3.2 Creating Custom Getters and Setters（p70）

> [!note] 问题（Problem）
> 你想自定义**赋值时**（setter）或**读取时**（getter）对值的处理。

**解法（Solution）**：在 Kotlin 类的属性上添加 `get()` 和 `set()` 函数。

##### 背景：Kotlin 里「字段」去哪了？

原文给出一个非常重要的观点链：

1. 面向对象讲究**封装**（encapsulation）：数据 + 操作数据的函数放在一起；
2. 但 **Kotlin 一切默认 `public`**，看起来违反了**数据隐藏**（data hiding）原则；
3. Kotlin 用一种不寻常的方式化解：**类里不能直接声明字段（field）**——你写出来的看似字段的东西，其实都是**属性（property）**，访问它走的是自动生成的 accessor；
4. 所以「公开属性 / 私有字段」的两难，被编译器自动生成的 backing field 解决了。

```kotlin
class Task(val name: String) { 
    var priority = 3 
 
    // ...
}
```

| 声明位置 | 后果 |
|---|---|
| 写在**主构造函数**里（`val name: String`） | 实例化时可赋值 |
| 写在**类体里**（`var priority = 3`） | 实例化时**不能**直接赋值，但可以用 `apply` 补救：`var myTask = Task().apply { priority = 4 }` |
| 写在类体里的**好处** | 可以非常方便地追加自定义 getter / setter |

##### 属性的完整语法

```
var <propertyName>[: <PropertyType>] [= <property_initializer] 
    [<getter>] 
    [<setter>]
```

- initializer、getter、setter **都是可选的**；
- 类型在**能从初始值或 getter 返回类型推断**时可省略 —— **但构造函数里声明的属性不享受这个待遇**。

> [!warning] 易错点（原文 CAUTION 原文照译）
> 构造函数中声明的属性**必须写类型**，即使它们有默认值。

##### Example 3-3：自定义 getter（派生属性）

```kotlin
val isLowPriority 
    get() = priority < 3
```

类型从 `get` 函数的返回类型推断出来，这里是 `Boolean`。

##### Example 3-4：自定义 setter（把值夹进范围）

```kotlin
var priority = 3 
    set(value) { 
        field = value.coerceIn(1..5) 
    }
```

> [!note] 核心考点：`field` 标识符与 backing field 的生成条件
> - `field` 用来引用**编译器自动生成的 backing field**；
> - `field` **只能**在自定义 getter / setter 里使用；
> - **backing field 生成条件（二选一）**：
>   1. 属性使用了**默认生成**的 getter / setter；**或**
>   2. 自定义 getter / setter 里**通过 `field` 引用了它**。
>
> 因此 Example 3-3 那种**纯派生属性**（`get() = priority < 3`）**没有** backing field —— 它每次读取都重新计算。

> [!info] 术语对照（原文 NOTE）
> 文献里 getter / setter 的正式叫法是 **accessor（访问器）** 与 **mutator（修改器）**。

##### 把构造函数参数和属性分开：`_priority` 技巧

```kotlin
class Task(val name: String, _priority: Int = DEFAULT_PRIORITY) { 
 
    companion object { 
        const val MIN_PRIORITY = 1 
        const val MAX_PRIORITY = 5 
        const val DEFAULT_PRIORITY = 3 
    } 
 
    var priority = validPriority(_priority) 
        set(value) { 
            field = validPriority(value) 
        } 
 
    private fun validPriority(p: Int) = 
        p.coerceIn(MIN_PRIORITY, MAX_PRIORITY)
}
```

| 要点 | 说明 |
|---|---|
| `_priority`（下划线开头，无 `var`/`val`） | **不是属性**，只是构造函数的一个**参数** |
| 它的用途 | 用来初始化真正的 `priority` 属性 |
| 关键行为 | `var priority = validPriority(_priority)` 这行也会**走自定义 setter**，所以初始值同样被夹进 `[1, 5]` |
| `set(value)` 里的 `value` | 只是**哑元名**（dummy name），可以改成任何合法标识符，和普通函数参数一样 |

> [!warning] 易错点：`_priority` 与 `priority` 的双保险
> 初始化器里已经调了 `validPriority`，setter 里又调了一次 —— 不是冗余，而是**两条赋值路径**（构造时 / 后续修改）都要保证落在范围内，缺一条就会有漏洞。

**See also**：`Task` 例子里用到的常量见 Recipe 3.1。

---

#### 3.3 Defining Data Classes（p73）

> [!note] 问题（Problem）
> 你要创建一个表示**实体（entity）**的类，并且要自带 `equals`、`hashCode`、`toString` 等实现。

**解法（Solution）**：定义类时加 `data` 关键字。

##### `data` 关键字换来了什么？

加一个 `data`，编译器会生成一整套函数：

| 生成物 | 作用 |
|---|---|
| `equals` / `hashCode` | 基于**主构造函数里声明的属性**，算法沿用 Joshua Bloch 在《Effective Java》（Addison-Wesley Professional）里那套 |
| `toString` | 形如 `Product(name=baseball, price=10.0, onSale=false)` |
| `copy` | 实例方法，返回新对象，只改传入的属性 |
| `componentN` | 供 [[解构声明]] 使用 |

```kotlin
data class Product( 
    val name: String, 
    var price: Double, 
    var onSale: Boolean = false
)
```

##### Example 3-5：验证生成的 `equals` / `hashCode`

```kotlin
@Test
fun `check equivalence`() {
    val p1 = Product("baseball", 10.0)
    val p2 = Product("baseball", 10.0, false)
    assertEquals(p1, p2)
    assertEquals(p1.hashCode(), p2.hashCode())
}

@Test
fun `create set to check equals and hashcode`() {
    val p1 = Product("baseball", 10.0)
    val p2 = Product(price = 10.0, onSale = false, name = "baseball")
    val products = setOf(p1, p2)
    assertEquals(1, products.size)   // Duplicate not added
}
```

> [!note] 关键结论
> 两个测试合起来证明：`equals` 与 `hashCode` **是一致的**——相等的对象放进 `Set` 只会保留一个（`size == 1`）。第二个测试还顺带演示了**具名参数**（named arguments）乱序传参。

##### `toString` 的输出格式

```
Product(name=baseball, price=10.0, onSale=false)
```

##### Example 3-6：`copy` 只改指定属性

```kotlin
@Test
fun `change price using copy`() {
    val p1 = Product("baseball", 10.0)
    val p2 = p1.copy(price = 12.0)       
    assertAll(
        { assertEquals("baseball", p2.name) },
        { assertThat(p2.price, `is`(closeTo(12.0, 0.01))) },
        { assertFalse(p2.onSale) }
    )
}
```

| 要点 | 说明 |
|---|---|
| `p1.copy(price = 12.0)` | 只改 `price`，其余属性沿用 `p1` 的值 |
| `closeTo(12.0, 0.01)` | 用 Hamcrest 匹配器比较浮点：**浮点数不要用 `==` 比较** |

##### `copy` 是浅拷贝（shallow copy）—— 最容易踩的坑

```kotlin
data class OrderItem(val product: Product, val quantity: Int)
```

```kotlin
@Test
fun `data copy function is shallow`() {
    val item1 = OrderItem(Product("baseball", 10.0), 5)
    val item2 = item1.copy()
    assertAll(
        { assertTrue(item1 == item2) },
        { assertFalse(item1 === item2) },                
        { assertTrue(item1.product == item2.product) },
        { assertTrue(item1.product === item2.product) }  
    )
}
```

| 断言 | 说明 | 结果 |
|---|---|---|
| `item1 == item2` | 结构性相等（调 `equals`） | `true` |
| `item1 === item2` | [[引用相等]] | `false` —— `copy` 出来的是**另一个对象** |
| `item1.product == item2.product` | 内部 `Product` 相等 | `true` |
| `item1.product === item2.product` | 内部 `Product` 是同一实例吗 | `true` —— **共享同一个 `Product` 引用** |

> [!warning] 易错点（原文 TIP）
> 对 data class 调用 `copy` 执行的是**浅拷贝，不是深拷贝**。内部的引用类型成员仍指向同一个对象——**通过副本改内部对象的字段，原件也会变**。
> 另外注意：Example 3-8 的代码块在语料中有一个 `{ ( ) },` 的空断言块，**PDF 抽取时该行内容丢失，原文此处缺失**，推测是 `assertTrue(item1 == item2)` 之类的断言，不做补写。

##### Example 3-9：`componentN` 与解构

```kotlin
@Test
fun `destructure using component functions`() {
    val p = Product("baseball", 10.0)
    val (name, price, sale) = p       
    assertAll(
        { assertEquals(p.name, name) },
        { assertThat(p.price, `is`(closeTo(price, 0.01))) },
        { assertFalse(sale) }
    )
}
```

`val (name, price, sale) = p` 就是依次调用 `component1()` / `component2()` / `component3()`。

> [!note] 关键结论：可覆盖性
> 生成的所有函数（`equals`、`hashCode`、`toString`、`copy`、任意 `componentN`）**都可以自由覆盖**，也可以追加自己的函数。

> [!tip] 不想让某个属性参与生成？（原文 TIP）
> 把该属性写到**类体**里，而不是主构造函数里 —— 生成函数只认主构造函数中的属性。

> [!info] 标准库自带的两个 data class
> `Pair` 与 `Triple`，分别装 2 个 / 3 个泛型属性；超过 3 个就自己写 data class。

---

#### 3.4 The Backing Property Technique（p77）

> [!note] 问题（Problem）
> 类里有一个属性要**暴露给客户端**，但你要**控制它的初始化时机或读取方式**。

**解法（Solution）**：定义**第二个同类型的属性**，用自定义 getter / setter 提供对你真正关心的那个属性的访问。

##### 场景：`Customer` 的消息列表懒加载

需求：客户相关的 messages 列表**不必在创建实例时就全部加载**。

##### Example 3-10：`Customer` 类 v1（手写 backing property）

```kotlin
class Customer(val name: String) {
    private var _messages: List<String>? = null         
    val messages: List<String>                          
        get() {                                         
            if (_messages == null) {
                _messages = loadMessages()
            }
            return _messages!!
        }
    private fun loadMessages(): MutableList<String> =
        mutableListOf(
            "Initial contact",
            "Convinced them to use Kotlin",
            "Sold training class. Sweet."
        ).also { println("Loaded messages") }
}
```

| 代码标记 | 角色 |
|---|---|
| `private var _messages: List<String>? = null` | **可空的私有属性**，用于承载「是否已初始化」 |
| `val messages: List<String>` + 自定义 `get()` | 暴露给外部的**只读**属性，类型为非空 `List<String>` |
| `private fun loadMessages()` | 私有加载函数，用 `also { println("Loaded messages") }` 打点观察 |

##### Example 3-11：验证「只加载一次」

```kotlin
@Test
fun `load messages`() {
    val customer = Customer("Fred").apply { messages }  
    assertEquals(3, customer.messages.size)             
}
```

| 步骤 | 说明 |
|---|---|
| `Customer("Fred").apply { messages }` | **加载消息**（首次）：触发 getter → 加载 + 打印 `Loaded messages` |
| `customer.messages.size` | **第二次访问**：已加载，**不再打印** |

> [!warning] 易错点：为什么不能用构造函数属性加载？
> 因为 `_messages` 是 `private`，外部碰不到。想立刻加载就得像这里一样用 [[作用域函数]] `apply` —— 在 `apply` 块里读一次 `messages` 就能触发 getter。

##### Example 3-12：正解 —— 用内置 `lazy` 委托

```kotlin
class Customer(val name: String) {
    val messages: List<String> by lazy { loadMessages() }  
    private fun loadMessages(): MutableList<String> =
        mutableListOf(
            "Initial contact",
            "Convinced them to use Kotlin",
            "Sold training class. Sweet."
        ).also { println("Loaded messages") }
}
```

> [!note] 关键结论
> 原文评价自己手写的版本是 "implements lazy loading the **hard way**"。用 `by lazy` 一行搞定。
> 但原文仍强调：**用私有 backing field 强制属性初始化，是一项值得掌握的通用技术**（场景不止懒加载，还有「暴露只读视图」「二次校验」等）。

##### 变体：构造函数参数 + 属性约束（回到 Example 3-1）

```kotlin
class Task(val name: String, _priority: Int = DEFAULT_PRIORITY) { 
 
    companion object { 
        const val MIN_PRIORITY = 1 
        const val MAX_PRIORITY = 5 
        const val DEFAULT_PRIORITY = 3 
    } 
 
    var priority = validPriority(_priority) 
        set(value) { 
            field = validPriority(value) 
        } 
 
    private fun validPriority(p: Int) = 
        p.coerceIn(MIN_PRIORITY, MAX_PRIORITY)
}
```

> [!warning] 原文措辞校正（原文 p80 称 `_priority` 为 "the _priority property"）
> `_priority` **不是属性**：它没有 `val` 标记，只是**构造函数实参**。真正关心的是 `priority`，它带自定义 setter，依据构造实参取值。此处原文用词不严谨，笔记按语法事实更正。

> [!tip] 为什么这个技巧常见
> 原文：backing property 技巧在 Kotlin 类里**出现得相当频繁**（shows up fairly often），值得理解其机制。典型用途：
> 1. 对外暴露**只读**类型（`List`），对内持有可变类型（`MutableList`）；
> 2. 懒加载 / 延迟初始化；
> 3. 在 setter 里做约束（如 3.1 的 `priority`）。

**See also**：`lazy` 委托详见 Recipe 8.2。

---

#### 3.5 Overloading Operators（p80）

> [!note] 问题（Problem）
> 你希望客户端能对**库里定义的类**使用 `+`、`*` 这类运算符。

**解法（Solution）**：用 Kotlin 的运算符重载机制，实现与之对应的**约定函数**。

##### 机制：运算符就是函数

加、减、乘等运算符在 Kotlin 里**都是函数**。用 `+` / `-` / `*` 时，本质是**委派**给对应函数：

| 运算符 | 对应函数名 |
|---|---|
| `+a` | `unaryPlus` |
| `-a` | `unaryMinus` |
| `a + b` | `plus` |
| `a - b` | `minus` |
| `a * b` | `times` |
| `a / b` | `div` |

所以：**提供这些函数，就等于让客户端能用运算符**。

##### Example 3-13：给 `Point` 重载 `unaryMinus`（出自官方参考文档）

```kotlin
data class Point(val x: Int, val y: Int) 
 
operator fun Point.unaryMinus() = Point(-x, -y) 
 
val point = Point(10, 20) 
 
fun main() { 
   println(-point)  // prints "Point(x=-10, y=-20)"
}
```

> [!note] 关键结论（原文 NOTE）
> **`operator` 关键字在重载除 `equals` 之外的所有运算符函数时都是必需的**。（`equals` 来自 `Any`，用 `override` 即可。）

##### 给「不是你写的类」加运算符 → [[扩展函数]]

场景：Apache Commons Math（Java 库）里的 `Complex` 类，Javadoc 里是 `add` / `subtract` / `multiply` 等方法。用扩展函数把它桥接到 Kotlin 运算符。

##### Example 3-14：`Complex` 上的运算符扩展函数

```kotlin
import org.apache.commons.math3.complex.Complex 
 
operator fun Complex.plus(c: Complex) = this.add(c)
operator fun Complex.plus(d: Double) = this.add(d)
operator fun Complex.minus(c: Complex) = this.subtract(c)
operator fun Complex.minus(d: Double) = this.subtract(d)
operator fun Complex.div(c: Complex) = this.divide(c)
operator fun Complex.div(d: Double) = this.divide(d)
operator fun Complex.times(c: Complex) = this.multiply(c)
operator fun Complex.times(d: Double) = this.multiply(d)
operator fun Complex.times(i: Int) = this.multiply(i)
operator fun Double.times(c: Complex) = c.multiply(this)
operator fun Complex.unaryMinus() = this.negate()
```

> [!tip] 复习要点
> - 每个扩展函数都只是**委派**给 Java 类里已有的方法，不改一行库代码；
> - **可以重载多个同名函数**（`plus(Complex)` 与 `plus(Double)` 并存），按参数类型分发；
> - `operator fun Double.times(c: Complex)` 是关键：它让 **`2.0 * c` 这种「标量在前」**的写法也成立——**Kotlin 运算符重载不满足交换律，两侧要分别定义**。

##### Example 3-15：用重载后的运算符写测试

```kotlin
import org.apache.commons.math3.complex.Complex
import org.apache.commons.math3.complex.Complex.* 
import org.hamcrest.MatcherAssert.assertThat
import org.hamcrest.Matchers.`is`
import org.hamcrest.Matchers.closeTo
import org.junit.jupiter.api.Test
import org.junit.jupiter.api.Assertions.*
import java.lang.Math.*                           
internal class ComplexOverloadOperatorsKtTest {
    private val first = Complex(1.0, 3.0)
    private val second = Complex(2.0, 5.0)
    @Test
    internal fun plus() {
        val sum = first + second
        assertThat(sum, `is`(Complex(3.0, 8.0)))
    }
    @Test
    internal fun minus() {
        val diff = second - first
        assertThat(diff, `is`(Complex(1.0, 2.0)))
    }
    @Test
    internal fun negate() {
        val minus1 = -ONE 
        assertThat(minus1.real, closeTo(-1.0, 0.000001))
        assertThat(minus1.imaginary, closeTo(0.0, 0.000001))
    }
    @Test
    internal fun `Euler's formula`() {
        val iPI = I * PI  
        assertTrue(Complex.equals(iPI.exp(), -ONE, 0.000001))
    }
}
```

| 代码标记 | 说明 |
|---|---|
| `import ...Complex.*` | 因此可以写 `ONE`、`I`，而不必写 `Complex.ONE`、`Complex.I` |
| `import java.lang.Math.*` | 因此可以直接用 `PI` |
| `first + second` | `(1+3i) + (2+5i) = 3+8i` |
| `second - first` | `(2+5i) - (1+3i) = 1+2i` |
| `-ONE` | 走 `unaryMinus` → `negate()`，实部 `-1.0`、虚部 `0.0` |
| `I * PI` | 走 `Double.times(Complex)`（因为 `PI` 是 `Double`），得 `iπ` |

> [!info] 欧拉公式（Euler's formula）
> `Complex.exp()` 返回 $e^{arg}$，所以最后一个测试验证的是 **$e^{i\pi} = -1$**，即 `Complex.equals(iPI.exp(), -ONE, 0.000001)`。
> 注意这里用的是 `Complex.equals(a, b, tolerance)` 这个**带容差的静态重载**，而不是 `==`，因为浮点比较必须给误差范围。

> [!note] 一句话总结
> 用 Kotlin 操作 `Complex` 这类「别人写的类」时，**一点点运算符重载 + 扩展函数**，就能让它用起来和普通数字一样自然。

---

#### 3.6 Using `lateinit` for Delayed Initialization（p83）

> [!note] 问题（Problem）
> 构造函数里**信息不够**初始化某个属性，但你**又不想因此把属性改成可空类型**。

**解法（Solution）**：在属性上加 `lateinit` 修饰符。

> [!warning] 使用原则（原文 TIP）
> **请节制使用，只在必要时用。** 依赖注入这类场景是合适的，但一般情况下优先考虑别的方案，比如 Recipe 8.2 的 `lazy` 惰性求值。

##### 为什么需要它

- 声明为**非空**的类属性，本应在构造函数里初始化；
- 但有时构造时确实拿不到值：**依赖注入框架**（注入发生在所有对象构造完成之后）、**单元测试的 setup 方法**；
- 这类情况用 `lateinit`。

##### Example 3-16：Spring 测试里的 `lateinit`

```kotlin
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class OfficerControllerTests {
    @Autowired
    lateinit var client: WebTestClient           
    @Autowired
    lateinit var repository: OfficerRepository   
    @Before
    fun setUp() {
        repository.addTestData()                 
    }
    @Test
    fun `GET to route returns all officers in db`() {
        client.get().uri("/route")               
        // ... get data and check values ... 
    }
    // ... other tests ... 
}
```

| 代码标记 | 说明 |
|---|---|
| `@Autowired lateinit var client: WebTestClient` | 由 **autowiring** 初始化（Spring 应用上下文注入） |
| `@Autowired lateinit var repository: OfficerRepository` | 同上 |
| `repository.addTestData()` | 在 `@Before` 的 setup 里用 repository |
| `client.get().uri("/route")` | 在测试里用 client |

##### `lateinit` 的硬限制（原文逐条）

| 限制 | 说明 |
|---|---|
| 只能用于 `var` | 不能用于 `val` |
| 只能声明在**类体**里 | 自 Kotlin **1.2** 起，也可用于**顶层属性**和**局部变量** |
| 不能有自定义 getter / setter | 有则不允许 |
| 类型必须**非空** | 不能是 `String?` 这类可空类型 |
| 类型**不能是基本类型**（primitive） | 即不能是 `Int` / `Long` / `Double` / `Boolean` 等 |

> [!warning] 易错点：`lateinit` 是「承诺」，不是「保证」
> 加了 `lateinit` 等于**向编译器承诺「首次使用前一定会赋值」**。违约的话不会编译报错，而是**运行时抛异常**。

##### Example 3-17：未初始化时抛什么异常

```kotlin
class LateInitDemo { 
    lateinit var name: String
} 
 
class LateInitDemoTest { 
    @Test 
    fun `unitialized lateinit property throws exception`() { 
        assertThrows<UninitializedPropertyAccessException> { 
            LateInitDemo().name 
        } 
    } 
 
    @Test 
    fun `set the lateinit property and no exception is thrown`() { 
        assertDoesNotThrow { LateInitDemo().apply { name = "Dolly" } } 
    }
}
```

| 断言 | 结论 |
|---|---|
| `assertThrows<UninitializedPropertyAccessException> { LateInitDemo().name }` | 未初始化就访问 → 抛 `UninitializedPropertyAccessException` |
| `assertDoesNotThrow { LateInitDemo().apply { name = "Dolly" } }` | 先赋值再使用 → 不抛异常 |

##### Example 3-18：在类内部用 `isInitialized` 检查

```kotlin
class LateInitDemo { 
    lateinit var name: String 
 
    fun initializeName() { 
        println("Before assignment: ${::name.isInitialized}") 
        name = "World" 
        println("After assignment: ${::name.isInitialized}") 
    }
} 
 
fun main() { 
    LateInitDemo().initializeName()
}
```

输出：

```
Before assignment: false 
After assignment: true
```

> [!note] 关键考点：`::name.isInitialized`
> - 语法是**属性引用** `::name` 上调用 `.isInitialized`，不是 `name.isInitialized`（后者会触发 getter 从而抛异常）；
> - 只能在**属性可见的范围内**使用（类内部可用）。

##### `lateinit` vs `lazy` 对照表

| 对比项 | `lateinit` | `lazy` |
|---|---|---|
| 语法 | 修饰符 | 委托（`by lazy { ... }`），吃一个 lambda |
| 作用对象 | 只能 `var` | 只能 `val` |
| 求值时机 | 由你在**任意可见位置**手动赋值 | **首次访问**该属性时自动求值 |
| 可外部初始化 | **可以**（只要属性可见，可从对象外部赋值） | 不可以（只读，由 lambda 决定） |
| 适用判断 | 初始化时机由外部框架/生命周期决定（DI、测试 setup） | **初始化开销大**，且**可能永远用不到** |

> [!tip] 选型口诀
> - **依赖注入、单元测试 `@Before`** → `lateinit var`
> - **昂贵且可能不用的只读值** → `by lazy`
> - `lazy` 详见 Recipe 8.2。

---

#### 3.7 Using Safe Casting, Reference Equality, and Elvis to Override `equals`（p86）

> [!note] 问题（Problem）
> 你要给类提供一个**好的 `equals` 实现**，以便检查实例是否等价。

**解法（Solution）**：把三个东西组合起来用 —— [[引用相等]]运算符 `===` + [[安全转换]] `as?` + [[Elvis 运算符]] `?:`。

##### 概念辨析：等价 vs 同一

| 语言 / 运算符 | 含义 |
|---|---|
| Java `==` | 检查两个引用是否指向**同一个对象**（同一性） |
| Java `equals` | `Object` 的方法，设计上**供覆盖**，用于检查两个对象是否**等价** |
| Kotlin `==` | **自动调用 `equals`**（结构性相等） |
| Kotlin `===` | 引用相等（是否同一对象） |

`Any` 中的声明（Example 3-19）：

```kotlin
open class Any { 
    open operator fun equals(other: Any?): Boolean 
 
    open fun hashCode(): Int 
 
    open fun toString(): String
}
```

> [!note] `equals` / `hashCode` 契约（必须背）
> - `equals` 必须满足：**自反性**（reflexive）、**对称性**（symmetric）、**传递性**（transitive）、**一致性**（consistent），并**妥善处理 null**；
> - `hashCode` 契约：**若两对象 `equals` 相等，则 `hashCode` 必须相同**；
> - **只要覆盖了 `equals`，就必须同时覆盖 `hashCode`**。
> - 注意 `equals` 在 `Any` 里就带 `operator` 修饰符 —— 这解释了 3.5 里那句「除 `equals` 外都要写 `operator`」。

##### Example 3-20：标准库 `KotlinVersion` 的 `equals`（三行范本）

```kotlin
override fun equals(other: Any?): Boolean { 
    if (this === other) return true 
    val otherVersion = (other as? KotlinVersion) ?: return false 
    return this.version == otherVersion.version
}
```

**逐行拆解（这就是本节的核心套路）**：

| 行 | 手法 | 作用 |
|---|---|---|
| 1 | `this === other` | 先查**引用相等**：同一对象直接 `true`，最短路 |
| 2 | `(other as? KotlinVersion) ?: return false` | [[安全转换]] `as?` 转换失败得 `null` → [[Elvis 运算符]] `?:` **提前 return false**（类型不同必然不等价） |
| 3 | `this.version == otherVersion.version` | 最后逐字段比较（这里用 `==`，即递归走 `equals`） |

> [!tip] 一句话记忆
> **三行覆盖所有必需情况**：同一 → true；类型不对 → false；否则比字段。
> 配套的 `hashCode` 极简：`override fun hashCode(): Int = version`

> [!warning] 易错点：`?: return false` 的写法
> Elvis 右侧写 `return` 是合法且常用的：因为 `return` 的类型是 `Nothing`（见 3.9），所以整个表达式的类型仍能被推断为 `KotlinVersion`。**这正是 `Nothing` 是「所有类型的子类型」的直接应用。**

##### Example 3-21：手写 `Customer.equals` + `hashCode`

```kotlin
class Customer(val name: String) { 
 
    override fun equals(other: Any?): Boolean { 
        if (this === other) return true 
        val otherCustomer = (other as? Customer) ?: return false 
        return this.name == otherCustomer.name 
    } 
 
    override fun hashCode() = name.hashCode()
}
```

##### Example 3-22：IntelliJ IDEA 自动生成版（Ultimate 2019.2）

```kotlin
class Customer(val name: String) { 
    override fun equals(other: Any?): Boolean { 
        if (this === other) return true 
        if (javaClass != other?.javaClass) return false 
 
        other as Customer 
 
        if (name != other.name) return false 
 
        return true 
    } 
 
    override fun hashCode(): Int { 
        return name.hashCode() 
    }
}
```

| 对比 | 手写版（3-21） | IDEA 生成版（3-22） |
|---|---|---|
| 类型检查 | `as?` + `?: return false` | 先比 `javaClass`，再用 `as` **强制转换** |
| 转换后用法 | `as?` 的结果已是目标类型 | 依赖 `as` 之后的 **[[智能转换]]**（smart cast） |
| 风格 | 简洁（3 行） | 啰嗦（verbose），但**本质等价** |

> [!note] 原文结论
> IDEA 生成版与手写版"essentially equivalent，only a bit more verbose"。
> 另外记住：**data class 有自己的自动生成实现**（3.3），但即便如此，手写也很容易。

**See also**：data class 见 Recipe 3.3；`KotlinVersion` 类见 Recipe 11.1。

---

#### 3.8 Creating a Singleton（p89）

> [!note] 问题（Problem）
> 你要保证某个类**只有一个实例**可用。

**解法（Solution）**：用 `object` 关键字代替 `class`。

##### Singleton 设计模式（Java 视角）

标准做法两步：
1. 把所有构造函数声明为 `private`；
2. 提供**静态工厂方法**返回该类的引用，必要时才实例化。

> [!warning] 争议（原文观点）
> Singleton 是**有争议的**模式 —— 有时其实用少量实例就够了，却被强行做成单例。但它仍是 GoF《Design Patterns》（Erich Gamma 等，Addison-Wesley Professional）里的基础模式之一，在特定场景下很有用。

##### Example 3-23 / 3-24：Java 标准库里的单例 —— `Runtime`

```kotlin
fun main() { 
    val processors = Runtime.getRuntime().availableProcessors() 
    println(processors)
}
```

```java
public class Runtime { 
    private static final Runtime currentRuntime = new Runtime(); 
 
    public static Runtime getRuntime() { 
        return currentRuntime; 
    } 
 
    /** Don't let anyone else instantiate this class */ 
    private Runtime() {} 
 
// ...
}
```

| 手法 | 代码体现 |
|---|---|
| 私有静态 final 实例，**饿汉式**实例化 | `private static final Runtime currentRuntime = new Runtime();` |
| 唯一构造函数私有 | `private Runtime() {}` |
| 静态工厂方法 | `getRuntime()` |

##### Example 3-25：Kotlin 的单例 —— object declaration

```kotlin
object MySingleton { 
    val myProperty = 3 
 
    fun myFunction() = "Hello"
}
```

##### Example 3-26：反编译后的字节码（看清真相）

```java
public final class MySingleton {
   private static final int myProperty = 3;
   public static final MySingleton INSTANCE; 
   private MySingleton() {                   
   }
   public final int getMyProperty() {
      return myProperty;
   }
   public final void myFunction() {
      return "Hello";
   }
   static {
      MySingleton var0 = new MySingleton();  
      INSTANCE = var0;
      myProperty = 3;
   }
}
```

| 代码标记 | 说明 |
|---|---|
| `public static final MySingleton INSTANCE` | 生成的 `INSTANCE` 属性 |
| `private MySingleton() {}` | 私有构造函数 |
| `static { ... }` | **饿汉式**实例化单例（在静态块里 `new` + 初始化属性） |

> [!note] 关键结论
> 属性和类本身都在**静态块（static block）**里初始化；成员函数与属性在反编译的 Java 里变成 `static final` 方法与字段，外加必要的 getter。

> [!warning] 原文 / 反编译代码的明显笔误（不替原文圆过去）
> Example 3-26 中 `public final void myFunction() { return "Hello"; }` —— **返回类型写成了 `void`，方法体却有 `return "Hello";`**，两者不可能同时成立。Kotlin 侧 `fun myFunction() = "Hello"` 返回 `String`，因此反编译结果的正确形式应为 `public final String myFunction()`。此处按原文照录并显式标注矛盾。

##### 从 Kotlin 与 Java 分别访问

```kotlin
MySingleton.myFunction()
MySingleton.myProperty
```

```java
MySingleton.INSTANCE.myFunction();
MySingleton.INSTANCE.getMyProperty();
```

> [!note] 关键考点：Java 侧必须走 `INSTANCE`
> 从 Java 访问单例要用生成的 `INSTANCE` 属性（这是 Kotlin→Java 互操作的高频考点）。

##### 局限：`object` 不能有构造函数

场景：数据库连接池天然是单例，**池的初始大小**是合理入参。但 **Kotlin 的 `object` 不能有构造函数**，因此没法简单地给它传参。

> [!info] 延伸阅读（原文 NOTE）
> Christophe Beyls 的博文 **"Kotlin Singletons with Argument"** 讨论了基于 Kotlin 标准库 `lazy` 委托实现来传参的做法；文章还涉及用**双重检查锁定（double-checked locking）**与 `@Volatile` 保证单例实例化的**线程安全**。详见原文。

---

#### 3.9 Much Ado About Nothing（p93）

> [!note] 问题（Problem）
> 你想**地道地（idiomatically）**使用 `Nothing` 类。

**解法（Solution）**：当函数**永不返回**时，用 `Nothing`。

> [!tip] 原文梗（帮助记忆）
> 原文开篇引《权力的游戏》耶哥蕊特对琼恩·雪诺的名言改编："You know Nothing, Jon Snow." —— 「你什么都不懂 / 你懂 `Nothing`」的双关。

##### `Nothing` 的全部实现（Example 3-29）

```kotlin
package kotlin 
 
public class Nothing private constructor()
```

| 事实 | 推论 |
|---|---|
| 构造函数是 `private` | 类外**不能**实例化 |
| 类内也没实例化 | 因此 **不存在任何 `Nothing` 的实例** |
| 官方文档表述 | "you can use Nothing to represent a value that **never exists**"（表示**永不存在的值**） |

##### 场景 1：函数体只有 `throw`（Example 3-30）

```kotlin
fun doNothing(): Nothing = throw Exception("Nothing at all")
```

- 返回类型**必须显式声明**；
- 因为方法**永不返回**（改为抛异常），返回类型就是 `Nothing`。

> [!warning] 易错点：Java 开发者的最大困惑点
> **Java 里方法抛异常，返回类型不变**（异常处理完全在正常执行流之外）；**Kotlin 的类型系统要求不同** —— 抛异常的函数返回类型是 `Nothing`，且必须写出来（在函数体内只有 throw 的场景下）。

##### 场景 2：把变量赋值为 `null` 且不写显式类型（Example 3-31）

```kotlin
val x = null
```

`x` 的类型被推断为 **`Nothing?`**：显然可空（赋的就是 `null`），且编译器**没有其它信息**可用。

##### 关键性质：`Nothing` 是**所有类型的子类型**

**为什么必须如此？** 看 Example 3-32：

```kotlin
val x = if (Random.nextBoolean()) "true" else throw Exception("nope")
```

| 分支 | 类型 |
|---|---|
| `if` 分支 | `String`（或 `Comparable<String>` / `CharSequence` / `Serializable` / `Any`） |
| `else` 分支 | `throw` → **`Nothing`** |
| 合并结果 | 因为 `Nothing` 是**任何类型的子类型**，"与"上任何其它类型，结果就是**那个其它类型** → `x: String` |

> [!note] 原文表述
> "performing a Boolean 'and' with it and any other type is the other type" —— `Nothing` 与其它类型做「与」运算，结果就是那个其它类型。

##### 场景 3：`when` 穷尽性（exhaustiveness）—— 最实用

```kotlin
for (n in 1..10) { 
    val x = when (n % 3) { 
        0 -> "$n % 3 == 0" 
        1 -> "$n % 3 == 1" 
        2 -> "$n % 3 == 2" 
        else -> throw Exception("Houston, we have a problem...") 
    } 
    assertTrue(x is string)
}
```

| 要点 | 说明 |
|---|---|
| 数学事实 | 任何数除以 3 的余数只能是 `0`、`1`、`2` |
| 编译器不知道这件事 | `when` **返回值**，因此编译器要求它是**穷尽的（exhaustive）**，必须有 `else` |
| `else` 分支 | 理论上永不发生 → 抛异常最合适 |
| 类型推断 | 抛异常的返回类型是 `Nothing`，而 `String` 与 `Nothing` 的公共超类型是 `String` → **`x` 的类型是 `String`** |

> [!warning] 语料 / 原文笔误标注
> Example 3-33 末行语料为 `assertTrue(x is string)`（小写 `string`）。按上下文与 Kotlin 语法，此处应为 **`assertTrue(x is String)`**（大写 `String` 类型）。疑为 PDF 抽取 / OCR 大小写丢失，代码按原文照录，此处显式标注。
> 另：原文在解释类型推断时写作 "since String is String"（原文如此，语义应为「`String` 与 `Nothing` 合并仍是 `String`」），亦为原文笔误。

> [!note] `TODO()` 与 `Nothing`（原文 NOTE）
> `TODO` 函数（Recipe 11.9）**返回 `Nothing`**，这很合理 —— 因为它的实现就是抛 `NotImplementedError`。
> 这也是日常最常用到 `Nothing` 的地方：用 `TODO()` 占位，编译器不会因类型不匹配报错。

> [!tip] 一句话总结
> `Nothing` 容易让人困惑，但**一旦知道它的用例（永不返回 / 抛异常 / 穷尽 `when` 的 `else` / `TODO()`），放在上下文里就讲得通了**。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. `const` 和 `val` 的本质区别是什么？`const` 是关键字还是修饰符？为什么必须写 `const val` 而不能写 `const x = 1`？
> 2. 写出 `const val` 的**四条**硬约束（位置 / 类型 / getter / 赋值位置）。
> 3. 构造参数 `_priority`（不带 `val`）和属性 `priority` 的区别？`var priority = validPriority(_priority)` 会不会走自定义 setter？
> 4. 属性的完整语法是什么？哪一部分可以省略？构造函数里声明的属性有什么特殊要求？
> 5. `field` 标识符能在哪里使用？backing field 的**生成条件**是哪两条？`val isLowPriority get() = priority < 3` 有没有 backing field？
> 6. `data class` 自动生成哪些东西？`copy` 是深拷贝还是浅拷贝？用哪两条断言证明（`===` 的结果分别是什么）？
> 7. 不想让某个属性参与 `equals`/`hashCode`/`toString` 生成，该把它写在哪？
> 8. backing property 技巧的结构是什么？手写懒加载 vs `by lazy`，原文如何评价前者？
> 9. `lateinit` 的五条限制（var/val、位置、自定义访问器、可空性、基本类型）。未初始化访问抛什么异常？
> 10. `lateinit` 与 `lazy` 的对照：`var`/`val`、求值时机、能否从外部初始化、适用场景。
> 11. 如何在类内部检查 `lateinit` 属性是否已初始化？（注意是 `::name.isInitialized` 不是 `name.isInitialized`）
> 12. 运算符重载：为什么重载 `equals` 不需要 `operator` 关键字，其它都要？
> 13. `operator fun Double.times(c: Complex)` 存在的意义是什么？说明运算符重载的什么性质？
> 14. 手写 `equals` 的三行套路，逐行说明每一行的作用与用到的运算符。
> 15. `equals` 与 `hashCode` 的契约分别是什么？什么时候必须同时覆盖？
> 16. Kotlin 单例怎么写？从 Java 侧访问要经由什么？反编译后哪一段体现了「饿汉式」？
> 17. `object` 声明的局限是什么？想给单例传参怎么办（原文给了什么线索）？
> 18. `Nothing` 类的完整实现是什么？为什么它没有任何实例？
> 19. `val x = null` 的类型是什么？为什么？
> 20. 为什么「`Nothing` 是所有类型的子类型」这条性质是必需的？举 `if` 分支和 `when` 的 `else` 两个例子说明。
> 21. `TODO()` 为什么返回 `Nothing`？

## 相关笔记

- [[Kotlin]]
- [[data class]]
- [[backing field]]
- [[const]]
- [[lateinit]]
- [[运算符重载]]
- [[扩展函数]]
- [[Elvis 运算符]]
- [[安全转换]]
- [[引用相等]]
- [[智能转换]]
- [[解构声明]]
- [[作用域函数]]
- [[Nothing]]
- [[单例]]
- [[第2章 基础 Kotlin]]
- [[第4章 函数式编程]]
- [[第5章 集合]]
