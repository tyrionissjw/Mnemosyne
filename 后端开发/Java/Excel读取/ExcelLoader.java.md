---
title: "ExcelLoader.java 代码解析"
source: "ExcelLoader.java.txt"
author: ""
tags:
  - 后端开发
  - Java
  - 复习笔记
date: 2026-09-21
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 3095
---

# ExcelLoader.java 代码解析

> [!abstract] 主线
> 本文件是一个**用 JDBC-ODBC 桥把 Excel 当数据库读**的静态工具类：按 sheet 号拼 `select * from [SheetN$]`，把每行各列拼成**逗号分隔字符串**返回。它依赖上一个文件 `[[ConfigurationLoader]]` 取 ODBC 数据源名，并用静态字段 `conn`/`ps`/`sheetNumCache` 做「同 sheet 复用连接」的缓存。一句话记忆：**ExcelLoader = ODBC 数据源名 + 按 sheet 缓存的 PreparedStatement + 结果集拼 CSV**，但其 `finally` 状态机有严重缺陷（连接泄漏 + 关闭即失效）。

---

## 正文

### 1. 这个示例演示了什么（定位）

> [!note] 核心定位
> `ExcelLoader` 是 `final` + 私有构造器的**纯静态工具类**，演示「**把 Excel 当作关系表通过 JDBC 读取**」：利用 `sun.jdbc.odbc.JdbcOdbcDriver`，以 `[SheetN$]` 为表名查询，将 `ResultSet` 逐行列值拼成 `值,值,...` 字符串。

### 2. 类角色关系（角色表）

| 角色/字段 | 类型 | 职责 |
|---|---|---|
| `ExcelLoader` | 静态工具类 | 对外 `readSheet` / 两个 `loadODBCSource*` 初始化方法 |
| `ODBCEntry` | `static String` | Excel 的 ODBC 数据源名（DSN） |
| `sheetNumCache` | `static String` | 缓存「当前已建连接的 sheet 号」 |
| `conn` / `ps` | `static Connection` / `static PreparedStatement` | 复用的连接与语句 |
| `ConfigurationLoader` | 依赖类 | `loadODBCSourceInConfig` 里取配置值 |
| `retrieveStatement` | 私有方法 | 加载驱动、建连、prepare 语句 |
| `loopResultSet` | 私有方法 | 执行查询、拼 CSV 字符串 |

### 3. 关键调用时序（readSheet）

> [!abstract] readSheet 时序
> 1. 若 `ODBCEntry == null` → 抛 `IllegalStateException("Excel名称未给出!")`；
> 2. 若 `sheetNumCache != sheetNumber` → 调 `retrieveStatement(sheetNumber)` 重建连接与语句；
> 3. `loopResultSet()` 执行 `ps.executeQuery()` 并拼字符串返回；
> 4. `finally`：`ODBCEntry = null`；若 `sheetNumCache != sheetNumber && sheetNumCache != null` → `close()`；最后 `sheetNumCache = sheetNumber`。

```java
public synchronized static String readSheet(String sheetNumber) {
    if (ODBCEntry == null) throw new IllegalStateException("Excel名称未给出!");
    try {
        if (sheetNumCache != sheetNumber) retrieveStatement(sheetNumber);
        return loopResultSet();
    } catch (SQLException ex) { throw new RuntimeException("数据库执行失败 " + ex); }
    finally {
        ODBCEntry = null;                                  // 每次调用后清空数据源名
        if (sheetNumCache != sheetNumber && sheetNumCache != null) { close(); sheetNumCache = null; }
        sheetNumCache = sheetNumber;
    }
}
```

> [!note] 关键 SQL
> ```java
> Class.forName("sun.jdbc.odbc.JdbcOdbcDriver");
> conn = DriverManager.getConnection("jdbc:odbc:" + ODBCEntry);
> ps = conn.prepareStatement("select * from [Sheet" + sheetNumber + "$]");
> ```

### 4. 关键代码重构（结果拼接）

> [!info] loopResultSet 拼 CSV
> ```java
> ResultSet rs = ps.executeQuery();
> ResultSetMetaData rsmeta = rs.getMetaData();
> int n = rsmeta.getColumnCount();
> StringBuffer ret = new StringBuffer(100);
> while (rs.next())
>     for (int i = 1; i <= n; i++) {
>         if (i != 1) ret.append(",");
>         ret.append(rs.getString(i));
>     }
> return ret.toString();
> ```

### 5. 关键代码缺陷（矛盾标注）

> [!warning] 缺陷 1：ODBCEntry 每次调用被清空
> `finally` 里 `ODBCEntry = null` 使**每次 readSheet 后数据源名丢失**，下次调用必须重新 `loadODBCSource*` 否则抛 `IllegalStateException`。main 里正是每次 readSheet 前都重设才没崩——这是脆弱设计，`ODBCEntry`（数据源标识）本不该随单次读取清除。

> [!warning] 缺陷 2：切换 sheet 时旧连接泄漏
> `retrieveStatement` 直接 `conn = getConnection()`/`ps = prepareStatement()` **覆盖**静态字段，但旧连接尚未关闭。而 `finally` 的 `close()` 在 `retrieveStatement` 之后才跑，关闭的是**刚新建**的连接——旧 sheet 的连接永远没被关，造成**连接泄漏**。

> [!warning] 缺陷 3：「关闭即失效」——同 sheet 二次调用必崩
> 切换 sheet 那次调用在 finally 里 `close()` 关掉了新建的连接；随后若再以**相同 sheetNumber** 调用，`sheetNumCache == sheetNumber` 导致 `retrieveStatement` **不再执行**，于是用**已关闭的 `ps`** 跑 `executeQuery()` → 抛 `SQLException` → `RuntimeException("数据库执行失败")`。即 main 第三次 `readSheet("2")` 实际会失败。

> [!warning] 技术债：JDBC-ODBC 桥已废弃
> `sun.jdbc.odbc.JdbcOdbcDriver` 在 **Java 8 起被移除**，且需系统配置 ODBC DSN；现代应改用 Apache POI 直接解析 `.xlsx`。

### 6. 关键重构建议

> [!note] 修复方向
> - **不要在 finally 清空 ODBCEntry**；把它当作持久的数据源标识；
> - 连接管理改为「每次 `retrieveStatement` 前先 `close()` 旧连接」，或整体交给**连接池**；
> - 用 `sheetNumCache` 判断「是否需重建」时，必须保证旧连接已释放，避免泄漏与失效；
> - 长期方案：用 [[Apache POI]] 取代 ODBC，规避 DSN 配置与废弃驱动。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. ExcelLoader 通过什么技术把 Excel 当表读？表名怎么写？
> 2. 它依赖哪个类取 ODBC 数据源名？方法名？
> 3. readSheet 的四步时序？
> 4. loopResultSet 如何把结果拼成逗号分隔串？
> 5. 缺陷 1：为什么每次 readSheet 后必须重新初始化 ODBCEntry？
> 6. 缺陷 2：切换 sheet 时旧连接为何泄漏？
> 7. 缺陷 3：同 sheet 二次调用为何抛 RuntimeException？
> 8. finally 里哪行导致 ODBCEntry 被清空？
> 9. JdbcOdbcDriver 在现代 JDK 的状态？
> 10. 推荐用什么替代 ODBC 方案？

## 相关笔记

- **ExcelLoader**
- **ConfigurationLoader**
- **JDBC-ODBC 桥**
- **JdbcOdbcDriver**
- **ResourceBundle**
- **ODBC 数据源**
- **Connection**
- **PreparedStatement**
- **ResultSet**
- **ResultSetMetaData**
- **静态工具类**
- **连接泄漏**
- [[Apache POI]]
- **CSV 拼接**
- **finally 块**
