---
title: "Lucene"
source: "32561f21118d6a78.txt; 577e8abadfafbe87.txt"
author: ""
tags:
  - 大数据与云原生
  - 全文检索/Lucene
  - 搜索引擎/索引
  - Solr
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 54762
---

# Lucene

> [!abstract] 全书主线
> 一句话定位：**[[Lucene]] 是一个基于 Java 的全文信息检索工具包**，**它不是一个完整的搜索应用程序**，而是**为你的应用程序提供索引和搜索功能**。
> 三条知识链：
> ① **索引链**：`Analyzer 分词 → Document/Field 封装 → IndexWriter 写入 → Directory（FS/RAM）落地 → segment 合并`。核心数据结构是**倒排索引**：`关键词 → 文章号[频率] + 出现位置`。
> ② **检索链**：`IndexSearcher + Term/Query → TopDocs/ScoreDoc → Document`。八种 Query（Term / Boolean / Range / Prefix / Fuzzy / Wildcard / Phrase / MultiPhrase）+ `QueryParser` 语法。
> ③ **工程链**：**数据源采集**（**Heritrix** 爬虫）→ **文档解析**（PDFBox / XPDF / POI / JACOB）→ **中文分词**（Standard / CJK / 庖丁 / IKAnalyzer）→ **服务化**（第 2 章 **Solr**）。

> [!tip] 复习建议
> 优先级：**第 9 节（倒排索引例子，全书灵魂）+ 第 7 节（核心类）+ 第 11 节（增删改索引）+ 第 14 节（八种 Query）+ 第 12 节（评分公式）> 第 17 节 QueryParser > 第 18/19 节分词 > 第 20-24 节文档处理与爬虫 > 第 2 章 Solr 配置**。
> 动手清单：① 手写一遍"两篇文章建倒排索引"的全过程；② 用 `StringField` vs `TextField` 各建一次索引，验证"为什么查 `key3 key4` 查不到"；③ 配一次 Solr 的 `copyField` 多域搜索。

## 目录概览

| 部分 | 覆盖编号 | 主题 |
|---|---|---|
| 第 1 章 Lucene概述 | 1 - 24 | 定位、优势、架构、核心包/类、倒排索引例子、索引建立与维护、评分、搜索、QueryParser、分词、PDF/Word 处理、Heritrix 爬虫 |
| 第 2 章 Solr | Solr 环境搭建 → Solr 搜索相关参数 | Solr 部署、SolrJ 建索引/搜索、`solrconfig.xml` / `schema.xml`、多域/动态域/IKAnalyzer、增删改、高亮/排序/过滤 |

> [!warning] 编号说明
> 语料为纯文本抽取，**无 `<<<PAGE n>>>` 页码标记**，故标题**只带章节编号、不带页码**。
> 语料编号本身**缺失 `11.6`、`23`**（分别从 `11.5` 跳到 `11.7`、从 `22` 跳到 `24`），**非本笔记折叠**，已在对应位置与文末「未纳入源文件」如实标注。

---

## 第一部分 第 1 章 Lucene概述

> [!abstract] 本部分主线
> **是什么（1-2）→ 怎么搭（3）→ 长什么样（4-8）→ 为什么这么设计（9-10）→ 怎么用（11-17）→ 中文怎么办（18-19）→ 数据从哪来（20-24）。**

### 1 Lucene是什么

> [!note] 核心定义（原文原话）
> **Lucene 是一个基于 Java 的全文信息检索的工具包，它不是一个完整的搜索应用程序，而是为你的应用程序提供索引和搜索功能。**

- 关键词：**工具包（library）**，**不是完整应用**。要变成可对外服务的搜索系统，需要自己包一层（第 2 章的 **Solr** 就是这么做的）。

### 2 Lucene优势

| # | 优势 |
|---|---|
| ① | **高效 - 信息检索** |
| ② | **成熟** |
| ③ | **开源** |

### 3 环境搭建

**复制相关 jar 包**：

| jar | 用途 |
|---|---|
| **`contrib/highligter/lucene-highlighter-2.4.1.jar`** | **处理高亮** |
| **`contrib/analyzers/lucene-analyzers-2.4.1.jar`** | **分词相关** |
| **`lucene-core.jar`** | 核心 |

> [!note] 版本提示
> 此处 jar 版本为 **2.4.1**；后文代码示例使用 **Lucene 3.6.x** 与 **Lucene 4.6.x**（`Version.LUCENE_46`、`lucene-core-4.6.1.jar`、`lucene-analyzers-common-4.6.1.jar`）。
> **index/delete/update 的 API 在 3.6 与 4.6 之间发生了破坏性变化**（如 `IndexReader` 删除被移除、`Field` 构造器被 `StringField`/`TextField` 取代），复习时务必分清版本。

> [!warning] 原文笔误
> 路径 **`contrib/highligter/`** 应为 **`contrib/highlighter/`**。

### 4 系统架构

| # | 架构特点 |
|---|---|
| ① | **灵活的接口函数** |
| ② | **分块索引和批量索引** |
| ③ | **数据源灵活多样**（**数据源可以是 web、数据库、文件系统、手工输入等**） |
| ④ | **索引字段可以定制** |
| ⑤ | **索引文件与平台无关** |
| ⑥ | **面向对象的系统架构** |

> [!note] 与第 24 节的呼应
> ③「数据源灵活多样」正是第 20-24 节要解决的问题：**Lucene 只认文本**，web/PDF/Word 都要先被解析成字符串才能进索引。

### 5 搜索索引与检索过程

- **Lucene 在先前建立的索引之上进行搜索。**

> [!note] 记忆锚点
> **先有索引，后有搜索**——Lucene 不能对原始文档直接查询。这是"全文检索"与"数据库 LIKE 扫描"最根本的分野（见第 10 节）。

### 6 核心包

| 包 | 职责 |
|---|---|
| **`org.apache.lucene.analysis`** | **语言分析器；主要用于分词** |
| **`org.apache.lucene.document`** | **索引存储的文档管理** |
| **`org.apache.lucene.index`** | **索引管理：增加、修改、删除索引等** |
| **`org.apache.lucene.queryParser`** | **查询分析器：实现查询关键词的运算** |
| **`org.apache.lucene.search`** | **检索管理：根据查询条件，检索到结果** |
| **`org.apache.lucene.store`** | **数据存储管理：主要包括底层的一些 I/O 操作** |
| **`org.apache.lucene.util`** | **包括一些公共的使用类** |

> [!tip] 七个包对应七件事
> **analysis（分词）→ document（装文档）→ index（写索引）→ store（落盘）→ queryParser（解析查询串）→ search（执行检索）→ util（工具）。**
> 写任何一段 Lucene 代码，都要从这七个包里取类。

### 7 Lucene的核心类

#### 7.1 索引相关核心类

| 类 | 说明 |
|---|---|
| **`IndexWriter`** | **建立索引的核心组件**。使用 IndexWriter 可以**新建一个索引并将对象文件逐一添加到索引当中**，但**不可以执行读取和搜索操作** |
| **`Directory`** | **代表一个 Lucene 索引项的位置**。这是**抽象类**，具体实现有 **`FSDirectory` 和 `RAMDirectory`**：**前者将索引写入硬盘**（对应于真实的文件系统路径），**后者则将索引写入内存**，**相比于前者效率高但可用空间小** |
| **`Analyzer`** | **对文本内容进行分析的抽象类**，具体实现中有**停用词切除、词干分析、大小写切换**等功能 |
| **`Document`** | **可以视作文本经过处理后所对应的对象**，**由多个字段组成**，如**路径、标题、摘要、修改日期**等等 |
| **`Field`** | **字段，对应于文本的某一部分数据**，**便于检索时根据结果提取** |

**停用词（Stop Words）**：**太常用但没有检索价值的词，比如 `"a"`、`"the"`。搜索引擎碰到这些词都会过滤掉。因为为节省空间，应尽量避免使用这类词。**

**Field 的类型由 `Index` 和 `Store` 两个类的常量值交叉组合决定**：

| 组合 | 语义 |
|---|---|
| **`Index(NO)/Store(YES)`** | **存储，但是不建立索引，当然也就不分析。这样的字段无法用于搜索，但是可以出现在搜索结果中** |
| **`Index(NO)/Store(NO)`** | **无意义。引发异常** |
| **`Index(NO)/Store(Compress)`** | **基本等同于 YES，但是外加了压缩**。**对于较长的文本和二进制字段，应该使用** |
| **`Index(ANALYZED)/Store(YES)`** | **分析、索引、存储** |
| **`Index(ANALYZED)/Store(NO)`** | **分析、索引、不存储** |
| **`Index(ANALYZED)/Store(Compress)`** | **分析、索引、压缩存储** |
| **`Index(NOT_ANALYZED)/Store(YES)`** | **不分析，但是索引，存储** |
| **`Index(NOT_ANALYZED)/Store(NO)`** | **不分析，直接索引，不存储** |
| **`Index(NOT_ANALYZED)/Store(Compress)`** | **不分析，直接索引，压缩存储** |

> [!warning] 易错点（高频）
> ① **`Index(NO)` 的字段检索不到**——第 14 节代码注释明确写了：如果某列建索引时用 `Field.Index.NO`，则检索不到结果。
> ② **`Index(NO)/Store(NO)` 会抛异常**，这不是"什么都不做"而是一种非法组合。
> ③ 表中**缺少 `Index(ANALYZED)/Store(YES)` 之外的"只存储不索引"用途说明**：`Store(YES)+Index(NO)` 是"我要在结果里显示这个值，但不想让它可被搜到"（如 id、路径）。

#### 7.2 检索相关核心类

| 类 | 说明 |
|---|---|
| **`IndexSearcher`** | **检索操作的核心组件**，**用于对 IndexWriter 创建的索引执行、只读的检索操作**；**工作模式为接收 Query 对象而返回 Hits 对象** |
| **`Term`** | **检索的基本单元**，**标示检索的字段名称和检索对象的值**，如 `Term("title", "lucene")`，**即表示在 title 字段中搜寻关键词 lucene** |
| **`Query`** | **表示查询的抽象类，由相应的 Term 来标识** |
| **`TermQuery`** | **最基本的查询类型**，**用于匹配含有指定值字段的文档** |
| **`Hits`** | **用来装载搜索结果文档队列指针的容器** |

> [!note] 版本演进（必背）
> **3.6 时代用 `Hits`；4.x 时代改为 `TopDocs` + `ScoreDoc[]`**（第 14 节里 4.6 代码全部是 `TopDocs topDocs = is.search(query, 10); ScoreDoc[] scoreDoc = topDocs.scoreDocs;`）。
> 另有 **`TopDocCollector`** 作为收集器写法（第 17 节）：`new TopDocCollector(100)` → `collector.topDocs().scoreDocs`。

### 8 Lucene与数据库的类比

| 类别 | 数据库 | **Lucene** |
|---|---|---|
| **概念** | 列 / 字段 | **`Field`** |
| | 行 / 记录 | **`Document`** |
| | 查询（SELECT） | **`Searcher`** |
| **操作** | 添加（INSERT） | **`IndexWriter.addDocument`** |
| | 删除（DELETE） | **`IndexReader.delete`** |
| | 修改（UPDATE） | **不支持（可删除后重新添加）** |

> [!warning] 核心差异：没有 UPDATE
> **Lucene 不支持修改，只能"删除后重新添加"。** 第 11.4 节的更新示例正是这么做的——先 `reader.deleteDocuments(...)`，再用 `IndexWriter` 追加新文档。
> 4.6 提供了 `iw.updateDocument(new Term("id","1"), doc)`，但**原文明确说"一般都使用 Lucene3.6.x 的方式，先删除后建立"**。

### 9 例子（倒排索引 —— 全书最重要的一节）

> [!abstract] 本节主线
> 用两篇英文短文，走完"**原始文本 → 分词 → 关键词 → 倒排索引 → 加频率与位置 → 压缩 → 查询**"的全过程。**必须能手推一遍。**

#### 9.1 原始文章

```text
文章1：Tom lives in Guangzhou,I live in Guangzhou too.
文章2：He once lived in Shanghai.
```

#### 9.2 分词前的五项处理措施

| # | 处理 | 说明 |
|---|---|---|
| a | **分词** | **先找出字符串中的所有单词**。**英文单词由于用空格分隔，比较好处理**；**中文单词间是连在一起的，需要特殊的分词处理** |
| b | **去停用词** | **文章中的 "in"、"once"、"too" 等词没有什么实际意义**，**中文中的 "的"、"是" 等字通常也无具体含义**，**这些不代表概念的词可以过滤掉** |
| c | **统一大小写** | **用户通常希望查 "He" 时能把含 "he"、"HE" 的文章也找出来**，所以所有单词需要统一大小写 |
| d | **词干还原** | **用户通常希望查 "live" 时能把含 "lives"、"lived" 的文章也找出来**，所以需要把 "lives"、"lived" 还原成 "live" |
| e | **过滤标点** | **文章中的标点符号通常不表示某种概念，也可以过滤掉** |

**在 Lucene 中由 `Analyzer` 类完成上述处理。处理后的关键词**：

```text
文章1的所有关键词为：[tom] [live] [guangzhou] [i] [live] [guangzhou]
文章2的所有关键词为：[he] [live] [shanghai]
（已过滤掉停用词）
```

> [!note] 观察
> `lives` → `live`、`lived` → `live`（词干）；`Tom` → `tom`（大小写）；`in`、`once`、`too` 被过滤（停用词）。
> 注意 **`i` 被保留**，而 `in` 被过滤——停用词表是针对具体词的。

#### 9.3 倒排索引

- 原始对应关系是：**"文章号" 对 "文章中所有关键词"**。
- **倒排索引把这个关系倒过来，变成："关键词" 对 "拥有该关键词的所有文章号"。**

| 关键词 | 文章号 |
|---|---|
| **guangzhou** | **1** |
| **he** | **2** |
| **i** | **1** |
| **live** | **1,2** |
| **shanghai** | **2** |
| **tom** | **1** |

#### 9.4 加上"出现频率"与"出现位置"

**位置的两种记法**：

| 记法 | 定义 | 优点 |
|---|---|---|
| **a) 字符位置** | **记录该词是文章中第几个字符** | **关键词亮显时定位快** |
| **b) 关键词位置** | **记录该词是文章中第几个关键词** | **节约索引空间、词组（phrase）查询快**；**Lucene 中记录的就是这种位置** |

**加上频率与位置后的索引结构**：

| 关键词 | 文章号[出现频率] | 出现位置 |
|---|---|---|
| **guangzhou** | **1[2]** | **3，6** |
| **he** | **2[1]** | **1** |
| **i** | **1[1]** | **4** |
| **live** | **1[2], 2[1]** | **2，5，2** |
| **shanghai** | **2[1]** | **3** |
| **tom** | **1[1]** | **1** |

> [!note] 关键解读：怎么读 "live → 1[2],2[1] → 位置 2,5,2"
> **必须结合文章号和出现频率来分析**：
> - 文章 1 中 `live` 出现了 **2 次** → 位置列表的前两个值 **"2,5"** 表示 live 在**文章 1** 中的两个位置；
> - 文章 2 中 `live` 出现了 **1 次** → 剩下的 **"2"** 表示 live 是**文章 2** 中第 2 个关键字。
>
> 即：**位置数组是按"文章号顺序 + 该文章内的频率个数"分段消费的**。

#### 9.5 索引的物理存储与压缩

- **关键字是按字符顺序排列的（Lucene 没有使用 B 树结构）**，因此 **Lucene 可以用二元搜索算法快速定位关键词**。
- 实现时 **Lucene 将上面三列分别作为三个文件保存**：

| 逻辑列 | 物理文件 | 内容 |
|---|---|---|
| 关键词 | **词典文件（Term Dictionary）** | 不仅保存每个关键词，**还保留了指向频率文件和位置文件的指针** |
| 文章号 + 频率 | **频率文件（frequencies）** | — |
| 出现位置 | **位置文件（positions）** | — |

**两种压缩技术（必背）**：

| 对象 | 压缩方式 | 例子 |
|---|---|---|
| **词典中的关键词** | **压缩为 `<前缀长度，后缀>`** | 当前词为"阿拉伯语"，上一个词为"阿拉伯"，那么"阿拉伯语"压缩为 **`<3，语>`** |
| **数字** | **只保存与上一个值的差值**（减小数字长度 → 减少字节数） | 当前文章号是 **16389**（不压缩要用 **3 个字节**保存），上一文章号是 **16382**，压缩后保存 **7**（**只用一个字节**） |

> [!note] 为什么能这样做
> 两条压缩都依赖"**关键词按字典序排列、文章号递增**"这个前提——有序才能用前缀和差值。这也解释了为什么 Lucene 不用 B 树：**有序数组 + 二分查找 + 前缀压缩**在只读/批量追加场景下更省空间、更快。

#### 9.6 为什么这样就快

**假设要查询单词 "live"**：

1. **Lucene 先对词典二元查找、找到该词**；
2. **通过指向频率文件的指针读出所有文章号**；
3. **然后返回结果**。

> [!note] 核心结论
> **词典通常非常小，因而整个过程的时间是毫秒级的。**
> 而**用普通的顺序匹配算法、不建索引**，就要**对所有文章的内容进行字符串匹配**——**当文章数目很大时，时间往往是无法忍受的**。

### 10 为什么要索引

#### 10.1 排序是核心

- **对于检索系统来说，排序就是核心操作。**

#### 10.2 全文检索 ≠ `LIKE "%keyword%"`

- **由于数据库索引不是为全文索引设计的**，因此**使用 `like "%keyword%"` 时，数据库索引是不起作用的**。
- **在使用 like 查询时，搜索过程又变成类似于一页页翻书的遍历过程**，所以**对于含有模糊查询的数据库服务来说，LIKE 对性能的危害是极大的**。
- **如果是需要对多个关键词进行模糊匹配**：`like "%keyword1%" and like "%keyword2%" ...`，**其效率也就可想而知了**。

> [!warning] 易错点：为什么 `LIKE '%x%'` 走不了索引
> B+ 树索引依赖**前缀匹配**。`'%keyword%'` 的**前缀是通配符**，无法定位起始位置 → **只能全表扫描**。
> 而 `LIKE 'keyword%'`（前缀确定）是可以走索引的——**两侧的 `%` 是关键差异**。

#### 10.3 反向索引机制

- 所以**建立一个高效检索系统的关键是建立一个类似于科技索引一样的反向索引机制**：
  - **将数据源（比如多篇文章）排序顺序存储**；
  - **同时有另外一个排好序的关键词列表**，用于**存储「关键词 ==> 文章」映射关系**。
- 利用这样的映射关系索引：
  **`[关键词 ==> 出现关键词的文章编号，出现次数（甚至包括位置：起始偏移量，结束偏移量），出现频率]`**
- **检索过程就是把模糊查询变成多个可以利用索引的精确查询的逻辑组合的过程**，从而**大大提高了多关键词查询的效率**。
- 所以，**全文检索问题归结到最后是一个排序问题。**

#### 10.4 "非常不确定的问题"

- **由此可以看出模糊查询相对数据库的精确查询是一个非常不确定的问题**，**这也是大部分数据库对全文检索支持有限的原因**。
- **Lucene 最核心的特征是通过特殊的索引结构实现了传统数据库不擅长的全文索引机制**，**并提供了扩展接口，以方便针对不同应用的定制**。

> [!warning] 原文编号标注
> 第 10 节里出现了**两个"②"**（`②全文检索 ≠ like` 与 `②采用反向索引机制`），**第二个应为 ③**（否则与后面的 ③ 冲突）。此处按内容顺序理解为 ①②③④。

### 11 Lucene索引的建立

> [!abstract] 本节主线
> **segment 机制（为什么不维护单一索引文件）+ 建/删/恢复/改/合并/高亮 六段代码**（3.6.x 与 4.6.x 双版本对照）。

#### 11.0 索引文件的组织方式：segment

- **大部分的搜索（数据库）引擎都是用 B 树结构来维护索引，索引的更新会导致大量的 IO 操作**。
- **Lucene 在实现中对此稍微有所改进：不是维护一个索引文件，而是在扩展索引的时候不断创建新的索引文件，然后定期地把这些新的小索引文件合并到原先的大索引中**（**针对不同的更新策略，批次的大小可以调整**）。
- **这样在不影响检索效率的前提下，提高了索引的效率，减少 IO 频率**。

```text
Document
   ↓
   ↓
Lucene用Buffer | 其他程序占用 |
   ↓
   ↓ IndexWriter
  Index ----------> 实际过程
          segment1 ---|
          segment2 ---|-- 合并 ---> 大的 segment
          segment3 ---|
```

> [!note] 核心考点
> **Lucene 的索引 = 一组 segment（段），写时不断新增小段，后台合并成大段。**
> 这与第 13 节的 `setMergeFactor`、`optimize()`、`forceMerge(3)` 直接对应。

#### 11.1 建立索引

**Lucene 3.6.x**：

```java
public class TestIndex {
    public static void main(String[] args) throws IOException {
        String [] ids={"1","2","3"};
        String [] names={"zhangsan","lisi","wangwu"};
        String [] addresses={"shanghai","beijing","guangzhou"};
        Analyzer analyzer=new StandardAnalyzer();
        String indexDir="d:/luceneindex";
        Directory dir=FSDirectory.getDirectory(indexDir);

        // true 表示创建或覆盖当前索引；false 表示对当前索引进行追加
        // Default value is 128，写入的 Term 最大长度
        IndexWriter writer=new IndexWriter(dir,analyzer,true,IndexWriter.MaxFieldLength.LIMITED);
        for(int i=0;i<ids.length;i++){
            // 类似关系数据库中的记录，往索引中写入需要先写入记录，因此先声明该对象
            Document document=new Document();
            /*
                Field 的构造器：public Field(String name, String value, Store store, Index index)
                参数含义：名字、值、存储的声明、索引的相关设置
            */
            document.add(new Field("id",ids[i],Field.Store.YES,Field.Index.ANALYZED));
            document.add(new Field("name",names[i],Field.Store.YES,Field.Index.NO));
            document.add(new Field("address",addresses[i],Field.Store.YES,Field.Index.ANALYZED));
            writer.addDocument(document);
        }
        writer.optimize();
        writer.close();
    }
}
```

| 关键点 | 说明 |
|---|---|
| `new IndexWriter(dir, analyzer, true, MaxFieldLength.LIMITED)` | **第 3 个参数 `true` 表示创建或覆盖；`false` 表示追加** |
| **`MaxFieldLength.LIMITED`** | **Default value is 128**，即**写入的 Term 最大长度** |
| `name` 字段用的是 `Field.Index.NO` | → **该字段不可被搜索**（埋下第 14 节的坑） |
| `writer.optimize()` | **合并索引段** |

**Lucene 4.6.x**：

```java
/*
    使用 Luke 查看建立的索引物理文件
*/
public static void indexDemo(String indexPath) {
    try {
        Directory dir = FSDirectory.open(new File(indexPath));
        // Analyzer 在 lucene-core-4.6.1.jar 中，StandardAnalyzer 在 lucene-analyzers-common-4.6.1.jar 中
        Analyzer analyzer = new StandardAnalyzer(Version.LUCENE_46);
        IndexWriterConfig config = new IndexWriterConfig(Version.LUCENE_46, analyzer);
        IndexWriter iw = new IndexWriter(dir, config);
        Document doc = new Document();
        IndexableField idField = new IntField("id", 1, Field.Store.YES);
        /*
         * StringField 不分词，放在索引中是完整的值，如 key1 key2
         * 因此，查询的时候只能传入 key key2 查询到结果
         */
        IndexableField titleField = new StringField("title", "key1 key2", Field.Store.YES);
        /*
         * TextField 是分词的，放在索引中分词后的结果，但没有完整的值
         * 因此，查询的时候只能传入 key3 或 key4 才能查询到结果，查 key3 key4 是没结果的
         */
        IndexableField contentField = new TextField("content", "key3 key4", Field.Store.YES);
        doc.add(idField);
        doc.add(titleField);
        doc.add(contentField);
        iw.addDocument(doc);
        iw.commit();
        iw.close();
    } catch(Exception ex) {
        ex.printStackTrace();
    }
}
```

> [!warning] 高频考点：`StringField` vs `TextField`（4.x，必背）
> | 类型 | 是否分词 | 索引里存的是什么 | 查询时的正确姿势 |
> |---|---|---|---|
> | **`StringField`** | **不分词** | **完整值，如 `key1 key2`** | **必须传完整值 `key1 key2` 才能命中** |
> | **`TextField`** | **分词** | **分词后的结果（key3、key4），没有完整值** | **只能传 `key3` 或 `key4`；传 `key3 key4` 查不到** |
>
> 这解释了第 14 节 4.6 代码里 `new TermQuery(new Term("content", "key3 key4"))` 的行为——**"content" 是 TextField，所以按完整字符串去查是查不到的**。

> [!tip] 工具
> **Luke** —— 用来**查看建立的索引物理文件**（词典/频率/位置文件的实际内容）。调试索引结构必备。

#### 11.2 删除索引

**Lucene 3.6.x（用 `IndexReader` 删除）**：

```java
public static void main(String[] args) throws IOException {
    String indexDir="d:/luceneindex";
    Directory dir=FSDirectory.getDirectory(indexDir);
    IndexReader reader=IndexReader.open(dir);
    // 返回下一个可用的内部 Document 号，根据前面的例子，返回 3
    System.out.println(reader.maxDoc());
    System.out.println(reader.deleteDocuments(new Term("id","2")));
    // 后者返回索引中的 Document 的数目，返回 1
    System.out.println(reader.numDocs());
    // 返回 3
    System.out.println(reader.maxDoc());
    reader.close();
    dir.close();
}
```

> [!note] 高频考点：`maxDoc()` vs `numDocs()`
> | 方法 | 含义 | 删除 1 条后（原 3 条） |
> |---|---|---|
> | **`maxDoc()`** | **返回下一个可用的内部 Document 号** | **仍返回 3**（**删除不会立即回收内部编号**） |
> | **`numDocs()`** | **返回索引中 Document 的数目** | **返回 2**（此处原文写"返回 1"，见下方矛盾标注） |

> [!warning] 原文矛盾标注（显式）
> 原文注释写「**后者返回索引中的 Document 的数目，返回 1**」。
> 但前置条件是：前面例子建了 **3 条**（`ids={"1","2","3"}`），此处只删除 `id="2"` **一条** → **剩余应为 2，不是 1**。
> 若原文场景中此前已删除过一条（剩 2 条），删后才是 1。**此处无法确定，按注释原样保留并标注为存疑**。

**Lucene 4.6.x**：

```java
// 去掉了 3.6.x 使用 IndexReader 删除索引的方法
public static void deleteIndex(String indexPath) {
    try {
        Directory dir = FSDirectory.open(new File(indexPath));
        // 删除时的分词器和建立索引时保持一致
        Analyzer analyzer = new StandardAnalyzer(Version.LUCENE_46);
        IndexWriterConfig config = new IndexWriterConfig(Version.LUCENE_46, analyzer);
        IndexWriter iw = new IndexWriter(dir, config);
        // 删除所有索引
        // iw.deleteAll();
        // 使用 where 条件删除
        iw.deleteDocuments(new Term("id","1"));
        iw.commit();
        iw.close();
    } catch (IOException e) {
        e.printStackTrace();
    }
}
```

> [!note] API 演进
> **4.6 删除索引统一由 `IndexWriter` 承担**（`deleteAll()` / `deleteDocuments(Term)`），**`IndexReader` 的删除方法被去掉**。
> 另：**删除时的分词器要和建立索引时保持一致**——否则同样的字符串被切成不同的 Term，删不掉。

#### 11.3 恢复删除（undelete）

```java
public static void main(String[] args) throws IOException {
    String indexDir="d:/luceneindex";
    // 读取之前的索引文件
    Directory dir=FSDirectory.getDirectory(indexDir);
    IndexReader reader=IndexReader.open(dir);
    System.out.println("before undelete:"+reader.numDocs());
    // 删除索引
    reader.deleteDocuments(new Term("id","1"));
    // 恢复删除
    reader.undeleteAll();
    System.out.println("after  undelete:"+reader.numDocs());
    reader.close();
    dir.close();
}
```

> [!note] 核心考点
> **`reader.undeleteAll()` 可以把"已删除但未真正清除"的文档恢复回来。**
> 这印证了 Lucene 的删除是**标记删除（软删除）**——文档仍在索引里，只是被打上删除标记，直到 segment 合并时才真正物理清除。
> **这也是 `maxDoc()` 不变、`numDocs()` 变小的原因。**

#### 11.4 更新索引

**Lucene 3.6.x（先删后加 —— 推荐做法）**：

```java
public static void main(String[] args) throws IOException {
    Analyzer analyzer=new StandardAnalyzer();
    String indexDir="d:/luceneindex";
    Directory dir=FSDirectory.getDirectory(indexDir);
    IndexReader reader=IndexReader.open(dir);
    System.out.println("before delete : "+reader.numDocs());
    // 先删除一个 document
    reader.deleteDocuments(new Term("id","2"));
    System.out.println("after delete : "+reader.numDocs());
    reader.close();
    /*
        设置 true 表示现在建立索引是重新创建，false 表示在原先索引上追加处理
        如果之前索引的 reader.numDocs() 返回 3，那么
        如果参数是 true，则返回值为 3 2 1，表示将之前的索引完全覆盖掉，重新建立一个索引
        如果参数是 false，则返回值为 3 2 3，表示追加，即通过这种方式变相实现 update 操作
    */
    IndexWriter writer=new IndexWriter(dir,analyzer,true,IndexWriter.MaxFieldLength.LIMITED);
    Document document=new Document();
    Field field1=new Field("id","2",Field.Store.YES,Field.Index.ANALYZED);
    field1.setBoost(1.5f);
    document.add(field1);
    document.add(new Field("name","Tom",Field.Store.YES,Field.Index.NO));
    document.add(new Field("address","tianjin",Field.Store.YES,Field.Index.ANALYZED));
    // document.setBoost(1.5f);  // 比较重要
    document.setBoost(0.5f);     // 不重要
    writer.addDocument(document);
    writer.close();
    reader=IndexReader.open(dir);
    System.out.println("after add : "+reader.numDocs());
    reader.close();
    dir.close();
}
```

> [!note] 核心考点：`IndexWriter` 第三个参数的三种结果（必背）
> | 前提 | 参数 | `numDocs()` 变化 | 语义 |
> |---|---|---|---|
> | 原有 3 条 | **`true`** | **3 → 2 → 1** | **完全覆盖，重新建立索引**（删除的也一起没了） |
> | 原有 3 条 | **`false`** | **3 → 2 → 3** | **追加**，**变相实现 update** |
>
> **要做"更新"，必须传 `false`**；传 `true` 会把整个索引清空重建。

**Lucene 4.6.x**：

```java
// 一般都使用 Lucene3.6.x 的方式，先删除后建立
public static void updateIndex(String indexPath) {
    try {
        Directory dir = FSDirectory.open(new File(indexPath));
        // 删除时的分词器和建立索引时保持一致
        Analyzer analyzer = new StandardAnalyzer(Version.LUCENE_46);
        IndexWriterConfig config = new IndexWriterConfig(Version.LUCENE_46, analyzer);
        IndexWriter iw = new IndexWriter(dir, config);
        Document doc = new Document();
        IndexableField field = new IntField("id", 100, Field.Store.YES);
        doc.add(field);
        iw.updateDocument(new Term("id","1"), doc);
        iw.commit();
        iw.close();
    } catch (IOException e) {
        e.printStackTrace();
    }
}
```

> [!note] 注意
> 4.6 虽然提供了 **`iw.updateDocument(new Term("id","1"), doc)`**，但**原文明确说"一般都使用 Lucene3.6.x 的方式，先删除后建立"**。
> 语义上 `updateDocument` 也是「**删除匹配 Term 的文档 + 加入新文档**」，与 3.6 的手写版等价。

#### 11.5 强制合并

- **当不停地建立索引文件时，索引物理文件会不停建立导致过多，此时可以强制合并物理文件**。

```java
// 在创建索引文件时加入：
...
iw.forceMerge(3);   // 表示合并为 3 段物理文件
iw.commit();
iw.close();
```

> [!note] 与 3.6 的对照
> **3.6 用 `writer.optimize()`**；**4.6 用 `iw.forceMerge(3)`**（**参数 = 合并后的段数**）。

#### 11.7 高亮

> [!warning] 未纳入说明
> 语料中**从 `11.5 强制合并` 直接跳到 `11.7 高亮`，`11.6` 缺失**。此处按原文编号放置，**未补写内容**。

**Lucene 3.6.x**：

```java
public static void main(String[] args) throws Exception {
    Searcher searcher = new IndexSearcher("D:\\luceneIndex");
    PaodingAnalyzer analyzer = new PaodingAnalyzer();
    String field = "contents";
    String queryStr = "鸡蛋";
    QueryParser parser = new QueryParser(field, analyzer);
    Query query = parser.parse(queryStr);
    TopDocCollector collector = new TopDocCollector(10);
    searcher.search(query, collector);
    ScoreDoc[] hits = collector.topDocs().scoreDocs;

    // <font color='blue'>和</font>表示检索到的关键词会放到这两个标签之内
    SimpleHTMLFormatter simpleHTMLFormatter = new SimpleHTMLFormatter("<font color='blue'>", "</font>");
    // 高亮显示设置
    Highlighter highlighter = new Highlighter(simpleHTMLFormatter, new QueryScorer(query));
    // 200 是指定关键字字符串的 context 的长度，即关键词字符串周围 200 单词，可以自己设定，
    // 因为不可能返回整篇正文内容
    highlighter.setTextFragmenter(new SimpleFragmenter(200));
    Document doc = null;
    for (int i = 0; i < hits.length; i++) {
        System.out.println(hits[i].doc);
        System.out.println(hits[i].score);
        doc = searcher.doc(hits[i].doc);
        // 高亮出显示
        TokenStream tokenStream = new PaodingAnalyzer().tokenStream("contents", new StringReader(doc.get("contents")));
        System.out.println(highlighter.getBestFragment(tokenStream, doc.get("contents")));
        System.out.println("--------------------");
    }
}
```

**Lucene 4.6.x**：

```java
public static void hightlightSearchDemo(String indexPath) {
    try {
        Analyzer analyzer = new StandardAnalyzer(Version.LUCENE_46);
        Directory dir = FSDirectory.open(new File(indexPath));
        IndexReader reader = DirectoryReader.open(dir);
        IndexSearcher is = new IndexSearcher(reader);
        Query query = new TermQuery(new Term("content", "key3 key4"));

        String preTag="<font color=\"red\">";
        String postTag="</font>";
        Formatter formatter = new SimpleHTMLFormatter(preTag,postTag);
        Scorer scorer = new QueryScorer(query);
        Highlighter highlighter = new Highlighter(formatter, scorer);
        Fragmenter fragmenter = new SimpleFragmenter(200);
        // 200 是指定关键字字符串的 context 的长度，即关键词字符串周围 200 单词，
        // 可以自己设定，因为不可能返回整篇正文内容
        highlighter.setTextFragmenter(fragmenter);

        TopDocs topDocs = is.search(query, 10);
        ScoreDoc[] scoreDoc = topDocs.scoreDocs;
        for (ScoreDoc sd: scoreDoc) {
            int docId = sd.doc;
            Document doc = is.doc(docId);
            String highlightId = highlighter.getBestFragment(analyzer, "", doc.get("id"));
            // 由于查询 key3 key4，而 id 中没有这个字符串，因此返回 null。此时，原样输出才能显示它
            if (highlightId == null) {
                highlightId = doc.get("id");
            }
            String highlightTitle = highlighter.getBestFragment(analyzer, "", doc.get("title"));
            // 由于设置周围字符串是 200，但是 id 周围就没有 200 个字符，因此会返回 null。此时，原样输出才能显示它
            if (highlightTitle == null) {
                highlightTitle = doc.get("title");
            }
            String highlightContent = highlighter.getBestFragment(analyzer, "", doc.get("content"));
        }
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```

**高亮四件套（必背）**：

| 组件 | 类 | 作用 |
|---|---|---|
| **格式化器** | **`SimpleHTMLFormatter(preTag, postTag)`** | 命中词被包在这两个标签里（如 `<font color='red'>` … `</font>`） |
| **计分器** | **`QueryScorer(query)`** | 判断哪些词算"命中" |
| **切片器** | **`SimpleFragmenter(200)`** | **200 是关键词周围 context 的长度**（不可能返回整篇正文） |
| **执行器** | **`highlighter.getBestFragment(tokenStream, text)`** | 返回最佳片段 |

> [!warning] 易错点：`getBestFragment` 会返回 null
> 两种情况下返回 **null**：① **该字段里根本没有查询词**（如用 `key3 key4` 查 `id` 字段）；② **字段内容短于 fragment 长度**（如 `id` 周围不足 200 字符）。
> **必须判空并回退成原字段值**，否则页面上一片空白。这是 4.6 示例代码里反复强调的点。

### 12 Lucene下搜索的排名机制

**Lucene 下的排名是通过 `score` 实现的，它通过 `tf * idf * boost * lengthNorm` 计算得出**：

| 因子 | 含义 |
|---|---|
| **`tf`（term frequency）** | **是查询的词在文档中出现次数的平方根** |
| **`idf`（inverse document frequency）** | **表示反转文档频率** |
| **`boost`** | **重要程度，人为设置**。**对 field 和 document 同时设置** |
| **`lengthNorm`** | **由 field 的长度决定，越长文档的分值越低** |

$$\text{score} = tf \times idf \times boost \times lengthNorm$$

- **如果在实际应用中需要提高某个 document 的重要程度，可使用 `document.setBoost(float xx)`，默认为 `1.0`。越大重要程度越高。** 这样设置**就可以影响到搜索结果的排名**。
- **同理 `Field` 也有 `setBoost` 方法。**

```java
field1.setBoost(1.5f);      // 字段级权重
document.setBoost(0.5f);    // 文档级权重（0.5 = 不重要；1.5 = 重要；默认 1.0）
```

> [!warning] 易错点
> **`tf` 是"出现次数的平方根"，不是出现次数本身**——这是 Lucene 实际的经典公式（$\sqrt{tf}$）。
> **`lengthNorm` 与字段长度成反比**：**同样的词，出现在短字段里比出现在长字段里得分更高**。所以把标题和正文拆成两个字段，并给标题更高 `boost`，是常见的排序调优手段。

### 13 Lucene下文件数量的优化

| # | 方法 / 参数 | **默认值** | **描述** |
|---|---|---|---|
| 1 | **使用 `IndexWriter` 的 `optimize()` 方法** | — | **实现索引段的合并，从而优化文件数量** |
| 2 | **`setMaxBufferDocs`** | **16M** | **在内存中 Document 中数量达到一定数量后再向文件中写入，相当于缓冲区** |
| 3 | **`setMergeFactor`** | **10** | **控制 segment 合并的频率和大小** |
| 4 | **`setMaxMergeDocs`** | **`Integer.MAX_VALUE`** | **控制每一个 segment 中每一个 document 的个数** |

- **索引对应的位置可以指向文件（`FSDirectory`）或内存（`RAMDirectory`）。**
- **内存中建立索引：使用 `Directory dir = new RAMDirectory()`**

> [!note] 三个参数的记忆
> **`MaxBufferDocs` = 攒够多少再写盘（16M）**；**`MergeFactor` = 多久合并一次（10）**；**`MaxMergeDocs` = 单个段最多装多少文档（默认不限）**。
> 三者共同决定"**索引有多少个物理文件**"——文件越多，搜索时要打开的段越多，越慢。

### 14 搜索

> [!abstract] 本节主线
> **检索组件 → 最基本的 TermQuery → 八种 Query 逐个过（Boolean / Range / Prefix / Fuzzy / Wildcard / 组合 / Phrase / MultiPhrase）。**

#### 14.1 Lucene下常用于检索的组件

| 组件 | 说明 |
|---|---|
| **`IndexSearcher`** | **检索操作的核心组件**，**用于对 IndexWriter 创建的索引执行、只读的检索操作**；**工作模式为接收 Query 对象而返回 ScoreDoc 对象** |
| **`Term`** | **检索的基本单元**，**标示检索的字段名称和检索对象的值**，如 `Term("title", "lucene")`，**表示在 title 字段中搜寻关键词 lucene** |
| **`Query`** | **表示查询的抽象类，由相应的 Term 来标识** |
| **`TermQuery`** | **Query 的实现类。最基本的查询类型，用于匹配含有指定值字段的文档** |
| **`TopDocs`** | **保存查询结果的类** |
| **`ScoreDoc`（Hits）** | **用来装载搜索结果文档队列指针的数组容器** |

#### 14.2 搜索的最基本实现

**Lucene 3.6.x**：

```java
/*
    预先准备的数据是：
    4 个列，id、names、address、birthday
*/
public static void main(String[] args) throws IOException {
    Analyzer analyzer = new StandardAnalyzer();
    String indexDir = "d:/luceneindex";
    Directory dir = FSDirectory.getDirectory(indexDir);
    IndexSearcher searcher = new IndexSearcher(dir);
    /* 如果使用的列在创建索引时没有进行分词操作(Field.Index.NO)，即
       Field field1=new Field("id","2",Field.Store.YES,Field.Index.NO);
       则检索不到结果
    */
    Term term = new Term("address", "nanjing");
    TermQuery query = new TermQuery(term);
    /*
         searcher.search 方法的第二个参数，用来设置检索的范围
    */
    TopDocs topDocs = searcher.search(query, 10);
    ScoreDoc[] hits = topDocs.scoreDocs;
    for (int i = 0; i < hits.length; i++) {
        // hits[i].doc 相当于检索到的索引，再通过 searcher.doc 方法查找到索引对应的 Document
        Document doc = searcher.doc(hits[i].doc);
        // score 是每个 document 的打分的分值
        System.out.print(hits[i].score + " ");
        System.out.print(doc.get("id") + " ");
        System.out.print(doc.get("name") + " ");
        System.out.print(doc.get("address") + " ");
        System.out.println(doc.get("birthday") + " ");
    }
    searcher.close();
    dir.close();
}
```

**Lucene 4.6.x**：

```java
public static void searchDemo(String indexPath) {
    try {
        Directory dir = FSDirectory.open(new File(indexPath));
        IndexReader reader = DirectoryReader.open(dir);
        IndexSearcher is = new IndexSearcher(reader);
        Query query = new TermQuery(new Term("content", "key3 key4"));
        TopDocs topDocs = is.search(query, 10);

        int hits = topDocs.totalHits;
        System.out.println("hits: "+hits);
        ScoreDoc[] scoreDoc = topDocs.scoreDocs;
        for (ScoreDoc sd: scoreDoc) {
            int docId = sd.doc;
            Document doc = is.doc(docId);
            System.out.println(doc.get("id")+":"+doc.get("title")+":"+doc.get("content"));
        }
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```

> [!note] 三步走（必背）
> 1. **`new Term(字段名, 值)`** → 2. **`new TermQuery(term)`** → 3. **`searcher.search(query, n)` 得到 `TopDocs`**，再从 `scoreDocs` 里取 `doc` 内部编号，用 `searcher.doc(docId)` 反查 `Document`。
> **`hits[i].doc` 是 Lucene 的内部文档号，不是你写入的 `id` 字段值**——这层"二次查 Document"是 Lucene 的标准做法。
> **`search` 的第二个参数是"检索范围"（最多返回多少条）**。

> [!warning] 易错点：建索引时 `Field.Index.NO` 的字段查不到
> 原文注释明确：**如果使用的列在创建索引时没有进行分词操作（`Field.Index.NO`），则检索不到结果**。
> 而 11.1 的示例里 `name` 字段正是 `Field.Index.NO` ——**所以 `new Term("name", ...)` 会查不到**。这是最容易踩的坑。
> 另：**4.6 的 `new TermQuery(new Term("content","key3 key4"))` 也查不到**，因为 `content` 是 `TextField`（分词后没有完整值）。两个版本的坑不一样，但**根因相同：索引里根本没有这个 Term**。

#### 14.3 BooleanQuery

```java
public static void booleanQueryDemo() {
    try {
        Directory dir = FSDirectory.open(new File(path));
        IndexReader reader = DirectoryReader.open(dir);
        IndexSearcher is = new IndexSearcher(reader);
        Query query1 = new TermQuery(new Term("content", "天安门"));
        Query query2 = new TermQuery(new Term("content", "北平"));

        BooleanQuery query = new BooleanQuery();
        // MUST 表示必须查询，此时和 TermQuery 的方式一样
        // query.add(query1, BooleanClause.Occur.MUST);

        // 此时表示必须包含"天安门"且"北平"
        query.add(query1, BooleanClause.Occur.MUST);
        query.add(query2, BooleanClause.Occur.MUST);

        // 表示必须包含"天安门"或"北平"
        query.add(query1, BooleanClause.Occur.MUST);
        query.add(query2, BooleanClause.Occur.SHOULD);

        // 表示必须包含"天安门"且不包含"北平"
        query.add(query1, BooleanClause.Occur.MUST);
        query.add(query2, BooleanClause.Occur.MUST_NOT);

        TopDocs topDocs = is.search(query, 10);
        int hits = topDocs.totalHits;
        System.out.println("hits: "+hits);
        ScoreDoc[] scoreDoc = topDocs.scoreDocs;
        for (ScoreDoc sd: scoreDoc) {
            int docId = sd.doc;
            Document doc = is.doc(docId);
            System.out.println(doc.get("id"));
            System.out.println(doc.get("title"));
            System.out.println(doc.get("content"));
        }
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```

| `BooleanClause.Occur` | 语义 |
|---|---|
| **`MUST`** | **必须包含（与 / AND）** |
| **`SHOULD`** | **可以包含（或 / OR）** |
| **`MUST_NOT`** | **必须不包含（非 / NOT）** |

> [!warning] 原文表述需注意
> 注释写「`MUST` + `SHOULD` 表示**必须包含"天安门"或"北平"**」。
> 严格说，`MUST(天安门) + SHOULD(北平)` 的含义是 **"天安门" 必须出现，"北平" 出现则加分**——**不是纯粹的 OR**。
> 真正的 OR 应该是 **`SHOULD(天安门) + SHOULD(北平)`**。此处按原文保留，但复习时以标准语义为准。
> 另：示例代码把三组 `add` **顺序全写在一起**，实际运行只有最后一组生效——**应理解为三组互斥的示例，不是同时添加**。

#### 14.4 范围搜索（RangeQuery）

```java
public static void main(String[] args) throws IOException {
    Analyzer analyzer = new StandardAnalyzer();
    String indexDir = "d:/luceneindex";
    Directory dir = FSDirectory.getDirectory(indexDir);
    IndexSearcher searcher = new IndexSearcher(dir);
    ScoreDoc[] hits = null;
    Term beginTerm = new Term("birthday", "19820720");
    Term endTerm = new Term("birthday", "19830130");
    // 范围搜索的 Query
    RangeQuery query = new RangeQuery(beginTerm, endTerm, true);

    TopDocs topDocs = searcher.search(query, 2);
    hits = topDocs.scoreDocs;
    for (int i = 0; i < hits.length; i++) {
        Document doc = searcher.doc(hits[i].doc);
        System.out.print(doc.get("id") + " ");
        System.out.print(doc.get("name") + " ");
        System.out.print(doc.get("address") + " ");
        System.out.println(doc.get("birthday") + " ");
    }
    searcher.close();
    dir.close();
}
```

> [!note] 核心考点
> **`new RangeQuery(beginTerm, endTerm, true)`** —— **第三个参数表示是否包含边界（inclusive）**。
> 范围是**按字符串（字典序）比较**的，所以日期必须写成**等长的 `yyyyMMdd` 格式**（`19820720`、`19830130`）——写成 `1982-7-20` 会导致字典序错乱。

#### 14.5 前缀查询（PrefixQuery）

**Lucene 3.6.x**：

```java
Term term = new Term("name","zh");
// 不区分大小写，查询 name like 'zh%'、'Zh%'、'ZH%'、'zH%'
PrefixQuery query = new PrefixQuery(term);
TopDocs topDocs = searcher.search(query, 10);
```

**Lucene 4.6.x**：

```java
/*
    前缀不是指所在域(content)的第一个域，而是分词
*/
PrefixQuery query = new PrefixQuery(new Term("content", "天安门"));
TopDocs topDocs = is.search(query, 10);
```

> [!warning] 核心考点（4.6 注释）
> **"前缀"不是指该域内容的开头，而是指【分词后某个词的开头】。**
> 即 `PrefixQuery(new Term("content","天安门"))` 匹配的是"content 里存在以'天安门'开头的词"，**不是"content 字段的值以天安门开头"**。这再次印证了倒排索引是**面向 Term** 的。

#### 14.6 模糊查询（FuzzyQuery）

**Lucene 3.6.x**：

```java
Term term = new Term("name","zhangsan");
FuzzyQuery query = new FuzzyQuery(term);
TopDocs topDocs = searcher.search(query, 10);
```

> [!note] 模糊查询的本质
> **`FuzzyQuery` 基于编辑距离（Levenshtein）**匹配相似词——能查出拼写相近的词。
> 第 17.3 节用 `QueryParser` 的 `zhang~` 举例："**可以查出 zhangsan、zhangsun，表示模糊查询。效率影响大**"。
> **代价：需要遍历大量候选 Term，性能开销显著。**

#### 14.7 通配符查询（WildcardQuery）

**Lucene 3.6.x**：

```java
Term term = new Term("name","zhang*a??*");
WildcardQuery query = new WildcardQuery(term);
TopDocs topDocs = searcher.search(query, 10);
```

| 通配符 | 含义 |
|---|---|
| **`*`** | **匹配 0 个或多个字符** |
| **`?`** | **匹配 1 个字符** |

**Lucene 4.6.x**（含两条重要使用建议）：

```java
/*
    1、这种类型的 Query 可能非常慢，因为需要迭代很多次 Query。因此建议
       使用 * 开始的通配符，eg：*天安门
    2、这种写法不可取：天安门*北京*
       不支持在中间(天安门和北京中间)写 * 的写法
*/
WildcardQuery query = new WildcardQuery(new Term("content","天安门*"));
TopDocs topDocs = is.search(query, 10);
```

> [!warning] 易错点与矛盾标注
> ① **性能**：**WildcardQuery 可能非常慢，因为需要迭代很多次 Query**。
> ② **不支持中间通配符**：**`天安门*北京*` 这种写法不可取**（中间不能写 `*`）。
> ③ **原文自相矛盾**：注释第 1 条建议「**使用 `*` 开始的通配符，eg：`*天安门`**」，但**第 2 条又说中间不能写 `*`、示例代码用的是 `天安门*`（后缀通配）**。
> 实际上**以 `*` 开头的前缀通配是最慢的**（要扫全部 Term）。**此处按"示例优先"理解为应使用 `天安门*` 这类后缀通配**，同时如实标注原文建议与示例不一致。

#### 14.8 多个查询组合使用

```java
public static void main(String[] args) throws IOException {
    Analyzer analyzer=new StandardAnalyzer();
    String indexDir="d:/luceneindex";
    Directory dir=FSDirectory.getDirectory(indexDir);
    IndexSearcher searcher=new IndexSearcher(dir);
    ScoreDoc [] hits=null;
    Term aterm=new Term("address","nanjing");
    TermQuery aquery=new TermQuery(aterm);

    Term bterm=new Term("name","zhang*a??*");
    WildcardQuery bquery=new WildcardQuery(bterm);

    BooleanQuery query = new BooleanQuery();
    /*
        BooleanClause.Occur.MUST 表示查询时必须满足此条件，表示与的关系
        BooleanClause.Occur.SHOULD 表示或的关系
    */
    query.add(bquery, BooleanClause.Occur.MUST);
    query.add(aquery, BooleanClause.Occur.MUST);

    TopDocs topDocs=searcher.search(query, 10);
    // ...
}
```

> [!note] 核心考点
> **`BooleanQuery` 可以嵌套任意 `Query` 子类**（不只 `TermQuery`）——这是 Lucene 查询组合能力的根基：`TermQuery + WildcardQuery + RangeQuery …` 自由组合成树。
> 注意：**这里的 `aquery` 查的是 `address` 字段，而建索引时 `address` 是 `Field.Index.ANALYZED`（可查）；`name` 是 `Field.Index.NO`（不可查）**——所以这个组合示例里的 `bquery` 实际查不到东西。

#### 14.9 短语查询（PhraseQuery）

```java
public static void phraseQueryDemo() {
    try {
        Directory dir = FSDirectory.open(new File(path));
        IndexReader reader = DirectoryReader.open(dir);
        IndexSearcher is = new IndexSearcher(reader);
        PhraseQuery query = new PhraseQuery();
        // 这种方式和 TermQuery 一样
        // query.add(new Term("content", "天安门"));

        /*
         * 1、第二个参数表示该域(content)分词后，距离"天安门"3 个相对
         *    位置的分词必须为"北京"，才能查询出。
         * 2、对于 IKAnalyzer，在构造时如果不传入参数，表示 false，使用细粒度分词
         *    传入 true，表示智能分词。区别：
         *    eg：天安门在北京，明天凌晨要下大雪
         *    细粒度分词结果：天安门 天安 门 在 北京 明天 凌晨 要 下 大雪
         *    智能分词结果： 天安门 在 北京 明天 凌晨 要 下 大雪
         * 3、对于细粒度分词，天安门和北京的相对位置为 5-1=4
         *    对于智能分词，天安门和北京的相对位置为 3-1=2
         * 4、应用场合：表示两个短语离得比较近，比如产品属性
         */
        // query.add(new Term("content", "天安门"));
        // query.add(new Term("content", "北京"), 4);

        /*
         * 也是查询分词后的距离
         * 这个不是相对位置，而是"天安门"和"北京"之间相隔了几个词，
         * 如果写成大于相隔的词的个数，也可以。因此该方法表示在 <=
         * 而上面的方法表示精确到几个
         */
        query.add(new Term("content", "天安门"));
        query.add(new Term("content", "北京"));
        query.setSlop(2);

        TopDocs topDocs = is.search(query, 10);
        // ...
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```

**两种"距离"写法的区别（必背）**：

| 写法 | 语义 |
|---|---|
| **`query.add(new Term(...), 4)`**（第二参数 = position） | **精确到：目标词必须在相对位置 4 上**（精确位置） |
| **`query.setSlop(2)`** | **相隔不超过 2 个词**，**写成大于实际相隔个数也可以**，即 **`<=` 的语义** |

**分词粒度对相对位置的影响（高频考点）**：

```text
原句：天安门在北京，明天凌晨要下大雪

细粒度分词（IKAnalyzer 默认 / false）：天安门  天安  门  在  北京  明天  凌晨  要  下  大雪
    → 天安门(1) 与 北京(5) 的相对位置 = 5 - 1 = 4

智能分词（IKAnalyzer 传 true）：天安门  在  北京  明天  凌晨  要  下  大雪
    → 天安门(1) 与 北京(3) 的相对位置 = 3 - 1 = 2
```

> [!warning] 核心考点
> **同一个 `setSlop`/position 值，在不同分词粒度下结果完全不同**——因为**位置是按"分词后的第几个词"算的**（呼应第 9.4 节的"关键词位置"）。
> 换分词器 = 所有 PhraseQuery 的距离参数都要重新调。

#### 14.10 多短语查询（MultiPhraseQuery）

```java
public static void multiPhraseQueryDemo() {
    try {
        Directory dir = FSDirectory.open(new File(path));
        IndexReader reader = DirectoryReader.open(dir);
        IndexSearcher is = new IndexSearcher(reader);
        MultiPhraseQuery query = new MultiPhraseQuery();
        /*
         * 根据分词查询，是一种或的关系，即分词中有"天安门"或
         * "北京"的 content 会出现
         */
        Term term1 = new Term("content","天安门");
        Term term2 = new Term("content","北京");
        Term[] terms = {term1, term2};
        query.add(terms);

        TopDocs topDocs = is.search(query, 10);
        // ...
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```

> [!note] `PhraseQuery` vs `MultiPhraseQuery`
> | 类型 | 语义 |
> |---|---|
> | **`PhraseQuery`** | **多个 Term 按顺序、按距离同时出现**（**与**关系 + 位置约束） |
> | **`MultiPhraseQuery`** | **在同一位置上，任意一个 Term 出现即可**（**或**关系） |
>
> 原文对本例的描述就是"**或的关系**：分词中有 '天安门' **或** '北京' 的 content 会出现"。

> [!note] 八种 Query 速查
> | Query | 类 | 用途 | 性能 |
> |---|---|---|---|
> | 精确词 | **`TermQuery`** | 匹配含指定 Term 的文档 | 快（直接查词典） |
> | 组合 | **`BooleanQuery`** | MUST / SHOULD / MUST_NOT | 快 |
> | 范围 | **`RangeQuery`** | 起止 Term 区间 | 中 |
> | 前缀 | **`PrefixQuery`** | 某词以前缀开头 | 中 |
> | 模糊 | **`FuzzyQuery`** | 编辑距离相近 | **慢** |
> | 通配 | **`WildcardQuery`** | `*`、`?` | **很慢** |
> | 短语 | **`PhraseQuery`** | 多词按序且距离受限 | 中 |
> | 多短语 | **`MultiPhraseQuery`** | 同位置任选一词 | 中 |

### 15 分页处理

- **分页是从内存中选择出满足条件的记录。**

```java
public static void main(String[] args) throws IOException {
    Analyzer analyzer=new StandardAnalyzer();
    String indexDir="d:/luceneindex";
    Directory dir=FSDirectory.getDirectory(indexDir);
    IndexSearcher searcher=new IndexSearcher(dir);
    ScoreDoc [] hits=null;
    Term term=new Term("name","zhang*a??*");
    WildcardQuery query=new WildcardQuery(term);
    // 指定检索记录个数
    TopDocs topDocs=searcher.search(query, 126);
    // 每页显示的记录个数
    int eachPageNumber = 10;
    // 页码数
    int pageNumber = 3;
    hits=topDocs.scoreDocs;
    // 从 20 开始
    for(int i=(pageNumber-1)*eachPageNumber; i<pageNumber*eachPageNumber; i++){
        Document doc=searcher.doc(hits[i].doc);
        System.out.print(doc.get("id")+" ");
        System.out.print(doc.get("name")+" ");
        System.out.print(doc.get("address")+" ");
        System.out.println(doc.get("birthday")+" ");
    }
    searcher.close();
    dir.close();
}
```

**分页公式（必背）**：

$$\text{start} = (\text{pageNumber} - 1) \times \text{eachPageNumber},\quad \text{end} = \text{pageNumber} \times \text{eachPageNumber}$$

> [!warning] 易错点：先把前 N 条都查出来
> 要显示第 3 页（每页 10 条），**必须 `search(query, 126)` 先把至少 30 条命中的 ScoreDoc 全部取回内存**，再在数组上切 `[20, 30)`。
> **代价：页码越深，一次性取回的 ScoreDoc 越多，内存与时间开销越大。** 这是 Lucene 深分页的经典问题（后续版本才有 `searchAfter` / cursor 方案）。
> 另：**`hits` 数组长度可能不足 `eachPageNumber × pageNumber`**（总数不够），**循环前必须做边界检查**，否则数组越界 —— 原文示例代码**未做边界检查**，这是缺陷。

### 16 在内存中建立索引

- **使用 `Directory directory = new RAMDirectory()` 建立索引**，**在查询时当使用 `IndexSearcher` 建立查询对象时，传入 `RAMDirectory`**。

```java
Directory dir = new RAMDirectory();   // 内存索引：效率高、可用空间小
```

> [!note] `FSDirectory` vs `RAMDirectory`（呼应第 7.1 节）
> | 实现 | 位置 | 效率 | 容量 |
> |---|---|---|---|
> | **`FSDirectory`** | **硬盘（真实文件系统路径）** | 较低 | 大 |
> | **`RAMDirectory`** | **内存** | **高** | **小** |
>
> 适用：**临时索引、单元测试、小数据量高频检索**。生产用 `FSDirectory` + 第 13 节的段合并优化。

### 17 使用QueryParser

> [!abstract] 本节主线
> 手写 Query 对象太啰嗦 → 用 **`QueryParser` 把查询字符串解析成 Query**。三条语法：默认字段、`OR/AND/NOT`、范围 `[]`/`{}`、前缀 `*`、模糊 `~`。

#### 17.1 对短语进行搜索

**假设有一句话 `he resides in Beijing`，对 `resides in` 这个短语进行搜索**：

```java
public static void main(String[] args) throws IOException, ParseException {
    Analyzer analyzer=new StandardAnalyzer();
    String indexDir="d:/luceneindex";
    Directory dir=FSDirectory.getDirectory(indexDir);
    IndexSearcher searcher=new IndexSearcher(dir);
    ScoreDoc [] hits=null;
    // 第一个参数是默认的检索的属性，第二个参数是指定分词器
    QueryParser parser=new QueryParser("name",analyzer);
    /*
        ① 对 parse 方法传入查询关键词，当传入指定字段时如 xxx:，则不使用创建 QueryParser 时指定的 name 字段
        ② QueryParser 中的 OR
           Query query=parser.parse("wangwei yaoming");
           或
           Query query=parser.parse("wangwei or yaoming");
        ③ QueryParser 中的 AND
           Query query=parser.parse("wangwei AND yaoming");
        ④ QueryParser 中的 AND NOT
           Query query=parser.parse("wangwei AND NOT yaoming");
           或
           Query query=parser.parse("wangwei - yaoming");
        ⑤ QueryParser 中的前缀查询
           Query query=parser.parse("wangwei*");
    */
    Query query=parser.parse("address:resides in");

    TopDocCollector topdoc=new TopDocCollector(100);
    searcher.search(query, topdoc);
    // 通过 TopDocCollector 获取 ScoreDoc，运行结果与不使用 TopDocCollector 一致
    hits=topdoc.topDocs().scoreDocs;
    for(int i=0;i<hits.length;i++){
        Document doc=searcher.doc(hits[i].doc);
        System.out.print(hits[i].score+" ");
        System.out.print(doc.get("id")+" ");
        System.out.print(doc.get("name")+" ");
        System.out.print(doc.get("address")+" ");
        System.out.println(doc.get("birthday")+" ");
    }
    searcher.close();
    dir.close();
}
```

**QueryParser 语法速查（必背）**：

| 语法 | 示例 | 语义 |
|---|---|---|
| **指定字段** | **`address:resides in`** | **带 `xxx:` 前缀时，不使用 `QueryParser` 构造时指定的默认字段** |
| **OR（默认）** | **`wangwei yaoming`** 或 **`wangwei or yaoming`** | **或**（空格分隔默认就是 OR） |
| **AND** | **`wangwei AND yaoming`** | **与** |
| **AND NOT** | **`wangwei AND NOT yaoming`** 或 **`wangwei - yaoming`** | **与非** |
| **前缀** | **`wangwei*`** | **PrefixQuery** |

> [!note] 核心考点
> **`new QueryParser("name", analyzer)` 的第一个参数是"默认检索字段"**——当查询串里**没有 `xxx:` 前缀**时才用它。
> **`new TopDocCollector(100)`** 是另一种收集结果的方式，**运行结果与不使用 `TopDocCollector` 一致**（3.6 风格）。

#### 17.2 对范围进行搜索

```java
QueryParser parser=new QueryParser("name",analyzer);
/*
    [] 表示搜索的数据不在其中的区间
    {} 表示搜索的数据在其中的区间(但不包括区间边界)
*/
Query query=parser.parse("birthday:[19820720 TO 19840203]");
TopDocCollector topdoc=new TopDocCollector(100);
searcher.search(query, topdoc);
hits=topdoc.topDocs().scoreDocs;
```

> [!warning] 原文矛盾标注（重要）
> 原文注释写：**「`[]` 表示搜索的数据**不在**其中的区间；`{}` 表示搜索的数据**在**其中的区间（但不包括区间边界）」**。
> 这与 Lucene 标准语义（以及示例 `birthday:[19820720 TO 19840203]`）**正好相反**：
> **标准语义是 `[a TO b]` = 闭区间（含边界）；`{a TO b}` = 开区间（不含边界）**，两者都是"**在区间内**"。
> 按示例 `birthday:[19820720 TO 19840203]` 的用法（查生日落在该范围内的人），**应以标准语义为准：`[]` 含边界、`{}` 不含边界**。原文注释的"不在/在"疑为笔误。

#### 17.3 模糊查询

```java
QueryParser parser=new QueryParser("name",analyzer);
// 可以查出 zhangsan、zhangsun，表示模糊查询。效率影响大
Query query=parser.parse("zhang~");
TopDocCollector topdoc=new TopDocCollector(100);
searcher.search(query, topdoc);
hits=topdoc.topDocs().scoreDocs;
```

> [!note] 核心考点
> **`~` 是模糊查询符号**（对应 `FuzzyQuery`）。**能查出 `zhangsan`、`zhangsun`**。
> **原文特别标注：效率影响大** —— 因为要遍历候选 Term 做编辑距离计算。

### 18 分词

#### 18.1 分词的基本原理

- **分词是用来对文本按语言特征按算法进行过滤、分组处理的一种技术。**
- **分词的对象是文本，而不是图像、动画、脚本等等。**

#### 18.2 分词的方式：过滤与分组

| 方式 | 说明 |
|---|---|
| **过滤** | **主要是把文本中那些没有实际意义的字或词过滤掉** |
| **分组** | **就是按照"分词数据库"内已添加好的词进行匹配** |

> [!note] 记忆锚点
> **过滤 = 去掉没用的；分组 = 按词典切词。** 二者合起来就是分词。所谓"分词数据库"就是**词典**（第 19 节庖丁的 `dic` 目录）。

#### 18.3 五种 Analyzer 对比（必背）

```java
public static void main(String[] args) throws IOException {
    /*
        标准分词器，把英文中对应的停用词去掉
        如果使用中文，标准分词器会把中文的每一个汉字进行一次分词
    */
    Analyzer analyzer = new StandardAnalyzer();

    /*
        如果是中文，把中文字符串原样输出，将语句中的标点符号去掉
        如果是英文，不去掉停用词，每个单词分别进行一次分词，将语句中的标点符号去掉
    */
    // Analyzer analyzer = new SimpleAnalyzer();

    /*
        根据空格进行分词，不去掉停用词
    */
    // Analyzer analyzer = new WhitespaceAnalyzer();

    /*
        中文分词器：
        对英文的处理效果同 StandardAnalyzer
        对中文的处理也是把每个汉字拆分出来，并将标点符号去掉
    */
    // Analyzer analyzer = new ChineseAnalyzer();

    /*
        对英文处理的处理效果同 StandardAnalyzer
        对中文的处理是把两个汉字进行一次分词
    */
    // Analyzer analyzer = new CJKAnalyzer();

    TokenStream tokenStream = analyzer.tokenStream("", new StringReader("welcome to use lucene! ?"));
    Token token = new Token();
    while(tokenStream.next(token) != null) {
        System.out.println(token.term());
    }
}
```

| Analyzer | 英文处理 | 中文处理 | 去停用词 |
|---|---|---|---|
| **`StandardAnalyzer`** | **把英文中对应的停用词去掉** | **把中文的每一个汉字进行一次分词（单字切分）** | ✅ |
| **`SimpleAnalyzer`** | **不去掉停用词，每个单词分别进行一次分词，将语句中的标点符号去掉** | **把中文字符串原样输出，将语句中的标点符号去掉** | ❌ |
| **`WhitespaceAnalyzer`** | **根据空格进行分词** | 同（按空格） | **不去掉停用词** |
| **`ChineseAnalyzer`** | **处理效果同 StandardAnalyzer** | **把每个汉字拆分出来，并将标点符号去掉** | ✅ |
| **`CJKAnalyzer`** | **处理效果同 StandardAnalyzer** | **把两个汉字进行一次分词（二元切分）** | ✅ |

> [!warning] 核心考点：中文分词的三个层次
> 1. **`StandardAnalyzer` / `ChineseAnalyzer`** → **单字切分**（每个汉字一个 Term）：**索引膨胀、精度差，但召回高**。
> 2. **`CJKAnalyzer`** → **二元切分**（每两个汉字一个 Term）：**折中方案**。
> 3. **真正的中文分词器（庖丁 / IKAnalyzer）** → **按词典切出有意义的词**：**生产首选**。
>
> **英文用空格天然分词，中文没有分隔符——这就是第 9.2 节处理措施 a 说的"中文单词间是连在一起的，需要特殊的分词处理"。**

### 19 庖丁分词

- **使用 `paoding-analysis-2.0.4` 进行中文分词**，**将 `paoding-analysis.jar` 和 `lib/commons-logging.jar` 导入**，**并将 `dic`（词典目录，即分词数据库）放置到 `src` 下**。

```java
public static void main(String[] args) throws IOException {
    Analyzer analyzer = new PaodingAnalyzer();
    String input="该词起源于明治维新日本国门打开后,本称吴服,是因为它是在中国东吴江浙一带的汉服的基础上演变而来的,后因日本人是和族所以也叫和服";
    TokenStream ts = analyzer.tokenStream("", new StringReader(input));
    Token token = new Token();
    while((token=ts.next(null)) != null){
        System.out.println(token.term());
    }
}
```

**要点**：

| # | 要点 |
|---|---|
| ① | 依赖：**`paoding-analysis.jar`** + **`lib/commons-logging.jar`**；**`dic` 词典目录放到 `src` 下** |
| ② | **词典中都是停用词** |
| ③ | **分词效果详见 `paoding分词方法.txt`** |

> [!warning] 原文表述可疑
> 第 ② 条「**词典中都是停用词**」与 18.2「分组就是按照'分词数据库'内已添加好的词进行匹配」**相互矛盾**——
> 若词典只装停用词，就无法完成"按词典切词"的分组。
> 更合理的理解是：**`dic` 目录中既有主词典也有停用词词典**。此处**如实标注矛盾，不做臆断**。

### 20 使用PDFBox处理PDF文档

**三个核心类**：

| 类 | 说明 |
|---|---|
| **`PDFTextStripper`** | **核心提取组件**，**包含设置是否排序、抽取的起始页和结束页等方法** |
| **`PDDocument`** | **内存中保存的 PDF Document 对象**，**提供从文件系统和链接地址装入文件两种方式** |
| **`LucenePDFDocument`** | **主要用于和 Lucene 集成的类**，**提供 `getDocument` 方法（也重载为接收 url 和本地文件两种方式）**，**将 PDF 文件转化为 Lucene 中的 `Document` 对象，并自动提取字段加入 `Document`，可直接通过 `IndexWriter` 将其写入索引中** |

#### 20.1 PDF → TXT

```java
public static void main(String[] args) throws IOException {
    PDDocument doc = PDDocument.load("d:/Exploiting.pdf");
    // pdf 的页码
    int pagenumber = doc.getNumberOfPages();
    System.out.println("pages---"+pagenumber);
    FileOutputStream fos = new FileOutputStream("d:/Exploiting.txt");
    Writer writer = new OutputStreamWriter(fos,"UTF-8");
    PDFTextStripper stripper = new PDFTextStripper();
    // 对于中文，不排序更接近真实文本
    stripper.setSortByPosition(false);
    /*
       默认通过 pdf 生成的文本文件(中文)每个汉字之间都有一个空格间隔
       如果加入此方法去掉空格，查看效果好
       默认通过 pdf 生成的文本文件(英文)每个单词之间都换行
       如果加入此方法去掉换行，效果差
    */
    // stripper.setWordSeparator("");
    stripper.setStartPage(1);
    stripper.setEndPage(4);

    stripper.writeText(doc, writer);
    writer.close();
    doc.close();
}
```

| API | 说明 |
|---|---|
| `doc.getNumberOfPages()` | **PDF 的页码（总页数）** |
| **`stripper.setSortByPosition(false)`** | **对于中文，不排序更接近真实文本** |
| **`stripper.setWordSeparator("")`** | **中文：去掉汉字间的空格，查看效果好**；**英文：用它去掉换行，效果差**（故默认注释掉） |
| **`stripper.setStartPage(1)` / `setEndPage(4)`** | **抽取的起始页 / 结束页** |

#### 20.2 基于Lucene的PDF解析

```java
public static void main(String[] args) throws IOException {
    String indexDir="d:/luceneindex";
    Analyzer analyzer=new StandardAnalyzer();
    IndexWriter writer=new IndexWriter(indexDir,analyzer,true);
    Document doc=LucenePDFDocument.getDocument(new File("d:/Exploiting.pdf"));
    writer.addDocument(doc);
    writer.close();
}
```

**`LucenePDFDocument` 默认会添加的 Lucene 字段（必背）**：

| 字段 | 含义 |
|---|---|
| **`path`** | **File system path if loaded from a file** |
| **`url`** | **URL to PDF document** |
| **`contents`** | **Entire contents of PDF document, indexed but not stored** |
| **`summary`** | **First 500 characters of content** |
| **`modified`** | **The modified date/time according to the url or path** |
| **`uid`** | **A unique identifier for the Lucene document** |
| **`CreationDate`** | **From PDF meta-data if available** |
| **`Creator`** | **From PDF meta-data if available** |
| **`Keywords`** | **From PDF meta-data if available** |
| **`ModificationDate`** | **From PDF meta-data if available** |
| **`Producer`** | **From PDF meta-data if available** |
| **`Subject`** | **From PDF meta-data if available** |
| **`Title`** | **From PDF meta-data if available** |
| **`Trapped`** | **From PDF meta-data if available** |

> [!note] 关键字段
> **`contents`** 是全文，**但只索引不存储（`indexed but not stored`）**——所以**高亮/展示要用 `summary`（前 500 字符）**。
> 呼应第 11.7 节高亮的坑：**不存储的字段无法 `doc.get()` 取回**。

> [!warning] 原文笔误
> 注释写作「默认会添加一些 **Lucenue** 字段」，应为 **Lucene**。

### 21 XPDF

> [!abstract] 本节主线
> **PDFBox 之外的另一条 PDF 路线：命令行工具 `pdftotext.exe` + Java `Runtime` 调用。**

#### 21.1 安装与配置

1. **下载 xpdf 和其对应的语言支持包 `xpdf-chinese-simplified`**。
2. **修改 xpdf 的 `doc` 目录下的 `sample-xpdfrc` 配置文件**：
   - **① 首先找到 `# textEncoding  UTF-8` 这一行，将其注释 `#` 去掉**。
   - **② 在文件最后添加关于语言支持包的信息**：

```text
cidToUnicode     Adobe-GB1     <语言包路径>/xpdf-chinese-simplified/Adobe-GB1.cidToUnicode
unicodeMap ISO-2022-CN         <语言包路径>/xpdf-chinese-simplified/ISO-2022-CN.unicodeMap
unicodeMap EUC-CN              <语言包路径>/xpdf-chinese-simplified/EUC-CN.unicodeMap
unicodeMap GBK                 <语言包路径>/xpdf-chinese-simplified/GBK.unicodeMap
cMapDir          Adobe-GB1     <语言包路径>/xpdf-chinese-simplified/CMap
toUnicodeDir                   <语言包路径>/xpdf-chinese-simplified/CMap
```

> [!note] 原文示例路径
> `xpdf-chinese-simplified` —— **即语言包的路径**。

#### 21.2 pdftotext 命令

- **使用 `pdftotext.exe` 完成 pdf 到 txt 转换，该命令会生成 `expl.txt`**。
- **进入 `pdftotext.exe` 所在目录（`bin64` 目录下）**，执行命令：

```bash
pdftotext [-f 4 -l 6] -layout -enc UTF-8 d:\xxx.pdf d:\expl.txt
```

| 参数 | 含义 |
|---|---|
| **`-layout`** | **表示使用原先布局** |
| **`-enc`** | **表示输出文件的编码** |
| **`-f 4`** | **表示从第 4 页开始** |
| **`-l 6`** | **表示到第 6 页结束** |
| 后两个参数 | **分别是目标文件和源文件** |

> [!warning] 易错点
> **`UTF-8` 必须要大写**。写成 `utf-8` 会不被识别。

#### 21.3 在 Java 下通过 Runtime 调用 xpdf

```java
public class XpdfParams {
    private String convertor="";
    private String layout="";
    private String encoding="";
    private String source="";
    private String target="";
    // ... 各属性的 getter / setter ...

    public String getCMD(){
        return convertor+" "+layout+" "+encoding+" "+source+" "+target+" ";
    }
}

public class TestRuntime {
    public static void main(String[] args) throws IOException {
        XpdfParams xparam=new XpdfParams();
        xparam.setConvertor("C:\\tmp\\xpdf\\pdftotext");
        xparam.setEncoding("-enc UTF-8");
        xparam.setSource("d:\\Exploiting.pdf");
        xparam.setTarget("d:\\Exploiting.txt");
        String cmd=xparam.getCMD();
        Runtime.getRuntime().exec(cmd);
    }
}
```

> [!note] 设计小结
> `XpdfParams` 把 5 段命令参数（**转换器 / 布局 / 编码 / 源文件 / 目标文件**）封装成对象，`getCMD()` 拼成完整命令行，再由 `Runtime.getRuntime().exec(cmd)` 执行。
> **这是"用外部进程做文档解析"的通用套路**：配置外置、参数对象化、进程调用。

### 22 对Word的处理

#### 22.1 使用POI处理

**① 读取 Word 的内容**：

```java
import org.apache.poi.hwpf.extractor.WordExtractor

@Test
@Ignore
public void testRead1(){
    File file=new File("d:/test.doc");
    try {
        FileInputStream fis=new FileInputStream(file);
        WordExtractor wordExtractor=new WordExtractor(fis);
        // getText() 得到 word 的所有内容
        System.out.println(wordExtractor.getText());
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```

**② 分段读取 Word**：

```java
@Test
public void testPara(){
    File file=new File("d:/test.doc");
    try {
        FileInputStream fis=new FileInputStream(file);
        WordExtractor wordExtractor=new WordExtractor(fis);
        String [] paras=wordExtractor.getParagraphText();
        for(int i=0;i<paras.length;i++){
            System.out.print("第"+i+"段-->");
            System.out.println(paras[i]);
        }
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```

| API | 说明 |
|---|---|
| **`WordExtractor(InputStream)`** | 构造抽取器（**`org.apache.poi.hwpf.extractor.WordExtractor`**） |
| **`getText()`** | **得到 Word 的所有内容** |
| **`getParagraphText()`** | **返回 `String[]`，逐段内容** |

> [!warning] 原文笔误
> `import org.apache.poi.hwpf.extractor.WordExtractor` **缺少结尾分号 `;`**。

#### 22.2 使用JACOB处理

| # | 说明 |
|---|---|
| ① | **JACOB 即 Java Com Bridge，即 Java 和 COM 组件之间的桥梁** |
| ② | **COM 一般为 dll 或 exe 等二进制文件**，即**调用 dll 完成 api 的转换** |
| ③ | **需要将 `jacob.jar` 放到 classpath 中，并将其自带的 dll（`jacob.dll`）放到系统目录或工程根目录下** |

```java
// inputFIle：输入文件名，outputFile：输出文件名。
public static void extractDoc(String inputFIle, String outputFile) {
    boolean flag = false;

    // 打开 Word 应用程序
    ActiveXComponent app = new ActiveXComponent("Word.Application");
    try {
        // 设置 word 不可见，即在后台打开
        app.setProperty("Visible", new Variant(false));
        // 打开 word 文件
        Dispatch doc1 = app.getProperty("Documents").toDispatch();
        Dispatch doc2 = Dispatch.invoke(doc1, "Open", Dispatch.Method,
                new Object[] { inputFIle, new Variant(false), new Variant(true) },
                new int[1]).toDispatch();
        // 作为 txt 格式保存到临时文件 Variant(7)
        // 作为 html 格式保存到临时文件 Variant(8)
        Dispatch.invoke(doc2, "SaveAs", Dispatch.Method,
                new Object[] { outputFile, new Variant(8) }, new int[1]);
        // 关闭 word
        Variant f = new Variant(false);
        Dispatch.call(doc2, "Close", f);
        flag = true;
    } catch (Exception e) {
        e.printStackTrace();
    } finally {
        app.invoke("Quit", new Variant[] {});
    }
    if (flag == true) {
        System.out.println("Transformed Successfully");
    } else {
        System.out.println("Transform Failed");
    }

    public static void main(String[] args) {
        // 转换后的内容格式仍然和 word 相同
        extractDoc("d:/test.doc", "d:/test.htm");
    }
}
```

**关键参数（必背）**：

| 写法 | 含义 |
|---|---|
| **`new ActiveXComponent("Word.Application")`** | 打开 Word 应用程序 |
| **`app.setProperty("Visible", new Variant(false))`** | **设置 Word 不可见，即在后台打开** |
| **`new Variant(7)`** | **作为 txt 格式保存** |
| **`new Variant(8)`** | **作为 html 格式保存** |
| **`app.invoke("Quit", ...)`** | **在 finally 中退出 Word**（必须，否则残留进程） |

> [!warning] 原文代码缺陷（显式标注）
> 示例中 **`main` 方法被写在了 `extractDoc` 方法体内部**（方法嵌套），**Java 不允许方法嵌套定义**。正确结构应是两个并列的方法。
> 另：参数名 `inputFIle` 大小写应为 `inputFile`。

> [!note] POI vs JACOB 选型
> | 方案 | 原理 | 优点 | 缺点 |
> |---|---|---|---|
> | **POI** | **纯 Java 解析 .doc 二进制格式** | 跨平台、无需 Office | 对复杂格式支持有限 |
> | **JACOB** | **通过 COM 调用本机 Word** | **转换后的内容格式仍然和 Word 相同** | **依赖 Windows + Office 已安装**，dll 部署麻烦 |

> [!warning] 未纳入说明
> 语料中**从 `22 对Word的处理` 直接跳到 `24 Heritrix网络爬虫`，编号 `23` 缺失**。**未补写内容。**

### 24 Heritrix网络爬虫

> [!abstract] 本节主线
> **Heritrix 解决"数据从哪来"**：配置 + 启动一个抓取 Job，把网页抓成 WARC / 镜像文件，再交给 Lucene 建索引。

#### 24.1 Heritrix配置

**六步启动法**：

| # | 步骤 |
|---|---|
| ① | **新建 Eclipse 工程，将 lib 下所有 jar 包加入** |
| ② | **通过 `Heritrix.java` 主类启动该工程，启动时在 Argument 选项中加入 `-a admin:admin`** |
| ③ | **通过 `https://localhost:8443` 访问控制台** |
| ④ | **在 Add Job Directory 下，建立一个 job 文件目录，用于搜索** |
| ⑤ | **点击进入建立的 job 目录，修改对应的配置文件 `configuration: .\jobs\test\crawler-beans.cxml`（点击 [edit]）** |
| ⑥ | **修改配置**（见下方三处） |

**配置修改 1 —— job 元数据**：

```properties
# 原：
metadata.operatorContactUrl=ENTER_AN_URL_WITH_YOUR_CONTACT_INFO_HERE_FOR_WEBMASTERS_AFFECTED_BY_YOUR_CRAWL
metadata.jobName=basic
metadata.description=Basic crawl starting with useful defaults

# 修改后：
metadata.operatorContactUrl=http://localhost
metadata.jobName=test
metadata.description=test
```

**配置修改 2 —— 种子 URL（Spring bean `longerOverrides`）**：

```xml
<!-- 原： -->
<bean id="longerOverrides" class="org.springframework.beans.factory.config.PropertyOverrideConfigurer">
<property name="properties">
<props>
<prop key="seeds.textSource.value">

# URLS HERE
http://example.example/example

</prop>
</props>
</property>
</bean>

<!-- 修改后： -->
<prop key="seeds.textSource.value">

# URLS HERE
http://www.sina.com.cn   // 表示使用抓取新浪

</prop>
```

**配置修改 3 —— `metadata` bean（和配置 1 一样）**：

```xml
<!-- 原： -->
<bean id="metadata" class="org.archive.modules.CrawlMetadata" autowire="byName">
<property name="operatorContactUrl" value="[see override above]"/>
<property name="jobName" value="[see override above]"/>
<property name="description" value="[see override above]"/>

<!-- 修改后： -->
<property name="operatorContactUrl" value="http://localhost"/>
<property name="jobName" value="test"/>
<property name="description" value="test"/>
```

**让任务运行起来的三步**：

1. **点击 "build" 编译当前的配置。**
2. **点击 "launch" 按钮运行当前任务至挂起状态**；**如果 job 已经运行，则先点击 "teardown" 按钮**。
3. **这时任务处于挂起状态，点击 "unpause" 即立即启动任务。**

**正常运行时的提示信息**：

```text
Job is Active: RUNNING

Totals
   0 downloaded + 1 queued = 1 total
   0 B crawled (0 B novel, 0 B dupByHash, 0 B notModified)
   。。。
```

- **在项目的 `jobs\test\20131226062239\warcs` 目录下有一个逐步增大的文件，这就是抓取下来的网页。**

**保存为镜像文件（两种方式）**：

- **如果要看到每个抓取的页面**，可以**将配置文件中 `warcWriter` 这个 bean 的 class 改为 `org.archive.modules.writer.MirrorWriterProcessor`**，**这样下载的网页以镜像文件的形式保存，一般存放在项目根目录下的 `mirror` 目录下**。

```xml
<!-- 原： -->
<bean id="warcWriter" class="org.archive.modules.writer.WARCWriterProcessor">

<!-- 修改为： -->
<bean id="warcWriter" class="org.archive.modules.writer.MirrorWriterProcessor">
```

**修改方式 2（自定义 bean，更灵活 —— 可指定路径）**：

```xml
<bean id="mirrorWriter" class="org.archive.modules.writer.MirrorWriterProcessor">
    <property name="path">
        <bean class="java.lang.String">
            <construct-arg value="#{formatedDate+'/mirror'}" />
        </bean>
    </property>
</bean>
```

**然后再在 `dispositionProcessors` 中将 processors 的引用改成 `mirrorWriter`**：

```xml
<!-- 原： -->
<ref bean="warcWriter"/>

<!-- 修改后： -->
<ref bean="mirrorWriter"/>   // 修改为自定义的 bean
```

> [!note] `dispositionProcessors` 处理链的组成（原文）
> `<ref bean="warcWriter"/>`（写归档）→ `<ref bean="candidates"/>`（外链候选 → Frontier）→ `<ref bean="disposition"/>`（更新统计/共享结构/Frontier 决策）→ `<!-- <ref bean="rescheduler" /> -->`（可选，重调度）。

#### 24.2 Heritrix架构

**六大组件**：

| # | 组件 |
|---|---|
| ① | **抓取任务 `CrawlOrder`** |
| ② | **中央控制器 `CrawlController`** |
| ③ | **`Frontier` 链接制造工厂** |
| ④ | **用 Berkeley DB 实现的 `BdbFrontier`** |
| ⑤ | **Heritrix 的多线程 `ToeThread` 和 `ToePool`** |
| ⑥ | **处理链和 `Processor`** |

##### 24.2.1 抓取任务 CrawlOrder

- **`CrawlOrder` 是整个抓取工作的起点。**
- **一次抓取任务包括许多的属性，建立一个任务的方式有很多种，最简单的一种就是根据默认的 `order.xml` 来配置。**
- **Heritrix 提供了很好的工具支持对于 `order.xml` 的读取。在 `org.archive.crawler.settings` 包下有一个 `XMLSettingsHandler` 类，它可以用来帮助读取 `order.xml`。**

##### 24.2.2 中央控制器 CrawlController

- **中央控制器是一次抓取任务中的核心组件。它将决定整个抓取任务的开始和结束。**

##### 24.2.3 Frontier链接制造工厂

- **在 Heritrix 中，它表示一种为线程提供链接的工具。**
- **它通过一些特定的算法来决定哪个链接将接下来被送入处理器链中**。
- **同时，它本身也负责一定的日志和状态报告功能。这个类是处理链接的。**

##### 24.2.4 用Berkeley DB实现的BdbFrontier

- 架构清单第 ④ 项列出：**用 Berkeley DB 实现的 `BdbFrontier`** —— 即 **Frontier 的持久化实现**（用 **Berkeley DB** 存放待抓 URL 队列）。

> [!warning] 未纳入说明
> 语料对 ④ **`BdbFrontier`** 与 ⑥ **处理链和 Processor** **只列出了标题，没有展开说明**（原文在"5、处理链和Processor"之后即结束）。**此处不臆造内容。**

##### 24.2.5 Heritrix的多线程ToeThread和ToePool

- **想要更有效更快速地抓取网页内容，则必须采用多线程。**
- **Heritrix 中提供了一个标准的线程池 `ToePool`，它用于管理所有的抓取线程。**

##### 24.2.6 处理链和Processor

- 架构清单第 ⑥ 项列出：**处理链和 Processor**（**语料未展开，不补写**）。

> [!info] 架构串讲（基于已有信息的合理串联）
> **`CrawlOrder`（任务配置）→ `CrawlController`（总控启停）→ `Frontier` / `BdbFrontier`（URL 供给，Berkeley DB 持久化）→ `ToePool`/`ToeThread`（多线程消费）→ `Processor` 处理链（抓取 → 解析外链 → 写盘 → 决策）**。
> 其中 **Processor 链正是 24.1 里 `dispositionProcessors` 配置的那些 bean**（`warcWriter`/`mirrorWriter` → `candidates` → `disposition`）。

---

## 第二部分 第 2 章 Solr

> [!abstract] 本部分主线
> 一句话理解 Solr：**"把 Lucene 下的 `IndexWriter`（建立索引）和 `IndexReader`（读取索引）整合到一个服务下，Lucene 有的功能 Solr 应该都有"**——即 **Solr = Lucene + HTTP 服务 + 配置化 schema**。
> 三条线：**环境搭建（内嵌 Jetty / Tomcat）** → **SolrJ 代码（建索引 / 搜索 / 删除）** → **两个配置文件（`solrconfig.xml` / `schema.xml`）+ 搜索参数**。

> [!tip] 复习建议
> 本节**配置细节极多，抓住一条主线就不会乱**：**代码里用到的每一个 field，`schema.xml` 里必须定义；而 `schema.xml` 里定义的 field，代码里不一定要用。**
> 版本：**Solr 4.6.0**（`solr-4.6.0.war`、`solr-solrj-4.6.0.jar`、`solr-core-4.6.0.jar`）。

### Solr环境搭建

#### 1 内嵌 Jetty 方式（最快）

```bash
java -jar start.jar      # 直接在 CMD 运行（内嵌在 jetty 中）
```

- 之后**通过 `http://localhost:8983/solr/#/` 访问控制台**。

> [!note] 端口记忆
> **内嵌 Jetty 默认 8983**；**Tomcat 部署后为 8080**（见下方代码 `http://localhost:8080/solr`）。

#### 2 利用Tomcat搭建Solr环境（八步）

| # | 步骤 |
|---|---|
| **①** | **在 `conf/tomcat-user.xml` 中修改管理员用户名/密码** |
| **②** | **在 `conf/server.xml` 中解决 Tomcat 中文乱码的问题** |
| **③** | **将 solr4.6 根目录下的 `example/multicore` 中的所有文件复制到任意一个文件夹（名称任意）下，该文件夹为 `SOLR_HOME`** |
| **④** | **将 solr4.6 根目录下的 `lib` 文件夹下的所有文件复制到 tomcat 的 `lib` 下** |
| **⑤** | **将 solr4.6 根目录下的 `lib` 文件夹下 `log4j.properties` 也复制到 tomcat 的 `lib` 下** |
| **⑥** | **将 solr4.6 根目录下 `dist` 下的 `solr-4.6.0.war` 放到 tomcat 的 `webapps` 下**，**之后启动 tomcat，利用 tomcat 解压该 war 文件**（**此次启动会报错，忽略**）。**解压完成后，删除 war 文件** |
| **⑦** | **进入 tomcat 解压后的 `solr-4.6.0` 文件夹中的 `WEB-INF`，对 `web.xml` 修改** |
| **⑧** | **进入 `SOLR_HOME` 中的 `solr.xml` 文件，配置多个核心** |

**① 管理员账号**：

```xml
<role rolename="manager-ui"/>
<user username="tomcat" password="tomcat" roles="manager-ui"/>
```

> 此时管理员为 **`tomcat/tomcat`**。

**② 解决中文乱码（关键一步）**：

```xml
<!-- 原： -->
<Connector port="8080" protocol="HTTP/1.1"
           connectionTimeout="20000"
           redirectPort="8443" />

<!-- 修改后： -->
<Connector port="8080" protocol="HTTP/1.1"
           connectionTimeout="20000"
           redirectPort="8443"
           URIEncoding="UTF-8"/>
```

> [!warning] 易错点
> **必须加 `URIEncoding="UTF-8"`**，否则**通过 URL 传中文查询词会乱码**。Solr 走 HTTP，查询词基本都在 URL 里，这一步不能省。
> 另：原文写的文件名是 **`conf/server`**，实际应为 **`conf/server.xml`**。

**⑦ 修改 `web.xml` 指定 solr/home**：

```xml
<!-- 原： -->
<env-entry>
  <env-entry-name>solr/home</env-entry-name>
  <env-entry-value>/put/your/solr/home/here</env-entry-value>
  ..
</env-entry>

<!-- 修改后 -->
<env-entry>
  <env-entry-name>solr/home</env-entry-name>
  <env-entry-value>第三步的SOLR_HOME目录复制到此处</env-entry-value>
  ..
</env-entry>
```

**⑧ 配置多个核心（core）**：

```xml
<!-- 原： -->
<cores adminPath="/admin/cores" host="${host:}" hostPort="${jetty.port:8983}" hostContext="${hostContext:solr}">
    <core name="core0" instanceDir="core0" />
    <core name="core1" instanceDir="core1" />
</cores>

<!-- 修改后： -->
<cores adminPath="/admin/cores" >
    <core name="core0" instanceDir="core0" />
</cores>
```

> [!note] 核心要点
> - **`SOLR_HOME` 来自 `example/multicore`**——这就是"多核"示例目录，里面有 `core0`、`core1`、以及共用的 `solr.xml`。
> - 部署到 Tomcat 后**要把 jetty 相关的属性（`host` / `hostPort` / `hostContext`）去掉**，只留 `adminPath`。
> - **用哪个核心，就改哪个 core 下的 `conf/`**（`solrconfig.xml`、`schema.xml` 都是 per-core 的）。

### Solr代码

#### 1 开发环境搭建

- **将 `dist/solr-solrj-4.6.0.jar` 和 `solr-core-4.6.0.jar` 以及 `solrj-lib` 目录下的所有 jar 添加到 classpath。**

> [!note] Solr 的定位（原文第 2 条"1、"）
> **将 Lucene 下的 `IndexWriter`（建立索引）和 `IndexReader`（读取索引）整合到一个服务下，Lucene 有的功能 Solr 应该都有。**
> 即：**Solr 不是 Lucene 的替代品，而是 Lucene 的服务化封装**。

> [!warning] 原文编号标注
> 语料中"Solr代码"下出现了**两个 `1、`**（`1、开发环境搭建` 与 `1、将Lucene下的IndexWriter…`）。此处按内容拆为"环境搭建"与"Solr 定位说明"两条，**未合并掉任何一条**。

#### 2 建立索引

```java
public void solrIndex() throws Exception {
    // solr 控制台的 url
    String url="http://localhost:8080/solr"
    // 整合的服务
    HttpSolrServer server = new HttpSolrServer(url);
    // 类似 Lucene 的 Document
    SolrInputDocument doc = new SolrInputDocument();
    // 第三个参数是权重，即在索引时添加权重，而不是查找时
    // id 是一定要有的，并且唯一
    doc.addField("id","1");
    doc.addField("name","中国", 1.2f);
    doc.addField("content","今天好冷");
    server.add(doc);
    // 提交，但是没有关闭
    server.commit();
    // 表示停止服务
    // server.shutdonw();
}
```

| 要点 | 说明 |
|---|---|
| **`HttpSolrServer(url)`** | **整合的服务**（SolrJ 客户端，走 HTTP） |
| **`SolrInputDocument`** | **类似 Lucene 的 `Document`** |
| **`doc.addField(name, value, boost)`** | **第三个参数是权重**，**即【在索引时】添加权重，而不是查找时** |
| **`id` 字段** | **一定要有，并且唯一** |
| **`server.commit()`** | **提交，但是没有关闭** |
| `server.shutdown()` | **表示停止服务**（示例中被注释掉） |

> [!warning] 易错点：字段名必须在 schema.xml 中存在
> **直接运行会报错，需要修改 `solr_home/core0/conf/schema.xml`**。
> 原 schema 里有 `name` 但没有 `content`，因此要把没用到的 `type` 改成 `content`：

```xml
<!-- 原： -->
<field name="type"   type="string" indexed="true" stored="true" multiValued="false" />

<!-- 修改后： -->
<field name="content" type="string" indexed="true" stored="true" multiValued="false" />
```

> - **因为 `type` 没有使用，因此修改为 `content`，和代码中加入的 field 保持一致。其中 `_version_` 不可删除。**
> - **再次运行程序，即可在 `solr_home/core0/data` 下看到索引文件的建立。**

> [!note] 核心规则（本节最重要的一条，必背）
> **代码中需要使用域（field）时，配置文件中必须有；配置文件中有的域，不一定在代码中使用创建索引。**
> 即：**代码 ⊆ schema.xml**。反过来不成立。

> [!warning] 原文笔误
> `server.shutdonw()` 应为 **`server.shutdown()`**。

#### 3 搜索

```java
public void solrSearcher() throws Exception {
    // solr 控制台的 url
    String url="http://localhost:8080/solr"
    // 整合的服务
    HttpSolrServer server = new HttpSolrServer(url);
    SolrParams params = new SolrQuery("中国");
    QueryResponse response = server.query(params);
    // SolrDocumentList 就是一个 ArrayList，里面放的是 SolrDocument
    SolrDocumentList list = response.getResults();
    // 搜索到的结果数
    list.getNumFound();
    for (SolrDocument doc: list) {
        doc.get("name");
        doc.get("content");
    }
}
```

| API | 说明 |
|---|---|
| **`new SolrQuery("中国")`** | 查询串（**不指定字段时走默认搜索域**） |
| **`server.query(params)`** | 返回 `QueryResponse` |
| **`response.getResults()`** | 返回 **`SolrDocumentList`（就是一个 `ArrayList`，里面放的是 `SolrDocument`）** |
| **`list.getNumFound()`** | **搜索到的结果数** |

> [!warning] 高频考点：查不到内容的根因
> **如果 `SolrQuery("中国")` 修改为 `SolrQuery("好冷")` 使用 content 搜索，则会查不到内容**，**因为配置文件中 `<defaultSearchField>` 配置的为 `name`，默认使用 name 进行查询**。
> **两种解法**：
> 1. **修改 `<defaultSearchField>` 为 `content`**；
> 2. **或在代码中使用 `params.setParam("df", "content")` 将默认值修改为 content**。

> [!warning] 原文笔误
> 示例 `String url="http://localhost:8080/solr"` **缺少结尾分号 `;`**（建索引示例中同样缺少）。

### solrconfig.xml配置

- **该文件在 `example\multicore\core0\conf\` 下（使用哪个核心就在哪个 core 下）。**

#### 1 提高上传文件限制

```xml
<!-- 原： -->
<requestDispatcher handleSelect="true" >
  <requestParsers enableRemoteStreaming="false" multipartUploadLimitInKB="2048" formdataUploadLimitInKB="2048" />
</requestDispatcher>

<!-- 修改后： -->
<requestDispatcher handleSelect="true" >
  <requestParsers enableRemoteStreaming="false" multipartUploadLimitInKB="20480" formdataUploadLimitInKB="20480" />
</requestDispatcher>
```

> [!note] 改动点
> **`multipartUploadLimitInKB` 与 `formdataUploadLimitInKB` 由 `2048`（2 MB）提升到 `20480`（20 MB）**——**提高上传文件的限制**。

#### 2 requestHandler（每个操作对应一个解析器）

- **该配置文件中的 `requestHandler` 代表在控制台下每个操作对应的解析器**（**每个操作对应的 URL 后有解析器名称**），**如 `query`、`analyze`**。
- **但是控制台有 `select`，在配置文件中没有配置对应的 `requestHandler`，因此加入**：

```xml
<requestDispatcher name="/select" class="solr.SearchHandler" >
 <list name="defaults">
   <str name="echoParams">explicit</str>
   <str name="defType">editmax</str>
   <str name="q:alt">:</str>
   <str name="rows">10</str>
   <!-- 搜索后能显示的结果域，如果在这里没有配置 xxx，那么通过 doc.get(xxx); 则无法打印数据-->
   <str name="fl">name, content</str>
   <!--
    用于搜索的域，表示在 name 和 content 这两个域下进行搜索。如果通过 new SolrQuery("中国") 搜索时，
    由于"中国"是在 content 域中，因此无法查询出结果。
   -->
   <str name="qf">
        name^11.0, id^3.0
   </str>
 </list>
</requestDispatcher>
```

| 参数 | 含义 |
|---|---|
| **`fl`** | **搜索后能显示的结果域**。**如果在这里没有配置 xxx，那么通过 `doc.get(xxx)` 则无法打印数据** |
| **`qf`** | **用于搜索的域**，**表示在 name 和 content 这两个域下进行搜索** |
| **`rows`** | 返回条数（此处 10） |
| **`defType`** | 查询解析器类型（此处 `editmax`） |

> [!warning] 原文矛盾标注（重要）
> 注释写「`qf` 的 `name^11.0, id^3.0` 表示**在 name 和 content 这两个域下进行搜索**」，但**实际配置里并没有 `content`，只有 `name` 和 `id`**。
> 且注释接着说「**如果通过 `new SolrQuery("中国")` 搜索时，由于"中国"是在 content 域中，因此无法查询出结果**」——**这与配置值（无 content）是自洽的，但与"在 name 和 content 下搜索"这句注释矛盾**。
> **以配置值为准：`qf = name^11.0, id^3.0`，即只在 name 与 id 两个域搜索，且 name 权重 11.0、id 权重 3.0。**

### schema.xml配置

#### 1 配置Field的类型

**原配置**：

```xml
<schema name="example core zero" version="1.1">
  <types>
   <fieldtype name="string"  class="solr.StrField" sortMissingLast="true" omitNorms="true"/>
   <fieldType name="long" class="solr.TrieLongField" precisionStep="0" positionIncrementGap="0"/>
  </types>

 <fields>
  <!-- general -->
  <field name="id"        type="string"   indexed="true"  stored="true"  multiValued="false" required="true"/>
  <field name="type"      type="string"   indexed="true"  stored="true"  multiValued="false" />
  <field name="name"      type="string"   indexed="true"  stored="true"  multiValued="false" />
  <field name="core0"     type="string"   indexed="true"  stored="true"  multiValued="false" />
  <field name="_version_" type="long"     indexed="true"  stored="true"/>
 </fields>
...
```

**修改为**：

```xml
<!-- name 和工程相关，可以任意修改-->
<schema name="aa" version="1.1">
  <types>
    <!-- positionIncrementGap=0 表示完全匹配的短语才能搜索到，大于 0 时适用于短语间有空格，越大命中率越高-->
   <fieldtype name="string"  class="solr.StrField" sortMissingLast="true" omitNorms="true"/>
   <!-- precisionStep 越小的值花费的空间越大搜索速度越快，合理值在 1~8 之间，最好为 4 -->
   <fieldType name="long"   class="solr.TrieLongField"   precisionStep="4" positionIncrementGap="0"/>
   <fieldType name="int"    class="solr.TrieIntField"    precisionStep="4" positionIncrementGap="0"/>
   <fieldType name="float"  class="solr.TrieFloadField"  precisionStep="4" positionIncrementGap="0"/>
   <fieldType name="double" class="solr.TrieDoubleField" precisionStep="4" positionIncrementGap="0"/>
  </types>

 <fields>
  <!-- 前面定义的 fieldtype 可以在这里使用 -->
  <!-- index 和 store 与 lucene 中建立 field 的解释一致-->
  <field name="id"        type="string"   indexed="true"  stored="true"  multiValued="false" required="true"/>
  <field name="type"      type="string"   indexed="true"  stored="true"  multiValued="false" />
  <field name="name"      type="string"   indexed="true"  stored="true"  multiValued="false" />
  <field name="core0"     type="string"   indexed="true"  stored="true"  multiValued="false" />
  <field name="_version_" type="long"     indexed="true"  stored="true"/>
 </fields>
...
```

**两个关键参数的含义（必背）**：

| 参数 | 含义 |
|---|---|
| **`positionIncrementGap=0`** | **表示完全匹配的短语才能搜索到；大于 0 时适用于短语间有空格，越大命中率越高** |
| **`precisionStep`** | **越小的值花费的空间越大、搜索速度越快**；**合理值在 1~8 之间，最好为 4** |

> [!note] 修改要点
> ① `<schema name>` **与工程相关，可以任意修改**（示例改为 `aa`）。
> ② **`long` 的 `precisionStep` 由 `0` 改为 `4`**，并**新增 `int` / `float` / `double` 三个类型**。
> ③ `<fields>` 中 **`indexed` / `stored` 与 Lucene 中建立 field 的解释一致**（呼应第 1 章 7.1 节的 `Index` / `Store` 交叉组合）。
> ④ **`_version_` 不可删除**。

> [!warning] 原文笔误
> `solr.TrieFloadField` 应为 **`solr.TrieFloatField`**。

#### 2 多域的配置

- **用途**：**用于在多个域中搜索内容**。**默认只能在 `SolrParams.setParam("df", xxx)` 下指定【一个】域下搜索内容**。

**配置三步**：

**a. 在 `<fields>` 中加入**（注意 `multiValued` 必须为 `true`）：

```xml
<!-- multiValued 不能为 false，因为 name_content 域不止一个值，它是 name 和 content 的组合-->
<field name="name_content" type="string" indexed="true" stored="true" multiValued="true" />
```

**b. 在 `schema.xml` 最后加入 `copyField`**：

```xml
<!-- 将 name 域的值复制到域 name_content -->
<copyField source="name" dest="name_content"/>
<copyField source="content" dest="name_content"/>
```

**c. 修改默认搜索域**：

```xml
<defaultSearchField>name_content</defaultSearchField>
```

> [!note] 核心收益
> **这种配置表示在 name 和 content 域中搜索，之后在搜索程序中就无须加入 `SolrParams.setParam("df", xxx)` 指定需要搜索的域。**
> 原理：**`copyField` 把多个源域的值【复制】到一个组合域**，对组合域搜索 = 对多个源域搜索。
> **关键约束：组合域的 `multiValued` 必须为 `true`**（因为一个文档的这个域会有多个值）。

#### 3 动态域的配置

```xml
<dynamicField name="*_1" type="integer" indexed="true" sorted="true"/>
```

> [!note] 核心考点
> **`dynamicField` 用通配符 `*` 匹配一批字段名**（此处 `*_1` 匹配所有以 `_1` 结尾的字段，类型统一为 `integer`）。
> 适用：**字段名不确定/动态扩展**的场景（如多语言字段 `title_zh`、`title_en`）。

#### 4 IKAnalyzer的配置

**① 在 `<types>` 下加入 fieldtype**：

```xml
<!-- name 不与其他 fieldtype 的 name 重复 -->
<fieldtype name="text" class="solr.TextField" autoGeneratePhraseQueries="false">
    <analyzer class="org.witea.analyzer.lucene.IKAnalyzer" />
</fieldtype>
```

- **在控制台中的 analyzer 中选中 `text`，将值设置为"今天好冷"，点击分析后会自动分词为「今天」「好冷」。**
- **实际应用中，针对某个项目进行领域分词，重新打这个 jar 包。**

**② 使用 IKAnalyzer 字段**：

```xml
<!-- 在 <fields> 中加入 -->
<field name="testik" type="text" indexed="true" stored="true" multiValued="true" />
```

```java
// 在创建索引的代码中加入
doc.addField("testik","今天好冷");
// 之后运行程序创建索引
```

```java
// 在搜索代码中修改为，由于分词，可以搜索到结果
SolrParams params = new SolrQuery("今天");
params.setParams("df", "testik");
```

> [!note] 核心考点
> **用普通 `string` 类型存中文，"今天好冷"是一个完整的 Term，搜"今天"搜不到。**
> **换成 IKAnalyzer（`solr.TextField`）后，索引时被切成「今天」「好冷」，搜"今天"即可命中。**
> 这正是第 1 章第 18 节"中文必须特殊分词"在 Solr 中的落地方式。

> [!warning] 原文 API 标注
> 搜索处写作 **`params.setParams("df", "testik")`**（复数），而前后文其他位置用的是 **`params.setParam("df", "content")`**（单数）。**SolrJ 的方法名为 `setParam`，此处 `setParams` 疑为笔误。**

### 删除、修改索引

#### 1 删除

```java
public void solrDelete() throws Exception {
    String url="http://localhost:8080/solr"
    HttpSolrServer server = new HttpSolrServer(url);
    server.deleteById("1");
    server.commit();
}
```

#### 2 修改

- **修改即是删除后再新增索引。**

> [!note] 与 Lucene 完全一致
> 呼应第 1 章第 8 节的类比表：**修改（UPDATE）= 不支持（可删除后重新添加）**，以及 11.4 节"先删除后建立"的做法。
> **Solr 只是把 Lucene 的这套语义原样暴露成 HTTP 接口。**

### Solr搜索相关参数

#### 1 搜索域的三级优先级（必背）

> [!note] 优先级从高到低
> 1. **在程序中指定的搜索域**（通过 `params.setParam("df", "content")`）
> 2. **在搜索词前面加入搜索域**（如 `new SolrQuery("content:中国")`）
> 3. **`solrconfig.xml` 的配置的 `qf` 值**
> 4. **`schema.xml` 文件中默认搜索域 `<defaultSearchField>`**

原文表述：

> ① **在程序中指定的搜索域优先级（通过 `params.setParam("df", "content")`）> `schema.xml` 文件中配置的默认搜索域**
> ② **在搜索词前面加入搜索域的优先级 > `solrconfig.xml` 的配置的 `qf` 值 > `schema.xml` 文件中默认搜索域**

**三种典型情况**：

| 情况 | 结果 |
|---|---|
| `new SolrQuery("中国")`，`qf=name^11.0, id^3.0`，`defaultSearchField=name` | **两者都没有在 content 下搜索**，**"中国" 在 content 下 → 无法搜索到结果** |
| 改成 `new SolrQuery("content:中国")` | **这种方式最准确** |
| `params.setParam("df","content")` | 覆盖默认域，在 content 下搜 |

> [!warning] 核心考点
> **默认情况（不在代码里指定 `df`、也不在查询串里写 `字段:`）下，Solr 会回退到 `qf` 或 `defaultSearchField`。**
> **要想精确控制，最可靠的写法是 `new SolrQuery("content:中国")`**——原文明确说"**这种方式最准确**"。

#### 2 一些其他参数

**① 显示域（`setFields`）**：

```java
SolrQuery params = new SolrQuery("content:中国");
String[] fields = {"name","testik", "content"};
// 该方法指定搜索后能显示的结果域，它的优先级 > solrconfig.xml
params.setFields(fields);
```

**② 高亮域**：

```java
SolrQuery params = new SolrQuery("content:中国");
String[] fields = {"id","name","testik", "content"};
params.setFields(fields);
params.addHightlightField("name");
params.setHightlight(true);
// 只要在页面上定义一个 highlight 的 css 定义即可
params.setHightlightSimplePre("<em class=\"highlight\" >");
params.setHightlightSimplePost("</em>");

// 在取值时也需要修改
QueryResponse response = server.query(params);
SolrDocumentList list = response.getResults();
// key 是域的 id
Map<String, Map<String, List<String>>> map = response.getHighlighting();
for (SolrDocument doc : list) {
    // id 在显示域中必须设置
    map.get(doc.getFieldValue("id")).get("name").get(0);
}
```

**③ 显示字数（高亮片段长度）**：

```java
// 在 ② 中的 setHightlightSimplePost 后加入
params.setHightlightFragsize(10);   // 表示高亮域周围显示 10 个字符
```

**④ 排序**：

```java
// a. 排序前数据准备：排序至少两条数据。因此在创建索引时，需要创建 2 组数据
SolrInputDocument doc = new SolrInputDocument();
doc.addField("id","1");
doc.addField("name","中国", 1.2f);
// 新增的域
doc.addField("age", 25);
doc.addField("content","今天好冷");
doc.addField("testik","xxx");

SolrInputDocument doc1 = new SolrInputDocument();
doc1.addField("id","2");
doc1.addField("name","新加坡", 1.2f);
// 新增的域
doc1.addField("age", 30);
doc1.addField("content","今天好冷");
doc1.addField("testik","xxx");
// 需要修改 schema.xml，在 <fields> 域中加入 <field name="age" type="string" ... />

// b. 在搜索时加入如下代码：
params.addSort("age", ORDER.asc);
```

**⑤ 过滤（精确搜索）**：

```java
// 过滤就是进行精确搜索，下面的例子表示在 name=中国 的数据中进行搜索
String[] fqs = {"name:中国"};
params.addFilterQuery(fqs);
```

**⑥ 分页**：

> [!warning] 未纳入说明
> 语料中 **`Solr搜索相关参数` 的第 3 条"一些其他参数"之 `⑥分页` 只有标题、没有内容**，**原文即为空**，**本笔记不补写**。
> （可对照第 1 章第 15 节 Lucene 的分页公式：`start=(page-1)*size`，SolrJ 对应 `setStart()` / `setRows()`。）

**参数速查表**：

| 参数 | API | 作用 | 优先级 |
|---|---|---|---|
| **显示域** | **`params.setFields(fields)`** | 指定结果中可打印的域 | **> `solrconfig.xml` 的 `fl`** |
| **高亮域** | **`params.addHightlightField("name")`** + **`setHightlight(true)`** | 开启高亮 | — |
| **高亮标签** | **`setHightlightSimplePre/Post`** | 如 `<em class="highlight">` … `</em>` | — |
| **高亮片段** | **`setHightlightFragsize(10)`** | **高亮域周围显示 10 个字符** | — |
| **排序** | **`params.addSort("age", ORDER.asc)`** | 按域排序（**至少 2 条数据才有意义**） | — |
| **过滤** | **`params.addFilterQuery(fqs)`** | **精确搜索**（如 `name:中国`） | — |
| **指定搜索域** | **`params.setParam("df", "content")`** | 覆盖默认搜索域 | **> `schema.xml` 默认域** |

> [!warning] 原文 API 笔误汇总
> ① **`addHightlightField` / `setHightlight` / `setHightlightSimplePre` / `setHightlightSimplePost` / `setHightlightFragsize`** —— 正确拼写应为 **`Highlight`**（双 ght，非 `Hightlight`）。
> ② `String url="http://localhost:8080/solr"` 与 `doc.addField(...)` 多处**缺分号**。
> ③ 排序示例的 `ORDER.asc` 应为 SolrJ 的 **`SolrQuery.ORDER.asc`**（或 `ORDER.asc`，取决于 import）。

> [!note] 高亮取值的三层 Map（易错）
> `Map<String, Map<String, List<String>>>` 的结构是：**`文档id → 域名 → 高亮片段列表`**。
> 所以取值是 `map.get(doc.getFieldValue("id")).get("name").get(0)`。
> **前提是 `id` 必须在显示域（`setFields`）中设置**，否则取不到 key。

---

## 未纳入源文件

> [!warning] 语料缺失 / 未展开说明（如实标注，未做任何补写或臆造）
>
> | 缺失位置 | 说明 |
> |---|---|
> | **第 1 章 `11.6`** | 语料**从 `11.5 强制合并` 直接跳到 `11.7 高亮`**，**11.6 内容缺失** |
> | **第 1 章 `23`** | 语料**从 `22 对Word的处理` 直接跳到 `24 Heritrix网络爬虫`**，**第 23 节整体缺失**（主题未知） |
> | **第 1 章 `24.2` 的 ④ 与 ⑥** | **`BdbFrontier`** 与**处理链和 Processor** **只列出标题，原文未展开** |
> | **第 2 章 `Solr搜索相关参数` ⑥ 分页** | **只有标题，内容为空** |
> | **第 2 章 高亮/排序/过滤的完整运行结果** | 原文以 `...` 或省略号带过，未给出完整代码 |
> | **全书页码** | 语料为纯文本抽取，**无 `<<<PAGE n>>>` 页码标记**，故所有标题**只带章节编号、不带页码** |
>
> **原文内部矛盾（已在前文对应位置标注，此处汇总）**：
>
> | 位置 | 矛盾内容 |
> |---|---|
> | 第 10 节 | 出现**两个"②"**（第二个应为 ③） |
> | 11.2 删除索引 | 注释说 `numDocs()` "返回 1"，但前置 3 条删 1 条应为 **2** |
> | 14.3 BooleanQuery | `MUST + SHOULD` 被注为"或"，标准语义应为"必须 + 加分"；且三组 `add` 顺序书写，实际只有最后一组生效 |
> | 14.7 WildcardQuery | 注释建议"用 `*` 开头的通配符（`*天安门`）"，与"中间不能写 `*`"及示例 `天安门*` 不一致 |
> | 第 18 节 | 出现**两个"②"**（`分词的方式` 与 `分词的例子` 都编号 ②） |
> | 第 19 节 | 「词典中都是停用词」与 18.2「按分词数据库（词典）匹配切词」矛盾 |
> | 17.2 范围搜索 | `[]` / `{}` 的注释与 Lucene 标准语义（闭区间/开区间）相反 |
> | 第 22 节 JACOB | `main` 方法被写在 `extractDoc` 方法体内部（Java 不允许方法嵌套） |
> | solrconfig.xml `qf` | 注释说"在 name 和 content 下搜索"，配置值只有 `name^11.0, id^3.0` |

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. Lucene 的定位？它是完整的搜索应用吗？
> 2. 七大核心包各自的职责？
> 3. `IndexWriter` / `Directory` / `Analyzer` / `Document` / `Field` 各自的职责？`FSDirectory` 与 `RAMDirectory` 的区别？
> 4. `Field.Index` × `Field.Store` 的九种组合？哪种会抛异常？`Index(NO)/Store(YES)` 有什么用？
> 5. Lucene 与数据库的类比（Field / Document / Searcher / addDocument / delete / 不支持 UPDATE）？
> 6. 倒排索引五步：分词五项处理 → 倒排 → 加频率位置 → 压缩 → 查询。能手写第 9 节那张表吗？
> 7. "live → 1[2],2[1] → 位置 2,5,2" 怎么读？
> 8. 位置记法有哪两种？Lucene 用哪种？为什么？
> 9. Lucene 用 B 树吗？词典/频率/位置三个文件的关系？两种压缩算法分别是什么？举例说明。
> 10. 为什么 `LIKE '%keyword%'` 走不了数据库索引？全文检索为什么归结为排序问题？
> 11. segment 机制是怎么回事？为什么不维护单一索引文件？
> 12. `IndexWriter` 第三个参数 `true` / `false` 的三种 numDocs 变化？怎么做"更新"？
> 13. `maxDoc()` 与 `numDocs()` 的区别？为什么删除后 `maxDoc()` 不变？`undeleteAll()` 说明什么？
> 14. 3.6 的 `optimize()` 与 4.6 的 `forceMerge(3)` 的关系？
> 15. **`StringField` 与 `TextField` 的区别？为什么查 `key3 key4` 查不到？**
> 16. 评分公式的四个因子？`tf` 是出现次数还是平方根？`lengthNorm` 与长度的关系？`setBoost` 默认值？
> 17. `setMaxBufferDocs` / `setMergeFactor` / `setMaxMergeDocs` 三个参数的默认值与作用？
> 18. 八种 Query 分别是什么？哪种最慢？
> 19. `BooleanClause.Occur` 的三种取值？
> 20. `PhraseQuery` 的两种距离写法（`add(term, 4)` vs `setSlop(2)`）有什么区别？分词粒度如何影响相对位置？
> 21. `PhraseQuery` 与 `MultiPhraseQuery` 的区别？
> 22. 分页公式？深分页的代价是什么？
> 23. `QueryParser` 语法：`OR` / `AND` / `AND NOT` / `*` / `~` / `字段:` / `[]` / `{}` 各是什么？默认搜索字段什么时候生效？
> 24. 五种 Analyzer 对中英文的处理差异？`CJKAnalyzer` 怎么切中文？
> 25. LucenePDFDocument 默认添加哪些字段？`contents` 是 stored 还是 indexed only？
> 26. POI 与 JACOB 处理 Word 的原理与选型？
> 27. XPDF 的 `-layout` / `-enc` / `-f` / `-l` 参数？为什么 `UTF-8` 必须大写？
> 28. Heritrix 六大架构组件？`CrawlOrder` / `CrawlController` / `Frontier` / `ToePool` 各干什么？
> 29. Solr 与 Lucene 的关系？Tomcat 部署 Solr 的八步？为什么要加 `URIEncoding="UTF-8"`？
> 30. **"代码用到的域 ↔ schema.xml 定义的域" 的包含关系是怎样的？**
> 31. 为什么 `SolrQuery("好冷")` 查不到？两种改法？
> 32. `precisionStep` 与 `positionIncrementGap` 的含义？推荐值？
> 33. 多域搜索（copyField）的三步配置？为什么组合域 `multiValued` 必须为 true？
> 34. 动态域的写法？IKAnalyzer 配置后为什么搜"今天"能命中？
> 35. Solr 搜索域的四级优先级？最准确的写法是什么？
> 36. 高亮结果的三层 Map 结构？`id` 不放在显示域会怎样？
> 37. Solr 的"修改索引"是怎么实现的？

## 相关笔记

- [[Lucene]]
- **Solr**
- **倒排索引**
- **全文检索**
- **分词**
- **Analyzer**
- **IKAnalyzer**
- **Lucene评分**
- **Segment**
- **Heritrix**
- **PDFBox**
- **POI**
- **Berkeley DB**
- **SolrJ**
- **高亮**
