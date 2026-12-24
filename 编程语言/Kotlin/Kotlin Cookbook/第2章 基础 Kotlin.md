---
title: "第2章 基础 Kotlin"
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
pages: "40-67"
status: 精读完成
rating: 重点复习
source_chars: 36602
---

# 第2章 基础 Kotlin

> [!abstract] 全章主线
> 本章 9 个配方**不依赖任何具体库**，纯语言基础。主线可以概括成三句话：
> 1. **空安全是类型系统的一部分**（2.1）：不加 `?` 就永不为 null；配套 `?.`（安全调用）、`?:`（[[Elvis 运算符]]）、`!!`（非空断言，**代码坏味道**）、`as?`（安全转换）。跨 Java 边界时（2.2）用 **JSR-305 注解 + `-Xjsr305=strict`** 收紧[[平台类型]]。
> 2. **Java 互操作要靠注解补洞**（2.3）：Java 没有默认参数，用 `@JvmOverloads` 让编译器**生成重载**。
> 3. **Kotlin 没有隐式数值提升**（2.4-2.8）：显式 `toInt()/toLong()`…、`toString(radix)` 按进制打印、自造 `**` [[中缀函数]]做幂运算、`shl/shr/ushr` 移位、`and/or/xor/inv` 位运算。
> 最后 2.9 用 [[Pair]] 收尾：`a to b` 就是 `Pair(a, b)`，且 `Pair` 是 [[data class]]，支持[[解构声明]]。

> [!tip] 章节定位与复习建议
> - 本章是**「从 Java 转到 Kotlin 时最容易踩坑」**的一章，尤其 2.4（无隐式提升）与 2.7（`ushr` 求中点）。
> - 三个必须会背的公式 / 结论：
>   - 二的补码：`n` 的补码 = `-(~n + 1)`，所以 **`4.inv() == -5`**；
>   - 大整数求中点：**`(high + low) / 2` 会溢出变负**，应写 **`(high + low) ushr 1`**；
>   - 移位即乘除 2：`1 shl n` 翻倍，`235 shr n` 折半。
> - 本章出现大量 JUnit 5（`assertAll`）与 Hamcrest（`equalTo` / `closeTo` / `hasKey` / `hasValue` / `` `is` ``）断言，复习时顺带回忆测试写法。

## 本章结构概览

| 配方 | 标题 | 页码 | 核心 API / 结论 |
|---|---|---|---|
| 2.1 | Using Nullable Types in Kotlin | p40-43 | `String` vs `String?`、`?.`、`?:`、`!!`、`as?`、[[智能转换]] |
| 2.2 | Adding Nullability Indicators to Java | p43-45 | JSR-305 `@Nonnull(when=...)`、`-Xjsr305=strict` |
| 2.3 | Adding Overloaded Methods for Java | p45-50 | `@JvmOverloads`、`addProduct$default`、[[data class]] 构造重载 |
| 2.4 | Converting Between Types Explicitly | p50-52 | `toInt/toLong/toFloat/toDouble/...`，无隐式提升 |
| 2.5 | Printing to Different Bases | p52-55 | `Int.toString(radix)`，radix ∈ [2, 36] |
| 2.6 | Raising a Number to a Power | p55-58 | 自造 `infix fun Int.`**`(x: Int)` |
| 2.7 | Using Bitwise Shift Operators | p58-61 | `shl` / `shr` / `ushr` |
| 2.8 | Using Bitwise Boolean Operators | p61-64 | `and` / `or` / `xor` / `inv`、RGBA 拆解 |
| 2.9 | Creating Pair Instances with to | p64-67 | `infix fun A.to(that: B)`、`mapOf("a" to 1)` |

## 2.1 Using Nullable Types in Kotlin（p40-43）

> [!abstract] 本节主线
> 想保证变量永不为 null → **声明类型时不加问号**；可空类型配合 **`?.`（安全调用）** 与 **`?:`（Elvis）** 使用。

| 项 | 内容 |
|---|---|
| Problem | 想确保一个变量永不为 null |
| Solution | 类型声明**不加尾部问号**；可空类型则配合 `?.` 与 `?:` |

### Example 2-1：非空变量

```kotlin
var name: String
// ... later ...
name = "Dolly"      // 赋值给非空 String
// name = null      // 赋 null 不能编译
```

| 行 | 说明（原文标注） |
|---|---|
| `name = "Dolly"` | Assignment to a non-null string |
| `// name = null` | **Assignment to null does not compile** |

### Example 2-2：可空变量

```kotlin
class Person(val first: String,
             val middle: String?,
             val last: String)
val jkRowling = Person("Joanne", null, "Rowling")
val northWest = Person("North", null, "West")
```

> [!note] 核心考点
> 即便 `middle` 允许 null，**调用构造时仍然必须为 `middle` 传值**（哪怕是 `null`）—— 参数没有默认值时不能省略。
> 原文的花絮：J.K. Rowling 没有中间名，取 K 作为首字母以纪念其祖母 Katherine；North West 同理。

### 四个运算符总表（p41-43）

| 运算符 / 写法 | 名称 | 行为 | 结果类型 |
|---|---|---|---|
| `if (x != null)` + `val` | [[智能转换]]（smart cast） | 块内把 `String?` 当 `String` 用 | 非空的 `String` |
| `x!!` | not-null assertion（bang-bang） | 强制视为非空，**不符则抛异常** | `String`（但**可能 NPE**） |
| `x?.y` | safe call（安全调用） | `x` 为 null 时**短路返回 null** | **仍然可空**（如 `Int?`） |
| `x ?: default` | [[Elvis 运算符]] | 左侧非 null 则返回左侧，否则返回右侧 | 非空 |
| `x as? T` | safe cast（安全转换） | 转换失败返回 null，**不抛 `ClassCastException`** | `T?` |

#### Example 2-3：`val` 上的 null 检查 → smart cast 成功

```kotlin
val p = Person(first = "North", middle = null, last = "West")
if (p.middle != null) {
    val middleNameLength = p.middle.length      // Smart cast to non-null String
}
```

> [!note] 为什么能 smart cast？
> 因为 `p` 用 **`val`** 声明，**一旦赋值就不会再变**，编译器可以确信 `p.middle` 在检查与访问之间没有变化。

#### Example 2-4：`var` 上 smart cast 失败

```kotlin
var p = Person(first = "North", middle = null, last = "West")
if (p.middle != null) {
    // val middleNameLength = p.middle.length   // Smart cast to String impossible,
                                                // because p.middle is a complex expression
    val middleNameLength = p.middle!!.length    // Null-asserted（除非万不得已，别这么写）
}
```

> [!warning] 易错点：`var` 会破坏 smart cast
> `p` 是 `var` 时，Kotlin **假定它在定义到访问之间可能改变**，因此拒绝 smart cast。
> 原文对 `!!` 的评价非常直接：**"which is a code smell if ever there was one"**（再没有比这更典型的代码坏味道了）。
> `!!` 是 **Kotlin 代码中仍能拿到 `NullPointerException` 的少数途径之一**，能免则免。

#### Example 2-5 / 2-6：安全调用 + Elvis

```kotlin
var p = Person(first = "North", middle = null, last = "West")
val middleNameLength = p.middle?.length      // Safe call; the resulting type is Int?
```

```kotlin
var p = Person(first = "North", middle = null, last = "West")
val middleNameLength = p.middle?.length ?: 0   // Elvis operator, returns 0 if middle is null
```

> [!note] 核心考点
> `?.` 的问题是**推断出的结果类型仍然可空**（`Int?`，"which is probably not what you want"）→ 必须**与 `?:` 组合**才能得到非空值。

> [!tip] 原文 TIP
> **Elvis 运算符右侧可以是一个表达式**，所以校验函数参数时可以写 `return` 或 `throw`：
> `val x = arg ?: throw IllegalArgumentException(...)` / `arg ?: return`。
> （原文玩笑：`?:` 歪着头看就是猫王 Elvis Presley —— 该运算符其实**借自 Groovy**，见 p67 脚注 1。）

#### Example 2-7：安全转换 `as?`

```kotlin
val p1 = p as? Person     // Variable p1 is of type Person?
```

> [!note] 结论
> 转换成功 → 得到 `Person`；失败 → `p1` 得到 `null`。**目的是避免抛 `ClassCastException`**。

---

## 2.2 Adding Nullability Indicators to Java（p43-45）

> [!abstract] 本节主线
> Kotlin 代码要调 Java 代码，并**强制**对方的空性注解 → **启用 JSR-305 空性注解**，加编译参数 **`-Xjsr305=strict`**。

| 项 | 内容 |
|---|---|
| Problem | Kotlin 需要与 Java 交互，并希望强制（enforce）空性注解 |
| Solution | 用编译期参数 `-Xjsr305=strict` 强制 JSR-305 空性注解 |

### Example 2-8：可空 vs 非空

```kotlin
var s: String  = "Hello, World!"    // Cannot be null, or code won't compile
var t: String? = null               // Question mark on type indicates a nullable type
```

> [!note] 问题所在
> Kotlin 在**编译期由类型系统**强制空安全；**Java 语言本身没有这套机制**。
> 但 Java 在 `javax.annotation` 包里有 **`@Nonnull` 注解**；虽然该规范（JSR-305）**现在被认为已休眠（dormant）**，但**许多库带有「JSR-305 兼容」注解**，**Kotlin 支持它们**。

### 三套构建配置（p44-45）

#### Example 2-9：Gradle（Groovy DSL）

```groovy
sourceCompatibility = 1.8
compileKotlin {
    kotlinOptions {
        jvmTarget = "1.8"
        freeCompilerArgs = ["-Xjsr305=strict"]
    }
}
compileTestKotlin {
    kotlinOptions {
        jvmTarget = "1.8"
        freeCompilerArgs = ["-Xjsr305=strict"]
    }
}
```

#### Example 2-10：Gradle（Kotlin DSL）

```kotlin
tasks.withType<KotlinCompile> {
    kotlinOptions {
        jvmTarget = "1.8"
        freeCompilerArgs = listOf("-Xjsr305=strict")
    }
}
```

#### Example 2-11：Maven（POM）

```xml
<plugin>
    <groupId>org.jetbrains.kotlin</groupId>
    <artifactId>kotlin-maven-plugin</artifactId>
    <version>${kotlin.version}</version>
    <executions>...</executions>
    <configuration>
        <nowarn>true</nowarn>  <!-- Disable warnings -->
        <args>
            <!-- Enable strict mode for JSR-305 annotations -->
            <arg>-Xjsr305=strict</arg>
            ...
        </args>
    </configuration>
</plugin>
```

| 构建工具 | 关键配置 | 覆盖范围 |
|---|---|---|
| Gradle Groovy | `freeCompilerArgs = ["-Xjsr305=strict"]`，需分别写在 `compileKotlin` 与 `compileTestKotlin` | 主代码 + 测试代码 |
| Gradle Kotlin | `tasks.withType<KotlinCompile>` 统一配置 | 所有 Kotlin 编译任务 |
| [[Maven]] | `<arg>-Xjsr305=strict</arg>`（另可 `<nowarn>true</nowarn>` 关警告） | kotlin-maven-plugin |

> [!warning] 易错点
> Groovy 版要**写两遍**（`compileKotlin` 与 `compileTestKotlin` 各自一份）；Kotlin DSL 版用 `tasks.withType<KotlinCompile>` **一次搞定所有 Kotlin 编译任务**。

### `@Nonnull` 的 `when` 属性语义表（p45）

| `when` 取值 | Kotlin 侧判定 |
|---|---|
| `When.ALWAYS` | 视为**非空**类型 |
| `When.MAYBE` / `When.NEVER` | 视为**可空**类型 |
| `When.UNKNOWN` | 视为**[[平台类型]]（platform type）**，空性未知 |

> [!note] 核心考点
> 默认情况下 Java 类型在 Kotlin 里是**平台类型**（`String!`），可当非空也可当可空用，编译器不报错；
> 加上 `-Xjsr305=strict` 后，注解被**严格执行**，平台类型被收窄成明确的 `String` 或 `String?`。
> 典型场景：**使用 Spring Framework 时**（原文即以 Spring 为例）。

---

## 2.3 Adding Overloaded Methods for Java（p45-50）

> [!abstract] 本节主线
> Kotlin 函数有默认参数，Java 想「不写全参数」地调用 → 给函数加 **`@JvmOverloads`** 注解，编译器会**生成全部重载**。

### Example 2-12：带默认参数的 Kotlin 函数

```kotlin
fun addProduct(name: String, price: Double = 0.0, desc: String? = null) =
    "Adding product with $name, ${desc ?: "None" }, and " +
            NumberFormat.getCurrencyInstance().format(price)
```

| 参数 | 是否必需 | 默认值 | 类型 |
|---|---|---|---|
| `name` | 必需 | — | `String` |
| `price` | 可选 | `0.0` | `Double` |
| `desc` | 可选 | `null` | `String?` |

### Example 2-13：Kotlin 侧调用（1/2/3 个参数都行）

```kotlin
@Test
fun `check all overloads`() {
    assertAll("Overloads called from Kotlin",
        { println(addProduct("Name", 5.0, "Desc")) },
        { println(addProduct("Name", 5.0)) },
        { println(addProduct("Name")) }
    )
}
```

> [!tip] 原文 TIP
> **可选或可空的参数应放在函数签名的末尾**，这样用位置参数调用时才能省略。

### Example 2-14：Java 侧调用（**未加注解**时必须写全）

```java
@Test
void supplyAllArguments() {
    System.out.println(OverloadsKt.addProduct("Name", 5.0, "Desc"));
}
```

### Example 2-15：加 `@JvmOverloads` 后 Java 可用全部重载

```java
@Test
void checkOverloads() {
    assertAll("overloads called from Java",
        () -> System.out.println(OverloadsKt.addProduct("Name", 5.0, "Desc")),
        () -> System.out.println(OverloadsKt.addProduct("Name", 5.0)),
        () -> System.out.println(OverloadsKt.addProduct("Name"))
    );
}
```

> [!note] 规则记忆
> Java **不支持方法默认参数** → 不加注解时 Java 必须提供全部实参。
> 生成的类名：`OverloadsKt`（文件名 + `Kt`，呼应第 1 章 1.3）。

### 反编译对照：为什么会这样（p47-48）

#### Example 2-16：无 `@JvmOverloads`（只有一个方法）

```java
@NotNull
public static final String addProduct(@NotNull String name,
    double price, @Nullable String desc) {
    Intrinsics.checkParameterIsNotNull(name, "name");
    // ...
}
```

#### Example 2-17：有 `@JvmOverloads`（生成了重载）

```java
// public final class OverloadsKt {
@JvmOverloads
@NotNull
public static final String addProduct(@NotNull String name,
    double price, @Nullable String desc) {
    Intrinsics.checkParameterIsNotNull(name, "name");

   // ...
}

@JvmOverloads
@NotNull
public static final String addProduct(
    @NotNull String name, double price) {
    return addProduct$default(name, price,
        (String)null, 4, (Object)null);
}

@JvmOverloads
@NotNull
public static final String addProduct(@NotNull String name) {
    return addProduct$default(name, 0.0D,
        (String)null, 6, (Object)null);
}
```

| 观察点 | 说明 |
|---|---|
| `addProduct$default(...)` | 编译器生成的 **synthetic 方法**，负责填默认值 |
| 掩码 `4` / `6` | 位掩码，标记**哪些参数用默认值**（2 个参数版本缺 `desc`（bit 2 = 4），1 个参数版本缺 `price` + `desc`（bit 1 + bit 2 = 6）） |
| `(Object)null` | 最后一个参数是 `DefaultConstructorMarker` 槽位（方法场景为 null） |

> [!note] 核心结论
> 生成的类里**包含额外的方法，它们用提供的默认参数调用那个完整方法**（原文："The generated class includes additional methods that invoke the full method with supplied, default arguments."）。

### 构造函数场景（p48-50）

#### Example 2-18：`data class` + `@JvmOverloads constructor`

```kotlin
data class Product @JvmOverloads constructor(
    val name: String,
    val price: Double = 0.0,
    val desc: String? = null
)
```

> [!note] 为什么要写 `constructor` 关键字
> **必须显式写出 `constructor` 调用，才能把 `@JvmOverloads` 注解加到它上面**（注解目标是构造器本身）。
> 生成 **3 个构造器**：全 3 参、`name + price`、仅 `name`。

#### Example 2-19 / 2-20：Kotlin 与 Java 侧各自实例化

```kotlin
@Test
internal fun `check overloaded Product contructor`() {
    assertAll("Overloads called from Kotlin",
        { println(Product("Name", 5.0, "Desc")) },
        { println(Product("Name", 5.0)) },
        { println(Product("Name")) }
    )
}
```

```java
@Test
void checkOverloadedProductCtor() {
    assertAll("overloads called from Java",
        () -> System.out.println(new Product("Name", 5.0, "Desc")),
        () -> System.out.println(new Product("Name", 5.0)),
        () -> System.out.println(new Product("Name"))
    );
}
```

> [!warning] 原文笔误（照录）
> Kotlin 测试函数名写作 `` `check overloaded Product contructor` `` —— **`contructor` 少了一个 s**（应为 constructor）。语料/原书如此，笔记照录不改动。

#### Example 2-21：反编译出的构造器

```java
@JvmOverloads
public Product(@NotNull String name, double price,
    @Nullable String desc) {
    Intrinsics.checkParameterIsNotNull(name, "name");
    super();
    this.name = name;
    this.price = price;
    this.desc = desc;
}
@JvmOverloads
public Product(String var1, double var2, String var4,
    int var5, DefaultConstructorMarker var6) {
    // ...
    this(var1, var2, var4);      // Calls three-argument constructor
}
@JvmOverloads
public Product(@NotNull String name, double price) {
    this(name, price, (String)null, 4, (DefaultConstructorMarker)null);
}
@JvmOverloads
public Product(@NotNull String name) {
   this(name, 0.0D, (String)null, 6, (DefaultConstructorMarker)null);
}
```

> [!warning] 本节最重要的坑（原文 WARNING）
> **标注了 `@JvmOverloads` 的构造器，并不会用「相同参数个数」去调 `super`**；
> 它们一律**走参数最多的那个构造器，并补上默认值**。
> 对比 Java：Java 里每个构造器用 `super` 调父类，且重载时常按**相同参数个数**调 `super` —— **这里不是这样**。
> 推论：**继承场景下，父类构造器被调用的永远是「全参数版本」，默认值由子类补齐**。

---

## 2.4 Converting Between Types Explicitly（p50-52）

> [!abstract] 本节主线
> **Kotlin 不会把较小类型自动提升为较大类型**（如 `Int` → `Long`）→ 必须显式调用 `toInt()` / `toLong()` 等转换函数。

### Java 的自动提升对照（p51）

#### Example 2-22：Java 中 int → long 自动提升

```java
int myInt = 3;
long myLong = myInt;      // Automatic promotion of int to long
```

#### Example 2-23：包装类型之间转换仍需手写

```java
Integer myInteger = 3;
// Long myWrappedLong = myInteger;        // Does not compile
Long myWrappedLong = myInteger.longValue();   // Extracts a long, then wraps it
myWrappedLong = Long.valueOf(myInteger);      // Unwraps int, promotes to long, then wraps it
```

| 行 | 说明（原文标注） |
|---|---|
| `// Long myWrappedLong = myInteger;` | **Does not compile** |
| `myInteger.longValue()` | 先取出 `long`，再装箱 |
| `Long.valueOf(myInteger)` | 先拆箱 int → 提升为 long → 再装箱 |

> [!note] 核心考点
> Java 1.5 引入 **autoboxing** 后「原生 → 包装」变得容易，但**包装 → 包装仍需自己拆箱**。
> Kotlin 里**原生类型不被直接支持**（[[JVM]][[字节码]]层面可能生成等价物，但你写代码时面对的是**类**）。

### Example 2-24：Kotlin 中必须显式转换

```kotlin
val intVar: Int = 3
// val longVar: Long = intVar        // Does not compile
val longVar: Long = intVar.toLong()  // Explicit type conversion
```

### 转换函数全集（p52，原文原样列举）

```kotlin
toByte: Byte
toChar: Char
toShort: Short
toInt(): Int
toLong(): Long
toFloat(): Float
toDouble(): Double
```

> [!note] 写法差异照录
> 原文前三个（`toByte: Byte`、`toChar: Char`、`toShort: Short`）**没有写括号**，后四个写了 `()`。实际使用时它们都是函数/属性式调用（`x.toByte()`）；此处**保留原文形态不做「优化」**。

> [!warning] 易错点（原文强调）
> 由于 `intVar` / `longVar` 在 Kotlin 里是**类的实例**，不能自动把 `Int` 实例赋给 `Long` 变量 —— 但**有 Java 背景的人特别容易忘记这条**。

> [!note] 例外：运算符重载让一部分转换透明
> ```kotlin
> val longSum = 3L + intVar
> ```
> **`+` 运算符会自动把 `intVar` 转成 `long`** 再与 `3L` 相加，这种情况**不需要显式转换**。

---

## 2.5 Printing to Different Bases（p52-55）

> [!abstract] 本节主线
> 想按非十进制打印数字 → 用 [[扩展函数]] **`toString(radix: Int)`**。

> [!note] 原文 NOTE（定位）
> 本节针对的是**不常出现的特殊场景**，但挺有趣，处理非十进制进制时可能有用。

### Java 的做法 vs Kotlin 的做法

| 语言 | 写法 |
|---|---|
| Java | `Integer.toBinaryString(...)` 或静态方法 `Integer.toString(int, int)`（第 1 参为值，第 2 参为进制） |
| Kotlin | **把该静态方法变成了 `Byte` / `Short` / `Int` / `Long` 上的扩展函数** `toString(radix: Int)` |

### Example 2-25：把 42 打成二进制

```kotlin
42.toString(2) == "101010"
```

> [!note] 位权解释（原文）
> 二进制从右往左的位权依次是 1、2、4、8、16……
> **42 = 2 + 8 + 32**，所以对应位为 1，其余为 0 → `101010`。

### 实现细节（p53-54）

```kotlin
public actual inline fun Int.toString(radix: Int): String =
    java.lang.Integer.toString(this, checkRadix(radix))
```

| 元素 | 说明 |
|---|---|
| `java.lang.Integer.toString(this, radix)` | `Int` 上的扩展函数**委托给 Java 的对应静态方法** |
| `checkRadix(radix)` | 校验进制是否落在 `Character.MIN_RADIX` 与 `Character.MAX_RADIX` 之间，**否则抛 `IllegalArgumentException`** |
| 合法范围 | **最小 2，最大 36** |
| `actual` 关键字 | **表示多平台项目中的平台特定实现**（原文 NOTE） |

> [!warning] 原文笔误（照录并标注）
> 原文写 "The valid min and max values are **to** 2 and 36, respectively." —— 多了一个 `to`，语义应为「最小 2、最大 36」。

### Example 2-26：42 在所有合法进制下的输出

```kotlin
(Character.MIN_RADIX..Character.MAX_RADIX).forEach { radix ->
    println("$radix: ${42.toString(radix)}")
}
```

| Radix | Value |
|---|---|
| 2 | 101010 |
| 3 | 1120 |
| 4 | 222 |
| 5 | 132 |
| 6 | 110 |
| 7 | 60 |
| 8 | 52 |
| 9 | 46 |
| 10 | 42 |
| … | …（**原文此处用 `...` 省略了 11–31**） |
| 32 | 1a |
| 33 | 19 |
| 34 | 18 |
| 35 | 17 |
| 36 | 16 |

> [!info] 补充（11–31 进制的值原文未列出）
> 原文 Example 2-26 的输出以 `...` 省略了 radix 11–31，语料中**缺失这部分数值**，此处不做推补。
> 复习时可按 `42` 除以进制反复取余自行验算。

> [!tip] 原文花絮
> 42 是《银河系漫游指南》中「生命、宇宙以及一切的终极答案」；本节笑话："There are 10 kinds of people / Those who know binary, and those who don't."

### Example 2-27：用多行字符串 + 字符串模板把笑话升级

```kotlin
val joke = """
    Actually, there are ${3.toString(3)} kinds of people
    Those who know binary, those who don't,
    And those who didn't realize this is actually a ternary joke
""".trimIndent()
println(joke)
```

输出：

```
Actually, there are 10 kinds of people
Those who know binary, those who don't,
And those who didn't realize this is actually a ternary joke
```

> [!note] 技巧点
> `3.toString(3)` == `"10"`（三进制下的 3）；配合 **raw string（`"""`）+ `trimIndent()`** 与 `${}` 模板。

---

## 2.6 Raising a Number to a Power（p55-58）

> [!abstract] 本节主线
> Kotlin 没有幂运算符；stdlib 只给 `Float` / `Double` 提供了 `pow`，**`Int` / `Long` 没有** → 定义[[中缀函数]]（用反引号把 `**` 包起来）委托给 `pow`。

### 现状梳理

| 语言 / 类型 | 幂运算支持 |
|---|---|
| Java | `java.lang.Math.pow(double a, double b)`（靠自动提升 int→double，**只需这一个函数**） |
| Kotlin `Double` | `fun Double.pow(x: Double): Double` |
| Kotlin `Float` | `fun Float.pow(x: Float): Float` |
| Kotlin `Int` / `Long` | **没有 `pow`** |

### Example 2-28：手动绕道（转 Double → pow → 转回 Int）

```kotlin
@Test
fun `raise an Int to a power`() {
    assertThat(256, equalTo(2.toDouble().pow(8).toInt()))
}
```

> [!tip] 原文 TIP
> **如果只是求 2 的幂，用 `shl` / `shr` 更合适**（见 Recipe 2.7）。

### 第一步：给 Int / Long 补 `pow`（p57）

```kotlin
fun Int.pow(x: Int) = toDouble().pow(x).toInt()
fun Long.pow(x: Int) = toDouble().pow(x).toLong()
```

### Example 2-29：用反引号伪造一个中缀运算符 `**`

```kotlin
import kotlin.math.pow

infix fun Int.`**`(x: Int) = toDouble().pow(x).toInt()
infix fun Long.`**`(x: Int) = toDouble().pow(x).toLong()
infix fun Float.`**`(x: Int) = pow(x)
infix fun Double.`**`(x: Int) = pow(x)

// Pattern similar to existing functions on Float and Double
fun Int.pow(x: Int) = `**`(x)
fun Long.pow(x: Int) = `**`(x)
```

| 写法 | 说明 |
|---|---|
| `` infix fun Int.`**`(x: Int) `` | 用**反引号**把非运算符符号变成合法函数名，配合 `infix` 得到「合成运算符」 |
| `Float.`**` / `Double.`**` | 直接委托给已有的 `pow(x)` |
| `Int.pow` / `Long.pow` | **不加 `infix`**，以保持与 stdlib 中 `Float.pow` / `Double.pow` 的模式一致 |

> [!note] 核心考点
> **只有预定义的运算符符号才能被真正重载**，但**用反引号包起来可以「伪造」一个**（原文："you can fake one by enclosing it in backticks"）。

### Example 2-30：使用 `**`

```kotlin
@Test
fun `raise to power`() {
    assertAll(
        { assertThat(1, equalTo(2 `**` 0)) },
        { assertThat(2, equalTo(2 `**` 1)) },
        { assertThat(4, equalTo(2 `**` 2)) },
        { assertThat(8, equalTo(2 `**` 3)) },

        { assertThat(1L, equalTo(2L `**` 0)) },
        { assertThat(2L, equalTo(2L `**` 1)) },
        { assertThat(4L, equalTo(2L `**` 2)) },
        { assertThat(8L, equalTo(2L `**` 3)) },

        { assertThat(1F, equalTo(2F `**` 0)) },
        { assertThat(2F, equalTo(2F `**` 1)) },
        { assertThat(4F, equalTo(2F `**` 2)) },
        { assertThat(8F, equalTo(2F `**` 3)) },

        { assertThat(1.0, closeTo(2.0 `**` 0, 1e-6)) },
        { assertThat(2.0, closeTo(2.0 `**` 1, 1e-6)) },
        { assertThat(4.0, closeTo(2.0 `**` 2, 1e-6)) },
        { assertThat(8.0, closeTo(2.0 `**` 3, 1e-6)) },

        { assertThat(1, equalTo(2.pow(0))) },
        { assertThat(2, equalTo(2.pow(1))) },
        { assertThat(4, equalTo(2.pow(2))) },
        { assertThat(8, equalTo(2.pow(3))) },

        { assertThat(1L, equalTo(2L.pow(0))) },
        { assertThat(2L, equalTo(2L.pow(1))) },
        { assertThat(4L, equalTo(2L.pow(2))) },
        { assertThat(8L, equalTo(2L.pow(3))) }
    )
}
```

> [!warning] 原文乱码（如实标注）
> 语料第 58 页（p58）在 `8F `**` 3` 那一行出现 OCR 乱码：`{\n(\n,\nq\n(\n)) },`，
> 依上下文应为 `{ assertThat(8F, equalTo(2F `**` 3)) },`。**原文此处缺失，笔记按上下文补全并在此标注**。

> [!note] 测试写法考点
> - `Double` 的断言用 Hamcrest **`closeTo(value, 1e-6)`**，避免 double 直接比较相等；
> - 原文自评：**Float 那组测试「大概也该用 closeTo」，但目前照样通过**（`The set of tests with Float probably should do the same, but the tests currently pass as they are.`）；
> - 创意出处：Stack Overflow 上 **Olivia Zoe** 的回答（原文 NOTE 致谢）；
> - 嫌反引号烦，可以直接定义成普通函数名，如 **`exp`**。

---

## 2.7 Using Bitwise Shift Operators（p58-61）

> [!abstract] 本节主线
> **Kotlin 不用运算符符号做移位**，而是在 `Int` / `Long` 上定义了 [[中缀函数]]：**`shl`（有符号左移）、`shr`（有符号右移）、`ushr`（无符号右移）**。

| 函数 | 含义 |
|---|---|
| `shl` | Signed left shift |
| `shr` | Signed right shift |
| `ushr` | Unsigned right shift |

> [!note] 应用场景（原文列举）
> 访问控制列表（ACL）、通信协议、压缩与加密算法、计算机图形学。

### Example 2-31：移位 = 乘 / 除 2

```kotlin
@Test
fun `doubling and halving`() {
    assertAll("left shifts doubling from 1",    // 0000_0001
        { assertThat(  2, equalTo(1 shl 1)) },  // 0000_0010
        { assertThat(  4, equalTo(1 shl 2)) },  // 0000_0100
        { assertThat(  8, equalTo(1 shl 3)) },  // 0000_1000
        { assertThat( 16, equalTo(1 shl 4)) },  // 0001_0000
        { assertThat( 32, equalTo(1 shl 5)) },  // 0010_0000
        { assertThat( 64, equalTo(1 shl 6)) },  // 0100_0000
        { assertThat(128, equalTo(1 shl 7)) }   // 1000_0000
    )

    assertAll("right shifts halving from 235",   // 1110_1011
        { assertThat(117, equalTo(235 shr 1)) }, // 0111_0101
        { assertThat( 58, equalTo(235 shr 2)) }, // 0011_1010
        { assertThat( 29, equalTo(235 shr 3)) }, // 0001_1101
        { assertThat( 14, equalTo(235 shr 4)) }, // 0000_1110
        { assertThat(  7, equalTo(235 shr 5)) }, // 0000_0111
        { assertThat(  3, equalTo(235 shr 6)) }, // 0000_0011
        { assertThat(  1, equalTo(235 shr 7)) }  // 0000_0001
    )
}
```

| 方向 | 起点 | 序列 |
|---|---|---|
| `1 shl n`（n=1..7） | 1 | 2, 4, 8, 16, 32, 64, 128 |
| `235 shr n`（n=1..7） | 235 | 117, 58, 29, 14, 7, 3, 1 |

> [!warning] 原文乱码（如实标注）
> 语料第 60 页（p60）在 `235 shr 2` 之前出现 OCR 乱码：`{\n(\n,\nq\n(\n)) }, //\n_`，依上下文应为 `{ assertThat(58, equalTo(235 shr 2)) },` 之前的 **`{ assertThat(117, equalTo(235 shr 1)) },` 一行的残缺**。**原文此处缺失**，上表按 235 递减折半逻辑给出完整序列。

### Example 2-32：`shr` vs `ushr`（负数场景）

```kotlin
val n1 = 5
val n2 = -5
println(n1.toString(2))  //  0b0101
println(n2.toString(2))  // -0b0101

assertThat(n1  shr 1, equalTo(0b0010))      // 2
assertThat(n1 ushr 1, equalTo(0b0010))      // 2

assertThat(n2  shr 1, equalTo(-0b0011))     // -3
assertThat(n2 ushr 1, equalTo(0x7fff_fffd)) // 2_147_483_645
```

| 表达式 | 结果 | 机制 |
|---|---|---|
| `5 shr 1` | 2 | 正数：右移补 0 |
| `5 ushr 1` | 2 | 正数：`shr` 与 `ushr` **行为相同** |
| `-5 shr 1` | -3 | 负数：**从左侧补 1**，保持结果为负 |
| `-5 ushr 1` | `0x7fff_fffd` = **2 147 483 645** | 负数：**从左侧补 0**，不保留负号 → 得到 −3 在 32 位下的[[补码]]表示 |

> [!note] 核心结论（原文）
> `ushr` 用在**不想保留符号**的场合。对正数两者一致；对负数 `shr` 补 1（仍为负）、`ushr` 补 0（变成大正数）。

### Example 2-33：用 `ushr` 安全求两个大整数的中点（本节最实用的一条）

```kotlin
val high = (0.99 * Int.MAX_VALUE).toInt()
val low  = (0.75 * Int.MAX_VALUE).toInt()
val mid1 = (high + low) / 2
val mid2 = (high + low) ushr 1

assertTrue(mid1 !in low..high)   // Sum is greater than max Int, so result is negative
assertTrue(mid2  in low..high)   // Unsigned shift ensures result inside desired range
```

| 写法 | 结果 | 原因 |
|---|---|---|
| `(high + low) / 2` | **溢出为负**，`mid1 !in low..high` | 两数都很大，相加**超过 `Int.MAX_VALUE`** |
| `(high + low) ushr 1` | 落在 `[low, high]` 内 | 无符号右移做除以 2，**结果被限定在期望区间** |

> [!warning] 易错点（面试常考）
> **二分查找 / 排序里求均值务必用 `ushr 1` 而不是 `/ 2`**，否则大索引相加溢出会算出负数下标。

---

## 2.8 Using Bitwise Boolean Operators（p61-64）

> [!abstract] 本节主线
> 位掩码运算用 `and` / `or` / `xor` / `inv`（**注意不是 `not`**）；典型应用是 **RGBA 颜色的打包与拆解**。

### Example 2-34：`inv()` 为什么是 −5 而不是 251

```kotlin
// 4 == 0b0000_0100 (in binary)
// Bitwise complement (flipping all the bits) is given by:
//      0b1111_1011 == 251 (in decimal)
assertEquals(-5, 4.inv())
```

推导（原文给出的公式）：

$$\text{two's complement of } n = -(\sim n + 1)$$

```
0b1111_1011 -> -(0b0000_0100 + 1) -> -0b0000_0101 -> -5
```

> [!note] 核心考点
> `~n`（`inv`）是按位取反（one's complement）；**补码 = −(~n + 1)**。
> 所以：**251 的补码就是 −5**。
> 顺带两个字面量规则（原文 NOTE / TIP）：**`0b` 前缀表示二进制字面量**；**数值字面量中可加 `_` 提高可读性，编译器忽略它们**。

### Example 2-35：`and` / `or` / `xor`

```kotlin
@Test
fun `and, or, xor`() {
    val n1 = 0b0000_1100       // decimal 12
    val n2 = 0b0001_1001       // decimal 25

    val n1_and_n2 = n1 and n2
    val n1_or_n2  = n1 or n2
    val n1_xor_n2 = n1 xor n2

    assertThat(n1_and_n2, equalTo(0b0000_1000)) //  8
    assertThat(n1_or_n2,  equalTo(0b0001_1101)) // 29
    assertThat(n1_xor_n2, equalTo(0b0001_0101)) // 21
}
```

| 运算 | 二进制 | 十进制 |
|---|---|---|
| `12 and 25` | `0b0000_1000` | 8 |
| `12 or 25` | `0b0001_1101` | 29 |
| `12 xor 25` | `0b0001_0101` | 21 |

> [!warning] 与逻辑运算符的关键差异
> `and` / `or` / `xor` 与 `&&` / `||` 的唯一区别是：**它们不会短路（do not short-circuit）**。

### RGBA 实战：拆解与打包（p62-64）

> [!info] 建议复习原书图表：第 63 页 - 图 2-1（32 位整数中每字节存放一种颜色）
> 核心结论：`java.awt.Color.getRGB()` 返回的 int 中，**位 24–31 是 alpha、16–23 是 red、8–15 是 green、0–7 是 blue**（默认 sRGB ColorModel）；据此可用「移位 + `and 0xff` 掩码」逐字节抽取。

#### Example 2-36：整数 → RGBA

```kotlin
fun intsFromColor(color: Color): List<Int> {
    val rgb   = color.rgb             // Invokes Java's getRGB method
    val alpha = rgb shr 24 and 0xff   // Shifts right and applies mask to return the proper Int
    val red   = rgb shr 16 and 0xff
    val green = rgb shr  8 and 0xff
    val blue  = rgb and        0xff
    return listOf(alpha, red, green, blue)
}
```

| 通道 | 表达式 | 位区间 |
|---|---|---|
| alpha | `rgb shr 24 and 0xff` | 24–31 |
| red | `rgb shr 16 and 0xff` | 16–23 |
| green | `rgb shr 8 and 0xff` | 8–15 |
| blue | `rgb and 0xff` | 0–7 |

> [!note] 注意优先级
> 表达式写作 `rgb shr 24 and 0xff` —— **`shr` 与 `and` 都是中缀函数，按从左到右顺序求值**，等价于 `(rgb shr 24) and 0xff`。

#### Example 2-37：用[[解构声明]]写测试

```kotlin
@Test
fun `colors as ints`() {
    val color = Color.MAGENTA
    val (a, r, g, b) = intsFromColor(color)

    assertThat(color.alpha, equalTo(a))
    assertThat(color.red,   equalTo(r))
    assertThat(color.green, equalTo(g))
    assertThat(color.blue,  equalTo(b))
}
```

> [!tip] 设计取舍（原文）
> 返回 `List<Int>` 的好处是**测试里可以直接解构** `val (a, r, g, b) = ...`。

#### Example 2-38 / 2-39：RGBA → 整数（反向打包）

```kotlin
fun colorFromInts(alpha: Int, red: Int, green: Int, blue: Int) =
    (alpha and 0xff shl 24) or
    (red   and 0xff shl 16) or
    (green and 0xff shl 8) or
    (blue  and 0xff)
```

```kotlin
@Test
fun `ints as colors`() {
    val color = Color.MAGENTA
    val intColor = colorFromInts(color.alpha,
        color.red, color.green, color.blue)
    val color1 = Color(intColor, true)     // Second constructor arg indicates alpha value is present
    assertThat(color1, equalTo(color))
}
```

| 要点 | 说明 |
|---|---|
| 方向 | 这次是**左移**（`shl`）而非右移 |
| 掩码 | 每步都先 `and 0xff` 只保留一个字节，再左移到对应位置，最后 `or` 拼起来 |
| `Color(intColor, true)` | 第二个构造参数 **`true` 表示含 alpha 值** |

> [!note] 原文收尾玩笑（照录）
> “An xor-cist eliminates one daemon or the other, but not both.”（驱魔人 xor：只能消灭其中一个 daemon，不能两个都消灭。）

---

## 2.9 Creating Pair Instances with to（p64-67）

> [!abstract] 本节主线
> 创建 `Pair`（常用于 map 的条目）→ **不要直接 `new Pair`，用中缀函数 `to`**。

### 三个签名（原文给出）

```kotlin
fun <K, V> mapOf(vararg pairs: Pair<K, V>): Map<K, V>

data class Pair<out A, out B> : Serializable

public infix fun <A, B> A.to(that: B): Pair<A, B> = Pair(this, that)
```

| 声明 | 说明 |
|---|---|
| `mapOf(vararg pairs: Pair<K, V>)` | 由若干 `Pair` 构造 `Map` |
| `data class Pair<out A, out B> : Serializable` | `Pair` 是 [[data class]]，两个属性为 **`first`（A）与 `second`（B）**，且**两个类型参数都是 `out`（协变）** |
| `infix fun <A, B> A.to(that: B): Pair<A, B>` | `to` 是**加在任意泛型类型 A 上的[[扩展函数]]**，实现就是 `Pair(this, that)` |

> [!note] 核心考点
> `to` 的存在只有一个目的：**让 map 字面量写起来噪音更少**（"It is simply a way to create map literals with less noise."）。

### Example 2-40：用 `to` 造 map

```kotlin
@Test
fun `create map using infix to function`() {
    val map = mapOf("a" to 1, "b" to 2, "c" to 2)
    assertAll(
        { assertThat(map, hasKey("a")) },
        { assertThat(map, hasKey("b")) },
        { assertThat(map, hasKey("c")) },
        { assertThat(map, hasValue(1)) },
        { assertThat(map, hasValue(2)) })
}
```

### 构造器 vs `to`（两者等价）

```kotlin
@Test
fun `create a Pair from constructor vs to function`() {
    val p1 = Pair("a", 1)     // Creates Pair from constructor
    val p2 = "a" to 1         // Creates Pair using to
    assertAll(
        { assertThat(p1.first, `is`("a")) },
        { assertThat(p1.second, `is`(1)) },
        { assertThat(p2.first, `is`("a")) },
        { assertThat(p2.second, `is`(1)) },
        { assertThat(p1, `is`(equalTo(p2)))}
    )
}
```

> [!note] 结论
> `Pair("a", 1)` 与 `"a" to 1` **完全相等** —— 因为 `Pair` 是 `data class`，自动生成的 `equals` 生效。

### Example 2-41：解构 `Pair`

```kotlin
@Test
fun `destructuring a Pair`() {
    val pair = "a" to 1
    val (x,y) = pair

    assertThat(x, `is`("a"))
    assertThat(y, `is`(1))
}
```

> [!note] 原文 NOTE
> stdlib 里还有 **`Triple`** 表示三元组，但**没有方便的扩展函数来创建它**，只能**直接用三参构造器**。

> [!info] 脚注 1（p67）
> 第 43 页那个「Elvis 需要想象力」的玩笑脚注：原文补一句 **"Or, rather, Groovy was designed that way. The Elvis operator is borrowed from Groovy."** —— **Elvis 运算符借自 Groovy**。

---

## 全章速查表

| 主题 | 写法 | 页码 |
|---|---|---|
| 非空 / 可空 | `var s: String` / `var t: String?` | p40 |
| `val` 上 null 检查 | `if (p.middle != null) p.middle.length`（smart cast 成功） | p41 |
| `var` 上 null 检查 | smart cast 失败，只能 `p.middle!!.length` | p42 |
| 安全调用 | `p.middle?.length` → `Int?` | p42 |
| Elvis | `p.middle?.length ?: 0` | p42 |
| 安全转换 | `val p1 = p as? Person` → `Person?` | p43 |
| JSR-305 | `-Xjsr305=strict`（Gradle / Maven 三套写法） | p44-45 |
| `@Nonnull(when=...)` | `ALWAYS`→非空；`MAYBE`/`NEVER`→可空；`UNKNOWN`→平台类型 | p45 |
| Java 重载生成 | `@JvmOverloads` → `addProduct$default(name, price, null, 4, null)` | p46-48 |
| `@JvmOverloads` 构造 | `data class Product @JvmOverloads constructor(...)` → 3 个构造器 | p48 |
| 显式转换 | `intVar.toLong()`；`toByte/toChar/toShort/toInt/toLong/toFloat/toDouble` | p51-52 |
| 运算符里的隐式转换 | `val longSum = 3L + intVar`（无需显式转换） | p52 |
| 按进制打印 | `42.toString(2) == "101010"`，radix ∈ [2, 36] | p53 |
| 幂运算 | `infix fun Int.\`**\`(x: Int) = toDouble().pow(x).toInt()` | p57 |
| 移位 | `shl` / `shr` / `ushr`（`Int`、`Long` 上的中缀函数） | p59 |
| 求中点（防溢出） | `(high + low) ushr 1` | p60 |
| 位运算 | `and` / `or` / `xor` / `inv`，**不短路** | p62 |
| 补码公式 | `-(~n + 1)`，故 `4.inv() == -5` | p62 |
| 拆 RGBA | `rgb shr 24 and 0xff` / `16` / `8` / `rgb and 0xff` | p63 |
| 打包 RGBA | `(alpha and 0xff shl 24) or (red and 0xff shl 16) or ...` | p64 |
| 造 Pair | `public infix fun <A, B> A.to(that: B): Pair<A, B> = Pair(this, that)` | p65 |
| 解构 | `val (x, y) = "a" to 1` | p66 |

> [!question] 分节自测（配方级）
> 1. 2.1：`val` 与 `var` 对 smart cast 的影响？`!!` 为什么是坏味道？`?.` 单独用有什么问题？
> 2. 2.2：`-Xjsr305=strict` 在三套构建工具里分别怎么配？`When.UNKNOWN` 对应什么类型？
> 3. 2.3：反编译后 `addProduct$default` 的掩码 `4` 与 `6` 分别代表什么？`@JvmOverloads` 构造器的 `super` 调用行为？
> 4. 2.4：为什么 `val longVar: Long = intVar` 不能编译？什么情况下可以不写显式转换？
> 5. 2.5：`42.toString(2)` 的结果？合法 radix 范围？`actual` 关键字的含义？
> 6. 2.6：为什么 `Int` 没有 `pow`？如何用反引号伪造运算符？`Double` 断言为什么用 `closeTo`？
> 7. 2.7：`shr` 与 `ushr` 对负数的差别？`-5 ushr 1` 的值是多少？为什么？求中点为什么用 `ushr`？
> 8. 2.8：`4.inv()` 为什么是 −5？位运算与逻辑运算的唯一区别？RGBA 各通道的位区间？
> 9. 2.9：`to` 的实现？`Pair` 的两个属性名与型变？`Triple` 怎么创建？

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 本章 9 个配方的编号与主题能否按顺序复述？
> 2. 可空类型的四种处理手段（`?.` / `?:` / `!!` / `as?`）各自的结果类型与风险？
> 3. 为什么 `var` 变量上的 null 检查无法触发 smart cast？
> 4. Elvis 右侧可以是 `return` / `throw` 吗？这个运算符借自哪门语言？
> 5. JSR-305 规范当前状态如何？Kotlin 为什么还支持它？
> 6. `@Nonnull` 的 `when` 四种取值分别对应 Kotlin 的什么类型判定？
> 7. Groovy DSL 配置 `-Xjsr305=strict` 时，为什么需要写 `compileKotlin` 和 `compileTestKotlin` 两份？Kotlin DSL 如何简化？
> 8. 不加 `@JvmOverloads` 时 Java 调用 Kotlin 默认参数函数会遇到什么？加了之后字节码层面多了什么方法？
> 9. `@JvmOverloads` 加在 `data class` 构造器上时，为什么必须显式写 `constructor`？
> 10. 继承 + `@JvmOverloads` 的构造器陷阱是什么（对比 Java 的 `super` 调用习惯）？
> 11. Kotlin 为什么不自动做数值提升？给出 `Int` → `Long` 的正确写法。
> 12. 哪 7 个转换函数？`3L + intVar` 为何不需要显式转换？
> 13. `Int.toString(radix)` 的实现委托给谁？radix 非法会抛什么异常？合法范围？
> 14. `42` 在二进制、八进制、十六进制、36 进制下分别是多少？
> 15. 如何为 `Int` / `Long` / `Float` / `Double` 各写一个 `**` 中缀函数？为什么有些加了 `infix` 有些没加？
> 16. `2 shl 3`、`235 shr 3` 分别是多少？移位与乘除 2 的关系？
> 17. `-5 shr 1` 与 `-5 ushr 1` 各是多少？为什么？
> 18. 两个接近 `Int.MAX_VALUE` 的数求中点，正确写法是什么？错误写法会导致什么？
> 19. 补码公式是什么？`4.inv()` 的值与其推导过程？
> 20. `12 and 25` / `12 or 25` / `12 xor 25` 分别是多少？位运算与逻辑运算在**短路**上的差别？
> 21. 从 `Color.getRGB()` 的 int 中抽取 alpha/red/green/blue 的四个表达式？反向打包怎么写？
> 22. `Color(intColor, true)` 的第二个参数是什么意思？
> 23. `to` 函数的完整签名是什么？`Pair` 的声明是什么（含型变与继承）？
> 24. `Pair("a", 1)` 与 `"a" to 1` 相等吗？为什么？
> 25. 本章两处 OCR 乱码出现在哪两页？对应丢失的是什么内容？

## 相关笔记

- [[Kotlin]]
- [[可空类型]]
- [[智能转换]]
- [[Elvis 运算符]]
- [[平台类型]]
- [[JSR-305]]
- [[JvmOverloads]]
- [[扩展函数]]
- [[中缀函数]]
- [[运算符重载]]
- [[data class]]
- [[解构声明]]
- [[Pair]]
- [[补码]]
- [[Gradle]]
- [[Maven]]
- [[JVM]]
- [[第1章 安装与运行 Kotlin]]
- [[第8章 高效集合处理(Item 49-52)]]
