---
title: "第5章 对象创建 Object creation（Item 33-35）"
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
pages: "240-279"
status: 精读完成
rating: 核心必复习
source_chars: 44417
---

# 第5章 对象创建 Object creation（Item 33-35）

> [!abstract] 全章主线
> Kotlin 同时支持 [[函数式编程]] 与 [[面向对象编程]]。在 OOP 中，对象不仅要被使用，还必须定义“怎样产生”：直接调用构造器、通过 [[工厂函数]] 隐藏实现、用带命名可选参数的 [[主构造器]] 表达配置，或为复杂层次结构建立 [[DSL]]。三项规则共同回答：**创建入口怎样命名、参数怎样读懂、实现怎样替换、复杂结构怎样在保持类型安全的同时变得声明式。**

> [!tip] 复习定位
> 不要把本章背成模式列表。每次选择创建方式时依次判断：返回类型是否必须等于当前类？每次是否必须新建？参数是否会形成 constructor explosion？对象结构是否复杂到需要 DSL？

## 本章结构概览

| Item | 起始页 | 核心规则 | 关键工具 |
|---|---:|---|---|
| Item 33 | p241 | Consider factory functions instead of constructors | companion / extension / top-level factory、fake constructor、factory class |
| Item 34 | p256 | Consider a primary constructor with named optional arguments | named arguments、default arguments、builder 对比 |
| Item 35 | p266 | Consider defining a DSL for complex object creation | function types with receiver、DSL marker、类型安全 builder |

## 第5章 对象创建（p240-279）

> [!abstract] 章节定位
> Kotlin 没有 Java 式 static method，却提供 top-level function 与 companion object function；它们并非 static 的同义语法，而是更灵活的创建工具。本章与 Joshua Bloch 的 *Effective Java* 第一章有相似问题意识，但必须按 Kotlin 的语言能力重新做选择。

### Item 33：Consider factory functions instead of constructors（考虑用工厂函数替代构造器）（p241）

> [!note] 规则
> 当对象创建需要清晰命名、返回子类型、复用实例、返回 `null`、控制可见性、使用 `inline reified`、延迟真正构造或封装复杂步骤时，优先考虑 factory function；它主要替代 secondary constructor，而不是消灭 primary constructor。

#### 33.1 从构造器到 factory function（p241）

最常见的实例入口是 primary constructor：

```kotlin
class MyLinkedList<T>(
val head: T,
val tail: MyLinkedList<T>?
)


val list = MyLinkedList(1, MyLinkedList(2, null))
```

构造器能直接创建对象，但调用方必须自己按节点结构嵌套。top-level factory 可以把“由若干元素创建链表”表达成一个命名操作：

```kotlin
fun <T> myLinkedListOf(
vararg elements: T
): MyLinkedList<T>? {
if(elements.isEmpty()) return null
val head = elements.first()
val elementsTail = elements
.copyOfRange(1, elements.size)
val tail = myLinkedListOf(*elementsTail)
return MyLinkedList(head, tail)
}


val list = myLinkedListOf(1, 2)
```

这里函数负责递归拆分 `vararg`，调用者只表达元素序列。空输入返回 `null`，这也是普通构造器签名做不到的返回策略。

**反例：让调用者理解内部节点结构**

```kotlin
val list = MyLinkedList(
    1,
    MyLinkedList(
        2,
        MyLinkedList(3, null)
    )
)
```

**正例：用领域化名称描述创建意图**

```kotlin
val list = myLinkedListOf(1, 2, 3)
```

> [!warning] 易错点
> factory function 最终通常仍会调用某个 constructor；它不是“没有构造器”，而是把构造决策从调用方移到函数内部。若空链表没有对象表示，返回类型必须诚实地声明为 `MyLinkedList<T>?`。

**例外与取舍**

- 创建逻辑非常直接、类型与返回对象一一对应时，primary constructor 仍是最短、最自然的入口。
- factory 多一层跳转，若它既不改善名称，也不提供策略，就只是无价值包装。

#### 33.2 工厂函数的八项优势（p242-243）

> [!note] 核心考点
> factory function 的本质优势是：**函数比构造器拥有更多语言自由**。名称、返回类型、实例策略、可见性与执行时机都不再受 constructor 语法约束。

| 优势 | 构造器限制 | factory function 能做什么 |
|---|---|---|
| 1. 有名称 | `ClassName(...)` 只能靠类型与参数猜语义 | 名称解释创建方式和参数含义，并解决相同参数类型的构造冲突 |
| 2. 返回任意子类型 | constructor 只能产生声明类实例 | 返回接口的不同实现，隐藏 concrete class |
| 3. 不必每次新建 | constructor 调用意味着初始化新实例 | cache、复用、[[单例模式]]，或失败时返回 `null` |
| 4. 返回尚不存在的对象 | 构造器立即产生当前类 | 配合 annotation processing / proxy，让代码先面向将生成的对象编程 |
| 5. 可独立控制可见性 | constructor 绑定在类上 | top-level factory 可设为文件级 `private` 或 module 级 `internal` |
| 6. 可 `inline` + `reified` | constructor 无此函数组合能力 | 使用 [[内联函数]] 的 [[reified type parameter]] |
| 7. 封装复杂构造 | 调用方要准备全部构造参数 | 在内部读取配置、转换模型、选择实现 |
| 8. 可推迟构造 | 子构造器必须立即调用主构造器或父构造器 | 先执行准备工作，最后才调用 actual constructor |

**1. 名称消除参数歧义**

```kotlin
ArrayList(3)
```

仅看调用无法确定 `3` 是首元素还是容量/大小。类似 `ArrayList.withSize(3)` 的命名入口可以直接表达意义。名称还能区分两种参数类型完全相同、但创建语义不同的入口。

**2. 返回接口后的不同实现**

`listOf` 的声明返回 `List` interface，真实类型可在 Kotlin/JVM、Kotlin/JS 与 Kotlin/Native 上不同，因为平台内建集合不同。只要对象继续实现 `List` 并遵守同一契约，Kotlin 团队就能按平台优化，也能在未来替换具体类型。

```kotlin
fun <T> platformListOf(vararg elements: T): List<T> =
    chooseBestListImplementation(elements)
```

调用方依赖 `List<T>`，不依赖具体实现类，这同时体现 [[面向接口编程]] 与 Item 31 的 [[抽象契约]]。

**3. 控制实例策略**

```kotlin
class Connection private constructor() {
    companion object {
        fun createOrNull(): Connection? =
            if (canConnect()) Connection() else null
    }
}
```

函数可返回缓存实例、同参数共享实例、singleton，或在无法创建时返回 `null`。这些语义应通过名称与文档说明，避免调用方错误假设“每次得到新对象”。

**4. 面向生成对象或 proxy**

annotation-processing library 可让程序员在完整构建前就面向声明类型操作；真正对象随后生成或由 proxy 提供。factory 隔离了“现在是否已有 concrete instance”。

**5. 控制可见性**

```kotlin
internal fun createModuleCache(): Cache = DefaultCache()
private fun createTestNode(): Node = Node()
```

factory 不必跟随类的公开程度，可以只暴露在同文件或同 module，从而缩小 [[API 表面]]。

**6. `inline` 与 `reified`**

```kotlin
inline fun <reified T : Any> create(): T =
    registry.resolve(T::class)
```

构造器不能声明这种 reified 类型参数；inline factory 可以在运行路径中直接使用 `T::class`。

**7-8. 复杂准备与延迟调用构造器**

原书示例先从 `Config` 读取 items，再真正创建 `ListView`：

```kotlin
fun makeListView(config: Config) : ListView {
val items = … // Here we read items from config
return ListView(items) // We call actual constructor
}
```

这使验证、解析、实现选择和异常转换都能发生在构造调用之前。

> [!warning] 易错点
> “函数不必每次新建”也是语义风险：如果调用方以为对象身份唯一并可独立修改，而 factory 实际返回 cache/shared instance，就会出现共享状态问题。`getInstance`、`newInstance` 等命名约定必须与真实策略一致。

**反例：用无名称的构造器承载多重语义**

```kotlin
class Color(val value: Int)

val fromRgb = Color(0xFF0000)
val fromResource = Color(R.color.red)
```

两个参数都是 `Int`，类型系统无法解释一个是 RGB 值、另一个是资源 ID；甚至无法同时声明两个同签名构造器。

**正例：用名称分离创建路径**

```kotlin
class Color private constructor(val value: Int) {
    companion object {
        fun fromRgb(rgb: Int): Color = Color(rgb)
        fun fromResource(resourceId: Int): Color = Color(loadColor(resourceId))
    }
}
```

**例外与取舍**

- cache 与 singleton 会引入生命周期、线程安全和共享状态责任；不是看到 factory 就默认缓存。
- 返回 subtype 提供实现自由，但若调用方必须访问实现特有能力，返回过宽接口会丢失必要信息。
- `reified` factory 只能在 inline function 中使用，并会影响公开 inline API 的兼容边界。

#### 33.3 工厂函数不能替代父类构造调用（p243-244）

> [!warning] 语言限制
> subclass construction 必须调用 superclass constructor；factory function 不能出现在父构造调用位置。

原书错误示例：

```kotlin
class IntLinkedList: MyLinkedList<Int>() {
// Supposing that MyLinkedList is open


constructor(vararg ints: Int): myLinkedListOf(*ints)
// Error
}
```

冒号后的初始化链要求 constructor，不接受普通函数返回值。既然父类型已决定通过 factory 创建，子类型也可定义自己的 factory：

```kotlin
class MyLinkedIntList(head: Int, tail: MyLinkedIntList?):
MyLinkedList<Int>(head, tail)


fun myLinkedIntListOf(vararg elements: Int):
MyLinkedIntList? {
if(elements.isEmpty()) return null
val head = elements.first()
val elementsTail = elements
.copyOfRange(1, elements.size)
val tail = myLinkedIntListOf(*elementsTail)
return MyLinkedIntList(head, tail)
}
```

这个函数比一个简单 secondary constructor 长，但换来了：

- 更灵活的控制流；
- 与类声明相互独立；
- 可声明 nullable return type；
- 可对创建策略命名。

**反例：为复用 factory 强行建立继承关系**

```kotlin
class IntList : MyLinkedList<Int>(0, null) // 伪造无意义的初始节点
```

**正例：子类型也提供与其契约匹配的 factory**

```kotlin
val list: MyLinkedIntList? = myLinkedIntListOf(1, 2, 3)
```

> [!note] 与 primary / secondary constructor 的关系
> factory function 并非 primary constructor 的竞争者：它的内部仍需要可调用的 constructor。构造器可以设为 `private` 以强迫统一入口，但原书认为很少需要这样做。factory 真正经常替代的是 secondary constructor；Kotlin 项目中 secondary constructor 本来就较少见。

**例外与取舍**

- 框架要求公开无参构造器或继承链必须直接初始化父类时，constructor 仍不可替代。
- 如果类的 primary constructor 加上 named/default arguments 已经足够清楚，没必要仅为“模式化”再加 factory。

#### 33.4 Kotlin 工厂函数的五种形式（p244）

> [!note] 分类
> 原书接下来比较五类：companion object factory function、extension factory function、top-level factory function、fake constructor、factory class method。选择点主要是发现方式、命名空间、可见性与是否持有创建状态。

| 形式 | 调用外观 | 适合场景 |
|---|---|---|
| companion object factory | `Type.of(...)` | 工厂属于类型本身，易发现 |
| extension factory | `Type.fromX(...)` | 给既有 companion / 类型补充工厂 |
| top-level factory | `typeOf(...)` | Kotlin 惯用集合式创建、跨类型入口 |
| fake constructor | `TypeName(...)` | 模仿 constructor 外形创建接口/跨平台实现 |
| factory class method | `factory.create(...)` | 创建依赖配置、缓存、依赖或可测试状态 |

#### 33.5 Companion Object Factory Function（p245）

> [!note] 定位
> 把 factory 放进 companion object 是最常见方案，调用形式接近 Java static factory method，也被某些语言称为 Named Constructor Idiom。

```kotlin
class MyLinkedList<T>(
val head: T,
val tail: MyLinkedList<T>?
) {


companion object {
fun <T> of(vararg elements: T): MyLinkedList<T>? {
/*...*/
}
}
}


// Usage
val list = MyLinkedList.of(1, 2)
```

companion factory 也能定义在 interface 中，让调用方只接触抽象返回类型：

```kotlin
class MyLinkedList<T>(
val head: T,
val tail: MyLinkedList<T>?
): MyList<T> {
// ...
}


interface MyList<T> {
// ...


companion object {
fun <T> of(vararg elements: T): MyList<T>? {
// ...
}
}
}


// Usage
val list = MyList.of(1, 2)
```

返回 `MyList<T>?` 隐藏了 `MyLinkedList` 实现，未来可按元素数量、平台或性能策略返回其他 subtype。

**常见命名约定**

| 名称 | 语义 | 原书示例 |
|---|---|---|
| `from` | 单参数类型转换，返回相应实例 | `val date: Date = Date.from(instant)` |
| `of` | 聚合多个参数，返回包含它们的实例 | `EnumSet.of(JACK, QUEEN, KING)` |
| `valueOf` | `from` / `of` 的更详细替代名 | `BigInteger.valueOf(Integer.MAX_VALUE)` |
| `instance` / `getInstance` | 获取唯一或按参数复用的实例；相同参数常可期待相同实例 | `StackWalker.getInstance(options)` |
| `createInstance` / `newInstance` | 每次调用保证返回新实例 | `Array.newInstance(classObject, arrayLen)` |
| `getType` | factory 位于另一个类，语义类似 `getInstance` | `Files.getFileStore(path)` |
| `newType` | factory 位于另一个类，语义类似 `newInstance` | `Files.newBufferedReader(path)` |

名称即契约：`getInstance` 暗示可能复用，`newInstance` 明确承诺新对象；`from` 通常是一对一转换，`of` 强调聚合。

**反例：名称与实例策略冲突**

```kotlin
fun newInstance(): Session = cachedSession
```

**正例：名称准确传达策略**

```kotlin
fun getInstance(options: Options): Session = cache.getOrPut(options) { Session(options) }
fun newInstance(options: Options): Session = Session(options)
```

> [!warning] 易错点
> `of` 虽短，却因长期约定而可理解；不要自行创造同样短、却没有社区共识的名称。参数含义仍不清楚时，应选择更描述性的 factory name。

#### 33.6 Companion object 不只是 static 容器（p248-249）

> [!note] 核心考点
> companion object 是对象：它能继承类、实现接口并持有状态。把它仅当成“必须集中放 static members 的代码块”，会错过 Kotlin 特有的工厂抽象能力。

原书把 Android Activity 的统一创建/启动流程抽成 `ActivityFactory`，再由每个 Activity 的 companion object 实现：

```kotlin
abstract class ActivityFactory {
abstract fun getIntent(context: Context): Intent


fun start(context: Context) {
val intent = getIntent(context)
context.startActivity(intent)
}


fun startForResult(activity: Activity, requestCode:
Int) {
val intent = getIntent(activity)
activity.startActivityForResult(intent,
requestCode)
}
}


class MainActivity : AppCompatActivity() {
//...


companion object: ActivityFactory() {
override fun getIntent(context: Context): Intent =
Intent(context, MainActivity::class.java)
}
}


// Usage
val intent = MainActivity.getIntent(context)
MainActivity.start(context)
MainActivity.startForResult(activity, requestCode)
```

`ActivityFactory` 固定 `start` / `startForResult` 流程，把真正不同的 Intent 创建留给 `getIntent`。调用端通过类名找到工厂，无需单独维护一个无关联对象。

companion object 还可持有 value，因此能：

- 保存 cache，复用已创建对象；
- 在测试中替换或支持 fake creation；
- 通过实现公共接口统一多个类型的工厂行为。

Kotlin Coroutines 中，几乎每个 coroutine context 的 companion object 都实现 `CoroutineContext.Key`，作为识别该 context 的 key。这说明 companion object 参与类型系统，而不只是 Java static 的语法替代。

**反例：把共享工厂流程复制进每个 companion**

```kotlin
class MainActivity : AppCompatActivity() {
    companion object {
        fun start(context: Context) {
            context.startActivity(Intent(context, MainActivity::class.java))
        }
    }
}
```

若每个 Activity 都复制 `startForResult`、flag 配置和监控逻辑，统一行为会持续漂移。

**正例：companion 继承公共 factory abstraction**

```kotlin
companion object : ActivityFactory() {
    override fun getIntent(context: Context): Intent =
        Intent(context, MainActivity::class.java)
}
```

> [!warning] 易错点
> companion 可以持有缓存，并不意味着其中的 mutable state 自动线程安全。若工厂跨线程共享，仍要定义同步、生命周期与清理契约。

**例外与取舍**

- 简单 `of` 不必为了展示能力而强行实现抽象类；只有多种类型共享真实流程时才提取。
- companion 绑定在类型命名空间，发现性强，但若创建依赖运行时注入、多个配置实例或独立生命周期，factory class 更合适。

#### 33.7 Extension factory functions（扩展工厂函数）（p249-250）

> [!note] 规则
> 当希望 factory 像既有 companion member 一样调用，但不能修改该 companion，或想把入口放到独立文件时，可以扩展 companion object。

假设不能修改 `Tool`：

```kotlin
interface Tool {
companion object { /*...*/ }
}
```

可在其他文件定义：

```kotlin
fun Tool.Companion.createBigTool( /*...*/ ) : BigTool {
//...
}
```

调用端仍保持类型命名空间：

```kotlin
Tool.createBigTool()
```

这种能力很适合为 external library 补充项目自己的 creation function，而无需继承或修改原类型。

**硬限制**

被扩展类型必须已经声明 companion object，即使它是空的：

```kotlin
interface Tool {
companion object {}
}
```

若不存在 `Tool.Companion`，就没有 extension receiver 可扩展。

**反例：为了补一个工厂包装整个外部类型**

```kotlin
object ToolFactories {
    fun createBigTool(): BigTool = TODO()
}
```

这不一定错误，但调用入口与 `Tool` 分离，IDE 发现路径也不同。

**正例：在 companion namespace 中补充工厂**

```kotlin
fun Tool.Companion.createBigTool(): BigTool = TODO()
val tool = Tool.createBigTool()
```

> [!warning] 易错点
> extension function 不是真正修改原 companion，也不能访问其 private member；它只是静态解析的外部函数。多个包定义同名 extension 时，import 还会影响解析结果。

**例外与取舍**

- 若无法给第三方类型增加空 companion，不能使用这种形式，应考虑 top-level factory 或独立 factory object。
- extension factory 的便利依赖 import；公共库大量添加会污染补全并造成来源不清，因此原书建议谨慎使用。

#### 33.8 Top-level functions（顶层工厂函数）（p250-251）

> [!note] 定位
> `listOf`、`setOf`、`mapOf` 表明 top-level factory 是 Kotlin 的惯用形式，尤其适合小型、频繁创建且名称已形成共识的对象。

Android 中可把 `getIntent()` 写为 companion function：

```kotlin
class MainActivity: Activity {


companion object {
fun getIntent(context: Context) =
Intent(context, MainActivity::class.java)
}
}
```

Kotlin Anko 则利用 top-level inline reified function：

```kotlin
intentFor<MainActivity>()
```

并可同时传递 arguments：

```kotlin
intentFor<MainActivity>("page" to 2, "row" to 10)
```

对常见小对象，`listOf(1,2,3)` 比 `List.of(1,2,3)` 更短、更符合 Kotlin 风格。

**反例：公共顶层命名过泛**

```kotlin
fun create(config: Config): Service = Service(config)
fun build(config: Config): Client = Client(config)
```

这些函数在 import 后到处进入 IDE completion，既难判断所属类型，也容易与 class method 混淆。

**正例：给顶层入口清楚且可搜索的名称**

```kotlin
fun paymentClient(config: PaymentConfig): PaymentClient =
    PaymentClient(config)
```

> [!warning] 易错点
> public top-level function 几乎“到处可见”，容易污染 IDE suggestions。越是公共 API，越要避免 `create`、`of` 这类脱离类型上下文后含义不明的名称。

**例外与取舍**

- `listOf` 之所以可短，是因为其频率、语义和命名都已高度标准化；普通领域对象不能直接照搬。
- 仅 module 内部使用时可用 `internal` 降低污染范围。
- 若用户自然会先输入类型名查找创建入口，companion factory 的发现性通常更好。

#### 33.9 Fake constructors（伪构造器）（p251-254）

> [!note] 定义
> Kotlin 的 constructor 调用与 top-level function 调用外形相同；构造器引用也实现 function interface。利用“类名通常大写、函数名通常小写”这一约定，可以声明大写 top-level function，让它看起来像 constructor，称为 fake constructor。

真实构造器及引用：

```kotlin
class A
val a = A()
```

```kotlin
val reference: ()->A = ::A
```

`List` 与 `MutableList` 是 interface，不能有真实 constructor；stdlib 自 Kotlin 1.1 起提供同名顶层函数：

```kotlin
List(4) { "User$it" } // [User0, User1, User2, User3]
```

```kotlin
public inline fun <T> List(
size: Int,
init: (index: Int) -> T
): List<T> = MutableList(size, init)


public inline fun <T> MutableList(
size: Int,
init: (index: Int) -> T
): MutableList<T> {
val list = ArrayList<T>(size)
repeat(size) { index -> list.add(init(index)) }
return list
}
```

它们看起来、用起来像构造器，却保留 factory function 的能力。两个主要适用理由是：

1. 为 interface 提供“constructor-like”入口；
2. 需要 reified type arguments 等 constructor 不具备的能力。

**行为约束**

fake constructor 既然外观看起来像普通构造器，就应遵守 constructor expectation：调用即创建正常实例。若要 cache、返回 nullable，或在某个可直接构造的 class 的多个 subtype 中选择，应改用带名称的 factory，例如 companion factory。

**反例：伪构造器悄悄缓存或失败**

```kotlin
fun User(id: Int): User? = cache[id]
```

大写 `User(...)` 暗示普通构造，nullable 与缓存语义却都被隐藏。

**正例：constructor-like 语义与外形一致**

```kotlin
interface Users

fun Users(size: Int, init: (Int) -> User): Users =
    DefaultUsers(List(size, init))
```

**不推荐：companion `invoke` 模拟构造器**

```kotlin
class Tree<T> {


companion object {
operator fun <T> invoke(size: Int, generator:
(Int)->T): Tree<T>{
//...
}
}
}


// Usage
Tree(10) { "$it" }
```

这种写法很少使用，原书不推荐，理由有二：

- 违反 Item 12 “Use operator methods according to their names”：`invoke` 表示调用 companion object，而 object construction 是不同操作；展开后 `Tree.invoke(10) { "$it" }` 语义别扭。
- 比 top-level fake constructor 更复杂，尤其在 callable reference / reflection 中暴露差异。

三种引用对比：

**Constructor：**

```kotlin
val f: ()->Tree = ::Tree
```

**Fake constructor：**

```kotlin
val f: ()->Tree = ::Tree
```

**Invoke in companion object：**

```kotlin
val f: ()->Tree = Tree.Companion::invoke
```

> [!warning] 易错点
> 不能只看调用点 `Tree(...)` 就判断它一定是 constructor；跳转声明才能确认。API 设计时也要意识到：越像语言原生构造，越应该符合使用者对“新建对象”的直觉。

**例外与取舍**

- 当 class 自己能合理声明 constructor 时，优先真实 constructor。
- interface 或 reified 参数确实无法由 constructor 表达时，才少量使用 fake constructor。
- 不要用 companion `invoke` 只为追求“像构造器”；标准 top-level function 更简单。

#### 33.10 Methods on a factory class（工厂类的方法）（p254-255）

> [!note] 规则
> 当创建行为需要 state 时，用 factory class。与无状态 factory function 相比，类能保存序号、缓存、prototype、依赖和配置。

原书的 `StudentsFactory` 持有 `nextId`，连续产生不同 id 的学生：

```kotlin
data class Student(
val id: Int,
val name: String,
val surname: String
)


class StudentsFactory {
var nextId = 0
fun next(name: String, surname: String) =
Student(nextId++, name, surname)
}


val factory = StudentsFactory()
val s1 = factory.next("Marcin", "Moskala")
println(s1) // Student(id=0, name=Marcin, Surname=Moskala)
val s2 = factory.next("Igor", "Wojda")
println(s2) // Student(id=1, name=Igor, Surname=Wojda)
```

state 还能支持：

- 按 key 缓存并复用对象；
- 复制先前对象以加速创建（prototype）；
- 注入 clock、random、repository 等依赖以便测试；
- 为不同环境保存不同配置。

**反例：用全局可变状态生成 id**

```kotlin
var nextStudentId = 0
fun student(name: String, surname: String) =
    Student(nextStudentId++, name, surname)
```

全局状态难隔离、难并行测试，也无法自然创建两套独立序列。

**正例：把状态封装在可替换 factory instance**

```kotlin
val productionFactory = StudentsFactory()
val testFactory = StudentsFactory()
```

> [!warning] 易错点
> 原书示例的 `nextId++` 不是线程安全计数器；若同一 factory 被并发调用，必须另行同步。factory class 允许持有状态，也意味着要明确 state ownership 与生命周期。

**例外与取舍**

- 无状态创建不需要类；普通函数更轻量。
- abstract factory、prototype 等模式各有用途，但不能从 Java 原样搬运；Kotlin 的函数、默认参数和 lambda 会让部分传统模式失去必要性。

#### 33.11 Item 33 小结（p255-256）

> [!abstract] 结论
> Kotlin 提供多种 factory 形式，各有适用边界。Fake Constructor、Top-Level Factory Method 与 Extension Factory Function 应谨慎使用；最通用的是 Companion Object factory，因为它安全、易发现，而且对熟悉 Java Static Factory Method 的开发者直观。

选择速查：

| 需求 | 优先选择 |
|---|---|
| 类型自身的常规命名创建入口 | companion object factory |
| 给不能修改的 companion 补入口 | extension factory |
| 小型、高频、社区已有命名惯例 | top-level factory |
| interface 需要 constructor-like 入口或需要 reified | fake constructor（少量） |
| 创建过程需要状态、cache、依赖或 prototype | factory class |
| 参数简单且每次就是创建当前类 | primary constructor |

### Item 34：Consider a primary constructor with named optional arguments（考虑使用带命名可选参数的主构造器）（p257）

> [!note] 规则
> 多数对象优先用 primary constructor 初始化必要状态；用 default arguments 表达可选配置，用 named arguments 消除位置歧义。不要把 Java 的 telescoping constructor 或 Builder Pattern 不加判断地移植到 Kotlin。

#### 34.1 主构造器直接建立初始状态（p257-258）

最普通的对象可以直接通过主构造器创建：

```kotlin
class User(var name: String, var surname: String)
val user = User("Marcin", "Moskała")
```

对 data model，完整状态通常在构造时传入并保存为 properties：

```kotlin
data class Student(
val name: String,
val surname: String,
val age: Int
)
```

> [!info] 概念区分
> data model 不一定是 `data class`，`data class` 也不必然等同于项目中的 data model。前者表示“在项目中承载数据的对象”；后者是 Kotlin 的语言修饰符，会生成一组支持函数。你可能不需要这些生成函数，也可能在非 data model 上需要它们。

主构造器也适合 [[依赖注入]]。原书的 MVP `QuotationPresenter` 通过构造器接收 view 与 repository，同时把固定初值 `nextQuoteId = -1` 留在类体：

```kotlin
class QuotationPresenter(
private val view: QuotationView,
private val repo: QuotationRepository
) {
private var nextQuoteId = -1


fun onStart() {
onNext()
}


fun onNext() {
nextQuoteId = (nextQuoteId + 1) % repo.quotesNumber
val quote = repo.getQuote(nextQuoteId)
view.showQuote(quote)
}
}
```

这说明“使用 primary constructor”不等于“所有属性必须写进参数列表”。判断标准是状态来源：

| 状态 | 放置位置 | 原因 |
|---|---|---|
| 外部必须提供的 dependency | primary constructor | 实例从创建起就拥有完整依赖，便于测试与替换 |
| 描述 data model 的必需数据 | primary constructor property | 数据与对象身份一起初始化 |
| 有固定默认值的内部游标 | 类体 property | 调用方无需知道，也不应配置 |
| 可选配置 | 带 default value 的 constructor parameter | 调用方只覆盖关心的部分 |

**反例：先创建不完整对象，再逐个注入必要依赖**

```kotlin
class QuotationPresenter {
    lateinit var view: QuotationView
    lateinit var repo: QuotationRepository
}
```

对象在依赖赋值前处于不可安全使用的状态，错误会从创建点延迟到运行时。

**正例：让构造完成即满足不变量**

```kotlin
class QuotationPresenter(
    private val view: QuotationView,
    private val repo: QuotationRepository
)
```

> [!warning] 易错点
> default value 应表达合理默认状态，而不是掩盖真正必需的依赖。若缺少某参数会让对象无法正确工作，就不要为了减少调用参数而给它伪造默认值。

**例外与取舍**

- 框架可能要求无参构造或 property injection；应把框架边界与领域对象设计区分开。
- 创建前需要异步 I/O、可能失败或选择 subtype 时，factory function 比 constructor 更合适。

#### 34.2 Telescoping constructor pattern（伸缩构造器模式）（p258-261）

> [!note] 问题
> telescoping constructor 为每种参数组合增加一个重载，并通过 `this(...)` 把缺少的参数补成默认值。它在 Kotlin 中通常没有意义，因为 default arguments 更短、更强。

原书反例：

```kotlin
class Pizza {
val size: String
val cheese: Int
val olives: Int
val bacon: Int


constructor(size: String, cheese: Int, olives: Int,
bacon: Int) {
this.size = size
this.cheese = cheese
this.olives = olives
this.bacon = bacon
}
constructor(size: String, cheese: Int, olives: Int):
this(size, cheese, olives, 0)
constructor(size: String, cheese: Int):
this(size, cheese, 0)
constructor(size: String): this(size, 0)
}
```

问题不只是代码长。每增加一个可选参数，就要考虑重载组合与委托链；调用者又只能省略“尾部”参数，很难单独设置中间项。

**正例：一个 primary constructor + default arguments**

```kotlin
class Pizza(
val size: String,
val cheese: Int = 0,
val olives: Int = 0,
val bacon: Int = 0
)
```

现在可只设置 `size` 与 `olives`：

```kotlin
val myFavorite = Pizza("L", olives = 3)
```

也能在 `olives` 前后补其他 named argument：

```kotlin
val myFavorite = Pizza("L", olives = 3, cheese = 1)
```

相较 telescoping constructors，default + named arguments 有三项直接优势：

1. 可覆盖任意 subset 的可选参数，不限于从末尾连续省略。
2. named arguments 可按任意顺序提供。
3. 参数名直接解释每个 value 的含义。

**位置参数反例**

```kotlin
val villagePizza = Pizza("L", 1, 2, 3)
```

即使类作者也可能记不住 `cheese`、`olives`、`bacon` 的位置；离开 IDE、在 GitHub 或 code review 中浏览时尤其难读。

**命名参数正例**

```kotlin
val villagePizza = Pizza(
size = "L",
cheese = 1,
olives = 2,
bacon = 3
)
```

> [!warning] 易错点
> named arguments 会让 parameter name 成为调用端源码依赖。公开 API 随意重命名参数，会破坏使用 named arguments 的 Kotlin 调用方；参数名也属于 API 稳定性设计的一部分。

**例外与取舍**

- Java 调用 Kotlin API 时，named/default arguments 的体验不同，公共跨语言 API 可能还需 `@JvmOverloads` 或明确 overload；但不能因此默认回到完整 telescoping pattern。
- 布尔值、同类型数字或字符串一旦连续出现，即使参数不多也应优先命名。
- 第一个最核心参数可保留位置写法，如 `Pizza("L", olives = 3)`；其余配置用名称提高扫描可读性。

#### 34.3 Builder pattern（构建器模式）（p261-263）

> [!note] Java 背景
> Java 不支持 named parameters 与 default arguments，因此 Builder Pattern 常用于给参数命名、允许任意顺序并提供默认值。Kotlin 已原生满足这三点，简单 builder 往往是冗余的可变层。

原书用 Kotlin 写出的 Java 风格 builder：

```kotlin
class Pizza private constructor(
val size: String,
val cheese: Int,
val olives: Int,
val bacon: Int
) {
class Builder(private val size: String) {
private var cheese: Int = 0
private var olives: Int = 0
private var bacon: Int = 0


fun setCheese(value: Int): Builder = apply {
cheese = value
}
fun setOlives(value: Int): Builder = apply {
olives = value
}


fun setBacon(value: Int): Builder = apply {
bacon = value
}


fun build() = Pizza(size, cheese, olives, bacon)
}
}
```

调用方式：

```kotlin
val myFavorite = Pizza.Builder("L").setOlives(3).build()


val villagePizza = Pizza.Builder("L")
.setCheese(1)
.setOlives(2)
.setBacon(3)
.build()
```

Kotlin 原生形式：

```kotlin
val villagePizza = Pizza(
size = "L",
cheese = 1,
olives = 2,
bacon = 3
)
```

**named/default arguments 相对简单 builder 的优势**

| 维度 | 主构造器 / factory + 默认命名参数 | Builder |
|---|---|---|
| 实现长度 | 一个声明即可 | class、mutable fields、setter-like methods、`build()` |
| 修改成本 | 改一处参数定义及调用点 | 方法名、方法参数、body、内部 field、private constructor 等多处同步 |
| 创建逻辑 | 集中在 constructor 或 factory | 分散在整个 builder class |
| 学习成本 | Kotlin 内建概念 | 人工约定；可能忘记调用 `build()` / `create()` |
| 并发性质 | function parameters 在 Kotlin 中不可变 | builder properties 通常可变，thread-safe build 更难 |
| 调用可读性 | 参数名直接在一次调用中展示 | 链式调用较长，但可表达多次累加 |

**反例：为四个普通参数维护 builder**

```kotlin
val pizza = Pizza.Builder("L")
    .setCheese(1)
    .setOlives(2)
    .setBacon(3)
    .build()
```

**正例：直接建立完整不可变初始状态**

```kotlin
val pizza = Pizza(
    size = "L",
    cheese = 1,
    olives = 2,
    bacon = 3
)
```

> [!warning] 易错点
> builder 的 mutable properties 使同一 builder 被多线程共享或重复使用时产生竞态与状态残留。constructor 参数天然是一次调用的 immutable input，不等于创建出的对象一定 immutable，但创建过程更容易推理。

#### 34.4 Builder 仍然有价值的起点（p264）

> [!note] 取舍
> 原书并非主张“永远不用 builder”。当配置不是一组单值参数，而是需要命名回调、重复聚合子元素或表达复杂创建步骤时，builder 的优势开始显现。

例如 Android `AlertDialog.Builder` 同时设置正负按钮的资源与 callback：

```kotlin
val dialog = AlertDialog.Builder(context)
.setMessage(R.string.fire_missiles)
.setPositiveButton(R.string.fire, { d, id ->
// FIRE MISSILES!
})
.setNegativeButton(R.string.cancel, { d, id ->
// User cancelled the dialog
})
```

该形式不只是给四个标量赋值：每个操作有领域名称，部分操作成对携带 label 与 behavior，后续还可能重复 `addRoute` 一类聚合调用。此时把所有内容塞进一个 constructor parameter list 未必更清楚。

> [!warning] 当前代码片段边界
> 本段原书代码在本页尚未结束；这里只保留已经出现的调用，不补写未读取的后续链条。

该 builder 调用在下一页以 `.create()` 结束：

```kotlin
val dialog = AlertDialog.Builder(context)
.setMessage(R.string.fire_missiles)
.setPositiveButton(R.string.fire, { d, id ->
// FIRE MISSILES!
})
.setNegativeButton(R.string.cancel, { d, id ->
// User cancelled the dialog
})
.create()
```

另一个典型能力是重复聚合同类元素：

```kotlin
val router = Router.Builder()
.addRoute(path = "/home", ::showHome)
.addRoute(path = "/users", ::showUsers)
.build()
```

若硬用 constructor 表达，必须先引入容器类型承载“一组相关值”或“重复项目”：

```kotlin
val dialog = AlertDialog(context,
message = R.string.fire_missiles,
positiveButtonDescription =
ButtonDescription(R.string.fire, { d, id ->
// FIRE MISSILES!
}),
negativeButtonDescription =
ButtonDescription(R.string.cancel, { d, id ->
// User cancelled the dialog
})
)


val router = Router(
routes = listOf(
Route("/home", ::showHome),
Route("/users", ::showUsers)
)
)
```

这在 Kotlin 社区通常不如 DSL notation 受欢迎。对应的声明式写法是：

```kotlin
val dialog = context.alert(R.string.fire_missiles) {
positiveButton(R.string.fire) {
// FIRE MISSILES!
}
negativeButton {
// User cancelled the dialog
}
}


val route = router {
"/home" directsTo ::showHome
"/users" directsTo ::showUsers
}
```

DSL builder 比 classic builder 更灵活、notation 更干净，代价是定义过程更难。不过 classic builder 本身也不便宜：如果团队已经决定投入精力改善复杂创建语法，DSL 往往能提供更高的可读性回报。

**builder 作为可传递的部分工厂**

classic builder 可以预先填一部分配置，再传到其他位置继续修改。例如应用默认 dialog：

```kotlin
fun Context.makeDefaultDialogBuilder() =
AlertDialog.Builder(this)
.setIcon(R.drawable.ic_dialog)
.setTitle(R.string.dialog_title)
.setOnCancelListener { it.cancel() }
```

普通 constructor / factory method 若要部分应用参数，理论上需要 currying，但 Kotlin 不直接支持。替代方案之一是保存 immutable 配置，再通过 `copy` 修改：

```kotlin
data class DialogConfig(
val icon: Int = -1,
val title: Int = -1,
val onCancelListener: (() -> Unit)? = null
//...
)


fun makeDefaultDialogConfig() = DialogConfig(
icon = R.drawable.ic_dialog,
title = R.string.dialog_title,
onCancelListener = { it.cancel() }
)
```

不过原书认为这两种方案都不常作为首选。如果要定义应用默认 dialog，更直接的做法通常是 factory function：把所有 customization elements 作为 optional arguments，由函数集中控制真正创建过程。因此“可传递的半成品 builder”只是次要优势。

**classic builder 仍合理的两类兼容场景**

1. 为了与使用 Builder Pattern 的其他语言库保持代码一致。
2. API 需要方便不支持 default arguments 或 DSL 的其他语言调用。

除此之外，Kotlin 更偏好：简单对象使用带默认参数的 primary constructor，复杂对象使用 expressive DSL。

> [!warning] 易错点
> “DSL 更优雅”不代表任何 builder 都应重写。跨语言 API、成熟外部库和需要逐步传递 mutable construction state 的场景，classic builder 可能仍是最稳定的契约。

#### 34.5 Item 34 小结（p267）

> [!abstract] 结论
> 对项目中绝大多数对象，primary constructor 是最合适的创建方式。Kotlin 中 telescoping constructor 已可视为过时：default values 更干净、灵活、可表达。简单 builder 可由 named arguments 取代；对象结构真正复杂时，再考虑 DSL。

决策路径：

```text
必要状态少且清晰
  → primary constructor
有若干独立可选值
  → primary constructor / factory + default & named arguments
需要重复聚合、层次嵌套、命名回调
  → DSL builder
必须服务 Java 等外部调用方或兼容既有库
  → classic builder 仍可保留
```

### Item 35：Consider defining a DSL for complex object creation（考虑为复杂对象创建定义 DSL）（p268）

> [!note] 规则
> 当创建目标由大量配置或层次化对象组成时，考虑把 Kotlin 的 lambda、extension、infix、operator 与 function type with receiver 组合成 type-safe DSL。DSL 定义成本高，应只用于复杂且高频的结构表达。

#### 35.1 DSL 适合表达什么（p268）

Kotlin DSL 常呈现为“配置文件一样的代码”：隐藏样板与装配复杂度，让开发者直接表达意图。它特别适合两类目标：

- **hierarchical structure**：HTML、UI tree、route tree、test tree；
- **complex configuration**：Gradle、server routing、多个子项与回调的对象。

**为什么**

普通 constructor 很适合扁平且固定的参数集；一旦结构包含任意数量的子节点、嵌套作用域与领域操作，调用方就会被中间容器和括号淹没。DSL 用嵌套块直接映射目标结构，同时保留 Kotlin 的静态类型检查。

**反例：用层层构造器表达树**

```kotlin
Body(
    children = listOf(
        Div(
            children = listOf(
                Anchor(
                    href = "https://kotlinlang.org",
                    target = ATarget.blank,
                    text = "Main site"
                )
            )
        ),
        Text("Some content")
    )
)
```

**正例：HTML DSL**

```kotlin
body {
div {
a("https://kotlinlang.org") {
target = ATarget.blank
+"Main site"
}
}
+"Some content"
}
```

结构对应关系一眼可见：`body` 包含 `div` 和文本，`div` 包含 `a`，`a` 具有 `target` 与文本。`+"..."` 用 operator 把 text node 加到当前 receiver。

> [!warning] 易错点
> DSL 只是宿主语言里的 API，不是无规则的配置文本。设计者仍需明确 receiver、可调用成员、嵌套范围、构建时机与错误反馈；语法“像自然语言”不能替代契约。

**例外与取舍**

- 一次性创建简单对象时，DSL 会隐藏直接构造关系并增加学习成本。
- DSL 使用频率低、团队不熟悉时，named parameters 或普通 builder 可能更易维护。
- 目标结构越接近树，DSL 的收益通常越高。

#### 35.2 UI DSL：Android 与 TornadoFX（p268-269）

> [!note] 核心考点
> DSL 的嵌套 lambda 可以直接对应 UI containment；当前 receiver 决定块内能创建和配置哪些 view。

Anko 中的 Android view：

```kotlin
verticalLayout {
val name = editText()
button("Say Hello") {
onClick { toast("Hello, ${name.text}!") }
}
}
```

- `verticalLayout {}` 建立父布局作用域；
- `editText()` 创建输入节点并返回引用；
- `button(...) {}` 同时创建按钮并进入按钮配置块；
- `onClick {}` 绑定行为，lambda 捕获 `name`；
- 结构与事件绑定都留在同一局部上下文。

TornadoFX 在 JavaFX 之上用同样思路构造 desktop UI：

```kotlin
class HelloWorld : View() {
override val root = hbox {
label("Hello world") {
addClass(heading)
}


textfield {
promptText = "Enter your name"
}
}
}
```

**反例：DSL 块中依赖不清楚的全局函数**

```kotlin
verticalLayout {
    create()
    configure()
}
```

若名称不体现目标，receiver 又过宽，嵌套结构虽短却难以理解。

**正例：领域词汇对应节点与动作**

```kotlin
verticalLayout {
    val name = editText()
    button("Say Hello") {
        onClick { toast("Hello, ${name.text}!") }
    }
}
```

> [!warning] 易错点
> DSL 中省略显式接收者会提升流畅度，也可能造成 receiver ambiguity。后文需要用 `@DslMarker` 限制错误的外层 receiver 访问。

#### 35.3 配置 DSL：Ktor、Kotlin Test 与 Gradle（p270-271）

> [!note] 共同结构
> 不同领域的 DSL 外观不同，但都把“名词形成作用域、动词形成操作、嵌套形成层次”映射成普通 Kotlin 调用。

**Ktor routing DSL**

```kotlin
fun Routing.api() {
route("news") {
get {
val newsData = NewsUseCase.getAcceptedNews()
call.respond(newsData)
}
get("propositions") {
requireSecret()
val newsData = NewsUseCase.getPropositions()
call.respond(newsData)
}
}
// ...
}
```

`route("news")` 建立路径前缀，嵌套 `get` 定义不同 endpoint；认证与响应代码就在对应 route scope 内。

**Kotlin Test specification**

```kotlin
class MyTests : StringSpec({
"length should return size of string" {
"hello".length shouldBe 5
}
"startsWith should test for a prefix" {
"world" should startWith("wor")
}
})
```

字符串直接成为测试名称，嵌套 lambda 成为 test body，`shouldBe` / `should startWith` 形成领域断言语言。它比手工注册名称与 callback 更接近测试规范本身。

**Gradle DSL**

```kotlin
plugins {
`java-library`
}


dependencies {
api("junit:junit:4.12")
implementation("junit:junit:4.12")
testImplementation("junit:junit:4.12")
}


configurations {
implementation {
resolutionStrategy.failOnVersionConflict()
}
}


sourceSets {
main {
java.srcDir("src/core/java")
}
}


java {
sourceCompatibility = JavaVersion.VERSION_11
targetCompatibility = JavaVersion.VERSION_11
}
```

这段代码展示了多种 DSL 元素：块式 extension、作用域内 function、property assignment、反引号标识符和层次化 configuration object。

> [!warning] 当前代码片段边界
> 本页 `tasks { ... }` 尚未读取完整，因此本段先保留至 `java { ... }`，不推测后续任务配置。

原书 Gradle 示例最后还有 `tasks` 配置：

```kotlin
tasks {
test {
testLogging.showExceptions = true
}
}
```

DSL 让复杂、层次化 data structure 更容易创建，同时仍能使用 Kotlin 的全部语言能力和 IDE hints。与动态 Groovy DSL 相比，Kotlin DSL 的关键价值是 [[类型安全]]。

#### 35.4 Defining your own DSL（定义自己的 DSL）（p272）

> [!note] 学习路径
> 自定义 DSL 的基础不是 parser，而是 function type；再向前一步理解 [[带接收者的函数类型]]（function type with receiver），就能让嵌套 block 在特定 builder context 中调用领域操作。

**普通函数类型**表示“可以像函数一样使用的对象”。例如 `filter` 接收 `(T) -> Boolean` predicate，决定元素是否被接受：

```kotlin
inline fun <T> Iterable<T>.filter(
predicate: (T) -> Boolean
): List<T> {
val list = arrayListOf<T>()
for (elem in this) {
if (predicate(elem)) {
list.add(elem)
}
}
return list
}
```

常见 function type：

| 类型 | 含义 |
|---|---|
| `() -> Unit` | 无参数，返回 `Unit` |
| `(Int) -> Unit` | 接收一个 `Int`，返回 `Unit` |
| `(Int) -> Int` | 接收一个 `Int`，返回 `Int` |
| `(Int, Int) -> Int` | 接收两个 `Int`，返回 `Int` |
| `(Int) -> () -> Unit` | 接收 `Int`，返回另一个无参 `Unit` 函数 |
| `(() -> Unit) -> Unit` | 接收一个无参 `Unit` 函数，返回 `Unit` |

创建 function type 实例的三种基本方式：

1. lambda expression；
2. anonymous function；
3. function reference。

命名函数：

```kotlin
fun plus(a: Int, b: Int) = a + b
```

三种对应对象：

```kotlin
val plus1: (Int, Int)->Int = { a, b -> a + b }
val plus2: (Int, Int)->Int = fun(a, b) = a + b
val plus3: (Int, Int)->Int = ::plus
```

属性类型已声明时，lambda 与 anonymous function 的 argument types 可推断；反过来，显式标参数类型时，属性的 function type 可推断：

```kotlin
val plus4 = { a: Int, b: Int -> a + b }
val plus5 = fun(a: Int, b: Int) = a + b
```

anonymous function 与普通函数结构相似，只是没有名字；lambda 则是更短的 anonymous function notation。

**反例：为一次策略硬建接口**

```kotlin
fun interface IntOperation {
    fun apply(a: Int, b: Int): Int
}
```

当需求只是传递行为且不需要额外协议时，函数类型更直接。

**正例：让函数成为值**

```kotlin
val operation: (Int, Int) -> Int = ::plus
```

> [!warning] 易错点
> `(Int) -> () -> Unit` 与 `((Int) -> Unit) -> Unit` 完全不同：前者返回函数，后者接收函数。复习时按箭头结合与括号逐层读，不要只数参数。

#### 35.5 Function type with receiver（带接收者的函数类型）（p274-275）

> [!note] 定义
> extension function 也能表示成值：在普通 function type 前加 receiver type，并用点分隔，形成 `Receiver.(Arguments) -> ReturnType`。

普通 extension function：

```kotlin
fun Int.myPlus(other: Int) = this + other
```

anonymous extension function：

```kotlin
val myPlus = fun Int.(other: Int) = this + other
```

显式类型：

```kotlin
val myPlus: Int.(Int)->Int =
fun Int.(other: Int) = this + other
```

lambda with receiver 中，`this` 指向 extension receiver：

```kotlin
val myPlus: Int.(Int)->Int = { this + it }
```

这种对象有三种调用方式：

```kotlin
myPlus.invoke(1, 2)
myPlus(1, 2)
1.myPlus(2)
```

三种写法只是调用视角不同：把 receiver 作为 `invoke` 的第一个输入、当普通 function value 调用，或按 extension function 语法调用。

**`apply` 展示 receiver 的价值**

```kotlin
inline fun <T> T.apply(block: T.() -> Unit): T {
this.block()
return this
}


class User {
var name: String = ""
var surname: String = ""
}


val user = User().apply {
name = "Marcin"
surname = "Moskała"
}
```

`block: T.() -> Unit` 使 block 内的 `this` 成为该 `T`；属性可直接写作 `name`、`surname`。`apply` 执行配置后返回同一个 receiver，天然适合对象初始化。

**反例：普通 lambda 反复显式引用 builder**

```kotlin
fun buildUser(block: (User) -> Unit): User {
    val user = User()
    block(user)
    return user
}

val user = buildUser { value ->
    value.name = "Marcin"
    value.surname = "Moskała"
}
```

**正例：receiver 让配置语句聚焦领域属性**

```kotlin
fun buildUser(block: User.() -> Unit): User = User().apply(block)

val user = buildUser {
    name = "Marcin"
    surname = "Moskała"
}
```

> [!warning] 易错点
> receiver 省略并没有改变成员所属对象；嵌套多个 receiver 时，同名成员可能解析到意外层级。复杂 DSL 应结合 `@DslMarker` 与必要的显式 `this@label`。

**例外与取舍**

- 只传计算策略、不配置上下文对象时，普通 `(T) -> R` 更清晰。
- receiver DSL 会隐藏参数来源；团队不熟悉时，应保持领域词汇明确并提供示例。

#### 35.6 从目标语法反推 HTML table DSL（p275-278）

> [!note] 设计方法
> 先写希望调用方使用的语法，再从每一层允许出现的词反推 receiver type。top-level 入口创建根 builder；每个嵌套函数创建子 builder，以 `apply(init)` 执行配置并收集数据。

目标 DSL：

```kotlin
fun createTable(): TableBuilder = table {
tr {
for (i in 1..2) {
td {
+"This is column $i"
}
}
}
}
```

逐层推导：

1. `table` 位于最外层、没有 receiver，所以应是 top-level function。
2. `table {}` 内只能出现 table 级操作，如 `tr`，所以其参数类型是 `TableBuilder.() -> Unit`。
3. `tr {}` 内只能出现 row 级操作，如 `td`，所以其参数类型是 `TrBuilder.() -> Unit`。
4. `td {}` 内需要接收文本，因此由 `TdBuilder` 定义 string unary plus。

骨架：

```kotlin
fun table(init: TableBuilder.()->Unit): TableBuilder {
//...
}


class TableBuilder {
fun tr(init: TrBuilder.() -> Unit) { /*...*/ }
}


class TrBuilder {
fun td(init: TdBuilder.()->Unit) { /*...*/ }
}


class TdBuilder
```

**用 operator 定义文本语句**

原书随后用这一表达式解释 unary plus：

```kotlin
+"This is row $i"
```

它是 `String` 上的一元 `+` 运算，且只在 `TdBuilder` scope 中定义：

```kotlin
class TdBuilder {
var text = ""


operator fun String.unaryPlus() {
text += this
}
}
```

因此 `+"text"` 的含义不是数字取正，而是把 string 追加到当前 table cell 的 `text`。

> [!warning] 原文示例不一致
> 目标 DSL 在 p276 写的是 `+"This is column $i"`，p277 讲解时写成 `+"This is row $i"`。两段代码按原文保留；这是文本内容差异，不影响 `String.unaryPlus()` 的机制。

**初始化 root builder**

每一层都需要：创建 builder → 用 `init` 初始化 → 取得其中数据。最直接的 `table`：

```kotlin
fun table(init: TableBuilder.()->Unit): TableBuilder {
val tableBuilder = TableBuilder()
init.invoke(tableBuilder)
return tableBuilder
}
```

借助 `apply` 可缩短为：

```kotlin
fun table(init: TableBuilder.()->Unit) =
TableBuilder().apply(init)
```

**收集行与单元格**

```kotlin
class TableBuilder {
var trs = listOf<TrBuilder>()


fun tr(init: TrBuilder.()->Unit) {
trs = trs + TrBuilder().apply(init)
}
}


class TrBuilder {
var tds = listOf<TdBuilder>()


fun td(init: TdBuilder.()->Unit) {
tds = tds + TdBuilder().apply(init)
}
}
```

完整数据流：

```text
table(init)
  → 创建 TableBuilder
  → init 的 receiver = TableBuilder
  → tr(init)
      → 创建 TrBuilder 并 apply
      → 放入 trs
      → td(init)
          → 创建 TdBuilder 并 apply
          → String.unaryPlus() 累加 text
          → 放入 tds
  → 返回已包含整棵结构的 TableBuilder
```

**反例：所有 block 都使用无约束的同一个 receiver**

```kotlin
class HtmlBuilder {
    fun table(block: HtmlBuilder.() -> Unit) {}
    fun tr(block: HtmlBuilder.() -> Unit) {}
    fun td(block: HtmlBuilder.() -> Unit) {}
}
```

这样 `td { table { tr { } } }` 等不合法结构也可能被 IDE 提示并通过类型检查。

**正例：每层使用不同 builder type**

```kotlin
fun table(init: TableBuilder.() -> Unit) = TableBuilder().apply(init)
class TableBuilder { fun tr(init: TrBuilder.() -> Unit) { /*...*/ } }
class TrBuilder { fun td(init: TdBuilder.() -> Unit) { /*...*/ } }
```

> [!warning] 性能与可变性
> 示例用 `trs = trs + ...`、`tds = tds + ...`，每次都会创建新 list；它适合说明 DSL 机制，不等于大规模构建时的最佳性能实现。若替换成 mutable collection，不应改变 DSL 对外行为。

**可进一步改进**

原书指出可用 Item 15 的 `DslMarker` 改进。[[DSL marker]] 会限制嵌套 lambda 中多个隐式 receiver 的可见性，避免在内层误调用外层 builder 成员。

#### 35.7 When should we use it?（何时使用 DSL）（p278-279）

> [!note] 适用条件
> DSL 最适合表达 complicated data structures、hierarchical structures 或 huge amount of data；当重复样板很多，且没有更简单的 Kotlin feature 可以消除时，再考虑定义 DSL。

**收益**

- 让目标结构与源码嵌套结构一致。
- 消除中间 description object、重复 `add` / `build` 与括号样板。
- 使用完整 Kotlin 表达式，并获得静态类型检查与 IDE hints。
- 把复杂装配规则集中在 library 实现中，调用方只写意图。

**成本**

- DSL 只描述 information，用户不一定容易追踪它最终怎样被执行。
- 复杂能力可能难以发现，尤其对不熟悉 DSL 的开发者。
- 定义与维护 receiver hierarchy、operator、infix 和 marker 本身有学习成本。
- abstraction 可能增加运行时对象、lambda 或集合构建开销。

**判断表**

| 场景 | 建议 |
|---|---|
| 3-5 个独立标量配置 | primary constructor + named/default arguments |
| 有名称的创建策略或可能返回 subtype | factory function |
| 少量顺序步骤，且需跨语言兼容 | classic builder |
| 大量重复子项 | DSL 值得考虑 |
| 深层 parent-child hierarchy | DSL 优势明显 |
| 一次性、低频、团队不熟悉 | 优先简单 API，避免 DSL |
| 可沉淀为跨项目 library | 更适合投入设计 DSL |

**反例：简单对象过度 DSL 化**

```kotlin
val user = user {
    name { value("Marcin") }
    surname { value("Moskala") }
}
```

两个字段用普通 constructor 更清楚：

```kotlin
val user = User(name = "Marcin", surname = "Moskala")
```

**正例：层次和重复本来就是领域核心**

```kotlin
val route = router {
    "/home" directsTo ::showHome
    "/users" directsTo ::showUsers
}
```

> [!warning] 易错点
> “能写成 DSL”不是采用理由。所有结构都能用 constructor 或 builder 表达；DSL 的价值在于消除**不携带读者所需信息的重复样板**。若只是换一种炫技语法，却让执行过程更难追踪，就是负收益。

**例外与取舍**

- DSL 更适合由 library 提供，而非每个项目自行发明：优秀 DSL 很难设计，library 可摊薄学习与维护成本。
- 对复杂对象但创建次数极少的场景，直接 builder/constructor 可能更经济。
- 为外语种调用方设计公共 API 时，应同时提供普通 function/builder 入口，不能假设对方能使用 Kotlin receiver lambda。

#### 35.8 Item 35 小结（p279）

> [!abstract] 结论
> DSL 是嵌入宿主语言的 special language，能显著简化 complex object 与 object hierarchy 的创建；代价是定义困难、实现可能令人困惑、新成员需要学习。只有提供真实价值时才使用，理想落点通常是可复用 library。

本章最终选择框架：

```text
简单、完整状态 ───────────────→ primary constructor
可选单值参数 ────────────────→ default + named arguments
需要命名策略/缓存/子类型/失败 ─→ factory function
创建过程持有状态 ─────────────→ factory class
大量重复或层次化结构 ─────────→ type-safe DSL
```

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. factory function 相对 constructor 的八项语言能力是什么？
> 2. 为什么 `listOf` 可以在不同平台返回不同 concrete class，而调用方仍保持稳定？
> 3. `getInstance` 与 `newInstance` 的命名分别暗示什么对象身份契约？
> 4. 为什么 factory function 不能替代 subclass 对 superclass constructor 的直接调用？
> 5. companion object factory 与 Java static factory 外形相似，但 companion 还多出哪些能力？
> 6. extension factory 要求目标类型预先具备什么声明？它为什么不能访问 private member？
> 7. public top-level factory 为什么可能污染 IDE completion？
> 8. fake constructor 的两个主要适用理由是什么？为什么不推荐 companion `invoke` 模拟它？
> 9. 什么时候需要 factory class，而无状态 factory function 不够？
> 10. data model 与 `data class` 为什么不是同一个概念？
> 11. default + named arguments 如何淘汰 telescoping constructor pattern？
> 12. 连续出现同类型位置参数时，named arguments 解决了什么问题？
> 13. 简单 Builder Pattern 相对主构造器有哪些实现、阅读和并发成本？
> 14. classic builder 在哪两类跨语言/兼容场景仍然合理？
> 15. 什么是 `Receiver.(Arguments) -> ReturnType`？lambda 内的 `this` 指向谁？
> 16. `apply` 为什么天然适合构建 DSL？
> 17. table DSL 如何用 `TableBuilder`、`TrBuilder`、`TdBuilder` 限制每层合法操作？
> 18. `String.unaryPlus()` 在 HTML DSL 中承担什么领域含义？
> 19. `@DslMarker` 主要防止哪类 receiver ambiguity？
> 20. 哪三类数据结构最值得使用 DSL，何时 DSL 属于 overkill？

## 相关笔记

- [[Kotlin]]
- [[工厂方法模式]]
- [[主构造器]]
- [[命名参数]]
- [[默认参数]]
- [[Builder Pattern]]
- [[函数类型]]
- [[带接收者的函数类型]]
- [[类型安全 DSL]]
- [[DSL marker]]
