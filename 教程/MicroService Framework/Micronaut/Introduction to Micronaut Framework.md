---
title: "Introduction to Micronaut Framework"
source: "1151fe563a01c166.txt"
author: ""
tags:
  - Java/微服务框架
  - 依赖注入
  - 响应式编程
  - 云原生
  - 教程
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 872
---

# Introduction to Micronaut Framework

> [!abstract] 全文主线
> 一篇 Micronaut 入门文，按"是什么 → 有什么特性 → 怎么装 → 依赖注入 → 服务端 → 客户端"展开：
> **① `1.` 基于 JVM 的框架**，构建**轻量级、模块化**应用，用于快速简单创建微服务 → **② `2.` 主要特性**（大部分类似 Spring；**编译期依赖注入**（启动更快、内存更小）；**支持 reactive 编程**；**支持云原生**）→ **③ `3.` 用 SDKMAN 安装** → **④ `4.` 依赖注入**（JSR-330；`@Inject`；**默认非单例** + `@Singleton`；`@Primary`；`@Requires`）→ **⑤ `5.` 建 HTTP Server**（`5.1` Blocking HTTP 的 Controller）→ **⑥ `6.` 建 HTTP Client**（`6.1` 声明式、`6.2` 编程式）。
> 一句话记忆：**Micronaut = 编译期 DI（无反射） + 响应式 + 云原生；DI 用 JSR-330，但默认不是单例；HTTP 客户端有声明式与编程式两种。**

> [!info] 原文结构说明
> 语料保留了全部编号（`1 / 2 / 3 / 4 / 5 / 5.1 / 6 / 6.1 / 6.2`）与要点文字，**示例代码在抽取中丢失**。
> 本笔记**逐节展开、不合并编号**；代码按该标题下的标准形态补出并统一用 `> [!note] 补充` 标注；原文已写出的结论（默认非单例、编译期 DI、`@Primary`、`@Requires`）原样保留。

**目录**

| 编号 | 主题 | 一句话 |
|---|---|---|
| 1 | What is Micronaut | 基于 JVM 的框架；**轻量级、模块化**；快速创建微服务 |
| 2 | Main Features | 编译期 DI（更快启动、更小内存）；reactive；云原生 |
| 3 | Getting Started | 用 **SDKMAN** 安装 |
| 4 | Dependency Injection | **JSR-330**；`@Inject`；**默认非单例**；`@Singleton`；`@Primary`；`@Requires` |
| 5 | Building an HTTP Server | 用 SDKMAN 创建 Maven 工程；main 类 |
| 5.1 | Blocking HTTP | 创建 Controller |
| 6 | Building an HTTP Client | 两种：声明式 / 编程式 |
| 6.1 | Declarative HTTP Client | 只写接口 + 注解，**无需提供实现** |
| 6.2 | Programmatic HTTP Client | 需要更多定制时手写代码 |

---

### 1 What is Micronaut

> [!note] 原文要点（原样保留）
> **Micronaut 是一个基于 JVM 的框架，用于构建轻量级、模块化应用。它用于快速和简单创建微服务。**

| 要素 | 说明 |
|---|---|
| 平台 | **基于 JVM**（支持 Java、Kotlin、Groovy） |
| 产物定位 | **轻量级、模块化（lightweight, modular）**应用 |
| 用途 | **快速和简单创建微服务** |

> [!tip] 复习建议
> Micronaut 由 **Object Computing Inc.（OCI，Grails 的创造者）** 开发。
> 它诞生的直接动因是：**Spring/Spring Boot 的反射式 DI 在微服务与 Serverless 场景下启动慢、内存占用大**。
> 于是 Micronaut 把 DI、AOP、配置等**全部移到编译期**完成。

> [!warning] 易错点
> Micronaut **不是** Spring 的子项目，也不是 Spring 的替代品那么简单——它是一套**独立的 DI/AOP/HTTP 栈**，只是借鉴了 Spring 的注解风格以降低学习成本。

---

### 2 Main Features

> [!note] 原文要点（原样保留，逐条）
> **大部分类似 Spring。一个比较重要的功能是它的编译期依赖注入机制，这会让应用启动更快并且需要更小的内存。**
> **另一个功能是支持 reactive 编程。**
> **它也支持开发云原生应用。**

| 特性 | 原文表述 | 说明 |
|---|---|---|
| ① 与 Spring 的关系 | **大部分类似 Spring** | 注解风格、编程模型相近，迁移成本低 |
| ② **编译期依赖注入** | **一个比较重要的功能** | **让应用启动更快，并且需要更小的内存** |
| ③ **reactive 编程** | **另一个功能** | 内置响应式支持（基于 Reactor / RxJava） |
| ④ **云原生** | **支持开发云原生应用** | 服务发现、配置中心、分布式追踪、K8s 集成等 |

**② 编译期 DI 为什么更快更小**（展开）：

| 环节 | Spring（运行时反射） | Micronaut（编译期生成） |
|---|---|---|
| 扫描 | 启动时**扫描 classpath** 找 `@Component` | **编译期**已完成，运行时无扫描 |
| 建 bean | 运行时反射调用构造器/注入字段 | 编译期生成 `BeanDefinition` 与工厂代码 |
| 代理 | 运行时生成代理（CGLIB/动态代理） | **编译期生成** |
| 结果 | 启动慢、内存占用大（元数据常驻） | **启动快、内存小**（原文结论） |

> [!note] 核心考点
> 原文三个"功能"关键词必须背：**编译期依赖注入（启动更快 + 内存更小）**、**reactive 编程**、**云原生**。
> 其中**编译期 DI 是最本质的差异化特性**——这也是它能做 GraalVM 原生镜像的前提（反射是原生镜像的大敌）。

> [!warning] 易错点
> "编译期 DI" 也带来代价：**编译更慢**（注解处理器要跑）、**动态性弱**（无法运行时随意替换 bean）。
> 这与 Dagger 2 的取舍完全一致（参见 **Dagger 2**）。

---

### 3 Getting Started

> [!note] 原文要点（原样保留）
> **使用 SDKMAN，该命令安装所有需要的二进制文件。**

```bash
# 补充：用 SDKMAN 安装 Micronaut
sdk install micronaut
# 或指定版本
sdk install micronaut 4.5.0
sdk use micronaut 4.5.0

# 验证
mn --version
```

| 要素 | 说明 |
|---|---|
| 工具 | **SDKMAN**（Software Development Kit Manager，JVM 生态的版本管理器） |
| 作用 | **该命令安装所有需要的二进制文件**（Micronaut CLI 及其依赖） |
| 产出 | `mn` 命令行工具（用于创建项目、生成 Controller/Client 等） |

> [!tip] 复习建议
> SDKMAN 统一管理与切换 **JDK、Gradle、Maven、Micronaut、Spring Boot CLI** 等 JVM 工具链版本，是 JVM 开发者的常用工具。

> [!warning] 易错点
> SDKMAN 是 **Unix shell 工具**（Linux/macOS/WSL）。Windows 原生 CMD/PowerShell 需借助 **WSL** 或改用其他安装方式（如直接下载发布包 / Scoop）。

---

### 4 Dependency Injection

> [!note] 原文要点（原样保留，逐条）
> **Micronaut 支持 JSR-330 annotations。**
> ① **Autowire 一个 bean 使用 `@Inject`，该注解可用于域、方法、构造方法、参数。**
> ② **默认，bean 不是单例的。如果需要单例使用 `@Singleton`，如果多个类实现相同的接口，如果该类被注解了 `@Primary`，那么在 `@Inject` 时为首选。**
> ③ **`Requires` 用于在一定条件下进行 autowire，类似 Spring Boot 的 `@Conditional`。**

#### ① `@Inject` 与 JSR-330

| 要点 | 说明 |
|---|---|
| 标准 | **Micronaut 支持 JSR-330 annotations**（`javax.inject` 包） |
| 注入注解 | **`@Inject`** |
| **可用位置** | **域（字段）、方法、构造方法、参数**（原文明确列举四个位置） |

```java
// 补充：@Inject 的四种落点
@Singleton
public class OrderService {

    @Inject                                   // ① 域（字段）注入
    private PaymentGateway paymentGateway;

    private final InventoryClient inventory;

    @Inject                                   // ② 构造方法注入
    public OrderService(InventoryClient inventory) {
        this.inventory = inventory;
    }

    @Inject                                   // ③ 方法注入
    public void setNotifier(Notifier notifier) { ... }

    public void pay(@Inject Logger log) { }    // ④ 参数注入（较少用）
}
```

#### ② 作用域与 `@Primary`

> [!warning] 易错点（原文明确，必考）
> **默认情况下，bean 不是单例的（not singleton）。**
> 这与 **Spring 默认单例** 恰恰相反，是 Micronaut 最容易记错的地方。

| 行为 | Micronaut | Spring |
|---|---|---|
| **默认作用域** | **非单例**（每次注入/获取都新建，相当于 prototype） | **单例**（singleton） |
| 声明单例 | **`@Singleton`** | 默认即是（可显式 `@Scope("singleton")`） |

```java
// 补充：声明单例
@Singleton                     // 需要单例必须显式标注
public class PaymentGateway { ... }
```

**`@Primary` 解决多实现歧义**：

```java
// 补充：多个类实现同一接口时的首选标记
public interface Notifier { void send(String msg); }

@Singleton
@Primary                       // 被 @Primary 标注 → 在 @Inject 时为首选
public class EmailNotifier implements Notifier { ... }

@Singleton
public class SmsNotifier implements Notifier { ... }

// 注入时拿到的是 EmailNotifier（因为它是 @Primary）
@Inject Notifier notifier;
```

| 要点 | 说明 |
|---|---|
| 问题 | **多个类实现相同的接口** → 注入时不知道选哪个 |
| 解决 | 给其中之一标注 **`@Primary`** |
| 效果 | **在 `@Inject` 时该类为首选（preferred）** |

#### ③ `@Requires` 条件装配

> [!note] 原文要点
> **`Requires` 用于在一定条件下进行 autowire，类似 Spring Boot 的 `@Conditional`。**

```java
// 补充：按条件装配 bean
@Singleton
@Requires(property = "feature.sms.enabled", value = "true")   // 配置开关
public class SmsNotifier implements Notifier { ... }

@Singleton
@Requires(classes = SomeClass.class)        // classpath 中存在某类时
public class XxxBean { ... }

@Singleton
@Requires(missingBeans = Notifier.class)    // 没有其他 Notifier 时
public class FallbackNotifier implements Notifier { ... }
```

| 对比 | Micronaut | Spring Boot |
|---|---|---|
| 条件装配注解 | **`@Requires`** | **`@Conditional`** 家族（`@ConditionalOnProperty` 等） |
| 作用 | **在一定条件下进行 autowire** | 同 |
| 常见条件 | `property`、`classes`、`beans`、`missingBeans`、`env` | `@ConditionalOnClass`、`@ConditionalOnProperty` … |

> [!note] 核心考点
> `@Requires` 在**编译期/启动期**求值并决定是否装配——这是"云原生一键开关"的基础，也是 Micronaut 能裁剪无用 bean、缩小镜像体积的关键。

> [!question] 自测
> 1. Micronaut 的四个特性？最本质的是哪个？
> 2. 编译期 DI 带来什么好处？代价是什么？
> 3. 安装用哪个工具？
> 4. `@Inject` 可以用在哪四个位置？
> 5. **Micronaut 的 bean 默认是单例吗？怎么声明单例？**
> 6. `@Primary` 解决什么问题？
> 7. `@Requires` 类比 Spring 的什么？

---

### 5 Building an HTTP Server

> [!note] 原文要点（原样保留，逐条）
> **创建一个 HTTP server 应用，使用 SDKMAN 创建 project。**
> **该命令创建一个 java 工程使用 Maven，在目录 `hello-world-server` 下。**
> **Main 类代码**（代码在抽取中丢失）

```bash
# 补充：用 Micronaut CLI 创建工程
mn create-app hello-world-server --build maven --lang java
# 说明：在目录 hello-world-server 下创建一个使用 Maven 的 Java 工程
```

```java
// 补充：Main 类代码
import io.micronaut.runtime.Micronaut;

public class Application {
    public static void main(String[] args) {
        Micronaut.run(Application.class, args);     // 启动 Micronaut 应用
    }
}
```

| 要素 | 说明 |
|---|---|
| 创建方式 | **使用 SDKMAN（安装的 `mn` CLI）创建 project** |
| 工程形态 | **Java 工程 + Maven** |
| 目录名 | **`hello-world-server`** |
| 启动 | **`Micronaut.run(Application.class, args)`** |

> [!note] 核心考点
> Micronaut 应用的入口就是 **`Micronaut.run(主类.class, args)`**——一行启动内嵌服务器（默认 **Netty**，端口 **8080**）。

#### 5.1 Blocking HTTP

> [!note] 原文要点（原样保留）
> **创建一个 Controller。**

```java
// 补充：Blocking（阻塞式）HTTP Controller
import io.micronaut.http.annotation.*;

@Controller("/hello")                     // ① @Controller 声明控制器与路径
public class HelloController {

    @Get("/{name}")                       // ② @Get（Micronaut 自己的注解）
    public String hello(String name) {    // ③ 阻塞式：直接返回，不做异步包装
        return "Hello " + name;
    }

    @Post                                 // POST
    public String create(@Body Payload payload) { ... }
}
```

| 要素 | 说明 |
|---|---|
| 控制器注解 | **`@Controller("/path")`** |
| 方法注解 | `@Get` / `@Post` / `@Put` / `@Delete`（**Micronaut 自有注解**，非 JAX-RS 的 `@GET`） |
| **"Blocking" 的含义** | 方法**直接返回**结果（同步），由 Micronaut 在 **I/O 线程池**外的工作线程执行；与之相对的是返回 `Mono`/`CompletableFuture`/`Publisher` 的**非阻塞**写法 |

> [!note] 核心考点：Blocking vs Non-Blocking
> | 类型 | 返回值 | 执行线程 | 适用 |
> |---|---|---|---|
> | **Blocking**（本文） | 直接返回 `String` / POJO | 阻塞任务线程池 | JDBC 等同步 I/O |
> | **Non-Blocking** | `Mono<T>` / `Single<T>` / `CompletableFuture<T>` | **Netty 事件循环** | 高并发、异步 I/O |
>
> Micronaut 会根据返回类型**自动决定**用哪个线程池——这是它与 **Undertow** 一样的"声明阻塞"思路，但由**返回类型推断**，无需手工 `dispatch()`。

> [!warning] 易错点
> ① 方法体里有**阻塞调用**（JDBC）却返回 `Mono` → 会卡住 Netty 事件循环。应返回**普通类型**让 Micronaut 调度到阻塞池，或在 `Mono.fromCallable().subscribeOn(...)` 里显式切换。
> ② Micronaut 的 `@Get` 是 **`io.micronaut.http.annotation.Get`**，不是 `javax.ws.rs.GET`——导错包注解不生效。

---

### 6 Building an HTTP Client

> [!note] 原文要点（原样保留）
> **两种 client：**
> **A declarative HTTP Client（声明式）**
> **A programmatic HTTP Client（编程式）**

| 类型 | 特点 | 适用 |
|---|---|---|
| **Declarative（声明式）** | **只写接口 + 注解，无需提供实现** | 常规调用，代码最少 |
| **Programmatic（编程式）** | **需要写代码** | **需要更多定制要求时** |

#### 6.1 Declarative HTTP Client

> [!note] 原文要点（原样保留）
> **无需提供实现，Micronaut 通过这些注解就可使用接口当做 client 与上面创建的 Endpoint 通信。**
> **测试**（代码在抽取中丢失）

```java
// 补充：声明式客户端 —— 只写接口，无需实现
import io.micronaut.http.client.annotation.Client;
import io.micronaut.http.annotation.Get;

@Client("/hello")                        // ① 指向服务端点（可写服务名做服务发现）
public interface HelloClient {

    @Get("/{name}")                      // ② 与服务端 Controller 的注解一致
    String hello(String name);           // ③ 直接返回业务类型
}
```

```java
// 补充：使用（注入即可）
@Singleton
public class MyService {
    @Inject HelloClient helloClient;     // 注入即可用，实现由 Micronaut 生成

    public void doIt() {
        System.out.println(helloClient.hello("World"));
    }
}
```

| 要点 | 说明 |
|---|---|
| 形态 | **接口 + 注解** |
| 关键注解 | **`@Client("/path")`** |
| 是否需要实现类 | **无需提供实现** |
| 原理 | **Micronaut 通过这些注解**在编译期生成实现 |
| 用途 | **使用接口当做 client 与上面创建的 Endpoint 通信** |
| 使用方式 | 直接 `@Inject` 注入 |

```java
// 补充：测试
@MicronautTest
public class HelloClientTest {
    @Inject HelloClient helloClient;

    @Test
    void testHello() {
        assertEquals("Hello World", helloClient.hello("World"));
    }
}
```

> [!note] 核心考点
> 声明式客户端与 **Feign** 的思路完全一致（参见 **Feign**）：**接口即契约，实现由框架生成**。
> 差别在于 Micronaut 在**编译期**生成（Feign 在运行期用动态代理），因此**启动时零反射开销**——与第 2 节的"编译期"主线呼应。

> [!warning] 易错点
> `@Client` 里的值可以是**相对路径**（`/hello`）也可以是**服务 ID**（配合服务发现）。写相对路径时要确保配置里有对应的 URL 基址，否则报 "Unable to resolve URL"。

#### 6.2 Programmatic HTTP Client

> [!note] 原文要点（原样保留）
> **当需要更多的定制要求时，需要写代码的 client。**

```java
// 补充：编程式客户端 —— 自己写代码发请求
import io.micronaut.http.HttpRequest;
import io.micronaut.http.client.HttpClient;
import io.micronaut.http.client.RxHttpClient;

@Singleton
public class MyService {

    @Inject
    @Client("http://localhost:8080")      // 注入一个底层客户端
    HttpClient httpClient;

    public String call() {
        HttpRequest<?> request = HttpRequest.GET("/hello/World")   // 手工构造请求
                .header("X-Trace", "abc");                          // 定制请求头
        return httpClient.toBlocking().retrieve(request);           // 执行
    }
}
```

| 对比 | 6.1 Declarative | 6.2 Programmatic |
|---|---|---|
| 代码量 | 少（接口 + 注解） | 多（构造请求、处理响应） |
| 定制能力 | 弱（受注解表达力限制） | **强**（请求头、超时、重试、拦截、流式处理都可控制） |
| 适用场景 | 常规 RPC 调用 | **需要更多定制要求时**（原文） |
| 核心类型 | 自定义接口 + `@Client` | **`HttpClient` / `RxHttpClient`** |
| 典型定制 | — | 自定义 header、超时、错误处理、流式、SSE |

> [!note] 核心考点
> 选型规则很简单：**能用声明式就用声明式；需要定制就降级到编程式**。
> 编程式的入口是注入 `HttpClient`（阻塞/同步）或 `RxHttpClient`（响应式），然后手工构造 `HttpRequest`。

> [!warning] 易错点
> `HttpClient` 是**阻塞 API**，配合 `.toBlocking()` 使用；若在响应式 Controller 里用会阻塞事件循环——此时应选 `RxHttpClient` 或 `ReactorHttpClient`。

---

### 补充 A 核心 API 速查表

> [!note] 补充
> 语料未给出完整 API，此处为复习用结构化补全。

**A.1 依赖注入**

| 注解 | 包 | 作用 |
|---|---|---|
| `@Inject` | `javax.inject`（JSR-330） | 注入点：字段/方法/构造器/参数 |
| `@Singleton` | `javax.inject` | **声明单例**（Micronaut 默认非单例） |
| `@Primary` | `io.micronaut.context.annotation` | 多实现时**首选** |
| `@Requires` | `io.micronaut.context.annotation` | **条件装配**（类 Spring `@Conditional`） |
| `@Factory` / `@Bean` | `io.micronaut.context.annotation` | 工厂类与工厂方法 |
| `@Named` / 自定义 `@Qualifier` | `javax.inject` | 同类型多实现的区分 |
| `@Value("${x.y}")` | `io.micronaut.context.annotation` | 注入配置值 |
| `@Property` | `io.micronaut.context.annotation` | 配置属性绑定 |

**A.2 HTTP 服务端**

| 注解 / API | 作用 |
|---|---|
| `@Controller("/path")` | 控制器 |
| `@Get` / `@Post` / `@Put` / `@Delete` / `@Patch` | HTTP 方法 |
| `@Body` | 请求体绑定 |
| `@PathVariable` / `@QueryValue` / `@Header` | 路径/查询/头参数（可省略，按名自动绑定） |
| `@Produces` / `@Consumes` | 内容类型 |
| `Micronaut.run(App.class, args)` | **启动应用** |
| `HttpRequest` / `HttpResponse` | 请求/响应对象 |

**A.3 HTTP 客户端**

| API | 作用 |
|---|---|
| `@Client("/path")` + 接口 + `@Get` 等 | **声明式客户端**（6.1） |
| `HttpClient` | 编程式阻塞客户端（6.2） |
| `RxHttpClient` / `ReactorHttpClient` | 响应式客户端 |
| `httpClient.toBlocking().retrieve(request)` | 阻塞取结果 |
| `HttpRequest.GET("/path").header(k, v)` | 构造请求 |
| `@MicronautTest` | 测试注解 |

**A.4 CLI 与工程**

| 命令 | 作用 |
|---|---|
| `sdk install micronaut` | 用 SDKMAN 安装 |
| `mn create-app <name> --build maven --lang java` | 创建工程 |
| `mn create-controller <name>` | 生成 Controller |
| `mn create-client <name>` | 生成 Client |
| `./mvnw mn:run` | 运行 |

---

### 补充 B 编译期 DI 的工作方式

> [!note] 补充
> 展开第 2 节最核心的特性。

```mermaid
flowchart LR
    A["源码：@Singleton / @Inject"] --> B["注解处理器（编译期）"]
    B --> C["生成 BeanDefinition 元数据"]
    C --> D["生成 bean 工厂与代理类"]
    D --> E["运行时：直接读生成代码<br/>无反射、无扫描"]
```

| 阶段 | 做了什么 |
|---|---|
| **编译期** | 注解处理器扫描 `@Singleton`/`@Inject`/`@Requires`，**生成 `BeanDefinition` 与工厂代码** |
| **运行时** | 容器直接加载这些**已生成**的定义并实例化 |

> [!note] 核心结论
> **"启动更快、内存更小"的原因**：运行时不再做 classpath 扫描与反射元数据分析。
> 额外红利：**可被 GraalVM 静态分析**，因此 Micronaut 是**原生镜像（native-image）友好**的框架。

> [!warning] 易错点
> 因为 DI 是编译期的，**运行时动态加载的类**（如插件化加载的 jar）**无法被自动纳入**容器——它们需要自己提供 `BeanDefinition` 或使用编程式注册。

---

### 补充 C 与同类框架对比

> [!note] 补充
> 语料未涉及对比，此处为选型复习补全。

| 框架 | DI 时机 | 响应式 | 原生镜像 | 默认作用域 |
|---|---|---|---|---|
| **Micronaut** | **编译期** | ✅ | ✅ 优秀 | **非单例** |
| Quarkus | **编译期**（+ 运行时增强） | ✅ | ✅ 优秀 | 按 CDI（多为单例/依赖作用域） |
| Spring Boot | **运行时反射** | ✅（WebFlux） | ⚠️ 需 AOT 支持 | **单例** |
| Dagger 2 | **编译期** | — | ✅ | 无 scope 即新建 |
| Helidon | 运行时/编译期混合 | ✅ | 良好 | — |

**选型结论**：

1. 要**极快启动、极低内存、原生镜像**（Serverless、函数计算、边缘计算）→ **Micronaut / Quarkus**。
2. 要生态、人力、成熟度 → **Spring Boot**。
3. 要 Android 端编译期 DI → **Dagger 2**。

**Micronaut vs Quarkus**（同为编译期路线）：

| 维度 | Micronaut | Quarkus |
|---|---|---|
| DI 规范 | 自研（兼容 JSR-330 注解） | **CDI**（Jakarta EE 标准） |
| 学习成本 | 低（类 Spring 注解） | 中（若熟悉 Java EE 则更低） |
| 扩展生态 | 较丰富 | 丰富（更贴近 Java EE 生态） |

> [!warning] 易错点汇总
> 1. **默认非单例** —— 期望单例却忘了 `@Singleton`，会得到多个实例（状态不共享）。← 最易错
> 2. **注解包名** —— `@Get` 是 `io.micronaut.http.annotation.Get`，不是 `javax.ws.rs.GET`。
> 3. **阻塞/非阻塞** —— 返回类型决定执行线程，阻塞代码不要写在返回 `Mono` 的方法里。
> 4. **编译期限制** —— 运行时类加载的 bean 不会自动注册。
> 5. **SDKMAN 平台限制** —— Windows 原生环境需 WSL。

> [!info] 记忆锚点
> 建议自己画一张"Micronaut 三件套图"：
> `编译期 DI（@Singleton/@Inject/@Requires）→ HTTP Server（@Controller/@Get）→ HTTP Client（@Client 声明式 / HttpClient 编程式）`。
> 核心结论：**Micronaut 的一切卖点都源自"把运行时的活挪到编译期"——DI、AOP、客户端实现生成，全都是生成代码而非反射。记住它默认非单例，就避开了最大的坑。**

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. Micronaut 的平台与定位？由哪家公司开发？
> 2. 三个主要特性？最本质的是哪个？
> 3. 编译期 DI 带来哪两个直接好处？额外红利是什么？
> 4. 安装 Micronaut 用什么工具？该工具有什么平台限制？
> 5. Micronaut 支持哪个 DI 标准？
> 6. `@Inject` 可以用在哪四个位置？
> 7. **Micronaut 的 bean 默认是单例吗？如何声明单例？**
> 8. 多个类实现同一接口时如何指定首选？
> 9. `@Requires` 类比 Spring 的什么？举两个条件类型。
> 10. 创建工程的 CLI 命令？生成的工程用什么构建工具？
> 11. 应用启动的一行代码是什么？
> 12. Controller 用什么注解？HTTP 方法注解叫什么（注意包名）？
> 13. Blocking 与 Non-Blocking 的判据是什么？
> 14. 两种 HTTP Client 分别是什么？何时用编程式？
> 15. 声明式客户端需要自己写实现吗？原理是什么？
> 16. 声明式客户端与 Feign 的实现时机差别？
> 17. 编程式客户端的核心类型？阻塞调用怎么写？
> 18. Micronaut 相对 Spring Boot 的优劣？

## 相关笔记

- **Micronaut**
- [[依赖注入]]
- **JSR-330**
- **编译期代码生成**
- **响应式编程**
- [[云原生]]
- [[微服务]]
- **GraalVM**
- **原生镜像**
- **Quarkus**
- [[Spring Boot]]
- **Feign**
- [[Netty]]

