---
title: "Introduction to Apache Velocity"
source: "76f44c6d3dfdbaa5.txt"
author: ""
tags:
  - Java/模板引擎
  - Java/Web
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 一般复习
source_chars: 1328
---

# Introduction to Apache Velocity

> [!abstract] 全文主线
> 一篇 **Apache Velocity** 入门教程，主线是**"引擎 → 模板语言 → Web 集成 → 配置 → 页面布局"**：
> **`VelocityEngine`（核心类） → VTL（`$` 引用 / `#` 指令） → `VelocityViewServlet`（Web） → `velocity.properties` / Resource Loader → `VelocityLayoutServlet`（布局与错误页）**。
> 一句话定位：Velocity 是一个**基于 Java 的模板引擎**，在 [[MVC]] 中承担 **View** 角色，**是 [[JSP]] 的替代品**；既能渲染 HTML，也能生成 **XML、SQL、PostScript** 等任意文本格式。

> [!warning] 语料说明
> 语料为纯文本大纲，**代码块、VTL 样例、`velocity.properties` 内容、`web.xml` 片段在抽取中全部丢失**。
> 凡为便于复习补出的坐标 / 代码 / 配置项，统一置于 `> [!note] 补充` 块中，不与原文混淆。
> 原文第 4 节把 VTL 写成 "**VLT**"（字母顺序笔误），保留并标注。

> [!tip] 复习建议
> 这篇真正要背的只有三件事：**① `$引用` vs `#指令` 的区分；② Engine 不含 Web 能力，Web 要挂 Servlet；③ `VelocityLayoutServlet` 的四种 layout 指定方式 + `$screen_content`**。其余都是配置记忆。

## 目录概览

| 编号 | 小节 | 关键词 |
|---|---|---|
| 1 | 概述 | 模板引擎、MVC 的 View、JSP 替代、生成 XML/SQL/PostScript |
| 2 | How Velocity Works | `VelocityEngine`、五步流程 |
| 3 | Maven Dependencies | 依赖 |
| 4 | Velocity Template Language | VTL、`$` 引用、`#` 指令 |
| 4.1 | References | 渲染时结果值转 String |
| 4.2 | Directives | 指令 |
| 4.3 | Other Features | 其他特性 |
| 5 | Velocity Servlet | `VelocityViewServlet` |
| 6.1 | Web Configuration | `velocity.properties`、servlet mapping |
| 6.2 | Resource Loader | 多个 loader 可配置 |
| 7 | Velocity Template | 模板文件 |
| 8 / 8.1-8.5 | Managing the Page Layout | `VelocityLayoutServlet`、`Default.vm`、`$screen_content`、错误页 |

---

## 1. 概述

- **Apache Velocity**（下称 Velocity）是一个**基于 Java 的模板引擎**。
- 它**作为 MVC 组件中的 View**。
- 它是 **[[JSP]] 的替代品**。
- Velocity **可以用于生成 XML、SQL、PostScript 等**（即不限于 HTML）。

> [!note] 关键结论："模板引擎 ≠ Web 专用"
> Velocity 的输入是「模板 + 数据模型（Context）」，输出是**任意文本**。因此它的适用场景远不止网页：
> | 输出 | 场景 |
> |---|---|
> | HTML | MVC 的 View，替代 JSP |
> | **XML** | 生成配置文件、报文 |
> | **SQL** | 代码生成器按表生成 DDL / 映射 SQL |
> | **PostScript** | 打印/票据排版 |
> | Java / Markdown / 邮件正文 | 代码 scaffolder、文档生成 |
>
> 之所以能替代 JSP，是因为它**严格隔离了业务逻辑与表现层**：模板里不能写任意 Java 代码（不像 JSP scriptlet），只能通过 **VTL** 取值与控制流程。

## 2. How Velocity Works

① **核心类是 `VelocityEngine`**。它将三件事组织在一起：**读取（模板）→ 解析 → 用数据模型生成内容**，并与 Velocity 模板组织在一起。

② **以下是完成一个 Velocity 应用的步骤**（原文列出了流程步骤，对应下方"转换为代码"）：

> [!note] 核心考点：`VelocityEngine` 的职责边界
> `VelocityEngine` = **读取 + 解析 + 合并（merge）** 三位一体。它本身既**不管 Web**（没有 request/response 概念），也**不管模板从哪来**（那是 Resource Loader 的事，见 6.2）。

> [!note] 补充：五步标准流程（原文只说"步骤/转换为代码"，未给代码）
> ```java
> VelocityEngine engine = new VelocityEngine();
> engine.init();                                       // ① 初始化引擎
>
> Template t = engine.getTemplate("hello.vm");         // ② 读取+解析模板（Resource Loader 负责）
> VelocityContext ctx = new VelocityContext();         // ③ 准备数据模型
> ctx.put("name", "World");
>
> StringWriter w = new StringWriter();
> t.merge(ctx, w);                                     // ④ 模板 + 数据 → 输出
> System.out.println(w.toString());                    // ⑤ 使用结果
> ```
> 步骤与原文流程的对应关系：**init → getTemplate → new VelocityContext + put → merge → 输出**。
> **易忘点**：`engine.init()` 不调用就去 `getTemplate`，会因为 Resource Loader 未初始化而报错；`VelocityContext` 的键必须与模板里 `$xxx` 的名字一致。

## 3. Maven Dependencies

> [!warning] 原文此处缺失
> 该小节只有标题，**依赖坐标丢失**，不做伪造。

> [!note] 补充：坐标（复习用）
> ```xml
> <dependency>
>     <groupId>org.apache.velocity</groupId>
>     <artifactId>velocity-engine-core</artifactId>
>     <version>2.4.1</version>
> </dependency>
> ```
> 要用于 Web（`VelocityViewServlet` / `VelocityLayoutServlet`，见第 5、8 节）还需：
> ```xml
> <dependency>
>     <groupId>org.apache.velocity</groupId>
>     <artifactId>velocity-tools</artifactId>
>     <version>3.1</version>
> </dependency>
> ```
> 记忆锚点：**core = 引擎本体；tools = Web 集成（Servlet）**。

## 4. Velocity Template Language（VTL）

- **Velocity Template Language（VTL）** 提供一种**简单的方式来合并页面中的动态部分**。
- **VTL 引用以 `$` 开始**，用于**表示获取那个引用的值**。
- VTL 中**也可以操作 Java 代码输出的指令，以 `#` 开头**。

> [!warning] 原文笔误
> 原文该处写作 "**VLT** 引用以一个 `$` 开始"，正确应为 **VTL**（Velocity Template Language）。保留原文不改动。

> [!note] 核心考点（最高频）：`$` 与 `#` 的分工
> | 符号 | 名称 | 作用 | 示例 |
> |---|---|---|---|
> | **`$`** | **Reference（引用）** | **取值**——从 Context 里读出对应的值并输出 | `$name`、`$user.address`、`$!name` |
> | **`#`** | **Directive（指令）** | **控制**——条件、循环、定义宏、包含/解析子模板、赋值（本质是操作 Java 侧行为） | `#if(...) / #end`、`#foreach(...) / #end`、`#set(...)`、`#include(...)`、`#parse(...)`、`#macro(...)` |
>
> **口诀：`$` 取值，`#` 控流。**

### 4.1 References

- **从每个引用得到的结果值，都会被转换为 String，当它需要被渲染时**。

> [!note] 关键结论
> Velocity 的输出是**文本流**，所以对任何引用都执行统一的 **`toString()` 化**：`$obj` 输出的是该对象的字符串形式。
> 由此得到两条实践规则：
> 1. 放进 Context 的对象最好重写 `toString()`，否则输出 `com.xxx.User@1a2b3c`；
> 2. 输出到 HTML 时要注意转义（可被 XSS），必要时做 escaping/HTML-safe 处理。

> [!note] 补充：引用的三种写法
> | 写法 | 含义 |
> |---|---|
> | `$name` | 普通引用 |
> | `$obj.prop` / `$obj.method()` | **属性/方法访问**（先按 getter，再按 map key） |
> | `${name}` | **正式写法的正式引用**（formal reference），用于与后随字符切分，如 `${name}Space` |
> | `$!name` | **安静引用**（quiet reference）：值为 null 时**不输出原样 `$name`**，输出空串 |

> [!warning] 易错点
> 不加 `!` 的 null 引用会**把 `$name` 这几个字符原样吐到页面上**——这是 Velocity 页面最典型的"脏输出"。要么用 `$!name`，要么保证 Context 中一定有值。

### 4.2 Directives

> [!warning] 原文此处缺失
> 语料只有小节标题，指令的具体示例与代码已丢失。

> [!note] 补充：高频指令速查表
> | 指令 | 作用 | 示例 |
> |---|---|---|
> | `#set` | 赋值 | `#set($total = $price * $qty)` |
> | `#if / #elseif / #else / #end` | 条件 | `#if($user) hello $user #end` |
> | `#foreach / #end` | 循环（内置 `$foreach.count` / `$foreach.index`） | `#foreach($i in $list) $i #end` |
> | `#include` | **静态包含**文件（**不解析** VTL） | `#include("header.html")` |
> | `#parse` | **解析并包含**模板（**会解析** VTL） | `#parse("nav.vm")` |
> | `#macro` | 定义宏（可复用片段） | `#macro(row $x)<tr>$x</tr>#end` |
> | `#break` / `#stop` | 跳出循环 / 停止解析 | — |
> | `#evaluate` | 动态求值字符串中的 VTL | — |
>
> **判据：`#include` vs `#parse`** —— 只想原样贴进来用 `#include`；想让被包含内容里的 `$xxx` 也生效用 `#parse`。**混用会导致"被包含页整页原样输出 `$user`"这种典型 bug。**

### 4.3 Other Features

> [!warning] 原文此处缺失
> 无正文。

> [!note] 补充：常见"其他特性"（复习时容易考到的点）
> - **注释**：`##` 行注释、`#* ... *#` 块注释。
> - **转义**：`\$notAReference` 原样输出 `$notAReference`。
> - **数学/逻辑运算**：支持 `+ - * / %`、而与或非为 `&& || !`（也有文本版 `and or not`）。
> - **范围运算符**：`[1..10]`、`[$start..$end]`。
> - **宏 + velocimacro 库**：把页面片段做成可复用组件。

## 5. Velocity Servlet

① **由于 Velocity Engine 不包括任何 web 相关功能，它只是模板渲染**；**为了实现 web 应用，需要使用一个 servlet**。
② **Velocity 提供开箱即用（ootb，out of the box）的 `VelocityViewServlet`**，**通过扩展它**来使用。

> [!note] 核心结论：能力边界必须分清
> - **`VelocityEngine`**：只做模板渲染，**没有 request / response / session 概念**。
> - **`VelocityViewServlet`**：把 HTTP 请求接进来，准备好 Context（request / response / session 等工具对象），再调用 Engine 渲染并把结果写回响应。
>
> **写法：写一个自己的 Servlet 继承 `VelocityViewServlet`**，在其中覆写 `handleRequest()` 等方法，把自己的业务数据放进 Context。

> [!note] 补充：最小 Servlet 写法
> ```java
> public class MyServlet extends VelocityViewServlet {
>     @Override
>     protected Template handleRequest(HttpServletRequest req,
>                                      HttpServletResponse resp,
>                                      Context ctx) {
>         ctx.put("user", req.getRemoteUser());   // 往模板塞数据
>         return getTemplate("index.vm");         // 指定要渲染的模板
>     }
> }
> ```
> 模板定位依赖 Resource Loader（见 6.2），servlet 也要在 `web.xml` 里映射（见 6.1）。

> [!warning] 易错点
> 不要在模板里试图用 `request.getParameter()` ——**那是 Servlet 层的职责**；正确做法是 servlet 取参后 `ctx.put(...)`，模板只负责 `$` 取值。这正是 Velocity 比 JSP 更"干净"的地方（**强制分离**）。

## 6. Configuration

### 6.1 Web Configuration

原文三步：

1. **需要在 `velocity.properties` 指定初始化参数**。
2. **`velocity.properties` 定义**（给出文件内容，抽取中丢失）。
3. **指定 servlet 的 mapping**。

> [!note] 关键结论：两个文件各司其职
> | 文件 | 职责 |
> |---|---|
> | **`velocity.properties`** | **Velocity 自身的配置**（资源加载路径、模板编码、日志等） |
> | **`web.xml`** | Servlet 容器侧配置（注册 servlet、**声明 `velocity.properties` 位置作为初始化参数**、**URL mapping**） |
>
> 默认的约定文件名是 **`velocity.properties`**（放在 classpath 下可被自动加载）；实际开发中常用名字还有 **`velocity.properties` / `velocity-plus.properties`**。

> [!note] 补充：典型配置
> ```properties
> # velocity.properties
> resource.loader.file.path = /opt/app/templates
> resource.default_encoding = UTF-8
> input.encoding = UTF-8
> output.encoding = UTF-8
> velocimacro.library = macros.vm
> ```
> ```xml
> <!-- web.xml -->
> <servlet>
>   <servlet-name>velocityView</servlet-name>
>   <servlet-class>org.apache.velocity.tools.view.VelocityViewServlet</servlet-class>
>   <init-param>
>     <param-name>org.apache.velocity.properties</param-name>
>     <param-value>/WEB-INF/velocity.properties</param-value>
>   </init-param>
>   <load-on-startup>1</load-on-startup>
> </servlet>
> <servlet-mapping>
>   <servlet-name>velocityView</servlet-name>
>   <url-pattern>*.vm</url-pattern>   <!-- servlet mapping -->
> </servlet-mapping>
> ```
> 三种 mapping 风格：`*.vm`（扩展名映射，最常见）、`/view/*`（前缀映射）、精确路径。

> [!warning] 易错点
> **没配 Encoding 会出现中文乱码**（输出侧看 `output.encoding`，输入侧看 `resource.default_encoding`），两者都要设 UTF-8。

### 6.2 Resource Loader

- **Velocity 提供 resource loader**，**可配置多个**。

> [!note] 核心考点：多 Resource Loader 的意义
> Resource Loader 决定**模板从哪里加载**。可以配置**多个并按顺序查找**，这是高级用法的基础（例如先查数据库、查不到再查文件系统）。
>
> | Loader | 来源 | 用途 |
> |---|---|---|
> | **file** | 文件系统指定目录 | 开发期热改模板最方便 |
> | **classpath** | classpath（jar 内） | 模板随 jar 发布 |
> | **webapp** | Web 应用的相对路径（WebappResourceLoader） | Web 场景常用 |
> | **string / datasource / jar / url** | 内存字符串、数据库表、jar、远程 URL | 特殊场景（如模板存库） |
>
> 典型配置：
> ```properties
> resource.loaders = file, classpath
> resource.loader.file.class = org.apache.velocity.runtime.resource.loader.FileResourceLoader
> resource.loader.file.path = templates
> resource.loader.classpath.class = org.apache.velocity.runtime.resource.loader.ClasspathResourceLoader
> ```
> **缓存**：默认开发模式定期刷新（`file.resource.loader.modificationCheckInterval`），生产应关闭/autoreload=false 以省开销。

## 7. Velocity Template

> [!warning] 原文此处缺失
> 仅有小节标题，模板示例丢失。

> [!note] 补充：模板文件要点
> - 默认扩展名 **`.vm`**（Velocity Macro）。
> - 内容组成：静态文本 + `$引用` + `#指令`（见第 4 节）。
> - 命名/路径建议放在 `WEB-INF/` 下**避免被浏览器直接访问**（只能经 Servlet 渲染出去）。

## 8. Managing the Page Layout

- **`VelocityLayoutServlet`（继承 `VelocityViewServlet`）** 提供一种**控制 layout 和定制化错误页面**的能力。

> [!note] 核心结论：继承链与能力增量
> `VelocityViewServlet` → **`VelocityLayoutServlet`** → 我们自己的 Servlet。
> 新增的能力只有两项：**① 页面布局（layout）复用；② 错误页面定制**。它的工作机制是**"两级渲染"**：先渲染被请求的 screen，再把结果塞进 layout 模板的占位变量里。

### 8.1 Web Configuration

> [!warning] 原文此处缺失
> 无正文。

> [!note] 补充：把 servlet 换成 Layout 版即可
> ```xml
> <servlet-class>org.apache.velocity.tools.view.VelocityLayoutServlet</servlet-class>
> ```
> 其余 mapping 不变；已继承 `VelocityViewServlet` 的自定义 Servlet，改继承 `VelocityLayoutServlet` 即可升级。

### 8.2 Layout Templates

① **Layout template 定义 velocity 页面的结构**；**默认情况下，`VelocityLayoutServlet` 开始搜索 `Default.vm`，在 layout 文件夹下**；**通过覆盖一些配置项可修改默认参数**。

② **layout 文件包括 header 模板、footer 模板和一个 velocity 变量 `$screen_content`**。

> [!note] 核心考点：`$screen_content` 是整个布局机制的枢纽
> ```velocity
> ## layouts/Default.vm
> #parse("layout/header.vm")
> <div id="content">
>     $screen_content          ## ← 被请求页面的渲染结果在这里
> </div>
> #parse("layout/footer.vm")
> ```
> 执行顺序：**① 渲染 `xxx.vm`（screen）→ ② 结果赋给 `$screen_content` → ③ 渲染 `layouts/Default.vm` → ④ 输出整体**。
>
> 可覆盖的关键配置项：
> | 配置 | 含义 | 默认 |
> |---|---|---|
> | `tools.view.servlet.layout.directory` | layout 文件目录 | **`layout/`** |
> | `tools.view.servlet.layout.default.template` | 默认布局文件名 | **`Default.vm`** |
> | `tools.view.servlet.error.template` | 错误页 | `Error.vm` |

> [!warning] 易错点
> layout 模板里**忘记写 `$screen_content`**，页面会只显示 header/footer，**正文消失**——这是使用 layout 时第一号故障。

### 8.3 Layout Specification in the Requested Screen

- **特定页面的 layout 可在页面开始定义为一个 velocity 的变量**。

> [!note] 补充
> 在被请求的 screen 模板开头写：
> ```velocity
> #set($layout = "MyOtherLayout.vm")
> ```
> VLS 渲染该页面时会**改用指定的 layout**（而不是 `Default.vm`），实现"某个页面用另一套框架"的需求。

### 8.4 Layout Specification in the Request Parameter

- **也可在请求参数中增加 `layout=MyOtherLayout.vm`**，**VLS 会去寻找它并通过该 layout 去渲染页面**。

> [!note] 核心结论：四种指定 layout 的方式 + 优先级
> | 方式 | 写法 | 作用范围 |
> |---|---|---|
> | 默认为 | 无须书写 | 全局（找 `layout/Default.vm`） |
> | **Screen 内指定** | `#set($layout = "X.vm")`（8.3） | **该模板固定生效** |
> | **URL 请求参数** | `?layout=MyOtherLayout.vm`（8.4） | **单次请求**（同一页面可切换多种皮肤/版本） |
> | Session/默认配置 | 配置项或 session 属性 | 会话级 |
>
> **典型用途**：给同一地址提供打印版、移动端版、iframe 版——无需复制一遍模板。

> [!warning] 易错点
> 允许用 **URL 参数**控制 layout，意味着**可以任意指定模板文件名**；若模板目录可被外部控制/写入，存在**路径穿越与模板注入**风险。生产应校验 layout 白名单，或干脆关闭该特性。

### 8.5 Error Screens

- **`$error_cause` 和 `$stack_trace` 用于展现异常栈**。

> [!note] 核心结论
> VLS 定制错误页时，会向错误模板暴露两个变量：

> | 变量 | 内容 |
> |---|---|
> | **`$error_cause`** | 异常的原因/错误信息 |
> | **`$stack_trace`** | 完整异常栈 |

> ```velocity
> ## layouts/Error.vm
> <h1>Something went wrong</h1>
> <pre>$!error_cause</pre>
> <pre>$!stack_trace</pre>
> ```

> [!warning] 易错点（安全）
> 把 `$stack_trace` 输出到**生产环境**页面，会**泄露包名、类名、SQL、内部逻辑**。正确做法：**开发环境显示，生产环境隐藏**，仅在服务端日志记录。

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> 1. Velocity 在 MVC 中扮演什么角色？它替代谁？
> 2. 除了 HTML，Velocity 还能生成哪些东西？
> 3. Velocity 的核心类是哪个？它把哪三件事组织在一起？
> 4. VTL 引用用什么符号开头？指令用什么符号开头？
> 5. 引用在渲染时会发生什么转换？（结果值转 String）
> 6. `#if` / `#foreach` / `#set` / `#include` / `#parse` 分别属于什么？
> 7. 为什么 Velocity Engine 不能直接做 Web 应用？要怎么做？
> 8. Velocity 提供的开箱即用 Servlet 叫什么？
> 9. `velocity.properties` 与 `web.xml` 的配置职责如何分工？
> 10. Resource Loader 解决什么问题？可以配置几个？
> 11. `VelocityLayoutServlet` 相比 `VelocityViewServlet` 多了什么能力？
> 12. VLS 默认去找哪个目录下的哪个 layout 文件？
> 13. layout 模板里的关键变量叫什么？它的值是什么？
> 14. 指定 layout 的两种方式分别是什么？
> 15. 错误页提供的两个变量分别是什么？为什么生产环境要谨慎使用？

## 相关笔记

- **Apache Velocity**
- [[模板引擎]]
- [[JSP]]
- [[MVC]]
- [[Servlet]]
- **Freemarker**
- **Thymeleaf**
- **XSS**
- **资源加载器**
- [[Java]]
