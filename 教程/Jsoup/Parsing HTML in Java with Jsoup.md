---
title: "Parsing HTML in Java with Jsoup"
source: "382eff6ea29a5af6.txt"
author: ""
tags:
  - Java/工具库
  - Java/HTML解析
  - 爬虫
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 一般复习
source_chars: 1222
---

# Parsing HTML in Java with Jsoup

> [!abstract] 全文主线
> 一篇 **Jsoup** 的「最小可用教程」，主线是**一条 HTML 处理的流水线**：
> **Loading（把 HTML 抓进来 → 变成 `Document`） → Filtering（Select / Traverse 定位元素） → Extracting（取属性、文本、HTML） → Modifying（改属性、增删元素） → 输出 HTML**。
> 一句话定位：Jsoup = 能解析**真实世界脏 HTML** 的解析器 + 一套 **jQuery 式选择器** + 一个可写的 **DOM** 树。

> [!warning] 语料说明（先读，避免误解）
> 本文语料是**纯文本大纲**，原文所有**代码片段在抽取过程中丢失**（包括 Maven 坐标、`get()`/`select()` 的完整示例）。
> 因此：凡原文明确提到的行为，按原文写；凡为便于复习而补出的坐标、API 签名、示例代码，一律放在 `> [!note] 补充` 标注的块中，**不与原文混淆**。
> 原文小节编号 `1 → 7`、`5.1/5.2`、`7.1-7.4` 全部保留，未做合并。

> [!tip] 复习建议
> 这篇的考点集中在**四组同名 API 的对称性**：`attr/text/html/outerHtml` 既能**读**（Extracting）也能**写**（Modifying），参数个数不同而已。抓住这条对称线，7 个小节就串成了一张表。

## 目录概览

| 小节 | 主题 | 关键词 |
|---|---|---|
| 1 | Overview | HTML 抽取、开源 Java 类库 |
| 2 | Maven Dependency | `org.jsoup:jsoup` |
| 3 | Jsoup at a Glance | DOM 树、jQuery 式 API |
| 4 | Loading | `get()` / `post()`、`HttpStatusException`、fluent interface |
| 5.1 | Selecting | `select()`、CSS 选择器语法 |
| 5.2 | Traversing | parent / sibling / children 导航、迭代 |
| 6 | Extracting | `attr()` / `text()` / `html()` / `outerHtml()` |
| 7.1 | Setting Attributes and Text/HTML | 同一批方法的 setter 形态 |
| 7.2 | Creating and Appending Elements | `appendChild()` |
| 7.3 | Removing Elements | `remove()` |
| 7.4 | Converting to HTML | Document → HTML 字符串 |

---

## 1. Overview

- **Jsoup** 是一个**开源 Java 类库**，主要用途：**从 HTML 中抽取数据**。
- 除抽取之外，它还允许**操作（manipulate）HTML 并输出 HTML**。

> [!note] 一句话区分「解析」与「抽取」
> 解析（parse）= 把字符串变成结构化的树；抽取（extract）= 从树里读出你要的字段。
> Jsoup 两者都做：先用容错解析器把**不规范 HTML**补成合法树，再让你用选择器取值。这也是它被用于爬虫 / 网页清洗的原因。

> [!note] 补充：同类库定位对比（原文未提，便于选型复习）
> | 库 | 特点 | 适用 |
> |---|---|---|
> | **Jsoup** | 容错解析器 + CSS 选择器 + 可写 DOM + 内置 HTTP | **抓 HTML、清洗、抽取**（最常用） |
> | `org.w3c.dom` / JAXP | 标准 XML DOM | 结构严谨的 XML，遇到脏 HTML 直接报错 |
> | HtmlUnit | 模拟浏览器（执行 JS） | 需要跑 JavaScript 的动态页面 |
> | Selenium | 真实浏览器驱动 | 端到端测试、强交互页面 |
> | Jericho / NekoHTML | 老牌 HTML 解析器 | 历史项目维护 |

## 2. Maven Dependency

> [!warning] 原文此处缺失
> 语料中该小节**只有标题、没有正文与代码块**，Maven 坐标已丢失，不做伪造。

> [!note] 补充：常用坐标（复习用，注意版本号需自行核对）
> ```xml
> <dependency>
>     <groupId>org.jsoup</groupId>
>     <artifactId>jsoup</artifactId>
>     <version>1.17.2</version>
> </dependency>
> ```
> 单 jar、无传递依赖；要求 **Java 8+**（1.14 之后的版本要求 Java 8 及以上，较新版本逐步提高基线）。

## 3. Jsoup at a Glance

核心机制一句话：**Jsoup 构建 HTML 页面，并构建对应的 DOM 结构树**。

| 要点 | 说明 |
|---|---|
| 产物 | 一棵 **DOM 树**，结构**类似浏览器中的 DOM 树** |
| API 风格 | 提供**类似 jQuery** 的方法 |
| 能力覆盖 | `select`（选元素）、`traverse`（遍历）、`manipulate` **text / HTML / attributes**（改文本、改 HTML、改属性）、**add / 删除元素** |

> [!note] 关键心智模型
> 把 `Document` 当作**浏览器的 `document` 对象**：它是树的根，`Element` 是节点，`Elements` 是 `Element` 的集合（`List<Element>` 的实现）。
> 一旦建立了这个映射，**浏览器开发者工具里能做的操作，Jsoup 里基本都能找到对应方法**。

> [!info] 建议复习原图：Jsoup 的 DOM 结构树
> 一句话概括： Jsoup 会把缺失的 `<html>/<body>`、没有闭合的标签自动补全，形成一棵**与浏览器一致的标准树**；
> 核心结论是 **「先有标准树，才有选择器」** —— 脏 HTML 之所以能被 CSS 选择器命中，靠的就是这一步规范化。

## 4. Loading

**加载阶段的定义**：包括 **fetch（抓取）** 和 **parse（解析）** HTML 到 `Document` 对象两步。

① **`get()` 方法是一个 HTTP GET 调用**（连接到 URL，如示例中的 blogUrl）；也可以使用 **`post()` 或其他方法**。

② 如果需要**捕获状态码**（例如 404），需要捕获 **`HttpStatusException`**。

> [!warning] 易错点：不捕获 `HttpStatusException` 会漏掉 404/500
> Jsoup 对非 2xx 响应**不是返回空 Document，而是抛异常**。
> 复习要点：`HttpStatusException` 继承了 `IOException`，所以被宽泛的 `catch (IOException e)` 吃掉后很难排查；应当**单独先 catch 它**，用 `getStatusCode()` 拿状态码。

③ 有时 **connection 需要更多定制**，例如：**user agent、referrer、connection timeout、cookies、post data、headers**。

④ 由于 connection 使用 **fluent interface（流式接口）**，所以可以**链式调用**。

> [!note] 补充：完整加载链路（原文只描述了行为，未给代码）
> ```java
> Document doc = Jsoup.connect("https://example.com/blog")
>         .userAgent("Mozilla/5.0")        // user agent
>         .referrer("https://google.com")  // referrer
>         .timeout(10 * 1000)              // connection timeout（毫秒）
>         .cookie("session", "abc123")     // cookies
>         .header("Accept-Language", "zh") // headers
>         .get();                          // GET；POST 用 .post()
> ```
> 除了网络加载，还有三个常用入口：`Jsoup.parse(String html)`（解析字符串）、`Jsoup.parse(File/InputStream, charset, baseUri)`（解析文件，`baseUri` 很重要，因为它决定**相对链接能否被解析成绝对 URL**）、`Jsoup.parseBodyFragment(...)`（解析片段）。

> [!note] 补充：`connect()` 常用配置项速查
> | 配置 | 方法 | 作用 |
> |---|---|---|
> | UA | `userAgent(String)` | 反爬站点常据此判断爬虫 |
> | 来源页 | `referrer(String)` | 部分站点校验防盗链 |
> | 超时 | `timeout(int millis)` | **必配**，默认 30s 容易拖死批处理 |
> | Cookie | `cookie(name, value)` | 需要登录态时使用 |
> | 请求头 | `header(name, value)` | 任意 Header |
> | 忽略内容类型 | `ignoreContentType(true)` | 返回 `application/json` 等非 HTML 时避免 `UnsupportedMimeTypeException` |
> | 忽略 HTTP 错误 | `ignoreHttpErrors(true)` | 让 404/500 不再抛 `HttpStatusException` |
> | POST 数据 | `data(...)` + `.post()` | 表单提交 |
> | 代理 | `proxy(host, port)` | 走代理抓站 |

---

## 5. Filtering

> [!tip] 本节定位
> Filtering = **在树上定位目标节点**。原文给了两条路：**① 用选择器 `select()`；② 用遍历 `traverse()`**。
> 判据很简单：**有结构特征用选择器，有关系特征用遍历**（例如「某个元素的第三个兄弟节点」用遍历更自然）。

### 5.1 Selecting

- **`select()` 方法接受一个 string 参数**，该参数代表一个 **selector（选择器）**。
- 它使用和 **CSS / JavaScript 相同的查询语法**。

> [!note] 核心考点
> 选择器字符串是**同一套 CSS 语法**，这意味着前端写的 `document.querySelectorAll("...")` 里的选择器**几乎可以原样搬进 Jsoup**，无需学习新语法。这是 Jsoup 相比 DOM4J / XPath 的最大上手优势。

> [!note] 补充：高频选择器清单（复习速查）
> | 选择器 | 含义 | 示例 |
> |---|---|---|
> | `tag` | 按标签名 | `select("a")` 所有链接 |
> | `#id` | 按 id | `select("#logo")` |
> | `.class` | 按 class | `select(".article")` |
> | `[attr]` | 含某属性 | `select("a[href]")` |
> | `[attr=v]` | 属性值等于 | `select("input[type=text]")` |
> | `[attr^=v]` / `[attr$=v]` / `[attr*=v]` | 前缀 / 后缀 / 包含 | `select("a[href^=http]")` |
> | `ancestor descendant` | 后代（空格） | `select("div p")` |
> | `parent > child` | 直接子元素 | `select("ul > li")` |
> | `:nth-child(n)` | 第 n 个子元素 | `select("tr:nth-child(2)")` |
> | `:contains(text)` | 文本包含 | `select("p:contains(Java)")` |
> | `:matches(regex)` | 文本匹配正则 | `select("td:matches(\\d+)")` |
> | `,` | 并集 | `select("h1, h2, h3")` |
>
> 返回类型是 **`Elements`**（实现了 `List<Element>`），所以可以直接 `for-each`、`.first()`、`.get(i)`、`.size()`。
> 也可使用**浏览器 DOM 的方法**（原文明确提到），即 `getElementById()` / `getElementsByTag()` / `getElementsByClass()` 这类 tradicional DOM API 与 `select()` 混用。

### 5.2 Traversing

- **Traversing 意味着通过 DOM 树导航（navigate）**。
- Jsoup 提供的方法存在于三个层次：**`Document`、一组 `Elements`、特定 `Element`**。
- 允许在一个 node 的 **parent（父）、sibling（兄弟）、children（子）** 之间导航。
- 也可以**迭代 `Elements`**。

> [!note] 补充：遍历 API 速查（原文只有描述，未列名）
> | 方向 | 方法 | 说明 |
> |---|---|---|
> | 父 | `parent()` / `parents()` | 上一层 / 所有祖先 |
> | 子 | `children()` / `child(i)` | 仅**元素**子节点 |
> | 兄弟 | `nextElementSibling()` / `previousElementSibling()` | 相邻元素兄弟 |
> | 全部兄弟 | `siblingElements()` | 含自身的所有同级元素 |
> | 首个同级 | `firstElementSibling()` | 常用于表格首列判断 |
> | 根/迭代 | `Elements` 实现 `Iterable` | 可直接 `for (Element e : elements)` |
>
> **易混淆**：`childNodes()` 会把**文本节点**也算进来（含空白换行），而 `children()` 只返回元素。做清洗时优先用 `children()`。

> [!warning] 易错点：Select vs Traverse 的取舍
> - 能写出稳定 CSS 选择器时**优先 `select()`**：代码短、抵抗页面微调能力强。
> - 只有当目标**没有稳定的 class/id**（例如「标题后面那个 table」）时才用遍历——这时用 `nextElementSibling()` 最自然。
> - 反例：用 `children().get(3)` 抓数据非常脆弱，**页面加一个空 `div` 就错位**。

## 6. Extracting

通过上面的方式（5.1 / 5.2）找到 `Element` 后，**可以得到它们的属性、text 值等**。

| 方法 | 返回值 | 说明 |
|---|---|---|
| `attr()` | 该元素的**属性值** | 通常写成 `attr(String attributeKey)` 取值 |
| `text()` | 该元素的 **text 值** | 已去除 HTML 标签的纯文本 |
| `html()` | **inner html** | 元素**内部**的 HTML |
| `outerHtml()` | **outer html** | 包含元素**自身标签**在内的整个 HTML |

> [!note] 关键结论：`html()` 与 `outerHtml()` 只差一个"壳"
> 对 `<p>Hello <b>World</b></p>`：
> - `text()` → `Hello World`
> - `html()` → `Hello <b>World</b>`（**不含 `<p>`**）
> - `outerHtml()` → `<p>Hello <b>World</b></p>`（**含 `<p>`**）
>
> 抽取纯文本内容用 `text()`；想把整块富文本原样搬走（如正文含 `<img>`）用 `html()`；**只有 `outerHtml()` 会把当前标签本身带上**，这是 7.4 输出环节最常用的一个。

> [!note] 补充：抽取时的高频写法
> ```java
> Element link = doc.selectFirst("a.title");
> String href   = link.attr("href");          // 属性
> String absUrl = link.attr("abs:href");      // 需要 baseUri；得到绝对地址
> String title  = link.text();                // 纯文本
> String inner  = link.html();                // 内部 HTML
> String outer  = link.outerHtml();           // 含自身标签
> ```
> `abs:` 前缀（如 `abs:href`、`abs:src`）是 Jsoup 的**内置特殊属性 key**，用于把相对地址按 `baseUri` 解析成绝对地址。

> [!warning] 易错点
> 想拿绝对链接却写成 `attr("href")`，得到的是 `/a/b.html` 这种**相对路径**；必须用 `abs:href`，且**加载时必须传了 baseUri**（见第 4 节补充）。

## 7. Modifying

### 7.1 Setting Attributes and Inner Text/HTML

- 与第 6 节 **Extracting 使用的方法一样**，但由于是**更新**，这些方法**还会接收需要更新的值**（即：同样的 `attr` / `text` / `html` 三兄弟，多传一个 `value` 参数就变成写操作）。

> [!note] 补充：读 / 写方法对照表（本节最值得背的一张表）
> | 抽取（读） | 修改（写） | 效果 |
> |---|---|---|
> | `attr(String key)` | `attr(String key, String value)` | 设置/覆盖属性值 |
> | `text()` | `text(String value)` | **替换全部子内容**（会清掉内部 HTML 标签） |
> | `html()` | `html(String value)` | 替换 inner HTML（**按 HTML 解析**，保留标签） |
> | `outerHtml()` | 无对应 setter | 只读，因为覆盖自身没有意义 |
> | — | `prepend(String)` / `append(String)` | 在内部 HTML **头/尾**追加 |
> | — | `addClass()` / `removeClass()` / `toggleClass()` | class 操作 |
> | — | `removeAttr(String key)` | 删除属性 |

> [!warning] 易错点：`text("...")` 会"吃掉"内部标签
> `element.text(x)` 的语义是**先把内部清空，再放一个文本节点**。如果原本是 `<p>Hello <b>World</b></p>`，执行 `text("Hi")` 后**加粗标签会消失**，变成 `<p>Hi</p>`。想保留结构请用 `html(...)`。

### 7.2 Creating and Appending Elements

为了**新增一个元素**，需要**先创建它**，然后**使用 `appendChild` 将其追加到另一个元素下面**。

> [!note] 补充：两步走——「造」然后「挂」
> ```java
> Element newNode = new Element(Tag.valueOf("a"), "", // ① 创建
>         new Attributes().put("href", "https://example.com"));
> newNode.text("link");
> parent.appendChild(newNode);                        // ② 追加到父元素
> ```
> 追加相关 API：`appendChild(child)` / `prependChild(child)` / `insertChildren(index, ...)` / `before(Node)` / `after(Node)` / `wrap(String html)`（外包一层）。
> **`appendChild` 是"移动语义"**：把已存在的元素 append 到别处，等于把它从原位置**剪走**。

### 7.3 Removing Elements

为了 **remove 元素**，需要**先将其 select**，再**调用 `remove()`**。

> [!note] 补充：删除相关方法
> | 方法 | 作用 |
> |---|---|
> | `remove()` | 从 DOM 中移除该节点（返回自身） |
> | `empty()` | 只清空内部子节点，保留自身标签 |
> | `unwrap()` | 移除自身标签但**保留子节点**（"脱壳"） |
> | `Elements.remove()` | 批量删除选中的一组元素 |
>
> 典型组合：`doc.select("script, style, iframe").remove();` —— 清洗页面的标准一行代码。
> **顺序注意**：必须先 `select` 到对象再删；若对 `Elements` 集合边遍历边删，可能触发 `ConcurrentModificationException`，应先用 `new ArrayList<>(elements)` 拷贝或直接对 `Elements` 调 `remove()`。

### 7.4 Converting the Modified Document to HTML

在**修改完 Document 后**，可通过该方法将其**转换为 HTML 字符串**。

> [!note] 补充：输出时的三个坑
> 1. `Document.toString()` / `Document.html()` 得到的字符串**会自动补全 `<html><head><body>`**，即使原文没有。
> 2. 若只想输出 `<body>` 内部 → 用 `doc.body().html()`；只想输出某个元素 → 用 `element.outerHtml()`。
> 3. `Document.OutputSettings` 可控制格式化：
>    ```java
>    doc.outputSettings()
>       .indentAmount(2)
>       .prettyPrint(true)     // false = 压缩成一行的紧凑 HTML
>       .charset("UTF-8")
>       .escapeMode(Entities.EscapeMode.xhtml); // 控制 & <>
>    ```
>    默认 `prettyPrint(true)`；做 XPath/正则后处理前建议关掉，避免换行干扰匹配。

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> 1. Jsoup 的两个核心用途分别是什么？（抽取数据 / 操作并输出 HTML）
> 2. Jsoup 解析 HTML 后生成的树和什么完全一致？（浏览器中的 DOM 树）
> 3. `get()` 对应哪种 HTTP 方法？想要 POST 该怎么办？
> 4. 想拿到 404 这个状态码，必须捕获哪个异常？它继承了什么异常？
> 5. Connection 采用了什么设计因而支持链式调用？（fluent interface）
> 6. Connection 可定制哪 6 类东西？（user agent、referrer、timeout、cookies、post data、headers）
> 7. `select()` 的参数类型和语法来源？（String 形式的 CSS/JavaScript 选择器）
> 8. Traversing 可以在哪三个层次上进行导航？（Document / Elements / Element）
> 9. `text()` / `html()` / `outerHtml()` 对一个 `<p>` 元素分别返回什么？
> 10. Modifying 时用的方法名和 Extracting 一样，区别在哪？（多一个待更新的 value 参数）
> 11. 新增一个元素的两步是什么？（创建 → `appendChild`）
> 12. 删除一个元素的前置条件是什么？（先 select 到它）
> 13. 加载本地 HTML 文件时为什么要传 baseUri？
> 14. 想保留 `href` 的绝对地址，属性 key 该怎么写？

## 相关笔记

- **Jsoup**
- **HTML**
- **DOM**
- **CSS选择器**
- [[HTTP]]
- [[Maven]]
- **爬虫**
- [[XML]]
- **XPath**
- **网络通信**

