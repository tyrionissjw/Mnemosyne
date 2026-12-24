---
title: "A Guide to RESTEasy"
source: "56c98b07616022dc.txt"
author: ""
tags:
  - Java/REST框架
  - JAX-RS
  - JBoss
  - 教程
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 863
---

# A Guide to RESTEasy

> [!abstract] 全文主线
> 一篇 RESTEasy 上手文，按"是什么 → 两种部署场景 → 服务端代码"展开：
> **① `1.` 它是 JAX-RS 规范的实现，由 JBoss 提供** → **② `2.` Project Setup**（`2.1` **Standalone**：靠 `resteasy-servlet-initializer` 与 Servlet 3.0 容器集成，需 `jboss-deployment-structure.xml`；`2.2` **JBoss AS**：**无需**该文件）→ **③ `3.` Server Side Code**（`3.1` Servlet 3 `web.xml` 与 `resteasy.servlet.mapping.prefix`；`3.2` Application 类；`3.3` 服务实现类）。
> 一句话记忆：**RESTEasy = JBoss 的 JAX-RS 实现；独立容器靠 `ServletContainerInitializer` 免配 servlet，JBoss AS 上则零部署描述。**

> [!info] 原文结构说明
> 语料保留了编号 `1 / 2 / 2.1 / 2.2 / 3 / 3.1 / 3.2 / 3.3` 与要点文字，**示例代码与 XML 在抽取中丢失**。
> 本笔记**逐节展开、不合并编号**；代码按该标题下的标准形态补出并统一用 `> [!note] 补充` 标注；原文已写出的类名、配置名、机制说明原样保留。

**目录**

| 编号 | 主题 | 一句话 |
|---|---|---|
| 1 | 概述 | **JAX-RS 规范的实现**，由 **JBoss** 提供 |
| 2 | Project Setup | 两种场景：Standalone / JBoss AS |
| 2.1 | Standalone Setup | 靠 **`resteasy-servlet-initializer`** + `ServletContainerInitializer` 集成；需 `jboss-deployment-structure.xml` |
| 2.2 | JBoss AS Setup | **无需** `jboss-deployment-structure.xml` |
| 3 | Server Side Code | 服务端代码三件套 |
| 3.1 | Servlet Version 3 `web.xml` | `resteasy.servlet.mapping.prefix`；**无需定义 servlet** |
| 3.2 | The Application Class | 实现 `javax.ws.rs.core.Application` |
| 3.3 | A Services Implementation Class | 具体资源类 |

---

### 1 概述

> [!note] 原文要点（原样保留）
> **它是 JAX-RS 规范的实现，JBoss 提供。**

| 要素 | 说明 |
|---|---|
| 本质 | **JAX-RS 规范的实现** |
| 提供方 | **JBoss**（现 **Red Hat**） |
| 现名 | RESTEasy 是 **JBoss EAP / WildFly** 内置的 JAX-RS 实现 |

**JAX-RS 实现的"三大家族"**（补充，用于定位）：

| 实现 | 提供方 | 常见于 |
|---|---|---|
| **RESTEasy** | **JBoss / Red Hat** | WildFly、JBoss EAP、Quarkus（底层） |
| Jersey | Oracle / Eclipse | GlassFish、多数独立场景、Spring Boot 可切换 |
| CXF | Apache | Apache 生态、Meecrowave、Talend |

> [!note] 核心考点
> **JAX-RS 是规范（接口与注解），RESTEasy 是实现（跑起来的那套代码）。**
> 因为用标准注解（`@Path`、`@GET`…），理论上代码可在 Jersey / CXF / RESTEasy 之间迁移——**只在部署配置上有差别**（本文第 2、3 节讲的全是部署配置）。

> [!warning] 易错点
> 别把 RESTEasy 与 **RESTful** 混淆：前者是**具体框架名**，后者是架构风格形容词。
> 也别把它与 Spring 的 `@RestController` 混用——那是 Spring MVC，不走 JAX-RS。

---

### 2 Project Setup

> [!note] 原文要点（原样保留）
> **两种可能场景。**
> **Standalone：用于在每个应用服务器上工作。**
> **JBoss AS Setup：部署在 JBoss AS 上。**

| 场景 | 含义 |
|---|---|
| **Standalone** | **用于在每个（任意）应用服务器上工作** —— 打成 war 部署到任意 Servlet 3.0 容器 |
| **JBoss AS** | **部署在 JBoss AS 上** —— 利用容器内置 RESTEasy |

**两种场景的本质差别**（为什么 JBoss AS 更简单）：

| 维度 | Standalone | JBoss AS |
|---|---|---|
| RESTEasy 从哪来 | **打进应用**（war 里带 jar） | **容器自带**（不需打包） |
| 需要排除容器自带模块吗 | 不需要 | **需要**用 `jboss-deployment-structure.xml` **排除**冲突模块 |
| 部署描述文件 | `web.xml` | `web.xml`（**无需** `jboss-deployment-structure.xml`） |

#### 2.1 Standalone Setup

> [!note] 原文要点（原样保留）
> **使用 JBoss WildFly 10 部署，多亏 `resteasy-servlet-initializer` 依赖，RESTEasy 通过 `ServletContainerInitializer` 集成接口提供与独立 Servlet 3.0 容器的集成。**
> **`jboss-deployment-structure.xml` —— jboss 的部署文件。**

```xml
<!-- 补充：Standalone 场景所需依赖 -->
<dependency>
    <groupId>org.jboss.resteasy</groupId>
    <artifactId>resteasy-servlet-initializer</artifactId>
    <version>3.15.6.Final</version>
</dependency>
<dependency>
    <groupId>org.jboss.resteasy</groupId>
    <artifactId>resteasy-jaxrs</artifactId>
    <version>3.15.6.Final</version>
</dependency>
<dependency>
    <groupId>org.jboss.resteasy</groupId>
    <artifactId>resteasy-jackson2-provider</artifactId>   <!-- JSON 支持 -->
    <version>3.15.6.Final</version>
</dependency>
```

**关键机制（原文明确说明）**：

| 要素 | 说明 |
|---|---|
| 依赖名 | **`resteasy-servlet-initializer`** |
| 集成接口 | **`ServletContainerInitializer`**（Servlet 3.0 规范引入） |
| 作用 | **提供与独立 Servlet 3.0 容器的集成** |
| 具体类 | **`org.jboss.resteasy.plugins.servlet.ResteasyServletInitializer`**（见 3.1） |

```xml
<!-- 补充：jboss-deployment-structure.xml（jboss 的部署文件） -->
<jboss-deployment-structure>
    <deployment>
        <!-- 在 JBoss 容器中排除容器自带的 JAX-RS 模块，避免与应用打包的版本冲突 -->
        <exclude-subsystems>
            <subsystem name="jaxrs"/>
        </exclude-subsystems>
        <exclusions>
            <module name="org.jboss.resteasy.resteasy-jaxrs"/>
        </exclusions>
    </deployment>
</jboss-deployment-structure>
```

> [!note] 核心考点：`ServletContainerInitializer` 是什么
> **Servlet 3.0** 引入的**无 web.xml 初始化机制**：容器启动时扫描 classpath 下 `META-INF/services/javax.servlet.ServletContainerInitializer`，回调其 `onStartup()`，**用代码注册 servlet / filter / listener**。
> RESTEasy 正是靠它**免去了在 `web.xml` 里定义 servlet**（见 3.1）。
> 这也是 Spring 的 `SpringServletContainerInitializer`、Jersey 等框架的共同做法。

> [!warning] 易错点
> ① **缺少 `resteasy-servlet-initializer` 依赖** → 没有任何 servlet 被注册 → 所有 REST 请求 **404**（且启动无报错）。
> ② `jboss-deployment-structure.xml` 必须放在 **`WEB-INF/`**（或 ear 的 `META-INF/`）下，放错位置不生效。

#### 2.2 JBoss AS Setup

> [!note] 原文要点（原样保留）
> **无需 `jboss-deployment-structure.xml`。**

| 对比 | Standalone（2.1） | **JBoss AS（2.2）** |
|---|---|---|
| `jboss-deployment-structure.xml` | **需要** | **无需**（原文明确） |
| RESTEasy 来源 | 应用自带 jar | **容器提供** |

```xml
<!-- 补充：JBoss AS 场景下依赖 scope 设为 provided（容器已提供） -->
<dependency>
    <groupId>org.jboss.resteasy</groupId>
    <artifactId>resteasy-jaxrs</artifactId>
    <version>3.15.6.Final</version>
    <scope>provided</scope>
</dependency>
<dependency>
    <groupId>javax.ws.rs</groupId>
    <artifactId>javax.ws.rs-api</artifactId>
    <scope>provided</scope>
</dependency>
```

> [!note] 核心考点
> 在 JBoss AS / WildFly 上，JAX-RS 子系统**已经把 RESTEasy 装好了**，应用**只需 `provided` 引用 API**，不打进 war，也就**不需要**用部署描述文件去排除冲突模块。
> 这就是原文"无需 `jboss-deployment-structure.xml`"的原因。

> [!warning] 易错点
> 在 JBoss AS 上**把 RESTEasy jar 打进 war** 且没排除 → 与容器模块冲突，典型症状是 `ClassCastException` 或 `LinkageError`。
> 正确做法：`scope=provided`，让容器提供实现。

---

### 3 Server Side Code

> [!tip] 本节定位
> 服务端三件套：**`web.xml`（3.1）→ Application 类（3.2）→ 资源实现类（3.3）**。

#### 3.1 Servlet Version 3 web.xml

> [!note] 原文要点（原样保留，逐条）
> **`resteasy.servlet.mapping.prefix` 是需要的，当你想在 API 路径中使用相对路径。**
> **没有定义 servlet 在 `web.xml` 中，是因为 `resteasy-servlet-initializer` 作为依赖加入到 pom.xml 中了，该依赖中有 `org.jboss.resteasy.plugins.servlet.ResteasyServletInitializer` 类继承了 `javax.servlet.ServletContainerInitializer`，它可用于代码初始化 servlet。因此无需在 `web.xml` 中再定义 servlet。**

```xml
<!-- 补充：Servlet 3.0 的 web.xml（注意：没有 servlet 定义） -->
<web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee"
         version="3.0">

    <display-name>RESTEasy Demo</display-name>

    <context-param>
        <param-name>resteasy.servlet.mapping.prefix</param-name>
        <param-value>/api</param-value>
    </context-param>

    <!-- 注意：此处没有 <servlet> 与 <servlet-mapping> 定义 -->
</web-app>
```

**两个要点的拆解**：

| 要点 | 说明 |
|---|---|
| **`resteasy.servlet.mapping.prefix`** | **当你想在 API 路径中使用相对路径时需要**它。设为 `/api` 后，资源路径可写成相对形式，实际访问路径为 `/api/xxx` |
| **为什么 `web.xml` 里没有 servlet** | 因为 **`resteasy-servlet-initializer`** 依赖中提供了 **`org.jboss.resteasy.plugins.servlet.ResteasyServletInitializer`**，它**继承（实现）`javax.servlet.ServletContainerInitializer`**，**可用于代码初始化 servlet** → **无需在 `web.xml` 中再定义 servlet** |

**机制链**（原文因果链，务必理清）：

```
pom.xml 引入 resteasy-servlet-initializer
   ↓
jar 内含 META-INF/services/javax.servlet.ServletContainerInitializer
   ↓ 指向
org.jboss.resteasy.plugins.servlet.ResteasyServletInitializer
   ↓ 实现
javax.servlet.ServletContainerInitializer（Servlet 3.0）
   ↓ 容器启动时回调 onStartup()
用代码注册 RESTEasy 的 servlet
   ↓
web.xml 中无需 <servlet> 定义
```

> [!note] 核心考点
> 这是 **Servlet 3.0 的"零配置"能力**：用 **`ServletContainerInitializer` + 代码注册** 替代 `web.xml` 的 `servlet` 声明。
> 与 2.1 的 `ServletContainerInitializer` 是**同一个机制**——2.1 讲"能集成"，3.1 讲"因此 `web.xml` 不用写 servlet"。

> [!warning] 易错点
> ① 用了 `resteasy.servlet.mapping.prefix` 却**同时在 `web.xml` 里又定义了 servlet** → 映射重复/冲突。
> ② 忘了配 prefix 又在资源里写**相对路径** → 访问路径与预期不符（资源 `@Path("/users")` 实际在 `/users` 而非 `/api/users`）。
> ③ Servlet 3.0 之前的容器（如 Tomcat 6）**不支持** `ServletContainerInitializer`，必须手写 `web.xml` 的 servlet 定义。

#### 3.2 The Application Class

> [!note] 原文要点（原样保留）
> **`javax.ws.rs.core.Application` 是 JAX-RS 的标准，需要实现用于提供部署信息，它列出 JAX-RS 的根路径在注解中，并且列出所有 provider 在 `getSingletons()` 中。**

```java
// 补充：Application 类
import javax.ws.rs.ApplicationPath;
import javax.ws.rs.core.Application;
import java.util.HashSet;
import java.util.Set;

@ApplicationPath("/api")                 // ① JAX-RS 的根路径（写在注解中）
public class RestApplication extends Application {   // ② 实现 javax.ws.rs.core.Application

    @Override
    public Set<Object> getSingletons() {  // ③ 列出所有 provider
        Set<Object> singletons = new HashSet<>();
        singletons.add(new MyJsonProvider());
        singletons.add(new MyExceptionMapper());
        singletons.add(new MyFilter());
        return singletons;
    }

    // 也可覆写 getClasses() 列出所有资源类
    @Override
    public Set<Class<?>> getClasses() {
        Set<Class<?>> classes = new HashSet<>();
        classes.add(UserResource.class);
        return classes;
    }
}
```

| 要素 | 原文表述 | 说明 |
|---|---|---|
| 基类 | **`javax.ws.rs.core.Application`** | **JAX-RS 的标准**，**需要实现用于提供部署信息** |
| 根路径 | **列出 JAX-RS 的根路径在注解中** | 用 **`@ApplicationPath("/api")`** 注解 |
| provider | **列出所有 provider 在 `getSingletons()` 中** | 覆写 **`getSingletons()`** 返回 provider 实例集合 |
| 资源类 | — | 也可用 `getClasses()` 列出（补充） |

> [!note] 核心考点：`getClasses()` vs `getSingletons()`
> | 方法 | 返回 | 用途 | 生命周期 |
> |---|---|---|---|
> | **`getClasses()`** | `Set<Class<?>>` | 列出**资源类**与 provider **类** | 由 JAX-RS 运行时按 scope 创建（通常每请求一个新实例） |
> | **`getSingletons()`** | `Set<Object>` | 列出 **provider 实例** | **单例**，整个应用一份 |
>
> 原文强调的是 **`getSingletons()`（列出所有 provider）**——注意它返回的是**实例**不是类。

> [!warning] 易错点
> ① **两个方法都不覆写**且未启用自动扫描 → 部署后**没有任何资源**，全部 404。
> ② `@ApplicationPath` 与 `web.xml` 的 `resteasy.servlet.mapping.prefix` **可能冲突**：Servlet 3.0 环境下有 `Application` 类时通常**由 `@ApplicationPath` 决定**，二者不要设成不同值。
> ③ provider 放进 `getSingletons()` 意味着**你自己 new 的单例**——它们不会被注入（除非手工注入）。

#### 3.3 A Services Implementation Class

> [!info] 说明
> 原文仅有 `3.3. A Services Implementation Class` 标题（代码在抽取中丢失）。以下为复习用补全。

```java
// 补充：服务实现类（JAX-RS 资源类）
import javax.ws.rs.*;
import javax.ws.rs.core.MediaType;
import javax.ws.rs.core.Response;

@Path("/users")                                     // 资源路径（相对于 @ApplicationPath）
public class UserResource {

    @GET
    @Path("/{id}")
    @Produces(MediaType.APPLICATION_JSON)
    public Response getUser(@PathParam("id") long id) {
        User user = userService.findById(id);
        return user == null
                ? Response.status(Response.Status.NOT_FOUND).build()
                : Response.ok(user).build();
    }

    @POST
    @Consumes(MediaType.APPLICATION_JSON)
    @Produces(MediaType.APPLICATION_JSON)
    public Response createUser(User user) {
        User saved = userService.save(user);
        return Response.status(Response.Status.CREATED).entity(saved).build();
    }

    @PUT    @Path("/{id}") public Response update(...)  { ... }
    @DELETE @Path("/{id}") public Response delete(...)  { ... }
}
```

| 组成 | 说明 |
|---|---|
| `@Path("/users")` | 类级路径，与 `@ApplicationPath("/api")` 组合成 `/api/users` |
| `@GET` / `@POST` / `@PUT` / `@DELETE` | HTTP 方法 |
| `@Produces` / `@Consumes` | 响应/请求内容类型 |
| `@PathParam` / `@QueryParam` | 参数绑定 |
| `Response.ok(...)` / `Response.status(...)` | 带状态码的响应 |

> [!note] 核心考点：路径拼接
> 最终 URL = **`@ApplicationPath`（或 `resteasy.servlet.mapping.prefix`）** + **类上 `@Path`** + **方法上 `@Path`**。
> 例：`/api` + `/users` + `/{id}` → `/api/users/123`。

> [!warning] 易错点
> ① 资源类**没有 public 无参构造**时会实例化失败。
> ② 忘了在 `getClasses()` 里注册且未开扫描 → 404（与 3.2 联动）。
> ③ 未引 **JSON provider**（`resteasy-jackson2-provider`）→ `@Produces(APPLICATION_JSON)` 报 **500：找不到 MessageBodyWriter**。

> [!question] 自测
> 1. RESTEasy 是什么？由谁提供？
> 2. 两种部署场景的区别？
> 3. Standalone 场景靠什么依赖实现集成？接口叫什么？
> 4. `jboss-deployment-structure.xml` 在什么场景下需要？
> 5. 为什么 `web.xml` 里不用定义 servlet？
> 6. `resteasy.servlet.mapping.prefix` 的作用？
> 7. Application 类继承谁？根路径写在哪？
> 8. `getSingletons()` 与 `getClasses()` 的区别？
> 9. 最终 URL 由哪几段拼成？
> 10. 缺 JSON provider 会报什么错？

---

### 补充 A 核心 API 与配置速查表

> [!note] 补充
> 语料未给出完整清单，此处为复习用结构化补全。

**A.1 Maven artifact**

| artifactId | 用途 |
|---|---|
| `resteasy-jaxrs` | RESTEasy 核心 |
| **`resteasy-servlet-initializer`** | **Servlet 3.0 容器集成（本文 2.1 / 3.1 的关键）** |
| `resteasy-jackson2-provider` | **JSON 支持**（Jackson） |
| `resteasy-jaxb-provider` | XML 支持（JAXB） |
| `resteasy-client` | 客户端 API（`ResteasyClientBuilder`） |
| `resteasy-spring` | 与 Spring 集成 |
| `resteasy-validator-provider` | Bean Validation 支持 |

**A.2 关键配置**

| 配置项 | 位置 | 作用 |
|---|---|---|
| **`resteasy.servlet.mapping.prefix`** | `web.xml` 的 `<context-param>` | **API 路径使用相对路径时必需** |
| `jboss-deployment-structure.xml` | `WEB-INF/` | **JBoss 部署描述**（排除容器模块） |
| `@ApplicationPath("/api")` | Application 类注解 | JAX-RS 根路径 |

**A.3 关键类**

| 类 | 作用 |
|---|---|
| `javax.ws.rs.core.Application` | 部署信息基类 |
| `@ApplicationPath` | 根路径注解 |
| `javax.servlet.ServletContainerInitializer` | Servlet 3.0 无配置初始化接口 |
| `org.jboss.resteasy.plugins.servlet.ResteasyServletInitializer` | RESTEasy 的 SCI 实现（**免配 servlet** 的关键） |
| `ResteasyClientBuilder` / `ResteasyWebTarget` | 客户端 |

---

### 补充 B 部署机制全景

> [!note] 补充
> 把 2.x 与 3.1 串起来理解。

```mermaid
flowchart TD
    A["容器启动"] --> B{"classpath 有<br/>ServletContainerInitializer ?"}
    B -->|是| C["回调 ResteasyServletInitializer.onStartup()"]
    C --> D["代码注册 RESTEasy servlet"]
    D --> E["读取 @ApplicationPath 或<br/>resteasy.servlet.mapping.prefix"]
    E --> F["扫描/注册 Application 的<br/>getClasses() 与 getSingletons()"]
    F --> G["资源可访问"]
    B -->|否| H["必须在 web.xml 手工定义 servlet"]
```

> [!note] 核心结论
> **RESTEasy 的"免配置"完全依赖 `ServletContainerInitializer` 这条 Servlet 3.0 机制**；
> 一旦缺少 `resteasy-servlet-initializer` 或容器低于 Servlet 3.0，就必须回到 `web.xml` 手写 servlet。

---

### 补充 C 与同类 JAX-RS 实现对比

> [!note] 补充
> 语料未涉及对比，此处为选型复习补全。

| 维度 | **RESTEasy** | Jersey | CXF |
|---|---|---|---|
| 提供方 | **JBoss / Red Hat** | Eclipse（原 Oracle） | Apache |
| 内置于 | **WildFly、JBoss EAP、Quarkus** | GlassFish、Payara | Tomcat + 自行集成、Meecrowave |
| Servlet 3.0 集成 | `resteasy-servlet-initializer` | `jersey-container-servlet` | `cxf-rt-transports-http` |
| Application 类 | 同（JAX-RS 标准） | 同 | 同 |
| 特色 | 与 JBoss 生态无缝、Quarkus 底层 | 参考实现、文档最全 | 同时支持 JAX-RS 与 JAX-WS（SOAP） |
| Spring Boot 支持 | 需切换（默认 Jersey 也不默认） | `spring-boot-starter-jersey` | `cxf-spring-boot-starter-jaxrs` |

**选型结论**：

1. 跑在 **WildFly / JBoss EAP / Quarkus** → **直接用 RESTEasy**（容器自带，零配置）。
2. 独立部署、要文档与社区 → **Jersey**。
3. 需要同时暴露 **SOAP（JAX-WS）与 REST** → **CXF**。
4. Spring Boot 默认不带 JAX-RS（用 Spring MVC），若坚持 JAX-RS 需显式引 starter。

> [!warning] 易错点
> Spring Boot 的 `spring-boot-starter-web` **默认用 Spring MVC，不是 JAX-RS**。
> 想用 JAX-RS 注解（`javax.ws.rs.*`）必须显式引入 Jersey 或 RESTEasy 的 starter，否则 `@Path` 注解**完全不生效**。

> [!info] 记忆锚点
> 建议自己画一张"RESTEasy 部署决策图"：
> `部署到 JBoss AS ? → 是：provided 依赖，无需 jboss-deployment-structure.xml → 否：打进 war + resteasy-servlet-initializer + jboss-deployment-structure.xml（若在 JBoss 上）。
> 核心结论：**JAX-RS 的代码是标准的，差异全在部署配置——`ServletContainerInitializer` 免 servlet，`@ApplicationPath` 定根路径，`jboss-deployment-structure.xml` 解决模块冲突。**

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. RESTEasy 是什么？由谁提供？内置在哪些产品中？
> 2. JAX-RS 与 RESTEasy 的关系？
> 3. 两种部署场景分别是什么？
> 4. Standalone 场景需要哪个关键依赖？它提供了什么集成能力？
> 5. `ServletContainerInitializer` 属于哪个 Servlet 版本？
> 6. `jboss-deployment-structure.xml` 在哪个场景需要？作用是什么？
> 7. 为什么 JBoss AS 场景不需要它？依赖 scope 该怎么设？
> 8. `resteasy.servlet.mapping.prefix` 什么时候需要？
> 9. 为什么 `web.xml` 里没有 servlet 定义？完整因果链是什么？
> 10. RESTEasy 的 SCI 实现类全名是什么？
> 11. Application 类继承谁？属于哪个包？
> 12. 根路径用什么注解声明？
> 13. `getSingletons()` 返回什么？与 `getClasses()` 的区别？
> 14. 最终访问 URL 由哪三段拼接？
> 15. 两个方法都不覆写会怎样？
> 16. 缺 JSON provider 会报什么错误？
> 17. Spring Boot 默认走 JAX-RS 还是 Spring MVC？

## 相关笔记

- **RESTEasy**
- **JAX-RS**
- [[REST]]
- **JBoss**
- **WildFly**
- [[Servlet]]
- **ServletContainerInitializer**
- **Jersey**
- [[Apache CXF]]
- **Quarkus**
- **web.xml**
- **MessageBodyWriter**

