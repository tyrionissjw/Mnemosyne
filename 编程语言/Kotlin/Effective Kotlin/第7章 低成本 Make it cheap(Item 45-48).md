---
title: "第7章 低成本 Make it cheap（Item 45-48）"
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
pages: "353-403"
status: 精读完成
rating: 核心必复习
source_chars: 55286
---

# 第7章 低成本 Make it cheap（Item 45-48）

> [!info] 单章全览（p353-403）
> 本篇已把原先的上/下半篇合并为一篇：**前半篇 p353-378**，**后半篇 p379-403**。原有小节、代码块、Callout、页码标注与图表索引全部保留。


> [!abstract] 第 7 章开篇主旨 + 本篇主线（p353-378）
> **第 7 章的定位**（p353-354）：如今代码效率常被宽容对待，某种程度上这**是合理的**——**内存便宜，开发者贵**。但如果你的应用跑在**数以百万计的设备**上，它消耗的能源可观，一点点电池优化省下的电**够点亮一座小城**；或者公司在为服务器和运维付大钱，优化能显著省钱；或者应用在小流量下正常、**扩展不上**，在演示/试用那天**直接挂掉**——**客户是会记住这种事的**。
> **但是：过早优化常常弊大于利。** 本章要讲的是 **cheap wins（低成本的胜利）**——几乎不花代价，却能显著提升性能的规则。当它们不够用时，才该上 **profiler** 去优化性能关键部分。
> - 第 7 章 Make it cheap —— **通用**性能建议；
> - 第 8 章 Efficient collection processing —— 专注**集合处理**。
>
> **本篇（p353-378）覆盖两条 Item**：
> 1. **Item 45 避免不必要的对象创建**（p355-369）——创建对象**有时昂贵、永远有成本**。省对象的手段从轻到重：`object declaration` → 带缓存的[[工厂函数]] → [[记忆化]]（memoization）+ 软引用 → **重量对象上提**（out of loop）→ [[延迟初始化]] `by lazy` → 用[[原语类型]]（primitive）避免装箱。
> 2. **Item 46 函数类型参数用 inline**（p370-378）——`inline` 在编译期**把函数体替换到调用处**，并把**函数类型参数的调用也替换成其函数体**。三大收益：**`reified` 得以实现**、**带函数参数的函数更快**、**允许非局部返回**；代价是代码膨胀、不能递归、不能保留引用等（本篇语料在"非局部返回"小节开头截止）。
>
> **一句话记忆**：本章讲的不是"如何极致优化"，而是**那些顺手就能做、代价近乎为零的优化**；判断哪些地方值得深挖，请用 profiler。

> [!tip] 复习路线建议
> - 先记住作者的立场：**可读性与性能冲突时，没有普适答案**，要自己判断组件里什么更重要。
> - Item 45 的核心数字要记：**16 字节最小对象头**、**Int 装箱后多占 5-6 倍空间**、**2.698 ns vs 3.814 ns**、**1000 元素 List 复用 vs 新建 3828.540 ns vs 5322.857 ns**。
> - Item 46 的 benchmark 三组对比是本篇最有说服力的证据：**189 ms vs 447 ms**（无捕获）、**38 ms vs 42 ms**（真实集合处理，~10%）、**30 ms vs 274 ms**（有局部变量捕获，~9 倍）。
> - 文中所有 benchmark 都标注了 **"on my computer / on my machine"**——是**示例机**数据，不是绝对基准。

---

## 本篇结构概览

| 章节 / Item | 主题 | 起始页 | 核心问题 |
|---|---|---|---|
| 第 7 章引言 | Make it cheap 的定位 | p353 | 为什么要讲"低成本优化"？ |
| Item 45 | Avoid unnecessary object creation | p355 | 对象创建的成本是什么？怎么省？ |
| — 45.1 | JVM 的字符串与装箱缓存 | p355 | 什么时候对象会被自动复用？ |
| — 45.2 | Is object creation expensive? | p356 | 包装成对象有哪 3 项成本？ |
| — 45.3 | Object declaration | p358 | 单例怎么省对象？泛型怎么办？ |
| — 45.4 | Factory function with a cache | p359 | 工厂函数如何带缓存/池？ |
| — 45.5 | Memoization（fib 基准） | p360 | 缓存换性能的量化收益？ |
| — 45.6 | 软引用 vs 弱引用 | p361 | 缓存如何不拖垮内存？ |
| — 45.7 | Heavy object lifting | p363 | 重量对象如何上提？ |
| — 45.8 | Lazy initialization | p365 | `by lazy` 的双刃剑？ |
| — 45.9 | Using primitives | p366 | 装箱什么时候必须发生？怎么避免？ |
| — 45.10 | Summary | p369 | 哪些优化该随手做，哪些该跳过？ |
| Item 46 | Use inline modifier for functions with parameters of functional types | p370 | `inline` 到底做了什么？ |
| — 46.1 | inline 的编译期替换 | p370 | 与普通函数调用有何本质区别？ |
| — 46.2 | 三大优势与代价概览 | p371 | 收益清单是什么？ |
| — 46.3 | 优势 1：类型实参可 reified | p371 | [[泛型擦除]]如何被绕过？ |
| — 46.4 | 优势 2：函数类型参数更快 | p373 | 收益有多大？（三组 benchmark） |
| — 46.5 | 优势 3：非局部返回（本篇语料截止处） | p378 | 为什么 non-inline 不允许？ |

---

## 第 7 章引言：Make it cheap（p353-354）

| 观点 | 原文要点 |
|---|---|
| 为什么可以"宽容" | **内存便宜，开发者昂贵**（Memory is cheap and developers are expensive） |
| 为什么又必须优化 | ① 百万设备 ⟹ 能耗可观，电池优化省下的电**够一座小城**；② 服务器与运维成本高；③ 小流量正常、扩展不上，**演示当天崩掉，客户会记住** |
| 但优化很难 | **过早优化常常弊大于利**（Premature optimization often does more harm than good） |
| 本章策略 | 先用 **cheap wins**：成本近乎为零却显著提升性能；不够用再上 **profiler** 优化关键路径 |
| 第 7 vs 第 8 章 | 第 7 章 = 通用性能建议；第 8 章 = **集合处理** |
| 附加价值 | 也会给出**Kotlin 特有**的关键路径优化建议，并**加深你对"性能思维"的理解** |

> [!warning] 作者的免责声明（务必记住）
> 当**可读性与性能发生取舍**时，你必须自己回答：在你开发的这个组件里，**什么更重要**。
> 我（作者）给了一些建议，但**没有普适答案**（there is no universal answer）。

---

## Item 45：避免不必要的对象创建（p355）

> [!abstract] 本 Item 主线
> 对象创建**有时昂贵，而且永远有成本**（Object creation can sometimes be expensive and always costs something）。避免不必要的对象创建可以在**多个层面**进行。

### 45.1 JVM 已经替你做的复用：字符串常量与装箱缓存（p355-356）

**字符串常量**：[[JVM]] 保证**同一个虚拟机**里任何包含**相同字符串字面量**的代码都会**复用同一个字符串对象**⁵⁶：

```kotlin
val str1 = "Lorem ipsum dolor sit amet"
val str2 = "Lorem ipsum dolor sit amet"
print(str1 == str2) // true
print(str1 === str2) // true
```

⁵⁶ 出处：Java Language Specification, Java SE 8 edition, 3.10.5

**装箱基本类型（Integer / Long）**：小数值也会被复用——**Integer Cache 默认缓存 -128 到 127**：

```kotlin
val i1: Int? = 1
val i2: Int? = 1
print(i1 == i2) // true
print(i1 === i2) // true, because i2 was taken from cache
```

**超出缓存范围就是不同对象**：

```kotlin
val j1: Int? = 1234
val j2: Int? = 1234
print(j1 == j2) // true
print(j1 === j2) // false
```

> [!note] 为什么这里要写成 `Int?`
> 用**可空类型**是为了**强制**底层使用 `Integer` 而不是 `int`。
> **`Int` 一般被编译成原语 `int`**；但一旦**变成可空**，或**被当作类型实参（type argument）**，`Integer` 就会上场——因为**原语不能为 null，也不能用作类型实参**。

### 45.2 对象创建到底贵在哪？三项成本（p356-357）

把东西**包进对象**有 **3 部分成本**：

| # | 成本 | 具体数字 |
|---|---|---|
| 1 | **额外占用空间** | 现代 64 位 JDK：对象有 **12 字节头**，补齐到 8 的倍数 ⟹ **最小对象 16 字节**；32 位 JVM：开销 **8 字节**。此外**对象引用本身也占空间**：32 位平台 / 64 位且 `-Xmx ≤ 32G` 时通常 **4 字节**；超过 32Gb（`-Xmx32G`）时 **8 字节**。 |
| 2 | **访问需要额外函数调用** | 元素被封装后，访问多一次函数调用。单次很便宜，但在**海量对象**上会累积。 |
| 3 | **对象需要被创建** | 要分配内存、创建引用等。同样单次极小，但会累积。 |

> [!warning] Int 装箱的空间账（本书最重要的一个量化结论）
> `Int` 作为**原语只占 4 字节**；作为**包装类型**在如今主流的 64 位 JDK 上需要 **16 字节**（4 字节数据 + 12 字节头，补齐到 16）**外加**引用本身 **4 或 8 字节**。
> **最终多占 5 到 6 倍空间**⁵⁷。
> ⁵⁷ 想测量 JVM 对象上具体字段的大小，用 **Java Object Layout** 工具。

> [!note] 关于成本 2 的取舍提醒
> 作者明确说：**不要因此限制封装**（Do not limit encapsulation）。只在**性能关键部分**避免创建不必要的对象。

**Benchmark（JMH 风格，`Blackhole` 防止被优化掉）**：

```kotlin
class A
private val a = A()

// Benchmark result: 2.698 ns/op
fun accessA(blackhole: Blackhole) {
    blackhole.consume(a)
}

// Benchmark result: 3.814 ns/op
fun createA(blackhole: Blackhole) {
    blackhole.consume(A())
}

// Benchmark result: 3828.540 ns/op
fun createListAccessA(blackhole: Blackhole) {
    blackhole.consume(List(1000) { a })
}

// Benchmark result: 5322.857 ns/op
fun createListCreateA(blackhole: Blackhole) {
    blackhole.consume(List(1000) { A() })
}
```

| 对比 | 结果 | 结论 |
|---|---|---|
| 访问已有对象 vs 新建 | **2.698 ns/op** vs **3.814 ns/op** | 单次创建约贵 1.1 ns |
| 建 1000 元素 List：**复用** vs **每个都新建** | **3828.540 ns/op** vs **5322.857 ns/op** | 1000 次创建多花约 1.5 μs（约 +39%） |

> [!note] 消除 vs 复用的区别
> **消除**对象 ⟹ 三项成本**全都**省掉；**复用**对象 ⟹ 省掉第 1 项（空间）和第 3 项（创建），**第 2 项（访问的额外调用）还在**。

### 45.3 手段 1：object declaration（对象声明 / 单例）（p358-359）

以**链表**为例。链表要么为空，要么是一个"含元素并指向剩余部分"的节点：

```kotlin
sealed class LinkedList<T>

class Node<T>(
    val head: T,
    val tail: LinkedList<T>
): LinkedList<T>()

class Empty<T>: LinkedList<T>()

// Usage
val list: LinkedList<Int> =
    Node(1, Node(2, Node(3, Empty())))

val list2: LinkedList<String> =
    Node("A", Node("B", Empty()))
```

**问题**：每建一个链表就要 new 一个 `Empty`。

**障碍**：泛型类型实参该填什么？我们希望这个空链表是**所有链表的子类型**。

**解法**：让它成为 `LinkedList<Nothing>`——`[[Nothing]]` 是**所有类型的子类型**，所以只要链表是**协变**的（`out` 修饰符），`LinkedList<Nothing>` 就是**每一个 `LinkedList` 的子类型**。这里让类型实参协变**确实合理**，因为链表是**不可变的**，且该类型只用在 **out 位置**（Item 24: Consider variance for generic types）。

```kotlin
sealed class LinkedList<out T>

class Node<out T>(
    val head: T,
    val tail: LinkedList<T>
) : LinkedList<T>()

object Empty : LinkedList<Nothing>()

// Usage
val list: LinkedList<Int> =
    Node(1, Node(2, Node(3, Empty)))

val list2: LinkedList<String> =
    Node("A", Node("B", Empty))
```

> [!warning] 只用于不可变对象
> 这是个常用技巧，尤其在定义**不可变 sealed class** 时。
> **不可变**是前提——对**可变**对象这么用会导致**与共享状态管理相关的、微妙且难查**的 bug。
> 通用规则：**可变对象不应该被缓存**（Item 1: Limit mutability）。

### 45.4 手段 2：带缓存的工厂函数（p359-360）

**每次用构造函数 ⟹ 一定得到新对象；工厂函数则不一定**，因为工厂函数**可以带缓存**。

| 缓存形态 | 例子 | 适用 |
|---|---|---|
| **永远返回同一个对象** | stdlib 的 `emptyList`：`fun <T> emptyList(): List<T> = EmptyList` | 唯一实例即可 |
| **对象池** | 协程库 `Dispatchers.Default` 的**线程池**（每次取一个空闲的）；**数据库连接池** | 创建很重、且**同时**需要几个**可变**对象 |
| **带参数的缓存（map）** | 见下 | 按 key 缓存 |

```kotlin
private val connections: MutableMap<String, Connection> =
    mutableMapOf<String, Connection>()

fun getConnection(host: String) =
    connections.getOrPut(host) { createConnection(host) }
```

### 45.5 手段 3：记忆化（memoization）与它的量化收益（p360-361）

缓存可用于**所有纯函数**，这种用法叫 **memoization**。按定义递归计算 Fibonacci：

```kotlin
private val FIB_CACHE: MutableMap<Int, BigInteger> =
    mutableMapOf<Int, BigInteger>()

fun fib(n: Int): BigInteger = FIB_CACHE.getOrPut(n) {
    if (n <= 1) BigInteger.ONE else fib(n - 1) + fib(n - 2)
}
```

对照的**迭代版**实现：

```kotlin
fun fibIter(n: Int): BigInteger {
    if(n <= 1) return BigInteger.ONE
    var p = BigInteger.ONE
    var pp = BigInteger.ONE
    for (i in 2..n) {
        val temp = p + pp
        pp = p
        p = temp
    }
    return p
}
```

> [!info] 建议复习原书图表：第 360-361 页 - `fibIter` / `fib (first)` / `fib (later)` 耗时对比表
> 核心结论：**记忆化是"第一次慢、之后近乎瞬时"的换空间换时间**，且首次调用的额外开销来自"查缓存 + 写缓存"。

| 实现 | n = 100 | n = 200 | n = 300 | n = 400 |
|---|---|---|---|---|
| `fibIter` | 1997 ns | 5234 ns | 7008 ns | 9727 ns |
| `fib`（首次） | 4413 ns | 9815 ns | 15484 ns | 22205 ns |
| `fib`（之后） | 8 ns | 8 ns | 8 ns | 8 ns |

**读表**：

- 首次调用**比**经典迭代版**慢**（n=100 时 4413 vs 1997，约 2.2 倍）——多出的是**查缓存 + 写缓存**的开销；
- 一旦算过，取结果**近乎瞬时（8 ns）**，且**与 n 无关**。

> [!warning] 缓存的代价：GC 分不清"缓存"和"将来可能还要用的静态字段"
> 我们保留并使用了**更多内存**（Map 得存着）。如果能在某个时点被清理掉还好——但请注意：**对垃圾回收器（GC）来说，一个缓存和任何其它"将来可能还需要"的静态字段没有区别**。它会**尽可能久地持有这些数据**，即使我们再也不调用 `fib`。
> 没人希望"从性能问题**转移到**内存不足问题"。

### 45.6 软引用 vs 弱引用：让缓存可被回收（p361-363）

| 引用类型 | 语义 | 适合 |
|---|---|---|
| **弱引用 Weak** | **不阻止** GC 清理该值；一旦没有其它引用（变量）在使用它，值就会被清掉 | 一般用途 |
| **软引用 Soft** | 同样**不保证**不被 GC 清理，但在**多数 JVM 实现**中，**除非内存吃紧，否则不会被清理** | **实现缓存的完美选择** |

**软引用委托**（详情见 Item 21: Use property delegation to extract common property patterns）：按需创建 map，但**不妨碍** GC 在内存紧张时回收它（**完整实现还应包含线程同步**）：

```kotlin
private val FIB_CACHE: MutableMap<Int, BigInteger> by
    SoftReferenceDelegate { mutableMapOf<Int, BigInteger>() }

fun fib(n: Int): BigInteger = FIB_CACHE.getOrPut(n) {
    if (n <= 1) BigInteger.ONE else fib(n - 1) + fib(n - 2)
}

class SoftReferenceDelegate<T: Any>(
    val initialization: ()->T
) {
    private var reference: SoftReference<T>? = null

    operator fun getValue(
        thisRef: Any?,
        property: KProperty<*>
    ): T {
        val stored = reference?.get()
        if (stored != null) return stored
        val new = initialization()
        reference = SoftReference(new)
        return new
    }
}
```

> [!note] Item 45 关于缓存的落点
> **设计一个好的缓存并不容易**。归根结底，缓存**永远是一种取舍：用内存换性能**。记住这一点，**明智地使用缓存**。

### 45.7 手段 4：重量对象上提（heavy object lifting）（p363-364）

非常有用的技巧：**把重量级对象提升到外层作用域**。

**反例** —— 对 `Iterable` 的**每个元素**都要重新求一次最大值：

```kotlin
fun <T: Comparable<T>> Iterable<T>.countMax(): Int =
    count { it == this.max() }
```

**正例** —— 把最大值提到 `countMax` 函数层级：

```kotlin
fun <T: Comparable<T>> Iterable<T>.countMax(): Int {
    val max = this.max()
    return count { it == max }
}
```

> [!note] 一石二鸟
> 不只是性能（不必每次迭代都扫一遍 receiver）；**可读性也更好**——提取出来后一眼就能看出 `max` 是在**扩展 receiver** 上调用的、**全程是同一个值**。

**Regex 的例子**（更典型）：

```kotlin
fun String.isValidIpAddress(): Boolean {
    return this.matches("\\A(?:(?:25[0-5]|2[0-4][0-9]
    |[01]?[0-9][0-9]?)\\.){3}(?:25[0-5]|2[0-4][0-9]|[01]
    ?[0-9][0-9]?)\\z".toRegex())
}

// Usage
print("5.173.80.254".isValidIpAddress()) // true
```

**问题**：**每次**调用都要**重建 `Regex` 对象**，而**正则模式编译是复杂操作**。

**改法 1：上提到顶层**：

```kotlin
private val IS_VALID_EMAIL_REGEX = "\\A(?:(?:25[0-5]
|2[0-4][0-9]|[01]?[0-9][0-9]?)\\.){3}(?:25[0-5]|2[0-4]
[0-9]|[01]?[0-9][0-9]?)\\z".toRegex()

fun String.isValidIpAddress(): Boolean =
    matches(IS_VALID_EMAIL_REGEX)
```

**改法 2：懒初始化**（当函数与其它函数同处一个文件、不想没用到就创建对象时）：

```kotlin
private val IS_VALID_EMAIL_REGEX by lazy {
    "\\A(?:(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\\.)
    {3}(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\\z".toRegex()
}
```

> [!warning] 原文命名瑕疵（如实标注）
> 这个常量的名字是 `IS_VALID_EMAIL_REGEX`（EMAIL），但它校验的是 **IP 地址**（函数名 `isValidIpAddress`）。**原文命名不一致**，此处按原样保留。

### 45.8 手段 5：延迟初始化（lazy initialization）（p365-366）

创建重对象时，**延迟创建**通常更好。假设 `A` 需要 `B`、`C`、`D` 三个重对象：

```kotlin
class A {
    val b = B()
    val c = C()
    val d = D()

    //...
}
```

**问题**：创建 `A` 会非常重——要依次创建 `B`、`C`、`D` 再执行自己的构造体，**重对象的创建开销会累加**。

**改法**：

```kotlin
class A {
    val b by lazy { B() }
    val c by lazy { C() }
    val d by lazy { D() }

    //...
}
```

每个对象在**首次使用前**才初始化 ⟹ 创建开销被**摊开（spread）**而不是**累加（accumulated）**。

> [!warning] 这是一把双刃剑（本书明确提醒）
> 可能存在这样的场景：对象创建很重，但**你要求方法尽可能快**。
> 假设 `A` 是后端应用里响应 HTTP 调用的 controller：应用**启动很快**，但**第一次调用**要等所有重对象初始化完 ⟹ **首个请求的响应时间明显变长**，而且**不管你的应用跑了多久，这个问题依然存在**。
> 这也不是我们期望的行为；而且它**可能污染你的性能测试结果**。

### 45.9 手段 6：使用原语类型（p366-368）

[[JVM]] 内置了表示数字、字符等基础元素的**原语（primitive）**类型，Kotlin/JVM 编译器**在一切可能的地方**使用它们。但有两类情况**必须**用包装类：

1. **操作可空类型时**（原语不能为 null）；
2. **把类型用作泛型实参时**。

| Kotlin type | Java type |
|---|---|
| `Int` | `int` |
| `Int?` | `Integer` |
| `List<Int>` | `List<Integer>` |

**何时值得做这个优化**：

- 主要在 **Kotlin/JVM** 和**某些 Kotlin/Native 变体**上有意义；在 **Kotlin/JS 上完全没意义**；
- 只有在**对数字的操作被重复非常多次**时才值得；
- 原语和包装类型的**单次访问都相对很快**，差异体现在**非常大的集合**（见 Item 51: Consider Arrays with primitives for performance critical processing）或**对同一对象的高强度操作**上；
- **强制改造可能降低可读性** ⟹ 作者建议**只在性能关键部分和库中**做；**用 profiler 找出哪里是关键**。

**案例：实现 `maxOrNull`，只遍历一次**。

朴素版：

```kotlin
fun Iterable<Int>.maxOrNull(): Int? {
    var max: Int? = null
    for (i in this) {
        max = if(i > (max ?: Int.MIN_VALUE)) i else max
    }
    return max
}
```

**两个严重缺点**：

1. **每一步**都要用 Elvis 运算符；
2. 用了**可空值** ⟹ JVM 底层是 `Integer` 而不是 `int`。

**用 while 循环重写**：

```kotlin
fun Iterable<Int>.maxOrNull(): Int? {
    val iterator = iterator()
    if (!iterator.hasNext()) return null
    var max: Int = iterator.next()
    while (iterator.hasNext()) {
        val e = iterator.next()
        if (max < e) max = e
    }
    return max
}
```

> [!info] 实测数据（原文：1 到 1000 万元素的集合，作者的机器）
> 优化版 **289 ms**，前一个版本 **518 ms** —— **快了将近 2 倍**。
> 但作者同时强调：这是**为展示差异而设计的极端案例**，在**非性能关键**代码中这种优化**很少是合理的**。不过**如果你在实现 Kotlin 标准库，那么一切都是性能关键的**——所以 stdlib 选了第二种写法：

```kotlin
/**
 * Returns the largest element or `null` if there are
 * no elements.
 */
public fun <T : Comparable<T>> Iterable<T>.max(): T? {
    val iterator = iterator()
    if (!iterator.hasNext()) return null
    var max = iterator.next()
    while (iterator.hasNext()) {
        val e = iterator.next()
        if (max < e) max = e
    }
    return max
}
```

> [!warning] 原文笔误标注
> 前面小节的示例函数名是 `maxOrNull`（返回最大元素或 `null`），而此处给出的 stdlib 原实现函数名是 **`max`**，文档注释却写着 "Returns the largest element or `null` if there are no elements"。
> **原文此处函数命名/版本不一致**（Kotlin 早期 stdlib `max()` 后来才改名为 `maxOrNull()`），此处按原样保留。

### 45.10 Item 45 总结（p369）

| 分类 | 具体手段 | 是否该随手做 |
|---|---|---|
| **可读性代价低 ⟹ 自由使用** | 把重量对象**提出循环/函数** | ✅ 一般总是好主意；顺带可以给对象**命名**，可读性更好 |
| **较难 / 改动较大 ⟹ 可以跳过** | 大规模改造成原语类型、复杂缓存 | ❌ 除非项目有规范，或你在写**可能被任意方式使用**的库 |
| **通用原则** | **避免过早优化**（premature optimization） | — |
| **关键路径** | 用 profiler 定位后再优化 | — |

---

## Item 46：给带函数类型参数的函数加 inline 修饰符（p370）

> [!abstract] 本 Item 主线
> 你可能注意过：**Kotlin stdlib 里几乎所有高阶函数都带 `inline`**。为什么？
> `inline` 做的事是：**编译期把所有对这个函数的使用替换成它的函数体**，并且**把函数参数的调用也替换成那些函数的函数体**。

### 46.1 inline 在编译期做了什么（p370-371）

stdlib 的 `repeat`：

```kotlin
inline fun repeat(times: Int, action: (Int) -> Unit) {
    for (index in 0 until times) {
        action(index)
    }
}
```

调用：

```kotlin
repeat(10) {
    print(it)
}
```

编译期被替换为：

```kotlin
for (index in 0 until 10) {
    print(index)
}
```

> [!note] 与普通函数调用的本质区别
> **普通函数**：执行**跳进**函数体 ⟹ 执行各语句 ⟹ **跳回**调用处。
> **`inline` 函数**：**用函数体替换调用**——这是**显著不同**的行为。

### 46.2 三大优势与代价（p371）

**优势**：

1. 类型实参可以 **`reified`**（具体化）；
2. **带函数类型参数的函数，inline 之后更快**；
3. **允许非局部返回（non-local return）**。

**代价**：也存在一些成本（作者随后逐一讨论；本篇语料在讨论到"非局部返回"小节开头处截止，代价部分的详细展开位于后续页）。

### 46.3 优势 1：类型实参可以被 `reified`（p371-373）

**背景 —— [[泛型擦除]]**：

- Java 早期没有泛型，2004 年在 **J2SE 5.0** 才加入；但 **JVM 字节码里至今没有泛型**；
- 因此编译期**泛型类型被擦除**：`List<Int>` 编译成 `List`。

```kotlin
any is List<Int> // Error
any is List<*> // OK
```

同理，也**不能操作类型参数**：

```kotlin
fun <T> printTypeName() {
    print(T::class.simpleName) // ERROR
}
```

**解法 —— `inline` + `reified`**：函数调用被替换成函数体，所以**类型参数的使用可以被类型实参替换**：

```kotlin
inline fun <reified T> printTypeName() {
    print(T::class.simpleName)
}

// Usage
printTypeName<Int>()
// Int
printTypeName<Char>()
// Char
printTypeName<String>() // String
```

编译期实际变成：

```kotlin
print(Int::class.simpleName) // Int
print(Char::class.simpleName) // Char
print(String::class.simpleName) // String
```

**实战用例** —— stdlib 的 `filterIsInstance` 就是用它来筛出特定类型的元素：

```kotlin
class Worker
class Manager

val employees: List<Any> =
    listOf(Worker(), Manager(), Worker())

val workers: List<Worker> =
    employees.filterIsInstance<Worker>()
```

### 46.4 优势 2：带函数类型参数的函数 inline 后更快（p373-378）

#### 46.4.1 一般函数也会略快，但差异通常不明显（p373）

所有函数 inline 后都**略微更快**——不需要跳转执行、不需要跟踪返回栈。所以 stdlib 里**频繁使用的小函数**常常被 inline：

```kotlin
inline fun print(message: Any?) {
    System.out.print(message)
}
```

> [!info] 建议复习原书图表：第 373 页 - IntelliJ 的 inline 警告截图
> 核心结论：**当函数没有函数类型参数时，inline 带来的性能差异"极可能微不足道"**，所以 IntelliJ 会给出"预计性能影响微乎其微"的警告——这正是这条警告存在的原因。（该页含图，语料未见图注文字。）

#### 46.4.2 为什么函数作为对象会有开销（p373-375）

用函数字面量创建的这类对象**必须被某种方式持有**：

| 平台 | 处理 |
|---|---|
| **Kotlin/JS** | 简单——JavaScript 把函数当**一等公民**，要么就是函数，要么就是函数引用 |
| **Kotlin/JVM** | **必须创建对象**：要么是 **JVM 匿名类**，要么是**普通类** |

下面这个 lambda：

```kotlin
val lambda: ()->Unit = {
    // code
}
```

会被编译成一个类。**JVM 匿名类形式**：

```java
// Java
Function0<Unit> lambda = new Function0<Unit>() {
    public Unit invoke() {
        // code
    }
};
```

或**单独文件里的普通类**：

```java
// Java
// Additional class in separate file
public class Test$lambda implements Function0<Unit> {
    public Unit invoke() {
        // code
    }
}

// Usage
Function0 lambda = new Test$lambda()
```

> [!note] 两种编译方式没有显著差异
> 注意**函数类型会被翻译成 `Function0` 类型**——这就是"无参函数类型"在 JVM 上的编译结果。其它函数类型同理：
>
> | Kotlin 函数类型 | JVM 类型 |
> |---|---|
> | `()->Unit` | `Function0<Unit>` |
> | `()->Int` | `Function0<Int>` |
> | `(Int)->Int` | `Function1<Int, Int>` |
> | `(Int, Int)->Int` | `Function2<Int, Int, Int>` |
>
> 这些接口**由 Kotlin 编译器生成**，你**不能在 Kotlin 里显式使用**它们（它们是按需生成的），应该用**函数类型**。
> 但知道"函数类型其实就是接口"会给你打开新思路——比如可以自己实现它：

```kotlin
class OnClickListener: ()->Unit {
    override fun invoke() {
        // ...
    }
}
```

#### 46.4.3 Benchmark ①：无捕获，1 亿次（p375-376）

```kotlin
inline fun repeat(times: Int, action: (Int) -> Unit) {
    for (index in 0 until times) {
        action(index)
    }
}

fun repeatNoinline(times: Int, action: (Int) -> Unit) {
    for (index in 0 until times) {
        action(index)
    }
}
```

```kotlin
@Benchmark
fun nothingInline(blackhole: Blackhole) {
    repeat(100_000_000) {
        blackhole.consume(it)
    }
}

@Benchmark
fun nothingNoninline(blackhole: Blackhole) {
    noinlineRepeat(100_000_000) {
        blackhole.consume(it)
    }
}
```

| 版本 | 平均耗时（作者机器） |
|---|---|
| `nothingInline` | **189 ms** |
| `nothingNoninline` | **447 ms** |

**差异来源**（原文解释）：第一个函数只是遍历数字并调用一个空函数；第二个函数调用一个方法，该方法遍历数字并**调用一个对象**，而这个对象再调用一个空函数。**全部差异就来自多用了那个额外对象**（呼应 Item 45）。

> [!note] 作者的诚实评价
> 这个差异**是可见的，但在真实世界的例子里很少显著**（The difference is visible, but rarely significant in real-life examples）。上面这个是**特意设计**出来放大差异的测试。

#### 46.4.4 Benchmark ②：更典型的真实场景（p376）

场景：**5000 个商品**，求"已购买"的那些的价格之和：

```kotlin
users.filter { it.bought }.sumByDouble { it.price }
```

| 版本 | 平均耗时 |
|---|---|
| `filter` / `sumByDouble` **是 inline**（现状） | **38 ms** |
| 假设它们**不是 inline** | **42 ms** |

> [!note] 怎么读这个 4 ms
> 看起来不多，但这是**每次**用集合处理方法时**约 10% 的差异**（∼10% difference every time when you use methods for collection processing）。

#### 46.4.5 捕获局部变量时差异被放大（p376-377）

**捕获的值也必须被包进某个对象**，而且**每次使用都要通过这个对象**。

```kotlin
var l = 1L
noinlineRepeat(100_000_000) {
    l += it
}
```

non-inline 的 lambda 里**不能直接用局部变量**，所以编译期 `a` 的值被**包进一个引用对象**：

```kotlin
val a = Ref.LongRef()
a.element = 1L
noinlineRepeat(100_000_000) {
    a.element = a.element + it
}
```

> [!warning] 为什么这个差异"更显著"
> 因为这类对象**常常被使用很多次**：**每次调用由函数字面量创建的函数都要用一次**。
> 上面这个例子里 `a` 用了 **2 次**（读 + 写）⟹ 额外对象访问发生 **2 × 100 000 000** 次。

#### 46.4.6 Benchmark ③：有捕获，1 亿次（p377-378）

```kotlin
@Benchmark
// On average 30 ms
fun nothingInline(blackhole: Blackhole) {
    var l = 0L
    repeat(100_000_000) {
        l += it
    }
    blackhole.consume(l)
}

@Benchmark
// On average 274 ms
fun nothingNoninline(blackhole: Blackhole) {
    var l = 0L
    noinlineRepeat(100_000_000) {
        l += it
    }
    blackhole.consume(l)
}
```

| 版本 | 平均耗时 | 相对 |
|---|---|---|
| `nothingInline` | **30 ms** | 1× |
| `nothingNoninline` | **274 ms** | **约 9 倍** |

> [!note] 差异来源与 Item 46 的实践结论
> 差异来自**两个事实的累加效应**：① 函数被编译成**对象**；② **局部变量需要被包装**。这是**显著差异**（a significant difference）。
> 由于**多数情况下我们并不知道一个带函数类型参数的函数会被怎么用**，所以：
> **当我们定义一个功能性参数的函数（尤其是用于集合处理）时，把它做成 `inline` 是良好实践。**
> **这就是为什么 stdlib 中大多数带函数类型参数的扩展函数都是 inline 的。**

> [!warning] 原文命名不一致标注（如实保留）
> 本 Item 中出现了三个相近的名字：stdlib 原函数是 `repeat`；对照实现一处写作 **`repeatNoinline`**（p375），另一处 benchmark 里调用的是 **`noinlineRepeat`**（p376-378）；p378 末尾又出现 **`repeatNoninline`**。
> **原文前后命名不统一**，此处一律按原样保留，不做统一改写。

### 46.5 优势 3：非局部返回（p378，前半段）

> [!note] 分篇遗留说明（内容已在本文档下方续完）
> 前半篇止于 **p378**（`Item 46` 的 "Non-local return is allowed" 小节开头）。该小节只给出了引言：
> 前面定义的 `repeatNoninline` **看起来非常像一个控制结构**——只要把它和 `if`、`for` 循环摆在一起看就很明显：
>
> ```kotlin
> if(value != null) {
>     print(value)
> }
>
> for (i in 1..10) {
>     print(i)
> }
>
> repeatNoninline(10) {
>     print(it)
> }
> ```
>
> **"为什么 non-inline 不允许非局部返回"以及 inline 的代价清单，位于后续页（p379 起），由本篇的第 2 部分（p379-403）承接。**

---

## Item 45 / 46 速查表（p355-378）

| 手段 | 作用 | 代价 / 注意 |
|---|---|---|
| JVM 字符串常量池 / Integer 缓存（-128~127） | 自动复用 | 无需干预；超出范围不复用 |
| `object declaration`（单例） | 复用唯一实例 | 只用于**不可变**对象；泛型用 `Nothing` + `out` 协变 |
| 带缓存的工厂函数 | 复用/池化 | 池化适合**重且可变**的对象 |
| Memoization（`getOrPut`） | 纯函数结果复用 | **用内存换性能**；GC 不会主动清缓存 |
| 软引用缓存 | 内存紧张时可被回收 | 弱引用会被立刻清，软引用才适合缓存 |
| 重量对象上提 | 避免循环内重复计算 | 可读性**同时**变好，应当随手做 |
| `by lazy` | 摊开创建开销 | 首个请求可能变慢；污染性能测试 |
| 用原语类型 | 省 5-6 倍空间 | 可空 / 泛型实参下必然装箱；可读性会下降 |
| `inline` | 省掉函数对象 + 捕获包装 | 无函数参数时收益微不足道（IntelliJ 会警告） |

---

---


> [!abstract] 本篇主线（p379-403，承接本篇（1）p353-378）
> 本篇是第 7 章的收尾，完成三条 Item：
> 1. **Item 46 收尾（p379-385）** —— 上一部分讲到 `inline` 的三大优势，这里补上**第三大优势：非局部返回**，然后系统列出 **`inline` 的三项代价**（不能递归、不能用更严格可见性的元素、**代码膨胀**），最后给出 `crossinline` / `noinline` 两个逃生阀与 Item 46 的总结。
> 2. **Item 47 考虑使用 inline class（p386-394）** —— 不只是函数能被内联，**只持有单个值的对象也可以被替换成那个值**（Kotlin 1.3 作为**实验性**引入）。两大用途：**表示度量单位**、**用类型防止误用**。并特别辨析 **inline class 不能与接口混用**（走接口就不内联）、以及 **`typealias` 并不能提供类型安全**。
> 3. **Item 48 消除过期对象引用（p395-403）** —— 有 GC 不代表可以不管内存。**最重要的一条规则：不要持有已经没用的对象的引用**。从 Android 静态持有 `Activity`（巨大泄漏）到 `Stack.pop()` 只减 `size` 不清数组槽位，再到 `mutableLazy` 里 `initializer` 用完不置 null——层层递进，最后落到 stdlib `SynchronizedLazyImpl` 的官方佐证。
>
> **一句话记忆**：`inline` 是"**用代码体积换运行速度**"，`inline class` 是"**用类型安全且不花钱**"，Item 48 则是"**别把已经没用的引用攥在手里**"——三者共同构成"低成本（make it cheap）"的完整拼图。

> [!tip] 复习路线建议
> - `inline` 的收益和代价**必须成对记忆**：收益是 `reified` / 更快 / 非局部返回；代价是**不能递归**、**不能访问更严格可见性的成员**、**代码指数膨胀**。
> - `printThree` 那一串例子是最好的"代码膨胀"证据：`print` 语句从 1 条 → 3 条 → 9 条 → **27 条**，记住这个 3 的幂次。
> - Item 47 要抓住一个反直觉结论：**inline class 一旦通过接口使用，就不会被内联**——此时它毫无优势。
> - Item 48 的三个泄漏案例按"大小"排列：**Activity（MB 级）→ lambda 捕获 Activity → Stack 数组槽位 / initializer 闭包**。 closure 能捕获很多变量，所以**函数类型字段尤其该及时置 null**。

---

## 后半篇结构概览（p379-403）
| Item / 小节 | 主题 | 起始页 | 核心问题 |
|---|---|---|---|
| Item 46（续） | 非局部返回 | p379 | 为什么 non-inline 不允许 `return`？ |
| Item 46（续） | Costs of inline modifier | p380 | `inline` 的三项代价是什么？ |
| Item 46（续） | `crossinline` / `noinline` | p383 | 无法全量内联时怎么办？ |
| Item 46（续） | Summary | p385 | 哪些场合该用 inline？ |
| — | inline 开销与收益总对比表 | p370-385 | 什么时候该 inline，什么时候不该？ |
| Item 47 | Consider using inline classes | p386 | 单值包装类如何做到零开销？ |
| — 47.1 | 基本用法与编译期替换 | p386 | 它到底被编译成什么？ |
| — 47.2 | Indicate unit of measure | p387 | 如何用类型表达"分钟 / 毫秒"？ |
| — 47.3 | Protect us from type misuse | p390 | ID 类型如何防串用？ |
| — 47.4 | Inline classes and interfaces | p392 | 走接口时还内联吗？ |
| — 47.5 | Typealias | p393 | typealias 能提供类型安全吗？ |
| — 47.6 | Summary | p394 | 什么时候该用 inline class？ |
| Item 48 | Eliminate obsolete object references | p395 | 有 GC 为什么还会泄漏？ |
| — 48.1 | 静态持有 Activity | p395 | 为什么这是巨大泄漏？ |
| — 48.2 | lambda 捕获导致泄漏 | p396 | 捕获引用也算子泄漏吗？ |
| — 48.3 | Stack 的 pop 泄漏 | p396 | 只减 size 有什么后果？ |
| — 48.4 | mutableLazy 改进 | p398 | initializer 用完该做什么？ |
| — 48.5 | stdlib 佐证 | p401 | 官方 lazy 实现怎么做的？ |
| — 48.6 | 通用规则与泄漏来源 | p402 | 缓存 / 弱引用怎么处理？ |
| — 48.7 | 排查工具 | p403 | 怎么找出内存泄漏？ |

---

## Item 46（续）：非局部返回与 inline 的代价（p379）

### 46.5 优势 3：非局部返回（续完，p379）

普通（non-inline）高阶函数**不允许**在 lambda 里 `return`：

```kotlin
fun main() {
    repeatNoinline(10) {
        print(it)
        return // ERROR: Not allowed
    }
}
```

> [!note] 为什么不允许
> 这是**函数字面量被编译成什么**的直接后果：我们的代码位于**另一个类**里，**无法从 `main` 返回**。
> 而当函数字面量**被内联**时就没有这个限制——**代码反正会被放到 `main` 函数里**：

```kotlin
fun main() {
    repeat(10) {
        print(it)
        return // OK
    }
}
```

**收益**：函数可以**看起来、行为上更像控制结构**：

```kotlin
fun getSomeMoney(): Money? {
    repeat(100) {
        val money = searchForMoney()
        if(money != null) return money
    }
    return null
}
```

> [!note] 为什么这一点重要
> `repeat(100) { ... return ... }` 用起来和 `for (i in 1..100) { ... return ... }` 完全一样——这正是 stdlib 把它做成 `inline` 的原因之一。**没有 inline，高阶函数就永远不像控制结构。**

### 46.6 inline 的三项代价（p380-383）

> [!abstract] 立场
> `inline` 是个有用的修饰符，但**不该到处用**（it should not be used everywhere）。

#### 代价 1：inline 函数不能递归（p380）

否则调用替换会**无限进行**下去。

> [!warning] 循环调用特别危险
> **递归调用环（recurrent cycles）尤其危险**，因为**目前 IntelliJ 不会报错**：

```kotlin
inline fun a() { b() }
inline fun b() { c() }
inline fun c() { a() }
```

#### 代价 2：不能使用可见性更严格的元素（p380）

不能在一个 `public inline` 函数里使用 `private` 或 `internal` 的函数或属性。事实上，**inline 函数不能使用任何可见性更严格的东西**：

```kotlin
internal inline fun read() {
    val reader = Reader() // Error
    // ...
}

private class Reader {
    // ...
}
```

> [!note] 这条代价的实际影响
> 正因为如此，**inline 函数无法用来隐藏实现**，所以**它们很少被用在类里**（they are rarely used in classes）。

#### 代价 3：代码膨胀（code growth）（p380-383）

作者用一个刻意设计的例子量化"膨胀有多快"。第一层：

```kotlin
inline fun printThree() {
    print(3)
}
```

调用 3 次，于是加一层：

```kotlin
inline fun threePrintThree() {
    printThree()
    printThree()
    printThree()
}
```

再套两层：

```kotlin
inline fun threeThreePrintThree() {
    threePrintThree()
    threePrintThree()
    threePrintThree()
}

inline fun threeThreeThreePrintThree() {
    threeThreePrintThree()
    threeThreePrintThree()
    threeThreePrintThree()
}
```

**编译后**（前两层）：

```kotlin
inline fun printThree() {
    print(3)
}

inline fun threePrintThree() {
    print(3)
    print(3)
    print(3)
}
```

**后两层被编译成**：

```kotlin
inline fun threeThreePrintThree() {
    print(3)
    print(3)
    print(3)
    print(3)
    print(3)
    print(3)
    print(3)
    print(3)
    print(3)
}

inline fun threeThreeThreePrintThree() {
    print(3)
    print(3)
    print(3)
    print(3)
    print(3)
    print(3)
    print(3)
    print(3)
    print(3)
    print(3)
    print(3)
    print(3)
    print(3)
    print(3)
    print(3)
    print(3)
    print(3)
    print(3)
    print(3)
    print(3)
    print(3)
    print(3)
    print(3)
    print(3)
    print(3)
    print(3)
    print(3)
}
```

> [!info] 建议复习原书图表：第 380-383 页 - `printThree` 系列的代码膨胀演示
> 核心结论：**`print` 语句数量按 3 的幂次爆炸**——`printThree` 1 条 → `threePrintThree` 3 条 → `threeThreePrintThree` 9 条 → `threeThreeThreePrintThree` **27 条**。这是"inline 函数互相调用导致代码指数增长"的直观证据。

> [!warning] 真实项目教训
> 这是个抽象例子，但它展示了 inline 函数的一个大问题：**过度使用时代码增长非常快**。
> 作者说他在**真实项目**中遇到过这个问题。**让太多 inline 函数互相调用是危险的，因为代码可能开始指数级增长。**

### 46.7 逃生阀：`crossinline` 与 `noinline`（p383-384）

有时我们想内联一个函数，但**出于某种原因无法内联它的全部函数类型参数**。这时可以用：

| 修饰符 | 含义 | 何时用 |
|---|---|---|
| **`crossinline`** | 这个函数**应该被内联，但不允许非局部返回** | 当这个函数被用在**另一个不允许非局部返回的作用域**里，例如**另一个没有被内联的 lambda** 中 |
| **`noinline`** | 这个参数**根本不该被内联** | 主要用于**把这个函数当作参数传给另一个非 inline 函数** |

```kotlin
inline fun requestNewToken(
    hasToken: Boolean,
    crossinline onRefresh: ()->Unit,
    noinline onGenerate: ()->Unit
) {
    if (hasToken) {
        httpCall("get-token", onGenerate) // We must use
        // noinline to pass function as an argument to a
        // function that is not inlined
    } else {
        httpCall("refresh-token") {
            onRefresh() // We must use crossinline to
            // inline function in a context where
            // non-local return is not allowed
            onGenerate()
        }
    }
}

fun httpCall(url: String, callback: ()->Unit) {
    /*...*/
}
```

> [!tip] 不用死记
> 知道这两个修饰符的含义就好，**不必强记**——因为 **IntelliJ IDEA 在需要的时候会自动提示**你加上它们。

### 46.8 Item 46 总结（p385）

**主要适用场合**：

1. **使用非常频繁的函数**，如 `print`；
2. **需要把具体化的（reified）类型作为类型实参传入的函数**，如 `filterIsInstance`；
3. **定义带函数类型参数的顶层函数时**，尤其是**辅助函数**——
   - 集合处理函数（`map`、`filter`、`flatMap`、`joinToString`）；
   - **[[作用域函数]]**（`also`、`apply`、`let`）；
   - 顶层工具函数（`repeat`、`run`、`with`）。

> [!warning] 最后的告诫
> 我们**很少**用 inline 函数来**定义 API**；而且要**小心一个 inline 函数调用其它 inline 函数的情况**——记住，**代码增长是会累积的**（code growth accumulates）。

---

## inline 的开销与收益总对比表（p370-385）

> [!abstract] 为什么需要这张表
> `inline` 不是"加了就快"的银弹。收益体现在**三个具体方面**、代价体现在**三个具体方面**，必须对照着看。

### 收益侧（Benefits）

| # | 收益 | 机制 | 量化证据（作者机器） |
|---|---|---|---|
| 1 | **类型实参可 `reified`** | 调用被替换成函数体 ⟹ 类型参数的位置可以被**具体类型实参**替换，绕过[[泛型擦除]] | `printTypeName<Int>()` → `print(Int::class.simpleName)`；`any is List<Int>` 从 Error 变可行 |
| 2 | **带函数类型参数的函数更快** | 省掉：① 把 lambda 编译成 `Function0/1/2...` 对象；② 局部变量捕获时的 `Ref.LongRef` 包装 | 无捕获 1 亿次：**189 ms vs 447 ms**（2.4×）；<br>真实集合处理（5000 商品）：**38 ms vs 42 ms**（~10%）；<br>**有捕获** 1 亿次：**30 ms vs 274 ms**（~9×） |
| 3 | **允许非局部返回** | 代码被放进调用方函数体，所以 `return` 能从外层函数返回 | `repeat(10) { return }` 合法；`repeatNoinline(10) { return }` 编译错误 |
| 附带 | **所有函数都略微更快** | 不需要跳转执行、不需要跟踪返回栈 | 但**无函数参数时差异"极可能微不足道"**，IntelliJ 会给出警告 |

### 代价侧（Costs）

| # | 代价 | 表现 | 规避方式 |
|---|---|---|---|
| 1 | **不能递归** | 否则替换无限进行；**循环调用（a→b→c→a）目前 IntelliJ 不报错** | 不要写递归 inline；警惕调用环 |
| 2 | **不能使用可见性更严格的元素** | `public inline` 里用 `private` / `internal` 成员 → Error | 因此 **inline 无法隐藏实现**，也很少用在类里 |
| 3 | **代码膨胀** | 3 层嵌套 inline 把 1 条 `print(3)` 变成 **27 条**；**互相调用时可能指数级增长** | 别让大量 inline 函数互相调用；别用 inline 定义 API |
| 4 | **部分参数无法内联** | 传给非 inline 函数 / 放在非内联 lambda 中 | 用 `noinline` / `crossinline` |

### 决策速查

| 场景 | 是否 inline | 理由 |
|---|---|---|
| 频繁使用的极小函数（如 `print`） | ✅ | 收益 2 的附带项 |
| 需要 `reified`（如 `filterIsInstance`） | ✅ **必须** | 否则无法实现 |
| 顶层集合处理 / 作用域函数 / 工具函数 | ✅ | 你不知道调用方会怎么用；stdlib 全部这么做 |
| 普通业务函数，无函数类型参数 | ❌ | 差异微不足道，IntelliJ 会警告 |
| 类里的成员函数 / 需要隐藏实现 | ❌ | 代价 2 直接封死 |
| 递归或存在调用环 | ❌ | 编译期/逻辑上不可行 |
| 定义对外 API 且函数体较大 | ⚠️ 谨慎 | 代码膨胀会累积 |

> [!info] 相关图表索引
> - 第 373 页：IntelliJ 的 "Expected performance impact is insignificant" 警告截图 —— 结论：**无函数类型参数时 inline 收益微乎其微**。
> - 第 376 页：`nothingInline` / `nothingNoninline` benchmark（189 ms / 447 ms）—— 结论：**差异全部来自那个额外的函数对象**。
> - 第 377-378 页：带捕获的 benchmark（30 ms / 274 ms）—— 结论：**函数对象 + 局部变量包装的累加效应**，也是"工具函数一律 inline"这条实践的最强证据。

---

## Item 47：考虑使用 inline class（p386）

> [!abstract] 本 Item 主线
> 不只是函数能被内联，**只持有单个值的对象也可以被替换成那个值**。这个能力在 **Kotlin 1.3 作为实验性（experimental）引入**：在**只有一个主构造函数属性**的类前加 `inline` 修饰符。

### 47.1 基本用法与编译期替换（p386-387）

```kotlin
inline class Name(private val value: String) {
    // ...
}
```

这样的类**在一切可能的地方都会被替换成它持有的那个值**：

```kotlin
// Code
val name: Name = Name("Marcin")

// During compilation replaced with code similar to:
val name: String = "Marcin"
```

**它的方法会被求值成静态方法**：

```kotlin
inline class Name(private val value: String) {
    // ...

    fun greet() {
        print("Hello, I am $value")
    }
}

// Code
val name: Name = Name("Marcin")
name.greet()

// During compilation replaced with code similar to:
val name: String = "Marcin"
Name.`greet-impl`(name)
```

> [!note] 核心价值
> 可以用 inline class 给某个类型（如上例的 `String`）**包一层，而没有性能开销**（呼应 Item 45: Avoid unnecessary object creation）。
> 两个特别流行的用途：**① 表示度量单位；② 用类型防止误用**。

### 47.2 用途 1：表示度量单位（p387-390）

**问题**：

```kotlin
interface Timer {
    fun callAfter(time: Int, callback: ()->Unit)
}
```

这个 `time` 是什么单位？毫秒？秒？分钟？**完全不清楚，很容易犯错，而且是严重的错**。

> [!info] 真实案例：火星气候探测者号（Mars Climate Orbiter）
> 它**坠毁在火星大气层**。原因是控制软件由**外部公司**开发，输出的**单位**与 NASA 期望的**不一致**：它输出 **磅力秒（lbf·s）**，而 NASA 期待的是**牛顿秒（N·s）**。
> 任务总成本 **3.276 亿美元（327.6 million USD）**，**完全失败**。
> **结论：度量单位的混淆可能极其昂贵。**

**常见做法（不够好）** —— 把单位写进参数名：

```kotlin
interface Timer {
    fun callAfter(timeMillis: Int, callback: ()->Unit)
}
```

好一些，但**仍有犯错空间**：

- **函数名/参数名在使用处往往不可见**；
- **当类型是"返回"出来的**，这种标注方式更难——下面的 `decideAboutTime` 返回 `Int`，**单位完全没标注**，它可能返回"分钟"，于是定时就错了：

```kotlin
interface User {
    fun decideAboutTime(): Int
    fun wakeUp()
}

interface Timer {
    fun callAfter(timeMillis: Int, callback: ()->Unit)
}

fun setUpUserWakeUpUser(user: User, timer: Timer) {
    val time: Int = user.decideAboutTime()
    timer.callAfter(time) {
        user.wakeUp()
    }
}
```

**把单位塞进函数名**（如 `decideAboutTimeMillis`）？作者评价：**这种解法相当少见**，因为**每次用都要写得更长**，而且**在你不需要知道这层底层信息时也把它摆出来了**。

**正解 —— 引入更严格的类型 + inline class**：

```kotlin
inline class Minutes(val minutes: Int) {
    fun toMillis(): Millis = Millis(minutes * 60 * 1000)
    // ...
}

inline class Millis(val milliseconds: Int) {
    // ...
}

interface User {
    fun decideAboutTime(): Minutes
    fun wakeUp()
}

interface Timer {
    fun callAfter(timeMillis: Millis, callback: ()->Unit)
}

fun setUpUserWakeUpUser(user: User, timer: Timer) {
    val time: Minutes = user.decideAboutTime()
    timer.callAfter(time) { // ERROR: Type mismatch
        user.wakeUp()
    }
}
```

**编译器逼你用正确的类型**：

```kotlin
fun setUpUserWakeUpUser(user: User, timer: Timer) {
    val time = user.decideAboutTime()
    timer.callAfter(time.toMillis()) {
        user.wakeUp()
    }
}
```

> [!note] DSL 化：扩展属性
> 对**公制单位**尤其有用——前端经常混用像素、毫米、dp 等。为了便于创建对象，可以定义 **DSL 式的扩展属性**（也可以把它们写成 `inline` 函数）：

```kotlin
inline val Int.min
    get() = Minutes(this)

inline val Int.ms
    get() = Millis(this)

val timeMin: Minutes = 10.min
```

### 47.3 用途 2：防止类型误用（p390-392）

**问题场景**：SQL 数据库里我们常用 ID 标识元素，而**所有 ID 都只是数字**：

```kotlin
@Entity(tableName = "grades")
class Grades(
    @ColumnInfo(name = "studentId")
    val studentId: Int,
    @ColumnInfo(name = "teacherId")
    val teacherId: Int,
    @ColumnInfo(name = "schoolId")
    val schoolId: Int,
    // ...
)
```

**问题**：这些 id **极易被互相误用**，而**类型系统完全保护不了我们**，因为**它们都是 `Int`**。

**解法 —— 把每个整数包进各自的 inline class**：

```kotlin
inline class StudentId(val studentId: Int)
inline class TeacherId(val teacherId: Int)
inline class SchoolId(val studentId: Int)

@Entity(tableName = "grades")
class Grades(
    @ColumnInfo(name = "studentId")
    val studentId: StudentId,
    @ColumnInfo(name = "teacherId")
    val teacherId: TeacherId,
    @ColumnInfo(name = "schoolId")
    val schoolId: SchoolId,
    // ...
)
```

> [!warning] 原文笔误标注（如实保留）
> 上面 `inline class SchoolId(val studentId: Int)` 的属性名写的是 **`studentId`**，而不是 `schoolId`。**原文此处命名不一致**，此处按原样保留，不做改写。

> [!note] 双重收益
> 现在这些 id 的使用是**安全的**；同时**数据库仍会被正确生成**，因为**编译期这些类型都会被替换回 `Int`**。
> 就这样，inline class 让我们**在以前不可能引入类型的地方引入了类型**，从而**在没有任何性能开销的前提下获得更安全的代码**。

### 47.4 inline class 与接口：走接口就不内联（p392）

inline class 和其它类一样**可以实现接口**。接口可以让我们"以任意单位"传递时间：

```kotlin
interface TimeUnit {
    val millis: Long
}

inline class Minutes(val minutes: Long): TimeUnit {
    override val millis: Long get() = minutes * 60 * 1000
    // ...
}

inline class Millis(val milliseconds: Long): TimeUnit {
    override val millis: Long get() = milliseconds
}

fun setUpTimer(time: TimeUnit) {
    val millis = time.millis
    //...
}

setUpTimer(Minutes(123))
setUpTimer(Millis(456789))
```

> [!warning] 关键陷阱（本 Item 最重要的反直觉结论）
> **当一个对象通过接口被使用时，它无法被内联。**
> 因此在上面的例子里**使用 inline class 没有任何优势**——因为为了"通过接口呈现一个类型"，**包装对象必须被真正创建出来**。
> **当我们通过接口来呈现 inline class 时，这些类不会被内联。**
>
> 复习判据：`setUpTimer(Minutes(123))` 这里 `Minutes(123)` 被向上转型成 `TimeUnit` ⟹ **装箱发生** ⟹ inline class 的零开销优势**荡然无存**。

### 47.5 typealias 不能提供类型安全（p393-394）

`typealias` 只是**给类型另起一个名字**：

```kotlin
typealias NewName = Int
val n: NewName = 10
```

给类型命名很有用，**尤其是处理又长又重复的类型时**。常见实践是给重复出现的函数类型命名：

```kotlin
typealias ClickListener =
    (view: View, event: Event) -> Unit

class View {
    fun addClickListener(listener: ClickListener) {}
    fun removeClickListener(listener: ClickListener) {}
    //...
}
```

> [!warning] typealias **完全不提供**防误用保护
> 它**只是给类型加了个新名字**。如果我们把 `Int` 同时命名为 `Millis` 和 `Seconds`，就会**制造一种"类型系统在保护我们"的错觉，而它根本没有**：

```kotlin
typealias Seconds = Int
typealias Millis = Int

fun getTime(): Millis = 10
fun setUpTimer(time: Seconds) {}

fun main() {
    val seconds: Seconds = 10
    val millis: Millis = seconds // No compiler error

    setUpTimer(getTime())
}
```

作者的评价：**在上面这个例子里，不用 typealias 反而更容易看出问题所在。所以它们不该被这样使用。**

| 方案 | 表达单位 | 类型安全 | 开销 |
|---|---|---|---|
| 参数名 / 函数名带单位（`timeMillis`） | ✅ | ❌ | 零（**更便宜**） |
| 普通 class 包装 | ✅ | ✅ | 有对象创建开销 |
| **`inline class`** | ✅ | ✅ | **零开销**——**兼顾便宜与安全** |
| `typealias` | ✅ | ❌（**只有错觉**） | 零 |

### 47.6 Item 47 总结（p394）

> [!note] 落点
> inline class 让我们**在没有性能开销的前提下包装一个类型**。借此我们通过"让类型系统保护我们不误用值"来**提升安全性**。
> **如果你在用某个含义不明的类型，尤其是可能有不同度量单位的类型，考虑用 inline class 把它包起来。**

---

## Item 48：消除过期对象引用（p395）

> [!abstract] 本 Item 主线
> 习惯**自动内存管理**语言的程序员**很少考虑释放对象**（Java 里 GC 包办一切）。但**完全忘记内存管理会导致内存泄漏**——不必要的内存消耗——某些情况下甚至导致 **`OutOfMemoryError`**。
> **最重要的一条规则：不要持有已经不再有用的对象的引用。** 尤其是当这个对象**占用内存很大**，或者**这类对象可能存在很多实例**时。

### 48.1 反例 1：Android 里静态持有 Activity（p395-396）

新手常见错误：为了能**从任意位置自由访问 `Activity`**（类似桌面应用里的"窗口"），把它存进 **static 或伴生对象属性**（经典地说，一个 static field）：

```kotlin
class MainActivity : Activity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        //...
        activity = this
    }

    //...

    companion object {
        // DON'T DO THIS! It is a huge memory leak
        var activity: MainActivity? = null
    }
}
```

> [!warning] 为什么这是"巨大的泄漏"
> 只要**应用还在运行**，在伴生对象里持有 `Activity` 的引用就**不让 GC 释放它**。
> **Activity 是很重的对象**，所以这是一个**巨大的内存泄漏**。
> 有一些改进办法，但**最好根本不要静态持有这类资源**——**正确地管理依赖，而不是把它们静态存放**。

### 48.2 反例 2：lambda 捕获引用同样会泄漏（p396）

注意：**持有"一个对象，而这个对象又持有对另一个对象的引用"** 时也可能泄漏。下面的例子里我们持有一个**捕获了 `MainActivity` 引用的 lambda 函数**：

```kotlin
class MainActivity : Activity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        //...

        // Be careful, we leak a reference to `this`
        logError = { Log.e(this::class.simpleName,
        it.message) }
    }

    //...

    companion object {
        // DON'T DO THIS! A memory leak
        var logError: ((Throwable)->Unit)? = null
    }
}
```

> [!note] 泄漏路径
> `companion object.logError`（静态）→ lambda 对象 → 捕获的 `this`（`MainActivity`）。
> 看起来只是存了个小 lambda，**实际上把整个 Activity 拖住了**。

### 48.3 反例 3：Stack 的 pop 只减 size（p396-398）

⁵⁸ 该例子受 Joshua Bloch 的《Effective Java》启发。

```kotlin
class Stack {
    private var elements: Array<Any?> =
        arrayOfNulls(DEFAULT_INITIAL_CAPACITY)
    private var size = 0

    fun push(e: Any) {
        ensureCapacity()
        elements[size++] = e
    }

    fun pop(): Any? {
        if (size == 0) {
            throw EmptyStackException()
        }
        return elements[--size]
    }

    private fun ensureCapacity() {
        if (elements.size == size) {
            elements = elements.copyOf(2 * size + 1)
        }
    }

    companion object {
        private const val DEFAULT_INITIAL_CAPACITY = 16
    }
}
```

> [!question] 请先自己找问题（原书要求读者先想一分钟）
> **问题**：`pop` 时我们**只是把 `size` 减了 1，但没有释放数组里的那个元素**。

**后果**：假设栈上曾有 **1000 个元素**，我们几乎全部 pop 掉，现在 `size == 1`。我们应该只剩 1 个元素，**也只能访问到 1 个**——**但这个栈仍然持有 1000 个元素，并且不让 GC 销毁它们**。

> [!warning] 这就是内存泄漏
> 这些对象**白白浪费我们的内存**，所以被称为**内存泄漏**。如果这类泄漏**累积**起来，我们可能会遭遇 **`OutOfMemoryError`**。

**修复 —— 对象不再需要时把数组槽位置 null**：

```kotlin
fun pop(): Any? {
    if (size == 0)
        throw EmptyStackException()
    val elem = elements[--size]
    elements[size] = null
    return elem
}
```

> [!note] 作者的评价
> 这是个**罕见的例子**，也是个**代价高昂的错误**；但我们日常使用的一些对象**同样受益于（或可以受益于）这条规则**——见下节。

### 48.4 案例 4：mutableLazy 里的 initializer（p398-401）

需求：一个 **`mutableLazy` 属性委托**，用法同 `lazy`，但**允许修改属性状态**。第一版实现：

```kotlin
fun <T> mutableLazy(initializer: () -> T):
    ReadWriteProperty<Any?, T> = MutableLazy(initializer)

private class MutableLazy<T>(
    val initializer: () -> T
) : ReadWriteProperty<Any?, T> {

    private var value: T? = null
    private var initialized = false

    override fun getValue(
        thisRef: Any?,
        property: KProperty<*>
    ): T {
        synchronized(this) {
            if (!initialized) {
                value = initializer()
                initialized = true
            }
            return value as T
        }
    }

    override fun setValue(
        thisRef: Any?,
        property: KProperty<*>,
        value: T
    ) {
        synchronized(this) {
            this.value = value
            initialized = true
        }
    }
}
```

用法：

```kotlin
var game: Game? by mutableLazy { readGameFromSave() }

fun setUpActions() {
    startNewGameButton.setOnClickListener {
        game = makeNewGame()
        startGame()
    }
    resumeGameButton.setOnClickListener {
        startGame()
    }
}
```

> [!warning] 这个实现的缺陷
> 实现是**正确的**，但有一个瑕疵：**`initializer` 在使用后没有被清理**。
> 这意味着**只要 `MutableLazy` 实例的引用还存在，它就会被一直持有**，即使它**已经毫无用处**。

**改进版 —— 把 `initializer` 改成可空的 `var`，用完置 null**：

```kotlin
fun <T> mutableLazy(initializer: () -> T):
    ReadWriteProperty<Any?, T> = MutableLazy(initializer)

private class MutableLazy<T>(
    var initializer: (() -> T)?
) : ReadWriteProperty<Any?, T> {

    private var value: T? = null

    override fun getValue(
        thisRef: Any?,
        property: KProperty<*>
    ): T {
        synchronized(this) {
            val initializer = initializer
            if (initializer != null) {
                value = initializer()
                this.initializer = null
            }
            return value as T
        }
    }

    override fun setValue(
        thisRef: Any?,
        property: KProperty<*>,
        value: T
    ) {
        synchronized(this) {
            this.value = value
            this.initializer = null
        }
    }
}
```

> [!note] 为什么这样就行
> 当我们把 `initializer` 置为 `null`，**之前那个值就可以被 GC 回收了**。
> 注意这里还顺手做了一件事：**把 `initialized` 布尔标记去掉了**——`initializer != null` 本身就是"未初始化"的标志，少一个字段。

### 48.5 stdlib 的官方佐证：`SynchronizedLazyImpl`（p401-402）

这个优化**有多重要**？作者说：对于**很少使用的对象，不值得为此费心**——**"过早优化是万恶之源"**。
但**如果不费什么事，把不再使用的对象置 null 是好的**。尤其是：

- 当它是**函数类型**时（**可能捕获很多变量**）；
- 或者它是 **`Any` 这类未知类 / 泛型类型**时。

> [!note] 为什么通用工具要更上心
> 例如上面的 `Stack` 可能被别人用来装**很重的对象**。它是**通用工具**，我们不知道它会被怎么用。**对这类工具，我们应该更在意优化。**
> **这一点在开发库时尤其成立。** 例如 **Kotlin stdlib 里 3 个 lazy 委托实现的全部源码中，我们都能看到 initializer 在使用后被置为 null**：

```kotlin
private class SynchronizedLazyImpl<out T>(
    initializer: () -> T, lock: Any? = null
) : Lazy<T>, Serializable {
    private var initializer: (() -> T)? = initializer
    private var _value: Any? = UNINITIALIZED_VALUE
    private val lock = lock ?: this

    override val value: T
        get() {
            val _v1 = _value
            if (_v1 !== UNINITIALIZED_VALUE) {
                @Suppress("UNCHECKED_CAST")
                return _v1 as T
            }

            return synchronized(lock) {
                val _v2 = _value
                if (_v2 !== UNINITIALIZED_VALUE) {
                    @Suppress("UNCHECKED_CAST") (_v2 as T)
                } else {
                    val typedValue = initializer!!()
                    _value = typedValue
                    initializer = null
                    typedValue
                }
            }
        }

    override fun isInitialized(): Boolean =
        _value !== UNINITIALIZED_VALUE

    override fun toString(): String =
        if (isInitialized()) value.toString()
        else "Lazy value not initialized yet."

    private fun writeReplace(): Any =
        InitializedLazyImpl(value)
}
```

### 48.6 通用规则与内存泄漏的常见来源（p402-403）

> [!note] 通用规则
> **当我们持有状态时，脑子里就要有内存管理这根弦。** 在改实现之前，始终要为你的项目想清楚**最佳的取舍**——脑子里不只有**内存和性能**，还要有**可读性与可扩展性**。
> **一般而言，可读的代码在性能或内存上也会表现得相当不错；而不可读的代码更可能藏着内存泄漏或被浪费的 CPU。**
> 尽管有时这两者对立，而**多数情况下可读性更重要**。但**当我们在开发一个库时，性能与内存往往更重要。**

**常见泄漏来源与对策**：

| 来源 | 问题 | 对策 |
|---|---|---|
| **缓存** | 缓存持有可能**永远不会被用到**的对象——这正是缓存的本意，但**在你遭遇 OOM 时它帮不上忙** | 使用**软引用**：需要内存时对象仍可被 GC 回收，但多数时候它们会存在并被复用 |
| **屏幕上的 Dialog 等对象** | 只要它还在显示，反正不会被 GC 回收；**一旦消失，我们也不需要再引用它** | 是**弱引用**的**完美候选** |
| **Android 应用** | 内存使用上限比桌面客户端**更严格**；泄漏**难以预测**，往往**直到应用崩溃才显现** | 用专门工具排查（见下） |

> [!warning] 内存泄漏的隐蔽性
> 大问题是：内存泄漏**有时很难预测**，而且**直到某个时刻应用崩溃才显现出来**。这对 **Android 应用尤其成立**，因为它的内存使用限制比桌面等其它客户端**更严格**。

### 48.7 排查工具（p403）

| 工具 | 说明 |
|---|---|
| **Heap profiler** | **最基础的工具**，用于搜索内存泄漏 |
| **LeakCanary** | Android 上流行的库，**每当检测到内存泄漏就弹出通知** |

> [!note] Item 48 的收尾提醒
> 重要的是记住：**需要手动释放对象的情况是相当罕见的**——多数情况下，这些对象会**因为作用域**或者**持有它们的对象被清理**而**自然释放**。
> **避免把内存弄乱的最重要的方式**：
> 1. **把变量定义在局部作用域里**（Item 2: Minimize the scope of variables）；
> 2. **不要把可能很重的数据存放在顶层属性或对象声明（包括伴生对象）里**。

---

## 第 7 章收尾：三篇速查总表（p353-403）

### 三种"便宜"手段的横向对比

| 手段 | 省的是什么 | 代价 | 何时用 |
|---|---|---|---|
| **`inline` 函数** | 函数对象创建、局部变量包装、**跳转开销** | **代码膨胀**、不能递归、不能隐藏实现 | 高频小函数 / 需要 `reified` / 顶层函数类型参数工具函数 |
| **`inline class`** | 单值包装类的对象开销 | **不能走接口**（走了就不内联）；Kotlin 1.3 时仍为实验性 | 度量单位、ID 等易混用的类型 |
| **消除过期引用** | 那些"逻辑上已死、物理上还被引用"的对象 | 少量代码复杂度 | 持有 state 的类；尤其**函数类型字段**；**写库时** |

### 后半篇三条 Item 的核心数字

| 数字 | 含义 |
|---|---|
| **1 → 3 → 9 → 27** | `printThree` 系列 inline 嵌套后 `print(3)` 的语句数（3 的幂次膨胀） |
| **189 ms / 447 ms** | `repeat` 1 亿次，inline vs non-inline（无捕获） |
| **30 ms / 274 ms** | 同上，但 lambda **捕获局部变量**（约 9 倍差距） |
| **38 ms / 42 ms** | 5000 商品 `filter + sumByDouble`，inline vs 假设非 inline（~10%） |
| **327.6 million USD** | 火星气候探测者号因**单位混淆**（lbf·s vs N·s）坠毁的任务总成本 |
| **1000 → 1** | `Stack` pop 后 `size` 为 1，数组却仍持有 1000 个元素 |
| **16** | `Stack` 的 `DEFAULT_INITIAL_CAPACITY` |

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 作者说"效率重要但优化不易"，本章讲的 **cheap wins** 是什么？不够用时该怎么办？
> 2. 作者列举了哪三个"必须优化"的现实理由？又说了什么"可以宽容"的理由？
> 3. 当可读性与性能冲突时，作者给的答案是？
> 4. JVM 对字符串字面量有什么保证？Integer Cache 的默认范围是多少？`Int?` 为 1234 时 `==` 和 `===` 各是什么？
> 5. 为什么要把 `Int` 写成 `Int?` 才会看到装箱效果？泛型实参算不算触发条件？
> 6. 包装成对象的**三项成本**是什么？各举出具体数字。
> 7. 64 位 JDK 上最小对象多大？对象头多少字节？`-Xmx32G` 上下引用各占几字节？
> 8. `Int` 装箱后比原语多占几倍空间？测量 JVM 对象字段大小用什么工具？
> 9. 消除对象 vs 复用对象，各能省掉哪几项成本？
> 10. 四个 benchmark 数字（accessA / createA / createListAccessA / createListCreateA）分别是多少？
> 11. 链表例子里为什么 `Empty` 要写成 `object Empty : LinkedList<Nothing>()`？`Nothing` 与 `out` 各自起了什么作用？
> 12. 为什么这个技巧**只能**用于不可变对象？引用了哪个 Item？
> 13. 工厂函数缓存有哪三种形态？`emptyList` 属于哪一种？对象池适合什么场景？
> 14. `fib` 的 `fibIter` / `fib(first)` / `fib(later)` 三组数字分别是多少（n=100/200/300/400）？为什么首次更慢？
> 15. 缓存最大的隐患是什么（GC 视角）？软引用与弱引用的**区别**是什么？哪种适合做缓存？
> 16. `SoftReferenceDelegate` 的 `getValue` 做了哪三步？完整实现还缺什么？
> 17. `countMax` 的反例与正例各是什么？为什么说它还提升了可读性？
> 18. `isValidIpAddress` 的问题是什么？两种改法各是什么？原文命名有什么瑕疵？
> 19. `by lazy` 如何把"累加"变成"摊开"？它的双刃剑体现在哪个具体场景（controller）？
> 20. 哪两种情况**必然**导致装箱？`Int` / `Int?` / `List<Int>` 分别对应什么 Java 类型？
> 21. `maxOrNull` 的两个版本各自的缺点是什么？1000 万元素的实测数字是多少？作者如何评价这个优化的适用范围？
> 22. `inline` 在编译期做的两件事是什么？`repeat(10) { print(it) }` 被替换成什么？
> 23. `inline` 的三大优势是什么？
> 24. 为什么 `any is List<Int>` 会报错？泛型是 Java 哪个版本引入的？`reified` 为什么必须配合 `inline`？
> 25. `()->Unit` / `()->Int` / `(Int)->Int` / `(Int, Int)->Int` 分别编译成什么 JVM 类型？能否在 Kotlin 里显式使用它们？
> 26. 三组 inline benchmark 的数字（189/447、38/42、30/274）分别对应什么场景？各自说明了什么？
> 27. 为什么**捕获局部变量**会放大 inline 与非 inline 的差距？`Ref.LongRef()` 包装后访问次数如何翻倍？
> 28. stdlib 里大多数带函数类型参数的扩展函数为什么都是 inline 的？
> 1. 为什么 non-inline 的高阶函数里**不允许** `return`？inline 之后为什么就允许了？这带来什么使用体验上的好处？
> 2. `inline` 的**三项代价**分别是什么？逐条说明其表现。
> 3. 为什么 inline 函数**不能递归**？**循环调用**（a→b→c→a）有什么特殊风险（IDE 行为）？
> 4. 为什么 `public inline` 函数里不能用 `private` / `internal` 成员？这导致 inline 函数**很少**被用在哪里？
> 5. `printThree` / `threePrintThree` / `threeThreePrintThree` / `threeThreeThreePrintThree` 编译后各含多少条 `print(3)`？
> 6. `crossinline` 与 `noinline` 各自的**含义与使用场景**是什么？作者说可以不必强记，理由是什么？
> 7. Item 46 总结里给出的**三类该用 inline 的场合**是什么？举出 stdlib 里的具体例子（集合处理 / 作用域函数 / 顶层工具）。
> 8. 作者对"用 inline 定义 API"持什么态度？对"inline 函数互相调用"呢？
> 9. inline class 在 Kotlin 哪个版本引入、当时是什么状态？语法要求是什么？
> 10. inline class 编译后被替换成什么？它的方法被编译成什么？
> 11. inline class 的两大流行用途是什么？
> 12. 火星气候探测者号事故的两个单位分别是什么？任务成本多少？
> 13. 用参数名带单位（`timeMillis`）有什么不足？返回值的单位如何标注？
> 14. `Minutes` / `Millis` 的例子里，`setUpUserWakeUpUser` 第一版为什么编译报错？正确写法是什么？
> 15. `Int.min` / `Int.ms` 这类扩展属性为什么加 `inline`？
> 16. ID 包装的例子说明了什么？为什么数据库仍能正确生成？
> 17. **inline class 通过接口使用时会发生什么？** 此时还有优势吗？为什么？
> 18. `typealias` 能提供类型安全吗？举出 `Seconds` / `Millis` 的反例并说明为什么"不用 typealias 反而更好"。
> 19. 表示度量单位的四种方案（参数名 / 普通 class / inline class / typealias）在"便宜"和"安全"两个维度上如何打分？
> 20. Item 48 的**最重要的一条规则**是什么？哪两类对象尤其要注意？
> 21. Android 里把 `Activity` 存进伴生对象为什么是**巨大**泄漏？正确做法是什么？
> 22. 持有"捕获了 Activity 的 lambda"为什么会泄漏？写出泄漏路径。
> 23. `Stack.pop()` 的问题是什么？1000 个元素的例子说明了什么？修复代码怎么写？
> 24. `mutableLazy` 第一版的缺陷是什么？改进版如何修（写出关键两行）？改进版还顺手去掉了哪个字段？
> 25. 作者对"这个优化有多重要"的回答是什么？哪两种字段尤其该置 null？为什么**写库时**要更上心？
> 26. stdlib 的 `SynchronizedLazyImpl` 在什么时候把 `initializer` 置 null？它属于哪个接口、还实现了什么？
> 27. 内存泄漏的两个常见来源（缓存 / Dialog）分别该用什么引用类型？软引用与弱引用的区别是什么？
> 28. 排查内存泄漏用哪些工具？Android 上流行的库叫什么？
> 29. Item 48 结尾给出的**两条"避免把内存弄乱"的最重要方式**是什么？分别呼应哪个 Item？
> 30. 作者关于"可读性与性能/内存对立时"的最终立场是什么？什么情况下（开发什么）性能和内存更重要？

## 相关笔记

- [[Kotlin]]
- [[inline]]
- [[reified]]
- [[高阶函数]]
- [[函数类型]]
- [[lambda]]
- [[泛型擦除]]
- [[对象声明]]
- [[工厂函数]]
- [[记忆化]]
- [[软引用]]
- [[弱引用]]
- [[延迟初始化]]
- [[委托属性]]
- [[原语类型]]
- [[装箱]]
- [[JVM]]
- [[垃圾回收]]
- [[非局部返回]]
- [[inline class]]
- [[crossinline]]
- [[noinline]]
- [[typealias]]
- [[内存泄漏]]
- [[作用域函数]]
- [[第6章 类设计 Class design(Item 36-44)]]
