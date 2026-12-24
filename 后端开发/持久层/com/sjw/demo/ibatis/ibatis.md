---
title: iBatis 示例工程合集（com.sjw.demo.ibatis）
source: "ibatis"
author: ""
tags:
  - 后端开发
  - 持久层
  - iBatis
  - MyBatis
  - Java
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 26409
---

# iBatis 示例工程合集（com.sjw.demo.ibatis）

> [!abstract] 全局主线
> 本工程是 [[iBatis]]（即 [[MyBatis]] 的前身，Apache iBatis 2.x，`com.ibatis.*` 包名）的**单包 22 类演示工程**，全部位于 `com.sjw.demo.ibatis` 一个包下，没有分包。它不是业务系统，而是**一张「iBatis 能力地图」**：用 6 个 `Main*` 主程序把 iBatis 的六大能力面各跑一遍——
> ① **查询 API 全家桶**（`Main`：**SqlMapClient** 的 `queryForObject/queryForList/queryForMap`）；
> ② **增删改与存储过程**（`MainDML`：`insert`、`<selectKey>` 返回主键、Oracle function / procedure / cursor）；
> ③ **动态SQL**（`MainDynamic`：`<dynamic>`、`<isNotNull>`、二元条件、`queryForPaginatedList` 分页）；
> ④ **高级查询与事务**（`MainQry`：XML 参数片段、XML 结果、复杂集合映射、discriminator、`RowHandler`、四种事务模式）；
> ⑤ **一级缓存 / cacheModel**（`MainCache` + `MapCacheController`）；
> ⑥ **DAO 框架**（`MainDao` + `AccountDao`/`AccountDaoImpl`：**DAO** 层的 `DaoManager`）。
> 剩下的 11 个 POJO 用来演示**各种结果映射形态**（`resultClass` / `resultMap` / 嵌套集合 / **鉴别器** / 基本类型包装），2 个扩展点演示 `TypeHandlerCallback`（**类型处理器**）与 `RowHandler`（**RowHandler**，行处理器）。
> 读完应能回答：iBatis 的一次查询从配置文件到返回对象经过了哪些对象？`#id#` 与 `$value$` 差在哪？`resultClass` 与 `resultMap` 何时选谁？缓存何时失效、谁来刷新？

> [!tip] 复习路径建议
> 1. 先看 **§1 工程总览** 的 API 速查表和对比表，建立坐标系；
> 2. 再按 **Main → MainDML → MainDynamic → MainQry → MainCache → MainDao** 的顺序读 6 个主程序（这是工程的真正主线）；
> 3. POJO 层（§2）按需查，重点看 `Account`（无默认构造）、`Document` 继承体系（鉴别器）、`PrimitiveResult`（基本类型包装）；
> 4. 最后看 §5、§6、§7 三个扩展点，它们是 iBatis 相对 JDBC 的核心增值。

> [!warning] 语料范围声明（避免误读）
> 本合集语料只含 **22 个 `.java` 源文件**，`sqlMapConfig.xml` / `dao.xml` / 各 `Account.xml`、`DML.xml`、`Dynamic.xml`、`Qry.xml` 等 **SQL Map 映射文件不在语料内**。
> 因此下文所有 XML 片段均为**根据 Java 代码中出现的 statement id、参数名、属性名反推的必需配置**，用于理解代码语义，**不是原文照录**。凡属此类推断，均已用 `> [!info]` 或「（映射文件应为…）」显式标注，**不要当成工程里的真实文件内容背诵**。

---

## 一、工程总览

> [!abstract] 本篇主线
> 先给全局坐标系：22 个文件谁归哪一组、iBatis 的一次调用走哪条链路、核心 API 各自管什么、几组最容易混的概念怎么区分。后面 22 节逐个拆解时都回到这里对照。

### 1.1 22 个源文件的功能分组

| # | 分组 | 文件 | 一句话定位 |
|---|---|---|---|
| 1 | 实体 / POJO（11） | `Account.java` | 核心账户实体，**故意没有无参构造函数**，演示 `queryForObject(id, pk, resultObject)` 三参重载 |
| 2 | | `AccountInfo.java` | 账户 + 订单集合的**组合体**，演示**复杂集合属性（1:N）映射** |
| 3 | | `Acct.java` | 带 `seqName` 字段的账户，演示 `<selectKey>` 用**序列**生成主键 |
| 4 | | `Book.java` | 文档型 POJO（`doc_id` + `description`），鉴别器（discriminator）候选子类型之一 |
| 5 | | `Document.java` | 文档 POJO（`id`/`title`/`type`/`description`），鉴别器**父映射**的承载类（Java 侧未被引用） |
| 6 | | `NewsPaper.java` | 报纸 POJO，字段与 `Document` **完全相同但并未 extends**（见 §2.6 易错点） |
| 7 | | `OrderInfo.java` | 订单实体，作为 `AccountInfo` 的集合元素 |
| 8 | | `OrderItem.java` | 订单明细实体 |
| 9 | | `POrder.java` | 采购订单 POJO，工程里**唯一显式写出无参构造**的文档类；未被任何代码引用 |
| 10 | | `PrimitiveResult.java` | **基本类型包装器**，为 `int` 结果提供 `getOrderCount()` |
| 11 | | `Users.java` | 用户实体，带 `boolean enabled`，是 `Y/N ↔ Boolean` **类型处理器** 的落点（Java 侧未被引用） |
| 12 | DAO 层（2） | `AccountDao.java` | **DAO** 接口，声明 `insert` 等方法 |
| 13 | | `AccountDaoImpl.java` | 继承 iBatis 的 `SqlMapClientDaoSupport`，用 `getSqlMapClientTemplate()` 调 SQL |
| 14 | 主程序（6） | `Main.java` | 查询 API 全家桶：`queryForObject/List/Map`、内联参数、`Integer` 包装、`resultMap` 取基本类型 |
| 15 | | `MainCache.java` | 缓存演示：同一 statement 换参数再查，验证 `cacheModel` 生效与失效 |
| 16 | | `MainDML.java` | 写操作演示：`insert`、`<selectKey>`、Oracle function / procedure / **游标（cursor）** |
| 17 | | `MainDao.java` | `DaoManager` 单例 + `getDao(AccountDao.class)`，演示 **DAO** 框架 |
| 18 | | `MainDynamic.java` | **动态SQL** 演示：`city` 为 null / 非 null 的分支、二元条件、`PaginatedList` |
| 19 | | `MainQry.java` | 高级查询与事务：XML 参数 / XML 结果 / 复杂集合 / discriminator / `RowHandler` / 四种事务模式 |
| 20 | 行处理器（1） | `AccountXmlRowHandler.java` | 实现 `RowHandler`，**逐行**把结果拼成 XML 字符串，避免一次性载入大数据集 |
| 21 | **类型处理器**（1） | `YesNoTypeHandlerCallback.java` | 实现 `TypeHandlerCallback`，把数据库 `Y/N` 与 Java `Boolean` 互转 |
| 22 | 缓存控制器（1） | `MapCacheController.java` | 实现 `CacheController`，用 `HashMap` 自己管理缓存对象（含 `flush` 刷新） |

> [!note] 分组计数核对
> 11（实体）+ 2（DAO）+ 6（主程序）+ 1（RowHandler）+ 1（TypeHandler）+ 1（CacheController）= **22**，与成员清单完全一致，无遗漏。

### 1.2 iBatis 的一次调用链路（本工程所有 Main 的共同骨架）

```java
// ① 用 Resources 把 classpath 上的配置文件读成 Reader
String resource = "sqlMapConfig.xml";
Reader reader = Resources.getResourceAsReader(resource);

// ② 用构建器把 XML 配置编译成 SqlMapClient（线程安全，全局一个即可）
SqlMapClient sqlMap = SqlMapClientBuilder.buildSqlMapClient(reader);

// ③ 用 statement id 执行映射语句，iBatis 负责 参数绑定 → JDBC → 结果映射
Account account = (Account) sqlMap.queryForObject("Account.queryObject", 1);
```

| 环节 | 类 / 接口 | 包 | 作用 |
|---|---|---|---|
| 资源加载 | `Resources` | `com.ibatis.common.resources` | 从 classpath 找文件并返回 `Reader` |
| 构建入口 | `SqlMapClientBuilder` | `com.ibatis.sqlmap.client` | `buildSqlMapClient(Reader)` → 解析 XML 生成 `SqlMapClient` |
| 核心门面 | `SqlMapClient` | `com.ibatis.sqlmap.client` | 执行所有 SQL 映射语句的门面接口（本工程 6 个 Main 全靠它） |
| 会话 | `SqlMapSession` | `com.ibatis.sqlmap.client` | `openSession(Connection)` 得到的**独立会话**，用于定制事务（见 §4.4） |
| DAO 门面 | `DaoManager` | `com.ibatis.dao.client` | `getDao(Class)` 按**接口 Class** 取 DAO 实现（见 §4.5） |
| DAO 构建 | `DaoManagerBuilder` | `com.ibatis.dao.client` | `buildDaoManager(Reader)` 解析 `dao.xml` |

> [!warning] 易错点：`SqlMapClient` 是线程安全的，`SqlMapSession` 不是
> `SqlMapClient` 可被整个应用共享（类似 `DataSource`）；`SqlMapSession` 是**会话级**对象，必须在使用完后于 `finally` 中 `close()`。本工程 `MainQry` 里正是这么做的。
> 另外注意 `MainDynamic` 里写的是 `"SqlMapConfig.xml"`（首字母大写 S），而 `Main`/`MainQry`/`MainDML`/`MainCache` 写的是 `"sqlMapConfig.xml"`。在**大小写不敏感**的 Windows 上都能跑通，部署到 Linux 上 `MainDynamic` 会直接抛 `IOException`。**原文此处大小写不一致**，属工程笔误。

### 1.3 SqlMapClient 核心 API 速查表

| API | 返回 | 本工程出现处 | 要点 |
|---|---|---|---|
| `queryForObject(id)` | `Object` | `MainQry`（`Qry.getAllXml`） | 无参查询，**期望恰好 1 行** |
| `queryForObject(id, param)` | `Object` | `Main`（`Account.getPrimitiveById`）、`MainQry`（`Qry.getByIdValueXml`） | 单参数 |
| `queryForObject(id, param, resultObject)` | `Object` | `Main`（`Account.queryObject`） | **三参重载**：把结果填进你传入的对象，用于**没有无参构造的 Bean** |
| `queryForList(id, param)` | `List` | `MainDynamic`、`MainQry` | 最常用 |
| `queryForList(id, param, skip, max)` | `List` | `Main`（`Account.queryList`，`0, 2`） | **物理分页参数**：跳过 `skip` 条、最多取 `max` 条 |
| `queryForMap(id, param, keyProp)` | `Map` | `Main`（`"USERID"`） | 用结果对象的**某个属性**作 key，value 是整个对象 |
| `queryForMap(id, param, keyProp, valueProp)` | `Map` | `Main`（`"USERID","USERNAME"`） | key 与 value **都是属性** |
| `queryForPaginatedList(id, param, pageSize)` | `PaginatedList` | `MainDynamic`（`4`） | 已**过时**的分页 API，见下方警告 |
| `queryWithRowHandler(id, param, rowHandler)` | `void` | `MainQry`（`Qry.getAll`） | **不返回集合**，逐行回调 `handleRow` |
| `insert(id, param)` | `Object` | `MainDML`（`DML.insert`）、`MainDao` | 返回值**只有配了 `<selectKey>` 时**才是新主键，否则语义不定 |
| `update(id, param)` | `int` | `MainQry`（`Qry.updateAccount`） | 返回**影响行数**；也可用于执行 DDL（原文注释：`可使用update调用statment`） |
| `delete(id, param)` | `int` | — | 本工程未演示 |
| `startTransaction() / commitTransaction() / endTransaction()` | `void` | `MainQry` | 局部事务三连，`endTransaction` 放 `finally` |
| `setUserConnection(Connection)` | `void` | `MainQry` | 定制事务方式 a：把外部 JDBC 连接塞给 iBatis |
| `openSession(Connection)` | `SqlMapSession` | `MainQry` | 定制事务方式 b：**iBatis 推荐** |

> [!warning] `queryForPaginatedList` 已废弃，别在新代码里用
> `PaginatedList`（`com.ibatis.common.util.PaginatedList`）是 iBatis 2.x 遗留 API，它**先查出全部结果再在内存里切页**，数据量大时反而更慢。真正可用的是 `queryForList(id, param, skip, max)`（对应 MyBatis 的 `RowBounds`）。本工程两种都写了，正好构成对比。

### 1.4 必背对比表：`#id#` vs `$value$`

| 维度 | `#value#`（内联参数映射，占位符） | `$value$`（内联参数，字符串替换） |
|---|---|---|
| 生成方式 | 变成 JDBC 的 `?` **占位符**，走 `PreparedStatement.setXxx()` | **直接字符串拼接**进 SQL 文本 |
| **SQL注入** | **安全**，值不会被当 SQL 解析 | **不安全**，`' or '1'='1` 会被拼进去执行 |
| 类型处理 | 会经过 `TypeHandler`，可做类型转换（如 `Y/N` ↔ `Boolean`） | 不经过类型处理器，原样拼 |
| 适用场景 | 几乎所有场景（**默认首选**） | 只能用于**无法参数化的位置**：表名、`ORDER BY` 列名、`LIKE` 中需要自己拼 `%` 时 |
| 本工程用例 | `Main` 中 `Account.queryObject` 等绝大多数语句 | `Main` 中 `Account.getLikeUsers`：`// 使用内联参数$进行like测试` |
| 性能 | 可利用 **PreparedStatement 预编译缓存** | 每次 SQL 文本可能不同，无法复用执行计划 |

> [!warning] `LIKE` 的两种写法，语义完全不同
> - 用 `#`：`LIKE #value#`，传入的值必须**自己带上通配符**，即传 `"%employee%"`，否则是精确匹配；
> - 用 `$`：`LIKE '%$value$%'`，通配符在 XML 里写死，只传 `"employee"`。
> 本工程 `Main` 里传的是 `"employee"`（无 `%`）却期望 like 生效，说明 `Account.getLikeUsers` 的映射**必须**用 `$value$` 或写成 `LIKE '%' || #value# || '%'`。这是最容易踩的坑之一。

### 1.5 必背对比表：`resultClass` vs `resultMap`

| 维度 | `resultClass` | `resultMap` |
|---|---|---|
| 声明方式 | 直接给类名（或别名），如 `resultClass="com.sjw.demo.ibatis.Account"` | 先定义 `<resultMap id="...">`，再在语句上 `resultMap="..."` |
| 匹配规则 | **自动**把查询列名（或列别名）匹配到 JavaBean 同名属性 | **显式**列出 `property` ↔ `column` 的对应关系 |
| 列名不一致 | 必须靠 SQL 里写 `AS` 别名（`SELECT userid AS userid`） | 直接写 `<result property="userid" column="USER_ID"/>`，SQL 不用改 |
| 复杂映射 | **不支持**嵌套对象、集合、鉴别器 | **支持**：`<result property="orders" select="..."/>`（N+1）或 `groupBy` + 嵌套 `resultMap`（1 次查询）、`<discriminator>` |
| 类型处理器 | 可用 `typeHandler` 属性挂 | 在 `<result>` 上逐个挂 |
| 本工程用例 | `Account`、`Acct`、`Users` 等简单实体 | `AccountInfo`（1:N 集合）、`Document` 体系（鉴别器）、`PrimitiveResult`（`resultMap` 包装 `int`） |
| 取舍原则 | 列名与属性名能对齐 → 用 `resultClass`，省事 | 列名对不齐 / 有嵌套 / 有继承 / 需要自定义类型转换 → 必须用 `resultMap` |

> [!note] `PrimitiveResult` 的存在理由（见 §2.10）
> 原文注释：`ibatis不允许直接获得基本类型的结果，但是它允许获得包装类型`。即 **iBatis 只返回 `Object`**，所以 `int` 这种基本类型拿不到，必须包成 `Integer`（包装类）或包成 Bean（`PrimitiveResult`）或包成 `Map`。`PrimitiveResult` 就是「Bean 包装方案」的载体。

### 1.6 工程目录与配置文件（由代码反推）

```
com/sjw/demo/ibatis/
├── sqlMapConfig.xml        # iBatis 主配置：数据源、事务管理器、<sqlMap resource="..."/> 清单
├── dao.xml                 # DAO 框架配置：由 DaoManagerBuilder 读取（MainDao 用）
├── Account.xml             # namespace 前缀 "Account."  → Main 用
├── DML.xml                 # namespace 前缀 "DML."      → MainDML 用
├── Dynamic.xml             # namespace 前缀 "Dynamic."  → MainDynamic 用
├── Qry.xml                 # namespace 前缀 "Qry."      → MainQry 用
├── Cache.xml               # namespace 前缀 "Cache."    → MainCache 用
├── Dao.xml                 # namespace 前缀 "Dao."      → AccountDaoImpl 用（见 §3.2.4）
└── com/sjw/demo/ibatis/*.java   # 22 个源文件
```

> [!info] 命名空间与 statement id 汇总（从 Java 代码反推，语料无 XML）
> | 命名空间 | 使用者 | 已知 statement id |
> |---|---|---|
> | `Account.` | `Main` | `queryObject` / `queryList` / `queryMap` / `getLikeUsers` / `getDynamic` / `getOrderCount` / `getPrimitiveById` / `getPrimitiveById1`（后两个见 §2.10.4） |
> | `DML.` | `MainDML` | `insertWithInLineInfo` / `insertWithExternalInfo` / `insert` / `insert1` / `in_example` / `swapProcedure` / `cursorPro` |
> | `Dynamic.` | `MainDynamic` | `getAccount` / `getAccount1` / `binary` / `commgetall` |
> | `Qry.` | `MainQry` | `getByxmlId` / `getByIdValueXml` / `getAllXml` / `getAccountInfoList` / `getAccountInfoListN` / `discriminator` / `getAll` / `getOne` / `updateAccount` / `dropTable` |
> | `Cache.` | `MainCache` | `getAccount`（挂 `cacheModel="accountCache"`） |
> | `Dao.` | `AccountDaoImpl` | `insert` / `update` / `getAccountList` |

> [!info] statement id 命名规律
> iBatis 的 statement id 形如 `"命名空间.语句名"`，本工程 6 个主程序各自对应一个命名空间：`Account.*` / `DML.*` / `Dynamic.*` / `Qry.*` / `Cache.*`。
> 注意 `Account.queryObject` 这类 id 中的 `Account` 是**`<sqlMap namespace="Account">`**，与 Java 类 `Account` 只是同名，**没有关系、不要求一致**——但它与 `queryForMap` 的第 3、4 个参数（`"USERID"`/`"USERNAME"`）大小写敏感性强相关，见 §4.1。

> [!info] 数据库连接信息（原文硬编码，复习时勿照抄）
> `MainQry` 里硬编码了 Oracle 连接：`jdbc:oracle:thin:@192.168.1.101:1521:ensemble`，用户/口令 `demo`/`demo`。
> 这说明本工程连接的数据库是 **Oracle**（`MainDML` 里的 `acct_seq.nextval`、Oracle function/procedure、`DML.cursorPro` 游标都印证了这一点）。

---

## 二、实体 / POJO 层（Domain Object）

> [!abstract] 本篇主线
> 11 个 POJO 不是随便写的样板，每一个都对应一种**结果映射场景**。`Account` 演示无参构造与三参 `queryForObject`；`AccountInfo` + `OrderInfo` 演示 **1:N 复杂集合**；`Acct` 演示 `<selectKey>` 序列主键；`Document` / `NewsPaper` / `POrder` / `Book` 演示**鉴别器（discriminator）**；`PrimitiveResult` 演示**基本类型包装**；`Users` 是 `Y/N ↔ Boolean` **类型处理器** 的落点。
> **注意：4 个文档类之间没有任何 `extends` 关系**——iBatis 的鉴别器不要求 Java 侧有继承，它只是「按某列的值选不同的 `resultMap`/`resultClass`」。详见 §2.5。
> 记忆口诀：**简单对齐用 `resultClass`，对不齐 / 有嵌套 / 要分支 → 上 `resultMap`**。

---

### 2.1 Account.java —— 核心账户实体

> [!tip] 定位
> 工程里出镜率最高的实体：`Main`、`MainCache`、`MainDML`、`MainDao`、`MainDynamic` 全用它。字段 `includePassword` 是 `boolean`，专门给 **动态SQL** 当开关用。

#### 2.1.1 职责

- 承载 `account` 表一行数据的 **JavaBean**（`implements Serializable`）。
- 提供**两个构造函数**：无参 `Account()` 与带主键 `Account(int userid)`。
- `includePassword` 与 `city` 两个字段**不是**数据库列的简单映射，而是参与 `<dynamic>` 条件判断与 `<isPropertyAvailable>` 之类标签的**控制字段**。

#### 2.1.2 关键代码解读

```java
package com.sjw.demo.ibatis;

import java.io.Serializable;

public class Account implements Serializable {
	private int userid;          // 主键，注意是基本类型 int（不是 Integer）
	private String username;
	private String password;
	private String groupname;
	private boolean includePassword;  // 动态 SQL 开关：是否把 password 列查出来
	private String city;              // 动态 SQL 条件：为 null 时该条件应被剔除

	public Account() {          // 无参构造：resultClass 自动映射时 iBatis 靠它 new 实例
	}

	public Account(int userid) { // 带参构造：只有 userid，用于手工构造查询条件
		this.userid = userid;
	}

	// ... getter/setter 省略（标准 JavaBean 命名）

	public boolean isIncludePassword() {   // boolean 的 getter 是 isXxx()，不是 getXxx()
		return includePassword;
	}

	public String toString() {
		return getUserid() + " " + getUsername() + " " + getPassword() + " "
				+ getGroupname()+" "+isIncludePassword();
	}
}
```

#### 2.1.3 涉及的 iBatis 配置 / API

- 作为 `resultClass="com.sjw.demo.ibatis.Account"` 使用时，iBatis 用**反射**调 `Account()` 无参构造 → 再按列名调 setter。
- `Main` 中走的却是**三参重载**：`sqlMap.queryForObject("Account.queryObject", 1, account2)`，把已存在的 `account2` 当结果容器，绕开"必须有无参构造"的限制。
- `includePassword` 参与 `Account.getDynamic` 的动态 SQL（见 §4.1.5）；`city` 参与 `Dynamic.getAccount`（见 §4.3.2）。

#### 2.1.4 易错点

> [!warning] 原文矛盾：注释说"没有默认构造函数"，代码里却有
> `Main.java` 第 29 行原文注释：`// 加入account2参数用于Account没有默认的构造函数`；
> 但 `Account.java` 第 18-20 行**明确定义了 `public Account() {}`**。二者直接冲突。
> **不替原文圆过去**：这个注释的理由在现版本代码里是不成立的。真正值得记住的结论是另一条——
> `queryForObject(id, param, resultObject)` 的语义是**复用你传入的对象作为结果容器**，因此返回值与你传入的对象是**同一个引用**（`Main` 里打印 `account2 == account` 正是为了验证这点，预期输出 `true`）。
> 何时真的必须用它？**当映射目标类确实没有无参构造，或你想把结果合并进已有对象状态**时。

> [!warning] `boolean` 字段与 `Boolean` 字段的 getter 不同
> 基本类型 `boolean` → `isIncludePassword()`。如果改成包装类 `Boolean`，iBatis/EL 取值时行为会变，且 `null` 语义进入三态（true/false/null）。配合 §6 的 `YesNoTypeHandlerCallback` 时要注意这一点。

> [!question] 自测
> `Main` 里 `System.out.println((account2 == account) + " " + account)` 会打印什么？为什么？
> 答：`true` 开头（三参重载复用传入对象），后面是 `toString()` 的内容，其中 `userid` 应来自 SQL 查出的那条记录（参数 `1`），**不是**构造 `account2` 时传入的 `2`。

---

### 2.2 AccountInfo.java —— 复杂集合属性的载体（1:N）

> [!tip] 定位
> 演示 iBatis 最典型的**复杂集合映射**：查一次账户，同时把它的**多个订单**装进 `List<OrderInfo>`。对应 `MainQry` 的 `Qry.getAccountInfoList` 与 `Qry.getAccountInfoListN`（见 §4.4.4）。

#### 2.2.1 职责

- 组合体：`userid` + `orderList` + `description`。
- `orderList` 字段**在声明处就初始化**为 `new ArrayList<OrderInfo>()`，避免 NPE。
- 它是 `resultMap` 的典型使用者——`resultClass` **做不到**把集合属性填进去。

#### 2.2.2 关键代码解读

```java
public class AccountInfo {
	private String userid;                                  // 注意：这里是 String，Account 里是 int
	private List<OrderInfo> orderList = new ArrayList<OrderInfo>();  // 1:N 集合，声明即初始化
	private String description;

	public String toString() {
		return "AccountInfo: " + userid + " " + getOrderList() + " " + description;
	}
	// ... getter / setter（注意有 setOrderList(List<OrderInfo>)）
}
```

#### 2.2.3 涉及的 iBatis 配置

复杂集合映射在 iBatis 里**只有两条路**：

| 方案 | 配置要点 | SQL 次数 | 适用 |
|---|---|---|---|
| **A. 嵌套 select（N+1）** | `<result property="orderList" select="Qry.getOrdersByUserid" column="userid"/>` | **1 + N** 次（每查到一个账户再查它的订单） | 数据量小、想利用缓存 |
| **B. join + `groupBy`** | 在 `resultMap` 上加 `groupBy="userid"`，集合属性用 `<result property="orderList" resultMap="Qry.orderResult"/>` | **1 次**（多表 join 后在内存按 `userid` 分组去重） | 数据量大、想一次查完 |

> [!info] 映射文件推断（非原文）
> `MainQry` 同时调了 `Qry.getAccountInfoList` 与 `Qry.getAccountInfoListN` 两个语句（见 §4.4.4），从命名 `N` 推测**后者是 N+1 版本、前者是 join+groupBy 版本**（或反之）。这是**基于命名的推测，语料中无 XML 可证**，复习时以实际 XML 为准。

#### 2.2.4 易错点

> [!warning] `groupBy` 漏写 → 结果是"重复的主对象"
> 用方案 B（join）时，如果只写嵌套 `resultMap` 而**没在父 `resultMap` 上写 `groupBy="userid"`**，join 出来 N 条订单行就会产生 N 个 `AccountInfo` 对象（每个只有 1 个订单），而不是 1 个带 N 个订单的对象。这是 iBatis 复杂集合映射第一号坑。

> [!warning] `userid` 类型与 `Account` 不一致
> `Account.userid` 是 `int`，`AccountInfo.userid` 是 **`String`**。同一列映射到不同类型，靠的是各自的 `result`/`resultClass` 声明，iBatis 会用 `TypeHandler` 做转换（`StringTypeHandler`）。但**跨语句复用参数时要留意类型不匹配**，尤其是拿 `AccountInfo.userid` 去当 `Account` 的查询条件时。

---

### 2.3 Acct.java —— `<selectKey>` 序列主键专用实体

> [!tip] 定位
> 与 `Account` 字段几乎一样，只多了一个 `seqName`。这个字段是**故意加的**，用来把"序列名"作为参数传进 `<selectKey>`，演示 **`insert` 的返回值语义**。

#### 2.3.1 职责

- 账户实体的另一个版本，供 `MainDML` 的 `DML.insert` / `DML.insert1` 使用。
- `seqName` 用于承载 Oracle 序列表达式字符串（如 `acct_seq.nextval`）。

#### 2.3.2 关键代码解读

```java
public class Acct {
	private int userid;
	private String username;
	private String password;
	private String groupname;
	private String seqName;   // 多出来的字段：序列名，作为 <selectKey> 的参数传入

	public Acct() { }         // 必须有：insert 的参数对象与 selectKey 回填都要用它

	// ... getter/setter
	public void setSeqName(String seqName) { this.seqName = seqName; }
	public String getSeqName() { return seqName; }

	public String toString() {   // 注意：toString() 里没有 seqName
		return getUserid() + " " + getUsername() + " " + getPassword() + " "
				+ getGroupname();
	}
}
```

#### 2.3.3 涉及的 iBatis 配置 —— `<selectKey>`

`MainDML` 里的用法：

```java
Acct acct = new Acct();
acct.setUsername("sjw");
acct.setPassword("sjw");
acct.setGroupname("itman");
acct.setSeqName("acct_seq.nextval");   // 序列名当普通字段传进去
// insert的返回值只有使用主键<selectKey>时才有
// Integer resultPk = (Integer) sqlMap.insert("DML.insert", acct);
```

对应的映射文件应为（**推断，非原文**）：

```xml
<insert id="insert" parameterClass="com.sjw.demo.ibatis.Acct">
  <selectKey resultClass="int" keyProperty="userid">
    SELECT $seqName$ FROM dual     <!-- 用 $ 拼接：序列名无法参数化成 ? -->
  </selectKey>
  INSERT INTO acct (userid, username, password, groupname)
  VALUES (#userid#, #username#, #password#, #groupname#)
</insert>
```

| `<selectKey>` 属性 | 作用 |
|---|---|
| `resultClass="int"` | 生成的主键类型 |
| `keyProperty="userid"` | **回填到参数对象的哪个属性**——所以 `insert` 返回前，`acct.userid` 已被赋值 |
| `type="pre" / "post"` | `pre`：先取主键再 insert（Oracle 序列）；`post`：insert 后取（MySQL `SELECT LAST_INSERT_ID()`、SQL Server `@@IDENTITY`） |

#### 2.3.4 易错点

> [!note] 核心考点：`insert` 的返回值到底是什么
> 原文注释一针见血：`// insert的返回值只有使用主键<selectKey>时才有`。
> - **配了 `<selectKey>`**：`sqlMap.insert(...)` 返回**新生成的主键**（所以能强转成 `Integer`）；
> - **没配 `<selectKey>`**：返回值无明确语义，**不要依赖它**（不要用返回值判断是否插入成功）。
> 另有一条等价路径：即使不看返回值，`<selectKey>` 也会把主键**回填进参数对象**的 `keyProperty`，所以 `insert` 后再读 `acct.getUserid()` 一样拿得到。

> [!warning] `SELECT $seqName$ FROM dual` 必须用 `$` 不能用 `#`
> 序列名是 **SQL 标识符**，不是值。`#seqName#` 会生成 `SELECT ? FROM dual`，Oracle 直接报错（ORA 或语法错）。这是 §1.4 表格里「`$` 适用：无法参数化的位置」的真实案例。代价是 `seqName` **不能来自用户输入**，否则 **SQL注入**。

> [!warning] `toString()` 没打印 `seqName`，调试时看不到它
> 排查"为什么主键没生成"时，打印 `acct` 看不到 `seqName` 的值，容易误判序列没传进去。要显式 `getSeqName()`。

---

### 2.4 Book.java —— 文档型 POJO（下划线命名字段）

> [!tip] 定位
> 字段用 `doc_id`（**下划线命名**，与 `Document.id` 不同名）。这是鉴别器演示里"另一种子类型"：列名叫 `doc_id` 的类不需要改列名，靠 `resultMap` 显式 `<result property="doc_id" column="doc_id"/>` 对齐。

#### 2.4.1 职责

- 承载文档类数据的一种形态：`doc_id` + `description`。
- 作为 `Qry.discriminator` 的候选子类型之一（**推断**：语料中无 XML，`Book` 仅在本类内出现）。

#### 2.4.2 关键代码解读

```java
public class Book {
	private String doc_id;        // 下划线命名：Java 侧属性名就是 "doc_id"
	private String description;

	public void setDoc_id(String doc_id) { this.doc_id = doc_id; }
	public String getDoc_id() { return doc_id; }
	// ... description 的 getter/setter

	public String toString() {
		return "Book: "+doc_id+" "+description;
	}
}
```

#### 2.4.3 涉及的 iBatis 配置

- JavaBean 属性名由 getter/setter 推导：`getDoc_id()` → 属性名 **`Doc_id`**？这是个坑，见下方警告。
- 若列名叫 `doc_id`，用 `resultClass` 自动映射时，iBatis 用列名去匹配属性名，匹配规则在各版本中对**首字母大写**的处理不一致，稳妥做法是写 `resultMap` 显式绑定。

#### 2.4.4 易错点

> [!warning] `getDoc_id()` 的 JavaBean 属性名不是 `doc_id`
> 按 JavaBeans 规范，`getDoc_id()` 去掉 `get` 前缀后得到 `Doc_id`，规范规定**若前两个字符都大写则原样保留**，这里 `D` 大写、`o` 小写，所以会被**首字母小写化**为 `doc_id`。多数 `Introspector` 实现给出的属性名确实是 `doc_id`，能正常工作，但这依赖规范细节，**属于脆弱写法**。
> 生产代码应使用驼峰 `docId` / `getDocId()`，再用 `resultMap` 的 `column="doc_id"` 去对齐——把"列名"和"属性名"解耦，才是 `resultMap` 存在的意义。

> [!warning] 本类**没有无参构造函数**（源码里未写出）
> `Book` 源码中没有显式构造函数，因此编译器会生成默认的 public 无参构造，反射 `newInstance()` 正常。对比 §2.7 `POrder` **显式**写了 `public POrder()`——两者效果相同，显式写只是提示作者意识到"必须有"。
> 但注意：`Account(2)` 这种**只定义了带参构造**的类（若哪天把无参构造删掉）会直接导致 iBatis 报 `Cannot instantiate` 类错误。

---

### 2.5 Document.java —— 鉴别器（discriminator）的主映射类

> [!tip] 定位
> `MainQry` 的 `Qry.discriminator`（§4.4.4）在运行时产出它或它的同族类。它是 4 个文档类里字段最全的（4 个字段），天然充当**父 `resultMap`** 的 `class`。
> 注：`Document` 在 **Java 代码里没有被任何类引用**（只可能出现在映射 XML 中，语料无 XML）。

#### 2.5.1 职责

- 文档实体的"通用形态"：`id` / `title` / `type` / `description`。
- `type` 字段是关键——**鉴别器的判别列通常就是它**（按 `type` 的值决定映射到 `NewsPaper` 还是 `Book`）。

#### 2.5.2 关键代码解读

```java
public class Document {
	private String id;
	private String title;
	private String type;          // ★ 鉴别列：discriminator 按它的值分派子类型
	private String description;

	public void setId(String id) { this.id = id; }
	public String getId() { return id; }
	// ... title / type / description 的 getter、setter

	public String toString() {
		return "Document: "+id+" "+title+" "+type+" "+description;
	}
}
```

#### 2.5.3 涉及的 iBatis 配置 —— `<discriminator>`

`MainQry` 里的调用：

```java
List list2 = sqlMap.queryForList("Qry.discriminator", null);
```

对应的 `resultMap` 形态（**推断，非原文**）：

```xml
<resultMap id="documentResult" class="com.sjw.demo.ibatis.Document">
  <result property="id"          column="id"/>
  <result property="title"       column="title"/>
  <result property="type"        column="type"/>
  <result property="description" column="description"/>
  <!-- 按 type 列的值，选不同的子映射 / 子类型 -->
  <discriminator column="type" javaType="string">
    <subMap value="NEWSPAPER" resultMap="newsPaperResult"/>
    <subMap value="BOOK"      resultMap="bookResult"/>
    <subMap value="PORDER"    resultMap="pOrderResult"/>
  </discriminator>
</resultMap>
```

| `<discriminator>` 元素 | 含义 |
|---|---|
| `column="type"` | **判别列**：用哪一列的值来分派 |
| `javaType` | 该列的 JDBC/Java 类型 |
| `<subMap value="...">` | `value` 与列值**相等**时，改用哪个 `resultMap`（也可是 `resultClass`） |

#### 2.5.4 易错点

> [!note] 核心考点：iBatis 的鉴别器**不要求 Java 继承**
> 本工程 `Document` / `NewsPaper` / `Book` / `POrder` **四个类彼此没有任何 `extends` 关系**（均已核对源码）。它们能一起做鉴别器，恰恰说明：
> **`<discriminator>` 只是"按列值换一份映射定义"**，产出对象的 Java 类型由 `<subMap>` 指向的 `resultMap` 的 `class` 决定，与是否继承无关。
> 反过来，即使 Java 侧写了 `extends`，不配 `<discriminator>` 也**不会**自动按类型分派。这是把 ORM 继承映射（Hibernate 的 `single-table` 策略）经验带进 iBatis 时最常见的误解。

> [!warning] 鉴别器 `<subMap>` 是**替换**而非"追加"
> 命中 `<subMap>` 后，iBatis 会**用子映射的结果替换**父映射已填好的对象（子 `resultMap` 的 `class` 决定最终类型）。若子映射里没重声明父映射的字段，**这些字段会丢失**。所以子 `resultMap` 通常要用 `extends="documentResult"` 继承父映射再补充字段。

---

### 2.6 NewsPaper.java —— 与 Document 同构但无继承关系

> [!tip] 定位
> 字段与 `Document` **一字不差**（`id`/`title`/`type`/`description`），但 `class NewsPaper {` 后面**没有 `extends Document`**。这是鉴别器演示里的另一种"子类型形态"。

#### 2.6.1 职责

- 报纸实体，作为 `<discriminator>` 命中 `NEWSPAPER` 时的映射目标。
- 演示：**同构 POJO 也能通过鉴别器区分**，`toString()` 前缀不同（`NewsPaper:` vs `Document:`）方便肉眼分辨运行时真实类型。

#### 2.6.2 关键代码解读

```java
public class NewsPaper {        // ★ 注意：没有 extends Document
	private String id;
	private String title;
	private String type;
	private String description;
	// ... 与 Document 完全相同的 getter/setter
	public String toString() {
		return "NewsPaper: "+id+" "+title+" "+type+" "+description;
	}
}
```

#### 2.6.3 涉及的 iBatis 配置

- 作为 `<subMap value="NEWSPAPER" resultMap="newsPaperResult"/>` 里 `newsPaperResult` 的 `class`。
- 因为字段与 `Document` 完全一致，子 `resultMap` 可以直接独立写 4 个 `<result>`，也可以 `extends="documentResult"` 后什么都不加。

#### 2.6.4 易错点

> [!warning] 别被"看起来像继承"骗了
> `NewsPaper` 与 `Document` 字段完全相同，非常容易被误读成"继承关系"。**核对源码：`NewsPaper` 未 `extends Document`，`Document` 也不是 abstract**（它没有 `abstract` 关键字，也没有抽象方法）。
> 真实原因：iBatis 2.x 的 `resultMap` 用的是**反射 + 属性名匹配**，不是类型系统，所以"结构相同"就够了。这也是为什么 iBatis 的 `resultClass` 甚至支持 `java.util.HashMap`——它根本不关心类的继承树。

> [!question] 自测
> 如果 `<discriminator>` 的所有 `<subMap>` 都没命中（比如 `type` 列冒出一个新值 `'MAGAZINE'`），会发生什么？
> 答：回退到**父 `resultMap` 的 `class`**，即产出 `Document` 对象；字段按父映射填充。所以父映射必须能独立工作，不能只当"抽象基类"用。

---

### 2.7 POrder.java —— 采购订单 POJO（工程里唯一的显式无参构造）

> [!tip] 定位
> 字段最少（`orderid` + `orderName`），且是 4 个文档类里**唯一显式写出 `public POrder()`** 的。

#### 2.7.1 职责

- 采购订单实体，作为 `<discriminator>` 命中 `PORDER` 时的映射目标。
- **未被工程中任何 Java 代码引用**（已全量核对 22 个文件的交叉引用），只在映射文件里被 `resultMap` 的 `class` 引用（**推断**）。

#### 2.7.2 关键代码解读

```java
public class POrder {
	private String orderid;
	private String orderName;      // 驼峰命名，与 Book 的 doc_id 形成命名风格对照

	public POrder() {              // ★ 工程里唯一显式声明的无参构造（除 Account/Acct 外）
	}

	public void setOrderid(String orderid) { this.orderid = orderid; }
	public String getOrderid() { return orderid; }
	public void setOrderName(String orderName) { this.orderName = orderName; }
	public String getOrderName() { return orderName; }
}
```

#### 2.7.3 涉及的 iBatis 配置

- `resultMap` 的 `class="com.sjw.demo.ibatis.POrder"` → iBatis 反射调 `POrder()`。
- 只有 2 个字段，作为 `<subMap>` 目标时**必须**在子 `resultMap` 里声明 `orderid`/`orderName` 两列，否则映射出来是空对象。

#### 2.7.4 易错点

> [!warning] 无参构造与"未声明构造函数"不是一回事
> | 情况 | 是否有无参构造 | iBatis 能否实例化 |
> |---|---|---|
> | 什么都不写（如 `Book`、`Document`、`NewsPaper`） | 编译器**自动生成** public 无参构造 | ✅ 可以 |
> | 显式写 `public POrder()` | 有 | ✅ 可以 |
> | 只写 `public Account(int userid)` | **没有** | ❌ 报实例化失败，必须走 `queryForObject(id, param, resultObject)` |

> [!warning] 本类无 `toString()`，日志里打印不出内容
> `POrder` 是工程里**唯一没有 `toString()`** 的实体（另有 `PrimitiveResult`）。`MainQry` 打印 `Qry.discriminator` 的结果时，命中 `POrder` 的行会输出成 `com.sjw.demo.ibatis.POrder@1a2b3c` 这种默认形式，看起来像"查出来是空对象"，其实是**没重写 `toString()`**。排查时容易误判。

---

### 2.8 OrderInfo.java —— 1:N 集合里的"N"

> [!tip] 定位
> `AccountInfo.orderList` 的元素类型（见 §2.2）。`MainQry` 的 `Qry.getAccountInfoList` / `Qry.getAccountInfoListN` 查出的就是它的集合。

#### 2.8.1 职责

- 订单实体：`orderid` / `itemid` / `description`，**全 `String`**。
- 作为复杂集合映射中被嵌套的那一级，对应 `resultMap` 里的 `<result property="orderList" resultMap="...orderInfoResult"/>`。

#### 2.8.2 关键代码解读

```java
public class OrderInfo {
	private String orderid;      // 订单号
	private String itemid;       // 商品号
	private String description;

	public String toString() {   // ★ toString() 写在类最前面（风格上略怪，但不影响）
		return "OrderInfo "+orderid+" "+itemid+" "+description;
	}
	// ... 3 个字段的标准 getter/setter
}
```

#### 2.8.3 涉及的 iBatis 配置

```xml
<!-- 嵌套用的子 resultMap（推断，非原文） -->
<resultMap id="orderInfoResult" class="com.sjw.demo.ibatis.OrderInfo">
  <result property="orderid"     column="orderid"/>
  <result property="itemid"      column="itemid"/>
  <result property="description" column="description"/>
</resultMap>

<!-- 父 resultMap：join 方案必须写 groupBy -->
<resultMap id="accountInfoResult" class="com.sjw.demo.ibatis.AccountInfo" groupBy="userid">
  <result property="userid"      column="userid"/>
  <result property="description" column="description"/>
  <result property="orderList"   resultMap="orderInfoResult"/>
</resultMap>
```

#### 2.8.4 易错点

> [!warning] 集合属性必须有 `setter`，且 iBatis 是"add"而非"set"
> iBatis 填充集合属性时，会先 `getOrderList()` 拿到集合，再往里 `add(...)`。所以：
> - 有 `setOrderList` 但 `getOrderList()` 返回 `null` → **NPE**；
> - `AccountInfo` 在**声明处就 `new ArrayList<>()`**（§2.2），正是为了规避这一点——**这是值得抄的写法**。
> 另注：iBatis **不会**调用 `setOrderList()` 整体替换集合（那是 MyBatis 3 部分场景的行为），而是复用已有实例。

> [!question] 自测
> 为什么 `OrderInfo` 三个字段全用 `String` 而不是 `int`？
> 答：订单号/商品号常常是带前导零或有字母的编码，`String` 最安全。代价是做数值比较前要转换，且在 `<dynamic>` 里判空要用 `<isNotEmpty>` 而不是 `<isNotNull>`。

---

### 2.9 OrderItem.java —— 订单明细（工程里的"孤儿类"，含 private getter 陷阱）

> [!tip] 定位
> 与 `OrderInfo` 名字极像，但**字段是 `int itemid` + `String description`**，且**没有被工程里任何 Java 代码引用**（已全量核对 22 个文件交叉引用）。它是留给映射文件直接用的 POJO。

#### 2.9.1 职责

- 订单明细实体：`itemid`（`int`）+ `description`。
- 演示点（**推断**）：配合 `resultMap` 或 **类型处理器** 使用；同时它身上有一个非常有教学价值的缺陷——`private` 的 getter/setter。

#### 2.9.2 关键代码解读

```java
public class OrderItem {
	private int itemid;
	private String description;

	public String toString() {
		return "OrderItem"+itemid+" "+description;
	}

	private void setItemid(int itemid) {      // ★★ private！不是 public
		this.itemid = itemid;
	}

	private int getItemid() {                 // ★★ private！不是 public
		return itemid;
	}

	public void setDescription(String description) { this.description = description; }
	public String getDescription() { return description; }
}
```

#### 2.9.3 涉及的 iBatis 配置

- 若作为 `resultClass`/`resultMap` 的 `class`，iBatis 需要给 `itemid` 赋值 → 依赖 `itemid` 这个**属性**。
- 属性是否存在，由 **`java.beans.Introspector`** 判定，而它**只识别 `public` 的 getter/setter**。`private getItemid/setItemid` 不构成 Bean 属性。

#### 2.9.4 易错点

> [!warning] `private` 的 getter/setter → JavaBean 属性"消失"
> 这是本文件最重要的考点。对比：
> | 方法 | 是否构成 JavaBean 属性 `itemid` | iBatis 自动映射 |
> |---|---|---|
> | `public int getItemid()` | ✅ 是 | ✅ 正常 |
> | `private int getItemid()` | ❌ 否（`Introspector` 忽略非 public） | ❌ 找不到 `itemid` 属性 |
>
> iBatis 2.x 的 `ComplexBeanProbe` 在找不到 read/write 方法时会**退化为直接字段反射**（`Field.setAccessible(true)`），因此**有可能**仍然写成功——但这依赖 JDK 版本与 `SecurityManager` 策略，在受限环境（JDK 9+ 强封装、开启安全管理器）会直接失败。
> **结论：不要依赖这种退化行为。POJO 的 getter/setter 一律写 `public`。**
>
> 补充：**语料中没有任何代码或 XML 使用 `OrderItem`**，因此无法从运行结果验证它到底走的是哪条路径。此处只做风险标注，不下"能跑/不能跑"的结论。

> [!warning] `OrderItem` 与 `OrderInfo` 极易混淆
> | | `OrderInfo`（§2.8） | `OrderItem`（§2.9） |
> |---|---|---|
> | 字段 | `orderid`(String) / `itemid`(String) / `description` | `itemid`(**int**) / `description` |
> | 访问符 | 全部 `public` | `itemid` 的 getter/setter 是 `private` |
> | 是否被引用 | ✅ `AccountInfo.orderList` 的元素 | ❌ 无 |
> | 无参构造 | 隐式生成 | 隐式生成 |
> 复习时务必分清：**复杂集合映射用的是 `OrderInfo`**。

---

### 2.10 PrimitiveResult.java —— 基本类型结果的 Bean 包装器

> [!tip] 定位
> 全文最关键的小类（13 行）。它回答了一个 iBatis 的根本限制：**iBatis 只返回 `Object`，所以拿不到 `int`。**

#### 2.10.1 职责

- 只有一个 `int orderCount` 字段 + getter/setter。
- 作为 `Account.getPrimitiveById` 语句的 `resultMap` 目标类，把 `SELECT COUNT(*)` 这类**单列单行**结果包装成对象再取出来。

#### 2.10.2 关键代码解读

```java
public class PrimitiveResult {
	private int orderCount;      // ★ 基本类型 int，不是 Integer

	public void setOrderCount(int orderCount) { this.orderCount = orderCount; }
	public int getOrderCount() { return orderCount; }
}
```

`Main` 里的用法：

```java
// 需要取得int基本类型的结果，ibatis将其映射为bean
PrimitiveResult result = (PrimitiveResult) sqlMap.queryForObject(
        "Account.getPrimitiveById", null);
System.out.println("resultMap测试: "+result.getOrderCount());
```

#### 2.10.3 涉及的 iBatis 配置 / 三种基本类型取值方案

原文注释（§4.1.6 全文引用）：
> `ibatis能把结果映射为任意类型，但是由于它只返回Object实例。基本类型的值就必须在下面的形式之一来包装：简单包装类型，bean或者map`

| 方案 | 写法 | 映射配置 | 本工程用例 |
|---|---|---|---|
| **A. 简单包装类型** | `(Integer) sqlMap.queryForObject("Account.getOrderCount", "2011")` | `resultClass="java.lang.Integer"` | ✅ `Main` 已用 |
| **B. Bean 包装** | `(PrimitiveResult) queryForObject("Account.getPrimitiveById", null)` | `resultMap` → `class="...PrimitiveResult"` | ✅ `Main` 已用 |
| **C. Map 包装** | `queryForMap("Account.getPrimitiveById1", null, "orderCount")` | `resultClass="java.util.HashMap"` | ⚠️ `Main` 中被**注释掉** |

对应映射（**推断**）：

```xml
<!-- A：包装类型 -->
<select id="getOrderCount" resultClass="java.lang.Integer" parameterClass="java.lang.String">
  SELECT COUNT(*) FROM orders WHERE orderyear = #value#
</select>

<!-- B：Bean 包装，用 resultMap 把列 orderCount 映射到属性 orderCount -->
<resultMap id="primitiveResult" class="com.sjw.demo.ibatis.PrimitiveResult">
  <result property="orderCount" column="orderCount"/>
</resultMap>
<select id="getPrimitiveById" resultMap="primitiveResult">
  SELECT COUNT(*) AS orderCount FROM porder
</select>
```

#### 2.10.4 易错点

> [!warning] 方案 C 在 `Main` 里被注释掉了，不要以为它是"第三种可用写法"
> 原文第 72-73 行：
> ```java
> //Map map4 = sqlMap.queryForMap("Account.getPrimitiveById1", null, "orderCount");
> //System.out.println(map4);
> ```
> 这两行是**注释状态**，说明该方案在原工程中**未跑通或未验证**。`getPrimitiveById1` 这个 statement 是否存在也**无法从语料确认**。复习时按"作者留下的待验证想法"理解，不要当既成事实。

> [!note] 核心考点：`resultClass="int"` 是错的，要写 `java.lang.Integer`
> iBatis 的 `resultClass` 别名表里 `int` 通常映射到 `Integer`（包装类），但**不同版本别名解析不一致**。要拿"基本类型"，最稳的是显式写 `resultClass="java.lang.Integer"`，然后 `(Integer)` 强转并**判空**——`COUNT(*)` 永远有值，但 `SUM()` / `MAX()` 在空表上返回 `NULL`，强转成 `int` 时解箱会 **NPE**。
> 这正是 `PrimitiveResult.orderCount` 声明为 `int` 的潜在隐患：若列为 `NULL`，`setOrderCount(int)` 无法接收 `null`，iBatis 会抛类型转换异常。稳妥写法是 `Integer orderCount`。

---

### 2.11 Users.java —— `Y/N ↔ Boolean` 类型处理器的落点

> [!tip] 定位
> 唯一带 `boolean enabled` 字段的实体，与 §6 的 `YesNoTypeHandlerCallback` 是配套关系：**数据库存 `'YES'`/`'NO'` 字符串，Java 侧要 `boolean`。**

#### 2.11.1 职责

- 用户实体：`userId` / `userName` / `enabled`。
- 演示**自定义 类型处理器**的挂载效果——没有 `YesNoTypeHandlerCallback`，`enabled` 列的字符串无法自动变成 `boolean`。

#### 2.11.2 关键代码解读

```java
public class Users {
	private String userId;
	private String userName;
	private boolean enabled;                      // ★ 基本类型 boolean

	public void setUserId(String userId) { this.userId = userId; }
	public String getUserId() { return userId; }
	public void setUserName(String userName) { this.userName = userName; }
	public String getUserName() { return userName; }

	public void setEnabled(boolean enabled) { this.enabled = enabled; }
	public boolean isEnabled() { return enabled; }   // boolean 的 getter 是 isEnabled()
}
```

#### 2.11.3 涉及的 iBatis 配置

```xml
<!-- 局部挂法：在某个 resultMap 的 <result> 上挂（推断） -->
<resultMap id="usersResult" class="com.sjw.demo.ibatis.Users">
  <result property="userId"   column="user_id"/>
  <result property="userName" column="user_name"/>
  <result property="enabled"  column="enabled"
          typeHandler="com.sjw.demo.ibatis.YesNoTypeHandlerCallback"
          nullValue="NO"/>      <!-- ★ 见 §6：列值为 null 时先换成 "NO" 再调 valueOf() -->
</resultMap>
```

> [!info] `Users` 类**未被任何 Java 代码引用**（已核对，避免误读）
> 全量交叉引用核对结果：`Users` 在 `Main.java` 中确实出现过一次，但那是 **statement id `Account.getLikeUsers` 里的子串**（`getLikeUsers`），**不是对 `Users` 类的引用**。
> 结论：`Users` 在 22 个文件的 Java 代码里**没有任何实例被创建或强转**，它只可能出现在映射文件的 `resultMap class="...Users"` 里（语料无 XML，无法验证）。它的作用是配合 §6 `YesNoTypeHandlerCallback` 做**配置演示**。

#### 2.11.4 易错点

> [!warning] `boolean` 与 `Boolean` + `nullValue` 的组合是三态陷阱
> `Users.enabled` 是 `boolean`（基本类型），**不能表示 `null`**。当数据库 `enabled` 列为 `NULL` 时：
> 1. iBatis 先用 `nullValue="NO"` 把 `NULL` 换成字符串 `"NO"`；
> 2. 再调 `YesNoTypeHandlerCallback.valueOf("NO")` → `Boolean.FALSE`；
> 3. 最后塞进 `setEnabled(boolean)` → **解箱为 `false`**。
> 结果：`NULL` 和 `'NO'` 在 Java 侧**都变成 `false`，无法区分**。若业务需要区分"未填写"与"明确禁用"，必须把字段改成 `Boolean`（包装类）。

> [!warning] `userId` 是驼峰、`USERID` 是大写——`queryForMap` 的 key 参数要跟着变
> §4.1.3 里 `Account` 用的是 `queryForMap(..., "USERID")`（**全大写**）。而本类属性名是 `userId`（驼峰）。iBatis 取属性值时对大小写的处理并不宽松——**传错大小写会抛 `找不到属性` 异常**。复习时记住：`queryForMap` 的第 3/4 个参数写的是**Java 属性名**，必须与 getter 推导出的名字完全一致。

---

## 三、DAO 接口与实现层（iBatis DAO Framework）

> [!abstract] 本篇主线
> iBatis 除了 SQL Map 还有一套**独立的 DAO 框架**（包 `com.ibatis.dao.client`），它与 SQL Map **可以完全分开使用**。本工程用 `AccountDao` + `AccountDaoImpl` + `MainDao` 三个文件演示这套框架的**最小可用形态**：
> `dao.xml` → `DaoManagerBuilder.buildDaoManager()` → `DaoManager`（单例）→ `getDao(AccountDao.class)` → 实现类 `AccountDaoImpl`（继承 `SqlMapDaoTemplate`）。
> 核心价值：**业务代码只依赖接口，且用 `Class` 而不是字符串去拿实现**（原文注释明确解释了为什么不用字符串）。

---

### 3.1 AccountDao.java —— DAO 接口

> [!tip] 定位
> 9 行接口，是 `MainDao` 里 `getDao(AccountDao.class)` 的入参。注意它**不继承任何 iBatis 接口**，也不抛 `SQLException`——异常被 DAO 框架转成了运行时异常。

#### 3.1.1 职责

- 声明三个数据访问方法，作为**业务层与持久层的契约**。
- 方法签名刻意**不声明 `throws SQLException`**：这是 iBatis DAO 框架的设计——`SqlMapDaoTemplate` 会把 `SQLException` 包装成运行时异常抛出，从而**不污染上层签名**（对比 §4.2 `MainDML` 的 `main` 直接声明 `throws SQLException`）。

#### 3.1.2 关键代码解读

```java
package com.sjw.demo.ibatis;

import java.util.List;

public interface AccountDao {
	public void insert(Account account);                  // 插入单个账户
	public void update(Account account);                  // 更新单个账户
	public List<Account> getAccountList(Account account);  // 按条件查列表（泛型 List<Account>）
}
```

| 方法 | 参数 | 返回 | 对应 SQL Map 语句（见 §3.2） |
|---|---|---|---|
| `insert` | `Account` | `void` | `Dao.insert` |
| `update` | `Account` | `void` | `Dao.update` |
| `getAccountList` | `Account` | `List<Account>` | `Dao.getAccountList` |

#### 3.1.3 涉及的 iBatis API / 配置

- `com.ibatis.dao.client.DaoManager.getDao(Class iface)` —— 用**接口的 `Class` 对象**而非字符串 id 取实现（见 §4.5 原文注释）。
- 接口与实现的绑定写在 **`dao.xml`** 里（不在 `sqlMapConfig.xml`）：

```xml
<!-- dao.xml（推断，非原文） -->
<daoConfig>
  <context>
    <transactionManager type="SQLMAP">
      <property name="SqlMapConfigResource" value="sqlMapConfig.xml"/>
    </transactionManager>
    <dao interface="com.sjw.demo.ibatis.AccountDao"
         implementation="com.sjw.demo.ibatis.AccountDaoImpl"/>
  </context>
</daoConfig>
```

#### 3.1.4 易错点

> [!warning] `<dao>` 的 `implementation` 类必须有 `(DaoManager)` 构造
> DAO 框架实例化实现类时，会**优先找 `public Xxx(DaoManager daoManager)` 这个构造**。§3.2 的 `AccountDaoImpl(DaoManager)` 就是为此存在的。若漏了这个构造，启动即报错。
> 这也是 DAO 框架与 Spring 的关键区别：**iBatis DAO 靠构造注入 `DaoManager`，Spring 靠 `setSqlMapClient`**。

> [!note] 核心考点：为什么用 `Class` 而不是字符串
> `MainDao` 原文注释（§4.5）给出了答案：**用字符串 id 取 DAO，拼错只有在运行时才炸；用 `Class` 取，接口名拼错则编译不过**——把错误从运行时提前到编译期。这与现代依赖注入"按类型查找"的思路一致。

---

### 3.2 AccountDaoImpl.java —— 继承 `SqlMapDaoTemplate` 的实现

> [!tip] 定位
> DAO 框架与 SQL Map 的**粘合层**。它继承 `SqlMapDaoTemplate` 后，就免费获得了 `queryForList` / `insert` / `update` 等模板方法，**不用自己持有 `SqlMapClient`**。

#### 3.2.1 职责

- 实现 `AccountDao` 三个方法，每个方法体都只有一行：转发给继承来的模板方法 + statement id。
- 通过构造把 `DaoManager` 传给父类，让父类能拿到 `SqlMapClient`。

#### 3.2.2 关键代码解读

```java
package com.sjw.demo.ibatis;

import java.util.List;

import com.ibatis.dao.client.DaoManager;
import com.ibatis.dao.client.template.SqlMapDaoTemplate;

public class AccountDaoImpl extends SqlMapDaoTemplate implements AccountDao{

	public AccountDaoImpl(DaoManager daoManager) {
		super(daoManager);          // ★ 把 DaoManager 交给父类，父类据此解析 SqlMapClient
	}

	public List<Account> getAccountList(Account account) {
		return queryForList("Dao.getAccountList", account);   // 模板方法，无需 sqlMap 前缀
	}

	public void insert(Account account) {
		insert("Dao.insert", account);
	}

	public void update(Account account) {
		update("Dao.update", account);
	}
}
```

#### 3.2.3 涉及的 iBatis API —— `SqlMapDaoTemplate`

| 继承来的模板方法 | 等价的 `SqlMapClient` 调用 |
|---|---|
| `queryForList(String id, Object param)` | `sqlMap.queryForList(id, param)` |
| `queryForObject(String id, Object param)` | `sqlMap.queryForObject(id, param)` |
| `insert(String id, Object param)` | `sqlMap.insert(id, param)` |
| `update(String id, Object param)` | `sqlMap.update(id, param)` |
| `delete(String id, Object param)` | `sqlMap.delete(id, param)` |
| `getSqlMapClient()` | 直接暴露底层 `SqlMapClient`（需要高级操作时用） |

> [!note] 核心考点：`SqlMapDaoTemplate` 帮你做了什么
> 1. **免去样板代码**：不用每个方法都 `try/catch SQLException`；
> 2. **异常转译**：`SQLException` → iBatis 的运行时异常（`com.ibatis.dao.client.DaoException`），所以接口方法（§3.1）可以不写 `throws`；
> 3. **事务上下文**：配合 `dao.xml` 里的 `<transactionManager>`，DAO 方法可自动纳入事务。
> 代价：**多一层间接**，且 DAO 框架在 MyBatis 3 时代已被**彻底移除**（MyBatis 只保留 SQL Map 部分，DAO 交给 Spring）。这也是为什么今天很少见到 `SqlMapDaoTemplate`。

#### 3.2.4 易错点

> [!warning] statement id 用的是新命名空间 `Dao.*`，不是 `Account.*`
> 三个方法用的 id 是 `Dao.getAccountList` / `Dao.insert` / `Dao.update`，与 `Main`（`Account.*`）、`MainQry`（`Qry.*`）都不同。
> 这说明工程里**还有一个 `Dao.xml`（或某个 `<sqlMap namespace="Dao">`）映射文件**。§1.6 的目录推断里我漏列了它——**此处补充：映射文件清单应至少包含 `Account.xml` / `DML.xml` / `Dynamic.xml` / `Qry.xml` / `Cache.xml` / `Dao.xml`**。
> 复习时记住：**statement id 的命名空间与 Java 包名无关**，只由 XML 里 `<sqlMap namespace="...">` 决定。

> [!warning] `insert()` 的返回值被丢弃了
> `AccountDao.insert` 声明为 `void`，而 `SqlMapDaoTemplate.insert(id, param)` 实际**有返回值**（新主键，见 §2.3.4）。接口签成 `void` 后，**调用方拿不到生成的主键**，只能靠 `<selectKey>` 回填到 `account.userid` 上再读——而 `MainDao`（§4.5）正是这么用的（`account` 对象在 `dao.insert(account)` 后仍可访问）。
> 若业务需要主键，要么改接口返回 `Object`，要么依赖 `keyProperty` 回填。

> [!question] 自测
> `MainDao` 里 `dao.insert(account)` 之后，怎么拿到数据库生成的主键？
> 答：读 `account.getUserid()`——前提是 `Dao.insert` 的映射里配了 `<selectKey keyProperty="userid">`（语料无 XML，无法确认是否配了）。**原文未验证此点**，属于待确认项。

---

## 四、主程序示例层（Main* —— 工程的真正主线）

> [!abstract] 本篇主线
> 6 个 `Main*` 类各自是一段可独立运行的 `main()`，分别覆盖 iBatis 的六大能力面。它们**互不依赖、可单独执行**，复习时建议按 `Main`（查询 API）→ `MainDML`（写与存储过程）→ `MainDynamic`（动态 SQL）→ `MainQry`（高级查询与事务）→ `MainCache`（缓存）→ `MainDao`（DAO 框架）的顺序过一遍。
> 每个 `Main` 的前 3 行都是**同一段启动骨架**（§1.2），区别只在后面的 API 调用。

> [!tip] 六个 Main 的一句话分工
> | Main | 命名空间 | 主题 | 关键考点 |
> |---|---|---|---|
> | `Main` | `Account.*` | 查询 API 全家桶 | `queryForObject/List/Map`、`$` 内联、`Integer` 包装 |
> | `MainDML` | `DML.*` | 写操作 + 存储过程 | `insert`、`<selectKey>`、Oracle function/procedure/cursor |
> | `MainDynamic` | `Dynamic.*` | **动态SQL** + 分页 | `<dynamic>`、null 分支、`PaginatedList` |
> | `MainQry` | `Qry.*` | 高级查询 + 事务 | XML 参数/结果、复杂集合、鉴别器、`RowHandler`、四种事务 |
> | `MainCache` | `Cache.*` | 缓存 | `cacheModel` 命中与失效 |
> | `MainDao` | `Dao.*` | DAO 框架 | `DaoManager` 单例、`getDao(Class)` |

---

### 4.1 Main.java —— 查询 API 全家桶

> [!tip] 定位
> 工程的"Hello World ++"。一段 `main` 里塞了 **7 组演示**：三参 `queryForObject`、带分页的 `queryForList`、`queryForMap` 的两种形态、`$` 内联 LIKE、动态 SQL 参数、`Integer` 包装类型、`resultMap` 包装基本类型。
> 配套命名空间 `Account.*`。

#### 4.1.1 职责与演示清单

| 序号 | 演示点 | statement id | API |
|---|---|---|---|
| ① | 三参 `queryForObject`（复用传入对象） | `Account.queryObject` | `queryForObject(id, param, resultObject)` |
| ② | 带 `skip/max` 的分页列表 | `Account.queryList` | `queryForList(id, param, 0, 2)` |
| ③ | `queryForMap` 三参（key 是属性） | `Account.queryMap` | `queryForMap(id, param, "USERID")` |
| ④ | `queryForMap` 四参（key、value 都是属性） | `Account.queryMap` | `queryForMap(id, param, "USERID","USERNAME")` |
| ⑤ | `$` 内联参数做 LIKE | `Account.getLikeUsers` | `queryForMap(id, "employee", "USERID")` |
| ⑥ | `paramMap` 驱动动态 SQL | `Account.getDynamic` | `queryForMap(id, paramMap, "USERID")` |
| ⑦ | 基本类型结果的两种包装 | `Account.getOrderCount` / `Account.getPrimitiveById` | `queryForObject` |

#### 4.1.2 启动骨架（6 个 Main 共用）

```java
// 配置ibatis的sqlMapConfig
String resource = "sqlMapConfig.xml";
Reader reader = Resources.getResourceAsReader(resource);

// 获得sqlMap
SqlMapClient sqlMap = SqlMapClientBuilder.buildSqlMapClient(reader);
```

- `Resources`（`com.ibatis.common.resources.Resources`）：从 **classpath** 找资源，返回 `Reader`。找不到时抛 `IOException`/`RuntimeException`。
- `SqlMapClientBuilder.buildSqlMapClient(Reader)`：解析整个配置（数据源 + 事务 + 所有 `<sqlMap>`），返回**线程安全**的 `SqlMapClient`。
- 本工程**没有用连接池配置**（语料无 XML），但 `MainQry` 里又手工 `DriverManager.getConnection(...)`，说明主配置里的 `<transactionManager type="JDBC">` 用的是 iBatis 自带 `SimpleDataSource`。

#### 4.1.3 演示①：三参 `queryForObject`

```java
// queryForObject
Account account2 = new Account(2);
// 加入account2参数用于Account没有默认的构造函数
Account account = (Account) sqlMap.queryForObject(
        "Account.queryObject", 1, account2);
System.out.println((account2 == account) + " " + account);
```

| 参数位 | 值 | 含义 |
|---|---|---|
| 1 | `"Account.queryObject"` | statement id |
| 2 | `1` | 传给 SQL 的参数（主键） |
| 3 | `account2` | **结果容器**，iBatis 把结果填进它而不是 new 一个 |

> [!warning] 原文矛盾（再次强调，见 §2.1.4）
> 注释写"用于 Account 没有默认的构造函数"，但 `Account.java` **有** `public Account() {}`。原因不成立。
> 真正被验证的是 `account2 == account` → 输出 `true`，即**返回的就是你传入的那个对象**。

#### 4.1.4 演示②：`queryForList` 的 `skip/max` 分页

```java
// queryForList
List list = sqlMap.queryForList("Account.queryList", null, 0, 2);
System.out.println(list);
```

| 参数 | 值 | 含义 |
|---|---|---|
| `skip` | `0` | 跳过前 0 条 |
| `max` | `2` | 最多取 2 条 |

- 与 `queryForPaginatedList`（§4.3.4）的区别：`skip/max` 是**真·分页参数**，由 iBatis 交给 JDBC `ResultSet` 层面做限制（`Statement.setMaxRows` 或游标推进），**不一定**生成数据库端的 `LIMIT`/`ROWNUM`（取决于方言与版本）。
- 参数传 `null`，说明该语句**无需参数**——此时映射文件里应**省略 `parameterClass`**，或写 `parameterClass="java.util.Map"` 但不用它。

#### 4.1.5 演示③④⑤⑥：`queryForMap` 与动态 SQL 参数

```java
// queryForMap key为大写，是Account的属性
Map map = sqlMap.queryForMap("Account.queryMap", null, "USERID");
System.out.println("queryForMap测试: " + map);
// key value都是Account的属性
Map map1 = sqlMap.queryForMap("Account.queryMap", null, "USERID", "USERNAME");
System.out.println("queryForMap带第四个参数测试: " + map1);

// 使用内联参数$进行like测试
Map map2 = sqlMap.queryForMap("Account.getLikeUsers", "employee", "USERID");
System.out.println("like $测试: " + map2);

// 通过定义的paramMap作为动态sql中的参数传递给queryForMap
HashMap paramMap = new HashMap();
paramMap.put("includePassword", false);   // → 控制 <isTrue property="includePassword">
paramMap.put("city", null);               // → 控制 <isNotNull property="city">
paramMap.put("userid", 1);
Map map3 = sqlMap.queryForMap("Account.getDynamic", paramMap, "USERID");
System.out.println("动态sql测试: " + map3);
```

`queryForMap` 四个重载对照：

| 调用 | 结果 Map 的 key | 结果 Map 的 value |
|---|---|---|
| `queryForMap(id, param, "USERID")` | `account.getUserid()` 的值 | **整个 `Account` 对象** |
| `queryForMap(id, param, "USERID", "USERNAME")` | `account.getUserid()` 的值 | `account.getUsername()` 的值 |

对应的动态 SQL 映射（**推断**）：

```xml
<select id="getDynamic" resultClass="com.sjw.demo.ibatis.Account"
        parameterClass="java.util.Map">
  SELECT
    userid, username, groupname, city
    <isTrue property="includePassword">       <!-- false → 不查 password 列 -->
      , password
    </isTrue>
  FROM account
  <dynamic prepend="WHERE">                   <!-- 动态拼接，自动处理多余的 AND -->
    <isNotNull property="city">               <!-- city 为 null → 该条件整体不出现 -->
      city = #city#
    </isNotNull>
    <isNotNull property="userid">
      AND userid = #userid#
    </isNotNull>
  </dynamic>
</select>
```

> [!note] 核心考点：`paramMap` 是"无实体时的参数容器"
> 当查询参数不成形（不是某个现成 POJO）时，iBatis 推荐用 `java.util.Map` 当 `parameterClass`，key 就是 SQL 里的 `#xxx#` 名与动态标签的 `property` 名。
> `paramMap.put("city", null)` 这个动作很关键：**必须把 key 放进 Map，且值为 `null`**，`<isNotNull>` 才会判定为 null 从而剔除条件。若压根不 put 这个 key，`<isNotNull>` 同样为 false，但 `<isPropertyAvailable>` 的行为就不同了——这两者的区别是动态 SQL 的高频考点（见 §4.3.2）。

> [!warning] `queryForMap` 的 key 重复时**静默覆盖**
> `HashMap` 语义：若两条记录的 `USERID` 相同，后一条会**覆盖**前一条，`Map.size()` 小于结果行数且**不报错**。用 `queryForMap` 前必须确认 key 列唯一（通常是主键）。

> [!warning] `"USERID"` 全大写 vs `Account` 的属性名 `userid`
> `Account` 的属性名由 getter 推导是 **`userid`**（小写）。这里传的是 `"USERID"`。iBatis 取值时对属性名的大小写处理在不同版本有差异（`ClassInfo` 会做大小写不敏感回退），**能跑通是因为 iBatis 做了回退**，不代表可以随便写。稳妥写法：与属性名**完全一致**。

#### 4.1.6 演示⑦：基本类型结果的包装（原文注释全文引用）

```java
/*
 * ibatis能把结果映射为任意类型，但是由于它只返回Object实例。基本类型的值就必须在
 * 下面的形式之一来包装：简单包装类型，bean或者map
 */
// ibatis不允许直接获得基本类型的结果，但是它允许获得包装类型
Integer count = (Integer) sqlMap.queryForObject(
        "Account.getOrderCount", "2011");
System.out.println("包装类型: " + count);
// 需要取得int基本类型的结果，ibatis将其映射为bean
PrimitiveResult result = (PrimitiveResult) sqlMap.queryForObject(
        "Account.getPrimitiveById", null);
System.out.println("resultMap测试: "+result.getOrderCount());
// 需要取得int基本类型的结果，ibatis将其映射为Map
//Map map4 = sqlMap.queryForMap("Account.getPrimitiveById1", null, "orderCount");
//System.out.println(map4);
```

| 方案 | 代码 | 状态 |
|---|---|---|
| 简单包装类型 | `(Integer) queryForObject("Account.getOrderCount", "2011")` | ✅ 实际执行 |
| bean 包装 | `(PrimitiveResult) queryForObject("Account.getPrimitiveById", null)` | ✅ 实际执行 |
| map 包装 | `queryForMap("Account.getPrimitiveById1", null, "orderCount")` | ⚠️ **被注释掉，未验证** |

- `Account.getOrderCount` 的参数是字符串 `"2011"`（年份），返回该年订单数。
- 详见 §2.10.3 的三方案对比表与 §2.10.4 的易错点。

#### 4.1.7 易错点汇总

> [!warning] `Account.getLikeUsers` 传 `"employee"` 却期望 LIKE 生效
> 传的参数**不含通配符 `%`**。要让 LIKE 生效，映射里必须写成 `LIKE '%$value$%'` 或 `LIKE '%' || #value# || '%'`，不能是 `LIKE #value#`。详见 §1.4。
> 同时注意：用 `$` 拼 LIKE 意味着 `employee` 这个值直接进入 SQL 文本，**存在 **SQL注入** 风险**；正确做法是用 `||` 拼接 + `#` 占位符。

> [!question] 自测（合上代码能答出算过关）
> 1. `queryForObject(id, param, resultObject)` 与 `queryForObject(id, param)` 的返回值有什么不同？
> 2. `queryForList(id, param, 0, 2)` 中 `0` 和 `2` 分别是什么？与 `queryForPaginatedList(id, param, 2)` 有何区别？
> 3. `queryForMap` 第 4 个参数是"什么"？（答：结果对象的某个**属性名**，该属性的值作为 Map 的 value）
> 4. 为什么 iBatis 不能直接返回 `int`？（答：只返回 `Object`，基本类型必须包装）
> 5. `paramMap.put("city", null)` 想要触发哪个动态标签的哪个分支？

---

### 4.2 MainDML.java —— 写操作与存储过程

> [!tip] 定位
> 覆盖 iBatis 的**写路径**：`insert`（内联参数 vs 外部参数两种写法）、`<selectKey>` 主键返回、**Oracle 存储函数（function）**、**存储过程（procedure）**、**游标（cursor）返回**。
> 配套命名空间 `DML.*`。注意 `main` 签名是 `throws IOException, SQLException`——**它不像 §3 的 DAO 那样把 `SQLException` 转运行时异常**。

#### 4.2.1 职责与演示清单

| 序号 | 演示点 | statement id | 状态 |
|---|---|---|---|
| ① | 内联参数 insert | `DML.insertWithInLineInfo` | ⚠️ 被注释 |
| ② | 外部参数 insert | `DML.insertWithExternalInfo` | ⚠️ 被注释 |
| ③ | `<selectKey>` 返回主键 | `DML.insert` | ⚠️ 被注释 |
| ④ | 无 selectKey 的 insert | `DML.insert1` | ⚠️ 被注释 |
| ⑤ | **Oracle function** 返回值 | `DML.in_example` | ✅ 执行 |
| ⑥ | **Oracle procedure**（swap） | `DML.swapProcedure` | ✅ 执行 |
| ⑦ | **Oracle cursor** 结果集 | `DML.cursorPro` | ✅ 执行 |

> [!warning] 7 个演示里 4 个被注释掉了
> ① ② ③ ④ 全在注释里，**只有 ⑤⑥⑦ 三个存储过程演示真正执行**。复习时别把被注释的当成可运行路径。

#### 4.2.2 演示①②：`insert` 的内联参数 vs 外部参数

```java
Account account = new Account();
account.setUserid(10);
account.setUsername("wang");
account.setPassword("wang");
account.setGroupname("waht");
account.setCity("xi'an");
// 插入数据(内联参数和外部参数的客户端调用完全一致)
// sqlMap.insert("DML.insertWithInLineInfo", account);

// sqlMap.insert("DML.insertWithExternalInfo",account);
```

| 写法 | 映射文件形态 | 客户端调用 |
|---|---|---|
| **内联参数映射** | `VALUES (#userid#, #username#, ...)` —— 参数直接写在 SQL 里 | `insert(id, account)` |
| **外部参数映射** | `<parameterMap id="...">` + `<parameter property="userid"/>`，SQL 里写 `VALUES (?, ?, ...)` | `insert(id, account)` |

> [!note] 核心考点（原文注释原话）
> `// 插入数据(内联参数和外部参数的客户端调用完全一致)` —— **这两种写法只是映射文件不同，Java 侧代码一模一样**。
> 取舍：
> - **内联（推荐）**：`#property#` 直观，可指定 `jdbcType`/`nullValue`/`typeHandler`，现代首选；
> - **外部 `<parameterMap>`**：iBatis 2 遗留，能显式控制参数顺序与类型，但啰嗦且**不支持 `#{}` 里的内联属性**；MyBatis 3 已**彻底移除** `parameterMap`。

#### 4.2.3 演示③④：`<selectKey>` 与 insert 返回值

```java
Acct acct = new Acct();
acct.setUsername("sjw");
acct.setPassword("sjw");
acct.setGroupname("itman");
acct.setSeqName("acct_seq.nextval");
// insert的返回值只有使用主键<selectKey>时才有
// Integer resultPk = (Integer) sqlMap.insert("DML.insert", acct);
// System.out.println(resultPk);
// sqlMap.insert("DML.insert1", acct);
```

- `DML.insert`（配 `<selectKey>`）→ 返回值强转成 `Integer` 拿到新主键；
- `DML.insert1`（不配 `<selectKey>`）→ 返回值不用。
- 完整机制见 §2.3.3 / §2.3.4。

#### 4.2.4 演示⑤：调用 Oracle **function** 并取返回值

```java
Map in_example = new HashMap();
in_example.put("a", new Integer(7));
in_example.put("b", new Integer(5));
// 定义函数返回值
in_example.put("result", "");
sqlMap.queryForObject("DML.in_example", in_example);
// 得到返回值
System.out.println("调用oracle function结果: " + in_example.get("result"));
```

- **返回值走 Map 的 out 参数**：先 `put("result", "")` 占位，调用后从 `in_example.get("result")` 读。
- `queryForObject` 的返回值**被丢弃**——真正的输出在 Map 里。
- 映射形态（**推断**）：

```xml
<parameterMap id="inExampleParam" class="java.util.Map">
  <parameter property="a"      jdbcType="INTEGER" mode="IN"/>
  <parameter property="b"      jdbcType="INTEGER" mode="IN"/>
  <parameter property="result" jdbcType="VARCHAR" mode="OUT"/>
</parameterMap>
<procedure id="in_example" parameterMap="inExampleParam">
  { ? = CALL in_example(?, ?) }      <!-- 第一个 ? 是函数返回值 -->
</procedure>
```

> [!note] 核心考点：`mode="OUT"` 是 function/procedure 的关键
> iBatis 靠 `<parameterMap>` 里的 `mode="IN" | "OUT" | "INOUT"` 告诉 JDBC 哪些是输出参数，并在调用后**回填进参数 Map**。
> 函数与过程的 SQL 文本区别：
> | 类型 | JDBC 转义语法 |
> |---|---|
> | function | `{ ? = CALL func_name(?, ?) }` |
> | procedure | `{ CALL proc_name(?, ?) }` |

#### 4.2.5 演示⑥：调用 Oracle **procedure**（交换两个数）

```java
Map<String, Integer> swapProcedure = new HashMap<String, Integer>();
swapProcedure.put("a", new Integer(1));
swapProcedure.put("b", new Integer(2));
Integer swapProcedureVal = (Integer) sqlMap.queryForObject(
        "DML.swapProcedure", swapProcedure);
System.out.println("调用oracle procedure结果: " + swapProcedure + " "
        + swapProcedureVal);
```

- 打印了两样东西：**Map 本身**（看 `a`/`b` 是否被 INOUT 回填交换）和 **`queryForObject` 的返回值**。
- 若 `a`/`b` 在 `<parameterMap>` 里是 `mode="INOUT"`，存储过程交换后 Map 里的值会**变成 2/1**——这正是"swap"这个名字想验证的。

#### 4.2.6 演示⑦：Oracle **cursor**（游标）返回多行

```java
Map<String, Object> cursorProcedure = new HashMap<String, Object> ();

cursorProcedure.put("result", -10);
//sqlMap.queryForObject("DML.cursorPro", cursorProcedure);
sqlMap.queryForList("DML.cursorPro", cursorProcedure);
//List list = (List)cursorProcedure.get("result");
```

- `cursorProcedure.put("result", -10)` 是**占位**（`-10` 是哨兵值），调用后 `result` 会被替换成 `List`。
- 代码里**试了两种调法**：`queryForObject`（被注释）与 `queryForList`（实际执行）——说明作者也不确定游标结果该用哪个 API 收。
- 被注释的 `//List list = (List)cursorProcedure.get("result");` 提示另一种取法：**从 Map 的 OUT 参数里取 `List`**。

> [!warning] 游标（cursor）映射必须用 `mode="OUT"` + `jdbcType="ORACLECURSOR"`
> Oracle 游标在 iBatis 里的标准写法（**推断**）：
> ```xml
> <parameterMap id="cursorParam" class="java.util.Map">
>   <parameter property="result" jdbcType="ORACLECURSOR" mode="OUT" resultMap="xxxResult"/>
> </parameterMap>
> <procedure id="cursorPro" parameterMap="cursorParam">
>   { CALL get_all_cursor(?) }
> </procedure>
> ```
> 关键：`jdbcType="ORACLECURSOR"` 是 iBatis 为 Oracle 游标准备的**专用类型**，且 `OUT` 参数上可以挂 `resultMap` 把游标行映射成对象。
> **语料无 XML，无法确认本工程是否用了 `ORACLECURSOR`**，此处为 iBatis 标准用法说明。

#### 4.2.7 易错点汇总

> [!warning] `main` 声明 `throws SQLException` —— 与 DAO 层风格冲突
> `AccountDao`（§3.1）的方法**不抛** `SQLException`（被 `SqlMapDaoTemplate` 转运行时异常），而 `MainDML.main` 直接 `throws IOException, SQLException`。
> 同一工程两种风格，说明 `MainDML` 是**绕过 DAO 框架直接使用 `SqlMapClient`** 的演示。生产代码应统一：要么全走 DAO 框架，要么全用 Spring 的 `@Repository` + 异常转译。

> [!warning] 存储过程演示强依赖 Oracle
> `acct_seq.nextval`、`in_example`、`swapProcedure`、`cursorPro` 全部是 Oracle 专有能力（序列、游标）。**换库就跑不了**。本工程连接串已印证是 Oracle（§1.6）。

> [!question] 自测
> 1. `insert` 的返回值什么时候才有意义？（答：只有配了 `<selectKey>`）
> 2. 内联参数与外部 `<parameterMap>` 在 Java 侧调用上有区别吗？（答：完全一致，区别只在 XML）
> 3. Oracle function 与 procedure 的 JDBC 转义语法差在哪？（答：`{ ? = CALL f(...) }` vs `{ CALL p(...) }`）
> 4. 想让存储过程的 OUT 参数回填到 Map，XML 里要配什么？（答：`<parameter ... mode="OUT" jdbcType="..."/>`）

---

### 4.3 MainDynamic.java —— 动态 SQL 与分页

> [!tip] 定位
> 唯一引入 `org.apache.log4j.Logger` 的 Main（便于观察 iBatis 生成的最终 SQL）。演示**同一个 statement 在参数不同时生成不同 SQL**，以及两个不同的分页 API。
> 配套命名空间 `Dynamic.*`。

#### 4.3.1 职责与演示清单

```java
Logger log = Logger.getLogger(MainDynamic.class);   // 用于打印 iBatis 生成的 SQL

String resource = "SqlMapConfig.xml";               // ★ 注意大写 S，见 §1.2 警告
Reader reader = Resources.getResourceAsReader(resource);
SqlMapClient sqlMap = SqlMapClientBuilder.buildSqlMapClient(reader);
```

| 序号 | 演示点 | statement id | 关键 |
|---|---|---|---|
| ① | `city` 为 `null` vs 非 `null` 的分支 | `Dynamic.getAccount` | `<isNotNull>` / `<dynamic>` |
| ② | 多条件组合 | `Dynamic.getAccount1` | `groupname` + `username` + `city` |
| ③ | 二元条件（binary） | `Dynamic.binary` | 按位 / 二值判断类标签 |
| ④ | 分页列表 | `Dynamic.commgetall` | `queryForPaginatedList(id, null, 4)` |

#### 4.3.2 演示①：同一语句在 `city` 为 null / 非 null 时生成不同 SQL

```java
Account account = new Account();
account.setCity(null);
System.out.println("city is null: "
        + sqlMap.queryForList("Dynamic.getAccount", account));
account.setCity("xi'an");
System.out.println("city is not null: "
        + sqlMap.queryForList("Dynamic.getAccount", account));
```

- **同一个 `Account` 实例**，只改 `city` 一个字段，同一个 statement 跑两次 → 预期得到**两条不同的 SQL**。
- 注意 `account` 是**复用**的：第一次 `setCity(null)`，第二次 `setCity("xi'an")`，`userid`/`username` 等始终为默认值（`0`/`null`）。

对应的映射（**推断**）：

```xml
<select id="getAccount" resultClass="com.sjw.demo.ibatis.Account"
        parameterClass="com.sjw.demo.ibatis.Account">
  SELECT * FROM account
  <dynamic prepend="WHERE">
    <isNotNull property="city" prepend="AND">
      city = #city#
    </isNotNull>
  </dynamic>
</select>
```

| `city` 值 | `<isNotNull>` 判定 | 生成的 SQL |
|---|---|---|
| `null` | false（条件整体剔除） | `SELECT * FROM account` ← **全表** |
| `"xi'an"` | true | `SELECT * FROM account WHERE city = ?` |

> [!warning] 最危险的坑：条件被剔除 → 变成全表扫描
> `city is null` 那次查询生成的 SQL **没有 WHERE 子句**，会查出**整张 account 表**。
> 生产环境里这意味着：用户没填某个筛选项 → 后端直接全表扫描 → 慢查询 / OOM。
> **正确做法**：要么在 `<dynamic>` 外保证至少有一个恒真条件（`WHERE 1=1`），要么在代码层校验"至少有一个筛选条件"，要么给默认值。

> [!note] 核心考点：`<dynamic prepend="WHERE">` 的 `prepend` 只在"有内容"时才拼
> `<dynamic>` 的 `prepend="WHERE"` **只在其内部至少有一个子条件成立时才输出**；同理子标签的 `prepend="AND"` 由 iBatis **自动去掉第一个多余的 `AND`/`OR`**（这是 iBatis 2 的 `prepend` 机制）。
> 这就是为什么手写 SQL 时常见的 `WHERE 1=1` 技巧在 iBatis 里**不需要**。

#### 4.3.3 演示②：多条件组合

```java
account = new Account();          // ★ 换新对象，避免上一轮的 city 残留
account.setGroupname("sex");
account.setUsername("kick");
account.setCity("xi'an");
System.out.println(sqlMap.queryForList("Dynamic.getAccount1", account));
```

- 三个字段都设值 → 预期 SQL 带三个条件。
- 代码里 `account = new Account();` **重新 new 了一个**，与演示①的复用形成对比——这是避免"脏参数"的写法。

对应的映射（**推断**）：

```xml
<select id="getAccount1" resultClass="...Account" parameterClass="...Account">
  SELECT * FROM account
  <dynamic prepend="WHERE">
    <isNotEmpty property="groupname" prepend="AND"> groupname = #groupname# </isNotEmpty>
    <isNotEmpty property="username"  prepend="AND"> username  = #username#  </isNotEmpty>
    <isNotEmpty property="city"      prepend="AND"> city      = #city#      </isNotEmpty>
  </dynamic>
</select>
```

> [!note] `<isNotNull>` vs `<isNotEmpty>` vs `<isPropertyAvailable>`（高频对比）
> | 标签 | 判定为"真"的条件 | 典型误用 |
> |---|---|---|
> | `<isNotNull property="x">` | 属性值 `!= null` | 空串 `""` 会被判定为**真**（值存在，只是为空） |
> | `<isNotEmpty property="x">` | 非 null **且**非 `""`（集合还要求非空） | 只判 null 的场景用它更安全 |
> | `<isPropertyAvailable property="x">` | **参数对象里存在这个属性**（值可以是 null） | 与 `<isNotNull>` 混淆：`Map` 里 put 了 key 但值为 null 时，`isPropertyAvailable` 为真、`isNotNull` 为假 |
> 本工程 §4.1.5 的 `paramMap.put("city", null)` 正好落在最后一行这个区别上。

#### 4.3.4 演示③：二元条件（binary）

```java
account = new Account();
account.setUserid(1);
System.out.println("binary: "
        + sqlMap.queryForList("Dynamic.binary", account));
```

- 只设 `userid = 1`，语句名是 `binary`。
- **推断**：演示 iBatis 动态标签里的**二元（binary）条件类**标签，即带 `compareValue` / `compareProperty` 的比较型标签——`<isEqual>`、`<isGreaterThan>`、`<isLessThan>` 等（它们属于 `<dynamic>` 的 "binary conditional" 族）。

```xml
<!-- 推断形态：把 userid 与常量比较 -->
<select id="binary" resultClass="...Account" parameterClass="...Account">
  SELECT * FROM account
  <dynamic prepend="WHERE">
    <isGreaterThan property="userid" compareValue="0" prepend="AND">
      userid = #userid#
    </isGreaterThan>
  </dynamic>
</select>
```

> [!warning] 二元标签的 `compareValue` 是**字符串**，比较时会做类型转换
> iBatis 会按 `property` 的类型把 `compareValue` 转换后再比。写 `compareValue="0"` 与 `compareProperty="otherProp"` 二选一，**不能同时写**。语料无 XML，`Dynamic.binary` 的真实标签**无法确认**，此处为 iBatis 通用机制说明。

#### 4.3.5 演示④：`queryForPaginatedList` 分页

```java
/*
 * queryForPaginatedList该方法接受一个pageSize参数，允许控制查询返回的记录数
 */
PaginatedList list = sqlMap.queryForPaginatedList("Dynamic.commgetall",
        null, 4);
Iterator it = list.iterator();
while (it.hasNext())
    System.out.println(it.next());
```

- `PaginatedList` 来自 `com.ibatis.common.util.PaginatedList`。
- `pageSize = 4`；用 `Iterator` 逐条打印。
- `PaginatedList` 还提供了 `nextPage()` / `previousPage()` / `gotoPage(int)` / `isFirstPage()` 等翻页方法（iBatis 2 标准 API）。

> [!warning] 原文注释只说了"控制返回的记录数"，没说代价——`PaginatedList` 已废弃
> 见 §1.3 的警告。补充关键机制：
> **`PaginatedList` 是把整个结果集查出来放内存，再按 `pageSize` 切页**。对 10 万行表调 `queryForPaginatedList(..., 4)`，数据库照样返回 10 万行。
> 正确做法：`queryForList(id, param, skip, max)`（§4.1.4）或数据库端物理分页（Oracle `ROWNUM`、MySQL `LIMIT`）。
> 本工程两种方法都出现了，正好构成"错误示范 vs 正确示范"。

#### 4.3.6 易错点汇总

> [!warning] 复用同一个参数对象会导致"脏参数"
> 演示①里 `account` 被复用（先 `null` 后 `"xi'an"`），演示②③则每次 `new Account()`。
> 若忘了 `new`，上一次设的值会**残留**并参与下一次查询的条件判断，产生"条件莫名其妙多了一个"的 bug。

> [!warning] `boolean` 默认 `false` 也会参与动态判断
> `Account.includePassword` 是 `boolean`（默认 `false`）。`<isTrue property="includePassword">` 默认不成立；但如果写的是 `<isNotNull>`，则**永远成立**（`false` 不是 null）。布尔开关要用 `isTrue`/`isFalse`，不要用 `isNotNull`。

> [!question] 自测
> 1. `city = null` 时 `Dynamic.getAccount` 生成的 SQL 有没有 WHERE？（答：没有 → 全表）
> 2. `<dynamic prepend="WHERE">` 的 `prepend` 什么时候不输出？（答：内部无任何子条件成立时）
> 3. `<isNotNull>` 与 `<isNotEmpty>` 对空串 `""` 的判定分别是什么？（答：真 / 假）
> 4. 为什么生产代码不该用 `queryForPaginatedList`？（答：内存切页，全量载入）

---

### 4.4 MainQry.java —— 高级查询、RowHandler 与四种事务模式

> [!tip] 定位
> 22 个文件里信息密度最高的一个（174 行）。它不是"能跑的 demo"，而是一份**带注释的 iBatis 高级特性清单**，覆盖 7 组能力 + 一整段事务理论注释。
> 配套命名空间 `Qry.*`。是复习价值**最高**的文件，务必精读。

#### 4.4.1 职责与演示清单

| 序号 | 演示点 | statement id | API |
|---|---|---|---|
| ① | **XML 字符串**作为参数 | `Qry.getByxmlId` | `queryForObject(id, String)` |
| ② | **DOM Document** 作为参数 | `Qry.getByxmlId` | `queryForObject(id, Document)` |
| ③ | XML 作为结果（单个） | `Qry.getByIdValueXml` | `queryForObject(id, new Integer(3))` |
| ④ | XML 作为结果（多个） | `Qry.getAllXml` | `queryForList(id, null)` |
| ⑤ | **复杂集合映射** | `Qry.getAccountInfoList` / `Qry.getAccountInfoListN` | `queryForList` |
| ⑥ | **鉴别器** | `Qry.discriminator` | `queryForList` |
| ⑦ | **`RowHandler`** 逐行处理 | `Qry.getAll` | `queryWithRowHandler(id, null, rh)` |
| ⑧ | 局部事务 | `Qry.getOne` / `Qry.updateAccount` | `start/commit/endTransaction` |
| ⑨ | 定制事务 A | 同上 | `setUserConnection(Connection)` |
| ⑩ | 定制事务 B（推荐） | 同上 | `openSession(Connection)` → `SqlMapSession` |
| — | DDL 也能用 update 调 | `Qry.dropTable` | ⚠️ 被注释 |

#### 4.4.2 演示①②：XML 作为参数传入

```java
// String Xml片段 做外层元素包装要传递的名/值对，做外层元素可以是任何名称
String parameter = "<a1><userid>3</userid></a1>";
Account account = (Account) sqlMap.queryForObject("Qry.getByxmlId",
        parameter);
System.out.println("Xml String: " + account);

// Dom Xml片段
Document parameterDocument = DocumentBuilderFactory.newInstance()
        .newDocumentBuilder().newDocument();
Element paramEle = parameterDocument.createElement("parameter");
Element usrIdEle = parameterDocument.createElement("userid");
usrIdEle.setTextContent("3");
paramEle.appendChild(usrIdEle);
parameterDocument.appendChild(paramEle);
Account account1 = (Account) sqlMap.queryForObject("Qry.getByxmlId",
        parameterDocument);
System.out.println("Dom Dom: " + account1);
```

- **两种入参形态**：XML **字符串** 与 **W3C `org.w3c.dom.Document`**，都能被同一个 statement 接受。
- 原文注释要点：`做外层元素包装要传递的名/值对，做外层元素可以是任何名称` —— 外层元素名（这里的 `<a1>`、`<parameter>`）**不重要**，iBatis 只关心**内层叶子元素的名字**（`userid`），它会被当作参数名供 `#userid#` 取值。

> [!note] 核心考点：XML 参数 → 相当于一个 `Map`
> iBatis 遇到 XML 类型的参数（`String` 以 `<` 开头、或 `org.w3c.dom.Document`/`Element`）时，会把它**解析成名值对**，`<userid>3</userid>` 等价于 `paramMap.put("userid", "3")`。
> 适用价值：**当上游系统直接给你一段 XML**（WebService、消息队列），不用手工解析成 Map 或 Bean，直接丢给 iBatis。
> 代价：**XML 解析有开销**，且**失去了类型信息**（`3` 是字符串还是数字要由 `#userid#` 的 `jdbcType`/目标列决定）。

> [!warning] `queryForObject` 期望"恰好一行"，多行会抛异常
> 若 `Qry.getByxmlId` 查出 2 行以上，`queryForObject` 会抛 `TooManyRowsException` 类异常（iBatis 2 行为）。要保证 SQL 命中唯一行（按主键查）。

#### 4.4.3 演示③④：XML 作为结果返回

```java
// xml作为返回结果(一个)
String xmlData = (String) sqlMap.queryForObject("Qry.getByIdValueXml",
        new Integer(3));
System.out.println("xml 返回结果(一个): " + xmlData);
// xml作为返回结果(多个)
List xmlList = sqlMap.queryForList("Qry.getAllXml", null);
System.out.println("xml返回结果(多个): " + xmlList);
```

| 场景 | 返回类型 | 说明 |
|---|---|---|
| 单个 | `String` | 一段 XML 文本 |
| 多个 | `List<String>` | 每个元素是一段 XML 文本 |

- 映射上通常配合 `<select ... xmlResultName="...">` 或使用 `resultClass="java.lang.String"` + XML 类型支持（**推断**）。
- `new Integer(3)` 是参数（主键 3）。

> [!info] 与 §5 `AccountXmlRowHandler` 的关系
> 演示③④是"让 iBatis 直接吐 XML"；§5 是"自己用 `RowHandler` 逐行拼 XML"。
> 区别：**③④ 一次性把全部结果载入内存再序列化；§5 一次只驻留一行**。大数据集（原文：`大型数据集`）必须用 §5 的方式。

#### 4.4.4 演示⑤⑥：复杂集合映射与鉴别器

```java
// 映射复杂集合
List list = sqlMap.queryForList("Qry.getAccountInfoList", null);
System.out.println(list);

List list1 = sqlMap.queryForList("Qry.getAccountInfoListN", null);
System.out.println(list1);

List list2 = sqlMap.queryForList("Qry.discriminator", null);
System.out.println(list2);
```

| statement | 主题 | 回到 |
|---|---|---|
| `Qry.getAccountInfoList` | 1:N 复杂集合 | §2.2 / §2.8 |
| `Qry.getAccountInfoListN` | 复杂集合的**另一种实现**（N+1 或 join+groupBy） | §2.2.3 |
| `Qry.discriminator` | 鉴别器分派 | §2.5.3 |

> [!note] 核心考点：两个 `getAccountInfoList*` 就是"两种复杂集合方案"的对照实验
> 同一份数据、同一个目标类（`AccountInfo` + `List<OrderInfo>`），用两种映射策略各实现一遍，打印出来对比 `size()` 与内容。
> 复习时要能背出两条路的差别：**N+1 方案** SQL 次数多但可利用缓存；**join + `groupBy` 方案**只查 1 次但要在内存分组去重（且必须写 `groupBy`，否则对象重复，见 §2.2.4）。

#### 4.4.5 演示⑦：`RowHandler` 逐行处理大型结果集（原文注释全文）

```java
/*
 * 1、使用RowHandler接口处理大型数据集，不用一次性全部加在到内存，
 *      一次只把一条记录加在到内存，之后调用代码，废弃对象
 * 2、返回结果中的每一条记录，RowHandler都会调用handleRow方法 
 * 3、例子中使用RowHandler处理xml
 * 4、对于大型结果集的最后一种处理方法
 */
AccountXmlRowHandler rh = new AccountXmlRowHandler();
// 使用queryWithRowHandler调用
sqlMap.queryWithRowHandler("Qry.getAll", null, rh);
String xml = rh.getAccountListXml();
System.out.println(xml);
```

- **原文有笔误**：`加在到内存` 应为 `加载到内存`（两处）。照原文保留语义，此处标注笔误。
- 调用链：`queryWithRowHandler(id, param, rowHandler)` → 每读出一行就回调 `rowHandler.handleRow(Object)` → 全部处理完后 `queryWithRowHandler` **返回 `void`** → 结果从 `rh` 自己身上取。
- 完整实现见 §5。

> [!note] 核心考点：`queryWithRowHandler` 返回 `void`
> 这是它区别于所有其他查询 API 的地方：**不返回集合**。所有产出都在 `RowHandler` 实例内部累积。
> 因此 `RowHandler` 实现**必须是有状态的**（`AccountXmlRowHandler` 用 `StringBuffer xmlDocument` 累积），也正因如此，**它不能是单例/共享的**——每次查询都要 `new` 一个。

#### 4.4.6 演示⑧：局部事务（自动事务 vs 局部事务）

原文关于事务四种模式的注释（**全文引用**）：

```java
/*
 * ibatis的事务处理分为四个方面 
 * 1.自动事务：ibatis自动将api调用所涉及的SQL划定为一个事务，无需显示开始，提交，结束事务
 * 2.局部事务：那些范围较窄的事务，虽然涉及多条sql，但是只限于一个数据库。需要显示的开始， 提交，结束事务
 * 3.全局事务：范围较广的事务。涉及多个语句和不止一个数据库，有可能有其它具有事务能力的资源
 * 如JMS，其它应用程序等。编写代码同局部事务一样，需要开始，提交，结束事务
 * 两种参与全局事务的方式：主动(JTA)和被动(EXTERNAL) 
 * 4.定制事务
 */
```

| 事务模式 | 范围 | 是否需要显式 start/commit | iBatis 配置 |
|---|---|---|---|
| **自动事务** | 单次 API 调用涉及的 SQL | ❌ 不需要（iBatis 自动） | 默认行为 |
| **局部事务** | 多条 SQL，**单数据库** | ✅ 需要 | `<transactionManager type="JDBC">` |
| **全局事务** | 多 SQL + **多数据库 / JMS 等** | ✅ 需要 | `<transactionManager type="JTA">`（主动）/ `EXTERNAL`（被动） |
| **定制事务** | 你自己管 `Connection` | ✅ 需要 | 用 `setUserConnection` 或 `openSession` |

实际代码：

```java
/*
 * 将代码块放在try-finally中比在try-catch中更为高效。因为不需要
 * 捕捉那些根本不会去处理的异常，但是又能保证在发生异常时，事务 总能被end
 */
try {
    sqlMap.startTransaction();
    Account acct = (Account) sqlMap.queryForObject("Qry.getOne", 1);
    acct.setUsername("Heaton");
    sqlMap.update("Qry.updateAccount", acct);
    sqlMap.commitTransaction();
} finally {
    sqlMap.endTransaction();
}
```

- 三连：`startTransaction()` → 业务 SQL → `commitTransaction()` → **`finally` 里 `endTransaction()`**。
- 原文明确解释了**为什么用 `try-finally` 而不是 `try-catch`**：`（try-finally）不需要捕捉那些根本不会去处理的异常，但是又能保证在发生异常时，事务总能被end`。

> [!warning] 易错点：`endTransaction()` 必须在 `finally`，`commitTransaction()` 不能
> 注意 `commitTransaction()` 在 **`try` 块内**（成功路径才提交，异常时自然不提交）；`endTransaction()` 在 **`finally`**（无论成败都要结束会话、归还连接）。
> 若把 `commitTransaction()` 也放进 `finally`，异常时会被**误提交**。
> 补充语义：`endTransaction()` 在未 commit 时会**触发回滚**并释放连接。

> [!warning] 易错点：异常路径下 `acct` 可能为 `null`
> `queryForObject("Qry.getOne", 1)` 若没查到会返回 `null`，紧接着 `acct.setUsername(...)` 直接 **NPE**。这段代码没有判空。生产代码必须判。

#### 4.4.7 演示⑨：定制事务 A —— `setUserConnection(Connection)`

```java
Class.forName("oracle.jdbc.driver.OracleDriver");
Connection conn = DriverManager
        .getConnection("jdbc:oracle:thin:@192.168.1.101:1521:ensemble",
                "demo", "demo");
try {
    /*
     * 开始，提交，结束事务分别由
     * sqlMap.setUserConnectio(conn), conn.commit(), sqlMap.setUserConnection(null)承担
     */
    conn.setAutoCommit(false);
    sqlMap.setUserConnection(conn);
    Account acct = (Account) sqlMap.queryForObject("Qry.getOne", 1);
    acct.setUsername("Potti");
    sqlMap.update("Qry.updateAccount", acct);
    conn.commit();
} finally {
    sqlMap.setUserConnection(null);
    if (conn != null)
        conn.close();
}
```

| 阶段 | 由谁承担 |
|---|---|
| 开始事务 | `sqlMap.setUserConnection(conn)`（+ `conn.setAutoCommit(false)`） |
| 提交 | `conn.commit()`（**直接操作 JDBC 连接**） |
| 结束 | `sqlMap.setUserConnection(null)` + `conn.close()` |

- **原文有笔误**：注释里写 `sqlMap.setUserConnectio(conn)`，少了一个 `n`，正确方法是 `setUserConnection`。标注笔误。

> [!warning] 原文自己都说了"如果可能不要使用"
> 原文注释：`2.想ibatis传递一个JDBC Connection，从而允许拥有对连接和事务的控制(如果可能不要使用)`。
> 为什么不建议？`setUserConnection` 是**把连接绑到当前线程**上的全局状态，在多线程/并发场景下极易串扰；而且它绕过了 iBatis 的事务管理器，连接池、超时等能力全部失效。
> iBatis 推荐的是演示⑩ 的 `openSession`。

#### 4.4.8 演示⑩：定制事务 B —— `openSession(Connection)`（iBatis 推荐）

原文注释：`b.sqlMapClient.openSession(Connection),SqlMapSession(ibatis推荐方式，更好管理资源)`。

```java
Class.forName("oracle.jdbc.driver.OracleDriver");
Connection conn1 = DriverManager
        .getConnection("jdbc:oracle:thin:@192.168.1.101:1521:ensemble",
                "demo", "demo");        
SqlMapSession session = null;
try {
    /*
     * 1.开始，提交，结束事务分别由
     *   sqlMap.openSession(conn), conn.commit(), session.close(), conn.close()承担
     *  2.使用SqlMapSession调用语句
     */
    session = sqlMap.openSession(conn1);
    Account acct = (Account) session.queryForObject("Qry.getOne", 1);
    acct.setUsername("Element");
    session.update("Qry.updateAccount", acct);
    conn1.commit();
} finally {
    if (session != null)
        session.close();
    if (conn1 != null)
        conn.close();        // ★★ 原文笔误：这里是 conn.close()，应为 conn1.close()
}
```

| 阶段 | 由谁承担 |
|---|---|
| 开始 | `sqlMap.openSession(conn1)` → 返回 `SqlMapSession` |
| 执行 | **`session`** 上的方法（不是 `sqlMap`） |
| 提交 | `conn1.commit()` |
| 结束 | `session.close()` + `conn1.close()` |

> [!warning] 原文真实 bug：`finally` 里写的是 `conn.close()` 而不是 `conn1.close()`
> 第 155 行：`if (conn1 != null) conn.close();`
> 判断的是 `conn1`，关闭的却是**上一个演示的 `conn`**。后果：
> 1. `conn1` **泄漏**（从未关闭）；
> 2. `conn` 被**关闭两次**（第二次关闭已关闭的连接，多数驱动是无害 no-op，但属明确缺陷）。
> **原文此处存在 bug，不替它圆过去。** 正确写法应为 `conn1.close()`。
> 另注：`conn`（演示⑨）在上一个 `finally` 里**已经关闭过**了，这里再关属于重复关闭。

> [!note] 核心考点：为什么 `openSession` 比 `setUserConnection` 好
> | 维度 | `setUserConnection` | `openSession` |
> |---|---|---|
> | 作用范围 | **线程级全局状态** | 返回**独立对象** `SqlMapSession` |
> | 并发安全 | ❌ 多线程共享 `SqlMapClient` 时会串扰 | ✅ 每个会话独立 |
> | 资源释放 | 靠 `setUserConnection(null)`，易漏 | `session.close()`，语义清晰 |
> | 原文态度 | `（如果可能不要使用）` | `ibatis推荐方式，更好管理资源` |

#### 4.4.9 事务划界原则（原文注释全文引用）

```java
/*
 * 事务划界
 * 1.简单规则：事务范围越宽越好，但不要超过一次用户动作的范围
 * 2.何处开始和结束事务？理想情况下让容器通过配置文件来管理而不是开发人员
 *    ibatis为其支持的各种事务使用了一个统一的编程模型，开始-提交-结束。因此，
 *    即使容器支持事务，也应该用这个模型保证事务不依赖于容器
 * 3.将事务在表现层划界：一个事务变得巨大，范围宽，持续时间长。
 *    优点：安全易实现。缺点：性能开销大
 * 4.将事务在持久层划界：糟糕选择。由于一个良好设计的持久层都是范围狭小，松散耦合，
 *    高内聚的数据库操作组成。粒度过细，不适合事务。
 * 5.将事务在业务逻辑层划界：可以为应用程序提供多种界面，只需维护一个事务模型
 * 6.事务绝不是"数据库要处理的东西"，它是业务操作和功能。数据库绝不是支持事务的唯一基础设施
 */
```

| 划界位置 | 评价 | 理由（原文） |
|---|---|---|
| **表现层** | 可用但重 | 事务巨大、范围宽、持续时间长；**优点：安全易实现；缺点：性能开销大** |
| **持久层** | ❌ **糟糕选择** | 持久层操作**粒度过细**、松散耦合、高内聚，**不适合事务** |
| **业务逻辑层** | ✅ **推荐** | 可为应用提供多种界面，**只需维护一个事务模型** |

> [!note] 核心考点（这句话值得背）
> `事务绝不是"数据库要处理的东西"，它是业务操作和功能。数据库绝不是支持事务的唯一基础设施。`
> ——事务是**业务概念**（如"下单"），不是数据库技术细节。除数据库外，**JMS、其它应用程序**都可以是事务资源（对应 4.4.6 里的全局事务）。

#### 4.4.10 易错点汇总

> [!warning] `Class.forName` 被写了两次，且 `conn`/`conn1` 都是硬编码
> 第 114 行和第 135 行各写了一次 `Class.forName("oracle.jdbc.driver.OracleDriver")`。重复无害但冗余。
> 更严重的是**连接串、用户名、口令全部硬编码**在 Java 代码里（`demo`/`demo`），且**没有用连接池**——每次 `main` 都新建物理连接。生产必须用 `DataSource`（iBatis 主配置里的 `<dataSource type="SIMPLE|DBCP|JNDI">`）。

> [!warning] `Qry.dropTable` 用 `update` 调 DDL（被注释）
> 原文：`// sqlMap.update("Qry.dropTable", null);` 注释说明 `可使用update调用statment`。
> 即：**`update()` 不限于 `UPDATE` 语句**，任何"不返回结果集"的 statement（`DROP TABLE`、`TRUNCATE`、DDL）都能用它执行。返回值是"影响行数"，DDL 场景下语义无意义。

> [!question] 自测
> 1. `queryWithRowHandler` 的返回值是什么？（答：`void`）
> 2. 为什么 `endTransaction()` 要在 `finally` 而 `commitTransaction()` 在 `try`？（答：异常时不能提交，但必须结束会话释放连接）
> 3. `setUserConnection` 与 `openSession` 哪个是 iBatis 推荐？（答：`openSession`）
> 4. 事务划界放在持久层为什么是"糟糕选择"？（答：持久层粒度过细）
> 5. XML 作为参数时，外层元素名重要吗？（答：不重要，只认内层叶子元素名）

---

### 4.5 MainDao.java —— DAO 框架入口与 `DaoManager` 单例

> [!tip] 定位
> 唯一**不使用** `SqlMapClientBuilder` 的 Main。它演示 iBatis 的**另一套框架**：DAO 框架（包 `com.ibatis.dao.client`）。
> 配套命名空间 `Dao.*`（由 §3.2 的实现转发）。

#### 4.5.1 职责

- 用**双重检查 + `synchronized`** 把 `DaoManager` 做成**懒加载单例**。
- 用 `getDao(AccountDao.class)` 取实现（**按类型，不按字符串**）。
- 构造一个 `Account`，调 `dao.insert(account)`。

#### 4.5.2 关键代码解读

```java
public class MainDao {
	// DaoManager可以作为单例
	private static DaoManager daoManager;

	public static synchronized DaoManager getDaoManager() throws IOException {
		String daoXml = "dao.xml";
		Reader reader;
		if (null == daoManager) {
			// 创建类似SqlMapClient
			reader = Resources.getResourceAsReader(daoXml);
			daoManager = DaoManagerBuilder.buildDaoManager(reader);
			return daoManager;
		}
		return daoManager;
	}

	public static void main(String[] args) throws IOException {
		/*
		 *  参数不允许是string，因为这样可以消除一个可能的出错点。通过强制使用类名来标识
		 *  DAO实现，就可以确保java环境中不会出现拼写错误，因为如果接口名称被拼错，代码
		 *  将不会通过编译。可以早点发生错误
		 */
		AccountDao dao = (AccountDao)getDaoManager().getDao(AccountDao.class);
		Account account = new Account();
		account.setCity("los angles");
		account.setGroupname("nba");
		account.setPassword("sjw");
		account.setUsername("sjw");
		dao.insert(account);
	}
}
```

| 元素 | 说明 |
|---|---|
| `private static DaoManager daoManager` | 静态单例，`DaoManager` 线程安全、可全局共享（原文：`DaoManager可以作为单例`） |
| `static synchronized` | **整个方法加锁**实现懒加载单例（不是双重检查，锁粒度较粗但正确） |
| `DaoManagerBuilder.buildDaoManager(reader)` | 解析 `dao.xml`，返回 `DaoManager`（原文注释：`创建类似SqlMapClient`） |
| `getDao(AccountDao.class)` | **按接口 Class** 取实现，返回 `Object`，需强转 |

#### 4.5.3 涉及的 iBatis API / 配置

```xml
<!-- dao.xml（推断，非原文） -->
<daoConfig>
  <context>
    <transactionManager type="SQLMAP">
      <property name="SqlMapConfigResource" value="sqlMapConfig.xml"/>
    </transactionManager>
    <dao interface="com.sjw.demo.ibatis.AccountDao"
         implementation="com.sjw.demo.ibatis.AccountDaoImpl"/>
  </context>
</daoConfig>
```

- `<transactionManager type="SQLMAP">` 是 DAO 框架的三种事务管理器之一：
  | type | 含义 |
  |---|---|
  | `SQLMAP` | 事务交给 iBatis SQL Map 管（**本工程用的**） |
  | `JDBC` | DAO 框架自己用 JDBC 管 |
  | `JTA` | 全局事务，交给 JTA |
  | `EXTERNAL` | 外部容器管（被动参与） |
- `SqlMapConfigResource` 把 DAO 框架**接回** SQL Map 配置——这就是 `AccountDaoImpl` 继承 `SqlMapDaoTemplate` 后能直接调 `insert(...)` 的原因。

#### 4.5.4 易错点

> [!note] 核心考点：为什么 `getDao` 的参数用 `Class` 而不是 String（原文注释原文）
> `参数不允许是string，因为这样可以消除一个可能的出错点。通过强制使用类名来标识DAO实现，就可以确保java环境中不会出现拼写错误，因为如果接口名称被拼错，代码将不会通过编译。可以早点发生错误`
> 一句话：**把运行时错误提前到编译期**。这是 iBatis DAO 框架相对"按 id 查找"的核心设计优势，也是现代依赖注入（Spring `@Autowired by type`）的同一思路。

> [!warning] `synchronized` 加在**整个静态方法**上，每次获取都加锁
> 这是**正确但低效**的懒加载单例：即使 `daoManager` 已初始化，每次调用仍要抢锁。
> 高效写法是**双重检查锁定**（需要 `volatile`）或**静态内部类 / 枚举单例**。
> 不过 `DaoManager` 通常只在启动时取一次，实际影响不大——但面试/代码评审时会问。
> 另注：`account` 对象**没有 setUserid**，说明主键由 `<selectKey>` 生成并回填（见 §3.2.4）。

> [!warning] DAO 框架在 MyBatis 3 已不存在
> `com.ibatis.dao.client.*` 这套东西在 MyBatis 3 里被**整个移除**了，官方建议用 Spring 的 `SqlMapClientDaoSupport` / `@Repository` 替代。
> 所以本文件属于**历史知识**：理解"为什么后来被淘汰"（配置繁琐、与 Spring 功能重叠）比记住 API 更重要。

---

### 4.6 MainCache.java —— 缓存命中演示（含一处值得警惕的写法）

> [!tip] 定位
> 22 行，是工程里**最短的 Main**。只做一件事：对 `Cache.getAccount` 连续查两次，观察 **一级缓存**（iBatis 称 `cacheModel`）的行为。
> 配套命名空间 `Cache.*`，缓存实现是 §7 的 `MapCacheController`。

#### 4.6.1 职责

- 验证 `cacheModel` 是否生效：第二次查询是否**不查数据库**、直接返回缓存对象。
- 与 §7 的 `cacheModel` 配置（`<flushOnExecute>` / `<flushInterval>`）配套阅读。

#### 4.6.2 关键代码解读（全文）

```java
String resource = "sqlMapConfig.xml";
Reader reader = Resources.getResourceAsReader(resource);
SqlMapClient sqlMap = SqlMapClientBuilder.buildSqlMapClient(reader);
Account account = new Account();
account.setUserid(1);
Account account1 = (Account)sqlMap.queryForObject("Cache.getAccount", account);
System.out.println(account1);
account1.setUserid(2);                                    // ★ 改的是"查询结果对象"
System.out.println((Account)sqlMap.queryForObject("Cache.getAccount", account));  // ★ 参数还是 account
```

#### 4.6.3 关键解析：第二次查询到底会不会命中缓存？

| 步骤 | 代码 | 参数对象的 `userid` | 说明 |
|---|---|---|---|
| 1 | `account.setUserid(1)` | `account.userid = 1` | 构造查询参数 |
| 2 | `queryForObject("Cache.getAccount", account)` | `1` | 第一次查询 → 缓存 miss → 查 DB → 结果入 cache |
| 3 | `account1.setUserid(2)` | `account1` → `2`（**`account` 仍是 `1`**） | 改的是**返回的对象**，不是参数对象 |
| 4 | `queryForObject("Cache.getAccount", account)` | **`1`（没变！）** | 第二次查询参数**与第一次相同** |

> [!warning] 原文疑点：第二次查询用的是 `account` 而不是 `account1`
> 第 23 行传的参数仍是 **`account`**（`userid = 1`），而不是刚被改成 `2` 的 `account1`。
> 因此**两次查询的参数完全相同** → CacheKey 相同 → 第二次**必然命中缓存**。
> 我判断作者的**意图**可能是想演示"换参数再查 → 缓存 miss"，若真要演示 miss，第 23 行应写成：
> ```java
> System.out.println((Account)sqlMap.queryForObject("Cache.getAccount", account1));
> ```
> **原文此处存在歧义，不替它圆过去。** 两种可能的演示意图：
> - **意图 A（按现代码）**：验证"参数相同 → 命中缓存"，第二次**不打 SQL**；
> - **意图 B（按作者的 `setUserid(2)`）**：想演示参数不同 → miss，但**代码写错了**。

> [!warning] 更严重的隐患：iBatis 缓存返回的是**对象引用**，改它会污染缓存
> 这才是本文件真正值得记的考点。
> iBatis 的 `cacheModel` 缓存的是**结果对象的引用**，不是拷贝。所以：
> ```java
> Account account1 = (Account) queryForObject("Cache.getAccount", account);
> account1.setUserid(2);        // ★ 直接改了"缓存里那个对象"的字段
> ```
> 后果：**缓存里存的那条 `Account` 也被改成了 `userid=2`**。之后任何命中该 key 的查询拿到的都是**被篡改过的对象**。
> 这是"**一级缓存** / 二级缓存返回引用"带来的通用陷阱，MyBatis 同样存在。
> 规避：① 查询结果的 POJO 视作**只读**；② 必须修改时先拷贝；③ 需要隔离时用 `reference-type` / 序列化型缓存（如序列化复制的 `readOnly="false"` 配置思路）。

#### 4.6.4 涉及的 iBatis 缓存配置（与 §7 联动）

`Cache.getAccount` 必须挂上 `cacheModel` 才会生效（**推断**）：

```xml
<cacheModel id="accountCache" type="com.sjw.demo.ibatis.MapCacheController">
  <flushOnExecute statement="Cache.getAccount" />
  <flushInterval hours="12" />
  <property name="reference-type" value="WEAK" />
</cacheModel>

<select id="getAccount" cacheModel="accountCache"
        resultClass="com.sjw.demo.ibatis.Account"
        parameterClass="com.sjw.demo.ibatis.Account">
  SELECT * FROM account WHERE userid = #userid#
</select>
```

| 配置元素 | 作用 |
|---|---|
| `<cacheModel id=... type=...>` | 定义一个缓存模型；`type` 可填内置（`MEMORY`/`LRU`/`FIFO`/`OSCACHE`）或**自定义 `CacheController` 全类名**（本工程） |
| `<flushOnExecute statement="..."/>` | 执行该 statement 时**清空**缓存（通常挂 `insert`/`update`/`delete`） |
| `<flushInterval hours="12"/>` | 距上次刷新超过 12 小时则自动刷新 |
| `<property name="reference-type" value="WEAK"/>` | **仅内置 `MEMORY` 实现**识别：`STRONG`/`SOFT`/`WEAK` 引用级别 |

> [!warning] `<flushOnExecute statement="Cache.getAccount">` 挂在了**查询语句自己身上**
> §7 的注释里连续写了 3 遍 `<flushOnExecute statement="Cache.getAccount" />`，而 `Cache.getAccount` 正是**被缓存的那个 select 语句**。
> 后果分析：`flushOnExecute` 在该 statement **执行后**触发 `flush()` → 清空缓存。于是形成：
> ```
> 查询1 → miss → 查DB → 写入缓存 → flush → 缓存被清空
> 查询2 → miss → 查DB → 写入缓存 → flush → 缓存被清空
> ```
> **缓存永远命不中**。这与 §4.6.3 的"意图 A：验证缓存命中"直接冲突。
> 正确做法：`<flushOnExecute>` 应挂到 **`Cache.insertAccount` / `Cache.updateAccount` 这类写语句**上。
> **原文此处配置可疑**，属于"演示代码未打磨"的典型痕迹。复习时记住正确用法即可，别抄这个配置。

> [!question] 自测
> 1. iBatis 缓存返回的是对象拷贝还是引用？（答：**引用** → 改它会污染缓存）
> 2. 两次查询参数相同，第二次会打 SQL 吗？（答：命中则**不会**）
> 3. `<flushOnExecute>` 该挂在什么语句上？（答：**写语句** insert/update/delete）
> 4. `reference-type=WEAK` 对自定义 `CacheController` 有效吗？（答：**无效**，见 §7.3）

---

## 五、结果处理扩展：RowHandler

> [!abstract] 本篇主线
> iBatis 给"结果集太大"准备的**终极方案**：不把 `List` 交给你，而是**每读出一行就回调一次**你的代码。本工程用它把整个结果集流式拼成一段 XML 字符串。
> 关键认知：`RowHandler` 是**有状态的、一次性的**，每次查询必须 `new` 一个新的。

---

### 5.1 AccountXmlRowHandler.java —— 逐行拼 XML 的行处理器

> [!tip] 定位
> 实现 `com.ibatis.sqlmap.client.event.RowHandler`，被 §4.4.5 的 `sqlMap.queryWithRowHandler("Qry.getAll", null, rh)` 使用。

#### 5.1.1 职责

- 实现 `RowHandler.handleRow(Object)` 回调：每来一行，把该 `Account` 的 3 个字段拼成 `<account>...</account>` 追加到缓冲区。
- 提供 `getAccountListXml()`：补上闭合标签 `</AccountList>` 并返回完整 XML。
- 目标：**不把整个 `List<Account>` 载入内存**（原文：`不用一次性全部加在到内存，一次只把一条记录加在到内存`）。

#### 5.1.2 关键代码解读（全文）

```java
package com.sjw.demo.ibatis;

import com.ibatis.sqlmap.client.event.RowHandler;

public class AccountXmlRowHandler implements RowHandler {
	private StringBuffer xmlDocument = new StringBuffer("<AccountList>");  // ① 缓冲区，已预置根开标签

	private String returnValue;                                            // ② 缓存最终结果

	public void handleRow(Object valueObject) {                            // ③ 每行回调一次
		Account account = (Account) valueObject;                           //    强转成目标类型
		xmlDocument.append("<account>");
		xmlDocument.append("<userid>");
		xmlDocument.append(account.getUserid());
		xmlDocument.append("</userid>");
		xmlDocument.append("<username>");
		xmlDocument.append(account.getUsername());
		xmlDocument.append("</username>");
		xmlDocument.append("<password>");
		xmlDocument.append(account.getPassword());
		xmlDocument.append("</password>");
		xmlDocument.append("</account>");
	}

	public String getAccountListXml() {                                    // ④ 收尾 + 幂等
		if (returnValue == null) {
			xmlDocument.append("</AccountList>");
			returnValue = xmlDocument.toString();
		}
		return returnValue;
	}
}
```

| 编号 | 设计要点 |
|---|---|
| ① | `StringBuffer`（**线程安全但慢**）——单线程场景用 `StringBuilder` 更好；这里选 `StringBuffer` 是作者的保守选择 |
| ② | `returnValue` 充当**惰性缓存**，使 ④ 幂等 |
| ③ | `handleRow(Object)` 的入参是 `Object`，需自行强转——**强转前最好 `instanceof` 判断** |
| ④ | `if (returnValue == null)` 保证**只闭合一次**：重复调用 `getAccountListXml()` 不会重复追加 `</AccountList>` |

#### 5.1.3 涉及的 iBatis API

```java
AccountXmlRowHandler rh = new AccountXmlRowHandler();
sqlMap.queryWithRowHandler("Qry.getAll", null, rh);   // 返回 void
String xml = rh.getAccountListXml();
```

| API / 接口 | 签名 | 说明 |
|---|---|---|
| `RowHandler` | `void handleRow(Object valueObject)` | `com.ibatis.sqlmap.client.event.RowHandler` |
| `queryWithRowHandler` | `void queryWithRowHandler(String id, Object param, RowHandler rh)` | 返回 `void`，逐行回调 |
| 对应的 MyBatis 3 | `ResultHandler<T>.handleResult(ResultContext)` + `sqlSession.select(id, param, handler)` | 概念一致 |

#### 5.1.4 易错点

> [!warning] `getAccountListXml()` 只能安全调用一次（虽然做了幂等保护）
> 幂等保护是**针对"闭合标签"**的：第二次调用会直接返回 `returnValue`，不会重复追加。
> 但如果在**第一次调用之后又跑了一次 `queryWithRowHandler`**（复用同一个 `rh`），新行会追加到**已闭合**的 XML 后面，产出非法 XML。
> **结论：`RowHandler` 实例不可复用，每次查询都要 `new`。**

> [!warning] `AccountXmlRowHandler` 与 `Document` 类**没有关系**（防止误判依赖）
> 全量交叉引用时，`AccountXmlRowHandler.java` 里确实能匹配到字符串 `Document`，但那是**变量名 `xmlDocument` 里的子串**，不是对 `com.sjw.demo.ibatis.Document` 类的引用：
> ```java
> private StringBuffer xmlDocument = new StringBuffer("<AccountList>");   // ← 匹配到的就是这里
> ```
> 核对结论：`handleRow` 里强转的类型是 **`Account`**（`Account account = (Account) valueObject;`），与 §2.5 的 `Document` 体系**无任何关系**。

> [!warning] 拼 XML 没有做**转义** —— 数据里带 `&` / `<` 会产出非法 XML
> `xmlDocument.append(account.getUsername())` 是**裸拼接**。若 `username` 含 `&`、`<`、`>`，产出的 XML 无法被任何解析器读取。
> 正确做法：用 `StringEscapeUtils.escapeXml10(...)`（commons-lang）或 `javax.xml` 的序列化工具，或干脆用 `Document`/`XMLStreamWriter` 构建。
> 这是"手写 XML"的通病，本文件是反面教材。

> [!note] 核心考点：`RowHandler` 解决什么问题
> 对比三种处理"大数据集"的方式：
> | 方式 | 内存占用 | 适用 |
> |---|---|---|
> | `queryForList` | **O(N)**，全部对象驻留 | 小结果集 |
> | `queryForList(id, param, skip, max)` | O(max)，但**分页多次往返** | 需要翻页 |
> | **`queryWithRowHandler`** | **O(1)**，一次只有一行 | **流式导出 / ETL / 全量扫描** |
> 原文称之为 `对于大型结果集的最后一种处理方法`。

> [!question] 自测
> 1. `queryWithRowHandler` 的返回值是什么？（答：`void`）
> 2. `RowHandler` 实例能复用吗？（答：**不能**，有状态）
> 3. 为什么用 `StringBuffer` 而不是 `StringBuilder`？（答：作者保守选了线程安全版；单线程下 `StringBuilder` 更快）

---

## 六、类型处理器：TypeHandlerCallback

> [!abstract] 本篇主线
> **类型处理器**（Type Handler）是 iBatis 在 JDBC 类型 ↔ Java 类型之间插入的**转换钩子**。本工程用一个极简例子（`YES`/`NO` ↔ `Boolean`）演示它的 **3 个必须实现的方法** + **3 种注册方式** + **null 值处理机制**。

---

### 6.1 YesNoTypeHandlerCallback.java —— `YES/NO` ↔ `Boolean` 转换器

> [!tip] 定位
> 解决"数据库存字符串 `'YES'`/`'NO'`，Java 字段要 `boolean/Boolean`"的错配。落在 `Users.enabled` 上（§2.11）。

#### 6.1.1 职责

- `getResult(ResultGetter)`：**DB → Java**，读出来的字符串转成 `Boolean`。
- `setParameter(ParameterSetter, Object)`：**Java → DB**，`Boolean` 转成 `'YES'`/`'NO'` 字符串写入。
- `valueOf(String)`：**null 值兜底**，配合映射里的 `nullValue` 属性使用。

#### 6.1.2 关键代码解读

```java
public class YesNoTypeHandlerCallback implements TypeHandlerCallback {
	private static final String YES = "YES";      // ★ 常量是全大写 "YES"/"NO"
	private static final String NO  = "NO";

	/*
	 * 该方法用于DB到java端传值
	 * ResultGetter可针对任何数据库类型有不同的方法得到值,getString(),getInt()等
	 */
	public Object getResult(ResultGetter getter) throws SQLException {
		return yesNoToBoolean(getter.getString());     // ① 取字符串 → 转 Boolean
	}

	/*
	 * 该方法用于向java到DB端传值
	 * 参数ParameterSetter可以访问很多种方法，每种适应不同的java数据类型于数据库类型之间的对应
	 * 如:setString(),setInt(),setDate()等
	 * 参数para就是传递到数据库中需要被转换的值
	 */
	public void setParameter(ParameterSetter setter, Object para) throws SQLException {
		setter.setString(booleanToYesNo((Boolean)para));  // ② Boolean → "YES"/"NO" → setString
	}

	public Object valueOf(String arg) {
		return yesNoToBoolean(arg);                        // ③ nullValue 路径走这里
	}

	/* 向数据库传输数据时，必须是YES或者NO，null无效 */
	private String booleanToYesNo(Boolean b) {
		if (b == null) {
			throw new IllegalArgumentException("can't change");   // ★ null 直接抛异常
		} else if (b.booleanValue()) {
			return YES;
		} else {
			return NO;
		}
	}

	/* 从数据库端获取值时，转换 */
	private Boolean yesNoToBoolean(String s) {
		if (YES.equalsIgnoreCase(s)) {            // ★ 忽略大小写
			return Boolean.TRUE;
		} else if (NO.equalsIgnoreCase(s)) {
			return Boolean.FALSE;
		} else {
			throw new IllegalArgumentException("can't change");  // ★ 非法值抛异常
		}
	}
}
```

#### 6.1.3 涉及的 iBatis API —— `TypeHandlerCallback` 三方法

| 方法 | 方向 | 参数 | 何时被调用 |
|---|---|---|---|
| `getResult(ResultGetter getter)` | DB → Java | `ResultGetter`：包了一堆 `getString()/getInt()/getDate()...` | 结果映射时 |
| `setParameter(ParameterSetter setter, Object para)` | Java → DB | `ParameterSetter`：包了一堆 `setString()/setInt()/setDate()...` | 参数绑定时 |
| `valueOf(String s)` | 特殊 | 字符串 | 配置了 `nullValue` 时（见下） |

> [!note] 核心考点：`nullValue` + `valueOf()` 的联动（原文注释解释得很清楚）
> 原文注释：
> `用于空值转换。允许数据库中使用一个空列，但不需要对象模型是空类型。当对对象模型和数据库没有完全的设计权限但又必须进行映射时，这个功能就很有价值。`
> `如：java有int类型，当映射到一个可为空的数据库列时，必须用一个常量代替空值。`
> `在配置文件中配置<result property="enabled" column="enabled" nullValue="NO"/>`
> `先将数据库端的null转换为字符串NO，当配置nullValue时，会自动调用valueOf方法。`
> `将转换后的NO作为参数传入，在方法中再将NO转换为boolean类型。(因为在配置文件中无法直接表示boolean类型)`

完整链路：

```
数据库列 enabled = NULL
   ↓ ① iBatis 发现该 <result> 配了 nullValue="NO"
   ↓ ② 把 NULL 替换成字符串 "NO"
   ↓ ③ 调用 TypeHandlerCallback.valueOf("NO")
   ↓ ④ yesNoToBoolean("NO") → Boolean.FALSE
   ↓ ⑤ setEnabled(false)   ← 基本类型 boolean 解箱
```

关键结论：**`nullValue` 让"数据库 NULL" 与 "Java 基本类型不能为 null" 这对矛盾得以调和**——在配置文件里没法写"一个 boolean 常量"（XML 只有字符串），所以让 `valueOf(String)` 来做这最后一步转换。这正是 `valueOf` 存在的唯一理由。

#### 6.1.4 涉及的 iBatis 配置 —— 三种注册方式（原文注释全文）

```java
/*
 * TypeHandlerCallback的注册三种形式：
 * 1.SqlMapConfig.xml中全局
 * 2.某个sqlMap.xml中局部
 * 3.某个结果映射或参数映射
 */
```

| # | 注册位置 | 配置写法（示意） | 生效范围 |
|---|---|---|---|
| 1 | **`SqlMapConfig.xml` 全局** | `<typeHandler javaType="java.lang.Boolean" jdbcType="VARCHAR" callback="com.sjw.demo.ibatis.YesNoTypeHandlerCallback"/>` | **所有**映射文件中 `Boolean` ↔ `VARCHAR` 的转换 |
| 2 | **某个 `sqlMap.xml` 局部** | 该 `<sqlMap>` 根下写 `<typeHandler .../>` | **仅该映射文件**内生效 |
| 3 | **某个 `resultMap` / `parameterMap`** | `<result property="enabled" column="enabled" typeHandler="...YesNoTypeHandlerCallback" nullValue="NO"/>` | **仅该字段**生效（粒度最细） |

> [!tip] 三种方式怎么选
> - 全局（方式 1）：数据库里**普遍**用 `Y/N` 表示布尔 → 一劳永逸，但**影响面大**，容易误伤其它 Boolean 列；
> - 局部（方式 2）：某张表/某个模块专用 → 折中；
> - 字段级（方式 3）：**最安全、最明确**，推荐优先用——尤其像 `YES/NO` 这种非标准取值，只应该在特定列上生效。
> 本工程的 `Users.enabled` 就应该用方式 3。

#### 6.1.5 易错点

> [!warning] 常量是 `"YES"/"NO"`（**3 个字母**），不是 `"Y"/"N"`
> 类名叫 `YesNo`，容易想当然以为映射的是单字母 `Y`/`N`。**源码里是 `YES` 和 `NO`**。
> 若数据库存的是 `Y`/`N`，`yesNoToBoolean("Y")` 会走到 `else` 分支 → 抛 `IllegalArgumentException("can't change")`。
> 改造成 `Y/N` 版本只需把两个常量改成 `"Y"`/`"N"`，或改成 `startsWith("Y")` 的宽松判定。

> [!warning] 三处"不可转换"都抛 `IllegalArgumentException("can't change")`，信息量为零
> 三个分支抛的是**同一个异常、同一句话**：
> - `booleanToYesNo(null)` → `can't change`
> - `yesNoToBoolean("Y")`（既非 YES 也非 NO）→ `can't change`
> 排查时**完全看不出是哪个方向、哪个值出问题**。
> 改进方向：分别抛 `IllegalArgumentException("boolean value must not be null")` 与 `"unsupported db value: " + s`，并**带上列名/属性名**。
> 另外：这个异常**不是** `SQLException`，不会被 iBatis 的异常转译机制包装，会直接冒泡到调用方。

> [!warning] `setParameter` 里 `(Boolean) para` 强转 —— 传 `boolean` 基本类型会怎样？
> 若 Java 属性是**基本类型 `boolean`**（如 §2.11 的 `Users.enabled`），iBatis 会先**装箱**成 `Boolean` 再传入，强转成立。
> 但若传进来的是 `String`（比如从 `Map` 参数里取的 `"true"`），强转会 **ClassCastException**。
> 且 `booleanToYesNo(null)` 抛异常 → **无法写入 NULL**，与注释 `向数据库传输数据时，必须是YES或者NO，null无效` 一致（这是**有意的设计**，不是 bug）。

> [!question] 自测
> 1. `TypeHandlerCallback` 必须实现哪三个方法？各自方向？（答：`getResult` DB→Java、`setParameter` Java→DB、`valueOf` null 兜底）
> 2. `nullValue="NO"` 是怎么最终变成 `false` 的？（答：NULL→"NO"→`valueOf("NO")`→`Boolean.FALSE`→解箱）
> 3. 为什么配置文件里不能直接写 boolean 常量？（答：XML 里一切都是字符串，需要 `valueOf` 做最后转换）
> 4. 本处理器能处理数据库的 `Y` / `N` 吗？（答：**不能**，只认 `YES`/`NO`）

---

## 七、缓存控制器：CacheController

> [!abstract] 本篇主线
> iBatis 的 `cacheModel` 是**可插拔**的：`type` 属性既能填内置实现（`MEMORY` / `LRU` / `FIFO` / `OSCACHE`），也能填**你自己实现的 `CacheController` 全类名**。本工程用 52 行给出了一个"最小可用自定义缓存控制器"——底层就是个 `HashMap`。
> 与之配套的运行时演示在 §4.6 `MainCache`，配置细节在 §7.3。

---

### 7.1 MapCacheController.java —— 基于 HashMap 的自定义缓存控制器

> [!tip] 定位
> 演示"如何自己接管 iBatis 的缓存存储"。注释里还**直接给出了对应的 `<cacheModel>` 配置样例**，是工程里唯一自带 XML 配置说明的文件。

#### 7.1.1 职责

- 实现 `com.ibatis.sqlmap.engine.cache.CacheController` 接口的 5 个方法，用 `HashMap` 存缓存对象。
- 演示 iBatis 与自定义缓存之间的**职责边界**：**键怎么算、何时刷新，由 iBatis 管；存哪儿、怎么存，由你管。**

#### 7.1.2 关键代码解读（全文）

```java
package com.sjw.demo.ibatis;

import java.util.HashMap;
import java.util.Map;
import java.util.Properties;

import com.ibatis.sqlmap.engine.cache.CacheController;
import com.ibatis.sqlmap.engine.cache.CacheModel;

public class MapCacheController implements CacheController {
	private Map cache = new HashMap();          // ① 唯一的存储：普通 HashMap

	/*
	 * 配置信息通过该方法获得
	 */
	public void configure(Properties props) {
		// TODO Auto-generated method stub        // ② 空实现：所有 <property> 被忽略
	}

	public void flush(CacheModel arg0) {
		cache.clear();                            // ③ 清空整个缓存（不区分 cacheModel）
	}

	/*
	 * ibatis的CacheModel会替我们管理所有的键，确定如何区分不同的语句调用以及结果集。
	 * 所以，要向高速缓存中放入对象，需要做的就是将键和相应的对象传递给所选择的高速缓存实现
	 *
	 * 下面所有方法的key参数，是CacheKey的实例.
	 *
	 * 在定义CacheModel时，可以像其它高速缓存类型一样定义。只不过type使用该缓存class
	 * 	<cacheModel id="accountCache" type="com.sjw.demo.ibatis.MapCacheController" >		
		<flushOnExecute statement="Cache.getAccount" />
		<flushOnExecute statement="Cache.getAccount" />
		<flushOnExecute statement="Cache.getAccount" />
		<flushInterval hours="12" />
		<property name="reference-type" value="WEAK" />
	    </cacheModel>
	 */
	public Object getObject(CacheModel cacheModel, Object key) {     // ④ 读
		return cache.get(key);
	}

	public void putObject(CacheModel cacheModel, Object key, Object object) {  // ⑤ 写
		cache.put(key, object);
	}

	public Object removeObject(CacheModel cacheModel, Object key) {   // ⑥ 删
		return cache.remove(key);
	}
}
```

#### 7.1.3 涉及的 iBatis API —— `CacheController` 五方法

| 方法 | 参数 | 何时被调用 | 本实现行为 |
|---|---|---|---|
| `configure(Properties props)` | `<cacheModel>` 下所有 `<property>` 组成的 `Properties` | **构建 `cacheModel` 时**（一次） | **空实现** → 所有 property 被忽略 |
| `getObject(CacheModel, Object key)` | `key` 是 **`CacheKey` 实例** | 查询前查缓存 | `cache.get(key)` |
| `putObject(CacheModel, Object key, Object object)` | 同上 | 查询后写缓存 | `cache.put(key, object)` |
| `removeObject(CacheModel, Object key)` | 同上 | 单个 key 失效时 | `cache.remove(key)` |
| `flush(CacheModel)` | `CacheModel` 自身 | `<flushOnExecute>` 触发 / `<flushInterval>` 到期 | `cache.clear()` |

> [!note] 核心考点：键不用你算，iBatis 替你算（原文注释要点）
> 原文：`ibatis的CacheModel会替我们管理所有的键，确定如何区分不同的语句调用以及结果集。所以，要向高速缓存中放入对象，需要做的就是将键和相应的对象传递给所选择的高速缓存实现。`
> 展开：
> - **`CacheKey`** 由 iBatis 依据 **statement id + 参数值 + 分页参数（skip/max）** 等计算，`equals/hashCode` 已正确实现 → 直接当 `HashMap` 的 key 用即可；
> - 你的控制器**只负责存取**，不负责判断"这两次查询是不是同一个查询"。
> 这也是为什么本实现可以简单到只有一个 `HashMap` —— 复杂度都在框架侧。

#### 7.1.4 涉及的 iBatis 配置（源码注释里给出的原样配置）

```xml
<cacheModel id="accountCache" type="com.sjw.demo.ibatis.MapCacheController">
  <flushOnExecute statement="Cache.getAccount" />
  <flushOnExecute statement="Cache.getAccount" />
  <flushOnExecute statement="Cache.getAccount" />
  <flushInterval hours="12" />
  <property name="reference-type" value="WEAK" />
</cacheModel>
```

| 配置元素 | 含义 | 在本实现下是否生效 |
|---|---|---|
| `type="...MapCacheController"` | 用自定义控制器 | ✅ |
| `<flushOnExecute statement="..."/>` | 执行该语句后**清空缓存** | ✅ 生效（调 `flush()` → `clear()`） |
| `<flushInterval hours="12"/>` | 距上次刷新超 12 小时自动刷新 | ✅ 由 **`CacheModel` 框架层**按时间判断并调 `flush()`，**控制器无需实现** |
| `<property name="reference-type" value="WEAK"/>` | 引用级别（STRONG/SOFT/WEAK） | ❌ **不生效**，见下方警告 |

#### 7.1.5 易错点

> [!warning] `<property name="reference-type" value="WEAK"/>` 在本实现下**完全无效**
> 原因链：
> 1. `<property>` 的键值对是通过 **`configure(Properties)`** 交给控制器的；
> 2. 本类的 `configure` 是 **空实现**（`// TODO Auto-generated method stub`）；
> 3. 底层存储是普通 **`new HashMap()`**，用的是**强引用**。
>
> 结论：**`reference-type=WEAK` 只对 iBatis 内置的 `MEMORY` 型缓存有意义**（它内部用 `SoftReference`/`WeakReference`）。换成自定义控制器后，如果不自己实现软/弱引用，写什么 `reference-type` 都没用。
> 这正是"抄配置不抄实现"的典型翻车点。

> [!warning] `flush()` 无条件 `cache.clear()` —— 会把**所有** cacheModel 的缓存一起清掉
> 虽然 `flush(CacheModel arg0)` 收到了 `cacheModel` 参数，但实现里**根本没用它**，直接 `cache.clear()`。
> 若同一个 `MapCacheController` **类**被多个 `<cacheModel>` 各自 new 出一个实例，则各实例 `cache` 独立，问题不大；
> 但若把这个 `cache` 改成 **`static`**（共享），则任意一个 cacheModel 刷新都会**清空全部缓存**——粒度粗到不可用。
> 正确做法：按 `cacheModel.getId()` 分桶，例如 `Map<String, Map> caches`，`flush(cm)` 只清 `caches.get(cm.getId())`。

> [!warning] `HashMap` 无容量上限、无过期策略 → **内存泄漏风险**
> 本实现只增不删（除非显式 `flush`/`removeObject`）：
> - 没有 `LRU`/`FIFO` 淘汰；
> - 没有最大条目数限制；
> - `<flushInterval hours="12"/>` 是**全量清空**而非"逐条过期"。
> 长时间运行下 `cache` 会无限增长。生产级实现必须补上**容量上限 + 淘汰策略 + 逐条 TTL**。
> iBatis 内置的 `LRU` / `FIFO` 型就是为此存在的——**能用内置就别自己写**。

> [!warning] `HashMap` 非线程安全，而 `SqlMapClient` 是多线程共享的
> `SqlMapClient` 线程安全 → 多个线程会**并发**调用 `getObject`/`putObject`/`flush`。
> `HashMap` 并发 `put` 在 JDK 7 及以前甚至可能引发 **CPU 100%（扩容时链表成环）**；JDK 8+ 虽修了成环问题，仍有**数据丢失 / 读到脏数据**。
> 正确做法：用 `ConcurrentHashMap`，或对方法加锁。

> [!warning] 源码注释里 `<flushOnExecute>` 重复了 3 遍，且都指向被缓存的 select 语句
> 配置样例里连续 3 行 `<flushOnExecute statement="Cache.getAccount" />`：
> - **重复 3 遍**是无意义的（效果等同 1 行）；
> - 更关键的是 `Cache.getAccount` 就是**被缓存的那个 select**。挂在它上面会导致"查一次清一次"，缓存永远命中不了。
> 详见 §4.6.4 的完整分析。**正确写法**：`<flushOnExecute>` 应指向 `insert` / `update` / `delete` 语句。

> [!info] iBatis 内置缓存 `type` 一览（与本实现对照）
> | `type` | 策略 | 特点 |
> |---|---|---|
> | `MEMORY` | 内存 + 引用级别 | 支持 `reference-type`（STRONG/SOFT/WEAK），无数量上限 |
> | `LRU` | 最近最少使用 | 有 `size` 上限，淘汰最久未用 |
> | `FIFO` | 先进先出 | 有 `size` 上限，按进入顺序淘汰 |
> | `OSCACHE` | 接入 OpenSymphony OSCache | 支持集群、磁盘溢出 |
> | **自定义类全名** | 你自己实现 | 本工程 `MapCacheController` |

> [!question] 自测
> 1. `CacheController` 的 key 是谁算的？（答：iBatis 的 `CacheModel`，key 是 `CacheKey` 实例）
> 2. `configure(Properties)` 什么时候被调用？（答：构建 cacheModel 时，一次）
> 3. 为什么 `reference-type=WEAK` 在本实现下无效？（答：`configure` 空实现 + 底层是强引用 `HashMap`）
> 4. `<flushInterval>` 需要控制器自己实现吗？（答：不需要，`CacheModel` 框架层负责计时并调 `flush()`）
> 5. `HashMap` 作缓存存储有什么并发风险？（答：非线程安全）

---

---

## 复习检查清单

> [!question] 自测（合上源码能答出来才算过关）
> 1. [[iBatis]] 的一次查询要经过哪 3 个对象？写出启动骨架的三行代码。（`Resources` → `SqlMapClientBuilder` → **SqlMapClient**）
> 2. `SqlMapClient` 与 **SqlMapSession** 的线程安全性差别是什么？为什么 `openSession` 比 `setUserConnection` 好？
> 3. `#value#` 与 `$value$` 的本质区别？各举一个本工程里的真实用例。为什么 `SELECT $seqName$ FROM dual` 不能用 `#`？
> 4. `LIKE` 查询传 `"employee"`（不带 `%`）时，映射文件必须怎么写才能生效？用 `#` 会怎样？
> 5. `resultClass` 与 **resultMap** 什么时候选谁？哪些场景**必须**用 `resultMap`？（列名对不齐 / 嵌套集合 / 鉴别器 / 自定义类型转换）
> 6. 复杂集合（1:N）映射有哪两条路？各自的 SQL 次数与坑是什么？`groupBy` 漏写会出现什么现象？
> 7. **鉴别器**（`<discriminator>`）需要 Java 侧有继承关系吗？本工程 4 个文档类的实际关系是什么？`<subMap>` 未命中时回退到什么？
> 8. `queryForObject(id, param, resultObject)` 三参重载返回的对象，与第 3 个参数是**同一引用**吗？原文注释给的理由成立吗？
> 9. `queryForMap` 的第 3、4 个参数各是什么含义？key 重复会怎样？
> 10. `queryForList(id, param, 0, 2)` 中 `0` 和 `2` 是什么？为什么 **一级缓存** 之外的 `queryForPaginatedList` 已废弃？
> 11. 为什么 iBatis 不能直接返回 `int`？三种包装方案是什么？本工程实际跑了哪两种？
> 12. `insert` 的返回值什么时候才有意义？`<selectKey>` 的 `keyProperty` 与 `type="pre"/"post"` 各管什么？Oracle 序列与 MySQL 自增该用哪个？
> 13. **动态SQL** 中 `<isNotNull>` / `<isNotEmpty>` / `<isPropertyAvailable>` 对 `null`、空串 `""`、`Map` 里 put 了 key 但值为 null 这三种情况的判定分别是什么？
> 14. 为什么 `city = null` 会导致**全表扫描**？生产上怎么防？`<dynamic prepend="WHERE">` 的 `prepend` 何时不输出？
> 15. `boolean` 开关字段（如 `includePassword`）用 `<isNotNull>` 判断会怎样？该用什么标签？
> 16. **RowHandler** 的 `queryWithRowHandler` 返回什么？`RowHandler` 实例能复用吗？它相对 `queryForList` 的内存优势是什么（用 O(?) 表达）？
> 17. **类型处理器** `TypeHandlerCallback` 必须实现哪三个方法？`getResult` / `setParameter` / `valueOf` 各自方向与调用时机？
> 18. `nullValue="NO"` 到 `false` 经过了哪 5 步？为什么 XML 里不能直写 boolean 常量？
> 19. `YesNoTypeHandlerCallback` 认的是 `"Y"/"N"` 还是 `"YES"/"NO"`？遇到不认识的值会抛什么？抛的是 `SQLException` 吗？
> 20. iBatis 事务有哪四种模式？局部事务的三连方法是什么？为什么 `endTransaction()` 必须在 `finally` 而 `commitTransaction()` 不能？
> 21. 事务划界放在**表现层 / 持久层 / 业务逻辑层**，原文分别怎么评价？哪层是"糟糕选择"，为什么？
> 22. `CacheController` 的 key 由谁计算？`configure(Properties)` 什么时候被调用？为什么 `reference-type=WEAK` 对 `MapCacheController` 无效？
> 23. `<flushOnExecute>` 该挂在什么语句上？本工程注释里把它挂在 `Cache.getAccount` 上会造成什么后果？
> 24. iBatis 缓存返回的是对象**引用**还是拷贝？改了返回对象会怎样？
> 25. `DaoManager.getDao()` 为什么用 `Class` 而不是 String？`AccountDaoImpl` 为什么必须有 `(DaoManager)` 构造？
> 26. 内联参数映射与外部 `<parameterMap>` 在 Java 侧调用上有区别吗？`parameterMap` 在 [[MyBatis]] 3 还在吗？
> 27. Oracle `function` 与 `procedure` 的 JDBC 转义语法差在哪？OUT 参数怎么回填进 `Map`？**游标**要用什么 `jdbcType`？
> 28. 本工程 6 个 Main 各对应哪个命名空间？`MainDynamic` 里的配置文件名大小写与其它 Main 有何不同，部署到 Linux 会怎样？
> 29. `update()` 只能执行 `UPDATE` 语句吗？原文用它演示了什么？
> 30. `OrderItem` 的 `getItemid/setItemid` 是 `private`，这会影响什么？JavaBean 属性还能被识别吗？

> [!tip] 优先级建议
> 若时间有限，优先保证 **3、5、6、11、13、16、20、24** 这 8 题——它们覆盖了 iBatis 相对 JDBC 的核心增值点，也是面试与实战中最常踩的坑。

---

## 相关笔记

- [[iBatis]]
- [[MyBatis]]
- **SqlMapClient**
- **SqlMapSession**
- **ORM**
- **DAO**
- **动态SQL**
- **resultMap**
- **类型处理器**
- **一级缓存**
- **CacheModel**
- **RowHandler**
- **SQL注入**
- [[事务]]
- **存储过程**
- **Oracle**
- **JavaBean**
- [[XML]]
- **HashMap**
- [[Ehcache_Operations_Guide]]

---

## 附：本笔记覆盖的 22 个成员对照

| # | 成员 | 所在小节 |
|---|---|---|
| 1 | `Account.java` | §2.1 |
| 2 | `AccountDao.java` | §3.1 |
| 3 | `AccountDaoImpl.java` | §3.2 |
| 4 | `AccountInfo.java` | §2.2 |
| 5 | `AccountXmlRowHandler.java` | §5.1 |
| 6 | `Acct.java` | §2.3 |
| 7 | `Book.java` | §2.4 |
| 8 | `Document.java` | §2.5 |
| 9 | `Main.java` | §4.1 |
| 10 | `MainCache.java` | §4.6 |
| 11 | `MainDML.java` | §4.2 |
| 12 | `MainDao.java` | §4.5 |
| 13 | `MainDynamic.java` | §4.3 |
| 14 | `MainQry.java` | §4.4 |
| 15 | `MapCacheController.java` | §7.1 |
| 16 | `NewsPaper.java` | §2.6 |
| 17 | `OrderInfo.java` | §2.8 |
| 18 | `OrderItem.java` | §2.9 |
| 19 | `POrder.java` | §2.7 |
| 20 | `PrimitiveResult.java` | §2.10 |
| 21 | `Users.java` | §2.11 |
| 22 | `YesNoTypeHandlerCallback.java` | §6.1 |

> [!note] 覆盖核对
> 上表 22 行与任务清单的 22 个成员**一一对应，无遗漏、无重复**。工程结构说明见 §1.6。
