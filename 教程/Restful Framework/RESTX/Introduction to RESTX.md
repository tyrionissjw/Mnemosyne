---
title: "Introduction to RESTX"
source: "8eadb9fc5b6d6330.txt"
author: ""
tags:
  - Java/REST框架
  - Java/依赖注入
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 一般复习
source_chars: 1316
---

# Introduction to RESTX

> [!abstract] 全文主线
> 一篇 **RESTX** 框架上手教程，主线是**从零跑起一个 REST 服务的完整 CLI 流水线**：
> **安装 `restx` shell → `shell install` 安装核心插件 → `app new` 向导生成骨架 → 构建并运行 → 写 Resource → 写 Module（DI）→ 写 Launcher → 授权配置**。
> 一句话定位：RESTX = **轻量级 Java REST 框架**，最大的差异化在于**自带 admin console 与 shell/命令行工具**，并且**默认要求认证**（安全的默认态）。

> [!warning] 语料说明
> 语料为纯文本大纲，**代码块/命令在抽取中丢失**（仅保留了 `shell install`、`app new` 两条命令原文）。
> 凡为便于复习补出的坐标、代码、目录约定，统一置于 `> [!note] 补充` 块中。

> [!warning] 原文编号缺口（按规范原样保留）
> 原文的编号序列是 **1、2、3、4、5、6、7、8 ... 直接跳到 12**（第 9/10/11 节不在语料中，可能是抽取丢失或原文就未包含）。**中间编号缺失，不做重排。**
> 另：第 3 节出现拼写 `RESX`（应为 RESTX），属原文笔误，原样保留并标注。

> [!tip] 复习建议
> 两条主线必须分清：**① 脚手架 CLI 流程**（3→4→5，纯记忆命令）；**② 运行时三件套**（Resource 定义路由 / Module 定义依赖 / Launcher 启动 Jetty）。后者才是写业务时要反复用的。

## 目录概览

| 编号 | 小节 | 关键词 |
|---|---|---|
| 1 | 概述 | 轻量级 Java REST 框架 |
| 2 | Features | JSON、参数、路由、过滤、监控、admin console |
| 3 | Configuration | `restx` shell / 命令应用 |
| 4 | Installing Core Plugins | `shell install`、选 `io.restx:restx-core-shell`、自动重启 |
| 5 | Shell App Bootstrap | `app new` 向导、构建、运行、admin/admin |
| 6 | A RESTX Resource | `HelloResource`、`@RestxResource`、`@RolesAllowed` |
| 7 | The Module Class | `@Module`、`@Provides`、`@Named`、`SignatureKey` |
| 8 | The Launcher Class | embedded Jetty、`restx.app.package` |
| 12（编号跳跃） | Authorization | 默认认证、401、`@PermitAll`、403、文件系统存角色 |

---

## 1. 概述

- **RESTX** 是一个**轻量级的 Java REST 框架**。

> [!note] 补充：定位对比（原文只给了"轻量级"，便于复习时锚定坐标）
> | 框架 | 形态 | 特色 |
> |---|---|---|
> | **RESTX** | 轻量 **REST 专用**框架 | 自带 **admin console + shell 脚手架**、**默认开启认证** |
> | [[Spring Boot]] / Spring MVC | 全栈生态 | 生态最广，起步依赖多 |
> | **JAX-RS**（Jersey/RESTEasy） | **标准规范** | 标准化 annotations，跨实现可移植 |
> | **Vert.x** / Jooby | 响应式微框架 | NIO、多服务器可插拔 |

## 2. Features

RESTX **拥有大部分 REST 框架的功能**：

| 能力 | 说明 |
|---|---|
| **提供和使用 JSON** | 请求/响应体自动做 [[JSON]] 序列化/反序列化 |
| **查询和路径参数** | Query parameter / Path parameter 支持 |
| **路由和过滤机制** | Route 定义端点；Filter 做横切处理（日志、鉴权等） |
| **使用统计和监控** | 内建 usage statistics & monitoring |
| **admin console** | 管理控制台（Web UI） |
| **command line** | 命令行工具（即第 3 节的 shell） |

> [!note] 核心考点
> **admin console + command line** 是 RESTX 相对同类框架的**差异化 feature**。它决定了第 3-5 节的"脚手架式开发体验"：**项目不是手写 pom 拼出来的，而是用 shell 向导生成的**。
> 内置的 **统计/监控** 也是开箱即用的，不像多数框架需要额外接 Spring Boot Actuator 之类的模块。

> [!info] 建议复习原图：RESTX 的 admin console
> 一句话概括：它是一个内嵌的可视化管理台；核心结论是**运维能力（监控、统计、配置查看）不需要额外开发**，属于框架出厂自带。

## 3. Configuration

- RESTX 附带了一个**方便的 shell / 命令应用程序**，用于**快速启动 Java 项目**。
- **首先，需要安装这个应用程序**（通过命令 **`restx`**）。

> [!warning] 原文笔误标注
> 原文此处写的是 "**RESX** 附带了一个方便的 shell"，缺 `T`，应为 RESTX。保留原文不作修改。

> [!note] 补充：CLI 安装与常用命令
> ```bash
> # 安装（通常是一条一行式脚本，安装后在 PATH 中提供 restx 命令）
> curl -L http://restx.io/install.sh | sh
>
> restx              # 进入 RESTX shell（交互式）
> ```
> 进入 shell 后的提示符形如 `restx>`，第 4、5 节的命令都在其中执行。

> [!warning] 易错点
> "安装 shell 应用"与"安装插件"是**两件事**（分别是第 3 节和第 4 节）。只装了 shell 却直接 `app new`，会提示找不到该命令/插件。

## 4. Installing Core Plugins

- 现在**是时候安装核心插件**，以便**能够从 shell 本身创建应用程序**。
- **在 RESTX shell 中，执行**：
  ```bash
  shell install
  ```
- 之后**会提示选择要安装哪些插件**，需要**选择 `io.restx:restx-core-shell`**。
- **Shell 安装成功后会自动重启**。

> [!note] 核心考点：`shell install` 三步
> 1. 输入 `shell install` → 2. 在候选插件里勾选 **`io.restx:restx-core-shell`**（这是**创建 app 能力**的提供者）→ 3. 安装完成后 **shell 自动重启**以加载新插件。
>
> **不安装 core-shell 插件，下一步的 `app new` 就不存在。**

> [!warning] 易错点
> 看到 shell 自动重启不要以为异常/断开了——这是**预期行为**，重启后插件才生效。

## 5. Shell App Bootstrap

原文流程四步：

1. **使用上面安装的插件来 bootstrap 一个新 app**，RESTX 提供**向导式安装**，执行：
   ```bash
   app new
   ```
   **命令会触发 wizard**。
2. **一旦生成完毕，可构建工程**。
3. **一旦构建成功，可以运行 app server，通过相应 URL 访问**。
4. **默认用户名是 `admin/admin`**。

> [!note] 关键结论：三条命令串起来的"出生流程"
> ```bash
> restx            # ③ 进入 shell
> shell install    # ④ 装 io.restx:restx-core-shell（之后自动重启）
> app new          # ⑤ 向导式创建项目（填 groupId/artifactId/package...）
> # 生成后
> mvn clean install # 构建工程
> mvn exec:java     # 或运行 Launcher，见第 8 节
> ```
> 访问时会先跳到 admin console 登录页，凭据 **admin / admin**。

> [!warning] 易错点
> `admin/admin` 是**默认凭据**，仅用于本地开发。生产必须改（这与第 12 节"RESTX 默认要求认证"的设计理念一致——**默认安全**），否则等于把管理台敞开。

## 6. A RESTX Resource

原文要点：

| 要点 | 说明 |
|---|---|
| 位置 | **Route 定义在 `<main_package>.rest.HelloResource`** |
| 注解 | **`@RestxResource` 声明它是一个 RESTX 可以识别的 resource** |
| Base 路径 | **定义在 `src/main/webapp/WEB-INF/web.xml`** |
| 返回值 | **`Message` 作为方法返回值，它只是一个 Java Bean（无需任何注解），RESTX 会将其序列化为 JSON** |
| 权限 | **通过角色 `@RolesAllowed` 控制访问权限** |

> [!note] 核心考点：Resource = 普通 POJO + 注解路由，返回值也是一个普通 POJO
> 值得强调的是后半句：**`Message` 不需要任何注解**（既不是 `@XmlRootElement` 也不是 JPA 实体），RESTX 依然会把它序列化成 JSON。
> 这说明 RESTX 走的是**约定式序列化**：输出 Java Bean → JSON，信息源是 getter，无需声明式元数据。

> [!note] 补充：Resource 典型形态
> ```java
> @RestxResource
> public class HelloResource {
>     @GET("/message")
>     public Message sayHello() {
>         return new Message("Hello RESTX");   // 自动转 JSON
>     }
>
>     @RolesAllowed("admin")                   // 仅 admin 可访问
>     @DELETE("/message/{id}")
>     public void delete(String id) { ... }
> }
> ```
> - 方法级路由注解：`@GET / @POST / @PUT / @DELETE`（值为路径）
> - 路径参数：`@Param("id")`
> - 与 **JAX-RS** 的区别：类上标注 **`@RestxResource`**（JAX-RS 用 `@Path`）。
> - **注意层级分工**：`@RestxResource` 负责"被框架识别"，而**根/base 路径在 `web.xml`**（传统 WAR 部署配置），这是 RESTX 偏老派的地方。

> [!warning] 易错点
> 只写 `@RestxResource` 而忘了在 `web.xml` 里配置 base 路径，端点**不会被路由到**（404）。另外如果该类不在规定的 `<main_package>.rest` 包下，可能不会被扫描到——**package 约定参与isting扫描**。

## 7. The Module Class

原文要点：

1. **RESTX 使用基于 J2EE-standard 的 DI 注解**，比如 **`@Named`**。
2. 它还有一些**自定义注解**，比如 **`@Module` 和 `@Provides`**。
3. **`@Module` 定义一个 class 可以用于定义其他模块**，**类似 Spring 中 `@Configuration`**。
4. **`@Provides` 暴露一个 component**，**类似 Spring 中 `@Bean`**。
5. **`@Named` 注释用于指示生成的组件的名称**。
6. **`SignatureKey` 用于将发送给客户端的内容进行签名**，比如**设置 cookie**。

> [!note] 核心考点：把 RESTX 的 DI 映射到 Spring（必背对照表）
> | RESTX | Spring 对应 | 含义 |
> |---|---|---|
> | **`@Module`** | `@Configuration` | 声明该类是**装配/定义其他组件的容器** |
> | **`@Provides`** | `@Bean` | 方法级：**暴露（提供）一个 component 实例** |
> | **`@Named`** | `@Bean(name=...)` / `@Qualifier` | 指定组件的**名称**（用于消歧/按名注入） |
> | `@Inject`（标准 JSR-330） | `@Autowired` | 注入点 |
> | **`SignatureKey`** | （无直接对应） | 一个**用于签名**的 key 类型 |
>
> **本质**：RESTX 的 DI 建立在标准 JSR-330（`javax.inject`：`@Inject` / `@Named`）之上——即原文所谓 "J2EE-standard DI 注解"——只是在此之上补了 `@Module`/`@Provides` 这一层（语义等价于 Google **Guice** 的同名注解）。

> [!note] 补充：`SignatureKey` 的作用
> `SignatureKey` 是 RESTX 用来**给下发到客户端的数据签名**的密钥对象。
> 典型场景：**设置 cookie、签发 token**——客户端拿到的字符串携带服务端用 `SignatureKey` 生成的签名，**篡改后验签失败**。
> 这与很多框架的 "secret key" 概念一致（可对比 **Jooby** 的 `application.secret`）：**必须保密、必须够随机，泄露即可伪造会话**。

> [!question] 自测
> 想把同一个接口的两个实现类同时注入到不同地方，RESTX 里靠哪个注解区分？（`@Named` 指定组件名）

## 8. The Launcher Class

原文要点：

1. **运行 app 在 embedded jetty server**（内嵌 **Jetty** 服务器）。
2. **`System.setProperty("restx.app.package", "restx.demo");`** 声明相关类的包名。

> [!note] 核心考点：Launcher 两件事
> ```java
> public class AppServer {
>     public static void main(String[] args) throws Exception {
>         System.setProperty("restx.app.package", "restx.demo");  // ① 告知扫描根包
>         new AppServer().start();                                 // ② 启动内嵌 Jetty
>     }
> }
> ```
> ① **`restx.app.package` 系统属性 = 扫描范围声明**：RESTX 靠它去发现 `@RestxResource`、`@Module` 等类。**包名写错等于什么都扫不到**（比启动失败更隐蔽：服务起来了但没有任何端点）。
> ② 因为是**内嵌 Jetty**，所以不需要外部 Servlet 容器，直接 `main()` 启动；同时它也保留了 WAR 部署能力（见第 6 节的 `web.xml`）。

> [!warning] 易错点
> `System.setProperty` 必须在**扫描发生之前**执行（即 `new AppServer()` 之前）。放在启动之后设值没有任何效果。

## 12. Authorization（编号跳跃，原文从 8 直接到 12）

原文要点：

1. **RESTX 框架默认需要认证**：访问 endpoint 时，**如果没有认证信息，默认返回 `401`**。
2. 若**希望 endpoint 不加认证也可访问，使用 `@PermitAll`**。
3. **也可指定可访问的角色：使用 `@RolesAllowed`**；**如果用户不是 admin 角色，返回 `403`**。
4. **默认，角色信息和用户信息存储在文件系统中**。
5. **默认这些文件的加载是定义在 app module 中**。

> [!note] 核心考点：状态码 × 状态的对应关系（必背）
> | 场景 | 结果 | 状态码 |
> |---|---|---|
> | **没有任何认证信息**（未登录/anonymous） | 拒绝 | **401 Unauthorized** |
> | **已认证但角色不足**（不是 admin） | 拒绝 | **403 Forbidden** |
> | 标注了 **`@PermitAll`** | **放行**（无需认证） | 200 |
> | 标注了 **`@RolesAllowed("admin")`，且用户是 admin** | 放行 | 200 |
>
> **一句话记：401 = 不知道你是谁；403 = 知道你是谁但不够格。**

> [!note] 关键结论：「默认拒绝」的安全设计
> 多数框架是"默认放行、显式加安全"，RESTX 反过来——**默认就要认证**，要用 `@PermitAll` 才放行。这种 **secure by default** 的设计，代价是新加端点常常莫名 401，收益是**不会因遗忘泄漏接口**。

> [!note] 补充：凭证存储
> - 默认把**用户信息与角色信息存在文件系统**（文件形式），由 **app module** 负责加载这些默认文件。
> - 因此"改密码/加用户"在开发期就是改这些文件；生产环境应替换为数据库/LDAP 实现（注入对应的 component 即可，替换点在 `@Module` 装配处）。

> [!warning] 易错点
> 调试期最常见的误会：新写一个端点访问总是 401，以为是路由写错，**其实是没加 `@PermitAll`**。判断方法：加 `@PermitAll` 后若能通，说明路由没问题，属于认证拦截。

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> 1. RESTX 的定位？（轻量级 Java REST 框架）
> 2. 除了常规 REST 能力，RESTX 的两个差异化 feature 是什么？（admin console、command line）
> 3. 常规 REST 能力包含哪几项？（JSON、查询/路径参数、路由与过滤、统计监控）
> 4. 快速启动 Java 项目前必须先安装什么？（RESTX shell / 命令应用，`restx` 命令）
> 5. 安装核心插件的命令是什么？必须选哪个插件？安装后会发生什么？
> 6. 生成新 app 的命令是什么？它触发什么？
> 7. 默认管理员账号密码是多少？
> 8. Route 定义在哪个包下的哪个类？用什么注解声明 resource？
> 9. base 路径定义在哪个文件？
> 10. `Message` 这个返回值有什么特殊之处？（普通 Java Bean，无任何注解，自动序列化为 JSON）
> 11. `@Module` / `@Provides` / `@Named` 分别对应 Spring 的什么？
> 12. RESTX 的 DI 基于什么标准？（J2EE 标准 DI 注解，如 `@Named`）
> 13. `SignatureKey` 用来做什么？
> 14. Launcher 启动的是哪个服务器？`restx.app.package` 的作用？
> 15. 未认证访问返回什么状态码？角色不足返回什么？如何放行？
> 16. 默认用户/角色信息存在哪里？由什么加载？

## 相关笔记

- **RESTX**
- **RESTful**
- [[JSON]]
- [[依赖注入]]
- **Guice**
- **Jetty**
- **401与403**
- **权限控制**
- **命令行工具**
- [[Maven]]
- [[监控]]
