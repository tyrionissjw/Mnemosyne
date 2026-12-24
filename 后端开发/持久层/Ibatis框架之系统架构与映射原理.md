---
title: "Ibatis框架之系统架构与映射原理"
source: "77cf56b31547876c.txt"
author: ""
tags:
  - 后端开发
  - 持久层
  - iBatis
  - MyBatis
  - ORM
  - SQL映射
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 49300
---

# Ibatis框架之系统架构与映射原理

> [!abstract] 全文主线
> 本文两条线交织：**第一条线讲 [[iBatis]] 自身的架构**——它只做两件事（按 [[JDBC]] 规范建连接 + 用反射打通 Java 对象与 SQL 参数的互相转化），核心类层级是 `SqlMapClient / SqlMapSession / SqlMapExecutorDelegate`，运行时围绕「Statement → ParameterMap/ResultMap → TypeHandler → DataExchange」这条链展开；**第二条线讲从 [[iBatis]] 到 [[MyBatis]] 的迁移差异**——全局配置文件（`<sqlMapConfig>` → `<configuration>`）、代码入口（`SqlMapClient` → `SqlSessionFactory`/`SqlSession`）、SQL 映射文件（`parameterMap`/`resultClass` → `parameterType`/`resultType`，`<selectKey>` → `useGeneratedKeys`，`groupBy` → `association`/`collection`）三层逐一对比。
> 读完应能：画出 iBatis 类层级图并说出每个接口职责；背出执行一次 Statement 的 6 个步骤；独立写出 iBatis 与 MyBatis 两边的 CRUD 映射文件与客户端代码；解释 `N+1 查询`、延迟加载、`groupBy` 三种方案的代价差异。

> [!note] 核心定位：iBatis 不是 ORM
> 它不是把类映射为数据库表，而是**把 SQL 语句的输入（参数）与输出（结果）映射为类**。SQL 是类与表之间的**中间层**，因此可以「在不改变数据模型或对象模型的前提下改变映射关系」。这是它与 Hibernate 这类 **ORM** 的根本分野。

---

## 一、iBatis 系统架构（原文 15.1–15.3）

> [!tip] 本篇定位
> 原文以 `15.1 / 15.2 / 15.3` 三节讲架构：类层级 → 设计策略 → 运行原理。这是全文最抽象也最值得反复看的部分：**它是「交互式框架」的一个范本**——先备好交互的必要条件，再构建交互环境，环境里再划分会话，会话里还有环境。凡是涉及网络通信的框架（JDBC、JMS、HTTP 客户端）基本都是这个套路。

### 15.1 Ibatis框架主要的类层级结构

**iBatis 只完成两件事：**

1. 根据 [[JDBC]] 规范**建立与数据库的连接**；
2. 通过**反射**打通 Java 对象与数据库参数交互之间相互转化的关系。

**类层次结构（原文 ASCII 图重绘）：**

```
SqlMapExecutor                          SqlMapTransactionManager
      |  \--------------------------------------|        |
      |             \------------------------------------|
SqlMapClient                                    SqlMapSession
      |                                                  |
ExtendSqlMapClient                          SqlMapSessionImpl
             \                                          /
              \---- SqlMapClientImpl ------------------/
                              |
                    SqlMapExecutorDelegate（代理类，强耦合）
```

> [!info] 建议复习原文图表：15.1 类层级结构图
> 该图核心结论是**「客户端行为」与「执行环境」两条继承链在 `SqlMapClientImpl` 处合流**：左链（`SqlMapExecutor` → `SqlMapClient` → `ExtendSqlMapClient`）管「做什么」，右链（`SqlMapTransactionManager` → `SqlMapSession` → `SqlMapSessionImpl`）管「在什么环境里做」，最后由一个**强耦合的代理类**把两者焊在一起。

| 类/接口 | 职责 | 关键点 |
|---|---|---|
| `SqlMapExecutor` | 执行层根接口 | 定义 `insert` / `update` / `delete` / `queryForXxx` 等原子操作 |
| `SqlMapClient` | 客户端根接口 | **主要定义客户端的操作行为**，包括 `select`、`insert`、`update`、`delete` |
| `ExtendSqlMapClient` | 扩展客户端 | — |
| `SqlMapTransactionManager` | 事务管理根接口 | 定义事务与连接的生命周期管理 |
| `SqlMapSession` | 会话接口 | 定义**当前客户端在当前线程中的执行环境** |
| `SqlMapSessionImpl` | 会话实现 | — |
| `SqlMapClientImpl` | 客户端实现 | 承上启下的实现类 |
| `SqlMapExecutorDelegate` | 代理类（**强耦合**） | 耦合「用户端执行操作行为」与「执行环境」；**持有执行操作所需的数据**，同时**管理执行操作依赖的环境** |

**关于 `SqlMapSession`（高频考点）：**

- 既可以**共享使用**，也可以**自己创建**；自己创建时**必须调用关闭方法**。
- 用途：**创建数据库连接**，并**包括对事务的管理**。
- 事务管理的两种模式：
  - **iBatis 自己管理事务**：通过「多个 Statement 执行共享**同一个** `SqlMapSession`」实现，且都是**线程安全**的。
  - **外部管理事务**（如交给 Spring）：**必须自己控制 `SqlMapSession` 的生命周期**。

> [!warning] 易错点
> 「共享 `SqlMapSession`」正是 iBatis 本地事务的实现基础：**多个 Statement 复用同一 Session ⇒ 复用同一 Connection ⇒ 才能一起 commit/rollback**。一旦由外部容器管事务，iBatis 就不再负责 Session 的开关，泄漏或提前关闭的风险转移到调用方。

**iBatis 与 ORM 的区别：**

> [!note] 核心结论
> iBatis 在**类和数据库表之间插入了一个中间层（SQL）**，使「不改变数据模型或对象模型，只改变映射关系」成为可能。

**iBatis 的 4 条优点（原文 15.1 第 5 点）：**

| # | 优点 | 具体说明 |
|---|---|---|
| ① | 小、零依赖 | 本身很小，**不需要服务器或第三方中间件**，不依赖任何第三方软件 |
| ② | 无侵入 | 不会对应用程序或数据库现有设计产生影响，**不对数据库模型或对象模型做任何假设** |
| ③ | 大数据集友好 | 某些特性使其能高效处理大型数据集，如**行处理器（RowHandler）**、**获取范围结果**（`queryForList(id, param, skip, max)`） |
| ④ | 多映射方式 | 允许**用多种方式建立从对象到数据库的映射**。例：同一个企业级系统白天跑事务性功能、晚上跑批处理，iBatis 允许**把同一个类以多种方式映射**，保证每种功能都高效 |

### 15.2 Ibatis框架的设计策略

- **核心目标**：让执行 SQL 时**对输入输出数据的管理更加方便**——**方便写 SQL、方便取 SQL 结果**才是它的核心。
- **策略一（解析期）**：通过 `sqlMap` 配置文件解析出**所有 Statement 语句**；每个 Statement 同时形成 `ParameterMap` 与 `ResultMap` 两个对象，分别处理「参数」和「经解析后交给数据库处理的 SQL 对象」。
  - 至此，**除数据库连接外，一条 SQL 语句的执行条件已具备**。
- **策略二（运行期，参数 ↔ Java 对象转换）**：
  1. Statement 定义 SQL 语句；
  2. 按 Statement 中定义的 `ParameterMap` 对象类型**解析出参数的 Java 数据类型**；
  3. 根据其数据类型**构建 `TypeHandler` 对象**；
  4. **参数值的复制由 `DataExchange` 对象完成**。

> [!note] 关键解析
> 设计策略一句话概括：**配置解析期产出「静态元数据」（Statement / ParameterMap / ResultMap），运行期靠「TypeHandler 做类型适配 + DataExchange 做值搬运」把 Java 对象搬到 JDBC 的 `?` 占位符上，再反方向把 `ResultSet` 搬回 Java 对象。**

### 15.3 Ibatis框架运行原理

**1. 工作环境构建**：读取 `sqlMap` 配置文件 → 构建 Statement 对象集 → 创建 `SqlMapClient` 对象。

**2. 执行一个 Statement 的 6 个步骤：**

| 步骤 | 动作 | 说明 |
|---|---|---|
| ① | **创建 `SqlMapSession`** | 准备会话环境 |
| ② | 从**对象池**中取出一个 `SessionScope` 对象 | 会话级作用域 |
| ③ | **建立数据库连接** | 由 Session 负责 |
| ④ | 从**对象池**中取出一个 `RequestScope` | 请求级作用域 |
| ⑤ | **执行 SQL** | 映射 Java 对象参数 → `ParameterMap`；映射数据库列名 → `ResultMap` |
| ⑥ | **归还对象池或销毁** ①②③④ 中的对象 | 资源回收 |

> [!warning] 易错点
> 步骤⑤的两个映射方向别记反：**Java 对象 → ParameterMap（入参）**；**数据库列名 → ResultMap（出参）**。步骤⑥回收的是 ①②③④ **四个**对象，不止 Session 和 Connection。

> [!question] 自测
> 为什么说 iBatis 是「交互式框架」？它的「环境」分了几层？（答：必要条件 → 交互环境 → 会话 → 会话内环境，共 4 层；凡涉及网络通信的框架都类似处理。）

---

## 二、从 iBatis 到 MyBatis

> [!tip] 本篇定位
> 原文用 `<<从 iBatis 到 MyBatis>>` 标记，下分「全局配置文件区别」「代码区别」「SQL 映射文件区别」三大块，最后独立一节 `<<Logging>>`。这是**迁移实战**部分，也是面试/改造项目时真正用得上的内容。

### 2.1 iBatis 全局配置文件（sqlMapConfig.xml）

> [!note] 命名约定
> iBatis 中主配置文件通常命名为 **`sqlMapConfig.xml`**。**所有东西（从数据库连接到实际用的 sqlmap 文件）都通过此文件提供给框架。**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE sqlMapConfig PUBLIC "-//ibatis.apache.org//DTD SQL Map Config 2.0//EN"
"http://ibatis.apache.org/dtd/sql-map-config-2.dtd">
<sqlMapConfig>
    <properties resource="db.properties"/>
    <settings useStatementNamespaces="true" cacheModelsEnabled="true"
        enhancementEnabled="true" lazyLoadingEnabled="true" maxRequests="32"
        maxSessions="10" maxTransactions="5" />
    <transactionManager type="JDBC">
        <dataSource type="SIMPLE">
            <property name="JDBC.Driver" value="${driver}" />
            <property name="JDBC.ConnectionURL" value="${url}" />
            <property name="JDBC.Username" value="${user}" />
            <property name="JDBC.Password" value="${pwd}" />
        </dataSource>
    </transactionManager>
    <typeHandler calllback="com.sjw...TypHandlerCallBack"  javaType="boolean"
        jdbcType="VARCHAR"/>
    <sqlMap resource="sqlMapQry.xml" />
    <sqlMap resource="sqlMap.xml" />
    <sqlMap resource="sqlMapDml.xml" />
    <sqlMap resource="sqlMapDynamic.xml" />
    <sqlMap resource="sqlMapCache.xml" />
    <sqlMap resource="sqlMapDao.xml" />
</sqlMapConfig>
```

#### 2.1.1 `<properties>`

- 作用：**把「所有环境共享的配置」放进来，把「随环境变化的值」隔离到 properties 文件**中。
- 两个属性：
  - `resource`：类路径上的一个**资源文件**——之所以叫「资源」，是因为**用类加载器来读取它**。
  - `url`：统一资源定位符；也可使用**可替换的属性**实现动态配置。

#### 2.1.2 `<settings>`（重点）

> [!note] 语法特征
> iBatis 的 `<settings>` 是**属性即设置**：`<settings props1="value1" props2="value2" ... />`（自闭合，属性平铺）。

| 属性 | 默认值 | 含义 |
|---|---|---|
| `lazyLoadingEnabled` | `true` | **延迟加载**。见下方 25,000,000 → 2025 的经典算例 |
| `cacheModelsEnabled` | `true` | **数据高速缓存**。基于「近期用过的数据很快又被用」的假设，把近期数据保存在内存中。**还需为已映射语句单独配置高速缓存模型**才生效 |
| `enhancementEnabled` | `true` | 是否使用 **CGLIB** 中已优化的类来**提高延迟加载性能** |
| `useStatementNamespaces` | `false` | 是否使用**别名（命名空间）**。若为 `true`，客户端**必须使用别名调用**；若为 `false` 却在调用时用别名，会**找不到 SQL 报错** |
| `maxRequests` / `maxSessions` / `maxTransactions` | 示例值 32 / 10 / 5 | **均已废弃** |

> [!warning] 易错点（两个高频坑）
> 1. `maxRequests` / `maxSessions` / `maxTransactions` **三个配置项均已废弃**，且**都不会对数据库连接池的连接数产生直接影响**。若一定要配，必须满足 `maxRequests > maxSessions > maxTransactions`。
> 2. `useStatementNamespaces="true"` 时**客户端调用必须带命名空间前缀**（如 `"Account.queryList"`）；否则 `sqlMap.queryForList("queryList", ...)` 找不到语句。

> [!info] 延迟加载经典算例（必背）
> 假设 **1000 个客户**，每个客户 **1000 个订单**，每个订单 **25 个订单项**：
> - 全量加载：合并后数据由 **25,000,000（2500 万）个对象**组成，内存爆炸。
> - 延迟加载：用户看客户列表时，**只有 1000 个客户对象**在内存中；订单在点开客户时才加载，订单项同理。
> - 结论：对象数从 **25,000,000 降到 2025**（1000 客户 + 1000 订单 + 25 订单项），**只需改配置不改代码**。

#### 2.1.3 `<transactionManager>`——三种 type

| type | 含义 | 说明 |
|---|---|---|
| `JDBC` | 基于简单 JDBC 的事务管理器 | iBatis 的**局部事务** |
| `JTA` | 基于容器的事务管理器 | **主动模式**参与全局事务 |
| `EXTERNAL` | 非事务管理 | **被动模式**参与全局事务 |

**`type="JDBC"` 的局部事务三要素：**
1. 所谓**局部事务**：仅仅涉及**一个应用程序、一种资源**，并且**一次只能处理一个事务**；
2. 它使用**标准的 JDBC `Connection` API** 来管理事务；
3. 用于提供简单的基于 JDBC 的事务管理。

**主动（JTA）与被动（EXTERNAL）模式对比：**

| 模式 | 配置 | 是否需要 `UserTransaction` | 语义 |
|---|---|---|---|
| **主动模式** | `<transactionManager type="JTA">` + `<property name="UserTransaction" value="java:/ctx/con/someUserTtran"/>` + `<dataSource type="JNDI">` | **需要** | iBatis 通过 **JNDI** 查找 `UserTransaction`，**可以主动开始一个事务**，或在出错时**把事务状态设为 rollback-only** |
| **被动模式** | `<transactionManager type="EXTERNAL">` + `<dataSource type="JNDI">` | **不需要** | iBatis 认为事务由**应用程序之外的其他系统**负责，因此不需要 `UserTransaction` 属性 |

> [!warning] 原文笔误标注
> 原文被动模式示例中写的是 `<transanctionManager type="EXTERNAL">` 与 `</transanctionManager>`（多了一个 `n`），**正确拼写应为 `<transactionManager>`**。此为原文笔误，不是另一种元素。

#### 2.1.4 `<dataSource>`——type 定义的是「工厂」不是「数据源」

> [!note] 核心考点（极易记错）
> `dataSource` 元素**定义的是「数据源工厂应该使用的类」，而不是数据源本身**。iBatis 会用这个实现类去**创建实际的 DataSource**。

| type | 说明 |
|---|---|
| `SIMPLE` | 简单的数据源工厂 |
| `DBCP` | 使用 **Jakarta Commons 数据库连接池**的实现 |
| `JNDI` | 允许 iBatis **共享通过 **JNDI** 定位的、基于容器的数据源** |

**属性命名规则**：`JDBC.Driver` / `JDBC.ConnectionURL` / `JDBC.Username` / `JDBC.Password`，值用 `${driver}` 等占位符引用 properties。

**不用 properties 时的直写示例：**

```xml
<property name="JDBC.Driver" value="oracle.jdbc.driver.OracleDriver"/>
<property name="JDBC.ConnectionURL" value="jdbc:oracle:thin:@localhost:1521:ENSEMBLE"/>
<property name="JDBC.Username" value="DEMO"/>
<property name="JDBC.Password" value="DEMO"/>
```

#### 2.1.5 `<typeHandler>`

- 作用：用**类型处理器**把数据**从数据库特定的数据类型转换为应用程序中的数据类型**；通过 `typeHandler` 元素告诉 iBatis 需要在 `jdbcType` 与 `javaType` 之间转换哪些元素。
- **大多数情况下不需要编写自定义类型处理器**，iBatis 已预置许多常用处理器。
- 原文示例写法：`<typeHandler calllback="com.sjw...TypHandlerCallBack" javaType="boolean" jdbcType="VARCHAR"/>`

> [!warning] 原文笔误标注
> 上例中的属性名 `calllback` 为原文笔误（三个 `l`），**实际应为 `callback`**；另 `TypHandlerCallBack` 疑为 `TypeHandlerCallBack` 漏字。且示例中 `javaType="boolean"` 却是**类的全限定名写法**（应为 `java.lang.Boolean` 或 `boolean` 别名），此处原文自相歧义，**照原文保留，不代为改正**。

#### 2.1.6 `<sqlMap>`（引用映射文件）

| 属性 | 使用场景 |
|---|---|
| `resource` | sqlMap 文件**在类路径上**时使用——比如放在 **jar 包和 war 包**中，引用相对简单 |
| `url` | **显式指定具体位置**；该属性使用 **`java.net.URL` 类**来解析文件位置 |

### 2.2 MyBatis 全局配置文件（Configuration.xml）

> [!note] 命名约定与 DTD
> MyBatis 中一般命名为 **`Configuration.xml`（文件名任意）**。DTD 与 iBatis **不同**：
> `<!DOCTYPE configuration PUBLIC "-//mybatis.org//DTD Config 3.0//EN" "http://mybatis.org/dtd/mybatis-3-config.dtd">`
> **iBatis 和 MyBatis 的全局配置文件使用不同的 DTD 约束，映射文件的 DTD 约束也不相同**，升级迁移时必须同时改两处。

#### 2.2.1 `<settings>`（MyBatis 版）

> [!note] 语法变化
> MyBatis 改为**子元素**写法：`<settings><setting name="props1" value="value1"/><setting name="props2" value="value2"/></settings>`。

| setting | 示例值 | 含义 / 与 iBatis 的对应 |
|---|---|---|
| `cacheEnabled` | `true` | 全局映射器缓存开关。**iBatis 中以 `cacheModelsEnabled` 体现** |
| `lazyLoadingEnabled` | `true` | 延迟加载 |
| `aggressiveLazyLoading` | `true` | 延迟加载（激进模式） |
| `multipleResultSetsEnabled` | `true` | 是否允许单语句返回多个结果集 |
| `useColumnLabel` | `true` | 使用列标签代替列名 |
| `useGeneratedKeys` | `false` | 是否启用 JDBC 自动生成主键 |
| `autoMappingBehavior` | `PARTIAL` | 自动映射行为 |
| `defaultExecutorType` | `SIMPLE` | 默认执行器类型 |
| `defaultStatementTimeout` | `25` | 默认语句超时（秒） |
| `safeRowBoundsEnabled` | `false` | 是否允许在嵌套语句中使用分页 |
| `mapUnderscoreToCamelCase` | `false` | 下划线→驼峰自动映射 |
| `localCacheScope` | `SESSION` | 本地缓存作用域 |
| `jdbcTypeForNull` | `OTHER` | 空值对应的 JDBC 类型 |
| `lazyLoadTriggerMethods` | `equals,clone,hashCode,toString` | 触发延迟加载的方法名列表 |

#### 2.2.2 `<typeAliases>` 与 `<typeHandlers>`

- `<typeAliases>`：为 Java 类型指定别名，之后 XML 中可用别名取代全限定名。
  ```xml
  <typeAliases>
    <typeAlias alias="Author" type="domain.blog.Author"/>
  </typeAliases>
  ```
- `<typeHandlers>`：注册自定义类型处理器（只写 `handler` 类即可，由注解或泛型推断类型）。
  ```xml
  <typeHandlers>
    <typeHandler handler="org.mybatis.example.ExampleTypeHandler"/>
  </typeHandlers>
  ```

#### 2.2.3 `<objectFactory>`

> [!note] 核心结论
> 查询结果映射成 Java 类时，**Java 对象实例是通过 `ObjectFactory` 初始化生成的**。默认 `ObjectFactory` 支持**默认构造函数**和**带参数构造函数**两种初始化；可通过继承 `DefaultObjectFactory` 重写。

```java
public class ExampleObjectFactory extends DefaultObjectFactory {
  public Object create(Class type) {
    return super.create(type);
  }
  public Object create(Class type, List<Class> constructorArgTypes, List<Object> constructorArgs) {
    return super.create(type, constructorArgTypes, constructorArgs);
  }
  public void setProperties(Properties properties) {
    // 父类的 setProperties 是空实现，因此这里一般取出 properties
    super.setProperties(properties);
  }
  public <T> boolean isCollection(Class<T> type) {
    return Collection.class.isAssignableFrom(type);
  }
}
```

**`ObjectFactory` 接口的三个方法语义：**

| 方法 | 作用 |
|---|---|
| `create(Class)` | 处理**默认构造方法** |
| `create(Class, List<Class>, List<Object>)` | 处理**带参数构造方法** |
| `setProperties(Properties)` | 配置注入；**在 ObjectFactory 实例初始化后**，`<objectFactory>` 元素体中定义的属性会被传给此方法 |

```xml
<objectFactory type="org.mybatis.example.ExampleObjectFactory">
  <property name="someProperty" value="100"/>
</objectFactory>
```

#### 2.2.4 `<plugins>`（拦截器，MyBatis 新增能力）

**MyBatis 默认允许插件拦截以下四个接口的方法：**

| 接口 | 可拦截方法 |
|---|---|
| `Executor` | `update`, `query`, `flushStatements`, `commit`, `rollback`, `getTransaction`, `close`, `isClosed` |
| `ParameterHandler` | `getParameterObject`, `setParameters` |
| `ResultSetHandler` | `handleResultSets`, `handleOutputParameters` |
| `StatementHandler` | `prepare`, `parameterize`, `batch`, `update`, `query` |

> [!note] 设计意图
> 当这些接口方法不能满足需求时，**不需要修改 MyBatis 源码**，而是用拦截器（实现 `Interceptor` 接口）完成功能扩展。

```java
public interface Interceptor {
  Object intercept(Invocation invocation) throws Throwable;
  Object plugin(Object target);
  void setProperties(Properties properties);
}
```

**自定义拦截器完整示例（`@Intercepts` + `@Signature` + `Plugin.wrap`）：**

```java
@Intercepts( {
       @Signature(method = "query", type = Executor.class, args = {
              MappedStatement.class, Object.class, RowBounds.class,
              ResultHandler.class }),
       @Signature(method = "prepare", type = StatementHandler.class, args = { Connection.class }) })
// @Intercepts 表明当前对象是一个 Interceptor；@Signature 表明要拦截的接口、方法以及对应的参数类型
public class MyInterceptor implements Interceptor {
   // intercept 方法就是要进行拦截的时候要执行的方法
    public Object intercept(Invocation invocation) throws Throwable {
       Object result = invocation.proceed();
       System.out.println("Invocation.proceed()");
       return result;
    }
    /*
        在 plugin 方法中新建可拦截对象的时候会调用该拦截器的 plugin 方法来决定是返回目标对象本身还是代理对象。
        对于这个拦截器而言，当 MyBatis 要的是 Executor 或 StatementHandler 对象时就会返回一个代理对象，
        其他都是原目标对象本身。然后当 Executor 代理对象在执行参数类型为 MappedStatement、Object、RowBounds
        和 ResultHandler 的 query 方法，或 StatementHandler 代理对象在执行参数类型为 Connection 的 prepare
        方法时，就会触发当前拦截器的 intercept 方法进行拦截；执行这两个接口对象的其他方法时都只是做一个
        简单的代理。这些配置由 @Signature 定义。
    */
    public Object plugin(Object target) {
       // Plugin 是 Interceptor 默认实现，wrap 方法决定要返回的对象是目标对象还是对应的代理
       return org.apache.ibatis.plugin.Plugin.wrap(target, this);
    }
    public void setProperties(Properties properties) {
       String prop1 = properties.getProperty("prop1");
       String prop2 = properties.getProperty("prop2");
       System.out.println(prop1 + "------" + prop2);
    }
}
```

**注册方式：**

```xml
<plugins>
  <plugin interceptor="org.mybatis.example.ExamplePlugin">
    <property name="someProperty" value="100"/>
  </plugin>
</plugins>
```

> [!warning] 易错点
> 定义自己的 `Interceptor` **最重要的是实现 `plugin` 方法和 `intercept` 方法**。只实现 `intercept` 而不调 `Plugin.wrap()`，拦截器根本不会被织入目标对象。

#### 2.2.5 `<environments>` / `<transactionManager>` / `<dataSource>`

```xml
<environments default="demo">
<environment id="demo">
    <transactionManager type="JDBC"/>
    <dataSource type="UNPOOLED">
        <property name="driver" value= … />
        <property name="url" value= … />
        <property name="username" value="root"/>
        <property name="password" value="root"/>
    </dataSource>
</environment>
</environments>
```

**`<transactionManager>` 的 type：**

| type | 行为 |
|---|---|
| `JDBC` | 直接简单使用 JDBC 的**提交和回滚**设置；**依赖从数据源得到的连接来管理事务范围** |
| `MANAGED` | **几乎什么都不做**——它从来不提交或回滚一个连接，而是**让容器来管理事务的整个生命周期**（如 Spring 或 J2EE 应用服务器）。**默认情况下它会关闭连接**；某些容器不希望这样，可设 `closeConnection=false`：<br>`<transactionManager type="MANAGED"/>`<br>`<property name="closeConnection" value="false"/>`<br>`</transactionManager>` |

**`<dataSource>` 的 type（MyBatis 内置三种）：**

| type | 说明 |
|---|---|
| `UNPOOLED` | **每次新建连接，不使用连接池** |
| `POOLED` | 使用 **MyBatis 自己的连接池** |
| `JNDI` | 使用 **JNDI** 得到连接；此时 property 为 `<property name="data_source" value="java:comp/env/jdbc/demo"/>` |

> [!note] 为什么引入 `<environments>`
> 通过 `<environments>` 管理数据源，**主要是为了简化在多套数据源配置之间的切换**，比如开发环境和发布环境使用不同的配置。

#### 2.2.6 `<mappers>`

```xml
<mappers>
  <mapper resource="footmark/mybatis/demo/UserInfoMapper.xml"/>
  <mapper url="file:///var/mappers/BlogMapper.xml"/>
  <mapper class="org.mybatis.builder.PostMapper"/>
  <package name="org.mybatis.builder"/>
</mappers>
```

> [!warning] 易错点（必现错误）
> MyBatis `<mapper>` 的 **`namespace` 属性必须存在**，否则报错：`Error parsing SQL Mapper Configuration`。

### 2.3 全局配置文件的 5 条区别（原文「4、区别」）

> [!warning] 原文编号缺失
> 原文此处编号为 ①②③④ 后**直接跳到 ⑥，缺 ⑤**（疑为原文笔误/漏编号），此处如实保留，不做补全。

| # | 维度 | iBatis | MyBatis |
|---|---|---|---|
| ① | **根元素** | `<sqlMapConfig>` | `<configuration>` |
| ② | **`<settings>` 写法** | 属性平铺：`<settings props1="value1" props2="value2" ... />` | 子元素：`<settings><setting name="props1" value="value1"/>...</settings>` |
| ③ | **事务管理器 + 数据源** | `<transactionManager type="JDBC"><dataSource type="SIMPLE">...</dataSource></transactionManager>`（**平铺，无 environments 包裹**） | `<environments default="demo"><environment id="demo"><transactionManager type="JDBC"/><dataSource type="POOLED">...</dataSource></environment></environments>` |
| ④ | **指定映射文件** | 多个平铺的 `<sqlMap resource=... />` | 统一包在 `<mappers>` 里：`<mappers><mapper resource=... />...</mappers>` |
| ⑥ | **可否用代码代替配置文件** | 原文未给出对应能力 | **可以**（见下） |

**⑥ 用代码代替全局配置文件（MyBatis 独有）：**

```java
DataSource ds = …… // 获取一个 DataSource
TransactionFactory txFactory = new JdbcTransactionFactory();
Environment env = new Environment("demo", txFactory, ds);
Configuration cfg = new Configuration(env);
cfg.addMapper(UserInfoMapper.class);
SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(cfg);
```

- `addMapper()` 的参数通常是一个**接口**，可以在接口里定义若干方法，**在方法上使用注解指定映射的 SQL 语句**：

```java
interface UserInfoMapper {
  @Select("select * from userinfo where userid = #{userid}")
  public UserInfo getUserInfo(int userid);
}
// 对应的数据访问方法
UserInfoMapper userinfoMapper = sqlSession.getMapper(UserInfoMapper.class);
UserInfo userinfo = userinfoMapper.getUserInfo(1);
```

> [!note] 命名演变的含义（原文结论）
> iBatis 常见的 `sqlMap` 在 MyBatis 中被逐渐淡化：根元素 `<sqlMapConfig>` → `<configuration>`，映射文件元素 `<sqlMap>` → `<mapper>`，客户端 `SqlMapClient` → `SqlSession`。
> 这个变化说明两点：**① 减少开发者切换框架的学习成本**（改用 Mapper / Session / Configuration 等 ORM 通用名）；**② MyBatis 充分吸收了其他 ORM 框架的好实践，现在已不仅仅是一个 SQL 映射框架了**。

### 2.4 代码区别（`<<代码区别>>`）

| 步骤 | iBatis | MyBatis |
|---|---|---|
| 读配置 | `Reader reader = Resources.getResourceAsReader("sqlMapConfig.xml");` | `Reader reader = Resources.getResourceAsReader("Configuration.xml");` |
| 构建入口 | `SqlMapClient sqlMap = SqlMapClientBuilder.buildSqlMapClient(reader);` | `SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(reader);` |
| 打开会话 | —（直接复用 `sqlMap`） | `SqlSession sqlSession = sqlSessionFactory.openSession();` |
| CRUD | 用 `sqlMap` 进行 CRUD | 用 `sqlSession` 进行 CRUD |

```java
// iBatis
Reader reader = Resources.getResourceAsReader("sqlMapConfig.xml");
SqlMapClient sqlMap = SqlMapClientBuilder.buildSqlMapClient(reader);
// 之后使用 sqlMap 进行 CRUD ....

// MyBatis
Reader reader = Resources.getResourceAsReader("Configuration.xml");
SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(reader);
SqlSession sqlSession = sqlSessionFactory.openSession();
// 之后使用 SqlSession 进行 CRUD ...
```

> [!warning] 强制模板（MyBatis 必写）
> 对 `sqlSession` 的操作**必须使用如下模板**，否则连接泄漏：
> ```java
> try {
>     ...
> } finally {
>     sqlSession.close();
> }
> ```

---

## 三、SQL 映射文件

> [!tip] 本篇定位
> 原文 `<<SQL映射文件>>` 下先讲 iBatis 的 SQL 映射文件（含 `<<SQLMap API>>`、`<<自动结果映射>>`、`<<显示结果映射>>`、`<<映射参数>>`、`<<SqlMap DML API>>`、`<<DML sql映射文件>>` 六个子块），再讲 MyBatis 的 SQL 映射文件。**参数是 `#xxx#` / `$xxx$`，MyBatis 是 `#{xxx}` / `${xxx}`**——这条对应关系必须记死。

### 3.1 iBatis 的 SQL 映射文件

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE sqlMap PUBLIC "-//ibatis.apache.org//DTD SQL Map 2.0//EN"
    "http://ibatis.apache.org/dtd/sql-map-2.dtd">
<sqlMap namespace="Account">
    <!-- 为自定义类定义别名 -->
    <typeAlias alias="Account" type="com.sjw.demo.ibatis.Account" />
    ...
</sqlMap>
```

#### 3.1.1 SqlMap 查询 API

**`queryForObject()` —— 三个重载：**

```java
Object queryForObject(String id) throws SQLException;
Object queryForObject(String id, Object parameter) throws SQLException;
Object queryForObject(String id, Object parameter, Object result) throws SQLException;
```

| 重载 | 行为 |
|---|---|
| ① 无参 / ② 带参 | **只要返回的对象有默认构造函数，就能创建它，否则报错** |
| ③ 带 `result` | 接收一个**被用作返回值的对象**；运行已映射语句后**并不会创建新对象**，而是在该参数对象中设置特性。**如果请求对象没有默认构造函数或构造函数私有，就用这个版本** |
| 通用 | **如果查询返回不止一行，抛出异常** |

**`queryForList()` —— 三个重载：**

```java
List queryForList(String id) throws SQLException;
List queryForList(String id, Object parameter) throws SQLException;
List queryForList(String id, Object parameter, int skip, int max) throws SQLException;
```

- ①② 返回映射语句的**所有对象**；
- ③ `skip` 表示**跳到所有对象的指定位置**，并返回后面的 `max` 行（即分页）。

**`queryForMap()` —— 两个重载：**

```java
Map queryForMap(String id, Object parameter, String key) throws SQLException;
Map queryForMap(String id, Object parameter, String key, String value) throws SQLException;
```

> [!note] 关键区别
> 该方法用于从数据库返回**由一行或多行组成的一个 Java `Map`（不是 `List`）**。

| 重载 | 键（key） | 值（value） | 示例 |
|---|---|---|---|
| 版本一 | `key` 参数指定的**对象某个特性** | **已映射语句返回的对象本身** | `Map map = sqlMap.queryForMap("Account.queryMap", null, "USERID");` → 键是 `USERID` 特性，**值是完整的 Account bean** |
| 版本二 | `key` 参数指定的特性 | **`value` 参数所标识的对象的属性** | `Map map1 = sqlMap.queryForMap("Account.queryMap", null, "USERID","USERNAME");` → 键是 `USERID`，**值是 Account 的 UserName 属性** |

#### 3.1.2 自动结果映射（`resultClass`）

**三条机制要点：**

1. 使用 `resultClass` 时，**自动结果映射机制会在已映射语句第一次被执行时迅速创建一个结果映射**，然后应用于这条映射语句——**第一次映射时有额外开销**。`resultClass` 可以是 `int` 或其他 `typeAlias` 的别名。
2. 三种方式：**单列选择、固定多列选择、动态多列选择**。
3. **如果既没有提供结果映射（resultMap）也没有提供结果类（resultClass），iBatis 将执行语句但不返回任何东西。**

##### 3.1.2.1 单列选择

- 返回 Account 表中所有 `accountId` 值，作为**简单 `Integer` 对象的 `List`**。

```xml
<select id="getAllAccountIdValues" resultClass="int">
    select accountId as value from Account
</select>
```

```java
List list = sqlMap.queryForList("Account.getAllAccountIdValues", null);
```

##### 3.1.2.2 固定多列选择

- 查询返回多列时，可用自动结果映射告诉 iBatis **将列名作为 bean 的特性名，或作为 Map 的键**。
- **如果所选择的列在数据库中存在，但不存在于 bean 中，不会报错，但得不到数据。**

```xml
<select id="queryList" resultClass="hashmap">
    select * from user_account
</select>
```

```java
List list = sqlMap.queryForList("Account.queryList", null, 0, 2);
```

> [!warning] 易错点
> `resultClass` **使用 `hashmap` 而不是 `list`**——用 `list` 会返回空。这是一个非常容易踩的坑（自动映射的目标是「一行 → 一个 Map」，不是「一行 → 一个 List」）。

##### 3.1.2.3 动态多列选择

- 用 **`remapResults` 属性 + 动态 SQL** 演示如何动态改变已映射语句返回的数据。
- **每次该动态语句执行时都要重新确定结果映射，对性能影响很大，只有确实需要才使用该特性。**

```xml
<select id="getDynamic" remapResults="true" resultClass="hashmap">
    select userid, username,
    <dynamic>
        <isEqual property="includePassword" compareValue="true">
            password,
        </isEqual>
    </dynamic>
    groupname
    from user_account
    <dynamic prepend="where">
        <isNotEmpty property="city" prepend="and">city like #city#</isNotEmpty>
        <isNotNull property="userid" prepend="and ">
            userid = #userid#
        </isNotNull>
    </dynamic>
</select>
```

**涉及的动态标签：** `<dynamic prepend="...">`、`<isEqual property compareValue>`、`<isNotEmpty property prepend>`、`<isNotNull property prepend>`。

#### 3.1.3 显式结果映射（`resultMap`）

- 使用 `resultMap`，并定义 `<resultMap>` 元素。

**`<result>` 标签的 6 个可用属性：**

| 属性 | 说明 |
|---|---|
| `property` | 指定 **JavaBean 中的特性名**，或作为参数 **Map 的 key 值**。当 `resultMap` 的 `class` 是 bean 时代表特性名；当 `class` 是 Map 实现类时代表**键名** |
| `column` | 提供 `ResultSet` 中**用于填充特性的列名** |
| `columnIndex` | 可选，用**列索引**代替 `ResultSet` 中的列名。**能提高性能，但这取决于 JDBC 驱动** |
| `jdbcType` | 显式指定 ResultSet 列的**数据库列类型**。因为 Java 只有一个 `Date` 类型，而 SQL 数据库通常**至少 3 种**（DATE/TIME/TIMESTAMP），指定它才能保证日期等被正确设置 |
| `javaType` | 通常 iBatis 可通过**反射**取得；某些情况下反射取不到，**此时不指定则默认为 `Object` 类型** |
| `nullValue` | 从数据库读出的**某列的 null 值被替换为 `nullValue` 的值** |

```xml
<resultMap id="PrimitiveResultExample" class="PrimitiveResult">
    <result property="orderCount" column="orderCount"/>
</resultMap>
<select id="getPrimitiveById" resultMap="PrimitiveResultExample">
    select count(*) as orderCount from orders
</select>
```

#### 3.1.4 映射参数

> [!note] 两种方式
> **内联参数映射** 与 **外部参数映射**。原文明确：**外部参数映射比较明确**。

##### 3.1.4.1 外部参数映射（`parameterMap`）

**4 条优势：**

1. **性能比内联参数映射更高**（因为**第一次被调用时不必动态生成**）；
2. 能在 **iBatis 加载它时同时进行验证**；
3. 可以让**多个 SQL 语句公用参数映射**；
4. 明确、可复用。

**`<parameter>` 子元素的可用属性：**

| 属性 | 说明 |
|---|---|
| `property` | 指定 **JavaBean 中的特性名**，或作为参数 **Map 的 key 值** |
| `javaType` | 通常反射可取得；**取不到时若不指定则默认为 `Object` 类型** |
| `jdbcType` | **当某列可以为空时该特性才有用，此时数据库类型是必须设置的**（见下方 `setNull` 原理） |
| `nullValue` | 双向替换：**写入时**，若 bean 中某特性的值等于 `nullValue`，则**将该特性替换为 null 写入**；**读出时**，若数据库读出 null，则**将相应 bean 字段或 Map 键值对替换为该值** |
| `mode` | 存储过程参数模式（`IN` / `OUT` / `INOUT`） |
| `typeHandler` | 自定义类型处理器 |

> [!note] 为什么可以为 null 的列必须写 `jdbcType`（原理级考点）
> JDBC API 用这个方法把空值发送到数据库：
> ```java
> public void setNull(int parameterIndex, int SqlType)
> ```
> 如果没有明确告诉 iBatis 使用何种数据库类型，iBatis 会**默认使用 `java.sql.Types.OTHER` 作为第二个参数**，但**一些数据库驱动程序不允许这么做（例如 Oracle 驱动），此时就会报错**。

**校验差异（重要）：**

| 参数类型 | 引用不存在的字段时 |
|---|---|
| **Bean**（`parameterMap class="JavaBean"`） | 在 SQL 映射文件中**试图引用该 bean 中不存在的特性时，iBatis 加载该参数映射就会报错** |
| **Map**（`parameterMap class="Map实现类"`） | **iBatis 无法判断**（不会报错） |

**示例：使用 Bean**

```xml
<parameterMap id="fullParameter" class="Account">
    <parameter property="userid" jdbcType="INTEGER" nullValue="ThisIsNull"/>
    <parameter property="username" jdbcType="VARCHAR" />
</parameterMap>
<select id="selectWithParameterMap" parameterMap="fullParameter">
    select * from Account where userid=? and username=? ...
</select>
```

```java
Account account = new Account();
account.setUserId("11");
account.setUserName("22");
List list = sqlMap.queryForList("Account.selectWithParameterMap", account);
```

> [!warning] 易错点
> **`userid` 和 `username` 必须和 Account 类中的变量名完全一致**（大小写敏感）。上例中 XML 写 `userid`，Java 侧却是 `setUserId(...)`（`userId` 驼峰）——**原文此处变量名命名风格不一致，属原文笔误，实际项目必须保证严格一致**。

**示例：使用 Map**

```xml
<parameterMap id="fullParameter" class="java.util.HashMap">
...
</parameterMap>
```

```java
Map map = new HashMap();
map.put("userId1", "11");
map.put("userName", "11");
sqlMap.queryForList("selectWithParameterMap", map);
```

##### 3.1.4.2 内联参数映射

> [!note] 特征
> **第一次被调用时被动态生成**（这是它比外部参数映射慢的原因）。

**方式一：使用 `#` 号（推荐）**

```xml
<select id="getAllUsers" parameterClass="string" resultClass="hashmap">
    select * from user_account where groupname = #groupName#
</select>
```

**iBatis 调用这条 SQL 的过程（3 步）：**

1. iBatis 把占位符 `#groupName#` **变为一个预备语句参数**：`where groupname = ?`；
2. 将**参数值设为调用时传入的值**；
3. **执行预备语句**（**PreparedStatement**）。

**方式二：使用 `$` 语法（有风险）**

- 用来**把值直接插入到 SQL 语句中**（在该语句被转换为参数化语句**之前**）。
- **会引起性能和 SQL 注入问题**。
- **适用场景**：`where` 中使用 `LIKE` 时，`$` 适用而 `#` 不适用。

```xml
<select id="getLikeUsers" parameterClass="string" resultClass="hashmap">
    select * from user_account where groupname like upper('%$groupName$%')
</select>
```

| 传入参数 | 生成的 where 语句 |
|---|---|
| `sjw` | `where gourpname like '%sjw%'`（**原文此处拼作 `gourpname`，为笔误，应为 `groupname`**） |
| `sjw';drop table user_account;` | `where groupname like '%sjw';  drop table user_account;%'` —— **变成两条语句，注入成功** |

> [!warning] 安全性结论（必背）
> `$xxx$` 是**字符串拼接**，等价于 **SQL注入** 敞口；`#xxx#` 才是**占位符预编译**。凡是来自用户输入的值，一律用 `#`，**只有 ORDER BY 列名、`LIKE` 这类无法参数化的位置才考虑 `$`，且必须白名单校验**。

**方式三：内联参数中使用数据库类型**

- 在内联参数里也能用外部参数允许的特性（如 `jdbcType`、`nullValue`），**只要用冒号将「参数名 : 数据库类型 : 空值占位符」分隔即可**。

```xml
<select id= "xxx" resultClass="java.util.HashMap">
    select * from order
    where shipDate > #value:DATE#
</select>
```

#### 3.1.5 SqlMap DML API

```java
Object insert(String id)
Object insert(String id, Object parameter)
int update(String id)
int update(String id, Object parameter)
int delete(String id)
int delete(String id, Object parameter)
```

> [!note] 返回值差异（高频考点）
> - `insert` 返回 `Object` —— 是**插入数据返回的主键信息**；**如果没有主键返回 `null`**。
> - `update` / `delete` 返回 `int` —— **受影响的行数**。

#### 3.1.6 DML SQL 映射文件

##### 3.1.6.1 insert

**① 使用内联参数映射：**

```xml
<insert id="insertTest1">
    insert into Account values (#userId: VARCHAR#, #userName: VARCHAR#)
</insert>
```

```java
sqlMap.insert("insertTest1", account);
```

> [!warning] 易错点
> **SQL 中的参数名必须和 Account 中的属性名完全一致。**

**② 使用外部参数映射：**

```xml
<parameterMap class="Account" id="fullParameter">
    <parameter property="userId" jdbcType="VARCHAR" />
    <parameter property="userName" jdbcType="VARCHAR" />
</parameterMap>
<insert id="insertTest2" parameterMap="fullParameter">
    insert into Account values (?,?)
</insert>
```

```java
sqlMap.insert("insertTest2", account);
```

**③ 主键：`<selectKey>`**

```xml
<insert id="insert">
<selectKey keyProperty="userid" resultClass="int">
    select $seqName$ from dual
</selectKey>
insert into acct values (#userid#, #username#, #password#,#groupname#)
</insert>
```

- `<selectKey>` 是 **`<insert>` 元素的一个专用子元素**；若数据库设计为**自动生成主键**即可使用它。

**两种获取主键的方式：**

| 方式 | 时机 | 优缺点 |
|---|---|---|
| **插入后抓取** | 把记录插入数据库、数据库自动生成主键**后**，立即抓取主键 | **依赖数据库驱动**；**当两个线程同时插入数据时，一些数据库驱动会返回另一个线程的主键**（严重问题） |
| **插入前获取** | 在插入记录**之前**获取该键 | **需要更多工作量，但安全性高**（上例即为此方式） |

- `<selectKey>` 中的取键语句可以**写死**（`select acct_seq.nextval from dual`），也可以**用参数形式**；用参数形式时需在客户端调用时传入主键名称（如 `acct_seq.nextval`）。

```java
Acct acct = new Acct();
acct.setUsername("sjw");
acct.setPassword("sjw");
acct.setGroupname("itman");
acct.setSeqName("acct_seq.nextval");
Integer resultPk = (Integer) sqlMap.insert("DML.insert", acct);
```

> [!note] 两条关键结论
> 1. **`insert` 的返回值只有在使用主键 `<selectKey>` 时才有**（否则返回 `null`）。
> 2. **`keyProperty` 会告诉 iBatis 把获取到的键值设为待插入对象相应特性的值**，因此**可以忽略返回值**——被插入对象的主键已被设置好（上例中 `userid` 属性被设置）。

##### 3.1.6.2 update 与批量更新

**原文给出的 4 条事实：**

| # | 结论 |
|---|---|
| ① | iBatis 允许**用一条 SQL 影响数据库中的一条或多条记录**；而**其它大多数 ORM 工具只允许一次修改一条记录** |
| ② | **iBatis 目前没有实现为记录提供某种形式的锁**，无法管理对相同数据的并发修改 |
| ③ | iBatis 根本上是一个 SQL 映射工具，**更新数据库时并不管理对象间的关系**。必须在**数据层而不是 iBatis 中**处理对象关系 |
| ④ | 复杂对象保存出错会导致**数据不一致**，需用**批量更新**解决事务和性能问题 |

**问题代码（会留下不一致状态）：**

```java
public void saveOrder(SqlMapClient sqlMap, Order order) {
    if (order.getOrderId() == null)
        sqlMap.insert("Order.insert", order);
    else
        sqlMap.update("Order.insert", order);
    for (int i=0 ; i < order.getOrderItem().size() ; i++) {
        OrderItem oi = (OrderItem)order.getOrderItems().get(i);
        oi.setOrderId(order.getOrderId());
        sqlMap.insert("OrderItem.insert", oi);
    }
}
```

> [!warning] 易错点
> 上面这段代码的致命问题：**for 循环中若某条插入失败，数据处于不一致状态——因为每次 DML 都会 commit**。另注意第 650 行 `order.getOrderItem().size()` 与第 651 行 `order.getOrderItems()` 名称不一致（**原文笔误**，应为同一个 `getOrderItems()`）。

**改进后的批量版本：**

```java
public void saveOrder(SqlMapClient sqlMap, Order order) {
    sqlMap.startTransaction();
    try {
        if (order.getOrderId() == null)
            sqlMap.insert("Order.insert", order);
        else
            sqlMap.update("Order.insert", order);
        sqlMap.startBatch();
        for (int i=0 ; i < order.getOrderItem().size() ; i++) {
            OrderItem oi = (OrderItem)order.getOrderItems().get(i);
            oi.setOrderId(order.getOrderId());
            sqlMap.insert("OrderItem.insert", oi);
        }
        sqlMap.executeBatch();
        sqlMap.commitTransaction();
    } finally {
        sqlMap.endTransaction();
    }
}
```

**4 条关键说明：**

- **a.** 必须**等父记录更新完成后才开始批处理**。原因是：order 的主键用 `selectKey` 生成，而**使用批处理时，直到调用 `executeBatch()` 执行这些批处理语句时，数据库生成键才会产生，之前所有 SQL 都不会被执行**。
- **b.** 如果使用 `selectKey` 语句更新插入对象的系统生成键，**它们将为所生成的键返回空值**。
- **c.** 使用批处理执行语句**可能**提高性能；**而这些语句能被组成存储过程时，性能提升更大**。
- **d.** 执行批处理语句时，**只有当 `PreparedStatement` 对象和以前已映射语句完全一致时才复用**这些 `PreparedStatement`；不是相同语句就不会复用。

##### 3.1.6.3 使用存储过程

```xml
<parameterMap id="swapProcedureMapper" class="java.util.Map">
    <parameter property="a" mode="IN" />   <!-- 默认可以不写 -->
    <parameter property="b" mode="INOUT" />
    <parameter property="c" mode="OUT" />
</parameterMap>
<procedure id="swapProcedure" parameterMap="swapProcedureMapper">
    {call swap(?, ?) }
</procedure>
```

```java
Map m = new HashMap();
m.put("a", 1);
m.put("b", 2);
m.put("c", 3);
sqlMap.queryForObject("swapProcedure", m);
// 调用后 Map 中 key 为 b、c 的值会被存储过程改变
```

> [!warning] 原文笔误标注（3 处）
> 1. 上例结束标签写作 `</paramterMap>`，**正确应为 `</parameterMap>`**。
> 2. `<parameter property="a" mode="IN" />` 后注释「(默认可以不写)」——指 **`mode` 默认为 `IN`**。
> 3. `<procedure>` 中 `{call swap(?, ?) }` 只写了 **2 个占位符**，但 `parameterMap` 定义了 **3 个参数（a/b/c）**——**原文此处参数个数矛盾**，实际应按需声明全部参数。

##### 3.1.6.4 使用 XML 向已映射语句传递参数

```xml
<select id="getByxmlId" resultClass="Account" parameterClass="xml">
    select * from user_account where userid= #userid#
</select>
```

```java
String parameter = "<a1><userid>3</userid></a1>";
Account account = (Account) sqlMap.queryForObject("Qry.getByxmlId", parameter);
```

- **XML 作为参数传递时并非结构严格的 XML**，只是一段**格式良好的 XML 片段**。
- 最外层元素**包装要传递的名/值对**，**最外层元素可以是任何名称**（上例为 `<a1>`）。
- 同样可以使用 **DOM** 作为参数，此时 `parameterClass` 必须是 **`dom`**：

```java
Document parameterDocument = DocumentBuilderFactory.newInstance().newDocumentBuilder().newDocument();
...
Account account = (Account) sqlMap.queryForObject("Qry.getByxmlId", parameterDocument);
```

##### 3.1.6.5 使用 XML 作为结果映射

```xml
<select id="getByIdValueXml" resultClass="xml" xmlResultName="User_Account">
    select * from user_account where userid= #userid#
</select>
```

- `resultClass` 必须是 **`xml`**；`xmlResultName` 是**返回的 XML 的根元素名称**。

| 返回条数 | 结果类型 | 调用 |
|---|---|---|
| **一条记录** | 返回一个 `String` 代表 XML | `String xmlData = (String) sqlMap.queryForObject("Qry.getByIdValueXml", new Integer(3));` |
| **多条记录** | **希望得到一个单个 XML 文档（含很多账户元素），但实际得到的是一个 XML 的 `List`** | `List xmlList = sqlMap.queryForList("Qry.getAllXml", null);` |

> [!warning] 易错点
> 多行查询**不会**自动合并成一个大 XML 文档，而是**返回 `List<String>`**，每个元素是一段 XML。想合成单文档要自己拼。

##### 3.1.6.6 映射复杂集合

**两种方案对比（核心）：**

| 方案 | 做法 | SQL 次数 | 对象数 | 内存 | 适用 |
|---|---|---|---|---|---|
| **延迟加载**（`lazyLoadingEnabled=true`） | 子记录按需加载 | 3 次 | 2025 | 小 | 大型数据集但**并非每条记录都会被用到**（如页面逐个点击展开） |
| **`groupBy`** | 结果映射定义关联关系 + **连接查询** | **1 条 SQL** | 全量 | **和非延迟加载一样大** | 小型数据集，或**所有数据肯定会被使用** |

**方案 A：`<result ... select="...">` 嵌套 select（会产生 N+1）**

```xml
<resultMap id="ResultAccountInfoMap" class="com.sjw.demo.ibatis.AccountInfo">
    <result property="userid" column="userid" />
    <!-- 其中 column 属性所代表列名的查询值，作为子 select 的参数 #value# 传递 -->
    <result property="orderList" column="orderid" select="Qry.getOrderInfoList" />
</resultMap>
<select id="getOrderInfoList" resultClass="com.sjw.demo.ibatis.OrderInfo">
    select * from orderinfo where orderid=#value#
</select>
<!-- 该 select 语句必须包含 resultMap 中 result 属性定义的所有 column，
     不包括含 select 属性的 column，因为它在另一个 select 语句中定义 -->
<select id="accountInfoList" resultMap="ResultAccountInfoMap">
    select userid  from accountinfo
</select>
```

```java
List list = sqlMap.queryForList("Qry.getAccountInfoList", null);
```

**由此引出的三个问题：**

> [!note] 问题 1：数据库频繁 I/O
> 1000 条 Account，每条关联 1000 条 Order，每条 Order 关联 25 条 OrderItem。全量加载需执行**超过 1,000,000 条语句**，并创建**约 2500 万个 Java 对象**。
> > [!warning] 原文数据矛盾（显式标注）
> > 原文此处写「(1 条语句查找所有 Account，**查找 Order 需要 1000 条**，查找 OrderItem 需要 1000 条)」——按 1000 客户 × 1000 订单的比例，查找 Order 应为 **1000×1000 = 1,000,000 条**，而非 1000 条。**原文此处数字自相矛盾，如实标注，不做修正。**

> [!note] 问题 2：N+1 查询（`[[N+1查询]]`）
> 它是**由于试图加载和父记录相关的子记录造成的**：执行一个查询获取 **N 条父记录**，为获得所有这些父记录的子记录，**必须再执行 N 个查询**，共 **N+1 个查询**。

**问题 3：解决方法**

- **① 延迟加载**（针对问题 1）：适用于**获取较大型但并非每条记录都会被用到**的数据集。
  - 必须在 `sqlMapConfig.xml` 的 `<setting>` 元素中将 **`lazyLoadingEnabled` 设为 `true`** 启用。
  - **这是一个全局属性，SQL 映射中的虽有（原文用词，意为「所有」）SQL 语句都会使用延迟加载。**
  - 效果：深入到订单细节的查询只需 **3 次查询**（账户 1 次 + 订单 1 次 + 订单细节 1 次），仅创建 **2025 个对象**（1000 账户 + 1000 订单 + 25 订单细节）。
  - **代价：前期可提高性能，但当要获取所有数据时，比非延迟加载花费更多。**
- **② `groupBy` 属性**（针对问题 2）：不想推迟加载、希望**第一次请求就加载全部数据**、一次查询完成、**避免 N+1**。

```xml
<resultMap id="ResultAccountInfoNMap" class="com.sjw.demo.ibatis.AccountInfo" groupBy="account.accountId">
    <result property="account.accountId" column="accountId" />
    <result property="orderList" resultMap="Qry.ResultOrderInfoNMap" />
</resultMap>
<resultMap id="ResultOrderInfoNMap" class="com.sjw.demo.ibatis.OrderInfo" groupBy="order.orderId">
    <result property="order.orderId" column="orderId" />
    <result property="orderList" resultMap="Qry.ResultOrderItemNMap" />
</resultMap>
<resultMap id="ResultOrderItemNMap" class="com.sjw.demo.ibatis.OrderItem" >
    <result property="orderId" column="orderId" />
    <result property="orderItem" column="orderItem" />
</resultMap>
<select id="getAccountInfoListN" resultMap="ResultAccountInfoNMap">
    select account.accountId as accountid,
    orders.orderid as orderid,
    orderitem.orderitemid as orderitemid
    from account
    join orders on account.accountId = order.orderId
    join orderitem on orders.ordeId = orderitem.orderId
</select>
```

**`groupBy` 的 4 条要点：**

- **a.** `groupBy` 引用的是**特性名（property），不是列名**。
- **b.** 执行最终 SQL 时通过 `ResultAccountInfoNMap` 映射结果，其中的 `groupBy` 告诉 iBatis：**只有当 `account.accountId` 特性改变时，才需要创建一个新的 `AccountInfo` 实例**。
- **c.** **`groupBy` 的内存消耗仍然和非延迟加载版本一样**——所有记录一次性读入内存，内存消耗大。
- **d.** 之所以写 `account.accountId` 而不是 `accountId`，是因为 `AccountInfo` 的结构是**嵌套内部类**：

```java
public class AccountInfo {
    private Account account;
    private List<Order> orderList = new ArrayList<Order>();
    class Account {
        private String accountId;
        private String accountName;
    }
}
private class OrderInfo {
    private Order order;
    private List<OrderItem> orderList = new ArrayList<OrderItem>();
    class Order {
        String orderId;
        String orderName;
    }
}
private class OrderItem {
    private String orderId;
    private String orderItem;
}
```

> [!warning] 原文笔误标注（SQL 与 Java 两处）
> 1. SQL 中 `join orders on account.accountId = order.orderId` —— 别名是 `orders`，条件里却用 `order.orderId`；且 `orders.ordeId`（原文拼写）应为 `orders.orderId`。**均为原文笔误。**
> 2. Java 代码原文写作 `List<OrderItem> orderList = n new ArrayList<OrderItem>();`（多了一个 `n`）与 `privatae String orderItem;`（`privatae` 拼写错误）。**均为原文笔误，上面已按语义还原。**
> 3. 原文注释中「`cloumn` 属性」应为 `column`。

- **③ 针对问题 2 还可以使用 `RowHandler` 方法**（原文仅提及，未展开代码）。

##### 3.1.6.7 映射继承（`<discriminator>` + `extends`）

```xml
<resultMap id="document" class="com.sjw.demo.ibatis.Document">
    <result property="id" column="doc_id" />
    <result property="title" column="title" />
    <result property="type" column="doc_type" />
    <discriminator column="doc_type" javaType="string">
        <subMap value="book" resultMap="book" />
        <subMap value="newspaper" resultMap="news" />
    </discriminator>
</resultMap>
<resultMap class="com.sjw.demo.ibatis.NewsPaper" id="news" extends="document">
    <result property="description" column="description"/>
</resultMap>
```

- iBatis 用 `<discriminator column javaType>` + `<subMap value resultMap>` 实现按列值分支；
- 用 **`extends="父resultMap"`** 实现结果映射继承。

### 3.2 MyBatis 的 SQL 映射文件

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="xxx">
```

**参数语法对应关系（必须记死）：**

| iBatis | MyBatis |
|---|---|
| `#id#` | `#{id}` |
| `$columnName$` | `${columnName}` |

#### 3.2.1 `<select>` 语句的属性

```xml
<select
  id="selectPerson"
  parameterType="int"
  parameterMap="deprecated"
  resultType="hashmap"
  resultMap="personResultMap"
  flushCache="false"
  useCache="true"
  timeout="10000"
  fetchSize="256"
  statementType="PREPARED"
  resultSetType="FORWARD_ONLY">
```

| # | 属性 | 说明 |
|---|---|---|
| ① | `parameterType` | 传入这条语句的参数类型的**完全限定名或别名**。**同 iBatis 中的 `parameterMap` 和 `parameterClass`** |
| ② | `parameterMap` | **已被废弃**，改用 `parameterType` |
| ③ | `resultType` | 从这条语句中返回的期望类型的类的完全限定名或别名。**同 iBatis 中的 `resultClass`** |
| ④ | `resultMap` | 命名引用外部的 `resultMap`。**同 iBatis 中的 `resultMap`** |
| ⑤ | `flushCache` | 设为 `true` 时，**不论语句什么时候被调用，都会导致缓存被清空**。默认 `false` |
| ⑥ | `useCache` | 设为 `true` 时，**本条语句的结果被缓存**。默认 `true` |
| 七 | `timeout` | 驱动程序等待数据库返回请求结果并抛出异常的**最大等待值**。**默认不设置（驱动自行处理）** |
| ⑧ | `fetchSize` | 暗示驱动程序**每次批量返回的结果行数**。**默认不设置（驱动自行处理）** |
| ⑨ | `statementType` | `STATEMENT`、`PREPARED` 或 `CALLABLE` 之一，让 MyBatis 选择使用 `Statement`、`PreparedStatement` 或 `CallableStatement`。**默认 `PREPARED`** |
| 十 | `resultSetType` | 结果集类型（示例中为 `FORWARD_ONLY`） |

```xml
<select id="selectPerson" parameterType="int" resultType="map">
    SELECT * FROM PERSON WHERE ID = #{id}
</select>
```

> [!warning] 原文笔误标注
> 原文属性编号写为「七 timeout」「十、resultSetType」（混用中文数字），是原文书写不一致，属性本身无误。

#### 3.2.2 insert 与主键

**API：**

```java
Object insert(String id)
Object insert(String id, Object parameter)
```

> `Object` 是 insert 插入数据返回的**主键信息**，**如果没有主键返回 null**。

**SQL 映射文件：**

```xml
<insert id="insertAuthor">
     insert into Account values (#{userId}, #{userName})
</insert>
```

```java
sqlSession.insert("insertTest", account);
sqlSession.commit();
sqlSession.close();
```

**主键两种方式：**

**a. 数据库支持自动生成主键：**

```xml
<insert id="insertAuthor" useGeneratedKey="true", keyProperty="userId">
     insert into Account(USERNAME) values (#{userName})
</insert>
```

> 设置 `useGeneratedKeys="true"`，并把 `keyProperty` 设到目标属性上。**`useGeneratedKeys` 和 `keyProperty` 仅对 `insert`、`update` 有用**。

**b. 数据库不支持自动生成、或 JDBC 驱动不支持自动生成主键：**

```xml
<insert id="insertAuthor">
  <selectKey keyProperty="id" resultType="int" order="BEFORE">
    select CAST(RANDOM()*1000000 as INTEGER) a from SYSIBM.SYSDUMMY1
  </selectKey>

  insert into Author (id, username) values (#{id}, #{username})
</insert>
```

- `<selectKey>` **会首先运行**，`Author` 的 `id` 被设置，然后插入语句被调用。
- `order` 可设为 **`BEFORE`** 或 **`AFTER`**：
  - `BEFORE`：**先选择主键 → 设置 `keyProperty` → 执行插入语句**；
  - `AFTER`：**先执行插入语句 → 然后执行 `selectKey` 元素**——这和 **Oracle** 类似，可以在插入语句中嵌入序列调用。

> [!warning] 原文笔误标注
> 上文示例写的是 `useGeneratedKey="true", keyProperty="userId"`：① MyBatis 实际属性名是 **`useGeneratedKeys`**（复数）；② XML 属性之间**不能用逗号分隔**，必须空格分隔。原文写法**无法被 XML/MyBatis 正确解析**，此处如实标注。

#### 3.2.3 update 与批量更新

```java
SqlSession sqlSession = sqlSessionFactory.openSession(ExecutorType.BATCH, false);
try {
    for (int i=0 ; i<100 ; i++) {
        Account account = new Account();
        account.setUserId(i+"");
        account.setUserName("EEEE");
        sqlSession.insert("insertTest", account);
        // 手动每 10 个一提交，提交后无法回滚
        if (i%10 ==0) {
            sqlSession.commit();
            // 清理缓存，防止溢出
            sqlSession.clearCache();
        }
    }
} catch(Exception ex) {
    sqlSession.rollback();
} finally {
    sqlSession.commit();
    sqlSession.close();
}
```

**MyBatis 内置 `ExecutorType` 三种（重点）：**

| 模式 | 行为 |
|---|---|
| **`SIMPLE`**（默认） | 为**每个语句的执行创建一个新的预处理语句**，**单条提交 SQL** |
| **`BATCH`** | **重复使用已经预处理的语句**，并且**批量执行所有更新语句** |
| `REUSE` | （原文未展开） |

**4 条关键说明：**

- **a.** 默认模式是 **`simple`**（`SIMPLE`）——每条语句新建预处理语句、单条提交；而 **`batch` 模式复用预处理语句并批量执行所有更新语句**。
- **b.** **`Batch` 模式在 Insert 操作时，事务没有提交之前，是没有办法获取到自增 id 的**——某些业务场景下不符合要求。
- **c.** 使用 `Batch` 模式**性能提高**。
- **d.** **在同一事务中，`batch` 模式和 `simple` 模式之间无法转换。**

> [!warning] 易错点
> 批量提交要**定期 `commit()` + `clearCache()`**，否则一级缓存撑爆内存；同时注意 **`commit()` 之后无法回滚**。

#### 3.2.4 调用存储过程

```xml
<resultMap type="java.util.HashMap" id="resultMapMapper">
   <result column="city_key" property="cityKey" javaType="java.lang.Integer" jdbcType="INTEGER"/>
   <result column="province_key" property="provinceKey" javaType="java.lang.Integer" jdbcType="INTEGER"/>
   <result column="city_name" property="cityName" javaType="java.lang.String" jdbcType="VARCHAR"/>
</resultMap>
<select id="testByProc" statementType="CALLABLE" parameterType="java.util.HashMap" resultMap="resultMapMapper">
   <![CDATA[
       {#{d,mode=OUT,jdbcType=INTEGER}=call dbo.yhj_test(
          #{a,mode=IN,jdbcType=INTEGER},
          #{b,mode=IN,jdbcType=INTEGER},
          #{c,mode=OUT,jdbcType=INTEGER}
       )}
   ]]>
</select>
```

```java
Map<String, Object> paramMap = new HashMap<String, Object>();
paramMap.put("a", 2);
paramMap.put("b", 3);
List<City> citys = (List<City>) sqlSession.selectList(getNameSpaceAndMethod("testByProc"), paramMap);
```

**与 iBatis 的 3 点不同：**

| # | 差异 |
|---|---|
| ① | **使用 `<select>` 语句**（而非 iBatis 的 `<procedure>`），但要加 **`statementType="CALLABLE"`** 表示调用存储过程 |
| ② | **必须使用 `<![CDATA[...]]>` 包含** |
| ③ | 对 `select` 也可以**不使用 `resultMap`**，适用于**调用存储过程且没有返回值**的场景 |

#### 3.2.5 高级结果映射

**待改造的原始 SQL（多级 LEFT JOIN）：**

```xml
<select id="selectBlogDetails" resultMap="detailedBlogResultMap">
  select B.*, A.*,P.*,C.*
  from Blog B
       left outer join Author A on B.author_id = A.id
       left outer join Post P on B.id = P.blog_id
       left outer join Comment C on P.id = C.post_id
       left outer join Post_Tag PT on PT.post_id = P.id
       left outer join Tag T on PT.tag_id = T.id
  where B.id = #{id}
</select>
```

**改造后的高级结果映射：**

```xml
<resultMap id="detailedBlogResultMap" type="Blog">
  <constructor>
    <idArg column="blog_id" javaType="int"/>
  </constructor>
  <result property="title" column="blog_title"/>
  <association property="author" javaType="Author">
    <id property="id" column="author_id"/>
    <result property="username" column="author_username"/>
    <result property="password" column="author_password"/>
    <result property="email" column="author_email"/>
    <result property="bio" column="author_bio"/>
    <result property="favouriteSection" column="author_favourite_section"/>
  </association>
  <collection property="posts" ofType="Post">
    <id property="id" column="post_id"/>
    <result property="subject" column="post_subject"/>
    <association property="author" javaType="Author"/>
    <collection property="comments" ofType="Comment">
      <id property="id" column="comment_id"/>
    </collection>
    <collection property="tags" ofType="Tag" >
      <id property="id" column="tag_id"/>
    </collection>
    <discriminator javaType="int" column="draft">
      <case value="1" resultType="DraftPost"/>
    </discriminator>
  </collection>
</resultMap>
```

**元素含义速查：**

| 元素 | 含义 |
|---|---|
| `constructor` | 实例化时**把结果注入构造方法**（`idArg` / `arg`） |
| `association` | **复杂类型关联**（一对一） |
| `collection` | **复杂类型的集合**（一对多） |
| 嵌入结果映射 | 结果映射自身的集，或者参考一个外部结果映射 |
| `discriminator` | **使用结果值来决定使用哪个结果映射** |
| `case` | 基于某些值的结果映射；`case` 本身也是嵌入结果映射，因此**可以包含很多相同的元素，或参照一个外部结果映射** |

**`id` 与 `result` 的共有属性：**

| 属性 | 说明 |
|---|---|
| `property` | 映射到列结果的字段或属性。如果匹配已存在的 JavaBeans 属性就用它；否则 MyBatis 会寻找给定名称的**字段**。**支持点式复杂属性导航**，如 `"username"` 或 `"address.street.number"` |
| `column` | 从数据库中得到的列名 |
| `javaType` | Java 类的完全限定名或类型别名。映射到 JavaBean 时 MyBatis 通常可断定类型；**映射到 `HashMap` 时应明确指定 `javaType` 以保证所需行为** |
| `jdbcType` | JDBC 类型 |
| `typeHandler` | 类型处理器 |

##### 3.2.5.1 `<constructor>`

```xml
<constructor>
   <idArg column="id" javaType="int"/>
   <arg column="username" javaType="String"/>
</constructor>
```

- **`idArg` 和 `arg` 功能一致，`idArg` 只不过可以提高性能**。
- **使用场景**：**JavaBean 不想暴露 bean 的属性（即没有 setter 方法）**。
- **配置时必须保证元素顺序和构造函数参数顺序一致**。
- 其余属性和规则与 `id` / `result` 元素相同。

##### 3.2.5.2 `<association>`（一对一）

```xml
<association property="author" column="blog_author_id" javaType="Author">
  <id property="id" column="author_id"/>
  <result property="username" column="author_username"/>
</association>
```

- 关联元素处理**一对一**关系（如一个博客有一个用户）。
- MyBatis 有**两种加载方式**：

| 方式 | 做法 | 特点 |
|---|---|---|
| **嵌套查询** | 通过执行**另外一个 SQL 映射语句**来返回预期的复杂类型 | 简单，但**大型数据集合表现不好** → **N+1 查询问题** |
| **嵌套结果** | 使用**嵌套结果映射**来处理重复的联合结果的子集 | 一条 JOIN SQL 搞定 |

**嵌套查询（会产生 `[[N+1查询]]`）：**

```xml
<resultMap id="blogResult" type="Blog">
  <association property="author" column="author_id" javaType="Author" select="selectAuthor"/>
</resultMap>

<select id="selectBlog" resultMap="blogResult">
  SELECT * FROM BLOG WHERE ID = #{id}
</select>

<select id="selectAuthor" resultType="Author">
  SELECT * FROM AUTHOR WHERE ID = #{id}
</select>
```

| 属性 | 说明 |
|---|---|
| `column` | 来自数据库的列名，或重命名的列标签。与 `resultSet.getString(columnName)` 的参数字符串相同。**处理复合主键**可用 `column="{prop1=col1,prop2=col2}"` 语法，这会引起 `prop1`、`prop2` 以参数对象形式设置给目标嵌套查询语句 |
| `select` | 另外一个映射语句的 ID，用来加载这个属性映射需要的复杂类型。**在列属性中指定的列的值将被传递给目标 select 语句作为参数** |

> [!warning] N+1 查询问题的精确表述（必背）
> - 你执行了**一个单独的 SQL 语句来获取结果列表**（就是 **「+1」**）；
> - 对返回的**每条记录**，你执行**一个查询语句来加载细节**（就是 **「N」**）；
> - 结果：成百上千条 SQL 被执行。
> - **MyBatis 能延迟加载这样的查询是一个好处**，可以分散这些语句同时运行的消耗；**但如果你加载一个列表后迅速迭代访问嵌套数据，就会调用所有延迟加载，性能和不使用延迟加载一样差。**

**嵌套结果：**

```xml
<select id="selectBlog" resultMap="blogResult">
  select
    B.id            as blog_id,
    B.title         as blog_title,
    B.author_id     as blog_author_id,
    A.id            as author_id,
    A.username      as author_username,
    A.password      as author_password,
    A.email         as author_email,
    A.bio           as author_bio
  from Blog B left outer join Author A on B.author_id = A.id
  where B.id = #{id}
</select>

<resultMap id="blogResult" type="Blog">
  <id property="id" column="blog_id" />
  <result property="title" column="blog_title"/>
  <association property="author" column="blog_author_id" javaType="Author" resultMap="authorResult"/>
</resultMap>

<resultMap id="authorResult" type="Author">
  <id property="id" column="author_id"/>
  <result property="username" column="author_username"/>
  <result property="password" column="author_password"/>
  <result property="email" column="author_email"/>
  <result property="bio" column="author_bio"/>
</resultMap>
```

> [!note] `<id>` 的重要性（性能考点）
> **在嵌套结果映射中 `id` 元素扮演非常重要的角色**，应通常指定**一个或多个可唯一标识结果**的属性。**即使你不指定 MyBatis 仍然可以工作，但会有严重的性能问题。**
> **选择的属性越少越好**（只要能唯一标识结果），**主键就是显而易见的选择**（也可以是联合主键）。
> 上面这种写法的好处是 **`authorResult` 结果映射可以被重用**；**如果不需要重用，可以直接嵌进去**（写成内联 `association`）。

##### 3.2.5.3 `<collection>`（一对多）

- 类似于 `association`，但适用于**一对多**关系。

**集合的嵌套查询：**

```xml
<resultMap id="blogResult" type="Blog">
   <!-- posts 在它的 Bean 中是一个 List<Post> 属性
        ofType：表示 List 中的元素类型 -->
  <collection property="posts" javaType="ArrayList" column="id" ofType="Post" select="selectPostsForBlog"/>
</resultMap>

<select id="selectBlog" resultMap="blogResult">
  SELECT * FROM BLOG WHERE ID = #{id}
</select>

<select id="selectPostsForBlog" resultType="Blog">
  SELECT * FROM POST WHERE BLOG_ID = #{id}
</select>
```

**集合的嵌套结果：**

```xml
<select id="selectBlog" resultMap="blogResult">
  select
  B.id as blog_id,
  B.title as blog_title,
  B.author_id as blog_author_id,
  P.id as post_id,
  P.subject as post_subject,
  P.body as post_body,
  from Blog B
  left outer join Post P on B.id = P.blog_id
  where B.id = #{id}
</select>

<resultMap id="blogResult" type="Blog">
  <id property="id" column="blog_id" />
  <result property="title" column="blog_title"/>
  <collection property="posts" ofType="Post">
    <id property="id" column="post_id"/>
    <result property="subject" column="post_subject"/>
    <result property="body" column="post_body"/>
  </collection>
</resultMap>
```

> [!warning] 两处原文笔误
> 1. 上段 SQL 中 `P.body as post_body,` 后面**多了一个逗号**，紧接着就是 `from` —— 原文笔误，实际会导致 SQL 语法错误。
> 2. 嵌套查询示例中 `selectPostsForBlog` 的 `resultType="Blog"` 应为 `Post`（**原文类型写错**），如实标注。

- **`id` 同样很重要，影响性能**。

##### 3.2.5.4 `<discriminator>`（鉴别器）

- 使用类似 **`switch`**：用**一个结果值**（如 `vehicle_type`）来决定使用包含的哪个 `resultMap`。
- **如果使用了某个 resultMap，则表示父 resultMap 不会扩展到 discriminator 所选择的 result**（即**结果映射只使用 discriminator 中 resultMap 的结果映射**）。
- **如果想和父映射合并，需要加入 `extends` 关键字**：`<resultMap id="carResult" type="Car" extends="vehicleResult">`。

```xml
<resultMap id="vehicleResult" type="Vehicle">
  <id property="id" column="id" />
  <result property="vin" column="vin"/>
  <result property="year" column="year"/>
  <result property="make" column="make"/>
  <result property="model" column="model"/>
  <result property="color" column="color"/>
  <discriminator javaType="int" column="vehicle_type">
    <case value="1" resultMap="carResult"/>
    <case value="2" resultMap="truckResult"/>
    <case value="3" resultMap="vanResult"/>
    <case value="4" resultMap="suvResult"/>
  </discriminator>
</resultMap>

<resultMap id="carResult" type="Car" >
        <result property="doorCount" column="door_count" />
</resultMap>
```

> [!info] 对照记忆
> iBatis 的鉴别器是 `<discriminator column javaType>` + `<subMap value resultMap>`；MyBatis 换成 `<discriminator javaType column>` + `<case value resultMap>`，并**新增 `extends` 实现继承合并**。

---

## 四、Logging（`<<Logging>>`）

> [!tip] 本节定位
> 原文独立一小节讲 MyBatis 的日志。核心就两件事：**日志实现的查找顺序** + **日志粒度怎么配（包 / 类 / 命名空间 / 语句）**。

### 4.1 内置日志工厂与查找顺序

**MyBatis 内置日志工厂支持的日志实现（按查找顺序）：**

1. **SLF4J**
2. Apache Commons Logging
3. Log4j 2
4. Log4j
5. JDK logging

- **具体选择哪个日志实现由 MyBatis 内置日志工厂确定：它会使用最先找到的（按上文列举的顺序查找）**；**如果一个都未找到，日志功能就会被禁用**。
- 不少应用服务器的 classpath 中已包含 **Commons Logging**（如 **Tomcat 和 WebShpere**），MyBatis 会把它作为具体实现。

**想强制指定日志实现，调用 `LogFactory` 的静态方法（必须在调用所有其他 MyBatis 方法之前调用）：**

```java
org.apache.ibatis.logging.LogFactory.useSlf4jLogging();
org.apache.ibatis.logging.LogFactory.useLog4JLogging();
org.apache.ibatis.logging.LogFactory.useJdkLogging();
org.apache.ibatis.logging.LogFactory.useCommonsLogging();
org.apache.ibatis.logging.LogFactory.useStdOutLogging();
```

> [!warning] 易错点
> **只有在相应日志实现存在的前提下，调用对应的方法才有意义，否则 MyBatis 一概忽略**。例如环境中并不存在 Log4J，你却调用了 `useLog4JLogging()`，MyBatis 会忽略这一调用，**代之以默认的查找顺序**查找日志实现。

### 4.2 日志粒度：包 / 类 / 命名空间 / 语句

**MyBatis 可以对 4 个层级记录日志（以 **Log4j** 为例）：**

| 粒度 | 配置示例 | 作用范围 |
|---|---|---|
| **语句级** | `log4j.logger.org.mybatis.example.BlogMapper.selectBlog=TRACE` | 只记录 `selectBlog` 这一条语句 |
| **Mapper 接口级** | `log4j.logger.org.mybatis.example.BlogMapper=TRACE` | 该 Mapper 接口下所有语句 |
| **包级** | `log4j.logger.org.mybatis.example=TRACE` | 该包下**一组** mapper 接口 |
| **命名空间级** | `log4j.logger.org.mybatis.example.BlogMapper=TRACE` | 要记录的是 **mapper 文件而不是 mapper 接口**时，**只要对命名空间增加日志记录功能即可** |

**完整 `log4j.properties` 示例：**

```properties
# Global logging configuration
log4j.rootLogger=ERROR, stdout
# MyBatis logging configuration...
log4j.logger.org.mybatis.example.BlogMapper=TRACE
# Console output...
log4j.appender.stdout=org.apache.log4j.ConsoleAppender
log4j.appender.stdout.layout=org.apache.log4j.PatternLayout
log4j.appender.stdout.layout.ConversionPattern=%5p [%t] - %m%n
```

- 效果：`org.mybatis.example.BlogMapper` 的**详细执行日志**被记录，应用中的其它类**仅记录错误信息**。
- 步骤：① 添加配置文件（如 `log4j.properties`）并增加 jar 包（如 `log4j.jar`）；② 配置 logger。

> [!note] 只想看 SQL、不想看结果数据（实用技巧）
> MyBatis 中 **SQL 语句的日志级别被设为 `DEBUG`（JDK Logging 中为 `FINE`）**，**结果日志的级别为 `TRACE`（JDK Logging 中为 `FINER`）**。
> 因此**只要把日志级别调整为 `DEBUG`，就能只记录执行的 SQL 语句**——适用于某些返回大量数据的查询。

> [!warning] 易错点
> 语句级与命名空间级的配置字符串**写法完全一样**（都是 `包名.Mapper名.语句名`），区别只在于你关注的是接口还是 XML 命名空间。别以为有两种不同的语法。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. iBatis 只完成哪两件事？它与 ORM 的本质区别是什么（中间层是什么）？
> 2. 画出 iBatis 类层级图，并说明 `SqlMapClient`、`SqlMapSession`、`SqlMapExecutorDelegate` 各自的职责。
> 3. `SqlMapSession` 自己创建时要注意什么？iBatis 自己管理事务是怎么实现的？外部管理事务时谁负责生命周期？
> 4. 执行一次 Statement 的 6 个步骤是什么？其中「Java 对象 → ParameterMap」「数据库列名 → ResultMap」哪个是入参方向？
> 5. iBatis 的 4 条优点分别是什么？其中「行处理器 / 获取范围结果」对应哪个 API？
> 6. 参数类型转换链是什么？（ParameterMap → 解析 Java 类型 → `TypeHandler` → `DataExchange` 复制值）
> 7. `<settings>` 在 iBatis 与 MyBatis 中的**写法**有何不同？`lazyLoadingEnabled`、`cacheModelsEnabled`、`enhancementEnabled`、`useStatementNamespaces` 默认值各是多少？
> 8. `maxRequests` / `maxSessions` / `maxTransactions` 现状如何？它们对连接池连接数有影响吗？
> 9. iBatis 延迟加载的经典算例：25,000,000 → 2025，三个数字（1000 / 1000 / 25）分别是什么？
> 10. iBatis `<transactionManager>` 有哪三种 type？JTA（主动）与 EXTERNAL（被动）在 `UserTransaction` 上的区别是什么？
> 11. iBatis 的 `<dataSource type="">` 定义的是数据源还是数据源工厂？`SIMPLE` / `DBCP` / `JNDI` 各是什么？
> 12. MyBatis `<transactionManager>` 的 `JDBC` 与 `MANAGED` 有何区别？`MANAGED` 默认会不会关闭连接？怎么关掉这个行为？
> 13. MyBatis `<dataSource>` 的 `UNPOOLED` / `POOLED` / `JNDI` 分别是什么？引入 `<environments>` 的目的是什么？
> 14. MyBatis 插件可拦截哪 4 个接口？各自可拦截哪些方法？自定义拦截器最重要的是实现哪两个方法？
> 15. `<mapper>` 的 `namespace` 缺失会报什么错？
> 16. iBatis ↔ MyBatis 全局配置的 4 条区别是什么？原文编号缺了哪一个？
> 17. iBatis 与 MyBatis 各自的代码入口怎么写？MyBatis 的 `sqlSession` 必须配合什么模板？
> 18. `queryForObject` 三个重载中，第三个（带 `result`）解决什么问题？返回多行会怎样？
> 19. `queryForMap` 两个重载的 value 有什么不同？（完整 bean vs 某个属性）
> 20. 自动结果映射三种方式是什么？`resultClass` 用 `hashmap` 还是 `list`？都不提供 resultMap/resultClass 会怎样？
> 21. `remapResults="true"` 的代价是什么？
> 22. `<result>` 的 6 个属性分别是什么？`jdbcType` 为什么在 Date 场景必须显式指定？
> 23. 外部参数映射相对内联的 3 条优势？`<parameter>` 的 6 个属性？
> 24. 为什么可为 null 的列必须写 `jdbcType`？（答出 `setNull(index, SqlType)` 与 `Types.OTHER`、Oracle 驱动报错）
> 25. 用 Bean 作参数引用不存在字段会怎样？用 Map 呢？
> 26. `#xxx#` 与 `$xxx$` 的执行过程差异？`$` 在 `LIKE` 场景为什么可用？SQL 注入示例长什么样？
> 27. `#value:DATE#` 这种冒号语法怎么用？
> 28. `insert` 返回什么？没有主键返回什么？`update`/`delete` 返回什么？
> 29. `<selectKey>` 两种取键时机（插入前 / 插入后）各自的优缺点？并发插入时哪种会有「返回另一个线程主键」的问题？
> 30. 批量更新为什么必须等父记录更新完才 `startBatch()`？批处理下 `selectKey` 生成键会怎样？`PreparedStatement` 什么时候复用？
> 31. iBatis 调用存储过程用哪个元素？`mode` 有哪三种？MyBatis 用什么元素 + 什么属性？必须包什么？
> 32. XML 作为参数传递时 `parameterClass` 写什么？用 DOM 时写什么？XML 作为结果时 `resultClass` 写什么？多行返回真的是单个 XML 文档吗？
> 33. N+1 查询问题的精确定义是什么？iBatis 有哪 3 种应对手段？
> 34. `groupBy` 引用的是特性名还是列名？它的内存消耗和哪种方案一样？适用什么场景？
> 35. MyBatis `<select>` 的 10 个属性中，`flushCache` / `useCache` / `statementType` 的默认值分别是什么？`parameterMap` 现状如何？
> 36. MyBatis 主键两种方式怎么写？`order="BEFORE"` 与 `AFTER` 的执行顺序？Oracle 用哪种？
> 37. MyBatis `ExecutorType.SIMPLE` 与 `BATCH` 的行为差异？BATCH 模式下什么时候拿不到自增 id？同一事务能否切换？
> 38. `<constructor>` 什么时候用？`idArg` 和 `arg` 的区别？配置时注意什么？
> 39. `association` 的嵌套查询与嵌套结果两种方式分别怎么配？`<id>` 为什么重要？
> 40. 复合主键怎么传给嵌套查询？（`column="{prop1=col1,prop2=col2}"`）
> 41. `collection` 的 `ofType` 与 `javaType` 分别指什么？
> 42. `discriminator` 用 `extends` 与不用 `extends` 的行为差异？
> 43. MyBatis 日志实现的查找顺序是什么？一个都找不到会怎样？如何在代码里强制指定？
> 44. 只想记录 SQL 不想记录结果数据，日志级别应该调到多少？（SQL=DEBUG/FINE，结果=TRACE/FINER）

## 相关笔记

- [[iBatis]]
- [[MyBatis]]
- **ORM**
- [[JDBC]]
- **PreparedStatement**
- **TypeHandler**
- **延迟加载**
- **N+1查询**
- **SQL注入**
- **数据库连接池**
- **JNDI**
- **JTA**
- **CGLIB**
- **存储过程**
- **SLF4J**
- **Log4j**
