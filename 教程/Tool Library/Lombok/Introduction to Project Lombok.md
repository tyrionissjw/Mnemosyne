---
title: "Project Lombok 全面指南"
source: "42c0e0cea36fe593.txt"
author: ""
tags:
  - Java/工具库
  - Java/Lombok
  - 构建者模式
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 3884
---

# Project Lombok 全面指南

> [!abstract] 全篇主线
> 本合集包含 **6 篇** **Lombok** 文档，从基础到 Builder 的进阶主题：
>
> | # | 成员文档 | 内容 |
> |---|---|---|
> | 一 | **Introduction to Project Lombok** | 减少样板代码：getter/setter、构造器、懒加载 getter、值对象、`@Value`、Builder、受检异常、`@Cleanup`、日志、`@Synchronized` |
> | 二 | **Using Lombok's @Getter for Boolean Fields** | `boolean` / `Boolean` 字段的 getter 命名规则与两个边界情况 |
> | 三 | **Using Lombok's @Builder Annotation** | 类上与方法上的 `@Builder`、`toBuilder` |
> | 四 | **Lombok @Builder with Inheritance** | `@Builder` 遇继承的问题与三种解法，及 1.8 的 `@SuperBuilder` |
> | 五 | **Lombok Builder with Default Value** | `@Builder.Default` 的坑，`toBuilder` 如何救场 |
> | 六 | **Lombok Builder with Custom Setter** | 手工编写 Builder 的一部分来自定义它 |
>
> 一句话定位：Lombok **在构建过程中自动生成 Java 字节码并加入 `.class` 文件**，从而让源码保持极简。

> [!warning] 语料说明
> 六篇均为纯文本大纲，**所有代码块（Maven 坐标、示例类、编译后代码）在抽取中丢失**。
> 凡为便于复习补出的坐标 / 代码 / API，统一置于 `> [!note] 补充` 块中，不与原文混淆。

> [!warning] 原文编号异常（全部原样保留，不重排）
> - 第一篇：出现**两个编号 7**（`7. The Builder Pattern` 与 `7. Checked Exceptions Burden`）；第 6 节写法为 **`6、value`**（顿号风格）。
> - 第二篇：**缺第 1 节**（从 `2. Maven Dependency` 开始）。
> - 第三篇：**缺第 1、2 节**（从 `3. Using @Builder on a Class` 开始）。
> - 第四篇：**缺第 1 节**（从 `2. Lombok @Builder and Inheritance` 开始）。
> - 第五篇：仅有 `5.` 与 `7.`（缺 1-4、6）。
> - 第六篇：仅有 `4.`（缺 1-3）。

> [!tip] 复习建议
> 抓住两类知识：**① 注解 → 生成了什么**（记忆型）；**② 那些"看起来没事其实会出 bug"的规则**（理解型）：
> - 懒 getter 的线程安全与 null 判定语义；
> - `boolean` getter 命名冲突（同名字段、两个字段同名访问器）；
> - `@Builder` 遇继承不含父类字段；
> - `@Builder.Default` 在无参构造下失效。

## 目录概览

| 编号 | 小节 | 所属 |
|---|---|---|
| 1-5、6、7、7、8-10 | Avoid Repetitive Code / Getters-Setters / Lazy Getter / Value Classes / Core Java Boilerplate / value / Builder Pattern / Checked Exceptions / Cleanup / Logger / Thread-Safer | 篇一 |
| 2、3(3.1/3.2)、4 | @Getter 与 boolean 字段 | 篇二 |
| 3、4 | @Builder 用在类上 / 方法上 | 篇三 |
| 2(2.1-2.3)、3(3.1/3.2) | @Builder 与继承 / @SuperBuilder | 篇四 |
| 5、7 | @Builder.Default / Using toBuilder | 篇五 |
| 4 | Customizing Lombok Builders | 篇六 |

---

## 第一篇 Introduction to Project Lombok

### 1. Avoid Repetitive Code

原文要点：

1. **它的工作原理是在构建过程中自动生成 java 字节码，加入到 `.class` 文件中**。
2. **`provided` 只是表示在 build 阶段加入 Lombok 依赖，在运行时不会**（需要）。

> [!note] 核心考点（必背）：Lombok 的两个基础事实
> | 事实 | 说明 |
> |---|---|
> | **作用时机** | **构建期**（编译阶段），**直接生成字节码写进 `.class` 文件**——**不是运行时反射**，因此没有反射开销 |
> | **依赖范围** | **`provided`**（Maven scope）或 Gradle 的 `compileOnly` + `annotationProcessor`：编译期需要，运行期不需要 |
>
> ```xml
> <dependency>
>     <groupId>org.projectlombok</groupId>
>     <artifactId>lombok</artifactId>
>     <version>1.18.30</version>
>     <scope>provided</scope>
> </dependency>
> ```
> **推论**：因为是编译期改写 AST，所以 **IDE 必须装 Lombok 插件**才能在编辑器里看到那些"不存在的方法"（否则一片红线但能编译通过）。

> [!warning] 易错点
> 把它当成运行时依赖（去掉 `provided`）不是致命错误，但会把仅编译期使用的东西打进运行包；反之若完全没配 annotationProcessor（Gradle 场景），则**编译直接失败**。

### 2. Getters/Setters, Constructors – So Repetitive

原文要点：

1. 示例：**JPA 类**（代码块丢失）；**使用 Lombok**（代码块丢失）。
2. **`@Getter` 和 `@Setter` 会自动生成 getter/setter 方法**；**`@NoArgsConstructor` 会生成空参数的构造函数**。
3. **如果需要更改 setter/getter 函数的可见性，使用如下**（代码块丢失）。

> [!note] 核心考点：三个基础注解 + 可见性控制
> ```java
> @Getter @Setter                       // 生成全部 getter/setter
> @NoArgsConstructor                    // 生成无参构造
> public class User { private Long id; private String name; }
>
> @Getter(AccessLevel.PROTECTED)        // ① 类/字段上均可指定可见性
> @Setter(AccessLevel.PRIVATE)
> ```
> | 注解 | 生成物 |
> |---|---|
> | **`@Getter`** | getter 方法 |
> | **`@Setter`** | setter 方法 |
> | **`@NoArgsConstructor`** | **无参构造器**（JPA 实体必需，因为 ORM 靠反射 new 实例） |
> | `@AllArgsConstructor` | 全参构造器 |
> | `@AccessLevel.xxx` | **控制生成方法的可见性**（PUBLIC/PROTECTED/PACKAGE/PRIVATE/NONE） |
>
> **JPA 场景为何特别适合？** 实体类需要"无参构造 + 全套 getter/setter"，几乎全是样板，Lombok 一行搞定。

### 3. Lazy Getter

原文要点：

1. **只有在 getter 方法返回 null 时（第一次访问）才去执行一定逻辑获取值，否则使用缓存返回**。
2. **可以看加入 `@Getter(lazy=true)` 编译后的代码**（代码块丢失）。

> [!note] 核心考点：`@Getter(lazy = true)` 的语义
> ```java
> public class LazyExample {
>     @Getter(lazy = true)
>     private final Map<String, Long> expensive = compute();   // 必须是 private final
> }
> ```
> **两条硬性前提**：
> 1. 字段必须是 **`private final`**（因为要缓存，final 保证只赋一次）；
> 2. 初始值通过一个**表达式/方法**提供。
>
> **执行逻辑**：首次调用 getter 时，判定"缓存是否为 null" → 是则计算并缓存 → 之后直接返回缓存值。
>
> **Lombok 生成的实现要点**（编译后）：它使用一个私有的 **`AtomicReference`** 来承载值，并用 CAS 保证**线程安全地只计算一次**；因此这种懒加载是**线程安全**的（普通手写"if (x==null) x=..."不是）。

> [!warning] 易错点
> - `@Getter(lazy=true)` **不能用于非 final 字段**；
> - 计算过程抛异常时，异常会被传播，且**不会缓存部分结果**；
> - 不要与 Jackson/持久化工具的反射字段读取混用（它们直接读字段会绕开安全性初始值 = null）。

### 4. Value Classes/DTO's

原文要点：

1. **假设有 DTO，它是不可变的，即所有成员变量都是 `final` 的**。
2. **`@RequiredArgsConstructor` 会生成一个构造函数，它包含所有的成员变量**；**`@NonNull` 修饰成员变量会让构造函数检查是否为空并对空值抛出 `NullPointerException`**；**同样，对 non-final 变量使用 setter 方法时，setter 方法也会有类似检查**。
3. **`@Accessors(fluent = true)` 让 getter 方法的命名从 `getAuthToken()` 变成简单的 `authToken()`**。
4. **`@Accessors(fluent = true)` 也会让非 final 的成员变量的 setter 方法命名简化为同变量名**。

> [!note] 核心考点：不可变 DTO 的四件套
> ```java
> @RequiredArgsConstructor
> @Accessors(fluent = true)
> public class AuthDto {
>     @NonNull private final String authToken;   // final → 进 RequiredArgsConstructor
>     @NonNull private String remark;            // non-final → setter 也有 null 检查
> }
> ```
> | 注解 | 效果 |
> |---|---|
> | **`@RequiredArgsConstructor`** | 生成包含**所有必需字段**（`final` 且未初始化、`@NonNull` 字段）的构造器 |
> | **`@NonNull`** | **构造器**里做 null 检查并抛 **`NullPointerException`**；**setter** 也做同样检查 |
> | **`@Accessors(fluent = true)`** | getter：`getAuthToken()` → **`authToken()`**；setter：`setRemark(x)` → **`remark(x)`**（与变量名同名） |
>
> **为什么要 DTO 不可变**：线程安全、可安全放入集合/缓存、无"半成品对象"。

> [!warning] 易错点
> `@RequiredArgsConstructor` 的"required"定义是有讲究的：**final 未赋值字段 + `@NonNull` 字段**。已赋初值的 final 字段**不会**进入构造器；这一点常与"全参构造"混淆。

### 5. Core Java Boilerplate

原文要点：

1. **使用类级别如下注解，可自动生成 `toString()`、`equals()` 和 `hashCode()`**。
2. **假设需要在以上方法中考虑该类父类变量的影响，可使用属性 `callSuper = true`**。
3. **`@ToString(exclude = {"events"})` 用于排除某些字段作为 `toString()` 返回值**。
4. **`@EqualsAndHashCode(of = {"authToken"})`：当生成 `equals()` 和 `hashCode()` 时，只考虑字段 `authToken`**。

> [!note] 核心考点：类级三兄弟 + 两个关键属性
> ```java
> @ToString(exclude = {"events"})
> @EqualsAndHashCode(of = {"authToken"}, callSuper = true)
> public class Session { ... }
> ```
> | 注解 | 生成 |
> |---|---|
> | `@ToString` | `toString()` |
> | `@EqualsAndHashCode` | `equals()` + `hashCode()` |
> | `@Data` | 以上 + `@Getter`/`@Setter`/`@RequiredArgsConstructor` 的组合 |
>
> | 属性 | 含义 |
> |---|---|
> | **`exclude = {...}`** | **排除**指定字段（`@ToString` 常用，避免打印大集合/循环引用） |
> | **`of = {...}`** | **只包含**指定字段参与 `equals`/`hashCode` |
> | **`callSuper = true`** | **把父类的字段也纳入**（`equals`/`hashCode`/`toString` 都会调用 super 版本） |
>
> **默认不带 `callSuper`（值为 false）**：这意味着**父类字段不参与比较**——这是最容易踩的坑：两个对象父类字段不同但被判为相等。
> **同时，`exclude` 循环引用（双向关联的集合）不排除会导致 `toString()` 无限递归 `StackOverflowError`。**

### 6、value（原文编号为"6、value"）

- **使用 `@Value` 注解的类，其中所有域会自动使用 `private final` 修饰，不会生成 setter，类也会声明为 `final`**；
- **并且自动生成 `toString()`、`equals()` 和 `hashCode()`，`getter()` 和带有所有变量的构造函数会自动生成**；
- **`@Value` 是以下注解的简写**（原文原句保留）：
  ```
  final @ToString @EqualsAndHashCode @AllArgsConstructor @FieldDefaults(makeFinal = true, level = AccessLevel.PRIVATE) @Getter
  ```

> [!note] 核心考点：`@Value` = 不可变值对象的一键生成
> | 效果 | 说明 |
> |---|---|
> | 字段变 `private final` | 由 `@FieldDefaults(makeFinal = true, level = PRIVATE)` 完成 |
> | **不生成 setter** | 因为不可变 |
> | 类本身 `final` | 不可被继承（配合不可变语义） |
> | 生成 toString / equals / hashCode / getter / 全参构造 | 由 `@ToString` / `@EqualsAndHashCode` / `@AllArgsConstructor` / `@Getter` 完成 |
>
> **`@Value` 与 **Record** / [[AutoValue]] 的对比**：
> | 方案 | 机制 | 特点 |
> |---|---|---|
> | `@Value` | Lombok 编译期改写 | 源码最简，依赖插件 |
> | AutoValue | 生成**源码子类** | 生成代码可读、无插件依赖魔术，但需写抽象类 |
> | `record` | Java 16 语言级 | 最干净，但继承/JPA 支持弱 |

### 7. The Builder Pattern（原文第一个编号 7）

原文要点：

1. **假设不想给该 Bean 的变量加入相应的 setter 方法，但是将其作为构造函数的参数，其参数个数又太多，不是最佳实践**。
2. **因此，需要增加一个 builder 方法**（代码块丢失）。
3. **使用 `@Builder` 注解自动生成一个 builder 方法**（代码块丢失）。
4. **之后可如下使用**（代码块丢失）。

> [!note] 核心考点：Builder 解决的两个问题
> ```java
> @Builder
> public class Widget { private final String name; private final int size; }
>
> Widget w = Widget.builder().name("gear").size(3).build();
> ```
> | 不用 setter | 太多参数的全参构造 | Builder |
> |---|---|---|
> | 破坏不可变性 | 参数**顺序易错**且不可读 | **链式、具名、可只读** |
>
> ⇒ "'可变 setter' 与 '十几个参数的构造函数'都不是最佳实践"，Builder 是两条路的折中。 See 篇三/四/五/六 展开。

### 7. Checked Exceptions Burden（原文第二个编号 7，编号重复）

原文要点：

1. **下面的代码中异常如果不发生，catch 代码就会很冗余**（代码块丢失）。
2. **使用如下方式代替，它编译时自动生成 catch**（代码块丢失）。

> [!note] 核心考点：`@SneakyThrows`
> ```java
> @SneakyThrows
> public void write(String file) {
>     Files.writeString(Path.of(file), "hi");   // IOException 无需 try/catch 也无需 throws
> }
> ```
> | 项 | 说明 |
> |---|---|
> | 注解 | **`@SneakyThrows`** |
> | 效果 | **编译期**把受检异常"伪装"成非受检抛出，**无需写 `throws` 也无需 try/catch** |
> | 代价 | **绕过了编译器检查**：调用方不知道可能抛出什么，属于"欺骗型"便利 |
>
> **争议点（复习价值高）**：老版 JVM 因为缺少 `throws` 泛化/try with resources 而流行；现代写法多数场合应倾向于显式处理，或用 `WrappedException`，避免吞掉语义。

### 8. Ensure Your Resources are Released

原文要点：

1. **Java 7 中有 try-with-resources 去自动释放资源**，**Lombok 有代替的方法 `@Cleanup`**。
2. **`@Cleanup` 注解表示资源使用完成后会自动调用清理方法，默认方法名为 `close()`**（代码块丢失）。

> [!note] 核心考点
> ```java
> @Cleanup InputStream in = new FileInputStream(file);   // 作用域结束时自动 in.close()
> ```
> | 对比 | try-with-resources | `@Cleanup` |
> |---|---|---|
> | 引入版本 | Java 7 | Lombok |
> | 要求 | 实现 `AutoCloseable` | 有清理方法即可（**默认 `close()`**，可用 `@Cleanup("methodName")` 指定） |
> | 释放时机 | 块结束 | **变量作用域结束**（由 Lombok 插入 try/finally） |
>
> ⇒ **优先用 try-with-resources**（语言级、标准）；`@Cleanup` 的价值在于**老 codebase 或需要自定义清理方法名**的场景。

### 9. Annotate Your Class To Get a Logger

- **使用如下方式加入 logger**（代码块丢失）。

> [!note] 补充：三种日志注解
> | 注解 | 产物字段 |
> |---|---|
> | **`@Slf4j`**（最常用） | `private static final Logger log = LoggerFactory.getLogger(X.class);` |
> | `@Log4j2` | Log4j2 的 `logger` |
> | `@CommonsLog` / `@Log` / `@JBossLog` 等 | 各自框架的实现 |
>
> ```java
> @Slf4j
> public class Service { public void m() { log.info("hi"); } }
> ```
> 与 **Blade** 的做法呼应：那边是"内置 slf4j + 默认实现"，这边是"一行注解生成 logger 字段"。

### 10. Write Thread-Safer Methods

原文要点：

1. **对于 `synchronized` 关键字，是使用 `this` 加锁**；**此时如果其他客户端也让带有 `synchronized` 关键字修饰方法的实例去作为锁对象，可能产生死锁**。
2. **此时使用 `@Synchronized`**（代码块丢失）。
3. **编译后**（代码块丢失）。

> [!note] 核心考点：`synchronized` vs `@Synchronized`
> | 写法 | 锁对象 | 风险 |
> |---|---|---|
> | `synchronized` 方法 | **`this`** | 外部代码 `synchronized(instance){...}` 可**抢占同一把锁** → 可能死锁/干扰 |
> | **`@Synchronized`** | **一个私有的 `Object` 字段**（自动生成） | **外部拿不到这个锁对象** → 避免耦合与死锁 |
>
> ```java
> @Synchronized
> public void doWork() { ... }        // 编译后：synchronized($lock) { ... }，$lock 为私有锁
> ```
> **本质**：把锁对象由"公开的 this"换成"私有的 $lock"，从而切断外部代码的干扰路径——这就是本节标题"Write Thread-Safer Methods"的含义。

> [!warning] 易错点
> 静态方法上的 `@Synchronized` 使用**类级私有锁**（`$LOCK`）；实例方法用 `$lock`。两者互不影响。

---

## 第二篇 Using Lombok's @Getter for Boolean Fields

> [!tip] 本篇定位
> 一个很小但极容易出错的知识点：**`@Getter` 生成的布尔访问器到底叫什么**。
> 本篇编号不完整：**缺第 1 节**。

### 2. Maven Dependency（本篇缺第 1 节）

> [!warning] 原文此处缺失
> 只有标题，**坐标丢失**（同第一篇的范围，`provided`）。

### 3. Using @Getter on a boolean Field

原文要点：

1. **以下代码会在编译时生成 `isRunning()` 方法**（代码块丢失）。
2. **之后可以使用 `isRunning()`，即使我们没有写它**。

> [!note] 核心结论
> ```java
> @Getter
> public class Runner {
>     private boolean running;      // 生成 boolean isRunning()
> }
> ```
> **规则一：基本类型 `boolean` → 访问器名前缀为 `is`**（JavaBeans 规范），因此 `running` → **`isRunning()`**。

#### 3.1 A boolean Field Having the Same Name as its Accessor

- **假设变量名就叫 `isRunning`**，**Lombok 不会生成一个方法 `isIsRunning`**，**反而仍然使用 `isRunning()` 作为方法名**。

> [!note] 核心考点（经典陷阱）
> ```java
> @Getter
> public class Runner {
>     private boolean isRunning;    // 生成的仍然是 isRunning() —— 不是 isIsRunning()
> }
> ```
> | 字段名 | 生成的方法 |
> |---|---|
> | `running` | `isRunning()` |
> | **`isRunning`** | **`isRunning()`**（**不会重复前缀**） |
>
> **原因**：Lombok 识别到字段名已经以 `is` 开头且后跟大写字母，就不再追加前缀。
> **副作用**：字段与 getter 同名，虽然是合法 Java，但会让人困惑；团队通常约定**布尔字段不要用 `is` 前缀**。

#### 3.2 Two boolean Fields with the Same Accessor Name

- **由于为两个变量都生成 getter 会重名**，**这种情况下，Lombok 只会为一个变量创建 getter，按变量声明的顺序**。

> [!note] 核心考点
> ```java
> @Getter
> public class Runner {
>     private boolean running;      // ← 声明在前 → 生成 isRunning()
>     private boolean isRunning;    // ← 冲突，不生成（或报错，取决于版本/配置）
> }
> ```
> | 情况 | 结果 |
> |---|---|
> | `running` 与 `isRunning` 同时存在 | **两者目标方法名都是 `isRunning()` → 冲突** |
> | Lombok 的处理 | **只为其中一个生成 getter，按变量声明顺序**（原文明确） |
>
> **这是静默失败**：代码能编译，但**第二个字段拿不到 getter**，往往表现为"明明加了注解却 `cannot find symbol`"。

> [!warning] 易错点
> 排错方法：给其中一个字段改名，或显式用 `@Getter(AccessLevel.NONE)` 关掉其一。不要依赖"声明顺序"这种隐式规则。

### 4. Using @Getter on a Boolean Field

- **如果是 `Boolean`（包装类型）而不是基本类型 `boolean`，生成的 getter 方法名不是 `isXXX`，而是 `getXxx`**。

> [!note] 核心考点：boolean vs Boolean 的命名差异（必背）
> | 字段类型 | 生成方法 |
> |---|---|
> | **`boolean`（基本类型）** | **`isRunning()`** |
> | **`Boolean`（包装类型）** | **`getRunning()`** |
>
> **为什么？** JavaBeans 规范里 `is` 前缀只用于 primitive boolean；包装类型本质是对象，走普通 getter 规则。
> 这与 [[JSON]] 序列化/反序列化也有关系：Jackson 等按 getter 名推断属性名，改包装类型会让 JSON 字段名从 `running` 变成……取决于序列化器实现。

> [!question] 自测
> 把 `private boolean active` 改成 `private Boolean active` 会连带影响什么？（getter 名从 `isActive()` 变 `getActive()`；依赖该 getter 的框架——如 Spring Bean 属性绑定、Jackson、JSF——看到的属性名可能随之改变。）

---

## 第三篇 Using Lombok's @Builder Annotation

> [!tip] 本篇定位
> 展开第一篇第 7 节提到的 `@Builder`：类上与**方法上**两种用法 + `toBuilder`。
> 本篇编号不完整：**缺第 1、2 节**。

### 3. Using @Builder on a Class（本篇缺第 1、2 节）

原文要点：

1. 示例（代码块丢失）；**生成 builder/getter**（代码块丢失）。
2. **如果想拷贝 `Widget` 对象，可使用 `@Builder()` 中加入 `toBuilder = true`，去生成一个额外的 Builder 类**，**该 Builder 拥有使用所调用实例的属性初始化的值**；**该类是 `Widget` 的一个内部类**，**它的命名为 `xxxBuilder`**（原文表述）。

> [!note] 核心考点
> ```java
> @Builder(toBuilder = true)
> public class Widget {
>     private final String name;
>     private final int size;
> }
>
> Widget w1 = Widget.builder().name("gear").size(3).build();
> Widget w2 = w1.toBuilder().size(5).build();     // ① 基于 w1 拷贝并改一个字段
> ```
> | 要素 | 说明 |
> |---|---|
> | `@Builder` 生成物 | 一个名为 **`WidgetBuilder`** 的**静态内部类** + 静态 `builder()` 方法 + 各字段的同名链式方法 + `build()` |
> | **`toBuilder = true`** | 额外生成一个 **`toBuilder()` 实例方法**：返回**用当前对象属性值预填充**的 Builder |
> | 典型场景 | **"拷贝并修改"**（不可变对象的常见需求） |
>
> 命名规律：生成类是 **`<类名>Builder`**（即原文的 `xxxBuilder`）。

### 4. Using @Builder on a Method

原文要点：

1. **假设想给某个类生成 Builder，但是没有权限修改类代码或者扩展类**（代码块丢失）。
2. 示例：**假设想给该类增加 Builder，但是我们没有它的代码**（代码块丢失）。
3. **此时使用在方法上加入 `@Builder`**，**此时会生成一个用于构建 `ImmutableClient` 的 builder 类，通过调用 `builderMethodName` 指定的方法名 `builder()`**（代码块丢失）。

> [!note] 核心考点：给"改不了源码的类"加 Builder
> ```java
> public class Factory {
>     @Builder(builderMethodName = "builder")
>     public static ImmutableClient create(String url, int timeout) {
>         return new ImmutableClient(url, timeout);
>     }
> }
>
> ImmutableClient c = Factory.builder().url("http://x").timeout(5).build();
> ```
> | 配置项 | 作用 |
> |---|---|
> | **`builderMethodName`** | 指定生成出来的**静态入口方法名**（本例为 `builder()`） |
> | `buildMethodName` | 指定"构造对象"的方法名（默认 `build`） |
>
> **适用场景**：第三方类、`final` 类、无法加注解的类——把它们包一层静态工厂方法即可获得 Builder。

---

## 第四篇 Lombok @Builder with Inheritance

> [!tip] 本篇定位
> `@Builder` 最著名的问题：**继承场景下不包含父类字段**。本篇给三种解法。
> 本篇编号不完整：**缺第 1 节**。

### 2. Lombok @Builder and Inheritance（本篇缺第 1 节）

#### 2.1 Defining the Problem

- **假设子类注解了 `@Builder` 并扩展于一个父类**，**编译时会有如下问题**（代码块丢失）；**这是因为 Lombok 不会考虑父类的变量**。

> [!note] 核心考点（必背）
> ```java
> public class Parent { private String parentName; }
>
> @Builder
> public class Child extends Parent { private String childName; }
>
> Child.builder().childName("c").parentName("p").build();   // ❌ 编译错误：parentName 不存在
> ```
> **根因**：**`@Builder` 只扫描当前类的字段**，不去解析父类。因此生成的 `ChildBuilder` 里只有 `childName()`，**没有 `parentName()`**。
> 这是 Lombok `@Builder` 历史上最常被吐槽的限制。

#### 2.2 Solving the Problem

原文要点：

1. **可以手动生成一个构造器，其中使用 `super()` 初始化父类变量**，**之后，在构造器上注解 `@Builder`**。
2. **会生成一个 `Child` 类的 Builder 类**（代码块丢失）。

> [!note] 核心考点：解法一 —— 手写构造器 + 构造器上的 `@Builder`
> ```java
> public class Child extends Parent {
>     private String childName;
>
>     @Builder                                   // ① 注解打在构造器上（不是类上）
>     public Child(String parentName, String childName) {
>         super(parentName);                     // ② 用 super() 初始化父类字段
>         this.childName = childName;
>     }
> }
> ```
> **原理**：`@Builder` 可以放在**构造器**上，此时它按**构造参数**生成 Builder（而不是按字段）。只要把父类字段也写进构造参数，Builder 就自动包含它们。
> **收益**：`Child.builder().parentName("p").childName("c").build()` 可用。

#### 2.3 Making Multiple @Builders Coexist

原文要点：

1. **假设 `Parent` 类也注解了 `@Builder`**，**那么上述代码会抛出异常**（代码块丢失）。
2. **解决方法：将 `Child` 的构造函数上的 `@Builder` 注解使用 `builderMethodName` 属性覆盖默认的 build 方法名**。

> [!note] 核心考点：解法二 —— 用 `builderMethodName` 消冲突
> ```java
> @Builder
> public class Parent { private String parentName; }
>
> public class Child extends Parent {
>     private String childName;
>     @Builder(builderMethodName = "childBuilder")    // ← 换个名字
>     public Child(String parentName, String childName) { super(parentName); this.childName = childName; }
> }
>
> Child.childBuilder().parentName("p").childName("c").build();
> ```
> **为什么会冲突？** 父子各自生成一个叫 **`builder()` 的静态方法** → **子类无法同时保留两个同名静态方法** → 报错。
> **解决**：给子类的入口改名（`builderMethodName`）。

### 3. Lombok @SuperBuilder and Inheritance

- **Lombok 1.8 引入 `@SuperBuilder`**。

#### 3.1 Applying the Annotations

原文要点：

1. **使用如下方式注解，我们得到一个可以用于子类的 builder，并且它也包含父类属性**（代码块丢失）。
2. **`@SuperBuilder` 和 `@Builder` 不能混合使用**。

> [!note] 核心考点：解法三（官方正解）
> ```java
> @SuperBuilder
> public class Parent { private String parentName; }
>
> @SuperBuilder
> public class Child extends Parent { private String childName; }
> ```
> | 要求 | 说明 |
> |---|---|
> | **父子都加 `@SuperBuilder`** | 缺父类不行（它要从 `<?>` 泛型的 builder 继承） |
> | **不能与 `@Builder` 混用** | 原文明确：两者**不可混合** |
> | 引入版本 | **Lombok 1.8+** |

#### 3.2 Using the Builder

- **`@SuperBuilder` 的行为和使用 `@Builder` 一样，使用 `builder()` 方法即可**（代码块丢失）。

> [!note] 核心结论
> ```java
> Child c = Child.builder().parentName("p").childName("c").build();   // 父类字段也在
> ```
> 三层以上继承同理：链上每个类都加 `@SuperBuilder` 即可逐级累积字段。
> **选型建议**：有继承时用 **`@SuperBuilder`**（比 2.2 手写构造器更省事，也不必处理 2.3 的重名冲突）。

---

## 第五篇 Lombok Builder with Default Value

> [!tip] 本篇定位
> 承接第三、四篇：`@Builder` 让默认值字段**失效**的坑，以及 `toBuilder` 如何救场。
> 本篇编号仅存 `5.` 与 `7.`（缺 1-4、6）。

### 5. Lombok's Builder.Default Annotation

原文要点：

1. 示例（代码块丢失）。
2. **Lombok v1.16.16 后，可使用如下 `@Builder` 注解**（代码块丢失）。
3. **默认值会在 `builder()` 方法调用后赋给这些成员变量**；**如果不使用 `@Builder.Default`，即使给 `name` 赋值 `"foo"`，那么 `build()` 方法后这个初始化也会失效**。
4. **但是上述方法对于无参的构造函数不会赋予默认值**，**如下 case 会失败**（代码块丢失）。

> [!note] 核心考点：两个层级的"默认值失效"
> ```java
> @Builder
> public class Pojo {
>     @Builder.Default private String name = "foo";   // ① 必须加注解，否则失效
>     @Builder.Default private List<String> items = new ArrayList<>();
> }
> ```
> | 场景 | 不加 `@Builder.Default` | 加了 `@Builder.Default` |
> |---|---|---|
> | `Pojo.builder().build()` | **字段是 null / 0 / false**（字段初始化器被"移走"了） | **取到默认值 `"foo"`** ✅ |
> | `new Pojo()`（无参构造） | 有初始值 | **仍然没有默认值** ❌（见下） |
>
> **为什么原本会失效？** `@Builder` 会把生成 Builder 所需的**静态 `$default$xxx()` 方法**与原字段的初始化器关联；没有 `@Builder.Default` 时，Lombok 不知道要把初始值用作 builder 的默认，于是 **build() 出来的对象该字段为空**。
>
> **第二层坑（必背）**：`@Builder.Default` **只对 builder 路径生效**——**直接 `new Pojo()` 时，字段初始化会因为被移走到静态方法中而失效**。这就是原文所说"对于无参的构造函数不会赋予默认值，会失败"。

> [!warning] 易错点
> 这是 Lombok 里最隐蔽的坑之一：加了 `@Builder.Default` 之后 **`new Pojo()` 反而拿不到默认值**，与直觉相反。若两者都需要，应把类设计为**只有 builder 入口**（私有化无参构造）。

### 7. Using toBuilder（本篇缺第 6 节）

原文要点：

1. **`@Builder` 支持从一个原始的实例通过 builder 去生成另一个实例**；**使用这种方式，就可以让上面的 case 通过**（代码块丢失）。
2. **`toBuilder()` 的调用是通过一个现有的对象实例**，**它根据现有对象实例生成 builder**，**该 builder 带有现有对象的属性值**，**因此调用 `build` 后会有默认值**；**下面两个 case 都能通过**（代码块丢失）。

> [!note] 核心考点：`toBuilder = true` 如何救场
> ```java
> @Builder(toBuilder = true)
> public class Pojo {
>     @Builder.Default private String name = "foo";
> }
>
> Pojo base = Pojo.builder().build();        // ① 先正常用 builder 取到默认值 "foo"
> Pojo copy = base.toBuilder().build();      // ② 基于现有实例的 builder → 属性被预填充 → 有默认值
> ```
> | 调用链 | 是否有默认值 |
> |---|---|
> | `Pojo.builder().build()` | ✅（有 `@Builder.Default`） |
> | **`new Pojo()`** | ❌（第 5 节所指的失败 case） |
> | **`existing.toBuilder().build()`** | ✅（builder 被现有实例的属性**预填充**） |
>
> **结论**：想在不暴露无参构造的前提下做"拷贝并修改"，`toBuilder` 是可靠路径（与第三篇 3. 节的用法一致）。

---

## 第六篇 Lombok Builder with Custom Setter

> [!tip] 本篇定位
> 最后一块拼图：**Builder 也可以自己写一部分**。
> 本篇编号仅存 `4.`（缺 1-3）。

### 4. Customizing Lombok Builders

原文要点：

1. **自定义 builder 很简单**，**自己写 builder 的某些部分，`@Builder` 就不会生成那些部分**（代码块丢失）。
2. **如果按照原先方式调用，会报错**，**因为此时只有 `text` 或者 `file` 方法其中之一可以被调用**（代码块丢失）。

> [!note] 核心考点：部分手写覆盖
> ```java
> public class Message {
>     @Builder
>     public static MessageBuilder builder() { ... }        // 手写入口
>
>     public static class MessageBuilder {
>         private String text;
>         private File file;
>         public MessageBuilder text(String text) { this.text = text; return this; }
>         public MessageBuilder file(File file)  { this.file = file;  return this; }
>         public Message build() {
>             if (text != null && file != null) throw new IllegalStateException("只能二选一");
>             return new Message(text, file);
>         }
>     }
> }
> ```
> **规则**：**自己写了什么，`@Builder` 就不再生成什么**（只补齐缺失的部分）。
> 因此像示例中的"**互斥参数校验**"可以在 `build()` 里实现——**这类跨字段约束是自动生成的代码做不到的**，正是自定义 Builder 的意义。
>
> | 自定义场景 | 做法 |
> |---|---|
> | 校验入参互斥 / 组合约束 | 自定义 `build()` |
> | 给 builder 字段加校验逻辑 | 自定义对应的 setter 方法 |
> | 改 `builder()` 入口行为 | 自定义静态 `builder()` |
>
> **副作用（原文第 2 点）**：一旦改了签名/约束，**原先的调用方式可能报错**（例如同时调用 `text` 和 `file`）——这是**故意的**：用编译/运行时错误表达业务规则。

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> **基础篇**
> 1. Lombok 在什么时候起作用？产物落到哪里？
> 2. Maven scope 应该配成什么？为什么？
> 3. `@Getter` / `@Setter` / `@NoArgsConstructor` 各自生成什么？
> 4. 如何改变生成的 getter/setter 的可见性？
> 5. `@Getter(lazy=true)` 的触发条件与两个硬性前提是什么？
> 6. `@RequiredArgsConstructor` 包含哪些字段？
> 7. `@NonNull` 在构造器和 setter 里分别做什么？
> 8. `@Accessors(fluent=true)` 让方法名发生什么变化？
> 9. `@ToString(exclude=...)` 与 `@EqualsAndHashCode(of=...)` 的区别？
> 10. 为什么 `callSuper` 默认是 false 会带来问题？不排除双向关联字段会怎样？
> 11. `@Value` 做了哪些事情？它是哪些注解的简写？
> 12. 为什么需要 Builder（相对 setter 与全参构造）？
> 13. `@SneakyThrows` 的作用与代价是什么？
> 14. `@Cleanup` 与 try-with-resources 的区别？
> 15. 常用的日志注解是哪个？它生成什么字段？
> 16. `@Synchronized` 相比 `synchronized` 的改进是什么？
>
> **boolean getter**
> 17. `boolean` 字段生成的访问器叫什么？`Boolean` 呢？
> 18. 字段名就叫 `isRunning` 时会生成什么？
> 19. 两个字段映射到同一个访问器名会怎样？Lombok 怎么处理？
>
> **Builder**
> 20. `@Builder` 生成的是哪个类？命名规律是什么？
> 21. `toBuilder = true` 提供什么能力？
> 22. 如何给无法修改源码的类加 Builder？用哪个属性指定入口方法名？
> 23. `@Builder` 遇继承有什么问题？根因是什么？
> 24. 手写构造器 + 构造器上的 `@Builder` 是怎么解决继承问题的？
> 25. 父子都用 `@Builder` 为什么会冲突？怎么改？
> 26. `@SuperBuilder` 从哪个版本引入？有什么使用限制？
> 27. 为什么 `@Builder.Default` 是必需的？不加会怎样？
> 28. 加了 `@Builder.Default` 后，`new Pojo()` 能拿到默认值吗？为什么？
> 29. `toBuilder` 为什么能让默认值生效？
> 30. 自定义 Builder 的规则是什么？典型用途是什么？

## 相关笔记

- **Lombok**
- **Builder模式**
- **JavaBeans**
- **不可变对象**
- [[AutoValue]]
- **Record**
- **注解处理器**
- [[Maven]]
- **日志框架**
- **线程安全**
- **值对象**
