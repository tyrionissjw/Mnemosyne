---
title: "第8章 Kotlin 委托"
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
pages: "156-173"
status: 精读完成
rating: 重点复习
source_chars: 25593
---

# 第8章 Kotlin 委托

> [!abstract] 全章主线
> Kotlin 里 `by` 关键字有**两种完全不同的委托**，本章把两者都讲透：
> 1. **类委托（class delegate）**：`class X : SomeInterface by containedInstance` —— **用组合替代继承**，容器类自动暴露被包含对象的**接口中声明的**公有函数（8.1）。
> 2. **属性委托（property delegate）**：`val/var p: T by delegate` —— 属性的 **getter / setter 交给另一个对象实现**（8.2–8.6）。
> 3. 标准库自带的属性委托：**`lazy`**（延迟初始化，8.2）、**`Delegates.notNull`**（未初始化就访问则抛异常，8.3）、**`Delegates.observable` / `Delegates.vetoable`**（拦截写操作 / 否决，8.4）。
> 4. **`Map` 直接当委托**（8.5）—— 因为 `MutableMap` 上已有签名正确的 `getValue` / `setValue` [[扩展函数]]，天然适配 JSON 解析等动态场景。
> 5. **自定义委托**（8.6）—— 只要提供 **`operator fun getValue(thisRef, property: KProperty<*>)`** 与 **`setValue(...)`** 即可，**不强制实现接口**。
> 6. 贯穿全章的**实现套路**：**单例 `object Delegates` + 工厂方法 + 私有实现类**（`NotNullVar`、`ObservableProperty`），原文明确建议自己写委托时照抄这个模式。
>
> **一句话记忆**：类委托 `by` = 转发方法；属性委托 `by` = 转发 getter/setter；两者的共同底座是**编译器生成的委托字段 + 转发调用**。

> [!tip] 复习路线建议
> - 先看 8.1 的反编译字节码（Example 8-4），**眼见为实**：`by` 没有任何魔法，编译器只是生成了持有接口类型字段 + 逐个转发的方法。
> - 8.3（`notNull`）与 8.4（`observable`/`vetoable`）**必须读源码实现**，这是本章「idomatic usage」的真正重点；8.6 的自定义委托契约是它们的抽象总结。
> - `lazy` 的三个重载与 `LazyThreadSafetyMode` 三个枚举值要做成**对比表**记住（本文 8.2 已给出）。
> - 本章大量使用 **JUnit 5**（`org.junit.jupiter.api`）：`assertThrows<T> {}`、`assertDoesNotThrow {}`、`assertAll { }`，顺手复习测试 API。
> - 与 [[第7章 作用域函数]]（`also`/`apply` 常与委托搭配）、[[第6章 序列]]（惰性思想同源）联动。

---

## 本章结构概览

| 配方 | 主题 | 页码 | 核心问题 | 关键 API |
|---|---|---|---|---|
| 8.1 | 用委托实现组合（Implementing Composition by Delegation） | p156 | 想让类持有其它类的实例并把行为委托给它们？ | `by`（类委托）、`interface` |
| 8.2 | 使用 `lazy` 委托（Using the lazy Delegate） | p159 | 想把属性初始化推迟到真正需要时？ | `lazy { }`、`LazyThreadSafetyMode` |
| 8.3 | 保证值非空（Ensuring That a Value Is Not Null） | p161 | 想在「未初始化就被访问」时抛异常？ | `Delegates.notNull<T>()` |
| 8.4 | 使用 `observable` 与 `vetoable` 委托 | p164 | 想拦截属性变更、甚至否决它？ | `Delegates.observable`、`Delegates.vetoable` |
| 8.5 | 用 Map 作委托（Supplying Maps as Delegates） | p168 | 想用一组键值（map）初始化对象？ | `by map`、`MutableMap` |
| 8.6 | 创建自定义委托（Creating Your Own Delegates） | p170 | 想让属性的 getter/setter 来自另一个类？ | `ReadOnlyProperty` / `ReadWriteProperty`、`KProperty` |

## 正文

### 8.1 用委托实现组合（p156）

> [!abstract] 本节主线
> 现代面向对象设计**偏向组合（composition）而非继承**，因为组合不会带来强耦合。Kotlin 用 **`by` 关键字**让一个容器类**通过被包含对象暴露其全部公有函数**，从而把「手写 N 个转发方法」这件事交给编译器。

#### 问题

> 你想创建一个**包含其它类实例**、并把行为**委托给它们**的类。

#### 解法

> 1. 为「需要被委托出去的方法」**定义接口**；
> 2. 在类里**实现**这些接口；
> 3. 用关键字 **`by`** 把包装类（wrapper）组装出来。

#### 讨论 1：被包含对象的接口与实现（Example 8-1）

以「智能手机 = 手机 + 相机」为例：

```kotlin
interface Dialable { 
    fun dial(number: String): String
} 
 
class Phone : Dialable { 
    override fun dial(number: String) = 
        "Dialing $number..."
} 
 
interface Snappable { 
    fun takePicture(): String
} 
 
class Camera : Snappable { 
    override fun takePicture() = 
        "Taking picture..."
}
```

| 角色 | 类型 | 行为 |
|---|---|---|
| `Dialable` | 接口 | 声明 `dial(number): String` |
| `Phone` | 实现 | 拨号，返回 `"Dialing $number..."` |
| `Snappable` | 接口 | 声明 `takePicture(): String` |
| `Camera` | 实现 | 拍照，返回 `"Taking picture..."` |

> [!note] 为什么要「先定义接口」（原文明确讨论）
> 要做委托，**就必须为被包含对象里需要暴露的方法创建接口** —— 因为 `by` 委托的是**接口**，不是具体类。
> 原文承认「定义这些接口像是在做多余的工作（seems like overkill）」，但好处是：**关系保持干净（keeps the relationships clean）**。

#### 讨论 2：`SmartPhone` 用 `by` 组装（Example 8-2）

```kotlin
class SmartPhone(
    private val phone: Dialable = Phone(),
    private val camera: Snappable = Camera()
) : Dialable by phone, Snappable by camera     
Delegation using the by keyword
```

| 要素 | 说明 |
|---|---|
| 构造器参数 | `phone: Dialable = Phone()`、`camera: Snappable = Camera()` —— **类型是接口**，并提供默认实现，便于测试时替换 |
| `: Dialable by phone` | 实现 `Dialable`，把所有方法**转发给 `phone`** |
| `, Snappable by camera` | 同时实现 `Snappable`，转发给 `camera`（**可以同时委托多个接口**） |

#### 讨论 3：测试（Example 8-3）

```kotlin
import org.junit.jupiter.api.Test
import org.junit.jupiter.api.Assertions.*
class SmartPhoneTest {
    private val smartPhone: SmartPhone = SmartPhone()   
    @Test
    fun `Dialing delegates to internal phone`() {
        assertEquals("Dialing 555-1234...",
            smartPhone.dial("555-1234"))                
    }
    @Test
    fun `Taking picture delegates to internal camera`() {
        assertEquals("Taking picture...",
            smartPhone.takePicture())                   
    }
}
Instantiates SmartPhone with no arguments
Invokes delegated functions
```

- `SmartPhone()` **无参构造**（因为两个构造器参数都有默认值）；
- 直接在 `smartPhone` 上调 `dial("555-1234")` / `takePicture()`，**就像它继承了 Phone 和 Camera 一样**，实际是转发。

> [!warning] 暴露范围的关键限制（原文强调）
> **被包含对象本身（phone / camera 实例）不会通过 smartphone 暴露出去，只有它们的公有函数被暴露。**
> 更精确地说：`Phone` / `Camera` 类里**可以有大量其它函数**，但**只有在对应接口（`Dialable` / `Snappable`）中声明过的那些才可用**。
> 这是「类委托」与「继承」的第三个差别：继承会拿到父类的全部可见成员，委托只拿到接口契约里的那部分。

#### 讨论 4：反编译字节码 —— `by` 没有魔法（Example 8-4）

在 IntelliJ 里「显示 Kotlin 字节码 → 反编译」，得到的 Java 代码片段：

```java
public final class SmartPhone implements Dialable, Snappable {
   private final Dialable phone;          
   private final Snappable camera;        
   public SmartPhone(@NotNull Dialable phone, @NotNull Snappable camera) {
        // ... 
      this.phone = phone;
      this.camera = camera;
   }
   @NotNull
   public String dial(@NotNull String number) {
      return this.phone.dial(number);     
   }
   @NotNull
   public String takePicture() {
      return this.camera.takePicture();   
   }
   // ... 
}
Fields of interface type
Delegation methods
```

> [!info] 建议复习原书示例代码：第 158-159 页 - Example 8-4（反编译后的 Java 代码）
> 核心结论：**`by` 是纯编译期代码生成** —— 类内部持有**接口类型**的字段（`private final Dialable phone`），实例由构造器传入，每个委托方法**只是对字段做一次同名调用**。
> 由此推出三点：① 没有反射、没有运行时代理，性能等于手写转发；② `SmartPhone` 是 `final` 的（Kotlin 类默认 final）；③ 参数带 `@NotNull` 注解 —— Kotlin 的空安全会写进字节码。

> [!note] 关键考点总结（8.1）
> | 维度 | 继承（inheritance） | 类委托（composition by `by`） |
> |---|---|---|
> | 获得成员的范围 | 父类全部可见成员 | **仅接口中声明的方法** |
> | 耦合度 | 强（编译期绑定父类实现） | 弱（构造器注入，可替换实现） |
> | 能否多源 | 单继承 | **可同时委托多个接口** |
> | 运行成本 | 虚方法分派 | 转发调用（同样廉价） |

### 8.2 使用 lazy 委托（p159）

> [!abstract] 本节主线
> `by lazy { }` = **首次访问时才计算，之后缓存复用**。核心要点：`lazy` 的三个重载、`LazyThreadSafetyMode` 的三个枚举值（**SYNCHRONIZED / PUBLICATION / NONE**）、**初始化 lambda 抛异常后会在下次访问时重试**，以及 Kotlin 内部生成的 **`xxx$delegate` 字段**。

#### 问题

> 你想把属性的初始化**推迟到它被需要的时候**。

#### 解法

> 使用标准库里的 `lazy` 委托。

#### 讨论 1：`lazy` 的三个重载签名（Example 8-5）

```kotlin
fun <T> lazy(initializer: () -> T): Lazy<T>               
fun <T> lazy(                                             
    mode: LazyThreadSafetyMode,
    initializer: () -> T
): Lazy<T>
fun <T> lazy(lock: Any?, initializer: () -> T): Lazy<T>   
Default, synchronized on itself
Specifies how the instance synchronizes initialization among multiple
threads
Uses the provided object for the synchronization lock
```

| 重载 | 参数 | 行为 |
|---|---|---|
| ① `lazy(initializer)` | 单个 lambda `() -> T` | **默认**模式，等价于 `SYNCHRONIZED`，**在自身上同步**（synchronized on itself） |
| ② `lazy(mode, initializer)` | `LazyThreadSafetyMode` + lambda | **显式指定**多线程间的初始化同步策略 |
| ③ `lazy(lock, initializer)` | 锁对象 `Any?` + lambda | **用提供的对象作为同步锁** |

> [!note] 两条必须记住的默认行为（原文明确）
> 1. **不带 `mode` 的版本默认使用 `LazyThreadSafetyMode.SYNCHRONIZED`**。
> 2. **如果初始化 lambda 抛出异常，它会在下一次访问时再次尝试初始化**（attempt to reinitialize the value at the next access）—— *不是*「失败一次就永久失败」。

#### 讨论 2：最小示例（Example 8-6）

```kotlin
val ultimateAnswer: Int by lazy { 
    println("computing the answer") 
    42
}
```

```kotlin
println(ultimateAnswer)
println(ultimateAnswer)
```

- 语义：**`ultimateAnswer` 的值在首次访问前不计算**；首次访问时 lambda 被求值。
- 实现上：`lazy` 是一个**接收 lambda、返回 `Lazy<Int>` 实例**的函数，该实例在属性首次被访问时执行 lambda。
- 上面两行 `println` **只会打印一次** `"computing the answer"`：第一次调用执行 lambda 并返回值 `42`，**该值随后被保存在变量里**。

> [!note] 编译产物细节
> Kotlin 内部会生成一个名为 **`myAnswer$delegate`**、类型为 **`Lazy`** 的特殊属性，用来**缓存这个值**（原文表述：Internally, Kotlin generates a special property called `myAnswer$delegate` of type Lazy, which is used to cache the value）。

#### 讨论 3：`LazyThreadSafetyMode` 三模式对比表（核心考点）

`LazyThreadSafetyMode` 是一个枚举，取值与语义如下：

| 模式 | 原文定义 | 锁 | 初始化 lambda 可能被调用几次 | 适用场景 |
|---|---|---|---|---|
| **`SYNCHRONIZED`** | Locks are used to ensure that **only a single thread** can initialize the Lazy instance.（用锁保证**只有一个线程**能初始化该 `Lazy` 实例） | **有锁**（默认在自身上同步，或用在 ③ 里传入的 lock 对象） | **恰好 1 次** | **默认值**；多线程共享、初始化开销大、lambda 有副作用、不允许重复执行 |
| **`PUBLICATION`** | Initializer function can be called **several times**, but **only the first returned value will be used**.（初始化函数可以被调用多次，但**只有第一个返回值会被采用**） | **无锁**（并发初始化） | **可能多次**（并发下） | 初始化**幂等且便宜**、可接受重复计算、追求无锁并发性能 |
| **`NONE`** | **No locks are used.**（不使用任何锁） | **无锁** | 单线程下 1 次；多线程下**行为未定义** | **确定只在单线程访问**（如 UI 线程、局部作用域），纯粹为了省掉锁开销 |

> [!warning] 三个模式的易错点
> 1. **`SYNCHRONIZED` 不是「线程安全才用」的开关，它是默认值** —— 你什么都不写就是它，代价是每次访问都有同步开销。
> 2. **`PUBLICATION` 不等于「只算一次」**：它只保证「**最终大家看到的是同一个值**」，lambda **可能被执行多次**，所以带副作用的初始化**不能**用它。
> 3. **`NONE` 在多线程下没有任何保证**（原文只说「不用锁」，未承诺线程安全），不要因为它叫 NONE 就以为「无所谓」。
> 4. 若 ③ 里**提供了 lock 对象**，委托**在该对象上同步**计算值；否则**在自身上同步**（synchronizes on itself）。

> [!note] 原文的两条补充
> - `lazy` 适合**实例化较复杂对象**的场景，但原理在任何情况下都一样。
> - **实现形态的差异**：`lazy` 是**顶层函数（top-level function）**，而本章其它大多数委托是 **`Delegates` 实例**（单例 object）的成员 —— `lazy` **不遵循**其它委托的「`Delegates.xxx()`」模式，这也是 `by lazy {}` 不用写 `Delegates.` 前缀的原因。
>
> 术语链：[[惰性求值]] + [[委托属性]] + 线程安全模式；惰性思想与 [[第6章 序列]] 同源（都是「不到需要不算」）。

### 8.3 保证值非空（p161）

> [!abstract] 本节主线
> `Delegates.notNull<T>()` 让你**延迟赋值**（不必在构造期初始化），但**在赋值前访问会抛 `IllegalStateException`**。本节的重点是实现源码：**单例 `object Delegates` + 工厂方法 `notNull()` + 私有类 `NotNullVar`** —— 原文称之为「Kotlin 中常见的惯用法」。

#### 问题

> 你想在「值在首次访问前尚未初始化」时**抛出一个异常**。

#### 解法

> 使用 `notNull` 函数提供一个委托，**值未设置就访问则抛异常**。

#### 讨论 1：用法（Example 8-7 / 8-8）

```kotlin
var shouldNotBeNull: String by Delegates.notNull<String>()
```

```kotlin
@Test
fun `uninitialized value throws exception`() { 
    assertThrows<IllegalStateException> { shouldNotBeNull }
} 
 
@Test
fun `initialize value then retrieve it`() { 
    shouldNotBeNull = "Hello, World!" 
    assertDoesNotThrow { shouldNotBeNull } 
    assertEquals("Hello, World!", shouldNotBeNull)
}
```

| 测试 | 断言 | 结果 |
|---|---|---|
| `uninitialized value throws exception` | `assertThrows<IllegalStateException> { shouldNotBeNull }` | 未赋值就访问 → **抛 `IllegalStateException`** |
| `initialize value then retrieve it` | 先赋 `"Hello, World!"`，再 `assertDoesNotThrow` + `assertEquals` | 赋值后访问**正常** |

> [!note] 关键考点：`notNull` 与 `lateinit` 的关系
> 原文的背景说明：**Kotlin 类的属性通常在构造期间初始化**；`notNull` 是**推迟这一时机**的一种方式（即「延迟初始化，但类型仍是非空的 `String` 而非 `String?`」）。
> 原书未在此处讨论 `lateinit`（本章范围内未出现），复习时可自行对照：`lateinit` 只能用于 `var`、不能用于基本类型/可空类型，且访问未初始化时抛的是 `UninitializedPropertyAccessException`；而 `notNull` 委托抛的是 **`IllegalStateException`**（见下方源码）。

#### 讨论 2：标准库实现（Example 8-9，`Delegates.kt` 的节选）

```kotlin
object Delegates {                                                     
    fun <T : Any> notNull(): ReadWriteProperty<Any?, T> = NotNullVar() 
    // ... additional functions discussed in other recipes ... 
}
private class NotNullVar<T : Any>() : ReadWriteProperty<Any?, T> {     
    private var value: T? = null
    override fun getValue(thisRef: Any?, property: KProperty<*>): T {
        return value ?: throw IllegalStateException(
            "Property ${property.name} should be initialized before get.")
    }
    override fun setValue(thisRef: Any?, property: KProperty<*>, value: T) {
        this.value = value
    }
}
Delegates is a singleton (object rather than class)
Factory method that instantiates NotNullVar class
Private class that implements ReadWriteProperty
```

三层结构拆解：

| 层 | 代码 | 作用 |
|---|---|---|
| **单例** | `object Delegates` | 用 `object` 定义**单例**，因此其中的 `notNull` 函数**用起来像 Java 的 static 方法**（原文表述） |
| **工厂方法** | `fun <T : Any> notNull(): ReadWriteProperty<Any?, T> = NotNullVar()` | 泛型上界 **`T : Any`**（保证非空）；返回类型声明为接口 `ReadWriteProperty<Any?, T>`，**隐藏实现** |
| **私有实现类** | `private class NotNullVar<T : Any>` | 内部用 **`private var value: T? = null`** 存储；`setValue` 直接存；`getValue` 用 Elvis `?:` 判空，**为空则抛 `IllegalStateException`，消息里带上 `${property.name}`** |

> [!note] 关键考点（原文明确指向 8.6）
> 当你写自己的自定义委托时，**不必实现 `ReadWriteProperty`（或只读场景的 `ReadOnlyProperty`）接口**，但**必须包含这里展示的两个方法**（`getValue` / `setValue`）及其签名。
> 也就是说：**契约在于方法签名，不在于 `implements` 声明**。

> [!tip] 可直接复用的套路（原文建议）
> **「单例类 + 工厂方法 + 私有实现类」这个组合是 Kotlin 的常见惯用法**；如果你要提供自己的自定义委托，**考虑照抄这个模式**（8.4 的 `observable`/`vetoable` 同样如此）。

### 8.4 使用 observable 与 vetoable 委托（p164）

> [!abstract] 本节主线
> 两者都是 **`Delegates` 单例里的工厂函数**，都返回 `ReadWriteProperty<Any?, T>`，差别只在**拦截时机**：
> - **`observable`**：值**已经改完之后**回调（`afterChange`），**不能否决**，回调返回 `Unit`；
> - **`vetoable`**：值**将要改之前**回调（`beforeChange`），回调**返回 `Boolean`**，`false` 则**放弃这次修改**。
> 底层共享一个抽象类 **`ObservableProperty<T>`**，它把「拦截」抽象成两个 `protected open` 生命周期方法。

#### 问题

> 你想**拦截属性的变更**，并且**可选地否决（veto）它们**。

#### 解法

> 用 `observable` 函数**检测变更**；用 `vetoable` 函数配合一个 lambda **决定是否执行变更**。

#### 讨论 1：两个签名（Example 8-10）

```kotlin
fun <T> observable( 
    initialValue: T, 
    onChange: (property: KProperty<*>, oldValue: T, newValue: T) -> Unit
): ReadWriteProperty<Any?, T> 
 
fun <T> vetoable( 
    initialValue: T, 
    onChange: (property: KProperty<*>, oldValue: T, newValue: T) -> Boolean
): ReadWriteProperty<Any?, T>
```

| 共同点 | 差异点 |
|---|---|
| 都是**工厂函数**，位于 `Delegates` object 中 | `observable` 的 `onChange` 返回 **`Unit`**（只通知） |
| 都接收 `initialValue: T` + 一个 lambda | `vetoable` 的 `onChange` 返回 **`Boolean`**（可否决） |
| 都返回实现了 `ReadWriteProperty` 的实例 | 回调的三个参数**完全相同**：`property: KProperty<*>`、`oldValue: T`、`newValue: T` |

#### 讨论 2：用法（Example 8-11）

```kotlin
var watched: Int by Delegates.observable(1) { prop, old, new -> 
    println("${prop.name} changed from $old to $new")
} 
 
var checked: Int by Delegates.vetoable(0) { prop, old, new -> 
    println("Trying to change ${prop.name} from $old to $new") 
    new >= 0
}
```

| 属性 | 委托 | 初值 | lambda 逻辑 |
|---|---|---|---|
| `watched` | `observable(1)` | `1` | 每次变更打印 `"watched changed from 1 to 2"`（用 `${prop.name}` 取属性名） |
| `checked` | `vetoable(0)` | `0` | 先打印尝试，再返回 **`new >= 0`** —— **只接受非负值** |

#### 讨论 3：测试与输出（Example 8-12 / 8-13）

```kotlin
@Test
fun `watched variable prints old and new values`() { 
    assertEquals(1, watched) 
    watched *= 2 
    assertEquals(2, watched) 
    watched *= 2 
    assertEquals(4, watched)
}
```

控制台输出：

```
watched changed from 1 to 2 
watched changed from 2 to 4
```

```kotlin
@Test
fun `veto values less than zero`() { 
    assertAll( 
        { assertEquals(0, checked) }, 
        { checked = 42; assertEquals(42, checked) }, 
        { checked = -1; assertEquals(42, checked) }, 
        { checked = 17; assertEquals(17, checked) } 
    )
}
```

| 赋值 | 是否生效 | 原因 |
|---|---|---|
| 初值 `0` | — | `Delegates.vetoable(0)` |
| `checked = 42` | ✅ | `42 >= 0` 为真 |
| `checked = -1` | ❌ **被否决**，`checked` 仍为 `42` | `-1 >= 0` 为假 |
| `checked = 17` | ✅ | `17 >= 0` 为真 |

> [!warning] 语料缺失/乱码标注（第 166 页 Example 8-13）
> 语料在 Example 8-13 的 `{ checked = -1; assertEquals(42, checked) },` 与 `{ checked = 17; assertEquals(17, checked) }` **之间**出现了一段无法识别的抽取噪声（形如 `{` / `;` / `q` / `(` / `,` / `) },` 的孤立碎片行），**非有效代码**。
> 语义上原文紧跟的说明是「把 `checked` 改成 **42 或 17 没问题，但 –1 被拒绝**」，因此上面这段代码按可读部分呈现；**被损坏的原文内容此处不做补写**。

#### 讨论 4：工厂函数的实现（Example 8-14）

```kotlin
object Delegates { 
    // ... others ... 
 
    inline fun <T> observable(initialValue: T, 
        crossinline onChange: (property: KProperty<*>, 
            oldValue: T, newValue: T) -> Unit): ReadWriteProperty<Any?, T> = 
        object : ObservableProperty<T>(initialValue) { 
            override fun afterChange(property: KProperty<*>, 
            oldValue: T, newValue: T) = onChange(property, oldValue, newValue) 
        } 
 
    inline fun <T> vetoable(initialValue: T, 
        crossinline onChange: (property: KProperty<*>, 
            oldValue: T, newValue: T) -> Boolean): ReadWriteProperty<Any?, T> = 
        object : ObservableProperty<T>(initialValue) { 
            override fun beforeChange(property: KProperty<*>, 
            oldValue: T, newValue: T): Boolean = 
                onChange(property, oldValue, newValue) 
        }
}
```

| 要素 | 说明 |
|---|---|
| `inline` | 内联，避免为调用额外创建对象 |
| **`crossinline`** | 见下方 INLINE VERSUS CROSSINLINE 专栏 |
| 返回类型 | `ReadWriteProperty<Any?, T>`（接口），**实际返回一个匿名对象** |
| `observable` 的实现 | `object : ObservableProperty<T>(initialValue)`，**只覆盖 `afterChange`** |
| `vetoable` 的实现 | 同样继承 `ObservableProperty`，**只覆盖 `beforeChange`** |

#### 讨论 5：基类 `ObservableProperty`（Example 8-15）

```kotlin
abstract class ObservableProperty<T>(initialValue: T) : ReadWriteProperty<Any?, 
T> { 
    private var value = initialValue 
 
    protected open fun beforeChange(property: KProperty<*>, 
        oldValue: T, newValue: T): Boolean = true 
 
    protected open fun afterChange(property: KProperty<*>, 
        oldValue: T, newValue: T): Unit {} 
 
    override fun getValue(thisRef: Any?, property: KProperty<*>): T { 
        return value 
    } 
 
    override fun setValue(thisRef: Any?, property: KProperty<*>, value: T) { 
        val oldValue = this.value 
        if (!beforeChange(property, oldValue, value)) { 
            return 
        } 
        this.value = value 
        afterChange(property, oldValue, value) 
    }
}
```

`setValue` 的四步流程（**这是本节最该背的一段**）：

1. `val oldValue = this.value` —— **先存下旧值**；
2. `if (!beforeChange(property, oldValue, value)) return` —— 调 `beforeChange`，**返回 `false` 就直接 `return`，不写入**（这就是 vetoable 的否决机制）；
3. `this.value = value` —— 真正写入新值；
4. `afterChange(property, oldValue, value)` —— 写完之后通知（observable 挂在这里）。

| 钩子 | 默认实现 | 谁覆盖它 |
|---|---|---|
| `beforeChange` | **`true`**（默认放行） | **`vetoable`** 覆盖（返回 lambda 的 Boolean） |
| `afterChange` | **空实现 `{}`**（默认什么都不做） | **`observable`** 覆盖（执行 lambda） |

> [!note] 关键考点：为什么两个函数如此好写
> 因为 `ObservableProperty` 这个**抽象类**把「存储 + `ReadWriteProperty` 契约」都实现好了，只把 `beforeChange` / `afterChange` 两个 **`protected open`** 的生命周期方法留给子类 —— 于是实现 `observable` / `vetoable` 只需**覆盖其中一个方法**。
> 这正是原文说的：创建 `ObservableProperty` 类来实现 `ReadWriteProperty` 并**增加生命周期方法**，使得实现两个函数变得「trivially easy」。

#### 专栏：INLINE VERSUS CROSSINLINE（原文方框，第 168 页）

> [!info] 建议复习原书专栏：第 168 页 - INLINE VERSUS CROSSINLINE
> 核心结论（原文三条，逐条对应）：
> 1. **`inline`** 告诉编译器**不要为了调用函数而创建全新的对象**，而是**把调用点替换成实际源码**（即代码内联展开）。
> 2. 有时 inline 函数**接收的 lambda 参数需要在另一个上下文中执行**（如局部对象或嵌套函数）；这种**非局部控制流（nonlocal control flow）在 lambda 里是不允许的**。
> 3. 本例中 `onChange` lambda 是在 `observable` / `vetoable` 的语境下执行，**而不是**在继承 `ObservableProperty` 的那个（匿名对象）类里执行 —— 因此 **`crossinline` 修饰符是必需的**。
>
> 结尾原文总结：**「单例 object 中的工厂函数 + 配置委托类实例」这个组合非常强大**。

### 8.5 用 Map 作委托（p168）

> [!abstract] 本节主线
> **Kotlin 的 `Map` / `MutableMap` 自带签名正确的 `getValue` / `setValue` [[扩展函数]]**，因此可以直接 `by map` 作为属性委托：属性名 = key。典型用途是 **JSON 解析等动态场景**。

#### 问题

> 你想**用一组键值（map）来初始化一个对象**。

#### 解法

> Kotlin 的 map **已经实现了**成为委托所必需的 `getValue` 与 `setValue` 函数。

#### 讨论 1：`Project` data class（Example 8-16）

```kotlin
data class Project(val map: MutableMap<String, Any?>) {
    val name: String by map          
    var priority: Int by map          
    var completed: Boolean by map    
}
Delegation to the map argument
```

| 属性 | 类型 | 可变性 | 对应的 key |
|---|---|---|---|
| `name` | `String` | `val`（只读 → 只需 `getValue`） | `"name"` |
| `priority` | `Int` | `var` | `"priority"` |
| `completed` | `Boolean` | `var` | `"completed"` |

#### 讨论 2：用 map 创建实例（Example 8-17）

```kotlin
@Test
fun `use map delegate for Project`() { 
    val project = Project( 
        mutableMapOf( 
            "name" to "Learn Kotlin", 
            "priority" to 5, 
            "completed" to true)) 
 
    assertAll( 
        { assertEquals("Learn Kotlin", project.name) }, 
        { assertEquals(5, project.priority) }, 
        { assertTrue(project.completed) } 
    )
}
```

> [!note] 关键考点：为什么 map 能当委托
> 因为 **`MutableMap` 拥有签名正确的 `setValue` 与 `getValue` 扩展函数**，满足了作为 `ReadWriteProperty` 委托的要求（原文表述：as required in order to be a `ReadWriteProperty` delegate）。
> 注意 `data class Project(val map: ...)` 里主构造器参数 `map` 本身也是属性 —— **它既是数据源，又作为委托被三个属性共享**。

#### 讨论 3：为什么需要「多一层间接」？（原文自问自答）

> 疑问：为什么不把这些属性直接写进构造器，而要绕一层 map？
> 原文引用官方文档的答案是：这种机制出现在**「解析 JSON 或做其它动态的事情」**这类应用中（"like parsing JSON or doing other dynamic things"）。

#### 讨论 4：从 JSON 字符串到对象（Example 8-18）

```kotlin
private fun getMapFromJSON() =                      
    Gson().fromJson<MutableMap<String, Any?>>(
        """{ "name":"Learn Kotlin", "priority":5, "completed":true}""",
        MutableMap::class.java)
@Test
fun `create project from map parsed from JSON string`() {
    val project = Project(getMapFromJSON())        //  
        assertAll(
            { assertEquals("Learn Kotlin", project.name) },
            { assertEquals(5, project.priority) },
            { assertTrue(project.completed) }
        )
    }
Parses a map of properties from a JSON string
Uses the map to instantiate a Project instance
```

| 环节 | 说明 |
|---|---|
| `"""..."""` | Kotlin **原始字符串**（三引号），JSON 里的双引号无需转义 |
| `Gson().fromJson<MutableMap<String, Any?>>(...)` | **显式指定泛型实参**：Gson 的 `fromJson` 接收「字符串 + 类型」，Kotlin 里可以像上面这样写明泛型 |
| `Project(getMapFromJSON())` | 解析出的 map 类型正好合适，可直接作为委托数据源 |

> [!warning] 易错点（8.5）
> 1. **key 必须与属性名完全一致**，否则取值时会抛异常（`Map` 的 `getValue` 对缺失 key 会抛 `NoSuchElementException`/`KeyNotFoundException` 语义）—— 这是「字符串驱动」的通病：**编译期不检查**。
> 2. `val` 属性（`name`）只需要 `getValue`，用**只读 `Map`** 就够；`var` 属性（`priority` / `completed`）需要 `setValue`，**必须用 `MutableMap`**。
> 3. map 的值类型是 `Any?`：类型不匹配会抛 `ClassCastException`，同样**编译期无法发现**。
> 4. 原文提醒的**性能/设计取舍**：除非确有「动态数据 → 对象」的需求（如 JSON），否则**直接把属性写进构造器更简单**。

### 8.6 创建自定义委托（p170）

> [!abstract] 本节主线
> 自定义属性委托的**契约**就是两个 `operator` 方法：`getValue(thisRef, property: KProperty<*>)`（只读/读写都需要）与 `setValue(thisRef, property, value)`（仅 `var` 需要）。
> **关键反直觉点：不必 `implements` 任何接口** —— 有这两个方法就够了。

#### 问题

> 你想让某个类的属性使用**来自另一个类的 getter 与 setter**。

#### 解法

> 写一个类，实现 **`ReadOnlyProperty`** 或 **`ReadWriteProperty`**（之一），作为你自己的属性委托。

#### 讨论 1：两个接口的签名（Example 8-19）

```kotlin
interface ReadOnlyProperty<in R, out T> { 
    operator fun getValue(thisRef: R, property: KProperty<*>): T
} 
 
interface ReadWriteProperty<in R, T> { 
    operator fun getValue(thisRef: R, property: KProperty<*>): T 
    operator fun setValue(thisRef: R, property: KProperty<*>, value: T)
}
```

| 接口 | 型变 | 方法 | 用于 |
|---|---|---|---|
| `ReadOnlyProperty<in R, out T>` | `R` **逆变 `in`**（接收者只读）、`T` **协变 `out`**（产出值） | 仅 `getValue` | **`val`** 属性 |
| `ReadWriteProperty<in R, T>` | `R` 逆变、`T` **不变**（既进又出） | `getValue` + `setValue` | **`var`** 属性 |

参数含义：

| 参数 | 类型 | 含义 |
|---|---|---|
| `thisRef: R` | 属性**所属对象**（若在顶层/局部变量中使用则为 `null`） | 委托可以据此访问宿主 |
| `property: KProperty<*>` | **属性元数据**（反射信息） | 最常用的是 **`property.name`**（如 8.3 的异常消息、8.4 的打印、Map 委托的 key 都依赖它） |
| `value: T`（仅 setValue） | 待写入的新值 | — |

> [!note] 关键考点（原文明确）
> **有意思的是：你不必实现这两个接口中的任何一个来做一个委托。**
> **只要拥有签名如上所示的 `getValue` / `setValue` 函数，就足够了**（Simply having the `getValue` and `setValue` functions with the signatures shown is enough）。
> 注意两个方法都必须带 **`operator`** 修饰符（对应 `by` 的运算符语义）。

#### 讨论 2：官方示例 `Delegate` 类（Example 8-20）

```kotlin
class Delegate { 
    operator fun getValue(thisRef: Any?, property: KProperty<*>): String { 
        return "$thisRef, thank you for delegating '${property.name}' to me!" 
    } 
 
    operator fun setValue(thisRef: Any?, property: KProperty<*>, value: String) { 
        println("$value has been assigned to '${property.name}' in $thisRef.") 
    }
}
```

#### 讨论 3：使用它（Example 8-21）

```kotlin
class Example { 
    var p: String by Delegate()
} 
 
fun main() { 
    val e = Example() 
    println(e.p) 
    e.p = "NEW"
}
```

输出：

```
delegates.Example@4c98385c, thank you for delegating 'p' to me! 
NEW has been assigned to 'p' in delegates.Example@4c98385c.
```

| 行为 | 触发的方法 | 输出内容 |
|---|---|---|
| `println(e.p)`（**读**） | `getValue(thisRef = e 实例, property = p)` | `"<e 的 toString()>, thank you for delegating 'p' to me!"` |
| `e.p = "NEW"`（**写**） | `setValue(thisRef = e 实例, property = p, value = "NEW")` | `"NEW has been assigned to 'p' in <e 的 toString()>."` |

> [!info] 建议复习原书示例代码：第 172 页 - Example 8-21 的输出
> 核心结论：`thisRef` 就是**宿主对象实例**（打印出来是 `delegates.Example@4c98385c` 这样的默认 `toString()`），`property.name` 给出**属性名字符串** —— 这两个参数让同一个委托类可以被**多个不同属性复用**，且能按属性名区分行为。

> [!note] NOTE（原文）
> **创建一个类属性并非严格必要。从 Kotlin 1.1 起，你也可以委托局部变量**（you can delegate a local variable as well）。

#### 讨论 4：真实世界的委托 —— Gradle Kotlin DSL（Example 8-22）

```kotlin
val myProperty: String by project                         
val myNullableProperty: String? by project                
val myNewProperty by extra("initial value")               
val myOtherNewProperty by extra { "lazy initial value" }  
Makes the project property called myProperty available
Makes a nullable property available
Creates and initializes a new extra property called myNewProperty
Creates a property that is initialized on first access
```

| 写法 | 含义 |
|---|---|
| `val myProperty: String by project` | 让 **`project`**（`org.gradle.api.Project` 实例）上的名为 `myProperty` 的属性可用 |
| `val myNullableProperty: String? by project` | 同上，但**允许为空** |
| `val myNewProperty by extra("initial value")` | **创建并初始化**一个名为 `myNewProperty` 的新 **extra property** |
| `val myOtherNewProperty by extra { "lazy initial value" }` | 创建一个**首次访问时才用 lambda 初始化**的属性（惰性，呼应 8.2 的 `lazy`） |

Gradle 有两类属性来源：**项目自身的属性**（`org.gradle.api.Project` 上的）与**extra properties**（可在整个 project 范围内使用）。
Project 属性可以用命令行 **`-PmyProperty=value`** 设置，也可以写在 **`gradle.properties`** 文件里。

> [!note] 本节收尾原文结论
> 创建属性委托**相当直接**，但正如本章其余部分所示 —— **你更可能使用的是现成的委托**（标准库的，或 Gradle 这类第三方提供的）。

---

## 全章速查：标准库委托一览

| 委托 | 写法 | 属性要求 | 生效时机 / 行为 | 出处 |
|---|---|---|---|---|
| **`lazy`** | `val x: T by lazy { ... }` | **只能 `val`** | **首次访问**时求值并缓存；lambda 抛异常则**下次访问重试** | 8.2 p159 |
| **`Delegates.notNull`** | `var x: T by Delegates.notNull<T>()` | **`var`** | 可延迟赋值；**未赋值就访问 → `IllegalStateException`** | 8.3 p161 |
| **`Delegates.observable`** | `var x: T by Delegates.observable(init) { prop, old, new -> ... }` | `var` | **写之后**回调（返回 `Unit`，**不可否决**） | 8.4 p164 |
| **`Delegates.vetoable`** | `var x: T by Delegates.vetoable(init) { prop, old, new -> Boolean }` | `var` | **写之前**回调；返回 `false` → **放弃修改** | 8.4 p164 |
| **Map / MutableMap** | `val x: T by map` / `var y: T by map` | `val`→只读 Map；`var`→`MutableMap` | 用**属性名作为 key** 读写 map | 8.5 p168 |
| **自定义** | `var x: T by MyDelegate()` | 视实现 | 提供 `getValue` / `setValue`（**非必须实现接口**） | 8.6 p170 |

### 类委托 vs 属性委托（本章两条主线对照）

| 维度 | 类委托 8.1 | 属性委托 8.2–8.6 |
|---|---|---|
| 语法 | `class C : Iface by instance` | `val/var p: T by delegate` |
| 委托的是什么 | **接口的方法** | 属性的 **getter / setter** |
| 前提 | 必须**先有接口** | 委托对象提供 `getValue`（+ `setValue`） |
| 暴露范围 | **仅接口中声明**的方法 | 由委托实现完全接管 |
| 编译产物 | 接口类型字段 + 转发方法（Example 8-4） | `xxx$delegate` 字段（如 `myAnswer$delegate`，8.2） |
| 设计目的 | **组合替代继承** | 复用/拦截属性的存取逻辑 |

### 自定义委托契约（8.6 速记）

```kotlin
// val 属性：只需 getValue
operator fun getValue(thisRef: R, property: KProperty<*>): T

// var 属性：再加 setValue
operator fun setValue(thisRef: R, property: KProperty<*>, value: T)
```

- **`operator`** 修饰符不可省；
- `thisRef` = 宿主对象（`Any?`），`property` = **`KProperty<*>`** 元数据（常用 `property.name`）；
- **不必 `implements`** `ReadOnlyProperty` / `ReadWriteProperty`（8.3 原文明确）；
- 推荐结构：**`object Delegates` 单例 + 工厂方法 + 私有实现类**（8.3、8.4 都是这个模式）；
- 若需拦截生命周期，学 `ObservableProperty`：**把 `beforeChange` / `afterChange` 做成 `protected open` 钩子**（8.4）。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. `by` 关键字在 Kotlin 里对应哪**两种**委托？分别委托了什么？
> 2. 类委托为什么**必须先定义接口**？被包含对象里**没有**在接口中声明的方法会被暴露吗？
> 3. 写出 `SmartPhone` 的 `by` 声明，并说明它能同时委托几个接口。
> 4. 反编译后的 `SmartPhone` 里，字段是什么类型？`dial` 方法的实现是什么？这说明 `by` 有运行期魔法吗？
> 5. `lazy` 有**几个重载**？不带 `mode` 的版本默认是什么模式、在哪个对象上同步？
> 6. `LazyThreadSafetyMode` 的三个值各是什么语义？`PUBLICATION` 下初始化 lambda 可能执行几次？
> 7. `lazy` 的初始化 lambda **抛异常**后，下次访问会怎样？
> 8. Kotlin 为 `by lazy` 生成的缓存字段叫什么、是什么类型？`println(ultimateAnswer)` 两次会打印几次 `"computing the answer"`？
> 9. `lazy` 与本章其它委托在**实现形态**上有什么不同（顶层函数 vs `Delegates` object）？
> 10. `Delegates.notNull<String>()` 未赋值就访问会抛什么异常？异常消息里包含什么信息？
> 11. `Delegates.kt` 里 `notNull` 的三层结构（单例 / 工厂方法 / 私有类）分别是什么？`NotNullVar` 内部用什么类型存值？
> 12. `observable` 与 `vetoable` 的 `onChange` lambda 参数有哪三个？返回类型分别是什么？
> 13. `ObservableProperty.setValue` 的四步流程是什么？`beforeChange` 与 `afterChange` 的默认实现分别是什么？
> 14. `observable` 覆盖的是哪个钩子？`vetoable` 覆盖的是哪个？为什么这样就能实现「否决」？
> 15. 为什么 `observable`/`vetoable` 的 `onChange` 参数要加 **`crossinline`**？`inline` 与 `crossinline` 各自解决什么问题？
> 16. 为什么 `Map` 可以直接当委托？`val` 属性与 `var` 属性各需要什么 Map 类型？
> 17. 用 map 委托解析 JSON 时，`key` 与什么必须一致？编译期能检查出来吗？
> 18. `ReadOnlyProperty` 与 `ReadWriteProperty` 的**型变**标注分别是什么？为什么 `T` 在前者是 `out`、在后者不变？
> 19. 自定义委托**必须**实现这两个接口吗？真正必需的是什么？（提示：`operator` + 两个方法签名）
> 20. `getValue` 的两个参数 `thisRef` 与 `property` 各是什么？`property.name` 在哪些例子里被用到？
> 21. 从 Kotlin **哪个版本**起可以委托局部变量？
> 22. Gradle Kotlin DSL 里 `by project` 与 `by extra(...)` 各是什么用途？`-PmyProperty=value` 是干什么的？

## 相关笔记

- [[Kotlin]]
- [[委托属性]]
- [[委托类]]
- [[惰性求值]]
- [[lazy]]
- [[observable]]
- [[vetoable]]
- [[KProperty]]
- [[扩展函数]]
- [[inline]]
- [[crossinline]]
- [[object 单例]]
- [[data class]]
- [[Gson]]
- [[JSON]]
- [[JUnit]]
- [[Gradle]]
- [[第6章 序列]]
- [[第7章 作用域函数]]