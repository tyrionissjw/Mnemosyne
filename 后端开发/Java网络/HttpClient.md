---
title: "HttpClient"
source: "18528a36202adc2f.txt"
author: ""
tags:
  - 后端开发
  - Java网络编程
  - HTTP
  - Apache HttpClient
  - 复习笔记
date: 2026-09-23
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 10178
---

# HttpClient

> [!abstract] 主线
> 本文梳理 Apache [[HttpClient]] 的职责边界、请求/响应/实体、连接释放、执行上下文、拦截器、重试、取消、重定向、认证、SSL、字符编码与 Cookie。最重要的阅读前提是：语料混合了 **HttpClient 4.x 风格 API**（`CloseableHttpClient`、`HttpClientContext`）与 **HttpClient 3.1 旧 API**（`HttpState`、`HttpMethod`、`org.apache.commons.httpclient`），概念可复习，代码接口不能跨版本拼接。

> [!warning] 版本混杂
> 后半明确提到 HttpClient 3.1、JVM 1.4、RFC 2109/2965 及旧 `Protocol` API，很多接口已经过时。实现时必须先确认 Maven 坐标与版本，再查对应版本文档；不要直接照搬本语料中的旧 API 或“不校验证书”示例。

## HTTPClient 范围

- 基于 HttpCore 的 HTTP 客户端传输库。
- 采用经典**阻塞IO**模型。
- 对内容语义无感知：负责传输 HTTP 消息，不负责解释业务正文。

> [!note] 定位
> HttpClient 是“可编程 HTTP 传输层”，核心对象是请求、响应、实体、连接与执行策略，而不是页面渲染器。

## HTTPClient不能做什么

HttpClient 不是浏览器，不会：

1. 执行 HTML 内嵌 JavaScript。
2. 渲染或重新排版页面。
3. 理解响应正文的业务含义。
4. 自动提供与 HTTP 传输无关的浏览器功能。
5. 在所有情况下替应用决定 URI、`Content-Type` 或重写策略。

> [!warning] 猜测 Content-Type 不等于可靠
> 即使库在未显式设置时尝试推断，发送方仍应为实体明确给出媒体类型和字符集，接收方也不能仅凭猜测安全解析内容。

## 请求执行

执行请求的基本过程是：构造请求对象 → HttpClient 发送到目标服务器 → 接收并返回响应；传输失败以异常表示。连接获取、路由、报文写入与响应读取通常由库内部完成。

### HTTP 请求

请求行由 **method、request-target（URI）和 HTTP version** 组成。语料列出 HTTP/1.1 常见方法及对应类：

| 方法 | 典型类 | 常见语义 |
|---|---|---|
| GET | `HttpGet` | 获取资源 |
| HEAD | `HttpHead` | 仅获取响应头 |
| POST | `HttpPost` | 提交处理 |
| PUT | `HttpPut` | 创建或整体替换资源 |
| DELETE | `HttpDelete` | 删除资源 |
| TRACE | `HttpTrace` | 诊断请求链路 |
| OPTIONS | `HttpOptions` | 查询通信选项 |

`URIBuilder` 用于分组件创建或修改 URI，可避免手工拼接查询参数导致漏转义、重复 `?`/`&` 等问题。

### HTTP 响应

响应首行由协议版本、状态码、原因短语组成，例如 `HTTP/1.1 200 OK`。状态码决定响应语义；正文是否存在不能只看连接是否成功。

### 处理消息头

HTTP header 描述 `Content-Length`、`Content-Type` 等元数据。HttpClient 支持检索、添加、删除和枚举头；语料推荐用 `HeaderIterator` 高效遍历指定类型的所有头元素。

> [!note] 多值头
> 同名 header 可能出现多次，不能总是假定“取第一个值”就完整。遍历 API 更适合 `Set-Cookie` 等多值场景。

### HTTP实体

实体是请求或响应的 body。通常 POST/PUT 请求带实体，大多数响应带实体；HEAD、`204 No Content`、`304 Not Modified` 等是无正文典型情况，`205 Reset Content` 也不应携带消息正文。

读取入口：

- `HttpEntity#getContent()`：返回 `InputStream`，适合流式消费。
- `HttpEntity#writeTo(OutputStream)`：把全部实体写入目标流。
- `getContentType()`：读取 `Content-Type` 元数据；缺失时返回 `null`。
- `getContentLength()`：缺失或未知时通常返回 `-1`。
- `getContentEncoding()`：语料将其解释为字符编码，但在常见 HttpClient API 中它对应 `Content-Encoding`（如 gzip），**字符集通常从 `Content-Type` 参数取得**。

> [!warning] Content-Encoding 与 charset 不同
> `Content-Encoding: gzip` 描述传输内容编码；`Content-Type: text/plain; charset=UTF-8` 才描述文本字符集。混淆二者会导致错误解压或乱码。

### 确保底层资源释放

消费完响应实体或关闭响应，才能释放底层连接资源。

| 操作 | 结果 | 适用场景 |
|---|---|---|
| 完整消费/关闭实体流 | 尝试让连接回收到**连接池**复用 | 响应体可合理消费完 |
| 直接关闭响应 | 立即终止内容流，连接可能被丢弃 | 只需极少内容，消费剩余数据代价过高 |

`writeTo(OutputStream)` 正常完成时实体已被完整消费；异常路径仍需确保响应与资源关闭。

### 消费实体内容

优先流式使用 `getContent()` 或 `writeTo()`。`EntityUtils` 可一次性转成字符串/字节数组，但会把完整 body 放入内存。

> [!warning] 不受信任的大响应
> 只有来源可信且长度有明确上限时才宜使用 `EntityUtils.toString()` / `toByteArray()`；未知或伪造 `Content-Length` 的大响应可能导致内存压力，应设置连接、响应和业务大小限制并流式处理。

若实体必须重复读取，可用 `BufferedHttpEntity` 缓存原实体；代价是完整内容进入内存。大内容若需重复访问，更适合受控地缓存到磁盘。

### 生成实体内容

| 实体类 | 数据源 | 可重复发送 |
|---|---|---|
| `StringEntity` | 字符串 | 通常可重复 |
| `ByteArrayEntity` | 字节数组 | 可重复 |
| `FileEntity` | 文件 | 可重新打开时可重复 |
| `InputStreamEntity` | 输入流 | 通常不可重复，只能读取一次 |
| `UrlEncodedFormEntity` | 表单参数 | 生成 `application/x-www-form-urlencoded` 内容 |

不可重复实体会影响自动重试：请求体一旦部分发送，底层流可能无法回到开头。

### 响应处理

`ResponseHandler#handleResponse(HttpResponse)` 把“解释响应”和“连接回收”组合起来。使用执行器的 handler 形式时，HttpClient 会在成功或异常路径上协助释放连接，减少忘记关闭响应的风险。

## HttpClient 接口

`HttpClient` 暴露请求执行入口，并允许定制连接管理、重试、重定向、认证和协议拦截策略。

### HttpClient 线程安全

语料称 HttpClient 实现线程安全，建议复用同一实例执行多个请求。更精确地说，应确认**具体实现及其连接管理器**的线程安全契约；常见 `CloseableHttpClient` 实现设计为多线程共享。

> [!note] 复用的价值
> 长生命周期 client 能复用连接池、TLS 会话和配置；为每个请求新建 client 会损失 keep-alive 并增加握手开销。

### HttpClient 资源释放

`CloseableHttpClient` 整体不再使用时必须调用 `close()`，从而关闭关联连接管理器。单次响应需要及时关闭，但不能把“关闭响应”误认为“每次都关闭 client”。

## 1.3 HTTP 执行上下文

`HttpContext` 可保存任意对象，本身不应默认视为线程安全。推荐每个执行线程维护自己的上下文；逻辑相关的连续请求可复用同一个上下文，以传播认证、路由或重定向状态。

执行过程中可放入：

| 属性对象 | 含义 |
|---|---|
| `HttpConnection` | 到目标的实际连接 |
| `HttpHost` | 目标服务器 |
| `HttpRoute` | 完整连接路由 |
| `HttpRequest` | 最终实际发送的请求状态 |
| `HttpResponse` | 实际响应（原文“真是的响应”为“真实的响应”） |
| `Boolean` | 请求是否已完整传输 |
| `RequestConfig` | 本次真实配置 |
| `List` | 执行期间收集的重定向位置 |

默认 HTTP/1.0、HTTP/1.1 直连请求常用相对 URI；通过非隧道代理时，请求目标可能为绝对 URI。`HttpClientContext` 是访问这些上下文属性的类型安全适配器。

> [!warning] 上下文的共享边界
> “相关请求复用同一 context”不等于“多个线程并发共享”。会话状态应按逻辑会话隔离，并由单线程串行使用或显式同步。

## 1.4 HTTP协议拦截器

协议拦截器在消息发送前或接收后读取、修改特定 header，并可通过 `HttpContext` 协作传递状态。

1. 无依赖拦截器的顺序通常不重要。
2. 有前后依赖时，必须按预期执行顺序注册。
3. 类似 Servlet，拦截器实例可能被多线程共享，不应保存每请求可变实例字段；状态放入 context，或显式同步。
4. 本地 context 可跟踪一组连续请求的处理状态。

> [!note] 典型用途
> 统一添加 trace ID、User-Agent、鉴权 header，或记录响应指标；但不要在共享字段中保存当前请求对象。

## 1.5 幂等方法

**幂等性**表示同一操作执行一次与执行多次的预期效果相同。客户端必须准备面对因网络不确定性导致的重复执行，可使用唯一事务 ID、幂等键或服务端去重。

- HttpClient 不会从业务逻辑错误或普通 HTTP 错误状态中自动“修复”。
- 它可自动重试被判定为幂等的方法。
- 若请求尚未完全传输，某些因传输异常失败的请求也可能被重试。

> [!warning] 方法名不能替代业务语义
> 即使 GET/PUT 在规范语义上应幂等，服务端错误实现仍可能产生副作用；POST 也可借助 idempotency key 实现安全重试。自动重试前还要确认请求实体可重复发送。

#### 1.5.1 请求重试方法

语料使用 `HttpRequestRetryHandler` 作为自定义异常恢复入口。策略至少要考虑：异常类型、已尝试次数、请求是否幂等、请求是否已发送、实体能否重复以及目标是否允许重放。

## 1.6 取消请求

旧式 `HttpUriRequest#abort()` 可从其他线程中止执行，使阻塞 I/O 的执行线程通过 `InterruptedIOException` 解除阻塞。

> [!warning] API 版本差异
> `abort()` 属于特定旧版本 API，新版本可能采用取消 future、关闭执行作用域或其他机制。不要只凭本语料假设当前依赖仍有该方法。

取消用于目标过载、客户端并发过高或请求超过业务截止时间；它不替代连接超时、读超时和从连接池获取连接的超时配置。

## 1.7 重定向处理

HttpClient 可自动处理规范允许的重定向，并允许注入自定义 `RedirectStrategy`。执行过程中可能重写请求 URI；`URIUtils#resolve` 可把相对位置解析为绝对 URI并处理 fragment。

> [!warning] 重定向会改变安全边界
> 重定向到不同 host/scheme 时应谨慎携带 `Authorization`、Cookie 和请求体。语料关于“303 POST、PUT 转 GET”的表述不够清晰；实际行为必须以具体状态码、方法和所用版本策略为准。

## HTTP Client User Guide

以下部分明显来自 HttpClient 3.1 时代，保留其知识结构，同时标注现代使用时的版本风险。

### 认证

语料列出 Basic、Digest、NTLM 三类服务器/代理认证。认证选择不仅看“能否成功”，还要看凭证暴露、TLS、连接绑定和算法现状。

#### Server Authentication

旧 API 把凭证存入 `HttpState`，使用 `setCredentials(AuthScope, Credentials)` / `getCredentials(...)`；`HttpMethod#setDoAuthentication(boolean)` 可按方法实例关闭自动认证。

##### Preemptive Authentication

抢先认证在服务端发出 `401` challenge 前就发送 Basic 凭证，可少一次认证往返，但要求为目标主机/代理准备匹配凭证。

> [!warning] 抢先发送的代价
> 仅在明确限定 host、port、realm 且使用 HTTPS 时考虑。默认凭证匹配范围过大，会把秘密主动发给不可信目标。

##### Security aspects of server authentication

避免生产中使用 `AuthScope.ANY` 或 host/realm 为 `null` 的宽泛默认凭证。凭证范围应最小化，重定向后还要重新判断目标是否可信。

#### Proxy Authentication

代理认证与服务器认证流程类似，但凭证独立存储。旧 API 使用 `setProxyCredentials(...)` / `getProxyCredentials(...)`，不可把代理凭证与源站凭证混用。

#### Authentication Schemes

##### Basic

Basic 把用户名密码组合后 Base64 编码，**不是加密**；没有 TLS 时可被窃听。它兼容性高，旧 API 使用 `UsernamePasswordCredentials`。

##### Digest

Digest 使用服务端 nonce 和摘要响应，通常不直接发送明文密码。原文“使用 nonce 加密”不准确，它是 challenge-response 摘要机制；安全性仍取决于算法、参数和实现，不能替代 TLS。

##### NTLM(NT Lan Manager)

旧文档中 NTLM 使用 `NTCredentials`，以 domain 而非 realm 为主要环境信息，并强调它绑定连接而不是单个请求，因此依赖持久连接。语料还声称不能同时用于代理与服务器认证、HTTP/1.0 无 keep-alive 时不可用，这些均是旧实现限制。

> [!warning] 原文拼写与时效
> 多处 `NLTM` 应为 `NTLM`。关于 NTLMv1/v2、IIS 和安全强度的结论来自旧版本，不能作为现代安全选型依据；NTLMv1 已不应被视为安全方案。

##### 替代身份认证

旧版默认优先级为 `NTLM → Digest → Basic`，可通过 `http.auth.scheme-priority` 调整。选择时应优先满足当前安全基线，而不是仅追求协商成功。

##### 定制认证方法

旧版流程：实现 `AuthScheme` → 用 `AuthPolicy.registerAuthScheme()` 注册 → 加入 `AuthPolicy.AUTH_SCHEME_PRIORITY`。这些类属于旧 API，现代版本应查对应认证 scheme registry/credentials provider 机制。

#### 认证限制

语料记录两项历史限制：依赖持久连接的认证不支持 JVM 1.4 以下；旧 HttpClient 对 NTLMv1 支持有限、对 NTLMv2/IIS 支持存在问题。它们应作为版本史信息，不应直接套用于现代 JDK/HttpClient。

### SSL

HttpClient 通过 JSSE 支持 HTTPS（SSL/TLS）。底层负责 TLS socket、握手和经代理建立隧道等传输细节。

#### Standard SSL in HttpClient

JSSE 可用后，HTTPS 的请求模型与 HTTP 基本一致，但会增加证书校验、主机名校验与 TLS 握手。经 HTTP 代理访问 HTTPS 通常需要 CONNECT 隧道，是否透明由路由与代理配置决定。

#### Customizing SSL in HttpClient

旧版定制步骤是：实现 `SecureProtocolSocketFactory` → 构造 `Protocol("https", factory, 443)` → 配给 `HostConfiguration` 或用 `Protocol.registerProtocol()` 注册。

定制动机包括企业 CA、双向 TLS 或替换 JSSE 实现；“接受自签名/不可信证书”不能通过关闭校验草率解决，应把受信 CA 正确加入 trust store，并保留主机名校验。

#### 在Http Client中定制SSL的实例

语料列出旧实现：

| 类 | 用途 | 风险提示 |
|---|---|---|
| `EasySSLProtocolSocketFactory` | 接受自签名证书 | 可能弱化信任验证，不宜生产默认使用 |
| `StrictSSLProtocolSocketFactory` | 可执行主机名验证 | 应启用严格主机名验证 |
| `AuthSSLProtocolSocketFactory` | 配置客户端/服务端双向认证 | 适合**双向TLS**，需安全管理私钥 |

> [!warning] 防止中间人攻击
> “握手成功”不代表连接到正确主机。证书链信任与 hostname verification 必须同时成立；关闭任一项都可能遭受**中间人攻击**。

#### Known limitations and problems

旧文档记录 IBM WebSphere/IBM JSSE 的兼容问题：`Socket.getSendBufferSize()` 可能抛 `SocketException: "Socket closed"`；建议 WebSphere 至少为 4.0.6、5.0.2.2、5.1.0 之后版本且 IBM JSSE 高于 1.0.3。该信息仅具历史参考价值。

### 字符编码

#### HTTP Headers

语料建议 header 使用 US-ASCII，Cookie 也限 US-ASCII。现代 HTTP 头字段的合法字符与具体 RFC、字段语法相关；不要在 header 中直接塞任意 Unicode，应按字段规范编码。

#### Request/Response Body

正文字符集应在 `Content-Type` 中声明，例如 `text/plain; charset=UTF-8`。旧文档称默认 `ISO-8859-1`，这是历史规则；现代媒体类型与库版本可能不再统一采用该默认值，应显式声明 UTF-8 并按响应 header 解析。

#### URLs

旧 RFC 1738 语境要求 URL 使用 ASCII 表达，不可直接表示的字节进行 percent-encoding。现代实践应区分 URI 组件：先用明确字符集（通常 UTF-8）编码字符，再对路径段、查询参数分别做百分号编码；不要对整个 URL 重复编码。

> [!warning] 原文字符笔误
> “8为字节”应为“8 位字节”，“octets OO-1F”中的 `OO` 应为十六进制 `00`，“区间中的自己”应为“区间中的字节”。

### Cookie

HttpClient 可接收服务端 Cookie，并在后续匹配请求中自动回送，也可由应用手动管理。由于历史规范与大量非标准实现冲突，旧版提供多种 Cookie policy。

#### 支持的规范

##### RFC2109

语料称它是第一个 W3C 发布且为 HttpClient 3.1 默认的 Cookie 规范；许多服务端实现不完整，因此当时可能需要兼容策略。

##### RFC2965

用于修正 RFC2109，引入 `Set-Cookie2`，并具有端口敏感等规则。该规范属于历史方案，现代实现通常遵循更新的 RFC 6265 系列。

##### Netscape Draft

最早期的 Cookie 草案，是后续规范的重要来源，兼容旧站点时可能遇到。

##### Browser Compatibility

兼容模式容忍不完全合规的服务端。旧参数 `http.protocol.single-cookie-header=true` 可把多个 Cookie 放入一个请求头以提高当时的站点兼容性。

##### Ignore Cookies

忽略 Cookie 策略完全关闭自动 Cookie 接收与回送，适合无状态调用或由应用自行管理会话的场景。

> [!note] Cookie 安全检查
> 自动 Cookie 管理仍必须遵守 Domain、Path、Secure、HttpOnly、SameSite 等约束；本语料只覆盖旧规范概览，未完整描述现代 Cookie 安全属性。

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. HttpClient 与浏览器的职责边界是什么？
> 2. 请求行和响应状态行分别由哪些部分组成？
> 3. 哪些请求/响应通常没有实体？
> 4. `Content-Encoding` 与 `Content-Type` 中的 charset 有何区别？
> 5. 完整消费实体与直接关闭响应对连接复用有何不同？
> 6. 为什么不应对未知长度响应随意使用 `EntityUtils`？
> 7. 哪些实体可重复发送，`InputStreamEntity` 为什么影响重试？
> 8. 为什么应复用 `CloseableHttpClient`，又何时关闭 client？
> 9. `HttpContext` 为什么适合连续相关请求却不宜无同步并发共享？
> 10. 协议拦截器为什么不应保存每请求实例字段？
> 11. 自动重试应同时检查哪些传输与业务条件？
> 12. 请求取消与连接/读取超时分别解决什么问题？
> 13. 重定向时为何要谨慎处理 Authorization、Cookie 和请求体？
> 14. Basic、Digest、NTLM 的核心差异是什么？
> 15. Preemptive Authentication 为什么必须限制凭证作用域？
> 16. TLS 中证书链信任和主机名校验为什么缺一不可？
> 17. URI 中非 ASCII 字符应如何处理，为什么不能整串重复编码？
> 18. 这份语料混合了哪两代 HttpClient API，使用前应如何确认版本？

## 相关笔记

- [[HTTP]]
- **Apache HttpClient**
- **HTTP Entity**
- **连接池**
- **阻塞IO**
- **HTTP重试**
- **幂等性**
- **HTTP重定向**
- **HTTP认证**
- **TLS**
- **双向TLS**
- **Cookie**
- **字符编码**
- **URI编码**
