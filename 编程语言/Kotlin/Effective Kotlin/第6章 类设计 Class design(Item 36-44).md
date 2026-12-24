---
title: "第6章 类设计 Class design（Item 36-44）"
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
pages: "280-351"
status: 精读完成
rating: 核心必复习
source_chars: 80021
---

# 第6章 类设计 Class design（Item 36-44）

> [!info] 单章全览（p280-351）
> 本篇已把原先的上/下半篇合并为一篇：**前半篇 p280-315**，**后半篇 p316-351**。原有小节、代码块、Callout、页码标注与图表索引全部保留。


> [!abstract] 全章主线
> 类是 [[面向对象编程]] 中最重要的抽象。本篇不讨论系统级架构，而聚焦 Kotlin class 必须履行的契约：用 [[组合]] 复用行为而不是滥用继承；理解 `data` modifier 自动生成方法的适用边界；对单一行为优先使用 [[函数类型]]；用 sealed class 等真正的类层次替代带标签的“万能数据类”。这些规则共同服务于一个目标：让类型结构真实表达能力、状态与可替换关系。

> [!tip] 复习定位
> 看到继承先问是否存在稳定的 **is-a** 关系；看到纯数据类先问是否真的需要 `data` 生成的契约；看到单方法接口先问 function type 能否更直接；看到 `type` / `kind` 字段加大量 nullable properties，立即检查是否应改成 [[sealed class]] 层次。

## 本篇结构概览

| Item | 起始页 | 规则 | 核心风险 |
|---|---:|---|---|
| Item 36 | p281 | Prefer composition over inheritance | 单继承、接口污染、封装破坏、脆弱基类 |
| Item 37 | p294 | Use the data modifier to represent a bundle of data | 生成方法的语义、数据模型边界 |
| Item 38 | p301 | Use function types or functional interfaces to pass operations and actions | SAM、lambda、函数引用、状态型实现 |
| Item 39 | p308 | Prefer class hierarchies to tagged classes | 非法状态、穷尽分支、类型专属数据 |

## 第6章 类设计（p280-315）

> [!abstract] 章节问题域
> 本章关注 inheritance、data class、single-method abstraction、`equals` / `hashCode` / `compareTo` 与 extension/member 等 Kotlin 类型契约。违反这些预期会产生真实正确性问题；遵守它们则让代码更安全、更干净。

### Item 36：Prefer composition over inheritance（组合优于继承）（p281）

> [!note] 规则
> [[继承]] 用于表达清晰且可替换的 **is-a** hierarchy；若需求只是抽取或复用部分行为，优先把提供该行为的对象保存为 property，并通过 class composition 显式调用。

#### 36.1 Simple behavior reuse（简单行为复用）（p281）

两个 loader 都需要“加载前显示 progress、加载后隐藏 progress”。最直接但重复的版本：

```kotlin
class ProfileLoader {


fun load() {
// show progress
// load profile
// hide progress
}
}


class ImageLoader {


fun load() {
// show progress
// load image
// hide progress
}
}
```

很多开发者会立刻提取公共 superclass，并使用 [[模板方法模式]]：

```kotlin
abstract class LoaderWithProgress {


fun load() {
// show progress
innerLoad()
// hide progress
}


abstract fun innerLoad()
}


class ProfileLoader: LoaderWithProgress() {


override fun innerLoad() {
// load profile
}
}


class ImageLoader: LoaderWithProgress() {


override fun innerLoad() {
// load image
}
}
```

简单场景中它可以工作，但同时引入三类结构性成本：

1. **只能继承一个 class**：不同能力不断汇入巨大 `BaseXXX`，或形成过深 hierarchy。
2. **继承整套能力**：子类拿到 superclass 的所有公开/受保护方法，包括它不需要的部分，违反 [[接口隔离原则]]。
3. **调用不显式**：读一个方法时需要多次跳转 superclass，才能拼出真正行为。

**组合版本**

```kotlin
class Progress {
fun showProgress() { /* show progress */ }
fun hideProgress() { /* hide progress */ }
}


class ProfileLoader {
val progress = Progress()


fun load() {
progress.showProgress()
// load profile
progress.hideProgress()
}
}


class ImageLoader {
val progress = Progress()


fun load() {
progress.showProgress()
// load image
progress.hideProgress()
}
}
```

组合看起来多写了 property 与显式调用，但这些代码不是废样板：它告诉读者“这个 loader 使用 progress”以及“在何处使用”，并允许每个类独立决定调用顺序、条件和实现。

**反例：为了复用三行流程建立 is-a 关系**

```kotlin
class ProfileLoader : LoaderWithProgress()
```

语义上 `ProfileLoader` 未必“是一种带进度的 loader 基类”；它只是需要 progress capability。

**正例：持有可替换能力对象**

```kotlin
class ProfileLoader(
    private val progress: Progress
) {
    fun load() {
        progress.showProgress()
        // load profile
        progress.hideProgress()
    }
}
```

constructor injection 还允许测试传入 fake progress，而无需构造测试专用 subclass。

> [!warning] 易错点
> 组合比继承多出的显式代码通常是信息，而不是噪声。为了少写两次 `progress.` 就建立 superclass，会把局部复用升级成长期类型契约。

**例外与取舍**

- 当子类确实满足父类型完整契约、需要被统一当作父类型使用时，继承是合适的多态工具。
- 组合会增加对象与转发调用；若这些转发只是稳定接口实现，可考虑 Kotlin interface delegation，但仍应控制暴露面。

#### 36.2 多项能力组合胜过巨大基类（p284-285）

> [!note] 核心考点
> 组合允许从多个独立对象中挑选能力；class inheritance 只有一个直接 superclass，容易把互不相关的功能塞进同一 base class。

同时需要 progress 与 finished alert 时：

```kotlin
class ImageLoader {
private val progress = Progress()
private val finishedAlert = FinishedAlert()


fun load() {
progress.showProgress()
// load image
progress.hideProgress()
finishedAlert.show()
}
}
```

每个 loader 可以独立选择：只显示 progress、同时显示 alert，或都不需要。继承方案若把两项功能放进同一 `InternetLoader`，只能加布尔开关：

```kotlin
abstract class InternetLoader(val showAlert: Boolean) {


fun load() {
// show progress
innerLoad()
// hide progress
if (showAlert) {
// show alert
}
}


abstract fun innerLoad()
}


class ProfileLoader : InternetLoader(showAlert = true) {


override fun innerLoad() {
// load profile
}
}


class ImageLoader : InternetLoader(showAlert = false) {


override fun innerLoad() {
// load image
}
}
```

这是坏设计：`ImageLoader` 得到一个它不需要的 alert capability，只能用 `false` 阻断；更多能力会带来更多 flag 及组合爆炸。如果某项 superclass 功能无法通过参数关闭，子类甚至无能为力。

**反例：用布尔参数裁剪继承来的功能包**

```kotlin
class ImageLoader : InternetLoader(showAlert = false)
```

**正例：按需组装正交能力**

```kotlin
class ImageLoader(
    private val progress: Progress,
    private val finishedAlert: FinishedAlert?
) {
    fun load() {
        progress.showProgress()
        // load image
        progress.hideProgress()
        finishedAlert?.show()
    }
}
```

> [!warning] 易错点
> 若 constructor 中出现大量 `enableX` / `disableY` 来决定父类哪些行为生效，通常说明继承层次承担了 feature composition 的职责。应把独立能力拆成对象或策略。

**例外与取舍**

- 并非每个两行 helper 都要建类；只有行为有独立语义、状态、替换需求或被多处复用时，才值得组合对象。
- optional collaborator 应有清晰语义；有时用 no-op implementation 比 nullable property 更适合统一流程。

#### 36.3 Taking the whole package（继承会拿走完整契约包）（p286）

> [!note] 规则
> 继承 superclass 时，拿到的不只是 methods，还包括 behavior 与 expectations。继承适合表达 hierarchy，不适合只挑选某几个成员复用；选择性复用应使用组合，类型层次则优先用可多实现的 interface。

假设 `Dog` 契约同时包含 bark 与 sniff：

```kotlin
abstract class Dog {
open fun bark() { /*...*/ }
open fun sniff() { /*...*/ }
}
```

普通 `Labrador` 可以满足；不会 sniff 的 `RobotDog` 若仍继承 `Dog`，只能在继承的方法中拒绝操作：

```kotlin
class Labrador: Dog()


class RobotDog : Dog() {
override fun sniff() {
throw Error("Operation not supported")
// Do you really want that?
}
}
```

这同时破坏两个原则：

- [[接口隔离原则]]：`RobotDog` 被迫拥有不需要的方法。
- [[里氏替换原则]]：接收 `Dog` 的代码合理期待 `sniff()` 可用，换成 `RobotDog` 后却抛错。

若 `RobotDog` 还必须是一种能 `calculate()` 的 `Robot`，Kotlin 又不支持 multiple class inheritance：

```kotlin
abstract class Robot {
open fun calculate() { /*...*/ }
}


class RobotDog : Dog(), Robot() // Error
```

**反例：把 capability 与 category 混成一个父类**

```kotlin
abstract class Dog {
    open fun bark() {}
    open fun sniff() {}
}
```

**正例：用多个小接口表达能力，用组合复用实现**

```kotlin
interface Barker { fun bark() }
interface Sniffer { fun sniff() }
interface Calculator { fun calculate() }

class RobotDog(
    private val barkBehavior: Barker,
    private val calculator: Calculator
) : Barker by barkBehavior,
    Calculator by calculator
```

此时 `RobotDog` 没有 `Sniffer` 类型，也就不会向调用方做错误承诺；Kotlin 允许实现多个 interface，并可用 [[接口委托]] 减少稳定转发样板。

> [!warning] 易错点
> 把 `sniff()` 留着并抛 `UnsupportedOperationException`，不是“灵活实现”，而是承认子类型无法履行父契约。若很多子类都需要禁用父能力，应重画层次。

**例外与取舍**

- marker interface 或纯能力 interface 可以安全地多实现，但接口仍应有清楚 contract。
- 组合不是为了否定多态；常见方案是“interface 表达可替换类型，composition 提供实现复用”。

#### 36.4 Inheritance breaks encapsulation（继承破坏封装）（p287）

> [!note] 核心原因
> 子类不仅依赖 superclass 对外怎么工作，还会受到其内部实现步骤影响。父类只要改变内部自调用路径，子类 override 的行为就可能被意外重复或绕过，这就是 [[脆弱基类问题]]。

原书以继承 `HashSet` 的计数集合为例。它希望统计生命周期内传给集合的元素数，并分别覆盖 `add` 与 `addAll`：

```kotlin
class CounterSet<T>: HashSet<T>() {
var elementsAdded: Int = 0
private set


override fun add(element: T): Boolean {
elementsAdded++
return super.add(element)
}


override fun addAll(elements: Collection<T>): Boolean {
elementsAdded += elements.size
return super.addAll(elements)
}
}
```

看起来两个写入口都被计数，但正确性取决于 `HashSet.addAll` 内部是否调用可覆盖的 `add`。这不是公开契约的一部分，下一段将验证结果。

实际调用：

```kotlin
val counterList = CounterSet<String>()
counterList.addAll(listOf("A", "B", "C"))
print(counterList.elementsAdded) // 6
```

期望是 `3`，结果却是 `6`。原因是 `HashSet.addAll` 内部逐个调用 `add`：

1. `CounterSet.addAll` 先执行 `elementsAdded += elements.size`，计数加 `3`；
2. `super.addAll(elements)` 内部又动态分派到覆盖后的 `CounterSet.add`；
3. 三个元素各再加 `1`，总数变成 `6`。

看似可删除自定义 `addAll`：

```kotlin
class CounterSet<T>: HashSet<T>() {
var elementsAdded: Int = 0
private set


override fun add(element: T): Boolean {
elementsAdded++
return super.add(element)
}
}
```

但这仍然危险：正确性依赖 `HashSet.addAll` **当前恰好**调用 `add`。如果 Java 维护者优化 `addAll`，改为不经过可覆盖的 `add`，计数会在平台升级后静默失效。父类作者可能为避免破坏生态而不敢改变实现，这说明子类已经把内部细节误当成 contract。

**组合修复：只依赖 `HashSet` 的外部行为**

```kotlin
class CounterSet<T> {
private val innerSet = HashSet<T>()
var elementsAdded: Int = 0
private set


fun add(element: T) {
elementsAdded++
innerSet.add(element)
}


fun addAll(elements: Collection<T>) {
elementsAdded += elements.size
innerSet.addAll(elements)
}
}


val counterList = CounterSet<String>()
counterList.addAll(listOf("A", "B", "C"))
print(counterList.elementsAdded) // 3
```

现在 `CounterSet.addAll` 调用的是 composed object 的公开方法，不会反向动态分派到 `CounterSet.add`。只要 `HashSet` 的外部契约不变，内部实现如何优化都不会重复计数。

> [!warning] 易错点
> 覆盖了所有“看得见”的入口也不够。继承风险来自父类内部如何组合这些入口，而这种 self-use 通常不是稳定契约。测试当前 JDK 通过，不能证明未来实现安全。

#### 36.5 用 delegation 保留多态（p289-291）

> [!note] 问题与方案
> 纯组合后的 `CounterSet` 不再是 `Set`。如果确实需要 polymorphic behavior，可实现同一 interface 并把未定制方法转发给内部对象，这就是 [[委托模式]]。

手写 forwarding methods 的完整思路：

```kotlin
class CounterSet<T> : MutableSet<T> {
private val innerSet = HashSet<T>()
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


override val size: Int
get() = innerSet.size


override fun contains(element: T): Boolean =
innerSet.contains(element)


override fun containsAll(elements: Collection<T>):
Boolean = innerSet.containsAll(elements)


override fun isEmpty(): Boolean = innerSet.isEmpty()


override fun iterator() =
innerSet.iterator()


override fun clear() =
innerSet.clear()


override fun remove(element: T): Boolean =
innerSet.remove(element)


override fun removeAll(elements: Collection<T>):
Boolean = innerSet.removeAll(elements)


override fun retainAll(elements: Collection<T>):
Boolean = innerSet.retainAll(elements)
}
```

它保留 `MutableSet<T>` 类型，但要维护九个 forwarding methods。Kotlin 将 interface delegation 作为一等语法，在编译期生成这些转发：

```kotlin
class CounterSet<T>(
private val innerSet: MutableSet<T> = mutableSetOf()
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

`by innerSet` 负责普通 `MutableSet` 方法；类只显式覆盖需要改变行为的 `add` 与 `addAll`。这时既保留多态，又不依赖 `HashSet` 内部自调用实现。

**反例：为获得 `MutableSet` 类型直接继承 `HashSet`**

```kotlin
class CounterSet<T> : HashSet<T>()
```

**正例：继承接口契约，组合 concrete implementation**

```kotlin
class CounterSet<T>(
    private val innerSet: MutableSet<T> = mutableSetOf()
) : MutableSet<T> by innerSet
```

> [!warning] 易错点
> delegation 会生成接口成员的转发，但不会自动把所有内部调用重新路由到外层 override。设计计数、监控或权限逻辑时，仍应从外层公开契约逐个验证，而不是假设 `by` 等于魔法拦截器。

**例外与取舍**

- 不需要 `MutableSet` 多态时，普通 composition 更简单、更灵活，不必实现整个接口。
- 需要多态且继承 concrete class 有风险时，interface delegation 是理想折中。

#### 36.6 Restricting overriding（限制覆盖）（p292-293）

> [!note] Kotlin 的防护默认值
> 不为继承设计的 class 保持 `final`；即使 class 必须 `open`，其 methods 默认仍是 `final`。只有明确作为扩展点的方法才标记 `open`。

```kotlin
open class Parent {
fun a() {}
open fun b() {}
}


class Child: Parent() {
override fun a() {} // Error
override fun b() {}
}
```

`a()` 未标 `open`，子类不能覆盖；`b()` 明确开放。这样父类作者能控制哪些步骤允许变化，避免任意内部方法成为隐式扩展契约。

覆盖后的方法还能重新封闭：

```kotlin
open class ProfileLoader: InternetLoader() {


final override fun loadFromInterner() {
// load profile
}
}
```

`final override` 允许当前层实现父扩展点，但禁止更深层子类继续改变。

> [!warning] 原书代码命名
> 示例方法原样为 `loadFromInterner()`；从上下文看可能是 `loadFromInternet()` 的笔误，但语料未给出父类完整声明，不能擅自更名。

**反例：把每个方法都标为 `open` 以便“以后扩展”**

```kotlin
open class Cache {
    open fun get(key: String): Value? = TODO()
    open fun normalize(key: String): String = key.trim()
    open fun recordHit() {}
}
```

这会把内部步骤也变成子类可依赖、父类必须长期维持的扩展点。

**正例：只开放稳定模板点**

```kotlin
open class Cache {
    fun get(key: String): Value? {
        val value = load(normalize(key))
        if (value != null) recordHit()
        return value
    }

    protected open fun load(key: String): Value? = TODO()
    private fun normalize(key: String): String = key.trim()
    private fun recordHit() {}
}
```

> [!warning] 易错点
> `open` 不是可见性的别名，而是在声明“子类可以替换这里的行为”。每个 open method 都需要明确的输入、输出、调用顺序与父类不变量契约。

**例外与取舍**

- framework base class（JavaFX `Application`、Android `Activity`、iOS `UIViewController`、React `Component`）本来就以继承扩展为核心；应按其规定的 lifecycle contract 使用。
- 测试不应成为随意 `open` 生产类的唯一理由；优先注入 interface 或 collaborator。

#### 36.7 Composition 与 inheritance 对照总结（p293-294）

| 维度 | Composition | Inheritance |
|---|---|---|
| 安全性 | 只依赖 composed class 的 externally observable behavior | 可能依赖 superclass 内部实现，破坏封装 |
| 灵活性 | 可组合多个对象，只选需要的能力 | 只能扩展一个 class，且拿走全部能力与契约 |
| 影响范围 | composed object 不改变外部 contract 时，调用方行为稳定 | superclass 行为改变会传播到所有 subclasses |
| 显式程度 | 必须写 receiver，来源清楚 | 可省略 receiver，代码短但难判断方法来自本类、父类、top-level 还是 extension |
| 使用成本 | 更 demanding，新增能力时通常要调整各使用点 | 父类新增实现时子类可能无需修改 |
| 多态强度 | 可通过 interface / delegation 按需获得 | 天然强多态，但 subtype 必须完整满足 superclass contract |

> [!note] 最终判断标准
> 只有存在确定的 **is-a** 关系时才使用继承；不仅语言上“像”，还要保证每个 subclass 真正“是” superclass，父类的全部 unit tests 对子类都应继续通过。这就是 Liskov substitution principle 的实用检验。

Kotlin 比一般 OOP 语言更鼓励组合：

- class 与 method 默认 `final`；
- interface delegation 是 first-class citizen；
- 多接口可表达正交能力；
- function 与 property injection 让 collaborator 很容易替换。

**例外与取舍**

- view framework 的 lifecycle 类型通常具有明确 is-a 关系，继承合理。
- 自定义可继承类型时，应从一开始为 inheritance 设计并记录契约。
- 非扩展点保持 `final`，不要把“用户可能想覆盖”当成开放一切的理由。

### Item 37：Use the data modifier to represent a bundle of data（用 data 修饰符表示一组数据）（p295）

> [!note] 规则
> 当 class 的主要职责是保存并传递一组数据，使用 `data` modifier；它会基于 primary constructor properties 生成 `toString`、`equals`、`hashCode`、`copy` 与 `componentN`。

#### 37.1 `data` 自动生成的契约（p295-296）

```kotlin
data class Player(
val id: Int,
val name: String,
val points: Int
)


val player = Player(0, "Gecko", 9999)
```

生成能力概览：

| 方法 | 基于什么生成 | 主要用途 |
|---|---|---|
| `toString()` | class name + 所有 primary constructor properties 的名称和值 | logging、debugging |
| `equals()` | 比较所有 primary constructor properties | value equality |
| `hashCode()` | 与生成的 `equals` 保持一致 | hash-based collections |
| `copy()` | 每个 constructor property 默认取当前值，可用 named arguments 覆盖 | immutable data 的非破坏性修改 |
| `componentN()` | 按 primary constructor property 的位置生成 | destructuring |

`toString`：

```kotlin
print(player) // Player(id=0, name=Gecko, points=9999)
```

`equals` 与一致的 `hashCode`：

```kotlin
player == Player(0, "Gecko", 9999) // true
player == Player(0, "Ross", 9999) // false
```

`copy`：

```kotlin
val newObj = player.copy(name = "Thor")
print(newObj) // Player(id=0, name=Thor, points=9999)
```

编译器生成的 `copy` 概念上类似：

```kotlin
// This is how `copy` is generated under the hood by
// data modifier for `Person` class looks like
fun copy(
id: Int = this.id,
name: String = this.name,
points: Int = this.points
) = Player(id, name, points)
```

`copy` 是 shallow copy；对真正 immutable object，这通常不是问题，因为共享的内部值也不会被修改。

**反例：数据束手写且遗漏一致性方法**

```kotlin
class Player(
    val id: Int,
    val name: String,
    val points: Int
)
```

两个值相同的实例默认按 identity 比较，日志也只显示类名和 hash，不符合“值对象”的使用预期。

**正例：明确声明 value-like data bundle**

```kotlin
data class Player(
    val id: Int,
    val name: String,
    val points: Int
)
```

> [!warning] 易错点
> 生成方法只考虑 primary constructor properties。类体中另加的 property 不会自动进入 `equals`、`hashCode`、`toString`、`copy` 与 `componentN` 的同一语义集合。

> [!warning] 原书注释命名不一致
> 原书解释 `Player` 的生成 `copy` 时，注释写的是 “for `Person` class”，但函数返回 `Player`；这里按原文保留并明确标记。

**例外与取舍**

- shallow copy 不会递归复制 mutable child；只要内部成员可变，两个副本仍可能共享状态。
- 不是所有 data model 都必须是 `data class`；只有当生成的 value semantics 与真实身份语义一致时才使用。

#### 37.2 `componentN` 与位置解构（p297-299）

> [!note] 机制
> data class 按 primary constructor property 的顺序生成 `component1()`、`component2()`……；destructuring declaration 只是这些调用的语法糖，因此它依赖位置，而不是变量名。

```kotlin
val (id, name, pts) = player
```

编译后概念上等价于：

```kotlin
// After compilation
val id: Int
= player.component1()
val name: String = player.component2()
val pts: Int = player.component3()
```

解构不限于 data class；任何提供 `componentN` 的类型都可使用，包括 `List` 与 `Map.Entry`：

```kotlin
val visited = listOf("China", "Russia", "India")
val (first, second, third) = visited
println("$first $second $third")
// China Russia India


val trip = mapOf(
"China" to "Tianjin",
"Russia" to "Petersburg",
"India" to "Rishikesh"
)
for ((country, city) in trip) {
println("We loved $city in $country")
// We loved Tianjin in China
// We loved Petersburg in Russia
// We loved Rishikesh in India
}
```

**优势**

- 调用方可以为解构结果选择符合局部上下文的变量名。
- 统一适用于 data class、List、`Map.Entry` 与自定义 `componentN` 类型。
- 循环中处理 key/value 等短生命周期 aggregate 很简洁。

**核心风险：位置不携带语义**

```kotlin
data class FullName(
val firstName: String,
val secondName: String,
val lastName: String
)


val elon = FullName("Elon", "Reeve", "Musk")
val (name, surname) = elon
print("It is $name $surname!") // It is Elon Reeve!
```

调用者以为第二项是 surname，实际它是 `secondName`。若 data class 调整 property 顺序，所有解构都要重新检查。

**正例：解构变量沿用 property 名称**

```kotlin
val (firstName, secondName, lastName) = elon
```

IntelliJ IDEA / Android Studio 能在解构名与 property name 不一致时提示；原书建议甚至可以把该 warning 提升为 error。

**不要为只取第一个值而解构**

```kotlin
data class User(val name: String)
val (name) = User("John")
```

尤其不要在 lambda 中这样写：

```kotlin
data class User(val name: String)


fun main() {
val user = User("John")
user.let { a -> print(a) } // User(name=John)
// Don't do that
user.let { (a) -> print(a) } // John
}
```

有些语言允许或要求 lambda argument 外的 parentheses，读者可能把 `{ (a) -> ... }` 误解成普通参数括号，而没意识到发生了 destructuring。

> [!warning] 易错点
> 解构变量名不会参与绑定；编译器按 `componentN` 顺序取值。`val (lastName, firstName) = fullName` 在类型同为 `String` 时完全可能编译，却交换语义。

**例外与取舍**

- `for ((key, value) in map)` 是稳定、局部且已形成惯例的解构，通常很清楚。
- aggregate 在创建后立即解构、字段含义由上下文明确时，位置形式可接受。
- 需要跨多行、跨层传递或长期维护时，优先 property access，减少位置耦合。

#### 37.3 Prefer data classes instead of tuples（优先 data class 而非 tuple）（p299-302）

> [!note] 规则
> `Pair` / `Triple` 只适合局部、立即命名或结构事先未知的 aggregate。只要一组值代表稳定领域概念，就定义具名 data class；Kotlin 中声明 class 的成本很低。

Kotlin 保留的 tuple 实际就是 generic data class，并带 `Serializable` 与定制 `toString`：

```kotlin
public data class Pair<out A, out B>(
public val first: A,
public val second: B
) : Serializable {


public override fun toString(): String =
"($first, $second)"
}


public data class Triple<out A, out B, out C>(
public val first: A,
public val second: B,
public val third: C
) : Serializable {


public override fun toString(): String =
"($first, $second, $third)"
}
```

Kotlin beta 曾允许用 `(Int, String, String, Long)` 一类语法定义任意 tuple，最终行为与 data class 类似，却远不如具名类型可读，因此被移除，只留下适合局部用途的 `Pair` 与 `Triple`。

**合理用途 1：立即命名值**

```kotlin
val (description, color) = when {
degrees < 5 -> "cold" to Color.BLUE
degrees < 23 -> "mild" to Color.YELLOW
else -> "hot" to Color.RED
}
```

aggregate 在同一表达式后立刻解构成 `description` 与 `color`，`Pair` 不会传播到更远 API。

**合理用途 2：事先未知的通用 aggregate**

```kotlin
val (odd, even) = numbers.partition { it % 2 == 1 }
val map = mapOf(1 to "San Francisco", 2 to "Amsterdam")
```

`partition` 是 generic library function，不可能预先知道两个 list 在每个业务场景中的领域名称；`to` 也用于临时构造 map entry。

**反例：公开返回 `Pair<String, String>` 表示姓名**

```kotlin
fun String.parseName(): Pair<String, String>? {
val indexOfLastSpace = this.trim().lastIndexOf(' ')
if(indexOfLastSpace < 0) return null
val firstName = this.take(indexOfLastSpace)
val lastName = this.drop(indexOfLastSpace)
return Pair(firstName, lastName)
}


// Usage
val fullName = "Marcin Moskała"
val (firstName, lastName) = fullName.parseName() ?: return
```

返回类型看不出它表示 full name，也看不出两个 `String` 的顺序。调用方可以无提示地写反：

```kotlin
val fullName = "Marcin Moskała"
val (lastName, firstName) = fullName.parseName() ?: return
print("His name is $firstName") // His name is Moskała
```

**正例：建立有名称、有字段语义的类型**

```kotlin
data class FullName(
val firstName: String,
val lastName: String
)


fun String.parseName(): FullName? {
val indexOfLastSpace = this.trim().lastIndexOf(' ')
if(indexOfLastSpace < 0) return null
val firstName = this.take(indexOfLastSpace)
val lastName = this.drop(indexOfLastSpace)
return FullName(firstName, lastName)
}


// Usage
val fullName = "Marcin Moskała"
val (firstName, lastName) = fullName.parseName() ?: return
```

收益几乎没有额外成本：

- 返回类型 `FullName?` 直接表达函数语义；
- 类型名比 `Pair<String, String>` 更短、更适合继续传递；
- 解构名若偏离 property name，IDE 可报警；
- 调用者还可选择 `result.firstName`，完全避开位置风险。

如果不想扩大作用域，可以把 `FullName` 设为 `private`，仅用于同一文件或 class 的局部处理。

> [!warning] 原书示例边界
> `lastName = this.drop(indexOfLastSpace)` 会保留最后一个空格；代码按原文保留。这里的设计重点是用具名类型替代 `Pair`，不是修订 name parsing 算法。

**例外与取舍**

- 临时且立即解构的两值结果，`Pair` 足够清楚。
- 标准库通用操作无法预先知道领域名，tuple 是合理中性载体。
- 一旦 tuple 出现在 public return type、被保存为属性或跨多层传递，应优先转成具名 data class。

#### 37.4 Item 37 小结（p302）

> [!abstract] 结论
> `data` modifier 适合表达 data bundle，并自动建立 value equality、可读输出、copy 与 destructuring 能力。便利的前提是这些生成行为符合真实模型；解构依赖位置，要克制使用；稳定领域概念应有自己的名称，而不是长期躲在 `Pair.first` / `second` 后面。

### Item 38：Use function types instead of interfaces to pass operations and actions（传递操作与动作时使用函数类型而非接口）（p303）

> [!note] 规则
> 仅传递一个 operation/action 时，优先使用 function type，而非只含一个 abstract method 的 SAM interface。函数类型同时接受 lambda、anonymous function、function reference 和实现函数类型的对象，表达范围更广。

#### 38.1 SAM interface 与函数类型对比（p303-305）

没有 function type 的语言常用 SAM（Single-Abstract Method）传递行为。例如点击监听器：

```kotlin
interface OnClick {
fun clicked(view: View)
}
```

函数接收这个接口时，调用方必须构造实现对象：

```kotlin
fun setOnClickListener(listener: OnClick) {
//...
}


setOnClickListener(object : OnClick {
override fun clicked(view: View) {
// ...
}
})
```

> [!info] Java SAM 例外
> 原书脚注指出：如果是 Java SAM 与 Java function，Kotlin 有专门的 SAM conversion 支持，可以直接传函数形式。这里比较的是自行设计 Kotlin API 时的常规选择。

改成 function type：

```kotlin
fun setOnClickListener(listener: (View) -> Unit) {
//...
}
```

调用方立刻获得三组传参方式。

**1. Lambda expression 或 anonymous function**

```kotlin
setOnClickListener { /*...*/ }
setOnClickListener(fun(view) { /*...*/ })
```

**2. Function reference 或 bounded function reference**

```kotlin
setOnClickListener(::println)
setOnClickListener(this::showUsers)
```

**3. 实现所声明 function type 的对象**

```kotlin
class ClickListener: (View)->Unit {
override fun invoke(view: View) {
// ...
}
}


setOnClickListener(ClickListener())
```

function type 并不强迫无名。可用 [[typealias]] 给它领域名称：

```kotlin
typealias OnClick = (View) -> Unit
```

参数本身也能命名，让 IDE 默认提示更有意义：

```kotlin
fun setOnClickListener(listener: OnClick) { /*...*/ }
typealias OnClick = (view: View)->Unit
```

lambda 还可以 destructure arguments。综合来看，function type 通常比 Kotlin SAM 提供更广的使用形式。

**反例：为一次 callback 强迫 object expression**

```kotlin
setOnClickListener(object : OnClick {
    override fun clicked(view: View) {
        showDetails(view)
    }
})
```

**正例：直接传递 action**

```kotlin
setOnClickListener { view -> showDetails(view) }
// 或
setOnClickListener(this::showDetails)
```

> [!warning] 易错点
> `typealias` 只提供源码别名，不创建新的 runtime type，也不会建立与底层 function type 不同的强类型边界。若两个 callback 具有相同签名但语义必须严格区分，单靠别名未必足够。

**例外与取舍**

- callback 需要多个方法、继承层次或明确对象身份时，interface 更合适。
- Java interoperability 可能使 `fun interface` / Java SAM 更易用，应按调用方语言权衡。
- 需要保存 state 的监听对象仍可实现 `(View) -> Unit`，函数类型并不排斥 class。

#### 38.2 多个 observer 不应挤进一个 Listener（p305）

> [!note] API 消费者视角
> 多个彼此独立的事件最好分别暴露为 function-type properties。把它们收进一个大 Listener，调用方会被迫实现不关心的方法，也无法独立替换与组合行为。

经典 Java 风格：

```kotlin
class CalendarView {
var listener: Listener? = null


interface Listener {
fun onDateClicked(date: Date)
fun onPageChanged(date: Date)
}
}
```

该形式把 date click 与 page change 捆成一个对象。下一段将继续给出分离为函数属性后的设计及其例外。

分离后的 API：

```kotlin
class CalendarView {
var onDateClicked: ((date: Date) -> Unit)? = null
var onPageChanged: ((date: Date) -> Unit)? = null
}
```

两个 action 不再被绑进同一个 listener instance，可以独立设置、替换或留空。

**反例：实现一个事件时被迫处理另一个事件**

```kotlin
calendar.listener = object : CalendarView.Listener {
    override fun onDateClicked(date: Date) {
        open(date)
    }

    override fun onPageChanged(date: Date) {
        // 当前调用方不关心，但仍必须实现
    }
}
```

**正例：每个 observer 是独立 property**

```kotlin
calendar.onDateClicked = { date -> open(date) }
calendar.onPageChanged = { date -> analytics.pageChanged(date) }
```

> [!warning] 易错点
> 分离 callbacks 不代表可以无限增加 mutable public properties。仍应控制注册、取消注册、生命周期与并发语义；本 Item 比较的是行为类型表达，不是完整事件系统设计。

#### 38.3 When should we prefer a SAM?（何时优先 SAM）（p306-307）

> [!note] 关键例外
> API 主要给 Kotlin 使用时优先 function type；API 需要由 Java 等其他语言舒服地调用时，SAM interface 可能更清晰。

Kotlin declaration 与 Java 调用对比：

```kotlin
// Kotlin
class CalendarView() {
var onDateClicked: ((date: Date) -> Unit)? = null
var onPageChanged: OnDateClicked? = null
}


interface OnDateClicked {
fun onClick(date: Date)
}


// Java
CalendarView c = new CalendarView();
c.setOnDateClicked(date -> Unit.INSTANCE);
c.setOnPageChanged(date -> {});
```

Java 看不到 Kotlin `typealias` 和参数名提示；Kotlin function type 从 Java 调用时还可能要求显式返回 `Unit.INSTANCE`。SAM 的 `void` method 则可自然写成 `date -> {}`。

**反例：忽略 Java caller experience**

```kotlin
var onDateClicked: ((date: Date) -> Unit)? = null
```

对纯 Kotlin API 很简洁，但 Java lambda 需要适配 Kotlin `Unit`。

**正例：跨语言边界提供 SAM**

```kotlin
fun interface OnDateClicked {
    fun onClick(date: Date)
}
```

> [!warning] 版本语境
> 原书展示的是普通 interface 形式；现代 Kotlin 可用 `fun interface` 明确 SAM。这里补充的写法用于理解当前语言表达，不改变原书“跨语言 API 可优先 SAM”的结论。

**例外与取舍**

- 纯 Kotlin 内部 API：function type 通常最短、最灵活。
- Java-facing public API：评估 SAM conversion、`Unit`、nullable setter 与 generated accessor 的实际调用体验。
- 若 callback 将来需要第二个方法，直接扩展 SAM 会破坏其单抽象方法性质；应提前判断它是否真的是单一 operation。

#### 38.4 Item 38 小结（p307）

> [!abstract] 结论
> 没有充分理由定义 interface 时，优先 function type。它天然接收 lambda、anonymous function、function reference 与 stateful function object；需要名称时用 typealias 和 parameter names。跨语言 API 是 SAM 最重要的合理例外。

### Item 39：Prefer class hierarchies to tagged classes（优先类层次而非带标签类）（p308）

> [!note] 规则
> 当一个 class 用固定 `mode` / `type` tag 决定完全不同的行为，并为不同模式保存互斥字段时，把每种模式拆成独立 subtype；若 variants 是封闭集合，优先 sealed hierarchy。

#### 39.1 Tagged class 的结构性问题（p308-310）

大型项目常见一个常量 tag 决定对象怎样工作。原书的测试 matcher 把四种模式塞进同一类：

```kotlin
class ValueMatcher<T> private constructor(
private val value: T? = null,
private val matcher: Matcher
){


fun match(value: T?) = when(matcher) {
Matcher.EQUAL -> value == this.value
Matcher.NOT_EQUAL -> value != this.value
Matcher.LIST_EMPTY -> value is List<*> &&
value.isEmpty()
Matcher.LIST_NOT_EMPTY -> value is List<*> &&
value.isNotEmpty()
}


enum class Matcher {
EQUAL,
NOT_EQUAL,
LIST_EMPTY,
LIST_NOT_EMPTY
}


companion object {
fun <T> equal(value: T) =
ValueMatcher<T>(value = value, matcher =
Matcher.EQUAL)


fun <T> notEqual(value: T) =
ValueMatcher<T>(value = value, matcher =
Matcher.NOT_EQUAL)


fun <T> emptyList() =
ValueMatcher<T>(matcher = Matcher.LIST_EMPTY)


fun <T> notEmptyList() =
ValueMatcher<T>(matcher =
Matcher.LIST_NOT_EMPTY)
}
}
```

**为什么有问题**

| 问题 | 在示例中的体现 |
|---|---|
| 多模式样板 | `when(matcher)` 集中处理所有分支，新增模式要修改中心类 |
| 属性使用不一致 | `value` 仅供 `EQUAL` / `NOT_EQUAL`，list 模式却也携带 nullable slot |
| 对象拥有多余属性 | 每个实例为其他 mode 的数据结构让位 |
| 状态一致性难保护 | `matcher` 与 `value` 必须形成合法组合，类型系统却允许潜在无效组合 |
| 被迫使用 factory | constructor 必须 private，再靠 factory 确保 tag 与字段对应 |
| 职责纠缠 | 完全不同的匹配算法争用同一 class 与同一个 `when` |

例如 `Matcher.EQUAL` 却没有 value、或 `LIST_EMPTY` 同时带了无意义 value，都是 tagged representation 在类型层面难以排除的状态。

**反例：tag + nullable payload**

```kotlin
private val value: T? = null
private val matcher: Matcher
```

这里 `null` 既可能表示“匹配的目标值就是 null”，也可能表示“当前 mode 不需要 value”，语义混叠。

#### 39.2 用 sealed class hierarchy 消除无效状态（p309-310）

> [!note] 正例
> 每个 mode 由单独 class 表示，只保存自己需要的数据并实现自己的行为；sealed parent 把它们组合成可多态使用的 sum type。

```kotlin
sealed class ValueMatcher<T> {
abstract fun match(value: T): Boolean


class Equal<T>(val value: T) : ValueMatcher<T>() {
override fun match(value: T): Boolean =
value == this.value
}


class NotEqual<T>(val value: T) : ValueMatcher<T>() {
override fun match(value: T): Boolean =
value != this.value
}


class EmptyList<T>() : ValueMatcher<T>() {
override fun match(value: T) =
value is List<*> && value.isEmpty()
}


class NotEmptyList<T>() : ValueMatcher<T>() {
override fun match(value: T) =
value is List<*> && value.isNotEmpty()
}
}
```

结构改善：

- `Equal` / `NotEqual` 必须携带比较目标，无法构造“缺少 value 的相等模式”。
- `EmptyList` / `NotEmptyList` 完全不声明无用 payload。
- 每个 subtype 只承担一种 matching responsibility。
- 调用方统一持有 `ValueMatcher<T>`，保留 polymorphism。
- 新模式以新类型加入，不再向一个 class 堆 tag、nullable field 和 branch。

**正例使用**

```kotlin
val matcher: ValueMatcher<List<Int>> = ValueMatcher.EmptyList()
check(matcher.match(emptyList()))
```

> [!warning] 原书类型边界
> 原书 tagged 版本的 `match(value: T?)` 接受 nullable，而 sealed 版本写成 `match(value: T)`。这是示例中的签名变化；若业务确实需要匹配 `null`，迁移层次时必须显式保留 nullable contract，不能只关注结构变漂亮。

**例外与取舍**

- tag 来自 wire format 或数据库 discriminator 时，边界 DTO 可以暂时保留 tag；进入领域层后再解析成 sealed variants。
- mode 只是一个独立参数、行为并未分裂时，不必立即建 hierarchy。
- variants 很多但每类无独立数据/行为时，enum 仍可能更简单。

#### 39.3 Sealed modifier（sealed 修饰符）（p311-312）

> [!note] sealed 的核心价值
> `abstract` 允许外部继续增加 subtype；`sealed` 封闭可选集合，使编译器知道所有 variants，`when` 覆盖完整时不需要 `else`，新增 subtype 会迫使相关分支重新处理。

可以在 hierarchy 外通过 extension 增加新操作，而无需修改每个 subtype：

```kotlin
fun <T> ValueMatcher<T>.reversed(): ValueMatcher<T> =
when (this) {
is ValueMatcher.EmptyList ->
ValueMatcher.NotEmptyList<T>()
is ValueMatcher.NotEmptyList ->
ValueMatcher.EmptyList<T>()
is ValueMatcher.Equal -> ValueMatcher.NotEqual(value)
is ValueMatcher.NotEqual -> ValueMatcher.Equal(value)
}
```

这里 `when` 无 `else` 仍可 exhaustive，因为 sealed parent 限制了 subclasses 集合。新增 variant 后，编译器会指出哪些 exhaustive `when` 需要更新。

**sealed 与 abstract 的开放方向**

| 选择 | 对扩展的态度 | 操作放置方式 |
|---|---|---|
| `sealed` | 控制 subtype 集合 | 易于在 extension / 外部函数中对所有 variants 做 exhaustive `when` |
| `abstract` | 允许其他开发者在控制范围外新增 subtype | 多态操作应声明为 abstract/open，由每个 subtype 自己实现 |

若使用 `abstract` 却把核心操作写成枚举当前已知 subclass 的 `when`，外部一增加 subtype，函数就无法正确处理；此时应把变化行为下放为 abstract method。

**反例：开放层次却假设 variants 已封闭**

```kotlin
abstract class Result
class Success : Result()
class Failure : Result()

fun Result.message(): String = when (this) {
    is Success -> "ok"
    is Failure -> "failed"
    else -> "unknown"
}
```

`else` 会吞掉未来 subtype，使新类型悄悄得到不准确行为。

**正例：按扩展方向选择设计**

```kotlin
sealed class Result
class Success : Result()
class Failure : Result()

fun Result.message(): String = when (this) {
    is Success -> "ok"
    is Failure -> "failed"
}
```

> [!warning] 版本语境
> 原书写道 sealed class 禁止在“该文件”外定义 subclass；Kotlin 后续版本对 sealed class/interface 的直接子类位置规则已有演进。复习本章时应抓住稳定语义：sealed hierarchy 是受编译器约束的封闭变体集合；具体作用域以项目 Kotlin 版本文档为准。

**例外与取舍**

- 需要第三方扩展 subtype 的 public framework contract 应使用 abstract/open，而不是 sealed。
- 需要频繁增加 operation、variants 稳定时，sealed + external exhaustive function 很便利。
- variants 经常扩展、operation 相对稳定时，把 operation 定义为 abstract member 往往更符合开放方向。

#### 39.4 Tagged classes are not the same as state pattern（带标签类不等于状态模式）（p312-314）

> [!note] 区分
> Tagged class 是一个对象内部用 tag 承载互斥职责；[[状态模式]] 则是更大对象持有一个可替换 state object，并在运行过程中切换该 state。状态对象本身仍应优先用 sealed hierarchy，而不是 tagged class。

运动应用包含准备、运动、完成三个状态：

```kotlin
sealed class WorkoutState


class PrepareState(val exercise: Exercise) :
WorkoutState()


class ExerciseState(val exercise: Exercise) :
WorkoutState()


object DoneState : WorkoutState()


fun List<Exercise>.toStates(): List<WorkoutState> =
flatMap { exercise ->
listOf(PrepareState(exercise),
ExerciseState(exercise))
} + DoneState


class WorkoutPresenter( /*...*/ ) {
private var state: WorkoutState = states.first()


//...
}
```

区别在于：

- state 是 `WorkoutPresenter` 这个更大对象的一部分；presenter 还有其他职责。
- `state` 会随流程变化，而每个 concrete state object 更适合作为 immutable value。
- 改变状态时，替换单一 read-write property，而不是修改一个对象内部的 tag 与一组互斥字段。

状态变化还可被观察以更新 view：

```kotlin
private var state: WorkoutState by
Delegates.observable(states.first()) { _, _, _ ->
updateView()
}
```

**反例：用多个 flags 表示互斥阶段**

```kotlin
class WorkoutPresenter {
    var preparing: Boolean = false
    var exercising: Boolean = false
    var done: Boolean = false
}
```

这允许 `preparing` 与 `done` 同时为 `true`，产生非法状态组合。

**正例：单一属性持有一个 sealed state**

```kotlin
private var state: WorkoutState = states.first()
```

一次只能持有一个 variant，类型层次还确保每种状态只保存自己需要的数据。

> [!warning] 易错点
> “state 会变化”不意味着 state object 自身也应 mutable。更容易推理的做法是：concrete state immutable；需要转换时替换容器对象的 `state` property。

**例外与取舍**

- 只有两个简单状态且没有专属数据/行为时，Boolean 或 enum 可能足够。
- 状态数增加、每个状态带不同数据、转换会驱动 UI 时，sealed hierarchy 的收益显著。
- observable delegate 只负责通知；状态转换是否合法仍需 presenter 自己维护。

#### 39.5 Item 39 小结（p314）

> [!abstract] 结论
> Kotlin 用 type hierarchy 替代 tagged class，通常以 sealed class 表达 [[和类型]]（sum type）。这不与 State Pattern 冲突：实现 state 时，同样优先把 concrete states 建成 sealed hierarchy，再由宿主对象保存和替换当前 state。

### Item 40：Respect the contract of equals（遵守 equals 契约）（p315）

> [!note] 前半篇覆盖范围
> 本语料只包含 Item 40 的开头与 equality 分类；`equals` 的完整契约在后续页，不在本次输入中。以下仅整理已出现内容，不补写未提供的小节。

#### 40.1 Equality：结构相等与引用相等（p315）

Kotlin 所有对象都继承 `Any`，其中三个方法具有长期建立的 contracts：

- `equals`
- `hashCode`
- `toString`

这些契约从 Java 早期就存在，许多对象和函数依赖它们。违反契约会使集合、比较或其他标准操作失效，因此 override 之前必须阅读官方文档与父类型说明。

Kotlin 有两种 equality：

| 类型 | 运算符 | 判定含义 |
|---|---|---|
| Structural equality | `==` / `!=` | 基于 `equals` 判断值语义 |
| Referential equality | `===` / `!==` | 两侧是否指向同一个 object |

`a == b` 的安全调用语义：

```kotlin
// a 非 nullable 时
 a.equals(b)

// a 可为 null 时
 a?.equals(b) ?: (b === null)
```

**为什么区分**

- value object 通常关心内容是否相同，应使用 structural equality。
- object identity 场景关心是否同一实例，应使用 referential equality。
- `==` 对 nullable receiver 做了空安全展开，调用方不必手写 null branch。

**反例：用 identity 判断值对象**

```kotlin
val a = Player(0, "Gecko", 9999)
val b = Player(0, "Gecko", 9999)
check(a === b) // 两个独立实例，不成立
```

**正例：按 data class 的值语义比较**

```kotlin
val a = Player(0, "Gecko", 9999)
val b = Player(0, "Gecko", 9999)
check(a == b)
```

> [!warning] 易错点
> `==` 在 Kotlin 中不是 Java 那种直接引用比较；它会调用 null-safe `equals`。需要判断同一对象实例时才使用 `===`。前半篇没有提供 reflexive、symmetric、transitive、consistent 等后续完整条款，不能把本节当成 Item 40 全章笔记。

**例外与取舍**

- singleton、对象图节点身份或缓存命中诊断可能需要 `===`。
- 业务 value semantics 应通过一致的 `equals` / `hashCode` 建立；不要混用两种 equality 来碰运气。

---

---


> [!abstract] 本篇主线（p316-351）
> 本篇是第 6 章的后半段，主线是**「对象与对象之间的三大关系契约，以及 API 该放在类里还是类外」**：
> 1. **Item 40 equals 契约** —— `Any` 默认给的是[[引用相等]]（`===` 语义），`data class` 给的是**主构造属性全量相等**；只有当这两者都不合适时才手写 `equals`。一旦手写，就必须满足**自反 / 对称 / 传递 / 一致 / 不等于 null** 五条。
> 2. **Item 41 hashCode 契约** —— [[hashCode]] 存在的唯一理由是[[哈希表]]（Kotlin/JVM 默认 `LinkedHashSet` / `LinkedHashMap` 底层就是它）。契约只有两条，但第二条（`equals` 相等 ⟹ hash 相等）最常被忘；此外还有一条**非强制但决定性能**的要求：hash 要尽量分散。
> 3. **Item 42 compareTo 契约** —— [[compareTo]] 不在 `Any` 里，它来自 [[Comparable]]\<T> 并被 `<` `>` `<=` `>=` 翻译调用。契约是**反对称 / 传递 / 完全性（connex）**。Kotlin 里的主流做法其实**不是实现它**，而是用 `sortedBy` / `sortedWith(compareBy{...})` 按场景临时指定顺序。
> 4. **Item 43 扩展抽取非核心 API** —— 成员与[[扩展函数]]五处关键差异：需 import、**非虚**、成员优先级更高、定义在**类型**上、不出现在类引用里。
> 5. **Item 44 避免成员扩展** —— 成员扩展（在类/接口内部声明的扩展）只在 DSL 场景合理；**绝不能为了"限制可见性"而把它写成成员**，那根本限制不住，只会让调用方被迫提供两个 receiver。
>
> **一句话记忆**：`equals` / `hashCode` / `compareTo` 三者必须**互相一致**——相等的对象 hash 必须相等、比较结果为 0 的对象 `equals` 必须为 true；而"哪些 API 属于类"这个问题，答案是**核心的留下，非核心的抽成扩展**。

> [!tip] 复习路线建议
> - 先默背三大契约的条目名（自反/对称/传递/一致；一致 + equals 一致；反对称/传递/完全），再默背每一条对应的**经典反例**（`Time` / `Complex` / `Date`-`DateTime`）。
> - `java.net.URL.equals` 是全书点名的**真实世界反面教材**，面试与 code review 高频引用。
> - Item 41 的 `Proper` vs `Terrible` 实验数据（0 次 vs 50116683 次 `equals` 调用）是本段唯一一组硬数字，务必记住量级。
> - Item 43/44 合起来看：43 说"该抽就抽"，44 说"别抽成成员扩展"——两者不矛盾，抽到**顶层 + 可见性修饰符**才是正解。

---

## 后半篇结构概览（p316-351）
| Item | 主题 | 起始页 | 核心问题 |
|---|---|---|---|
| Item 40 | Respect the contract of equals | p316 | 手写 `equals` 必须满足哪五条？ |
| Item 41 | Respect the contract of hashCode | p329 | 为什么 `equals` 相等必须 hash 相等？ |
| Item 42 | Respect the contract of compareTo | p339 | 什么时候该给类一个"自然顺序"？ |
| Item 43 | Consider extracting non-essential parts of your API into extensions | p343 | 成员 vs 扩展，差在哪五点？ |
| Item 44 | Avoid member extensions | p348 | 为什么不要用成员扩展限制可见性？ |

---

## Item 40：遵守 equals 的契约（p316）

### 40.1 `==` 的类型限制：不是同类型就编译不过（p316）

`equals` 定义在 `[[Any]]` 上（`Any` 是**所有类的父类**），所以理论上任意两个对象都能比较相等。但 Kotlin 的 `==` / `===` **运算符**要求两侧必须有类型关系：

```kotlin
open class Animal
class Book

Animal() == Book()
// Error: Operator == cannot be
// applied to Animal and Book

Animal() === Book() // Error: Operator === cannot be
// applied to Animal and Book
```

只有**同类型**，或**一个是另一个的子类型**才允许：

```kotlin
class Cat: Animal()

Animal() == Cat()
// OK, because Cat is a subclass of
// Animal

Animal() === Cat() // OK, because Cat is a subclass of
// Animal
```

> [!note] 这个限制的理由
> 比较两个**完全无关类型**的对象是否相等**没有意义**——这一点在讲完 `equals` 契约后会自然明白（因为 `equals` 的实现几乎总是 `other is MyType`）。

### 40.2 为什么需要自定义 equals：三种"相等"语义（p316-318）

| 相等语义 | 来源 | 判定方式 | 适用对象 |
|---|---|---|---|
| **默认（引用相等）** | `Any.equals` 默认实现 | 就是 `===`，比是不是**同一个实例** | 活动型对象：数据库连接、repository、thread |
| **data class 相等** | `data` 修饰符自动生成 | 主构造函数的**全部属性**逐一相等 | 数据模型 / data holder |
| **自定义相等** | 手写 `override fun equals` | 自己定（如只比 `id`） | 上面两种都不合适的场合 |

**默认（引用）相等**：每个对象默认都是**唯一的**。

```kotlin
class Name(val name: String)

val name1 = Name("Marcin")
val name2 = Name("Marcin")
val name1Ref = name1

name1 == name1 // true
name1 == name2 // false
name1 == name1Ref // true

name1 === name1 // true
name1 === name2 // false
name1 === name1Ref // true
```

**data class 相等**：

```kotlin
data class FullName(val name: String, val surname: String)

val name1 = FullName("Marcin", "Moskała")
val name2 = FullName("Marcin", "Moskała")
val name3 = FullName("Maja", "Moskała")

name1 == name1 // true
name1 == name2 // true, because data are the same
name1 == name3 // false

name1 === name1 // true
name1 === name2 // false
name1 === name3 // false
```

> [!note] data class 相等的隐藏用途：跳过冗余属性
> 如果类里有**缓存字段**或**脏标记**这类不该参与比较的属性，把它们**不写进主构造函数**即可——`data class` 生成的 `equals` 只比较主构造属性。

手写版：

```kotlin
class DateTime(
    /** The millis from 1970-01-01T00:00:00Z */
    private var millis: Long = 0L,
    private var timeZone: TimeZone? = null
) {
    private var asStringCache = ""
    private var changed = false

    override fun equals(other: Any?): Boolean =
        other is DateTime &&
        other.millis == millis &&
        other.timeZone == timeZone

    //...
}
```

用 `data` 修饰符达到同样效果：

```kotlin
data class DateTime(
    private var millis: Long = 0L,
    private var timeZone: TimeZone? = null
) {
    private var asStringCache = ""
    private var changed = false

    //...
}
```

> [!warning] `copy` 不会复制主构造之外的属性
> `data class` 的 `copy` **只复制主构造函数里声明的属性**。`asStringCache`、`changed` 这类字段在 `copy` 后会丢失。
> 上述写法**只有在这些附加属性真的是冗余的**（丢了对象也能正常工作）时才正确。

### 40.3 什么时候才需要自己实现 equals（p318-319）

需要手写 `equals` 的三种情形：

1. 需要**不同于默认**的逻辑（如按 `id` 判等）；
2. 只比较**属性的一个子集**；
3. 不想让这个类成为 `data class`，或**要比较的属性不在主构造函数里**。

```kotlin
class User(
    val id: Int,
    val name: String,
    val surname: String
) {
    override fun equals(other: Any?): Boolean =
        other is User && other.id == id

    override fun hashCode(): Int = id
}
```

> [!note] `User` 按 `id` 判等是本书反复使用的例子
> 领域建模里"两个 User 只要 `id` 相同就是同一个人"是很常见的合理假设；注意这里 **`hashCode` 必须同步返回 `id`**（见 Item 41）。

### 40.4 equals 契约的正式五条（p319-320）

Kotlin 1.3.11 里 `equals` 的注释（格式化后）：

| 性质 | 英文 | 表述 |
|---|---|---|
| **自反性** | Reflexive | 对任意非 null 的 `x`，`x.equals(x)` 必须返回 `true` |
| **对称性** | Symmetric | 对任意非 null 的 `x`、`y`，`x.equals(y)` 为 true **当且仅当** `y.equals(x)` 为 true |
| **传递性** | Transitive | 对任意非 null 的 `x`、`y`、`z`，若 `x.equals(y)` 且 `y.equals(z)` 都为 true，则 `x.equals(z)` 必须为 true |
| **一致性** | Consistent | 对任意非 null 的 `x`、`y`，只要参与比较的信息未被修改，多次调用 `x.equals(y)` 必须**始终**返回同一结果 |
| **不等于 null** | Never equal to null | 对任意非 null 的 `x`，`x.equals(null)` 必须返回 `false` |

> [!note] 还有一条"非官方但同样重要"的要求
> 此外我们还期望 `equals`、`toString`、`hashCode` **要快**。这不是官方契约的一部分，但要是为了判断两个元素相等得等上几秒钟，那会非常出人意料。
> 这三条要求是**从一开始就存在**的假设（Java 时代亦然），如今大量已有对象都依赖这些假设。

### 40.5 违反自反性 + 一致性：Time 反例（p320-321）

```kotlin
// DO NOT DO THIS!
class Time(
    val millisArg: Long = -1,
    val isNow: Boolean = false
) {
    val millis: Long get() =
        if (isNow) System.currentTimeMillis()
        else millisArg

    override fun equals(other: Any?): Boolean =
        other is Time && millis == other.millis
}

val now = Time(isNow = true)
now == now // Sometimes true, sometimes false
List(100000) { now }.all { it == now }
// Most likely false
```

**内部机制**：`millis` 是个 getter，**每次取值都重新读系统时钟**，两次调用之间时间已经走掉了。于是 `now == now` 里左右两边读到的毫秒数不同。

后果：

```kotlin
val now1 = Time(isNow = true)
val now2 = Time(isNow = true)
assertEquals(now1, now2)
// Sometimes passes, sometimes not
```

> [!warning] 自反性被破坏的连锁后果
> 一个对象**不等于它自己**时：
> - 即使它确实在集合里，`contains` 也**可能找不到**它；
> - 大多数单元测试的断言也会失效。
> 而且这里结果还**不一致**（同时违反第五条），结果是**不可信的**——你永远分不清"结果正确"还是"恰好这次不一致"。

**修正方向**：先分别判断"是否表示当前时间"，不是再比时间戳。但这是典型的 **tagged class**（带标签的类），按 Item 39（Prefer class hierarchies to tagged classes）**更好的做法是用类继承体系**：

```kotlin
sealed class Time
data class TimePoint(val millis: Long): Time()
object Now: Time()
```

### 40.6 违反对称性：Complex 接受 Double（p321-323）

```kotlin
class Complex(
    val real: Double,
    val imaginary: Double
) {
    // DO NOT DO THIS, violates symmetry
    override fun equals(other: Any?): Boolean {
        if (other is Double) {
            return imaginary == 0.0 && real == other
        }
        return other is Complex &&
            real == other.real &&
            imaginary == other.imaginary
    }
}
```

问题在于 **`Double` 并不接受与 `Complex` 相等**，于是结果取决于**元素顺序**：

```kotlin
Complex(1.0, 0.0).equals(1.0) // true
1.0.equals(Complex(1.0, 0.0)) // false
```

```kotlin
val list = listOf<Any>(Complex(1.0, 0.0))
list.contains(1.0) // Currently on the JVM this is false,
// but it depends on the collection’s implementation
// and should not be trusted to stay the same
```

> [!warning] 不对称的 equals 是"定时炸弹"
> 一旦你的对象被**别的**对象拿去比较，结果就取决于对方是写 `x == y` 还是 `y == x`。
> - 这个事实**没有文档记录**，也不属于契约——对象作者**默认你是对称的**；
> - 对方某次重构时**随时可能调换顺序**，你的代码就悄悄失效；
> - 这类错误**极难调试**。

**通用解法：不要接受不同类之间的相等**。作者说他自己**从没见过**合理的例外。注意 Kotlin 里相似的类本来就互不相等：`1` 不等于 `1.0`，`1.0` 不等于 `1.0F`——它们是不同类型，甚至**不可比较**。而且 Kotlin 不允许在没有共同父类（`Any` 除外）的两个类型之间用 `==`：

```kotlin
Complex(1.0, 0.0) == 1.0 // ERROR
```

### 40.7 违反传递性：Date / DateTime 继承反例（p323-326）

```kotlin
open class Date(
    val year: Int,
    val month: Int,
    val day: Int
) {
    // DO NOT DO THIS, symmetric but not transitive
    override fun equals(o: Any?): Boolean = when (o) {
        is DateTime -> this == o.date
        is Date -> o.day == day && o.month == month &&
            o.year == year
        else -> false
    }

    // ...
}

class DateTime(
    val date: Date,
    val hour: Int,
    val minute: Int,
    val second: Int
): Date(date.year, date.month, date.day) {
    // DO NOT DO THIS, symmetric but not transitive
    override fun equals(o: Any?): Boolean = when (o) {
        is DateTime -> o.date == date && o.hour == hour &&
            o.minute == minute && o.second == second
        is Date -> date == o
        else -> false
    }

    // ...
}
```

**为什么会炸**：比较两个 `DateTime` 时检查的属性，比比较 `DateTime` 和 `Date` 时**更多**。于是两个"同一天但不同时刻"的 `DateTime` 互不相等，但它们**都等于同一个 `Date`**：

```kotlin
val o1 = DateTime(Date(1992, 10, 20), 12, 30, 0)
val o2 = Date(1992, 10, 20)
val o3 = DateTime(Date(1992, 10, 20), 14, 45, 30)

o1 == o2 // true
o2 == o3 // true
o1 == o3 // false <- So equality is not transitive
```

> [!warning] "只和同类型比较"在这里没救场
> 这里的规则失效是因为**用了继承**。这种继承违反了 **[[里氏替换原则]]（Liskov substitution principle）**，本来就不该这么用。
> 正确做法按 Item 36（Prefer composition over inheritance）**改用组合**，并且**不要比较两个不同类型的对象**：

```kotlin
data class Date(
    val year: Int,
    val month: Int,
    val day: Int
)

data class DateTime(
    val date: Date,
    val hour: Int,
    val minute: Int,
    val second: Int
)

val o1 = DateTime(Date(1992, 10, 20), 12, 30, 0)
val o2 = Date(1992, 10, 20)
val o3 = DateTime(Date(1992, 10, 20), 14, 45, 30)

o1.equals(o2) // false
o2.equals(o3) // false
o1 == o3 // false

o1.date.equals(o2) // true
o2.equals(o3.date) // true
o1.date == o3.date // true
```

### 40.8 一致性与"不等于 null"（p326-327）

- **一致性**：对两个对象调用 `equals` 应始终返回同一结果，**除非其中一个被修改**。对于[[不可变对象]]，结果**永远不变**。换句话说，我们期望 `equals` 是个**纯函数**（不修改对象状态），结果只取决于**输入和 receiver 的状态**。前面那个 `Time` 类就违反了这条。
- **不等于 null**：`x.equals(null)` 必须返回 `false`。这很重要，因为 `null` 应该是**唯一的**，任何对象都不该等于它。

### 40.9 真实反面教材：`java.net.URL.equals`（p327-328）

```kotlin
import java.net.URL

fun main() {
    val enWiki = URL("https://en.wikipedia.org/")
    val wiki = URL("https://wikipedia.org/")
    println(enWiki == wiki)
}
```

**内部机制**：两个 `java.net.URL` 的相等性依赖**网络操作**——两个主机名只要能解析成**相同的 IP 地址**就算相等。

结果**不一致**：正常情况下应该打印 `true`；但**断网时打印 `false`**。

> [!warning] 这个设计的三大问题（本书逐条列出）
> 1. **行为不一致** —— 有网时相等、无网时不相等；而且 IP 会随时间/网络变化，两个 URL 可能**在这个网络相等、在那个网络不相等**。
> 2. **网络慢，而 `equals`/`hashCode` 必须快** —— 检查一个 URL 是否在 list 里，需要对**每个元素**发起一次网络调用。在 Android 这类平台上**主线程禁止网络操作**，于是连"往 URL 的 set 里加个元素"都得另起线程。
> 3. **语义与 HTTP 虚拟主机冲突** —— IP 相同**不代表内容相同**，虚拟主机允许互不相关的站点共用 IP，这个方法会把两个毫无关系的 URL 判为相等。

> [!note] 修复情况
> Android 在 **4.0（Ice Cream Sandwich）** 修掉了这个问题：从该版本起，URL 只有在**主机名相等**时才相等。
> 在其他平台用 Kotlin/JVM 时，**推荐用 `java.net.URI` 代替 `java.net.URL`**。

### 40.10 如何实现 equals：本书的建议（p328）

1. **除非有充分理由，否则不要自己实现 `equals`** —— 优先用默认相等或 `data class` 相等。
2. 确实需要自定义时，**逐条检查**自反、对称、传递、一致。
3. 把这样的类设为 **`final`**；或者警惕子类不要改变相等性的行为。
4. **自定义相等 + 支持继承 很难同时做好**，有人说这是不可能的⁵³。而 **`data class` 是 `final` 的**。

> [!note] 脚注 ⁵³ 引自 Effective Java 第三版 Item 10
> *"There is no way to extend an instantiable class and add a value component while preserving the equals contract, unless you're willing to forgo the benefits of object-oriented abstraction."*
> （无法在继承一个可实例化类并加入新值组件的同时还保持 `equals` 契约，除非你愿意放弃面向对象抽象带来的好处。—— Joshua Bloch）

---

## Item 41：遵守 hashCode 的契约（p329）

> [!abstract] 本 Item 主线
> 先回答「**为什么需要 `hashCode`**」（因为[[哈希表]]），再给出「**契约只有两条**」，最后强调那条**不在契约里却决定生死**的要求：**散列要足够分散**。

### 41.1 哈希表解决的是什么问题（p329）

需求：一个集合既要**快速添加**又要**快速查找**元素（典型就是 set / map，两者都不允许重复，所以每次 add 前都要**先找一遍有没有相等的**）。

| 底层结构 | 查"是否包含" 的代价 | 问题 |
|---|---|---|
| 数组 / 链表 | 必须**逐个**与目标比较 | 百万条文本就要比一百万次，非常耗时 |
| **哈希表** | 先算 hash 定位**桶**，只比桶内元素 | 快得多 |

[[哈希函数]]必须满足：

- **硬性**：对相等的元素**必须永远返回同一个值**；
- **软性（越满足越好）**：① 快；② 理想情况下**不等的元素返回不同值**，至少要有**足够的差异性把冲突降到最低**。

**机制**：hash 函数给每个元素分配一个数字 ⟹ 按数字**分桶**；桶存放在一个**数组**里（数组大小 = 桶数），这个结构就叫**哈希表**。

- 添加：算 hash ⟹ 用结果当数组下标找到桶 ⟹ 放进去；
- 查找：同样方式找到桶 ⟹ **只和这个桶里的元素比较**；其它桶**不需要查**，因为 hash 函数对相等元素必返回同值。

**收益量化**（原文给出的例子）：1,000,000 个元素 + 1,000 个桶 ⟹ 查重平均只需比较约 **1,000** 个元素，而获得这一提升的**代价极小**。

### 41.2 分桶实例（p330-331）

假设 4 个桶，hash 函数给出：

| Text | Hash code |
|---|---|
| "How much wood would a woodchuck chuck" | 3 |
| "Peter Piper picked a peck of pickled peppers" | 2 |
| "Betty bought a bit of butter" | 1 |
| "She sells seashells by the seashore" | 2 |

建出来的哈希表：

| Index | Object to which hash table points |
|---|---|
| 0 | [] |
| 1 | ["Betty bought a bit of butter"] |
| 2 | ["Peter Piper picked a peck of pickled peppers", "She sells seashells by the seashore"] |
| 3 | ["How much wood would a woodchuck chuck"] |

于是检查新文本时：hash == 0 ⟹ **直接判定不在表内**；1 或 3 ⟹ 只需比 1 个文本；2 ⟹ 比 2 个文本。

> [!info] 建议复习原书图表：第 330-331 页 - 哈希表分桶示意表
> 核心结论：**分桶把"全表扫描"降级为"桶内扫描"**，其正确性完全依赖「相等元素必有相同 hash」这一条；桶内的元素个数（冲突程度）直接决定查找成本。

这个思路在技术上极其普遍：数据库、许多互联网协议、以及**很多语言的标准库集合**都用它。Kotlin/JVM 里**默认的 set（`LinkedHashSet`）和默认的 map（`LinkedHashMap`）都在用它**，hash 值由 `hashCode` 函数产出⁵⁴。

> [!note] 脚注 ⁵⁴：`hashCode` 返回 32 位有符号整数怎么办？
> `Int` 意味着 **4294967296 个桶**，对一个可能只装 1 个元素的 set 来说太多了。解决办法是一次**变换**把这个数缩得很小；需要时算法会**扩大哈希表**（通过变换并把所有元素重新分配到新桶）。

### 41.3 可变性问题：hash 只在加入时算一次（p331-332）

**关键点**：元素的 hash **只在它被加入时计算一次**。元素**后续发生变更时不会被搬移**。所以 `LinkedHashSet` 和 `LinkedHashMap` 的 key 在**加入后被修改**就会行为异常：

```kotlin
data class FullName(
    var name: String,
    var surname: String
)

val person = FullName("Maja", "Markiewicz")
val s = mutableSetOf<FullName>()
s.add(person)
person.surname = "Moskała"
print(person) // FullName(name=Maja, surname=Moskała)
print(person in s) // false
print(s.first() == person) // true
```

> [!warning] 与 Item 1（Limit mutability）呼应
> **可变对象不要用在基于 hash 的数据结构里**，也不要用在任何"按可变属性组织元素"的数据结构里。
> 不要用可变元素做 set 的元素或 map 的 key；**至少**不要修改已经放进这类集合的元素。这也是**推广不可变对象的一个好理由**。
> 注意上面最后一行的诡异结果：`person in s` 是 `false`，但 `s.first() == person` 是 `true`——对象明明"相等"，却"找不到"。

### 41.4 hashCode 的正式契约（p332-333）

Kotlin 1.3.11 的正式契约，只有两条：

1. **一致性**：在同一个对象上多次调用 `hashCode`，只要**参与 `equals` 比较的信息未被修改**，必须始终返回**同一个整数**。
2. **与 equals 一致**：如果两个对象按 `equals` 相等，那么对这两个对象分别调用 `hashCode` **必须得到相同的整数结果**。

> [!warning] 第 2 条是开发者最常忘的一条（作者特别强调）
> `hashCode` **永远必须与 `equals` 保持一致**：相等的元素**必须**有相同的 hash code。
> 否则，元素会在**底层使用哈希表的集合里丢失**：

```kotlin
class FullName(
    var name: String,
    var surname: String
) {
    override fun equals(other: Any?): Boolean =
        other is FullName
        && other.name == name
        && other.surname == surname
}

val s = mutableSetOf<FullName>()
s.add(FullName("Marcin", "Moskała"))
val p = FullName("Marcin", "Moskała")
print(p in s) // false
print(p == s.first()) // true
```

### 41.5 第三条"非强制但决定性能"的要求：散列要分散（p333-335）

`hashCode` 应该**尽可能把元素打散**，不同元素应**尽可能有不同 hash 值**。

**为什么**：很多不同元素被塞进同一个桶 ⟹ **用哈希表就没有意义了**。极端例子是让 `hashCode` **永远返回同一个数**——所有元素都在一个桶里。这**满足正式契约，但完全没用**。

> [!info] 建议复习原书图表：第 334-335 页 - `Proper` vs `Terrible` 的 `equals` 调用次数对比
> 核心结论：**hash 分布质量直接量化为 `equals` 的调用次数**。10,000 个元素建 set，`Proper` 全程 0 次 `equals` 调用，`Terrible` 触发 **50,116,683** 次——差了 7 个数量级。

对比代码（两个类都给 `equals` 加了计数器）：

```kotlin
class Proper(val name: String) {

    override fun equals(other: Any?): Boolean {
        equalsCounter++
        return other is Proper && name == other.name
    }

    override fun hashCode(): Int {
        return name.hashCode()
    }

    companion object {
        var equalsCounter = 0
    }
}

class Terrible(val name: String) {
    override fun equals(other: Any?): Boolean {
        equalsCounter++
        return other is Terrible && name == other.name
    }

    // Terrible choice, DO NOT DO THAT
    override fun hashCode() = 0

    companion object {
        var equalsCounter = 0
    }
}
```

实测数据（`List(10000) { ... }.toSet()`）：

| 操作 | `Proper`（hash 正常） | `Terrible`（`hashCode() = 0`） |
|---|---|---|
| 建 10000 元素的 set | `equalsCounter` = **0** | `equalsCounter` = **50116683** |
| 查"存在的"元素 `"9999"` | 命中 `true`，`equals` 调用 **1** 次 | 命中 `true`，`equals` 调用 **4324** 次 |
| 查"不存在的"元素 `"A"` | 未命中 `false`，`equals` 调用 **0** 次 | 未命中 `false`，`equals` 调用 **10001** 次 |

```kotlin
val properSet = List(10000) { Proper("$it") }.toSet()
println(Proper.equalsCounter) // 0
val terribleSet = List(10000) { Terrible("$it") }.toSet()
println(Terrible.equalsCounter) // 50116683

Proper.equalsCounter = 0
println(Proper("9999") in properSet) // true
println(Proper.equalsCounter) // 1

Proper.equalsCounter = 0
println(Proper("A") in properSet) // false
println(Proper.equalsCounter) // 0

Terrible.equalsCounter = 0
println(Terrible("9999") in terribleSet) // true
println(Terrible.equalsCounter) // 4324

Terrible.equalsCounter = 0
println(Terrible("A") in terribleSet) // false
println(Terrible.equalsCounter) // 10001
```

> [!note] 怎么读这张表
> - `Proper` 查不存在的元素只花 **0 次** `equals`：hash 算出来的桶是空的，**直接判定不存在**。
> - `Terrible` 查不存在的元素要花 **10001 次**：所有元素都在 0 号桶，只能**线性扫完整个桶**才知道没有。
> - 建 set 时 `Terrible` 的 50116683 ≈ 10000² / 2 量级，正是**逐个元素与桶内已有元素全比较**的累计结果。

### 41.6 如何实现 hashCode（p336-338）

**总原则**：

1. 用 `data` 修饰符时，会**同时生成 `equals` 和与之一致的 `hashCode`**；
2. **没有自定义 `equals` 时，不要自定义 `hashCode`**（除非你非常清楚在做什么且有充分理由）；
3. 有自定义 `equals` 时，实现 `hashCode` 使其**对相等元素永远返回同一个值**。

**典型算法**：如果 `equals` 是比较若干"重要属性"，那 `hashCode` 就用**这些属性的 hash 码**合成。合成方式是**累加到 `result`，每加一个就把 `result` 乘以 31**。

> [!note] 为什么是 31
> 不必非得是 31，但它的特性（奇素数、可被 JVM 优化为移位减法）使它适合这个用途；用得太多，如今已经可以**当成一种约定**。
> **`data` 修饰符生成的 hash 码也遵循这个约定**。

```kotlin
class DateTime(
    private var millis: Long = 0L,
    private var timeZone: TimeZone? = null
) {
    private var asStringCache = ""
    private var changed = false

    override fun equals(other: Any?): Boolean =
        other is DateTime &&
        other.millis == millis &&
        other.timeZone == timeZone

    override fun hashCode(): Int {
        var result = millis.hashCode()
        result = result * 31 + timeZone.hashCode()
        return result
    }
}
```

**Kotlin/JVM 上的现成工具**：`Objects.hash` 用同样的算法计算多个对象的 hash：

```kotlin
override fun hashCode(): Int =
    Objects.hash(timeZone, millis)
```

**Kotlin 标准库里没有这个函数**；如果在其它平台需要，可以自己实现（原文命名略有不一致，见下方 warning）：

```kotlin
override fun hashCode(): Int =
    hashCodeFrom(timeZone, millis)

inline fun hashCodeOf(vararg values: Any?) =
    values.fold(0) { acc, value ->
        (acc * 31) + value.hashCode()
    }
```

> [!warning] 原文此处命名不一致（如实标注，不做修正）
> 上一行调用写的是 `hashCodeFrom(timeZone, millis)`，紧接着定义的函数却叫 `hashCodeOf`——**原文前后不一致**，这里按原样保留。

**为什么标准库不提供**：因为我们**很少需要自己实现 `hashCode`**。比如上面那个 `DateTime`，与其手写 `equals` + `hashCode`，不如直接用 `data`：

```kotlin
data class DateTime2(
    private var millis: Long = 0L,
    private var timeZone: TimeZone? = null
) {
    private var asStringCache = ""
    private var changed = false
}
```

> [!note] Item 41 落点
> 最重要的规则只有一句：**`hashCode` 必须永远与 `equals` 一致，对相等元素永远返回同一个值**。

---

## Item 42：遵守 compareTo 的契约（p339）

### 42.1 compareTo 不在 Any 里，而是运算符（p339）

`[[compareTo]]` **不在 `Any` 类中**。它是 Kotlin 里的一个**运算符**，被翻译成数学比较符号：

```kotlin
obj1 > obj2 // Translates to obj1.compareTo(obj2) > 0
obj1 < obj2 // Translates to obj1.compareTo(obj2) < 0
obj1 >= obj2 // Translates to obj1.compareTo(obj2) >= 0
obj1 <= obj2 // Translates to obj1.compareTo(obj2) <= 0
```

它也定义在 `[[Comparable]]<T>` 接口里。当一个对象实现了这个接口，或者有一个名为 `compareTo` 的 operator 方法，就意味着这个对象**有自然顺序（natural order）**。

### 42.2 compareTo 的三条契约（p339）

| 性质 | 表述 | 为什么重要 |
|---|---|---|
| **反对称性** Antisymmetric | 若 `a >= b` 且 `b >= a`，则 `a == b` | 比较与相等之间**存在关系**，二者必须互相一致 |
| **传递性** Transitive | 若 `a >= b` 且 `b >= c`，则 `a >= c`（`>` 同理） | 没有它，**某些排序算法可能永远排不完** |
| **完全性** Connex | 任意两个元素之间必须**都有**关系：要么 `a >= b`，要么 `b >= a` | 若两个元素之间没有关系，quicksort / 插入排序这类经典算法**用不了**，只能改用偏序专用算法（如**拓扑排序**） |

> [!note] Kotlin 里"完全性"是类型系统免费送的
> 在 Kotlin 中这一条**由类型系统保证**：`compareTo` 返回 `Int`，而**每个 `Int` 要么是正数、要么是负数、要么是 0**——不可能出现"没关系"这种第四种结果。

### 42.3 我们真的需要 compareTo 吗？—— 大多数时候不需要（p340-341）

> [!note] 核心主张
> 在 Kotlin 里我们**很少自己实现 `compareTo`**。相比"假定一个全局唯一的自然顺序"，**按场景逐个指定顺序**能给我们**更多自由**。

**按 key 排序** —— `sortedBy`：

```kotlin
class User(val name: String, val surname: String)
val names = listOf<User>(/*...*/)

val sorted = names.sortedBy { it.surname }
```

**更复杂的比较** —— `sortedWith` + `compareBy`（先比 surname，相同再比 name）：

```kotlin
val sorted = names
    .sortedWith(compareBy({ it.surname }, { it.name }))
```

> [!warning] 别急着让类实现 Comparable
> 我们当然可以让 `User` 实现 `Comparable<User>`，**但它该选哪个顺序？** 我们可能需要按任意属性排序。
> **当顺序不是绝对明确时，最好不要让这类对象变成"可比较的"。**

**`String` 有自然顺序**（字典序），所以它实现了 `Comparable<String>`——这很有用，因为文本排序是高频需求。但它也有缺点：可以对两个字符串用比较符号，这**非常不直观**，大多数人看到两个字符串之间夹个 `>` 都会困惑：

```kotlin
// DON'T DO THIS!
print("Kotlin" > "Java") // true
```

> [!note] 判据：什么对象才有"明确的自然顺序"
> 度量单位、日期与时间都是很好的例子。
> **如果不确定你的对象有没有自然顺序，用 comparator 更安全。** 如果某几个 comparator 用得很频繁，可以把它们放进**伴生对象**：

```kotlin
class User(val name: String, val surname: String) {
    // ...

    companion object {
        val DISPLAY_ORDER =
            compareBy(User::surname, User::name)
    }
}

val sorted = names.sortedWith(User.DISPLAY_ORDER)
```

### 42.4 如何实现 compareTo（p341-342）

**只比一个值** —— 顶层函数 `compareValues`：

```kotlin
class User(
    val name: String,
    val surname: String
): Comparable<User> {
    override fun compareTo(other: User): Int =
        compareValues(surname, other.surname)
}
```

**比多个值 / 用选择器** —— `compareValuesBy`：

```kotlin
class User(
    val name: String,
    val surname: String
): Comparable<User> {
    override fun compareTo(other: User): Int =
        compareValuesBy(this, other, { it.surname }, {
        it.name })
}
```

> [!note] 手写时的返回值约定
> 这个函数能帮我们造出绝大多数需要的 comparator。如果需要实现带特殊逻辑的，记住返回值必须是：
> - **0** —— receiver 与 other **相等**；
> - **正数** —— receiver **大于** other；
> - **负数** —— receiver **小于** other。
>
> 写完之后，**别忘了验证**你的比较是**反对称、传递、完全**的。

---

## 附：equals / hashCode / compareTo 三大契约横向对比（p316-342）

> [!abstract] 为什么必须横向对比
> 三者是**同一个"对象间关系"契约体系的三个切面**：`equals` 定义"相等"，`hashCode` 定义"相等的散列后果"，`compareTo` 定义"排序"。它们**必须互相一致**，否则集合与排序算法全线失效。

### 三大契约对照表

| 维度 | `equals` | `hashCode` | `compareTo` |
|---|---|---|---|
| **定义位置** | `Any`（所有类的父类） | `Any` | **不在 `Any`**；来自 `Comparable<T>` 或 operator 方法 |
| **触发方式** | `==`（结构相等）/ 直接调用 | 集合内部调用，一般不手写 | `<` `>` `<=` `>=` 翻译调用 |
| **返回类型** | `Boolean` | `Int` | `Int`（正 / 负 / 0） |
| **契约条目数** | **5 条** | **2 条**（+1 条非强制性能要求） | **3 条** |
| **条目 1** | 自反：`x.equals(x)` == true | 一致：未修改则多次调用结果相同 | 反对称：`a>=b && b>=a` ⟹ `a==b` |
| **条目 2** | 对称：`x==y` ⟺ `y==x` | **与 equals 一致**：`equals` 相等 ⟹ hash 相等 | 传递：`a>=b && b>=c` ⟹ `a>=c` |
| **条目 3** | 传递：`x==y && y==z` ⟹ `x==z` | （非强制）**分散性**：不同元素尽量不同 hash | 完全（connex）：任意两元素必有关系 |
| **条目 4** | 一致：未修改则结果稳定 | — | — |
| **条目 5** | `x.equals(null)` == false | — | — |
| **额外性能要求** | 要**快**（与 `toString`/`hashCode` 一起） | 要**快** | 要**快** |
| **默认实现** | 引用相等（等同 `===`） | 由 JVM 提供（与默认 `equals` 一致） | **无默认**，必须自己实现 / 用工具函数 |
| **`data class` 是否生成** | ✅ 生成（主构造属性全量比较） | ✅ 生成（与生成的 `equals` 一致） | ❌ 不生成 |
| **违反的典型后果** | 对象在集合里"找不到"；单测断言时好时坏 | 元素**丢失**于 `HashSet`/`HashMap`；退化为线性查找 | 排序结果错误，甚至**排序永不结束** |
| **经典反例（原书）** | `Time`（自反+一致）、`Complex`（对称）、`Date`/`DateTime`（传递）、`java.net.URL`（一致） | `FullName` 只写 `equals` 不写 `hashCode`；`Terrible.hashCode() = 0` | 未给出具体反例代码，只给出三条性质 |
| **推荐实现手段** | 优先 `data class`；必要时手写 + 类设为 `final` | 优先 `data class`；手写用 `result * 31 + p.hashCode()` 或 `Objects.hash` | 优先**不实现**，改用 `sortedBy` / `sortedWith(compareBy{...})`；必须实现时用 `compareValues` / `compareValuesBy` |

### 三者之间的"一致性"约束（最重要的一张表）

| 约束 | 表述 | 违反后会怎样 |
|---|---|---|
| `equals` ⟹ `hashCode` | `a == b` 为真 ⟹ `a.hashCode() == b.hashCode()` **必定成立** | 相等的对象被放进不同桶 ⟹ `HashSet` 里**存得进去、查不出来** |
| `compareTo` ⟹ `equals` | `a.compareTo(b) == 0` ⟹ `a == b` **应当为真** | 排序认为"一样大"的对象被判为不相等 ⟹ `TreeSet`/`sortedSet` 中出现"重复"元素、去重行为诡异 |
| `equals` 与 `compareTo` 双向 | 二者必须**基于同一组属性**做判断 | 排序与去重给出的答案互相矛盾 |
| 三者都要**快且纯** | 都不应做 I/O、网络、读时钟 | 如 `java.net.URL`：断网时结果变化、集合操作触发网络调用 |

> [!warning] 记忆口诀
> **相等 ⟹ 同 hash；比出 0 ⟹ 必相等。** 反过来**都不成立**：hash 相同不必相等（冲突），相等也不要求 `compareTo` 为 0（除非你自己定义了自然顺序）。

### 三大契约在 Kotlin 中的"省力路径"

| 需求 | 最省力的做法 | 需要自己写吗 |
|---|---|---|
| 全属性相等 | `data class` | ❌ 自动生成 `equals` + `hashCode` |
| 只按部分属性相等 | 把冗余属性移出主构造函数 + `data class` | ❌（注意 `copy` 会丢字段） |
| 按 `id` 等业务键相等 | 手写 `equals` + `hashCode`，类设为 `final` | ✅ |
| 需要排序 | `sortedBy` / `sortedWith(compareBy{...})`，comparator 放伴生对象 | ❌ |
| 必须有自然顺序（如时间、度量） | 实现 `Comparable<T>` + `compareValuesBy` | ✅ |
| 多属性合成 hash | `Objects.hash(...)`（JVM）或自写 `fold(0) { acc, v -> acc * 31 + v.hashCode() }` | ✅（很少需要） |

---

## Item 43：考虑把 API 的非核心部分抽取成扩展（p343）

> [!abstract] 本 Item 主线
> 在类里定义 `final` 方法时，要决定**写成成员还是写成扩展函数**。两者**各有优劣、谁也不压倒谁**，所以标题是"**考虑**抽取（consider）"而不是"一定要抽"。关键在于**理解差异，然后做出明智的决定**。

### 43.1 两种写法（p343）

```kotlin
// Defining methods as members
class Workshop(/*...*/) {
    //...

    fun makeEvent(date: DateTime): Event = //...

    val permalink
        get() = "/workshop/$name"
}
```

```kotlin
// Defining methods as extensions
class Workshop(/*...*/) {
    //...
}

fun Workshop.makeEvent(date: DateTime): Event = //...

val Workshop.permalink
    get() = "/workshop/$name"
```

**相似之处**：使用方式非常像，甚至**通过[[反射]]引用**它们也非常像：

```kotlin
fun useWorkshop(workshop: Workshop) {
    val event = workshop.makeEvent(date)
    val permalink = workshop.permalink

    val makeEventRef = Workshop::makeEvent
    val permalinkPropRef = Workshop::permalink
}
```

### 43.2 差异 1：扩展需要单独 import（p344）

- 扩展**必须单独 import**，因此可以**放在不同的包里**。
  - 用于**我们自己加不了成员**的场合（第三方类）；
  - 用于**刻意分离数据与行为**的项目设计——**带字段的属性必须留在类里**，但只要**只访问类的 public API**，方法可以放到外面。
- 正因为需要 import，**同一个类型上可以存在多个同名的扩展**。这很好：不同库都能提供额外方法而**不会冲突**。

> [!warning] 同名扩展行为不同 = 危险
> 反过来，**两个同名但行为不同的扩展**就很危险。遇到这种情况，可以用"斩断戈尔迪之结"的办法：**改成一个成员函数**——**编译器总是优先选择成员函数而不是扩展**⁵⁵。
>
> ⁵⁵ 唯一的例外：Kotlin 标准库中的扩展若带内部注解 `kotlin.internal.HidesMembers`，则会隐藏成员。

### 43.3 差异 2：扩展不是虚的（virtual）（p344-346）

扩展**不是虚成员**，**不能在派生类中被重新定义**；调用哪个扩展函数是**在编译期静态选定**的。这与 Kotlin 中**成员默认是虚的**完全不同。因此**不要**把"为继承而设计的元素"写成扩展。

```kotlin
open class C
class D: C()
fun C.foo() = "c"
fun D.foo() = "d"

fun main() {
    val d = D()
    print(d.foo()) // d
    val c: C = d
    print(c.foo()) // c

    print(D().foo()) // d
    print((D() as C).foo()) // c
}
```

**内部机制**：扩展函数在底层被编译成**普通函数**，扩展的 receiver 被当作**第一个参数**：

```kotlin
fun foo(`this$receiver`: C) = "c"
fun foo(`this$receiver`: D) = "d"

fun main() {
    val d = D()
    print(foo(d)) // d
    val c: C =d
    print(foo(c)) // c

    print(foo(D())) // d
    print(foo(D() as C)) // c
}
```

> [!note] 为什么上面的结果是 `d / c / d / c`
> 重载解析看的是**静态类型**：`d` 静态类型是 `D` → 选 `foo(D)`；`c: C` 静态类型是 `C` → 选 `foo(C)`；`D() as C` 静态类型是 `C` → 选 `foo(C)`。
> **成员函数的虚分派看的是运行时类型，扩展的重载解析看的是编译期静态类型**——这是二者最本质的区别。

### 43.4 差异 3：扩展定义在"类型"上，而不是"类"上（p346）

这一事实带来的**自由度**：可以对**可空类型**或**泛型的具体代换**定义扩展。

```kotlin
inline fun CharSequence?.isNullOrBlank(): Boolean {
    contract {
        returns(false) implies (this@isNullOrBlank != null)
    }

    return this == null || this.isBlank()
}

public fun Iterable<Int>.sum(): Int {
    var sum: Int = 0
    for (element in this) {
        sum += element
    }
    return sum
}
```

### 43.5 差异 4：扩展不出现在类引用（class reference）里（p346）

扩展**不会被列为类成员**，因此**注解处理器（annotation processor）看不到它们**：

- 反面：用注解处理一个类时，**不要把需要被处理的元素抽成扩展**（处理器找不到）；
- 正面：把**非核心元素抽成扩展后，就不必担心它们被这些处理器看到**——不需要隐藏它们，因为它们**本来就不在类里**。

### 43.6 成员 vs 扩展：差异汇总（p346-347）

| # | 差异 | 成员 | 扩展 |
|---|---|---|---|
| 1 | 是否需要 import | 不需要（随类可见） | **需要单独 import** |
| 2 | 是否虚（可覆写） | **是（Kotlin 成员默认虚）** | **否（编译期静态选定）** |
| 3 | 同名冲突时谁赢 | **成员优先级更高** | 输给成员（除非 `@HidesMembers`） |
| 4 | 定义在哪 | 定义在**类**上 | 定义在**类型**上（可空类型 / 泛型具体代换都可以） |
| 5 | 是否在类引用中列出 | 是（注解处理器可见） | **否（注解处理器不可见）** |

> [!note] Item 43 的结论
> 扩展给我们**更多自由与灵活性**；但它们**不支持继承、不支持注解处理**，而且"不在类里"这件事本身**也可能让人困惑**。
> **API 的核心部分应当保留为成员**，但把**非核心部分抽成扩展**是有充分理由的。

---

## Item 44：避免成员扩展（p348）

> [!abstract] 本 Item 主线
> 扩展函数**不会**被加进类成为成员；它只是一种"把第一个参数当 receiver 来调用"的函数。**成员扩展**（在类或接口内部声明的扩展）虽然语法上可行，但**除了 DSL 之外都有充分理由避免**——尤其是**不要为了限制可见性而做成成员**。

### 44.1 扩展的本质（p348）

```kotlin
fun String.isPhoneNumber(): Boolean =
    length == 7 && all { it.isDigit() }
```

底层被编译成类似这样的普通函数：

```kotlin
fun isPhoneNumber(`$this`: String): Boolean =
    `$this`.length == 7 && `$this`.all { it.isDigit() }
```

### 44.2 成员扩展与接口中的扩展（p348）

正因为扩展是这样实现的，我们才可以有**成员扩展**，甚至**在接口里定义扩展**：

```kotlin
interface PhoneBook {
    fun String.isPhoneNumber(): Boolean
}

class Fizz: PhoneBook {
    override fun String.isPhoneNumber(): Boolean =
        length == 7 && all { it.isDigit() }
}
```

> [!warning] 立场
> 即使语法上可行，也有**充分的理由避免定义成员扩展（DSL 除外）**。
> **特别是：不要仅仅为了限制可见性就把扩展写成成员。**

### 44.3 反例：为限制可见性而做成成员扩展（p348-349）

```kotlin
// Bad practice, do not do this
class PhoneBookIncorrect {
    // ...

    fun String.isPhoneNumber() =
        length == 7 && all { it.isDigit() }
}
```

**为什么不行**：它**并没有真的限制可见性**，只是让这个扩展函数**更难用**——使用者必须**同时提供扩展 receiver 和分派 receiver（dispatch receiver）**：

```kotlin
PhoneBookIncorrect().apply { "1234567890".test() }
```

**正解**：用**可见性修饰符**限制扩展的可见性，而不是把它变成成员。

```kotlin
// This is how we limit extension functions visibility
class PhoneBookCorrect {
    // ...
}

private fun String.isPhoneNumber() =
    length == 7 && all { it.isDigit() }
```

> [!note] 关键认知
> **仅仅把一个扩展放进类里，并不能限制它从外部被使用。** 要限制可见性请用 `private` / `internal` 等修饰符。

### 44.4 避免成员扩展的四条理由（p349-351）

**理由 1：不支持引用（reference）**

```kotlin
val ref = String::isPhoneNumber
val str = "1234567890"
val boundedRef = str::isPhoneNumber

val refX = PhoneBookIncorrect::isPhoneNumber // ERROR
val book = PhoneBookIncorrect()
val boundedRefX = book::isPhoneNumber // ERROR
```

普通扩展（顶层）**可以**被引用（含**绑定引用** `str::isPhoneNumber`），而**成员扩展两种引用都会编译报错**。

**理由 2：两个 receiver 的隐式访问会造成困惑**

```kotlin
class A {
    val a = 10
}
class B {
    val a = 20
    val b = 30

    fun A.test() = a + b // Is it 40 or 50?
}
```

> [!warning] 上面 `a` 到底是 10 还是 20？
> 成员扩展体内同时存在**扩展 receiver（`A`）**和**分派 receiver（`B`）**，`a` 在两个类里都有定义——**可读性极差**。
> 答案是 `a` 解析为**扩展 receiver（`A`）**的 `a = 10`（扩展 receiver 优先级更高），所以结果是 `40`。原书在此处没有直接给出答案，只以 "Is it 40 or 50?" 提示这个歧义。

**理由 3：语义指向不明（到底改谁）**

```kotlin
class A {
    //...
}
class B {
    //...

    fun A.update() = ... // Does it update A or B?
}
```

当我们期待一个扩展去修改或引用某个 receiver 时，**根本看不出它改的是扩展 receiver 还是分派 receiver**（也就是定义这个扩展的那个类）。

**理由 4：对经验较少的开发者不友好**

对经验较少的开发者来说，看到成员扩展可能**违反直觉，甚至令人害怕**。

### 44.5 Item 44 小结（p351）

> [!note] 立场不是"绝对禁止"
> 如果**有充分的理由**使用成员扩展，**用是没问题的**（DSL 就是典型正当理由）。
> 只是要**清楚它的缺点**，并且**总体上尽量避免**。
> 要限制可见性就用**可见性修饰符**——把扩展放进类里**并不能**限制它从外部被使用。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 为什么仅为复用几行逻辑而建立 superclass 通常是危险的？
> 2. 继承相对组合会额外带走哪三样东西？
> 3. `RobotDog` 覆盖 `sniff()` 并抛错，分别违反了哪两个原则？
> 4. `CounterSet.addAll` 为什么会把三个元素计成六次？
> 5. 删除 `addAll` override 为什么仍然依赖 `HashSet` 的内部实现？
> 6. 普通 composition、手写 delegation、Kotlin `by` delegation 各适合什么情况？
> 7. Kotlin 的 `final` 默认值如何限制脆弱继承？什么时候才应标 `open`？
> 8. 如何用“父类测试是否对子类仍成立”检查 is-a 关系？
> 9. `data` modifier 基于哪些属性生成哪五类方法？
> 10. 为什么 `copy()` 的 shallow copy 对 immutable object 通常没有问题？
> 11. destructuring 如何翻译成 `componentN()`，属性重排会带来什么风险？
> 12. `Pair` / `Triple` 适合哪两类局部场景？何时必须改为具名 data class？
> 13. function type 相比 Kotlin SAM 能接受哪几种实现形式？
> 14. `typealias OnClick = (view: View) -> Unit` 提供了什么，又没有提供什么？
> 15. 为什么多个 observer 分成独立函数属性通常比大 Listener 更好？
> 16. Java-facing API 为什么可能优先 SAM？`Unit.INSTANCE` 暴露了什么互操作成本？
> 17. tagged class 如何产生多余字段、非法状态与中心化分支？
> 18. sealed hierarchy 如何让 `when` 获得 exhaustiveness 检查？
> 19. tagged class 与 State Pattern 的本质区别是什么？
> 20. Kotlin 的 `==` 与 `===` 分别判断什么，nullable `==` 如何展开？
> 1. `Any` 的默认 `equals` 等价于什么？对哪些对象（举 3 例）这种默认行为是完美的？
> 2. `data class` 的 `equals` 比较哪些属性？把缓存字段移出主构造函数能达到什么效果？代价是什么（`copy` 会怎样）？
> 3. 手写 `equals` 的三类场景是什么？
> 4. `equals` 契约五条的**名字和表述**分别是什么？额外还有哪一条"非官方"要求（涉及哪三个方法）？
> 5. `Time` 类为什么违反自反性？`now == now` 的结果是什么？`List(100000) { now }.all { it == now }` 呢？正确的重构方向是什么（给代码）？
> 6. `Complex.equals` 接受 `Double` 为什么违反对称性？`Complex(1.0,0.0).equals(1.0)` 与 `1.0.equals(Complex(1.0,0.0))` 各返回什么？Kotlin 里 `Complex(1.0, 0.0) == 1.0` 为什么直接编译报错？
> 7. `Date`/`DateTime` 继承版为什么**对称但不传递**？三个比较结果分别是什么？违反了什么设计原则？正确解法是什么？
> 8. `java.net.URL.equals` 的三大问题是什么？Android 从哪个版本修好？其他平台建议改用哪个类？
> 9. 为什么需要 `hashCode`？哈希表查找时为什么**不需要检查其它桶**？1,000,000 元素 + 1,000 桶时平均比较多少次？
> 10. hash 只在什么时候计算？可变对象放进 `HashSet` 后再修改会发生什么（写出 `person in s` 与 `s.first() == person` 的结果）？
> 11. `hashCode` 契约两条分别是什么？开发者最常忘的是第几条？忘了会导致什么现象？
> 12. `hashCode` 的非强制性能要求是什么？`Proper` 与 `Terrible` 在建 10000 元素 set 时 `equals` 被调用了多少次？查不存在的元素各多少次？
> 13. 手写 `hashCode` 的经典算法是什么（写出 `result * 31 + ...` 的形式）？为什么是 31？JVM 上有什么现成函数？Kotlin 标准库有没有？
> 14. `compareTo` 在 `Any` 里吗？`obj1 >= obj2` 被翻译成什么？它来自哪个接口？
> 15. `compareTo` 的三条契约是什么？为什么"完全性"在 Kotlin 里**由类型系统免费保证**？
> 16. 为什么 Kotlin 里**很少**自己实现 `compareTo`？`sortedBy` 与 `sortedWith(compareBy{...})` 各自适用什么场景？频繁使用的 comparator 应该放哪里？
> 17. 手写 `compareTo` 的返回值约定是什么？有哪两个顶层工具函数？
> 18. 成员与扩展的**五条差异**分别是什么？同名冲突时谁赢？唯一例外是什么注解？
> 19. 扩展为什么"不是虚的"？底层被编译成什么形式？`D()` / `c: C = d` / `D() as C` 三种写法调用 `foo()` 各输出什么？
> 20. 为什么扩展可以定义在**可空类型**和**泛型具体代换**上？举出原书两个例子。
> 21. 为什么注解处理器看不到扩展？这件事的"好"与"坏"各是什么？
> 22. 成员扩展能否被引用（`::`）？两种引用各是什么错误？
> 23. 想限制扩展的可见性，**正确做法**是什么？放进类里为什么没用？调用方被迫做什么？
> 24. 说出避免成员扩展的**四条理由**。唯一被认可的正当场景是什么？
> 25. 三大契约的一致性约束：`equals` 相等 ⟹ `hashCode` 如何？`compareTo` 返回 0 ⟹ `equals` 如何？反过来成立吗？

## 相关笔记

- [[Kotlin]]
- [[组合优于继承]]
- [[接口委托]]
- [[里氏替换原则]]
- [[接口隔离原则]]
- [[data class]]
- [[解构声明]]
- [[Pair]]
- [[函数类型]]
- [[SAM]]
- [[sealed class]]
- [[和类型]]
- [[状态模式]]
- [[结构相等]]
- [[引用相等]]
- [[equals]]
- [[hashCode]]
- [[compareTo]]
- [[Comparable]]
- [[哈希表]]
- [[扩展函数]]
- [[成员扩展]]
- [[运算符重载]]
- [[不可变性]]
- [[反射]]
- [[第7章 低成本 Make it cheap(Item 45-48)]]
