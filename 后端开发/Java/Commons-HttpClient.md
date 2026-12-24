---
title: Commons HttpClient 实战手册（11.3 - 11.14）
source: "4ddaa60c0cbcafe8.txt"
author: ""
tags:
  - 后端开发
  - Java
  - HttpClient
  - HTTP
  - Apache Commons
  - 复习笔记
date: 2026-09-23
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 14553
---

# Commons HttpClient 实战手册（11.3 - 11.14）

> [!abstract] 全文主线
> 这是一份 **Apache Commons HttpClient 3.x**（代码里出现过 `Jakarta Commons-HttpClient/3.0final` 的 User-Agent）的**问题-解决方案（Problem/Solution）实操手册**，共 12 个编号小节（11.3 ~ 11.14），每节都是「要做什么 → 用哪个类/方法 → 完整代码 → 讨论易错点」。
> 贯穿全篇的**三条主线**：
> 1. **`HttpClient` + `HttpMethod` 双对象模型**：`HttpClient` 负责连接、状态（**Cookie** / 凭证）、参数；`HttpMethod`（`GetMethod` / `PostMethod`）负责单次请求的 URI、报头、请求体、响应。
> 2. **连接必须归还**：`executeMethod()` 之后一律在 `finally` 里 `method.releaseConnection()`，想复用对象再调 `method.recycle()`。
> 3. **服务端协作机制靠报头驱动**：条件 GET（`ETag` / `Last-Modified`）、Basic 认证（401 → `Authorization`）、**Cookie**、重定向（302 + `Location`）、Multipart 上传（boundary 分隔的 Part）。

> [!note] 依赖与能力边界（原文开头两条）
> - **依赖**：Commons HttpClient 依赖 **Commons-Logging** 与 **Commons-Codec**（编码/解码支撑，如 `URIUtil`、`Base64`）。
> - **协议能力**：面向 **HTTP 协议**，以「命令方式」支持 **GET / POST / PUT / HEAD / OPTION / DELETE**。
> - **附加能力**：管理服务器交互与**不同请求之间的状态**，支持**多种认证方式**（见 11.10 Basic 认证）。

> [!warning] 语料完整性说明（照实标注）
> - 本文档只覆盖 **11.3 ~ 11.14**，**11.1、11.2 缺失**（语料未包含），前 11 章亦不在本文档范围内。
> - 编号序列中 **11.11 缺失**：原文从 11.10（基本验证）直接跳到 11.12（使用 Cookies），**原文未给出 11.11 的标题与内容**，此处不补写。
> - 11.14 SSL 一节**只有代码示例，没有「讨论」段落**，原文到此结束，后续正文为空行。
> - 11.5 代码中写的是 `new Header("If-Modified-Last", lastModified)`，标准 HTTP 报头应为 **`If-Modified-Since`**，属**原文笔误**，见 11.5 的 warning。

---

## 正文

### 11.3 执行一个 HTTP GET 请求

> [!tip] 本节定位
> HttpClient 的 **Hello World**：最小 GET 流程 + 两个受检异常 + 连接释放。后面所有小节都是这套骨架的变体。

**问题**：需要从 HTTP GET 方法中获取信息。
**解决**：创建 `HttpClient` 实例，调用 `executeMethod(xxx)`，`xxx` 是一个 `HttpMethod` 对象；执行后从 `HttpMethod` 取出 `InputStream`。

```java
HttpClient client = new HttpClient();
String url = "http://www.baidu.com";
HttpMethod method = new GetMethod(url);
try {
    client.executeMethod(method);
    if (method.getStatusCode() == HttpStatus.SC_OK) {
        InputStream is = method.getResponseBodyAsStream();
        System.out.println(IOUtils.toString(is));
    }
} catch (HttpException e) {
    e.printStackTrace();
} catch (IOException e) {
    e.printStackTrace();
} finally {
    method.releaseConnection();
    method.recycle();
}
```

**核心考点（讨论部分）**

| # | 要点 | 具体内容 |
|---|---|---|
| ① | **两个异常语义不同** | `HttpException` = 与 **HTTP 协议**有关的异常；`IOException` = **网络问题** |
| ② | `GetMethod` 的地位 | 是 `HttpMethod` 接口的实现，被 `HttpClient` 调用执行 |
| ③ | **必须释放连接** | `method.releaseConnection()` 必须执行（放 `finally` 块），用于释放网络连接资源 |
| ④ | 复用对象 | `method.recycle()` 使该 `HttpMethod` 对象可被**再次使用** |
| ⑤ | 失败判定 | 调用失败时 `getStatusCode()` 不会是 200；可用 `method.getStatusText()` 取服务端生成的错误信息 |

> [!note] 关键结论
> 状态码判断要用常量 **`HttpStatus.SC_OK`**（200），不要硬编码数字；`getResponseBodyAsStream()` 返回的是**流**，这里用 `IOUtils.toString(is)`（[[Commons-IO]]）读成字符串。

> [!warning] 易错点
> `releaseConnection()` 与 `recycle()` 语义不同、顺序固定：先**释放连接**再**回收对象**。只调 `recycle()` 不调 `releaseConnection()` 会**泄漏连接**；只调 `releaseConnection()` 则该 `HttpMethod` 实例状态未清理、不能直接复用。

---

### 11.4 在 URL 中加入查询字符串

> [!tip] 本节定位
> GET 参数是**拼在 URI 上的**，必须编码。本节给出两种写法：直接编码整个串 / 用 `NameValuePair` 逐项编码。

**问题**：发送 HTTP 请求时需要在 URL 中加入查询字符串。
**解决**：在 `HttpMethod` 上使用 `setQueryString()`，用 **`URIUtil`** 对 URL 上的字符串参数编码。

**写法 A：整体编码**

```java
HttpClient client = new HttpClient();
String url = "www.baidu.com";
HttpMethod method = new GetMethod(url);
try {
    method.setQueryString(URIUtil.encodeQuery("test1=aaa&test2=bbb"));
    System.out.println("URL IS:" + method.getURI());
    client.executeMethod(method);
    System.out.println("Response:" + method.getResponseBodyAsString());
} catch (URIException e) {
    e.printStackTrace();
} catch (HttpException e) {
    e.printStackTrace();
} catch (IOException e) {
    e.printStackTrace();
} finally {
    method.releaseConnection();
}
```

**写法 B：用 `NameValuePair` 逐项编码（推荐）**

```java
HttpClient client = new HttpClient();
String url = "www.baidu.com";
HttpMethod method = new GetMethod(url);
try {
    NameValuePair pair = new NameValuePair("test1", URIUtil.encodeQuery("O' Relly"));
    NameValuePair pair2 = new NameValuePair("blah", URIUtil.encodeQuery("Whoop"));
    NameValuePair[] pairs = new NameValuePair[]{pair, pair2};
    method.setQueryString(pairs);
    System.out.println("URL IS:" + method.getURI());
    client.executeMethod(method);
    System.out.println("Response:\n " + method.getResponseBodyAsString());
} catch (URIException e) {
    e.printStackTrace();
} catch (HttpException e) {
    e.printStackTrace();
} catch (IOException e) {
    e.printStackTrace();
} finally {
    method.releaseConnection();
}
```

**核心考点**

- `NameValuePair` 构造函数是 **(key, value)**，其中 **value 是已经用 `URIUtil.encodeQuery()` 编码过的值**；多个 `NameValuePair` 组成数组，作为 `setQueryString(NameValuePair[])` 的参数。
- **解码**：用 **`URLUtils.decode(xxx)`** 对 `encodeQuery()` 的参数做反向解码。
- 本节的 catch 链比 11.3 多一个 **`URIException`**——编码环节抛出的受检异常。

> [!warning] 易错点
> - 原文写法 B 里编码了 `O' Relly`——**单引号与空格必须编码**，否则拼出的 URI 非法。
> - 注意命名：编码用 `URIUtil.encodeQuery()`，解码却写的是 **`URLUtils.decode()`**（原文如此，`URIUtil` / `URLUtils` 两个类名不同），照原文保留，实际编码时以所用版本的真实类名为准。
> - 本节示例的 `url` 写的是 `www.baidu.com`，**没有 `http://` 前缀**，属原文示例的疏漏；生产代码必须带协议前缀。

---

### 11.5 使用一个有条件的 GET 获取内容

> [!tip] 本节定位
> 用 **HTTP 缓存 协商机制**省带宽：把上一次响应里的 `ETag` / `Last-Modified` 回传给服务端，服务端未变更就回 **304**，不返回实体。

**问题**：需要重复获取同样的内容，只想让服务器发送「自上次请求以来发生变化」的内容。
**解决**：使用 `GetMethod`，设置 **If-Modified-Since** 和 **If-None-Match** 请求报头。

```java
public class ConditionalGetExample {
    public static void main(String[] args) throws HttpException, IOException {
        ConditionalGetExample example = new ConditionalGetExample();
        example.start();
    }

    String entityTag = "";
    String lastModified = "";

    public void start() throws HttpException, IOException {
        HttpClient client = new HttpClient();
        HttpMethod method = new GetMethod("http://www.apache.org");
        // 请求3次，第一次得到了内容。后两次都只得到响应报头，因为apache.org没有改变
        for (int i = 0; i < 3; i++) {
            this.setHeaders(method);
            client.executeMethod(method);
            this.processResults(method);
            method.releaseConnection();
            method.recycle();
        }
    }

    private void setHeaders(HttpMethod method) {
        method.setRequestHeader(new Header("If-None-Match", entityTag));
        method.setRequestHeader(new Header("If-Modified-Last", lastModified));
    }

    private void processResults(HttpMethod method) {
        if (method.getStatusCode() == HttpStatus.SC_NOT_MODIFIED) {
            System.out.println("请求内容未在服务端发生改变");
        } else {
            entityTag = retreiveHeader(method, "ETag");
            lastModified = retreiveHeader(method, "Last-Modified");
            System.out.println("Get Method retrieved content.");
            System.out.println("Entity Tag: " + entityTag);
            System.out.println("Last Modified: " + lastModified);
        }
    }

    private String retreiveHeader(HttpMethod method, String name) {
        HeaderElement[] header = method.getResponseHeader(name).getElements();
        String value = "";
        if (header.length > 0)
            value = header[0].getName();
        return value;
    }
}
```

**两组协商报头对比**

| 机制 | 响应报头 | 请求报头 | 比较依据 |
|---|---|---|---|
| 时间维度 | `Last-Modified` | `If-Modified-Since` | **只判断资源的最后修改时间** |
| 实体标签 | `ETag` | `If-None-Match` | **可以是资源的任何属性**（如资源的 MD5） |

**`ETag` / `If-None-Match` 工作流程**

1. 服务端在 **HTTP Response** 中加入 `ETag` 信息；
2. 客户端再次请求该资源时，在 **HTTP Request** 中加入 `If-None-Match`（值 = 上次收到的 `ETag`）；
3. 服务端校验：
   - `ETag` 未变（资源未变）→ 返回 **304** 状态；
   - `ETag` 已变 → 返回 **200**，并返回资源和新的 `ETag`。

> [!note] 核心考点
> 本例中循环 3 次，**第 1 次**拿到 200 + 实体（打印 `ETag`、`Last-Modified`），**第 2、3 次**命中 `HttpStatus.SC_NOT_MODIFIED`（304），只收到响应报头。这正是条件 GET 的省流量效果。

> [!warning] 原文笔误（必须记住，别抄错）
> `setHeaders()` 里写的是 `new Header("If-Modified-Last", lastModified)` —— **HTTP 标准里没有 `If-Modified-Last` 这个报头**，对应 `Last-Modified` 的应该是 **`If-Modified-Since`**。原文此处为笔误，实际编码请写 `If-Modified-Since`。
> 另外方法名 `retreiveHeader` 也是原文的拼写（正确英文为 `retrieve`）。

---

### 11.6 调试 Http 交互

> [!tip] 本节定位
> HttpClient 的调试开关是**纯系统属性驱动**的，不需要改代码结构，靠 **Commons-Logging** 的 `SimpleLog` 输出到 console。

**问题**：需要看到客户端和服务端底层的交互。
**解决**：设置四个系统属性（`System.setProperty`），HttpClient 就会打印环境信息、**SSL** 配置信息，以及发送到服务端 / 从服务端接收的**二进制数据**。

```java
String logging = "org.apache.commons.logging";
System.setProperty("org.apache.commons.logging.Log", "org.apache.commons.logging.impl.SimpleLog");
System.setProperty("org.apache.commons.logging.logging.simplelog.showdatetime", "true");
System.setProperty("org.apache.commons.logging.simplelog.log.httpclient.wire", "debug");
System.setProperty("org.apache.commons.logging.simplelog.log.org.apache.commons.httpclient", "debug");

HttpClient client = new HttpClient();
String url = "http://www.baidu.com";
HttpMethod method = new GetMethod(url);
try {
    client.executeMethod(method);
    String response = method.getResponseBodyAsString();
    System.out.println(response);
    method.releaseConnection();
} catch (HttpException e) {
    e.printStackTrace();
} catch (IOException e) {
    e.printStackTrace();
}
```

**四个属性逐条解释**

| 系统属性 | 值 | 作用 |
|---|---|---|
| `org.apache.commons.logging.Log` | `org.apache.commons.logging.impl.SimpleLog` | 选择日志实现，**把调试信息打印到 console** |
| `org.apache.commons.logging.simplelog.showdatetime` | `true` | **每条信息打印时间** |
| `org.apache.commons.logging.simplelog.log.httpclient.wire` | `debug` | 打印**所有与服务端发送/接收的信息**：请求报头、响应报头、**二进制响应内容** |
| `org.apache.commons.logging.simplelog.log.org.apache.commons.httpclient` | `debug` | 打印 **HttpClient 总的 debug 信息** —— 上例中会打印 `HttpClient` 与 `HttpMethodBase` 中每一行代码的调试信息 |

**典型输出（原文示例）**

```
....
[DEBUG] HttpConnection - Open connection to www.baidu.com:80
[DEBUG] HttpMethodDirector - Closing the connection.
[DEBUG] HttpMethodDirector - Method retry handler returned false. Automatic recovery will not be attempted
[DEBUG] HttpConnection - Releasing connection back to connection manager.
...
```

> [!note] 关键结论
> 从上面这段真实日志能反推出内部协作类：`HttpConnection`（连接）、`HttpMethodDirector`（方法执行调度，负责关闭连接与重试决策）、**connection manager**（连接归还的目标）。「Method retry handler returned false」意味着**重试处理器决定不重试**，自动恢复不会发生。

> [!warning] 易错点
> - 第二个属性的 key 原文写作 `org.apache.commons.logging.logging.simplelog.showdatetime`，**比其他属性多了一个 `logging.`**，与第三个属性 `org.apache.commons.logging.simplelog.log.xxx` 的前缀不一致。这是原文照抄，实际使用时以对应版本的真实属性名为准（通常应为 `org.apache.commons.logging.simplelog.showdatetime`）。
> - `wire` 级日志会打印**全部报文体（含二进制）**，生产环境严禁开启，且可能把敏感信息（如 `Authorization`、**Cookie**）打进日志。

---

### 11.7 设置一个 Http POST 请求

> [!tip] 本节定位
> 表单 POST：`PostMethod` + 参数，Content-Type 自动变成 `application/x-www-form-urlencoded`。

**问题**：需要使用 HTTP POST。
**解决**：创建 `PostMethod` 对象，在 `executeMethod` 前调用 `setParameter()` 或 `addParameter()` 设置参数。`PostMethod` 会**自动**把 `Content-Type` 请求报头设为 **`application/x-www-form-urlencoded`**，参数作为请求体。

```java
HttpClient client = new HttpClient();
String url = "http://translate.google.com.hk";
PostMethod method = new PostMethod(url);
method.setParameter("hl", "zh-CN");
method.addParameter("test2", "This is a Form Submission");
method.addParameter("Blah", "Whoop");
method.addParameter(new NameValuePair("Blah", "Whoop2"));
try {
    client.executeMethod(method);
    String response = method.getResponseBodyAsString();
    System.out.println(response);
} catch (HttpException e) {
    e.printStackTrace();
} catch (IOException e) {
    e.printStackTrace();
} finally {
    method.releaseConnection();
}
```

**`setParameter` vs `addParameter`**

| 方法 | 对同名已存在参数的行为 | 典型用途 |
|---|---|---|
| `setParameter(...)` | **替换**任何已存在的同名参数 | 单值字段 |
| `addParameter(...)` | 为已存在的同名参数**追加一个新值** | checkbox 这类**多值**参数 |

> [!note] 核心考点
> 两个方法都有**两种重载**：`(String key, String value)` 与 `(NameValuePair xxx)`。示例里 `Blah` 先 `addParameter("Blah","Whoop")` 再 `addParameter(new NameValuePair("Blah","Whoop2"))`，最终 `Blah` 是**多值**。

---

### 11.8 利用 POST 发送文件内容

> [!tip] 本节定位
> 发送的是**文件内容**而不是文件字段（不是 multipart，见 11.9）。关键点是**必须手工设置 Content-Length**。

**问题**：需要利用 POST 发送文件内容（发送文件内容，不是文件自身）。
**解决**：创建 `PostMethod` 和一个文件对象，在 `executeMethod` 之前调用 `setRequestBody()` 和 `setRequestContentLength()`。`setRequestContentLength` 为 POST 请求增加 **Content-Length** 请求报头，代表文件大小。

```java
HttpClient client = new HttpClient();
String weblintURL = "http://www.baidu.com";
PostMethod method = new PostMethod(weblintURL);
File file = new File("d:/pp.xml");
try {
    method.setRequestBody(new FileInputStream(file));
    method.setRequestContentLength((int) file.length());
    client.executeMethod(method);
    String response = method.getResponseBodyAsString();
    System.out.println(response);
    method.releaseConnection();
} catch (FileNotFoundException e) {
    e.printStackTrace();
} catch (IOException e) {
    e.printStackTrace();
}
```

**核心考点**

1. 一旦调用 `setRequestBody()` 把文件内容设为请求体，**必须**调用 `setRequestContentLength()` 设置 `Content-Length` 报头，反映文件内容的**字节大小**。
2. 反之：当使用 `PostMethod` 的 `setParameter` / `addParameter` 时，`Content-Length` 和 `Content-Type` 会在 `executeMethod` 时**被自动设置**。

> [!warning] 易错点
> - 原文「解决」段把方法名写成 **`setReuqestBody()`**（字母顺序颠倒），正确应为 **`setRequestBody()`**；下方代码里是正确的拼写。
> - `setRequestContentLength((int) file.length())` 把 `long` 强转成 `int` —— **超过 2 GB 的文件会溢出**，属示例的隐患写法。
> - 本例的 `finally` 块缺失（对比 11.3/11.7）：`releaseConnection()` 写在 `try` 里，**一旦抛异常就不会释放连接**。生产代码应放 `finally`。

---

### 11.9 通过 Multipart POST 请求类型上传文件

> [!tip] 本节定位
> 真正的**文件上传**：用 `Part[]` + `MultipartRequestEntity`，每个 part 由 **boundary（边界）** 分隔。

**问题**：使用 HTTP Multipart POST 上传一个文件或一组文件。
**解决**：使用 **`FilePart`** 和 **`MultipartRequestEntity`**，每一个 part 被一个边界分隔。

```java
HttpClient client = new HttpClient();
String weblintUrl = "http://192.168";
PostMethod filePost = new PostMethod("http://host/some_path");
File file = new File("data", "d://split1.txt");
File file2 = new File("data", "d://split1.txt");
try {
    Part[] parts = {
        new FilePart(file.getName(), file, "text/plain", "UTF-8"),
        new FilePart(file2.getName(), file2)
    };
    filePost.setRequestEntity(new MultipartRequestEntity(parts, filePost.getParams()));
    int status = client.executeMethod(filePost);
    String response = filePost.getResponseBodyAsString();
    filePost.releaseConnection();
} catch (FileNotFoundException e) {
    e.printStackTrace();
} catch (HttpException e) {
    e.printStackTrace();
} catch (IOException e) {
    e.printStackTrace();
}
```

**`FilePart` 的默认值（核心考点）**

| 属性 | 显式指定 | 默认值 |
|---|---|---|
| MIME 类型 | `new FilePart(name, file, "text/plain", "UTF-8")` 第 3 参 | **`application/octet-stream`** |
| 文件编码 | 第 4 参 `"UTF-8"` | **`ISO-8859-1`** |

> [!note] 关键结论
> 不传第 3、4 个参数时，文件会被当作**二进制流** `application/octet-stream`、按 **`ISO-8859-1`** 编码上传 —— 上传**文本文件时一定要显式指定 MIME 与编码**，否则非 ASCII 内容会乱码。

> [!warning] 原文示例的怪异之处（照实标注，勿照抄）
> - `new File("data", "d://split1.txt")` 是 **`File(parent, child)` 双参构造**，实际路径会被拼成 `data\d://split1.txt` 这类非法路径；两个文件用了同一个文件名 `split1.txt`。示例仅为演示 API，不可直接运行。
> - 变量 `weblintUrl`（`"http://192.168"`）定义了但**未被使用**，实际请求的是 `"http://host/some_path"`。
> - 本例同样**没有 `finally`**，`releaseConnection()` 在 `try` 内。

---

### 11.10 基本验证（HTTP Basic Authentication）

> [!tip] 本节定位
> Basic 认证的**默认行为是「先被拒、再带凭证重试」**（401 → `Authorization`），也可以开启**抢占式认证**一次带凭证。

**问题**：需要访问使用 HTTP Basic 验证的信息。
**解决**：用用户名/密码创建 **`UsernamePasswordCredentials`**（`Credentials` 接口的实现）；通过 `HttpClient` 创建（取得）**`HttpState`** 对象并调用其 `setCredentials(...)`。`HttpClient` 会先发一条请求，服务端响应 **401（未授权）**；之后 HttpClient 会**再次请求并加入 `Authorization` 报文头**。

```java
HttpClient client = new HttpClient();
HttpState state = client.getState();
Credentials credentials = new UsernamePasswordCredentials("test-zldr", "1");
state.setCredentials(null, null, credentials);
String url = "http://plm.dsic.com/Windchill/app";

HttpMethod method = new GetMethod(url);
try {
    client.executeMethod(method);
    String response = method.getResponseBodyAsString();
    System.out.println(response);
    method.releaseConnection();
} catch (HttpException e) {
    e.printStackTrace();
} catch (IOException e) {
    e.printStackTrace();
}
```

**`setCredentials(null, null, credentials)` 的三参数含义**

| 位置 | 含义 | 传 `null` 的效果 |
|---|---|---|
| 第 1 参 | **realm（领域）** | 领域为空 |
| 第 2 参 | **host** | host 为空 |
| 第 3 参 | `Credentials` 实例 | — |

> [!note] 核心考点
> 前两参都为 `null` ⇒ **对所有 host 都使用该凭证**（相当于全局凭证）。反之指定 realm/host 则只对该范围生效。

**401 之后自动重试的报文（原文示例）**

```
GET /jccook/auth/ HTTP/1.1
User-Agent: Jakarta Commons-HttpClient/3.0final
Host: www.discursive.com
Authorization: Basic dGVzdHVzZXI6Y3JhenlwYXNz
```

**关键机制**

- 第一次请求服务端返回 **401** ⇒ 客户端**自动生成第二个请求**，带上 `Authorization` 头。
- 因为初始请求使用 **HTTP/1.1 的持续连接（**Keep-Alive** / 持久连接）**，连接不会关闭，第二个请求**复用第一个请求的同一条连接**，报文内容与第一个请求相同，只是多了 `Authorization` 头。

**抢占式认证（Preemptive）**

```java
HttpClientParams params = client.getParams();
params.setAuthenticationPreemptive(true);
```

> [!note] 关键结论
> 如果**已知**目标数据一定需要验证，就在首次连接时直接提供验证信息，省掉一次 401 往返 —— 即 `HttpClientParams.setAuthenticationPreemptive(true)`。

> [!warning] 易错点 / 安全
> `Authorization: Basic dGVzdHVzZXI6Y3JhenlwYXNz` 只是 **Base64**（可用 **Commons-Codec** 解码为 `testuser:crazypass`），**不是加密**。Basic 认证必须走 **HTTPS**，否则凭据等同于明文传输。

---

### 11.12 使用 Cookies

> [!tip] 本节定位
> Cookie 是**自动处理**的；要人工干预就操作 `HttpState`。注意原文此处**缺 11.11**（见开头说明）。

**问题**：需要使用 Cookie 存储状态，并能跟踪服务端设置的 cookie。
**解决**：HttpClient 处理 cookie 是**自动**的。若要人工跟踪一个 Cookie，为**同一 session 的所有请求使用同一个 `HttpClient`**，并创建 `Cookie` 实例加入 `HttpState`。

**主动塞一个 Cookie 进请求**

```java
public static void main(String[] args) throws HttpException, IOException {
    HttpClient client = new HttpClient();
    // makeRequest(client);
    System.out.println("Making Request With Cookie: ");
    Cookie cookie = new Cookie(".baidu.com", "test_cookie", "hello", "/", null, false);
    client.getState().addCookie(cookie);
    makeRequest(client);
}

private static void makeRequest(HttpClient client) throws HttpException, IOException {
    String url = "http://www.baidu.com";
    GetMethod method = new GetMethod(url);
    client.executeMethod(method);
    String response = method.getResponseBodyAsString();
    // System.out.println("========"+response);
    method.releaseConnection();
    method.recycle();
}
```

通过 debug 可见请求 Header 中加入了 Cookie：

```
header - >> "Cookie: $Version=0; test_cookie=hello[\r][\n]"
```

**读取服务端下发的 Cookie**

```java
HttpClient client = new HttpClient();
// 执行 executeMethod，请求服务端
Cookie[] cookies = client.getState().getCookies();
for (int i = 0; i < cookies.length; i++) {
    Cookie cookie = cookies[i];
    String domain = cookie.getDomain();
    String path = cookie.getPath();
    String name = cookie.getName();
    String value = cookie.getValue();
    System.out.println("Cookie: " + domain + ", " + path + ", " + name + ", " + value);
}
```

**Cookie 策略**

```java
client.getState().setCookiePolicy(CookiePolicy.COMPATIBILITY);
```

**核心考点**

| 操作 | API |
|---|---|
| 人工设置 Cookie | `new Cookie(domain, name, value, path, expires, secure)` → `client.getState().addCookie(cookie)` |
| 读取服务端 Cookie | `client.getState().getCookies()` → 遍历取 `getDomain()/getPath()/getName()/getValue()` |
| 设置策略 | `client.getState().setCookiePolicy(CookiePolicy.COMPATIBILITY)` |

> [!note] 关键结论
> 因为 HttpClient **自动处理 Cookie**，只要服务端 `Set-Cookie`，就能通过 `HttpState` 取回。会话级跟踪的前提是：**同一个 session 复用同一个 `HttpClient` 实例**（`HttpState` 挂在 `HttpClient` 上，不在 `HttpMethod` 上）。

> [!warning] 语料缺失
> 原文说「Cookie 的模式有两种标准」，但**只列出了 `CookiePolicy.COMPATIBILITY` 一种**，另一种未给出（通常对应 `CookiePolicy.NETSCAPE` / `RFC_2109` 之类，但**原文未写明，不臆断**）。

---

### 11.13 处理重定向

> [!tip] 本节定位
> 重定向开关在 **`HttpMethod` 上**（`setFollowRedirects`），细粒度策略在 **`HttpClientParams` 上**（三个参数）。

**问题**：需要访问一个可能发送重定向的服务器。
**解决**：在执行 `executeMethod` 之前调用 `setFollowRedirects(true)`，即可处理服务端通过响应报头返回的重定向信息。

```java
HttpClient client = new HttpClient();
String url = "http://caifu.baidu.com/?tf=1";
HttpMethod method = new GetMethod(url);
method.setFollowRedirects(true);
try {
    client.executeMethod(method);
    System.out.println("Response Code: " + method.getStatusCode());
    String response = method.getResponseBodyAsString();
    System.out.println(response);
} catch (HttpException e) {
    e.printStackTrace();
} catch (IOException e) {
    e.printStackTrace();
} finally {
    method.releaseConnection();
    method.recycle();
}
```

**服务端的 302 响应（原文示例）**

```
HTTP/1.1 302 Moved
Date: Sat, 15 May 2004 19:30:49 GMT
Server: Apache/2.0.48 (Fedora)
Location: /cgi-bin/jccook/redirect2.cgi
...
```

**开关行为对比**

| `setFollowRedirects` | 行为 |
|---|---|
| `false` | 服务端返回 **302**，HttpClient **不做**另一个请求，`getStatusCode()` 即为 302 |
| `true` | HttpClient 使用重定向 URL **再发一个请求** |

**三个重定向相关参数（`HttpClientParams`）**

```java
HttpClient client = new HttpClient();
HttpClientParams params = client.getParams();
params.setBooleanParameter(HttpClientParams.REJECT_RELATIVE_REDIRECT, false);
params.setBooleanParameter(HttpClientParams.ALLOW_CIRCULAR_REDIRECTS, false);
params.setIntParameter(HttpClientParams.MAX_REDIRECTS, 10);
```

| 参数 | 类型 | 含义 |
|---|---|---|
| `HttpClientParams.REJECT_RELATIVE_REDIRECT` | boolean | 服务器返回的 `Location` 是**相对 URL** 时是否**抛出异常**（示例设为 `false` = 不拒绝） |
| `HttpClientParams.ALLOW_CIRCULAR_REDIRECTS` | boolean | 重定向中**包含相同的访问资源超过一次**时是否允许（示例设为 `false` = 不允许循环重定向，抛异常） |
| `HttpClientParams.MAX_REDIRECTS` | int | 允许的**最大重定向次数**（示例设为 **10**） |

> [!warning] 易错点
> 示例里 `Location: /cgi-bin/jccook/redirect2.cgi` 正是**相对 URL** —— 若 `REJECT_RELATIVE_REDIRECT` 保持默认的 `true`，这个 302 会**导致 HttpClient 抛异常**。所以要跟相对地址重定向，必须显式把该参数设为 `false`。

---

### 11.14 SSL

> [!tip] 本节定位
> 全篇最短一节：**SSL / **HTTPS** 由 HttpClient 自动处理**，代码层与 HTTP 完全一致。

**问题**：需要使用 SSL。
**解决**：HttpClient **自动处理**（无需额外配置代码，直接用 `https://` 的 URL 即可）。

```java
HttpClient client = new HttpClient();
String url = "https://www.amazon.com/gp/flex/sign-in.html";
HttpMethod method = new GetMethod(url);
client.executeMethod(method);
...
```

> [!note] 核心考点
> 与 11.3 的 GET 相比**唯一区别就是 URL 协议为 `https`**，其余（`GetMethod` / `executeMethod` / 取响应）完全相同 —— 这就是 HttpClient 对 SSL 的封装收益。
> 11.6 的调试开关中，`httpclient.wire` 级日志还会输出 **SSL 配置信息**（原文 11.6 明确提到），排查握手问题就靠它。

> [!warning] 语料缺失
> 本节**没有「讨论」段落**，原文在示例代码后即结束。关于**自签名证书信任、自定义 `SSLSocketFactory`、`AuthSSLProtocolSocketFactory` 主机名校验**等内容**本文档未涉及**，不要误以为「SSL 什么都不用配」适用于所有场景（尤其是内网自签证书）。

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> 1. Commons HttpClient 依赖哪两个 Commons 组件？它支持哪 6 种 HTTP 方法？
> 2. 一次 GET 的完整骨架是什么？`executeMethod()` 抛的**两个**异常分别代表什么？
> 3. `releaseConnection()` 和 `recycle()` 的区别与调用顺序是什么？漏掉前者会怎样？
> 4. 11.4 里 `URIUtil.encodeQuery()` 与 `URLUtils.decode()` 的分工？`NameValuePair` 的 value 要不要预先编码？
> 5. 条件 GET 的两组报头分别是什么？`ETag`/`If-None-Match` 与 `Last-Modified`/`If-Modified-Since` 的本质区别？命中未修改时服务端返回什么状态码？
> 6. 11.5 代码里 `If-Modified-Last` 是原文笔误，正确的是什么？
> 7. 打开 HttpClient 调试日志要设哪 4 个系统属性？哪个属性负责打印**二进制报文体**？日志里 `HttpMethodDirector`、`connection manager` 各是什么角色？
> 8. POST 表单时 `Content-Type` 被自动设成什么？`setParameter()` 与 `addParameter()` 对同名参数的行为差异？
> 9. 用 POST 发送**文件内容**时，为什么必须调用 `setRequestContentLength()`？而用 `setParameter/addParameter` 时为什么不用？
> 10. Multipart 上传用哪两个类？`FilePart` 的 MIME 类型与编码**默认值**各是什么？
> 11. Basic 认证默认流程是怎样的（第一次请求 → 什么状态码 → 第二次请求多了什么头）？为什么第二次请求能复用同一条连接？
> 12. `HttpState.setCredentials(null, null, credentials)` 前两个 `null` 的含义与实际效果？如何开启抢占式认证？
> 13. `Authorization: Basic xxx` 用的是 Base64 还是加密？它意味着什么安全要求？
> 14. Cookie 自动处理的前提下，人工塞 Cookie 与读取服务端 Cookie 分别用什么 API？会话跟踪的前提条件是什么？
> 15. 重定向开关 `setFollowRedirects` 挂在哪个对象上？`REJECT_RELATIVE_REDIRECT`、`ALLOW_CIRCULAR_REDIRECTS`、`MAX_REDIRECTS` 三个参数各自控制什么？
> 16. 本节序列里哪个编号缺失？11.14 一节原文缺什么？

## 相关笔记

- [[Servlet]]
- [[JSP]]
- [[Commons-Lang]]
- [[Commons-Xml]]
- [[HTTP]]
- **HTTPS**
- **SSL**
- **Cookie**
- **Commons-Logging**
- **Commons-Codec**
