---
title: Java JDBC
source: "14b832caf0a15ff8.txt; ed8cb874f109d250.txt; 32537d813e1c63d4.txt; e71f50d3041c4b5c.txt"
author: ""
tags:
  - 后端开发
  - Java
  - JDBC
  - 数据库
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 33951
---

# Java JDBC

> [!abstract] 全文主线
> 本合集从 JDBC 基本调用链出发，逐步覆盖 `Statement/PreparedStatement`、事务、异常警告、常见连接池、批处理、可滚动/可更新 ResultSet、元数据、保存点、隔离级别，以及 `Connection` 与 `DriverManager` 的规范语义。复习重点是资源边界、参数化 SQL、事务状态恢复和驱动能力检查。

> [!note] 四份语料
> 第 1 章基本知识；第 1 章常用数据库连接池对比（独立语料沿用原编号）；第 2 章高级知识；第 3 章 Connection & Driver。

---

## 第1章 基本知识

### 1. JDBC 基础流程

经典调用顺序：

```text
加载驱动 → DriverManager.getConnection()
        → Connection.createStatement()/prepareStatement()
        → executeQuery()/executeUpdate()
        → 遍历 ResultSet
        → 逆序关闭 ResultSet/Statement/Connection
```

原文示例核心：

```java
Class.forName("oracle.jdbc.driver.OracleDriver");
Connection conn = DriverManager.getConnection(
    "jdbc:oracle:thin:@<host>:1521:<sid>", "<user>", "<password>");

Statement stmt = conn.createStatement();
stmt.executeUpdate(
    "INSERT INTO COFFEES VALUES ('Espresso', 150, 9.99, 0, 0)");

ResultSet rs = stmt.executeQuery(
    "SELECT COF_NAME, PRICE FROM COFFEES");
while (rs.next()) {
    String nameByLabel = rs.getString("COF_NAME");
    String nameByIndex = rs.getString(1);
    float priceByLabel = rs.getFloat("PRICE");
    float priceByIndex = rs.getFloat(2);
}
```

| API | 用途 | 返回 |
|---|---|---|
| `Class.forName(driverClass)` | 旧式显式注册 JDBC Driver | `Class<?>` |
| `DriverManager.getConnection(url,user,password)` | 让已注册驱动识别 URL 并建连接 | `Connection` |
| `Statement.executeQuery(sql)` | 执行 `SELECT` | `ResultSet` |
| `Statement.executeUpdate(sql)` | 执行 INSERT/UPDATE/DELETE 或 DDL | 影响行数；DDL 常为 0 |
| `ResultSet.next()` | 游标从“首行之前”移动到下一行 | 有有效行则 true |

`ResultSet` 列索引从 **1** 开始，表示结果集投影列顺序而非表结构顺序。按索引读取通常省去 label 到 index 的查找；按列名更易读。

`java.sql.Types` 定义 JDBC SQL 类型。`getString()`、`getFloat()`、`getInt()` 等执行 SQL→Java 转换；虽然驱动可能把 VARCHAR 尝试转 int，仍应优先使用与 SQL 类型匹配的 getter。

> [!warning] 原示例问题
> 1. 同一作用域重复声明 `Statement stmt`，代码无法编译；应复用或使用不同变量名。
> 2. 原示例未关闭 `ResultSet`、`Statement`，会泄漏资源。
> 3. JDBC-ODBC bridge `sun.jdbc.odbc.JdbcOdbcDriver` 是旧 JDK 技术，不应作为现代通用方案。
> 4. 连接信息不应硬编码；笔记已将原文主机与凭据替换为占位符。

更安全的资源结构：

```java
try (Connection conn = dataSource.getConnection();
     PreparedStatement ps = conn.prepareStatement(
         "SELECT COF_NAME, PRICE FROM COFFEES");
     ResultSet rs = ps.executeQuery()) {
    while (rs.next()) {
        String name = rs.getString(1);
        float price = rs.getFloat(2);
    }
}
```

### 2. PreparedStatement

参数占位符从 **1** 开始，使用类型匹配的 setter：

```java
PreparedStatement updateSales = conn.prepareStatement(
    "UPDATE COFFEES SET SALES = ? WHERE COF_NAME = ?");
updateSales.setInt(1, 75);
updateSales.setString(2, "Espresso");
int rows = updateSales.executeUpdate();
```

- 调用 `setXxx()` 后，参数值一直保留到再次设置或 `clearParameters()`。
- 可重复执行同一个 PreparedStatement，只更新变化参数。
- `executeUpdate()` 对 DML 返回影响行数；对 DDL 返回 0。

```java
int[] sales = {175, 150, 60, 155, 90};
String[] coffees = {
    "Colombian", "French_Roast", "Espresso",
    "Colombian_Decaf", "French_Roast_Decaf"
};
for (int i = 0; i < coffees.length; i++) {
    updateSales.setInt(1, sales[i]);
    updateSales.setString(2, coffees[i]);
    System.out.println(updateSales.executeUpdate());
}
```

> [!note] PreparedStatement 的三个价值
> SQL 与数据分离、参数类型转换明确、语句可复用；参数化还避免把用户输入拼进 SQL 所导致的 **SQL注入**。

> [!warning] 参数残留
> `clearParameters()` 后所有占位符都需重新赋值；不清空时则必须确认复用所需参数已按本轮业务更新，避免沿用上一轮值。

### 3. 事务

Connection 默认 `autoCommit=true`；一条语句“完成”时自动提交。多条语句必须原子化时关闭自动提交：

```java
boolean oldAutoCommit = conn.getAutoCommit();
try {
    conn.setAutoCommit(false);

    try (PreparedStatement sales = conn.prepareStatement(
             "UPDATE COFFEES SET SALES = ? WHERE COF_NAME = ?");
         PreparedStatement total = conn.prepareStatement(
             "UPDATE COFFEES SET TOTAL = TOTAL + ? WHERE COF_NAME = ?")) {
        sales.setInt(1, 50);
        sales.setString(2, "Colombian");
        sales.executeUpdate();

        total.setInt(1, 50);
        total.setString(2, "Colombian");
        total.executeUpdate();
    }
    conn.commit();
} catch (SQLException e) {
    conn.rollback();
    throw e;
} finally {
    conn.setAutoCommit(oldAutoCommit);
}
```

| 操作 | 语义 |
|---|---|
| `setAutoCommit(false)` | 后续语句进入显式事务 |
| `executeUpdate()` | SQL 在事务中执行，但结果尚未提交 |
| `commit()` | 提交当前事务的全部变更 |
| `rollback()` | 撤销当前事务未提交变更 |

> [!warning] 原文表述错误
> 原文称执行 `commit()` 后“当前事务的所有语句才执行”。实际 SQL 在 `executeUpdate()` 时执行；`commit()` 决定事务变更是否最终提交。

> [!warning] 连接状态必须恢复
> 原示例只在成功路径 `setAutoCommit(true)`，异常回滚后未恢复。连接来自连接池时，污染的 `autoCommit=false` 会影响下一借用者；应在 `finally` 恢复旧值。

### 4. 异常写法

`SQLException` 可形成链，必须沿 `getNextException()` 全部记录：

```java
catch (SQLException e) {
    for (SQLException x = e; x != null; x = x.getNextException()) {
        System.out.println("Message: " + x.getMessage());
        System.out.println("SQLState: " + x.getSQLState());
        System.out.println("ErrorCode: " + x.getErrorCode());
    }
}
```

| 字段 | 含义 | 原文样例 |
|---|---|---|
| `getMessage()` | 驱动/数据库错误文本 | Oracle ORA-01422 等 |
| `getSQLState()` | X/Open/SQL 标准状态码 | `21000` |
| `getErrorCode()` | 驱动厂商错误码 | `1422` |
| `getNextException()` | 同一失败中的下一 SQLException | 逐项遍历 |

> [!note] 诊断原则
> SQLState 用于跨驱动分类，vendor code 用于数据库特定定位；只打印 `getMessage()` 会丢失结构化错误信息和异常链。

### 5. 警告信息

`SQLWarning` 是 `SQLException` 子类，但警告不终止正常执行；它表示某些结果未完全按预期产生。常见 `DataTruncation` 的 SQLState 为 **`01004`**，指示读/写时列或参数被截断。

```java
ResultSet rs = stmt.executeQuery("SELECT COF_NAME FROM COFFEES");
while (rs.next()) {
    String name = rs.getString("COF_NAME");
    for (SQLWarning w = rs.getWarnings();
         w != null;
         w = w.getNextWarning()) {
        System.out.println(w.getMessage());
        System.out.println(w.getSQLState());
        System.out.println(w.getErrorCode());
    }
}
```

- `Connection`、`Statement`（含 PreparedStatement/CallableStatement）和 `ResultSet` 都可通过 `getWarnings()` 取警告链。
- 一次只返回链首，后续用 `getNextWarning()`。
- 执行下一条语句会清空前一条语句的警告，因此必须及时读取。

> [!warning] 原文笔误
> 语料把 Statement 子类型写成“PreparedStatement 和 PreparedStatement”，应有重复；JDBC 的另一常见子类型是 `CallableStatement`。

## 第1章 常用数据库连接池对比

> [!abstract] 本章主线
> 连接池把物理连接的创建/销毁从每次业务调用中移出，并通过借出、校验、归还和淘汰管理连接生命周期。语料重点比较 c3p0、DBCP、Tomcat JDBC Pool、Druid，并从并发模型、PSCache、LRU、故障连接剔除和监控扩展选型。

> [!warning] 时效边界
> 本章包含 c3p0 0.9.5.2、Spring Boot 1.5.x/2.x、Oracle 10 驱动等历史结论。它们用于理解当时选型，不代表当前版本默认值或性能排名；升级时必须以项目依赖和实测为准。

### c3p0

- 支持 DataSource、**JNDI** 绑定和 JDBC 标准扩展；原文称 0.9.5 起完整支持 JDBC 4。
- 可把传统 `DriverManager` 驱动适配为 `javax.sql.DataSource`。
- 可透明池化 DataSource 的 `Connection` 与 `PreparedStatement`，既可包装传统驱动，也可包装非池化 DataSource。

原文列出的实现特征：

1. DataSource 可引用、可序列化，适合绑定命名服务。
2. 归还 Connection/Statement 时清理关联 Statement 与 ResultSet，避免只回收 Connection 导致资源耗尽。
3. 使用 JavaBean 风格、无参构造器及 JDBC 2/3 内部接口，例如 `ConnectionPoolDataSource`、`PooledConnection` 和连接事件。
4. 可与兼容的第三方实现组合，但外部 `ConnectionPoolDataSource` 未必支持全部 c3p0 功能。

原文版本依赖：

| 数据库 | jar |
|---|---|
| 非 Oracle | `c3p0-0.9.5.2.jar` + `mchange-commons-java-0.2.11.jar` |
| Oracle | 上述两者 + `c3p0-oracle-thin-extras-0.9.5.2.jar` |

原文批评点：约 120 个类、超过 230 个 `synchronized` 块/方法、大量 `wait()/notifyAll()`，存在死锁口碑；基准测试靠后；默认 `getConnection()` 不测试连接可用性。

#### 数据源创建

> [!warning] 语料缺失
> 原文只有“数据源创建”标题，没有保留配置或代码，无法提炼 c3p0 的具体属性。

### DBCP

- Apache Commons DBCP 的池机制依赖 **Apache Commons Pool**，不是完全独立实现。
- 旧版单独使用通常需要 `commons-dbcp.jar` 与 `commons-pool.jar`，二者版本必须匹配。
- DBCP 2.x 引入新线程模型，稳定性和性能较 1.x 改善。
- 原文给出的 Spring Boot 自动选择顺序：
  - 1.5.x：Tomcat Pool → HikariCP → Commons DBCP → Commons DBCP2。
  - 2.x：HikariCP → Tomcat Pool → Commons DBCP2。

> [!warning] 默认顺序不是永久契约
> 上述顺序只对应原文所列 Spring Boot 版本；不能外推到其他版本或存在自定义依赖的项目。

### Tomcat JDBC Pool

Tomcat 在长期使用 DBCP 1.x、尚未等到 2.x 改进期间开发 JDBC Pool，官方定位是替代旧 DBCP。

| 设计点 | 原文说明 |
|---|---|
| 并发 | 避免 DBCP 1.x 借还对象时锁住整个池；此批评不适用于 DBCP 2.x |
| 复杂度 | 核心约 8 个类，对比 DBCP 的 60+ 类 |
| 异步取连接 | 无需为池本身增加额外线程 |
| 日志 | 作为 Tomcat 模块，依赖 Tomcat JULI |
| 底层连接 | 使用 `javax.sql.PooledConnection` |
| 等待公平性 | 池空时让线程等待，连接归还后唤醒合适等待线程，减少饥饿 |
| JRE 兼容 | 原文称 DBCP 静态接口可能因 JRE/版本不匹配触发 `NoSuchMethodException` |

> [!note] 对比边界
> 本节主要针对 Commons DBCP **1.x**；语料两次强调锁竞争与性能批评不适用于 DBCP 2.x。

### Druid

Druid 由三部分构成：

1. 基于 Filter-Chain 的插件体系。
2. `DruidDataSource` 连接池。
3. SQL Parser。

| 能力 | 组件/做法 |
|---|---|
| SQL 性能监控 | `StatFilter` 统计执行性能 |
| 密码处理 | `DruidDriver`/`DruidDataSource` 支持 `PasswordCallback` |
| SQL 执行日志 | `LogFilter`，支持 Commons Logging、Log4j、JDK Log |
| JDBC 扩展 | 自定义 Filter 插入 JDBC 调用链 |

> [!warning] 密码安全
> 支持 `PasswordCallback` 不等于密码自动安全。仍应避免明文写入版本库，并明确密钥来源、访问权限与轮换策略。

### 主流数据库连接池对比

#### 性能对比

原文列出 c3p0、DBCP2、Tomcat、Vibur、Hikari，并称 **HikariCP** 在当时基准中性能领先。

> [!warning] 基准结论必须复测
> 连接池性能受数据库、网络、池大小、校验 SQL、超时、竞争线程数影响；不能脱离工作负载只按旧排名选型。

#### 代码复杂度

> [!warning] 语料缺失
> 本节只有标题，没有具体表格或数据；已知数字仅有 c3p0 约 120 类、230+ 同步点，Tomcat JDBC Pool 核心约 8 类。

#### 功能对比

| 维度 | 价值 | 原文结论 |
|---|---|---|
| LRU | 优先保留近期连接；Oracle 中一个 Connection 对应服务端进程，合理复用利于优化 | 重要性能指标 |
| PSCache | 缓存 PreparedStatement | Oracle 参数 SQL 开关缓存可能差一个数量级 |
| PSCache Oracle 优化 | 降低 Oracle 10 驱动启用 PSCache 后的内存 | 原文称仅 DruidDataSource 提供专项优化 |
| ExceptionSorter | 识别不可恢复连接错误并立即从池中剔除 | 原文称 JBossDataSource 与 Druid 提供 |

> [!warning] 原文疑似笔误与过期结论
> 原文将 Oracle 优化方法写为 `EnterImplicitCache`，未给出完整类名/签名，无法确认；“只有某连接池支持”的结论也具有强版本依赖，应在实际版本中核验。

## 第2章 高级知识

> [!abstract] 本章主线
> JDBC 高级能力不是所有 Driver 都支持：创建前用 `DatabaseMetaData.supportsXxx()` 探测，创建后再用 ResultSet 自身属性确认。核心主题包括滚动/更新游标、批处理、保存点、生成键、元数据、提交后的游标保持性及连接/断开式 RowSet。

### 可滚动 ResultSet：`testScrollable`

创建 Statement 时两个参数顺序固定为“结果集类型、并发性”：

```java
Statement stmt = conn.createStatement(
    ResultSet.TYPE_SCROLL_INSENSITIVE,
    ResultSet.CONCUR_READ_ONLY);
ResultSet rs = stmt.executeQuery(
    "SELECT COF_NAME, PRICE FROM COFFEES");
```

| 类型常量 | 数值 | 游标能力 | 对其他会话修改的可见性 | 成本 |
|---|---:|---|---|---|
| `TYPE_FORWARD_ONLY` | 1003 | 仅向前，默认 | 不适用滚动重读 | 通常最快 |
| `TYPE_SCROLL_INSENSITIVE` | 1004 | 前后、随机、首尾 | 不敏感 | 原文描述为缓存完整结果，数据量大慎用 |
| `TYPE_SCROLL_SENSITIVE` | 1005 | 前后、随机、首尾 | 敏感 | 原文描述为缓存 rowid 并二次查询，成本最高 |

并发性常量：

| 常量 | 数值 | 能力 |
|---|---:|---|
| `CONCUR_READ_ONLY` | 1007 | 只读，默认 |
| `CONCUR_UPDATABLE` | 1008 | 通过 ResultSet 更新数据库 |

先检查驱动：

```java
DatabaseMetaData meta = conn.getMetaData();
boolean scroll = meta.supportsResultSetType(
    ResultSet.TYPE_SCROLL_SENSITIVE);
boolean update = meta.supportsResultSetConcurrency(
    ResultSet.TYPE_SCROLL_SENSITIVE,
    ResultSet.CONCUR_UPDATABLE);
```

请求某类型不代表一定得到；创建后用 `rs.getType()`、`rs.getConcurrency()` 验证实际降级结果。

游标 API：

```java
rs.afterLast();
while (rs.previous()) { /* 从末行向前 */ }
rs.absolute(1);   // 第一行
rs.absolute(-1);  // 倒数第一行
rs.relative(1);   // 相对当前位置向后 1 行
int row = rs.getRow();
```

类似定位方法还有 `first()`、`last()`、`beforeFirst()`。原文建议用 `setFetchSize(1)` 或 `refreshRow()` 观察外部修改，但敏感性与刷新实现都由驱动决定。

> [!warning] 原文实现描述不能当 JDBC 保证
> `TYPE_SCROLL_INSENSITIVE` 一定缓存全部实体、`TYPE_SCROLL_SENSITIVE` 一定缓存 rowid、删除行仍可读等只是原文描述的实现策略，不是 JDBC 对所有驱动的强制算法。

> [!warning] 空结果判断错误
> 原文称空结果集上 `isAfterLast()` 返回 true；JDBC 语义通常是结果集无行时 `isBeforeFirst()` 与 `isAfterLast()` 都返回 false。读取列前应确认游标确实位于有效行。

### 可更新 ResultSet：`testUpdateResultSet`

```java
Statement stmt = conn.createStatement(
    ResultSet.TYPE_SCROLL_SENSITIVE,
    ResultSet.CONCUR_UPDATABLE);
ResultSet rs = stmt.executeQuery(
    "SELECT COF_NAME, PRICE FROM COFFEES");

rs.last();
rs.updateFloat("PRICE", 11.99f);
// rs.cancelRowUpdates(); // updateRow 前取消
rs.updateRow();
```

- 必须请求 `CONCUR_UPDATABLE`，滚动类型不是硬性要求但常一并使用。
- 查询通常需满足驱动的可更新条件；原文要求选出主键列。
- `updateXxx()` 只更新行缓冲，移动游标前必须 `updateRow()`，否则丢失变更。
- `11.99f` 中 `f` 必须保留，否则字面量是 double，不能传给 `updateFloat`。

插入行：

```java
rs.moveToInsertRow();
rs.updateString("COF_NAME", "Kona");
rs.updateFloat("PRICE", 10.99f);
rs.insertRow();
rs.moveToCurrentRow();
```

- insert row 是与查询行分离的特殊缓冲行。
- `insertRow()` 前移动离开会丢失待插数据。
- 未设置的可空列插入 null；非空列未设置会在 `insertRow()` 抛 `SQLException`。
- 只能写 ResultSet 投影中存在的列。

删除：

```java
rs.absolute(4);
rs.deleteRow();
```

某些驱动会以空行保留删除位置，ResultSet 行数未必立即变化。

### 批量更新：`testBatchUpdate`

用 `DatabaseMetaData.supportsBatchUpdates()` 探测驱动能力。语料写作 `supportsBatchUpdate()`，标准方法名通常为复数 `supportsBatchUpdates()`。

Statement 批处理：

```java
conn.setAutoCommit(false);
try (Statement stmt = conn.createStatement()) {
    stmt.addBatch("INSERT INTO COFFEES VALUES('Amaretto',49,9.99,0,0)");
    stmt.addBatch("INSERT INTO COFFEES VALUES('Hazelnut',49,9.99,0,0)");
    int[] counts = stmt.executeBatch();
    conn.commit();
} catch (BatchUpdateException e) {
    int[] completed = e.getUpdateCounts();
    conn.rollback();
    throw e;
}
```

批列表可含 INSERT、UPDATE、DELETE、DDL，不能含返回 ResultSet 的 SELECT；按 `addBatch()` 顺序执行。`clearBatch()` 清空待执行命令。

PreparedStatement 批处理复用 SQL，仅累计参数组：

```java
PreparedStatement ps = conn.prepareStatement(
    "INSERT INTO COFFEES VALUES(?, ?, ?, ?, ?)");
ps.setString(1, "Amaretto");
ps.setInt(2, 49);
ps.setFloat(3, 9.99f);
ps.setInt(4, 0);
ps.setInt(5, 0);
ps.addBatch();

ps.setString(1, "Hazelnut");
ps.addBatch(); // 其余参数沿用上一组
int[] counts = ps.executeBatch();
```

> [!warning] 原示例事务错误
> 原文捕获 `BatchUpdateException` 后仍无条件 `commit()`，会提交批中已成功的部分。若目标是原子批次，应在异常路径 `rollback()`，并检查 `getUpdateCounts()` 仅用于诊断已执行状态。

### Savepoint：`testSavepoint`

```java
conn.setAutoCommit(false);
stmt.executeUpdate("INSERT INTO COFFEES VALUES('aaa',49,9.99,0,0)");
Savepoint sp = conn.setSavepoint();
conn.rollback(sp);
stmt.executeUpdate("INSERT INTO COFFEES VALUES('bbb',49,9.99,0,0)");
conn.commit();
```

> [!warning] 原文对保存点的解释错误
> `setSavepoint()` **不会提交**保存点之前的语句；`rollback(sp)` 只撤销保存点之后的变更。该示例在创建保存点后立即回滚，没有撤销 `aaa`，最终 `commit()` 会提交 `aaa` 和 `bbb`。

保存点是 JDBC 3.0 能力，应先检查 `DatabaseMetaData.supportsSavepoints()`。

### 自动生成主键：`testGeneratedKey`

```java
boolean supported = conn.getMetaData().supportsGetGeneratedKeys();
PreparedStatement ps = conn.prepareStatement(
    insertSql, Statement.RETURN_GENERATED_KEYS);
ps.executeUpdate();
try (ResultSet keys = ps.getGeneratedKeys()) {
    while (keys.next()) {
        Object key = keys.getObject(1);
    }
}
```

主键可能由一列或多列组成。也可明确列名/列索引：

```java
String[] generatedColumns = {"ORDER_ID"};
PreparedStatement byName = conn.prepareStatement(sql, generatedColumns);

int[] generatedIndexes = {1};
PreparedStatement byIndex = conn.prepareStatement(sql, generatedIndexes);
```

> [!warning] Oracle 结论有版本性
> 原文称 Oracle 总返回 ROWID，表自定义主键时需传列名；这是驱动/版本行为，应以实际 Oracle JDBC Driver 测试为准。

### ResultSetMetaData：`testResultSetMetaData`

```java
ResultSetMetaData m = rs.getMetaData();
for (int i = 1; i <= m.getColumnCount(); i++) {
    String label = m.getColumnLabel(i);
    int jdbcType = m.getColumnType(i);       // java.sql.Types 值
    String dbType = m.getColumnTypeName(i);  // DBMS 类型名
    String javaClass = m.getColumnClassName(i);
    String table = m.getTableName(i);
    boolean caseSensitive = m.isCaseSensitive(i);
    boolean writable = m.isWritable(i);
    int nullable = m.isNullable(i);
    int displaySize = m.getColumnDisplaySize(i);
}
```

| 元数据 | 意义 |
|---|---|
| `getColumnLabel()` | 查询结果标签/别名 |
| `getColumnType()` | `java.sql.Types` 数值 |
| `getColumnTypeName()` | 数据库类型名，如 NUMBER |
| `getColumnClassName()` | Java 映射类名 |
| `getTableName()` | 来源表 |
| `isNullable()` | `columnNoNulls=0`、`columnNullable=1`、`columnNullableUnknown=2` |

原文建议除 BLOB、CLOB、ARRAY 等 SQL99 类型外可用 `getString()` 统一展示；要保留任意类型则用 `getObject()`。

> [!warning] 原示例索引错误
> 循环变量是 `i`，但原代码调用 `rsmd.getTableName(1)`，会让所有列都报告第 1 列来源表；应写 `getTableName(i)`。

### DatabaseMetaData：`testDataBaseMetaData`

按返回类型组织大量 API：

| 返回类型 | 代表 API | 用途 |
|---|---|---|
| `String` | `getSQLKeywords()` | 非 SQL92 关键字，逗号分隔 |
| `String` | `getStringFunctions()`、`getNumericFunctions()`、`getTimeDateFunctions()` | 驱动支持的函数 |
| `int` | `getMaxColumnNameLength()` | 列名最大长度 |
| `int` | `getMaxConnections()`、`getMaxStatements()` | 上限；0 表示无限或未知 |
| `boolean` | `supportsSavepoints()` 等 | 能力探测 |
| `ResultSet` | `getTableTypes()`、`getTypeInfo()`、键元数据 | 返回结构化元数据 |

`getTableTypes()` 常见值：`TABLE`、`VIEW`、`SYSTEM TABLE`、`GLOBAL TEMPORARY`、`LOCAL TEMPORARY`、`ALIAS`、`SYNONYM`。

`getTypeInfo()` 关键列：

- `TYPE_NAME`：数据库类型名。
- `DATA_TYPE`：对应 `java.sql.Types`。
- `CREATE_PARAMS`：创建该类型所需参数。
- `NULLABLE`：0 不可空、1 可空、2 未知。
- `CASE_SENSITIVE`：是否区分大小写。

主键：

```java
ResultSet pk = dbmd.getPrimaryKeys(null, null, "SUPPLIERS");
// TABLE_SCHEM, TABLE_NAME, COLUMN_NAME, KEY_SEQ, PK_NAME
```

外键：

```java
ResultSet fk = dbmd.getImportedKeys(null, null, "COFFEESFK");
// PKTABLE_NAME, PKCOLUMN_NAME, FKTABLE_NAME, FKCOLUMN_NAME,
// UPDATE_RULE, DELETE_RULE
```

`getImportedKeys` 以“引用外键的表”为输入；`getExportedKeys` 以“被其他表引用的主键表”为输入。`DatabaseMetaData.importedKeyRestrict` 数值为 1，表示主键被引用时限制更新/删除。

> [!warning] 原文笔误
> `getExportedKeys(..., SUPPLIERS)` 中表名缺少字符串引号；“被引用外键的表明”应为“被引用主键的表名”。

### ResultSet Holdability：`testAdvancedFeature`

| 常量 | 提交后的 ResultSet |
|---|---|
| `HOLD_CURSORS_OVER_COMMIT` | 保持打开 |
| `CLOSE_CURSORS_AT_COMMIT` | 关闭 |

```java
DatabaseMetaData meta = conn.getMetaData();
if (meta.supportsResultSetHoldability(
        ResultSet.HOLD_CURSORS_OVER_COMMIT)) {
    Statement stmt = conn.createStatement(
        ResultSet.TYPE_SCROLL_INSENSITIVE,
        ResultSet.CONCUR_READ_ONLY,
        ResultSet.HOLD_CURSORS_OVER_COMMIT);
    ResultSet rs = stmt.executeQuery("SELECT * FROM COFFEES");
    conn.commit();
    while (rs.next()) { /* 提交后继续读取 */ }
}
```

原文称 Oracle 默认保持游标且不支持 `CLOSE_CURSORS_AT_COMMIT`；该结论需按具体驱动版本核验。

### ParameterMetaData：`testParameterMetaData`

```java
PreparedStatement ps = conn.prepareStatement(
    "UPDATE COFFEES SET SALES = ? WHERE COF_NAME = ?");
ParameterMetaData pmd = ps.getParameterMetaData();
int count = pmd.getParameterCount(); // 2
```

可查询 `getPrecision(i)`、`getScale(i)`、`isSigned(i)`、`getParameterType(i)`、`getParameterTypeName(i)`；原文说明当时 Oracle 不支持示例中的部分方法。

> [!note] Precision 语义
> 数值是最大精度，字符是字符长度，日期时间是字符串表示长度，二进制/ROWID 是字节长度；不可用时返回 0。

### RowSet：`testRowSet`

`RowSet` 是 JavaBean 化的表格数据对象，可让网络传输与离线操作更方便。

| 子接口 | 连接方式 | 特点 |
|---|---|---|
| `JdbcRowSet` | 联机 | 包装 ResultSet，持续持有连接 |
| `CachedRowSet` | 离线 | 数据缓存在内存，不适合大结果集 |
| `WebRowSet` | 离线 | 在 CachedRowSet 基础上读写 XML，适合 Web Service |
| `FilteredRowSet` | 离线 | 只暴露满足过滤条件的子集 |
| `JoinRowSet` | 离线 | 合并来自不同 RowSet/数据源的数据 |

原文示例流程：

```java
CachedRowSetImpl rows = new CachedRowSetImpl();
rows.setType(ResultSet.TYPE_SCROLL_SENSITIVE);
rows.setConcurrency(ResultSet.CONCUR_UPDATABLE);
rows.setCommand("SELECT * FROM COFFEES");
rows.setUrl("jdbc:oracle:thin:@<host>:1521:<sid>");
rows.setUsername("<user>");
rows.setPassword("<password>");
rows.setTransactionIsolation(Connection.TRANSACTION_READ_COMMITTED);
rows.addRowSetListener(new Projector());
rows.execute(); // 连接、执行、填充、断开

rows.absolute(5);
rows.updateFloat(3, 10.49f);
rows.updateRow();   // 先改 RowSet 内存副本
rows.acceptChanges(); // 再回写数据库
```

离线 RowSet 为保持断开工作，必须在内存中保存数据、列元数据和内部状态。即使底层 Driver/ResultSet 不支持滚动更新，具体 RowSet 实现也可能在内存层提供这些能力。

事件监听：

```java
class Projector implements RowSetListener {
    public void rowSetChanged(RowSetEvent e) { }
    public void rowChanged(RowSetEvent e) { }
    public void cursorMoved(RowSetEvent e) { }
}
```

| 事件 | 触发 |
|---|---|
| `rowSetChanged` | 整体内容改变，如 `execute()` 重新填充 |
| `rowChanged` | 某行插入、更新、删除 |
| `cursorMoved` | 游标移动，如 `next()`、`absolute()` |

> [!warning] 实现类与凭据
> `CachedRowSetImpl` 是语料中的具体实现；现代代码宜通过标准 RowSet 工厂取得实现。原文硬编码了内网地址与账号密码，笔记已替换为占位符，生产代码应使用安全配置源。

## 第3章 Connection & Driver

> [!abstract] 本章主线
> `DriverManager` 维护已注册 Driver，按 JDBC URL 找到能连接的数据源的实现；`Connection` 是数据库会话边界，并负责创建普通、预编译和存储过程三类语句对象。

### DriverManager 与 Driver

```java
Class.forName("oracle.jdbc.driver.OracleDriver");
Connection conn = DriverManager.getConnection(
    "jdbc:oracle:thin:@<host>:1521:<sid>", "<user>", "<password>");
```

`DriverManager.getConnection()` 遍历已注册 Driver，寻找可识别给定 URL 的实现，再由该 Driver 的 `connect()` 建立数据库连接。存在多个可用 Driver 且必须指定实现时，也可绕过 DriverManager 直接使用目标 Driver。

> [!warning] 旧式驱动加载
> `Class.forName(...)` 是语料采用的显式注册方式；支持 JDBC 4 Service Provider 自动加载的驱动通常无需这一步，但旧驱动/特殊类加载环境仍可能需要。

### JDBC URL

通式：

```text
jdbc:<subprotocol>:<subname>
```

| 部分 | 含义 |
|---|---|
| `jdbc` | 固定前缀 |
| `subprotocol` | 连接机制/Driver 子协议，例如 `oracle:thin`、旧式 `odbc` |
| `subname` | 定位数据源所需信息，内部语法由 Driver 定义，可含主机、端口、数据库名和属性 |

URL 的价值：允许不同 Driver 采用不同定位语法；可携带连接属性；可用逻辑主机/数据库名进行间接寻址。

原文 ODBC 形式：

```text
jdbc:odbc:<数据源名称>[;<属性名>=<属性值>]*
jdbc:odbc:wombat;CacheSize=20;ExtensionCase=LOWER
```

> [!warning] 原文笔误与技术淘汰
> 示例一处写成 `jdbc:Lodbc`，应为 `jdbc:odbc`。JDBC-ODBC Bridge 属于旧 JDK 机制，现代应用应使用数据库厂商 JDBC Driver。

### Connection 创建语句对象

| Connection API | 返回类型 | 用途 |
|---|---|---|
| `createStatement()` | `Statement` | 每次提交完整 SQL 文本 |
| `prepareStatement(sql)` | `PreparedStatement` | 参数化、可复用 SQL |
| `prepareCall(sql)` | `CallableStatement` | 调用存储过程 |

```java
Statement stmt = conn.createStatement();
PreparedStatement ps = conn.prepareStatement(
    "SELECT * FROM COFFEES WHERE COF_NAME = ?");
CallableStatement cs = conn.prepareCall("{call SHOW_SUPPLIERS(?)}");
```

Connection 能把 SQL 交给数据库，但不保证数据库支持对应特性；存储过程、结果集类型、批处理等都应结合 Driver/DBMS 能力检查。

> [!warning] 原示例疑似复制错误
> 原文写 `PreparedStatement ps = conn.prepareCall("")`，随后又写 `CallableStatement cs = conn.prepareCall("")`。前者类型上因 `CallableStatement` 继承 `PreparedStatement` 可能成立，但若意图展示三种工厂，应为 `prepareStatement()`；上表按该意图整理。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. JDBC 的驱动加载、建连、创建语句、执行、读取、关闭顺序是什么？
> 2. `executeQuery()` 与 `executeUpdate()` 分别处理什么，返回什么？
> 3. ResultSet 初始游标在哪里？列索引从几开始，代表表列还是投影列？
> 4. PreparedStatement 参数会保持到何时？`clearParameters()` 后要做什么？
> 5. `executeUpdate()` 已执行 SQL 与 `commit()` 提交事务有什么区别？
> 6. 连接池中的 Connection 为什么必须在 finally 恢复 `autoCommit`？
> 7. `SQLException` 的 message、SQLState、vendor code、next exception 各解决什么诊断问题？
> 8. `SQLWarning` 应从哪些 JDBC 对象读取？为什么必须在下一条语句前读取？
> 9. c3p0、DBCP 1.x/2.x、Tomcat JDBC Pool、Druid 的主要设计差异是什么？
> 10. LRU、PSCache、ExceptionSorter 为什么是连接池的重要选型维度？
> 11. 三种 ResultSet type 和两种 concurrency 常量的数值与能力分别是什么？
> 12. 请求 scroll/updatable 后为什么还要用 `getType()/getConcurrency()` 验证？
> 13. 更新行时 `updateXxx()`、`cancelRowUpdates()`、`updateRow()` 的顺序是什么？
> 14. insert row 如何创建、写列、插入并回到原行？
> 15. 批处理为何应关闭自动提交？`BatchUpdateException.getUpdateCounts()` 能告诉你什么？
> 16. Savepoint 为什么不会提交之前的 SQL？`rollback(savepoint)` 精确撤销什么？
> 17. `RETURN_GENERATED_KEYS`、列名数组、列索引数组三种生成键方式有何差异？
> 18. `ResultSetMetaData` 与 `DatabaseMetaData` 分别描述什么？
> 19. `getImportedKeys()` 与 `getExportedKeys()` 的目标表方向有何不同？
> 20. `HOLD_CURSORS_OVER_COMMIT` 与 `CLOSE_CURSORS_AT_COMMIT` 的提交后行为是什么？
> 21. 五种 RowSet 子接口中哪些联机、哪些离线，各适合什么场景？
> 22. `CachedRowSet.updateRow()` 与 `acceptChanges()` 分别只更新哪里？
> 23. JDBC URL 的三段结构是什么？DriverManager 如何选择 Driver？
> 24. `createStatement()`、`prepareStatement()`、`prepareCall()` 分别返回什么类型？

## 相关笔记

- [[JDBC]]
- **数据库连接池**
- **PreparedStatement**
- **SQL注入**
- **数据库事务**
- **事务隔离级别**
- **ResultSet**
- **DatabaseMetaData**
- **RowSet**
- **Savepoint**
- **HikariCP**
- **Druid**
- **JNDI**
- **Apache Commons Pool**
- **Java SQL 类型映射**

