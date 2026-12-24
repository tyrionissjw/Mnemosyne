---
title: "Guide to Google Guice（含 Guice vs Spring）"
source: "534a7ce2d18a7f1f.txt"
author: ""
tags:
  - Java/依赖注入
  - Java/Guice
  - Spring
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 3104
---

# Guide to Google Guice（含 Guice vs Spring）

> [!abstract] 全篇主线
> 本文件覆盖 **Guice** 的两篇：
>
> | 成员文档 | 内容 |
> |---|---|
> | **Guide to Google Guice** | Guice 本体：绑定（4 种）、注入方式（3 种）、作用域（Singleton / Eager Singleton）、AOP（四步） |
> | **Guice vs Spring – Dependency Injection** | 与 **Spring** 的**逐项对照**：配置样式、`@Autowired` vs `@Inject`、`@Bean` vs `@Provides`、组件扫描、重复绑定、可选依赖 |
>
> 一句话定位：Guice 是 Google 的轻量级 DI 框架——**纯 Java 代码定义绑定，无需 XML**。

> [!warning] 语料说明
> 两篇均为纯文本大纲，**所有代码块（Maven 坐标、Module、注入示例）在抽取中丢失**。
> 凡为便于复习补出的代码 / API，统一置于 `> [!note] 补充` 块中，不与原文混淆。

> [!warning] 原文编号异常（原样保留）
> - 第一篇：**缺第 1 节**（从 `2. Setup` 开始）。
> - 第二篇：**缺第 1 节**（从 `2. Maven Dependencies` 开始）。
> - 第一篇 3.2 内部用 **①②③④** 编号；第 6 节内部用 **Step 1 - Step 4**，均保留。

> [!tip] 复习建议
> 最有价值的是第二篇的对照表：把 `@Configuration`+`@ComponentScan`+`@Autowired`+`@Bean` 这一套，与 `AbstractModule`+`configure()`+`@Inject`+`@Provides` 逐条对齐。
> 记忆锚点：**Guice 没有 classpath 扫描**（需第三方 Governator 插件），也没有 Spring 那样的 bean 命名体系。

## 目录概览

### 第一篇：Guide to Google Guice

| 编号 | 小节 |
|---|---|
| 2（缺 1） | Setup |
| 3.1 | Our Sample Application |
| 3.2 | Guice Bindings（①②③④ 四种绑定） |
| 4.1-4.3 | Field / Method / Constructor Injection |
| 5.1-5.2 | Singleton / Eager Singleton |
| 6 | Aspect Oriented Programming in Guice（Step 1-4） |

### 第二篇：Guice vs Spring

| 编号 | 小节 |
|---|---|
| 2（缺 1） | Maven Dependencies |
| 3.1 | Spring Wiring |
| 3.2 | Guice Binding |
| 3.3 | Spring's `@Bean` Annotation |
| 3.4 | Guice's `@Provides` Annotation |
| 3.5 | Classpath Component Scanning in Spring |
| 3.6 | Classpath Component Scanning in Guice |
| 3.7 | Object Recognition in Spring |
| 3.8 | Object Recognition in Guice |
| 3.9 | Optional Dependencies in Spring |
| 3.10 | Optional Dependencies in Guice |

---

## 第一篇 Guide to Google Guice

### 2. Setup（本篇缺第 1 节）

> [!warning] 原文此处缺失
> 只有标题，**坐标丢失**，不做伪造。

> [!note] 补充：坐标（复习用）
> ```xml
> <dependency>
>     <groupId>com.google.inject</groupId>
>     <artifactId>guice</artifactId>
>     <version>7.0.0</version>
> </dependency>
> ```
> 用到 AOP（第 6 节）还需要 `aopalliance` 相关（`guice` 已传递依赖 `aopalliance`）。

### 3. Basic Dependency Injection With Guice

#### 3.1 Our Sample Application

原文要点：

1. **`Communicator` 有真实的实现类，它会被注入**。
2. **基本的入口类**；**其中 `Module`（这里使用 `BasicModule`）是绑定定义的基本单元**。
3. **Guice 默认使用基于 code（代码）的依赖注入和管理，因此无需配置 XML**。

> [!note] 核心结论
> ```java
> public interface Communicator { boolean send(String message); }
> public class DefaultCommunicatorImpl implements Communicator { ... }
>
> // 入口类
> public class Communication {
>     @Inject private Communicator communicator;   // 注入点（字段注入，见 4.1）
> }
>
> Injector injector = Guice.createInjector(new BasicModule());   // Module = 绑定定义的基本单元
> Communication c = injector.getInstance(Communication.class);
> ```
> | 角色 | 类 |
> |---|---|
> | **接口** | `Communicator` |
> | **实现（被注入的真实实现）** | **`DefaultCommunicatorImpl`** |
> | **绑定单元** | **`BasicModule`**（`Module`） |
> | **运行时入口** | `Injector` |
>
> **"基于 code 而非 XML"**（本小节最重要的对比点）：所有绑定都是**普通 Java 方法调用**（`bind(...).to(...)`），因此：
> - **编译期类型检查**、IDE 可跳转/重构；
> - 能写循环/条件/调用其它代码动态生成绑定；
> - 与 **CDI**/Spring 的 XML 时代形成鲜明对比。

#### 3.2 Guice Bindings

① **Binding 定义 Guice 如何注入依赖到一个类中**。
   **Binding 就是一个 `com.google.inject.AbstractModule` 的实现类**，**该实现类说明 `DefaultCommunicatorImpl` 将会作为实现类被实际注入，无论何时注入一个 `Communicator`**。

② **另一种方式就是 named binding**（`com.google.inject.*`）：
   **需要有如下 binding 定义**，**此 binding 将向用 `@Named("DefaultCommunicator")` 注解的变量提供 communicator 实例**（原文写为 `@named("defaultcommunicator")`，大小写不敏感地随原文保留）。

③ **也可以注入一个没有默认构造函数的依赖**：
   **例如需要一个以 boolean 作为参数的操作函数**，**第 5 行使用一个 `true` 对参数**（代码块丢失）。

④ **另一种方式是构造函数 binding**，**它通过构造函数提供一个实例**。
   **然而，在这种情况下，类的依赖树不会自动连接**；**如果不需要进行任何繁重的初始化或依赖注入，此时可使用此模式**。

> [!note] 核心考点：四种绑定方式（必背）
> ```java
> public class BasicModule extends AbstractModule {
>     @Override protected void configure() {
>         // ① 链接绑定（linked binding）：接口 → 实现类
>         bind(Communicator.class).to(DefaultCommunicatorImpl.class);
>
>         // ② 命名绑定（named binding / annotated binding）
>         bind(Communicator.class)
>                 .annotatedWith(Names.named("DefaultCommunicator"))
>                 .to(DefaultCommunicatorImpl.class);
>
>         // ③ 实例绑定（toInstance）：自己 new 好，无法做自动注入（对应"没有默认构造函数"）
>         bind(Communicator.class).toInstance(new DefaultCommunicatorImpl(true));
>
>         // ④ 构造函数绑定（constructor binding）：把构造过程写进 binding，绕过反射/自动注入
>         //    依赖树不会自动连接（原文明确指出）
>     }
> }
> ```
> | # | 方式 | 写法 | 何时用 |
> |---|---|---|---|
> | ① | **链接绑定** | `bind(X.class).to(Impl.class)` | **最常用**：接口 → 实现 |
> | ② | **命名/注解绑定** | `.annotatedWith(Names.named("..."))` + 注入点 `@Named("...")` | **同一接口多个实现**时消歧 |
> | ③ | **实例绑定** | `.toInstance(obj)` | 对象**没有默认构造函数**或需外部资源；代价：**不能享受 DI** |
> | ④ | **构造函数绑定** | 在 binding 中构造实例 | 不需要重型初始化/DI 时；**依赖树不会自动连接** |
>
> **注入点对应写法**：
> ```java
> @Inject @Named("DefaultCommunicator") private Communicator communicator;
> ```

> [!warning] 易错点
> - ③ `toInstance` 里手工 `new` 的对象**不会再被二次注入**，若它本身有依赖，那些依赖是 **null**；
> - ④ "依赖树不会自动连接"意味着**该对象的下游依赖你要自己管**——它适合"叶子"对象，不适合复杂对象图的根；
> - ② 的名字是**字符串**，写错运行期才报错。

### 4. Types of Dependency Injection

- **几种注入方式**（4.1 - 4.3）。

#### 4.1 Field Injection

> [!warning] 原文此处缺失
> 无正文。

> [!note] 补充
> ```java
> public class Communication {
>     @Inject private Communicator communicator;     // 直接注入成员变量
> }
> ```
> - 优点：最省代码；
> - 缺点：**隐藏依赖**，`private` 字段在单元测试中难以替换（需 Guice 或反射）。

#### 4.2 Method Injection

> [!warning] 原文此处缺失
> 无正文。

> [!note] 补充
> ```java
> public class Communication {
>     private Communicator communicator;
>     @Inject public void setCommunicator(Communicator communicator) {
>         this.communicator = communicator;
>     }
> }
> ```
> 适合**可选依赖**与需要**注入后再做初始化**（如调 `@Inject void init()`）的场景。

#### 4.3 Constructor Injection

> [!warning] 原文此处缺失
> 无正文。

> [!note] 补充
> ```java
> public class Communication {
>     private final Communicator communicator;
>     @Inject public Communication(Communicator communicator) {
>         this.communicator = communicator;
>     }
> }
> ```
> **推荐做法**：依赖一眼可见、可 `final`、便于单元测试直接 `new`（不需要容器）。

### 5. Scoping in Guice

#### 5.1 Singleton

- **`in(Scopes.SINGLETON)` 指定任何带有 `@Named("AnotherCommunicator")` 的 `Communicator` 变量可以得到一个单例注入**。
- **默认，单例是 lazy 初始化**。

> [!note] 核心考点
> ```java
> bind(Communicator.class)
>         .annotatedWith(Names.named("AnotherCommunicator"))
>         .to(AnotherCommunicatorImpl.class)
>         .in(Scopes.SINGLETON);        // 作用域：单例
> ```
> | 要点 | 说明 |
> |---|---|
> | 默认行为 | **无作用域** → 每次注入都 `new` 一个新实例 |
> | `in(Scopes.SINGLETON)` | 该 binding 对应的实例**在 injector 内只创建一次** |
> | **初始化时机** | **默认懒加载（lazy）**：第一次真正被请求时才创建 |
> | 作用域是绑在 binding 上的 | 同一个类被 bind 两次、作用域可以不同 |

#### 5.2 Eager Singleton

- **`asEagerSingleton()` 定义单例以 eagerly（急切地）被初始化**。
- **也支持 `@RequestScoped` 和 `@SessionScoped`**。

> [!note] 核心考点：Lazy vs Eager
> | 写法 | 创建时机 | 适用 |
> |---|---|---|
> | `in(Scopes.SINGLETON)` | **懒创建**（第一次用到时） | 默认、省资源 |
> | **`asEagerSingleton()`** | **Injector 创建时立即实例化** | 需要"启动即就绪"（预热缓存、起后台线程、尽早暴露配置错误） |
>
> ```java
> bind(Communicator.class).to(AnotherCommunicatorImpl.class).asEagerSingleton();
> ```
> **其它作用域**：还可使用 **`@RequestScoped`** 和 **`@SessionScoped`**（Web 场景，通常配合 Guice Servlet 扩展）。

> [!warning] 易错点
> eager singleton 里的失败会**在启动阶段**抛出（这是它的优点也是缺点）；另外单例作用域是**每个 Injector 一份**，不是全局 JVM 单例。

### 6. Aspect Oriented Programming in Guice

原文要点：**四步实现 logging 拦截器**。

**Step 1 – Implement the AOPAlliance's `MethodInterceptor`**（代码块丢失）

**Step 2 – Define a plain java annotation**（代码块丢失）

**Step 3 – Define a binding for a `Matcher`**：
   - **`Matcher` 是一个 Guice 的类**，**它用于指定 AOP 注解将会应用到哪个模块（哪些类）**；
   - **下面的代码表示 `MessageLogger` 拦截器因为 `Matchers.any()` 会应用到所有类**，**并且，这些类必须有方法注解了 `@MessageSentLoggable` 注解，才会应用 `MessageLogger` 拦截器**。

**Step 4 – Apply our annotation to our `CommunicationMode` and load our Module**（代码块丢失）

> [!note] 核心考点：Guice AOP 的四步（必背）
> ```java
> // Step 1：实现 AOP Alliance 的 MethodInterceptor
> public class MessageLogger implements MethodInterceptor {
>     @Override
>     public Object invoke(MethodInvocation invocation) throws Throwable {
>         System.out.println("calling: " + invocation.getMethod().getName());
>         return invocation.proceed();                    // ← 必须调用 proceed() 才会执行原方法
>     }
> }
>
> // Step 2：定义一个普通 Java 注解（切点标记）
> @Retention(RetentionPolicy.RUNTIME)
> @Target(ElementType.METHOD)
> public @interface MessageSentLoggable { }
>
> // Step 3：在 Module 里用 Matcher 绑定拦截器
> public class AopModule extends AbstractModule {
>     @Override protected void configure() {
>         bindInterceptor(
>                 Matchers.any(),                              // 类匹配：所有类
>                 Matchers.annotatedWith(MessageSentLoggable.class),  // 方法匹配：带该注解的方法
>                 new MessageLogger());                        // 拦截器
>     }
> }
>
> // Step 4：把注解用到 CommunicationMode 的方法上，并加载该 Module
> public class CommunicationMode {
>     @MessageSentLoggable public boolean send(String msg) { ... }
> }
> Injector injector = Guice.createInjector(new AopModule(), new BasicModule());
> ```
> | 步骤 | 产物 | 要点 |
> |---|---|---|
> | **1** | `MethodInterceptor` 实现 | 拦截器本体；**记得 `invocation.proceed()`** |
> | **2** | 普通 Java 注解 | 作为**切点标记** |
> | **3** | `bindInterceptor(classMatcher, methodMatcher, interceptor)` | `Matcher` 来自 Guice；本例是 **`Matchers.any()`（所有类） + 方法带 `@MessageSentLoggable`** |
> | **4** | 在业务方法上加注解，并把 Module 装载进 Injector | 注解必须落在**方法**上（本例的方法匹配器只看方法） |

> [!warning] 易错点（Guice AOP 的硬限制）
> - 只能拦截 **Guice 自己创建的对象**（`getInstance()` 出来的），自己 `new` 的不走代理；
> - **不能拦截 `final` 类 / `final` 方法 / `private` 方法 / 静态方法**（基于 **AOP** 代理）；
> - **同一个方法必须多次增强时，注意拦截器顺序**。

---

## 第二篇 Guice vs Spring – Dependency Injection

> [!tip] 本篇定位
> 同一件事（DI）在两个框架里的**逐项对照**。这一篇的价值在于：看到 Spring 的某个特性时，能立刻想起 Guice 里对应的那一个（以及"Guice 没有的那个"）。

### 2. Maven Dependencies（本篇缺第 1 节）

> [!warning] 原文此处缺失
> 只有标题，**坐标丢失**，不做伪造。

> [!note] 补充：两边坐标
> ```xml
> <!-- Guice -->
> <dependency>
>     <groupId>com.google.inject</groupId>
>     <artifactId>guice</artifactId>
>     <version>7.0.0</version>
> </dependency>
> <!-- Spring -->
> <dependency>
>     <groupId>org.springframework</groupId>
>     <artifactId>spring-context</artifactId>
>     <version>6.1.6</version>
> </dependency>
> ```

### 3. Dependency Injection Configuration

#### 3.1 Spring Wiring

原文要点：

1. **Spring 声明依赖注入的配置通过一个特别的配置类**；**该类必须通过 `@Configuration` 注解**。
2. **Spring 使用 `@Autowired` 去自动绑定依赖**，**它可用于成员变量、setter、构造函数**。
3. **Spring 也支持使用 `@Inject`**，**它属于 Java **CDI**（Contexts and Dependency Injection）的一部分，用于定义依赖注入的标准**。
4. **尽管使用了 `@Component` 注解 `AccountServiceImpl`，Spring 可以将其映射到 `AccountService`，因为它实现了 `AccountService`**。
5. **创建一个配置类，定义上面的 Bean，通过 `@ComponentScan` 去扫描包下的类**。
6. **定义 `ApplicationContext` 去获取 Bean**。
7. **运行时获取 Bean**（代码块丢失）。

> [!note] 核心考点：Spring 侧的完整链路
> ```java
> @Component
> public class AccountServiceImpl implements AccountService { ... }   // ④ 组件：由实现映射接口
>
> @Configuration                       // ① 配置类
> @ComponentScan("com.example")        // ⑤ 扫包发现 @Component
> public class AppConfig { }
>
> public class App {
>     public static void main(String[] args) {
>         ApplicationContext ctx = new AnnotationConfigApplicationContext(AppConfig.class);  // ⑥ 容器
>         AccountService service = ctx.getBean(AccountService.class);                        // ⑦ 取 Bean
>     }
> }
>
> public class TransferService {
>     @Autowired private AccountService accountService;      // ② @Autowired：字段/setter/构造
>     // 也可 @Inject（③ JSR-330 标准，同属 Java CDI 体系）
> }
> ```
> | 要点 | 说明 |
> |---|---|
> | 配置载体 | **`@Configuration` 类** |
> | 注入注解 | **`@Autowired`**（Spring 私有）/ **`@Inject`**（标准，也可用） |
> | 接口映射规则 | 有 `@Component` 的实现类 `AccountServiceImpl` → 可被按接口 `AccountService` 注入 |
> | 发现方式 | **`@ComponentScan` 扫包** |
> | 容器 | **`ApplicationContext`** |

#### 3.2 Guice Binding

原文要点：

1. **Guice 管理它的依赖在一个特别的类中，叫做模块**；**一个模块是继承 `AbstractModule` 类并且覆盖 `configure()` 方法**。
2. **Guice 使用 binding 定义依赖如何被注入到一个类中**；**Binding 声明在 `configure()` 方法中**。
3. **Guice 使用 `@Inject` 而不是 `@Autowired` 去注入依赖**。
4. **正常情况下，Guice 通过每个依赖对象的默认构造函数初始化它们，如果它们没有显示地定义到 `configure()` 方法中**；**但是因为接口不能被直接初始化，因此定义在 `configure()` 中去告诉 Guice 它会使用哪个实现**。
5. **之后需要使用 GuiceModule 去定义 `Injector`，用于获取我们的类**。
6. **运行时获取类**（代码块丢失）。

> [!note] 核心考点：Guice 侧的完整链路 + 与 Spring 的对照
> ```java
> public class GuiceModule extends AbstractModule {          // ① 模块
>     @Override protected void configure() {
>         bind(AccountService.class).to(AccountServiceImpl.class);   // ② binding 声明在 configure()
>     }
> }
>
> Injector injector = Guice.createInjector(new GuiceModule());       // ⑤ 容器
> AccountService service = injector.getInstance(AccountService.class); // ⑥ 取实例
>
> public class TransferService {
>     @Inject private AccountService accountService;                 // ③ 用 @Inject
> }
> ```
> | 维度 | Spring | Guice |
> |---|---|---|
> | 配置载体 | `@Configuration` 类 | **`AbstractModule` 子类 + `configure()`** |
> | 注入注解 | `@Autowired` / `@Inject` | **`@Inject`** |
> | 容器 | `ApplicationContext` | **`Injector`** |
> | 取对象 | `ctx.getBean(Class)` | **`injector.getInstance(Class)`** |
> | 无需声明时的默认行为 | 需被扫描到 | **自动用默认构造函数**（第 4 条） |
> | 接口怎么办 | 实现上加 `@Component` 即可 | **接口不能直接初始化 → 必须在 `configure()` 里 `bind`** |
>
> **第 4 条是本节的推理核心**：
> - 具体类（有默认构造）→ Guice **自己 new**，无需配置；
> - **接口没有构造函数** → Guice **不可能猜到用哪个实现** → **必须写 binding**。
> 这就是 Guice 通常需要"手工绑定"而 Spring 常常"扫一下就行"的根本原因。

#### 3.3 Spring's @Bean Annotation

- **Spring 也提供了一个方法级别的注解 `@Bean` 去注册 beans，作为 `@Component` 的一种代替**。

> [!note] 补充
> ```java
> @Configuration
> public class AppConfig {
>     @Bean
>     public AccountService accountService() {          // 方法级，返回值即为 Bean
>         return new AccountServiceImpl(repository());
>     }
>     @Bean public AccountRepository repository() { ... }
> }
> ```
> | 注解 | 层级 | 适用 |
> |---|---|---|
> | `@Component`（及 `@Service` 等） | **类级** | 自己写的类 |
> | **`@Bean`** | **方法级** | **第三方类**无法加注解、或需要复杂构造逻辑时 |

#### 3.4 Guice's @Provides Annotation

- **类似 Spring 的 `@Bean` 注解，Guice 有一个 `@Provides` 去做类似的事情**。

> [!note] 补充（与 3.3 一一对应）
> ```java
> public class GuiceModule extends AbstractModule {
>     @Override protected void configure() { ... }
>
>     @Provides
>     public AccountService provideAccountService(AccountRepository repo) {  // 参数可自动注入
>         return new AccountServiceImpl(repo);
>     }
> }
> ```
> | 对照 | Spring | Guice |
> |---|---|---|
> | 方法级生产对象 | **`@Bean`** | **`@Provides`** |
> | 位置 | `@Configuration` 类里 | `AbstractModule` 子类里 |
> | 方法能否带参数 | 能（按类型注入） | 能（按类型注入） |

#### 3.5 Classpath Component Scanning in Spring

- **Spring 提供 `@ComponentScan` 去扫描包下定义的 Bean**，**它和 `@Configuration` 一起使用**。

> [!note] 核心结论
> `@Configuration` + `@ComponentScan("包")` = **自动发现** `@Component` / `@Service` / `@Repository` / `@Controller`。
> **收益**：新增类几乎零配置；**代价**：扫描范围、启动时间、以及"到底是哪个实现被注入"变得不直观。

#### 3.6 Classpath Component Scanning in Guice

- **Guice 没有类似功能**，**可使用 Governator 插件去模拟这样的功能**。

> [!note] 核心考点（本节最值得记的一条差异）
> | 能力 | Spring | Guice |
> |---|---|---|
> | classpath 组件扫描 | **原生支持**（`@ComponentScan`） | **没有原生功能**，需第三方库（如 **Governator**，Netflix 出品）来模拟 |
>
> ⇒ 这是选型时最实际的差异：**Guice 的绑定必须显式写出来**（因而依赖图清晰但啰嗦），**Spring 可以零配置自动装配**（因而便利但隐藏复杂度）。

#### 3.7 Object Recognition in Spring

原文要点：

1. **Spring 中 Bean 的名称不能重复，否则报错**。
2. **由于 `@Bean` 注解的方法的方法名就是 Bean 的名称**，**因此这两个 Bean 名称一样，因此下面代码出错**（代码块丢失）。

> [!note] 核心考点
> ```java
> @Bean public AccountService accountService() { ... }
> @Bean public AccountService accountService() { ... }   // ❌ 同名 conflict → 报错
> ```
> | 要点 | 说明 |
> |---|---|
> | Bean 名来源 | **`@Bean` 方法名就是 Bean 名**（`@Component` 则是类名首字母小写） |
> | 规则 | **Bean 名称必须唯一，重复即报错** |
> | 解除冲突 | 改方法名 / 用 `@Bean(name=...)` / 用 `@Qualifier` 区分注入点 |

#### 3.8 Object Recognition in Guice

原文要点：

1. **在 Guice 中，不能在没有提供任何额外的元数据的情况下，绑定多个相同的类型**（代码块丢失，原文给出报错示例）。
2. **会报错**。
3. **解决：仅需要移除其中一个绑定即可**。

> [!note] 核心考点：Guice 用的是"类型 + 注解"作为 key
> ```java
> bind(AccountService.class).to(AccountServiceImplA.class);
> bind(AccountService.class).to(AccountServiceImplB.class);   // ❌ 重复 binding → 报错
> ```
> | 项 | 说明 |
> |---|---|
> | 识别依据 | **类型（+ 绑定注解）**，没有 Spring 那种"Bean 名"概念 |
> | 报错原因 | 同一个 key 被 bind 两次，Guice 无法确定用哪一个 |
> | **解决办法（原文给出）** | **移除其中一个绑定** |
> | 另一种办法（结合 3.2 ②） | 用 **`@Named` / 自定义绑定注解**做 named binding 区分两个实现 |
>
> **与 Spring 3.7 的对照**：Spring 靠"**名字**"区分（所以重名报错，但同类型不同名 OK）；Guice 靠"**类型 + 限定符**"区分（所以同类型重复绑定直接报错，除非加 `@Named`）。

#### 3.9 Optional Dependencies in Spring

原文要点：

1. **在 Spring 中，对于 `@Autowired` 的变量、setter 或者构造函数，如果找不到对应的依赖，会报错**。
2. 示例：**下面的代码中当获取 `BookService` 时就会因为找不到依赖报错**，**因为它依赖了 `AuthorService`，但是 `AuthorService` 没有声明 `@Component`，因此它不是一个 Spring 管理的 Bean**。
3. **解决**：
   - **在 Java 8 中，可使用 `Optional` 避免找不到依赖抛出异常**；
   - **或者使用 `@Autowired(required = false)`**。

> [!note] 核心考点：可选依赖的两种写法
> ```java
> // ❌ 报错：AuthorService 未声明 @Component → 不是 Spring Bean → 注入失败
> @Service
> public class BookService {
>     @Autowired private AuthorService authorService;
> }
>
> // ✅ 解法一：
> @Autowired(required = false) private AuthorService authorService;   // 找不到就留 null
>
> // ✅ 解法二（Java 8）：
> @Autowired private Optional<AuthorService> authorService;           // 容器为空则 Optional.empty()
> ```
> **关键点**：Spring 的默认行为是**找不到就抛异常（快速失败）**，想"可有可无"必须**显式放宽**。

#### 3.10 Optional Dependencies in Guice

原文要点：

1. **Guice 也可以使用 Java 8 `Optional` type 避免绑定一个 null 导致错误**。
2. **另外，可使用 `@Nullable` 注解，它允许注入 null 值**。

> [!note] 核心考点：Guice 侧的两种写法
> ```java
> public class BookService {
>     @Inject private Optional<AuthorService> authorService;   // ① Java 8 Optional
>     @Inject @Nullable private ReviewService reviewService;   // ② 允许为 null
> }
> ```
> | 框架 | 可选依赖写法 |
> |---|---|
> | **Spring** | `Optional<T>` 或 **`@Autowired(required = false)`** |
> | **Guice** | **`Optional<T>`** 或 **`@Nullable`** |
>
> ⇒ 差别很有意思：**Spring 用注解开关表达"可以不要"；Guice 用注解表达"可以是 null"**。两者都支持 `Optional`，但第二个选项的形态不同。

> [!warning] 易错点
> 在 Guice 里对**没有 binding 的依赖**注入 `Optional` 是安全的；但注入一个明确的 `toInstance(null)` 会报错——`Optional` 不能救非法绑定。另 `@Nullable` 会让字段可能为 null，**后续必须判空**。

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> **Guice 本体**
> 1. 示例应用的接口与真实实现类分别叫什么？
> 2. Guice 绑定定义的基本单元是什么？入口类怎么用它？
> 3. 为什么说 Guice 无需 XML 配置？
> 4. Binding 是哪种类？它说明了什么？
> 5. 四种绑定方式分别是什么？各自适用什么场景？
> 6. 命名绑定在注入点怎么写？
> 7. 使用构造函数绑定会带来什么后果？（依赖树不会自动连接）
> 8. 三种注入方式各有什么优缺点？
> 9. `in(Scopes.SINGLETON)` 与 `asEagerSingleton()` 的区别是什么？
> 10. Guice 默认单例是 lazy 还是 eager？
> 11. Guice 还支持哪些作用域？
> 12. 实现 AOP 的四步分别是什么？
> 13. `Matcher` 的作用是什么？本例中类匹配与方法匹配分别是什么？
> 14. `MethodInterceptor` 里忘了 `proceed()` 会怎样？
>
> **Guice vs Spring**
> 15. Spring 的配置类需要什么注解？注入用什么注解？它是否也支持 `@Inject`？
> 16. Spring 如何把实现类映射到其接口？
> 17. Guice 的模块要继承哪个类？binding 声明在哪个方法里？
> 18. Guice 为什么必须为接口写 binding？
> 19. Guice 用什么获取对象？Spring 呢？
> 20. `@Bean` 与 `@Provides` 的对应关系是什么？
> 21. Spring 的组件扫描怎么做？Guice 有没有原生支持？替代方案是什么？
> 22. Spring 中 Bean 名冲突会怎样？`@Bean` 的名称来自哪里？
> 23. Guice 中重复绑定同一类型会怎样？怎么解决？
> 24. Spring 与 Guice 各自实现"可选依赖"的两种方式分别是什么？

## 相关笔记

- **Guice**
- **Spring**
- [[依赖注入]]
- **CDI**
- **AOP**
- **单例**
- [[Spring Boot]]
- **作用域**
- **Optional**
- [[单元测试]]
- [[Maven]]
