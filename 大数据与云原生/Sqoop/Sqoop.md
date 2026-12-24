---
title: "Sqoop（第1章 概述 + 第2章 导入数据 + 第3章 增量导入 + 第4章 自由形式查询导入 + 第5章 导出）"
source: "643779f7d5731641.txt; 9cbc2b47937cb318.txt; 958e1b5422144107.txt; 4415f458d9cb9fa5.txt; e3f57794aa2c627c.txt"
author: ""
tags:
  - 大数据与云原生
  - Hadoop
  - Sqoop
  - 数据集成
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 16612
---

# Sqoop（第1章 概述 + 第2章 导入 + 第3章 增量导入 + 第4章 自由形式查询导入 + 第5章 导出）

> [!abstract] 全文主线
> [[Sqoop]] 是在 **RDBMS ⇄ **Hadoop**（**HDFS** / **Hive** / [[HBase]]）**之间搬运数据的命令行工具，**底层是 [[MapReduce]] 并行作业**。全书是"问题 / 解决 / 讨论（recipe）"体例：
> **第 1 章** 装什么、配什么、**为什么连接器与 JDBC 驱动缺一不可**；
> **第 2 章** 整表导入的 11 个变量（目标目录、子集、密码、格式、压缩、加速、类型映射、并行度、Null 编码、全表）；
> **第 3 章** 增量导入的两种模式（**`append` / `lastmodified`**）与 **Sqoop job + metastore**；
> **第 4 章** `--query` 自由查询导入的四个必备附件（**`$CONDITIONS`、`--split-by`、`--target-dir`**）；
> **第 5 章** 导出：批量、**`--staging-table` 事务性**、`--update-key` / upsert、存储过程、列子集与 Null。

> [!tip] 三条最值钱的结论
> 1. **Sqoop 不是分布式服务**，但要依赖 Hadoop 的 libraries 和配置；**connector + JDBC driver 永远都要有**。
> 2. **一切导入导出本质都是"读元数据 → 生成并编译 Java 类 → 跑 MapReduce"**。
> 3. **`--query` 模式下 `$CONDITIONS` 是强制的**，除非 `--num-mappers 1`。

> [!warning] 语料说明
> 语料为 docx/OCR 抽取，**无页码标记**，故标题只带原文编号；存在若干 OCR 错字（`binaray`、`hadooop`、`Ssqoop`、`--compresssion-codec`、`手段`、`它报错在元数据中` 等），凡影响语义处已在文中标注还原。

---

## 第1章 概述

> [!abstract] 本章主线
> 四件事：**装 Sqoop → 放 JDBC 驱动 → 装/注册连接器 → 认识命令行通用格式**。

### 1.1 下载和安装Sqoop

> [!warning] 原文编号瑕疵
> 语料中本节编号写作 **`1.1.`**（多了个尾点），后续为 `1.2`。本文保留原文写法以便对照。

| # | 要点 |
|---|---|
| 1 | **Sqoop 支持 Linux**。安装方式多种：**下载 binary 文件**或 **rpm**。**使用 rpm 时，配置文件存储在 `/etc/`，日志存储在 `/var/log`**。rpm 安装命令：**`sudo yum install sqoop`** |
| 2 | **binary 文件的命名包含支持的 Hadoop 版本**，如 **`*bin__hadoop-1.0.0`** 支持 **Hadoop 1.x**，**但可能不支持 Hadoop 2.x** |
| 3 | **Sqoop 不是一个分布式服务，因此只需要安装在一台机器上**。另外，由于 Sqoop 底层使用 Hadoop，**必须有 Hadoop 的 libraries 和配置文件**；**如果要支持 HBase 或 Hive，也需要它们的 libraries 和配置文件** |
| 4 | **安装完成后默认的 Sqoop 配置（`sqoop-site.xml`）就可以满足基本功能** |

> [!note] 核心考点
> "单机安装" ≠ "单机运行"：**Sqoop 客户端装一台，但它提交的 MapReduce 作业在整个 Hadoop 集群上跑**。

### 1.2 下载JDBC驱动

**问题：** Sqoop 需要 [[JDBC]] 驱动去将数据导入指定的数据库，**它们没有在 Sqoop 的安装包里**。

**解决：** **通过将 jar 文件拷贝到 `$SQOOP_HOME/lib`（语料写作 `$Sqoop/lib`）目录下。**

| 安装方式 | jar 放置位置 |
|---|---|
| **rpm 安装** | **放在系统 `/lib` 目录下**（语料原文如此） |
| **binary 文件安装** | **放在 `$SQOOP_HOME/lib` 下** |

### 1.3 安装指定的连接器

**问题：** **一些数据库提供特别的连接器以支持高级功能，Sqoop 安装包里没有。** 它不同于 JDBC 驱动 —— **它和 JDBC 驱动都是可插拔的组件**，**但使用它可以引用一些数据库高级功能、增高效率。**

**解决：**

| # | 步骤 |
|---|---|
| 1 | **每一个运行 Sqoop 的节点使用一个本地的连接器**；**如果有多个节点都运行 Sqoop，不需要在所有节点安装 —— Sqoop 会自动同步连接器的 jar 包** |
| 2 | **使用之前需要在 Sqoop 上注册这些连接器**：**在 `conf` 目录下创建一个 `manager.d` 目录**（**rpm 安装时配置文件目录在 `/etc` 下**）；**之后创建一个 file（以 connector 命名），其中内容为**：**`connector.fully.qualified.class.name=/full/path/to/the/jar`** |

**讨论：**

| # | 要点 |
|---|---|
| 1 | **Sqoop 支持大部分数据库。因为每个数据库有不同的 behavior，为了抽象这些不同数据库的行为，Sqoop 引入连接器的概念**：**所有针对不同数据库的特定操作，Sqoop 将其委派到特定的连接器**。**常用的连接器是 JDBC 连接器，这些常用连接器是 Sqoop 内置的，不需要下载**。**针对每种数据库也有不同连接器；使用时只需指定 JDBC URL，Sqoop 自动使用对应的连接器**（前提：**连接器已经下载**） |
| 2 | **Sqoop 总是需要连接器和 JDBC 驱动** |

```properties
# conf/manager.d/<connectorName>  单文件内容格式
connector.fully.qualified.class.name=/full/path/to/the/jar
```

> [!note] 核心考点：连接器 vs JDBC 驱动
> **JDBC 驱动 = 通用连通能力；连接器 = 数据库特有行为/高级功能的封装（可插拔、可注册）。两者都必须有。**

### 1.4 Starting Sqoop

- **Sqoop 的命令行格式为：**

```bash
sqoop TOOL PROPERTY_ARGS SQOOP_ARGS [-- EXTRA_ARGS]
```

| 片段 | 含义 |
|---|---|
| **TOOL** | **表示想执行的操作，如 `import`、`export` 等** |
| **PROPERTY_ARGS** | **类似 Java properties，如 `-Dname=value`** |
| **SQOOP_ARGS** | **Sqoop 参数** |
| **`-- EXTRA_ARGS`** | 额外的尾部参数（第 3 章 `sqoop job --exec visits -- --verbose` 用的就是它） |

---

## 第2章 导入数据

> [!abstract] 本章主线
> 11 个场景，全部围绕 `sqoop import`。最小可用命令只有 4 个参数（`--connect` / `--username` / `--password` / `--table`），其余都是"加一个开关解决一个问题"。

### 2.1 转移整个表

**问题：** 将 RDBMS 的表转移进 **HDFS**。

**解决：**

```bash
sqoop import \
--connect jdbc:mysql://localhost/sqoop \
--username sqoop \
--password sqoop \
--table cities
```

| # | 说明 |
|---|---|
| 1 | 使用 **import** 命令 |
| 2 | **该命令生成一个 CSV 格式的文件，表中每一行是 CSV 的一行**。上述命令在 **`/user/Hadoop/cities/`** 下生成 **`part-m-*`** 多个文件，它们存储表的每一行；查看：**`hadoop fs -cat cities/part-m-00000`** |
| 3 | **执行过程（必考）**：**首先 Sqoop 连接到数据库获取表的元数据（表的列数、列名、列类型等）** → **基于这些元数据，Sqoop 生成一个 Java 类并编译** → **之后会提交 MapReduce job** → **每个 mapper 将转移一部分表中的数据；MapReduce 可以同时执行多个 mapper，因此数据是并行写入 HDFS** |

> [!note] 核心考点：导入的三段式
> **取元数据 → 生成并编译 Java 类 → 并行 MapReduce（N 个 mapper 各导一段）**。这条链路在第 5 章导出时同样成立。

### 2.2 指定一个目标目录

**问题：** 想将数据导入指定的目录。

**解决：** 用 **`--target-dir`** 和 **`--warehouse-dir`**（语料 OCR 为 `--target dir` / `--warehouse dir`，空格系 OCR 错误）。

```bash
# ① --target-dir：指定 Sqoop 导入的 HDFS 上的目录（单个表）
sqoop import \
--connect jdbc:mysql://localhost/sqoop \
--username sqoop \
--password sqoop \
--table cities \
--target-dir /etl/input/cities
# 注意：目录必须之前不存在，保证数据不会被覆盖

# ② --warehouse-dir：指定全局目录，用于导入多个表
sqoop import \
--connect jdbc:mysql://localhost/sqoop \
--username sqoop \
--password sqoop \
--table cities \
--warehouse-dir /etl/input/
```

**讨论：**

| # | 要点 |
|---|---|
| 1 | **当不加这两个参数时，Sqoop 会导入到 `/user/<用户主目录>/<表名>` 这个 HDFS 目录** |
| 2 | **需要导入多张表时，可以指定 `--warehouse-dir`：Sqoop 首先在 HDFS 上创建该 dir，然后在 dir 下为每张表创建以表名为名的各自目录** |

> [!warning] 易错点
> **`--target-dir` 指向的目录必须事先不存在** —— Sqoop 用"目录不存在"来防止覆盖已有数据。

### 2.3 导入一个数据子集

**问题：** 通过 where 条件选择出一个数据子集进行导入。

**解决：**

```bash
sqoop import \
--connect jdbc:mysql://localhost/sqoop \
--username sqoop \
--password sqoop \
--table cities \
--where "country = 'USA'"
```

**讨论（性能权衡，必考）：**

| # | 要点 |
|---|---|
| 1 | **where 条件中可以使用任何数据库允许的函数、转换** |
| 2 | **因为 Sqoop 会将转换切分为多个 task，数据将会被转换成多个并发任务；where 中的函数会被多次调用，影响数据库性能**。**高级函数有可能锁表，导致 Sqoop 不能并发执行任务，降低导入性能** |
| 3 | **最佳实践：提前在数据库中过滤出需要的数据，然后通过 Sqoop 不加 where 直接导入** |

### 2.4 保护密码

**问题：** 在命令行输入数据库密码（不安全/会进 history）。

**解决：两种方式**

```bash
# 方式一：-P 交互式输入密码
sqoop import \
--connect jdbc:mysql://localhost/sqoop \
--username sqoop \
--table cities \
-P            # 会提示输入密码

# 方式二：--password-file 从文件读入密码（文件必须在 HDFS 上）
sqoop import \
--connect jdbc:mysql://localhost/sqoop \
--username sqoop \
--table cities \
--password-file my-sqoop-password
```

**讨论 —— 密码文件的创建与加固流程：**

```bash
echo "my-secret-password" > sqoop.password
hadoop dfs -put sqoop.password /user/$USER/sqoop.password
hadoop dfs -chown 400 /user/$USER/sqoop.password   # ← 原文如此，实为 chmod
rm sqoop.password
sqoop import --password-file /user/$USER/sqoop.password ...
```

- **在 HDFS 上将密码文件的权限设置为 `400`，只允许当前用户读取。**
- **Sqoop 读取密码文件的内容时不忽略空格 ⇒ 因此不要在密码结尾处加入空格。**

> [!warning] 原文笔误（显式标注）
> 原文写的是 **`hadoop dfs -chown 400 /user/$USER/sqoop.password`** —— **`-chown` 是改属主，改权限应为 `-chmod`**；`400` 是权限位，显然应使用 **`chmod 400`**。本文照录原文并标注。

### 2.5 使用一个不是CSV的格式

**问题：** 想使用一个二进制格式而不是 Sqoop 默认导入格式 CSV。

**解决：Sqoop 支持三种格式：`csv`、`avro`、`sequence file`（后两种都是 binary 格式）。**

```bash
sqoop import ... --table cities --as-sequencefile   # 导入为 SequenceFile
sqoop import ... --table cities --as-avrodatafile   # 导入为 Avro 文件
```

**讨论：**

| # | 要点 |
|---|---|
| 1 | **binary 文件比 CSV 文件有优点：binary 文件更适合排序**；**但 binary 文件需要实现额外的函数和库去进行导入** |
| 2 | **SequenceFile 是 Hadoop 文件的一种形式，用于存储实现 **Writable** 接口的对象**。**该文件被用于 MapReduce，因此它期望的文件格式是每条记录由 key-value 两部分组成**。**Sqoop 没有 key-value 的概念**，因此： |
|  | **value 使用一个空对象 `NullWritable`** |
|  | **key：Sqoop 将每个字段的值作为 key；Sqoop 使用自动生成的 class 作为 MapReduce 的 key** |

> [!note] 核心考点
> SequenceFile 里 **key = 自动生成的类（承载字段），value = `NullWritable`**。这与普通 MapReduce 的用法相反，容易考。

### 2.6 压缩导入数据

**问题：** 想减少在 HDFS 上文件的整体尺寸，通过使用压缩。

**解决：**

```bash
sqoop import \
--connect jdbc:mysql://localhost/sqoop \
--username sqoop \
--table cities \
--compress
```

**讨论：**

| # | 要点 |
|---|---|
| 1 | **`--compress` 会将导入数据进行 GZip 压缩，文件以 `.gz` 结尾**。**想选择其他压缩方式，用 `--compression-codec`（语料 OCR 为 `--compresssion-codec`）指定**：**`sqoop import --compress --compression-codec org.apache.hadoop.io.compress.BZip2Codec`** 即使用 **BZip2** 压缩 |
| 2 | **Sqoop 使用基于 Hadoop 的压缩算法，因此它不能使用 Hadoop 不知道的压缩算法**；**并且 Sqoop 的每个节点都要安装和配置需要的压缩算法** |
| 3 | **如果 MapReduce 的配置 `mapred.output.compress` 是关闭的，Sqoop 会忽略压缩参数** |

**可切分性对照表（必考）：**

| Splittable | Not Splittable |
|---|---|
| **BZip2, LZO** | **GZip, Snappy** |

> [!warning] 易错点
> 虽然 `--compress` 默认是 **GZip**，但 **GZip 不可切分** ⇒ 追求"可被多个 mapper 处理"的场景应选 **BZip2 / LZO**。

### 2.7 加速转换

**问题：** 加速（导入）。

**解决：对一些数据库可以使用 `--direct` 参数来使用 direct mode。**

```bash
sqoop import \
--connect jdbc:mysql://mysql.example.com/sqoop \
--username sqoop \
--table cities \
--direct
```

**讨论：**

| # | 要点 |
|---|---|
| 1 | **direct mode 通过将转换数据的 job 分发到本地的工具，而不是使用 JDBC 去分发数据**。**对于 MySQL，使用 `mysqldump` 和 `mysqlimport` 批量转换数据**。**不同数据库中的这些底层工具，在提高转换速度的同时还可以降低数据库服务器上的负载** |
| 2 | **限制一：不是所有数据库都支持 —— Sqoop 仅支持 MySQL 和 PostgreSQL** |
| 3 | **限制二：这些数据库的底层工具必须在每个 Hadoop 的 TaskTracker 节点上可用** |
| 4 | **限制三：如果使用 direct mode，则只支持 text output，不支持 SequenceFile 或 Avro File** |

> [!note] 核心考点：--direct 三限制
> **只支持 MySQL / PostgreSQL；客户端工具要装在每台 TaskTracker；只能出文本格式。**

### 2.8 覆盖类型映射

**问题：** 需要覆盖类型映射。

**解决：**

```bash
sqoop import \
--connect jdbc:mysql://mysql.example.com/sqoop \
--username sqoop \
--table cities \
--map-column-java id=Long
```

**讨论：**

| # | 要点 |
|---|---|
| 1 | **`--map-column-java` 后可以跟一个以逗号分隔的列表，每项是一个 key-value 键值对、通过 `=` 隔开**；**列名作为 key，java type 作为值**。例：**`--map-column-java col1=Float, c2=String, c3=String ...`** |
| 2 | **典型使用场景：MySQL 的一个列被定义为 `unsigned int`，它的值大于 Java 的 `int` 类型的取值范围（大于 `2147483647`），而 MySQL 会将该列报告为 `integer` 类型 ⇒ Sqoop 默认用 Java `int` 对应 ⇒ 此时需要手动修改映射类型** |

> [!note] 关键数值
> **Java `int` 上限 = 2147483647**；MySQL `unsigned int` 最大值可达 4294967295 ⇒ 溢出。

### 2.9 控制并行

**问题：** 想控制并行 map 任务的数量。

**解决：**

```bash
sqoop import \
--connect jdbc:mysql://mysql.example.com/sqoop \
--username sqoop \
--password sqoop \
--table cities \
--num-mappers 10
```

**讨论：**

| # | 要点 |
|---|---|
| 1 | **`--num-mappers` 只是一个提示（hint）**：**大多数情况可以得到指定的 map 数量，但这不被保证**。**如果数据集非常小，Sqoop 可能会不遵循 `--num-mappers` 的提示，而使用更少的 mapper**。例：**导入只有 4 行数据的表并使用 `--num-mappers 10` ⇒ 只有 4 个 mapper 会被使用，其他 6 个 mapper 不会转移数据** |
| 2 | **更多的 mapper 任务可以提高导入效率，但也增大数据库的负载，因为有更多的查询语句运行** |

> [!warning] 易错点
> **`--num-mappers` 不是硬承诺**：mapper 数 ≤ 可切分的数据段数。**小表设大并行度不会真的起那么多 mapper。**

### 2.10 编码Null值

**问题：** Sqoop 编码缺省值时使用 NULL 常量字符串。

**解决：**

```bash
sqoop import \
--connect jdbc:mysql://mysql.example.com/sqoop \
--username sqoop \
--password sqoop \
--table cities \
--null-string '\\N' \
--null-non-string '\\N'
```

**讨论：**

| # | 要点 |
|---|---|
| 1 | **当导入 CSV 文件时，如果某个字段为空，则 Sqoop 导入时将该字段的值替换为 `null`（小写字符串）**。需要改变这种默认方式，可使用上面两个参数 |
| 2 | **当导入数据库表时，对于 `VARCHAR`、`CHAR`、`NCHAR`、`TEXT` 可以支持替换 null 值，使用 `--null-string` 选项**；**对于其他类型如果要替换 null 值，可以使用 `--null-non-string`**。**一些 connector 可能不支持不同的 `--null-non-string` 和 `--null-string`** |
| 3 | **`--null-string` 和 `--null-non-string` 后的参数值可以是任意 Java 允许的字符串** |
| 4 | **上述例子中需要使用 `\\N` 替代 `\N`**（shell 转义层面） |

> [!note] 核心考点
> **默认行为是写小写字符串 `null`**（这会让下游把 `"null"` 误读成有效值），所以生产通常显式设为 `\\N`（这也是 Hive 默认的 NULL 表示）。

### 2.11 导入所有的表

**问题：** 一次导入所有表。

**解决：**

```bash
sqoop import-all-tables \
--connect jdbc:mysql://mysql.example.com/sqoop \
--username sqoop \
--password sqoop
```

**讨论：**

| # | 要点 |
|---|---|
| 1 | **`import-all-tables` 内部为每张表调用 `import` 命令；表会顺序导入而不是并行导入** |
| 2 | **排除某些表：`--exclude-tables cities,countries`** |
| 3 | **使用 `import-all-tables` 不能使用 `--target-dir` 参数 —— 如果可以的话会导致 HDFS 上文件混乱**。**如果对某些表需要使用一些 import 参数，可以先用 `--exclude-tables` 排除这些表，再通过 `import` + 参数的方式单独导入它们** |

> [!warning] 易错点
> `import-all-tables` **是串行的**且**不能指定 `--target-dir`**（只能用 warehouse 语义）。

---

## 第3章 增量导入数据

> [!abstract] 本章主线
> 增量导入 = **`--incremental` + `--check-column` + `--last-value`**，两种模式 **`append`**（只增不改）与 **`lastmodified`**（有更新时间列）；再配合 **`sqoop job` + metastore** 记住上次的值并免输密码。

### 3.1 导入新数据

**问题：** 有一张 int 类型作为主键的数据库表。**只需要增量导入新增行到 HDFS**，需要阶段性同步表状态到 Hadoop。

**解决：**

```bash
sqoop import \
--connect jdbc:mysql://mysql.example.com/sqoop \
--username sqoop \
--password sqoop \
--table visits \
--incremental append \
--check-column id \
--last-value 1
```

| # | 要点 |
|---|---|
| 1 | **使用 `--incremental` 参数指定增量导入**；**当数据库表只是新增数据而没有更改已经存在的数据，使用 `append` 这种方式** |
| 2 | **增量导入需要额外两个参数**：**`--check-column` 声明一个列的 name 用于被检查是否为新增数据（一般为主键或时间戳）**；**`--last-value` 包含最近一个被成功导入 Hadoop 的值** |

**讨论：**

| # | 要点 |
|---|---|
| 1 | **增量导入需要知道上一次导入的最后一行数据，然后 Sqoop 可以从该行开始启动导入** |
| 2 | **任何之前导入的数据如果在数据库中被修改，增量导入时会忽略这些行** |

> [!warning] 易错点（append 的致命盲区）
> **`append` 模式只认"新增"，不认"修改"** —— 已被导入的历史行在源库中被 UPDATE，Sqoop **不会重导**。要处理更新必须改用 3.2 的 `lastmodified`。

### 3.2 增量导入可变表

**问题：** 想增量导入数据，但是源表也同时在被更新。

**解决：使用 `lastmodified` 模式替换 `append` 模式。**

```bash
sqoop import \
--connect jdbc:mysql://mysql.example.com/sqoop \
--username sqoop \
--password sqoop \
--table visits \
--incremental lastmodified \
--check-column last_update_date \
--last-value "2013-05-22 01:01:01"
```

**讨论：**

| # | 要点 |
|---|---|
| 1 | **`lastmodified` 模式需要一个时间列（`date`、`time`、`datetime`、`timestamp` 类型）包含每一行被更新的信息**。**Sqoop 只会导入那些在 `last-value` 之后更新的数据**。**这个时间列（上例中为 `last_update_date`）必须在 insert 或 update 时更新为当前时间，以保证 Sqoop 可以找到更新的行** |
| 2 | **任何不包含时间列的行将不会被导入** |
| 3 | **`lastmodified` 模式包含两个独立的 MapReduce job**：**第一个 job 将数据导入到 HDFS 的临时目录**，**第二个 job 将新数据和旧数据合并作为最终的 output** |

> [!note] 核心考点：append vs lastmodified
> | 维度 | `append` | `lastmodified` |
> |---|---|---|
> | check-column 类型 | 主键 / 递增数值 | **时间列**（date/time/datetime/timestamp） |
> | 能否捕获更新 | **不能** | 能 |
> | MapReduce job 数 | 1 | **2（先入临时目录，再合并）** |
> | 无该列的行 | — | **不会导入** |

### 3.3 保存最后导入的值

**问题：** 增量导入时，需要记住上次导入的最后的值。

**解决：使用 `sqoop job`。**

```bash
sqoop job \
--create visits \
-- \
import \
--connect jdbc:mysql://localhost/sqoop \
--username sqoop \
--password sqoop \
--table visits \
--incremental append \
--check-column id \
--last-value 0
```

- **可以使用 Sqoop 内置的元数据保存参数用于之后使用**；**`--create visits` 这种方式创建了一个 job，它保存（语料 OCR 为"报错"）在元数据中，此时导入语句还未执行**；
- 执行：**`sqoop job --exec visits`**。

**讨论 —— job 管理四件套：**

| 命令 | 作用 |
|---|---|
| **`sqoop job --list`** | **查询元数据中保存的 job** |
| **`sqoop job --delete visits`** | **删除旧的 job** |
| **`sqoop job --show visits`** | **查询 job 的内容** |
| **`sqoop job --exec visits`** | **执行 job** |

- 关键收益：**通过 `sqoop job --exec` 执行 job，不需要用户记住每一次执行的 `--last-value` —— Sqoop 在每一次正确执行增量导入 job 后，自动将每次导入数据的 value 同步回元数据。**

> [!warning] 原文 OCR 笔误（显式标注）
> 原文两处出现 **`它报错在元数据中`** 与 **`不会修改报错的job`**，其中的"报错"均为 **"保存"** 的识别错误。义为：**job 定义保存在元数据中；job 执行时附加参数不会修改已保存的 job 定义。**

### 3.4 将密码存储在元数据中

**问题：** 想自动化地执行 job，但是必须手动输入密码。

**解决方案：Sqoop 提供两种方式跑 job 而不需要任何用户输入。**

| 方式 | 做法 |
|---|---|
| **方式一** | **使用 `--password-file` 文件去保存密码**（见 2.4） |
| **方式二** | **在 `sqoop-site.xml` 中做如下配置**：`sqoop.metastore.client.record.password` = `true` —— **它会将密码存储在 metastore 中** |

```xml
<configuration>
  ...
  <property>
    <name>sqoop.metastore.client.record.password</name>
    <value>true</value>
  </property>
</configuration>
```

> [!warning] 语料缺口
> **本节「讨论」部分在语料中为空**（只有孤零零一个 `1、`），**没有任何补充说明**，本文不编造。

### 3.5 重载参数

**问题：** 语料此处编号只有一条 —— **`--verbose` 参数得到执行的细节**。

**解决：** **`sqoop job --exec visits -- --verbose`** —— **如下方式在 `--exec` 之后增加额外的参数。**

**讨论：**

| # | 要点 |
|---|---|
| 1 | **创建的 job 在执行的时候可以通过增加参数的方式修改其执行行为，并且不会修改已保存（原文 OCR 为"报错"）的 job**。例：**`sqoop job --exec visits -- --incremental append`** |

> [!note] 核心考点
> **`--`（双横线）之后的部分会被追加到 job 已保存的命令参数上，且不回写 job 定义** —— 这就是 1.4 命令格式里 `[-- EXTRA_ARGS]` 的具体用途。

### 3.6 在sqoop客户端之间共享metastore

**问题：** 在多个客户端或多个物理主机之间共享 metastore。

**解决：**

| # | 步骤 |
|---|---|
| 1 | **使用 `sqoop metastore` 将 metastore 启动作为一个服务** |
| 2 | **其他客户端通过使用参数 `--meta-connect` 连接远程的 metastore 服务** |

```bash
sqoop job \
--create visits \
--meta-connect jdbc:hsqldb:hsql://metastore.example.com:16000/sqoop \
-- \
import \
--table visits
...
```

**讨论：**

| # | 要点 |
|---|---|
| 1 | **将 metastore 作为一个服务，会启动内置的 **HSQLDB** 数据库用于将元数据暴露给集群中其他机器，默认端口是 `16000`**，**可以在 `sqoop-site.xml` 中的参数 `sqoop.metastore.server.port` 做配置** |
| 2 | 除了 `--meta-connect`，**也可以把它的值保留在 `sqoop-site.xml` 中**：属性名 **`sqoop.metastore.client.autoconnect.url`**，值形如 **`jdbc:hsqldb:hsql://your-metastore:16000/sqoop`** |

```xml
<configuration>
  ...
  <property>
    <name>sqoop.metastore.client.autoconnect.url</name>
    <value>jdbc:hsqldb:hsql://your-metastore:16000/sqoop</value>
  </property>
</configuration>
```

> [!note] 核心考点（数字）
> **内置 HSQLDB；metastore 默认端口 16000；服务端端口参数 `sqoop.metastore.server.port`；客户端自动连接参数 `sqoop.metastore.client.autoconnect.url`。**

---

## 第4章 自由形式查询导入

> [!abstract] 本章主线
> `--query` 让你写任意 SQL，但代价是**失去元数据自动推导**：必须自己给 `--split-by`、`--target-dir`，并且 SQL 里必须写 **`$CONDITIONS`**。

### 4.1 从两张表导入数据

**问题：** 你需要导入两张表关联后的数据。

**解决：**

```bash
sqoop import \
--connect jdbc:mysql://mysql.example.com/sqoop \
--username sqoop \
--password sqoop \
--query 'SELECT normcities.id, \
      countries.country, \
      normcities.city \
      FROM normcities \
      JOIN countries USING(country_id) \
      WHERE $CONDITIONS' \
--split-by id \
--target-dir cities
```

- **使用自由形式的查询导入，在这种模式下 Sqoop 允许你指定任何查询去导入数据；`--query` 参数得到需要导入的数据。**

**讨论：**

| # | 要点 |
|---|---|
| 1 | **使用自由形式的查询导入，导致 Sqoop 不能使用数据库的元数据去得到需要的元数据，这就是为什么整表 `--import` 比同样功能的 `--query` 快** |
| 2 | **必须为 `--query` 手动指定一些额外的参数**：**`--split-by` 用于将数据切片，以保证多个并发任务运行**（**这个参数默认为主表的主键**）；**`--target-dir` 表示导入到 HDFS 指定的目录**；**`--query` 不能使用 `--warehouse-dir` 参数** |
| 3 | **为了帮助 Sqoop 将查询切分成多个并发的 MapReduce 任务，需要使用 `$CONDITIONS` 放在查询语句的 where 条件中**；**Sqoop 在查询语句生成时自动替换这个参数** |
| 4 | **通过指定 `--num-mappers 1` 可以不用指定 `$CONDITIONS` —— 这种方式取消了并行的查询** |
| 5 | **如果使用 `--query` 导入时很慢，可以考虑在数据库中做好关联存入临时表，然后整表导入 Hadoop** |

> [!warning] 易错点（必考）
> **`$CONDITIONS` 是 `--query` 模式下与并行绑定的占位符**：要用多 mapper 就必须写它；写了 `--num-mappers 1` 才能省略。另外 **`--query` 不能配合 `--warehouse-dir`**，只能用 `--target-dir`。

### 4.2 使用定制的边界查询

**问题：** Sqoop 花费很长时间获取 `--split-by` 指定列的最大值和最小值，用于将导入过程切分。

**解决：加 `--boundary-query`。**

```bash
sqoop import \
--connect jdbc:mysql://mysql.example.com/sqoop \
--username sqoop \
--password sqoop \
--query 'SELECT normcities.id, \
      countries.country, \
      normcities.city \
      FROM normcities \
      JOIN countries USING(country_id) \
      WHERE $CONDITIONS' \
--split-by id \
--target-dir cities \
--boundary-query "select min(id), max(id) from normcities"
```

**讨论：**

| # | 要点 |
|---|---|
| 1 | **Sqoop 为了能将数据切分以进行并发导入，必须找到 `--split-by` 指定列的最大值和最小值**。可用 **`select max(col), min(col) from tbl`**（**tbl 是要切分字段所在的数据表，col 是切分字段**） |
| 2 | **如果不指定 `--boundary-query`，对于这种自由形式的查询，Sqoop 会使用整个 `--query` 参数作为子查询来得到 min/max**，即 **`select max(col), min(col) from ($your_query)`**。**这样的查询效率很低，因为它提前运行了 sql 但没有执行导入，仅仅是为了得到边界值** |
| 3 | **`--boundary-query` 中查询出的列的类型必须和 `--split-by` 指定的列的类型一致** |
| 4 | **对于 `--boundary-query`，不限制查询的表是否在 `--query` 中出现**；**有可能使用另一种不同的表存放查询的边界值，此时可以使用这张表来查询边界** |

> [!note] 核心考点：`--boundary-query` 的本质
> 它是**给 Sqoop 换一个更便宜的 min/max 取值方式**，避免把整条 JOIN 查询当子查询跑一遍。注意**列类型必须一致**。

### 4.3 重命名Sqoop Job

**问题：** **自由形式的查询导入所形成的 MapReduce 任务，名称默认都是 `QueryResult.jar`，无法区分哪个导入正在运行。**

**解决：用 `--mapreduce-job-name` 指定生成的 MapReduce 任务名 —— 该名称会在 JobTracker UI 中显示。**

```bash
sqoop import \
--connect jdbc:mysql://mysql.example.com/sqoop \
--username sqoop \
--password sqoop \
--query 'SELECT normcities.id, \
      countries.country, \
      normcities.city \
      FROM normcities \
      JOIN countries USING(country_id) \
      WHERE $CONDITIONS' \
--split-by id \
--target-dir cities \
--mapreduce-job-name normcities
```

**讨论：**

| # | 要点 |
|---|---|
| 1 | **在 `--import` 导入表的场景下，Hadoop 生成的 MapReduce 的 JAR 名称以导入表的名称结尾而命名，因此不存在重复**；**但在 `--query` 中，Sqoop 默认将生成的 MapReduce 的 JAR 命名为 `QueryResult`，因此需要使用该参数重命名** |

### 4.4 导入查询出的重复列

**问题：** 导入重复的列，导致 Sqoop 报：

```
Imported Failed: Duplicate Column identifier specified: 'id'
```

**解决：用 `AS` 重命名重复的列。**

```bash
--query "SELECT \
      cities.city AS first_city, \
      normcities.city AS second_city \
      FROM cities \
      LEFT JOIN normcities USING(id)"
```

> [!info] 原文代码瑕疵（显式标注）
> 原文示例在 `cities.city AS first_city` 与 `normcities.city AS second_city` 之间**缺少逗号**（会直接导致 SQL 语法错误）。本文按语义补上逗号并标注，**若照原书敲命令需自行修正**。

**讨论：**

| # | 要点 |
|---|---|
| 1 | **Sqoop 在将导入转换成 MapReduce 任务时，会对每个列根据列名产生一个 Java 类，因此列名必须唯一，否则类名冲突** |
| 2 | **上述报错最有可能发生在 `select table1.*, table2.* from ...` 这种写法上** |

> [!warning] 易错点
> 报错信息里的 `Duplicate Column identifier specified` 指的是**结果集的列名重复**，不是数据库里的列名；解决办法一律是 **`AS` 别名**。

---

## 第5章 导出

> [!abstract] 本章主线
> `sqoop export` 把 HDFS 数据写回 RDBMS。9 个场景：**基础导出 → 批量插入 → 事务化（staging）→ 更新 → upsert → 存储过程 → 列子集 → Null 编码 → 排错**。

### 5.1 从Hadoop导出数据

**问题：** 希望将 Hadoop 数据导出到 RDBMS。

**解决：**

```bash
sqoop export \
--connect jdbc:mysql://mysql.example.com/sqoop \
--username sqoop \
--password sqoop \
--table cities \
--export-dir cities
```

- **`--export-dir` 指定的目录在 HDFS 上，它包含需要导出的源数据**；**`--table` 表示 RDBMS 上的表**。

**讨论：**

| # | 要点 |
|---|---|
| 1 | **当执行上述命令时，Sqoop 会连接到需要导出到的数据库获取该表的不同元数据，包括每个列的类型**；**使用这些元数据，Sqoop 将生成和编译 Java 类，这些 Java 类被用在 MapReduce job 中用于导出数据** |
| 2 | **需要被导入（写入）数据的表必须事先存在，并且不能有约束；表中可以有数据** |

> [!warning] 易错点
> **目标表必须已存在，且不能有约束（如外键/唯一约束易导致批量失败）**；表允许非空表已有数据。

### 5.2 批量插入数据

**问题：** 上述方式单条插入数据，需要批量插入数据。

**解决：三种办法（可组合）。**

```bash
# ① --batch：使用 JDBC 批量插入
sqoop export --connect jdbc:mysql://mysql.example.com/sqoop \
--username sqoop --password sqoop --table cities --export-dir cities --batch

# ② 每条语句插入多条记录
sqoop export -Dsqoop.export.records.per.statement=10 \
--connect jdbc:mysql://mysql.example.com/sqoop \
--username sqoop --password sqoop --table cities --export-dir cities

# ③ 每个事务包含多条语句
sqoop export -Dsqoop.export.statements.per.transaction=10 \
--connect jdbc:mysql://mysql.example.com/sqoop \
--username sqoop --password sqoop --table cities --export-dir cities
```

| 参数 | 含义 |
|---|---|
| **`sqoop.export.records.per.statement`** | **每次批量插入的记录数** |
| **`sqoop.export.statements.per.transaction`** | **每个事务中批量插入的记录数（语句条数）** |
| — | **每个不同的 connector，默认值不同** |

**讨论：**

| # | 要点 |
|---|---|
| 1 | **`--batch` 使用 JDBC 的批量插入机制**；**每种数据库对应的 JDBC 批量插入机制不同，有的批量插入效率高，有的甚至更慢 —— 因为它在导入前需要序列化每条记录在内存中** |
| 2 | **当设置 `sqoop.export.records.per.statement` 时，Sqoop 会生成如下 SQL**：**`INSERT INTO table VALUES (...), (...), (...), ...;`** —— **这种方式不经过 JDBC，该 sql 被直接发送给 RDBMS 执行**。**不是所有数据库都支持这种类型的 sql，并且大部分数据库限制 values 后查询语句的长度，因此这种方式有可能失败** |
| 3 | **`sqoop.export.statements.per.transaction` 定义多少条插入语句被提交给 RDBMS 作为一个事务** |
| 4 | **上面每种方法使用不同方式提升性能，它们可以结合使用** |

> [!note] 核心考点
> **① JDBC 批 VS ② 多值 INSERT**：前者走 JDBC 驱动api，可能更慢；后者绕开 JDBC 直发 SQL，但受 **SQL 长度限制**，且**并非所有数据库支持**。

### 5.3 要么导出所有要么不导出

**问题：** 需要确保 Sqoop **要么导出所有，要么不导出**（导出原子性）。

**解决：用 `--staging-table`。**

```bash
sqoop export \
--connect jdbc:mysql://mysql.example.com/sqoop \
--username sqoop \
--password sqoop \
--table cities \
--staging-table staging_cities
```

- **`--staging-table` 将数据先导入到该参数指定的临时表。**

**讨论：**

| # | 要点 |
|---|---|
| 1 | **Sqoop 会先将数据导入 `--staging-table` 指定的表，而不是 `--table` 指定的表**；**只有在导入的所有事务都成功，Sqoop 才将数据从 staging 表移动到最终目标表**。**虽然这可以保证"要么全部导出要么不导出"，但这会导致在某一段时间里导出的数据在 RDBMS 中有两份 ⇒ 必须保证有足够的空间** |
| 2 | **Sqoop 要求 `--staging-table` 和 `--table` 的表结构必须一致**；**`--staging-table` 不是 Sqoop 自动创建的，必须事先存在** |
| 3 | **可以指定 `--clear-staging-table` 要求 Sqoop 自动清理 —— Sqoop 会调用 `truncate` 语句清理表** |

> [!warning] 易错点（并列三条）
> **① staging 表必须自己先建好；② 表结构必须与目标表一致；③ 导出期间数据存在两份 ⇒ 预留空间。**

### 5.4 更新一个存在的数据集

**问题：** 想更新之前导出到 RDBMS 的数据。

**解决：用 `--update-key`。**

```bash
sqoop export \
--connect jdbc:mysql://mysql.example.com/sqoop \
--username sqoop \
--password sqoop \
--table cities \
--update-key id
```

- **`--update-key` 参数表示一个可以唯一定义"改变行"的列的名称，通常是表的主键。**

**讨论：**

| # | 要点 |
|---|---|
| 1 | **`--update-key` 用于指示 Sqoop 更新现有的行而不是插入行**。**这个参数可以是一组以逗号隔开的列名的列表，用于唯一确定一行**；**这些列会用于生成的 `UPDATE` 语句的 `WHERE` 条件中，表中其他的列都用于 `SET` 语句** |
| 2 | **被用于 `--update-key` 的列不会被更新**；**另外，Hadoop 中的新增行也不会在 `--update-key` 模式下被添加** |

> [!warning] 易错点
> **`--update-key` = 只能 UPDATE，不能 INSERT**。Hadoop 端新增的行在纯 `--update-key` 模式下**会被丢弃**。要插入需配合 5.5 的 `--update-mode allowinsert`。

### 5.5 在同一时间更新或插入

**问题：** 想同时插入或更新。

**解决：**

```bash
sqoop export \
--connect jdbc:mysql://mysql.example.com/sqoop \
--username sqoop \
--password sqoop \
--table cities \
--update-key id \
--update-mode allowinsert
```

**讨论：**

| # | 要点 |
|---|---|
| 1 | **同时插入或更新是数据库的一个高级功能 upsert**；**这个功能不是对所有数据库都适用 —— 目前只支持 Oracle 和 MySQL** |
| 2 | **upsert 功能不会删除任何行** |

> [!note] 核心考点
> `UPDATE` vs `UPSERT`：**`--update-key` 只更不插；`--update-key` + `--update-mode allowinsert` = upsert（更+插，但不删）**，且**仅 Oracle / MySQL 支持**。

### 5.6 使用存储过程

**问题：** 数据库有存储过程用于集成数据，从而代替简单的 INSERT。

**解决：用 `--call` 代替 `--table`。**

```bash
sqoop export \
--connect jdbc:mysql://mysql.example.com/sqoop \
--username sqoop \
--password sqoop \
--call populate_cities
```

**讨论：**

| # | 要点 |
|---|---|
| 1 | **调用存储过程时可以带参数**，例：**`CALL populate_cities(?, ?, ?)`** |
| 2 | **由于 Sqoop 是个并发运行的工具，因此存储过程是以并行的方式运行**。**复杂的存储过程导致更高的负载在数据库服务器上** ⇒ **使用该功能时最好使用简单逻辑的存储过程；逻辑运算放在 Hadoop 端，以至于可以直接插入目标表中** |

### 5.7 导出列集合

**问题：** 数据库中的表的列数量比 HDFS 上的多。

**解决：用 `--columns` 指定列的顺序集合。**

```bash
sqoop export \
--connect jdbc:mysql://mysql.example.com/sqoop \
--username sqoop \
--password sqoop \
--table cities \
--columns country,city
```

- **通过 `--columns` 指定哪些列、以什么顺序在 Hadoop 中。**

**讨论：**

| # | 要点 |
|---|---|
| 1 | **默认情况下，Sqoop 假设 HDFS 上的数据与数据库中的表有同样的顺序和列数量** |

> [!warning] 易错点
> `--columns` 同时决定了**列子集**和**顺序**；HDFS 数据必须按这个顺序提供，否则列错位。

### 5.8 给Null值编码

**问题：** 需要给 Null 值编码。

**解决（导出侧的参数名多了 `input-` 前缀）：**

```bash
sqoop export \
  --connect jdbc:mysql://mysql.example.com/sqoop \
  --username sqoop \
  --password sqoop \
  --table cities \
  --input-null-string '\\N' \
  --input-null-non-string '\\N'
```

**讨论：**

| # | 要点 |
|---|---|
| 1 | **对于 `VARCHAR`、`CHAR`、`NCHAR`、`TEXT` 可以使用 `--input-null-string` 来替换 NULL 值**；**其他类型的列使用 `--input-null-non-string`** |

> [!note] 核心考点：导入 vs 导出的 Null 参数对照
> | 方向 | 字符串列 | 非字符串列 |
> |---|---|---|
> | **导入 HDFS**（2.10） | **`--null-string`** | **`--null-non-string`** |
> | **导出 RDBMS**（5.8） | **`--input-null-string`** | **`--input-null-non-string`** |

### 5.9 导出损坏的数据

**问题：** 输入数据导入失败：

```
java.io.IOException: Can't export data, please check task tracker logs
```

**解决：** **查看 map task 的日志。**

**讨论：**

| # | 要点 |
|---|---|
| 1 | **Sqoop 的日志可以展示哪个列出现导入问题，但是 Sqoop 不能跳过损坏的数据** |

> [!warning] 易错点
> **Sqoop 没有"跳过坏记录"的开关** —— 一条坏数据会让整个导出 job 失败。需要在上游（Hadoop 端）先清洗干净，或用 `--num-mappers` 缩小排查范围。

---

## 参数速查表

| 参数 | 方向 | 作用 |
|---|---|---|
| `--connect` / `--username` / `--password` | 通用 | 连接串与凭据 |
| `-P` | 通用 | **交互式输入密码** |
| `--password-file` | 通用 | 从 **HDFS** 上的文件读密码（权限建议 `400`，**结尾不加空格**） |
| `--table` | 通用 | 表名（导出侧可用 `--call` 换存储过程） |
| `--target-dir` | 导入 | 指定 HDFS 目标目录（**必须不存在**） |
| `--warehouse-dir` | 导入 | 多表导入的父目录（**`--query` 不可用**） |
| `--where` | 导入 | 行过滤（**慎用高级函数**） |
| `--as-sequencefile` / `--as-avrodatafile` | 导入 | 二进制格式 |
| `--compress` / `--compression-codec` | 导入 | 压缩（默认 **GZip**） |
| `--direct` | 导入 | 走原生工具（**仅 MySQL/PostgreSQL，仅文本输出**） |
| `--map-column-java` | 导入 | 覆盖 Java 类型映射 |
| `--num-mappers N` | 通用 | 并行度（**只是 hint**） |
| `--null-string` / `--null-non-string` | 导入 | 空值编码（默认小写 `null`） |
| `--input-null-string` / `--input-null-non-string` | 导出 | 空值识别 |
| `--incremental append\|lastmodified` | 导入 | 增量模式 |
| `--check-column` / `--last-value` | 导入 | 增量判定列与起点 |
| `--query` + `$CONDITIONS` + `--split-by` | 导入 | 自由查询导入 |
| `--boundary-query` | 导入 | 自定义 min/max 边界查询 |
| `--mapreduce-job-name` | 导入 | 重命名 MR job（默认 `QueryResult`） |
| `--export-dir` | 导出 | HDFS 源目录 |
| `--batch` | 导出 | JDBC 批量 |
| `-Dsqoop.export.records.per.statement` | 导出 | 单语句记录数 |
| `-Dsqoop.export.statements.per.transaction` | 导出 | 单事务语句数 |
| `--staging-table` / `--clear-staging-table` | 导出 | 事务化导出 |
| `--update-key` / `--update-mode allowinsert` | 导出 | UPDATE / UPSERT |

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. Sqoop 是分布式服务吗？安装位置怎么定？它依赖哪些 libraries？
> 2. rpm 安装时配置文件和日志分别在哪个目录？安装命令是什么？
> 3. binary 文件命名里如何识别支持的 Hadoop 版本？
> 4. **JDBC 驱动和连接器各自是什么、区别是什么？为什么两者都要有？**
> 5. 多台机器跑 Sqoop 时连接器需要在每台都装吗？注册连接器要建哪个目录、文件里写什么？
> 6. Sqoop 命令行格式的四段分别是什么？`-Dname=value` 属于哪一段？
> 7. 整表导入的最小命令长什么样？默认输出格式是什么？文件落在哪个路径？
> 8. **Sqoop 导入的三阶段执行过程是什么？**
> 9. `--target-dir` 与 `--warehouse-dir` 的区别？不加参数时默认导入到哪里？
> 10. `--target-dir` 对目标目录有什么硬性要求？为什么？
> 11. `--where` 里用高级函数会带来什么后果？最佳实践是什么？
> 12. 保护密码的两种方式？密码文件必须在哪个文件系统上？权限设成几？**为什么不能在密码末尾加空格？**
> 13. Sqoop 支持哪三种导入格式？哪两种是二进制？
> 14. **SequenceFile 里 key 和 value 各是什么？**为什么 value 用 `NullWritable`？
> 15. `--compress` 默认用什么压缩？默认 file 扩展名？换成 BZip2 的完整 codec 类名是什么？
> 16. **哪些压缩格式可切分、哪些不可切分？**
> 17. 如果 `mapred.output.compress` 关闭会怎样？
> 18. `--direct` 模式的三条限制是什么？MySQL 用的是哪两个本地工具？
> 19. 什么场景下必须手动改类型映射？Java int 的上限是多少？写出 `--map-column-java` 的语法。
> 20. `--num-mappers` 是硬约束还是提示？4 行数据的表设 `--num-mappers 10` 会怎样？mapper 数增多的副作用？
> 21. CSV 导入时代入空字段的默认值是什么？如何改成 `\\N`？字符串列与非字符串列各用什么参数？
> 22. `import-all-tables` 是并行还是串行？能不能用 `--target-dir`？怎么排除某些表？
> 23. 增量导入需要哪三个参数？`--check-column` 一般选什么列？
> 24. **`append` 模式的致命局限是什么？**（历史行被改会不会重导？）
> 25. `lastmodified` 模式要求哪一类型的列？该列的值应该怎么维护？**没有该列的行会怎样？**
> 26. **`lastmodified` 会跑几个 MapReduce job？各自做什么？**
> 27. 如何创建/列出/查看/删除/执行一个 Sqoop job？**job 的最大价值是什么（谁来更新 last-value）？**
> 28. 想免密码跑 job 有哪两种方式？写出把密码存进 metastore 的那段 XML（属性名 + 值）。
> 29. 如何在不改 job 定义的前提下追加参数？写出命令形。
> 30. **metastore 内置数据库是什么？默认端口？服务端端口参数名？客户端自动连接参数名？**
> 31. `--query` 模式为什么比整表导入慢？缺少元数据导致必须手动补哪些参数？
> 32. **`$CONDITIONS` 的作用与替换时机？什么条件下可以省略它？**
> 33. `--query` 能用 `--warehouse-dir` 吗？
> 34. 不加 `--boundary-query` 时 Sqoop 怎么算边界？为什么慢？对边界查询列的类型有什么要求？边界表必须出现在 query 里吗？
> 35. 为什么 `--query` 生成的 MR job 需要重命名？默认名是什么？用什么参数改名？改名后在哪里能看到？
> 36. 遇到 `Duplicate Column identifier specified` 怎么改？根本冲突原因是什么（为何列名必须唯一）？
> 37. 导出时目标表有什么前置要求？Sqoop 又是怎么用它的元数据的？
> 38. 批量导出有哪三种手段？每种各自的缺点是什么？能不能组合？
> 39. **`sqoop.export.records.per.statement` 生成的 SQL 长什么样？**为什么可能失败？
> 40. `--staging-table` 保证的是什么语义？它的三条注意事项？
> 41. `--clear-staging-table` 用什么 SQL 清理？
> 42. `--update-key` 生成的 SQL 里，该列出现在哪里？其余列出现在哪里？**Hadoop 端的新增行会怎样？**
> 43. **upsert 怎么写？目前支持哪些数据库？会不会删除行？**
> 44. 导出怎么调用存储过程？带怎么写？为什么建议存储过程逻辑要简单？
> 45. 表列多于 HDFS 列时怎么办？默认假设是什么？
> 46. **导出侧的 Null 参数叫什么？与导入侧如何对应？**
> 47. 导出遇到 `Can't export data` 怎么办？**Sqoop 能不能跳过坏数据？**
> 48. 原文中哪些命令/代码存在明显笔误？（至少说出 3 处）

## 相关笔记

- [[Sqoop]]
- **HDFS**
- **Hadoop**
- [[MapReduce]]
- **Hive**
- [[HBase]]
- [[JDBC]]
- **RDBMS**
- **增量导入**
- **SequenceFile**
- **Avro**
- **Writable**
- **GZip**
- **BZip2**
- **LZO**
- **Snappy**
- **HSQLDB**
- **metastore**
- **upsert**
- **数据集成**

---

## 未纳入源文件

> [!warning] 语料覆盖范围说明
> 本笔记依据五个成员语料生成：
> - **第 1 章 概述**：覆盖 **1.1 / 1.2 / 1.3 / 1.4**（其中 3.4 风格的 "问题/解决/讨论" 体从 1.2 开始）。
> - **第 2 章 导入数据**：覆盖 **2.1 ~ 2.11**，**章节完整**。
> - **第 3 章 增量导入数据**：覆盖 **3.1 ~ 3.6**，**章节完整**；但 **3.4 的「讨论」部分在语料中为空**。
> - **第 4 章 自由形式查询导入**：覆盖 **4.1 ~ 4.4**，**章节完整**。
> - **第 5 章 导出**：覆盖 **5.1 ~ 5.9**，**章节完整**。
> - **第 6 章及以后全部缺失**（通常包括 Sqoop 与 Hive/HBase 集成、大对象、Sqoop2 等内容）。
> - 全部语料为 docx/OCR 抽取，**无页码标记**，故标题只带编号。已标注的原文笔误包括：`-chown` 应为 `-chmod`、"报错"应为"保存"、`--compresssion-codec` 拼写、`1.1.` 多余尾点、4.4 示例 SQL 缺逗号、`$Sqoop/lib` 应为 `$SQOOP_HOME/lib`。

