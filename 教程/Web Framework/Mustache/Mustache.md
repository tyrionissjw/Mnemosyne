---
title: "Mustache"
source: "503127143fb06de9.txt; a297b8146e80076d.txt"
author: ""
tags:
  - Java/模板引擎
  - Mustache
  - Spring Boot
  - 教程
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 1120
---

# Mustache

> [!abstract] 全文主线
> 语料合并了 **两篇** Mustache 文章：
> **《Introduction to Mustache》** —— 讲引擎本身：`1.` 概述（**无逻辑**模板引擎）→ `2.` 介绍（`{{}}` 标签 + 模型对象）→ `3.` 依赖 → `4.` 用法（`4.1` 简单模板 / `4.2` 编译 / `4.3` 执行）→ `5.` Sections 与迭代 → `6.` Inverted Sections → `7.` Lambdas。
> **《Guide to Mustache with Spring Boot》** —— 讲 Boot 集成：`2.` 依赖 → `3.` 创建模板（`article.html` + `index.html`，**默认后缀 `.mustache` 可改成 `.html`**）→ `4.` Controller（返回 model）→ `5.` 处理默认值（**占位符无值会抛 `MustacheException`**，需提供全局默认值）。
> 一句话记忆：**Mustache 是无逻辑模板引擎——只有 `{{变量}}`、`{{#section}}…{{/section}}`、`{{^inverted}}` 三种语法；逻辑全在模型里准备好，模板只负责展示。**

> [!info] 原文结构说明
> 两篇语料均保留了小节编号（`1/2/3/4/4.1/4.2/4.3/5/6/7` 与 `2/3/4/5`），**示例代码与模板内容在抽取中丢失**。
> 本笔记**按篇分列、逐节展开、不合并编号**（两篇都有 `2/3`，因分属不同篇而共存）；缺失内容按该标题下的标准形态补出并统一用 `> [!note] 补充` 标注；原文已写出的结论（无逻辑、抛 `MustacheException`、默认后缀）原样保留。

**目录**

| 篇 / 编号 | 主题 | 一句话 |
|---|---|---|
| 一 / 1 | 概述 | **无逻辑（logic-less）** 模板引擎，创建 HTML 等动态内容 |
| 一 / 2 | 介绍 | 不支持 if-else / 循环；`{{}}` 标签 + 模型对象 |
| 一 / 3 | Maven Dependency | Java 实现 |
| 一 / 4 | Usage | 写模板 → 编译 → 执行 |
| 一 / 4.1~4.3 | 简单模板 / 编译 / 执行 | |
| 一 / 5 | Sections and Iterations | `{{#x}}…{{/x}}` 遍历 list |
| 一 / 6 | Inverted Sections | `{{^x}}…{{/x}}` 空值时渲染 |
| 一 / 7 | Lambdas | 函数式扩展 |
| 二 / 2 | Maven Dependency（Spring Boot） | starter |
| 二 / 3 | Creating Templates | `article.html` + `index.html`；默认后缀可改 |
| 二 / 4 | Controller | 返回 model；测试 |
| 二 / 5 | Handling Default Values | 占位符无值抛异常 → 提供全局默认值 |

---

## 第一篇 Introduction to Mustache

> [!tip] 本篇定位
> 讲清 Mustache **是什么、怎么用原生 API 跑起来**，以及它的三种核心语法（变量 / section / inverted section）。

### 1 概述

> [!note] 原文要点（原样保留）
> **Mustache 是一个无逻辑的模板引擎，用于创建动态内容如 HTML。**

| 要素 | 说明 |
|---|---|
| 性质 | **模板引擎（template engine）** |
| 特征 | **无逻辑的（logic-less）** |
| 用途 | **创建动态内容**，如 **HTML** |
| 跨语言 | 官方称为 "logic-less templates"，**有几十种语言的实现**（Java、JS、Ruby、Python、Go…），语法一致 |

> [!note] 核心考点
> "无逻辑"是 Mustache **最重要的标签**——它决定了你会怎么写模板（把逻辑前移到模型/Controller），也决定了它的能力边界（不能在模板里做判断和循环控制）。

### 2 介绍

> [!note] 原文要点（原样保留，逐条）
> **该引擎被认为是无逻辑的，是因为它不支持构造 if-else 语句或者 loop 语句。**
> **Mustache 模板的标签名称由 `{{ }}` 组成，并由包含模板数据的模型对象支持。**

| 要点 | 说明 |
|---|---|
| 为什么"无逻辑" | **它不支持构造 if-else 语句或者 loop（循环）语句** |
| 标签形式 | **标签名称由 `{{ }}` 组成**（双大括号，即 "mustache/胡须" 名字的由来） |
| 数据从哪来 | **由包含模板数据的模型对象（model object）支持** |

**"无逻辑"的确切含义**（展开）：

| 模板里不能做 | 替代做法 |
|---|---|
| `if / else` | 用 **section**（`{{#cond}}`）表达"存在则渲染"，用 **inverted section**（`{{^cond}}`）表达"不存在则渲染" |
| `for / while` 循环 | 用 **section 遍历列表**（`{{#items}}…{{/items}}`） |
| 表达式、算术、比较 | **在模型/Controller 里算好**再传进模板 |
| 定义变量 | 不支持 |

> [!note] 核心结论
> Mustache 的哲学：**模板只负责"把已准备好的数据摆出来"**，所有判断与计算都应在 Java 侧完成。
> 好处是模板**极简、可跨语言复用**（同一份 `.mustache` 前端后端都能渲染）；代价是**复杂展示逻辑要在 Java 里预处理**。

### 3 Maven Dependency

> [!note] 原文要点（原样保留）
> **在客户端和服务端编译和执行模板被多种语言支持，以下是 JAVA。**

```xml
<!-- 补充：Java 实现（mustache.java，by GitHub/spullara） -->
<dependency>
    <groupId>com.github.spullara.mustache.java</groupId>
    <artifactId>compiler</artifactId>
    <version>0.9.14</version>
</dependency>
```

| 要素 | 值 |
|---|---|
| groupId | `com.github.spullara.mustache.java` |
| artifactId | **`compiler`** |
| 说明 | **Java 版实现**（原文强调"多种语言支持，以下是 Java"） |
| 其他语言 | JS（mustache.js）、Ruby、Python、Go、.NET 等——**模板语法通用** |

> [!warning] 易错点
> Mustache 有多种 Java 实现（mustache.java、JMustache 等），**groupId 差别很大**，照抄别的教程可能引到不同实现（API 略有差异）。

### 4 Usage

> [!note] 原文要点（原样保留）
> **一个简单使用场景：**
> **① 写一个简单模板、② 通过 java api 编译它、③ 通过必要的数据执行模板。**

| 步骤 | 说明 |
|---|---|
| ① | **写一个简单模板** |
| ② | **通过 java api 编译它** |
| ③ | **通过必要的数据执行模板** |

#### 4.1 A Simple Mustache Template

> [!note] 原文要点（原样保留）
> **创建一个简单模板去用于显示 todo task 的详细信息。在 `{{}}` 中可以是 Map 的键或者 Java 类的方法、属性。**

```mustache
{{! 补充：todo.mustache }}
<h1>{{title}}</h1>
<p>{{description}}</p>
<span>Due: {{dueDate}}</span>
```

| 要点 | 说明 |
|---|---|
| 用途 | **显示 todo task 的详细信息** |
| `{{}}` 里能放什么 | **Map 的键**，或者 **Java 类的方法、属性** |

> [!note] 核心考点：`{{}}` 的解析规则
> 模板引擎拿到 `{{title}}` 后，按以下顺序在数据上下文里查找：
> 1. 若是 **Map** → 取 key 为 `title` 的值
> 2. 若是 **Java 对象** → 先找 `getTitle()` 方法，再找 `title()` 方法，最后找 `title` 字段
>
> 因此**模型可以是 Map，也可以是 POJO**，非常灵活。

#### 4.2 Compiling the Mustache Template

> [!note] 原文要点（原样保留）
> **会在 `src/main/resources` 中查找上面的模板。**

```java
// 补充：编译模板
MustacheFactory mf = new DefaultMustacheFactory();
Mustache m = mf.compile("todo.mustache");     // 会在 src/main/resources 中查找该模板
```

| 要点 | 说明 |
|---|---|
| 工厂 | **`DefaultMustacheFactory`** |
| 编译 | **`mf.compile("模板名")`** |
| 查找位置 | **`src/main/resources`**（即 classpath 根） |
| 产物 | **`Mustache`** 对象（可复用，编译一次执行多次） |

> [!warning] 易错点
> ① 模板必须放在 **classpath**（`src/main/resources`），路径相对 classpath 根；放错位置报 `FileNotFoundException`。
> ② 编译结果 `Mustache` 是**可复用**的——别在循环里反复 compile（性能差）。

#### 4.3 Executing the Mustache Template

> [!note] 原文要点（原样保留，逐条）
> **提供给模板的数据的 java 类。**
> **获取 HTML。**

```java
// 补充：① 提供给模板的数据类
public class Todo {
    private String title;
    private String description;
    private String dueDate;
    // getters
}
```

```java
// 补充：② 执行模板并获取 HTML
Todo todo = new Todo("写笔记", "整理 Mustache 用法", "2026-09-25");

StringWriter writer = new StringWriter();
m.execute(writer, todo).flush();      // 执行：把数据填进模板
String html = writer.toString();      // 获取 HTML
System.out.println(html);
```

| 要点 | 说明 |
|---|---|
| 数据 | **提供给模板的数据的 java 类**（POJO 或 Map） |
| 执行 | **`mustache.execute(Writer, data)`** |
| 输出 | 写入 `Writer`，**获取 HTML** 字符串 |

> [!note] 核心考点
> 执行阶段的两要素：**已编译的 `Mustache`** + **数据对象** → 输出到 `Writer`。
> 与编译分离的好处：**一次编译、多次执行**（不同数据），性能更好。

### 5 Mustache Sections and Iterations

> [!note] 原文要点（原样保留，逐条）
> **为了在模板中遍历一个 list 数据，需要使用 Mustache section。Section 开始于 `#` 结束于 `/`，这两个标识后面都跟着要遍历的数据。**
> **如果模板数据为空，那么渲染后 html 为空。**

```mustache
{{! 补充：遍历 list }}
<ul>
{{#todoList}}
    <li>{{title}} - {{dueDate}}</li>
{{/todoList}}
</ul>
```

```java
// 补充：数据里提供 list
Map<String, Object> data = new HashMap<>();
data.put("todoList", todoList);       // List<Todo>
m.execute(writer, data).flush();
```

| 要点 | 说明 |
|---|---|
| 语法 | **Section 开始于 `#`，结束于 `/`** |
| 标识后跟什么 | **两个标识后面都跟着要遍历的数据（同一个名字）** |
| 作用 | **遍历一个 list 数据** |
| 空数据行为 | **如果模板数据为空，渲染后 html 为空**（原文明确） |

**Section 的双重语义**（这是最容易混淆的点）：

| 数据类型 | `{{#x}}…{{/x}}` 的行为 |
|---|---|
| **List / 数组** | **遍历**，块内上下文切换为**每个元素**（可直接写 `{{title}}`） |
| **非空的非列表值**（`Boolean.TRUE`、非 null 对象） | **渲染一次**（相当于 `if`） |
| **false / null / 空列表** | **不渲染**（相当于 `if false`） |

> [!note] 核心考点
> 同一个 `{{#x}}` 语法，**列表则循环、布尔则判断**——Mustache 靠**数据类型**区分，而不是靠不同语法。这正是"无逻辑"的体现：模板不写 `if`/`for`，只写"存在就渲染"。

> [!warning] 易错点
> 遍历时块内的 `{{title}}` 指的是**当前元素**的属性，不是外层对象的——**上下文已切换**。想在块内访问外层属性，用 `{{.}}`（当前对象）或相对路径 `{{../outer}}`。

### 6 Inverted Sections

> [!note] 原文要点（原样保留）
> **Inverted section 由 `^` 和 `/` 组成，当之前的 section 渲染为空时（即没提供模板数据），那么由 `^` 和 `/` 组成的部分会被渲染。**

```mustache
{{! 补充：Inverted section }}
<ul>
{{#todoList}}
    <li>{{title}}</li>
{{/todoList}}
</ul>
{{^todoList}}
    <p>暂无待办事项</p>        {{! 当 todoList 为空/null 时渲染这里 }}
{{/todoList}}
```

| 要点 | 说明 |
|---|---|
| 语法 | **由 `^` 和 `/` 组成**（`{{^x}}…{{/x}}`） |
| 触发条件 | **当（对应的）section 渲染为空时**，即**没提供模板数据** |
| 效果 | **该部分会被渲染** |

> [!note] 核心考点
> Inverted section 就是 **"else 分支"**——但它**只能表达"空/不存在"**，不能表达"值等于 X"这类条件（又是"无逻辑"的体现）。
> 典型用途：**空列表提示**（"暂无数据"）、未登录提示等。

**三种语法对照（本篇 2/5/6 的总结）**：

| 语法 | 名称 | 行为 |
|---|---|---|
| `{{variable}}` | 变量 | 输出值（**默认 HTML 转义**） |
| `{{{variable}}}` / `{{&variable}}` | 不转义变量 | 输出原始 HTML |
| `{{#x}}…{{/x}}` | **Section** | 列表 → 遍历；真值 → 渲染；假/空 → 不渲染 |
| `{{^x}}…{{/x}}` | **Inverted Section** | 与上面相反：空/假 → 渲染 |
| `{{! comment }}` | 注释 | 不输出 |
| `{{> partial}}` | 局部模板 | 引入另一个模板（**见第二篇第 3 节的 layout 用法**） |

> [!warning] 易错点
> `{{variable}}` **默认会做 HTML 转义**（`<` → `&lt;`），这能防 XSS；
> 想输出原始 HTML 必须用 **三个大括号 `{{{html}}}`** 或 `{{&html}}`。用错会导致页面显示转义后的标签文本。

### 7 Lambdas

> [!note] 原文要点
> **Lambdas**（内容在抽取中丢失）

> [!note] 补充：Lambda 的作用
> Lambda 是 Mustache **唯一的"逻辑扩展点"**：把一段**可执行函数**放进数据模型，模板引用它时**执行函数**并用返回值渲染。
> ```java
> // 补充：Java 侧提供 lambda
> Map<String, Object> data = new HashMap<>();
> data.put("wrapped", (Mustache.Lambda) (frag, writer) -> {
>     writer.write("<b>" + frag.execute() + "</b>");    // 包裹原始内容
> });
> ```
> ```mustache
> {{! 模板中使用 }}
> {{#wrapped}}这段内容会被加粗{{/wrapped}}
> ```
> | 要点 | 说明 |
> |---|---|
> | 类型 | `Mustache.Lambda`（函数式接口：`execute(Fragment, Writer)`） |
> | 调用方式 | 用 **section 语法** `{{#lambdaName}}…{{/lambdaName}}` 引用 |
> | `frag.execute()` | 获取 section 内**原始渲染结果** |
> | 用途 | 自定义格式化、包装、国际化、延迟计算 |
>
> **注意**：Lambda 让模板具备了"可编程"能力，但它**属于数据模型的一部分**（写在 Java 里），模板本身**依然无逻辑**——这并不违背 Mustache 的设计哲学。

> [!question] 自测
> 1. Mustache 为什么叫"无逻辑"？
> 2. `{{}}` 里可以放什么？
> 3. 使用的三步是什么？模板放哪个目录？
> 4. `{{#x}}` 对 List、布尔、null 分别如何处理？
> 5. Inverted section 的触发条件？
> 6. 如何输出不转义的 HTML？

---

## 第二篇 Guide to Mustache with Spring Boot

> [!tip] 本篇定位
> 讲 **Spring Boot 中如何用 Mustache**：依赖 → 模板文件（含 layout/partial）→ Controller 传 model → 处理默认值缺失。

### 2 Maven Dependency

```xml
<!-- 补充：Spring Boot 的 Mustache starter -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-mustache</artifactId>
</dependency>
<!-- 若要用 Web 能力（Controller） -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

| 要素 | 说明 |
|---|---|
| artifactId | **`spring-boot-starter-mustache`** |
| 版本 | 由 **Spring Boot BOM** 管理，不手写 version |
| 自动配置 | 引入后 Spring Boot 自动装配 `MustacheViewResolver`，**零配置可用** |

> [!warning] 易错点
> 只引 starter 但忘了 `spring-boot-starter-web` → 没有 MVC，Controller 不生效。

### 3 Creating Templates

> [!note] 原文要点（原样保留，逐条）
> **将其存为 `article.html`，保存在 layout 文件夹内。**
> **下面是 `index.html`，它引用上面的 `article.html`（layout 是该层级的一个子文件夹）。**
> **Mustache 默认的 template 文件结尾是 `.mustache`，可通过覆盖一下配置改为 `.html`。**

**① 局部模板（partial / layout）**

```html
<!-- 补充：src/main/resources/templates/layout/article.html -->
<div class="article">
    <h2>{{title}}</h2>
    <p>{{body}}</p>
</div>
```

**② 主模板引用它**

```html
<!-- 补充：src/main/resources/templates/index.html -->
<html>
<body>
    <h1>Articles</h1>
    {{#articles}}
        {{>layout/article}}       <!-- ① 引用上面的 article.html；layout 是该层级的子文件夹 -->
    {{/articles}}
</body>
</html>
```

| 要点 | 说明 |
|---|---|
| 局部模板文件 | **`article.html`**，保存在 **`layout` 文件夹**内 |
| 引用语法 | **`{{>layout/article}}`**（`>` 表示 partial） |
| 路径说明 | **`layout` 是该层级的一个子文件夹**（原文明确）——即相对于 `templates/` 目录 |
| 引用位置 | 本例放在 **`{{#articles}}` section 内** → 对每个 article 渲染一次，且**上下文切换为该 article** |

**③ 修改默认后缀**

> [!note] 核心考点（原文明确）
> **Mustache 默认的 template 文件结尾是 `.mustache`，可通过覆盖以下配置改为 `.html`。**

```properties
# 补充：application.properties
spring.mustache.suffix=.html
```

| 配置项 | 默认值 | 本文改为 |
|---|---|---|
| **`spring.mustache.suffix`** | **`.mustache`** | **`.html`** |

**常用 Mustache 配置（补充）**：

| 配置 | 作用 |
|---|---|
| `spring.mustache.prefix` | 模板前缀（默认 `classpath:/templates/`） |
| `spring.mustache.suffix` | 模板后缀（默认 `.mustache`） |
| `spring.mustache.cache` | 是否缓存（**开发期设 `false` 可热更新**） |
| `spring.mustache.charset` | 编码 |

> [!warning] 易错点
> ① 把后缀改成了 `.html`，但模板文件仍叫 `.mustache` → View 找不到，返回 **404/500**。二者必须一致。
> ② partial 的路径是**相对于 prefix 的相对路径**，写 `{{>/layout/article}}`（带前导斜杠）会找不到。
> ③ 开发期记得 **`spring.mustache.cache=false`**，否则改模板要重启。

### 4 Controller

> [!note] 原文要点（原样保留，逐条）
> **返回一组 article 实例作为填充模板的 model。**
> **测试**（代码在抽取中丢失）

```java
// 补充：Controller
@Controller
public class ArticleController {

    @GetMapping("/")
    public String index(Model model) {
        List<Article> articles = List.of(
                new Article("Mustache 入门", "无逻辑模板引擎"),
                new Article("Spring Boot 集成", "改后缀、用 layout"));

        model.addAttribute("articles", articles);    // ① 返回一组 article 实例作为 model
        return "index";                              // ② 视图名 → templates/index.html
    }
}
```

| 要点 | 说明 |
|---|---|
| Model | **返回一组 article 实例作为填充模板的 model** |
| 返回 | 视图名字符串（`"index"`），由 `MustacheViewResolver` 解析 |
| 注解 | `@Controller`（**不是** `@RestController`——后者返回 JSON 不走视图） |

```java
// 补充：测试
@SpringBootTest
@AutoConfigureMockMvc
public class ArticleControllerTest {
    @Autowired MockMvc mockMvc;

    @Test
    void indexShouldRenderArticles() throws Exception {
        mockMvc.perform(get("/"))
               .andExpect(status().isOk())
               .andExpect(view().name("index"))
               .andExpect(content().string(containsString("Mustache 入门")));
    }
}
```

> [!warning] 易错点
> 用 `@RestController` 会导致返回的字符串被当作 **JSON 响应体**，模板**根本不渲染**——这是 Spring Boot 集成模板引擎的第一号错误。必须用 **`@Controller`**。

### 5 Handling Default Values

> [!note] 原文要点（原样保留，逐条）
> **在上述例子中，如果不提供一个值给模板中任何一个占位符，就会抛出 `MustacheException` 异常："No method or field with name 'variable-name' …"。**
> **为了避免这样的错误，提供一个全局的默认值给这些占位符。**

> [!warning] 易错点（原文明确点名，必考）
> **如果不提供一个值给模板中任何一个占位符，就会抛出 `MustacheException` 异常**
> 异常信息：**`No method or field with name "variable-name" …`**

| 要点 | 说明 |
|---|---|
| 触发条件 | 模板里有占位符 `{{variable-name}}`，但**模型中没有提供对应的值** |
| 异常类型 | **`MustacheException`** |
| 异常消息 | **"No method or field with name 'variable-name' …"** |
| 解决思路 | **提供一个全局的默认值给这些占位符** |

**为什么这是"严格"模式**（补充）：

| 行为 | 说明 |
|---|---|
| 默认行为 | 变量缺失 → **抛异常**（快速失败，避免线上出现空白页面） |
| 与某些引擎对比 | Thymeleaf/Freemarker 缺失变量可能渲染为空或报错，行为不一 |
| Mustache 的选择 | **显式报错**，迫使开发者把数据补全 |

**提供默认值的两种做法**（补充）：

```java
// 补充：做法一 —— 在 Controller 里保证 model 完整（最直观）
model.addAttribute("title", article.getTitle() != null ? article.getTitle() : "");
```

```java
// 补充：做法二 —— 提供一个全局默认值（原文所说"全局的默认值"）
// 通过自定义 MustacheFactory / 或用 Map 兜底：
@Bean
public Mustache.Compiler mustacheCompiler(Mustache.TemplateLoader templateLoader) {
    return Mustache.compiler()
            .withLoader(templateLoader)
            .defaultValue("");     // ← 任何缺失的变量都用 "" 渲染，不再抛异常
}
```

```properties
# 补充：Spring Boot 也提供了对应配置
spring.mustache.servlet.expose-request-attributes=true   # 可选：暴露 request 属性
```

> [!note] 核心考点
> 原文"提供全局默认值"的用意：**让模板对缺失数据具有容错性**，避免因一个字段没传就整页 500。
> 但要注意取舍：**默认值掩盖了数据缺失**（页面显示空白而不报错，问题更难发现）。
> 更好实践：**开发期保持严格（报错便于发现），生产期视情况配置默认值**，并对关键字段在 Java 侧做非空保证。

> [!question] 自测
> 1. Spring Boot 的 Mustache starter 叫什么？
> 2. 默认模板后缀是什么？怎么改成 `.html`？
> 3. 如何引用局部模板？路径怎么写？
> 4. Controller 用什么注解？为什么不能用 `@RestController`？
> 5. **占位符没值时抛什么异常？消息内容是什么？**
> 6. 如何解决？这种方案有什么副作用？

---

### 补充 A Mustache 语法完整速查表

> [!note] 补充
> 两篇语料分散介绍了语法，此处汇总为完整速查表。

| 语法 | 名称 | 行为 |
|---|---|---|
| `{{name}}` | 变量 | 输出值，**HTML 转义** |
| `{{{name}}}` / `{{&name}}` | 原始变量 | 输出值，**不转义** |
| `{{#name}}…{{/name}}` | **Section** | List → 遍历；真值 → 渲染一次；假/空 → 不渲染 |
| `{{^name}}…{{/name}}` | **Inverted Section** | 假/空 → 渲染（else 分支） |
| `{{! comment }}` | 注释 | 忽略不输出 |
| `{{>partial}}` | **局部模板** | 引入另一个模板文件 |
| `{{.}}` | 当前上下文 | 输出当前对象本身（常用于遍历基本类型列表） |
| `{{../parent}}` | 父级上下文 | 在 section 内访问外层属性 |
| `{{>partial}}` 的变体 | — | 部分实现支持 `{{<parent}}{{$block}}…{{/parent}}` 的继承语法 |

**核心 API（原生 Java）**：

| API | 作用 |
|---|---|
| `new DefaultMustacheFactory()` | 创建工厂 |
| `mf.compile("tpl.mustache")` | **编译**（从 classpath 查找） |
| `m.execute(Writer, data)` | **执行**（填数据） |
| `Mustache.compiler().defaultValue("")` | 设置**全局默认值** |
| `Mustache.Lambda` | Lambda 扩展 |
| `Mustache.compiler().withLoader(...)` | 自定义模板加载器 |

**Spring Boot 配置**：

| 配置 | 默认 | 说明 |
|---|---|---|
| `spring.mustache.prefix` | `classpath:/templates/` | 模板目录 |
| **`spring.mustache.suffix`** | **`.mustache`** | **本文改为 `.html`** |
| `spring.mustache.cache` | `true` | 开发期设 `false` |
| `spring.mustache.charset` | `UTF-8` | 编码 |

---

### 补充 B 上下文切换机制

> [!note] 补充
> 这是理解 Section 与 partial 的关键。

```mustache
{{! 补充：上下文切换示例 }}
<h1>{{siteName}}</h1>          {{! 外层上下文 }}
{{#articles}}
    <h2>{{title}}</h2>          {{! 上下文已切换为当前 article }}
    <span>{{../siteName}}</span> {{! 用 ../ 回到外层 }}
    {{>layout/article}}          {{! partial 继承当前（article）上下文 }}
{{/articles}}
```

| 位置 | 上下文对象 |
|---|---|
| 模板顶层 | 传入的 `data`（Map 或 POJO） |
| `{{#articles}}` 内部 | **当前遍历到的 article** |
| `{{^articles}}` 内部 | 外层上下文（无元素） |
| partial（`{{>x}}`）内部 | **继承调用处的上下文** |

> [!warning] 易错点
> **忘了上下文切换**是最常见的错误：在 `{{#articles}}` 里写 `{{articles.title}}` 会取不到（此时上下文已经是 article，应写 `{{title}}`）。
> 需要访问外层时用 **`{{../外层属性}}`**。

---

### 补充 C 与同类模板引擎对比

> [!note] 补充
> 语料未涉及对比，此处为选型复习补全。

| 引擎 | 逻辑能力 | 语法风格 | 与 Mustache 的关键差异 |
|---|---|---|---|
| **Mustache** | **无逻辑** | `{{}}` | **跨语言一致**、极简；逻辑必须前置到 Java |
| Handlebars | 弱逻辑（有 helper） | `{{}}`（Mustache 超集） | 兼容 Mustache，增加了 if/each helper |
| Thymeleaf | **强**（表达式、条件、循环） | HTML 属性 `th:*` | **Spring Boot 官方推荐**；可直接在浏览器预览 |
| FreeMarker | 强 | `${}` + `<#if>` | 功能最全，语法偏老 |
| Velocity | 强 | `$var` / `#if` | 老项目存量多，已式微 |
| JSP | 强（可写 Java） | `<% %>` / EL | 与 Servlet 容器绑定，逐渐淘汰 |
| Pebble | 中等 | `{{}}` | 语法近 Twig，支持继承 |

**选型结论**：

1. 需要**前后端共用同一份模板**（如 SSR + 前端渲染）→ **Mustache**（跨语言是它的独门优势）。
2. **Spring Boot 项目、要功能与生态** → **Thymeleaf**（官方推荐，IDE 支持好）。
3. 想比 Mustache 多一点逻辑但仍保持简洁 → **Handlebars** / **Pebble**。
4. 老项目维护 → FreeMarker / Velocity / JSP。

> [!warning] Mustache 的能力边界
> "无逻辑"意味着：**任何"判断后展示不同内容"的需求都要在 Java 侧预先算好**（如准备好 `hasPermission` 布尔字段）。
> 复杂页面会导致 **Java 侧模型膨胀**——这是选用 Mustache 前必须接受的代价。

> [!info] 记忆锚点
> 建议自己画一张"Mustache 三种语法 + 上下文切换"图：
> `{{变量}}` 输出 / `{{#section}}` 存在则渲染（列表则遍历，上下文切换）/ `{{^inverted}}` 不存在则渲染；partial 用 `{{>路径}}` 继承当前上下文。
> 核心结论：**Mustache 的"无逻辑"不是功能缺失，而是刻意的职责划分——模板只展示，逻辑全在模型里；它换来的是跨语言一致与极低的模板维护成本。**

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. Mustache 的核心特征？为什么叫"无逻辑"？
> 2. 它不支持哪两种语句？如何替代？
> 3. `{{}}` 里可以放什么？查找顺序是什么？
> 4. Java 实现的 groupId/artifactId？
> 5. 原生使用的三步？
> 6. 模板放在哪个目录？编译与执行分别用什么 API？
> 7. `{{#x}}` 对 List / 布尔 / null 的行为差异？
> 8. 遍历时块内的上下文是什么？如何访问外层？
> 9. Inverted section 的语法与触发条件？
> 10. 如何输出不转义的 HTML？
> 11. Lambda 属于模板还是模型？这违背无逻辑原则吗？
> 12. Spring Boot 的 starter 叫什么？
> 13. 默认模板后缀？如何改成 `.html`？
> 14. partial 的引用语法？路径相对什么？
> 15. Controller 用什么注解？用错会怎样？
> 16. **占位符无值时抛什么异常？消息是什么？**
> 17. 提供全局默认值的做法与副作用？
> 18. Mustache 与 Thymeleaf 如何选型？
> 19. 无逻辑带来的最大代价是什么？

## 相关笔记

- [[Mustache]]
- [[模板引擎]]
- **无逻辑模板**
- [[Spring Boot]]
- **局部模板**
- **视图解析**
- **Thymeleaf**
- **FreeMarker**
- **Handlebars**
- **XSS**
- [[MVC]]
- **上下文切换**

