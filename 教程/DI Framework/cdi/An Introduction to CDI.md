---
title: "CDI 入门与 Portable Extension"
source: "1f1782face3ca29f.txt"
author: ""
tags:
  - Java/依赖注入
  - Java/CDI
  - Flyway
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 2686
---

# CDI 入门与 Portable Extension

> [!abstract] 全篇主线
> 本文件覆盖 **CDI**（Contexts and Dependency Injection）的两篇文档：
>
> | 成员文档 | 内容 |
> |---|---|
> | **An Introduction to CDI (Contexts and Dependency Injection) in Java** | 从"手写 DI"到 CDI：`beans.xml`、三种注入方式、`@Default`/`@Alternative`、`@Named`、`@Produces`，并用 **Weld** 在纯 Java SE 下跑起来 |
> | **CDI Portable Extension and Flyway** | 用 **CDI Portable Extension** 机制，在容器启动过程中"改写元数据"，把非 CDI 的 **Flyway** 变成可被容器管理的 Bean |
>
> 一句话定位：CDI 是一个**依赖注入框架**，它允许我们**通过特定领域的生命周期上下文来管理有状态组件的生命周期**，并**以类型安全（type-safe）的方式将组件（服务）注入到客户机对象中**。

> [!warning] 语料说明
> 两篇均为纯文本大纲，**所有代码块（Maven 坐标、Java 类、配置）在抽取中丢失**。
> 凡为便于复习补出的坐标 / 代码 / API，统一置于 `> [!note] 补充` 块中，不与原文混淆。

> [!warning] 原文编号异常（原样保留）
> - 第一篇：编号 `1,2,3(3.1-3.5),4,5,6,7` —— 完整。
> - 第二篇：**从 `2. What is a CDI Portable Extension?` 开始，缺第 1 节**。
> - 第二篇 3. 节中写作 "**CPI** API / CPI Container 实现"，应为 **CDI**（字母笔误），保留原文并标注。

> [!tip] 复习建议
> 第一篇是"**用 CDI**"，记住三种注入位置（构造 / 字段 / setter）+ 两个消歧注解（`@Default`/`@Alternative`）+ 一个工厂注解（`@Produces`）。
> 第二篇是"**扩展 CDI**"，核心是**五个容器启动事件**和 **`META-INF/services/javax.enterprise.inject.spi.Extension`** 这个 SPI 注册文件——它把第二篇和 **SPI** 的知识直接连通了。

## 目录概览

### 第一篇：An Introduction to CDI in Java

| 编号 | 小节 |
|---|---|
| 1 | 概述 |
| 2 | DYDI（Do-it-Yourself Dependency Injection） |
| 3.1 | The `beans.xml` File |
| 3.2 | The Service Classes |
| 3.3 | The Client Class |
| 3.4 | Building the `ImageFileProcessor` Object Graph with Weld |
| 3.5 | The `@Default` and `@Alternative` Annotations |
| 4 | Field Injection |
| 5 | Setter Injection |
| 6 | The `@Named` Annotation |
| 7 | The `@Produces` Annotation |

### 第二篇：CDI Portable Extension and Flyway

| 编号 | 小节 |
|---|---|
| 2（缺 1） | What is a CDI Portable Extension? |
| 3 | Maven Dependencies |
| 4 | Running Flyway In a Non-CDI Environment |
| 5 | CDI Container Initialization Events |
| 6.1 | Implementing the SPI Provider |
| 6.2 | Defining Observer Methods of Initialization Events |

---

## 第一篇 An Introduction to CDI (Contexts and Dependency Injection) in Java

### 1. 概述

- **CDI（Contexts and Dependency Injection）是一个依赖注入框架**。
- 它允许我们**通过特定领域的生命周期上下文（domain-specific lifecycle contexts）来管理有状态组件的生命周期**。
- 并且**以类型安全的方式将组件（服务）注入到客户机对象中**。

> [!note] 核心考点：名字里的两个词就是 CDI 的全部差异点
> | 关键词 | 含义 | 相对传统 DI 的增强 |
> |---|---|---|
> | **Contexts（上下文）** | bean 有**作用域/生命周期**（如 `@RequestScoped`、`@ApplicationScoped`、`@SessionScoped`） | 传统 DI 容器（如裸 **Guice**）多是"给我一个对象"，CDI 明确管理**有状态组件的存活期** |
> | **Dependency Injection（依赖注入）** | **类型安全**的注入 | 依赖 bean spec 的**类型 + 限定符**解析，而非字符串 id |
>
> 标准身份：CDI 是 **Java EE / Jakarta EE 的标准 DI 规范**（JSR-365 / CDI 2.0），参考实现是 **Weld**。

### 2. DYDI (Do-it-Yourself Dependency Injection)

原文要点：

1. **可以不用任何框架去实现 DI，通过工厂 / 创建者（factory/creator）将依赖关系传入类**。
2. **以上方式有很多模板代码**，**可通过 CDI 消除**。

> [!note] 核心结论：手写 DI 的样子 = 我们要消灭的东西
> ```java
> public class ImageFileProcessor {
>     private final ImageFileEditor editor;
>     public ImageFileProcessor(ImageFileEditor editor) {  // 依赖经构造函数传入：这就是 DI
>         this.editor = editor;
>     }
> }
> // 组装（这些 "创建者" 代码就是模板代码）
> public static void main(String[] args) {
>     ImageFileEditor editor = new PngFileEditor();
>     ImageFileProcessor p = new ImageFileProcessor(editor);
>     p.openFile("photo.png");
> }
> ```
> **手写 DI 的问题**：每加一层依赖，就要多写一层"new + 传入"；对象图越大，装配代码越失控。
> CDI 的价值：**把"装配"这件事交给容器**，源码里只剩 `@Inject`。

> [!question] 自测
> DI 的本质是什么？（**依赖由外部传入，而不是自己在内部 new。** 手写也好、框架也好，关键是把"创建"与"使用"分离。）

### 3. A Simple Example

- **通过 CDI 只需要通过一些简单的注解装饰服务类，并且在客户端类中定义相关的注入点（原文写为"注入掉"，应为"注入点"）**。

> [!warning] 原文疑似笔误
> "在客户端类中定义相关的注入**掉**"应为"**注入点（injection point）**"。保留原文不改。

#### 3.1 The "beans.xml" File

- **需要将 `beans.xml` 放入 `src/main/resources/META-INF/`**。
- **即使该文件没有定义任何 DI，也必须放在该目录**，**否则 CDI 无法运行**。

> [!warning] 核心考点（最高频）：`beans.xml` 的"存在即开关"
> ```
> src/main/resources/META-INF/beans.xml     ← 哪怕是空文件
> ```
> - **没有它 → CDI 整个不启用**（bean 不会被发现、注入全失败）。这是 CDI 初学者第一号故障。
> - 原因：`beans.xml` 是 **bean archive（bean 归档）标记**：容器靠它判断"这个 jar/目录要不要扫描"。
> - CDI 1.1 之后可以配 `bean-discovery-mode="annotated"` 只扫描带注解的类；**但文件依然必须在**。
>
> ```xml
> <?xml version="1.0" encoding="UTF-8"?>
> <beans xmlns="http://xmlns.jcp.org/xml/ns/javaee"
>        bean-discovery-mode="all" version="1.1">   <!-- 或 annotated -->
> </beans>
> ```

#### 3.2 The Service Classes

- **服务接口实现类**（原代码块丢失）。

> [!note] 补充
> ```java
> public interface ImageFileEditor { void edit(String file); }
>
> @Default                       // 或什么都不加（隐含 @Default）
> public class PngFileEditor implements ImageFileEditor { ... }
>
> @Alternative
> public class JpgFileEditor implements ImageFileEditor { ... }
> ```
> CDI 的服务类**不需要任何特殊基类或接口**——它就是个普通 POJO，靠类路径扫描被发现。

#### 3.3 The Client Class

- **通过 `@Inject` 在构造函数中注入**，**也可对某个变量（字段）注入，或者 setter 方法注入**。

> [!note] 核心考点：三种注入位置（对应 3.3 / 4 / 5）
> ```java
> public class ImageFileProcessor {
>     // ① 构造器注入（3.3）——推荐：不可变、依赖明确
>     @Inject
>     public ImageFileProcessor(ImageFileEditor editor) { this.editor = editor; }
>
>     // ② 字段注入（第 4 节）
>     @Inject private ImageFileEditor editor2;
>
>     // ③ Setter 注入（第 5 节）
>     @Inject public void setEditor(ImageFileEditor editor) { this.editor = editor; }
> }
> ```
> **取舍**：构造器注入最利于不可变性与单元测试；字段注入最省字但隐藏依赖；setter 注入适合可选依赖/循环场景。

#### 3.4 Building the ImageFileProcessor Object Graph with Weld

原文要点：

1. **我们不使用任何 Java EE server 去使用 CDI**，**而是使用 **Weld** 作为 DI 容器**，**它基于 Java SE**。
2. **但是上述代码会报错**，**因为不知道哪个 `ImageFileEditor` 的子类型需要被注入**。

> [!note] 核心考点一：为什么能用 Weld 在 Java SE 下跑 CDI
> CDI 是**规范**（`javax.enterprise.inject`），Weld 是**参考实现（RI）**。Weld 提供了 **`Weld SE`（ `org.jboss.weld.se` 相关 API）**，使得**不启动任何 Java EE 容器**也能 `new Weld().initialize()` 直接拿到容器——这也是本教程能做纯单元测试的前提。
> ```java
> Weld weld = new Weld();
> WeldContainer container = weld.initialize();           // 启动 SE 容器
> ImageFileProcessor p = container.select(ImageFileProcessor.class).get();
> p.openFile("photo.png");
> weld.shutdown();                                       // 用完关闭
> ```

> [!warning] 核心考点二（必背）：多个实现会导致 **ambiguous dependency** 报错
> `ImageFileEditor` 有 `PngFileEditor` / `JpgFileEditor` 两个实现类时，**CDI 无法决定注入哪一个 → 部署/启动失败**（`AmbiguousResolutionException`）。
> **这就是 3.5 要解决的问题。** 注意这与第 2 节手写 DI 的区别：手写时你在 main 里明确写了 `new PngFileEditor()`，永远不会"不知道选哪个"。

#### 3.5 The @Default and @Alternative Annotations

原文要点：

1. **为了解决这个问题，使用 `@Default` 注解注释一个接口的实现类**。
2. **`@Alternative` 表示被注释的类不会被 CDI 当做接口实现类**；**CDI 会寻找 `@Default`（默认会注解在每个类上）注解的类**——**即 `PngFileEditor` 作为实现类**。

> [!note] 核心考点（必背）
> | 注解 | 语义 |
> |---|---|
> | **`@Default`** | 内置的默认限定符（qualifier）。**任何没有显式 qualifier 的 bean 都自动带 `@Default`**——所以通常**不用显式写** |
> | **`@Alternative`** | 声明"我是备选"——**默认被排除出候选**，不会被注入；需要在 `beans.xml` 里用 `<alternatives>` 显式启用后才生效 |
>
> ⇒ 本例的解析结果：**`JpgFileEditor` 被 `@Alternative` 排除 → 只剩 `PngFileEditor` → 注入它，歧义消除。**
>
> **类比**：`@Default` = 正式版；`@Alternative` = 备选方案/替补（默认不上场，需要显式启用）。

> [!warning] 易错点
> - 显式写 `@Default` 与**什么都不写**效果相同；真正的约定俗成是"什么都不写"= 默认。
> - `@Alternative` **不是** @Named 那类"名字"机制，它是**开关** —— 想要让某个 `@Alternative` 生效，必须在 `beans.xml` 里把它列进 `<alternatives>`；否则它**永远不会被注入**。这点常用于"测试 bean 替换生产 bean"。

> [!note] 补充：`beans.xml` 里启用 alternative
> ```xml
> <alternatives>
>     <class>com.example.JpgFileEditor</class>
> </alternatives>
> ```

### 4. Field Injection

- **对于 `@Default` 和 `@Alternative` 之间的关系，仍然适用于 field inject（字段注入）**。

> [!note] 核心结论
> **消歧规则与注入位置无关**：无论是构造器、字段还是 setter 注入，`@Default` / `@Alternative` 的解析规则完全一致。
> 也就是说：**换注入方式不会帮你绕过 ambiguous dependency 错误**。

### 5. Setter Injection

> [!warning] 原文此处缺失
> 该小节**无正文**（语料抽取丢失）。

> [!note] 补充
> ```java
> public class ImageFileProcessor {
>     private ImageFileEditor editor;
>     @Inject
>     public void setEditor(ImageFileEditor editor) { this.editor = editor; }
> }
> ```
> 特点：对象可先构造、依赖后补；便于可选依赖与循环依赖场景；代价是对象在一段时间内处于不完整状态。

### 6. The @Named Annotation

- **通过绑定一个有意义的名称去实现**（即给 bean 起名字，以便按名消歧/查找）。

> [!note] 核心考点：`@Named` 的两重身份
> 1. **作为 qualifier**：给同一接口的多个实现各自命名，注入点用同样的名字指定。
> 2. **作为 EL 名**：让 bean 能在 EL 表达式 `#{beanName}` 中被访问（页面/表达式语言，属于 Java EE 集成范畴）。
>
> ```java
> @Named("pngEditor")  public class PngFileEditor implements ImageFileEditor { ... }
> @Named("jpgEditor")  public class JpgFileEditor implements ImageFileEditor { ... }
>
> // 注入点指定名字
> @Inject @Named("pngEditor") private ImageFileEditor editor;
> ```
> **与 `@Default`/`@Alternative` 的对比**：
> | 机制 | 粒度 | 特点 |
> |---|---|---|
> | `@Default` / `@Alternative` | 全局开关 | 一次决定"谁是默认实现" |
> | `@Named` | **注入点级别** | 每个注入点可单独指定要哪个实现 |
>
> **注意**：`@Named` 用**字符串**匹配，**拼写错了就是编译期不报错、运行期找不到**（失去 3.1 强调的"类型安全"优势）。能用自定义 qualifier 注解时优先用 qualifier。

### 7. The @Produces Annotation

原文要点：

1. **`@Produces` 允许我们实现工厂类，用于创建完全初始化的服务类**。
2. 示例：**假设有如下 `ImageFileProcessor` 类**（代码块丢失）。
3. **它依赖于 `TimeLogger` 类**，**有一个 `TimeLoggerFactory` 类**。
4. **当我们需要 `ImageFileProcessor` 实例时，CDI 自动寻找 `xxxFactory` 类，并且找到其中注解 `@Produces` 的方法，去生成 `xxx` 类**。

> [!note] 核心考点：为什么需要 `@Produces`
> `@Inject` 能搞定的前提：**类可以被容器 `new` 出来**（有无参构造、无外部资源的复杂初始化）。
> 但有些对象**不能/不适合让容器创建**：需要复杂构建逻辑、需要外部资源（连接池、JNDI 对象）、或就是**第三方类**（你改不了它的源码，见第二篇的 Flyway）。
> 这时写一个**工厂方法**并用 `@Produces` 标注，容器就会**调用它来生产**这个类型的实例。
>
> ```java
> public class TimeLoggerFactory {
>     @Produces                                  // 生产 TimeLogger
>     public TimeLogger createTimeLogger() {
>         return new TimeLogger(...);            // 完全初始化的实例
>     }
> }
>
> public class ImageFileProcessor {
>     @Inject private TimeLogger timeLogger;     // 注入时自动走上面的 @Produces 方法
> }
> ```
> **"完全初始化（fully initialized）"** 是关键词：工厂方法可以做完所有配置再返回，调用方拿到的就是可用对象。

> [!note] 关键结论：`@Produces` 是第二篇的伏笔
> `@Produces` 解决"**运行时对象**从哪来"；而第二篇的 **Portable Extension** 解决"**容器元数据**从哪来"。
> 两者都服务于同一个目的：**让容器能管理那些"本来不是 CDI bean"的东西**。

---

## 第二篇 CDI Portable Extension and Flyway

> [!tip] 本篇定位
> 目标：把一个**完全不懂 CDI** 的第三方库 **Flyway**（数据库迁移工具）变成 **CDI 容器管理的 bean**，并在容器启动后自动执行 `migrate()`。
> 手段：**CDI Portable Extension**（可移植扩展）+ 容器 **bootstrap 事件**。

### 2. What is a CDI Portable Extension?（本篇缺第 1 节）

原文要点：

1. **CDI portable extension 是一种机制，通过它我们可以在 CDI 容器上实现其他功能**。
2. **在 CDI 容器启动时，CDI 容器扫描类路径，并创建关于发现的类的元数据（metadata）**。
3. **在扫描阶段，CDI 容器会发射（fire）一些初始化事件，可以被 Extension 监听**。
4. **一个 CDI Portable extension 会监听这些事件，并且更改（modify）和加入（add）一些信息到元数据**。

> [!note] 核心结论：扩展机制的本质 = **改元数据**
> ```
> 容器启动 → 扫描 classpath → 生成元数据 → 发射生命周期事件 → Extension 拦截 → 增删改元数据 → 容器用修改后的元数据继续启动
> ```
> **关键洞察**：Extension **不能直接"new 一个对象塞进容器"**，它只能在容器**构造元数据的过程中**改这些东西——因此出现了大量"把一个类型包装/注册进去"的技巧（见 6.2）。
> **这是 CDI 与 **SPI** 的交叉点**：Extension 本身就是通过 `META-INF/services` 注册的 SPI（详见 6.1）。

### 3. Maven Dependencies

原文两点：

1. **CDI API**（原文写作 "**CPI API**"）。
2. **CDI Container 实现**（原文写作 "**CPI Container 实现**"）。

> [!warning] 原文笔误标注
> 两处 **"CPI"** 应为 **"CDI"**。保留原文写法不改。

> [!note] 补充：坐标（复习用）
> ```xml
> <!-- CDI API -->
> <dependency>
>     <groupId>jakarta.enterprise</groupId>
>     <artifactId>jakarta.enterprise.cdi-api</artifactId>
>     <version>4.0.1</version>
> </dependency>
> <!-- CDI 容器实现：Weld SE（见第一篇 3.4） -->
> <dependency>
>     <groupId>org.jboss.weld.se</groupId>
>     <artifactId>weld-se-core</artifactId>
>     <version>5.1.2.Final</version>
> </dependency>
> <!-- Flyway -->
> <dependency>
>     <groupId>org.flywaydb</groupId>
>     <artifactId>flyway-core</artifactId>
>     <version>10.7.2</version>
> </dependency>
> ```

### 4. Running Flyway In a Non-CDI Environment

- **创建一个 Flyway 实例需要数据源实例**（即非 CDI 环境下要手工准备 DataSource）。

> [!note] 核心考点：没有容器时必须手工装配
> ```java
> DataSource ds = createDataSource();                 // 手工建数据源
> Flyway flyway = Flyway.configure().dataSource(ds).load();
> flyway.migrate();                                   // 手工执行迁移
> ```
> 与第一款（手写 DI）呼应：**对象图 + 生命周期都要人肉维护**。本篇要做的，就是让 CDI 容器替我们做这两件事（准备 DataSource + 触发 migrate）。

### 5. CDI Container Initialization Events

原文要点：

1. **当应用启动，CDI 容器首先加载并实例化所有 CDI portable extensions**。
2. **然后，在每个扩展中，它搜索并注册初始化事件的观察者方法（observer methods）（如果有的话）**。
3. **然后，执行以下步骤**（步骤清单丢失）。
4. **CDI portable extension 的意义就是监听这些事件，并检查 discovered bean 的元数据，更改这些元数据**。

> [!note] 核心考点：容器启动的两阶段 + 事件序列（必背）
> **阶段 0（bootstrap 之前）**：
> - 容器**加载并实例化所有 Extension**（通过 6.1 的 SPI 文件发现）；
> - 在每个 Extension 中**搜索并注册初始化事件的观察者方法**。
>
> **阶段 1（正常启动流程）**：容器依次发射事件并执行对应动作。按原文叙述与后续 6.2 的用法，序列为：
>
> | 顺序 | 事件 / 动作 | 典型用途 |
> |---|---|---|
> | 1 | **`BeforeBeanDiscovery`** | **扫描开始前**：**注册额外的 bean 类型 / 注解 / 作用域** |
> | 2 | **`ProcessAnnotatedType`** | **扫描每一个类型**：可增删改某个类的注解元数据（如给 Flyway 加上 bean 定义注解，使其被识别） |
> | 3 | `AfterTypeDiscovery` | 类型发现完成，调整类型列表与拦截器/装饰器等备选顺序 |
> | 4 | **`BeforeBeanDiscovery` 之后 → `AfterBeanDiscovery`** | **bean 发现完成后**：**用 `addBean()` 动态增加 bean**（6.2 用这里注册 DataSource） |
> | 5 | **`AfterDeploymentValidation`** | **部署校验通过后（容器就绪）**：**可以真正取出 bean 并调用它**（6.2 在这里执行 `flyway.migrate()`） |
> | 6 | `BeforeShutdown` | 关闭清理 |
>
> **一句话记忆**：先 `BeforeBeanDiscovery`（补类型）→ `ProcessAnnotatedType`（改类型的注解）→ `AfterBeanDiscovery`（补 bean 实例）→ `AfterDeploymentValidation`（**做正事**）。

> [!warning] 易错点
> 在 **`AfterDeploymentValidation` 之前**就去 `select(Flyway.class).get()` 会拿到不存在的 bean——因为**元数据还没注册完**。所有依赖其它 bean 的动作都必须放到 `AfterDeploymentValidation`。

### 6. Writing the CDI Portable Extension

#### 6.1 Implementing the SPI Provider

原文要点：

1. **一个 CDI portable extension 是一个 `javax.enterprise.inject.spi.Extension` 的 SPI 提供者**。
2. **首先，提供一个 `Extension` 的实现**（代码块丢失）。
3. **之后，在文件名 `META-INF/services/javax.enterprise.inject.spi.Extension` 加入如下内容**（即实现类的全限定名）。
4. **作为一个 SPI，这个 `Extension` 在 container bootstrap 之前加载**，**因此可以注册 CDI bootstrap 事件上的观察者方法**。

> [!note] 核心考点：这就是 **SPI**（务必与第一篇之外的 SPI 知识串起来）
> ```
> src/main/resources/META-INF/services/javax.enterprise.inject.spi.Extension
>   └── com.example.FlywayExtension           ← Extension 实现类的全限定名
> ```
> ```java
> public class FlywayExtension implements Extension {
>     // 观察者方法（见 6.2）
> }
> ```
> **为什么必须在 bootstrap 之前加载？**（这是本节的推理链）
> - Extension 要监听 **`BeforeBeanDiscovery` 等启动期事件**；
> - 这些事件在**容器扫描/启动的最早期**就发出；
> - 若 Extension 本身要等到"被发现为一个 bean"才加载，那就**太晚了**（事件已经错过）；
> - ⇒ 因此它**不走 bean 发现机制，而走 SPI 机制**（由 `ServiceLoader` 在 bootstrap 前加载）。
>
> 这正是 **SPI** 中 "provider 通过 `META-INF/services` 配置文件安装"的**教科书级应用**。

#### 6.2 Defining Observer Methods of Initialization Events

原文要点（这是全篇的技术核心）：

1. **下面方法都定义在 `FlywayExtension` 中**。
2. **我们让 `Flyway` 类对 CDI container 已知，在扫描进程开启之前，在 `registerFlywayType()` 中实现它**；**在这里我们增加了一些关于 Flyway 的元数据，这样做就导致好像 Flyway 对象已经被 Container 扫描过一样**。
3. **监听 `ProcessAnnotatedType` 事件去让 `Flyway` 作为一个 CDI 管理的 Bean**；**同上面代码**。
4. **接下来，需要让 `DataSource` 对于 Injection 可用**，将 `DataSource` 注入 Container，**使用 `AfterBeanDiscovery` 事件**。
5. **需要 `javax.annotation.sql.DataSourceDefinition` 提供 `DataSource` 的属性**；**可以通过如下方式注解任意一个被管理的 bean，该注解有上面需要的 `DataSourceDefinition`**。
6. **为了获取 `DataSourceDefinition` 中的属性，通过 `@WithAnnotation` 监听 `ProcessAnnotatedType` 事件**。
7. **最后监听 `AfterDeploymentValidation` 事件，从 CDI container 中得到 Flyway bean 并调用其 `migrate()` 方法**。
8. 最后有 **Main 方法**（代码块丢失）。

> [!note] 核心考点：四步流水（务必按事件顺序背）
> ```java
> public class FlywayExtension implements Extension {
>
>     // ① BeforeBeanDiscovery：在扫描开始前，把 Flyway 这个第三方类型"塞进"元数据
>     void registerFlywayType(@Observes BeforeBeanDiscovery bbd, BeanManager bm) {
>         bbd.addAnnotatedType(Flyway.class, bm.createAnnotatedType(Flyway.class).getId());
>         // 效果：容器后续扫描时，就"好像"自己扫到了 Flyway 一样
>     }
>
>     // ② ProcessAnnotatedType<Flyway>：给 Flyway 这个类型的注解元数据做加工（使其成为受管 bean）
>     void processFlywayType(@Observes ProcessAnnotatedType<Flyway> pat) { ... }
>
>     // ③ AfterBeanDiscovery：把 DataSource 作为一个 bean 加进容器
>     void registerDataSource(@Observes AfterBeanDiscovery abd) {
>         abd.addBean().createWith(ctx -> buildDataSource(attributes));  // 属性来自 DataSourceDefinition
>     }
>
>     // ④ AfterDeploymentValidation：容器就绪，取出 Flyway 并执行迁移
>     void migrate(@Observes AfterDeploymentValidation adv, BeanManager bm) {
>         Flyway flyway = bm.createInstance().select(Flyway.class).get();
>         flyway.migrate();
>     }
> }
> ```
>
> | 步骤 | 事件 | 干什么 | 关键点 |
> |---|---|---|---|
> | ① | **`BeforeBeanDiscovery`**（`registerFlywayType()`） | **注册 Flyway 类型** | 必须**早于扫描**，否则容器不知道有这个类 |
> | ② | **`ProcessAnnotatedType`** | 让 Flyway 变成 **CDI 管理的 bean** | 也可用 `@WithAnnotation(DataSourceDefinition.class)` 过滤出"被 `DataSourceDefinition` 注解过的 bean"（第 6 条） |
> | ③ | **`AfterBeanDiscovery`** | 让 **`DataSource` 可被注入** | 属性来源：`javax.annotation.sql.DataSourceDefinition`（可以标在任意受管 bean 上） |
> | ④ | **`AfterDeploymentValidation`** | **取 Flyway bean → `migrate()`** | 必须在这里做，因为此时所有 bean 才齐全 |

> [!note] 关键结论：`addAnnotatedType` 的"欺骗性"
> 第 2 条的原文表述很传神——**"增加了一些关于 Flyway 的元数据，这样做就导致好像 Flyway 对象已经被 Container 扫描过一样"**。
> 这是 portable extension 最常用的技巧：**第三方类的源码你改不了（没法给它加 `@ApplicationScoped`），但你可以在元数据层面替它加上**。

> [!warning] 易错点
> - 用 `AfterDeploymentValidation` 之前取 bean → **`Unsatisfied`/找不到**（容器还没装配完）；
> - 忘了在 **`META-INF/services/...Extension`** 里注册 → 整个 Extension **完全不生效**（静默失败，最难排查）；
> - `migrate()` 若是**阻塞/长耗时**，会拖长容器启动时间；生产常配合异步或独立运维流程。

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> **第一篇：用 CDI**
> 1. CDI 全称是什么？它的两个核心侧重点分别是什么？
> 2. 手写 DI（DYDI）的做法是什么？它的缺点是什么？
> 3. `beans.xml` 必须放在哪里？放空文件有意义吗？为什么？
> 4. `@Inject` 可以用在哪三处？各自的优劣？
> 5. 为什么示例中选择 Weld 而不是 Java EE server？
> 6. 一个接口有多个实现时会发生什么错误？
> 7. `@Default` 的默认行为是什么？（不加任何 qualifier 的类自动带 `@Default`）
> 8. `@Alternative` 的作用是什么？如何让它真正生效？
> 9. `@Default`/`@Alternative` 的规则是否随注入位置变化？
> 10. `@Named` 用来解决什么问题？它相对 `@Default` 的不足之处是什么？
> 11. `@Produces` 解决什么问题？什么时候必须用它？
> 12. `@Produces` 方法与"完全初始化的服务类"是什么关系？
>
> **第二篇：扩展 CDI**
> 13. 什么是 CDI portable extension？它改变的是什么？
> 14. 容器启动时处理 Extension 的前两个动作是什么？
> 15. 让 Flyway 被容器认识应该监听哪个事件？（`BeforeBeanDiscovery`）
> 16. 想动态增加一个 bean（如 DataSource）应监听哪个事件？（`AfterBeanDiscovery`）
> 17. 什么时候才能真正从容器里取 bean 并调用？（`AfterDeploymentValidation`）
> 18. `DataSource` 的属性从哪里获得？（`@DataSourceDefinition`）
> 19. 如何只监听"带某注解的类型"？（`@WithAnnotation` + `ProcessAnnotatedType`）
> 20. Extension 的 SPI 注册文件路径与文件名是什么？为什么必须在 bootstrap 之前加载？

## 相关笔记

- **CDI**
- [[依赖注入]]
- **Weld**
- **Flyway**
- **SPI**
- **Java EE**
- **beans.xml**
- [[观察者模式]]
- **DataSource**
- **生产者方法**
- **注解**
