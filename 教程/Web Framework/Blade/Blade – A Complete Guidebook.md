---
title: "Blade – A Complete Guidebook"
source: "da4406ef0d6f6bcf.txt"
author: ""
tags:
  - Java/Web框架
  - Java/MVC
  - Netty
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 3132
---

# Blade – A Complete Guidebook

> [!abstract] 全文主线
> 一篇 **Blade**（Java MVC 框架）的**全景手册**，主线是**"打包运行 → 架构 → 路由 → 静态资源 → 请求/响应 → WebHook → 配置 → 模板 → 日志 → 定制 → 定时任务 → Session → 命令行"**。
> 一句话定位：**Blade 是一个基于 [[Java8]] 的 MVC 框架**，还包含**验证码生成、JSON 转换、数据库连接池**等周边库；本篇只关注 **`blade-mvc`**。
> 两大技术特征：**① 基于 [[Netty]]，无需外部应用服务器；② 不基于 Servlet 规范，因此请求/响应 API 自成一套**。

> [!warning] 语料说明
> 语料为纯文本大纲，**所有代码块（pom、路由定义、配置）在抽取中丢失**。
> 凡为便于复习补出的坐标 / 代码 / API，统一置于 `> [!note] 补充` 块中，不与原文混淆。

> [!warning] 原文编号异常（原样保留，不重排）
> - **第 6 节缺少 `6.7`**：`6.6 Headers` 之后直接是 `6.8 Reading Cookies`。
> - **缺第 14 节**：`13. Scheduled Tasks` 之后直接到 `15. Session Implementation`。
> - 4. 节出现拼写 "Routeing"（路由），保留原文。

> [!tip] 复习建议
> 三个必背事实：**① 打成 uber jar（Maven Assembly）；② 生命周期六步（Netty收请求 → 中间件 → WebHook → 路由 → 返回 → 清理）；③ 不基于 Servlet → API 不同**。
> 其余是大量"约定目录/默认路径"的记忆：`resources/static`、`resources/templates/`、`/webjars/`、`application.properties`。

## 目录概览

| 编号 | 小节 |
|---|---|
| 1 | 概述 |
| 2.1 / 2.2 | Bundling / Running |
| 3 | Understanding the Architecture（生命周期） |
| 4.1 / 4.2 / 4.3 | Basic Routes / Annotated Routes / Parameter Injection |
| 5 / 5.1-5.3 | Static Resources / Customizing Paths / Listing / WebJars |
| 6.1-6.6, 6.8（缺 6.7） | HTTP Request：Form / JSON / RESTful 参数 / Data Binding / 属性 / Header / Cookie |
| 7.1-7.6 | HTTP Response：简单输出 / 文件 / 模板 / 重定向 / Cookie / 其它 |
| 8 / 8.1 / 8.2 | WebHooks / 拦截所有请求 / 窄化到 URL |
| 9 / 9.1-9.3 | Configuration / 读取 / 前缀属性 / 多环境 |
| 10 / 10.1 / 10.2 | Templating / 默认引擎 / 外部引擎 |
| 11 / 11.1 / 11.2 | Logging / 定制 / 排除内置 |
| 12.1 / 12.2 | 自定义异常处理 / 自定义错误页 |
| 13 | Scheduled Tasks |
| 15（缺 14） | Session Implementation |
| 16 | Command Line Arguments |

---

## 1. 概述

- **Blade 是一个基于 Java 8 的 MVC 框架**。
- **它还包括一些其他的类库**，包括**生成验证码、JSON 转换、数据库连接池等**。
- **本篇文章只看 `blade-mvc`**。

> [!note] 核心结论
> Blade 的定位是**小而全**：核心是 MVC，周边打包了一堆常见工具，目标是"开箱即用、不引一堆第三方依赖"。
> 与同期框架对照：
> | 框架 | 底层 | 需要容器？ | 特点 |
> |---|---|---|---|
> | **Blade** | **Netty** | **否** | 简洁、内置功能多、**非 Servlet** |
> | **Jooby** | Netty/Jetty/Undertow 可选 | 否 | 服务器可插拔 |
> | [[Spring Boot]] | Tomcat 等 | 否 | 生态最大 |
> | **Vert.x** | Netty | 否 | 响应式 |

## 2. Getting Started

### 2.1 Bundling a Blade Application

原文要点：

- **由于 Blade web 应用是一个 jar 包，不像 war 一样包括 lib 目录存放其依赖的 jar**，**因此如何提供这些依赖 jar 是一个问题**。
- **解决：使用 Maven Assembly Plugin 技术**，**它会分解（unpack）pom.xml 中导入的任何 jar，然后将所有类捆绑在一个 uber jar 中**。

> [!note] 核心考点：为什么需要 uber jar（必背）
> | 打包形式 | 依赖放哪 | 能否 `java -jar` 直接跑 |
> |---|---|---|
> | **WAR** | `WEB-INF/lib/` 目录，由 Servlet 容器负责加载 | 不能（需外部容器） |
> | **普通 JAR** | 没有地方放依赖 jar（**jar 不能嵌套 jar 并被默认加载**） | 不行，缺依赖 |
> | **Uber / fat jar** | **解压所有依赖的 class，合并进同一个 jar** | ✅ **可以** |
>
> ```xml
> <plugin>
>     <groupId>org.apache.maven.plugins</groupId>
>     <artifactId>maven-assembly-plugin</artifactId>
>     <configuration>
>         <descriptorRefs><descriptorRef>jar-with-dependencies</descriptorRef></descriptorRefs>
>         <archive><manifest><mainClass>com.example.App</mainClass></manifest></archive>
>     </configuration>
>     <executions><execution><phase>package</phase><goals><goal>single</goal></goals></execution></executions>
> </plugin>
> ```
> **一句话**：因为 Blade **不用外部容器**（见 2.2），所以必须把依赖**打进同一个 jar** 才能独立运行。

### 2.2 Running a Blade Application

- **Blade 基于 Netty**，**因此允许 Blade 应用不需要任何外部的应用服务器**。

> [!note] 核心结论
> ```bash
> mvn clean package
> java -jar target/myapp-jar-with-dependencies.jar     # 自带 Netty，直接跑
> ```
> 因为没有 Servlet 容器依赖，启动的是一个**普通 Java 进程 + 内嵌 Netty**。这与 **Vert.x** / **Helidon** 的思路一致。

## 3. Understanding the Architecture

**生命周期如下**（六步，原文列举）：

1. **Netty 接收一个请求**；
2. **中间件被执行（可选）**；
3. **WebHooks 被执行（可选）**；
4. **Routing（原文写 Routeing）被执行**；
5. **响应返回给客户端**；
6. **清理**。

> [!note] 核心考点：请求处理流水线（必背顺序）
> ```
> Netty 收请求 → Middleware（可选） → WebHook（可选） → Routing → 写回响应 → 清理
> ```
> | 阶段 | 是否必经 | 作用 |
> |---|---|---|
> | Netty 接收 | ✅ 必经 | 网络层 IO，把 HTTP 请求交给上层 |
> | **Middleware** | 可选 | 通用横切处理 |
> | **WebHook** | 可选 | **在路由方法之前/之后执行**（见第 8 节） |
> | **Routing** | ✅ 必经 | 按 URL + HTTP 方法匹配到具体处理方法（第 4 节） |
> | 返回响应 | ✅ 必经 | 把结果写回（第 7 节） |
> | 清理 | ✅ 必经 | 释放请求上下文资源 |
>
> **易混点**：WebHook 与中间件的区别——**WebHook 明确围绕"路由方法的前后"**（第 8 节第一句），而 Middleware 更靠近网络层。

> [!info] 建议复习原图：Blade 请求生命周期图
> 一句话概括：图中请求自 Netty 进入，依次穿过中间件、WebHook、Routing 三层后输出；
> 核心结论是 **"中间件和 WebHook 都是可选层，Routing 才是必经的核心"**，自定义逻辑优先考虑挂到这两层而不是改 Routing。

## 4. Routing

- **路由是 MVC 的一种用于创建 URL 和 controller 绑定的机制**。
- **Blade 提供两种 routing：基础的（Basic）和可注解的（Annotated）**。

### 4.1 Basic Routes

- **用于一些简单的程序**（代码块丢失）。

> [!note] 补充
> ```java
> Blade.me()
>      .get("/hello", ctx -> ctx.text("Hello Blade"))
>      .start(App.class, args);
> ```
> 特点：**路由集中在启动类里**，直观但类多了以后会很长。

### 4.2 Annotated Routes

原文要点：

1. **为了将 route 定义到不同类，可使用 Annotated Routing**。
2. **首先，使用 `@Path` 定义 Controller**，**之后用 route 注解去标注相关的方法**。
3. **也可如下**（另一种写法，代码块丢失）。
4. **如果不给 `@Route` 注解加入任何参数（`@Route()`），那么每个 HTTP 请求都会被路由到那**。

> [!note] 核心考点
> ```java
> @Path("/user")                       // ① 类级：定义 Controller 的根路径
> public class UserController {
>     @GetRoute("/:id")                // ② 方法级：GET /user/:id
>     public String view(@PathParam Integer id) { ... }
>
>     @PostRoute("/save")              //    POST /user/save
>     public String save(...) { ... }
> }
> ```
> | 注解 | 层级 | 作用 |
> |---|---|---|
> | **`@Path`** | **类** | 定义该 Controller 的**根路径** |
> | **`@GetRoute` / `@PostRoute` / `@PutRoute` / `@DeleteRoute`** 或 `@Route` | **方法** | 定义子路径 + HTTP 方法 |
> | **`@Route()`（空参数）** | 方法 | **匹配任意 HTTP 请求**（原文明确指出） |
>
> **两种写法的取舍**：Basic 路由适合简单程序；Annotated 路由把定义分散到各个 Controller 类，适合结构化的应用。

> [!warning] 易错点
> `@Route()` 不带参数是"**万能匹配**"——写错/漏写参数会导致该方法吃掉所有请求，其它路由失效。

### 4.3 Parameter Injection

- **需要（某种）方式将参数传入 route**（代码块丢失）。

> [!note] 补充：常见的参数注入注解
> | 注解 | 来源 |
> |---|---|
> | `@PathParam` | URL 路径参数（配合 `/:id`） |
> | `@QueryParam` | 查询串参数 |
> | `@FormParam` / `@Param`（版本相关） | 表单参数 |
> | `@BodyParam`（或直接写 POJO，见 6.4） | JSON body |
> 详见第 6 节各小节。

## 5. Static Resources

- **Blade 也可以服务静态资源**，**只需要将其放入 `/resources/static`**（即 `src/main/resources/static`）。

> [!note] 核心结论
> **约定目录**：`src/main/resources/static` 下的内容可直接经 HTTP 访问，无需写任何映射代码。

### 5.1 Customizing the Paths

- **两种方式定义静态资源路径**（代码块丢失）。

> [!note] 补充
> ```java
> Blade.me().addStatic("/", "/custom/static/");     // ① 代码：(URL前缀,  classpath位置)
> ```
> ```properties
> # ② 配置
> mvc.statics=/static
> mvc.statics-path=/upload
> ```

### 5.2 Enabling the Resources Listing

- **配置后可以通过 HTTP 请求展示静态资源文件夹内容**。

> [!note] 补充 + 安全提醒
> ```properties
> mvc.statics-list=true     # 允许列出目录内容（类似 FTP 目录浏览）
> ```
> **只在开发环境开启**：生产开启会泄露目录结构，属于信息安全隐患。

### 5.3 Using WebJars

原文要点：

1. **可将静态资源打包为一个 JAR**，**Blade 默认将其路径映射到 `/webjars/` path**。
2. **需用额外的 maven 依赖**（坐标丢失）。

> [!note] 核心结论
> **WebJars** = 把 jQuery / Bootstrap 等前端库**打成 Maven 依赖**（jar），用依赖管理替代手工拷贝 js/css。
> Blade 的约定是把它们暴露在 **`/webjars/`** 路径下（如 `/webjars/jquery/3.6.0/jquery.min.js`）。
> 另有专门的 webjars-locator 依赖，可在页面里**不用写死版本号**（`/webjars/jquery/jquery.min.js`）。

## 6. HTTP Request

- **Blade 没有基于 Servlet 规范**，**因此它的请求和响应接口不一样**（即没有 `HttpServletRequest` / `HttpServletResponse`）。

> [!warning] 核心考点（影响后面所有小节）
> 因为**不是 Servlet**，所以：
> - 没有 `HttpServletRequest.getParameter()`，取参要用 Blade 自己的 API；
> - 不能依赖任何 Servlet Filter / Listener（对应地，Blade 用第 8 节的 **WebHook**）；
> - 但好处是**没有 Servlet 容器约束**，能跑在纯 Netty 上（见 2.2）。

### 6.1 Form Parameters

原文要点：

1. **使用 `request.query(paramtername, defaultValue)` 读取表单参数**（原文拼写为 `paramtername`）。
2. **或者使用注解对参数名和请求参数进行映射**（代码块丢失）。

> [!note] 补充
> ```java
> @PostRoute("/save")
> public String save(Request request) {
>     String name = request.query("name", "anonymous");   // ① 带默认值的取参
> }
> @PostRoute("/save2")
> public String save2(@Param("user.name") String name) {  // ② 注解绑定到方法参数
> }
> ```
> **第二种写法更好**：把 HTTP 参数直接绑定到方法签名，避免手工取值，也便于测试。

### 6.2 JSON Data

原文要点：

1. **假设有一个 POJO（被使用 **Lombok** 注解）**（代码块丢失）。
2. **当使用 JSON 作为参数请求 Blade**（代码块丢失）。
3. **可如下将 JSON 转换为 POJO**（代码块丢失）。

> [!note] 补充
> ```java
> @Data @NoArgsConstructor @AllArgsConstructor   // Lombok
> public class Product { private String name; private int price; }
>
> @PostRoute("/json")
> public String create(@RequestBody Product product) {   // JSON → POJO 自动完成
>     return product.getName();
> }
> ```
> **要点**：请求需带 `Content-Type: application/json`；框架负责反序列化。

### 6.3 RESTful Parameters

- **REST 请求参数在 URL 中是一种一等公民的写法**，如同 **`localhost:9000/user/42`**。

> [!note] 补充
> ```java
> @GetRoute("/user/:id")                      // :id = 占位符
> public String user(@PathParam Integer id) { return "id=" + id; }
> ```
> **为什么叫"一等公民"**：路径本身承载资源标识（`/user/42`），而不是靠查询串（`/user?id=42`）——这是 REST 风格的核心约定。
> 默认端口信息：`9000`（原文示例）。

### 6.4 Data Binding

- **可直接将 JSON 或者 Form 参数映射到 POJO 上**（代码块丢失）。

> [!note] 核心结论
> 6.2 解决 **JSON → POJO**，6.4 进一步说明**表单也能 → POJO**（两者统一为"数据绑定"）：
> ```java
> @PostRoute("/bind")
> public String bind(Product product) { ... }    // 无论是 form 还是 json，都绑定到同一个 POJO
> ```
> **收益**：Controller 方法只看业务对象，不关心传输格式。

### 6.5 Request and Session Attributes

- **从 request 和 session 设置和获取属性值**（代码块丢失）。

> [!note] 补充
> ```java
> request.attribute("key", value);             // request 作用域
> Object v = request.attribute("key");
>
> Session session = request.session();
> session.attribute("user", user);             // session 作用域
> User u = session.attribute("user");
> ```
> **作用域取舍**：`request` 只在本次请求有效（传递中间件结果）；`session` 跨请求（登录态等，见第 15 节）。

### 6.6 Headers

- **只能从 Header 读取值**（即 API 是只读的，不支持设置请求头——请求头由客户端决定）。

> [!note] 补充
> ```java
> String ua = request.header("User-Agent");    // 读
> Map<String, String> all = request.headers(); // 全部
> ```
> **"只能读取"是语义上的必然**：服务端对**请求头**只读；要写的是**响应头**（见 7.6）。

### 6.8 Reading Cookies（原文缺 6.7）

- **第二种方法是第一种的变种**（代码块丢失）。

> [!note] 补充
> ```java
> Cookie c = request.cookie("token");          // ① 按名取 Cookie 对象
> String v = request.cookieValue("token");     // ② 直接取值（① 的变种）
> ```
> Cookie 写入见 7.5。

## 7. HTTP Response

### 7.1 Simple Output

- **如下可简单返回 HTTP 200 和一些内容**（代码块丢失）。

> [!note] 补充
> ```java
> response.text("OK");       // 200 + text/plain
> response.json(obj);        // 200 + application/json
> response.html("<h1>");     // 200 + text/html
> ```

### 7.2 File Output

- **第一个参数是文件名，第二个参数是文件在 server 上实际路径**（代码块丢失）。

> [!note] 补充
> ```java
> response.download("report.xlsx", "/opt/data/report.xlsx");
> ```
> 注意两参含义不同：**① 客户端看到的下载文件名；② 服务端真实路径**。混淆二者会导致下载文件名错误或路径找不到。

### 7.3 Template Rendering

- **Blade 也可通过 template 渲染**；**默认 template 存储在 `src/main/resources/templates/`**。

> [!note] 核心结论
> ```java
> response.render("index", model);     // 对应 templates/index.*（见第 10 节）
> ```
> **默认模板目录约定**：`src/main/resources/templates/`。

### 7.4 Redirect

> [!warning] 原文此处缺失
> 无正文。

> [!note] 补充
> ```java
> response.redirect("/login");     // 302 重定向
> ```
> 注意与 7.3 **渲染模板**的区别：重定向是让客户端**再发一次请求**（地址栏会变、request 属性丢失）；渲染是服务端直接产出 HTML。

### 7.5 Writing Cookies

> [!warning] 原文此处缺失
> 无正文。

> [!note] 补充（与 6.8 读 cookie 配对）
> ```java
> response.cookie("token", "abc123");                 // 简单写
> response.cookie(new Cookie("token", "abc123").maxAge(3600).httpOnly(true));
> ```

### 7.6 Other Operations

> [!warning] 原文此处缺失
> 无正文。

> [!note] 补充：响应侧常见操作
> | 操作 | 说明 |
> |---|---|
> | `response.status(201)` | 设置状态码 |
> | `response.header("X-Token", v)` | **写响应头**（对应 6.6 的只读请求头） |
> | `response.contentType("application/xml")` | 设置 Content-Type |
> | `response.body(...)` / `.end()` | 写响应体 / 结束响应 |

## 8. WebHooks

- **它可以在 routing 方法之前或者之后执行**。
- **`WebHook` 接口定义如下**（代码块丢失）；**它是一个函数式接口，仅需要定义 `before` 方法**。

> [!note] 核心考点（呼应第 3 节生命周期第 3 步）
> ```java
> @FunctionalInterface
> public interface WebHook {
>     boolean before(Request request, Response response);   // 返回 false 通常表示中断后续处理
>     // default after(...) 也有默认实现
> }
> ```
> | 要点 | 说明 |
> |---|---|
> | 执行时机 | **路由方法之前**（主要）或之后 |
> | 接口性质 | **函数式接口**（只有一个抽象方法 `before`），可用 lambda |
> | 典型用途 | 鉴权、日志、跨域、请求改写 |

### 8.1 Intercepting Every Request

- **`@Bean` 注解告诉 Blade 框架通过 IoC 容器扫描类**；**`@Bean` 注释在 `WebHook` 实现类上，用于拦截任何全局的 URL**。

> [!note] 核心结论：**全局拦截器 = 实现类 + `@Bean` 两个要素**
> ```java
> @Bean                                // ① 让 IoC 容器扫到这个实现类
> public class GlobalHook implements WebHook {
>     @Override public boolean before(Request req, Response res) {
>         // 拦截任意 URL
>         return true;                 // true 继续；false 中断
>     }
> }
> ```
> **`@Bean` 的作用在这里是"发现标记"**：没有它，Blade 的 IoC 容器不会扫描这个类，拦截器也就不会生效。

### 8.2 Narrowing to a URL

- **可通过代码指定特定的 URL，去执行一些 code 在 route 方法前**（代码块丢失）。

> [!note] 补充
> ```java
> Blade.me()
>      .before("/admin/*", ctx -> {            // 只对 /admin/* 生效
>          if (ctx.session().attribute("user") == null) ctx.redirect("/login");
>      })
>      .start(App.class, args);
> ```
> **与 8.1 的对照**：
> | 方式 | 作用范围 | 写法 |
> |---|---|---|
> | 8.1 `@Bean` + 实现类 | **全部 URL** | 类 + 注解 |
> | 8.2 指定 URL 注册 | **特定路径** | 启动时调用 API 注册 |

## 9. Configuration

- **在 Blade 中，配置是完全可选的**，**因为每个事情都可以默认地工作**。
- **然而，可以有一些定制的配置在 `src/main/resources/application.properties`**。

> [!note] 核心结论
> **配置 = 可选 + 约定默认值**（与第 3 节的"可选层"思路一致）。默认配置文件：**`application.properties`**。

### 9.1 Reading the Configuration

- **通过如下方式读取配置**（代码块丢失）；**第二种 `WebContext.blade().env("xxx","xxx")` 有默认值**。

> [!note] 补充：两种读法
> ```java
> // ① 通过 WebContext
> String v1 = WebContext.blade().env("app.name");            // 单参：无默认值
> String v2 = WebContext.blade().env("app.name", "default"); // 双参：带默认值
> ```
> | 方法 | 是否带默认值 |
> |---|---|
> | `env(key)` | 否（取不到返回 null） |
> | **`env(key, defaultValue)`** | **是** |

### 9.2 Configuration Attributes

- **Blade 可将带有前缀的全局配置项一次读取到一个 map 中**（代码块丢失）。

> [!note] 补充
> ```properties
> # application.properties
> jdbc.url=jdbc:mysql://localhost:3306/test
> jdbc.user=root
> jdbc.password=secret
> ```
> ```java
> Map<String, String> jdbc = Blade.me().config().get("jdbc");   // 一次取出 jdbc.* 全部配置
> ```
> **收益**：同类配置（数据源、OSS、自定义前缀）不用逐个 key 读，直接转 map。

### 9.3 Handling Multiple Environments

原文要点：

- **可以在启动时指定参数**，**然后 Blade 自动寻找合适的配置文件**，例如：
  - **`application-prod.properties`**（代码块丢失）。

> [!note] 补充
> ```bash
> java -jar app.jar --env=prod     # 或 --app.env=prod（版本相关）
> ```
> Blade 会按 `--env` 指定的环境名去加载 **`application-{env}.properties`**，实现 **dev / test / prod 多环境切换**。
> **注意**：这是 SPI 式覆盖/追加机制，通常 `application.properties` 作为公共默认、`application-prod.properties` 覆盖它。

## 10. Templating

- **可以使用任何外部引擎**（即模板引擎是可插拔的）。

### 10.1 Using the Default Engine

- **默认使用内部自带引擎**，**通过 `${}` 解析变量**（代码块丢失）。

> [!note] 补充
> ```html
> <!-- src/main/resources/templates/index.html -->
> <h1>Hello ${name}</h1>
> ```
> ```java
> map.put("name", "Blade");
> response.render("index", map);      // 或 model.andMap(...)
> ```
> 与 7.3 呼应：模板默认放在 `src/main/resources/templates/`。

### 10.2 Plugging in an External Engine

原文要点：

1. **引入外部引擎需要加入依赖**（坐标丢失）。
2. **使用一个简单的配置去启用外部引擎**；**现在任何在 `src/main/resources/templates/` 下的文件都会被新引擎解析**。

> [!note] 补充
> ```xml
> <!-- 例：Jetbrick / Velocity / Freemarker 的 Blade 集成包 -->
> <dependency>
>     <groupId>com.bladejava</groupId>
>     <artifactId>blade-template-jetbrick</artifactId>
> </dependency>
> ```
> ```properties
> mvc.template.render=true            # 启用/切换引擎（版本相关）
> # 或 (@Bean) 声明 TemplateEngine 实现
> ```
> **要点**：**模板目录不变**（仍是 `templates/`），换的是**解析引擎**。这是"面向接口 + 实现可替换"的又一次体现。

## 11. Logging

- **Blade 使用 `slf4j-api` 作为日志接口**，**它包含一个默认的实现 `blade-log`**，**因此，无需引入任何额外的 jar，就可使用日志**。

> [!note] 核心结论
> | 层 | 组件 |
> |---|---|
> | **接口** | **`slf4j-api`**（标准门面） |
> | **默认实现** | **`blade-log`**（内置） |
> | **收益** | **零配置即可打日志**，不必先选 Logback/Log4j2 |
>
> 提醒：`slf4j-api` 只是门面，**必须有一个 binder/实现**才能输出；Blade 替你把这一步做完了。

### 11.1 Customizing the Integrated Logger

- **如果需要更改日志级别**（代码块丢失）。

> [!note] 补充
> ```properties
> # application.properties
> blade.log.level=DEBUG          # 调整内置日志级别
> ```

### 11.2 Excluding the Integrated Logger

原文要点：

1. **也可引入其他的 logger**（如 Logback / Log4j2）。
2. **移除集成的默认 logger 以防冲突**。

> [!note] 补充：切换 + 排除
> ```xml
> <dependency>
>     <groupId>com.bladejava</groupId>
>     <artifactId>blade-core</artifactId>
>     <exclusions>
>         <exclusion>                      <!-- ② 排除内置实现，避免多个 binder 冲突 -->
>             <groupId>com.bladejava</groupId>
>             <artifactId>blade-log</artifactId>
>         </exclusion>
>     </exclusions>
> </dependency>
> <dependency>                             <!-- ① 引入自己的实现 -->
>     <groupId>ch.qos.logback</groupId>
>     <artifactId>logback-classic</artifactId>
> </dependency>
> ```

> [!warning] 易错点
> **不排除内置 logger 而直接加 Logback** → classpath 上**多个 SLF4J 绑定** → 启动警告 "Multiple bindings"，且日志行为不可预期。

## 12. Customizations

### 12.1 Custom Exception Handling

- **当 `app.devMode` 是 `true` 时，默认的异常处理器会启动并打印异常信息在控制台**；**可以自定义一个异常处理器**（代码块丢失）。

> [!note] 补充
> ```java
> Blade.me().exception(e -> {
>     // 自定义处理：记录日志 + 返回统一 JSON 错误结构
> }).start(App.class, args);
> ```
> | 模式 | 行为 |
> |---|---|
> | **`app.devMode=true`** | 内置处理器把异常**打印到控制台**（便于开发调试） |
> | **生产（`devMode=false`）** | 应切换到**自定义处理器**：不要向客户端暴露堆栈 |

> [!warning] 易错点（安全）
> 生产环境若仍用默认的开发模式处理器，会把**堆栈信息泄露给客户端**。上线必须显式配置自定义异常处理。

### 12.2 Custom Error Pages

原文要点：

1. **可以对 HTTP 错误代码定制个性化页面**；**通过配置在 `application.properties`**；**这些 html 放在 `src/main/resources/templates`**（代码块丢失）。
2. **在页面中可获取堆栈信息**（代码块丢失）。

> [!note] 补充
> ```properties
> mvc.view.404=404            # 对应 templates/404.html
> mvc.view.500=500            # 对应 templates/500.html
> ```
> 页面里可以通过模板变量取到错误信息/堆栈。
> **同一提醒**：错误页中输出堆栈信息**仅限开发环境**，生产应隐藏（与 12.1 同理）。

## 13. Scheduled Tasks

原文要点：

1. **定时调度某个方法**（代码块丢失）。
2. **之后使用 `TaskManager` 类的如下方法执行一些操作**（代码块丢失）。

> [!note] 补充
> ```java
> @Bean
> public class ReportTask implements Runnable {
>     @Override public void run() { /* 定时逻辑 */ }
> }
>
> TaskManager.schedule(1000L, 5000L, new ReportTask());   // (初始延迟, 周期, 任务)
> TaskManager.unSchedule(taskId);                          // 取消
> ```
> 典型 API：`TaskManager.schedule(...)` / `TaskManager.unSchedule(...)` 等。
> **注意**：任务实例通常也要被 IoC 容器管理（`@Bean`），才能在任务里注入依赖。

## 15. Session Implementation（原文缺第 14 节）

原文要点：

1. **默认，session 信息存储在内存中**。
2. **假设希望 session 存储在其他介质中，如 [[Redis]]**。
3. **对 `Session` 接口创建一个 `RedisSession` wrapper**（代码块丢失）。

> [!note] 核心考点：Session 存储可替换（策略模式）
> ```java
> public class RedisSession implements Session {      // ① 实现 Session 接口
>     @Override public void attribute(String name, Object value) { redis.set(key(name), value); }
>     @Override public <T> T attribute(String name) { return redis.get(key(name)); }
>     ...
> }
> ```
> | 存储 | 特点 |
> |---|---|
> | **内存（默认）** | 零依赖、最快；**重启即丢、无法多实例共享** |
> | **Redis（自定义 wrapper）** | 可持久化、**多实例共享 session**（水平扩展必需） |
>
> ⇒ 实现方式就是**对 `Session` 接口做一个包装（wrapper）**，然后替换默认实现。
> 这与 **Jooby** 的 in-memory / cookie-based session 取舍思路一致。

## 16. Command Line Arguments

- **当从一个命令行运行 Blade 时，三种设置可以用于更改默认行为**（代码块丢失）。

> [!note] 补充：三类常用启动参数
> | 参数 | 作用 | 示例 |
> |---|---|
> | **端口** | 修改监听端口 | `--server.port=9001` |
> | **环境** | 指定 profile（见 9.3） | `--env=prod` |
> | **devMode / 其它开关** | 打开提示、热加载等 | `--devMode=true` |
>
> ```bash
> java -jar app.jar --server.port=9001 --env=prod
> ```
> **优先级常识**：命令行参数通常**覆盖**配置文件里的同项（与 **Helidon** Config 的覆盖规则同理念）。

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> 1. Blade 基于什么 Java 版本？还包含哪些周边类库？本篇聚焦哪个模块？
> 2. 为什么要把 Blade 应用打成 uber jar？用什么插件？它做了什么？
> 3. 为什么 Blade 不需要外部应用服务器？它基于什么？
> 4. 请求生命周期的六个阶段分别是什么？其中哪些是可选的？
> 5. Blade 提供哪两种路由方式？各自的适用场合？
> 6. `@Path` 加在哪里？`@Route()` 不带参数意味着什么？
> 7. 静态资源默认放在哪个目录？
> 8. 开启资源列表有什么风险？
> 9. WebJars 默认映射到哪个 URL 路径？
> 10. 为什么说 Blade 的 request/response 接口不一样？
> 11. 读取表单参数的方法名与两种写法是什么？
> 12. REST 参数在 URL 里怎么写？
> 13. Data Binding 能把什么映射到 POJO？
> 14. 为什么 header 只能读不能写？要写去哪里写？
> 15. 读取 cookie 的两种方法是什么？
> 16. 文件输出的两个参数分别是什么意思？
> 17. 模板默认放在哪个目录？
> 18. WebHook 在什么时候执行？它的接口性质是什么？
> 19. 全局 WebHook 要加什么注解才能生效？`@Bean` 在这里的作用是什么？
> 20. 配置文件叫什么？为什么说是"完全可选"的？
> 21. `env(key, default)` 与 `env(key)` 的区别？
> 22. 如何一次读取带同一前缀的配置？
> 23. 多环境配置文件的命名规则是什么？
> 24. 默认模板引擎用什么语法？如何换成外部引擎？
> 25. Blade 默认用什么日志门面和实现？换实现时为什么要排除内置 logger？
> 26. `app.devMode` 为 true 时异常怎么表现？为什么要自定义？
> 27. 错误页 HTML 放在哪里？如何在页面显示堆栈？
> 28. 定时任务用哪个类管理？
> 29. 默认 Session 存在哪里？想换到 Redis 要做什么？
> 30. 命令行常见的三类参数是什么？

## 相关笔记

- **Blade**
- [[Netty]]
- [[MVC]]
- **IoC**
- [[Servlet]]
- **WebJars**
- [[Redis]]
- **日志框架**
- **定时任务**
- [[Maven]]
- [[Java8]]
