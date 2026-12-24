---
title: Apache HttpCore Tutorial（HttpCore 官方教程）
source: "httpcore-tutorial.pdf"
author: "Oleg Kalnichevski"
tags:
  - 后端开发
  - Java网络
  - HttpCore
  - NIO
  - HTTP协议
  - 复习笔记
date: 2026-09-24
type: review-note
pages: 51
status: 精读完成
rating: 核心必复习
source_chars: 123788
---

# Apache HttpCore Tutorial（HttpCore 官方教程）

> [!abstract] 全文主线
> 本教程回答一个问题：**在不引入 HttpClient、不引入 Servlet 容器的前提下，如何用最少的代码把 HTTP 协议「跑起来」**。
> 全文沿四条主线推进：
> 1. **报文模型层（第 1 章）**——`HttpRequest` / `HttpResponse` / `[[HttpEntity]]` 的对象模型，以及「协议拦截器 + **HttpProcessor** 责任链 + **HttpContext** 执行上下文」这套横切机制。这是阻塞与非阻塞两套模型**共用的底座**。
> 2. **阻塞IO 模型（第 2 章）**——`DefaultBHttpServerConnection` / `DefaultBHttpClientConnection` 两阶段收发（先 head 后 body）、`HttpService` / `HttpRequestExecutor`、连接持久化与连接池、`[[TLS]]`、嵌入式服务器。适用并发连接数 < 1000 且连接大部分时间在传数据。
> 3. **[[NIO]] 模型（第 3 章）**——`[[IOReactor]]`（`ListeningIOReactor` / `ConnectingIOReactor`）、`IOEventDispatch`、`IOSession` 事件掩码与缓冲、`NHttpServiceHandler` / `NHttpClientHandler`、非阻塞内容传输与 `HttpAsyncContentProducer`、连接池、流水线、`SSLIOSession`、嵌入式非阻塞服务器。适用连接多数空闲的场景。
> 4. **报文解析框架（第 4 章）**——`HttpMessageParser` / `HttpMessageWriter`、`SessionInputBuffer` / `SessionOutputBuffer`、`LineParser`、按需解析头部（`FormattedHeader`）。这是「为什么 HttpCore 又小又快」的答案。
>
> 一句话结论：**HttpCore 是传输层组件库，不是 HttpClient 的替代品，也不是 Servlet API 的替代品**；它只做「把字节流和 HTTP 报文互相转换 + 把连接管理好」这两件事，路由、重定向、Cookie、认证等高层语义一概不做。

> [!tip] 复习建议
> - 第 3 章（p18-p41）占全书近一半篇幅，是真正的重点；`IOSession` 状态机与 `NHttpServiceHandler` 回调序列必须能默写。
> - 第 2 章与第 3 章**成对复习**：同一个能力（建连、收发报文、内容传输、关闭）在两套模型下的 API 名字完全不同，本笔记中所有对比表格都是为此准备的。
> - 第 4 章是「调优入口」：`ConnectionConfig` / `MessageConstraints` / `HttpParams` 里的每一个数值都有实际含义，别只记类名。

## 目录概览

| 章节 | 主题 | 页码 | 关键 API |
|---|---|---|---|
| Preface | HttpCore 的 Scope / Goals / NOT | p4 | — |
| 1 | Fundamentals（**报文模型**、协议处理器、执行上下文） | p5-p9 | `BasicHttpRequest`、`HttpEntity`、`HttpProcessorBuilder`、`HttpCoreContext` |
| 2 | Blocking I/O model（**阻塞IO**） | p10-p17 | `DefaultBHttpServerConnection`、`HttpService`、`HttpRequestExecutor`、`BasicConnPool` |
| 3 | Asynchronous I/O based on [[NIO]] | p18-p41 | `DefaultListeningIOReactor`、`IOEventDispatch`、`NHttpServiceHandler`、`SSLIOSession` |
| 4 | Advanced topics（**报文解析**框架） | p42-p47 | `HttpMessageParser`、`SessionInputBuffer`、`LineParser`、`FormattedHeader` |

> [!info] 建议复习原书图表：目录页（p1-p3）
> 该目录页本身就是一张「能力地图」；核心结论是**第 3 章的篇幅（p18-p41，24 页）是第 2 章（p10-p17，8 页）的三倍**——官方用篇幅明确告诉你：HttpCore 的设计重心在非阻塞模型。

---

## 前言与全书定位（p4）

> [!abstract] 前言主线
> HttpCore 是一组「实现了 HTTP 协议最基础部分、但足以开发完整客户端/服务端 HTTP 服务」的组件，且 footprint（体积/内存占用）最小。

### HttpCore 的定位三问（p4）

| 维度 | 官方表述 | 解读 |
|---|---|---|
| **Scope（范围）** | ① 为 client / proxy / server 端 HTTP 服务提供**一致的 API**；② 为**同步与异步**服务提供一致 API；③ 一组基于**阻塞（classic）与非阻塞（NIO）**两种 I/O 模型的底层组件 | 关键词是「一致」与「底层」：同一套报文模型与拦截器链，同时支撑两套 I/O 模型 |
| **Goals（目标）** | ① 实现**最基础的** HTTP 传输语义；② 在**性能**与 **API 清晰度/表达力**之间取得平衡；③ **小且可预测**的内存占用；④ **自包含**库（除 JRE 外无外部依赖） | 内存占用「可预测」是硬指标——这与第 4 章的按需解析、缓冲区参数直接相关 |
| **is NOT（不是什么）** | ① **不是 HttpClient 的替代品**；② **不是 Servlet API 的替代品** | HttpClient 负责连接管理/路由/重定向/Cookie/认证；Servlet API 负责会话、部署描述符、Web 容器生命周期。HttpCore 两者都不管 |

> [!warning] 最常考的定位题
> 「能否用 HttpCore 替代 HttpClient 发请求？」——**不能**。
> HttpClient 建立在 HttpCore 之上，额外提供：连接路由、连接管理器与池化策略、重定向处理、Cookie 管理、认证方案（Basic/Digest/NTLM 等）、响应缓存。
> HttpCore 只提供到「把 `HttpRequest` 序列化到 socket、把 socket 上的字节反序列化成 `HttpResponse`、并管理这条连接的生命周期」为止。

> [!note] 为什么「自包含（no external dependencies beyond JRE）」很重要
> 这意味着 HttpCore 可以作为**嵌入式组件**被塞进任何 Java 程序（测试桩、Mock 服务器、代理、网关），不会引入 commons-logging / SLF4J 之类的依赖冲突。第 2.6 节的嵌入式服务器（`HttpServer` 一族）正是靠这一点成立。

---

## 正文

### 第 1 章 Fundamentals（p5）

> [!abstract] 本章主线
> 第 1 章与 I/O 模型无关，讲的是**两套模型共享的对象模型与横切机制**：
> 报文（head = 起始行 + 头部集合，body 可选）→ 实体（三种来源：streamed / self-contained / wrapping）→ 协议拦截器与 `[[HttpProcessor]]` 责任链 → `[[HttpContext]]` 执行上下文。
> 这四件事在第 2 章（阻塞）和第 3 章（非阻塞）里**原样复用**，所以本章是后面所有内容的词汇表。

> [!tip] 复习抓手
> 本章只要记住三句话：
> 1. 报文对象模型「紧贴」RFC 定义（请求行/状态行 + 头部 + 可选实体）。
> 2. 拦截器是对**某一个协议侧面**的实现，多个拦截器构成责任链；**顺序在大多数情况下不重要，但有依赖时必须按执行顺序添加**。
> 3. `HttpContext` 就是个 `Map<String, Object>`，**不是线程安全的**。

#### 1.1 HTTP messages（p5）

> [!note] 核心考点
> HTTP 报文 = **报文头（header）** + **可选的报文体（body）**。
> - 请求头 = **请求行（request line）** + 一组头部字段
> - 响应头 = **状态行（status line）** + 一组头部字段
> - **所有 HTTP 报文都必须包含协议版本**；部分报文可以携带内容体。
>
> HttpCore 定义的 HTTP 报文对象模型**紧贴**这一定义，并为报文元素的**序列化（formatting）与反序列化（parsing）**提供了完善支持。

##### 1.1.1 Structure（p5）

| 报文种类 | 首行名称 | 首行内容 | 是否必须有版本 | body |
|---|---|---|---|---|
| 请求 | request line | `方法 资源标识符 协议版本` | 是 | 可选（POST/PUT 常见） |
| 响应 | status line | `协议版本 状态码 原因短语` | 是 | 通常有，但有例外 |

> [!warning] 易错点：三种「通常有 body 但没有」的响应
> 官方明确列出的例外：**对 HEAD 方法的响应**、**204 No Content**、**304 Not Modified**、**205 Reset Content**。
> 这些响应**不带实体**，`response.getEntity()` 返回 `null`。写服务端代码时若不做 `null` 判断直接 `EntityUtils.toString(response.getEntity())` 会 NPE。

##### 1.1.2 Basic operations（p5）

本节三个子小节：请求报文、响应报文、报文的公共属性与方法。

###### 1.1.2.1 HTTP request message（p5）

请求是客户端发给服务端的报文，第一行包含：要施加到资源上的**方法**、资源的**标识符**、使用的**协议版本**。

```java
HttpRequest request = new BasicHttpRequest("GET", "/",
    HttpVersion.HTTP_1_1);              // 构造：方法 GET、URI /、版本 HTTP/1.1
System.out.println(request.getRequestLine().getMethod());   // 取方法
System.out.println(request.getRequestLine().getUri());      // 取 URI
System.out.println(request.getProtocolVersion());           // 取协议版本
System.out.println(request.getRequestLine().toString());    // 整个请求行
```

`stdout >`

```
GET
/
HTTP/1.1
GET / HTTP/1.1
```

> [!note] 关键结论
> `BasicHttpRequest` 的构造参数顺序是 `(method, uri, version)`；`getRequestLine()` 返回 `RequestLine` 对象，方法、URI、版本三个维度分别由 `getMethod()` / `getUri()` / `getProtocolVersion()` 提供，其中**协议版本在 `HttpRequest` 上也有直接的 `getProtocolVersion()`**。

###### 1.1.2.2 HTTP response message（p5-p6）

响应是服务端收到并解释请求后回给客户端的报文，首行由**协议版本 + 数字状态码 + 关联的文本短语**组成。

```java
HttpResponse response = new BasicHttpResponse(HttpVersion.HTTP_1_1,
    HttpStatus.SC_OK, "OK");                        // 版本、状态码、原因短语
System.out.println(response.getProtocolVersion());          // HTTP/1.1
System.out.println(response.getStatusLine().getStatusCode());   // 200
System.out.println(response.getStatusLine().getReasonPhrase()); // OK
System.out.println(response.getStatusLine().toString());        // HTTP/1.1 200 OK
```

`stdout >`

```
HTTP/1.1
200
OK
HTTP/1.1 200 OK
```

> [!tip] 记忆点
> `HttpStatus.SC_OK` 是常量 **200**；`getStatusLine()` 与 `getRequestLine()` 对称，分别拆出 `getStatusCode()` / `getReasonPhrase()`。

###### 1.1.2.3 HTTP message common properties and methods（p6-p7）

报文可携带若干描述自身属性的头部（如 content length、content type）。HttpCore 提供**取、增、删、枚举**头部的方法。

```java
HttpResponse response = new BasicHttpResponse(HttpVersion.HTTP_1_1,
    HttpStatus.SC_OK, "OK");
response.addHeader("Set-Cookie",
    "c1=a; path=/; domain=localhost");                     // 第一条 Set-Cookie
response.addHeader("Set-Cookie",
    "c2=b; path=\"/\", c3=c; domain=\"localhost\"");       // 第二条（内含两个元素）
Header h1 = response.getFirstHeader("Set-Cookie");         // 取第一个
System.out.println(h1);
Header h2 = response.getLastHeader("Set-Cookie");          // 取最后一个
System.out.println(h2);
Header[] hs = response.getHeaders("Set-Cookie");           // 取全部（数组）
System.out.println(hs.length);
```

`stdout >`

```
Set-Cookie: c1=a; path=/; domain=localhost
Set-Cookie: c2=b; path="/", c3=c; domain="localhost"
2
```

**高效方式：用 `HeaderIterator` 接口获取某类型的全部头部。**

```java
HeaderIterator it = response.headerIterator("Set-Cookie");
while (it.hasNext()) {
    System.out.println(it.next());
}
```

`stdout >`

```
Set-Cookie: c1=a; path=/; domain=localhost
Set-Cookie: c2=b; path="/", c3=c; domain="localhost"
```

**解析为独立的 header element（头部元素）：用 `BasicHeaderElementIterator` 包装 headerIterator。**

```java
HeaderElementIterator it = new BasicHeaderElementIterator(
        response.headerIterator("Set-Cookie"));
while (it.hasNext()) {
    HeaderElement elem = it.nextElement();
    System.out.println(elem.getName() + " = " + elem.getValue());
    NameValuePair[] params = elem.getParameters();
    for (int i = 0; i < params.length; i++) {
        System.out.println(" " + params[i]);
    }
}
```

`stdout >`

```
c1 = a
 path=/
 domain=localhost
c2 = b
 path=/
c3 = c
 domain=localhost
```

> [!note] 关键结论：两级拆分
> 一次 `Set-Cookie` 头部可以被拆成**多个 header element**（上例中第二条 `Set-Cookie` 含 `c2`、`c3` 两个元素），每个 element 再拆出 `getName() = "c2"` 与若干 `NameValuePair` 参数（`path=/`、`domain=localhost`）。
> 注意 `c1` 与 `c3` 的参数列表不同——**参数属于 element，不属于 header**。

> [!warning] 性能要点：**按需解析（lazy parsing）**
> HTTP 头部**只在被访问时才被 tokenize 成独立的 header element**。
> 通过 HTTP 连接收到的头部在内部**以字符数组（array of characters）形式存储**，只有当你访问其属性时才惰性解析。
> 这既是第 4.1.4 节「HTTP header parsing on demand」的实现基础，也是 HttpCore「小且可预测的内存占用」这一目标的直接体现。

##### 1.1.3 HTTP entity（p7）

HTTP 报文可以携带与请求或响应关联的内容实体（entity）。实体是**可选的**：
- **使用实体的请求**称为 **entity-enclosing requests**（实体封装请求）。HTTP 规范定义了**两个**实体封装方法：**POST** 和 **PUT**。
- 响应**通常**被期望包含内容实体，例外见 1.1.1。

**HttpCore 按内容来源把实体分为三类：**

| 类型 | 内容来源 | 是否可重复（repeatable） | 典型场景 |
|---|---|---|---|
| **streamed** | 从流中接收，或即时生成；**特别包括从连接上接收的实体** | **通常不可重复** | 服务端收到的请求体、客户端收到的响应体 |
| **self-contained** | 在内存中，或通过独立于连接/其他实体的方式获得 | **通常可重复** | `ByteArrayEntity`、`StringEntity`、`FileEntity` |
| **wrapping** | 从**另一个实体**获得 | 取决于被包装者 | `HttpEntityWrapper`、`BufferedHttpEntity` |

###### 1.1.3.1 Repeatable entities（p7）

实体可以是**可重复的**（内容可以被读多次）。**只有 self-contained 实体才可能可重复**（如 `ByteArrayEntity`、`StringEntity`）。

> [!warning] 反直觉结论
> 「可重复」不是接口开关，而是**由内容来源决定的属性**。从连接读来的 streamed 实体**一定不可重复**——因为流已经被消费掉了。
> 想让不可重复实体变可重复，唯一办法是用 `BufferedHttpEntity` 把它**缓冲进内存**（见 1.1.4.7）。这在需要重试请求时是刚需。

###### 1.1.3.2 Using HTTP entities（p7-p8）

实体既可表示二进制内容也可表示字符内容，因此**支持字符编码**（用于后者）。
实体在两种时机被创建：① 执行一个带内容的请求时；② 请求执行成功、响应体被用来把结果送回客户端时。

**读取实体内容的两种方式：**

| 方式 | 方法 | 语义 |
|---|---|---|
| 拉 | `HttpEntity#getContent()` → `java.io.InputStream` | 自己读流 |
| 推 | `HttpEntity#writeTo(OutputStream)` | 把内容写进给定流，**全部写完才返回** |

> [!warning] 易错点：`getContent()` 可能抛 `UnsupportedOperationException`
> 某些**非流式（self-contained）实体**可能无法高效地把自己表达为 `java.io.InputStream`。
> 官方明确规定：**这类实体只实现 `writeTo(OutputStream)` 是合法的，并可以从 `getContent()` 抛出 `UnsupportedOperationException`**。
> 因此「通用读取工具方法」应当优先用 `writeTo` 或 `EntityUtils`，不要假设 `getContent()` 一定可用。

**`EntityUtils` 静态工具方法**：可以直接把完整内容体取成 `String` 或 `byte[]`，而不必手读 `InputStream`。

**读取元数据：**

| 方法 | 说明 | 缺失时的返回值 |
|---|---|---|
| `HttpEntity#getContentType()` | 读 `Content-Type` | `NULL` |
| `HttpEntity#getContentLength()` | 读 `Content-Length` | **-1** |
| `HttpEntity#getContentEncoding()` | 读 `Content-Type` 中针对 text 类 mime-type（如 `text/plain`、`text/html`）的字符编码 | — |

> [!note] 关键结论
> 对**入站（incoming）报文**，元数据可用上述方法读取；对**出站（outgoing）报文**，这些元数据**必须由实体的创建者提供**——框架不会替你猜。

```java
StringEntity myEntity = new StringEntity("important message",
    Consts.UTF_8);                                   // 指定字符集 UTF-8
System.out.println(myEntity.getContentType());       // Content-Type: text/plain; charset=UTF-8
System.out.println(myEntity.getContentLength());     // 17
System.out.println(EntityUtils.toString(myEntity));  // important message
System.out.println(EntityUtils.toByteArray(myEntity).length); // 17
```

`stdout >`

```
Content-Type: text/plain; charset=UTF-8
17
important message
17
```

> [!info] 数值记忆
> `"important message"` 是 **17 个字符**（含中间空格），因此 `getContentLength()` 与 `toByteArray().length` 都是 **17**。`StringEntity` 只给字符集时，mime type 默认为 `text/plain`。

###### 1.1.3.3 Ensuring release of system resources（p8-p9）

为确保系统资源被正确释放，**必须关闭与实体关联的内容流**。

```java
HttpResponse response;
HttpEntity entity = response.getEntity();
if (entity != null) {
    InputStream instream = entity.getContent();
    try {
        // do something useful
    } finally {
        instream.close();       // 必须在 finally 中关闭
    }
}
```

处理**流式实体**时，可用 `EntityUtils#consume(HttpEntity)` 确保实体内容被**完全消费**且底层流已关闭。

> [!warning] 最高频考点：不消费完 = 连接不能复用
> 从连接输入流直接流出内容的实体，**必须把报文体的内容完全消费掉，这条连接才可能被复用**。
> 这是「连接复用失败 / 连接池里全是半死连接」类问题的根因，在第 2.1.1、2.3.3 节会反复出现。

##### 1.1.4 Creating entities（p9）

HttpCore 提供以下实体实现（原文列出的清单）：`BasicHttpEntity`、`ByteArrayEntity`、`StringEntity`、`InputStreamEntity`、`FileEntity`、`EntityTemplate`、`HttpEntityWrapper`、`BufferedHttpEntity`。

> [!warning] 原文不对齐：清单 8 项，子小节只有 7 个
> 官方在 p9 的清单里列了 **8 个**实现类（含 `EntityTemplate`），但接下来的 1.1.4.1 - 1.1.4.7 **只有 7 个小节，`EntityTemplate` 没有对应子小节**，全书也未再解释它。此处如实标注为**原文缺失**。
> 按命名与 HttpCore 实际语义推测，`EntityTemplate` 属于「通过回调（`ContentProducer`）在 `writeTo` 时按需生成内容」的实体，但**原文未给出说明，不展开**。

###### 1.1.4.1 BasicHttpEntity（p9）

如名所示，这个基础实体**代表一个底层流**。一般用于**从 HTTP 报文接收到的实体**。

- 有**空构造器**；构造后表示**无内容**，且 content length 为**负值**。
- 必须后续用 `BasicHttpEntity#setContent(InputStream)` 设置内容流，并可选地用 `BasicHttpEntity#setContentLength(long)` 设置长度。

```java
BasicHttpEntity myEntity = new BasicHttpEntity();
myEntity.setContent(someInputStream);
myEntity.setContentLength(340); // sets the length to 340
```

###### 1.1.4.2 ByteArrayEntity（p9）

**self-contained、可重复**的实体，内容来自给定 byte 数组。构造时传入字节数组。

```java
ByteArrayEntity myEntity = new ByteArrayEntity(new byte[] {1,2,3},
        ContentType.APPLICATION_OCTET_STREAM);
```

###### 1.1.4.3 StringEntity（p9-p10）

**self-contained、可重复**的实体，内容来自 `java.lang.String`。**三个构造器**：

| 构造器 | 字符集 | mime type |
|---|---|---|
| `StringEntity(String)` | 默认 **ISO-8859-1** | 默认 `text/plain` |
| `StringEntity(String, Charset)` | 指定 | 默认 `text/plain` |
| `StringEntity(String, ContentType)` | 由 ContentType 指定 | 由 ContentType 指定 |

```java
StringBuilder sb = new StringBuilder();
Map<String, String> env = System.getenv();
for (Map.Entry<String, String> envEntry : env.entrySet()) {
    sb.append(envEntry.getKey())
            .append(": ").append(envEntry.getValue())
            .append("\r\n");
}
// construct without a character encoding (defaults to ISO-8859-1)
HttpEntity myEntity1 = new StringEntity(sb.toString());
// alternatively construct with an encoding (mime type defaults to "text/plain")
HttpEntity myEntity2 = new StringEntity(sb.toString(), Consts.UTF_8);
// alternatively construct with an encoding and a mime type
HttpEntity myEntity3 = new StringEntity(sb.toString(),
        ContentType.create("text/plain", Consts.UTF_8));
```

> [!warning] 易错点：不传字符集 = ISO-8859-1
> 中文内容若用单参构造器，会按 **ISO-8859-1** 编码发送，**必然乱码**。凡是非 ASCII 内容，必须显式传 `Consts.UTF_8` 或 `ContentType.create(..., Consts.UTF_8)`。

###### 1.1.4.4 InputStreamEntity（p10）

**streamed、不可重复**的实体，内容来自输入流。构造时提供输入流与内容长度。

**长度语义（三条，务必记清）：**

| 传入的 length | 行为 |
|---|---|
| 与流上实际可用内容长度**一致** | 发送**全部**数据 |
| **负值** | 一直读到流结束（读完所有数据）——与提供精确长度**效果相同** |
| 小于实际长度 | **限制**从 `InputStream` 读取的数据量（只发这么多） |

```java
InputStream instream = getSomeInputStream();
InputStreamEntity myEntity = new InputStreamEntity(instream, 16);
```

> [!note] 关键结论
> 官方文档原话：「If the length matches the content length available on the input stream, then all data will be sent. Alternatively, a negative content length will read all data from the input stream, which is the same as supplying the exact content length, so use the length to limit the amount of data to read.」
> 即：**正数是「上限」，负数才是「不限」**。

###### 1.1.4.5 FileEntity（p10）

**self-contained、可重复**的实体，内容来自文件。主要用于**流式传输不同类型的大文件**，此时需要提供文件的内容类型。

```java
HttpEntity entity = new FileEntity(staticFile,
        ContentType.create("application/java-archive"));
```

> [!info] 官方举例的 mime type
> 发送 zip 文件需要内容类型 **`application/zip`**；XML 用 **`application/xml`**；示例代码用的是 **`application/java-archive`**（jar 包）。

###### 1.1.4.6 HttpEntityWrapper（p10）

创建**包装实体**的基类。包装实体持有**被包装实体的引用**并把**所有调用委托**给它。
实现类继承此基类后，**只需覆写那些不希望被委托的方法**即可。

> [!note] 设计模式
> 这是标准的 **Decorator（装饰器）模式**。第 1.2 节说得很清楚：协议拦截器要操作实体内容（典型如**透明的内容压缩/解压**），正是「用一个包装实体类去装饰原始实体」实现的。

###### 1.1.4.7 BufferedHttpEntity（p10-p11）

`BufferedHttpEntity` 是 `HttpEntityWrapper` 的**子类**。构造时传入另一个实体；它**从被包装实体读取内容并缓冲到内存中**。

- 作用：**把不可重复实体变成可重复实体**。
- 若被包装实体**本身已经可重复**，则仅把调用**透传**给底层实体（不额外缓冲）。

```java
myNonRepeatableEntity.setContent(someInputStream);
BufferedHttpEntity myBufferedEntity = new BufferedHttpEntity(
  myNonRepeatableEntity);
```

> [!warning] 代价提醒
> 「缓冲到内存」= **整份内容进堆**。对大响应体滥用 `BufferedHttpEntity` 会直接违反 HttpCore「small (predictable) memory footprint」的设计目标。

#### 1.2 HTTP protocol processors（p11）

> [!abstract] 本节主线
> **协议拦截器（interceptor）**实现 HTTP 协议的某一个具体侧面；多个拦截器组成**协议处理器（protocol processor）**，其结构是**责任链（Chain of Responsibility）模式**。

**拦截器的典型职责（三类）：**

| 职责 | 说明 |
|---|---|
| 处理入站报文的**某一个头部**或一组相关头部 | 如解析 `Connection` 决定连接是否保持 |
| 为出站报文**填充**某一个头部或一组相关头部 | 如补 `Host`、`Date`、`Server` |
| **操作报文携带的内容实体** | 典型例子：**透明的内容压缩/解压**，用 Decorator 模式包装实体 |

**两条硬性约束：**

1. **顺序**：通常拦截器的执行顺序**不重要**，前提是它们**不依赖执行上下文的某个特定状态**。若拦截器之间存在**相互依赖**、必须按特定顺序执行，则**必须按其期望的执行顺序加入协议处理器**。
2. **线程安全**：协议拦截器**必须实现为线程安全的**。与 servlet 类似，**除非对实例变量的访问做了同步，否则不应使用实例变量**。

> [!note] 关键结论：为什么「顺序通常不重要」
> 因为每个拦截器只负责**自己那一个协议侧面**，彼此正交。
> 一旦出现「A 依赖 B 写入的头/上下文属性」，顺序就从「不重要」变成「必须在 B 之后 add」，此时靠的是 **add 的先后顺序 = 执行顺序**这一约定。

##### 1.2.1 Standard protocol interceptors（p11）

HttpCore 自带客户端与服务端 HTTP 处理所需的一组**最核心**协议拦截器。

###### 1.2.1.1 - 1.2.1.10 标准拦截器全表（p11-p12）

| 编号 | 拦截器 | 作用 | 端 | 重要级别 |
|---|---|---|---|---|
| 1.2.1.1 | `RequestContent` | 根据**所封装实体的属性**和**协议版本**，添加 `Content-Length` 或 `Transfer-Encoding` 头来**界定内容长度** | client | **Required（必需）** |
| 1.2.1.2 | `ResponseContent` | 同上，用于出站响应 | server | **Required（必需）** |
| 1.2.1.3 | `RequestConnControl` | 为出站请求添加 `Connection` 头，这对**管理 HTTP/1.0 连接的持久性**至关重要 | client | Recommended |
| 1.2.1.4 | `ResponseConnControl` | 为出站响应添加 `Connection` 头 | server | Recommended |
| 1.2.1.5 | `RequestDate` | 为出站请求添加 `Date` 头 | client | Optional |
| 1.2.1.6 | `ResponseDate` | 为出站响应添加 `Date` 头 | server | Recommended |
| 1.2.1.7 | `RequestExpectContinue` | 通过添加 `Expect` 头启用 **expect-continue 握手** | client | Recommended |
| 1.2.1.8 | `RequestTargetHost` | 添加 **`Host`** 头 | client | **Required（必需）** |
| 1.2.1.9 | `RequestUserAgent` | 添加 `User-Agent` 头 | client | Recommended |
| 1.2.1.10 | `ResponseServer` | 添加 `Server` 头 | server | Recommended |

> [!warning] 原文笔误：`Transfer-Content` 应为 `Transfer-Encoding`
> 原文 1.2.1.1 与 1.2.1.2 均写作 "adding the `Content-Length` or **`Transfer-Content`** headers"。HTTP 规范中并无 `Transfer-Content` 这个头，**正确名称是 `Transfer-Encoding: chunked`**。此处按原文照录并显式标注笔误，不要照抄到代码里。

> [!question] 自测
> 客户端协议处理器里，哪两个拦截器是 **Required**？服务端呢？
> - 客户端：`RequestContent`、`RequestTargetHost`
> - 服务端：`ResponseContent`
> （其余为 Recommended / Optional）

> [!note] 为什么 `Connection` 头对 HTTP/1.0 特别重要
> HTTP/1.1 **默认持久连接**（keep-alive），不显式声明也是持久的；HTTP/1.0 **默认非持久**，必须显式发 `Connection: keep-alive` 才能复用。
> 所以这两个拦截器说的是「essential for managing persistence of **HTTP/1.0** connections」——它们补的就是这个开关。**持久连接**

##### 1.2.2 Working with protocol processors（p12）

协议处理器的典型用法：**在处理入站报文、执行应用特定逻辑之前做「预处理」；对出站报文做「后处理」**。

```java
HttpProcessor httpproc = HttpProcessorBuilder.create()
        // Required protocol interceptors
        .add(new RequestContent())
        .add(new RequestTargetHost())
        // Recommended protocol interceptors
        .add(new RequestConnControl())
        .add(new RequestUserAgent("MyAgent-HTTP/1.1"))
        // Optional protocol interceptors
        .add(new RequestExpectContinue(true))
        .build();
HttpCoreContext context = HttpCoreContext.create();
HttpRequest request = new BasicHttpRequest("GET", "/");
httpproc.process(request, context);          // 出站请求：后处理（补头）
// Send the request to the target host and get a response.
HttpResponse = <...>                          // 原文如此，见下方 warning
httpproc.process(response, context);          // 入站响应：预处理
```

> [!warning] 原文代码笔误
> 示例中 `HttpResponse = <...>` 缺少变量名（应为 `HttpResponse response = <...>`），是无法编译的伪代码；另外 `new BasicHttpRequest("GET", "/")` 未指定协议版本，此处得到的是**默认版本**而非 HTTP/1.1（对比 1.1.2.1 显式传了 `HttpVersion.HTTP_1_1`）。原文在此处**与 1.1.2.1 不一致**，如实标注。

> [!warning] 线程安全：`BasicHttpProcessor`
> `BasicHttpProcessor` 类**不对其内部结构做同步访问**，因此**可能不是线程安全的**。
> 与 1.2 节「拦截器本身必须线程安全」是两回事：拦截器写对了，装载它们的 processor 仍可能不安全——**共享一个 processor 实例前先确认其实现**。

#### 1.3 HTTP execution context（p13）

> [!note] 核心考点：为什么要引入 `HttpContext`
> HTTP 最初被设计为**无状态、请求-响应导向**的协议。但真实应用往往需要在**若干 logically related（逻辑相关）的请求-响应交换**之间**保持状态信息**。
> 为了让应用能维持处理状态，HttpCore 允许 HTTP 报文在**特定的执行上下文**中被执行，即 **HTTP context**。若**同一 context 在连续请求之间被复用**，多个逻辑相关的报文就能参与同一个**逻辑会话**。
> `HttpContext` 的功能类似 `java.util.Map<String, Object>`，就是一组**逻辑相关的命名值的集合**。

> [!warning] 线程安全
> `HttpContext` 可以包含**任意对象**，因此在**多线程之间共享可能是不安全的**。必须小心确保 `HttpContext` 实例**同一时刻只被一个线程访问**。
> （原文此段有两处笔误：`HttpCpre` 应为 `HttpCore`；`Please nore` 应为 `Please note`。按原文照录并标注。）

> [!info] 建议复习原书图表：第 13 页 - 「logical session」示意（文字描述）
> 核心结论：**「会话」在 HttpCore 里不是框架特性，而是「同一个 `HttpContext` 对象被连续复用」这一用法的结果**——框架不提供 session 管理，复用 context 就是 session。

##### 1.3.1 Context sharing（p13）

协议拦截器可以通过 HTTP 执行上下文**共享信息（如处理状态）**来进行协作。

- HTTP context 是**把属性名映射到属性值**的结构，内部实现通常由 **`HashMap`** 支撑。
- 主要目的：**促进各个逻辑相关组件之间的信息共享**。
- 可存储**一个报文**或**若干连续报文**的处理状态。

```java
HttpProcessor httpproc = HttpProcessorBuilder.create()
        .add(new HttpRequestInterceptor() {
            public void process(
                    HttpRequest request,
                    HttpContext context) throws HttpException, IOException {
                String id = (String) context.getAttribute("session-id");  // 从上下文取状态
                if (id != null) {
                    request.addHeader("Session-ID", id);                   // 写进出站请求头
                }
            }
        })
        .build();
HttpCoreContext context = HttpCoreContext.create();
HttpRequest request = new BasicHttpRequest("GET", "/");
httpproc.process(request, context);
```

> [!note] 关键结论：责任链 + 上下文 = 可组合的横切逻辑
> 拦截器是**无状态、可复用**的处理单元；跨报文的状态放在 `HttpContext` 里由拦截器读写。
> 这正是 1.2 节说的「只要**不依赖执行上下文的特定状态**，顺序就不重要」——一旦用了 context 传递状态，顺序约束就出现了。

> [!question] 第 1 章自测
> 1. `BasicHttpRequest` 与 `BasicHttpResponse` 的构造参数各是什么？
> 2. 哪四类响应「通常有 body 却没有」？
> 3. 实体的三种来源分类中，哪一类**一定不可重复**？如何把它变成可重复？
> 4. `getContent()` 什么时候会抛 `UnsupportedOperationException`？
> 5. 客户端/服务端各自的 **Required** 拦截器是哪些？
> 6. `HttpContext` 的内部实现通常由什么支撑？它线程安全吗？

### 第 2 章 Blocking I/O model（p10）

> [!abstract] 本章主线
> 阻塞（classic）I/O 是 **Java 中高效且便捷**的 I/O 模型，适合**并发连接数相对适中**的高性能应用。
> 官方给出的**量化分界线**：现代 JVM 上下文切换高效，**只要并发连接数低于 1000 且连接大部分时间在忙着传数据**，阻塞 I/O 在**原始数据吞吐量**上应能提供最好的性能。
> 但如果**连接大部分时间空闲**，上下文切换的开销就会变得可观，此时**非阻塞 I/O 可能是更好的选择**。
>
> 本章路线：连接对象（2.1）→ 异常处理（2.2）→ 协议处理器 `HttpService` / `HttpRequestExecutor` 与 **持久连接**（2.3）→ **连接池**（2.4）→ **TLS**（2.5）→ 嵌入式服务器（2.6）。

> [!info] 建议复习原书图表：第 10 页 - 阻塞模型的适用区间（文字描述）
> 该「图」实为一段决策条件：**并发数 < 1000 且连接忙碌 → 阻塞 I/O 吞吐最优；连接多数空闲 → 选 NIO**。
> 核心结论：**选型依据是「连接的忙碌程度」，而不只是「并发数」**——几千个几乎不传数据的空闲连接，正是阻塞模型的死穴。

#### 2.1 Blocking HTTP connections（p10）

HTTP 连接负责 **HTTP 报文的序列化与反序列化**。

- 一般**很少需要直接使用** HTTP 连接对象——有更高层的协议组件负责请求的执行与处理。
- 但在某些情况下直接交互是必要的，例如访问**连接状态、socket 超时、本地与远端地址**等属性。

> [!warning] 线程安全铁律
> **HTTP 连接不是线程安全的**。官方强烈建议：**把与 HTTP 连接对象的所有交互限制在一个线程内**。
> `HttpConnection` 接口及其子接口中，**唯一可以从另一个线程安全调用的方法是 `HttpConnection#shutdown()`**。

##### 2.1.1 Working with blocking HTTP connections（p10-p11）

> [!note] 核心考点：HttpCore 不负责「打开」连接
> HttpCore **不提供完整的建连支持**，因为建立新连接的过程——**尤其在客户端侧**——在涉及一个或多个**认证代理和/或隧道代理**时会非常复杂。
> 取而代之：**阻塞 HTTP 连接可以绑定到任意网络 socket 上**。也就是说，socket 你自己搞（直连 / 代理 / SSL），连接对象只负责「绑上去然后收发报文」。

```java
Socket socket = <...>
DefaultBHttpClientConnection conn = new DefaultBHttpClientConnection(8 * 1024);  // 缓冲区 8KB
conn.bind(socket);                                   // 绑定到任意 socket
System.out.println(conn.isOpen());                   // 连接是否打开
HttpConnectionMetrics metrics = conn.getMetrics();   // 连接度量
System.out.println(metrics.getRequestCount());       // 已发送请求数
System.out.println(metrics.getResponseCount());      // 已接收响应数
System.out.println(metrics.getReceivedBytesCount()); // 接收字节数
System.out.println(metrics.getSentBytesCount());     // 发送字节数
```

> [!note] 关键结论：两阶段收发
> 客户端与服务端的 HTTP 连接接口都**分两个阶段**发送和接收报文：**先传报文头（head）**；**根据报文头的属性，报文体（body）可能随后**。
>
> **务必总是关闭底层内容流，以标志报文处理完成。**
> 那些**直接从底层连接的输入流流出内容**的 HTTP 实体，**必须确保完全消费报文体的内容，该连接才可能被复用**。

**客户端执行请求的极简流程（官方原话：Over-simplified）：**

```java
Socket socket = <...>
DefaultBHttpClientConnection conn = new DefaultBHttpClientConnection(8 * 1024);
conn.bind(socket);
HttpRequest request = new BasicHttpRequest("GET", "/");
conn.sendRequestHeader(request);                    // 阶段 1：发请求头
HttpResponse response = conn.receiveResponseHeader(); // 阶段 2：收响应头
conn.receiveResponseEntity(response);               // 阶段 3：注入响应体实体
HttpEntity entity = response.getEntity();
if (entity != null) {
    // Do something useful with the entity and, when done, ensure all
    // content has been consumed, so that the underlying connection
    // can be re-used
    EntityUtils.consume(entity);                    // 消费完，连接才可复用
}
```

**服务端处理请求的极简流程：**

```java
Socket socket = <...>
DefaultBHttpServerConnection conn = new DefaultBHttpServerConnection(8 * 1024);
conn.bind(socket);
HttpRequest request = conn.receiveRequestHeader();  // 收请求头
if (request instanceof HttpEntityEnclosingRequest) {  // 只有实体封装请求才有 body
    conn.receiveRequestEntity((HttpEntityEnclosingRequest) request);
    HttpEntity entity = ((HttpEntityEnclosingRequest) request)
            .getEntity();
    if (entity != null) {
        // Do something useful with the entity and, when done, ensure all
        // content has been consumed, so that the underlying connection
        // could be re-used
        EntityUtils.consume(entity);
    }
}
HttpResponse response = new BasicHttpResponse(HttpVersion.HTTP_1_1,
        200, "OK") ;
response.setEntity(new StringEntity("Got it") );
conn.sendResponseHeader(response);                  // 发响应头
conn.sendResponseEntity(response);                  // 发响应体
```

> [!note] `HttpEntityEnclosingRequest` 是关键分支
> 服务端收到请求头后，**必须判断请求是否实现了 `HttpEntityEnclosingRequest` 接口**，只有是才调用 `receiveRequestEntity()`。
> 这是对象模型层面的判断：**GET 请求对象是 `BasicHttpRequest`（不实现该接口），POST/PUT 需要实现该接口才能带实体**。
> 忘了这个 `instanceof` 判断 → 对无 body 的请求调用 receive entity → 协议错乱。

> [!warning] 官方明确提醒
> 「one should rarely need to transmit messages using these **low level** methods and should normally use the appropriate **higher level HTTP service implementations** instead.」
> 即：上面两段代码是**教学用途的机制展示**，生产代码应当用 `[[HttpService]]` / `HttpRequestExecutor`。

##### 2.1.2 Content transfer with blocking I/O（p11）

HTTP 连接使用 `HttpEntity` 接口管理内容传输过程。连接生成一个**封装了入站报文内容流的实体对象**。

> [!warning] 高频误解：`receiveRequestEntity()` 不读数据！
> `HttpServerConnection#receiveRequestEntity()` 与 `HttpClientConnection#receiveResponseEntity()` **既不读取也不缓冲任何入站数据**。
> 它们**仅仅根据入站报文的属性注入一个合适的内容编解码器（content codec）**。
> 真正的内容要**通过 `HttpEntity#getContent()` 读取实体的内容输入流**来获得，此时**入站数据会被自动解码，且对数据消费者完全透明**。

**出站方向对称**：HTTP 连接依赖 `HttpEntity#writeTo(OutputStream)` 生成出站报文的内容；若出站报文封装了实体，**内容会根据报文属性自动编码**。

| 方向 | 触发方法 | 实际动作 | 编码/解码 |
|---|---|---|---|
| 入站 | `receiveRequestEntity()` / `receiveResponseEntity()` | **只注入 codec，不读数据** | 读取时**自动解码** |
| 出站 | `sendResponseEntity()` / `sendRequestEntity()` | 调用 `HttpEntity#writeTo(OutputStream)` | **自动编码** |

> [!note] 关键结论：编解码是「按需、透明」的
> 内容编码（chunked / identity）与传输细节对应用代码**完全透明**——应用只看到 `InputStream` 或只调 `writeTo`。
> 这也是为什么 1.1.3.2 强调「实体必须能被写成流」：`writeTo` 是 HttpCore 内容传输的唯一统一出口。

##### 2.1.3 Supported content transfer mechanisms（p11-p12）

HTTP 连接的默认实现支持 HTTP/1.1 规范定义的**三种**内容传输机制：

| 机制 | 结束判定 | 最大实体长度 | 备注 |
|---|---|---|---|
| **Content-Length delimited** | 由 `Content-Length` 头的值决定 | `Long#MAX_VALUE` | 需要预先知道长度 |
| **Identity coding** | 由**关闭底层连接**（end of stream 条件）界定 | **无限制** | **只能用在服务端**（obvious reasons：客户端无法主动关闭来界定自己的请求体边界） |
| **Chunk coding** | 内容分小块（chunk）发送 | **无限制** | 流式发送的标准做法 |

> [!note] 关键结论
> **合适的 content stream 类会根据报文所封装实体的属性自动创建**——应用不需要、也不应该手动挑选。
> 决定因素就是 `Content-Length` 是否已知、是否为 chunked（`Transfer-Encoding: chunked`），这正是 1.2.1.1 / 1.2.1.2 中 `RequestContent` / `ResponseContent` 拦截器补的头。

> [!question] 自测
> 为什么 identity coding 只能用于服务端？
> 因为它靠**关闭连接（EOF）**来标志实体结束。服务端发完响应后关闭连接即可；客户端若关闭连接来结束请求体，就**没法再收响应**了。

##### 2.1.4 Terminating HTTP connections（p12）

| 方式 | 方法 | 行为 | 是否阻塞 | 线程安全 |
|---|---|---|---|---|
| 优雅关闭 | `HttpConnection#close()` | 终止前**尝试 flush 所有缓冲数据** | **可能无限期阻塞** | **否** |
| 强制关闭 | `HttpConnection#shutdown()` | **不 flush 内部缓冲**，尽快把控制权交还调用者 | 不会长时间阻塞 | **是** |

> [!warning] 易错点
> `close()` 会 flush，因此**可能永久阻塞**（对端不读 / 网络卡死）；且它**不是线程安全的**。
> 想从**另一个线程**干掉一条连接，**唯一合法手段是 `shutdown()`**（呼应 2.1 节的铁律：只有 `shutdown()` 可跨线程调用）。

#### 2.2 HTTP exception handling（p12）

所有 HttpCore 组件都可能抛出**两类**异常：

| 异常 | 含义 | 例子 | 严重性 | 能否自动恢复 |
|---|---|---|---|---|
| `IOException` | **I/O 失败** | socket 超时、socket reset | **非致命（non-fatal）** | **可恢复（recoverable）** |
| `HttpException` | **HTTP 失败**（违反 HTTP 协议） | 报文格式非法 | **致命（fatal）** | **不能自动恢复** |

> [!note] 关键结论
> 这个二分法决定了所有上层代码的 catch 顺序与重试策略：
> `IOException` → 可以重试/换连接/关掉重连；`HttpException` → **必须终止这条连接上的报文处理**，重试没有意义（协议已经对不上了）。

##### 2.2.1 Protocol exception（p12）

`ProtocolException` 表示**致命的 HTTP 协议违规**，通常导致 **HTTP 报文处理立即终止**。

> [!warning] 语义辨析
> `ProtocolException` 是 `HttpException` 的子类，代表「对端（或本端）发出的东西不符合 HTTP 规范」。
> 一旦抛出，**不要再试图在这条连接上继续读写**——报文边界已经无法确定了（这与 2.1.3 的三种定界机制直接相关）。

#### 2.3 Blocking HTTP protocol handlers（p12）

##### 2.3.1 HTTP service（p12）

`HttpService` 是**基于阻塞 I/O 模型的服务端 HTTP 协议处理器**，实现了 **RFC 2616** 所描述的服务端报文处理的基本需求。

**职责划分：**

| 组件 | 负责什么 |
|---|---|
| `HttpService` + `HttpProcessor` | 为**所有出站报文生成强制性协议头**；对**所有入站/出站报文施加通用的、横切的报文变换** |
| `HttpRequestHandler` | **应用特定的内容生成与处理** |

```java
HttpProcessor httpproc = HttpProcessorBuilder.create()
        .add(new ResponseDate())                          // 补 Date 头
        .add(new ResponseServer("MyServer-HTTP/1.1"))     // 补 Server 头
        .add(new ResponseContent())                       // 必需：界定内容长度
        .add(new ResponseConnControl())                    // 补 Connection 头
        .build();
HttpService httpService = new HttpService(httpproc, null);
```

> [!tip] `new HttpService(httpproc, null)` 中的 `null`
> 第二个参数是**请求处理器解析器（handler resolver / mapper）**，此处传 `null` 表示稍后再设置或使用默认。见 2.3.1.2。

###### 2.3.1.1 HTTP request handlers（p13）

`HttpRequestHandler` 接口代表**处理一组特定 HTTP 请求的例程**。

- `HttpService` 负责**协议特定的方面**；
- 各个 request handler 负责**应用特定的 HTTP 处理**；
- 主要目的：**生成一个带有内容实体的响应对象**，作为对给定请求的回应发回客户端。

```java
HttpRequestHandler myRequestHandler = new HttpRequestHandler() {
    public void handle(
            HttpRequest request,
            HttpResponse response,
            HttpContext context) throws HttpException, IOException {
        response.setStatusCode(HttpStatus.SC_OK);
        response.setEntity(
                new StringEntity("some important message",
                        ContentType.TEXT_PLAIN));
    }
};
```

> [!note] 关键结论
> handler 的签名里**没有返回值**：它是**就地修改传入的 `response` 对象**（设状态码 + 设实体）。
> 这与 Servlet 的 `service(request, response)` 风格一致，也是为什么 handler **必须自己保证线程安全**（同一个 handler 实例会被多连接并发调用）。

###### 2.3.1.2 Request handler resolver（p13-p14）

HTTP request handlers 通常由 `HttpRequestHandlerResolver` 管理，它**把请求 URI 匹配到一个 request handler**。

HttpCore 包含一个**非常简单的实现**，基于**琐碎的模式匹配算法**：`HttpRequestHandlerRegistry` **只支持三种格式**：

| 模式 | 含义 | 示例 |
|---|---|---|
| `*` | 通配（兜底） | `register("*", handler3)` |
| `<uri>*` | 前缀匹配 | `register("/service/*", handler1)` |
| `*<uri>` | 后缀匹配 | `register("*.do", handler2)` |

```java
HttpProcessor httpproc = <...>
HttpRequestHandler myRequestHandler1 = <...>
HttpRequestHandler myRequestHandler2 = <...>
HttpRequestHandler myRequestHandler3 = <...>
UriHttpRequestHandlerMapper handlerMapper = new UriHttpRequestHandlerMapper();
handlerMapper.register("/service/*", myRequestHandler1);
handlerMapper.register("*.do", myRequestHandler2);
handlerMapper.register("*", myRequestHandler3);
HttpService httpService = new HttpService(httpproc, handlerMapper);
```

> [!warning] 原文不一致：正文说 `HttpRequestHandlerRegistry`，示例用 `UriHttpRequestHandlerMapper`
> 正文明确写「HttpCore includes a very simple implementation ... **`HttpRequestHandlerRegistry`** supports only three formats」，但紧随其后的示例代码用的是 **`UriHttpRequestHandlerMapper`**。
> 二者是**不同类名**，属于原文前后不一致（版本演进导致的文档残留），如实标注，不要以为是自己看错了。
> 匹配语义（`*` / 前缀 / 后缀三种）以正文描述为准。

> [!tip] 官方建议
> 「Users are encouraged to provide more sophisticated implementations of `HttpRequestHandlerResolver` - for instance, based on **regular expressions**.」
> 即：自带的三格式匹配只够 demo 用，真实项目应自己实现基于正则的 resolver。

###### 2.3.1.3 Using HTTP service to handle requests（p14）

初始化并配置完成后，`HttpService` 可用于**为活跃的 HTTP 连接执行和处理请求**。

- `HttpService#handleRequest()` **读取入站请求、生成响应并发送回客户端**。
- 该方法**可以在循环中执行，以在一条 **持久连接**上处理多个请求**。

```java
HttpService httpService = <...>
HttpServerConnection conn = <...>
HttpContext context = <...>
boolean active = true;
try {
    while (active && conn.isOpen()) {
        httpService.handleRequest(conn, context);  // 一条连接上循环处理多个请求
    }
} finally {
    conn.shutdown();                               // 线程安全的关闭方式
}
```

> [!note] 关键结论：线程安全的边界
> `HttpService#handleRequest()` **可以安全地从多线程执行**，这允许**同时处理多条连接上的请求**——**前提是 `HttpService` 使用的所有协议拦截器和请求处理器都是线程安全的**。
> 换言之：框架本身安全，**安全性责任被推给了你写的 interceptor 和 handler**（呼应 1.2 节「拦截器必须线程安全」）。

##### 2.3.2 HTTP request executor（p14）

`HttpRequestExecutor` 是**基于阻塞 I/O 模型的客户端 HTTP 协议处理器**，实现 RFC 2616 描述的客户端报文处理的基本需求。

- 它依赖 `HttpProcessor` 实例：**为所有出站报文生成强制协议头**，并**对所有入站/出站报文施加通用横切变换**。
- **应用特定的处理可以在 `HttpRequestExecutor` 之外实现**——等请求执行完、响应收到之后再做。

```java
HttpClientConnection conn = <...>
HttpProcessor httpproc = HttpProcessorBuilder.create()
        .add(new RequestContent())
        .add(new RequestTargetHost())
        .add(new RequestConnControl())
        .add(new RequestUserAgent("MyClient/1.1"))
        .add(new RequestExpectContinue(true))
        .build();
HttpRequestExecutor httpexecutor = new HttpRequestExecutor();
HttpRequest request = new BasicHttpRequest("GET", "/");
HttpCoreContext context = HttpCoreContext.create();
httpexecutor.preProcess(request, httpproc, context);          // 1. 请求预处理（补头）
HttpResponse response = httpexecutor.execute(request, conn, context); // 2. 真正执行
httpexecutor.postProcess(response, httpproc, context);        // 3. 响应后处理
HttpEntity entity = response.getEntity();
EntityUtils.consume(entity);                                  // 4. 消费实体以复用连接
```

> [!note] 三步式调用序列（必背）
> `preProcess(request, httpproc, context)` → `execute(request, conn, context)` → `postProcess(response, httpproc, context)`。
> 与服务端 `HttpService#handleRequest()` 一步搞定不同，客户端被**显式拆成三步**，让你有机会在 execute 前后插入逻辑（例如 expect-continue 握手就在 execute 内部完成）。

> [!warning] 线程安全边界（同 2.3.1.3）
> `HttpRequestExecutor` 的方法**可安全地从多线程执行**，前提是**它使用的所有协议拦截器都是线程安全的**。

> [!info] 服务端 vs 客户端处理器对比

| 维度 | `HttpService`（服务端） | `HttpRequestExecutor`（客户端） |
|---|---|---|
| 入口方法 | `handleRequest(conn, context)`（一步） | `preProcess` → `execute` → `postProcess`（三步） |
| 必需拦截器 | `ResponseContent` | `RequestContent`、`RequestTargetHost` |
| 典型模式 | `while (conn.isOpen())` 循环 | 单次执行 + 手工 `EntityUtils.consume` |
| 线程安全 | 方法级安全，依赖 interceptor/handler 安全 | 方法级安全，依赖 interceptor 安全 |

##### 2.3.3 Connection persistence / re-use（p14-p15）

`ConnectionReuseStrategy` 接口用于判定：**在当前报文传输完成后，底层连接是否可以被复用于处理后续报文**。

**默认连接复用策略「尽可能保持连接存活」，决策依据有三条（按原文顺序）：**

| 顺序 | 判据 | 规则 |
|---|---|---|
| ① | **传输报文所用的 HTTP 协议版本** | **HTTP/1.1 连接默认持久**；**HTTP/1.0 连接默认不持久** |
| ② | **`Connection` 头的值** | 对端可通过发送 `Keep-Alive` 或 `Close` 来表明它在**对面一侧**是否打算复用连接 |
| ③ | **所封装实体的属性（若可用）** | 基于实体属性判断连接复用是否安全 |

> [!note] 关键结论：为什么第 ③ 条存在
> 即使版本和 `Connection` 头都说「保持」，**若实体长度未知且不是 chunked**（例如 identity coding），那么这条连接**只能靠关闭来界定报文结束**——此时复用不安全。
> 这把 2.1.3 的三种传输机制与 **持久连接** 判定**直接连起来了**：**能否复用 = 能否不靠关闭连接就确定报文边界**。

> [!warning] 易错点：消费实体是复用的前提，不是策略的一部分
> `ConnectionReuseStrategy` 只做「逻辑判定」。**真正让连接可复用的物理前提**是 1.1.3.3 / 2.1.1 反复强调的：**实体内容必须被完全消费**。
> 判定说「可以复用」但内容没读完 → 下一条连接上读到的是上一条报文的残留 body。**这是最经典的 HTTP 复用 bug。**

#### 2.4 Connection pools（p15-p16）

高效的客户端 HTTP 传输**通常需要有效复用 持久连接**。HttpCore 通过提供**连接池**支持来简化连接复用。

> [!note] 核心考点：默认参数
> 连接池实现是**线程安全的**，可被多个消费者并发使用。
> **默认情况下，池总共只允许 20 条并发连接，每个唯一路由（route）允许 2 条并发连接。**
> **每个路由 2 条的限制来自 HTTP 规范的要求**（RFC 2616 建议单服务器最多 2 个并发连接）。
> 但**实践中这个限制常常过于严格**，可以根据具体应用上下文**在运行时修改池配置**以允许更多并发连接。

```java
HttpHost target = new HttpHost("localhost");
BasicConnPool connpool = new BasicConnPool();
connpool.setMaxTotal(200);              // 全局上限：200（默认 20）
connpool.setDefaultMaxPerRoute(10);     // 默认每路由：10（默认 2）
connpool.setMaxPerRoute(target, 20);    // 指定 localhost 路由：20
Future<BasicPoolEntry> future = connpool.lease(target, null);  // 异步租借
BasicPoolEntry poolEntry = future.get();                        // 阻塞等待结果
HttpClientConnection conn = poolEntry.getConnection();
```

> [!warning] 归还责任在调用方
> **连接池无法知道一条被租出的连接是否仍在使用**。
> **确保连接不再需要时被归还给池，是池使用者的责任——即使这条连接已经不可复用，也必须归还。**
> 忘了 `release` → 池被耗尽 → 后续 `lease` 永久挂起。

```java
BasicConnPool connpool = <...>
Future<BasicPoolEntry> future = connpool.lease(target, null);
BasicPoolEntry poolEntry = future.get();
try {
    HttpClientConnection conn = poolEntry.getConnection();
} finally {
    connpool.release(poolEntry, true);   // 第二参数 true = 该连接可复用
}
```

> [!note] `release(entry, reusable)` 的第二参数
> `true` 表示**这条连接状态良好、可以放回池中复用**；`false` 表示**不可复用（池会关闭并丢弃它）**。
> 该布尔值通常与 `ConnectionReuseStrategy#keepAlive()` 的结果对应。

**运行时查询池状态：**

```java
HttpHost target = new HttpHost("localhost");
BasicConnPool connpool = <...>
PoolStats totalStats = connpool.getTotalStats();
System.out.println("total available: " + totalStats.getAvailable());  // 空闲可用
System.out.println("total leased: " + totalStats.getLeased());        // 已租出
System.out.println("total pending: " + totalStats.getPending());      // 等待租借
PoolStats targetStats = connpool.getStats(target);
System.out.println("target available: " + targetStats.getAvailable());
System.out.println("target leased: " + targetStats.getLeased());
System.out.println("target pending: " + targetStats.getPending());
```

| `PoolStats` 指标 | 含义 |
|---|---|
| `getAvailable()` | 池中**空闲可用**的连接数 |
| `getLeased()` | 当前**已租出**的连接数 |
| `getPending()` | **正在等待租借**（被上限阻塞）的请求数 |

> [!warning] 池不会主动清理过期连接
> **连接池不会主动驱逐（pro-actively evict）过期连接**。虽然过期连接**不会被租给请求者**，但**池会随时间累积 stale（僵死）连接，尤其是在一段不活跃期之后**。
> 官方建议：**在长时间不活跃之后，强制驱逐过期和空闲连接**。

```java
BasicConnPool connpool = <...>
connpool.closeExpired();                        // 关闭已过期的连接
connpool.closeIdle(1, TimeUnit.MINUTES);        // 关闭空闲超过 1 分钟的连接
```

**高级用法：枚举空闲/已租连接并选择性终止。**

`BasicConnPool` 提供 **protected** 方法 `enumAvailable` / `enumLeased`，使池消费者能**查询连接状态并按特定条件选择性终止连接**。

```java
static class MyBasicConnPool extends BasicConnPool {
    @Override
    protected void enumAvailable(final PoolEntryCallback<HttpHost, HttpClientConnection> callback) {
        super.enumAvailable(callback);
    }
    @Override
    protected void enumLeased(final PoolEntryCallback<HttpHost, HttpClientConnection> callback) {
        super.enumLeased(callback);
    }
}
MyBasicConnPool connpool = new MyBasicConnPool();
connpool.enumAvailable(new PoolEntryCallback<HttpHost, HttpClientConnection>() {
    @Override
    public void process(final PoolEntry<HttpHost, HttpClientConnection> entry) {
        Date creationTime = new Date(entry.getCreated());   // 取连接创建时间
        if (creationTime.before(someTime)) {
            entry.close();                                   // 按条件关闭
        }
    }
});
```

> [!tip] 为什么必须子类化才能用
> `enumAvailable` / `enumLeased` 是 **protected**，外部无法直接调用——示例中通过 `MyBasicConnPool extends BasicConnPool` **把 protected 方法提升为 public**。这是 HttpCore 连接池的一个不便利之处，也是面试题常考点。

#### 2.5 TLS/SSL support（p16-p17）

> [!note] 核心结论：**阻塞连接的 SSL 支持「相当直截了当」**
> 因为**阻塞连接可以绑定到任意 socket**，所以**任何 `SSLSocket` 实例都可以绑定到阻塞连接上**，从而使该连接上传输的所有报文**受 TLS/SSL 保护**。
> 不需要任何专门的 SSL 连接类——**SSL 全部由 socket 层负责，HttpCore 只管 bind**。这正是 2.1.1「HttpCore 不负责建连」设计的红利。

```java
SSLContext sslcontext = SSLContexts.createSystemDefault();   // 使用系统默认 SSLContext
SocketFactory sf = sslcontext.getSocketFactory();
SSLSocket socket = (SSLSocket) sf.createSocket("somehost", 443);
// Enforce TLS and disable SSL           —— 强制使用 TLS，禁用 SSL
socket.setEnabledProtocols(new String[] {
        "TLSv1",
        "TLSv1.1",
        "TLSv1.2" });
// Enforce strong ciphers                —— 强制强密码套件
socket.setEnabledCipherSuites(new String[] {
        "TLS_RSA_WITH_AES_256_CBC_SHA",
        "TLS_DHE_RSA_WITH_AES_256_CBC_SHA",
        "TLS_DHE_DSS_WITH_AES_256_CBC_SHA" });
DefaultBHttpClientConnection conn = new DefaultBHttpClientConnection(8 * 1204);
conn.bind(socket);
```

> [!warning] 原文笔误：`8 * 1204`
> 示例最后一行写作 `new DefaultBHttpClientConnection(8 * 1204)`，**1204 应为 1024**（对比 2.1.1 两处均为 `8 * 1024`）。
> 这是明显的数字笔误（`1024` 误排为 `1204`），如实标注；实际代码应写 `8 * 1024`（8KB 缓冲区）。

> [!warning] 安全提示（超出原文但重要）
> 示例中启用的 `TLSv1` / `TLSv1.1` 在今天**已被视为不安全**（RFC 8996 正式废弃 TLS 1.0/1.1）。
> 原文写于 HttpCore 4.4 时代，此处按原文照录；**生产环境应只启用 TLSv1.2 / TLSv1.3**。

> [!info] 阻塞 SSL vs 非阻塞 SSL
> 阻塞模型下 SSL 只是「一个特殊 socket」；非阻塞模型下麻烦得多——需要 `SSLIOSession` 做**握手状态机**（见 3.11）。这个对比是第 3 章的学习动机之一。

#### 2.6 Embedded HTTP server（p17）

**从 4.4 版本起**，HttpCore 随包提供一个**基于上述阻塞 I/O 组件的嵌入式 HTTP 服务器**。

```java
HttpRequestHandler requestHandler = <...>
HttpProcessor httpProcessor = <...>
SocketConfig socketConfig = SocketConfig.custom()
        .setSoTimeout(15000)        // socket 读超时 15 秒
        .setTcpNoDelay(true)        // 禁用 Nagle 算法
        .build();
final HttpServer server = ServerBootstrap.bootstrap()
        .setListenerPort(8080)                              // 监听 8080
        .setHttpProcessor(httpProcessor)
        .setSocketConfig(socketConfig)
        .setExceptionLogger(new StdErrorExceptionLogger())   // 异常打到 stderr
        .registerHandler("*", requestHandler)                // 所有 URI 交给同一 handler
        .create();
server.start();
server.awaitTermination(Long.MAX_VALUE, TimeUnit.DAYS);     // 主线程阻塞等待
Runtime.getRuntime().addShutdownHook(new Thread() {
    @Override
    public void run() {
        server.shutdown(5, TimeUnit.SECONDS);                // JVM 退出时最多等 5 秒优雅关闭
    }
});
```

> [!note] 关键结论：嵌入式服务器的典型用途
> 因为 HttpCore **自包含、无外部依赖、footprint 小**（前言 Goals），这个嵌入式服务器最适合：
> **单元测试里的 mock 上游服务**、**本地开发桩**、**轻量管理端点**、**代理/网关的内嵌监听器**。
> 它不是 Tomcat/Jetty 的替代品（前言「is NOT」：不是 Servlet API 的替代品）。

> [!question] 第 2 章自测
> 1. 阻塞模型适用的量化边界是什么（并发数、忙碌程度）？
> 2. `HttpConnection` 上唯一可跨线程调用的方法是哪个？
> 3. `receiveResponseEntity()` 到底有没有读数据？
> 4. 三种内容传输机制各自的「最大实体长度」是多少？identity coding 为什么只能服务端用？
> 5. `close()` 与 `shutdown()` 在 flush、阻塞性、线程安全三点上的差别？
> 6. `IOException` 与 `HttpException` 哪个可恢复？
> 7. 客户端三步调用序列是什么？服务端呢？
> 8. `ConnectionReuseStrategy` 的三条判据是什么？
> 9. `BasicConnPool` 的默认全局上限与默认每路由上限各是多少？为什么是 2？
> 10. 池会主动驱逐过期连接吗？该调什么方法？

---

### 第 3 章 Asynchronous I/O based on NIO（p18）

> [!abstract] 本章主线（全书最重的一章，p18-p41）
> **异步 I/O 模型适用于：原始数据吞吐量不如「以可扩展、资源高效的方式处理成千上万并发连接」重要的场景。**
> 官方同时给出代价：**异步 I/O 可以说更复杂，通常在处理大报文载荷时需要特别小心。**
>
> 本章路线：
> 3.1 与其他 I/O 框架的差异 → 3.2 `[[IOReactor]]`（dispatcher / shutdown / `IOSession` 与状态管理 / 事件掩码 / 缓冲 / 关闭 / Listening / Connecting）→ 3.3 反应堆配置 → 3.4 异常处理与审计日志 → 3.5 非阻塞 HTTP 连接 → 3.6 I/O 事件分发器 → 3.7 非阻塞内容生产者 → 3.8 非阻塞协议处理器（异步服务端 / 异步客户端）→ 3.9 非阻塞连接池 → 3.10 流水线请求执行 → 3.11 非阻塞 TLS/SSL → 3.12 嵌入式非阻塞服务器。

> [!tip] 复习策略
> 第 3 章看似 API 繁多，其实只有**三个核心抽象**：
> ① **`IOReactor`** —— 单个 selector 线程（或每核一个）驱动成千上万 session；
> ② **`IOSession`** —— 一条连接的状态容器（属性、事件掩码、缓冲状态）；
> ③ **`IOEventDispatch` / handler** —— 事件回调（connected / inputReady / outputReady / timeout / disconnected）。
> 其余所有类都是这三个抽象在具体协议（HTTP）上的实现。

#### 3.1 Differences from other I/O frameworks（p18）

HttpCore NIO 解决的问题与其他框架类似，但有若干**独特特性**：

| 特性 | 说明 |
|---|---|
| **minimalistic（极简）** | **针对 HTTP 这类「数据量密集型协议」做了优化** |
| **高效内存管理** | 数据消费者**只读它能处理的那么多输入数据，而不必分配更多内存** |
| **直接访问 NIO channel** | 在可能的情况下**直接访问 NIO channel** |

> [!note] 关键结论：「只读能处理的量」是全章的设计灵魂
> 第二点（内存管理）会反复出现：3.2.6 的 `SessionBufferStatus`、3.5.4 的非阻塞内容传输、3.7 的 `HttpAsyncContentProducer`，全部围绕「**读不完就先留在缓冲里，等能处理了再通知我**」这一原则。
> 相对的，阻塞模型里你是「读完为止」，NIO 里你是「能处理多少读多少」。

#### 3.2 I/O reactor（p18）

> [!note] 核心考点：Reactor 模式
> HttpCore NIO 基于 **Doug Lea 所描述的 Reactor 模式**。
> **I/O reactor 的目的：对 I/O 事件作出反应（react），并把事件通知分发（dispatch）给各个 I/O session。**
> **I/O reactor 模式的主要思想是：打破经典阻塞 I/O 模型所强加的「每连接一线程」模型。**
> `IOReactor` 接口代表**实现了 Reactor 模式的抽象对象**；**其内部实现封装了 NIO `java.nio.channels.Selector` 的功能**。

**线程模型（量化）：**

| 项 | 数值/建议 |
|---|---|
| dispatch 线程数 | **通常很少（常常少至 1 个）** |
| 可服务的 I/O session / 连接数 | **常常多达数千（several thousands）** |
| 推荐配比 | **一般建议每个 CPU 核心一个 dispatch 线程** |

```java
IOReactorConfig config = IOReactorConfig.DEFAULT;
IOReactor ioreactor = new DefaultConnectingIOReactor(config);
```

> [!info] 建议复习原书图表：第 18 页 - Reactor 线程模型（文字描述）
> 核心结论：**少量 dispatch 线程（常为 1，建议每核 1 个）服务数千 session**——这是与阻塞模型「1 连接 = 1 线程」的根本分野，也是「连接多数空闲时 NIO 更划算」的原因（空闲连接在 NIO 下不占线程）。

##### 3.2.1 I/O dispatchers（p18-p19）

`IOReactor` 实现使用 **`IOEventDispatch` 接口**来通知客户端「某个特定 session 有待处理事件」。

> [!warning] 最重要的性能纪律
> **`IOEventDispatch` 的所有方法都在 I/O reactor 的 dispatch 线程上执行。**
> 因此，**在这些事件方法中进行的处理不能长时间阻塞 dispatch 线程**——否则 **I/O reactor 将无法对其他事件作出反应**（整个反应堆停摆，数千条连接一起饿死）。

```java
IOReactor ioreactor = new DefaultConnectingIOReactor();
IOEventDispatch eventDispatch = <...>
ioreactor.execute(eventDispatch);     // 启动反应堆，进入事件循环
```

**`IOEventDispatch` 定义的通用 I/O 事件（五个，必背）：**

| 事件 | 触发时机 |
|---|---|
| `connected` | **新 session 已创建**时 |
| `inputReady` | session **有待处理输入**时 |
| `outputReady` | session **已可输出**时 |
| `timeout` | session **已超时**时 |
| `disconnected` | session **已终止**时 |

> [!note] 关键结论
> 这五个事件就是**整个 NIO 编程模型的全部入口**，第 3.6 节的 `HttpAsyncService` / `HttpAsyncRequester` 的 HTTP 级事件分发器，就是把这五个通用事件翻译成 HTTP 语义（请求已收到 / 响应已收到 / 可以输出内容 …）。
> 若你的处理逻辑耗时（如查数据库），**必须扔到别的线程池**——dispatch 线程只能做非阻塞的事。

##### 3.2.2 I/O reactor shutdown（p19）

I/O reactor 的关闭**是一个复杂过程，通常需要一段时间才能完成**。

- I/O reactor 会尝试**在指定的宽限期（grace period）内**优雅地终止**所有活跃 I/O session 与 dispatch 线程**（approximately within）。
- 若**任何 I/O session 未能正确终止**，I/O reactor 将**强制关闭其余 session**。

```java
IOReactor ioreactor = <...>
long gracePeriod = 3000L; // milliseconds   —— 宽限期 3 秒
ioreactor.shutdown(gracePeriod);
```

> [!note] 关键结论
> `IOReactor#shutdown(long)` **可以从任何线程安全调用**。
> 对比：阻塞连接里只有 `HttpConnection#shutdown()` 可跨线程；这里整个反应堆的关闭入口都是线程安全的。

##### 3.2.3 I/O sessions（p19）

`IOSession` 接口代表**两个端点之间一连串逻辑相关的数据交换**。

- `IOSession` **封装了 NIO `java.nio.channels.SelectionKey` 与 `java.nio.channels.SocketChannel` 的功能**。
- 与 `IOSession` 关联的 channel **可用于从 session 读数据和向 session 写数据**。

```java
IOSession iosession = <...>
ReadableByteChannel ch = (ReadableByteChannel) iosession.channel();
ByteBuffer dst = ByteBuffer.allocate(2048);
ch.read(dst);
```

> [!warning] 直接操作 channel 是「逃生舱」，不是常规做法
> 3.1 节说 HttpCore NIO 的特性之一是「**在可能的情况下直接访问 NIO channel**」，上面这段代码就是这个能力的演示（3.5.6 节的 Direct channel I/O 会再讲）。
> 但它绕过了 HttpCore 的报文解析/缓冲层——**除非你要做零拷贝之类的特殊优化，否则应通过非阻塞 HTTP 连接 API 读写**。

##### 3.2.4 I/O session state management（p19）

> [!warning] 核心考点：session 状态不能放线程里
> **I/O session 不绑定到执行线程**，因此**不能使用线程上下文（如 `ThreadLocal`）来存储 session 的状态**。
> **关于某个 session 的所有细节都必须存储在 session 自身内部。**
> （同一个 dispatch 线程会被成千上万个 session 轮流使用，`ThreadLocal` 会串味。）

```java
IOSession iosession = <...>
Object someState = <...>
iosession.setAttribute("state", someState);     // 存状态
...
IOSession iosession = <...>
Object currentState = iosession.getAttribute("state");  // 取状态
```

> [!warning] 共享对象仍需自己做线程安全
> 若**多个 session 使用共享对象**，则**对这些对象的访问必须是线程安全的**。
> `IOSession` 的属性机制只保证「状态跟着 session 走」，**不保证**属性值本身的并发安全。

##### 3.2.5 I/O session event mask（p19-p20）

可以通过**设置 session 的事件掩码（event mask）**来声明**对某类型 I/O 事件感兴趣**。

```java
IOSession iosession = <...>
iosession.setEventMask(SelectionKey.OP_READ | SelectionKey.OP_WRITE);
```

也可以**单独开关** `OP_READ` / `OP_WRITE`：

```java
iosession.setEvent(SelectionKey.OP_READ);     // 打开读关注
iosession.clearEvent(SelectionKey.OP_READ);   // 关闭读关注
```

> [!note] 关键结论：**未设置对应的 interest flag，事件通知就不会发生**
> 原话：「Event notifications will not take place if the corresponding interest flag is not set.」
> 这是非阻塞编程中最重要的**流量控制手段**：
> - **不想收数据了（下游处理不过来）→ `clearEvent(OP_READ)`**，数据留在内核缓冲/会话缓冲里，不触发 `inputReady`；
> - **暂时没数据可写 → `clearEvent(OP_WRITE)`**，否则 `OP_WRITE` 几乎总是就绪，会导致**忙循环空转（100% CPU）**。
> 这个「用完就关、要用再开」的模式，就是 NIO 的**背压（backpressure）**。

##### 3.2.6 I/O session buffers（p20）

I/O session 常常需要**维护内部 I/O 缓冲**，以便在把输入/输出数据**返回给消费者或写入底层 channel 之前对其进行变换**。

> [!note] 核心考点：HttpCore NIO 的内存管理基本原则（原话）
> 「the data a consumer can read, is only as much input data as it can process **without having to allocate more memory**」
> 即：**消费者能读的数据，只有它无需分配更多内存就能处理的那么多。**
>
> 推论：**经常会有一些输入数据未被读取，留在某个内部或外部 session 缓冲中。**
>
> I/O reactor 可以**查询这些 session 缓冲的状态**，并确保**当有更多数据被存入某个 session 缓冲时，消费者能被正确通知**，从而**在消费者有能力处理时读到剩余数据**。

**I/O session 可以通过 `SessionBufferStatus` 接口感知外部 session 缓冲的状态。**

```java
IOSession iosession = <...>
SessionBufferStatus myBufferStatus = <...>
iosession.setBufferStatus(myBufferStatus);   // 注册外部缓冲状态回调
iosession.hasBufferedInput();                // 查询：缓冲中是否还有未读输入
iosession.hasBufferedOutput();               // 查询：缓冲中是否还有未写输出
```

> [!warning] 为什么必须有 `hasBufferedInput()`
> 这是 NIO 里最容易漏的 bug：**报文只读了一半（缓冲里还有剩余），但 socket 上暂时没有新数据 → 不会再触发 `inputReady` → 处理永久卡死。**
> 因此协议处理器在每次处理完之后，**必须检查 `hasBufferedInput()` 并主动继续处理**，而不是干等下一个 `inputReady` 事件。
> 同理 `hasBufferedOutput()` 用于判断是否需要继续保持 `OP_WRITE` 关注以把剩余数据写完。

> [!info] 建议复习原书图表：第 20 页 - session 缓冲与数据流向（文字描述）
> 核心结论：**输入/输出数据可能滞留在「内部缓冲」或「外部缓冲」中，反应堆通过查询缓冲状态来决定是否继续通知消费者**——即「数据驱动」退化为「缓冲状态驱动」，这是 NIO 与阻塞 I/O 在读模型上的本质差别。

##### 3.2.7 I/O session shutdown（p20）

| 方式 | 方法 | 语义 |
|---|---|---|
| 优雅关闭 | `IOSession#close()` | 让 session ** orderly（有序地）**关闭 |
| 强制关闭 | `IOSession#shutdown()` | **强制关闭底层 channel** |

> [!note] 关键结论
> 二者区分**对于那些涉及某种 session 终止握手（session termination handshake）的 session 类型尤其重要**——最典型的就是 **SSL/TLS 连接**（TLS 有 `close_notify` 关闭握手）。
> 对普通 TCP session，二者差别不大；对 `SSLIOSession`，直接 `shutdown()` 会**跳过 TLS 关闭握手**（见 3.11.1）。

##### 3.2.8 Listening I/O reactors（p20-p21）

`ListeningIOReactor` 代表**能够在一个或多个端口上监听入站连接**的 I/O reactor（服务端用）。

```java
ListeningIOReactor ioreactor = <...>
ListenerEndpoint ep1 = ioreactor.listen(new InetSocketAddress(8081) );
ListenerEndpoint ep2 = ioreactor.listen(new InetSocketAddress(8082));
ListenerEndpoint ep3 = ioreactor.listen(new InetSocketAddress(8083));
// Wait until all endpoints are up
ep1.waitFor();
ep2.waitFor();
ep3.waitFor();
```

- **端点完全初始化后**就开始接收入站连接，并把 I/O 活动通知**传播给 `IOEventDispatch` 实例**。
- 可在**运行时获取已注册端点的集合、查询端点状态、并在需要时关闭它**。

```java
ListeningIOReactor ioreactor = <...>
Set<ListenerEndpoint> eps = ioreactor.getEndpoints();
for (ListenerEndpoint ep: eps) {
    // Still active?
    System.out.println(ep.getAddress());
    if (ep.isClosed()) {
        // If not, has it terminated due to an exception?
        if (ep.getException() != null) {
            ep.getException().printStackTrace();
        }
    } else {
        ep.close();
    }
}
```

> [!warning] 易错点：`listen()` 是异步的
> `listen()` 返回 `ListenerEndpoint` 时**端点未必已经就绪**，必须 **`waitFor()`** 后才真正开始 accept。
> 另外：**端点可能因异常而终止**（如端口被占用），此时 `ep.isClosed() == true` 且 `ep.getException() != null` ——**监听失败不会抛到 `listen()` 调用处**，必须事后查询。

> [!note] `ListenerEndpoint` 状态机
> `listen()` →（异步绑定）→ `waitFor()` → [运行中] → `close()` 或异常 → `isClosed() == true`。
> 异常信息只在 `getException()` 里，**没有回调通知**——需要轮询。

##### 3.2.9 Connecting I/O reactors（p21-p22）

`ConnectingIOReactor` 代表**能够与远程主机建立连接**的 I/O reactor（客户端用）。

```java
ConnectingIOReactor ioreactor = <...>
SessionRequest sessionRequest = ioreactor.connect(
        new InetSocketAddress("www.google.com", 80),
        null, null, null);
```

> [!note] 核心考点：建连是异步的，靠 `SessionRequest` 控制
> **打开到远程主机的连接通常是一个耗时过程，可能需要一段时间才能完成。**
> 可以通过 **`SessionRequest` 接口**来**监视和控制 session 初始化过程**。

**同步等待用法：**

```java
// Make sure the request times out if connection
// has not been established after 1 sec
sessionRequest.setConnectTimeout(1000);          // 连接超时 1000 ms
// Wait for the request to complete
sessionRequest.waitFor();                        // 阻塞等待完成
// Has request terminated due to an exception?
if (sessionRequest.getException() != null) {
    sessionRequest.getException().printStackTrace();
}
// Get hold of the new I/O session
IOSession iosession = sessionRequest.getSession();
```

> [!warning] 取消连接
> `SessionRequest` 实现**应当是线程安全的**。
> session request **可以在任何时刻通过从另一个执行线程调用 `IOSession#cancel()` 来中止**。
> （原文此处写的是 `IOSession#cancel()`，但上下文讨论的是 `SessionRequest`，且下方示例用的是 **`sessionRequest.cancel()`** —— 按原文照录并标注：**方法名此处疑为 `SessionRequest#cancel()` 之误**。）
>
> ```java
> if (!sessionRequest.isCompleted()) {
>     sessionRequest.cancel();
> }
> ```

**`ConnectingIOReactor#connect()` 的可选参数（4 个参数位）：**

| 参数位 | 类型 | 作用 |
|---|---|---|
| 1 | `InetSocketAddress`（远端地址） | **必填**，要连到哪里 |
| 2 | `InetSocketAddress`（本地地址） | **非 null 时把 socket 绑定到指定本地地址** |
| 3 | `Object`（attachment / 附加对象） | **初始化时被加入新 session 的上下文**，用于**把初始处理状态传给协议处理器** |
| 4 | `SessionRequestCallback` | **异步回调**，见下 |

```java
// 绑定指定本地地址
SessionRequest sessionRequest = ioreactor.connect(
        new InetSocketAddress("www.google.com", 80),
        new InetSocketAddress("192.168.0.10", 1234),
        null, null);

// 提供 attachment 对象（此处传 HttpHost，实现虚拟主机场景）
SessionRequest sessionRequest = ioreactor.connect(
        new InetSocketAddress("www.google.com", 80),
        null, new HttpHost("www.google.ru"), null);
IOSession iosession = sessionRequest.getSession();
HttpHost virtualHost = (HttpHost) iosession.getAttribute(
    IOSession.ATTACHMENT_KEY);
```

> [!note] 关键结论：attachment 的用途
> attachment 通过 **`IOSession.ATTACHMENT_KEY`** 取出。
> 官方示例的含义很清晰：**连接的是 `www.google.com:80` 这个真实地址，但要用 `www.google.ru` 作为 `Host` 头（虚拟主机 / 覆盖目标主机）**。
> 这正是「把**初始处理状态**传给协议处理器」的具体含义——**NIO 客户端建连时没有地方传参数，attachment 就是那个传参通道**。

**异步回调用法（`SessionRequestCallback`）：**
可以在**不必阻塞当前线程等待**的情况下，异步地对 session request 的完成作出反应。可选地提供 `SessionRequestCallback` 接口实现，以获知与 session request 相关的事件：**完成（completion）、取消（cancellation）、失败（failure）、超时（timeout）**。

```java
ConnectingIOReactor ioreactor = <...>
SessionRequest sessionRequest = ioreactor.connect(
        new InetSocketAddress("www.google.com", 80), null, null,
        new SessionRequestCallback() {
            public void cancelled(SessionRequest request) {
            }
            public void completed(SessionRequest request) {
                System.out.println("new connection to " +
                    request.getRemoteAddress());
            }
            public void failed(SessionRequest request) {
                if (request.getException() != null) {
                    request.getException().printStackTrace();
                }
            }
            public void timeout(SessionRequest request) {
            }
        });
```

> [!info] `SessionRequestCallback` 四事件速查

| 回调 | 时机 |
|---|---|
| `completed` | 连接建立成功（可 `request.getSession()`） |
| `failed` | 建连失败（`request.getException()` 取原因） |
| `timeout` | 超过 `setConnectTimeout` 设定的时间 |
| `cancelled` | 被 `cancel()` 中止 |

#### 3.3 I/O reactor configuration（p22-p23）

I/O reactor **默认使用系统相关（system dependent）配置**，在大多数情况下**应该已经足够合理**。

```java
IOReactorConfig config = IOReactorConfig.DEFAULT;
IOReactor ioreactor = new DefaultListeningIOReactor(config);
```

但在某些情况下可能需要自定义设置，例如**修改默认 socket 属性与超时值**。官方提示：**其他参数很少需要改动**。

```java
IOReactorConfig config = IOReactorConfig.custom()
        .setTcpNoDelay(true)          // 禁用 Nagle 算法（降低小包延迟）
        .setSoTimeout(5000)           // socket 超时 5000 ms
        .setSoReuseAddress(true)      // 允许地址复用（重启快）
        .setConnectTimeout(5000)      // 建连超时 5000 ms
        .build();
IOReactor ioreactor = new DefaultListeningIOReactor(config);
```

> [!tip] 四个最常用参数记忆
> `TcpNoDelay`（延迟）/ `SoTimeout`（读写超时）/ `SoReuseAddress`（重绑定）/ `ConnectTimeout`（建连超时）。
> 「其他参数很少需要改动」——面试答出这四个 + 一句「其余用 DEFAULT」即可。

##### 3.3.1 Queuing of I/O interest set operations（p23）

**背景（一个非常具体的 JVM 兼容性问题）：**

- **若干较老的 JRE 实现（主要来自 IBM）**包含 Java API 文档所称的 `java.nio.channels.SelectionKey` 的**朴素实现（naive implementation）**。
- 问题在于：在这类 JRE 中，**当 I/O selector 正在执行 select 操作时，读写 I/O interest set 可能会无限期阻塞**。
- HttpCore NIO 可被配置为在**特殊模式**下运行：**I/O interest set 操作被排队，只在 I/O selector 未进行 select 操作时才由 dispatch 线程执行**。

```java
IOReactorConfig config = IOReactorConfig.custom()
        .setInterestOpQueued(true)
        .build();
```

> [!warning] 考点：这是一个「绕过 JVM bug」的开关
> `setInterestOpQueued(true)` **不是性能优化，而是兼容性 workaround**——针对 IBM 老 JRE 上 `SelectionKey` 修改 interest set 会死锁的问题。
> 默认应为 `false`；**只有在确认运行在受影响的 JRE 上才开启**，因为它会给每次 interest set 变更引入排队开销。

#### 3.4 I/O reactor exception handling（p23-p24）

> [!note] 核心考点：异常分两类，处理方式完全不同

| 类别 | 例子 | 由谁处理 | 后果 |
|---|---|---|---|
| **协议特定异常** + **与 session channel 交互过程中抛出的 I/O 异常** | 单个连接读写出错、协议违规 | **由特定协议处理器处理** | **可能导致单个 session 终止**，但**不应影响 I/O reactor 及所有其他活跃 session** |
| **I/O reactor 自身遇到的内部问题** | **底层 NIO 类中的 I/O 异常**、**未处理的运行时异常** | `IOReactorExceptionHandler` | **通常是致命的**，会导致 **I/O reactor 自动关闭** |

**可以覆盖这个行为**，通过提供 `IOReactorExceptionHandler` 接口的自定义实现，**阻止 I/O reactor 在运行时异常或内部类 I/O 异常时自动关闭**。

```java
DefaultConnectingIOReactor ioreactor = <...>
ioreactor.setExceptionHandler(new IOReactorExceptionHandler() {
    public boolean handle(IOException ex) {
        if (ex instanceof BindException) {
            // bind failures considered OK to ignore
            return true;                       // true = 已处理，反应堆不必关闭
        }
        return false;                          // false = 让反应堆关闭
    }
    public boolean handle(RuntimeException ex) {
        if (ex instanceof UnsupportedOperationException) {
            // Unsupported operations considered OK to ignore
            return true;
        }
        return false;
    }
});
```

> [!note] 返回值语义
> `handle()` 返回 **`true` =「这个异常我已处理，可以忽略，反应堆继续运行」**；返回 **`false` =「我没处理，反应堆按默认行为关闭」**。
> 两个重载分别处理 `IOException` 与 `RuntimeException`。

> [!warning] 官方强烈警告
> 「One needs to be **very careful** about discarding exceptions **indiscriminately**. It is often **much better to let the I/O reactor shut down itself cleanly and restart it** rather than leaving it in an **inconsistent or unstable state**.」
> 即：**不要为了「不宕机」而吞掉所有异常**——宁可让反应堆干净地自杀再重启，也不要让它带着不一致状态继续跑（那会导致更难诊断的数据错乱）。

##### 3.4.1 I/O reactor audit log（p24）

若 I/O reactor **无法从 I/O 或运行时异常中自动恢复**，它将**进入 shutdown 模式**。关闭过程是**分三步**的：

| 步骤 | 动作 |
|---|---|
| ① | **关闭所有活跃 listener**，并**取消所有待处理的新 session 请求** |
| ② | 尝试**优雅关闭所有活跃 I/O session**，**给它们一些时间 flush 待输出数据并干净终止**（grace period） |
| ③ | **强制关闭**在宽限期后**仍处于活跃状态**的 I/O session |

> [!note] 为什么需要 audit log
> 「This is a fairly complex process, where **many things can fail at the same time** and **many different exceptions can be thrown** in the course of the shutdown process.」
> 关闭过程中会抛出大量异常，**包括最初导致关闭的那个原始异常**，全部被记录在 **audit log（审计日志）** 中。
> **可以检查 audit log 来决定重启 I/O reactor 是否安全。**

```java
DefaultConnectingIOReactor ioreactor = <...>
// Give it 5 sec grace period
ioreactor.shutdown(5000);
List<ExceptionEvent> events = ioreactor.getAuditLog();
for (ExceptionEvent event: events) {
    System.err.println("Time: " + event.getTimestamp());   // 异常发生时间
    event.getCause().printStackTrace();                     // 异常原因
}
```

> [!tip] 排障要点
> `getAuditLog()` 返回的 `ExceptionEvent` **按时间顺序**包含**原始异常 + 关闭过程中衍生出的所有异常**。
> 诊断「反应堆为什么自己挂了」时，**只看最后一个异常通常会误判**——要看 **`getTimestamp()` 最早的那一条**，那才是根因。

#### 3.5 Non-blocking HTTP connections（p24）

> [!note] 核心定义
> **非阻塞 HTTP 连接本质上是 `IOSession` 的包装器（wrapper），附加了 HTTP 特有的功能。**
>
> **非阻塞 HTTP 连接是有状态的（stateful）且不是线程安全的。**
> **对非阻塞 HTTP 连接的输入/输出操作，应当被限制在由 I/O 事件分发线程触发的 dispatch 事件内。**

> [!info] 对比：阻塞连接 vs 非阻塞连接

| 维度 | 阻塞（`DefaultBHttp*Connection`） | 非阻塞（`DefaultNHttp*Connection`） |
|---|---|---|
| 底层 | **任意 `Socket`**（bind 上去） | **`IOSession`**（包装它） |
| 线程绑定 | 限制在**一个线程**内交互 | 只应在 **I/O dispatch 线程的事件方法内**操作 |
| 状态存放 | 线程局部即可 | 必须存进**连接自己的 `HttpContext`** |
| 是否线程安全 | 否（仅 `shutdown()` 可跨线程） | 否（但 `IOControl` 部分线程安全） |
| 内容传输 | `InputStream` / `writeTo(OutputStream)` | `ContentDecoder` / `ContentEncoder` |
| 双工 | 请求-响应串行 | **全双工**，进出独立 |

##### 3.5.1 Execution context of non-blocking HTTP connections（p24）

非阻塞 HTTP 连接**不绑定到特定执行线程**，因此**需要维护自己的执行上下文**。
**每个非阻塞 HTTP 连接都关联一个 `HttpContext` 实例**，可用于维护处理状态。

```java
DefaultNHttpClientConnection conn = <...>
Object myStateObject = <...>
HttpContext context = conn.getContext();          // 每个连接自带上下文
context.setAttribute("state", myStateObject);
```

> [!warning] 原文矛盾：`HttpContext` 到底线程安全吗？
> - **1.3 节（p13）**：「`HttpContext` can contain arbitrary objects and therefore **may be unsafe to share between multiple threads**. Care must be taken to ensure that `HttpContext` instances can be accessed by **one thread at a time**。」
> - **3.5.1 节（p24）**：「The `HttpContext` instance **is thread-safe** and can be manipulated from multiple threads.」
>
> **两处表述直接冲突**，如实标注、不代为调和。
> 实际语义差别在于：1.3 说的是**里面装的任意对象**不安全；3.5.1 说的是**连接自带的那个 `HttpContext` 容器本身**是线程安全的（实现做了同步）。
> **保守做法：无论哪种，都不在多线程间共享可变状态**。

##### 3.5.2 Working with non-blocking HTTP connections（p24-p25）

**在任何时刻都可以获取连接上当前正在传输的请求和响应对象。**
**如果当前没有正在传输的入站或出站报文，这些对象（或两者）可以为 `null`。**

```java
NHttpConnection conn = <...>
HttpRequest request = conn.getHttpRequest();
if (request != null) {
    System.out.println("Transferring request: " +
            request.getRequestLine());
}
HttpResponse response = conn.getHttpResponse();
if (response != null) {
    System.out.println("Transferring response: " +
            response.getStatusLine());
}
```

> [!warning] 高频考点：当前请求与当前响应**未必属于同一次报文交换**！
> 原话：「the current request and the current response **may not necessarily represent the same message exchange**!」
>
> 原因：**非阻塞 HTTP 连接可以工作在 full duplex（全双工）模式**——**入站和出站报文可以彼此完全独立地处理**。
>
> 两点推论：
> 1. 好处：这让非阻塞 HTTP 连接**完全具备流水线（pipelining）能力**（见 3.10）。
> 2. 代价：**把逻辑相关的请求与响应报文配对（match），是协议处理器的工作**——框架不替你做。

**客户端提交请求的极简流程：**

```java
NHttpClientConnection conn = <...>
// Obtain execution context
HttpContext context = conn.getContext();
// Obtain processing state
Object state = context.getAttribute("state");
// Generate a request based on the state information
HttpRequest request = new BasicHttpRequest("GET", "/");
conn.submitRequest(request);                        // 提交后立刻返回，不阻塞
System.out.println(conn.isRequestSubmitted());
```

**服务端提交响应的极简流程：**

```java
NHttpServerConnection conn = <...>
// Obtain execution context
HttpContext context = conn.getContext();
// Obtain processing state
Object state = context.getAttribute("state");
// Generate a response based on the state information
HttpResponse response = new BasicHttpResponse(HttpVersion.HTTP_1_1,
    HttpStatus.SC_OK, "OK");
BasicHttpEntity entity = new BasicHttpEntity();
entity.setContentType("text/plain");
entity.setChunked(true);                            // 关键：声明 chunked
response.setEntity(entity);
conn.submitResponse(response);
System.out.println(conn.isResponseSubmitted());
```

> [!note] 关键结论：`submitRequest` / `submitResponse` 只提交「报文头」
> 提交后立刻返回，**不阻塞**；实体内容随后由 `outputReady` 事件通过 `ContentEncoder` 逐块写出（3.5.4）。
> 注意 `BasicHttpEntity` 只设了 `setChunked(true)` **而没有设 content**——内容稍后由生产者提供，这正是非阻塞模型与阻塞模型最大的差别（阻塞模型里 `StringEntity` 的内容是现成的）。

> [!warning] 官方再次提醒
> 「one should rarely need to transmit messages using these **low level** methods and should use appropriate **higher level HTTP service implementations** instead.」（与 2.1.1 结尾同一句话）
> → 用 `HttpAsyncService` / `HttpAsyncRequester`（3.8）。

##### 3.5.3 HTTP I/O control（p25-p26）

**所有非阻塞 HTTP 连接类都实现 `IOControl` 接口**，它代表**用于控制对 I/O 事件通知的关注（interest）**的连接功能子集。

> [!note] 关键结论：`IOControl` 是**完全线程安全的**
> `IOControl` 实例**应当是 fully thread-safe** 的。因此 **`IOControl` 可用于从任何线程请求/挂起 I/O 事件通知**。
> 这是整个 NIO 模型里**唯一可以跨线程安全操作的东西**——因为它的全部职责就是「开关事件关注」，不碰报文内容。

> [!warning] 与非阻塞连接交互时的特别预防措施
> **`HttpRequest` 和 `HttpResponse` 不是线程安全的**。通常建议：**非阻塞连接上的所有输入/输出操作都在 I/O 事件分发线程上执行**。

**官方推荐的跨线程模式（三步，必背）：**

| 步骤 | 动作 |
|---|---|
| ① | 用 `IOControl` 接口**把连接 I/O 事件的控制权交给另一个线程 / session** |
| ② | 若需要在该连接上执行输入/输出操作：**把所有必需信息（状态）存进连接上下文**，并通过调用 **`IOControl#requestInput()`** 或 **`IOControl#requestOutput()`** 来**请求相应的 I/O 操作** |
| ③ | **在 dispatch 线程的事件方法中**，使用**连接上下文中存储的信息**执行所需操作 |

> [!warning] dispatch 线程不能被长时间阻塞
> 「all operations that take place in the event methods should **not block for too long**, because while the dispatch thread remains blocked in one session, it is **unable to process events for all other sessions**.」
> 例外（官方明确）：**与 session 底层 channel 进行的 I/O 操作不是问题，因为它们保证是非阻塞的。**
> 即：`ContentDecoder#read()` / `ContentEncoder#write()` 可以放心调；**`Thread.sleep()`、JDBC 查询、同步 HTTP 调用不行**——必须扔给 worker 线程（见 3.8.1.2）。

> [!info] 三步模式示意（对应 3.2.5 与 3.6 的 suspend/resume）

| 场景 | 动作 |
|---|---|
| 消费者处理不过来 | 事件方法内 `ioControl.suspendInput()`（或 `clearEvent(OP_READ)`） |
| 数据在别处准备好了 | 另一线程 `conn.requestInput()` / `requestOutput()`（线程安全） |
| 恢复处理 | dispatch 线程再次触发 `inputReady` / `outputReady` |

##### 3.5.4 Non-blocking content transfer（p26-p27）

非阻塞连接的内容传输过程**与阻塞连接完全不同**，因为它必须**适应 NIO 模型的异步本质**。

> [!note] 主要区别（原文原话）
> 「The main distinction between two types of connections is **inability to use the usual, but inherently blocking `java.io.InputStream` and `java.io.OutputStream` classes** to represent streams of inbound and outbound content.」
>
> 替代方案：HttpCore NIO 提供 **`ContentEncoder`** 与 **`ContentDecoder`** 接口处理异步内容传输。
> **非阻塞 HTTP 连接会根据报文所封装实体的属性，实例化合适的内容编解码器实现。**

**入站（读）：**

```java
ContentDecoder decoder = <...>
//Read data in
ByteBuffer dst = ByteBuffer.allocate(2048);
decoder.read(dst);
// Decode will be marked as complete when
// the content entity is fully transferred
if (decoder.isCompleted()) {
    // Done
}
```

**出站（写）：**

```java
ContentEncoder encoder = <...>
// Prepare output data
ByteBuffer src = ByteBuffer.allocate(2048);
// Write data out
encoder.write(src);
// Mark content entity as fully transferred when done
encoder.complete();
```

| 方向 | 事件驱动 | 结束标志 |
|---|---|---|
| 入站 | **连接会持续触发 input 事件，直到内容实体被完整传输** | `decoder.isCompleted()` |
| 出站 | **连接会持续触发 output 事件，直到内容实体被标记为完整传输** | **必须主动调用 `encoder.complete()`** |

> [!warning] 高频易错点：出站实体仍然要提供 `HttpEntity`，但它的阻塞方法会被忽略
> 向非阻塞 HTTP 连接提交实体封装报文时，**仍然必须提供一个 `HttpEntity` 实例**——**该实体的属性被用于初始化 `ContentEncoder`**。
> 但是：**非阻塞 HTTP 连接会忽略实体中天生阻塞的 `HttpEntity#getContent()` 和 `HttpEntity#writeTo()` 方法。**
> 所以才有 3.5.2 里那个「只设 `setChunked(true)` 不设 content」的写法——**entity 在这里是「元数据载体」，不是「内容载体」**。

```java
NHttpServerConnection conn  = <...>
HttpResponse response = new BasicHttpResponse(HttpVersion.HTTP_1_1,
    HttpStatus.SC_OK, "OK");
BasicHttpEntity entity = new BasicHttpEntity();
entity.setContentType("text/plain");
entity.setChunked(true);
entity.setContent(null);          // 内容为空：真正的输出由 ContentEncoder 产生
response.setEntity(entity);
conn.submitResponse(response);
```

> [!warning] 入站实体调用阻塞方法会抛 `IllegalStateException`
> 入站的实体封装报文**也会关联一个 `HttpEntity` 实例**，但**调用 `HttpEntity#getContent()` 或 `writeTo()` 会抛 `java.lang.IllegalStateException`**。
> 该 `HttpEntity` 实例**只能用于确定入站实体的属性**，如 content length。

```java
NHttpClientConnection conn = <...>
HttpResponse response = conn.getHttpResponse();
HttpEntity entity = response.getEntity();
if (entity != null) {
    System.out.println(entity.getContentType());      // 可用
    System.out.println(entity.getContentLength());    // 可用
    System.out.println(entity.isChunked());           // 可用
    // entity.getContent()  → IllegalStateException
}
```

> [!info] 阻塞 vs 非阻塞：实体接口可用性对比

| `HttpEntity` 方法 | 阻塞模型 | 非阻塞模型（出站） | 非阻塞模型（入站） |
|---|---|---|---|
| `getContentType()` / `getContentLength()` / `isChunked()` | 可用 | 可用（用于初始化 codec） | **可用** |
| `getContent()` | 可用 | **被忽略** | **抛 `IllegalStateException`** |
| `writeTo(OutputStream)` | **主要出口** | **被忽略** | **抛 `IllegalStateException`** |

##### 3.5.5 Supported non-blocking content transfer mechanisms（p27）

非阻塞 HTTP 连接接口的默认实现同样支持 HTTP/1.1 规范定义的**三种**内容传输机制（与 2.1.3 完全对应）：

| 机制 | 结束判定 | 最大实体长度 | 备注 |
|---|---|---|---|
| **Content-Length delimited** | `Content-Length` 头的值 | `Long#MAX_VALUE` | — |
| **Identity coding** | 关闭底层连接（end of stream） | unlimited | **只能用于服务端** |
| **Chunk coding** | 分小块发送 | unlimited | — |

> [!note] 关键结论
> **合适的内容编解码器（content codec）会根据报文所封装实体的属性自动创建。**
> 注意术语变化：阻塞模型说「content **stream** class」，非阻塞模型说「content **codec**」——因为前者是流，后者是编解码器（chunked 需要编解码）。

##### 3.5.6 Direct channel I/O（p27-p28）

> [!note] 核心考点：零拷贝（zero-copy）优化
> **Content codec 被优化为尽可能直接读/写底层 I/O session 的 channel**，**在可能的情况下避免 session buffer 中的中间缓冲**。
>
> 更进一步：**那些不执行任何内容变换的 codec**（例如 **Content-Length delimited** 和 **identity** codec）**可以利用 NIO `java.nio.FileChannel` 的方法**，从而**显著提升**入站和出站文件传输操作的性能。

**入站：若 decoder 实现了 `FileContentDecoder`，可绕过 `ByteBuffer` 直接读入文件。**

```java
ContentDecoder decoder = <...>
//Prepare file channel
FileChannel dst;
//Make use of direct file I/O if possible
if (decoder instanceof FileContentDecoder) {
    long Bytesread = ((FileContentDecoder) decoder)
        .transfer(dst, 0, 2048);
     // Decode will be marked as complete when
     // the content entity is fully transmitted
     if (decoder.isCompleted()) {
         // Done
     }
}
```

**出站：若 encoder 实现了 `FileContentEncoder`，可直接从文件写出。**

```java
ContentEncoder encoder = <...>
// Prepare file channel
FileChannel src;
// Make use of direct file I/O if possible
if (encoder instanceof FileContentEncoder) {
    // Write data out
    long bytesWritten = ((FileContentEncoder) encoder)
        .transfer(src, 0, 2048);
    // Mark content entity as fully transferred when done
    encoder.complete();
}
```

> [!warning] 条件性能力，必须 `instanceof` 判断
> 直接文件 I/O **不是总有**的：它要求 **① 实际 codec 实现了 `FileContentDecoder` / `FileContentEncoder`；② codec 不做内容变换**（chunked codec 因为要加块头，**不能**直接 transfer）。
> 所以官方示例一律用 `if (decoder instanceof FileContentDecoder)` 包起来，**必须有回退路径**。
> （原文示例中 `transfer(dst, 0, 2048)` 的参数含义：目标/源 FileChannel、position **0**、最多 **2048** 字节。）

> [!info] 建议复习原书图表：第 27-28 页 - Direct channel I/O 数据路径（文字描述）
> 核心结论：**当 codec 不做内容变换时，数据可以走 `FileChannel ↔ SocketChannel` 的直传路径，跳过 session buffer 与 `ByteBuffer` 两层拷贝**——这是 HttpCore NIO「直接访问 NIO channel」特性（3.1）的兑现方式。

#### 3.6 HTTP I/O event dispatchers（p28-p30）

> [!note] 核心定义
> HTTP I/O 事件分发器的作用：**把 I/O reactor 触发的通用 I/O 事件，转换为 HTTP 协议特定的事件**。
> 它们依赖 **`NHttpClientEventHandler`** 与 **`NHttpServerEventHandler`** 接口，**把 HTTP 协议事件传播给 HTTP 协议处理器**。
>
> 即：**`IOEventDispatch`（3.2.1 的 5 个通用事件）→ HTTP 事件分发器 → `NHttp*EventHandler`（7 个 HTTP 事件）→ 你的 handler**。这是本章的**核心事件转换链条**。

##### 服务端事件：`NHttpServerEventHandler`（p28-p30）

| 事件 | 触发时机 | 要点 |
|---|---|---|
| **`connected`** | **新的入站连接已创建** | — |
| **`requestReceived`** | **收到新的 HTTP 请求** | 作为参数传入的连接**保证返回一个有效的 HTTP 请求对象**；**若请求封装了实体，此方法之后会跟一系列 `inputReady` 事件**来传输请求内容 |
| **`inputReady`** | 底层 channel **已可读取**请求实体的下一部分（经 ContentDecoder） | 若内容消费者处理不过来，**可用 `IOControl` 接口（`NHttpServerConnection` 的超接口）临时挂起 input 事件通知** |
| **`responseReady`** | 连接**已准备好接受新的 HTTP 响应** | **协议处理器如果没准备好，可以不提交响应** |
| **`outputReady`** | 底层 channel **已可写入**响应实体的下一部分（经 ContentEncoder） | 内容生产者产出不来时，可用 `IOControl` 临时挂起 output 事件 |
| **`exception`** | **读写底层 channel 时发生 I/O 错误**，或**接收 HTTP 请求时发生 HTTP 协议违规** | — |
| **`timeout`** | **在最大不活动周期内未检测到此连接上的输入** | — |
| **`closed`** | **连接已关闭** | — |

##### 客户端事件：`NHttpClientEventHandler`（p29-p30）

| 事件 | 触发时机 | 要点 |
|---|---|---|
| **`connected`** | **新的出站连接已创建** | 作为此事件参数传入的 **attachment 对象就是当初附加到 session request 上的任意对象**（呼应 3.2.9） |
| **`requestReady`** | 连接**已准备好接受新的 HTTP 请求** | **没准备好可以不提交请求** |
| **`outputReady`** | channel 已可写入请求实体的下一部分 | 可用 `IOControl` 挂起 |
| **`responseReceived`** | **收到 HTTP 响应** | 连接**保证返回有效 HTTP 响应对象**；**若响应封装实体，其后跟一系列 `inputReady`** |
| **`inputReady`** | channel 已可读取响应实体的下一部分 | 可用 `IOControl` 挂起 |
| **`exception`** | 读写 channel 时 I/O 错误，或**接收 HTTP 响应时**协议违规 | — |
| **`timeout`** | 最大不活动周期内无输入 | — |
| **`closed`** | 连接已关闭 | — |

> [!warning] 线程安全（两条，反复强调）
> 1. **`NHttpServerConnection` / `NHttpClientConnection` 与 `ContentDecoder` / `ContentEncoder` 对象不是线程安全的，只应在此方法调用的上下文中使用。**
> 2. **`IOControl` 对象可以被共享**，并**可以在其他线程上使用**，以便当 handler 有能力处理更多内容 / 有更多内容可用时**恢复 input / output 事件通知**。
>
> 这正是 3.5.3 三步模式在事件层的落地：**连接对象只在事件内用，跨线程只传 `IOControl`**。

> [!note] 服务端 vs 客户端事件序列对比（必背）

| | 服务端 | 客户端 |
|---|---|---|
| 建立 | `connected`（入站连接） | `connected`（出站连接，带 attachment） |
| 准备 | — | `requestReady` |
| 收到报文头 | `requestReceived` | `responseReceived` |
| 写内容 | `outputReady`（响应体） | `outputReady`（请求体） |
| 读内容 | `inputReady`（请求体） | `inputReady`（响应体） |
| 准备响应 | `responseReady` | — |
| 收尾 | `exception` / `timeout` / `closed` | `exception` / `timeout` / `closed` |

> [!info] 建议复习原书图表：第 28-30 页 - 服务端/客户端事件序列（文字描述）
> 核心结论：**服务端是「先 `requestReceived` 再 `responseReady`」，客户端是「先 `requestReady` 再 `responseReceived`」——两端事件名一一对应但顺序相反**；且 **`inputReady`/`outputReady` 会被触发多次**（每块内容一次），而报文头事件只触发一次。

> [!question] 自测
> 服务端收到一个 POST 请求时，事件序列是什么？
> `connected` → `requestReceived` → `inputReady`×N（传输请求体）→ `responseReady` → `outputReady`×N（写响应体）→ `closed`。

#### 3.7 Non-blocking HTTP content producers（p30）

**为什么需要专门的接口：**
非阻塞连接的内容传输过程与阻塞连接完全不同。**基于天生阻塞的 `java.io.InputStream` / `OutputStream` 的经典 I/O 抽象，显然不适合异步数据传输。**
为了**避免通过 `java.nio.channels.Channels#newChannel` 进行低效且可能阻塞的 I/O 操作重定向**，**非阻塞 HTTP 实体应当实现 NIO 特定的扩展接口 `HttpAsyncContentProducer`。**

> [!warning] 原文笔误
> 原文写作 `java.nio.channels.Channles#newChannel`，**类名 `Channles` 拼写错误**，正确为 **`java.nio.channels.Channels#newChannel`**。如实标注。
> 语义：`Channels.newChannel(InputStream)` 会把阻塞流适配成 channel，**读的时候仍然阻塞**，这在 dispatch 线程上是灾难——所以必须走 `HttpAsyncContentProducer`。

**`HttpAsyncContentProducer` 定义的三个方法：**

| 方法 | 语义 | 约束 |
|---|---|---|
| **`produceContent`** | 被调用以**把一块内容写入 `ContentEncoder`** | 若实体暂时产不出更多内容，**可用 `IOControl` 挂起 output 事件**；**当所有内容写完，生产者 MUST 调用 `ContentEncoder#complete()`** |
| **`isRepeatable`** | 判断该生产者**能否多次产出内容** | **可重复的内容生产者应当即使被关闭后也能重建其内容** |
| **`close`** | **关闭生产者并释放其当前分配的所有资源** | — |

> [!warning] 最高频 bug：忘记 `complete()`
> 原话：「When all content is finished, the producer **MUST** call `ContentEncoder#complete()`. **Failure to do so may cause the entity to be incorrectly delimited.**」
> 不调用 → 报文边界错误 → 对端一直等（chunked 没有终止块）→ **连接挂死直到超时**。
>
> 另：`ContentEncoder` **不是线程安全的**，**只应在此方法调用上下文中使用**；`IOControl` 可跨线程用于恢复 output 通知。

##### 3.7.1 Creating non-blocking entities（p30）

HttpCore NIO 中包含的**若干个** HTTP 实体实现支持 `HttpAsyncContentProducer` 接口：

- **`NByteArrayEntity`**
- **`NStringEntity`**
- **`NFileEntity`**

###### 3.7.1.1 NByteArrayEntity（p30-p31）

**简单的 self-contained、可重复**实体，内容来自给定 byte 数组，构造时传入。

```java
NByteArrayEntity entity = new NByteArrayEntity(new byte[] {1, 2, 3});
```

###### 3.7.1.2 NStringEntity（p31）

**简单的、self-contained、可重复**实体，数据来自 `java.lang.String`。
**有 2 个构造器**：① 只用给定 string 构造；② 另外还接受该 string 数据的**字符编码**。

```java
NStringEntity myEntity = new NStringEntity("important message",
        Consts.UTF_8);
```

> [!info] 与阻塞版对比
> `StringEntity`（1.1.4.3）有 **3 个**构造器（string / string+charset / string+ContentType）；**`NStringEntity` 只有 2 个**（string / string+charset），**没有直接传 `ContentType` 的构造器**。

###### 3.7.1.3 NFileEntity（p31）

该实体**从文件读取内容体**。此类**主要用于流式传输不同类型的大文件**，因此需要提供文件的内容类型，以确保内容能被接收方正确识别和处理。

```java
File staticFile = new File("/path/to/myapp.jar");
NFileEntity entity = new NFileEntity(staticFile,
    ContentType.create("application/java-archive", null));
```

> [!note] 关键结论：`NFileEntity` 能自动用上零拷贝
> 「The NHttpEntity will make use of the **direct channel I/O** whenever possible, **provided the content encoder is capable of transferring data directly from a file to the socket** of the underlying connection.」
> 即：`NFileEntity` + 支持 `FileContentEncoder` 的 codec → 走 3.5.6 的 `FileChannel.transfer` 路径。
> （原文此处把 `NFileEntity` 写成 **`NHttpEntity`**，疑为笔误/泛指「非阻塞实体」，如实标注。）

> [!info] 非阻塞实体速查

| 实体 | 来源 | 可重复 | 对应阻塞版 |
|---|---|---|---|
| `NByteArrayEntity` | byte[] | 是 | `ByteArrayEntity` |
| `NStringEntity` | String | 是 | `StringEntity` |
| `NFileEntity` | File | —（可重开文件） | `FileEntity` |

#### 3.8 Non-blocking HTTP protocol handlers（p31）

##### 3.8.1 Asynchronous HTTP service（p31-p32）

`HttpAsyncService` 是**基于非阻塞（NIO）I/O 模型的、完全异步的服务端 HTTP 协议处理器**。

**核心职责：** `HttpAsyncService` 把**通过 `NHttpServerEventHandler` 接口触发的各个独立事件**，**翻译成逻辑相关的 HTTP 报文交换**。
（这正是 3.6 所说的「事件分发器 → 协议处理器」：框架负责把 `requestReceived` / `inputReady` / `responseReady` / `outputReady` 这一串离散事件，**重新拼装成一次完整的请求-响应交换**——呼应 3.5.2「配对请求与响应是协议处理器的工作」。）

**处理流程（三步）：**

| 步骤 | 组件 | 动作 |
|---|---|---|
| ① | `HttpAsyncExpectationVerifier`（**若提供**） | 收到入站请求后，**校验报文是否符合服务端期望**（如 `Expect: 100-continue`） |
| ② | `HttpAsyncRequestHandlerResolver` | **把请求 URI 解析到**某个用于处理该 URI 的 `HttpAsyncRequestHandler` |
| ③ | `HttpAsyncRequestHandler` 实例 | **处理入站请求并生成出站响应** |

`HttpAsyncService` 同样依赖 `HttpProcessor`：**为所有出站报文生成强制性协议头**、**对所有入站/出站报文施加通用横切变换**；而**各个 HTTP request handler 负责实现应用特定的内容生成与处理**。

```java
HttpProcessor httpproc = HttpProcessorBuilder.create()
        .add(new ResponseDate())
        .add(new ResponseServer("MyServer-HTTP/1.1"))
        .add(new ResponseContent())
        .add(new ResponseConnControl())
        .build();
HttpAsyncService protocolHandler = new HttpAsyncService(httpproc, null);
IOEventDispatch ioEventDispatch = new DefaultHttpServerIODispatch(
        protocolHandler,                                    // HTTP 协议处理器
        new DefaultNHttpServerConnectionFactory(ConnectionConfig.DEFAULT));  // 连接工厂
ListeningIOReactor ioreactor = new DefaultListeningIOReactor();
ioreactor.execute(ioEventDispatch);                          // 启动
```

> [!note] 关键结论：非阻塞服务端的四件套装配顺序
> `HttpProcessor` → `HttpAsyncService` → `DefaultHttpServerIODispatch`（把 HTTP 事件处理器 + 连接工厂打包成 `IOEventDispatch`）→ `DefaultListeningIOReactor#execute()`。
> 对比阻塞服务端（2.3.1）：`HttpProcessor` → `HttpService` → 自己写 `while` 循环调 `handleRequest`。**非阻塞版没有循环——循环被 `IOReactor#execute()` 接管了。**

> [!info] 阻塞服务端 vs 异步服务端装配对比

| 环节 | 阻塞（2.3.1） | 非阻塞（3.8.1） |
|---|---|---|
| 协议处理器 | `HttpService` | `HttpAsyncService` |
| 请求处理器 | `HttpRequestHandler#handle(request, response, context)` | `HttpAsyncRequestHandler#processRequest` + `#handle(request, exchange, context)` |
| URI 映射 | `HttpRequestHandlerResolver` / `UriHttpRequestHandlerMapper` | `HttpAsyncRequestHandlerResolver` |
| 驱动方式 | **自己写 `while (conn.isOpen())` 循环** | **`IOReactor#execute(ioEventDispatch)`**（反应堆驱动） |
| 连接工厂 | 无（直接 `new DefaultBHttpServerConnection(8*1024)` + `bind(socket)`） | `DefaultNHttpServerConnectionFactory(ConnectionConfig.DEFAULT)` |
| 额外组件 | — | `HttpAsyncExpectationVerifier`、`IOEventDispatch` |

###### 3.8.1.1 Non-blocking HTTP request handlers（p32）

`HttpAsyncRequestHandler` 代表**异步处理一组特定非阻塞 HTTP 请求的例程**。
- 协议处理器负责**协议特定方面**；
- 各个 request handler 负责**应用特定的 HTTP 处理**；
- 主要目的：**生成一个带有内容实体的响应对象**发回客户端。

```java
HttpAsyncRequestHandler<HttpRequest> rh = new HttpAsyncRequestHandler<HttpRequest>() {
    public HttpAsyncRequestConsumer<HttpRequest> processRequest(
            final HttpRequest request,
            final HttpContext context) {
        // Buffer request content in memory for simplicity
        return new BasicAsyncRequestConsumer();       // 决定怎样消费请求体
    }
    public void handle(
            final HttpRequest request,
            final HttpAsyncExchange httpexchange,
            final HttpContext context) throws HttpException, IOException {
        HttpResponse response = httpexchange.getResponse();       // 取默认响应对象
        response.setStatusCode(HttpStatus.SC_OK);
        NFileEntity body = new NFileEntity(new File("static.html"),
                ContentType.create("text/html", Consts.UTF_8));
        response.setEntity(body);
        httpexchange.submitResponse(new BasicAsyncResponseProducer(response));  // 提交
    }
};
```

> [!note] 关键结论：两个方法，两种职责（与阻塞版最大的 API 差别）
> | 方法 | 职责 |
> |---|---|
> | `processRequest(request, context)` | **返回一个 `HttpAsyncRequestConsumer`**，决定**请求体怎么被消费**（示例用 `BasicAsyncRequestConsumer` 把请求体缓冲进内存） |
> | `handle(request, httpexchange, context)` | **真正的业务处理**，通过 `HttpAsyncExchange` 提交响应 |
>
> 阻塞版 `HttpRequestHandler` **只有一个 `handle(request, response, context)`**——因为阻塞模型下请求体已经被完整读出来了，不需要 consumer。

> [!warning] 线程安全（同 1.2 与 2.3.1.3）
> 「Request handlers **must be implemented in a thread-safe manner**. Similarly to servlets, request handlers should not use instance variables unless access to those variables are **synchronized**.」

###### 3.8.1.2 Asynchronous HTTP exchange（p32-p33）

> [!note] 核心考点：非阻塞 request handler 与阻塞版**最根本的区别**
> 「ability to **defer transmission of the HTTP response** back to the client **without blocking the I/O thread**, by **delegating the process of handling the HTTP request to a worker thread or another service**.」
>
> 即：**可以把响应的发送推迟到稍后**，方法是把请求处理委托给**工作线程或其他服务**——**I/O 线程不被阻塞**。
> 作为 `handle` 方法参数传入的 **`HttpAsyncExchange`** 实例，用于**在响应内容就绪后于稍后的时间点提交响应**。

**`HttpAsyncExchange` 的方法（7 个，必背）：**

| 方法 | 语义 |
|---|---|
| **`getRequest`** | 返回**收到的 HTTP 请求报文** |
| **`getResponse`** | 返回**默认的 HTTP 响应报文**，就绪后即可提交 |
| **`submitResponse`** | **提交一个 HTTP 响应并完成本次报文交换** |
| **`isCompleted`** | 判断**本次报文交换是否已完成** |
| **`setCallback`** | 设置 **`Cancellable` 回调**，在**底层连接超时**或**被客户端提前终止**时被调用；**可用于取消一个长时间运行的响应生成过程**（响应不再需要时） |
| **`setTimeout`** | 为**本次报文交换**设置超时 |
| **`getTimeout`** | 返回**本次报文交换**的超时值 |

**延迟响应的官方示例（把处理扔进新线程）：**

```java
HttpAsyncRequestHandler<HttpRequest> rh = new HttpAsyncRequestHandler<HttpRequest>() {
    public HttpAsyncRequestConsumer<HttpRequest> processRequest(
            final HttpRequest request,
            final HttpContext context) {
        // Buffer request content in memory for simplicity
        return new BasicAsyncRequestConsumer();
    }
    public void handle(
            final HttpRequest request,
            final HttpAsyncExchange httpexchange,
            final HttpContext context) throws HttpException, IOException {
        new Thread() {                                  // 委托给工作线程
            @Override
            public void run() {
                try {
                    Thread.sleep(10);
                }
                catch(InterruptedException ie) {}
                HttpResponse response = httpexchange.getResponse();
                response.setStatusCode(HttpStatus.SC_OK);
                NFileEntity body = new NFileEntity(new File("static.html"),
                        ContentType.create("text/html", Consts.UTF_8));
                response.setEntity(body);
                httpexchange.submitResponse(new BasicAsyncResponseProducer(response));
            }
        }.start();
    }
};
```

> [!warning] 跨线程安全铁律
> 「`HttpResponse` instances are **not thread-safe** and **may not be modified concurrently**. Non-blocking request handlers **must ensure HTTP response cannot be accessed by more than one thread at a time**.」
> 即：`HttpAsyncExchange` 让你可以跨线程提交，但**响应对象本身仍然不能并发修改**——**一次只能一个线程碰它**。

> [!tip] 实践要点
> `setCallback(Cancellable)` 是防止「客户端早跑了、服务端还在算」的关键：连接超时或被提前关闭时回调触发，**用来取消后台任务**（如取消数据库查询、取消下游调用）。
> 这在阻塞模型里没有对应物——阻塞模型下线程一直占着，连接断了自然就抛异常了。

###### 3.8.1.3 Asynchronous HTTP request consumer（p33-p34）

`HttpAsyncRequestConsumer` 用于**促进 HTTP 请求的异步处理**。它是一个**回调接口**，被 `HttpAsyncRequestHandler` 用来**处理入站 HTTP 请求报文，并从非阻塞服务端 HTTP 连接流式读出其内容**。

| 事件/方法 | 语义 |
|---|---|
| **`requestReceived`** | **收到 HTTP 请求报文**时调用 |
| **`consumeContent`** | 被调用以**处理来自 `ContentDecoder` 的一块内容**。消费者处理不过来时可用 `IOControl` 挂起 input 事件；可用 `ContentDecoder#isCompleted()` 判断内容是否被完全消费。**该事件仅在入站请求报文封装了内容实体时才被调用** |
| **`requestCompleted`** | 标志**请求已被完整处理** |
| **`failed`** | 标志**请求处理异常终止** |
| **`getException`** | 异常终止时返回异常；**若请求仍在进行中或成功完成，返回 `null`** |
| **`getResult`** | 返回请求执行结果（可用时）；**仍在进行中则返回 `null`** |
| **`isDone`** | 判断请求执行是否完成。**正常终止 → 用 `getResult()`；异常终止 → 用 `getException()`** |
| **`close`** | 关闭消费者并释放其当前分配的所有资源 |

> [!note] 关键结论
> `HttpAsyncRequestConsumer` 实现**应当是线程安全的**。
> `BasicAsyncRequestConsumer` 是随库提供的**非常基础的实现**——**请注意它把请求内容缓冲在内存中，因此只应用于相对较小的请求报文**。
> 大文件上传场景必须自己实现 consumer，边读边写盘（配合 3.5.6 的 `FileContentDecoder`）。

###### 3.8.1.4 Asynchronous HTTP response producer（p34-p35）

`HttpAsyncResponseProducer` 用于**促进 HTTP 响应的异步生成**。它是回调接口，被 `HttpAsyncRequestHandler` 用来**生成 HTTP 响应报文并把其内容流式写入非阻塞服务端 HTTP 连接**。

| 事件/方法 | 语义 |
|---|---|
| **`generateResponse`** | 被调用以**生成 HTTP 响应报文头** |
| **`produceContent`** | 写出一块内容到 `ContentEncoder`；**所有内容写完后生产者 MUST 调用 `ContentEncoder#complete()`**（否则实体定界错误） |
| **`responseCompleted`** | 标志**响应已被完整写出** |
| **`failed`** | 标志**响应处理异常终止** |
| **`close`** | 关闭生产者并释放资源 |

> [!warning] 原文自相矛盾：`produceContent` 的触发条件
> 原话：「This event is invoked only for if the outgoing response message has a content entity enclosed in it, **that is `HttpResponse#getEntity()` returns `null`**.」
> **前半句说「有实体才调用」，后半句却说「`getEntity()` 返回 `null`」——两者直接矛盾**（按语义应为 **returns a non-null value / 返回非 null**）。
> 3.8.2.1 的 `HttpAsyncRequestProducer#produceContent` 也有**完全相同**的矛盾写法（`HttpEntityEnclosingRequest#getEntity()` returns null）。
> 如实标注，**不代为修正**。正确理解：**当报文含有实体（entity 非 null）时才触发 `produceContent`**。
> （另：原文 "only for if" 亦为语法笔误。）

> [!note] 关键结论
> `HttpAsyncResponseProducer` 实现**应当是线程安全的**。
> `BasicAsyncResponseProducer` 是随库提供的基础实现。**若响应所封装的 `HttpEntity` 实现了 `HttpAsyncContentProducer` 接口，该生产者可以利用它高效地把报文内容流式输出到非阻塞 HTTP 连接**（呼应 3.7）。

###### 3.8.1.5 Non-blocking request handler resolver（p35）

非阻塞 HTTP request handler 的管理**与阻塞版非常相似**：通常用 `HttpAsyncRequestHandlerResolver` 实例来**维护 handler 注册表并把请求 URI 匹配到特定 handler**。

HttpCore 只包含**一个非常简单的实现**，基于**琐碎的模式匹配算法**：`HttpAsyncRequestHandlerRegistry` **只支持三种格式**：`*`、` <uri>*`、`*<uri>`。

```java
HttpAsyncRequestHandler<?> myRequestHandler1 = <...>
HttpAsyncRequestHandler<?> myRequestHandler2 = <...>
HttpAsyncRequestHandler<?> myRequestHandler3 = <...>
UriHttpAsyncRequestHandlerMapper handlerReqistry =
        new UriHttpAsyncRequestHandlerMapper();
handlerReqistry.register("/service/*", myRequestHandler1);
handlerReqistry.register("*.do", myRequestHandler2);
handlerReqistry.register("*", myRequestHandler3);
```

> [!warning] 原文不一致（同 2.3.1.2）
> 正文说实现类叫 **`HttpAsyncRequestHandlerRegistry`**，示例代码却用 **`UriHttpAsyncRequestHandlerMapper`**；且变量名 `handlerReqistry` 也是拼写错误（应为 `handlerRegistry`）。
> 匹配语义（`*` / 前缀 / 后缀）以正文为准。官方同样鼓励**提供更复杂的实现，例如基于正则表达式**。

> [!info] 阻塞 vs 非阻塞：URI 映射对照

| | 阻塞（2.3.1.2） | 非阻塞（3.8.1.5） |
|---|---|---|
| 解析器接口 | `HttpRequestHandlerResolver` | `HttpAsyncRequestHandlerResolver` |
| 正文给出的实现名 | `HttpRequestHandlerRegistry` | `HttpAsyncRequestHandlerRegistry` |
| 示例中的类名 | `UriHttpRequestHandlerMapper` | `UriHttpAsyncRequestHandlerMapper` |
| 支持格式 | `*`、` <uri>*`、`*<uri>` | 同 |

##### 3.8.2 Asynchronous HTTP request executor（p35-p36）

`HttpAsyncRequestExecutor` 是**基于 NIO 模型的、完全异步的客户端 HTTP 协议处理器**。
它把**通过 `NHttpClientEventHandler` 接口触发的各个独立事件翻译成逻辑相关的 HTTP 报文交换**（与 3.8.1 服务端侧对称）。

**职责划分（客户端侧）：**

| 组件 | 职责 |
|---|---|
| `HttpAsyncRequestExecutor` | 事件 → 报文交换的翻译 |
| `HttpAsyncRequestExecutionHandler` | **实现应用特定的内容生成与处理**，并**处理逻辑相关的一系列 HTTP 请求/响应交换**——**这些交换还可以跨越多条连接** |
| 由 `HttpAsyncRequestExecutionHandler` 实例提供的 `HttpProcessor` | 生成强制协议头 + 施加横切变换 |

**关键约定（三步，必背）：**

1. 调用方**应当**通过**连接上下文**，使用 **`HttpAsyncRequestExecutor#HTTP_HANDLER`** 属性，**传入一个 `HttpAsyncRequestExecutionHandler` 实例**，供**下一系列** HTTP 报文交换使用。
2. HTTP 交换序列**在 `HttpAsyncRequestExecutionHandler#isDone()` 返回 `true` 时被视为完成**。

```java
HttpAsyncRequestExecutor ph = new HttpAsyncRequestExecutor();
IOEventDispatch ioEventDispatch = new DefaultHttpClientIODispatch(ph,
        new DefaultNHttpClientConnectionFactory(ConnectionConfig.DEFAULT));
ConnectingIOReactor ioreactor = new DefaultConnectingIOReactor();
ioreactor.execute(ioEventDispatch);
```

> [!tip] `HttpAsyncRequester`：屏蔽底层细节的工具类
> `HttpAsyncRequester` 工具类**可用于屏蔽 `HttpAsyncRequestExecutionHandler` 管理的底层细节**。
>
> **三个明确限制（考点）：**
> 1. `HttpAsyncRequester` **只支持单次（single）HTTP 请求/响应交换**；
> 2. **不支持 HTTP 认证**；
> 3. **不自动处理重定向**。
>
> 需要认证 / 重定向 / 多步交换 → 回到 `HttpAsyncRequestExecutor` + 自己实现 `HttpAsyncRequestExecutionHandler`。

```java
HttpProcessor httpproc = HttpProcessorBuilder.create()
        .add(new RequestContent())
        .add(new RequestTargetHost())
        .add(new RequestConnControl())
        .add(new RequestUserAgent("MyAgent-HTTP/1.1"))
        .add(new RequestExpectContinue(true))
        .build();
HttpAsyncRequester requester = new HttpAsyncRequester(httpproc);
NHttpClientConnection conn = <...>
Future<HttpResponse> future = requester.execute(
        new BasicAsyncRequestProducer(
                new HttpHost("localhost"),
                new BasicHttpRequest("GET", "/")),
        new BasicAsyncResponseConsumer(),
        conn);
HttpResponse response = future.get();          // 阻塞等待（可选）
```

> [!note] 关键结论：客户端「生产者/消费者」成对出现
> `execute(请求生产者, 响应消费者, conn)` —— 出站请求由 `HttpAsyncRequestProducer` 生成，入站响应由 `HttpAsyncResponseConsumer` 消费。
> 这与服务端 3.8.1 的 `HttpAsyncRequestConsumer`（消费请求）+ `HttpAsyncResponseProducer`（生成响应）**正好镜像**。

> [!info] 服务端 / 客户端异步处理器四件套对照（必背）

| 角色 | 服务端（3.8.1） | 客户端（3.8.2） |
|---|---|---|
| 协议处理器 | `HttpAsyncService` | `HttpAsyncRequestExecutor` / `HttpAsyncRequester` |
| 事件接口 | `NHttpServerEventHandler` | `NHttpClientEventHandler` |
| I/O 分发器 | `DefaultHttpServerIODispatch` | `DefaultHttpClientIODispatch` |
| 连接工厂 | `DefaultNHttpServerConnectionFactory` | `DefaultNHttpClientConnectionFactory` |
| I/O reactor | `DefaultListeningIOReactor` | `DefaultConnectingIOReactor` |
| 消费侧 | `HttpAsyncRequestConsumer` | `HttpAsyncResponseConsumer` |
| 生产侧 | `HttpAsyncResponseProducer` | `HttpAsyncRequestProducer` |
| 业务 handler | `HttpAsyncRequestHandler` | `HttpAsyncRequestExecutionHandler` |

###### 3.8.2.1 Asynchronous HTTP request producer（p36-p37）

`HttpAsyncRequestProducer` 用于**促进 HTTP 请求的异步生成**。它是回调接口，其方法被调用以**生成 HTTP 请求报文并把报文内容流式写入非阻塞客户端 HTTP 连接**。

**可重复生产者：** 能够多次生成同一请求报文的**可重复请求生产者**，可以通过调用 **`resetRequest()`** 方法**重置到初始状态**；此时生产者应当**释放不再需要的当前已分配资源，或重新获取重复该过程所需的资源**。

| 事件/方法 | 语义 |
|---|---|
| **`getTarget`** | 被调用以**获取请求的目标主机** |
| **`generateRequest`** | 被调用以**生成 HTTP 请求报文头**。**若报文要封装内容实体，则该报文应实现 `HttpEntityEnclosingRequest` 接口** |
| **`produceContent`** | 写出一块内容到 `ContentEncoder`；**写完 MUST 调用 `complete()`** |
| **`requestCompleted`** | 标志**请求已被完整写出** |
| **`failed`** | 标志**请求处理异常终止** |
| **`resetRequest`** | 重置生产者到初始状态（可重复生产者用） |
| **`close`** | 关闭生产者并释放资源 |

> [!warning] 原文矛盾（同 3.8.1.4）
> `produceContent` 的触发条件原文写作「invoked only for if the outgoing request message has a content entity enclosed in it, that is **`HttpEntityEnclosingRequest#getEntity()` returns `null`**」——**「有实体」与「返回 null」矛盾**，如实标注。
> 正确理解：**请求实现了 `HttpEntityEnclosingRequest` 且其 `getEntity()` 非 null 时才触发。**

> [!note] 关键结论
> `HttpAsyncRequestProducer` 实现**应当是线程安全的**。
> `BasicAsyncRequestProducer` 是随库提供的基础实现；**若请求所封装的 `HttpEntity` 实现了 `HttpAsyncContentProducer`，它会利用该接口高效流式输出内容**。
> `resetRequest()` 是**非阻塞客户端支持请求重试**的基础——阻塞模型里靠 `BufferedHttpEntity`（1.1.4.7）实现可重复，NIO 里靠 `resetRequest()`。

###### 3.8.2.2 Asynchronous HTTP response consumer（p37）

`HttpAsyncResponseConsumer` 用于**促进 HTTP 响应的异步处理**。它是回调接口，其方法被调用以**处理 HTTP 响应报文并从非阻塞客户端 HTTP 连接流式读出报文内容**。

| 事件/方法 | 语义 |
|---|---|
| **`responseReceived`** | **收到 HTTP 响应报文**时调用 |
| **`consumeContent`** | 处理来自 `ContentDecoder` 的一块内容；可用 `IOControl` 挂起；用 `ContentDecoder#isCompleted()` 判断是否读完。**仅在入站响应封装了内容实体时调用** |
| **`responseCompleted`** | 标志**响应已被完整处理** |
| **`failed`** | 标志**响应处理异常终止** |
| **`getException`** | 异常终止时返回异常；**进行中或成功完成则为 `null`** |
| **`getResult`** | 返回响应处理结果（可用时）；进行中则 `null` |
| **`isDone`** | 判断响应处理是否完成；正常 → `getResult()`，异常 → `getException()` |
| **`close`** | 关闭消费者并释放资源 |

> [!note] 关键结论
> `HttpAsyncResponseConsumer` 实现**应当是线程安全的**。
> `BasicAsyncResponseConsumer` 是随库提供的**非常基础的实现**——**它把响应内容缓冲在内存中，因此只应用于相对较小的响应报文**。
> 下载大文件必须自定义 consumer（配合 `FileContentDecoder`，3.5.6）。

> [!info] 四个异步回调接口速查（3.8 全章最难记的部分）

| 接口 | 端 | 方向 | 关键方法 |
|---|---|---|---|
| `HttpAsyncRequestConsumer` | 服务端 | **读入站请求** | `requestReceived`、`consumeContent`、`requestCompleted`、`getResult`、`isDone` |
| `HttpAsyncResponseProducer` | 服务端 | **写出站响应** | `generateResponse`、`produceContent`、`responseCompleted` |
| `HttpAsyncRequestProducer` | 客户端 | **写出站请求** | `getTarget`、`generateRequest`、`produceContent`、`resetRequest` |
| `HttpAsyncResponseConsumer` | 客户端 | **读入站响应** | `responseReceived`、`consumeContent`、`responseCompleted`、`getResult`、`isDone` |

#### 3.9 Non-blocking connection pools（p37-p38）

非阻塞连接池与阻塞池**非常相似**，但有一个**显著区别**：**它们必须依赖一个 I/O reactor 来建立新连接**。

**由此产生的两条结论：**

| 结论 | 说明 |
|---|---|
| ① | 从非阻塞池**租出的连接是完全初始化好的**，并且**已经绑定到某个特定 I/O session** |
| ② | 由连接池管理的非阻塞连接**不能被绑定到任意 I/O session**（绑定关系在租出时已确定，且不可改） |

```java
HttpHost target = new HttpHost("localhost");
ConnectingIOReactor ioreactor = <...>
BasicNIOConnPool connpool = new BasicNIOConnPool(ioreactor);   // 池必须持有 reactor
connpool.lease(target, null,
        10, TimeUnit.SECONDS,                                   // 租借超时 10 秒
        new FutureCallback<BasicNIOPoolEntry>() {               // 异步回调，不是 Future.get()
            @Override
            public void completed(BasicNIOPoolEntry entry) {
                NHttpClientConnection conn = entry.getConnection();
                System.out.println("Connection successfully leased");
                // Update connection context and request output
                conn.requestOutput();                            // 关键：主动请求 output 事件
            }
            @Override
            public void failed(Exception ex) {
                System.out.println("Connection request failed");
                ex.printStackTrace();
            }
            @Override
            public void cancelled() {
            }
        });
```

> [!warning] 关键考点：归还连接很难，要用 `HttpAsyncRequester`
> 「due to **event-driven nature** of asynchronous communication model it is quite **difficult to ensure proper release of persistent connections back to the pool**」。
> 官方建议：**使用 `HttpAsyncRequester` 在幕后（behind the scene）处理连接的租借与释放。**

```java
ConnectingIOReactor ioreactor = <...>
HttpProcessor httpproc = <...>
BasicNIOConnPool connpool = new BasicNIOConnPool(ioreactor);
HttpAsyncRequester requester = new HttpAsyncRequester(httpproc);
HttpHost target = new HttpHost("localhost");
Future<HttpResponse> future = requester.execute(
        new BasicAsyncRequestProducer(
                new HttpHost("localhost"),
                new BasicHttpRequest("GET", "/")),
        new BasicAsyncResponseConsumer(),
        connpool);                       // 第三个参数传「池」而不是「连接」
```

> [!note] 关键结论：API 上的差别非常直观
> - 阻塞池（2.4）：`connpool.lease(target, null)` 返回 `Future<BasicPoolEntry>`，`poolEntry.getConnection()`，**手动 `release(entry, reusable)`**。
> - 非阻塞池：`connpool.lease(target, null, timeout, timeUnit, FutureCallback<BasicNIOPoolEntry>)`，**回调式**；租到后必须 **`conn.requestOutput()`** 主动触发 output 事件（否则不会被回调通知）。
> - **`HttpAsyncRequester#execute` 的第三个参数既可以传 `NHttpClientConnection`，也可以传连接池**——传池时租借/释放全自动。

> [!info] 阻塞池 vs 非阻塞池对比

| 维度 | `BasicConnPool`（2.4） | `BasicNIOConnPool`（3.9） |
|---|---|---|
| 依赖 | 无 | **必须持有 `ConnectingIOReactor`** |
| 租借 API | `Future<BasicPoolEntry> lease(target, state)` | `lease(target, state, timeout, unit, FutureCallback<...>)` |
| 租出的连接 | `HttpClientConnection`（阻塞） | **已初始化并绑定到特定 `IOSession`** |
| 归还 | **调用方** `connpool.release(entry, reusable)` | 难以手工归还 → **用 `HttpAsyncRequester`** |
| 默认上限 | 总 20 / 每路由 2 | 原文未给出非阻塞池的默认值（**原文缺失**） |

#### 3.10 Pipelined request execution（p38-p39）

除了普通的请求/响应执行模式，`HttpAsyncRequester` **还能够以所谓的流水线（pipelined）模式执行请求**：**若干请求被立即写出到底层连接**（不等前一个响应回来）。

> [!warning] 流水线模式下的重要限制
> **实体封装请求（entity enclosing requests）可以在流水线模式下执行，但必须禁用 'expect: continue' 握手**——**请求报文不应包含 `Expect: 100-continue` 头**。
> 原因：expect-continue 需要等服务端回 `100 Continue` 再发体，这与「立即连续写出」的流水线语义冲突。

```java
HttpProcessor httpproc = <...>
HttpAsyncRequester requester = new HttpAsyncRequester(httpproc);
HttpHost target = new HttpHost("www.apache.org");
List<BasicAsyncRequestProducer> requestProducers = Arrays.asList(
        new BasicAsyncRequestProducer(target, new BasicHttpRequest("GET", "/index.html")),
        new BasicAsyncRequestProducer(target, new BasicHttpRequest("GET", "/foundation/index.html")),
        new BasicAsyncRequestProducer(target, new BasicHttpRequest("GET", "/foundation/how-it-works.ht
);                                    // 原文此处代码被截断，见下方 warning
List<BasicAsyncResponseConsumer> responseConsumers = Arrays.asList(
        new BasicAsyncResponseConsumer(),
        new BasicAsyncResponseConsumer(),
        new BasicAsyncResponseConsumer()
);
HttpCoreContext context = HttpCoreContext.create();
Future<List<HttpResponse>> future = requester.executePipelined(
        target, requestProducers, responseConsumers, pool, context, null);
```

> [!warning] 原文代码缺失
> 示例中第三个 `BasicAsyncRequestProducer` 的 URL 写作 `"/foundation/how-it-works.ht` **且缺少右括号与分号**，属于**排版截断**（应为 `/foundation/how-it-works.html`）。
> 另外 `executePipelined` 的倒数第二个参数 `pool` 在示例**前文未定义**（应为 `BasicNIOConnPool` 实例），原文缺失，如实标注。

> [!warning] 兼容性警告（官方原话）
> 「older web servers and **especially older HTTP proxies** may be **unable to handle pipelined requests correctly**. **Use the pipelined execution mode with caution.**」
> 这是 HTTP 流水线在业界始终未能普及的现实原因——中间设备（代理）实现不正确会直接导致响应错配。

> [!note] 关键结论：为什么 NIO 才谈流水线
> 呼应 3.5.2：**非阻塞 HTTP 连接可以全双工工作，入站/出站报文可完全独立处理，这使它们「fully pipelining capable」**；代价是**请求与响应的配对成了协议处理器的责任**。
> `executePipelined` 返回的 `Future<List<HttpResponse>>` 里，响应顺序**按请求顺序一一对应**——这是流水线正确性的前提（服务端必须按序响应）。

#### 3.11 Non-blocking TLS/SSL（p39-p41）

##### 3.11.1 SSL I/O session（p39-p40）

`SSLIOSession` 是一个**装饰器类**，旨在**透明地**为**任意 `IOSession`** 扩展**基于 SSL/TLS 协议的传输层安全能力**。

> [!note] 关键结论
> **默认的 HTTP 连接实现与协议处理器，应当能够在无需特殊前置条件或修改的情况下与 SSL session 协同工作。**
> 这是装饰器模式的价值：**上层（`DefaultNHttpClientConnection`、协议处理器）完全不知道底下是 TLS。**

```java
SSLContext sslcontext = SSLContext.getInstance("Default");
sslcontext.init(null, null, null);                    // 使用默认 KeyManager/TrustManager/SecureRandom
// Plain I/O session
IOSession iosession = <...>
SSLIOSession sslsession = new SSLIOSession(
        iosession, SSLMode.CLIENT, sslcontext, null);  // 装饰：CLIENT 模式，无 SSLSetupHandler
iosession.setAttribute(SSLIOSession.SESSION_KEY, sslsession);   // 挂到 session 属性上
NHttpClientConnection conn = new DefaultNHttpClientConnection(
        sslsession, 8 * 1024);                         // 用 sslsession 构造连接（8KB 缓冲）
```

也可以使用 **`SSLNHttpClientConnectionFactory`** 或 **`SSLNHttpServerConnectionFactory`** 类**方便地创建 SSL 加密的 HTTP 连接**：

```java
SSLContext sslcontext = SSLContext.getInstance("Default");
sslcontext.init(null, null, null);
// Plain I/O session
IOSession iosession = <...>
SSLNHttpClientConnectionFactory connfactory = new SSLNHttpClientConnectionFactory(
        sslcontext, null, ConnectionConfig.DEFAULT);     // (sslcontext, sslSetupHandler, connConfig)
NHttpClientConnection conn = connfactory.createConnection(iosession);
```

> [!info] 手动装饰 vs 工厂方式

| 方式 | 步骤 | 适用场景 |
|---|---|---|
| 手动 `SSLIOSession` | ① new `SSLIOSession(iosession, SSLMode, ctx, handler)` ② `iosession.setAttribute(SSLIOSession.SESSION_KEY, sslsession)` ③ `new DefaultNHttpClientConnection(sslsession, 8*1024)` | 需要完全控制、或要理解内部机制 |
| `SSLNHttpClientConnectionFactory` | 一行 `createConnection(iosession)` | 常规用法（推荐） |

> [!note] `SSLMode`
> 示例中用 **`SSLMode.CLIENT`**；服务端侧对应 **`SSLMode.SERVER`**。
> **必须显式指定模式**——因为 TLS 握手有客户端/服务端两个方向，`SSLIOSession` 无法自动推断（这也解释了 3.11.2 里 dispatcher 需要调 `SSLIOSession#initalize()` 的原因）。

###### 3.11.1.1 SSL setup handler（p40-p41）

应用可以通过传入 **`SSLSetupHandler`** 接口的自定义实现，来**定制 TLS/SSL 协议的各个方面**。

| 事件 | 触发时机 | 用途 |
|---|---|---|
| **`initalize`** | **SSL 连接正在初始化时** | 用此回调**定制用于建立 SSL session 的 `javax.net.ssl.SSLEngine` 的属性**（协议、密码套件） |
| **`verify`** | **SSL 连接已建立、初始 SSL 握手成功完成时** | 用此回调**校验 `SSLSession` 的属性**。官方指出这里是**强制 SSL 密码强度、验证证书链、做主机名检查的正确位置** |

```java
SSLContext sslcontext = SSLContexts.createDefault();
// Plain I/O session
IOSession iosession = <...>
SSLIOSession sslsession = new SSLIOSession(
        iosession, SSLMode.CLIENT, sslcontext, new SSLSetupHandler() {
    public void initalize(final SSLEngine sslengine) throws SSLException {
        // Enforce TLS and disable SSL
        sslengine.setEnabledProtocols(new String[] {
                "TLSv1",
                "TLSv1.1",
                "TLSv1.2" });
        // Enforce strong ciphers
        sslengine.setEnabledCipherSuites(new String[] {
                "TLS_RSA_WITH_AES_256_CBC_SHA",
                "TLS_DHE_RSA_WITH_AES_256_CBC_SHA",
                "TLS_DHE_DSS_WITH_AES_256_CBC_SHA" });
    }
    public void verify(
            final IOSession iosession,
            final SSLSession sslsession) throws SSLException {
        X509Certificate[] certs = sslsession.getPeerCertificateChain();  // 取对端证书链
        // Examine peer certificate chain
        for (X509Certificate cert: certs) {
            System.out.println(cert.toString());
        }
    }
});
```

`SSLSetupHandler` 实现**也可以**与 `SSLNHttpClientConnectionFactory` / `SSLNHttpServerConnectionFactory` 一起使用：

```java
SSLContext sslcontext = SSLContexts.createDefault();
// Plain I/O session
IOSession iosession = <...>
SSLSetupHandler mysslhandler = new SSLSetupHandler() {
    public void initalize(final SSLEngine sslengine) throws SSLException {
        // Enforce TLS and disable SSL
        sslengine.setEnabledProtocols(new String[] {
                "TLSv1",
                "TLSv1.1",
                "TLSv1.2" });
    }
    public void verify(
            final IOSession iosession, final SSLSession sslsession) throws SSLException {
    }
};
SSLNHttpClientConnectionFactory connfactory = new SSLNHttpClientConnectionFactory(
        sslcontext, mysslhandler, ConnectionConfig.DEFAULT);
NHttpClientConnection conn = connfactory.createConnection(iosession);
```

> [!warning] 原文笔误（但属于 API 真实拼写）
> 方法名 **`initalize`** 少了一个 `s`（正确拼写应为 `initialize`）。
> **这不是我的笔误，也不是 PDF 抽取错误——HttpCore 4.x 的 `SSLSetupHandler` 接口方法名确实就叫 `initalize`**（历史遗留拼写错误，为保持向后兼容一直未改）。
> 实现接口时**必须照抄 `initalize`**，写成 `initialize` 会编译失败（`@Override` 报错）。
> （原文另有 `impelemntations` 一处拼写错误，为文档笔误。）

> [!warning] 安全提示：示例的 `verify()` 只打印证书，没有校验
> 官方示例中 `verify()` 只是 `System.out.println(cert.toString())`，**并没有真正校验证书链或做 hostname 检查**——正文说「this would be the right place to enforce ...」，但示例只是演示取证书链。
> **生产环境必须在此处做完整校验**，否则等于接受了任意证书（MITM 风险）。

> [!info] 阻塞 SSL vs 非阻塞 SSL 对比（贯穿第 2、3 章的重要对照）

| 维度 | 阻塞（2.5） | 非阻塞（3.11） |
|---|---|---|
| 载体 | **`SSLSocket`**（`SSLSocketFactory` 创建） | **`SSLIOSession`**（装饰 `IOSession`） |
| 上层是否需要改 | 不需要，`conn.bind(socket)` 即可 | 不需要（默认实现透明支持） |
| 握手 | 由 `SSLSocket` 在读写时自动完成 | **必须由 dispatcher 驱动**（`initalize()` / `inboundTransport()` / `outboundTransport()`） |
| 模式（客户端/服务端） | 由 socket 创建方式决定 | 需显式 `SSLMode.CLIENT` / `SSLMode.SERVER` |
| 定制 | `setEnabledProtocols` / `setEnabledCipherSuites` on socket | `SSLSetupHandler#initalize(SSLEngine)` |
| 证书校验 | `TrustManager` | `SSLSetupHandler#verify(IOSession, SSLSession)` |
| 优雅关闭 | `socket.close()` 走 TLS close_notify | `IOSession#close()` vs `shutdown()` 的区别在此**尤其重要**（3.2.7） |

##### 3.11.2 TLS/SSL aware I/O event dispatches（p40-p41）

> [!note] 核心结论：**默认分发器已经能自动处理 SSL**
> 随库提供的**默认 `IOEventDispatch` 实现**（如 **`DefaultHttpServerIODispatch`** 与 **`DefaultHttpClientIODispatch`**）会**自动检测被 SSL 加密的 session，并透明地处理 SSL 传输相关事务**。
>
> 但是：**没有继承 `AbstractIODispatch` 的自定义 I/O 事件分发器，需要采取一些额外动作，以确保传输层加密正常工作。**

**自定义 dispatcher 必须做的三件事（必背）：**

| # | 时机 | 动作 |
|---|---|---|
| ① | **SSL session 尚未初始化**时 | I/O dispatch 可能需要调用 **`SSLIOSession#initalize()`**，以**把 SSL session 置为客户端或服务端模式** |
| ② | **底层 I/O session 输入就绪（input ready）**时 | dispatcher 应先调 **`SSLIOSession#isAppInputReady()`** 检查 SSL session 是否就绪产生输入数据；**若是则把控制权交给协议处理器**；最后调用 **`SSLIOSession#inboundTransport()`**，以**完成必要的 SSL 握手并对输入数据解密** |
| ③ | **底层 I/O session 输出就绪（output ready）**时 | dispatcher 应先调 **`SSLIOSession#isAppOutputReady()`** 检查 SSL session 是否就绪接受输出数据；**若是则把控制权交给协议处理器**；最后调用 **`SSLIOSession#outboundTransport()`**，以**完成必要的 SSL 握手并对应用数据加密** |

> [!warning] 为什么 NIO + TLS 这么麻烦（对比 2.5）
> 阻塞模型里 TLS 握手由 `SSLSocket` 在 `read/write` 时**隐式、阻塞地**完成；NIO 里没有阻塞，所以**握手变成了一个必须由事件循环显式驱动的状态机**：
> `isAppInputReady()`（应用数据是否可读）→ 交给协议处理器 → `inboundTransport()`（推进握手 + 解密）。
> 顺序不能颠倒：**必须先判断「应用数据就绪」再交给 handler，最后再推进传输层**——否则 handler 会读到密文或半个握手记录。
> 这也解释了为什么 3.2.7 强调 **`IOSession#close()` 与 `shutdown()` 的区分对 SSL session 尤其重要**：只有 `close()` 才能走完 TLS `close_notify` 握手（**SSLIOSession**）。

> [!tip] 实践建议
> 除非你必须自定义 dispatcher，否则**直接用 `DefaultHttpServerIODispatch` / `DefaultHttpClientIODispatch`**（它们继承 `AbstractIODispatch`），SSL 就自动生效。这正是 3.8.1 / 3.8.2 装配代码里用它们的原因。

#### 3.12 Embedded non-blocking HTTP server（p41）

**从 4.4 版本起**，HttpCore 随包提供一个**基于上述非阻塞 I/O 组件的嵌入式非阻塞 HTTP 服务器**。

```java
HttpAsyncRequestHandler<?> requestHandler = <...>
HttpProcessor httpProcessor = <...>
SocketConfig socketConfig = SocketConfig.custom()
        .setSoTimeout(15000)
        .setTcpNoDelay(true)
        .build();
final HttpServer server = ServerBootstrap.bootstrap()
        .setListenerPort(8080)
        .setHttpProcessor(httpProcessor)
        .setSocketConfig(socketConfig)
        .setExceptionLogger(new StdErrorExceptionLogger())
        .registerHandler("*", requestHandler)
        .create();
server.start();
server.awaitTermination(Long.MAX_VALUE, TimeUnit.DAYS);
Runtime.getRuntime().addShutdownHook(new Thread() {
    @Override
    public void run() {
        server.shutdown(5, TimeUnit.SECONDS);
    }
});
```

> [!info] 嵌入式服务器：阻塞版 vs 非阻塞版（**API 完全相同**）
> 对比 2.6 的阻塞版代码，**两者逐行一致**：同样的 `ServerBootstrap.bootstrap()`、同样的 `SocketConfig`（`setSoTimeout(15000)` + `setTcpNoDelay(true)`）、同样的 `StdErrorExceptionLogger`、同样的 `registerHandler("*", ...)`、同样的 `shutdown(5, TimeUnit.SECONDS)`。
> **唯一可见差别是 handler 类型**：阻塞版是 `HttpRequestHandler`，非阻塞版是 **`HttpAsyncRequestHandler<?>`**。
>
> 核心结论：**`ServerBootstrap` 是「与 I/O 模型无关」的统一入口**——这正是前言 Scope 里「A consistent API for building both synchronous and asynchronous HTTP services」的兑现。
> 代价是：非阻塞版你拿到的是 `HttpAsyncRequestHandler`，**必须用异步回调风格写业务代码**（`processRequest` + `handle` + `HttpAsyncExchange`）。

> [!question] 第 3 章自测
> 1. `IOEventDispatch` 的 5 个通用事件是什么？服务端/客户端的 7 个 HTTP 事件各是什么？
> 2. 为什么事件方法里不能阻塞 dispatch 线程？为什么说 channel I/O 是例外？
> 3. `IOSession` 的状态为什么不能用 `ThreadLocal`？
> 4. 事件掩码 `OP_READ` / `OP_WRITE` 的开关分别解决什么问题？
> 5. `hasBufferedInput()` 不检查会出什么 bug？
> 6. `IOReactorExceptionHandler` 返回 `true` / `false` 分别意味着什么？官方对它有什么警告？
> 7. 非阻塞实体的 `getContent()` 在出站时被怎样处理？在入站时呢？
> 8. `produceContent` 结束时必须调用什么？不调用会怎样？
> 9. 四个异步回调接口（consumer/producer）分别属于哪一端、哪个方向？
> 10. 非阻塞池与阻塞池最重要的区别是什么？为什么难以手工归还连接？
> 11. 流水线模式下对 `Expect: 100-continue` 有什么要求？官方对兼容性的警告是什么？
> 12. 自定义 I/O dispatcher 处理 SSL 时必须做的三件事是什么？

---

### 第 4 章 Advanced topics（p42）

> [!abstract] 本章主线
> 第 4 章只有一节：**报文解析与格式化框架**（4.1）。它回答「HttpCore 凭什么又小又快」。
> 三个核心设计目标：**expressive & flexible（表达力与灵活性）** + **memory efficient（内存高效）** + **fast（快）**。
> 官方给出的量化指标：**接近零的中间垃圾（near zero intermediate garbage）** 与 **接近零拷贝的缓冲（near zero-copy buffering）**。
> **最重要的一句**：**同一套 HTTP 报文解析与格式化 API 及其实现，同时被阻塞与非阻塞两种传输实现使用**——这有助于**确保无论采用哪种 I/O 模型，HTTP 服务的行为都一致**。

> [!warning] 关于 `HttpParams`：原文缺失说明
> 任务要求覆盖「`HttpParams` 全部核心参数（`core.connection` / `core.socket` / `core.session` 相关）」，但**本教程（4.4 版）正文中并未出现 `HttpParams` 章节或参数清单**——全书自始至终使用 **`ConnectionConfig` / `SocketConfig` / `IOReactorConfig`** 这三个类型化配置对象（见 2.6、3.3、3.8.1），这正反映了 HttpCore 4.x 用**类型安全配置对象取代字符串键 `HttpParams`** 的演进。
> **如实标注：原文此处缺失，不编造参数表。** 本笔记中所有出现的具体参数值（如 `setSoTimeout(15000)`、`setMaxTotal(200)`、`setInterestOpQueued(true)`、`ConnectionConfig.DEFAULT`）均为原文实际出现过的数值。

#### 4.1 HTTP message parsing and formatting framework（p42）

> [!note] 三层组件结构（本章骨架）

| 层级 | 组件 | 作用 |
|---|---|---|
| **字符层** | `CharArrayBuffer`、`ParserCursor` | 存放/定位一行字符 |
| **行层** | `LineParser` / `LineFormatter`、`HeaderValueParser` / `HeaderValueFormatter` | 解析/格式化起始行、状态行、头部行、头部值元素 |
| **报文流层** | `SessionInputBuffer` / `SessionOutputBuffer` | 处理 CR-LF 定界行、中间缓冲（**分阻塞/非阻塞两套实现**） |
| **报文层** | `HttpMessageParser` / `HttpMessageWriter`（阻塞）<br>`NHttpMessageParser` / `NHttpMessageWriter`（非阻塞） | 粗粒度门面（facade），一次解析/写出整个报文 |

> [!info] 建议复习原书图表：第 42 页 - 报文解析框架分层（文字描述）
> 核心结论：**从「字符缓冲」到「行解析」到「报文解析」的三层结构，且阻塞与非阻塞共享行层与报文层**——这是「同一套 API 用于两种 I/O 模型」得以成立的结构性原因；差异**只被隔离在 `SessionInputBuffer` / `SessionOutputBuffer` 这一层**。

##### 4.1.1 HTTP line parsing and formatting（p42-p44）

HttpCore 为其**所有**行解析与格式化方法使用若干**底层组件**。

###### CharArrayBuffer（p42）

`CharArrayBuffer` 表示**一个字符序列**，通常是 HTTP 报文流中的**单行**（如请求行、状态行或头部）。
内部**由一个 char 数组支撑**，**可在需要时扩容以容纳更多输入**。它还提供若干用于**操作缓冲内容、存入更多数据、取回数据子集**的工具方法。

```java
CharArrayBuffer buf = new CharArrayBuffer(64);      // 初始容量 64 个字符
buf.append("header:  data ");
int i = buf.indexOf(':');                            // 找冒号位置
String s = buf.substringTrimmed(i + 1, buf.length()); // 取冒号后、去首尾空白
System.out.println(s);
System.out.println(s.length());
```

`stdout >`

```
data
4
```

> [!note] 关键结论
> `substringTrimmed(i+1, len)` **自动去掉首尾空白**——所以 `"  data "` 得到 `"data"`（长度 **4**）。
> 这正是 HTTP 头部值解析的标准行为（`Header: value` 冒号后的空格属于格式而非内容）。

###### ParserCursor（p42-p43）

`ParserCursor` 表示**一次解析操作的上下文**：**限定解析范围的边界（bounds）** 与 **解析操作预期从哪个当前位置开始**。

```java
CharArrayBuffer buf = new CharArrayBuffer(64);
buf.append("header:  data ");
int i = buf.indexOf(':');
ParserCursor cursor = new ParserCursor(0, buf.length());   // (lowerBound, upperBound)
cursor.updatePos(i + 1);                                    // 把当前位置挪到冒号后
System.out.println(cursor);
```

`stdout >`

```
[0>7>14]
```

> [!note] 输出格式解读
> `[0>7>14]` = **`[下界 > 当前位置 > 上界]`**：
> - `0` = 下界（构造时传入）
> - `7` = 当前位置（`indexOf(':')` = 6，`updatePos(6+1)` = **7**）
> - `14` = 上界 = `buf.length()`（`"header:  data "` 共 **14** 个字符）
>
> 关键结论：**`ParserCursor` 是可变的游标**——解析器每解析掉一段就推进 `pos`，因此**连续对同一个 buffer 调用多次 `parseHeaderElement` 就能依次取出多个元素**（见下方 `HeaderValueParser` 示例）。

###### LineParser（p43）

`LineParser` 是**解析 HTTP 报文头部区（head section）中各行**的接口。**分别有**解析**请求行、状态行、头部行**的方法**。
**待解析的行是「在内存中」传入的——解析器不依赖任何特定的 I/O 机制。**

```java
CharArrayBuffer buf = new CharArrayBuffer(64);
buf.append("HTTP/1.1 200");
ParserCursor cursor = new ParserCursor(0, buf.length());
LineParser parser = BasicLineParser.INSTANCE;
ProtocolVersion ver = parser.parseProtocolVersion(buf, cursor);   // 只解析出协议版本
System.out.println(ver);
System.out.println(buf.substringTrimmed(
        cursor.getPos(),                                          // 游标已前移
        cursor.getUpperBound()));
```

`stdout >`

```
HTTP/1.1
200
```

```java
CharArrayBuffer buf = new CharArrayBuffer(64);
buf.append("HTTP/1.1 200 OK");
ParserCursor cursor = new ParserCursor(0, buf.length());
LineParser parser = new BasicLineParser();
StatusLine sl = parser.parseStatusLine(buf, cursor);   // 解析出完整状态行
System.out.println(sl.getReasonPhrase());
```

`stdout >`

```
OK
```

> [!note] 关键结论
> `LineParser` **完全与 I/O 解耦**（「does not depend on any specific I/O mechanism」）——它只吃 `CharArrayBuffer` + `ParserCursor`。
> 好处：**可单测、可复用、阻塞与非阻塞共用**。
> `BasicLineParser.INSTANCE` 是单例（无状态），也可 `new BasicLineParser()`。

###### LineFormatter（p43）

`LineFormatter` 用于**格式化 HTTP 报文头部区的各个元素**。它是 **`LineParser` 的补集（complement）**，同样**分别有**格式化**请求行、状态行、头部行**的方法。

> [!warning] 易错点：格式化结果**不含**结尾的 CR-LF
> 原话：「Please note the formatting **does not include the trailing line break sequence CR-LF**.」
> 即：`formatRequestLine` 只写 `GET / HTTP/1.1`，**CRLF 要由调用方（通常是 `SessionOutputBuffer#writeLine`）另外写**。这是为了写最后一行时不产生多余空行。

```java
CharArrayBuffer buf = new CharArrayBuffer(64);
LineFormatter formatter = new BasicLineFormatter();
formatter.formatRequestLine(buf,
    new BasicRequestLine("GET", "/", HttpVersion.HTTP_1_1));
System.out.println(buf.toString());
formatter.formatHeader(buf,
    new BasicHeader("Content-Type", "text/plain"));
System.out.println(buf.toString());
```

`stdout >`

```
GET / HTTP/1.1
Content-Type: text/plain
```

###### HeaderValueParser（p43-p44）

`HeaderValueParser` 是**把头部值解析为元素（elements）**的接口。

```java
CharArrayBuffer buf = new CharArrayBuffer(64);
HeaderValueParser parser = new BasicHeaderValueParser();
buf.append("name1=value1; param1=p1, " +
    "name2 = \"value2\", name3  = value3");
ParserCursor cursor = new ParserCursor(0, buf.length());
System.out.println(parser.parseHeaderElement(buf, cursor));
System.out.println(parser.parseHeaderElement(buf, cursor));
System.out.println(parser.parseHeaderElement(buf, cursor));
```

`stdout >`

```
name1=value1; param1=p1
name2=value2
name3=value3
```

> [!note] 关键结论：**同一个 cursor 连续调用三次 = 依次取出三个元素**
> 这是 `ParserCursor` 可变游标设计的直接体现：每次 `parseHeaderElement` 都会把 cursor 推进到下一个元素起点。
> 同时可见两条解析规则：① **引号被剥离**（`"value2"` → `value2`）；② **等号周围/元素间的多余空白被忽略**（`name2 = "value2"`、`name3  = value3`）。
> 对比 1.1.2.3 的 `BasicHeaderElementIterator`——**那一层是面向 `HttpResponse` 的便利 API，这里是最底层的字符级 API**。

###### HeaderValueFormatter（p44）

`HeaderValueFormatter` 是**格式化头部值元素**的接口，是 **`HeaderValueParser` 的补集**。

```java
CharArrayBuffer buf = new CharArrayBuffer(64);
HeaderValueFormatter formatter = new BasicHeaderValueFormatter();
HeaderElement[] hes = new HeaderElement[] {
        new BasicHeaderElement("name1", "value1",
                new NameValuePair[] {
                    new BasicNameValuePair("param1", "p1")} ),
        new BasicHeaderElement("name2", "value2"),
        new BasicHeaderElement("name3", "value3"),
};
formatter.formatElements(buf, hes, true);     // 第三参数 true = 给值加引号
System.out.println(buf.toString());
```

`stdout >`

```
name1="value1"; param1="p1", name2="value2", name3="value3"
```

> [!warning] 注意：格式化会给值加引号，而解析会剥掉引号
> 上方示例中 `formatElements(buf, hes, true)` 的**第三个参数 `true` 表示「quote values」**，所以输出里 `value1`、`value2`、`value3` **都带引号**。
> 而 `HeaderValueParser` 解析时会把引号剥掉。**二者是补集但并非逐字节可逆**——`true` 时多出引号，`false` 时才更接近原样。
> 这是「格式化 + 解析」往返测试时最容易踩的坑。

> [!info] 行层组件速查（4.1.1）

| 用途 | 解析 | 格式化 |
|---|---|---|
| 行（请求行/状态行/头部行） | `LineParser`（`BasicLineParser`） | `LineFormatter`（`BasicLineFormatter`） |
| 头部值元素 | `HeaderValueParser`（`BasicHeaderValueParser`） | `HeaderValueFormatter`（`BasicHeaderValueFormatter`） |
| 承载 | `CharArrayBuffer` + `ParserCursor` | `CharArrayBuffer` |

##### 4.1.2 HTTP message streams and session I/O buffers（p44-p45）

HttpCore 为**阻塞与非阻塞**两种 I/O 模型提供了若干工具类，用于：
- **促进 HTTP 报文流的处理**；
- **简化 HTTP 报文中 CR-LF 定界行的处理**；
- **管理中间数据缓冲**。

**HTTP 连接实现通常依赖 session 输入/输出缓冲来读写 HTTP 报文流。**
**Session 输入/输出缓冲的实现是 I/O 模型特定的，并分别针对阻塞或非阻塞操作做了优化。**

> [!note] 核心结论：**I/O 模型差异被隔离在 buffer 这一层**
> 上层（`HttpMessageParser` / `HttpMessageWriter`、`LineParser`）**完全不知道**底下是 socket 还是 NIO channel。
> 这解释了 4.1 开头那句「同一套 API 被两种传输实现使用」。

###### 阻塞模型：socket 绑定的 session buffer（p44）

阻塞 HTTP 连接使用 **socket 绑定的 session 缓冲**传输数据。
Session buffer 接口**类似于 `java.io.InputStream` / `java.io.OutputStream`**，但**额外提供读写 CR-LF 定界行的方法**。

```java
Socket socket1 = <...>
Socket socket2 = <...>
HttpTransportMetricsImpl metrics = new HttpTransportMetricsImpl();
SessionInputBufferImpl inbuffer = new SessionInputBufferImpl(metrics, 8 * 1024);
inbuffer.bind(socket1.getInputStream());            // 绑定到 socket 输入流
SessionOutputBufferImpl outbuffer = new SessionOutputBufferImpl(metrics, 8 * 1024);
outbuffer.bind(socket2.getOutputStream());
CharArrayBuffer linebuf = new CharArrayBuffer(1024);
inbuffer.readLine(linebuf);                          // 读一整行（CR-LF 定界）
outbuffer.writeLine(linebuf);                        // 写一整行（含 CR-LF）
```

###### 非阻塞模型：面向 NIO channel 的 session buffer（p44-p45）

非阻塞 HTTP 连接使用**针对从非阻塞 NIO channel 读写而优化的 session 缓冲**。
NIO session 输入/输出缓冲帮助**在非阻塞 I/O 模式下处理 CR-LF 定界行**。

```java
ReadableByteChannel channel1 = <...>
WritableByteChannel channel2 = <...>
SessionInputBuffer inbuffer = new SessionInputBufferImpl(8 * 1024);
SessionOutputBuffer outbuffer = new SessionOutputBufferImpl(8 * 1024);
CharArrayBuffer linebuf = new CharArrayBuffer(1024);
boolean endOfStream = false;
int bytesRead = inbuffer.fill(channel1);        // 显式从 channel 填充缓冲
if (bytesRead == -1) {
    endOfStream = true;                          // -1 = 流结束
}
if (inbuffer.readLine(linebuf, endOfStream)) {   // 注意：需要显式传 endOfStream
    outbuffer.writeLine(linebuf);
}
if (outbuffer.hasData()) {                       // 有数据才 flush
    outbuffer.flush(channel2);                   // 显式 flush 到 channel
}
```

> [!info] 阻塞 vs 非阻塞：session buffer API 对比（必背）

| 维度 | 阻塞 `SessionInputBufferImpl` | 非阻塞 `SessionInputBufferImpl` |
|---|---|---|
| 构造 | `(HttpTransportMetricsImpl metrics, 8*1024)` | `(8*1024)`（**无 metrics 参数**） |
| 绑定 | `bind(socket.getInputStream())` / `bind(socket.getOutputStream())` | **不 bind**，每次显式 `fill(channel)` / `flush(channel)` |
| 读数据 | 内部隐式从流读（阻塞直到够） | **`fill(channel)` 返回读取字节数；`-1` 表示流结束** |
| 读行 | `readLine(linebuf)` | **`readLine(linebuf, endOfStream)`**（必须自己传 EOF 标志） |
| 写数据 | `writeLine(linebuf)`（内部缓冲，写时 flush） | `writeLine(linebuf)` + **`hasData()` 检查 + `flush(channel)`** |
| 返回语义 | 阻塞至完成 | **返回「本次能读到多少」**（呼应 3.1「只读能处理的量」） |

> [!warning] 易错点：非阻塞版的 `readLine` 需要额外的 `endOfStream` 参数
> 原因：**阻塞流读到 `-1` 就知道结束了；非阻塞 channel 一次 `fill` 返回 0 字节既可能是「暂无数据」也可能是「结束」**，因此必须由调用方把 `fill` 得到的 `-1` 结论**显式传回**给 `readLine`。
> 漏传 → 最后一行（没有 CRLF 结尾的那行）永远读不出来。

##### 4.1.3 HTTP message parsers and formatters（p45-p46-p47）

HttpCore 另外提供**粗粒度的门面型（facade type）接口**，用于 HTTP 报文的解析与格式化。
**这些接口的默认实现建立在 `SessionInputBuffer` / `SessionOutputBuffer` 与 `HttpLineParser` / `HttpLineFormatter` 实现所提供的功能之上。**

> [!note] 关键结论：门面层 = 一次调用搞定整个报文
> 4.1.1 是「一行一行解析」，4.1.3 是「一次解析出整个 `HttpRequest` / `HttpResponse`」。两者是**同一套实现的不同粒度**，不是两套东西。

###### 阻塞连接的解析 / 写出（p45）

```java
// 请求
SessionInputBuffer inbuffer = <...>
SessionOutputBuffer outbuffer = <...>
HttpMessageParser<HttpRequest> requestParser = new DefaultHttpRequestParser(
    inbuffer);
HttpRequest request = requestParser.parse();
HttpMessageWriter<HttpRequest> requestWriter = new DefaultHttpRequestWriter(
    outbuffer);
requestWriter.write(request);

// 响应
HttpMessageParser<HttpResponse> responseParser = new DefaultHttpResponseParser(
        inbuffer);
HttpResponse response = responseParser.parse();
HttpMessageWriter<HttpResponse> responseWriter = new DefaultHttpResponseWriter(
        outbuffer);
responseWriter.write(response);
```

###### 非阻塞连接的解析 / 写出（p46）

```java
// 请求
SessionInputBuffer inbuffer = <...>
SessionOutputBuffer outbuffer  = <...>
NHttpMessageParser<HttpRequest> requestParser = new DefaultHttpRequestParser(
        inbuffer);
HttpRequest request = requestParser.parse();
NHttpMessageWriter<HttpRequest> requestWriter = new DefaultHttpRequestWriter(
        outbuffer);
requestWriter.write(request);

// 响应
NHttpMessageParser<HttpResponse> responseParser = new DefaultHttpResponseParser(
        inbuffer);
HttpResponse response = responseParser.parse();
NHttpMessageWriter responseWriter = new DefaultHttpResponseWriter(
        outbuffer);
responseWriter.write(response);
```

> [!note] 关键结论：阻塞与非阻塞在门面层的差别**只有接口类型**
> | | 阻塞 | 非阻塞 |
> |---|---|---|
> | 解析器接口 | `HttpMessageParser<T>` | **`NHttpMessageParser<T>`** |
> | 写出器接口 | `HttpMessageWriter<T>` | **`NHttpMessageWriter<T>`** |
> | 默认实现类 | `DefaultHttpRequestParser` / `DefaultHttpResponseParser` / `DefaultHttpRequestWriter` / `DefaultHttpResponseWriter` | **类名相同**（`DefaultHttpRequestParser` 等同时实现两套接口） |
>
> 这直接印证了 4.1 开头那句话：**同一套实现同时服务于两种 I/O 模型**。

###### 通过连接工厂插入自定义解析器 / 写出器（p45-p47）

**阻塞版：**

```java
HttpMessageWriterFactory<HttpResponse> responseWriterFactory =
                                new HttpMessageWriterFactory<HttpResponse>() {
    @Override
    public HttpMessageWriter<HttpResponse> create(
            SessionOutputBuffer buffer) {
        HttpMessageWriter<HttpResponse> customWriter = <...>
        return customWriter;
    }
};
HttpMessageParserFactory<HttpRequest> requestParserFactory =
                                new HttpMessageParserFactory<HttpRequest>() {
    @Override
    public HttpMessageParser<HttpRequest> create(
            SessionInputBuffer buffer,
            MessageConstraints constraints) {      // 阻塞版多一个 constraints 参数
        HttpMessageParser<HttpRequest> customParser = <...>
        return customParser;
    }
};
HttpConnectionFactory<DefaultBHttpServerConnection> cf =
                                new DefaultBHttpServerConnectionFactory(
        ConnectionConfig.DEFAULT,
        requestParserFactory,
        responseWriterFactory);
Socket socket = <...>
DefaultBHttpServerConnection conn = cf.createConnection(socket);
```

**非阻塞版：**

```java
NHttpMessageWriterFactory<HttpResponse> responseWriterFactory =
                        new NHttpMessageWriterFactory<HttpResponse>() {
    @Override
    public NHttpMessageWriter<HttpResponse> create(SessionOutputBuffer buffer) {
        NHttpMessageWriter<HttpResponse> customWriter = <...>
        return customWriter;
    }
};
NHttpMessageParserFactory<HttpRequest> requestParserFactory =
                        new NHttpMessageParserFactory<HttpRequest>() {
    @Override
    public NHttpMessageParser<HttpRequest> create(
            SessionInputBuffer buffer, MessageConstraints constraints) {
        NHttpMessageParser<HttpRequest> customParser = <...>
        return customParser;
    }
};
NHttpConnectionFactory<DefaultNHttpServerConnection> cf =
                        new DefaultNHttpServerConnectionFactory(
        null,                                   // 第一个参数为 null
        requestParserFactory,
        responseWriterFactory,
        ConnectionConfig.DEFAULT);              // ConnectionConfig 在**最后**一位
IOSession iosession = <...>
DefaultNHttpServerConnection conn = cf.createConnection(iosession);
```

> [!warning] 两个工厂的构造参数**顺序不同**（极易记混）
> | | 阻塞 `DefaultBHttpServerConnectionFactory` | 非阻塞 `DefaultNHttpServerConnectionFactory` |
> |---|---|---|
> | 参数 1 | **`ConnectionConfig.DEFAULT`** | **`null`** |
> | 参数 2 | `requestParserFactory` | `requestParserFactory` |
> | 参数 3 | `responseWriterFactory` | `responseWriterFactory` |
> | 参数 4 | — | **`ConnectionConfig.DEFAULT`** |
>
> 即：**`ConnectionConfig` 在阻塞版是第 1 个参数，在非阻塞版是第 4 个参数**。原文代码示例如此，照录。

> [!note] 关键结论：自定义解析器的典型用途
> 替换默认解析器可实现：放宽/收紧报文约束（`MessageConstraints` 控制最大行长度、最大头部数量）、容忍不规范的报文（兼容烂客户端）、支持非标准方法名等。
> 注意 **parser factory 比 writer factory 多一个 `MessageConstraints constraints` 参数**——因为**解析才需要防止恶意输入**（防止超长头部打爆内存），写出不需要。

##### 4.1.4 HTTP header parsing on demand（p47）

`HttpMessageParser` 与 `NHttpMessageParser` 接口的默认实现**不会立即解析 HTTP 头部**。
**头部值的解析被推迟到其属性被访问时才进行。**
**那些从未被应用使用过的头部，将完全不会被解析。**
支撑头部的 `CharArrayBuffer` **可以通过可选的 `FormattedHeader` 接口获取**。

```java
HttpResponse response = <...>
Header h1 = response.getFirstHeader("Content-Type");
if (h1 instanceof FormattedHeader) {
    CharArrayBuffer buf = ((FormattedHeader) h1).getBuffer();  // 拿到原始字符缓冲
    System.out.println(buf);
}
```

> [!note] 关键结论：这是「near zero intermediate garbage」的实现机制
> 报文进来时，头部**只是被切成「一行」存进 `CharArrayBuffer`**，**不做 tokenize**；只有当你调 `getElements()` / `getName()` / `getValue()` 时才解析。
> 于是：**不被访问的头部 = 零解析开销 + 零临时对象**。这正是前言 Goal「small (predictable) memory footprint」的技术兑现，也与 1.1.2.3 的「lazy parsing」首尾呼应。

> [!warning] `FormattedHeader` 是**可选**接口
> 原文用词是「**optional** `FormattedHeader` interface」——**并非所有 `Header` 实现都实现它**（例如你自己 `new BasicHeader(...)` 构造的头部就没有底层 `CharArrayBuffer`）。
> 所以**必须先 `instanceof` 判断**，不能强转。这是 1.1.2.3 与 4.1.4 共同的编码纪律。

> [!info] 第 4 章知识点与前面章节的回指关系

| 第 4 章概念 | 回指 |
|---|---|
| `CharArrayBuffer` 惰性解析头部 | 1.1.2.3「headers are tokenized only on demand」 |
| `SessionInputBuffer` 阻塞实现 | 2.1.1 `DefaultBHttpServerConnection(8 * 1024)` —— 那个 8KB 就是它 |
| `SessionInputBuffer` 非阻塞实现 | 3.5 非阻塞连接 + 3.2.6 `SessionBufferStatus` |
| `MessageConstraints` | 3.8.1 `ConnectionConfig.DEFAULT`（连接工厂参数） |
| 同一套 API 用于两种模型 | 前言 Scope「A consistent API for building both synchronous and asynchronous HTTP services」 |

> [!question] 第 4 章自测
> 1. HttpCore 报文处理框架的两个量化性能指标是什么？
> 2. `ParserCursor` 输出 `[0>7>14]` 三个数字各是什么含义？
> 3. `LineFormatter` 格式化结果是否包含结尾 CR-LF？
> 4. 非阻塞 `SessionInputBufferImpl` 的 `readLine` 为什么多一个 `endOfStream` 参数？`fill()` 返回 `-1` 表示什么？
> 5. 阻塞与非阻塞的报文解析器接口分别叫什么？默认实现类名是否相同？
> 6. `DefaultBHttpServerConnectionFactory` 与 `DefaultNHttpServerConnectionFactory` 的参数顺序有何不同？
> 7. 为什么只有 parser factory（而非 writer factory）带 `MessageConstraints` 参数？
> 8. 惰性解析头部的性能意义是什么？如何拿到头部背后的原始 `CharArrayBuffer`？

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. **HttpCore 的三条 Scope、四条 Goals、两条 is NOT** 分别是什么？它不是什么的替代品？
> 2. HTTP 报文对象模型中，请求头与响应头各由什么组成？哪些响应不带实体？
> 3. 实体按内容来源分哪三类？哪一类一定不可重复？如何把不可重复变可重复？
> 4. `HttpEntity#getContent()` 什么时候会抛 `UnsupportedOperationException`？非阻塞入站实体调它会抛什么？
> 5. 客户端与服务端的 **Required** 拦截器各是哪些？`Transfer-Content` 这个原文写法错在哪？
> 6. 拦截器何时必须按特定顺序添加？`HttpContext` 在 1.3 与 3.5.1 两处的线程安全表述为何矛盾？
> 7. 阻塞模型适用的量化边界是什么？为什么「连接多数空闲」时该换 NIO？
> 8. `HttpConnection` 上唯一可跨线程调用的方法是什么？`close()` 与 `shutdown()` 三点差别？
> 9. `receiveRequestEntity()` 到底读没读数据？三种内容传输机制的最大实体长度各是多少？identity coding 为什么只能服务端用？
> 10. `IOException` 与 `HttpException` 哪个可恢复？`ProtocolException` 意味着什么？
> 11. 服务端 `HttpService#handleRequest()` 与客户端 `preProcess → execute → postProcess` 的调用形态差别？
> 12. `ConnectionReuseStrategy` 的三条判据是什么？判定「可复用」之外，物理上还必须做什么？
> 13. `BasicConnPool` 默认总上限 / 每路由上限是多少？为什么是 2？池会主动驱逐过期连接吗？怎么手工清理？
> 14. `IOEventDispatch` 的 5 个通用事件；`NHttpServerEventHandler` 与 `NHttpClientEventHandler` 的各 7 个 HTTP 事件。
> 15. 为什么事件方法不能阻塞 dispatch 线程？哪类 I/O 操作是例外？`IOControl` 为什么可以跨线程？
> 16. `IOSession` 状态为什么不能用 `ThreadLocal`？事件掩码 `OP_READ` / `OP_WRITE` 的开关分别解决什么？`hasBufferedInput()` 忘了查会怎样？
> 17. `IOReactorExceptionHandler` 的返回值语义；官方对「吞异常」的警告；audit log 里哪条才是根因？
> 18. `IOReactorConfig` 最常用的四个参数；`setInterestOpQueued(true)` 到底是性能选项还是兼容性 workaround？
> 19. 非阻塞内容传输中，`ContentDecoder#isCompleted()` 与 `ContentEncoder#complete()` 分别是谁的责任？忘了 `complete()` 会怎样？
> 20. 四个异步回调接口（request/response × consumer/producer）分别属于哪一端？`resetRequest()` 的用途？
> 21. 非阻塞池与阻塞池最重要的区别是什么？为什么「归还连接」在非阻塞下很难？官方建议用什么类解决？
> 22. 流水线模式下对 `Expect: 100-continue` 有什么硬性要求？官方对兼容性的警告是什么？
> 23. 自定义 I/O dispatcher 处理 SSL 时必须做的三件事；`SSLSetupHandler` 两个回调各该做什么（含方法名拼写）？
> 24. 嵌入式服务器阻塞版与非阻塞版的代码差别在哪里？这体现了什么设计目标？
> 25. `ParserCursor` 的可变游标如何支持一次取多个 header element？`LineFormatter` 是否写出 CR-LF？
> 26. 阻塞与非阻塞 `SessionInputBufferImpl` 在构造、绑定、读数据、读行四点上的差别？
> 27. `DefaultBHttpServerConnectionFactory` 与 `DefaultNHttpServerConnectionFactory` 的参数顺序差异？
> 28. 惰性解析头部（4.1.4）如何兑现「near zero intermediate garbage」？`FormattedHeader` 为什么要先 `instanceof`？

> [!tip] 考前最后 5 分钟
> 只记这三条主线：
> **① 对象模型与责任链（第 1 章）是两套 I/O 模型的公共底座；
> ② 阻塞 = 一连接一线程 + 两阶段收发 + `HttpService`/`HttpRequestExecutor`；NIO = `IOReactor` + `IOSession` + 7 事件回调 + consumer/producer；
> ③ 差异被隔离在 `SessionInputBuffer`/`SessionOutputBuffer` 与内容 codec 两层，所以上层 API 一致。**

---

## 相关笔记

- **HttpCore**
- [[HttpClient]]
- **HTTP协议**
- [[NIO]]
- **阻塞IO**
- **IOReactor**
- **IOSession**
- **Reactor模式**
- **报文模型**
- **报文解析**
- **HttpEntity**
- **ContentEncoder**
- **拦截器链**
- **HttpProcessor**
- **HttpContext**
- **HttpService**
- **持久连接**
- **连接池**
- **流水线**
- **零拷贝**
- **TLS**
- **SSLIOSession**




