---
title: "Introduction to Java Microservices with MSF4J"
source: "ebfe97e8733362e3.txt"
author: ""
tags:
  - Java/微服务框架
  - JAX-RS
  - WSO2
  - 教程
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 一般复习
source_chars: 834
---

# Introduction to Java Microservices with MSF4J

> [!abstract] 全文主线
> 一篇 MSF4J 入门文，按"是什么 → 引依赖 → 最小工程 → 完整 CRUD API → 与 Spring 集成"五步展开：
> **① `1.` 轻量级工具**，提供简单方式创建**高性能**服务 → **② `2.` Maven 依赖** → **③ `3.` Basic Project**（`3.1` Simple API、**标准 JAX-RS 注解**；`3.2` Application 主类启动；`3.3` 运行（IDE / jar，访问 `http://localhost:9090`）；`3.4` 启动配置：拦截器、全局拦截器、**session manager**）→ **④ `4.` Building an API Microservice**（`4.1` Model、`4.2` API、`4.3` 数据转换（GSON/Jackson）、`4.4` 运行，访问 `http://localhost:9090/menu`）→ **⑤ `5.` MSF4J and Spring**（`5.1` 依赖、`5.2` Meal API、`5.3` Controller 用 **Mustache 模板**、`5.4` 主类）。
> 一句话记忆：**MSF4J = WSO2 出的轻量微服务框架；JAX-RS 注解写端点，main 类一行启动，默认 9090 端口，可配拦截器和 Spring 注入。**

> [!info] 原文结构说明
> 语料保留了全部编号（`1 / 2 / 3 / 3.1 / 3.2 / 3.3 / 3.4 / 4 / 4.1 / 4.2 / 4.3 / 4.4 / 5 / 5.1 / 5.2 / 5.3 / 5.4`）与要点文字，**示例代码在抽取中丢失**。
> 本笔记**逐节展开、不合并编号**；代码按该标题下的标准形态补出并统一用 `> [!note] 补充` 标注；原文已写出的结论（端口 **9090**、JAX-RS 标准注解、GSON/Jackson、Mustache）原样保留。

**目录**

| 编号 | 主题 | 一句话 |
|---|---|---|
| 1 | 概述 | 轻量级工具，简单创建**高性能**服务 |
| 2 | Maven Dependencies | 引入 `msf4j-core` |
| 3 | Basic Project | 最小工程骨架 |
| 3.1 | Simple API | 用**标准 JAX-RS 注解**让方法处理请求 |
| 3.2 | Application | Main 类启动 |
| 3.3 | Running the Microservice | ① IDE 跑 main；② 跑 jar；访问 `http://localhost:9090` |
| 3.4 | Startup Configurations | main 类里加配置：拦截器、全局拦截器、session manager |
| 4 | Building an API Microservice | 含 CRUD 的完整 API |
| 4.1 | The Model | 数据模型 |
| 4.2 | The API | web controller 的每个方法包含什么 |
| 4.3 | Data Conversion Features | MSF4J 提供 **GSON、Jackson** 等多种转换库 |
| 4.4 | Running the API Microservice | 主类发布 controller，访问 `http://localhost:9090/menu` |
| 5 | MSF4J and Spring | 主要利用 **Spring 依赖注入** |
| 5.1 / 5.2 / 5.3 / 5.4 | 依赖 / Meal API / Controller（Mustache）/ 主类 | — |

---

### 1 概述

> [!note] 原文要点（原样保留）
> **它是一个轻量级的 tool，可以提供一种简单方式创建不同的服务用于高性能。**

| 要素 | 说明 |
|---|---|
| 形态 | **轻量级的 tool（工具/框架）** |
| 价值 | 提供**简单方式**创建不同的服务 |
| 目标 | **高性能（high performance）** |

> [!note] 补充：MSF4J 的出身
> **MSF4J = Microservices Framework for Java**，由 **WSO2** 开发。
> 底层基于 **Netty**（非阻塞 I/O）+ **JAX-RS（Jersey）**，这也是它"高性能"的来源。
> 定位与 Spring Boot / Bootique / Meecrowave 类似，都是**内嵌式微服务框架**，但更强调**轻量与吞吐**。

> [!tip] 复习建议
> 把 MSF4J 的三个关键词串起来记：**轻量（无容器、jar 即服务）+ 简单（JAX-RS 注解 + 一行启动）+ 高性能（Netty 异步 I/O）**。

> [!warning] 易错点
> MSF4J 是 **WSO2 生态**的框架，与 Spring 生态**无绑定关系**（第 5 节的 Spring 集成是可选能力）。
> 它的社区规模远小于 Spring Boot，选型时需考虑资料与人力成本。

---

### 2 Maven Dependencies

> [!info] 说明
> 原文仅有 `2. Maven Dependencies` 标题（依赖文本在抽取中丢失）。以下为复习用补全。

> [!note] 补充：Maven 坐标
> ```xml
> <dependency>
>     <groupId>org.wso2.msf4j</groupId>
>     <artifactId>msf4j-core</artifactId>
>     <version>2.7.5</version>
> </dependency>
> ```
> | 要素 | 值 |
> |---|---|
> | groupId | **`org.wso2.msf4j`** |
> | artifactId | **`msf4j-core`** |
> | 传递依赖 | **Netty**（传输）、**Jersey**（JAX-RS）、**GSON / Jackson**（数据转换，见 4.3） |
> | Spring 集成（第 5 节） | `msf4j-spring`（见 5.1） |

> [!warning] 易错点
> 与 Meecrowave、Bootique 一样，MSF4J 会传递带进 JAX-RS（Jersey）与 Netty。
> 若项目里已引了其他版本的 Netty/Jersey，**极易冲突**（表现为启动报 `NoSuchMethodError` 或端口绑定失败）。建议让 MSF4J 统一提供。

---

### 3 Basic Project

> [!tip] 本节定位
> 最小工程四件套：**写 API（3.1）→ 写 main（3.2）→ 跑起来（3.3）→ 加配置（3.4）**。

#### 3.1 Simple API

> [!note] 原文要点（原样保留）
> **通过一些注解去让每个方法处理请求去提供服务，这些注解是标准的 JAX-RS。**

```java
// 补充：用标准 JAX-RS 注解定义服务
import javax.ws.rs.*;

@Path("/hello")                                  // 资源路径
public class HelloService {

    @GET                                         // HTTP 方法
    @Produces(MediaType.TEXT_PLAIN)
    public String hello() {
        return "Hello MSF4J";
    }

    @GET
    @Path("/{name}")
    @Produces(MediaType.TEXT_PLAIN)
    public String helloName(@PathParam("name") String name) {
        return "Hello " + name;
    }
}
```

| 要点 | 说明 |
|---|---|
| 机制 | **通过注解让每个方法处理请求** |
| 注解来源 | **标准的 JAX-RS**（不是 MSF4J 私有注解） |

**常用 JAX-RS 注解速查**：

| 注解 | 作用 |
|---|---|
| `@Path("/xxx")` | 类上 = 基路径；方法上 = 子路径 |
| `@GET` / `@POST` / `@PUT` / `@DELETE` | HTTP 方法 |
| `@Produces(MediaType.X)` | 响应类型 |
| `@Consumes(MediaType.X)` | 请求体类型 |
| `@PathParam` / `@QueryParam` / `@HeaderParam` | 路径/查询/头参数 |
| `@DefaultValue` | 参数默认值 |

> [!note] 核心考点
> **"这些注解是标准的 JAX-RS"** —— 意味着 MSF4J **不发明私有注解**，学习成本归零：会 JAX-RS 就会 MSF4J，代码也能迁到其他 JAX-RS 框架（Jersey/CXF/RESTEasy）。

#### 3.2 Application

> [!note] 原文要点（原样保留）
> **Main 类启动。**

```java
// 补充：Application 主类
import org.wso2.msf4j.MicroservicesRunner;

public class Application {
    public static void main(String[] args) {
        // ① deploy 各个服务 → ② start 启动（默认 9090）
        new MicroservicesRunner()
                .deploy(new HelloService())
                .start();
    }
}
```

| 要素 | 说明 |
|---|---|
| 启动类 | **`MicroservicesRunner`**（MSF4J 的启动器） |
| 注册服务 | `.deploy(new HelloService())` —— 可链式部署多个 |
| 启动 | **`.start()`** |
| 形态 | **Main 类启动**（原文明确）—— 无外部容器 |

> [!note] 核心考点
> MSF4J 的启动范式就是 **`new MicroservicesRunner().deploy(...).start()`**：
> `deploy()` 注册服务实例，`start()` 拉起 Netty 监听。

#### 3.3 Running the Microservice

> [!note] 原文要点（原样保留）
> ① **在 IDE 中运行 main。**
> ② **运行 jar 包。**
> **之后通过 `http://localhost:9090` 可看到结果。**

| 方式 | 做法 |
|---|---|
| ① **IDE** | 直接**运行 main** 方法 |
| ② **jar** | **运行 jar 包**（`java -jar ...`，通常配合 shade 插件打成 fat jar） |

```bash
# 补充：② 打包后运行
mvn clean package
java -jar target/my-service.jar
```

```bash
# 访问
curl http://localhost:9090/hello
# Hello MSF4J
```

> [!note] 核心考点：**默认端口 9090**
> MSF4J 默认监听 **9090**（这一点与大多数框架的 8080 **不同**，是本文最容易记混的数字）。
> 访问地址形如 **`http://localhost:9090`**（3.3）与 **`http://localhost:9090/menu`**（4.4）。

> [!warning] 易错点
> ① 习惯性访问 8080 → 连接被拒。**MSF4J 默认是 9090**。
> ② 打成普通 jar（非 fat jar）运行 → `NoClassDefFoundError`（缺 Netty/Jersey 依赖）。

#### 3.4 Startup Configurations

> [!note] 原文要点（原样保留，逐条）
> **在上面 main 类的代码中加入一些代码可以进行配置。**
> **Eg：**
> **加入拦截器。**
> **全局拦截器，比如用于校验。**
> **如果需要 session 管理，加入 session manager。**

```java
// 补充：在 main 类中加入启动配置
public class Application {
    public static void main(String[] args) {
        new MicroservicesRunner()
                // ① 加入拦截器（局部）
                .addInterceptor(new MyInterceptor())

                // ② 加入全局拦截器（对所有请求生效，比如用于校验）
                .addGlobalRequestInterceptor(new AuthInterceptor())
                .addGlobalResponseInterceptor(new LoggingInterceptor())

                // ③ 需要 session 管理时加入 session manager
                .setSessionManager(new MySessionManager())

                .deploy(new HelloService())
                .start();
    }
}
```

| 配置项 | 原文表述 | 作用 |
|---|---|---|
| ① 拦截器 | **加入拦截器** | 对请求/响应做加工 |
| ② 全局拦截器 | **全局拦截器，比如用于校验** | **对所有请求生效**；典型用途 = **校验（鉴权、参数校验）** |
| ③ session manager | **如果需要 session 管理，加入 session manager** | 启用会话管理（默认无状态） |

> [!note] 核心考点：局部 vs 全局拦截器
> | 类型 | 生效范围 | 典型用途 |
> |---|---|---|
> | **局部拦截器** | 指定服务/方法 | 业务相关的加工 |
> | **全局拦截器** | **所有请求** | **校验**（鉴权、签名、限流）、统一日志、链路追踪 |
>
> 原文明确把"全局拦截器"的作用举例为**校验**——即"进门先查身份"。

> [!warning] 易错点
> ① 拦截器叠加**顺序**影响结果（先加的先执行），鉴权拦截器应**最先**注册。
> ② **默认无 session**（微服务倾向无状态）；需要会话时必须**显式** `setSessionManager`，否则 `getSession()` 返回 null。
> ③ 在全局拦截器里做**阻塞操作**（远程校验）会拖慢 Netty 的 I/O 线程——要注意异步化（与 **Undertow** 的教训一样）。

---

### 4 Building an API Microservice

> [!note] 原文要点（原样保留）
> **构建一个 API 包含 CRUD。**

| 要点 | 说明 |
|---|---|
| 目标 | 构建一个**包含 CRUD**（Create / Read / Update / Delete）的 API |

**CRUD 与 HTTP 方法/路径的映射**（补充标准形态）：

| 操作 | HTTP 方法 | 路径示例 |
|---|---|---|
| **C**reate | `POST` | `/menu` |
| **R**ead | `GET` | `/menu/{id}` 或 `/menu` |
| **U**pdate | `PUT` | `/menu/{id}` |
| **D**elete | `DELETE` | `/menu/{id}` |

#### 4.1 The Model

> [!info] 说明
> 原文仅有 `4.1. The Model` 标题（内容在抽取中丢失）。以下为复习用补全。

```java
// 补充：数据模型（Meal）
public class Meal {
    private int id;
    private String name;
    private double price;

    public Meal() {}                    // JSON 反序列化需要无参构造
    public Meal(int id, String name, double price) {
        this.id = id; this.name = name; this.price = price;
    }
    // getters / setters
}
```

| 要求 | 说明 |
|---|---|
| 无参构造 | JSON 库（GSON/Jackson）反序列化需要 |
| getter/setter | 属性读写 |
| 字段类型 | 与 JSON 字段对应（见 4.3） |

#### 4.2 The API

> [!note] 原文要点（原样保留）
> **创建 API 通过 web controller，每个方法包含下面内容。**（具体内容清单在抽取中丢失）

```java
// 补充：web controller 形式的 CRUD API
@Path("/menu")
public class MenuController {

    private static final Map<Integer, Meal> MEALS = new ConcurrentHashMap<>();

    @GET
    @Path("/{id}")
    @Produces(MediaType.APPLICATION_JSON)
    public Response getMeal(@PathParam("id") int id) {
        Meal meal = MEALS.get(id);
        return meal == null
                ? Response.status(Response.Status.NOT_FOUND).build()
                : Response.ok(meal).build();
    }

    @POST
    @Consumes(MediaType.APPLICATION_JSON)
    @Produces(MediaType.APPLICATION_JSON)
    public Response addMeal(Meal meal) {
        MEALS.put(meal.getId(), meal);
        return Response.status(Response.Status.CREATED).entity(meal).build();
    }

    @PUT
    @Path("/{id}")
    @Consumes(MediaType.APPLICATION_JSON)
    public Response updateMeal(@PathParam("id") int id, Meal meal) { ... }

    @DELETE
    @Path("/{id}")
    public Response deleteMeal(@PathParam("id") int id) { ... }
}
```

> [!note] 补充：每个方法通常包含的内容（对应原文"每个方法包含下面内容"）
> | 组成 | 说明 |
> |---|---|
> | **HTTP 方法注解** | `@GET` / `@POST` / `@PUT` / `@DELETE` |
> | **路径注解** | `@Path`（类上 + 方法上） |
> | **`@Produces`** | 响应内容类型（JSON） |
> | **`@Consumes`** | 请求体类型（写操作需要） |
> | **参数绑定注解** | `@PathParam` / `@QueryParam` / 直接接收 POJO（由数据转换库序列化） |
> | **返回 `Response`** | 用 `Response.ok(...)` / `Response.status(...)` 控制状态码 |

> [!warning] 易错点
> 返回 POJO 与返回 `Response` 二选一：直接 `return meal;` 时**无法自定义状态码**（固定 200）；需要 201/404 时必须用 `Response` 包装。

#### 4.3 Data Conversion Features

> [!note] 原文要点（原样保留）
> **MSF4J 提供多种不同数据转换库，如 GSON、Jackson 等。**

| 库 | 说明 |
|---|---|
| **GSON** | Google 的 JSON 库，轻量、API 简单 |
| **Jackson** | 事实标准 JSON 库，功能全面（注解丰富、流式 API） |
| 其他 | MSF4J 也支持 XML（JAXB）等其他转换（原文说"多种不同数据转换库"） |

```java
// 补充：显式指定使用某个数据转换库（示意）
// MSF4J 通过 DataMapper / 配置选择 GSON 或 Jackson 作为 JSON 绑定实现
new MicroservicesRunner()
        .addMessageBodyReader(new GsonMessageBodyReader())
        .addMessageBodyWriter(new GsonMessageBodyWriter())
        .deploy(new MenuController())
        .start();
```

> [!note] 核心考点
> "数据转换"发生在两处：**① 请求体 JSON → Java 对象（`@Consumes`）** 与 **② Java 对象 → 响应 JSON（`@Produces`）**。
> MSF4J **内置多种实现并可选**，因此无需自己写序列化代码——只需 `@Produces(APPLICATION_JSON)`。

> [!warning] 易错点
> GSON 与 Jackson 的**注解不通用**：`@SerializedName`（GSON）与 `@JsonProperty`（Jackson）不能混用。切换实现时注解要同步换。
> 另外二者对**日期格式、null 处理、未知字段**的默认行为不同，切换后可能出现字段丢失或解析失败。

#### 4.4 Running the API Microservice

> [!note] 原文要点（原样保留）
> **通过创建一个主类 Application 去发布上述 controller，然后通过 `http://localhost:9090/menu` 访问。**

```java
// 补充：主类发布 controller
public class Application {
    public static void main(String[] args) {
        new MicroservicesRunner()
                .deploy(new MenuController())     // 发布 controller
                .start();
    }
}
```

```bash
# 访问
curl http://localhost:9090/menu/1
curl -X POST http://localhost:9090/menu \
     -H 'Content-Type: application/json' \
     -d '{"id":1,"name":"Noodles","price":12.5}'
```

| 要素 | 说明 |
|---|---|
| 发布方式 | **创建一个主类 `Application` 去发布上述 controller**（`deploy(...)`） |
| 访问地址 | **`http://localhost:9090/menu`**（端口 9090 + `@Path("/menu")`） |

> [!warning] 易错点
> 忘了 `.deploy(new MenuController())` → 服务启动了但**没有任何端点**，访问 `/menu` 返回 404。这是一个"启动成功但不工作"的典型场景。

---

### 5 MSF4J and Spring

> [!note] 原文要点（原样保留）
> **可以应用 Spring 基于 MSF4J，主要利用 Spring 依赖注入功能。**

| 要点 | 说明 |
|---|---|
| 能否集成 | **可以应用 Spring 基于 MSF4J** |
| 主要目的 | **主要利用 Spring 的依赖注入（DI）功能** |

#### 5.1 Maven Dependencies

> [!info] 说明
> 原文仅有标题（依赖文本丢失）。以下为复习用补全。

> [!note] 补充：Spring 集成依赖
> ```xml
> <dependency>
>     <groupId>org.wso2.msf4j</groupId>
>     <artifactId>msf4j-spring</artifactId>
>     <version>2.7.5</version>
> </dependency>
> <dependency>
>     <groupId>org.springframework</groupId>
>     <artifactId>spring-context</artifactId>
>     <version>5.3.34</version>
> </dependency>
> ```

#### 5.2 Meal API

> [!note] 原文要点（原样保留）
> **一个简单的服务。**

```java
// 补充：Meal API —— 一个简单的服务（业务层，由 Spring 管理）
@Service                      // Spring 的 @Service：交给 Spring 容器
public class MealService {
    private final Map<Integer, Meal> meals = new ConcurrentHashMap<>();

    public Meal get(int id) { return meals.get(id); }
    public void add(Meal meal) { meals.put(meal.getId(), meal); }
    public void delete(int id) { meals.remove(id); }
    // ...
}
```

#### 5.3 Controller

> [!note] 原文要点（原样保留）
> **使用 Mustache template。**

```java
// 补充：Controller 使用 Mustache 模板渲染页面
@Path("/meals")
@Component                                 // 由 Spring 管理
public class MealController {

    @Autowired                             // Spring 依赖注入（第 5 节核心）
    private MealService mealService;

    @GET
    @Produces(MediaType.TEXT_HTML)
    public String list() {
        // 用 Mustache 模板渲染
        Mustache template = mustacheFactory.compile("meals.mustache");
        StringWriter writer = new StringWriter();
        template.execute(writer, mealService.getAll()).flush();
        return writer.toString();
    }
}
```

| 要素 | 说明 |
|---|---|
| 模板引擎 | **Mustache**（`{{变量}}` 语法，**无逻辑（logic-less）**模板） |
| 用途 | 渲染 HTML 页面（区别于 4.x 返回 JSON 的 API） |
| 依赖注入 | `@Autowired` / `@Component` —— **Spring DI**（本节核心） |

> [!note] 核心考点：本节的两个要点
> 1. **Spring DI**：Controller 由 Spring 容器创建，业务服务通过 `@Autowired` 注入——这就是原文"主要利用 Spring 依赖注入功能"的落地。
> 2. **Mustache 模板**：Controller 不只返回 JSON，也可以**渲染 HTML**（服务端渲染），模板用 Mustache。

#### 5.4 Main Program

> [!note] 原文要点（原样保留）
> **主类启动。**

```java
// 补充：Spring 集成场景下的主类
import org.wso2.msf4j.spring.MSF4JSpringApplication;

public class Application {
    public static void main(String[] args) {
        // 用 Spring 版启动器：从 Spring 容器中取出 bean 部署为微服务
        MSF4JSpringApplication.run(Application.class, args);
    }
}
```

> [!note] 核心考点
> 集成 Spring 后，启动器换成 **Spring 感知的入口**（`MSF4JSpringApplication`），
> 由它创建 Spring 容器、取出其中的 bean（如 `MealController`），再部署到 MSF4J 运行时。
> 于是**业务对象归 Spring 管，HTTP 归 MSF4J 管**——各司其职。

> [!question] 自测
> 1. MSF4J 的三个关键词？默认端口是多少？
> 2. 服务方法用什么注解？属于什么标准？
> 3. 启动器类名是什么？核心方法链？
> 4. 两种运行方式？
> 5. 全局拦截器的典型用途是什么？
> 6. 默认有没有 session？怎么启用？
> 7. CRUD 分别对应哪些 HTTP 方法？
> 8. MSF4J 提供哪些数据转换库？
> 9. 访问 `/menu` 的完整 URL 是什么？
> 10. 集成 Spring 主要为了什么能力？
> 11. 5.3 的 Controller 用什么模板引擎？

---

### 补充 A 核心 API 速查表

> [!note] 补充
> 语料未给出完整 API，此处为复习用结构化补全。

| API / 注解 | 归属 | 作用 |
|---|---|---|
| `MicroservicesRunner` | MSF4J | 启动器 |
| `.deploy(Object)` | MSF4J | 部署一个服务实例（可链式多个） |
| `.start()` | MSF4J | 启动（默认 **9090**） |
| `.stop()` | MSF4J | 停止 |
| `.addInterceptor(...)` | MSF4J | 局部拦截器 |
| `.addGlobalRequestInterceptor(...)` | MSF4J | **全局请求拦截器**（校验） |
| `.addGlobalResponseInterceptor(...)` | MSF4J | 全局响应拦截器 |
| `.setSessionManager(...)` | MSF4J | 启用 session 管理 |
| `@Path` / `@GET` / `@POST` / `@PUT` / `@DELETE` | **JAX-RS** | 端点定义 |
| `@Produces` / `@Consumes` | JAX-RS | 内容类型 |
| `@PathParam` / `@QueryParam` / `@HeaderParam` | JAX-RS | 参数绑定 |
| `Response.ok(...)` / `Response.status(...).build()` | JAX-RS | 构造带状态码的响应 |
| `MSF4JSpringApplication.run(...)` | MSF4J+Spring | Spring 版启动入口 |
| `@Component` / `@Service` / `@Autowired` | Spring | DI |
| `Mustache` / `MustacheFactory` | Mustache | 模板渲染 |

**端口与 URL 速记**：

| 场景 | URL | 出处 |
|---|---|---|
| 基础服务 | `http://localhost:9090` | 3.3 |
| Menu API | `http://localhost:9090/menu` | 4.4 |

---

### 补充 B 请求处理链路

> [!note] 补充
> 把 3.1-3.4 串成一条链路，便于整体记忆。

```mermaid
flowchart LR
    A["HTTP 请求 :9090"] --> B["Netty 接收"]
    B --> C["全局请求拦截器<br/>（校验/鉴权/日志）"]
    C --> D["局部拦截器"]
    D --> E["JAX-RS 路由<br/>（@Path 匹配）"]
    E --> F["数据转换<br/>JSON <-> POJO"]
    F --> G["Controller 方法"]
    G --> H["全局响应拦截器"]
    H --> I["HTTP 响应"]
```

> [!note] 核心结论
> **拦截器在路由之前**（所以全局拦截器能做"进门查身份"）；**数据转换在 Controller 前后**（`@Consumes` 进、`@Produces` 出）。

---

### 补充 C 与同类微服务框架对比

> [!note] 补充
> 语料未涉及对比，此处为选型复习补全。

| 框架 | 出品方 | 底层 | 默认端口 | 关键差异 |
|---|---|---|---|---|
| **MSF4J** | **WSO2** | **Netty** + Jersey | **9090** | 轻量高性能；WSO2 生态；社区小 |
| Spring Boot | Pivotal/VMware | Tomcat/Jetty/Undertow | 8080 | **生态最大** |
| Apache Meecrowave | Apache | **Tomcat** + OpenWebBeans + CXF | 8080 | Java EE 规范栈（CDI + JAX-RS） |
| Bootique | io.bootique | **Jetty** + Guice | 8080（且需 `-s`） | 模块化 + YAML + Guice |
| Quarkus | Red Hat | Vert.x/Netty + Arc | 8080 | 编译期增强、原生镜像 |
| Micronaut | OCI | Netty | 8080 | 编译期 DI、低内存 |

**选型结论**：

1. 已在 **WSO2 生态**（ESB、API Manager、Identity Server）→ **MSF4J** 是自然选择。
2. 追求生态与人力可得性 → **Spring Boot**。
3. 追求极致启动/内存 → **Quarkus / Micronaut**。
4. 想用 Java EE 标准注解 + 轻量 → **Meecrowave**。

> [!warning] MSF4J 的现实考量
> MSF4J 的**资料、示例、社区问答远少于 Spring Boot**，且主要活跃于 WSO2 用户群。
> 若团队没有 WSO2 背景，遇到问题时排障成本会明显更高。

> [!info] 记忆锚点
> 建议自己画一张"MSF4J 最小工程结构图"：
> `msf4j-core 依赖 → @Path 服务类（JAX-RS 注解）→ Application.main 中 new MicroservicesRunner().deploy(...).start() → 访问 :9090`。
> 核心结论：**MSF4J 的复杂度极低——它不发明注解（用 JAX-RS）、不发明启动方式（main 方法）、不发明端口约定之外的东西；记住 9090 和 MicroservicesRunner 就掌握了 80%。**

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. MSF4J 全称是什么？由哪家公司开发？
> 2. 它的三个定位关键词？
> 3. 底层用什么网络框架？JAX-RS 实现是哪个？
> 4. Maven 的 groupId 与 artifactId？
> 5. 服务方法用的注解属于什么标准？举三个注解。
> 6. 启动器类名？部署与启动分别调用什么方法？
> 7. **默认端口是多少？**（与大多数框架的差别）
> 8. 两种运行方式？
> 9. 局部拦截器与全局拦截器的区别？全局的典型用途？
> 10. 默认是否启用 session？如何启用？
> 11. CRUD 分别对应哪些 HTTP 方法？
> 12. MSF4J 提供哪些数据转换库？切换时要注意什么？
> 13. 4.4 中访问 Menu 的完整 URL？
> 14. 忘了 `deploy()` 会有什么现象？
> 15. 集成 Spring 主要利用它的什么能力？
> 16. Spring 集成场景下启动入口换成哪个类？
> 17. 5.3 的 Controller 用什么模板引擎渲染 HTML？
> 18. MSF4J 相对 Spring Boot 的优劣？

## 相关笔记

- **MSF4J**
- [[微服务]]
- **JAX-RS**
- **Jersey**
- [[Netty]]
- [[REST]]
- **CRUD**
- **GSON**
- **Jackson**
- [[Mustache]]
- **Spring Framework**
- [[依赖注入]]

