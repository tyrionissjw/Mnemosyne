---
title: "Guide To Solr in Java With Apache SolrJ"
source: "9cae95cc9ed9db3a.txt"
author: ""
tags:
  - Java/搜索引擎
  - Solr
  - Lucene
  - 教程
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 804
---

# Guide To Solr in Java With Apache SolrJ

> [!abstract] 全文主线
> 一篇用 SolrJ 操作 Solr 的实操文，走完"是什么 → 搭环境 → 引依赖 → 四大操作"：
> **① `1.` Solr 是基于 Lucene 的搜索平台，SolrJ 是它的 Java 客户端**（提供索引、查询、删除等接口）→ **② `2.` Setup**（按 QuickStart 起服务，默认监听 **8983**）→ **③ `3.` Maven 配置** → **④ `4.` SolrJ Java API**（`4.1` 索引文档、`4.2` 用 Bean 索引、`4.3` 按字段/ID 查询、`4.4` 删除文档）。
> 一句话记忆：**建客户端 → `SolrInputDocument`/Bean 加进索引 → **`commit()`** 才生效 → `SolrQuery` 查（`field:value`）→ `deleteById()`/`deleteByQuery()` 删。**

> [!info] 原文结构说明
> 语料保留了全部编号（`1 / 2 / 3 / 4 / 4.1 / 4.2 / 4.3 / 4.4`）与要点文字，**示例代码在抽取中丢失**。
> 本笔记**逐节展开、不合并编号**；代码按该标题下的标准形态补出并统一用 `> [!note] 补充` 标注；原文已写出的结论（端口 8983、必须 `commit()`、二进制响应需 `setParser()`）原样保留。

**目录**

| 编号 | 主题 | 一句话 |
|---|---|---|
| 1 | 概述 | Solr = 基于 **Lucene** 的搜索平台；**SolrJ** = 它的 Java 客户端 |
| 2 | Setup | 按 QuickStart 起服务；默认 **8983** 端口；管理页 URL |
| 3 | Maven Configuration | 引入 `solr-solrj` |
| 4 | Apache SolrJ Java API | 初始化客户端；注意**二进制响应**与 `setParser()` |
| 4.1 | Indexing Documents | `SolrInputDocument` + `add()`；**必须 `commit()`** |
| 4.2 | Indexing with Beans | 用 `@Field` 注解 Bean |
| 4.3 | Querying by Field and Id | `SolrQuery`（`field:value`）；`getById()` |
| 4.4 | Deleting Documents | `deleteById()` / 按查询条件删除 |

---

### 1 概述

> [!note] 原文要点（原样保留）
> **Apache Solr 是一个基于 Lucene 的搜索平台。Apache SolrJ 是针对 Solr 的一个基于 Java 的客户端，它提供了接口对一些主要的功能，包括索引、查询、删除文档等。**

| 概念 | 说明 |
|---|---|
| **Apache Solr** | **基于 Lucene 的搜索平台**（search platform） |
| **Apache SolrJ** | 针对 Solr 的**基于 Java 的客户端** |
| SolrJ 提供什么 | 对主要功能的**接口**：**索引、查询、删除文档**等 |

> [!note] 核心考点：Solr 与 Lucene 的关系
> | 层次 | 是什么 |
> |---|---|
> | **Lucene** | **全文检索库**（library）：倒排索引、分词、打分。**只有 API，没有服务** |
> | **Solr** | 在 Lucene 之上的**搜索平台/服务**：提供 HTTP 接口、集群（SolrCloud）、管理界面、配置化 schema |
> | **SolrJ** | Java 客户端，把 Solr 的 HTTP API 封装成 Java 方法 |
>
> 记忆法：**Lucene 是引擎，Solr 是整车，SolrJ 是方向盘。**

**SolrJ 覆盖的主要功能**（原文列举）：

| 功能 | 对应小节 |
|---|---|
| **索引**（indexing）文档 | 4.1 / 4.2 |
| **查询**（querying）文档 | 4.3 |
| **删除**（deleting）文档 | 4.4 |

---

### 2 Setup

> [!note] 原文要点（原样保留）
> **根据 Solr QuickStart Guide 去搭建 Solr 服务器，并启动。**
> **默认，Solr 监听 HTTP 的 8983 端口，对于上述启动的 server，可通过 `http://localhost:8983/solr/#/bigboxstore` 去检查。**

| 步骤 | 说明 |
|---|---|
| ① 搭建 | **根据 Solr QuickStart Guide** 搭建 Solr 服务器 |
| ② 启动 | 启动该服务器 |
| ③ 端口 | **默认监听 HTTP 的 8983 端口** |
| ④ 验证 | 通过管理界面检查：**`http://localhost:8983/solr/#/bigboxstore`** |

**URL 结构拆解**（原文给出的检查地址）：

| 片段 | 含义 |
|---|---|
| `http://localhost:8983` | 主机 + **默认端口 8983** |
| `/solr` | Solr 应用的上下文路径 |
| `/#/` | 管理 UI（Solr Admin UI）的锚点 |
| **`bigboxstore`** | **core（或 collection）名称** —— 本文示例的核心 |

```bash
# 补充：Solr 的常用启动/创建 core 命令
bin/solr start                                  # 启动，默认 8983
bin/solr create -c bigboxstore                  # 创建名为 bigboxstore 的 core
bin/solr status
bin/solr stop -all
```

> [!note] 核心考点
> **8983 是 Solr 的默认 HTTP 端口**，务必记住。
> 另外要区分 **core 与 collection**：单机模式下叫 **core**，SolrCloud 分布式模式下叫 **collection**（本文 URL 里的 `bigboxstore` 是一个 core）。

> [!warning] 易错点
> ① 客户端 URL 要写到 **core 名**为止（`http://localhost:8983/solr/bigboxstore`），**不是**管理界面的 `/#/` 形式——`#` 后面是浏览器锚点，**不会发给服务器**。
> ② 忘了 `bin/solr create -c <core>` → 客户端报 "**Collection not found**"。

---

### 3 Maven Configuration

> [!info] 说明
> 原文仅有 `3. Maven Configuration` 标题（依赖文本在抽取中丢失）。以下为复习用补全。

> [!note] 补充：Maven 坐标
> ```xml
> <dependency>
>     <groupId>org.apache.solr</groupId>
>     <artifactId>solr-solrj</artifactId>
>     <version>9.6.1</version>
> </dependency>
> ```
> | 要素 | 值 |
> |---|---|
> | groupId | `org.apache.solr` |
> | artifactId | **`solr-solrj`** |
> | 传递依赖 | 内含 HTTP 客户端、以及 **SolrJ 使用的编解码库**（见第 4 节的二进制格式说明） |
> | 注意 | 只需客户端，**不要**引 `solr-core`（那是服务端） |

> [!warning] 易错点
> **SolrJ 版本最好与 Solr 服务端主版本一致**（如服务端 9.x 就用 9.x 的 SolrJ）。
> 跨大版本混用可能出现协议/序列化不兼容（尤其涉及 SolrCloud 的 `CloudSolrClient` 时）。

---

### 4 Apache SolrJ Java API

> [!note] 原文要点（原样保留）
> **通过连接 solr server 去初始化客户端。**
> **Solr 使用二进制格式作为响应而不是 xml，为了兼容性，它需要显式调用 `setParser()` 去设置 xml。**

```java
// 补充：初始化客户端
String urlString = "http://localhost:8983/solr/bigboxstore";
SolrClient client = new HttpSolrClient.Builder(urlString).build();

// SolrCloud 场景（补充）
// CloudSolrClient cloudClient =
//     new CloudSolrClient.Builder(List.of("localhost:9983"), Optional.empty()).build();
```

| 要点 | 说明 |
|---|---|
| 初始化方式 | **通过连接 solr server 去初始化客户端**（`new HttpSolrClient.Builder(url).build()`） |
| 客户端类型 | `HttpSolrClient`（单机）；`CloudSolrClient`（SolrCloud，连 ZooKeeper） |
| **响应格式** | **Solr 使用二进制格式作为响应，而不是 xml** |
| 兼容处理 | **为了兼容性，需要显式调用 `setParser()` 去设置 xml** |

> [!note] 核心考点：二进制响应 + `setParser()`
> SolrJ 默认用**高效的二进制格式**（如 Javabin）与服务端通信，这比 XML/JSON **更快、更省带宽**。
> 若出于兼容/调试原因想用 **XML**，必须**显式 `setParser()`**：
> ```java
> HttpSolrClient client = new HttpSolrClient.Builder(url)
>         .withXmlResponseParser()      // 显式设置 XML 解析器（对应原文的 setParser()）
>         .build();
> ```
> | 格式 | 特点 | 用法 |
> |---|---|---|
> | **二进制（默认）** | **快、紧凑**，SolrJ 原生 | 默认，无需配置 |
> | **XML** | 可读、便于抓包调试 | **需显式 `setParser()` / `withXmlResponseParser()`** |
> | JSON | 可读 | 需相应 parser |

> [!warning] 易错点
> ① 客户端 URL **拼错**（少了 core 名、多了 `/#/`）→ 连接报 404。
> ② `SolrClient` 是**重量且线程安全**的，**应全局复用一个实例**，不要每次操作都 new（会耗尽连接）。
> ③ 用完要 `client.close()`。

#### 4.1 Indexing Documents

> [!note] 原文要点（原样保留，逐条）
> ① **使用 `SolrInputDocument` 去索引数据，并将其通过 `add()` 方法加入索引。**
> ② **任何修改 solr 数据库的动作都需要在最后调用 `commit()` 方法。**

```java
// 补充：用 SolrInputDocument 索引文档
SolrInputDocument doc = new SolrInputDocument();
doc.addField("id", "1");                  // 必须要有唯一 id 字段
doc.addField("title", "Solr in Action");
doc.addField("author", "Trey Grainger");
doc.addField("price", 39.99f);

client.add(doc);        // ① 通过 add() 加入索引
client.commit();        // ② 任何修改都必须最后 commit()
```

| 要点 | 说明 |
|---|---|
| 数据载体 | **`SolrInputDocument`**（字段-值的容器，`addField(name, value)`） |
| 加入索引 | **`client.add(doc)`** |
| **提交** | **任何修改 solr 数据库的动作都需要在最后调用 `commit()`** |

> [!note] 核心考点（原文用"任何…都"强调，必考）
> **`add()` 只是把文档送进索引缓冲，不 commit 就不可搜索。**
> 原文表述：**任何修改 solr 数据库的动作**（增、删、改）**都需要在最后调用 `commit()` 方法**。
> 补充：`commit()` 会触发一次 **hard commit**（刷盘、开启新的 searcher），代价较高；高频写入场景常用：
> | 策略 | 说明 |
> |---|---|
> | **autoCommit**（服务端配置） | 在 `solrconfig.xml` 里配置按时间/条数自动提交 |
> | **softCommit** | 使文档**立即可见**但不刷盘（近实时搜索 NRT），宕机可能丢失 |
> | 批量提交 | 攒一批 `add()` 后一次 `commit()`，提升吞吐 |

> [!warning] 易错点
> ① **忘了 `commit()` 就查询 → 查不到刚加的文档**（最常见的"我明明加了为什么搜不到"）。
> ② 每条文档都 `commit()` → **性能灾难**（每次 commit 都开新 searcher、可能触发段合并）。
> ③ 文档**必须**有与 schema 中 `uniqueKey` 对应的字段（通常 `id`），否则提交报错。

#### 4.2 Indexing with Beans

> [!note] 原文要点（原样保留）
> ① **将 Bean 进行索引，使用 `@Field`。**

```java
// 补充：用 @Field 注解一个 Bean
import org.apache.solr.client.solrj.beans.Field;

public class Book {
    @Field                 // ① 无参：字段名 = 属性名
    private String id;

    @Field("title")        // ② 指定 Solr 中的字段名
    private String name;

    @Field
    private String author;

    @Field
    private Float price;
    // getters / setters 必需（SolrJ 通过反射读写）
}
```

```java
// 直接把 Bean 加进索引
Book book = new Book("2", "Lucene in Action", "Erik Hatcher", 45.0f);
client.addBean(book);       // 用 addBean() 而不是 add()
client.commit();            // 同样必须 commit
```

| 要点 | 说明 |
|---|---|
| 注解 | **`@Field`**（`org.apache.solr.client.solrj.beans.Field`） |
| 标注位置 | Bean 的**字段**（或 getter）上 |
| 无参 `@Field` | 使用**属性名**作为 Solr 字段名 |
| 带参 `@Field("title")` | **显式指定** Solr 字段名（属性名与索引字段名不一致时用） |
| 客户端方法 | **`client.addBean(bean)`** |
| 前提 | Bean **必须有 getter/setter**，SolrJ 通过反射读写 |

> [!note] 核心考点
> `@Field` 让**领域对象**直接进索引，省掉手工 `SolrInputDocument` 的字段搬运。
> 与 4.1 的差别只在**数据载体**（POJO vs `SolrInputDocument`），**`commit()` 的要求完全一样**。

> [!warning] 易错点
> ① Bean 属性在 schema 里**没有对应字段** → 提交时报 "unknown field"（除非 schema 开启了 **schemaless / 动态字段 `*_s` 之类**）。
> ② **没有 setter** → SolrJ 无法回填查询结果（`getBeans()` 得到空对象）。
> ③ `@Field` 导错包（如用了别的框架的 `@Field`）→ 注解不生效，索引为空。

#### 4.3 Querying Indexed Documents by Field and Id

> [!note] 原文要点（原样保留，逐条）
> ① **使用 `SolrQuery` 去查询 Solr server，`QueryResponse` 包括一个 `SolrDocument` 的列表。它是通过使用 `field:value` 的查询格式去查询得到的响应。**
> ② **通过 id 查询时，可使用 API `getById()`。它只会返回一个文档，如果有匹配的被发现。**

**① 按字段查询**

```java
// 补充：用 SolrQuery 按 field:value 查询
SolrQuery query = new SolrQuery();
query.setQuery("title:Solr");        // ① field:value 格式
query.setRows(10);
query.setStart(0);

QueryResponse response = client.query(query);
SolrDocumentList results = response.getResults();   // QueryResponse 包含 SolrDocument 列表

for (SolrDocument doc : results) {
    System.out.println(doc.getFieldValue("id") + " -> " + doc.getFieldValue("title"));
}
System.out.println("找到 " + results.getNumFound() + " 条");
```

| 类型 | 说明 |
|---|---|
| **`SolrQuery`** | 查询对象，封装 `q`、`fq`、`rows`、`start`、`sort` 等参数 |
| **`QueryResponse`** | 响应对象，**包含一个 `SolrDocument` 的列表**（`getResults()` → `SolrDocumentList`） |
| **`SolrDocument`** | 单条结果，`getFieldValue("name")` 取值 |
| **查询格式** | **`field:value`**（原文明确） |

**② 按 id 查询**

```java
// 补充：按 id 查询
SolrDocument doc = client.getById("1");     // ② getById() API
// 只会返回一个文档；若没有匹配则返回 null
if (doc != null) {
    System.out.println(doc.getFieldValue("title"));
}
```

| 对比 | `SolrQuery` 按字段查 | `getById()` 按 id 查 |
|---|---|---|
| 返回 | **`QueryResponse` → `SolrDocumentList`（列表）** | **单个 `SolrDocument`** |
| 命中数 | 可多条 | **只会返回一个文档**（有匹配时） |
| 查询语法 | `field:value` | 直接传 id 值 |
| 用途 | 通用检索 | 精确取单条 |

**常用 `SolrQuery` 参数（补充）**：

| 方法 | 作用 |
|---|---|
| `setQuery("field:value")` | 主查询 `q` |
| `setFilterQueries("price:[0 TO 50]")` | 过滤 `fq`（**可缓存**，不影响打分） |
| `setRows(n)` / `setStart(n)` | **分页** |
| `setSort("price", ORDER.asc)` | 排序 |
| `setFields("id,title")` | 只返回指定字段 `fl` |
| `setHighlight(true)` / `addHighlightField("title")` | 高亮 |
| `addFacetField("author")` | 分面统计 |

> [!note] 核心考点
> `getResults()` 返回的是 **`SolrDocumentList`**，它除了 `List<SolrDocument>` 还带 **`getNumFound()`**（总命中数）——**分页时用它算总页数**，不要用 `list.size()`（那是当前页条数）。

> [!warning] 易错点
> ① `field:value` 中的字段名必须是 **schema 中定义的字段名**（注意 `schema.xml` 里可能是 `title_s` 这类动态字段后缀）。
> ② 查询**默认返回 10 条**（`rows` 默认 10），不设 `setRows` 会以为"只有 10 条结果"。
> ③ 忘了 `commit()` 的文档**查不到**（与 4.1 联动）。

#### 4.4 Deleting Documents

> [!note] 原文要点（原样保留）
> **如果想删除从索引中删除一个文档，使用 `deleteById()` 删除指定 id 的文档。**
> **通过查询条件删除。**

```java
// 补充：① 按 id 删除
client.deleteById("1");
client.commit();               // 删除也是"修改"，必须 commit

// 补充：批量删除
client.deleteById(List.of("1", "2", "3"));
client.commit();

// 补充：② 通过查询条件删除
client.deleteByQuery("author:Grainger");
client.commit();

// 清空整个索引（谨慎）
client.deleteByQuery("*:*");
client.commit();
```

| 方式 | API | 说明 |
|---|---|---|
| **① 按 id 删除** | **`deleteById(id)`** | 删除**指定 id** 的文档（原文明确） |
| ② 按查询条件删除 | **`deleteByQuery("field:value")`** | 删除**所有匹配**的文档 |
| 收尾 | **`commit()`** | 删除属于"修改 solr 数据库"，同样必须 commit |

> [!warning] 易错点（高危）
> **`deleteByQuery("*:*")` 会清空整个索引**——生产环境务必加条件、加二次确认、加权限控制。
> 另外 `deleteByQuery` 是**先查后删**，条件写错会**误删大量文档且不可恢复**（除非有备份或开启了版本历史）。

> [!question] 自测
> 1. Solr 与 Lucene 的关系？SolrJ 是什么？
> 2. Solr 默认端口是多少？管理 URL 里的 `bigboxstore` 是什么？
> 3. Solr 默认用什么格式响应？想用 XML 怎么办？
> 4. 索引文档用什么类？通过什么方法加入？
> 5. **任何修改动作最后必须调用什么？为什么？**
> 6. 用 Bean 索引用什么注解？客户端方法叫什么？
> 7. 按字段查询用什么类？查询格式是什么？响应里结果列表的类型？
> 8. `getById()` 返回什么？没匹配时返回什么？
> 9. 按 id 删除和按查询删除分别用什么 API？
> 10. 高频写入时如何避免频繁 `commit()`？

---

### 补充 A 核心 API 速查表

> [!note] 补充
> 语料未给出完整 API，此处为复习用结构化补全。

**A.1 客户端**

| API | 作用 |
|---|---|
| `new HttpSolrClient.Builder(url).build()` | 创建单机客户端 |
| `.withXmlResponseParser()` | **显式设置 XML 解析器**（对应原文 `setParser()`） |
| `new HttpSolrClient.Builder(baseUrl, new NoOpResponseParser()).build()` | 原始响应（调试） |
| `new CloudSolrClient.Builder(zkHosts, chroot).build()` | SolrCloud 客户端 |
| `client.close()` | 关闭 |

**A.2 索引（写）**

| API | 作用 |
|---|---|
| `new SolrInputDocument()` + `addField(k, v)` | 构造文档 |
| `client.add(doc)` / `add(Collection)` | 加入（缓冲，未提交） |
| `client.addBean(pojo)` | **Bean 方式**加入（配合 `@Field`） |
| **`client.commit()`** | **硬提交：刷盘 + 新 searcher** |
| `client.commit(true, true, true)` | `(waitFlush, waitSearcher, softCommit)` |
| `client.optimize()` | 合并段（**代价高，慎用**） |
| `client.rollback()` | 回滚未提交的变更 |

**A.3 查询（读）**

| API | 作用 |
|---|---|
| `new SolrQuery()` | 查询对象 |
| `setQuery("field:value")` | `q` |
| `setFilterQueries(...)` | `fq`（过滤，可缓存） |
| `setRows(n)` / `setStart(n)` | 分页（**默认 rows=10**） |
| `setSort(field, ORDER)` | 排序 |
| `setFields("a,b")` | `fl` 返回字段 |
| `setHighlight(true)` / `addHighlightField(f)` | 高亮 |
| `addFacetField(f)` / `setFacet(true)` | 分面 |
| `client.query(query)` | 执行，返回 `QueryResponse` |
| `response.getResults()` | `SolrDocumentList` |
| `results.getNumFound()` | **总命中数**（分页用） |
| `response.getBeans(Book.class)` | 直接映射为 POJO 列表 |
| `client.getById(id)` | 按 id 取单个文档 |

**A.4 删除**

| API | 作用 |
|---|---|
| `client.deleteById(id)` / `deleteById(List)` | 按 id 删 |
| `client.deleteByQuery("field:value")` | 按查询删（**`*:*` 会清空**） |
| `client.commit()` | 删除同样必须 commit |

**A.5 常用查询语法（Lucene 语法）**

| 语法 | 含义 |
|---|---|
| `title:Solr` | 字段精确/分词匹配 |
| `title:Solr AND author:Grainger` | 布尔组合 |
| `price:[0 TO 50]` | 范围（闭区间） |
| `price:{0 TO 50}` | 范围（开区间） |
| `title:Sol*` | 前缀通配 |
| `title:"solr in action"` | 短语 |
| `title:Solr~2` | 模糊（编辑距离 2） |
| `*:*` | 全部 |

---

### 补充 B 写入与可见性：commit 机制

> [!note] 补充
> 对应 4.1 ② "任何修改都需 commit"，此处展开工程含义。

| 提交方式 | 是否刷盘 | 是否立即可见 | 代价 |
|---|---|---|---|
| **hard commit**（`commit()`） | ✅ | ✅ | **高**（新 searcher、缓存失效、可能段合并） |
| **soft commit** | ❌ | ✅（近实时） | 低（宕机可能丢） |
| **autoCommit**（服务端配置） | 按配置 | 按配置 | 自动，推荐 |

```xml
<!-- 补充：solrconfig.xml 中的 autoCommit 配置 -->
<autoCommit>
    <maxTime>15000</maxTime>     <!-- 15 秒 -->
    <openSearcher>false</openSearcher>
</autoCommit>
<autoSoftCommit>
    <maxTime>1000</maxTime>      <!-- 1 秒近实时可见 -->
</autoSoftCommit>
```

```mermaid
flowchart LR
    A[add/delete] --> B[写入缓冲]
    B -->|softCommit / autoSoftCommit| C[可搜索，但未刷盘]
    B -->|commit / autoCommit| D[刷盘 + 开启新 searcher]
```

> [!warning] 易错点
> 把 `commit()` 当"保存按钮"每条都调 → **索引吞吐骤降**。
> 正确做法：**批量 `add()` + 服务端 autoCommit**（或业务层定时提交）。

---

### 补充 C 与同类方案对比

> [!note] 补充
> 语料未涉及对比，此处为选型复习补全。

| 方案 | 底层 | 形态 | 与 Solr 的关键差异 |
|---|---|---|---|
| **Solr** | Lucene | 独立服务（HTTP），有管理 UI | 成熟、配置化、分面与高亮强 |
| **Elasticsearch** | Lucene | 独立服务（HTTP） | **生态更大**、日志/时序场景主流、JSON 原生、分布式更"自动" |
| OpenSearch | Lucene（ES 7.10 fork） | 独立服务 | ES 的开源分支，AWS 主导 |
| Lucene（直接用） | — | 库 | 无服务化，需自己实现分布式与运维 |
| Meilisearch / Typesense | 自研 | 独立服务 | 轻量、开箱即用的搜索体验，功能较浅 |

**选型结论**：

1. 需要**强分面、复杂查询语法、成熟运维** → **Solr**。
2. 需要**生态、日志分析（ELK）、云原生集成** → **Elasticsearch**。
3. 只需站内搜索、要轻量 → Meilisearch / Typesense。
4. 想把检索嵌进应用、不想运维服务 → 直接用 **Lucene**。

> [!info] 记忆锚点
> 建议自己画一张 SolrJ 操作链路图：
> `SolrClient(URL 到 core) → add/addBean → commit → [索引] → SolrQuery(q=field:value) → QueryResponse → SolrDocumentList`。
> 核心结论：**写路径必须 commit 才可见；读路径默认只返回 10 条，分页要用 `getNumFound()` 算总数。**

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. Solr 基于什么？SolrJ 是什么？提供哪些功能接口？
> 2. Solr 默认端口？客户端 URL 应该写到哪一层？
> 3. 管理界面的 URL 里 `/#/` 之后是什么含义？
> 4. SolrJ 的 Maven artifactId？版本选择原则？
> 5. Solr 默认响应格式是什么？想用 XML 要做什么？
> 6. 索引文档的两个步骤？**为什么必须 commit？**
> 7. 高频写入时如何优化 commit？
> 8. 用 Bean 索引用什么注解？注解带参与不带参的差别？
> 9. Bean 方式对类有什么要求（getter/setter）？
> 10. 按字段查询用什么类？查询格式？结果列表类型？
> 11. `getNumFound()` 与 `size()` 的区别？
> 12. `SolrQuery` 默认返回多少条？如何改？
> 13. `getById()` 返回什么？无匹配时？
> 14. 删除的两种方式？`deleteByQuery("*:*")` 的后果？
> 15. 删除后还需不需要 commit？
> 16. Lucene 查询语法中范围、通配、模糊分别怎么写？
> 17. Solr 与 Elasticsearch 的选型差异？

## 相关笔记

- **Apache Solr**
- **SolrJ**
- [[Lucene]]
- **全文检索**
- **倒排索引**
- **搜索引擎**
- **Elasticsearch**
- **分面搜索**
- **近实时搜索**
- [[REST API]]
- [[Maven]]
- **查询语法**

