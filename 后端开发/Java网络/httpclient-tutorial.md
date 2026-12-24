---
title: "Apache HttpClient Tutorial（HttpClient 官方教程）"
source: 'httpclient-tutorial.pdf'
author: "Oleg Kalnichevski, Jonathan Moore, Jilles van Gurp"
tags:
  - 后端开发
  - Java网络
  - HttpClient
  - HTTP
  - 复习笔记
date: 2026-09-24
type: review-note
pages: 49
status: 精读完成
rating: 核心必复习
source_chars: 118573
---

# Apache HttpClient Tutorial（HttpClient 官方教程）

> [!abstract] 全文主线（一句话 + 七章脉络）
> **一句话定位**：HttpClient 是「**客户端 HTTP 传输库**」，只负责**收发 HTTP 报文**，不解析内容、不跑 JS、不猜 MIME、不重写 URI——它不是浏览器。
>
> 七章主线，按「**一次请求是怎么走完的**」串起来：
> 1. **Fundamentals（基础，p1）**：请求对象 → 执行 → 响应对象 → 实体（Entity）→ 资源释放。`CloseableHttpClient` + `HttpGet/HttpPost…` + `CloseableHttpResponse` 三件套。
> 2. **Connection management（连接管理，p15）**：连接为什么能复用（持久连接）、路由怎么算（`HttpRoute`）、池化管理器（`PoolingHttpClientConnectionManager`）、多线程、驱逐策略、`ConnectionKeepAliveStrategy`、socket 工厂与 **TLS**、代理。
> 3. **HTTP state management（状态管理，p24）**：Cookie 三要素 → `CookieSpec` 规格 → `CookiePolicy` 策略选型 → 自定义策略 → 持久化 → 与 `HttpContext` 的关系。
> 4. **HTTP authentication（认证，p28）**：`CredentialsProvider` + `AuthScope` 的「作用域匹配」模型，缓存、抢占式认证，以及 NTLM / SPNEGO-Kerberos 两个重量级方案。
> 5. **Fluent API（流畅 API，p36）**：`Request.Get()…execute()` 门面，牺牲灵活性换可读性。
> 6. **HTTP Caching（缓存，p38）**：`CachingHttpClientBuilder` + RFC-2616 合规边界 + 存储后端。
> 7. **Advanced topics（高级主题，p41）**：自定义连接、**有状态连接**（`UserTokenHandler`）、`FutureRequestExecutionService` 异步批量执行。
>
> **贯穿全文的三条暗线**：① **一切可替换**（几乎所有行为都是 strategy 接口，用 `HttpClients.custom()` 装配）；② **连接/资源必须显式释放**（`EntityUtils.consume()` / `response.close()` / `httpclient.close()`）；③ **线程安全边界**（`HttpClient` 实现线程安全，`HttpContext` 不安全）。

> [!tip] 复习建议
> 这篇教程是 **HttpClient 4.x** 的经典（blocking I/O，基于 HttpCore）。复习时建议按「**写一段能跑的最小代码 → 再问自己每一步背后发生了什么**」的方式推进：
> - 第一遍：只记 `HttpClients.createDefault()` / `HttpClients.custom()` 两条构建链和 `try/finally` 释放范式；
> - 第二遍：把 `RequestConfig` 的每个参数、连接池的两个上限（`maxTotal` / `defaultMaxPerRoute`）背下来；
> - 第三遍：把「策略接口」清单（`ConnectionKeepAliveStrategy` / `RedirectStrategy` / `HttpRequestRetryHandler` / `CookieSpec` / `CredentialsProvider` / `HttpResponseInterceptor`）逐个能默写出配置代码。
> 相关主题见 [[HttpClient]]、**连接池**、**Keep-Alive**、**Cookie策略**、**重定向**、**TLS**、**响应处理**。

---

## 目录概览（TOC 对照）

| 章节 | 标题 | 起页 | 笔记落点 |
|---|---|---|---|
| Preface | 前言 / scope / NOT | iv | 范围与边界 |
| 1 | Fundamentals | p1 | 请求执行、实体、上下文、拦截器、异常、中止、**重定向** |
| 2 | Connection management | p15 | 路由、管理器、池化、驱逐、**Keep-Alive**、socket 工厂、**TLS**、代理 |
| 3 | HTTP state management | p24 | Cookie、**Cookie策略**、持久化、上下文 |
| 4 | HTTP authentication | p28 | 凭据、认证方案、NTLM、SPNEGO/Kerberos |
| 5 | Fluent API | p36 | 门面 API、**响应处理** |
| 6 | HTTP Caching | p38 | 缓存概念、RFC-2616、配置、存储后端 |
| 7 | Advanced topics | p41 | 自定义连接、**有状态连接**、FutureRequestExecutionService |

> [!info] 建议复习原书图表：目录页（p ii–iii）
> 该页即全书的章节骨架。核心结论：**7 章里第 1、2 章占了近一半篇幅（p1–p22）**，是复习投入产出比最高的部分；认证（第 4 章）和缓存（第 6 章）属于「用时再查」型章节，但需要知道它们存在。

---

## Preface（前言）（p iv）

### 1. HttpClient scope（HttpClient 的范围）（p iv）

官方给的三条定位：

| 定位 | 含义 | 复习要点 |
|---|---|---|
| Client-side HTTP transport library based on **HttpCore** | 建立在 HttpCore（底层传输）之上 | HttpClient 管「协议语义」，HttpCore 管「字节流/连接」 |
| Based on **classic (blocking) I/O** | 经典阻塞 I/O 模型 | 一个请求占一个线程直到响应返回；异步场景另有 HttpAsyncClient（本教程未覆盖） |
| **Content agnostic** | 对内容无感知 | 不关心 body 是 JSON 还是图片，只当字节搬运 |

> [!note] 为什么需要 HttpClient，而不用 `java.net`
> 原文明确指出：`java.net` 提供了**通过 HTTP 访问资源的基本功能**，但**没有提供许多应用所需的完整灵活性与功能**。HttpClient 的目标是填补这个空白——**高效、与时俱进、功能丰富**，实现最新 HTTP 标准与建议的**客户端一侧**。
>
> 目标使用者：构建 **HTTP 感知型客户端应用**的人——浏览器、Web service 客户端、或**借 HTTP 做分布式通信**的系统。

### 2. What HttpClient is NOT（HttpClient 不是什么）（p iv）

> [!warning] 最经典的面试/踩坑点：HttpClient 不是浏览器
> HttpClient **不会**做以下任何一件事（原文逐条列举）：
> - **不处理（process）内容** —— 拿到 body 原样给你，不解析；
> - **不执行 HTML 页面中嵌入的 javascript**；
> - **不猜测 content type**（除非显式设置）；
> - **不重新格式化 request / 不重写 location URI**；
> - **不做任何与 HTTP 传输无关的功能**。
>
> 推论：爬虫场景下「页面里的 JS 渲染结果」HttpClient 一律看不到；`Location` 头要不要跟随由 `RedirectStrategy` 决定，而不是自动改 URI。见 **重定向**。

---

## 1. Fundamentals（基础）（p1）

> [!abstract] 第 1 章主线
> 一次 HTTP 方法执行的本质：**用户提供 request 对象 → HttpClient 传输到目标服务器 → 返回 response 对象，或抛异常**。
> 全过程可能包含**一次或多次** request/response 交换（重定向、认证挑战都会产生额外交换），但这些由 HttpClient 内部处理。
>
> API 主入口就是 `HttpClient` 接口——它定义的契约就是上面这句话。

### 1.1 Request execution（请求执行）（p1）

最简形式（**必须背下来的骨架**）：

```java
// 1) 创建客户端：createDefault() 给一个「默认配置」的 CloseableHttpClient
CloseableHttpClient httpclient = HttpClients.createDefault();
// 2) 构造请求对象（这里是 GET）
HttpGet httpget = new HttpGet("http://localhost/");
// 3) 执行，得到响应
CloseableHttpResponse response = httpclient.execute(httpget);
try {
    <...>                 // 4) 使用响应 / 消费实体
} finally {
    response.close();     // 5) 【必须】关闭响应，释放底层连接
}
```

> [!note] 核心考点：`HttpClient` 接口的契约
> - 输入：`HttpRequest`；输出：`HttpResponse`；失败：抛异常。
> - 「**一次执行**」≠「**一次报文交换**」：执行内部可能有多轮交换（重定向链、401 认证重试）。
> - 主入口即 `HttpClient` 接口本身，它对**连接管理、状态管理、认证、重定向**都不做强制规定，全部下放给具体实现（见 1.2）。

#### 1.1.1 HTTP request（HTTP 请求）（p1）

**请求行三要素**：method name（方法名）+ request URI + HTTP protocol version（协议版本）。

**HttpClient 开箱支持的 HTTP/1.1 全部 7 个方法**（`HttpGet` 等类一一对应）：

| 方法 | 类 | 是否可带实体 | 备注 |
|---|---|---|---|
| GET | `HttpGet` | 否（语义上） | 最常用 |
| HEAD | `HttpHead` | 否 | 响应**无 body**（见 1.1.4） |
| POST | `HttpPost` | **是** | entity enclosing |
| PUT | `HttpPut` | **是** | entity enclosing |
| DELETE | `HttpDelete` | 否 | 幂等方法（见 1.5.2） |
| TRACE | `HttpTrace` | 否 | |
| OPTIONS | `HttpOptions` | 否 | |

> [!tip] 记忆锚点
> 原文强调：**HTTP 规范只定义了两个 entity enclosing 的请求方法：POST 和 PUT**。出现「要给请求塞 body」的需求时，只有这两个可选。

**Request-URI 的组成**：`protocol scheme` + `host name` + `optional port` + `resource path` + `optional query` + `optional fragment`。

直接拼字符串的写法（**不推荐，需自行处理转义**）：

```java
HttpGet httpget = new HttpGet(
     "http://www.google.com/search?hl=en&q=httpclient&btnG=Google+Search&aq=f&oq=");
```

推荐的写法 —— 用 `URIBuilder` 工具类**简化创建与修改**请求 URI：

```java
URI uri = new URIBuilder()
        .setScheme("http")                 // 协议
        .setHost("www.google.com")         // 主机名
        .setPath("/search")                // 路径
        .setParameter("q", "httpclient")   // 查询参数（自动做 URL 编码）
        .setParameter("btnG", "Google Search")
        .setParameter("aq", "f")
        .setParameter("oq", "")
        .build();
HttpGet httpget = new HttpGet(uri);
```

```java
System.out.println(httpget.getURI());
```

`stdout >`

```
http://www.google.com/search?q=httpclient&btnG=Google+Search&aq=f&oq=
```

> [!warning] 注意输出与输入的差异（不是笔误，是规范化结果）
> 源码里 `setParameter("btnG", "Google Search")` 中间是空格，输出是 `btnG=Google+Search`（`URIBuilder` 把空格编码成 `+`）。
> 另外，输入字符串版本里还有 `hl=en`，而 `URIBuilder` 版本**没有设置 `hl`**，因此输出中也不含 `hl=en`。两处差异都是**示例本身不同**造成的，不代表行为不一致。

#### 1.1.2 HTTP response（HTTP 响应）（p2）

响应首行 = **协议版本 + 数字状态码 + 关联的文本短语**。

```java
// 手动构造一个响应对象（不经过网络，用于演示 API）
HttpResponse response = new BasicHttpResponse(HttpVersion.HTTP_1_1,
                                              HttpStatus.SC_OK, "OK");
System.out.println(response.getProtocolVersion());          // HTTP/1.1
System.out.println(response.getStatusLine().getStatusCode()); // 200
System.out.println(response.getStatusLine().getReasonPhrase()); // OK
System.out.println(response.getStatusLine().toString());      // HTTP/1.1 200 OK
```

`stdout >`

```
HTTP/1.1
200
OK
HTTP/1.1 200 OK
```

| API | 返回 | 说明 |
|---|---|---|
| `response.getProtocolVersion()` | `ProtocolVersion` | 协议版本 |
| `response.getStatusLine()` | `StatusLine` | 整个状态行的封装 |
| `getStatusLine().getStatusCode()` | `int` | 数字状态码 |
| `getStatusLine().getReasonPhrase()` | `String` | 文本短语 |
| `getStatusLine().toString()` | `String` | `HTTP/1.1 200 OK` 形式 |

> [!note] 状态码常量从哪来
> 用 `HttpStatus.SC_OK` 等常量，别硬编码 `200`。`HttpStatus` 里是 `SC_xxx` 命名的一套常量。

#### 1.1.3 Working with message headers（处理报文头）（p2）

HTTP 报文可含若干 header，描述 content length、content type 等属性。HttpClient 提供**取、加、删、枚举**四类方法。

```java
HttpResponse response = new BasicHttpResponse(HttpVersion.HTTP_1_1,
        HttpStatus.SC_OK, "OK");
// 加两个同名 header（Set-Cookie 天然可以出现多次）
response.addHeader("Set-Cookie",
        "c1=a; path=/; domain=localhost");
response.addHeader("Set-Cookie",
        "c2=b; path=\"/\", c3=c; domain=\"localhost\"");

Header h1 = response.getFirstHeader("Set-Cookie");   // 取第一个
System.out.println(h1);
Header h2 = response.getLastHeader("Set-Cookie");    // 取最后一个
System.out.println(h2);
Header[] hs = response.getHeaders("Set-Cookie");     // 取全部（数组）
System.out.println(hs.length);
```

`stdout >`

```
Set-Cookie: c1=a; path=/; domain=localhost
Set-Cookie: c2=b; path="/", c3=c; domain="localhost"
2
```

**获取某类型全部 header 的高效方式：`HeaderIterator`**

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

**把 header 解析成独立的「头元素」（header element）：`HeaderElementIterator`**

```java
// 用 BasicHeaderElementIterator 包一层 headerIterator
HeaderElementIterator it = new BasicHeaderElementIterator(
    response.headerIterator("Set-Cookie"));
while (it.hasNext()) {
    HeaderElement elem = it.nextElement();
    System.out.println(elem.getName() + " = " + elem.getValue()); // 元素名 = 值
    NameValuePair[] params = elem.getParameters();                // 元素携带的参数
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

> [!note] 三层解析模型（务必分清）
> | 层级 | 类型 | 例子 |
> |---|---|---|
> | Header（报文头） | `Header` | `Set-Cookie: c2=b; path="/", c3=c; domain="localhost"` |
> | HeaderElement（头元素） | `HeaderElement` | `c2=b; path="/"` 与 `c3=c; domain="localhost"`（逗号分隔出两个元素） |
> | Parameter（参数） | `NameValuePair` | `path=/`、`domain=localhost` |
>
> **关键结论**：一个 Header 可以被逗号分隔成**多个** HeaderElement（示例里第 2 个 `Set-Cookie` 就含 `c2` 和 `c3` 两个元素），每个元素再各自带若干参数。这是解析 `Set-Cookie`、`Cache-Control` 这类头时必须用 `HeaderElementIterator` 的原因。

#### 1.1.4 HTTP entity（HTTP 实体）（p3）

**实体是可选的**。带实体的请求叫 **entity enclosing requests**。

- 规范定义的 entity enclosing 方法：**POST、PUT**。
- 响应**通常**带实体，但有例外：**HEAD 方法的响应**、**204 No Content**、**304 Not Modified**、**205 Reset Content**。

> [!warning] 易错点：`HEAD` / `204` / `304` / `205` 的响应**没有实体**
> 代码里 `response.getEntity()` 在这些场景会返回 `null`（或长度为 0 的实体），直接 `EntityUtils.toString(entity)` 会 NPE。所有消费实体的代码都要先判空——原文示例里每一处都写了 `if (entity != null)`。

**HttpClient 按「内容来源」把实体分成三类**（这是连接管理的关键分野）：

| 类别 | 内容来源 | 是否 repeatable | 典型用途 |
|---|---|---|---|
| **streamed**（流式） | 从**流**接收，或**动态生成**；**特别包括从 HTTP 响应里收到的实体** | **一般不可重复** | 响应体 |
| **self-contained**（自包含） | 在**内存**中，或通过**独立于连接/其他实体**的方式获得 | **一般可重复** | **主要用于 entity enclosing 的请求** |
| **wrapping**（包装） | 内容从**另一个实体**获得 | 取决于被包装者 | 装饰（如 `BufferedHttpEntity`） |

> [!note] 为什么这个区分重要（原文原话的逻辑）
> - **对响应实体**：区分 streamed / self-contained 直接关系**连接管理**——从响应里往外流式读内容时，连接能不能安全归还池子取决于实体内容有没有被读完。
> - **对请求实体**（应用自己创建、只交给 HttpClient 发送的那种）：streamed 与 self-contained 的差别**无关紧要**。此时建议的简化规则是：**不可重复的当 streamed 看，可重复的当 self-contained 看**。

##### 1.1.4.1 Repeatable entities（可重复实体）（p4）

- 实体可以 **repeatable**，即内容能被读取**多次**。
- **只有 self-contained 实体才可能 repeatable**（原文举例：`ByteArrayEntity`、`StringEntity`）。

> [!warning] 反直觉：可重复性 ↔ 类别是单向蕴含
> self-contained ⇐ repeatable（repeatable **一定是** self-contained）；但 self-contained **不一定** repeatable。判断标准是「内容是否在内存/可独立再获取」。

##### 1.1.4.2 Using HTTP entities（使用 HTTP 实体）（p4）

实体既能表示**二进制**也能表示**字符**内容，因此带**字符编码**支持（为支持后者，即字符内容）。

**实体何时被创建**：① 执行一个带内容的请求时；② 请求成功、用响应体把结果发回客户端时。

**读内容的两种方式**：

| 方式 | 方法 | 返回/行为 |
|---|---|---|
| 拿输入流 | `HttpEntity#getContent()` | 返回 `java.io.InputStream` |
| 写到输出流 | `HttpEntity#writeTo(OutputStream)` | **全部内容写完**后才返回 |

**读元数据（针对收到的 incoming 报文）**：

| 方法 | 读什么 | 缺失时的返回值 |
|---|---|---|
| `HttpEntity#getContentType()` | `Content-Type` | **`NULL`** |
| `HttpEntity#getContentLength()` | `Content-Length` | **`-1`** |
| `HttpEntity#getContentEncoding()` | `Content-Type` 中为 text mime-type（如 `text/plain`、`text/html`）携带的**字符编码** | — |

> [!note] `getContentType()` vs `getContentEncoding()` 的分工
> `Content-Type` 头里可能带 charset（如 `text/plain; charset=utf-8`）。`getContentType()` 给的是**整个 Content-Type**（有则返回 `Header` 对象），`getContentEncoding()` 专门用来读其中的**字符编码信息**。

**为 outgoing 报文创建实体时，这些元数据必须由实体的创建者提供。**

```java
// 用 StringEntity 造实体，显式给 ContentType（含 charset）
StringEntity myEntity = new StringEntity("important message",
   ContentType.create("text/plain", "UTF-8"));
System.out.println(myEntity.getContentType());           // Content-Type: text/plain; charset=utf-8
System.out.println(myEntity.getContentLength());         // 17
System.out.println(EntityUtils.toString(myEntity));      // important message
System.out.println(EntityUtils.toByteArray(myEntity).length); // 17
```

`stdout >`

```
Content-Type: text/plain; charset=utf-8
17
important message
17
```

> [!question] 自测：`"important message"` 长度为什么是 17？
> `important`(9) + 空格(1) + `message`(7) = **17**。UTF-8 下 ASCII 字符各 1 字节，所以字节长度也是 17。

#### 1.1.5 Ensuring release of low level resources（确保释放底层资源）（p5）

> [!warning] 全文第一号红线：资源必须释放
> 为保证系统资源被正确释放，**必须关闭**二者之一：① **与实体关联的内容流**；② **响应本身**。

```java
CloseableHttpClient httpclient = HttpClients.createDefault();
HttpGet httpget = new HttpGet("http://localhost/");
CloseableHttpResponse response = httpclient.execute(httpget);
try {
    HttpEntity entity = response.getEntity();
    if (entity != null) {
        InputStream instream = entity.getContent();
        try {
            // do something useful    ← 真正读内容
        } finally {
            instream.close();          // 关闭内容流
        }
    }
} finally {
    response.close();                  // 关闭响应
}
```

**关闭「内容流」与关闭「响应」的区别（高频考点）**：

| 动作 | 行为 | 连接命运 |
|---|---|---|
| 关闭**内容流**（`instream.close()`） | 会**通过消费完实体内容**来尝试**保持底层连接存活** | **连接可复用**（归还池中） |
| 关闭**响应**（`response.close()`） | **立即关闭并丢弃**连接 | **连接不可复用** |

> [!note] `HttpEntity#writeTo(OutputStream)` 同样要负责释放
> 一旦实体被完整写出，该方法也**必须**确保系统资源被正确释放。若它内部是通过 `HttpEntity#getContent()` 拿到 `java.io.InputStream` 的，那么也**应当在 `finally` 中关闭该流**。

**流式实体与 `EntityUtils#consume(HttpEntity)`**：

- 处理流式实体时，可用 `EntityUtils#consume(HttpEntity)` **确保实体内容被完整消费、底层流被关闭**。

**但也有例外——只想要前几个字节时**：

> [!warning] 只消费一小部分时，直接关响应（代价是连接不可复用）
> 有时只需要取回响应内容的**很小一部分**，而「把剩余内容消费完以便复用连接」的**性能代价太高**。此时可以通过**关闭响应**来终止内容流。

```java
CloseableHttpClient httpclient = HttpClients.createDefault();
HttpGet httpget = new HttpGet("http://localhost/");
CloseableHttpResponse response = httpclient.execute(httpget);
try {
    HttpEntity entity = response.getEntity();
    if (entity != null) {
        InputStream instream = entity.getContent();
        int byteOne = instream.read();   // 只读 1 字节
        int byteTwo = instream.read();   // 再读 1 字节
        // Do not need the rest         ← 剩下的不要了
    }
} finally {
    response.close();                    // 直接关响应，不走「消费完」路径
}
```

**结论**：连接**不会被复用**，但它所持有的**所有底层资源都会被正确释放**（`all level resources held by it will be correctly deallocated`）。

> [!tip] 决策规则（把上面两条合成一句）
> - **要复用连接**（高并发、同主机多次请求）→ 把实体**读完**或用 `EntityUtils.consume(entity)`；
> - **只要开头几个字节 / 内容超大** → 直接 `response.close()`，接受连接被丢弃。
> 这两条是互斥的，选错要么泄漏要么白白浪费带宽。

#### 1.1.6 Consuming entity content（消费实体内容）（p6）

推荐方式：`HttpEntity#getContent()` 或 `HttpEntity#writeTo(OutputStream)`。

辅助类 `EntityUtils` 提供若干静态方法，可以更方便地**把整个内容读成 String / byte[]**。

> [!warning] `EntityUtils` 的使用禁忌（原文明确 discourage）
> **强烈不建议**使用 `EntityUtils`，**除非**响应实体来自**可信的 HTTP 服务器**且**已知长度有限**。
> 原因：它把整个 body 一次性读进内存，不可信/超大响应会直接打爆堆。

**正确的折中写法——先判长度再决定**：

```java
CloseableHttpClient httpclient = HttpClients.createDefault();
HttpGet httpget = new HttpGet("http://localhost/");
CloseableHttpResponse response = httpclient.execute(httpget);
try {
    HttpEntity entity = response.getEntity();
    if (entity != null) {
        long len = entity.getContentLength();
        if (len != -1 && len < 2048) {              // 长度已知 且 小于 2048
            System.out.println(EntityUtils.toString(entity));  // 才敢整体读
        } else {
            // Stream content out                   // 否则流式处理
        }
    }
} finally {
    response.close();
}
```

> [!note] 阈值 `2048` 与 `-1` 的含义
> - `len != -1`：长度**已知**（未知时 `getContentLength()` 返回 `-1`，见 1.1.4.2）；
> - `len < 2048`：示例给出的安全阈值（**这是示例值，不是 HttpClient 的默认值**，生产中按自己内存预算调）。

**需要多次读实体内容 → 必须缓冲**：

- 内容必须以某种方式被缓冲（**内存或磁盘**）。
- 最简单办法：用 `BufferedHttpEntity` **包装**原实体，它会把原实体内容读进**内存缓冲区**。除此之外，包装实体的行为与原实体一致。

```java
CloseableHttpResponse response = <...>
HttpEntity entity = response.getEntity();
if (entity != null) {
    entity = new BufferedHttpEntity(entity);   // 包装 → 变成可重复读
}
```

> [!tip] `BufferedHttpEntity` 是「wrapping 类实体」的标准例子
> 它把不可重复的 streamed 响应实体变成可重复读的实体，代价是**全量进内存**。对应 1.1.4 的 wrapping 分类。

#### 1.1.7 Producing entity content（生产实体内容）（p6）

HttpClient 提供若干类，用于**高效地通过 HTTP 连接流式输出内容**；这些类的实例可关联到 **POST / PUT** 这类 entity enclosing 请求上。

| 数据容器 | 实体类 | 是否 repeatable |
|---|---|---|
| String | `StringEntity` | **是**（self-contained） |
| byte array | `ByteArrayEntity` | **是**（self-contained） |
| InputStream | `InputStreamEntity` | **否**（流只能读一次） |
| File | `FileEntity` | 是（可重新打开文件） |

> [!warning] 本教程**未覆盖**的实体类型（如实标注，勿认为教程里有）
> 官方这篇 4.x 教程在「生产实体内容」一节**只给出上面 4 个类**（`StringEntity` / `ByteArrayEntity` / `InputStreamEntity` / `FileEntity`）**加** `UrlEncodedFormEntity`。
> 以下常见类型在**本教程语料中完全没有出现**，复习时不要记混来源：
> - **`MultipartEntityBuilder`**（multipart/form-data 文件上传构造器）；
> - `SerializableEntity`、`EntityTemplate` 等。
> 同理，教程中**不存在**的 API（经全文检索确认）：`ServiceUnavailableRetryStrategy`、`TrustStrategy`、`SSLContextBuilder`（教程只出现 `SSLContexts` 与 `SSLConnectionSocketFactory`）、`CachingHttpClientBuilder`（教程用 `CachingHttpClients`）、以及 `RequestConfig` 的 `redirectsEnabled` / `circularRedirectsAllowed` / `maxRedirects` / `connectionRequestTimeout` 等参数名。
> ⇒ **这些属于 HttpClient 真实存在但本教程未讲的 API**，需要查 Javadoc 或另外的资料补充，**不要当作本教程的考点**。

```java
File file = new File("somefile.txt");
// 第二个参数是 ContentType，显式指定 MIME + charset
FileEntity entity = new FileEntity(file,
    ContentType.create("text/plain", "UTF-8"));
HttpPost httppost = new HttpPost("http://localhost/action.do");
httppost.setEntity(entity);      // 把实体挂到 POST 上
```

> [!warning] `InputStreamEntity` 不可重复 + 官方建议
> 原文明确：`InputStreamEntity` **不是 repeatable**，因为它只能从底层数据流读一次。
> **一般建议**：不要直接用通用的 `InputStreamEntity`，而是**实现一个自定义的、self-contained 的 `HttpEntity` 类**；`FileEntity` 可以作为一个**很好的起点**（因为它可按需重新打开数据源）。

#### 1.1.7.1 HTML forms（HTML 表单）（p7）

模拟提交 HTML 表单（登录、提交输入数据）→ 用 `UrlEncodedFormEntity`。

```java
// 1) 用 NameValuePair 列表收集表单字段
List<NameValuePair> formparams = new ArrayList<NameValuePair>();
formparams.add(new BasicNameValuePair("param1", "value1"));
formparams.add(new BasicNameValuePair("param2", "value2"));
// 2) 用 URL 编码构造实体（第二个参数是字符集）
UrlEncodedFormEntity entity = new UrlEncodedFormEntity(formparams, Consts.UTF_8);
// 3) 挂到 POST 上
HttpPost httppost = new HttpPost("http://localhost/handler.do");
httppost.setEntity(entity);
```

`UrlEncodedFormEntity` 会使用所谓的 **URL encoding** 对参数编码，产出的内容形如：

```
param1=value1&param2=value2
```

> [!note] 编码细节
> 使用 `Consts.UTF_8` 常量（而不是手写 `"UTF-8"` 字符串），避免 `UnsupportedEncodingException` 的字符串拼写错误。

#### 1.1.7.2 Content chunking（内容分块传输）（p7）

- **一般建议**：让 HttpClient **根据被传输报文的属性自行选择**最合适的 transfer encoding。
- 但可以通过 `HttpEntity#setChunked(true)` **告知** HttpClient **偏好 chunk 编码**。

> [!warning] `setChunked(true)` 只是「提示（hint）」
> 原文明确：HttpClient **只会把这个标志当作 hint**；当使用的 HTTP 协议版本**不支持 chunk coding**（例如 **HTTP/1.0**）时，**这个值会被忽略**。所以不要指望靠它强制分块。

```java
StringEntity entity = new StringEntity("important message",
        ContentType.create("plain/text", Consts.UTF_8));   // 注意：原文此处写的是 "plain/text"
entity.setChunked(true);                                    // 偏好分块传输
HttpPost httppost = new HttpPost("http://localhost/acrtion.do");
httppost.setEntity(entity);
```

> [!warning] 原文两处疑似笔误（照原文保留，不替它圆过去）
> 1. `ContentType.create("plain/text", Consts.UTF_8)` —— 标准写法应是 **`text/plain`**，此处 `plain/text` 顺序颠倒（1.1.4.2 的示例用的是 `text/plain`，两处不一致）。
> 2. URL 写作 `http://localhost/acrtion.do` —— 疑似 **`action.do`** 的拼写错误（1.1.7 的示例用的是 `action.do`）。
> 记录在此：原文示例代码存在笔误，**不要照抄进生产**。

#### 1.1.8 Response handlers（响应处理器）（p7）

> [!note] 核心考点：`ResponseHandler` 是最省心的响应处理方式
> `ResponseHandler` 接口含 `handleResponse(HttpResponse response)` 方法。
> **它把用户从连接管理中完全解放出来**：使用 `ResponseHandler` 时，**无论请求执行成功还是抛异常**，HttpClient 都会**自动确保把连接释放回连接管理器**。

```java
CloseableHttpClient httpclient = HttpClients.createDefault();
HttpGet httpget = new HttpGet("http://localhost/json");
// 匿名内部类实现 ResponseHandler<MyJsonObject>
ResponseHandler<MyJsonObject> rh = new ResponseHandler<MyJsonObject>() {
    @Override
    public JsonObject handleResponse(
            final HttpResponse response) throws IOException {
        StatusLine statusLine = response.getStatusLine();      // 取状态行
        HttpEntity entity = response.getEntity();              // 取实体
        if (statusLine.getStatusCode() >= 300) {               // 非 2xx 视为失败
            throw new HttpResponseException(
                    statusLine.getStatusCode(),
                    statusLine.getReasonPhrase());
        }
        if (entity == null) {                                  // 没内容也视为协议异常
            throw new ClientProtocolException("Response contains no content");
        }
        Gson gson = new GsonBuilder().create();                // 用 Gson 反序列化
        ContentType contentType = ContentType.getOrDefault(entity); // 无 Content-Type 时用默认
        Charset charset = contentType.getCharset();            // 从 Content-Type 拿字符集
        Reader reader = new InputStreamReader(entity.getContent(), charset);
        return gson.fromJson(reader, MyJsonObject.class);
    }
};
MyJsonObject myjson = client.execute(httpget, rh);   // 注意：原文此处写的是 client，而非 httpclient
```

> [!warning] 示例内部不一致（原文笔误，显式标注）
> 上面这段代码中，客户端变量先声明为 `httpclient`，最后一行调用却写作 `client.execute(httpget, rh)`，**变量名不一致**（应为 `httpclient.execute(httpget, rh)`）。这是官方教程示例的疏漏，**不要照抄**。
> 另：方法签名声明返回 `JsonObject`，而泛型参数是 `MyJsonObject`、`return` 的也是 `MyJsonObject` —— 返回类型同样不一致（应为 `public MyJsonObject handleResponse(...)`）。

> [!tip] 这段代码里值得复用的 5 个模式
> 1. **`statusCode >= 300` 就抛 `HttpResponseException`**（带 code + reason）——把 HTTP 错误转成异常；
> 2. **`entity == null` 抛 `ClientProtocolException`**；
> 3. **`ContentType.getOrDefault(entity)`** —— 服务器没给 `Content-Type` 时的兜底；
> 4. **`contentType.getCharset()`** —— 从 Content-Type 解析 charset，避免乱码；
> 5. **直接把 `entity.getContent()` 交给解析器流式读** —— 不整体读进内存。
> 相关：**响应处理**。

### 1.2 HttpClient interface（HttpClient 接口）（p8）

> [!abstract] 本节主线：接口极简 + 一切可替换
> `HttpClient` 接口代表 HTTP 请求执行**最本质的契约**。它**不对请求执行过程施加任何限制或具体细节**，把**连接管理、状态管理、认证、重定向处理**的**具体细节全部留给各个实现**。
>
> 这样做的目的：**更容易用额外功能（如响应内容缓存）装饰这个接口**。

**内部实现范式 = 门面 + 一堆策略接口**：

- HttpClient 实现通常充当**一系列专用 handler / strategy 接口实现**的**门面（facade）**；
- 每个策略负责 HTTP 协议的**某一个方面**：重定向处理、认证处理、**决定连接是否持久以及 keep alive 时长**等；
- 好处：**用户可以选择性地把默认实现替换为自定义的、面向应用的实现**。

**替换策略的标准写法（以 `ConnectionKeepAliveStrategy` 为例）**：

```java
// 继承默认策略，只改「服务器没给 keep-alive 值」时的兜底时长
ConnectionKeepAliveStrategy keepAliveStrat = new DefaultConnectionKeepAliveStrategy() {
    @Override
    public long getKeepAliveDuration(
            HttpResponse response,
            HttpContext context) {
        long keepAlive = super.getKeepAliveDuration(response, context); // 先问父类
        if (keepAlive == -1) {
            // Keep connections alive 5 seconds if a keep-alive value
            // has not be explicitly set by the server
            keepAlive = 5000;    // 服务器未显式指定时，保持 5 秒
        }
        return keepAlive;
    }
};
// 通过 HttpClients.custom() 构建链装配进客户端
CloseableHttpClient httpclient = HttpClients.custom()
        .setKeepAliveStrategy(keepAliveStrat)
        .build();
```

> [!note] 关键结论：`HttpClients.custom()` 是「换掉默认行为」的唯一入口
> 凡是教程里出现「自定义 XX」，最终都落到 `HttpClients.custom().setXXX(...).build()`。这是必须形成肌肉记忆的构建链。
> 本例还给出一个可复用套路：**继承 `DefaultXxx` + 先调 `super` + 只在边界条件上覆写**，比从零实现接口安全得多。
> 相关：**Keep-Alive**。

#### 1.2.1 HttpClient thread safety（HttpClient 线程安全性）（p8）

- **`HttpClient` 的实现应当是线程安全的**。
- **建议**：**同一个实例**被复用于**多次**请求执行。

> [!warning] 别每次请求都 new 一个 HttpClient
> 反模式：`for (...) { CloseableHttpClient c = HttpClients.createDefault(); ... }`。
> 每次 new 都会新建连接池，连接复用完全失效，且容易耗尽 socket。正确做法是**全局单例**（配合连接池，见第 2 章）。

#### 1.2.2 HttpClient resource deallocation（HttpClient 资源释放）（p9）

当 `CloseableHttpClient` 实例**不再需要、即将离开作用域**时，**与之关联的连接管理器必须通过调用 `CloseableHttpClient#close()` 关闭**。

```java
CloseableHttpClient httpclient = HttpClients.createDefault();
try {
    <...>
} finally {
    httpclient.close();     // 关闭客户端 → 连带关闭其连接管理器
}
```

> [!warning] 三层关闭，别漏最后一层
> | 层级 | 关闭动作 | 漏掉的后果 |
> |---|---|---|
> | 内容流 | `instream.close()` / `EntityUtils.consume(entity)` | 连接无法复用 |
> | 响应 | `response.close()` | 连接泄漏（早期版本） |
> | **客户端** | **`httpclient.close()`** | **连接池与其中的 socket 不释放，JVM 退出前一直占用** |
>
> 相关：**连接池**。

### 1.3 HTTP execution context（HTTP 执行上下文）（p9）

> [!abstract] 为什么需要 HttpContext
> HTTP **最初被设计成无状态的、面向「请求-响应」的协议**。但真实应用常常需要在**若干 logically related 的请求-响应交换之间保持状态信息**。
> HttpClient 的解法：允许 HTTP 请求在一个**特定的执行上下文**（即 **HTTP context**）中执行。**多个逻辑相关的请求若复用同一个 context，就能参与同一个逻辑会话。**

**本质**：`HttpContext` 类似于 `java.util.Map<String, Object>`，就是**一组任意命名的值**的集合。应用可以在执行前**填充** context 属性，或在执行完成后**检查** context。

**HttpClient 在请求执行过程中会自动往 context 里放入以下属性（背下来）**：

| 属性 | 类型 | 含义 |
|---|---|---|
| `HttpConnection` | `HttpConnection` | 到目标服务器的**实际连接** |
| `HttpHost` | `HttpHost` | **连接目标** |
| `HttpRoute` | `HttpRoute` | **完整的连接路由** |
| `HttpRequest` | `HttpRequest` | **实际的 HTTP 请求**。context 中的最终 `HttpRequest` 对象**始终表示报文被发送到目标服务器时的确切状态**。默认 HTTP/1.0 与 HTTP/1.1 使用**相对请求 URI**；**但如果请求通过代理以非隧道（non-tunneling）模式发送，则 URI 将是绝对的** |
| `HttpResponse` | `HttpResponse` | **实际的 HTTP 响应** |
| `java.lang.Boolean` | `Boolean` | 标志位：指示**实际请求是否已完整传输**到连接目标 |
| `RequestConfig` | `RequestConfig` | **实际的请求配置** |
| `java.util.List<URI>` | `List<URI>` | 请求执行过程中**收到的所有重定向 location 的集合** |

> [!note] 两个容易忽略的细节
> 1. **相对 URI vs 绝对 URI**：默认（HTTP/1.0、HTTP/1.1）用相对 URI；**只有在「经代理 + 非隧道模式」时**才变绝对 URI。这是 HTTP 规范对 proxy 的要求，不是 HttpClient 自作主张。
> 2. **`List<URI>` 记录重定向轨迹**：想调试「到底跳了哪几个地址」，读这个属性即可（这是 **重定向** 章节的调试利器）。

**用 `HttpClientContext` 适配器简化操作**：

```java
HttpContext context = <...>
HttpClientContext clientContext = HttpClientContext.adapt(context);  // 适配
HttpHost target = clientContext.getTargetHost();        // 拿目标主机
HttpRequest request = clientContext.getRequest();       // 拿请求
HttpResponse response = clientContext.getResponse();    // 拿响应
RequestConfig config = clientContext.getRequestConfig();// 拿请求配置
```

> [!warning] `HttpContext` **不是**线程安全的
> 原文：`HttpContext` 可包含任意对象，**因此在多个线程间共享可能是不安全的**；**建议每个执行线程维护自己的 context**。
> 与 1.2.1 对比记忆：**`HttpClient` 线程安全可共享；`HttpContext` 不安全不可共享**。

**Context 的「配置传播」能力（重要）**：

- 代表一个**逻辑相关会话**的**多个请求序列**，应当用**同一个 `HttpContext` 实例**执行，以确保**会话上下文与状态信息在请求之间自动传播**。

```java
CloseableHttpClient httpclient = HttpClients.createDefault();
// 构造请求配置：socket 超时 1000ms、连接超时 1000ms
RequestConfig requestConfig = RequestConfig.custom()
        .setSocketTimeout(1000)
        .setConnectTimeout(1000)
        .build();
// 第 1 个请求：显式设置 config
HttpGet httpget1 = new HttpGet("http://localhost/1");
httpget1.setConfig(requestConfig);
CloseableHttpResponse response1 = httpclient.execute(httpget1, context);
try {
    HttpEntity entity1 = response1.getEntity();
} finally {
    response1.close();
}
// 第 2 个请求：什么都没设！但因为共用 context，配置会自动传播过来
HttpGet httpget2 = new HttpGet("http://localhost/2");
CloseableHttpResponse response2 = httpclient.execute(httpget2, context);
try {
    HttpEntity entity2 = response2.getEntity();
} finally {
    response2.close();
}
```

> [!note] 核心结论（原文原话）
> 上例中，**由初始请求设置的 request configuration 会被保留在执行上下文中，并传播给共享同一 context 的后续请求**。
> ⇒ 想给「一整串请求」统一设超时/代理，只给第一个设就行（前提：共用 context）。

> [!info] `RequestConfig` 参数归纳（本节显式出现的）
> | 参数 | setter | 本节示例值 | 含义 |
> |---|---|---|---|
> | socketTimeout | `setSocketTimeout(int)` | `1000` | **等待数据的超时**（两个数据包之间的最大间隔），即 SO_TIMEOUT |
> | connectTimeout | `setConnectTimeout(int)` | `1000` | **建立连接**的超时（TCP 三次握手完成） |
>
> `RequestConfig` 的其余可配参数（`connectionRequestTimeout`、`proxy`、`cookieSpec`、`redirectsEnabled`、`circularRedirectsAllowed`、`maxRedirects`、`targetPreferredAuthSchemes`、`proxyPreferredAuthSchemes`、`localAddress`、`socketFactory`/`connectionRequestTimeout` 等）在本教程后续章节按需出现（见 1.7、2.8、3.3 等），**本教程未给出一份完整的参数总表**——这是官方教程的缺失点，完整清单需查 `RequestConfig.Builder` 的 Javadoc。

### 1.4 HTTP protocol interceptors（HTTP 协议拦截器）（p10）

> [!abstract] 拦截器是什么
> HTTP 协议拦截器是**实现 HTTP 协议某个特定方面的例程（routine）**。

**典型职责**（三类）：

1. 对**入站报文**的**某一个 header 或一组相关 header** 起作用；
2. 用**某一个 header 或一组相关 header** 填充**出站报文**；
3. **操纵报文携带的内容实体** —— **透明的内容压缩/解压**是最好的例子，通常用 **'Decorator' 模式**实现：**用一个包装实体类装饰原始实体**。

- **多个拦截器可以组合成一个逻辑单元**。

**协作方式**：拦截器之间可通过 **HTTP 执行上下文**共享信息（如处理状态）。拦截器可以用 HTTP context 为**一个请求**或**多个连续请求**保存处理状态。

> [!warning] 顺序、线程安全两条硬约束
> 1. **顺序**：通常**拦截器的执行顺序不重要**，前提是**它们不依赖于执行上下文的某个特定状态**。若拦截器**有相互依赖**、因此**必须按特定顺序执行**，则应当**按期望的执行顺序把它们加入 protocol processor**。
> 2. **线程安全**：拦截器**必须实现为线程安全的**。与 **servlet 类似**，拦截器**不应使用实例变量**，除非对这些变量的访问是**同步的**。

> [!tip] 复习要点
> 拦截器这一节没有代码，只有 4 条原则。考的就是这 4 条：**装饰者模式改实体**、**用 context 共享状态**、**有依赖就按序注册**、**无状态（不用实例变量）**。

**用本地 context 在连续请求之间保持处理状态（完整示例）**：

```java
CloseableHttpClient httpclient = HttpClients.custom()
        // addInterceptorLast：把拦截器加到链尾
        .addInterceptorLast(new HttpRequestInterceptor() {
            public void process(
                    final HttpRequest request,
                    final HttpContext context) throws HttpException, IOException {
                // 从 context 里取出共享的计数器（跨请求保持状态的关键）
                AtomicInteger count = (AtomicInteger) context.getAttribute("count");
                // 把计数写进请求头，每次自增
                request.addHeader("Count", Integer.toString(count.getAndIncrement()));
            }
        })
        .build();
AtomicInteger count = new AtomicInteger(1);          // 初值为 1
HttpClientContext localContext = HttpClientContext.create();
localContext.setAttribute("count", count);            // 放进 context
HttpGet httpget = new HttpGet("http://localhost/");
for (int i = 0; i < 10; i++) {                        // 同一个 context 执行 10 次
    CloseableHttpResponse response = httpclient.execute(httpget, localContext);
    try {
        HttpEntity entity = response.getEntity();
    } finally {
        response.close();
    }
}
// 效果：10 次请求的 Count 头依次为 1,2,...,10
```

> [!note] 这个例子同时演示了三件事
> 1. **拦截器如何被注册**：`HttpClients.custom().addInterceptorLast(...)`；
> 2. **拦截器如何与 context 协作**：`context.getAttribute("count")` 读共享状态；
> 3. **`HttpContext` 为何能维持会话**：同一个 `localContext` 被 10 次 `execute` 复用。
> 另注意用 `AtomicInteger` 而非 `int` —— 即使拦截器要求线程安全（1.4 原则），用并发容器更稳妥。

### 1.5 Exception handling（异常处理）（p11）

**两类异常（原文定义）**：

| 异常 | 触发场景 | 严重性 |
|---|---|---|
| `java.io.IOException` | **I/O 失败**，如 socket timeout、socket reset | **非致命、可恢复** |
| `HttpException` | **HTTP 失败**，如违反 HTTP 协议 | **致命、不能自动恢复** |

> [!note] 继承关系带来的便利
> 原文：**HttpClient 实现会把 `HttpException` 重新抛出为 `ClientProtocolException`，后者是 `java.io.IOException` 的子类**。
> ⇒ 好处：**用户可以用单个 `catch` 子句同时处理 I/O 错误与协议违规**（`catch (IOException e)` 一把抓）；需要区分时再单独 `catch (ClientProtocolException e)` 放在前面。

#### 1.5.1 HTTP transport safety（HTTP 传输安全性）（p11）

> [!warning] 核心前提：HTTP **不是**事务协议
> 原文逐条论证：
> - HTTP **并不适合所有类型的应用**；它是一个**简单的、面向请求/响应**的协议，**最初设计用于支持静态或动态生成的内容检索**，**从未打算支持事务性操作**。
> - **服务器视角的契约**：只要**成功接收并处理请求、生成响应、把状态码发回客户端**，服务器就认为**自己这部分的契约已经履行**。
> - **服务器不会回滚**：如果客户端因为 **read timeout、请求取消、系统崩溃**而**未能完整收到响应**，服务器**不会尝试回滚事务**。
> - **客户端重试 ⇒ 重复执行**：如果客户端决定重试同一个请求，服务器**将不可避免地多次执行同一事务**，某些情况下会导致**应用数据损坏或应用状态不一致**。

**如何在关键业务中使用 HTTP**：

> 虽然 HTTP 从未被设计来支持事务处理，但只要**满足一定条件**，它仍可用作**关键业务（mission critical）应用的传输协议**。为保证 HTTP 传输层安全，**系统必须确保 HTTP 方法在应用层上的幂等性（idempotency）**。

#### 1.5.2 Idempotent methods（幂等方法）（p12）

**HTTP/1.1 规范对幂等的定义**（原文引用）：

> *[Methods can also have the property of "idempotence" in that (aside from error or expiration issues) the side-effects of N > 0 identical requests is the same as for a single request]*

即：**除错误或过期问题外，N > 0 次相同请求的副作用，与单次请求的副作用相同。**

**应用该怎么做**：应用**应当确保自己已准备好应对同一方法被多次执行的后果**。实现方式举例：**提供唯一的 transaction id**，以及**其他避免同一逻辑操作被重复执行的手段**。

> [!note] 这不是 HttpClient 独有的问题
> 原文明确指出：**该问题并非 HttpClient 特有**。**基于浏览器的应用**同样受制于**完全相同的 HTTP 方法非幂等性问题**。

**HttpClient 的默认假设（重要）**：

| 类别 | 方法 | HttpClient 默认是否视为幂等 | 原因 |
|---|---|---|---|
| **非 entity enclosing** | GET、HEAD | **是（幂等）** | — |
| **entity enclosing** | POST、PUT | **否（非幂等）** | 原文：**出于兼容性原因（for compatibility reasons）** |

> [!warning] 反直觉：`PUT` 在 RFC 里是幂等的，但 HttpClient **默认不当它是**
> 规范（RFC-2616）定义的幂等方法包括 **PUT 和 DELETE**；但 HttpClient **默认只把 GET/HEAD 当幂等**，把 **POST/PUT 当非幂等**。
> ⇒ 后果：**默认情况下 PUT 失败不会自动重试**。想按规范来，需要显式换用 `StandardHttpRequestRetryHandler`（见 1.5.4）。

#### 1.5.3 Automatic exception recovery（自动异常恢复）（p12）

默认行为：HttpClient **尝试从 I/O 异常中自动恢复**。默认的自动恢复机制**仅限于少数已知安全的异常**。

**三条规则（背下来）**：

1. **不会**尝试从**任何逻辑错误或 HTTP 协议错误**（即从 `HttpException` 派生的那些）恢复。
2. **会自动重试**那些**被假定为幂等的方法**。
3. **会自动重试**那些**在 HTTP 请求仍在与目标服务器传输的过程中**（即**请求尚未完整传输到服务器**）**因传输异常而失败**的方法。

> [!note] 规则 3 的合理性
> 请求还没发完就失败 ⇒ 服务器**不可能**已经处理它 ⇒ 重试是安全的。这是「不依赖幂等性也能安全重试」的唯一情形。

#### 1.5.4 Request retry handler（请求重试处理器）（p12）

要启用**自定义的异常恢复机制**，需提供 `HttpRequestRetryHandler` 接口的实现。

```java
HttpRequestRetryHandler myRetryHandler = new HttpRequestRetryHandler() {
    public boolean retryRequest(
            IOException exception,      // 发生的异常
            int executionCount,         // 已执行次数（第几次）
            HttpContext context) {
        if (executionCount >= 5) {
            // Do not retry if over max retry count  → 超过最大重试次数(5)就不再重试
            return false;
        }
        if (exception instanceof InterruptedIOException) {
            // Timeout  → 超时（含 socket timeout）
            return false;
        }
        if (exception instanceof UnknownHostException) {
            // Unknown host  → 未知主机（DNS 失败）
            return false;
        }
        if (exception instanceof ConnectTimeoutException) {
            // Connection refused  → 连接超时/被拒
            return false;
        }
        if (exception instanceof SSLException) {
            // SSL handshake exception  → SSL 握手异常
            return false;
        }
        // 走到这里才判断是否幂等
        HttpClientContext clientContext = HttpClientContext.adapt(context);
        HttpRequest request = clientContext.getRequest();
        // 关键判定：不是 HttpEntityEnclosingRequest 才算幂等
        boolean idempotent = !(request instanceof HttpEntityEnclosingRequest);
        if (idempotent) {
            // Retry if the request is considered idempotent
            return true;
        }
        return false;   // 带实体的请求一律不重试
    }
};
CloseableHttpClient httpclient = HttpClients.custom()
        .setRetryHandler(myRetryHandler)
        .build();
```

**判定顺序归纳（短路顺序，别写反）**：

| 顺序 | 条件 | 结果 |
|---|---|---|
| 1 | `executionCount >= 5` | 不重试（**次数上限 5**） |
| 2 | `InterruptedIOException` | 不重试（超时） |
| 3 | `UnknownHostException` | 不重试（DNS） |
| 4 | `ConnectTimeoutException` | 不重试（连接超时；原文注释写 "Connection refused"） |
| 5 | `SSLException` | 不重试（SSL 握手） |
| 6 | 非 `HttpEntityEnclosingRequest` | **重试** |
| 7 | 其他（带实体） | 不重试 |

> [!note] 考点：`!(request instanceof HttpEntityEnclosingRequest)` 就是 HttpClient 的「幂等」近似判定
> 它等价于 1.5.2 的默认假设：**不带实体 = GET/HEAD 等 = 幂等**；**带实体 = POST/PUT = 非幂等**。

> [!tip] `StandardHttpRequestRetryHandler`：按 RFC-2616 走
> 原文提示：可以使用 **`StandardHttpRequestRetryHandler`** 来替代默认实现，从而**把 RFC-2616 定义为幂等的那些请求方法视为可安全自动重试**：
> **GET、HEAD、PUT、DELETE、OPTIONS、TRACE**（6 个，**比默认的 GET/HEAD 多了 PUT/DELETE/OPTIONS/TRACE**）。
>
> ⚠️ 注意此处与 1.5.2 的**口径差异**：1.5.2 说 HttpClient **默认**只把 GET/HEAD 当幂等；1.5.4 说 `StandardHttpRequestRetryHandler` 按 RFC-2616 把 6 个方法当幂等。**两者不矛盾**——前者是默认 `DefaultHttpRequestRetryHandler` 的保守策略，后者是显式切换后的规范策略。

> [!warning] 原文注释与语义的细微不符
> `ConnectTimeoutException` 分支的注释写的是 `// Connection refused`（连接被拒），但 `ConnectTimeoutException` 语义上是**连接超时**；「connection refused」通常对应 `ConnectException`/`SocketException`。这是**注释措辞不严谨**，异常类型本身没错。**不要照抄注释到生产代码**。

### 1.6 Aborting requests（中止请求）（p13）

**场景**：由于**目标服务器负载过高**或**客户端并发请求过多**，HTTP 请求执行**未能在预期时间范围内完成**。此时可能需要**提前终止请求**，并**解除阻塞在 I/O 操作中的执行线程的阻塞**。

> [!note] 核心考点
> - HttpClient 正在执行的 HTTP 请求，**可以在执行的任何阶段**通过调用 **`HttpUriRequest#abort()`** 方法中止。
> - 该方法**是线程安全的**，**可以从任意线程调用**。
> - 当 HTTP 请求被中止时，其执行线程——**即使当前正阻塞在 I/O 操作中**——**保证会通过抛出 `InterruptedIOException` 解除阻塞**。

```java
HttpGet httpget = new HttpGet("http://localhost/");
// ... 在另一个线程 / 超时调度里：
httpget.abort();   // 线程安全；被阻塞的 execute() 会抛 InterruptedIOException
```

> [!tip] 与超时的区别
> `RequestConfig.setSocketTimeout()` 是**被动**超时（等数据等到点）；`abort()` 是**主动**取消（任何时刻、任何线程）。真正做「硬性总时长上限」时，常见做法是**起一个定时任务在超时后调 `abort()`**，因为 `socketTimeout` 只约束**两个数据包之间的间隔**，不约束**总耗时**。

### 1.7 Redirect handling（重定向处理）（p13）

**默认行为**：HttpClient **自动处理所有类型的重定向**，**除了**那些**被 HTTP 规范明确禁止、要求用户干预**的。

> [!note] 303 的特殊转换
> **POST 和 PUT 请求上的 303（Other / See Other）重定向，会按 HTTP 规范的要求被转换为 GET 请求。**

**放宽限制**：可以**使用自定义重定向策略**来**放宽 HTTP 规范对 POST 方法自动重定向所施加的限制**。

```java
// LaxRedirectStrategy：宽松重定向策略（允许 POST 被自动重定向）
LaxRedirectStrategy redirectStrategy = new LaxRedirectStrategy();
CloseableHttpClient httpclient = HttpClients.custom()
        .setRedirectStrategy(redirectStrategy)
        .build();
```

| 策略 | 行为 |
|---|---|
| 默认 `DefaultRedirectStrategy` | 遵守规范：**不自动重定向 POST/PUT 的 303 以外的情形**，需用户干预的禁止 |
| `LaxRedirectStrategy` | **放宽**：把 303 之外的 POST 重定向也当成 GET 处理，允许自动跟随 |

> [!warning] 用 `LaxRedirectStrategy` 的风险
> 把 POST 自动跟随 302/301 会**把带 body 的请求变成 GET**（丢 body），或**把一个非幂等操作重复提交到新地址**。开启前确认目标站点的语义。相关：**重定向**。

**请求重写与最终位置解析**：

- HttpClient 在执行过程中**经常需要重写请求报文**。
- 默认 **HTTP/1.0 和 HTTP/1.1 通常使用相对请求 URI**；同理，**原始请求可能被从一个 location 重定向到另一个，且发生多次**。
- **最终被解释的绝对 HTTP location 可以由原始请求 + context 构建出来**。
- 工具方法 **`URIUtils#resolve`** 可用于构建**用于生成最终请求的、被解释后的绝对 URI**。该方法**会包含来自重定向请求或原始请求的最后一个 fragment identifier**。

```java
CloseableHttpClient httpclient = HttpClients.createDefault();
HttpClientContext context = HttpClientContext.create();
HttpGet httpget = new HttpGet("http://localhost:8080/");
CloseableHttpResponse response = httpclient.execute(httpget, context);
try {
    HttpHost target = context.getTargetHost();                    // 最终目标主机
    List<URI> redirectLocations = context.getRedirectLocations(); // 重定向轨迹（1.3 里的 List<URI>）
    // 用 原始URI + 目标主机 + 重定向列表 解析出最终绝对 URI
    URI location = URIUtils.resolve(httpget.getURI(), target, redirectLocations);
    System.out.println("Final HTTP location: " + location.toASCIIString());
    // Expected to be an absolute URI
} finally {
    response.close();
}
```

> [!tip] 三步拿到「最终落地 URL」
> 1. `HttpClientContext.create()` 并传给 `execute`（**必须传 context，否则拿不到轨迹**）；
> 2. `context.getRedirectLocations()` 拿到 `List<URI>`；
> 3. `URIUtils.resolve(原始URI, target, redirectLocations)` 合成绝对 URI。
> 这是排查「跳转链到底去了哪」的标准做法。

---

## 2. Connection management（连接管理）（p15）

> [!abstract] 第 2 章主线
> 连接的**建立很贵**（多次包交换、握手开销，对**小 HTTP 报文**尤其显著），所以**能复用就复用** —— 这就是 **Keep-Alive** / 连接持久化的全部动机。
> 本章八个主题：持久化 → 路由（plain/tunneled/layered）→ 连接管理器（Basic / Pooling）→ 多线程 → 驱逐策略 → keep alive 策略 → socket 工厂与 **TLS** → 代理。

### 2.1 Connection persistence（连接持久化）（p15）

**为什么需要持久化**：

- 从一个主机到另一个主机**建立连接的过程相当复杂**，涉及**两端之间多次包交换**，**可能相当耗时**。
- **连接握手的开销可能很大**，**尤其对于小的 HTTP 报文**。
- **如果打开的连接能被复用于执行多个请求，就能获得高得多的数据吞吐量。**

| 协议 | 持久化机制 |
|---|---|
| **HTTP/1.1** | 明确规定：**HTTP 连接默认可被复用于多个请求** |
| **HTTP/1.0** | 合规端点也可**用一种机制显式表达「保持连接存活」的偏好**，并用于多个请求 |
| HTTP agent | 也可以**把空闲连接保持存活一段时间**，以备**后续请求需要连到同一目标主机** |

> [!note] 结论
> 「保持连接存活的能力」通常被称为 **connection persistence**（连接持久化）；**HttpClient 完全支持连接持久化**。

### 2.2 HTTP connection routing（HTTP 连接路由）（p15）

HttpClient 能够建立到目标主机的连接，**要么直连，要么经由一条可能涉及多个中间连接（也称 hops / 跳）的路由**。

**三种路由类型**：

| 类型 | 建立方式 | 约束 |
|---|---|---|
| **plain（平直）** | **连接到目标**，或**连接到第一个且唯一的代理** | — |
| **tunneled（隧道）** | 连到第一个代理，然后**通过一条代理链隧道穿透**到目标 | **没有代理的路由不能被隧道化**（Routes without a proxy cannot be tunnelled） |
| **layered（分层）** | **在已有连接之上分层（layering）一个协议**（典型：在 TCP 上叠 **TLS**） | **协议只能分层到「到目标的隧道」之上，或「无代理的直连」之上** |

> [!note] 术语：**proxy chaining**（代理链）
> 使用**多个中间代理**来**把连接隧道化到目标主机**，称为 **proxy chaining**。

#### 2.2.1 Route computation（路由计算）（p15）

**`RouteInfo` 接口**：表示**到目标主机的一条确定路由**的信息，该路由**涉及一个或多个中间步骤/跳**。

| 类/接口 | 角色 | 是否可变 |
|---|---|---|
| `RouteInfo` | 路由信息接口 | — |
| **`HttpRoute`** | `RouteInfo` 的**具体实现** | **不可变（immutable）** |
| **`HttpTracker`** | `RouteInfo` 的**可变**实现，**HttpClient 内部使用**，用于**跟踪到最终路由目标剩余的跳数** | **可变**；**在朝路由目标成功执行下一跳后可被更新** |
| **`HttpRouteDirector`** | 辅助类，用于**计算路由中的下一步** | **HttpClient 内部使用** |
| **`HttpRoutePlanner`** | **策略接口**：基于执行上下文**计算到给定目标的完整路由** | — |

**两个默认 `HttpRoutePlanner` 实现（对比表）**：

| 实现 | 依据 | 特点 |
|---|---|---|
| **`SystemDefaultRoutePlanner`** | 基于 **`java.net.ProxySelector`** | **默认会采用 JVM 的代理设置**，来源可以是**系统属性**，也可以是**运行该应用的浏览器** |
| **`DefaultProxyRoutePlanner`** | 固定的 default proxy | **不使用任何 Java 系统属性**，也**不使用任何系统或浏览器的代理设置**；**总是通过同一个默认代理来计算路由** |

> [!tip] 选型直觉
> - 想「**跟随操作系统/JVM 的代理设置**」→ `SystemDefaultRoutePlanner`；
> - 想「**强制走我指定的那个代理，不受环境影响**」→ `DefaultProxyRoutePlanner`。

#### 2.2.2 Secure HTTP connections（安全 HTTP 连接）（p15）

**安全的定义**：如果**在两个连接端点之间传输的信息不能被未授权的第三方读取或篡改**，那么该 HTTP 连接可被认为是安全的。

> [!note] 核心结论
> **SSL/TLS 协议是确保 HTTP 传输安全最广泛使用的技术**。然而，**也可以使用其他加密技术**。
> 通常，**HTTP 传输是分层（layered）在 SSL/TLS 加密连接之上的** —— 这正对应 2.2 中的 **layered 路由**。相关：**TLS**。

### 2.3 HTTP connection managers（HTTP 连接管理器）（p16）

#### 2.3.1 Managed connections and connection managers（受管连接与连接管理器）（p16）

**为什么必须有管理器**（原文定性）：

> HTTP 连接是**复杂的、有状态的、非线程安全的对象**，需要**被妥善管理才能正常工作**。
> **HTTP 连接一次只能被一个执行线程使用。**

`HttpClientConnectionManager` 接口的**三大职责**：

| # | 职责 |
|---|---|
| 1 | 充当**新 HTTP 连接的工厂** |
| 2 | **管理持久连接的生命周期** |
| 3 | **同步对持久连接的访问**，确保**同一时刻只有一个线程能访问某条连接** |

**内部机制（ManagedHttpClientConnection 代理模型）**：

- 连接管理器内部操作的是 **`ManagedHttpClientConnection`** 的实例，它充当**真实连接的代理（proxy）**，负责**管理连接状态**并**控制 I/O 操作的执行**。
- **归还过程**：如果一条受管连接**被释放**或**被其消费者显式关闭**，那么**底层连接会从它的代理上脱离（detached），并归还给管理器**。
- **安全保证**：**即使服务消费者仍持有该代理实例的引用，它也再也无法执行任何 I/O 操作，或有意无意地改变真实连接的状态。**

> [!warning] 这就是「连接租借」模型的核心
> 应用拿到的永远是**代理**，不是真连接。一旦 `releaseConnection`，代理就失效（不能读写、不能改状态），真连接回池。这杜绝了「归还后还能误操作」的经典并发 bug。

**从连接管理器获取连接（完整示例）**：

```java
HttpClientContext context = HttpClientContext.create();
// 最简单的连接管理器（后面 2.3.2 讲）
HttpClientConnectionManager connMrg = new BasicHttpClientConnectionManager();
// 构造路由：到 localhost:80
HttpRoute route = new HttpRoute(new HttpHost("localhost", 80));
// 请求一条新连接。这可能是一个漫长的过程（可能要等待/新建）
ConnectionRequest connRequest = connMrg.requestConnection(route, null);
// 最多等 10 秒拿到连接
HttpClientConnection conn = connRequest.get(10, TimeUnit.SECONDS);
try {
    // 如果连接还没打开
    if (!conn.isOpen()) {
        // 根据路由信息建立连接（第三个参数 1000 是 connect timeout）
        connMrg.connect(conn, route, 1000, context);
        // 并把它标记为 route complete（路由已完成）
        connMrg.routeComplete(conn, route, context);
    }
    // Do useful things with the connection.  ← 用连接做正事
} finally {
    // 归还连接：参数依次是 连接、state、有效时长、时间单位（这里「保持存活 1 分钟」）
    connMrg.releaseConnection(conn, null, 1, TimeUnit.MINUTES);
}
```

| API | 作用 |
|---|---|
| `requestConnection(route, state)` | 申请连接，返回 `ConnectionRequest`（**异步句柄**） |
| `ConnectionRequest#get(timeout, unit)` | **阻塞等待**连接，超时抛异常 |
| `ConnectionRequest#cancel()` | **提前终止**连接请求；**会解除阻塞在 `get()` 中的线程** |
| `connect(conn, route, timeout, context)` | 按路由信息**真正建立**连接 |
| `routeComplete(conn, route, context)` | 标记**路由完成** |
| `releaseConnection(conn, state, validDuration, unit)` | **归还**连接，并声明可保持存活的时长 |

> [!note] 三步走：**请求（request）→ 建立（connect）→ 归还（release）**
> 日常用 `httpclient.execute(...)` 时这三步都被封装了；只有**手写底层连接操作**时才需要显式这么写（如自定义协议、长连接推送）。

#### 2.3.2 Simple connection manager（简单连接管理器）（p16）

**`BasicHttpClientConnectionManager`**：

| 特性 | 说明 |
|---|---|
| 连接数 | **一次只维护一条连接** |
| 线程安全 | **这个类是线程安全的**，但**应当只被一个执行线程使用** |
| 复用策略 | **会尽量把连接复用于具有相同路由的后续请求** |
| 路由不匹配时 | **关闭已有连接，并为给定路由重新打开** |
| 已被占用时 | 若连接**已被分配（allocated）**，则抛出 **`java.lang.IllegalStateException`** |

> [!warning] 单连接 + 已分配即抛异常 ⇒ 并发下必炸
> `BasicHttpClientConnectionManager` 只持有一条连接，第二条并发请求直接 `IllegalStateException`。它**不是**给并发用的。

> [!note] 官方给出的适用场景（很特别）
> 原文：**这个连接管理器实现应当被用于 EJB 容器内部。**（EJB 容器对线程与资源管理有严格约束，单连接管理器反而合适。）

#### 2.3.3 Pooling connection manager（池化连接管理器）（p17）

**`PoolingHttpClientConnectionManager`**：

- 更复杂的实现，**管理一个客户端连接池**，**能够服务于来自多个执行线程的连接请求**。
- **连接按路由（per route）池化**。
- 若某路由在池中**已有可用的持久连接**，则请求将**通过从池中租借（leasing）一条连接**来满足，**而不是新建一条全新的连接**。
- 它**同时维护 per route 与 total 两个最大连接数限制**。

**默认值（必须背下来）**：

| 限制 | 默认值 | 含义 |
|---|---|---|
| **per route** | **2** | 每个给定路由**最多 2 条并发连接** |
| **total** | **20** | 总共**最多 20 条连接** |

> [!warning] 默认值的现实问题
> 原文直言：**对许多真实世界的应用，这些限制可能过于苛刻（too constraining）**，**尤其是那些把 HTTP 用作其服务的传输协议的应用**（即微服务内部调用场景）。
> ⇒ **生产环境几乎一定要调大这两个值**，否则吞吐被连接池卡死。相关：**连接池**。

**调整连接池参数（标准写法）**：

```java
PoolingHttpClientConnectionManager cm = new PoolingHttpClientConnectionManager();
// Increase max total connection to 200        → 总连接上限提到 200
cm.setMaxTotal(200);
// Increase default max connection per route to 20  → 默认每路由上限提到 20
cm.setDefaultMaxPerRoute(20);
// Increase max connections for localhost:80 to 50  → 单独给 localhost:80 提到 50
HttpHost localhost = new HttpHost("locahost", 80);   // ⚠️ 原文拼写为 "locahost"
cm.setMaxPerRoute(new HttpRoute(localhost), 50);     // 针对单个路由覆盖默认值
CloseableHttpClient httpClient = HttpClients.custom()
        .setConnectionManager(cm)
        .build();
```

> [!warning] 原文笔误：主机名写作 `locahost`
> 上例第 6 行原文为 `new HttpHost("locahost", 80)`，少了一个 `t`，应为 **`localhost`**。此处**照原文保留并标注**。若真按 `locahost` 建路由，该路由永远匹配不上对 `localhost` 的请求，`setMaxPerRoute` 会**静默失效**——这是改连接池参数时最容易踩的坑。

> [!tip] 三层粒度（从粗到细）
> `setMaxTotal(200)` → `setDefaultMaxPerRoute(20)` → `setMaxPerRoute(route, 50)`。
> **单个路由的设置优先级高于默认每路由设置**。热点域名可单独开大，冷域名走默认。

#### 2.3.4 Connection manager shutdown（连接管理器关闭）（p17）

当 `HttpClient` 实例**不再需要、即将离开作用域**时，**重要的是关闭它的连接管理器**，以确保：

1. **管理器保持存活的所有连接都被关闭**；
2. **这些连接所分配的系统资源被释放**。

```java
CloseableHttpClient httpClient = <...>
httpClient.close();     // 关闭客户端即关闭其连接管理器（呼应 1.2.2）
```

### 2.4 Multithreaded request execution（多线程请求执行）（p17）

**前提**：当配备**池化连接管理器**（如 `PoolingClientConnectionManager`）时，HttpClient 可以**用多个执行线程同时执行多个请求**。

**分配与阻塞行为**：

- 池化管理器**根据其配置分配连接**。
- 如果**某路由的所有连接都已被租借（leased）**，那么**对该路由的连接请求将阻塞**，直到**有一条连接被释放回池**。
- 可以通过把 **`'http.conn-manager.timeout'`** 设置为**一个正值**，来**确保连接管理器在连接请求操作中不会无限期阻塞**。
- 若**连接请求在给定时间内无法被满足**，将抛出 **`ConnectionPoolTimeoutException`**。

> [!question] 自测：为什么「池满」表现为抛异常而不是报错返回？
> 因为租借连接是**阻塞语义**（2.3.1 的 `connRequest.get(10, SECONDS)`）。给了超时后，超时即抛 `ConnectionPoolTimeoutException`；**不设超时就会无限阻塞** —— 这是线上线程池被打满的常见根因。

> [!warning] 原文术语不一致（显式标注）
> 本节正文写的是 **`PoolingClientConnectionManager`**（少了 `Http`），而 2.3.3 及示例中用的是 **`PoolingHttpClientConnectionManager`**；另外本节用的是**旧式字符串参数名 `'http.conn-manager.timeout'`**，而 1.3 的示例已改用 `RequestConfig` 风格。
> **说明**：本教程跨越了 HttpClient 4.x 的若干小版本，命名与配置方式有过演进。当前（4.3+）对应写法是 `RequestConfig.custom().setConnectionRequestTimeout(...)`（即 **connectionRequestTimeout**）。**这里是官方教程自身的口径不一致，不是你的理解错误。**

**多线程 GET 示例（完整骨架）**：

```java
PoolingHttpClientConnectionManager cm = new PoolingHttpClientConnectionManager();
CloseableHttpClient httpClient = HttpClients.custom()
        .setConnectionManager(cm)
        .build();
// URIs to perform GETs on —— 4 个不同域名
String[] urisToGet = {
    "http://www.domain1.com/",
    "http://www.domain2.com/",
    "http://www.domain3.com/",
    "http://www.domain4.com/"
};
// create a thread for each URI —— 每个 URI 一个线程
GetThread[] threads = new GetThread[urisToGet.length];
for (int i = 0; i < threads.length; i++) {
    HttpGet httpget = new HttpGet(urisToGet[i]);
    threads[i] = new GetThread(httpClient, httpget);
}
// start the threads —— 全部启动
for (int j = 0; j < threads.length; j++) {
    threads[j].start();
}
// join the threads —— 等待全部结束
for (int j = 0; j < threads.length; j++) {
    threads[j].join();
}
```

> [!warning] 黄金规则：**HttpClient 共享，HttpContext 独享**
> 原文：**虽然 HttpClient 实例是线程安全的、可以在多个执行线程之间共享，但强烈建议每个线程维护自己专用的 `HttpContext` 实例。**
> （与 1.2.1、1.3 的结论完全一致 —— **客户端共享，上下文隔离**。）

**`GetThread` 的完整实现**：

```java
static class GetThread extends Thread {
    private final CloseableHttpClient httpClient;  // 共享的客户端
    private final HttpContext context;             // 每线程独享的上下文
    private final HttpGet httpget;

    public GetThread(CloseableHttpClient httpClient, HttpGet httpget) {
        this.httpClient = httpClient;
        this.context = HttpClientContext.create(); // 关键：构造时就新建自己的 context
        this.httpget = httpget;
    }
    @Override
    public void run() {
        try {
            CloseableHttpResponse response = httpClient.execute(
                    httpget, context);             // 传入自己的 context
            try {
                HttpEntity entity = response.getEntity();
            } finally {
                response.close();                  // 归还连接
            }
        } catch (ClientProtocolException ex) {
            // Handle protocol errors   ← 协议错误（HttpException 的子类）
        } catch (IOException ex) {
            // Handle I/O errors        ← I/O 错误
        }
    }
}
```

> [!note] 注意 `catch` 顺序
> 必须先 `catch (ClientProtocolException ex)` 再 `catch (IOException ex)` —— 因为 `ClientProtocolException extends IOException`（见 1.5），**顺序反了编译器会报「已捕获」错误**。

### 2.5 Connection eviction policy（连接驱逐策略）（p19）

**问题根源（经典阻塞 I/O 的短板）**：

> 经典阻塞 I/O 模型的**主要缺陷之一**：**网络 socket 只有在阻塞于某个 I/O 操作时，才能对 I/O 事件作出反应**。
> 当**连接被归还给管理器后**，它可以**被保持存活，但无法监控 socket 的状态、也无法对任何 I/O 事件作出反应**。
> 如果**连接在服务器端被关闭**，**客户端一侧的连接无法检测到连接状态的变化**（也就**无法通过关闭自己这端的 socket 来正确反应**）。

**HttpClient 的两道防线**：

| 防线 | 机制 | 可靠性 |
|---|---|---|
| ① **stale connection check**（陈旧连接检查） | 在**使用连接执行 HTTP 请求之前**，先测试该连接是否 'stale'（**因在服务器端被关闭而不再有效**） | **并非 100% 可靠**（原文明确） |
| ② **专用监控线程**（唯一可行方案） | 用于**驱逐因长时间不活动而被认为已过期的连接** | 原文称这是**不涉及「每 socket 一线程」模型时唯一可行的解决方案** |

**监控线程该调用的两个方法**：

| 方法 | 作用 |
|---|---|
| `ClientConnectionManager#closeExpiredConnections()` | **关闭所有已过期的连接**，并**把已关闭的连接从池中驱逐出去** |
| `ClientConnectionManager#closeIdleConnections()` | **关闭所有空闲时间超过给定时长的连接**（**可选**调用） |

```java
public static class IdleConnectionMonitorThread extends Thread {

    private final HttpClientConnectionManager connMgr;
    private volatile boolean shutdown;     // volatile：跨线程可见的停止标志

    public IdleConnectionMonitorThread(HttpClientConnectionManager connMgr) {
        super();
        this.connMgr = connMgr;
    }
    @Override
    public void run() {
        try {
            while (!shutdown) {
                synchronized (this) {
                    wait(5000);                                   // 每 5 秒一轮
                    // Close expired connections
                    connMgr.closeExpiredConnections();             // 关闭过期连接 + 驱逐已关闭的
                    // Optionally, close connections
                    // that have been idle longer than 30 sec
                    connMgr.closeIdleConnections(30, TimeUnit.SECONDS); // 关闭空闲超 30 秒的
                }
            }
        } catch (InterruptedException ex) {
            // terminate   ← 被中断即退出
        }
    }

    public void shutdown() {
        shutdown = true;
        synchronized (this) {
            notifyAll();     // 唤醒 wait，让 run() 尽快退出
        }
    }

}
```

> [!note] 三个关键数值
> - **`wait(5000)`**：巡检间隔 **5 秒**；
> - **`closeIdleConnections(30, TimeUnit.SECONDS)`**：空闲阈值 **30 秒**；
> - **`volatile boolean shutdown` + `synchronized` + `wait/notifyAll`**：标准的「可停止后台线程」写法。
>
> ⚠️ 注意 `wait()` 与两次 `closeXxx()` 都放在 `synchronized (this)` 块内 —— **监控期间独占锁**，这也是 `shutdown()` 需要 `notifyAll()` 才能及时生效的原因。

> [!warning] 生产必配
> 只用 `PoolingHttpClientConnectionManager` 而**不跑驱逐线程**，会遇到「**服务端已关、客户端还以为连接可用**」→ 首次复用报 `NoHttpResponseException` / 连接重置。**官方示例的做法（5 秒巡检 + 30 秒空闲阈值）可以直接抄。**

### 2.6 Connection keep alive strategy（连接存活策略）（p20）

> [!abstract] 本节要解决的问题：一条空闲连接到底能活多久？
> **HTTP 规范没有规定**一条持久连接**可以/应当**保持存活多久。
>
> | 情形 | HttpClient 的行为 |
> |---|---|
> | 服务器返回了**非标准的 `Keep-Alive` 头**（含**以秒为单位**的时间） | **使用该信息**（若可用） |
> | **响应中没有 `Keep-Alive` 头** | **假定该连接可以无限期保持存活** |
> | 现实：许多服务器**在一段时间不活动后就丢弃持久连接**（为节省系统资源），**而且常常不通知客户端** | 默认策略**过于乐观** |
>
> ⇒ 结论：如果默认策略太乐观，**应当提供自定义的 keep-alive 策略**。相关：**Keep-Alive**。

```java
ConnectionKeepAliveStrategy myStrategy = new ConnectionKeepAliveStrategy() {
    public long getKeepAliveDuration(HttpResponse response, HttpContext context) {
        // Honor 'keep-alive' header —— 第一优先：尊重服务器的 Keep-Alive 头
        HeaderElementIterator it = new BasicHeaderElementIterator(
                response.headerIterator(HTTP.CONN_KEEP_ALIVE));   // 常量即 "Keep-Alive"
        while (it.hasNext()) {
            HeaderElement he = it.nextElement();
            String param = he.getName();
            String value = he.getValue();
            if (value != null && param.equalsIgnoreCase("timeout")) {  // 找 timeout 参数
                try {
                    return Long.parseLong(value) * 1000;   // 秒 → 毫秒
                } catch(NumberFormatException ignore) {    // 解析失败就继续往下走
                }
            }
        }
        // 兜底：按目标主机区别对待
        HttpHost target = (HttpHost) context.getAttribute(
                HttpClientContext.HTTP_TARGET_HOST);
        if ("www.naughty-server.com".equalsIgnoreCase(target.getHostName())) {
            // Keep alive for 5 seconds only —— 这个「淘气的服务器」只存活 5 秒
            return 5 * 1000;
        } else {
            // otherwise keep alive for 30 seconds —— 其他一律 30 秒
            return 30 * 1000;
        }
    }
};
CloseableHttpClient client = HttpClients.custom()
        .setKeepAliveStrategy(myStrategy)
        .build();
```

> [!note] 策略决策顺序（3 级）
> 1. **解析 `Keep-Alive: timeout=N`** → 返回 `N * 1000` 毫秒；
> 2. 无该头 → **按目标主机名特判**（示例里 `www.naughty-server.com` → 5s）；
> 3. 再兜底 → **30 秒**。
>
> 与 1.2 里那个「继承 `DefaultConnectionKeepAliveStrategy`、只在 `-1` 时给 5 秒」的写法对比：本节是**从零实现接口**，控制力更强但更容易漏掉服务器的显式声明。

### 2.7 Connection socket factories（连接 socket 工厂）（p20）

**分层设计**：HTTP 连接**内部使用 `java.net.Socket` 对象**来处理线路上的数据传输，但它们**依赖 `ConnectionSocketFactory` 接口来创建、初始化和连接 socket**。

> [!note] 好处
> 这让 HttpClient 的用户能够**在运行时提供应用特定的 socket 初始化代码**。
> **`PlainConnectionSocketFactory`** 是**创建和初始化普通（未加密）socket 的默认工厂**。

**关键设计：创建与连接解耦**

> **创建 socket 的过程与把它连接到主机的过程是解耦的**，这样**当 socket 阻塞在 connect 操作中时，它仍可以被关闭**（从而可中断）。

```java
HttpClientContext clientContext = HttpClientContext.create();
// 拿普通 socket 工厂的单例
PlainConnectionSocketFactory sf = PlainConnectionSocketFactory.getSocketFactory();
Socket socket = sf.createSocket(clientContext);          // ① 只创建，不连接
int timeout = 1000; //ms                                 // 连接超时 1000 毫秒
HttpHost target = new HttpHost("localhost");
InetSocketAddress remoteAddress = new InetSocketAddress(
        InetAddress.getByAddress(new byte[] {127,0,0,1}), 80);   // 127.0.0.1:80
sf.connectSocket(timeout, socket, target, remoteAddress, null, clientContext);  // ② 再连接
```

| 参数 | 含义 |
|---|---|
| `timeout` | 连接超时（示例 `1000` ms） |
| `socket` | ① 创建的 socket |
| `target` | 目标 `HttpHost`（用于 SNI / 主机名解析上下文） |
| `remoteAddress` | 实际要连的 `InetSocketAddress`（**可与 target 不同**，便于做自定义 DNS） |
| `null` | localAddress（本机绑定地址），`null` 表示不指定 |
| `clientContext` | 执行上下文 |

> [!tip] 这个解耦有什么用？
> 因为 `createSocket` 与 `connectSocket` 分开，你可以在 connect 之前**设置 SO_ 选项、绑定本地地址、做自定义 DNS 解析（target 与 remoteAddress 分离）**，也能在 connect 阻塞时关掉 socket 来打断它。

#### 2.7.1 Secure socket layering（安全 socket 分层）（p21）

**`LayeredConnectionSocketFactory`** 是 `ConnectionSocketFactory` 接口的**扩展**。

- **分层 socket 工厂**能够**在已有的普通 socket 之上创建分层的 socket**。
- **Socket 分层主要用于通过代理创建安全 socket**（先 CONNECT 建隧道，再在上面叠 TLS）。
- HttpClient 自带 **`SSLSocketFactory`**，实现 **SSL/TLS 分层**。

> [!warning] 安全边界（原文强调）
> **HttpClient 不使用任何自定义加密功能**；它**完全依赖标准的 Java Cryptography Extension（JCE）和 Secure Sockets（JSSE）扩展**。
> ⇒ 意味着：**密钥长度、算法套件、协议版本等受 JRE 限制**，要放开需自行配置 JCE（如 unlimited strength policy）。

> [!info] 原文笔误
> 本节把 JSSE 写作 **「JSEE」**（`Secure Sockets (JSEE) extensions`），应为 **JSSE**（Java Secure Socket Extension）。后文 2.7.3 的链接里写的是正确的 `jsse/JSSERefGuide.html`。

#### 2.7.2 Integration with connection manager（与连接管理器集成）（p21）

**自定义 socket 工厂可以与特定的协议 scheme（如 http 或 https）关联**，然后用于**创建自定义连接管理器**。

```java
ConnectionSocketFactory plainsf = <...>          // 明文 socket 工厂
LayeredConnectionSocketFactory sslsf = <...>     // 分层（TLS）socket 工厂
// 用 RegistryBuilder 建立 scheme → 工厂 的映射
Registry<ConnectionSocketFactory> r = RegistryBuilder.<ConnectionSocketFactory>create()
        .register("http", plainsf)
        .register("https", sslsf)
        .build();
// 把这个 registry 交给池化连接管理器
HttpClientConnectionManager cm = new PoolingHttpClientConnectionManager(r);
HttpClients.custom()
        .setConnectionManager(cm)
        .build();
```

> [!note] 核心结论
> **「scheme → socket 工厂」的映射表（`Registry`）是连接管理器的构造参数**。想接管 socket 层的任何行为（自定义 DNS、自定义 TLS、UNIX domain socket…），入口都在 `PoolingHttpClientConnectionManager(Registry)` 这一层。

#### 2.7.3 SSL/TLS customization（SSL/TLS 定制）（p21）

- HttpClient 使用 **`SSLConnectionSocketFactory`** 来创建 SSL 连接。
- **可定制程度很高**：它可以接受一个 **`javax.net.ssl.SSLContext`** 实例作为参数，并用它创建**自定义配置的 SSL 连接**。

```java
KeyStore myTrustStore = <...>                 // 自己的信任库（含信任的 CA / 自签证书）
SSLContext sslContext = SSLContexts.custom()
        .loadTrustMaterial(myTrustStore)      // 载入信任材料
        .build();
SSLConnectionSocketFactory sslsf = new SSLConnectionSocketFactory(sslContext);
```

> [!note] 官方划定的边界
> 原文明确：**定制 `SSLConnectionSocketFactory` 意味着需要对 SSL/TLS 协议概念有一定熟悉度，其详细解释超出了本文档的范围**。详细内容请查 **Java™ Secure Socket Extension (JSSE) Reference Guide**（教程给出的链接是 Java 6 时代的 `docs.oracle.com/javase/6/.../jsse/JSSERefGuide.html`）。
> ⇒ **本教程不教 SSL/TLS 本身**，只教「把配好的 `SSLContext` 塞进去」这一个动作。相关：**TLS**。

> [!info] 原文排版异常（如实标注）
> 本节开头 6 个单词（`HttpClient makes use of SSLConnectionSocketFactory to create SSL connections.`）在语料中被**逐词换行**拆开，属 PDF 抽取产生的排版碎片，语义完整无损。

#### 2.7.4 Hostname verification（主机名校验）（p21）

**校验的时机与对象**：**除了**在 SSL/TLS 协议层面执行的**信任校验（trust verification）**与**客户端认证（client authentication）**之外，**在连接建立之后**，HttpClient **可以可选地校验目标主机名是否与服务器 X.509 证书中存储的名字匹配**。

> [!note] 作用
> 该校验**可以为服务器信任材料的真实性提供额外保证**。
> **重要：主机名校验不要与 SSL 信任校验混淆。**（原文 `Important:` 强调）—— 前者确认「**这张证书是给这个主机的**」，后者确认「**这张证书是我信任的 CA 签的**」，二者**缺一不可**。

**`javax.net.ssl.HostnameVerifier`** 接口代表**主机名校验策略**。HttpClient 自带**两个**实现：

| 实现 | 行为 | 评价 |
|---|---|---|
| **`DefaultHostnameVerifier`** | **HttpClient 默认使用**。期望**符合 RFC 2818**：主机名必须匹配证书中指定的**任一 alternative name（subject-alt）**；**若没有 alternative names，则匹配证书 subject 中最具体的 CN**。**通配符可以出现在 CN 中，也可以出现在任一 subject-alt 中** | ✅ 生产默认 |
| **`NoopHostnameVerifier`** | **本质上把主机名校验关掉**；**接受任何 SSL 会话为有效且匹配目标主机** | ❌ **禁用校验** |

```java
SSLContext sslContext = SSLContexts.createSystemDefault();   // 用系统默认 SSLContext
SSLConnectionSocketFactory sslsf = new SSLConnectionSocketFactory(
        sslContext,
        NoopHostnameVerifier.INSTANCE);                      // ⚠️ 关掉主机名校验
```

> [!warning] 全文最高危的坑：`NoopHostnameVerifier`
> 用了它，**任何**（包括自签、过期、发给别的域名的）证书都会被接受 ⇒ **中间人攻击（MITM）大门敞开**。
> 网络上大量「解决 `SSLHandshakeException` / 证书不匹配」的所谓解决方案就是这一行。**正确做法是修证书或补信任库，不是关校验。**
> 生产代码里出现 `NoopHostnameVerifier` 应视为**安全缺陷**。相关：**TLS**。

**Public Suffix List（公共后缀列表）—— 防通配符滥用**：

- **自 4.4 版本起**，HttpClient 使用**由 Mozilla 基金会维护的 public suffix list**，以**确保 SSL 证书中的通配符不能被滥用到「具有共同顶级域的多个域名」上**（例如防止 `*.co.uk` 之类的证书匹配任意 `.co.uk` 域名）。
- HttpClient **随发行版附带一份在发布时获取的该列表副本**。
- 最新版本的列表可在 **https://publicsuffix.org/list/** （数据文件 `effective_tld_names.dat`）获取。
- **强烈建议：在本地保存一份该列表的副本，并且从其原始位置下载的频率不超过每天一次。**

```java
// 从 classpath 里加载自己维护的那份副本
PublicSuffixMatcher publicSuffixMatcher = PublicSuffixMatcherLoader.load(
    PublicSuffixMatcher.class.getResource("my-copy-effective_tld_names.dat"));
DefaultHostnameVerifier hostnameVerifier = new DefaultHostnameVerifier(publicSuffixMatcher);
```

```java
// 用 null matcher 即可「禁用」对 public suffix list 的校验
DefaultHostnameVerifier hostnameVerifier = new DefaultHostnameVerifier(null);
```

> [!tip] 运维要点
> 「**本地副本 + 每天最多拉一次**」是官方给出的明确建议 —— 因为这列表会被 Mozilla 频繁更新，若每个请求都去拉，既慢又可能被限流。

### 2.8 HttpClient proxy configuration（HttpClient 代理配置）（p22）

> [!warning] 能力边界（原文明确）
> **尽管 HttpClient 知晓复杂的路由方案和代理链（proxy chaining），但它开箱只支持简单的「直连」或「一跳代理」连接。**

**方式一：设置默认代理参数（最简单）**

```java
HttpHost proxy = new HttpHost("someproxy", 8080);          // 代理主机 + 端口
DefaultProxyRoutePlanner routePlanner = new DefaultProxyRoutePlanner(proxy);
CloseableHttpClient httpclient = HttpClients.custom()
        .setRoutePlanner(routePlanner)
        .build();
```

**方式二：使用标准 JRE 代理选择器**

```java
SystemDefaultRoutePlanner routePlanner = new SystemDefaultRoutePlanner(
        ProxySelector.getDefault());      // 跟随 JVM 的代理设置
CloseableHttpClient httpclient = HttpClients.custom()
        .setRoutePlanner(routePlanner)
        .build();
```

**方式三：自定义 `RoutePlanner`（完全掌控路由计算）**

```java
HttpRoutePlanner routePlanner = new HttpRoutePlanner() {
    public HttpRoute determineRoute(
            HttpHost target,          // 目标主机
            HttpRequest request,      // 请求
            HttpContext context) throws HttpException {
        // new HttpRoute(目标, 本机地址, 代理, 是否安全/隧道)
        return new HttpRoute(target, null,  new HttpHost("someproxy", 8080),
                "https".equalsIgnoreCase(target.getSchemeName()));  // https 就走隧道(secure=true)
    }
};
CloseableHttpClient httpclient = HttpClients.custom()
        .setRoutePlanner(routePlanner)
        .build();
```

| 方式 | 类 | 适用场景 |
|---|---|---|
| 一 | `DefaultProxyRoutePlanner` | 固定一个代理，不受环境影响（见 2.2.1） |
| 二 | `SystemDefaultRoutePlanner(ProxySelector.getDefault())` | 跟随 JVM/系统代理设置 |
| 三 | 自定义 `HttpRoutePlanner` | 需要按请求动态决定代理/是否隧道 |

> [!note] `HttpRoute` 构造参数记忆
> `new HttpRoute(target, localAddress, proxy, secure)`：
> - `proxy` 为 `null` ⇒ **直连**；
> - `secure = true` ⇒ **需要隧道/分层**（示例中即 `https` scheme）。
>
> 本例用 `"https".equalsIgnoreCase(target.getSchemeName())` 作为 `secure` 的取值 —— 这正是 2.2.2「HTTPS = 在连接上分层 TLS」的落地写法。

> [!info] 原文排版异常（如实标注）
> 本节示例代码块在 `build();` 之后多出两行孤立的 `}`（`    }` 与 `}`），是 PDF 抽取/排版残留，**不是有效 Java 代码**，照抄会编译失败。

---

## 3. HTTP state management（HTTP 状态管理）（p24）

> [!abstract] 第 3 章主线：Cookie 是怎么来的，又是怎么管的
> **背景**：HTTP **最初被设计成无状态的、面向请求/响应的协议**，**没有为跨越多个逻辑相关的请求/响应交换的有状态会话做任何特别规定**。随着 HTTP 普及，越来越多系统**把它用于从未打算支持的应用（例如电子商务应用的传输层）**，于是**状态管理支持成为必需**。
>
> **历史脉络**（理解为什么有那么多「废弃」策略）：
> 1. **Netscape**（当时 Web 客户端/服务器软件的领先开发者）基于**私有规范**实现了 HTTP 状态管理；
> 2. Netscape 后来**发布规范草案**试图标准化；
> 3. 这些努力促成了**通过 RFC 标准轨道定义的正式规范**；
> 4. **但**大量应用的状态管理**仍主要基于 Netscape 草案，与官方规范不兼容**；**所有主流浏览器厂商都感到被迫保持与这些应用的兼容性**，这**极大地加剧了标准合规性的碎片化**。
>
> ⇒ **结论**：这就是为什么 HttpClient 需要提供**一整套** `CookieSpec` 策略（3.2 有 8 个）。

### 3.1 HTTP cookies（HTTP cookie）（p24）

**定义**：HTTP cookie 是 **HTTP agent 与目标服务器之间可以交换、用以维持会话的一个 token 或一小包状态信息**。**Netscape 的工程师曾把它称为 "magic cookie"，这个名字便沿用下来。**

**三个核心接口**：

| 接口 | 角色 | 关键点 |
|---|---|---|
| **`Cookie`** | 表示**抽象的 cookie token** | 最简形式**仅是一个 name/value 对**；通常还含若干属性：**domain（对其有效的域）、path（指定该 cookie 适用的源服务器 URL 子集）、以及 cookie 有效的最大时间段** |
| **`SetCookie`** | 表示源服务器发给 HTTP agent 的 **`Set-Cookie` 响应头**，用于维持会话状态 | 服务器 → 客户端方向 |
| **`ClientCookie`** | **扩展 `Cookie`**，增加**客户端特有的功能** | 关键：**能够取回原始的 cookie 属性，完全按照源服务器所指定的那样** |

> [!warning] 为什么必须有 `ClientCookie`（原文点明的原因）
> **这对于生成 `Cookie` 头很重要** —— 因为**某些 cookie 规范要求：`Cookie` 头只有在 `Set-Cookie` 头中指定过的那些属性时才应包含它们**。
> ⇒ 如果只保留「解析后的规范化属性」，就无法还原「服务器到底发了哪些属性」，从而生成不合规的 `Cookie` 头。**这就是 `setAttribute()` 与 `setDomain()/setPath()` 并存的原因。**

```java
BasicClientCookie cookie = new BasicClientCookie("name", "value");
// Set effective domain and path attributes —— 设置【生效的】domain/path（规范化后的）
cookie.setDomain(".mycompany.com");
cookie.setPath("/");
// Set attributes exactly as sent by the server —— 设置【服务器原始发送】的属性
cookie.setAttribute(ClientCookie.PATH_ATTR, "/");
cookie.setAttribute(ClientCookie.DOMAIN_ATTR, ".mycompany.com");
```

> [!note] 两组 setter 的区别（高频考点）
> | 调用 | 作用 | 用途 |
> |---|---|---|
> | `setDomain()` / `setPath()` | 设置**生效值**（effective） | 匹配「这个 cookie 该不该发给某 URL」 |
> | `setAttribute(ClientCookie.XXX_ATTR, v)` | 记录**服务器原始下发的属性** | 生成 `Cookie` 请求头时**原样带出** |
>
> 二者**都要设**，否则可能出现「能匹配上但发出的 Cookie 头缺属性」的不合规情况。

### 3.2 Cookie specifications（Cookie 规范）（p24）

**`CookieSpec` 接口**代表一份 cookie 管理规范。一份 cookie 管理规范**应当强制**三件事：

1. **解析 `Set-Cookie` 头的规则**（rules of parsing）；
2. **对已解析 cookie 的校验规则**（rules of validation）；
3. **针对给定的 host、port 和 path of origin，格式化 `Cookie` 头的规则**（formatting）。

**HttpClient 自带的 `CookieSpec` 实现（完整对比表，重点）**：

| 策略 | 状态 | 说明 |
|---|---|---|
| **Standard strict** | ✅ 推荐 | 符合 **RFC 6265 第 4 节**定义的 **well-behaved profile** 的**语法与语义** |
| **Standard** | ✅ 推荐 | 符合 **RFC 6265 第 4 节**定义的**更宽松的 profile**，**旨在与不符合 well-behaved profile 的现有服务器互操作** |
| **Netscape draft** | ⚠️ **obsolete** | 符合 Netscape 发布的**原始草案规范**。**除非为了与遗留代码兼容而绝对必要，否则应避免使用** |
| **RFC 2965** | ⚠️ **obsolete** | 符合 RFC 2965 定义的**已废弃**状态管理规范。**请勿在新应用中使用** |
| **RFC 2109** | ⚠️ **obsolete** | 符合 RFC 2109 定义的**已废弃**规范。**请勿在新应用中使用** |
| **Browser compatibility** | ⚠️ **obsolete** | 该策略**力求紧密模仿旧版浏览器（如 Microsoft Internet Explorer、Mozilla FireFox）的（错误）行为**。**请勿在新应用中使用** |
| **Default** | ⚠️ 过渡 | **合成策略**：根据 HTTP 响应中 cookie 的属性（**如现已废弃的 version 属性**）**在 RFC 2965 / RFC 2109 / Netscape draft 之间挑选**一个实现。**将在 HttpClient 的下一个 minor 版本中被弃用，让位于 standard（RFC 6265 合规）实现** |
| **Ignore cookies** | — | **所有 cookie 都被忽略** |

> [!note] 官方给出的选型结论（原文原话）
> **强烈建议在新应用中使用 Standard 或 Standard strict 策略。**
> **废弃的规范只应出于与遗留系统兼容的目的使用。对废弃规范的支持将在 HttpClient 的下一个 major 版本中被移除。**
>
> ⇒ 复习要点：**`CookieSpecs.STANDARD` / `STANDARD_STRICT` 是唯二应当记住的**；其余 6 个知道「为什么存在/何时不得不用」即可。

> [!question] 自测：Standard 与 Standard strict 怎么选？
> - **Standard strict**：严格按 RFC 6265 的 well-behaved profile，**对不合规服务器会拒绝 cookie**；
> - **Standard**：**放宽**，优先保证与「现实中存在的大量不合规服务器」的互操作性。
> ⇒ 对接**第三方/老旧站点**先用 `STANDARD`；对接**自己可控的合规服务**可用 `STANDARD_STRICT`。相关：**Cookie策略**。

### 3.3 Choosing cookie policy（选择 cookie 策略）（p25）

> [!note] 三级配置的经典范式
> **Cookie 策略可以在 HTTP client 级别设置，并在需要时在 HTTP request 级别被覆盖。**

```java
// ① 全局（client 级）配置：默认策略
RequestConfig globalConfig = RequestConfig.custom()
        .setCookieSpec(CookieSpecs.DEFAULT)
        .build();
CloseableHttpClient httpclient = HttpClients.custom()
        .setDefaultRequestConfig(globalConfig)     // 设为客户端默认
        .build();
// ② 局部（request 级）配置：基于全局 copy 出来再覆盖
RequestConfig localConfig = RequestConfig.copy(globalConfig)
        .setCookieSpec(CookieSpecs.STANDARD_STRICT)
        .build();
HttpGet httpGet = new HttpGet("/");
httpGet.setConfig(localConfig);                    // 挂到单个请求上
```

> [!tip] `RequestConfig.copy(globalConfig)` 是必须记住的 API
> 它保证**局部配置继承全局的所有其他设置**，只覆盖想改的那一项。若改成 `RequestConfig.custom()` 从零建，则**会丢掉全局的超时、代理等设置** —— 这是非常隐蔽的坑。
>
> 呼应 1.3：另一个「配置只设一次、自动传播」的办法是**共用 `HttpContext`**；本节的 `setDefaultRequestConfig` + `RequestConfig.copy` 是**更显式的做法**。

### 3.4 Custom cookie policy（自定义 cookie 策略）（p26）

**三步走**：

1. 创建 **`CookieSpec` 接口的自定义实现**；
2. 创建一个 **`CookieSpecProvider` 实现**，用于**创建并初始化**该自定义规范的实例；
3. **把这个工厂注册到 HttpClient**。注册完成后，**自定义规范可以像标准 cookie 规范一样被激活**。

```java
PublicSuffixMatcher publicSuffixMatcher = PublicSuffixMatcherLoader.getDefault();
// 建一个 CookieSpecProvider 的注册表：名字 → Provider
Registry<CookieSpecProvider> r = RegistryBuilder.<CookieSpecProvider>create()
        .register(CookieSpecs.DEFAULT,
                new DefaultCookieSpecProvider(publicSuffixMatcher))       // 保留默认
        .register(CookieSpecs.STANDARD,
                new RFC6265CookieSpecProvider(publicSuffixMatcher))       // 保留 standard
        .register("easy", new EasySpecProvider())                          // 注册自定义 "easy"
        .build();
// 用名字激活自定义策略
RequestConfig requestConfig = RequestConfig.custom()
        .setCookieSpec("easy")
        .build();
CloseableHttpClient httpclient = HttpClients.custom()
        .setDefaultCookieSpecRegistry(r)          // 注册注册表
        .setDefaultRequestConfig(requestConfig)   // 默认就使用 "easy"
        .build();
```

> [!note] 与 2.7.2 的同构性
> 这里的模式与「socket 工厂 `Registry`」**完全同构**：`RegistryBuilder.<X>create().register(名字, 实例).build()` + `HttpClients.custom().setDefaultXxxRegistry(r)`。
> **记住这一个模式，就能套用到 HttpClient 里所有可插拔组件。**

> [!info] 注意 `PublicSuffixMatcher` 也在这里出现
> `PublicSuffixMatcherLoader.getDefault()` 用于**防止 cookie 被设置到公共后缀（如 `.com`、`.co.uk`）上**——与 2.7.4 中防止证书通配符滥用是**同一份数据、同一类风险**（超域滥用）。

### 3.5 Cookie persistence（Cookie 持久化）（p26）

**`CookieStore` 接口**：HttpClient **可以与任何实现了 `CookieStore` 接口的持久化 cookie 存储的物理表示一起工作**。

| 实现 | 说明 | 局限 |
|---|---|---|
| **`BasicCookieStore`**（默认） | 简单实现，**由 `java.util.ArrayList` 支撑** | **纯内存**；保存在 `BasicClientCookie` 对象中的 cookie **在容器对象被 GC 时丢失** |

> [!note] 官方态度：**用户可以在必要时提供更复杂的实现**（如落盘、持久化到 Redis —— 但教程**未给出**任何具体实现类，只给出接口契约）。**这是本教程的缺失点，需自行实现。**

```java
// Create a local instance of cookie store
CookieStore cookieStore = new BasicCookieStore();
// Populate cookies if needed —— 预置 cookie（例如从上次会话恢复）
BasicClientCookie cookie = new BasicClientCookie("name", "value");
cookie.setDomain(".mycompany.com");
cookie.setPath("/");
cookieStore.addCookie(cookie);
// Set the store —— 把 store 挂到客户端
CloseableHttpClient httpclient = HttpClients.custom()
        .setDefaultCookieStore(cookieStore)
        .build();
```

> [!tip] 会话保持的标准做法
> 想让「登录态」跨多次运行保留：**自己实现 `CookieStore` 做序列化**，或**至少把 `BasicCookieStore` 实例提到 client 之外长期持有**（不要随请求创建销毁）。

### 3.6 HTTP state management and execution context（HTTP 状态管理与执行上下文）（p26）

**HttpClient 在请求执行过程中会向执行上下文加入以下状态管理相关对象**：

| 属性 | 类型 | 说明 |
|---|---|---|
| **`Lookup`** | `Lookup<CookieSpecProvider>` | 表示**实际的 cookie 规范注册表**。**在 local context 中设置的该属性值优先于默认值** |
| **`CookieSpec`** | `CookieSpec` | 表示**实际使用的 cookie 规范** |
| **`CookieOrigin`** | `CookieOrigin` | 表示**源服务器的实际细节** |
| **`CookieStore`** | `CookieStore` | 表示**实际的 cookie store**。**在 local context 中设置的该属性值优先于默认值** |

**用途（三点）**：

1. **在请求执行之前**，用 local `HttpContext` **定制** HTTP 状态管理上下文；
2. **在请求执行之后**，**检查**其状态；
3. 也可以使用**独立的执行上下文**来实现 **per user（或 per thread）状态管理**。

> [!warning] 优先级规则（原文明确）
> **在 local context 中定义的 cookie 规范注册表和 cookie store，优先于在 HTTP client 级别设置的默认那些。**

```java
CloseableHttpClient httpclient = <...>
Lookup<CookieSpecProvider> cookieSpecReg = <...>
CookieStore cookieStore = <...>
HttpClientContext context = HttpClientContext.create();
context.setCookieSpecRegistry(cookieSpecReg);   // 本 context 用自己的规范注册表
context.setCookieStore(cookieStore);            // 本 context 用自己的 cookie store
HttpGet httpget = new HttpGet("http://somehost/");
CloseableHttpResponse response1 = httpclient.execute(httpget, context);
<...>
// Cookie origin details —— 执行后回看
CookieOrigin cookieOrigin = context.getCookieOrigin();
// Cookie spec used
CookieSpec cookieSpec = context.getCookieSpec();
```

> [!tip] 「per user / per thread 状态管理」的实现方式
> 给**每个用户/线程各建一个 `HttpClientContext`** 并塞入各自的 `CookieStore`。这样**同一个共享的 `HttpClient`（见 1.2.1、2.4）就能同时服务多个互不干扰的登录会话**。
> 这与 2.4「客户端共享、上下文独享」是**同一条原则在状态管理上的应用**。

---

## 4. HTTP authentication（HTTP 认证）（p28）

> [!abstract] 第 4 章主线
> HttpClient **完整支持 HTTP 标准规范定义的认证方案**，以及**若干被广泛使用的非标准认证方案**，如 **NTLM** 和 **SPNEGO**。
> 全章围绕一个模型展开：**`AuthScope`（作用域：host + port + realm + scheme）→ `CredentialsProvider`（按作用域找凭据，支持通配与就近匹配）→ `AuthScheme`（挑战-响应）→ `AuthState`/`AuthCache`（状态与缓存）**。
> 两个重量级方案（NTLM、SPNEGO/Kerberos）单独成节，核心难点都是「**有状态连接**」与「**环境配置**」。

### 4.1 User credentials（用户凭据）（p28）

任何用户认证过程都需要**一组可用于确立用户身份的凭据**。最简单形式就是 **user name / password 对**。

| 类 | 用途 | 组成 |
|---|---|---|
| **`UsernamePasswordCredentials`** | 表示**由 security principal + 明文密码**组成的一组凭据 | user / password；**对 HTTP 标准规范定义的标准认证方案足够** |
| **`NTCredentials`** | **Microsoft Windows 特定实现** | 在 user/password 之外**额外包含一组 Windows 特有属性，例如用户域名（domain）** |

```java
UsernamePasswordCredentials creds = new UsernamePasswordCredentials("user", "pwd");
System.out.println(creds.getUserPrincipal().getName());   // user
System.out.println(creds.getPassword());                  // pwd
```

`stdout >`

```
user
pwd
```

```java
// NTCredentials(用户名, 密码, 工作站名, 域名)
NTCredentials creds = new NTCredentials("user", "pwd", "workstation", "domain");
System.out.println(creds.getUserPrincipal().getName());   // DOMAIN/user
System.out.println(creds.getPassword());                  // pwd
```

`stdout >`

```
DOMAIN/user
pwd
```

> [!note] 两个关键观察
> 1. **`NTCredentials` 的 principal 名是 `DOMAIN/user`** —— 域被作为前缀拼进 principal。这是 Windows 网络的惯例。
> 2. **为什么需要 domain**：原文说明，**在 Microsoft Windows 网络中，同一个用户可以属于多个域，而每个域拥有一套不同的授权（authorizations）**。⇒ 不指定域就无法确定用哪套权限。

### 4.2 Authentication schemes（认证方案）（p28）

**`AuthScheme` 接口**代表一个**抽象的、面向挑战-响应（challenge-response）的认证方案**。

一个认证方案**应当支持以下功能**：

1. **解析并处理**目标服务器为响应「对受保护资源的请求」而发来的 **challenge**；
2. **提供已处理 challenge 的属性**：**认证方案类型及其参数**，例如**该认证方案适用的 realm**（若可用）；
3. **针对给定的凭据集与 HTTP 请求，生成 authorization 字符串**，以响应实际的 authorization challenge。

> [!warning] 认证方案可能是**有状态的**
> 原文：**请注意，认证方案可能是 stateful 的，涉及一系列 challenge-response 交换。**
> ⇒ 这直接解释了 4.5（缓存）、4.7.1（NTLM 连接持久化）为什么要强调「复用同一个 `HttpContext`」。

**HttpClient 自带的 `AuthScheme` 实现（对比表）**：

| 方案 | 性质 | 说明 |
|---|---|---|
| **Basic** | 标准 | **RFC 2617** 定义。**不安全**，因为**凭据以明文传输**。但**若与 TLS/SSL 加密结合使用，Basic 认证方案是完全够用的** |
| **Digest** | 标准 | **RFC 2617** 定义。**比 Basic 安全得多**；对**不想承担 TLS/SSL 完整传输安全开销**的应用是个好选择 |
| **NTLM** | 非标准（专有） | **Microsoft 开发的专有认证方案，针对 Windows 平台优化**。**据信比 Digest 更安全** |
| **SPNEGO** | 非标准 | **Simple and Protected GSSAPI Negotiation Mechanism**，是一个 **GSSAPI「伪机制」（pseudo mechanism）**，用于**协商若干可能的真实机制之一**。最显眼的用途是 **Microsoft 的 HTTP Negotiate 认证扩展**。可协商的子机制**包括 Active Directory 支持的 NTLM 与 Kerberos**。**目前 HttpClient 只支持 Kerberos 子机制** |
| **Kerberos** | — | Kerberos 认证实现 |

> [!note] 选型直觉
> - **有 TLS** → **Basic 足够**（明文问题被传输层解决）；
> - **没 TLS** → **Digest**；
> - **Windows 域环境** → **NTLM / SPNEGO-Kerberos**。
>
> ⚠️ **注意 SPNEGO 的当前限制**：HttpClient **只支持 Kerberos 子机制**，**不支持通过 SPNEGO 协商出 NTLM**。

### 4.3 Credentials provider（凭据提供者）（p29）

**职责**：`CredentialsProvider` 用于**维护一组用户凭据**，并**能够针对特定的认证作用域（authentication scope）产出用户凭据**。

**`AuthScope` 的四要素**：**host name + port number + realm name + authentication scheme name**。

> [!note] 通配符与就近匹配（本节核心机制）
> - 注册凭据时可以**用通配符（any host、any port、any realm、any scheme）代替具体属性值**；
> - **如果找不到直接匹配，凭据提供者应当能够找到针对该作用域的最接近匹配（closest match）。**

**默认实现**：`BasicCredentialsProvider`，**由 `java.util.HashMap` 支撑**的简单实现。HttpClient **可以与任何实现了 `CredentialsProvider` 接口的物理表示一起工作**。

```java
CredentialsProvider credsProvider = new BasicCredentialsProvider();
// 注册 1：somehost 的【任意端口】→ u1/p1
credsProvider.setCredentials(
    new AuthScope("somehost", AuthScope.ANY_PORT),
    new UsernamePasswordCredentials("u1", "p1"));
// 注册 2：somehost 的【8080】→ u2/p2（更具体）
credsProvider.setCredentials(
    new AuthScope("somehost", 8080),
    new UsernamePasswordCredentials("u2", "p2"));
// 注册 3：otherhost:8080 的【任意 realm】+【ntlm 方案】→ u3/p3
credsProvider.setCredentials(
    new AuthScope("otherhost", 8080, AuthScope.ANY_REALM, "ntlm"),
    new UsernamePasswordCredentials("u3", "p3"));

System.out.println(credsProvider.getCredentials(
    new AuthScope("somehost", 80, "realm", "basic")));     // → [principal: u1]
System.out.println(credsProvider.getCredentials(
    new AuthScope("somehost", 8080, "realm", "basic")));   // → [principal: u2]
System.out.println(credsProvider.getCredentials(
    new AuthScope("otherhost", 8080, "realm", "basic")));  // → null
System.out.println(credsProvider.getCredentials(
    new AuthScope("otherhost", 8080, null, "ntlm")));      // → [principal: u3]
```

`stdout >`

```
[principal: u1]
[principal: u2]
null
[principal: u3]
```

**四组查询逐条解释（高频考点）**：

| 查询 `AuthScope` | 结果 | 为什么 |
|---|---|---|
| `("somehost", 80, "realm", "basic")` | `u1` | 注册 1（`somehost` + `ANY_PORT`）匹配；注册 2 是 8080 不匹配；**realm/scheme 在注册 1、2 中都未限定时按通配处理** |
| `("somehost", 8080, "realm", "basic")` | `u2` | 注册 2 **更具体**（端口精确匹配 8080），**胜过**注册 1 的通配 |
| `("otherhost", 8080, "realm", "basic")` | **`null`** | 注册 3 限定了 scheme = **`ntlm`**，与查询的 **`basic`** 不匹配 ⇒ **无匹配** |
| `("otherhost", 8080, null, "ntlm")` | `u3` | 注册 3 的 scheme 精确匹配 `ntlm`，realm 为 `ANY_REALM` 故 `null` 也能匹配 |

> [!warning] 「最接近匹配」的判定维度
> 匹配发生在 **host → port → realm → scheme** 四个维度上，**具体值优先于 `ANY_*` 通配符**。
> ⇒ 实战坑：**只注册了 `ntlm` 的凭据，却用 `basic` 去查，结果是 `null`**（上面第 3 行就是这个陷阱）。不确定方案时用 `AuthScope.ANY_SCHEME` / `AuthScope.ANY` 兜底。

### 4.4 HTTP authentication and execution context（HTTP 认证与执行上下文）（p30）

**`AuthState`**：HttpClient **依赖 `AuthState` 类来跟踪认证过程状态的详细信息**。

- HttpClient 在 HTTP 请求执行过程中**创建两个 `AuthState` 实例**：一个用于 **target host 认证**，另一个用于 **proxy 认证**。
- 若目标服务器或代理**要求用户认证**，相应的 `AuthState` 实例会被填入**认证过程中使用的 `AuthScope`、`AuthScheme` 和 `Credentials`**。
- `AuthState` 可被检查，以查明：**请求了哪种认证**、**是否找到了匹配的 `AuthScheme` 实现**、**凭据提供者是否为给定认证作用域找到了用户凭据**。

**执行上下文中加入的认证相关对象（5 个，全部「local 优先于 default」）**：

| 属性 | 类型 | 说明 |
|---|---|---|
| `Lookup` | `Lookup<AuthSchemeProvider>` | 表示**实际的认证方案注册表**。**local context 中设置的值优先于默认值** |
| `CredentialsProvider` | `CredentialsProvider` | 表示**实际的凭据提供者**。**local 优先** |
| `AuthState` | `AuthState` | 表示**实际的 target 认证状态**。**local 优先** |
| `AuthState` | `AuthState` | 表示**实际的 proxy 认证状态**。**local 优先** |
| `AuthCache` | `AuthCache` | 表示**实际的认证数据缓存**。**local 优先** |

```java
CloseableHttpClient httpclient = <...>
CredentialsProvider credsProvider = <...>
Lookup<AuthSchemeProvider> authRegistry = <...>
AuthCache authCache = <...>
HttpClientContext context = HttpClientContext.create();
context.setCredentialsProvider(credsProvider);   // 注入凭据提供者
context.setAuthSchemeRegistry(authRegistry);     // 注入认证方案注册表
context.setAuthCache(authCache);                 // 注入认证缓存
HttpGet httpget = new HttpGet("http://somehost/");
CloseableHttpResponse response1 = httpclient.execute(httpget, context);
<...>
// 执行后检查状态
AuthState proxyAuthState = context.getProxyAuthState();
System.out.println("Proxy auth state: " + proxyAuthState.getState());
System.out.println("Proxy auth scheme: " + proxyAuthState.getAuthScheme());
System.out.println("Proxy auth credentials: " + proxyAuthState.getCredentials());
AuthState targetAuthState = context.getTargetAuthState();
System.out.println("Target auth state: " + targetAuthState.getState());
System.out.println("Target auth scheme: " + targetAuthState.getAuthScheme());
System.out.println("Target auth credentials: " + targetAuthState.getCredentials());
```

> [!tip] 调试认证问题的标准姿势
> 打不出 401 / 一直 401 / 凭据没生效时，就打这三行 `getState()` / `getAuthScheme()` / `getCredentials()`（**proxy 与 target 各一份**）。这是本节能直接落地的最实用技巧。

### 4.5 Caching of authentication data（认证数据缓存）（p31）

> [!note] 核心结论（原文三条）
> 1. **自 4.1 版本起**，HttpClient **自动缓存**关于**已成功认证过的主机**的信息。
> 2. **必须使用同一个执行上下文**来执行**逻辑相关**的请求，以便**缓存的认证数据能从一次请求传播到下一次**。
> 3. **一旦执行上下文离开作用域，认证数据就会丢失。**

> [!warning] 与 1.3 / 3.6 的同一条规律
> 「**相关请求共用 context**」在本教程中第三次出现：① 1.3 配置传播；② 3.6 per-user 状态管理；③ 4.5 认证数据缓存。
> ⇒ **凡是「跨请求保持的东西」，都靠复用 `HttpContext` 实现。** 这是 HttpClient 4.x 最核心的使用范式。

### 4.6 Preemptive authentication（抢占式认证）（p31）

> [!warning] 官方立场：HttpClient **开箱不支持**抢占式认证
> 原因（原文）：**如果被误用或使用不当，抢占式认证可能导致重大安全问题，例如把用户凭据以明文发送给未授权的第三方。**
> 因此，**用户应当在其特定应用环境的上下文中，自行评估抢占式认证的潜在收益与安全风险**。

**如何仍然实现它**：可以通过**预填充（prepopulating）认证数据缓存**来把 HttpClient 配置为抢占式认证。

```java
CloseableHttpClient httpclient = <...>
HttpHost targetHost = new HttpHost("localhost", 80, "http");
CredentialsProvider credsProvider = new BasicCredentialsProvider();
credsProvider.setCredentials(
        new AuthScope(targetHost.getHostName(), targetHost.getPort()),
        new UsernamePasswordCredentials("username", "password"));
// Create AuthCache instance
AuthCache authCache = new BasicAuthCache();
// Generate BASIC scheme object and add it to the local auth cache
BasicScheme basicAuth = new BasicScheme();
authCache.put(targetHost, basicAuth);     // 关键：把「已认证」的假象预置进缓存
// Add AuthCache to the execution context
HttpClientContext context = HttpClientContext.create();
context.setCredentialsProvider(credsProvider);
context.setAuthCache(authCache);
HttpGet httpget = new HttpGet("/");
for (int i = 0; i < 3; i++) {             // 3 次请求都会直接带上 Authorization
    CloseableHttpResponse response = httpclient.execute(
            targetHost, httpget, context);  // 注意：这里用的是 execute(target, request, context) 重载
    try {
        HttpEntity entity = response.getEntity();
    } finally {
        response.close();
    }
}
```

> [!note] 三步法
> 1. `new BasicAuthCache()`；
> 2. `new BasicScheme()` + `authCache.put(targetHost, basicAuth)`；
> 3. `context.setAuthCache(authCache)`。
>
> 效果：**省掉一次 401 往返**（第一个请求就带 `Authorization` 头），代价是**可能把凭据发给不该发的服务器**。

> [!warning] 安全前置条件
> 抢占式认证**只在确定对方就是要认证的服务器时**才可用（最好是 **https** 且已做主机名校验，见 2.7.4）。**明文 http + 抢占式 Basic = 明文口令直接外泄。**
> 另外本例用的是 `httpclient.execute(targetHost, httpget, context)` 这个**三参数重载**（显式传 `HttpHost`），与前面 `execute(request, context)` 的两参数重载不同 —— 前者用于**请求 URI 为相对路径**（`new HttpGet("/")`）时指定目标主机。

### 4.7 NTLM Authentication（NTLM 认证）（p32）

> [!note] 支持范围
> **自 4.1 版本起**，HttpClient **开箱提供对 NTLMv1、NTLMv2 和 NTLM2 Session 认证的完整支持**。
> 也**仍然可以继续使用外部 NTLM 引擎**，例如 Samba 项目开发的 **JCIFS** 库（作为其 Windows 互操作程序套件的一部分）。

#### 4.7.1 NTLM connection persistence（NTLM 连接持久化）（p32）

**为什么 NTLM 这么特殊**：

> **NTLM 认证方案在计算开销与性能影响方面，比标准的 Basic 和 Digest 方案昂贵得多。**
> 这**很可能是 Microsoft 选择把 NTLM 认证方案做成有状态的主要原因**。也就是说：**一旦认证完成，用户身份就与那条连接绑定，贯穿其整个生命周期。**

**由此带来的复杂性**：

| 问题 | 说明 |
|---|---|
| 状态性 | 认证后**用户身份与该连接绑定整个生命周期** |
| 复用限制 | **持久的 NTLM 连接不能被具有不同用户身份的用户复用**（原文：for the obvious reason） |
| 管理器能力 | **HttpClient 自带的标准连接管理器完全有能力管理有状态连接** |
| 使用约束 | **至关重要**：同一会话内的**逻辑相关请求必须使用同一个执行上下文**，以便让它们**知晓当前用户身份** |
| 违反后果 | 否则 HttpClient **最终会为每一个针对 NTLM 受保护资源的 HTTP 请求新建一条 HTTP 连接** |

> [!tip] 官方优化建议（很实用）
> **由于 NTLM 连接是有状态的，通常建议用一个相对廉价的方法（如 GET 或 HEAD）来触发 NTLM 认证，然后复用同一条连接去执行更昂贵的方法，尤其是那些带请求实体的（如 POST 或 PUT）。**
> ⇒ 理由：NTLM 握手很贵，**只做一次**；如果第一次就用 POST 且认证失败重来，整个大 body 要重传。

```java
CloseableHttpClient httpclient = <...>
CredentialsProvider credsProvider = new BasicCredentialsProvider();
credsProvider.setCredentials(AuthScope.ANY,          // 任意作用域都用它
        new NTCredentials("user", "pwd", "myworkstation", "microsoft.com"));  // 注意带 workstation 与 domain
HttpHost target = new HttpHost("www.microsoft.com", 80, "http");
// Make sure the same context is used to execute logically related requests
HttpClientContext context = HttpClientContext.create();
context.setCredentialsProvider(credsProvider);
// Execute a cheap method first. This will trigger NTLM authentication
HttpGet httpget = new HttpGet("/ntlm-protected/info");
CloseableHttpResponse response1 = httpclient.execute(target, httpget, context);
try {
    HttpEntity entity1 = response1.getEntity();
} finally {
    response1.close();
}
// Execute an expensive method next reusing the same context (and connection)
HttpPost httppost = new HttpPost("/ntlm-protected/form");
httppost.setEntity(new StringEntity("lots and lots of data"));
CloseableHttpResponse response2 = httpclient.execute(target, httppost, context);
try {
    HttpEntity entity2 = response2.getEntity();
} finally {
    response2.close();
}
```

> [!info] 交叉引用
> 原文在这里写「**关于有状态 HTTP 连接的详细讨论，请参阅这一节**」（`For detailed discussion on stateful HTTP connections please refer to this section.`）—— 指向**第 7.2 节 Stateful HTTP connections**（见本文第 7 章）。相关：**有状态连接**。

### 4.8 SPNEGO/Kerberos Authentication（SPNEGO/Kerberos 认证）（p33）

**SPNEGO 的设计目的**：**允许在「两端都不知道对方能使用/提供什么」的情况下对服务进行认证**。它**最常用于做 Kerberos 认证**。**它可以包装其他机制，但 HttpClient 当前版本的设计只针对 Kerberos。**

**完整的 5 步握手流程（原文逐步列出，务必能复述）**：

| 步骤 | 方向 | 内容 |
|---|---|---|
| **1** | Client → Server | **客户端（Web 浏览器）发起 HTTP GET** 请求资源 |
| **2** | Server → Client | 服务器返回 **HTTP 401**，并带一个头：**`WWW-Authenticate: Negotiate`** |
| **3** | Client → Server | 客户端**生成 `NegTokenInit`，对其进行 base64 编码**，然后**重新提交 GET，带 `Authorization: Negotiate <base64 encoding>`** |
| **4** | Server | 服务器**解码 `NegTokenInit`，提取出支持的 MechTypes**（本例中**只有 Kerberos V5**），**确认它属于预期之一**，然后**提取 MechToken（Kerberos Token）并对其进行认证**。**如果需要更多处理，会再返回一个 HTTP 401，在 `WWW-Authenticate` 头中带更多数据；客户端据此生成另一个 token 并放回 `Authorization` 头，直至完成** |
| **5** | Server → Client | **客户端认证通过后，Web 服务器应返回 HTTP 200 状态、一个最终的 `WWW-Authenticate` 头和页面内容** |

> [!info] 建议复习原书图表：第 33 页 - SPNEGO 握手步骤列表
> 一句话概括：该列表把 SPNEGO 拆成 **GET → 401/Negotiate → NegTokenInit(base64) → 服务器校验 MechType/MechToken（可能多轮 401）→ 200 + 最终 WWW-Authenticate** 五步；
> 核心结论是 **SPNEGO 本质是一个「协商外壳」，真正的身份认证由 Kerberos V5 token 完成，且握手可能是多轮的**（步骤 4 会循环）。

#### 4.8.1 SPNEGO support in HttpClient（HttpClient 中的 SPNEGO 支持）（p33）

| 要点 | 内容 |
|---|---|
| **Java 版本** | SPNEGO 认证方案**与 Sun Java 1.5 及以上兼容**；但**强烈建议使用 Java >= 1.6**，因为它**对 SPNEGO 认证的支持更完整** |
| **谁干重活** | **Sun JRE 提供了支撑类来完成几乎全部的 Kerberos 与 SPNEGO token 处理** ⇒ **大量的配置工作其实是为了 GSS 类** |
| **`SPNegoScheme` 的职责** | 一个**简单的类**，只负责 **marshal（编组）token** 以及**读写正确的头** |
| **入门方式** | **最好的入门方式是拿到 examples 里的 `KerberosHttpClient.java` 文件并尝试让它跑起来**。原文坦承：**可能会发生很多问题，但如果幸运的话它会顺利工作**，并且**它会提供一些输出用于调试** |
| **Windows 凭据** | **在 Windows 中，它默认会使用已登录用户的凭据**；可以用 **`kinit`** 覆盖，例如 **`$JAVA_HOME\bin\kinit testuser@AD.EXAMPLE.NET`**，这**对测试和调试问题非常有帮助**。**删除 kinit 创建的缓存文件即可回退到 Windows Kerberos 缓存** |
| **最常见的坑** | **务必在 `krb5.conf` 文件中列出 `domain_realms`** —— 原文称这是 **a major source of problems（问题的主要来源）** |

> [!warning] 官方自嘲式提醒
> 原文对 SPNEGO 的调试难度有直白描述：「**可能会发生很多问题，但如果幸运的话它会工作得没什么大问题**」。
> ⇒ 这不是可以轻视的方案：**环境（JRE、krb5.conf、login.conf、Windows 注册表）任一处不对都会失败**，且错误信息通常不明确。

#### 4.8.2 GSS/Java Kerberos Setup（GSS/Java Kerberos 设置）（p33）

- 本段文档**假设你使用 Windows**，但**其中很多信息也适用于 Unix**。
- **`org.ietf.jgss` 类有大量可能的配置参数，主要在 `krb5.conf` / `krb5.ini` 文件中**。
- 更多关于格式的信息：**http://web.mit.edu/kerberos/krb5-1.4/krb5-1.4.1/doc/krb5-admin/krb5.conf.html**

> [!note] 结论
> **Kerberos 的配置不在 HttpClient 里，而在 JRE 的 GSS/JAAS 层**。HttpClient 只是把 `SPNegoScheme` 接上去。这是排查时最需要先建立的认知。

#### 4.8.3 login.conf file（login.conf 文件）（p34）

- 以下配置是一个**在 Windows XP 上针对 IIS 和 JBoss Negotiation 模块都能工作的基本设置**。
- **系统属性 `java.security.auth.login.config`** 可用来**指向 `login.conf` 文件**。

```java
com.sun.security.jgss.login {
  com.sun.security.auth.module.Krb5LoginModule required client=TRUE useTicketCache=true;
};
com.sun.security.jgss.initiate {
  com.sun.security.auth.module.Krb5LoginModule required client=TRUE useTicketCache=true;
};
com.sun.security.jgss.accept {
  com.sun.security.auth.module.Krb5LoginModule required client=TRUE useTicketCache=true;
};
```

> [!note] 三个 JAAS 入口
> | 入口 | 用途 |
> |---|---|
> | `com.sun.security.jgss.login` | 登录 |
> | `com.sun.security.jgss.initiate` | **发起方（客户端）** |
> | `com.sun.security.jgss.accept` | **接受方（服务端）** |
>
> 三者都配置 `Krb5LoginModule required client=TRUE useTicketCache=true`。
> 注意：本教程**未解释这三个入口各自的必需性**（客户端应用通常只需要 `initiate`），**照抄三份是最省事的做法**。

> [!question] 自测：`useTicketCache=true` 是什么意思？
> 表示**使用已有的 Kerberos 票据缓存**（而不是要求输入密码）。这也是 4.8.1 中「Windows 默认使用已登录凭据 + `kinit` 可覆盖」能生效的前提。

#### 4.8.4 krb5.conf / krb5.ini file（krb5.conf / krb5.ini 文件）（p34）

- **如果未指定，将使用系统默认值**。
- 需要覆盖时，设置**系统属性 `java.security.krb5.conf`** 指向自定义的 `krb5.conf` 文件。

```ini
[libdefaults]
    default_realm = AD.EXAMPLE.NET
    udp_preference_limit = 1
[realms]
    AD.EXAMPLE.NET = {
        kdc = KDC.AD.EXAMPLE.NET
    }
[domain_realms]
.ad.example.net=AD.EXAMPLE.NET
ad.example.net=AD.EXAMPLE.NET
```

| 配置项 | 值 | 含义 |
|---|---|---|
| `default_realm` | `AD.EXAMPLE.NET` | 默认 Kerberos realm |
| `udp_preference_limit` | `1` | **设为 1 表示强制使用 TCP 而非 UDP**（Kerberos 大数据包在 UDP 上会被截断，这是经典问题） |
| `[realms] AD.EXAMPLE.NET → kdc` | `KDC.AD.EXAMPLE.NET` | 该 realm 的 KDC 主机 |
| `[domain_realms]` | `.ad.example.net=AD.EXAMPLE.NET`、`ad.example.net=AD.EXAMPLE.NET` | **域名 → realm 的映射**（**带点前缀与不带点各写一份**） |

> [!warning] `[domain_realms]` 是头号故障源
> 4.8.1 已明确说「**务必在 krb5.conf 中列出 domain_realms，这是问题的主要来源**」。
> 上面的示例**同时给出了 `.ad.example.net` 和 `ad.example.net` 两条**（一条带前导点、一条不带）—— 这是为了保证子域与域名本身都能映射到 realm，**照抄这个模式**。
>
> ⚠️ 注意：示例的 `default_realm` 是 `AD.EXAMPLE.NET`（**大写**），而 `[domain_realms]` 的左侧是**小写** `ad.example.net`。**Kerberos realm 惯例用大写，DNS 域名用小写**，这是有意为之，不是笔误。

#### 4.8.5 Windows Specific configuration（Windows 特有配置）（p34）

**两项必做配置**：

1. **系统属性 `javax.security.auth.useSubjectCredsOnly` 必须设置为 `false`** —— 以**允许 Windows 使用当前用户的票据**；
2. **Windows 注册表项 `allowtgtsessionkey` 必须添加并正确设置**，以**允许在 Kerberos Ticket-Granting Ticket（TGT）中发送会话密钥**。

**Windows Server 2003 与 Windows 2000 SP4 上的注册表设置**：

```
HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\Lsa\Kerberos\Parameters
Value Name: allowtgtsessionkey
Value Type: REG_DWORD
Value: 0x01
```

**Windows XP SP2 上的注册表设置位置**：

```
HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\Lsa\Kerberos\
Value Name: allowtgtsessionkey
Value Type: REG_DWORD
Value: 0x01
```

> [!warning] 两个 Windows 版本的路径不同（易错）
> | 系统 | 注册表路径 |
> |---|---|
> | **Windows Server 2003 / Windows 2000 SP4** | `...\Control\Lsa\Kerberos\`**`Parameters`** |
> | **Windows XP SP2** | `...\Control\Lsa\Kerberos\`（**没有 `Parameters` 子项**） |
>
> 值名 `allowtgtsessionkey`、类型 `REG_DWORD`、值 `0x01` **两处相同**。

> [!info] 原文排版异常（如实标注）
> 4.8.5 开头一句在语料中被**逐词换行**拆开（`To allow Windows to use the current user's tickets, ...`），属 PDF 抽取碎片，语义完整。

---

## 5. Fluent API（流畅 API）（p36）

> [!abstract] 第 5 章主线
> **自 4.2 版本起**，HttpClient 附带一个**基于 fluent interface（流畅接口）概念的易用门面 API**。
> 取舍很明确：**只暴露 HttpClient 最基础的功能**，面向**不需要 HttpClient 全部灵活性的简单用例**；作为交换，**它把用户从连接管理与资源释放中解放出来**。

### 5.1 Easy to use facade API（易用的门面 API）（p36）

**三个典型用法（原样保留）**：

```java
// ① 执行一个带超时设置的 GET，并把响应内容作为 String 返回
Request.Get("http://somehost/")
        .connectTimeout(1000)              // 连接超时 1000ms
        .socketTimeout(1000)               // socket 超时 1000ms
        .execute().returnContent().asString();

// ② 执行一个带 'expect-continue' 握手的 POST，使用 HTTP/1.1，
//    请求体是 String，响应内容作为 byte 数组返回
Request.Post("http://somehost/do-stuff")
        .useExpectContinue()               // 开启 Expect: 100-continue 握手
        .version(HttpVersion.HTTP_1_1)     // 显式指定协议版本
        .bodyString("Important stuff", ContentType.DEFAULT_TEXT)
        .execute().returnContent().asBytes();

// ③ 执行一个带自定义头、经由代理的 POST，请求体是 HTML 表单，
//    并把结果保存到文件
Request.Post("http://somehost/some-form")
        .addHeader("X-Custom-header", "stuff")
        .viaProxy(new HttpHost("myproxy", 8080))
        .bodyForm(Form.form().add("username", "vip").add("password", "secret").build())
        .execute().saveContent(new File("result.dump"));
```

| 链式方法 | 作用 | 对应底层概念 |
|---|---|---|
| `connectTimeout(ms)` / `socketTimeout(ms)` | 两个超时 | `RequestConfig.setConnectTimeout/setSocketTimeout`（见 1.3） |
| `useExpectContinue()` | `Expect: 100-continue` 握手 | 大 body 先探路，避免白传 |
| `version(HttpVersion.HTTP_1_1)` | 指定协议版本 | — |
| `bodyString(String, ContentType)` | String 请求体 | `StringEntity`（见 1.1.7） |
| `bodyForm(Form)` | 表单请求体 | `UrlEncodedFormEntity`（见 1.1.7.1） |
| `addHeader(k, v)` | 自定义请求头 | — |
| `viaProxy(HttpHost)` | 走代理 | `DefaultProxyRoutePlanner`（见 2.8） |
| `execute().returnContent().asString()/asBytes()` | 取回内容 | `EntityUtils`（见 1.1.6） |
| `execute().saveContent(File)` | 直接落盘 | 流式写出（避免整体进内存） |

**用 `Executor` 直接执行（带安全上下文、认证可复用）**：

> 也可以**直接使用 `Executor`**，以便**在特定安全上下文中执行请求，从而使认证细节被缓存并复用于后续请求**。

```java
Executor executor = Executor.newInstance()
        .auth(new HttpHost("somehost"), "username", "password")        // 目标主机认证
        .auth(new HttpHost("myproxy", 8080), "username", "password")   // 代理认证
        .authPreemptive(new HttpHost("myproxy", 8080));                // 对代理做抢占式认证
executor.execute(Request.Get("http://somehost/"))
        .returnContent().asString();
executor.execute(Request.Post("http://somehost/do-stuff")
        .useExpectContinue()
        .bodyString("Important stuff", ContentType.DEFAULT_TEXT))
        .returnContent().asString();
```

> [!note] 对比第 4 章
> Fluent API 把 4.3（`CredentialsProvider`/`AuthScope`）和 4.6（抢占式认证）**压缩成了一行 `.auth(host, user, pwd)` / `.authPreemptive(host)`**。
> 代价：**失去了按 realm/scheme 精细匹配凭据的能力**（4.3 的四维作用域模型在 fluent API 里不可见）。
> ⇒ **选型**：简单脚本/一次性调用用 Fluent；需要精细控制（连接池、重试、拦截器、Cookie 策略）**必须回到 `HttpClients.custom()`**（第 1–4 章）。

#### 5.1.1 Response handling（响应处理）（p37）

> [!warning] Fluent API 的隐性代价（原文明确）
> 流畅门面 API 通常**把用户从连接管理与资源释放中解放出来**。但**在大多数情况下，这是以「必须把响应报文的内容缓冲在内存中」为代价的**。
> ⇒ **强烈建议使用 `ResponseHandler`** 来处理 HTTP 响应，**以避免不得不把内容缓冲到内存中**。相关：**响应处理**。

```java
Document result = Request.Get("http://somehost/content")
        .execute().handleResponse(new ResponseHandler<Document>() {
    public Document handleResponse(final HttpResponse response) throws IOException {
        StatusLine statusLine = response.getStatusLine();
        HttpEntity entity = response.getEntity();
        if (statusLine.getStatusCode() >= 300) {              // 非 2xx → 抛异常
            throw new HttpResponseException(
                    statusLine.getStatusCode(),
                    statusLine.getReasonPhrase());
        }
        if (entity == null) {                                 // 无实体 → 协议异常
            throw new ClientProtocolException("Response contains no content");
        }
        DocumentBuilderFactory dbfac = DocumentBuilderFactory.newInstance();
        try {
            DocumentBuilder docBuilder = dbfac.newDocumentBuilder();
            ContentType contentType = ContentType.getOrDefault(entity);   // 无 Content-Type 时兜底
            if (!contentType.equals(ContentType.APPLICATION_XML)) {        // 校验期望的内容类型
                throw new ClientProtocolException("Unexpected content type:" +
                    contentType);
            }
            String charset = contentType.getCharset();
            if (charset == null) {
                charset = HTTP.DEFAULT_CONTENT_CHARSET;                    // 字符集兜底（ISO-8859-1）
            }
            // 直接把 entity 的流交给 XML 解析器 —— 不整体读进内存
            return docBuilder.parse(entity.getContent(), charset);
        } catch (ParserConfigurationException ex) {
            throw new IllegalStateException(ex);                           // 解析器配置失败 → 非受检异常
        } catch (SAXException ex) {
            throw new ClientProtocolException("Malformed XML document", ex);// XML 格式错误 → 协议异常
        }
    }
    });
```

> [!tip] 与 1.1.8 对比：多出来的两个最佳实践
> 1. **内容类型白名单校验**：`if (!contentType.equals(ContentType.APPLICATION_XML)) throw ...` —— 防止把错误页/HTML 当成 XML 解析；
> 2. **字符集兜底**：`charset == null` 时用 **`HTTP.DEFAULT_CONTENT_CHARSET`**（1.1.8 的 Gson 示例没做这步）。
>
> 其余三招与 1.1.8 完全一致：**`>= 300` 抛 `HttpResponseException`**、**`entity == null` 抛 `ClientProtocolException`**、**把 `entity.getContent()` 直接交给解析器流式处理**。

---

## 6. HTTP Caching（HTTP 缓存）（p38）

> [!abstract] 第 6 章主线
> **HttpClient Cache 是一个 HTTP/1.1 合规的缓存层**，相当于**浏览器缓存的 Java 版**。
> 三个设计要点：**责任链模式**（可作为非缓存实现的 **drop-in 替代品**）、**语义透明**（不改变请求-响应的含义）、**只是流水线上的一个附加组件**（**不是** HttpClient 的另一种实现）。
> 落地三件事：`CacheConfig` 配置、`HttpCacheContext` + `CacheResponseStatus` 观测、**存储后端**选型。

### 6.1 General Concepts（通用概念）（p38）

| 要点 | 内容 |
|---|---|
| **定位** | 提供 **HTTP/1.1 合规的缓存层**，供 HttpClient 使用 —— **浏览器缓存的 Java 等价物** |
| **设计模式** | 实现**遵循责任链（Chain of Responsibility）设计模式**；**缓存版 HttpClient 实现可以作为默认非缓存实现的 drop-in（直接替换）** |
| **命中效果** | **可以完全由缓存满足的请求不会产生真正的源站（origin）请求** |
| **陈旧条目校验** | **陈旧的缓存条目会在可能的情况下自动与源站校验**，使用**条件 GET** 以及 **`If-Modified-Since` 和/或 `If-None-Match` 请求头** |
| **语义透明** | **HTTP/1.1 缓存在总体上被设计为语义透明的**：即**缓存不应改变客户端与服务器之间请求-响应交换的含义**。因此，**把一个缓存 HttpClient 放进现有的合规 client-server 关系中应当是安全的** |
| **代理兼容性** | 尽管**从 HTTP 协议角度看缓存模块属于客户端的一部分**，但**实现力求满足对「透明缓存代理」所提出的要求** |
| **RFC 5861** | 缓存 HttpClient **还支持 RFC 5861 规定的 `Cache-Control` 扩展**：**`stale-if-error` 和 `stale-while-revalidate`** |

**缓存 HttpClient 执行请求时的流程（6 步）**：

| # | 步骤 |
|---|---|
| 1 | **检查请求是否符合 HTTP 1.1 协议的基本要求**，并**尝试纠正**该请求 |
| 2 | **清除（flush）所有会被本请求失效的缓存条目** |
| 3 | **判断当前请求是否可由缓存服务**。若否，**直接把请求透传给源站服务器**并**返回响应**（若合适则顺便缓存它） |
| 4 | 若**是可缓存服务的请求**，则**尝试从缓存中读取**。若**不在缓存中**，则**调用源站服务器**并**在合适时缓存该响应** |
| 5 | 若**缓存的响应适合作为响应返回**，则**构造一个包含 `ByteArrayEntity` 的 `BasicHttpResponse` 并返回**；否则，**尝试针对源站服务器重新校验该缓存条目** |
| 6 | 若**缓存的响应无法被重新校验**，则**调用源站服务器**并**在合适时缓存该响应** |

**缓存 HttpClient 收到响应时的流程（4 步）**：

| # | 步骤 |
|---|---|
| 1 | **检查响应的协议合规性** |
| 2 | **判断该响应是否可缓存** |
| 3 | 若**可缓存**，则**尝试读取至配置所允许的最大尺寸**，并**存入缓存** |
| 4 | 若**响应对缓存而言过大**，则**重建这个已被部分消费的响应**，并**直接返回它，不做缓存** |

> [!note] 关键结论（原文 `It is important to note`）
> **缓存 HttpClient 本身并不是 HttpClient 的另一种实现**，而是**通过把自己作为一个附加处理组件插入到请求执行流水线中来工作的**。
> ⇒ 这正是 1.2 所说「`HttpClient` 接口不施加具体细节，便于用响应内容缓存来**装饰**」的兑现。

> [!info] 建议复习原书图表：第 38–39 页 - 请求/响应两段流程
> 一句话概括：**请求侧**是「合规检查 → 清失效 → 能否命中 → 读缓存/回源 → 命中则造 `BasicHttpResponse`，否则回源校验 → 校验失败再回源」；**响应侧**是「合规检查 → 可否缓存 → 超限截断 → 过大则重建并直接返回不缓存」；
> 核心结论是 **「过大响应」不会半截入缓存，而是被完整重建后直接透传** —— 这保证了缓存不会因为 `maxObjectSize` 而产生残缺条目。

### 6.2 RFC-2616 Compliance（RFC-2616 合规性）（p39）

> [!note] 官方声明
> **我们相信 HttpClient Cache 是无条件符合 RFC-2616 的**。
> 即：**凡是规范对 HTTP 缓存指出 `MUST`、`MUST NOT`、`SHOULD` 或 `SHOULD NOT` 的地方，缓存层都力求以满足这些要求的方式行事。**
> ⇒ 这意味着：**当你把它 drop-in 进去时，缓存模块不会产生不正确的行为。**

> [!tip] 措辞值得注意
> 原文用的是 **「We believe」（我们相信）** 而非断言，且只承诺「**attempts to behave**」。这是**负责任的措辞**，不代表有形式化验证过的合规证明。

### 6.3 Example Usage（用法示例）（p39）

示例配置：**最多存储 1000 个缓存对象，每个对象的 body 最大 8192 字节**。

> [!warning] 数字仅为示例
> 原文明确：**这里选取的数字仅用于举例，并非规定性的，也不应被视为推荐值。**

```java
CacheConfig cacheConfig = CacheConfig.custom()
        .setMaxCacheEntries(1000)      // 最多 1000 条缓存条目
        .setMaxObjectSize(8192)        // 单条响应 body 最大 8192 字节
        .build();
RequestConfig requestConfig = RequestConfig.custom()
        .setConnectTimeout(30000)      // 连接超时 30 秒
        .setSocketTimeout(30000)       // socket 超时 30 秒
        .build();
// 注意：用的是 CachingHttpClients（复数 Clients），不是 HttpClients
CloseableHttpClient cachingClient = CachingHttpClients.custom()
        .setCacheConfig(cacheConfig)
        .setDefaultRequestConfig(requestConfig)
        .build();
HttpCacheContext context = HttpCacheContext.create();     // 缓存专用 context
HttpGet httpget = new HttpGet("http://www.mydomain.com/content/");
CloseableHttpResponse response = cachingClient.execute(httpget, context);
try {
    CacheResponseStatus responseStatus = context.getCacheResponseStatus();  // 取缓存状态
    switch (responseStatus) {
        case CACHE_HIT:
            System.out.println("A response was generated from the cache with " +
                    "no requests sent upstream");     // 纯缓存命中，未发上游请求
            break;
        case CACHE_MODULE_RESPONSE:
            System.out.println("The response was generated directly by the " +
                    "caching module");                // 由缓存模块自己生成（如 410/504 等）
            break;
        case CACHE_MISS:
            System.out.println("The response came from an upstream server"); // 缓存未命中，来自上游
            break;
        case VALIDATED:
            System.out.println("The response was generated from the cache " +
                    "after validating the entry with the origin server");    // 与源站校验后由缓存生成
            break;
    }
} finally {
    response.close();
}
```

**`CacheResponseStatus` 四种状态（必背）**：

| 状态 | 含义 | 是否发上游请求 |
|---|---|---|
| **`CACHE_HIT`** | 响应**由缓存生成**，**没有发送任何上游请求** | ❌ 否 |
| **`CACHE_MODULE_RESPONSE`** | 响应**由缓存模块直接生成** | ❌ 否 |
| **`CACHE_MISS`** | 响应**来自上游服务器** | ✅ 是 |
| **`VALIDATED`** | 响应**在与源站校验该条目之后由缓存生成** | ✅ 是（条件 GET） |

> [!question] 自测：`CACHE_HIT` 与 `VALIDATED` 的区别？
> - `CACHE_HIT`：缓存条目**足够新鲜**，直接使用；
> - `VALIDATED`：缓存条目已**陈旧**，但通过 `If-Modified-Since` / `If-None-Match` 条件 GET 校验后仍有效（或已被更新）。**两者都由缓存出响应，但后者多了一次（轻量的）网络往返。**

### 6.4 Configuration（配置）（p39）

> [!note] 继承关系
> **缓存 HttpClient 继承了默认非缓存实现的全部配置选项与参数**（这包括**超时**和**连接池大小**这类设置）。
> ⇒ 即：**`RequestConfig`、`PoolingHttpClientConnectionManager` 等第 1–2 章的东西在缓存版里照样生效。**

**`CacheConfig` 可定制的四个方面**：

| 方面 | 说明 |
|---|---|
| **① Cache size（缓存大小）** | 若**后端存储支持**这些限制，可以指定**最大缓存条目数**，以及**最大可缓存响应 body 尺寸** |
| **② Public/private caching（公共/私有缓存）** | **默认情况下，缓存模块把自己视为共享（public）缓存**，因此**不会**缓存：① **对带 `Authorization` 头的请求的响应**；② **被标记为 `Cache-Control: private` 的响应**。**如果该缓存只会被一个逻辑「用户」使用**（行为类似浏览器缓存），则应**关闭 shared cache 设置** |
| **③ Heuristic caching（启发式缓存）** | 按 RFC2616，**即使源站没有设置显式 cache control 头，缓存也 `MAY` 缓存某些条目**。**此行为默认是关闭的**；若源站不设正确的头、但你仍想缓存，可以打开。**开启后需指定：一个默认的新鲜期（default freshness lifetime）和/或「自资源上次修改以来时间的一个比例（fraction）」**。详见 HTTP/1.1 RFC 的 **13.2.2 和 13.2.4 节** |
| **④ Background validation（后台校验）** | 缓存模块支持 **RFC5861 的 `stale-while-revalidate` 指令**，它允许**某些缓存条目的重新校验在后台进行**。可调整：**后台工作线程的最小/最大数量**、**它们被回收前的最大空闲时间**，以及**当 worker 不足以跟上需求时用于重新校验的队列大小** |

> [!warning] 默认「共享缓存」是最容易踩的坑
> 默认 `shared cache = true` ⇒ **带 `Authorization` 头的请求响应不会被缓存**。
> 如果你的场景是「**单用户客户端**（像浏览器那样）」，**必须关掉 shared cache**，否则**几乎所有需要登录的接口都缓存不下来**，你会误以为缓存没生效。
> 反之，如果真是**多用户共享的代理式缓存**，**务必保持开启** —— 否则会**把一个用户的私有响应发给另一个用户**（严重安全问题）。

### 6.5 Storage Backends（存储后端）（p40）

| 后端 | 特点 |
|---|---|
| **默认（内存）** | 把缓存条目与响应 body 存在**应用所在 JVM 的内存中**。**性能高**，但可能不合适：① **有大小限制**；② **缓存条目是短暂的（ephemeral），无法在应用重启后存活** |
| **EhCache** | 当前发布版**支持**，**允许把缓存条目溢出（spill）到磁盘** |
| **memcached** | 当前发布版**支持**，**允许把缓存条目存到外部进程** |
| **自定义 `HttpCacheStorage`** | 若上述都不合适，**可以实现 `HttpCacheStorage` 接口并在构造时提供给缓存 HttpClient**。此时**缓存条目按你的方案存储，但你可以复用围绕 HTTP/1.1 合规与缓存处理的全部逻辑** |

> [!note] 自定义存储后端的实现门槛
> 原文：**一般而言，任何支持 key/value 存储（类似 Java `Map` 接口）并具备「应用原子更新」能力的东西，都应该可以用来实现 `HttpCacheStorage`。**
> ⇒ 两个必要条件：**① KV 语义；② 原子更新**（否则并发下缓存条目会损坏）。

> [!tip] 多级缓存（原文给出的进阶玩法）
> **再花点功夫，完全可以搭建一个多级（multi-tier）缓存层次结构**：例如**把一个内存版缓存 HttpClient 包裹在一个把条目存到磁盘或远端 memcached 的缓存 HttpClient 之外** —— 遵循**类似于虚拟内存、CPU 的 L1/L2 缓存**的模式。
> ⇒ 即：**L1（内存）→ L2（磁盘/memcached）→ 源站**。

---

## 7. Advanced topics（高级主题）（p41）

> [!abstract] 第 7 章主线
> 三个「不到万不得已不碰」的主题：
> 1. **7.1 自定义客户端连接** —— 接管**报文在线路上的传输方式**（对付非标准/不合规行为，如爬虫要吞下畸形响应头）；
> 2. **7.2 有状态 HTTP 连接** —— 连接被绑定了**用户身份/安全上下文**，**不能被别人复用**（NTLM、客户端证书 SSL）；
> 3. **7.3 `FutureRequestExecutionService`** —— 把请求当 `Future` 用的**并发批量执行 + 超时 + 取消 + 指标**。

### 7.1 Custom client connections（自定义客户端连接）（p41）

**动机**：在某些情况下，**可能需要定制 HTTP 报文在线路上传输的方式，其程度超出使用 HTTP 参数所能达到的范围**，以便**能够处理非标准的、不合规的行为**。

> [!note] 典型场景（原文举例）
> **对于 web crawler（网络爬虫），可能需要强制 HttpClient 接受畸形的响应头（malformed response heads），以便抢救（salvage）出报文的内容。**

**三步接入流程**：

**第 1 步：提供自定义的 `LineParser` / `LineFormatter` 接口实现**，按需实现报文解析/格式化逻辑。

```java
// 继承 BasicLineParser，只覆写 parseHeader：解析失败时不再抛异常，而是「抢救」出一个头
class MyLineParser extends BasicLineParser {
    @Override
    public Header parseHeader(
            CharArrayBuffer buffer) throws ParseException {
        try {
            return super.parseHeader(buffer);
        } catch (ParseException ex) {
            // Suppress ParseException exception —— 吞掉解析异常
            return new BasicHeader(buffer.toString(), null); // 整个缓冲区当 header 名，值为 null
        }
    }
}
```

**第 2 步：提供自定义的 `HttpConnectionFactory` 实现**，按需**替换默认的 request writer 和/或 response parser**。

```java
HttpConnectionFactory<HttpRoute, ManagedHttpClientConnection> connFactory =
        new ManagedHttpClientConnectionFactory(
            new DefaultHttpRequestWriterFactory(),      // 请求写出器：用默认的
            new DefaultHttpResponseParserFactory(
                    new MyLineParser(),                  // 响应解析器：换成自定义的 LineParser
                    new DefaultHttpResponseFactory()));
```

**第 3 步：配置 HttpClient 使用该自定义连接工厂**。

```java
PoolingHttpClientConnectionManager cm = new PoolingHttpClientConnectionManager(
    connFactory);                                        // 把工厂交给池化连接管理器
CloseableHttpClient httpclient = HttpClients.custom()
        .setConnectionManager(cm)
        .build();
```

> [!warning] 安全/正确性代价
> 上例的 `MyLineParser` **把任何解析失败的行都变成一个值为 `null` 的 header** —— 这**确实能抢救内容**，但也意味着**非法头部会被静默接受**。
> ⇒ 只在**明确知道自己在对付不合规站点**（爬虫、灰度兼容）时才这么做；**对接自己可控的服务绝不要开**。

> [!tip] 与 2.7.2 的关系
> 2.7.2 定制的是 **socket 层**（`Registry<ConnectionSocketFactory>`）；本节定制的是**报文编解码层**（`HttpConnectionFactory` + `LineParser`）。**两者都通过 `PoolingHttpClientConnectionManager` 的构造参数注入** —— 记住这个统一入口。

### 7.2 Stateful HTTP connections（有状态 HTTP 连接）（p41）

**规范假设 vs 现实**：

| | 内容 |
|---|---|
| **HTTP 规范假设** | **会话状态信息总是以 HTTP cookie 的形式内嵌在 HTTP 报文中**，因此**HTTP 连接总是无状态的** |
| **现实** | **这个假设并不总是成立**。存在一些情况：**HTTP 连接是带着特定用户身份、或在特定安全上下文中被创建的**，因此**不能与其他用户共享，且只能被同一用户复用** |

**两个典型例子**：**NTLM 认证过的连接**、**启用了客户端证书认证的 SSL 连接**。

> [!note] 呼应关系
> 这正是 4.7.1（NTLM 连接持久化）所指的「详细讨论」。相关：**有状态连接**。

#### 7.2.1 User token handler（用户令牌处理器）（p42）

**`UserTokenHandler` 接口的作用**：HttpClient **依赖它来判断给定的执行上下文是否是「用户特定的」（user specific）**。

**契约**：

| 情形 | 返回的 token 对象 |
|---|---|
| 上下文**是用户特定的** | 应**唯一标识当前用户** |
| 上下文**不包含任何特定于当前用户的资源或细节** | 应为 **`null`** |

**用途**：**user token 用于确保用户特定的资源不会被其他用户共享或复用。**

**默认实现**：

- `UserTokenHandler` 接口的**默认实现**使用 **`Principal` 类的一个实例**来表示 HTTP 连接的状态对象（**前提是该实例能从给定执行上下文中获得**）。
- **`DefaultUserTokenHandler` 会使用「基于连接的认证方案（如 NTLM）」的用户 principal，或者「开启了客户端认证的 SSL 会话」的 principal**。
- **若两者都不可用，则返回 `null` token。**

```java
CloseableHttpClient httpclient = HttpClients.createDefault();
HttpClientContext context = HttpClientContext.create();
HttpGet httpget = new HttpGet("http://localhost:8080/");
CloseableHttpResponse response = httpclient.execute(httpget, context);
try {
    Principal principal = context.getUserToken(Principal.class);  // 取用户令牌
    System.out.println(principal);
} finally {
    response.close();
}
```

**自定义实现**（默认不满足需求时）：

```java
UserTokenHandler userTokenHandler = new UserTokenHandler() {
    public Object getUserToken(HttpContext context) {
        return context.getAttribute("my-token");    // 从 context 里取自己的标识
    }
};
CloseableHttpClient httpclient = HttpClients.custom()
        .setUserTokenHandler(userTokenHandler)
        .build();
```

> [!note] token 的相等性就是「是否同一用户」的判据
> 连接池在**归还/租借**时用 user token 判断「这条有状态连接能不能给你」。因此 **`getUserToken()` 返回的对象必须正确实现 `equals()`/`hashCode()`** —— 用自定义对象时别漏了这一点。

#### 7.2.2 Persistent stateful connections（持久化有状态连接）（p42）

> [!warning] 复用条件（原文核心结论）
> **请注意：一条承载着状态对象的持久连接，只有在执行请求时「同一个状态对象被绑定到执行上下文」的情况下才能被复用。**
> ⇒ 因此**非常重要**：**要么**同一用户的后续 HTTP 请求**复用同一个 context**，**要么**在请求执行之前**把 user token 绑定到 context**。

```java
CloseableHttpClient httpclient = HttpClients.createDefault();
HttpClientContext context1 = HttpClientContext.create();
HttpGet httpget1 = new HttpGet("http://localhost:8080/");
CloseableHttpResponse response1 = httpclient.execute(httpget1, context1);
try {
    HttpEntity entity1 = response1.getEntity();
} finally {
    response1.close();
}
// 从第一个 context 里取出 user token（Principal）
Principal principal = context1.getUserToken(Principal.class);
// 新建第二个 context，但把同一个 token 绑进去 ⇒ 可以复用那条有状态连接
HttpClientContext context2 = HttpClientContext.create();
context2.setUserToken(principal);
HttpGet httpget2 = new HttpGet("http://localhost:8080/");
CloseableHttpResponse response2 = httpclient.execute(httpget2, context2);
try {
    HttpEntity entity2 = response2.getEntity();
} finally {
    response2.close();
}
```

| 方案 | 做法 | 适用 |
|---|---|---|
| **A：复用同一 context** | 多次 `execute` 传同一个 `HttpClientContext` | 同一用户的一次会话（**最常用**；见 1.3、4.5、4.7.1） |
| **B：绑定 user token** | 新 context + `setUserToken(principal)` | 跨 context / 跨会话但**同一用户**（如把 token 持久化后再恢复） |

> [!question] 自测：NTLM 场景下忘了传同一个 context 会怎样？
> 4.7.1 已给出答案：HttpClient **会为每一个针对 NTLM 受保护资源的 HTTP 请求新建一条 HTTP 连接** ⇒ **每次都重新做一遍昂贵的 NTLM 握手**，性能灾难且可能触发服务器限流。

### 7.3 Using the FutureRequestExecutionService（使用 FutureRequestExecutionService）（p43）

**用途**：使用它**可以调度 HTTP 调用，并把响应当作一个 `Future` 来对待**。

**适用场景与优势**：

- 场景：**例如调用 web service 多次**时很有用。
- 优势有三：① **可以用多个线程并发调度请求**；② **可以给任务设置超时**；③ **可以在响应不再需要时取消它们**。

**内部机制**：`FutureRequestExecutionService` **用一个 `HttpRequestFutureTask` 来包装请求**，该类**继承自 `FutureTask`**。这个类**允许你取消任务，以及跟踪各种指标（metrics），例如请求耗时**。

#### 7.3.1 Creating the FutureRequestExecutionService（创建）（p43）

- 构造函数接受**任意一个已有的 `httpClient` 实例**和**一个 `ExecutorService` 实例**。
- **配置二者时，重要的是把「最大连接数」与「你要使用的线程数」对齐**：

| 情形 | 后果 |
|---|---|
| **线程数 > 连接数** | **连接可能开始超时**，因为**没有可用连接** |
| **连接数 > 线程数** | `futureRequestExecutionService` **不会用完所有连接** |

```java
// 每路由最大连接数 5
HttpClient httpClient = HttpClientBuilder.create().setMaxConnPerRoute(5).build();
// 固定线程池 5 个线程 —— 与上面「5」对齐
ExecutorService executorService = Executors.newFixedThreadPool(5);
FutureRequestExecutionService futureRequestExecutionService =
    new FutureRequestExecutionService(httpClient, executorService);
```

> [!note] 对齐原则（示例值：**每路由 5 连接 ↔ 5 线程**）
> 这是「两个 5」的经典示例：**连接数（每路由）× 路由数 应 ≥ 线程数**，否则线程会阻塞在等连接上；反过来连接太多则浪费。

#### 7.3.2 Scheduling requests（调度请求）（p43）

**调度一个请求只需提供三样东西**：**`HttpUriRequest` + `HttpContext` + `ResponseHandler`**。

> [!warning] `ResponseHandler` 是**强制**的
> 原文：**因为请求是由 executor service 处理的，所以 `ResponseHandler` 是必需的（mandatory）。**
> ⇒ 这也顺带解决了资源释放问题（见 1.1.8：用了 `ResponseHandler`，连接会自动归还）。

```java
private final class OkidokiHandler implements ResponseHandler<Boolean> {
    public Boolean handleResponse(
            final HttpResponse response) throws ClientProtocolException, IOException {
        return response.getStatusLine().getStatusCode() == 200;   // 200 即视为「能连上」
    }
}
HttpRequestFutureTask<Boolean> task = futureRequestExecutionService.execute(
    new HttpGet("http://www.google.com"), HttpClientContext.create(),
    new OkidokiHandler());
// blocks until the request complete and then returns true if you can connect to Google
boolean ok = task.get();     // 阻塞直到请求完成
```

#### 7.3.3 Canceling tasks（取消任务）（p44）

**取消的两种情形**：

| 情形 | 行为 |
|---|---|
| 任务**尚未执行、只是排队中** | **它永远不会被执行** |
| 任务**正在执行**且 **`mayInterruptIfRunning` 参数为 `true`** | **会对该请求调用 `abort()`**（呼应 1.6） |
| 任务**正在执行**且 **`mayInterruptIfRunning` 为 `false`** | **响应会被简单地忽略，但请求被允许正常完成** |

```java
task.cancel(true)
task.get() // throws an Exception
```

> [!warning] 两个副作用（原文明确）
> 1. **任何后续对 `task.get()` 的调用都会以 `IllegalStateException` 失败**；
> 2. **取消任务仅仅释放了客户端一侧的资源** —— **该请求在服务器端实际上可能已经被正常处理了**。
>
> ⇒ **取消 ≠ 回滚**。对非幂等操作（见 1.5.2）尤其危险：客户端取消了，服务器可能已经把事办了。

#### 7.3.4 Callbacks（回调）（p44）

**除了手动调用 `task.get()`，也可以使用 `FutureCallback` 实例**，它会在请求完成时收到回调。**这与 `HttpAsyncClient` 中使用的接口是同一个。**

```java
private final class MyCallback implements FutureCallback<Boolean> {
    public void failed(final Exception ex) {
        // do something       ← 失败
    }
    public void completed(final Boolean result) {
        // do something       ← 成功
    }
    public void cancelled() {
        // do something       ← 被取消
    }
}
HttpRequestFutureTask<Boolean> task = futureRequestExecutionService.execute(
    new HttpGet("http://www.google.com"), HttpClientContext.create(),
    new OkidokiHandler(), new MyCallback());     // 第四个参数就是回调
```

> [!note] 三态回调
> `failed` / `completed` / `cancelled` —— **取消是独立于失败的一种终态**，别把它合并进 `failed`。

#### 7.3.5 Metrics（指标）（p44）

**用途场景**：`FutureRequestExecutionService` **通常用于发起大量 web service 调用的应用**。为**便于监控或配置调优**，它会**跟踪若干指标**。

**每个 `HttpRequestFutureTask` 提供的指标**：

| 指标 | 含义 |
|---|---|
| `task.scheduledTime()` | 返回**任务被调度的时间戳** |
| `task.startedTime()` | 返回**任务开始执行的时间戳** |
| `task.endedTime()` | 返回**任务执行完毕的时间戳** |
| `task.requestDuration` | 返回 **HTTP 请求的耗时** |
| `task.taskDuration` | 返回**从任务被调度那一刻起的任务耗时** |

**聚合指标（`FutureRequestExecutionMetrics`，通过 `FutureRequestExecutionService.metrics()` 访问）**：

```java
FutureRequestExecutionMetrics metrics = futureRequestExecutionService.metrics()
metrics.getActiveConnectionCount()                 // 当前活跃连接数
metrics.getScheduledConnectionCount();             // 当前已调度的连接数
metrics.getSuccessfulConnectionCount();            // 成功请求总数
metrics.getSuccessfulConnectionAverageDuration();  // 成功请求平均耗时
metrics.getFailedConnectionCount();                // 失败任务总数
metrics.getFailedConnectionAverageDuration();      // 失败任务平均耗时
metrics.getTaskCount();                            // 已调度任务总数
metrics.getRequestCount();                         // 请求总数
metrics.getRequestAverageDuration();               // 平均请求耗时
metrics.getTaskAverageDuration();                  // 平均任务耗时
```

| 指标 | 类型 | 说明 |
|---|---|---|
| `getActiveConnectionCount()` | **瞬时值** | 当前活跃连接数 |
| `getScheduledConnectionCount()` | **瞬时值** | 当前已调度（排队中）连接数 |
| `getSuccessfulConnectionCount()` | 累计 | 成功请求总数 |
| `getSuccessfulConnectionAverageDuration()` | 平均 | 成功请求平均耗时 |
| `getFailedConnectionCount()` | 累计 | 失败任务总数 |
| `getFailedConnectionAverageDuration()` | 平均 | 失败任务平均耗时 |
| `getTaskCount()` | 累计 | 已调度任务总数 |
| `getRequestCount()` | 累计 | 请求总数 |
| `getRequestAverageDuration()` | 平均 | 平均请求耗时 |
| `getTaskAverageDuration()` | 平均 | 平均任务耗时 |

> [!note] `task` 与 `request` 的区别（原文隐含）
> **`taskDuration` 从「被调度」开始算**（含排队等待），**`requestDuration` 只算「HTTP 请求本身」**。
> ⇒ **`taskDuration - requestDuration ≈ 排队等待时间**。这个差值大，说明**线程/连接不够**（回到 7.3.1 的对齐问题）。

> [!warning] 原文 API 书写不一致（如实标注）
> 示例中 `scheduledTime()` / `startedTime()` / `endedTime()` 写作**方法调用**，而 `task.requestDuration` / `task.taskDuration` 写作**字段访问**（无括号）。二者在原文中形式不统一；**实际使用时以对应版本的 Javadoc 为准**。另：示例第 1 行 `FutureRequestExecutionMetrics metrics = futureRequestExecutionService.metrics()` **末尾缺分号**，是示例代码的书写疏漏。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. **HttpClient 不是什么？** 举出至少 4 件它不会做的事（不解析内容、不执行 JS、不猜 content type、不重写 location URI…）。最小执行骨架是哪 5 步？漏掉 `response.close()` 会怎样？
> 2. **关闭内容流 vs 关闭响应**的区别？哪个能保持连接存活、哪个立即丢弃连接？`EntityUtils.consume()` 解决什么问题？
> 3. HTTP/1.1 的 7 个方法对应哪些类？**只有哪两个**是 entity enclosing？哪些响应**没有实体**（HEAD/204/304/205）？
> 4. 实体**三类**（streamed / self-contained / wrapping）的来源、是否 repeatable、典型用途？`InputStreamEntity` 为何不可重复，官方建议怎么替代？
> 5. **`EntityUtils` 的使用禁忌**是什么？示例用哪两个条件兜底（`len != -1 && len < 2048`）？为什么需要 `BufferedHttpEntity`？
> 6. **`RequestConfig` 你能说出几个参数**？解释为什么 `RequestConfig.copy(globalConfig)` 比 `custom()` 安全；本教程**没有**给出完整参数总表，缺的部分去哪查？
> 7. **`HttpContext` 里 HttpClient 自动放入哪些属性**？至少说出 `HttpConnection`、`HttpHost`、`HttpRoute`、`HttpRequest`、`HttpResponse`、`RequestConfig`、`List<URI>`（重定向轨迹）。
> 8. **谁线程安全谁不安全**？`HttpClient` 可共享、`HttpContext` 每线程独享——多线程下正确用法是什么？
> 9. **两类异常**（`IOException` / `HttpException`）的严重性与恢复策略？为什么 `catch (ClientProtocolException)` 必须写在 `catch (IOException)` 前面？
> 10. **为什么 HTTP 不是事务协议**？服务器何时不回滚？保证传输安全的前提是什么？**HttpClient 默认把哪些方法当幂等**，`StandardHttpRequestRetryHandler` 又按 RFC-2616 认为哪些幂等？
> 11. 自定义 `HttpRequestRetryHandler` 的**判定顺序**？（次数 ≥5 → InterruptedIO → UnknownHost → ConnectTimeout → SSL → 是否 `HttpEntityEnclosingRequest`）
> 12. **中止请求**用哪个方法？是否线程安全？被阻塞线程靠抛什么异常解除？它与 `socketTimeout` 的区别是什么？
> 13. **303 重定向**在 POST/PUT 上如何转换？放宽限制用哪个类、代价是什么？拿到最终落地 URL 的三步是什么？
> 14. **三种路由类型**（plain / tunneled / layered）的建立方式与约束？两个默认 `HttpRoutePlanner` 的区别？`HttpRoute(target, local, proxy, secure)` 四个参数怎么记？
> 15. **连接池的两个默认值**（per route = 2、total = 20）为什么「过于苛刻」？三层粒度怎么调？`BasicHttpClientConnectionManager` 并发下会抛什么异常？
> 16. **驱逐线程**为何必须存在（阻塞 I/O 的短板）？示例的巡检间隔与空闲阈值是多少？`stale connection check` 为什么不可靠？
> 17. **keep-alive 策略**在无 `Keep-Alive` 头时的默认假设是什么？自定义策略的三级决策顺序？
> 18. **`NoopHostnameVerifier` 做了什么、为什么高危**？主机名校验 vs SSL 信任校验的区别？`DefaultHostnameVerifier` 的 RFC 2818 匹配规则（subject-alt 优先，否则最具体 CN，通配符范围）？
> 19. **`CookieSpec` 的 8 种策略**里推荐哪两个？`ClientCookie` 为何要**同时**设 `setDomain()/setPath()` 与 `setAttribute()`？Cookie 策略如何在 request 级覆盖 client 级？
> 20. **`AuthScope` 四要素**与「最接近匹配」如何工作（为什么 `(otherhost,8080,realm,basic)` 查出来是 `null`）？**NTLM 为什么有状态**、忘了共用 context 会怎样？**有状态连接复用的两个条件**是什么？


## 相关笔记

- [[HttpClient]]
- **连接池**
- **Keep-Alive**
- **Cookie策略**
- **重定向**
- **TLS**
- **响应处理**
- **有状态连接**
- **HTTP实体**
- **执行上下文**
- **协议拦截器**
- **幂等性**
- **HTTP认证**
- **HTTP缓存**
- **Java网络**
- **后端开发**

