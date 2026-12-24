---
title: "Oracle（2）合集：报表扩展 GROUP BY / PLSQL 性能 / 数据库系统概念 / 编程规范 / 递归 WITH"
source: "报表开发之扩展GROUP BY.docx; 提升PLSQL开发性能漫谈.docx; 数据库系统概念_中文第六版.pdf; 数据库编程规范.docx; 递归编程with.docx"
author: ""
tags:
  - 数据库/Oracle
  - Oracle/SQL开发
  - Oracle/报表与多维分析
  - Oracle/PLSQL性能
  - 数据库/编程规范
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 41360
---

# Oracle（2）合集：报表扩展 GROUP BY / PLSQL 性能 / 数据库系统概念 / 编程规范 / 递归 WITH

> [!abstract] 合集主线
> 5 篇独立的 Oracle 技术文章，覆盖**报表开发、性能调优、理论基础、编码规范、新语法**五个面：
> 1. **报表开发之扩展 GROUP BY** —— 用 `ROLLUP` / `CUBE` / `GROUPING SETS` + `GROUPING` / `GROUPING_ID` / `GROUP_ID` 三个函数，一次扫描产出标准分组 + 小计 + 合计，替代低效的 `UNION ALL`。
> 2. **提升 **PLSQL** 开发性能漫谈** —— 七条实战原则：重视解析、避免动态 SQL、绑定变量、减少函数调用、简洁为王、`PLS_INTEGER`、**NULL** 与执行计划、`DRIVING_SITE` HINT。
> 3. **数据库系统概念（第六版，扫描版）** —— **语料无有效文本，见篇三说明**。
> 4. **数据库编程规范** —— 书写 / 命名 / 注释 / 语法四套规范，附完整前缀表。
> 5. **递归编程 WITH** —— 11g 起支持递归 `WITH`，是 `CONNECT BY` 的 ANSI 替代写法。
>
> 一句话：**报表篇解决"怎么少扫表"，性能篇解决"怎么少解析、少递归调用"，规范篇解决"怎么让人看得懂"，递归 WITH 篇解决"怎么写层次查询的新标准"。**

> [!warning] 其中一篇语料无有效文本
> **《数据库系统概念_中文第六版》（667 页）为扫描版，语料中只有页码标记、无任何正文**。按规范**如实标注为"提取失败"，不伪造内容**。

---

## 目录概览

| 篇 | 标题 | 核心考点 |
|---|---|---|
| 一 | 报表开发之扩展 GROUP BY | `ROLLUP`、`CUBE`、`GROUPING SETS`、组合列/连接/重复列分组、`GROUPING`、`GROUPING_ID`、`GROUP_ID` |
| 二 | 提升 PLSQL 开发性能漫谈 | 解析次数、**绑定变量**、**硬解析**、shared pool、`DRIVING_SITE` |
| 三 | 数据库系统概念_中文第六版 | **扫描版，无有效文本（pages: 667）** |
| 四 | 数据库编程规范 | 书写规范、命名前缀表、注释规范、语法规范与处理优先级 |
| 五 | 递归编程 with | 递归 `WITH` 语法、anchor member / recursive member、与 `CONNECT BY` 对照 |

> [!tip] 复习建议
> 篇一的 `GROUPING_ID` 二进制→十进制换算和篇二的"绑定变量为什么快"是两个最容易被问到、也最容易答错的知识点，建议各花 10 分钟默写一遍。

---

## 篇一 报表开发之扩展 GROUP BY

> [!abstract] 本篇主线
> **在数据仓库中，经常需要对数据进行多维分析。** 不仅需要**标准分组**（相当于简单 `GROUP BY`），还需要**不同维度的小计**（简单 `GROUP BY` 中取部分列分组）和**合计**（不分组）。
> 核心结论：**可以用 `UNION ALL` 把不同维度的分组结合起来，但是性能不好** —— 扩展 GROUP BY 就是为此而生。

---

### 1 为什么需要扩展 GROUP BY

**三类结果（缺一不可）**：

| 类型 | 说明 | 对应 SQL |
|---|---|---|
| **标准分组** | 全维度分组 | `GROUP BY a, b` |
| **小计** | 部分维度分组 | `GROUP BY a`（去掉 b） |
| **合计** | 不分组 | 无 `GROUP BY`，聚合全表 |

> [!note] 一般多维分析报表，**只有标准分组还不行，小计和合计是报表的核心内容**。比起使用 `UNION ALL` 实现，**`ROLLUP` 实现的 SQL 较为简单，性能更好**。

---

### 2 ROLLUP

#### 2.1 需求与 UNION ALL 写法（反面教材）

需求：

1. 统计每个部门每个职位的薪水；
2. 统计每个部门所有职位的薪水小计；
3. 统计所有部门所有职位的薪水合计；
4. 需要显示部门名、职位名和累加后的薪水值。

```sql
SELECT a.dname, b.job, SUM(b.sal) sum_sal
  FROM dept a, emp b
 WHERE a.deptno = b.deptno
 GROUP BY a.dname, b.job
UNION ALL
SELECT a.dname, NULL, SUM(b.sal) sum_sal
  FROM dept a, emp b
 WHERE a.deptno = b.deptno
 GROUP BY a.dname
UNION ALL
SELECT NULL, NULL, SUM(b.sal) sum_sal
  FROM dept a, emp b
 WHERE a.deptno = b.deptno;
```

**执行计划（UNION ALL 版本）**：

```text
SEELCT STATEMENT
  UNION-ALL
    HASH GROUP BY
      NESTED LOOPS
        TABLE ACCESS FULL
        TABLE ACCESS BY INDEX ROWID
        INDEX UNIQUE SCAN
    HASH GROUP BY
      NESTED LOOPS
        TABLE ACCESS FULL
        TABLE ACCESS BY INDEX ROWID
        INDEX UNIQUE SCAN
    SORTED AGGREGATE
      TABLE ACCESS FULL
```

> [!warning] 性能问题的本质
> **性能低下** —— 三个分支各自扫一遍表。
> **如果使用 `WITH` 子句将常规的分组固定下来，然后在此基础上再聚合，效率可能比单纯 `UNION ALL` 好，但是不够完美。**（真正完美的方案是 `ROLLUP`。）

#### 2.2 ROLLUP 分组

**语法**：

```sql
SELECT ... GROUP BY ROLLUP(grouping_column_reference_list)
```

- **`ROLLUP` 后面指定的列以逗号分隔**；
- **`ROLLUP` 的计算结果和其后面指定的列的顺序有关**，因为 **ROLLUP 分组过程具有方向性**：
  1. **先计算标准分组**；
  2. 然后**列从右到左递减**，计算更高一级的小计；
  3. **一直到列全部被选完**；
  4. **最后计算合计**。
- **如果 `ROLLUP` 中指定 n 列，则整个计算过程中的分组方式有 n+1 种。**

```sql
SELECT a.dname, b.job, SUM(b.sal) sum_sal
  FROM dept a, emp b
 WHERE a.deptno = b.deptno
 GROUP BY ROLLUP(a.dname, b.job);
```

**执行计划**：

```text
SELECT STATEMENT
  SORT GROUP BY ROLLUP
    NESTED LOOPS
      TABLE ACCESS FULL
      TABLE ACCESS BY INDEX ROWID
        INDEX UNIQUE SCAN
```

> [!note] 关键考点：执行计划里的 `SORT GROUP BY ROLLUP`
> **由于执行计划中 `SORT GROUP BY ROLLUP`，说明这里 ROLLUP 的计算结果是有顺序的，所以展示的结果很直观。**

**`ROLLUP(a.dname, b.job)` 的分组过程**：

| 步骤 | 等价分组 | 说明 |
|---|---|---|
| a. 标准分组 | `GROUP BY (a.dname, b.job)` | 对每个部门每个职位进行分组 |
| b. 从右到左递减 | `GROUP BY (a.dname, NULL)` | 其实这个 NULL 没有必要，这里只是为了方便分析 |
| c. 最后合计 | `GROUP BY (NULL, NULL)` | 合计 |

**`ROLLUP(a,b,c)` 的四种分组**：

| 分组 | 含义 |
|---|---|
| `a, b, c` | **标准分组** |
| `a, b` | **对于每个 a、b 列值，计算横跨 c 列的小计** |
| `a` | **对于每个 a 列值，计算横跨 b、c 列的小计** |
| 合计汇总 | **合计** |

> [!tip] 记忆法
> **多列时，从右向左递减的过程中，下一个分组就是上一个分组的小计，最后合计。**

#### 2.3 部分 ROLLUP 分组

**问题**：普通 `ROLLUP` 有标准分组、多种小计、合计。**如果现在的报表不需要某些小计、合计，那么怎么办？**

**方案**：**Oracle 提供了部分 ROLLUP 分组功能，也就是将部分列从 ROLLUP 中移出来，放在 GROUP BY 中，这样可以消除合计、小计。**

例：原 `ROLLUP(to_char(b.hiredate,'yyyy'), a.dname, b.job)` 不需要"每个入职时间(年)的所有部门所有职位的薪水小计"，合计也不需要：

```sql
SELECT to_char(b.hiredate, 'yyyy'), a.dname, b.job, SUM(sal)
  FROM dept a, emp b
 WHERE a.deptno = b.deptno
 GROUP BY to_char(b.hiredate, 'yyyy'), a.dname, ROLLUP(b.job);
```

**结果结构**：

| hirdate | dname | job | sum_sal |
|---|---|---|---|
| 1980 | research | clerk | 800 |
| 1980 | research | manager | 2800 |
| **1980** | **research** | *(小计)* | x |
| 1980 | sales | clerk | x |
| 1980 | sales | salesman | x |
| **1980** | **sales** | *(小计)* | x |

> [!note] 结论
> **将 hiredate 和 dname 从 ROLLUP 中移出来，就可以将"每个入职时间(年)的所有部门所有职位的薪水小计"以及"合计"剔除。**
> 最终**只查询标准分组和每个入职时间(年)、部门的所有职位的小计**。

---

### 3 CUBE

#### 3.1 CUBE 概述与语法

- 需求：**有一种需求对不同维度的所有可能进行统计，从而生成交叉报表**。**这种需求比 ROLLUP 更加精细，包含了 ROLLUP 的统计结果，而且还有其他组合分组结果（小计）**，为决策分析提供更精细的统计数据。
- **`CUBE` 就可以实现这样的需求**。
- **分组种类：`CUBE(n 列)` → 2ⁿ 种**。

**语法**：

```sql
SELECT ... GROUP BY CUBE(grouping_column_reference_list)
```

> [!warning] CUBE 与 ROLLUP 的关键差异
> **与 ROLLUP 不同，CUBE 计算结果和列的顺序无关**；**如果列顺序不同，默认的结果排序则不同**。

#### 3.2 `GROUP BY CUBE(a.dname, b.job)` 的结果

| dname | job | sum_sal |
|---|---|---|
| *(空)* | *(空)* | x ← **合计** |
| *(空)* | clerk | x |
| *(空)* | analyse | x |
| *(空)* | manger | x |
| *(空)* | salesman | x |
| *(空)* | president | x |
| sales | *(空)* | x |
| sales | clerk | x |
| sales | manager | x |
| sales | salesman | x |
| research | *(空)* | x |
| research | clerk | x |
| research | analyse | x |
| research | manger | x |
| accounting | *(空)* | x |
| accounting | clerk | x |
| accounting | manger | x |
| accounting | president | x |

**执行计划**：

```text
SELECT STATMENT
  SORT GROUP BY
    GENERATE CUBE
      SORT GROUP BY
        NESTED LOOPS
          TABLE ACCESS FULL
          TABLE ACCESS BY INDEX ROWID
            INDEX UNIQUE SCAN
```

> [!note] 关键考点：CUBE 的执行计划与 ROLLUP 不同
> **对比 `ROLLUP(dname, job)`，`CUBE(dname, job)` 多了 5 行数据（上表 2-6 行）。这 5 行数据是 `GROUP BY (NULL, job)`。**
> **从执行计划看出，CUBE 不像 ROLLUP 有 `SORT GROUP BY ROLLUP`，而 CUBE 操作是先采用 `GENERATE CUBE`，然后对结果 `SORT GROUP BY`。**
> 所以 CUBE 计算结果**也是有默认排序的**，同样**这种默认排序也受执行计划影响，应该用显式排序**。

#### 3.3 部分 CUBE 分组

- **和 ROLLUP 一样，也有部分 CUBE 操作，可以去掉合计及某些不需要的小计。**
- 例：把 `GROUP BY CUBE(dname, job)` 改为 **`GROUP BY dname, CUBE(job)`**，则**剔除了合计及 `GROUP BY job`**：

```sql
SELECT a.dname, b.job, SUM(sal)
  FROM dept a, emp b
 WHERE a.deptno = b.deptno
 GROUP BY a.dname, CUBE(b.job);
```

| dname | job | sum_sal |
|---|---|---|
| sales | *(空)* | x |
| sales | clerk | x |
| sales | manager | x |
| sales | salesman | x |
| research | *(空)* | x |
| research | clerk | x |
| research | analyse | x |
| research | manger | x |
| accounting | *(空)* | x |
| accounting | clerk | x |
| accounting | manger | x |
| accounting | president | x |

> [!tip] 价值
> **部分 CUBE 很有用，当关注几个维度时，这样部分 CUBE 的作用就发挥出来了。**

---

### 4 GROUPING SETS

#### 4.1 GROUPING SETS 概述

- **当我们只关注某些维度的小计时，可以使用 `GROUPING SETS` 扩展分组。**
- 例：**`GROUP BY GROUPING SETS(a,b,c)` 相当于 `GROUP BY a`、`GROUP BY b`、`GROUP BY c` 这 3 个分组的 `UNION ALL` 结果**。
- **它只有某些维度的小计，而没有常规分组结果以及合计结果。**

#### 4.2 语法与示例

**语法**：

```sql
SELECT ... GROUP BY GROUPING SETS(grouping_colums_reference_list)
```

```sql
SELECT to_char(hiredate,'yyyy'), a.dname, b.job, SUM(sal)
  FROM dept a, emp b
 WHERE a.deptno = b.deptno
 GROUP BY GROUPING SETS(to_char(hiredate,'yyyy'), a.dname, b.job);
```

| hire_year | dname | job | sum_sal |
|---|---|---|---|
| *(空)* | *(空)* | clerk | x |
| *(空)* | *(空)* | salesman | x |
| *(空)* | *(空)* | president | x |
| *(空)* | *(空)* | manager | x |
| *(空)* | *(空)* | analyst | x |
| *(空)* | accounting | *(空)* | x |
| *(空)* | research | *(空)* | x |
| *(空)* | sales | *(空)* | x |
| 1980 | *(空)* | *(空)* | x |
| 1982 | *(空)* | *(空)* | x |
| 1981 | *(空)* | *(空)* | x |

> [!warning] 易错点
> **`GROUPING SETS` 的结果和列的顺序没关系，而且结果的顺序也是无序的。**

#### 4.3 部分 GROUPING SETS 分组

**每种扩展 GROUP BY 都有部分分组特性，GROUPING SETS 也不例外。**

```sql
GROUP BY a.dname, GROUPING SETS(to_char(hiredate,'yyyy'), b.job)
```

等价于：

```sql
GROUP BY a.dname, to_char(hiredate,'yyyy')
UNION ALL
GROUP BY a.dname, b.job
```

#### 4.4 CUBE、ROLLUP 作为 GROUPING SETS 的参数

**问题**：**`GROUPING SETS` 只对单列分组，不提供合计的功能**。

**方案**：**如果需要 GROUPING SETS 提供合计的功能，那么可以使用 `ROLLUP` 或 `CUBE` 作为其参数**。

```sql
SELECT a.dname, b.job, SUM(sal)
  FROM dept a, emp b
 WHERE a.deptno = b.deptno
 GROUP BY GROUPING SETS(ROLLUP(a.dname), ROLLUP(b.job));
```

- **上面的语句产生两个合计行**，因为 **ROLLUP 或 CUBE 作为 GROUPING SETS 参数，相当于对每个 ROLLUP 或 CUBE 操作的 `UNION ALL`**。
- 等价于：

```sql
SELECT a.dname, b.job, SUM(sal)
  FROM dept a, emp b WHERE a.deptno = b.deptno
 GROUP BY ROLLUP(a.dname)
UNION ALL
SELECT a.dname, b.job, SUM(sal)
  FROM dept a, emp b WHERE a.deptno = b.deptno
 GROUP BY ROLLUP(b.job);
```

> [!warning] 语法限制（必背）
> **`ROLLUP` 和 `CUBE` 不接受 `GROUPING SETS` 作为参数，`ROLLUP` 和 `CUBE` 之间互相为参数也不可以。**

---

### 5 组合列分组、连接分组、重复列分组

#### 5.1 组合列分组

**定义**：**组合列就是将多个列用括号括起来，从而将多个列当做整体对待**。比如 **`GROUP BY ROLLUP((a,b), c)` 相当于 `GROUP BY ROLLUP(x, c)`**，其中 x 相当于 `(a,b)` 这个组合列。

> [!note] 辨析
> **这里说的组合列分组是括号括起来的用在扩展 GROUP BY 的 ROLLUP、CUBE、GROUPING SETS 中**，**不同于 `GROUP BY (a,b,c)` 这种简单的分组** —— 后者**不是组合列分组，而且括号也没有什么特别的意义**。

**`ROLLUP(a, (b,c))` 组合列分组等价于下列组合**：

| 分组 | 说明 |
|---|---|
| `GROUP BY a, b, c` | 标准分组 |
| `GROUP BY a` | 小计 |
| `GROUP BY NULL` | 合计 |

**相比 `ROLLUP(a,b,c)` 它剔除了 `GROUP BY a,b`。**

> [!tip] 组合列分组 vs 部分 GROUP BY 的优势
> **前面的"部分 GROUP BY 扩展语句"也能剔除某些小计，但是同时将合计也去掉了；使用组合列分组剔除某些小计更加灵活，而且还能保存合计。**

#### 5.2 连接分组

**定义**：**连接分组允许在 `GROUP BY` 之后出现多个 `ROLLUP`、`CUBE`、`GROUPING SETS` 操作**，这样**分组级别更多，报表更加精细**。

**`ROLLUP(a,b), ROLLUP(c)` 相当于**：

| 分组 |
|---|
| `GROUP BY a, b, c` |
| `GROUP BY a, b` |
| `GROUP BY a, c` |
| `GROUP BY a` |
| `GROUP BY c` |
| `GROUP BY NULL` |

> [!note] 核心规律（必背）
> **实际上不管是同类型的连接分组还是不同类型的连接分组之间，最后的分组级别种类都是每个扩展分组级别种类的乘积，分组级别是笛卡尔积。**
> 例：**`ROLLUP(a,b)` 有 3 种级别，`ROLLUP(c,d,e)` 有 4 种级别 → `ROLLUP(a,b), ROLLUP(c,d,e)` 共有统计级别 3 × 4 = 12 种。**

**例**：`GROUP BY ROLLUP(a.dname, b.job), ROLLUP((to_char(b.hiredate,'yyyy')))` 有 **6 种分组级别**：

| # | 分组 |
|---|---|
| 1 | dname, job, hiredate |
| 2 | dname, job |
| 3 | dname, hiredate |
| 4 | hiredate |
| 5 | dname |
| 6 | 合计 |

**利用连接分组，CUBE 可以用 ROLLUP 转换**：

- **a. 当只有一列时，两个一样**；
- **b. 当有 n 列时，比如 `CUBE(a,b,c)` 可以转换为 `ROLLUP(a), ROLLUP(b), ROLLUP(c)` 的连接分组**，也就是**拆开转换为单列的 ROLLUP 连接分组**。**一般适用于不需要 CUBE 但是需要多种可能的组合分组。**
- **c. 连接分组一般是同类型的，不同类型的比如 `GROUP BY ROLLUP ... CUBE ...` 不常用。**

#### 5.3 重复列分组

**定义**：**重复列分组就是 `GROUP BY` 后面允许重复列**：

```sql
GROUP BY a.dname, ROLLUP(a.dname, b.job)
```

**结果**（以 dname 为例）：因为 **dname 重复，所以最后多了 3 行 `GROUP BY dname` 的分组结果**：

```text
DNAME        JOB         SUM_SAL
sales        clerk          x
sales        manager        x
sales        salesman       x
research     clerk          x
research     analyst        x
research     manager        x
accounting   clerk          x
accounting   manager        x
accounting   president      x
sales        (空)           x      ← 多出来的 GROUP BY dname
research     (空)           x      ← 多出来的 GROUP BY dname
accounting   (空)           x      ← 多出来的 GROUP BY dname
```

> [!warning] 重复列分组暴露的排序陷阱
> **上面 SQL 的计划与一般 ROLLUP 计划不同，导致小计全到最后显示。**
> 结论：**一切默认排序都是可能变化的，只有显式排序才可靠。**

#### 5.4 组合列分组的变通方式

**① 用连接符 `||` 把组合列拼起来**：

```sql
-- 原写法
SELECT a.dname, to_char(b.hiredate,'yyyy'), b.job, SUM(sal)
  FROM dept a, emp b
 WHERE a.deptno = b.deptno
 GROUP BY ROLLUP(a.dname, (to_char(b.hiredate,'yyyy'), b.job));

-- 等价写法（少显示一个列）
SELECT a.dname, to_char(b.hiredate,'yyyy')||'    '||b.job, SUM(sal)
  FROM dept a, emp b
 WHERE a.deptno = b.deptno
 GROUP BY ROLLUP(a.dname, to_char(b.hiredate,'yyyy')||'    '||b.job);
```

**② 用组合列分组达到"部分 ROLLUP / 部分 CUBE"的效果，同时还能保留合计**：

```sql
-- 部分 ROLLUP：剔除合计
GROUP BY to_char(b.hiredate,'yyyy'), a.dname, ROLLUP(b.job)
-- 改为组合列分组，保留合计行：
GROUP BY ROLLUP((to_char(b.hiredate,'yyyy'), a.dname), b.job)
```

**③ CUBE 和 ROLLUP 都可以用组合列分组转换为对应的 GROUPING SETS**：

| 原写法 | 等价 GROUPING SETS |
|---|---|
| `ROLLUP(a,b,c)` | `GROUPING SETS((a,b,c), (a,b), (a), NULL)` |
| `CUBE(a,b,c)` | `GROUPING SETS((a,b,c), (a,b), (a,c), (b,c), (a), (b), (c), NULL)` |

#### 5.5 三种分组总结

> [!note] 总结
> **组合列分组剔除某些不必要的小计、保留合计；连接分组按每个扩展分组的分组级别的笛卡尔积形式进行操作，分组种类更多更细。**
> **如果有复杂报表的需求不符合常规扩展分组功能，可以考虑使用上面 3 种分组。**

---

### 6 三个扩展分组函数：GROUPING、GROUPING_ID、GROUP_ID

#### 6.1 GROUPING 函数

**为什么需要它**：对于 `ROLLUP`、`CUBE` 等，**生成的小计或合计中，有些行的列值就会是 NULL**。结果行中的列值是 NULL，**一般意味着是对此列的小计或合计**，**但是 NULL 也有可能是原始数据存在的 NULL**，所以引入 `GROUPING` 函数专门处理扩展 GROUP BY 分组结果中 NULL 的问题。

**规则**：

| 规则 | 说明 |
|---|---|
| a. 参数 | **它只接受一个参数，且此参数来自 ROLLUP、CUBE、GROUPING SETS 中的列。** 也可以来自 GROUP BY 中但不在上述 3 个子句中的列，**但这没有意义，结果肯定都是 0** |
| b. 返回值 | **`GROUPING` 函数对于小计或合计的列返回 1，其余返回 0** |
| 用途 | **如果小计或合计列的值是 NULL，但是原始数据可能存在 NULL，则常使用 GROUPING 函数来区分最终结果行中的 NULL 是原始数据中存在的，还是小计或合计列的值** |
| 常见搭配 | **常和 `DECODE` 函数配合使用** |

**示例**：下面的报表中第 8 行和第 11 行的 `mgr` 列都是 NULL，到底哪个才是小计？

```sql
SELECT a.dname, b.mgr, SUM(sal)
  FROM dept a, emp b
 WHERE a.deptno = b.deptno
 GROUP BY ROLLUP(a.dname, b.mgr);
```

```text
DNAME        MGR       SUM_SAL
sales        7689           x
sales        7839           x
sales        (空)           x
research     7566           x
research     7839           x
research     7902           x
research     (空)           x    ← 第 8 行
accounting   (空)           x    ← 第 8（原文标注）
accounting   7783           x
accounting   7739           x
accounting   (空)           x    ← 第 11 行
(空)         (空)           x
```

**使用 GROUPING 区分**（参数为 mgr）：

```sql
SELECT a.dname, b.mgr, SUM(sal), GROUPING(mgr)
  FROM dept a, emp b
 WHERE a.deptno = b.deptno
 GROUP BY ROLLUP(a.dname, b.mgr);
```

| dname | mgr | sum_sal | GROUPING(mgr) |
|---|---|---|---|
| research | *(空)* | x | **0** ← 原始数据里 mgr 本来就是 NULL |
| research | *(空)* | x | **1** ← 小计行 |

> [!note] 结论
> **第 8 行是 0，第 11 行是 1。所以第 8 行的 mgr 列不是小计列，第 11 行才是。**

**加上 `DECODE` 让报表更好看**：

```sql
SELECT DECODE(GROUPING(a.dname), 1, '全部部门', a.dname) dname,
       DECODE(GROUPING(b.mgr),   1, '全部老板', NVL(to_char(b.mgr), '总老板')) mgr,
       SUM(sal)
  FROM dept a, emp b
 WHERE a.deptno = b.deptno
 GROUP BY ROLLUP(a.dname, b.mgr);
```

**用 GROUPING 过滤某些分组结果**（保留合计和标准分组）：

```sql
SELECT a.dname, b.job, SUM(sal)
  FROM dept a, emp b
 WHERE a.deptno = b.deptno
 GROUP BY ROLLUP(a.dname, b.mgr, b.job)
HAVING GROUPING(a.dname) = 1 OR GROUPING(b.job) = 0;
```

> [!warning] 局限性
> **这个使用 GROUPING 函数不多，因为如果过滤的分组级别比较多，会写很多 GROUPING 函数，一般使用 `GROUPING_ID` 代替。**

#### 6.2 GROUPING_ID 函数

**用途**：**它主要用来过滤分组级别和排序结果的。**

**计算规则（必背）**：

1. **它可接受多个参数**，这些参数来自 `ROLLUP`、`CUBE`、`GROUPING SETS` 中的列（来源同 `GROUPING` 函数一致）；
2. **按列从左到右顺序计算**；
3. **如果此列是分组列则为 0，如果是对此列的小计或合计则为 1**；
4. 然后**按顺序将计算结果组成二进制序列，最后转为十进制**。

**`CUBE(a,b)` 的 GROUPING_ID 结果**：

| 分组 | a | b | 二进制 | 十进制 GROUPING_ID |
|---|---|---|---|---|
| `a, b` | 0 | 0 | 00 | **0** |
| `a` | 0 | 1 | 01 | **1** |
| `b` | 1 | 0 | 10 | **2** |
| 汇总 | 1 | 1 | 11 | **3** |

> [!note] 为什么用 GROUPING_ID
> **如果使用 GROUPING 函数确定分组级别，如果列数增多，则使用 GROUPING 函数的次数增多。**
> **使用 GROUPING_ID 函数是因为它可接受多列，而且转为十进制后，每个分组级别上的值都不同，从而方便区分不同分组级别。**
> **`GROUPING_ID(column_list)` 中的 column_list 和扩展分组保持一致，那么 GROUPING_ID 值的种类必须与对应扩展分组数目一致**：
> - **`CUBE(a,b,c)` 的 `GROUPING_ID(a,b,c)` 值有 8 种**；
> - **`ROLLUP(a,b,c)` 对应的 `GROUPING_ID(a,b,c)` 的值有 4 种**。

**① 用 GROUPING_ID 过滤分组结果**（改写上面的 GROUPING 例子）：

```sql
-- 原：
GROUP BY ROLLUP(a.dname, b.mgr, b.job)
HAVING GROUPING(a.dname) = 1 OR GROUPING(b.job) = 0;

-- 改为（ROLLUP(a,b,c) 的 GROUPING_ID：标准分组=0，合计=7）：
GROUP BY ROLLUP(a.dname, b.mgr, b.job)
HAVING GROUPING_ID(a.dname, b.mgr, b.job) IN (0, 7);
```

> [!warning] 顺序要求
> **使用 GROUPING_ID 中的列的顺序一般要与扩展分组函数中列的顺序保持一致。**

**② 用 GROUPING_ID 对结果进行排序**：

- **对于扩展分组函数，比如 ROLLUP，一般它的小计是交错分布在明细之中**；**如果一个报表很长，看报表的人如何迅速找到所有小计呢？**
- 另一方面，**从 Oracle 来说，如果想要结果有序，最好使用 `ORDER BY` 操作，不管这个操作是否有默认排序**。**如果有默认排序，且 `ORDER BY` 和默认排序的顺序一样，那么 CBO 优化器就不做额外的操作。因此，增加 `ORDER BY` 操作是有备无患。**

```sql
-- ROLLUP(a.dname, b.mgr) 对应的 GROUPING_ID：
--   dname, mgr  ->  00 -> 0
--   dname       ->  10 -> 2
--   合计        ->  11 -> 3
-- 将 mgr 列的小计一起放在后面显示，位置在合计前：
SELECT ...
  FROM dept a, emp b
 WHERE a.deptno = b.deptno
 GROUP BY ROLLUP(a.dname, b.mgr)
 ORDER BY GROUPING_ID(a.dname, b.mgr);
```

#### 6.3 GROUP_ID 函数

| 要点 | 说明 |
|---|---|
| 参数 | **它是无参数函数** |
| 取值 | **第 1 次出现是 0，以后每次出现增 1** |
| 用途 | **用来过滤重复分组结果**；**`GROUP_ID` 在 SELECT 中出现意义不大，常在 `HAVING` 中使用达到过滤重复统计的目的** |

```sql
SELECT a.dname, b.job, SUM(sal), GROUP_ID()
  FROM dept a, emp b
 WHERE a.depno = b.deptno
 GROUP BY GROUPING SETS(ROLLUP(a.dname), ROLLUP(b.job));
```

```text
DNAME        JOB         SUM_SAL     GI
             CLERK          X         0
             SALESMAN       X         0
             PRESIDENT      X         0
             MANAGER        X         0
             ANALYST        X         0
ACCOUNING    (空)           X         0
RESEARCH     (空)           X         0
SALES        (空)           X         0
(空)         (空)           X         0   ← 合计第 1 次
(空)         (空)           X         1   ← 合计第 2 次
```

**剔除重复合计的方法**：

```sql
GROUP BY GROUPING SETS(ROLLUP(a.dname), ROLLUP(b.job))
HAVING GROUP_ID() = 0;
```

> [!warning] 不要用 DISTINCT 代替
> **在扩展分组中，最好使用 `GROUP_ID` 剔除重复分组级别 —— 它是 Oracle 专门设计的函数；最好不要使用 `DISTINCT`，因为它是用来剔除重复行的。**

---

## 篇二 提升 PLSQL 开发性能漫谈

> [!abstract] 本篇主线
> 七条可落地的 **PLSQL** 性能原则，按"从宏观到细节"排列：**重视解析 → 避免动态 SQL → OLTP 用绑定变量 → 关注函数调用 → 简洁为王 → 细致入微 → 分布式 HINT**。
> 一句话：**PL/SQL 的性能问题，绝大多数不是"算得慢"，而是"解析多、调用多、排序多、网络多"。**

---

### 1 重视解析

**原则**：**触发器尽量考虑内部代码过程封装。**

**目的**：**主要是为了减少解析次数。**

**反面例子**（触发器里直接写 SQL）：

```sql
CREATE OR REPLACE TRIGGER tri_1
AFTER INSERT ON test_1
FOR EACH ROW
BEGIN
    INSERT INTO test_1(depno, cnt) VALUES (:new.deptno, 1);
END;
/
```

**用 10046 事件观察**：

```sql
ALTER SESSION SET EVENTS '10046 trace name context forever, level 11';
INSERT INTO test_1 (deptno, cnt) VALUES ('ljb', 558);
INSERT INTO test_1 (deptno, cnt) VALUES ('xxb', 738);
ALTER SESSION SET EVENTS '10046 trace name context off';
```

> [!warning] 发现
> **表被插入两条数据，同时也被解析两次，解析次数过多。**

**解决方案**：**将触发器改为用过程封装的 SQL**：

```sql
CREATE OR REPLACE PROCEDURE p_tri_1(p_deptno IN NUMBER)
AS
BEGIN
    INSERT INTO test_1(depno, cnt) VALUES (p_deptno, 1);
END;
/

CREATE OR REPLACE TRIGGER tri_1
AFTER INSERT ON test_1
FOR EACH ROW
BEGIN
    p_tri_1(:new.deptno, 1);
END;
/
```

| 写法 | 插入 2 条数据的解析次数 |
|---|---|
| SQL 直接写在触发器里 | **2 次** |
| 封装成过程调用 | **1 次** |

---

### 2 避免动态 SQL

**根本区别**：

| 类型 | 编译时机 |
|---|---|
| **动态 SQL** | **在执行过程中编译** |
| **普通 SQL** | **在执行前就编译好了** |

> [!warning] 代价
> **如果过程中有大量的动态 SQL，且执行很频繁，可以预计系统将会出现大量重新编译的工作；而普通 SQL 是一次编译多次执行，因此效率很高。**

**两种常见"多余的"动态 SQL**：

| # | 现象 | 改进 |
|---|---|---|
| **第一种** | **很多无所谓使用动态 SQL 的地方**，如 `EXECUTE IMMEDIATE 'delete from test'` | **这样的语句由于 test 表名不是变量，完全可以在过程中直接执行 `DELETE FROM test` 来代替** |
| **第二种** | **很多动态 SQL 可以用改变写法的方式转换为普通 SQL**。例如，**不知道表传进来的是哪列，就必须使用动态 SQL 来判断，但还是有解决方案的** | 见下 |

**寻找等价静态语句替换动态 SQL 的机会**：

```sql
-- 动态写法（列名是变量）：
EXECUTE IMMEDIATE 'select '||p_name||' from emp where empno=:x' INTO l_value USING p_empno;

-- 静态改写（用 DECODE 替代）：
SELECT DECODE(UPPER(p_cname), 'ENAME', ename,
                             'EMPNO', empno,
                             'HIRDATE', to_char(hiredate, 'yyyyMMdd'))
  INTO l_value
  FROM emp
 WHERE emp_no = p_empno;
```

---

### 3 OLTP 中尽量使用绑定变量

**原则（明确边界）**：

| 系统 | 是否使用绑定变量 | 原因 |
|---|---|---|
| **OLAP** | **不要使用绑定变量** | OLAP 单次查询耗时长，硬解析占比小，且绑定变量会干扰优化器对倾斜数据分布的判断 |
| **OLTP** | **要用** | **此系统特点是 SQL 执行频繁，并且用时较短**，此时 **shared pool 共享池的重用执行计划减少**硬解析**所省下的时间相对就非常可观** |

> [!note] 量化直觉（原文算例）
> **如果一个查询是 1 秒，使用绑定变量变为 0.8 秒，执行 10W 次，节省 2W 秒。**

**不使用绑定变量（游标循环拼接 SQL）**：

```sql
DECLARE
  TYPE rc IS REF CURSOR;
  l_cursor rc;
BEGIN
  FOR i IN 1..500 LOOP
    OPEN l_cursor FOR
      'select x from t where x='||to_char(i);    -- ← 每次文本都不同
  END LOOP;
  CLOSE l_cursor;
END;
/
```

**使用绑定变量**：

```sql
DECLARE
  TYPE rc IS REF CURSOR;
  l_cursor rc;
BEGIN
  FOR i IN 1..500 LOOP
    OPEN l_cursor FOR
      'select x from t where x=:x' USING i;     -- ← 文本一致，只有变量不同
  END LOOP;
  CLOSE l_cursor;
END;
/
```

**为什么快（原理）**：

- **因为 SQL 语句在 shared pool 池中解析是比较复杂的，将会完成逻辑优化、物理优化、生成计划等动作。**
- **解析用时占 SQL 总用时很大比例。**
- **使用绑定变量，文本内容大体一致仅变量不一致的 SQL 语句被共享池认定是同一 SQL，可以重用游标，避免解析开销。**

**用 `V$SQL` 验证（必背证据）**：

| 场景 | `V$SQL` 中的表现 |
|---|---|
| **不使用绑定变量** | 可以看到类似 `select x from t where x = 1;`、`select x from t where x = 2` 的多条 SQL，**`executions` 字段值都是 1，表示各自执行一次** |
| **使用绑定变量** | **在 `V$SQL` 中只看到一条 `select x from t where x=:x` 的语句，`executions` 字段为 5000，表示执行了 5000 次** |

> [!warning] 不使用绑定变量的灾难性后果
> **如果系统中存在大量该类语句，或该类语句循环次数很大，那整个 shared pool 共享池将被这些语句占满；**
> **而普通的访问该语句或者正确使用绑定变量的语句，将被挤出 shared pool；**
> **最终导致每个 Oracle 的连接都使用硬解析，从而严重影响性能。**

---

### 4 关注调用（减少不必要的函数调用）

#### 4.1 减少对 `SYSDATE` 的调用

- **`SYSDATE` 函数在开发中被大量使用，但是它毕竟是函数**；
- **如果频繁使用对系统会产生一定影响（甚至在一定情况下对执行计划产生影响）**；
- **因此要有意识避免直接调用这类函数。**

#### 4.2 避免对 `MOD` 函数的调用

- **`MOD` 函数和 `SYSDATE` 类似，系统函数，性能较差，避免使用它，使用自定义逻辑往往更快。**

```sql
-- 慢：调用 MOD
BEGIN
  FOR i IN 1..1000000 LOOP
    IF MOD(i, 100) = 0 THEN
      dbms_...
    END IF;
  END LOOP;
END;
/

-- 快：自定义计数逻辑
BEGIN
  FOR i IN 1..1000000 LOOP
    j := i + 1;
    IF j = 100 THEN
      j := 0;
      dbms_...
    END IF;
  END LOOP;
END;
/
```

#### 4.3 避免 SQL 中函数调用（本篇最狠的一条）

**原则**：**在 SQL 中进行函数调用，会产生大量递归调用而影响性能。多数情况下 SQL 中的函数调用都是多余的，如果用表关联来代替函数调用，往往是更高效的。**

**例子**：用一个函数把 `sex_id` 翻译为名称：

```sql
CREATE OR REPLACE FUNCTION get_sex_name(p_id sex.sex_id%TYPE)
RETURN sex.name%TYPE
IS
  v_name sex.name%TYPE;
BEGIN
  SELECT name INTO v_name FROM sex WHERE sex_id = p_id;
  RETURN v_name;
END;
/

-- 调用方式（慢）：
SELECT sex_id, get_sex_name(sex_id) gender FROM people;
```

| 指标 | 函数调用写法 | 表关联写法 |
|---|---|---|
| **递归调用（recursive calls）** | **49994** | **0** |
| **逻辑读（consistent gets）** | **363485** | **3634** |

```sql
-- 改造后（快）：
SELECT p.sex_id, sex.name
  FROM people p, sex
 WHERE sex.sex_id = p.sex_id;
```

> [!note] 数量级结论
> 递归调用 **49994 → 0**，逻辑读 **363485 → 3634**（约 1/100）。**PL/SQL 函数被 SQL 调用时，每行都要做一次 SQL 引擎 ↔ PL/SQL 引擎的上下文切换** —— 这是"隐性杀手"。

---

### 5 简洁为王

#### 5.1 尽量用简单 SQL 替代 PL/SQL 逻辑

**`INSERT ALL`（多表插入）**：

```sql
INSERT ALL
WHEN condition THEN INSERT_INTO_CLAUSE VALUES_CLAUSE
[WHEN condition THEN] [INSERT_INTO_CLAUSE VALUES_CLAUSE]
...
[ELSE] [INSERT_INTO_CLAUSE VALUES_CLAUSE]
```

```sql
INSERT ALL
  WHEN sal > 2000 THEN
    INTO insert_all_test1 VALUES (no, name)
  WHEN sal < 2500 THEN
    INTO insert_all_test2 VALUES (no, sal)
SELECT no, name, sal FROM emp;
```

> [!tip] 语义
> **当满足什么条件时，插入到什么表中。**（注意：`WHEN sal > 2000` 和 `WHEN sal < 2500` 可以同时成立，一行可能被插入两张表。）

**用 `DECODE` 把逻辑判断直接写在表达式中**：

```sql
SELECT * FROM t WHERE DECODE(c, 0, 5-d, 1, d-5) > 0;
```

- **当 c 字段 = 0 时，取出的数据必须是 d 字段 < 5 的数据**；
- **当 c 字段 = 1 时，取出的数据必须是 d 字段 > 5 的数据**。

#### 5.2 避免不必要的排序

（原则性条款：**排序是 CPU 与临时表空间的双重开销**，能省则省。）

#### 5.3 利用 Oracle 现有功能：全局临时表

**反模式**：**在过程中使用 `CREATE TABLE temp`，随后往 temp 表中插入数据，最后执行 `TRUNCATE TABLE temp`。该 temp 表是被用来作为中间表临时数据存储的，处理完后就被删除了。**

**问题**：**该过程如果大量出现，由于并发问题，经常出现表冲突或者数据冲突的错误，执行速度也不快。**

**正解**：**只要将 `CREATE TABLE temp` 改为 `CREATE GLOBAL TEMPORARY TABLE`，也就是生成 Oracle 真正的临时表，就能解决该问题。**

| 好处 | 说明 |
|---|---|
| **会话隔离** | **无论基于会话还是事务模式，其余会话看不到这个表** |
| **并发安全** | **各个会话都可以跑这个过程，或使用同样的临时表名，绝对不会冲突** |
| **自动清理** | **会话或事务结束后，该数据自动 TRUNCATE** |

---

### 6 细致入微

#### 6.1 使用 `PLS_INTEGER` 类型

- **在 PL/SQL 2.2 版本中，Oracle 引入该类型。**
- **只要变量是整数即可使用，大多数场合可以。**
- **`PLS_INTEGER` 内部算法得到改进，使用这种数据类型性能提高。**

#### 6.2 对列是否为空要慎重设计（**NULL** 影响执行计划）

**① 等值判断的陷阱**：**如允许 id1 和 id2 字段（如字段都是 number 类型）为空的情况下，`id1 = id2` 就必须转换为 `NVL(id1, 0) = NVL(id2, 0)` 才是准确的，因为在 Oracle 中空值并不等于空值。**

> [!warning] 最关键的一点
> **除此之外，最关键一点，NULL 会影响 Oracle 执行计划。**

**案例 1：缺 `NOT NULL` 约束导致 `COUNT(*)` 走不了索引**

- **索引列明明不可能为空，却不加上 `NOT NULL` 的 check，导致 `COUNT(*)` 这种想走索引"瘦表"的方式无法用到索引。**

**案例 2：`NOT IN` 中的空值会限制 unnest 转换，导致优化器无法选择 ANTI 算法而走低效的 FILTER**

```sql
CREATE TABLE t1 AS SELECT * FROM user_objects;
CREATE TABLE t2 AS SELECT * FROM user_objects;
SET TIMING ON
SET AUTOTRACE TRACEONLY

SELECT * FROM t1
 WHERE object_id NOT IN (SELECT object_id FROM t2
                          GROUP BY object_id, object_name
                         HAVING COUNT(*) > 1);
```

**执行计划（object_id 可为空）**：

```text
SELECT STATEMENT
  FILTER
    TABLE ACCESS FULL     T1
    FILTER
      HASH GROUP BY
        TABLE ACCESS FULL   T2
```

**改造：显式排除 NULL（模仿 `NOT NULL` 约束）**

```sql
SELECT * FROM t1
 WHERE object_id NOT IN (SELECT object_id FROM t2
                          GROUP BY object_id, object_name
                         HAVING COUNT(*) > 1)
   AND object_id IS NOT NULL;
```

**执行计划（改造后）**：

```text
SELECT STATEMNT
  HASH JOIN RIGHT
    VIEW
      FILTER
        HASH GROUP BY
          TABLE ACCESS FULL   T2
    TABLE ACCESS FULL   T1
```

> [!note] 结论
> **`NOT IN` 子查询一旦可能返回 NULL，优化器就无法做 unnest 转换为 `HASH JOIN ANTI`，只能退化成逐行 `FILTER`。**
> 对策：**① 给列加 `NOT NULL` 约束；② 或显式写 `AND col IS NOT NULL`；③ 或改用 `NOT EXISTS`。**

---

### 7 分布式开发不可不知的 HINT：`DRIVING_SITE`

**两种方案**：使用分布式数据库时（同时查询本地表和远程表），一般有两种解决方案：

| 方案 | 做法 | 网络操作次数 |
|---|---|---|
| **方案 1** | **将远程表的数据取到本地，和本地表关联查询获得结果** | **1 次** |
| **方案 2** | **把本地表传到远程，然后在远程进行关联查询，将查询结果传回本地** | **2 次** |

**默认与例外**：

- **一般来说，方案 1 在本地展现，网络操作只有一次，而方案 2 有两次。因此，方案 1 更高效，也是 Oracle 默认的处理方式。**
- **但例外情况：方案 2 更高效** —— **当本地表非常小而远程表非常大，且关联后结果集非常小的情况下，方案 2 会比方案 1 更高效。**

| 场景 | 更高效方案 |
|---|---|
| **本地表和远程表差不多**，或**远程表记录少而本地表记录数很多** | **方案 1** |
| **本地表记录很小而远程表记录非常大** | **方案 2** |

**为什么需要 HINT**：**由于本地表和远程表的统计信息在不同的数据库中，因此 Oracle 不能合理地选择方案 1 或方案 2。**

```sql
SELECT /*+ driving_site(r) */ *
  FROM local_table l, remote_tab@dblink r
 WHERE l.id = r.id;
```

**执行计划**：

```text
SELECT STATEMNT
  HASH JOIN
    REMOTE                    LOCAL_TAB
    TABLE ACCESS FULL         REMOTE_TAB
```

> [!tip] 怎么判断用的是哪个方案（必背）
> **当执行计划中 `REMOTE` 对应的表名是本地表时，则表示本地表被推送到了远程数据库，是方案 2。否则是方案 1。**

---

## 篇三 数据库系统概念_中文第六版

> [!warning] 语料无有效文本 —— 无法生成笔记（如实标注，不伪造内容）
> | 项 | 说明 |
> |---|---|
> | 源文件 | 《数据库系统概念》中文第六版（PDF） |
> | 语料规模 | **667 页**（`<<<PAGE 1>>>` ~ `<<<PAGE 667>>>`） |
> | 语料字符数 | 14069，**全部为页码标记** |
> | 有效正文 | **0 行**（逐行检查：834 个非空行中，**非页码行 0 行**） |
> | 判定 | **扫描版 PDF（图片型），文本层为空，未能提取任何正文** |
> | 处理 | **本篇不生成知识要点**，符合规范"扫描版/无有效文本的文档，输出一个简短的『无法提取文本』笔记，不要伪造内容" |

> [!note] 补救建议
> 若确实需要复习这本书（Abraham Silberschatz 等著，_database system concepts_，第 6 版），需**换用带文本层的电子版**，或对扫描件做 OCR 后重新抽取语料。核心章节通常包括：
> 关系模型与关系代数、SQL、中级/高级 SQL、ER 模型、关系数据库设计（函数依赖与范式）、存储和文件结构、索引与散列、查询处理、查询优化、事务、并发控制、恢复系统。

---

## 篇四 数据库编程规范

> [!abstract] 本篇主线
> 四套规范：**书写规范 → 命名规范 → 注释规范 → 语法规范**。价值在于**减少歧义、降低维护成本、规避表结构变更带来的事故**。

---

### 1 书写规范

#### 1.1 大小写风格

- **所有数据库关键字和保留字均使用大写。**

#### 1.2 缩进风格

| # | 规则 |
|---|---|
| a | **缩进格数统一为 2/4 个，必须使用空格，不允许使用 Tab 键** —— **因为 Tab 键可能设置的空格数不一致导致布局不整齐** |
| b | **当同一条语句需要占用多行时，每行的其他关键字与第一行的关键字进行右对齐** |

```sql
SELECT username
  INTO vuserinfo      -- 与第一行右对齐
  FROM useinfo        -- 与第一行右对齐
 WHERE userid = :iuserid;   -- 与第一行右对齐
```

#### 1.3 空格及换行

| # | 规则 |
|---|---|
| a | **不允许把多个语句写在一行中，即一行只有一条语句** |
| b | **避免将复杂的 SQL 写在同一行中，建议要在关键字和谓词处换行** |
| c | **相对独立的程序块必须加空行，`BEGIN`、`END` 独立成行** |
| d | **太长的表达式应在低优先级操作符处换行，操作符或关键字放在新行之首。划分出的新行应当适当缩进。当不同类型的操作符混合时，建议使用括号隔离** |
| e | **减少控制语句的检查次数** —— 例如，**在 `IF..ELSE` 中将最常用符合条件前置以被检查到，用以减少检查次数** |

```sql
IF ( (a=b AND a=c AND a=d) OR
     (a=e AND e=f) )
THEN
  ...
END IF;
```

#### 1.4 其他书写要求

| # | 规则 | 原因 |
|---|---|---|
| a | **避免使用 `SELECT *` 语句** | **避免在表结构发生变化时程序无法识别** |
| b | **`INSERT` 语句必须给出字段列表** | **避免在表结构发生变化时发生编译错误** |
| c | **当一个 PL/SQL 或 SQL 语句中涉及多个表时，始终使用别名来限定表名和字段名** | 消除歧义 |
| d | **确保变量和参数在类型和长度上与表数据列匹配** | 见下 |

```sql
vDeptNo salary.Deptno%type;   -- ✅ 用 %TYPE 锚定列类型
-- 不要使用 varchar2(10)      -- ❌ 硬编码，表改了就不同步
```

---

### 2 命名规范

#### 2.1 关键字与保留字

- **不建议使用数据库关键字和保留字（不建议不代表不能）命名**。
- **通过以下语句查询保留字**：

```sql
SELECT * FROM v$reserved_words WHERE reserved = 'Y';   -- Y 表示完全禁止使用的
```

#### 2.2 空格

- **禁止使用带空格的名称给字段和表命名** —— **在产生数据库脚本并重新加载的时候可能会出现错误而被迫终止**。

#### 2.3 对象命名前缀表（必背）

| 对象 | 前缀 | 示例 |
|---|---|---|
| 表（table） | `tbl_` / `t_`（或不加前缀） | `userinfo` / `t_user_info` / `tbl_user_info` |
| 视图（view） | `v_` / `v` | `v_user_info` / `vuserinfo` |
| 序列（sequence） | `seq_` | `seq_user_info` |
| 簇（cluster） | `c_` | `c_user_info` |
| 触发器（trigger） | `trg_` | `trg_user_info` |
| 存储过程（procedure） | `sp_` / `p_` | `sp_user_info` / `p_user_info` |
| 函数（function） | `f_` / `fn_` | `f_user_info` / `fn_user_info` |
| 物化视图 | `mv_` | `mv_user_info` |
| 包和包体 | `pkg_` | `pkg_user_info` |
| 类和类体 | `typ_` | `typ_user_info` |
| 主键（primary key） | `pk_` | `pk_uer_info` |
| 外键（foreign key） | `fk_` | `fk_user_info_fieldname` |
| 唯一索引（unique index） | `uk_` | `uk_user_info_fieldname` |
| 普通索引（normal index） | `idx_` | `idx_user_info_fieldname` |
| 位图索引（bitmap index） | `bk_` | `bk_user_info_fieldname` |

**目的**：**除表外，其他对象的命名最好用不同的前缀区别，这可以更好的通过排序对对象进行区别。**

#### 2.4 变量命名前缀表

| 变量类型 | 前缀 | 示例 |
|---|---|---|
| 输入变量 | `i_` / `i` | `i_user_id` / `iuserid` |
| 输出变量 | `o_` / `o` | `o_user_name` / `ousername` |
| 输出输入变量 | `io_` / `io` | `io_user_name` / `iousername` |
| 普通变量 | `v_` / `v` | `v_user_id` / `vuserid` |
| 全局变量 | `gv_` / `gv` | `gv_user_id` / `gvuserid` |
| 常量 | **大写** | `PI` |
| 游标 | `cur_` | `cur_userinfo` |
| 用户自定义类型 | `type_` | `type_userinfo` |
| 保存点 | `spt_` | `spt_user_info` |

> [!warning] 变量命名红线
> **对于变量命名，禁止采用单个字符（如 i, j…），建议除了要有具体含义外，还能表明变量类型。**

---

### 3 注释规范

#### 3.1 存储过程/函数的头部注释模板

```sql
/*********************************************
名称: sp_xxx
功能描述：

修订记录：
版本号         编辑时间       编辑人          修改描述
1.0.0           2010-01-01     John            1.创建次过程
1.0.1           2010-01-02     Sandy           2.增加传入参数

入参出参描述：
iparameter1       IN varchar2(20)
iparameter2       IN varchar2(20)
iparameter3       IN varchar2(20)
iparameter4       OUT varchar2(20)

返回值描述：(主要针对函数)
0 - Success
1 - normal fail
*********************************************/
```

> [!note] 必备要素
> **存储过程、函数的注释，需要加入修改人、修改日期以及修改原因等。**

#### 3.2 其余注释规则

| # | 规则 |
|---|---|
| ① | （见上，过程/函数头部注释） |
| ② | **所有变量定义需要加注释，说明变量用途和含义** |
| ③ | **避免在一行代码或表达式中间插入注释，尽量使用 `--` 注释** |
| ④ | **对程序分支必须写注释，在程序块的结束行的右方加注释，以表明程序块结束** |
| ⑤ | **对代码的注释放在上面，对单条语句的注释放在右方相近位置** |

---

### 4 语法规范

| # | 规则 | 说明 |
|---|---|---|
| ① | **避免隐式的数据类型转换** | 隐式转换会让索引失效、结果出错（详见 **Oracle** 自动类型转换相关笔记） |
| ② | **为了兼容，使用 SQL99 标准，而不是 Oracle 官方标准** | 例：**`DECODE` 使用 `CASE WHEN` 代替，`(+)=` 右关联用 `RIGHT OUTER JOIN` 语句代替** |
| ③ | **对于复杂的 SQL（多层嵌套，带子句或相关的查询），考虑是否设计不当**；**对于复杂的 SQL 考虑程序实现，原则上遵循一句话只做一件事** | 见下方"处理优先级" |
| ④ | **原则上不要使用动态 SQL，非要用，建议使用绑定变量** | 呼应篇二第 2、3 节 |
| ⑤ | **对于常用的由客户端调用的存储过程，建议不要捕获异常，而由客户程序进行直接处理** | 避免吞掉异常 |
| ⑥ | **在存储过程中声明变量时，应集中在 `AS` 和 `BEGIN` 中间，不允许在代码中随意定义变量**；**在定义变量时，完成相同功能模块的变量放在一起，与不同模块的变量用空行隔开** | 结构清晰 |

#### 4.1 处理优先级（③ 的展开，必背排序）

```text
静态SQL            > 动态SQL
绑定变量的SQL      > 动态SQL（OLTP 中）
SQL                > PL/SQL 的过程（复杂 SQL 除外）
SQL                > 游标遍历
Oracle 函数        > 自定义函数
尽量使用 Oracle 分析函数代替同一个表多次关联
```

> [!tip] 记忆法
> **能一句 SQL 做完的，绝不写过程；能静态的，绝不动态；能绑定变量的，绝不拼接；能用分析函数的，绝不多次自关联。**

---

## 篇五 递归编程 with

> [!abstract] 本篇主线
> **`WITH` 子查询是 ANSI SQL-99 一部分，Oracle 9i 引入。11g 起支持递归 `WITH`**，它是 `CONNECT BY` 层次查询的 ANSI 标准替代写法。

---

### 1 WITH 子查询概述

| 对比项 | 内联视图 | `WITH` 子查询 |
|---|---|---|
| 定义位置 | **写在 `FROM` 后面** | **需要在引用之前定义** |
| 可引用次数 | **只能够引用一次** | **一旦定义了在整个查询的后续部分就可以按名字来反复引用** |
| 类比 | — | **很像临时表** |

- **从 11g 开始，Oracle 支持递归 `WITH`，即允许在 `WITH` 子查询的定义中对自身引用。**

### 2 递归 WITH 子查询的语法

```sql
WITH
  query_name ([c_alias [, c_alias]...]) AS (subquery)
  [search_clause]
  [cycle_clause]
  [, query_name ([c_alias [, c_alias]...]) AS (subquery) [search_clause] [cycle_clause]]...
```

| 组成 | 说明 |
|---|---|
| ① `query_name` | **是子查询的名称**，**必须在括号中把这个子查询的所有列名写出来** |
| ② `AS (subquery)` | **as 后面的就是查询语句，递归部分写在这里** |
| ③ `search_clause` | **遍历顺序子句，可以指定深度优先和广度优先遍历顺序** |
| ④ `cycle_clause` | **循环子句，用于中止遍历中出现的死循环** |
| ⑤ 其他递归语句 | **如果还有其他递归语句，定义同上** |

**`subquery` 部分由两个成员组成**（核心结构）：

| 成员 | 说明 |
|---|---|
| **anchor member（锚点）** | **用来定义递归的入口**；**锚点成员是一个 SELECT 语句，它不可以包含自身名称（query_name）**。这**相当于 `CONNECT BY` 查询中的 `START WITH`** |
| **recursive member（递归）** | **用于定义上下级关系**，**它必须包含自身名称（即 query_name），而且仅仅只能引用一次**。**递归正是体现在对自身的引用** |

> [!warning] 结构硬约束
> **anchor 和 recursive 之间必须用 `UNION ALL` 联合，且 anchor 写在 recursive 前。**

### 3 上下级关系：CONNECT BY 与递归 WITH 的对照

**① 传统 `CONNECT BY` 写法**：

```sql
SELECT empno, ename, job, mgr, deptno, LEVEL,
       SYS_CONNECT_BY_PATH(ename, '\') AS path,
       CONNECT_BY_ROOT(name) AS top_manager
  FROM emp
 START WITH mgr IS NULL
CONNECT BY PRIOR empno = mgr;
```

**② 新的递归 `WITH` 写法**：

```sql
WITH t (empno, ename, job, mgr, deptno, the_level, path, top_manager) AS
(
  -- 锚点成员（相当于 START WITH）
  SELECT empno, ename, job, mgr, deptno,
         1 AS the_level,                  -- 递归起点，第一层
         '\'||ename,                      -- 路径的第一截
         ename AS top_manager             -- 原来的 CONNECT_BY_ROOT
    FROM emp
   WHERE mgr IS NULL                      -- 原来的 START WITH 条件
  UNION ALL
  -- 递归成员（相当于 CONNECT BY）
  SELECT e.empno, e.ename, e.job, e.mgr, e.deptno,
         1 + t.the_level,                 -- 递归层次 +1，相当于 LEVEL 列
         t.path||'\'||e.ename,            -- 把新的一截路径接上
         t.top_manager                    -- 直接继承，因为每个路径的根节点只有一个
    FROM t, emp e                         -- 子查询和要遍历的表做一个连接
   WHERE e.mgr = t.empno                  -- 原来的 CONNECT BY PRIOR empno = mgr
)
SELECT * FROM t;
```

**`CONNECT BY` 元素 ↔ 递归 `WITH` 元素 对照表**：

| `CONNECT BY` | 递归 `WITH` |
|---|---|
| `START WITH mgr IS NULL` | **anchor member 的 `WHERE mgr IS NULL`** |
| `CONNECT BY PRIOR empno = mgr` | **recursive member 的 `WHERE e.mgr = t.empno`（连接条件）** |
| `LEVEL` | **自己维护的 `the_level`，递归成员里写 `1 + t.the_level`** |
| `SYS_CONNECT_BY_PATH(ename, '\')` | **自己拼接：`'\'||ename` 起步，`t.path||'\'||e.ename` 累加** |
| `CONNECT_BY_ROOT(name)` | **`top_manager`，锚点里取自身，递归成员里直接继承** |
| 遍历顺序 / 循环检测 | **`search_clause`（深度优先/广度优先）、`cycle_clause`（中止死循环）** |

> [!warning] 原文笔误（如实标注，不替原文圆过去）
> 语料给出的递归示例中，递归成员的连接条件写成了 **`WHERE e.empno = e.mgr`**，路径拼接写成了 **`t.path||'\'||e,ename`**（逗号位置异常）。
> 按语义，前者应为 **`e.mgr = t.empno`**（子节点的 mgr 指向上一层节点的 empno），后者应为 **`t.path||'\'||e.ename`**。
> 上面的示例代码已按正确语义修正；**复习时请以修正版为准，并记住原文有此笔误**。

> [!tip] 递归 WITH 相比 CONNECT BY 的优势
> 1. **符合 ANSI SQL-99 标准**，可移植性更好；
> 2. **一次定义、多处引用**（`WITH` 的通用优势）；
> 3. **`search_clause` / `cycle_clause` 提供了显式的遍历顺序控制和死循环保护**（`CONNECT BY` 要靠 `NOCYCLE` / `CONNECT_BY_ISCYCLE`）。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 多维分析报表需要哪三类结果？为什么 `UNION ALL` 性能不好？`WITH` 子句预处理为什么"不够完美"？
> 2. `ROLLUP` 指定 n 列，共有几种分组方式？（**n+1**）它的分组方向是"从左到右"还是"从右到左递减"？
> 3. `ROLLUP(a,b,c)` 的 4 种分组分别是什么？执行计划里出现什么算子说明结果有顺序？
> 4. 什么是"部分 ROLLUP"？把列移出 ROLLUP 放到 GROUP BY 里，能剔除什么？
> 5. `CUBE(n 列)` 有多少种分组？（**2ⁿ**）CUBE 与 ROLLUP 在"列顺序敏感性"上的区别？
> 6. `CUBE(dname,job)` 比 `ROLLUP(dname,job)` 多哪几行？CUBE 的执行计划里出现什么算子？（**GENERATE CUBE**）
> 7. `GROUP BY dname, CUBE(job)` 剔除了什么？
> 8. `GROUPING SETS(a,b,c)` 等价于什么？它有没有常规分组和合计？
> 9. `GROUP BY a.dname, GROUPING SETS(x, y)` 等价于哪两个 GROUP BY 的 UNION ALL？
> 10. 为什么 `GROUPING SETS(ROLLUP(a), ROLLUP(b))` 会产生两个合计行？
> 11. **ROLLUP / CUBE / GROUPING SETS 三者互相作为参数时，哪些组合允许、哪些禁止？**
> 12. 组合列分组 `ROLLUP(a,(b,c))` 等价于哪几种分组？相比 `ROLLUP(a,b,c)` 剔除了什么、保留了什么？
> 13. 连接分组的分组级别种类怎么算？（**各扩展分组级别种类的乘积 / 笛卡尔积**）`ROLLUP(a,b), ROLLUP(c,d,e)` 有多少种？（**12**）
> 14. `CUBE(a,b,c)` 怎么用 ROLLUP 连接分组转换？
> 15. 重复列分组 `GROUP BY dname, ROLLUP(dname, job)` 会多出什么行？它揭示了什么排序教训？
> 16. `ROLLUP(a,b,c)` 和 `CUBE(a,b,c)` 分别等价于哪些 `GROUPING SETS`？
> 17. `GROUPING` 函数接受几个参数、返回值规则是什么？参数来自 GROUP BY 但不在扩展分组子句中的列时结果如何？
> 18. 怎么用 `GROUPING` + `DECODE` 让小计/合计行显示成"全部部门"/"全部老板"？
> 19. `GROUPING_ID` 的计算步骤？（从左到右 → 分组列 0 / 小计合计列 1 → 二进制 → 十进制）
> 20. `CUBE(a,b)` 四种分组对应的 GROUPING_ID 分别是几？（**0 / 1 / 2 / 3**）`CUBE(a,b,c)` 的 GROUPING_ID 有几种？（**8**）`ROLLUP(a,b,c)` 呢？（**4**）
> 21. 用 `GROUPING_ID` 过滤"保留合计和标准分组"时 IN 里写什么？（**IN (0, 7)**）
> 22. `GROUP_ID` 是几个参数的函数？第 1 次出现是几？为什么不要用 `DISTINCT` 代替它？
> 23. 触发器里直接写 SQL vs 封装成过程，插入 2 条数据时解析次数各是多少？用什么事件观察？（**10046**）
> 24. 动态 SQL 和普通 SQL 的编译时机区别？举一个把动态 SQL 改写成静态 SQL 的例子（`DECODE` 替代列名变量）。
> 25. **OLTP 和 OLAP 在绑定变量上的取舍分别是什么？**为什么 OLTP 一定要用？
> 26. 不用绑定变量时 `V$SQL` 里是什么样（executions 各为 1）；用了之后是什么样（一条 SQL，executions = 5000）？
> 27. **不用绑定变量最严重的后果是什么？**（shared pool 被占满 → 正常语句被挤出 → 全部退化为硬解析）
> 28. `SYSDATE`、`MOD` 这类系统函数为什么要少用？SQL 中调用自定义函数为什么慢？
> 29. 函数调用 vs 表关联的例子中，递归调用和逻辑读各是多少？（**49994 → 0；363485 → 3634**）
> 30. `INSERT ALL` 的语法和语义？`DECODE(c, 0, 5-d, 1, d-5) > 0` 表达什么条件？
> 31. 过程里 `CREATE TABLE temp` 有什么并发问题？改成什么能解决？全局临时表的三个好处？
> 32. `PLS_INTEGER` 从哪个 PL/SQL 版本引入？有什么好处？
> 33. **允许为空时 `id1 = id2` 应该怎么写才准确？为什么？** NULL 对执行计划有什么影响？
> 34. `NOT IN` 子查询含 NULL 会导致优化器放弃什么算法、退化成什么？执行计划怎么从 FILTER 变成 HASH JOIN RIGHT ANTI？怎么改造 SQL？
> 35. 分布式查询的两种方案各是什么？网络操作次数各是多少？Oracle 默认哪个？
> 36. **什么情况下方案 2 更高效？** 用什么 HINT 指定？**怎么从执行计划判断当前用的是方案 1 还是方案 2？**
> 37. 本篇中《数据库系统概念_中文第六版》为什么没有知识点？（**扫描版，667 页，无有效文本**）
> 38. 书写规范：关键字大小写、缩进（空格 vs Tab）、一行几条语句、`BEGIN`/`END` 是否独立成行？
> 39. 为什么禁止 `SELECT *`？为什么 `INSERT` 必须给字段列表？变量类型为什么要 `%TYPE`？
> 40. 查数据库保留字用哪个视图、哪个字段值表示"完全禁止使用"？
> 41. 对象命名前缀：视图、序列、触发器、存储过程、函数、物化视图、包、主键、外键、唯一索引、普通索引、位图索引各是什么？
> 42. 变量命名前缀：输入、输出、输入输出、普通变量、全局变量、常量、游标、自定义类型、保存点各是什么？
> 43. 变量命名的红线是什么？（**禁止单字符**）
> 44. 注释规范 5 条分别是什么？存储过程头部注释必须包含哪些要素？
> 45. 语法规范：为什么要避免隐式类型转换？`DECODE` 和 `(+)=` 分别用什么 SQL99 写法替代？
> 46. **处理优先级排序**（静态 vs 动态、绑定变量 vs 动态、SQL vs PL/SQL 过程、SQL vs 游标、Oracle 函数 vs 自定义函数、分析函数 vs 多次自关联）？
> 47. 存储过程中变量声明应该放在哪里？常用的客户端调用过程要不要捕获异常？
> 48. `WITH` 子查询从哪个 Oracle 版本引入、属于哪个 SQL 标准？递归 `WITH` 从哪个版本支持？它与内联视图的核心区别？
> 49. 递归 `WITH` 的 `subquery` 由哪两个成员组成？用什么联合、谁在前？anchor 能不能引用自身名？recursive 能引用几次自身名？
> 50. `search_clause` 和 `cycle_clause` 各有什么作用？
> 51. `CONNECT BY` 的 `START WITH` / `CONNECT BY PRIOR` / `LEVEL` / `SYS_CONNECT_BY_PATH` / `CONNECT_BY_ROOT` 分别对应递归 `WITH` 里的什么？
> 52. 递归 `WITH` 示例中原文有什么笔误？正确写法应该是什么？

## 相关笔记

- **Oracle**
- **PLSQL**
- **分析函数**
- **绑定变量**
- **硬解析**
- **执行计划**
- **NULL**
- **MERGE INTO**
- **层次查询**
- **临时表**
- **全局临时表**
- **动态SQL**
- **数据库系统概念**
- **编程规范**



