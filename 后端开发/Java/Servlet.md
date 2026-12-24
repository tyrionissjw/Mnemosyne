---
title: "Servlet 与 HTTP 编程实战笔记"
source: "3a247510321132bb.txt"
author: ""
tags:
  - 后端开发
  - Java
  - Servlet
  - JavaWeb
  - HTTP
  - 复习笔记
date: 2026-09-23
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 23270
---

# Servlet 与 HTTP 编程实战笔记

> [!abstract] 全文主线
> 一份围绕 `HttpServlet` 展开的 **JavaWeb 底层实操手册**，共 8 个板块：
> **① Servlet 结构与输出（1~6）** → **② 生命周期与初始化参数（7）** → **③ 表单数据读取（8~10）** → **④ `<<HTTP请求报头>>`（1~6）** → **⑤ `<<服务器的响应>>`（1~5）** → **⑥ `<<HTTP响应报头>>`（1~4）** → **⑦ `<<Cookie管理>>`（1~6）** → **⑧ `<<会话跟踪>>`（1~4）+ 线程安全问答**。
>
> 一句话总纲：**Servlet 的全部工作 = 读请求（请求行 / 请求头 / 表单参数）→ 处理 → 写响应（状态行 / 响应头 / 文档）；在这个主干上再长出「缓存协商（304）、gzip 压缩、Excel 导出、Cookie、Session、URL 重写、线程安全」这些分支。**

> [!warning] 语料缺失与原文笔误（照实标注，不补写、不美化）
> - **语料未编号的「第 0 章」**：正文开头 1~10 条为无标题段落，本笔记按出现顺序编为「一、基础结构」「三、表单数据」等，**原文没有标题**。
> - **编号断点**：`<<服务器的响应>>` 里 **① 之后直接跳到 ③**（缺 ②）；`8、读取表单数据` 里 **出现两个 ④**。
> - **原文笔误（按出现顺序）**：`HttpServlet response`（应为 `HttpServletResponse response`）、`getParamter`（应为 `getParameter`）、`reuqest`、`reuslt`、`wirte`、`IOExcpetion`、`File Not Found`、`getCommnet`、`HttpSessionBindListner`、`If-Modifed-Since` / `If-Unmodifided-Since`、`Content-Dispostion`、`构件合法的WEB页面`（应为「构建」）、`reps.setHeader`（应为 `resp`）、`<servlet>default</servlet-name>`（标签不匹配）。
> - **API 名称存疑**：原文的 `getRequestProtocol()`、`getServletPath`（无括号）在标准 Servlet API 中分别名为 `getProtocol()`、`getServletPath()`，本笔记按原文保留并在此标注。
> - **示例代码不可直接编译**：`GZIPResponse` / `GZipStream` / `TimeWork` 三处代码均有类型或语法问题（详见对应小节的 `[!warning]`），**本笔记原样保留并逐条指出，不做"修正版重写"**。
> - **Excel 示例输出自相矛盾**：公式 `=SUM(B2:E3)` 与给出的「Total = 390」对不上，见 `### 3、构建Excel表格`。

---

## 一、Servlet 的结构与输出（1 ~ 6）

### 1、Servlet 的基本结构

```java
import javax.servlet.*;
import javax.servlet.http.*;

public class TestServlet extends HttpServlet {
    public void doGet(HttpServletRequest request, HttpServlet response)
            throws ServletException, IOException {
    }
    // ... doPost ...
}
```

> [!warning] 原文笔误
> 上面签名里的 **`HttpServlet response` 应为 `HttpServletResponse response`** —— `HttpServlet` 是实现类（你继承的那个），`HttpServletResponse` 才是响应对象接口。原文照抄如下，未改写：
> `public void doGet(HttpServletRequest request, HttpServlet response)`

| 要素 | 说明 |
| --- | --- |
| 继承 | `extends HttpServlet`（`javax.servlet.http` 包） |
| 覆盖 | `doGet` / `doPost`，签名固定为 `(HttpServletRequest, HttpServletResponse)` |
| 抛出 | `ServletException`、`IOException` |
| 注册 | 需在 `web.xml` 中 `<servlet>` + `<servlet-mapping>`（或用 `@WebServlet`） |

### 2、生成纯文本 Servlet

- 直接 `out.println("你好")` 即可，**浏览器会自动补上 html/body 等标签**。
- 适用场景：调试、纯文本接口、CSV/TSV 导出（见 Excel 一节）。

### 3、生成 HTML 的 Servlet：3 个步骤

| 步骤 | 做法 | 关键点 |
| --- | --- | --- |
| ① 告知浏览器即将发送 HTML | `response.setContentType("text/html")` | **必须在 `PrintWriter` 实际返回内容之前设置** |
| ② 修改 `println`，构建合法的 WEB 页面 | `out.println("<html><body>...</body></html>")` | 需自己拼出完整 HTML 结构 |
| ③ 验证并检查生成的 HTML | 用浏览器「查看源代码」或 W3C 校验器 | 检查标签闭合、属性转义 |

> [!note] 为什么报头必须先于正文设置？（原文的三层解释）
> 1. HTTP 响应由 **状态行 → 一个或多个报头 → 一个空行 → 实际文档** 依次构成。
> 2. **报头和状态行的先后次序不重要**：servlet 会**缓冲报头数据**，一次性发送给客户端，所以**即使先设了报头，之后仍可设置状态行**（响应第一行）。
> 3. 但 **servlet 不一定缓冲文档本身**：对较长文档只缓冲部分输出，一旦文档已经开始发送，再设置报头就无效了。
> - 可用 `isCommitted()` 检查缓冲区是否已经发送（原文写作 `isCommited`，标准方法名为 `isCommitted()`）。
> - **最佳方案仍然是：把 `setContentType` 放在 `PrintWriter` 之前**，而不是依赖 `isCommitted()` 判断。

### 4、缺省 Servlet（default servlet）

```xml
<servlet>
    <servlet-name>default</servlet-name>
</servlet>
```

- **作用**：凡是在 `web.xml` 中**找不到匹配 url-pattern** 的请求，就交给缺省 Servlet 处理。
- 静态页面、图片、CSS/JS 都由它发送。
- > [!warning] 原文标签不匹配：原文写作 `<servlet>default</servlet-name>`（开始标签 `<servlet>` 与结束标签 `</servlet-name>` 不配对），正确写法应为 `<servlet-name>default</servlet-name>`。Tomcat 内置缺省 Servlet 的类名是 `org.apache.catalina.servlets.DefaultServlet`。

### 5、直接覆盖 `service()` 的缺点

`service` 的调用过程：**服务器每收到一个对 servlet 的请求，就产生一个新线程调用 `service` 方法**；`service` 检查 HTTP 请求类型（GET/POST/PUT…）并分派到 `doGet`/`doPost`。

直接覆盖 `service(HttpServletRequest, HttpServletResponse)` 仍然可以用 `out.println(...)` 输出响应，但有两个缺点：

| # | 缺点 | 说明 |
| --- | --- | --- |
| a | 不支持其他种类的 HTTP 请求 | 覆盖后只剩你写的那一种分支，`HEAD`/`OPTIONS`/`PUT` 等的分派全部丢失 |
| b | `getLastModified` 不再被调用 | **只有默认的 `service` 会调用 `getLastModified`**（见 `### 5、页面缓存以及 Last-Modified 问题`），覆盖后条件 GET / 304 协商缓存全部失效 |

> [!note] 补充（非原文，按 Servlet 规范）：`HttpServlet.service()` 对 `GET` 会先调用 `getLastModified(req)`，若返回 `-1` 才直接走 `doGet`；返回正数则与 `If-Modified-Since` 比较，可能直接回 304。**这正是"别覆盖 service"的根本原因。**

### 6、GET 与 POST 的编码差异（高频易错）

| 请求方式 | 可用的解码方式 |
| --- | --- |
| `doGet` | **只能** `new String(s.getBytes("ISO-8859-1"), "utf-8")` 手工转码 |
| `doPost` | 既可手工转码，**也可** `request.setCharacterEncoding("utf-8")` |

> [!warning] 关键约束：`setCharacterEncoding` 必须在第一次 `getParameter` 之前调用
> - 原文：**在使用 `setCharacterEncoding` 设置请求参数的编码前，不能调用 `getParameter("xx")` 取一部分请求参数**。
> - 原因：**执行第一次 `getParameter` 时会按当前编码一次性解析所有提交内容**；若此前未设定编码，就用默认编码 **ISO-8859-1** 解析，之后再设编码已经无效。
> - 对 **GET 请求**：请求内容在 URL 中，**一开始就已经按容器默认编码（Tomcat 8 前默认 ISO-8859-1）解析完成**，因此 **`setCharacterEncoding` 对 GET 无效**（要靠 `URIEncoding` / `useBodyEncodingForURI` 或手工转码）。
> - 实践写法：`doPost` 中先 `setCharacterEncoding`，再 `doGet(...)`；`doGet` 内部对参数做手工转码（原文建议"在 doPost 中按请求类型决定不同的解码方法"）。

> [!warning] 原文笔误与代码问题
> - 原文 `getParamter("xx")` → 应为 `getParameter("xx")`。
> - 原文写 `new String(s.getBytes('xxx'), "xxx")` —— **Java 里单引号是 `char` 字面量**，`getBytes(String)` 只接受字符串；正确写法是 `new String(s.getBytes("ISO-8859-1"), "UTF-8")`。

---

## 二、Servlet 的生命周期（7）

### 7.1 实例与线程模型

- **服务器只创建每个 Servlet 的单一实例**；每个用户请求都会**创建一个新线程**来调用它（单例多线程）。
- 这直接决定了后面「线程安全」一节的 7 条规则。

### 7.2 `init()` 与首次创建时机

`servlet` 首次创建（载入内存）时调用 `init()`，首次创建时间有两类：

| 时机 | 配置 |
| --- | --- |
| a. 首次调用该 Servlet 的 URL 时（**默认方式**，懒加载） | 无额外配置 |
| b. 服务器启动后直接加载 | `web.xml` 中配置 `<load-on-startup>` |

### 7.3 在 `web.xml` 中配置初始化参数

在 `<servlet>` 元素的 `<load-on-startup>` **之前**加入：

```xml
<init-param>
    <param-name>...</param-name>
    <param-value>...</param-value>
</init-param>
```

### 7.4 覆盖哪个 `init`？（易错点）

父类中两个 `init` 方法：

```java
public void init(ServletConfig config) throws ServletException {
    this.config = config;
    this.init();
}
public void init() throws ServletException {
}
```

> [!note] 结论（原文明确给出）
> 实现 servlet 时**应覆盖无参的 `init()`**，而**不是** `init(ServletConfig config)`。
> 若一定要覆盖 `init(ServletConfig config)`，**必须在方法里先调用 `super.init(config)`**，否则 `this.config` 不会被赋值，`getServletConfig()` 返回 `null`、`getInitParameter` 全部失效。

### 7.5 `ServletConfig` → `ServletContext`

```
ServletConfig -----config.getServletContext()------> ServletContext
      |                                                    |
this.getServletConfig()            this.getServletContext() / request.getSession().getServletContext()
```

两条获取 `ServletContext` 的路径：
1. `this.getServletConfig().getServletContext()`
2. `this.getServletContext()` 或 `request.getSession().getServletContext()`

### 7.6 获取初始化参数的四套 API（**四者返回结果相同**）

| 用途 | Servlet | ServletConfig | ServletContext | FilterConfig |
| --- | --- | --- | --- | --- |
| 返回**所有参数名** | `Enumeration getInitParameterNames()` | 同名 | 同名 | 同名 |
| 返回**指定参数值** | `String getInitParameter(String)` | 同名 | 同名 | 同名 |

> [!info] 区分作用域
> - `ServletConfig` 的参数 = 该 servlet 自己的 `<init-param>`。
> - `ServletContext` 的参数 = 全 web 应用共享的 `<context-param>`。
> - 原文说"四者返回的都相同"，是指**方法签名与调用方式一致**；实际取到的内容取决于你从哪个对象上调用。

---

## 三、在 Servlet 中读取表单数据（8）、参数异常（9）、HTML 转义（10）

### 8.1 GET 请求的 URL 编码规则

浏览器发送 GET 请求时会对字符编码：

| 字符类型 | 编码结果 |
| --- | --- |
| 字母数字 | 不变 |
| 空格 | 转换为加号 `+` |
| 其他字符 | 转换成 `%xx`，`xx` 是该字符 ASCII 码的**十六进制**表示 |

### 8.2 查找请求参数（**大小写敏感**）

| 场景 | API | 说明 |
| --- | --- | --- |
| 按名称查单个值 | `String request.getParameter("xxx")` | 多值参数只回第一个 |
| 按名称查多个值（复选框） | `String[] request.getParameterValues("xxx")` | **若用单一查找方式，只能选出复选框中首次出现的值** |
| 获取参数名（**不保证顺序**） | `Enumeration request.getParameterNames()` | |
| 参数名 → 值 的映射 | `Map request.getParameterMap()` | 键=参数名，值=参数值数组 |

**获取参数名的典型场景（原文给出两条）**：
1. **名称本身携带语义**：如 `row-1-col-3-value`，系统据此知道如何处理该参数；甚至可以把参数名当作数据库列名，构建 UPDATE 语句。
2. **白名单 + 透传**：服务器只查找几个特定名称，其余名称直接传给下游应用。

### 8.3 表单提交路径使用相对 URL

- **默认 WEB 应用（ROOT）** 中：用相对 URL，表单放在任何位置都能用，迁移到别的服务器也不用改。
- **自定义 WEB 应用**中：提交路径中**包含 WEB 应用前缀**即可同样获得可移植性。
- **不要用绝对路径**（`http://host/...`），否则迁移应用必须改地址。

### 8.4 request 的 7 种 `getXxx()` 方法（路径相关）

| 方法 | 返回值 / 说明 |
| --- | --- |
| `getPathInfo()` | 若映射为 `/st/*`，URL `.../st/a` → 返回 `/a`；URL 为 `.../st` → 返回 `null` |
| `getPathTranslated()` | 返回 servlet 映射路径与查询字符串之间的地址，并**翻译成真实路径**；若中间没有路径，或 web 应用**从 war 文件运行**无法得到真实路径，则返回 `null` |
| `getServletPath()` | 只返回 `/st`，**不包含额外路径 `/a`，也不包含查询参数**；若映射为 `/*`，该方法返回 `null`（原文写作 `getServletPath`，无括号） |
| `getRealPath(String path)` | 返回 **根目录 + 该 path**；**在 request 中已不建议使用**，应改用 `ServletContext.getRealPath()` |
| `getContextPath()` | 返回 web 应用名，形如 `/xxxx`；**默认应用（ROOT）时返回空串** |
| `getQueryString()` | 返回 URL 后的请求参数；**没有请求参数返回 `null`** |
| `getRequestURI()` | （见 `<<HTTP请求报头>>` 第 3 点）主机端口之后、表单数据之前的部分 |

> [!warning] 原文 `getContextPath()` 写的是「返回 `" "`」（引号内一个空格）。按 Servlet 规范，**ROOT 应用返回的是空字符串 `""`**，不是空格串。此处照实标注。

### 8.5 读取原始表单数据 / 上传文件

- 使用 **`request.getReader()`** 或 **`request.getInputStream()`** 读取原始表单数据，再做上载文件的分析。
- 二者**互斥**：调用过其中一个，另一个通常不可用（`getReader` 之后 `getInputStream` 会抛 `IllegalStateException`，反之亦然）。

### 9、请求参数的三种异常情况（必须防御）

| 情况 | `getParameter("xxx")` 返回 |
| --- | --- |
| ① 表单中**没有**该名称的参数 | `null` |
| ② 参数字段**为空** | `""`（用 `equals("")` 或 `length() == 0` 判断） |
| ③ 只有空格 | `"   "` —— 大多数情况下空格应视为**缺失数据**，需 `trim()` |

标准防御写法（原文给出）：

```java
String param = request.getParameter("xxx");
if (param == null || param.trim().equals("")) {
    // 缺失处理
} else {
    // 正常处理
}
```

> [!warning] 注意 `null` 与 `""` 不是一回事
> `getParameter` 返回 `null` 表示**参数根本没提交**；返回 `""` 表示**提交了但为空**。先判 `null` 再判空串，否则 `param.trim()` 会 NPE。

### 10、HTML 特殊字符转义

在 servlet 输出 HTML 时，以下 4 个字符必须替换：

| 想显示的字符 | 输出时必须写 |
| --- | --- |
| `<` | `&lt;` |
| `>` | `&gt;` |
| `"` | `&quot;` |
| `&` | `&amp;` |

> [!note] 这一步就是 XSS 防护的最原始形态。今天更推荐用 `StringEscapeUtils.escapeHtml4()`（[[Commons-Lang]]）或模板引擎的自动转义，而不是手写替换。参见 [[JSP]] 中关于 EL 与输出转义的部分。

---

## 四、`<<HTTP请求报头>>`

### 1、读取请求报头

```
GET url HTTP/1.1
Host: ...
Header1: ...
Header2: ..
...
(Blank Line)
queryString(Post才有)
```

- API：`request.getHeader("xx")` —— **有该报头返回 `String`，否则返回 `null`**。
- **HTTP/1.0** 中所有报头都是可选的；**HTTP/1.1** 中**只有 `Host` 是必须的**。
- 因此 **得到请求报头后必须判 `null`**。
- **报头名称对大小写不敏感**。

### 2、专用访问方法（对特殊报头）

| # | 方法 | 对应报头 / 作用 |
| --- | --- | --- |
| ① | `getCookies()` | 返回 `Cookie` 报头的内容（无 cookie 时返回 `null`） |
| ② | `getAuthType()` / `getRemoteUser()` | 拆分 `Authorization` 报头成各个部分 |
| ③ | `int getContentLength()` | `Content-Length` 报头的值 |
| ④ | `String getContentType()` | `Content-Type` 报头的值 |
| ⑤ | `getDateHeader()` / `getIntHeader()` | 读取指定报头并**分别转换成 Date / int** |
| ⑥ | `Enumeration getHeaderNames()` | 返回**所有报头的名称** |
| ⑦ | `Enumeration getHeaders()` | 返回某报头**每次出现对应的值**（有些报头会出现多次） |

### 3、获取请求行自身信息（第一行）

以 `GET /servlet/Search?a=b HTTP/1.1` 为例：

| 方法 | 返回 |
| --- | --- |
| `getMethod()` | `GET` / `POST` / 其他 |
| `getRequestURI()` | 主机和端口之后、**表单数据（`a=b`）之前**的部分 |
| `getQueryString()` | 表单数据（即 `a=b`） |
| `getRequestProtocol()` | 请求行第三部分：`HTTP/1.0` 或 `HTTP/1.1` |

> [!warning] API 名称存疑：标准 `HttpServletRequest` 里的方法是 **`getProtocol()`**，原文写作 `getRequestProtocol()`。本笔记按原文保留，实际编码请用 `getProtocol()`。

### 4、9 种请求报头详解

| 报头 | 含义与 Servlet 用法 |
| --- | --- |
| `Accept` | 浏览器能处理的 **MIME 类型**。能以多种形式返回资源的 servlet 可据此选择格式 —— 例：检查是否含 `image/png`，命中就用 PNG（PNG 压缩优于 GIF，但并非所有浏览器都支持） |
| `Accept-Charset` | 浏览器可以使用的字符集 |
| `Accept-Encoding` | 客户端能处理的**编码类型**。服务器可任选一种所列格式压缩页面（降低传输时间），同时必须发送 `Content-Encoding` 响应报头说明编码方式 |
| `Accept-Language` | 客户端首选语言 |
| `Authorization` | 访问密码保护页面时，客户用此报头标识身份 |
| `Connection` | 标明客户是否能处理**持续性 HTTP 连接**（单 socket 读多个文件，省去多次连接协商开销） |
| `Content-Length` | **仅用于 POST**，指定 POST 数据大小；用 `request.getContentLength()` 取值 |
| `Host` | HTTP/1.1 中客户端必须指定，标明原始 URL 中的**主机名和端口号** |
| `If-Modified-Since` | "仅当文档比我缓存的版本新时才传送" —— 用于 **GET** 的条件请求 |
| `If-Unmodified-Since` | 与上面相反："仅当文档比指定日期**旧**时操作才继续" —— 用于 **PUT** |
| `Referer` | 标明引用页 URL（从页面 1 点链接到页面 2，则请求页面 2 时带页面 1 的 URL） |

> [!warning] 两处原文笔误
> - 原文多次写 **`If-Modifed-Since`**（少一个 `i`），正确拼写为 `If-Modified-Since`。
> - 原文写 **`If-Unmodifided-Since`**，正确拼写为 `If-Unmodified-Since`。
>
> 另外**原文解释与通用语义略有出入**：`If-Unmodified-Since` 的标准语义是"仅当资源自该时间以来**未被修改**才执行操作"，与原文"仅当文档比指定日期要旧"方向一致但表述不精确，此处照实标注。

> [!note] `Accept-Encoding` vs `Content-Type`（原文特别强调的易错点）
> `Accept-Encoding` 说的是**传输过程中的压缩编码**（gzip 等），**完全不同于实际文档的 MIME 类型**（由 `Content-Type` 指出）。若用了浏览器不理解的编码类型，页面将无法显示。压完必须回 `Content-Encoding: gzip`。这一对报头正是后面 `### 6、发送压缩Web页面` 的理论基础。

> [!note] 持续性连接对 servlet 的影响（原文要点）
> - HTTP/1.1 中持续性连接是**默认选项**；HTTP/1.0 中用 `Keep-Alive` 表示。
> - **每个 HTTP 请求都会产生一个线程调用 servlet，不管该请求是否属于某个持续性连接。**
> - 服务器**只在读完 HTTP 请求之后**才调用 servlet —— 意味着 servlet 需要与服务器协调来处理持续性连接（例如必须给出 `Content-Length`）。

### 5、页面缓存与 `Last-Modified`（304 协商缓存）

#### 服务器端逻辑（原文情况 a/b/c）

| 情况 | 条件 | 行为 |
| --- | --- | --- |
| a | `getLastModified` 返回**负数**（未覆盖时默认 -1） | **总是**调用 `doGet` 给予响应 |
| b | 返回**正数**，且 **没有** `If-Modified-Since` 报头（通常是**首次访问**），或该报头时间**早于** `getLastModified` 返回值 | 用 `doGet` 响应，并在响应报头中加上由 `getLastModified` 返回值生成的 **`Last-Modified`** |
| c | 返回**正数**，且 `If-Modified-Since` **晚于或等于** `getLastModified` 返回值 | **不调用 `doGet`**，直接返回 **304**，让浏览器用缓存 |

> [!note] 原文结论：**服务器不需要自己处理 `If-Modified-Since` 报头**，取而代之应实现 `getLastModified` 方法，让系统自动处理修改日期。

#### 浏览器端逻辑（原文情况 a/b/c）

| 情况 | 行为 |
| --- | --- |
| a | 响应报头中**没有** `Last-Modified`，或第一次访问 → 以后每次都向服务器发请求并等待页面传送，从中取响应报头 |
| b | 响应报头中**有** `Last-Modified` → 浏览器**储存其值**，供下次作为 `If-Modified-Since` 请求报头使用 |
| c | 响应为 **304** → 浏览器使用缓存 |

#### 实现

```java
public long getLastModified(HttpServletRequest request) {
    return dataModified.getTime();
}
```

> [!warning] 原文笔误：正文写的是 `getLastModified(reuqest)`（`reuqest` 拼写错误），应为 `request`。
> 另外：覆盖这个方法**只在保留默认 `service()` 时才有意义** —— 回到 `### 5、直接覆盖 service() 的缺点` 的第 b 条。

### 6、发送压缩 Web 页面（gzip）

**判断条件**（原文给出完整表达式）：

```java
request.getHeader("Accept-Encoding") != null &&
request.getHeader("Accept-Encoding").indexOf("gzip") != -1
```

**Servlet 中的做法**：

```java
PrintWriter out = new PrintWriter(new GZIPOutputStream(response.getOutputStream()));
response.setHeader("Content-Encoding", "gzip");
out.close(); // 对于gzip，需要显式关闭流，其余不需要
```

- 取舍原则：**服务器端压缩时间 + 客户端解压时间，一般仍小于下载上节省的时间**，所以 gzip 值得做。
- **gzip 必须显式关闭流**（否则压缩尾部写不出去），普通输出不需要。

**对 JSP（及 Servlet）统一使用过滤器**：在 `doFilter` 中把 response 替换为 `GZIPResponse`（继承自 `HttpServletResponseWrapper`），自己覆盖 `getOutputStream()` 和 `getWriter()`。

```java
// 过滤器部分代码
if (isSupportGZIP(request)) {
    GZIPResponse zip = new GZIPResponse(response);
    response.setHeader("Content-Encoding", "gzip");
    chain.doFilter(request, zip);
    zip.flush();
}
```

```java
// GZIPResponse 类（原文照抄）
public class GZIPResponse extends HttpServletResponseWrapper {
    private GZipStream stream;
    private PrintWriter writer;

    public GZIPResponse(HttpServletResponse response) {
        super(response);
        stream = new GZIPOutputStream(response.getOutputStream());
    }
    @Override
    public ServletOutputStream getOutputStream() throws IOException {
        return stream;
    }
    @Override
    public PrintWriter getWriter() throws IOException {
        if (writer == null) {
            writer = new PrintWriter(new OutputStreamWriter(getOutputStream(), getCharacterEncoding()));
            return writer;
        }
    }
    public void flush() throws IOException {
        if (writer != null)
            writer.flush();
        stream.finish();
    }
}
```

```java
// GZipStream 类（原文照抄）
public class GZipStream extends ServletOutputStream {
    private GZipOutputStream zip;

    public GZipStream(OutputStream out) {
        zip = new GZipOutputStream(out);
    }

    @Override
    public void flush() throws IOException { zip.flush(); }
    @Override
    // 一些 wirte(byte[] b)、write(byte[] b, int begin, int end) 等方法的覆盖，都使用 zip.write... 实现
    @Override
    public void finish() throws IOException { zip.finish(); }
    @Override
    public void close() .. { zip.close(); }
}
```

> [!warning] 上述示例代码的问题（照实标注，未改写原文）
> 1. **类型不匹配**：`GZIPResponse` 构造里写 `stream = new GZIPOutputStream(...)`，但 `stream` 声明类型是 `GZipStream`。按设计应为 `stream = new GZipStream(response.getOutputStream())`。
> 2. **类名不存在**：`GZipStream` 里写 `private GZipOutputStream zip;` —— JDK 里的类是 **`GZIPOutputStream`**，没有 `GZipOutputStream`。
> 3. **编译错误**：`getWriter()` 中 `if (writer == null) { ... return writer; }` **之后没有 return 语句**，方法声明返回 `PrintWriter` 却存在无返回值的路径。
> 4. **拼写**：`wirte` 应为 `write`；`public void close() .. {` 中的 `..` 非合法语法（缺 `throws IOException`）。
> 5. `ServletOutputStream` 在 Servlet 3.1+ 还需实现 `isReady()` / `setWriteListener(WriteListener)` 两个抽象方法，原文未涉及。
> 6. 过滤器中 **`zip.flush()` 之后通常还需要 `zip.close()`**，否则 gzip trailer 可能丢失；原文只写了 `flush()`。

> [!info] 与 [[Ehcache_Web_Cache_User_Guide]] 的联系
> Ehcache Web 模块的 `SimpleCachingHeadersPageCachingFilter` / gzip 处理同样依赖 `Accept-Encoding` + `Content-Encoding` + `Vary` 这一组报头，本文是那套机制的底层基础。

---

## 五、`<<服务器的响应>>`

### 1、响应的构成

```
HTTP/1.1  200 OK          ← 状态行
Content-Type: text/html
Header1: ...
...
HeaderN: ...
                          ← 空行
<!DOCTYPE ...>
<html>
<head> ... </head>
<body>
...
</body></html>
```

- **大多数响应含文档，但也有不含的**：对 **HEAD** 请求的响应就不应包含文档。
- 大部分状态码用于表明**失败或重定向**，因而要么不含文档，要么只含一段简短的错误信息文档。

### 2、设置状态代码

**默认状态码是 200**，一般 servlet 根本不需要指定。需要时用三种方式：

| #（原文编号） | 方式 | 说明 |
| --- | --- | --- |
| ① | `response.setStatus(int code)` | 设置任意状态代码；**必须在用 `PrintWriter` 返回任何内容之前调用**；**不抛 `IOException`** |
| ③ | `response.sendRedirect(String url)` | 设置 **302**；**抛出 `IOException`**；URL 可绝对可相对 |
| ④ | `response.sendError(String message)` | 设置 **404** |

> [!warning] 原文编号跳号：① 之后直接是 ③，**缺 ②**。本笔记保留原文编号，不重新编号。

**状态码常量的命名规则（原文要点）**：
- 不要用魔法数字，用 `HttpServletResponse` 中定义的常量。
- 常量名来自标准 HTTP/1.1 消息：**全部大写 + `SC_` 前缀 + 空格转下划线**。
- 例：404 = `Not Found` → **`SC_NOT_FOUND`**。

```java
response.setHeader("Location", "/JavaWeb_HttpServletResponse_Study_20140615/index.jsp");
response.setStatus(302);
```

> [!warning] 原文笔误与措辞
> - `IOExcpetion` → 应为 `IOException`。
> - 原文写"而是 Response 中定义的常量"，严格说是 **`HttpServletResponse`** 接口中定义的常量。
> - **设置代码并不意味着省略文档**：绝大多数服务器会自动为 404 生成一小段 `File Not Found` 消息，servlet 可以对这个响应进行定制（`web.xml` 的 `<error-page>`）。

### 3、`sendRedirect` 为什么还需要 servlet？（原文 ⑤ 的三点理由）

既然最终结果由**另一个网站**生成，而不是调用 `sendRedirect` 的 servlet，那还要这个 servlet 干什么？

| # | 作用 |
| --- | --- |
| a | **计算目的地**：若预先知道 URL 就用超链接；不知道（需运行时计算）才需要重定向 |
| b | **跟踪用户行为** |
| c | **执行边界效应** |

`sendRedirect(url)` 等价于：

```java
resp.setStatus(resp.SC_MOVED_TEMPORARILY);
reps.setHeader("Location", url);   // 原文写作 reps
```

**比起手动写这两句，`sendRedirect` 有两个优点**：
1. **自动构建含该链接的页面**，引导那些不能自动跟随重定向的老版本浏览器。
2. **能处理相对 URL**，自动转换成对应的绝对 URL。

> [!warning] 原文笔误：`reps.setHeader` 应为 `resp.setHeader`（正文这一段的变量名前后不一致，同时出现 `resp.` 与 `reps.`）。
>
> [!note] 与 [[JSP]] 的对照：`<jsp:forward>` 是**服务器内部转发**（一次请求，`request` 属性保留，地址栏不变），`sendRedirect` 是**客户端重定向**（两次请求，`request` 属性丢失，地址栏变化，无法访问 `WEB-INF`）。

---

## 六、`<<HTTP响应报头>>`

### 1、设置响应报头的方法

| 方法 | 用途 |
| --- | --- |
| `setHeader(String headerName, String headerValue)` | 通用设置 |
| `setIntHeader(String header, int headerValue)` | 专用于**整数**报头 |
| `setDateHeader(String header, long millis)` | 专用于**日期**报头 |
| `addHeader` / `addIntHeader` / `addDateHeader` | **追加**而非替换同名报头（如 `Accept`、`Cookie` 这类可多次出现的） |
| `containsHeader(String)` | 检查是否已设定特定报头 |

- HTTP 允许同名报头出现多次；想**加入**而不是**替换**时用 `addXxx`。
- **响应报头对大小写不敏感**。

**常用报头的专用方法**：

```java
setContentType(String mimeType)
setContentLength(int length)
addCookie(Cookie c)
sendRedirect(String url)   // 状态码设为 302，同时设置 Location 报头
```

### 2、9 种响应报头

> [!note] 前置检查：一些旧浏览器只支持 HTTP/1.0，使用 HTTP/1.1 响应报头前，需用 `request.getRequestProtocol()`（标准名 `getProtocol()`）检查版本。

| 报头 | 说明与用法 |
| --- | --- |
| `Allow` | 服务器支持的请求方法（GET/POST 等）。**405**（该资源不允许使用此请求方法）响应需要它；收到 **OPTIONS** 请求时，默认 `service` 会自动生成 |
| `Cache-Control` | 告诉客户端什么情况下可缓存文档 |
| `Connection` | 值为 `close` 时指示浏览器**不使用**持续性连接 |
| `Content-Disposition` | 要求浏览器询问用户是否把响应存为磁盘文件：`Content-Disposition: attachment; filename=xxx.后缀`（`attachment` 弹下载框，`inline` 在线打开） |
| `Content-Encoding` | 页面传输中的编码方式；浏览器应先**逆向编码**再处理文档 |
| `Content-Length` | 响应字节数；**仅当浏览器使用持续性连接时才需要** |
| `Content-Type` | 响应文档的 MIME 类型，还可指定字符编码（**默认 ISO-8859-1**） |
| `Expires` | 内容过期时间，过期后不再使用缓存 |
| `Refresh` | 浏览器应在多少**秒**后重新请求页面 |

**禁用缓存的写法（原文给出）**：

```java
resp.setHeader("Cache-Control", "no-cache");
resp.setHeader("Pragma", "no-cache");        // 老版本浏览器
resp.setDateHeader("Expires", -10);          // 对不缓存的设置，不要用 0，旧浏览器不支持
```

> [!warning] 原文笔误：`Content-Dispostion` → 应为 **`Content-Disposition`**。
> `Expires` 用 **-10**（过去时间）而不是 0，是原文强调的细节 —— 0 会被部分旧浏览器解释为"1970 年"以外的情况而失效。

**`Refresh` 的两种用法**：

```java
resp.setIntHeader("Refresh", 30);                      // 30 秒后重新载入当前页
resp.setIntHeader("Refresh", "5; URL=http://xxx");     // 原文写法，见下方 warning
```

- `Refresh` **不规定持续更新**，只指定**下一次**更新在什么时候；因此**必须在所有后续响应中不断提供 `Refresh`**。
- 用途：使 servlet **快速返回局部内容**（配合后台线程，见下一节）；也可在载入实际页面前先显示引导图像/信息。
- 一般在 HTML 的 `<head>` 里放 `<meta http-equiv="refresh" content="5;http://xx">` 来**间接**设置，而不是作为显式的服务器报头。

> [!warning] 原文笔误：`resp.setIntHeader("Refresh", "5; URL=http://xxx")` —— `setIntHeader` 第二个参数是 `int`，这里传的是字符串，应为 **`resp.setHeader("Refresh", "5; URL=http://xxx")`**。

> [!note] `Content-Length` 与持续性连接的关系（原文要点）
> 持续性连接**需要使用 `Content-Length` 报头**；因此 servlet 一般**不必显式使用 `Connection` 报头**。若不使用持续性连接，则可以省略 `Content-Length`。

### 3、构建 Excel 表格（制表符分隔法）

**Excel 至少接收 3 种不同格式的输出**：① 用制表符分隔的数据；② HTML 表格；③ 本地二进制格式。

```java
resp.setContentType("application/vnd.ms-excel");
PrintWriter out = response.getWriter();
out.println("\tQ1\tQ2\tQ3\tQ4\tTotal");
out.println("Apples\t78\t78\t78\t78\t=SUM(B2:E2)");
out.println("Orange\t78\t78\t78\t78\t=SUM(B2:E3)");
```

原文给出的输出格式：

```
        Q1    Q2    Q3    Q4     Q5   Total
Apples  78    78    78    78     78    390
Orange  78    78    78    78     78    390
```

- 访问该 Servlet 后**会弹出下载/在线打开 Excel 的提示框**，且 **Excel 的文件名为该 Servlet 的名称**。
- 优点：可以使用 **Excel 内建的公式**（原文写作"共识"，应为"公式"）。

> [!warning] Excel 示例自相矛盾（照实标注，不修正）
> 1. **列数不一致**：代码打印的表头是 `Q1 Q2 Q3 Q4 Total`（5 列，首列为空），但给出的输出表格是 `Q1 Q2 Q3 Q4 Q5 Total`（6 列）。
> 2. **`=SUM(B2:E3)` 与 Total = 390 对不上**：第二行公式若真为 `B2:E3`（跨两行 8 个单元格），结果应为 `78 × 8 = 624`，而原文给出 390（`78 × 5`）。按 390 推断，第二行公式应为 `=SUM(B3:E3)`。
> 3. 行号对应关系：代码第 1 行是表头（Excel 第 1 行），`Apples` 是第 2 行 → `=SUM(B2:E2)` 正确；`Orange` 是第 3 行 → 应为 `=SUM(B3:E3)`。
>
> 这个例子本身说明了一件事：**用制表符分隔导出时，公式里的行号必须跟着打印顺序走，最容易错位。**

### 4、Servlet 的状态持续与页面自动加载（后台线程 + Refresh）

对于耗时计算，**先算完再返回是不合理的**。需要三样能力：

| 需要 | 方案（原文） |
| --- | --- |
| a. **跨请求存储数据** | 不专属任何客户 → 存在 **servlet 的字段**（实例变量）中；专属用户 → 存在 **session** 中；其他 servlet/jsp 也要用 → 存在 **ServletContext** 中 |
| b. **响应发出后继续运算** | **启动一个线程**。系统为应答请求启动的线程在响应完成后自动结束，但你的计算线程会继续保持 —— **必须把计算线程优先级设为一个较低的值** |
| c. **结果就绪后让浏览器拿到** | 浏览器不维持与服务器的长连接，所以应**指示浏览器主动请求更新** —— 用 **`Refresh` 报头** |

```java
// 耗时的任务（原文照抄）
public class TimeWork implements Runnable {
    private List result;

    public TimeWork() {
        // 是否在后台运行
        if (runInBackground) {
            Thread t = new Thread(this);
            t.setPriority(Thread.MIN_PRIORITY);
            t.start();
        } else {
            run();
        }
    }

    public void run() {
        for (int i = 0; i < numPrimes; i++) {
            ...
            // 并发控制
            synchronized (this) {
                result.add(...);
            }
        }
    }

    public synchronized Object getResult() {
    }

    public synchronized boolean isDone() {
    }
}
```

```java
// Servlet（原文照抄）
public class MyServlet extends HttpServlet {
    // 储存计算结果
    private List result;

    public void doGet ... {
        Object reuslt = ...
        // 第一次运行
        if (result == null) {
            TimeWork t = new TimeWork();
            synchronized (result) {
                result.add(t.getResult());
            }
        }
        // 没有得到最终结果
        if (!isLastResult()) {
            response.setIntHeader("Refresh", 5);
        }
        response.setContentType("text/html; charset=utf-8");
        PrintWriter out = response.getWriter();
        if (isLastResult)
            out.println("<b>搜索完毕。</b>");
        else
            out.println("<b>继续寻找 " + numPrimesRemaining + " 个......</b>");
    }
}
```

- **共享数据 `result` 放在 servlet 的实例变量中**：因此 servlet 可以在浏览器重新载入页面的同时访问正在进行的运算，并能保持**最近 N 个请求结果的列表**；若新请求（别的浏览器端）指定了与最近请求相同的参数，则**立即返回**。

> [!warning] 上述示例代码的问题（照实标注）
> 1. **逻辑矛盾 / NPE**：`if (result == null)` 分支内部却执行 `synchronized (result) { result.add(...) }` —— `result` 为 `null` 时必然抛 `NullPointerException`。从上下文推断应是"第一次运行时创建 `result` 并启动 `TimeWork`"。
> 2. `Object reuslt` → 拼写错误，应为 `result`。
> 3. `getResult()` 声明返回 `Object` 但**方法体为空**，无 return。
> 4. `runInBackground`、`numPrimes`、`numPrimesRemaining`、`isLastResult()` 在原文中**均未定义**，属于伪代码。
> 5. **线程安全提醒**：`private List result` 是实例变量，被所有请求线程共享 —— 这正是下一节「线程安全」要处理的对象，必须用 `synchronized` 或并发容器保护。
> 6. 用 servlet 实例变量做缓存**在集群/多实例部署下会失效**（每个 JVM 一份），正式场景应换 [[Ehcache_Web_Cache_User_Guide]] 之类的缓存方案。

---

## 七、`<<Cookie管理>>`

### 1、Cookie 的四大作用

| # | 作用 |
| --- | --- |
| ① | 在电子商务会话中**标识用户** |
| ② | **记录用户名和密码**（配合加密） |
| ③ | **定制站点**：简单设置直接存进 cookie；复杂设置只发一个**唯一标识符**，页面设置存在服务器端数据库中 |
| ④ | **定向广告**：通过记录之前的搜索识别客户兴趣 |

### 2、Cookie 的局限与安全

- **不构成严重安全威胁**：cookie 不会被以任何方式解释或执行，因此**不能插入病毒或攻击用户系统**。
- **容量限制**：浏览器一般对每个站点只接受 **20 个** cookie，总共不超过 **300 个**，每个 cookie 大小限制在 **4KB**。
- **建议**：**避免使用 cookie 存储特别敏感的信息**。

### 3、Cookie 的发送与接收

**发送（三步）**：

```java
// a. 创建（名称或值都不应出现这些字符：[ ] ( ) = , " / ? @ : ; 和空格）
Cookie c = new Cookie("userId", "a1234");

// b. 设置最大时效（单位：秒）
c.setMaxAge(60 * 60 * 24 * 7);
// 默认是会话级 cookie，存在浏览器内存中，退出浏览器即删除 → c.setMaxAge(-1)
// c.setMaxAge(0) 指示浏览器删除该 cookie

// c. 放入 HTTP 响应报头
response.add(c);   // 原文写法，见下方 warning
```

> [!warning] 原文笔误：正文写 `response.add(c)` —— `HttpServletResponse` **没有 `add` 方法**，正确是 **`response.addCookie(c)`**（原文在「删除 cookie」一节用的是 `response.addCookie(c)`，前后不一致）。
> 补充：因为 cookie 也是响应报头，**必须在任何内容发送到客户端之前设置**。

**读取（两步）**：

```java
// a. 取数组；cookie 不存在时返回 null
Cookie[] cookies = request.getCookies();   // 原文写作 request.getCookies，缺 ()

// b. 循环，用 getName() 匹配名字，再用 getValue() 取值
```

### 4、用 Cookie 检测初访者

```java
Cookie[] cookies = request.getCookies();
if (cookies != null) {
    for (Cookie cookie : cookies) {
        if (cookie.getName().equals("repeatVisitor") && cookie.getValue().equals("yes")) {
            newbie = false;
            break;
        }
    }
}
```

- **数组为 `null`（或空）→ 初访者**（但也可能是用户删除了 cookie）。
- **数组非 `null` → 只能说明客户曾到过该网站**，**不能保证曾访问过显示这个页面的 servlet**。

> [!warning] 原文代码缺一个右括号：原文写 `... && cookie.getValue().equals("yes") {`，`equals("yes")` 后少一个 `)`。本笔记按可编译形式补上（这是标点补全，不是内容改写）。

### 5、Cookie 的属性

> [!note] 关键机制（原文强调）
> 属性设置是**从服务器发往浏览器报头的一部分**；它们**不属于浏览器返回给服务器的报头**。因此**除了名称和值之外，每次设置属性都需要重新设定**（例如 `maxAge`）—— 也就是说，服务端读回来的 cookie 只有 name 和 value，没有 maxAge/path/domain。

| 方法 | 说明 |
| --- | --- |
| `void setComment(String)` / `String getComment()` | 注释；**对 0 版本 cookie，该注释存在于服务器，不发送到客户端** |
| `void setDomain(String)` / `String getDomain()` | 适用域 |
| `void setMaxAge(int)` / `int getMaxAge()` | 生命周期（秒） |
| `String getName()` | **没有 `setName`** —— 名称由构造函数给定，创建后不可更改 |
| `void setPath(String)` / `String getPath()` | 适用路径 |
| `void setSecure(boolean)` / `boolean getSecure()` | 为 `true` 时只能通过**加密连接（SSL）**发送 |

**`setDomain` 跨子域共享（原文给出完整例子）**：

- A 机所在域：`home.langchao.com`，有应用 `cas`
- B 机所在域：`jszx.com`，有应用 `webapp_b`

```
1）在 cas 下面设置 cookie 时，增加 cookie.setDomain(".jszx.com");
   这样在 webapp_b 下面就可以取到 cookie。
2）这个参数必须以 "." 开始。
3）输入 url 访问 webapp_b 时，必须输入域名才能解析。
   例如在 A 机输入：http://lc-bsp.jszx.com:8080/webapp_b   可以获取到 cas 在客户端设置的 cookie；
   而 B 机访问本机应用，输入：http://localhost:8080/webapp_b  则不可以获得 cookie。
4）设置了 cookie.setDomain(".jszx.com")，还可以在默认的 home.langchao.com 下面共享。
```

**`setPath` 的约束（易错）**：

- 未指定路径时，浏览器只把 cookie 返回给**发送该 cookie 的页面所在目录及其子目录**下的 URL。
  - 例：服务器从 `.../toys/specail.html` 发送 cookie → 连 `.../toys/bikes/beginners.html` 会回送，连 `.../cds/classical.html` 不会。
- **`setPath` 指定的路径必须包括当前页面**，只能指定**比默认路径更广义**的路径。
  - 例：位于 `.../store/cust-service/request` 的 servlet 可以指定 `/store`，但**不能**指定 `/store/cust-service/request/returns/`。
- `setPath("/")` 表示所有路径。

> [!warning] 原文笔误：`getCommnet()` → 应为 **`getComment()`**。

### 6、删除一个 Cookie

```java
Cookie c = new Cookie(name, null);
c.setMaxAge(0);
c.setPath("/");
response.addCookie(c);
```

> [!note] 两个必要条件：`setMaxAge(0)` + **`path` 必须与写入时一致**（原文本例用 `/`）。若写入时用了非 `/` 的 path，删除时也要用同一个 path，否则浏览器会认为是两个不同的 cookie，删不掉。

---

## 八、`<<会话跟踪>>`

### 1、自己实现会话跟踪的三种技术

| 技术 | 机制 | 局限（原文） |
| --- | --- | --- |
| **① Cookie** | 用 cookie 存会话 ID，后续连接取出 ID，据此从服务器的 map 中提取会话信息；**需要生成唯一会话标识符** | **cookie 被关闭时该方法失效** |
| **② URL 重写** | 在每个 URL 尾部追加额外数据标识会话，服务器将该标识符与用户数据关联。例：`http://localhost/demo/mytest.htm;jsessionid=1234` | 每个引用本站点 URL 的**其他站点**以及**返回给用户的每个 URL** 都要追加信息 → **站点不能有任何静态 HTML**（至少静态页中不能有指向本站动态页的链接）；即使用 servlet/jsp 生成全部页面，用户**离开会话后通过书签/链接返回，会话信息也会丢失**（存下来的链接含错误的标识信息） |
| **③ 隐藏表单域** | 用 HTML 的 `hidden` 属性 | **只有每个页面都由表单提交动态生成时才能用**；超链接不产生表单提交，因此无法适用所有情况 |

### 2、使用 Servlet 内置会话跟踪（4 个基本步骤）

- 它**结合了 cookie 和 URL 重写**（**默认使用 cookie**）。

**步骤 a：访问与当前请求关联的会话对象**

```java
HttpSession session = request.getSession();      // = getSession(true)
HttpSession session = request.getSession(true);  // 不存在则新建
HttpSession session = request.getSession(false); // 不存在则不新建，返回 null
```

> [!note] 后台机制（原文）
> 系统从 **cookie 或附加的 URL** 中提取用户 ID，再以该 ID 为键，访问此前创建的 `HttpSession` 对象表。这些对程序员都是透明的，只需调用 `getSession()`。
> 若使用 cookie（默认），系统还会创建一个名为 **`JSESSIONID`** 的输出 cookie，存入表示会话 ID 的唯一值。
> **因此：虽然调用的是 `getSession` 方法，但它会影响到后面的响应报头 —— 必须在任何文档内容发送到客户端之前调用 `request.getSession()`。**

**步骤 b：访问与会话关联的信息**

```java
SomeClass value = (SomeClass) session.getAttribute("xxx");
Enumeration getAttributeNames();   // 返回所有属性名
```

- `HttpSession` 对象**存在于服务器，不在网络上来回传送**，只是通过 cookie / URL 重写等后台机制自动与客户关联。
- **返回类型是 `Object`，必须做强制类型转换**，且**取值后使用前要检查是否为 `null`**。

**步骤 c：将信息与会话关联**

```java
void setAttribute(key, value)   // 会替换掉之前的任何值
void removeAttribute(key)       // 彻底删除某个键值
```

- 若 value 对象实现了 **`HttpSessionBindingListener`** 接口：每次 `setAttribute` 设置它们中的任何一个对象时，该接口的 **`valueBound`** 方法会被紧随其后调用。
- `removeAttribute` 会触发所有实现了该接口的值的 **`valueUnbound`** 方法。

**步骤 d：废弃会话数据**

| 范围 | 方法 |
| --- | --- |
| 只移除自己 servlet 创建的数据 | `removeAttribute(key)` |
| 删除整个会话（**当前 WEB 应用内**） | `invalidate()` |
| 范围更广 | `logout()` |

**一些常用 API**：

| 方法 | 说明 |
| --- | --- |
| `String getId()` | 每个会话的唯一标识符；调试或将其迁移到数据库时有用 |
| `boolean isNew()` | 会话**尚未和客户程序（浏览器）发生任何联系**、首次创建时返回 `true`。返回 `false` 时，客户可能只访问过 web 应用，而没访问过该 servlet |
| `long getCreationTime()` | 会话首次构建的时间 |
| `long getLastAccessedTime()` | 最后被客户程序访问的时间 |
| `void setMaxInactiveInterval(int seconds)` / `int getMaxInactiveInterval()` | 会话自动废弃前应保持的时间；**负值表示从不超时** |

> [!note] 超时由**服务器**维护，**不同于 cookie 的失效日期**（后者由**浏览器**维护）。这两个"过期"是两套独立机制：`setMaxInactiveInterval` 管服务端 session，`setMaxAge` 管客户端 JSESSIONID cookie。

### 3、浏览器会话 vs 服务器会话

- 默认情况，会话跟踪基于**存在浏览器内存中（而非写到磁盘）**的 cookie。因此**退出浏览器会造成会话中断**，客户程序不能再访问该会话 —— 除非 servlet **显式读取输入的 `JSESSIONID` cookie，设置最大时效和路径并送回**。
- 但**服务器不知道浏览器已经关闭**，因而**还要一直维护 session 直到超时**。

**「会话超时被丢弃后用户又回来，怎么恢复？」—— 原文给出两种方法**：

| 方法 | 做法 | 效果 |
| --- | --- | --- |
| 方法一 | 用户第一次访问时把 session 的 timeout 设为 **-1** | session 一直存于服务端，但**客户端关闭浏览器后再回来 session 仍不起作用**（因为浏览器里的 JSESSIONID cookie 已经没了），它却会一直占用服务端内存直到重启 |
| 方法二（"记住我"） | 把 **Session ID 通过 cookie 发到客户端，并将其过期时间设为 1 年** | 一年内客户端访问都会带回这个 Session ID，服务器据此从内存或数据库**恢复存放 Key-Value 的 Hashtable** |

方法二的通用实现（原文描述）：

1. 将**用户名**和**加密后的密码**也通过 cookie 存放在客户端。
2. 服务器上的 session 销毁后，用 cookie 里的用户名 + 加密密码**重新执行一次登录**，**重建 session**。
3. 更新客户端 cookie 中的 Session ID。
4. 该过程发生在用户请求一个**需要身份验证的页面资源**的背后，**对用户透明** → 达到"记住我的登录状态"。
5. 使用 **`HttpSessionBindingListener`**，在 session 销毁之前激活 session 事件，把 session 存起来，用户回来后重建。

> [!warning] 原文笔误：`HttpSessionBindListner` → 应为 **`HttpSessionBindingListener`**。

### 4、对发往客户端的 URL 进行编码

**背景**：假定服务器被重新配置为使用 **URL 重写**进行会话跟踪。

- **好消息**：核心的会话代码（`getSession` / `setAttribute`）**不需要改动**。
- **坏消息**：页面中**所有指向自身站点的链接**都必须显式附加会话数据 → **不能有任何静态 HTML 页面**（至少不能有引用自身站点的静态 HTML）。

两种情况：

| # | 场景 | API |
| --- | --- | --- |
| ① | servlet 生成的 web 页面中含有嵌入的 URL | `String encodeURL = response.encodeURL(originalURL);`<br>`out.println("<A HREF=\"" + encodeURL + "\">...");` |
| ② | `sendRedirect` 中（放入 `Location` 响应报头） | `String encodeURL = response.encodeRedirectURL(originalURL);`<br>`response.sendRedirect(encodeURL);` |

> [!note] 两者的区别（原文要点）
> - `encodeURL`：**自动判断当前是否在使用 URL 重写，仅在必须时附加会话信息**，否则原样返回。
> - 第 ② 种情况**不能用 `encodeURL`**：因为要放入 `Location` 报头，**需要根据不同的规则确定是否附加会话信息**，只能用 **`encodeRedirectURL`**。
> - 实践原则：**别自己拼 `;jsessionid=`，一律走这两个方法**，这样在 cookie 可用时不会污染 URL。

---

## 九、Servlet 线程安全（问答形式）

### Q1：Servlet 采用单例多线程模式，容器如何同时处理多个请求？

> 当容器收到一个 servlet 的请求，**调度线程从线程池中选出一个工作者线程**，把请求传给该线程，由它执行 servlet 的 `service` 方法。
> 当这个线程正在执行时，容器收到同一个 servlet 的另一个请求 —— **容器并不关心访问的是否为同一个 servlet**，此时该 servlet 的 `service` 方法**将在多个线程中并行执行**。
> 用多线程**减少 servlet 实例开销、提升响应时间**。
> **对 Tomcat，可以在 `server.xml` 中通过 `<connector>` 元素设置线程池数目。**

### Q2：如何开发线程安全的 Servlet？—— 7 条规则

| # | 规则 | 说明 |
| --- | --- | --- |
| ① | **变量本地化** | 多使用**局部变量**（局部变量在线程栈上，天然安全） |
| ② | **缩小 `synchronized` 范围** | 同步会让线程排队，**绝不要直接在 `service` 方法或响应方法上加同步**，严重影响性能 |
| ③ | **`ServletContext` 是线程不安全的** | 同步读写时应做同步处理或**克隆** |
| ④ | **`HttpSession` 理论安全但实际有坑** | 见下方购物车例子 |
| ⑤ | **`ServletRequest` 是线程安全的** | 每个工作线程都会**新建**该对象，**仅在 `service` 方法范围内有效**；**不要在 `service` 结束后引用它** |
| ⑥ | **不要在 servlet 中再创建线程** | servlet 本身已是多线程，再开线程会有线程安全问题 |
| ⑦ | **多 servlet 修改外部对象（如文件）一定要加锁** | 外部资源不受容器保护 |

**规则 ④ 详解：HttpSession 的多窗口风险（原文给出完整例子）**

> [!warning] 表面安全：`HttpSession` 在用户会话期间存在，只能在处理**属于同一个 session** 的请求的线程中被访问，因此理论上是线程安全的（只能被同一个线程访问）。
> **实际不安全**：当**打开多个属于同一进程的浏览器窗口**访问时（多个请求并发但共享同一个 session），`HttpSession` **可能被多个线程同时访问** —— 需要 `synchronized`。

**错误写法（原文反例）**：

```java
HttpSession session = request.getSession();
List<Product> list = session.getAttribute("productCart");
myService.save(list);   // 保存购物车数据到数据库
```

**并发场景（原文描述）**：
1. 用户在产品列表里选了 **3 种**产品，点了「查看购物车」。
2. 该用户**又开了另一个页面**继续选产品。
3. 此时显示购物车的页面**可能运行到一半**，它已经取到的产品列表**被另一个页面的操作修改了** → 显示的产品数量**可能不是 3 种**。

**正确做法（原文方案）**：

```java
HttpSession session = request.getSession();
List<Product> list = session.getAttribute("productCart");
List<Product> listNew = new ArrayList<Product>();
Product pNew;
for (Product p : list) {
    pNew = new Product();
    pNew.setProductId(p.getProductId());
    // 其它的复制参数的语句
    listNew.add(pNew); // 保存到新的列表里面
}
myService.save(listNew); // 保存购物车数据到数据库，这个是安全的
```

**原文的核心告诫**：

> [!warning] 千万不要把 `session`、或者 `session` 里面的对象**直接传递给业务层**
> 因为**业务处理到一半时，同样可能出现 session 对象被改变的情况**，可能造成重要数据出现偏差。
> 原文给出的具体后果：**session 里对应 3 个产品，事务里循环产品并计算了总价格；计算完毕准备保存时，session 变成了 4 个产品，于是保存了 4 个产品，可总价格还是 3 个的。**

> [!note] 一句话总结该模式：**把 session 中的数据"快照"（深拷贝）出来再交给业务层**，而不是把共享引用传下去。这与 [[Java编码规范]] 中"防御性拷贝"的要求是一致的。

---

## 十、速查对照表

### 请求侧 API 速查

| 类别 | API |
| --- | --- |
| 参数 | `getParameter` / `getParameterValues` / `getParameterNames` / `getParameterMap` |
| 请求头 | `getHeader` / `getHeaders` / `getHeaderNames` / `getIntHeader` / `getDateHeader` |
| 请求行 | `getMethod` / `getRequestURI` / `getQueryString` / `getProtocol`（原文 `getRequestProtocol`） |
| 路径 | `getPathInfo` / `getPathTranslated` / `getServletPath` / `getContextPath` / `getRealPath`（已废弃） |
| 原始体 | `getReader` / `getInputStream` |
| 其他 | `getCookies` / `getAuthType` / `getRemoteUser` / `getContentLength` / `getContentType` |
| 编码 | `setCharacterEncoding`（**仅对 POST 有效，须在首次 `getParameter` 之前**） |
| 条件 GET | `getLastModified`（覆盖，返回毫秒；返回负数 = 禁用 304） |

### 响应侧 API 速查

| 类别 | API |
| --- | --- |
| 报头 | `setHeader` / `setIntHeader` / `setDateHeader` / `addHeader` / `addIntHeader` / `addDateHeader` / `containsHeader` |
| 专用 | `setContentType` / `setContentLength` / `addCookie` / `sendRedirect` |
| 状态 | `setStatus(int)` / `sendRedirect(url)`（302）/ `sendError(msg)`（404） |
| 缓冲 | `isCommitted()`（原文 `isCommited`）/ `flushBuffer` / `resetBuffer` |

### 状态码常量命名规则

```
HTTP/1.1 消息文本 → 全大写 + SC_ 前缀 + 空格转下划线
404 Not Found      → SC_NOT_FOUND
302 Moved Temporarily → SC_MOVED_TEMPORARILY
```

### Cookie vs Session 对照

| 维度 | Cookie | HttpSession |
| --- | --- | --- |
| 存放位置 | **浏览器** | **服务器** |
| 过期由谁维护 | 浏览器（`setMaxAge`） | 服务器（`setMaxInactiveInterval`） |
| 数量/大小限制 | 20 个/站点，共 300 个，每个 4KB | 无硬性限制，但占服务器内存 |
| 默认生命周期 | 会话级（浏览器内存，关窗即失） | 容器默认 30 分钟超时 |
| 读回时能拿到什么 | 仅 name + value（**属性不回传**） | 任意 `Object` 属性 |
| 相关 API | `new Cookie` / `setMaxAge` / `setPath` / `setDomain` / `setSecure` / `addCookie` | `getSession` / `setAttribute` / `removeAttribute` / `invalidate` / `getId` / `isNew` |

---

## 复习检查清单

1. 写出 `HttpServlet` 子类的基本结构，并说明 `doGet` 第二个参数的**正确类型**是什么（原文笔误是什么）。
2. 生成 HTML 的 Servlet 有哪 3 个步骤？为什么 `setContentType` 必须放在 `PrintWriter` 之前？`isCommitted()` 的作用是什么？
3. 缺省 Servlet 的作用是什么？它在 `web.xml` 中如何声明（原文标签有什么问题）？
4. 直接覆盖 `service()` 有哪两个缺点？为什么覆盖后 `getLastModified` 会失效？
5. GET 与 POST 的解码方式有何不同？为什么 `setCharacterEncoding` 对 GET 无效？它必须在什么时机调用？
6. Servlet 的生命周期：何时创建实例、何时调用 `init()`？`load-on-startup` 的作用？
7. 应该覆盖 `init()` 还是 `init(ServletConfig)`？若覆盖后者必须做什么？
8. `ServletConfig` → `ServletContext` 的获取路径有哪两条？四个 `getInitParameter` 分别来自哪些对象？
9. GET 请求的 URL 编码规则是什么（空格、其他字符分别怎么处理）？
10. `getParameter` 与 `getParameterValues` 的区别？复选框用错方法会怎样？
11. 请求参数的三种异常情况分别返回什么？写出标准防御代码。
12. request 的 7 个路径相关 `getXxx()` 方法各自返回什么？哪些会返回 `null`？
13. HTML 输出时 `<`、`>`、`"`、`&` 分别要转义成什么？
14. 读取请求报头用什么方法？HTTP/1.0 与 HTTP/1.1 在"必须报头"上的差异是什么？
15. 说出 `Accept`、`Accept-Encoding`、`Content-Length`、`Host`、`If-Modified-Since`、`Referer` 各自的作用；`Accept-Encoding` 与 `Content-Type` 的区别是什么？
16. `getLastModified` 返回负数 / 正数时，服务器端三种情况分别如何处理？什么条件下返回 304？
17. 用 gzip 压缩页面的判断条件是什么？必须同时设置哪个响应报头？为什么必须显式关闭流？
18. `GZIPResponse` 需要覆盖哪两个方法？原文示例有哪 4 处代码问题？
19. HTTP 响应由哪几部分构成？哪些响应不包含文档？
20. 设置状态码的三种方式是什么？`setStatus` 与 `sendRedirect` 在异常声明上有何区别？状态码常量的命名规则是什么？
21. `sendRedirect` 相比手动 `setStatus` + `setHeader("Location", ...)` 有哪两个优点？
22. `setHeader` / `addHeader` / `containsHeader` 的区别？`setIntHeader` / `setDateHeader` 各自用于什么？
23. 禁用缓存的三行代码是什么？`Expires` 为什么用 `-10` 而不是 `0`？
24. `Refresh` 报头的两种用法？为什么说它"不规定持续更新"？`setIntHeader("Refresh", "5; URL=...")` 有什么问题？
25. 用制表符分隔导出 Excel 的 MIME 类型是什么？原文示例中公式与输出值有什么矛盾？
26. 耗时任务的三件需求（跨请求存储 / 响应后继续运算 / 结果就绪通知）分别怎么实现？线程优先级应设为多少？
27. Cookie 的 4 个作用？数量与大小限制（每个站点 / 总共 / 单个）分别是多少？
28. 发送 cookie 的三步？`response.add(c)` 的正确写法是什么？
29. Cookie 名称或值中不应出现哪些字符？
30. `setMaxAge(-1)`、`setMaxAge(0)`、`setMaxAge(正数)` 分别表示什么？
31. 为什么从请求读回的 cookie 只有 name 和 value？每次设置属性都要重设的原因是什么？
32. `setDomain(".jszx.com")` 的 4 条要点？`setPath` 的约束是什么（能否指定比当前页面更窄的路径）？
33. 删除 cookie 的完整代码？为什么 `path` 必须与写入时一致？
34. 自己实现会话跟踪的 3 种技术各自的原理与局限？URL 重写为什么禁止静态 HTML？
35. `getSession()` / `getSession(true)` / `getSession(false)` 的区别？为什么 `getSession()` 必须在输出文档之前调用？
36. `HttpSessionBindingListener` 的 `valueBound` / `valueUnbound` 分别在什么时候被触发？
37. `setMaxInactiveInterval` 与 cookie 的 `setMaxAge` 分别由谁维护？两者有何关系？
38. "记住我"的实现思路是什么（Session ID cookie 设 1 年 + 用户名密码 cookie 重建 session）？
39. `encodeURL` 与 `encodeRedirectURL` 的使用场景有什么区别？为什么 `sendRedirect` 时不能用 `encodeURL`？
40. Servlet 容器处理并发请求的机制是什么？Tomcat 在哪里配置线程池大小？
41. 线程安全的 7 条规则分别是哪些？哪一条说"不要在 servlet 中创建线程"？
42. 为什么不能直接把 session 中的对象传给业务层？购物车的例子里会出现什么数据偏差？正确做法是什么？

---

## 相关笔记

- [[Servlet]] —— 本文正是一份 Servlet 实战笔记，覆盖请求/响应/Cookie/Session/线程安全全链路
- [[JSP]] —— JSP 最终被翻译成 Servlet，其 9 个隐式对象与本文的 `request`/`response`/`session`/`out` 一一对应；`<jsp:forward>` 与 `sendRedirect` 的对比见本文「服务器的响应」
- [[Commons-HttpClient]] —— 反向视角：本文讲的是**服务端**如何解析请求/写响应，HttpClient 讲的是**客户端**如何发请求/读响应，`If-Modified-Since`/304、`Cookie`、`Content-Encoding` 是两侧共用的协议层
- [[Ehcache_Web_Cache_User_Guide]] —— 页面缓存过滤器建立在本文的 `Cache-Control`/`Expires`/`Last-Modified`/`Accept-Encoding` 报头机制之上
- [[Java编码规范]] —— 本文「防御性拷贝 session 数据」「变量本地化」等线程安全规则与该文档的编码规范互相印证
- [[Spring补充篇]] —— Spring MVC 的 `DispatcherServlet` 同样是单例多线程，其 `RestTemplate` 编码问题与本文「GET/POST 编码差异」同源
- [[chapter5_1]] —— Java NIO `Selector` 服务端模型，是 Tomcat 连接器（`<connector>`）底层 I/O 模型的基础
- [[chapter5_2]] —— `ByteBuffer` 的 `clear`/`flip`/`compact` 语义，对应本文「响应缓冲与 `isCommitted()`」背后的缓冲原理
- [[Netty]] —— Netty 的 `EventLoop` 单线程模型可用于理解本文「一个请求一个线程」模型的取舍；`ChannelPipeline` 与 Servlet Filter 链思路相通
- [[Netty In Action]] —— `HttpServletResponseWrapper` 的装饰器用法，与 `ChannelHandler` 的包装/拦截是同一种设计思想
- [[Commons-Lang]] —— `StringEscapeUtils.escapeHtml4()` 可替代本文第 10 条的手工 HTML 转义
- [[Commons-Xml]] —— XML 解析/生成与本文「制表符分隔导出」同属"数据导出"话题的不同分支
