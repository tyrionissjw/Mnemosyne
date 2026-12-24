---
title: "Oracle（1）合集：MERGE / NULL 与 CHAR / 分析函数 / 层次查询 / 开发误区 / 类型转换 / 优化工具 / 锁 / 动态 SQL"
source: "Merge方法.docx; NULL和CHAR.docx; Oracle分析函数.docx; Oracle层次查询.docx; Oracle开发工具以及使用.docx; Oracle开发误区探索.docx; Oracle自动类型转换.docx; where in list问题解析.docx; 优化与策略工具.docx; 利用锁特性避免重复启动同一程序.docx; 动态SQL扩展.docx"
author: ""
tags:
  - 数据库/Oracle
  - Oracle/SQL开发
  - Oracle/性能优化
  - Oracle/NULL与类型
  - Oracle/分析函数
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 49921
---

# Oracle（1）合集：MERGE / NULL 与 CHAR / 分析函数 / 层次查询 / 开发误区 / 类型转换 / 优化工具 / 锁 / 动态 SQL

> [!abstract] 合集主线
> 11 篇独立 Oracle 技术文章，围绕"**把 SQL 写对、写快、写稳**"三件事：
> - **写对**：**NULL** 语义与陷阱（第 2 篇最重）、**自动类型转换**、开发误区、`WHERE IN LIST` 解析
> - **写快**：**分析函数**（第 3 篇）、**执行计划**与优化工具（第 9 篇）、`CHAR`/`VARCHAR2` 对索引的影响
> - **写稳**：**MERGE INTO**（第 1 篇）、**层次查询**（第 4 篇）、锁特性防重复启动（第 10 篇）、**动态SQL**（第 11 篇）
>
> 一句话：**Oracle 开发里 90% 的诡异问题，追根溯源都是 NULL、隐式类型转换和"没加 WHERE 的全量 UPDATE"。**

---

## 目录概览

| 篇 | 标题 | 核心考点 |
|---|---|---|
| 1 | Merge 方法 | `MERGE INTO` 语法、10g 四点完善、ORA-30926、`DELETE` 子句顺序、`USING` 空值、更新自己 |
| 2 | NULL 和 CHAR | **NULL** 的 10 个面（判断、运算、函数、索引、SQL、PL/SQL）、"令人讨厌的 CHAR" |
| 3 | Oracle 分析函数 | `OVER(...)`、`PARTITION BY`、`ORDER BY`、窗口子句、排名/累计/移动聚合 |
| 4 | Oracle 层次查询 | `CONNECT BY`、`START WITH`、`LEVEL`、`SYS_CONNECT_BY_PATH` |
| 5 | Oracle 开发工具以及使用 | 常用工具与用途 |
| 6 | Oracle 开发误区探索 | 常见开发误区 |
| 7 | Oracle 自动类型转换 | 隐式转换规则、对索引的影响 |
| 8 | where in list 问题解析 | `IN` 列表的解析与改写 |
| 9 | 优化与策略工具 | 优化思路与工具链 |
| 10 | 利用锁特性避免重复启动同一程序 | `DBMS_LOCK` / 排他锁做单例控制 |
| 11 | 动态 SQL 扩展 | 动态 SQL 的写法与适用边界 |

> [!tip] 复习顺序建议
> 先读**第 2 篇 NULL**（它是后面类型转换、NOT IN、UPDATE 陷阱的地基），再读**第 7 篇类型转换**和**第 6 篇误区**，最后读第 1、3、4、10、11 这些"技巧篇"。

---

## 篇 1 Merge 方法

> [!abstract] 本篇主线
> `MERGE` 用一条语句完成"**匹配的更新、不匹配的插入**"，避免先查后判的往返。
> 结构：**语法 → 10g 的 4 点完善 → 3 个误区 → 2 个巧妙应用**。

---

### 1.1 MERGE 的语法

```sql
MERGE [hint] INTO [schema.]table [t_alias]
USING [schema.] {table | view | subquery} [t_alias]
   ON (condition)
WHEN MATCHED THEN merge_update_clause
WHEN NOT MATCHED THEN merge_insert_clause;
```

| 子句 | 作用 |
|---|---|
| `INTO` | **目标表**（要被更新/插入的表） |
| `USING` | **源**（表 / 视图 / 子查询） |
| `ON (condition)` | **匹配条件** |
| `WHEN MATCHED THEN` | 匹配上 → 执行 `UPDATE` |
| `WHEN NOT MATCHED THEN` | 没匹配上 → 执行 `INSERT` |

### 1.2 Oracle 10g 中的 MERGE 完善（四点）

#### ① UPDATE 和 INSERT 动作可只出现其中一个

```sql
-- 只 UPDATE
MERGE INTO T2
USING T1
   ON (T1.NAME = T2.NAME)
WHEN MATCHED THEN
UPDATE
   SET T2.MONEY = T1.MONEY;

-- 只 INSERT
MERGE INTO T2
USING T1
   ON (T1.NAME = T2.NAME)
WHEN NOT MATCHED THEN
INSERT VALUES (T1.NAME, T1.MONEY);
```

> [!note] 版本意义
> 10g 之前 `WHEN MATCHED` 和 `WHEN NOT MATCHED` 必须同时出现；10g 起**可只写其中一个**。

#### ② 可对 MERGE 语句加条件

```sql
MERGE INTO T2
USING T1
   ON (T1.NAME = T2.NAME)
WHEN MATCHED THEN
UPDATE
   SET T2.MONEY = T1.MONEY
 WHERE T1.NAME = 'A';      -- 或 T2.NAME = 'A'
```

> [!tip] 等价关系
> 这**相当于在 `ON` 中加入了 `T1.NAME = 'A'`（或者 `T2.NAME='A'`）**。

#### ③ 可用 DELETE 子句清除行

```sql
MERGE INTO T2
USING T1
   ON (T1.NAME = T2.NAME)
WHEN MATCHED THEN
UPDATE
   SET T2.money = T1.money + T2.money
DELETE WHERE (T2.NAME = 'A');    -- 或 (T1.NAME = 'A')
```

> [!warning] DELETE 子句的语义（必背）
> **当满足 ON 中的条件时，并且满足 WHERE 中的条件，关联上的目标表的记录会被删除，不会删除源表。**

#### ④ 无条件方式 INSERT（`ON (1=2)` 技巧）

```sql
MERGE INTO T2
USING T1
   ON (1=2)                      -- 永远不匹配 → 全部走 INSERT 分支
WHEN NOT MATCHED THEN
INSERT VALUES (T1.NAME, T1.MONEY);
```

> [!note] 等价
> **等同于 `INSERT ... SELECT ...`**。

### 1.3 MERGE 误区探索

#### ① ORA-30926：无法获得一组稳定的行

| 项 | 说明 |
|---|---|
| **报错** | **`ORA-30926` 无法获得一组稳定的行** |
| **原因** | **目标表对应了源表的两条记录**（ON 条件在源表侧不唯一） |
| **解决** | **对源表和目标表的主键进行关联，而且效率较高** |
| **反例** | **如果目标表的多条记录对应了源表的一条记录，则不会出错，目标表都会更新** |

> [!tip] 记忆法
> **MERGE 要求"源表侧一行最多匹配目标表一行"。** 目标表多行↔源表一行是允许的（都更新）；源表多行↔目标表一行会报 ORA-30926。

#### ② DELETE 子句的 WHERE 顺序必须在最后

```sql
-- ❌ 报错写法（① 和 ② 顺序反了）
MERGE INTO T2
USING T1
   ON (T1.NAME = T2.NAME)
WHEN MATCHED THEN
UPDATE
   SET T2.money = T1.money + T2.money
DELETE WHERE (T2.NAME = 'A')   -- ①
WHERE T1.NAME = 'A';           -- ②   ← 必须互换顺序
```

> [!warning] 两个硬约束
> 1. **`DELETE` 子句的 WHERE 顺序必须在最后**（`UPDATE ... SET ... [WHERE ...] DELETE WHERE ...`）。
> 2. **`UPDATE` 和 `DELETE` 必须同时出现**（DELETE 只能挂在 UPDATE 分支里）。

#### ③ 更新同一张表的数据时，需要注意 USING 的空值

**场景**：T2 表数据为 `(A, 30)`、`(C, 20)`，想把 `NAME='D'` 的记录更新为 100，没有就插入 `('D', 200)`。

```sql
-- ❌ 看似合理，实际 T2 没变化
MERGE INTO T2
USING (SELECT * FROM T2 WHERE NAME='D') T
   ON (T.name = T2.name)
WHEN MATCHED THEN
UPDATE
   SET T2.MONEY = 100
WHEN NOT MATCHED THEN
INSERT
  VALUES ('D', 200);
```

> [!warning] 根因
> **原因是 `USING` 必须包含要更新或插入的行**，而第一个 `SELECT * FROM T2 WHERE NAME='D'` **根本没有这一行**（源为空 → 没有任何分支被触发）。

**改造方案**（用聚合保证 `USING` 至少返回一行）：

```sql
MERGE INTO T2
USING (SELECT COUNT(*) CNT FROM T2 WHERE NAME='D') T
   ON (T.CNT <> 0)
WHEN MATCHED THEN
UPDATE
   SET T2.MONEY = 100
WHEN NOT MATCHED THEN
INSERT
  VALUES ('D', 200);
```

### 1.4 MERGE 巧妙应用

#### ① 更新自己：互换两行的值

**需求**：将 TEST 记录中 `ID=1` 的 NAME 改为 `ID=2` 的 NAME 的值，将 `ID=2` 的 NAME 改为 `ID=1` 的 NAME 的值（**互换**）。

> [!question] 为什么直接 UPDATE 不行？
> 如果直接 `UPDATE TEST SET NAME = (SELECT NAME FROM TEST WHERE ID=2) WHERE ID=1`，**则 ID=1 的值已经改变了，就不能再更新 ID=2 的记录**。

**解决**：**构造一个虚拟表 T，然后根据虚拟表和真实的表进行更新**。

```sql
MERGE INTO TEST
USING (SELECT 1 id, (SELECT name FROM test WHERE id=2) name FROM DUAL
       UNION ALL
       SELECT 2,    (SELECT name FROM test WHERE id=1)      FROM DUAL
      ) t
   ON (test.id = t.id)
WHEN MATCHED THEN
UPDATE
   SET test.name = t.name;
```

#### ② MERGE + ROWID

**用一个已查询的结果集更新自己**：

```sql
MERGE INTO test
USING (
    WITH T AS
     (SELECT 1 id, (SELECT name FROM test WHERE id=2) name FROM DUAL
      UNION ALL
      SELECT 2,    (SELECT name FROM test WHERE id=1)      FROM DUAL
     )
    SELECT test.id, test.rowid AS rn, t.name
      FROM test, t
     WHERE test.id = t.id
      ) n
   ON (test.rowid = n.rn)
WHEN MATCHED THEN
UPDATE
   SET test.name = n.name;
```

> [!note] 两版的区别
> - ① 用 **`test.id = t.id`** 做 ON 条件（逻辑主键关联）；
> - ② 用 **`test.rowid = n.rn`** 做 ON 条件（**物理行地址关联**，在源查询里先把 `ROWID` 取出来）。
> 用 `ROWID` 关联可以绕开目标表没有可用唯一键的场景。

---

## 篇 2 NULL 和 CHAR

> [!abstract] 本篇主线
> 两部分：**NULL**（11 个小节全覆盖）与 **CHAR**（"令人讨厌的 CHAR"）。
> 一句话：**NULL 是"未知"，不是"空"；CHAR 是"伪装的 VARCHAR2"，没有性能优势只有麻烦。**

---

### 2.1 NULL 基础

#### 2.1.1 NULL 的本质与自适应性

- **NULL 在 Oracle 中是很特殊的值，任何类型的值都可以是 NULL。**
- **字面量 NULL，可以认为它是无类型的。**
- **但是和类型有关的 NULL**，比如有个 `VARCHAR2` 类型的列，某个单元格值为 NULL，**那么这个 NULL 就是 VARCHAR2 类型的**。
- 因此，**NULL 具有自适应性**。

> [!note] 出现条件
> **任何没有 `NOT NULL` 约束或主键约束的列都可能出现 NULL 值。**

#### 2.1.2 空字符串与 NULL

- **Oracle 把空字符串 `''`（不是空格）看成与 NULL 等价**，**但是 Oracle 不建议我们把它们当做是相同的东西**，因为**未来版本有可能改变这个规则**。
- 理由：**毕竟 `''` 的类型是字符串类型，而 NULL 的类型具有自适应性。`''` 只是 NULL 在字符类型中的特殊表现值而已。**

```sql
SELECT DUMP(NULL), DUMP('') FROM DUAL;
-- 结果：NULL  NULL
```

> [!warning] DUMP 结果的解读易错
> **虽然从结果上看它们都一样，但是 DUMP 的结果显示为 NULL，这个 NULL 其实是字符串 'NULL'，是 DUMP 函数结果。**

#### 2.1.3 NULL 的不可见性与显示设置

- **NULL 是空值是不可见的**；**如果 SQL 查询中混入其他不可见字符如空格、TAB 等，它们都是不可见字符，但是它们不是 NULL**，这样就**不容易区别查询到的单元格值是否为 NULL**。
- **SQL*PLUS 中默认的 NULL 显示是空的**：`SELECT NULL FROM DUAL;` 显示为 `-`。

```sql
SET NULL UNKNOWN    -- 使 NULL 显示为 UNKNOWN
SET NULL ''         -- 重置为默认
```

### 2.2 NULL 的判断和比较运算符

> [!warning] 判断 NULL 必须用 `IS NULL` / `IS NOT NULL`
> 下面**都是错误的用法**（**WHERE 的结果都是 `UNKNOWN`**）：

```sql
SELECT * FROM DUAL WHERE DUMMY = NULL;    -- ❌ UNKNOWN
SELECT * FROM DUAL WHERE DUMMY <> NULL;   -- ❌ UNKNOWN
SELECT * FROM DUAL WHERE ''   = NULL;     -- ❌ UNKNOWN
SELECT * FROM DUAL WHERE ''   = '';       -- ❌ UNKNOWN
```

```sql
SELECT * FROM DUAL WHERE NULL IS '';      -- ❌ 该语句报错
```

> [!note] 报错原因
> **`IS` 必须和 `NULL` 或者 `NOT NULL` 在一起组成** —— 这**从而看出 NULL 和空字符串的第一个区别**。

**正确写法**：

```sql
SELECT * FROM DUAL WHERE DUMMY IS NULL;   -- ✅
SELECT * FROM DUAL WHERE ''    IS NULL;   -- ✅
SELECT * FROM DUAL WHERE NULL  IS NULL;   -- ✅
```

### 2.3 NULL 的算术和逻辑运算

| 运算 | 结果 |
|---|---|
| `+`、`-`、`*`、`/` 等算术运算 | **结果还是 NULL** |
| **连接操作符 `||`** | **NULL 被忽略** |

```sql
SELECT 'ABC' || NULL        FROM DUAL;   -- 结果：ABC
SELECT CONCAT(NULL, 'ABC')  FROM DUAL;   -- 结果：ABC
```

### 2.4 NULL 与函数

**总原则**：**Oracle 很多函数对 NULL 有特别规定，经常是某个参数是 NULL，则返回结果是 NULL。**

#### ① NVL(expr1, expr2)

**类型转换规则**：

| 情形 | 规则 | 返回值类型 |
|---|---|---|
| a. **expr1 是字符类型** | **在比较前 expr2 转为 expr1 类型** | **expr1 所在字符集的 VARCHAR2 类型** |
| b. **expr1 是数值类型** | Oracle **检查 expr1 和 expr2 的数值类型优先级**，将**优先级低的参数类型转换为优先级高的参数类型** | **优先级高的那个类型** |
| c. **expr1 是字面量 NULL，expr2 是非 NULL** | **转为 expr2 类型** | **expr2 类型** |

- **数值类型优先级：`binary_double` > `binary_float` > `number`**
- **如果类型不同会采用自动类型转换，如果转换失败则出错。**

```sql
SELECT NVL(NULL, 0) FROM DUAL;
--   0     ← 数值类型（SQL*PLUS 中数值右对齐、字符左对齐）

SELECT NVL(TO_CHAR(NULL), 0) FROM DUAL;
--   0     ← 结果返回字符类型

SELECT NVL('', 0) FROM DUAL;
--   0     ← 结果返回字符类型（空字符串被认为是字符类型，和第一个对比 NULL 和 '' 还是有区别的）

SELECT NVL(TO_NUMBER(NULL), 'abc') FROM DUAL;   -- ❌ 报错，因为 'abc' 不能转换为数值类型
```

#### ② NVL2(expr1, expr2, expr3)

- **expr1 如果是 NULL，则返回 expr3，否则返回 expr2。**
- **这里需要 expr2 和 expr3 类型一致，和 expr1 没关系。**

| 情形 | 规则 |
|---|---|
| a. **expr2 是字符类型** | **在比较前将 expr3 转为 expr2 类型**；**如果 expr3 是字面量 NULL，则没有必要转换** |
| b. **expr2 是数值类型** | **检查 expr2 和 expr3 的数值类型优先级**，将低优先级的转为高优先级的，返回高优先级的类型 |
| c. **expr2 是字面量 NULL，expr3 不是 NULL** | **返回值是 expr3 类型** |

#### ③ NULLIF(expr1, expr2)

- **判断 expr1 和 expr2 是否相等，若相等则返回 NULL，否则返回 expr1。**
- **expr1 和 expr2 只在同族之间自动类型转换比较，不同类型报错。**
- **另外 expr1 不能是字面量 NULL。**

```sql
SELECT NULLIF('1', 1) FROM DUAL;   -- ❌ 报错（类型不同族）
```

> [!warning] 版本相关现象（如实记录原文测试结果）
> **expr1 不能是字面量 NULL，但是可以是来自表中的列值为 NULL（因为有类型）**，所以"直接将字面量 NULL 转为指定类型也应该可以"。
> 但是原文实测：**`NULLIF(TO_NUMBER(NULL), 1)` 在 10.2.0.1 下不行，`TO_CHAR`、`TO_DATE` 可以。**
> **如果 `TO_NUMBER` 加了格式就可以**，如 `TO_NUMBER(NULL, '9')`：

```sql
SELECT NULLIF(TO_NUMBER(NULL, '9'), 1) FROM DUAL;   -- 认为它们相等，返回 NULL
```

#### ④ COALESCE(expr1, expr2, ..., exprn)

- **从左到右返回第一个非 NULL 值；若所有的列表元素值都为 NULL，则返回 NULL。**
- **它实现的功能可以用 NVL、CASE WHEN 或 DECODE 代替**，当然**对于第 1 个非 NULL 值，这个函数最简单**。
- **此函数列表的元素类型要求同一类型族，否则报错。**

```sql
SELECT COALESCE(NULL, '1', 2) FROM DUAL;   -- ❌ 报错
-- 因为第一个参数是字面量 NULL，所以以第 2 个参数类型为准，
-- 第三个参数应该是字符类型，因此报错
```

#### ⑤ CASE 表达式和 DECODE 函数处理 NULL

**两种 CASE**：

```sql
-- Simple Case
SELECT CASE NULL WHEN NULL THEN 'NULL' ELSE 'NOT NULL' END FROM DUAL;

-- Searched Case
SELECT CASE WHEN '' IS NULL THEN 'NULL' ELSE 'NOT NULL' END FROM DUAL;
```

**CASE 和 DECODE 的区别（必背）**：

| # | 区别 |
|---|---|
| a | **Simple Case 无法匹配 NULL 值，而 DECODE 可以**；**如果不需要匹配 NULL 值，则它们功能一样** |
| b | **Searched Case 使用范围更广泛，可以对非等值条件及 NULL 进行判断**；**而 DECODE 和 Simple CASE 要实现非等值判断比较麻烦，可以与 `SIGN` 函数配合使用** |

> [!tip] 选型建议
> **所以一般能使用 DECODE 解决的尽量使用 DECODE，否则考虑使用 Searched Case。**

```sql
SELECT CASE 'A' WHEN '1' THEN 1 WHEN '9' THEN 3 ELSE '' FROM DUAL;   -- ❌ 报错
```

> [!warning] 报错原因（NULL 与 '' 的关键区别）
> **因为 `''` 和 NULL 不同，`ELSE NULL` 是可以的，因为 `THEN` 和 `ELSE` 后的值类型必须一致**：这里本应获得 NUMBER 类型，但 `''` 却是 CHAR 类型；**如果用 `ELSE NULL`，NULL 具有自适应性所以可以**。

**DECODE 的常见用途**（三个）：

**a. DECODE 实现按字段内容分组**

```sql
SELECT DECODE(title, 'VP',  'CEO_VP',
                     'CEO', 'CEO_VP',
                            'OPERATION') title,
       COUNT(1) title_cnt
  FROM t
 GROUP BY DECODE(title, 'VP', 'CEO_VP', 'CEO', 'CEO_VP', 'OPERATION');
```

- 也可以用 CASE 代替：

```sql
GROUP BY CASE title WHEN 'VP'  THEN 'CEO_VP'
                    WHEN 'CEO' THEN 'CEO_VP'
                    ELSE 'OPERATION' END
```

- **由于 Simple Case 无法匹配 NULL，还是使用 DECODE 较好**（或用 Searched Case）：

```sql
GROUP BY CASE WHEN title IN ('VP','CEO') THEN 'CEO_VP' ELSE 'OPERATION' END
```

**b. DECODE 实现按字段内容排序**

```sql
-- 部门字段值为：部门A、部门B、部门C；要求按 部门A -> 部门B -> 部门C 排序
ORDER BY DECODE(dept_name, '部门A', 1, '部门B', 2, '部门C', 3);
```

**c. 使用 DECODE 实现固定行转列**

数据（`id, emp_name, done_type, done_count`）：

```text
1, 'dj', '测试量', 10
1, 'dj', '开发量', 20
1, 'dj', '上线量', 21
1, 'wj', '测试量', 11
1, 'wj', '开发量', 22
1, 'wj', '上线量', 25
```

```sql
SELECT emp_name,
       SUM(DECODE(done_type, '测试量', done_count, 0)) "测试量",
       SUM(DECODE(done_type, '开发量', done_count, 0)) "开发量",
       SUM(DECODE(done_type, '上线量', done_count, 0)) "上线量"
  FROM work_rec
 GROUP BY emp_name;
```

| emp_name | 测试量 | 开发量 | 上线量 |
|---|---|---|---|
| dj | 10 | 20 | 21 |
| wj | 11 | 22 | 25 |

### 2.5 NULL 与索引（本篇最实用的一节）

#### ① B\*TREE 索引不储存"全为 NULL"的行

```sql
CREATE UNIQUE INDEX idx_t ON t (a, b);
INSERT INTO t VALUES (1, NULL);
INSERT INTO t VALUES (NULL, NULL);
INSERT INTO t VALUES (NULL, 1);
-- 表分析后：
SELECT index_name, num_rows FROM user_indexes WHERE index_name = 'IDX_T';
```

> [!note] 结果
> **结果只有 2 条 —— `(NULL, NULL)` 这条数据没储存在索引中。**
> **对于该唯一索引，再次插入 `(1, NULL)` 会报唯一索引错误**（说明部分 NULL 的组合仍受唯一约束）。

#### ② `IS NULL` 默认走全表扫描

- **`SELECT * FROM t WHERE a IS NULL` 会进行全表扫描**，因为**有条件 `a IS NULL` 可能会找到 `(NULL, NULL)` 的记录，所以无法保证走索引**。
- **但是如果 a 或 b 列有 `NOT NULL` 约束，则 `a IS NULL` 可以走索引**；
- **或者 `a IS NULL AND b IS NOT NULL` 也可以走索引。**

> [!warning] 建表时的实践结论
> **由于全为 NULL 的列无法储存在索引中，因此在建表时需要特别注意加上 `NOT NULL` 约束的设置。**
> **如果本来某个列就是 `NOT NULL` 的，但是在设计的时候没有加这个约束，可能就会导致最终的执行计划比较差。**

#### ③ 技巧一：建"假列"复合索引让 `IS NULL` 走索引

**场景**：某列有一些 NULL 值，但占的比例很少，希望 `IS NULL` 条件能够走索引，**但又不想建立像上面一样的复合索引或增加 `NOT NULL` 约束**。

```sql
CREATE INDEX idx_t ON t (a, 0);      -- 后置列用常量 0
INSERT INTO t VALUES (1, NULL);
INSERT INTO t VALUES (NULL, NULL);
INSERT INTO t VALUES (NULL, NULL);
INSERT INTO t VALUES (NULL, 1);

SELECT index_name, num_rows FROM user_indexes WHERE index_name = 'IDX_T';
-- num_rows 有 4 行（全部进入索引）
SELECT * FROM t WHERE a IS NULL;      -- 执行计划走了索引
```

> [!note] 原理
> **建立类似 `(a, 0)` 的复合索引，后置列相当于有 `NOT NULL` 约束（常量 0 永远非空），这样 a 不管是否有 NULL，全部进入索引。**
> **又由于 `a IS NULL` 的量很少，CBO 决定 `a IS NULL` 走索引。**

#### ④ 技巧二：基于函数的索引实现"部分索引"

**场景**：列 status 只有"已处理/未处理"两种状态，**未处理的占很少（最多 10%），已处理的占 90%**，经常查询未处理的记录，**为了节省索引占用的空间，可以对未处理的记录索引、已处理的记录不索引**。

```sql
-- T 表中 a 列的值：1 表示已处理，0 表示未处理
CREATE INDEX idx_t ON t (DECODE(a, 0, 0, NULL));     -- 索引只储存一行，a=1 未储存

SELECT * FROM t WHERE DECODE(a, 0, 0, NULL) = 0;     -- 走索引，且节省存储空间
```

> [!tip] 记忆锚点
> **Oracle 没有"部分索引/过滤索引"语法，但可以用"函数索引把不想索引的行映射成 NULL"来模拟** —— 因为 B\*TREE 索引不存全 NULL 键。

### 2.6 NULL 与 SQL

#### ① DDL 中 NULL 的注意点（4 条）

| # | 规则 |
|---|---|
| a | **如果源表的列允许为 NULL，而且已经存在 NULL 值，那么此列不可修改为 `NOT NULL` 约束**（`ALTER TABLE T MODIFY A NOT NULL`） |
| b | **如果源表列没有 NULL 值，则可以修改为 `NOT NULL` 约束**；**原来 `NOT NULL` 约束修改为 NULL 约束是允许的**（`ALTER TABLE T MODIFY A NULL`） |
| c | **建表的时候 `NOT NULL` 和 `DEFAULT` 在一起，必须 `NOT NULL` 在 `DEFAULT` 后面** |
| d | **修改列允许 NULL 或 `NOT NULL` 约束，和 `DEFAULT` 在一起，和建表一样，也必须放在 `DEFAULT` 后面** |

```sql
CREATE TABLE t (a NUMBER DEFAULT 1 NOT NULL);   -- ✅ NOT NULL 在 DEFAULT 后
```

#### ② 在 NOT IN 非相关子查询中注意 NULL（经典陷阱）

**数据**：

```text
表 a:  (1, 'aa')  (2, 'bb')
表 b:  (1, 'aa')  (NULL, 'bb')
```

**期望**：查询 a 表中不在 b 表的记录 → 希望结果是 a 表的 `id=2` 的行。

```sql
SELECT * FROM a WHERE (id, name) NOT IN (SELECT id, name FROM b);
-- ❌ 没有结果
```

**原因分析**（原文推导，必背）：

```text
上面的 SQL 等价于：
  (id, name) NOT IN (SELECT 1, 'aa' FROM dual)
  AND
  (id, name) NOT IN (SELECT NULL, 'bb' FROM dual)

进一步展开：
  WHERE (id <> 1 OR name <> 'aa')
    AND (id <> NULL OR name <> 'bb')

对行 (2, 'bb')：
  (2 <> NULL) 返回 UNKNOWN
  ('bb' <> 'bb') 返回 FALSE
  UNKNOWN OR FALSE 的结果是 UNKNOWN
  → 行 (2,'bb') 被过滤掉，因此没结果
```

**三种解决方法**：

```sql
-- a. 使用外连接
SELECT a.id, a.name
  FROM a, b
 WHERE a.id   = b.id(+)
   AND a.name = b.name(+)
   AND (b.id IS NULL AND b.name IS NULL);
-- 因为有条件 (b.id IS NULL AND b.name IS NULL) 让匹配不上的记录在 b 表列补空，
-- 所以说明此行的 a 表数据必定不在 b 表中

-- b. 子查询实现（过滤掉 NULL）
SELECT * FROM a
 WHERE (id, name) NOT IN (SELECT id, name FROM b
                           WHERE id IS NOT NULL AND name IS NOT NULL);

-- c. 相关子查询 / NOT EXISTS
SELECT * FROM a WHERE (id, name) NOT IN (SELECT id, name FROM b
                                          WHERE a.id = b.id AND a.name = b.name);
SELECT * FROM a WHERE NOT EXISTS (SELECT 1 FROM b WHERE a.id = b.id AND a.name = b.name);
```

> [!note] 与优化器的关系
> **CBO 优化器很多时候会根据表的相关字段是否有 NULL 约束而导致执行计划不同**（呼应 Oracle（2）篇二第 6.2 节的 ANTI / FILTER 案例）。

#### ③ 集合、分组语句中的 NULL

**a. 集合运算与分组认为 NULL 相等**

- **集合处理 `UNION`、`INTERSECT`、`MINUS` 是不包含重复行的，如果某列中含有 NULL，其他列相同则认为是重复行。对分组语句也认为 NULL 是相等的。**

```sql
SELECT NULL, NULL FROM DUAL
UNION
SELECT NULL, NULL FROM DUAL
UNION
SELECT NULL, 1    FROM DUAL
UNION
SELECT NULL, 1    FROM DUAL;
-- 结果是两行：(NULL, NULL) 和 (NULL, 1)
```

```sql
WITH temp AS (
  SELECT NULL, 2    FROM DUAL UNION ALL
  SELECT NULL, 2    FROM DUAL UNION ALL
  SELECT NULL, NULL FROM DUAL UNION ALL
  SELECT NULL, NULL FROM DUAL
)
SELECT id, COUNT(*) cnt FROM temp GROUP BY id, num;
-- 结果两行：(NULL, 2) 和 (NULL, 2)
-- 由于 UNION ALL 不删除重复行，所以有两行分组，每行数量都是 2
```

**b. 聚合函数中的 NULL**

| 写法 | 行为 |
|---|---|
| **`COUNT(*)` 或 `COUNT(1)`** | **选出全部行，包含 NULL 列的统计** |
| **`COUNT(id)`（具体列）** | **选出不包含 id 为 NULL 的汇总** |

#### ④ NULL 的排序

- **默认情况下，认为 NULL 最大。**
- **通过 `NULLS FIRST` 指定 NULL 排在最前面，通过 `NULLS LAST` 指定排在最后面。**

```sql
SELECT * FROM t ORDER BY a NULLS LAST;
```

#### ⑤ NULL 与 UPDATE（本篇最贵的一个坑）

**数据**：

```text
test1: (3, 'aa')  (1, 'bb')
test2: (1, 'cc')  (2, 'dd')
```

**需求**：根据 test2 表中的 id 更新 test1 表中的 name（`id=3` 在 test2 中没有，本意是不更新）。

```sql
-- ❌ 错误写法：把 id=3 的 name 更新成了 NULL
UPDATE test1 a
   SET a.name = (SELECT b.name FROM test2 b WHERE a.id = b.id);
```

> [!warning] 事故原因（必背）
> **因为 Oracle 的 UPDATE 操作的有条件更新是需要加 WHERE 条件的，不加 WHERE 条件的就是全量 UPDATE；这时候如果没有匹配的记录，就会将相关字段更新为 NULL。**

```sql
-- ✅ 正确写法：加 WHERE EXISTS
UPDATE test1 a
   SET a.name = (SELECT b.name FROM test2 b WHERE a.id = b.id)
 WHERE EXISTS (SELECT 1 FROM test2 b WHERE a.id = b.id);
```

### 2.7 NULL 与 PL/SQL

#### ① NULL 是 PL/SQL Boolean 类型的第 3 个值

```sql
IF NULL THEN
  ...
ELSE
  ...
END IF;
```

- **走 ELSE 分支，可见 NULL 不是 TRUE，但是 NULL 却可以用于条件判断语句**；
- 说明 **NULL 是 Boolean 类型的一个特殊值：UNKNOWN，UNKNOWN 在 PL/SQL 中可以作为 Boolean 值使用**。

#### ② 动态语句的绑定变量与 NULL

- **绑定变量不能直接使用字面量 NULL**，因为 **PL/SQL 中动态语句要求传入的绑定变量必须是 SQL 类型，而字面量 NULL 是无类型的**。
- **如果一定要传入 NULL，则可以将 NULL 改为空字符串、`TO_NUMBER`、`TO_CHAR` 等函数进行转换，或定义一个未初始化的变量、直接传入变量等。**

```sql
EXECUTE IMMEDIATE v_sql USING NULL;   -- ❌ 报错
EXECUTE IMMEDIATE v_sql USING '';     -- ✅ 空字符串是字符类型
-- 或者：vbirth 是一个变量，但变量的值为 NULL
EXECUTE IMMEDIATE v_sql USING vbirth; -- ✅
```

#### ③ NULL 与性能

- **除非必要，不要在 `DECLARE` 时给变量定义 `NOT NULL` 约束。**

```sql
v_value NUMBER NOT NULL := 0;   -- ❌ 程序中对 v_value 赋值会进行 NOT NULL 检查，影响性能
```

#### ④ PL/SQL 中的 NULL 语句

**NULL 语句可以提高程序可读性**：

```sql
-- 条件判断中
IF condition THEN
   do_sth;
ELSE
   NULL;        -- 可以不写，写了增加可读性
END IF;

-- 异常处理中
EXCEPTION
  WHEN exp1 THEN do_sth;
  WHEN exp2 THEN do_sth;
  WHEN OTHERS THEN NULL;   -- ⚠ 最好不要这么做，会隐藏具体的异常信息

-- 与 GOTO 配合
IF status = 0 THEN
   GOTO endprc;
END IF;
<<endprc>>
NULL;              -- 因为 label 后面至少一个语句，当 label 后不想做任何事情时，写个 NULL 语句最简单
```

> [!warning] `WHEN OTHERS THEN NULL` 是反模式
> **会隐藏具体的异常信息**，排查问题时极为痛苦。

### 2.8 NULL 与空字符串的区别（总结 4 条）

| # | 区别 |
|---|---|
| ① | **`IS NULL` 和 `IS NOT NULL` 不可分割，不能写为 `IS ''` 或 `IS NOT ''`** |
| ② | **在 CASE 和 DECODE 以及一切具有类型要求的地方注意 NULL 和 `''` 的区别** |
| ③ | **NULL 在 PL/SQL 中可以作为 BOOLEAN 的第 3 个值，空字符串不行** |
| ④ | **PL/SQL 中绑定变量可以是空字符串，但传入 NULL 不行** |

---

### 2.9 令人讨厌的 CHAR

#### 2.9.1 CHAR 与 VARCHAR2 性能没区别

> [!warning] 破除迷信
> **CHAR 和 VARCHAR2 性能没区别，不能因为它是定长的、根据"空间换时间"原理就认为 CHAR 效率更高 —— CHAR 其实是伪装的 VARCHAR2。**

#### 2.9.2 CHAR 与 VARCHAR2 基础

**① 长度限制**：

| 场景 | CHAR | VARCHAR2 |
|---|---|---|
| **SQL 中** | **最多储存 2000 字节** | **最多储存 4000 字节** |
| **PL/SQL 变量** | **最多 32767 字节** | **最多 32767 字节**（与 CHAR 一样） |

**② 字符串的比较规则（三种）**：

| 规则 | 说明 | 适用范围 |
|---|---|---|
| **a. 填补空格比较规则** | 比较两个字符串，**如果长度不同，会在长度较短的字符串尾部填补空格，等长度一致后比较**；比较规则是**从左到右顺序比较，直到发现比较大的或比较完如果完全相同则结束比较**。比如 **`'a'` 与 `'a    '` 是相同的** | **仅适用字符字面量、CHAR 和 NCHAR 变量、`USER` 函数的返回值** |
| **b. 非填补空格比较规则** | **从左到右顺序比较**，发现大的或比较完完全相同则结束；**对于长度不同的字符串，如果前面一样，则字符串长的大**；**如果两个字符串相等，只有完全相等才相等** | **`VARCHAR2` 和 `NVARCHAR2`** |
| **c. 单个字符比较** | **大写字母 < 小写字母；数字内部按数字顺序比较；字母 > 数字；空格最小** —— 这个规则在大部分字符集都成立。**如果不清楚某个字符集的单个字符比较规则，可以使用 `DUMP` 函数查看** | 通用 |

```sql
SELECT DUMP('12'), DUMP('2'), DUMP('我') FROM DUAL;
-- A: type=96 len=2: 49,50    B: type=96 len=1: 50    C: type=96 len=3: 230,136,145
-- 从结果看：'我' > '2' > '12'
```

> [!warning] 字符型数字的排序陷阱
> **因此，对于字符型的数字比较会出现 1、40、5、8 这种现象**（字典序）。
> 解决：**在 SQL 中对字符型数字排序时改为 `ORDER BY id+0` / `id-0` / `TO_NUMBER(id)`，改成按数值类型排序。**

#### 2.9.3 CHAR 与 SQL

**① CHAR 列与字符常量比较（能查到，因为都是填补空格规则）**：

```sql
CREATE TABLE t (name CHAR(10));
INSERT INTO t VALUES ('test');
SELECT * FROM t WHERE name = 'test';   -- ✅ 可以查出
```

- **因为表 CHAR 类型的字段或变量的比较规则与字符常量一致**：表 t 的 name 为 `'test'` 的长度是 10，传入右值 `'test'` 长度是 4，**那么右值其实会转为 `'test      '`（后面补 6 个空格）后比较，相等**。

**② CHAR 列与 VARCHAR2 列比较（查不到！）**：

```sql
CREATE TABLE tt (name VARCHAR2(10));
INSERT INTO tt VALUES ('test');
SELECT * FROM t WHERE name IN (SELECT name FROM tt);   -- ❌ 查不出任何结果
```

> [!warning] 根因（必背）
> **这是因为表 t 和 tt 两个 name 的类型不一样**：表 t 的 CHAR 会填充空格，表 tt 的 VARCHAR2 不会填充空格。
> **并且，它们使用不填充空格规则进行比较，因为 CHAR 遇到 VARCHAR2 会转换为 VARCHAR2 类型，但是 CHAR 后面的空格在转换为 VARCHAR2 后保留。**

```sql
SELECT * FROM t WHERE name IN (SELECT RPAD(name, 10) FROM tt);   -- ✅ 可以查出
```

> [!note] 实践结论
> **当 CHAR 与 VARCHAR2 相互操作时，SQL 中经常会充斥着 `RPAD`、`TRIM` 等函数，因为只有这样才可以对 CHAR 处理好。**

**③ 把 CHAR 列改为 VARCHAR2 时要清理历史数据**：

```sql
ALTER TABLE t MODIFY name VARCHAR2(10);
```

- **在 name 字段是 CHAR 类型时插入的字段还是以定长储存，改为 VARCHAR2 时，不会改变原来记录的储存方式**；当然之后插入的数据会是变长的。
- **因此，需要使用 `UPDATE` 去除先前数据后面的空格。**

**④ 使用 CHAR 的两个坏处**：

| # | 坏处 |
|---|---|
| a | **CHAR 不仅浪费字段和索引的存储空间（因为它是定长，总是存储最大长度），而且很可能连索引都用不上**，因为**需要常对 CHAR 字段使用 `RPAD`、`TRIM` 等函数** |
| b | **当字段 name 长度变为 20，则需要修改程序 `RPAD(name, 20)`** |

#### 2.9.4 CHAR 与绑定变量（JDBC 的坑）

```sql
-- 场景：name 字段是 CHAR 类型
SELECT * FROM t WHERE name = ?;
```

```java
// ❌ 结果为空
ps.setString(1, "RPAD('test', 10)");
```

> [!warning] 原因
> **因为 JDBC 中的 `?` 是占位符，不理解绑定变量是什么意思**（不会把字符串当表达式执行）。

**两种正确改法**：

```sql
-- 改法 1：把函数写在 SQL 里
SELECT * FROM t WHERE name = RPAD(?, 10);
-- ps.setString(1, "test");
```

```sql
-- 改法 2：Java 侧自己补齐空格
SELECT * FROM t WHERE name = ?;
-- ps.setString(1, "test      ");   -- 后面加 6 个空格
```

> [!tip] 结论
> **以上都是 CHAR 导致的，因此不用 CHAR 而是用 VARCHAR2 可以避免上述麻烦。**

#### 2.9.5 CHAR 与 PL/SQL

```sql
DECLARE
  a CHAR(10) := 'abc';
  b VARCHAR2(10);
  c VARCHAR2(10);
BEGIN
  IF a = RPAD('abc', 10) THEN    -- TRUE，PL/SQL 中的 CHAR 还是定长补空格规则
    NULL;
  END IF;

  c := a;                        -- CHAR 类型赋给了 VARCHAR2，CHAR 会自动转为 VARCHAR2

  IF c = 'abc' THEN              -- FALSE，c 后面也带空格
    NULL;
  END IF;
END;
/
```

> [!note] 结论
> **PL/SQL 中的 CHAR 类似 SQL 中 CHAR 的规则，所以 PL/SQL 中也最好别用 CHAR。**
> **如果目前不想改变列的 CHAR 类型，那么在 PL/SQL 中最好使用 CHAR 类型、`RPAD` 或 `TRIM`。**

---

## 篇 3 Oracle 分析函数

> [!abstract] 本篇主线
> **分析函数用来计算一组行的聚合值，与聚集函数不同的是分析函数为每组行返回多条记录。**
> 本篇三块：**函数语法（OVER 与窗口）→ 排序函数 → 在 BI 上的应用**。

---

### 3.1 核心概念：窗口

| 概念 | 说明 |
|---|---|
| **窗口（window）** | **这个由分析函数语法定义的行集就叫做窗口** |
| **滑动窗口** | **对于每行而言，在行上的滑动窗口是已经定义的，窗口决定了对当前行而言进行计算的行的范围** |
| **窗口大小** | **可能基于物理的行数或者逻辑间隔** |
| **`OVER()`** | **是开窗函数，这是分析函数的起点** |
| **`PARTITION BY`** | **是窗口（分组）** |
| **`ORDER BY`** | **是窗口规则** |
| **`ROWS`/`RANGE BETWEEN`** | **是窗口范围** |

### 3.2 函数语法

```sql
Analytic_function(arg1, arg2, ...) OVER (analytic_clause)
```

#### ① 参数 arg1, arg2

- **分析函数所带的参数，内置分析函数一般带 0-3 个参数**。
- **参数是数字类型或是可以隐式转换为数字类型的数据类型。**

#### ② `OVER` 关键字

- **用以标识一个函数是分析函数** —— **对于既可以作为聚合函数又可以作为分析函数的函数，Oracle 无法识别，因此用 `OVER` 标识**。
- **`OVER` 后面的 `analytic_clause` 即使没有，也不能省去 `()`**。

#### ③ `analytic_clause` 语法

```sql
[query_partition_clause] [order_by_clause] [windowing_clause]
```

| 子句 | 作用 |
|---|---|
| **`query_partition_clause`** | **数据记录分组子句，可以看做与 `GROUP BY` 类似** |
| **`order_by_clause`** | **数据记录排序子句** |
| **`windowing_clause`** | **数据记录窗口范围子句** |

> [!warning] 依赖关系
> **这三个子句是可选的，但 `windowing_clause` 必须依赖于 `order_by_clause` 而存在。**
> **分析函数在查询结果集确定后才开始计算**，`analytic_clause` 就是**用来定义查询结果集的**。

#### ④ `windowing_clause` 的关键字

| 关键字 | 含义 |
|---|---|
| **`ROWS`** | **指定窗口由物理行构成，即物理作为排数（行数）** |
| **`RANGE`** | **指定窗口由逻辑偏移量构成，即符合指定的逻辑条件的范围** |
| **`BETWEEN ... AND`** | **用来指定窗口的起始点和终止点** |
| **`UNBOUNDED PRECEDING`** | **指明窗口开始于分组的第一行** |
| **`CURRENT ROW`** | **作为起始点，指明窗口开始于当前行或当前值；作为终结点，指明窗口结束于当前行或当前值** |
| **`UNBOUNDED FOLLOWING`** | **指明窗口结束于分组的最后一行** |
| **`value_expr`** | **物理或逻辑偏移量表达式** |

> [!note] 两条通用规则
> **无论是 ROWS 还是 RANGE 窗口，窗口总是在分组中从上至下滑动的。**
> **窗口范围可以由 `BETWEEN...AND` 限定，也可以不用 `BETWEEN...AND`，不用的都表示窗口到当前行结束。**

#### ⑤ ROWS 窗口的 8 种写法（`ROWS` = 物理行）

| 写法 | 窗口范围 |
|---|---|
| a. `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` | **开始于第一行，结束于最后一行** |
| b. `ROWS [BETWEEN] UNBOUNDED PRECEDING [AND CURRENT ROW]` | **开始于第一行，结束于当前行** |
| c. `ROWS BETWEEN UNBOUNDED PRECEDING AND value_expr PRECEDING` | **开始于第一行，结束于当前行前 value_expr 行** |
| d. `ROWS BETWEEN UNBOUNDED PRECEDING AND value_expr FOLLOWING` | **开始于第一行，结束于当前行后 value_expr 行** |
| e. `ROWS [BETWEEN CURRENT ROW AND] CURRENT ROW` | **开始于当前行，结束于当前行** |
| f. `ROWS [BETWEEN value_expr] PRECEDING [AND CURRENT ROW]` | **开始于当前行前 value_expr 行，结束于当前行** |
| g. `ROWS BETWEEN value_expr1 PRECEDING AND value_expr2 PRECEDING` | **开始于当前行前 value_expr1 行，结束于当前行前 value_expr2 行；一定要满足 value_expr1 >= value_expr2** |
| h. `ROWS BETWEEN value_expr1 PRECEDING AND value_expr2 FOLLOWING` | **开始于当前行前 value_expr1 行，结束于当前行后 value_expr2 行** |

#### ⑥ RANGE 窗口（逻辑窗口）

- **`RANGE` 窗口，相当于给 `order_by_clause` 中的 expr 加一个 WHERE 限定条件**，分组中满足条件：
  - **当 `ORDER BY expr ASC` 时，`WHERE expr BETWEEN a AND b`**
  - **当 `ORDER BY expr DESC` 时，`WHERE expr BETWEEN b AND a`**
- **满足以上条件的所有行构成一个逻辑窗口**，其中 a 由分组第 ra 行的值计算而来，b ……

#### ⑦ `value_expr` 的约束与默认窗口

| 情形 | 约束 |
|---|---|
| **`window_clause` 由 `ROWS` 指定** | **`value_expr` 是物理偏移量，它必须是常量或值为非负数的表达式**；**若 `value_expr` 是起点的一部分，那么它必须在终点之前对行求值** |
| **`window_clause` 由 `RANGE` 指定** | **`value_expr` 是逻辑偏移量，它必须是常量或值为非负的表达式或时间间隔文字常量**；**`value_expr` 值为一个数字，那么 `order_by_clause` 中 expr 必须为数字或 DATE 类型**；**`value_expr` 值为一个间隔，那么 `order_by_clause` 中 expr 必须是一个 DATE 类型** |
| **完全忽略 `window_clause`** | **默认的窗口范围是 `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`** |

> [!warning] 默认窗口（必背）
> **不写窗口子句时，默认是 `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`**（即从分区首行到当前行）。
> 注意这是 **RANGE**（逻辑）而不是 ROWS（物理）—— **`ORDER BY` 有重复值时，RANGE 的"当前行"意味着包含所有与当前行排序值相同的行**，这正是累计求和遇到并列值时会"跳变"的原因。

### 3.3 排序函数

#### ① `RANK`

- **根据 `ORDER BY` 子句表达式的值，从查询返回的每一行，计算它们与其它行的相对位置。**
- **组内的数据按 `ORDER BY` 子句排序，然后给每一个行赋一个号，从而形成一个序列，该序列从 1 开始，往后累加。**
- **每次 `ORDER BY` 表达式的值发生变化时，该序列也随之增加。**
- **有同样值的行得到同样的数字序号（认为 NULL 是相等的）。**
- **如果两行确实得到同样的排序，则序数将随后跳跃** —— **若两行序数为 1，则没有序数 2，序列将给组中的下一行分配值 3**。

> [!note] `RANK` vs `DENSE_RANK`
> **`DENSE_RANK` 则没有任何跳跃**（1,1,2,3… 而不是 1,1,3,4…）。

#### ② `FIRST`

- **`FIRST` 将从 `DENSE_RANK` 返回的集合中取出排在最前面的一个值的行**（**可能是多行，因为值可能相等**），**因此完整的语法需要一个集合函数从中取出**。

```sql
MAX(hire_date) KEEP (DENSE_RANK FIRST ORDER BY salary) OVER (PARTITION BY dept_id)
```

**例子解读**：在 `dept_id=51` 中，根据 salary，有两个最大的员工 `emp_id=101` 和 `emp_id=102`。
因此**使用 `KEEP`，在该结果集中使用 `MAX(hire_date)`，在这两个员工中找出 `hire_date` 最大的**。

#### ③ `ROW_NUMBER`

- **返回有序组中一行的偏移量，从而可用于按特定标准排序的行号。**

### 3.4 分析函数在 BI 上的应用

#### ① 中心趋势分析

**主要用于把握和分析数据的集中趋势，包括平均值分析、众数分析、中位数分析。**

**平均值分析**：

```sql
SELECT AVG(salary) FROM employeeinfo;
```

**众数分析**：

> [!note] 定义
> **众数是一组数据中出现次数最多的数值，在统计分布上具有明显集中趋势点的数值，代表数据的一般水平。**

```sql
SELECT salary
  FROM (
    SELECT salary, RANK() OVER (ORDER BY repeat_num DESC) rank_repeat_num
      FROM (
        SELECT salary, COUNT(*) repeat_num
          FROM employeeinfo
         GROUP BY salary
      )
  )
 WHERE rank_repeat_num = 1;
```

**中位数分析**：

> [!note] 定义
> **中位数是将数据排序后，位置在最中间的数值。当奇数时，中位数 = (N+1)/2 的数值；当偶数时，中位数 = N/2 的数值与 N/2+1 的数值的算术平均值。**

```sql
SELECT AVG(salary)
  FROM (
    SELECT emp_id, salary,
           ROW_NUMBER() OVER (ORDER BY salary) row_number,
           COUNT(*) OVER () total
      FROM employeeinfo
  )
 WHERE (MOD(total,2) = 1 AND row_number = (total+1)/2)
    OR (MOD(total,2) = 0 AND row_number IN (total/2, total/2+1));
```

> [!tip] 技巧
> **`COUNT(*) OVER ()`** —— 空 `OVER()` 表示**整个结果集作为一个分区**，用于在明细行上直接带出总行数。这是"明细 + 汇总"同行的经典写法。

#### ② 80/20 原则（帕累托分析）

> [!note] 定义
> **任何一组东西，最重要的占 20%，其余 80% 尽管多数，却是次要的。** 例如：**一个组织 80% 的利润通常由 20% 的客户创造。**

```sql
SELECT country, sales_month, sales_value, sales_ratio,
       CASE WHEN cummu_ratio >= 0.8 THEN 0 ELSE 1 END AS "80/20分析"
  FROM (
    SELECT country, sales_month, sales_value, sales_ratio,
           SUM(sales_ratio) OVER (ORDER BY sales_ratio DESC) cummu_ratio
      FROM (
        SELECT country, sales_month, sales_value,
               RATIO_TO_REPORT(sales_value) OVER () sales_ratio   -- RATIO_TO_REPORT 计算百分比
          FROM sales
         WHERE sales_month >= xxx
      )
  );
```

> [!note] 关键函数
> **`RATIO_TO_REPORT(expr) OVER ()` 计算某行占全体的百分比**；外层再用 `SUM(...) OVER (ORDER BY ... DESC)` 做累计占比，从而切出"累计 80%"的那部分。

---

## 篇 4 Oracle 层次查询

> [!abstract] 本篇主线
> **层次查询的结构：每个父节点有若干个子节点，而每个子节点最多只有一个上级，而且叶子节点距离根节点的层级是不同的 —— 这样的一棵树。**
> 本篇四块：**`CONNECT BY` / `START WITH` 语法与伪列 → 5 个样例 → `SYS_CONNECT_BY_PATH` / `WM_CONCAT` → 号段应用**。

---

### 4.1 CONNECT BY 和 START WITH 查询

#### 4.1.1 概述

- **`CONNECT BY` 子句说明每行数据将是按层次顺序检索，并规定将表中的数据连入树形结构的关系中。**
- **`START WITH` 是可选项，用以标识哪个节点作为查找树形结构的根节点。**
- **若该子句省略，则表示所有满足查询条件的行作为根节点。**

#### 4.1.2 基本语法

```sql
SELECT {字段1, 字段2, ...},
       [LEVEL | CONNECT_BY_ROOT | CONNECT_BY_ISLEAF | CONNECT_BY_ISCYCLE]
  FROM tabname
 WHERE ...
CONNECT BY {PRIOR 列名1 = 列名2 | 列名1 = PRIOR 列名2}
[START WITH ...]
[ORDER [SIBLINGS] BY ...];
```

**九个要点（逐条必背）**：

| # | 要点 | 说明 |
|---|---|---|
| ① | 标识方式 | **层次查询是通过 `START WITH` 和 `CONNECT BY` 子句标识的** |
| ② | **`WHERE` 的时机** | **`WHERE` 条件限制了查询返回的行，但是不影响层次关系**：**不满足条件的节点不返回，但是这个不满足条件的节点的下层 child 不受影响**。**记住：`WHERE` 条件中的过滤条件是在层遍历结束之后才起作用，并且是从已经生成的层次数据中进行再次过滤** |
| ③ | **`CONNECT BY`** | **`PRIOR` 运算符必须放在连接关系中的两列中某一个前面。对于节点间的父子关系，`PRIOR` 运算符在一层表示父节点，另一层表示子节点**，从而确定查找树形结构的顺序是**自顶向下还是自底向上**；当然也可以理解为**递归的当前层数据和上一层数据之间的关系**。**此外，`CONNECT BY` 子句也可以不限定父子关系，比如执行 `LEVEL < 5` 等条件** |
| ④ | **`START WITH`** | **层次查询需要确定起始点**，通过 `START WITH` 子句后面加条件，**这个条件是任何合法的条件表达式**。**`START WITH` 将确定哪行作为 ROOT，如果没有 `START WITH`，则每行都当做 ROOT，然后查找其后代，这不是一个真实的查询**。**`START WITH` 后面可以使用子查询** |
| ⑤ | **`LEVEL`** | **是一个伪列，代表当前节点所在层级。对于根节点，返回 1，依次类推** |
| ⑥ | **`CONNECT_BY_ROOT`** | **必须与某个字段搭配使用，目的是获取根节点记录的字段信息** |
| ⑦ | **`CONNECT_BY_ISLEAF`** | **判断当前节点是否为叶子节点，0 表示非叶子节点，1 表示叶子节点** |
| ⑧ | **`CONNECT_BY_ISCYCLE`** | **可以检查是否在树形查询的过程中构成了循环，这个伪列只在 `CONNECT BY NOCYCLE` 中有效** |
| ⑨ | **`ORDER SIBLINGS BY`** | **定义返回时同一个父亲下多个兄弟之间的顺序** |

> [!warning] 易错点：`WHERE` 不会剪枝
> **`WHERE` 是在层次遍历"结束之后"才过滤的**，所以被过滤掉的节点**其子节点仍会出现在结果中**（子节点的层级编号也不变）。要真正剪枝，必须把条件写进 `CONNECT BY`。

#### 4.1.3 样例数据（树）

```text
                            100
        ----------------------|------------------
       101                  102                114
        ↓                    ↓        ↓   ↓   ↓   ↓   ↓
       108                  103      115 116 117 118 119
  ------|-------        -----|------
  ↓  ↓  ↓  ↓  ↓    ↓  ↓  ↓  ↓
109 110 111 112 113   104 105 106 107
```

**样例 ①：列出所有员工自上而下的组织结构**

```sql
SELECT employee_id emp_id, employee_name emp_name, job_title, manager_id,
       department_id dept_id, LEVEL
  FROM employee
 START WITH employee_id = 100
CONNECT BY PRIOR employee_id = manager_id
 ORDER BY emp_id;
```

- 查询结果里 level 列：101→1、102→2、103→3、104→4、105→4、106→4、107→4、108→3、109→3……

> [!warning] `ORDER BY` 破坏层级结构
> **排序后层级关系有些问题** —— 普通的 `ORDER BY` 会把树的父子相邻关系打乱。
> **因此改为 `ORDER SIBLINGS BY`**，结果变成：100、108、109、110、111、112、113、102、103……（保持树形相邻）。

**样例 ②：列出 `emp_id=113` 自下而上的层级关系**

```sql
SELECT employee_id emp_id, employee_name emp_name, job_title, manager_id,
       department_id dept_id, LEVEL
  FROM employee
 START WITH employee_id = 113
CONNECT BY employee_id = PRIOR manager_id
-- CONNECT BY PRIOR manager_id = employee_id   -- 与上面 CONNECT BY 相同
 ORDER BY emp_id;
```

| emp_id | level |
|---|---|
| 113 | 1 |
| 108 | 2 |
| 101 | 3 |
| 100 | 4 |

> [!note] 方向判断口诀
> **`PRIOR` 在哪一列，那一列就是"上一层（父）"**。
> - `PRIOR employee_id = manager_id`：**上一层的 employee_id = 当前层的 manager_id** → **自顶向下**；
> - `employee_id = PRIOR manager_id`（即 `PRIOR manager_id = employee_id`）：**当前层的 employee_id = 上一层的 manager_id** → **自底向上**。

**样例 ③：列出 `employee_id=113` 的兄弟节点（同部门/同上级员工）**

```sql
SELECT employee_id emp_id, employee_name emp_name, job_title, manager_id, department_id dept_id
  FROM employee
 WHERE manager_id = (SELECT manager_id FROM employee WHERE employee_id = 113);
```

**样例 ④：列出 `employee_id=113` 的同级节点（族兄弟，即同一层的所有节点）**

```sql
WITH tmp AS (
  SELECT a.*, LEVEL lev
    FROM employee a
   START WITH employee_id = 100          -- 100 是根节点
 CONNECT BY PRIOR a.employee_id = manager_id
)
SELECT * FROM tmp
 WHERE lev = (SELECT lev FROM tmp WHERE employee_id = 113);
```

- 结果 emp_id：109、110、111、112、113、104、105、106、107。

**样例 ⑤：`LEVEL` 与 `RPAD` / `LPAD` 配合做缩进树形展示**

```sql
SELECT employee_id emp_id, employee_name emp_name, job_title, manager_id,
       department_id dept_id, LEVEL lvl,
       RPAD(' ', LEVEL*3) || employee_name                                    level_with_rpad,
       LPAD(employee_name, LENGTH(employee_name)+(LEVEL*2)-2, '_')            level_with_lpad
  FROM emp
 START WITH employee_id = 100
CONNECT BY PRIOR employee_id = manager_id;
```

**样例 ⑥：列出所有 3 级员工的上级姓名，以及是否是叶子节点**

```sql
SELECT employee_id emp_id, employee_name emp_name, job_title, manager_id, LEVEL,
       CONNECT_BY_ISLEAF,
       CONNECT_BY_ROOT employee_name root_emp
  FROM employee
 WHERE LEVEL = 3
 START WITH employee_id = 100
CONNECT BY PRIOR employee_id = manager_id;
```

| id | level | connect_by_isleaf | root_emp |
|---|---|---|---|
| 108 | 3 | 0 | 100 |
| 103 | 3 | 0 | 100 |
| 115 | 3 | 1 | 100 |
| 116 | 3 | 1 | 100 |
| 117 | 3 | 1 | 100 |
| 118 | 3 | 1 | 100 |
| 119 | 3 | 1 | 100 |

> [!note] 注
> **`CONNECT_BY_ISLEAF` 和 `CONNECT_BY_ROOT` 是伪列。**

**样例 ⑦：`CONNECT_BY_ISCYCLE` 检测循环**

```sql
SELECT employee_id emp_id, employee_name emp_name, job_title, manager_id,
       LEVEL, CONNECT_BY_ISCYCLE
  FROM employee
 START WITH employee_id = 102
CONNECT BY NOCYCLE PRIOR employee_id = manager_id;
```

> [!warning] 用法要点
> **使用 `NOCYCLE` 表示不进行循环引用的查询**；**`CONNECT_BY_ISCYCLE` 是 1 表示出现了循环引用**。**该伪列只在 `CONNECT BY NOCYCLE` 中有效。**

### 4.2 SYS_CONNECT_BY_PATH 函数

#### ① 语法与限制

```sql
SYS_CONNECT_BY_PATH(column, char)
```

| 项 | 说明 |
|---|---|
| **作用** | **主要目的是将父节点到当前节点的 "path" 按照指定的模式出现** |
| **`column`** | **字符型或能自动转换为字符型的列名** |
| **`char`** | **可以是单个字符也可以是多个**，但**不能包含列值中的字符**；**而且这个参数必须是常量，不能是绑定变量** |
| **使用范围** | **这个函数只能用在层次查询中** |

#### ② 示例

```sql
SELECT employee_id emp_id, employee_name emp_name, LEVEL lvl,
       SYS_CONNECT_BY_PATH(employee_name, '/')  format1,
       SYS_CONNECT_BY_PATH(employee_name, '->') format2
  FROM employee
 START WITH employee_id = 100
CONNECT BY NOCYCLE PRIOR employee_id = manager_id;
```

| (id) | (name) | format2 |
|---|---|---|
| 100 | Steven | `->Steven` |
| 101 | Popp | `->Steven->kochhar->green->Popp` |

### 4.3 WMSYS.WM_CONCAT 非公开函数

| 项 | 说明 |
|---|---|
| 性质 | **它是一个 Oracle 不公开的函数，也就是可能在以后的版本中不再使用** |
| 类型 | **它是聚合函数，也可以用在分析函数中** |
| 返回值 | **与其他聚合函数不同，它返回的是以 "," 逗号符隔开的字符串** —— **它把满足条件的数据（无论是数字还是字符）用逗号符分割串连起来** |

```sql
SELECT manager_id,
       WMSYS.WM_CONCAT(employee_id),
       WMSYS.WM_CONCAT(employee_name)
  FROM employee
 GROUP BY manager_id;
```

| manager_id | 拼接的 employee_id | 拼接的 employee_name |
|---|---|---|
| 100 | 100,102,114 | neea,den,lex |
| 101 | 108 | greenberg |

> [!warning] 顺序不保证 → 用分析函数改造
> **上例中 `WMSYS.WM_CONCAT` 无法保证字符串的拼接顺序，如果要保证顺序，使用分析函数**：

```sql
SELECT manager_id, MAX(wm_concat_emp_id)
  FROM (
    SELECT manager_id,
           WMSYS.WM_CONCAT(employee_id) OVER (PARTITION BY manager_id
                                              ORDER BY employee_id) wm_concat_emp_id
      FROM employee
  )
 GROUP BY manager_id
 ORDER BY manager_id;
```

**为什么外层用 `MAX`**：因为**内部子查询对某一个 manager_id 可以查出多个**（累计拼接的中间结果）。原文举例：表中实际有 `7566→7788`、`7566→7902`，查出的是 `7566→7788`、`7566→7788,7902`，**因此需要取最大的值**（最长的那个就是完整拼接结果）。

### 4.4 号段的应用

**四类常见问题**：

| # | 问题 | 例子 |
|---|---|---|
| ① | **一组连续的数，去掉中间一些数，要求出剩下的数的区间（即号段）** | 一串数字为 **1、2、3、4、7、9、10**，则号段为 **1-4, 7-7, 9-10** |
| ② | **知道号段的起止，要求出该号段内所有的数** | 号段为 **1-3，15-15**，则号段内的数字为 **1,2,3,15** |
| ③ | **一组数，中间有断点，要求出缺失的数** | 一串数字为 **1、2、3、7、9、10**，则缺失的数为 **5、6、8** |
| ④ | **已知大号段范围和已用号段范围，求剩余号段范围** | 大号段范围 **0-999**，已用号段范围 **0-200** 和 **399-599**，则剩余为（原文此处未给出结果，语料到此结束） |

> [!note] 通用解法
> **解决这类问题最常用的就是层次查询和分析函数中的 `LEAD` / `LAG` 函数。**

#### ① 伪列 `ROWNUM`

- **`ROWNUM` 不是真正存在的列**，**相当于一个不带参数的函数**；**针对结果集中每一条记录，通常一个不带参数的函数总会返回固定值，而伪列则通常范围不一样值**。

#### ② 利用层次查询构造连续数字（产生 5-8 这 4 个连续的数）

```sql
SELECT * FROM (SELECT ROWNUM+4 FROM DUAL CONNECT BY ROWNUM < 5);
SELECT * FROM (SELECT LEVEL+4  FROM DUAL CONNECT BY LEVEL  < 5);
```

#### ③ 用 `LEAD` 和 `LAG` 获得相邻行的字段

```sql
SELECT rown,
       LAG(rown)  OVER (ORDER BY rown) previous,
       LEAD(rown) OVER (ORDER BY rown) next
  FROM (SELECT ROWNUM+4 rown FROM DUAL CONNECT BY ROWNUM < 5);
```

| rown | previous | next |
|---|---|---|
| 5 | *(空)* | 6 |
| 6 | 5 | 7 |
| 7 | 6 | 8 |
| 8 | 7 | *(空)* |

> [!tip] 号段问题怎么用 LAG/LEAD
> 把相邻行的值取到同一行后，**用"当前值 - 上一值 > 1"判断断点**，即可切分号段；反之用 `LEVEL` 展开即可把号段炸成连续数字。

---

## 篇 5 Oracle 开发工具以及使用（AWR 报告分析思路）

> [!abstract] 本篇主线
> 讲**分析 AWR 报告的一般思路** —— 一份 AWR 报告该怎么按什么顺序看、看哪些指标。这是性能诊断的"读片顺序"。

> [!tip] 定位
> 本篇虽名为"开发工具"，实际内容是一套 **AWR 报告的 5 步阅读法**，与篇 9「优化与策略工具」互为补充（篇 9 偏"方法论与工具链"）。

---

### 5.1 分析 AWR 报告的一般思路（5 步）

| 步骤 | 动作 | 目的 |
|---|---|---|
| **①** | **观察 CACHE SIZE，观察主机内存情况** | **判断 SGA 的内存是否合理** |
| **②** | **观察 Load Profile 的 Transactions 情况** | **判断系统的繁忙程度** |
| **③** | **观察 Load Profile 的 Hard parses 和 Parses 值** | **观察是否存在过多的硬解析，从而定位是否存在绑定变量问题**；**可以在接下来的 Instance Efficiency Percentages 中进行定位** |
| **④** | **观察 TOP 5 Timed Events** | **查看系统瓶颈所在**。**一般而言，CPU time 排名第一并且占了绝大多数的时间比例，说明没有瓶颈** |
| **⑤** | **密切关注 6 个 ordered by 的 SQL 语句，注意排名前几名的进行优化** | 见下 |

**6 个 ordered by 清单**：

```text
SQL ordered by Elapsed Time
SQL ordered by CPU Time
SQL ordered by Gets
SQL ordered by Reads
SQL ordered by Executions
SQL ordered by Parse Calls
```

> [!note] 记忆锚点
> **"先看配置（内存/SGA）→ 再看负载（事务量）→ 再看解析（硬解析）→ 再看等待事件（瓶颈）→ 最后揪 SQL"。**
> 第 ③ 步直接呼应 Oracle（2）篇二第 3 节：**Hard parses 高 = 没用绑定变量**。

---

## 篇 6 Oracle 开发误区探索

> [!abstract] 本篇主线
> 9 类高频开发误区，每一条都对应一个真实事故：**对列做运算 → 存储过程权限 → DDL 隐式提交 → OR 与 `<>` → sequence cache → 树形查询过滤 → 函数索引 → 外连接陷阱 → 标量子查询**。

---

### 6.1 避免对列进行运算

```sql
-- ❌ 对列做了 TRUNC，索引失效
SELECT * FROM test WHERE TRUNC(log_time) = TO_DATE('2010-08-05', 'yyyy-mm-dd');

-- ✅ 改造成范围条件，把运算移到常量侧
SELECT * FROM test
 WHERE log_time >= TO_DATE('2010-08-05', 'yyyy-mm-dd')
   AND log_time <  TO_DATE('2010-08-06', 'yyyy-mm-dd');
```

> [!tip] 通用原则
> **凡是"列上套函数"都会让普通 B\*TREE 索引失效**（除非建对应的函数索引）。把运算改写到**常量一侧**是首选方案。

### 6.2 存储过程与权限（定义者权限 vs 调用者权限）

| 模式 | 说明 |
|---|---|
| **定义者权限（默认）** | **定义者存储过程就是默认创建存储过程时的模式**；**只有指定了 `AUTHID CURRENT_USER` 才能转换为调用者模式** |

```sql
CREATE OR REPLACE PROCEDURE xxx
AUTHID CURRENT_USER
AS
...
```

**四条结论**：

| # | 结论 |
|---|---|
| ① | **定义者存储过程 role 无效，必须显式授权** |
| ② | **对于定义者权限存储过程，role 权限是不可见的**。例：**用户 test 是 DBA 角色，完全有更新其他表的权限；在 test 用户中，SQL 可以轻易完成更新其他用户表，但在存储过程中会因权限不足报错**。**只有在其他用户下将该表授权给当前用户后，当前用户的存储过程才能更新其他用户的表** |
| ③ | **调用者权限存储过程 role 编译不可见，运行可见**。存储过程有**编译和执行两个阶段**；**从编译角度看，调用者权限存储过程与定义者权限存储过程是一样的，角色都是无效的，必须显式授权**；**但是到执行阶段，调用者存储过程在运行阶段，role 是生效的** |
| ④ | **对于调用者权限来说，为了保证编译时也不会出错，可以使用动态 SQL 来避免直接授权，而将授权延至运行时** —— 这样就避免编译时的权限问题 |

```sql
-- ❌ 不要这样写（编译期就会因权限报错）
CREATE OR REPLACE PROCEDURE xxx AUTHID CURRENT_USER AS
BEGIN
  DELETE FROM yxl.yxl_tab;
  COMMIT;
END;
/

-- ✅ 而是这样（把授权推迟到运行时）
CREATE OR REPLACE PROCEDURE xxx AUTHID CURRENT_USER AS
BEGIN
  EXECUTE IMMEDIATE 'delete from yxl.yxl_tab';
  COMMIT;
END;
/
```

### 6.3 惕防 DDL 提交事务

> [!warning] 必背
> **对于 DDL 语句，如 `CREATE INDEX`、`CREATE TABLE`、`ALTER TABLE`、`DROP TABLE`、`ALTER INDEX` 等，做这些操作的同时就 commit 了，即便这些 DDL 失败。**
> **因为 DDL 语句的第一步是 commit，之后才是执行 DDL 命令本身。**

### 6.4 关于 OR

**数据**：

| col1 | col2 |
|---|---|
| 22 | 19 |
| 21 | 22 |
| 90 | 40 |

**需求**：统计出 `col1 <> 22` **或者** `col2 <> 22` 的记录。

```sql
SELECT * FROM t WHERE (col1 <> 22 OR col2 <> 22);   -- ❌ 结果返回所有记录
```

> [!warning] 逻辑陷阱
> **`col1<>22 OR col2<>22` 唯一能排除的是 `col1 = col2 = 22` 的情况**（两列都是 22 才被排除）。
> 想表达"两列都不等于 22"应该用 **`AND`**；想表达"至少一列不等于 22"才用 `OR` —— 而后者几乎不排除任何行。

### 6.5 关于 sequence 中的 cache

| # | 结论 |
|---|---|
| ① | **sequence 的序号容易断号，尤其是有 cache 时**。**如果应用有特别要求，一定要保证中间不丢失连续号，那就不可使用 sequence** |
| ② | 见下方实验 |
| ③ | **即便不设置 cache（即 `NOCACHE`），对于上面两种情况不会丢失，但是对于回滚或插入失败都会导致序列断号，和 cache 无关** |
| ④ | **因此，如果应用不能断号，就不要使用 sequence。如果没有这个要求，一般都使用 sequence 加上 cache，cache 一般值不超过 300**。**带 cache 的好处：一是能提高速度，二是在 RAC 争用的情况下，两个实例可各自缓存一部分 sequence 值** |
| ⑤ | **既然 sequence + nocache 不能保证不断号，因此 nocache 也没用处了，尽量避免使用 nocache 形式** |

**cache 丢号实验**（原文示例）：

```sql
CREATE SEQUENCE test
  MINVALUE 1
  MAXVALUE 10000
  START WITH 1
  INCREMENT BY 1
  CACHE 20
  ORDER;
```

```text
① SELECT test.nextval FROM dual;   -- 第一次使用，先让 sequence 加 1
② SELECT test.currval FROM dual;   -- 获得序号 1
③ ALTER SYSTEM FLUSH SHARED_POOL;  -- 内存清空
④ SELECT test.currval FROM dual;   -- 序号不变，还是 1
⑤ SELECT test.nextval FROM dual;   -- 不是 2 而是 21！
   → 清空内存后丢失 20 个连续号码
   → 内存情况会导致序号中 cache 的序号清空，重启数据库也会导致
```

### 6.6 树形查询过滤问题

```sql
SELECT *
  FROM t
 WHERE flag = 0                     -- ①
 START WITH id = 3 AND flag = 0     -- ②
CONNECT BY id = PRIOR id1 AND flag = 0;   -- ③
```

> [!warning] 三处都要加条件
> **只有在 WHERE、START WITH、CONNECT BY 三个地方都加入 `flag=0` 才行，否则数据不对。**
> **另外，如果 `START WITH` 和 `CONNECT BY` 条件都有 `flag=0`，那么 `WHERE` 可以省略。**

（呼应篇 4 第 ② 点：`WHERE` 是遍历结束后才过滤，不会剪枝。）

### 6.7 函数索引

```sql
CREATE OR REPLACE PACKAGE pkg_f IS
  FUNCTION f(p_value VARCHAR2) RETURN VARCHAR2 DETERMINISTIC;
END;
/
CREATE OR REPLACE PACKAGE BODY pkg_f IS
  FUNCTION f(p_value VARCHAR2) RETURN VARCHAR2 DETERMINISTIC
  IS
  BEGIN
    RETURN p_value;
  END;
END;
/

CREATE INDEX idx ON t (pkg_f.f(y));
SELECT * FROM t WHERE pkg_f.f(y) = '8a';
```

> [!warning] 维护陷阱
> **如果函数修改后，必须使用重建索引（`DROP` 后 `CREATE`）才能得到正确的查询结果。**
> （因为函数索引存的是**函数的计算结果**，函数逻辑变了，索引里存的旧结果并不会自动更新。）

### 6.8 外连接陷阱

```sql
-- ❌ 错误：t1 是被外连接的一方，但对 t1.cycle_id 的过滤没加 (+)
SELECT *
  FROM t1, t2
 WHERE t1.id(+) = t2.id
   AND t1.cycle_id = 2001101;
```

> [!warning] 后果
> **这时查询的数据会出错**（对"可选表"的过滤条件不加 `(+)` 会把外连接**退化成内连接**）。

**两种改法**：

```sql
-- 改法 1：给过滤条件也加 (+)
SELECT * FROM t1, t2
 WHERE t1.id(+) = t2.id
   AND t1.cycle_id(+) = 2001101;

-- 改法 2：先用 WITH 把 t1 过滤成子查询，再做外连接
WITH t AS (
  SELECT * FROM t1 WHERE t1.cycle_id = 201001
)
SELECT * FROM t, t2 WHERE t.id(+) = t2.id;
```

### 6.9 标量子查询

**① 标量子查询 ≠ 内连接，而是等价于外连接**：

```sql
-- SQL 1（内连接）
SELECT t1.id, t2.id FROM t1, t2 WHERE t1.id = t2.id;

-- SQL 2（标量子查询）
SELECT t1.id, (SELECT t2.id FROM t2 WHERE id = t1.id) FROM t1;
```

> [!warning] 不等价（原文例子）
> 数据：`t1: 1,2,3`；`t2: 1,2,NULL`
> - **前者（内连接）结果**：`1→1`、`1→2`（t2 中有两个 id=1 的行会各匹配一次）
> - **后者（标量子查询）结果**：`1→2`、`1→2`、`3→(空)`
>
> **实际上 SQL 2（标量子查询）只和外关联语句完全等价**：

```sql
SELECT t1.id, t2.id FROM t1, t2 WHERE t1.id = t2.id(+);
```

**② 标量子查询要避免单行子查询返回多行**：

| # | 要点 |
|---|---|
| a | **标量子查询一定要确保返回记录少于两条，即 1 条或 0 条，否则报错**。例：`t1 (1,'A') (2,'D') (3,'L')`，`t2 (1,'B') (1,'C') (3,'L')`；`SELECT t1.id, (SELECT t2.id FROM t2 WHERE t2.id = t1.id) FROM t1` → **由于 id=1 时 t2 有两条记录，因此报错** |
| b | **用下面的技巧判断 T1 表哪个记录对应 T2 表返回多行** |
| c | **为了保证不出现返回多条，因此经常使用两表主键关联**。**如果遇到一对多关联并随机取一条时，需要用 `ROWNUM = 1` 来限制返回多条** |

```sql
-- b. 找出"会返回多行"的 T1 行
SELECT * FROM (
  SELECT t1.*, (SELECT COUNT(*) FROM t2 WHERE t2.id = t1.id) cnt FROM t1
) WHERE cnt > 1;
```

---

## 篇 7 Oracle 自动类型转换

> [!abstract] 本篇主线
> **Oracle 中不同类型数据的处理有显式类型转换和自动类型转换两种方式。对显式转换，是可控的；但对自动转换不建议使用 —— 不可控，对性能产生影响。**
> 三块：**为什么不建议使用 → 自动类型转换规则（12 条）→ 常见错误**。

---

### 7.1 为什么不建议使用自动类型转换

#### ① 可移植性/可读性问题

```sql
SELECT TO_DATE(SYSDATE, 'YYYYMM') FROM DUAL;
```

- **也许会认为这个 SQL 是错的，因为 `TO_DATE` 的第一个参数应该是字符类型**；但**这条语句的正确性依赖于具体上下文**。
- **由于 `SYSDATE` 是 DATE 类型，Oracle 将 DATE 转换为字符串是自动转换**；**Oracle 调用 `TO_CHAR(date, fmt, nlsparam)` 函数，这里 fmt 要依赖于上下文的 `NLS_DATE_FORMAT`**。
- **将 `NLS_DATE_FORMAT` 改变设置**：

```sql
ALTER SESSION SET nls_date_format = 'YYYYMMDD';
SELECT TO_DATE(SYSDATE, 'YYYYMM') FROM DUAL;   -- 此时会报错
```

> [!warning] 结论
> **因为 `SYSDATE` 自动转换后的日期字符类型格式不匹配，因此报错。**
> **自动类型转换依赖于上下文，一旦上下文改变，程序可能就无法运行，所以自动类型转换的程序的可移植性无法保证。**

#### ② 性能问题（左值被转换 → 索引失效）

**场景**：表 `t(name VARCHAR2(10))` 有值 `'1'`、`'abc'`。

```sql
SELECT * FROM t WHERE name = 1;   -- ❌ 报错：无效的数字
```

- **会报错为无效的数字，因为 name 会自动转为数值类型，`'abc'` 是无法转换为 NUMBER 的。**

```sql
EXPLAIN PLAN FOR SELECT * FROM t WHERE name = 1;
```

**执行计划**：

```text
SELECT STATEMENT
    TABLE ACCESS FULL
Predicate Information (identified by operation id):
1 -  filter(TO_NUMBER("NAME")=1)
```

> [!warning] 索引失效的判据（必背）
> **走全表扫描，不走索引。查看执行计划中的 `filter`，看是否发生自动类型转换。**
> 这里 **`filter(TO_NUMBER("NAME")=1)`** 说明**左值 `name` 列被套上了 `TO_NUMBER` 函数** → 普通索引失效。
>
> **自动类型往往对性能产生不好的影响，特别是左值的类型被自动转换为右值的类型。这使本应该使用索引而没有使用索引，也有可能导致结果出错。**

| 方式 | 代价 |
|---|---|
| 自动类型转换 | **要消耗时间** |
| 同等显式转换 | **消耗时间差不多** |
| **最好的方法** | **不要进行类型转换**（让左右值类型本来就一致） |

### 7.2 自动类型转换规则（12 条）

**首要条件**：**自动类型转换的首要条件是这个转换是要正确，否则转换不成功报错。**

```sql
SELECT 5 + 'ab' FROM DUAL;   -- ❌ 报错，ab 无法转换为数字
SELECT 5 + '1'  FROM DUAL;   -- ✅ 正确
```

| # | 规则 |
|---|---|
| **①** | **在 `INSERT` 和 `UPDATE` 中，Oracle 将赋值的类型转换为目标列的类型** |
| **②** | **在 `SELECT` 中，Oracle 会将查询到的列的数据类型自动转换为目标变量的类型**。例：`DECLARE var CHAR(10); BEGIN SELECT 1 INTO var FROM DUAL; END;` → **数字 1 被转换为 CHAR(10) 了** |
| **③** | **对数值类型的操作，Oracle 经常调整其精度和刻度，从而允许最大容量**，在这种情况下**经常看到的结果类型和表中存储的类型不一样（指精度和刻度）**。例：`CREATE TABLE t AS SELECT CAST(3 AS NUMBER(2)) AS id FROM DUAL;` → `SELECT id/8 FROM t;` 结果 `.375`（与表中 id 存储的 `NUMBER(2)` 类型不同） |
| **④** | **当比较字符与数值的时候，数值有更高的优先级，也就是将字符转换为数值进行比较**。例：`CREATE TABLE t AS SELECT CAST(3 AS VARCHAR2(10)) AS id FROM DUAL;` → `SELECT * FROM t WHERE id = 3` 的**执行计划中会将 id 列自动加上 `TO_NUMBER`** |
| **⑤** | **在字符类型（可转换为数值的字符）、NUMBER 类型与浮点类型转换，可能会丢失精度** —— **因为数值型字符和 NUMBER 是以十进制表示数字的，而浮点类型是以二进制表示的**。例：`CREATE TABLE t (x BINARY_FLOAT);` 插入 `1234567` 和 `123456789`，查询得到 **`1234567`** 和 **`123456792`**（精度丢失） |
| **⑥** | **`BINARY_FLOAT` 自动转为 `BINARY_DOUBLE` 是准确的；反之，`BINARY_DOUBLE` 自动转为 `BINARY_FLOAT` 可能就不准确**。注意**数值类型的优先级顺序：`BINARY_DOUBLE` > `BINARY_FLOAT` > `NUMBER`** |
| **⑦** | **当字符串与 DATE 类型比较时，DATE 有较高的优先级，将字符串自动转为 DATE 类型**。例：`CREATE TABLE t AS SELECT TO_DATE('20110202','yyyymmdd') x FROM DUAL;` → `SELECT * FROM t WHERE x = '2012-02-02'` **会报错**（`'2012-02-02'` 根据 `nls_date_format` 转换为 DATE 类型时格式不匹配） |
| **⑧** | **当使用 SQL 函数或操作符的时候，如果传入的类型和实际应该接受的类型不一致，那么会将传入的类型根据具体需要转为一致**。例：`SELECT REPLACE(12345, 4) FROM DUAL;` → `1235`（自动转换为字符类型）；`SELECT '10'+0 FROM DUAL;` → `10`（`'10'` 自动转换为数值类型）；`SELECT '10'||0 FROM DUAL;` → `100`（`0` 自动转换为字符类型） |
| **⑨** | **当做赋值（=）操作时，Oracle 会将右边被赋值的类型自动转为和左边目标类型一致的类型**。**这里的赋值不是指 `WHERE column = yy` 中的 `=`（这里的 `=` 是比较操作符，按比较操作符的规则）**，**而赋值指的是给变量或列，比如 UPDATE、PL/SQL 中的赋值操作** |
| **⑩** | **在字符和非字符之间的算术和比较操作符中，Oracle 会将字符转换为日期、ROWID、数值类型**。**算术操作符一般要转换为数值类型**；**和 ROWID 比较会如 `WHERE ROWID = '...'`，将字符转换为 ROWID** |
| **⑪** | **字符类型之间的类型转换：`NVARCHAR2` 优先级最高，所有字符类型遇到它都要自动转为 `NVARCHAR2` 类型。`CHAR` 遇到 `VARCHAR2` 要转为 `VARCHAR2`** |
| **⑫** | **上面的规则都是 SQL 规则，在 PL/SQL 中也类似。唯一区别是 PL/SQL 中，字符类型的长度比 SQL 中长** |

> [!note] 呼应篇 2
> 第 ⑪ 条正是篇 2「CHAR 与 SQL ②」的根因：**CHAR 遇到 VARCHAR2 会转为 VARCHAR2，但转换时 CHAR 尾部补的空格被保留** → 所以 `'test      '` ≠ `'test'`，查不出结果。

### 7.3 自动类型转换常见错误（动态 SQL 拼日期）

**有问题的过程**：

```sql
CREATE OR REPLACE PROCEDURE s_pt(i_tabname VARCHAR2, i_date DATE, o_count OUT NUMBER)
AS
  v_sql VARCHAR2(20000);
BEGIN
  v_sql := 'select count(*) from '||i_tabname||' where done_date >'||i_date;
  DBMS_OUTPUT.PUT_LINE(v_sql);
  EXECUTE IMMEDIATE v_sql INTO o_count;
END;
/
```

**执行**：

```sql
VAR o_count NUMBER;
SET SERVEROUTPUT ON;
EXEC sp_t('t', SYSDATE, :o_count);
```

**问题（①）**：**`v_sql` 执行会报错**。打印出的 SQL 是：

```text
select count(*) from t where done_date > 12-6月-10
```

- **从 SQL 可以看出日期类型参数发生了类型转换，它被根据 `nls_date_format` 转换为字符类型**；
- **而且这个字符串还不是 Oracle 中的字符串，是 `12-6月-10` 而不是 `'12-6月-10'`**，因此 `v_sql` 需要拼引号。

**拼引号的改法（不推荐）**：

```sql
v_sql := 'select count(*) from '||i_tabname||' where done_date > '||CHR(39)||i_date||CHR(39);
-- CHR(39) 代表引号，这比在字符串中直接拼引号方便
-- 重新执行的 SQL：select count(*) from t where done_date > '12-6月-10'
```

> [!warning] 为什么"拼引号"仍不可取
> **这列先将 `SYSDATE` 转换为字符串类型（因为 `||` 操作符），又将字符串转换为 DATE 类型（因为左值是 DATE 类型）。**
> **这种方式很复杂，不可取。**

**正解（②）：用绑定变量**：

```sql
v_sql := 'select count(*) from '||i_tabname||' where done_date > :i_date';
EXECUTE IMMEDIATE v_sql INTO o_count USING i_date;
```

```text
打印的 SQL：select count(*) from t where done_date > i_date
```

> [!tip] 结论
> **类似这样的查询，不应该使用常量直接拼凑，而使用绑定变量的方式。**
> 好处：**① 免去 `NLS_DATE_FORMAT` 依赖；② 免去拼引号；③ 减少硬解析**（呼应 Oracle（2）篇二第 3 节）。

---

## 篇 8 where in list 问题解析

> [!abstract] 本篇主线
> **在系统开发中，经常需要前台传入一个字符串，字符串由指定分隔符分隔，并且长度不定。根据字符串查询对应结果**，例如：**传入 `'a,b,c'` 转换为 `('a','b','c')`**。
> 本篇四块：**动态 SQL 构造（问题引入）→ 正则表达式解法 → 集合构造伪表 → 性能问题**。

---

### 8.1 问题引入：动态 SQL 构造

**两个天然限制**：

| 限制 | 说明 |
|---|---|
| ① | **Oracle 中的 IN 列表的数目不能超过 1000 个** |
| ② | **列表数目不定会导致无法使用绑定变量影响效率** |

**先看"看似正确"的静态 SQL 写法**：

```sql
BEGIN
    v_condition := '''XY'''||','||'''YZ''';
    SELECT COUNT(*) INTO v_count
      FROM t
     WHERE object_name IN (v_condition);
    DBMS_OUTPUT.PUT_LINE(v_count);

    v_sql := 'SELECT COUNT(*) FROM t WHERE object_name IN ('||v_condition||')';
    DBMS_OUTPUT.PUT_LINE(v_sql);
END;
```

> [!warning] 为什么结果是 0（高频陷阱）
> **拼凑好的 SQL 打印出来是：`SELECT COUNT(*) FROM t WHERE object_name IN ('XY', 'YZ');` 看似正确，但是执行结果是 0。**
> **原因是 PL/SQL 中打印出的 SQL 不是真正执行的 SQL —— 打印的是动态拼凑的 SQL，真正执行的是静态 SQL。**
> **由于 `v_condition` 是一个 VARCHAR2 类型，在静态 SQL 中拼凑的条件相当于一个整体**：`'XY', 'YZ'` 是一个字符串，在 SQL 中相当于 `'''XY'',''YZ'''`，因此执行的 SQL 是：

```sql
SELECT COUNT(*) FROM t WHERE object_name IN ('''XY'',''YZ''')
```

**改成动态 SQL 可以解决，但不推荐**：

```sql
EXECUTE IMMEDIATE v_sql;   -- ✅ 可以正确查询结果
```

> [!warning] 动态 SQL 的两个问题
> 1. **动态 SQL 会拼凑很多常量，而且数目不定，无法使用绑定变量而影响效率**；
> 2. **无法使用动态 SQL 的 `USING`，因为不知道要绑定多少变量**。

### 8.2 使用正则表达式解决

```sql
SELECT COUNT(*)
  FROM t
 WHERE object_name IN (
        SELECT REGEXP_SUBSTR(:str, '[^, ]+', 1, LEVEL) AS value_str
          FROM DUAL
       CONNECT BY LEVEL <= LENGTH(TRIM(TRANSLATE(:str, TRANSLATE(:str, ',', ' '), ' '))) + 1
      );
```

| 片段 | 作用 |
|---|---|
| **`LENGTH(TRIM(TRANSLATE(:str, TRANSLATE(:str, ',', ' '), ' '))) + 1`** | **就是查询出有多少个列表值**（元素个数） |
| **`REGEXP_SUBSTR(:str, '[^, ]+', 1, LEVEL)`** | **将逗号分隔的字符串转为行结果集** |

> [!note] 拆解
> `TRANSLATE(:str, ',', ' ')` 把分隔符换成空格 → 外层 `TRANSLATE` 把"非分隔符字符"去掉 → 剩下的就是分隔符的个数 → `LENGTH + 1` = 元素个数。
> 然后用 `CONNECT BY LEVEL <= 元素个数` 造出行号，再用 `REGEXP_SUBSTR` 按行号取第 n 个元素。
> **这是"字符串转行"的经典套路，与篇 4 的"用层次查询构造连续数字"同源。**

**动态视图方案（利用 DBMS_SESSION 包）**：

- **所谓动态视图就是传入不同的字符串，视图的结果是不同的。**
- **利用 `DBMS_SESSION` 包 —— 这个包的方法 `SET_CONTEXT` 可以创建绑定名字的上下文，并且具有属性名和属性值，通过 `SYS_CONTEXT` 函数就可以获取指定上下文的属性值。**
- **这样只要视图的字符串是通过 `SYS_CONTEXT` 获取的就可以，每次调用存储过程重置 CONTEXT。**

> [!warning] 硬约束
> **注意创建 CONTEXT 必须在一个命名过程或包过程中调用 `DBMS_SESSION.SET_CONTEXT`，而不能在匿名过程中直接使用 `DBMS_SESSION.SET_CONTEXT`。**

**三步**：

```sql
-- ① 创建上下文，需要与过程 sp_aaa 关联
CREATE OR REPLACE CONTEXT xxx USING sp_aaa;

-- ② 创建与上下文相关的过程
CREATE OR REPLACE PROCEDURE sp_aaa(p_val VARCHAR2)
AS
BEGIN
    DBMS_SESSION.SET_CONTEXT('xxx', 'STR', p_val);
END;
/

-- ③ 创建动态视图，让 SYS_CONTEXT 动态传递参数
CREATE OR REPLACE VIEW v_xxx
AS
SELECT ... WHERE col IN SYS_CONTEXT('STR');
```

> [!note] 并发性
> **保存在 CONTEXT 内的属性在 session 范围内的，具有好的并发性。**

### 8.3 使用集合构造伪表

**思路**：**使用 PL/SQL 中的集合类型，对传入的字符串按分隔符解析之后存储到相关集合类型的变量中，比如嵌套表、数组中（但不能是 index by 表，必须是 schema 级别的类型），然后利用 `TABLE` 函数将集合转为伪表。**

```sql
CREATE OR REPLACE TYPE varchar2_tt AS TABLE OF VARCHAR2(1000);
/

-- in_str 是字符串如 'a,b,c'，in_delimiter 是默认分隔符，如 ','
CREATE OR REPLACE FUNCTION f_str2list(in_str VARCHAR2, in_delimiter VARCHAR2 DEFAULT ',')
RETURN varchar2_tt
AS
  v_str    VARCHAR2(2000) DEFAULT in_str || in_delimiter;
  v_result varchar2_tt := varchar2_tt();
  i        NUMBER;
BEGIN
  LOOP
    EXIT WHEN v_str IS NULL;
    i := INSTR(v_str, in_delimiter);
    v_result.EXTEND;
    v_result(v_result.COUNT) := TRIM(SUBSTR(v_str, 1, i-1));
    v_str := SUBSTR(v_str, i+1);
  END LOOP;
  RETURN v_result;
END;
/
```

**使用**：

```sql
SELECT ...
 WHERE column_name IN (SELECT column_value
                         FROM TABLE(CAST(f_str2list(:str) AS varchar2_tt)));
```

### 8.4 where in list 性能问题

**期望**：**一般选择的字段都建有索引，希望走索引和 nested loop 方式连接查询，而不希望通过 hash join 或 sort merge join 方式连接查询** —— **因为实际中传入的字符串不是很长，而源表的数据量很大**。

**分析范围**：**对于正则表达式可以通过 hint 固定计划或一般不使用 hint 直接 CBO。所以只探讨集合函数的性能问题，因为使用 `TABLE` 函数还是有点复杂的。**

#### ① `TABLE` 函数默认行数是 8196 → 导致错误计划

```sql
SELECT ... WHERE column_name IN (SELECT column_value
                                   FROM TABLE(CAST(f_str2list(:str) AS varchar2_tt)));
```

**执行计划**：

```text
SEELCT STATEMENT
    HASH JOIN RIGHT SEMI
      ...
       TABLE ACCESS FULL
486 consistent gets
```

- **第一次执行 SQL，硬解析较多，多次执行直到逻辑读固定**，统计信息为：**184 consistent gets**。
- **平均每行逻辑读为 92（184/2），这种执行计划很差。**

**为什么会用这种执行计划**：

```sql
SELECT /*+first_rows*/ * FROM TABLE(CAST(f_str2list(:str) AS varchar2_tt));
```

| ID | OPERATION | NAME | ROWS |
|---|---|---|---|
| 0 | SELECT STATEMENT | | **8196** |
| 1 | ... | | |

> [!warning] 根因（必背）
> **`TABLE` 函数的默认行数（cardinality）是 8196（与数据库块大小相关）**，**这个值一般比实际值要多得多**，**经常导致执行计划走 hash join 而不是 nested loop + index**。

**解决方法：用 `CARDINALITY` HINT 纠正优化器的行数估算**

```sql
SELECT ...
 WHERE column_name IN (SELECT /*+ cardinality(tab, 5) */ column_value
                         FROM TABLE(CAST(f_str2list(:str) AS varchar2_tt)) tab);
```

**执行计划**：

```text
SEELCT STATEMENT
    TABLE ACCESS BY INDEX ROWID
        NESTED LOOPS
             ...
7 consistent gets
```

| 方案 | 逻辑读 | 平均每行逻辑读 |
|---|---|---|
| 不加 HINT（HASH JOIN RIGHT SEMI） | 184 | **92**（184/2） |
| 加 `/*+ cardinality(tab, 5) */`（NESTED LOOPS + INDEX） | **7** | **3.5**（7/2） |

> [!tip] 结论
> **使用 `CARDINALITY(table|alias, n)`，它让优化器认为表的行数是 n，从而改变执行计划；表走了 nested loop + index 形式。**

#### ② 怎么测函数被调用了多少次

```sql
-- 在函数的 BEGIN 后面加上：
DBMS_APPLICATION_INFO.SET_CLIENT_INFO(USERENV('client_info') + 1);

-- 函数调用前重置次数：
EXEC DBMS_APPLICATION_INFO.SET_CLIENT_INFO(0);

-- 函数调用结束后查看：
SELECT USERENV('client_info') FROM DUAL;
```

---

## 篇 9 优化与策略工具

> [!abstract] 本篇主线
> 六个主题：**优化的三个级别 → 自建"搜索索引表" → 绑定变量与软/硬解析 → `CURSOR_SHARING` → `SQL_TRACE` / `TIMED_STATISTICS` / `TKPROF` → 分析 TKPROF 输出**。

---

### 9.1 优化的方法：三个级别

| 级别 | 内容 |
|---|---|
| **① 应用程序优化部分 1** | **单独优化应用程序，让它在单用户模式下尽可能快地运行** |
| **② 应用程序优化部分 2** | **在多用户模式下优化应用程序，让它尽可能与大量用户同步运行** |
| **③ 数据库实例优化** | **数据库参数调整等** |

> [!note] 投入分配（必背）
> **在 DBA 参与之前，① 和 ② 已经占用优化的 90%。**
> **大部分工作在应用程序中完成，很可能只有自己能用查询做了 1W 个逻辑 I/O。**

> [!tip] 性质
> **优化是持续性工作，它没有起点和终点** —— **设计、开发、测试、部署都需要。**

### 9.2 自建"搜索索引表"（多字段模糊搜索场景）

**场景**：**假设有一个 67 列、75000 行的表，在这个表中想要对不同的字段执行一个简单的字符串搜索。如果输入 "abc"，它将在电子邮件、地址、姓、名等字段中查找 "abc"。没有一种索引可以帮助完成，因此必须建立自己的索引。**

**每天刷新数据后，建立如下表**：

```sql
CREATE TABLE fast_emps
PCTFREE 0
CACHE
AS
SELECT UPPER(last_name)||'/'||UPPER(first_name)||'/'||... search_string,
       ROWID row_id
  FROM employees;
```

| 选项 | 作用 |
|---|---|
| **`CACHE`** | **`CACHE` 表示当完成一次全表扫描后，你查询所得的结果将被放在 LRU 列表中 MRU 一端，也就是放在经常使用的一端**。**对于那些比较常用的，且内容不是非常多的代码表很有用，可以加快查询速度**。**而 `NOCACHE` 是建表的缺省选项**，一般是将上面所说的内容放在 LRU（很少使用）的一端 |
| **`PCTFREE 0`** | **表示建立了最紧密、最紧凑的表，而且要求如果可能的话它应该是高速缓存的** |

**查询方式**：

```sql
SELECT * FROM employees
 WHERE ROWID IN (
    SELECT row_id FROM fast_emps
     WHERE search_string LIKE :bv AND ROWNUM <= 500
 );
```

> [!tip] 思想
> **"用一个可索引的宽字符串列 + ROWID 回表"来模拟全文检索** —— 本质是把 67 个字段的 OR 条件（`LIKE '%abc%'` 必然全表扫描）转换成对单列的 `LIKE`，只需扫一张紧凑的小表。

### 9.3 绑定变量与分析

#### ① 不用绑定变量的代价

- **如果没有绑定变量，可能要花 90% 的时间执行分析查询，而不是运行它们。**
- **这不仅耗费大量 CPU，而且在相当长时间内锁定了一部分数据库缓存** —— **分析查询的人越多，等待关闭缓存的时间越长，系统慢慢趋向于停止。**

#### ② 反例与等待事件

```sql
FOR i IN 1..1000 LOOP
    l_number := DBMS_RANDOM.RANDOM;
    EXECUTE IMMEDIATE 'insert into t values ('||l_number||','||l_number||'...)';
END LOOP;
```

**当同时有两个 session 运行该程序时，会看到等待事件有**：

| 等待事件 | 含义 |
|---|---|
| **`SQL*Net message from client`** | **服务器正在等待客户端给它发送信息**（本例中客户端为 SQL*PLUS）。**在大多数情况下，这个等待时间可以被忽略**；SQL*PLUS 在测试期间应该不断为服务器提供要运行的 SQL 语句。**如果这个数很大，则意味着客户端出现了问题，即客户端出现瓶颈，不能够快速向数据库提出问题** |
| **`latch free`** | **它表示对 SQL 共享区的一个锁存器**；**它的时间会不断增大，随着用户的增多，因为共享区一次只有一个用户能进行修改，其他用户需要等待** |

#### ③ 解决 `latch free`：使用绑定变量

```sql
EXECUTE IMMEDIATE 'insert into t values (:x1, :x2, ...)' USING l_number, l_number, ...;
```

#### ④ 但绑定变量只避免了硬解析，仍有"软分析"

- **上面代码虽然避免了硬解析，仍然经历了软分析**，因为**每次循环都必须在共享池中找到 insert 语句，并确认能否使用它**。
- ③ 中的语句等价于：

```text
loop
  parse
  bind
  execute
  close
end loop
```

**更好的做法**：

```text
parse
loop
  bind
  execute
end loop
close
```

> [!tip] 最优做法
> **更好的做法是：使用 PL/SQL 中的静态 SQL，或者使用 `DBMS_SQL`，并在程序中完成动态的 SQL。**
> **当使用 PL/SQL 中的静态 SQL 时**：

```sql
FOR i IN 1..1000 LOOP
    l_number := DBMS_RANDOM.RANDOM;
    INSERT INTO t VALUES (l_number, ...);
END LOOP;
```

- **PL/SQL 会缓存游标，这是 PL/SQL 优点之一**。
- **如果 INSERT 是在过程中的话，使用过程的会话对其进行一次软分析**；**在匿名块中每个块将对其进行一次软分析**。
- 结果：**发现 `latch free` 在多用户下占用时间更短**。

#### ⑤ 结论

> [!note] 必背
> **使用绑定变量避免硬解析对于性能改善有很大作用，避免查询软分析同样重要**（**软分析不需要分析 SQL，只需要在共享区找到 SQL 并确定是否能使用**）。

#### ⑥ `CURSOR_SHARING` 特性

- **`CURSOR_SHARING` 特性导致数据库在分析之前使用绑定变量重写查询**。
- **这不是最终解决方法** —— **`cursor_sharing = force` 设定后，可能会提高性能，但仍然不是最快的**；**只有避免了软分析，才能百分百避免等待**；**游标共享不能解决该问题，它避免的是硬解析**。

#### ⑦ `CURSOR_SHARING` 的副作用

| # | 副作用 |
|---|---|
| a | **它会删除 SQL 中所有的字符串和数字常数，优化器能够利用的信息更少，导致不同的查询方案**；**将数字删掉后对索引的选择会有影响** |
| b | **查询得到的列长度将改变** |

```sql
-- 例 a：
SELECT * FROM emp WHERE name = 'KING';
-- 重写后：
SELECT * FROM emp WHERE name = :SYS_B_0;
-- 假设 name 有索引，它显示的 EXPLAIN 可能还是和重写前一样（因为 :SYS_B_0 被当做字符串），
-- 但实际的 consistent gets 会不同，可能会变大，导致我们认为这种使用索引的执行计划是没有优化的。
-- tkprof 会发现正确的执行计划。
```

```sql
-- 例 b：列长度改变
SELECT SUBSTR(object_name, 1, 5) c1, 55 c2 FROM ...;
-- 使用绑定变量替换后：
SELECT SUBSTR(object_name, :SYS_B_0, :SYS_B_1) c1, :SYS_B_3 c2, :SYS_B_4 c3 FROM ...;
-- 对于 c1：数据库不再知道返回的最大长度是 5，而返回 object_name 的最大长度。
-- 第二列的长度从 2 变为 22，因为数据库不再知道返回的是 55，只知道返回一个数，数值的最大长度是 22 字节。
-- 数据的尺寸不变，只是应用程序被告知有一个 30 字节的列。
```

> [!note] 总结
> **在应用程序中使用绑定变量不能保证伸缩性，但是不使用，一定得到相反的结果。**

### 9.4 SQL_TRACE、TIMED_STATISTICS 与 TKPROF

#### ① `TIMED_STATISTICS`

- **`TIMED_STATISTICS` 控制 Oracle 是否能够收集数据库中不同动作的计时信息**。
- **这个设置如此有用，不进行优化时也设置**。**如果不进行设置，根本不能进行性能监测。**

#### ② `SQL_TRACE`

- **`SQL_TRACE` 启用应用程序执行的所有 SQL 日志。**
- **在共享服务器（MTS）中不推荐使用 `SQL_TRACE`，因为来自会话的 SQL 输出到不同的跟踪文件。**

**开启方法**：

| 方式 | 说明 |
|---|---|
| `ALTER SESSION SET sql_trace = true \| false;` | **执行这个 SQL 将在当前会话中启动 SQL_TRACE 的默认模式** |
| `DBMS_SYSTEM.SET_SQL_TRACE_IN_SESSION` | **开启任何已有会话设置的 sql_trace 开关** |

#### ③ C-S 结构与 B-S 结构的跟踪策略

| 架构 | 策略 |
|---|---|
| **C-S 结构** | **它与数据库保持连接**，**通过查询 `V$SESSION`，将确定的会话的 SID 与 SERIAL#，使用 `SET_SQL_TRACE_IN_SESSION` 来开启跟踪** |
| **B-S 结构** | **由于会话非常短，不能根据会话打开 sql_trace** —— **即无论用户什么时候进入数据库，都需要为之打开 SQL_TRACE**，**使用 logon 触发器** |

```sql
CREATE OR REPLACE TRIGGER ...
AFTER LOGON ON DATABASE
BEGIN
    IF (USER = 'xxx') THEN
        EXECUTE IMMEDIATE 'alter session set events "10046 trace name context forever, level 10"';
    END IF;
END;
/
```

### 9.5 分析 TKPROF

**输出表格结构**：

| call | count | cpu | elapsed | disk | query | current | rows |
|---|---|---|---|---|---|---|---|
| parse | | | | | | | |
| execute | | | | | | | |
| fetch | | | | | | | |
| total | | | | | | | |

| 字段/行 | 含义 |
|---|---|
| **`parse`** | **这一阶段 Oracle 在共享池中查找该 SQL（软分析），或为它创建一个新的计划（硬分析）** |
| **`execute`** | **这一阶段 Oracle 完成查询的 open 或 execute 工作**。**对于 SELECT 来说，此阶段有很多次为空**；**而对于 UPDATE 来说，所有的工作都在此阶段完成** |
| **`fetch`** | **对于 SELECT 来说，大部分工作在此阶段完成并可见**；**但像 UPDATE 那样的语句将显示没有任何工作** |
| **`cpu`** | **CPU 使用的时间** |
| **`elapsed`** | **SQL 的真实时间** |
| **`disk`** | **查询要执行的物理 I/O** |
| **`query`** | **在一致读的情况要处理多少块，它包括从回滚段读的块数** |
| **`current`** | **在当前模式下要读的块数** |
| **`rows`** | **多少行受影响** |

> [!tip] 诊断口诀
> **`query` 高而 `disk` 低 = 逻辑读高（索引/计划问题）；`disk` 高 = 物理 IO 高（缓存/全表问题）；`parse` count 高 = 硬/软解析过多（绑定变量问题）。**

---

## 篇 10 利用锁特性避免重复启动同一程序

> [!abstract] 本篇主线
> **应用场合：很多情况下要防止同一程序同时启动。比如每小时执行一次的任务，在前一次执行完前，下一时间的进程就不能启动，否则数据往往会有问题。**
> 结构：**4 个基本技巧 → 原理（调度表 4 步）**。

---

### 10.1 为什么"日志表计数"不行

- **一般的方法是将启动的进程记录到日志表中，等下一个进程执行前用 `COUNT(*)` 统计跟踪日志表来判断可否启动**；
- **不过此方法有 Oracle 读一致性的缺陷，这会为并发带来致命伤。**

> [!warning] 致命伤
> **读一致性**：两个会话在同一时刻各自看到的是自己快照里的数据，**可能同时读到"没有运行中的记录"而双双启动**。计数判断在并发下不可靠，必须用**锁**。

### 10.2 基本技巧（4 个）

#### 技巧 1：`SELECT ... FOR UPDATE NOWAIT` 判断能否加锁

- **执行 DML 前，先执行 `SELECT ... FOR UPDATE NOWAIT` 来判断自己能否加得上锁。**

```text
session1 执行：UPDATE t SET name='c' WHERE id = 1;   -- 不 commit
session2 执行：SELECT * FROM t WHERE id = 1 FOR UPDATE NOWAIT;
   → 报错 ORA-00054：资源正忙，但指定以 nowait 方式获取资源
若 session1 提交，那么 session2 就可以 SELECT。
```

> [!note] 结论
> **因此在执行 UPDATE 前，先使用 `FOR UPDATE NOWAIT` 锁定记录。**

#### 技巧 2：加锁失败后立即退出，不要继续执行后续语句

**问题**：**在 session A 持有锁、session B 运行 `SELECT ... FOR UPDATE NOWAIT` 会提示 ORA-00054 终止运行时，如果是程序后续有语句，会继续执行** —— 如 session B 的下一条是 `UPDATE t SET name='c' WHERE id = 1`，**将会一直 HANG 住**。

**解决**：**此时可通过自定义异常让后续的语句不执行，在 `FOR UPDATE` 加不上锁后就退出**。

```sql
DECLARE
    e_failed EXCEPTION;
    PRAGMA EXCEPTION_INIT(e_failed, -54);        -- 绑定 ORA-00054
BEGIN
    SELECT * FROM t WHERE id = 1 FOR UPDATE NOWAIT;
    UPDATE t SET name = 'c' WHERE id = 1;
EXCEPTION
    WHEN e_failed THEN
        RAISE_APPLICATION_ERROR(-20004, '当前进程已在处理中...');
END;
/
```

> [!tip] 关键点
> **`PRAGMA EXCEPTION_INIT(e_failed, -54)`** 把 `ORA-00054` 绑定到自定义异常，然后在 `EXCEPTION` 分支里 `RAISE_APPLICATION_ERROR` 主动报错退出，**避免后续 UPDATE 被阻塞挂死**。

#### 技巧 3：有则不插入、无则插入（利用主键冲突异常）

- **对表设主键，利用 `DUP_VAL_ON_INDEX` 异常来简单实现。**

```sql
BEGIN
    INSERT INTO t (id, name) VALUES (1, 'D');
    COMMIT;
EXCEPTION
    WHEN dup_val_on_index THEN   -- 记录存在（主键冲突）
        NULL;                    -- 忽略，继续前进
END;
/
```

#### 技巧 4：获取 IP、终端号、SID 等

```sql
SELECT USERENV('sessionid')              FROM DUAL;
SELECT USERENV('terminal')               FROM DUAL;
SELECT SYS_CONTEXT('USERENV','ip_address')   FROM DUAL;
SELECT SYS_CONTEXT('USERENV','current_user') FROM DUAL;
SELECT sid FROM v$mystat WHERE ROWNUM = 1;
```

### 10.3 原理介绍（调度表 4 步）

**步骤**：

| # | 动作 |
|---|---|
| **①** | **一开始，程序 P 第一次执行，由 SESSION A 调用，执行前把程序名、参数、处理时间等值插入到调度表中** |
| **②** | **插入后永远不删除该表记录** |
| **③** | **此时另一个 SESSION B 将程序 P 启动，同样程序名和参数等**；**由于调度表有程序名和参数作为联合主键，会有冲突，插入不成功，通过技巧 3 实现"有则不插入，没有则插入"** |
| **④** | **由 SESSION B 启动的程序 P 判断调度表中的该记录能否加上锁** —— **能加上表明程序 1 已经处理完，那么 SESSION B 可以启动 P 程序运行**；**否则表明 SESSION A 启动的程序 P 还没有运行完，则 SESSION B 启动的 P 程序立即退出** |

> [!note] 设计要点总结
> 1. **调度表记录"只增不删"**（第 ② 步）—— 用**主键唯一性**保证"同一程序名+参数"只有一条记录，天然成为全局互斥点；
> 2. **用 `FOR UPDATE NOWAIT` 探测锁**（技巧 1）—— 探测不到锁说明前一个实例已提交/结束；
> 3. **用 `PRAGMA EXCEPTION_INIT(-54)` 立即退出**（技巧 2）—— 避免"探测失败还继续跑"导致的挂死；
> 4. **插入用 `DUP_VAL_ON_INDEX` 兜底**（技巧 3）—— 高并发下不报错、不重复。

---

## 篇 11 动态 SQL 扩展

> [!abstract] 本篇主线
> 动态 SQL 的完整语法与边界：**`EXECUTE IMMEDIATE` 语法 → 绑定变量的应用与 6 条限制 → 语法详解（`RETURNING INTO` / `INTO` / `BULK COLLECT`）→ `DBMS_SQL` 包 → 两者比较**。

---

### 11.1 `EXECUTE IMMEDIATE` 语法

```sql
EXECUTE IMMEDIATE dynamic_string
  [INTO {define_var [, define_var]... | record}]
  [BULK COLLECT INTO collection_name | host_array_name]
  [USING [IN | OUT | IN OUT] bind_arg [, [IN | OUT | IN OUT] bind_arg] ...]
  [{RETURNING | RETURN} INTO bind_arg [, bind_arg] ...];
```

### 11.2 绑定变量的应用

#### ① 本质

- **绑定变量在 SQL 中相当于一个占位符**，**它告诉 Oracle 现在需要生成一个执行计划，随后我会为这个占位符提供一个值。**

#### ② 优势与风险

| 优势 | 风险 |
|---|---|
| **绑定变量在动态 SQL 中主要实现一次解析，多次执行，从而提高效率** | **但是绑定变量如果在 SQL 要访问的表存在数据倾斜（如果某个列的数据分布不均匀，那么被称为数据倾斜），就会提供错误的执行计划，导致性能问题** |
| **绑定变量的优势是可共享游标，避免硬解析以及相关额外开销** | |
| **其次，绑定变量可以防止 SQL 注入** | |

#### ③ 占位符写法

- **绑定变量的占位符在 `dynamic_string` 中指定**，**可以是 `:1`、`:2`、`:3` 之类的，也可以是 `:a`、`:b`、`:c` 之类的。**

#### ④ `USING` 的赋值顺序

- **`USING` 后是绑定变量的实际值**，**按照 `dynamic_string` 中绑定变量的顺序赋值**，**不管名字是否重复，全部要赋值**。

#### ⑤ `RETURNING` 之后也可以使用绑定变量

#### ⑥ 绑定变量的 6 条限制（必背）

| # | 限制 |
|---|---|
| 1 | **绑定变量不能直接传入 NULL** |
| 2 | **`USING` 后必须是 SQL 类型，例如字符、数值等，不能是 PL/SQL 类型，如 BOOLEAN** |
| 3 | **绑定变量不能用 schema 的名字替换，比如用表名和列名替换是错误的** |
| 4 | **绑定变量只能代替 SQL 或 PL/SQL 中字面量、变量、简单表达式**；**比较大的语句如 WHERE 整个条件，不能使用绑定变量** |
| 5 | **动态 DDL 语句不能有绑定变量** —— **因为由于动态语句在运行时要先解析这个 SQL，保证 SQL 语法正确，绑定变量自动考虑为变量，如果 schema 对象或 DDL 使用绑定变量，这样表或列等不存在，则 SQL 错误** |
| 6 | （第 5 条的对策）**这时候可以使用拼字符串实现** |

> [!note] 呼应
> 第 1 条限制呼应篇 2「PL/SQL 中动态语句的绑定变量与 NULL」：**字面量 NULL 无类型，必须改成 `''` 或用 `TO_CHAR`/`TO_NUMBER` 转换，或传一个值为 NULL 的变量。**

### 11.3 语法详解

#### ① `RETURNING INTO`

- **主要用于 DML 语句中所返回被影响的列值**，例如：**生成的自动增长值、其他计算字段等**；**可以用于 UPDATE、DELETE 等环境**。

#### ② `INTO`

- **用于将查询返回的结果值传递给已定义的标量类型变量或记录变量**；**这里的结果只能为单行查询返回结果**；**`INTO` 语句主要用于 SELECT 语句**。**`INTO` 语句与绑定变量无直接关系。**

#### ③ `BULK COLLECT`

- **可以看做是一种批量获取数据的方式**，**它可以把查询结果集一次性加载到一个集合中**，**集合的类型包括 index-by table、nested table、varray 等**。**集合的成员必须是 SQL 类型。**
- **`EXECUTE IMMEDIATE`、`FETCH`、`FORALL` 三种语句支持 `BULK COLLECT`。**
- **`BULK COLLECT` 的使用与 `USING`、`INTO`、`RETURNING INTO` 无关。**

#### ④ `EXECUTE IMMEDIATE` 中使用 `BULK COLLECT INTO`

```sql
CREATE OR REPLACE PROCEDURE sp_test(min IN NUMBER, max IN NUMBER)
AS
  TYPE numlist IS TABLE OF NUMBER;
  vempids numlist;
  vsalarys numlist;
  i INT;
BEGIN
  EXECUTE IMMEDIATE 'select employee_id, salary from employees where salary >= :1
                       and salary < :2'
     BULK COLLECT INTO vempids, vsalarys
    USING min, max;
END;
/
```

#### ⑤ `FETCH` 中使用 `BULK COLLECT INTO`

```sql
CREATE OR REPLACE PROCEDURE sp_test(min IN NUMBER, max IN NUMBER)
AS
  TYPE numlist   IS TABLE OF NUMBER;
  TYPE namelist  IS TABLE OF VARCHAR2(25);
  TYPE empcurtype IS REF CURSOR;
  vempids  numlist;
  vfnames  namelist;
  vlnames  namelist;
  curemp   empcurtype;
BEGIN
  vdynamicsql := 'select employee_id, first_name, last_name from employees
                   where salary >= :1 and salary < :2';
  OPEN curemp FOR vdynamicsql USING min, max;
  FETCH curemp BULK COLLECT INTO vempids, vfnames, vlnames;
  CLOSE curemp;
END;
/
```

#### ⑥ `FORALL` 中使用 `BULK COLLECT INTO`

```sql
DECLARE
  TYPE numlist  IS TABLE OF NUMBER;
  TYPE namelist IS TABLE OF VARCHAR2(25);
  vempids numlist;
  vnames  namelist;
BEGIN
  empids := NumList(101, 102, 103, 104, 105);
  FORALL i IN 1..5
    EXECUTE IMMEDIATE
      'UPDATE employees SET salary = salary*1.04 WHERE employee_id = :1
         RETURNING last_name INTO :2'
       USING empids(i) RETURNING BULK COLLECT INTO enames;
END;
/
```

### 11.4 使用 DBMS_SQL 包

#### ① 定位

- **本地动态 SQL 比使用 `DBMS_SQL` 简单，而且大部分程序要比 `DBMS_SQL` 更高效**；**其次两者的使用场合基本差不多** —— **多数情况推荐本地动态 SQL**。

#### ② 操作过程（SELECT）

| 步骤 | 调用 | 说明 |
|---|---|---|
| a | `v_num := DBMS_SQL.OPEN_CURSOR;` | **打开一个动态游标并返回一个整型** |
| b | `DBMS_SQL.PARSE(v_num, 'select..', DBMS_SQL.NATIVE);` | **对动态游标所提供的 SQL 语句解析**。**一般有 v6、v7 和 native（不知道 Oracle 版本使用 native）** |
| c | `DBMS_SQL.DEFINE_COLUMN(v_num, 1, v_col1);` | 完整语法 `DEFINE_COLUMN(c IN INTEGER, position IN INTEGER, column ANY DATATYPE, [column_size IN INTEGER])`：**定义动态游标所能得到的对应值**；**position 对应位置（从 1 开始）**；**column 为该值所对应的变量，可以为任何类型**；**column_size 只在 column 定义长度的类型中使用，如 varchar2、char 等** |
| d | `v_result := DBMS_SQL.EXECUTE(v_num);` | **执行游标，处理结果返回一个整形，代表结果（对 UPDATE、DELETE、INSERT 有意义）** |
| e | `v_result := DBMS_SQL.FETCH_ROWS(v_num);` | **对游标进行循环取数据，并返回一个整数，为 0 表示取到游标末端** |
| f | `DBMS_SQL.COLUMN_VALUE(v_num, v_col_result);` | **将所得的游标数据赋给相应的变量** |
| g | `DBMS_SQL.CLOSE_CURSOR(v_num);` | 关闭游标 |

### 11.5 比较（`EXECUTE IMMEDIATE` vs `DBMS_SQL`）

> [!note] 选型结论（必背）
> **一般情况下，`EXECUTE IMMEDIATE` 比 `DBMS_SQL` 包方式编码要简单，运行速度也要快一些。**
> **只有在 SQL 语句超过 32K，或输出输入的列均未知个数和类型的动态 SQL 语句，必须用 `DBMS_SQL` 来执行。**

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. `MERGE INTO` 的完整语法？`INTO` / `USING` / `ON` / `WHEN MATCHED` / `WHEN NOT MATCHED` 各是什么？
> 2. Oracle 10g 对 MERGE 做了哪 4 点完善？"只 UPDATE 不 INSERT"、"只 INSERT"、`ON (1=2)` 技巧分别怎么写？
> 3. **MERGE 的 `DELETE` 子句删的是目标表还是源表？** 它的 WHERE 子句位置有什么硬约束？`UPDATE` 和 `DELETE` 的先后关系？
> 4. ORA-30926 的原因和解决方法？"目标表多行 ↔ 源表一行"会不会报错？
> 5. **更新自己时，`USING` 为什么必须返回行？** 用 `COUNT(*)` 改造的思路是什么？
> 6. 用 MERGE 互换两行值，两种写法（按 id 关联 / 按 ROWID 关联）分别怎么写？
> 7. NULL 的自适应性是什么意思？哪些列可能出现 NULL？
> 8. 空字符串 `''` 和 NULL 在 Oracle 中的关系？为什么 Oracle 不建议把它们当同一东西？`DUMP` 的结果怎么解读？
> 9. `SET NULL UNKNOWN` 的作用？
> 10. 判断 NULL 的正确写法？`= NULL` / `<> NULL` / `IS ''` 分别会怎样？
> 11. NULL 参与 `+ - * /` 的结果？参与 `||` 的结果？`'ABC'||NULL` 和 `CONCAT(NULL,'ABC')` 返回什么？
> 12. `NVL` 的三种类型转换规则？数值类型优先级顺序是什么？（**binary_double > binary_float > number**）
> 13. `NVL(NULL,0)`、`NVL(TO_CHAR(NULL),0)`、`NVL('',0)` 的返回类型分别是什么？为什么第三个能看出 NULL 与 `''` 的区别？
> 14. `NVL2` 的规则？它要求哪两个参数类型一致？
> 15. `NULLIF` 的规则？为什么 `NULLIF('1',1)` 报错？原文关于 `TO_NUMBER(NULL)` 的实测现象是什么？
> 16. `COALESCE` 的规则？`COALESCE(NULL,'1',2)` 为什么报错？
> 17. Simple Case 与 Searched Case 的区别？**Simple Case 能不能匹配 NULL？DECODE 呢？**
> 18. 为什么 `CASE 'A' WHEN '1' THEN 1 WHEN '9' THEN 3 ELSE '' END` 报错，而 `ELSE NULL` 可以？
> 19. DECODE 的三个常见用途（分组、排序、行转列）分别怎么写？
> 20. **B\*TREE 索引会不会储存"全为 NULL"的键？** 唯一索引 `(a,b)` 插入 `(1,NULL)`、`(NULL,NULL)`、`(NULL,1)` 后 `num_rows` 是几？
> 21. `WHERE a IS NULL` 默认走什么？什么情况下能走索引？
> 22. **让 `IS NULL` 走索引的两个技巧**（`(a,0)` 假列索引 / 基于函数的部分索引）分别怎么做、原理是什么？
> 23. DDL 中 NULL 的 4 个注意点？`DEFAULT` 和 `NOT NULL` 的顺序？
> 24. **`NOT IN` 子查询含 NULL 为什么一条都查不出来？** 请完整推导 `(2,'bb')` 为什么被过滤掉。三种解决方法是什么？
> 25. `UNION` / `GROUP BY` 对 NULL 的处理（认为 NULL 相等）？`UNION ALL` 呢？
> 26. `COUNT(*)` / `COUNT(1)` 与 `COUNT(列)` 的区别？
> 27. NULL 的默认排序位置？`NULLS FIRST` / `NULLS LAST`？
> 28. **不加 WHERE 的相关子查询 UPDATE 会导致什么事故？** 正确写法是什么？
> 29. NULL 在 PL/SQL 中作为 Boolean 的第几个值？`IF NULL THEN ... ELSE` 走哪个分支？
> 30. **动态 SQL 的 `USING` 能不能直接传 NULL？** 怎么办？
> 31. 为什么不要在 `DECLARE` 时给变量加 `NOT NULL` 约束？PL/SQL 的 NULL 语句有哪些用途？`WHEN OTHERS THEN NULL` 有什么问题？
> 32. NULL 与空字符串的 4 条区别总结？
> 33. **CHAR 和 VARCHAR2 的性能有区别吗？** 为什么？SQL 与 PL/SQL 中的长度上限各是多少？
> 34. 字符串的三种比较规则？"填补空格比较规则"适用于哪些对象？
> 35. 单个字符比较规则？`DUMP('12')`、`DUMP('2')`、`DUMP('我')` 的结果说明什么？字符型数字排序该怎么改？
> 36. **CHAR(10) 列与字符常量比较能查到，为什么？CHAR 列与 VARCHAR2 列比较查不到，为什么？** 怎么改（`RPAD`）？
> 37. 把 CHAR 列改为 VARCHAR2 后，历史数据要做什么处理？
> 38. 用 CHAR 的两个坏处？**JDBC 绑定变量场景下的坑怎么解？**
> 39. PL/SQL 中 CHAR 赋给 VARCHAR2 会发生什么？`c = 'abc'` 为什么是 FALSE？
> 40. 分析函数与聚合函数的区别？什么是"窗口"？`OVER()` / `PARTITION BY` / `ORDER BY` / `ROWS|RANGE BETWEEN` 各起什么作用？
> 41. `analytic_clause` 三个子句的可选性与依赖关系？`OVER()` 的括号能不能省？
> 42. `ROWS` 窗口的 8 种写法？哪一条要求 value_expr1 >= value_expr2？
> 43. **不写窗口子句时的默认窗口是什么？** 它是 ROWS 还是 RANGE？
> 44. `RANK` 与 `DENSE_RANK` 的区别？`KEEP (DENSE_RANK FIRST ORDER BY ...)` 的用途？`ROW_NUMBER` 返回什么？
> 45. 如何用分析函数求众数？求中位数？（写出思路与关键 SQL）
> 46. `RATIO_TO_REPORT` 的作用？80/20 分析怎么写？
> 47. 层次查询的语法结构？`PRIOR` 放在不同列上分别表示什么方向？
> 48. **`WHERE` 条件在层次查询中什么时候起作用？会不会剪枝？**
> 49. `LEVEL`、`CONNECT_BY_ROOT`、`CONNECT_BY_ISLEAF`、`CONNECT_BY_ISCYCLE`、`ORDER SIBLINGS BY` 各自的作用与取值？
> 50. 普通 `ORDER BY` 与 `ORDER SIBLINGS BY` 在树形结果上的区别？
> 51. `SYS_CONNECT_BY_PATH` 的参数限制（char 必须是常量、不能是绑定变量）？
> 52. `WMSYS.WM_CONCAT` 的性质、返回格式、为什么外层要套 `MAX`？
> 53. 号段问题的四类？用层次查询造连续数字怎么写？`LAG` / `LEAD` 怎么取相邻行？
> 54. AWR 报告 5 步阅读法？6 个 "SQL ordered by" 分别是什么？**Hard parses 高说明什么？**
> 55. 为什么不能对列做运算？`TRUNC(log_time)` 怎么改写？
> 56. 定义者权限 vs 调用者权限存储过程中 role 的可见性（编译期/运行期）？用动态 SQL 绕过编译期权限检查的思路？
> 57. **DDL 会不会提交事务？即使 DDL 失败呢？**
> 58. `col1<>22 OR col2<>22` 实际排除的是什么？想表达"都不等于"该用什么？
> 59. sequence 用 cache 为什么会断号？原文实验中 `FLUSH SHARED_POOL` 后 nextval 变成多少？cache 一般不超过多少？为什么不建议 nocache？
> 60. 树形查询过滤条件要加在几个地方？什么情况下 WHERE 可以省略？
> 61. 函数索引在函数修改后要做什么？
> 62. 外连接中"可选表"的过滤条件忘了加 `(+)` 会怎样？两种改法？
> 63. **标量子查询等价于内连接还是外连接？** 返回多行会怎样？怎么找出会返回多行的行？
> 64. 为什么不建议使用自动类型转换（两个理由）？
> 65. **`WHERE name = 1`（name 是 VARCHAR2）的执行计划里 filter 长什么样？** 怎么判断发生了自动类型转换？
> 66. 自动类型转换 12 条规则：字符 vs 数值谁优先？字符串 vs DATE 谁优先？`NVARCHAR2` / `CHAR` / `VARCHAR2` 之间的优先级？
> 67. `BINARY_FLOAT` 与 `BINARY_DOUBLE` 互转哪个方向准确？数值类型优先级？
> 68. 动态 SQL 拼日期为什么会报错？拼引号的做法为什么不可取？正确做法是什么？
> 69. `WHERE IN LIST` 的两个天然限制？**为什么静态 SQL 里拼 `v_condition` 查不到数据（执行结果 0）？**
> 70. 用正则表达式把 `'a,b,c'` 转成行的完整 SQL？元素个数怎么算？
> 71. 用 `DBMS_SESSION.SET_CONTEXT` + `SYS_CONTEXT` 做动态视图的三步？创建 CONTEXT 有什么限制？
> 72. 用集合构造伪表的思路？为什么类型必须是 schema 级别的（不能是 index by 表）？
> 73. **`TABLE` 函数的默认 cardinality 是多少？** 它会导致什么错误计划？用什么 HINT 纠正？效果对比（逻辑读 92 → 3.5）？
> 74. 怎么测一个函数被调用了多少次？
> 75. 优化的三个级别？**前两级占优化的百分之多少？**
> 76. 自建"搜索索引表"的思路？`PCTFREE 0` 和 `CACHE` 各是什么意思？`NOCACHE` 是默认吗？
> 77. 不用绑定变量可能花多少时间在分析上？会看到哪两个等待事件？`latch free` 是什么？
> 78. **绑定变量只避免了硬解析，什么还在发生？** 最优做法是什么？PL/SQL 为什么更好？
> 79. `CURSOR_SHARING` 能解决软分析吗？它的两个副作用是什么？
> 80. `TIMED_STATISTICS` 的作用？`SQL_TRACE` 的两种开启方式？B-S 架构为什么要用 logon 触发器？
> 81. TKPROF 输出里 parse / execute / fetch / cpu / elapsed / disk / query / current / rows 各是什么含义？
> 82. 为什么"日志表 COUNT(*) 计数"防重复启动不可靠？（**读一致性**）
> 83. `SELECT ... FOR UPDATE NOWAIT` 报什么错（**ORA-00054**）？怎么用 `PRAGMA EXCEPTION_INIT` 让它立即退出？
> 84. `DUP_VAL_ON_INDEX` 的用途？获取 IP / 终端号 / SID 的函数？
> 85. 调度表方案的 4 个步骤？为什么记录"永不删除"？
> 86. `EXECUTE IMMEDIATE` 的完整语法？
> 87. **绑定变量的 6 条限制**（不能传 NULL、必须 SQL 类型、不能替换 schema 名、只能替代表达式的哪部分、动态 DDL 不能有绑定变量、对策）？
> 88. `RETURNING INTO` / `INTO` / `BULK COLLECT` 各自的用途？哪三种语句支持 `BULK COLLECT`？
> 89. `DBMS_SQL` 处理 SELECT 的 7 个步骤？
> 90. **什么情况下必须用 `DBMS_SQL` 而不是 `EXECUTE IMMEDIATE`？**

## 相关笔记

- **Oracle**
- **PLSQL**
- **NULL**
- **MERGE INTO**
- **分析函数**
- **层次查询**
- **自动类型转换**
- **动态SQL**
- **绑定变量**
- **硬解析**
- **执行计划**
- **函数索引**
- **标量子查询**
- **CONNECT BY**
- **WM_CONCAT**
- **DBMS_SQL**
- **AWR**
- **TKPROF**



