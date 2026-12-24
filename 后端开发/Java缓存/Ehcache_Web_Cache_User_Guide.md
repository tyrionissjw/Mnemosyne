---
title: Ehcache Web Cache User Guide
source: "d8bfe46a98ef2ad5.txt"
author: "Software AG"
tags:
  - 后端开发
  - Java
  - 缓存
  - Ehcache
  - JavaWeb
  - 复习笔记
date: 2026-09-23
type: review-note
pages: 18
status: 精读完成
rating: 重点复习
source_chars: 19734
---

# Ehcache Web Cache User Guide

> [!abstract] 全文主线
> **Ehcache 2.10.4（Innovation Release，2017-04）官方 Web 缓存模块用户指南**，只有 **18 页、4 章**：
> **1 About the Web Cache Module**（p5）—— 组件与概念：`SimplePageCachingFilter`、`SimplePageFragmentCachingFilter`、`SimpleCachingHeadersPageCachingFilter`，以及 **Keys / 缓存名配置 / 并发 miss / Gzip / 缓存头 / init-params / 重入** 七个关键点；
> **2 Caching Web Pages and Page Fragments**（p9）—— 用例 + **三步配置**（web.xml 加 filter → ehcache.xml 配 cache → 重启）；
> **3 Sample web.xml Configuration**（p13）—— 一份完整示例（3 个 filter + ehcache.xml）；
> **4 CachingFilter Exceptions**（p17）—— 4 类异常。
>
> 一句话总纲：**页面缓存 = 一个 [[Servlet]] Filter + 一份 ehcache.xml，零代码改动**；核心收益是 **"现代硬件可从页面缓存每秒交付 5000+ 页面"**，且**内置 gzip** 让存储与网络传输都高效。

> [!note] 适用范围与版本
> - **This document applies to Ehcache Version 2.10.4 and to all subsequent releases.**（适用于 2.10.4 及之后所有发布版本）
> - Document ID：**`EHC-WCUG-2104-20170419`**
> - 版权：**© 2010-2017 Software AG, Darmstadt, Germany**（及 Software AG USA Inc.）
> - 许可：使用须遵守 Software AG 的许可条件，见 `http://softwareag.com/licenses`。

> [!warning] 语料说明与原文笔误（照实标注）
> - 语料为 **PDF 抽取文本**，`<<<PAGE n>>>` 为页码标记；**第 4、12、16 页为空白页**（只有页眉/页脚），**第 3 页为目录**。
> - PDF 抽取导致的字符缺陷：连字符 `ﬁ`（如 `speciﬁcations`、`diﬀerence`）与 **`hp://`**（应为 `http://`，`tt` 被抽取为单个字符）—— 这些属于抽取产物，**引用 URL 时应还原为 `http://softwareag.com/licenses`**。
> - **第 18 页把 `ResponseHeadersNotModifiableException` 列了两次**：第一次写「**Same as "FilterNonReentrantException"**」（**明显错误**），第二次才给出正确解释（与 gzip 响应头相关）。**原文自相矛盾，见 4.2 的 warning，不替它圆过去。**
> - 第 15 页的 `ehcache.xml` 示例存在排版错误：**`<defaultCache ... />` 之后多出一个 ` />`**；开头标签写作 **`<Ehcache ...>`**（大写 E）而结尾是 **`</ehcache>`**（小写）—— XML 标签大小写敏感，**照抄无法解析**。
> - 第 14 页 `web-app` 的 `xsi:schemaLocation` **只写了命名空间、缺少 xsd 文件路径**（对比第 10 页有 `web-app_2_5.xsd`）。
> - 第 15 页还配置了一个 **`SimpleCachingHeadersTimeoutPageCachingFilter`** 缓存，但**第 14 页的 web.xml 里并没有对应的 filter 声明** —— 示例之间不对应，照实标注。

---

### 1 About the Web Cache Module（p5）

> [!tip] 本章定位
> 概念章。把「有哪些 filter、key 怎么算、怎么命名缓存、并发 miss 怎么处理、gzip 与缓存头、可配参数、重入陷阱」一次讲完。

#### Introduction（p6）

- **Ehcache provides a set of general purpose web caching filters in the `ehcache-web` module.**
- **Using these can make an amazing difference to web application performance.**
- **性能数据：A typical server can deliver `5000+` pages per second from the page cache.**
- **With built-in gzipping, storage and network transmission is highly efficient.**
- **为什么适合落盘：Cache pages and fragments make excellent candidates for `[[DiskStore]]` storage, because the object graphs are simple and the largest part is already a `byte[]`.**

> [!note] 关键结论（背下来）
> 两条硬理由支撑"页面缓存非常适合 **DiskStore**"：
> 1. **对象图简单**（没有深层引用）；
> 2. **最大的那一块本来就是 `byte[]`**（序列化/存储成本极低）。

#### Components and Concepts（p6）

##### SimplePageCachingFilter（p6）

- **The `SimplePageCachingFilter` is a simple caching filter suitable for caching compressible HTTP responses such as HTML, XML or JSON.**
- **It uses a singleton `[[CacheManager]]` created with the default factory method. Override to use a different `CacheManager`.**
- **适用条件（两条）：**
  - **complete responses (i.e. not fragments)** —— 完整响应，**不是片段**；
  - **a content type suitable for gzipping**，例如 **text** 或 **text/html**。
- **For fragments see `SimplePageFragmentCachingFilter`（p8）。**

> [!warning] 易错点
> `SimplePageCachingFilter` **只适用于完整响应**。片段（fragment）必须用 `SimplePageFragmentCachingFilter`，否则 gzip 后的片段无法再拼接。

##### Keys（p6）

- **Pages are cached based on their key.**
- **The key for this cache is the URI followed by the query string.**
- 示例：**`/admin/SomePage.jsp?id=1234&name=Beagle`**

**这种 key 方案的两个特性**

| 特性 | 说明 |
|---|---|
| **优点** | **It is independent of host name and port number** ⇒ **适用于"多个域名返回相同内容"或"用户通过不同端口访问"的场景** |
| **缺点/坑** | **A problem can occur with tracking software, where unique ids are inserted into request query strings. Because each request generates a unique key, there will never be a cache hit.** |

**坑的解法**

> **For these situations it is better to parse the request parameters and override `calculateKey(javax.servlet.http.HttpServletRequest)` with an implementation that takes account of only the significant ones.**
>
> （即：**重写 `calculateKey(HttpServletRequest)`，只把"有意义"的参数纳入 key**，忽略追踪用的唯一 id。）

> [!warning] 易错点（生产常见事故）
> 埋点/广告追踪参数（如 `?sessionId=xxx`、`?_=timestamp`）会让 **key 每次都不同 ⇒ 命中率恒为 0，缓存形同虚设**。务必重写 `calculateKey()`。

##### Configuring the Cache Name（p7）

- **A cache entry in `ehcache.xml` should be configured with the name of the filter.**
- **Names can be set using the init-param `cacheName`, or by sub-classing this class and overriding the name.**

| 配置方式 | 做法 |
|---|---|
| ① | **`ehcache.xml` 中的 `<cache name="...">` 使用 filter 的名字** |
| ② | **用 init-param `cacheName` 指定** |
| ③ | **子类化该类并重写 name** |

##### Concurrent Cache Misses（p6-7）

- **A cache miss will cause the filter chain, upstream of the caching filter, to be processed.**
- **To avoid threads requesting the same key to do useless duplicate work, these threads block behind the first thread.**
- **The thread timeout can be set to fail after a certain wait by setting the init-param `blockingTimeoutMillis`.**
- **By default threads wait indefinitely.**
- **风险：In the event upstream processing never returns, eventually the web server may get overwhelmed with connections it has not responded to.**
- **设了超时之后：the waiting threads will only block for the set time, and then throw a `net.sf.ehcache.constructs.blocking.LockTimeoutException`.**
- **Under either scenario an upstream failure will still cause a failure.**

| 场景 | 行为 |
|---|---|
| **默认（不设 `blockingTimeoutMillis`）** | **线程无限期等待**；上游永不返回 ⇒ **Web 服务器被未响应的连接压垮** |
| **设了 `blockingTimeoutMillis`** | 等待线程只阻塞设定时长，然后抛 **`net.sf.ehcache.constructs.blocking.LockTimeoutException`** |
| **两者共同点** | **上游失败仍然会导致失败**（超时只是"快速失败"，不改变失败结局） |

> [!note] 关键结论
> 这是典型的 **"**缓存击穿**（dog-pile / stampede）防护"**：**同一 key 的并发 miss 只让第一个线程去上游，其余阻塞等待**。设 `blockingTimeoutMillis` 的目的是 **fail fast**，避免无限等待拖垮服务器。

##### Gzipping（p7）

- **Significant network efficiencies, and page loading speedups, can be gained by gzipping responses.**

**能否 gzip 取决于两点**

| # | 条件 | 细节 |
|---|---|---|
| 1 | **Whether the user agent can accept GZIP encoding** | **This feature is part of HTTP/1.1**。若浏览器支持 gzip，会在 HTTP 头中声明。**All common browsers except IE 5.2 on Macintosh are capable of accepting gzip encoding. Most search engine robots do not accept gzip encoding.** |
| 2 | **Whether the user agent has advertised its acceptance of gzip encoding** | **This is on a per request basis**。若本次请求接受 gzip 响应，必须在 HTTP 请求头中包含：**`Accept-Encoding: gzip`** |

**存储与解压策略（核心考点）**

> **Responses are automatically gzipped and stored that way in the cache.**
> **For requests which do not accept gzip encoding, the page is retrieved from the cache, ungzipped and returned to the user agent.**
> **The ungzipping is high performance.**

⇒ **缓存里存的是 gzip 后的字节**；对不接受 gzip 的客户端，取出后**解压再返回**，解压性能很高。

> [!warning] 易错点
> 「只有 IE 5.2 on Macintosh 这一常见浏览器不支持 gzip」「**大多数搜索引擎爬虫不接受 gzip**」—— 后者意味着**爬虫流量不会享受 gzip 带宽优化**。

##### Caching Headers（p7）

- **The `SimpleCachingHeadersPageCachingFilter` extends `SimplePageCachingFilter` to provide the HTTP cache headers: `ETag`, `Last-Modified` and `Expires`.**
- **It supports conditional GET.**
- **Because browsers and other HTTP clients have the expiry information returned in the response headers, they do not even need to request the page again. Even once the local browser copy has expired, the browser will do a conditional GET.**

**那为什么还要用不带这些头的 `SimplePageCachingFilter`？（原文自问自答，核心考点）**

> **The answer is that in some caching scenarios you may wish to remove a page before its natural expiry.**
> **Consider a scenario where a web page shows dynamic data. Under Ehcache the `Element` can be removed at any time. However if a browser is holding expiry information, those browsers will have to wait until the expiry time before getting updated.**
> **The caching in this scenario is more about defraying server load rather than minimizing browser calls.**

| Filter | 是否设置 `ETag`/`Last-Modified`/`Expires` | 适用场景 |
|---|---|---|
| **`SimplePageCachingFilter`** | **不设置** | **需要随时主动删除页面**（动态数据）；目标是**分摊服务器负载**而非减少浏览器请求 |
| **`SimpleCachingHeadersPageCachingFilter`** | **设置**，支持 conditional GET | 希望**浏览器本地缓存生效、连请求都不发** |

> [!note] 与 [[Commons-HttpClient]] 11.5 的呼应
> `SimpleCachingHeadersPageCachingFilter` 写出的 `ETag` / `Last-Modified`，正是条件 GET 里 `If-None-Match` / `If-Modified-Since` 的**服务端来源**；命中未变更时返回 **304**。

##### Init-Params（p7-8）

**The following init-params are supported:**

| init-param | 含义 |
|---|---|
| **`cacheName`** | **the name in `ehcache.xml` used by the filter** |
| **`blockingTimeoutMillis`** | **the time, in milliseconds, to wait for the filter chain to return with a response on a cache miss. This is useful to fail fast in the event of an infrastructure failure.** |
| **`varyHeader`（p8）** | **set to `true` to set `Vary:Accept-Encoding` in the response when doing Gzip. This header is needed to support HTTP proxies however it is off by default.** |

```xml
<init-param>
  <param-name>varyHeader</param-name>
  <param-value>true</param-value>
</init-param>
```

> [!warning] 易错点
> - **`varyHeader` 默认是关闭（off）的** —— 若要让 **HTTP 代理**正确区分 gzip/非 gzip 版本，**必须显式设为 `true`**，否则代理可能把 gzip 内容发给不接受 gzip 的客户端。
> - 第 14 页的示例中还出现了 **`suppressStackTrace`**（值 `false`）这一 init-param，但它**没有出现在 p7-8 的 init-params 清单里** —— 原文清单不完整，照实标注。

##### Re-entrance（p8）

- **Care should be taken not to define a filter chain such that the same `CachingFilter` class is reentered.**
- **The `CachingFilter` uses the `BlockingCache`. It blocks until the thread which did a `get` which results in a `null` does a `put`.**
- **If reentry happens, a second `get` happens before the first `put`. The second `get` could wait indefinitely.**
- **This situation is monitored and if it happens, an `IllegalStateException` will be thrown.**

> [!warning] 易错点（重入死锁）
> 链式结构：**`get` 返回 null 的线程必须随后 `put`**，其他线程才解除阻塞。**若同一个 `CachingFilter` 被重入，第二次 `get` 发生在第一次 `put` 之前 ⇒ 可能无限等待。**
> Ehcache 会**监控**这种情况并抛 **`IllegalStateException`**（具体子类见第 4 章的 `FilterNonReentrantException`）。

##### SimplePageFragmentCachingFilter（p8）

- **The `SimplePageFragmentCachingFilter` does everything that `SimplePageCachingFilter` does, except it never gzips, so the fragments can be combined.**
- **There is a variant of this filter which sets browser caching headers, because that is only applicable to the entire page.**

| Filter | gzip | 用途 |
|---|---|---|
| `SimplePageCachingFilter` | **会 gzip** | 完整页面 |
| **`SimplePageFragmentCachingFilter`** | **从不 gzip** | **页面片段**（不 gzip 才能与其它片段拼接） |

> [!note] 关键结论
> 「**设置浏览器缓存头**」这件事**只对完整页面有意义**（`ETag`/`Expires` 描述的是整个资源），所以 `SimplePageFragmentCachingFilter` 有**一个变体**才提供这些头 —— 片段本身不设。

---

### 2 Caching Web Pages and Page Fragments（p9）

> [!tip] 本章定位
> 实操章：**三步配置 + 各步的完整 XML**。

#### Sample Use Case（p10）

| | 内容 |
|---|---|
| **Problem** | **You'd like to improve the time it takes to return a page from your web application. Many of the pages in your application are not time- or user-specific and can be cached for a period of time.** |
| **Solution** | **Cache the entirety of the web page, or a fragment of the web page, for a period of time. Rather than having to generate the page on each page hit, it will be served out of the cache.** |
| **收益** | **Modern application hardware is able to serve as many as `5,000` pages per second, affording a significant speedup for pages that are frequently read but infrequently change.** |

> [!note] 数字对照
> p6 说 **"5000+ pages per second"**，p10 说 **"as many as 5,000 pages per second"** —— 两处口径一致（约 5000 页/秒），适用于**读多写少**的页面。

#### Steps for Caching Web Pages（p10）

**核心前提（重要）**

> **Caching web pages does not require any code changes. Your application server should support servlet filtering already. Simply update your `web.xml` file, re-deploy, and you should see the speedup right away.**

**三个基本步骤（假设已安装 Ehcache）**

1. **Configure a servlet page filter in `web.xml`.**
2. **Configure an appropriate cache in `ehcache.xml`.**
3. **Start (or re-start) your application.**

##### Step 1 - Add a filter to your web.xml

```xml
<web-app xmlns="http://java.sun.com/xml/ns/javaee"
     xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
     xsi:schemaLocation="http://java.sun.com/xml/ns/javaee
     http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd "
     version="2.5">
  <filter>
    <filter-name>SimplePageCachingFilter</filter-name>
    <filter-class>net.sf.ehcache.constructs.web.filter.SimplePageCachingFilter
    </filter-class>
  </filter>
  <!-- This is a filter chain. They are executed in the order below.
  Do not change the order. -->
  <filter-mapping>
    <filter-name>SimplePageCachingFilter</filter-name>
    <url-pattern>/*</url-pattern>
  </filter-mapping>
</web-app>
```

| 要点 | 说明 |
|---|---|
| **filter-class** | **`net.sf.ehcache.constructs.web.filter.SimplePageCachingFilter`** |
| **`<url-pattern>/*</url-pattern>`** | 缓存**所有**请求 |
| **顺序注释** | **"This is a filter chain. They are executed in the order below. Do not change the order."** ⇒ **filter-mapping 的声明顺序即执行顺序，不要改** |

##### Step 2 - Configure an ehcache.xml

```xml
<ehcache xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:noNamespaceSchemaLocation="../../main/config/ehcache.xsd">
    <cache name="SimplePageCachingFilter"
           maxEntriesLocalHeap="10000"
           maxEntriesLocalDisk="1000"
           eternal="false"
           overflowToDisk="true"
           timeToIdleSeconds="300"
           timeToLiveSeconds="600"
           memoryStoreEvictionPolicy="LFU"
            />
</ehcache>
```

**"合理默认缓存"的参数逐条解释（必背）**

| 属性 | 值 | 含义 |
|---|---|---|
| **`name`** | **`SimplePageCachingFilter`** | **必须与 filter 名一致**（见 1.2.3） |
| **`maxEntriesLocalHeap`** | **`10000`** | 堆内最多 10000 条 |
| **`maxEntriesLocalDisk`** | **`1000`** | 磁盘最多 1000 条 |
| **`eternal`** | **`false`** | **非永久**（会过期） |
| **`overflowToDisk`** | **`true`** | **溢出到磁盘**（呼应 p6「页面非常适合 DiskStore」） |
| **`timeToIdleSeconds`** | **`300`** | 空闲 **300 秒**（5 分钟）过期 |
| **`timeToLiveSeconds`** | **`600`** | 存活 **600 秒**（10 分钟）过期 |
| **`memoryStoreEvictionPolicy`** | **`LFU`** | **最少使用（Least Frequently Used）** 淘汰策略 |

> [!warning] 易错点
> **`<cache name="...">` 必须与 filter 的 `cacheName`（默认 = filter 类名/filter-name）严格一致**，否则 filter 找不到自己的缓存。本例 filter-name 就叫 `SimplePageCachingFilter`，与 `<cache name>` 完全对应。

##### Step 3 - Start your application server

> **Now start your application server. Pages should be cached.**

---

### 3 Sample web.xml Configuration（p13）

> [!tip] 本章定位
> 完整示例：**3 个 filter + 对应的 ehcache.xml**，演示「整页 / 片段 / 带缓存头」三种用法共存。

#### Example web.xml Configuration（p14）

```xml
<web-app xmlns="http://java.sun.com/xml/ns/javaee"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xsi:schemaLocation="http://java.sun.com/xml/ns/javaee
version="2.5">
 <filter>
<filter-name>CachePage1CachingFilter</filter-name>
<filter-class>net.sf.ehcache.constructs.web.filter.SimplePageCachingFilter
</filter-class>
<init-param>
 <param-name>suppressStackTrace</param-name>
 <param-value>false</param-value>
</init-param>
<init-param>
 <param-name>cacheName</param-name>
 <param-value>CachePage1CachingFilter</param-value>
</init-param>
 </filter>
 <filter>
<filter-name>SimplePageFragmentCachingFilter</filter-name>
<filter-class>
net.sf.ehcache.constructs.web.filter.SimplePageFragmentCachingFilter
</filter-class>
<init-param>
 <param-name>suppressStackTrace</param-name>
 <param-value>false</param-value>
</init-param>
<init-param>
 <param-name>cacheName</param-name>
 <param-value>SimplePageFragmentCachingFilter</param-value>
</init-param>
 </filter>
 <filter>
<filter-name>SimpleCachingHeadersPageCachingFilter</filter-name>
<filter-class>
net.sf.ehcache.constructs.web.filter.SimpleCachingHeadersPageCachingFilter
</filter-class>
<init-param>
 <param-name>suppressStackTrace</param-name>
 <param-value>false</param-value>
</init-param>
<init-param>
 <param-name>cacheName</param-name>
 <param-value>CachedPage2Cache</param-value>
</init-param>
 </filter>
 <!-- This is a filter chain. They are executed in the order below.
      Do not change the order. -->
 <filter-mapping>
<filter-name>CachePage1CachingFilter</filter-name>
<url-pattern>/CachedPage.jsp</url-pattern>
<dispatcher>REQUEST</dispatcher>
<dispatcher>INCLUDE</dispatcher>
<dispatcher>FORWARD</dispatcher>
 </filter-mapping>
 <filter-mapping>
<filter-name>SimplePageFragmentCachingFilter</filter-name>
<url-pattern>/include/Footer.jsp</url-pattern>
 </filter-mapping>
 <filter-mapping>
<filter-name>SimplePageFragmentCachingFilter</filter-name>
<url-pattern>/fragment/CachedFragment.jsp</url-pattern>
 </filter-mapping>
 <filter-mapping>
<filter-name>SimpleCachingHeadersPageCachingFilter</filter-name>
<url-pattern>/CachedPage2.jsp</url-pattern>
 </filter-mapping>
```

**三个 filter 的映射关系（核心考点）**

| filter-name | filter-class | cacheName | url-pattern | dispatcher |
|---|---|---|---|---|
| **`CachePage1CachingFilter`** | `SimplePageCachingFilter` | **`CachePage1CachingFilter`** | **`/CachedPage.jsp`** | **`REQUEST` / `INCLUDE` / `FORWARD`** |
| **`SimplePageFragmentCachingFilter`** | `SimplePageFragmentCachingFilter` | **`SimplePageFragmentCachingFilter`** | **`/include/Footer.jsp`** 与 **`/fragment/CachedFragment.jsp`**（两条 mapping） | 未指定 |
| **`SimpleCachingHeadersPageCachingFilter`** | `SimpleCachingHeadersPageCachingFilter` | **`CachedPage2Cache`** | **`/CachedPage2.jsp`** | 未指定 |

> [!note] 关键结论：`cacheName` 与 `filter-name` 可以不同
> 第二个 filter 的 `cacheName` 就叫 `SimplePageFragmentCachingFilter`；第三个 filter 名字是 `SimpleCachingHeadersPageCachingFilter`，但它用的缓存叫 **`CachedPage2Cache`** —— 说明 **`cacheName` 是解耦的**：**filter 名决定 filter，cacheName 决定用哪个 ehcache cache**。

**dispatcher 的三种取值（与 [[Servlet]] 转发/include 对应）**

| dispatcher | 触发时机 |
|---|---|
| **`REQUEST`** | 客户端直接请求 |
| **`INCLUDE`** | 通过 `RequestDispatcher#include` 引入（对应 [[JSP]] 的 `jsp:include`） |
| **`FORWARD`** | 通过 `RequestDispatcher#forward` 转发 |

> [!warning] 原文笔误与缺失（照实标注）
> 1. `xsi:schemaLocation` **只写了命名空间，缺少 xsd 路径**（对比 p10 的 `web-app_2_5.xsd`）⇒ 该 `web-app` 头不完整。
> 2. `suppressStackTrace` 这个 init-param **未出现在 p7-8 的 init-params 清单中**（清单只列了 `cacheName`、`blockingTimeoutMillis`、`varyHeader`）。
> 3. **只有第一个 filter-mapping 显式写了 `<dispatcher>`**，另外两个未写 —— 默认行为此处原文未说明，不臆断。

**配套的 ehcache.xml（p15）**

```xml
<Ehcache xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xsi:noNamespaceSchemaLocation="../../main/config/ehcache.xsd">
<diskStore path="auto/default/path"/>
 <defaultCache
   maxEntriesLocalHeap="10"
   eternal="false"
   timeToIdleSeconds="5"
   timeToLiveSeconds="10">
   <persistence strategy="localTempSwap"/>
   />
  <!-- Page and Page Fragment Caches -->
<cache name="CachePage1CachingFilter"
  maxEntriesLocalHeap="10"
  eternal="false"
  timeToIdleSeconds="10000"
  timeToLiveSeconds="10000">
  <persistence strategy="localTempSwap"/>
</cache>
<cache name="CachedPage2Cache"
  maxEntriesLocalHeap="10"
  eternal="false"
  timeToLiveSeconds="3600">
  <persistence strategy="localTempSwap"/>
</cache>
<cache name="SimplePageFragmentCachingFilter"
  maxEntriesLocalHeap="10"
  eternal="false"
  timeToIdleSeconds="10000"
  timeToLiveSeconds="10000">
  <persistence strategy="localTempSwap"/>
</cache>
<cache name="SimpleCachingHeadersTimeoutPageCachingFilter"
  maxEntriesLocalHeap="10"
  eternal="false"
  timeToIdleSeconds="10000"
  timeToLiveSeconds="10000">
  <persistence strategy="localTempSwap"/>
</cache>
</ehcache>
```

**四个 cache 的参数对照**

| cache name | maxEntriesLocalHeap | eternal | timeToIdleSeconds | timeToLiveSeconds | persistence |
|---|---|---|---|---|---|
| **`defaultCache`** | 10 | false | **5** | **10** | `localTempSwap` |
| **`CachePage1CachingFilter`** | 10 | false | **10000** | **10000** | `localTempSwap` |
| **`CachedPage2Cache`** | 10 | false | **（未设置）** | **3600** | `localTempSwap` |
| **`SimplePageFragmentCachingFilter`** | 10 | false | **10000** | **10000** | `localTempSwap` |
| **`SimpleCachingHeadersTimeoutPageCachingFilter`** | 10 | false | **10000** | **10000** | `localTempSwap` |

| 其它配置 | 说明 |
|---|---|
| **`<diskStore path="auto/default/path"/>`** | 磁盘存储路径（示例为占位路径） |
| **`<persistence strategy="localTempSwap"/>`** | 持久化策略：**本地临时交换**（与 p11 的 `overflowToDisk="true"` 是不同写法） |

> [!warning] 原文错误与不对应（照实标注，勿照抄）
> 1. **`<defaultCache ... />` 之后多出一个孤立的 ` />`** —— 排版错误，XML 非法。
> 2. 根元素写作 **`<Ehcache ...>`（大写 E）**，结束标签却是 **`</ehcache>`（小写）** —— **XML 大小写敏感，照抄无法解析**。
> 3. **`<cache name="SimpleCachingHeadersTimeoutPageCachingFilter">` 在 web.xml 中没有对应的 filter 声明** —— 示例之间不对应（web.xml 里的第三个 filter 用的是 `CachedPage2Cache`）。
> 4. `CachedPage2Cache` **只设了 `timeToLiveSeconds=3600`，没有 `timeToIdleSeconds`** —— 与其它三个不同，属示例差异。

---

### 4 CachingFilter Exceptions（p17）

> [!tip] 本章定位
> 只有 1 页：**4 类新增异常**。重点记住 **重入** 与 **重复 gzip** 两个坑。

#### CachingFilter Exceptions（p18）

> **Additional exception types have been added to the Caching Filter.**

##### FilterNonReentrantException（p18）

- **Thrown when it is detected that a caching filter's `doFilter` method is reentered by the same thread.**
- **Reentrant calls will block indefinitely because the first request has not yet unblocked the cache.**

> [!note] 与 1.2.8 Re-entrance 的对应
> p8 说重入时会抛 **`IllegalStateException`**；p18 给出的是**具体子类 `FilterNonReentrantException`**。两者是同一机制：**同一线程重入 `doFilter` ⇒ 第二次 `get` 早于第一次 `put` ⇒ 无限阻塞**。

##### ResponseHeadersNotModifiableException（p18）

> [!warning] 原文自相矛盾（显式标注，不圆场）
> **第 18 页列出了两次 `ResponseHeadersNotModifiableException`：**
> - **第一次**释义为：**"Same as `FilterNonReentrantException`."**（**把 gzip 响应头相关的异常等同于重入异常，明显是复制/编辑错误**）
> - **第二次**才给出真正的解释（见下方）。
>
> **两处释义互相冲突，本笔记如实并列，不替原文统一。**

**正确释义（第二次出现的条目）**

- **A gzip encoding header needs to be added for gzipped content.**
- **The `HttpServletResponse#setHeader()` method is used for that purpose.**
- **If the header had already been set, the new value normally overwrites the previous one.**
- **In some cases, according to the servlet specification, `setHeader` silently fails.**

**`setHeader` 静默失败的两个场景（必背）**

| # | 场景 |
|---|---|
| 1 | **The response is committed.**（响应已提交） |
| 2 | **`RequestDispatcher#include` method caused the request.**（请求由 `include` 引发） |

> [!warning] 易错点
> 「**静默失败**」是最危险的一类错误：**没有异常抛出，但 gzip 头没设上** ⇒ 客户端收到 gzip 内容却按普通内容解析 ⇒ **乱码/空白页**。
> 关联 [[JSP]]：`jsp:include` 走的就是 `RequestDispatcher#include`，正是场景 2。

##### AlreadyGzippedException（p18）

- **This exception is thrown when a gzip is attempted on already gzipped content.**
- **The web package performs gzipping operations.**
- **One cause of problems on web browsers is getting content that is double or triple gzipped.**
- **They will either get unreadable content or a blank page.**

> [!note] 关键结论
> **重复 gzip 的后果：浏览器拿到不可读内容或空白页。** `AlreadyGzippedException` 就是用来**在服务端提前拦下**这种情况的（而不是让用户看到空白页）。

**四类异常汇总**

| 异常 | 触发条件 | 后果/处理 |
|---|---|---|
| **`FilterNonReentrantException`** | 同一线程重入 caching filter 的 `doFilter` | 本会无限阻塞 ⇒ **被监控并抛出** |
| **`ResponseHeadersNotModifiableException`** | 需要设 gzip 头，但 `setHeader` 静默失败（**响应已提交** / **`include` 引发**） | gzip 头设不上 |
| **`AlreadyGzippedException`** | 对**已 gzip 的内容**再次 gzip | 浏览器拿到**双重/三重 gzip** ⇒ 不可读或空白页 |
| **`net.sf.ehcache.constructs.blocking.LockTimeoutException`**（p7，非本章但相关） | `blockingTimeoutMillis` 超时 | 等待线程快速失败 |

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> 1. 本指南适用于哪些 Ehcache 版本？Document ID 是什么？共多少页、几章？
> 2. 为什么页面和片段非常适合 `DiskStore` 存储？典型服务器从页面缓存每秒能交付多少页面？
> 3. `SimplePageCachingFilter` 适用于什么内容（两条）？片段该用哪个 filter？
> 4. 它用的是哪种 `CacheManager`？想换 `CacheManager` 怎么办？
> 5. 缓存 key 是怎么算的？举一个例子。这种 key 方案的优点是什么？
> 6. 追踪软件塞唯一 id 到 query string 会导致什么后果？怎么解决（重写哪个方法）？
> 7. `ehcache.xml` 里 cache 的 name 应该怎么配？有哪几种设置方式？
> 8. 并发 cache miss 时线程怎么行为？默认等待多久？设 `blockingTimeoutMillis` 后会抛什么异常（全限定类名）？两种情况下共同点是什么？
> 9. 能否 gzip 取决于哪两个条件？`Accept-Encoding` 头怎么写？哪种常见浏览器不支持 gzip？搜索引擎爬虫呢？
> 10. 缓存里存的是 gzip 前的还是 gzip 后的数据？对不接受 gzip 的请求怎么处理？解压性能如何？
> 11. `SimpleCachingHeadersPageCachingFilter` 提供哪三个 HTTP 头？支持什么？
> 12. **为什么有时反而要用不带这些头的 `SimplePageCachingFilter`？**（动态数据、要在自然过期前删除页面）
> 13. 三个 init-param（`cacheName` / `blockingTimeoutMillis` / `varyHeader`）各自作用？`varyHeader` 默认值是什么、为什么要设成 true？
> 14. 重入（Re-entrance）为什么会死锁？检测到后抛什么异常？
> 15. `SimplePageFragmentCachingFilter` 与 `SimplePageCachingFilter` 的唯一区别是什么？为什么不 gzip？它设置浏览器缓存头的变体为什么存在？
> 16. 配置页面缓存需要改代码吗？三个基本步骤是什么？
> 17. Step 2 的"合理默认缓存"的 8 个属性及其取值（`maxEntriesLocalHeap=10000`、`maxEntriesLocalDisk=1000`、`eternal=false`、`overflowToDisk=true`、`timeToIdleSeconds=300`、`timeToLiveSeconds=600`、`memoryStoreEvictionPolicy=LFU`）？
> 18. 示例 web.xml 里三个 filter 的 filter-class、cacheName、url-pattern 分别是什么？
> 19. 三个 `<dispatcher>` 取值（`REQUEST` / `INCLUDE` / `FORWARD`）各自含义？
> 20. 为什么 `cacheName` 可以与 `filter-name` 不同？举一个例子。
> 21. 示例 ehcache.xml 的 `<diskStore path>`、`<persistence strategy>` 各是什么？`defaultCache` 的 TTL/TTI 是多少？
> 22. 四类（五类，含 `LockTimeoutException`）异常分别是什么、何时触发？
> 23. `ResponseHeadersNotModifiableException`：`setHeader` 静默失败的两个场景是啥？后果是什么？
> 24. `AlreadyGzippedException` 的后果（浏览器看到什么）？
> 25. 原文标注的几处错误有哪些（`ResponseHeadersNotModifiableException` 重复且释义冲突、`<Ehcache>` 大小写、多余 `/>`、schemaLocation 缺失、`SimpleCachingHeadersTimeoutPageCachingFilter` 无对应 filter）？

## 相关笔记

- **Ehcache**
- [[Ehcache_Operations_Guide]]
- [[缓存]]
- [[Servlet]]
- [[JSP]]
- [[Commons-HttpClient]]
- [[HTTP]]
- **JavaWeb**
- **GZIP**
- **CacheManager**
- **DiskStore**
- **缓存击穿**
- **ehcache.xml**
- **web.xml**
- [[About_Ehcache]]
- [[Ehcache_Configuration_Guide]]
- [[Ehcache_API_Developer_Guide]]
