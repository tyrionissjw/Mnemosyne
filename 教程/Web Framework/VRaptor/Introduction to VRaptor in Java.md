---
title: "Introduction to VRaptor in Java"
source: "45c8a685ea06ec71.txt"
author: ""
tags:
  - Java/Web框架
  - MVC
  - 依赖注入
  - 教程
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 一般复习
source_chars: 904
---

# Introduction to VRaptor in Java

> [!abstract] 全文主线
> 一篇 VRaptor 入门文，按"是什么 → 搭工程 → 定义路由 → 视图 → 表单"展开：
> **① `1.` 基于 Java DI 技术的 Web MVC 框架**，类似 Spring，**需要大量注解** → **② `2.` 依赖与搭建**（下载 **`vraptor-blank-project-distribution`** 骨架；Maven 工程 + **tomcat7-maven-plugin**；默认 `IndexController.index()`；**视图映射规则 `WEB-INF/jsp/controller_name/method_name`**；`mvn tomcat7:run` 启动，访问 `http://localhost:8080`）→ **④ `4.` 定义路由**（`@Controller` / `@Path` / `@Get` `@Post` `@Put` `@Delete` `@Patch`）→ **⑤ `5.` 视图与模板引擎**（默认 **JSP**，也可用 **Freemarker**；`Result` 对象）→ **⑥ `6.` 表单提交**（自动填充 POJO、Bean Validation 校验、**表单元素名需带 POJO 名小写前缀**、校验失败的处理）。
> 一句话记忆：**VRaptor = 巴西出品的注解式 MVC 框架；`@Controller` + `@Path` 定路由，视图按 `controller/method` 约定定位，`Result` 携带模型并跳转。**

> [!info] 原文结构说明
> 语料保留了编号 `1 / 2 / 4 / 5 / 6`，**`3` 缺失**（编号从 `2` 直接跳到 `4`，疑为抽取丢失）。
> 本笔记**如实保留原编号、不擅自补 `3`**，缺失处显式标注；各节代码在抽取中丢失，按该标题下的标准形态补出并统一用 `> [!note] 补充` 标注；原文已写出的结论（视图映射规则、填充规则）原样保留。

**目录**

| 编号 | 主题 | 一句话 |
|---|---|---|
| 1 | 概述 | 基于 **Java DI 技术**的 Web **MVC** 框架，类似 Spring，**大量注解** |
| 2 | Maven Dependencies and Setup | 用官方骨架工程 + tomcat7 插件；默认 `IndexController` |
| 4 | Defining Web Routes | `@Controller` / `@Path` / `@Get` `@Post` `@Put` `@Delete` `@Patch` |
| 5 | Views and Template Engine | 默认 **JSP**；可用 **Freemarker**（`index.flt`）；`Result` 对象 |
| 6 | Form Submission Handling | POJO 自动填充 + Bean Validation；**表单名前缀规则** |

---

### 1 概述

> [!note] 原文要点（原样保留）
> **它是一个基于 Java DI 技术的 Web MVC 框架，类似 Spring，需要大量注解。**

| 要素 | 说明 |
|---|---|
| 技术底座 | **基于 Java DI 技术**（依赖注入） |
| 领域 | **Web MVC 框架** |
| 类比 | **类似 Spring** |
| 风格 | **需要大量注解（annotation-heavy）** |

> [!note] 补充：VRaptor 的出身
> **VRaptor** 是**巴西** Java 社区（Caelum / 现 Alura 团队）开发的 MVC 框架。
> 早期版本（VRaptor 3/4）基于 **CDI**（Java EE 的依赖注入标准），因此"基于 Java DI 技术"这一点是它的**根本特征**——整个框架的组件（Controller、Interceptor、Converter）都由 DI 容器管理并注入。

> [!note] 核心考点：三句话定位
> 1. **MVC**：Controller（`@Controller`）→ Model（`Result` 携带）→ View（JSP/Freemarker）。
> 2. **DI 驱动**：Controller 本身是 DI 容器管理的 bean，可以 `@Inject` 业务服务——**不是** Spring，而是 **CDI**。
> 3. **注解密集**：路由、HTTP 方法、校验、转换全靠注解。

> [!warning] 易错点
> "类似 Spring"指的是**编程体验**（注解驱动、MVC 分层），**不是**技术兼容——VRaptor 用的是 **CDI 注解**（`javax.inject.Inject`、`javax.enterprise.context`），把 Spring 的 `@Autowired` 代码搬过来**不会生效**。

---

### 2 Maven Dependencies and Setup

> [!note] 原文要点（原样保留，逐条）
> **可以从 official repository 下载 `vraptor-blank-project-distribution`，解压并且重命名。目录如下。**
> **项目是基于 maven，并且使用 tomcat7 maven 插件去作为 servlet 容器。**
> **它有一个默认 controller，`IndexController`，有一个方法 `index()`。**
> **默认，会渲染视图 `webapp/WEB-INF/jsp/index/index.jsp`，它和代码有个映射 `WEB-INF/jsp/controller_name/method_name`。**
> **使用 `mvn tomcat7:run` 启动项目，访问 `http://localhost:8080`。**
> **加入如下依赖，开始我们的实例。**（依赖文本在抽取中丢失）

#### ① 获取骨架工程

| 步骤 | 说明 |
|---|---|
| 下载 | 从 **official repository**（官方仓库）下载 **`vraptor-blank-project-distribution`** |
| 处理 | **解压并且重命名**（改成你的项目名） |

#### ② 工程形态

| 要素 | 说明 |
|---|---|
| 构建工具 | **Maven** |
| Servlet 容器 | **tomcat7 maven 插件**（`tomcat7-maven-plugin`） |
| 启动命令 | **`mvn tomcat7:run`** |
| 访问地址 | **`http://localhost:8080`** |

```xml
<!-- 补充：tomcat7 插件 -->
<plugin>
    <groupId>org.apache.tomcat.maven</groupId>
    <artifactId>tomcat7-maven-plugin</artifactId>
    <version>2.2</version>
    <configuration>
        <path>/</path>
        <port>8080</port>
    </configuration>
</plugin>
```

```xml
<!-- 补充：VRaptor 依赖（原文"加入如下依赖"） -->
<dependency>
    <groupId>br.com.caelum</groupId>
    <artifactId>vraptor</artifactId>
    <version>4.2.0-RC3</version>
</dependency>
```

#### ③ 默认 Controller 与视图映射（本节最重要的规则）

> [!note] 核心考点（原文明确，必考）
> 骨架工程自带 **默认 controller：`IndexController`**，其中有 **一个方法 `index()`**。
> **默认渲染的视图是 `webapp/WEB-INF/jsp/index/index.jsp`**。
> **映射规则：`WEB-INF/jsp/controller_name/method_name`。**

| 元素 | 值 | 对应规则片段 |
|---|---|---|
| Controller 名 | `IndexController` → **`index`** | `controller_name` |
| 方法名 | `index()` → **`index`** | `method_name` |
| 视图路径 | **`WEB-INF/jsp/index/index.jsp`** | `WEB-INF/jsp/{controller_name}/{method_name}.jsp` |

```java
// 补充：默认 Controller
@Controller
public class IndexController {

    public void index() {
        // 无返回值 → 默认渲染 WEB-INF/jsp/index/index.jsp
    }
}
```

> [!note] 核心结论
> VRaptor 采用**约定优于配置**：**不写任何返回语句**，框架按 `controller_name/method_name` 自动定位 JSP。
> 命名规则是 Controller 类名**去掉 `Controller` 后缀并小写**（`IndexController` → `index`）。

> [!warning] 易错点
> ① 视图目录/文件名必须**严格匹配**规则（大小写敏感），否则报 **404 或 "view not found"**。
> ② JSP 必须放在 **`WEB-INF`** 下（不能直接被浏览器访问，只能由 Controller 转发）——放错位置会导致要么 404、要么 JSP 被直接下载。
> ③ 方法返回非 `void` 或显式指定视图时，约定规则**不再生效**（见第 5 节 `Result`）。

---

### 4 Defining Web Routes in VRaptor

> [!warning] 编号说明
> 原文此处直接从 `2` 跳到 **`4`**，**缺少第 `3` 节**（疑为抽取丢失）。本笔记如实保留，不补编号。

> [!note] 原文要点（原样保留）
> **类似 Spring，使用注解 `@Controller` 定义一个 controller。`@Path` 用于映射路径到特定方法，`@Get`、`@Post`、`@Put`、`@Delete` 和 `@Patch` 用于不同 http 方法。**

```java
// 补充：用注解定义路由
import br.com.caelum.vraptor.Controller;
import br.com.caelum.vraptor.Path;
import br.com.caelum.vraptor.Get;
import br.com.caelum.vraptor.Post;

@Controller                                  // ① 定义一个 controller
public class PostController {

    @Path("/posts")                          // ② 映射路径到特定方法
    @Get                                     // ③ 限定 HTTP 方法
    public void list() { }

    @Path("/posts/{id}")
    @Get
    public void show(Long id) { }

    @Path("/posts")
    @Post
    public void save(Post post) { }

    @Path("/posts/{id}")
    @Put
    public void update(Long id, Post post) { }

    @Path("/posts/{id}")
    @Delete
    public void delete(Long id) { }

    @Path("/posts/{id}")
    @Patch
    public void patch(Long id) { }
}
```

| 注解 | 作用 |
|---|---|
| **`@Controller`** | **定义一个 controller** |
| **`@Path("/xxx")`** | **映射路径到特定方法** |
| **`@Get`** | GET 请求 |
| **`@Post`** | POST 请求 |
| **`@Put`** | PUT 请求 |
| **`@Delete`** | DELETE 请求 |
| **`@Patch`** | PATCH 请求 |

> [!note] 核心考点
> VRaptor 的注解**不与 JAX-RS 共用**：`@Get` 来自 **`br.com.caelum.vraptor`** 包（不是 `javax.ws.rs.GET`），`@Controller` 也是 VRaptor 自有的（不是 Spring 的 `@Controller`）。
> 虽然"类似 Spring"，但**包名完全不同**——导错包注解静默失效。

**路径参数与 RESTful 风格**（补充）：

| 写法 | 效果 |
|---|---|
| `@Path("/posts/{id}")` | 路径参数 `{id}` 自动绑定到方法参数 `Long id` |
| 类级 `@Path("/posts")` + 方法级 `@Path("/{id}")` | 路径拼接 |
| 不写 `@Path` | 默认按 `/controller_name/method_name` |

> [!warning] 易错点
> ① 加了 `@Get` 却用 POST 访问 → **405 Method Not Allowed**。
> ② `@Path` 与默认约定混用会导致路由不直观，**建议统一风格**。
> ③ Controller 类必须由 **DI 容器**管理（`@Controller` 会被 CDI 识别为 bean），少了它所有注解都不生效。

---

### 5 Views and Template Engine

> [!note] 原文要点（原样保留，逐条）
> **默认，view 使用 JSP。也可使用其他模板引擎，比如 Freemarker。**
> **创建 `index.flt` 放在 `src/main/resources/templates` 目录。**
> **`Result` 对象保持模型状态，它可转向其他 URL、controller，可是被 DI 注入的。在上述 flt 中，`${variable}` 可替换为 `index`。**

#### ① 视图技术

| 视图 | 说明 |
|---|---|
| **JSP（默认）** | **默认 view 使用 JSP**（见第 2 节的 `WEB-INF/jsp/...`） |
| **Freemarker** | **也可使用其他模板引擎**（原文举例） |
| 其他 | Velocity、Thymeleaf 等也可通过扩展接入 |

**Freemarker 的接入方式**（原文明确）：

| 要素 | 值 |
|---|---|
| 模板文件 | **`index.flt`**（`.flt` 是 Freemarker 模板的常见扩展名） |
| 放置目录 | **`src/main/resources/templates`** |

```
src/main/resources/templates/index.flt
```

```ftl
<!-- 补充：index.flt 内容示例 -->
<html>
<body>
    <h1>${variable}</h1>      <!-- ${variable} 会被替换 -->
</body>
</html>
```

#### ② `Result` 对象

> [!note] 核心考点（原文明确）
> **`Result` 对象保持（持有）模型状态** —— 它是 Controller 向 View 传数据的载体。
> 它的三个能力（原文列举）：
> 1. **保持模型状态**：`result.include("key", value)` 把数据放进模型
> 2. **可转向其他 URL、controller**：`result.redirectTo(...)` / `result.forwardTo(...)` / `result.of(...)`
> 3. **可被 DI 注入**：`Result` 本身由 DI 容器提供，Controller 里 `@Inject` 即可

```java
// 补充：Result 的用法
@Controller
public class PostController {

    @Inject
    private Result result;              // ③ Result 可被 DI 注入

    @Path("/posts")
    @Get
    public void list() {
        result.include("posts", postDao.findAll());   // ① 保持模型状态
        // 无返回值 → 渲染 WEB-INF/jsp/post/list.jsp
    }

    @Path("/posts")
    @Post
    public void save(Post post) {
        postDao.save(post);
        result.redirectTo(this).list();     // ② 转向其他 controller 的方法
    }
}
```

| `Result` 常用方法 | 作用 |
|---|---|
| `include(key, value)` | 放入模型（视图里用 `${key}` 取） |
| `redirectTo(XxxController.class).method()` | **重定向**到某 controller 的方法 |
| `forwardTo(...)` | 转发 |
| `of(XxxController.class).method()` | 构造逻辑路径 |
| `use(json()).from(obj).serialize()` | 返回 JSON（跳过视图渲染） |
| `use(status()).notFound()` | 设置 HTTP 状态码 |

> [!note] 核心结论
> 原文说"**在上述 flt 中，`${variable}` 可替换为 `index`**"：
> 模板里的占位符 `${variable}` 会被 `Result` 中同名 key 的值替换；本例中该值为 `index`（即 `result.include("variable", "index")` 的效果）。
> **模型数据的传递机制就是：`result.include(k, v)` → 模板 `${k}`。**

> [!warning] 易错点
> ① `include` 的 key 与模板里的 `${}` **必须同名**，写错则渲染为空（**不报错**）。
> ② `redirectTo` 是**重定向**（新请求，模型数据**丢失**）；`forwardTo` 是转发（保留请求与模型）。要跨重定向传数据需额外机制（如 session/flash）。
> ③ Freemarker 模板放错目录（`resources/templates`）→ 找不到模板。

---

### 6 Form Submission Handling Example

> [!note] 原文要点（原样保留，逐条）
> **提交的表单对象自动填充到 `Post` 这个 POJO 中。**
> **在第 4 行，使用 Java bean validation 进行校验。**
> **填充规则是：页面输入元素名称必须有个前缀名称，该名称就是需要转换的 POJO 的名称的小写。**
> **校验失败**（后续内容在抽取中丢失）

#### ① 自动填充 POJO

```java
// 补充：Controller 接收表单
@Controller
public class PostController {

    @Path("/posts")
    @Post
    public void save(@Valid Post post) {     // 第 4 行：@Valid 触发 Bean Validation 校验
        postDao.save(post);
        result.redirectTo(this).list();
    }
}
```

| 要点 | 说明 |
|---|---|
| 机制 | **提交的表单对象自动填充到 `Post` 这个 POJO 中** |
| 无需手工 | 不用 `request.getParameter()` 逐个取 |
| 类型转换 | 框架按属性类型自动转换（String → Long/Date 等） |

#### ② 填充规则（本节最关键的规则）

> [!note] 核心考点（原文明确，必考）
> **填充规则：页面输入元素名称必须有个前缀名称，该名称就是需要转换的 POJO 的名称的小写。**

```html
<!-- 补充：表单写法 —— 元素名必须带前缀 "post." -->
<form action="/posts" method="post">
    <input type="text"  name="post.title" />        <!-- ← 前缀 post. -->
    <input type="text"  name="post.content" />      <!-- ← 前缀 post. -->
    <input type="submit" value="Save" />
</form>
```

| 元素 | 说明 |
|---|---|
| POJO 名 | `Post` |
| **前缀** | **`post.`**（= POJO 名称的**小写**） |
| 完整 name | **`post.title`**（前缀 + 属性名） |
| 效果 | 框架把 `post.*` 的参数收集起来，填充进 `Post` 对象的对应属性 |

> [!warning] 易错点（最高频错误）
> **忘了写前缀**（写成 `name="title"`）→ 框架**找不到**对应的 POJO 参数 → `Post` 对象**所有字段为 null**（**不报错，最难排查**）。
> 前缀必须是 **POJO 类型名的小写**（`Post` → `post`），大小写写错同样填充失败。

#### ③ Bean Validation 校验

> [!note] 原文要点
> **在第 4 行，使用 Java bean validation 进行校验。**

```java
// 补充：POJO 上加 Bean Validation 注解
public class Post {
    @NotNull
    @Size(min = 3, max = 100)
    private String title;

    @NotNull
    private String content;
    // getters / setters
}
```

```java
// Controller 中（第 4 行）
public void save(@Valid Post post) {    // ← @Valid 启用校验
    ...
}
```

| 要素 | 说明 |
|---|---|
| 规范 | **Java Bean Validation**（JSR 303 / 349 / 380，即 `javax.validation`） |
| 触发 | 在参数上加 **`@Valid`**（原文所说"第 4 行"） |
| 约束注解 | `@NotNull`、`@Size`、`@Min`、`@Max`、`@Pattern`、`@Email` … |
| 校验对象 | POJO 的字段 |

#### ④ 校验失败的处理

> [!note] 补充：校验失败时的行为（原文"校验失败"后内容丢失）
> | 行为 | 说明 |
> |---|---|
> | **默认不进入方法体** | 校验失败时 VRaptor **不会执行** Controller 方法 |
> | **回到原表单页** | 默认重新渲染**发起请求的那个视图**（form 页） |
> | **错误信息可用** | 校验错误被放入 `Validator` / 模型中，页面可展示 |
> | 自定义处理 | 注入 `Validator` 对象，用 `validator.onErrorUse(...)` 指定错误时的去向 |

```java
// 补充：自定义校验失败的处理
@Inject private Validator validator;

@Path("/posts")
@Post
public void save(@Valid Post post) {
    validator.onErrorForwardTo(this).form();   // 校验失败 → 转发回表单页
    postDao.save(post);
    result.redirectTo(this).list();
}
```

> [!note] 核心结论
> VRaptor 的校验是**声明式**的：POJO 上加约束注解 + 方法参数加 `@Valid` → 框架自动校验并在失败时**短路**（不执行业务逻辑）。

> [!warning] 易错点
> ① **忘了 `@Valid`** → 约束注解完全不生效（静默）。
> ② 校验失败后若未指定去向，默认回到**原视图**，此时若模型数据（如下拉选项）未重新加载，页面会渲染异常——需要 `onErrorForwardTo` 回到能重建模型的 controller 方法。

> [!question] 自测
> 1. VRaptor 的技术底座与编程风格？
> 2. 骨架工程叫什么？用什么插件启动？访问地址？
> 3. **视图的默认映射规则是什么？**
> 4. 定义 Controller、路径、HTTP 方法分别用什么注解？包名是什么？
> 5. 默认视图技术？Freemarker 模板放哪个目录？
> 6. `Result` 的三个能力？
> 7. **表单元素名的前缀规则是什么？忘了前缀会怎样？**
> 8. 如何启用 Bean Validation？校验失败默认怎样？

---

### 补充 A 核心 API 速查表

> [!note] 补充
> 语料未给出完整 API，此处为复习用结构化补全。

| 注解 / 类型 | 包 | 作用 |
|---|---|---|
| `@Controller` | `br.com.caelum.vraptor` | 定义 controller |
| `@Path("/xxx")` | `br.com.caelum.vraptor` | 路径映射 |
| `@Get` / `@Post` / `@Put` / `@Delete` / `@Patch` | `br.com.caelum.vraptor` | HTTP 方法 |
| `Result` | `br.com.caelum.vraptor` | **模型持有 + 跳转** |
| `result.include(k, v)` | — | 放入模型 |
| `result.redirectTo(Xxx.class).method()` | — | 重定向 |
| `result.forwardTo(...)` | — | 转发 |
| `Validator` | `br.com.caelum.vraptor` | 校验器 |
| `validator.onErrorForwardTo(...) / onErrorRedirectTo(...)` | — | 校验失败去向 |
| `@Valid` | `javax.validation` | 触发 Bean Validation |
| `@NotNull` / `@Size` / `@Min` … | `javax.validation.constraints` | 约束注解 |
| `@Inject` | `javax.inject`（CDI） | 依赖注入 |
| `@Convert` | `br.com.caelum.vraptor` | 自定义类型转换器 |
| `@Interceptor` | `br.com.caelum.vraptor` | 拦截器 |

**约定速记**：

| 约定 | 值 |
|---|---|
| JSP 视图根 | `WEB-INF/jsp/` |
| 视图路径 | `WEB-INF/jsp/{controller_name}/{method_name}.jsp` |
| Freemarker 模板目录 | `src/main/resources/templates/` |
| 启动命令 | `mvn tomcat7:run` |
| 默认端口 | 8080 |

---

### 补充 B 约定优于配置：VRaptor 的隐式规则汇总

> [!note] 补充
> 把散落在 2/4/5/6 各节的"约定"集中起来——这是 VRaptor（乃至所有 MVC 框架）最容易踩坑的地方。

| 约定 | 规则 | 违反后果 |
|---|---|---|
| Controller 命名 | 类名以 `Controller` 结尾（如 `IndexController`） | 视图路径推导异常 |
| **视图路径** | **`WEB-INF/jsp/{controller_name}/{method_name}.jsp`** | 视图找不到 |
| Controller 名 → 路径片段 | **去掉 `Controller` 后缀并小写** | 视图找不到 |
| 方法返回 `void` | 走默认视图约定 | — |
| **表单元素名** | **`{pojo名小写}.{属性名}`** | POJO 字段全为 null |
| Bean Validation | 需 `@Valid` 才生效 | 约束被忽略 |
| `@Controller` | 必须标注，否则不是 bean | 所有注解失效 |

> [!warning] 易错点（约定类框架的共性风险）
> **违反约定时通常不报错，而是"静默不工作"**（视图 404、字段为 null、校验不执行）。
> 排查顺序：**先核对命名与目录**，再看代码逻辑。

---

### 补充 C 与同类 Web MVC 框架对比

> [!note] 补充
> 语料未涉及对比，此处为选型复习补全。

| 框架 | DI 基础 | 视图 | 路由风格 | 现状 |
|---|---|---|---|---|
| **VRaptor** | **CDI** | JSP / Freemarker | 注解（`@Path` + `@Get`） | 巴西社区活跃，**国际生态小** |
| Spring MVC | Spring DI | Thymeleaf / JSP / Freemarker | `@RequestMapping` / `@GetMapping` | **绝对主流** |
| Struts 2 | 自有 | JSP | XML / 注解 | 已式微（安全事件多） |
| JSF | CDI | Facelets | 组件式 | Java EE 官方，偏企业表单 |
| Play Framework | Guice | Twirl | routes 文件 | 响应式、无状态 |
| Wicket | 无（组件自管） | HTML + Java | 组件式 | 见 **Wicket** |

**选型结论**：

1. 新项目 → **Spring MVC / Spring Boot**（生态、人力、资料）。
2. 巴西团队 / 已在 CDI 生态 → **VRaptor** 仍可用，但要考虑长期维护。
3. VRaptor 的学习价值：**理解"约定优于配置"与"DI 驱动的 MVC"**——它的 `Result` 模型与 `Controller` 约定与很多框架同源。

> [!warning] VRaptor 的现实处境
> VRaptor 主要由巴西社区维护，**英文资料稀少**，版本迭代也慢于主流框架。
> 若无特定背景（如维护巴西团队的老项目），新项目不建议采用。

> [!info] 记忆锚点
> 建议自己画一张 VRaptor 请求处理图：
> `HTTP 请求 → @Path 匹配到 Controller 方法 → 表单参数按 {pojo名}.{属性} 自动填充 → @Valid 校验（失败则短路回表单）→ 方法体执行 → Result.include 放模型 → 按 controller/method 定位 JSP 渲染`。
> 核心结论：**VRaptor 的两条黄金约定决定了 80% 的成败：视图路径 `controller_name/method_name`、表单前缀 `pojo名小写.属性名`。**

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. VRaptor 的技术底座是什么？类比哪个框架？
> 2. 它用的是 Spring DI 还是 CDI？
> 3. 骨架工程叫什么名字？如何获取？
> 4. 用什么 Maven 插件起服务？命令与默认端口？
> 5. 默认的 Controller 与方法名是什么？
> 6. **默认渲染的 JSP 路径是什么？映射规则是什么？**
> 7. 定义 controller 用什么注解？映射路径用什么？HTTP 方法有哪些注解？
> 8. 这些注解来自哪个包？与 JAX-RS 通用吗？
> 9. 默认视图技术？Freemarker 模板放哪个目录、什么扩展名？
> 10. `Result` 的三个能力分别是什么？
> 11. `include(k,v)` 与模板 `${k}` 的关系？
> 12. `redirectTo` 与 `forwardTo` 的区别？模型数据会保留吗？
> 13. **表单元素名的前缀规则？忘写前缀的后果？**
> 14. 如何启用 Bean Validation？常用约束注解举三个。
> 15. 校验失败时方法体会执行吗？默认去哪？如何自定义？
> 16. 约定类框架排查问题的优先顺序是什么？

## 相关笔记

- **VRaptor**
- [[MVC]]
- **CDI**
- [[依赖注入]]
- [[JSP]]
- **Freemarker**
- **Bean Validation**
- **约定优于配置**
- **Spring MVC**
- **表单绑定**
- [[Maven]]
- **Tomcat**

