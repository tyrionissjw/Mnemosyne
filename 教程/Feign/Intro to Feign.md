---
title: "Intro to Feign"
source: "14abe76e0a7116ef.txt"
author: ""
tags:
  - Java/HTTP客户端
  - SpringCloud/OpenFeign
  - 教程
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 248
---

# Intro to Feign

> [!abstract] 全文主线
> 一篇短文讲清 Feign 的三件事：**① Feign 是什么**（声明式 HTTP API 客户端，接口 + 注解 → 运行期动态生成实现）→ **② 怎么引入**（Setup / Maven 依赖）→ **③ 怎么用**（`@RequestLine` + `@Param` 定义接口，`Feign.builder()` 装配出客户端实例）。
> 一句话记忆：**"你只声明接口，实现由 Feign 在运行期给你。"**

> [!info] 原文结构说明（如实标注）
> 抽取到的语料只有 `1、概述`、`3. Setup`、`5. Feign Client` 三个编号，**编号 2、4 缺失**（应为抽取时丢失，原文未恢复）。
> 本笔记**保留原编号、不擅自补编号**，缺失部分不臆造；语料未覆盖但复习必需的知识点，统一放在文末「补充」小节并用 `> [!note] 补充` 标注。

**目录**

| 编号 | 主题 | 一句话 |
|---|---|---|
| 1 | 概述 | 声明式、模板化 HTTP 客户端，运行期动态提供实现 |
| 3 | Setup | 引入依赖坐标（原生 Feign / Spring Cloud OpenFeign 两条路） |
| 5 | Feign Client | `@RequestLine` + `@Param` 定义接口，`Feign.builder()` 装配 |
| 补充 A | 核心 API 速查表 | 注解、Builder 方法、扩展点全表 |
| 补充 B | Spring Cloud OpenFeign 对照 | `@FeignClient` 与原生写法的映射 |
| 补充 C | 与同类框架对比 | Feign / RestTemplate / WebClient / Retrofit |

---

### 1 概述

| 概念 | 要点 |
|---|---|
| Feign 是什么 | **声明式（declarative）/ 模板化的 HTTP API 客户端**，目标是**简化 HTTP API 客户端**的编写 |
| 开发者要做什么 | 只需要**在一个接口上声明注解** |
| 实现从哪来 | **其余实际实现会在运行时动态提供**（运行期由 Feign 生成接口的动态代理实现） |
| 出身 | 最早由 Netflix 开源（`netflix-feign`），后捐给开源社区成为 **OpenFeign**（`io.github.openfeign`）；Spring Cloud 在其之上封装为 **Spring Cloud OpenFeign** |
| 典型场景 | 微服务之间的 HTTP 调用；常与 **服务发现**（Eureka / Nacos）、**[[负载均衡]]**（Ribbon / Spring Cloud LoadBalancer）、**熔断降级**（Hystrix / Resilience4j）组合使用 |

**为什么需要 Feign**（把"简化"两个字落到实处）：

| 不用 Feign（命令式） | 用 Feign（声明式） |
|---|---|
| 手工拼接 URL 字符串 | 接口方法 + 注解，URL 由模板表达 |
| 手工构造 `HttpEntity` / Header | `@Headers` / `@Param` 声明 |
| 手工发请求、拿 `ResponseEntity` | 直接返回业务类型 |
| 手工反序列化 JSON | `Decoder` 自动做 |
| 每个调用点都要写一遍样板代码 | 一份接口，处处注入复用 |

> [!note] 核心考点（原文原话，必背）
> **"Feign 用于简化 HTTP API 客户端，开发者只需要声明一个注解在接口上，其余实际实现会在运行时动态提供。"**
> 三个得分点：① 目的是**简化**；② 形态是**接口上的注解**；③ 时机是**运行时动态提供**（不是编译期生成代码）。

> [!tip] 复习建议
> "运行期动态提供"的技术底座是 **动态代理**（JDK `Proxy`）——接口方法被调用时，由 `InvocationHandler` 把方法签名 + 注解翻译成一次真实 HTTP 请求。
> 理解这一点，后面所有扩展点（`Encoder` / `Decoder` / `RequestInterceptor` / `Retryer` / `ErrorDecoder`）就都能对上号：它们全都是插在这条"方法调用 → HTTP 请求"翻译链路上的钩子。

> [!warning] 易错点：Feign 不是 HTTP 服务器
> Feign 只做**客户端**（发起调用），不提供服务端能力。服务端的 HTTP 接口仍由 Spring MVC / JAX-RS 等框架提供。别把 Feign 和 [[REST]] 服务端框架混为一谈。

---

### 3 Setup

> [!info] 说明
> 原文仅以 `3. Setup` 作为小节标题存在，**未给出具体依赖文本**。以下坐标为复习用补充，按 Feign 的两种主流用法分别列出。

> [!note] 补充：Maven 依赖坐标速查
>
> **路线一：原生 OpenFeign（对应本文 `Feign.builder()` 写法）**
> ```xml
> <dependency>
>     <groupId>io.github.openfeign</groupId>
>     <artifactId>feign-core</artifactId>
>     <version>13.1</version>
> </dependency>
> ```
> 常用可选扩展（按需加）：
> | artifactId | 用途 |
> |---|---|
> | `feign-gson` / `feign-jackson` / `feign-jaxb` | JSON / XML 的 `Encoder`、`Decoder` 实现 |
> | `feign-okhttp` / `feign-httpclient` | 替换默认 `java.net.HttpURLConnection` 底层 HTTP 客户端 |
> | `feign-slf4j` | 把 Feign 日志接到 SLF4J |
> | `feign-hystrix` / `feign-spring4` | 熔断、Spring 集成 |
>
> **路线二：Spring Cloud OpenFeign（Boot 项目最常用）**
> ```xml
> <dependency>
>     <groupId>org.springframework.cloud</groupId>
>     <artifactId>spring-cloud-starter-openfeign</artifactId>
> </dependency>
> ```
> 版本号由 **Spring Cloud BOM**（`spring-cloud-dependencies`）统一管理，通常**不手写 version**。
>
> ```xml
> <dependencyManagement>
>     <dependencies>
>         <dependency>
>             <groupId>org.springframework.cloud</groupId>
>             <artifactId>spring-cloud-dependencies</artifactId>
>             <version>${spring-cloud.version}</version>
>             <type>pom</type>
>             <scope>import</scope>
>         </dependency>
>     </dependencies>
> </dependencyManagement>
> ```

**Setup 三步**（Spring Cloud 路线）：

1. 加依赖：`spring-cloud-starter-openfeign`。
2. 启动类打开开关：`@EnableFeignClients`（可指定 `basePackages` 限定扫描范围）。
3. 写接口并标注 `@FeignClient(name = "xxx")`，之后像普通 Bean 一样 `@Autowired` 注入。

```java
@SpringBootApplication
@EnableFeignClients           // 1) 打开 Feign 客户端扫描
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

> [!warning] 易错点
> 只加依赖但**忘了 `@EnableFeignClients`**，接口不会被注册为 Bean，注入时报 `NoSuchBeanDefinitionException`。这是 Boot 项目接入 Feign 的第一号错误。

---

### 5 Feign Client

> [!note] 原文要点（原样保留）
> `@RequestLine` 指定 **HTTP 动词**和**请求路径**，`@Param` 对应**请求路径中的参数**。
> Feign 客户端**只能处理文本格式的 HTTP API**，**不能处理二进制数据**，比如**文件上传和下载**。
> 使用 `Feign.builder()` 去配置基于接口的客户端，**实际的接口实现在运行时自动被 Feign 提供**。

#### 5.1 用注解定义接口

```java
interface GitHub {
    // @RequestLine("HTTP动词 请求路径")，动词与路径之间是一个空格
    @RequestLine("GET /repos/{owner}/{repo}/contributors")
    List<Contributor> contributors(@Param("owner") String owner,
                                   @Param("repo")   String repo);
}

class Contributor {
    String login;
    int contributions;
}
```

| 注解 | 位置 | 作用 | 本文是否出现 |
|---|---|---|---|
| `@RequestLine` | 方法 | 指定 **HTTP 动词 + 请求路径**；路径中用 `{name}` 占位 | ✅ 原文明确 |
| `@Param` | 参数 | 把 Java 实参绑定到 **请求路径中的参数**（`{name}`） | ✅ 原文明确 |
| `@Headers` | 方法/接口 | 声明静态请求头 | 补充 |
| `@HeaderMap` | 参数 | 用 Map 动态传请求头 | 补充 |
| `@QueryMap` | 参数 | 把对象/Map 展开成 query string | 补充 |
| `@Body` | 参数 | 把参数序列化进请求体（配合 `Encoder`） | 补充 |

#### 5.2 用 Feign.builder() 装配客户端

```java
GitHub github = Feign.builder()
        .encoder(new JacksonEncoder())          // 请求体序列化
        .decoder(new JacksonDecoder())          // 响应体反序列化
        .logger(new Slf4jLogger())              // 日志实现
        .logLevel(Logger.Level.FULL)            // 日志级别
        .options(new Request.Options(
                     Duration.ofSeconds(5),     // connectTimeout
                     Duration.ofSeconds(10)))   // readTimeout
        .retryer(new Retryer.Default())         // 重试策略
        .errorDecoder(new MyErrorDecoder())     // 异常映射
        .requestInterceptor(new MyAuthInterceptor()) // 统一加 token 等
        .target(GitHub.class, "https://api.github.com"); // 绑定接口 + baseUrl

List<Contributor> list = github.contributors("OpenFeign", "feign");
```

**`Feign.builder()` 的装配要点**：

| 步骤 | 说明 |
|---|---|
| ① `new Feign.builder()` | 拿到 `Feign.Builder`，所有配置都是**链式**的 |
| ② 配置各个组件 | `encoder` / `decoder` / `logLevel` / `options` / `retryer` / `errorDecoder` / `requestInterceptor` … |
| ③ `.target(接口.class, baseUrl)` | **收尾方法**，返回接口的运行期实现（动态代理对象），此后直接调方法即可 |

> [!note] 核心考点
> `Feign.builder()` 是**原生 Feign 的入口**，`.target()` 是**唯一必须调用的收尾方法**——它把"接口类型 + baseUrl"绑定成一个可用的客户端实例。
> 原文那句"使用 `Feign.builder()` 去配置基于接口的客户端，实际的接口实现在运行时自动被 Feign 提供"，指的就是 `.target()` 这一步返回的对象**没有**任何手工编写的实现类。

#### 5.3 Feign 的能力边界（原文明示的限制）

| 能力 | 支持情况 |
|---|---|
| 文本格式 HTTP API（JSON / XML / 表单文本） | ✅ 支持 |
| **二进制数据** | ❌ **不支持** |
| 具体例子 | **文件上传、文件下载** |

> [!warning] 易错点（原文明确点名的坑）
> **Feign 客户端只能处理文本格式的 HTTP API，不能处理二进制数据（如文件上传和下载）。**
> 后果与对策（补充）：
> - 上传文件：需要 `feign-form` / `feign-form-spring` 扩展（提供表单与文件编码），或改用 `RestTemplate` / `WebClient` 直接发 `multipart/form-data`。
> - 下载文件：不要用 Feign 拿 `byte[]`，改用支持二进制的 HTTP 客户端，或让服务端返回可下载 URL 由客户端直连。
> - 判据：只要请求体/响应体不是"文本能表达的东西"，就**不要**考虑 Feign。

> [!question] 自测
> 1. Feign 的实现类是编译期生成的还是运行期生成的？依据原文哪句话？
> 2. 要让 Feign 跑起来，最少需要调用 Builder 的哪个方法？它接收哪两个参数？
> 3. 为什么 Feign 不能直接上传文件？

---

### 补充 A 核心 API 速查表

> [!note] 补充
> 以下条目为**语料未覆盖、但复习必需**的结构化补全，按"注解 / Builder / 扩展点 / 日志"四类整理。

**A.1 注解（Contract 层）**

| 注解 | 作用 | 备注 |
|---|---|---|
| `@RequestLine("GET /x/{id}")` | HTTP 动词 + 路径 | **动词与路径之间是一个空格**，写错会以动词当路径 |
| `@Param("id")` | 路径参数绑定 | 也用于 query 参数、header 值 |
| `@Headers("Content-Type: application/json")` | 静态请求头 | 可写在接口上对所有方法生效 |
| `@QueryMap` | 把 POJO/Map 展开为 `?a=1&b=2` | 注意与 `@Param` 混用时的优先级 |
| `@Body("{json}")` | 请求体模板 | 配合 `Encoder` |
| `@HeaderMap` | 动态请求头 | 常用来透传 traceId |

**A.2 `Feign.Builder` 常用方法**

| 方法 | 默认值 / 说明 |
|---|---|
| `client(Client)` | 默认 `Client.Default`（`HttpURLConnection`）；可换 OkHttp / Apache HttpClient |
| `encoder(Encoder)` / `decoder(Decoder)` | 默认只支持 `String` 与 `byte[]` 的兜底实现，JSON 需显式配 |
| `contract(Contract)` | 默认 `Contract.Default`（认 `@RequestLine`）；Spring 下换成 `SpringMvcContract`（认 `@GetMapping` 等） |
| `options(Request.Options)` | 连接 / 读取超时；**不配就是默认超时，生产环境必须显式配** |
| `retryer(Retryer)` | 默认 `Retryer.Default()`（100ms 起、最多 5 次）；`Retryer.NEVER_RETRY` 关闭 |
| `errorDecoder(ErrorDecoder)` | 把 HTTP 非 2xx 映射成业务异常；不配则抛 `FeignException` |
| `requestInterceptor(RequestInterceptor)` | 全局改请求（鉴权头、链路追踪）；可叠加多个 |
| `logLevel(Logger.Level)` | 见 A.4 |
| `target(Class<T>, String url)` | **收尾**，返回代理实例 |

**A.3 扩展点（SPI）**

| 接口 | 何时被调用 |
|---|---|
| `Encoder` | 方法参数 → 请求体 |
| `Decoder` | 响应体 → 返回对象 |
| `RequestInterceptor` | 每次请求发出前 |
| `Retryer` | 收到 `RetryableException` 时决定是否重试 |
| `ErrorDecoder` | 非 2xx 响应 → 异常 |
| `Client` | 真正执行 HTTP 的那一段 |
| `Contract` | 解析接口上的注解元数据 |

**A.4 日志级别 `Logger.Level`**

| 级别 | 打印内容 |
|---|---|
| `NONE` | 不打印（**默认**） |
| `BASIC` | 请求方法 + URL + 响应状态码 + 耗时 |
| `HEADERS` | BASIC + 请求/响应头 |
| `FULL` | HEADERS + 请求/响应体（**排障首选，但生产慎用**） |

> [!warning] 易错点
> 只设 `logLevel(Level.FULL)` **还不够**——Feign 的日志走 `feign.Logger`，默认级别是 `DEBUG`。还要把 `logging.level.<接口全限定名>` 调到 `DEBUG` 才看得到日志。

---

### 补充 B Spring Cloud OpenFeign 与原生 Feign 的对照

> [!note] 补充
> 原文只讲了原生 `Feign.builder()` 路线。实际项目里 90% 用 Spring Cloud 封装，这里做映射对照。

| 维度 | 原生 Feign | Spring Cloud OpenFeign |
|---|---|---|
| 接口标注 | 无（靠 `@RequestLine`） | `@FeignClient(name/value = "服务名", url = "", path = "")` |
| 方法标注 | `@RequestLine("GET /x/{id}")` | **Spring MVC 注解**：`@GetMapping`、`@PostMapping`、`@RequestParam`、`@PathVariable`、`@RequestBody` |
| 底层 Contract | `Contract.Default` | `SpringMvcContract` |
| 实例化 | 手工 `Feign.builder().target(...)` | 由 Spring 扫描注册为 Bean，直接 `@Autowired` |
| 开启开关 | 无 | `@EnableFeignClients` |
| 超时配置 | `Request.Options` 代码配置 | 配置文件：`spring.cloud.openfeign.client.config.default.connectTimeout` / `readTimeout` |
| 负载均衡 | 需自己接 Ribbon | 内置 **Spring Cloud LoadBalancer**，服务名自动解析 |
| 熔断降级 | `feign-hystrix` | `@FeignClient(fallback = Xxx.class)` 或 Resilience4j |

```java
@FeignClient(name = "user-service", path = "/users")
public interface UserClient {
    @GetMapping("/{id}")
    UserDTO getById(@PathVariable("id") Long id);
}
```

> [!warning] 易错点
> 原生 Feign 的 `@RequestLine` **和** Spring MVC 注解二选一，取决于当前 `Contract`。
> 在 Spring Cloud 项目里写 `@RequestLine` 不会生效（默认 `SpringMvcContract` 不认它）；反过来在纯原生 Feign 里写 `@GetMapping` 也不生效。

---

### 补充 C 与同类框架对比

> [!note] 补充
> 语料未涉及对比，此处为结构化补全，用于选型复习。

| 框架 | 编程模型 | 同步/异步 | 现状与定位 |
|---|---|---|---|
| **Feign / OpenFeign** | **声明式**（接口 + 注解） | 同步（原生）；异步需额外集成 | Spring Cloud 生态**事实标准**，微服务内部调用首选 |
| `RestTemplate` | 命令式（模板方法） | 同步 | Spring 5 起**进入维护模式**，新项目不推荐 |
| `WebClient` | 链式响应式 | **异步非阻塞**（Reactor） | Spring 5+ 官方推荐的响应式客户端，适合高并发 / 流式 |
| Retrofit（Android/Java） | 声明式（接口 + 注解） | 同步 / 异步 | 与 Feign 思路最接近，但**主要面向 Android**，服务端生态弱 |
| OkHttp | 命令式 | 同步 / 异步 | 更底层，常作为 **Feign 的 `Client` 实现**出现在同一项目里 |

**选型结论**：

1. Spring Cloud 微服务之间调用 → **OpenFeign**（与服务发现、负载均衡、熔断天然集成）。
2. 需要高并发、非阻塞、流式 → **WebClient**。
3. 需要上传下载二进制 → 绕开 Feign，用 **WebClient / RestTemplate / OkHttp**。
4. 需要精细控制连接池、代理、TLS → 换 Feign 的底层 `Client`（OkHttp / HttpClient），而不是换掉 Feign。

> [!info] 记忆锚点图
> 建议自己画一张"方法调用 → Feign 内部链路"的图：
> `接口方法调用` → `InvocationHandler` → `Contract 解析注解元数据` → `RequestTemplate 生成` → `Encoder 编码请求体` → `RequestInterceptor 拦截加工` → `Client 发 HTTP` → `Decoder 解码响应` / `ErrorDecoder 处理错误` / `Retryer 决定是否重试` → 返回。
> 核心结论：**Feign 的一切扩展点都挂在"方法签名 → RequestTemplate"这条翻译链路上**。

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. 用一句话概括 Feign 是什么？原文那句"运行期动态提供"指的是什么？
> 2. 开发者使用 Feign 时，唯一需要手写的东西是什么？
> 3. 原生 Feign 的 Maven `groupId:artifactId` 是什么？Spring Cloud 路线的 starter 叫什么？
> 4. `@RequestLine` 负责什么？它的字符串格式有什么硬性约定？
> 5. `@Param` 绑定的是哪一类参数？query 参数和 header 能用它吗？
> 6. `Feign.builder()` 链条的收尾方法是什么？它接收什么参数、返回什么？
> 7. Feign 不能处理什么类型的数据？举两个原文明示的例子。
> 8. 文件上传该怎么做？为什么不能直接 `@Param` 传 `File`？
> 9. 在 Spring Boot 里接入 Feign，忘了哪个注解会导致注入失败？
> 10. 为什么写了 `logLevel(FULL)` 还是看不到 Feign 日志？
> 11. `Contract` 是干什么的？为什么 Spring Cloud 项目里 `@RequestLine` 不生效？
> 12. Feign 默认底层 HTTP 实现是什么？如何换成 OkHttp？
> 13. `ErrorDecoder` 与 `Retryer` 分别在链路的哪一步起作用？
> 14. Feign 与 WebClient 的选型分界线是什么？（提示：同步声明式 vs 响应式；二进制能力）
> 15. 原生 Feign 的 `@RequestLine` 与 Spring Cloud 的 `@FeignClient` + `@GetMapping` 是一套东西吗？

## 相关笔记

- **Feign**
- **Spring Cloud OpenFeign**
- **声明式HTTP客户端**
- **动态代理**
- [[REST]]
- [[负载均衡]]
- **服务发现**
- **熔断降级**
- **编码器与解码器**
- **WebClient**
- **RestTemplate**
- [[微服务]]

