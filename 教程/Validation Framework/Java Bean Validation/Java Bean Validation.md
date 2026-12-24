---
title: "Java Bean Validation（JSR 380）"
source: "79deeaae4d50b249.txt"
author: ""
tags:
  - Java/校验框架
  - Java/JSR 380
  - Bean Validation
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 2719
---

# Java Bean Validation（JSR 380）

> [!abstract] 全篇主线
> 本文件覆盖 **Bean Validation** 的三篇文档：
>
> | 成员文档 | 内容 |
> |---|---|
> | **Java Bean Validation Basics** | JSR 380 / Bean Validation 2.0 是什么、依赖三件套、内置注解、编程式校验 |
> | **Validating Container Elements with Bean Validation 2.0** | 校验**容器内的元素**（List/Map/Optional），以及自定义 **ValueExtractor** |
> | **Method Constraints with Bean Validation 2.0** | 校验**方法参数 / 返回值 / 对象级联**，以及 Spring 的自动方法校验 |
>
> 一句话定位：**Java Bean Validation 是处理用户输入验证的标准**（**JSR 380** / Bean Validation 2.0）。

> [!warning] 语料说明
> 三篇均为纯文本大纲，**所有代码块（Maven 坐标、Bean 定义、校验器实现）在抽取中丢失**。
> 凡为便于复习补出的坐标 / 代码 / API，统一置于 `> [!note] 补充` 块中，不与原文混淆。

> [!warning] 原文编号异常（全部原样保留，不做重排）
> - 第二篇：**缺第 1 节**（从 `2. Collection Elements` 开始）；**缺第 4 节**（3 之后直接到 `5. Custom Container Elements`）。
> - 第三篇：**缺 `2.6`**（2.5 之后直接到 `2.7. Cascaded Validation`）。
> - 第二篇 2. 节原文写 "validattion"（多一个 t），属拼写笔误，保留并标注。

> [!tip] 复习建议
> 三条主线要分清：**① 注解放哪（字段 / 容器元素 / 方法参数 / 返回值）；② 谁来触发（手工 `Validator.validate()` vs Spring 的 `@Validated` + `MethodValidationPostProcessor`）；③ 容器元素校验为什么必须靠 ValueExtractor**。第三条最容易忘。

## 目录概览

### 第一篇：Java Bean Validation Basics

| 编号 | 小节 |
|---|---|
| 1 | 概述（JSR 380、Bean Validation 2.0） |
| 2 | JSR 380 |
| 3.1-3.3 | Dependencies（API / Hibernate Validator / EL 依赖） |
| 4 | Using Validation Annotations |
| 5.1-5.2 | Programmatic Validation（定义 Bean / 校验 Bean） |

### 第二篇：Validating Container Elements with Bean Validation 2.0

| 编号 | 小节 |
|---|---|
| 2（缺 1） | Collection Elements |
| 3 | Optional Values |
| 5（缺 4） | Custom Container Elements（ValueExtractor） |

### 第三篇：Method Constraints with Bean Validation 2.0

| 编号 | 小节 |
|---|---|
| 1 | 概述 |
| 2.1 | Single Parameter Constraints |
| 2.2 | Using Cross-Parameter Constraints |
| 2.3 | Creating Cross-Parameter Constraints |
| 2.4 | Return Value Constraints |
| 2.5 | Return Value Custom Constraints |
| 2.7（缺 2.6） | Cascaded Validation |
| 3.1 | Automatic Validation With Spring |

---

## 第一篇 Java Bean Validation Basics

### 1. 概述

- **JSR 380，Bean Validation 2.0**。
- **Java Bean Validation 是处理用户输入验证的标准**。

> [!note] 核心结论
> 关键点在"**标准**"二字：它不是某个框架的私有能力，而是 **Java 官方规范**（JSR），任何实现（Hibernate Validator 等）都符合同一套注解语义。因此在 Spring、JAX-RS、JPA 里看到的 `@NotNull` 都是**同一个 `@NotNull`**。

### 2. JSR 380

原文要点：

1. **JSR 380 是一个用于 bean 验证的 Java API 规范**。
2. **它是 Java SE 和 Java EE 的一部分**。
3. **需要在 Java 8 以上使用**。

> [!note] 核心考点：版本与运行要求
> | 项 | 说明 |
> |---|---|
> | 规范名 | **JSR 380 = Bean Validation 2.0** |
> | 归一级别 | 同时属于 **Java SE** 与 **Java EE**（Jakarta EE） |
> | **Java 版本要求** | **Java 8 及以上** |
> | 典型新特性（相对 1.1） | **容器元素校验**（如 `List<@NotBlank String>`）、**`Optional` 支持**、方法校验增强 → 正好对应第二、三篇 |

> [!warning] 易错点：包名迁移
> 从 **Jakarta EE 9** 起，包名由 `javax.validation.*` 变为 **`jakarta.validation.*`**。
> 看到 `javax.validation.ConstraintViolationException`（第三篇 3.1 原文写法）就知道是 **Java EE 8 / BV 2.0 时代**的坐标；迁移到 Spring Boot 3 必须换成 `jakarta.*`。

### 3. Dependencies

#### 3.1 Validation API

- **`validation-api` 包含标准校验 API**。

> [!note] 补充
> ```xml
> <dependency>
>     <groupId>javax.validation</groupId>
>     <artifactId>validation-api</artifactId>
>     <version>2.0.1.Final</version>
> </dependency>
> ```
> 只有 API、**没有实现**，单独引入无法真正校验（需 3.2）。

#### 3.2 Validation API Reference Implementation

- **Hibernate Validator 是一个 `validation-api` 的实现**。

> [!note] 核心结论：API / 实现分离
> | 角色 | artifact | 是否必须 |
> |---|---|---|
> | **规范 API** | `validation-api` | 必须（编译期） |
> | **参考实现 RI** | **`hibernate-validator`** | **必须**（运行期真正干活的） |
>
> ```xml
> <dependency>
>     <groupId>org.hibernate.validator</groupId>
>     <artifactId>hibernate-validator</artifactId>
>     <version>6.2.5.Final</version>
> </dependency>
> ```
> 这正是 **SPI** 式思维的又一处体现：**面向 API 编程，运行时由实现提供能力**。

#### 3.3 Expression Language Dependencies

- **JSR 380 支持变量插值（variable interpolation）**，**允许在消息中存在表达式**。
- **这种方式需要如下 jar 包支持，否则运行时会报错**（具体坐标丢失）。

> [!note] 核心考点：消息里的 `${}` / `{}` 需要 EL
> ```java
> @Size(min = 2, max = 10, message = "姓名长度必须在 {min} 到 {max} 之间")
> private String name;
> ```
> - `{min}` / `{max}` 是**注解属性插值**；
> - `${validatedValue}`、`${...}` 表达式、以及更复杂的 EL 表达式则需要 **Expression Language（EL）** 引擎支持。
>
> **典型报错**：缺 EL 依赖会在运行（解析 message）时抛出 EL 相关异常。因此需要额外引入 EL API + 实现（如 `jakarta.el` + `glassfish/expressly` 的 EL 实现）。

> [!warning] 易错点
> 开发环境（如 Tomcat 自带 EL）正常、**独立 Java SE 程序里报错**，是缺少 EL 依赖的经典症状——因为 3.4 的实战（Weld 式 SE 启动）没有容器提供 EL。

### 4. Using Validation Annotations

原文要点：

1. **下面所有的校验都是 JSR 标准校验**（内置注解清单丢失）。
2. **一些注解有额外的属性**，**但 `message` 属性是一个通用属性**，**它用于在校验失败时的消息**。
3. **一些其他的 JSR 校验注解**（清单丢失）。
4. **校验注解也可以用于集合的元素中**，**此时，任何加入到该 list 中的元素都会被校验**。
5. **也支持 Java 8 的 `Optional`**。

> [!note] 核心考点：注解默认值 vs 通用属性
> | 类别 | 例子 | 说明 |
> |---|---|---|
> | **通用属性**（所有约束都有） | **`message`**（失败消息）、`groups`（分组）、`payload` | `message` 是每个约束都支持的属性，用于定制失败提示 |
> | **各注解特有属性** | `@Size(min, max)`、`@Min(value)`、`@Pattern(regexp)` | 只有特定注解才有 |
> | **最常见的位置** | 字段 / getter / 方法参数 / 返回值 / **类型参数（容器元素）** | 见第二、三篇 |

> [!note] 补充：内置约束速查（JSR 标准）
> | 注解 | 校验内容 | 常用于 |
> |---|---|---|
> | `@NotNull` | 不为 null | 所有类型 |
> | `@NotEmpty` | 不为 null 且**非空**（字符串非 `""`，集合非 empty） | String / Collection / Map / Array |
> | `@NotBlank` | 字符串不为 null 且**trim 后非空** | String |
> | `@Size(min, max)` | 长度/大小在区间内 | String / Collection / Map / Array |
> | `@Min` / `@Max` | 数值下/上限 | Number |
> | `@DecimalMin` / `@DecimalMax` | 小数/大数值（字符串形式） | BigDecimal 等 |
> | `@Positive` / `@Negative`（BV 2.0 新增） | 正数 / 负数 | Number |
> | `@Pattern(regexp)` | 正则匹配 | String |
> | `@Email` | 邮箱格式 | String |
> | `@Past` / `@Future` | 过去 / 未来的日期 | 日期时间 |
> | `@Valid` | **级联校验**（见第三篇 2.7） | 对象引用 |

> [!note] 关键结论（本小节最后两条是第二篇的引子）
> - **集合元素**：`List<@NotBlank String>` —— 约束写在**类型参数**上，任何被加入该 list 的元素都会被校验；
> - **Optional**：支持把约束应用到 `Optional` 包裹的值上。
> 注意：**`@NotNull` 与 `@NotEmpty`/`@NotBlank` 的区别**（null vs 空）是最常考的 trio。

### 5. Programmatic Validation

- **手动校验 Bean**（即不依赖 Spring/Web，自己在代码里调用）。

#### 5.1 Defining the Bean

- **为了校验 Bean，首先必须有一个 `Validator`（原文写作 `Validator` 方法）**，**它从 `ValidatorFactory` 构建**。

> [!note] 补充
> ```java
> ValidatorFactory factory = Validation.buildDefaultValidatorFactory();
> Validator validator = factory.getValidator();     // ① 得到 Validator
> ```
> ```java
> public class User {
>     @NotNull(message = "姓名不能为空")
>     private String name;
>     @Min(value = 18, message = "年龄需不小于 18")
>     private int age;
>     // getters/setters
> }
> ```
> **`ValidatorFactory` 创建成本高、线程安全，应复用**；`Validator` 同样线程安全。

#### 5.2 Validate the Bean

原文要点：

1. **使用 `Validator` 的 `validate(XXX)` 方法校验**，**其参数是 Bean**，**返回值是一组校验结果**。
2. **通过如下方法得到校验消息**（代码块丢失）。

> [!note] 补充：标准三步
> ```java
> User user = new User(null, 15);
> Set<ConstraintViolation<User>> violations = validator.validate(user);   // ② 校验
>
> assertFalse(violations.isEmpty());
> for (ConstraintViolation<User> v : violations) {
>     System.out.println(v.getPropertyPath() + " " + v.getMessage());     // ③ 取消息
> }
> ```
> | API | 作用 |
> |---|---|
> | `validator.validate(bean)` | 校验整个对象，返回 `Set<ConstraintViolation<T>>` |
> | `validateProperty(bean, "age")` | 只校验某个属性 |
> | `validateValue(User.class, "age", 15)` | 不建对象，直接校验某个值 |
> | `v.getPropertyPath()` / `v.getMessage()` / `v.getInvalidValue()` | 取路径 / 消息 / 实际值 |
>
> **返回值为空集合 = 校验通过**（不是返回 boolean）。

> [!warning] 易错点
> `validate()` **返回 Set 而非布尔**：写成 `if (validator.validate(user))` 会编译失败；正确是 `violations.isEmpty()`。

---

## 第二篇 Validating Container Elements with Bean Validation 2.0

> [!tip] 本篇定位
> **Bean Validation 2.0 的标志性新特性**：约束不再只能放在字段上，而是可以放进**类型参数**（`List<@Email String>`），实现对**容器里每个元素**的校验。
> 本篇编号不完整：**缺 1，且缺 4（3 之后直接到 5）**。

### 2. Collection Elements（本篇缺第 1 节）

原文要点：

1. **可以把 validation 注解加入到 `java.util.Iterable`、`java.util.List` 和 `java.util.Map` 的元素中**（原文拼写为 "validattion"，多一个 t）。
2. 示例：**表示 List 元素不能为空**；**该注解用于元素，而不是整个 List**；**如果 List 为空，则不会进行校验**。
3. **可以为 key 和 value 都加上注解**。

> [!warning] 原文笔误标注
> 本节首句原文写 "**validattion** 注解"，应为 "validation"。保留原文不改。

> [!note] 核心考点（必背）：容器元素 vs 容器本身
> ```java
> // ① 约束加在"元素"上 → 检查每个元素是否为 null
> List<@NotNull String> names;
>
> // ② 约束加在"容器"上 → 检查容器本身是否有值
> @NotEmpty List<String> names2;
> ```
> | 写法 | 校验对象 | List 为空时 |
> |---|---|---|
> | `List<@NotNull String>` | **每个元素** | **不校验**（没有元素可校验，因此通过） |
> | `@NotEmpty List<String>` | **容器本身** | **校验失败** |
>
> ⇒ **原文那句"如果 List 为空，则不会进行校验"是理解这套机制的关键**：容器内没元素，元素级约束自然无从触发。这在语义上与 SQL 的 "空集的 ∀ 恒真" 一致。
>
> Map 的 key / value 可分别加：
> ```java
> Map<@NotBlank String, @Valid Profile> profiles;   // key 与 value 各自约束
> ```

### 3. Optional Values

原文要点：

1. **将 Validation 约束注解用于 `Optional`**。
2. **假设 `age < 18`，会产生错误**。
3. **假设 `age` 为空（empty），`Optional` 值不会被校验**。

> [!note] 核心结论
> ```java
> Optional<@Min(18) Integer> age;      // 约束作用于 Optional 里包的值
> ```
> | Optional 状态 | 是否触发校验 |
> |---|---|
> | `Optional.of(15)`（age < 18） | **产生违规**（age 必须 ≥ 18） |
> | `Optional.empty()` | **不校验**（里面没有值） |
> | `Optional.of(20)` | 通过 |
>
> 这与 2. 节 List 的语义完全一致：**容器为空 → 元素约束不生效**。
> 若想连"`Optional` 本身不能为空"也约束，需要**再叠加**一个容器级注解（如 `@NotNull Optional<...>`）。

> [!warning] 易错点
> 以为 `Optional<@NotBlank String>` 能防止 `Optional.empty()` 通过——不能。**要禁止空值必须再加 `@NotNull`**。

### 5. Custom Container Elements（本篇缺第 4 节）

原文要点（自定义容器 = 自定义 **ValueExtractor**）：

1. **可以自定义 value extractors，用于从容器中抽取值进行校验**。
2. 示例：**假设有一个类**（如 `Profile`，字段 `companyName`）；**我们想将其加入 `Customer` 类中，并注解上 `@NotBlank` 表示其变量 `companyName` 不能为空**；**此时需要使用一个 value extractor 去决定校验逻辑作用在 `Profile` 的 `companyName` 上，而不是 `Profile` 本身**。
3. **`ProfileValueExtractor` 实现 `ValueExtractor` 并且覆盖 `extractValue()` 方法**；**并且需要通过 `@ExtractedValue` 注解声明需要 extract 的值的类型**。
4. **另外，需要使用 `@UnwrapByDefault` 注解表明校验应该应用于被 unwrapped 的类中，而不是 container 中**。
5. **最后，通过 SPI 注入该类**：**在 `META-INF/services` 下加入一个文件，名称为 `javax.validation.valueextraction.ValueExtractor`**，**文件内容为**（实现类全限定名，丢失）。
6. 最后有**测试**（代码块丢失）。

> [!note] 核心考点：ValueExtractor 的四要素
> | 要素 | 说明 |
> |---|---|
> | **实现接口** | `ValueExtractor<T>`，覆写 **`extractValue(T originalValue, ValueReceiver receiver)`** |
> | **`@ExtractedValue`** | 标记在类型参数上，**声明"要抽取的值的类型"**（如 `ValueExtractor<Profile>` 时标记 `Profile`） |
> | **`@UnwrapByDefault`** | 打在 **extractor 类**上：表示"默认情况下，写在容器类型上的约束应作用于**被解包出来的值**，而不是容器本身" |
> | **SPI 注册** | `META-INF/services/javax.validation.valueextraction.ValueExtractor`，内容为实现类全限定名 |
>
> ```java
> @UnwrapByDefault                                   // ③ 默认解包
> public class ProfileValueExtractor
>         implements ValueExtractor<@ExtractedValue ? extends Profile> {  // ② 声明抽取类型
>
>     @Override
>     public void extractValue(Profile originalValue, ValueReceiver receiver) {  // ① 覆写
>         receiver.value(null, originalValue.getCompanyName());  // 把真正要校验的值交给接收器
>     }
> }
> ```
> 注册文件（这就是 **SPI** 机制）：
> ```
> # src/main/resources/META-INF/services/javax.validation.valueextraction.ValueExtractor
> com.example.ProfileValueExtractor
> ```
> 用法：`@NotBlank Profile profile;` —— 由于 `@UnwrapByDefault`，约束实际作用在 `profile.getCompanyName()` 上。

> [!question] 自测
> 为什么要 `@UnwrapByDefault`？（因为没有它时，`@NotBlank Profile` 会被解释为"校验 Profile 这个对象本身"，而 Profile 不是 CharSequence，会报约束不适配的错。）

> [!warning] 易错点
> 忘记 SPI 注册 → 自定义容器的元素校验**静默失效**（extractor 找不到，约束被忽略或报错）。这是第二篇最容易丢的一步。

---

## 第三篇 Method Constraints with Bean Validation 2.0

### 1. 概述

- **定义方法校验**（即对方法参数/返回值施加约束）。

> [!note] 结论
> Bean Validation 不只校字段，还能校 **方法的输入**（前置条件）与**输出**（后置条件）。好处是把"契约"写在签名上，**由框架自动执行**。

### 2. Declaration of Method Constraints

#### 2.1 Single Parameter Constraints

- **可以直接在方法参数前加入校验注解**。

> [!note] 补充
> ```java
> public void createUser(@NotNull String name, @Min(18) int age) { ... }
> ```
> 注意：**参数前还可以加 `@Valid` 做级联**（见 2.7）。

#### 2.2 Using Cross-Parameter Constraints

原文要点：

1. **有些情况下，可能需要在一次校验中校验多个参数**；例如**两个参数值，其中一个不能大于另一个**。
2. **此时可使用自定义的 cross-parameter 校验**；**它定义在方法或者构造器/类上**（原文为"方法或者类上"）。
3. 示例：**假设有一个方法 `createReservation()`，其参数是两个日期类型**，**需要保证 begin 是在未来，并且 end 是在 begin 之后**。

> [!note] 核心结论
> Cross-parameter（跨参数）约束解决的是**参数之间的关系**，单参数约束无能为力。
> ```java
> @ConsistentDateParameters               // 标注在方法（或构造器）上，一次性拿到全部参数
> public void createReservation(LocalDate begin, LocalDate end) { ... }
> ```
> 语义要点：**begin 必须在未来；end 必须在 begin 之后**。这需要同时看到两个参数才能判断。

#### 2.3 Creating Cross-Parameter Constraints

原文要点：

1. **为了实现 `@ConsistentDateParameters` 校验，需要定义一个 `@ConsistentDateParameters` 注解**。
2. **该注解有三个必输（必填）属性**（属性清单丢失）。
3. **定义 validator**。
4. **`isValid()` 做实际的校验逻辑**。
5. **在类上的注解 `@SupportedValidationTarget(ValidationTarget.PARAMETERS)` 是必须的**，原因是：**虽然 `@ConsistentDateParameters` 注解是用于方法上，但实际上它是对方法参数进行校验**，因此需要用以上注解说明。

> [!note] 核心考点：自定义约束三件套 + 一个关键声明
> ```java
> // ① 约束注解（含 message / groups / payload 三个必填属性——这正是原文所说"三个必输属性"）
> @Constraint(validatedBy = ConsistentDateParametersValidator.class)
> @Target({ METHOD, CONSTRUCTOR, ANNOTATION_TYPE })
> @Retention(RUNTIME)
> public @interface ConsistentDateParameters {
>     String message() default "日期参数不一致";
>     Class<?>[] groups() default {};
>     Class<? extends Payload>[] payload() default {};
> }
>
> // ② 校验器
> @SupportedValidationTarget(ValidationTarget.PARAMETERS)   // ③ 必须！
> public class ConsistentDateParametersValidator
>         implements ConstraintValidator<ConsistentDateParameters, Object[]> {
>     @Override
>     public boolean isValid(Object[] params, ConstraintValidatorContext ctx) {
>         LocalDate begin = (LocalDate) params[0];
>         LocalDate end   = (LocalDate) params[1];
>         return begin.isAfter(LocalDate.now()) && end.isAfter(begin);
>     }
> }
> ```
> **为什么必须 `@SupportedValidationTarget(ValidationTarget.PARAMETERS)`？**（本节最核心的解释）
> - 注解表面上写在**方法**上，看起来像是"校验方法的返回值"；
> - 但它真正的目标是**方法的参数数组 `Object[]`**；
> - 不加这个声明，容器会按"返回值校验"处理 → **类型不匹配/不生效**。
> ⇒ 用这一行明确告诉容器："我是参数校验器，请给我 `Object[]`。"

> [!warning] 易错点
> 忘了 `@SupportedValidationTarget` 或写成了 `ANNOTATED_ELEMENT`，会导致约束**从不触发**——这是自定义 cross-parameter 约束最常见的静默失败。

#### 2.4 Return Value Constraints

- **有些时候需要校验一个方法返回值**；示例：**使用内置 constraint**。

> [!note] 补充
> ```java
> @NotNull
> @Valid                     // 需要级联时再加
> public Reservation createReservation(...) { ... }
> ```
> 与 2.3 的对照：**这里不需要** `@SupportedValidationTarget`，因为默认目标就是返回值。

#### 2.5 Return Value Custom Constraints

- **使用自定义校验定义复杂校验逻辑**。
- **为了实现 `@ValidReservation`，首先定义它的注解定义**；**定义 Validator 类**（代码块丢失）。

> [!note] 核心结论
> 与 2.3 的流程相同（注解 + `ConstraintValidator`），但**目标是返回值**，因而：
> - 注解 `@Target` 可以是 `METHOD`；
> - **`isValid` 的第二个参数就是返回值本身**（不是 `Object[]`）；
> - **不需要** `@SupportedValidationTarget`。
>
> ```java
> public class ValidReservationValidator
>         implements ConstraintValidator<ValidReservation, Reservation> {
>     @Override
>     public boolean isValid(Reservation value, ConstraintValidatorContext ctx) {
>         return value != null && value.getEnd().isAfter(value.getBegin()) && ...;
>     }
> }
> ```

#### 2.7 Cascaded Validation（原文缺 2.6）

原文要点：

1. **可以使用 `@Valid` 注解校验两个相关联的对象**。
2. 示例：**该类有一个 `Customer` 类型属性，用 `@Valid` 注解表示校验 `Customer` 中所有属性**。
3. **也可使用到参数和返回值上**。

> [!note] 核心考点：`@Valid` = 级联开关
> ```java
> public class Order {
>     @NotNull private String id;
>     @Valid private Customer customer;     // ① 字段：连 customer 内部的约束一起校验
> }
>
> public void checkout(@Valid Customer customer) { ... }   // ② 参数
> @Valid public Customer loadCustomer() { ... }            // ③ 返回值
> ```
> **没有 `@Valid`，被引用的对象内部的约束不会被触发**——这是最常见的"明明加了 `@NotBlank` 却没校验"的原因。

> [!warning] 易错点 / 死循环风险
> 双向关联（`Order.customer` 和 `Customer.orders` 互相 `@Valid`）会造成**无限递归**；实践中要避免双向级联或用分组（groups）切断。

### 3. Validating Method Constraints

#### 3.1 Automatic Validation With Spring

原文要点：

1. **Spring 提供和 Hibernate Validator 的集成**。
2. **由于 Spring 的校验基于 **AOP**，因此校验只能用于方法而不是构造函数**。
3. **首先，使用 `@Validated` 注解 Bean，表示该 Bean 需要被校验**。
4. **其次，提供一个 `MethodValidationPostProcessor` Bean**。
5. **如果校验不通过，容器会抛出 `javax.validation.ConstraintViolationException`**。

> [!note] 核心考点（必背）：让 Spring 自动校验方法约束的三步
> ```java
> @Configuration
> public class ValidationConfig {
>     @Bean
>     public MethodValidationPostProcessor methodValidationPostProcessor() {   // ② 后置处理器
>         return new MethodValidationPostProcessor();
>     }
> }
>
> @Service
> @Validated                                    // ① 标记该类需要方法级校验
> public class ReservationService {
>     public void create(@Future LocalDate begin, @Future LocalDate end) { ... }
> }
> ```
> 触发失败时：抛出 **`javax.validation.ConstraintViolationException`**（Jakarta EE 9+ 为 `jakarta.validation.ConstraintViolationException`）。
>
> **为什么不能校验构造函数？**（原文给出的理由）
> Spring 的方法校验建立在 **AOP 代理** 之上，而代理只能拦截**对象已创建之后的方法调用**；**构造函数调用发生在对象创建过程中，无法被代理拦截**，因此**构造器约束在 Spring 下不会自动生效**——需要手工用 `ExecutableValidator.validateConstructorParameters()` 之类的方式处理。

> [!warning] 易错点
> - 只加了 `@Validated` **忘了配 `MethodValidationPostProcessor`** → 完全不校验；
> - 把 `@Validated` 加在接口上而实现类是 CGLIB 代理的目标，可能出现约束丢失；建议加在**实现类**上；
> - 自调用（同一类内部方法 A 调被约束的方法 B）**不会经过代理，因此不校验**——AOP 的通用陷阱。

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> **第一篇**
> 1. Bean Validation 2.0 对应的 JSR 编号是多少？它解决什么问题？
> 2. 规范要求的最低 Java 版本是多少？
> 3. 依赖分为哪三部分？各自作用是什么？
> 4. 缺少 EL 依赖会在什么情况下报错？
> 5. 哪个属性是所有约束注解都通用的？
> 6. 手工校验的三个步骤是什么？（构建 Validator → validate(bean) → 遍历 violations）
> 7. `validate()` 的返回值是什么类型？如何判断是否通过？
>
> **第二篇**
> 8. `List<@NotNull String>` 与 `@NotEmpty List<String>` 的区别是什么？
> 9. List 为空时，元素约束会不会生效？
> 10. `Optional<@Min(18) Integer>` 在 empty 时会不会校验？
> 11. 自定义 ValueExtractor 必须实现的接口与方法是什么？
> 12. `@ExtractedValue` 与 `@UnwrapByDefault` 各起什么作用？
> 13. ValueExtractor 通过什么方式注册？文件路径是什么？
>
> **第三篇**
> 14. 单参数约束怎么写？
> 15. 跨参数约束解决什么问题？注解加在哪里？
> 16. 自定义跨参数约束为什么必须加 `@SupportedValidationTarget(PARAMETERS)`？
> 17. 返回值约束与跨参数约束在写法上的两个区别是什么？
> 18. `@Valid` 的作用是什么？可用在哪三类位置？
> 19. Spring 自动方法校验需要哪两个东西？失败抛什么异常？
> 20. 为什么 Spring 的方法校验不能用于构造函数？

## 相关笔记

- **JSR 380**
- **Bean Validation**
- **Hibernate Validator**
- **SPI**
- **Spring**
- **AOP**
- **Optional**
- **类型参数**
- **约束注解**
- **EL**
- **Validator**
- [[异常]]
