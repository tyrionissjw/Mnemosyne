---
title: "Unit Test（JUnit 实战）"
source: "c9f2fd43f32dcfa2.txt; 0daff31f1d8936c5.txt; 6289f96c9f11c9ca.txt; c3abcbb378f68a96.txt; afec5ca35b457dc4.txt"
author: ""
tags:
  - 测试/单元测试
  - 测试/JUnit
  - 测试/Mockito
  - 测试/最佳实践
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 16704
---

# Unit Test（JUnit 实战）

> [!abstract] 全书/全集主线
> 一条从**「什么是单元测试」** → **「JUnit 基本用法」** → **「JUnit 高级特性（断言/参数化/Theory/Rule）」** → **「测试替身与 Mockito」** → **「Web 层怎么测」** → **「最佳实践」** 的完整路径。
> 三个贯穿全书的判断标准：
> 1. **测试代码也是代码** —— 用 `System.out` 做测试、把测试注释掉，都是在给代码增加复杂度与不可读性。
> 2. **验证强度不能被「简化」吃掉** —— 打桩可以任意匹配，**验证必须用真实值**。
> 3. **JUnit 4 是本文的基线**（`@RunWith` / `@Parameters` / `Parameterized` / `Theories` 均为 JUnit 4 体系）。

> [!tip] 复习建议
> 重点记忆三张表：**JUnit 4 四大注解生命周期**（§1.2.1）、**Hamcrest Matcher 分类**（§1.3.5）、**Rule 家族**（§1.3.9）。
> Mockito 部分（第 4 章）重点记 `verify` 的**次数校验语义**与 `ArgumentCaptor`。

> [!warning] 章节完整性说明（重要）
> 本集合并自 **5 个成员文件**，覆盖的章节编号为：**第 1 章、第 3 章、第 4 章、第 5 章、第 10 章**。
> 编号**不连续**——**第 2 章、第 6 章、第 7 章、第 8 章、第 9 章在语料中不存在，原文缺此章**，不做任何补写。

## 目录概览

| 章节 | 主题 | 篇幅 |
|---|---|---|
| **第 1 章** | Junit 概述（定义 / 基本用法 / 高级功能） | 7 709 |
| 第 2 章 | —— **原文缺此章** —— | — |
| **第 3 章** | Test Doubles（**测试替身**） | 761 |
| **第 4 章** | **Mockito** | 5 412 |
| **第 5 章** | Unit Testing the Web Tier | 190 |
| 第 6-9 章 | —— **原文缺此章** —— | — |
| **第 10 章** | BestPractice（最佳实践） | 2 632 |

---

### 第 1 章 Junit 概述（p—）

> [!abstract] 本章主线
> 三块内容：**① 什么是 Unit testing（为什么用 System.out 是错的）** → **② JUnit 基础（注解、断言、异常、Runner）** → **③ JUnit 高级功能（忽略/排序/Assume/Suite/Hamcrest/参数化/超时/Theory/Rule）**。

#### 1.1 定义 Unit testing

> [!note] 核心考点：四条定义

| # | 要点 |
|---|---|
| 1 | Unit testing 代码意味着**验证和执行代码健康度检查**（sanity check of code） |
| 2 | **用 `System.out` 打印做 unit testing 不好** |
| 3 | Unit testing 是 [[TDD]] 的实践；**TDD 是一种演化的开发方法**，提供一个**快速的、自动回归测试**的方式，用于**增加新功能和重构代码** |
| 4 | **用户不关心 unit test 代码，所以无需 deliver unit test**。让 code 和 test 在**同一个文件夹**下，有助于 test 代码访问 **protected 方法**；**这种方式适用于在遗留代码中工作** |

> [!warning] 易错点：`System.out` 做测试的四个具体危害（原文逐条列举，必背）
> 1. **unit test 代码和正常代码混淆**
> 2. 导致**代码复杂度增加**
> 3. **增加正常代码执行时间**
> 4. **减少代码可读性**
>
> 还有一个**隐蔽而危险**的后果：**垃圾日志信息可能会隐藏一个真正的问题**——
> 原文举例：**过度的日志信息可能导致忽略一个 thread hang warning 信息**。

> [!note] 为什么「同文件夹」能访问 protected 方法
> [[Java]] 的 `protected` 访问权限 = **同包 + 子类**。测试类与被测类放在**同一个 package（同一目录）**下，测试类即可直接访问被测类的 protected 成员，无需反射。
> 原文明确这是**遗留代码（legacy code）场景下的权宜做法**——现代实践更常见的是 `src/test/java` 下建**同名包**。

> [!question] 自测
> 1. 用 `System.out` 做单元测试，除了可读性差，还会造成什么**隐蔽**危害？
> 2. 测试类与被测类同目录的直接好处是什么？适用于什么场景？

#### 1.2 使用 Junit

##### 1.2.1 Junit4 的特点

> [!note] 核心考点：JUnit 4 相对 JUnit 3 的四大变化（必背）

| # | JUnit 3 | **JUnit 4** |
|---|---|---|
| ① | test class 必须继承 `junit.framework.TestCase` | **任何 class 都可以是 test class，不用继承 `junit.framework.TestCase`** |
| ② | `setUp` / `tearDown` 方法 | 被 **`@Before` / `@After`** 代替，**它们会在每次 `@Test` 注解方法执行时前后执行** |
| ③ | 测试方法必须 `testXxx` 命名 | **任何注解了 `@Test` 的 public 方法**都可以是一个 test 方法 |
| ④ | — | **`@BeforeClass` / `@AfterClass` 只会被执行一次（对每个 test class）**；可用在任何 **public static** 方法上；`@BeforeClass` 在**第一个 test 之前**执行，`@AfterClass` 在**最后一个 test 之后**执行 |

> [!warning] 易错点：作用域与 static
> `@BeforeClass` / `@AfterClass` **必须是 `public static`**，因为它们在**类被实例化之前**就要运行。
> 而 `@Before` / `@After` 是**实例方法**，**每个 `@Test` 前后各跑一次**。

**执行时序图**（按原文推导）：

```
@BeforeClass          ← 只跑 1 次（static）
   ├─ @Before
   │    ├─ @Test #1
   │    └─ @After
   ├─ @Before
   │    ├─ @Test #2
   │    └─ @After
   └─ ...
@AfterClass           ← 只跑 1 次（static）
```

##### 1.2.2 第一个 Unit test 实例

> [!warning] 核心考点（本节唯一给出的一句话，但极重要）
> **`@Test` 方法的执行顺序是不保证的。**

> [!note] 推论
> **测试之间不能有任何顺序依赖**（不能假设 test A 先于 test B 跑）。
> 每个 `@Test` 必须**自带完整的 given/when/then**，状态靠 `@Before` 重建。
> 需要顺序时，见 §1.3.2 的 `@FixMethodOrder`。

> [!info] 原文缺失
> 本节标题为「第一个 Unit test 实例」，但语料中**未包含具体的示例代码**（代码块在抽取时丢失）。**原文缺示例代码**，此处不补写。

##### 1.2.3 通过 Assertion 验证 test 条件

> [!note] 核心考点
> **`org.junit.Assert`** 包提供**静态方法**用于 assert 实际值和预期值。

> [!warning] 易错点（经典考点）：double 的 assertEquals 已过时
> `assertEquals(double expected, double actual)` **这个 API 已经过时**，原因是 **double 类型的不精确性**。
>
> 原文给出的真实例子：
> ```java
> // sum = .999 + .98
> // 计算机上的实际结果：1.9889999999999999
> // 因此 assert 它的结果是 1.98 会失败
> ```
>
> **正确写法**：使用 **`assertEquals(double expected, double actual, double delta)`** ——
> **只要误差范围在 `delta` 内就都认为成功**。

| 重载 | 是否推荐 | 说明 |
|---|---|---|
| `assertEquals(double, double)` | ❌ **已过时** | 无误差容忍，浮点运算必踩坑 |
| `assertEquals(double, double, double delta)` | ✅ **推荐** | `|expected - actual| <= delta` 即通过 |

$$\text{通过条件：} |expected - actual| \le delta$$

> [!info] 原文缺失
> 本节点 2 标注为「代码」，但语料中**代码内容缺失**（`<<<H2|...>>>` 下仅有「2、代码」字样）。**原文缺示例代码**。

> [!question] 自测
> 为什么 `.999 + .98` 断言 `1.98` 会失败？正确的 API 怎么写？`delta` 通常取多少？（如 `1e-6`）

##### 1.2.4 Exception handling

> [!note] 核心考点
> **`@Test(expected = XxxException.class)`** —— `expected` 是**期望的异常**。

```java
@Test(expected = ArithmeticException.class)
public void testDivideByZero() { ... }
```

> [!warning] 易错点
> `@Test(expected=...)` **只能断言异常类型，不能断言异常消息**，也**不能断言异常发生在哪一行**。
> 需要断言 message 时，必须改用 **Rule：`ExpectedException`**（见 §1.3.9.2）或 JUnit 5 的 `assertThrows`。

> [!info] 原文缺失
> 本节语料**未给出示例代码**，仅有「1、expected 是期望的异常」一句。**原文缺示例代码**。

##### 1.2.5 @RunWith

> [!note] 核心考点：四条

| # | 要点 |
|---|---|
| 1 | 使用 `@RunWith` 注解的类（或**继承于一个注解了 `@RunWith` 的类**的类），JUnit 会将其**当做运行器**。**JUnit 将调用它引用的类来在该类上运行测试，而不是使用内置的运行程序** |
| 2 | `@RunWith` **必须有一个参数**代表 runner，其**继承自 `org.junit.runner.Runner`** |
| 3 | **`JUnit4.class` 就是一个默认的 runner** |
| 4 | **`Suite` 用于包含来自多个包的测试用例** |

> [!note] 继承性（易忽略）
> 原文第 1 条明确了 **`@RunWith` 是可继承的**——父类标了 `@RunWith`，子类也生效。这是很多「为什么我这测试类跑法不对」的根源。

> [!tip] Runner 家族（本全集出现的所有 runner，一次记全）

| Runner | 用途 | 出处 |
|---|---|---|
| `JUnit4.class` | **默认 runner** | §1.2.5 |
| `Suite.class` | 聚合多个测试类 | §1.3.4 |
| `Parameterized.class` | 参数化测试 | §1.3.6 |
| `Theories.class` | Theory 测试 | §1.3.8 |

#### 1.3 使用 Junit 高级功能

> [!abstract] 本章节主线
> 九大高级特性：**忽略 → 排序 → Assume → Suite → assertThat/Hamcrest → 参数化 → timeout → Theory → Rule**。

##### 1.3.1 忽略一个 test

> [!note] 核心考点
> **假设想忽略一个 test，注释代码是一种不好的方式。**

| 方式 | 问题 |
|---|---|
| **注释掉代码** ❌ | ① **增加了代码长度** ② **不可读性** ③ **test report 会忽略掉注释的测试代码**（即报告里根本看不到有这么个测试） |
| **`@Ignore` 注解** ✅ | **test report 会告诉一些测试应该在未来被 fix**（报告里能看到被忽略的测试，形成待办） |

> [!note] 关键差异（一句话）
> 注释 = **测试彻底消失**；`@Ignore` = **测试仍在报告中可见，被标记为待修复**。

> [!warning] 原文笔误
> 原文写作「可使用 **`@Igore`** 注解」，正确拼写应为 **`@Ignore`**。**此处按原文记录并标注笔误。**

##### 1.3.2 按照顺序执行 test

> [!note] 前提事实
> 1. **JUnit 默认执行 test 方法是随机的，每次执行可能都不一样。**
> 2. **JUnit 4.11 提供 `@FixMethodOrder` 注解指定执行顺序**，该注解**用于类上**。

**三个枚举属性（`MethodSorters`）**：

| 枚举值 | 行为 | 是否确定性 |
|---|---|---|
| **`MethodSorters.JVM`** | **让 JVM 决定 test 方法的执行顺序** | ❌ **每次可能不一样** |
| **`MethodSorters.NAME_ASCEDING`** | **按方法名称排序执行** | ✅ 确定 |
| **`MethodSorters.DEFAULT`** | **默认值，不保证执行顺序** | ❌ 不确定 |

> [!warning] 原文笔误（保留原文，标注）
> 原文第三项写作 **`MthodSorters.DEFAULT`**（少了 `e`），正确为 **`MethodSorters.DEFAULT`**。
> 另：第二项 **`NAME_ASCEDING`** 亦为原始拼写（标准写法常作 `NAME_ASCENDING`）。**两处均按原文原样保留并标注。**

> [!warning] 易错点
> 用 `@FixMethodOrder` 强行排序**通常是设计异味**——它暗示测试间存在隐式依赖。
> 真正需要顺序时，优先考虑**合并用例**或**用 `@Before` 重建状态**。

> [!question] 自测
> 想让测试方法按字母序稳定执行，用哪个枚举？它是加在类上还是方法上？

##### 1.3.3 Junit Assume

> [!note] 核心考点：`Assume` 与 `Assert` 的区别（必背对照表）

| | **Assert** | **Assume** |
|---|---|---|
| 包 | `org.junit.Assert` | **`org.junit.Assume`** |
| 失败后果 | **测试失败（Failure）** | **测试不会跑起来 / 被忽略** |
| 机制 | 抛 `AssertionError` | 抛 **`AssumptionViolatedException`**，**JUnit 将忽略那些抛出该异常的 test** |
| 语义 | 「我断言它一定是这样」 | 「**如果不满足前提，这个测试就没有意义，跳过**」 |

**提供的 API**：`assumeTrue(condition)`、`assumeFalse(condition)`、`assumeNotNull(condition)`、`assumeThat(condition)`。

> [!note] 两条补充要点
> 1. **在运行一个 test 之前，可以检查 assumption 使用 `assumeXxx` 方法。**
> 2. **Assumption 也可以用于 `@Before` 方法**——**Assumption 对于提前编写预测试的 [[TDD]] 来说是很好的。**

> [!tip] 典型使用场景
> 只在特定 OS / 特定 JDK 版本 / 特定外部资源可用时才执行的测试。
> 例：`assumeTrue(System.getProperty("os.name").startsWith("Windows"));` → 非 Windows 环境下该测试被**忽略**而非**失败**。

> [!question] 自测
> `Assume` 失败后，JUnit 报告里该测试显示为什么状态？与 `@Ignore` 有何不同？

##### 1.3.4 Test Suite

> [!note] 核心考点：两个注解配合
> 1. **为了一次运行多个 test case，JUnit 4 提供了 `Suite.class` 和 `@Suite.SuiteClasses` 注解。**
> 2. **通过 `@RunWith(Suite.class)` 创建一个 TestSuite**，之后**使用 `@Suite.SuiteClasses({...})` 将需要包含的 Test 用例加入**。

```java
@RunWith(Suite.class)
@Suite.SuiteClasses({ AssertTest.class, TestExecutionOrder.class, Assumption.class })
public class AllTests { }
```

> [!note] 与 §1.2.5 呼应
> 原文在 `@RunWith` 一节已点明：**`Suite` 用于包含来自多个包的测试用例**——这是 `Suite` 相对"手工一个个跑"的核心优势（**跨包聚合**）。

> [!question] 自测
> 写一个聚合 3 个测试类的 Suite，需要哪两个注解？`Suite` 能跨包聚合吗？

##### 1.3.5 使用 assertThat

> [!note] 核心考点：签名与来源
> **`assertThat(Object actual, Matcher matcher)`** —— 比 `assertEquals` 更可用。
> - `Object actual`：**一个真实的接收的对象**（实际值）
> - `Matcher matcher`：**`org.hamcrest.Matcher` 的一个接口实现**，这个接口来自**一个独立的包 `hamcrest.jar`**

> [!note] 为什么比 assertEquals 更好（必背）
> **matcher 可以对期望进行部分或精确匹配，而 `assertEquals` 等于使用完全匹配。**

> [!note] Matcher 的链式构建
> matcher 提供工具方法比如 **`is`、`either`、`or`、`not`、`hasItem`** 等。
> **Matcher 方法使用 builder 模式，以至于可以使用多个 matcher 构建一个 matcher chain。**

**`org.hamcrest.CoreMatchers` 提供的工具方法（原文列举，全部返回 matcher）**：

```
allOf, anyOf, both, either, describedAs, everyItem, is, isA, anything,
hasItem, hasItems, equalTo, any, instanceOf, not, nullValue, notNullValue,
sameInstance, theInstance, startsWith, endsWith, containsString
```

###### 1.3.5.1 比较 matcher：equalTo、is、and not

| Matcher | 行为 |
|---|---|
| **`equalTo`** | 和 `assertEquals` 类似；**如果 Matcher 不匹配，抛出 `AssertionError` 异常** |
| **`is(a)`** | 行为类似 `equalTo(a)`；**它使用一个 value(a) 并且返回 Boolean** |
| **`not`** | 使用一个 value(**a 或者另一个 matcher**) |

> [!warning] 易错点
> `not` 的参数可以是**值**也可以是**另一个 matcher**——这是它能参与链式构建的原因。
> `is` 本质是 `equalTo` 的**语法糖**（可读性包装），语义上等价。

###### 1.3.5.2 复合 matcher：either、both、anyOf、allOf、and not

| Matcher | 语义 | 通过条件 |
|---|---|---|
| **`either`** | 将**两个值**与实际值或计算值进行比较 | **任何一个匹配**则通过，否则抛 `AssertionError` |
| **`both`** | 将**两个值**与实际值或计算值进行比较 | **任何一个不匹配**就抛 `AssertionError`；**两个都匹配**则通过 |
| **`anyOf`** | 更像**有多个值的 `either`**，可比较**多个值** | **其中任何一个匹配**则通过，否则抛 `AssertionError` |
| **`allOf`** | 更像**有多个值的 `both`** | **它们中没有一个 match** 则抛 `AssertionError`（即**全部匹配**才通过） |

**`either` 的内部实现链（原文给出的源码级推导，考点）**：

```
either(Matcher)                          ← 使用一个 matcher，返回 CombinableEitherMatcher（一个 or Matcher）
  → .or(Matcher other)
     = return (new CombinableMatcher(first)).or(other)
  → = new CombinableMatcher(new AnyOf(templatedListWith(other)))
```

> [!note] 记忆锚点
> **`anyOf` / `either` = 逻辑「或」；`allOf` / `both` = 逻辑「与」。**
> 参数个数：**`either`/`both` 是两个值**；**`anyOf`/`allOf` 是多个值**。

> [!warning] 原文表述瑕疵（如实标注）
> 原文 `both` 一条写：「如果任何两个匹配，assertion 就会**错过**（应为『通过』，疑为 OCR/翻译错误，原文作『错过』）」。**按原文保留并标注疑误。**

###### 1.3.5.3 集合 matcher：hasItem、hasItems

> [!note] 核心考点
> 1. **`hasItem` 和 `hasItems` 将根据一个或多个值断言一组值。**
> 2. **`hasItem` 有两个版本**：一个是**使用一个值**，另一个是**使用一个 matcher**。
> 3. **`hasItems` 用于匹配一组值**。

| Matcher | 参数 | 用途 |
|---|---|---|
| `hasItem(value)` | 值 | 集合**包含**该值 |
| `hasItem(matcher)` | matcher | 集合**包含**满足该 matcher 的元素 |
| `hasItems(v1, v2, ...)` | 多个值 | 集合**包含**这一组值 |

###### 1.3.5.4 String matcher：startsWith、endsWith、containsString

> [!warning] 原文缺失（如实标注）
> 本节在原语料中**仅有标题，无任何正文内容**（`<<<H3|String matcher：startsWith、endsWith、containsString>>>` 下为空）。
> **原文缺此节内容**，此处不做推测补写。
> 从 `CoreMatchers` 的方法清单可知这三个 matcher 的存在与命名；**具体用法语料未给出**。

###### 1.3.5.5 Built-in matchers

> [!note] 核心考点
> **`JUnitMatchers` 是内置的 matcher，但是已经被遗弃（deprecated），现在使用 Hamcrest 的 matchers。**

> [!warning] 易错点
> 见到老代码里的 `org.junit.matchers.JUnitMatchers`（如 `JUnitMatchers.hasItem(...)`）应**迁移到 `org.hamcrest.CoreMatchers`**。

###### 1.3.5.6 创建一个定制化的 matcher

**目标**：创建一个 **`lessThanOrEqual`** matcher。六步（原文逐条，必背）：

| 步骤 | 要点 |
|---|---|
| ① | 由于必须比较两个对象，**对象必须实现 `Comparable` 接口** |
| ② | 需要继承 `Matcher` 接口，但 **Hamcrest 建议扩展 `org.hamcrest.BaseMatcher` 抽象类而不是实现 `Matcher` 接口** |
| ③ | 需要实现 **`public boolean matches(Object obj)`** 和 **`public void describeTo(Description description)`** 两个方法 |
| ④ | **使用泛型表示任何 `Comparable` 类型**；**Expected Value 是在方法构建（构造）的时候生成**；**需要比较的值是在 `assertThat()` 方法中传入，再作为 `match` 方法的参数** |
| ⑤ | 缺点：**需要 `new` 对象** → 因此**创建静态方法** |
| ⑥ | **`@Factory` 注解用于 Hamcrest**，它用 **`org.hamcrest.generator.config.XmlConfigurator`** 去查找所有注解了 `@Factory` 的 Matcher 类 |

**两个必须实现的方法的调用时机**：

| 方法 | 谁调用 | 作用 |
|---|---|---|
| **`matches(Object obj)`** | **会被 `assertThat` 调用** | **如果返回 false，则抛出 `AssertionError`** |
| **`describeTo(Description description)`** | 在 **`matches` 返回 false 时**被调用 | **用于构建描述**（失败信息） |

> [!note] 值流向（原文明确，理解关键）
> ```
> 构造时固定 ──► expected value（期望值）
> assertThat(actual, matcher) ──► actual 作为 matches(Object obj) 的 obj 参数传入
> ```
> 即：**expected 在 matcher 里，actual 从 assertThat 进来**——与 `assertEquals(expected, actual)` 的顺序**相反**，容易记混。

> [!question] 自测
> 1. 自定义 matcher 为什么要实现 `describeTo`？它什么时候被调用？
> 2. `@Factory` 注解是给谁用的？（提示：`XmlConfigurator`）
> 3. 为什么不直接实现 `Matcher` 接口？

##### 1.3.6 参数化测试

> [!note] 存在的理由
> **假设对一个方法测试会有多个不同的参数组合**，参数化测试**防止去针对每个参数组合写一个测试方法，从而减少代码**。

> [!note] 核心事实
> **`Parameterized` 是一个 runner，它用于 `@RunWith` 中。**

###### 1.3.6.1 Parameterized constructors

**原文给出的搭建步骤（按顺序）**：

1. **增加测试类**
2. **增加方法为测试创建参数集合**（不同的输入参数）—— 该方法**应该返回 `Collection<Object[]>`**，而且**必须加上 `@Parameters` 注解**
3. **增加构造函数** —— `Parameterized` 会**遍历上面方法提供的数据集并依次传递给 constructor 构造函数**

**数据映射规则（考点）**：

| 数据集 `Object[]` 中的位置 | 对应构造函数形参 |
|---|---|
| 第 1 个值 | **input** |
| 第 2 个值 | **expected** |

**运行机制**：传递需要被验证的数值 `number`（`number` 就是该测试类的**实例变量**），
**runner 会根据数据集的多少创建相应的测试对象（本例 7 个）执行测试**。

> [!warning] 易错点（本节唯一给出的"反直觉"结论）
> **如果数据集为空，则测试不会失败，而是什么都没发生。**
> 即：**空数据集 ≠ 测试失败**，它静默地什么都不跑——CI 上会显示"绿"，但实际上零覆盖。这是很危险的假阳性。

> [!note] 数量关系
> 数据集有 **7** 组 → runner 创建 **7 个测试对象** → 执行 **7 次**测试。

> [!question] 自测
> 1. `@Parameters` 方法的返回类型是什么？
> 2. 数据集为空时会发生什么？（重点！）
> 3. `Object[]` 的第 1、第 2 个值分别对应什么？

###### 1.3.6.2 使用 parameterized methods

> [!note] 核心考点
> 假设**删除了构造函数**：**由于反射机制，在运行时会报错**。
> **JUnit 提供了 `@Parameter(value = index)` 去遍历数据集并设置值到成员变量。**
> **`index` 表示 `Object[]` 中的 index。**

| 方案 | 注入方式 | 风险 |
|---|---|---|
| 构造函数注入（§1.3.6.1） | 按 `Object[]` 顺序映射到构造形参 | 参数多时签名长 |
| **`@Parameter(value = index)`** | **直接注入成员变量** | **index 写错不会编译报错，运行期才错位** |

> [!warning] 易错点
> `@Parameter(value = 0)` / `(value = 1)` 与 `Object[]` 的下标**必须手工对齐**，编译器无法帮你检查。

###### 1.3.6.3 使用名称

> [!note] 问题
> 上面的 test **只使用 index 作为名称**，**如果测试失败，不太好找到/辨别失败测试用例**。

> [!note] 解决方案
> **为了在 parameterized 测试中辨别一个单独的测试用例，名称是需要的。**
> **可使用 placeholder 在 `@Parameters` 注解上，在运行时会替换**；**它的名称就是 index 和参数名组成**。

```java
// 语料未给出确切的 name 模板串，仅给出机制：
@Parameters(name = "{index}: ...")   // placeholder 在运行时被替换
public static Collection<Object[]> data() { ... }
```

> [!info] 原文缺失
> 语料**未给出 `@Parameters(name = "...")` 的具体模板字符串示例**（只说明"由 index 和参数名组成"）。**原文缺具体示例**，此处不编造。

##### 1.3.7 使用 timeouts

> [!note] 核心考点
> **JUnit 测试提供对于测试运行的超时参数** —— 即 `@Test(timeout = <毫秒>)`。

> [!warning] 两种 timeout 的对比（联系 §1.3.9.1）

| 方式 | 作用范围 | 写法 |
|---|---|---|
| **`@Test(timeout = n)`** | **只对该方法** | **需要对每个方法都写** |
| **`Timeout` Rule** | **应用于所有测试方法** | 一个字段搞定（见 §1.3.9.1） |

> [!info] 原文缺失
> 本节语料**未给出 timeout 示例代码与具体数值**，仅一句说明。**原文缺示例代码。**

##### 1.3.8 Junit Theory

> [!abstract] 本节主线
> **Theory 解决的是"有限的例子无法描述清楚代码行为"的问题**——用**参数集（理论上是无限个参数）**对代码行为做**概括性的总的陈述**，这些陈述叫**理论（Theory）**。

> [!note] 为什么要 Theory（原文论证，必背）
> **只用一些具体有限的例子来表达程序的行为意图往往不够。**
> 有很多代码行为**可以很容易而且精确地用语言来描述，却很难用一些简单的例子来表达清楚**——
> 因为它们**需要大量的甚至无限的具体例子才可以达到被描述清楚的目的**，而且**有时有限的例子根本不能覆盖所有的代码行为**。

**Theory vs Parameterized（对照表，考点）**：

| 维度 | Parameterized | **Theory** |
|---|---|---|
| 相似点 | 可以在 test case 外指定测试数据 | **同左**（都可在 test case 外指定测试数据） |
| 数据存放 | **定义为成员变量** | `@DataPoint` / `@DataPoints` 静态变量 |
| 对类的污染 | **污染了测试用例** | 较轻（静态数据点 + 参数化方法） |
| 参数传递 | **需要被注解**的构造函数或成员变量，**让类不容易理解** | 方法参数直接注入 |
| 外置数据 | **测试数据不能外置** | 可用 `@ParameterSuppliedBy` 外置（§1.3.8.1） |

> [!warning] Parameterized 的三个缺点（原文列举，必背）
> 1. **Parameterized 将数据定义为成员变量，这种方式污染了测试用例**
> 2. **参数传递给单独的构造函数或者成员变量的是需要被注解的，这让类不容易理解**
> 3. **测试数据不能外置**

**Theory 的搭建步骤（原文 ①-⑥，逐个记）**：

| 步骤 | 要点 |
|---|---|
| ① | **创建一个可以运行 Theory 的运行器** —— **其他运行器都无法运行**（即必须使用 `Theories.class` runner） |
| ② | 只写运行器**不定义任何 theory** 就跑，会抛出 **`java.lang.Exception: No runnable methods`** 异常（**因为没有 theory 被定义**） |
| ③ | **创建一个 public 静态变量并加入 `@DataPoint` 注解**。此时执行测试**什么都不会发生**；但**如果一个注解了 `@Theory` 的方法使用了一个参数，且参数类型和 `@DataPoint` 注解的匹配，那么变量就会被传递给 theory 在执行期间** |
| ④ | **创建另一个静态 `@DataPoint`** —— **所有注解 `@DataPoint` 的变量都会被传递给 `@Theory` 注解的方法** |
| ⑤ | 假设将上面的方法**修改为两个参数** → **会对所有组合进行测试** |
| ⑥ | `@DataPoints` 注解用于**提供一组数据**；**下面的数据组合就是 $3^2 = 9$ 种** |

> [!note] 组合数量计算（考点）
> 若两个参数各有 **3 个**数据点，Theory 会对**笛卡尔积**全组合测试：
> $$3 \times 3 = 3^2 = 9 \text{ 种组合}$$

> [!warning] 易错点：`@DataPoint` 的匹配靠**类型**，不是靠名字
> 原文第 ③ 条明确：**参数类型和 `@DataPoint` 注解的匹配**才会传递。
> 如果两个 `@DataPoint` 是**不同类型**，它们会分别注入到对应类型的形参；如果**同类型多个**，则**逐个**传。

###### 1.3.8.1 外部数据使用 @ParameterSuppliedBy 和 ParameterSupplier

> [!note] 解决什么
> Parameterized 的「**测试数据不能外置**」这一缺点 → 用 **`ParameterSupplier`** 把数据来源彻底外置。

**原文给出的 6 步**：

| 步骤 | 要点 |
|---|---|
| 1 | **创建一个业务类**，它会被测试 |
| 2 | **创建一个 Theory** |
| 3 | **`ParameterSupplier` 提供测试数据，它是一个抽象类**，有如下抽象方法 |
| 4 | **创建一个 `NumberSupplier` 去支持不同类的数值类型：`float`、`int`、`double`、`long` 等** |
| 5 | **更改 theory 去增加两个 Number 类型参数，增加一个 theory 方法**（执行结果） |
| 6 | **修改测试方法，加入测试逻辑** |

> [!note] `PotentialAssignment`（核心概念）
> **`PotentialAssignment` 是一个抽象类，Theory 使用它提供测试数据去测试方法**，
> **它有一个静态工厂方法 `forValue` 用于创建 `PotentialAssignment` 实例**。

> [!warning] 原文笔误
> 本节标题原文写作「**`ParamterSupplier`**」（少了 `e`），正确为 **`ParameterSupplier`**。**按原文保留并标注笔误。**

> [!info] 原文缺失
> 本节 6 个步骤**均未包含代码**（语料只保留了步骤文字与"执行结果"字样）。**原文缺全部示例代码**，此处不补写。

##### 1.3.9 使用 Junit Rule

> [!note] 核心定位（一句话，必背）
> **Rules 允许非常灵活地增加或重新定义每个测试方法的行为。**
> **Rules 就像 **AOP**。**

> [!tip] 理解要点
> Rule = **把「每个测试都要写的样板代码」抽成一个字段**，在测试方法**外围**织入（before/after 语义）。
> 一个 Rule 字段即可作用于**该类所有测试方法**——这正是它优于「每个方法手写 `@Before`/`@After`」的地方。

###### 1.3.9.1 timeout rule

> [!note] 核心考点
> 1. **Timeout rule 应用于所有测试方法**；**之前**的做法是**对每个方法使用 `@Test(timeout = 10)`**。
> 2. 原文示例：**当运行这个测试用例时，会在 20 毫秒后超时，timeout 会应用于所有测试方法**。

| 对比 | 写法 | 范围 |
|---|---|---|
| 之前 | `@Test(timeout = 10)` | 单个方法 |
| **Rule** | `@Rule public Timeout timeout = new Timeout(20);`（单位毫秒） | **所有测试方法** |

> [!info] 原文缺失
> 语料**未给出 Timeout Rule 的具体声明代码**，仅描述「20 毫秒后超时」。**原文缺示例代码。**

###### 1.3.9.2 ExpectedException rule

> [!note] 解决什么
> **它允许你 assert 一些期望的 exception type 和 exception message。**
>
> 原文举例的场景：你的代码**可能会抛出一个 generic exception（`IllegalStateException`）对所有失败条件**，
> **但是你可以 assert 这个 generic exception 的错误消息** —— 从而区分"同样是 `IllegalStateException`，但失败原因不同"。

| 对比 | 写法 | 能断言什么 |
|---|---|---|
| 之前 | **`@Test(expected = Exception class)`** | **只有类型** |
| **Rule** | **`expect(...)` 设置期望的 exception；`expectMessage(...)` 设置期望的异常 message** | **类型 + 消息** |

> [!warning] 易错点
> **如果 message 或者 exception 不符合 rule 的期望，则抛出测试失败。**
> `ExpectedException` 是 **`public` 字段 + `@Rule`**（不能是 static，`@Rule` 作用于实例）。

###### 1.3.9.3 TemporaryFolder rule

> [!note] 核心考点
> **`TemporaryFolder` rule 允许在测试期间创建的文件和文件夹，保证在测试方法结束后被删除（无论测试成功或失败）。**

> [!tip] 价值
> 把「`@Before` 建目录 + `@After` 删目录」的样板代码，压缩成一个字段声明；且**保证失败时也清理**（`@After` 写法容易在断言失败路径上漏清理）。

###### 1.3.9.4 ErrorCollector rule（原文写作 ErrorController）

> [!note] 核心考点
> **`ErrorCollector` rule 允许继续执行测试，即使第一个问题被发现。**
> 原文示例结论：**上面的代码中，没有一个测试会通过，但是测试仍然继续执行完毕。**

> [!warning] 原文笔误（显式标注）
> 本节标题原文写作「**`ErrorController` Rule**」，而正文内容与 JUnit 实际 API 均指向 **`ErrorCollector`**。
> **此处按原文保留标题原文，并标注其疑为 `ErrorCollector` 的笔误。**

> [!note] 与常规断言的差别
> 常规 `assertEquals` 失败会**立即中断**测试方法；`ErrorCollector` 把错误**收集**起来，方法跑完后一次性报出**所有**问题。
> 适合"一次跑完收集全部校验错误"的场景（如批量字段校验）。

###### 1.3.9.5 Verifier rule（原文写作 Verifer）

> [!note] 核心考点
> 1. **`Verifier` 是 `ErrorCollector` 的基类。**
> 2. **它可以在 verification 失败的条件下，将一个通过的测试转换为失败的测试。**
> 3. **`verify()` 方法在每个 `@Test` 方法执行后执行**；**如果 verify 方法定义了任何 assert 并且该 assert 失败，那么测试就会被标记为失败**。

| Rule | 关系 | 作用 |
|---|---|---|
| **`Verifier`** | **基类** | 在 `@Test` **之后**执行 `verify()`，可把"通过"翻转为"失败" |
| `ErrorCollector` | **子类**（继承 Verifier） | 收集多个错误，**不中断**执行 |

> [!warning] 原文笔误
> 本节标题原文写作「**`Verifer` rule**」（少了 `i`），正确为 **`Verifier`**。**按原文保留并标注笔误。**

###### 1.3.9.6 TestWatcher rule

> [!note] 核心考点
> 1. **`TestWatcher` 是所有 rule 的基类。**
> 2. **它用于记录 test 动作而不修改 test。**
> 3. 用法：**通过 `TestWatcher` 去监听每次 test 方法的执行，收集失败或者成功实例，在 `@AfterClass()` 上打印。**

> [!warning] 与 Verifier 的关系（原文两处表述需对照）
> - §1.3.9.5 说：**`Verifier` 是 `ErrorCollector` 的基类**
> - §1.3.9.6 说：**`TestWatcher` 是所有 rule 的基类**
>
> 这两句在**不同维度**上成立（`TestWatcher` 是更上层的基类，`Verifier` 是 `ErrorCollector` 的直接基类），
> **原文未给出完整继承链，此处如实标注原文表述，不代为补全继承关系图。**

> [!note] 定位
> `TestWatcher` = **只读监听**（记录 succeeded / failed / skipped / starting / finished），**不改变测试结果**。典型用途：**生成测试报告**。

###### 1.3.9.7 TestName rule

> [!note] 核心考点
> 1. **`TestName` rule 使用当前的测试 name，可用在测试方法中。**
> 2. **`TestName` rule 联合 `TestWatcher` rule 将当前的 Test 结果转换为一个 unit testing report。**

> [!tip] 组合用法
> `TestName` 提供"当前测试叫什么" + `TestWatcher` 提供"当前测试是成功还是失败" → 二者合一即可**自建测试报告**，无需依赖构建工具的报告。

###### 1.3.9.8 处理外部 resource

> [!note] 解决什么
> **之前**，当需要**在测试中创建一些临时文件目录**时，**需要在 `@Before` 中创建它们，在 `@After` 方法中销毁它们**。
> **`ExternalResource` 通过类似 AOP 的形式，让创建和销毁工作更加专注。**

**三步（原文）**：

| 步骤 | 要点 |
|---|---|
| 1 | **这个类代表一个外部 resource** |
| 2 | **下面的代码创建一个 `ExternalResource`** —— **覆盖了 `ExternalResource` 的 `before` 和 `after` 方法** |
| 3 | **`before` 用于启动 resource，`after` 用于关闭 resource** |

| 方法 | 语义 |
|---|---|
| **`before()`** | **启动 resource** |
| **`after()`** | **关闭 resource** |

> [!note] 对比小结
> `TemporaryFolder`（§1.3.9.3）是 `ExternalResource` 的**现成实现**（专管临时目录）；
> 自定义 `ExternalResource` 则是**通用模板**——可用来管理数据库连接、嵌入式服务器、临时队列等任何"开/关"型资源。

> [!info] 原文缺失
> 本节末尾标注「上面测试用例的输出是」，但**输出内容在语料中缺失**。**原文缺示例输出。**

> [!question] 自测（第 1 章 Rule 家族总复习）
> 1. 想让一个超时时间作用于**所有**测试方法，用哪个 Rule？之前怎么做？
> 2. 想断言异常的**消息**，用哪个 Rule？`@Test(expected=...)` 为什么不行？
> 3. 想在测试后自动清理临时文件，用哪个 Rule？它保证什么？
> 4. 想一次收集多个断言错误而不中断，用哪个 Rule？它的基类是谁？
> 5. `Verifier` 的作用是什么？`verify()` 什么时候执行？
> 6. 想生成自己的测试报告，组合哪两个 Rule？
> 7. `ExternalResource` 的两个方法分别做什么？与 `TemporaryFolder` 什么关系？

---

### 第 3 章 Test Doubles（测试替身）（p—）

> [!abstract] 本章主线
> 五种**测试替身（Test Double）**的区分，核心是**两件事**：
> 1. **它「返回」什么**（有没有预设输出）
> 2. **它「记录」什么**（能不能事后验证调用）
>
> 从 **Dummy（什么都不做）→ Stub（给输出）→ Fake（真能跑的简化实现）→ Mock（给输出 + 记录）→ Spy（记录为主）**，职责逐步变重。

> [!tip] 复习建议
> 本章只有 761 字，但**五者的区分是面试与代码评审的高频考点**。
> 记忆口诀：**Dummy 占位、Stub 给值、Fake 能跑、Mock 给值+验证、Spy 只记录。**

> [!warning] 原文缺失说明
> 本章语料仅 761 字，**所有代码示例在抽取时均丢失**（原文多处标注「eg：」「业务代码」「下面这个 DAO」但代码为空）。
> 下面对每种替身的**文字定义与 ATM 案例**做完整提炼，**代码部分如实标注「原文缺示例代码」**。

#### 3.1 Dummy

> [!note] 定义（原文原话要点）
> **Dummy 对象被传递，避免 NPE（NullPointerException）对一些必输的参数，但是它实际上什么也不做。**

| 维度 | 说明 |
|---|---|
| **存在目的** | **占位置** —— 满足方法签名的必填参数，避免传 `null` 导致 NPE |
| **行为** | **什么也不做**（方法体为空 / 返回值全默认） |
| **是否被断言** | ❌ 不会有人去验证 Dummy 的调用 |

> [!tip] 判断标准
> 如果一个对象**只是为了让代码能编译、能跑起来**，且**测试根本不关心它做了什么** → 它就是 Dummy。

> [!warning] 易错点
> Dummy ≠ `null`。传 `null` 会在被测代码里触发 NPE；Dummy 是一个**真实实例**（哪怕是 `new Xxx()` 或空实现），让调用链不中断。

#### 3.2 Stub

> [!note] 定义（两条，必背）
> 1. **一个 stub 输出一些间接的结果（indirect output）给调用者。**
> 2. **Stub 可能只会在被调用时记录一些信息，例如方法被调用的次数等。**

> [!note] ATM 案例（原文给出的完整例子，重点）
> 场景：**假设需要测试 ATM 机失败的情况，由于没有一个 ATM，因此需要创建一个 stub。**
>
> 机制：**当 `dispense()` 被调用，`AlwaysFailingDispenserStub` 就会抛出异常。**
> 用途：**它可以用于测试交易行为当硬件不可用时。**

| 要素 | 内容 |
|---|---|
| 类名 | **`AlwaysFailingDispenserStub`** |
| 触发方法 | **`dispense()`** |
| 行为 | **抛出异常** |
| 测试目的 | **验证硬件不可用时 ATM 的交易行为**（回滚？提示错误？） |

> [!note] 为什么这叫「间接输出」
> `dispense()` 的返回值/异常**不是被测方法的返回值**，而是被测方法**在过程中向外部发出的动作**（出钞）——这就是**间接输出（indirect output）**。
> Stub 的作用就是**把这个不可控的外部动作替换成可控的**（这里让它必然失败）。

> [!warning] 易错点：Stub 一般不用来做断言
> 原文说 Stub「**可能**记录调用次数」——是"可能"，不是职责。
> **用 Stub 的返回值/异常来驱动被测逻辑**才是它的本分；**要验证调用行为，请用 Mock / Spy**。

#### 3.3 Fake

> [!note] 定义
> **Fake 对象用于工作实现（working implementation）；**
> **大部分情况下，Fake 对象扩展于（继承/派生自）原始对象。**

> [!note] 原文案例（DAO + JDBC 模板）
> 场景：某个类**不能直接测试，因为需要 `getSimpleJdbcTemplate()`**。
> 做法：**通过覆盖（override）这个方法创建一个 Fake 对象，通过返回一个 jdbcTemplate 去做。**

| 判断 | 结论 |
|---|---|
| 这个 DAO 能用于生产环境吗？ | ❌ **不能** —— **因为 jdbcTemplate 是 Mock 的** |
| 它有完整功能吗？ | ✅ **它有所有 `AddressDAO` 的功能** |
| 所以能干什么？ | ✅ **可用于测试** |
| 最适合什么场景？ | **Fake 对象非常适合用于遗留代码（legacy code）** |

> [!note] Fake vs Stub/Mock 的分水岭（必背）
> **Fake 是真的能跑的实现**（有业务逻辑，只是用了简化/内存版的依赖），
> 而 Stub / Mock 是**假的、只按预设返回**。
> 典型 Fake：**内存版 DAO（HashMap 当数据库）**、**H2 内存数据库**、**内嵌 Redis**、**Fake 邮件服务器**。

> [!warning] 易错点
> Fake **有行为**，所以**测试可能因为 Fake 自身的 bug 而失败**——这是 Fake 相对 Mock 的代价。
> 好处是：**Fake 更接近真实，能测出集成层面的问题**，且**在遗留代码里改动最小**（只需覆盖一个 `getXxx()` 方法）。

> [!info] 原文缺失
> 原文「假设有个类」与「下面这个 DAO」处的**代码均缺失**。**原文缺示例代码。**

#### 3.4 Mock

> [!note] 定义（两条，必背）
> 1. **一个测试用例期望一个值从一个 mock 对象中**；**在执行期间，一个 mock 对象返回一个期望的结果**。
> 2. **同时，Mock 对象也可以记录被调用次数。**

> [!note] Mock 与 Stub 的区别（本章最关键的对照）

| | **Stub** | **Mock** |
|---|---|---|
| 给不给预设输出 | ✅ 给 | ✅ 给 |
| 记不记录调用 | 只是「**可能**」记录（如次数） | ✅ **记录**（次数、参数、顺序） |
| 测试怎么用 | **驱动**被测逻辑走某个分支 | **驱动 + 断言**（`verify`） |
| 断言对象 | 断言**被测方法的返回值** | **还要断言被测方法与依赖的交互** |

> [!note] 原文线索
> 本节提到「**使用 Mock 重写 ATM 的例子**」——即把 §3.2 的 `AlwaysFailingDispenserStub` 改写成 Mock 版本，
> 除了让它抛异常，**还要验证 `dispense()` 确实被调用了**（以及调用次数）。
> **该重写代码在语料中缺失，原文缺示例代码。**

> [!question] 自测
> 什么情况下该用 Stub 而不是 Mock？（提示：只关心返回值、不关心交互时）

#### 3.5 Spy

> [!note] 定义
> 1. **Spy 是一个 Mock / Stub 的变体，但是除了仅仅设置期望值外，spy 还记录调用。**
> 2. 原文举例（三步场景）：
>    - **业务代码**：当测试 `print` 方法时，**需要知道是否 `printer.print` 被调用，但是 printer 没有该功能**
>    - **创建一个 Printer 的 Spy**
>    - **创建一个 Fake 对象去实现 `SecurityService`，让它的 `canAccess` 返回 `true`**
>    - **下面的代码就是验证 `ResourceAdapter` 的行为**

| 角色 | 替身类型 | 作用 |
|---|---|---|
| **Printer** | **Spy** | **记录 `printer.print` 是否被调用**（printer 本身没有这个功能） |
| **`SecurityService`** | **Fake** | **实现 `canAccess` 返回 `true`**（绕过权限） |
| **`ResourceAdapter`** | **被测对象（SUT）** | 验证它的行为 |

> [!note] Spy 与 Mock 的细微差别（考点）
> **Spy 通常包装一个真实对象**（默认走真实实现，只对被 stub 的方法返回预设值），
> **Mock 则是全假的**（未打桩的方法全返回默认值 `null`/`0`/`false`）。
> 所以：**想"大部分走真实逻辑、只偷看某个调用" → Spy；想"完全隔离依赖" → Mock。**

> [!warning] 易错点
> Spy 走**真实方法**，可能产生真实副作用（发请求、写文件）。用 Spy 前确认被包装对象的真实方法**安全**。

> [!info] 原文缺失
> 本节「eg：」「业务代码」「创建一个 Printer 的 Spy」「下面的代码就是验证...」处的**代码全部缺失**。**原文缺示例代码。**

#### 3.6 五种 Test Double 速查表（本章收尾，必背）

| 替身 | 是否提供输出 | 是否有真实实现 | 是否记录调用 | 典型用途 | 原文例子 |
|---|---|---|---|---|---|
| **Dummy** | ❌ 什么也不做 | ❌ | ❌ | **占位防 NPE**（必输参数） | 必输参数填位 |
| **Stub** | ✅ 预设输出/异常 | ❌ | 可能（如次数） | **驱动被测逻辑走分支** | `AlwaysFailingDispenserStub` |
| **Fake** | ✅ 真实计算 | ✅ **简化版真实现** | ❌ | **替代重依赖（DB/IO）**；**遗留代码** | 覆盖 `getSimpleJdbcTemplate()` 的 DAO |
| **Mock** | ✅ 预设输出 | ❌ | ✅ **记录次数/参数** | **驱动 + 验证交互** | 重写 ATM 例子 |
| **Spy** | 默认走真实，可打桩 | ✅ 包装真实对象 | ✅ **记录调用** | **验证"某方法是否被调用"** | `Printer` Spy + `SecurityService` Fake |

> [!note] 一句话记忆链
> **Dummy 只占位 → Stub 给值 → Fake 能跑 → Mock 给值且验证 → Spy 主要为了记录。**
> 越往右，**与被测代码的交互被观察得越彻底**；也越容易**把测试和实现细节绑死**。

> [!question] 自测（第 3 章）
> 1. Dummy 和 `null` 有什么区别？它的唯一目的是什么？
> 2. `AlwaysFailingDispenserStub` 在 `dispense()` 被调用时做什么？它要测什么场景？
> 3. 什么叫「间接输出」？Stub 提供的算不算间接输出？
> 4. 为什么用 Fake 实现的 DAO 不能用于生产环境？
> 5. Fake 最适合什么场景？为什么？
> 6. Mock 相对 Stub 多了什么能力？
> 7. Spy 与 Mock 在实现上的根本差别是什么？
> 8. 原文章节里 Printer / SecurityService / ResourceAdapter 分别是什么角色？
> 9. 五种替身中，哪一种是「有真实实现但用了简化依赖」？
> 10. 本章标注了几处「原文缺示例代码」？

---

### 第 4 章 Mockito（p—）

> [!abstract] 本章主线
> 一条完整的 Mockito 技能链：
> **为什么 mock（隔离慢依赖）→ 单元测试四原则 → 造 mock → 打桩（stub）→ 验证（verify）→ 参数匹配 → 抛异常 → 连续调用 → Answer 回调 → Spy → void 方法 → ArgumentCaptor → 调用顺序 → 默认返回值 → reset → 注解 → inline stubbing → 鉴定 mock/spy → BDD 风格。**

> [!tip] 复习建议
> 本章是全集最实用的一章。重点记三张表：
> **① Mockito 不能 mock 的对象清单**（§4.3.1）、**② 内置 Argument Matcher 清单**（§4.3.4）、**③ verify 次数 API 语义**（§4.3.3.2）。

#### 4.1 为什么需要 Mockito

> [!note] 核心前提
> **Unit test 需要提供快速的 feedback，而不是运行很长时间。**

**Unit test 花费很长时间的原因（原文列举，必背）**：

| 慢的原因 |
|---|
| **和 DB 交互** |
| **下载文件** |
| **发送邮件** |
| **执行 I/O** |

> [!warning] 关键判断（不是不测，而是换个地方测）
> 原文明确：**这部分确实需要测试，但是属于 **集成测试**（integration test）的部分**；
> **Unit test 中需要 Mock 它们。**
>
> 即：**慢依赖不是"不用测"，而是"不该在单元测试里测"**——把它 mock 掉，交给集成测试去覆盖真实链路。

#### 4.2 Unit testing 的原则

> [!note] 四条原则（原文标题即考点，必背）

| # | 原则名 | 具体要求 |
|---|---|---|
| 1 | **Effortless execution** | **测试用例以及测试方法之间不要有依赖** |
| 2 | **Trouble-free setup and run** | **Unit test 不应该要求一个 DB connection 或者 Internet connection** |
| 3 | **Effortless execution** | **Unit test 需要在任何机器都能运行** |
| 4 | **Formula 1 execution** | **一个测试方法的运行时间不应该超过一秒钟** |

> [!warning] 原文编号瑕疵（如实标注）
> 第 1 条与第 3 条**同名**（都叫 `Effortless execution`），但内容不同：
> 第 1 条讲**用例之间无依赖**，第 3 条讲**任何机器都能跑**。**此处按原文保留两条同名条目，标注重复。**

> [!note] 四条原则与 §4.1 的呼应
> 原则 2（不依赖 DB/网络）+ 原则 3（任何机器可跑）+ 原则 4（< 1 秒）**共同推出**：**慢依赖必须被 mock**。
> 原则 1（无依赖）与第 1 章 §1.2.2「@Test 执行顺序不保证」**互为因果**。

> [!question] 自测
> 1. 单元测试单方法耗时上限是多少秒？
> 2. 哪条原则直接要求"不能连数据库"？
> 3. 慢依赖（DB/网络/邮件/IO）应该彻底不测吗？应该在哪测？

#### 4.3 Mocking

> [!note] 贯穿本章的示例领域（原文设定）
> **构建一个股票经纪人模拟程序**：该程序**监控市场静态数据，根据这些数据可执行买入 / 卖出 / 持有**。

**Domain 对象（四个，必背）**：

| 对象 | 职责 | 外部依赖 |
|---|---|---|
| **`Stock`** | **代表一个股票** | — |
| **`MarketWatcher`** | **监控股票市场信息** | **需要连接 internet 获取信息** |
| **`Portfolio`** | **代表用户持有的股票数据**（如股票数量、价格详情等） | **需要连接数据库** |
| **`StockBroker`** | **使用上述对象进行决策**：买入 / 卖出 / 持有 | 依赖上面三者 |

> [!note] 为什么这个例子选得好
> `MarketWatcher` 要联网、`Portfolio` 要连库 —— 都是 §4.1 列出的**慢依赖**。
> 要单测 `StockBroker` 的决策逻辑，**必须 mock 掉这两个**，这正是 Mockito 的典型战场。

> [!warning] 原文编号缺失（如实标注）
> 原文在本节写作「1、构建一个股票经纪人模拟程序……」接着直接跳到「**3**、domain 对象如下」，**缺少第 2 点**。**原文缺第 2 点内容，不补写。**

##### 4.3.1 Mocking objects

> [!note] 三种创建 mock 的方式

| 方式 | 写法 | 备注 |
|---|---|---|
| ① **静态方法 `mock()`** | `Mockito.mock(Xxx.class)`，或**使用静态导入 `mock` 方法** → `mock(Xxx.class)` | 最直接 |
| ② **`@Mock` 注解** | 字段上标 `@Mock` | **需要额外初始化**（见下） |
| ③ **inline stubbing** | 一行代码创建 mock + stub | 见 §4.3.15 |

> [!warning] 易错点：`@Mock` 必须初始化
> **为了使用 `@Mock`，需要在测试方法前调用 `MockitoAnnotations.initMocks(this)`，或者使用 `MockitoJUnitRunner` 作为 JUnit 的运行器。**
>
> 否则 `@Mock` 字段为 **`null`** → `NullPointerException`。
> （`initMocks` 通常放在 `@Before` 方法里；用 Runner 则对应第 1 章 §1.2.5 的 `@RunWith` 机制。）

> [!note] 核心考点：Mockito **不能** mock 的对象（清单，必背）
>
> ```
> final classes
> final methods
> enums
> static methods
> private methods
> the hashCode() and equals() methods
> anonymous classes
> primitive types
> ```

| 不能 mock 的 | 说明 / 绕法 |
|---|---|
| `final` 类 / `final` 方法 | 无法生成子类覆写（需 mockito-inline / 去掉 final） |
| `enum` | 枚举本身是 final 且实例固定 |
| `static` 方法 | 需 PowerMock / Mockito 3.4+ inline mockStatic |
| `private` 方法 | 无法覆写（应改测公有方法，或用反射直测——见 [[单元测试]] 笔记 §5.1） |
| **`hashCode()` / `equals()`** | **Mockito 自己实现，无法被 stub** |
| 匿名类 | 无可用类型句柄 |
| 基本类型（`int`/`boolean`…） | **只能 mock 对象类型**；基本类型用匹配器 `anyInt()` 等 |

> [!warning] 易错点：`hashCode()` / `equals()` 不可 mock
> 因为 Mockito 内部**依赖这两个方法做参数比对**（判断"这次调用的参数是否等于打桩时记录的参数"）。
> 若允许 stub 它们，Mockito 自身的参数匹配机制就会崩。

##### 4.3.2 Stubbing 方法

> [!note] 核心考点
> **Mockito 支持 stub 方法，并且允许我们去放一个给定的值当一个 specific 方法被调用，通过使用 `Mockito.when()` 和 `thenReturn()`。**

**语义拆解（原文解释，逐句记）**：

| 部分 | 含义 |
|---|---|
| **`when`** | **表示一个触发条件** —— 当被触发时，什么时候 stub |
| **`thenReturn(...)` 等后续方法** | **表示 stub 需要做什么当被触发** |
| **整体** | **用于自定义 Mockito 对象的行为：在 xxx 条件下会返回 xxx** |

```java
// 典型形态（语料未给出该示例，按原文语义还原骨架）
when(marketWatcher.getQuote("AAPL")).thenReturn(1000.0);
```

> [!info] 原文缺失
> 本节语料**未包含具体示例代码**（原文「2、when 表示一个触发条件……」后无代码）。**原文缺示例代码。**

> [!question] 自测
> `when(...)` 里的那段代码在实际运行时真的被执行了吗？（提示：它是在"录制"调用，不是真调用）

##### 4.3.3 Verifying 方法

###### 4.3.3.1 为什么需要使用 verify

> [!note] 核心考点（一句话，必背）
> **Mockito 不会自动 verify 所有的 stubbed 调用，因此 `verify` 是负责验证的函数。**
> **`verify` 接受的参数是一个被 mock 的对象，表示验证其是否执行了后面的方法。**

> [!warning] 易错点（反直觉）
> **打桩（stub）≠ 验证（verify）**。
> 你写了 `when(x.get()).thenReturn(1)`，**如果 `get()` 从未被调用，测试依然会通过**——
> Mockito **不会**因为你打了桩就要求它必须被调用。要断言"它确实被调用了"，**必须显式 `verify`**。

###### 4.3.3.2 Verifying in depth

> [!note] 核心考点：`Times`
> **`verify()` 方法有一个版本可以设置 `Times`**。
> **`Times` 是一个 Mockito 框架类，在 `org.mockito.internal.verification` 包下，它使用 `wantedNumberOfInvocations` 作为参数。**

| 传入的 `wantedNumberOfInvocations` | 行为 |
|---|---|
| **0** | **表示方法不会在测试期间被调用** |
| **负数** | **抛出 `org.mockito.exceptions.base.MockitoException`** |
| 正整数 N | 期望恰好调用 N 次 |

> [!note] 与 verify 联合使用的方法（原文指出有一组，未列全名）

| API（Mockito 标准） | 语义 |
|---|---|
| `times(n)` | 恰好 n 次 |
| `never()` | 0 次（等价于 `times(0)`） |
| `atLeastOnce()` | 至少 1 次 |
| `atLeast(n)` | 至少 n 次 |
| `atMost(n)` | 最多 n 次 |
| `only()` | 只调用过这一个方法 |

> [!info] 原文缺失
> 原文「3、如下方法与 verify 联合使用」处**代码缺失**，**未列出具体方法名**。**原文缺示例代码**（上表为标准 Mockito API，非原文列举，仅作复习关联）。

###### 4.3.3.3 Verifying 0 次和没有一次交互

> [!note] 两个 API 的精确语义（极易混淆，必背对照表）

| API | 语义 | 通过条件 |
|---|---|---|
| **`verifyZeroInteractions(Object... mocks)`** | **验证是否没有交互在这些 mock 对象上** | **如果没有调用参数 mock 对象上的方法，则测试通过** |
| **`verifyNoMoreInteractions(Object... mocks)`** | **检查是否有给定的 mock 对象没有被调用** | **如果没有（未被调用）则测试通过，否则失败** |

> [!warning] 易错点：两者的本质区别
> - **`verifyZeroInteractions`**：**零交互** —— 这个 mock **从头到尾一个方法都没被调用过**。
> - **`verifyNoMoreInteractions`**：**无"更多"交互** —— 已 verify 过的调用之外，**不能还有未验证的调用**（用来抓"多余的副作用调用"）。
>
> 原文示例结论：**以下测试会失败，因为 mock 对象的 `sell` 方法被调用。**

> [!question] 自测
> 想断言"这个 mock 完全没被碰过"用哪个？想断言"除了我已验证的调用，没有别的调用"用哪个？

##### 4.3.4 argument matcher

> [!note] 核心考点：三条
> 1. **`ArgumentMatcher` 是一个 Hamcrest Matcher，带有 `describeTo()` 方法；它继承 `org.hamcrest.BaseMatcher`。**
> 2. **`Matcher.argThat(Matcher)` 和 `verify()` 方法联合使用，用于验证一个方法是否以指定的参数调用。**
> 3. **Mock 对象返回期望的值，但如果需要根据不同的参数返回不同的值，那么 `ArgumentMatcher` 就会有用。**

> [!note] 参数匹配的默认值行为（原文明确，考点）
> 假设打桩后，**只有在 Mock 对象的 `getValue()` 的参数为 1 时，才会返回 expected 的值**；
> **否则会对不同类型返回它们的默认值**：
> - `getValue()` 返回类型是 **`Boolean`** → 返回 **`false`**
> - 返回类型是 **object** → 返回 **`null`**

> [!note] Mockito 内置 Matcher 清单（原文列举，必背）
>
> ```
> anyInt()            anyDouble()       anyString()
> anyList()           anyCollection()
> isA(java.lang.Class<T> clazz)
> any(java.lang.Class<T> clazz)
> eq(T)  /  eq(primitive value)
> ```

> [!note] 原文给出的一个具体用法
> **表示 `compareTo()` 方法参数是 `Todo.class` 时，返回值为 `0`。**

> [!info] 原文缺失
> 本节「假设下面的代码」处**代码缺失**。**原文缺示例代码。**

###### 4.3.4.1 ArgumentMatcher class

> [!note] 三条要点
> 1. **`ArgumentMatcher` 是一个允许创建定制化参数的匹配器。它是一个 Hamcrest matcher，带有 `describeTo()` 方法。**
> 2. **使用 `Matchers.argThat(org.hamcrest.Matcher)` 方法，传递一个 Hamcrest matcher。**
> 3. 原文案例：假设要 mock 一个方法 **`MarketWatcher.getQuote(String stock)`**，逻辑是：
>    - **方法参数 stock 是 blue chip stock（蓝筹股）类型 → 方法返回 `$1000.00`**
>    - **否则返回 `$5.00`**
>    - **对于其他返回 `$5.00` 类型的股票，matcher 是……**

| 输入 | 返回值 |
|---|---|
| **blue chip stock（蓝筹股）** | **`$1000.00`** |
| 其他股票 | **`$5.00`** |

> [!info] 原文缺失
> 「对于其他返回 $5.00 类型的股票，matcher 是……」与「测试方法」处的**代码均缺失**。**原文缺示例代码。**

> [!question] 自测
> 自定义 ArgumentMatcher 需要实现哪个方法？用哪个 API 把它塞进 `verify`/`when`？

##### 4.3.5 Throwing exceptions

> [!note] 核心考点
> **Mockito 提供 API 去 raise 一个 error 在测试期间，该 API 是 `thenThrow(Throwable)`。**
> **这个 API 抛出一个异常当 stubb 方法被调用。**

```java
// 原文语义：该方法表示当 getAvgPrice() 被调用时，会抛出一个异常
when(portfolio.getAvgPrice()).thenThrow(new RuntimeException());
```

> [!warning] 易错点：void 方法不能用 `when().thenThrow()`
> **当一个方法没有返回值时，使用如下语法**（改用 `doThrow`）：
> ```java
> // 原文：Buy 方法是 void，stub 它会抛出异常
> doThrow(new RuntimeException()).when(broker).buy(stock);
> ```
> 原因：`when(...)` 的括号里**必须是一个表达式**，而 void 方法调用不是表达式（无法作为语句参数）。

| 方法类型 | 抛异常写法 |
|---|---|
| 有返回值 | `when(mock.method()).thenThrow(...)` |
| **void** | **`doThrow(...).when(mock).method()`** |

> [!info] 原文缺失
> 本节两处代码**均缺失**。**原文缺示例代码。**

##### 4.3.6 Stubbing consecutive calls（连续调用）

> [!note] 适用场景（原文列举两条）
> 1. **调用一个 stubbed 方法在一个循环中，当你需要不同的结果对不同的调用**
> 2. **当你需要一个调用去抛出一个异常，但是对其他调用返回一个正常值**

> [!note] 两种写法（考点）

| 写法 | 语义 |
|---|---|
| **`thenReturn(obj1, obj2)`** | **假设传递两个参数：第一个参数就是第一次调用的返回值，其他所有调用的返回值就使用第二个参数** |
| **链式调用** | **对每次调用的返回结果进行 stub**（`thenReturn(a).thenReturn(b).thenThrow(...)`） |

> [!warning] 易错点：可变参数的"粘滞"语义
> `thenReturn(a, b)` 中 **`b` 会被用于第 2 次及之后的所有调用**（最后一次指定的值会一直沿用），**不是用完就回默认值**。

> [!note] 典型形态
> ```java
> // 第一次抛异常，后续返回正常值（对应原文场景 2）
> when(marketWatcher.getQuote(anyString()))
>     .thenThrow(new RuntimeException())
>     .thenReturn(1000.0);
> ```

> [!info] 原文缺失
> 本节**未给出示例代码**。**原文缺示例代码。**

##### 4.3.7 Stubbing with an Answer

> [!note] 核心概念：`Answer` 是一个回调
> **当一个 mock 对象的 stubb 方法被调用时，`Answer` 接口的 `answer(InvocationOnMock invocation)` 方法被回调，该方法返回实际的对象。**

**语法（两种等价写法）**：

```java
when(mock.someMethod()).thenAnswer(new Answer() { ... });
when(mock.someMethod()).then(answer);
```

**`Answer` 接口定义要点**：
- 接口方法：**`answer(InvocationOnMock invocation)`**
- **`InvocationOnMock` 对象可以返回传递给 stubb 方法的参数，或者返回 mock 对象**

| `InvocationOnMock` 能拿到什么 | 用途 |
|---|---|
| **传递给 stub 方法的参数** | 按参数动态计算返回值 |
| **mock 对象本身** | 需要引用 mock 自身时使用 |

> [!note] 原文案例（股票价格求和，三步）
> 1. **将 `stockMap` 作为实例变量存储每个 `Stock`**
> 2. **将新的 `Stock` 加入到 `stockMap` 中**
> 3. **用于计算所有 Stock 价格总和**
> 4. **Test**

> [!tip] 与第 4.3.6 的区别
> **连续调用**（§4.3.6）是**按调用次序**返回不同值；**`Answer`** 是**按输入参数**动态计算返回值。
> 后者更适合"参数 → 结果"是函数关系的场景（与 [[单元测试]] 笔记 §2.3 的映射方案是同一思路）。

> [!info] 原文缺失
> 本节 4 个步骤下的**代码全部缺失**。**原文缺示例代码。**

##### 4.3.8 Spying objects

> [!note] 核心考点（原文定义，必背）
> **一个 Mockito spy 对象允许我们使用真实的对象代替 mock 一些方法的对象。**

> [!note] 为什么需要它（原文给出的场景，重点）
> **这种特性方便测试遗留代码 —— 一些新的代码方法需要调用遗留代码方法。**
> **因此在测试这些新代码方法时，需要使用 spy 对象去 stub 这些无法测试的依赖代码方法。**

| 场景要素 | 说明 |
|---|---|
| 处境 | 新代码方法 **调用了遗留代码方法** |
| 问题 | 遗留方法**无法测试**（依赖重、不可控） |
| 解法 | **用 spy 包装真实对象，只 stub 那些遗留方法**，其余走真实实现 |

> [!note] 与第 3 章 §3.5 呼应
> Spy = **包装真实对象**，默认走真实实现，只对被 stub 的方法返回预设值。
> Mock = **全假**，未打桩的方法返回默认值（`null` / `0` / `false`）。

> [!warning] 易错点（联系 §4.3.9）
> 在 **spy 上用 `when(spy.get(0)).thenReturn(...)` 会真的先执行一次 `get(0)`**，可能产生副作用（见 §4.3.9 第 5 点的 `ArrayIndexOutOfBounds` 例子）。
> **在 spy 上打桩应优先用 `doReturn()`。**

##### 4.3.9 Stubbing void 方法

> [!note] 核心考点：四个 API 支持 stub void 方法
>
> ```
> doNothing()          doReturn()
> doThrow()            doCallRealMethod()
> ```

| API | 语义 |
|---|---|
| **`doNothing()`** | **默认什么也不做** |
| **`doThrow()`** | 让 void 方法抛异常（见 §4.3.5） |
| **`doCallRealMethod()`** | **用于当你在 mock 或者 spy 对象上调用一个方法的真实实现** |
| **`doReturn()`** | **stub 一个方法并设置期望的返回值** |

> [!note] `doNothing()` 的进阶用法（原文明确）
> **假如需要 stub 一个连续的调用在 void 方法上：**
> **第一次抛出异常，接下来什么也不做，后面通过 `doAnswer()` 执行业务逻辑。**

```java
doThrow(new RuntimeException())
  .doNothing()
  .doAnswer(invocation -> { /* 执行业务逻辑 */ return null; })
  .when(mock).someVoidMethod();
```

> [!warning] 易错点（本章最重要的考点之一）：`doReturn()` vs `when-thenReturn`
>
> **`doReturn()` 用于 `when(mock).thenReturn(return)` 无法被使用时。**

| 对比 | `when(mock.x()).thenReturn(v)` | **`doReturn(v).when(mock).x()`** |
|---|---|---|
| 可读性 | ✅ **更可读** | ❌ 稍差 |
| **类型安全** | ✅ **`thenReturn` 方法在编译时检查返回类型** | ❌ **`doReturn()` 方法不是一个安全类型**（编译期不检查） |
| void 方法 | ❌ 不支持 | ✅ **支持** |
| spy 对象 | ❌ **会先真实调用一次**（有副作用） | ✅ **不会真实调用** |

> [!warning] 原文给出的真实翻车案例（必背）
> **在一个 spy 对象上调用真实的方法使用 `thenReturn()` 时会有副作用**：
> ```java
> // 原文例子：当调用 spy.get(0) 时，会抛出 ArrayIndexOutOfBounds 错误
> // 解决：使用 doReturn() 替代
> when(spy.get(0)).thenReturn("foo");   // ❌ 会真的执行 get(0) → 抛 IndexOutOfBounds
> doReturn("foo").when(spy).get(0);     // ✅ 不执行真实方法
> ```

> [!info] 原文缺失
> 「doReturn 的例子」处**代码缺失**。**原文缺示例代码。**

##### 4.3.10 ArgumentCaptor

> [!note] 存在理由（原文，必背）
> **`ArgumentCaptor` 用于验证传递给 stub 方法的参数。**
> **在某些场景中，不光要对方法的返回值和调用进行验证，同时需要验证一系列交互后所传入方法的参数** ——
> **那么我们可以用参数捕获器来捕获传入方法的参数进行验证，看它是否符合我们的要求。**

**`ArgumentCaptor` 的 API（三个，必背）**：

| API | 作用 |
|---|---|
| **`argument.capture()`** | **捕获方法参数** |
| **`argument.getValue()`** | **获取方法参数值**；**如果方法进行了多次调用，它将返回最后一个参数值** |
| **`argument.getAllValues()`** | **方法进行多次调用后，返回多个参数值** |

> [!warning] 易错点：`getValue()` 在多次调用时只给**最后一次**
> 需要断言**全部**调用的参数序列时，必须用 **`getAllValues()`**（这也是 [[单元测试]] 笔记 §4.1 的核心手法）。

> [!note] 典型用法骨架
> ```java
> ArgumentCaptor<Stock> captor = ArgumentCaptor.forClass(Stock.class);
> verify(broker).buy(captor.capture());
> assertEquals("AAPL", captor.getValue().getSymbol());
> ```

##### 4.3.11 Verifying the invocation order（验证调用顺序）

> [!note] 核心考点
> **使用 `InOrder` 去验证调用顺序。**

> [!warning] 原文给出的失败案例（考点）
> **上述调用顺序是 `getAvgPrice` → `getCurrentValue` → `getQuote` → `buy`；**
> **但是 `verify()` 是 `buy` 在 `getAvgPrice` 之前，所以上述测试用例报错。**

| 实际调用顺序 | verify 声明的顺序 | 结果 |
|---|---|---|
| `getAvgPrice` → `getCurrentValue` → `getQuote` → `buy` | **`buy` 在 `getAvgPrice` 之前** | ❌ **测试用例报错** |

```java
InOrder inOrder = inOrder(marketWatcher, portfolio, broker);
inOrder.verify(portfolio).getAvgPrice();
inOrder.verify(portfolio).getCurrentValue();
inOrder.verify(marketWatcher).getQuote(anyString());
inOrder.verify(broker).buy(any(Stock.class));
```

> [!note] 关键点
> `InOrder` **跨多个 mock** 校验顺序（`inOrder(mockA, mockB, ...)`）——这是普通 `verify` 做不到的。
> 顺序不符会**立即报错**，报的是"期望在前的方法实际在后"。

> [!info] 原文缺失
> 「eg：」与「更改后的测试用例」处**代码缺失**。**原文缺示例代码。**

##### 4.3.12 Changing the default settings

> [!note] 核心考点
> **对一些没有 stub 的 mock 方法（没有使用 when-thenReturn），Mockito 可以更改它的返回值。**

| 设置 | 行为 |
|---|---|
| **`RETURNS_DEFAULTS`** | **默认使用**；**对非 stub 方法会返回 null、false 等返回类型的默认值** |
| **`RETURNS_SMART_NULLS`** | **返回一个 `SmartNull`** |

> [!note] `RETURNS_SMART_NULLS` 的具体行为（原文列举，必背）

| 返回类型 | SmartNull 返回什么 |
|---|---|
| **`String`** | **空字符串 `""`** |
| **`int`** | **`0`** |
| **`List`** | **一个空的 List** |

> [!tip] SmartNull 的真正价值（不是"更友好"，而是"更会报错"）
> 原文明确：**另外，在堆栈中可以看到 SmartNull 的友好提示。**
> 即：默认的 `null` 会让你在**很远的地方**才吃到 `NullPointerException`；
> 而 SmartNull 返回的是**空壳对象**，一旦被使用会立刻抛出**带提示的异常**，直接告诉你是哪个未打桩的方法返回的。
> 适用于**排查"忘记打桩"**的调试期，不建议在生产测试套件里长期开启（会掩盖 null 语义）。

> [!info] 原文缺失
> 「2、以下是可更改的值：」与「3、eg：」处**内容/代码缺失**。**原文缺此内容。**

##### 4.3.13 Resetting mock objects

> [!note] 核心考点
> **`reset(T...)` 重置 mock 对象。当需要开启一个新的测试时，可以这么做。**
>
> 原文示例结论：**`reset()` 后，清除了 stub 上的 when-thenReturn 设置，则调用 `getAvgPrice` 返回 `null`。**

| 操作 | 效果 |
|---|---|
| `reset(mock)` | **清除所有 stub（when-thenReturn 设置）与调用记录** |
| reset 后调用 `getAvgPrice()` | **返回 `null`** |

> [!warning] 易错点 / 反模式（原文没说，但必须知道）
> 官方文档不推荐在测试方法**中间**用 `reset()`——它通常意味着**测试方法太长、职责不单一**。
> 正确做法是**每个测试用新的 mock**（`@Before` 里重建，或用 `@Mock` 让 Runner 每测试重建）。

##### 4.3.14 Mockito annotations

> [!note] 核心考点
> **Mockito 支持 `@Mock` 表示对一个对象的 mock。另外还支持以下三种（注解）。**

> [!warning] 原文缺失（如实标注）
> 原文「另外还支持以下三种」后**未列出这三个注解的名称**，语料在此处结束该节。
> **原文缺此内容，此处不做推测补写。**
>
> （复习关联：Mockito 常用注解族通常还包括 `@Spy`、`@Captor`、`@InjectMocks` 等，但**原文未明确给出，不作为原文结论记录**。）

> [!note] 已确证的一点
> 唯一在原文中被明确命名的注解是 **`@Mock`**（见 §4.3.1），且**必须配合 `MockitoAnnotations.initMocks(this)` 或 `MockitoJUnitRunner` 使用**。

##### 4.3.15 inline stubbing

> [!note] 核心考点（本节仅一句话）
> **使用一行代码创建 mock 以及对应的 stub。**

> [!info] 原文缺失
> 本节**未给出示例代码**，仅一句说明。**原文缺示例代码。**

##### 4.3.16 Determining mocking details

> [!note] 核心考点（本节仅一句话）
> **用于鉴定一个特定对象是 mock 对象还是 spy 对象。**

> [!info] 原文缺失
> 本节**未给出 API 名称与示例**。**原文缺此内容。**

#### 4.4 使用 Mockito 创建 BDD

> [!note] 核心定义（必背）
> 1. **`BDD = TDD + DDD + OOP`**
> 2. **在 Agile 中，business stakeholders 使用业务语言交流；Development team 使用技术语言。**
>    **BDD 提供一种通用语言，用于在各个 stakeholders 之间交流。**
> 3. **Mockito 支持这种方式使用：`given-when-then`。**

| 组成 | 含义 |
|---|---|
| **TDD** | 测试驱动开发 |
| **DDD** | 领域驱动设计 |
| **OOP** | 面向对象编程 |

> [!note] BDD 解决的问题
> **业务方说业务语言，开发说技术语言** → 沟通鸿沟。
> BDD 提供**通用语言（ubiquitous language）**，让**各个 stakeholders 之间**能对齐。

> [!warning] 原文编号重复（如实标注）
> 本节出现**两个「2、」**：一个讲 Agile/BDD 通用语言，一个讲「JBehave 的基本实践」。**按原文保留并标注编号重复。**

> [!info] 原文缺失
> 「2、JBehave 的基本实践」**下无任何内容**。**原文缺此节内容。**

##### 4.4.1 BDD style

> [!note] 核心考点
> 1. **使用 `BDDMockito` 对象引入一个别名，可以让我们使用 `given()` 方法代替 `when`。**
> 2. **首先引入 `import static org.mockito.BDDMockito.*`**
> 3. **使用 `given()` 设置初始上下文**，之后方法如下……

| BDD 风格 | 传统 Mockito | 语义 |
|---|---|---|
| **`given(...)`** | **`when(...)`** | **设置初始上下文（打桩）** |
| `when(...)` | — | 执行被测动作 |
| `then(...)` / `should...` | `verify(...)` | 断言结果 |

```java
import static org.mockito.BDDMockito.*;
// given：设置初始上下文
given(portfolio.getAvgPrice()).willReturn(1000.0);
// then：验证
then(broker).should().buy(any(Stock.class));
```

> [!info] 原文缺失
> 「3、使用 `given()` 设置初始上下文，之后方法如下；」处**内容截断，后续方法清单缺失**。**原文缺此内容。**

> [!question] 自测（第 4 章总复习）
> 1. 单元测试变慢的四个原因是什么？这些依赖该彻底不测吗？
> 2. 单元测试四原则分别是什么？单方法耗时上限？
> 3. StockBroker 例子里，哪两个对象有外部依赖？分别依赖什么？
> 4. 创建 mock 有哪几种方式？`@Mock` 不初始化会怎样？
> 5. Mockito 不能 mock 的 8 类东西是什么？为什么 `equals`/`hashCode` 尤其不能 mock？
> 6. 打桩了但没被调用，测试会失败吗？为什么？
> 7. `Times` 传 0 和传负数分别会怎样？
> 8. `verifyZeroInteractions` 与 `verifyNoMoreInteractions` 的区别？
> 9. `thenReturn(a, b)` 中，`b` 会用于第几次及以后的调用？
> 10. void 方法抛异常用什么写法？为什么不能用 `when().thenThrow()`？
> 11. `doReturn()` 相对 `when-thenReturn` 的两个缺点和一个不可替代的优势分别是什么？
> 12. 在 spy 上用 `when(spy.get(0)).thenReturn(...)` 会发生什么？怎么改？
> 13. `ArgumentCaptor.getValue()` 在多次调用时返回什么？要拿全部用什么？
> 14. 验证跨多个 mock 的调用顺序用什么 API？
> 15. `RETURNS_SMART_NULLS` 对 String / int / List 分别返回什么？它的真正价值是什么？
> 16. `reset()` 之后调用已打桩的方法返回什么？
> 17. BDD 的全称组成是什么？`given()` 对应传统 Mockito 的哪个方法？

---

### 第 5 章 Unit Testing the Web Tier（p—）

> [!abstract] 本章主线
> 只有 190 字，讲一件事：**Web 层（Servlet / Controller）怎么在不启动容器的情况下单测** ——
> **用 Mockito mock 掉 `HttpServletRequest` / `HttpServletResponse`，打桩关键取值，然后 verify 结果（view name）。**

> [!warning] 语料完整性声明
> 本章语料**仅 190 字**，是全集中最短的一章，**示例代码全部缺失**，仅保留一句场景描述。
> 下面按原文能提炼的要点如实展开，**不编造代码与 API**，缺失处显式标注。

#### 5.1 Unit testing a J2EE web application

> [!note] 核心场景（原文）
> 1. **假设有一个 `DemoController`**
> 2. **Mock 这个 servlet**
> 3. **`HttpServletRequest` 和 `HttpServletResponse` 使用 Mockito 进行模拟**
> 4. **之后设置 `getServletPath()` 的 expectation（预期/打桩）**
> 5. **`verify()` 方法用于检查 view name**

**流程拆解（按原文顺序）**：

| 步骤 | 动作 | 对应 Mockito 能力 |
|---|---|---|
| ① | **Mock 这个 servlet**（`DemoController`） | `mock(...)`（§4.3.1） |
| ② | **模拟 `HttpServletRequest` / `HttpServletResponse`** | **用 Mockito mock 容器对象** |
| ③ | **设置 `getServletPath()` 的 expectation** | **`when(...).thenReturn(...)` 打桩**（§4.3.2） |
| ④ | **调用被测的 Controller 方法** | — |
| ⑤ | **`verify()` 检查 view name** | **`verify(...)` 验证交互**（§4.3.3） |

> [!note] 关键结论（本章唯一但很重要的思想）
> **`HttpServletRequest` / `HttpServletResponse` 是容器对象**，单测里**拿不到真实实例**（除非启动 Web 容器，那就变成集成测试了）。
> 解法：**用 Mockito mock 它们** → 被测 Controller 就能在**纯 JVM、无容器**环境下跑起来，
> 完全符合 §4.2 的「不要求 DB/网络连接」「任何机器都能跑」原则。

> [!tip] 打桩与验证的分工
> - **打桩（given）**：`getServletPath()` 这类**输入** —— Controller 要从 request 里读什么，就打桩什么。
> - **验证（then）**：**view name** 这类**输出/决策结果** —— Controller 返回的视图名对不对，用 `verify` 检查。

> [!warning] 原文缺失（如实标注）
> 原文「假设有一个 `DemoController`」「Mock 这个 servlet」处的**代码全部缺失**，
> 且**未给出具体 verify 的是哪个对象、view name 的具体取值**。**原文缺全部示例代码，不补写。**

> [!info] 图表索引
> 本章无图。核心结论一句话：**Web 层单测 = mock 掉容器对象（request/response）+ 打桩输入 + verify 输出（view name）。**

> [!question] 自测
> 1. 为什么单测 Web 层要 mock `HttpServletRequest` 而不是 new 一个？
> 2. `getServletPath()` 属于"打桩"还是"验证"？view name 呢？
> 3. 本章语料有多少字？标注了几处缺失？

---

### 第 10 章 BestPractice（最佳实践）（p—）

> [!abstract] 本章主线
> 两大部分：**Writing meaningful tests（8 条写好测试的准则）** + **Configuring tests（5 条配置准则）**。
> 贯穿全章的**两条元原则**：
> 1. **Unit test 是系统文档** —— 可读性、命名、是否值得测，都该按"文档"标准来要求。
> 2. **Test reliability（测试可信性）** —— **在生产代码被 broken 后，那 test 也必须失败，而不是成功**。
>    凡是会让"代码没坏但测试失败"或"代码坏了但测试还通过"的做法，全部禁止。

> [!tip] 复习建议
> 本章是**代码评审 checklist**。13 条准则建议直接抄成团队的 UT 规范。
> 特别注意 §10.2 的 5 条，**每一条都在解释"为什么会破坏 reliability"**——记住因果比记住条目更重要。

#### 10.1 Writing meaningful tests

> [!note] 三条要点（重新划定了 unit test 的边界，考点）
> 1. **Unit testing 用于测试一个方法。** 但**真实环境中，不止测试一个方法，而是测试系统的一个逻辑单元或者行为**。
> 2. **计算器 `add()` 的例子**（原文详述，必背）：
>    - 一个简单的计算机程序的 `add()` 方法，**可能将 add 逻辑根据需要相加的数值类型代理到不同的对象累加器**（比如 `double calculator` 等）。
>    - **unit test 仍然只是测试这个 `add()` 方法的行为，但是需要其他的类被引入。**
>    - **此时这个测试被称为 **集成测试**（integration test）。**
> 3. **如果一个 test 测试整个系统，那么它就不是 unit test。**

> [!warning] 易错点：unit test 与集成测试的界线（本章第一个明确判据）
> | 情况 | 归类 |
> |---|---|
> | 只测一个方法，**不涉及其他类** | **Unit test** |
> | 测一个方法的行为，但**需要引入其他真实类**（如 `double calculator`） | **集成测试** |
> | **测整个系统** | **不是 unit test** |
>
> 推论：**"是不是 unit test"不取决于你写在哪个目录、用不用 JUnit，而取决于被测范围有没有引入其他真实协作类。**

##### 10.1.1 Improving readability

> [!note] 核心要求
> **JUnit test 被用于测试逻辑单元。一个测试方法应该可以描绘一个测试的意图，以致一个 reader 可以理解：**
> - **什么正在被测试**
> - **条件**
> - **期望**

> [!note] 命名模式（原文给出了 role-based 系统的例子）
> 场景：**假设你正在为一个 role-based 系统写单元测试，系统拒绝没有权限的访问。**
> **可以使用如下模式去定义测试名**；但**如果选择其中一个，那么之后的测试也要遵循**（一致性）。
> **原文结论：下划线模式更可读。**

| 要求 | 说明 |
|---|---|
| **一致性** | 选定一种命名模式后，**之后所有测试都要遵循** |
| **可读性** | 原文明确推荐**下划线模式**（如 `should_reject_when_user_has_no_permission`） |
| **边界测试** | **对于边界测试，可以使用如下模式**（原文另有一套模式，但**具体模式串缺失**） |

> [!note] 测试类的两种命名习俗
> **一般使用两种习俗：`Test<class name>`（前缀）或 `<class name>Test`（后缀）。**
> **一些 test coverage tool 会去检查类名的后缀，因此建议使用 `<class name>Test`。**

| 习俗 | 示例 | 建议 |
|---|---|---|
| 前缀 | `TestUserService` | 不推荐 |
| **后缀** | **`UserServiceTest`** | ✅ **推荐** —— **一些 test coverage tool 会去检查类名的后缀** |

> [!info] 原文缺失
> 「可以使用如下模式去定义测试名」与「对于边界测试，可以使用如下模式」处的**具体命名模式串均缺失**。**原文缺具体模式**，仅保留"下划线模式更可读"这一结论。

> [!question] 自测
> 1. 一个测试方法名应该让读者看出哪三件事？
> 2. 测试类命名为什么建议用后缀 `XxxTest` 而不是前缀 `TestXxx`？

##### 10.1.2 Breaking everything that could possibly break

> [!note] 核心考点
> **在做单元测试时，尝试任何不同的组合输入对一个方法。**
> **但实际上现实中不可能完成** —— **可以做边界测试和路径覆盖，但是无法测试所有可能的输入。**

| 目标 | 可行性 |
|---|---|
| 测试**所有可能输入组合** | ❌ **现实中不可能完成** |
| **边界测试（boundary testing）** | ✅ 可行 |
| **路径覆盖（path coverage）** | ✅ 可行 |

> [!tip] 实践含义
> 别追求"全覆盖输入空间"，把预算花在**边界值**与**分支路径**上（联系 §10.1.4 的具体边界清单）。

##### 10.1.3 Ignoring simple test cases

> [!note] 两条理由（为什么要跳过琐碎测试）
> 1. **避免一些琐碎的简单的方法测试，比如 getter/setter。**
>    **一般情况下，unit test 是在 build 过程中运行，build 需要尽快完成**；
>    **如果加入过多琐碎的 unit test，会减缓 build 过程。**
> 2. **Unit test 可以被认为是系统文档**；**然而如果持续增加一些琐碎的测试，那么它会让文档不可读。**

| 理由 | 机制 |
|---|---|
| **拖慢 build** | UT 在 build 中运行 → 琐碎测试越多 → build 越慢 → 反馈变慢（违背 §4.2 的 Formula 1 原则） |
| **稀释文档** | UT = 系统文档 → 噪音占比上升 → 真正重要的行为被淹没 |

> [!warning] 易错点
> "跳过 getter/setter"**不等于"跳过简单逻辑"**——**有分支、有校验、有计算的简单方法依然要测**（如 `isVip()`）。
> 判断标准是**有没有行为**，不是**代码行数**。

##### 10.1.4 Verifying invalid parameters

> [!note] 核心考点（两条）
> 1. **对每一个方法测试无效的参数输入**；**无效的输入测试和边界测试可以提供一个更容易理解的 API 文档。**
> 2. **边界测试可以测试的具体项（原文列举，必背）**：
>
> ```
> null
> zero
> negative numbers
> overflow conditions
> ```

| 边界项 | 说明 |
|---|---|
| **`null`** | 空引用 |
| **`zero`** | 0 值 |
| **`negative numbers`** | 负数 |
| **`overflow conditions`** | **溢出条件**（如 `Integer.MAX_VALUE + 1`） |

> [!note] 附加价值（原文强调）
> 无效输入测试**不只是为了找 bug**，它**提供了更容易理解的 API 文档**——
> 读者看测试就知道"传 null 会怎样、传负数会怎样"。这与 §10.1.1「UT 是系统文档」一脉相承。

> [!info] 原文缺失
> 「假设有一个类」处**代码缺失**。**原文缺示例代码。**

> [!warning] 原文字符瑕疵（如实标注）
> 原文 `overflow` 中的 `fi` 为**连字字符（ﬂ，U+FB02）**，写作 `overﬂow`。**按原文保留并标注为排版连字。**

##### 10.1.5 Relying on direct testing

> [!note] 核心考点：不要"间接覆盖"就完事
> 场景：**假设有一个门面类（Facade）依赖一个工具类。**
> **测试门面类可以 cover 所有工具类方法。**
> **但是也不能只测试门面类 —— 因为门面类的实现有可能会变化，不使用该工具类。**

| 做法 | 问题 |
|---|---|
| 只测 Facade（靠它间接覆盖工具类） | ❌ **门面类的实现有可能变化，不再使用该工具类** → 工具类**失去覆盖**且**无人察觉** |
| **Facade 与工具类各写测试类** | ✅ **需要有两个测试类：`FacadeTest` 和 `StringServiceTest`** |

> [!note] 原文结论（明确）
> **需要有两个测试类 `FacadeTest` and `StringServiceTest`。**

> [!warning] 易错点：覆盖率数字会骗人
> 只测 Facade 时，**行覆盖率可能依然很高**（工具类被真实调用执行了），
> 但**一旦 Facade 换了实现，这些覆盖瞬间归零**。所以**直接测试（direct testing）**是必须的。

##### 10.1.6 Staying away from debugging

> [!note] 核心主张（原文措辞很绝对）
> 1. **一个找到 bug 的通常方式是进行 Debug —— 不要这样。**
>    **而是增加更多的 test 去破坏代码**，**这样会增加 test suite 的用例并且增强系统文档。**
> 2. **类似的，不要在代码中加入 catch 去打印堆栈，而是在测试代码中使用 `ExpectedException`。**

| 反模式 | 正确做法 |
|---|---|
| 用 Debug 找 bug | **增加更多 test 去破坏代码**（缩小范围 + 沉淀成用例） |
| **代码里 `catch` 后打印堆栈** | **测试代码中使用 `ExpectedException`**（见 §1.3.9.2） |

> [!note] 补充做法（原文第 2 条）
> **在 debug 之前，尝试创建一个 test 去重现问题并且 debug —— 这样将缩小问题范围。**

> [!tip] 理解
> "写测试重现 bug" 的价值是**双份的**：① 把问题**收敛**到最小复现；② 这个用例**永久留在套件里**防止回归。
> 而 Debug 是一次性的——**调试完不留任何资产**。

##### 10.1.7 Avoiding generic matchers

> [!note] 核心考点
> **避免使用一个通用的 matcher，而是一个精确类型的 matcher —— 在知道精确的参数类型情况下。**

> [!note] 原文案例（`StringDecorator`）
> - 场景：该类使用两个其他的类或接口；有一个 Unit test。
> - **可使用 `eq("hello!")` 代替 `anyString()`** —— **因为 `StringDecorator` 返回以 `!` 作为结尾的 string**。
> - **Test 会失败如果 `StringDecorator` 不返回以 `!` 作为结尾的 string。**

| 写法 | 通过条件 | 断言强度 |
|---|---|---|
| **`anyString()`** | 只要返回任意 String 就通过 | ❌ **弱** —— 返回 `"hello"` 也通过 |
| **`eq("hello!")`** | 必须**恰好等于** `"hello!"` | ✅ **强** —— 不以 `!` 结尾就失败 |

> [!warning] 易错点：通用 matcher 让测试"假绿"
> 用 `anyString()` 时，被测代码返回**任何**字符串测试都过 —— **断言等于没写**。
> **知道精确类型/精确值时，必须用 `eq(...)` 或精确值**。
> 这条与第 4 章/[[单元测试]] 笔记中"**打桩可用任意匹配，验证必须用真实值**"是同一原则的两面。

> [!info] 原文缺失
> 「2eg：」「该类使用两个其他的类或接口」「Unit test」处**代码缺失**。**原文缺示例代码。**

> [!warning] 原文笔误
> 原文写作「**2eg：**」（缺空格与标点），应为「2、eg：」。**按原文保留并标注。**

##### 10.1.8 Eluding debug messages

> [!note] 核心考点（与 §1.1 呼应）
> **不要在 unit test 中使用 `System.out` 等之类的打印语句。**
> **unit test 是系统文档，一个打印语句在 unit test 中不合适。**
> **如果需要打印什么，那就去写一个 test 并且 assert 它的期望值。**

| 想做的事 | 正确做法 |
|---|---|
| 打印某个值看看 | **写一个 test 并 assert 它的期望值** |
| 在 UT 里 `System.out.println` | ❌ **UT 是系统文档，打印语句不合适** |

> [!note] 与第 1 章 §1.1 的一致性
> 第 1 章给的四个危害是：**代码混淆 / 复杂度增加 / 执行时间增加 / 可读性下降**，外加**垃圾日志会隐藏真正的问题**。
> 本章给的理由是**"UT 是系统文档"**——两个角度，同一结论。

#### 10.2 Configuring tests

> [!note] 配置 test 的两条原则（必背）
> 1. **加快 unit test 的执行，以致可以得到快速的反馈**
> 2. **Test 需要可信** —— **在生产代码被 broken 后，那 test 也必须失败，而不是成功**

> [!warning] 易错点：原则 2 是最容易被忽略的
> "可信"是**双向**的：
> - 代码坏了 → 测试**必须失败**（不能假绿）
> - 代码没坏 → 测试**不能失败**（不能假红）
>
> 后面 §10.2.2（`Thread.sleep`）与 §10.2.4（静态变量）分别会破坏**后半句**。

> [!warning] 原文笔误
> 本章标题原文写作「**`Confguring tests`**」（少了 `i`），正确为 **`Configuring tests`**。**按原文保留并标注笔误。**

##### 10.2.1 Running in-memory tests

> [!note] 核心考点：明确禁止清单（必背）
> **不要在 unit test 中写关于以下行为：**
>
> ```
> HTTP requests
> look up JNDI resources
> access a database
> call SOAP-based web services
> read from the filesystem
> ```

| 禁止项 | 为什么 | 该怎么做 |
|---|---|---|
| **HTTP requests** | **不稳定也比较慢** | **放到集成测试范围，或者使用 Mockito 去 mock 它们** |
| **JNDI 查找** | 同上 | 同上 |
| **访问数据库** | 同上 | 同上 |
| **调用 SOAP web service** | 同上 | 同上 |
| **读文件系统** | 同上 | 同上 |

> [!note] 原文给出的两个理由与两条出路
> - **理由**：**这些行为不稳定也比较慢**
> - **出路**：① **它们应该在集成测试范围**；② **或者使用 Mockito 去 mock 它们**

> [!warning] 原文字符瑕疵
> 原文 `filesystem` 写作 **`flesystem`**（缺 `i`）。**按原文保留并标注。**

> [!note] 与 §4.1 呼应
> 第 4 章列举的慢依赖是：**DB 交互 / 下载文件 / 发送邮件 / 执行 I/O**；
> 本章列举的是：**HTTP / JNDI / 数据库 / SOAP / 文件系统**。
> **两处清单不同但互补**——HTTP 与 SOAP 属于"网络 I/O"，JNDI 属于"容器资源"。**复习时把两份清单合并记忆。**

##### 10.2.2 Staying away from Thread.sleep

> [!note] 核心考点
> 1. **`Thread.sleep()` 可以等待一个长时间运行的进程 —— 但是如果进程在一个缓慢的机器上运行？**
>    **那么 test 会失败，尽管 code 没有被 broken —— 这个违背了 test reliability 原则。**
> 2. **避免使用 `Thread.sleep` 在一个 unit test 中，而是使用一个 mock 对象模拟长时间运行的进程。**

| 做法 | 后果 |
|---|---|
| `Thread.sleep(1000)` 等长任务 | ❌ **在慢机器上，睡醒了进程还没跑完 → 测试失败，但代码没坏 → 违背 reliability** |
| **用 mock 对象模拟长时间运行的进程** | ✅ 不依赖真实耗时，结果确定 |

> [!warning] 易错点：这是典型的 **flaky test（不稳定测试）** 来源
> `Thread.sleep` 把**机器性能**引入了测试断言 —— 同一份代码在 CI 慢机器上红、在开发机上绿。
> 解法：用 mock 让"长任务"**立即返回**，或用 **`Awaitility`** 之类的轮询等待（原文未提及，仅作关联）。

##### 10.2.3 Keeping unit tests away from the production code

> [!note] 核心考点
> **不要将 unit test 代码 deliver 到用户** —— **测试代码需要和 production 代码区分开来。**
> **把它们放到一个独立的源代码目录结构中。**

> [!warning] 与第 1 章 §1.1 的**表面矛盾**（显式标注）
> - **第 1 章 §1.1 第 4 条**说：**「让 code 和 test 在**同一个文件夹**下，有助于 test 代码访问 protected 方法，这种方式适用于在**遗留代码**中工作」**
> - **本章 §10.2.3**说：**「把它们放到一个**独立的源代码目录结构**中」**
>
> **两处要求方向相反。此处如实标注原文矛盾，不代为调和。**
> 可行的理解（仅供参考，非原文内容）：第 1 章讲的是**遗留代码场景下的权宜做法**；本章讲的是**常规工程规范**（如 `src/main/java` vs `src/test/java`，Maven/Gradle 标准布局）。
> **注意：独立的"源代码目录"并不必然意味着不同的 package** —— 测试类仍可声明与被测类**相同的包名**从而访问 protected 成员，二者在实践中可以兼得。

##### 10.2.4 Avoiding static variables

> [!note] 核心考点（因果链，必背）
> 1. **使用 static 变量表明需要存储一些状态信息，这样导致创建了内部 test 的依赖。**
> 2. **如果改变了测试方法的执行顺序，测试可能因为状态信息的原因失败，而代码却没有 broken。**
> 3. **这个违反了 test reliability 原则。**
> 4. **因此，不要在 unit test 中使用静态变量。**

```
static 变量（共享状态）
   → 测试方法之间产生隐式依赖
      → 执行顺序一变，状态就不同
         → 代码没坏但测试失败（假红）
            → 违背 test reliability
```

> [!warning] 易错点：static 变量的危害在"顺序变化时"才暴露
> JUnit 默认顺序随机（§1.3.2）→ 静态状态被**上一个测试污染** → 结果**不可复现**。
> 这正是 §10.1.1「测试方法之间不要有依赖」（第 4 章原则 1）在**实现层面**的具体体现。

##### 10.2.5 Assuming the test execution order

> [!note] 核心考点
> **JUnit 执行测试方法的顺序是随机的，不要依赖执行顺序。**

> [!note] 三次呼应（本文内部一致性检查）
> | 出处 | 表述 |
> |---|---|
> | **§1.2.2** | **`@Test` 方法的执行顺序是不保证的** |
> | **§1.3.2** | **JUnit 默认执行 test 方法是随机的，每次执行可能都不一样**（可用 `@FixMethodOrder` 强制排序） |
> | **§10.2.5** | **JUnit 执行测试方法的顺序是随机的，不要依赖执行顺序** |
>
> 三处表述一致 → **这是全全集反复强调的红线**。

> [!question] 自测（第 10 章总复习）
> 1. 什么情况下"测一个方法"还算 unit test，什么情况下已经变成集成测试？（用 add() 的例子说明）
> 2. 测试类命名推荐前缀还是后缀？为什么？
> 3. 为什么不该给 getter/setter 写测试？两个理由分别是什么？
> 4. 边界测试要覆盖哪四类值？
> 5. 为什么不能只测 Facade 而指望间接覆盖工具类？
> 6. 找到 bug 时，原文建议不要 Debug，那该怎么做？代码里 catch 打印堆栈该怎么替代？
> 7. `anyString()` 与 `eq("hello!")` 的断言强度差在哪？
> 8. 想在 UT 里打印某个值看看，正确做法是什么？
> 9. 配置 test 的两条原则是什么？"Test 需要可信"的准确表述是什么？
> 10. 单测中明确禁止的 5 类行为是什么？它们该去哪测？
> 11. 为什么 `Thread.sleep` 会违背 reliability？
> 12. 为什么不要在 UT 里用 static 变量？完整因果链是什么？
> 13. §10.2.3 与第 1 章 §1.1 第 4 条存在什么矛盾？

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关，覆盖第 1/3/4/5/10 章）
> **第 1 章 JUnit**
> 1. Unit testing 的定义是什么？用 `System.out` 做测试的四个危害 + 一个隐蔽危害？
> 2. 为什么把 test 与 code 放同目录有助于访问 protected 方法？适用什么场景？
> 3. JUnit 4 相对 JUnit 3 的四大变化是什么？`@BeforeClass` 为什么必须 static？
> 4. double 的 `assertEquals` 为什么过时？正确写法是什么？（写出通过条件公式）
> 5. `@Test(expected=...)` 有什么局限？
> 6. `@RunWith` 是否可继承？默认 runner 是什么？本文出现的所有 runner 有哪些？
> 7. `@Ignore` 相对"注释掉代码"的三个优势？
> 8. `@FixMethodOrder` 的三个枚举值分别是什么行为？
> 9. `Assume` 与 `Assert` 失败后果有何不同？抛什么异常？
> 10. Hamcrest `CoreMatchers` 你能默写出几个？`anyOf`/`allOf` 与 `either`/`both` 的区别？
> 11. 自定义 matcher 必须实现哪两个方法？各自何时被调用？expected 与 actual 分别从哪里来？
> 12. Parameterized 数据集为空时会怎样？（重点！）数据集 7 组会创建几个测试对象？
> 13. Theory 相对 Parameterized 解决了哪三个缺点？两个各有 3 个数据点的参数会产生几种组合？
> 14. Rule 家族：Timeout / ExpectedException / TemporaryFolder / ErrorCollector / Verifier / TestWatcher / TestName / ExternalResource 各自解决什么问题？
>
> **第 3 章 Test Doubles**
> 15. 五种测试替身的定义与区别？Dummy 与 null 的差别？Fake 为什么不能上生产？Spy 与 Mock 的差别？
> 16. `AlwaysFailingDispenserStub` 在 `dispense()` 被调用时做什么？测的是什么场景？
>
> **第 4 章 Mockito**
> 17. 单元测试变慢的四个原因？这些依赖该在哪测？
> 18. 单元测试四原则？单方法耗时上限？
> 19. Mockito 不能 mock 的 8 类对象？为什么 `equals`/`hashCode` 尤其不能？
> 20. 打桩了但没被调用，测试会失败吗？`Times` 传 0 / 传负数分别怎样？
> 21. `verifyZeroInteractions` 与 `verifyNoMoreInteractions` 的区别？
> 22. `thenReturn(a, b)` 的"粘滞"语义？void 方法抛异常的写法？
> 23. `doReturn()` 的两个缺点与一个不可替代的优势？spy 上用 `when().thenReturn()` 会怎样？
> 24. `ArgumentCaptor` 三个 API 的语义？多次调用时 `getValue()` 返回什么？
> 25. `RETURNS_SMART_NULLS` 对 String/int/List 返回什么？它的真正价值是什么？
>
> **第 5 章 Web Tier**
> 26. Web 层单测为什么要 mock `HttpServletRequest`？打桩与验证的分工是什么？
>
> **第 10 章 BestPractice**
> 27. unit test 与集成测试的界线判据是什么？"测整个系统"算什么？
> 28. 测试类命名为什么用后缀？什么工具会检查后缀？
> 29. 边界测试覆盖哪四类值？为什么无效输入测试能"提供更好的 API 文档"？
> 30. 为什么不能只测 Facade？原文要求建哪两个测试类？
> 31. 配置 test 的两条原则？`Thread.sleep` 与 static 变量分别破坏了哪一条？
> 32. 单测禁止的 5 类行为是什么？
> 33. 本文标注了哪些「原文缺失 / 原文笔误 / 原文矛盾」？（至少说出 5 处）
> 34. 哪些章节**原文缺此章**？（第 2、6、7、8、9 章）

## 相关笔记

- [[单元测试]]
- **JUnit**
- **Mockito**
- **测试替身**
- **集成测试**
- [[TDD]]
- **BDD**
- **Hamcrest**
- **ArgumentCaptor**
- **ArgumentMatcher**
- **断言**
- **Java反射**
- **AOP**
- **性能优化**（JMeter 篇）
- **测试计划**




