---
title: "Intro to Apache BVal"
source: "2ac31c46218de683.txt"
author: ""
tags:
  - Java/数据校验
  - Bean Validation
  - JSR-349
  - 教程
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 1060
---

# Intro to Apache BVal

> [!abstract] 全文主线
> 一篇 Apache BVal 入门文，按"是什么 → 引依赖 → 加约束 → 执行校验 → 非 JSR 约束 → 自定义约束"展开：
> **① `1.` 它是 Java Bean Validation 规范（**JSR 349**）的实现** → **② `2.` Maven 依赖** → **③ `3.` 应用约束**（提供 `javax.validation` 包中的所有实现；给 bean 的 property 加约束注解）→ **④ `4.` 校验 Bean**（`4.1` 获取 `ValidatorFactory` → `4.2` 获取 `Validator`（**线程安全、可跨线程复用**，提供 `validate()` / `validateProperty()` / `validateValue()` 三种方法，均返回 `ConstraintViolation`）→ `4.3`~`4.5` 三种 API → `4.6` **用完必须 close**）→ **⑤ `5.` 非 JSR 约束**（`@Email`、`@NotEmpty`、`@IBAN`、`@EAN13`、信用卡系列、`@Domain`/`@InetAddress`、`@Directory`/`@NotDirectory`）→ **⑥ `6.` 自定义约束**（实现 `ConstraintValidator` + 定义注解）。
> 一句话记忆：**BVal = Bean Validation 的实现 + 一堆额外好用的约束；`ValidatorFactory` → `Validator` → 三种 `validateXxx()` → `Set<ConstraintViolation>`；用完 close。**

> [!info] 原文结构说明
> 语料保留了全部编号（`1 / 2 / 3 / 4 / 4.1 / 4.2 / 4.3 / 4.4 / 4.5 / 4.6 / 5 / 6`）与要点文字，**示例代码在抽取中丢失**。
> 本笔记**逐节展开、不合并编号**；代码按该标题下的标准形态补出并统一用 `> [!note] 补充` 标注；原文已写出的结论（线程安全、必须 close、约束清单）原样保留。

**目录**

| 编号 | 主题 | 一句话 |
|---|---|---|
| 1 | 概述 | **JSR 349（Bean Validation 1.1）** 的实现 |
| 2 | Maven Dependencies | 引入 `bval-jsr` |
| 3 | Applying Constraints | 提供 `javax.validation` 全部实现；给 property 加约束注解 |
| 4 | Validating Beans | `ValidatorFactory` → `Validator` → 三种校验方法 |
| 4.1 ~ 4.6 | 获取工厂 / 获取校验器 / 三个 API / 关闭 | |
| 5 | Non-JSR Constraints | BVal **额外提供**的约束（邮箱、IBAN、信用卡、IP…） |
| 6 | Custom Constraints | 实现 `ConstraintValidator` + 自定义注解 |

---

### 1 概述

> [!note] 原文要点（原样保留）
> **Apache BVal 是 Java Bean Validation specification（JSR 349）的实现。**

| 要素 | 说明 |
|---|---|
| 本质 | **Java Bean Validation 规范的实现** |
| 规范版本 | **JSR 349**（即 **Bean Validation 1.1**） |
| 提供方 | **Apache 软件基金会** |

**Bean Validation 的版本谱系**（补充，便于定位）：

| JSR | 版本 | 关键特性 |
|---|---|---|
| **JSR 303** | Bean Validation **1.0** | 基础约束（` @NotNull`、`@Size`…） |
| **JSR 349** | Bean Validation **1.1** | 方法级校验、依赖注入集成、`@ConvertGroup`（**本文 BVal 实现的是这一版**） |
| JSR 380 | Bean Validation **2.0** | 支持**容器元素**校验（`List<@Email String>`）、新约束（`@NotBlank` 等） |

> [!note] 核心考点
> **规范与实现的关系**：`javax.validation.*` 是**接口与注解（规范）**，BVal / Hibernate Validator 是**实现**。
> 你的代码只依赖 `javax.validation`，**换实现不改代码**——这与 JAX-RS / JAX-WS 的关系一模一样（参见 **RESTEasy**、[[Apache CXF]]）。

**主流实现对比**：

| 实现 | 提供方 | 备注 |
|---|---|---|
| **Apache BVal** | Apache | 本文主角；**额外提供更多非 JSR 约束**（见第 5 节） |
| **Hibernate Validator** | Red Hat | **事实标准**，Spring Boot 默认集成 |
| Apache BVal 的定位 | — | 常出现在 **Apache 生态项目**（如 TomEE）中，是其默认 Bean Validation 实现 |

> [!warning] 易错点
> BVal 实现的是 **JSR 349（1.1）**，若项目用到 **Bean Validation 2.0** 的新特性（如 `List<@Email String>` 的容器元素校验、 `@NotBlank`），BVal **不支持**——需换 Hibernate Validator 6+。

---

### 2 Maven Dependencies

> [!info] 说明
> 原文在 `2.` 下另有 "**Custom BVal constraints**" 字样（疑为小节标题残留，内容归入第 5 节）。依赖文本在抽取中丢失，以下为复习用补全。

> [!note] 补充：Maven 坐标
> ```xml
> <!-- ① BVal 的 JSR 349 实现 -->
> <dependency>
>     <groupId>org.apache.bval</groupId>
>     <artifactId>bval-jsr</artifactId>
>     <version>2.0.6</version>
> </dependency>
> ```
> | 要素 | 值 |
> |---|---|
> | groupId | **`org.apache.bval`** |
> | artifactId | **`bval-jsr`**（JSR 规范实现） |
> | 其他 artifact | `bval-core`（核心）、`bval-extras`（**额外约束**，第 5 节部分约束可能在此）、`bval-tomee`（TomEE 集成） |
>
> 若只需要规范 API（编译期）：
> ```xml
> <dependency>
>     <groupId>javax.validation</groupId>
>     <artifactId>validation-api</artifactId>
>     <version>1.1.0.Final</version>
> </dependency>
> ```

> [!warning] 易错点
> ① 只引 `validation-api` **不能校验**——它是纯接口，运行时必须有实现（BVal / Hibernate Validator）。症状：启动时报 `NoProviderFoundException: Unable to create a Configuration`。
> ② 同时引入 **BVal 与 Hibernate Validator** → classpath 上有多个实现，`Validation.byDefaultProvider()` 可能选错，需显式指定 provider。

---

### 3 Applying Constraints

> [!note] 原文要点（原样保留）
> **Apache BVal 提供所有在 `javax.validation` 包中的实现。为了应用一个约束到一个 bean 的 property，需要增加约束注解。**

| 要点 | 说明 |
|---|---|
| 覆盖范围 | **提供所有在 `javax.validation` 包中的实现**（即规范定义的全部内置约束） |
| 如何应用 | **为了应用一个约束到 bean 的 property，需要增加（添加）约束注解** |

```java
// 补充：给 bean 的 property 加约束注解
import javax.validation.constraints.*;

public class User {

    @NotNull                                   // 不能为 null
    @Size(min = 2, max = 30)                   // 字符串长度
    private String name;

    @Min(18)                                   // 最小值
    @Max(120)
    private int age;

    @Pattern(regexp = "^1[3-9]\\d{9}$")        // 正则
    private String phone;

    // getters / setters
}
```

**规范内置约束速查（`javax.validation.constraints`）**：

| 注解 | 作用 | 支持类型 |
|---|---|---|
| `@Null` / `@NotNull` | 必须为 null / 必须非 null | 任意 |
| `@AssertTrue` / `@AssertFalse` | 布尔值 | `Boolean` |
| `@Min` / `@Max` / `@DecimalMin` / `@DecimalMax` | 数值范围 | 数值、`String`（数字串） |
| `@Size(min, max)` | 长度/大小 | `String`、集合、数组、`Map` |
| `@Digits(integer, fraction)` | 数字位数 | 数值 |
| `@Past` / `@Future` | 时间在过去/未来 | `Date`、`Calendar`、时间 API |
| `@Pattern(regexp)` | 正则匹配 | `String` |
| `@Valid` | **级联校验**（校验嵌套对象） | 对象、集合元素 |

> [!note] 核心考点：`@Valid` 的级联
> 字段上加 `@Valid` 才会**递归校验**嵌套对象的内部约束；不加则只检查字段本身是否为 null。

> [!warning] 易错点
> ① 约束注解加在**字段**还是 **getter** 上？二者都行，但**不要同时加**（会校验两次）。
> ② `@NotNull` 与 `@NotEmpty` / `@NotBlank` 的区别：`@NotNull` 只判 null，**空字符串 "" 是通过的**。
> ③ 集合字段要校验**元素**，需写成 `List<@NotNull String>`（这是 **Bean Validation 2.0** 特性，**BVal 1.1 不支持**）。

---

### 4 Validating Beans

> [!tip] 本节定位
> 校验的标准流程：**拿工厂（4.1）→ 拿校验器（4.2）→ 调三种方法（4.3~4.5）→ 关闭（4.6）**。

#### 4.1 Obtaining a ValidatorFactory

```java
// 补充：获取 ValidatorFactory
import javax.validation.Validation;
import javax.validation.ValidatorFactory;

ValidatorFactory factory = Validation.buildDefaultValidatorFactory();
```

| 要点 | 说明 |
|---|---|
| 入口 | **`Validation.buildDefaultValidatorFactory()`** |
| 产物 | **`ValidatorFactory`** |
| 成本 | **创建开销大**（要扫描约束元数据、初始化 provider）→ **应用级单例，全局复用** |

> [!warning] 易错点
> `ValidatorFactory` **不要在每次校验时创建**——它是最重的对象，应作为**应用级单例**持有（与 **Dozer** 的 mapper 同理）。

#### 4.2 Obtaining a Validator

> [!note] 原文要点（原样保留，逐条）
> **从 `ValidatorFactory` 获取 `Validator`。这是一个线程安全的实现，可以在不同线程中重复使用 `Validator`。**
> **`Validator` 提供三种校验方法：`validate()`、`validateProperty()` 和 `validateValue()`。**
> **每一种都返回一个 `ConstraintViolation` 对象，其中包含校验没通过的信息。**

```java
// 补充：从工厂获取 Validator
Validator validator = factory.getValidator();
```

| 要点 | 说明 |
|---|---|
| 获取 | **`factory.getValidator()`** |
| **线程安全** | **这是一个线程安全的实现** |
| **可复用** | **可以在不同线程中重复使用 `Validator`**（原文明确） |
| 三种方法 | **`validate()`、`validateProperty()`、`validateValue()`** |
| 返回 | **每一种都返回一个 `ConstraintViolation` 对象**（实际是 `Set<ConstraintViolation<T>>`），**其中包含校验没通过的信息** |

> [!note] 核心考点（原文明确）
> 1. **`Validator` 是线程安全的** → 可以做成全局单例，多线程共享（**不需要**每次 new）。
> 2. **三种校验方法**：整对象 / 单属性 / 单值。
> 3. **返回值是 `ConstraintViolation` 的集合** —— **空集合 = 校验通过**（这是判断依据）。

**`ConstraintViolation` 包含什么**（补充）：

| 方法 | 含义 |
|---|---|
| `getMessage()` / `getMessageTemplate()` | 校验失败消息 |
| `getPropertyPath()` | 哪个属性违规（嵌套用点号路径） |
| `getInvalidValue()` | 实际的值 |
| `getConstraintDescriptor()` | 对应的约束注解元数据 |
| `getRootBean()` / `getLeafBean()` | 根对象 / 叶子对象 |

#### 4.3 validate() API

> [!note] 原文要点（原样保留）
> **校验所有注解的属性。**

```java
// 补充：校验整个对象的所有约束
Set<ConstraintViolation<User>> violations = validator.validate(user);

if (violations.isEmpty()) {
    System.out.println("校验通过");
} else {
    for (ConstraintViolation<User> v : violations) {
        System.out.printf("%s %s（当前值：%s）%n",
                v.getPropertyPath(), v.getMessage(), v.getInvalidValue());
    }
}
```

| 要点 | 说明 |
|---|---|
| 作用 | **校验所有（被注解的）属性**（整个对象） |
| 适用场景 | 提交表单、保存实体前的**整体校验** |

#### 4.4 validateProperty() API

> [!note] 原文要点（原样保留）
> **校验一个单独的属性。**

```java
// 补充：只校验某一个属性
Set<ConstraintViolation<User>> violations =
        validator.validateProperty(user, "name");     // 属性名用字符串
```

| 要点 | 说明 |
|---|---|
| 作用 | **校验一个单独的属性**（按属性名指定） |
| 参数 | 对象 + **属性名字符串** |
| 适用 | 部分更新、字段级即时校验 |

> [!warning] 易错点
> 属性名是**字符串**，**编译期不检查**——改名后不会报错，只会**静默校验不到**（返回空集合）。建议用常量或元数据（lombok `@FieldNameConstants`）避免。

#### 4.5 validateValue() API

> [!note] 原文要点（原样保留）
> **校验某些属性的值是否为一个有效值。**

```java
// 补充：校验"某个值"对该属性是否有效（不需要对象实例）
Set<ConstraintViolation<User>> violations =
        validator.validateValue(User.class, "age", 15);   // 类 + 属性名 + 待校验的值
```

| 要点 | 说明 |
|---|---|
| 作用 | **校验（某些）属性的值是否为有效值** |
| 参数 | **类** + **属性名** + **值** |
| 与 `validateProperty` 的差别 | **不需要对象实例**——直接问"这个值合不合法" |
| 适用 | 校验规则预演、批量值校验、动态表单 |

**三种 API 对照**：

| API | 需要对象实例？ | 校验范围 | 典型用途 |
|---|---|---|---|
| **`validate(bean)`** | ✅ | **所有**被注解的属性 | 整体校验（最常用） |
| **`validateProperty(bean, "name")`** | ✅ | **一个**属性 | 部分/增量校验 |
| **`validateValue(Class, "name", value)`** | ❌ | **一个值**对某属性是否有效 | 无实例的规则校验 |

#### 4.6 Closing the ValidatorFactory

> [!note] 原文要点（原样保留）
> **使用完必须 close。**

```java
// 补充：用完必须关闭
factory.close();

// 推荐写法：try-with-resources
try (ValidatorFactory factory = Validation.buildDefaultValidatorFactory()) {
    Validator validator = factory.getValidator();
    ...
}   // 自动 close
```

> [!warning] 易错点（原文明示，必考）
> **`ValidatorFactory` 使用完必须 close。**
> 原因：它持有内部资源（如约束元数据缓存、可能的线程池/连接）；不关闭会**资源泄漏**。
> 实践：因为它是**应用级单例**，通常在**应用关闭时**关闭（如 `@PreDestroy`、`Runtime.addShutdownHook`、Spring 容器的 `destroyMethod`）。

> [!note] 核心考点
> `Validator` **不需要** close（它是线程安全的轻量视图）；**需要 close 的是 `ValidatorFactory`**。别搞混。

---

### 5 Non-JSR Constraints

> [!note] 原文要点（原样保留，逐条）
> ① **Apache BVal library 也提供一些非 JSR 规范的校验：`@Email` 校验一个有效的邮件地址，`@NotEmpty` 确保非空。**
> ② **它可以校验不同数字格式：`@IBAN` 校验银行账户，`@EAN13` 校验 International Article Number。**
> ③ **也提供不同校验方法去校验信用卡卡号：`@AmericanExpress`、`@Diners`、`@Discover`、`@Mastercard` 和 `@Visa`。**
> ④ **去校验一个值是否包含有效的主机名和 IP 地址：`@Domain`、`@InetAddress`。**
> ⑤ **校验一个 `File` 对象是否为文件夹或文件：`@Directory` 和 `@NotDirectory`。**

> [!note] 核心考点
> 这些约束**不在 JSR 规范里**，是 **BVal 独有的额外能力**——这是它相对 Hibernate Validator 的一个差异化优势（后者要靠 Hibernate Validator 的附加包或自己写）。

**五类非 JSR 约束汇总**：

| 类别 | 约束注解 | 作用 |
|---|---|---|
| ① 基础非空/格式 | **`@Email`** | **校验一个有效的邮件地址** |
| | **`@NotEmpty`** | **确保非空**（非 null **且**非 empty） |
| ② 数字/编码格式 | **`@IBAN`** | **校验银行账户**（International Bank Account Number） |
| | **`@EAN13`** | **校验 International Article Number**（欧洲商品编码，13 位条码） |
| ③ 信用卡卡号 | **`@AmericanExpress`** | 美国运通 |
| | **`@Diners`** | 大来卡 |
| | **`@Discover`** | Discover 卡 |
| | **`@Mastercard`** | 万事达 |
| | **`@Visa`** | Visa 卡 |
| ④ 网络地址 | **`@Domain`** | **有效的主机名（域名）** |
| | **`@InetAddress`** | **有效的 IP 地址** |
| ⑤ 文件系统 | **`@Directory`** | `File` 对象**是目录** |
| | **`@NotDirectory`** | `File` 对象**不是目录**（即是普通文件） |

```java
// 补充：使用非 JSR 约束
import org.apache.bval.constraints.Email;
import org.apache.bval.constraints.NotEmpty;
// 信用卡等约束在相应的 bval extras 包中

public class Account {
    @Email                              // ① 有效邮件
    @NotEmpty                           // ① 非空
    private String contact;

    @IBAN                               // ② 银行账户
    private String bankAccount;

    @Visa                               // ③ Visa 卡号
    private String cardNo;

    @InetAddress                        // ④ IP 地址
    private String serverIp;

    @Directory                          // ⑤ 必须是目录
    private File workDir;
}
```

> [!warning] 易错点
> ① 这些注解的包名是 **`org.apache.bval.constraints.*`**，**不是** `javax.validation.constraints`——导错包编译不过。
> ② 一旦用了它们，代码就**与 BVal 绑定**，将来换 Hibernate Validator 时这些约束**全部失效**（需要替换或自己实现）。这是**可移植性代价**。
> ③ `@NotEmpty` 与 `@NotNull` 别混：`@NotEmpty` 更强（排除 `""` 与空集合）。

---

### 6 Custom Constraints

> [!note] 原文要点（原样保留，逐条）
> **实现类在一个实现接口 `ConstraintValidator` 的类中（`PasswordValidator`）。**
> **注解。**
> **使用。**

**自定义约束的三步**：

#### ① 实现类（实现 `ConstraintValidator`）

```java
// 补充：① 校验逻辑 —— 实现 ConstraintValidator 接口
public class PasswordValidator implements ConstraintValidator<ValidPassword, String> {

    @Override
    public void initialize(ValidPassword constraintAnnotation) {
        // 可读取注解上的参数（如 minLength）
    }

    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        if (value == null) {
            return true;                       // null 交给 @NotNull 处理（惯例）
        }
        return value.length() >= 8
                && value.matches(".*[A-Z].*")  // 至少一个大写
                && value.matches(".*\\d.*");   // 至少一个数字
    }
}
```

| 要点 | 说明 |
|---|---|
| 接口 | **`ConstraintValidator<A extends Annotation, T>`** |
| 泛型 1 | **自定义注解类型**（`ValidPassword`） |
| 泛型 2 | **被校验的值的类型**（`String`） |
| `initialize(A)` | 初始化，读注解参数 |
| `isValid(T, ctx)` | **核心**：返回 `true` = 通过 |

#### ② 定义注解

```java
// 补充：② 注解定义
@Documented
@Constraint(validatedBy = PasswordValidator.class)     // 关键：指定由哪个校验器处理
@Target({ ElementType.FIELD, ElementType.METHOD, ElementType.PARAMETER })
@Retention(RetentionPolicy.RUNTIME)
public @interface ValidPassword {
    String message() default "密码必须至少8位且含大写字母与数字";   // 必填
    Class<?>[] groups() default {};                                // 必填（分组）
    Class<? extends Payload>[] payload() default {};               // 必填（载荷）
    int minLength() default 8;                                     // 自定义参数
}
```

> [!note] 核心考点：注解的**三个必填成员**
> 任何 Bean Validation 约束注解**必须**包含：
> 1. **`message()`** —— 违规提示（可用 `{key}` 引用 `ValidationMessages.properties`）
> 2. **`groups()`** —— 校验分组
> 3. **`payload()`** —— 携带元数据（如严重级别）
>
> 少了任何一个，实现会报 "constraint annotation must define ..."。

#### ③ 使用

```java
// 补充：③ 在 bean 上使用自定义约束
public class User {
    @ValidPassword(minLength = 10)          // 使用自定义注解
    private String password;
}
```

| 步骤 | 产物 |
|---|---|
| ① 写校验器 | 实现 `ConstraintValidator` 的类 |
| ② 写注解 | `@Constraint(validatedBy = ...)` + 三个必填成员 |
| ③ 使用 | 标注在字段/方法/参数上 |

> [!warning] 易错点
> ① 忘了 `@Constraint(validatedBy = ...)` → 注解不会被识别为约束（静默失效）。
> ② `isValid` 里对 **null 返回 false** → 与 `@NotNull` 冲突时会产生**两条**违规消息；惯例是 **null 返回 true**，把空值交给 `@NotNull`。
> ③ 校验器类**必须有无参构造**（由框架反射实例化）。
> ④ 校验器应**无状态**（会被并发调用）。

> [!question] 自测
> 1. BVal 实现了哪个 JSR？对应 Bean Validation 几？
> 2. Maven artifactId 是什么？只引 API 会怎样？
> 3. 应用约束的方式？
> 4. `Validator` 线程安全吗？可以复用吗？
> 5. 三种校验方法分别是什么？各自适用范围？
> 6. 返回值是什么类型？如何判断"校验通过"？
> 7. **什么必须 close？什么不需要？**
> 8. 非 JSR 约束举五类？它们的包名是什么？
> 9. 自定义约束的三步？注解必须有哪三个成员？
> 10. `isValid` 遇到 null 该怎么处理？

---

### 补充 A 核心 API 速查表

> [!note] 补充
> 语料未给出完整 API，此处为复习用结构化补全。

| API / 注解 | 作用 |
|---|---|
| `Validation.buildDefaultValidatorFactory()` | 创建 **`ValidatorFactory`**（重，单例） |
| `factory.getValidator()` | 获取 **`Validator`**（**线程安全**） |
| `factory.close()` | **必须关闭** |
| `validator.validate(bean)` | 校验**全部**属性 |
| `validator.validateProperty(bean, "name")` | 校验**一个属性** |
| `validator.validateValue(Class, "name", value)` | 校验**一个值** |
| `validator.validate(bean, Group.class)` | **分组校验** |
| `Set<ConstraintViolation<T>>` | 结果；**空 = 通过** |
| `violation.getMessage()` / `getPropertyPath()` / `getInvalidValue()` | 取违规详情 |
| `ConstraintValidator<A, T>` | 自定义校验器接口 |
| `@Constraint(validatedBy = ...)` | 自定义注解必标 |
| `@Valid` | **级联校验** |
| `javax.validation.constraints.*` | 规范内置约束 |
| `org.apache.bval.constraints.*` | **BVal 非 JSR 约束** |

**分组校验**（补充，第 4 节未展开但很重要）：

```java
// 定义分组接口
public interface Create {}
public interface Update {}

public class User {
    @Null(groups = Create.class)      // 创建时 id 必须为空
    @NotNull(groups = Update.class)   // 更新时 id 必填
    private Long id;
}

validator.validate(user, Create.class);   // 只校验 Create 组
```

---

### 补充 B 校验流程与对象生命周期

> [!note] 补充
> 把 4.1-4.6 串成完整链路。

```mermaid
flowchart LR
    A["Validation.buildDefaultValidatorFactory()"] --> B["ValidatorFactory（重，应用级单例）"]
    B --> C["factory.getValidator()"]
    C --> D["Validator（线程安全，可共享）"]
    D --> E["validate / validateProperty / validateValue"]
    E --> F["Set&lt;ConstraintViolation&gt;（空 = 通过）"]
    B -.->|"应用关闭时"| G["factory.close()（必须）"]
```

| 对象 | 创建成本 | 线程安全 | 生命周期 |
|---|---|---|---|
| **`ValidatorFactory`** | **高** | ✅ | **应用级单例**，关闭时 `close()` |
| **`Validator`** | 低（从工厂取） | ✅ **原文明确** | 全局共享，无需 close |
| `ConstraintViolation` | — | — | 每次校验产生新集合 |

> [!note] 核心结论
> **重活只做一次**：`ValidatorFactory` 建一次、`Validator` 全局共享；只有 `close()` 必须在应用退出时执行。

---

### 补充 C 与 Hibernate Validator 对比及选型

> [!note] 补充
> 语料未涉及对比，此处为选型复习补全。

| 维度 | **Apache BVal** | **Hibernate Validator** |
|---|---|---|
| 规范版本 | **JSR 349（BV 1.1）** | BV 2.0（6.x+）/ 3.0（8.x，Jakarta） |
| 生态位置 | Apache 项目（TomEE 默认） | **事实标准**，Spring Boot 默认 |
| 额外约束 | **丰富**（邮箱、IBAN、EAN13、信用卡、IP、目录…） | 也有附加包（如 `@URL`、`@UniqueElements`） |
| 容器元素校验 | ❌（1.1 不支持） | ✅（2.0+） |
| Spring 集成 | 需手工配置 | **开箱即用**（`spring-boot-starter-validation`） |
| 社区/资料 | 较少 | **极多** |

**选型结论**：

1. **Spring Boot 项目** → 用默认的 **Hibernate Validator**（零配置）。
2. 在 **Apache / TomEE 生态**，或需要 BVal 那些**现成的业务约束**（IBAN、信用卡、EAN13）→ **BVal**。
3. 需要 **Bean Validation 2.0+** 特性 → **必须** Hibernate Validator 6+（BVal 不支持）。

> [!warning] 易错点汇总
> 1. **只引 `validation-api` 无法校验** —— 必须有实现。← 最易错
> 2. **忘了 `factory.close()`** —— 资源泄漏（原文明示）。
> 3. **`validateProperty` 的属性名是字符串** —— 改名后静默失效。
> 4. **非 JSR 约束把代码绑死在 BVal** —— 移植性代价。
> 5. **自定义注解缺 `message`/`groups`/`payload`** —— 校验器报错。
> 6. **`isValid` 里 null 返回 false** —— 与 `@NotNull` 冲突产生重复消息。

> [!info] 记忆锚点
> 建议自己画一张"BVal 使用流程与三种 API"图：
> `ValidatorFactory（单例，必须 close）→ Validator（线程安全，可共享）→ validate 全对象 / validateProperty 单属性 / validateValue 单值 → Set<ConstraintViolation>（空即通过）`。
> 核心结论：**判断校验通过的唯一标准是"违规集合为空"；`ValidatorFactory` 重且必须关闭，`Validator` 轻且可全局共享——这两条生命周期规则是本节最容易记反的地方。**

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. BVal 是什么规范的实现？该 JSR 对应 Bean Validation 哪个版本？
> 2. 规范与实现的关系？换实现要不要改代码？
> 3. Bean Validation 三个版本（303/349/380）分别对应什么？
> 4. Maven 的 groupId 与 artifactId？
> 5. 只引 `validation-api` 会怎样？症状是什么？
> 6. 如何给 bean 的 property 应用约束？
> 7. `@Valid` 的作用？
> 8. `@NotNull` 对空字符串 "" 通过吗？
> 9. `ValidatorFactory` 如何创建？创建成本高吗？
> 10. **`Validator` 线程安全吗？能否跨线程复用？**
> 11. **三种校验方法分别是什么？各自的参数与适用场景？**
> 12. 返回值类型？如何判断通过？
> 13. `ConstraintViolation` 能取到哪些信息？
> 14. **什么必须 close？什么不需要？**
> 15. 非 JSR 约束共几类？各举两个注解。
> 16. 这些非 JSR 约束的包名是什么？使用它们的代价？
> 17. 自定义约束的三步？
> 18. 自定义注解必须的三个成员是什么？
> 19. `isValid` 遇到 null 的惯例处理？为什么？
> 20. BVal 与 Hibernate Validator 如何选型？

## 相关笔记

- **Apache BVal**
- **Bean Validation**
- **JSR-349**
- **数据校验**
- **Hibernate Validator**
- **ConstraintValidator**
- **注解**
- **线程安全**
- **JSR-303**
- **级联校验**
- [[Maven]]
- **TomEE**

