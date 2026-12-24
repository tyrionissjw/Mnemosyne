---
title: "第一章 Hive架构"
source: "cdd4391acd29c13f.txt"
author: ""
tags:
  - 大数据与云原生
  - 数据仓库/Hive
  - HiveQL
  - MapReduce
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 44530
---

# 第一章 Hive架构

> [!abstract] 全文主线
> 一句话定义：**Hive = 建立在 **Hadoop** 之上的数据仓库基础架构**，它把 **HDFS 上的结构化数据映射成一张数据库表**，用 **HQL** 提供类 SQL 查询，并把查询翻译成 **[[MapReduce]]** 任务执行。
> 三条知识链：
> ① **架构链**：用户接口（CLI / Client / WUI）→ 中间件（**Thrift** + JDBC/ODBC 服务端）→ 底层驱动（编译器 / 优化器 / 执行引擎）→ **MetaStore**（元数据）+ Hadoop（数据）。
> ② **存储链**：`Table → Partition（目录）→ Bucket（文件）`，外加 **内部表 vs 外部表**，文件格式 **TextFile / SequenceFile / RCFile / 自定义**。
> ③ **操作链**：DDL（建表/分区/桶）→ DML（LOAD / INSERT OVERWRITE）→ 查询（JOIN / 排序 / 分组）→ 优化（列剪裁 / Map 端聚合 / 合并小文件）→ 扩展（**UDF** / **UDAF**）→ 权限（角色）。

> [!tip] 复习建议
> 优先级：**1-7（架构与原理，必背）> 10.4（表/分区/桶操作，必背）> 10.6（JOIN 原理）> 9 / 12（数据类型与文件格式）> 10.7（优化参数）> 10.8（函数，查表即可）> 10.9 / 10.10（UDF 与权限）**。
> 动手清单：① 配一次 MySQL 元数据库；② 建一张分区表并做一次动态分区插入；③ 写一次 `LEFT OUTER JOIN` 替代 `NOT IN`。

## 目录概览

| 部分 | 覆盖编号 | 主题 |
|---|---|---|
| 第一部分 Hive 架构基础 | 1 - 12 | 定义、体系架构、与 Hadoop 关系、元数据、存储模型、与 RDBMS 对比、工作流程、环境搭建、数据类型、用户接口、元数据库、文件格式 |
| 第二部分 Hive 操作与编程 | 10.4 - 10.10 | 表/视图/索引/分区/桶、复合类型、JOIN、优化策略、内置函数、UDF/UDAF、权限控制 |

> [!warning] 编号说明
> 语料为纯文本抽取，**无 `<<<PAGE n>>>` 页码标记**，故标题只带章节编号、不带页码。
> 语料编号本身**从 `12.4` 直接跳到 `10.4`**（非本笔记折叠），且 **`10.6.1`、`10.7.2`、`10.9.2` 缺失**，已在对应位置与文末「未纳入源文件」中如实标注。

---

## 第一部分 Hive 架构基础

### 1 Hive定义

> [!note] 核心定义（两条，必背）
> ① **Hive 是建立在 Hadoop 上的数据仓库基础架构**。它提供有一系列的工具，**可以进行 ETL**；它是一种**可以存储、查询和分析存储在 Hadoop 中的大规模数据的机制**。
> ② **Hive 可以将结构化的数据映射为一张数据库表，并提供完整的 SQL 查询功能。**

- **Hive 定义了 HQL**；同时这个语言**也允许 MapReduce 开发者开发自定义的 mapper 和 reducer**，**来处理内建的 mapper 和 reducer 无法完成的分析工作**。

> [!tip] 记忆锚点
> Hive 的本质是「**翻译器 + 元数据管家**」：**它不存数据（数据在 HDFS），不算数据（计算靠 MapReduce），它只负责把 SQL 翻译成 MapReduce 并记住表长什么样。**

### 2 Hive的体系架构

**四大组成部分（原文归纳）**：**对外的界面或接口、中间件或服务端部分、底层驱动、元数据**。

| 层次 | 组成 | 说明 |
|---|---|---|
| **① 用户接口** | **CLI、Client、WUI** | 见下方详解 |
| **② 中间件** | **Thrift 接口** 和 **JDBC/ODBC 的服务端** | 跨语言访问能力 |
| **③ 底层驱动** | **HiveQL 编译器、优化器、执行引擎（执行器）** | 见下方详解 |
| **④ 元数据** | **MetaStore** | **Hive 将元数据存储在数据库中，如 MySQL 等** |

#### 2.1 三种用户接口

| 接口 | 说明 |
|---|---|
| **CLI** | **CLI 启动时，会同时启动一个 Hive 副本** |
| **Client** | **Hive 的客户端，用户连接在 Hive Server**。启动 Client 模式时，**需要指出 Hive Server 所在节点，并且该节点要启动 Hive Server** |
| **WUI** | **通过浏览器访问 Hive** |

#### 2.2 底层驱动的工作过程（必背）

**编译器、优化器、执行引擎完成 HQL 查询语句从词法分析、语法分析、编译、优化以及查询计划的生成。**

```text
1. 生成的查询计划存储在 HDFS 中
2. 随后由 MapReduce 调用执行
3. 执行引擎根据依赖关系，执行各种 MapReduce 任务
4. 一个 MapReduce 任务都被序列化到一个 plan.xml 文件中，然后加载到 job cache 中
5. 各部分解析 plan.xml（反序列化），并执行相关操作
6. 将结果放入临时的位置，再由 DML 转移到指定位置
```

> [!note] 关键细节
> **查询计划落盘在 HDFS，序列化形式是 `plan.xml`，执行前要加载到 job cache 并反序列化**——这是"Hive 查询慢"的一个结构性原因（相比直接写 MR）。

#### 2.3 架构图（文字还原）

```text
        JDBC/ODBC        JDBC/ODBC      Browser
             ↑                ↑             ↑
   CLI →  HiveServer        HWI           CLI
             ↓                ↓             ↓
          Driver           Driver         Driver
             ↓                ↓             ↓
MetaStore ------------------------------------------ MetaStore

                          Hadoop
```

> [!info] 建议复习原书图表：第 2 节「Hive 体系架构图」
> 核心结论：**无论从哪种用户接口进来（CLI / HiveServer / HWI），最终都汇聚到 `Driver`，而所有 Driver 共享同一个 `MetaStore`**；数据面则统一落到 Hadoop。
> 即：**Driver 是会话与查询的入口组件**（该组件**实现 session 的概念**，以处理和提供基于 JDBC/ODBC 执行以及 API 接口）。

#### 2.4 数据在哪、计算在哪

> [!note] 核心结论
> **Hive 的数据存储在 HDFS 中，大部分的查询由 MapReduce 完成。**
> **例外（必背）**：**包含 `*` 的查询，比如 `select * from tbl`，不会生成 MapReduce 任务。**

### 3 Hive和Hadoop的关系

- **Hadoop 和 Hive 都使用 UTF-8 编码。**

> [!warning] 易错点
> 编码一致（UTF-8）看似小细节，实则决定了**中文分区值、中文字段值在 Hive 与 Hadoop 之间传递不会乱码**。若数据文件本身是 GBK，Hive 读出来就是乱码——**Hive 不会帮你做编码转换**。

### 4 Hive的元数据存储

#### 4.1 元数据包含什么

**元数据包括：表的名字、表的列和分区及其属性、表的属性（是否为外部表等）、表的数据所在目录等。**

| 特性 | 说明 |
|---|---|
| 访问方式 | **通过 Thrift 接口进行修改和查询** |
| 服务对象 | **为编译器提供高效的服务** |
| 存放位置 | **存放在一个传统的 RDBMS，利用关系型模型进行管理** |
| 重要性 | **这个信息非常重要，所以需要备份，并且支持查询的可扩展** |

#### 4.2 为什么元数据必须放 RDBMS 而不是 HDFS（必背）

> [!note] 核心推理
> **由于 Hive 的元数据需要不断的更改、修改，而 HDFS 系统中的文件是多读少改的**——这显然**不能将 Hive 的元数据存储在 HDFS 中**，因此存放在 RDBMS 中。
> 记法：**元数据 = 高频随机读写 → RDBMS；数据本体 = 一次写入多次读取 → HDFS。**

#### 4.3 三种部署模式

| 模式 | 结构 | 用途 |
|---|---|---|
| **a. 单用户模式** | 连接到 **In-memory 数据库 Derby**，**在和 Hive 同一个 JVM 中嵌入 Derby**；`Driver → Metastore → Derby` | **一般用于 Unit Test** |
| **b. 多用户模式（本地模式）** | **通过网络连接到一个 RDBMS**；**JVM 与数据库分离**（多个 Hive Service JVM 的 Metastore 连到同一个 DB） | **最常用模式** |
| **c. 远程服务器模式** | **在服务器端启动 MetaStoreServer，客户端利用 Thrift 协议通过 MetaStoreServer 访问元数据** | **用于非 Java 客户端访问元数据库** |

> [!tip] 三种模式速判
> 看 **Derby 还是独立 DB**、**JVM 与 DB 是否分离**、**有没有独立的 MetaStoreServer 进程** 这三个点即可区分。

### 5 Hive的数据存储格式

#### 5.1 基本事实

- **Hive 没有专门的数据存储格式，也没有为数据建立索引**，用户可以非常自由地组织 Hive 中的表，**只需要在创建表的时候告诉 Hive 数据中的列分隔符和行分隔符，Hive 就可以解析数据**。

**用户定义数据格式需要指定三个属性**：

| 属性 | 常用值 |
|---|---|
| **列分隔符** | 通常为 `"\t"`、`"\x001"` |
| **行分隔符** | `"\n"` |
| **读取文件数据的方法** | Hive 中默认有三个文件格式：**TextFile、SequenceFile、RCFile** |

> [!warning] 易错点：加载 ≠ 转换
> **由于加载过程中不需要从用户数据到 Hive 定义的数据格式转换，因此 Hive 在加载过程中不会对数据本身进行任何修改，而只是将数据内容复制或移动到相应的 HDFS 目录中。**
> 这就是 Hive 的 **"读时模式（Schema on Read）"**：**写时不校验、读时才解析**。因此**脏数据会在查询时才报错，而不是在装载时报错**。

#### 5.2 四种数据模型

**Hive 中包含以下数据模型：Table、External Table、Partition、Bucket。**

| 模型 | 说明 | HDFS 表现 |
|---|---|---|
| **Table** | 和数据库中的 table 概念类似，**每一个 Table 都有一个对应的目录存储数据** | 例如 `/warehouse/xxxx`；**`warehouse` 是在 `hive-site.xml` 中由 `${hive.metastore.warehouse.dir}` 指定的数据仓库目录**，所有 Table 数据都保存在这个目录中 |
| **Partition** | 对应于数据库中 Partition 列的**密集索引**，但**组织方式不同** | **表中的一个 Partition 对应于表下的一个目录**，所有 Partition 的数据都存储在对应的目录中 |
| **Bucket** | **对指定列计算 hash，根据 hash 值切分数据，目的是为并行** | **每一个 Bucket 对应一个文件** |
| **External Table** | **指向已经在 HDFS 中存在的数据**，可以创建 Partition | 数据留在 LOCATION 指定路径 |

**Partition 目录示例**：`xiaojun` 表含 `dt` 和 `city` 两个 Partition：

```text
dt=20100801, city=US  →  /warehouse/xiaojun/dt=20100801/city=US
```

**Bucket 文件示例**：将 `user` 列分散至 32 个 bucket，先对 `user` 列的值计算 hash：

```text
hash 值为 0  →  /warehouse/xiaojun/dt=20100801/city=US/part-00000
hash 值为 20 →  /warehouse/xiaojun/dt=20100801/city=US/part-00020
```

> [!warning] 原文矛盾标注
> 原文写「对应于 `dt=20100801`，`city=CA` 的 HDFS 子目录为：`/warehouse/xiaojun/dt=20100801/city=US`」——**`city=CA` 却对应 `city=US` 目录，属原文笔误**。按 Partition 目录命名规则，应为 `/warehouse/xiaojun/dt=20100801/city=CA`。

#### 5.3 内部表（Table）vs 外部表（External Table）

| 对比项 | **Table（内部表）** | **External Table（外部表）** |
|---|---|---|
| 创建与加载 | **创建过程和数据加载过程（可以在同一个语句中完成）** | **只有一个过程，加载数据和创建表同时完成** |
| 数据位置 | **在加载数据的过程中，实际数据会被移动到数据仓库目录中**；之后对数据的访问将**直接在数据仓库目录中完成** | **实际数据存储在 LOCATION 后面指定的 HDFS 路径中，并不会移动到数据仓库目录中** |
| 删除表 | **表中的数据和元数据将会被同时删除** | **仅删除元数据，表中的数据不会被真正删除** |
| 元数据结构 | 二者**在元数据的组织上是相同的** | 同左；**实际存储则存在较大的差异** |

> [!tip] 选型规则
> **数据由 Hive 全生命周期管理 → 内部表；数据可能被其他程序（Spark / MR / 导入工具）共享、不能因删表而丢失 → 外部表。**
> 生产实践中**外部表更常用**（多引擎共享同一份 HDFS 数据）。

### 6 Hive和RDBM的比较

| 对比项 | **Hive** | **RDBMS** |
|---|---|---|
| 查询语言 | **HQL** | **SQL** |
| 数据格式 | **用户定义** | **系统决定** |
| 数据更新 | **不支持** | **支持** |
| 索引 | **无** | **有** |
| 执行延迟 | **高** | **低** |
| 可扩展 | **高** | **低** |
| 数据规模 | **大** | **小** |

**两条引申结论**：

1. **数据更新**：**Hive 针对数据仓库**，因此 **Hive 不支持对数据的改写和添加**，**所有的数据在数据加载时候确定好的**。
2. **不适合在线查询**：**由于数据的访问延迟较高（导致高的原因是 MapReduce 框架，MapReduce 本身具有较高延迟），决定了 Hive 不适合在线数据查询。**

> [!warning] 易错点
> 延迟高的**根因是 MapReduce 框架本身**（作业启动、shuffle、落盘），**不是** Hive 解析慢。这也是后来 Hive on Tez / Spark 出现的动机。

### 7 Hive工作流程

**工作流程九步（文字还原）**：

```text
1.  UI         --1.executeQuery---->  Driver
2.  Driver     --2.getPlan---------->  Compiler
3.  Compiler   --3.getMetaData----->  MetaStore
4.  MetaStore  --4.sendMetaData---->  Compiler
5.  Compiler   --5.sendPlan-------->  Driver
6.  Driver     --6.executePlan----->  Execution Engine
7.  Execution Engine --6.1.executeJob--> JobTracker
8.  JobTracker --6.2.jobDone------->  Execution Engine
9.  Hive       --7.sendResults----->  ... ；UI <--8.fetchResult-- Driver
                                       --9.fetchResult--------> Data Nodes
```

> [!note] 一句话总结（原文原话）
> **Hive 的入口是 Driver，执行的 SQL 首先提交到 Driver 驱动，然后调用 COMPILER 解释驱动，最终解释成 MapReduce 任务执行，最后将结果返回。**

> [!info] 建议复习原书图表：第 7 节「Hive 工作流程图」
> 核心结论：**Driver 是整个流程的中枢**——它一头接 UI，一头接 Compiler（编译期）和 Execution Engine（运行期），并**在编译阶段与 MetaStore 交互取元数据**；**Hadoop 侧的 6.3 dfs operations 走 NameNode，9.fetchResult 直接读 Data Nodes**——即**结果读取不经过 NameNode 中转**。

### 8 环境搭建

**第 1 步：解压，并设置环境变量 `/etc/profile`**

```bash
# hive
export HIVE_HOME=/opt/modules/hive-0.9.0

export PATH=$JAVA_HOME/bin:$HADOOP_HOME/bin:$FLUME_HOME/bin:$OOZIE_HOME/bin:$M2_HOME/bin:$SQOOP_HOME/bin:$ANT_HOME/bin:$PIG_HOME/bin:$HIVE_HOME/bin:$PATH
```

**第 2 步：配置 `hive-default.xml` 和 `hive-site.xml`**

- **复制 `hive-default.xml.template`，分别命名为 `hive-default.xml` 和 `hive-site.xml`**。

**第 3 步：复制 `hive-env.sh.template` 命名为 `hive-env.sh`**

**第 4 步：验证**

```bash
hive            # 输入 hive，进入提示输入
hive> show tables;
OK
Time taken: 2.739 seconds
```

> [!note] 版本信息
> 原文环境为 **Hive 0.9.0**（见 `HIVE_HOME=/opt/modules/hive-0.9.0`）。后面 10.6 提到 `CROSS JOIN` 是 **as of Hive 0.10**，10.10 提到**权限的元数据控制从 0.10 版本起**——可据此判断本节环境早于 0.10。

### 9 Hive数据类型

> [!abstract] 本节主线
> **原子类型（8 种）+ 复杂类型（ARRAY / MAP / STRUCT）+ 隐式转换规则 + CAST 显式转换。**

#### 9.1 基本数据类型

**Hive 支持原子和复杂数据类型，原子数据类型包括数值、布尔类型和字符串类型；复杂的类型包括数组、映射和结构。**

| 数据类型 | 所占字节 / 范围 |
|---|---|
| **TINYINT** | **1 byte，-128 ~ 127** |
| **SMALLINT** | **2 byte，-32,768 ~ 32,767** |
| **INT** | **4 byte，-2,147,483,648 ~ 2,147,483,647** |
| **BIGINT** | **8 byte，-9,223,372,036,854,775,808 ~ 9,223,372,036,854,775,807** |
| **BOOLEAN** | **true / false** |
| **FLOAT** | **4 byte 单精度** |
| **DOUBLE** | **8 byte 双精度** |
| **STRING** | **字符串** |

#### 9.2 复杂类型

| 数据类型 | 描述 | 示例 |
|---|---|---|
| **ARRAY** | **一组有序字段，字段类型必须相同** | `array(1,2)` |
| **MAP** | **一组无序的键/值对。键的类型必须是原子的，值可以是任何类型。同一个映射的键的类型必须相同，值的类型也必须相同** | `map('a','b',1,2)` |
| **STRUCT** | **一组命名的字段，字段的类型可以不同** | `struct('a',1,1.0)` |

**复杂数据类型的声明必须用尖括号指明其中数据字段的类型**：

```sql
CREATE TABLE complex (
    col1 ARRAY<INT>,
    col2 MAP<STRING, INT>,
    col1 STRUCT<a:STRING, b:INT, c:DOUBLE>
);
```

> [!warning] 原文笔误
> 上例第三列列名又写成了 `col1`（与前两列重复）。**同一表中列名不可重复**，实际应为 `col3`。

#### 9.3 类型转换

**Hive 的原子数据类型是可以进行隐式类型转换的**——例如某表达式使用 INT 类型，**TINYINT 会自动转换为 INT 类型**，**但 Hive 不会进行反向转化**（INT 不会自动转换为 TINYINT，**它会返回错误，除非使用 CAST 操作**）。

**隐式转换规则（四条，必背）**：

| # | 规则 |
|---|---|
| a | **任何整数类型都可以隐式转换为一个范围更广的类型** |
| b | **所有整数类型、FLOAT 和 String 类型都可以隐式转换为 DOUBLE** |
| c | **TINYINT、SMALLINT、INT 都可以转换为 FLOAT** |
| d | **BOOLEAN 类型不可以转换为任何其他的类型** |

**显式转换**：

```sql
CAST('1' AS INT)   -- 将字符串转换为 INT；如果转换失败，则表达式返回空值 NULL
```

### 10 Hive用户接口

| 模式 | 启动方式 | 说明 |
|---|---|---|
| **① 命令行模式** | `./hive` 直接执行；或 `hive --service cli` 直接执行命令 | — |
| **② Web 模式** | **`hive --service hwi`** 启动，之后通过浏览器访问，**默认端口 9999** | 例：`http://192.168.179.130:9999/hwi/` |
| **③ 远程服务（JDBC 等访问）** | **`hive --service hiveserver -p 10001`** | 之后可通过 JDBC 连接访问 Hive |

```java
Connection conn = DriverManager.getConnection("jdbc:hive://192.168.153.100:10001/default");
```

> [!note] 端口记忆
> **HWI = 9999**；**HiveServer（JDBC）= 10001**（`-p` 可改）。

### 11 Hive元数据库

**Hive 默认将元数据存储在 Derby 上**；**Derby 只允许一个会话连接，适合测试**，所以**生产使用 MySQL**。

#### 11.1 MySQL 的启动、停止和重启

```bash
sudo /etc/init.d/mysqld restart
sudo /etc/init.d/mysqld start
sudo /etc/init.d/mysqld stop
```

#### 11.2 为 Hive 建立 MySQL 账户并赋权

```sql
mysql> CREATE USER 'hive' IDENTIFIED BY 'hive';
Query OK, 0 rows affected (0.00 sec)

mysql> GRANT ALL PRIVILEGES ON *.* TO 'hive'@'%' WITH GRANT OPTION;
Query OK, 0 rows affected (0.00 sec)

mysql> flush privileges;
Query OK, 0 rows affected (0.00 sec)
```

#### 11.3 解除 MySQL 只允许本地登录的限制

- **默认情况下，MySQL 只允许本地登录，所以需要修改配置文件将地址绑定注释**。
- **首先通过 `sudo mysql --help | grep my.cnf` 找到 my.cnf 位置**：

```text
/etc/mysql/my.cnf /etc/my.cnf ~/.my.cnf
```

- **MySQL 会依次查找这些文件，没有就下一个**。

```bash
service mysqld restart
```

#### 11.4 建立 Hive 专用元数据库

- **首先进入 11.2 建立的 hive 用户**，**其次 `create database hive;`**

#### 11.5 在 `hive-site.xml` 增加配置

```xml
<?xml version="1.0"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>

<configuration>
    <property>
        <name>hive.metastore.local</name>
        <value>true</value>
    </property>
    <property>
        <name>javax.jdo.option.ConnectionURL</name>
        <value>jdbc:mysql://192.168.11.157:3306/hive?characterEncoding=UTF-8</value>
    </property>
    <property>
        <name>javax.jdo.option.ConnectionDriverName</name>
        <value>com.mysql.jdbc.Driver</value>
    </property>
    <property>
        <name>javax.jdo.option.ConnectionUserName</name>
        <value>hive</value>
    </property>
    <property>
        <name>javax.jdo.option.ConnectionPassword</name>
        <value>mysql</value>
    </property>
</configuration>
```

**步骤收尾**：

| 步骤 | 操作 |
|---|---|
| f | **将 MySQL 的 JDBC jar 复制到 Hive 的 lib 目录下** |
| g | **启动 Hive：`hive`** |
| h | **查看 MySQL 数据库：`mysql> show TBLS;`** → **元数据已经建立** |

> [!warning] 原文不一致标注
> 11.2 创建用户时密码设为 **`'hive'`**（`IDENTIFIED BY 'hive'`），而 11.5 配置里 `ConnectionPassword` 写的是 **`mysql`**。**二者必须一致**，否则连接失败。

### 12 Hive的文件格式

#### 12.0 四种文件格式总览

**支持四种文件格式：TextFile、SequenceFile、RCFile 和自定义。**

| 属性 | **TextFile** | **SequenceFile** | **RCFile** |
|---|---|---|---|
| **DataType** | **Text Only** | **Text/Binary** | **Text/Binary** |
| **Internal Storage Order** | **Row-based** | **Row-based** | **Column-Based** |
| **Compression** | **File Based** | **Block Based** | **Block Based** |
| **Splitable** | **YES** | **YES** | **Y** |
| **Splitable After Compression** | **No** | **YES** | **Y** |

**关键使用规则**：

| # | 规则 |
|---|---|
| 1 | **TextFile 是默认格式，建表时不指定则为该格式**；**导入数据时会直接把数据文件复制到 HDFS 上进行处理，可以从本地直接导入** |
| 2 | **SequenceFile 和 RCFile 格式的表不能直接从本地导入数据**——**数据先要导入到 TextFile 格式表中，然后再从 TextFile 表中 INSERT 到 SequenceFile 和 RCFile 表中** |
| 3 | **当用户数据文件格式不能被 Hive 识别，可以自定义格式文件**，**通过实现 InputFormat 和 OutputFormat 来自定义输入输出格式** |

> [!note] 行存 vs 列存的取舍（原文论证）
> - **行存储（基于 HDFS）具备快速数据加载和动态负载均衡的能力**，因为**行存储保证了相同记录的所有域在同一个集群节点**。
> - **但它不能满足快速的查询响应时间的要求**：**当查询仅仅针对所有列的少数几个列时，它就不能跳过不需要的列，直接定位到所需的列**。
> - **存储空间利用上也存在瓶颈**：**由于数据表中包含不同类型、不同数据值的列，行存储不易获取一个高压缩比**。
> - **基于列混合的思想是：先按行把数据划分为多个 row group，在 row group 中对每个列分别进行存储。**（这就是 RCFile 的核心思想。）

#### 12.1 TextFile格式

- **TextFile 不做数据压缩，磁盘开销大**。
- **可结合 Gzip，但使用这种压缩，Hive 不会对数据进行切分，从而无法进行并行操作。**

```sql
hive> CREATE TABLE text_file(str String) STORED AS TEXTFILE;
OK
Time taken: 0.271 seconds

hive> select * from text_file;
OK
Time taken: 0.211 seconds

hive> LOAD DATA LOCAL INPATH 'derby.log' INTO TABLE text_file;
Copying data from file:/home/Hadoop/derby.log
Copying file: file:/home/Hadoop/derby.log
Loading data to table default.text_file
OK
Time taken: 0.208 seconds
```

> [!warning] 易错点：Gzip + TextFile = 失去并行度
> Gzip 不可切分 → **一个压缩文件只能由一个 Map 处理**。想既压缩又可切分，应选 **SequenceFile（BLOCK 压缩）** 或 **RCFile**（见上表 "Splitable After Compression"）。

#### 12.2 SequenceFile格式

- **SequenceFile 是 Hadoop 提供的一种二进制文件格式，它可分割、可压缩**。
- **SequenceFile 支持三种压缩选择：NONE、RECORD、BLOCK**。
- **Record 压缩效率低，一般建议使用 Block 压缩**。

```sql
hive> create table sequence_file(str STRING) stored as sequencefile;
OK
Time taken: 4.776 seconds

hive> set hive.exec.compress.output=true;      -- 输出使用压缩
hive> set io.seqfile.compression.type=BLOCK;   -- 输出使用的压缩格式
hive> insert overwrite table sequence_file select * from sequence_file;
```

> [!note] `INSERT INTO` vs `INSERT OVERWRITE`（必背）
> | 语句 | 语义 |
> |---|---|
> | **`INSERT INTO`** | **增加数据** |
> | **`INSERT OVERWRITE`** | **删除原有数据然后再新增数据**；**如果有分区，那么只会删除指定分区数据，其他分区数据不受影响** |
>
> 另注：**执行 INSERT 会启动 MapReduce 任务插入数据**。

#### 12.3 RCFile文件格式

**RCFile 是 Facebook 开发的，集行存储和列存储优点于一身，压缩率更高，读取更快。它是一种行列存储相结合的方式。**

| # | 要点 |
|---|---|
| 1 | **首先，将数据按行分块，保证同一个 Record 在一个块上，避免读一个记录需要读取多个 Block** |
| 2 | **设计结构遵循"先水平划分，再垂直划分"的设计理念**：**RCFile 保证同一行的数据位于同一节点，因此元组重构的开销很低**；**其次，像列存储一样，RCFile 能够利用列维度的数据压缩，并能跳过不必要的列读取** |

**结构示意（原文 ASCII 图还原）**：

```text
Relation                         RCFile
A    B    C   D
100 111 121 131 ┐
102 112 122 132 ├---> Row Group 1 ---> 16 bytes sync | metadata header
103 113 123 133 ┘     Row Group 2        101,102,103
...                   Row Group n        111,112,113
                                         121,122,123
                                         ...
```

##### 12.3.1 数据格式

- **RCFile 基于 HDFS 架构，表格占用多个 HDFS 块**。
- **每个 HDFS 块中，RCFile 以行组为基本单位来组织记录**，**一个 HDFS 块被划分为多个行组**。
- **对于一张表，所有行组大小都相同**。

**一个行组包括三个部分**：

| 部分 | 内容 |
|---|---|
| **① 同步标识**（行组头部） | **主要用于分割块中两个连续行组** |
| **② 元数据头部** | **用于存储行组单元的信息**，包括**行组中的记录数、每个列的字节数、列中每个域的字节数** |
| **③ 表格数据段** | **实际的列存储数据**；**在该部分中，同一列的所有域顺序存储** |

##### 12.3.2 压缩方式

- **RCFile 的每个行组中，元数据头部和表格数据段分别进行压缩**。
- **对于所有元数据头部，RCFile 使用 RLE 压缩**。
- **表格数据不会作为整个单元来压缩**——**每个列被独立压缩（GZip）**。
- **GZip 获得更好的压缩比**；**当处理一个行组时，由于每个列分开压缩，可以不必解压所有列**。

##### 12.3.3 数据追加

- **RCFile 不支持任意方式的数据写操作，仅提供一种追加操作**——**这是因为底层的 HDFS 当前仅仅支持数据追加写文件尾部**。

##### 12.3.4 数据读取和 Lazy 解压

- **在 MapReduce 中，Mapper 顺序处理 HDFS 的每个行组**。
- **当处理一个行组时，RCFile 无须将行组全部内容读取到内存**，**相反，它仅仅读元数据头部和给定查询需要的列**，因此**它可以跳过不必要的列**。

**示例**：

```sql
-- table1(c1,c2,c3,c4)
select c1 from table1 where c4=1;
```

- **对于每个行组，只读取 c1 和 c4 列的内容**。
- **元数据头部和需要的列数据加载到内存后需要解压**；**元数据头部总会解压并在内存中维护，直到 RCFile 处理下一个行组**。

> [!note] 核心考点：Lazy 解压（必背）
> **RCFile 使用 Lazy 解压技术**——**不会在内存中直接解压，直到 RCFile 决定列中数据真正对查询执行有用**。
> **由于查询使用各种 where 条件，如果一个 where 条件不能被行组中所有记录满足，RCFile 将不解压 where 条件中不满足的列。**
> 例：上述查询中，**所有行组中的列 c4 都解压了**；然而，**对于一个行组，如果列 c4 中没有值为 1 的域，就无须解压列 c1**。

##### 12.3.5 行组大小

- **RCFile 保持行组够大且大小可变**。
- **行组大，压缩效率比行组小时高**；**行组大加大压缩比，当行组大小超过 4MB，数据的压缩比将趋于一致**。
- **但行组变大导致解压性能低，且占用更大内存**。

```sql
hive> create table rc_file(str String) stored as rcfile;
```

> [!tip] 行组大小取舍
> **4MB 是压缩比的拐点**：再大也不涨压缩比，却会更吃内存、解压更慢。这是 RCFile 调参的关键数字。

#### 12.4 自定义文件格式

**通过实现 InputFormat 和 OutputFormat 来自定义输入输出格式**：

```sql
hive> create table user_def(str String) stored as
hive> INPUTFORMAT 'org.apache.hadoop.hive.contrib.fileformat.base64.Base64TextInputFomrat'
hive> OUTPUTFORMAT 'org.apache.hadoop.hive.contrib.fileformat.base64.Base64TextOutputFomrat';
```

- 先有一个**通过 base64 加密的文件 `base64.txt`**，可以导入上述表：

```sql
hive> LOAD DATA LOCAL INPATH 'base64.txt' INTO TABLE user_def;
```

> [!warning] 原文笔误
> 类名 `Base64TextInputFomrat` / `Base64TextOutputFomrat` 中的 **`Fomrat` 应为 `Format`**（`InputFormat` / `OutputFormat`）。**写错类名会直接导致建表/查询失败。**

---

## 第二部分 Hive 操作与编程（10.4 - 10.10）

> [!abstract] 本部分主线
> 从「**怎么建表**」（10.4）→「**复杂数据怎么存**」（10.5）→「**多表怎么 JOIN**」（10.6）→「**怎么跑得快**」（10.7）→「**没有的函数怎么办**」（10.8/10.9）→「**谁能看什么**」（10.10）。
> 硬骨头是 **10.4.4 动态分区** 与 **10.6.2 JOIN 原理**——这两节决定了你写出的 HQL 是"能跑"还是"能上生产"。

### 10.4 Hive操作

#### 10.4.1 表操作

##### 10.4.1.1 创建表（完整语法）

```sql
CREATE [EXTERNAL] TABLE [IF NOT EXISTS] table_name
[(col_name data_type [COMMENT col_comment], ...)]
[COMMENT table_comment]
[PARTITIONED BY (col_name data_type [COMMENT col_comment], ...)]
[CLUSTERED BY (col_name, col_name, ...)
[SORTED BY (col_name [ASC|DESC], ...)]
INTO num_buckets BUCKETS]
[ROW FORMAT row_format]
[STORED AS file_format]
[LOCATION hdfs_path]
```

| 关键字 | 说明 |
|---|---|
| **CREATE TABLE** | 创建一个指定名字的表；**如果相同名字的表存在，则抛出异常**，**可以使用 `IF NOT EXISTS` 忽略这个异常** |
| **EXTERNAL** | **创建一个外部表，在建表的同时指定指向一个实际数据路径的 LOCATION** |
| **COMMENT** | 注释 |
| **LIKE** | **允许用户复制现有的表结构，但是不复制数据** |
| **PARTITIONED BY** | **分区，每个分区单独存储在一个目录下** |
| **CLUSTERED BY** | **表和分区都可以对某个列进行 CLUSTERED BY 操作，将若干个列放入一个桶中** |
| **ROW FORMAT** | **建表时可以指定自定义 SerDe 或自带 SerDe**。**Hive 通过 SerDe 确定表的具体列的数据**。**表名和列名不区分大小写，SerDe 和属性名区分**。如果没有指定 ROW FORMAT 或 ROW FORMAT DELIMITED，**将会使用自带的 SerDe**。用户在指定表的列的同时也会指定自定义的 SerDe |

> [!warning] 易错点：大小写规则不对称
> **表名、列名不区分大小写；SerDe 名和属性名区分大小写。** 混用是常见的建表失败原因。
> 另：原文把 COMMENT 拼成 **`COMMET`**（笔误）。

##### 10.4.1.2 内部表与外部表（操作视角）

| 类型 | 定义 | 删除表现象 |
|---|---|---|
| **内部表** | **Hive 创建并通过 `LOAD DATA INPATH` 导入数据，数据和表结构保存在一起的表** | **通过 `DROP TABLE` 删除表结构时，数据也会删除** |
| **外部表** | **在表结构创建以前，数据已经保存在 HDFS 中**；**通过创建表结构，将数据格式化到表的结构里** | **删除表时，仅删除表的元数据，不删除 HDFS 上文件** |

##### 10.4.1.3 DDL 实操示例

```sql
-- ① 创建表
CREATE TABLE IF NOT EXISTS table1
( id   INT    COMMENT 'comment1',
  name STRING COMMENT 'comment2',
  no   INT    COMMENT 'comment3');

-- ② 创建外部表
CREATE EXTERNAL TABLE IF NOT EXISTS table2
( id   INT    COMMENT 'comment1',
  name STRING COMMENT 'comment2',
  no   INT    COMMENT 'comment3');

-- ③ 删除表
DROP TABLE tableName;

-- ④ 改表结构（增加列）
ALTER TABLE table2 ADD Columns(
    data_time STRING COMMENT 'comment1',
    password  STRING COMMENT 'comment2'
);

-- ⑤ 修改表名
ALTER TABLE table2 RENAME to table3;

-- ⑥ 创建与已知表相同结构的表
create table copy_table2 like table2;
```

##### 10.4.1.4 查询表

```sql
SELECT [ALL | DISTINCT] select_expr, select_expr, ...
FROM table_reference
[WHERE where_condition]
[GROUP BY col_list]
[CLUSTER BY col_list
  | [DISTRIBUTE BY col_list] [SORT BY col_list]
]
[LIMIT number]
```

| 查询 | 是否生成 MapReduce | 说明 |
|---|---|---|
| **`select * from table1;`** | **没有开启 MapReduce 任务** | **`select *` 是唯一没把 Hive 查询语句解释为 MapReduce 任务执行的** |
| **`select name from table1;`** | **被解释为一个 MapReduce 任务** | 指定了具体列 |

**1) WHERE 查询**

```sql
SELECT * FROM sales WHERE amount > 10 AND region = "beijing";
```

> [!warning] 易错点
> **Hive 不支持在 WHERE 子句中使用 IN、EXIST 或子查询。** 需要用 JOIN / LEFT SEMI JOIN 改写（见 10.6.3）。

**2) ALL 和 DISTINCT 选项**

- **ALL 和 DISTINCT 用来区分对重复记录的处理**。**默认是 ALL，表示查询所有记录**；**DISTINCT 表示去掉重复的记录**。

```sql
SELECT age, grade FROM table1;          -- 等价于
SELECT ALL age, grade FROM table1;
SELECT DISTINCT age, grade FROM table1; -- 去掉 age、grade 的重复记录
```

**3) 基于 Partition 的查询（分区剪枝）**

- **如果一个表使用 Partition By 子句建表，查询就可以利用分区剪枝的特性，只扫描一个表中它关心的那一部分**。
- **Hive 当前的实现是：只有分区断言出现在离 FROM 子句最近的那个 WHERE 子句中，才会启用分区剪枝。**

```sql
SELECT page_view.* FROM page_views
WHERE page_views.date >= '2013-08-01' AND page_views.date <= '2013-08-31';
```

> [!warning] 易错点：分区剪枝的触发条件很苛刻
> **分区条件必须写在"离 FROM 最近的那个 WHERE"里**——一旦被包进子查询外层、或经过 OR 变形，剪枝可能失效，**全表扫描随之而来**。
> 另：原文示例注释写「以下语句只会读取分区为 `'2013-08-01'` 的数据」，但 SQL 条件是 **`>= '2013-08-01' AND <= '2013-08-31'`**（一整个 8 月）。**注释与 SQL 不符，以 SQL 为准：读取的是 8 月全月分区。**

**4) HAVING 子句转换**

- **Hive 不支持 HAVING 子句，可以将 HAVING 子句转换为一个子查询。**

```sql
-- 不支持：
SELECT col1 FROM table1 GROUP BY col1 HAVING SUM(col2) > 10

-- 改写为：
SELECT col1 FROM (
    SELECT col1, SUM(col2) AS col2sum FROM table1 GROUP BY col1
) table2 WHERE table2.col2sum > 10;
```

**5) LIMIT 限制查询**

- **LIMIT 可以限制查询记录数，查询的结果是随机选择的**。

```sql
SELECT * FROM table1 LIMIT 5;                    -- 随机查询 5 条记录

SET mapred.reduce.tasks = 1                      -- 设置 reduce 的个数
SELECT * FROM sales SORT BY amount DESC LIMIT 5; -- 查询前 5 个销售代表
```

**6) 正则表达式查询**

- **SELECT 语句可以使用正则表达式做列选择**，下面的语句**用来查询除了 `datetime` 和 `month` 之外的所有列**：

```sql
SELECT `(datetime|month)?+.+` FROM sales;
```

**7) Group By 分组查询**

- **可以同时做多个聚合操作，但是不能有两个聚合操作有不同的 DISTINCT 列。**

```sql
-- 合法：两个 DISTINCT 都作用在 userid 上
INSERT OVERWRITE TABLE group_gender_agg
SELECT group_test.gender, count(DISTINCT group_test.userid), count(*), sum(DISTINCT group_test.userid)
FROM group_test
GROUP BY group_test.gender;

-- 不合法：一个 DISTINCT userid、一个 DISTINCT ip
SELECT group_test.gender, count(DISTINCT group_test.userid), count(*), count(DISTINCT group_test.ip)
FROM group_test
GROUP BY group_test.gender;
```

**8) ORDER BY 排序查询**

- **ORDER BY 会对输入做全局排序，因此只有一个 Reduce**（**多个 Reduce 无法保证有序**），**会导致当输入规模较大时，需要较长的时间**。
- **使用 ORDER BY 查询的时候，为了优化查询速度，使用 `hive.mapred.mode` 属性**：

```sql
hive.mapred.mode=strict;
```

- **在该模式下，必须指定 LIMIT，否则报错**。
- **原因**：**ORDER BY 状态下，所有数据会到一台服务器进行 Reduce 操作，即只有一个 Reduce**；**如果在数据量大的情况下会出现无法输出结果的情况**；**如果进行 `limit n` 限制，只有 `n * map number` 条记录而已**。

> [!warning] 核心考点：ORDER BY 的性能陷阱
> **全局排序 = 单 Reduce = 单点瓶颈。** 数据量大时要么 `SORT BY` 局部排序 + 归并，要么必须加 `LIMIT`。
> 记忆公式：**strict 模式下 ORDER BY 必须带 LIMIT，且进入 Reduce 的数据量约为 `n × map 数`。**

**9) SORT BY 查询**

- **SORT BY 不受 `hive.mapred.mode` 的值是否为 strict 和 nostrict 影响**。
- **SORT BY 的数据只能保证在同一个 Reduce 中的数据可以按指定字段排序**。
- **使用 SORT BY 可以指定执行的 Reduce 个数（`set mapred.reduce.tasks=<number>`），这样可以输出更多的数据**。
- **对输出的数据再执行归并排序，即可得到全部结果**。

```sql
hive> hive.mapred.mode=strict;
hive> SELECT * FROM group_test SORT BY userid;
```

**10) DISTRIBUTE BY 查询**

- **按照指定的字段对数据划分到不同的输出 Reduce 文件中**。

```sql
INSERT OVERWRITE LOCAL DIRECTORY '/home/hadoop/test.txt'
SELECT * FROM test ORDER BY name DISTRIBUTE BY length(name);
```

- 此方法**根据 name 的长度划分到不同的 Reduce 中，最终输出到不同的文件中**；**`length` 是内建函数，也可以指定其他的函数或使用自定义函数**。

**11) CLUSTER BY 查询**

- **CLUSTER BY 除了具有 DISTRIBUTE BY 的功能外，还兼具 SORT BY 的功能。**

> [!note] 三个 BY 的对比（必背）
> | 语句 | 作用 | 全局有序？ |
> |---|---|---|
> | **ORDER BY** | 全局排序 | ✅ 但**只有 1 个 Reduce**，大数据量会挂 |
> | **SORT BY** | **每个 Reduce 内部排序** | ❌ 局部有序 |
> | **DISTRIBUTE BY** | **按字段把数据分到不同 Reduce**（只管分，不管序） | ❌ |
> | **CLUSTER BY** | **DISTRIBUTE BY + SORT BY**（既分又排，**只能升序**） | ❌ 局部有序 |

##### 10.4.1.5 数据加载（LOAD）

**Hive 装载数据没有做任何转换，加载到表中的数据只是进入相应的配置单元表的位置移动数据文件。**

```sql
LOAD DATA [LOCAL] INPATH 'filepath' [OVERWRITE]
INTO TABLE tablename [PARTITION (partcol1=val1, partcol2=val2...)]
```

| # | 规则 |
|---|---|
| ① | **LOAD 操作只是单纯复制/移动操作，将数据文件移动到 Hive 表对应的位置** |
| ② | **filePath 可以是以下类型**：**相对路径 `project/data1`**；**绝对路径 `/user/hive/project/data1`**；**包含模式的完整 URI `hdfs://namenode:9000/user/hive/project/data1`** |
| ③ | **加载的目标可以是一个表或分区**；**如果表包含分区，必须指定每个分区的分区名**；**filepath 可以引用一个文件或目录**，**如果引用目录，Hive 将目录中所有文件移动至所对应的目录中** |
| ④ | **指定 LOCAL**：**LOAD 会去查找本地文件系统的 filepath**，**LOAD 命令会将 filepath 中的文件复制到目标文件系统中**；**目标文件系统由表的位置属性决定**，**被复制的数据文件移动到表的数据对应的位置** |
| ⑤ | **没有指定 LOCAL 的情况下**：**如果 filepath 指向一个完整的 URI，Hive 会直接使用这个 URI**；否则**如果没有指定 schema，Hive 会使用在 Hadoop 配置文件中定义的 Schema**（**`fs.default.name` 指定了 NameNode 的 URI**）；**如果路径不是绝对的，Hive 相对于 `/user/` 解释** |
| ⑥ | **如果目标表（分区）已经有一个文件，并且文件名和 filepath 中的文件名冲突，现有的文件会被新文件所替代**；**从本地导入数据到表格并追加原表**；**如果使用 OVERWRITE，则不是追加，而是删除目标表中的内容，然后再将 filepath 中内容添加到目标表中** |

```sql
LOAD DATA LOCAL INPATH '/tmp/pv_2012_06_us.txt'        INTO TABLE table2;  -- 本地
LOAD DATA       INPATH '/user/hive/input/pv_2012_06_us.txt' INTO TABLE table2;  -- HDFS
```

##### 10.4.1.6 表插入（INSERT）

```sql
INSERT [OVERWRITE] TABLE tablename
[PARTITION(partcol1=val1, partcol2=val2)] select_statement FROM from_statement
```

**单表插入**：

```sql
INSERT OVERWRITE TABLE insert_table SELECT * FROM table2;
-- 创建一个表 insert_table，表结构和 table2 相同，把 table2 的数据插入进去
```

**多表插入（一次扫描，多次输出）**：

```sql
-- 写法一：FROM 前置
FROM table_name
INSERT OVERWRITE TABLE tablename1 [PARTITION(...)] select_statement1
INSERT OVERWRITE TABLE tablename2 [PARTITION(...)] select_statement2

-- 写法二：FROM 后置（等价）
INSERT OVERWRITE TABLE tablename1 [PARTITION(...)] select_statement1 FROM table_name
INSERT OVERWRITE TABLE tablename2 [PARTITION(...)] select_statement2 FROM table_name
```

```sql
FROM test_table
INSERT OVERWRITE TABLE test_insert1 SELECT key
INSERT OVERWRITE TABLE test_insert2 SELECT value;
```

> [!warning] 易错点：Hive 没有行级 INSERT / UPDATE
> **Hive 不支持用 INSERT 语句一条一条插入操作，也不支持 UPDATE 操作。数据是以 Load 的方式加载到建立好的表中。数据一旦导入就不可修改。**
> 这是 Hive 作为**数据仓库**（而非 OLTP 库）的本质约束。

##### 10.4.1.7 通过查询将数据保存到 HDFS

```sql
INSERT OVERWRITE [LOCAL] DIRECTORY directory SELECT ... FROM ...
```

```sql
-- 导入数据到本地目录
INSERT OVERWRITE LOCAL DIRECTORY '/home/jalu/hive' SELECT * FROM test_insert1;
-- 产生的文件会覆盖指定目录中的其他文件，即将目录中已经存在的文件进行删除

-- 同一个查询可以同时插入到不同类型的目录中
FROM test_table
INSERT OVERWRITE LOCAL DIRECTORY '/home/jalu/hive' SELECT *
INSERT OVERWRITE DIRECTORY '/home/jalu/hive' SELECT value;
```

> [!warning] 易错点
> **`INSERT OVERWRITE DIRECTORY` 会删除目标目录中已存在的文件**——写目录前务必确认目录是专用的，别指向有数据的路径。

#### 10.4.2 视图操作

**Hive View 的特点**：

| # | 特点 |
|---|---|
| ① | **VIEW 只是逻辑存在，不支持物化视图** |
| ② | **VIEW 只读，不支持 LOAD/INSERT/ALTER**；**可以使用 `ALTER VIEW` 改变 VIEW 定义** |
| ③ | **VIEW 可能包含 ORDER BY/LIMIT 语句**；**假如针对一个 VIEW 的查询也包含这些语句，则 VIEW 中的语句优先级最高**。例如：**定义 VIEW 数据为 `limit 10`，针对 VIEW 查询 `limit 20`，则最多返回 10 条数据** |
| ④ | **Hive 支持迭代视图** |

**语法**：

```sql
CREATE VIEW [IF NOT EXISTS] view_name [(column_name [COMMENT column_comment], ...)]
[COMMENT view_comment]
[TBLPROPERTIES (property_name=property_value, ..)]
AS SELECT ...

DROP VIEW [IF EXISTS] view_name;

ALTER VIEW view_name SET TBLPROPERTIES (property_name=property_value, property_name=property_value, ..);
```

> [!note] 核心考点
> **视图里的 LIMIT 是"硬上限"，外层再写更大的 LIMIT 也突破不了**——因为逻辑上先执行视图定义。这也是"视图只读"带来的优化机会与陷阱。

#### 10.4.3 索引操作

- **Hive 索引采用的是提供插入式接口，并且提供一个具体的索引参考实现作为参考**。

**索引特点**：

| # | 特点 |
|---|---|
| ① | **索引 Key 冗余存储，提供基于 Key 的数据视图** |
| ② | **存储设计优化查询和检索性能** |
| ③ | **对于某些查询减少 I/O，从而提高性能** |

**创建索引语法**：

```sql
CREATE INDEX index_name
ON TABLE base_table_name (col_name, ...)
AS 'index.handler.class.name'
[WITH DEFERRED REBUILD]
[IDXPROPERTIES (property_name=property_value, ...)]
[IN TABLE index_table_name]
[PARTITIONED BY (col_name, ...)]
[
   [ ROW FORMAT ...] STORED AS ...
   | STORED BY ...
]
[LOCATION hdfs_path]
[TBLPROPERTIES (...)]
[COMMENT "index comment"]
```

> [!note] 三条注意事项
> - **INDEX 的 Partition 默认和数据表一致**；
> - **视图上不能创建 INDEX**；
> - **INDEX 可以通过 STORED AS 配置存储格式**。

**索引维护语句**：

```sql
-- 更新数据
ALTER INDEX index_name ON table_name [PARTITION (...)] REBUILD
-- 假如在创建索引时使用 WITH DEFERRED REBUILD，则索引创建时为空
-- 可以通过该语句在一个 Partition 上或所有 Partition 上构建索引
-- 当 Hive 数据更新时，必须调用该语句更新索引
-- 该语句是一个原子操作，因此当 rebuild 失败时，先前构建的索引也无法使用

DROP INDEX idx_name ON table_name;   -- 删除索引；删除索引同时，索引数据也被删除
SHOW INDEX ON table_name;            -- 查看索引
```

> [!warning] 易错点：索引不是自动维护的
> **当 Hive 数据更新时，必须调用 `ALTER INDEX ... REBUILD` 更新索引**——否则索引是过期的。
> 且 **rebuild 是原子操作，失败会连之前构建的索引一起作废**。

**必须打开的两个参数**：

```sql
hive.optimize.index.filter      -- 默认 false
hive.optimize.index.groupby     -- 默认 false
-- 使用索引的时候必须把这两个参数开启，才能起作用
```

**完整示例**：

```sql
hive> set hive.exec.dynamic.partition.mode=nonstrict;
hive> set hive.exec.dynamic.partition=true;
-- 设置所有列为 dynamic partition 列时，需要 hive.exec.dynamic.partition.mode=nonstrict
-- 使用动态分区需要设置 hive.exec.dynamic.partition 参数为 true
-- 这两个属性可以优化 Hive 索引查询

-- 使用 index_test 表，在属性 id 上创建索引 index1_index_test
hive> CREATE INDEX index1_index_test ON TABLE index_test(id)
      AS 'org.apache.hadoop.hive.ql.index.compact.CompactIndexHandler'
      WITH DEFERRED REBUILD;

-- 填充索引数据
hive> ALTER INDEX index1_index_test ON index_test REBUILD;
```

**创建索引的内部流程（了解即可）**：

1. **Hive 首先调用接口的 `usesIndexTable` 方法，判断索引是否以 Hive Table 的方式存储**（**默认的实现是存储在 Hive 中**）。
2. **然后调用 `analyzeIndexDefinition` 分析索引创建语句是否合法**；**如果没问题将在元数据表 `IDXS` 中添加索引表，否则抛出异常**。
3. **如果索引创建语句中使用 `WITH DEFERRED REBUILD`**，在执行 `ALTER INDEX table1_index on table1 rebuild` 时**将调用 `generateIndexBuildTaskList` 获取 Index 的 MapReduce，并执行为索引填充数据**。

> [!warning] 原文表述可疑处
> 原文把「`hive.exec.dynamic.partition.mode=nonstrict` + `hive.exec.dynamic.partition=true`」称为「**这两个属性可以优化 Hive 索引查询**」。
> 实际上这两个属性是**动态分区**开关（见 10.4.4），与索引无关；**索引相关的是 `hive.optimize.index.filter` / `hive.optimize.index.groupby`**。此处原文归属有误，**按动态分区参数理解**。

#### 10.4.4 分区操作

> [!abstract] 本节是 10.4 最难的一节
> 三个核心认知：① **分区列是"伪列"，不存进数据文件**；② **目录名即分区值，Hive 靠读目录名得到分区值**；③ **动态分区有三道限流参数，且不允许"主动 + 静副"**。

##### 10.4.4.1 分区的基本概念

- **Hive 的分区通过在建表时使用 `PARTITION BY` 实现**；**用来分区的维度并不是实际数据的某一列**，**具体分区标志是由插入内容时给定的**。
- **当要查询某一分区的内容时可以采用 where 语句，`where tablename.partition_key > a`**。

```sql
CREATE TABLE xxx (
    ...
)
PARTITIONED BY(dt STRING, country STRING)
```

> [!note] 核心考点：分区列是伪列
> **分区列不是实际字段而是一个或多个伪列。在表的数据文件中实际并不保存分区列的信息与数据。**
> 这就是为什么 10.4.4.3 会出现"插入了不存在的分区值却不报错"。

##### 10.4.4.2 创建分区

```sql
CREATE TABLE partition_test(
    member_id string,
    name string
)
PARTITIONED BY (stat_date string, province string)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ',';
```

- **创建的表使用 `stat_date` 和 `province` 作为分区列，通常情况下需要预先创建好分区，然后才能使用该分区**：

```sql
ALTER TABLE partition_test ADD PARTITION (stat_date='20130528', province='beijing');
```

**对应的 HDFS 目录**：

```bash
$ hadoop fs -ls /user/hive/warehouse/partition_test/stat_date=20130528
$ hadoop fs -ls /user/hive/warehouse/partition_test/stat_date=20130528/beijing
```

- **每个分区都有一个独立的文件夹**；**`stat_date` 是主层次，`province` 是副层次**。
- **所有 `stat_date=20130528` 而 `province` 不同的分区都在 `/user/hive/warehouse/partition_test/stat_date=20130528` 下**；而 **`stat_date` 不同的分区都在 `/user/hive/warehouse/partition_test` 下**。

> [!warning] 易错点：特殊字符转义
> **如果分区的列值包含特殊字符（`%`、`:`、`/`、`#`），它在转换为路径时会被使用 `%` 加 2 字节的 ASCII 码转义。**
> 所以日期分区值**不要用 `2013-05-28` 这种带 `-` 之外的特殊字符格式**——尤其**不要带 `/`**，否则目录层级会被破坏。

##### 10.4.4.3 插入数据（静态分区）

```sql
-- 单分区插入
hive> INSERT OVERWRITE TABLE partition_test PARTITION(stat_date='20130528', province='jiangsu')
      SELECT member_id, name FROM partition_test_input
      WHERE stat_date='20130528' AND province='jiangsu';

-- 同时向多个分区插入
hive> FROM partition_test_input
      > insert overwrite table partition_test partition (stat_date='20130526', province='jiangsu')
      > select member_id, name where stat_date='20130526' and province='jiangsu'
      > insert overwrite table partition_test partition (stat_date='20130528', province='sichuan')
      > select member_id, name where stat_date='20130528' and province='sichuan'
```

> [!warning] 高频考点：Hive 不校验分区值（与其他数据库完全不同）
> **其他数据库中，一般向分区表中插入数据时系统校验数据是否符合该分区，如果不符合会报错。而在 Hive 中，向某个分区插入什么样的数据完全是手动控制**，**因为分区键是伪列，不实际存储在该文件中**。
>
> ```sql
> hive> INSERT OVERWRITE TABLE partition_test PARTITION(stat_date='20130527', province='liaoning')
>       SELECT member_id, name FROM partition_test_input;
> -- stat_date 和 province 的值不存在，执行的时候没有报错，而是执行成功
>
> hive> SELECT * FROM partition_test WHERE stat_date='20110527' AND province='liaoning';
> -- 但查出来的 4 条数据，stat_date/province 都变成了 20130527/liaoning
> ```
>
> **4 条数据的 `stat_date` 和 `province` 都变成相同值，因为这两列数据是根据文件夹名字读取来的，而不是从实际数据文件读取来的。**
>
> ```bash
> $ hadoop fs -cat /usr/hive/warehouse/partition_test/stat_date=20130527/province=liaoning/00000_0
> 1,jayliu
> 2,zhangsan
> 3,lisi
> 4,wangwu
> ```
>
> **结论：分区值 = 目录名；数据文件里根本没有这两列。** 写错分区值不会报错，只会**静默地把数据放错目录**。

##### 10.4.4.4 动态分区

**为什么需要动态分区**：

- **按照上面的方法向分区表中插入数据，如果源数据量很大，针对一个分区就要写一个 insert**。
- **另外，还需要先手动创建好分区才能插入，所以必须知道源数据中有什么样的数据才能创建分区**。

**做法**：**动态分区可以根据查询得到的数据自动匹配到相应的分区中去**。**先设置 `hive.exec.dynamic.partition` 参数为 true（默认为 false）**。

```sql
-- stat_date 是静态分区，province 是动态分区列
hive> INSERT OVERWRITE TABLE partition_test PARTITION(stat_date='20130528', province)
      SELECT member_id, name, province FROM partition_test_input WHERE stat_date='20130528'
```

**规则**：

- **`stat_date` 叫做静态分区，`province` 叫做动态分区列**。
- **SELECT 子句中需要把动态分区列按照分区顺序写出来，静态分区不用写出来**。
- **如果源数据对应的 province 子分区不存在，则会自动创建**。

> [!warning] 易错点：不允许"主动 + 静副"
> **动态分区不允许主分区采用动态列而副分区采用静态列**——**这样会导致所有主分区都要创建副分区静态列所定义的分区**。
>
> ```sql
> hive> INSERT OVERWRITE TABLE partition_test PARTITION(stat_date, province='liaoning')
>       SELECT member_id, name, province FROM partition_test_input WHERE province='liaoning'
> -- 报错
> ```
>
> 记法：**静态分区必须出现在动态分区之前（左边）**。

**全动态分区**：

- **动态分区允许所有分区列都是动态分区列，但要先设置 `hive.exec.dynamic.partition.mode`**：

```sql
hive> hive.exec.dynamic.partition.mode=nostrick
```

- **它的默认值是 `strict`，即不允许分区列全部是动态的**。
- **原因**：**为了防止用户只在子分区内创建动态分区，但是由于疏忽忘记为主分区列指定值**，**这导致一个 DML 语句在短时间内创建大量新的分区（大量文件夹），对系统性能影响过大**。

> [!warning] 原文拼写标注
> 原文多次写作 **`nostrick`** / **`strick`**，正确值应为 **`nonstrict`** / **`strict`**。写成 `nostrick` 会不生效（仍走默认 strict 而报错）。

**动态分区的三个限流参数**：

| 参数 | 含义 | 默认值 |
|---|---|---|
| **`hive.exec.max.dynamic.partitions.pernode`** | **每一个 MapReduce Job 允许创建的分区的最大数量，如果超过这个数量就会报错** | **100** |
| **`hive.exec.max.dynamic.partitions`** | **一个 DML 语句允许创建的所有分区的最大数量** | **100** |
| **`hive.exec.max.created.files`** | **所有 MapReduce Job 允许创建的文件的最大数量** | **100000** |

**为什么有 pernode 限制（原文论证，配合 ASCII 图）**：

```text
源数据：1 1 1 2 2 2 3 3 3

【好的分布】每个 MapReduce 只需创建 1 个分区
  map1 → 1,1,1      map2 → 2,2,2      map3 → 3,3,3

【坏的分布】第一个 MapReduce 就要 3 个分区
  map1 → 1,2,3      map2 → 1,2,3      map3 → 1,2,3
```

> [!note] 核心结论
> **当源表数据量很大时，单独一个 MapReduce Job 中生成的数据在分区列上可能很分散**，导致单 Job 创建过多分区/文件夹 → 触发 `pernode` 上限而报错。
> **对策：尽量让分区的列值相同的数据在同一个 MapReduce 中**，**可通过 `DISTRIBUTE BY` 将分区列值相同的数据放到一起**：

```sql
hive> INSERT OVERWRITE TABLE partition_test PARTITION(stat_date, province)
      SELECT member_id, name, province FROM partition_test_input DISTRIBUTE BY stat_date, province
```

#### 10.4.5 桶操作

| # | 要点 |
|---|---|
| 1 | **Hive 中的 table 可以拆分成 partition table 和 bucket**。**桶操作是通过 partition 的 `CLUSTERED BY` 实现的**，**bucket 中的数据可以通过 `SORT BY` 排序** |
| 2 | **`CLUSTERED BY` 和 `SORT BY` 不会影响数据导入，用户必须自己负责数据的导入，包括数据分桶和排序**。 **`set hive.enforce.bucketing=true` 可以自动控制上一轮 Reduce 的数量从而适配 Bucket 的个数** |

**完整示例**：

```sql
-- ① 创建 student 表
create table student(id int, age int, name string)
partitioned by(stat_date string)
clustered by (id) sorted by (age) into 2 buckets
row format delimited fields terminated by ',';

-- ② 设置变量
set hive.enforce.bucketing=true

-- ③ 插入数据
FROM student_tmp
INSERT OVERWRITE TABLE student PARTITION(stat_date='20130602')
SELECT id, age, name WHERE stat_date='20130601' SORT BY age;

-- ④ 查看目录
$ hadoop fs -ls /user/hive/warehouse/student/stat_date=20130602/
    /user/hive/warehouse/student/stat_date=20130602/000000_0
    /user/hive/warehouse/student/stat_date=20130602/000001_0
```

- **由于建表时使用了 `clustered by (id) ... into 2 buckets`，表示放到 2 个 bucket 里，所以产生了两个文件在分区目录下。**

> [!warning] 原文笔误
> ① 原文建表语句写作 **`stored by (age)`**，应为 **`sorted by (age)`**（`CLUSTERED BY ... SORTED BY ... INTO n BUCKETS` 才是合法语法）。
> ② 原文写 **`into 2 bucket`**，标准语法是 **`into 2 buckets`**。
> ③ 注释中「**select 中 where 条件的 stat_date 值和 partition 中 stat_date 值没有关系，分区物理目录的名称和 partition 中 stat_date 有关**」——这条是对的，值得记住：**分区目录名由 PARTITION 子句决定，与 SELECT 里的 WHERE 无关**。

> [!note] 分区 vs 桶（必背对比）
> | 维度 | **Partition（分区）** | **Bucket（桶）** |
> |---|---|---|
> | 粒度 | **目录** | **文件** |
> | 依据 | **分区列的值（伪列，来自插入时指定）** | **对指定列计算 hash，按 hash 值切分** |
> | 目的 | **剪枝，减少扫描范围** | **并行 + 高效 JOIN / 采样** |
> | 语法 | `PARTITIONED BY` | `CLUSTERED BY ... INTO n BUCKETS` |

### 10.5 Hive复合类型

#### 10.5.0 三种复合类型总览

| 类型 | 访问方式 | 示例 |
|---|---|---|
| **Struct** | **内部的数据可以通过 `(.)` 来存取** | 表中一列 `c` 的数据类型为 `STRUCT{a INT; b INT}`，**可以通过 `c.a` 来访问域 a** |
| **Array** | **array 中的数据为相同类型** | array `A` 中元素 `['a','b','c']`，**则 `A[1]` 的值为 `'b'`** |
| **Map (key-value)** | **可以通过 `["指定的域"]` 访问** | Map `M` 包括一个 `group->gid` 的 key-value 对，**`gid` 的值可以通过 `M['group']` 来获取** |

#### 10.5.1 Struct类型

- **类似 C 的 struct**。例如一个 student 对象，包含 name 和 age 两个属性：

```sql
student STRUCT<name:STRING, age:INT>
```

```sql
create table struct_test(id int, info struct<name:string, age:int>)
row format delimited fields terminated by ','
collection items terminated by ':';
```

| 分隔符子句 | 含义 |
|---|---|
| **`fields terminated by`** | **字段与字段之间的分隔符** |
| **`collection items terminated by`** | **一个字段各个 item 的分隔符** |

**导入数据步骤**：

```text
-- struct_test.txt
1, liu:30
2, zheng:30
3, li:20
4, wang:80
```

```sql
LOAD DATA LOCAL INPATH '/home/work/data/struct_test' INTO TABLE student_test;
SELECT info.age FROM student_test;
```

> [!warning] 原文不一致
> 建的表是 `struct_test`，但 LOAD 与 SELECT 用的是 **`student_test`**。以建表名为准，LOAD/SELECT 应指向 `struct_test`。

#### 10.5.2 Array类型

- **Array 是 Hive 自带的复合数据类型结构，与 Java 中的 ArrayList 类型结构类似**。

```sql
CREATE TABLE array_test(name STRING, student_id_list array<INT>)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ','
COLLECTION ITEMS TERMINATED BY ':';
```

```text
-- 数据文件
liu, 1:2:3:4
zhang, 5:6
li, 7:8:9:10
```

```sql
LOAD DATA LOCAL INPATH '/home/wokr/data/array_test' INTO TABLE class_test;
SELECT student_id_list[3] FROM array_test;
```

> [!warning] 原文笔误
> ① `LOAD DATA LOCAL INPATH` 写成了 **`LODA DATA`**；② 导入目标写成 **`class_test`**，而建表/查询用的是 **`array_test`**；③ 路径 `/home/wokr/` 应为 `/home/work/`。**三者需统一为 `array_test`**。
> 另注：**Array 下标从 0 开始**（`A[1]` 的值为 `'b'`），所以 `student_id_list[3]` 取的是第 4 个元素。

#### 10.5.3 Map类型

- **Map 是 Hive 自带的复合结构类型，与 Java 中的 Map 结构类似，用来存放 Key-Value 的数据类型**。

```sql
CREATE TABLE map_test(id STRING, perf map<STRING, INT>)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY '\t'
COLLECTION ITEMS TERMINATED BY ','
MAP KEYS TERMINATED BY ':';
```

```text
-- 数据文件
1    job:80,team:60,person:70
2    job:60,team:80
```

```sql
LOAD DATA LOCAL PATH '/home/work/data/map_test.txt' INTO TABLE map_test;
SELECT perf['person'] FROM map_test;
```

> [!note] 三层分隔符（Map 表的关键）
> | 子句 | 分隔层级 | 本例值 |
> |---|---|---|
> | `FIELDS TERMINATED BY` | **字段 ↔ 字段** | `\t` |
> | `COLLECTION ITEMS TERMINATED BY` | **一个 Map 内多个 key-value 对之间** | `,` |
> | **`MAP KEYS TERMINATED BY`** | **key 与 value 之间** | `:` |
>
> 三层分隔符**必须互不相同**，否则解析错乱。

> [!warning] 原文笔误
> `LOAD DATA LOCAL PATH` 应为 **`LOAD DATA LOCAL INPATH`**。

### 10.6 Hive的JOIN详解

#### 10.6.0 JOIN 语法（含 10.6.1 位置，原文未编号）

```sql
join_table:
    table_reference JOIN table_factor [join_condition]
  | table_reference {LEFT|RIGHT|FULL} [OUTER] JOIN table_reference join_condition
  | table_reference LEFT SEMI JOIN table_reference join_condition
  | table_reference CROSS JOIN table_reference [join_condition] (as of Hive 0.10)

table_reference:
    table_factor
  | join_table

table_factor:
    tbl_name [alias]
  | table_subquery alias
  | ( table_references )

join_condition:
    ON equality_expression ( AND equality_expression )*

equality_expression:
    expression = expression
```

> [!warning] 未纳入说明
> 语料中 **`10.6.1` 编号缺失**（语法部分未编号，直接由 `10.6` 跳到 `10.6.2`）。此处按原文顺序放置，**未补写内容**。

#### 10.6.2 JOIN原理（高频考点）

**规则一：一个 MR 还是多个 MR，取决于 JOIN 列是否相同。**

- **Hive 执行引擎将 HQL "翻译"成 MapReduce 任务**；**如果多张表使用同一列做 JOIN，将被"翻译"成一个 MapReduce 任务，否则将被"翻译"成多个 MapReduce 任务**。

```sql
-- 一个 MR 任务：都用 table2.key1 做 JOIN
SELECT table1.val, table2.val, table3.val
FROM table1 JOIN table2 ON (table1.key=table2.key1)
            JOIN table3 ON (table3.key=table2.key1);

-- 多个 MR 任务：table3 用的是 table2.key2，列不同
SELECT table1.val, table2.val, table3.val
FROM table1 JOIN table2 ON (table1.key=table2.key1)
            JOIN table3 ON (table3.key=table2.key2);
```

**规则二：JOIN 在 Reduce 端完成，前面的表要进内存。**

- **一般来说，Map 过程负责分发数据，具体的 JOIN 操作在 Reduce 完成**。
- **因此，如果多表基于不同的列做 JOIN，则无法在一轮 MapReduce 任务中将所有相关数据 shuffle 到同一个 reduce**。
- **对于多表 JOIN，Hive 会将前面的表缓存在 Reduce 的内存中，然后后面的表会流式地进入 Reduce，和 Reduce 内存中其他的表做 JOIN**。

```sql
SELECT table1.val, table2.val, table3.val
FROM table1 JOIN table2 ON (table1.key=table2.key1)
            JOIN table3 ON (table3.key=table2.key1);
-- 在 Reduce 中，table1 和 table2 表数据放在内存中
-- 如果 Reduce 个数不足或 table1、table2 表数据过大，导致 "out of memory"
```

**规则三：把最大的表放到最后，或用 STREAMTABLE 显式指定。**

```sql
SELECT STREAMTABLE(table1) table1.val, table2.val, table3.val
FROM table1 JOIN table2 ON (table1.key=table2.key1)
            JOIN table3 ON (table3.key=table2.key1);
-- 此时，table2、table3 表数据放在内存中（table1 作为流式表）
```

> [!note] 核心结论（写 HQL 的硬规则）
> **多表 JOIN 时：小表写前面（进内存），大表写最后（流式读入）；或者用 `/*+ STREAMTABLE(大表) */` 提示。**
> **OOM 的两个根因：Reduce 数不够 / 被缓存的表太大。**

#### 10.6.3 外部Join

| 类型 | 说明 |
|---|---|
| **LEFT OUTER JOIN** | **如果 `table1.key` 中找不到对应的 `table2.key`，则输出 `"table1.key, NULL"`** |
| **RIGHT OUTER JOIN** | **相反** |
| **FULL OUTER JOIN** | **是全连接** |

```sql
SELECT table1.val, table2.val FROM table1 LEFT OUTER JOIN table2 ON (table1.key=table2.key);
```

> [!tip] 高频技巧：用 LEFT OUTER JOIN 替代 NOT IN
> **Hive 不支持 WHERE 子句中的 IN / NOT IN 子查询**（见 10.4.1.4），所以：
>
> ```sql
> -- 不支持的写法
> select a.key from a where key not in (select key from b)
>
> -- 等价改写
> select a.key from a left outer join b on a.key=b.key where b.key1 is null
> ```
>
> 原理：**LEFT JOIN 后 b 侧为 NULL 的行，就是"在 a 中但不在 b 中"的行。**

#### 10.6.4 Map端JOIN

- **假如 JOIN 两张表，其中一张表特别小（可以放到内存中），可以使用 Map-Side JOIN**。
- **原理：将其中一张 JOIN 表放到每个 Mapper 任务的内存中，从而不用 Reducer 任务，在 Mapper 中完成 JOIN**。
- **Map-Side JOIN 不适合 FULL / RIGHT OUTER JOIN**。

```sql
SELECT /*+ MAPJOIN(pv) */ pv.pageid, u.age
FROM page_view pv JOIN user u ON (pv.userid=u.userid);
```

**原理示意（原文 ASCII 图还原）**：

```text
page_view 表                        HashTable
pageid  userid  time                Key     value
1       111     9:08   mapjoin      111     <1,2>
2       111     9:04  =========>    222     <1>
1       222     10:05                              pageid  age
                                    ===========>   1       25
user 表                                            2       25
userid  age   gender                               1       32
111     25    m
222     32    f
```

**相关参数**：

```properties
hive.join.emit.interval=1000
hive.mapjoin.size.key=10000
hive.mapjoin.cache.numrows=10000
```

> [!note] 核心考点
> **Map-Side JOIN 消灭了 Reduce 阶段和 shuffle**——小表被广播成 HashTable 进每个 Mapper。代价是**每个 Mapper 都要持有小表副本**，所以**只适合"一张表特别小"的场景**，且**不能用于 FULL/RIGHT OUTER JOIN**（需要看到两侧全部数据）。

#### 10.6.5 JOIN中处理NULL值的语义区别

- **SQL 中任何对 NULL 的操作（数值比较、字符串操作等）结果都是 NULL**；**Hive 对 NULL 值处理的逻辑和标准基本一致，除了 JOIN 时的特殊逻辑**。

> [!warning] 高频考点：Hive 的 JOIN 中 `NULL = NULL` 返回 true
> **Hive 的 JOIN 中作为 JOIN key 的字段比较时，`NULL=NULL` 是有意义的，且返回 true。**
>
> ```sql
> SELECT user.uid, count(user.uid)
> FROM user JOIN class ON (class.uid=user.uid)
> GROUP BY user.uid;
> -- user 表中 uid 为空的记录将和 class 表中 uid 为空的记录连接
> ```
>
> **如果需要与标准一致的语义，需要改写查询手动过滤 NULL 值**：
>
> ```sql
> SELECT user.uid, count(user.uid)
> FROM user JOIN class ON (class.uid=user.uid
>                          AND class.uid IS NOT NULL
>                          AND user.uid IS NOT NULL)
> GROUP BY user.uid;
> ```
>
> 影响：**NULL key 会产生数据倾斜**（所有 NULL 都汇聚到一个 Reduce），同时**结果行数可能远超预期**。生产上 JOIN 前先过滤 NULL。

### 10.7 Hive优化策略

> [!warning] 未纳入说明
> 语料中 **`10.7.2` 编号缺失**（直接从 `10.7.1` 跳到 `10.7.3`）。**未补写内容。**

#### 10.7.1 列剪裁

- **在读数据时，只读取需要用到的列，而忽略其他列**。

```sql
SELECT a,b FROM T where e<10
-- 其中 T 包含 5 个列 (a,b,c,d,e)，列 c 和 d 被忽略
```

- **这个选项必须打开 `hive.optimize.cp=true`**。

> [!note] 前提
> 列剪裁**只在列式存储（RCFile / ORC / Parquet）上收益最大**——行式存储（TextFile）本来就要整行读出。这是 12.3 RCFile "跳过不必要的列读取"的实际落地开关。

#### 10.7.3 Group By操作

**Group By 操作对 Hive 的性能影响非常大。两种优化方法：**

**方法一：Map 端部分聚合**

- **并不是所有聚合操作都需要在 Reduce 端进行，也可以先在 Map 端进行部分聚合，最后在 Reduce 端得出最终结果**。
- **注意：Map 端部分聚合基于 Hash**。

| 参数 | 说明 |
|---|---|
| **`hive.map.aggr=true`** | **是否在 Map 端进行聚合，默认为 true** |
| **`hive.groupby.mapaggr.checkinterval=100000`** | **在 Map 端进行聚合操作的条目数目** |

**方法二：有数据倾斜的时候进行负载均衡**

- **控制参数：`hive.groupby.skewindata=false`，默认为 false**；**当为 true 时，生成的查询计划会有两个 MR Job**。

```text
第一个 MR Job：Map 的输出结果集合会【随机分布】到 Reduce 中，每个 Reduce 做部分聚合并输出结果
               → 将 Group By Key 在一定概率上被分发到不同的 Reduce 中，从而达到均衡负载的目的

第二个 MR Job：再根据预处理的数据结果【按照 Group By Key】分布到 Reduce 中
               （这个过程保证相同的 Group By Key 被分布到同一个 Reduce 中），最终完成聚合操作
```

> [!note] 记忆锚点
> **两阶段聚合 = 先打散（随机分发，削峰）→ 再归并（按 key 分发，正确聚合）。** 这是解决 **数据倾斜** 的通用范式，与 Spark 的"加盐两阶段聚合"完全同构。

#### 10.7.4 合并小文件

- **文件数目过多，会给 HDFS 带来压力，并且会影响处理效率**，**可以通过合并 Map 和 Reduce 的结果文件来消除这样的影响**。

| 参数 | 说明 | 默认值 |
|---|---|---|
| **`hive.merge.mapfiles=true`** | **是否合并 Map 输出文件** | **true** |
| **`hive.merge.mapredfiles=true`** | **是否合并 Reduce 输出文件** | **false** |
| **`hive.merge.size.per.task=256*1000*1000`** | **合并文件的大小** | 256 MB |

### 10.8 Hive内置操作符与函数

#### 10.8.1 字符串函数（22 个，速查表）

| # | 函数 | 语法 | 返回值 | 说明 / 示例 |
|---|---|---|---|---|
| 1 | **length** | `length(string A)` | int | 返回字符串 A 的长度 |
| 2 | **reverse** | `reverse(string A)` | string | 返回字符串 A 的反转结果 |
| 3 | **concat** | `concat(string A, string B…)` | string | 连接任意个输入字符串；`concat('abc','def','gh')` → `abcdefgh` |
| 4 | **concat_ws** | `concat_ws(string SEP, string A, string B…)` | string | 带分隔符连接；`concat_ws(',','abc','def','gh')` → `abc,def,gh` |
| 5 | **substr / substring** | `substr(string A, int start)` | string | 从 start 到结尾；`substr('abcde',3)` → `cde`；`substr('abcde',-1)` → `e`（**和 ORACLE 相同**） |
| 6 | **substr / substring** | `substr(string A, int start, int len)` | string | 从 start 开始长度 len；`substr('abcde',3,2)` → `cd`；`substring('abcde',-2,2)` → `de` |
| 7 | **upper / ucase** | `upper(string A)` | string | 转大写 |
| 8 | **lower / lcase** | `lower(string A)` | string | 转小写；`lower('abSEd')` → `absed` |
| 9 | **trim** | `trim(string A)` | string | 去除两边空格；`trim(' abc ')` → `abc` |
| 10 | **ltrim** | `ltrim(string A)` | string | 去除左边空格 |
| 11 | **rtrim** | `rtrim(string A)` | string | 去除右边空格 |
| 12 | **regexp_replace** | `regexp_replace(string A, string B, string C)` | string | 将 A 中符合 Java 正则 B 的部分替换为 C；`regexp_replace('foobar','oo\|ar','')` → `fb`。**有些情况要使用转义字符**，类似 Oracle 的 `regexp_replace` |
| 13 | **regexp_extract** | `regexp_extract(string subject, string pattern, int index)` | string | 按正则拆分，返回 index 指定部分；`regexp_extract('foothebar','foo(.*?)(bar)',1)` → `the` |
| 14 | **parse_url** | `parse_url(string urlString, string partToExtract [, string keyToExtract])` | string | **`partToExtract` 的有效值：`HOST, PATH, QUERY, REF, PROTOCOL, AUTHORITY, FILE, USERINFO`**。示例：`parse_url('http://facebook.com/path1/p.php?k1=v1&k2=v2#Ref1','HOST')` → `facebook.com`；`...,'QUERY','k1')` → `v1` |
| 15 | **get_json_object** | `get_json_object(string json_string, string path)` | string | 解析 JSON，返回 path 指定内容；**如果输入的 json 字符串无效，那么返回 NULL**。示例取 `$.owner` → `amy` |
| 16 | **space** | `space(int n)` | string | 返回长度为 n 的空格字符串；`length(space(10))` → `10` |
| 17 | **repeat** | `repeat(string str, int n)` | string | 重复 n 次；`repeat('abc',5)` → `abcabcabcabcabc` |
| 18 | **ascii** | `ascii(string str)` | int | 返回第一个字符的 ASCII 码 |
| 19 | **lpad** | `lpad(string str, int len, string pad)` | string | 用 pad 左补足到 len 位；`lpad('abc',10,'td')` → `tdtdtdtabc` |
| 20 | **rpad** | `rpad(string str, int len, string pad)` | string | 用 pad 右补足到 len 位 |
| 21 | **split** | `split(string str, string pat)` | **array** | 按 pat 分割；`split('abtcdtef','t')` → `["ab","cd","ef"]` |
| 22 | **find_in_set** | `find_in_set(string str, string strList)` | int | **strList 是用逗号分割的字符串**；返回 str 第一次出现的位置，**如果没有找到则返回 0**。`find_in_set('ab','ef,ab,de')` → `2` |

> [!warning] 易错点
> **`find_in_set` 返回 0 表示"没找到"，不是 NULL，也不是 -1**（与 MySQL 一致）。用 `find_in_set(...) > 0` 判断存在性。

#### 10.8.2 集合统计函数（14 个，速查表）

| # | 函数 | 语法 | 返回值 | 说明 / 示例 |
|---|---|---|---|---|
| 1 | **count** | `count(*)`, `count(expr)`, `count(DISTINCT expr[, expr])` | int | **`count(*)` 统计检索出的行的个数，包括 NULL 值的行**；**`count(expr)` 返回指定字段的非空值的个数**；**`count(DISTINCT expr[, expr])` 返回指定字段的不同的非空值的个数** |
| 2 | **sum** | `sum(col)`, `sum(DISTINCT col)` | double | `sum(col)` 全部相加；`sum(DISTINCT col)` **不同值相加** |
| 3 | **avg** | `avg(col)`, `avg(DISTINCT col)` | double | `avg(col)` 平均值；`avg(DISTINCT col)` **不同值的平均值** |
| 4 | **min** | `min(col)` | double | 最小值 |
| 5 | **max** | `max(col)` | double | 最大值 |
| 6 | **var_pop** | `var_pop(col)` | double | **非空集合的总体变量（忽略 null）** |
| 7 | **var_samp** | `var_samp(col)` | double | **非空集合的样本变量（忽略 null）** |
| 8 | **stddev_pop** | `stddev_pop(col)` | double | **总体标准偏离，返回总体变量的平方根**，**其返回值与 `VAR_POP` 函数的平方根相同** |
| 9 | **stddev_samp** | `stddev_samp(col)` | double | 样本标准偏离 |
| 10 | **percentile** | `percentile(BIGINT col, p)` | double | **求准确的第 pth 个百分位数**；**p 必须介于 0 和 1 之间**；**col 字段目前只支持整数，不支持浮点数类型** |
| 11 | **percentile** | `percentile(BIGINT col, array(p1 [, p2]…))` | `array<double>` | 可输入多个百分位数；`percentile(score,<0.2,0.4>)` 取 0.2、0.4 位置的数据 |
| 12 | **percentile_approx** | `percentile_approx(DOUBLE col, p [, B])` | double | **求近似的第 pth 个百分位数**；**col 支持浮点类型**；**参数 B 控制内存消耗的近似精度，B 越大准确度越高，默认为 10,000**；**当 col 字段中的 distinct 值的个数小于 B 时，结果为准确的百分位数** |
| 13 | **percentile_approx** | `percentile_approx(DOUBLE col, array(p1 [, p2]…) [, B])` | `array<double>` | 多个百分位数的近似版本 |
| 14 | **histogram_numeric** | `histogram_numeric(col, b)` | `array<struct {'x','y'}>` | **以 b 为基准计算 col 的直方图信息**；`histogram_numeric(100,5)` → `[{"x":100.0,"y":1.0}]` |

> [!note] percentile vs percentile_approx（必背）
> | 维度 | `percentile` | `percentile_approx` |
> |---|---|---|
> | 列类型 | **只支持整数（BIGINT）** | **支持浮点（DOUBLE）** |
> | 精度 | **准确** | **近似**（B 越大越准，默认 10000；**distinct 值个数 < B 时结果准确**） |
> | 返回 | `double` / `array<double>` | 同 |

#### 10.8.3 复合类型操作

**三种复合类型：map、struct、array。**

| 构建函数 | 语法 | 示例 |
|---|---|---|
| **Map** | `map(key1,value1,key2,value2,....)` | `CREATE TABLE map_test AS select map('100','jay','200','liu') from student;` |
| **Struct** | `struct(val1,val2,val3,...)` | `CREATE TABLE struct_test AS select struct('jay','liu','gang') from student;` |
| **Array** | `array(val1, val2,...)` | `CREATE TABLE array_test AS select array('jay','liu','gang') from student;` |

### 10.9 Hive用户自定义函数接口

#### 10.9.1 用户自定义函数UDF

**Hive 中很多内容都支持用户定制**：

| 可定制项 | 具体 |
|---|---|
| ① 文件格式 | **Text File、Sequence File** |
| ② 内存中的数据格式 | **Java Integer/String 和 Hadoop IntWritable/Text** |
| ③ 用户提供的 MapReduce 脚本 | **利用 stdin/stdout 传输数据** |
| ④ 用户自定义函数 | **Substr、Trim、1-1** |
| ⑤ 用户自定义聚合函数 | **Sum、Average、n-1** |

> [!note] 记法
> **UDF 是 1 进 1 出（1-1）；UDAF 是 n 进 1 出（n-1）。**

- **UDF 对数据进行处理，它可以直接应用于 select，对查询格式化**。

**编写方法（三步）**：

1. **继承 `org.apache.hadoop.hive.ql.UDF`**
2. **实现 `evaluate` 函数**
3. **`evaluate` 函数支持重载**

```java
public class AddUDF extends UDF {
    public Integer evaluate(Integer a, Integer b) {
        if (a==null || b==null) {
            return null;
        }
        return a+b;
    }
    public Double evaluate(Double a, Double b) {
        if (a==null || b==null) {
            return null;
        }
        return a+b;
    }
}
```

**运行步骤**：

```sql
-- ① 打包放到目标机器上
-- ② 进入 Hive 客户端，添加 jar 包
hive> add jar /run/jar/udf_test.jar
-- ③ 创建临时函数
CREATE TEMPORARY FUNCTION add_example AS 'hive.udf.AddUDF';
-- ④ 查询语句
SELECT add_example(5,6) from user;
-- ⑤ 销毁临时函数
DROP TEMPORARY FUNCTION add_example;
```

- **在使用 UDF 时，会进行自动类型转换，选择合适的重载函数**：

```sql
SELECT add_example(5,6.1) from user;   -- 会自动选中 Double 版本的 evaluate
```

> [!warning] 易错点
> **临时函数（TEMPORARY FUNCTION）只在当前会话有效**，重连 Hive 后失效，需要重新 `add jar` + `CREATE TEMPORARY FUNCTION`。

#### 10.9.3 用户自定义聚合函数UDAF

- **Hive 查询数据时，有些聚类函数在 HQL 里没有自带，需用户自定义实现，即 UDAF。**

**定义步骤**：

1. **函数类需要继承 `UDAF` 类**
2. **定义一个内部类 `Evaluator` 实现 `UDAFEvaluator` 接口**

**Evaluator 必须实现的五个函数**：

| 函数 | 功能 |
|---|---|
| **`init`** | **初始化函数** |
| **`iterate`** | **接收传入的参数，并进行内部的轮转**，**其返回类型为 boolean** |
| **`terminatePartial`** | **无参数**，**用于 iterate 函数轮转结束后，返回轮转数据**，**类似 Hadoop 的 Combiner** |
| **`merge`** | **接收 `terminatePartial` 的返回结果，进行数据 merge 操作**，**其返回类型为 boolean** |
| **`terminate`** | **返回最终的聚集函数的结果** |

```java
public class AvgUDF extends UDAF {
    public static class AvgState {
        private long mCount;
        private double mSum;
    }

    public static class AvgEvaluator implements UDAFEvaluator {
        AvgStat stat;
        public AvgEvaluator() {
            super();
            stat = new AvgStat();
            init();
        }

        public void init() {
            stat.mSum = 0;
            stat.mCount = 0;
        }

        public boolean iterate(Double o) {
            if (o != null) {
                stat.mSum += o;
                stat.mCount++;
            }
            return true;
        }

        public AvgState terminatePartial() {
            return state.mCount == 0 ? null : state;
        }

        public boolean merge(AvgStat o) {
            if (o != null) {
                stat.mSum += o.mSum;
                stat.mCount += o.mCount;
            }
            return true;
        }

        public Double terminate() {
            return state.mCount == 0 ? null : Double.valueOf(state.mSum/state.mCount);
        }
    }
}
```

**运行步骤**：

```sql
-- ① 将文件编译成 avg_test.jar
-- ② 进入 hive 客户端
hive> add jar /run/jar/Avg_test.jar
-- ③ 创建临时函数
hive> CREATE TEMPORARY FUNCTION avg_test 'hive.udaf.AvgUDAF';
-- ④ 查询
hive> SELECT avg_test(scores.math) FROM scores;
-- ⑤ 销毁临时函数
hive> DROP TEMPORARY FUNCTION avg_test;
```

> [!warning] 原文笔误（多处，需显式标注）
> ① 状态类定义名为 **`AvgState`**，但字段声明、构造与 merge 参数里用的是 **`AvgStat`** —— **二者应为同一个类名**。
> ② `terminatePartial()` 与 `terminate()` 里用的是 **`state`**（小写），而字段名为 **`stat`** —— **应为 `stat`**。
> ③ 创建临时函数语句 `CREATE TEMPORARY FUNCTION avg_test 'hive.udaf.AvgUDAF';` **缺少 `AS` 关键字**，正确应为 `CREATE TEMPORARY FUNCTION avg_test AS 'hive.udaf.AvgUDAF';`。
> ④ 类名对外写作 `AvgUDF`（继承 `UDAF`），而 ③ 中引用的是 `AvgUDAF`，**命名不一致**。
> ⑤ 10.9.3 标题上跳过了 **`10.9.2`**（语料中缺失，未补写）。

> [!note] UDAF 五函数的执行链条（必背）
> ```text
> Map 端：init() → iterate(v1) → iterate(v2) → ... → terminatePartial()  ┐
>                                                                        ├─ merge()
> Reduce 端：init() → merge(partial1) → merge(partial2) → ... ───────────┘ → terminate()
> ```
> **`terminatePartial` 的角色就是 MapReduce 的 Combiner**——先本地聚合，再跨节点 merge，最后 `terminate` 出结果。这条链解释了为什么 UDAF 能并行。

### 10.10 Hive的权限控制

**背景**：

- **Hive 从 0.10 版本后可以通过元数据来控制权限**；**之前通过 Linux 用户和用户组控制权限**，**不能对 Hive 表的 CREATE、SELECT、DROP 等操作进行控制**。

#### 10.10.0 两个必配参数

```xml
<property>
    <name>hive.security.authorization.enabled</name>
    <value>true</value>
</property>
<property>
    <name>hive.security.authorization.createtable.owner.grants</name>
    <value>ALL</value>
</property>
```

| 参数 | 说明 |
|---|---|
| **`hive.security.authorization.enabled`** | **是否开启权限验证，默认为 false** |
| **`hive.security.authorization.createtable.owner.grants`** | **表的创建者对表拥有所有权限**（例如创建 table1，该用户对 table1 拥有 SELECT、DROP 等权限）；**还有个值是 `NULL`，表示表的创建者无法访问该表** |

> [!warning] 易错点
> 设成 **`NULL`** 会出现"**自己建的表自己查不了**"的反直觉现象。生产建议 **`ALL`**。

#### 10.10.0.1 用户、组、角色

- **Hive 授权的核心就是用户、组、角色**。
- **Hive 中的角色可以理解为一部分有一些相同"属性"的用户或组或角色的集合**。
- **有递归的概念：一个角色可以是一些角色的集合**。

**示例（原文三组用户/组）**：

| 用户 | 组 | 含义 |
|---|---|---|
| 张三 | **group_db1** | 可访问数据库 1 |
| 李四 | **group_db2** | 可访问数据库 2 |
| 王五 | **group_bothdb** | 可访问两个数据库 |

**授权设计**：

1. **创建 `role_db1` 和 `role_db2`，分别授予访问数据库 1 和数据库 2 的权限**；
2. **将 `role_db1` 赋给 `group_db1`，将 `role_db2` 赋给 `group_db2`**；
3. **最后创建 `role_bothdb` 指向 `role_db1`、`role_db2`（不需要指定访问哪个数据库）**，**然后 `role_bothdb` 授权 `group_bothdb`**。

> [!warning] 高频考点：组是取"服务端"的，不是客户端的
> **用户和组使用的是 Linux 机器上的用户和组，而角色必须自己创建。**
> **如果有一个组 group1 的用户 jayliu，它通过 CLI 连接到远程的 server 上执行操作，而远程的 server 上有一个用户 jayliu 属于 group2 组，则在权限控制中 jayliu 是对应 group2 组的。**
> 即：**组归属以"执行 Hive Server 的那台机器"为准，不以发起连接的客户端机器为准。**

#### 10.10.1 角色的创建和删除

```sql
CREATE ROLE ROLE_NAME     -- 创建
hive> create role role_test1;

DROP ROLE ROLE_NAME       -- 删除
```

#### 10.10.2 角色的授权和撤销

```sql
-- 授权
GRANT ROLE role_name ... TO principal_specification [, principal_specification] ... [WITH GRANT OPTION]
-- 撤销
REVOKE ROLE role_name ... FROM principal_specification [, principal_specification] ...

-- principal_specification:
USER user | Group group | ROLE role
```

```sql
hive> grant role role_test1 to user jayliu;        -- 把 role_test1 角色授权给 jayliu 用户
hive> SHOW ROLE GRANT user jayliu;                 -- 查看 jayliu 用户被授权的角色
hive> revoke role role_test1 from user jayliu      -- 取消 jayliu 用户的 role_test1 角色
```

**Hive 支持的权限控制（八种，必背）**：

| 权限 | 含义 |
|---|---|
| **ALTER** | **更改表结构，创建分区** |
| **CREATE** | **创建表** |
| **DROP** | **删除表，或分区** |
| **INDEX** | **创建和删除索引** |
| **LOCK** | **锁定表，保证并发** |
| **SELECT** | **查询表权限** |
| **SHOW_DATABASE** | **查看数据库权限** |
| **UPDATE** | **为表加载本地数据的权限** |

**直接授权示例**：

```sql
hive> grant select on database default to user jayliu;          -- 把 select 权限授权给 jayliu
hive> show grant user jayliu on database default;               -- 查看 jayliu 被赋予哪些权限
hive> revoke select on database default from user jayliu;       -- 收回 jayliu 的 select 权限
```

> [!question] 第一部分 / 第二部分自测
> 1. Hive 的两条核心定义是什么？HQL 允许开发者做什么？
> 2. Hive 体系架构的四大部分是什么？CLI / Client / WUI 各有什么特点？
> 3. 查询计划存在哪里？序列化成什么文件？`select *` 为什么不生成 MapReduce？
> 4. 元数据为什么放 RDBMS 而不放 HDFS？三种部署模式的区别？
> 5. 用户定义数据格式要指定哪三个属性？加载数据时会做格式转换吗？
> 6. Table / Partition / Bucket 在 HDFS 上分别对应什么？hash 值 20 的 bucket 文件名是什么？
> 7. 内部表与外部表在"数据是否移动""删表是否删数据"上的区别？
> 8. Hive 与 RDBMS 的七项对比？为什么 Hive 不适合在线查询？
> 9. Hive 工作流程九步？入口组件是什么？
> 10. 8 种基本类型的字节数与取值范围？BOOLEAN 能否隐式转换？
> 11. 隐式转换四条规则？CAST 失败返回什么？
> 12. HWI 与 HiveServer 的默认端口分别是？
> 13. 用 MySQL 做元数据库的完整步骤？配置文件里哪 5 个 property？
> 14. 四种文件格式的对比表（DataType / Storage Order / Compression / Splitable / Splitable After Compression）？
> 15. SequenceFile 的三种压缩选择？建议用哪种？`INSERT INTO` 与 `INSERT OVERWRITE` 的区别？
> 16. RCFile 行组的三部分是什么？Lazy 解压是什么意思？行组大小的拐点是多少？
> 17. 建表语法中 EXTERNAL / PARTITIONED BY / CLUSTERED BY / ROW FORMAT 的作用？大小写规则？
> 18. WHERE 中不支持什么？HAVING 怎么改写？
> 19. ORDER BY / SORT BY / DISTRIBUTE BY / CLUSTER BY 的区别与 reduce 个数？
> 20. strict 模式下 ORDER BY 为什么要带 LIMIT？进入 Reduce 的数据量怎么算？
> 21. GROUP BY 中多个 DISTINCT 列的限制是什么？
> 22. LOAD DATA 的 LOCAL 与非 LOCAL 路径解析规则？OVERWRITE 的语义？
> 23. 多表插入的两种写法？Hive 支持行级 INSERT / UPDATE 吗？
> 24. 视图的四个特点？视图里的 LIMIT 与外层的 LIMIT 谁优先？
> 25. 索引的两个开关参数？索引为什么必须手动 REBUILD？
> 26. 为什么"分区列是伪列"会导致插入不存在的分区值也不报错？
> 27. 动态分区为什么不允许"主动 + 静副"？全动态要设什么参数？默认值是什么？
> 28. 动态分区三个限流参数及默认值？`DISTRIBUTE BY` 在这里的作用？
> 29. 分区与桶的区别（粒度 / 依据 / 目的 / 语法）？`hive.enforce.bucketing` 的作用？
> 30. Struct / Array / Map 的访问方式？Map 表的三层分隔符各是什么？
> 31. 多表 JOIN 什么时候是一个 MR、什么时候是多个 MR？为什么会 OOM？怎么规避？
> 32. 用 LEFT OUTER JOIN 替代 NOT IN 怎么写？
> 33. Map-Side JOIN 的原理、适用条件、不适用哪种 JOIN？三个相关参数？
> 34. Hive 的 JOIN 中 `NULL=NULL` 返回什么？如何恢复标准语义？
> 35. 列剪裁的开关参数？Map 端部分聚合的两个参数？
> 36. `hive.groupby.skewindata=true` 时两个 MR Job 各做什么？
> 37. 合并小文件的三个参数及默认值？
> 38. `percentile` 与 `percentile_approx` 的区别（列类型 / 精度 / B 的含义）？
> 39. `find_in_set` 找不到时返回什么？
> 40. UDF 的编写三步？UDAF 的五个函数及其执行链条？
> 41. Hive 权限控制的八种权限？组归属以哪台机器为准？

---

## 未纳入源文件

> [!warning] 语料缺失 / 不一致说明（如实标注，未做任何补写或臆造）
>
> | 缺失位置 | 说明 |
> |---|---|
> | **10.6.1** | 语料中 JOIN 语法段落**未编号**，编号从 `10.6` 直接跳到 `10.6.2`，**10.6.1 内容缺失** |
> | **10.7.2** | 语料中**从 `10.7.1` 直接跳到 `10.7.3`**，**10.7.2 内容缺失** |
> | **10.9.2** | 语料中**从 `10.9.1` 直接跳到 `10.9.3`**，**10.9.2 内容缺失** |
> | **第 1-3 章 / 第 11 章等其余章节** | 本语料**只覆盖"第一章 Hive架构"及其延伸的 10.x 操作章节**，其余章节不在本文件中 |
> | **全书页码** | 语料为纯文本抽取，**无 `<<<PAGE n>>>` 页码标记**，故所有标题**只带章节编号、不带页码** |
>
> **原文内部矛盾（已在前文对应位置标注，此处汇总）**：
>
> | 位置 | 矛盾内容 |
> |---|---|
> | 第 5 节 Partition 目录示例 | `city=CA` 的分区被写成 `/city=US` 目录 |
> | 第 9 节 complex 建表 | 三列的列名都写作 `col1`（第三列应为 `col3`） |
> | 第 11 节 MySQL 密码 | 建用户用 `'hive'`，`hive-site.xml` 里 `ConnectionPassword` 写 `mysql` |
> | 10.4.1.4 分区剪枝示例 | 注释说"只读 2013-08-01 一天"，SQL 条件是 `>= '2013-08-01' AND <= '2013-08-31'`（整月） |
> | 10.4.3 索引示例 | 把动态分区参数 `hive.exec.dynamic.partition*` 说成"可以优化 Hive 索引查询" |
> | 10.4.4 动态分区 | `strict` / `nonstrict` 被拼作 `strick` / `nostrick` |
> | 10.4.5 桶 | `sorted by (age)` 写成 `stored by (age)`；`into 2 bucket` 少 s |
> | 10.5.1/10.5.2/10.5.3 | 建表名与 LOAD/SELECT 的表名不一致（`struct_test` ↔ `student_test`、`array_test` ↔ `class_test`）；`LODA DATA`、`LOCAL PATH` 拼写错误 |
> | 10.9.3 UDAF | 状态类 `AvgState` / `AvgStat` 混用；字段 `stat` / `state` 混用；`CREATE TEMPORARY FUNCTION` 缺 `AS` |

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. Hive 的两条定义？它存数据吗？它算数据吗？
> 2. 体系架构四大部分？CLI / Client / WUI 的区别？查询计划存在哪里、序列化成什么文件？
> 3. 元数据为什么必须放 RDBMS？单用户 / 多用户 / 远程服务器三种模式怎么区分？
> 4. 用户定义数据格式要指定哪三个属性？为什么"加载不做任何转换"会导致脏数据在查询时才报错？
> 5. Table / Partition / Bucket 在 HDFS 上分别对应什么？内部表与外部表删表时的区别？
> 6. Hive 与 RDBMS 七项对比？延迟高的**根因**是什么？
> 7. Hive 工作流程九步？入口组件是什么？
> 8. 8 种基本类型的字节数与范围？隐式转换四条规则？BOOLEAN 能否转换？
> 9. HWI 与 HiveServer 默认端口？JDBC URL 长什么样？
> 10. 四种文件格式在 "Splitable After Compression" 上的区别？为什么 TextFile + Gzip 会失去并行度？
> 11. SequenceFile 三种压缩？RCFile 行组三部分？Lazy 解压的定义？行组大小拐点？
> 12. 建表语法中 EXTERNAL / PARTITIONED BY / CLUSTERED BY / ROW FORMAT 各是什么？大小写规则如何不对称？
> 13. Hive 的 WHERE 不支持什么？HAVING 怎么改写？
> 14. 四个 BY（ORDER / SORT / DISTRIBUTE / CLUSTER）的区别？strict 模式对 ORDER BY 的约束？
> 15. LOAD DATA 中 LOCAL 与非 LOCAL 的路径解析规则？OVERWRITE 的语义？
> 16. 为什么"分区列是伪列"会导致插入不存在的分区值不报错？分区值实际从哪读出来？
> 17. 动态分区为什么禁止"主动 + 静副"？全动态需设什么参数、默认值是什么？三个限流参数及默认值？
> 18. 多表 JOIN：什么时候一个 MR、什么时候多个 MR？OOM 的两个根因？怎么规避？
> 19. Map-Side JOIN 的原理与不适用场景？Hive JOIN 中 `NULL=NULL` 返回什么？
> 20. `hive.groupby.skewindata=true` 时两个 MR Job 分别做什么？这叫什么范式？
> 21. UDAF 五个函数的作用与执行链条？`terminatePartial` 类比什么？
> 22. Hive 权限八种权限？组归属以客户端还是服务端机器为准？

## 相关笔记

- **Hive**
- **HQL**
- **Hadoop**
- **HDFS**
- [[MapReduce]]
- **MetaStore**
- **Thrift**
- **HiveQL**
- **数据倾斜**
- **RCFile**
- **SequenceFile**
- **SerDe**
- **UDF**
- **UDAF**
- **分区**
- **分桶**
- **外部表**
- **数据倾斜**
