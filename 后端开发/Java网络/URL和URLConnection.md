---
title: "URL和URLConnection"
source: "dae80ee46b66e1ba.txt"
author: ""
tags:
  - Java网络
  - URL
  - URLConnection
  - HTTP
  - 复习笔记
date: 2026-09-23
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 2512
---

# URL和URLConnection

> [!abstract] 主线
> 原文第 5 章（`5.1 URL` / `5.2 URLConnection`）：**URL** 是「资源地址的不可变封装」，只提供 `openStream()` 与 `getContent()` 两个取数入口；**URLConnection** 是「一次通信会话的控制器」，由 `URL.openConnection()` 产出，可读可写、可设置请求属性，是 `URL` 类底层的真正实现（`URL` 基本是对它的包装）。核心操作流程：**读 5 步、写 8 步**。

> [!tip] 定位
> 语料 2512 字符，是 `java.net` 高层 API 的操作手册。复习目标：① 背出 6 个 `URL` 构造器的签名差异；② 背出读的 5 步与写的 8 步；③ 说清 `connect()` 何时可以省略；④ 知道 `openStream()` 不返回响应头。

---

## 5.1 URL

### 5.1.1 六个构造函数

| 签名 | 用途 |
|---|---|
| `public URL(String url)` | 最常用，直接给完整 URL 字符串 |
| `public URL(String protocol, String host, String file)` | 分部构造，**不指定端口**（用协议默认端口） |
| `public URL(String protocol, String host, int port, String file)` | 显式指定端口 |
| `public URL(String protocol, String host, int port, String file, URLStreamHandler handler)` | 自定义协议处理器 |
| `public URL(URL context, String url)` | 相对 URL：`context` 作为基准解析 `url` |
| `public URL(URL context, String url, URLStreamHandler handler)` | 相对 URL + 自定义处理器 |

> [!note] 异常
> 所有构造器都 `throws MalformedURLException`，它是 **`IOException` 的子类**。构造失败即抛出，**不会**返回一个"坏"的 URL 对象。

> [!warning] `MalformedURLException` 只在**语法**层校验
> 它不检查主机是否存在、URL 是否可访问。未知协议（如 `new URL("xyz://...")`）会抛 `MalformedURLException: unknown protocol: xyz`；主机不可达则在 `connect()`/`openStream()` 阶段才报 `UnknownHostException` / `ConnectException`。

### 5.1.2 构造示例

```java
// ① 整体字符串（含片段标识符 #cs）
URL u = new URL("http://www.poly.edu/schedule/fall2006/bgrad.html#cs");

// ② 分部构造：一般不必指定端口，大多数协议都有自己默认的端口
URL u = new URL("http", "www.poly.edu", "/schedule/fall2006/bgrad.html#cs");

// ③ 显式端口 80（HTTP 默认值）
URL u = new URL("http", "www.poly.edu", 80, "/schedule/fall2006/bgrad.html#cs");
```

> [!warning] 原文笔误（如实标注）
> 原文 ②③ 中路径写成了 `"/schedule/ fall2006/bgrad.html#cs"`（斜杠后多一个空格）。URL 中空格必须转义为 `%20`，否则语义已变；本笔记按正确形式记录。

> [!note] 默认端口对照（补充）
> | 协议 | 默认端口 |
> |---|---|
> | http | 80 |
> | https | 443 |
> | ftp | 21 |
> `URL` 未指定端口时 `getPort()` 返回 **-1**，`getDefaultPort()` 才返回协议默认值。

### 5.1.3 获取数据的两种方式

| 方法 | 返回 | 说明 |
|---|---|---|
| `public InputStream openStream() throws IOException` | 字节流 | 原始字节，不含头信息 |
| `public final Object getContent() throws IOException` | 代表数据的 Java 对象 | 调用时 Java 依据数据的 **MIME 类型**查找对应的 **Content Handler** 来解析 |

> [!note] `getContent()` 的机制
> `ContentHandlerFactory` / `ContentHandler` 按 MIME 分派：`image/gif` → `ImageProducer`、`text/plain` → `String`、`application/x-java-serialized-object` → 反序列化对象。找不到合适 handler 时回退为 `InputStream`。

> [!warning] `openStream()` 的两个关键事实
> 1. 「`openStream()` 内部建立一个 **Socket 连接**连接到指定的 URL 和端口」—— 它是 `openConnection().getInputStream()` 的便捷写法，**不是**本地文件读取。
> 2. 「**头信息会被剥离**」—— 你拿到的只有**响应体（body）**，HTTP 状态行与响应头（`Content-Type`、`Set-Cookie` 等）在此 API 下**拿不到**；需要头信息必须改用 `URLConnection`。

---

## 5.2 URLConnection

> [!note] 原文定位（第 1、2 点）
> 1. `URLConnection` 通过 **`URL` 对象的 `openConnection()`** 获得；「一般的 `URL` 类都是对 `URLConnection` 的包装」，`URLConnection` 提供**更多控制客户端和服务端通信的方法**：不仅能读 `InputStream`，还能写 `OutputStream`。
> 2. 可处理多种协议（**FTP、HTTP** 等），**每个协议都是 `URLConnection` 的子类**（如 `HttpURLConnection`、`FtpURLConnection`、`JarURLConnection`）。

> [!note] 抽象类要点
> `URLConnection` 是**抽象类**，实际返回的是协议子类。要拿到 HTTP 特有能力（状态码、请求方法、重定向），需**向下转型**为 `HttpURLConnection`。

---

### 5.2.1 从 URLConnection 读取数据

#### 5.2.1.1 五个步骤

| 步 | 动作 | 说明 |
|---|---|---|
| ① | 创建 `URL` 对象 | `new URL(...)` |
| ② | 调用 `URL` 的 `openConnection()` 创建 `URLConnection` 对象 | 此时**尚未**建立网络连接 |
| ③ | 设置 connection 和 request 属性 | 这些参数从客户端发往服务端，用于设置服务端行为（如 `setRequestProperty`、`setIfModifiedSince`） |
| ④ | 调用 `connect()` 使其连接到服务器 | 可能是 **Socket 网络连接**，也可能是 **FileInputStream 本地连接**（如 `file:` 协议） |
| ⑤ | 通过 `getInputStream()` 获取数据 | 读 body |

> [!warning] 适用范围
> 这种方式**适合 HTTP**，**不适合 FTP 这类需要多次请求-响应交互的协议**。HTTP 是「**单次请求 - 单次响应 - 关闭连接**」的方式，所以一次 `getInputStream()` 就能拿到全部结果。

#### 5.2.1.2 示例代码

```java
URL u = new URL(args[0]);
URLConnection connection = u.openConnection();   // ② 建对象（未连）
// ③ 此处可 setRequestProperty(...)
// ④ connect() 可省略 —— getInputStream() 会隐式连接
in = connection.getInputStream();                // ⑤
for (int c = in.read(); c != -1; c = in.read()) {
    System.out.write(c);
}
```

> [!note] `connect()` 常常是可选的
> `getInputStream()`、`getOutputStream()`、`getContent()`、`getHeaderField()` 等方法在尚未连接时会**自动触发** `connect()`。显式调用只在「需要精确控制连接时机/先写入再读」时才有必要。

> [!warning] 性能提示
> 示例是**逐字节** `read()`（一次系统调用一个字节），生产代码应包一层 `BufferedInputStream` 或用 `byte[] buf` 批量读。

---

### 5.2.2 通过 URLConnection 写数据

#### 5.2.2.1 八个步骤

| 步 | 动作 |
|---|---|
| ① | 创建 `URL` 对象 |
| ② | 调用 `URL` 的 `openConnection()` 创建 `URLConnection` 对象 |
| ③ | **`setDoOutput(true)`** —— 暗示 `URLConnection` 会被用于输出 |
| ④ | 若也需要读取数据，设置 **`setDoInput(true)`** |
| ⑤ | 创建需要发送的数据 |
| ⑥ | 通过 `getOutputStream()` 获取输出流 |
| ⑦ | **关闭输出流** |
| ⑧ | 通过 `getInputStream()` 获取输入流 |

> [!warning] `setDoOutput` / `setDoInput` 默认值
> `doOutput` 默认 **false**（不写就调 `getOutputStream()` 会抛 `ProtocolException`）；`doInput` 默认 **true**。因此读数据不需要显式 `setDoInput(true)`，但**写数据必须 `setDoOutput(true)`**。设为 true 时，HTTP 请求方法会被隐式切到 `POST`（`GET` 不支持请求体）。

#### 5.2.2.2 示例代码（`mailto:`）

```java
URL u = new URL("mailto:" + args[0]);
URLConnection uc = u.openConnection();
uc.setDoOutput(true);
// 如果无法连接，该方法抛出异常
uc.connect();                                    // 显式连接
OutputStream out = uc.getOutputStream();
for (int c = System.in.read(); c != -1; c = System.in.read()) {
    out.write(c);                                // 把标准输入逐字节写给服务端
}
out.close();
```

> [!warning] 原文步骤与示例不一致（如实标注）
> 正文列出 8 步，但示例**只做了其中的一部分**：未调用 `setDoInput(true)`（第 ④ 步，因默认值已是 true 故无害），也未执行第 ⑧ 步 `getInputStream()` 读取响应。若协议需要服务端回执，必须补上第 ⑧ 步。

> [!note] 为什么第 ⑦ 步「关闭输出流」很关键
> 对 HTTP 而言，关闭 `OutputStream` 标志着**请求体结束**，服务端才能开始处理并返回响应；不关闭就调 `getInputStream()` 可能永久阻塞或得到截断的请求。

---

### 5.2.3 读 vs 写流程对照

| 维度 | 读（5 步） | 写（8 步） |
|---|---|---|
| `setDoOutput` | 不需要（默认 false 即可读） | **必须 `true`** |
| `setDoInput` | 默认 true | 需要回读时设 true（默认已是 true） |
| `connect()` | 可省略（`getInputStream()` 隐式触发） | 示例中**显式调用**（写场景推荐显式） |
| 关键流 | `getInputStream()` | `getOutputStream()` → **close** → `getInputStream()` |
| 典型协议 | HTTP | `mailto:`、HTTP POST |

---

## 复习检查清单

> [!question] 自测（合上原文能答出来才算过关）
> 1. `MalformedURLException` 继承自哪个类？它检查的是语法还是可达性？
> 2. 六个 `URL` 构造器中，哪两个支持相对 URL？哪两个支持自定义 `URLStreamHandler`？
> 3. 不指定端口时，`getPort()` 返回什么？`getDefaultPort()` 呢？
> 4. `openStream()` 与 `getContent()` 的区别是什么？`getContent()` 靠什么决定返回类型？
> 5. 为什么说 `openStream()` 拿不到响应头？想拿头信息该怎么办？
> 6. `URLConnection` 如何获得？它和 `URL` 的包装关系是怎样的？
> 7. 「每个协议都是 `URLConnection` 的子类」—— HTTP 和 FTP 分别对应哪个子类？
> 8. 读取数据的 5 个步骤依次是什么？
> 9. 写入数据的 8 个步骤依次是什么？其中哪一步是 HTTP 下必须的？
> 10. `setDoOutput` 与 `setDoInput` 的默认值各是多少？
> 11. 什么情况下 `connect()` 可以省略？什么情况下建议显式调用？
> 12. 为什么「读 5 步」的写法适合 HTTP 而不适合 FTP？
> 13. `connect()` 除了 Socket 连接，还可能是什么连接？

## 相关笔记

- **URL**
- **URLConnection**
- **HttpURLConnection**
- **Socket**
- [[JavaIO]]
- [[HTTP]]
- **MIME**
- **InputStream**
- **OutputStream**
- **Java网络**
