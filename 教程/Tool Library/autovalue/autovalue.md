---
title: "AutoValue 与 AutoFactory"
source: "4e4ebda827cd6e33.txt; 94a35d45410fc98d.txt"
author: ""
tags:
  - Java/工具库
  - Java/代码生成
  - 值对象
  - 工厂模式
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 1461
---

# AutoValue 与 AutoFactory

> [!abstract] 全篇主线
> 本合集覆盖 Google **Auto** 家族里两个**编译期注释处理器（annotation processor）**：
>
> | 成员文档 | 解决什么问题 | 核心注解 |
> |---|---|---|
> | **Introduction to AutoValue** | 消灭**值类型对象（value object）**的样板代码：`equals` / `hashCode` / `toString` / getter / 构造函数 | `@AutoValue` |
> | **Introduction to AutoFactory** | 消灭**手写工厂类**的样板代码，与 JSR-330 `@Inject` 配合做依赖注入 | `@AutoFactory`、`@Provided` |
>
> 共同点：**都是"写一个抽象描述 → 编译期生成实现类"**，运行时零反射、零魔法，`javac` 一跑就生成源码再编译。
> 一句话：它们把"不得不写但没技术含量的代码"交给编译器，让源码只剩**意图**。

> [!warning] 语料说明
> 两篇原始语料均为**纯文本大纲**，**所有示例代码、Maven 坐标在抽取过程中丢失**（原文明确提到"下面的代码是在编译上述代码时生成"、"上述代码只有 8 行"等，但其代码块已不存在）。
> 凡为便于复习补出的坐标 / 代码 / API，统一置于 `> [!note] 补充` 块中，不与原文混淆。

> [!warning] 原文编号异常（原样保留）
> - **AutoFactory 缺第 1 节**：文档从 `2. Maven Setup` 开始，**没有 `1.`**（抽取丢失，原文情况不明）。
> - AutoValue 编号 `1,2,3(3.1-3.4),4,5,6` 完整；AutoFactory 编号 `2,3,4(4.1-4.4)` 均按原文保留，**未做重排或折叠**。

> [!tip] 复习建议
> AutoValue 部分请把 **3.1 值类型的三条硬性规则**背下来（final 字段 / 无 setter / 构造器是全参 + 无零参构造 → 不是 Java Bean），这是理解"为什么不用 POJO"的前提。
> AutoFactory 部分记住 **`@Provided` = 这个参数走注入，不作为工厂方法的入参**，其余 4 个小节都是生成开关（`className` / `allowSubclasses` / `implementing` / `extending`）。

## 目录概览

### 第一篇：Introduction to AutoValue

| 编号 | 小节 |
|---|---|
| 1 | Overview |
| 2 | Maven Setup |
| 3 | Value-Typed Objects |
| 3.1 | What are Value-Types? |
| 3.2 | Creating a Value-Type |
| 3.3 | How Value-Types Work |
| 3.4 | Why we Need Value-Types |
| 4 | Why AutoValue? |
| 5 | AutoValue Example |
| 6 | AutoValue With Builders |

### 第二篇：Introduction to AutoFactory

| 编号 | 小节 |
|---|---|
| 2（缺 1） | Maven Setup |
| 3 | Quickstart |
| 4 | Customized Code Generation |
| 4.1 | Custom Class Name |
| 4.2 | non-final Factories |
| 4.3 | More Capabilities（实现接口） |
| 4.4 | Factories with Extensions（继承抽象类） |

---

## 第一篇 Introduction to AutoValue

> [!tip] 本篇定位
> 回答四个递进问题：**值类型是什么（3）→ 为什么要它（3.3/3.4）→ 手写它多痛（4）→ AutoValue 怎么用（5/6）**。

### 1. Overview

- **[[AutoValue]] 是一个代码生成器**，用于**生成值对象（value object）或者值类型对象**。
- 用法：**在一个抽象类上加入注解 `@AutoValue`，然后编译**。
- **生成的值对象包括：`getter/setter`、构造函数、`toString()`、`equals()`、`hashCode()`**。

> [!note] 核心结论
> 输入：一个 **abstract class** + `@AutoValue`；输出：一个 `AutoValue_Xxx` **具体子类**，包含全部样板代码。
> 注意描述里的 `getter/setter` 与 3.1 的"不能有 setter"存在张力——**值类型的正统写法只有 getter**，见 3.1 的易错点说明。

> [!note] 补充：它在同类工具里的位置
> | 方案 | 机制 | 代价 |
> |---|---|---|
> | **AutoValue** | **编译期生成子类源码** | 只能抽象类，无二进制兼容问题；**生成的代码可读** |
> | **Lombok** `@Value` / `@Data` | **修改 AST**（编译期改字节码前形态） | 源码极简，但依赖 IDE 插件、非标准 javac 流程 |
> | Java 16+ **Record** | 语言级支持 | 最干净，但**不能**自定义父类/继承、字段全 public 访问器名为 `x()` |
> | IDE 生成 | 手工触发 | **改字段就得重新生成**，易遗忘不同步 |

### 2. Maven Setup

> [!warning] 原文此处缺失
> 只有小节标题，**依赖坐标丢失**，不做伪造。

> [!note] 补充：坐标（复习用）
> ```xml
> <dependency>
>     <groupId>com.google.auto.value</groupId>
>     <artifactId>auto-value-annotations</artifactId>
>     <version>1.10.4</version>
>     <scope>provided</scope>
> </dependency>
> <dependency>
>     <groupId>com.google.auto.value</groupId>
>     <artifactId>auto-value</artifactId>
>     <version>1.10.4</version>
>     <scope>provided</scope>
> </dependency>
> ```
> **关键点**：两个依赖都应为 **`provided`**（Gradle 里是 `annotationProcessor` + `compileOnly`）——它们**只在编译期存在**，运行时不需要。

### 3. Value-Typed Objects

#### 3.1 What are Value-Types?

原文给出的**值类型三条规则**：

1. **一般值类型对象不可变**，**它们的域都是 `final` 的**，**不能有 setter 方法**。
2. **它们的构造函数或工厂方法必须有它们所有变量作为参数**（全参构造）。
3. **值对象不属于 Java Bean，因为它们没有 0 参数构造函数**。

> [!note] 核心考点（必背三条）
> | 规则 | 原因 |
> |---|---|
> | 字段 `final` + **无 setter** | 保证**不可变（immutable）** |
> | **全参构造器 / 工厂方法** | 对象一旦构造完成就处于**完整、合法**的状态，不存在"半成品" |
> | **没有默认（0 参）构造 → 不是 Java Bean** | Java Bean 规范要求无参构造 + getter/setter；值类型不满足，因此**不能被很多依赖 Bean 规范的框架（部分 ORM、序列化库）直接处理** |
>
> 判断依据不是"里面有啥"，而是**"相等怎么算"**：值对象**按字段值判等**，实体对象**按身份（引用/id）判等**。

> [!warning] 易错点：不可变 ≠ 字段 final 就够了
> 若字段是 `List` / `Date` 这类**可变对象**，即使引用是 final，**内部状态仍能被改**。真正的不可变还需要**防御性拷贝**（构造与 getter 都要）。AutoValue 本身不会自动做深拷贝。
> 另：本页 Overview 里提到生成 "getter/setter"——**值类型语义下不应产生 setter**，正文 3.1 明确说"不能有 setter"，两处口径不一致；实际 AutoValue **只生成 getter**。复习时以 3.1 的值类型定义为准。

#### 3.2 Creating a Value-Type

- 原文在此给出**一个标准的值对象**示例（代码块抽取丢失）。

> [!note] 补充：手写值对象的样子（这就是第 4 节要消灭的样板）
> ```java
> public final class Person {              // final 类
>     private final String name;           // final 字段
>     private final int age;
>
>     public Person(String name, int age) {// 全参构造
>         this.name = name; this.age = age;
>     }
>     public String getName() { return name; }   // 只有 getter
>     public int getAge() { return age; }
>     @Override public boolean equals(Object o) { ... }
>     @Override public int hashCode() { ... }
>     @Override public String toString() { ... }
> }
> ```
> 一个两个字段的类，真正有信息量的只有**类名和两个字段名**，其余全是样板。

#### 3.3 How Value-Types Work

原文要点：

1. **值类型对象必须是不可变的**，原因是**这样可以防止它们的内部状态在构造之后被改变**。
2. 并且**必须实现 `equals()`，用于比较两个值对象**。
3. **必须实现 `hashCode()`，用于在值对象作为集合的元素时使用**。

> [!note] 核心结论：`equals` 与 `hashCode` 必须成对出现
> | 方法 | 为什么必须有 |
> |---|---|
> | `equals()` | 值对象**按值判等**：两个对象字段相同就应业务相等 |
> | `hashCode()` | **契约要求**：`a.equals(b) ⇒ a.hashCode()==b.hashCode()`。不实现会导致放到 `HashMap` / `HashSet` 时**查不到自己放进去的元素** |
>
> **不可变的第三个收益**（隐蔽但重要）：因为状态不变，hashCode 可以缓存，且**作为集合 key 时不会因为中途被修改而丢失**；同时天然**线程安全**。

> [!warning] 易错点
> 只写 `equals` 不写 `hashCode` 是经典 bug：用一个对象 `put`，改另一个"相等"的对象去 `get`，**返回 null**。这正是 3.3 后半句强调的场景。

#### 3.4 Why we Need Value-Types

- 原文举例：**假设如下两个普通对象在比较时被认为不相等，但实际上业务上是相等的**，原因**只是因为没有覆盖 `equals()` 方法，因此使用了比较引用的方式进行比较**。

> [!note] 关键结论
> Java 默认继承 `Object.equals()`，它的语义是**引用相等（`==`）**。
> 因此 `new Person("Tom", 18).equals(new Person("Tom", 18))` → **false**，尽管业务上它们是同一个人。
> 要修正这个语义，就必须**按字段值重写 `equals()`**——这正是值类型存在的理由。

> [!warning] 易错点
> "两个对象业务相等却不相等"是**静默失败**：既不报错，也难以从代码里看出来，往往表现为去重、查表、缓存命中失败。

### 4. Why AutoValue?

- 承接 3.4：**为了让两个对象在业务上相等，必须手动实现 `equals()`、`hashCode()` 方法**；
- 而**这些样板代码占据了大部分代码**。

> [!note] 核心考点
> AutoValue 的价值主张：**样板代码量与字段数成正比，且改字段就得同步改三处（`equals`/`hashCode`/`toString`），容易出错**。交给生成器的收益不仅是少写字，更是**永远同步**。

### 5. AutoValue Example

原文要点：

1. **使用 AutoValue 可避免这些样板代码**。
2. 定义值对象的写法：**首先是一个抽象类，其次定义抽象的取值方法（abstract accessor）**。
3. **上述代码只有 8 行**，但**编译后子类**会很长（原代码块丢失）。
4. **在使用时，所有的客户端代码都只会看到父类（抽象类）的接口**。

> [!note] 核心结论：抽象访问器 = 字段声明
> ```java
> @AutoValue
> public abstract class Person {
>     public static Person create(String name, int age) {   // 静态工厂方法
>         return new AutoValue_Person(name, age);           // 引用生成的子类
>     }
>     public abstract String name();        // ① 抽象取值方法 == 声明字段 name
>     public abstract int age();            // ② 抽象取值方法 == 声明字段 age
> }
> ```
> **生成的子类**（编译产物，约数十行）：`AutoValue_Person` —— `final` 类、`final` 字段、包级私有构造器、**按 FieldUtils 逐个生成的 `equals` / `hashCode` / `toString` / getter 实现**。
> 原文强调的关键约束：**外部只用 `Person` 这个抽象类型**，`AutoValue_Person` 只出现在 `create()` 里。

> [!warning] 易错点
> - **必须自己写静态工厂方法并 `new AutoValue_Xxx(...)`** —— AutoValue 不会替你生成 `create()`（除非用 builder，见第 6 节）。**忘写工厂方法 = 没人能造出这个对象**。
> - 抽象方法的**参数必须为空**（这是字段声明，不是 setter）；带参数会被报错。
> - 生成的类名固定为 **`AutoValue_` + 抽象类名**，`@AutoValue` 类不能是 private/nested 不当。

### 6. AutoValue With Builders

原文要点：

1. **假设要创建的值类型对象的变量都是 `String`，那么它的 `create` 方法参数都是 `String`，使用时可能顺序错乱导致错误**。
2. **为了解决这个问题，AutoValue 使用 builder 模式**。
3. **编译后生成的类和第 5 节一样，不过会有一个额外的内部 builder 类**。
4. 原文给出了使用示例（丢失）。

> [!note] 核心考点：为什么需要 Builder
> ```java
> Person.create("Tom", "18");   // ① 两个 String 参数，写反了不报错
> Person.builder().name("Tom").age("18").build();  // ② 命名明确，不可能写反
> ```
> **同类型参数过多时，全参工厂极易错位且编译不报错**——这是 builder 的直接动因。

> [!note] 补充：Builder 写法
> ```java
> @AutoValue
> public abstract class Person {
>     public abstract String name();
>     public abstract int age();
>
>     public static Builder builder() {
>         return new AutoValue_Person.Builder();
>     }
>
>     @AutoValue.Builder
>     public abstract static class Builder {   // 抽象静态内部类 + @AutoValue.Builder
>         public abstract Builder name(String value);
>         public abstract Builder age(int value);
>         public abstract Person build();
>     }
> }
> ```
> 使用：`Person p = Person.builder().name("Tom").age(18).build();`
>
> **差异点（相对第 5 节）**：生成的 `AutoValue_Person` 里**多了一个内部 Builder 类**；抽象父类中需声明 `abstract static class Builder` 且每个 setter 写成**返回 Builder 的抽象方法**。

> [!warning] 易错点
> 若字段有必填（如 `name`），Builder 模式下 `build()` 时未设置会导致运行时报错（生成器会插入校验）；而全参构造模式下是编译期就保证必填。**这是 builder 换便利性的代价**。

---

## 第二篇 Introduction to AutoFactory

> [!tip] 本篇定位
> **AutoFactory** 解决的是**"手工写工厂类"**的重复劳动。它与依赖注入深度耦合：**构造参数里哪些该由调用方传、哪些该由容器注入**，用 `@Provided` 区分。
> 注意本文编号从 **2** 开始，**第 1 节缺失**。

### 2. Maven Setup

> [!warning] 原文此处缺失
> 只有标题，**坐标丢失**，不做伪造。

> [!note] 补充：坐标（复习用）
> ```xml
> <dependency>
>     <groupId>com.google.auto.factory</groupId>
>     <artifactId>auto-factory</artifactId>
>     <version>1.0-beta8</version>
>     <scope>provided</scope>
> </dependency>
> ```
> 通常还需要 JSR-330 的 `@Inject`：
> ```xml
> <dependency>
>     <groupId>javax.inject</groupId>
>     <artifactId>javax.inject</artifactId>
>     <version>1</version>
> </dependency>
> ```

### 3. Quickstart

原文要点：

1. **`@AutoFactory` 表示该类需要一个工厂来生成**。
2. **`@Provided` 注解的构造函数参数表示它需要被通过 `@Inject` 方式注入**。
3. 原文："**下面的代码是在编译上述代码时生成**，**`Camera` 被一个 `Provider` 提供**"（生成代码丢失）。
4. **可使用该 Factory 生成实例**（样例中的 `Phone` 实例）。
5. **`@AutoFactory` 也可应用于构造函数**。
6. 原文："**编译后生成如下**"（代码块丢失）。

> [!note] 核心考点：工厂方法入参 = 构造函数参数 − `@Provided` 参数
> ```java
> @AutoFactory                                  // ① 标注类（要求生成工厂）
> public final class Phone {
>     private final Camera camera;              // 依赖
>     private final String owner;               // 业务数据
>
>     Phone(@Provided Camera camera, String owner) {   // ② @Provided = 由注入器提供
>         this.camera = camera;
>         this.owner = owner;
>     }
> }
> ```
> 生成 `PhoneFactory`：
> ```java
> public final class PhoneFactory {
>     private final Provider<Camera> cameraProvider;
>     @Inject PhoneFactory(Provider<Camera> cameraProvider) { ... }
>     public Phone create(String owner) {       // ③ 只剩非 @Provided 的参数
>         return new Phone(cameraProvider.get(), owner);
>     }
> }
> ```
> **一句话**：`@Provided` 的参数**不出现在 `create()` 的签名里**，它们由工厂自己从 `Provider` 取——这才是 `@Provided` 的真正含义。

> [!note] 补充：`@AutoFactory` 的两种标注位置
> | 位置 | 含义 |
> |---|---|
> **类上** | 为**该类的构造函数**生成工厂（最常用） |
> **构造函数上** | **只为该构造函数**生成工厂——一个类有多个构造且只需其中一个时用它 |
>
> 依赖提供方表现为 **`Provider<Camera>`**（JSR-330 的 `javax.inject.Provider`），原文明确提到 "`Camera` 被一个 `Provider` 提供"。用 `Provider` 而非直接注入，是为了**延迟获取 / 每次 `create` 拿新实例**。

> [!warning] 易错点
> - 忘记在注入参数上加 `@Provided`，会导致该依赖变成 `create()` 的必填入参，**调用方就得自己去取依赖**，工厂失去意义。
> - 生成的工厂类名默认是 **`<类名>Factory`**（如 `PhoneFactory`），不要手写同名类。

### 4. Customized Code Generation

#### 4.1 Custom Class Name

- **通过 `className = xxx` 属性，生成的工厂类名可定制**。

> [!note] 补充
> ```java
> @AutoFactory(className = "PhoneMaker")   // 生成 PhoneMaker 而不是 PhoneFactory
> public final class Phone { ... }
> ```
> 用途：避免与已有类重名，或符合团队命名习惯。

#### 4.2 non-final Factories

- **通过 `allowSubclasses = true`，生成的工厂类不是 `final` 的**，即**可允许有子类**。

> [!note] 补充：默认 vs 可继承
> | 配置 | 生成的工厂类 | 可否被继承 |
> |---|---|---|
> | 默认 | `public final class PhoneFactory` | **不可** |
> | `@AutoFactory(allowSubclasses = true)` | `public class PhoneFactory`（去掉 final） | **可** |
>
> 用途：测试时 mock/覆写工厂行为。代价是失去 final 带来的优化与安全保证。

#### 4.3 More Capabilities

原文要点：

1. **可指定生成的工厂类继承某个接口**。
2. **注意：接口中的方法应该返回基类（需要被生成工厂的类）的实例**。
3. **使用属性 `implementing = 接口.class`**。

> [!note] 补充
> ```java
> public interface PhoneProducer {         // 接口方法必须返回 Phone 实例
>     Phone createPhone();                 // 或 create(...)，返回类型须为 Phone（基类）
> }
>
> @AutoFactory(implementing = PhoneProducer.class)
> public final class Phone { ... }
> ```
> **约束（原文强调）**：接口里方法的**返回类型必须是被生成工厂的那个类**（或其子类型）。
> 收益：客户端只依赖 `PhoneProducer` 接口，便于替换实现（比如测试用假工厂）。

#### 4.4 Factories with Extensions

原文要点：

1. **同样，工厂类可继承某个抽象类**。
2. **注意：该抽象类必须有构造函数去生成基类**。

> [!note] 补充
> ```java
> public abstract class AbstractPhoneFactory {
>     protected Provider<Camera> cameraProvider;
>     public AbstractPhoneFactory(Provider<Camera> cameraProvider) { ... }  // 必须能构造基类
> }
>
> @AutoFactory(extending = AbstractPhoneFactory.class)
> public final class Phone { ... }
> ```
> 与 4.3 的区别：**接口 → 换成抽象类**，但抽象类必须提供**能让工厂构造基类所需的构造函数**（即依赖)。

> [!warning] 易错点
> 4.3/4.4 两条约束很容易踩：
> - 接口里方法返回类型写错（不是 `Phone`）→ **生成失败**；
> - 抽象类没有匹配的构造函数 → 生成子类**找不到可调用的 super(...)**，编译报错。

> [!note] 补充：四个生成开关一览
> | 属性 | 作用 | 默认 |
> |---|---|---|
> | `className` | 工厂类名 | `<类名>Factory` |
> | `allowSubclasses` | 工厂是否去掉 `final` | `false`（final） |
> | `implementing` | 指定工厂实现的接口 | 无 |
> | `extending` | 指定工厂继承的抽象类 | 无 |

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> **AutoValue 篇**
> 1. AutoValue 是什么？用在什么类上？用什么注解？
> 2. 生成的类包含哪些方法？
> 3. 值类型的三条规则是什么？（final 字段、无 setter、全参构造）
> 4. 为什么值对象**不是** Java Bean？
> 5. 为什么必须同时实现 `equals()` 和 `hashCode()`？
> 6. 不可变性的目的是什么？
> 7. 两个业务相等的对象默认为什么不相等？
> 8. AutoValue 的抽象类中，抽象的取值方法代表什么？
> 9. 客户端代码应该面向哪个类型编程？（抽象父类）
> 10. 为什么引入 Builder？生成物多出了什么？
>
> **AutoFactory 篇**
> 11. `@AutoFactory` 标在类上和标在构造函数上分别意味着什么？
> 12. `@Provided` 的含义是什么？它如何影响 `create()` 的签名？
> 13. 依赖是通过什么类型提供的？（`Provider<Camera>`）
> 14. 如何定制生成的工厂类名？
> 15. 如何让生成的工厂类可以被继承？
> 16. 让工厂实现接口时，接口方法有什么约束？
> 17. 让工厂继承抽象类时，抽象类有什么约束？

## 相关笔记

- [[AutoValue]]
- **AutoFactory**
- **值对象**
- **不可变对象**
- **Lombok**
- **Record**
- [[工厂模式]]
- [[依赖注入]]
- **Builder模式**
- **equals与hashCode**
- **注解处理器**
