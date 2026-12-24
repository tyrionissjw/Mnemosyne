---
title: "A Guide to JUnit 5（含扩展、动态测试、Mockito 集成）"
source: "9fde84d511d42545.txt"
author: ""
tags:
  - Java/测试
  - Java/JUnit 5
  - Mockito
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 4415
---

# A Guide to JUnit 5（含扩展、动态测试、Mockito 集成）

> [!abstract] 全篇主线
> 本合集包含 **7 篇** **JUnit 5** 文档：
>
> | # | 成员文档 | 内容 |
> |---|---|---|
> | 一 | **The Basics of JUnit 5 – A Preview** | 依赖与写法差异、新特性：断言（lambda / `assertAll`）、假设（Assumptions）、打标签 |
> | 二 | **A Guide to JUnit 5** | 架构（Platform / Jupiter）、基础注解、异常测试、测试套件、动态测试 |
> | 三 | **A Guide to @RepeatedTest in Junit 5** | 重复执行、生命周期、定制测试名、`RepetitionInfo` |
> | 四 | **Guide to Dynamic Tests in Junit 5** | `DynamicTest` / `@TestFactory` 的规则与坑 |
> | 五 | **A Guide to JUnit 5 Extensions** | 扩展模型、五个扩展点、注册方式（含 SPI 自动注册） |
> | 六 | **JUnit5 @RunWith** | 从 JUnit4 的 `@RunWith` 迁移到 `@ExtendWith` |
> | 七 | **Mockito and JUnit 5 – Using ExtendWith** | 用 `mockito-junit-jupiter` 集成 **Mockito** |
>
> 一句话定位：**JUnit 5 需要 Java 8 支持**，是一次彻底的架构重构：**Platform（运行平台）+ Jupiter（新编程模型）+ Vintage（兼容老版本）**。

> [!warning] 语料说明
> 七篇均为纯文本大纲，**所有代码块（Maven 坐标、测试代码）在抽取中丢失**（保留了少量关键常量，如 `–Djunit.jupiter.extensions.autodetection.enabled=true`、`/META-INF/services/org.junit.jupiter.api.extension.Extension` 及示例扩展名 `com.baeldung.extensions.LoggingExtension`）。
> 凡为便于复习补出的坐标 / 代码 / API，统一置于 `> [!note] 补充` 块中。

> [!warning] 原文编号异常（全部原样保留，不重排）
> - 第一篇：仅有 `2`、`3.1`、`3.2`、`3.6` —— **缺第 1 节，且缺 3.3/3.4/3.5**（3.2 之后直接到 3.6）。
> - 第二篇：有 `1,2,3(3.1/3.2),4(4.1-4.3),6,7,8` —— **缺第 5 节**（4 之后直接到 6）。
> - 第三篇：**缺第 1 节**（从 `2.` 开始）。
> - 第四篇：**缺第 1 节**（从 `2.` 开始）。
> - 第六篇：有 `1,2,4` —— **缺第 3 节**。

> [!tip] 复习建议
> 三件事必背：**① JUnit 5 三段式架构（Platform / Jupiter / Vintage）与 `TestEngine` SPI；② 五个扩展点的名字与用途；③ `@TestFactory` 动态测试的四条硬规则 + `@BeforeEach/@AfterEach` 不生效这个坑**。

## 目录概览

| 编号 | 小节 | 所属 |
|---|---|---|
| 2、3.1/3.2/3.6 | Dependencies / Assertions / Assumptions / Tagging | 篇一 |
| 1-4(4.1-4.3)、6、7、8 | 概述 / 依赖 / 架构 / 基础注解 / 异常测试 / 套件 / 动态测试 | 篇二 |
| 2-6 | `@RepeatedTest` 及其生命周期、命名、`RepetitionInfo` | 篇三 |
| 2、3 | 什么是 `DynamicTest` / 创建动态测试 | 篇四 |
| 1-5(4.1-4.5、5.1) | 扩展模型 / 五个扩展点 / 自动注册 | 篇五 |
| 1、2、4 | `@RunWith` → `@ExtendWith` 迁移 | 篇六 |
| 1-4(2.1-2.3) | Mockito 依赖 / 扩展 / 测试类写法 | 篇七 |

---

## 第一篇 The Basics of JUnit 5 – A Preview

> [!tip] 本篇定位
> 预览 JUnit 5 相对 JUnit 4 的**写法差异**与**新断言/假设能力**。
> 本篇编号不完整：**缺第 1 节**，3.x 中缺 3.3/3.4/3.5。

### 2. Dependencies and Setup

原文要点：

1. **Junit5 需要 Java 8 支持**。
2. **创建测试类时，使用 `import org.junit.jupiter.api.Test` 而不是 `org.junit.Test`**；**另外，test 方法也没必要是 `public` 的**。

> [!note] 核心考点：JUnit 4 → 5 的三个直接差异
> | 差异点 | JUnit 4 | **JUnit 5** |
> |---|---|---|
> | **Java 版本** | Java 5+ | **需要 Java 8** |
> | **`@Test` 的包** | **`org.junit.Test`** | **`org.junit.jupiter.api.Test`** |
> | **测试方法的可见性** | 必须 `public` | **不必 public**（包级私有即可） |
>
> ```java
> import org.junit.jupiter.api.Test;          // ← 注意 jupiter 包
>
> class MyTest {                              // 类也不必 public
>     @Test
>     void shouldWork() { ... }               // 方法也不必 public
> }
> ```
> **为什么可以不用 public？** JUnit 5 借 Java 8 的函数式/反射改进，不再依赖 JUnit 4 的"必须有公共无参构造 + 公共方法"约束，测试类与方法的可见性要求被放宽（这是官方推荐写法）。

> [!warning] 易错点（最高频）
> **import 错包是 JUnit 5 初学者的头号问题**：写成 `org.junit.Test` → 测试类被 JUnit 4 引擎/Vintage 处理，`jupiter` 的新注解（`@BeforeEach` 等）全部不生效，结果是**测试根本不运行且无报错**。

### 3. What's New

#### 3.1 Assertions

原文要点：

1. **使用 `org.junit.jupiter.api.Assertions`**；**在该 Assertion 下，可使用 lambda**；**使用 lambda 的好处是可以延迟评估（lazy evaluation）**。
2. **也可用 `assertAll()`**，**它可以将报告组中具有多个失败断言的任何失败断言（一并报告）**（原文表述略含糊，含义见下）。

> [!note] 核心考点一：断言消息支持 lambda → **延迟求值**
> ```java
> assertEquals(4, calculator.add(2, 2),
>         () -> "期望 4，实际是 " + expensiveToString(result));    // ← Supplier<String>
> ```
> | 写法 | 消息何时被计算 |
> |---|---|
> | `assertEquals(4, v, buildMsg())` | **总会**先算 `buildMsg()`（即使断言通过） |
> | **`assertEquals(4, v, () -> buildMsg())`** | **只有失败时**才调用 → **延迟评估** |
>
> ⇒ 当拼装错误消息很昂贵（序列化大对象、遍历集合）时，用 lambda 能显著降低测试开销。

> [!note] 核心考点二：`assertAll()` = 分组 + 全部报告
> ```java
> assertAll("person",
>         () -> assertEquals("John", person.getFirstName()),
>         () -> assertEquals("Doe",  person.getLastName()));
> ```
> | 对比 | 行为 |
> |---|---|
> | 连续写多个 `assertEquals` | **第一个失败就中断**，后面的不执行、不知道结果 |
> | **`assertAll(...)`** | 执行**全部**断言，**一次性汇总报告所有失败**（"grouped"） |
>
> 这正是原文所说"把多个失败断言一起报告出来"。它对"表单/对象多字段校验"尤其有用——一次运行看到所有字段的对错。

#### 3.2 Assumptions

原文要点：

1. **它仅在满足某些条件时用于运行测试**；**这通常用于测试正常运行所需的外部条件，但与正在测试的内容没有直接关系**。
2. **可以使用 `assumeTrue()`、`assumeFalse()` 和 `assumingThat()`**。
3. **假设 assumption 失败，则会抛出 `TestAbortedException`，test 会略过（skipped）**。

> [!note] 核心考点：Assumptions vs Assertions（必背）
> | 维度 | **Assertion（断言）** | **Assumption（假设）** |
> |---|---|---|
> | 语义 | 我**要验证**的东西 | 运行测试的**前提条件** |
> | 失败结果 | **测试失败（failed）** | **测试被跳过（skipped / aborted）** |
> | 抛出 | `AssertionFailedError` | **`TestAbortedException`** |
> | 例子 | `assertEquals(4, add(2,2))` | `assumeTrue(isWindows())` |
>
> ```java
> @Test
> void testOnWindowsOnly() {
>     assumeTrue(System.getProperty("os.name").contains("Windows"));   // 非 Windows → 跳过
>     // ...真正只在 Windows 上做的验证
> }
> ```
> | API | 用途 |
> |---|---|
> | **`assumeTrue(condition)`** | 条件为 true 才继续 |
> | **`assumeFalse(condition)`** | 条件为 false 才继续 |
> | **`assumingThat(condition, executable)`** | **只在该条件下执行**给定代码块，**其余部分照常运行** |
>
> **`assumingThat` 的独特之处**：它**不会中断**测试，只是"有条件地执行某段"。区别很大。

> [!warning] 易错点
> 把"环境前提"写成 assertion，会导致**环境不满足时测试红成一片**，掩盖真实问题；正确做法是 assumption（结果是 skip，明确表示"这里没跑"）。

#### 3.6 Tagging（本篇缺 3.3/3.4/3.5）

- **用于 test case 的分组**（代码块丢失）。

> [!note] 补充
> ```java
> @Tag("integration")                 // 类级或方法级
> @Test void slowTest() { ... }
> ```
> ```xml
> <!-- surefire 按 tag 过滤 -->
> <configuration>
>     <groups>integration</groups>
>     <excludedGroups>slow</excludedGroups>
> </configuration>
> ```
> **与 `@Disabled` 的区别**：`@Tag` 是**分类标签**，配合运行时过滤（CI 里只跑 smoke/exclude integration）；`@Disabled` 是**无条件跳过**。

---

## 第二篇 A Guide to JUnit 5

### 1. 概述

- **Junit5 可使用 Java 8 的功能**。

> [!note] 核心结论
> JUnit 5 的设计目标是**充分利用 Java 8**（lambda、Stream、默认方法），这解释了前一篇里"断言消息支持 lambda"、"`@TestFactory` 返回 Stream"等一系列新 API 形态。

### 2. Maven Dependencies

> [!warning] 原文此处缺失
> 只有标题，**坐标丢失**（明确要求：**需要 Java 8 支持**）。

> [!note] 补充：坐标（复习用）
> ```xml
> <dependency>
>     <groupId>org.junit.jupiter</groupId>
>     <artifactId>junit-jupiter</artifactId>     <!-- 聚合包：api + params + engine -->
>     <version>5.10.2</version>
>     <scope>test</scope>
> </dependency>
> ```
> 需配合 **Maven Surefire ≥ 2.22**（原生支持 JUnit Platform，见篇七 2.2）。

### 3. Architecture

#### 3.1 JUnit Platform

原文要点：

1. **这个 platform 用于在 JVM 上启动 test framework**。
2. **它定义了一个稳定的接口在 JUnit 和它的 client 之间**（client = IDE、构建工具等）。
3. **它也定义了一个 `TestEngine` API，用于开发一个运行在 JUnit Platform 上的新的 test framework**。
4. **这样，您就可以通过实现定制的测试引擎，直接将第三方测试库以插件形式安装到 JUnit 中**。

> [!note] 核心考点：Platform 的三层含义（必背）
> | 层次 | 说明 |
> |---|---|
> | **启动器（Launcher）** | 在 JVM 上**启动测试框架**的统一入口 |
> | **稳定接口** | 位于 **JUnit 与其 client（IDE、Maven/Gradle）之间** —— 使工具不必为每个框架写适配 |
> | **`TestEngine` SPI** | 第三方实现自己的引擎，即可以**插件形式安装到 JUnit** |
>
> ⇒ 一句话：**JUnit 5 = 一个"测试平台"+ 若干"可插拔引擎"**。JUnit 4 时代"只有一种运行器（Runner）"的限制被打破；这也解释了为什么 JUnit 5 能同时跑 Jupiter 测试和 Vintage（JUnit 4）测试。

> [!note] 补充：这与 **SPI** 的关系
> 第三方测试库通过 **SPI（Service Provider Interface）**提供 `TestEngine` 实现——和 `java.sql.Driver`、`javax.enterprise.inject.spi.Extension` 是同一套路。

#### 3.2 JUnit Jupiter

- **Junit5 中新的注解**（代码块丢失）。

> [!note] 核心结论
> **Jupiter = JUnit 5 的新编程模型**：包名 **`org.junit.jupiter.*`**。
> 它包含两件事：① **新的注解**（`@Test`、`@BeforeEach`、`@ParameterizedTest` 等）；② **新的 API**（`Assertions`、`Assumptions`、`DynamicTest`、`Extension`）。
> 与之并列的是 **Vintage**（用于跑 JUnit 4 测试），二者都是跑在 Platform 上的 engine。

### 4. Basic Annotations

#### 4.1 @BeforeAll and @BeforeEach

- **`@BeforeAll` 注解的方法必须是 `static` 的**。

> [!note] 核心考点（必背可见性/静态规则）
> | 注解 | 执行时机 | 是否必须 static |
> |---|---|---|
> | **`@BeforeAll`** | **整个测试类**开始之前（一次） | **必须是 `static`**（默认生命周期 PER_METHOD：每个测试方法一个实例，所以要 static 才能"先于实例"执行） |
> | **`@BeforeEach`** | **每个测试方法**之前 | 否（实例方法） |
>
> **例外**：若类上加了 `@TestInstance(Lifecycle.PER_CLASS)`（每类一个实例），`@BeforeAll` **可以不是 static**。

#### 4.2 @DisplayName and @Disabled

> [!warning] 原文此处缺失
> 无正文。

> [!note] 补充
> | 注解 | 作用 |
> |---|---|
> | **`@DisplayName("...")`** | 给测试类/方法一个**可读名称**（支持中文甚至 emoji），显示在测试报告里 |
> | **`@Disabled("原因")`** | **跳过**该测试（建议写明原因） |
>
> ```java
> @DisplayName("计算器加法")
> @Test void addition() { ... }
>
> @Disabled("等待 BUG-123 修复")
> @Test void broken() { ... }
> ```

#### 4.3 @AfterEach and @AfterAll

- **`@AfterAll` 注解的方法必须是 `static`**。

> [!note] 核心结论（与 4.1 对称）
> | 注解 | 时机 | static |
> |---|---|---|
> | `@AfterEach` | 每个测试方法之后 | 否 |
> | **`@AfterAll`** | 整个类之后（一次） | **必须 static** |
>
> **典型用途**：`@BeforeAll` 起容器/连数据库；`@AfterAll` 关闭资源；`@BeforeEach/@AfterEach` 做数据准备与清理（保证用例互不污染）。

### 6. Exception Testing（本篇缺第 5 节）

原文要点：

- **有两种方式实现对 Exception 的测试**，**第一种需要验证更详细的异常信息（第 6 行）**，**第二种只是验证异常的类型**（代码块丢失）。

> [!note] 补充：两种方式
> ```java
> // ① 详细校验：拿到异常对象，可断言 message 等
> Exception ex = assertThrows(NumberFormatException.class, () -> Integer.parseInt("abc"));
> assertTrue(ex.getMessage().contains("input string"));
>
> // ② 只校验类型
> assertThrows(NumberFormatException.class, () -> Integer.parseInt("abc"));
> ```
> | 方式 | 能做什么 |
> |---|---|
> | **接收返回值**（详细版） | 断言**异常类型 + message + cause** |
> | **不接收返回值**（简版） | 只断言**类型** |
>
> **JUnit 4 对照**：`@Test(expected = Xxx.class)` 只能验证类型，且**无法指定哪一行抛出**；JUnit 5 的 `assertThrows` 更精确。

### 7. Test Suites

原文要点：

1. **将不同的 test class 组织到一个 test suite，以便可以同时运行它们**。
2. **Junit5 提供两种注解 `@SelectPackages` 和 `@SelectClasses` 用于创建 test suite**。
3. **`@SelectPackages` 用于指定可以被选择的 package 名称**，**该 package 下的 Test 类都会被组成一个 test suite**（代码块丢失）。
4. **指定哪些 test class 组成一个 test suite**（代码块丢失）。

> [!note] 补充
> ```java
> @Suite
> @SelectPackages("com.example.service")
> @SelectClasses({UserServiceTest.class, OrderServiceTest.class})
> public class AllTests { }
> ```
> | 注解 | 作用 |
> |---|---|
> | **`@Suite`** | 声明这是个测试套件（需要 `junit-platform-suite` 依赖） |
> | **`@SelectPackages("pkg")`** | **按包**选择（该包下所有测试类） |
> | **`@SelectClasses({A.class, B.class})`** | **按类**精确选择 |

### 8. Dynamic Tests

原文要点：

1. **Junit5 中可以在运行时动态生成 test case，通过注解 `@TestFactory`**（代码块丢失）。
2. **`@TestFactory` 注解的方法不能是 `private` 或者 `static`**，**它必须返回 `Stream`、`Collection`、`Iterable` 或 `Iterator`**（代码块丢失）。
3. **`DynamicTest` 是 Junit5 的类**（代码块丢失）。

> [!note] 核心考点：`@TestFactory` 的两条硬规则
> ```java
> @TestFactory                                     // ← 不是 @Test
> Stream<DynamicTest> dynamicTestsFromStream() {   // 返回 Stream/Collection/Iterable/Iterator
>     return IntStream.of(1, 2, 3)
>             .mapToObj(i -> DynamicTest.dynamicTest("test " + i, () -> assertTrue(i > 0)));
> }
> ```
> | 规则 | 说明 |
> |---|---|
> | **不能是 `private` 或 `static`** | 必须是可被框架调用的**实例方法** |
> | **返回类型限定** | **`Stream` / `Collection` / `Iterable` / `Iterator`** 四选一 |
>
> 详见第四篇（那里补充了"返回类型不对会抛 `JUnitException`"与"`@BeforeEach/@AfterEach` 不生效"两个关键坑）。

---

## 第三篇 A Guide to @RepeatedTest in Junit 5

> [!tip] 本篇定位
> `@RepeatedTest` 用于**重复执行同一个测试**（典型用途：验证幂等性、随机性、并发稳定性）。
> 本篇编号不完整：**缺第 1 节**。

### 2. Maven Dependencies and Setup（本篇缺第 1 节）

> [!warning] 原文此处缺失
> 无正文（依赖同第二篇：`junit-jupiter`）。

### 3. A Simple @RepeatedTest Example

- **下面的测试会执行 3 次**，**就好像 `@Test` 被写了 3 次一样**（代码块丢失）。

> [!note] 核心考点
> ```java
> @RepeatedTest(3)
> void repeatedTest() { /* 会跑 3 次 */ }
> ```
> | 要点 | 说明 |
> |---|---|
> | 写法 | **`@RepeatedTest(次数)`** 取代 `@Test` |
> | 语义 | 等价于把同一个测试写 N 遍，**每次算一个独立的测试**（报告里会显示 3 条记录） |
> | 用途 | 验证**幂等/重试/随机数据**下的稳定性 |

### 4. Lifecycle Support for @RepeatedTest

- **在每次 `@RepeatedTest` 执行它的 test 时，都会调用 `@BeforeEach` 和 `@AfterEach`**。

> [!note] 核心考点（容易记错）
> | 回调 | 行为 |
> |---|---|
> | **`@BeforeEach` / `@AfterEach`** | **每一次重复都会调用**（共 N 次） |
> | `@BeforeAll` / `@AfterAll` | 整个类只调用一次 |
>
> ⇒ 这意味着**每次重复都是一个"干净"的容器状态**（如果在 `@BeforeEach` 里准备了数据）。这也是它与"在方法体内写 for 循环"的本质区别：**循环是一次 setUp + N 次执行；`@RepeatedTest` 是 N 次 setUp + N 次执行**。

### 5. Configuring the Test Name

原文要点：

1. **使用 `name` 属性给 `@RepeatTest`（原文笔误，应为 `@RepeatedTest`）在 test report 中加入名称**（代码块丢失）。
2. **通过占位符方式，在 Test 运行时由 JUnit 自动填充下面的占位符**（占位符清单丢失）。

> [!warning] 原文笔误标注
> 本节出现 `@RepeatTest`，应为 **`@RepeatedTest`**。保留原文写法。

> [!note] 补充：`name` 与三个内置占位符
> ```java
> @RepeatedTest(value = 3, name = "第 {currentRepetition} 次 / 共 {totalRepetitions} 次")
> void namedRepeatedTest() { ... }
> ```
> | 占位符 | 含义 |
> |---|---|
> | **`{displayName}`** | 被 `@RepeatedTest` 标注的方法的显示名 |
> | **`{currentRepetition}`** | **当前第几次**（从 1 开始） |
> | **`{totalRepetitions}`** | **总次数** |
>
> **默认 name** 形如 `repetition {currentRepetition} of {totalRepetitions}`。
> **价值**：失败时能直接从报告看出"第几次挂了"，对排查随机失败（flaky test）非常关键。

### 6. Accessing the RepetitionInfo

- **可在 test 方法中访问 repetition 的元数据**，**通过在 test 方法中加入参数 `RepetitionInfo`**（代码块丢失）。

> [!note] 补充
> ```java
> @RepeatedTest(3)
> void testWithInfo(RepetitionInfo info) {
>     int current = info.getCurrentRepetition();   // 当前第几次
>     int total   = info.getTotalRepetitions();   // 总次数
>     assertTrue(current <= total);
> }
> ```
> **`RepetitionInfo` 是通过参数注入得到的**——这依赖 JUnit 5 的 **ParameterResolver** 机制（见第五篇 4.4），不再是 JUnit 4 时代 Runner 的黑魔法。

---

## 第四篇 Guide to Dynamic Tests in Junit 5

> [!tip] 本篇定位
> 展开第二篇第 8 节：**动态测试**的完整规则与坑。
> 本篇编号不完整：**缺第 1 节**（仅 `2.` 与 `3.`）。

### 2. What is a DynamicTest?（本篇缺第 1 节）

原文四点：

① **`DynamicTest` 是一个在运行时生成的测试**，**通过注释了 `@TestFactory` 的工厂方法去生成**。

② **`@TestFactory` 注释的方法必须返回 `Stream`、`Collection`、`Iterable` 或 `Iterator`**，**否则抛出 `JUnitException`**。

③ **`@TestFactory` 注释的方法不能是 `static` 或者 `private`**。

④ **`@BeforeEach` 和 `@AfterEach` 方法不会被调用，当使用 `DynamicTest`**。

> [!note] 核心考点：动态测试的四条规则（必背）
> | # | 规则 | 违反后果 |
> |---|---|---|
> | ① | 由 **`@TestFactory`** 工厂方法在**运行时生成** | — |
> | ② | 返回值必须是 **`Stream` / `Collection` / `Iterable` / `Iterator`** | **抛 `JUnitException`** |
> | ③ | 方法**不能是 `static` 或 `private`** | 不能被框架发现/调用 |
> | ④ | **`DynamicTest` 不触发 `@BeforeEach` / `@AfterEach`** | 依赖 setUp 的用例会 NPE/失败 |
>
> **第 ④ 条是最容易踩的坑**：动态测试的每个用例**不会**走标准的 per-method 生命周期回调；需要初始化/清理时，得在 **`@TestFactory` 方法内部**或每个 `DynamicTest` 的 executable 里自己处理。

> [!warning] 易错点
> 把原来 `@Test` + `@BeforeEach` 的用例改成动态测试后全部失败——第一反应就该想到第 ④ 条。

### 3. Creating DynamicTests

原文要点：

1. **每个 `DynamicTest` 包含两部分：名称 + 执行逻辑**（代码块丢失）。
2. **返回的 `Stream` 会在测试完毕后自动关闭**（代码块丢失）。

> [!note] 补充
> ```java
> @TestFactory
> Collection<DynamicTest> dynamicTests() {
>     return Arrays.asList(
>             DynamicTest.dynamicTest("1+1=2", () -> assertEquals(2, add(1, 1))),   // 名称 + 逻辑
>             DynamicTest.dynamicTest("2+2=4", () -> assertEquals(4, add(2, 2)))
>     );
> }
> ```
> | 组成 | 说明 |
> |---|---|
> | **名称（display name）** | 第一个参数，出现在报告里；**动态性体现在这里**（可以由数据生成） |
> | **执行逻辑（Executable）** | 第二个参数，一个 lambda（**可以是 void 或带 throws**） |
>
> **资源自动关闭**：返回 **`Stream`** 时，JUnit **在测试结束后自动关闭这个 Stream**（类似 try-with-resources）。这对打开文件的 InputStream 很重要——例如从 CSV 读每一行生成一个测试，不必自己关流。
>
> **典型用法**：数据驱动测试（把一组输入-期望值变成 N 个独立报告项）。JUnit 5 也提供了 `@ParameterizedTest` 作为更简单的替代；`@TestFactory` 的优势是**完全自由**（数量和结构都能在运行时决定）。

---

## 第五篇 A Guide to JUnit 5 Extensions

> [!tip] 本篇定位
> JUnit 5 最重要的扩展机制：**Extension**（取代 JUnit 4 的 `Runner` / `@Rule`）。本篇是七篇中技术含量最高的一篇。

### 1. 概述

- **JUnit 5 extensions 用于扩展 test 类或方法的行为**，**扩展可以被多个 test 类重用**。

> [!note] 核心结论
> Extension 的核心价值是**复用**：一次编写，多个测试类共享（日志、计时、条件跳过、依赖注入等）。这与 JUnit 4 的"一个类只能有一个 Runner"形成对比（见第六篇）。

### 2. JUnit 5 Extension Model

原文要点：

1. **JUnit 5 extensions 是和一个在执行 test 时的确切事件相关的，称为扩展点（extension point）**。
2. **当达到某个生命周期阶段时，JUnit 引擎调用已注册的扩展**。
3. 原文列出**五种主要的扩展点**（清单丢失，见下方还原）。

> [!note] 核心考点：扩展模型 = "事件 + 回调"
> ```
> 测试执行 → 到达某个生命周期阶段(扩展点) → JUnit 引擎回调已注册的 Extension
> ```
> **五种主要扩展点**（对应本文 4.1-4.5）：
> | 扩展点 | 接口 | 时机 |
> |---|---|---|
> | **测试实例后处理** | **`TestInstancePostProcessor`** | 测试类的实例被创建**之后** |
> | **条件执行** | **`ExecutionCondition`** | 决定是否执行该测试 |
> | **生命周期回调** | `BeforeEachCallback` / `AfterEachCallback` / `BeforeAllCallback` / `AfterAllCallback` / `TestInstanceFactory` 等 | 各生命周期阶段 |
> | **参数解析** | **`ParameterResolver`** | 方法/构造器有参数时，负责注入值 |
> | **异常处理** | **`TestExecutionExceptionHandler`** | 测试方法抛出指定类型异常时 |
>
> **统一父接口**：所有这些接口都继承自 **`Extension`**——它是一个**标记接口**（marker interface，无方法）。

### 3. Maven Dependencies

> [!warning] 原文此处缺失
> 只有标题，**坐标丢失**。

> [!note] 补充
> ```xml
> <dependency>
>     <groupId>org.junit.jupiter</groupId>
>     <artifactId>junit-jupiter-api</artifactId>      <!-- Extension 相关接口都在这里 -->
>     <version>5.10.2</version>
>     <scope>test</scope>
> </dependency>
> ```

### 4. Creating JUnit 5 Extensions

- **为了创建扩展，需要定义一个 class 实现 JUnit5 中的一些接口**，**所有这些接口都扩展自 `Extension` 接口，它是一个标记接口**。

#### 4.1 TestInstancePostProcessor Extension

原文要点：

1. **这个类型扩展在一个 test 类的实例被创建后执行**（代码块丢失）。
2. **需要覆盖 `TestInstancePostProcessor` 接口的 `postProcessTestInstance()` 方法**（代码块丢失）。
3. **这个接口的典型用法是注入 test 的依赖到实例**：**如下首先创建 Logger，然后通过反射调用 test 类的 `setLogger()` 方法**（代码块丢失）。

> [!note] 补充
> ```java
> public class LoggingExtension implements TestInstancePostProcessor {
>     @Override
>     public void postProcessTestInstance(Object testInstance, ExtensionContext context) throws Exception {
>         // ① 创建依赖
>         Logger logger = LoggerFactory.getLogger(testInstance.getClass());
>         // ② 通过反射注入到 test 实例
>         Method setter = testInstance.getClass().getMethod("setLogger", Logger.class);
>         setter.invoke(testInstance, logger);
>     }
> }
> ```
> | 要素 | 说明 |
> |---|---|
> | 时机 | **测试实例被 new 出来之后、测试执行之前** |
> | 方法 | **`postProcessTestInstance(Object instance, ExtensionContext ctx)`** |
> | 常用手段 | **反射**调用 setter/字段赋值（因为测试类并不知道扩展的存在） |
>
> **典型用途**：把容器/依赖注入到测试实例里（Mockito/Spring 的测试扩展都用的这个套路）。

#### 4.2 Conditional Test Execution

原文要点：

1. **该扩展用于控制是否执行一个 test**。
2. **使用 `ExecutionCondition` 接口并覆盖 `evaluateExecutionCondition()` 方法**（代码块丢失）。
3. **如下，如果 `application.properties` 中定义了 `env=qa`，则让测试失效**（代码块丢失）。

> [!note] 补充
> ```java
> public class SkipOnQaExtension implements ExecutionCondition {
>     @Override
>     public ConditionEvaluationResult evaluateExecutionCondition(ExtensionContext context) {
>         String env = loadEnvFrom("application.properties");
>         if ("qa".equals(env)) {
>             return ConditionEvaluationResult.disabled("qa 环境跳过");   // 禁用
>         }
>         return ConditionEvaluationResult.enabled("可以执行");          // 启用
>     }
> }
> ```
> | 返回 | 效果 |
> |---|---|
> | **`enabled(reason)`** | 执行测试 |
> | **`disabled(reason)`** | **不执行**（报告里显示为 skipped，且带原因） |
>
> **对比：它比 Assumption 强在哪？** Assumption 写在测试代码里；**ExecutionCondition 是集中、可复用的**——一个类注解/`@DisabledIf` 式的策略就能作用于整个套件。

#### 4.3 Lifecycle Callbacks

原文要点：

1. **如下扩展接口在何时被执行**（接口/时机清单丢失）。
2. **如果 test class 也定义了生命周期方法，它们和扩展的执行顺序如下**（顺序说明丢失）。

> [!note] 补充：回调接口与执行顺序
> | 扩展接口 | 对应注解 | 时机 |
> |---|---|---|
> | `BeforeAllCallback` | `@BeforeAll` | 整个类之前 |
> | `BeforeEachCallback` | `@BeforeEach` | 每个测试之前 |
> | `AfterEachCallback` | `@AfterEach` | 每个测试之后 |
> | `AfterAllCallback` | `@AfterAll` | 整个类之后 |
> | `BeforeTestExecutionCallback` | — | 测试方法**执行前瞬间** |
> | `AfterTestExecutionCallback` | — | 测试方法**执行后瞬间** |
>
> **执行顺序（原文强调的重点）**：**扩展先于测试类自带的生命周期方法执行**；收尾则**反过来**（后执行的先收尾，形成"洋葱"结构）。即：
> ```
> BeforeEachCallback(扩展) → @BeforeEach(测试类) → BeforeTestExecution → 测试方法
>   → AfterTestExecution → @AfterEach(测试类) → AfterEachCallback(扩展)
> ```
> **记忆法**：**外围（扩展）包着内层（测试代码）**。

#### 4.4 Parameter Resolution

原文要点：

1. **一个 test 类的构造函数或者方法接受一个参数时，必须使用 `ParameterResolver`，在运行时解析参数**（代码块丢失）。
2. **自定义 `ParameterResolver`**：**第一个方法判断参数类型是否支持**，**第二个方法定义了获取参数实例的逻辑**（代码块丢失）。

> [!note] 核心考点：两个方法缺一不可
> ```java
> public class RandomParameterResolver implements ParameterResolver {
>     @Override
>     public boolean supportsParameter(ParameterContext pc, ExtensionContext ec) {  // ① 是否支持
>         return pc.getParameter().getType().equals(int.class);
>     }
>     @Override
>     public Object resolveParameter(ParameterContext pc, ExtensionContext ec) {    // ② 如何取值
>         return ThreadLocalRandom.current().nextInt(100);
>     }
> }
> ```
> | 方法 | 职责 |
> |---|---|
> | **`supportsParameter(...)`** | **判定**这个参数我能不能处理（按类型/注解判断） |
> | **`resolveParameter(...)`** | **真正提供值** |
>
> 这正是第三篇第 6 节 `RepetitionInfo` 能被注入方法参数的原因。

#### 4.5 Exception Handling

原文要点：

1. **`TestExecutionExceptionHandler` 接口可以定义当一个 test 遇到某种特定类型的异常时的行为**（代码块丢失）。
2. **它忽略 `FileNotFoundException` 异常，其他类型异常会抛出**（代码块丢失）。

> [!note] 补充
> ```java
> public class IgnoreFileNotFoundHandler implements TestExecutionExceptionHandler {
>     @Override
>     public void handleTestExecutionException(ExtensionContext ctx, Throwable t) throws Throwable {
>         if (t instanceof FileNotFoundException) {
>             return;                    // ① 吞掉，测试算通过
>         }
>         throw t;                       // ② 其它异常继续抛出 → 测试失败
>     }
> }
> ```
> **注意：可以有多个 handler 形成链**（按注册顺序），前一个处理了就不再往下传；都不处理则测试失败。
> **用途**：把"环境缺文件"这类非业务失败与真实失败区分开。

### 5. Registering Extensions

- **可使用 `@ExtendWith` 注解注入扩展**，**该注解可被使用多次，或者加入多个扩展**（代码块丢失）。

> [!note] 补充
> ```java
> @ExtendWith(LoggingExtension.class)
> @ExtendWith(IgnoreFileNotFoundHandler.class)
> class MyTest { ... }
>
> @Extensions({ @ExtendWith(A.class), @ExtendWith(B.class) })   // 或一次性多个
> class MyTest2 { ... }
> ```
> **可以标在**类、方法、（某些情况下）字段上：**方法级只作用于该方法**。

#### 5.1 Automatic Extension Registration

原文要点：

1. **为了将一个扩展注册到所有 test class，可以添加 `/META-INF/services/org.junit.jupiter.api.extension.Extension` 文件**，**其中内容为要注册的扩展的全路径名**，例如：
   ```
   com.baeldung.extensions.LoggingExtension
   ```
2. **之后，需要 `junit.jupiter.extensions.autodetection.enabled=true`**，**可通过启动时加入参数 `-Djunit.jupiter.extensions.autodetection.enabled=true`**，**或者加入一个配置参数到 `LauncherDiscoveryRequest`**。

> [!note] 核心考点：全局自动注册 = SPI + 开关（原文命令保留）
> ```
# 文件路径（原文原样）
/META-INF/services/org.junit.jupiter.api.extension.Extension
# 文件内容（原文原样）
com.baeldung.extensions.LoggingExtension
```
> ```bash
-Djunit.jupiter.extensions.autodetection.enabled=true
```
> | 步骤 | 说明 |
> |---|---|
> | **① SPI 文件** | 放在 **`META-INF/services/`** 下，**文件名 = 接口全限定名 `org.junit.jupiter.api.extension.Extension`**，内容 = 扩展实现类的全限定名 |
> | **② 打开自动发现开关** | **`junit.jupiter.extensions.autodetection.enabled=true`**，可用 `-D` 启动参数，也可编程式加到 **`LauncherDiscoveryRequest`** 的配置参数里 |
>
> **为什么默认关闭？** 因为**自动注册作用于所有测试类**，影响面太大（副作用难以预期），因此 JUnit 要求显式启用——这是"显式优于隐式"的设计选择。
> **再次呼应 SPI**：文件名必须是**接口**全名，内容必须是**实现**全名（与 `java.sql.Driver` 等完全一致）。

---

## 第六篇 JUnit5 @RunWith

> [!tip] 本篇定位
> 迁移指南：JUnit 4 的 `@RunWith` → JUnit 5 的 `@ExtendWith`。
> 本篇编号不完整：**缺第 3 节**。

### 1. 概述

- **在 Junit5 中，`@RunWith` 注解已经被 `@ExtendWith` 注解所替换**；**`@RunWith` 仍然可使用，为了向后兼容**。

> [!note] 核心考点（必背）
> | JUnit 版本 | 机制 |
> |---|---|
> | **JUnit 4** | **`@RunWith(SomeRunner.class)`** —— 一个类**只能指定一个** Runner |
> | **JUnit 5** | **`@ExtendWith(SomeExtension.class)`** —— **可以注册多个**扩展 |
> | 兼容 | 通过 **Vintage 引擎**，老的 `@RunWith` 测试仍可运行 |
>
> **为什么扩展优于 Runner？**（这是本篇的核心论点）
> ```
> Runner:   一次只能用一个 → 想同时用 Spring + Mockito + 自定义 → 做不到（只能靠继承 Runner 链）
> Extension:可注册多个 → Spring + Mockito + 计时器 任意组合
> ```
> 这也解释了第五篇为什么如此重要：JUnit 5 把可扩展性从"单一 Runner"升级为"可叠加的扩展链"。

### 2. Running Tests with a JUnit4-Based Runner

原文要点：

1. **可以使用 `@RunWith` 在老的 JUnit 环境上运行 JUnit5**。
2. **JunitPlatform 是一个基于 JUnit4 的 runner**。

> [!note] 核心结论
> ```java
> @RunWith(JUnitPlatform.class)      // ← 基于 JUnit 4 的 runner，桥接到 JUnit Platform
> public class JupiterTestInVintage { /* 里面可以跑 JUnit 5 的 @Test */ }
> ```
> **用途**：在**尚未原生支持 JUnit Platform 的工具/构建环境**里（老 IDE、旧 Maven Surefire），用这个 runner 把新测试跑起来。
> 这是**过渡方案**——现代 IDE 和 Surefire ≥ 2.22 已原生支持 Platform，无需此注解。

### 4. Migrating from a JUnit4-Based Runner（本篇缺第 3 节）

原文要点：

1. **假设有一个基于 JUnit4 的 runner 去运行 JUnit5 test**（代码块丢失）。
2. **假设想将该 test 迁移到基于 JUnit5 的 runner 上**，**将 `@RunWith` 替换为 `@ExtendWith`**（代码块丢失）。

> [!note] 补充：迁移三步
> ```java
> // 迁移前
> @RunWith(SpringJUnit4ClassRunner.class)
> public class OldTest { ... }
>
> // 迁移后
> @ExtendWith(SpringExtension.class)
> public class NewTest { ... }
> ```
> | 步骤 | 动作 |
> |---|---|
> | ① 换注解 | `@RunWith(Runner)` → **`@ExtendWith(Extension)`** |
> | ② 换类型 | `XxxRunner`（JUnit 4）→ **`XxxExtension`**（JUnit 5，如 Spring 的 `SpringExtension`、Mockito 的 `MockitoExtension`） |
> | ③ 换 import | `org.junit.Test` → `org.junit.jupiter.api.Test`；`@Before`→`@BeforeEach`、`@After`→`@AfterEach` 等 |

> [!warning] 易错点
> 只换注解不换 import 是最常见的迁移失败原因：测试"看起来没跑"或 JUnit 4/5 注解混用导致行为怪异。

---

## 第七篇 Mockito and JUnit 5 – Using ExtendWith

> [!tip] 本篇定位
> 把前面学的 Extension 机制落到最常见的场景：**在 JUnit 5 里集成 Mockito**。

### 1. 概述

- **如何集成 Mockito 到 JUnit 5 中**。

### 2. Maven Dependencies

#### 2.1 Required Dependencies

- **`junit-jupiter-engine` 是 Junit5 的主要类库**（代码块丢失）。

> [!note] 补充：坐标
> ```xml
> <dependency>
>     <groupId>org.junit.jupiter</groupId>
>     <artifactId>junit-jupiter-engine</artifactId>     <!-- 原文所说"JUnit5 的主要类库" -->
>     <version>5.10.2</version>
>     <scope>test</scope>
> </dependency>
> <dependency>
>     <groupId>org.mockito</groupId>
>     <artifactId>mockito-core</artifactId>
>     <version>5.11.0</version>
>     <scope>test</scope>
> </dependency>
> ```

#### 2.2 Surefire Plugin

- **我们还将 maven surefire 插件配置为使用新的 JUnit 平台启动器运行我们的测试类**（代码块丢失）。

> [!note] 补充
> ```xml
> <plugin>
>     <groupId>org.apache.maven.plugins</groupId>
>     <artifactId>maven-surefire-plugin</artifactId>
>     <version>3.2.5</version>
> </plugin>
> ```
> **要点**：Surefire **≥ 2.22** 起原生使用 **JUnit Platform 启动器**，因此**不需要**额外的 provider；低于该版本则新测试会被静默忽略。

#### 2.3 JUnit 4 IDE Compatibility Dependencies

- **为了对 JUnit4 的兼容性，引入如下**（代码块丢失）。

> [!note] 补充
> ```xml
> <dependency>
>     <groupId>org.junit.vintage</groupId>
>     <artifactId>junit-vintage-engine</artifactId>
>     <version>5.10.2</version>
>     <scope>test</scope>
> </dependency>
> ```
> **Vintage 引擎**让旧的 JUnit 4 测试与新的 Jupiter 测试**在同一个 Platform 上共存**——呼应第二篇 3.1 的"TestEngine SPI"。

### 3. Mockito Extension

- **Mockito 提供了一个 Junit5 扩展的实现 `mockito-junit-jupiter`**（代码块丢失）。

> [!note] 核心结论
> ```xml
> <dependency>
>     <groupId>org.mockito</groupId>
>     <artifactId>mockito-junit-jupiter</artifactId>
>     <version>5.11.0</version>
>     <scope>test</scope>
> </dependency>
> ```
> ```java
> @ExtendWith(MockitoExtension.class)     // ← 这就是前面讲的 Extension 注册
> class MyServiceTest { ... }
> ```
> **这正是"Runner → Extension"迁移的最佳示例**：JUnit 4 时代是 `@RunWith(MockitoJUnitRunner.class)`，JUnit 5 变成 `@ExtendWith(MockitoExtension.class)`。
> Mockito 扩展内部就是通过 **`TestInstancePostProcessor`**（处理 `@Mock` 字段）+ **`ParameterResolver`**（解析方法参数里的 mock）实现的——即第五篇 4.1 与 4.4。

### 4. Building the Test Class

原文要点：

1. **就可使用 `@Mock`**（代码块丢失）。
2. **也可在方法参数中注入 Mock 对象**（代码块丢失）。
3. **在 init 中**（初始化代码块丢失）。
4. **在 test 方法中**（代码块丢失）。

> [!note] 补充：Mockito + JUnit 5 的三种写法
> ```java
> @ExtendWith(MockitoExtension.class)
> class MyServiceTest {
>
>     @Mock private UserRepository repository;      // ① 字段注入 @Mock
>
>     @InjectMocks private UserService service;     // ② 被测试对象，mock 自动注入进去
>
>     @BeforeEach
>     void init() {                                 // ③ 在 init 中设置桩
>         when(repository.findByName("tom")).thenReturn(new User("tom"));
>     }
>
>     @Test
>     void shouldFind(@Mock UserRepository repo) {  // ④ 也可在方法参数里注入 Mock
>         assertNotNull(repo);
>     }
>
>     @Test
>     void testService() {
>         User u = service.find("tom");             // ⑤ test 方法里使用
>         assertEquals("tom", u.getName());
>     }
> }
> ```
> | 写法 | 对应原文要点 |
> |---|---|
> | `@Mock` 字段 | ① |
> | 方法参数注入 Mock | ②（靠 `ParameterResolver`） |
> | `@BeforeEach` 里的 init | ③ |
> | test 方法中使用 | ④ |
>
> **补充 `@InjectMocks`**：把上面创建的 mock 注入被测对象（构造器/字段注入），避免手工传参。

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> **基础与断言**
> 1. JUnit 5 要求的 Java 版本是多少？
> 2. `@Test` 的正确 import 是什么？测试方法和类是否必须 public？
> 3. 断言消息支持 lambda 的好处是什么？
> 4. `assertAll()` 相对连续断言的区别是什么？
> 5. Assumption 失败会抛什么异常？测试结果是 failed 还是 skipped？
> 6. `assumeTrue` / `assumeFalse` / `assumingThat` 三者语义有何不同？
> 7. `@Tag` 的用途是什么？
>
> **架构与注解**
> 8. JUnit Platform 承担哪三个职责？`TestEngine` SPI 的意义是什么？
> 9. Jupiter 指的是什么？
> 10. `@BeforeAll` / `@AfterAll` 为什么必须 static？什么情况下可以不 static？
> 11. `@DisplayName` 与 `@Disabled` 分别做什么？
> 12. 异常测试的两种方式区别是什么？
> 13. 创建测试套件用哪两个注解？它们分别按什么选择？
>
> **@RepeatedTest 与动态测试**
> 14. `@RepeatedTest(3)` 的语义是什么？
> 15. 每次重复会调用 `@BeforeEach` 吗？
> 16. 定制重复测试名有哪三个占位符？
> 17. 如何在测试方法中拿到重复次数信息？
> 18. `@TestFactory` 的返回类型可以是哪些？否则抛什么？
> 19. `@TestFactory` 方法能否是 static / private？
> 20. 使用 `DynamicTest` 时 `@BeforeEach/@AfterEach` 会执行吗？
> 21. 动态测试的两部分是什么？返回 Stream 时资源如何处理？
>
> **扩展**
> 22. Extension 相对 Runner 的优势是什么？它的父接口是什么接口？有何特点？
> 23. 五个主要扩展点分别对应哪些接口？
> 24. `TestInstancePostProcessor` 何时被调用？典型用途是什么？
> 25. `ExecutionCondition` 的两种返回结果分别是什么？
> 26. 扩展回调与测试类自带生命周期方法的执行顺序如何？
> 27. `ParameterResolver` 的两个方法分别做什么？
> 28. `TestExecutionExceptionHandler` 如何处理"只忽略某类异常"？
> 29. 注册扩展用什么注解？可以注册多个吗？
> 30. 全局自动注册需要哪两个东西？SPI 文件路径是什么？默认为什么关闭？
>
> **迁移与 Mockito**
> 31. JUnit 5 中 `@RunWith` 被什么替代？为何仍能用？
> 32. `JUnitPlatform` runner 在什么场景下用？
> 33. 迁移 Runner 的三步是什么？
> 34. Mockito 的 JUnit 5 扩展 artifact 名是什么？
> 35. 集成 Mockito 用到哪个注解？Surefire 版本要求是多少？
> 36. JUnit 4 兼容靠哪个引擎？

## 相关笔记

- **JUnit 5**
- [[单元测试]]
- **Mockito**
- **SPI**
- [[Maven]]
- **注解**
- **测试金字塔**
- [[Java8]]
- **反射**
- [[Extension]]
