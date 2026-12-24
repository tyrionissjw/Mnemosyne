---
title: "Elasticsearch 权威指南（ELK 技术栈核心）"
source: "cdb5a7442d913979.txt; 816ffa6b80891d91.txt; 96329030e44a4f43.txt; dd5a563cfe999760.txt; e60306979df91a87.txt; 8b854e3624a8fcf9.txt; fda747fb27b9922f.txt; aa8054b6315ec3fb.txt; aa1b6b3f11343c4f.txt; ded638518e8bc09b.txt; 2cb15b3a1282eebd.txt; fa04cc17b7ef5c30.txt; 457e37271a6e0617.txt; 9be62856e4052604.txt; 83702e4245f6596f.txt; 787afdcfe204a612.txt; eb5a147613fcc5a9.txt"
author: "Clinton Gormley, Zachary Tong"
tags:
  - 大数据/检索
  - ELK/Elasticsearch
  - 搜索引擎/Lucene
  - 分布式系统
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 220115
---

# Elasticsearch 权威指南（ELK 技术栈核心）

> [!abstract] 全书主线
> 一条主线：**Elasticsearch = 用 RESTful API 包住 [[Lucene]] 的分布式实时文档存储 + 搜索引擎**。17 章的推进顺序是：
> ① **会用**（第 1-2 章：REST API、文档 CRUD、集群概念）→ ② **懂数据模型**（第 3-4 章：文档、**倒排索引**、**分片**路由、文档读写/更新/冲突）→ ③ **会查**（第 5-8、11-15 章：**映射**、**分析器**、结构化搜索、全文搜索、多字段、短语与部分匹配、排序）→ ④ **会运维**（第 10、17 章：索引管理、分片设计、集群伸缩与故障转移）→ ⑤ **会扩展**（第 16 章：**聚合**、nested、地理位置）。
>
> 三个贯穿全书的"隐藏主角"：**倒排索引**（一切检索的基础）、**分片 shard**（一切分布式的单位）、**映射 mapping + **分析器** analyzer**（决定字符串"能不能被精确匹配"）。

> [!tip] 复习建议
> 这本书的 DSL 语法对应 **ES 1.x / 2.x 时代**（`filtered` 查询、`_shutdown` API、多 type 模型）。现网 7.x/8.x 已废弃 type、移除 `filtered`、关闭 API 下线。
> **笔记中凡是出现旧语法的地方，都用 `> [!warning]` 标注了新版本等价写法**——复习时请连"旧写法 → 新写法"一起背。

---

## 目录概览

| 章 | 主题 | 一句话考点 |
|---|---|---|
| 第 1 章 | 入门 | REST API 与文档 CRUD、`_source`、**聚合** 入门 |
| 第 2 章 | 分布式集群 | 空集群 → 健康状态 green/yellow/red → 加节点 → 故障转移 |
| 第 3 章 | 数据 | 文档元数据、**倒排索引**、乐观并发 `_version`、批量、分页 |
| 第 4 章 | 分布式文档存储 | 路由公式、`_primary_term`、写一致性、局部更新、**乐观并发控制** |
| 第 5 章 | 搜索——基本的工具 | 空搜索、`_all`、`timeout`、多索引多类型搜索、分页与 `deep paging` |
| 第 6 章 | 映射和分析 | `_mapping`、精确值 vs 全文、**分析器** 四件套、`_analyze` |
| 第 7 章 | 结构化查询 | query vs filter、`match`/`term`/`bool`/`constant_score`、验证 API |
| 第 8 章 | 排序 | 默认 `_score` 排序、多字段排序、`_doc`、字段数据 |
| 第 9 章 | 分布式搜索的执行方式 | query then fetch、**分布式搜索** 两大阶段、偏好 `preference`、滚动 |
| 第 10 章 | 索引管理 | 创建/删除索引、settings、`number_of_shards`、**分析器** 配置、根对象 |
| 第 11 章 | 结构化搜索 | `term`/`terms`/`range`/`exists`/`missing`、filter 缓存、过滤顺序 |
| 第 12 章 | 全文搜索 | `match` 的 `operator`/`minimum_should_match`、**相关性评分** 调优 |
| 第 13 章 | 多域搜索 | `multi_match` 三种类型、`dis_max`、信号 `signals` 与最佳字段 |
| 第 14 章 | 邻近匹配 | `match_phrase`、`slop`、`match_phrase_prefix`、多值字段的坑 |
| 第 15 章 | 部分匹配 | `prefix`/`wildcard`/`regexp`、**n-gram** 与 `edge_ngram`、索引期 vs 查询期 |
| 第 16 章 | 超越全文检索 | **聚合**、nested/parent-child、地理位置、拼写纠错 |
| 第 17 章 | 深入 Elasticsearch 集群 | 分片内部、translog、段合并、**脑裂**、`minimum_master_nodes` |

---

## 正文

### 第 1 章 入门

> [!abstract] 本章主线
> 用一套"员工目录"示例走通 ES 最小闭环：**存（索引文档）→ 取（检索文档）→ 查（搜索）→ 算（**聚合**）→ 部署（目录/配置/启停）**。
> 核心认知：ES 用 Java 开发、以 [[Lucene]] 为核心实现全部索引与搜索功能，但它的目的是**用简单的 RESTful API 隐藏 Lucene 的复杂性**。

#### 1.1 Elasticsearch 是什么

ES 不只是 Lucene 和全文搜索，官方的三句话定位：

| 定位 | 原文描述 |
|---|---|
| ① 分布式的实时文件存储 | 每个字段都被索引并可被搜索 |
| ② 分布式的实时分析搜索引擎 | 不只是检索，还能做分析（**聚合**） |
| ③ 可横向扩展 | 扩展到上百台服务器，处理 **PB 级**结构化或非结构化数据 |

- 以上功能集成在**一个服务**里，应用通过 **RESTful API / 各语言客户端 / 命令行**与之交互。

> [!note] 核心考点
> 记住这句定义："ES 使用 Java 开发并使用 Lucene 作为其核心来实现所有索引和搜索的功能，但它的目的是通过简单的 RESTful API 来隐藏 Lucene 的复杂性，从而让全文搜索变得简单。"

#### 1.2 与 Elasticsearch 交互

##### 1.2.1 Java 客户端（9300 端口）

| 客户端 | 行为 | 特点 |
|---|---|---|
| **节点客户端 node client** | 以**无数据节点（none data node）**身份加入集群 | 自己**不存储任何数据**，但知道数据在集群中的具体位置，能**直接转发请求**到对应节点 |
| **传输客户端 Transport client** | **不加入集群**，只转发请求给集群中的节点 | 更轻量 |

- 两个 Java 客户端都通过 **9300 端口**、使用 **Elasticsearch 传输协议（Elasticsearch Transport Protocol）** 与集群交互；**集群节点之间也通过 9300 端口通信**。
- **9300 端口未开放 → 节点无法组成集群**。

> [!warning] 易错点：版本必须一致
> **Java 客户端所在的 ES 版本必须与集群中其他节点一致，否则可能互相无法识别。**
> （这是 ES 1.x 的硬约束；后来 TransportClient 在 7.x 被弃用、8.x 完全移除，改用 Java High Level REST Client / 新的 Java API Client 走 9200 端口。）

##### 1.2.2 RESTful API（9200 端口，JSON）

其他所有语言都用 RESTful API，通过 **9200 端口**通信，可用任何 WEB 客户端或 `curl`。请求组成部分与普通 HTTP 请求相同：

```bash
curl -XGET 'http://localhost:9200/_count?pretty' -d '
{
    "query": {
        "match_all": {}
    }
}'
```

响应（除 `HEAD` 请求外，ES 都返回 HTTP 状态码 + JSON 主体）：

```json
{
    "count" : 0,
    "_shards" : {
        "total" : 5,
        "successful" : 5,
        "failed" : 0
    }
}
```

> [!tip] `_shards` 三元组
> 任何搜索/计数响应都带 `_shards.total / successful / failed`。**这是排查"结果为什么不全"的第一现场**——`failed > 0` 说明有 **分片** 没响应，结果集是残缺的。

#### 1.3 索引（indexing）与文档模型

业务场景：建一个员工目录，需求包括存储员工数据、支持实时协同工作。

##### 1.3.1 ES 与关系型数据库的类比

```
Relational DB  -> Databases -> Tables -> Rows      -> Columns
Elasticsearch  -> Indices   -> Types   -> Documents -> Fields
```

| ES 概念 | 对应 RDBMS | 说明 |
|---|---|---|
| 索引 Indices（Index 的复数） | 数据库 | 相关文档存储的地方 |
| 类型 Types | 表 | 文档归属于一种类型 |
| 文档 Documents | 行 | 每个文档代表一个员工 |
| 字段 Fields | 列 | 文档包含多个字段 |

> [!warning] 已过时概念：type
> 本书通篇使用 `/index/type/id` 三级路径（如 `/megacorp/employee/1`）。**type 在 ES 6.x 被弃用、7.x 默认移除、8.x 彻底删除**，现代写法只有 `/index/_doc/id`。
> 书中"索引 = 数据库、类型 = 表"的类比**也不严谨**（底层 Lucene 里同名字段在各 type 共享同一份映射，会造成类型冲突）。复习时记住这是**历史包袱**即可。

##### 1.3.2 索引文档

在 ES 中**存储数据的行为就叫做索引（indexing）**。索引的结构是为快速全文搜索准备的，**特别地它不保存原始值**（原文如此表述；准确说是原始值存在 `_source`，而索引结构是 **倒排索引**）。

```bash
PUT /megacorp/employee/1
{
    "first_name" : "John",
    "last_name" :  "Smith",
    "age" :        25,
    "about" :      "I love to go rock climbing",
    "interests": [ "sports", "music" ]
}
```

路径 `/megacorp/employee/1` 三部分：

| 路径段 | 含义 |
|---|---|
| `megacorp` | 索引名 |
| `employee` | 类型名 |
| `1` | 这个员工的 ID |

- 请求实体（JSON 文档）包含该员工的所有信息。
- **索引一个文档 ≈ SQL 的 INSERT**，差别是：**如果文档已存在，新文档将覆盖旧文档**。
- 默认情况下，**文档中的所有字段都会被索引**（拥有一个倒排索引），只有这样它们才是可被搜索的。

#### 1.4 检索文档

##### 1.4.1 GET 取回文档

```bash
GET /megacorp/employee/1
```

```json
{
  "_index" :   "megacorp",
  "_type" :    "employee",
  "_id" :      "1",
  "_version" : 1,
  "found" :    true,
  "_source" :  {
      "first_name" :  "John",
      "last_name" :   "Smith",
      "age" :         25,
      "about" :       "I love to go rock climbing",
      "interests":  [ "sports", "music" ]
  }
}
```

- **原始 JSON 文档包含在 `_source` 字段中**，响应其余部分是文档元信息。

| HTTP 方法 | 作用 |
|---|---|
| `GET` | 检索文档 |
| `DELETE` | 删除文档 |
| `HEAD` | 检查某文档是否存在（**无响应体**） |
| `PUT` | 索引文档；**再 PUT 一次即为更新（整体覆盖）** |

##### 1.4.2 简单搜索（空搜索）

```bash
GET /megacorp/employee/_search
```

```json
{
   "took":      6,
   "timed_out": false,
   "_shards": { ... },
   "hits": {
      "total":      3,
      "max_score":  1,
      "hits": [
         {
            "_index":         "megacorp",
            "_type":          "employee",
            "_id":            "3",
            "_score":         1,
            "_source": {
               "first_name":  "Douglas",
               "last_name":   "Fir",
               "age":         35,
               "about":       "I like to build cabinets",
               "interests": [ "forestry" ]
            }
         },
         {
            "_index":         "megacorp",
            "_type":          "employee",
            "_id":            "1",
            "_score":         1,
            "_source": {
               "first_name":  "John",
               "last_name" :  "Smith",
               "age":         25,
               "about":       "I love to go rock climbing",
               "interests": [ "sports", "music" ]
            }
         },
         {
            "_index":         "megacorp",
            "_type":          "employee",
            "_id":            "2",
            "_score":         1,
            "_source": {
               "first_name":  "Jane",
               "last_name":   "Smith",
               "age":         32,
               "about":       "I like to collect rock albums",
               "interests": [ "music" ]
            }
         }
      ]
   }
}
```

- 响应字段：`took`（耗时 ms）、`timed_out`、`_shards`、`hits.total`、`hits.max_score`、`hits.hits[]`。
- **默认情况下搜索会返回前 10 个结果**。

##### 1.4.3 查询字符串（query string）搜索

像传递 URL 参数一样传递查询语句：

```bash
GET /megacorp/employee/_search?q=last_name:Smith
```

```json
{
   "hits": {
      "total":      2,
      "max_score":  0.30685282,
      ...
   }
}
```

> [!warning] 易错点
> query string 搜索**适合命令行临时调试**，但所有参数都要 URL 编码、可读性差、容易出错。**生产一律用 DSL 请求体**。

##### 1.4.4 DSL（Domain Specific Language）语句查询

DSL 以 **JSON 请求体**形式出现：

```bash
GET /megacorp/employee/_search
{
    "query" : {
        "match" : {
            "last_name" : "Smith"
        }
    }
}
```

##### 1.4.5 更复杂的搜索（filter + query）

找姓氏为 Smith **且**年龄大于 30 的员工 —— 加一个 **filter** 来高效执行结构化搜索：

```bash
GET /megacorp/employee/_search
{
    "query" : {
        "filtered" : {
            "filter" : {
                "range" : {
                    "age" : { "gt" : 30 }
                }
            },
            "query" : {
                "match" : {
                    "last_name" : "smith"
                }
            }
        }
    }
}
```

> [!warning] 旧语法警报：`filtered` 已删除
> `filtered` 查询在 **ES 2.0 被废弃、5.0 移除**。现代等价写法是 `bool` + `filter` 子句：
> ```json
> { "query": { "bool": {
>     "must":   { "match": { "last_name": "smith" } },
>     "filter": { "range": { "age": { "gt": 30 } } }
> }}}
> ```
> 思想没变：**要算分的条件放 `must`（query 上下文），只需是非判断的条件放 `filter`（filter 上下文，不评分、可缓存）**。

##### 1.4.6 全文搜索

搜索所有喜欢 "rock climbing" 的员工：

```bash
GET /megacorp/employee/_search
{
    "query" : {
        "match" : {
            "about" : "rock climbing"
        }
    }
}
```

结果（**两条都命中，但分数不同**）：

| 命中 | `_score` | 原因 |
|---|---|---|
| John Smith（第 1 名） | **0.16273327** | `about` 字段明确写了 "rock climbing" |
| Jane Smith（第 2 名） | **0.016878016** | `about` 只有 "rock albums"，**只匹配了 rock，没匹配 climbing** |

> [!note] 核心考点：**相关性评分**
> 默认情况下 ES 按 **结果相关性评分**（文档与查询条件的匹配程度）对结果集排序。
> 这是一个**由 **倒排索引** 驱动的"包含即命中"模型**：`match` 默认把查询串分词后按 **OR** 组合，所以**只命中部分词也会返回结果，只是分数低**。这叫**召回优先、精度靠排序**。

##### 1.4.7 短语搜索（match_phrase）

要求 "rock" 和 "climbing" **同时出现且相邻**：

```bash
GET /megacorp/employee/_search
{
    "query" : {
        "match_phrase" : {
            "about" : "rock climbing"
        }
    }
}
```

##### 1.4.8 高亮搜索（highlight）

```bash
GET /megacorp/employee/_search
{
    "query" : {
        "match_phrase" : {
            "about" : "rock climbing"
        }
    },
    "highlight": {
        "fields" : {
            "about" : {}
        }
    }
}
```

响应中多出 `highlight` 部分：

```json
{
   "hits": {
      "total":      1,
      "max_score":  0.23013961,
      "hits": [
         {
            "_score":         0.23013961,
            "_source": { "about": "I love to go rock climbing", ... },
            "highlight": {
               "about": [
                  "I love to go <em>rock</em> <em>climbing</em>"
               ]
            }
         }
      ]
   }
}
```

- 匹配到的单词用 `<em></em>` 标识（**默认高亮标签，可用 `pre_tags`/`post_tags` 改**）。

#### 1.5 分析（aggregations）

**聚合**（aggregations）允许在数据上生成复杂的分析统计，**很像 SQL 的 `GROUP BY` 但功能更强大**。

需求：所有姓 "Smith" 的人**最大的共同点**（兴趣分布）：

```bash
GET /megacorp/employee/_search
{
  "query": {
    "match": {
      "last_name": "smith"
    }
  },
  "aggs": {
    "all_interests": {
      "terms": {
        "field": "interests"
      }
    }
  }
}
```

结果：

```json
{
   "hits": { ... },
   "aggregations": {
      "all_interests": {
         "buckets": [
            { "key": "music",    "doc_count": 2 },
            { "key": "forestry", "doc_count": 1 },
            { "key": "sports",   "doc_count": 1 }
         ]
      }
   }
}
```

> [!note] 核心考点
> - 聚合**与查询在同一请求里**：先 `query` 圈定文档集，再 `aggs` 在这个集合上分组统计。
> - `terms` 聚合产出 `buckets`（桶），每桶有 `key` + `doc_count`，**默认按 doc_count 倒序**。
> - 注意此处 `interests` 是字符串字段，能做 terms 聚合是因为它**默认有 doc_values / 未分析的索引结构**（现代 ES 中 `text` 字段默认不能聚合，需 `keyword` 子字段——详见第 6、16 章）。

#### 1.6 部署

##### 1.6.1 目录布局

| 目录 | 说明 | 时机 |
|---|---|---|
| `bin` | 运行 ES 实例和插件管理所需的脚本 | 安装即有 |
| `config` | 配置文件所在目录 | 安装即有 |
| `lib` | ES 使用的库 | 安装即有 |
| `data` | ES 使用的**所有数据**的存储位置 | **启动后创建**（不存在时） |
| `logs` | 事件和错误记录的文件 | **启动后创建** |
| `plugins` | 存储安装插件的地方 | **启动后创建** |
| `work` | ES 使用的临时文件 | **启动后创建** |

##### 1.6.2 配置 Elasticsearch

- 配置位于 `config` 目录：`elasticsearch.yml` 和 `logging.yml`。

| 文件/属性 | 说明 |
|---|---|
| `elasticsearch.yml` | 服务器默认配置。**部分配置可在运行时更改，也可作为集群状态的一部分保留** → 所以文件里的值**可能不准确**（与实际运行时不一致） |
| `logging.yml` | 定义多少信息写入系统日志 |
| `cluster.name` | 集群名，用于区分不同集群；**配置成相同名字的节点形成一个集群**。属于**运行时不可更改**的两个值之一 |
| `node.name` | 实例（该节点）名。**可不定义**，ES 自动选一个唯一名字；因**每次启动时选择**，所以**每次重启后名称可能不一样**。可通过 API 获取 |

> [!note] 记忆点
> 只有 **`cluster.name` 和 `node.name` 这两个值不可能在运行时更改**。

**必做的系统调优**：

| 项 | 要求 |
|---|---|
| 文件描述符 | ES 建立索引（尤其有很多**分片**和副本时）会创建很多文件，**系统不能限制打开的文件描述符小于 32000 个**。Linux 在 `/etc/security/limits.conf` 修改；当前值用 `ulimit` 命令查看 |
| JVM 堆 | 单个 ES 实例的 JVM 堆内存，**小型部署 1024M 足够**；大型项目用 `ES_HEAP_SIZE` 变量设置 |

##### 1.6.3 运行 Elasticsearch

```bash
# Linux
./elasticsearch
# Windows
elasticsearch.bat
```

- 工作时使用**两个端口**：HTTP/REST API 端口 + 传输模块端口（集群内及 Java 客户端通信）。
- **HTTP API 默认端口 9200**，可用 `http://127.0.0.1:9200` 检查是否就绪：

```json
{
  "status" : 200,
  "name" : "Spidercide",
  "cluster_name" : "elasticsearch",
  "version" : {
    "number" : "1.7.2",
    "build_hash" : "e43676b1385b8125d647f593f7202acbd816e8ec",
    "build_timestamp" : "2015-09-14T09:49:53Z",
    "build_snapshot" : false,
    "lucene_version" : "4.10.4"
  },
  "tagline" : "You Know, for Search"
}
```

> [!info] 版本快照
> 书中示例集群为 **ES 1.7.2 / Lucene 4.10.4**。`"tagline": "You Know, for Search"` 是 ES 的经典标语。

- **默认端口不可用时，引擎自动绑定到下一个可用端口**，启动日志形如：

```
[2015-10-12 08:03:01,580][INFO ][http] [Bucky] bound_address {inet[/0:0:0:0:0:0:0:0:9200]}, publish_address {inet[/192.168.1.101:9200]}
```

> [!warning] 易错点
> 日志中 `[http]` 代表 HTTP 模块。**别把它和传输模块端口（9300）的日志搞混**——前者是 REST 入口，后者是节点互联入口。
> "自动绑定到下一个端口"看似贴心，实际是**集群节点不一致的常见坑**：你以为连的是 9200，节点实际在 9201。

- 想构建**两个节点**的集群：把 ES **解压到另一个目录**，然后运行第二个实例。

##### 1.6.4 关闭 Elasticsearch

```bash
# 方式一
Ctrl+C 或 kill

# 方式二：关闭整个集群
curl -XPOST http://localhost:9200/_cluster/nodes/_shutdown

# 关闭单一节点（节点标识符为 e43676b1385b8125d647f593f7202acbd816e8ec）
curl -XPOST http://localhost:9200/_cluster/nodes/e43676b1385b8125d647f593f7202acbd816e8ec/_shutdown
```

> [!warning] 已移除的 API
> `_cluster/nodes/_shutdown` 在 **ES 1.6 引入、2.x 后彻底移除**（出于安全考虑，不能远程关停节点）。现代做法是停止进程 / systemd 服务。

> [!question] 第 1 章自测
> 1. ES 与 RDBMS 的四层类比分别是什么？为什么这个类比现在被认为不严谨？
> 2. 9300 和 9200 各自服务什么？Java 客户端版本不一致会怎样？
> 3. `PUT` 一个已存在的 ID 会发生什么？`HEAD` 请求的响应有什么特点？
> 4. `match` 与 `match_phrase` 在 "rock climbing" 这个例子上结果差多少？为什么 Jane 也会被召回？
> 5. ES 的文件描述符下限是多少？在哪改？

### 第 2 章 分布式集群

> [!abstract] 本章主线
> 从一个空节点出发，演一遍集群的生命周期：**空集群 → 集群健康 → 添加索引 → 增加故障转移 → 横向扩展 → 继续扩展 → 应对故障**。
> 全章的灵魂概念是 **分片（shard）——它既是数据的容器，也是 ES 在集群中分发数据的最小工作单元**。

#### 2.1 空集群

> [!info] 建议复习原书图表：「只有一个空节点的集群」
> 一句话概括：单节点集群里 `CLUSTER` 框内只有 `NODE 1 MASTER`，**没有分片**；核心结论是**主节点只是"管理者"而非"数据必经之路"**，它不参与文档级变更与搜索，因此**流量增长时主节点不会成为瓶颈**。

| 概念 | 定义 |
|---|---|
| **节点 node** | 一个 Elasticsearch 实例 |
| **集群 cluster** | 一个或多个具有相同 `cluster.name` 的节点，协同工作、分享数据和负载 |
| 集群的自愈 | 加入/删除节点时，集群**会感知到并平衡数据** |
| **主节点 master** | 集群中被**选举**出来的节点，临时管理集群级别的变更（新建/删除索引、增加/移除节点） |

> [!note] 核心考点：主节点不扛流量
> **主节点不参与文档级别的变更或搜索** —— 这意味着在流量增长时主节点**不会成为集群的瓶颈**。**任何节点都可以成为主节点**。示例集群只有一个节点，所以它由它自己充当主节点。

- **用户可与集群中的任何节点通信（包括主节点）**。每个节点都知道文档存在于哪个节点上，能转发请求到相应节点；**我们访问的那个节点负责收集各节点返回的数据，最后一起返回给客户端**。这一切都由 ES 处理。

#### 2.2 集群健康

ES 集群能监控很多信息，但**只有一个最重要：集群健康（cluster health）**，三种状态：`green`、`yellow`、`red`。

```bash
GET /_cluster/health
```

空集群返回：

```json
{
   "cluster_name":          "elasticsearch",
   "status":                "green",
   "timed_out":             false,
   "number_of_nodes":       1,
   "number_of_data_nodes":  1,
   "active_primary_shards": 0,
   "active_shards":         0,
   "relocating_shards":     0,
   "initializing_shards":   0,
   "unassigned_shards":     0
}
```

**颜色含义（必背）**：

| 状态 | 含义 |
|---|---|
| **green** | 所有主要分片和复制分片都可用 |
| **yellow** | 所有主要分片可用，但**不是所有复制分片**都可用 |
| **red** | **不是所有的主要分片**都可用 |

> [!warning] 易错点：yellow ≠ 不可用
> `yellow` 只表示"副本没分配全"，**主分片都在，集群是可以正常处理请求的**。真正的危险信号是 `red`——**有主分片缺失，写入/读取该分片的数据会失败**。
> 另一个易错点：查询集群健康默认**不是实时同步的**，可加 `?wait_for_status=green&timeout=50s` 让它阻塞等待状态达成（脚本化部署常用）。

#### 2.3 添加索引

##### 2.3.1 索引与分片的关系

| 概念 | 定义 |
|---|---|
| **索引 index** | 一个用来指向一个或多个**分片**的**逻辑命名空间（logical namespace）** |
| **分片 shard** | 最小级别的**"工作单元（worker unit）"**，保存索引中**所有数据的一部分** |
| 分片的本质 | **分片就是一个 Lucene 实例，本身就是一个完整的搜索引擎** |
| 应用视角 | 文档存储在分片中并在分片中被索引，但**应用不与分片直接通信**，而是与索引通信 |

- **分片是 ES 在集群中分发数据的关键**：把分片想象成数据的容器，文档存在分片里，分片再被分配到节点上。
- **集群扩容/缩小时，ES 会自动在节点间迁移分片，使集群保持平衡**。

##### 2.3.2 主分片 vs 复制分片

| | **主分片 primary shard** | **复制分片 replica shard** |
|---|---|---|
| 归属 | 索引中每个文档**属于一个单独的主分片** | 主分片的一个副本 |
| 作用 | **决定索引最多能存储多少数据** | ① 防止硬件故障导致数据丢失 ② **可以提供读请求**（搜索或从别的 shard 取回文档） |
| 数量变更 | **索引创建完成时数量就固定了** | **可以随时调整** |

> [!note] 核心考点：容量上限
> **主分片的数量决定了索引最多能存储多少数据**（理论上单个主分片能存多少没有限制，实际限制取决于：硬件存储大小、文档大小和复杂度、如何索引和查询文档、期望的响应时间）。
> 这条是**分片设计的第一原则**：主分片数一旦定死就不能改，只能靠 reindex 重建——**宁可前期多估一点，也不要到 PB 级才发现不够**。

##### 2.3.3 创建索引示例（3 主分片 + 1 副本）

默认情况下一个索引被分配 **5 个主分片**。演示用改为 3 主分片 + 1 复制分片（每个主分片都有一个复制分片）：

```bash
PUT /blogs
{
   "settings" : {
      "number_of_shards" : 3,
      "number_of_replicas" : 1
   }
}
```

> [!info] 建议复习原书图表：「三个主分片都被分配到 Node 1」
> 一句话概括：`NODE 1 MASTER` 上放了 `P0 P1 P2` 三个主分片，**副本一个都没分配**；核心结论是**同一个节点上保存相同数据的副本没有意义**（节点挂了副本一起丢），所以单节点集群**必然是 yellow**。

```json
{
   "cluster_name":          "elasticsearch",
   "status":                "yellow",
   "timed_out":             false,
   "number_of_nodes":       1,
   "number_of_data_nodes":  1,
   "active_primary_shards": 3,
   "active_shards":         3,
   "relocating_shards":     0,
   "initializing_shards":   0,
   "unassigned_shards":     3
}
```

- 三个复制分片都是 **unassigned** 状态（未被分配给节点）。
- 此时**集群功能完备，但依旧存在因硬件故障导致数据丢失的风险**。

#### 2.4 增加故障转移

- 单节点运行 = **单点故障风险——没有数据备份**。防单点故障唯一要做的就是**启动另一个节点**。
- **一个节点可以启动多个 Elasticsearch 实例**。
- 只要第二个节点与第一个节点**有相同的 `cluster.name`**（见 `./config/elasticsearch.yml`），它就能自动发现并加入第一个节点所在的集群。

> [!warning] 排查清单：节点加不进集群
> 若没有自动发现，**检查日志找出哪里出了问题**。常见原因：① **网络广播被禁用**；② **防火墙阻止了节点通信**（别忘了 **9300 端口**，见 1.2.1）。

> [!info] 建议复习原书图表：「双节点集群——所有的主分片和复制分片都已分配」
> 一句话概括：`NODE 1 MASTER` 上 `P0 P1 P2`、`Node2` 上 `R0 R1 R2`，**主分片与其副本永不同机**；核心结论是**副本既是高可用保险也是读吞吐放大器**。

- **文档的索引将首先被存储在主分片中，然后并发复制到对应的复制节点上** —— 这确保数据在主节点和复制节点上都可以被检索。

```json
{
   "cluster_name":          "elasticsearch",
   "status":                "green",
   "timed_out":             false,
   "number_of_nodes":       2,
   "number_of_data_nodes":  2,
   "active_primary_shards": 3,
   "active_shards":         6,
   "relocating_shards":     0,
   "initializing_shards":   0,
   "unassigned_shards":     0
}
```

集群**不仅功能完备，而且高可用**。`active_shards = 6`（3 主 + 3 副本）。

#### 2.5 横向扩展

启动第三个节点，集群会**重新组织自己**：

> [!info] 建议复习原书图表：「三节点集群的分片重平衡」
> 一句话概括：`Node3` 分别拿到了来自 Node 1 和 Node 2 的一个分片，使**每个节点两个分片**；核心结论是**分片本身就是一个完整搜索引擎，可以使用单一节点的所有资源**——所以分片分散度 = 资源利用率。

- 我们有 6 个分片（3 主 + 3 副本），**最多可以扩展到 6 个节点**，每个节点一个分片，**每个分片可以 100% 使用这个节点的资源**。

#### 2.6 继续扩展

要扩展到 6 个以上节点怎么办？

- 主分片数量在创建索引时已确定，**这个数量定义了能存储到索引里数据的最大数量**。
- 但**主分片和复制分片都可以处理读请求**（搜索或文档检索）。所以**数据冗余越多，能处理的搜索吞吐量就越大**。
- **复制分片的数量可以在运行中的集群中动态变更**。把副本从 1 增到 2：

```bash
PUT /blogs/_settings
{
   "number_of_replicas" : 2
}
```

此时 `blogs` 索引有 **9 个分片：3 主 + 6 副本**，意味着能扩展到 9 个节点（每节点一个分片），**搜索性能相比原始三节点集群提升 3 倍**。

> [!warning] 反直觉结论：加副本不是万能的
> **在同样数量的节点上增加更多的复制分片并不能提高性能** —— 因为平均每个分片占有的硬件资源减少（每个分片变小了但节点资源没变，分片数变多 → 争抢）。
> **吞吐量要提升，必须增加硬件（节点）。** 副本只解决"可用性和并发读能力"，不解决"单机资源不够"。

#### 2.7 应对故障

杀掉第一个节点的进程（它恰好是主节点）：

1. **一个集群必须要有一个主节点才能功能正常** → 集群做的第一件事是**选举新主节点：Node 2**。
2. 主分片 1 和 2 随 Node 1 丢失，**索引在丢失主分片时不能正常工作** → 此时集群健康为 **`red`**。
3. 丢失的两个主分片的**完整拷贝存在于其他节点上** → 新主节点做的第一件事：**把 Node 2 和 Node 3 上的复制分片升级为主分片** → 集群健康回到 **`yellow`**。
4. **这个提升是瞬间完成的，就好像按了一下开关。**

> [!question] 为什么恢复后是 yellow 而不是 green？
> 因为**指定了每个主分片对应 2 个复制分片，当前却只有 1 个复制分片被分配**。但不用担心：**此时再杀掉 Node 2，程序依然可以在不丢失数据的情况下继续运行**，因为 Node 3 还有每个分片的拷贝。

- **重启 Node 1 后**：集群将重新分配丢失的复制分片；**如果 Node 1 依旧有旧分片的拷贝，它会尝试再利用它们，只会从主分片上复制在故障期间有数据变更的那一部分**。

> [!note] 核心考点：增量恢复
> 恢复不是全量拷贝，**只复制故障期间发生变更的那部分数据**——这是 ES 故障恢复快的关键。

> [!question] 第 2 章自测
> 1. `green/yellow/red` 的精确定义分别是什么？yellow 能不能正常服务？
> 2. 主分片数量和副本数量，哪个能改、哪个不能改？为什么？
> 3. 3 主 1 副的索引，总共有几个分片？最多能扩展到几个节点？
> 4. 杀了主节点后，集群依次经历哪几种健康状态？副本提升为主分片是否丢数据？
> 5. "在同样节点数上加副本提升性能"这句话为什么是错的？

### 第 3 章 数据

> [!abstract] 本章主线
> 讲清"**一份数据在 ES 里到底长什么样、怎么进来、怎么出去、怎么改、怎么并发安全**"。
> 关键词：**文档 = 顶层根对象序列化成的 JSON**、**元数据三元组**、**`_version` 乐观并发控制**、**`mget` / `bulk` 批量**、**URI 查询字符串参数**。

#### 3.1 数据吞吐（本章引子）

| 要点 | 说明 |
|---|---|
| 关系型存储的痛点 | 把面向对象程序里的对象存成**行和列**（相当于电子表格）→ **对象的灵活性不复存在** |
| JSON 的地位 | **JSON（JavaScript Object Notation）** 是可读的、以文本表示对象的方式，已成为 **NoSQL 世界数据交换的事实标准**。对象被序列化为 JSON 后即 **JSON 文档** |
| ES 的定位 | **分布式的文档（document）存储引擎**，可**实时**存储并检索复杂数据结构——序列化的 JSON 文档 |
| 默认全索引 | **每一个字段的数据都是默认被索引的**，也就是每个字段专门有一个**反向索引（**倒排索引**）**用于快速检索 |

> [!note] 核心考点
> "每个字段都有一个反向索引" 是 ES 与传统数据库最本质的差异：**ES 的索引是"字段级"的，不是"建了索引才快"**——所有字段默认可搜。

#### 3.2 文档

##### 3.2.1 什么是文档

- 程序中大多实体或对象能被序列化为**包含键值对的 JSON 对象**：键（key）是字段（field）或属性（property）名；值（value）可以是字符串、数字、布尔、另一个对象、值数组，或特殊类型（日期字符串、地理位置对象）。
- **每个文档可以有不同的字段**，程序开发阶段**不必确定有哪些字段**。

```json
{
    "name":         "John Smith",
    "age":          42,
    "confirmed":    true,
    "join_date":    "2014-06-01",
    "home": {
        "lat":      51.5,
        "lon":      0.1
    },
    "accounts": [
        { "type": "facebook", "id": "johnsmith" },
        { "type": "twitter",  "id": "johnsmith" }
    ]
}
```

| 术语 | 定义 |
|---|---|
| **对象 Object** | 一个 JSON 结构体——类似于哈希、hashmap、字典或关联数组；**对象中还可能包含其他对象** |
| **文档 Document** | 在 ES 中有**特殊含义**：特指**最顶层结构 / 根对象（root object）**序列化成的 JSON 数据，以**唯一 ID** 标识并存储于 ES 中 |

> [!note] 术语辨析（必考）
> 可以认为 object 和 document 等价相通，但**严格说 document 只指"根对象"**——嵌套在里面的 `home`、`accounts[]` 里的元素**不是文档**，只是对象。

##### 3.2.2 文档元数据

一个文档不只有数据，还包含**元数据（metadata）**。三个必须的元数据节点：

| 节点 | 说明 |
|---|---|
| `_index` | 文档存储的地方 |
| `_type` | 文档代表的对象的类 |
| `_id` | 文档的唯一标识 |

**`_index`**：

- 类似于关系型数据库里的"数据库"——存储和索引关联数据的地方。
- 事实上**数据被存储和索引在 **分片**（shards）中，索引只是一个把一个或多个分片分组在一起的逻辑空间**。
- 创建索引唯一要做的仅仅是**选择一个索引名**。命名规则：**必须全部小写，不能以下划线开头，不能包含逗号**。

**`_type`**：

- 使用相同类型（type）的文档表示相同的"事物"，因为**数据结构也相同**；文档类型可以区分单个索引中不同对象。
- **每个类型都有自己的 **映射**（mapping）或结构定义**，就像传统数据库表中的列一样。所有类型下的文档存储在同一个索引下，但**类型的 mapping 告诉 ES 不同的文档如何被索引**。
- **不同文档类型不能为相同的属性设置不同的类型**——同一个索引中所有文档类型里，一个叫 `title` 的字段**必须具有相同的类型**。
- `_type` 的名字**可以是大写或小写，不能包含下划线或逗号**。

**`_id`**：

- `id` 仅仅是一个字符串，**与 `_index` 和 `_type` 组合时，可在 ES 中唯一标识一个文档**。
- 创建文档时可以自定义 `_id`，也可以让 ES 自动生成。

> [!warning] 易错点：字段名冲突
> "不同 type 下同名字段必须同类型" 这条限制，是后来 **type 被彻底废弃的直接原因之一**——底层 Lucene 里这些字段共用一个 **倒排索引**，类型冲突无从调和。见 1.3.1 的 type 过时说明。

#### 3.3 索引一个文档

文档通过 **index API** 被索引。文档通过 `_index`、`_type`、`_id` **唯一确定**。

##### 3.3.1 使用自己的 ID

```bash
PUT /{index}/{type}/{id}
{
	"field" : "value",
	...
}
```

```bash
PUT /website/blog/123
{
  "title": "My first blog entry",
  "text":  "Just trying this out...",
  "date":  "2014/01/01"
}
```

响应：

```json
{
   "_index":    "website",
   "_type":     "blog",
   "_id":       "123",
   "_version":  1,
   "created":   true
}
```

> [!note] 核心考点：`_version`
> **ES 中每个文档都有版本号，每当文档变化（包括删除）都会使 `_version` 增加。**

##### 3.3.2 自增 ID

- 请求结构变化：**`PUT` 变成 `POST`**。因为想更改列表中的文档索引，而不是创建一个新的实体（原文如是解释）。
- 原来是"把文档存储到某个 ID 对应的空间"，现在是"**把这个文档添加到某个 `_type` 下**"。

```bash
POST /website/blog/
{
  "title": "My second blog entry",
  "text":  "Still trying this out...",
  "date":  "2014/01/01"
}
```

```json
{
   "_index":    "website",
   "_type":     "blog",
   "_id":       "wM0OSFhDQXGZAWDf0-drSA",
   "_version":  1,
   "created":   true
}
```

| 要点 | 说明 |
|---|---|
| 生成 ID 长度 | **自动生成的 ID 有 22 个字符长**（URL-safe Base64 编码的 UUID） |
| 使用前提 | **只有当该索引是唯一数据来源时，才能这么做** |

> [!warning] 易错点
> 如果 ES 只是"从主数据库同步来的副本"，就**不能用自增 ID**——因为主库的记录 ID 才是权威标识，两边 ID 对不上就无法增量更新。这种情况见 3.9.3 外部版本控制。

#### 3.4 检索文档

##### 3.4.1 GET 与 pretty

```bash
GET /website/blog/123?pretty
```

```json
{
  "_index" :   "website",
  "_type" :    "blog",
  "_id" :      "123",
  "_version" : 1,
  "found" :    true,
  "_source" :  {
      "title": "My first blog entry",
      "text":  "Just trying this out...",
      "date":  "2014/01/01"
  }
}
```

| 要点 | 说明 |
|---|---|
| `pretty` 参数 | 可在**任意查询字符串**中增加，让 ES **美化输出（pretty-print）JSON** 以便阅读 |
| **`_source` 不会被美化** | 它的样子**与我们输入的一致**（原文强调） |
| 文档不存在 | 依旧会得到一个 JSON，但 **`found` 变成 `false`**，**HTTP 状态码变成 `404 Not Found`** 代替 `200 OK` |

##### 3.4.2 检索文档的一部分

```bash
GET /website/blog/123?_source=title,text
```

```json
{
  "_index" :   "website",
  "_type" :    "blog",
  "_id" :      "123",
  "_version" : 1,
  "exists" :   true,
  "_source" : {
      "title": "My first blog entry" ,
      "text":  "Just trying this out..."
  }
}
```

只要 `_source` 不要其他元数据：

```bash
GET /website/blog/123/_source
```

```json
{
   "title": "My first blog entry",
   "text":  "Just trying this out...",
   "date":  "2014/01/01"
}
```

> [!warning] 原文笔误标注
> 上例响应里写的是 `"exists": true`，而 3.4.1 与其它各处均为 **`"found": true`**。**这是原文/语料的笔误**，实际 ES 返回的元数据字段是 `found`，不是 `exists`。

#### 3.5 检查文档是否存在

用 **`HEAD`** 方法代替 `GET`。**HEAD 请求不会返回响应体，只有 HTTP 头**：

```
# 存在
HTTP/1.1 200 OK
Content-Type: text/plain; charset=UTF-8
Content-Length: 0

# 不存在
404 Not Found
```

> [!tip] 实用价值
> HEAD 比 GET 省的是 **传输 `_source` 的带宽**。做"存在性判断"的高频探测（如去重检查）**必须用 HEAD**。

#### 3.6 更新整个文档

- **文档在 ES 中是不可变的——我们不能修改它们**。要更新已存在的文档，只能**重建索引（reindex）或者替换掉它**。

```bash
PUT /website/blog/123
{
  "title": "My first blog entry",
  "text":  "I am starting to get the hang of this...",
  "date":  "2014/01/02"
}
```

```json
{
  "_index" :   "website",
  "_type" :    "blog",
  "_id" :      "123",
  "_version" : 2,
  "created":   false 
}
```

| 要点 | 说明 |
|---|---|
| `created: false` | 因为同索引、同类型下**已存在同 ID 的文档** |
| 内部实现 | ES **标记旧文档为删除并添加一个完整的新文档**。旧版本文档**不会立即消失**，但也不能再访问；ES 会在继续索引更多数据时**清理被删除的文档** |

> [!note] 核心考点：不可变 + 段合并
> "文档不可变"是 Lucene **倒排索引** 设计的直接后果——更新 = **标记删除 + 追加新文档**。这解释了：① 为什么更新比写入贵；② 为什么磁盘会膨胀（需 **段合并** 回收）；③ 为什么 `_version` 每次都 +1。详见第 17 章。

#### 3.7 创建一个新文档

`_index`、`_type`、`_id` 三者唯一确定一个文档。要保证"只创建不覆盖"，两种方法（**其实做的是同一件事**）：

```bash
# 方法一：op_type 查询参数
PUT /website/blog/123?op_type=create
{ ... }

# 方法二：URL 后加 /_create 端点
PUT /website/blog/123/_create
{ ... }
```

| 结果 | 响应 |
|---|---|
| 成功 | 正常元数据，状态码 **`201 Created`** |
| 已存在 | 状态码 **`409 Conflict`** |

```json
{
  "error" : "DocumentAlreadyExistsException[[website][4] [blog][123]:
             document already exists]",
  "status" : 409
}
```

#### 3.8 删除文档

```bash
DELETE /website/blog/123
```

```json
# 找到
{
  "found" :    true,
  "_index" :   "website",
  "_type" :    "blog",
  "_id" :      "123",
  "_version" : 3
}

# 未找到
{
  "found" :    false,
  "_index" :   "website",
  "_type" :    "blog",
  "_id" :      "123",
  "_version" : 4
}
```

> [!warning] 反直觉：删不存在的文档，`_version` 也 +1
> 尽管文档不存在（`found: false`），**`_version` 依旧增加了**。这是**内部记录的一部分，它确保在多节点间不同操作可以有正确的顺序**。

- **删除一个文档也不会立即从磁盘上移除，它只是被标记成已删除**；ES 会在之后添加更多索引时才在后台清理。

#### 3.9 处理冲突

##### 3.9.1 问题背景与两种并发控制

用 index API 更新文档时，我们**读取原始文档 → 做修改 → 一次性重新索引整个文档（whole document）**。**最近的索引请求会生效**——ES 中只存储最后被索引的任何文档。**如果其他人同时也修改了这个文档，他们的修改将会丢失**。

| 方法 | 假设 | 机制 |
|---|---|---|
| **悲观并发控制** | 冲突**经常发生** | 把访问**区块化**：典型例子是**读一行数据前锁定这行**，确保只有加锁的那个线程可以修改这行 |
| **乐观并发控制** | 冲突**不经常发生** | **不区块化访问**；如果读写过程中数据发生了变化，**更新操作将失败**。由程序决定失败后如何解决：重新尝试更新、刷新数据（重新读取）或直接反馈给用户 |

##### 3.9.2 ES 的乐观并发控制

- ES 是分布式的。文档被创建、更新或删除时，**新版本会被复制到集群的其他节点**。
- ES **既是同步的又是异步的**：这些复制请求**平行发送，并无序（out of sequence）到达目的地**。
- 因此需要一种方法确保**老版本永远不会覆盖新版本** → 用 `_version`：**当旧版本出现在新版本之后，它会被简单地忽略**。

操作流程：

```bash
# 1. 创建，_version = 1
PUT /website/blog/1/_create
{ "title": "My first blog entry", "text": "Just trying this out..." }

# 2. 检索，拿到 _version = 1
GET /website/blog/1

# 3. 带 version 参数重新索引：只在 _version 仍是 1 时生效
PUT /website/blog/1?version=1
{
  "title": "My first blog entry",
  "text":  "Starting to get the hang of this..."
}
```

```json
# 成功
{ "_index": "website", "_type": "blog", "_id": "1", "_version": 2, "created": false }
```

```json
# 再跑一次同样的请求（仍指定 version=1）→ 409 Conflict
{
  "error" : "VersionConflictEngineException[[website][2] [blog][1]:
             version conflict, current [2], provided [1]]",
  "status" : 409
}
```

> [!note] 核心考点
> **所有更新和删除文档的请求都接受 `version` 参数**，它允许你在代码中增加**乐观锁控制**。

##### 3.9.3 使用外部版本控制系统

场景：用其他数据库做**主数据库**，ES 只用来搜索；主库变化就拷贝到 ES。多个进程负责同步 → 同样的并发问题。

- 如果主数据库**有版本字段**（或 timestamp 之类可用于版本控制的字段），可在查询字符串后加 **`version_type=external`** 来复用这些版本号。
- 版本号必须是**整数，大于零小于 `9.2e+18`**（**Java 中的正 long**）。

| | 内部版本 | **外部版本 `version_type=external`** |
|---|---|---|
| 检查逻辑 | 检查 `_version` 是否**与请求中指定的一致** | 检查 `_version` **是否小于**指定的版本；**小于则报错** |
| 成功后的 `_version` | ES 自增 | **外部版本号被直接存储到 `_version`** |

```bash
PUT /website/blog/2?version=5&version_type=external
{ "title": "My first external blog entry", "text": "Starting to get the hang of this..." }
# → _version: 5, created: true

PUT /website/blog/2?version=10&version_type=external
{ "title": "My first external blog entry", "text": "This is a piece of cake..." }
# → _version: 10, created: false
```

- 重跑上一个请求会返回冲突错误，因为**指定的外部版本号不大于当前 ES 中的版本**。
- 外部版本号**不仅在索引和删除请求中可以指定，也可以在创建（create）新文档中指定**。

#### 3.10 文档局部更新

##### 3.10.1 用 `doc` 做局部更新

- 文档不可变，**update API 必须遵循同样的规则**。表面看是局部更新，**内部却是同样的"检索 → 修改 → 重建索引"流程**。
- 好处：**减少了其他进程可能导致冲突的修改**（缩小了冲突窗口）。
- 合并规则：**对象合并在一起，存在的标量字段被覆盖，新字段被添加**。

```bash
POST /website/blog/1/_update
{
   "doc" : {
      "tags" : [ "testing" ],
      "views": 0
   }
}
```

```json
# 响应
{ "_index": "website", "_id": "1", "_type": "blog", "_version": 3 }
```

```json
# 检索结果
{
   "_index": "website", "_type": "blog", "_id": "1", "_version": 3, "found": true,
   "_source": {
      "title":  "My first blog entry",
      "text":   "Starting to get the hang of this...",
      "tags": [ "testing" ],
      "views":  0
   }
}
```

##### 3.10.2 使用脚本局部更新

- 脚本支持非常多的 API：搜索、排序、**聚合**和文档更新。脚本可以通过**请求的一部分**、**检索特殊的 `.scripts` 索引**或**从磁盘加载**方式执行。
- 脚本中用 **`ctx._source`** 表示 `_source` 字段内容。

```bash
# 直接内联脚本：views 自增
POST /website/blog/1/_update
{ "script" : "ctx._source.views+=1" }

# 带 params：把新标签作为参数而不是硬编码，便于 ES 复用（不必每次重新编译脚本）
POST /website/blog/1/_update
{
   "script" : "ctx._source.tags+=new_tag",
   "params" : { "new_tag" : "search" }
}
```

```json
{
   "_index": "website", "_type": "blog", "_id": "1", "_version": 5, "found": true,
   "_source": {
      "title":  "My first blog entry",
      "text":   "Starting to get the hang of this...",
      "tags":  ["testing", "search"],
      "views":  1
   }
}
```

```bash
# 通过设置 ctx.op = delete 按条件删除文档
POST /website/blog/1/_update
{
   "script" : "ctx.op = ctx._source.views == count ? 'delete' : 'none'",
    "params" : { "count": 1 }
}
```

> [!warning] 语法演进
> 本书的 `"script": "..." ` 内联字符串写法是 **ES 1.x~5.x** 风格。现代 ES（6+）用对象形式：`"script": { "source": "ctx._source.views += 1", "lang": "painless", "params": {...} }`，且默认语言是 **Painless**（Groovy/JS 脚本引擎已被移除，出于安全沙箱原因）。

##### 3.10.3 更新可能不存在的文档（upsert）

场景：存储浏览量计数器。新页面时不确定计数器是否存在，**更新不存在的文档会失败** → 用 **`upsert`** 参数定义在文档不存在时创建的初始内容：

```bash
POST /website/pageviews/1/_update
{
   "script" : "ctx._source.views+=1",
   "upsert": { "views": 1 }
}
```

| 第几次执行 | 行为 |
|---|---|
| 第一次 | `upsert` 值被**索引为一个新文档**，初始化 `views` 为 1 |
| 之后 | 文档已存在，`script` 生效，`views` 递增 |

##### 3.10.4 更新和冲突

- 局部更新只是**缩小了冲突窗口，无法完全避免**：其他进程在 update 进行重建索引时修改文档的情况依旧可能发生。
- 为避免丢失数据，**update API 在检索（retrieve）阶段检索文档的当前 `_version`，然后在重建索引（reindex）阶段通过 index 请求提交**。若其他进程在此期间修改了文档，`_version` 将不能被匹配，**更新失败**。
- 对于**顺序无关**的局部更新（如两个进程都给页面浏览量 +1，谁先谁后无所谓）：冲突时**只需重新尝试**。

```bash
POST /website/pageviews/1/_update?retry_on_conflict=5
{
   "script" : "ctx._source.views+=1",
   "upsert": { "views": 0 }
}
```

| 要点 | 说明 |
|---|---|
| `retry_on_conflict` | 设置重试次数，**这个值默认为 0** |
| 适用 | **计数这类顺序无关的操作** |
| 不适用 | **顺序非常重要的情况**——此时用 index API 的 `version` 参数做 **乐观并发控制**（update API 也接受 `version` 参数） |

> [!note] 核心考点
> **update API 默认是 "last-write-wins"（保留最后更新）**，但它**依旧接受 `version` 参数**以支持乐观并发控制。

#### 3.11 检索多个文档（mget）

合并多个请求可以**避免每个请求单独的网络开销** → 用 **multi-get / mget API**。

```bash
GET /_mget
{
   "docs" : [
      { "_index" : "website", "_type" : "blog",      "_id" : 2 },
      { "_index" : "website", "_type" : "pageviews", "_id" : 1, "_source": "views" }
   ]
}
```

- 响应体也包含 `docs` 数组，**按请求定义的顺序排列**，每个响应与单独使用 get request 的响应体相同。

```json
{
   "docs" : [
      { "_index": "website", "_id": "2", "_type": "blog", "found": true,
        "_source": { "text": "This is a piece of cake...", "title": "My first external blog entry" },
        "_version": 10 },
      { "_index": "website", "_id": "1", "_type": "pageviews", "found": true,
        "_version": 2, "_source": { "views": 2 } }
   ]
}
```

**简化写法**：

```bash
# 同一 _index（甚至同一 _type）可在 URL 中定义默认值
GET /website/blog/_mget
{ "docs" : [ { "_id" : 2 }, { "_type" : "pageviews", "_id": 1 } ] }

# 所有文档同 _index 同 _type 时，用 ids 数组
GET /website/blog/_mget
{ "ids" : [ "2", "1" ] }
```

> [!warning] 易错点：mget 的 HTTP 状态码永远是 200
> **就算所有文档都找不到，请求也还是返回 200**，原因是 **mget 请求本身成功了**。
> 想知道每个文档是否成功，**必须检查 `found` 标志**——每个文档的检索和报告都是**独立的**。

#### 3.12 更省时的批量操作（bulk）

##### 3.12.1 bulk 请求体格式

bulk API 允许用**单一请求**实现多个文档的 `create`、`index`、`update`、`delete`。**这对索引日志活动这类数据流非常有用**（成百上千条为一个批次按序索引）。

```
{ action: { metadata }}\n
{ request body        }\n
{ action: { metadata }}\n
{ request body        }\n
...
```

| 注意点 | 说明 |
|---|---|
| ① | **每行必须以 `\n` 结尾，包括最后一行**（作为行有效分离的标记） |
| ② | **每一行的数据不能包含未被转义的换行符**——这意味着 **JSON 不能被美化打印** |
| ③ | **批量索引文件大小上限：100MB** |
| ④ | 一个批量请求**可以载入多个索引**，文档也可以有不同类型 |

##### 3.12.2 action 与 metadata

行为（action）必须是以下之一：

| action | 解释 |
|---|---|
| `create` | **当文档不存在时**创建之 |
| `index` | 创建新文档**或替换**已有文档 |
| `update` | 局部更新文档 |
| `delete` | 删除一个文档 |

- 在索引、创建、更新或删除时**必须指定 `_index`、`_type`、`_id` 元数据**。
- **请求体（request body）由文档的 `_source` 组成**：被 `index` 和 `create` 所必需；也被 `update` 所必需（组成应与 update API 一致：`doc`、`upsert`、`script` 等）。**`delete` 不需要请求体**。

```json
{ "delete": { "_index": "website", "_type": "blog", "_id": "123" }}
{ "create": { "_index": "website", "_type": "blog", "_id": "123" }}
{ "title":    "My first blog post" }
{ "index":  { "_index": "website", "_type": "blog" }}
{ "title":    "My second blog post" }
{ "update": { "_index": "website", "_type": "blog", "_id": "123", "_retry_on_conflict" : 3} }
{ "doc" : {"title" : "My updated blog post"} }
```

> [!warning] 易错点：必须用 `--data-binary`
> ```bash
> curl -XPOST 'localhost:9200/_bulk?pretty' --data-binary @document.json
> ```
> **用 `-d` 会丢掉换行符**，导致 bulk 解析失败——因为 `-d` 会剥离换行，而 bulk 的换行是**分隔符**。

##### 3.12.3 bulk 响应

响应包含 **`items` 数组**，罗列每个请求的结果，**顺序与请求顺序相同**。

```json
{
   "took": 4,
   "errors": false,
   "items": [
      { "delete": { "_index": "website", "_type": "blog", "_id": "123", "_version": 2, "status": 200, "found": true }},
      { "create": { "_index": "website", "_type": "blog", "_id": "123", "_version": 3, "status": 201 }},
      { "create": { "_index": "website", "_type": "blog", "_id": "EiwfApScQiiy7TIKFxRCTw", "_version": 1, "status": 201 }},
      { "update": { "_index": "website", "_type": "blog", "_id": "123", "_version": 4, "status": 200 }}
   ]
}
```

失败示例（**部分失败不影响其它**）：

```json
{
   "took": 3,
   "errors": true,
   "items": [
      { "create": { "_id": "123", "status": 409,
          "error": "DocumentAlreadyExistsException[[website][4] [blog][123]: document already exists]" }},
      { "index":  { "_id": "123", "_version": 5, "status": 200 }}
   ]
}
```

> [!note] 核心考点
> **每个子请求都被独立执行，一个子请求的错误不影响其它请求。** 只要有一个失败，顶层的 **`errors` 标记被设为 `true`**，错误细节在对应子请求中报告。
> → 所以**必须检查 `errors` 字段，不能只看 HTTP 200**。

##### 3.12.4 不要重复（URL 中指定默认 index/type）

```bash
POST /website/_bulk
{ "index": { "_type": "log" }}
{ "event": "User logged in" }

POST /website/log/_bulk
{ "index": {}}
{ "event": "User logged in" }
{ "index": { "_type": "blog" }}
{ "title": "Overriding the default type" }
```

- 你依旧可以**在元数据行覆盖 `_index` 和 `_type`**，没覆盖时使用 URL 中的值作为默认值。

##### 3.12.5 多大才算太大

- 整个批量请求**需要被加载到接受请求的节点的内存里**，所以**请求越大，给其它请求可用的内存就越小**。
- 有一个**最佳 bulk 请求大小**，超过它性能不再提升甚至下降；完全取决于硬件、文档大小和复杂度、索引和搜索负载。

| 调优建议（原文数值） | |
|---|---|
| 起始批次 | **1000 ~ 5000 个文档**；文档非常大时用较小批次 |
| 关注物理大小 | 一千个 **1kB** 文档和一千个 **1MB** 文档**大不相同** |
| 推荐批次物理大小 | **5 - 15 MB** |
| 硬上限 | **100 MB** |
| 找最佳点的方法 | 试着批量索引标准文档，**随着大小增长，当性能开始降低，说明批次太大了** |

#### 3.13 URI 中查询字符串参数

```bash
curl XGET 'localhost:9200/book/_serach?pretty&q=published:2013&df=title&explain=true&default_operator=AND'
```

> [!warning] 原文笔误标注
> 上例 URI 中的 **`_serach` 是拼写错误**，正确应为 **`_search`**。原文照抄保留，复习时以 `_search` 为准。
> （另：示例里 `curl XGET` 少了 `-`，正确写法是 `curl -XGET`。）

| 参数 | 作用 | 默认值 |
|---|---|---|
| `q` | 指定希望匹配的查询条件，如 `q=published:2013` | — |
| 查询语法 | 支持 **Lucene 语法**，被解析器分析为**词（term）和操作符（op）**；查短语：`q=title:"elasticsearch book"` | — |
| 操作符 `+` / `-` | **`+` 表示给定部分必须在文档中匹配，`-` 相反**（排除）。**没有操作符表示可以匹配但非强制** | — |
| `df` | **默认查询字段**：`q` 没指定字段时使用的字段 | **`_all` 字段** |
| `analyzer` | 定义用于分析查询的 **分析器** | **索引阶段的分析器** |
| `default_operator` | `OR` 或 `AND` | **`OR`**（只要一个条件匹配就返回） |
| `explain` | 查询解释器，`explain=true` | — （**会使性能下降**） |
| `fields` | 返回字段列表（逗号分隔） | **`_source`**（默认返回索引名、类型名、文档 ID、得分和 `_source`） |
| `sort` | 结果排序，`sort=published:desc` | **按 `_score` 降序** |
| `track_scores` | **自定义排序时 ES 会省略计算 `_score`**；若仍需得分，设 `track_scores=true` | — |
| `timeout` | 搜索超时，`timeout=5s` | **无超时** |
| `size` / `from` | 查询结果窗口（分页） | — |
| `analyze_wildcard` | 默认**通配符和前缀查询不会被分析**；设 `true` 改变此行为 | `false` |

> [!warning] 原文笔误标注
> 原文此处写作 **`analyze_ildcard`**，正确参数名是 **`analyze_wildcard`**（少了 `w`）。

- **示例**：`+title:book -description:cat` 找 **title 字段包含 book 但 description 字段不包含 cat** 的文档。

> [!question] 第 3 章自测
> 1. 文档元数据的三元组是什么？索引名的命名规则（三条）？`_type` 名字的限制？
> 2. 为什么"不同 type 下同名字段必须同类型"？这导致了什么后果？
> 3. 更新一个文档在 ES 内部到底发生了什么（`_version`、旧文档、磁盘清理）？
> 4. 内部版本号与 `version_type=external` 的检查逻辑差别是什么？外部版本号取值范围？
> 5. `op_type=create` 与 `POST /index/type/` 在防覆盖上的区别？各自返回什么状态码？
> 6. mget 为什么总返回 200？bulk 为什么必须用 `--data-binary`？bulk 批次推荐物理大小？
> 7. `retry_on_conflict` 默认值是多少？它适用于哪类操作、不适用于哪类？

### 第 4 章 分布式文档存储

> [!abstract] 本章主线
> 上一章解决"文档是什么"，本章解决"**文档落在哪个分片、写进去经过几跳、读出来经过几跳、多文档怎么拆**"。
> 关键公式只有一个：**`shard = hash(routing) % number_of_primary_shards`**，其余全部围绕它的推论展开。
> 章末附上 **段合并（segment merge）** 补充内容，这是理解"为什么文档不可变 → 磁盘膨胀 → 需要合并"的收尾。

#### 4.1 路由文档到分片

- 索引一个文档时，**它被存储在单独一个主分片上**。ES 如何知道文档属于哪个分片？**不能是随机的**，因为将来要检索文档。

$$\text{shard} = \text{hash}(\text{routing}) \bmod \text{number\_of\_primary\_shards}$$

| 要素 | 说明 |
|---|---|
| `routing` | 一个**任意字符串**，**默认是 `_id`，也可以自定义** |
| 计算 | routing 字符串 → 哈希函数生成数字 → 除以主分片数量取余数 |
| 余数范围 | **永远是 `0` 到 `number_of_primary_shards - 1`** |
| 结论 | 这个数字就是**特定文档所在的分片** |

> [!warning] 核心考点：为什么主分片数不能改
> **如果分片的数量改变了，所有先前的路由值就会变成非法了，文档相当于丢失了。**
> 这句话是第 2 章"主分片数固定"的**根本原因**——不是实现偷懒，而是**路由公式的除数变了，历史数据就定位不到**。
> 同理也解释了为什么**默认的 `_id` 路由会让查询必须广播到所有分片**。

##### 4.1.1 自定义 Routing 的价值

| | 默认广播 | 自定义 Routing（在 USER ID 上） |
|---|---|---|
| 查询语句 | "请告诉我，USER1 的文档数量一共有多少" | "请告诉我，USER1 的文档数量一共有多少，**它就在第三个分片上，其它的分片就不要去扫描了**" |
| 行为 | ES 不能确定文档位置 → **必须广播到所有（例如 100 个）分片** | **查询更具目的性**，只扫一个分片 |

- 如果不明确指明使用路由机制，**路由机制也在发挥作用，只是默认路由值是文档的 id**。**个性化路由的需求主要是和业务相关的**。

> [!warning] 反直觉风险：数据倾斜
> 自定义路由**会造成潜在问题**：比如 `user123` 本身文档就有**数十万个**，而其他大多数用户只有几个 → **user123 所在的分片较大，出现数据偏移**；**多个这样的用户处于同一分片时现象更明显**。
> 原文结论："**具体的使用还是要结合实际的应用场景来选择。**"

##### 4.1.2 routing 参数的适用范围

- **所有的文档 API（`get`、`index`、`delete`、`bulk`、`update`、`mget`）都接收一个 `routing` 参数**，用来自定义文档到分片的映射。
- **自定义路由值可以确保所有相关文档（例如属于同一个人的文档）被保存在同一分片上**。

#### 4.2 主分片和复制分片如何交互

示例集群（原文称索引为 `bblogs`，含**两个主分片**，每个主分片有**两个复制分片**）：

> [!info] 建议复习原书图表：三节点 / 2 主分片 / 每主 2 副本的集群布局
> 一句话概括：`NODE 1 MASTER(R0, P1)` / `Node2(R0, R1)` / `Node 3(P0, R1)`，**相同分片永不放在同一节点**；核心结论是**任何节点都能处理任何请求**，因为它知道任意文档的位置并可转发——所以"请求节点"只是一个协调者。

| 要点 | 说明 |
|---|---|
| 任意节点可收请求 | **能够发送请求给集群中任意一个节点，每个节点都有能力处理任意请求** |
| 转发 | 每个节点**都知道任意文档所在的节点**，所以可以将请求转发到需要的节点 |
| 请求节点（coordinating node） | 下文所有请求都发给 Node 1，称之为**请求节点** |
| **最佳实践** | **循环（round-robin）通过所有节点发送请求，以平衡负载** |

#### 4.3 新建、索引和删除文档

- **新建、索引和删除请求都是写（write）操作，它们必须在主分片上成功完成，才能复制到相关的复制分片上。**

**必要顺序步骤**（对应原书流程图）：

1. 客户端给 **Node 1** 发送新建、索引或删除请求。
2. 节点使用文档的 `_id` 确定文档属于**分片 0**，**转发请求到 Node 3**（主分片 P0 在此节点上）。
3. **Node 3 在主分片上执行请求**；如果成功，它**转发请求到位于 Node 1 和 Node 2 的复制节点**。当**所有复制节点报告成功**，Node 3 报告成功到请求节点，请求节点再报告给客户端。
4. 客户端接收到成功响应时，**文档的修改已经被应用于主分片和所有的复制分片**。

##### 4.3.1 replication（复制模式）

| 值 | 行为 | 评价 |
|---|---|---|
| **`sync`（默认）** | 主分片**得到复制分片的成功响应后才返回** | **推荐**。允许 ES 强制反馈传输 |
| `async` | 不等复制分片 | **不建议使用**——可能因不等待其它分片就绪就发送过多请求而使 ES **过载** |

##### 4.3.2 consistency（写一致性）

默认主分片在尝试写入时需要**规定数量（quorum）或过半的分片**（可以是主节点或复制节点）可用。**这是防止数据被写入到错的网络分区**。

$$\text{quorum} = \text{int}\left(\frac{\text{primary} + \text{number\_of\_replicas}}{2}\right) + 1$$

| `consistency` 取值 | 含义 |
|---|---|
| `one` | 只有一个主分片 |
| `all` | 所有主分片和复制分片 |
| **`quorum`（默认）** | 过半分片 |

> [!warning] 易错点：`number_of_replicas` 是"配置值"不是"活动值"
> 注意 **`number_of_replicas` 是索引中的设置，用来定义复制分片的数量，而不是现在活动的复制节点的数量**。
> 例：定义了 3 个复制节点 → quorum = `int((primary + 3 replicas) / 2) + 1 = 3`；**但如果你只有 2 个节点，活动分片不够规定数量，就不能索引或删除任何文档**。
> → 这就是"集群明明活着但写不进去"的经典事故。

##### 4.3.3 timeout

- **当分片副本不足时，ES 会等待更多的分片出现，默认等待一分钟**。可用 `timeout` 参数让它终止得早一些。
- 单位：**`100` 表示 100 毫秒，`30s` 表示 30 秒**。

> [!note] 单节点集群为什么能写入？
> 新索引默认有 1 个复制分片 → 满足 quorum 需要 **2 个活动分片** → 这会**阻止我们在单一节点集群中进行操作**。
> **为了避开这个问题，规定数量只有在 `number_of_replicas` 大于一时才生效。**
> （原文表述如此。准确地说：ES 的实现是 quorum 依据"配置的副本数"计算，但单节点场景下 `number_of_replicas=1` 会被特殊处理，使 `wait_for_active_shards` 默认为 1。）

##### 4.3.4 创建索引时指定路由字段

```json
"_routing": {
	"required": "true",
	"path": "userId"
}
```

- 这意味着**用于索引的每个文档都需要定义 `userId` 字段**。
- `required: true` → **缺路由值会直接报错**，避免"忘了传 routing 导致文档散落到错误分片"。

#### 4.4 检索文档

- **文档能够从主分片或任意一个复制分片被检索。**

**必要顺序步骤**：

1. 客户端给 **Node 1** 发送 get 请求。
2. 节点使用 `_id` 确定文档属于**分片 0**；分片 0 对应的复制分片**在三个节点上都有**，此时它**转发请求到 Node 2**。
3. Node 2 返回文档给 Node 1，然后返回给客户端。

> [!warning] 原文疑似笔误/抽取瑕疵
> 原文此处的第 ③ 步写作 "Node 2 返回 **endangered** 给 Node 1"。"endangered" 与上下文无关，**疑为原文或语料抽取错误**，实际语义就是"返回文档"。此处如实标注，不做推测性补全。

| 要点 | 说明 |
|---|---|
| **读负载均衡** | 对于读请求，为了平衡负载，**请求节点会为每个请求选择不同的分片——它会循环所有分片副本** |
| **副本滞后** | 可能一个已被索引的文档**已存在于主分片却还没来得及同步到复制分片**。此时**复制分片会报告文档未找到，主分片会成功返回文档** |
| 一致性保证 | **一旦索引请求成功返回给用户，文档则在主分片和复制分片都是可用的** |

##### 4.4.1 使用路由时仍要加过滤器

> [!warning] 反直觉结论：路由 ≠ 过滤
> 使用路由时，**仍然应该为路由值相同的值添加一个过滤器**。原因：**路由值的数量或许比索引分片的数量多**，因此**一些不同的属性值可以指向相同的分片**；如果忽略过滤，得到的**并非路由的单个值，而是该分片中驻留的所有值**。
> 通常情况下**分片很少有唯一的路由值，单个分片中会有来自多个用户的数据**。

```bash
curl -XGET 'http://localhost:9200/posts/_search?routing&q=userId:12'
```

> [!note] 记忆点
> **路由只保证"同一 routing 值的文档一定在同一分片"，不保证"该分片只有这一个 routing 值"。** 所以"routing 缩小扫描范围"必须**配合 filter 才能保证结果正确**。

#### 4.5 局部更新文档

update API **结合了之前提到的读和写的模式**。

**执行局部更新必要的顺序步骤**：

1. 客户端给 **Node 1** 发送更新请求。
2. Node 1 **转发请求到主分片所在节点 Node 3**。
3. **Node 3 从主分片检索出文档，修改 `_source` 字段的 JSON，然后在主分片上重建索引**。如果有其他进程修改了文档，它以 **`retry_on_conflict` 设置的次数重复步骤 3**，都未成功则放弃。
4. 如果 Node 3 成功更新文档，它**同时转发文档的新版本到 Node 1 和 Node 2 上的复制节点以重建索引**。当所有复制节点报告成功，Node 3 返回成功给请求节点，然后返回给客户端。

- **update API 还接受 `routing`、`replication`、`consistency` 和 `timout` 参数**（原文拼写为 `timout`，应为 `timeout`）。

##### 4.5.1 基于文档的复制

> [!note] 核心考点（极易考）
> **当主分片转发更改给复制分片时，并不是转发更新请求，而是转发整个文档的新版本。**
> 原因：**这些修改转发到复制节点是异步的，它们并不能保证到达的顺序与发送相同**。如果 ES 转发的**仅仅是修改请求**，修改的顺序可能是错误的，**那得到的就是个损坏的文档**。
> → 这是分布式系统"**幂等性 vs 顺序性**"的经典取舍：**传全量状态（幂等、乱序安全）而不是传增量操作（非幂等、依赖顺序）**。

#### 4.6 多文档模式

##### 4.6.1 mget

1. 客户端向 **Node 1** 发送 mget 请求。
2. **Node 1 为每个分片构建一个多条数据检索请求**，然后转发到这些请求所需的**主分片或复制分片**上。当所有回复被接收，Node 1 构建响应并返回给客户端。

- **`routing` 参数可以被 `docs` 中的每个文档设置**。

##### 4.6.2 bulk

1. 客户端向 **Node 1** 发送 bulk 请求。
2. **Node 1 为每个分片构建批量请求**，然后转发到这些请求所需的**主分片**上。
3. **主分片一个接一个地按序执行操作**。当一个操作执行完，**主分片转发新文档（或者删除部分）给对应的复制节点**，然后执行下一个操作。复制节点报告所有操作完成后，节点报告给请求节点，请求节点整理响应并返回给客户端。

- **bulk API 还可以在最上层使用 `replication` 和 `consistency` 参数，`routing` 参数则在每个请求的元数据中使用。**

> [!tip] 对比记忆
> | | 目标分片 | 参数位置 |
> |---|---|---|
> | mget | 主分片**或**复制分片 | `routing` 在每个 `doc` 里 |
> | bulk | **只走主分片** | `replication`/`consistency` 在顶层，`routing` 在元数据行 |

#### 4.7 为什么是奇怪的格式？

**问题**：为什么 bulk API 需要带换行符的奇怪格式，而不是像 mget API 一样使用 JSON 数组？

- 批量中**每个引用的文档属于不同的主分片**，每个分片可能分布于集群中的某个节点 → **批量中的每个 action 需要被转发到对应的分片和节点上**。
- 如果每个请求被包装进 JSON 数组，则必须：

1. **解析 JSON 为数组**（包括文档数据，可能非常大）
2. **检查每个请求**决定应该到哪个分片上
3. **为每个分片创建一个请求的数组**
4. **序列化这些数组**为内部传输格式
5. **发送请求到每个分片**

→ **但需要大量的 RAM 来承载本质上相同的数据**（原文强调这是致命问题）。

**ES 的做法**：**从网络缓冲区中一行一行地直接读取数据**。它**使用换行符识别和解析 action/metadata 行**，以决定哪些分片来处理这个请求，**这些行请求直接转发到对应的分片上**。

> [!note] 核心结论
> **没有冗余复制，没有多余的数据结构，整个请求过程使用最小的内存进行。**
> 这就是 3.12.1 里"每行必须以 `\n` 结尾、JSON 不能被美化打印"这条怪规矩的**真正理由**——为了**流式转发**。

#### 4.8 补充：段合并介绍

> [!info] 说明
> 本节为原语料中的**补充内容**，编号沿用原文的 **2.5 / 2.5.1 ~ 2.5.6**（与本章 4.x 编号体系不同，来自另一资料），此处**按原文编号如实保留**，不擅自改写。

##### 4.8.1 段合并的动因（原 2.5 段合并介绍）

- **由于段的不可变性**：一旦数据被写入某结构，就无法再改变（**ES 中的更新也是先删除后添加**）。
- 随时间推移**越来越多的段被创建 → 搜索性能降低**，而且**搜索可能比先前大，因为它仍含有被删除的文件**（在 Lucene 中，**被删除仅是做标记**）。
- 此时就要**段合并**。

##### 4.8.2 段合并的处理过程（原 2.5.1）

- 底层的 Lucene **获取若干段，在这些段信息的基础上创建一个新的段**。
- 由此产生的段**拥有所有存储在原始段中的文档，除了被标记为删除的那些文档外**。
- **合并操作之后，源段将从磁盘上删除**。
- **段合并在 CPU 和 I/O 的使用方面代价相当高，关键是要适当控制这个过程被调用的时机和频率。**

##### 4.8.3 段合并的必要性（原 2.5.2）

1. **构成索引的段越多，搜索速度越慢，需要使用的 Lucene 内存也越多。**
2. **索引使用的磁盘空间和资源（例如文件描述符）**——如果从搜索中删除许多文档，**直到合并发生，这些文档只是被标记为已删除，而没有物理删除**。

##### 4.8.4 合并策略（原 2.5.3）

合并策略描述**执行合并过程的时机**。ES 有三种：

| 策略 | 说明 |
|---|---|
| **`tiered`（默认）** | 合并**尺寸大致相似的段**，并考虑到**每个层（tier）允许的最大段数量** |
| `log_byte_size` | 随时间推移，产生**由索引大小的对数构成的索引**，其中存在一些较大的段和一些合并因子较小的段 |
| `log_doc` | 类似上述，但**根据索引的文档数**而非段的实际字节数操作 |

```yaml
index.merge.policy.type: tiered
```

> [!warning] 原文笔误标注
> 原文 tiered 策略描述中写作"每个层 tier 允许的最大**断**数量"，应为"**段**数量"。

##### 4.8.5 合并调度器（原 2.5.4）

| 调度器 | 行为 |
|---|---|
| **并发合并调度器（默认）** | 在**独立的线程**中执行，**定义好的线程数量可以并行合并** |
| 串行合并调度器 | 在**调用线程（即执行索引的线程）**中执行，**合并进程会一直阻塞直到合并完成** |

```yaml
index.merge.scheduler.type: concurrent   # 并行；串行用 serial
```

##### 4.8.6 合并因子（原 2.5.5）

合并因子指定**索引过程中段合并的频率**：

| 合并因子 | 搜索速度 | 内存 | 索引速度 | 原因 |
|---|---|---|---|---|
| **较小** | **更快** | **更少** | **减慢** | 合并更频繁 |
| **较大** | **变慢** | **更多** | **加快** | **发生的合并较小** |

```yaml
merge.policy.merge_factor: 10   # 10 也是默认值
```

> [!tip] 调优建议（原文）
> **批量索引时设置更高的合并因子，普通的索引维护则设置较低的属性值。**
> 注意：合并因子只对 **`log_byte_size` 和 `log_doc`** 策略生效（tiered 用自己的一套参数）。

##### 4.8.7 调节 / 节流（原 2.5.6）

- 合并可能需要很多服务器资源。合并过程通常与其他操作并行执行，理论上影响不大；但**实践中磁盘 I/O 操作的数量可能非常大，以致严重影响整体性能**。此时**调节（throttle）**可用于改善此情况——**既可用于限制合并的速度，也可用于使用数据存储的所有操作**。

```yaml
# 调节类型
indices.store.throttle.type: none    # 不打开调节
indices.store.throttle.type: merge   # 仅在合并中生效
indices.store.throttle.type: all     # 在所有数据存储中生效

# 每秒可处理的字节数量
indeces.store.throttle.max_bytes_per_sec: 10mb
```

> [!warning] 原文笔误标注
> 原文此处属性名写作 **`indeces.store.throttle.max_bytes_per_sec`**（`indeces` 少了一个 `i`），正确应为 **`indices.store.throttle.max_bytes_per_sec`**。上方 `indices.store.throttle.type` 拼写正确，两句不一致，系原文笔误。

> [!question] 第 4 章自测
> 1. 路由公式写出来，并说明为什么主分片数量不能变。
> 2. 自定义 routing 的两个好处与一个风险分别是什么？
> 3. 写入请求必须经过哪几跳？`replication=sync/async` 各自后果？
> 4. quorum 公式是什么？`number_of_replicas` 是配置值还是活动值？举例说明"集群活着但写不进去"。
> 5. 主分片向副本转发的是**更新请求**还是**新版本文档**？为什么？
> 6. 为什么用 routing 检索时还必须加 filter？
> 7. bulk 为什么用换行分隔而非 JSON 数组？
> 8. 段合并的三种策略、两种调度器、合并因子默认值与调优方向？

### 第 5 章 搜索——基本的工具

> [!abstract] 本章主线
> 从"最简单的搜索"讲起，把 search API 的**响应骨架、多索引/多类型寻址、分页代价、query string 与 `_all` 字段**一次性说清。
> 本章是第 7 章（结构化查询 DSL）的**前置**：先认识响应长什么样，再学怎么构造查询。

#### 5.1 搜索能做什么

- **ES 不只会存储（store）文档，也会索引（indexes）文档内容来使之可以被搜索。每个文档里的字段都会被索引并被查询。** 在简单查询时，ES **可以使用所有的索引**。

| 能力 | 说明 |
|---|---|
| ① 结构化查询 | 在 `gender`、`age` 这样的字段上使用结构化查询，在 `join_date` 这样的字段上排序，**就像 SQL 的结构化查询一样** |
| ② 全文检索 | 使用**所有字段**匹配关键字，然后**按照关联性（relevance）排序**返回结果 |
| ③ 结合 | 以上两条组合使用 |

#### 5.2 空搜索

**空搜索（empty search）**：最基本的搜索 API 表单，**没有指定任何查询条件，只返回集群索引中的所有文档**。

```bash
GET /_search
```

```json
{
   "hits" : {
      "total" :       14,
      "hits" : [
        {
          "_index":   "us",
          "_type":    "tweet",
          "_id":      "7",
          "_score":   1,
          "_source": {
             "date":    "2014-09-17",
             "name":    "John Smith",
             "tweet":   "The Query DSL is really powerful and flexible",
             "user_id": 2
          }
       },
        ... 9 RESULTS REMOVED ...
      ],
      "max_score" :   1
   },
   "took" :           4,
   "_shards" : {
      "failed" :      0,
      "successful" :  10,
      "total" :       10
   },
   "timed_out" :      false
}
```

##### 5.2.1 hits

| 要点 | 说明 |
|---|---|
| `hits.total` | 匹配到的**文档总数** |
| `hits.hits[]` | 匹配到的**前 10 条**数据 |
| 每条结果的内容 | 包含 `_index`、`_type`、`_id`，**被加入到 `_source` 字段中** → **在搜索结果中可以直接使用全部文档** |
| **`_score`** | **相关性得分（relevance score）**，衡量文档与查询的匹配程度。**默认按 `_score` 降序排列**，关联性最大的排在首位 |
| 空搜索的 `_score` | **没有指定任何查询 → 所有文档相关性一样 → 所有结果的 `_score` 都取一个中间值 `1`** |
| `max_score` | 所有匹配文档中 **`_score` 的最大值** |

##### 5.2.2 took

**整个搜索请求花费的毫秒数**（示例为 `4`）。

##### 5.2.3 _shards

`_shards` 节点告诉我们：

| 字段 | 含义 |
|---|---|
| `total` | **参与查询的分片数** |
| `successful` | 成功的分片数 |
| `failed` | 失败的分片数 |

> [!warning] 易错点：分片失败不报错，结果却是残缺的
> 通常我们不希望分片失败，但**这有可能发生**：如果遭受重大故障导致**主分片和复制分片都故障**，那这个分片的数据将无法响应。
> 这种情况下，**ES 将报告分片 `failed`，但仍将继续返回剩余分片上的结果**。
> → 所以**必须检查 `_shards.failed`**，否则你会发现"搜索成功了但数量对不上"。

##### 5.2.4 timeout

```bash
GET /_search?timeout=10ms
```

| 要点 | 说明 |
|---|---|
| 单位写法 | `10` 或 `10ms`（10 毫秒），`1s`（1 秒） |
| 行为 | ES 将**返回在请求超时前收集到的结果** |
| **关键** | **`timeout` 不会停止执行查询**！它**仅仅告诉你目前顺利返回结果的节点然后关闭连接**。**在后台，其他分片可能依旧执行查询，尽管结果已经被发送** |
| 使用理由 | 用超时是因为**对业务需求来说（响应速度比完整结果更重要）**，**而不是因为你想中断执行长时间运行的查询** |

> [!note] 核心考点
> `timeout` 是**客户端侧的"我先走"**，不是**服务端侧的"别算了"**。慢查询不会因为设了 timeout 而减少对集群的压力。

#### 5.3 多索引和多类别

- 空搜索的结果中会包含**不同类型的文档（`user` 和 `tweet`）、来自不同的索引（`us` 和 `gb`）**。
- 通过**限制搜索的不同索引或类型**，可以在集群中跨所有文档搜索。ES **转发搜索请求到集群中平行的主分片或每个分片的复制分片上，收集结果后选择顶部十个返回给我们**。

**URL 寻址表（必背）**：

| URL | 搜索范围 |
|---|---|
| `/_search` | 在**所有索引的所有类型**中搜索 |
| `/gb/_search` | 在索引 `gb` 的**所有类型**中搜索 |
| `/gb,us/_search` | 在索引 `gb` 和 `us` 的所有类型中搜索 |
| `/g*,u*/_search` | 在**以 `g` 或 `u` 开头的索引**的所有类型中搜索 |
| `/gb/user/_search` | 在索引 `gb` 的类型 `user` 中搜索 |
| `/gb,us/user,tweet/_search` | 在索引 `gb` 和 `us` 的类型 `user` 和 `tweet` 中搜索 |
| `/_all/user,tweet/_search` | 在**所有索引**的 `user` 和 `tweet` 中搜索 |

> [!note] 核心考点
> **搜索一个索引（有 5 个主分片）和搜索 5 个索引（各有一个分片）事实上是一样的。**
> 因为**搜索的成本只取决于分片总数，与这些分片属于几个索引无关**——分片才是并行与资源的单位。

#### 5.4 分页

和 SQL 的 `LIMIT` 一样，ES 接受 `from` 和 `size` 参数：

| 参数 | 含义 | 默认 |
|---|---|---|
| `size` | 结果数 | **10** |
| `from` | 跳过开始的结果数 | **0** |

每页 5 条，取第 1~3 页：

```bash
GET /_search?size=5
GET /_search?size=5&from=5
GET /_search?size=5&from=10
```

> [!warning] 易错点：结果在返回前会被排序
> 一个搜索请求**常常涉及多个分片**。每个分片**生成自己排好序的结果**，它们接着**需要集中起来排序以确保整体排序正确**。

##### 5.4.1 在集群系统中深度分页（deep paging）

假设在一个**有 5 个主分片**的索引中搜索：

| 场景 | 每个分片产出 | 请求节点要处理 |
|---|---|---|
| **第 1 页**（结果 1~10） | 各自**最顶端 10 个**结果 | 排序 **50** 个结果，选出顶端 10 个 |
| **第 1000 页**（结果 10001~10010） | 各自**顶端 10010 个**结果 | 排序 **50050** 个结果，**丢弃 50040 个** |

> [!note] 核心考点
> **在分布式系统中，排序结果的花费随着分页的深入而成倍增长。**
> **这也是为什么网络搜索引擎中任何语句不能返回多于 1000 个结果的原因。**
> → 深度分页的正确解法是 **scroll / search_after**（见 9.6），而不是硬扛 `from`。

#### 5.5 简易搜索

search API 有两种表单：

| 表单 | 说明 |
|---|---|
| **"简易版"查询字符串（query string）** | 将所有参数通过**查询字符串**定义 |
| **请求体（request body）** | 使用 **JSON 完整表示请求体**，这种富搜索语言叫做**结构化查询语句（DSL）** |

##### 5.5.1 查询字符串示例

```bash
# 查询所有类型为 tweet 并在 tweet 字段中包含 elasticsearch 字符的文档
GET /_all/tweet/_search?q=tweet:elasticsearch

# 查找 name 字段中包含 "john" 且 tweet 字段包含 "mary" 的结果
+name:john +tweet:mary

# URL 编码后（percent encoding）变得很神秘
GET /_search?q=%2Bname%3Ajohn+%2Btweet%3Amary
```

| 前缀 | 含义 |
|---|---|
| **`+`** | 语句匹配条件**必须被满足** |
| **`-`** | 条件**必须不被满足** |
| 无前缀 | 条件是**可选的**——**匹配越多，相关的文档就越多** |

##### 5.5.2 `_all` 字段

```bash
GET /_search?q=mary
```

这个语句返回的结果在**三个不同的字段**中包含 "mary"——ES 是如何找到的？

> [!note] 核心考点：`_all` 字段
> **当你索引一个文档，ES 把所有字符串字段值连接起来放在一个大字符串中，它被索引为一个特殊的字段 `_all`。**

```json
{
    "tweet":    "However did I manage before Elasticsearch?",
    "date":     "2014-09-14",
    "name":     "Mary Jones",
    "user_id":  1
}
```

这好比增加了一个叫做 `_all` 的额外字段值：

```
"However did I manage before Elasticsearch? 2014-09-14 Mary Jones 1"
```

- **查询字符串在其他字段被定义以前使用 `_all` 字段搜索**（即 `q=mary` 不带字段名时走 `_all`）。

##### 5.5.3 更复杂的语句

需求：`name` 字段包含 "mary" 或 "john"；`date` 晚于 `2014-09-10`；`_all` 字段包含 "aggregations" 或 "geo"。

```
+name:(mary john) +date:>2014-09-10 +(aggregations geo)
```

编码后：

```
?q=%2Bname%3A(mary+john)+%2Bdate%3A%3E2014-09-10+%2B(aggregations+geo)
```

> [!warning] 生产红线：不要直接暴露 query string 搜索给用户
> 原文三条理由，全部记住：
> 1. **查询字符串中一个细小的语法错误**（像 `-`、`:`、`/` 或 `"` 错位）**就会导致返回错误而不是结果**；
> 2. **允许任意用户在索引中任何一个字段上运行潜在的慢查询语句**；
> 3. **可能暴露私有信息甚至使你的集群瘫痪**。
>
> **不建议直接暴露查询字符串搜索给用户，除非这些用户对于你的数据和集群可信。**

> [!question] 第 5 章自测
> 1. 空搜索响应里 `hits/total/max_score/took/_shards/timed_out` 各自含义？空搜索时 `_score` 为什么是 1？
> 2. `_shards.failed > 0` 时 ES 会报错吗？你应该怎么处理？
> 3. `timeout=10ms` 会不会终止后台分片的计算？它的正确用途是什么？
> 4. 写出 7 种多索引/多类型搜索 URL 及各自范围。
> 5. 5 分片索引取第 1000 页时，请求节点要排序多少条、丢弃多少条？
> 6. `_all` 字段是怎么生成的？`q=mary` 为什么能命中三个不同字段？
> 7. 为什么生产环境不能直接暴露 query string 搜索？

### 第 6 章 映射和分析

> [!abstract] 本章主线
> 两个机制撑起 ES 的检索能力：**映射（mapping）= 字段类型确认**；**分析器（analysis）= 全文文本分词以建立 倒排索引**。
> 本章最重要的认知是：**"为什么 `q=2014-09-15` 返回 12 条，而 `q=date:2014` 返回 0 条"——答案就是 `_all` 与 `date` 的索引方式不同（分析的 vs 确切的）。**

#### 6.1 映射及分析

| 机制 | 作用 |
|---|---|
| **映射（mapping）** | 用于进行**字段类型确认**，将每个字段匹配为一种确定的数据类型（`string`、`number`、`booleans`、`date` 等） |
| **分析（analysis）** | 用于进行**全文文本（Full Text）的分词**，以建立供搜索用的**反向索引** |

- 类似 SQL 数据库，存入数据前需要创建描述数据的结构。**尽管 ES 是一个无模式的搜索引擎，可以即时算出数据结构，但我们认为由自己控制并定义结构是更好的方法。**

##### 6.1.1 什么时候需要手动创建索引？

许多情况下需要手动创建（如额外设置、设置索引结构或分片数目）。可在 `elasticsearch.yml` 中关闭自动创建索引：

```yaml
action.auto_create_index: false
```

- `action.auto_create_index` **不仅可以设置 `true`、`false`，也可以使用索引的名字模式**来指定"具有给定名字的索引不存在时是否自动创建"。
- 模式按顺序匹配，示例：**允许自动创建以 `a` 开头的索引，但以 `an` 开头的索引则不允许，其他索引必须手动创建**：

```yaml
action.auto_create_index: -an*, +a*, -*
```

> [!note] 记忆点
> 模式串**从上到下依次匹配，第一个匹配到的规则生效**。`-` 表示禁止，`+` 表示允许。

##### 6.1.2 引子：为什么全日期查询返回所有 tweets？

索引中有 **12 个 tweets**，**只有一个**包含日期 `2014-09-15`，但：

```bash
GET /_search?q=2014              # 12 个结果
GET /_search?q=2014-09-15        # 还是 12 个结果 !
GET /_search?q=date:2014-09-15   # 1  一个结果
GET /_search?q=date:2014         # 0  个结果 !
```

> [!question] 为什么全日期查询返回所有 tweets，而针对 date 字段的年度查询什么都不返回？
> 因为**数据在 `_all` 字段的索引方式和在 `date` 字段的索引方式不同**而导致：
> - 在 `_all`（string，被分析）中查 `2014-09-15` → **先分析查询字符串，产生匹配任一词 `2014`、`09` 或 `15` 的查询语句** → 12 个推文**都包含词 `2014`**，所以全中。
> - 在 `date`（date 类型，确切值）中查 `2014-09-15` → **查询一个确切的日期**，只找到 1 条；查 `2014` → **不是合法完整日期**，0 条。

##### 6.1.3 查看动态生成的映射

```bash
GET /gb/_mapping/tweet
```

```json
{
   "gb": {
      "mappings": {
         "tweet": {
            "properties": {
               "date":    { "type": "date", "format": "dateOptionalTime" },
               "name":    { "type": "string" },
               "tweet":   { "type": "string" },
               "user_id": { "type": "long" }
            }
         }
      }
   }
}
```

- ES **为对字段类型进行猜测，动态生成了字段和类型的映射关系**。
- `_all` 因为是默认字段所以没有在此显示，不过我们知道**它是 string 类型**。
- **date 类型的字段和 string 类型的字段的索引方式是不同的，因此导致查询结果的不同**。

##### 6.1.4 numeric_detection（数字检测）

如果 JSON 里都是字符串格式，但想从中区别数字类型和字符串类型（如 `"10"` 和 `"aaa"`），可开启更积极的文本检测：

```json
"mappings": {
	"article": {
		"numeric_detection": true
	}
}
```

##### 6.1.5 dynamic_date_formats（日期格式列表）

对于日期类型，**ES 设法猜测被提供的时间戳或与日期格式匹配的字符串**。用 `dynamic_date_formats` 定义可识别的日期格式列表（**允许指定一个格式的数组**）：

```json
"mappings": {
	"article": {
		"dynamic_date_formats": {"yyyy-MM-dd hh:mm"}
	}
}
```

> [!warning] 原文笔误标注
> 原文说 `dynamic_date_formats` "允许指定一个格式的**数组**"，但示例给的是**对象字面量** `{"yyyy-MM-dd hh:mm"}`——这在 JSON 里甚至不合法（缺 key）。正确写法应为数组：`"dynamic_date_formats": ["yyyy-MM-dd hh:mm"]`。此处如实标注原文不一致。

##### 6.1.6 创建映射（多个映射）

```json
{
	"mappings": {
		"post": {
			"properties": { ... }
		}
	}
}
```

假设上述映射存储在 `posts.json` 文件中：

```bash
curl -XPOST 'http://localhost:9200/posts -d @posts.json'
```

> [!warning] 原文笔误标注
> 上例 curl 的 URL **引号位置错误**（`'http://localhost:9200/posts -d @posts.json'`），` -d @posts.json` 被包进了引号里。正确写法应为：
> `curl -XPOST 'http://localhost:9200/posts' -d @posts.json`

可以为一个索引在 `mappings` 中定义**多个映射**：

```json
{
	"mappings": {
		"post":  { "properties": { ... } },
		"post1": { "properties": { ... } },
		...
	}
}
```

- **每种类型（post、post1）由一组属性定义，即定义在 `properties` 对象中的字段。**

#### 6.2 确切值（Exact values）vs. 全文文本（Full text）

| | **确切值** | **全文文本** |
|---|---|---|
| 定义 | 确定的，正如名字一样。如 date、用户 ID，也可包含更多字符串如 username 或 email 地址 | **文本化的数据**，如一篇推文或邮件正文 |
| 例子 | **`"Foo"` 和 `"foo"` 并不相同**；**`2014` 和 `2014-09-15` 也不相同** | 全文文本常被称为**非结构化数据**——**其实是一种用词不当的称谓，实际上自然语言是高度结构化的** |
| 查询语义 | **结果是二进制的——要么匹配，要么不匹配** | 不问"是否匹配"，而问"**匹配程度如何**／相关性有多高" |
| SQL 表达 | `WHERE name = "John Smith" AND user_id = 2 AND date > "2014-09-15"` | 无法用 SQL 表达 |

> [!note] 核心考点：全文搜索的三层期望
> 我们很少确切匹配整个全文文本，而是：
> 1. 一个针对 **"UK"** 的查询 → 返回涉及 **"United Kingdom"** 的文档（**缩写/同义**）
> 2. 一个针对 **"jump"** 的查询 → 同时匹配 **"jumped"、"jumps"、"jumping"** 甚至 **"leap"**（**词形 + 同义**）
> 3. **"fox news hunting"** → 返回有关 hunting on Fox News 的故事；**"fox hunting news"** → 返回关于 fox hunting 的新闻（**词序无关、语义分组**）
>
> **为了方便在全文文本字段中进行这些查询，ES 首先对文本分析（analyzes），然后使用结果建立一个 **倒排索引**。**

#### 6.3 倒排索引

- **ES 使用一种叫做 **倒排索引**（inverted index）的结构来做快速的全文搜索。倒排索引由在文档中出现的唯一的单词列表，以及对于每个单词在文档中的位置组成。**

两个文档，`content` 字段分别为：

```
Doc_1: The quick brown fox jumped over the lazy dog
Doc_2: Quick brown foxes leap over lazy dogs in summer
```

切分、去重、排序后的词表：

| Term | Doc_1 | Doc_2 |
|---|---|---|
| Quick | | X |
| The | X | |
| brown | X | X |
| dog | X | |
| dogs | | X |
| fox | X | |
| foxes | | X |
| in | | X |
| jumped | X | |
| lazy | X | X |
| leap | | X |
| over | X | X |
| quick | X | |
| summer | | X |
| the | X | |

搜索 "quick brown"：

| Term | Doc_1 | Doc_2 |
|---|---|---|
| brown | X | X |
| quick | X | |
| **Total** | **2** | **1** |

> [!note] 核心考点：最简单的相似度算法
> 两个文档都匹配，但第一个匹配项更多。如果加入**简单的相似度算法（similarity algorithm）——计算匹配单词的数目**，就可以说**第一个文档比第二个匹配度更高**，对查询具有更多**相关性**。

##### 6.3.1 原始倒排索引的三个问题

| 问题 | 例子 |
|---|---|
| 大小写 | **`"Quick"` 和 `"quick"` 被认为是不同的单词**，但用户可能认为它们相同 |
| 词形（同根词） | **`"fox"` 和 `"foxes"`** 很相似，就像 **`"dog"` 和 `"dogs"`**——都是同根词 |
| 同义词 | **`"jumped"` 和 `"leap"` 不是同根词，但意思相似**——它们是同义词 |

- 后果：上面的索引中**搜索 `+Quick +fox` 不会匹配任何文档**（第一个文档包含 `quick fox`，第二个包含 `Quick foxes`）。

##### 6.3.2 标准化解决问题

| 标准化规则 | 效果 |
|---|---|
| 转小写 | `"Quick"` → `"quick"` |
| 取词根（stemming） | `"foxes"` → `"fox"`；`"dogs"` → `"dog"` |
| 同义词归一 | `"jumped"` 和 `"leap"` 同义 → **只索引为单个词 `jump"`** |

> [!warning] 关键：查询串也必须用**相同**的标准化规则处理
> 标准化后 `"Quick"` 的确切值已不在索引里 → 直接搜 `+Quick +fox` **依旧失败**。
> **但如果使用相同的标准化规则处理查询字符串**，查询变成 `+quick +fox`，**就可以匹配到两个文档**。
> → 这就是"**索引期分析器 = 查询期分析器**"这条铁律的由来，见 6.4.3。

#### 6.4 分析和分析器

**分析（analysis）**是这样一种过程：

1. **首先，表征化（tokenize）一个文本块为适用于倒排索引单独的词（term）**
2. **然后标准化这些词为标准形式，提高它们的"可搜索性"或"查全率"**

这个工作由 **分析器（analyzer）** 完成。**一个分析器只是一个包装，用于将三个功能放到一个包里**：

##### 6.4.1 分析器三件套

| 顺序 | 组件 | 工作 |
|---|---|---|
| ① | **字符过滤器（character filter）** | 在**表征化（断词）前**处理字符串。能够**去除 HTML 标记**，或者**转换 `&` 为 `and`** |
| ② | **分词器（tokenizer）** | 被表征化（断词）为独立的词。**一个简单的分词器可以根据空格或逗号将单词分开** |
| ③ | **表征过滤（token filters）** | 每个词都通过所有表征过滤，它可以**修改词**（如 `"Quick"` 转小写）、**去掉词**（如停用词 `a`、`and`、`the`），或者**增加词**（如同义词 `jump` 和 `leap`） |

- ES **提供很多开箱即用的字符过滤器、分词器和表征过滤器**。

##### 6.4.2 内建的分析器

示例字符串：**`"Set the shape to semi-transparent by calling set_trans(5)"`**

| 分析器 | 规则 | 结果 |
|---|---|---|
| **标准分析器 standard（默认）** | 根据 **Unicode Consortium 定义的单词边界**切分文本 → 去掉大部分标点符号 → **所有词转为小写**。**对任何语言都是最佳选择** | `set, the, shape, to, semi, transparent, by, calling, set_trans, 5` |
| **简单分析器 simple** | **将非单个字母的文本切分**，然后每个词转为小写 | `set, the, shape, to, semi, transparent, by, calling, set, trans` |
| **空格分析器 whitespace** | **依据空格切分文本**。**不转换小写** | `Set, the, shape, to, semi-transparent, by, calling, set_trans(5)` |
| **语言分析器（如 english）** | 考虑特定语言特性。**english 分析器自带一套英语停用词库**（`and`、`the` 等与语义无关的通用词），并做**词干提取** | `set, shape, semi, transpar, call, set_tran, 5` |

> [!note] 对比要点（必背）
> - **standard vs whitespace**：standard 去标点 + 转小写；whitespace **只按空格切，保留大小写和标点** → `semi-transparent` 是一个 token、`set_trans(5)` 是一个 token。
> - **simple vs standard**：simple **把所有非字母当分隔符**（所以 `set_trans` 被切成 `set` 和 `trans`）；standard **保留下划线/数字**（`set_trans`、`5` 完整保留）。
> - **english**：`shape` 保持、`transparent` → **`transpar`**（词干）、`calling` → **`call`**、停用词 `the/to/by` 被删。

##### 6.4.3 当分析器被使用

| 场景 | 分析器行为 |
|---|---|
| **索引（index）一个文档** | **全文字段会被分析为单独的词来创建倒排索引** |
| **在全文字段搜索（search）** | **要让查询字符串经过同样的分析流程处理**，以确保这些词在索引中存在。查询全文（full text）字段时，**查询将使用相同的分析器** |
| **查询确切值（exact value）字段** | **查询将不分析查询字符串**，但你可以自己指定 |

> [!warning] 核心考点（本章第一考点）
> **索引期和查询期必须用同一套分析流程**，否则"你存的词"和"你查的词"对不上，搜不到。
> 这也是 6.1.2 那个 12 vs 1 vs 0 案例的完整解释：
> ```bash
> GET /_search?q=2014-09-15        # 12 results !  →  _all 被分析成 2014 / 09 / 15 三个词
> GET /_search?q=date:2014-09-15   # 1  result     →  date 是确切值，整体匹配
> ```

##### 6.4.4 测试分析器（analyze API）

```bash
GET /_analyze?analyzer=standard
Text to analyze
```

```json
{
   "tokens": [
      { "token": "text",    "start_offset": 0,  "end_offset": 4,  "type": "<ALPHANUM>", "position": 1 },
      { "token": "to",      "start_offset": 5,  "end_offset": 7,  "type": "<ALPHANUM>", "position": 2 },
      { "token": "analyze", "start_offset": 8,  "end_offset": 15, "type": "<ALPHANUM>", "position": 3 }
   ]
}
```

| 字段 | 含义 |
|---|---|
| **`token`** | **实际被存储在索引中的词** |
| **`position`** | 指明词在原文本中是**第几个**出现的（从 1 开始） |
| **`start_offset` / `end_offset`** | 词在**原文本中占据的位置** |

> [!tip] position 的用途
> `position` 是**短语查询（`match_phrase`）和 `slop`** 的基础——"相邻"就是 position 差为 1。见第 14 章。

##### 6.4.5 指定分析器

- 当 ES **在文档中探测到一个新的字符串字段**，它将**自动设置为全文 string 字段并用 standard 分析器分析**。
- 你可能想：① 使用更适合该数据的**语言分析器**；② 或只想把字符串字段当作普通字段——**不做任何分析，只存储确切值**（如字符串类型的用户 ID、内部状态字段、标签）。
- → **必须通过映射（mapping）人工设置这些字段。**

#### 6.5 映射

- **索引中每个文档都有一个类型（type）。每个类型拥有自己的映射（mapping）或者模式定义（schema definition）。**
- **一个映射定义了字段类型、每个字段的数据类型，以及字段被 ES 处理的方式。映射还用于设置关联到类型上的元数据。**

##### 6.5.1 核心简单字段类型

| 类型 | 表示的数据类型 |
|---|---|
| String | `string` |
| Whole number | `byte`, `short`, `integer`, `long` |
| Floating point | `float`, `double` |
| Boolean | `boolean` |
| Date | `date` |
| binary | 二进制 |

**动态映射规则**（索引包含新字段时，ES 从 JSON 的基本数据类型猜测）：

| JSON type | Field type |
|---|---|
| Boolean: `true` or `false` | `"boolean"` |
| Whole number: `123` | `"long"` |
| Floating point: `123.45` | `"double"` |
| String, valid date: `"2014-09-15"` | `"date"` |
| String: `"foo bar"` | `"string"` |

> [!warning] 易错点：带引号的数字
> **如果你索引一个带引号的数字——`"123"`，它将被映射为 `"string"` 类型，而不是 `"long"` 类型。**
> 但如果**字段已经被映射为 `long`**，ES 将**尝试转换字符串为 long，转换失败时会抛出异常**（这正是 `ignore_malformed` 要解决的问题）。

##### 6.5.2 字段属性

**① 公共属性**（可用来描述所有类型，除二进制外）：

| 属性 | 说明 |
|---|---|
| `index_name` | 定义将**存储在索引中的字段名称**。若未定义，字段将以**对象的名字**来命名 |
| `index` | 可设置为 **`analyzed`** 和 **`no`**；基于字符串的字段还可设为 **`not_analyzed`**。**默认为 `analyzed`**。**`no` 表示无法搜索该字段** |
| `store` | `yes` 或 `no`。指定**原始值是否写入索引**。**默认为 `no`** → 意味着结果中不能返回该字段；**但如果使用 `_source` 字段，即使没有存储也可以返回这个值** |
| `boost` | **默认为 1**。定义**在文档中该字段的重要性** |
| `null_value` | 如果该字段并非索引文档的一部分，此属性指定**应写入索引的值**。**默认行为是忽略该字段** |
| `copy_to` | 指定一个字段，**字段的所有值都将复制到该指定字段** |
| `include_in_all` | 指定该字段是否应该包括在 `_all` 字段中。**默认情况下，如果使用 `_all` 字段，所有字段都会包括在其中** |

**② 字符串特有属性**：

| 属性 | 说明 |
|---|---|
| `term_vector` | 值可为 **`no`（默认值）**、`yes`、`with_offsets`、`with_positions`、`with_posistions_offsets`。定义**是否计算该字段的 Lucene 词向量**——**如果要高亮，就需要这个词向量** |
| `omit_norms` | `true` / `false`。**对于经过分析的字符串字段默认 `false`；对于未经过分析但已编入索引的字符串字段默认 `true`**。为 `true` 时**禁用 Lucene 对该字段的加权基准计算**，这样就**无法使用索引期间的加权**，从而**为只用于过滤器中的字段节省内存** |
| `analyzer` | 定义**用于索引和搜索**的分析器名称。**默认为全局定义的分析器名称** |
| `index_analyzer` | 定义**用于建立索引**的分析器名称 |
| `search_analyzer` | 定义**用于处理发送到特定字段的那部分查询字符串**的分析器 |

> [!warning] 原文笔误标注
> `term_vector` 的枚举值原文写作 **`with_posistions_offsets`**（`posistions` 拼写错误），正确应为 **`with_positions_offsets`**。

**③ 数值类型**：`byte`（如 1）、`short`（如 12）、`integer`（如 134）、`long`（如 123456789）、`float`（如 12.23）、`double`（如 123.45）。

| 属性 | 说明 |
|---|---|
| `precision_step` | 指定**为某个字段中每个值生成的词条数**。**值越低，产生的词条数越高**；词条数越高，**范围查询更快，但索引会稍微大点**。**默认值为 4** |
| `ignore_malformed` | `true` / `false`。**默认为 `false`**；如要忽略格式错误，设为 `true` |

**④ 二进制值**：

- 二进制字段是存储在索引中的**二进制数据的 Base64 表示**，可用于存储以二进制形式正常写入的数据。
- **此类型的字段默认只被存储，不索引** → **只能提取，只支持 `index_name` 属性**。

**⑤ 日期**：

- 日期遵循**一个特定的、可改变的格式**，并**默认使用 UTC 保存**。
- 可用 `format` 设置日期格式，另外还可设置 `precision_step`、`ignore_malformed`。

**⑥ 多字段（multi-fields）**：

有时希望**两个字段中有相同的字段值**，例如**一个字段用于搜索，一个字段用于排序**；或**一个经语言分析器分析，一个只基于空白字符来分析**。

```json
"name": {
	"type": "string",
	"fields": {
		"facet": {"type", "string", "index":"not_analyzed"}
	}
}
```

- 这会创建两个字段：**`name` 和 `name.facet`**。**索引过程中指定一个字段就够了，ES 会处理另一个字段**——该字段的值复制到多字段定义的所有字段。

> [!warning] 原文笔误标注
> 上例 `{"type", "string", "index":"not_analyzed"}` 中 **`"type", "string"` 用的是逗号而非冒号**，JSON 不合法。正确应为 `{"type": "string", "index": "not_analyzed"}`。
> （现代 ES 的等价写法是 `fields: { "keyword": { "type": "keyword", "ignore_above": 256 } }`。）

**⑦ IP 地址类型**：

```json
"address": {"type": "ip", "store": "yes"}
```

**⑧ token_count 类型**：

- `token_count` 字段**允许存储有关索引的字数信息，而不是存储及检索该字段的文本**。
- 接受与 number 类型相同的配置选项，此外还可通过 **`analyzer`** 属性指定分析器。

##### 6.5.3 查看映射

```bash
GET /gb/_mapping/tweet
```

- 展示字段的映射（叫做**属性 properties**），这些映射是 ES **在创建索引时动态生成的**。

> [!warning] 易错点（原文强调）
> **要检查映射类型，而不是假设它是正确的！**
> 例如把 `age` 字段映射为 `string` 类型而不是 `integer` 类型，**会造成查询结果混乱**（字符串排序/范围比较与数值完全不同）。

##### 6.5.4 自定义字段映射

映射中最重要的字段参数是 **`type`**。**除了 string 类型的字段，你可能很少需要映射其他的 type**。string 字段默认会被分析器分析，全文搜索此字段前也要把查询语句做分析处理。

**对于 string 字段，两个最重要的映射参数是 `index` 和 `analyzer`**：

**① `index` 参数**：

| 值 | 解释 |
|---|---|
| **`analyzed`** | **首先分析这个字符串，然后索引**。换言之，**以全文形式索引此字段** |
| **`not_analyzed`** | **索引这个字段，使之可以被搜索，但是索引内容和指定值一样。不分析此字段** |
| **`no`** | **不索引这个字段。这个字段不能为搜索到** |

- **string 类型字段默认值是 `analyzed`**。如果想映射字段为确切值，需要设置为 `not_analyzed`：

```json
{
    "tag": {
        "type":     "string",
        "index":    "not_analyzed"
    }
}
```

- **其他简单类型（`long`、`double`、`date` 等）也接受 `index` 参数，但相应的值只能是 `no` 和 `not_analyzed`**——**它们的值不能被分析**。

**② `analyzer` 参数**：

```json
{
    "tweet": {
        "type":     "string",
        "analyzer": "english"
    }
}
```

> [!note] 现代 ES 映射对照（必记）
> 本书的 `string` + `index: analyzed/not_analyzed` 三态，在 **ES 5.x+ 被拆成两个类型**：
> | 本书写法 | 现代写法 |
> |---|---|
> | `{"type":"string","index":"analyzed"}` | `{"type":"text"}` |
> | `{"type":"string","index":"not_analyzed"}` | `{"type":"keyword"}` |
> | `{"type":"string","index":"no"}` | `{"type":"keyword","index":false}` |

##### 6.5.5 更新映射

- 可以在**第一次创建索引的时候**指定映射的类型；也可以**晚些时候为新类型添加映射**（或为已有类型更新映射）。
- **你可以向已有映射中增加字段，但你不能修改它。** 如果一个字段在映射中已经存在，**这可能意味着那个字段的数据已经被索引**；**如果你改变了字段映射，那已经被索引的数据将错误并且不能被正确的搜索到**。
- → **可以更新一个映射来增加一个新字段，但是不能把已有字段的类型从 `analyzed` 改到 `not_analyzed`。**

**第一步**：删除索引 `gb`：

```bash
DELETE /gb
```

**第二步**：创建新索引，指定 `tweet` 字段的分析器为 `english`：

```bash
PUT /gb    // 这将创建包含 mappings 的索引，映射在请求体中指定。
{
  "mappings": {
    "tweet" : {
      "properties" : {
        "tweet" :   { "type" : "string", "analyzer": "english" },
        "date" :    { "type" : "date" },
        "name" :    { "type" : "string" },
        "user_id" : { "type" : "long" }
      }
    }
  }
}
```

**第三步**：后来决定增加一个新的 `not_analyzed` 文本字段 `tag`，使用 `_mapping` 后缀：

```bash
PUT /gb/_mapping/tweet
{
  "properties" : {
    "tag" : {
      "type" :    "string",
      "index":    "not_analyzed"
    }
  }
}
```

> [!warning] 核心考点：改映射 = 重建索引
> 已有的字段映射**不能改**，只能**新增**。要改类型的唯一办法是：**新建索引 + 新映射 → reindex → 切别名**。这是 ES 运维最常见的"伤筋动骨"操作。

##### 6.5.6 测试映射

可以通过名字使用 **analyze API** 测试字符串字段的映射：

```bash
GET /gb/_analyze?field=tweet
Black-cats		// 想要分析的文本被放在请求体中。

GET /gb/_analyze?field=tag
Black-cats 		// 想要分析的文本被放在请求体中。
```

| 字段 | 结果 | 说明 |
|---|---|---|
| `tweet`（analyzed） | **两个词：`"black"` 和 `"cat"`** | 被分析、转小写、去连字符 |
| `tag`（not_analyzed） | **单独的一个词 `"Black-cats"`** | 原样索引 |

> "换言之，我们的映射工作正常。"

#### 6.6 复合核心字段类型

除了简单的标量类型，JSON 还有 **null 值、数组和对象**，**所有这些 ES 都支持**。

##### 6.6.1 多值字段

想让 `tag` 字段包含多个值，可以索引一个标签数组来代替单一字符串：

```json
{ "tag": [ "search", "nosql" ]}
```

| 要点 | 说明 |
|---|---|
| 映射 | **对于数组不需要特殊的映射**。**任何一个字段可以包含零个、一个或多个值**，同样对于全文字段将被分析并产生多个词 |
| **类型一致性** | **数组中所有值必须为同一类型**。你不能把日期和字符串混合 |
| 新字段类型推断 | 如果你创建一个新字段，这个字段索引了一个数组，**ES 将使用第一个值的类型来确定这个新字段的类型** |
| **顺序保留** | **取回文档时，任何一个数组的顺序和你索引它们的顺序一致**；取回的 `_source` 字段的顺序同样与索引它们的顺序相同 |

> [!warning] 易错点：数组无序性 vs `_source` 有序性
> **数组在 `_source` 里有序，但在倒排索引里没有"数组"概念**——`["search","nosql"]` 和 `["nosql","search"]` 对检索完全等价。
> → 所以**不能用 ES 保证多值字段的展示顺序**，顺序只能靠 `_source`。
> → 这也是第 16 章 **nested 类型**存在的原因（对象数组会丢失"哪个值属于哪个对象"的关联）。

##### 6.6.2 空字段

- 数组可以是空的，**这等价于有零个值**。
- **事实上，Lucene 没法存放 null 值，所以一个 null 值的字段被认为是空字段。**

这四个字段将被识别为**空字段而不被索引**：

```json
"empty_string":             "",
"null_value":               null,
"empty_array":              [],
"array_with_null_value":    [ null ]
```

> [!note] 核心考点
> 空字段**不被索引 = 搜不到**。如果想"搜出所有没有某字段的文档"，要用 **`exists` / `missing` 查询**（见第 11 章），而不是匹配 null。

##### 6.6.3 多层对象

**内部对象（inner objects）**经常用于嵌入一个实体或对象。例如用 `user` 对象替代 `user_name` 和 `user_id`：

```json
{
    "tweet":            "Elasticsearch is very flexible",
    "user": {
        "id":           "@johnsmith",
        "gender":       "male",
        "age":          26,
        "name": {
            "full":     "John Smith",
            "first":    "John",
            "last":     "Smith"
        }
    }
}
```

##### 6.6.4 内部对象的映射

ES 会**动态地检测新对象的字段，并且映射它们为 `object` 类型**，将每个字段加到 `properties` 字段下：

```json
{
  "gb": {
    "tweet": {                        // 根对象
      "properties": {
        "tweet":  { "type": "string" },
        "user": {                     // 内部对象
          "type": "object",
          "properties": {
            "id":     { "type": "string" },
            "gender": { "type": "string" },
            "age":    { "type": "long"   },
            "name": {                 // 内部对象
              "type": "object",
              "properties": {
                "full":  { "type": "string" },
                "first": { "type": "string" },
                "last":  { "type": "string" }
              }
            }
          }
        }
      }
    }
  }
}
```

> [!info] 关键机制：扁平化（flattening）
> ES 内部会把 `user.name.first` 这样的嵌套路径**扁平化成 `user.name.first` 一个字段名**存进 **倒排索引**。
> **好处**：查询极其简单（就是普通字段名）。**代价**：**丢失了"哪个 first 属于哪个 name"的关联** → 这正是第 16 章 **nested / parent-child** 要解决的问题。

#### 6.7 补充：相似度模型——允许在文档中使用不同的评分字段

可以**为每个字段设定不同的相似度模型**：

```json
{
	"mappings": {
		"post": {
			"properties": {
				"id":       {"type": "long", "store": "yes", "precision_step": "0"},
				"name":     {"type": "long", "store": "yes", "index": "analyzed", "similarity": "BM25"},
				"contents": {"type": "long", "store": "no",  "index": "analyzed", "similarity": "BM25"}
			}
		}
	}
}
```

**可用的相似度模型**：

| 模型 | 设置值 | 原理与适用 |
|---|---|---|
| **Okapi BM25 模型** | `similarity: BM25` | **基于概率模型，估算根据指定查询找到指定文档的概率**。**处理简单文本文档时表现最好**——因为在这种文档中**词条重复严重有损整体文档的得分** |
| **随机偏差模型** | `similarity: DFR` | 基于**具有相同名称的概率模型**。**处理自然类语言表现好** |
| **信息基础模型** | `similarity: IB` | **与随机偏差模型类似**。**处理自然类语言表现好** |

> [!warning] 原文笔误标注
> 上例中 `name` 和 `contents` 被声明为 **`"type": "long"`** 却又设置 `"index": "analyzed"` **和** `similarity: BM25`——**数值类型没有 analyzed 这回事**（见 6.5.4：其他简单类型的 `index` 只能是 `no` / `not_analyzed`），也不可能用 BM25 评分。
> **这是原文示例的明显笔误**，`name`/`contents` 应为 `"type": "string"`。此处如实标注，不替原文圆过去。

> [!tip] 现代 ES
> **BM25 自 ES 5.0 起成为默认相似度模型**（此前默认是 TF/IDF）。原书写作年代 ES 1.x 默认仍是 TF/IDF，所以需要显式指定 `BM25`。

#### 6.8 补充：文档值（doc values）

- **文档值格式是 Lucene 4.0 中引入的**，它允许定义一个给定字段的值**被写入一个具有较高内存效率的列式结构**，以便进行**高效的排序和切面（facet）搜索**。
- 使用了文档值的字段将**有专属的字段数据缓存实例，无需像标准字段一样倒排**。
- 因此它**使索引刷新操作速度更快**，让你**可以在磁盘上存储数据，从而节省堆内存的使用**。

##### 6.8.1 配置文档值

添加一个 `votes` 字段并需要对其排序 → 很适合使用文档值：

```json
{
	"mappings": {
		"post": {
			"properties": {
				"id":       {"type": "long", "store": "yes", "precision_step": "0"},
				"name":     {"type": "long", "store": "yes", "index": "analyzed", "similarity": "BM25"},
				"contents": {"type": "long", "store": "no",  "index": "analyzed", "similarity": "BM25"},
				"votes":    {"type": "integer", "doc_values_formats": "memory"}
			}
		}
	}
}
```

##### 6.8.2 文档值格式

| `doc_value_formats` 取值 | 说明 |
|---|---|
| **`default`** | **未指定任何格式时使用此默认值**。**使用少量内存而且性能良好** |
| **`disk`** | **将数据存入磁盘，几乎无需内存**。**性能略低**——当需要执行切面或排序操作而又苦恼内存空间时使用 |
| **`memory`** | **将数据存入内存。效率高** |

> [!warning] 原文笔误标注
> 配置示例中属性名写作 **`doc_values_formats`**（`values`），而 6.8.2 小节标题与表格中写作 **`doc_value_formats`**（`value`）。**同一段文字两种拼写不一致**，系原文笔误。
> 现代 ES 中该属性简化为 **`doc_values: true|false`**（布尔值），`doc_values_formats` 已不存在——现代 doc_values 默认开启且总是写在磁盘上、靠 OS page cache 加速。

> [!question] 第 6 章自测
> 1. `q=2014-09-15` 返回 12 条、`q=date:2014-09-15` 返回 1 条、`q=date:2014` 返回 0 条——分别解释。
> 2. 动态映射的 5 条规则？带引号的 `"123"` 会被映射成什么？
> 3. 分析器三件套分别做什么？standard / simple / whitespace / english 对 `"Set the shape to semi-transparent by calling set_trans(5)"` 各自产出什么词？
> 4. 为什么索引期和查询期必须用相同分析器？
> 5. `index` 参数三取值分别什么意思？现代 ES 的 text/keyword 怎么对应？
> 6. 映射能不能改？想改怎么办？
> 7. 哪四种值被视为"空字段"？Lucene 能存 null 吗？
> 8. `term_vector` / `omit_norms` / `precision_step` / `copy_to` 各自作用与默认值？

### 第 7 章 结构化查询

> [!abstract] 本章主线
> ES 在一个**简单的 JSON 接口中用结构化查询展现 Lucene 绝大多数能力**。本章从请求体查询的骨架出发，铺开 **20+ 种基本查询 → 4 种复合查询 → 9 种过滤器 → 高亮 → 验证 → 查询重写**，最后落到那条最关键的工程原则：
> **"使用查询语句做全文本搜索或其他需要进行相关性评分的时候，剩下的全部用过滤语句。"**

#### 7.1 简单查询（URI 查询 → DSL）

查询 ES 最简单的办法是使用 **URI 请求查询**。搜索 `title` 字段中的 `crime` 一词：

```bash
curl -XGET 'localhost:9200/library/book/_search?q=title:crime&pretty=true'
```

可以转换为 DSL 查询：

```bash
curl -XGET 'localhost:9200/library/book/_search?pretty=true' -d '{
	"query": {
		"query_string": {"query": "title.crime"}
	}
}'
```

> [!warning] 原文笔误标注
> 上例的 `"query": "title.crime"` 用了**点号**分隔字段与词，正确应为**冒号** `"title:crime"`（否则会被当成一个普通词在默认字段里搜）。此处如实标注。

#### 7.2 请求体查询（request body search）

- **简单查询语句（lite）是一种有效的命令行 ad hoc 查询。但是，如果你想要善用搜索，你必须使用请求体查询 API。**
- 请求体查询**不仅仅用来处理查询，还可以高亮返回结果中的片段，并且给出帮助你的用户找寻最好结果的相关数据建议**。

##### 7.2.1 空查询

```bash
GET /_search
{} 
```

- 同字符串查询一样，可以查询一个、多个或 `_all` 索引或类型：

```bash
GET /index_2014*/type1,type2/_search
{}
```

- 可以使用 `from` 及 `size` 参数进行分页：

```bash
GET /_search
{
  "from": 30,
  "size": 10
}
```

##### 7.2.2 GET 还是 POST？

> [!note] 核心考点
> **ES 的作者们倾向于使用 `GET` 提交查询请求**，因为他们觉得这个词相比 `POST` 来说能更好地描述这种行为。
> **然而，因为携带交互数据的 GET 请求并不被广泛支持，所以 search API 同样支持 POST 请求。** 这个原理同样应用于其他携带交互数据的 GET API 请求中。

##### 7.2.3 返回版本值

```bash
curl -XGET 'localhost:9200/library/book/_search?pretty=true' -d '{
	"version": "true",
	"query": {
		"query_string": {"query": "title.crime"}
	}
}'
```

##### 7.2.4 限制得分（min_score）

通过**根据文档需要满足的最低得分值来过滤结果**：

```json
{
	"min_score": 0.75,
	"query": {
		"query_string": {"query": "title.crime"}
	}	
}
```

##### 7.2.5 选择需要返回的字段（fields）

```json
{
	"fields": ["title", "year"],
	"query": {
		"query_string": {"query": "title.crime"}
	}	
}
```

| 要点 | 说明 |
|---|---|
| 能返回哪些字段 | **只能返回那些在用于创建索引的映射中标记为存储的字段，或使用了 `_source` 字段**（ES 使用 `_source` 字段提供存储字段） |
| ① 默认 | 如果没有定义 `fields` 数组，使用默认值，**返回 `_source` 字段** |
| ② 从 `_source` 提取 | 如果使用 `_source` 字段，并且请求一个**没有存储**的字段，那么**这个字段将从 `_source` 字段中提取（这需要额外的处理）**。如果没使用 `_source` 字段，并且没有存储该字段，**则不能返回** |
| ③ 全部存储字段 | 如果想返回所有存储的字段，**只需要传入 `*` 作为字段名** |

##### 7.2.6 部分字段（partial_fields）

它**通过控制字段是如何从 `_source` 字段加载的，来包含或排除字段**：

```json
{
	"partial_fields": {
		"partial_1": {
			"include": ["titl*"],
			"exclude": ["chara*"]
		}
	},
	"query": {
		"query_string": {"query": "title.crime"}
	}	
}
```

##### 7.2.7 使用脚本字段（script_fields）

```json
{
	"script_fields": {
		"correctYear": {
			"script": "doc['year'].value"-1800"
		}
	},
	"query": {
		"query_string": {"query": "title.crime"}
	}	
}
```

| 要点 | 说明 |
|---|---|
| **`doc` 符号** | **可以捕获返回结果，从而让脚本执行更快**，但**也消耗更多内存**，并且**限制了只能用单个字段的单个值** |
| 用 `_source` | 如果关心内存的使用，或者使用更复杂的字段值，**可以用 `_source` 字段** |
| 参数传递 | **可以把参数传递到脚本中**（如下） |

```json
{
	"script_fields": {
		"correctYear": {
			"script": "_source.year-paramYear",
			"params": {
				"paramYear": 1800
			}
		}
	},
	"query": {
		"query_string": {"query": "title.crime"}
	}	
}
```

> [!warning] 原文笔误标注
> 第一个 `script_fields` 示例 `"script": "doc['year'].value"-1800"` **引号位置错误**（`-1800` 跑到引号外），且减号被写成了连字符。正确应为 `"script": "doc['year'].value - 1800"`。

#### 7.3 结构化查询 Query DSL

使用结构化查询，需要传递 **`query` 参数**：

```bash
GET /_search
{
    "query": YOUR_QUERY_HERE
}
```

- **空查询 `{}` 在功能上等同于使用 `match_all` 查询子句**：

```bash
GET /_search
{
    "query": {
        "match_all": {}
    }
}
```

##### 7.3.1 查询子句的两种结构

**① 通用结构**：

```json
{
    QUERY_NAME: {
        ARGUMENT: VALUE,
        ARGUMENT: VALUE,...
    }
}
```

**② 指向一个指定的字段**：

```json
{
    QUERY_NAME: {
        FIELD_NAME: {
            ARGUMENT: VALUE,
            ARGUMENT: VALUE,...
        }
    }
}
```

使用 `match` 查询子句在 `tweet` 字段中找寻包含 `elasticsearch` 的文档：

```bash
GET /_search
{
    "query": {
        "match": {
            "tweet": "elasticsearch"
        }
    }
}
```

##### 7.3.2 合并多子句

| 子句类型 | 说明 |
|---|---|
| **简单子句（leaf clauses）**（如 `match`） | 用以**将查询字符串与一个字段（或多字段）进行比较** |
| **复合子句（compound）** | 用以**合并其他子句**。例如 `bool` 子句允许合并其他合法子句，无论是 `must`、`must_not` 还是 `should` |

```json
{
    "bool": {
        "must":     { "match": { "tweet": "elasticsearch" }},
        "must_not": { "match": { "name":  "mary" }},
        "should":   { "match": { "tweet": "full text" }}
    }
}
```

- **复合子句能合并任意其他查询子句，包括其他的复合子句。这就意味着复合子句可以相互嵌套，从而实现非常复杂的逻辑。**

**实例**：查询在 inbox 中或未标记 spam 的邮件中找出包含 "business opportunity" 的星标（starred）邮件：

```json
{
    "bool": {
        "must": { "match":      { "email": "business opportunity" }},
        "should": [
             { "match":         { "starred": true }},
             { "bool": {
                   "must":      { "folder": "inbox" }},
                   "must_not":  { "spam": true }}
             }}
        ],
        "minimum_should_match": 1
    }
}
```

> [!warning] 原文笔误标注
> 上例 JSON 花括号**明显不匹配**（`"must": { "folder": "inbox" }},` 多了一个 `}`，且 `must_not` 写成 `{ "spam": true }` 缺少查询类型如 `term`）。**这是原文示例的括号错误**，如实标注。

#### 7.4 基本查询

##### 7.4.1 词条查询（term）

- **词条查询是 ES 中的一个简单查询。它仅匹配在给定字段中含有该词条的文档，而且是确切的、未经分析的词条。**

```json
{
	"query": {
		"term": {
			"title": "crime"
		}
	}
}
```

> [!warning] 易错点
> **词条查询是未经分析的，因此需要提供和索引文档中的词条完全匹配的词条**——但注意，**索引的数据有可能在索引时改变（如大小写）**。
> → 这就是为什么对 `text` 字段用 `term` 查 "Quick" 查不到（索引里是 `quick`）。

可以在词条中包含**加权属性**：

```json
{
	"query": {
		"term": {
			"title": {
				"value": "crime",
				"boost": 10.0				
			}
		}
	}
}
```

##### 7.4.2 多词条查询（terms）

用于**匹配多个未经分析的词条**：

```json
{
	"query": {
		"terms": {
			"tags": ["novel", "book"],
			"minimum_match": 	1
		}
	}
}
```

- 返回 `tags` 字段中包含**一个或两个**搜索词条的所有文档（因为 `minimum_match` 为 1，**至少一个词条应该匹配**）。
- 如果想查询**匹配所有词条**的文档，把 `minimum_match` 设为 **2**。

> [!tip] 现代写法
> `terms` 查询的 `minimum_match` 参数已移除。现代 ES 用 **`Bool` + 多个 `term`**，或者把该字段设为 `term` 并用 `minimum_should_match`。

##### 7.4.3 match_all 查询

```json
{ "query": { "match_all": {} } }
```

##### 7.4.4 常用词查询（common）

**背景**：在没有使用停用词的情况下，ES 为提高常用词的查询相关性和精确性提供的现代解决方案。

- 例如 `"crime and punishment"` 可以翻译成 3 个单词，**每一个都有性能上的成本**（词越多查询性能越低），但 `"and"` 非常常见，**对文档得分的影响非常低**。

**解决办法（两阶段）**：

1. 将查询分成两组：**第一组包含重要的词（出现频率较低）**；**第二组包含较高频率的、不那么重要的词**。
2. **先执行第一个查询**，ES 从第一组的所有词条中计算分数 → **很重要的低频词总是被列入考虑范围**。
3. 然后 ES **对第二组中的词执行二次查询，但只为与第一个查询中匹配的文档计算得分** → **只计算相关文档的得分，实现了高性能**。

```json
{
	"query": {
		"common": {
			"title": {
				"query": "crime and punishment",
				"cutoff_frequency": 0.001
			}
		}
	}
}
```

> | 参数 | 含义 |
> |---|---|
> | `cutoff_frequency: 0.001` | 用来构建高、低频词组，**<= 0.1% 的词将出现在低频词组中** |

> [!note] 核心考点
> **不像词条查询和多词条查询，常用词查询是经过 ES 分析的**（analyzed）。

##### 7.4.5 match 查询

- **match 查询把 `query` 参数中的值拿出来，加以分析，然后构建相应的查询**。**传给 match 查询的词条将被用索引时相同的分析器处理**。
- **`match` 查询不支持 Lucene 查询语法。**

```json
{
	"query": {
		"match": {
			"title": "crime and punishment"
		}
	}
}
```

→ 匹配所有在 `title` 字段中含有 **`crime`、`and` 或 `punishment`** 词条的文档（默认 OR）。

##### 7.4.6 match 查询——布尔值匹配（参数表）

| 参数 | 说明 |
|---|---|
| `operator` | 接受 **`and`** 或 **`or`**，创建布尔运算。**默认为 `or`** |
| `analyzer` | 分析查询文本时用到的分析器名字，**默认为 default analyzer** |
| `fuzziness` | 通过此参数的值构建**模糊查询**。**为字符串类型提供 `0.0` 到 `0.1` 的值**。构建模糊查询时，该参数将用来设置相似性。另有 `prefix_length`、`max_expansions` 也用于构建模糊查询 |
| `zero_terms_query` | 指定**当所有词条都被分析器移除时**（因为停用词）查询的行为。可设为 **`none`**（默认）或 **`all`**。**设为 `none` 将没有文档返回；设为 `all` 将返回所有文档** |
| `cutoff_frequency` | 低频和高频词的界限 |

```json
{
	"query": {
		"match": {
			"title": {
				"query": "crime and punishment",
				"operator": "and"
			}
		}
	}
}
```

##### 7.4.7 match_phrase 查询

- **match_phrase 查询类似布尔查询，不同的是：它从分析后的文本中构建短语查询，而不是布尔子句。**

| 参数 | 说明 |
|---|---|
| `slop` | **整数值**，定义**文本查询中的词条和词条之间可以有多少未知词条**，以被视为和一个短语匹配。**默认为 0** |
| `analyzer` | 分析查询文本的分析器名字，默认为 default analyzer |

```json
{
	"query": {
		"match_phrase": {
			"title": {
				"query": "crime punishment",
				"slop": 1
			}
		}
	}
}
```

→ 查询短语中**移除了 `and` 一词，但因为 `slop=1`，它仍将匹配文档**。

**slop 到底是什么意思**（原文定义，必背）：

> **`slop` 参数告诉 `match_phrase` 查询词条能够相隔多远时仍然将文档视为匹配。相隔多远的意思是：你需要移动一个词条多少次来让查询和文档匹配？**

```
            Pos 1         Pos 2         Pos 3
-----------------------------------------------
Doc:        quick         brown         fox
-----------------------------------------------
Query:      quick         fox
Slop 1:     quick                  ->     fox
```

| 场景 | 需要的 slop |
|---|---|
| `quick fox` 匹配 `quick brown fox` | **slop = 1** |
| `fox quick` 匹配 `quick brown fox`（**顺序不同**） | **slop = 3** |

```
            Pos 1         Pos 2         Pos 3
-----------------------------------------------
Doc:        quick         brown         fox
-----------------------------------------------
Query:      fox           quick
Slop 1:     fox|quick  <-  
Slop 2:     quick      ->  fox
Slop 3:     quick                 ->     fox
```

> [!warning] 反直觉结论
> **尽管在使用了 slop 的短语匹配中，所有的单词都需要出现，但是单词的出现顺序可以不同。如果 slop 的值足够大，那么单词的顺序可以是任意的。**

##### 7.4.8 match_phrase_prefix 查询

- 同 `match_phrase`，**区别是允许查询文本的最后一个词条只做前缀匹配**。
- 额外参数 **`max_expansions`** 控制**有多少前缀将被重写成最后的词条**。

```json
{
    "query": {
        "match_phrase_prefix": {
            "title": {
                "query": "crime and punishm",
                "slop":  1,
				"max_expansisons": 20
            }
        }
    }
}
```

> [!warning] 原文笔误标注
> 参数名原文写作 **`max_expansisons`**，正确应为 **`max_expansions`**（少了 `i`）。

##### 7.4.9 multi_match 查询

**和 match 一样，只不过它针对多个字段**：

```json
{
	"query": {
		"multi_match": {
			"query": "crime punishment",
			"fields": ["title", "otile"]
		}
	}
}
```

##### 7.4.10 query_string 查询

**`query_string` 支持全部 Lucene 查询语法**：

```json
{
	"query": {
		"query_string": {
			"query": "title:crime^10+tittle:punishment -otitle:cat+author:(+Fyodor+dostoevsky)",
			"default_field": "title"
		}
	}
}
```

**query_string 的参数表（必背）**：

| 参数 | 说明 | 默认值 |
|---|---|---|
| `query` | 指定查询文本 | — |
| `default_field` | 指定默认查询字段 | **`_all`** |
| `default_operator` | 可指定 `and` 或 `or` | **`or`** |
| `allow_leading_wildcard` | 是否允许通配符作为词条的第一个字符 | **`true`** |
| `lowercase_expand_terms` | 指定查询重写是否把词条变成小写 | **`true`** |
| `enable_position_increments` | 指定查询结果中的位置增量是否打开 | **`true`** |
| `fuzzy_max_expansions` | 模糊查询可被扩展到的最大词条数目 | **50** |
| `fuzzy_prefix_length` | 生成的模糊查询中的前缀长度 | **0** |
| `fuzzy_min_sim` | 模糊查询的最小相似度 | **0.5** |
| `phrase_slop` | 短语溢出值 | **0** |
| `boost` | 使用的加权值 | **0.1** |

> [!warning] 原文笔误标注
> 参数名原文写作 **`lowercase_expand_temrs`**，正确应为 **`lowercase_expanded_terms`**（原文既漏了 `ed` 又把 `terms` 拼成 `temrs`）。

**query_string 用于多个字段**：两种方式——

- **默认方法采用布尔查询**来构造查询；
- 另一种是**使用最大分查询**，它表示**只有最高分才会包括在最后的文档评分中**，**而不是所有包含该词条的所有字段分数之和**（简单的布尔查询才这样）。使用 **`use_dis_max`** 属性并设置为 `true` 来使用最大分查询。

```json
{
	"query": {
		"multi_match": {
			"query_string": "crime punishment",
			"fields": ["title", "otile"]
		}
	}
}
```

> [!warning] 原文笔误标注
> ① 属性名原文写作 **`use_dix_max`**，正确应为 **`use_dis_max`**（`dis` 不是 `dix`）。
> ② 该示例把 `query_string` 写在 **`multi_match`** 内部，而正确写法应是 `"query": { "query_string": { "query": "...", "fields": [...], "use_dis_max": true } }`。**原文示例结构有误**，如实标注。

##### 7.4.11 simple_query_string 查询

- 类似 `query_string`，接受 Lucene 查询语法。
- **不同的是它在解析错误时不会抛出异常。它丢弃查询无效的部分，执行其他部分。**

> [!note] 这是第 5 章"不要暴露 query_string 给用户"的官方解法：`simple_query_string` 更健壮，适合面向用户的搜索框。

##### 7.4.12 标识符查询（ids）

**用提供的标识符来过滤返回文档。此查询针对内部的 `_uid` 字段运行，所以它不需要启用 `_id` 字段。**

```json
{
	"query": {
		"ids": {
			"type": "book",
			"values": ["10", "11", "12", "13"]
		}
	}
}
```

##### 7.4.13 前缀查询（prefix）

匹配**特定字段以给定前缀开始**的文档：

```json
{
	"query": {
		"prefix": {
			"title": "cri"
		}
	}
}
```

- **可以加入类似 term 查询的参数（如 `boost`）**。

##### 7.4.14 fuzzy_like_this 查询

- 类似 `more_like_this` 查询。**它查找所有与提供的文档类似的文档**，但不同于后者：**它利用模糊字符串并选择生成的最佳分词条**。

```json
{
	"query": {
		"fuzzy_like_this": {
			"fields": ["title", "otitle"],
			"like_text": "crime punishment"
		}
	}
}
```

| 参数 | 说明 | 默认 |
|---|---|---|
| `fields` | 执行查询的字段数组 | **`_all`** |
| `like_text` | 包含用来跟文档比较的文本 | — |
| `ignore_tf` | 是否忽略词频 | **`false`** |
| `max_query_terms` | 生成的查询中能包括的最大查询词条数 | **25** |
| `min_similarity` | 差分词条应该有的最小相似性 | **0.5** |
| `analyzer` | 分析所提供文本时使用的分析器名字 | — |

##### 7.4.15 fuzzy_like_this_field 查询

类似 `fuzzy_like_this`，但**只能对应单个字段**。写法上需要**把查询参数封装到字段名称中**：

```json
	"query": {
		"fuzzy_like_this_field": {
			"title": {
				"like_text": "crime punishment"
			}			
		}
	}
}
```

##### 7.4.16 fuzzy 查询

- 这是模糊查询的第三种类型，**基于编辑距离算法来匹配文档**。
- **该查询很占 CPU**，但需要模糊匹配时可以使用它（例如用户拼写错误，输入 `crme` 而不是 `crime`）。

```json
{
	"query": {
		"fuzzy": {
			"title": "crme"
		}
	}
}
```

| 参数 | 说明 | 默认 |
|---|---|---|
| `boost` | 查询的加权值 | **1.0** |
| `min_similarity` | 一个词条被算作匹配所必须拥有的最小相似度。**对字符串字段在 `0~1`**；**对数值字段可大于 1**（如查询 20、设为 3 → 得到 17~23）；**对日期字段可设为 `1d`、`2d`、`1m` 等** | — |
| `prefix_length` | 差分词词条的公共前缀长度 | **0** |
| `max_expansions` | 查询可被扩展到的最大词条数 | **无限制** |

> [!warning] 原文笔误标注
> 参数名原文写作 **`max_erxpansions`**，正确应为 **`max_expansions`**。

##### 7.4.17 通配符查询（wildcard）

允许在查询字符串中使用 **`*` 或 `?`** 等通配符。

```json
{
	"query": {
		"wildcard": {
			"title": {
				"value": "cr?me",
				"boost": 20.0
			}
		}
	}
}
```

> [!warning] 性能红线（原文原话）
> **和词条查询类似，通配查询不太关注性能，尽可能避免，特别是要避免前缀通配符。**
> （前缀通配 `*me` 会导致全词表扫描；尾部通配 `cr*` 稍好，见第 15 章。）

##### 7.4.18 more_like_this 查询

该查询让我们**得到与提供的文本类似的文档**：

| 参数 | 说明 | 默认 |
|---|---|---|
| `fields` | 应该执行查询的字段数组 | **`_all`** |
| `like_text` | **一个必需的参数**，包含用来和文档比较的文本 | — |
| `percent_terms_to_match` | 文档需要有多少百分比的词条与查询匹配才能认为是类似的 | **0.3（即 30%）** |
| `min_term_freq` | 文档中词条的最低词频，低于此频率的词条将被忽略 | **2** |
| `min_doc_freq` | 包含某词条的文档的最小数目，低于此数目时该词条将被忽略 | **5** |

```json
{
	"query": {
		"more_like_this": {
			"fields": ["title", "otitle"],
			"like_text": "crime and punishment",
			"min_term_freq": 1,
			"min_doc_freq": 1
		}
	}
}
```

##### 7.4.19 more_like_this_field 查询

与 `more_like_this` 类似，但**只针对单个字段**。

##### 7.4.20 范围查询（range）

找到**某一字段值在某个范围**里的文档。**字段可以是数值型，也可以是基于字符串的**（将映射到一个不同的 Apache Lucene 查询）。**范围查询只能针对单个字段，查询参数应封装在字段名称中。**

| 参数 | 含义 |
|---|---|
| `gte` | 大于或等于 |
| `gt` | 大于 |
| `lte` | 小于或等于 |
| `lt` | 小于 |

```json
{
	"query": {
		"range": {
			"year": {
				"gte": 1700,
				"lte": 1900
			}
		}
	}
}
```

##### 7.4.21 最大分查询（dismax）

- 它**产生一个由所有子查询返回的文档组成的并集**并将它返回。
- **这个查询好的一面是：可以控制较低得分的子查询对文档最后得分的影响。**

**得分计算公式（原文）**：

> **最高分数子查询的得分之和，加上其余子查询的得分之和乘以 `tie` 参数的值。**
> - **`tie_breaker = 1.0` → 得到确切的总和**
> - **`tie_breaker = 0.1` → 除最高得分的查询外，只有所有查询总得分的 10% 被加到最后得分里**

```json
{
	"query": {
		"dismax": {
			"tie_breaker": 0.99,
			"boost": 10.0,
			"queries": [
				{ "match": { "title":  "crime"  }},
				{ "match": { "author": "fyodor" }}
			]
		}
	}
}
```

> [!warning] 原文笔误标注
> 查询名原文写作 **`dismax`**，ES 中实际的关键字是 **`dis_max`**。另外原文参数名写作 `tie_breaker`（表格/正文里又出现 `tie` 参数），正确参数名是 **`tie_breaker`**。

#### 7.5 复合查询

**将多个简单查询连接在一起就是复合查询。**

##### 7.5.1 布尔查询（bool）

用来**封装无限数量的查询**，使用下面的逻辑值连接它们：

| 节点 | 语义 |
|---|---|
| **`should`** | 被它封装的布尔查询**可能被匹配，也可能不匹配**。**被匹配的 `should` 节点数目由 `minimum_should_match` 参数控制** |
| **`must`** | 被它封装的布尔查询**必须被匹配**，文档才会返回 |
| **`must_not`** | 被它封装的布尔查询**必须不被匹配**，文档才会返回 |

- **上述每个节点都可以出现多次。可以建立复杂的嵌套级别，结果文档的得分将由文档匹配的所有封装的查询得分总和计算得到。**

**行为控制参数**：

| 参数 | 说明 | 默认 |
|---|---|---|
| `boost` | 此参数指定了查询使用的加权值。**加权值越高，匹配文档的得分越高** | **1.0** |
| `minimum_should_match` | 文档被视为匹配时，应该匹配的 `should` 子句的最小数量。**可以是整数值（如 2），也可以是百分比（如 75%）** | — |
| `disable_coord` | **允许启用或禁用分数因子的计算**（该计算基于文档包含的所有查询词条）。**如果得分不必太精确但要查询快点，应设为 `true`** | **`false`** |

```json
{
	"query": {
		"bool": {
			"must": {
				"term": { "title": "crime" }
			},
			"should": {
				"range": {
					"year": { "from": 1900, "to": 2000 }
				}
			}
		}
	}
}
```

> [!warning] 旧语法
> 上例用了 **`from`/`to`**，现代 ES 的 `range` 用 **`gte`/`lt`/`gte`/`lte`**（`from`/`to` 已废弃）。

##### 7.5.2 加权查询（boosting）

**加权查询封装了两个查询，并且降低其中一个查询返回文档的得分。** 三个节点需要定义：

| 节点 | 作用 |
|---|---|
| **`positive`** | 包含**返回文档得分不会被改变**的查询 |
| **`negative`** | 返回的文档**得分将被降低** |
| **`negative_boost`** | 包含**用来降低 negative 部分查询得分的加权值** |

需求：查询 `title` 字段中包含 `crime` 词条（得分不改变），同时要 `year` 字段在 1800~1900 内的文档，**但这些文档的得分要有一个 0.5 的加权**：

```json
{
	"query": {
		"boosting": {
			"positive": { "term":  { "title": "crime" }},
			"negative": { "range": { "year": { "from": 1800, "to": 1900 }}},
			"negative_boost": 0.5
		}
	}
}
```

> [!note] 与 `must_not` 的区别（必考）
> `must_not` 是**排除**；`boosting` + `negative_boost` 是**降权但保留**——"我不想看到它们，但如果有，排后面就行"。

##### 7.5.3 constant_score 查询

**封装了另一个查询（或过滤），并为每个所封装的查询（或过滤）返回的文档返回一个常量得分。它允许我们严格控制与一个查询或过滤匹配的文档得分。**

```json
{
	"query": {
		"constant_score": {
			"query": { "term": { "title": "crime" }},
			"boost": 2.0
		}
	}
}
```

→ `title` 字段包含 `crime` 词条的所有文档**得分恒为 2.0**。

##### 7.5.4 索引查询（indices）

**当针对多个索引执行查询时，索引查询很有用。** 通过 `indices` 属性提供一个索引的数组以及两个查询：

| 属性 | 执行范围 |
|---|---|
| `query` | 将在**指定的索引列表**上执行 |
| `no_match_query` | 将在**集群中其他所有索引**上执行 |

```json
{
	"query": {
		"indices": {
			"indices": ["library"],
			"query":          { "term": { "title": "crime" }},
			"no_match_query": { "term": { "user":  "crime" }}
		}
	}
}
```

- **`no_match_query` 属性值也可以是个字符串而不是查询**，这个字符串值可以是 **`all`** 或 **`none`**，**默认是 `all`**：
  - **`all`**：索引中不匹配的所有文档都会返回
  - **`none`**：索引中不匹配的文档将不会返回

#### 7.6 查询结果的过滤

> [!abstract] 为什么要用过滤器（原文四层理由）
> 1. 有时需要在**不影响最后分数**的情况下选择索引中的某个子集 → 用过滤器。
> 2. **过滤器不影响评分**，而**得分让搜索变复杂，而且需要 CPU 资源**。
> 3. **过滤是一种相对简单的操纵**。由于**过滤应用在整个索引的内容上，过滤的结果独立于找到的文档，也独立于文档之间的关系**。
> 4. **过滤器很容易被缓存**，从而进一步提高过滤查询的整体性能。

##### 7.6.1 使用过滤器

在任何搜索中使用过滤器，**只需在 `query` 节点相同级别上添加一个 `filter` 节点**。如果只想要过滤器，**也可完全省略 `query` 节点**。

```json
{
	"query": {
		"match": {"title": "Catch-22"}
	},
	"post_filter": {
		"term": {"year": 1961}
	}
}
```

另一种使用过滤器的写法：

```json
{
	"query": {
		"filtered": {
				"query":  { "match": {"title": "Catch-22"} },
				"filter": { "term":  {"year": 1961} }
		}
	}
}
```

> [!note] 核心考点：`post_filter` vs `filtered` 的性能差异
> **结果是一样的。但是它们应用过滤和搜索的顺序不同：**
> - **`post_filter`：过滤器应用到查询所发现的所有文档上**（先查后滤）。
> - **`filtered`：过滤发生在查询运行前**（先滤后查）→ **性能更好。所以 `filtered` 查询效率更高。**
>
> 另外还有一个**语义差异**（原文未提，重要）：**`post_filter` 在聚合之后执行**，所以它**不影响聚合结果**——这正是 `post_filter` 存在的真正理由（用 `filtered` 会连聚合一起过滤掉）。

> [!warning] 原文笔误标注
> 两个示例中 `{"match": {"title", "Catch-22"}}` 与 `{"term": {"year":1961}}` 里**用了逗号而非冒号**，JSON 不合法。正确应为 `{"match": {"title": "Catch-22"}}`。

##### 7.6.2 过滤器类型

**① 范围过滤器**：

```json
{
	"post_filter": {
		"range": {
			"year": { "gte": 1930, "lte": 1990 }
		}
	}
}
```

支持 `gt`、`lt`、`gte`、`lte`。

**② exists 过滤器**：**过滤掉给定字段上没有值的文档**。

```json
{ "post_filter": { "exists": {"field": "year"} } }
```

**③ missing 过滤器**：**过滤掉给定字段上有值的文档**。它还可以指定 ES 对空字段的定义（有助于输入数据中包含 `null`、`EMPTY`、`not-defined` 等词条的情况）。

```json
{
	"post_filter": {
		"missing": {
			"field": "year",
			"null_value": 0,
			"existence": true
		}
	}
}
```

> | 参数 | 说明 |
> |---|---|
> | `null_value: 0` | 把 `year = 0` 也视为"空" |
> | `existence: true` | 表示**检查指定字段上存在值的文档**（原文注释如此） |

**④ 脚本过滤器**：

```json
{
	"post_filter": {
		"script": {
			"script": "now - doc['year'].value > 100",
			"params": { "now": 2012 }
		}
	}
}
```

**⑤ 类型过滤器**：**限制文档的类型**，当查询运行在多个索引上、或单个索引但有很多类型时使用。

```json
{ "post_filter": { "type": { "value": "book" } } }
```

**⑥ 限定过滤器（limit）**：**限定单个分片返回文档数目。不要把它跟 `size` 参数混在一起。**

```json
{ "post_filter": { "limit": { "value": 1 } } }
```

> [!note] 原文算例
> **当我们对分片数量（size，此处指 number_of_shards）使用默认设置时，上述过滤器返回 5 个文档。**
> 因为 **ES 索引默认（主分片数）为 5**，查询分别运行在各个分片上，而**每个分片最多返回 1 个文档** → 1 × 5 = **5**。

**⑦ 标识符过滤器**：需要过滤若干具体文档时使用。

```json
{ "post_filter": { "ids": { "type": ["book"], "values": [1] } } }
```

**⑧ 过滤器封装查询**：**过滤器可以封装几乎所有的查询。**

```json
# 原始查询
{ "query": { "multi_match": { "query": "novel erich", "fields": ["tags", "author"] }}}

# 用过滤器重写
{ "post_filter": { "query": { "multi_match": { "query": "novel erich", "fields": ["tags", "author"] }}}}
```

> [!note] 唯一区别是得分：**过滤器返回的每个文档得分都是 1.0**。
> ES 有几个**专用过滤器**是按此方式工作的（如与词条查询对应的词条过滤器），所以**不必总是使用封装查询语法**。
> **应该尽量使用专用的过滤器版本**：**`bool` 过滤器、`match_all` 过滤器、`indices` 过滤器、`nested`、`prefix`、`range`、`regexp`、`term`、`terms`**。

**⑨ 组合过滤器**：可以使用 **`bool`、`and`、`or`、`not`** 过滤器进行组合。

> [!warning] 核心考点：为什么优先用 bool 过滤器？
> 虽然 `bool` 与其他三个可以互换使用、都能返回一样的结果，但区别是：
> **ES 为每个过滤器都建立了一个 bitset 的结构**，它保存着**索引中的后续文档是否跟过滤器匹配**的信息。**bitset 很容易被缓存并在使用相同过滤器的所有查询中重用。**
> → **所以尽可能使用 `bool` 过滤器。**
>
> **但有两个例外**：**对于数值型的范围过滤器和脚本过滤器，它们没有能力创建 bitset，所以这种情况下 bool 过滤器反而更低效。**
> （现代 ES 用 **Roaring Bitmap** 的 `doc_values` 范围执行，这条已不适用——`range` 现在也很高效。）

##### 7.6.3 过滤器的缓存

- **缓存加速了使用过滤器的查询，代价是第一次执行过滤器时的内存成本和查询时间。**
- **因此，缓存的最佳选择是可以重复使用的过滤器**（例如经常会使用并包括参数的那些）。

```json
{
	"post_filter": {
		"script": {
			"_cache": true,
			"script": "now-doc['year'].value>100",
			"params": { "now": 2012 }
		}
	}
}
```

| 总是被缓存（不支持 `_cache` 参数）的过滤器 |
|---|
| `exists` |
| `missing` |
| `range` |
| `term` |
| `terms` |

#### 7.7 高亮显示

```json
{
	"query": { "term": { "title": "crime" }},
	"highlight": { "fields": { "title": {} }}
}
```

```json
....
"highlight": {
	"title": ["<em><Crime></em> and Punishment"]
}
```

- **使用 `<em>` 这个标签来包含高亮部分，这是默认行为，可以改变。**

##### 7.7.1 字段配置

> [!warning] 前置条件
> **为了执行高亮显示，需要呈现字段的原始内容：必须把这些用来高亮显示的字段设置为 `stored`，或者把这些字段包含在 `_source` 字段中。**

##### 7.7.2 深入底层（三种 highlighter）

- ES 底层使用 Lucene，**Lucene 有三种类型的高亮实现**：

| 类型 | 要求 |
|---|---|
| **标准类型** | 默认 |
| **FastVectorHighlighter** | **需要词向量和位置才能工作** |
| **PostingsHighlighter** | — |

- **ES 自动选择正确的高亮方式：如果字段的配置将 `term_vector` 属性设为 `with_position_offsets`，则使用 FastVectorHighlighter。**
- **使用词向量导致索引变大，但高亮显示的执行需要的时间更少；同时，对于存储大量数据的字段来说，都适用 FastVectorHighlighter。**

> [!warning] 原文笔误标注
> 此处写作 **`with_position_offsets`**，而 6.5.2 节的 `term_vector` 枚举写作 **`with_posistions_offsets`**。**两处拼写不一致**（正确应为 `with_positions_offsets`）。

##### 7.7.3 配置 HTML 标签

```json
{
	"query": { "term": { "title": "crime" }},
	"highlight": {
		"pre_tags": ["<b>"],
		"post_tags": ["</b>"],
		"fields": { "title": {} }
	}
}
```

```json
"highlight": {
	"title": ["<b><Crime></b> and Punishment"]
}
```

- **由于 `pre_tags` 和 `post_tags` 是数组，可以包含多个标签，ES 将使用定义的每个标签来高亮显示不同的单词。**

##### 7.7.4 控制高亮片段

| 属性 | 说明 | 默认 |
|---|---|---|
| **`number_of_fragments`** | 定义 ES 返回的**片段数量** | **5**。**设置为 0 将导致整个字段被返回**——**这对短字段很便利；对长字段代价较大** |
| **`fragment_size`** | 高亮片段的**最大长度** | **100** |

##### 7.7.5 全局设置与局部设置

- **全局设置**用在没有做局部设置的所有字段上，它和 highlight 对象的 `fields` 节点在**同一个级别**上（如上例）。
- **局部设置**：把配置放在指定字段行为的 JSON 对象里：

```json
{
	"query": { "term": { "title": "crime" }},
	"highlight": {		
		"fields": {
			"title": {
				"pre_tags": ["<b>"],
				"post_tags": ["</b>"]
			}
		}
	}
}
```

##### 7.7.6 需要匹配（require_field_match）

- **在使用多个高亮字段时，只需要高亮和查询匹配的字段。** 为此需要设置 **`require_field_match` 为 `true`**；**把该属性设为 `false` 将导致所有词条都高亮显示，即使在不跟查询匹配的字段中**。

```json
{
	"query": { "term": { "name": "test" }},
	"highlight": {		
		"fields": {
			"name":        { "pre_tags": ["<b>"], "post_tags": ["</b>"] },
			"description": { "pre_tags": ["<b>"], "post_tags": ["</b>"] }
		}
	}
}
```

| 设置 | 结果 |
|---|---|
| 不加该属性（默认 `false`） | `"description": ["<b>Test</b> document"]` **和** `"name": ["<b>Test</b> user"]` **都高亮** |
| 加上 `require_field_match: true` | **只返回 `"name": ["<b>Test</b> user"]`**——**ES 只在高亮中返回匹配字段** |

> [!warning] 原文笔误标注
> 属性名原文写作 **`require_filed_match`**，正确应为 **`require_field_match`**（`filed` → `field`）。

#### 7.8 验证查询（validate API）

**查询语句可以变得非常复杂，特别是与不同的分析器和字段映射相结合后，就会有些难度。**

##### 7.8.1 使用 API

**将查询发送到 `_validate_query` 端点，而不是 `_search` 端点**：

```bash
curl -XGET 'localhost:9200/library/_validate/query?pretty' -d @query.json
```

```json
{
	"valid": false,
	"_shards": { "total":1, "successful": 1, "failed":0 }
}
```

要返回更详细的结果，**加 `explain`**：

```bash
curl -XGET 'localhost:9200/library/_validate/query?pretty&explain' --data-binary @query.json
```

> [!tip] `--data-binary` vs `-d`
> **`--data-binary` 可以在发送查询到 ES 时保留换行符**，意味着**行列数都将是完好的，这样更容易发现错误**。**其他情况下 `-d` 更好，因为它更短。**

##### 7.8.2 理解错误信息

```bash
GET /gb/tweet/_validate/query
{
   "query": {
      "tweet" : {
         "match" : "really powerful"
      }
   }
}
```

→ **非法的**（`valid: false`）。加 `explain` 后：

```json
{
  "valid" :     false,
  "_shards" :   { ... },
  "explanations" : [ {
    "index" :   "gb",
    "valid" :   false,
    "error" :   "org.elasticsearch.index.query.QueryParsingException:
                 [gb] No query registered for [tweet]"
  } ]
}
```

> [!note] 错误原因
> **`query` 语句的 `match` 与字段名位置弄反了**——写成了 `"tweet": { "match": ... }`，ES 以为 `tweet` 是一个查询类型，于是报 **"No query registered for [tweet]"**。

##### 7.8.3 理解查询语句（合法语句的 explain）

```bash
GET /_validate/query?explain
{
   "query": {
      "match" : { "tweet" : "really powerful" }
   }
}
```

```json
  "valid" :         true,
  "_shards" :       { ... },
  "explanations" : [ {
    "index" :       "us",
    "valid" :       true,
    "explanation" : "tweet:really tweet:powerful"
  }, {
    "index" :       "gb",
    "valid" :       true,
    "explanation" : "tweet:really tweet:power"
  } ]
}
```

> [!note] 核心考点（本章最佳示例）
> **explanation 会为每一个索引返回一段描述，因为每个索引会有不同的映射关系和分析器。**
> - 索引 **`us`**：拆成 **`really`** 和 **`powerful`**
> - 索引 **`gb`**：拆成 **`really`** 和 **`power`**（**词干提取**）
>
> **这是因为我们在索引 gb 中使用了 `english` 分析器。**
> → 这一条同时验证了：① `match` 会先分析查询串；② 分析器在索引期决定了词表；③ `explain` 是排查"为什么搜不到"的利器。

#### 7.9 查询重写（rewrite）

##### 7.9.1 重写过程示例

假设有查询要找**字母 `s` 开头**的所有文档：

```bash
curl -XGET 'localhost:9200/library/_search?pretty' -d '{
	"query": {
		"prefix": {
			"title": "s",
			"rewrite": "constant_score_boolean"
		}
	}
}'
```

在 **Lucene 级别**的查询，前缀查询被重写成：

```
ConstantScore{title: solr}
```

> [!note] 这是因为 `solr` 是唯一以字母 `s` 开头的词条。
> **这就是查询重写的一切：找到相关的词条，把查询重写为性能更好的查询。**

##### 7.9.2 rewrite 的四种属性

| 方法 | 说明 |
|---|---|
| **`scoring_boolean`** | **把生成的每个词条翻译成布尔查询中的一个 `should` 子句**。**此查询重写方法可能是 CPU 密集型**；**如果查询许多词条，可能超过布尔查询极限，也就是 1024** |
| **`constant_score_boolean`** | **类似上述，但对 CPU 要求较低，因为不需要计算得分**。每个词条的得分通过加权计算，**默认权值是 1**，可通过加权属性设置 |
| **`constant_score_filter`** | **当匹配的文档或词条数量很大时，比上述两个快** |
| **`top_terms_N`** | **把生成的每个词条翻译成布尔查询中的一个 `should` 子句，并保留查询计算所得的分数** |

> [!warning] 核心考点：布尔查询子句上限
> **`scoring_boolean` 有 1024 个子句上限**。所以 `prefix: "s"` 这种可能展开成上万个词条的查询，**必须选 `constant_score_filter` 或 `top_terms_N`**，否则直接报错。

#### 7.10 查询与过滤（Query DSL vs Filter DSL）

##### 7.10.1 语义差异

| | **过滤语句（Filter DSL）** | **查询语句（Query DSL）** |
|---|---|---|
| 提问方式 | **询问每个文档的字段值是否包含着特定值** | **询问每个文档的字段值与特定值的匹配程度如何** |
| 例子 | 是否 `created` 的日期范围在 2013 到 2014？是否 `status` 字段中包含单词 `"published"`？ | 查找与 `full text search` 这个词语**最佳匹配**的文档；查找包含单词 `run`，但也包含 `runs`、`running`、`jog` 或 `sprint` 的文档；同时包含 `quick`、`brown` 和 `fox`——**单词间离得越近，该文档的相关性越高** |
| 输出 | 是/否 | **计算每个文档的相关性，给出 `_score`，并按相关性排序** |
| 适用 | — | **非常适用于一个没有完全配置结果的全文本搜索** |

##### 7.10.2 性能差异

| | 过滤语句 | 查询语句 |
|---|---|---|
| 结果集 | **一个简单的文档列表** | 需计算每个文档的相关性 |
| 内存 | **快速匹配运算并存入内存，每个文档仅需要 1 个字节** | — |
| 缓存 | **这些缓存的过滤结果集与后续请求的结合使用是非常高效的** | **查询结果也不可缓存** |
| 耗时 | 快 | **一般来说查询语句要比过滤语句更耗时** |

> [!note] 原文的公允结论
> **幸亏有了 **倒排索引**，一个只匹配少量文档的简单查询语句在百万级文档中的查询效率会与一条经过缓存的过滤语句旗鼓相当。**
> **但一般情况下，一条经过缓存的过滤查询要远胜一条查询语句的执行效率。**

##### 7.10.3 使用原则（原文金句）

> **[!tip] 原则**
> **使用查询语句做全文本搜索或其他需要进行相关性评分的时候，剩下的全部用过滤语句。**

#### 7.11 最重要的查询过滤语句

##### 7.11.1 term 过滤

**`term` 主要用于精确匹配哪些值**，比如**数字、日期、布尔值或 `not_analyzed` 的字符串（未经分析的文本数据类型）**：

```json
{ "term": { "age":    26           }}
{ "term": { "date":   "2014-09-01" }}
{ "term": { "public": true         }}
{ "term": { "tag":    "full_text"  }}
```

##### 7.11.2 terms 过滤

**`terms` 跟 `term` 有点类似，但 `terms` 允许指定多个匹配条件。如果某个字段指定了多个值，那么文档需要一起去做匹配：**

```json
{
    "terms": {
        "tag": [ "search", "full_text", "nosql" ]
     }
}
```

##### 7.11.3 range 过滤

```json
{
    "range": {
        "age": {
            "gte":  20,
            "lt":   30
        }
    }
}
```

| 操作符 | 含义 |
|---|---|
| `gt` | 大于 |
| `gte` | 大于等于 |
| `lt` | 小于 |
| `lte` | 小于等于 |

##### 7.11.4 exists 和 missing 过滤

**可以用于查找文档中是否包含指定字段或没有某个字段，类似于 SQL 语句中的 `IS_NULL` 条件**：

```json
{
    "exists":   {
        "field":    "title"
    }
}
```

> [!note] 原文提醒
> **这两个过滤只是针对"已经查出一批数据来，但是想区分出某个字段是否存在"的时候使用。**

##### 7.11.5 bool 过滤

**bool 过滤可以用来合并多个过滤条件查询结果的布尔逻辑**，包含以下操作符：

| 操作符 | 语义 |
|---|---|
| **`must`** | 多个查询条件的**完全匹配**，相当于 **`and`** |
| **`must_not`** | 多个查询条件的**相反匹配**，相当于 **`not`** |
| **`should`** | **至少有一个查询条件匹配**，相当于 **`or`** |

这些参数可以分别继承**一个过滤条件或者一个过滤条件的数组**：

```json
{
    "bool": {
        "must":     { "term": { "folder": "inbox" }},
        "must_not": { "term": { "tag":    "spam"  }},
        "should": [
                    { "term": { "starred": true   }},
                    { "term": { "unread":  true   }}
        ]
    }
}
```

#### 7.12 查询语句

##### 7.12.1 match_all 查询

```json
{ "match_all": {} }
```

- **使用 `match_all` 可以查询到所有文档，是没有查询条件下的默认语句。**
- **此查询常用于合并过滤条件。** 比如说你需要检索所有的邮箱——**所有的文档相关性都是相同的，所以得到的 `_score` 为 1**。

##### 7.12.2 match 查询

**`match` 查询是一个标准查询，不管你需要全文本查询还是精确查询基本上都要用到它。**

```json
{
    "match": {
        "tweet": "About Search"
    }
}
```

| 场景 | 行为 |
|---|---|
| ① **全文本字段** | **它会在真正查询之前用分析器先分析一下查询字符** |
| ② **确切值** | 在遇到**数字、日期、布尔值或者 `not_analyzed` 的字符串**时，**它将为你搜索你给定的值**：`{ "match": { "age": 26 }}` / `{ "match": { "date": "2014-09-01" }}` / `{ "match": { "public": true }}` / `{ "match": { "tag": "full_text" }}` |

> [!warning] 易错点（原文强调）
> **做精确匹配搜索时，你最好用过滤语句，因为过滤语句可以缓存数据。**
> **`match` 查询不可以用类似 `"+usid:2 +tweet:search"` 这样的语句。它只能就指定某个确切字段某个确切的值进行搜索**，而你要做的就是**为它指定正确的字段名以避免语法错误**。

##### 7.12.3 multi_match 查询

**`multi_match` 查询允许你在做 `match` 查询的基础上同时搜索多个字段**：

```json
{
    "multi_match": {
        "query":    "full text search",
        "fields":   [ "title", "body" ]
    }
}
```

##### 7.12.4 bool 查询

**`bool` 查询与 `bool` 过滤相似，用于合并多个查询子句。不同的是：`bool` 过滤可以直接给出是否匹配成功，而 `bool` 查询要计算每一个查询子句的 `_score`（相关性分值）。**

| 子句 | 语义 |
|---|---|
| **`must`** | 查询指定文档**一定要被包含** |
| **`must_not`** | 查询指定文档**一定不要被包含** |
| **`should`** | 查询指定文档，**有则可以为文档相关性加分** |

```json
{
    "bool": {
        "must":     { "match": { "title": "how to make millions" }},
        "must_not": { "match": { "tag":   "spam" }},
        "should": [
            { "match": { "tag": "starred" }},
            { "range": { "date": { "gte": "2014-01-01" }}}
        ]
    }
}
```

> [!note] 核心规则
> **如果 `bool` 查询下没有 `must` 子句，那至少应该有一个 `should` 子句。但是如果有 `must` 子句，那么没有 `should` 子句也可以进行查询。**

#### 7.13 查询与过滤条件的合并

- **查询语句和过滤语句可以放在各自的上下文中。** 这些语句既可以包含单条 `query` 语句，也可以包含一条 `filter` 子句。换句话说，**这些语句需要首先创建一个 query 或 filter 的上下文关系**。
- **复合查询语句可以加入其他查询子句，复合过滤语句也可以加入其他过滤子句。**
- **通常情况下，一条查询语句需要过滤语句的辅助，全文本搜索除外。** 所以说，**查询语句可以包含过滤子句，反之亦然**。

##### 7.13.1 带过滤的查询语句

**`search` API 中只能包含 `query` 语句，所以我们需要用 `filtered` 来同时包含 `query` 和 `filter` 子句**：

```json
{
    "filtered": {
        "query":  { "match": { "email": "business opportunity" }},
        "filter": { "term":  { "folder": "inbox" }}
    }
}
```

在外层再加入 `query` 的上下文关系：

```bash
GET /_search
{
    "query": {
        "filtered": {
            "query":  { "match": { "email": "business opportunity" }},
            "filter": { "term": { "folder": "inbox" }}
        }
    }
}
```

##### 7.13.2 单条过滤语句

**在 `query` 上下文中，如果你只需要一条过滤语句，比如在匹配全部邮件的时候，你可以省略 `query` 子句：**

```bash
GET /_search
{
    "query": {
        "filtered": {
            "filter":   { "term": { "folder": "inbox" }}
        }
    }
}
```

> [!note] 核心考点
> **如果一条查询语句没有指定查询范围，那么它默认使用 `match_all` 查询**，所以上面语句的完整形式如下：

```bash
GET /_search
{
    "query": {
        "filtered": {
            "query":    { "match_all": {}},
            "filter":   { "term": { "folder": "inbox" }}
        }
    }
}
```

##### 7.13.3 过滤中的查询语句

有时候你需要在 **`filter` 的上下文中使用一个 `query` 子句**：

```bash
GET /_search
{
    "query": {
        "filtered": {
            "filter":   {
                "bool": {
                    "must":     { "term":  { "folder": "inbox" }},
                    "must_not": {
                        "query": {
                            "match": { "email": "urgent business proposal" }
                        }
                    }
                }
            }
        }
    }
}
```

> [!tip] 原文定位
> **很少用到的"过滤语句中包含查询"，保留这种用法只是为了语法的完整性。只有在过滤中用到全文本匹配的时候才会使用这种结构。**

> [!question] 第 7 章自测
> 1. `post_filter` 与 `filtered` 的执行顺序差异？哪个性能好？哪个影响聚合？
> 2. 为什么优先用 `bool` 过滤器而不是 `and`/`or`/`not`？两个例外是什么？
> 3. `match` vs `term` 的本质区别？对 analyzed 字段用 `term` 查 "Quick" 会怎样？
> 4. `slop` 的定义？`quick fox` 和 `fox quick` 匹配 `quick brown fox` 各需多少 slop？
> 5. `match` 的 `zero_terms_query` 两取值分别什么后果？`operator` 默认值？
> 6. `boosting` 的 `negative_boost` 与 `must_not` 的区别？
> 7. 四种 rewrite 方法各自的代价？布尔查询子句上限是多少？
> 8. "查询 vs 过滤"的性能差异三条？使用原则一句话？
> 9. `_validate/query?explain` 对 `match: "really powerful"` 在 `us` 和 `gb` 索引上分别输出什么？为什么不同？
> 10. `bool` 查询没有 `must` 时必须有什么？

### 第 8 章 排序

> [!abstract] 本章主线
> 默认排序 = **按 `_score` 倒序**；一旦自定义 `sort`，**`_score` 直接变 `null`（不计算了）**。
> 章末落到两个底层机制：**相关性评分 的 TF/IDF 三要素** 与 **fielddata（数据字段）为什么吃内存**。

#### 8.1 相关性排序

**默认情况下，结果集会按照相关性进行排序——相关性越高，排名越靠前。**

##### 8.1.1 排序方式

- 在 ES 的查询结果中，**相关性分值会用 `_score` 字段来给出一个浮点型的数值**，所以**默认情况下结果集以 `_score` 进行倒序排列**。

```bash
GET /_search
{
    "query" : {
        "filtered" : {
            "filter" : { "term" : { "user_id" : 1 }}
        }
    }
}
```

> [!note] 核心考点
> **过滤语句与 `_score` 没有关系**，但是**有隐含的查询条件 `match_all` 为所有的文档的 `_score` 设值为 1**，也就相当于**所有的文档相关性是相同的**。

##### 8.1.2 字段值排序

对结果集按时间排序（**最常见的情形**：将最新的文档排列靠前），使用 **`sort`** 参数：

```bash
GET /_search
{
    "query" : {
        "filtered" : {
            "filter" : { "term" : { "user_id" : 1 }}
        }
    },
    "sort": { "date": { "order": "desc" }}
}
```

```json
"hits" : {
    "total" :           6,
    "max_score" :       null, 		 // _score 字段没有经过计算，因为它没有用作排序。
    "hits" : [ {
        "_index" :      "us",
        "_type" :       "tweet",
        "_id" :         "14",
        "_score" :      null,  		//  _score 字段没有经过计算，因为它没有用作排序。
        "_source" :     {
             "date":    "2014-09-24",
             ...
        },
        "sort" :        [ 1411516800000 ]  		// date 字段被转为毫秒当作排序依据。
    },
    ...
}
```

| 不同点 | 说明 |
|---|---|
| ① **新增 `sort` 字段** | 每个结果中增加了一个 `sort` 字段，**所包含的值是用来排序的**。例中 `date` 字段**在内部被转为毫秒**：长整型 **`1411516800000`** 等同于日期字符串 **`2014-09-24 00:00:00 UTC`** |
| ② **`_score` 和 `max_score` 都为 `null`** | **计算 `_score` 是比较消耗性能的，而且通常主要用作排序——我们不用相关性进行排序的时候，就不需要统计其相关性** |

> [!warning] 易错点
> 想强制计算相关性，设置 **`track_scores` 为 `true`**。（见 3.13 参数表）

##### 8.1.3 默认排序（缩写）

作为缩写，**你可以只指定要排序的字段名称**：

```json
"sort": "number_of_children"
```

> [!note] 核心考点
> **字段值默认以顺序（asc）排列，而 `_score` 默认以倒序（desc）排列。**

##### 8.1.4 多级排序

合并一个查询语句，展示所有匹配结果，**第一排序是 `date`，第二排序是 `_score`**：

```bash
GET /_search
{
    "query" : {
        "filtered" : {
            "query":   { "match": { "tweet": "manage text search" }},
            "filter" : { "term" : { "user_id" : 2 }}
        }
    },
    "sort": [
        { "date":   { "order": "desc" }},
        { "_score": { "order": "desc" }}
    ]
}
```

- **结果集会先用第一排序字段来排序，当第一字段排序的值相同时，再用第二字段对第一排序值相同的文档进行排序，以此类推。**

##### 8.1.5 字符串参数排序

**字符查询也支持自定义排序**，在查询字符串使用 `sort` 参数即可：

```bash
GET /_search?sort=date:desc&sort=_score&q=search
```

##### 8.1.6 为多值字段排序

- **在为一个字段的多个值进行排序的时候，其实这些值本来是没有固定的排序的——一个拥有多值的字段就是一个集合，你准备以哪一个作为排序依据呢？**
- **对于数字和日期，你可以从多个值中取出一个来进行排序**，可以使用 **`min`、`max`、`avg` 或 `sum`** 这些模式：

```json
"sort": {
    "dates": {
        "order": "asc",
        "mode":  "min"
    }
}
```

##### 8.1.7 指定缺少排序字段的文档的行为

当有些与查询匹配的文档**没有要排序的字段**时会怎样？

**默认情况下：没有给定字段的文档，如果是升序排，则出现在第一个；如果是降序排，则出现在最后一个。**

```json
{
	"query": { "match_all": {} },
	"sort": {
		{"section": {"order": "asc", "missing": "_last"}}
	}
}
```

| `missing` 取值 | 效果 |
|---|---|
| **`_last`** | ES 将**把缺乏给定字段的文档放在结果列表的底部** |
| **`_first`** | **放置在顶部** |

> [!warning] 原文笔误标注
> 上例 `"sort": { {"section": ...} }` 中 `sort` 的值写成了一个**对象里直接套对象**（缺 key），JSON 不合法。正确写法应为 `"sort": [ { "section": { "order": "asc", "missing": "_last" } } ]`（数组）或 `"sort": { "section": {...} }`。

#### 8.2 多值字段字符串排序

##### 8.2.1 问题：analyzed 字符串 = 多值字段

- **analyzed 字符串字段同时也是多值字段，在这些字段上排序往往得不到你想要的值。**
- 例如分析一个字符串 `"fine old art"`，**它最终会得到三个值**。如果想**按照第一个词首字母排序，第一个单词相同再用第二个词首字母排序，以此类推**——**可惜 ES 在进行排序时是得不到这些信息的**。

> [!note] 核心结论
> **为了使一个 string 字段可以进行排序，它必须只包含一个词：即完整的 `not_analyzed` 字符串。**

##### 8.2.2 解法：多字段（fields）——一个字段两种用途

原映射：

```json
"tweet": {
    "type":     "string",
    "analyzer": "english"
}
```

改变后的**多值字段 mapping**：

```json
"tweet": {                    // tweet 字段用于全文本的 analyzed 索引方式不变。
    "type":     "string",
    "analyzer": "english",
    "fields": {
        "raw": {             // 新增的 tweet.raw 子字段索引方式是 not_analyzed。
            "type":  "string",
            "index": "not_analyzed"
        }
    }
}
```

**在给数据重建索引后，我们既可以使用 `tweet` 字段进行全文本搜索，也可以用 `tweet.raw` 字段进行排序**：

```bash
GET /_search
{
    "query": { "match": { "tweet": "elasticsearch" }},
    "sort": "tweet.raw"
}
```

> [!warning] 性能红线
> **对 analyzed 字段进行强制排序会消耗大量内存**（因为要把所有分词加载进 fielddata，见 8.4）。

> [!tip] 现代写法
> ES 5+ 的动态映射**默认就给每个 `text` 字段生成一个 `.keyword` 子字段**（`ignore_above: 256`），所以现代可以直接 `sort: "tweet.keyword"`，不用手工配 `raw`。

##### 8.2.3 动态条件（脚本排序）

**使用脚本可以控制排序时进行的比较**，通过告诉 ES 如何计算应用于排序的值来达到目的。假设**用 `tags` 字段的第一个值来排序**：

```json
{
	"query": { "match_all": {} },
	"sort": {
		"_script": {
			"script": "doc['tags'].values.length >0" ? doc['tags'].values[0] : '\u9999'",
			"type": "string",
			"order", "asc"
		}
	}
}
```

> [!note] 思路：**把不存在的值替换成一个 Unicode 字符（`\u9999`），并且位于列表的底部。**

> [!warning] 原文笔误标注
> 上例有**两处语法问题**：① `"script"` 的引号位置错误——`"doc['tags'].values.length >0" ? ...` 里三元表达式被拆到了字符串外面；② `"order", "asc"` 用了**逗号而非冒号**。正确应为 `"script": "doc['tags'].values.length > 0 ? doc['tags'].values[0] : '\u9999'", "order": "asc"`。

#### 8.3 相关性简介

##### 8.3.1 `_score` 的来源

- **查询语句会为每个文档添加一个 `_score` 字段。评分的计算方式取决于不同的查询类型——不同的查询语句用于不同的目的**：
  - **`fuzzy` 查询会计算与关键词的拼写相似程度**
  - **`terms` 查询会计算找到的内容与关键词组成部分匹配的百分比**
  - **一般意义上我们说的全文本搜索是指计算内容与关键词的类似程度**

##### 8.3.2 ES 的相似度算法：TF/IDF

**ES 的相似度算法被定义为 **TF/IDF**，即检索词频率/反向文档频率**，包括：

| 要素 | 定义 | 直觉 |
|---|---|---|
| **① 检索词频率（TF）** | **检索词在该字段出现的频率？出现频率越高，相关性也越高。** | **字段中出现过 5 次要比只出现过 1 次的相关性高** |
| **② 反向文档频率（IDF）** | **每个检索词在索引中出现的频率？频率越高，相关性越低。** | **检索词出现在多数文档中会比出现在少数文档中的权重更低**，即**检验一个检索词在文档中的普遍重要性** |
| **③ 字段长度准则（fieldNorm）** | **字段的长度是多少？长度越长，相关性越低。** | **检索词出现在一个短的 `title` 要比同样的词出现在一个长的 `content` 字段（权重更高）** |
| ④ 非全文场景 | **相关性并不只是全文本检索的专利。也适用于 yes\|no 的子句——匹配的子句越多，相关性评分越高。** | — |
| ⑤ 复合查询 | **如果多条查询子句被合并为一条复合查询语句（比如 `bool` 查询），则每个查询子句计算得出的评分会被合并到总的相关性评分中。** | — |

> [!warning] 原文句子未完
> 原文 ③ 的最后一句写作"检索词出现在一个短的 title 要比同样的词出现在一个长的 content 字段。"——句子**缺少谓语/结论部分**。按 TF/IDF 语义应为"**……相关性更高/权重更高**"。此处如实标注原文缺字。

##### 8.3.3 理解评分标准（explain）

**在每个查询语句中都有一个 `explain` 参数，将 `explain` 设为 `true` 就可以得到更详细的信息**：

```bash
GET /_search?explain 	// explain 参数可以让返回结果添加一个 _score 评分的得来依据。
{
   "query"   : { "match" : { "tweet" : "honeymoon" }}
}
```

普通查询返回的元数据：

```json
{
    "_index" :      "us",
    "_type" :       "tweet",
    "_id" :         "12",
    "_score" :      0.076713204,
    "_source" :     { ... trimmed ... },
}
```

**加入的"来自哪个节点哪个分片"的信息**：

```json
"_shard" :      1,
"_node" :       "mzIVYCsqSWCG_M_ZffSs9Q",
```

> [!note] 核心考点（极其重要）
> **这对我们是比较有帮助的，因为词频率和文档频率是在每个分片中计算出来的，而不是每个索引中。**
> → **分片数不同 → IDF 不同 → 同一个查询的 `_score` 不同**。这就是为什么**用小分片数测试环境调出来的分数，到生产大集群上会对不上**。

**`_explanation` 结构**：

```json
"_explanation": {     // honeymoon 相关性评分计算的总结
   "description": "weight(tweet:honeymoon in 0)
                  [PerFieldSimilarity], result of:",
   "value":       0.076713204,
   "details": [
      {
         "description": "fieldWeight in 0, product of:",
         "value":       0.076713204,
         "details": [
            {     // 检索词频率
               "description": "tf(freq=1.0), with freq of:",
               "value":       1,
               "details": [
                  { "description": "termFreq=1.0", "value": 1 }
               ]
            },
            {  // 反向文档频率
               "description": "idf(docFreq=1, maxDocs=1)",
               "value":       0.30685282
            },
            { // 字段长度准则
               "description": "fieldNorm(doc=0)",
               "value":        0.25,
            }
         ]
      }
   ]
}
```

| 组成部分 | 本例值 | 含义 |
|---|---|---|
| **检索词频率 TF** | `termFreq = 1.0` | 检索词 `honeymoon` 在 `tweet` 字段中的**出现次数** |
| **反向文档频率 IDF** | `idf(docFreq=1, maxDocs=1) = 0.30685282` | 检索词 `honeymoon` 在 `tweet` 字段**在当前文档出现次数与索引中其他文档的出现总数的比率** |
| **字段长度准则 fieldNorm** | `fieldNorm(doc=0) = 0.25` | 文档中 `tweet` 字段内容的长度——**内容越长（分值越低）** |

> [!warning] 生产红线（原文原话）
> **输出 explain 结果代价是十分昂贵的，它只能用作调试工具——千万不要用于生产环境。**

##### 8.3.4 Explain API

**当 explain 选项加到某一文档上时，它会告诉你为何这个文档会被匹配，以及一个文档为何没有被匹配。**

请求路径为 **`/index/type/id/_explain`**：

```bash
GET /us/tweet/12/_explain
{
   "query" : {
      "filtered" : {
         "filter" : { "term" :  { "user_id" : 2           }},
         "query" :  { "match" : { "tweet" :   "honeymoon" }}
      }
   }
}
```

```json
"failure to match filter: cache(user_id:[2 TO 2])"
```

> [!note] 解读：**我们的 `user_id` 过滤子句使该文档不能匹配到。**
> → `_explain` 是排查"这条数据为什么搜不到/为什么被搜到"的**单点诊断工具**，比整体 `explain` 更聚焦。

#### 8.4 数据字段（fielddata）

##### 8.4.1 为什么需要 fielddata

- **当你对一个字段进行排序时，ES 需要进入每个匹配到的文档得到相关的值。**倒排索引** 在用于搜索时是非常卓越的，但却不是理想的排序结构：当排序的时候，我们需要遍历文档中所有的值，我们需要做反倒序排列操作。**
- **为了提高排序效率，ES 会将所有字段的值加载到内存中，这就叫做"数据字段"（fielddata）。**
- **将所有字段数据加载到内存中是因为从硬盘反向倒排索引是非常缓慢的。**

##### 8.4.2 fielddata 的四大应用场景

| 场景 |
|---|
| ① **对一个字段进行排序** |
| ② **对一个字段进行 聚合** |
| ③ **某些过滤，比如地理位置过滤** |
| ④ **某些与字段相关的脚本计算** |

> [!warning] 运维要点
> fielddata 默认**常驻 JVM 堆且不受 GC 有效管理** → 高基数字段（如 user_id）上做聚合/排序**极易 OOM**。
> 现代 ES 的解法：**`doc_values`（见 6.8）默认开启，写在磁盘上**，排序/聚合优先走 doc_values；**`text` 字段的 fielddata 默认是关闭的**，需要显式开启（这也是 8.2.2 那条"对 analyzed 字段排序耗内存"的根因）。

> [!question] 第 8 章自测
> 1. 自定义 `sort` 后 `_score` 变成什么？如何强制计算？
> 2. 字段值默认升序还是降序？`_score` 呢？
> 3. 多值字段排序的 4 种 mode？缺字段文档的 `missing` 两取值？
> 4. 为什么 analyzed 字符串不能直接排序？标准解法是什么？
> 5. TF/IDF 三要素及其直觉（各举一例）？
> 6. 为什么不同分片数会导致 `_score` 不同？
> 7. `_search?explain=true` 与 `/index/type/id/_explain` 的区别？
> 8. fielddata 是什么？四个使用场景？现代 ES 用什么替代它？

### 第 9 章 分布式搜索的执行方式

> [!abstract] 本章主线
> **单个文档的 CRUD 能精确定位分片；搜索不能——它必须广播。** 因此搜索被拆成两阶段：**查询阶段（query phase）→ 取回阶段（fetch phase）**，合称 **query then fetch**。
> 章末给出五个搜索选项（`preference`、`timeout`、`routing`、`search_type`、搜索分片 API）和**深分页的官方解法：scroll + scan**。

#### 9.1 为什么搜索比 CRUD 复杂

| | CRUD | 搜索 |
|---|---|---|
| 定位 | **一个 CRUD 操作只处理一个单独的文档。文档的唯一性由 `_index`、`_type` 和 routing-value（通常默认是该文档的 `_id`）的组合来确定** → **可以准确知道集群中的哪个分片持有这个文档** | **由于不知道哪个文档会匹配查询（文档可能存放在集群中的任意分片上），所以搜索需要一个更复杂的模型** |
| 执行 | 单分片 | **一个搜索不得不通过查询每一个我们感兴趣的索引的分片副本，来看是否含有任何匹配的文档** |

- **但是，找到所有匹配的文档只完成了这件事的一半。在 search API 返回一页结果前，来自多个分片的结果必须被组合放到一个有序列表中。**
- **因此，搜索的执行过程分两个阶段，称为查询然后取回（query then fetch）。**

#### 9.2 查询阶段

> [!info] 建议复习原书图表：分布式搜索查询阶段
> 一句话概括：客户端请求打到 `Node 3`，`Node 3` 向 `NODE 1 / Node2 / Node 3` 上的**所有分片副本**广播查询，各分片各自建优先队列再回传；核心结论是**查询阶段不传文档内容，只传 `docID + 排序值`**，所以跨节点传输量很小。

##### 9.2.1 优先队列（priority queue）

- 在**初始化查询阶段（query phase）**，**查询被向索引中的每个分片副本（原本或副本）广播**。**每个分片在本地执行搜索并且建立了匹配 document 的优先队列。**
- **优先队列只是一个存有前 n 个（top-n）匹配 document 的有序列表。这个优先队列的大小由分页参数 `from` 和 `size` 决定。**

```bash
GET /_search
{
    "from": 90,
    "size": 10
}
```

→ 例中要求优先队列**能够容纳 100 个 document**（`from + size = 90 + 10`）。

##### 9.2.2 查询阶段的三步

1. **客户端发送一个 search 请求给 Node 3，Node 3 创建了一个长度为 `from + size` 的空优先级队列。**
2. **Node 3 转发这个搜索请求到索引中每个分片的原本或副本（广播请求）。每个分片在本地执行这个查询并且将结果放到一个大小为 `from + size` 的有序本地优先队列里去。**
3. **每个分片返回 document 的 ID 和它优先队列里的所有 document 的排序值给协调节点 Node 3。返回一个轻量级的结果列表给协调节点——只包含 document ID 值和排序需要用到的值（例如 `_score`）。Node 3 把这些值合并到自己的优先队列里产生全局排序结果。**

> [!note] 核心考点：协调节点（coordinating node）
> **当一个搜索请求被发送到一个节点 Node，这个节点就变成了协调节点。这个节点的工作是向所有相关的分片广播搜索请求并且把它们的响应整合成一个全局的有序结果集，这个结果集会被返回给客户端。**

- **一个索引可以由一个或多个原始分片组成**，所以对单个索引的搜索也需要组合多个分片的结果。**对于多（multiple）或全部（all）索引的搜索的工作机制和这完全一致——仅仅是多了一些分片而已。**

#### 9.3 取回阶段

> [!info] 建议复习原书图表：分布式搜索取回阶段
> 一句话概括：协调节点只向"**持有需要返回的那批文档**"的分片发 `GET`（不再广播），分片加载 `_source` 并按需丰富（高亮）后再回传；核心结论是**取回阶段只涉及 `size` 个文档所在的分片，所以比查询阶段便宜得多**。

**查询阶段辨别出哪些满足搜索请求的 document，但我们仍然需要取回那些 document 本身。**

**分发（取回）阶段由以下步骤构成**：

1. **协调节点辨别出哪个 document 需要取回，并且向相关分片发出 GET 请求。**
2. **每个分片加载 document 并且根据需要丰富（enrich）它们，然后再将 document 返回协调节点。**
3. **一旦所有的 document 都被取回，协调节点会将结果返回给客户端。**

- **协调节点为每个持有相关 document 的分片建立多点 get 请求，然后发送请求到处理查询阶段的分片副本。**
- **分片加载 document 主体——`_source` field。如果需要，还会根据元数据丰富结果和高亮搜索片断。一旦协调节点收到所有结果，会将它们汇集到单一的回答响应里，这个响应将会返回给客户端。**

##### 9.3.1 深分页

- **查询然后取回过程虽然支持通过使用 `from` 和 `size` 参数进行分页，但是要在有限范围内。**
- **每个分片必须构造一个长度为 `from + size` 的优先队列，所有这些都要传回协调节点。这意味着协调节点要通过对 `分片数量 × (from + size)` 个 document 进行排序来找到正确的 `size` 个 document。**

| 原文给出的可行性边界 | |
|---|---|
| **可行** | **对 10,000 到 50,000 条结果（1,000 到 5,000 页）深分页是可行的**（取决于 document 的数量、分片的数量以及所使用的硬件） |
| **不可行** | **对于足够大的 `from` 值，排序过程将会变得非常繁重** |
| 现实 | **"深分页者"也是很少的一部分人。一般人会在翻了两三页后就停止翻页，并会更改搜索标准。** |

> [!warning] 官方解法
> **如果你确实需要从集群里获取大量 documents，你可以通过设置搜索类型 `scan` 禁用排序，来高效地做这件事**（见 9.5）。

#### 9.4 搜索选项

##### 9.4.1 preference（偏好）

`preference` 参数**允许你控制在哪些分片上执行查询**。

**① 解决"结果震荡（bouncing results）"**：

> 场景：**你正在按照 `timestamp` 字段对结果排序，并且有两个 document 有相同的 timestamp。由于搜索请求是在所有有效的分片副本间轮询的，这两个 document 可能在原始分片里是一种顺序，在副本分片里是另一种顺序。**
> **这就是被称为结果震荡（bouncing results）的问题：用户每次刷新页面，结果顺序会发生变化。**
> **避免这个问题的方法是对于同一个用户总是使用同一个分片**——方法是**使用一个随机字符串（例如用户的会话 ID session ID）来设置 `preference` 参数**。

**② preference 取值表（必背）**：

| 值 | 说明 |
|---|---|
| **`_primary`** | **只在主分片上执行搜索，不使用副本。当想使用索引中最近更新的、还没有复制到副本中的信息时，这个很有用** |
| **`_primary_first`** | 如果主分片可用，只在主分片上执行搜索，**否则才在其他分片上执行** |
| **`_local`** | **在可能的情况下，只在发送请求的节点上的可用分片上执行搜索** |
| **`_only_node:node_id`** | **只在提供标识符的节点上执行搜索** |
| **`_prefer_node:node_id`** | ES **将尝试**在提供标识符的节点上执行搜索。**如果该节点不可用，则使用其他的可用节点** |
| **`_shards:1,2`** | **在提供标识符的分片上执行操作（分片 1 和分片 2）。`_shards` 参数可以和其他首选项合并，但 `_shards` 标识符必须在前面**，例如 `_shards:1,2;local` |
| **自定义值** | **可以传入任何自定义字符串值。具有相同（值）的请求将在相同的分片上执行** |

```bash
curl -XGET 'localhost:9200/library/_search?preference=_local' -d '....'
```

> [!note] 默认行为
> **默认，ES 使用的分片和副本既包含已经发送过请求的可用节点，又包括集群中的其他节点。在大多数情况下，默认行为是最佳的查询首选方法。**

##### 9.4.2 搜索分片 API

**此 API 允许检查将执行查询的分片**，在 **`_search_shards`** REST 端点执行：

```bash
curl -XGET 'localhost:9200/library/_search_shards?preference=_local' -d '{"query": "match_all": {}}'
```

```json
{
	"nodes": {
		"N0iP_bH3QriX4NpqsqSUAg": {
			"name": "Oracle",
			"transport_address": "inet[/192.168.1.19:3000]"
		}
	},	
	"shards":[[{
		"state":"STARTED",
		"primary": true,
		"node": N0iP_bH3QriX4NpqsqSUAg,
		"relocating_node": null,
		"shard":0,
		"index": "libarary"
	  }], ...
	]
}
```

> [!warning] 原文笔误标注
> ① 请求体 `{"query": "match_all": {}}` **结构不合法**，正确应为 `{"query": {"match_all": {}}}`。
> ② 响应中 `"index": "libarary"` 拼写错误，应为 **`library`**。
> ③ `"node": N0iP_bH3QriX4NpqsqSUAg` 的**值未加引号**，JSON 不合法。
> 以上均为原文/语料问题，如实标注。

##### 9.4.3 timeout

- **协调节点会等待接收所有分片的回答。如果有一个节点遇到问题，它会拖慢整个搜索请求。**
- **`timeout` 参数告诉协调节点最多等待多久，就可以放弃等待而将已有结果返回。返回部分结果总比什么都没有好。**
- **搜索请求的返回将会指出这个搜索是否超时，以及有多少分片成功答复了**：

```json
    "timed_out":     true,  // 搜索请求超时。
    "_shards": {
       "total":      5,
       "successful": 4,
       "failed":     1     // 五个分片中有一个没在超时时间内答复。
    },
```

##### 9.4.4 routing

- **建立索引时提供一个自定义的 `routing` 参数来保证所有相关的 document（如属于单个用户的 document）被存放在一个单独的分片中。**
- **在搜索时，你可以指定一个或多个 routing 值来限制只搜索那些分片，而不是搜索 index 里的全部分片**：

```bash
GET /_search?routing=user_1,user2
```

##### 9.4.5 search_type

**ES 允许通过指定搜索类型来选择查询在内部如何处理。不同的搜索类型适合不同的情况。**

| 搜索类型 | 说明 |
|---|---|
| **`query_then_fetch`（默认）** | 第一步**执行查询得到对文档进行排序和分级所需信息**（这一步在所有分片上执行），然后**只在相关分片上查询文档的实际内容**。**不同于 `query_and_fetch`，此查询类型返回结果的最大数量等于 `size` 参数的值** |
| **`query_and_fetch`** | **这通常是最快也是最简单的搜索类型实现。查询在所有分片上并行执行（任意一个主分片只查询一个副本），所有分片返回等于 `size` 值的结果数。返回文档的最大数量等于 `size` 的值乘以分片的数量** |
| **`dfs_query_and_fetch`** | 和 `query_and_fetch` 类似，但**相比它包含一个额外阶段：在初始查询中执行分布式词频的计算，以得到返回文件的更精确的得分**，从而让查询结果更相关 |
| **`dfs_query_then_fetch`** | 和 `query_then_fetch` 类似，**但多了一个额外阶段，类似上一个** |
| **`count`** | **这是一个特殊的搜索，只返回匹配查询的文档数。不关心文档本身** |
| **`scan`** | **只有在要让查询返回大量结果时才使用。和 scroll API 连在一起使用，可以高效地取回巨大数量的结果。它是通过禁用排序来实现的** |

```bash
curl -XGET 'localhost:9200/library/book/_search?pretty=true&search_type=query_and_fetch' -d ...
```

> [!note] 核心考点：`query_and_fetch` 的结果数陷阱
> `query_and_fetch` **返回的文档最大数量 = `size` × 分片数量**——因为每个分片都返回 `size` 条且没有统一的全局排序裁剪。
> 而 `query_then_fetch` **返回的最大数量 = `size`**。这就是为什么默认是 `query_then_fetch`。

#### 9.5 扫描和滚屏（scan and scroll）

**`scan`（扫描）搜索类型是和 `scroll`（滚屏）API 一起使用，来从 ES 里高效地取回巨大数量的结果而不需要付出深分页的代价。**

##### 9.5.1 scroll（滚屏）

- **一个滚屏搜索允许我们做一个初始阶段搜索并且持续批量从 ES 里拉取结果直到没有结果剩下。这有点像传统数据库里的 cursor（游标）。**
- **滚屏搜索会及时制作快照。这个快照不会包含任何在初始阶段搜索请求后对 index 做的修改。**
- 实现：**它通过将旧的数据文件保存在手边，所以可以保护 index 的样子看起来像搜索开始时的样子。**

> [!warning] 易错点：快照的代价
> 快照 = **旧的数据文件不能被 **段合并** 回收** → **滚屏期间磁盘会持续占用**。所以 **`scroll` 存活时间要设得尽可能短**，用完了还要显式清理（`DELETE /_search/scroll`）。

##### 9.5.2 scan（扫描）

- **深度分页代价最高的部分是对结果的全局排序，但如果禁用排序，就能以很低的代价获得全部返回结果。**
- **扫描模式让 ES 不排序，只要分片里还有结果可以返回，就返回一批结果。**

##### 9.5.3 scan-and-scroll 实操

**第一步**：发起搜索请求，`search_type=scan` + `scroll` 参数（告诉 ES 滚屏应持续多长时间）：

```bash
GET /old_index/_search?search_type=scan&scroll=1m // 保持滚屏开启1分钟。
{
    "query": { "match_all": {}},
    "size":  1000
}
```

- **这个请求的应答没有包含任何命中的结果，但是包含了一个 Base-64 编码的 `_scroll_id`（滚屏 id）字符串。**

**第二步**：把 `_scroll_id` 传给 `_search/scroll` 末端来获取第一批结果：

```bash
GET /_search/scroll?scroll=1m      // 保持滚屏开启另一分钟
c2Nhbjs1OzExODpRNV9aY1VyUVM4U0NMd2pjWlJ3YWlBOzExOTpRNV9aY1VyUVM4U0
NMd2pjWlJ3YWlBOzExNjpRNV9aY1VyUVM4U0NMd2pjWlJ3YWlBOzExNzpRNV9aY1Vy
UVM4U0NMd2pjWlJ3YWlBOzEyMDpRNV9aY1VyUVM4U0NMd2pjWlJ3YWlBOzE7dG90YW
xfaGl0czoxOw==  // _scroll_id 可以在body或者URL里传递，也可以被当做查询参数传递。
```

| 要点 | 说明 |
|---|---|
| **必须再次指定 `?scroll=1m`** | **滚屏的终止时间会在我们每次执行滚屏请求时刷新**，所以它**只需要给我们足够的时间来处理当前批次的结果**，而不是处理所有匹配查询的 document |
| **批次大小** | 虽然指定了 `size: 1000`，但**获得了更多的 document**——**当扫描时，`size` 被应用到每一个分片上**，所以**每个批次最多会获得 `size × number_of_primary_shards`（size × 主分片数）个 document** |
| **`_scroll_id` 会变** | **滚屏请求也会返回一个新的 `_scroll_id`。每次做下一个滚屏请求时，必须传递前一次请求返回的 `_scroll_id`。** |
| 结束条件 | **如果没有更多的命中结果返回，就处理完了所有的命中匹配的 document** |

> [!warning] 已废弃
> **`search_type=scan` 在 ES 2.1 被废弃、5.0 移除**。现代等价做法是 **`scroll` + `sort: ["_doc"]`**（按 `_doc` 排序即"不排序"），或更推荐的 **`search_after` + PIT（point in time）**。

> [!question] 第 9 章自测
> 1. query then fetch 两阶段各自做什么？查询阶段传的是什么（不是什么）？
> 2. 优先队列大小由什么决定？`from=90&size=10` 时各分片要建多大的队列？
> 3. 协调节点是什么？它的两项职责？
> 4. 什么是结果震荡？怎么解决？
> 5. `preference` 的 7 种取值及含义（`_primary` / `_primary_first` / `_local` / `_only_node` / `_prefer_node` / `_shards` / 自定义值）？
> 6. `query_and_fetch` 与 `query_then_fetch` 在返回文档数量上的差别？
> 7. `dfs_*` 两种类型多出来的阶段在算什么？
> 8. scroll 的"快照"是怎么实现的？代价是什么？scan 模式下每批最多返回多少条？

### 第 10 章 索引管理

> [!abstract] 本章主线
> 从"建一个索引"开始，一路铺到"如何在**零停机**前提下重建索引"。
> 全章骨架：**创建/删除 → 索引设置 → 分析器配置 → 映射与根对象 → 元数据字段（`_id`/`_source`/`_all`/`_ttl`…）→ 动态映射与动态模板 → 重新索引 → 别名零停机**。
> 章末的"补充"部分（沿用原书 4.1~4.5 编号）讲 **nested 与 parent-child** 两类非扁平数据建模。

#### 10.1 引子：为什么要手动创建索引

> [!info] 说明
> 本节内容与 6.1.1 高度重复（语料如此），此处保留以保持章节完整，并补充一个不同点。

| 要点 | 说明 |
|---|---|
| ES 无模式 | **尽管 ES 是一个无模式的搜索引擎，可以即时算出数据结构，但我们认为由自己控制并定义结构是更好的方法** |
| 何时手动创建 | 在许多情况下，比如**额外设置时、设置索引结构或分片数目** |
| 关闭自动创建 | 在 `elasticsearch.yml` 中添加 **`action.auto_create_index: false`** |
| 模式匹配 | **`action.auto_create_index: -an*, +a*, -*`** → **允许自动创建以 `a` 开头的索引，但以 `an` 开头的索引则不允许，其他索引必须手动创建** |

#### 10.2 创建与删除

##### 10.2.1 创建索引

- **简单地通过添加一个文档的方式创建了一个索引**，这个索引**使用默认设置，新的属性通过动态映射添加到分类中**。
- 现在需要更多控制：**确保索引被创建在适当数量的分片上，在索引数据之前设置好分析器和类型映射。**

```bash
PUT /my_index
{
    "settings": { ... any settings ... },
    "mappings": {
        "type_one": { ... any mappings ... },
        "type_two": { ... any mappings ... },
        ...
}
```

> [!warning] 原文笔误标注
> 上例 JSON **缺少收尾的 `}` 与 `"` 配对**（`"..."` 后直接跟了 `}`）。正确结构应为 `{"settings": {...}, "mappings": {...}}`。

##### 10.2.2 删除索引

```bash
DELETE /my_index

# 删除多个索引
DELETE /index_one,index_two
DELETE /index_*

# 甚至可以删除所有索引
DELETE /_all
```

> [!warning] 生产红线
> `DELETE /_all` 和 `DELETE /index_*` 是**最危险的两条命令**。务必在 `elasticsearch.yml` 里加 **`action.destructive_requires_name: true`** 来禁用通配符/全量删除。

#### 10.3 索引设置

- **可以通过很多种方式来自定义索引行为，但是 ES 提供了优化好的默认配置。除非你明白这些配置的行为和为什么要这么做，请不要修改这些配置。**

**两个最重要的设置**：

| 设置 | 说明 | 默认值 | 能否修改 |
|---|---|---|---|
| **`number_of_shards`** | 定义一个索引的**主分片个数** | **5** | **索引创建后不能修改** |
| **`number_of_replicas`** | **每个主分片的复制分片个数** | **1** | **可以随时在活跃的索引上修改** |

创建只有一个主分片、没有复制分片的小索引：

```bash
PUT /my_temp_index
{
    "settings": {
        "number_of_shards" :   1,
        "number_of_replicas" : 0
    }
}
```

用 **update-index-settings API** 动态修改复制分片个数：

```bash
PUT /my_temp_index/_settings
{
    "number_of_replicas": 1
}
```

#### 10.4 配置分析器

- **重要的索引设置是 `analysis` 部分，用来配置已存在的分析器或创建自定义分析器来定制化你的索引。**

##### 10.4.1 standard 分析器（默认）的四件套

**`standard` 分析器是用于全文字段的默认分析器，对于大部分西方语系来说是一个不错的选择。** 它考虑了以下几点：

| 顺序 | 组件 | 行为 |
|---|---|---|
| ① | **standard 分词器** | **在词层级上分割输入的文本** |
| ② | **standard 表征过滤器** | 被设计用来**整理分词器触发的所有表征**（**但是目前什么都没做**） |
| ③ | **lowercase 表征过滤器** | **将所有表征转换为小写** |
| ④ | **stop 表征过滤器** | **删除所有可能会造成搜索歧义的停用词**，如 `a`、`the`、`and`、`is` |

> [!warning] 核心考点：停用词默认关闭
> **默认情况下，停用词过滤器是被禁用的。** 如需启用它，你可以通过**创建一个基于 standard 分析器的自定义分析器，并且设置 `stopwords` 参数**。可以**提供一个停用词列表，或者使用一个特定语言的预定停用词列表**。

##### 10.4.2 示例：es_std（西班牙语停用词）

```bash
PUT /spanish_docs
{
    "settings": {
        "analysis": {
            "analyzer": {
                "es_std": {
                    "type":      "standard",
                    "stopwords": "_spanish_"
                }
            }
        }
    }
}
```

> [!note] 作用域
> **`es_std` 分析器不是全局的，它仅仅存在于我们定义的 `spanish_docs` 索引中。**
> → 所以测试它**必须使用特定的索引名**：`GET /spanish_docs/_analyze?analyzer=es_std`

```bash
GET /spanish_docs/_analyze?analyzer=es_std
El veloz zorro marrón
```

```json
{
  "tokens" : [
    { "token" :    "veloz",   "position" : 2 },
    { "token" :    "zorro",   "position" : 3 },
    { "token" :    "marrón",  "position" : 4 }
  ]
}
```

- **下面简化的结果中显示停用词 `El` 被正确地删除了。**
- 注意 `position` 从 **2** 开始（因为被删掉的 `El` 占了 position 1）。

#### 10.5 自定义分析器

**可以通过在配置文件中组合字符过滤器、分词器和表征过滤器，来满足特定数据的需求。**

##### 10.5.1 字符过滤器

- **字符过滤器是让字符串在被分词前变得更加"整洁"。**
- 例如文本是 HTML 格式，可能包含不想被索引的 HTML 标签（如 `<p>` 或 `<div>`）。**可以使用 `html_strip` 字符过滤器来删除所有的 HTML 标签，并且将 HTML 实体转换成对应的 Unicode 字符**，**比如将 `&Aacute;` 转成 `Á`**。
- **一个分析器可能包含零到多个字符过滤器。**

##### 10.5.2 分词器

- **一个分析器必须包含一个分词器。** 分词器**将字符串分割成单独的词（terms）或表征（tokens）**。
- `standard` 分析器使用 **standard 分词器**将字符串分割成单独的字词，**删除大部分标点符号**，但是现存的其他分词器会有不同的行为特征。

| 分词器 | 行为 |
|---|---|
| **`keyword` 分词器** | **输出和它接收到的相同的字符串，不做任何分词处理** |
| **`whitespace` 分词器** | **只通过空格来分割文本** |
| **`pattern` 分词器** | **可以通过正则表达式来分割文本** |

##### 10.5.3 表征过滤器

- **分词结果的表征流会根据各自的情况，传递给特定的表征过滤器。**
- **表征过滤器可能修改、添加或删除表征。**

| 表征过滤器 | 作用 |
|---|---|
| `lowercase` | 转小写 |
| `stop` | 去停用词 |
| **`stemmer`** | **将单词转化为它们的根形态（root form）** |
| **`ascii_folding`** | **会删除变音符号，比如从 `très` 转为 `tres`** |
| **`ngram` / `edge_ngram`** | **可以让表征更适合特殊匹配情况或自动完成**（见第 15 章） |

##### 10.5.4 创建自定义分析器

在 `analysis` 字段下配置字符过滤器、分词器和表征过滤器：

```bash
PUT /my_index
{
    "settings": {
        "analysis": {
            "char_filter": { ... custom character filters ... },
            "tokenizer":   { ...    custom tokenizers     ... },
            "filter":      { ...   custom token filters   ... },
            "analyzer":    { ...    custom analyzers      ... }
        }
    }
}
```

需求拆解：

| 步骤 | 配置 |
|---|---|
| ① 用 `html_strip` 字符过滤器**去除所有的 HTML 标签**；**将 `&` 替换成 `and`**，使用一个**自定义的 `mapping` 字符过滤器** | 见下 |
| ② 使用 **standard 分词器**分割单词 | `"tokenizer": "standard"` |
| ③ 使用 **lowercase 表征过滤器**将词转为小写；用 **stop 表征过滤器**去除自定义停用词 | 见下 |

```json
"char_filter": {
    "&_to_and": {
        "type":       "mapping",
        "mappings": [ "&=> and "]
    }
}
```

```json
"filter": {
    "my_stopwords": {
        "type":        "stop",
        "stopwords": [ "the", "a" ]
    }
}
```

**完整组合**：

```bash
PUT /my_index
{
    "settings": {
        "analysis": {
            "char_filter": {
                "&_to_and": {
                    "type":       "mapping",
                    "mappings": [ "&=> and "]
            }},
            "filter": {
                "my_stopwords": {
                    "type":       "stop",
                    "stopwords": [ "the", "a" ]
            }},
            "analyzer": {
                "my_analyzer": {
                    "type":         "custom",
                    "char_filter":  [ "html_strip", "&_to_and" ],
                    "tokenizer":    "standard",
                    "filter":       [ "lowercase", "my_stopwords" ]
            }}
}}}
```

##### 10.5.5 测试与应用

```bash
GET /my_index/_analyze?analyzer=my_analyzer
The quick & brown fox
```

> [!warning] 关键一步
> **除非我们告诉 ES 在哪里使用，否则分析器不会起作用。** 通过下面的映射将它应用在一个 string 类型的字段上：

```bash
PUT /my_index/_mapping/my_type
{
    "properties": {
        "title": {
            "type":      "string",
            "analyzer":  "my_analyzer"
        }
    }
}
```

#### 10.6 映射

##### 10.6.1 类型和映射

- **类型在 ES 中表示一组相似的文档。类型由一个名称和一个类似数据库表结构的映射组成**，描述了文档中可能包含的每个字段的属性、**数据类型**（比如 `string`、`integer` 或 `date`），**和是否这些字段需要被 Lucene 索引或储存**。

##### 10.6.2 Lucene 如何处理文档

| 要点 | 说明 |
|---|---|
| 文档结构 | **Lucene 中，一个文档由一组简单的键值对组成，一个字段至少需要有一个值，但是任何字段都可以有多个值**。类似地，**一个单独的字符串可能在分析过程中被转换成多个值** |
| **类型无关** | **Lucene 不关心这些值是字符串、数字或日期——所有的值都被当成不透明字节（opaque bytes）** |
| 索引 | **当我们在 Lucene 中索引一个文档时，每个字段的值都被加到相关字段的 **倒排索引** 中。你也可以选择将原始数据储存起来以备今后取回** |

##### 10.6.3 类型是怎么实现的

| 要点 | 说明 |
|---|---|
| ① | **一个索引可能包含多个类型，每个类型有各自的映射和文档，保存在同一个索引中** |
| ② **`_type` 元数据** | **因为 Lucene 没有文档类型的概念，每个文档的类型名被储存在一个叫 `_type` 的元数据字段上。当我们搜索一种特殊类型的文档时，ES 简单地通过 `_type` 字段来过滤出这些文档** |
| ③ 映射的本质 | **Lucene 同样没有映射的概念。映射是 ES 将复杂 JSON 文档映射成 Lucene 需要的扁平化数据的方式** |
| ④ 例子 | `user` 类型中 `name` 字段的映射声明这个字段是一个 `string` 类型，**在被加入倒排索引之前，它的数据需要通过 `whitespace` 分析器来分析** |

```json
"name": {
    "type":     "string",
    "analyzer": "whitespace"
}
```

##### 10.6.4 预防类型陷阱

**可以将不同类型的文档添加到同一个索引，但是会带来一些预想不到的困难。**

**陷阱一：同名字段、不同分析器**

假设索引中有两种类型：`blog_en`（英语博客）和 `blog_es`（西班牙语博客）。**两种类型都有 `title` 字段，但一种使用 `english` 分析器，另一种使用 `spanish` 分析器。**

```bash
GET /_search
{
    "query": { "match": { "title": "The quick brown fox" }}
}
```

> [!warning] 核心考点
> **我们在两种类型中搜索 `title` 字段，首先需要分析查询语句，但是应该使用哪种分析器呢，spanish 还是 english？**
> **ES 会采用第一个被找到的 `title` 字段使用的分析器——这对于这个字段的文档来说是正确的，但对另一个来说却是错误的。**

**解法**：**给字段取不同的名字**（如 `title_en` 和 `title_es`），**或者在查询中明确包含各自的类型名**：

```bash
GET /_search
{
    "query": {
        "multi_match": {  // multi_match 查询在多个字段上执行 match 查询并一起返回结果。
            "query":    "The quick brown fox",
            "fields": [ "blog_en.title", "blog_es.title" ]
        }
    }
}
```

**陷阱二：同名字段、不同数据类型**

```json
# 类型: user
{ "login": "john_smith" }

# 类型: event
{ "login": "2014-06-01" }
```

> [!warning] 核心考点
> **Lucene 不在乎一个字段是字符串而另一个字段是日期，它会一视同仁地索引这两个字段。**
> **假如我们试图排序 `event.login` 字段，ES 需要将 `login` 字段的值加载到内存中。它将任意文档的值加入索引而不管它们的类型。它会尝试加载这些值为字符串或日期，取决于它遇到的第一个 `login` 字段。这可能会导致预想不到的结果或者以失败告终。**

> [!tip] 建议
> **为了保证你不会遇到这些冲突，建议在同一个索引的每一个类型中，确保用同样的方式映射同名的字段。**

#### 10.7 根对象

**映射的最高一层被称为根对象**，它可能包含下面几项：

| 项 | 说明 |
|---|---|
| ① `properties` 节点 | **列出了文档中可能包含的每个字段的映射** |
| ② 多个元数据字段 | **每一个都以下划线开头**，例如 **`_type`、`_id` 和 `_source`** |
| ③ 设置项 | **控制如何动态处理新的字段**，例如 **`analyzer`、`dynamic_date_formats` 和 `dynamic_templates`** |
| ④ 其他设置 | **可以同时应用在根对象和其他 `object` 类型的字段上**，例如 **`enabled`、`dynamic` 和 `include_in_all`** |

> [!warning] 原文编号笔误
> 原文把第 ③ 项编号重复了两次（两条都标「③」），第二条应为 ④。此处按语义修正编号，内容照原文保留。

#### 10.8 文档 ID

##### 10.8.1 四个元数据字段

**文档唯一标识由四个元数据字段组成**：

| 字段 | 含义 |
|---|---|
| **`_id`** | 文档的**字符串 ID** |
| **`_type`** | 文档的**类型名** |
| **`_index`** | 文档**所在的索引** |
| **`_uid`** | **`_id` + `_type`** |

| 字段 | 是否保存（可取回） | 是否索引（可搜索） |
|---|---|---|
| **`_uid`** | **是** | **是**（默认） |
| **`_type`** | **否** | **是** |
| **`_id`** | **否** | **否** |
| **`_index`** | **否** | **否** |

> [!note] 原文强调
> **`_id` 和 `_index` 字段既没有索引也没有储存，它们并不是真实存在的。**
> **仍然可以像真实字段一样查询 `_id` 字段——ES 使用 `_uid` 字段来追溯 `_id`。**

##### 10.8.2 `_id` 的 path 设置

**`_id` 字段有一个你可能用得到的设置：`path` 设置告诉 ES 它需要从文档本身的哪个字段中生成 `_id`。**

```bash
PUT /my_index
{
    "mappings": {
        "my_type": {
            "_id": {
                "path": "doc_id"    // 从 doc_id 字段生成 _id
            },
            "properties": {
                "doc_id": {
                    "type":   "string",
                    "index":  "not_analyzed"
                }
            }
        }
    }
}
```

```bash
POST /my_index/my_type
{
    "doc_id": "123"
}
```

```json
{
    "_index":   "my_index",
    "_type":    "my_type",
    "_id":      "123",  		// _id 正确的生成了。
    "_version": 1,
    "created":  true
}
```

> [!warning] 性能代价（原文强调）
> **虽然这样很方便，但是注意它对 bulk 请求有个轻微的性能影响。处理请求的节点将不能仅靠解析元数据行来决定将请求分配给哪一个分片，而需要解析整个文档主体。**
> → 这正是 4.7 里"bulk 用换行分隔以求流式转发"的优化被破坏的地方。

#### 10.9 用附件的内部信息扩展索引结构

##### 10.9.1 标识符字段

**ES 每个文档都有自己的标识符和类型。ES 文档有两种标识符：**

**① `_uid` 字段**：

- **它是索引中文档的唯一标识符，由该文档的标识符和文档类型构成**。
- **这意味着不同类型的文档编入到相同的索引可以具有相同的文档标识符，而 ES 可以区分它们。**
- **此字段不需要额外的设置，它总是被索引。**

**② `_id` 字段**：

- **此字段存储着索引时设置的实际标识符。为了使 `_id` 字段能被索引，需要在映射文件中像设置任何其他属性一样添加 `_id` 字段的定义。**

```json
{
	"book": {
		"_id": {
			"index": "not_analyzed",
			"store": "yes"
		}
	},
	"properties": {
		...
	}
}
```

**从文档的某个字段中提取标识符** —— 需要 **`path`** 属性，并将它设置为一个字段名称：

```json
{
	"book": {
		"_id": {
			"path": "book_id"
		}
	},
	"properties": {
		...
	}
}
```

> [!note]
> **当禁用 `_id` 时，所有需要文档唯一标识的功能都能继续工作，因为它将用 `_uid` 字段作为代替。**

##### 10.9.2 `_type` 字段

- **每个文档至少需要由它的标识符和类型来描述。默认，文档的类型会编入索引，但不会被分析并且存储。**
- 如果想**存储**这个字段：

```json
{
	"book": {
		"_type": {
			"store": "yes"
		}
	},
	"properties": { ... }
}
```

> [!warning]
> **也可改成不索引 `_type` 字段，那样的话一些查询或过滤器会失效。**

##### 10.9.3 元数据：`_source` 字段

- **默认情况下，ES 用 JSON 字符串来表示文档主体保存在 `_source` 字段中。像其他保存的字段一样，`_source` 字段也会在写入硬盘前压缩。**

**这几乎始终是需要的功能**，因为（**五条理由，必背**）：

| # | 理由 |
|---|---|
| ① | **搜索结果中能得到完整的文档——不需要额外去别的数据源中查询文档** |
| ② | **如果缺少 `_source` 字段，部分更新请求不会起作用** |
| ③ | **当你的映射有变化，而且你需要重新索引数据时，你可以直接在 ES 中操作而不需要重新从别的数据源中取回数据** |
| ④ | **你可以从 `_source` 中通过 get 或 search 请求取回部分字段，而不是整个文档** |
| ⑤ | **这样更容易排查错误，因为你可以准确地看到每个文档中包含的内容，而不是只能从一堆 ID 中猜测他们的内容** |

**禁用 `_source`**（代价：占硬盘空间）：

```bash
PUT /my_index
{
    "mappings": {
        "my_type": {
            "_source": {
                "enabled":  false
            }
        }
    }
}
```

**在搜索请求中限定返回字段**：

```bash
GET /_search
{
    "query":   { "match_all": {}},
    "_source": [ "title", "created" ]
}
```

- **这些字段会从 `_source` 中提取出来，而不是返回整个 `_source` 字段。**

**排除字段和包含字段**（索引期生效）：

```json
{
	"book": {
		"_source": {
			"excludes": ["author.*"]
		},
		"properties": { ... }
	}
}
```

**储存字段（stored fields）**：

- **除了索引字段的值，你也可以选择储存字段的原始值以备日后取回。使用 Lucene 做后端的用户用储存字段来选择搜索结果的返回值——事实上，`_source` 字段就是一个储存字段。**
- > [!warning] **在 ES 中，单独设置储存字段不是一个好做法。完整的文档已经被保存在 `_source` 字段中。通常最好的办法是使用 `_source` 参数来过滤你需要的字段。**

##### 10.9.4 `_all` 字段

- **一个所有其他字段值的特殊字符串字段。`query_string` 在没有指定字段时默认用 `_all` 字段查询。**

```bash
GET /_search
{
    "match": {
        "_all": "john smith marketing"
    }
}
```

| 阶段 | 用法 |
|---|---|
| **探索阶段** | **`_all` 字段在新应用的探索阶段比较管用**——当你还不清楚最终文档的结构时，可以将任何查询用于这个字段，就有机会得到你想要的文档 |
| **成熟阶段** | **随着你应用的发展，搜索需求会变得更加精准。你会越来越少地使用 `_all` 字段。`_all` 是一种简单粗暴的搜索方式。通过查询独立的字段，你能更灵活、强大和精准地控制搜索结果，提高相关性** |

**禁用 `_all`**（默认情况它是完全启动的，**它使得索引有些大**）：

```bash
PUT /my_index/_mapping/my_type
{
    "my_type": {
        "_all": { "enabled": false }
    }
}
```

**用 `include_in_all` 精细控制**：

- **通过 `include_in_all` 选项可以控制字段是否要被包含在 `_all` 字段中，默认值是 `true`。在一个对象上设置 `include_in_all` 可以修改这个对象所有字段的默认行为。**
- **你可能想要保留 `_all` 字段来查询所有特定的全文字段**（例如 `title`、`overview`、`summary` 和 `tags`）。相对于完全禁用 `_all`，**你可以先默认禁用 `include_in_all` 选项，而在选定字段上启用 `include_in_all`**：

```bash
PUT /my_index/my_type/_mapping
{
    "my_type": {
        "include_in_all": false,
        "properties": {
            "title": {
                "type":           "string",
                "include_in_all": true
            },
            ...
        }
    }
}
```

**`_all` 字段的分析器**：

> [!warning] 关键机制
> **`_all` 字段仅仅是一个经过分析的 string 字段。它使用默认的分析器来分析它的值，而不管这值本来所在的字段指定的分析器。**
> 而且像所有 string 类型字段一样，你可以配置 `_all` 字段使用的分析器：

```bash
PUT /my_index/my_type/_mapping
{
    "my_type": {
        "_all": { "analyzer": "whitespace" }
    }
}
```

##### 10.9.5 `_index` 字段

- **ES 允许存储相关索引信息，使用 `_index` 字段。`_index` 字段帮助确定文档源自哪个索引。**
- **默认情况，`_index` 字段是禁用的。** 启动它：

```json
{
	"book": {
		"_index": {
			"enabled": "true"
		}
	},
	"properties": { ... }
}
```

##### 10.9.6 `_size` 字段

- **默认未启用。它能自动索引 `_source` 字段的原始大小，并与文件一道存储。** 启用方法同上。

##### 10.9.7 `_timestamp` 字段

- **默认情况下禁用的 `_timestamp` 字段允许文档在被索引时存储。**
- **默认，`_timestamp` 字段未经分析编入索引，但不保存**，可以改变两个参数（**`store`、`analyzed`**）以满足实际需求。
- **与普通日期一样，可以指定 `format` 属性。另外，可以添加 `path` 属性，并将其设置为某字段的名称来获取日期，而不是在文件检索过程中自动创建**（如果自动创建，该字段被设置为**文档索引的时间**）。
- **当使用局部文档更新功能时，`_timestamp` 也会被更新。**

```json
{
	"book": {
		"_timestamp": {
			"enabled": "true",
			"path": "year", //基于year字段
			"format", "YYYY"
		}
	},
	"properties": { ... }
}
```

> [!warning] 原文笔误标注
> 上例 `"format", "YYYY"` **用了逗号而非冒号**，JSON 不合法，应为 `"format": "YYYY"`。
> （另：现代 ES 已**移除 `_timestamp`、`_ttl`、`_size`、`_index` 等内置元数据字段**，改用 ingest pipeline / 自定义字段实现。）

##### 10.9.8 `_ttl` 字段

- **表示 time to live（生存时间），它定义文档的生命周期，周期结束后文档自动被删除。默认，`_ttl` 字段是禁用的。**
- 需要添加 `_ttl` JSON 对象并设置它的 **`enabled` 为 `true`** 和 **`default`** 属性：

```json
{
	"book": {
		"_ttl": {
			"enabled": "true",
			"default": "30d" //30天后删除
		}
	},
	"properties": { ... }
}
```

#### 10.10 动态映射

- **当 ES 遭遇一个未知的字段时，它通过【动态映射】来确定字段的数据类型且自动将该字段加到类型映射中。**
- 可以通过 **`dynamic` 设置来控制这些行为**，它接受下面几个选项：

| `dynamic` 取值 | 行为 |
|---|---|
| **`true`** | **自动添加字段（默认）** |
| **`false`** | **忽略字段** |
| **`strict`** | **当遇到未知字段时抛出异常** |

- **`dynamic` 设置可以用在根对象或任何 `object` 对象上。你可以将 `dynamic` 默认设置为 `strict`，而在特定内部对象上启用它**：

```bash
PUT /my_index
{
    "mappings": {
        "my_type": {
            "dynamic":      "strict",  // 当遇到未知字段时，my_type 对象将会抛出异常
            "properties": {
                "title":  { "type": "string"},
                "stash":  { 
                    "type":     "object",
                    "dynamic":  true  // stash 对象会自动创建字段
                }
            }
        }
    }
}
```

```bash
# 可以添加一个新的可搜索字段到 stash 对象中（成功）
PUT /my_index/my_type/1
{
    "title":   "This doc adds a new field",
    "stash": { "new_field": "Success!" }
}

# 但是在顶层做同样的操作则会失败
PUT /my_index/my_type/1
{
    "title":     "This throws a StrictDynamicMappingException",
    "new_field": "Fail!"
}
```

> [!note] 核心考点：`dynamic: false` 与 `_source`
> **将 `dynamic` 设置成 `false` 完全不会修改 `_source` 字段的内容。`_source` 将仍旧保持你索引时的完整 JSON 文档。然而，没有被添加到映射的未知字段将不可被搜索。**

#### 10.11 自定义动态映射

##### 10.11.1 日期检测（date_detection）

- **当 ES 遇到一个新的字符串字段时，它会检测这个字段是否包含一个可识别的日期，比如 `2014-01-01`。如果它看起来像一个日期，这个字段会被作为 `date` 类型添加，否则，它会被作为 `string` 类型添加。**

> [!warning] 经典事故场景
> ```json
> { "note": "2014-01-01" }    // 第一次见到 note 字段 → 被添加为 date 字段
> { "note": "Logged out" }    // 这显然不是一个日期，但为时已晚 → 引发异常
> ```
> **这个字段已经被添加为日期类型，这个不合法的日期将引发异常。**

**关闭日期检测**：

```bash
PUT /my_index
{
    "mappings": {
        "my_type": {
            "date_detection": false
        }
    }
}
```

- **使用这个映射，字符串将始终是 `string` 类型。假如你需要一个 `date` 字段，你得手动添加它。**

##### 10.11.2 动态模板（dynamic_templates）

- **使用 `dynamic_templates`，你可以完全控制新字段的映射，甚至可以通过字段名或数据类型应用一个完全不同的映射。**
- **每个模板都有一个名字用于描述这个模板的用途，一个 `mapping` 字段用于指明这个映射怎么使用，和至少一个参数（例如 `match`）来定义这个模板适用于哪个字段。**
- **模板按照顺序来检测，第一个匹配的模板会被启用。**

示例：给 string 类型字段定义两个模板——**`es`：字段名以 `_es` 结尾需要使用 `spanish` 分析器**；**`en`：所有其他字段使用 `english` 分析器**。

> [!note] 顺序很重要
> **我们将 `es` 模板放在第一位，因为它比匹配所有字符串的 `en` 模板更特殊一点。**

```bash
PUT /my_index
{
    "mappings": {
        "my_type": {
            "dynamic_templates": [
                { "es": {
                      "match":              "*_es",  // 匹配字段名以 _es 结尾的字段.
                      "match_mapping_type": "string",
                      "mapping": {
                          "type":           "string",
                          "analyzer":       "spanish"
                      }
                }},
                { "en": {
                      "match":              "*",  // 匹配所有字符串类型字段。
                      "match_mapping_type": "string",
                      "mapping": {
                          "type":           "string",
                          "analyzer":       "english"
                      }
                }}
            ]
}}}
```

| 参数 | 作用 |
|---|---|
| **`match_mapping_type`** | **允许你限制模板只能使用在特定的类型上**（就像由标准动态映射规则检测的一样） |
| **`match`** | **只匹配字段名** |
| **`path_match`** | **匹配字段在一个对象中的完整路径**——所以 `address.*.name` 规则将匹配 `{ "address": { "city": { "name": "New York" }}}` |

#### 10.12 默认映射（`_default_`）

- **通常，一个索引中的所有类型具有共享的字段和设置。用 `_default_` 映射来指定公用设置会更加方便，而不是每次创建新的类型时重复操作。**
- **`_default_` 映射像新类型的模板。所有在 `_default_` 映射之后的类型将包含所有的默认设置，除非在自己的类型映射中明确覆盖这些配置。**

**对所有类型禁用 `_all` 字段，而只在 `blog` 字段上开启它**：

```bash
PUT /my_index
{
    "mappings": {
        "_default_": {
            "_all": { "enabled":  false }
        },
        "blog": {
            "_all": { "enabled":  true  }
        }
    }
}
```

- **`_default_` 映射也是定义索引级别的动态模板的好地方。**

#### 10.13 重新索引数据

- **虽然你可以给索引添加新的类型，或给类型添加新的字段，但是你不能添加新的分析器或修改已有字段。假如你这样做，已被索引的数据会变得不正确而你的搜索也不会正常工作。**
- **修改在已存在的数据最简单的方法是重新索引：创建一个新配置好的索引，然后将所有的文档从旧的索引复制到新的上。**
- **`_source` 字段的一个最大的好处是你已经在 ES 中有了完整的文档，你不再需要从数据库中重建你的索引，这样通常会比较慢。**
- **为了更高效地索引旧索引中的文档，使用【scan-scoll】来批量读取旧索引的文档，然后通过【bulk API】来将它们推送给新的索引。**

```bash
GET /old_index/_search?search_type=scan&scroll=1m
{
    "query": {
        "range": {
            "date": {
                "gte":  "2014-01-01",
                "lt":   "2014-02-01"
            }
        }
    },
    "size":  1000
}
```

> [!tip] 大索引拆分策略（原文）
> **你可以在同一时间执行多个重新索引的任务，但是你显然不愿意它们的结果有重叠。所以，可以将重建大索引的任务通过日期或时间戳字段拆分成较小的任务。**
> **假如你继续在旧索引上做修改，你可能想确保新增的文档被加到了新的索引中。这可以通过重新运行重建索引程序来完成，但是记得只要过滤出上次执行后新增的文档就行了。**

#### 10.14 索引别名和零停机时间

- **重新索引过程中的问题是必须更新你的应用，来使用另一个索引名。索引别名正是用来解决这个问题的！**
- **索引别名就像一个快捷方式或软连接，可以指向一个或多个索引，也可以给任何需要索引名的 API 使用。**

别名带来的三个能力：

| # | 能力 |
|---|---|
| ① | **在一个运行的集群上无缝地从一个索引切换到另一个** |
| ② | **给多个索引分类**（例如 `last_three_months`） |
| ③ | **给索引的一个子集创建视图** |

- **这里有两种管理别名的途径：`_alias` 用于单个操作，`_aliases` 用于原子化多个操作。**

**实操流程（零停机重建索引）**：

```bash
# ① 创建索引 my_index_v1，然后将别名 my_index 指向它
PUT /my_index_v1
PUT /my_index_v1/_alias/my_index

# ② 检测别名指向哪个索引 / 哪些别名指向这个索引
GET /*/_alias/my_index
GET /my_index_v1/_alias/*
```

两者都返回：

```json
{
    "my_index_v1" : {
        "aliases" : {
            "my_index" : { }
        }
    }
}
```

```bash
# ③ 创建有新的映射的索引 my_index_v2（假设要把 tags 改为 not_analyzed）
PUT /my_index_v2
{
    "mappings": {
        "my_type": {
            "properties": {
                "tags": {
                    "type":   "string",
                    "index":  "not_analyzed"
                }
            }
        }
    }
}
```

```bash
# ④ 原子化切换别名
POST /_aliases
{
    "actions": [
        { "remove": { "index": "my_index_v1", "alias": "my_index" }},
        { "add":    { "index": "my_index_v2", "alias": "my_index" }}
    ]
}
```

> [!note] 为什么必须原子化？
> **别名可以指向多个索引，所以我们需要在新索引中添加别名的同时从旧索引中删除它。这个操作需要原子化，所以我们需要用 `_aliases` 操作。**
> **这样，你的应用就从旧索引迁移到了新的，而没有停机时间。**

> [!tip] 最佳实践（原文金句）
> **所以请做好准备：在应用中使用别名而不是索引。然后你就可以在任何时候重建索引。别名的开销很小，应当广泛使用。**

#### 10.15 补充：非扁平数据建模（原书 4.1~4.5）

> [!info] 说明
> 本节为原语料中的**补充内容**，编号沿用原文的 **4.1 ~ 4.5**（与本章 10.x 编号体系不同），此处**按原文编号如实保留**。

##### 10.15.1 索引树形结构（原 4.1）

**ES 也能索引树状结构，使用 `path_analyzer` 浏览这种数据结构。**

**① 数据结构（4.1.1）**：

```bash
curl -XPUT  'localhost:9200/path' -d '{
	"settings": {
		"index": {
			"analysis": {
				"analyzer": {
					"path_analyzer": {"tokenzier", "path_hierarchy"}
				}
			}
		}
	},
	"mappings": {
		"category": {
			"properties": {
				"category": {
					"type": "string",
					"fields": {
						"name": {"type": "string", " index":"not_analyzed"},
						// 使用path_analyzer
						"path": {"type": "string",  "analyzer":"path_analyzed", "store": true}
					}
				}
			}
		}
	}
}'
```

> [!warning] 原文笔误标注（本例共 4 处）
> 1. **`"tokenzier"`** 拼写错误，正确为 **`tokenizer`**；且此处用了**逗号而非冒号**。
> 2. 分析器定义名为 **`path_analyzer`**，但下面字段引用时写作 **`path_analyzed`** —— **两处不一致**。
> 3. `"name"` 的 `" index"` **多了一个前导空格**（JSON 里合法但明显是笔误）。
> 4. `path_hierarchy` 分词器正确，但整段应为 `{"tokenizer": "path_hierarchy"}`。

**② 分析（4.1.2）**：

```bash
curl -XGET 'localhost:9200/path/_analyzer?field=category.path&pretty' -d 'cars/passenger/sport'
```

```json
{
	"tokens": [
		{ "token": "/cars", ... },
		{ "token": "/cars/passenger", ... },
		{ "token": "/cars/passenger/sport", ... }
	]
}
```

> [!note] 核心机制
> **ES 把类别路径 `/cars/passenger/sport` 处理并分解成三个标记。可以很容易通过词条过滤器找到每个属于指定类别或子类别的文档**：
> ```json
> { "filter": { "term": {"category.path": "/cars"} } }
> ```
> 这就是"**一次索引、多级前缀都能精确匹配**"的经典技巧。

> [!warning] 原文笔误标注
> 上例端点写作 **`_analyzer`**，正确应为 **`_analyze`**。

##### 10.15.2 索引非扁平数据（原 4.2）

**类似结构化 JSON 对象就是非扁平数据。**

**① 索引一个 json 对象（4.2.1）**：

```json
{
	"book": {
		"author": {
			"name": {
				"firsName": "Fyodor",
				"lastName": "Dostoesky"
			}
		},
		"isbn": "12345",
		"characters": [
			{"name": "Rasafa"},
			{"name": "Sofia"},
		],
		"copies": 0
	}
}
```

对应映射：

```json
{
	"book": {
		"properties": {
			// author在json中是对象类型。它在es中定义方式如数组类型，唯一需要加入"type":"object"告诉es这是一个对象类型
			"author": {
				"type": "object",
				"properties": {
					"name": {
						"type": "object",
						"properties": {
							"firstName": {...},
							"lastName": {...}
						}
					}
				}
			},
			"isbn": {...},
			//characters在json中数组类型，es可以为一个字段存储多个值，因此可以存储，它在数组名(characters)中嵌套了properties节点
			"characters": {
				"properties": {
					"name": {...}
				}
			},
			"copies": {...}
		}
	}
}
```

> [!warning] 原文笔误标注
> 1. JSON 实例里 **`"firsName"`** 少了一个 `t`（应为 `firstName`），而映射里写的是 `firstName`——**两处不一致**。
> 2. **`"Dostoesky"`** 应为 **`Dostoevsky`**（陀思妥耶夫斯基）。
> 3. `characters` 数组的**最后一个元素后多了逗号**，JSON 不合法。
> 4. 数组里两个 `{"name": ...}` 在映射里没有声明 `"type": "nested"` —— **这正是"对象数组丢失关联"的坑**，见下节 4.3。

**② 动态还是非动态（4.2.6）**：

- **ES 是无模式的，意味着不必创建前面的映射就可索引数据。ES 的动态行为默认是打开的，但可以在索引的某些部分将其关掉**——使用 **`dynamic` 属性，属性值设置为 `false`**。

```json
"author": {
	"type": "object",
	// 非动态的
	"dynamic": false,
	"properties": {
		"name": {
			"type": "object",
			"properties": {
				"firstName": {...},
				"lastName": {...}
			}
		}
```

- **也可以在 `elasticsearch.yml` 配置文件中添加 `index.mapper.dynamic` 属性，将其设置为 `false`，关掉动态映射功能。**

> [!info] 语料缺失说明
> 语料中 4.2 小节**直接从 4.2.1 跳到 4.2.6**，**4.2.2 ~ 4.2.5 缺失**。此处如实标注，不做补全。

##### 10.15.3 使用嵌套对象（原 4.3）

- **通过嵌套对象，ES 允许我们连接一个主文档和多个附属文档。主文档以及嵌套文档一同被索引，放置于索引的同一段上（实际在同一块上），确保为该数据结构获取最佳性能。**

**问题场景（服装店 T-shirt）**：

非嵌套映射：

```json
{
	"cloth": {
		"properties": {
			"name": {"type": "string"},
			"size": {"type": "string", index: "not_analyzed"},
			"color": {"type": "string", index: "not_analyzed"}
		}
	}
}
```

有一件 XXL 红色 T-shirt 和一件 XL 黑色 T-shirt：

```json
{
	"name": "Test",
	"size": {"XXL", "XL"},
	"color": {"red", "black"}
}
```

查询"XXL 黑色 T-shirt"：

```bash
curl -XGET 'localhost:9200/shop/cloth/_search?pretty=true' -d '{
	"query": {
		"bool": {
			"must": [
				{"term": {"size": "XXL"}},
				{"term": {"color": "black"}}
			]
		}
	}
}'
```

**ES 却返回了这个文档**——**这不是我们需要的**（因为对象被**扁平化**，`size` 和 `color` 的配对关系丢失了）。

**解法：`nested` 类型**

```json
{
	"cloth": {
		"properties": {
			"name": {"type": "string"},
			// cloth类型引入新对象variation。它是嵌套的(type是nested)
			"variation": {
				"type": "nested",
				"properties": {
					"size": {"type": "string", index: "not_analyzed"},
					"color": {"type": "string", index: "not_analyzed"}				
				}
			}
		}
	}
}
```

```json
{
	"name": "Test",
	"variation": [
		{"size": "XXL", "color": "red"},
		{"size": "XL", "color": "black"}
	]
}
```

> [!note] 核心考点
> **这样组织文档，以便每个尺寸以及其匹配颜色都成为一个独立的文档。如果执行之前的查询，将无任何文档返回——这是因为对于嵌套文件，需要使用专门的查询。**

```bash
curl -XGET 'localhost:9200/shop/cloth/_search?pretty=true' -d '{
	"query": {
		// nested表示查询嵌套文档
		"nested": {
			// path指定了嵌套对象的名称
			"path": 	"variation",
			"query": {
				"bool": {
					"must": [
						{"term": {"varation.size": "XXL"}},
						{"term": {"varation.color": "black"}}
					]
				}
			}
		}
	}
}'
```

> **上述查询将无法返回索引中的文档，因为无法找到 XXL 且为黑色的嵌套文档。**（这正是期望的正确结果。）

> [!warning] 原文笔误标注
> 查询体内写的是 **`varation.size` / `varation.color`**（少了 `i`），应为 **`variation.size` / `variation.color`**。
> （另：多个示例里 `index: "not_analyzed"` 的 `index` 未加引号，且 `{"size": {"XXL","XL"}}` 用了花括号而非方括号表示数组——均为原文笔误。）

**④ 评分与嵌套查询（`score_mode`）**

**在查询嵌套文档时，除 `path` 属性外，还有个附加属性 `score_mode` 定义如何从嵌套查询中计算得分。**

| `score_mode` | 行为 |
|---|---|
| **`avg`（默认值）** | ES 在指定的嵌套查询中**计算出平均值**，该平均值包含在主查询的得分中 |
| **`total`** | 对每个嵌套查询的得分**求和**，该值包含在主查询的得分中 |
| **`max`** | 得出嵌套查询的**最高分**，该值包含在主查询的得分中 |
| **`none`** | **不计算嵌套查询的得分** |

##### 10.15.4 使用父子关系（原 4.4）

> [!note] 为什么需要父子关系
> **即使嵌套文档在索引中是作为独立的文档检索的，除非使用更新 API，否则还是无法更改单个嵌套文档。而在 ES 中，可以利用父子关系操作。**
> （即：**改一个 nested 子对象 = 重建整个父文档；改一个 child 文档 = 只改它自己**。）

**① 索引结构（4.4.1）**

父文档映射：

```bash
curl -XPOST 'localhost:9200/shop'
curl -XPOST 'localhost:9200/shop/cloth/_mapping' -d '{
	"cloth": {
		"properties": {
			"name": {"type", "stirng"}
		}
	}
}'
```

子文档映射 —— **为创建子文档映射，要在 `_parent` 属性中添加父类型的名称**：

```bash
curl -XPOST 'localhost:9200/shop/variation/_mapping' -d '{
	"variation": {
		"_parent": {"type": "cloth"},
		"properties": {
				"size": {"type": "string", index: "not_analyzed"},
				"color": {"type": "string", index: "not_analyzed"}			
		}
	}
}'
```

> [!note]
> **无需指定连接父子文档的字段，因为默认情况下 ES 会使用唯一标识符，唯一标识符以默认的形式存在于索引中。**

索引父文档：

```bash
curl -XPOST 'localhost:9200/shop/cloth/1' -d '{
	"name": "Test"
}'
```

索引子文档 —— **使用 `parent` 参数指定父文档的文档标识符**：

```bash
curl -XPOST 'localhost:9200/shop/variation/1000?parent=1' -d '{ "color": "red",   "size": "XXL" }'
curl -XPOST 'localhost:9200/shop/variation/1000?parent=1' -d '{ "color": "black", "size": "XL"  }'
```

> [!warning] 原文笔误标注
> 1. 父文档映射中 **`{"type", "stirng"}`**：既用了逗号而非冒号，又把 **`string` 拼成了 `stirng`**。
> 2. 两个子文档示例**使用了相同的 ID `1000`**——按 ES 语义这会导致**第二个覆盖第一个**（实际应分别为不同 ID，如 `1000` / `1001`）。原文如此，如实标注。
> 3. 小标题原文为「索引**结果**和数据索引」，应为「索引**结构**」。

**② 查询（4.4.2）**

- **可以查询子文档的数据，也可以针对子文档执行查询来检测父文档是否存在。但针对父文档进行查询时，子文档将无法返回，反之亦然。**

**查询子文档中的数据（`has_child`）**：

```bash
curl -XGET 'localhost:9200/shop/_search?pretty' -d '{
	"query": {
		"has_child": {
			"type": "variation",
			"query": {
				"bool": {
					"must": {
						{"term": {"size": "XXL"}},
						{"term": {"color": "red"}}
					}
				}
			}
		}
	}
}'
```

> | 要点 | 说明 |
> |---|---|
> | `has_child` | **类型 `has_child` 告知需要在子文档中搜索** |
> | `type` | **指定感兴趣的子类型** |
> | **返回结果** | **查询的结果仅包含父文档**（`{"_source": {"name": "Test shirt"}}`） |

**`top_children` 查询**：

```bash
curl -XGET 'localhost:9200/shop/_search?pretty' -d '{
	"query": {
		"top_children": {
			"type": "variation",
			"query": { "term" : {"size": "XXL"} },
			"score": "max",
			"factor": 10,
			"incremental_factor": 2
		}
	}
}'
```

| 参数 | 说明 |
|---|---|
| 执行流程 | **上述查询首先在 100 个子文档中运行（`factor` 乘以 `size` 的默认参数 10）。如果找到 10 个父文档（因为默认 `size` 的参数值为 10），这些文档将返回并结束查询。然而，如果返回的文档数量较少，且尚有子文档未经查询，那么另外 20 个子文档将被查询（`incremental_factor` × `size`），直到找到规定数量的父文档或所有子文档查询结束为止** |
| **`score`（原文写作 `scroe`）** | **指定得分方式：`max`（所有子查询得分最大值）、`sum`（所有子查询得分之和）、`avg`** |

> [!warning] 原文笔误标注
> 正文中写的是 **"使用 `scroe` 指定得分方式"**，正确参数名应为 **`score`**（示例代码中写的正是 `score`）。

**查询父文档中的数据（`has_parent`）**：

```bash
curl -XGET 'localhost:9200/shop/_search?pretty' -d '{
	"query": {
		"has_parent": {
			"parent_type": "cloth",
			"query": {
				{"term": {"name": "test"}}
			}
		}
	}
}'
```

> [!note]
> **用父文档类型指定 `parent_type` 属性，而不是 `type` 属性。这个查询将返回索引的子文档，而不是父文档。**
> 返回结果：`{"_source": {"color":"red","size":"XXL"}}` 和 `{"_source": {"color":"black","size":"XL"}}`。

**③ 父子关系和过滤（4.4.3）**

- **如果想将父子查询作为过滤器使用，可以用过滤器 `has_child` 和 `has_parent`，它们具备与 `has_child` 和 `has_parent` 查询相同的功能。**

**④ 性能考虑（4.4.4）**

| # | 风险 |
|---|---|
| ① **分片倾斜** | **使用 ES 父子功能时，必须注意性能影响。第一，父子文档需要存储在相同分片上，查询才能工作。如果单一父文档有大量的子文档，可能导致分片上的文档数量不平均。因此，其中一个节点的性能会降低，造成整个查询速度变慢** |
| ② **速度** | **比起任何无关联查询，父子文档查询都慢** |
| ③ **内存** | **执行 `has_child` 等查询时，ES 需要预加载并缓存文档标识符，这些标识符将存储在内存中，必须确保 ES 有足够的内存，否则 OOM** |

##### 10.15.5 使用更新 API 修改索引结构（原 4.5）

**如果已经创建了映射和索引结构，想要修改它们，应该怎么办？在某种程度上是可行的**——例如，**默认情况下索引一个带新字段的文档，ES 会将该字段增加到索引结构中**。

**① 映射（4.5.1）**：假设 `users` 索引有以下映射，存储于 `user.json` 文件中：

```json
{
	"user": {
		"properties": {
			"name": {"type": "string"}
		}
	}
}
```

```bash
curl -XPOST 'localhost:9200/users'
curl -XPOST 'localhost:9200/users/user/_mapping' -d @user.json
```

**② 添加一个新字段（4.5.2）**：将 HTTP PUT 命令发送到 **`/index_name/type_name/_mapping`**，主体包含新字段：

```bash
curl -XPUT 'http://localhost:9200/users/user/_mapping' -d '{
	"user": {
		"properties": {
			"phone": {
				"type": "string",
				"store": "yes",
				"index": "not_analyzed"
			}
		}
	}
}'
```

**③ 修改字段（4.5.3）**：试图把 `phone` 的 `index` 从 `not_analyzed` 改为 `analyzed`：

```bash
curl -XPUT 'http://localhost:9200/users/user_mapping' -d '{ ... "index": "analyzed" ... }'
```

> **执行上述命令后，ES 会报错。因为无法将 `not_analyzed` 改为 `analyzed`，因为这导致无法正确查询旧数据。**

**安全的修改（可以做）**：

| # | 修改 |
|---|---|
| ① | **增加新的类型定义** |
| ② | **增加新的字段** |
| ③ | **增加新的分析器** |

**不允许 / 无法实现的修改**：

| # | 修改 |
|---|---|
| ① | **更改字段类型**（如将文本改为数字） |
| ② | **更改"存储到"字段为不存储，反之亦然** |
| ③ | **更改索引属性的值** |
| ④ | **更改已索引文档的分析器** |

> [!warning] 原文笔误标注
> 4.5.3 的 URL 写作 **`http://localhost:9200/users/user_mapping`**（用下划线），正确端点应为 **`http://localhost:9200/users/user/_mapping`**（用斜杠）。

> [!question] 第 10 章自测
> 1. `number_of_shards` / `number_of_replicas` 默认值？哪个能改？
> 2. standard 分析器四件套？停用词过滤器默认是开还是关？
> 3. 自定义分析器示例里 `char_filter` / `tokenizer` / `filter` 分别配了什么？
> 4. Lucene 为什么没有"类型"和"映射"概念？`_type` 是怎么实现的？
> 5. 两个"类型陷阱"分别是什么？怎么避免？
> 6. `_uid` / `_type` / `_id` / `_index` 四个字段各自的存储与索引状态？
> 7. `_source` 存在的五条理由？禁用后什么功能会失效？
> 8. `_all` 字段用什么分析器？`include_in_all` 怎么精细控制？
> 9. `dynamic` 三取值？`false` 时 `_source` 会变吗？
> 10. 日期检测的经典事故？`date_detection: false` 的代价？
> 11. 动态模板的匹配顺序？`match` vs `path_match`？
> 12. 零停机重建索引的四个步骤？为什么切换别名必须原子化？
> 13. nested 解决了什么问题？`score_mode` 四取值？
> 14. parent-child 相对 nested 的优势？三个性能风险？
> 15. 哪些映射修改是安全的、哪些不允许？

### 第 11 章 结构化搜索

> [!abstract] 本章主线
> **结构化搜索 = 结果是"是或非"的搜索，不关心相关性。** 因此它**必须用过滤器**。
> 全章骨架：**`term` → `terms` → 组合过滤（bool）→ `range` → `exists/missing` → 过滤器缓存 → 过滤顺序**。
> 章末补充（原书 5.1~5.6 编号）讲 **Lucene 评分、脚本、加权、同义词**。

#### 11.1 什么是结构化搜索

| 要点 | 说明 |
|---|---|
| 定义 | **结构化搜索是指查询包含内部结构的数据** |
| 结构化的数据 | **日期、时间和数字都是结构化的：它们有明确的格式给你执行逻辑操作**。一般包括**比较数字或日期的范围，或确定两个值哪个大** |
| 文本也可以结构化 | 一包蜡笔有不同的颜色：**红色、绿色、蓝色** |
| **语义** | **通过结构化搜索，你的查询结果始终是"是或非"——是否应该属于集合。结构化搜索不关心文档的相关性或分数，它只是简单的包含或排除文档** |

#### 11.2 查找准确值

##### 11.2.1 为什么必须用过滤器

- **对于准确值，你需要使用过滤器。过滤器的重要性在于它们非常的快。**
- 两条理由：**它们不计算相关性（跳过所有计分阶段），而且很容易被缓存。**
- > [!tip] 原则：**尽可能多地使用过滤器。**

##### 11.2.2 用于数字的 term 过滤器

**这个过滤器旨在处理数字、布尔值、日期和文本。**

```bash
POST /my_store/products/_bulk
{ "index": { "_id": 1 }}
{ "price" : 10, "productID" : "XHDK-A-1293-#fJ3" }
{ "index": { "_id": 2 }}
{ "price" : 20, "productID" : "KDKE-B-9947-#kL5" }
{ "index": { "_id": 3 }}
{ "price" : 30, "productID" : "JODL-X-1937-#pV7" }
{ "index": { "_id": 4 }}
{ "price" : 30, "productID" : "QQPX-R-3956-#aD8" }
```

对应的 SQL：

```sql
SELECT document
FROM   products
WHERE  price = 20
```

DSL 中我们用 **`term` 过滤器**实现同样的事。**`term` 过滤器会查找我们设定的准确值，它接受一个字段名和我们希望查找的值**：

```json
{
    "term" : {
        "price" : 20
    }
}
```

> [!warning] 核心考点
> **`term` 过滤器本身并不能起作用。搜索 API 需要得到一个查询语句，而不是一个过滤器。** 为了使用 `term` 过滤器，**我们需要将它包含在一个过滤查询语句（`filtered`）中**：

```bash
GET /my_store/products/_search
{
    "query" : {
        "filtered" : {  // filtered 查询同时接受 query 与 filter。
            "query" : {
                "match_all" : {}  // match_all 用来匹配所有文档，这是默认行为
            },
            "filter" : {
                "term" : {  // 注意它在 filter 分句中的位置。
                    "price" : 20
                }
            }
        }
    }
}
```

```json
"hits" : [
    {
        "_index" : "my_store",
        "_type" :  "products",
        "_id" :    "2",
        "_score" : 1.0, // 过滤器不会执行计分和计算相关性。分值由 match_all 查询产生，所有文档一视同仁，所有每个结果的分值都是 1
        "_source" : { "price" : 20, "productID" : "KDKE-B-9947-#kL5" }
    }
]
```

##### 11.2.3 用于文本的 term 过滤器（**经典陷阱**）

```bash
GET /my_store/products/_search
{
    "query" : {
        "filtered" : {
            "filter" : {
                "term" : {
                    "productID" : "XHDK-A-1293-#fJ3"
                }
            }
        }
    }
}
```

> [!warning] **有点出乎意料：我们没有得到任何结果值！**

**为什么呢？问题不在于 `term` 查询；而在于数据被索引的方式。** 用 analyze API 看 `productID` 被分解成什么：

```bash
GET /my_store/_analyze?field=productID
XHDK-A-1293-#fJ3
```

```json
{
  "tokens" : [ {
    "token" : "xhdk",  "start_offset" : 0,  "end_offset" : 4,  "type" : "<ALPHANUM>", "position" : 1
  }, {
    "token" : "a",     "start_offset" : 5,  "end_offset" : 6,  "type" : "<ALPHANUM>", "position" : 2
  }, {
    "token" : "1293",  "start_offset" : 7,  "end_offset" : 11, "type" : "<NUM>",      "position" : 3
  }, {
    "token" : "fj3",   "start_offset" : 13, "end_offset" : 16, "type" : "<ALPHANUM>", "position" : 4
  } ]
}
```

**三处破坏**：

| # | 现象 |
|---|---|
| ① | **我们得到了四个分开的表征，而不是一个完整的表征** |
| ② | **所有的字符都被转为了小写** |
| ③ | **我们失去了连字符和 `#` 符号** |

→ **所以当我们用 `XHDK-A-1293-#fJ3` 来查找时，得不到任何结果，因为这个表征不在我们的倒排索引中。相反，那里有上面列出的四个表征。**

**解法**：**通过设置这个字段为 `not_analyzed` 来告诉 ES 它包含一个准确值。** 但**必须先删除旧索引（因为它包含了错误的映射）**，再创建正确映射的索引：

```bash
DELETE /my_store  // 必须首先删除索引，因为我们不能修改已经存在的映射。

PUT /my_store // 删除后，我们可以用自定义的映射来创建它。
{
    "mappings" : {
        "products" : {
            "properties" : {
                "productID" : {
                    "type" : "string",
                    "index" : "not_analyzed" // 这里我们明确表示不希望 productID 被分析。
                }
            }
        }
    }
}
```

然后重新索引文档（bulk 同上）。**现在我们的 `term` 过滤器将按预期工作。**

> [!note] 记忆锚点
> **`term` 查不到 ≠ term 坏了，而是"索引里存的词"和"你查的词"不一样。** 排查第一步永远是 **`GET /<index>/_analyze?field=<field>`**。

##### 11.2.4 内部过滤操作

**ES 在内部会通过一些操作来执行一次过滤**：

| 步骤 | 说明 |
|---|---|
| ① **查找匹配文档** | **`term` 过滤器在倒排索引中查找词 `XHDK-A-1293-#fJ3`，然后返回包含那个词的文档列表。** 本例中只有文档 1 |
| ② **创建字节集（bitset）** | **过滤器将创建一个字节集——一个由 1 和 0 组成的数组——描述哪些文档包含这个词。匹配的文档得到 1 字节。在我们的例子中，字节集将是 `[1,0,0,0]`** |
| ③ **缓存字节集** | **最后，字节集被储存在内存中，以使我们能用它来跳过步骤 1 和 2。这大大地提升了性能，让过滤变得非常的快** |

##### 11.2.5 filter 与 query 的执行顺序

> [!note] 核心考点
> **当执行 `filtered` 查询时，`filter` 会比 `query` 早执行。结果字节集会被传给 `query` 来跳过已经被排除的文档。这种过滤器提升性能的方式：查询更少的文档意味着更快的速度。**

#### 11.3 组合过滤

现实中你可能需要**过滤多个值或字段**。例如这句 SQL：

```sql
SELECT product
FROM   products
WHERE  (price = 20 OR productID = "XHDK-A-1293-#fJ3")
  AND  (price != 30)
```

→ **需要 `bool` 过滤器。这是以其他过滤器作为参数的组合过滤器，将它们结合成多种布尔组合。**

##### 11.3.1 布尔过滤器

```json
{
   "bool" : {
      "must" :     [],
      "should" :   [],
      "must_not" : [],
   }
}
```

| 分句 | 语义 |
|---|---|
| **`must`** | **所有分句都必须匹配，与 `AND` 相同** |
| **`must_not`** | **所有分句都必须不匹配，与 `NOT` 相同** |
| **`should`** | **至少有一个分句匹配，与 `OR` 相同** |

- **`bool` 过滤器的每个部分都是可选的**（例如，你可以只保留一个 `must` 分句），**而且每个部分可以包含一到多个过滤器。**

复制上面的 SQL：

```bash
GET /my_store/products/_search
{
   "query" : {
      "filtered" : { // 注意我们仍然需要用 filtered 查询来包裹所有条件
         "filter" : {
            "bool" : {
              "should" : [
                 { "term" : {"price" : 20}}, // 这两个 term 过滤器是 bool 过滤器的子节点，因为它们被放在 should 分句下，所以至少他们要有一个条件符合。
                 { "term" : {"productID" : "XHDK-A-1293-#fJ3"}}
              ],
              "must_not" : {
                 "term" : {"price" : 30} // 如果一个产品价值 30，它就会被自动排除掉，因为它匹配了 must_not 分句。
              }
           }
         }
      }
   }
}
```

##### 11.3.2 嵌套布尔过滤器

- **虽然 `bool` 是一个组合过滤器而且接受子过滤器，它仍然只是一个过滤器。这意味着你可以在 `bool` 过滤器中嵌套 `bool` 过滤器，实现更复杂的布尔逻辑。**

```sql
SELECT document
FROM   products
WHERE  productID      = "KDKE-B-9947-#kL5"
  OR (     productID = "JODL-X-1937-#pV7"
       AND price     = 30 )
```

```bash
GET /my_store/products/_search
{
   "query" : {
      "filtered" : {
         "filter" : {
            "bool" : {
              "should" : [
                { "term" : {"productID" : "KDKE-B-9947-#kL5"}}, 
                { "bool" : { // 因为 term 和 bool 在第一个 should 分句中是平级的，至少需要匹配其中的一个过滤器。
                  "must" : [
                    { "term" : {"productID" : "JODL-X-1937-#pV7"}},  // must 分句中有两个平级的 term 分句，所以他们俩都需要匹配。
                    { "term" : {"price" : 30}}
                  ]
                }}
              ]
           }
         }
      }
   }
}
```

#### 11.4 查询多个准确值（terms）

- **`term` 过滤器在查询单个值时很好用，但是你可能经常需要搜索多个值**（比如寻找 20 或 30 元的文档）。
- → 用 **`terms` 过滤器**。**`terms` 过滤器是 `term` 过滤器的复数版本。**

```bash
GET /my_store/products/_search
{
    "query" : {
        "filtered" : {
            "filter" : {
                "terms" : { // 放置在 filtered 查询中
                    "price" : [20, 30]
                }
            }
        }
    }
}
```

#### 11.5 包含，而不是相等

> [!warning] 核心考点（极易考）
> **理解 `term` 和 `terms` 是"包含（contains）"操作，而不是"相等（equals）"操作。**

假如你有一个 `term` 过滤器 `{ "term" : { "tags" : "search" } }`，**它将匹配下面两个文档**：

```json
{ "tags" : ["search"] }
{ "tags" : ["search", "open_source"] }  //虽然这个文档除了 search 还有其他短语，它还是被返回了
```

**原因**（看倒排索引）：

| Token | DocIDs |
|---|---|
| `open_source` | 2 |
| `search` | 1,2 |

- **当执行 `term` 过滤器来查询 `search` 时，它直接在倒排索引中匹配值并找出相关的 ID。文档 1 和文档 2 都包含 `search`，所以他们都作为结果集返回。**

> [!note] 为什么不做"完全相等"？
> **倒排索引的特性让完全匹配一个字段变得非常困难。你将如何确定一个文档只能包含你请求的短语？你将在索引中找出这个短语，解出所有相关文档 ID，然后扫描索引中每一行来确定文档是否包含其他值。由此可见，这将变得非常低效和开销巨大。**
> **因此，`term` 和 `terms` 是"必须包含"操作，而不是"必须相等"。**

##### 11.5.1 完全匹配的做法

**假如你真的需要完全匹配这种行为，最好是通过添加另一个字段来实现。在这个字段中，你索引原字段包含值的个数。**

```json
{ "tags" : ["search"], "tag_count" : 1 }
{ "tags" : ["search", "open_source"], "tag_count" : 2 }
```

```bash
GET /my_index/my_type/_search
{
    "query": {
        "filtered" : {
            "filter" : {
                 "bool" : {
                    "must" : [
                        { "term" : { "tags" : "search" } }, // 找出所有包含 search 短语的文档
                        { "term" : { "tag_count" : 1 } } // 但是确保文档只有一个标签
                    ]
                }
            }
        }
    }
}
```

→ **这将匹配只有一个 `search` 标签的文档，而不是匹配所有包含了 `search` 标签的文档。**

> [!tip] 现代做法
> 现代 ES 更常用 **`token_count` 类型字段**（见 6.5.2 ⑧）自动维护计数，不必在应用层自己算 `tag_count`。

#### 11.6 范围

##### 11.6.1 range 过滤器

```sql
SELECT document FROM products WHERE price BETWEEN 20 AND 40
```

```json
"range" : {
    "price" : {
        "gt" : 20,
        "lt" : 40
    }
}
```

| 选项 | 含义 |
|---|---|
| **`gt`** | **> 大于** |
| **`lt`** | **< 小于** |
| **`gte`** | **>= 大于或等于** |
| **`lte`** | **<= 小于或等于** |

```bash
GET /my_store/products/_search
{
    "query" : {
        "filtered" : {
            "filter" : {
                "range" : {
                    "price" : { "gte" : 20, "lt"  : 40 }
                }
            }
        }
    }
}
```

##### 11.6.2 日期范围与日期数学

```json
"range" : {
    "timestamp" : {
        "gt" : "2014-01-01 00:00:00",
        "lt" : "2014-01-07 00:00:00"
    }
}
```

**① 日期数学（date math）** —— 找最近一小时的文档：

```json
"range" : {
    "timestamp" : {
        "gt" : "now-1h"
    }
}
```

> **这个过滤器将始终能找出所有时间戳大于当前时间减 1 小时的文档，让这个过滤器像移窗一样通过你的文档。**

**② 对实际日期做数学运算** —— **只要在日期后加上双竖线 `||`，就能使用日期数学表达式了**：

```json
"range" : {
    "timestamp" : {
        "gt" : "2014-01-01 00:00:00",
        "lt" : "2014-01-01 00:00:00||+1M" // 早于 2014 年 1 月 1 号加一个月
    }
}
```

##### 11.6.3 字符串范围

- **`range` 过滤器也可以用于字符串。字符串范围根据字典（lexicographical）或字母顺序来计算。**

```
5, 50, 6, B, C, a, ab, abb, abc, b
```

> **倒排索引中的短语按照字典顺序排序，这也是为什么字符串范围使用这个顺序。**

```json
"range" : {
    "title" : { "gte" : "a", "lt" :  "b" }
}
```

> [!warning] 性能红线
> **数字和日期字段的索引方式让它们在计算范围时十分高效。但对于字符串来说却不是这样。**
> **为了在字符串上执行范围操作，ES 会在这个范围内的每个短语执行 `term` 操作。这比日期或数字的范围操作慢得多。**
> **字符串范围适用于一个基数较小的字段（一个唯一短语个数较少的字段）。你的唯一短语数越多，搜索就越慢。**

#### 11.7 处理 Null 值

##### 11.7.1 存在性问题

> [!question] 如果一个字段没有值，它是怎么储存在倒排索引中的？
> **这是一个取巧的问题，因为答案是它根本没有存储。**
> **倒排索引是表征和包含它们的文档的一个简单列表。假如一个字段不存在，它就没有任何表征，也就意味着它无法被倒排索引的数据结构表达出来。**
> **`null`、`[]`（空数组）和 `[null]` 是相等的。它们都不存在于倒排索引中！**

##### 11.7.2 exists 过滤器

索引示例文档：

```bash
POST /my_index/posts/_bulk
{ "index": { "_id": "1"              }}
{ "tags" : ["search"]                }   // tags 字段有一个值
{ "index": { "_id": "2"              }}
{ "tags" : ["search", "open_source"] }  // tags 字段有两个值
{ "index": { "_id": "3"              }}
{ "other_field" : "some data"        }  // tags 字段不存在
{ "index": { "_id": "4"              }}
{ "tags" : null                      }  // tags 字段被设为 null
{ "index": { "_id": "5"              }}
{ "tags" : ["search", null]          }  // tags 字段有一个值和一个 null
```

`tags` 字段的倒排索引：

| Token | DocIDs |
|---|---|
| `open_source` | 2 |
| `search` | **1, 2, 5** |

```sql
SELECT tags FROM posts WHERE tags IS NOT NULL
```

```bash
GET /my_index/posts/_search
{
    "query" : {
        "filtered" : {
            "filter" : {
                "exists" : { "field" : "tags" }
            }
        }
    }
}
```

> [!note] 关键点
> **文档 5 虽然包含了一个 null 值，仍被返回了。这个字段存在是因为一个有值的标签被索引了，所以 null 对这个过滤器没有影响。**

##### 11.7.3 missing 过滤器

**`missing` 过滤器本质上是 `exists` 的反义词：它返回没有特定字段值的文档。**

```sql
SELECT tags FROM posts WHERE tags IS  NULL
```

```bash
GET /my_index/posts/_search
{
    "query" : {
        "filtered" : {
            "filter": {
                "missing" : { "field" : "tags" }
            }
        }
    }
}
```

##### 11.7.4 什么时候 null 才表示 null

- 有时你需要**能区分一个字段是没有值，还是被设置为 null**。**用上面见到的默认行为无法区分这一点，数据都不存在了。**
- 解法：**我们可以将明确的 null 值用我们选择的占位符来代替。**
- **当指定字符串、数字、布尔值或日期字段的映射时，你可以设置一个 `null_value` 来处理明确的 null 值。没有值的字段仍将被排除在倒排索引外。**

**选定 `null_value` 的两条准则**：

| # | 准则 |
|---|---|
| ① | **它与字段的类型匹配**——**你不能在 `date` 类型的字段中使用字符串 `null_value`** |
| ② | **它需要能与这个字段可能包含的正常值区分开来，以避免真实值和 null 值混淆** |

##### 11.7.5 对象的 exists/missing

- **`exists` 和 `missing` 过滤器同样能在内联对象上工作，而不仅仅是核心类型。你可以检查 `name.first` 和 `name.last` 的存在性，也可以检查 `name` 的。**

```json
{
   "name" : { "first" : "John", "last" :  "Smith" }
}
```

**对象会被转换为内部扁平化的键值结构**：

```json
{
   "name.first" : "John",
   "name.last"  : "Smith"
}
```

> [!note] 核心机制
> **我们是怎么使用 `exists` 或 `missing` 来检测 `name` 字段的呢？这个字段并没有真正存在于倒排索引中。**
> 原因是像这样的一个过滤器 `{ "exists" : { "field" : "name" } }` **实际是这样执行的**：

```json
{
    "bool": {
        "should": [
            { "exists": { "field": { "name.first" }}},
            { "exists": { "field": { "name.last"  }}}
        ]
    }
}
```

> **同样这意味着假如 `first` 和 `last` 都为空，那么 `name` 就是不存在的。**

#### 11.8 关于缓存

##### 11.8.1 缓存的字节集

- **过滤器的核心是一个字节集来表示哪些文档符合这个过滤器。ES 主动缓存了这些字节集留作以后使用。一旦缓存后，当遇到相同的过滤时，这些字节集就可以被重用，而不需要重新运算整个过滤。**

> [!note] 核心考点：增量更新
> **缓存的字节集很"聪明"：它们会增量更新。你索引中添加了新的文档，只有这些新文档需要被添加到已存的字节集中，而不是一遍遍重新计算整个缓存的过滤器。**
> **过滤器和整个系统的其他部分一样是实时的，你不需要关心缓存的过期时间。**

##### 11.8.2 独立的过滤缓存

- **每个过滤器都被独立计算和缓存，而不管它们在哪里使用。**
- **如果两个不同的查询使用相同的过滤器，则会使用相同的字节集。同样，如果一个查询在多处使用同样的过滤器，只有一个字节集会被计算和重用。**

```json
"bool": {
   "should": [
      { "bool": {
            "must": [
               { "term": { "folder": "inbox" }}, <1>
               { "term": { "read": false }}
            ]
      }},
      { "bool": {
            "must_not": {
               "term": { "folder": "inbox" } <1>
            },
            "must": {
               "term": { "important": true }
            }
      }}
   ]
}
```

> **标记为 `<1>` 这两个过滤器相同，而且会使用同一个字节集。**

##### 11.8.3 控制缓存

| 过滤器类型 | 是否缓存 | 原因 |
|---|---|---|
| **枝叶过滤器**（如 `term`） | **会被缓存** | **枝叶过滤器需要在硬盘中检索倒排索引，所以缓存它们是有意义的** |
| **组合过滤器**（如 `bool`） | **不会被缓存** | **组合过滤器使用快捷的字节逻辑来组合它们内部条件生成的字节集结果，所以每次重新计算它们也是很高效的** |

**例外：默认不缓存的枝叶过滤器**

> [!warning] 核心考点：日期范围
> **使用 `now` 方法的日期范围（例如 `"now-1h"`），结果值精确到毫秒。每次这个过滤器执行时，`now` 返回一个新的值。老的过滤器将不再被使用，所以默认缓存是被禁用的。**
> **然而，当 `now` 被取整时（例如，`now/d` 取最近一天），缓存默认是被启用的。**

**用 `_cache` 覆盖默认策略**：

```json
{
    "range" : {
        "timestamp" : {
            "gt" : "2014-01-02 16:15:14" <1>
        },
        "_cache": false  // 在这个过滤器上禁用缓存
    }
}
```

#### 11.9 过滤顺序

> [!tip] 核心原则（两条）
> 1. **在 `bool` 条件中过滤器的顺序对性能有很大的影响。更详细的过滤条件应该被放置在其他过滤器之前，以便在更早的排除更多的文档。**
>    **例：假如条件 A 匹配 1000 万个文档，而 B 只匹配 100 个文档，那么需要将 B 放在 A 前面。**
> 2. **缓存的过滤器非常快，所以它们需要被放在不能缓存的过滤器之前。**

**案例：只对近一个小时的事件感兴趣**

```bash
GET /logs/2014-01/_search
{
    "query" : {
        "filtered" : {
            "filter" : {
                "range" : {
                    "timestamp" : { "gt" : "now-1h" }
                }
            }
        }
    }
}
```

> **这个过滤条件没有被缓存，因为它使用了 `now` 方法，这个值每毫秒都在变化。**

**优化：组合一个可缓存的过滤器**

```json
"bool": {
    "must": [
        { "range" : {
            "timestamp" : {
                "gt" : "now-1h/d" // 这个过滤器被缓存了，因为它使用了取整到昨夜凌晨 now 条件。
            }
        }},
        { "range" : {
            "timestamp" : {
                "gt" : "now-1h" // 这个过滤器没有被缓存，因为它没有对 now 取整。
            }
        }}
    ]
}
```

> [!note] 原理与顺序
> **得益于第一个过滤器，第二个过滤器只需要检测当天的文档就行。**
> **这些条件的排序很重要。上面的实现能正常工作是因为"自从昨晚凌晨"条件比"最近一小时"条件位置更前。假如它们用别的方式组合，那么"最近一小时"条件还是需要检测所有的文档，而不仅仅是昨夜以来的文档。**

#### 11.10 补充：评分、脚本、加权、同义词（原书 5.1~5.6）

> [!info] 说明
> 本节为原语料中的**补充内容**，编号沿用原文的 **5.1 ~ 5.6**（与本章 11.x 编号体系不同），此处**按原文编号如实保留**。
> **语料缺失说明**：原文**直接从 5.2.4 跳到 5.4**，**5.3 缺失**，此处如实标注，不做补全。

##### 11.10.1 Apache Lucene 评分简介（原 5.1）

**① 当文档被匹配时（5.1.1）**：

- **Lucene 返回文档时，意味着文档与我们发送的查询匹配，并且对该文档已给出一个分数。得分越高，从搜索引擎角度看文档越相关。**
- **然而，两个不同的查询对同一文档计算不同的分数，因此在查询之间比较通常没什么意义。**

**影响文档评分的因素（三条）**：

| # | 因素 |
|---|---|
| ① | **匹配的词条越罕见，文档的得分越高** |
| ② | **文档的字段越小，文档的得分越高** |
| ③ | **字段的加权越高，文档的得分越高** |

##### 11.10.2 Elasticsearch 的脚本功能（原 5.2）

**一般使用脚本都会有 3 个属性**：

| 属性 | 说明 |
|---|---|
| **`script`** | **此属性包含实际的脚本代码** |
| **`lang`** | **这个属性定义了提供脚本语言的字段。如果省略，ES 假定 `mvel`** |
| **`params`** | **此对象包含参数及其值。每个定义的参数可以通过指定参数名称在脚本中使用。这样编写代码更干净，并且可以缓存，它比嵌入常数的代码执行更快** |

**① 脚本执行过程中可用的对象（5.2.1）**：

| 阶段 | 可用对象 | 说明 |
|---|---|---|
| **搜索过程中** | **`_doc`** | **`org.elasticsearch.search.lookup.DocLookup` 对象的实例，通过它可以访问当前找到的文档，附带计算的得分和字段的值** |
| | **`_source`** | **`org.elasticsearch.search.lookup.SourceLooup` 对象的实例，通过它可以访问当前文档的 source，以及定义在 source 中的值** |
| | **`_fields`** | **`org.elasticsearch.search.lookup.FieldsLookup` 对象的实例，通过它可以访问文档的所有字段** |
| **文档更新过程中** | **`ctx`** | **ES 只通过 `_source` 属性公开了 `ctx` 对象，通过它可以访问当前文档** |

> [!warning] 原文笔误标注
> 类名原文写作 **`SourceLooup`**（少了 `k`），正确应为 **`SourceLookup`**。

**② 使用其他语言（5.2.3）**：

- **脚本中使用 MVEL 是一个简单的解决方案，但还可以选择 javascript、python、groovy 等。使用其他语言前，需要先安装插件**：

```bash
bin/plugin -install elasticsearch/elasticsearch-lang-javascript/2.0.0.RC1
```

```json
{
	"query": { "match_all": {} }
},
"sort": {
	"_script": {
		"script": "doc.tags.values.length>0?doc.tags.values[0]:'\u9999';"
		"lang": "javascript",
		"type": "string",
		"order": "asc"
	}
}
```

**③ 使用自定义脚本库（5.2.4）**：

- **当使用大型脚本时，一般最好将其放到文件中，并仅在 API 请求中引用。应该把脚本文件放到 ES 的 `config/scripts` 目录中**，假设命名为 **`text_sort.js`**。**文件的扩展名应该指示用于脚本的语言。**

```javascript
doc.tags.values.length>0?doc.tags.values[0]:'\u9999';
```

```json
"sort": {
	"_script": {
		"script": "text_sort"
		"type": "string",
		"order": "asc"
	}
}
```

> **使用 `text_sort` 作为脚本名称，可以省略 `"lang": "javascript"`，ES 从文件扩展名判断它。**

**④ 使用本地（native）代码** —— **如果觉得脚本太慢，ES 允许使用 java 类。**

**工厂实现类**（必须实现 `NativeScriptFactory` 接口，其 `newScript()` 方法接受定义在 API 请求中的参数，返回脚本的一个实例）：

```java
import java.util.Map;
import org.elasticsearch.common.Nullable;
import org.elasticsearch.script.ExecutableScript;
import org.elasticsearch.script.NativeScriptFactory;

public class HashCodeSortNativeScriptFactory implements NativeScriptFactory {
	@Override
	public ExecutableScript newScript(@Nullable Map<String, Object> params) {
		return new HashCodeSortScript(params);
	}
}
```

**实现本地脚本**（继承 `AbstractSearchScript`）：

```java
import  org.elasticsearch.script.AbstractSearchScript;
public class HashCodeSortScript extends AbstractSearchScript {
	private String field = "name";
	
	public HashCodeSortScript(Map<String, Object> params) {
		if (params != null && params.containsKey("field")) {
			this.field = params.get("field").toString();
		}
	}
	
	@Override
	public Object run() {
		Object value = source().get(field);
		if (value != null) {
			return value.hashCode();
		}
		return 0;
	}
}
```

> **`run()` 方法从当前文档中得到适当的值，`source()` 和非本地脚本中的 `_source` 一样，同样也有 `doc()` 和 `field()` 方法。**

**安装脚本**：

1. **把已编译的类封装成 jar 包，放在 ES 的 `lib` 目录。**
2. **注册脚本**——通过 Setting API 调用实现，或在 `elasticsearch.yml` 添加一行：

```yaml
script.native.native_sort.type:
	pl.solr.elasticsearch.example.scripts.HashCodeSortNativeScriptFactory
```

> **`native_sort` 是在请求期间使用的脚本名称，它将会传递给 `script` 参数，此属性的值是工厂实现的完整类，它将用来初始化脚本。最后，需要重启 ES。**

**执行脚本**：

```json
"sort": {
	"_script": {
		"script": "native_sort"
		"params": { "field": "otitle" },
		"lang": "native",
		"type":"string",
		"order": "asc"
	}
}
```

> [!warning] 已废弃
> **MVEL / Groovy / JavaScript / Python 脚本引擎均已从现代 ES 中移除**（安全沙箱原因），**native Java 脚本也已移除**。现代唯一内置脚本语言是 **Painless**。

##### 11.10.3 使用查询加权影响得分（原 5.4）

**① 加权（5.4.1）**：**加权是一个评分过程中额外使用的值。** 两种典型用途：

| 用途 | 说明 |
|---|---|
| `query` | **给定查询是复杂查询的一部分，而且比其他部分都重要** |
| `field` | **有几个文档字段对用户非常重要** |

**② 为查询添加加权（5.4.2）**：假设有两个文档：

```json
{ "id": 1, "to": "John Smith", "from": "David Jones", "subject": "Top secret!" },
{ "id": 2, "to": "David Jones", "from": "John Smith", "subject": "John, read this document" }
```

```json
{
	"query": {
		"query_string": { "query": "john", "use_dis_max": false }
	}
}
```

> **两条记录都将返回，标识符等于 2 的那个将第一个返回**，这是由于 **John 分别出现在 `from` 字段和 `subject` 字段**。

**改成三字段搜索**：

```json
{
	"query": {
		"query_string": {
			"fields": ["from", "to", "subject"],
			"query": "john",
			"use_dis_max": false
		}
	}
}
```

> **第一个查询只使用一个字段 `_all`，而现在使用三个字段上搜索。在底层，ES 生成由 3 个查询组成的复杂查询：每个字段一个查询。每个查询贡献的得分取决于这个字段上找到的词条数以及这个字段的长度。**

**给字段加权**（`from^5`、`to^10`）：

```json
{
	"query": {
		"query_string": {
			"fields": ["from^5", "to^10", "subject"],
			"query": "john",
			"use_dis_max": false			
		}
	}
}
```

**③ 修改得分（5.4.3）**

**`constant_score` 查询**：**允许我们对任何过滤器或查询明确设置一个被用作得分的值，它将通过加权参数赋值给每个匹配的文档。**

```json
{
	"query": {
		"constant_score": {
			"query": {
				"query_string": { "query": "avaliable:false author:heller" }
			}
		}
	}
}
```

> **在我们的数据中有两个文档的 `avaliable` 字段为 `false`，其中一个在 `author` 字段上有值。但由于 `constant_score` 查询，ES 将在评分时忽略此信息——两个文档得分都是 1.0。**

> [!warning] 原文笔误标注
> 字段名原文写作 **`avaliable`**，应为 **`available`**（少了一个 `l`）。

**`function_score` 查询**：

> [!note]
> **这个查询在得分计算成本高昂时非常有用，因为它将计算过滤后文档的得分。**

```json
{
	"query": {
		"function_score": {
			"query": {...},
			"filter": {...},
			"functions": [
				{ "filter": {...}, "FUNCTION": {...} }
			],
			"boost_mode": "....",
			"score_mode": "..",
			"max_boost": "..",
			"boost": ".."
		}
	}
}
```

| 要点 | 说明 |
|---|---|
| ① | **`function_score` 查询可以使用查询、过滤、函数和附加参数** |
| ② | **每个函数可以有一个过滤器定义要应用的过滤结果。如果一个函数没有定义过滤器，它将应用到所有文档** |
| ③ **执行顺序** | **首先，函数匹配文档并基于 `score_mode` 参数计算得分，然后，文档的查询得分由函数计算得分数结合而成，结合时基于 `boost_mode` 参数** |

##### 11.10.4 索引时加权何时有意义（原 5.5）

- **由于加权过程已经在索引时计算，性能会好一些。**
- > [!warning] **当将 `omit_norms` 设置为 `true` 时，就不能使用索引时加权。**

**① 在输入数据中定义字段加权（5.5.1）**：

```json
{
	"title": "...",
	"author": {
		"_value": "...",
		"_boost": 10.0  // 字段加权
	}
}
```

> **该文档中 `author` 字段被加权，其他文档不变。**

**② 在映射中定义加权（5.5.2）**：

```json
{
	"mappings": {
		"book": {
			"properties": {
				"title": {"type": "string"},
				"author": {"type": "string", "boost":10.0}
			}
		}
	}
}
```

> **所有查询将对以 `author` 命名的所有字段加权。**

> [!warning] 已废弃
> **索引时加权（`_boost` / mapping 里的 `boost`）在 ES 5.0 被弃用、7.0 移除**——因为它写死在 norms 里、无法热调整。现代一律用**查询期加权**（`function_score`、`boost` 参数）。

##### 11.10.5 同义词（原 5.6）

**① 同义词过滤器（5.6.1）**：**为了使用同义词过滤器，必须定义自己的分析器。**

```json
{
	"index": {
		"analysis": {
			"analyzer": {
				"synonym": {
					"tokenizer": "whitespace",
					"filter": [ "synonym" ]
				}
			},
			"filter": {
				"synonym": {
					"type": "synonym",
					"ignore_case": true,
					"synonyms": [ "crime => criminality" ]
				}
			}
		}
	}
}
```

> [!warning] 原文自相矛盾标注
> 原文正文说"**此外，设置 `ignore_case` 为 `false` 忽略大小写**"，但**紧随其后的示例映射里写的是 `"ignore_case": true`**。**正文与示例矛盾**，且 `false` 显然不能"忽略大小写"。此处如实标注，不替原文圆过去。

**基于文件的同义词**：**为了使用文件，需要指定 `synonyms_path` 属性，而不是 `synonyms` 属性。文件路径相对于 ES 的 `config` 目录。**

```json
"filter": {
	"synonym": {
		"type": "synonym",
		"ignore_case": true,
		"synonym_path": "synonyms.txt"
	}
}
```

> [!warning] 原文笔误标注
> ① 正文说属性名是 **`synonyms_path`**，示例中写的却是 **`synonym_path`**（少了一个 `s`）。**ES 实际属性名是 `synonyms_path`**。两处不一致，如实标注。

**② 定义同义词规则（5.6.2）** —— **定义规则同 Apache Solr**：

| 规则类型 | 写法 | 说明 |
|---|---|---|
| **显示同义词** | `criminality=>crime` / `abuse=>punishment` | **允许把一个单词列表映射到其他单词**。**多个词也可以映射为一个词**：`star wars, wars=>starwars` |
| **等效同义词** | `star、wars、star wars、starwars` | **下面的定义会使所有单词可交换，可以使用其中一个词，来匹配包含其中一个单词的文档** |
| **扩展同义词** | 使用额外的 **`expand`** 属性 | 见下 |

```json
"filter": {
	"synonym": {
		"type": "synonym",
		"ignore_case": true,
		"expand": false,
		"synonyms": ["one", "two", "three"]
	}
}
```

| `expand` | ES 的解释 | 含义 |
|---|---|---|
| **`false`** | **`one, two, three => one`** | **这意味着 `one`、`two`、`three` 将被更改为 `one`** |
| **`true`** | **`one, two, three => one, two, three`** | **这意味着左侧每个单词将扩展为右侧的所有单词** |

> [!warning] 原文笔误标注
> 等效同义词的例子原文写作 **`cirme`**（"如果要 criminality 映射到 cirme"），应为 **`crime`**。

**③ 查询或索引时的同义词扩展（5.6.3）**：

| 时机 | 代价 |
|---|---|
| **索引期间使用** | **在每个同义词更改后，需要重新索引数据**，因为它们需要重新应用到所有文档 |
| **仅查询时使用** | **可以更新同义词列表**（无需重新索引） |

> [!tip] 实践建议
> 折中方案：**索引期用"扩展"（expand=true）覆盖召回，查询期用"收缩"（只查主词）避免词频被稀释**。两者对 IDF/**相关性评分** 的影响不同，这是同义词调优的核心权衡。

> [!question] 第 11 章自测
> 1. 结构化搜索的结果语义是什么？为什么必须用过滤器？
> 2. `term` 查 `productID` 查不到的三个原因？排查第一步用什么 API？
> 3. 过滤内部三步（查找 → 字节集 → 缓存）？`filtered` 中 filter 和 query 谁先执行？
> 4. `bool` 的 `must`/`must_not`/`should` 分别对应什么 SQL 关键字？
> 5. 为什么 `term` 是"包含"而非"相等"？如何做到完全匹配？
> 6. range 的四个操作符？日期数学 `now-1h`、`||+1M` 各是什么意思？字符串范围的性能问题？
> 7. `null`、`[]`、`[null]` 在倒排索引里等价吗？`exists` 对文档 5（`["search", null]`）返回什么？
> 8. 对象上做 `exists` 时 ES 内部会展开成什么查询？
> 9. 哪些过滤器默认被缓存、哪些不被缓存？`now-1h` 与 `now-1h/d` 的缓存差异？
> 10. 过滤顺序的两条原则？"最近一小时"那个优化案例为什么顺序重要？
> 11. Lucene 评分的三个影响因素？`function_score` 中 `score_mode` 与 `boost_mode` 分别作用于哪一步？

### 第 12 章 全文搜索

> [!abstract] 本章主线
> **`match` 是最常用的查询。它是一个高级的全文搜索查询，它知道如何辨别并处理全文搜索查询和精确匹配查询。**
> 本章讲清三件事：**match 内部怎么执行 → 多词查询如何控制精度（`operator` / `minimum_should_match`）→ bool 组合查询的分数怎么算**，最后落到**分析器在索引期/查询期的一致性**。

#### 12.1 匹配查询（match）

| 要点 | 说明 |
|---|---|
| 地位 | **`match` 查询是最常用的查询** |
| 能力 | **它是一个高级的全文搜索查询，它知道如何辨别并处理全文搜索查询和精确匹配查询** |
| 主要用途 | **`match` 的主要用途为全文匹配查询** |

#### 12.2 一个单词查询

```bash
GET /my_index/my_type/_search
{
    "query": {
        "match": {
            "title": "QUICK!"
        }
    }
}
```

**ES 以如下 4 个步骤执行上述查询**（原文写作"如下不步骤"，漏了"几"字）：

| 步骤 | 说明 |
|---|---|
| ① **检查字段的类型** | `title` 字段是一个 **analyzed 字符串类型**，这意味着**查询字符串（`QUICK!`）也需要被分析** |
| ② **分析查询字符串** | 查询字符串 `QUICK!` 被传递给 **standard analyzer**，它会**将其转换为 `quick`**。**因为只有一个断词，`match` 查询被执行为一个低级别的 `term` 查询** |
| ③ **查询匹配的文档** | **`term` 查询快速查找 `quick` 在反向索引中，并获取所有包含该 term 的文档** |
| ④ **给文档评分** | **a. 检索词频率  b. 反向文档频率  c. 字段长度准则** |

结果：

```json
"hits": [
 { "_id": "1", "_score": 0.5,        "_source": { "title": "The quick brown fox" }},
 { "_id": "3", "_score": 0.44194174, "_source": { "title": "The quick brown fox jumps over the quick dog" }},
 { "_id": "2", "_score": 0.3125,     "_source": { "title": "The quick brown fox jumps over the lazy dog" }}
]
```

| 现象 | 原因 |
|---|---|
| **文档 3 比文档 2 相关性高** | **因为 `quick` 出现两次**（TF 更高） |
| **文档 1 最高** | **因为 `title` 字段更短**（fieldNorm 更高） |

> [!note] 核心考点：TF 与 fieldNorm 的对抗
> 文档 3 里 `quick` 出现 2 次（TF 高）但字段也长（fieldNorm 低）；文档 1 只出现 1 次但字段最短。**最终文档 1 胜出** → **字段长度准则是"除以长度"，在本例中压过了 TF**。

#### 12.3 多词查询

##### 12.3.1 match 多词查询的内部实现

```bash
GET /my_index/my_type/_search
{
    "query": {
        "match": {
            "title": "BROWN DOG!"
        }
    }
}
```

```json
{
  "hits": [
     { "_id": "4", "_score": 0.73185337, "_source": { "title": "Brown fox brown dog" }},
     { "_id": "2", "_score": 0.47486103, "_source": { "title": "The quick brown fox jumps over the lazy dog" }},
     { "_id": "3", "_score": 0.47486103, "_source": { "title": "The quick brown fox jumps over the quick dog" }},
     { "_id": "1", "_score": 0.11914785, "_source": { "title": "The quick brown fox" }}
  ]
}
```

| 排名 | 原因 |
|---|---|
| (1) 文档 4 最高 | **因为它包含 `brown` 两次和 `dog` 一次** |
| (2) 文档 2 和 3 相同 | **`brown` 和 `dog` 都只包含一次，并且它们的 `title` 字段长度一致，因此相关性一样** |
| (3) 文档 1 最低 | **没有包含 `dog`** |

**内部机制**：

> **因为不得不查询两个词，"dog" 和 "brown"，ES 内部将其转换为两个 `term` 查询，将它们单独的结果合并为一个结果。它将两个 `term` 查询转换为一个 `bool` 查询——只要文档包含其中一个词就会被查询到。**

```json
{
  "bool": {
    "should": [
      { "term": { "title": "brown" }},
      { "term": { "title": "fox"   }}
    ]
  }
}
```

> [!warning] 原文笔误标注
> 上例查询的是 **`"BROWN DOG!"`**，但等价的 bool 里写的却是 **`"fox"`** 而不是 **`"dog"`**。**这是原文/语料的明显笔误**，正确应为 `{ "term": { "title": "dog" }}`。

##### 12.3.2 提高准确性（`operator`）

**假设不想像上面默认的查询方式使用 OR，而是使用 AND 对待多词查询。** **`match` 查询接受一个操作符 `or` 作为默认，可以改变为 `and`**：

```bash
GET /my_index/my_type/_search
{
    "query": {
        "match": {
            "title": {      (1)
                "query":    "BROWN DOG!",
                "operator": "and"
            }
        }
    }
}
```

→ **上述查询查出的文档必须同时包含 `brown` 和 `dog`。**

> [!warning] 原文笔误标注
> 本节的"等价于"示例写作 `{"match": {"title": {"query": "brown fox", "operator": "and"}}}` —— **查询词从 `BROWN DOG!` 变成了 `brown fox`**，与上文不一致。此处如实标注。

##### 12.3.3 控制准确性（`minimum_should_match`）

**有时当在查询时，想排除多个词中的一些词不进行相关性评分，此时可以用 `minimum_should_match`** —— **它允许指定 term 的数量，这些数量的分词必须合理地打分用于匹配一个文档。**

> [!tip] 为什么用百分比
> **一般指定百分比，因为无法确定需要查询的词的个数。**

```bash
GET /my_index/my_type/_search
{
  "query": {
    "match": {
      "title": {
        "query":                "quick brown dog",
        "minimum_should_match": "75%"
      }
    }
  }
}
```

等价的 bool：

```json
{
  "bool": {
    "should": [
      { "term": { "title": "brown" }},
      { "term": { "title": "fox"   }},
      { "term": { "title": "quick" }}
    ],
    "minimum_should_match": 2  // 75%向下舍入为2
  }
}
```

> [!warning] 原文笔误标注（两处）
> ① 正文说"**表示多个词中，至少一个分词可以匹配文档**"，但 `75%` 向下舍入是 **2**，应该是"**至少 2 个分词匹配**"——**正文描述与示例矛盾**。
> ② 等价 bool 里再次出现 **`fox`**（查询串是 `quick brown dog`），应为 **`dog`**。
> 以上如实标注。

#### 12.4 组合查询

- **组合查询不但决定是否包含一个文档，还会找到文档的相关性。**

```bash
GET /my_index/my_type/_search
{
  "query": {
    "bool": {
      "must":     { "match": { "title": "quick" }},
      "must_not": { "match": { "title": "lazy"  }},
      "should": [
                  { "match": { "title": "brown" }},
                  { "match": { "title": "dog"   }}
      ]
    }
  }
}
```

- 语义：**文档的 `title` 域包含 `quick` 但不包含 `lazy`；`should` 表示不要求同时包含 `brown` 和 `dog`，两者之一就可以，如果同时包含，会有更高相关性。**

```json
{
  "hits": [
     { "_id": "3", "_score": 0.70134366, "_source": { "title": "The quick brown fox jumps over the quick dog" }},
     { "_id": "1", "_score": 0.3312608,  "_source": { "title": "The quick brown fox" }}
  ]
}
```

> 文档 3 **比文档 1 得分更高，因为它同时包含 `brown` 和 `dog`**。

##### 12.4.1 分数计算

> [!note] 核心考点（bool 评分公式）
> **`bool` 查询将所有的 `must` 和 `should` 的子查询的分数相加后，乘以匹配的子句，再除以 `must` 和 `should` 子句的总数量。**
> **`must_not` 不影响打分，它们唯一的作用是排除一些文档。**

$$\text{score} = \frac{\sum(\text{所有 must/should 子查询得分}) \times (\text{匹配的子句数})}{\text{must 和 should 子句总数}}$$

##### 12.4.2 控制精确度

| 规则 | 说明 |
|---|---|
| ① | **所有 `must` 子句必须匹配，所有 `must_not` 必须不匹配。但是多少的 `should` 子句应该被匹配？默认的，没有一个 `should` 子句需要被匹配** |
| ② 唯一例外 | **如果没有 `must` 子句，至少一个 `should` 应该被匹配** |
| ③ | **可以改变多少 `should` 子句需要被匹配**（用 `minimum_should_match`） |

```bash
GET /my_index/my_type/_search
{
  "query": {
    "bool": {
      "should": [
        { "match": { "title": "brown" }},
        { "match": { "title": "fox"   }},
        { "match": { "title": "dog"   }}
      ],
      "minimum_should_match": 2 // 表示文档的 title 字段只需要包含 brown & fox 或 brown & dog 或 fox & dog，就认为可以被匹配
    }
  }
}
```

#### 12.5 增加子句（should 提升得分 + boost）

```bash
GET /_search
{
    "query": {
        "bool": {
            "must": {
                "match": {
                    "content": { 
                        "query":    "full text search",
                        "operator": "and"
                    }
                }
            },
            "should": [ // 如果 content 域包含 Elasticsearch 或 Lucene，文档会得到一个更高的得分
                { "match": { "content": "Elasticsearch" }},
                { "match": { "content": "Lucene"        }}
            ]
        }
    }
}
```

**更多的 `should` 子句匹配，文档得分更高。**

**用 `boost` 加权** —— **当全文查询时，想对固定关键字如 "Lucene" 和 "Elasticsearch" 增加相关性得分，可以使用 `boost`，默认为 1。它代表相关性得分权重。**

```bash
GET /_search
{
    "query": {
        "bool": {
            "must": {
                "match": {  (1)
                    "content": { "query": "full text search", "operator": "and" }
                }
            },
            "should": [
                { "match": { "content": { "query": "Elasticsearch", "boost": 3 (2) }}},
                { "match": { "content": { "query": "Lucene",        "boost": 2 (3) }}}
            ]
        }
    }
}
```

> [!warning] 核心考点：boost 不是线性的
> **`boost` 可以通过设置大于 1 的值增加权重，也可以设置 `0~1` 的值来减少权重。增加和减少不是线性的——意味着 `boost=2` 不会是双倍的 `_score` 得分。**
> （因为 boost 参与的是 TF/IDF 乘子，最后还要做归一化。）

#### 12.6 控制分析

##### 12.6.1 例子：`title` vs `english_title`

**确保在索引时使用的分析方法和查询时对查询字符串使用的分析方法一致是很重要的。**

```bash
PUT /my_index/_mapping/my_type
{
    "my_type": {
        "properties": {
            "english_title": {
                "type":     "string",
                "analyzer": "english"
            }
        }
    }
}
```

```bash
GET /my_index/_analyze?field=my_type.title         // 对 Foxes 使用标准分析器，返回 foxes
Foxes

GET /my_index/_analyze?field=my_type.english_title // 对 Foxes 使用 english 分析器，返回 fox
Foxes
```

> [!note] 结论
> **这意味着如果为 `fox` 运行一个精确匹配，`english_title` 域会返回而 `title` 域不会。**
> **如果使用 `match` 查询，都可以返回**（因为 `Foxes` 也会被对应分析器处理成 `fox`）。

```bash
GET /my_index/my_type/_validate/query?explain
{
    "query": {
        "bool": {
            "should": [
                { "match": { "title":         "Foxes"}},
                { "match": { "english_title": "Foxes"}}
            ]
        }
    }
}
```

##### 12.6.2 分析器的层级查找顺序

**分析器可以在不同层级上指定，ES 在不同层级上工作直到它找到一个分析器可以被使用。**

| **索引时** 的查找顺序 | **查询时** 的查找顺序 |
|---|---|
| ① 如果在 **mapping 域**中定义了 `analyzer`，就使用它 | ① **在查找中定义的 `analyzer`**，否则 |
| ② 否则，如果在**文档的 `_analyzer`** 定义了，就使用它 | ② **在 mapping 中定义的 `analyzer`**，否则 |
| ③ 否则，使用**每个类型的默认 analyzer** | ③ 使用**每个类型的默认 analyzer** |

> [!note] 核心差异
> **查询时多了一个"查询中显式指定的 analyzer"，且它优先级最高**——这就是 `search_analyzer` / `?analyzer=` 能覆盖映射配置的原因。
> **索引时则多了一个"文档级 `_analyzer` 字段"**（现代 ES 已移除该字段）。

##### 12.6.3 配置分析器最佳实践

| # | 建议 |
|---|---|
| ① | **使用 index settings 配置，而不是配置文件** |
| ② | **保持简单**：**大多数的 string 域应该是精确值因此使用 `not_analyzed` 配置，一般情况下都可以使用 default analyzer** |

> [!question] 第 12 章自测
> 1. `match` 执行一个单词查询的四个步骤？
> 2. "The quick brown fox"（文档1）为什么比 "…the quick dog"（文档3）分高？
> 3. 多词 `match` 内部被转换成什么查询？默认组合方式是 OR 还是 AND？
> 4. bool 查询的分数计算公式？`must_not` 参与打分吗？
> 5. 没有 `must` 子句时，`should` 的默认匹配要求是什么？
> 6. `boost=2` 会让分数翻倍吗？为什么？
> 7. 索引时与查询时分析器的查找顺序各是什么？差异在哪儿？
> 8. 对 `title`(standard) 和 `english_title`(english) 分别用 `term: fox` 查，结果有何不同？用 `match: Foxes` 呢？

### 第 13 章 多域搜索

> [!abstract] 本章主线
> 一个查询串要同时打在多个字段上，怎么算分才合理？
> 三条路线：**`bool`+`should`（求和平均）→ `dis_max`（只取最佳字段）→ `multi_match` 的三种 type（`best_fields` / `most_fields` / `cross_fields`）**。
> 全章最关键的区分是：**以字段为中心（field-centric）vs 以词条为中心（term-centric）**。

#### 13.1 多个查询字符串

**一个简单的多域搜索**：

```bash
GET /_search
{
  "query": {
    "bool": {
      "should": [
        { "match": { "title":  "War and Peace" }},
        { "match": { "author": "Leo Tolstoy"   }}
      ]
    }
  }
}
```

**加入子查询（嵌套 bool）**：

```bash
GET /_search
{
  "query": {
    "bool": {
      "should": [
        { "match": { "title":  "War and Peace" }},
        { "match": { "author": "Leo Tolstoy"   }},
        { "bool":  {
          "should": [
            { "match": { "translator": "Constance Garnett" }},
            { "match": { "translator": "Louise Maude"      }}
          ]
        }}
      ]
    }
  }
}
```

> [!question] 为什么单独将后两个 match 语句放到另一个 bool 中，而不是和其他两个 match 放到同一个 bool 在一个层级中？
> **原因在于如何计算相关性得分。**
> **`bool` 查询将所有子查询的分数相加后，乘以匹配的子句，再除以子句的总数量。在同一个层级中的每个子句有同样的得分，而上述例子中 `translator` 子句只有总得分的三分之一。**
> **如果将 `translator` 和 `title`、`author` 放到一起，那么这将减少 `author` 和 `title` 子句的相关性权重。**

> [!note] 记忆锚点
> **把语义上属于同一"维度"的多个候选放进一个嵌套 `bool` 里，等价于给这个维度只分配 1 票权重**——防止某个维度的多个同义候选稀释其他维度的权重。

#### 13.2 优先的子句（boost）

**可以使用 `boost` 更准确地定义权重**：

```bash
GET /_search
{
  "query": {
    "bool": {
      "should": [
        { "match": { (1)
            "title":  { "query": "War and Peace", "boost": 2 }}},
        { "match": { (1)
            "author":  { "query": "Leo Tolstoy",   "boost": 2 }}},
        { "bool":  { (2)
            "should": [
              { "match": { "translator": "Constance Garnett" }},
              { "match": { "translator": "Louise Maude"      }}
            ]
        }}
      ]
    }
  }
}
```

#### 13.3 最佳域（dis_max）

**问题**：用户搜索 "Brown fox"，但不知道在哪个域中，因此用 `bool` 匹配 `title` 和 `body`。

```bash
PUT /my_index/my_type/1
{
    "title": "Quick brown rabbits",
    "body":  "Brown rabbits are commonly seen."
}

PUT /my_index/my_type/2
{
    "title": "Keeping pets healthy",
    "body":  "My quick brown fox eats rabbits on a regular basis."
}
```

```json
{
    "query": {
        "bool": {
            "should": [
                { "match": { "title": "Brown fox" }},
                { "match": { "body":  "Brown fox" }}
            ]
        }
    }
}
```

> [!warning] 反直觉结果
> **看似应该是文档 2 的相关性得分最高**（因为 `body` 同时包含 `brown` 和 `fox`），**但结果是文档 1 的得分最高**。

**原因**：

> **`bool` 计算相关性的算法导致。因为文档 1 的 `title` 和 `body` 两个域都有 `brown`，所以两个子句都有得分，总得分是两个子句的得分之和 × 2/2；而文档 2 只有 `body` 域匹配，所以总得分是（body 域得分 + 0）× 1/2。**

**解法：`dis_max` 查询（Disjunction，分离查询）**

> **如果可以不让得分来自每个域，而是来自最匹配的域，上述问题就可以解决。**

```json
{
    "query": {
        "dis_max": {
            "queries": [
                { "match": { "title": "Brown fox" }},
                { "match": { "body":  "Brown fox" }}
            ]
        }
    }
}
```

```json
{
  "hits": [
     { "_id": "2", "_score": 0.21509302, "_source": { "title": "Keeping pets healthy", "body": "My quick brown fox eats rabbits on a regular basis." }},
     { "_id": "1", "_score": 0.12713557, "_source": { "title": "Quick brown rabbits", "body": "Brown rabbits are commonly seen." }}
  ]
}
```

→ **文档 2 现在排到了前面。**

> [!warning] 原文笔误标注
> 查询名原文写作 **`dis_max`** 是对的，但第 7 章 7.4.21 里写作 **`dismax`**。**ES 实际关键字是 `dis_max`**，两处不一致。

#### 13.4 优化最佳域（tie_breaker）

**新问题**：如果用户搜索 **"quick pets"** 怎么办？**所有的文档都包含 "quick"，但只有文档 2 包含 "pets"。没有一个文档包含全部单词。**

```json
{
    "query": {
        "dis_max": {
            "queries": [
                { "match": { "title": "Quick pets" }},
                { "match": { "body":  "Quick pets" }}
            ]
        }
    }
}
```

```json
{
  "hits": [
     { "_id": "1", "_score": 0.12713557, "_source": { "title": "Quick brown rabbits",    "body": "Brown rabbits are commonly seen." }},
     { "_id": "2", "_score": 0.12713557, "_source": { "title": "Keeping pets healthy",   "body": "My quick brown fox eats rabbits on a regular basis." }}
   ]
}
```

> [!warning] 核心考点
> **可以发现，两份文档的分值是一模一样的。期望的是同时匹配了 `title` 字段和 `body` 字段的文档能够拥有更高的排名，但是结果并非如此。**
> **需要记住：`dis_max` 查询只是简单地使用最佳匹配查询子句得到的 `_score`。**

**解法：`tie_breaker`**

```json
{
    "query": {
        "dis_max": {
            "queries": [
                { "match": { "title": "Quick pets" }},
                { "match": { "body":  "Quick pets" }}
            ],
            "tie_breaker": 0.3
        }
    }
}
```

```json
{
  "hits": [
     { "_id": "2", "_score": 0.14757764,  "_source": { "title": "Keeping pets healthy", "body": "My quick brown fox eats rabbits on a regular basis." }},
     { "_id": "1", "_score": 0.124275915, "_source": { "title": "Quick brown rabbits", "body": "Brown rabbits are commonly seen." }}
   ]
}
```

> **文档 2 的得分比文档 1 高。**

**`tie_breaker` 的计算方式（三步）**：

| 步骤 | 说明 |
|---|---|
| <1> | **获取最佳匹配域的得分** |
| <2> | **乘以每个其他匹配语句的分数再乘以 `tie_breaker`** |
| <3> | **将以上得到的分值进行累加并规范化** |

**取值范围与调优**：

| 要点 | 说明 |
|---|---|
| 范围 | **`tie_breaker` 的取值范围是 `0~1`** |
| `0` | **表示仅使用最佳匹配子句** |
| `1` | **会将所有匹配的子句一视同仁** |
| 调优建议 | **`tie_breaker` 的确切值需要根据你的数据和查询进行调整，但是一个合理的值会靠近 0（比如 `0.1 - 0.4`），来确保不会压倒 `dis_max` 查询具有的最佳匹配性质** |
| 定位 | **`tie_breaker` 像一个 `dis_max` 和 `bool` 的一种折中** |

> [!warning] 原文编号错乱标注
> 原文该小节的编号顺序是 **② → ④ → ③**（`tie_breaker` 计算方式标 ②，取值范围标 ④，调优建议标 ③）。**编号顺序错乱**，此处按逻辑顺序重排，内容照原文保留。

#### 13.5 多匹配查询（multi_match）

- **`multi_match` 查询提供了一个简便的方法用来对多个字段执行相同的查询。**
- **默认情况下，该查询以 `best_fields` 类型执行，它会为每个字段生成一个 `match` 查询，然后将这些查询包含在一个 `dis_max` 查询中。**

**等价关系**（下面的 `dis_max`）：

```json
{
  "dis_max": {
    "queries":  [
      { "match": { "title": { "query": "Quick brown fox", "minimum_should_match": "30%" }}},
      { "match": { "body":  { "query": "Quick brown fox", "minimum_should_match": "30%" }}}
    ],
    "tie_breaker": 0.3
  }
}
```

**可以被 `multi_match` 重写**：

```json
{
    "multi_match": {
        "query":                "Quick brown fox",
        "type":                 "best_fields",  // 多匹配查询类型
        "fields":               [ "title", "body" ],
        "tie_breaker":          0.3,
        "minimum_should_match": "30%"  //  minimum_should_match 和 operator 参数会被传入到生成的 match 查询中。
    }
}
```

##### 13.5.1 在多匹配查询中使用通配符

```json
{
    "multi_match": {
        "query":  "Quick brown fox",
        "fields": "*_title"
    }
}
```

> **field name 可以使用通配符进行匹配，匹配的域会被包含进搜索。**

##### 13.5.2 提升个别字段

```json
{
    "multi_match": {
        "query":  "Quick brown fox",
        "fields": [ "*_title", "chapter_title^2" ] (1)
    }
}
```

> **在域名称后加入 `^boost`，来增加权重。**

#### 13.6 多数字段（Most Fields）

> [!abstract] 检索的根本矛盾
> **全文搜索是一场召回率（Recall）——返回所有相关的文档，以及准确率（Precision）——不返回无关文档，之间的战斗。目标是在结果的第一页给用户呈现最相关的文档。**

##### 13.6.1 多域映射（一个域索引两次）

**可以将一个域索引两次：一次是提取了词干的形式，一次是未提取词干的形式。为了实现它，我们会使用多字段（fields）。**

```bash
DELETE /my_index

PUT /my_index
{
    "settings": { "number_of_shards": 1 }, (1)
    "mappings": {
        "my_type": {
            "properties": {
                "title": {                     // title 域被 english 分析器分词
                    "type":     "string",
                    "analyzer": "english",
                    "fields": {
                        "std":   {            // title.std 域使用 standard 分析器分词
                            "type":     "string",
                            "analyzer": "standard"
                        }
                    }
                }
            }
        }
    }
}
```

```bash
PUT /my_index/my_type/1
{ "title": "My rabbit jumps" }

PUT /my_index/my_type/2
{ "title": "Jumping jack rabbits" }
```

**针对 `title` 字段的简单 match 查询**（查询 `jumping rabbits`）：

```bash
GET /my_index/_search
{
   "query": { "match": { "title": "jumping rabbits" }}
}
```

> **它会变成一个针对两个提干后的词条 `jump` 和 `rabbit` 的查询**（这要得益于 english 解析器）。**两份文档的 `title` 字段都包含了以上两个词条，因此两份文档的分值是相同的**：

```json
{
  "hits": [
     { "_id": "1", "_score": 0.42039964, "_source": { "title": "My rabbit jumps" }},
     { "_id": "2", "_score": 0.42039964, "_source": { "title": "Jumping jack rabbits" }}
  ]
}
```

> [!warning] 原文笔误标注
> 原文写作"**两个提干后的词条**"，应为"**词干**"（stemming）。

##### 13.6.2 用 most_fields 同时查两个变体

```bash
GET /my_index/_search
{
   "query": {
        "multi_match": {
            "query":  "jumping rabbits",
            "type":   "most_fields",  // 想从所有匹配域获取相关性得分，而不是最佳匹配域时使用 most_fields
            "fields": [ "title", "title.std" ]
        }
    }
}
```

> **带有 `most_fields` 的该查询会转换为包含两个域的 `bool` 查询。**

```json
{
  "hits": [
     { "_id": "2", "_score": 0.8226396,  "_source": { "title": "Jumping jack rabbits" }},
     { "_id": "1", "_score": 0.10741998, "_source": { "title": "My rabbit jumps" }}
  ]
}
```

> **文档 2 的匹配度更高**（因为 `title.std` 也命中了 `jumping`，两个字段的分数相加放大了差异）。

**同样，也可以给每个域加入 boost**：

```bash
GET /my_index/_search
{
   "query": {
        "multi_match": {
            "query":       "jumping rabbits",
            "type":        "most_fields",
            "fields":      [ "title^10", "title.std" ]  // title 域比 title.std 域相关性权重更高
        }
    }
}
```

#### 13.7 定制 `_all` 域（copy_to）

- **`_all` 域索引其他所有域的值作为字符串。将所有域索引到一个 `_all` 域不灵活，如果可以定制 `_all` 域比较好。**

```bash
PUT /my_index
{
    "mappings": {
        "person": {
            "properties": {
                "first_name": { "type": "string", "copy_to": "full_name" },
                "last_name":  { "type": "string", "copy_to": "full_name" },
                "full_name":  { "type": "string" }
            }
        }
    }
}
```

> **`first_name` 和 `last_name` 域的值被拷贝到 `full_name`。通过查询 `full_name` 可以同时查询 `first_name` 和 `last_name`。**

#### 13.8 跨字段实体搜索

**一个常见的模式：跨字段实体搜索。** 类似 `person`、`product` 或者 `address` 这样的实体，**它们的信息会分散到多个字段中**。

```json
{ "firstname": "Peter", "lastname": "Smith" }
```

```json
{
    "street":   "5 Poland Street",
    "city":     "London",
    "country":  "United Kingdom",
    "postcode": "W1V 3DG"
}
```

> [!note] 与"多个查询字符串"的区别
> **在多查询字符串中，我们对每个字段都使用了不同的查询字符串。在这个例子中，我们希望使用一个查询字符串来搜索多个字段。**
> **用户也许会搜索名为 "Peter Smith" 的人，或者名为 "Poland Street W1V" 的地址。每个查询的单词都出现在不同的字段中，因此使用 `dis_max`/`best_fields` 查询来搜索单个最佳匹配字段显然是不对的。**

##### 13.8.1 一个简单的方法（most_fields）

**我们想要依次查询每个字段然后将每个匹配字段的分值进行累加**——这听起来很像 `bool` 查询能够胜任的工作：

```json
{
  "query": {
    "bool": {
      "should": [
        { "match": { "street":   "Poland Street W1V" }},
        { "match": { "city":     "Poland Street W1V" }},
        { "match": { "country":  "Poland Street W1V" }},
        { "match": { "postcode": "Poland Street W1V" }}
      ]
    }
  }
}
```

**对每个字段重复查询字符串很快就会显得冗长。我们可以使用 `multi_match` 查询进行替代，然后将 `type` 设置为 `most_fields` 来让它将所有匹配字段的分值合并**：

```json
{
  "query": {
    "multi_match": {
      "query":       "Poland Street W1V",
      "type":        "most_fields",
      "fields":      [ "street", "city", "country", "postcode" ]
    }
  }
}
```

##### 13.8.2 使用 most_fields 存在的问题

| # | 问题 |
|---|---|
| ① | **它被设计用来找到匹配任意单词的多数字段，而不是找到跨越所有字段的最匹配的单词** |
| ② | **每个字段的词条频度是不同的，会互相干扰最终得到较差的排序结果** |

#### 13.9 以字段为中心的查询（Field-centric）

> [!note] 核心概念
> **上述提到的问题都来源于 `most_fields` 是以字段为中心（Field-centric），而不是以词条为中心（Term-centric）：它会查询"最多匹配的字段"（Most matching fields），而我们真正感兴趣的是"最匹配的词条"（Most matching terms）。**
> **`best_fields` 同样是以字段为中心的，因此它也存在相似的问题。**

> [!warning] 原文数量不一致标注
> 原文此处说"**上述提到的三个问题**都来源于…"，但 13.8.2 只列了 **2 个**问题。**数量表述不一致**（可能是第三点在上一段被合并了），如实标注。

##### 13.9.1 问题 1：在多个字段中匹配相同的单词

**`most_fields` 查询是如何执行的：ES 会为每个字段生成一个 `match` 查询，然后将它们包含在一个 `bool` 查询中。** 将查询传入 `_validate/query?explain` 可查看。

```bash
GET /_validate/query?explain
{
  "query": {
    "multi_match": {
      "query":   "Poland Street W1V",
      "type":    "most_fields",
      "fields":  [ "street", "city", "country", "postcode" ]
    }
  }
}
```

> [!warning] 核心考点
> **可以发现：能够在两个字段中匹配 `poland` 的文档，会比在一个字段中匹配了 `poland` 和 `street` 的文档的分值要高。**
> → 这违反了直觉："匹配了更多**不同**词"应该比"同一个词在多个字段重复出现"更相关。

##### 13.9.2 问题 2：词条频度（IDF 冲突）

| 概念 | 定义 |
|---|---|
| **词条频度（TF）** | **在一份文档中，一个词条在一个字段中出现的越频繁，文档的相关度就越高** |
| **倒排文档频度（IDF）** | **一个词条在索引的所有文档的字段中出现的越频繁，词条的相关度就越低** |

**经典例子**：用 `first_name` 和 `last_name` 字段搜索 "Peter Smith"。

> **Peter 是一个常见的名字，Smith 是一个常见的姓氏——它们的 IDF 都较低。但是如果在索引中有另外一个名为 `Smith Williams` 的人呢？**
> **`Smith` 作为名字是非常罕见的，因此它的 IDF 值会很高！**
> **像下面这样的一个简单查询会将 `Smith Williams` 放在 `Peter Smith` 前面**：

```json
{
    "query": {
        "multi_match": {
            "query":       "Peter Smith",
            "type":        "most_fields",
            "fields":      [ "*_name" ]
        }
    }
}
```

> [!note] 本质
> IDF 是**按字段分别统计**的。`last_name` 里的 `smith` 很常见（IDF 低），`first_name` 里的 `smith` 很罕见（IDF 高）。`most_fields` 把两个字段分开算，就吃到了那个异常高的 IDF。

##### 13.9.3 解决方案（手工合并字段）

> **这个问题仅在我们处理多字段时存在。如果我们将所有这些字段合并到一个字段中，该问题就不复存在了。我们可以向 person 文档中添加一个 `full_name` 字段来实现**：

```json
{
    "first_name":  "Peter",
    "last_name":   "Smith",
    "full_name":   "Peter Smith"
}
```

**当我们只查询 `full_name` 字段时**：

| # | 效果 |
|---|---|
| ① | **拥有更多匹配单词的文档会胜过那些重复出现一个单词的文档** |
| ② | **`first_name` 和 `last_name` 的倒排文档频度会被合并，因此 `smith` 无论是 `first_name` 还是 `last_name` 都不再重要** |

#### 13.10 自定义 `_all` 字段（copy_to）

- **在"元数据：`_all` 字段"中，我们解释了特殊的 `_all` 字段会将其它所有字段中的值作为一个大字符串进行索引。尽管将所有字段的值作为一个字段进行索引并不是非常灵活。如果有一个自定义的 `_all` 字段用来索引人名，另外一个自定义的 `_all` 字段用来索引地址就更好了。**
- **ES 通过字段映射中的 `copy_to` 参数向我们提供了这一功能**：

```bash
PUT /my_index
{
    "mappings": {
        "person": {
            "properties": {
                "first_name": { "type": "string", "copy_to": "full_name" },
                "last_name":  { "type": "string", "copy_to": "full_name" },
                "full_name":  { "type": "string" }
            }
        }
    }
}
```

> **`first_name` 和 `last_name` 字段中的值会被拷贝到 `full_name` 字段中。**
> （本小节与 13.7 内容重复，语料如此，保留以保持完整。）

#### 13.11 跨域查询（cross_fields）

**ES 同时也提供了一个搜索期间的解决方案：使用类型为 `cross_fields` 的 `multi_match` 查询。**

- **`cross_fields` 类型采用了一种以词条为中心（Term-centric）的方法。**
- **这种方法和 `best_fields` 及 `most_fields` 采用的以字段为中心（Field-centric）的方法有很大的区别——它将所有的字段视为一个大的字段，然后在任一字段中搜索每个词条。**

##### 13.11.1 两种中心的对比（用 `_validate/query?explain` 看）

```bash
GET /_validate/query?explain
{
    "query": {
        "multi_match": {
            "query":       "peter smith",
            "type":        "most_fields",
            "operator":    "and", 
            "fields":      [ "first_name", "last_name" ]
        }
    }
}
```

> **`operator` 设为了 `and`，表示所有的词条都需要出现。**

| 方法 | 生成的逻辑 | 语义 |
|---|---|---|
| **以字段为中心（most_fields）** | `(+first_name:peter +first_name:smith) (+last_name:peter +last_name:smith)` | **对于一份匹配的文档，`peter` 和 `smith` 两个词条都需要出现在相同的字段中**，要么是 `first_name`，要么是 `last_name` |
| **以词条为中心（cross_fields）** | `+(first_name:peter last_name:peter) +(first_name:smith last_name:smith)` | **词条 `peter` 必须出现在任一字段中，同时词条 `smith` 也必须出现在任一字段中** |

##### 13.11.2 blended（混合）频率

- **`cross_fields` 类型首先会解析查询字符串来得到一个词条列表，然后在任一字段中搜索每个词条。**
- **它通过混合（Blending）字段的倒排文档频度来解决词条频度的问题（即两个域都有匹配的词）**：

```
+blended("peter", fields: [first_name, last_name]) +blended("smith", fields: [first_name, last_name])
```

> [!note] 核心机制
> **它会查找词条 `smith` 在 `first_name` 和 `last_name` 字段中的 IDF 值，然后使用两者中较小的作为两个字段最终的 IDF 值。**
> **因为 `smith` 是一个常见的姓氏，意味着它也会被当做一个常见的名字。**

##### 13.11.3 使用前提

> [!warning] 核心考点
> **为了让 `cross_fields` 查询类型能以最佳的方式工作，所有的字段都需要使用相同的解析器。使用了相同的解析器的字段会被组合在一起形成混合字段（Blended Fields）。**

> [!question] 第 13 章自测
> 1. 为什么要把 `translator` 的两个候选放进嵌套 bool，而不是平铺？
> 2. "Brown fox" 例子中，为什么 bool 会让文档 1 排第一？`dis_max` 怎么解决？
> 3. "Quick pets" 例子中，`dis_max` 为什么给出两个相同的分数？`tie_breaker` 的三步计算是什么？合理取值区间？
> 4. `multi_match` 默认 type 是什么？它内部等价于什么？
> 5. `best_fields` / `most_fields` / `cross_fields` 三者的语义差别？
> 6. 一个域索引两次（english + standard）的写法？`most_fields` 为什么能拉开分数差距？
> 7. most_fields 的两个问题？"Smith Williams 排到 Peter Smith 前面"的 IDF 原理？
> 8. 字段中心 vs 词条中心的等价逻辑式分别长什么样？
> 9. `cross_fields` 的 blended IDF 取大还是取小？为什么？
> 10. `cross_fields` 生效的前提条件？

### 第 14 章 临近匹配

> [!abstract] 本章主线
> TF/IDF 只看"词是否出现"，**看不出词与词之间的关系**。本章用**位置信息（position）**补上这一维：
> **`match_phrase`（精确短语）→ `slop`（邻近度）→ `position_offset_gap`（修多值字段的坑）→ `rescore`（性能）→ Shingle（保留词序上下文）**。

#### 14.1 为什么要临近匹配

三个句子：

```
Sue ate the alligator.
The alligator ate Sue.
Sue never goes anywhere without her alligator-skin purse.
```

| 要点 | 说明 |
|---|---|
| ① 问题 | **当我们使用 TF/IDF 的标准全文搜索时，无法知道单词之间的关联。** 一个使用了 `sue alligator` 的 `match` 查询会匹配以上所有文档，**但是它无法告诉我们这两个词是否表达了部分原文的部分意义，或者是表达了完整的意义** |
| ② 距离作为代理 | **理解单词间的联系是一个复杂的问题，我们至少可以通过单词间的距离来判断单词间可能的关系** |
| ③ 现实考量 | **真实的文档也许比上面几个例子要长的多：`Sue` 和 `alligator` 也许相隔了几个段落。也许我们仍然希望包含这样的文档，但是我们会给那些 `Sue` 和 `alligator` 出现得较近的文档更高的相关度分值** |

> **这就是短语匹配（Phrase Matching），或者邻近度匹配（Proximity Matching）。**

#### 14.2 短语匹配（match_phrase）

- **当你需要寻找邻近的几个单词时，你会使用 `match_phrase` 查询。**

```bash
GET /my_index/my_type/_search
{
    "query": {
        "match_phrase": {
            "title": "quick brown fox"
        }
    }
}
```

**机制**：

> **和 `match` 查询类似，`match_phrase` 查询首先解析查询字符串来产生一个词条列表。然后会搜索所有的词条，但只保留含有了所有搜索词条的文档，并且词条的位置要邻接。**

- **一个针对短语 `quick fox` 的查询不会匹配我们的任何文档，因为没有文档含有邻接在一起的 `quick` 和 `fox` 词条。**

> [!warning] 原文笔误标注
> 原文写作"**没有文档含有邻接在一起的 `quick` 和 `box` 词条**"，`box` 应为 **`fox`**。

**等价写法**（`match` 查询的 `type: phrase`）：

```json
"match": {
    "title": {
        "query": "quick brown fox",
        "type":  "phrase"
    }
}
```

#### 14.3 词条位置

- **当一个字符串被解析时，解析器不仅只返回一个词条列表，它同时也返回每个词条的位置，或者顺序信息。**

```bash
GET /_analyze?analyzer=standard
Quick brown fox
```

```json
{
   "tokens": [
      { "token": "quick", "start_offset": 0,  "end_offset": 5,  "type": "<ALPHANUM>", "position": 1 },
      { "token": "brown", "start_offset": 6,  "end_offset": 11, "type": "<ALPHANUM>", "position": 2 },
      { "token": "fox",   "start_offset": 12, "end_offset": 15, "type": "<ALPHANUM>", "position": 3 }
   ]
}
```

> [!note] 核心考点
> **位置信息可以被保存在 **倒排索引**（Inverted Index）中。像 `match_phrase` 这样位置感知（Position-aware）的查询，能够使用位置信息来匹配那些含有正确单词出现顺序的文档——在这些单词间没有插入别的单词。**

#### 14.4 短语是什么

**对于匹配了短语 "quick brown fox" 的文档，下面的条件必须为 true**：

| # | 条件 |
|---|---|
| ① | **`quick`、`brown` 和 `fox` 必须全部出现在某个字段中** |
| ② | **`brown` 的位置必须比 `quick` 的位置大 1** |
| ③ | **`fox` 的位置必须比 `quick` 的位置大 2** |

> **如果以上的任何条件没有被满足，那么文档就不能被匹配。**

#### 14.5 混合起来（slop 参数）

- **精确短语（Exact-phrase）匹配也许太过于严格了。也许我们希望含有 "quick brown fox" 的文档也能够匹配 "quick fox" 查询，即使位置并不是完全相等的。**
- **我们可以在短语匹配使用 `slop` 参数来引入一些灵活性。**

```bash
GET /my_index/my_type/_search
{
    "query": {
        "match_phrase": {
            "title": {
                "query": "quick fox",
                "slop":  1
            }
        }
    }
}
```

**slop 的定义**（原文，必背）：

> **`slop` 参数告诉 `match_phrase` 查询词条能够相隔多远时仍然将文档视为匹配。相隔多远的意思是，你需要移动一个词条多少次来让查询和文档匹配？**

```
            Pos 1         Pos 2         Pos 3
-----------------------------------------------
Doc:        quick         brown         fox
-----------------------------------------------
Query:      quick         fox
Slop 1:     quick                  ->     fox
```

| 场景 | 需要的 slop |
|---|---|
| `quick fox` → 匹配 `quick brown fox` | **1** |
| `fox quick` → 匹配 `quick brown fox`（**顺序颠倒**） | **3** |

```
            Pos 1         Pos 2         Pos 3
-----------------------------------------------
Doc:        quick         brown         fox
-----------------------------------------------
Query:      fox           quick
Slop 1:     fox|quick  <-  
Slop 2:     quick      ->  fox
Slop 3:     quick                 ->     fox
```

> [!warning] 反直觉结论（原文强调）
> **尽管在使用了 slop 的短语匹配中，所有的单词都需要出现，但是单词的出现顺序可以不同。如果 slop 的值足够大，那么单词的顺序可以是任意的。**

#### 14.6 多值字段（**经典陷阱**）

**在多值字段上使用短语匹配会产生古怪的行为**：

```bash
PUT /my_index/groups/1
{
    "names": [ "John Abraham", "Lincoln Smith"]
}
```

```bash
GET /my_index/groups/_search
{
    "query": {
        "match_phrase": {
            "names": "Abraham Lincoln"
        }
    }
}
```

> [!warning] **令人诧异的是，以上的这份文档匹配了查询——即使 `Abraham` 以及 `Lincoln` 分属于 `names` 数组的两个人名中。**

**原因**：**发生这个现象的原因在于数组在 ES 中的索引方式。**

| 解析过程 | 产生的词条 |
|---|---|
| `John Abraham` 被解析 | **位置 1：john**、**位置 2：abraham** |
| `Lincoln Smith` 被解析 | **位置 3：lincoln**、**位置 4：smith** |

> **换言之，ES 对以上数组分析产生的词条列表，和解析单一字符串 `John Abraham Lincoln Smith` 时产生的结果是一样的。**
> **在我们的查询中，我们查询邻接的 `abraham` 和 `lincoln`，而这两个词条在索引中确实存在并且邻接，因此查询匹配了。**

**解法：`position_offset_gap`**

```bash
DELETE /my_index/groups/ 

PUT /my_index/_mapping/groups 
{
    "properties": {
        "names": {
            "type":                "string",
            "position_offset_gap": 100
        }
    }
}
```

- **`position_offset_gap` 设置告诉 ES 需要为数组中的每个新元素设置一个偏差值。**

| 加了 gap 之后 | |
|---|---|
| 位置 1：john | |
| 位置 2：abraham | |
| **位置 103：lincoln** | （2 + 100 + 1 = 103） |
| **位置 104：smith** | |

> **现在我们的短语匹配就无法匹配该文档了，因为 `abraham` 和 `lincoln` 之间的距离为 100。你必须要添加一个值为 100 的 slop 的值才能匹配。**

> [!tip] 默认值与现代变化
> **ES 的默认 `position_offset_gap` 是 100**。所以严格说这个坑"默认就不会发生"——但**如果你把 `position_offset_gap` 设成 0（有人为了省空间这么干），就会踩到**。现代 ES 依然保留该参数。

#### 14.7 越近越好（Proximity Query）

| 查询类型 | 行为 |
|---|---|
| **短语查询（Phrase Query）** | **只是简单地将不含有精确查询短语的文档排除在外** |
| **邻近查询（Proximity Query，slop > 0 的短语查询）** | **会将查询词条的邻近度也考虑到最终的相关度 `_score` 中** |

> **通过设置一个像 50 或 100 这样的高 slop 值，你可以排除那些单词过远的文档，但是也给予了那些单词邻近的文档一个更高的分值。**

```bash
POST /my_index/my_type/_search
{
   "query": {
      "match_phrase": {
         "title": {
            "query": "quick dog",
            "slop":  50 
         }
      }
   }
}
```

```json
{
  "hits": [
     { "_id": "3", "_score": 0.75,       "_source": { "title": "The quick brown fox jumps over the quick dog" }},
     { "_id": "2", "_score": 0.28347334, "_source": { "title": "The quick brown fox jumps over the lazy dog" }}
  ]
}
```

> **针对 `quick dog` 的邻近查询匹配了含有 `quick` 和 `dog` 的两份文档，但是给与了 `quick` 和 `dog` 更加邻近的文档一个更高的分值。**

#### 14.8 提高性能

| 要点 | 说明 |
|---|---|
| ① 代价 | **短语和邻近度查询比简单的 `match` 查询在性能上更昂贵。`match` 查询只是查看词条是否存在于倒排索引中，而 `match_phrase` 查询则需要计算和比较多个可能重复词条（Multiple possibly repeated）的位置** |
| ② 优化方法 | **如何能够限制短语和邻近度查询的性能消耗呢？一个有用的方法是减少需要使用短语查询进行检查的文档总数** |

#### 14.9 结果的分值重计算（Rescoring）

> [!abstract] 核心思想
> **使用邻近度查询来调整相关度，而不是使用它来将文档从结果列表中添加或者排除。**
> **一个查询可能会匹配百万计的结果，但是我们的用户很可能只对前面几页结果有兴趣。**
> **一个简单的 `match` 查询已经通过排序将含有所有搜索词条的文档放在结果列表的前面了。而我们只想对这些前面的结果进行重新排序，来给予那些同时匹配了短语查询的文档额外的相关度。**

- **`search` API 通过分值重计算（Rescoring）来支持这一行为。**
- **在分值重计算阶段，你能够使用一个更加昂贵的分值计算算法——比如一个短语查询——来为每个分片的前 K 个结果重新计算其分值。紧接着这些结果就会按其新的分值重新排序。**

```bash
GET /my_index/my_type/_search
{
    "query": {
        "match": {  
            "title": {
                "query":                "quick brown fox",
                "minimum_should_match": "30%"
            }
        }
    },
    "rescore": {
        "window_size": 50, 
        "query": {         
            "rescore_query": {
                "match_phrase": {
                    "title": {
                        "query": "quick brown fox",
                        "slop":  50
                    }
                }
            }
        }
    }
}
```

> **`window_size` 是每个分片上需要重新计算分值的数量。**

> [!note] 记忆锚点
> `rescore` = **两阶段检索**：第一阶段用便宜的 `match` 在全量上粗排，第二阶段用贵的 `match_phrase` 只在**每分片 top 50** 上精排。**这是"昂贵评分算法"的标准落地姿势。**

#### 14.10 寻找关联的单词（Shingle）

**尽管短语和邻近度查询很管用，它们还是有一个缺点。它们过于严格了：所有的在短语查询中的词条都必须出现在文档中，即使使用了 slop。**

**经典反例**：

> **`"I'm not happy I'm working"` 和 `"I'm happy I'm not working"` 含有相同的单词，也拥有相近的邻近度，但是它们的意思大相径庭。**
> → 说明**仅靠"词 + 位置"仍然不足以表达语义**，需要把**词序本身**编码进索引。

##### 14.10.1 Shingle 是什么

**如果我们索引单词对，而不是索引独立的单词，那么我们就能够保留更多关于单词使用的上下文信息。**

对于句子 **"Sue ate the alligator"**：

| 类型 | 索引的词条 |
|---|---|
| **Unigram**（单词） | `["sue", "ate", "the", "alligator"]` |
| **Bigram**（单词对） | `["sue ate", "ate the", "the alligator"]` |
| **Trigram**（三词） | `["sue ate the", "ate the alligator"]` |

> **这些单词对（也叫做 Bigram）就是所谓的 Shingle。**
> **Shingle 不限于只是单词对；你也可以索引三个单词（Word Triplet，也被称为 Trigram）作为一个词条。**
> **Trigram 能够给你更高的精度，但是也大大地增加了索引的不同词条的数量。在多数情况下，Bigram 就足够了。**

| 限制与用法 | 说明 |
|---|---|
| ④ 限制 | **只有当用户输入查询的顺序和原始文档的顺序一致，Shingle 才能够起作用；一个针对 `sue alligator` 的查询会匹配单独的单词，但是不会匹配任何 Shingle** |
| ⑤ 用法 | **仅使用 Bigram 是不够的；我们仍然需要 Unigram。我们可以将匹配 Bigram 作为信号（Signal）来增加相关度分值** |

#### 14.11 产生 Shingle

- **Shingle 需要在索引期间，作为分析过程的一部分被创建。**
- **我们可以将 Unigram 和 Bigram 都索引到一个字段中，但是将它们放在不同的字段中会更加清晰，也能够让它们能够被独立地查询。Unigram 字段形成了我们搜索的基础部分，而 Bigram 字段则用来提升相关度。**

**配置 shingle 词条过滤器 + 自定义分析器**：

```bash
DELETE /my_index

PUT /my_index
{
    "settings": {
        "number_of_shards": 1,  
        "analysis": {
            "filter": {
                "my_shingle_filter": {
                    "type":             "shingle",
                    "min_shingle_size": 2, 
                    "max_shingle_size": 2, 
                    "output_unigrams":  false   
                }
            },
            "analyzer": {
                "my_shingle_analyzer": {
                    "type":             "custom",
                    "tokenizer":        "standard",
                    "filter": [
                        "lowercase",
                        "my_shingle_filter" 
                    ]
                }
            }
        }
    }
}
```

| 参数 | 说明 |
|---|---|
| `min_shingle_size: 2` / `max_shingle_size: 2` | **默认 Shingle 的 min/max 值就是 2，因此我们也可以不显式地指定它们** |
| **`output_unigrams: false`** | **用来避免将 Unigram 和 Bigram 索引到相同字段中** |

**测试**：

```bash
GET /my_index/_analyze?analyzer=my_shingle_analyzer
Sue ate the alligator
```

```json
sue ate
ate the
the alligator
```

> **不出所料，我们得到了 3 个词条。**

#### 14.12 多字段（Unigram 与 Bigram 分开）

**将 Unigram 和 Bigram 分开索引会更加清晰，因此我们将 `title` 字段创建成一个多字段（Multifield）**：

```bash
PUT /my_index/_mapping/my_type
{
    "my_type": {
        "properties": {
            "title": {
                "type": "string",
                "fields": {
                    "shingles": {
                        "type":     "string",
                        "analyzer": "my_shingle_analyzer"
                    }
                }
            }
        }
    }
}
```

> **JSON 文档中的 `title` 字段会以 Unigram（`title` 字段）和 Bigram（`title.shingles` 字段）的方式索引，从而让我们可以独立地对这两个字段进行查询。**

**索引示例文档**：

```bash
POST /my_index/my_type/_bulk
{ "index": { "_id": 1 }}
{ "title": "Sue ate the alligator" }
{ "index": { "_id": 2 }}
{ "title": "The alligator ate Sue" }
{ "index": { "_id": 3 }}
{ "title": "Sue never goes anywhere without her alligator skin purse" }
```

#### 14.13 搜索 Shingles

**只用 `match` 查 `title`（Unigram）**：

```bash
GET /my_index/my_type/_search
{
   "query": { "match": { "title": "the hungry alligator ate sue" }}
}
```

```json
{
  "hits": [
     { "_id": "1", "_score": 0.44273707,  "_source": { "title": "Sue ate the alligator" }},
     { "_id": "2", "_score": 0.44273707,  "_source": { "title": "The alligator ate Sue" }},
     { "_id": "3", "_score": 0.046571054, "_source": { "title": "Sue never goes anywhere without her alligator skin purse" }}
  ]
}
```

> **该查询会返回所有的 3 份文档，但是注意文档 1 和文档 2 拥有相同的相关度分值，因为它们含有相同的单词。**

**把 shingles 字段作为"信号"加入（`must` + `should`）**：

```bash
GET /my_index/my_type/_search
{
   "query": {
      "bool": {
         "must": {
            "match": { "title": "the hungry alligator ate sue" }
         },
         "should": {
            "match": {
               "title.shingles": "the hungry alligator ate sue"
            }
         }
      }
   }
}
```

> [!note] 结果
> **我们仍然匹配了 3 份文档，但是文档 2 现在排在了第一位，因为它匹配了 Shingle 词条 `"ate sue"`。**

> [!tip] 记忆锚点（通用模式）
> **`must`（基础召回）+ `should`（信号提权）** 是 ES 相关性调优最通用的套路——Shingle 只是"信号"的一种，同样的套路也适用于：精确匹配字段、同义词字段、热门度字段。

> [!question] 第 14 章自测
> 1. 为什么 TF/IDF 无法区分 "Sue ate the alligator" 与 "The alligator ate Sue"？
> 2. `match_phrase` 匹配 "quick brown fox" 的三个位置条件？
> 3. slop 的精确定义？`quick fox` 与 `fox quick` 各需多少 slop？
> 4. 多值字段上短语匹配的坑是什么？怎么修？修完位置变成多少？
> 5. Phrase Query 与 Proximity Query 的区别？高 slop 的作用？
> 6. 为什么短语查询更贵？rescore 怎么解决？`window_size` 指什么？
> 7. Shingle / Bigram / Trigram 分别是什么？为什么"仅用 Bigram 不够"？
> 8. `output_unigrams: false` 的作用？为什么要把 Unigram 和 Bigram 放不同字段？
> 9. Shingle 的局限（顺序要求）？

### 第 15 章 部分匹配

> [!abstract] 本章主线
> 前面所有查询都在**整个词条**层面操作。本章解决"**匹配词条的一部分**"。
> 两条路线：**查询期（prefix / wildcard / regexp / match_phrase_prefix，代价高）** vs **索引期（**n-gram** / edge_ngram，用空间换时间）**。
> 本章最精妙的结论是：**自动补全场景下，索引期用 edge_ngram、查询期必须用 standard 分析器——故意打破"索引期=查询期"这条铁律。**

#### 15.1 部分匹配是什么

- **之前介绍的查询都是在整个词条层面进行操作的。匹配的最小单元必须是一个词条。你只能找到存在于倒排索引中的词条。**
- **但是如果你想匹配词条的一部分，而不是整个词条呢？部分匹配（Partial Matching）允许用户指定词条的一部分然后找到含有该部分的任何单词。**
- 类似 SQL 中的 **`text LIKE "*fox*"`**。

> [!note] 先考虑词干提取
> **为了同时匹配 "fox" 和 "foxes"，我们可以简单地使用一个词干提取器，然后将词干进行索引。这样就没有必要进行部分匹配了。**
> → **部分匹配是"词干搞不定"时的手段，不是首选。**

**即便如此，在某些场合下部分匹配还是有作用的。常见用例**：

| # | 用例 |
|---|---|
| ① | **匹配邮政编码、产品序列号，或者其它以某个特定前缀开头的、或者能够匹配通配符甚至正则表达式的 `not_analyzed` 值** |
| ② | **即时搜索（Search-as-you-type）——在用户完成搜索词条的输入前就展示最有可能的结果** |
| ③ | **匹配德语或者荷兰语这一类语言，它们含有长复合单词**，比如 **`Weltgesundheitsorganisation`（World Health Organization）** |

> [!warning] 原文笔误标注
> 原文写作"**它们韩哟长复合单词**"，应为"**它们含有长复合单词**"（"韩哟"系"含有"的错别字）。

#### 15.2 邮政编码和结构化数据

**英国邮政编码 `W1V 3DG` 可以被分解成以下几个部分**：

| 部分 | 含义 |
|---|---|
| **`W1V`** | **这个部分表明了邮政地域和地区（Postal Area and District）** |
| ↳ `W` | **表明了地域（Area），使用一个或者两个字母** |
| ↳ `1V` | **表明了地区（District），使用一个或者两个数字，可能跟随一个字母** |
| **`3DG`** | **该部分表明了街道或者建筑** |
| ↳ `3` | **表明了区域（Sector），使用一个数字** |
| ↳ `DG` | **表明了单元，使用两个字母** |

**假设我们将邮政编码索引为精确值的 `not_analyzed` 字段**：

```bash
PUT /my_index
{
    "mappings": {
        "address": {
            "properties": {
                "postcode": {
                    "type":  "string",
                    "index": "not_analyzed"
                }
            }
        }
    }
}
```

```bash
PUT /my_index/address/1
{ "postcode": "W1V 3DG" }

PUT /my_index/address/2
{ "postcode": "W2F 8HW" }

PUT /my_index/address/3
{ "postcode": "W1F 7HW" }

PUT /my_index/address/4
{ "postcode": "WC1N 1LZ" }

PUT /my_index/address/5
{ "postcode": "SW5 0BE" }
```

#### 15.3 前缀查询（prefix）

**可以通过一个简单的 `prefix` 查询来得到所有以 `W1` 开头的邮政编码**：

```bash
GET /my_index/address/_search
{
    "query": {
        "prefix": {
            "postcode": "W1"
        }
    }
}
```

| 要点 | 说明 |
|---|---|
| ① 级别 | **`prefix` 查询是一个工作在词条级别的低级查询** |
| ② 不分析 | **它不会在搜索前对查询字符串进行解析。它假设用户会传入一个需要查询的精确前缀** |
| ③ **不评分** | **默认情况下，`prefix` 查询不会计算相关度分值。它只是进行文档匹配，匹配的文档的分值为 1。其实，相比查询它更像一个过滤器** |
| ④ 与过滤器的唯一区别 | **`prefix` 查询和 `prefix` 过滤器的唯一区别在于过滤器可以被缓存** |

##### 15.3.1 prefix 是怎么工作的（性能关键）

倒排索引示例：

```
Term:          Doc IDs:
-------------------------
"SW5 0BE"    |  5
"W1F 7HW"    |  3
"W1V 3DG"    |  1
"W2F 8HW"    |  2
"WC1N 1LZ"   |  4
-------------------------
```

**为了支持前缀匹配，查询会执行以下的步骤**：

1. **遍历词条列表并找到以 `W1` 开头的词条。**
2. **收集对应的文档 ID。**
3. **移动到下一个词条。**
4. **如果该词条也以 `W1` 开头，那么重复步骤 2；否则结束操作。**

> [!warning] 性能红线（原文算例）
> **想象一下当倒排索引含有一百万个以 `W1` 开头的邮政编码时的情景，`prefix` 查询需要访问一百万个词条来得到结果。而前缀越短，就意味着需要访问越多的词条。**
> **如果我们查询前缀为 `W`，而不是 `W1` 的词条，可能会匹配多达一千万个词条。**
> **`prefix` 查询和过滤器对于即时（Ad-hoc）的前缀匹配是有用处的，但是在使用它们的时候需要小心。对于拥有少量词条的字段可以随意地使用，但是它们的扩展性较差，可能会让你的集群承受过多的压力。**

> [!info] 为什么能用二分 + 顺序扫描
> 因为**倒排索引的词条列表是有序的**（见 15.2 的表按字典序排列），所以"找到第一个以 `W1` 开头的词"是 O(log n)，之后**顺序扫描直到前缀不再匹配**即可。代价在于**匹配到的词条数量**。

#### 15.4 通配符和正则表达式查询

- **`wildcard` 查询和 `prefix` 查询类似，也是一个基于词条的低级别查询。但是它能够让你指定一个模式（Pattern），而不是一个前缀（Prefix）。**
- **它使用标准的 shell 通配符：`?` 用来匹配任意字符，`*` 用来匹配零个或者多个字符。**

```bash
GET /my_index/address/_search
{
    "query": {
        "wildcard": {
            "postcode": "W?F*HW" 
        }
    }
}
```

**只想匹配以 W 开头、紧跟着数字的邮政编码 → 使用 `regexp` 查询**：

```bash
GET /my_index/address/_search
{
    "query": {
        "regexp": {
            "postcode": "W[0-9].+" 
        }
    }
}
```

> [!warning] 性能红线
> **`wildcard` 和 `regexp` 查询的工作方式和 `prefix` 查询完全一样。这也意味着使用它们存在相同的风险。对一个含有很多不同词条的字段运行这类查询是非常消耗资源的。**
> **避免使用一个以通配符开头的模式（比如 `*foo` 或者正则表达式 `.*foo`）。**
> （以通配符开头 = 无法利用有序性做前缀定位 = 全表扫描。）

##### 15.4.1 在 analyzed 字段上的行为

> [!note] 核心考点
> **`prefix`、`wildcard` 以及 `regexp` 查询基于词条进行操作。如果你在一个 analyzed 字段上使用了它们，它们会检查字段中的**每个词条**，而不是整个字段。**

假设 `title` 字段含有 `"Quick brown fox"`，**它会产生词条 `quick`、`brown` 和 `fox`**：

| 查询 | 是否匹配 | 原因 |
|---|---|---|
| `{ "regexp": { "title": "br.*" }}` | **能匹配** | `brown` 以 `br` 开头 |
| `{ "regexp": { "title": "Qu.*" }}` | **不匹配** | 索引里是小写 `quick`，没有 `Qu` 开头的词条 |
| `{ "regexp": { "title": "quick br*" }}` | **不匹配** | **单个词条里没有 `quick br*` 这种东西**（`quick` 和 `brown` 是两个词条） |

#### 15.5 查询期间的即时搜索（match_phrase_prefix）

**用户已经习惯于在完成输入之前就看到搜索结果了——这被称为即时搜索。** **有多种方式可以达到我们的目的！首先我们从最简单的方式开始：你不需要以任何的方式准备你的数据，就能够在任何全文字段（Full-text Field）上实现即时搜索。**

**在短语匹配（Phrase Matching）`match_phrase` 查询中。对于查询期间的即时搜索，我们可以使用该查询的一个特例，即 `match_phrase_prefix` 查询**：

```json
{
    "match_phrase_prefix" : {
        "brand" : "johnnie walker bl"
    }
}
```

| 要点 | 说明 |
|---|---|
| ① 机制 | **和 `match_phrase` 查询的工作方式基本相同，除了它会将查询字符串中的最后一个单词当做一个前缀。** 换言之，前面的例子会查找：**`johnnie` → 紧接着的是 `walker` → 紧接着的是以 `bl` 开头的单词** |
| ② slop | **和 `match_phrase` 查询一样，它能够接受一个 `slop` 参数来让单词间的顺序和相对位置不那么严格** |

```json
{
    "match_phrase_prefix" : {
        "brand" : {
            "query": "walker johnnie bl", 
            "slop":  10
        }
    }
}
```

> **但是，查询字符串中的最后一个单词总是会被当做一个前缀。**

##### 15.5.1 用 max_expansions 限制前缀扩展

- **`match_phrase_prefix` 查询和 `prefix` 查询一样相当消耗资源——一个前缀 `a` 你能够匹配非常非常多的词条。匹配这么多的词条不仅会消耗很多资源，同时对于用户而言也是没有多少用处的。**
- **可以通过将参数 `max_expansions` 设置成一个合理的数值来限制前缀扩展（Prefix Expansion）的影响，比如 50：**

```json
{
    "match_phrase_prefix" : {
        "brand" : {
            "query":          "johnnie walker bl",
            "max_expansions": 50
        }
    }
}
```

> **`max_expansions` 参数会控制能够匹配该前缀的词条的数量。它会找到首个以 `bl` 开头的词条然后开始收集（以字母表顺序），直到所有以 `bl` 开头的词条都被遍历了，或者得到了比 `max_expansions` 更多的词条。**

> [!warning] 实时性要求
> **不要忘了在用户每敲入一个字符的时候，该查询就要被执行一次，因此它的速度需要快。如果第一个结果集不符合用户的期望，那么他们就会继续输入直到得到他们需要的结果。**

> [!warning] 原文笔误标注
> 原文句子"**个前缀 `a` 你能够匹配非常非常多的词条**"存在**缺字/语序错乱**，应为"**一个前缀（比如 `a`）你能够匹配非常非常多的词条**"。此处如实标注。

#### 15.6 索引期间的优化

> [!abstract] 核心思想
> **通过在索引期间准备你的数据，可以让你的搜索更加灵活并更具效率，而不是在查询期间。**

##### 15.6.1 部分匹配与 n-gram

| 要点 | 说明 |
|---|---|
| ① 收益 | **为了部分匹配而提前准备你的数据能够增加搜索性能** |
| ② 工具 | **在索引期间准备数据意味着选择正确的分析链（Analysis Chain），为了部分匹配我们选择的工具叫做 n-gram** |

> **一个 n-gram 可以被想象成一个单词上的滑动窗口（Moving Window），n 表示的是长度。**

对单词 **`quick`** 取 n-gram，结果取决于选择的长度：

| 长度 | 结果 |
|---|---|
| **长度 1（unigram）** | `[ q, u, i, c, k ]` |
| **长度 2（bigram）** | `[ qu, ui, ic, ck ]` |
| **长度 3（trigram）** | `[ qui, uic, ick ]` |
| **长度 4（four-gram）** | `[ quic, uick ]` |
| **长度 5（five-gram）** | `[ quick ]` |

**edge n-gram（边缘 n-gram）**：

> **单纯的 n-grams 对于匹配单词中的某一部分是有用的。然而，对于即时搜索，我们使用了一种特殊的 n-grams，被称为边缘 n-grams（Edge n-grams）。边缘 n-grams 会将起始点放在单词的开头处。**

单词 **`quick`** 的边缘 n-gram：

```
q
qu
qui
quic
quick
```

> [!note] 为什么 edge n-gram 适合即时搜索
> **注意到它遵循了用户在搜索 "quick" 时的输入形式。换言之，对于即时搜索而言它们是非常完美的词条。**

> [!warning] 原文笔误标注
> 原文"在索引期间**准别**数据"应为"**准备**数据"。

##### 15.6.2 索引期间的即时搜索：准备索引

**① 配置一个自定义的 `edge_ngram` 词条过滤器，我们将它称为 `autocomplete_filter`**：

```json
{
    "filter": {
        "autocomplete_filter": {
            "type":     "edge_ngram",
            "min_gram": 1,
            "max_gram": 20
        }
    }
}
```

> **对于此词条过滤器接受的任何词条，它都会产生一个最小长度为 1，最大长度为 20 的边缘 ngram。**

**② 将该词条过滤器配置在自定义的解析器中，该解析器名为 `autocomplete`**：

```json
{
    "analyzer": {
        "autocomplete": {
            "type":      "custom",
            "tokenizer": "standard",
            "filter": [
                "lowercase",
                "autocomplete_filter" 
            ]
        }
    }
}
```

> **以上的解析器会使用 `standard` 分词器将字符串划分为独立的词条，将它们变成小写形式，然后为它们生成边缘 ngrams。**

**③ 创建索引的完整请求**：

```bash
PUT /my_index
{
    "settings": {
        "number_of_shards": 1, 
        "analysis": {
            "filter": {
                "autocomplete_filter": { 
                    "type":     "edge_ngram",
                    "min_gram": 1,
                    "max_gram": 20
                }
            },
            "analyzer": {
                "autocomplete": {
                    "type":      "custom",
                    "tokenizer": "standard",
                    "filter": [
                        "lowercase",
                        "autocomplete_filter" 
                    ]
                }
            }
        }
    }
}
```

**④ 用 analyze API 验证行为**：

```bash
GET /my_index/_analyze?analyzer=autocomplete
quick brown
```

```json
q
qu
qui
quic
quick
b
br
bro
brow
brown
```

**⑤ 通过 update-mapping API 把它应用到字段**：

```bash
PUT /my_index/_mapping/my_type
{
    "my_type": {
        "properties": {
            "name": {
                "type":     "string",
                "analyzer": "autocomplete"
            }
        }
    }
}
```

```bash
POST /my_index/my_type/_bulk
{ "index": { "_id": 1            }}
{ "name": "Brown foxes"    }
{ "index": { "_id": 2            }}
{ "name": "Yellow furballs" }
```

##### 15.6.3 查询该字段（**本章最大的坑**）

```bash
GET /my_index/my_type/_search
{
    "query": {
        "match": {
            "name": "brown fo"
        }
    }
}
```

> [!warning] **你会发现两份文档都匹配了**——即 **`Yellow furballs` 既不包含 `brown`，也不包含 `fo`**，却也被返回了。

**用 validate-query API 定位问题**：

```bash
GET /my_index/my_type/_validate/query?explain
{
    "query": {
        "match": {
            "name": "brown fo"
        }
    }
}
```

```
name:b name:br name:bro name:brow name:brown name:f name:fo
```

| 分析 | 说明 |
|---|---|
| 现象 | **得到的解释说明了查询会寻找查询字符串中每个单词的边缘 ngrams** |
| 根因 | **`name:f` 这一条件满足了第二份文档，因为 `furballs` 被索引为 `f`、`fu`、`fur` 等** |
| 本质 | **`autocomplete` 解析器被同时适用在了索引期间和搜索期间——通常而言这都是正确的行为。但是当前的场景是为数不多的不应该使用该规则的场景之一** |

**解法：索引期用 autocomplete，查询期用 standard**

> **我们需要确保在倒排索引中含有每个单词的边缘 ngrams，但是仅仅匹配用户输入的完整单词（`brown` 和 `fo`）。**

**方法一：直接在查询中指定分析器**（**一种改变搜索期间分析器的方法**）：

```bash
GET /my_index/my_type/_search
{
    "query": {
        "match": {
            "name": {
                "query":    "brown fo",
                "analyzer": "standard" 
            }
        }
    }
}
```

**方法二：在映射中分别指定 `index_analyzer` 和 `search_analyzer`**：

```bash
PUT /my_index/my_type/_mapping
{
    "my_type": {
        "properties": {
            "name": {
                "type":            "string",
                "index_analyzer":  "autocomplete", 
                "search_analyzer": "standard" 
            }
        }
    }
}
```

> **因为我们只是想修改 `search_analyzer`，所以可以在不对数据重索引的前提下对映射进行修改。**

修改后 validate 的解释变为：

```
name:brown name:fo
```

> [!note] 性能收益（核心结论）
> **因为大部分的工作都在索引期间完成了，查询需要做的只是查找两个词条：`brown` 和 `fo`，这比使用 `match_phrase_prefix` 来寻找所有以 `fo` 开头的词条更加高效。**

> [!warning] 术语更新
> 现代 ES 里 **`index_analyzer` 已重命名为 `analyzer`**，`search_analyzer` 保留。等价写法：`{"type":"text","analyzer":"autocomplete","search_analyzer":"standard"}`。
> 另外现代 ES 提供了专门的 **`search_as_you_type` 字段类型**和 **`completion` suggester**，比手工 edge_ngram 更高效。

> [!question] 第 15 章自测
> 1. 部分匹配的三个常见用例？为什么先考虑词干提取？
> 2. `prefix` 查询内部四步？为什么说它"更像过滤器"？与 `prefix` 过滤器的唯一区别？
> 3. 前缀越短代价越大——用 "W1" vs "W" 的例子说明。
> 4. 为什么不能以通配符开头？在 analyzed 字段上 `Qu.*` 为什么匹配不到 "Quick brown fox"？
> 5. `match_phrase_prefix` 与 `match_phrase` 的差别？`max_expansions` 怎么工作？
> 6. n-gram 与 edge n-gram 的区别？`quick` 的 bigram 与 edge n-gram 分别是什么？
> 7. **为什么自动补全场景必须打破"索引期分析器 = 查询期分析器"？** 两种改法分别是什么？
> 8. 为什么改 `search_analyzer` 不需要重索引，而改 `index_analyzer` 需要？

### 第 16 章 超越全文检索

> [!abstract] 本章主线
> 检索之外，ES 还提供四大块能力：**聚合（aggregations）→ 切面（facets，已过时的前身）→ 建议器（suggester，拼写纠错 + 自动完成）→ 预匹配器（percolator，反转搜索逻辑）**，最后是**附件文件处理**。
> 本章原文编号沿用资料的 **6.1 ~ 6.5**（与本章 16.x 编号体系不同），笔记中标注为「原 6.x」以便对照。

#### 16.1 聚合（原 6.1）

##### 16.1.1 一般查询结构

- **为了使用聚合，需要在查询中增加一个额外的节点**：

```json
{
	"query" : {...},
	"aggs": {...}
}
```

- **`aggs` 属性（可以写成 `aggregations`）可以定义任意数量的聚合，键值定义了聚合的名称**（用于区分服务器响应中的特定聚合）。

```bash
curl 'localhost:9200/_search? Search_type=count & pretty' -d ' {
	"aggs" : {
		"years" : {
			"stats" : {
				"field" : "year"
			}
		},
		"words": {
			"terms": {
				"field": "copies"
			}
		}
	}
}'
```

> **查询定义了两个聚合。名为 `years` 的聚合显示 `year` 字段的统计信息，`words` 聚合包含给定字段中所有使用词条的信息。**

```json
{
	...
	"aggregations": {
		"words": {
			"buckets": [
			{ "key": 0, "doc_count": 2 },
			{ "key": 1, "doc_count": 1 },
			{ "key": 6, "doc_count": 1 }
			]
		},
		"years": {
			"count":4
			"min": 1886,
			"max": 1961,
			"avg": 1928,
			"sum", 7712
		}
	}
}
```

> [!note] 两类结果的形态差异
> **第一个聚合（`years`）返回给定字段一般统计，它是从所有匹配文档中搜集而来的。第二个聚合（`words`）创建了名为 bucket 的聚合，基于返回文档计算而来，每个聚合值都出现在集合里。有多种聚合类型，每种都返回不同的结果。**

> [!warning] 原文笔误标注
> ① 请求 URL 写作 **`? Search_type=count & pretty`**（大写 S、参数间有空格），正确应为 `?search_type=count&pretty`。
> ② 响应中 `"sum", 7712` **用了逗号而非冒号**，应为 `"sum": 7712`。
> ③ `"count":4` **缺少结尾逗号**。

##### 16.1.2 可用的聚合

**有两种聚合：度量聚合和桶聚合。**

###### 度量聚合（Metrics）

**度量聚合接受一个输入文档集并生成至少一个统计值。**

**① `min`、`max`、`sum`、`avg` 聚合**

- **它们对给定字段分别返回最小值、最大值、总和和平均值。任何数字类型字段都可以作为这些值的源。**

```json
{
	"aggs": {
		"min_year": {
			"min": { "field": "year" }
		}
	}
}
```

```json
"min_year": { "value":1886 }
```

**② 使用脚本**：**输入值也可以由脚本生成。如果想找到 `year` 字段所有值的最小值，且要从这些值中减去 1000**：

```json
{
	"aggs": {
		"min_year": {
			"min": { "script": "doc['year'].value-1000" }
		}
	}
}
```

**③ `value_count` 聚合**：**与前面类似，只是输入字段不一定是数值类型。**

```json
{
	"aggs": {
		"number_of_items": {
			"value_count": { "field": "characters" }
		}
	}
}
```

```json
"number_of_items": { "value":31 }
```

> **从所有文档的 `characters` 字段计算所有标记。**

**④ `stats` 和 `extended_stats` 聚合**：**它们可看成是在单一聚合对象中返回所有前面描述聚合的一种聚合。**

```json
"stats_year":{
	"count":4, "min":1886, "max":1961, "avg":1928, "sum":7712
}
```

**`extended_stats` 包含更多信息**：

```json
"stats_year":{
	"count":4,
	"min":1886,
	"max":1961,
	"avg":1928,
	"sum":7712,
	"sum_of_squares":14861654,  // 平方和
	"variance":729.5,           // 方差
	"std_deviation":27.00008255353139 // 标准差统计
}
```

###### 桶聚合（Buckets）

- **桶聚合会返回很多子集，并限定输入数据到一个特殊的叫做桶的子集中。可以把桶聚合想象成类似切面的功能。**

**① `terms` 聚合**

- **为字段中每个词条返回一个桶。这允许生成字段每个值的统计值**，例如：
  - 每年出版多少书？
  - 多少书可以用来出借？
  - 最多的书有多少册？

```json
{
	"aggs": {
		"avai": {
			"terms" : { "field": "copies" }
		}
	}
}
```

```json
"avai" : {
	"buckets" : [
		{ "key" : 0, "doc_count": 2 },
		{ "key" : 1, "doc_count": 1 },
		{ "key": 6,  "doc_count": 6 }
	]
}
```

| 要点 | 说明 |
|---|---|
| 解读 | **两本书只有一本（`key` 属性等于 0 的桶），一本书有另一本（`key` 等于 1 的桶），一本书有另外 6 本（`key` 等于 6 的桶）** |
| 默认排序 | **默认，桶按照 `doc_count` 排序**，添加 `order` 属性来改变 |
| 按 key 排序 | **为了使用 `key` 属性值对聚合排序，可以发送 `"order": {"_term": "asc"}`** |
| 另一种排序 | **另一个选择是按 `_count` 排序，即默认的 `doc_count` 排序** |
| `size` | **`size` 属性定义最多返回多少桶** |

```json
{
	"aggs": {
		"avai": {
			"terms" : {
				"field": "copies",
				"size": 40,
				"order": {"_term": "asc"}
			}
		}
	}
}
```

**② `range` 聚合**

**`range` 聚合使用定义的范围来创建桶。**

```json
{
	"aggs": {
		"years": {
			"range": {
				"field": "year",
				"ranges": [
					{"to": 1850},
					{"from": 1851, "to":1900},
					{"from": 1901, "to":1950},
					...
				]
			}
		}
	}
}
```

```json
"years" : {
	"buckets" : [
		{ "to" : 1850,              "doc_count": 0 },
		{ "from" : 1851, "to": 1900, "doc_count": 1 },
		...
	]
}
```

**`keyed: true` —— 为每个桶自动生成标签**：

```json
{
	"aggs": {
		"years": {
			"range": {
				"field": "year",
				"keyed": true,
				"ranges": [
					{"to": 1850},
					{"from": 1851, "to":1900},
					{"from": 1901, "to":1950},
					...
				]
			}
		}
	}
}
```

```json
"years" : {
	"buckets" : {
		"*-1850.0":    { "to" : 1850, "doc_count": 0 },
		"1851.0-1900.0": { "from" : 1851, "to": 1900, "doc_count": 1 },
		...
	}
}
```

> [!note] 结构变化
> **`buckets` 字段不再是表（`[]`），而是图（`{}`）。键值是从范围生成的。**
> **可以给每个桶一个名称，为每个范围添加 `key` 属性并把它的值设置为所需的名称。**

```json
{"key": "Before 18th century", "to": 1850},
{"key": "18th century", "from": 1851, "to":1900},
```

> [!warning] 原文笔误标注（两处）
> ① 上例 `{"key": "Before 18th century", to": 1850}` 中 **`to"` 少了开头的引号**。
> ② **标签语义错误**：`1851-1900` 是 **19 世纪**，原文却标为 `"18th century"`；`to: 1850` 标为 `"Before 18th century"` 也不准确（应为 19 世纪之前）。此处如实标注。

**③ `date_range` 聚合**

**`date_range` 类似 `range`。但它专用于日期类型的字段。**

```json
{
	"aggs": {
		"years": {
			"date_range": {
				"field": "published",
				"ranges": [
					{"to": "2009/12/31"},
					{"from": "2010/01/01", "to":"2010/12/31"},
					{"from": "2011/01/01"}
				]
			}
		}
	}
}
```

> **与 `range` 相同，唯一改变的是使用 ES 认可的字符串格式传递日期，或用自 1970-01-01 以来的毫秒数。**

```json
"years" : {
	"buckets" : [
		{ "to" : 126221700000, "to_as_string": "2009/12/31 00:00:00", "doc_count" : 1 },
		{ "from": 12623040000, "from_as_string": "2010/01/01 00:00:00",
		  "to" : 126221700000, "to_as_string": "2010/12/31 00:00:00", "doc_count" : 2 },
		...
	]
}
```

**用 `format` 属性定义日期格式**（例如显示月份名称）：

```json
{
	"aggs": {
		"years": {
			"date_range": {
				"field": "published",
				"format": "MMMM YYYY",
				"ranges": [
					{"to": "2009/12/31"},
					{"from": "2010/01/01", "to":"2010/12/31"},
					{"from": "2011/01/01"}
				]
			}
		}
	}
}
```

```json
{ "from": 12623040000, "from_as_string": "January 2010",
  "to" : 126221700000, "to_as_string": "December 2010", "doc_count" : 2 }
```

**随时间变化的聚合**（例如每个季度出版了多少报纸）：

```json
{
	"aggs": {
		"years": {
			"date_range": {
				"field": "published",
				"format": "dd-MM-YYYY",
				"ranges": [
					{"to": "now-9M/M"},
					{"to": "now-9M"},
					{"from": "now-6M/M"", "to": "now-9M/M""},
					{"from": "now-3M/M"}
				]
			}
		}
	}
}
```

> **`/M` 表示只取已被转换成月份的日期。这种表示方法可以只计算完整月。**

> [!warning] 原文笔误标注
> 上例 `{"from": "now-6M/M"", "to": "now-9M/M""}` 中**每个值末尾多了一个引号**（`"now-6M/M""`）。正确应为 `"now-6M/M"`。

**④ IPv4 range 聚合**

**它工作在定义成 `ip` 类型的字段上。**

```json
{
	"aggs": {
		"access": {
			"ip_range": {
				"field": "ip",
				"ranges": [
					{"from": "192.168.0.1", "to":"192.168.0.254"},
					{"mask": "192.168.1.0/25"}
				]
			}
		}
	}
}
```

> **同样可以使用 `keyed` 和 `key` 属性。**

**⑤ `missing` 聚合**

**查询多少没有定义 `title` 字段的条目，可以使用 `missing` 聚合**：

```json
{
	"aggs": {
		"missing_original_title": {
			"missing": { "field": "otitle" }
		}
	}
}
```

```json
"missing_original_title" : { "doc_count" : 2 }
```

> **有两个文档没有 `otitle` 字段。**

**⑥ `nested` 聚合**

```json
{
	"aggs": {
		"variations": {
			"nested": { "path": "variation" }
		}
	}
}
```

```json
"variations": { "doc_count": 2 }
```

> **上面意味着有两个嵌套文档使用提供的 `variations` 类型。**

**⑦ `histogram` 聚合**

```json
{
	"aggs": {
		"years": {
			"histogram": {
				"field": "year",
				"interval": 100
			}
		}
	}
}
```

> **新的信息片段是 `interval`，它定义了用于创建桶的每个范围的长度。上述例子中，桶以 100 年为周期创建。**

```json
"years" : {
	"buckets" : [
		{ "key" : 1800, "doc_count": 1 },
		{ "key" : 1900, "doc_count": 3 },
		...
	]
}
```

**⑧ `date_histogram` 聚合**

**`date_histogram` 是 `histogram` 聚合的一种特殊形式，专用在日期上。**

```json
{
	"aggs": {
		"years": {
			"date_histogram": {
				"field": "published",
				"format": "yyyy-MM-dd HH:mm",
				"interval": "10d"
			}
		}
	}
}
```

> **`interval` 表示 10 天，`interval` 的数字可以是浮点值，例如 `1.5m`，即每 1.5 分钟。**

**⑨ 时区**

- **ES 将所有日期存储成 UTC 时区，可以定义用于显示的时区。**
- **日期转换有两种方式：在把元素分配给桶之前转换日期，也可以在分配之后转换。因此，取决于所选方法和桶的定义，一个元素可能分配给不同的桶。**
- **有两个属性定义此行为：`pre_zone` 和 `post_zone` 或 `time_zone`。**

| 设置方式 | 示例 |
|---|---|
| **设置小时偏移** | **`pre_zone:-4`** 或 **`time_zone: 5`** |
| **使用日期格式** | **`pre_zone: "-4:30"`** |
| **使用时区名字** | **`time_zone: "Europe/Warsaw"`** |

> [!warning] 核心考点：pre_zone vs post_zone
> **`pre_zone`（分配前转换）会改变元素落入哪个桶；`post_zone`（分配后转换）只改变显示。** 跨时区做"按月/按天"统计时，**必须想清楚用哪个**，否则日界线附近的文档会归错桶。

##### 16.1.3 聚合的嵌套

```json
{
	"aggs": {
		"variations": {
			"nested": { "path": "variation" },
			"aggs": {
				"sizes": {
					"term": { "field": "variation.size" }
				}
			}
		}
	}
}
```

```json
"variations": {
	"doc_count": 2,
	"sizes": {
		"buckets": [
			{ "key": "XL",  "doc_count": 1 },
			{ "key": "XXL", "doc_count": 1 }
		]
	}
}
```

> **ES 从父聚合中取得结果，并对其使用 `terms` 聚合分析。**

**进一步嵌套 / 同级并列**：

- **聚合设置可以进一步嵌套，理论上，可以无限嵌套聚合，也可以在同一级别上有更多的聚合。**

```json
{
	"aggs": {
		"years": {
			"range": {
				"field": "year",
				"ranges": [ {"to": 1850}, {"from": 1851, "to":1900}, {"from": 1901, "to":1950}, ... ]
			},
			"aggs": {
				"statistics": { "stats": {} }
			}
		}
	}
}
```

```json
{
	"from": 1851,
	"to": 1900,
	"doc_count": 1,
	"statistics": { "count": 1, "min": 1886, "max": 1886, ... }
}
```

> [!warning] 原文笔误标注
> 16.1.3 第一个示例里子聚合类型写作 **`"term"`**（单数），ES 中正确关键字是 **`terms`**。

##### 16.1.4 桶排序和嵌套聚合

- **`terms` 聚合中可以使用桶的键值或文档数量排序，ES 还可以使用嵌套聚合里的值进行排序。**

```json
{
	"aggs": {
		"avai": {
			"terms": {
				"field": "copies",
				"order": {"numbers.avg": "desc"}
			},
			"aggs": {
				"numbers": { "stats": {} }
			}
		}
	}
}
```

> [!note] 记忆锚点
> `"order": {"<子聚合名>.<指标>": "desc"}` —— 这是"**按子聚合结果排序父桶**"的标准写法，用于做"平均分最高的分类排行"这类需求。

##### 16.1.5 全局和子集

- **聚合框架允许操作由查询返回的过滤文档，或相反，完全忽略查询。还可以混用这两种方法。**

```json
{
	"query": {
		"filtered": {
			"query":  { "match_all": {} },
			"filter": { "term": { "available": "true" }}
		}
	},
	"aggs": {
		"with_gloabl": {
			"global": {},
			"aggs": {
				"copies": { "value_count": { "field": "copies" }}
			}
		},
		"without_global": {
			"value_count": { "field": "copies" }
		}
	}
}
```

```json
"aggregations": {
	"without_global": { "value":2 },
	"with_global": {
		"doc_count":4,
		"copies": { "value":4 }
	}
}
```

| 聚合 | 行为 |
|---|---|
| **`global`** | **`global` 聚合创建一个包含当前搜索范围的所有的文档的桶（即所有的用于搜索的索引和类型），但忽略定义的查询** |
| **`without_global`** | **使聚合只在由查询返回的文档上工作** |

> **有 2 个文档与查询匹配。`with_global` 忽略查询，操作于索引中的每个文档，意味着所有的四本书。**
> （原文末句写作"操作**与**索引中的每个文档"，应为"**于**"，系笔误。）

**在聚合中使用过滤器**：**包含的文档被指定的过滤器减少。**

```json
{
	"aggs": {
		"with_filter": {
			"filter": { "terms": { "available": "true" }},
			"aggs": {
				"copies": { "value_count": { "field": "copies" }}
			}
		},
		"without_global": {
			"value_count": { "field": "copies" }
		}
	}
}
```

> **效果和 1 类似。**

**包含和排除（include / exclude）**：

> **`terms` 聚合有另一种方法减少聚合数量：在字符串值上的 `include`/`exclude` 功能。**

```json
{
	"aggs": {
		"availablility": {
			"terms": {
				"field": "characters",
				"exclude": "al.*",
				"include": "a.*"
			}
		}
	}
}
```

> **查询运行在一个正则上。它排除了所有以 `al` 开头的词条，但包含所有以 `a` 开头的词条。**

> [!warning] 原文笔误标注
> 上例 `"field": "copies"，` 与 `{"field": "copies"，"size": 40` 中用了**中文全角逗号「，」**。JSON 不合法，应为英文逗号。

#### 16.2 切面（Facets，原 6.2）

> [!warning] 已废弃
> **切面提供了聚合模块功能的一个子集，ES 创建者希望所有用户从切面迁移到上述的聚合模块。**
> **Facets 在 ES 1.0 被弃用、2.0 起彻底移除。** 本节内容作为**历史演进**和**概念对照**来复习即可。

##### 16.2.1 文档结构

```json
{
	"mappings": {
		"doc": {
			"properties": {
				"id" : {"type": "long", "store": "yes"},
				"date" : {"type": "date", "store": "no"},
				"tags" : {"type": "string", "store": "no", "index":"not_analyzed"},
				"total" : {"type": "long", "store": "no"},
			}
		}
	}
}
```

> [!warning] 核心提醒（原文）
> **在处理字符串时，应该避免在分析字段上做切面操作，结果可能是不可读的。**
> （因为切面会把 `quick brown fox` 拆成三个词分别统计。）

##### 16.2.2 返回的结果

**返回的结果包含切面类型的数据，以及其他数据**：

| 字段 | 含义 |
|---|---|
| **`_type`** | **定义使用的切面类型，每个切面都将提供此参数** |
| **`missing`** | **定义多少文档没有足够的数据（比如缺乏字段）来计算切面** |
| **`total`** | **定义切面计算中存在的标记数量** |
| **`other`** | **定义未被包含进返回计数的切面值（比如，terms 切面中的词条）的数量** |

```json
{
	{...}
	"facets" : {
		"tags": {
			"_type": "terms",
			"missing": 5324,
			"total":152435,
			"other": 14323,
			"terms" : [{
				"term": "test",
				"count": 119
				}, {
					"term": "personal",
					"count": 1063
				},
				...
			]
		}
	}
}
```

> **切面运行在 `tags` 字段上，共有 152435 个标记被切面模块处理，14323 未包含在结果中。5324 的文档在 `tags` 字段上没有值。`test` 词条出现 119 次……**
> （原文写作"**公有**152435 个标记"，应为"**共有**"。）

##### 16.2.3 使用查询进行切面计算

- **查询是最简单的切面类型，它允许在切面结果中得到与查询匹配的文档的数量。可以包含多个查询来获得多项切面结果。**

```json
{
	"query": {"match_all": {}},
	"factes": {
		"my_q_facet": {
			"query": { "term": {"tags", "personal"} }
		}
	}
}
```

```json
{
	{..},
	"facets": {
		"my_q_facets": { "_type": "query", "count": 1081 }
	}
}
```

> **查询匹配的数量为 1081。**

> [!warning] 原文笔误标注
> 请求节点名写作 **`"factes"`**，正确应为 **`"facets"`**（下文多处同样错误）。另 `"term": {"tags", "personal"}` 用了逗号而非冒号，响应中的名字也从 `my_q_facet` 变成了 `my_q_facets`。

##### 16.2.4 使用过滤器进行切面计算

- **除了使用查询以外，ES 允许使用过滤器来计算切面。过滤器本身可以使用 ES 查询 DSL，并且在单个请求可以使用多个过滤器切面。**

```json
{
	"query": {"match_all": {}},
	"factes": {
		"my_filter_facet": {
			"filter": { "term": {"tags", "personal"} }
		}
	}
}
```

```json
{
	{..},
	"facets": {
		"my_filter_facet": { "_type": "filter", "count": 1081 }
	}
}
```

> [!note] 性能结论
> **`filter` 切面的速度比 `query` 切面或包装查询的 `filter` 切面更快。**（因为不评分 + 可缓存，与第 7/11 章的结论一致。）

##### 16.2.5 terms 切面

- **切面允许指定一个字段，ES 使用这个字段并返回该字段上最频繁的词条。**

```json
{
	"query": {"match_all": {}},
	"factes": {
		"my_facet_result": {
			"terms": {"field": "tags"}
		}
	}
}
```

**terms 切面的额外参数（8 个，必背）**：

| 参数 | 说明 |
|---|---|
| ① **`size`** | **最多返回多少个最频繁的词条。后面词条的文档数目将包含在结果的 `other` 字段中** |
| ② **`shard_size`** | **指定执行查询的节点上每个分片会获取多少结果。在字段上的独特词条数目大于 `size` 参数的情况下，它允许提高 terms 切面的精确度。一般来说，`size` 越大精确度越高，但计算更昂贵。为了避免返回一个很长的结果列表，可以把 `shard_size` 设置为一个比 `size` 参数值大的值。这会告诉 ES 使用它计算切面，但仍然会返回一个不超过 `size` 大小的词条。记住，`shard_size` 不能设置为小于 `size` 参数的值** |
| ③ **`order`** | **指定切面的排序。可以设置为：`count`（默认值，按照频率排序）、`term`（按字母升序）、`reverse_count`、`reverse_term`** |
| ④ **`all_terms`** | **设置为 `true` 时，将返回所有词条，即使那些不匹配任何文档的词条** |
| ⑤ **`exclude`** | **此参数指定一组词条，它们将从切面被排除** |
| ⑥ **`regex`** | **指定正则。控制哪些词条应该被包含在计算中** |
| ⑦ **`script`** | **指定一个脚本。用于在切面计算中处理词条** |
| ⑧ **`fields`** | **是一个数组，指定切面计算中的多个字段（使用该参数时不再使用 `field` 参数）。ES 将返回跨多个字段的聚合。此属性也可以包含一个特殊值 `_index`，如果该值存在，则按照每个索引返回计算值。因此我们能区分来自多个索引的切面计算值（当我们对多个索引执行查询时）** |

> [!note] `shard_size` 的必要性（重要）
> 分布式 terms 统计是**每个分片各自取 top-N 再合并**的，所以**真实 top-N 可能被分片丢掉**。把 `shard_size` 调大（> `size`）能**提高精确度**，代价是更多计算。这是 ES 聚合"**近似准确**"的经典体现。

##### 16.2.6 基于范围的切面

- **基于范围的切面使我们根据定义好的一组范围获取文档数。此外，还可以获取指定字段的汇总数据。**

```json
{
	"query": {"match_all": {}},
	"factes": {
		"range_facet_result": {
			"range": {
				"field": "total",
				"ranges": [
					{"to": 90},
					{"from": 90, "to": 180},
					{"from": 180}
				]
			}
		}
	}
}
```

```json
{
	{...}
	"facets" : {
		"range_facet_result": {
			"_type": "range",
			"ranges": [
				{
					"to": 90.0,
					"count": 18210,
					"min": 0.0,
					"max": 89.0,
					"total_count": 18210,
					"total": 3948
					"mean": 2.1888
				}, {
					"from": 90.0,
					"to": 180.0,
					...
				},
				...
			]
		}
	}
}
```

**每个范围的切面的统计信息（8 项）**：

| 字段 | 含义 |
|---|---|
| ① `from` | **范围的左界** |
| ② `to` | **范围的右界** |
| ③ `min` | **定义了给定范围内，用作切面的字段的最小值** |
| ④ `max` | **定义了给定范围内，用作切面的字段的最大值** |
| ⑤ `count` | **定义了落在指定范围内的字段值的文档数目** |
| ⑥ `total_count` | **定义了落在指定范围内的字段值的文档总数**（**对于单值字段来说，应该和 `count` 相等；对于多值字段来说，可能不相等**） |
| ⑦ `total` | **定义落在指定范围内的所有字段值的总和** |
| ⑧ `mean` | **定义了落在指定范围内用作 range 切面的字段值的均值** |

> [!note] 用不同字段做统计
> **如果计算聚合数据统计的字段跟计算范围的字段不一样，可以用两个属性：`key_field` 和 `key_value`。前者指定哪个字段用于检查是否属于给定范围，后者指定哪个字段的值用于聚合计算。**
> （原文第二个属性名为 `key_value`，现代 ES / 后续示例里对应的是 `value_field`，见 16.2.9。）

> [!warning] 原文笔误标注
> 响应中 `"total": 3948` **缺少结尾逗号**。

##### 16.2.7 数值和日期直方图

- **直方图切面可以根据字段值的间隔建立一个字段值的直方图（对数值和日期型字段）。**

```json
{
	"query": {"match_all": {}},
	"facets": {
		"total_histogram": {
			"histogram": {
				"field": "total",
				"interval": 1000
			}
		}
	}
}
```

> **`histogram` 切面除了 `field` 还有 `interval` 属性。**

```json
{
	{...}
	"facets": {
		"total_histogram" : {
			"_type": "histogram",
			"entries": [
				{ "key":0,    "count": 18885 },
				{ "key":1000, "count": 33 },
				{ "key":2000, "count": 12 },
				...
			]
		}
	}
}
```

> **落入到 0~1000 范围内有 18885 个文档。**
> **`date_histogram` 用于日期类型，可以使用 `day`、`week`、`hour`、`minute`、`month`、`year` 等作为 `interval`。**

##### 16.2.8 数值型字段统计数据的计算

- **`statistical` 切面用于统计数据，可以得到计数、总和、平方和、方差等信息。**

```json
{
	"query": {"match_all": {}},
	"facets": {
		"statistical_test": {
			"statistical": { "field": "total" }
		}
	}
}
```

##### 16.2.9 词条统计数据的计算

- **`term_stats` 结合了 `statistical` 和 `term` 切面类型，提供基于一个字段的值来统计另一个字段的能力。**

```json
{
	"query": {"match_all": {}},
	"facets": {
		"total_tags": {
			"term_stats": {
				"key_field": "tags",
				"value_field": "total"
			}
		}
	}
}
```

```json
{
	{...}
	"facets": {
		"total_tags" : {
			"_type": "term_stats",
			missing: 54751,
			"terms": [
				{
					"term": "personal",
					"count": 18885,
					"total_count": 254,
					"min": 0.0,
					"total": 707.0
				},
				...
			]
		}
	}
}
```

> **切面结果根据词条进行划分，注意每个词条都返回一组统计，跟 `ranges` 切面中一样。这是因为使用了数值型字段（`total` 字段）来为每个字段计算切面的值。**

##### 16.2.10 切面结果过滤（原 6.2.11）

> [!warning] 核心考点
> **查询中过滤器并不会缩小切面结果的范围——切面的计算是基于查询匹配的文档。**
> **可能希望切面定义中包含想要的过滤器，任意一个过滤器都可以用在切面中。**

```json
{
	"query": {"match_all": {}},
	"facets": {
		"tags": {
			"terms": { "field": "tags" }
			"facet_filter": {
				"term": {"tags": "fashion"}
			}
		}
	}
}
```

> **希望查询所有文档，但只对 `tags` 字段中含有 `fashion` 词条的文档来为多值字段 `tags` 计算切面。**

> [!warning] 原文笔误标注与编号缺失
> ① `"terms": { "field": "tags" }` 后**缺少逗号**。
> ② 语料中 **6.2.10 缺失**，直接从 6.2.9 跳到 6.2.11。此处如实标注。

#### 16.3 使用建议器（Suggester，原 6.3）

- **从 ES 0.9 起，可以使用建议器。在考虑性能的情况下，允许纠正用户的拼写错误，以及构建一个自动完成功能。**

##### 16.3.1 可用的建议器类型

| 类型 | 说明 |
|---|---|
| ① **`term`** | **更正每个传入的单词，在非短语查询中很有用，比如单词条查询** |
| ② **`phrase`** | **工作在短语中，返回一个恰当的短语** |
| ③ **`completion`** | **旨在提供快速高效的自动完成功能** |

##### 16.3.2 包含建议器

**在查询结果中得到建议** —— 使用 `match_all` 查询尝试为 `serlock holnes` 短语得到一个建议（**该短语包含两处拼写错误的词条**）：

```bash
curl -XGET 'localhost:9200/library/_search?pretty' -d '{
	"query" : {
		"match_all" : {}
	},
	"suggest": {
		"first_suggestion": {
			"text": "serlock holnes",
			"term": {
				"field": "_all"
			}
		}
	}
}'
```

**为同样的文本得到多个建议** —— **把建议嵌套到 `suggest` 对象中，并把 `text` 属性设置为选择的建议对象**：

```bash
curl -XGET 'localhost:9200/library/_search?pretty' -d '{
	"query" : { "match_all" : {} },
	"suggest": {
		"first_suggestion": {
			"text": "serlock holnes",
			"term": { "field": "_all" }
		},
		"second_suggestion": {
			"term": { "field": "title" }
		}		
	}
}'
```

**建议器的响应**：

```json
{
	...
	"hits" : { "total": 4, ... },
	"suggest": {
		"first_suggestion": [
			{
			  "text": "serlock",
			  "offest": 0,
			  "length":7,
			  "options": [
				{ "text": "sherlock", "score": 0.85714287, "freq": 1 }
			  ]
			},
			{
			  "text": "honles",
			  "offest": 8,
			  "length":6,
			  "options": [
				{ "text": "honlmes", "score": 0.85714287, "freq": 1 }
			  ]
			}
		]
	}
}
```

| 要点 | 说明 |
|---|---|
| ① | **`term` 建议器为 `text` 参数中每个词条返回一个可能建议列表。`options` 包含给定的建议，如果 ES 没找到任何建议，它将为空** |
| ② `options.text` | **定义了建议的文本** |
| ② `options.score` | **定义了建议的得分，得分越高，建议越好** |
| ② `options.freq` | **该属性定义了建议的频率，频率代表在我们执行建议查询的索引上，该单词出现在文档中的次数** |

> [!warning] 原文笔误标注（多处）
> ① **`"offest"` 应为 `"offset"`**（缺 `s`），示例中同样错误。
> ② 输入文本是 `"serlock holnes"`，但响应里第二个词条的 `text` 写成 **`"honles"`**、建议写成 **`"honlmes"`**——**字母顺序明显错乱**（应为 `holnes` → `holmes`）。
> ③ 响应 JSON 的**括号/数组层级不匹配**（多出一个 `}` 和 `]`）。
> 以上如实标注。

##### 16.3.3 term 建议器

**机制**：**`term` 建议器基于字符串编辑距离工作。这意味着，通过更少字符的更改、添加或删除就可以让建议单词和原始单词一样，那么这样的建议最好。**

> **如 `worl` 和 `work`，需要把 `worl` 改成 `work`，把 `l` 改成 `k`，意味着编辑距离为 1。**
> **提供给建议器的文本是经过分析的，因此它将选择词条来建议。**

**配置选项**：

| 选项 | 说明 | 默认 |
|---|---|---|
| ① **`text`** | **这个选项定义希望得到的建议文本，此参数是必须的** | — |
| ② **`field`** | **这是另一个必须提供的参数。`field` 参数设置了为哪个字段生成建议** | — |
| ③ **`analyzer`** | **定义了分析器的名字，该分析器用作分析 `text` 参数提供的文本。如果未设置，ES 将使用 `field` 参数所指定的字段所用的分析器** | — |
| ④ **`size`** | **指定 `text` 参数中每个词条可以返回的建议的最大数字** | **5** |
| ⑤ **`sort`** | **指定 ES 返回的建议如何排序。默认设置为 `score`，即先按照建议的得分排序，然后按文档频率，最后按词条排。第二个可能值为 `frequency`，意味着结果首先按文档频率排序，然后按分数，最后按词条** | **`score`** |

**额外的 term 建议器选项**：

| 选项 | 说明 | 默认 |
|---|---|---|
| ① **`lowercase_terms`** | **当设置成 `true` 时，此选项将告诉 ES 把从 `text` 字段生成的所有经分析后的词条变成小写** | — |
| ② **`max_edits`** | **指定建议词条允许的最大编辑距离。只允许设置为 1 或 2** | **2** |
| ③ **`prefix_len`** | **如果在建议器的性能上挣扎，增加这个值可以提高整体性能，因为这时需要处理更少数量的建议** | **1** |
| ④ **`min_word_len`** | **指定了返回的建议列表词条的最少字符数** | **4** |
| ⑤ **`shard_size`** | **可以用它设置每个分片上应该读取的最大建议数量，把该参数设置为比 `size` 参数大的值，会得到更准确的文档频率，但代价是建议器性能的降低** | **等于 `size`** |

##### 16.3.4 phrase 建议器

- **它建立在 `term` 建议器上，但添加了额外的短语计算逻辑。**

```bash
curl -XGET 'localhost:9200/library/_search?pretty' -d '{
	....
	"suggest": {
		"text": "sherlock holnes",
		"our_suggestion": {
			"phrase" : {"field": "_all"}
		}
	}
}'
```

```json
{
	...
	"hits" : { "total": 4, ... },
	"suggest": {
		"our_suggestion": [
			{ "text": "sherlock holnes", "offest": 0, "length":7,
			  "options": [ { "text": "sherlock holmes", "score": 0.85714287, "freq": 1 } ] }
		]
	}
}
```

- **`phrase` 建议器基于 `term` 建议器，可以使用 `term` 建议器提供的一些配置选项，它们是 `text`、`size`、`analyzer` 和 `shard_size`。**
- **还有一些其他的选项**：

| 选项 | 说明 | 默认 |
|---|---|---|
| ① **`max_errors`** | **指定了可纠正的短语中包含错误词条的最大数目、或最大百分比。该参数可以设置为一个整形值，比如 1，或 `0~1` 之间的浮点数（此时为百分比）** | **1** |
| ② **`separator`** | **指定了用来在结果字段中分割词条的分隔符** | **空白符** |

> [!warning] 原文笔误标注
> `phrase` 建议器响应中 `"length": 7` 与输入的 `"sherlock holnes"`（14 字符）不符，且 `"offest"` 依旧拼错。如实标注。

##### 16.3.5 completion 建议器

- **`completion` 建议器允许创建字段完成。为了使用这种基于前缀的建议器，需要正确建立索引数据，在其中包含一个叫 `completion` 的专用字段。**

**① 创建索引**（自动完成显示图书作者，并额外返回该作者所写图书的标识符）：

```bash
curl -XPOST 'localhost:9200/authors' -d '{
	"mappings": {
		"author": {
			"properties": {
				"name": {"type": "string"},
				"ac": {
					"type": "completion",
					"index_analyzer": "simple",
					"search_analyzer": "simple",
					"payloads": true
				}
			}
		}
	}
}'
```

> **`payloads` 表示可以随建议一起返回一个额外的信息，即图书的标识符。**

**② 索引数据**：

```bash
curl -XPOST 'localhost:9200/authors/1' -d '{
	"name": "Fyodor Dostoevsky",
	"ac": {
		"input": {"fyoder", "dostoevsky"},
		"output": "Fyodor Dostoevsky",
		"payload": {"books": ["123456", "1234567"]}
	}
}',
```

| 属性 | 说明 |
|---|---|
| **`payload`** | **用于提供额外的返回信息** |
| **`input`** | **提供了建议器用来生成自动完成功能的输入信息，它将被用于匹配用户的输入** |
| **`output`**（可选） | **告诉建议器，应该为文档返回什么数据** |

**省略形式**（上述参数也可以省略）：

```bash
curl -XPOST 'localhost:9200/authors/1' -d '{
	"name": "Fyodor Dostoevsky",
	"ac": "Fyodor Dostoevsky"
}'	
```

**③ 查询**：

```bash
curl -XGET 'localhost: 9200/authors/_suggest?pretty' -d '{
	"authorsAutocomplete": {
		"text": "fyo",
		"completion": {
			"field": "ac"
		}
	}
}'
```

**模糊搜索（容忍拼写错误）** —— **添加一个 `fuzzy` 节点，并设置最大编辑距离为 2（表示最多允许 2 个错误）**：

```bash
curl -XGET 'localhost: 9200/authors/_suggest?pretty' -d '{
	"authorsAutocomplete": {
		"text": "fio",
		"completion": {
			"field": "ac",
			"fuzzy": { "edit_distance": 2 }
		}
	}
}'
```

> **尽管拼写错误（`fio`），也可以得到和 ① 一样的结果。**

**④ 定制权重**：

- **默认情况下，词频决定前缀建议器返回文档的权重。可以通过增加 `weight` 字段来改变权重。**

```bash
curl -XPOST 'localhost:9200/authors/1' -d '{
	"name": "Fyodor Dostoevsky",
	"ac": {
		"input": {"fyoder", "dostoevsky"},
		"output": "Fyodor Dostoevsky",
		"payload": {"books": ["123456", "1234567"]},
		"weight":30 
	}
}',
```

> [!warning] 原文笔误标注（本小节共 4 处）
> 1. **`"input": {"fyoder", "dostoevsky"}`** 用的是**花括号而非方括号**，且 `fyoder` 与作者名 `Fyodor` 不一致（应为 `fyodor`）。
> 2. 第二个示例（ID 为 2）的 **`name` 是 `"Joesph Conrad"`**（应为 `Joseph Conrad`），但 `ac` 里填的却是 **Dostoevsky** 的 input/output/payload——**明显复制粘贴错误**。
> 3. URL 写作 **`'localhost: 9200/...'`**，冒号后有空格。
> 4. `curl -XPOST ... -d '{...}',` 末尾**多了逗号**。
> 以上如实标注，不替原文修正。

#### 16.4 预匹配器（Percolator，原 6.4）

> [!abstract] 核心思想：反转搜索逻辑
> **一个预匹配器看上去像 ES 中的一个额外的文档类型，这意味着我们可以存储任何文档，然后像搜索任何索引中的普通类型一样搜索它们。**
> **然后，预匹配器允许我们倒转逻辑：对查询建立索引，然后发送给 ES，看看索引中哪个索引被匹配到。**
> **不再是索引文档并对其执行搜索，而是存储查询并发送文档。作为结果，ES 告诉哪些查询与当前文档匹配。**

**① 建立索引**：

```bash
curl -XPOST 'localhost:9200/notifier' -d '{
	"mappings": {
		"book": {
			"properties": {
				"available": { "type": "boolean" }
			}
		}
	}
}',
```

**② 准备两个查询**：

```json
# query1
{
	"query": {
		"bool": {
			"must":     { "term":  { "title":"cirme" }},
			"should":   { "range": { "year": { "gt": 1900, "lt": 2000 }}},
			"must_not": { "term":  { "otitle": "nothing" }}
		}
	}
}
```

```json
# query2
{
	"query": {
		"filtered": {
			"query":  { "range": { "year": { "lt": 2010 }}},
			"filter": { "term":  { "available": true }}
		}
	}
}
```

**③ 把这两个查询注册到预匹配器中**（**只是注册查询，还没有索引任何文档**）：

```bash
curl -XPUT 'localhost: 9200/notifier/.percolator/1' -d @query1.json
curl -XPUT 'localhost: 9200/notifier/.percolator/old_books' -d @query2.json
```

> **查询的标识符，注册成什么名字完全取决于我们。**

**④ 使用预匹配器**（发送文档，看哪些查询匹配）：

```bash
curl -XGET 'localhost: 9200/notifier/book/_percolator?pretty' -d '{ ... }'
```

```json
"matches":[{
	"_index": 	"notifier",
	"_id": "1"
},{
	"_index": "notifier",
	"_id": "old_books"
}]
```

> **请注意该查询使用的端点：`_precolate`。索引的名字对应到存储查询的索引，类型等于映射中定义的类型。**

> [!warning] 原文笔误标注
> 本节中端点名**反复写作 `_precolate` / `_precolator`**（如 `.precolator`、`_precolate/count`），正确应为 **`percolate` / `.percolator`**（`c` 和 `r` 顺序颠倒）。正文中同时出现 `_percolator`（正确）与 `_precolate`（错误）两种写法，系原文不一致。如实标注。
> 另：`query1` 里 `"title":"cirme"` 是拼写错误（应为 `crime`），但作为**演示拼写错误的示例数据**也可能是故意的；此处标注存疑。

##### 16.4.1 深入（原 6.4.3）

**因为注册在匹配器中的查询也是文档，可以向 ES 发送一个正常查询，来选择在预匹配过程中应该使用存储在 `.percolator` 索引中的哪个查询。**

**① 更新映射，给 `.percolator` 类型加一个字段**：

```bash
curl -XPOST 'localhost:9200/notifier/.precolator/_mapping' -d '{
	".percolator": {
		"properties": {
			"branches": {
				"type": "string",
				"index": "not_analyzed"
			}
		}
	}
}',
```

**② 注册带元数据的查询**：

```bash
curl -XPUT 'localhost: 9200/notifier/.percolator/3' -d '{
	"query": { "term": { "title": "crime" }},
	"branches": ["brA", "brB", "brD"]
}'
```

> **用户对任何标题中含有 `crime` 词条的图书感兴趣，想从三个所列的分馆中下借阅这些图书。`branches` 是未经过分析的字符串字段。**

**③ 在 percolate 请求中带上筛选查询**：

```bash
curl -XGET 'localhost:9200/notifier/book/_precolate?pretty' -d '{
	"doc": {
		"title": 	"Crime and Punishment",
		"otitle": "...",
		...
	},
	"size": 10,
	"query": {
		"term": { "branches": "brB" }
	}
}'
```

```json
"matches":[{ "_index": "notifier", "_id": "3" }]
```

| 要点 | 说明 |
|---|---|
| ① `size` | **`size` 参数限制返回匹配项的数目，因为返回的匹配查询数目可能非常大** |
| ② 其他功能 | **同样在发往预匹配器中不仅可以使用查询，也可以使用其他功能，如 `"aggs"`、`"highlight"`** |
| ③ 只要计数 | **有时并不关心匹配到的查询本身，所需要的只是匹配查询的数量。在这种情况下，发送文档到标准 percolator 端点的效率不高，使用 `_percolate/count`** |

```bash
curl -XGET 'localhost:9200/notifier/book/_precolate/count?pretty' -d '{
	"doc" : {...}
}
```

> [!tip] Percolator 的典型用途
> **保存用户订阅/告警规则，新文档进来时反查"命中了哪些规则"**——这是"搜索的反向索引"。ES 6.x 后 percolator 演变为 **`percolator` 字段类型**（不再是 `.percolator` 特殊索引）。

#### 16.5 文件的处理（原 6.5）

**① 安装插件**：**为了能将文件发送给 ES，让其做内容提取和索引建立，需要一个额外的插件**：

```bash
bin/plugin -install elasticserach/elasticsearch-mapper-attachments/2.0.0.RC1
```

> [!warning] 原文笔误标注与已废弃
> ① 插件名写作 **`elasticserach`**，正确应为 **`elasticsearch`**（`er` 顺序颠倒）。
> ② **mapper-attachments 插件已彻底废弃**。现代方案是 **Ingest Attachment Processor**（`ingest-attachment` 插件），用 ingest pipeline 的 `attachment` processor 做 base64 解码 + Apache Tika 抽取。

**② 准备索引**（`attachment` 类型 + 多字段）：

```json
	"mappings": {
		"file": {
			"properties": {
				"note": {"type": "string", "store": "yes"},
				"book": {
					"type": "attachemnt",
					fields: {
						// 文件内容
						"file": {"store":"yes", "index": "analyzed"},
						// 文件的创建时间
						"date": {"store":"yes"},
						// 作者
						"author":
						// 连接文档的额外关键字
						"keywords":
						// mime类型
						"content_type":
						// 文档的标题
						"title":
					}
				}
			}
		}
	}
```

> **如果存在，`fields` 中的这些字段将从文件中提取。`note` 字段是一个普通的字段。**

> [!warning] 原文笔误标注
> ① **`"attachemnt"`** 应为 **`attachment`**。
> ② `fields` 未加引号（应为 `"fields"`），且 `author`/`keywords`/`content_type`/`title` 四个字段**只有注释没有值**，JSON 不完整。如实标注，不补全。

**③ 索引文件**（`book` 字段用 **Base64** 编码文件内容）：

```json
{
	"book": "UESAFSADGFJKASEAAAA03ASD...",
	"note": "a note"
}
```

- **Linux 上可以用 `base64 -i example.docx -o example.docx.base64` 将文件内容转换为 Base64 编码。**

```bash
curl -XPUT 'localhost: 9200/media/file/1' -d @index.json
```

> **ES 会在后台解码文件，并在索引中创建适当的条目。**

**④ 查询**：

```json
{
	"fields": ["title", "author", "date", "keywords", "content_type", "note"],
	"query": {
		"term": {"book": "example"}
	}
}
```

**⑤ 添加额外的信息（文件名）**：

- **索引文件时，在结果列表中返回文件名是很常见的需求。可在文档中添加一个文件名的字段，但 ES 允许在文件对象中存储这些信息。只需在发送给 ES 的文档中添加 `_name` 字段。**

```json
{
	"book": "UESAFSADGFJKASEAAAA03ASD...",
	"_name": "example.docx"
	"note": "a note"
}
```

> [!note] 注意
> **查询的响应结果列表如果要显示该文件名，因为它作为 `_source` 字段的一部分，所以当使用 `fields` 属性时，就需要将 `_source` 字段加入其中。**

> [!warning] 原文笔误标注
> 上例 `"_name": "example.docx"` 后**缺少逗号**。

> [!question] 第 16 章自测
> 1. 聚合分哪两大类？各举 3 个例子。
> 2. `stats` 与 `extended_stats` 各返回哪些字段？
> 3. `terms` 聚合默认按什么排序？如何改成按 key 排序？`size` 控制什么？
> 4. `range` 聚合加 `keyed: true` 后响应结构发生什么变化？
> 5. `date_range` 的 `from_as_string` / `to_as_string` 怎么来的？`format` 属性起什么作用？
> 6. `pre_zone` 与 `post_zone` 的区别？为什么会影响分桶？
> 7. `global` 聚合与 `filter` 聚合各自的语义？
> 8. 为什么 `shard_size` 要大于 `size`？这反映了 ES 聚合什么特性？
> 9. 三种 suggester 各自用途？`term` suggester 的核心算法是什么？`max_edits` 取值范围？
> 10. `completion` suggester 的 `input` / `output` / `payload` / `weight` 分别做什么？
> 11. Percolator 反转了什么逻辑？典型用途？
> 12. 文件处理为什么必须 Base64？现代替代方案是什么？

### 第 17 章 深入Elasticsearch集群

> [!abstract] 本章主线
> 前 16 章回答「怎么用」，本章回答「怎么让它稳定、跑得快、可复制」。四块内容：**节点发现（zen / 多播 / 单播）→ 主节点选取与**脑裂** → 时光之门（gateway）与恢复控制 → 高吞吐相关的缓存 / 存储 / 缓冲 / translog → 索引模板与动态模板**。
> 本章原文编号即 **7.1 ~ 7.4**，笔记沿用。

> [!tip] 本章定位
> 全是 `elasticsearch.yml` 层面的运维配置。ES 1.x 的这批配置项在 5.x 之后大量改名，7.x 之后部分被彻底移除（尤其是 zen 发现、多播、gateway、translog 阈值），下面每条都给出对照。

#### 17.1 节点发现（原 7.1）

- **启动一个 **Elasticsearch** 节点时，该节点会寻找具有相同集群名字并且可见的主节点**：
  - 找到主节点 → 该节点加入一个已经组成的集群；
  - 没找到 → 该节点成为主节点。
- **形成集群和寻找节点的过程称为发现（discovery）。负责发现的模块有两个主要目的**：
  1. 选出一个主节点；
  2. 发现集群的新节点。

##### 17.1.1 发现类型

1. **默认 ES 使用 zen 发现，它提供多播（multicast）和单播（unicast）发现**。如果网络允许使用多播，则使用多播。
2. **单播更安全**：防止任何节点误加入你的集群。如果要运行多个集群，或者开发人员的计算机和集群在同一个网络中，**使用单播是更好的选择**。
3. **如何判断网络是否支持多播**：在 Linux 中对网络接口（通常是 `eth0`）使用 `ifconfig` 命令，如果支持多播，响应中能看到 `MULTICAST` 属性。

```bash
ifconfig eth0
# 输出中出现 MULTICAST 即表示该接口支持多播
```

> [!warning] 版本对照
> **多播发现在 ES 5.0 之后被移除**（官方认为生产环境不可用）；ES 7.x 起 zen 发现被 **zen2** 取代，配置项改为 `discovery.seed_hosts` + `cluster.initial_master_nodes`，不再有 `discovery.zen.ping.unicast.hosts`。

##### 17.1.2 主节点

**① 主节点的职责**

- 发现的主要目的之一就是选择一个主节点，它将**查看整个集群，检查其他节点，看它们是否有响应**；
- 主节点还**接受加入集群的新节点**。

**② 配置主节点和数据节点**

| 目标 | `elasticsearch.yml` 配置 | 说明 |
| --- | --- | --- |
| 只做数据节点 | `node.master: false`<br>`node.data: true` | 告诉 ES 不希望这些节点成为主节点 |
| 只做主节点 | `node.master: true`<br>`node.data: false` | 通知 ES 不希望这些节点保存数据 |
| 默认 | 两者都参与 | ES 默认允许节点**同时成为主节点和数据节点** |

> [!note] 为什么要拆分
> 特定情况下希望分开：主节点承担集群状态管理（创建索引、分配**分片**、跟踪节点），与数据节点承担的存储 / 查询负载性质完全不同，混合部署时大查询可能拖垮主节点。

**③ 主节点选取的配置 —— 脑裂**

- **场景**：假设有一个包含 10 个节点的集群，出现网络故障，有 3 个节点从集群中断开连接，**但它们仍然能互相看见对方**。
- **后果**：由于 zen 发现机制和节点选取过程，断开的 3 个节点中会选出一个新的主节点，最终出现**两个名字相同的集群，各自都有一个主节点**。这样的情况称为**脑裂（split-brain）**，必须尽可能避免。
- **表现**：脑裂发生时，有两个（或更多）不会互相连接的集群，直到网络（或其他任何）问题得到修复。

$$
\text{discovery.zen.minimum\_master\_nodes} = \left\lfloor \frac{\text{有主节点资格的节点数}}{2} \right\rfloor + 1
$$

- **防止脑裂**：ES 提供 `discovery.zen.minimum_master_nodes` 属性，它定义的是**为了形成一个集群，有主节点资格并互相连接的节点的最小数目**。
- 上例中将其设置为「所有可用节点个数的 50% 加 1」即 **6**，将会只有一个集群 —— 断开的 3 个节点不足 6，无法自行选主。

> [!warning] 原文笔误标注
> ① 原文写作 **`discovery.zen.minium_master_nodes`**，`minium` 为拼写错误，正确是 **`minimum_master_nodes`**。该笔误在 7.1.2 全段反复出现。
> ② 原文表述为「所有可用节点个数加 1 的 50%」，语序有误，含义是 `节点数 / 2 + 1`（即 50% 再加 1）。
> ③ 原文「必须尽可能避。」句末**漏字**，应为「避免」。

> [!warning] 版本对照
> ES 7.0 起 `discovery.zen.minimum_master_nodes` **被移除**，改由 zen2 的投票机制（quorum）自动管理，只需正确设置 `cluster.initial_master_nodes` 与 `discovery.seed_hosts`。

##### 17.1.3 设置集群名称、多播与单播

**① 集群名称**

- 如果不在 `elasticsearch.yml` 中设置 `cluster.name`，ES 将使用默认值 **`elasticsearch`**。建议设置名字；**想在网络中运行多个集群，也必须设置**。

**② 配置多播（zen 发现的默认方法）**

| 属性 | 默认值 | 含义 |
| --- | --- | --- |
| `discovery.zen.ping.multicast.group` | `224.2.4` | 用于多播请求的群组地址 |
| `discovery.zen.ping.multicast.port` | `54328` | 用于多播通信的端口号 |
| `discovery.zen.ping.multicast.ttl` | `3` 秒 | 多播请求的有效时间 |
| `disocvery.zen.ping.multicast.address` | `null` | ES 将绑定到的地址；默认 `null` 表示尝试绑定到操作系统可见的所有网络接口 |
| `discovery.zen.ping.multicast.enable` | — | 设为 `false` 可**禁用多播** |

**③ 配置单播**

- 单播配置时需要**至少指定一个接收单播消息的主机**，在 `elasticsearch.yml` 中添加 `discovery.zen.ping.unicast.hosts` 属性用于指定形成集群的所有机器：

```yaml
discovery.zen.ping.unicast.hosts: 191.168.2.1:9300, 192.168.2.2:9300, 192.168.2.3:9300
```

- **也可以定义 ES 可以使用的端口范围**：

```yaml
discovery.zen.ping.unicast.hosts: 191.168.2.1:[9300-9300], 192.168.2.2:[9300-9399], 192.168.2.3:[9300-9399]
```

- **当 `discovery.zen.ping.multicast.enable` 设置为 `false` 时，单播启动。**

> [!warning] 原文笔误标注
> ① 属性名 **`disocvery.zen.ping.multicast.address`** 拼写错误（`disocvery` → `discovery`）。
> ② 示例中主机 IP 写作 **`191.168.2.1`**，与同行的 `192.168.2.2` / `192.168.2.3` 不一致，疑为 `192.168.2.1` 的笔误；此处按原文保留。

##### 17.1.4 节点的 ping 设置

- **ping 是一个节点发送的信号，用来检测它们是否还在运行以及可以响应。主节点会 ping 集群中的其他节点，其他节点也会 ping 主节点。**

| 属性 | 默认值 | 含义 |
| --- | --- | --- |
| `discovery.zen.fd.ping_interval` | `1s` | 节点互相 ping 的时间间隔 |
| `discovery.zen.fd.ping_timeout` | `30s` | 节点发送 ping 后等待响应的时间，超过此时间则认为对方节点无响应 |
| `discovery.zen.fd.ping_retries` | `3` | 重试次数，超过此次数则认为对方节点已经停止工作 |

> [!warning] 原文笔误标注
> 原文 7.1.4 三个属性的分隔用了**中文全角分号「；」**（`discovery.zen.fd.ping_timeout；该属性为30s`），且 `discovery.zen.fd.ping_interval：该属性默认为1s` 用了全角冒号，应为半角 `:`。

#### 17.2 时光之门与恢复模块（原 7.2）

- **时光之门（gateway）是一个集群数据和元数据的安全避风港**：
  - 每次启动集群时，所有需要的数据都从时光之门读取；
  - 当更改集群时，它也保存到时光之门。

##### 17.2.1 时光之门

- 在 `elasticsearch.yml` 中添加 **`gateway.type`** 属性设置时光之门的类型，并设置为 **`local`**。
- **目前 ES 推荐使用本地时光之门类型 `local`，它是默认值**：
  - 它在**本地文件系统**中存储索引和它们的元数据；
  - 这样的写操作**不是异步的** —— 每当写操作成功，都可以确保数据已经被写入 gateway。

> [!warning] 版本对照
> `gateway.type` 在 ES 1.x 之后被移除，取而代之的是 `gateway.expected_nodes` 一类恢复控制项；现代 ES 依靠 **持久化的集群状态 + **分片** 分配**完成恢复，不再有「时光之门」这一层可配置类型。

##### 17.2.2 恢复控制

- **ES 允许配置何时启动最初的恢复过程。恢复是初始化所有**分片**和副本的过程**：从**事务日志（translog）**中读取所有数据，并应用到分片上。基本上，这是启动 ES 所需的一个过程。

| 属性 | 示例值 | 含义 |
| --- | --- | --- |
| `gateway.expected_nodes` | `10` | 当集群节点的数目等于 10 时，ES 将**立即开始**恢复过程 |
| `gateway.recover_after_nodes` | `8` | 让集群在 **8 个节点**之后就开始恢复 |
| `gateway.recover_after_time` | `10m` | 在 `recover_after_nodes` 指定数目的节点形成集群之后，**需要等待多长时间**再开始恢复 |

```yaml
gateway.expected_nodes: 10
gateway.recover_after_nodes: 8
gateway.recover_after_time: 10m
```

> [!note] 为什么要 `recover_after_time`
> 如果网络很慢，需要让集群节点之间的通信变得稳定时，可能需要这么做 —— **避免刚恢复完又发现新节点加入，导致**分片**被反复重新分配（recovery thrashing）**。

> [!warning] 原文笔误标注
> ① 原文出现 **`Elassticsearch`**（多一个 s）与 **`elacsticsearch.yml`**（字母顺序错乱），应为 `Elasticsearch` / `elasticsearch.yml`。
> ② 原文「基本上，这是启动ES所需的一个过程」一句未加句号。

#### 17.3 为高查询和高索引吞吐量准备Elasticsearch集群（原 7.3）

##### 17.3.1 过滤器缓存

1. **过滤器缓存负责缓存查询中使用的过滤器，如果设置得当，可以提高查询速度。**
2. **包含两种过滤器缓存**：

| 类型 | 特点 | 建议 |
| --- | --- | --- |
| 节点过滤器缓存（**默认**） | 被分配在节点上的**所有索引共享**；可配置成使用特定大小的内存，或分配给 ES 总内存的百分比 | **一般使用节点级别** |
| 索引过滤器缓存 | 基于索引级别 | 很难预测每个索引的最终缓存大小，通常也不知道最终节点上会有多少索引 |

```yaml
indices.cache.filter.size: 20%   # 或绝对值，如 2gb
```

> [!note] 为什么默认选节点级
> 索引级缓存需要你预先估计「这个索引会有多大缓存」，而节点上会跑多少个索引往往事前未知 —— 逐索引预留极易失控。

> [!warning] 版本对照
> ES 2.0 起过滤器缓存改为 **Lucene 的 bitset 缓存（`indices.queries.cache.size`，默认 10% 堆）**，不再有 `indices.cache.filter.size`；5.0 之后过滤器不再走「缓存 + 位图」的老机制，**倒排索引**查询本身已足够快。

##### 17.3.2 字段数据缓存和断路器

**① 字段数据缓存是什么**

- 它是 ES 缓存的一部分，**主要用于当查询对字段执行排序或切面（facet）时**：
  - ES 把用于该字段的数据**加载到内存**，以便基于每个文档快速访问这些值；
  - **构建这些字段数据缓存是昂贵的**，所以最好有足够的内存，以便缓存中的数据一旦加载便停留在缓存中。

**② 大小控制**

- 由 **`indices.fielddata.cache.size`** 控制，可以设置绝对值（`2G`）或百分比（`40%`，即分配给 ES 内存的 40%）。
- 这些值是**节点级别**的，不是索引级别的，建议有足够的内存大小。
- **默认情况下字段数据缓存的大小是无限的**，所以如果不小心，会导致集群内存爆炸。

**③ 过期时间**

- 由 **`indices.fielddata.cache.expire`** 控制，**默认是不过期的**。
- 由于**重建缓存非常昂贵**，一般情况**不建议设置过期时间**。

**④ 断路器（circuit breaker）**

- **字段数据断路器允许估计一个字段加载到缓存所需的内存。利用它，可以通过抛出异常来防止一些字段加载到内存中。**

| 属性 | 默认值 | 含义 |
| --- | --- | --- |
| `indices.fielddata.breaker.limit` | `80%` | 当查询导致加载字段的值所需的内存**超过 ES 进程中可用堆内存的 80%** 时，将**引发一个异常**；可用集群更新设置 API 动态修改 |
| `indices.fielddata.breaker.overhead` | `1.03` | 用来与**原始估计相乘**的一个常量（给估算留出 3% 余量） |

> [!tip] 缓存 + 断路器是一对
> 前者**限制**字段数据缓存的总大小，后者在**单次加载就会过量**时提前抛异常。两者共同确保不会遇到 OOM。
> 当内存不足以处理切面或排序请求时，ES 会从缓存中**移除（evict）**数据 —— 这会影响查询性能，因为加载字段数据信息是低效的。

> [!warning] 原文笔误标注
> 原文把 `fielddata` 一律写作 **`fileddata`**（字母顺序错乱），涉及 4 个属性：`indices.fileddata.cache.size`、`indices.fileddata.cache.expire`、`indices.fileddata.break.limit`、`indices.fileddata.break.overhead`。另外 **`break`** 也应为 **`breaker`**。正确名见上表。
> 另：原文 7.3.2 第 1 点「当查询对字段执行排序或切面时」中的「切面」对应第 16 章已过时的 facets，现代版本应理解为 **聚合** / 排序。

> [!warning] 版本对照
> 现代 ES 默认对所有 `not_analyzed` / `keyword` / 数值字段启用 **doc_values**（列式存储，落盘），排序与**聚合**不再依赖堆内的 fielddata；fielddata 仅对 `text` 字段开启且默认 `fielddata: false`。

##### 17.3.3 存储模块

1. **ES 中的存储模块负责控制如何写入索引数据**：索引可以完全存放在内存或一个持久化硬盘中。**纯内存的索引极快但不稳定，而基于磁盘的索引虽然慢，但可容忍故障。**
2. 利用 **`index.store.type`** 属性指定存储类型：

| 类型 | 介质 | 特点 |
| --- | --- | --- |
| `simplefs` | 磁盘 | 使用**随机文件访问**索引文件；对**并发性能不够好，不建议生产环境使用** |
| `niofs` | 磁盘 | 使用 **Java NIO** 类访问索引文件；**高并发环境下性能非常好**，但**不建议在 Windows 下使用**，因为 Java 的 NIO 在该平台的实现**有 BUG** |
| `mmapfs` | 磁盘 | 在**内存中映射（mmap）索引文件**；**64 位系统下的默认存储**，因为提供操作系统级别的缓存，因此**读操作更快**；需确保有足够数量的虚拟地址空间 |
| `memory` | 内存 | 基于内存的存储，需要有足够的内存 |

> [!warning] 原文笔误标注
> 原文写作 **`nmapfs`**（多一个 n），正确是 **`mmapfs`**（memory-mapped file system）。该错误在 7.3.3 与 7.3.6 第 2 点中重复出现。

> [!warning] 版本对照
> ES 5.x 之后 `index.store.type` 被移除，Linux 64 位下默认即 `mmapfs` 行为，由 Lucene 自行选择；Windows 的 NIO bug 相关建议也随之作废。

##### 17.3.4 索引缓冲和刷新率

**① 索引缓冲**

- ES 允许为索引设置最大内存数。**`indices.memory.index_buffer_size`** 属性可控制一个节点上**所有索引的**分片**共同拥有的最大内存大小**（或最大堆内存的百分比）：

```yaml
indices.memory.index_buffer_size: 20%   # 提供最大堆大小 20% 的内存给索引缓冲
indices.memory.min_shard_index_buffer_size: 4mb   # 默认 4mb，为每个分片设置最小索引缓冲
```

**② 索引刷新率**

- **刷新率指定文档多快可以对搜索操作可见。刷新率越快，查询越慢，索引吞吐率越低。**
- **`index.refresh_interval`** 属性（索引级）**默认为 `1s`**，指定索引搜索器对象刷新的频率，基本上意味着**数据视图刷新的频率**。

| 刷新率 | 文档对搜索可见延迟 | 索引吞吐 | 典型场景 |
| --- | --- | --- | --- |
| 越**低**（间隔越短，如 `1s`） | 越短 | 越**低** | 实时搜索 |
| 越**高**（间隔越长，如 `30s`） | 越长 | 越**高** | 批量导入 |
| `-1` | 完全不自动刷新 | 最高 | **庞大的批量索引 / 重建索引阶段** |

> [!tip] 实操建议
> 对数据**重建索引**时，在索引阶段把 `index.refresh_interval` 设为 **`-1`**，导入完成后再改回；批量场景下一般设为 **`10s` 或 `20s`**，有利于把更多资源用于索引和查询。

##### 17.3.6 通用建议

> [!warning] 原文编号缺失
> 原文从 **7.3.4 直接跳到 7.3.6**，**没有 7.3.5**。笔记按原文保留编号，不自行补写内容。

**① 必须给 ES 足够的内存，而且是物理内存**

- 一般来说，**运行 ES 的 JVM 进程不应该超过可用内存的 50% 或 60%**，以便给 OS 留一些内存（供 page cache 使用）。
- 但这也不一定：假设有一个 **256G 内存**的节点，即使分配多于 60% 的内存给 ES，也会给 OS 留下足够的内存。
- 另外，**把 `Xmx` 和 `Xms` 参数设置为相同**，可以避免 JVM 堆的大小调整（避免运行时扩容/缩容的开销与停顿）。

**② 选择正确的存储**

- 一般来说，**64 位操作系统应选择 `mmapfs`**；
- 如果没有 64 位操作系统，**为 UNIX 选择 `niofs`，为 Windows 选择 `simplefs`**；
- 如果**可以容忍一个易失的存储，但希望它非常快，可以使用 `memory`**。

**③ 索引刷新率**：一般设置为 **`10s` 或 `20s`**，有利于把更多资源用于索引和查询。

**④ 优化线程池**：**使用默认线程池**（不要自行调）。

**⑤ 优化合并过程（**段合并**）**

- 通常，**如果想查询更快，应该以索引中更少的段为目标；如果想索引更快，应该有更多的段**。
- 需要找到平衡点：**让合并不会太频繁，但不会导致大量的段**。

**⑥ 字段数据缓存和断路器**

- 默认 ES 的字段数据缓存是**无限的**，这很危险。
- 通过**字段数据缓存**（限制大小）和**断路器**（加载过多数据时抛异常）来确保不会遇到内存不足错误。
- 当内存不足以处理切面或排序请求时，ES 将从缓存中移除数据 —— **这会影响查询性能**，因为加载字段数据信息是低效的。

**⑦ 索引的内存缓冲区**：默认该属性为 **`10%`**，**可提高到 `30%`**。

**⑧ 优化事务日志（translog）**

- ES 有模块 **translog**，它是**分片上的结构，为预写日志（write-ahead log）服务**。它允许 ES：
  1. 为 `get` 操作**公开最新的更新**；
  2. **确保数据持久性**；
  3. **优化对 [[Lucene]] 索引的写入**。
- **默认情况下，ES 在事务日志中保存最多 5000 次操作，同时最大不超过 200mb。**
- 如果想要**更高的索引吞吐量**，又可以承担「数据对搜索操作不可见的时间更长」，就可以**提高这两个默认值**：

| 属性 | 默认值 | 含义 |
| --- | --- | --- |
| `index.translog.flush_threshold_ops` | `5000` | 保存在事务日志中的**最大操作数** |
| `index.translog.flush_threshold_size` | `200mb` | 事务日志的**最大大小** |

- **可以实时更新**（通过索引设置 API 动态修改）。
- **代价**：如果发生故障，**对于更大事务日志的**分片**，其初始化也更慢**，因为 ES 需要在分片可用之前**处理事务日志中的所有信息**。

> [!warning] 原文笔误标注
> 原文写作「ES有模块 **`tranlog`**」（少了 s），正确是 **`translog`**。

> [!warning] 版本对照
> ES 2.x 起 translog 默认改为**每次请求后 fsync**（`index.translog.durability: request`），`flush_threshold_ops` 在 8.x 被移除，只保留 `index.translog.flush_threshold_size`（默认 512mb）与 `sync_interval`（默认 5s）。

#### 17.4 模板和动态模板（原 7.4）

##### 17.4.1 模板（索引模板）

**① 为什么需要模板**

- **由于**映射**定义很复杂**，为了不需要每次创建新的索引时都创建并发送映射，可以使用**索引模板**。
- 每个模板定义一个**模式（pattern）**，用来比较新创建索引的名称。**当两者匹配，在模板中定义的值复制到索引的结构定义中。**
- **当多个模板都匹配新创建索引的名称时，所有模板都会被应用，后应用的模板的值覆盖之前的。** 这非常方便：可以在通用模板中定义一些新的值，然后在专有模板中动态修改它们。
- 还可以使用 **`order` 参数，强制所需模板的顺序**。
- **可以把模板想象成一个动态**映射**，但它不是应用到文档中的类型，而是应用到索引。**

**② 示例**

- 假设要创建许多索引，并且**不希望在索引中存储源文档**（让索引更小），而且**也不需要任何副本**。可以创建一个模板满足该要求：

```bash
curl -XPUT http://localhost:9200/_template/main_template?pretty -d '{
	"template": "*",
	"order": 1,
	"settings": {
		"index.number_of_replicas": 0
	},
	"mappings": {
		"_default_": {
			"_source": {
				"enabled": false
			}
		}
	}
}'
```

| 键 | 作用 |
| --- | --- |
| `"template": "*"` | **匹配所有索引名字**，所以从现在开始所有创建的索引都会套用 |
| `"order": 1` | 排序值，**可以被大于 1 的模板覆盖** |
| `settings.index.number_of_replicas: 0` | 创建的索引**没有副本** |
| `mappings._default_._source.enabled: false` | **不存储源文档** |
| `_default_` | **特殊的类型名字**，表明当前规则适用于**所有的文档类型** |

**③ 在文件中存储模板**

- 模板也可以存储在文件中。默认文件放在 **`config/templates`** 目录中，例如 `ha_template` 模板应该放在 `config/templates/ha_template.json` 文件中，内容如下：

```json
{
	"ha_template": {
		"template": "ha_*",
		"order": 10,
		"settings": {
			"index.number_of_replicas": 5
		}
	}
}
```

> [!note] 文件模板与 REST 模板的 JSON 结构不同
> 文件模板**使用模板名字作为主对象的键**（外层多包了一层 `"ha_template"`），与 REST API 直接 `PUT _template/main_template` 的结构不一致。
> 另外两个限制：**模板必须放在 ES 的每个实例中**；**文件中定义的模板不可用于 REST API 调用**（不能被 `GET _template` 列出、也不能被删除）。

> [!warning] 原文笔误标注
> 原文写作 **`Elasticserach`**（`search` 字母顺序错乱），应为 **`Elasticsearch`**。

> [!warning] 版本对照
> ES 6.x 起 `_default_` 映射类型被弃用、7.x 彻底移除（mapping types 取消），索引模板中不再有 `_default_`，直接在 `"mappings"` 下写 `properties`；ES 7.8 起引入 **composable index templates**（`PUT _index_template`，用 `index_patterns` 数组 + `composed_of` 组件模板），8.x 推荐新写法。

##### 17.4.2 动态模板

**① 定义**

- 想**依赖一个字段名称和类型来定义一个类型**，这是动态模板（dynamic template）发挥作用的地方。
- 它和普通模板类似，但**每个模板都定义了它的模式，并将其应用于文档的字段名称**。如果**一个字段名称与模式匹配，则使用该模板**。

```json
{
	"mappings": {
		"article": {
			"dynamic_templates":[
				{
					"template_test": {
						"match": "*",
						"mapping": {
							"index": "analyzed",
							"fields": {
								"str":{"type": "{dynamic_type}",  "index": "not_analyzed"}
							}
						}
					}
				}
			]
		}
	}
}
```

| 元素 | 含义 |
| --- | --- |
| `dynamic_templates` | 数组，可定义**多个**动态模板 |
| `template_test` | **动态模板的名字**（自定义，仅用于识别） |
| `"match": "*"` | 匹配模式；由于设为 `*`，**该模板将应用到输入文档的每个字段** |
| `"index": "analyzed"` | 主字段走**分析器**（全文检索可用） |
| `fields.str` | **多字段（multi-field）**子字段 |
| `"type": "{dynamic_type}"` | **占位符**：由 ES 根据字段的实际 JSON 类型推断（string / long / date …） |
| `"index": "not_analyzed"` | 子字段不分析（可精确匹配、可**聚合**、可排序） |

> [!tip] 这个模板实际做了什么
> 让 `article` 类型下的**每个字段都自动多出一个 `xxx.str` 的未分析子字段**，于是一个字段同时具备「全文检索」和「精确值/聚合」两种能力 —— 这正是第 6 章 multi-field 的自动化版本。

**② `match` 与 `unmatch`**

- **`match` 可以换成 `unmatch`，表示「不匹配则应用模板」**（即反向匹配）。

> [!warning] 版本对照
> `analyzed` / `not_analyzed` 是 ES 2.x 的写法，5.x 起改为 `text` / `keyword`；`{dynamic_type}` 占位符在 7.x 之后仍可用，但 `match` 之外还增加了 `match_mapping_type`、`path_match`、`path_unmatch` 等条件。

> [!question] 第 17 章自测
> 1. 节点发现模块的两大职责是什么？节点启动时找不到主节点会怎样？
> 2. zen 发现提供哪两种方式？生产环境为什么推荐单播？怎么判断网卡是否支持多播？
> 3. 只做数据节点 / 只做主节点分别怎么配置？
> 4. 什么叫**脑裂**？10 节点集群中 `minimum_master_nodes` 应该设成多少？为什么？
> 5. 多播的 4 个可配属性与单播的 `unicast.hosts` 怎么写（含端口范围）？
> 6. ping 的三个参数（`ping_interval` / `ping_timeout` / `ping_retries`）默认值各是多少？
> 7. 时光之门（gateway）是什么？`gateway.type: local` 的写入是异步的吗？
> 8. `gateway.expected_nodes` / `recover_after_nodes` / `recover_after_time` 三者如何配合？为什么要等一段时间？
> 9. 两种过滤器缓存的区别？为什么推荐节点级？
> 10. fielddata 缓存的两个属性 + 断路器的两个属性分别是什么？默认值？
> 11. 四种存储类型各自适用场景？64 位系统默认用哪个？
> 12. `index.refresh_interval` 默认多少？批量重建索引时应该设成什么？为什么？
> 13. `index_buffer_size` 与 `min_shard_index_buffer_size` 分别控制什么？默认值/建议值？
> 14. translog 的三大作用？`flush_threshold_ops` / `flush_threshold_size` 默认值？调大的代价是什么？
> 15. 索引模板的 `template` / `order` / `_default_` 各是什么含义？多模板匹配时如何覆盖？
> 16. 文件模板与 REST 模板的 JSON 结构差异？文件模板有哪两个限制？
> 17. 动态模板中的 `{dynamic_type}` 是什么？示例模板为每个字段做了什么？`unmatch` 与 `match` 的区别？

## 复习检查清单

> [!question] 全书自测（合上书能答出来才算过关）
> **第 1 章 入门**
> 1. ES 面向文档的含义？索引 / 类型 / 文档 / 字段四层关系？与关系型数据库的类比？
> 2. `_index` / `_type` / `_id` / `_version` / `_source` / `_all` 各自是什么？
> 3. 增（PUT/POST）、查（GET）、改、删、`_search`、`_count`、`_mget`、`_bulk` 的请求怎么写？`bulk` 为什么必须用 `--data-binary`？
>
> **第 2 章 分布式集群**
> 4. 空集群、单节点集群、有副本集群各自的健康状态 `green`/`yellow`/`red` 怎么判定？
> 5. **分片**分主副的意义？主分片数能否修改？水平扩容的上限由谁决定？
> 6. 节点宕机后副本如何提升为主分片？
>
> **第 3 章 数据**
> 7. 什么是文档元数据？`_source` 与 `fields`/`_all` 的取舍？
> 8. **乐观并发控制**怎么用 `_version`？`version_type=external` 的语义？
> 9. 部分更新（partial update）的内部步骤？`mget` 与 `bulk` 的格式与体积建议（5–15MB、100MB 上限）？
>
> **第 4 章 分布式文档存储**
> 10. 路由公式 `shard = hash(routing) % number_of_primary_shards` 的每一项？为什么要带自定义 routing？
> 11. 新建/索引、局部更新、取回、删除一个文档在主副分片间分别经历哪些步骤？`consistency` / `timeout` 参数？
>
> **第 5–6 章 搜索工具与映射分析**
> 12. 空搜索、`_all`、`multi` 索引搜索、`size`/`from`、URL 搜索与请求体搜索的区别？
> 13. `exact value` vs `full text` 的区别？**倒排索引**如何构建？
> 14. **分析器**三件套（character filter → tokenizer → token filter）各自作用？`ik`、`standard`、`simple`、`whitespace`、`english` 差异？
> 15. 映射中 `type` / `index` / `analyzer` 各控制什么？动态映射与 `_default_`？
>
> **第 7 章 结构化查询**
> 16. `query` 与 `filter` 的本质区别（评分 vs 二值、是否缓存）？
> 17. `match` / `multi_match` / `range` / `term` / `terms` / `bool`(`must` `must_not` `should`) / `dis_max` / `constant_score` 各自语义与 JSON 写法？
> 18. `match` 与 `term` 的区别？`term` 查 analyzed 字段为什么常常查不到？
> 19. `validate` API、`explain`、字段数据（fielddata）何时用到？
>
> **第 8–9 章 排序与分布式搜索**
> 20. 默认按 `_score` 降序；字段排序的 `missing` / `mode`（min/max/avg/sum）？多级排序？
> 21. **相关性评分**的 TF/IDF 与 fieldNorm 三要素？`explain` 怎么看？
> 22. query-then-fetch 两阶段分别做什么？`preference`、`search_type`（`query_then_fetch`/`dfs_*`/`count`/`scan`）、scroll、深度分页问题？
>
> **第 10–11 章 索引管理与结构化搜索**
> 23. 创建索引时 `number_of_shards` / `number_of_replicas` 怎么定？`_settings`、`_mapping`、`_alias`、`_open`/`_close`、模板？
> 24. `exists` / `missing` / `prefix` / `wildcard` / `regexp` / `ids` 各自的代价与适用场景？
> 25. 过滤器缓存与 bitset 缓存的顺序对性能的影响？
>
> **第 12–15 章 全文搜索 / 多域 / 临近 / 部分匹配**
> 26. `match` 的 operator / minimum_should_match？`match_phrase` 的 `slop`？`match_phrase_prefix` 的 `max_expansions`？
> 27. `best_fields` / `most_fields` / `cross_fields` 三种 `multi_match` 类型的差异？`tie_breaker`？
> 28. 位置信息（positions）与 `position_offset_gap` 的作用？
> 29. `prefix` / `wildcard` / `regexp` 与 `edge_ngram` / `ngram` 的取舍（索引期 vs 查询期）？
> 30. `index_analyzer` 与 `search_analyzer` 为什么要不对称？
>
> **第 16 章 超越全文检索**
> 31. **聚合**的度量 / 桶两大类？`stats` 与 `extended_stats` 字段？`terms` 的 `size`/`shard_size` 陷阱？
> 32. 三种 suggester 的用途与核心参数？Percolator 反转了什么逻辑？
>
> **第 17 章 集群运维**
> 33. zen 发现的多播 / 单播？**脑裂**如何避免（`minimum_master_nodes` = 半数 + 1）？
> 34. gateway 与 `expected_nodes` / `recover_after_*`？
> 35. fielddata 缓存 + 断路器、存储模块、索引缓冲、`refresh_interval`、translog 两组阈值？
> 36. 索引模板（`order`、`_default_`、文件模板）与动态模板（`match` / `unmatch` / `{dynamic_type}`）？

> [!tip] 复述优先级
> 先保证 **路由公式、query vs filter、query-then-fetch、分析器三段式、multi_match 三种类型、聚合两大类、`minimum_master_nodes`** 这 7 组能脱口而出，再回头补 DSL 细节。

## 相关笔记

- **Elasticsearch** —— 分布式搜索与分析引擎本体，本笔记的主线对象
- [[Lucene]] —— 单机检索库，**倒排索引**、**段合并**、translog 的底层实现者
- **倒排索引** —— 全文检索的基础结构，与 `analysis` / `term` 查询直接相关
- **分片** —— 主分片 / 副本分片、路由公式、扩容上限
- **映射** —— 字段类型、`index` / `analyzer`、动态映射与模板
- **分析器** —— character filter → tokenizer → token filter，索引期与查询期的不对称
- **聚合** —— 度量聚合与桶聚合，facets 的继任者
- **相关性评分** —— TF/IDF、fieldNorm、`explain`、rescore
- **分布式搜索** —— query-then-fetch、协调节点、`preference`、`search_type`
- **乐观并发控制** —— `_version` 与 `version_type=external`
- **TF-IDF** —— 词频 / 逆文档频率，评分公式的核心
- **n-gram** —— edge_ngram 与 ngram，部分匹配的索引期方案
- **段合并** —— 索引吞吐与查询速度的平衡点
- **脑裂** —— `minimum_master_nodes` 与集群选主安全
- **扁平化** —— 对象数组与 nested / parent-child 建模的取舍
- **Logstash** —— ELK 中的数据采集与清洗环节
- **Kibana** —— ELK 中的可视化与 Dev Tools 控制台
- [[ELK]] —— Elasticsearch + Logstash + Kibana 技术栈总览
