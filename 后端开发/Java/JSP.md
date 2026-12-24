---
title: "JSP 核心知识笔记（概念 / 脚本元素 / page 指令 / 包含文件 / JavaBean / Servlet 集成 / EL）"
source: "a88e5e2c4e4a3e37.txt"
author: ""
tags:
  - 后端开发
  - Java
  - JSP
  - Servlet
  - JavaWeb
  - 复习笔记
date: 2026-09-23
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 17867
---

# JSP 核心知识笔记（概念 / 脚本元素 / page 指令 / 包含文件 / JavaBean / Servlet 集成 / EL）

> [!abstract] 全文主线
> 一份 **[[JSP]]（JavaServer Pages）技术精要**，按 7 个大块组织（原文用 `<<...>>` 标记分块）：
> **① JSP 基本概念**（转换与请求的时机表）→ **② JSP 脚本元素调用 Java 代码**（模板文本 / 三种脚本语法 / 九大内置对象 / 表达式 / scriptlet / 声明）→ **③ JSP page 指令**（import / contentType / pageEncoding / session / buffer / autoFlush / errorPage）→ **④ JSP 页面中包含文件**（`jsp:include` 动作 vs `include` 指令 vs `jsp:plugin`，含 `jsp:param`、`jsp:forward`）→ **⑤ **JavaBean** 在 JSP 中的应用**（useBean / getProperty / setProperty / scope / 条件创建）→ **⑥ [[Servlet]] 和 JSP 的集成**（[[MVC]]、转发 vs 重定向）→ **⑦ EL 表达式**。
>
> 一句话总纲：**JSP 本质就是 Servlet —— 页面仅在"修改后第一次被访问"时才被转换成 Servlet 并编译，之后复用；它的请求处理方法叫 `_jspService`，初始化/销毁方法叫 `jspInit`/`jspDestroy`。**

> [!warning] 语料与原文笔误（照实标注）
> - **脚本元素一节编号从 5 直接跳到 7**，**第 6 条缺失**（原文无 6）。
> - `session="true"(默认)/"fasle"` 中的 **`fasle`** 应为 **`false`**；`getWrtiter()` 应为 **`getWriter()`**；`jsp:setProerty` 应为 **`jsp:setProperty`**；`persion` 应为 **`person`**；`appliactionScope` 应为 **`applicationScope`**；`HttpServletReuqest` 应为 **`HttpServletRequest`**；`mian.jsp` 应为 `main.jsp`。
> - `pageContext.Session_Scope` / `pageContext.requet_Scope` 的真实常量是 **`PAGE_SCOPE / REQUEST_SCOPE / SESSION_SCOPE / APPLICATION_SCOPE`**（原文大小写与拼写均不准确）。
> - EL 一节写「在 ISO-8859-1 中其对应 **`$#36;`**」—— HTML 字符实体应为 **`&#36;`**（`&` 被写成了 `$`），属原文笔误。
> - 原文只讲到 **EL**，**未涉及 JSTL / 自定义标签 / 表达式函数**，不补写。

---

## 一、JSP 基本概念

> [!tip] 本节定位
> 回答「JSP 什么时候变成 Servlet、什么时候编译、什么时候初始化」这个最根本的问题。

### 1.1 JSP 的转换与请求时机

- **JSP 需要转换成 Servlet**。Servlet 在编译后，**载入到服务器的内存中，初始化并执行**。
- **关键结论（原文问答）**：**「JSP 页面仅在修改后第一次被访问时，才会被转换成 Servlet 并编译」**；**载入到内存中、初始化和执行则遵循 Servlet 的一般规则**。

**各种情况下的 JSP 操作（核心表格，必背）**

| 情形 | 将 JSP 页面转换成 Servlet | 编译 Servlet | 将 Servlet 载入服务器内存 | 调用 `jspInit` | 调用 `_jspService` |
|---|---|---|---|---|---|
| **页面初次创建** — 请求第一次 | 有 | 有 | 有 | 有 | 有 |
| 页面初次创建 — 请求第二次 | 无 | 无 | 无 | 无 | 有 |
| **服务器重启后** — 请求第一次 | **无** | **无** | 有 | 有 | 有 |
| 服务器重启后 — 请求第二次 | 无 | 无 | 无 | 无 | 有 |
| **页面修改后** — 请求第一次 | 有 | 有 | 有 | 有 | 有 |
| 页面修改后 — 请求第二次 | 无 | 无 | 无 | 无 | 有 |

> [!note] 关键结论：三张表读法
> - **"转换 + 编译"只在两处出现**：**页面初次创建的第一次请求**、**页面修改后的第一次请求**。⇒ 触发条件就是「**JSP 源码变了**」。
> - **服务器重启后第一次请求：不转换、不编译，但要重新载入内存 + `jspInit`** —— 因为 class 文件还在，只是内存里的实例没了。
> - **无论哪种情形，`_jspService` 每次请求都调用**（第二列永远"有"）。

### 1.2 生成的 Servlet 的方法名（与 [[Servlet]] 的差异，必背）

| 生命周期阶段 | 普通 Servlet | JSP 生成的 Servlet |
|---|---|---|
| **请求响应** | `doGet` / `doPost` | **`_jspService`** |
| **初始化** | `init` | **`jspInit`** |
| **销毁** | `destroy` | **`jspDestroy`** |

- **JSP 生成的 Servlet 都实现接口 `HttpJspPage`。**
- ⇒ 在 JSP 里写声明覆盖时，**不要覆盖 `init()` 和 `destroy()`，而要覆盖 `jspInit()` 和 `jspDestroy()`**（见第四节 4.9）。

---

## 二、JSP 脚本元素调用 Java 代码

> [!tip] 本节定位
> JSP 页面**大部分是静态 HTML（模板文本）**，只有少数结构会被特殊处理；然后是三种脚本语法、九大内置对象、表达式、scriptlet、声明。

### 2.1 模板文本与两个例外

- 大多数情况下，**JSP 文档大部分由静态 HTML 组成，这些静态 HTML 文本（**模板文本**）会原封不动地直接传递**。
- **只有两个例外**：

| 例外 | 处理方式 |
|---|---|
| **a. 输出中含有 `<%` 或 `%>`** | 需要在模板文本中使用 **`<\%`** 或 **`%\>`** |
| **b. 希望添加注释，使之出现在 JSP 页面而不出现在结果文档中**（即浏览器端 **view Source 看不到**） | 使用 **`<%-- JSP comment --%>`** |

> [!warning] 易错点
> 使用**普通 HTML 注释 `<!-- -->`** 时，**可以通过浏览器的"查看源代码"看到**（会被发送到客户端）；**只有 `<%-- --%>` 是服务端注释、不会进入结果文档**。

### 2.2 JSP 的三种脚本语法

| 脚本 | 语法 | 生成到 Servlet 的哪里 |
|---|---|---|
| **表达式** | **`<%= %>`** | **无分号**；将表达式的内容**原封不动地放入 `out.println()`** |
| **声明** | **`<%! %>`** | 将声明的**域或方法**作为生成的 Servlet 的**实例变量或实例方法** |
| **scriptlet** | **`<%   %>`** | **原封不动写入 `_jspService` 方法**；而 **HTML 代码原封不动作为 Servlet 的 `out.println()` 的参数** |

**对应的 XML 语法**

```xml
<jsp:expression> </jsp:expression>
<jsp:declaration> </jsp:declaration>
<jsp:script> </jsp:script>
```

- 在 **JSP 1.2 及之后的版本**中，**只要使用了 XML 方式的语法，那么整个页面都要使用 XML 方式的语法**；并且**它们对大小写敏感**（因为是 XML）。
- **若在标签的内容中出现了 `<`**，应把内容包在 CDATA 中：

```xml
<!CDATA[
    xxx
]]>
```

> [!note] 核心考点
> `<%= %>` **不能写分号**（它被整体塞进 `out.println(...)` 的括号里）；`<% %>` 里的 Java 语句**必须写分号**。

### 2.3 JSP 的九大内置对象

**`request`、`response`、`pageContext`、`session`、`application`（同 `servletContext`）、`config`、`out`、`page`、`exception`**

| 对象 | 说明 |
|---|---|
| **`page`** | 指 **JSP 页面本身**，即**它所转换成的 Servlet 对象的 `this` 引用** |
| **`pageContext`** | 通过它可以**访问其他几大对象**，如 `pageContext.getSession()` / `getConfig()` 等；也可通过它实现**统一 API 管理** |
| **`exception`** | 指**页面未捕获的异常** |
| **`out`** | JSP 中 `out` 是 **`JspWriter`** 类型，它在 `_jspService` 中被转换为 **`JspWriter out = response.getWriter()`** |
| **`application`** | 同 **`ServletContext`** |
| `request` / `response` / `session` / `config` | 与 [[Servlet]] 中同名对象一致 |

**`pageContext` 的统一 API 管理（示例）**

```java
session.setAttribute(key, value);
request.setAttribute(key, value);
// 可统一写作：
pageContext.setAttribute(key, value, pageContext.SESSION_SCOPE);   // 原文写作 Session_Scope
pageContext.setAttribute(key, value, pageContext.REQUEST_SCOPE);   // 原文写作 requet_Scope
```

> [!warning] 易错点：`pageContext` 不共享 + `out` 的正确获取
> - **每个页面和每个请求都有不同的 `pageContext` 对象** ⇒ **Servlet 转发到 JSP 时，Servlet 和 JSP 不共享 `pageContext` 对象**。
> - 若在 JSP 中**直接使用 `response.getWriter()`** 输出，则**输出内容会出现在 `<html>` 元素之前，且不超出页面缓冲**（即不受 buffer 控制）。
> - **在代码中正确得到 `JspWriter` 的方法是：**
>   ```java
>   JspWriter out = pageContext.getOut();
>   ```

### 2.4 类的引用：必须写包名

- **在 JSP 中，任何类的使用都要引用包名**。
- 否则：**如果使用默认包名，服务器会去"从 JSP 转换成的 Servlet 类所在包"去寻找引用的类，会找不到。**

> [!warning] 易错点
> 这是 JSP 与普�� Java 类的重要差异：**JSP 里没有"同包可见"这回事**，所有类都必须 `import` 或写全限定名。

### 2.5 JSP 表达式

**① 求值时机与能力**

- 表达式在**页面运行期间（即页面被请求时）求值**，**转换成字符串**，因此**可以访问当前请求的所有信息**。例如：

```jsp
<%= request.getRemoteHost() %>
```

**② Servlet 生成的 HTML 不能使用相对 URL（重要结论）**

- **Servlet 生成的 HTML 不能使用相对 URL**（引用当前页面同一目录中的文件的 URL），**因为 Servlet 的目录并不像常规 Web 页面那样映射到 URL**。
- 此外，**服务器不允许客户直接访问 `WEB-INF/classes`（或 `WEB-INF` 中的任何目录）中的内容**，因此在 Servlet 端生成下面代码是**不可能的**：

```html
<html>
<head>
<script src="xxxx.js"></script>
<link rel=stylesheet href="aa.css" type="text/css">
...
```

- **只能把它放在 JSP 页面中处理**：**两个引用的外部文件都可以放在 `WEB-INF` 下，它们的相对 URL 都能解析**。
- 原因：**JSP 页面位于服务器中的常规 Web 页面层次中，只要客户程序直接访问 JSP 页面**（相对 URL 就能按 JSP 所在目录解析）。

> [!warning] 编号缺失
> 原文本节从 **5 直接跳到 7**，**第 6 条缺失**。

### 2.7 编写 scriptlet `<% %>`

**① JspWriter 的部分缓冲**

- 在 JSP 中，**有少量（最低 8K）的文档内容之后再发送响应报头是合法的** —— 因为 **JSP 生成的 Servlet 使用 `Writer` 的一种特殊类型 `JspWriter`，它会对文档进行部分缓冲**。
- **在有少量文档内容之后发送响应报头，会覆盖 JSP 最顶端设置的响应报头。**

**② 停止执行**

- **在一个 JSP 页面中停止 JSP 执行，用 `return` 即可。**

**③ 条件化**

- **scriptlet 可以条件化代码**（即 HTML 可以被 `if` 包起来决定是否输出）。

> [!warning] 易错点
> 「最低 8K」这个数字与 page 指令 `buffer` 的**默认值 8kb** 直接对应（见 3.4）。**缓冲区未满 ⇒ 还能 `setHeader`；缓冲区一满并 flush ⇒ 报头已经发出，再设无效。**

### 2.8 使用声明 `<%! %>`

| # | 规则 | 说明 |
|---|---|---|
| ① | **不要覆盖 `init()` 和 `destroy()`** | 应覆盖 **`jspInit()` 和 `jspDestroy()`** |
| ② | **声明中不能访问内置对象** | 因为**内置对象是 `_jspService` 的局部变量** |
| ③ | 位置不重要 | **字段和方法可以任意次序声明**，因此声明产生的代码放在 Servlet 顶部还是底部不重要 |
| ④ | **使用单独的类而非 JSP 声明来定义绝大多数方法** | 工程实践建议 |

**⑤ 页面访问计数示例（含线程安全分析）**

```jsp
<%! private int accessCount = 0; %>
<%= ++accessCount %>
```

- **这段代码不是线程安全的**：**非正常情况下多个不同用户可能看到同一个值**；**对于访问计数这种应用可以忽略这种差异**。
- **持久化要求**：
  - **每次重启服务器前，需要将计数存入数据库，载入 JSP 前读取**；
  - **由于可能出现意外停电，需要定期地将计数写入数据库**。
- **分布式集群时**：
  - **避免使用字段作为存储持续性数据的媒介，而使用数据库**；
  - （**只要会话对象的值是 `Serializable`，那么它就能自动跨分布式应用共享。但会话的值是每个客户所持有的，不适用于这种页面计数的环境**。）

> [!warning] 易错点（高频面试题）
> - `<%! %>` 声明的是 **Servlet 的实例变量** ⇒ **被所有请求的所有线程共享** ⇒ **`++accessCount` 不是原子操作**，存在竞态。
> - 正确做法：用 **`AtomicInteger`**（**Java并发**）或数据库；**不要用 `synchronized` 修饰 scriptlet**（语法上也不允许）。

---

## 三、JSP page 指令

> [!tip] 本节定位
> 指令影响**由 JSP 页面生成的 Servlet 的整体结构**。三种指令：**`page`、`include`、`taglib`**。

### 3.1 指令的两种形式与引号规则

```jsp
<%@ directive attribute="value" %>
<%@ directive attribute="value1" attribute="value2" ...%>
```

- **属性值两边的双引号可以替换为单引号**；
- **如果要在属性值中使用引号，要在它们之前添加反斜杠**：`'` → `\'`；`"` → `\"`。

### 3.2 三种指令与放置位置

| 指令 | 放置位置 |
|---|---|
| **`page`** | **可以放在文档中的任何位置** |
| **`include`** | **应该放在文档中希望插入文件的地方** |
| `taglib` | （原文未说明位置） |

### 3.3 page 指令的通用注意点

- **`page` 指令不能像模板内容一样条件性地插入到输出中**。反例：

```jsp
<% if (usingExcel) {%>
    <%@ page contentType="xxx" %>
<%}%>
```

> **无论 `if` 条件如何，`page` 指令始终会执行。**

**替代方法（用 scriptlet 代替指令）**

```jsp
<%
    if (usingExcel)
        response.setContentType("xxx");
%>
```

- **XML 兼容写法**：如果正在编写 XML 兼容的 JSP 页面，**只要不在同一个页面混合使用 XML 语法和传统语法**，就可以使用指令的 XML 语法：

```xml
<jsp:directive.directiveType attribute="value" />
```

- 例如：`<%@ page import="java.util.*" %>` 的 XML 等价物是：

```xml
<jsp:directive.page import="java.util.*" />
```

### 3.4 page 指令的六个常用属性

#### ① `import`

```jsp
<%@ page import="..." %>
```

- 指定 **JSP 页面转换成 Servlet 时应该导入的包**。
- **绝对不要依靠服务器在 JSP 页面自动导入的包**，**任何类在页面出现都使用该指令导入包**。
- **`import` 是 page 指令中唯一允许在同一文档中多次出现的属性。**

#### ② `contentType` 与 `pageEncoding`（两次编码，核心考点）

```jsp
<%@ page contentType="text/html; charset=utf-8" %>
<%@ page pageEncoding="..." %>
```

| 属性 | 含义 | 阶段 |
|---|---|---|
| **`contentType`** | **表示 contentType 响应报头** | **向客户端发送时**才用到其中的 charset |
| **`pageEncoding`** | **表示编写 JSP 所使用的编码** | **第一阶段**：JSP 根据该编码**将其翻译成 Java 源文件再编译** |

> **JSP 需要两次编码**：第一阶段用 `pageEncoding`（翻译+编译），之后向客户端发送时才用到 `contentType` 中的 charset。

**覆盖规则（易错）**

- **`contentType` 指令无论放在页面的任何位置，只要缓冲区未关闭，它们实际都在 HTML 内容发送前设置响应报头**。
- **在页面中使用 `response.setContentType` 方法，无论它与指令 `contentType` 的前后，都会覆盖指令的内容。**
- **只有在输出缓冲区溢出后，它才不会影响指令内容。**

**用 JSP 生成 Excel 的完整示例**

```jsp
<%@ page contentType="application/vnd.ms-excel; charset=gbk" %>
<%@ page language="java" pageEncoding="GBK"%>
<%
    String filename = "test";
    response.addHeader("Content-Disposition", "filename=" + filename + ".xls");
%>
<html>
<head>
    <meta name="Generator" content="Microsoft Excel 11">
    <meta http-equiv="Content-Type" content="application/vnd.ms-excel; charset=UTF-8">
</head>
<body >
<center><b>表格名</b></center><br>
    <table border="1" align="center" cellpadding="0" cellspacing="1">
        <tr >
            <td>
            <!--在这里用html写表格内容的代码，可以用jsp代码-->
            </td>
        </tr>
    </table>
</body>
</html>
```

> [!note] 关键结论（原文三条）
> 1. **JSP 不忽略空格，它会将空格发送到客户端。但 HTML 会忽略。**
> 2. **如果不加入 `setHeader`（`Content-Disposition`），访问该 JSP 页面后会直接下载 `xxx.jsp`，而不是 Excel。**
> 3. **这种导出的 Excel，用 Excel 打开前会有提示，并且不能导入** —— 因为**它本身就是一个 HTML 而不是 Excel 文件，只是用 Excel 打开了 HTML**。

#### ③ `session`

```jsp
<%@ page session="true"(默认)/"false" %>
```

> [!warning] 原文笔误
> 原文写作 **`"fasle"`**，正确拼写为 **`"false"`**。

- **`false` 表示对于新会话该页面不自动创建 session**。
- 后果：**在 JSP 页面转换成 Servlet 时，对变量 `session` 的访问会导致错误**（即在 JSP 页面**不能使用 `session` 内置对象或在 scriptlet 中使用 `session`，即使转发到该页面的 Servlet 已经创建了 session**）。
- **收益**：**对于高流量的网站，使用 `session=false` 可以节省大量服务器内存**。
- **边界（重要）**：

> **`session=false` 并不会禁止会话跟踪，它只是阻止 JSP 页面为那些尚不拥有会话的用户创建新的会话。**
> **由于会话是针对用户而非页面，所以关闭该页面的会话跟踪不能阻止整体的会话跟踪，除非全部页面都为 `false`。**

#### ④ `buffer`

```jsp
<%@ page buffer="20kb"/"none" %>
```

- `buffer` 属性**指定 `out` 变量使用的缓冲区大小**。
- **除非累计至少 20KB 的数据、页面完成、或明确对输出进行清空（`response.flushBuffer`），否则不将文档发送给用户。**
- **默认为 8kb**（与 2.7 的「最低 8K」呼应）。
- **`none` 表示关闭缓冲区** —— 此时**任何设置报头的 JSP 元素都要放在文件顶部，位于任何 HTML 之前**。
- 适用判断：**如果输出内容的每一行都要较长时间，则禁用缓冲区或使用小缓冲区有好处**，客户可以在每一行后看到它们，而不是等待组成更多的行。

#### ⑤ `autoFlush`

```jsp
<%@ page autoFlush="true(默认)/false" %>
```

| 值 | 行为 |
|---|---|
| **`true`（默认）** | 缓冲区充满之后**自动清空缓冲区** |
| **`false`** | **不自动清空缓冲区，并且在缓冲区溢出后自动抛出异常** |

- **当 `buffer=none` 时，`false` 值是不合法的。**
- **如果客户程序是浏览器，一般不使用 `autoFlush=false`**；
- **但如果客户端是定制应用程序**，`false` 可以确保**程序要么接收到完整的信息，要么根本没有信息**；
- **`false` 值还可以用来捕获产生过多的数据库查询。**

#### ⑥ `errorPage` 与 `isErrorPage`

```jsp
<%@ page errorPage="url" %>
<%@ page isErrorPage="true/false" %>
```

- **`errorPage`** 用来指定一个 JSP 页面，由该页面**处理当前引用该指令的页面中抛出但未被捕获的任何异常**。**错误页面使用 `exception` 即可访问异常。**
- **`isErrorPage`** 指定**一个页面是否为错误页面**。
- **将统一错误页面放在 `WEB-INF` 下** —— **这种页面由服务器访问，客户程序禁止直接访问**。
- **使用指令的方式不会生成 `response.sendRedirect` 调用** ⇒ **客户只看到最初请求页面的 URL，看不到错误页面的 URL**。

**web.xml 中的全局配置（推荐做法）**

```xml
<error-page>
    <exception-type>java.lang.Throwable</exception-type>
    <location>WEB-INF/error.jsp</location>
</error-page>
```

页面中：

```jsp
<%@ page errorPage="/WEB-INF/error.jsp" %>
```

> [!note] 关键结论
> 指令式错误处理（`errorPage`）与 `sendRedirect` 的区别：**指令方式是服务端转发语义**，**URL 不变、客户无感知**；而 `sendRedirect` 会让浏览器再发一次请求、URL 改变（见第六节 6.3 ④）。

---

## 四、JSP 页面中包含文件

> [!tip] 本节定位
> 三种包含机制的对比是本节灵魂：**`jsp:include` 动作（请求期）vs `include` 指令（转换期）**，外加 `jsp:plugin`（applet）与 `jsp:forward`。

### 4.1 三种包含功能概览

| 机制 | 时机 | 优点 | 缺点 |
|---|---|---|---|
| **① `jsp:include` 动作** | **请求期间**将其他页面的**输出**包含进来 | **被包含页面发生更改时，无需对主页面进行更改** | **包含的是次级页面的输出，而非次级页面的实际代码**，所以被包含页面中**不能使用任何有可能总体上影响主页面的 JSP 构造** |
| **② `include` 指令** | 在**主页面转换成 Servlet 之前**，将 **JSP 代码**插入其中 | **功能强大** —— 所包含的代码**可以含有总体上影响主页面的 JSP 构造**，如**字段的定义** | **只要被包含页面发生更改，主页面也需要更新** |
| **③ `jsp:plugin` 动作** | — | **用于 applet** | — |

**JSP 动作的属性转义规则（必背）**

> **JSP 动作以及 JavaBean 操作都是 XML 语法**：
> - **属性名大小写敏感**；
> - **单引号和双引号都可以使用（但一个属性内必须只使用一种）**；
> - **标签的结束为 `/>`，而不是 `>`**；
> - 属性中要获得特殊字符的转义：

| 想获得 | 写法 |
|---|---|
| `'` | `\'` |
| `"` | `\"` |
| `\` | `\\` |
| `%>` | `%\>` |
| `<%` | `<\%` |

### 4.2 `jsp:include` 动作的七条细则

**① 完整语法**

```jsp
<jsp:include page="url" (flush="true"/"false") />
```

**② 可插入的内容（四类）**

- **HTML 页面的内容**、**纯文本文档的内容**、**JSP 页面的输出**、**Servlet 的输出**；
- **并且这些输出都不能含有 JSP。**

**③ URL 的相对性（核心考点）**

| URL 形式 | 由谁解释 | 相对于哪里 |
|---|---|---|
| **不以斜杠开头**（如 `<jsp:include page="url" />`） | 服务器 | **相对于主页面的位置** |
| **以斜杠开头** | 服务器 | **相对于该 Web 应用的根目录** |
| 浏览器端（如 `<img src="url">`） | 浏览器 | **总是相对于服务器的根目录** |

**④ 存放位置**

- **推荐将被包含的页面放入 `WEB-INF` 目录中** —— 它们**既可以被 `include` 动作访问到，也可以防止客户端意外访问**，因为这些页面都是**不完整的 HTML 文档**。

**⑤ 语法约束**

- `jsp:include` 动作是 **XML 语法**，**对大小写敏感**，并且**必须显式关闭标签（使用 `/>`）**。

**⑥ `flush` 属性（可选）**

- 指定**在将页面包含进来之前是否应该清空主页面的输出流**；
- **默认为 `false`（不清空）**。

**⑦ 输出内容约束**

- **被包含的页面不要输出完整的 HTML 页面**，否则会因为**有多个 `<body>` 或 `<doctype>` 元素导致 HTML 不合法** ⇒ **被包含的页面中只能含有适合于出现在文件插入点处的 HTML 标签**。

### 4.3 `jsp:param` 元素：增加/替换请求参数

- **被包含的页面与最初请求的页面使用相同的请求对象**，因此被包含页面看到的请求参数一般与主页面相同。
- 若希望**增加或替换**这些参数，使用 **`jsp:param`**（两个属性：**`name`** 和 **`value`**）：

```jsp
<jsp:include page="/frame/a.jsp">
    <jsp:param name="bgColor" value="yellow" />
</jsp:include>
```

**原文给出的完整推演（必背）**

假定调用主页的方式是 `http://host/path/main.jsp?fgColor=red`（原文写作 `mian.jsp`，为笔误）：

| 位置 | 表达式 | 返回值 |
|---|---|---|
| 主页面 | `request.getParameter("fgColor")` | **`red`** |
| 主页面 | `request.getParameter("bgColor")` | **`null`**（**不管 `getParameter` 的调用是在发生文件包含之前还是之后**） |
| 被包含页面 | `request.getParameter("fgColor")` | **`red`** |
| 被包含页面 | `request.getParameter("bgColor")` | **`yellow`** |

> [!note] 关键结论
> - `jsp:param` **只在被包含页面生效**，**主页面看不到它**。
> - 若 `jsp:param` 指定了**主页面已接收到的同名参数**（如 `name="fgColor" value="yellow"`），那么**由 `jsp:param` 指定的值仅在被包含文件中优先采用**。

### 4.4 `include` 指令与 `jsp:include` 动作的全面对比

**① 语法**

```jsp
<%@ include file="relative url" %>
```

**② 对比表（核心考点，必背）**

| 维度 | `<jsp:include>` **动作** | `include` **指令** |
|---|---|---|
| **包含动作的发生时间** | **请求期间** | **页面转换期间** |
| **包含的内容** | **页面的输出** | **文件的实际内容** |
| **产生的 Servlet** | **两个独立的** | **一个**（被包含文件**首先被插入主页面，然后再转换主页面**） |
| 被包含页面中**是否可设置影响主页面的响应报头** | **不可以** | **可以** |
| 被包含页面**是否可以定义主页面使用的字段和方法** | **不可以** | **可以** |
| 被包含页面**发生更改时是否需要更新主页面** | **不需要** | **需要** |
| **等同的 Servlet 代码** | **`RequestDispatcher` 的 `include`** | **没有** |

**③ 选型建议**

- **一般情况下使用 `jsp:include` 动作**，因为**使用 `include` 指令时很难检测到被包含页面的变化从而决定何时进行主页的更新**。

**④ 何时必须用 `include` 指令**

> **只有当被包含的页面定义了主页面用到的字段或方法，或者所包含的文件设置了主页面的响应报头时，才应该使用 `include` 指令。**

**原文给出的"脚注"示例（必须用指令，不能换成动作）**

```jsp
<%!
    private int accessCount = 0;
%>
<a href="xxx">my</a>
已经访问次数: <%= ++accessCount%>
```

主页中直接在最底层引入该注脚页面：

```jsp
<%@ include file="xxx" %>
```

> [!warning] 易错点
> 原文说明：**此时不能替换为 `jsp:include` 动作，因为那样会导致所有引用该注脚的页面显示相同的访问计数**。
> （原因分析：用**指令**时，脚注代码被**复制进每个主页面**，每个主页面有**各自的 `accessCount` 实例变量**；用**动作**时，脚注是**同一个独立 Servlet**，所有主页面共享它的同一个计数变量。）

### 4.5 `jsp:forward` 转发请求

**① 完整语法（URL 可动态计算）**

```jsp
<jsp:forward page="<%=destination %>" />
```

**② 输出约束**

- **如果主页面使用了 `jsp:forward`，则主页面不能包含任何输出，任何输出都会被忽略**；
- **除非在该动作代码之前的输出已经占满缓冲区，则该动作失效，页面显示之前的输出。**

**③ 原文态度**

- **完全避免使用该语法**，因为它**导致引用它的页面不能有任何输出，这与 JSP 的优点矛盾**。

---

## 五、JavaBean 在 JSP 中的应用

> [!tip] 本节定位
> `jsp:useBean` / `jsp:getProperty` / `jsp:setProperty` 三个标准动作 + `scope` 共享 + 条件创建。

### 5.1 Bean 类的基本要求

- **Bean 类必须拥有一个零参数的（默认）构造函数。**
- **访问器命名**：

| 属性类型 | getter | setter |
|---|---|---|
| **普通型** | **`getXxx`** | **`setXxx`** |
| **布尔型** | **`isXxx`** | **`setXxx`** |

> [!warning] 与 [[Java编码规范]] 的冲突（跨文档对照）
> 编码规约（1.1 第 2 条）要求 **POJO 布尔字段不要加 `is` 前缀**（否则 [[RPC]] 框架反向解析会把 `isSuccess` 当成 `success`，导致序列化错误）；而 JSP/JavaBean 规范又要求 **boolean 的 getter 是 `isXxx()`**。
> ⇒ 结论：**字段名**不加 `is`（`private boolean success;`），**getter 仍写 `isSuccess()`**，两者并不冲突。

### 5.2 `jsp:useBean`：构建 bean

**① 完整语法**

```jsp
<jsp:useBean id="" class="" (type="" | beanName="" | scope="") />
```

**② 语义**

- 用于**载入将要用在 JSP 页面中的 bean**。
- 上面的语句表示：**实例化由 `class` 指定的类**，并且将实例化后的对象**绑定到 `_jspService` 方法的变量中**，**变量名字由 `id` 指示**。
- **对 `class` 一定要使用完全限定名，不管是否使用了 `<%@ page import="" %>` 导入包。**

**③ 等价代码**

```jsp
<jsp:useBean id="my" class="com.sjw.MyTest" />
```
等价于
```jsp
<% com.sjw.MyTest my = new com.sjw.MyTest(); %>
```

**④ 可选属性**

| 属性 | 说明 |
|---|---|
| **`scope`** | **将 bean 与其它页面关联起来**；**`jsp:useBean` 规定仅当不存在相同 `id` 和 `scope` 的 bean 时才实例化新的对象** |
| **`beanName`** | **既可以直接指定类名（同 `class`），也可以指定含有序列化 bean 对象的文件** |
| **`type`** | **声明 `class` 类型的超类** |

```jsp
<jsp:useBean id="thread1" class="myPack.MyClass" type="java.lang.Runnable" />
```
等价于
```jsp
<% java.lang.Runnable thread1 = new myPack.MyClass(); %>
```

> [!warning] 易错点
> **如果实际的类与 `type` 不兼容，则产生 `ClassCastException`。**

### 5.3 `jsp:getProperty`：访问属性

**① 完整语法**

```jsp
<jsp:getProperty name="" property="" />
```

- **`name`** 与 **`jsp:useBean` 中给定的 `id` 匹配**；**`property`** 指定需要的属性。
- **使用该语法前必须已经使用 `useBean` 创建了 bean 实例。**

**③ 等价代码**

```jsp
<jsp:getProperty name="book1" property="title" />
```
等价于
```jsp
<%= book1.getTitle() %>
```

### 5.4 `jsp:setProperty`：设置属性

> [!warning] 原文笔误
> 本节标题写作 **`jsp:setProerty`**，正确为 **`jsp:setProperty`**。

**① 完整语法**

```jsp
<jsp:setProperty name="" property="" value="" />
```

**② `value` 可动态计算**

- `value` 是 **JSP 动作属性中少数几个可用动态计算的**：

```jsp
value='<%=request.getParameter("id") %>'
```

> **注意：`value` 属性使用单引号代替两边的双引号**（因为内部表达式已用了双引号）。

**③ int 属性需要手工转换**

```jsp
<%
    int numItemOrder = 1;
    try {
        numItemOrder = Integer.parseInt(request.getParameter("numItem"));
    } catch ...
%>
<jsp:setProperty name="entry" property="numItem" value="<%=numItemOrder%>" />
```

**④ `param` 属性：自动类型转换（简化写法）**

```jsp
<jsp:setProperty name="entry" property="numItem" param="numItem" />
```

- **它将属性与请求参数关联，自动执行类型转换**。
- **如果请求参数的名和 bean 属性的名称相同，还可以省略 `param` 属性。**
- **当请求参数中没有指定的参数时，则不采取任何动作**（**系统不传递 `null` 到相关属性**）。

**⑤ 一次性关联所有属性**

```jsp
<jsp:setProperty name="" property="*" />
```

- **当某些参数缺失时，对某些属性不采取任何动作。**
- **一般避免使用自动类型转换，将 bean 属性都定义为 `String`。**
- 理由：**在使用自动类型转换时不能像手动转换那样防止不合法的值**，因此**使用自动类型转换时需要考虑错误页面的处理**。

### 5.5 共享 bean（`scope`）

**① 默认存储位置**

- **默认情况下，`jsp:useBean` 是作为方法 `_jspService` 中的局部变量来储存**，**但可以使用 `scope` 改变存储位置**。

**② 复用规则**

- **使用 `scope` 时，系统会先检查指定的位置是否存在指定名称的 bean，仅当系统找不到现有的 bean 时，才会创建新的 bean。**

**③ 四个标准共享位置**

| `scope` | 存储位置 | 访问方式 | 共享范围 |
|---|---|---|---|
| **`page`（默认值，同完全省略 scope）** | **处理当前请求期间**：除绑定到局部变量外，**同时被放在 `pageContext` 中** | **`pageContext.getAttribute`** | **不共享** —— 由于**每个页面和每个请求都有不同的 `pageContext` 对象**，所以 `scope="page"` 表示**针对每个请求创建新的 bean** |
| **`request`** | 除绑定到局部变量外，**放在 `HttpServletRequest` 对象中** | **`getAttribute`** | **在 `jsp:include`、`jsp:forward`，或 `RequestDispatcher` 的 `include` 和 `forward` 方法时，两个 JSP 页面，或 JSP 页面和 Servlet 将共享请求对象** |
| **`session`** | 除绑定到局部变量外，**储存到与当前请求关联的 `HttpSession` 对象中** | **`getAttribute`** | 同一会话 |
| **`application`** | 除绑定到局部变量外，**储存在 `ServletContext` 中** | **`getAttribute`** | 整个 Web 应用 |

> [!warning] 易错点
> **在不同作用域中储存 bean 时，每个 bean 一定要使用不同的名字（`id`）。否则，服务器会发生混乱并取回错误的 bean。**

### 5.6 根据条件创建 bean

**① 语法（带体的 useBean）**

```jsp
<jsp:useBean ...>
    statements
</jsp:useBean>
```

- **语句只在创建新的 bean 时执行；如果使用已有的 bean，则不执行。**

**② 应用场合**

- 由于 **`jsp:useBean` 使用默认的构造函数**，因此**常需要在 bean 创建之后修改它的属性**。
- 为了**模拟构造函数**，应该**只在 bean 首次创建时执行这些修改**，而**不应该在访问现存（或更新后）的 bean 时执行**。
- **多个页面可以在 `jsp:useBean` 标签中间包含 `jsp:setProperty` 语句。** `statements` 是多条语句。

---

## 六、Servlet 和 JSP 的集成

> [!tip] 本节定位
> **[[MVC]] 落地**：Servlet 造数据、`setAttribute` 存好、`forward` 到 JSP；JSP 只负责展示，不创建对象。

### 6.1 使用 MVC 方式集成

- **MVC 的主要作用是将"创建和操作数据的代码"与"表达数据的代码"分离。**

### 6.2 在 Servlet 中储存由 JSP 页面在当前请求中使用的数据

```java
// Servlet 端
ValueObject value = new ValueObject();
request.setAttribute("key", value);
```

```jsp
<%-- JSP 端 --%>
<jsp:useBean id="key" type="somePack.ValueObject" scope="request" />
```

- 也可**将其储存在 `session`、`servletContext` 中**，对应 JSP 页面的 `scope` 为 **`session` / `application`**。

### 6.3 转发请求到 JSP 页面

**① 使用 `RequestDispatcher` 的 `forward` 方法**

- **`RequestDispatcher` 的获取需要使用 `ServletRequest` 的 `getRequestDispatcher` 方法并提供相对地址**；
- **可以是 `WEB-INF` 目录中的地址**。

**② 放置在 WEB-INF 的时机**

- **如果 JSP 页面只在由 Servlet 生成的数据的上下文中才有意义，则可以将页面放在 `WEB-INF` 中，防止客户访问。**

**③ 转发到静态资源**

- **对于 GET 请求，可以转发到静态 HTML，完全合法**，因为**转发请求的方式与最初请求的方式相同**。
- **但对于 POST 请求，不能直接转发给静态 HTML 页面**；处理方式：**只需要将 HTML 页面的扩展名改为 `.jsp` 即可**。

**④ 用重定向（`response.sendRedirect`）代替转发：三点差异**

| # | 差异 | `sendRedirect`（重定向） | `forward`（转发） |
|---|---|---|---|
| 1 | **过程** | **需要客户连接到新的资源**：服务器返回响应 **302** 到客户端，客户端再通过 **`Location` 响应报头**请求新地址，服务器根据请求再次返回内容 | **完全在服务器上进行处理** |
| 2 | **请求数据** | **不自动保留所有的请求数据** | **保留** |
| 3 | **最终 URL** | **产生不同的最终 URL** | **维护最初的 Servlet 的 URL** |

- **在使用基于会话的数据共享时，使用重定向更好。**

> [!note] 与 [[Commons-HttpClient]] 11.13 的呼应
> 重定向报文就是 11.13 里那个 **`HTTP/1.1 302 Moved` + `Location: ...`**；HttpClient 的 `setFollowRedirects(true)` 做的正是这里"客户端再通过 Location 请求新地址"这一步。

### 6.4 从 bean 中提取数据（JSP 的正确姿势）

**① JSP 页面从不创建对象**

> **Servlet，而非 JSP 页面，应该创建所有的数据对象。**

- 为保证 JSP 页面不会创建对象，**应该使用 `<jsp:useBean ... type="..." />` 代替 `<jsp:useBean ... class="..."/>`**：
  - 使用 **`type`**：**只是查找指定范围中是否存在 bean，如果不存在则抛出异常**；
  - 使用 **`class`**：**会新建 bean**。

**② JSP 页面不应该修改对象**

- 因此**只应该使用 `jsp:getProperty`，不应该使用 `jsp:setProperty`**。

### 6.5 目的页面中相对 URL 的解释（高频陷阱）

- **如果转发的页面（或重定向的页面）使用图像或样式表的相对 URL**，那么这些 URL 应该是：
  - **`forward` 转发** ⇒ **相对于 Servlet 的 URL**；
  - **`sendRedirect` 重定向** ⇒ **相对于服务器的根目录**；
  - **都不是相对于转发到的 JSP 页面的位置。**
- 例：转发后的 JSP 页面中有 `<a href="a.html"></a>`，**如果通过转发请求访问这个 JSP，那么根据相对于初始 Servlet 的 URL 进行解释，肯定会错误。**
- **简单的解决方法：给出完整路径 `/path/a.html`。**

---

## 七、EL 表达式

> [!tip] 本节定位
> EL 是 **`jsp:useBean` + `jsp:getProperty` 的替代品**：更短、支持嵌套属性与集合。核心是作用域查找顺序与隐式对象。

### 7.1 使用 EL 的意义

- 在 JSP 页面中呈现结果时，使用的 **`jsp:useBean` 和 `jsp:getProperty` 元素比较冗长**；
- 并且 **`jsp:getProperty` 只支持简单的 bean 属性访问**，**如果属性是集合或另外的 bean，那么对"子属性"的访问则需要用到复杂的 Java 语法**。
- ⇒ **因此，它是 `<jsp:useBean>` 的代替。**

### 7.2 EL 的语法

**① 基本形式**

```
${expression}
```

- **这些 EL 元素可以出现在常规文本或 JSP 标签属性中**，只要这些 JSP 标签属性**允许常规 JSP 表达式**（如 **`include` 和 `forward` 的 `page` 属性**）。

```jsp
<UL>
    <LI>name: ${expression}
</UL>
<jsp:include page="${express}" />
```

- **在标签属性中使用 EL 时，可使用多个 EL（有可能与静态文本混合在一起），结果被拼接成字符串：**

```jsp
<jsp:include page="${expr1}blah${expr2}" />
```

**② 特殊字符转义**

| 需求 | 写法 |
|---|---|
| 希望 `${` 出现在页面的输出中 | 在 JSP 页面中使用 **`\${`** |
| 在 EL 中使用单引号 | **`\'`** |
| 在 EL 中使用双引号 | **`\"`** |

### 7.3 停用 EL 的四种方式

> 背景：**只有 JSP 2.0 支持 EL**，先前版本的 JSP 中含有 EL 的关键字，放入到 JSP 2.0 的服务器中会出现问题，因此需要停用。

| 层级 | 方式 | 说明 |
|---|---|---|
| **① 整个 Web 应用** | 由 `web.xml` 引用的 **Servlet 规范版本**决定 | **引用 2.3 或更早（即 JSP 1.2 或更早）⇒ JSP 2.0 EL 自动停用**；**使用 2.4 或之后 ⇒ 自动激活** |
| **② 多个 JSP 页面** | 在 `web.xml` 中加入 **`jsp-property-group`** | 指定应忽略哪些页面的 EL |
| **③ 个别页面** | **`page` 指令** | **`<%@ page isELEnabled="false" %>`** |
| **④ 个别表达式** | 把 `$` 替换成 HTML 字符实体 | 见下方 |

**② 的完整配置**

```xml
<jsp-property-group>
    <url-pattern>/legacy/*.jsp</url-pattern>
    <el-ignored>true</el-ignored>
</jsp-property-group>
```

> [!warning] 为什么 `isELEnabled` 不够好（核心考点）
> **`isELEnabled` 属性是 JSP 2.0 引入的，不能支持 JSP 1.2 或更早的版本**，因此**不能使用这项技术让同一 JSP 页面不加修改地运行在新的和较老的版本上** ⇒ **`jsp-property-group` 才是合适的选择。**

**④ 个别表达式的处理**

- 假设希望将含有 `${` 的 JSP 页面用在 JSP 2.0 的多个地方且不做上面的修改，此时**可以将 `$` 替换成相应的 HTML 字符实体**：
  - **在 ISO-8859-1 中其对应 `&#36;`**（原文写作 `$#36;`，**`&` 被误写成 `$`**，为笔误）。
  - 因此**可以将 `${blah}` 替换为 `&#36;{blah}`，之后 HTML 页面会向用户展示 `${blah}`**。
- **注意事项**：
  - **字符实体是在浏览器端转换而成而非服务器端**，因此**这项技术只能用于 HTML 页面**；
  - **在 JSP 页面中，`${` 只需替换为 `/${` 即可。**

### 7.4 访问作用域变量

**① 作用域变量的来源**

- 使用 MVC 方案时，**由一个 Servlet 创建数据，之后使用 `forward` 或 `sendRedirect` 将控制权转移给相应的 JSP 页面**。
- 为了让 JSP 页面访问到这些数据，**该 Servlet 需要使用 `setAttribute` 将数据存储在某个标准位置：`request`、`session`、`servletContext`** —— **处于这些位置的对象称作"作用域变量"**。
- **也可以将变量储存在 `pageContext` 中，但由于 Servlet 和 JSP 不共享 `pageContext` 对象，因此这样做一般没意义。**

**② 查找顺序（核心考点，必背）**

> **`${name}` 表示在 `PageContext`、`HttpServletRequest`、`HttpSession` 和 `ServletContext`（依照列出的次序）依次查找名为 `name` 的属性。**

- **如果找到该属性，则调用它的 `toString` 方法返回结果**；
- **如果没找到，则返回空字符串**（**不是 `null` 或错误消息**）。

**等价写法对比**

```
${name}   <%= pageContext.findAttribute("name") %>   （但后者在没找到时返回 null）
```

> [!note] 关键结论
> **`pageContext.findAttribute()`** 表示**在各个作用域分别查找属性**；**`pageContext.getAttribute()`** 表示**只在 `pageContext` 查找属性**。
> 更冗长的替代是：`<jsp:useBean id="name" type="..." scope="..." />`

**③ 变量命名约束**

- **EL 表达式的变量名必须是合法的 Java 变量名**，因此在 Servlet 端**应避免使用那些允许出现在字符串中但不允许出现在变量名中的字符**，如**小数点、空格、短线**等。

### 7.5 访问 bean 属性

**① 反射实现**

当使用 `${customer.firstName}` 时，**JSP 使用反射技术**，该代码可以被替换为：

```jsp
<%@ page import="sjw.NameBean" %>
<% NameBean person = (NameBean) pageContext.findAttribute("customer"); %>
<%= person.getFirstName() %>
```

> [!warning] 原文笔误
> 上例原文将变量写作 **`persion`**（应为 **`person`**），照抄时务必修正。

**② 嵌套属性**

- **使用 EL 也能访问嵌套属性**，如：**`${customer.address.zipCode}`**。

**③ 点号记法与数组记法**

- **`${name.property}` 等价于 `${name["property"]}`。**
- 区别：

| 记法 | 能力 |
|---|---|
| **数组记法 `[]`** | **方括号内可以是一个变量**；**可以访问那些未按照 Java 命名规范命名的变量** |
| **点号记法 `.`** | **只能是一个字面值** |

### 7.6 访问集合

> **当作用域变量指向数组、`List` 或 `Map` 时，EL 可以使用相同的方式访问不同类型的集合。**

| 类型 | 示例 |
|---|---|
| **数组** | `${customerNames[0]}` |
| **`List`** | `${supplierNames[0]}` |
| **`Map`** | `${state["china"]}` 或者 **`${state.china}`**（**此时要求 Map 的键满足 Java 变量命名规范**） |

- 通用形式：**`${attr[entryName]}`**

### 7.7 引用隐式对象

**① `pageContext`**

- **因为 `pageContext` 拥有其他八个隐式对象的属性**（即 **`getRequest`、`getResponse`、`getSession`、`getOut` 和 `getServletContext` 方法**），因此可以输出当前会话 ID：

```
${pageContext.session.id}
```

**② `param` 和 `paramValues`**

- 这两个对象**允许访问基本的请求参数值（`param`）或请求参数值的数组（`paramValues`）**。
- **`${param.custID}`** 输出 `custID` 请求参数的值（**如果参数不存在，则返回空字符串，而非 `null`**）。
- **`paramValues` 用于查找参数对应多个值的情况**，如复选框：

```html
<input type="checkbox" name="habit" value="Reading"/>看书
<input type="checkbox" name="habit" value="Game"/>游戏
<input type="checkbox" name="habit" value="Travel"/>旅游
<input type="checkbox" name="habit" value="Music"/>听音乐
<input type="checkbox" name="habit" value="Tv"/>看电视
```

| 表达式 | 返回值 |
|---|---|
| `${paramValues.habit[0]}` | **`Reading`** |
| `${paramValues.habit[1]}` | **`Game`** |
| … | 依次类推 |

**③ `header` 和 `headerValues`**

- 这两个对象**分别访问 HTTP 请求报头的主要值以及全部值**。
- **当请求报头的名字是非法的 Java 命名规范时**（如报头 **`Accept-Encoding`**），**使用 `${header["Accept-Encoding"]}` 代替点号标记法**。

**④ `cookie`**

- **`${cookie.userCookie}` 的返回值是 `Cookie` 对象而不是值**。
- **如果要访问 cookie 的值，则需要使用 Cookie 类标准的 `value` 属性（即 `getValue` 方法）**：

```
${cookie.userCookie.value}
```

- **（如果没有找到 `userCookie` 则返回空字符串。）**

**⑤ `initParam`**

- **`initParam` 对象允许访问上下文初始化参数**：

```
${initParam.defaultColor}
```

**⑥ 作用域限定对象**

- **`pageContext`、`requestScope`、`sessionScope`、`applicationScope`**（原文写作 `appliactionScope`，为笔误）—— **这些表达式对象限定系统在什么地方查找作用域变量**。

| 表达式 | 查找范围 |
|---|---|
| `${name}` | **依次**在 `PageContext`、`HttpServletRequest`、`HttpSession`、`ServletContext` 中查找，**返回所找到的第一个匹配项** |
| `${requestScope.name}` | **只会在 `HttpServletRequest` 中查找** |

### 7.8 条件求值

```
${test ? expression1 : expression2}
```

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> 1. JSP 页面在什么条件下才会被转换成 Servlet 并编译？服务器重启后第一次请求，哪些步骤"有"、哪些"无"？
> 2. JSP 生成的 Servlet 用什么方法响应请求？初始化和销毁方法叫什么？实现哪个接口？
> 3. 模板文本的两个例外是什么？服务端注释与 HTML 注释的区别（view Source 能否看到）？
> 4. `<%= %>`、`<%! %>`、`<% %>` 三种脚本分别生成到 Servlet 的哪里？`<%= %>` 能不能写分号？
> 5. 三种脚本对应的 XML 标签是什么？XML 语法的两个约束（整页一致、大小写敏感）？标签内容含 `<` 怎么办？
> 6. 九大内置对象是哪九个？`page` 是什么？`application` 等价于什么？`exception` 指什么？
> 7. `out` 是什么类型？在 JSP 中正确获取 `JspWriter` 的方法是什么？直接用 `response.getWriter()` 会怎样？
> 8. Servlet 转发到 JSP 时，两者共享 `pageContext` 吗？为什么？
> 9. 为什么 JSP 中使用任何类都要引用包名（默认包会怎样）？
> 10. 为什么 Servlet 生成的 HTML 不能使用相对 URL？为什么放在 JSP 里就可以？
> 11. scriptlet 中"最低 8K 之后再发送响应报头"为什么合法？`JspWriter` 起什么作用？如何在 JSP 中停止执行？
> 12. 声明 `<%! %>` 中为什么不能访问内置对象？为什么不能覆盖 `init()`/`destroy()`？
> 13. `<%! private int accessCount = 0; %>` + `<%= ++accessCount %>` 为什么不是线程安全的？分布式集群下应该怎么做？
> 14. page 指令的两种形式？引号规则？`page` 与 `include` 指令的放置位置？
> 15. 为什么 page 指令不能被 `if` 条件化？替代写法是什么？
> 16. `import` 属性有什么特殊地位？
> 17. `contentType` 与 `pageEncoding` 的分工（两次编码）？`response.setContentType()` 与指令的覆盖关系？缓冲溢出的影响？
> 18. 用 JSP 导出 Excel 的关键两行（contentType + Content-Disposition）？不加 setHeader 会怎样？导出的"Excel"本质是什么？
> 19. `session="false"` 的真实语义是什么？它能不能禁止会话跟踪？高流量站点的收益？
> 20. `buffer` 的默认值是多少？`buffer="none"` 对报头设置位置有什么要求？
> 21. `autoFlush="false"` 的行为？`buffer="none"` 时它合不合法？`false` 的两个用途？
> 22. `errorPage` / `isErrorPage` 的作用？错误页面放哪里？为什么客户看不到错误页面的 URL？web.xml 的 `<error-page>` 怎么配？
> 23. `jsp:include` 动作与 `include` 指令的 7 项对比（时机/内容/Servlet 数量/响应报头/字段方法/是否需更新/等价代码）？
> 24. 一般情况下推荐用哪个？什么情况下必须用 `include` 指令？脚注计数器的例子说明了什么？
> 25. `jsp:include` 的 `page` URL 不以斜杠开头 vs 以斜杠开头，分别相对于哪里？浏览器端 `<img src>` 相对于哪里？
> 26. `flush` 属性的默认值？被包含页面为什么不能输出完整 HTML？
> 27. `jsp:param` 的作用范围？主页面能看到 `jsp:param` 传的参数吗？同名参数谁优先？
> 28. `jsp:forward` 的输出约束？原文对它持什么态度？
> 29. JavaBean 的构造器要求？boolean 的 getter 命名？与编码规约"布尔字段不加 is"是否冲突？
> 30. `jsp:useBean` 的 `class` / `type` / `beanName` / `scope` 各是什么？`type` 不兼容会抛什么异常？`class` 为什么要写全限定名？
> 31. `jsp:getProperty` 的等价 Java 代码？使用前的前提？
> 32. `jsp:setProperty` 的 `value` 动态值为什么要换单引号？`param` 属性做了什么？请求参数缺失时的行为？
> 33. `property="*"` 的作用与风险？为什么建议 bean 属性都定义为 String？
> 34. 四个 `scope` 各自的存储位置与共享范围？为什么 `scope="page"` 等于不共享？不同作用域的 bean 为什么要不同 id？
> 35. 带体的 `<jsp:useBean>...</jsp:useBean>` 中语句何时执行？用来模拟什么？
> 36. MVC 中 Servlet 与 JSP 的职责划分？Servlet 怎么存数据、JSP 怎么取？
> 37. 转发到静态 HTML：GET 与 POST 的差异？POST 的处理办法？
> 38. `sendRedirect` 与 `forward` 的三点差异（302/Location、请求数据、最终 URL）？什么时候更适合用重定向？
> 39. 为什么 JSP 端应该用 `type` 而不是 `class`？为什么只用 `jsp:getProperty` 不用 `jsp:setProperty`？
> 40. 转发/重定向后页面里相对 URL 相对于谁？简单解决办法？
> 41. EL 解决了 `jsp:useBean`/`jsp:getProperty` 的哪两个问题？
> 42. `${name}` 的查找顺序？找不到时返回什么（与 `findAttribute` 的区别）？
> 43. `pageContext.findAttribute()` 与 `getAttribute()` 的区别？
> 44. `${name.property}` 与 `${name["property"]}` 的等价关系与差异？嵌套属性怎么写？
> 45. EL 访问数组 / List / Map 的写法？Map 用点号记法的前提？
> 46. EL 的隐式对象：`param` / `paramValues` / `header` / `headerValues` / `cookie` / `initParam` 各访问什么？`${cookie.userCookie}` 返回的是值还是对象？
> 47. 请求头名不合法（如 `Accept-Encoding`）时怎么写？
> 48. 停用 EL 的四种方式？为什么 `isELEnabled="false"` 不如 `jsp-property-group`？
> 49. 想把 `${` 显示到页面上，HTML 页面与 JSP 页面分别怎么处理？字符实体在哪一端转换？
> 50. 本文标注的原文笔误有哪些（`fasle`、`getWrtiter`、`jsp:setProerty`、`persion`、`appliactionScope`、`$#36;`、脚本元素第 6 条缺失）？

## 相关笔记

- [[Servlet]]
- [[Java]]
- **JavaWeb**
- [[MVC]]
- **JavaBean**
- **EL表达式**
- [[Commons-HttpClient]]
- [[Java编码规范]]
- [[HTTP]]
- **Cookie**
