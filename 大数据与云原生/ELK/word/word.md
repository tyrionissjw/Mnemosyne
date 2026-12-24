---
title: "Elasticsearch 权威指南：核心章节精读"
source: "52c4fcc750d2de85.txt; 7ac7703937d4db4a.txt; 8d1583340e807527.txt; 3f897f8e9c7b16cd.txt; 3e20247a4b216aeb.txt; df7f395b41093b87.txt; c3301f2fd4e9a7c0.txt; 2cdb41cf33b6d171.txt; 5926cb75a97912ef.txt"
author: ""
tags:
  - 大数据与云原生
  - ELK
  - Elasticsearch
  - 搜索引擎
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 100378
---

# Elasticsearch 权威指南：核心章节精读

> [!abstract] 全文主线
> 从单节点文档 API 入门，逐步建立 **Elasticsearch** 的集群、**分片**、文档存储、**倒排索引**、**映射**、分析器、Query DSL、分布式检索与结构化搜索知识链；重点掌握请求如何路由、文本如何变成词项、相关性如何计算，以及过滤与全文查询如何组合。

## 目录概览

1. 第 1 章 入门
2. 第 2 章 集群内的原理
3. 第 3 章 数据输入和输出
4. 第 4 章 分布式文档存储
5. 第 5 章 搜索——最基本的工具
6. 第 6 章 映射和分析
7. 第 7 章 请求体查询
8. 第 9 章 执行分布式检索
9. 第 11 章 结构化搜索

> [!warning] 未纳入源文件
> 原目录未提供**第 8 章**与**第 10 章**语料，因此本笔记不补造其内容；章节号按原书保留，直接从第 7 章续到第 9 章，再到第 11 章。

## 正文

### 第 1 章 入门

> [!abstract] 本章主线
> Elasticsearch 以 [[Lucene]] 为搜索核心，用 HTTP/JSON REST API 屏蔽底层复杂性，并把文档存储、全文检索与**聚合**分析统一为一个分布式服务。本章语料使用 Elasticsearch 1.7.2，`type`、`filtered` 查询和节点关闭接口均应按历史语义复习。

#### 1.1 Elasticsearch 是什么

- Java 开发，Lucene 提供索引与搜索核心。
- 分布式、近实时的文档存储；默认每个字段可建立索引并被搜索。
- 同时支持结构化数据与非结构化文本，可横向扩展到上百台服务器和 PB 级数据。
- 应用可用 REST API、语言客户端或命令行访问。

#### 1.2 与 Elasticsearch 交互

语料中的 Java 客户端有两类：

| 客户端 | 是否加入集群 | 是否存数据 | 路由特点 |
|---|---|---|---|
| node client | 以 non-data node 加入 | 否 | 掌握集群拓扑，直接把请求转给目标节点 |
| Transport client | 否 | 否 | 轻量地把请求转发给远程节点 |

两者及节点间通信使用 9300 端口与 Elasticsearch Transport Protocol；端口不可达会阻止节点组成集群，客户端与节点版本不一致也可能无法互认。

> [!warning] 版本边界
> 本章内容来自 1.7.2 时代。这里的 Java 客户端、类型化 URL 与部分管理 API 是历史接口，不能不经核对直接复制到其他版本。

#### 1.3 基于 HTTP/JSON 的 RESTful API

HTTP API 默认使用 9200 端口。请求由方法、路径、查询参数和可选 JSON body 组成：

```bash
curl -XGET 'http://localhost:9200/_count?pretty' -d '
{
  "query": {
    "match_all": {}
  }
}'
```

典型响应：

```json
{
  "count": 0,
  "_shards": {
    "total": 5,
    "successful": 5,
    "failed": 0
  }
}
```

除 `HEAD` 外，响应通常包含 HTTP 状态码和 JSON 主体；`_shards` 可直接判断参与分片总数、成功数和失败数。

#### 1.4 索引员工文档

语料中的历史类比：

| 关系数据库 | Elasticsearch 1.x 语义 |
|---|---|
| Database | Index |
| Table | Type |
| Row | Document |
| Column | Field |

写入员工 1：

```bash
curl -XPUT 'localhost:9200/megacorp/employee/1' -d '
{
  "first_name": "John",
  "last_name": "Smith",
  "age": 25,
  "about": "I love to go rock climbing",
  "interests": ["sports", "music"]
}'
```

路径 `/megacorp/employee/1` 依次表示 index=`megacorp`、type=`employee`、ID=`1`。索引文档既是“把 JSON 保存进索引”，也是让字段进入用于检索的**倒排索引**；同 ID 再次 `PUT` 会覆盖旧文档并推进版本。

#### 1.5 检索文档

##### 1.5.1 按地址获取文档（原 6.1）

```bash
curl -XGET 'localhost:9200/megacorp/employee/1'
curl -I -XHEAD 'localhost:9200/megacorp/employee/1'
curl -XDELETE 'localhost:9200/megacorp/employee/1'
```

响应元数据包括 `_index`、`_type`、`_id`、`_version`、`found`；业务 JSON 位于 `_source`。

##### 1.5.2 简单搜索（原 6.2）

```bash
curl -XGET 'localhost:9200/megacorp/employee/_search'
```

结果在 `hits.hits` 数组中；语料版本默认返回前 10 条。`took` 是服务端耗时，`timed_out` 表示是否超时，`_score` 表示相关性。

##### 1.5.3 查询字符串搜索（原 6.3）

```bash
curl -XGET 'localhost:9200/megacorp/employee/_search?q=last_name:Smith'
```

Query String 简短但需要 URL 转义，复杂逻辑更适合请求体 DSL。

##### 1.5.4 使用 DSL 语句查询（原 6.4）

```bash
curl -XGET 'localhost:9200/megacorp/employee/_search' -d '
{
  "query": {
    "match": {
      "last_name": "Smith"
    }
  }
}'
```

**Query DSL** 用结构化 JSON 表达查询，便于嵌套、组合和程序生成。

##### 1.5.5 更复杂的搜索（原 6.5）

历史 `filtered` 查询把“姓氏匹配”与“年龄大于 30”组合：

```json
{
  "query": {
    "filtered": {
      "filter": {
        "range": {
          "age": { "gt": 30 }
        }
      },
      "query": {
        "match": {
          "last_name": "smith"
        }
      }
    }
  }
}
```

> [!note] 查询与过滤
> `match` 参与相关性评分；`range` 只判断 `age > 30` 是否满足。结构化条件不需要评分时应使用 filter 语义。

##### 1.5.6 全文搜索（原 6.6）

```json
{
  "query": {
    "match": {
      "about": "rock climbing"
    }
  }
}
```

`match` 会分析输入。John 同时含 `rock`、`climbing`，`_score=0.16273327`；Jane 只含 `rock`，`_score=0.016878016`，因此仍命中但排序更后。

##### 1.5.7 短语搜索（原 6.7）

```json
{
  "query": {
    "match_phrase": {
      "about": "rock climbing"
    }
  }
}
```

`match_phrase` 要求分析后的词项按位置相邻，区别于普通 `match` 的“命中部分词项也可返回”。

##### 1.5.8 高亮搜索（原 6.8）

```json
{
  "query": {
    "match_phrase": {
      "about": "rock climbing"
    }
  },
  "highlight": {
    "fields": {
      "about": {}
    }
  }
}
```

响应增加 `highlight.about`，匹配片段默认用 `<em>...</em>` 包裹，例如 `I love to go <em>rock</em> <em>climbing</em>`。

#### 1.6 分析：聚合共同兴趣（原 7）

**聚合**类似 SQL `GROUP BY`，但可与查询、嵌套桶和指标结合。本例先筛姓 Smith，再按兴趣分桶：

```json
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

响应 `aggregations.all_interests.buckets` 中，`music` 的 `doc_count=2`，`forestry=1`，`sports=1`。

#### 1.7 部署与目录布局

| 目录 | 用途 |
|---|---|
| `bin` | 启动实例与管理插件的脚本 |
| `config` | 配置文件 |
| `lib` | Elasticsearch 依赖库 |
| `data` | 启动后创建，保存索引数据 |
| `logs` | 事件与错误日志 |
| `plugins` | 已安装插件 |
| `work` | 临时文件 |

#### 1.8 配置 Elasticsearch

- `config/elasticsearch.yml`：服务器配置；语料强调 `cluster.name` 与 `node.name` 不能运行时修改。
- `cluster.name` 相同的节点尝试组成同一集群；`node.name` 未设置时自动选择名称，重启可能变化。
- `logging.yml`：控制日志输出。
- 多分片、多副本会打开大量文件；原文要求 Linux 文件描述符上限不少于 32000，可用 `ulimit` 检查并在 `/etc/security/limits.conf` 调整。
- 语料称小型部署 1024MB JVM 堆可用，大型项目通过 `ES_HEAP_SIZE` 设置；该值仅代表原文版本经验。

#### 1.9 运行 Elasticsearch

```bash
# Linux
./elasticsearch

# Windows
elasticsearch.bat

curl -XGET 'http://127.0.0.1:9200/'
```

HTTP REST 默认 9200，Transport 默认 9300；默认端口占用时，语料版本会尝试下一可用端口，应以启动日志中的 `bound_address` 与 `publish_address` 为准。把安装包解压到另一目录并启动可构造第二节点，但两个节点能否自动发现取决于版本和配置。

#### 1.10 关闭 Elasticsearch

```bash
# 前台进程
Ctrl+C

# 语料版本关闭整个集群
curl -XPOST 'http://localhost:9200/_cluster/nodes/_shutdown'

# 关闭指定节点
curl -XPOST 'http://localhost:9200/_cluster/nodes/<node-id>/_shutdown'
```

> [!warning] 历史管理接口
> `_shutdown` 是语料版本接口；在其他版本执行运维操作前必须核对官方文档，不能把历史命令直接用于生产。

> [!question] 本章自测
> `match`、`match_phrase` 与 `range filter` 分别解决“相关词项”“相邻短语”和“结构化边界”中的哪一类问题？

### 第 2 章 集群内的原理

> [!abstract] 本章主线
> Index 是逻辑命名空间，真正存储与检索的是 **分片**。主分片决定数据分布基数，副本分片提供容错与读吞吐；集群通过分片迁移和副本提升完成扩缩容与故障恢复。

#### 2.1 空集群

- node 是一个 Elasticsearch 实例；cluster 由具有相同 `cluster.name` 的一个或多个节点组成。
- 节点加入或离开时，集群重新平衡分片。
- 被选举出的 master node 管理索引创建/删除、节点加入/移除等集群元数据变更，不承担每个文档请求的集中处理。
- 客户端可连接任意节点；该协调节点定位目标分片、转发请求、汇总结果并响应。

> [!warning] master 与 primary shard 不是同一概念
> master 是集群管理角色；primary shard 是某份索引数据的主副本。一个数据节点可以同时持有多个主/副本分片。

#### 2.2 集群健康

```bash
curl -XGET 'localhost:9200/_cluster/health?pretty'
```

| 状态 | 含义 | 可用性判断 |
|---|---|---|
| `green` | 所有主分片与副本分片可用 | 数据与冗余均完整 |
| `yellow` | 所有主分片可用，部分副本不可用 | 可读写，但容错能力下降 |
| `red` | 至少一个主分片不可用 | 部分数据不可访问 |

空集群示例：1 个节点、0 个主分片、0 个未分配分片，因此状态为 `green`。关键字段还有 `active_shards`、`relocating_shards`、`initializing_shards`、`unassigned_shards`。

#### 2.3 添加索引

Index 只是指向一个或多个 shard 的逻辑空间；每个 shard 是一个完整 Lucene 实例，也是最小工作单元。文档只属于一个主分片，副本是主分片的拷贝。

```bash
curl -XPUT 'localhost:9200/blogs' -d '
{
  "settings": {
    "number_of_shards": 3,
    "number_of_replicas": 1
  }
}'
```

- 语料版本默认每索引 5 个主分片，示例显式设为 3。
- 主分片数在索引创建后固定；副本数可动态修改。
- 单节点上 3 个主分片可分配，但 3 个副本不能与对应主分片同节点，因此为 `unassigned`，集群是 `yellow`。

> [!note] 容量没有脱离场景的固定答案
> 单分片理论容量不是选型依据；实际由磁盘、文档大小与复杂度、索引/查询方式和目标响应时间共同约束。

#### 2.4 增加故障转移

第二节点以相同 `cluster.name` 加入后，3 个副本可分配到与对应主分片不同的节点；此时 3 primary + 3 replica 共 6 个 active shards，状态回到 `green`。

文档先写主分片，再复制到副本；主副本都能参与搜索和文档读取。语料称节点可自动发现，但若失败应检查发现机制、9300 网络与防火墙。

> [!warning] 同机多实例不等于硬件容灾
> 同一物理机启动多个节点只能用于学习或特殊资源隔离；机器故障会同时带走这些实例。

#### 2.5 横向扩展

加入第三节点后，集群可重新平衡 6 个分片，使每节点约 2 个。分片是完整搜索引擎，可使用所在节点资源；拥有 6 份可服务读取的 shard copy 时，理论上可扩到 6 个节点各放 1 份，但真实吞吐还受查询、磁盘和协调开销影响。

#### 2.6 继续扩展

副本数可在线从 1 调到 2：

```bash
curl -XPUT 'localhost:9200/blogs/_settings' -d '
{
  "number_of_replicas": 2
}'
```

此时 3 个主分片 + 6 个副本 = 9 个分片副本。增加节点后，更多副本可并行承担搜索；只在相同硬件节点数上增加副本，会让每个 shard copy 分到更少资源，不会凭空提高性能。

#### 2.7 应对故障

Node 1（原 master）宕机后的恢复顺序：

1. 其余节点选出新 master，例如 Node 2。
2. 丢失主分片导致状态短暂 `red`。
3. 新 master 把其他节点上的完整副本提升为主分片，状态回到 `yellow`。
4. 因配置要求每主分片 2 个副本而当前只剩 1 个，所以尚不能 `green`。
5. Node 1 重启后优先复用本地旧 shard，仅同步故障期间发生变化的部分，再恢复冗余。

> [!question] 本章自测
> 为什么增加副本能提高搜索吞吐，却不能提高单个索引的主分片写入基数？因为写入必须先落到唯一主分片，而搜索可由主分片或任一副本共同分担。

### 第 3 章 数据输入和输出

> [!abstract] 本章主线
> 文档 API 的核心是 `_index + _type + _id` 定位、`_source` 保存原始 JSON、`_version` 排序并发修改；吞吐优化依靠 `mget` 与 `bulk` 合并网络往返，但批量请求仍是逐项独立成功或失败。

#### 3.1 数据吞吐

面向对象程序可把复杂实体序列化为 JSON 文档，而无需压成固定行列。Elasticsearch 是分布式文档存储引擎，能近实时保存、检索嵌套 JSON；语料版本默认索引每个字段，为快速检索建立倒排结构。

#### 3.2 文档

> [!note] 两层含义
> 普通 JSON object 可嵌套在任何位置；Elasticsearch document 特指带唯一 ID、可独立索引与检索的最顶层 root object。

#### 3.3 什么是文档？

```json
{
  "name": "John Smith",
  "age": 42,
  "confirmed": true,
  "join_date": "2014-06-01",
  "home": { "lat": 51.5, "lon": 0.1 },
  "accounts": [
    { "type": "facebook", "id": "johnsmith" },
    { "type": "twitter", "id": "johnsmith" }
  ]
}
```

value 可为字符串、数字、布尔值、对象、数组或日期/地理位置等特殊语义。动态字段带来灵活性，但同一字段的最终类型仍受 mapping 约束。

#### 3.4 文档元数据

| 元数据 | 语料版本含义 | 约束 |
|---|---|---|
| `_index` | 逻辑索引名，底层聚合多个 shard | 全小写；不能以下划线开头或含逗号 |
| `_type` | 索引内对象类别及 mapping | 可区分文档类别；同索引同名字段类型必须兼容 |
| `_id` | 文档标识 | 与 index、type 组合后唯一；可指定或自动生成 |

> [!warning] Index 不是数据文件
> 文档实际存储并索引在 shard；index 是把多个 shard 组织起来并暴露给应用的逻辑名称。

#### 3.5 索引一个文档

##### 3.5.1 使用自己的 ID

```bash
curl -XPUT 'localhost:9200/website/blog/123' -d '
{
  "title": "My first blog entry",
  "text": "Just trying this out...",
  "date": "2014/01/01"
}'
```

首次写入响应 `_version: 1`、`created: true`；每次更新甚至删除都会推进版本号。

##### 3.5.2 自增 ID

不指定 ID 时改用 `POST`：

```bash
curl -XPOST 'localhost:9200/website/blog/' -d '
{
  "title": "My second blog entry",
  "text": "Still trying this out...",
  "date": "2014/01/01"
}'
```

语料中的自动 ID 为 22 个字符，例如 `wM0OSFhDQXGZAWDf0-drSA`。只有 Elasticsearch 是该记录 ID 的唯一生成源时，才适合让它自动生成；外部主库需要稳定对齐时应沿用外部 ID。

#### 3.6 检索文档

```bash
curl -XGET 'localhost:9200/website/blog/123?pretty'
```

存在时返回 200、`found:true` 和 `_source`；不存在时返回 404、`found:false`。`pretty` 只美化响应结构，不改变 `_source` 中原始内容。

##### 3.6.1 检索文档的一部分

```bash
curl -XGET 'localhost:9200/website/blog/123?_source=title,text'
curl -XGET 'localhost:9200/website/blog/123/_source'
```

第一种仍返回元数据，但只投影 `_source` 的指定字段；第二种只返回原始 `_source`。

#### 3.7 检查文档是否存在

```bash
curl -I -XHEAD 'localhost:9200/website/blog/123'
```

`HEAD` 无响应体；文档存在返回 200，不存在返回 404。

#### 3.8 更新整个文档

```bash
curl -XPUT 'localhost:9200/website/blog/123' -d '
{
  "title": "My first blog entry",
  "text": "I am starting to get the hang of this...",
  "date": "2014/01/02"
}'
```

Lucene 文档不可原地修改。Elasticsearch 内部把旧文档标记删除，再索引完整新文档；旧版本暂时留在磁盘，后续由后台清理。示例响应 `_version` 从 1 增到 2，`created:false`。

#### 3.9 创建一个新文档

保证“不存在才创建”的两种历史写法：

```bash
curl -XPUT 'localhost:9200/website/blog/123?op_type=create' -d '{...}'
curl -XPUT 'localhost:9200/website/blog/123/_create' -d '{...}'
```

创建成功返回 201；同 `_index/_type/_id` 已存在则返回 409 Conflict。自动 ID 的 `POST /website/blog/` 天然创建新文档。

#### 3.10 删除文档

```bash
curl -XDELETE 'localhost:9200/website/blog/123'
```

找到时返回 200、`found:true`；未找到时返回 404、`found:false`，但语料示例中 `_version` 仍从 3 墠到 4，用于多节点间排序操作。删除也是先标记，磁盘空间后续清理。

#### 3.11 处理冲突

完整覆盖遵循 last-write-wins，会让并发读—改—写产生丢失更新。

| 控制方式 | 假设 | 行为 |
|---|---|---|
| 悲观并发 | 冲突频繁 | 先锁定资源，其他写者等待 |
| **乐观并发控制** | 冲突较少 | 写入时校验版本，冲突后重读、重试或提示用户 |

##### 3.11.1 使用内部版本号

```bash
curl -XGET 'localhost:9200/website/blog/1'
curl -XPUT 'localhost:9200/website/blog/1?version=1' -d '
{
  "title": "My first blog entry",
  "text": "Starting to get the hang of this..."
}'
```

仅当前 `_version=1` 时更新成功并变为 2；再次带 `version=1` 会返回 409，因为当前版本已是 2。更新和删除请求均可带 version 做乐观锁。

##### 3.11.2 使用外部版本控制系统

外部数据库有单调递增版本或时间戳时，可传 `version_type=external`：

```bash
curl -XPUT 'localhost:9200/website/blog/2?version=5&version_type=external' -d '
{
  "title": "My first external blog entry",
  "text": "Starting to get the hang of this..."
}'

curl -XPUT 'localhost:9200/website/blog/2?version=10&version_type=external' -d '
{
  "title": "My first external blog entry",
  "text": "This is a piece of cake..."
}'
```

请求版本必须比当前外部版本新；范围是大于 0 且小于约 $9.2\times10^{18}$ 的正 Java `long`。重复提交 version 10 会冲突。

#### 3.12 文档局部更新

`update` 表面局部更新，内部仍是“检索 → 修改 `_source` → 重建索引”，只是服务端完成以缩短竞争窗口。

##### 3.12.1 使用 `doc` 合并字段

```bash
curl -XPOST 'localhost:9200/website/blog/1/_update' -d '
{
  "doc": {
    "tags": ["testing"],
    "views": 0
  }
}'
```

对象字段被合并，已有标量覆盖，新字段加入。

##### 3.12.2 使用脚本局部更新

```json
{
  "script": "ctx._source.views+=1"
}
```

参数化追加标签：

```json
{
  "script": "ctx._source.tags+=new_tag",
  "params": { "new_tag": "search" }
}
```

按条件删除或不操作：

```json
{
  "script": "ctx.op = ctx._source.views == count ? 'delete' : 'none'",
  "params": { "count": 1 }
}
```

##### 3.12.3 更新可能不存在的文档

```json
{
  "script": "ctx._source.views+=1",
  "upsert": { "views": 1 }
}
```

首次不存在时用 `upsert` 创建 `views=1`；之后执行脚本递增。

##### 3.12.4 更新和冲突

`update` 在读取阶段取得 `_version`，重建索引时校验；中间被其他进程修改则失败。顺序无关的计数可自动重试：

```bash
curl -XPOST 'localhost:9200/website/pageviews/1/_update?retry_on_conflict=5' -d '
{
  "script": "ctx._source.views+=1",
  "upsert": { "views": 0 }
}'
```

> [!warning] 只对可交换操作自动重试
> 浏览量加一不关心顺序；状态机迁移、余额覆盖等顺序敏感逻辑不能盲目 `retry_on_conflict`。

#### 3.13 检索多个文档

跨 index/type 的 `_mget`：

```json
GET /_mget
{
  "docs": [
    { "_index": "website", "_type": "blog", "_id": 2 },
    { "_index": "website", "_type": "pageviews", "_id": 1, "_source": "views" }
  ]
}
```

同 index/type 可简写：

```json
GET /website/blog/_mget
{
  "ids": ["2", "1"]
}
```

响应 `docs` 顺序与请求一致，各文档独立报告 `found`。即使部分或全部文档不存在，只要 mget 请求本身成功，HTTP 状态仍可为 200；必须逐项检查 `found`。

#### 3.14 更省时的批量操作

Bulk 使用 NDJSON，一行 action/metadata，必要时下一行跟 source：

```text
{ "delete": { "_index": "website", "_type": "blog", "_id": "123" }}
{ "create": { "_index": "website", "_type": "blog", "_id": "123" }}
{ "title": "My first blog post" }
{ "index": { "_index": "website", "_type": "blog" }}
{ "title": "My second blog post" }
{ "update": { "_index": "website", "_type": "blog", "_id": "123", "_retry_on_conflict": 3 }}
{ "doc": { "title": "My updated blog post" }}
```

```bash
curl -XPOST 'localhost:9200/_bulk?pretty' --data-binary @document.json
```

硬要求：每行以 `\n` 结束，**最后一行也要换行**；单行 JSON 内不能有未转义换行；用 `--data-binary` 而非 `-d`，否则换行可能被破坏。

| action | 语义 | 是否需要下一行 body |
|---|---|---|
| `create` | 仅不存在时创建 | 是 |
| `index` | 创建或覆盖 | 是 |
| `update` | 局部更新 | 是 |
| `delete` | 删除 | 否 |

每个子请求独立执行；顶层 `errors:true` 只表示至少一项失败，应遍历 `items` 检查各自 `status/error`。单个 409 不会回滚其他成功项。

##### 3.14.1 不要重复元数据（原 6）

```text
POST /website/log/_bulk
{ "index": {}}
{ "event": "User logged in" }
{ "index": { "_type": "blog" }}
{ "title": "Overriding the default type" }
```

URL 可提供默认 index/type，metadata 行仍可覆盖。

##### 3.14.2 多大才算太大（原 7）

语料给出的经验：请求硬限制 100MB；压测可从每批 1000~5000 个标准文档开始，常见合适物理大小为 5~15MB。批次越大，协调节点要同时装入内存的数据越多，超过 sweet spot 后吞吐不升反降。

#### 3.15 URI 中查询字符串参数

```bash
curl -XGET 'localhost:9200/book/_search?pretty&q=published:2013&df=title&explain=true&default_operator=AND'
```

> [!info] 原文勘误
> 语料命令写成 `/_serach`，此处按正确端点 `/_search` 记录。

| 参数 | 作用 | 示例/注意 |
|---|---|---|
| `q` | Lucene 查询字符串 | `q=published:2013`、`q=title:"elasticsearch book"` |
| `+` / `-` | 必须包含 / 必须排除 | `+title:book -description:cat` |
| `df` | q 未写字段时的默认字段 | 语料默认 `_all` |
| `analyzer` | 查询文本分析器 | 默认使用索引阶段分析器 |
| `default_operator` | 多条件默认连接 | 默认 `OR`，可设 `AND` |
| `explain=true` | 返回评分解释 | 会降低性能，仅诊断使用 |
| `fields` | 指定返回字段 | 多字段逗号分隔 |
| `sort=published:desc` | 自定义排序 | 默认按 `_score` 降序 |
| `track_score=true` | 自定义排序时仍计算分数 | 增加计算成本 |
| `timeout=5s` | 搜索超时 | 语料称默认无超时 |
| `from` / `size` | 结果窗口与分页 | 深分页成本后续章节再看 |
| `analyze_wildcard=true` | 分析通配符和前缀查询 | 语料字段误写为 `analyze_ildcard` |

> [!question] 本章自测
> 为什么 mget/bulk 的 HTTP 200 不能证明每个子操作成功？因为批量请求是一个运输容器，每项独立返回 `found/status/error`，部分失败不回滚其余项。

### 第 4 章 分布式文档存储

> [!abstract] 本章主线
> 文档先由 routing 公式确定唯一主分片，写操作在 primary 成功后复制，读操作可从任一 shard copy 获取；协调节点把 mget/bulk 按分片拆分并汇总。Lucene 段不可变，后台段合并回收删除标记并控制段数量。

#### 4.1 路由文档到分片

$$shard=hash(routing)\bmod number\_of\_primary\_shards$$

- `routing` 默认取 `_id`，也可显式传业务值。
- 结果范围为 `0` 到 `number_of_primary_shards-1`。
- 主分片数创建后固定，是因为改变模数会让已有文档的路由结果整体变化。
- `get/index/delete/bulk/update/mget` 都支持 routing 参数。

```bash
curl -XPUT 'localhost:9200/posts/post/1?routing=user123' -d '{"userId":"user123"}'
curl -XGET 'localhost:9200/posts/_search?routing=user123&q=userId:user123'
```

> [!warning] routing 只缩小分片，不等于业务过滤
> 多个 routing 值可能哈希到同一分片；搜索时仍应加 `userId:user123` 过滤，否则可能返回该分片上其他用户的数据。

自定义 routing 可让同一用户文档共置，减少广播；但超级用户有数十万文档而多数用户只有少量时，会形成热点与数据倾斜。

#### 4.2 主分片和复制分片如何交互

客户端可请求任意节点，该节点成为 coordinating/request node。它知道 shard 拓扑并负责转发与汇总；实践中客户端可轮询多个节点，避免入口负载集中。

#### 4.3 新建、索引和删除文档

写流程：

1. 客户端把 create/index/delete 发给 Node 1。
2. Node 1 按 `_id` 或 routing 算出 shard 0，并转发给其 primary 所在 Node 3。
3. Node 3 在 primary 执行；成功后并行转发给 Node 1、Node 2 上的 replica。
4. 全部副本报告成功后，primary 回协调节点，再响应客户端。

语料版本可调参数：

| 参数 | 取值/含义 |
|---|---|
| `replication=sync` | 默认等待副本响应；反馈压力可约束发送速度 |
| `replication=async` | 不等待副本，延迟低但可能过载，原文不建议 |
| `consistency=one` | 仅要求一个 primary 可用 |
| `consistency=quorum` | 默认过半可用 |
| `consistency=all` | primary 与全部 replica 可用 |
| `timeout=100` / `30s` | 分片不足时最多等待 100ms / 30s；默认 1 分钟 |

Quorum：

$$quorum=\left\lfloor\frac{1+number\_of\_replicas}{2}\right\rfloor+1$$

配置 3 个 replica 时 quorum=3；但只有 2 个活动节点便不足以写入。语料还指出 quorum 仅在 `number_of_replicas>1` 时生效，以允许默认 1 副本的单节点开发环境写入。

历史 mapping 可强制路由字段：

```json
{
  "_routing": {
    "required": "true",
    "path": "userId"
  }
}
```

> [!warning] 版本边界
> `replication`、`consistency` 及 `_routing.path` 均属于语料版本语义；使用其他版本时先核对对应写一致性和 routing 配置方式。

#### 4.4 检索文档

1. 客户端把 GET 发给 Node 1。
2. Node 1 计算目标 shard，并在 primary 或任一 replica 中轮询选择一份，例如 Node 2。
3. Node 2 返回文档，协调节点转回客户端。

成功索引响应意味着语料所述同步复制流程已使主、副本可用。搜索使用 routing 时仍要加业务过滤：

```bash
curl -XGET 'http://localhost:9200/posts/_search?routing=user123&q=userId:user123'
```

#### 4.5 局部更新文档

1. 请求发到协调节点。
2. 转发至目标 primary。
3. primary 读取文档、修改 `_source`、重建索引；版本冲突时按 `retry_on_conflict` 重试。
4. 成功后把**完整新文档版本**转发给 replica，再汇总响应。

转发完整文档而不是“增量脚本”，可避免异步复制乱序时在副本上以错误顺序重复修改。`update` 同样接受 routing、replication、consistency、timeout（语料中 `timout` 为拼写错误）。

#### 4.6 多文档模式

`mget`：协调节点按 shard 把 docs 分组，可在每个文档元数据中指定 routing；各 shard 返回后按原请求顺序组合。

`bulk`：

1. 协调节点按每项路由拆分批量请求，只发给相应 primary。
2. 每个 primary 按序执行属于自己的 action。
3. 每项完成后把新文档或删除信息复制到 replica。
4. 所有节点回复后，协调节点组装 `items`。

##### 4.6.1 为什么是奇怪的格式？

若 bulk 是一个巨大 JSON 数组，协调节点需完整解析、构造对象树、按 shard 重组、再序列化并转发，RAM 中会产生多份相同数据。NDJSON 可从网络缓冲逐行读取 action/metadata，确定 shard 后立即把紧随的 source 转发，避免完整物化整个请求。

> [!note] NDJSON 的性能价值
> 换行不是外观格式，而是流式解析边界；这也是最后一行必须有 `\n` 且应使用 `--data-binary` 的原因。

#### 2.5 段合并（原语料补充编号）

Lucene **Segment** 不可变；更新是标记旧文档删除并新增文档。段持续增加会扩大搜索扇出、内存、磁盘和文件描述符消耗，删除文档也只有合并后才物理回收。

##### 2.5.1 段合并

Lucene 选取若干旧段，生成包含所有未删除文档的新段，再删除源段。合并同时消耗 CPU 与磁盘 I/O，关键在控制时机和频率。

##### 2.5.2 段合并的必要性

- 段越多，查询要遍历的结构越多，搜索越慢。
- 每段需要相应内存和文件描述符。
- 删除只是标记，未合并前仍占磁盘。

##### 2.5.3 合并策略

| 策略 | 依据 | 特点 |
|---|---|---|
| `tiered` | 尺寸相近且受每层最大段数约束 | 语料版本默认 |
| `log_byte_size` | 段字节大小 | 形成少量大段与若干小段的对数层次 |
| `log_doc` | 段文档数 | 与前者类似，但按文档数决策 |

```yaml
index.merge.policy.type: tiered
```

##### 2.5.4 合并调度器

| 调度器 | 执行方式 | 影响 |
|---|---|---|
| `concurrent` | 独立线程并行合并，语料版本默认 | 降低索引线程直接等待，但争用 I/O |
| `serial` | 在调用/索引线程执行 | 合并完成前阻塞调用线程 |

```yaml
index.merge.scheduler.type: concurrent
```

##### 2.5.5 合并因子

```yaml
index.merge.policy.merge_factor: 10
```

小 merge factor：合并更频繁，搜索快、内存少，但索引慢；大 factor：合并少、索引快，但段更多、搜索慢、内存高。原文默认 10，并建议批量导入时可调高，常规维护调低。

##### 2.5.6 调节

```yaml
indices.store.throttle.type: merge
indices.store.throttle.max_bytes_per_sec: 10mb
```

`type` 可取 `none`、`merge`、`all`，分别表示不限速、仅限制合并、限制全部存储操作。第二项控制每秒允许的 I/O 字节数。

> [!info] 原文勘误
> 语料把 `indices.store.throttle.max_bytes_per_sec` 拼成 `indeces...`，此处按同段前文命名统一为 `indices`。

> [!question] 本章自测
> 为什么 primary shard 数不能原地改变，而 replica 数可以？前者参与 routing 取模并决定既有文档位置，后者只是同一 shard 的额外拷贝。

### 第 5 章 搜索——最基本的工具

> [!abstract] 本章主线
> 搜索可做结构化条件、全文相关性或二者组合。请求会并行发送到相关 shard copy，协调节点汇总并排序；分页越深，每个分片上取回并丢弃的候选越多。

#### 5.1 空搜索

```bash
curl -XGET 'localhost:9200/_search'
```

空查询匹配所有可搜索文档，默认返回前 10 条。响应字段：

| 字段 | 含义 |
|---|---|
| `hits.total` | 总命中文档数 |
| `hits.hits` | 当前页结果，含 `_index/_type/_id/_score/_source` |
| `hits.max_score` | 本次匹配最高分 |
| `took` | 搜索服务端耗时，毫秒 |
| `_shards.total/successful/failed` | 参与、成功、失败的分片数 |
| `timed_out` | 请求是否超时 |

无查询条件时所有文档 `_score` 示例为 1；一般情况下默认按 `_score` 降序。某些 shard 失败时，Elasticsearch 可返回剩余 shard 的结果，同时在 `_shards.failed` 报告失败，调用方不能只看 HTTP 成功。

```bash
curl -XGET 'localhost:9200/_search?timeout=10ms'
```

> [!warning] `timeout` 不是取消查询
> 超时只让协调节点返回截止当时已收集的结果并关闭连接，后台其他 shard 仍可能继续执行；不要把它当作终止慢查询的手段。

#### 5.2 多索引和多类别

| 路径 | 搜索范围 |
|---|---|
| `/_search` | 所有 index 的所有 type |
| `/gb/_search` | `gb` 的所有 type |
| `/gb,us/_search` | `gb` 与 `us` |
| `/g*,u*/_search` | 名称以 `g` 或 `u` 开头的 index |
| `/gb/user/_search` | `gb` 中的 `user` type |
| `/gb,us/user,tweet/_search` | 两个 index 中的两类文档 |
| `/_all/user,tweet/_search` | 所有 index 的 `user/tweet` |

搜索一个有 5 个主分片的 index，与搜索 5 个各有 1 个分片的 index，在需要访问的主分片数量上等价；协调开销取决于目标 shard 数而非 index 名称个数本身。

#### 5.3 分页

```bash
curl -XGET 'localhost:9200/_search?size=5'
curl -XGET 'localhost:9200/_search?size=5&from=5'
curl -XGET 'localhost:9200/_search?size=5&from=10'
```

`size` 默认 10，`from` 默认 0。分布式深分页的代价：

- 5 个主分片请求第 1 页（1~10），每个 shard 返回 top 10，协调节点排序 50 条并取 10 条。
- 请求第 1000 页（10001~10010），每个 shard 返回 top 10010。
- 协调节点需排序 $5\times10010=50050$ 条，再丢弃 50040 条。

$$candidate\_count=shard\_count\times(from+size)$$

> [!warning] 深分页的成本在所有分片上放大
> 页码越深，CPU、堆内存与网络传输越高。语料以网络搜索通常不提供 1000 页以后结果说明这一约束。

#### 5.4 简易搜索

Query String 适合命令行临时查询：

```bash
curl -XGET 'localhost:9200/_all/tweet/_search?q=tweet:elasticsearch'
curl -XGET 'localhost:9200/_search?q=%2Bname%3Ajohn+%2Btweet%3Amary'
```

`+` 表示必须匹配，`-` 表示必须不匹配，无前缀表示可选。复杂示例：

```text
+name:(mary john) +date:>2014-09-10 +(aggregations geo)
```

URL 编码后：

```text
?q=%2Bname%3A(mary+john)+%2Bdate%3A%3E2014-09-10+%2B(aggregations+geo)
```

##### 5.4.1 `_all` 字段（语料版本）

语料版本会把所有字符串字段拼接并索引到特殊 `_all` 字段；未指定字段的 `q=mary` 默认查 `_all`。例如 tweet、date、name、user_id 可被视为拼接后的单一搜索文本。

> [!warning] 不要把 Query String 原样暴露给不可信用户
> `-`、`:`、`/`、引号错位会导致解析错误；用户还能指定任意字段并构造高成本查询，可能暴露数据或拖垮集群。应用应使用受控 DSL、字段白名单与复杂度限制。

> [!question] 本章自测
> `from=10000&size=10` 在 5 个分片上为什么不是只处理 10 条？因为每个分片都要先产生 10010 个局部候选，再由协调节点全局排序。

### 第 6 章 映射和分析

> [!abstract] 本章主线
> **映射**决定字段“是什么类型、怎样索引”，**文本分析**决定全文字符串“怎样切成可检索词项”。索引与查询必须使用兼容的分析链，确切值则保持原值用于过滤、排序和聚合。

索引可禁止自动创建，或按名称模式控制：

```yaml
action.auto_create_index: false
# 允许 a*，拒绝 an*，其他全部拒绝；规则按顺序匹配时需特别验证
action.auto_create_index: -an*,+a*,-*
```

#### 6.1 映射及分析

语料中的四个查询结果揭示字段 mapping 的差异：

```text
GET /_search?q=2014              # 12 个结果
GET /_search?q=2014-09-15        # 仍是 12 个结果
GET /_search?q=date:2014-09-15   # 1 个结果
GET /_search?q=date:2014         # 0 个结果
```

`_all` 是 string 并被分析，`2014-09-15` 可能拆成 `2014/09/15`；`date` 字段按确切日期编码，因此完整日期命中 1 条，只给年份不能匹配完整值。

查看动态映射：

```bash
curl -XGET 'localhost:9200/gb/_mapping/tweet?pretty'
```

```json
{
  "properties": {
    "date": { "type": "date", "format": "dateOptionalTime" },
    "name": { "type": "string" },
    "tweet": { "type": "string" },
    "user_id": { "type": "long" }
  }
}
```

字符串数字可启用更积极的检测：

```json
{
  "mappings": {
    "article": {
      "numeric_detection": true,
      "dynamic_date_formats": ["yyyy-MM-dd HH:mm"]
    }
  }
}
```

创建带 mapping 的索引：

```bash
curl -XPOST 'http://localhost:9200/posts' --data-binary @posts.json
```

语料版本允许一个 index 在 `mappings` 中定义 `post`、`post1` 等多个 type，每个 type 的字段放在 `properties` 下。

> [!warning] 动态映射不是“无模式”
> 它只是由首批数据推断 schema。推断一旦错误，例如 `age` 被识别为 string，后续范围查询和排序就会混乱；生产索引应显式定义关键字段。

#### 6.2 确切值（Exact values）vs. 全文文本（Full text）

| 维度 | 确切值 | 全文文本 |
|---|---|---|
| 示例 | 日期、user ID、username、email | 推文、邮件正文 |
| 匹配 | 二值：相等或不等 | 相关性：匹配程度高低 |
| 大小写/形式 | `Foo != foo`，`2014 != 2014-09-15` | 可归一大小写、词干与同义词 |
| 典型用途 | filter、排序、聚合 | match、phrase、相关性排序 |

全文检索希望 `UK` 找到 `United Kingdom`，`jump` 关联 `jumped/jumps/jumping/leap`，因此需要先分析再构建倒排索引。

#### 6.3 倒排索引

**倒排索引**保存“唯一 term → 出现该 term 的文档及位置”。两篇文档：

```text
Doc 1: The quick brown fox jumped over the lazy dog
Doc 2: Quick brown foxes leap over lazy dogs in summer
```

原始词项存在 `Quick/quick`、`fox/foxes`、`dog/dogs`、`jumped/leap` 的差异。查询 `quick brown` 时，Doc 1 命中两项、Doc 2 只命中 `brown`；最简单的匹配数已能形成相关性差异。

归一化目标：

- `Quick -> quick`：小写化；
- `foxes -> fox`、`dogs -> dog`：词干归一；
- `jumped/leap -> jump`：同义词归并。

> [!note] 索引与查询必须同构
> 只把索引词归一为 `quick/fox`，却拿原始 `+Quick +fox` 查仍会失败；查询字符串必须通过兼容分析器得到 `+quick +fox`。

#### 6.4 分析和分析器

分析器由三段流水线组成：

```text
字符过滤器 character filter
  → 分词器 tokenizer
  → 0..N 个词元过滤器 token filters
```

- 字符过滤器：去 HTML、把 `&` 转为 `and` 等。
- 分词器：按边界把文本切为 token。
- token filter：小写化、删除停用词、增加同义词等。

对 `Set the shape to semi-transparent by calling set_trans(5)`：

| 分析器 | 结果 |
|---|---|
| standard | `set, the, shape, to, semi, transparent, by, calling, set_trans, 5` |
| simple | `set, the, shape, to, semi, transparent, by, calling, set, trans` |
| whitespace | `Set, the, shape, to, semi-transparent, by, calling, set_trans(5)` |
| english | `set, shape, semi, transpar, call, set_tran, 5` |

全文字段索引时分析，搜索时也分析；确切值查询通常不分析。

##### 6.4.1 测试分析器

```bash
curl -XGET 'localhost:9200/_analyze?analyzer=standard' -d 'Text to analyze'
```

响应 token 包含：`token`（实际索引词）、`position`（词序位置）、`start_offset/end_offset`（原文字符范围）、`type`（词元类型）。

##### 6.4.2 指定分析器

新 string 字段默认按 standard 全文分析；语言文本可选语言分析器，用户 ID、状态码、标签等确切字符串必须通过 mapping 禁止分析。

#### 6.5 映射

语料版本核心字段类型：

| JSON/业务值 | 动态 field type |
|---|---|
| `true/false` | `boolean` |
| `123` | `long` |
| `123.45` | `double` |
| `"2014-09-15"` | 可能识别为 `date` |
| `"foo bar"` | `string` |
| `"123"` | 新字段通常是 `string`；已映射 long 时尝试转换 |

##### 6.5.1 公共属性

| 属性 | 语料版本语义 |
|---|---|
| `index_name` | 实际索引字段名，默认对象字段名 |
| `index` | `analyzed` / `not_analyzed` / `no` |
| `store` | 是否单独存原始字段；默认 `no`，但 `_source` 仍可返回 |
| `boost` | 索引期字段权重，默认 1 |
| `null_value` | 字段缺失/null 时写入的替代值 |
| `copy_to` | 把字段值复制到另一字段 |
| `include_in_all` | 是否加入 `_all` |

##### 6.5.2 字符串属性

- `term_vector`：`no`、`yes`、`with_offsets`、`with_positions`、`with_positions_offsets`；高亮可依赖位置/偏移词向量。
- `omit_norms=true`：关闭 Lucene 字段 norm，可节省只用于过滤字段的内存，但失去索引期 boost 等评分能力。
- `analyzer`：索引与搜索共用。
- `index_analyzer` / `search_analyzer`：分别控制建索引和查询分析。

##### 6.5.3 数值、二进制与日期

- 数值：`byte/short/integer/long/float/double`。
- `precision_step` 默认 4；值越小生成 term 越多，范围查询更快但索引更大。
- `ignore_malformed` 默认 `false`，设 `true` 可忽略格式错误值。
- `binary` 保存 Base64，默认只存储不索引，语料称仅支持 `index_name`。
- `date` 默认按 UTC 保存，可用 `format` 定义格式，也可配 `precision_step/ignore_malformed`。

##### 6.5.4 多字段

同一值既要全文搜索又要精确排序时使用 multi-fields：

```json
{
  "name": {
    "type": "string",
    "fields": {
      "facet": {
        "type": "string",
        "index": "not_analyzed"
      }
    }
  }
}
```

只提交 `name`，Elasticsearch 同时产生 `name` 与 `name.facet`。

> [!info] 原文勘误
> 语料把 `"facet": {"type", "string"...}` 写成无效 JSON，此处改为合法的 `"type": "string"`。

其他特殊类型：`ip` 可声明 `{"type":"ip","store":"yes"}`；`token_count` 保存分析后词数，并可指定 analyzer。

##### 6.5.5 查看与自定义字段映射

```bash
curl -XGET 'localhost:9200/gb/_mapping/tweet'
```

string 的 `index`：

| 值 | 行为 |
|---|---|
| `analyzed` | 先分析再索引，适合全文 |
| `not_analyzed` | 原值整体索引，适合确切值 |
| `no` | 不索引，不可搜索 |

```json
{
  "tag": {
    "type": "string",
    "index": "not_analyzed"
  },
  "tweet": {
    "type": "string",
    "analyzer": "english"
  }
}
```

##### 6.5.6 更新映射

已有 mapping 可新增字段，不能直接把已有字段从 `analyzed` 改为 `not_analyzed`，因为旧数据已按原规则进入索引。示例流程：删除并重建 `gb`，创建时为 `tweet` 指定 english analyzer，之后再新增 `tag`：

```bash
curl -XDELETE 'localhost:9200/gb'
curl -XPUT 'localhost:9200/gb' --data-binary @gb-mapping.json
curl -XPUT 'localhost:9200/gb/_mapping/tweet' -d '
{
  "properties": {
    "tag": {
      "type": "string",
      "index": "not_analyzed"
    }
  }
}'
```

##### 6.5.7 测试映射

```bash
curl -XGET 'localhost:9200/gb/_analyze?field=tweet' -d 'Black-cats'
curl -XGET 'localhost:9200/gb/_analyze?field=tag' -d 'Black-cats'
```

`tweets` 的 english 分析结果为 `black`、`cat`；`tag` 不分析，保留单个 `Black-cats`，证明 mapping 生效。

#### 6.6 复合核心字段类型

##### 6.6.1 多值字段

```json
{ "tag": ["search", "nosql"] }
```

数组无需特殊 mapping；同一字段可有 0、1 或多个值，但所有非空值必须同类型。新字段由数组第一个有效值推断类型；`_source` 保持写入顺序。

##### 6.6.2 空字段

语料把以下都视为没有可索引值：

```json
{
  "empty_string": "",
  "null_value": null,
  "empty_array": [],
  "array_with_null_value": [null]
}
```

Lucene 不存 `null`；如需查找空值，要在 mapping 中定义 `null_value` 或单独写状态字段。

##### 6.6.3 多层对象

```json
{
  "tweet": "Elasticsearch is very flexible",
  "user": {
    "id": "@johnsmith",
    "gender": "male",
    "age": 26,
    "name": {
      "full": "John Smith",
      "first": "John",
      "last": "Smith"
    }
  }
}
```

##### 6.6.4 内部对象的映射

`user` 与 `user.name` 动态映射为 `object`，子字段继续放在 `properties`：

```json
{
  "user": {
    "type": "object",
    "properties": {
      "id": { "type": "string" },
      "gender": { "type": "string" },
      "age": { "type": "long" },
      "name": {
        "type": "object",
        "properties": {
          "full": { "type": "string" },
          "first": { "type": "string" },
          "last": { "type": "string" }
        }
      }
    }
  }
}
```

#### 6.7 补充：相似度模型

可在字段 mapping 中设置 `similarity`：

| 模型 | 配置值 | 原文定位 |
|---|---|---|
| Okapi BM25 | `BM25` | 概率模型，适合一般文本并抑制词项重复的过度加分 |
| Divergence From Randomness | `DFR` | 适合自然语言 |
| Information Based | `IB` | 与 DFR 类似，适合自然语言 |

```json
{
  "name": { "type": "string", "index": "analyzed", "similarity": "BM25" },
  "contents": { "type": "string", "index": "analyzed", "similarity": "BM25" }
}
```

> [!warning] 原文类型矛盾
> 语料示例把 `name/contents` 声明为 `long`，却同时设置 `index: analyzed` 与 BM25，这与“文本字段评分”的说明冲突。此处按语义改为 `string`，原示例不可直接执行。

#### 6.8 补充：文档值

**Doc Values** 是面向排序与聚合的列式字段结构，可减少把字段数据装入 JVM 堆的压力。语料给出的格式选项：

| 格式 | 特点 |
|---|---|
| `default` | 少量内存、综合性能良好 |
| `disk` | 数据在磁盘，几乎不占内存，性能略低 |
| `memory` | 数据在内存，效率高 |

语料示意字段：

```json
{
  "votes": {
    "type": "integer",
    "doc_values_formats": "memory"
  }
}
```

> [!warning] 配置名需按语料版本核验
> 同一段先写 `doc_values_formats`，后又写 `doc_value_formats`，存在单复数冲突；这里保留原示意但不把它视为可直接部署配置。

> [!question] 本章自测
> 为什么同样的 `2014-09-15` 在 `_all` 与 `date` 上结果不同？因为前者按文本分析成词项，后者按确切日期值编码。

### 第 7 章 请求体查询

> [!abstract] 本章主线
> **Query DSL** 用 JSON 组合 leaf query 与 compound query；query context 计算 `_score`，filter context 只判断是否匹配并适合缓存。复习时必须分清“是否分析输入”“是否评分”“是否可缓存”。

#### 7.1 简单查询

URI 查询：

```bash
curl -XGET 'localhost:9200/library/book/_search?q=title:crime&pretty=true'
```

对应请求体：

```bash
curl -XGET 'localhost:9200/library/book/_search?pretty=true' -d '
{
  "query": {
    "query_string": {
      "query": "title:crime"
    }
  }
}'
```

> [!info] 原文勘误
> 语料 DSL 把字段分隔写成 `title.crime`，Query String 正确语法应为 `title:crime`。

#### 7.2 请求体查询

请求体 API 除查询外，还能表达分页、字段选择、脚本字段、高亮与建议等。

##### 7.2.1 空查询与分页

```json
GET /index_2014*/type1,type2/_search
{
  "from": 30,
  "size": 10
}
```

空 body `{}` 等价于 `match_all`。语料说明 GET 与 POST 均可携带搜索 body；若中间代理不支持 GET body，可用 POST。

##### 7.2.2 返回版本与限制得分

```json
{
  "version": true,
  "min_score": 0.75,
  "query": {
    "query_string": { "query": "title:crime" }
  }
}
```

`version:true` 在命中中返回文档版本；`min_score` 丢弃低于阈值的文档，但仍要先计算评分。

##### 7.2.3 选择返回字段与部分字段

```json
{
  "fields": ["title", "year"],
  "query": {
    "query_string": { "query": "title:crime" }
  }
}
```

语料版本默认返回 `_source`。未单独 `store` 的字段可从 `_source` 提取，代价是额外解析；不保留 `_source` 且未 store 的字段无法返回。传 `*` 表示全部已存储字段。

历史 `partial_fields` 可按模式包含/排除 `_source` 字段：

```json
{
  "partial_fields": {
    "partial_1": {
      "include": ["titl*"],
      "exclude": ["chara*"]
    }
  }
}
```

##### 7.2.4 使用脚本字段

用 doc values/field data 读取单值：

```json
{
  "script_fields": {
    "correctYear": {
      "script": "doc['year'].value - 1800"
    }
  },
  "query": {
    "query_string": { "query": "title:crime" }
  }
}
```

用 `_source` 与参数处理更复杂值：

```json
{
  "script_fields": {
    "correctYear": {
      "script": "_source.year - paramYear",
      "params": { "paramYear": 1800 }
    }
  },
  "query": {
    "query_string": { "query": "title:crime" }
  }
}
```

`doc[...]` 更快但增加内存并适合单字段单值；`_source` 灵活但需解析。脚本应参数化，避免重复编译与注入风险。

#### 7.3 结构化查询 Query DSL

基本外壳：

```json
GET /_search
{
  "query": {
    "match_all": {}
  }
}
```

Leaf clause 直接比较字段，如 `match`；compound clause 包含其他 query，如 `bool`。可任意嵌套：

```json
{
  "bool": {
    "must": {
      "match": { "email": "business opportunity" }
    },
    "should": [
      { "match": { "starred": true }},
      {
        "bool": {
          "must": { "term": { "folder": "inbox" }},
          "must_not": { "term": { "spam": true }}
        }
      }
    ],
    "minimum_should_match": 1
  }
}
```

#### 7.4 基本查询

##### 7.4.1 `term` 查询

不分析输入，必须与索引 term 完全一致：

```json
{
  "query": {
    "term": {
      "title": { "value": "crime", "boost": 10.0 }
    }
  }
}
```

##### 7.4.2 `terms` 查询

```json
{
  "query": {
    "terms": {
      "tags": ["novel", "book"],
      "minimum_match": 1
    }
  }
}
```

语料参数 `minimum_match=1` 表示至少命中一个；设 2 要求两项都命中。

##### 7.4.3 `match_all` 查询

```json
{ "query": { "match_all": {} } }
```

##### 7.4.4 `common` 常用词查询

把查询词分成低频重要词与高频普通词，先用低频词缩小候选，再为候选计算高频词得分：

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

`0.001` 表示文档频率不超过 0.1% 的词归入低频组。与 term/terms 不同，common 会分析输入。

##### 7.4.5 `match` 查询

```json
{
  "query": {
    "match": {
      "title": "crime and punishment"
    }
  }
}
```

全文字段先经 analyzer，默认以 OR 连接词项；match 不接受 `+field:value` 这类 Lucene Query String 语法。

##### 7.4.6 `match` 布尔值匹配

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

关键参数：`operator=and|or`、`analyzer`、`fuzziness`、`prefix_length`、`max_expansions`、`zero_terms_query=none|all`、`cutoff_frequency`。

##### 7.4.7 `match_phrase` 查询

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

`slop` 是把查询词移动到与文档位置匹配所允许的总步数。`quick fox` 匹配 `quick brown fox` 需 slop=1；反序 `fox quick` 匹配同文档需 slop=3。所有词仍必须出现，但 slop 足够大时顺序可改变。

##### 7.4.8 `match_phrase_prefix` 查询

最后一个 term 允许前缀匹配：

```json
{
  "query": {
    "match_phrase_prefix": {
      "title": {
        "query": "crime and punishm",
        "slop": 1,
        "max_expansions": 20
      }
    }
  }
}
```

原文将 `max_expansions` 拼成 `max_expansisons`，此处已校正。

##### 7.4.9 `multi_match` 查询

```json
{
  "query": {
    "multi_match": {
      "query": "crime punishment",
      "fields": ["title", "otitle"]
    }
  }
}
```

##### 7.4.10 `query_string` 查询

支持完整 Lucene 语法：

```json
{
  "query": {
    "query_string": {
      "query": "title:crime^10 +title:punishment -otitle:cat +author:(+Fyodor +dostoevsky)",
      "default_field": "title"
    }
  }
}
```

语料列出：`default_operator` 默认 OR、`allow_leading_wildcard=true`、`lowercase_expanded_terms=true`、`enable_position_increments=true`、`fuzzy_max_expansions=50`、`fuzzy_prefix_length=0`、`fuzzy_min_sim=0.5`、`phrase_slop=0`、`boost=0.1`。

> [!info] 原文拼写问题
> 语料中的 `lowercase_expand_temrs`、`use_dix_max` 均有拼写错误；跨字段取最高分的思想应理解为 dis_max，而非照抄错误参数。

##### 7.4.11 `simple_query_string` 查询

语法接近 `query_string`，但解析遇到非法片段时丢弃该部分并继续执行，不直接抛出整个查询错误，适合面向用户的受限搜索框。

##### 7.4.12 `ids` 标识符查询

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

它针对内部 `_uid`，无需单独启用 `_id` 字段索引。

##### 7.4.13 `prefix` 查询

```json
{
  "query": {
    "prefix": {
      "title": "cri"
    }
  }
}
```

匹配字段词项以 `cri` 开头的文档，可带类似 term 的 boost 参数。

##### 7.4.14 `fuzzy_like_this` 查询

历史查询会对给定文本做模糊扩展并挑选最佳 term：

```json
{
  "query": {
    "fuzzy_like_this": {
      "fields": ["title", "otitle"],
      "like_text": "crime punishment",
      "ignore_tf": false,
      "max_query_terms": 25,
      "min_similarity": 0.5
    }
  }
}
```

还可指定 analyzer；默认字段为 `_all`。

##### 7.4.15 `fuzzy_like_this_field` 查询

只针对单字段：

```json
{
  "query": {
    "fuzzy_like_this_field": {
      "title": {
        "like_text": "crime punishment"
      }
    }
  }
}
```

##### 7.4.16 `fuzzy` 查询

基于编辑距离匹配拼写错误，例如 `crme -> crime`：

```json
{
  "query": {
    "fuzzy": {
      "title": "crme"
    }
  }
}
```

语料参数：`boost=1.0`、字符串 `min_similarity` 为 0~1、`prefix_length=0`、`max_expansions`（原文误写 `max_erxpansions`）。数值查询 20、差值 3 可覆盖 17~23；日期差值可用 `1d/2d/1m`。

##### 7.4.17 `wildcard` 查询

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

`*`/`?` 扩展可能消耗大量 CPU，应避免，尤其不要以前导通配符开头。

##### 7.4.18 `more_like_this` 查询

```json
{
  "query": {
    "more_like_this": {
      "fields": ["title", "otitle"],
      "like_text": "crime and punishment",
      "percent_terms_to_match": 0.3,
      "min_term_freq": 1,
      "min_doc_freq": 1
    }
  }
}
```

语料默认 `percent_terms_to_match=0.3`、`min_term_freq=2`、`min_doc_freq=5`。

##### 7.4.19 `more_like_this_field` 查询

与上一查询相同，但只针对一个字段。

##### 7.4.20 `range` 查询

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

`gt/gte/lt/lte` 分别表示大于、大于等于、小于、小于等于；单个 range clause 针对一个字段。

##### 7.4.21 最大分查询

`dis_max` 对多个子查询取并集，评分为：

$$score=max(scores)+tie\_breaker\times\sum(other\ scores)$$

`tie_breaker=0` 只取最高分，`1.0` 等于全部求和。

```json
{
  "query": {
    "dis_max": {
      "tie_breaker": 0.99,
      "boost": 10.0,
      "queries": [
        { "match": { "title": "crime" }},
        { "match": { "author": "fyodor" }}
      ]
    }
  }
}
```

#### 7.5 复合查询

##### 7.5.1 布尔查询

- `must`：必须匹配。
- `must_not`：必须不匹配。
- `should`：可匹配并贡献分数；最低数量由 `minimum_should_match` 控制。
- `boost` 默认 1.0。
- 语料版本 `disable_coord=true` 可关闭协调因子，以牺牲部分评分精度换性能。

```json
{
  "query": {
    "bool": {
      "must": { "term": { "title": "crime" }},
      "should": {
        "range": { "year": { "from": 1900, "to": 2000 }}
      },
      "minimum_should_match": 0
    }
  }
}
```

##### 7.5.2 加权查询

`boosting` 保留 positive 命中，但把同时命中 negative 的文档降权：

```json
{
  "query": {
    "boosting": {
      "positive": { "term": { "title": "crime" }},
      "negative": { "range": { "year": { "from": 1800, "to": 1900 }}},
      "negative_boost": 0.5
    }
  }
}
```

##### 7.5.3 `constant_score` 查询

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

所有匹配文档得同一个分数，适合不需要词频差异但仍要固定权重的条件。

##### 7.5.4 索引查询

历史 `indices` 查询可对指定 index 执行一套 query，其他 index 执行 `no_match_query`：

```json
{
  "query": {
    "indices": {
      "indices": ["library"],
      "query": { "term": { "title": "crime" }},
      "no_match_query": { "term": { "user": "crime" }}
    }
  }
}
```

`no_match_query` 也可设 `all/none`，默认 all。

#### 7.6 查询结果的过滤

##### 7.6.1 使用过滤器

语料对比历史 `post_filter` 与 `filtered`：

```json
{
  "query": { "match": { "title": "Catch-22" }},
  "post_filter": { "term": { "year": 1961 }}
}
```

```json
{
  "query": {
    "filtered": {
      "query": { "match": { "title": "Catch-22" }},
      "filter": { "term": { "year": 1961 }}
    }
  }
}
```

前者先得到查询结果再过滤；后者先缩小候选再评分，语料认为后者更高效。

##### 7.6.2 过滤器类型

- range：`{"range":{"year":{"gte":1930,"lte":1990}}}`。
- exists：只保留 `year` 有值的文档。
- missing：只保留无值文档，语料还给出 `null_value/existence` 控制。
- script：如 `now - doc['year'].value > 100`，参数 `now=2012`。
- type：限制文档 type 为 `book`。
- limit：限制**每个 shard**返回数量，不是全局 `size`；默认 5 shard、每 shard 1 条时可返回 5 条。
- ids：限制 `_uid` 列表。
- query wrapper：把 `multi_match` 等 query 放进 filter context，统一分数为 1.0。

##### 7.6.3 组合过滤器与缓存

历史 `bool/and/or/not` 可组合 filter。语料建议优先 bool：可为可缓存条件构建 bitset 并跨请求复用；数值 range 与 script 在该语料版本中不能同样受益，嵌套 bool 反而可能增加成本。

缓存适合参数稳定、重复使用的 filter；第一次执行要付构建时间和内存成本。语料称 `exists/missing/range/term/terms` 总是缓存，script 可显式 `_cache:true`。

##### 7.6.4 高亮显示

```json
{
  "query": { "term": { "title": "crime" }},
  "highlight": {
    "pre_tags": ["<b>"],
    "post_tags": ["</b>"],
    "fields": {
      "title": {}
    }
  }
}
```

用于高亮的原文必须可从 stored field 或 `_source` 取得。Lucene 有 standard、FastVectorHighlighter、PostingsHighlighter；字段 `term_vector=with_positions_offsets` 时可选 FastVectorHighlighter，以更大索引换更快长文本高亮。

- `number_of_fragments` 默认 5；设 0 返回整个字段，长字段代价高。
- `fragment_size` 默认 100。
- `pre_tags/post_tags` 是数组，可自定义包裹标签。
- 全局配置位于 `highlight.fields` 同级，局部配置写入具体字段对象。
- `require_field_match=true` 只高亮与查询匹配的字段；语料将其误拼为 `require_filed_match`。

##### 7.6.5 验证查询

```bash
curl -XGET 'localhost:9200/library/_validate/query?pretty' --data-binary @query.json
curl -XGET 'localhost:9200/library/_validate/query?pretty&explain' --data-binary @query.json
```

`valid:false` 说明语法/结构错误；加 `explain` 返回错误原因。`--data-binary` 保留换行，便于按行列定位 JSON 问题。

##### 7.6.6 查询重写

```json
{
  "query": {
    "prefix": {
      "title": {
        "value": "s",
        "rewrite": "constant_score_boolean"
      }
    }
  }
}
```

若唯一 `s*` term 是 `solr`，Lucene 可重写为 `ConstantScore{title:solr}`。

| rewrite | 特点 |
|---|---|
| `scoring_boolean` | 每个扩展 term 变 should 并评分；CPU 高，语料提示可能超过 1024 布尔子句限制 |
| `constant_score_boolean` | 类似但不逐 term 评分，CPU 较低 |
| `constant_score_filter` | term/文档很多时更快 |
| `top_terms_N` | 只保留 top N 扩展 term 并维持评分 |

#### 7.7 查询与过滤

| 上下文 | 回答的问题 | `_score` | 缓存倾向 |
|---|---|---|---|
| query | 匹配得有多好？ | 计算并排序 | 语料称通常不可缓存 |
| filter | 是否满足确切条件？ | 不关心相关性 | bitset 可复用 |

原则：全文与其他需要相关性排序的条件用 query；日期、状态、权限、ID、范围等二值判断尽量用 filter。

#### 7.8 最重要的查询过滤语句

##### 7.8.1 `term` / `terms` 过滤

```json
{ "term": { "age": 26 }}
{ "term": { "date": "2014-09-01" }}
{ "term": { "public": true }}
{ "terms": { "tag": ["search", "full_text", "nosql"] }}
```

用于数字、日期、布尔或 `not_analyzed` 字符串的精确匹配。

##### 7.8.2 `range` 过滤

```json
{
  "range": {
    "age": { "gte": 20, "lt": 30 }
  }
}
```

##### 7.8.3 `exists` / `missing` 过滤

```json
{ "exists": { "field": "title" }}
```

用于在已筛结果中区分字段是否有索引值；语料版本另有 missing filter。

##### 7.8.4 `bool` 过滤

```json
{
  "bool": {
    "must": { "term": { "folder": "inbox" }},
    "must_not": { "term": { "tag": "spam" }},
    "should": [
      { "term": { "starred": true }},
      { "term": { "unread": true }}
    ]
  }
}
```

#### 7.9 查询语句

##### 7.9.1 `match_all`

无条件匹配，分数示例统一为 1，常与 filter 组合。

##### 7.9.2 `match`

全文字段先分析 `About Search`；数字、日期、布尔和 `not_analyzed` 字段按确切值匹配。精确条件优先放 filter，便于复用与跳过评分。

##### 7.9.3 `multi_match`

```json
{
  "multi_match": {
    "query": "full text search",
    "fields": ["title", "body"]
  }
}
```

##### 7.9.4 `bool` 查询

```json
{
  "bool": {
    "must": { "match": { "title": "how to make millions" }},
    "must_not": { "match": { "tag": "spam" }},
    "should": [
      { "match": { "tag": "starred" }},
      { "range": { "date": { "gte": "2014-01-01" }}}
    ]
  }
}
```

must/must_not 控制必要性，should 贡献相关性；无 must 时通常至少一个 should 需要匹配，有 must 时 should 可只加分。

#### 7.10 查询与过滤条件的合并

##### 7.10.1 带过滤的查询语句

历史 `filtered` 组合：

```json
GET /_search
{
  "query": {
    "filtered": {
      "query": { "match": { "email": "business opportunity" }},
      "filter": { "term": { "folder": "inbox" }}
    }
  }
}
```

##### 7.10.2 单条过滤语句

省略 query 时隐式 `match_all`：

```json
{
  "query": {
    "filtered": {
      "filter": { "term": { "folder": "inbox" }}
    }
  }
}
```

##### 7.10.3 过滤中的查询语句

仅在 filter 中确实需要全文匹配时，用 query wrapper；常规条件应优先专用 filter，避免不必要评分。

#### 7.11 验证查询

错误结构示例把 `match` 与字段名位置颠倒：

```json
{
  "query": {
    "tweet": {
      "match": "really powerful"
    }
  }
}
```

```bash
curl -XGET 'localhost:9200/gb/tweet/_validate/query?explain' --data-binary @query.json
```

合法写法：

```json
{
  "query": {
    "match": {
      "tweet": "really powerful"
    }
  }
}
```

`explanation` 按 index 返回，因为 mapping/analyzer 可不同：`us` 得 `tweet:really tweet:powerful`，使用 english analyzer 的 `gb` 得 `tweet:really tweet:power`。

> [!question] 本章自测
> 给定“邮箱正文包含 business opportunity、folder=inbox、tag!=spam”，哪些条件应参与评分，哪些应放 filter？为什么？

### 第 9 章 执行分布式检索

> [!abstract] 本章主线
> 单文档 CRUD 能由 routing 精确定位 shard；搜索事前不知道哪些文档会命中，必须采用 scatter/gather。默认流程是 **query phase 选 top-N ID 与排序值 → fetch phase 回源取 `_source` 与高亮**。

#### 9.1 分布式搜索的执行方式

文档唯一位置由 `_index + _type + routing` 决定，routing 通常是 `_id`。搜索则要查询目标 index 的每个 shard 的一份 copy，再把局部结果组合为全局有序页，这就是 `query then fetch`。

#### 9.2 查询阶段

请求：

```json
GET /_search
{
  "from": 90,
  "size": 10
}
```

每个 shard 和协调节点都需要容量为 `from + size = 100` 的优先队列：

1. 客户端把请求发给 Node 3，Node 3 成为协调节点并建立 top-100 空队列。
2. Node 3 向每个目标 shard 的 primary 或 replica 广播。
3. 每个 shard 本地检索并保留 top-100。
4. shard 只返回文档 ID 与 `_score` 等排序值，不返回完整 `_source`。
5. Node 3 合并全部局部列表，产生全局排序。

> [!note] 查询阶段为何只传轻量结果
> 如果每个 shard 都返回完整文档，网络和协调节点堆内存会被大量最终丢弃的候选占用；先传 ID/排序值可把正文读取推迟到最终页确定之后。

#### 9.3 取回阶段

1. 协调节点从全局队列确定本页文档 ID。
2. 按文档所在 shard 组装多个 multi-get 请求，只发给相关 shard copy。
3. shard 加载 `_source`，并按需补充元数据和高亮片段。
4. 协调节点汇总成单一响应。

##### 9.3.1 深分页

每个 shard 的优先队列大小都是 `from+size`，协调节点排序候选数：

$$N_{candidate}=N_{shard}\times(from+size)$$

语料认为在具体文档量、shard 数与硬件条件下，10,000~50,000 条结果（约 1,000~5,000 页）可能仍可执行，但 `from` 足够大后排序会非常沉重。若需导出大量文档，应避免深分页，使用语料版本的 scan+scroll。

#### 9.4 搜索选项

##### 9.4.1 `preference`

相同 timestamp 的文档在 primary 与 replica 上内部顺序可能不同；轮询 shard copy 会使用户刷新时顺序变化，称为结果震荡。给同一用户固定 session ID 作为 preference，可稳定选择同一组 shard copy。

| 值 | 语料版本行为 |
|---|---|
| `_primary` | 只查 primary，适合希望优先看到尚未复制的新数据 |
| `_primary_first` | primary 可用则优先，否则查其他 copy |
| `_local` | 尽量查协调节点本地 shard |
| `_only_node:<node-id>` | 只在指定节点执行 |
| `_prefer_node:<node-id>` | 优先指定节点，不可用则回退 |
| `_shards:1,2` | 只查指定 shard，可与其他 preference 组合且必须写前面 |
| 自定义字符串 | 同字符串请求稳定选择同一 shard copy |

```bash
curl -XGET 'localhost:9200/library/_search?preference=_local' -d '{"query":{"match_all":{}}}'
```

##### 9.4.2 搜索分片 API

```bash
curl -XGET 'localhost:9200/library/_search_shards?preference=_local'
```

响应列出 node 名称、transport address，以及每组 shard 的 `state/primary/node/relocating_node/shard/index`，用于确认请求会落到哪些副本。

> [!info] 原文勘误
> 语料示例 body `{"query": "match_all": {}}` 不是合法 JSON；检查 shard 路由本身不需要该 body。

##### 9.4.3 `timeout`

协调节点最多等待指定时长，然后返回已收集的部分结果。必须检查：

```json
{
  "timed_out": true,
  "_shards": {
    "total": 5,
    "successful": 4,
    "failed": 1
  }
}
```

单个慢 shard 会拖慢整体；超时返回部分结果，不代表后台执行被取消。

##### 9.4.4 `routing`

索引时用自定义 routing 共置文档，搜索时传一个或多个 routing，只访问相应 shard：

```bash
curl -XGET 'localhost:9200/_search?routing=user_1,user2'
```

##### 9.4.5 `search_type`

| 类型 | 语料版本流程 | 返回特点 |
|---|---|---|
| `query_then_fetch` | 全 shard 查 ID/排序值，再取最终文档 | 默认；最多返回 `size` 条 |
| `query_and_fetch` | 各 shard 直接查询并取文档 | 快而简单；最多 `size × shard数` |
| `dfs_query_and_fetch` | 先做分布式词频，再 query_and_fetch | 评分更精确，多一阶段 |
| `dfs_query_then_fetch` | 先做分布式词频，再 query_then_fetch | 评分更精确，多一阶段 |
| `count` | 只返回匹配数量 | 不取正文 |
| `scan` | 禁用排序并配合 scroll | 用于大量结果 |

```bash
curl -XGET 'localhost:9200/library/book/_search?search_type=query_and_fetch'
```

> [!warning] 历史搜索类型
> 上表按语料版本记录内部选择；迁移到其他版本时必须重新核对可用 `search_type` 与大结果集读取接口。

##### 9.4.6 扫描和滚屏

Scroll 在初次搜索时建立一致视图：之后的索引修改不进入该视图，旧段会为滚动上下文保留。历史 scan 模式禁用全局排序以低成本遍历：

```json
GET /old_index/_search?search_type=scan&scroll=1m
{
  "query": { "match_all": {}},
  "size": 1000
}
```

初始响应返回 `_scroll_id`；再取下一批：

```bash
curl -XGET 'localhost:9200/_search/scroll?scroll=1m' --data-binary '<previous-scroll-id>'
```

- 每次请求都重新声明 `scroll=1m`，只需覆盖处理当前批次所需时间。
- 每次必须使用**上一响应的新 `_scroll_id`**。
- scan 下 `size` 作用于每个主分片，每批最多约 `size × number_of_primary_shards`。
- 返回空 hits 时遍历结束。

> [!question] 本章自测
> query phase 为什么每个 shard 都保留 `from+size`，而 fetch phase 只取最终 `size`？这如何解释深分页的资源放大？

### 第 11 章 结构化搜索

> [!abstract] 本章主线
> **结构化搜索**处理数字、日期、布尔和确切字符串，答案是“包含/排除”而非相关程度。高性能来自未分析的精确 term、可复用 bitset、选择性高的过滤条件先执行，以及避免对高基数字符串做范围展开。

#### 11.1 查找准确值

##### 11.1.1 用数字 `term` 过滤器

导入测试商品：

```text
POST /my_store/products/_bulk
{ "index": { "_id": 1 }}
{ "price": 10, "productID": "XHDK-A-1293-#fJ3" }
{ "index": { "_id": 2 }}
{ "price": 20, "productID": "KDKE-B-9947-#kL5" }
{ "index": { "_id": 3 }}
{ "price": 30, "productID": "JODL-X-1937-#pV7" }
{ "index": { "_id": 4 }}
{ "price": 30, "productID": "QQPX-R-3956-#aD8" }
```

SQL `WHERE price=20` 的历史 DSL：

```json
GET /my_store/products/_search
{
  "query": {
    "filtered": {
      "query": { "match_all": {}},
      "filter": { "term": { "price": 20 }}
    }
  }
}
```

只返回文档 2。过滤不评分，示例 `_score=1.0` 来自 `match_all`。

##### 11.1.2 用文本 `term` 过滤器

直接查询完整产品 ID 却无结果：

```json
{ "term": { "productID": "XHDK-A-1293-#fJ3" }}
```

分析器实际产生 `xhdk`、`a`、`1293`、`fj3`：大小写被归一，连字符和 `#` 消失，因此倒排索引中不存在完整原值。先验证：

```bash
curl -XGET 'localhost:9200/my_store/_analyze?field=productID' -d 'XHDK-A-1293-#fJ3'
```

确切 ID 应映射为不分析：

```bash
curl -XDELETE 'localhost:9200/my_store'
curl -XPUT 'localhost:9200/my_store' -d '
{
  "mappings": {
    "products": {
      "properties": {
        "productID": {
          "type": "string",
          "index": "not_analyzed"
        }
      }
    }
  }
}'
```

既有字段 mapping 不能原地改，需重建索引并重新导入。

##### 11.1.3 内部过滤操作

1. 在倒排索引定位 term 并得到 DocIDs。
2. 构造匹配 bitset，例如 4 个文档仅第 1 个命中：`[1,0,0,0]`。
3. 缓存 bitset，后续相同过滤直接复用。
4. filtered 查询先用 bitset 排除不匹配文档，再对剩余候选评分。

> [!note] 精确字段的前提
> `term` 不会替你分析查询字符串；mapping 错误时，不是换一个 term 写法就能补救，而是要让索引 term 与业务“完整值”一致。

#### 11.2 组合过滤

##### 11.2.1 布尔过滤器

SQL 目标：`(price=20 OR productID='XHDK...') AND price!=30`。

```json
{
  "query": {
    "filtered": {
      "filter": {
        "bool": {
          "should": [
            { "term": { "price": 20 }},
            { "term": { "productID": "XHDK-A-1293-#fJ3" }}
          ],
          "must_not": {
            "term": { "price": 30 }
          }
        }
      }
    }
  }
}
```

`must=AND`、`must_not=NOT`、`should=OR`；每部分可放一个或多个 filter。

##### 11.2.2 嵌套布尔过滤器

表达 `productID=KDKE... OR (productID=JODL... AND price=30)`：

```json
{
  "bool": {
    "should": [
      { "term": { "productID": "KDKE-B-9947-#kL5" }},
      {
        "bool": {
          "must": [
            { "term": { "productID": "JODL-X-1937-#pV7" }},
            { "term": { "price": 30 }}
          ]
        }
      }
    ]
  }
}
```

#### 11.3 查询多个准确值

```json
{
  "query": {
    "filtered": {
      "filter": {
        "terms": { "price": [20, 30] }
      }
    }
  }
}
```

##### 11.3.1 “包含”而不是“整个字段相等”

`{"term":{"tags":"search"}}` 同时匹配：

```json
{ "tags": ["search"] }
{ "tags": ["search", "open_source"] }
```

因为倒排索引只记录 `search -> Doc 1,2`，不知道它是否是文档唯一 tag。term/terms 的语义是字段**包含 term**。

##### 11.3.2 完全匹配集合

增加元素计数字段：

```json
{ "tags": ["search"], "tag_count": 1 }
{ "tags": ["search", "open_source"], "tag_count": 2 }
```

```json
{
  "bool": {
    "must": [
      { "term": { "tags": "search" }},
      { "term": { "tag_count": 1 }}
    ]
  }
}
```

只有同时包含 `search` 且标签总数为 1 的文档命中。

#### 11.4 范围

##### 11.4.1 数字范围

```json
{
  "range": {
    "price": { "gte": 20, "lt": 40 }
  }
}
```

`gt/lt/gte/lte` 分别是 `>/< /≥/≤`。

##### 11.4.2 日期范围与日期数学

```json
{
  "range": {
    "timestamp": {
      "gt": "now-1h"
    }
  }
}
```

固定日期后用 `||` 追加数学表达式：

```json
{
  "range": {
    "timestamp": {
      "gt": "2014-01-01 00:00:00",
      "lt": "2014-01-01 00:00:00||+1M"
    }
  }
}
```

##### 11.4.3 字符串范围

字符串按倒排 term 的字典序比较，例如 `5, 50, 6, B, C, a, ab, abb, abc, b`：

```json
{
  "range": {
    "title": { "gte": "a", "lt": "b" }
  }
}
```

> [!warning] 高基数字符串范围很慢
> Elasticsearch 需要枚举区间内多个 term；唯一 term 越多越慢。数字和日期有专门编码，范围查询更高效。

#### 11.5 处理 Null 值

`null`、`[]`、`[null]` 都不会产生倒排 term；只要数组仍有一个有效值，如 `["search",null]`，字段就算存在。

##### 11.5.1 `exists` 过滤器

```json
{
  "exists": { "field": "tags" }
}
```

等价于 SQL `IS NOT NULL` 的搜索意图，返回至少有一个已索引值的文档。

##### 11.5.2 `missing` 过滤器

```json
{
  "missing": { "field": "tags" }
}
```

返回没有可索引 `tags` 值的文档，是语料版本中 exists 的反义过滤器。

##### 11.5.3 什么时候 null 才表示 null

mapping 中可设 `null_value` 把显式 null 替换为占位值；字段完全缺失仍不进入倒排索引。占位必须与字段类型一致，且不能和正常业务值冲突。

##### 11.5.4 对象的 `exists/missing`

对象被扁平化：

```json
{
  "name.first": "John",
  "name.last": "Smith"
}
```

检查 `name` 是否存在，本质上是检查任一叶子字段：

```json
{
  "bool": {
    "should": [
      { "exists": { "field": "name.first" }},
      { "exists": { "field": "name.last" }}
    ]
  }
}
```

若 `first/last` 都空，`name` 就不存在于索引视角。

#### 11.6 关于缓存

Filter bitset 可跨请求复用并随新文档增量更新。相同 leaf filter 即使出现在不同组合位置，也可共享缓存，例如两个 bool 中相同的 `folder=inbox`。

##### 11.6.1 控制缓存

- 语料版本中 term 等直接查字段的 leaf filter 通常缓存；bool 等组合 filter 依靠快速位运算，通常不整体缓存。
- `now-1h` 每毫秒变化，缓存几乎无法复用，默认不缓存。
- `now/d` 按天取整，在当天内稳定，更适合缓存。
- 可用历史 `_cache` 覆盖默认行为。

```json
{
  "range": {
    "timestamp": { "gt": "2014-01-02 16:15:14" },
    "_cache": false
  }
}
```

##### 11.6.2 过滤顺序

选择性高且可缓存的 filter 放前面。若 A 匹配 1000 万文档、B 只匹配 100 个，应先 B 后 A。

把动态最近 1 小时拆成“可缓存粗过滤 + 动态精过滤”：

```json
{
  "bool": {
    "must": [
      { "range": { "timestamp": { "gt": "now-1h/d" }}},
      { "range": { "timestamp": { "gt": "now-1h" }}}
    ]
  }
}
```

第一个条件按天取整可复用，先排除昨夜之前数据；第二个只检查缩小后的候选。

#### 5.1 Apache Lucene 评分简介（原语料补充编号）

##### 5.1.1 当文档被匹配时

Lucene 返回命中并给出分数。得分越高，在**当前查询**中越相关；不同查询的分数标尺不同，通常不能横向比较。

影响因素：

1. 匹配 term 越罕见，分数越高。
2. 字段越短，同一 term 的影响通常越大。
3. 字段 boost 越高，贡献越大。

#### 5.2 Elasticsearch 的脚本功能（原语料补充编号）

脚本通用属性：`script` 是代码，`lang` 是语言（语料默认 MVEL），`params` 是参数。参数化脚本更清晰，也更利于缓存。

##### 5.2.1 脚本执行过程中可用的对象

- 搜索：`_doc`/`doc` 访问字段与分数，`_source` 访问原 JSON，`_fields` 访问字段。
- 更新：通过 `ctx._source` 修改当前文档。

##### 5.2.3 使用其他语言

语料给出的历史插件命令：

```bash
bin/plugin -install elasticsearch/elasticsearch-lang-javascript/2.0.0.RC1
```

脚本排序示意：

```json
{
  "sort": {
    "_script": {
      "script": "doc.tags.values.length > 0 ? doc.tags.values[0] : '\u9999'",
      "lang": "javascript",
      "type": "string",
      "order": "asc"
    }
  }
}
```

> [!warning] 历史插件与脚本安全
> 此插件安装方式和脚本语言来自旧版本，不能直接用于其他版本；脚本执行必须限制来源、权限与资源，绝不能拼接不可信输入。

##### 5.2.4 使用自定义脚本库

大型脚本可放 `config/scripts/text_sort.js`，请求用脚本名 `text_sort` 引用；扩展名决定语言。

##### 5.2.5 使用本地代码

原文给出 Java native script 的四步：

1. 实现 `NativeScriptFactory.newScript(Map<String,Object> params)`，返回脚本实例。
2. 脚本继承 `AbstractSearchScript` 并实现 `run()`，可调用 `source()/doc()/field()`。
3. 编译为 JAR 放入 Elasticsearch `lib`，在 `elasticsearch.yml` 注册完整工厂类名：

```yaml
script.native.native_sort.type: pl.solr.elasticsearch.example.scripts.HashCodeSortNativeScriptFactory
```

4. 重启后在 `_script` 排序中传 `script:native_sort`、`lang:native` 和字段参数。

#### 5.4 使用查询加权影响得分（原语料补充编号）

##### 5.4.1 加权

Boost 可施加在 query 或 field：前者表达某个查询子句更重要，后者表达某个文档字段更重要。

##### 5.4.2 为查询添加加权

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

`to` 权重 10、`from` 权重 5、`subject` 默认 1。多字段各自产生查询，分数由字段 term 频率、字段长度和 boost 共同决定。

##### 5.4.3 修改得分

`constant_score` 忽略命中细节，让全部命中文档得固定值；语料示例中两个 `available:false` 文档即使一个还命中 author，仍都是 1.0。

`function_score` 的执行链：先由 query/filter 找候选 → 每个 function 可带自身 filter → 按 `score_mode` 合并函数分 → 再按 `boost_mode` 与原查询分组合，并受 `max_boost/boost` 约束。

```json
{
  "query": {
    "function_score": {
      "query": { "match_all": {}},
      "functions": [
        { "filter": { "term": { "featured": true }}, "weight": 2 }
      ],
      "score_mode": "sum",
      "boost_mode": "multiply",
      "max_boost": 10
    }
  }
}
```

#### 5.5 索引时加权何时有意义（原语料补充编号）

索引期 boost 已提前计算，查询时开销低；但 `omit_norms=true` 时不能使用。

##### 5.5.1 在输入数据中定义字段加权

```json
{
  "title": "...",
  "author": {
    "_value": "...",
    "_boost": 10.0
  }
}
```

只提高当前文档 author 字段权重。

##### 5.5.2 在映射中定义加权

```json
{
  "mappings": {
    "book": {
      "properties": {
        "title": { "type": "string" },
        "author": { "type": "string", "boost": 10.0 }
      }
    }
  }
}
```

使所有文档的 author 字段统一加权。

#### 5.6 同义词（原语料补充编号）

##### 5.6.1 同义词过滤

```json
{
  "analysis": {
    "analyzer": {
      "synonym": {
        "tokenizer": "whitespace",
        "filter": ["synonym"]
      }
    },
    "filter": {
      "synonym": {
        "type": "synonym",
        "ignore_case": true,
        "synonyms": ["crime => criminality"]
      }
    }
  }
}
```

文件规则相对 `config` 目录：

```json
{
  "type": "synonym",
  "ignore_case": true,
  "synonyms_path": "synonyms.txt"
}
```

> [!info] 原文矛盾与勘误
> 文字说 `ignore_case=false` 可忽略大小写，但示例为 `true`；按字段语义应以 `true` 表示忽略大小写。语料还把 `synonyms_path` 写成过单数 `synonym_path`，此处统一为复数。

##### 5.6.2 定义同义词规则

显式映射：

```text
criminality => crime
abuse => punishment
star wars, wars => starwars
```

等价同义词使用逗号列表，如 `star, wars, star wars, starwars`。`expand=false` 时 `one,two,three` 归一到 `one`；`expand=true` 时每个左侧词都展开到全部等价词。

##### 5.6.3 查询或索引时的同义词扩展

索引期同义词变更后必须重新索引所有文档；查询期同义词只需更新查询分析链，运维更灵活，但会扩大每次查询。

> [!question] 本章自测
> 为什么 `term` 查询完整 `XHDK-A-1293-#fJ3` 会失败？如何用 mapping、`_analyze` 和重建索引定位并修复？

---

## 复习检查清单

> [!question] 自测（合上原文能答出来才算过关）
> 1. Index、type、document、field 与关系数据库概念如何类比，类比又在哪些地方失真？
> 2. `green/yellow/red` 分别说明 primary 与 replica 处于什么状态？
> 3. 为什么 primary shard 数创建后固定，而 replica 数可以在线调整？
> 4. `_index/_type/_id/_source/_version` 各自承担什么职责？
> 5. 创建、覆盖、局部更新、删除分别使用什么 API，成功与冲突如何判断？
> 6. mget 与 bulk 为什么只保证请求整体被接收，不保证每个子项都成功？
> 7. NDJSON 为什么要求每行和最后一行都以换行结束？
> 8. routing 公式是什么？自定义 routing 如何减少广播，又如何造成数据倾斜？
> 9. Lucene 段为什么不可变，段合并如何回收已删除文档？
> 10. 深分页时协调节点要处理多少候选文档，为什么代价随 shard 数放大？
> 11. 确切值与全文文本在分析、匹配、评分上的差异是什么？
> 12. character filter、tokenizer、token filter 的执行顺序和职责是什么？
> 13. `term`、`match`、`match_phrase`、`multi_match`、`range` 分别适用什么条件？
> 14. bool 的 `must/must_not/should/minimum_should_match` 如何组合业务逻辑？
> 15. `dis_max` 的最终分数如何由最高分与 `tie_breaker` 组成？
> 16. query context 与 filter context 在 `_score` 和缓存方面有何不同？
> 17. `null`、`[]`、`[null]` 在倒排索引中如何表现，`null_value` 解决什么问题？
> 18. Query Then Fetch 的两个阶段分别在网络上传输什么？
> 19. `preference` 如何减少相同排序值造成的结果震荡？
> 20. Scroll 为什么能避免深分页排序代价，它的一致视图又意味着什么？

## 相关笔记

- **Elasticsearch**
- [[Lucene]]
- [[ELK]]
- **倒排索引**
- **分片**
- **副本**
- **映射**
- **文本分析**
- **分词器**
- **Query DSL**
- **相关性评分**
- **BM25**
- **Doc Values**
- **聚合**
- **乐观并发控制**
- **深分页**
- **Scroll**

