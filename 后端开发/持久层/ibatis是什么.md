---
title: "ibatis是什么"
source: "63bea36f2666b62b.txt"
author: ""
tags:
  - 持久层
  - iBatis
  - MyBatis
  - ORM
  - 复习笔记
date: 2026-09-23
type: review-note
status: 精读完成
rating: 一般复习
source_chars: 756
---

# ibatis是什么

> [!abstract] 主线
> 原文用 4 句话定义了 [[iBatis]]：**它是一个数据映射器（data mapper），不是 O/RM**。区别在于 —— ORM 把「类 ↔ 表」映射，iBatis 把「SQL 语句的输入参数与输出结果 ↔ 类」映射，SQL 作为**中间层**被显式保留，因此改映射关系不必动数据模型或对象模型；同时它把 JDBC 的模板代码（尤其是嵌套 `finally` 关闭 `ResultSet/Statement/Connection`）收敛进框架。

> [!tip] 定位
> 语料仅 756 字符，是概念辨析型短文。复习目标：① 一句话说清 iBatis 与 ORM 的本质差异；② 能画出 JDBC 资源关闭的嵌套 `finally` 结构；③ 能背出 iBatis 的 4 条优点。

---

## 1. iBatis 是数据映射器（data mapper）

> [!note] 原文定义（第 1 条）
> 「ibatis 就是数据映射器（data mapper），所谓映射器层，是用于在**对象和数据库之间搬移数据**，同时保证**对象、数据库以及映射器本身都互相独立**。」

三个关键词拆解：

| 关键词 | 含义 |
|---|---|
| 搬移数据 | 负责 `[[ResultSet]] → [[POJO]]`（出）与 `POJO → [[SQL]] 参数`（入）双向搬运 |
| 三者互相独立 | 领域对象不知道数据库；数据库不知道对象；映射器（XML 中的 **SQL** + `[[resultMap]]`）是独立的一层 |
| 映射器层 | 映射关系集中在一个可修改的地方（SQL Map XML），不是散落在 Java 代码里 |

> [!warning] 名词演变
> iBatis 由 Clinton Begin 创建，2010 年更名 **[[MyBatis]]** 并迁到 Google Code / GitHub；Apache iBATIS 项目已退役。本文所说「ibatis」即今天 MyBatis 的前身，概念完全适用。

---

## 2. iBatis ≠ O/RM（最核心的辨析）

> [!note] 原文定义（第 2 条）
> 「ibatis 不同于 O/RM，它**不是把类映射为数据库表**，而是把 **SQL 语句的参数与结果（输入、输出）映射为类**。它在类和数据库表之间建立了一个**中间层（SQL）**，使得在不改变数据模型或者对象模型的情况下改变它们的映射关系成为可能。」

### 2.1 对比表

| 对比维度 | O/RM（Hibernate / [[JPA]]） | iBatis / MyBatis（Data Mapper） |
|---|---|---|
| 映射对象 | 类 ↔ 表（结构映射） | SQL 的入参/出参 ↔ 类（语句映射） |
| SQL 是否可见 | 由框架生成（HQL / Criteria 再翻译成 SQL） | **手写 SQL**，开发者完全掌控 |
| 中间层 | 无，对象与表直接对应 | 有 —— 就是那条 SQL |
| 改映射关系 | 通常需要改注解/`@Entity` 或表结构 | 只改 XML/注解里的 SQL，**数据模型与对象模型都不动** |
| 对现有库设计的侵入 | 要求表设计相对规范（主键、外键、范式） | 零假设，遗留库/存储过程同样可映射 |
| 调优方式 | 调缓存、调抓取策略，SQL 不可控 | 直接改 SQL |
| 复杂度来源 | 对象图、脏检查、级联、延迟加载 | SQL 与结果映射的维护量 |

> [!warning] 常见误区
> 「MyBatis 是半自动 ORM」这个说法**只在“它也能做对象关系映射”的意义上成立**。严格按本文定义，它是 **data mapper**：SQL 是显式的一等公民，不是被框架隐藏的实现细节。

### 2.2 「中间层 = SQL」带来的直接好处

```
对象模型  <——映射——  SQL（中间层）  ——映射——>  数据库表
```

- 同一张表可以按不同业务需要映射成不同的类/字段集合；
- 同一个类可以按不同场景映射成不同的 SQL（见第 4 条「白天事务 / 夜间批处理」）；
- 数据库改列名，只需改 SQL 与 `resultMap`，Java 字段名可以不动。

---

## 3. iBatis 替你写掉的 JDBC 模板代码

> [!note] 原文定义（第 3 条）
> 「一般情况下，使用 JDBC 时需要涉及一些公共代码，如关闭连接等，ibatis 将其简化。」

原文给出的**标准 JDBC 资源关闭写法**（逐字保留）：

```java
try {
    ...
} finally {
    try {
        if (resultSet != null)
            resultSet.close();
    } finally {
        try {
            if (prepareStatement != null)
                prepareStatement.close();
        } finally {
            if (connection != null)
                connection.close();
        }
    }
}
```

### 3.1 结构解读

| 要点 | 说明 |
|---|---|
| 关闭顺序 | `ResultSet → PreparedStatement → Connection`，**与创建顺序相反** |
| 为什么嵌套 `finally` | 保证前一步 `close()` 抛异常时，后续资源仍会被关闭（若用平铺的三行 `close()`，第一个抛异常后面两个就泄漏） |
| 每步都判空 | 防止 NPE 掩盖真实的业务异常 |
| 最内层不再嵌套 | `connection.close()` 之后没有别的资源要关，异常直接向上抛 |

> [!warning] 易错点
> - 变量名 `prepareStatement` 首字母小写属**原文笔误**（应为 `PreparedStatement` 类型、`preparedStatement` 变量名）。
> - 这个写法仍**不会**吞异常，但 `connection.close()` 抛出的异常会覆盖 `try` 块里真正的业务异常（Java 7 之后用 **try-with-resources** 的 `addSuppressed` 机制解决）。
> - iBatis/MyBatis 把这整套模板收敛进 `SqlSession` + 连接池，业务代码里不再出现 `close()`。

---

## 4. iBatis 的四条优点

> [!note] 原文第 4 条（逐条对应）

### 4.1 ① 体积小、零依赖

> 「ibatis 本身就很小，它不需要服务器或者第三方中间件，不依赖任何第三方软件。」

- 一个 JAR，跑在普通 JVM 里，**不需要 EJB 容器 / J2EE 应用服务器**；
- 与重量级 ORM（需要容器管理 `EntityManager`、二级缓存 Provider）形成对比。

### 4.2 ② 对现有设计零侵入

> 「ibatis 不会对应用程序或者数据库现有的设计产生影响，它不对数据库模型或对象模型做任何假设。」

- 不要求表有主键/外键/范式化设计 → 适合**遗留数据库**、**数据仓库**、**存储过程**场景；
- 不要求 POJO 加注解或继承基类 → 领域对象保持纯净（对比 JPA 的 `@Entity/@Column`）。

### 4.3 ③ 面向大数据集的高效特性

> 「ibatis 的某些特征使它能够高效地处理大型数据集，如**行处理器**、**获取范围结果**等。」

| 特性 | 作用 |
|---|---|
| 行处理器（RowHandler / `ResultHandler`） | **逐行回调**处理，不把百万行一次性装进 `List`，避免 OOM |
| 获取范围结果（`queryForList(..., skip, maxResults)` / MyBatis `[[RowBounds]]`） | 只取分页区间，等价于 `LIMIT` 语义 |

### 4.4 ④ 同一类的多种映射方式

> 「一个企业级系统可能在白天需要进行事务性功能，而在晚上执行批处理功能。ibatis 允许你将同一个类以多种方式映射，保证每种功能高效执行。」

- 白天 OLTP：按主键查单条，映射完整对象图，走索引；
- 夜间批处理：全表扫描 + 行处理器流式处理，只映射必要字段；
- 同一个 `Customer` 类可以有多条 `<select>`/`<resultMap>`，互不影响。

---

## 5. 易错点与原文笔误

> [!warning] 清单
> 1. **混淆 data mapper 与 ORM** —— 记住判据：SQL 是否由框架生成。
> 2. **以为 iBatis 能脱离 SQL 工作** —— 它不生成 SQL，只做参数/结果映射，SQL 必须手写。
> 3. 原文笔误（如实标注，未改动语义）：`ibaits` 应为 `ibatis`；`不依赖任务第三方软件` 应为 `不依赖任何第三方软件`；`某型特征` 应为 `某些特征`；`prepareStatement` 命名不规范。
> 4. 关闭资源的顺序**必须**与打开顺序相反，且必须放在 `finally`（或 try-with-resources）中。

---

## 复习检查清单

> [!question] 自测（合上原文能答出来才算过关）
> 1. iBatis 官方定位的词是什么？它与 O/RM 的本质区别用一句话怎么说？
> 2. 「中间层」在 iBatis 里指的是什么？它带来什么好处？
> 3. O/RM 映射的是哪两端？iBatis 映射的是哪两端？
> 4. 标准 JDBC 关闭三个资源的顺序是什么？为什么要嵌套 `finally` 而不是平铺三行 `close()`？
> 5. 为什么每步 close 前都要判空？
> 6. iBatis 的四条优点分别是什么？
> 7. 「行处理器」解决什么问题？「获取范围结果」对应今天的什么机制？
> 8. 同一个类以多种方式映射，典型业务场景是哪两个？
> 9. iBatis 与今天哪个框架是同一回事？更名发生在哪一年？
> 10. 为什么 iBatis 特别适合遗留数据库/存储过程？

## 相关笔记

- [[iBatis]]
- [[ibatis]]
- [[Ibatis框架之系统架构与映射原理]]
- [[MyBatis]]
- **ORM**
- [[JPA]]
- **数据映射器**
- [[JDBC]]
- **SqlSession**
- **POJO**
- **resultMap**
- **ResultSet**
- **RowBounds**
- **SQL**
- [[事务]]
- [[ibatis最佳实践]]
