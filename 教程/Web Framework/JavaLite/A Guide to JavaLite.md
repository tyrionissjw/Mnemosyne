---
title: "A Guide to JavaLite"
source: "720662f8a6683d99.txt"
author: ""
tags:
  - Java/Web框架
  - Java/ORM
  - ActiveWeb
  - ActiveJDBC
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 一般复习
source_chars: 2782
---

# A Guide to JavaLite

> [!abstract] 全篇主线
> 本文件覆盖 **JavaLite** 的两篇文档：
>
> | 成员文档 | 内容 |
> |---|---|
> | **A Guide to JavaLite – Building a RESTful CRUD application** | 用 **ActiveWeb + ActiveJDBC** 从零搭一个 RESTful CRUD 应用：setup → ORM → Controller → 配置 → CRUD → 视图 → 运行 |
> | **Introduction to ActiveWeb** | ActiveWeb 自身的**约定（规约大于配置）**：包结构、URL 映射与解析、请求参数、视图映射、Guice 依赖注入、JSpec 测试 |
>
> 一句话定位：**JavaLite 是一个框架的集合，用于简化常见（common）任务的开发**。它是 **Ruby on Rails** 风格的 Java 方案：**约定优于配置**。

> [!warning] 语料说明
> 两篇均为纯文本大纲，**所有代码块（Maven 坐标、插件配置、Java 类、`.ftl` 模板）在抽取中丢失**。
> 凡为便于复习补出的坐标 / 代码 / API，统一置于 `> [!note] 补充` 块中，不与原文混淆。

> [!warning] 原文编号异常（原样保留）
> - 第一篇：编号 `1-8` 完整。
> - 第二篇：**缺第 1 节**（从 `2. Basic Concepts and Principles` 开始）；**缺 `6.2`**（6.1 之后直接到 `6.3. Views with Data`）。
> - 第二篇 4. 节出现 "contorller"（拼写笔误），保留原文。

> [!tip] 复习建议
> 两篇要合起来看：第一篇告诉你**怎么搭起来**，第二篇告诉你**为什么目录/命名必须那样**（ActiveWeb 的约定）。
> 最值得背的两条：**① `ArticleController` → `/article`，view 目录与 controller 同名（小写）；② ActiveJDBC 需要 instrumentation 插件才能生成 getter/setter 与 `findOne()` 等 DAO 方法**。

## 目录概览

### 第一篇：Building a RESTful CRUD application

| 编号 | 小节 |
|---|---|
| 1 | 概述 |
| 2 | Setup（依赖、MySQL 驱动、JavaLite 插件） |
| 3.1 | Mapping and Instrumentation |
| 3.2 | Testing |
| 4 | Controllers（`@RESTful`） |
| 5 | Configuration（包结构、3 个配置类、`web.xml`） |
| 6 | Implementing CRUD Logic |
| 7 | Views（FreeMarker） |
| 8 | Running the Application（Jetty） |

### 第二篇：Introduction to ActiveWeb

| 编号 | 小节 |
|---|---|
| 2（缺 1） | Basic Concepts and Principles |
| 3 | Maven Setup |
| 4 | Application Structure |
| 5.1 | Controller URL Mapping |
| 5.2 | Controller URL Resolution |
| 5.3 | Retrieving Request Parameters |
| 6.1 | Controller View Mapping |
| 6.3（缺 6.2） | Views with Data |
| 7 | Managing Dependencies（Guice） |
| 8 | Testing（JSpec） |

---

## 第一篇 A Guide to JavaLite – Building a RESTful CRUD application

### 1. 概述

- **JavaLite 是一个框架的集合，用于简化 common（常见）任务的开发**。

> [!note] 核心结论
> JavaLite 不是一个单体框架，而是若干**小而专**的模块集合。本篇用到其中两个：
> | 模块 | 职责 |
> |---|---|
> | **ActiveWeb** | Web / MVC 框架（Controller、视图、路由） |
> | **ActiveJDBC** | ORM 层（Model 与表的映射、DAO 方法） |
>
> 二者组合起来的体验接近 Rails/Grails：**少量配置 + 强约定 + 快速 CRUD**。

### 2. Setup

原文要点：

1. 示例：**创建一个简单的 RESTful CRUD 应用**；**为了做这个，我们使用 ActiveWeb 和 ActiveJDBC，它们是 JavaLite 的一部分**。
2. **ActiveWeb 包含 ActiveJDBC，因此只添加一个依赖即可**。
3. **MySQL 驱动**（依赖，代码块丢失）。
4. **加入 JavaLite 的插件**（Maven plugin，代码块丢失）。

> [!note] 核心考点：依赖的三个部分
> ```xml
> <!-- ① ActiveWeb（内含 ActiveJDBC → 只需一个） -->
> <dependency>
>     <groupId>org.javalite</groupId>
>     <artifactId>activeweb</artifactId>
>     <version>3.3</version>
> </dependency>
> <!-- ② MySQL 驱动 -->
> <dependency>
>     <groupId>mysql</groupId>
>     <artifactId>mysql-connector-java</artifactId>
>     <version>8.0.33</version>
> </dependency>
> <!-- ③ JavaLite Maven 插件：负责 instrumentation（见 3.1） -->
> <plugin>
>     <groupId>org.javalite</groupId>
>     <artifactId>activejdbc-instrumentation</artifactId>
> </plugin>
> ```
> **"ActiveWeb 包含 ActiveJDBC，只加一个依赖即可"**——这句是本节最重要的信息：**starter 依赖自带 ORM**。
> 而**插件是必须的**（不是可选优化），因为它承担 bytecode instrumentation。

### 3. Object-Relational Mapping

#### 3.1 Mapping and Instrumentation

原文要点：

1. **`Product` 实体类需要继承 `org.javalite.activejdbc.Model`**；**ActiveJDBC 将 `Product` 实体类映射到 `Product` 表**。
2. **另外，它使用 instrumentation（使用 ActiveJDBC 的一个必须额外的步骤）**：**它使用上述 Maven 插件，允许我们使用 `Product` 的 getter/setter（即使代码中不存在）以及 DAO 中的一些方法，如 `findOne(xxx)` 等**。
3. **通过插件 build，生成了 Instrumented `Product.class`**。

> [!note] 核心考点（本篇最独特的机制）：Instrumentation
> ```java
> public class Product extends Model { }     // 注意：没有写任何 getter/setter！
> ```
> | 要素 | 说明 |
> |---|---|
> | 映射方式 | **继承 `org.javalite.activejdbc.Model`** → 类名 `Product` 自动映射到**同名表 `products`（表名按规约复数化）** |
> | **必须做的额外步骤** | **instrumentation**（字节码增强），由 **JavaLite Maven 插件**在 build 阶段执行 |
> | 增强后得到什么 | **源码里不存在的 getter/setter**，以及 **DAO 方法**（如 `findOne(...)`、`findAll()` 等） |
> | 产物 | **Instrumented `Product.class`**（被改写过的字节码） |
>
> **为什么必须这么做？** ActiveJDBC 追求的正是"Model 里什么都不写"的极简风格；那些方法由**构建期注入**，因此**手写 Java 代码调用 `product.getName()` 时编译器看不到它**——编译之所以能通过，是因为插件在编译后改写了 class。
>
> ```java
> Product p = Product.findById(1);
> p.get("name");                    // 通用方式
> p.getName();                      // instrumentation 后可用（源码中未定义）
> ```

> [!warning] 易错点（最高频）
> - **忘了跑 instrumentation 插件**：编译能过，运行时 `NoSuchMethodError` / 找不到 `findOne()`。
> - 在 **IDE 里直接运行**而不经过 Maven build，也常常因为没做 instrumentation 而失败——**必须先 `mvn` 构建**。
> - 表名规约：类名 `Product` → 表 **`products`**（复数）。不是简单的同名。

#### 3.2 Testing

> [!warning] 原文此处缺失
> 无正文。

> [!note] 补充：ORM 层通常验证什么（复习用）
> 1. 类能否正确映射到表（表名是否为复数形式）；
> 2. instrumentation 后 **getter/setter 与 `findOne()`/`findAll()` 是否可用**；
> 3. CRUD 是否落库正确。
> （ActiveWeb 侧的 Controller 测试见第二篇第 8 节。）

### 4. Controllers

原文要点：

1. **现在开始考虑 RESTful 接口**。
2. **创建一个 Controller**；**ActiveWeb 自动把 `index()` 方法映射到 `http://<host>:<port>/products`**。
3. **`@RESTful` 注解提供一组方法，自动映射不同 URL**。
4. **因此我们只需要在 controller 中手动添加这些方法并写好业务逻辑即可**。

> [!note] 核心结论
> ```java
> @RESTful
> public class ProductController extends AppController {
>     public void index() { /* GET /products */ }
>     // @RESTful 提供的标准一组：new_form / create / show / edit_form / update / destroy
> }
> ```
> | 机制 | 效果 |
> |---|---|
> | **默认映射** | `index()` → `http://<host>:<port>/products` |
> | **`@RESTful`** | **一次性获得一组与 REST 动词+路径对应的方法**（列表/详情/新建表单/创建/编辑表单/更新/删除），无需自己配路由表 |
>
> ⇒ 开发者的工作只剩：**把这些方法写进 controller，填业务逻辑**（原文第 4 条）。

> [!note] 补充：RESTful 方法 → URL 映射（典型约定）
> | Controller 方法 | HTTP | URL |
> |---|---|---|
> | `index()` | GET | `/products` |
> | `newForm()` | GET | `/products/new_form` |
> | `create()` | POST | `/products` |
> | `show()` | GET | `/products/{id}` |
> | `editForm()` | GET | `/products/{id}/edit_form` |
> | `update()` | PUT | `/products/{id}` |
> | `destroy()` | DELETE | `/products/{id}` |

### 5. Configuration

原文要点：

1. **ActiveWeb 需要一个如下的包结构**（结构说明，代码块丢失）。
2. **在 config 目录下，需要创建 3 个类**：
   - **该类用于配置数据库连接**；
   - **第二个类将刚才配置的数据库连接绑定到 Controller**；
   - **第三个类用于配置应用上下文**。
3. **最后，在 `webapp/WEB-INF` 中创建 `web.xml`**。

> [!note] 核心考点：三个配置类的分工（必背）
> | 配置类 | 职责 |
> |---|---|
> | **① 数据库连接配置** | 定义数据库连接（JDBC 连接信息） |
> | **② 绑定配置（filter/module）** | **把上面配好的数据库连接绑定到 Controller**（即让请求处理过程中能拿到该连接） |
> | **③ 应用上下文配置** | 配置应用上下文（全局/bootstrap 配置） |
>
> ```xml
> <!-- webapp/WEB-INF/web.xml：核心是一个 filter（见第二篇 4. 节） -->
> <filter>
>     <filter-name>dispatcher</filter-name>
>     <filter-class>org.javalite.activeweb.RequestDispatcher</filter-class>
> </filter>
> <filter-mapping>
>     <filter-name>dispatcher</filter-name>
>     <url-pattern>/*</url-pattern>
> </filter-mapping>
> ```
> **记忆法**：①连库 → ②绑到 controller → ③配上下文 → 最后 `web.xml` 挂 filter。

### 6. Implementing CRUD Logic

> [!warning] 原文此处缺失
> 无正文（CRUD 的方法实现代码丢失）。

> [!note] 补充：结合第 4 节 `@RESTful` 的典型实现
> ```java
> @RESTful
> public class ProductController extends AppController {
>     public void index() {
>         view("products", Product.findAll().orderBy("id desc"));   // 列表
>     }
>     public void show()    { view("product", Product.findById(getId())); }
>     public void create() {
>         Product p = new Product();
>         p.fromMap(params1st());        // 表单参数 → 模型
>         p.saveIt();                    // 写入
>         redirect(ProductController.class);
>     }
>     public void update() { ... }
>     public void destroy(){ Product.delete(getId()); }
> }
> ```
> 取值入口见第二篇 5.3：**`param()` / `params()`**。

### 7. Views

原文要点：

1. **ActiveWeb 使用 **FreeMarker** 作为模板引擎**，**模板文件放在 `src/main/webapp/WEB-INF/views`**。
2. 本例中**将所有涉及的模板文件放到 `views/Product`（同 Controller 名）下**，**首先创建 `_product.ftl`**。
3. **渲染一组 Product，其中每一个被上述 ftl 格式化**。
4. **将 Controller 中经过 DAO 的结果绑定到 view**：**在 `index()` 中，将 DAO 找到的 Product 列表绑定到 `products` 这个 key（它在上述 ftl 中被使用）**。

> [!note] 核心考点：三段式渲染结构
> ```
> src/main/webapp/WEB-INF/views/
>   └── product/                 ← 与 Controller 同名（ProductController → product）
>         ├── _product.ftl       ← 局部模板：渲染「单个」Product
>         └── index.ftl          ← 列表模板：循环 _product.ftl 渲染「一组」
> ```
> ```java
> public void index() {
>     view("products", Product.findAll());   // ① Controller 侧绑定，key = "products"
> }
> ```
> ```ftl
> <#-- index.ftl：遍历列表，每个元素交给 _product.ftl 渲染 -->
> <#list products as p>
>     <#include "view/product/_product.ftl">
> </#list>
> ```
> **约定1**：**view 目录名 = Controller 名的小写形式**（`ProductController` → `views/product`）。
> **约定2**：`index()` 默认找 **`index.ftl`**；其它 action 找**与 action 同名**的模板（见第二篇 6.1）。
> 下划线前缀 `_product.ftl` 是 FreeMarker 社区常见的"**局部模板/片段**"命名习惯，用于被 include 复用。

### 8. Running the Application

原文要点：

1. **使用 Jetty 插件**（Maven Jetty plugin，配置丢失）。
2. **Run 应用**。
3. **Test**（测试步骤丢失）。

> [!note] 补充
> ```xml
> <plugin>
>     <groupId>org.eclipse.jetty</groupId>
>     <artifactId>jetty-maven-plugin</artifactId>
> </plugin>
> ```
> ```bash
> mvn jetty:run      # 启动内嵌 Jetty（见 **Jetty**）
> ```
> 访问：`http://localhost:8080/products`（对应第 4 节 `index()` 的自动映射）。
> **注意**：因为是 WAR/Servlet 应用且用了 instrumentation，**必须先 `mvn` 构建**再让 Jetty 加载 target 下的产物。

---

## 第二篇 Introduction to ActiveWeb

> [!tip] 本篇定位
> 上一篇讲"怎么做"，本篇讲"**为什么必须这么做**"——即 ActiveWeb 的**约定体系**。
> 本篇编号不完整：**缺第 1 节**，**缺 6.2**。

### 2. Basic Concepts and Principles（本篇缺第 1 节）

原文要点：

1. **ActiveWeb 是一种规约大于配置（Convention over Configuration）的框架**，**它是可配置的**。
2. **运行它只需要一小部分配置即可**。
3. **它也简化了重新编译和加载源代码到 running container 的过程**。
4. **它使用 **Guice** 作为依赖注入框架**。

> [!note] 核心结论：四条原则
> | 原则 | 解释 |
> |---|---|
> | **规约大于配置** | 包名、类名、文件名本身就是配置（所以第 4 节的结构是**强制的**） |
> | **但可配置** | "规约大于配置"≠"不能配置"，需要时可以覆盖（如 6.1 覆盖 view 名） |
> | **少量起步配置** | 只需一点点配置即可运行（对比重配置的传统 MVC） |
> | **热加载友好** | **简化源码重新编译并加载进运行中容器的过程**（开发体验优先） |
>
> **DI 选型**：用 **Guice**（而非 Spring），这与它"轻量、少配置"的整体气质一致。

> [!warning] 易错点
> "规约大于配置"要求**文件名/包名严格**：把 Controller 放错包（不在 `app.controllers`）将**完全不被扫描到**，且**没有任何报错**，只是 404。这类"静默失败"是约定型框架的最大排障成本。

### 3. Maven Setup

> [!warning] 原文此处缺失
> 无正文（坐标见第一篇第 2 节补充）。

### 4. Application Structure

原文要点：

1. **工程结构必须如下**（结构图丢失）。
2. **`controllers`、`service`、`config` 和 `models` 这些包必须位于 `app` 下**（原文写为 "把位于 app 下"，应为"必须位于"）。
3. **View 在 `WEB-INF/views` 下**，**每个 view 的文件夹名和 controller 一样**；例如 **`app.controllers.ArticleController` 这个 controller 有一个对应的 view 文件夹叫做 `article`，里面有所有该 controller 相关的 view**。
4. **该框架的核心是一个 filter，定义在 `web.xml`**。
5. **使用如下方式定义应用的默认 controller**：**`root_controller` 是规约**，**其对应的是 `home` 这个 controller 作为默认 controller**。

> [!note] 核心考点：目录约定（必须照抄）
> ```
> src/main/java/app/
>   ├── controllers/     ← 所有 Controller
>   ├── service/         ← 服务层
>   ├── config/          ← 配置类（见第一篇第 5 节）
>   └── models/          ← ORM Model（继承 Model）
> src/main/webapp/WEB-INF/
>   ├── views/           ← 模板根
>   │     └── article/   ← 与 Controller 同名（ArticleController → article）
>   └── web.xml          ← 核心：注册 RequestDispatcher filter
> ```
> | 约定 | 规则 |
> |---|---|
> | **包必须挂在 `app` 下** | `app.controllers` / `app.service` / `app.config` / `app.models` |
> | **view 目录名 = Controller 名去掉后缀并小写** | `ArticleController` → **`article`** |
> | **入口是 filter（不是 servlet）** | 定义在 `web.xml`，拦截请求并分发 |
> | **默认 Controller** | 通过 **`root_controller`** 这一规约声明，对应 **`home`** 这个 controller 作为默认 controller |
>
> 注：4. 节原文有拼写 "contorller"，属笔误，保留不改。

### 5. Controllers

- **所有的 controller 都必须放在 `app.controllers` 包或者其子包下**（这是最强的约定之一）。

#### 5.1 Controller URL Mapping

原文要点：

1. **Controller 映射到 URL 是基于规约**，例如 **`ArticleController` 会映射到相应 URL**（具体路径丢失）。
2. **`index()` 是默认方法，用于映射到上面路径的方法**。
3. **对于其他 URL 的映射如下**（映射表丢失）。
4. **也可以在方法上加上注解 `@POST`、`@PUT`、`@DELETE`、`@GET`、`@HEAD`**；**默认不加是 `@GET`**。

> [!note] 核心考点：类名 → URL 的规约
> ```
> app.controllers.ArticleController  →  /article
> index()                            →  /article           （默认方法）
> ```
> 其它 public 方法按方法名映射：`<方法名>` → `/article/<方法名>`（例如 `show()` → `/article/show`）。
>
> **HTTP 方法注解**：可显式标注 `@GET` / `@POST` / `@PUT` / `@DELETE` / `@HEAD`；**不标则默认 `@GET`**。
> 这是 RESTful 行为的关键：**同名路径靠 HTTP 动词区分**（见第一篇第 4 节的 `@RESTful`）。

> [!warning] 易错点
> - Controller 类名**必须以 `Controller` 结尾**，且去掉后作为 URL 段；
> - **不在 `app.controllers`（含子包）下 → 永不生效**（无提示）；
> - **非 `index()` 且非 public 的方法不会被映射**。

#### 5.2 Controller URL Resolution

原文要点：

1. **框架使用 controller 名 + 包名去生成对应 URL**。
2. 示例：**将 controller 放在一个子包内，URL 如下**（示例丢失）。
3. **如果 controller 由多个单词组成，则按如下规则映射 URL**。
4. 示例：**`app.controllers.PublishedArticleController.java`**（期望路径为下划线形式）。

> [!note] 核心结论：URL = 包名 + 类名，**多词类名转下划线（snake_case）**
> | 类 | URL |
> |---|---|
> | `app.controllers.ArticleController` | **`/article`** |
> | `app.controllers.PublishedArticleController` | **`published_article` → `/published_article`** |
> | `app.controllers.sub.XxxController`（子包） | 包名也被算进来参与生成 |
>
> **规则总结**：CamelCase → **snake_case**；**子包路径参与**；**去掉 `Controller` 后缀**。
> （这与 Rails 的 routing 约定一脉相承。）

#### 5.3 Retrieving Request Parameters

- **在 controller 内部，使用 `param()` 或 `params()` 获取请求参数**。

> [!note] 补充
> | API | 作用 |
> |---|---|
> | `param("name")` | 取单个参数（对应 `getParameter`） |
> | `params()` | 取全部参数的集合 |
> | `params("k1", "k2")` | 只取指定几个 key |
> | `params1st()` | 取多值参数的第一个值（常用于表单/上传，也用于快速塞进 Model） |

### 6. Views

- **View 使用 **FreeMarker** 作为模板引擎**，**每个 controller 都应该在 `WEB-INF/views` 有一个子目录**，**对应存储所有的模板文件**。

#### 6.1 Controller View Mapping

① **当 `index()` 方法被执行时，会选择 `WEB-INF/views/article/index.ftl` 作为模板去渲染**；**对于任何其他 URL，view 会通过 action 名称（即 controller 中的方法名）去选择模板**。

② **也可以覆盖上述默认逻辑，自定义需要映射的 view 名称**；**但是模板仍然是在 controller 名称相同的路径下（`WEB-INF/views/xxx`）**；**如果需要渲染的模板在不同于 controller 名称的路径下**（需全局路径，代码块丢失）。

> [!note] 核心考点：模板选择的两条规则
> | 场景 | 使用的模板 |
> |---|---|
> | `index()` | **`index.ftl`** |
> | 其它 action（如 `show()`） | **与 action 同名**的模板（`show.ftl`） |
> | 显式覆盖 | 用 `render("xxx")` / `render(view).layout(...)` 之类指定**模板名**——但**目录仍是该 controller 的同名目录** |
> | 跨 controller 目录 | 需要指定**完整路径**（如 `/other/tpl`） |
>
> 一句话：**默认按 action 找同名模板；可覆盖名字，不可"自然"换目录。**（原文写作 "contorller"，拼写笔误，保留。）

#### 6.3 Views with Data（本篇缺 6.2）

原文要点：

1. **用 `view` 方法渲染数据**，**第一个参数是模板中变量名称，第二个是要渲染的值**。
2. **也可以用 `assign` 方法**（代码块丢失）。
3. **Template**（模板示例丢失）。

> [!note] 补充：两种传值方式
> ```java
> public void show() {
>     view("article", Article.findById(getId()));  // ① 变量名在前，值在后
>     assign("title", "详情页");                    // ② 等价的另一套 API
> }
> ```
> ```ftl
> <h1>${title}</h1>
> <p>${article.name}</p>
> ```
> **注意 `view()` 的参数顺序容易记反**：**第一个 = 模板里的变量名，第二个 = 值**（与很多框架的 `model.addAttribute("key", value)` 一致）。
> 补充：`view(...)` 除了传值，也可不带参数表示"渲染同名模板"；还有 `render(...)` 用于指定模板。

### 7. Managing Dependencies

原文要点：

1. **使用 **Guice** 定义和注入依赖**。
2. **最后注入到 controller 中**（代码块丢失）。

> [!note] 补充：三步走
> ```java
> // ① 定义服务
> public class ArticleService { ... }
>
> // ② 用 Guice Module 声明绑定（放在 app.config 等位置）
> public class MyModule extends AbstractModule {
>     @Override protected void configure() {
>         bind(ArticleService.class).in(Scopes.SINGLETON);
>     }
> }
>
> // ③ 注入到 controller
> public class ArticleController extends AppController {
>     @Inject private ArticleService service;   // Guice 注入
> }
> ```
> 呼应 2. 节：**ActiveWeb 用 Guice 而非 Spring 做 DI**；依赖注入也让 Controller 内部的依赖可被替换，便于用 JSpec 做单测（第 8 节）。

### 8. Testing

原文要点：

1. **ActiveWeb 使用 **JSpec** 进行测试**。
2. **继承 `org.javalite.activeweb.ControllerSpec` 去测试 controller**。
3. **Test 的名称是 `Controller + Spec`**（即 `<被测Controller> + Spec`）。
4. **测试中，`request()` 模拟对 controller 的调用**（代码块丢失）。

> [!note] 补充：命名与写法
> ```java
> public class ArticleControllerSpec extends ControllerSpec {   // ① 继承 + 命名 = Controller + Spec
>     @Test
>     public void shouldListArticles() {
>         request().get("index");           // ② 模拟调用 ArticleController#index
>         assertThat(assigns().size()).isGreaterThan(0);
>         the(responseContentType()).shouldBeEqual("text/html");
>     }
> }
> ```
> | API | 作用 |
> |---|---|
> | **`request()`** | **模拟对 controller 的调用**（可指定 action 与 HTTP 方法） |
> | `assigns()` / `assigns().get("key")` | 取 controller 传给 view 的变量 |
> | `the(...)` / `shouldBeEqual(...)` | JSpec 的流畅断言 |
> | `responseContent()` / `responseContentType()` | 响应体与响应类型断言 |
>
> **命名约定 `Controller + Spec`**：`ArticleController` → `ArticleControllerSpec`（等价于 Rails 里 `XxxControllerTest`）。

> [!warning] 易错点
> Controller 测试依赖 ActiveWeb 的容器环境；**普通的 JUnit 测试类（不继承 `ControllerSpec`）无法模拟请求**，必须继承它才能用 `request()`。

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> **第一篇：搭 CRUD 应用**
> 1. JavaLite 是什么？（框架集合）
> 2. 本篇用到了其中哪两个模块？为什么只加一个依赖就够？
> 3. 为什么还需要 Maven 插件？instrumentation 生成了什么？
> 4. `Product` 实体要继承哪个类？映射到哪张表？
> 5. `index()` 默认映射到什么 URL？
> 6. `@RESTful` 提供什么能力？
> 7. config 目录下需要创建几个类？各自职责是什么？
> 8. `web.xml` 放在哪里？它的核心是什么？
> 9. 模板引擎是什么？模板放在哪个目录？
> 10. 本例的 view 目录名叫什么？其中的局部模板叫什么？
> 11. `index()` 中把 DAO 结果绑定到哪个 key？
> 12. 用什么插件运行应用？
>
> **第二篇：ActiveWeb 约定**
> 13. ActiveWeb 的核心原则是什么？使用什么做 DI？
> 14. 哪些包必须位于 `app` 下？
> 15. 框架的核心入口在 `web.xml` 里注册成什么（servlet 还是 filter）？
> 16. 默认 controller 通过什么规约指定？它对应哪个 controller？
> 17. Controller 必须放在哪个包？
> 18. `ArticleController` 映射到哪个 URL？`index()` 呢？
> 19. 方法上不写 HTTP 注解时默认是什么？
> 20. URL 是由什么生成的？多词类名如何转换？
> 21. 取请求参数用哪两个方法？
> 22. `index()` 与其它 action 分别找哪个模板？
> 23. `view()` 方法的两个参数分别是什么？
> 24. 测试要继承哪个类？测试类的命名规则是什么？用什么模拟请求调用？

## 相关笔记

- **JavaLite**
- **ActiveWeb**
- **ActiveJDBC**
- **FreeMarker**
- **Guice**
- **JSpec**
- [[Maven]]
- **Jetty**
- **约定优于配置**
- **ORM**
- **RESTful**
- **ClassLoader**
