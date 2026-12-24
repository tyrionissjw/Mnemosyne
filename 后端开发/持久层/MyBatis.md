---
title: MyBatis
source: "MyBatis.pdf"
author: ""
tags:
  - 后端开发
  - 持久层
  - MyBatis
  - ORM
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 64988
---

# MyBatis

> [!abstract] 全文主线
> 本资料是 **[[MyBatis]] 3 官方用户指南（中文译本）+ MyBatis-Spring 集成实践** 的合订本，主线只有一句话：**用 XML（或注解）把 SQL 与 Java 对象绑定起来**（这就是 **ORM** 的「半自动」路线），由 **SqlSessionFactory** → **SqlSession** → **Mapper接口** 三级对象驱动执行。
> 全文可拆成五条脉络：
> 1. **核心对象与生命周期**：`SqlSessionFactoryBuilder`（方法作用域）→ `SqlSessionFactory`（应用作用域）→ `SqlSession`（请求/方法作用域，线程不安全）→ `Mapper 实例`（方法作用域）。
> 2. **全局配置（`mybatis-config.xml`）**：`properties` / `settings` / `typeAliases` / `typeHandlers` / `objectFactory` / `plugins` / `environments`（`transactionManager` + `dataSource`）/ `mappers`，且**顺序不可乱**。
> 3. **Mapper XML 映射文件**：8 个顶级元素（cache、cache-ref、resultMap、parameterMap、sql、insert、update、delete、select），重点在 `resultMap`（`id/result`、`constructor`、`association`、`collection`、`discriminator`）与 `#{}`/`${}` 参数语法。
> 4. **缓存体系**：一级缓存（Session 级，默认开启，随 `SqlSession` 生命周期）+ 二级缓存（namespace 级，需显式 `<cache/>`，有 `LRU/FIFO/SOFT/WEAK` 四种回收策略与读写失效规则）。
> 5. **动态 SQL 与 Java API / Spring 集成**：`if` / `choose-when-otherwise` / `trim-where-set` / `foreach`；`SelectBuilder`/`SqlBuilder` 用 Java 拼 SQL；Spring 侧 `SqlSessionTemplate`、`SqlSessionSupport`、`MapperFactoryBean`、`MapperScannerConfigurer`。

> [!tip] 复习建议
> 每章都能回答三个问题再往下走：**① 配置怎么写（XML 原文）② 默认取值是多少 ③ 不这么写会出什么错**。MyBatis 的高频考点集中在「默认值」和「作用域」两处。

## 目录概览

| 部分 | 主题 | 核心考点 |
|---|---|---|
| 第一部分 | 入门：核心对象与生命周期 | `SqlSessionFactory` 构建方式、`SqlSession` 用法、命名空间、四种作用域 |
| 第二部分 | XML 映射配置文件 | 11 个顶层配置项、settings 默认值表、类型处理器表、三种数据源 |
| 第三部分 | SQL 映射的 XML 文件 | select/insert/update/delete 属性、`#{}` 与 `${}`、resultMap 高级映射、缓存 |
| 第四部分 | 动态 SQL | if、choose、trim/where/set、foreach |
| 第五部分 | Java API | 目录结构、`SqlSession` 方法族、`SelectBuilder` / `SqlBuilder` |
| 第六部分 | MyBatis-Spring 集成 | `SqlSessionFactoryBean`、事务配置、`SqlSessionTemplate`、`MapperScannerConfigurer` |

---

## 第一部分 入门：核心对象与生命周期

> [!abstract] 本部分主线
> 每个 MyBatis 应用都以一个 `SqlSessionFactory` 实例为核心；由 `SqlSessionFactoryBuilder` 从 XML 或 `Configuration` 类构建；再由它 `openSession()` 出 `SqlSession` 执行 SQL。**这三类对象的作用域完全不同，弄错就会出线程安全问题或连接泄漏。**

### 1.1 从 XML 中构建 SqlSessionFactory

**核心考点**

1. `SqlSessionFactory` 实例通过 `SqlSessionFactoryBuilder` 获得。
2. `SqlSessionFactoryBuilder` 可以从 **XML 配置文件** 或 **`Configuration` 类的现成实例** 构建 `SqlSessionFactory`。
3. 推荐使用类路径下的资源文件配置，但**任意 `Reader` 实例都可以**（包括由文件路径字符串或 `file://` URL 创建的 Reader）。
4. MyBatis 提供 `Resources` 工具类，简化从类路径或其他位置加载资源。

```java
String resource = "org/mybatis/example/Configuration.xml";
Reader reader = Resources.getResourceAsReader(resource);
SqlSessionFactory sqlMapper = new SqlSessionFactoryBuilder().build(reader);
```

**XML 配置文件（最小可用骨架）** —— 原样保留：

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
  "http://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
	<environments default="development">
		<environment id="development">
			<transactionManager type="JDBC"/>
				<dataSource type="POOLED">
					<property name="driver" value="${driver}"/>
					<property name="url" value="${url}"/>
					<property name="username" value="${username}"/>
					<property name="password" value="${password}"/>
				</dataSource>
		</environment>
	</environments>
	<mappers>
		<mapper resource="org/mybatis/example/BlogMapper.xml"/>
	</mappers>
</configuration>
```

> [!note] 两个关键元素
> - `environment` 元素体 = **事务管理 + 连接池**的环境配置。
> - `mappers` 元素 = 所有 mapper（映射器）的列表；mapper 的 XML 文件里放 **SQL 代码 + 映射定义信息**。

> [!warning] 易错点：DOCTYPE 一行都不能省
> `mybatis-3-config.dtd` 声明缺失会直接导致 XML 解析失败；`configuration` 下的子元素**顺序固定**（见第二部分 2.1），写错顺序也会报错。

### 1.2 不使用 XML 构建 SqlSessionFactory

**核心考点**：MyBatis 提供完整的配置类，覆盖 XML 中所有配置选项，可纯 Java 构建。

```java
DataSource dataSource = BlogDataSourceFactory.getBlogDataSource();
TransactionFactory transactionFactory = new JdbcTransactionFactory();
Environment environment = new Environment("development", transactionFactory, dataSource);
Configuration configuration = new Configuration(environment);
configuration.addMapper(BlogMapper.class);
SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(configuration);
```

> [!note] 关键结论：XML 映射仍不可替代
> 映射类是 Java 类而不是 XML 文件，**但 XML 映射在大多数高级映射（比如嵌套 Join 映射）时仍然需要**。
> 因此：若存在一个与类同名的 XML 配置文件，MyBatis 会**自动查找并加载对等的 XML 文件**（例如 `BlogMapper.class` → 加载类路径下的 `BlogMapper.xml`）。

> [!warning] 一种隐蔽的坑
> 用 `configuration.addMapper(BlogMapper.class)` 时，若同包同名的 `BlogMapper.xml` 存在，会被**自动加载**。如果出现「明明改了 XML 不生效 / 或者注解与 XML 语句 id 冲突」的问题，先检查是否被自动加载的 XML 覆盖（MyBatis 会报 `Mapped Statements collection already contains value for ...` 的重复 id 错误）。

### 1.3 从 SqlSessionFactory 中获取 SqlSession

**方式一：直接执行已映射语句（字符串 id 调用）**

```java
SqlSession session = sqlMapper.openSession();
try {
	Blog blog = (Blog) session.selectOne("org.mybatis.example.BlogMapper.selectBlog", 101);
} finally {
	session.close();
}
```

**方式二（更简洁、推荐）：获取 Mapper 接口**

```java
SqlSession session = sqlSessionFactory.openSession();
try {
	BlogMapper mapper = session.getMapper(BlogMapper.class);
	Blog blog = mapper.selectBlog(101);
} finally {
	session.close();
}
```

| 对比维度 | 字符串 id 调用 | Mapper 接口调用 |
|---|---|---|
| 类型安全 | 否，需要强制类型转换 `(Blog)` | 是，返回值与参数都有编译期类型检查 |
| 是否基于字符串 | 是（易写错、重构不友好） | 否 |
| 接口整洁度 | 无接口 | `BlogMapper` 接口保持简洁 |
| 命名空间依赖 | 必须写完全限定名 | 由接口全限定名隐含 |

> [!warning] `SqlSession` 必须关闭
> 两种写法都必须用 `try/finally` 保证 `session.close()`。不关闭 = 连接不归还池，`POOLED` 数据源下会很快耗尽连接。

### 1.4 探究已映射的 SQL 语句

#### 1.4.1 基于 XML 的映射语句示例

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
  "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="org.mybatis.example.BlogMapper">
	<select id="selectBlog" parameterType="int" resultType="Blog">
	select * from Blog where id = #{id}
	</select>
</mapper>
```

要点拆解：

1. 在命名空间 `org.mybatis.example.BlogMapper` 中定义了名为 `selectBlog` 的映射语句，可用完全限定名 `org.mybatis.example.BlogMapper.selectBlog` 调用。
2. 用完全限定名调用，与调用 Java 对象的方式相似 —— **这是有意为之**：该命名方式可以直接映射到同命名空间下的 Mapper 接口，即 `BlogMapper mapper = session.getMapper(BlogMapper.class)`。
3. **命名空间是必须的**，其目的就是用更长的完全限定名来**隔离语句**；命名空间使得**接口绑定**成为可能。

> [!note] 命名解析规则（适用于语句、结果映射、缓存等所有命名配置元素）
> 1. **先查完全限定名**（如 `com.mypackage.MyMapper.selectAllThings`），找到就用。
> 2. **再用短名称**（如 `selectAllThings`）引用；但如果存在两个及以上同名短名称（如 `com.foo.selectAllThings` 与 `com.bar.selectAllThings`），会报错说短名称**含糊（ambiguous）**，此时必须使用完全限定名。

> [!warning] 原文笔误标注
> 原文在讲解命名空间时，前文用 `org.mybatis.example.BlogMapper`，举例时写成 `"com.mybatis.example.BlogMapper"`，**两者前缀不一致（org vs com）**。按 XML 示例的 `namespace="org.mybatis.example.BlogMapper"` 为准，此处为原文笔误。

#### 1.4.2 使用 Java 注解替代 XML

```java
package org.mybatis.example;
public interface BlogMapper {
	@Select("SELECT * FROM blog WHERE id = #{id}")
	Blog selectBlog(int id);
}
```

> [!warning] 注解的适用边界
> **Java 注解对于复杂语句来说就会混乱，应该限制使用。**复杂 SQL（动态 SQL、嵌套结果映射）请用 XML，不要用 `@Select` 拼字符串。

#### 1.4.3 命名空间的作用小结

| 作用 | 说明 |
|---|---|
| 隔离语句 | 不同 namespace 下可存在同名 id |
| 支持接口绑定 | namespace = Mapper 接口全限定名，`getMapper()` 才能工作 |
| 支撑二级缓存 | 二级缓存以 **namespace** 为单位（见 3.10） |

### 1.5 范围（Scope）和生命周期

> [!abstract] 本节是全篇最高频考点
> 四类对象的作用域**逐一不同**，是面试与线上事故的主要来源。

#### 1.5.1 SqlSessionFactoryBuilder

- 这个类**可以被实例化、使用和丢弃**。
- 一旦创建了 `SqlSessionFactory`，这个类就**不需要存在了**。
- 最佳范围是**方法范围（本地方法变量）**。
- 可以重用来创建多个 `SqlSessionFactory` 实例，但**最好的方式是不要保持它一直存在**（否则会占着 XML 解析资源）。

#### 1.5.2 SqlSessionFactory

- 一旦被创建，**应该在整个应用执行期间都存在**，没有理由丢弃或重建。
- 最佳实践：**应用运行期间不要重复创建多次**。
- 最佳范围是**应用范围**。
- 实现方式：最简单是单例模式或静态单例模式；但**这两种都不被认为是最佳实践**，可以考虑**依赖注入容器**（Spring 即如此：单例 `SqlSessionFactoryBean`）。

#### 1.5.3 SqlSession

- **每个线程都应该有它自己的 `SqlSession` 实例**。
- `SqlSession` 实例**不能被共享，也是线程不安全的**。
- 最佳范围是**请求或方法范围**。
- 绝对不能把 `SqlSession` 引用放在类的**静态字段甚至实例字段**中。
- 也绝不能放在任何类型的**管理范围**中，比如 Servlet 架构中的 `HttpSession`。
- 基于收到的 HTTP 请求打开一个 `SqlSession`，返回响应后**关闭 Session 很重要**，应确保使用 `finally` 块关闭。

#### 1.5.4 Mapper 实例

- 映射器是**绑定映射语句的接口**，实例从 `SqlSession` 中获得（`session.getMapper(...)`）。
- 当被请求时，任意映射器实例的**最宽范围和 `SqlSession` 相同**。
- 映射器实例的最佳范围是**方法范围**。
- 它们**不需要明确地关闭**；在请求对象中保留它们也不是什么问题。

| 对象 | 最佳作用域 | 线程安全 | 是否需要关闭 |
|---|---|---|---|
| `SqlSessionFactoryBuilder` | 方法（局部变量） | 用后即弃 | 否 |
| `SqlSessionFactory` | 应用（单例） | 是 | 否（随应用） |
| `SqlSession` | 请求 / 方法 | **否，线程不安全** | **是（finally）** |
| `Mapper 实例` | 方法 | 否（跟随 SqlSession） | 否（不必显式关闭） |

> [!warning] 一句话记忆
> `SqlSessionFactory` 一个应用一个；`SqlSession` 一个请求一个、用完必关；`Mapper` 一个方法一个、不用关。

> [!question] 自测
> 1. 能否默写出从 XML 构建 `SqlSessionFactory` 的三行 Java 代码？
> 2. `configuration.addMapper(BlogMapper.class)` 之后 MyBatis 还会做什么？
> 3. 把 `SqlSession` 放进 Servlet 的 `HttpSession` 里会怎样？正确做法是什么？

---

## 第二部分 XML 映射配置文件

> [!abstract] 本部分主线
> `mybatis-config.xml` 包含影响 MyBatis 行为的全部设置与属性。**顶层元素有固定顺序**，且 `settings` 里每一个设置项都有明确默认值 —— 默认值就是考点。

### 2.1 配置文件的高层级结构（原编号 1）

MyBatis 的 XML 配置文件包含了影响 MyBatis 行为的设置和属性信息。XML 文档的**高层级结构如下（顺序即文档顺序）**：

```
configuration 配置：
	properties      属性
	settings        设置
	typeAliases     类型命名
	typeHandlers    类型处理器
	objectFactory   对象工厂
	plugins         插件
	environments    环境
		environment         环境变量
			transactionManager  事务管理器
			dataSource          数据源
	mappers         映射器
```

> [!warning] 顺序是硬约束
> 上表不只是「罗列」，而是 **DTD 规定的书写顺序**。把 `typeAliases` 写在 `settings` 前面会直接抛 `SAXParseException`。

### 2.2 properties 属性（原编号 2）

**核心考点**

1. `properties` 是**外部化的、可替代的属性**，可配置在典型的 Java 属性配置文件中，也可以通过 `properties` 元素的子元素传递。
2. 属性在整个配置文件中通过 `${xxx}` 使用，实现**动态配置**。

```xml
<properties resource="org/mybatis/example/config.properties">
	<property name="username" value="dev_user"/>
	<property name="password" value="F2Fa3!33TYyg"/>
</properties>
```

```xml
<dataSource type="POOLED">
	<property name="driver" value="${driver}"/>
	<property name="url" value="${url}"/>
	<property name="username" value="${username}"/>
	<property name="password" value="${password}"/>
</dataSource>
```

上例中：`username` / `password` 由 `properties` 元素体内设置的值替换；`driver` / `url` 从 `config.properties` 文件的值替换。

**属性也可以作为方法参数传递**：

```java
SqlSessionFactory factory = sqlSessionFactoryBuilder.build(reader, props);
SqlSessionFactory factory = sqlSessionFactoryBuilder.build(reader, environment, props);
```

> [!note] 属性加载优先级（后加载覆盖先加载）
> 1. **首先**：在 `properties` 元素体内指定的属性（`<property>` 子元素）被读取。
> 2. **其次**：从类路径资源或 `properties` 元素的 `url` 属性加载的属性被读取，**覆盖已存在的同名属性**。
> 3. **最后**：作为**方法参数**传递的属性被读取，**覆盖任一已存在的同名属性**。

> [!warning] 反直觉结论
> 优先级是 **方法参数 > 资源/url 文件 > 元素体内联**。很多人以为写在 XML 里的 `<property>` 优先级最高，实际它**最低**、会被外部文件和方法参数覆盖。

### 2.3 Settings 设置（原编号 3）

> [!note] 核心考点：完整 settings 表 + 默认值（原样保留）

| 设置参数 | 描述 | 有效值 | 默认值 |
|---|---|---|---|
| `cacheEnabled` | 这个配置使全局的映射器启用或禁用缓存 | `true \| false` | `true` |
| `lazyLoadingEnabled` | 全局启用或禁用延迟加载。当禁用时，所有关联对象都会即时加载 | `true \| false` | `true` |
| `aggressiveLazyLoading` | 设置关联对象加载的形态，此处为按需加载字段（加载字段由 SQL 指定），不会加载关联表的所有字段，以提高性能 | `true \| false` | `true` |
| `multipleResultSetsEnabled` | 允许或不允许多种结果集从一个单独的语句中返回（需要适合的驱动） | `true \| false` | `true` |
| `useColumnLabel` | 使用列标签代替列名。不同的驱动在这方面表现不同，参考驱动文档或充分测试两种方法来决定所使用的驱动 | `true \| false` | `true` |
| `useGeneratedKeys` | 允许 JDBC 支持生成的键。需要适合的驱动。如果设置为 `true`，则这个设置强制生成的键被使用 | `true \| false` | `true` |
| `autoMappingBehavior` | 指定 MyBatis 如何自动映射列到字段/属性。`PARTIAL` 只会自动映射简单的、没有嵌套的结果；`FULL` 会自动映射任意复杂的结果（嵌套的或其他情况） | `NONE\|PARTIAL\|FULL` | `PARTIAL` |
| `defaultExecutorType` | 配置默认的执行器。`SIMPLE` 执行器没有什么特别之处；`REUSE` 执行器重用预处理语句；`BATCH` 执行器重用语句和批量更新 | `SIMPLE\|REUSE\|BATCH` | `SIMPLE` |
| `defaultStatementTimeout` | 设置超时时间，它决定驱动等待一个数据库响应的时间 | `integer` | `null` |

```xml
<settings>
	<setting name="cacheEnabled" value="true"/>
	<setting name="lazyLoadingEnabled" value="true"/>
	<setting name="defaultExecutorType" value="SIMPLE"/>
	<setting name="defaultStatementTimeout" value="25000"/>
</settings>
```

**三种 Executor 对比**

| Executor | 行为 | 适用场景 |
|---|---|---|
| `SIMPLE` | 每执行一次语句创建新的 `PreparedStatement` | 默认，通用 |
| `REUSE` | **重用预处理语句**（`PreparedStatement` 缓存复用） | 高频单条 SQL |
| `BATCH` | **重用语句 + 批量更新** | 大批量 insert/update |

**autoMappingBehavior 三档**

| 取值 | 行为 |
|---|---|
| `NONE` | 关闭自动映射，只映射手工指定的字段 |
| `PARTIAL`（默认） | 只自动映射**简单的、没有嵌套**的结果 |
| `FULL` | 自动映射**任意复杂**结果（含嵌套），即使 resultMap 未显式声明 |

> [!warning] 易错点
> - `defaultStatementTimeout` 默认值是 **`null`（不设置，交给驱动自行处理）**，不是 0。示例里给的 `25000` 只是示例值。
> - `aggressiveLazyLoading` 在 MyBatis 3 早期默认 `true`，该选项在 **3.4.1 之后已被废弃**（被 `lazyLoadTriggerMethods` 等取代）——本资料基于 3.0.x，与新版行为有差异，复习时注意版本。

> [!info] 建议复习原表：settings 设置项对照表
> 该表把「配置项 → 含义 → 可选值 → 默认值」四列对齐；核心结论是**除 `defaultStatementTimeout`（默认 `null`）和 `defaultExecutorType`（默认 `SIMPLE`）外，其余布尔型设置默认几乎全为 `true`**，即 MyBatis 默认开启缓存、延迟加载与自动生成键。

### 2.4 typeAliases 类型别名（原编号 4）

**核心考点**

1. 类型别名是为 Java 类型命名一个**短的名字**。
2. 它**只和 XML 配置有关**，用途仅是减少类完全限定名的冗余。

```xml
<typeAliases>
	<typeAlias alias="Author" type="domain.blog.Author"/>
	<typeAlias alias="Blog" type="domain.blog.Blog"/>
	<typeAlias alias="Comment" type="domain.blog.Comment"/>
	<typeAlias alias="Post" type="domain.blog.Post"/>
	<typeAlias alias="Section" type="domain.blog.Section"/>
	<typeAlias alias="Tag" type="domain.blog.Tag"/>
</typeAliases>
```

> [!note] 内建类型别名（原样保留，注意原生类型的特殊处理）
> 对于普通的 Java 类型，有许多内建的类型别名，**它们都是大小写不敏感的**；由于重载的名字，**要注意原生类型的特殊处理**：

| 别名 | 映射的类型 |
|---|---|
| `_byte` | `byte` |
| `_long` | `long` |
| `_int` | `int` |
| `string` | `String` |
| `byte` | `Byte` |
| `int` | `Integer` |
| `boolean` | `Boolean` |
| `bigdecimal` | `BigDecimal` |
| `object` | `Object` |
| `map` | `Map` |
| `hashmap` | `HashMap` |
| `list` | `List` |
| `arraylist` | `ArrayList` |
| `collection` | `Collection` |
| `iterator` | `Iterator` |

> [!warning] 原生类型加下划线
> `int` = `Integer`（包装类），`_int` = `int`（原生类型）。原文表格中省略了 `_double`、`_float`、`_boolean` 等（以 `...` 表示），此处**原文缺失**，实际 MyBatis 内建别名中确实存在 `_double`/`_float`/`_boolean`/`_short` 等，与本资料表格不冲突。

### 2.5 typeHandlers 类型处理器（原编号 5）

**核心考点**

- 无论是 MyBatis 在**预处理语句中设置一个参数**，还是**从结果集中取出一个值**，**类型处理器**都被用来将获取的值以合适的方式转换成 Java 类型。

#### 2.5.1 内建类型处理器对照表（原样保留）

| 类型处理器 | Java 类型 | JDBC 类型 |
|---|---|---|
| `BooleanTypeHandler` | `Boolean`，`boolean` | 任何兼容的布尔值 |
| `ByteTypeHandler` | `Byte`，`byte` | 任何兼容的数字或字节类型 |
| `ShortTypeHandler` | `Short`，`short` | 任何兼容的数字或短整型 |
| `IntegerTypeHandler` | `Integer`，`int` | 任何兼容的数字和整型 |
| `LongTypeHandler` | `Long`，`long` | 任何兼容的数字或长整型 |
| `FloatTypeHandler` | `Float`，`float` | 任何兼容的数字或单精度浮点型 |
| `DoubleTypeHandler` | `Double`，`double` | 任何兼容的数字或双精度浮点型 |
| `BigDecimalTypeHandler` | `BigDecimal` | 任何兼容的数字或十进制小数类型 |
| `StringTypeHandler` | `String` | `CHAR` 和 `VARCHAR` 类型 |
| `ClobTypeHandler` | `String` | `CLOB` 和 `LONGVARCHAR` 类型 |
| `NStringTypeHandler` | `String` | `NVARCHAR` 和 `NCHAR` 类型 |
| `NClobTypeHandler` | `String` | `NCLOB` 类型 |
| `ByteArrayTypeHandler` | `byte[]` | 任何兼容的字节流类型 |
| `BlobTypeHandler` | `byte[]` | `BLOB` 和 `LONGVARBINARY` 类型 |
| `DateTypeHandler` | `Date(java.util)` | `TIMESTAMP` 类型 |
| `DateOnlyTypeHandler` | `Date(java.util)` | `DATE` 类型 |
| `TimeOnlyTypeHandler` | `Date(java.util)` | `TIME` 类型 |
| `SqlTimestampTypeHandler` | `Timestamp(java.sql)` | `TIMESTAMP` 类型 |
| `SqlDateTypeHandler` | `Date(java.sql)` | `DATE` 类型 |
| `SqlTimeTypeHandler` | `Time(java.sql)` | `TIME` 类型 |
| `ObjectTypeHandler` | `Any` | 其他或未指定类型 |
| `EnumTypeHandler` | `Enumeration` 类型 | `VARCHAR` —— 任何兼容的字符串类型，作为**代码存储**（而不是索引） |

> [!note] 三个 Date 相关处理器的分工
> 同样是 `java.util.Date`，落到不同 JDBC 类型要选不同处理器：`TIMESTAMP` → `DateTypeHandler`，`DATE` → `DateOnlyTypeHandler`，`TIME` → `TimeOnlyTypeHandler`。**日期精度丢失问题**多半是这里选错。

#### 2.5.2 自定义类型处理器

**步骤**：重写类型处理器或创建自己的类型处理器来处理**不支持的或非标准的类型** → 实现 `TypeHandler` 接口 → 映射新的类型处理器类到 Java 类型，以及可选的一个 JDBC 类型。

```java
public class ExampleTypeHandler implements TypeHandler {
	public void setParameter(PreparedStatement ps, int i, Object parameter, JdbcType jdbcType) throws Exception {
		ps.setString(i, (String)parameter);
	}

	public Object getResult(ResultSet rs, String columnName) {
		return rs.getString(columnName);
	}

	public Object getResult(CallableStatement cs, int columnIndex) {
		return cs.getString(columnIndex);
	}
}
```

```xml
<typeHandlers>
	<typeHandler javaType="String" jdbcType="VARCHAR" handler="org.mybatis.example.ExampleTypeHander" />
</typeHandlers>
```

> [!warning] 两个坑
> 1. **MyBatis 不会审视数据库元信息来决定使用哪种类型**。所以你必须在参数和结果映射中**指定那是 VARCHAR 类型的字段**，才能绑定到正确的类型处理器上。
> 2. 上述自定义处理器会**覆盖**已存在的、处理 Java `String` 属性与 `VARCHAR` 参数及结果的类型处理器。
> 3. 原文 XML 中 handler 类名写作 `ExampleTypeHander`，而 Java 类定义写作 `ExampleTypeHandler` —— **原文此处拼写不一致（Handler 拼成 Hander），按 Java 代码为准**。

### 2.6 objectFactory 对象工厂（原编号 6）

**核心考点**

1. MyBatis 有一个默认的创建类的对象，叫 `DefaultObjectFactory`，负责**创建对象实体类**。
2. 从外部看，它的主要作用是**根据一个类的类型得到该类的一个实体对象**。
3. `DefaultObjectFactory` 做的事情非常少 —— **仅仅是创建并初始化一个类的实例**；你可以封装更多复杂逻辑，从而形成工厂的核心能力。

```java
public class ExampleObjectFactory extends DefaultObjectFactory {
	public Object create(Class type) {
		return super.create(type);
	}
	public Object create(Class type,List<Class> constructorArgTypes, List<Object> constructorArgs) {
		return super.create(type, constructorArgTypes, constructorArgs);
	}
	public void setProperties(Properties properties) {
		super.setProperties(properties);
	}
}
```

```xml
<!-- MapperConfig.xml -->
<objectFactory type="org.mybatis.example.ExampleObjectFactory">
	<property name="someProperty" value="100"/>
</objectFactory>
```

| 方法 | 作用 |
|---|---|
| `create(Class type)` | 无参构造创建实例 |
| `create(Class type, List<Class> constructorArgTypes, List<Object> constructorArgs)` | **带构造参数**创建实例（支撑 `resultMap` 的 `constructor` 元素，见 3.9.2） |
| `setProperties(Properties)` | 接收 XML 中配置的 `<property>` |

### 2.7 plugins 插件（原编号 7）

> [!abstract] 本节主线
> MyBatis 允许在某一点**拦截已映射语句执行的调用**（即 **插件机制**，底层是 JDK 动态代理 + 责任链）。

**核心考点**

1. 默认情况下，MyBatis 允许使用插件来拦截方法调用。
2. **可拦截的方法类型（四大对象 + 各自方法）**：

| 可拦截对象 | 可拦截方法 |
|---|---|
| `Executor` | `update`, `query`, `flushStatements`, `commit`, `rollback`, `getTransaction`, `close`, `isClosed` |
| `ParameterHandler` | `getParameterObject`, `setParameters` |
| `ResultSetHandler` | `handleResultSets`, `handleOutputParameters` |
| `StatementHandler` | `prepare`, `parameterize`, `batch`, `update`, `query` |

**实现步骤**：实现 `Interceptor` 接口 → 用 `@Intercepts` + `@Signature` 确定要拦截的指定签名。

```java
@Intercepts({@Signature(type=Executor.class, method="update", args={MappedStatement.class, Object.class})})
public class ExamplePlugin implements Interceptor {
	// 拦截后要执行的方法
	public Object intercept(Invocation invocation) throws Throwable {
		return invocation.proceed();
	}

	// 拦截器对应的封装原始对象的方法
	public Object plugin(Object target) {
		return Plugin.wrap(target, this);
	}

	// 设置注册拦截器时设定的属性
	public void setPorperties(Properties properties) {
		properties.getProperty("someProperty");
	}
}
```

```xml
<plugins>
	<plugin interceptor="org.mybatis.example.ExamplePlugin">
		<property name="someProperty" value="100"/>
	</plugin>
</plugins>
```

上面的插件将会拦截在 `Executor` 实例中**所有的 `update` 方法调用**。

> [!note] Interceptor 三方法职责
> - `intercept(Invocation)`：**真正执行拦截逻辑**；必须调用 `invocation.proceed()` 放行，否则语句不会被执行。
> - `plugin(Object target)`：返回 `Plugin.wrap(target, this)`，**生成代理对象**；只有签名匹配才代理。
> - `setProperties(Properties)`：接收 XML 中 `<property>` 配置。

> [!warning] 原文笔误标注
> 示例代码中方法名拼写为 `setPorperties`，**正确应为 `setProperties`**（`Interceptor` 接口定义的方法名）。照抄会编译失败。

> [!question] 自测
> 写出四大可拦截对象及其方法列表；并说明 `invocation.proceed()` 漏写会发生什么。

### 2.8 environments 环境（原编号 8）

**核心考点**

1. MyBatis 可以配置**多种环境**，帮助把 SQL 映射应用于多种数据库（开发 / 测试 / 生产，或多个生产库共享相同 schema）。
2. **可以配置多种环境，但只能为每个 `SqlSessionFactory` 实例选择一个**。
3. 想连接两个数据库 → **必须创建两个 `SqlSessionFactory` 实例**，每个数据库对应一个。

**指定环境的方法签名**：

```java
SqlSessionFactory factory = sqlSessionFactoryBuilder.build(reader, environment);
SqlSessionFactory factory = sqlSessionFactoryBuilder.build(reader, environment, properties);
```

**忽略环境**时，加载 `environments` 元素 `default` 属性指定的默认环境：

```java
SqlSessionFactory factory = sqlSessionFactoryBuilder.build(reader);
SqlSessionFactory factory = sqlSessionFactoryBuilder.build(reader, properties);
```

> [!warning] 常见误解
> 「一个应用配多个 `<environment>`」≠「运行时动态切换数据库」。运行时切换需要**多个 `SqlSessionFactory`**（或在 Spring 中使用 `AbstractRoutingDataSource` 之类的路由方案，本资料未涉及）。

### 2.9 transactionManager 事务管理器（原编号 9）

> [!tip] 定位
> [[事务]]范围由这里决定；与 5.3 节 Spring 侧的事务管理是同一条线的两端。

**两种内建事务管理器类型（`type="[JDBC|MANAGED]"`）**：

| 类型 | 行为 | 适用场景 |
|---|---|---|
| `JDBC` | 直接简单使用 JDBC 的**提交和回滚设置**，依赖从数据源得到的连接来管理事务范围 | 独立应用、自己管理事务 |
| `MANAGED` | **几乎什么都不做**，从来不提交或回滚一个连接，让容器（Spring / JEE 应用服务器）管理事务的整个生命周期 | 容器托管 |

```xml
<transactionManager type="MANAGED">
	<property name="closeConnection" value="false"/>
</transactionManager>
```

> [!warning] `MANAGED` 默认会关闭连接
> `MANAGED` **默认情况下会关闭连接**。然而一些容器并不希望这样，因此如果你不需要从连接中停止它，将 `closeConnection` 属性设置为 `false`。

**自定义事务**：实现 `TransactionFactory` 接口，把你的类的完全限定名或类型别名放进 `type` 属性。

```java
public interface TransactionFactory {
	void setProperties(Properties props);
	Transaction newTransaction(Connection conn, boolean autoCommit);
}
```

```java
public interface Transaction {
	Connection getConnection();
	void commit() throws SQLException;
	void rollback() throws SQLException;
	void close() throws SQLException;
}
```

- 任何在 XML 中配置的属性，在实例化之后将会被传递给 `setProperties()` 方法。
- 你的实现类需要创建一个 `Transaction` 接口的实现。

> [!info] 注意
> 原文把接口名写作 `TransacFactory`（少一个 `t`），标准接口名为 `TransactionFactory`，此处为原文笔误。

### 2.10 dataSource 数据源（原编号 10）

**数据源** `dataSource` 元素使用**基本的 JDBC 数据源接口**来配置 JDBC 连接对象的资源。**三种内建**连接池**/数据源类型**（通过 `type` 属性指定）：

| 类型 | 一句话 | 典型用途 |
|---|---|---|
| `UNPOOLED` | 每次请求时**简单打开和关闭连接** | 简单应用；不需要及时可用连接 |
| `POOLED` | JDBC 连接对象的**连接池**实现，避免新建连接时的初始连接和认证时间 | 生产常用 |
| `JNDI` | 为了使用 Spring / 应用服务器这类容器，容器集中或外部配置数据源，放置一个 **JNDI 上下文的引用** | 容器托管 |

#### 2.10.1 UNPOOLED

仅配置以下属性：`driver`、`url`、`username`、`password`、`defaultTransactionIsolationLevel`（默认的连接事务隔离级别）。

> [!note] 驱动属性透传
> 作为可选项，可以传递数据库驱动的属性；属性前缀以 **`driver.`** 开头，例如 `driver.encoding=UTF8`。这会通过 `DriverManager.getConnection(url, driverProperties)` 把 `encoding=UTF8` 传给数据库驱动。

#### 2.10.2 POOLED

除 UNPOOLED 的 5 个属性外，还有：

| 属性 | 含义 | 默认值 |
|---|---|---|
| `poolMaximumActiveConnections` | 任意时间存在的**活动（正在使用）**连接的数量 | `10` |
| `poolMaximumIdleConnections` | 任意时间存在的**空闲**连接数 | 原文未给出 |
| `poolMaximumCheckoutTime` | 在被强制返回之前，池中连接被检查的时间 | `20000` 毫秒（20 秒） |
| `poolTimeToWait` | 给连接池打印日志状态、并重新尝试获得连接的机会（避免连接池没配置时静默失败） | `20000` 毫秒（20 秒） |
| `poolPingQuery` | 发送到数据库的**侦测查询**，验证连接是否正常 | `NO PING QUERY SET`（会引起许多数据库驱动连接由错误信息导致失败） |
| `poolPingEnabled` | 开启或禁用侦测查询；开启时必须用合法的（最好很快的）SQL 设置 `poolPingQuery` | `false` |
| `poolPingConnectionsNotUsedFor` | 配置 `poolPingQuery` 多久被用一次，可设为匹配标准数据库连接超时时间来避免不必要的侦测 | `0`（所有连接每一时刻都被侦测，仅当 `poolPingEnabled=true` 时适用） |

> [!warning] 默认值记忆点
> - 最大活动连接 **10**
> - 取出超时 / 等待时间都是 **20000 ms（20 秒）**
> - `poolPingEnabled` 默认 **false**，即**默认不做连接有效性侦测**；生产环境建议开启并配 `poolPingQuery`（如 `SELECT 1`）。
> - `poolMaximumIdleConnections` 原文表格**未给出默认值**，此处如实标注原文缺失（MyBatis 实际默认同 `poolMaximumActiveConnections` 相关，本资料未载）。

#### 2.10.3 JNDI

只需要两个属性：

| 属性 | 含义 |
|---|---|
| `initial_context` | 可选，用来从初始上下文中寻找环境；**如果被忽略**，那么 `data_source` 属性将会直接以 `InitialContext` 为背景再次寻找 |
| `data_source` | 引用数据源实例位置的**上下文路径**；以 `initial_context` 查询返回的环境为背景查找，若 `initial_context` 无返回结果则直接以初始上下文为背景查找 |

- 与其他数据源配置相似，也可以通过名为 **`env.`** 的前缀直接向初始上下文发送属性，比如 `env.encoding=UTF8`。

### 2.11 mappers 映射器（原编号 11）

**核心考点**：必须告诉 MyBatis 到哪里去找映射语句。Java 没有提供很好的自动发现方法，所以最佳方式是**显式告知**。

```xml
<mappers>
	<!-- 基于类路径的 -->
	<mapper resource="org/mybatis/builder/AuthorMapper.xml"/>
	<!-- 基于url的 -->
	<mapper url="file:///var/sqlmaps/AuthorMapper.xml"/>
</mappers>
```

| 引用方式 | 写法 | 说明 |
|---|---|---|
| 类路径资源 | `<mapper resource="..."/>` | 相对类路径的资源引用，**最常用的方式** |
| URL | `<mapper url="file:///..."/>` | 完全限定名，包括 `file:///` URL |
| 字符表示 | 原文提及「或者字符表示」 | 原文仅提及，未给出具体写法（对应 `<mapper class="..."/>` 的形式，本资料未载） |

> [!question] 自测（第二部分）
> 1. `properties` 三种来源的覆盖顺序？
> 2. `defaultExecutorType`、`autoMappingBehavior`、`defaultStatementTimeout` 的默认值各是什么？
> 3. `int` 与 `_int` 别名分别映射到什么？
> 4. 四大可拦截对象与 `Executor` 的全部可拦截方法？
> 5. `POOLED` 的 `poolMaximumActiveConnections` 与 `poolPingEnabled` 默认值？

---

## 第三部分 SQL 映射的 XML 文件

> [!abstract] 本部分主线
> Mapper XML 是 MyBatis 的「正文」：**SQL 写在这里，参数绑定写在这里，结果映射也写在这里**。两条主线：
> ① **入参**：`parameterType` + `#{}`（预编译，安全）vs `${}`（字符串替换，有注入风险）；
> ② **出参**：`resultType`（自动映射）vs `resultMap`（手工/高级映射，支持 `constructor` / `association` / `collection` / `discriminator`）。
> 缓存（一级/二级）与 **动态SQL** 也都挂在这一层。

### 3.1 顶级元素与定义顺序（原编号 1）

SQL 映射文件只有很少的几个顶级元素，**以下是它们应该被定义的顺序**：

| 顺序 | 元素 | 用途 |
|---|---|---|
| 1 | `cache` | 配置给定命名空间的缓存 |
| 2 | `cache-ref` | 从其他命名空间引用缓存配置 |
| 3 | `resultMap` | 描述如何从数据库结果集中加载你的对象（**最强大最重要的元素**） |
| 4 | `parameterMap` | **已经被废弃了！**老式风格的参数映射。**内联参数是首选** |
| 5 | `sql` | 可以重用的 SQL 块，也可以被其他语句引用 |
| 6 | `insert` | 映射插入语句 |
| 7 | `update` | 映射更新语句 |
| 8 | `delete` | 映射删除语句 |
| 9 | `select` | 映射查询语句 |

> [!warning] `parameterMap` 已废弃
> 看到 `parameterMap="deprecated"` 这样的写法就是历史遗留，**一律用内联参数 `#{xxx}` 代替**。

### 3.2 select（原编号 2）

**最简单的形式**：

```xml
<select id="selectPerson" parameterType="int" resultType="hashmap">
	SELECT * FROM PERSON WHERE ID = #{id}
</select>
```

- 这个语句被称作 `selectPerson`，使用一个 `int`（或 `Integer`）类型的参数，返回一个 `HashMap` 类型的对象，**其中的键是列名，值是列对应的值**。
- `#{id}` 告诉 MyBatis **创建一个预处理语句参数**，参数在 SQL 中会由一个 `?` 来标识。

**select 元素的完整属性**：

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

| 属性 | 含义 | 默认值 / 取值 |
|---|---|---|
| `id` | 在命名空间中**唯一**的标识符，可被用来引用这条语句 | 必填 |
| `parameterType` | 传入这条语句的参数类的**完全限定名或别名** | 可选 |
| `parameterMap` | **已废弃** | — |
| `resultType` | MyBatis 会把 Map 里的键值对取出，赋给 `resultType` 指定对象的对应属性 | 与 `resultMap` 二选一 |
| `resultMap` | 使用外部定义的 `resultMap`（在 select 之前定义） | 与 `resultType` 二选一 |
| `flushCache` | 设为 `true`，不论语句什么时候被调用，都会导致**缓存被清空** | `false` |
| `useCache` | 设为 `true`，本条语句的结果**被缓存** | `true` |
| `timeout` | 等待数据库返回请求结果、并抛出异常时间的**最大等待值** | 不设置（驱动自行处理） |
| `fetchSize` | 暗示驱动程序**每次批量返回的结果行数** | 不设置（驱动自行处理） |
| `statementType` | `STATEMENT` / `PREPARED` / `CALLABLE` 之一，让 MyBatis 使用 `Statement`、`PreparedStatement` 或 `CallableStatement` | `PREPARED` |
| `resultSetType` | `FORWARD_ONLY` / `SCROLL_SENSITIVE` / `SCROLL_INSENSITIVE` 之一 | 不设置（驱动自行处理） |

> [!note] `resultType` 与 `resultMap` 的本质区别
> **MyBatis 每一个查询映射的返回类型其实都是 `ResultMap`**（该类型对象自动创建）。
> - 用 `resultType` 时：MyBatis **自动**把对应的值赋给 `resultType` 所指定对象的属性。
> - 用 `resultMap` 时：因为 Map 不能很好地表示领域模型，需要**自己再进一步把它转化为对应的对象**。

### 3.3 insert、update、delete（原编号 3）

```xml
<insert
	id="insertAuthor"
	parameterType="domain.blog.Author"
	flushCache="true"
	statementType="PREPARED"
	keyProperty=""
	useGeneratedKeys=""
	timeout="20000">
<update
	id="insertAuthor"
	parameterType="domain.blog.Author"
	flushCache="true"
	statementType="PREPARED"
	timeout="20000">
<delete
	id="insertAuthor"
	parameterType="domain.blog.Author"
	flushCache="true"
	statementType="PREPARED"
	timeout="20000">
```

| 属性 | 含义 | 默认值 |
|---|---|---|
| `useGeneratedKeys` | **（仅对 insert 有用）**告诉 MyBatis 使用 JDBC 的 `getGeneratedKeys` 方法取出由数据库内部生成的主键（如 MySQL、SQL Server 的自动递增字段） | `false` |
| `keyProperty` | **（仅对 insert 有用）**标记一个属性，MyBatis 会通过 `getGeneratedKeys` 或通过 insert 语句的 `selectKey` 子元素**设置它的值** | 不设置 |
| `flushCache` | 对 insert/update/delete 语义上应为 `true`（写操作清空缓存） | `true` |

> [!warning] 原文笔误标注
> 原文 `<update>` 和 `<delete>` 示例中的 `id` 都写成了 `"insertAuthor"`，显然是复制粘贴错误；实际应为 `updateAuthor` / `deleteAuthor`（见 3.4 的正确示例）。

### 3.4 完整示例：insert / update / delete（原编号 4）

```xml
<!-- Author表已经对id使用了自动生成的列类型,可以如下配置，在insert语句中不配置id -->
<insert id="insertAuthor" parameterType="domain.blog.Author"
	useGeneratedKeys="true" keyProperty="id">
insert into Author (username,password,email,bio) values (#{username},#{password},#{email},#{bio})
</insert>

<update id="updateAuthor" parameterType="domain.blog.Author">
	update Author
	    set
		username = #{username},
		password = #{password},
		email = #{email},
		bio = #{bio}
	  where id = #{id}
</update>

<delete id="deleteAuthor" parameterType="int">
	delete from Author where id = #{id}
</delete>
```

#### 3.4.1 selectKey：数据库不支持自增主键时的替代方案

```xml
<insert id="insertAuthor" parameterType="domain.blog.Author">
	<!-- selectKey元素将会首先运行，Author的id会被设置，然后插入语句会被调用 -->
	<selectKey keyProperty="id" resultType="int" order="BEFORE">
		select CAST(RANDOM()*1000000 as INTEGER) a from SYSIBM.SYSDUMMY1
	</selectKey>
	insert into Author (id, username, password, email,bio, favourite_section)
		values (#{id}, #{username}, #{password}, #{email}, #{bio},#{favouriteSection,jdbcType=VARCHAR})
</insert>
```

**`selectKey` 元素属性**：

| 属性 | 含义 |
|---|---|
| `keyProperty` | `selectKey` 语句结果应该被设置的**目标属性** |
| `resultType` | 结果的类型。MyBatis 通常可以算出来，但写上也没有问题。**MyBatis 允许任何简单类型用作主键的类型，包括字符串** |
| `order` | `BEFORE` 或 `AFTER`。`BEFORE`：先选主键 → 设置 `keyProperty` → 执行插入；`AFTER`：先执行插入 → 再执行 `selectKey`（与 Oracle 类似，可在插入语句中嵌入序列调用） |

> [!tip] 两种主键策略怎么选
> - 支持自增（MySQL / SQL Server）→ `useGeneratedKeys="true" + keyProperty`
> - 不支持自增 / 驱动不支持（Oracle 序列、DB2）→ `<selectKey order="BEFORE|AFTER">`

### 3.5 sql：可重用 SQL 片段（原编号 5）

```xml
<sql id="userColumns"> id,username,password </sql>
```

```xml
<select id="selectUsers" parameterType="int" resultType="hashmap">
	select <include refid="userColumns"/>
	from some_table
	where id = #{id}
</select>
```

> [!note] 用法要点
> `sql` 元素定义可重用的 SQL 代码段，通过 `<include refid="..."/>` 被其他语句引用。适合抽取**列名清单**或**公共 where 条件**。

### 3.6 Parameters 参数（原编号 6）

#### 3.6.1 复杂对象参数

```xml
<insert id="insertUser" parameterType="User" >
 insert into users (id, username, password) values (#{id}, #{username}, #{password})
</insert>
```

如果 `User` 类型的参数对象传递到语句中，`id`、`username`、`password` 属性将会被查找，然后它们的值就被传递到预处理语句的参数中。

#### 3.6.2 `#{}` 的完整属性写法

| 写法 | 说明 |
|---|---|
| `#{property,javaType=int,jdbcType=NUMERIC}` | 指定确定的数据类型；`javaType` 应被确定来保证使用正确类型处理器 |
| `#{age,javaType=int,jdbcType=NUMERIC,typeHandler=MyTypeHandler}` | 使用**自定义类型处理器**时，指定一个确定的类型处理器类（或别名） |
| `#{height,javaType=double,jdbcType=NUMERIC,numericScale=2}` | 对数值类型设定一个**数值范围/精度**（`numericScale=2`） |

#### 3.6.3 mode 属性：IN / OUT / INOUT

- `mode` 属性允许指定 `IN`、`OUT` 或 `INOUT` 参数。
- **如果参数为 `OUT` 或 `INOUT`，参数对象属性的真实值将会被改变**（这是最容易忽略的一点：调用后需要从参数对象里取值）。
- 如果 `mode` 为 `OUT`（或 `INOUT`），而且 `jdbcType` 为 `CURSOR`（也就是 Oracle 的 `REFCURSOR`），**必须指定一个 `resultMap` 来映射结果集到参数类型**：

```xml
#{department,
mode=OUT,
jdbcType=CURSOR,
javaType=ResultSet,
resultMap=departmentResultMap}
```

> [!warning] 易错点
> `jdbcType=CURSOR` + `mode=OUT` 时**必须**配 `resultMap`，否则无法把游标结果集映射成对象。

### 3.7 字符串替换：`#{}` vs `${}`（原编号 7）

| 维度 | `#{}` | `${}` |
|---|---|---|
| 处理方式 | MyBatis **创建预处理语句属性**（`PreparedStatement` 的 `?` 占位） | **直接在 SQL 语句中插入一个不改变的字符串** |
| 是否转义 | 是（由 JDBC 驱动参数绑定） | **不会修改或转义字符串** |
| 安全性 | 安全 | **不安全，会导致潜在的 SQL 注入攻击** |
| 典型用途 | 值参数：`WHERE id = #{id}` | 动态标识符：`ORDER BY ${columnName}` |

```sql
ORDER BY ${columnName}
```

> [!warning] 注入风险（必考）
> 原文明确写道：**「这里 MyBatis 不会修改或转义字符串，这样做是不安全的。这会导致潜在的 SQL 注入攻击」**。
> 规则：**能用 `#{}` 就不用 `${}`**；只在对**列名/表名/排序字段**这类无法参数化的标识符时才用 `${}`，且值必须来自白名单，绝不能直接拼接用户输入。

> [!question] 自测
> 为什么 `ORDER BY #{columnName}` 达不到预期效果？（提示：预编译后变成 `ORDER BY 'title'`，是一个字符串常量而不是列名。）

### 3.8 resultMap（原编号 8）

> [!note] 核心结论
> `resultMap` 元素是 **MyBatis 中最重要最强大的元素**。它就是让你远离 **90%** 的、需要从结果集中取出数据的 JDBC 代码的那个东西，而且在一些情形下允许你做一些 JDBC 不支持的事情。
> 设计目标：**简单语句不需要明确的结果映射，而很多复杂语句确实需要描述它们的关系。**

#### 3.8.1 自动映射：一个 JavaBean 映射到结果集

```xml
<select id="selectUsers" parameterType="int" resultType="com.someapp.model.User">
	select id, username, hashedPassword
	from some_table
	where id = #{id}
</select>
```

可以定义类型别名简化：

```xml
<typeAlias type="com.someapp.model.User" alias="User"/>
```

```xml
<select id="selectUsers" parameterType="int" resultType="User"> ... </select>
```

- MyBatis 会**在幕后自动创建一个 `ResultMap`**，基于**属性名**来映射列到 JavaBean 的属性上。

#### 3.8.2 列名不匹配的两种解法

**解法一：列别名（SQL 层解决）**

```xml
<select id="selectUsers" parameterType="int" resultType="User">
	select
	 user_id as "id",
	 user_name as "userName",
	 hashed_password as "hashedPassword"
	from some_table
	 where id = #{id}
</select>
```

**解法二：外部 resultMap（映射层解决）**

```xml
<resultMap id="userResultMap" type="User">
	<id property="id" column="user_id" />
	<result property="username" column="username"/>
	<result property="password" column="password"/>
</resultMap>
```

引用它的语句使用 `resultMap` 属性即可（**注意此时去掉了 `resultType` 属性**）：

```xml
<select id="selectUsers" parameterType="int" resultMap="userResultMap">
	select user_id, user_name, hashed_password
	from some_table
	where id = #{id}
</select>
```

| 解法 | 优点 | 缺点 |
|---|---|---|
| 列别名 | 简单，零额外配置 | 每条 SQL 都要重复写别名 |
| `resultMap` | **可复用**，统一维护映射关系 | 需要额外定义 |

### 3.9 高级**结果映射**（原编号 9）

**一个完整的复杂结果映射例子（原样保留）**：

```xml
<resultMap id="detailedBlogResultMap" type="Blog">
	<constructor>
		<idArg column="blog_id" javaType="int"/>
	</constructor>
	<result property="title" column="blog_title"/>
	<association property="author" column="blog_author_id" javaType="Author">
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
		<association property="author" column="post_author_id" javaType="Author"/>
		<collection property="comments" column="post_id" ofType="Comment">
			<id property="id" column="comment_id"/>
		</collection>
		<collection property="tags" column="post_id" ofType="Tag" >
			<id property="id" column="tag_id"/>
		</collection>
		<discriminator javaType="int" column="draft">
			<case value="1" resultType="DraftPost"/>
		</discriminator>
	</collection>
</resultMap>
```

**resultMap 的子元素清单**：

| 子元素 | 含义 |
|---|---|
| `constructor` | 类在实例化时，用来**注入结果到构造方法中** |
| └ `idArg` | **ID 参数**；标记结果作为 ID 可以帮助提高整体效能 |
| └ `arg` | 注入到构造方法的一个**普通结果** |
| `result` | 注入到字段或 JavaBean 属性的普通结果 |
| `association` | 一个**复杂类型的关联**；许多结果将包成这种类型 |
| └ 嵌入结果映射 | 结果映射自身的关联，或者参考一个 |
| `collection` | **复杂类型的集合** |
| └ 嵌入结果映射 | 结果映射自身的集合，或者参考一个 |
| `discriminator` | 使用**结果值来决定使用哪个结果映射** |
| └ `case` | 基于某些值的结果映射 |

> [!info] 建议复习原图：resultMap 元素结构树
> 该结构树展示了 `resultMap` 下 `constructor → (idArg, arg)`、`association/collection → 嵌套 resultMap`、`discriminator → case` 的层次；
> 核心结论是 **association 与 collection 都可以无限嵌套自身**，从而用一条 SQL 描述任意深度的对象图。

#### 3.9.1 id、result

```xml
<id property="id" column="post_id"/>
<result property="subject" column="post_subject"/>
```

这些是结果映射的**最基本内容**。`id` 和 `result` 都映射一个单独列的值到**简单数据类型**（字符串、整型、双精度浮点数、日期等）的单独属性或字段。

| 属性 | 含义 |
|---|---|
| `property` | 映射到列结果的**字段或属性**。如果匹配的是存在的、和给定名称相同的 JavaBeans 属性，那么就会使用；否则 MyBatis 将会寻找给定名称的**字段**。可以使用**通常点式的复杂属性导航** |
| `column` | 从数据库中得到的**列名**，或者是列名的**重命名标签**。这也是通常和会传递给 `resultSet.getString(columnName)` 方法参数中相同的字符串 |
| `javaType` | 一个 Java 类的**完全限定名，或一个类型别名**。如果映射到一个 JavaBean，MyBatis 通常可以断定类型；**然而如果映射到的是 HashMap，那么应该明确地指定 `javaType` 来保证所需的行为** |
| `jdbcType` | **JDBC 类型是仅仅需要对插入、更新和删除操作可能为空的列进行处理** |
| `typeHandler` | 这个属性值是**类的完全限定名或者是一个类型处理器的实现，或者是类型别名** |

> [!warning] `id` 元素不是「可选项」
> 用 `<id>` 标记主键，MyBatis 才能识别「两行是不是同一条记录」，从而正确**合并嵌套结果**（见 3.9.3 嵌套结果）。漏写 `id` 会导致 collection 出现重复元素。

#### 3.9.2 构造方法（constructor）

```xml
<constructor>
	<idArg column="id" javaType="int"/>
	<arg column="username" javaType="String"/>
</constructor>
```

要点：

1. 构造方法注入允许你在**初始化时为类设置属性的值，而不用暴露出公有方法**（即不需要 setter）。
2. 当创建一个构造方法元素时，**保证参数是按顺序排列的，而且数据类型也是确定的**。
3. `idArg` 子元素标记该入参为**主键**；`arg` 子元素标记该入参为**普通字段**（主键使用 `arg` 设置也是可以的）。
4. **剩余的属性和规则与固定的 `id` 和 `result` 元素是相同的。**

> [!warning] 顺序敏感
> `constructor` 里的 `idArg` / `arg` 顺序必须与构造方法形参顺序一致；不一致会按类型强转失败或注入错位。

#### 3.9.3 关联（association）

```xml
<association property="author" column="blog_author_id" javaType="Author">
	<id property="id" column="author_id"/>
	<result property="username" column="author_username"/>
</association>
```

1. 关联元素处理 **"has-a"** 类型的关系（比如：一个博客有一个用户）。
2. MyBatis 加载关联有**两种不同的方式**：

| 方式 | 机制 |
|---|---|
| **嵌套查询（Nested Select）** | 通过执行**另外一个 SQL 映射语句**来返回预期的复杂类型 |
| **嵌套结果（Nested Results）** | 使用**嵌套结果映射**来处理重复的联合结果的子集 |

**association 元素的属性**：

| 属性 | 含义 |
|---|---|
| `property` | 映射到列结果的字段或属性，可以使用通常点式的复杂属性导航，如 `address.street.number` |
| `column` | 来自数据库的列名，或重命名的列标签 |
| `javaType` | 一个 Java 类的完全限定名，或一个类型别名 |
| `jdbcType` | **仅仅需要对插入、更新和删除操作可能为空的列进行处理** |
| `typeHandler` | 类型处理器 |
| `select` | （嵌套查询用）另外一个映射语句的 **ID**，可以加载这个属性映射需要的复杂类型 |
| `resultMap` | （嵌套结果用）结果映射的 **ID**，允许联合多个表合成到一个单独的结果集 |

##### 方式一：关联的嵌套查询

```xml
<resultMap id="blogResult" type="Blog">
	<association property="author" column="blog_author_id" javaType="Author" select="selectAuthor"/>
</resultMap>

<select id="selectAuthor" parameterType="int" resultType="Author">
	SELECT * FROM AUTHOR WHERE ID = #{id}
</select>

<select id="selectBlog" parameterType="int" resultMap="blogResult">
	SELECT * FROM BLOG WHERE ID = #{id}
</select>
```

- 博客（`selectBlog` 语句）的结果映射描述了 `selectAuthor` 语句应该被用来加载它的 `author` 属性。
- 其他所有的属性将会被**自动加载**（假设它们的列和属性名相匹配）。
- `blogResult` 将 `blog_author_id` 的值传递给 `selectAuthor` 查询语句中的主键 `#{id}`。

**复合主键传参语法**：

```
column="{prop1=col1,prop2=col2}"
```

可以指定多个列名通过这种语法传递给嵌套查询语句 —— **此时嵌套的 SQL（如 `selectAuthor`）的 `parameterType` 必须是 `hashmap`**。这会引发 `prop1` 和 `prop2` 以参数对象形式设置给目标嵌套查询语句。

> [!warning] N+1 查询问题（必考）
> 嵌套查询方式很简单，**但是对于大型数据集合和列表将不会表现很好**。问题就是我们熟知的 **"N+1 查询问题"**：
> - 你执行了**一个单独的 SQL 语句**来获取结果列表（就是 **"+1"**）。
> - 对返回的**每条记录**，你执行了一个查询语句来为每个加载细节（就是 **"N"**）。
>
> 这个问题会导致**成百上千的 SQL 语句被执行**。
> 缓解手段：**使用**延迟加载**可以解决该问题，即 `lazyLoadingEnabled=true`**。但是**当访问一个列表、之后迅速迭代来访问嵌套的数据时，延迟加载的作用也会消失**。
> 这就是 **N+1查询问题** 在 MyBatis 中的具体形态。

##### 方式二：关联的嵌套结果

```xml
<resultMap id="blogResult" type="Blog">
	<id property="blog_id" column="id" />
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

<select id="selectBlog" parameterType="int" resultMap="blogResult">
	select
	B.id as blog_id,
	B.title as blog_title,
	B.author_id as blog_author_id,
	A.id as author_id,
	A.username as author_username,
	A.password as author_password,
	A.email as author_email,
	A.bio as author_bio
	From Blog B left outer join Author A on B.author_id = A.id
	where B.id = #{id}
</select>
```

- 上面的示例用了**外部的结果映射元素**来映射关联，这使得 `Author` 结果映射**可以重用**。
- 如果不需要重用，可以**嵌套结果映射**（内联写法）：

```xml
<resultMap id="blogResult" type="Blog">
	<id property="blog_id" column="id" />
	<result property="title" column="blog_title"/>
	<association property="author" column="blog_author_id" javaType="Author">
		<id property="id" column="author_id"/>
		<result property="username" column="author_username"/>
		<result property="password" column="author_password"/>
		<result property="email" column="author_email"/>
		<result property="bio" column="author_bio"/>
	</association>
</resultMap>
```

> [!info] 建议复习原图：嵌套查询 vs 嵌套结果对比
> 两种方式的差异在于 SQL 执行次数；核心结论是**嵌套结果用一条 JOIN SQL 换掉 N+1 次查询，代价是 SQL 变复杂且必须写 `id` 才能正确去重**。

#### 3.9.4 集合（collection）

- 以上的关联都是**一对一**关系（一个博客只有一个作者）；但博客有很多文章 —— 在博客类中有 `private List<Post> posts;`。
- 要映射嵌套结果集合到 List 中，使用 `collection` 元素。它也分**嵌套查询**、**嵌套结果**两种表示方式。

**集合的嵌套查询**：

```xml
<resultMap id="blogResult" type="Blog">
	<collection property="posts" javaType="ArrayList" column="blog_id" ofType="Post" select="selectPostsForBlog"/>
</resultMap>

<select id="selectBlog" parameterType="int" resultMap="blogResult">
	SELECT * FROM BLOG WHERE ID = #{id}
</select>

<select id="selectPostsForBlog" parameterType="int" resultType="Author">
	SELECT * FROM POST WHERE BLOG_ID = #{id}
</select>
```

- `ofType="Post"` 用来表示**集合中元素的类型**是 `Post`。
- **`javaType` 属性是不需要的**，因为 MyBatis 在很多情况下会为你算出来。所以可以缩短写法：

```xml
<collection property="posts" column="blog_id" ofType="Post" select="selectPostsForBlog"/>
```

| 属性 | association | collection |
|---|---|---|
| 单元素类型 | `javaType` | `ofType`（**集合元素类型**） |
| 容器类型 | — | `javaType`（通常可省略） |
| 关系 | 一对一（has-a） | 一对多（has-many） |

> [!warning] 原文笔误标注
> 集合示例中 `selectPostsForBlog` 语句查询的是 `POST` 表，但 `resultType` 写成了 `Author`，**应为 `Post`**。此为原文笔误。

#### 3.9.5 鉴别器（discriminator）

- 有时一个单独的数据库查询也许返回**很多不同数据类型**的结果集，鉴别器元素就是被设计来处理这个情况的。
- **它的表现很像 Java 语言中的 `switch` 语句**。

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
```

**执行逻辑**：MyBatis 会从结果集中得到每条记录，然后比较它的 `vehicle_type` 的值。
- 如果**匹配任何一个鉴别器的 `case`**，那么就使用这个 `case` 指定的结果映射。
- 如果**没有任何一个实例相匹配**，那么 MyBatis **不映射鉴别器对应的属性**。

**通过 `extends` 扩展**：

```xml
<resultMap id="carResult" type="Car" extends="vehicleResult">
	<result property="doorCount" column="door_count" />
</resultMap>
```

现在 `vehicleResult` 和 `carResult` 的属性**都会被加载**了。

> [!note] 鉴别器 + extends = 继承映射
> 这是用单表存储继承体系（Vehicle / Car / Truck / Van / SUV）的标准做法：**父映射放公共列，子映射用 `extends` 只写差异列**。

### 3.10 缓存（原编号 10）

> [!abstract] 本节主线
> MyBatis 有两级缓存：**一级缓存（Session 级，默认开启、无需配置）** 与 **二级缓存（namespace 级，默认关闭、需显式配置）**。
> 查询顺序：**二级缓存 → 一级缓存 → 数据库**。

#### 3.10.1 Session 缓存（**一级缓存**）

**规则**：

1. 一级缓存指的是**在一个 Session 域内**，session 执行的查询会**根据 SQL 为 key 被缓存**（**修改任何参数的值都会导致缓存失效**）。
2. **一级缓存不需要配置任何东西，且默认打开**。
3. 在 `sqlsession` 没有关闭的情况下，进行**新增、删除、修改操作**会**清除一级缓存**；也可通过 `clearCache()` 主动清空。

**原生 MyBatis（不与 Spring 集成）验证代码（原样保留）**：

```java
public class Test {
    public static void main(String[] args) throws IOException {
        String config = "mybatis-config.xml";
        InputStream is = Resources.getResourceAsStream(config);
        SqlSessionFactory factory = new SqlSessionFactoryBuilder().build(is);
        SqlSession session = factory.openSession();
        System.out.println(session.selectOne("selectUserByID", 1));
        // 同一个session的相同sql查询,将会使用一级缓存
        System.out.println(session.selectOne("selectUserByID", 1));
        // 参数改变,需要重新查询
        System.out.println(session.selectOne("selectUserByID", 2));
        // 清空缓存后需要重新查询
        session.clearCache();
        System.out.println(session.selectOne("selectUserByID", 1));
        // session close以后,仍然使用同一个db connection
        session.close();
        session = factory.openSession();
        System.out.println(session.selectOne("selectUserByID", 1));
    }
}
```

| 操作 | 是否命中一级缓存 | 原因 |
|---|---|---|
| 同 session、同 SQL、同参数（第 2 次） | **命中** | key = SQL + 参数，未失效 |
| 同 session、同 SQL、参数改为 2 | 不命中 | 参数变化 → key 变化 |
| `session.clearCache()` 后再查 | 不命中 | 缓存被显式清空 |
| `session.close()` 后新开 session 再查 | 不命中 | 一级缓存随 session 生命周期结束 |

##### 与 Spring 集成时一级缓存失效（必考反直觉结论）

```java
@Repository
public class UserDao extends SqlSessionDaoSupport {
    public User selectUserById(int id) {
        SqlSession session = getSqlSession();
        session.selectOne("dao.userdao.selectUserByID", id);
        // 由于session的实现是SqlSessionTemplate的动态代理实现
        // 它已经在代理类内执行了session.close(),所以无需手动关闭session
        return session.selectOne("dao.userdao.selectUserByID", id);
    }
}
```

- 这里执行了 **2 次 SQL 查询**。看似使用了同一个 `sqlSession`，**但实际上并没有命中一级缓存**。
- 原因：DAO 继承了 `SqlSessionDaoSupport`，而 `SqlSessionDaoSupport` 内部 `sqlSession` 的实现是**使用动态代理实现的**；这个动态代理 `sqlSessionProxy` 使用一个**模板方法**封装了 `select()` 等操作，**每一次 `select()` 查询都会自动先执行 `openSession()`，执行完 `close()` 以后调用 `close()` 方法**，相当于**生成了一个新的 session 实例**。
- 因此我们无需手动去关闭这个 `session()`。

> [!warning] 一句话结论
> **MyBatis 的一级缓存在 Spring（mybatis-spring）中是没有作用的** —— 因为 `SqlSessionTemplate` 每次调用都开关一个新 session。要做跨请求缓存只能用**二级缓存**或外部缓存。

#### 3.10.2 全局缓存（**二级缓存** / global caching）

**规则**：

1. **默认情况下是没有开启二级缓存的**。二级缓存就是 global caching，它**超出 session 范围之外**，作用域是**全局的，可以被所有 sqlSession 共享**。
2. 它的实现机制和 MySQL 的缓存一样；开启它只需要在 MyBatis 的配置文件里开启 settings。
3. **二级缓存在 `SqlSession` 关闭或提交之后才会生效**（这一点最容易被忘）。
4. 查询数据的顺序：**先从二级缓存中拿 → 没有再去一级缓存 → 一级缓存也没有再查询数据库**。

```xml
<setting name="cacheEnabled" value="true"/>
```

以及在相应的 Mapper 文件（例如 `userMapper.xml`）里开启：

```xml
<mapper namespace="dao.userdao">
   ...  select statement ...
       <!-- Cache 配置 -->
    <cache
        eviction="FIFO"
        flushInterval="60000"
        size="512"
        readOnly="false"
		serialize="true"/>
</mapper>
```

- **global caching 的作用域是针对 Mapper 的 Namespace 而言的**，就是说只有在这个 Namespace 内的查询才能共享这个 cache（例如上面的 `dao.userdao`）。这时使用 Spring + MyBatis 就可以缓存语句了。
- 上面这个更高级的配置创建了**一个 FIFO 缓存，并每隔 60 秒刷新，存数（存储）结果对象或列表的 512 个引用**，而且返回的对象**被认为是只读的**，因此在不同线程中的调用者之间修改它们会导致冲突。

**`<cache>` 元素属性全表**：

| 属性 | 含义 | 默认值 |
|---|---|---|
| `eviction` | 回收策略：`LRU` / `FIFO` / `SOFT` / `WEAK` | **`LRU`** |
| `flushInterval` | 刷新间隔，可设置为**任意正整数**，代表一个合理的**毫秒形式**时间段 | 不设置（没有刷新间隔，缓存仅仅调用语句时刷新） |
| `size` | 引用数目，可设置为任意正整数；**要记住你缓存的对象数目和你运行环境的可用内存资源数目** | **`1024`** |
| `readOnly` | 只读属性，可设置为 `true` 或 `false` | — |
| `serialize` | 是否为全局缓存，`true` 代表全局缓存 | — |

**四种 eviction 回收策略**：

| 策略 | 行为 |
|---|---|
| `LRU` – 最近最少使用 | 移除**最长时间不被使用**的对象（**默认**） |
| `FIFO` – 先进先出 | 按对象**进入缓存的顺序**来移除它们 |
| `SOFT` – 软引用 | 移除基于**垃圾回收器状态和软引用规则**的对象 |
| `WEAK` – 弱引用 | **更积极地**移除基于垃圾收集器状态和弱引用规则的对象 |

**readOnly 的两种语义（重点）**：

| `readOnly` | 语义 | 并发表现 | 性能 |
|---|---|---|---|
| `true`（只读缓存） | 「只读」**并不是**意味着数据对象放入缓存后无法修改，而是**当数据对象发生变化时（如某个属性变化），数据将从缓存中被废除，下次需要重新从数据库中读取，构造新的数据对象** | 框架**直接将缓存对象的引用返回给用户**，多线程同时访问会出现**多个线程同时操作一个对象**的线程同步问题 | 可被多用户共享，**提高性能**；但有数据更改时**降低效率** |
| `false`（可读写缓存） | 读取缓存对象时，缓存**返回给你一个原对象的副本**，而不是直接返回原对象的引用 | 每个线程获得的都是内容相同的**对象副本**，**不会出现线程同步问题** | 可读写缓存**是可更新的**，即会直接更新缓存而不是去数据库再查询 |

**serialize 属性**：

- `serialize` 是否为全局缓存，`true` 代表全局缓存。
- 当设置全局缓存的时候，表示**多个 session 访问该缓存的时候会获得相同内容的不同实例对象**（即前面说的**原对象的副本**）。
- 所以 **`serialize` 值为 `true` 的前提是 `readOnly` 属性必须为 `false`**。

> [!warning] 二级缓存三条硬规则
> 1. 二级缓存**默认关闭**，需要 `cacheEnabled=true` + Mapper 里 `<cache/>` **两处都配**才生效。
> 2. 二级缓存**只在 `SqlSession` 关闭或提交之后才生效** —— 同一个未关闭的 session 里查两次，仍然走一级缓存。
> 3. `serialize=true` 必须搭配 `readOnly=false`，否则自相矛盾。

> [!warning] 原文笔误标注
> 原文写「存**数**结果对象或列表的 512 个引用」，应为「存**储**」；另原文注释写「数据库超过 **25000 秒**仍未响应则超时」（见 4.x 配置示例），实际单位是**毫秒**（25 秒）—— 该处单位描述存疑，按 `defaultStatementTimeout` 语义应为毫秒。

> [!info] 建议复习原表：`<cache>` 配置与回收策略表
> 该表把「属性 → 含义 → 默认值」与四种 eviction 策略对齐；核心结论是**默认回收策略为 LRU、默认容量为 1024 个引用，且默认无定时刷新**。

### 3.11 使用自定义缓存（原编号 11）

1. 可以通过**实现你自己的缓存**，或**为其他第三方缓存方案创建适配器**，来**完全覆盖缓存行为**：

```xml
<cache type="com.domain.something.MyCustomCache"/>
```

`type` 属性指定的类**必须实现 `org.mybatis.cache.Cache` 接口**：

```java
public interface Cache {
	String getId();
	int getSize();
	void putObject(Object key, Object value);
	Object getObject(Object key);
	boolean hasKey(Object key);
	Object removeObject(Object key);
	void clear();
	ReadWriteLock getReadWriteLock();
}
```

2. 可以使用 **JavaBeans 属性来配置你的缓存实现**，而且是通过 `cache` 元素来传递属性。比如，下面代码会在你的缓存实现中调用一个称为 **`setCacheFile(String file)`** 的方法：

```xml
<cache type="com.domain.something.MyCustomCache">
	<property name="cacheFile" value="/tmp/my-custom-cache.tmp"/>
</cache>
```

3. **sqlMapper 中的 SQL 可以修改和缓存交互的方式**：

```xml
<select ... flushCache="false" useCache="true"/>
<insert ... flushCache="true"/>
<update ... flushCache="true"/>
<delete ... flushCache="true"/>
```

| 语句类型 | `useCache` | `flushCache` | 效果 |
|---|---|---|---|
| `select` | `true` | `false` | 结果写入缓存，不清空 |
| `insert` / `update` / `delete` | — | `true` | **清空缓存** |

> [!note] 为什么写操作必须 flushCache
> 若增删改后不清空缓存，后续查询会读到**已被修改的旧数据**（脏读）。这是自定义缓存实现时最容易踩的坑。

### 3.12 参照缓存 cache-ref（原编号 12）

- 想在命名空间中**共享相同的缓存配置和实例**，可以使用 `cache-ref` 元素来引用另外一个缓存：

```xml
<cache-ref namespace="com.someone.application.data.SomeMapper"/>
```

> [!tip] 使用场景
> 当多个 Mapper 操作**同一张表**时，各自 namespace 单独缓存会导致 A 更新后 B 仍读到旧数据。用 `cache-ref` 让它们**共用一个缓存实例**，更新时就能一起失效。

### 3.13 **动态SQL**（原编号 13）

#### 3.13.1 if

```xml
<select id="findActiveBlogWithTitleLike" parameterType="Blog" resultType="Blog">
	SELECT * FROM BLOG
	WHERE state = 'ACTIVE'
	<if test="title != null">
		AND title like #{title}
	</if>
</select>
```

- 在动态 SQL 中所做的**最通用的事情**是包含部分 where 子句的条件。
- 这条语句提供一个**可选的文本查找功能**：如果没有传递 `title`，那么**所有 `state='ACTIVE'` 的博客都会被返回**。
- `test` 属性使用 OGNL 表达式，`title != null` 直接引用参数对象的属性。

#### 3.13.2 choose、when、otherwise

```xml
<select id="findActiveBlogLike" parameterType="Blog" resultType="Blog">
	SELECT * FROM BLOG WHERE state = 'ACTIVE'
	<choose>
		<when test="title != null">
			AND title like #{title}
		</when>
		<when test="author != null and author.name != null">
			AND title like #{author.name}
		</when>
		<otherwise>
			AND featured = 1
		</otherwise>
	</choose>
</select>
```

- `choose` **类似 Java 中的 switch**。
- 语义：**只走第一个匹配的 `when`**；若都不匹配，走 `otherwise`。
- 上例：当 `title` 提供时**仅有** title 条件；当 `author` 提供时**仅有** author 条件；**如果二者都没提供，只返回 `featured = 1` 的数据**。

| 元素 | 类比 | 语义 |
|---|---|---|
| `choose` | `switch` | 容器 |
| `when` | `case` | 条件分支，**按顺序匹配，命中即止** |
| `otherwise` | `default` | 兜底分支 |

> [!warning] 原文笔误标注
> 原文写「choose 类似 java 中的 **swtich**」，正确拼写为 `switch`。

#### 3.13.3 trim、where、set

**先看不用 `where` 会出什么问题**：

```xml
<select id="findActiveBlogLike" parameterType="Blog" resultType="Blog">
SELECT * FROM BLOG
WHERE
	<if test="state != null">
		state = #{state}
	</if>
	<if test="title != null">
		AND title like #{title}
	</if>
	<if test="author != null and author.name != null">
		AND title like #{author.name}
	</if>
</select>
```

| 场景 | 最终拼出的 SQL | 结果 |
|---|---|---|
| 所有条件都没匹配 | `SELECT * FROM BLOG WHERE` | **查询失败**（多余 WHERE） |
| 仅第二个条件匹配 | `SELECT * FROM BLOG WHERE AND title like 'someTitle'` | **查询失败**（多余 AND） |

**用 `where` 元素解决**：

```xml
<select id="findActiveBlogLike" parameterType="Blog" resultType="Blog">
	SELECT * FROM BLOG
	<where>
		<if test="state != null">
			state = #{state}
		</if>
		<if test="title != null">
			AND title like #{title}
		</if>
		<if test="author != null and author.name != null">
			AND title like #{author.name}
		</if>
	</where>
</select>
```

> [!note] `where` 元素的精确行为（必考）
> 1. `where` 元素**如果由被包含的标记返回任意内容，就仅仅插入 "WHERE"**（内容为空则整个 WHERE 不插入）。
> 2. **如果内容以 "AND" 或 "OR" 开头，那么就会跳过（去除）这个 AND/OR 再插入。**

**用 `set` 元素解决动态更新**：

```xml
<update id="updateAuthorIfNecessary" parameterType="domain.blog.Author">
	update Author
	<set>
		<if test="username != null">username=#{username},</if>
		<if test="password != null">password=#{password},</if>
		<if test="email != null">email=#{email},</if>
		<if test="bio != null">bio=#{bio}</if>
	</set>
	where id=#{id}
</update>
```

- **`set` 元素是动态更新语句的解决方案**，可以被用于**动态包含更新的列，而不包含不需更新的**列。
- `set` 会自动剔除末尾多余的逗号。

| 元素 | 作用 | 去除什么 |
|---|---|---|
| `where` | 包裹查询条件 | 开头多余的 `AND` / `OR`；内容为空时不插入 `WHERE` |
| `set` | 包裹更新列 | 结尾多余的 `,` |
| `trim` | 通用自定义 | 可自定义 `prefix` / `prefixOverrides` / `suffix` / `suffixOverrides`（`where`/`set` 都是 `trim` 的特化） |

> [!tip] `trim` 是 `where`/`set` 的父集
> `<where>` ≈ `<trim prefix="WHERE" prefixOverrides="AND |OR ">`；`<set>` ≈ `<trim prefix="SET" suffixOverrides=",">`。原文**只列出 `trim` 的标题而未展开其属性**，此处如实标注原文缺失。

#### 3.13.4 foreach

- 另外一个动态 SQL 通用的必要操作是**迭代一个集合**，通常是**构建在 IN 条件中**的。

```xml
<select id="selectPostIn" resultType="domain.blog.Post">
	SELECT *
	FROM POST P
	WHERE ID in
	<foreach item="item" index="index" collection="list" open="(" separator="," close=")">
		#{item}
	</foreach>
</select>
```

| 属性 | 含义 |
|---|---|
| `item` | 集合中**每一个元素**迭代时的别名（上例为 `item`，在 `#{item}` 中引用） |
| `index` | 每次迭代到的**位置/下标**（上例为 `index`） |
| `collection` | 要迭代的**集合属性名**（上例为 `list` —— 即传入 List 时的默认名） |
| `open` | 该语句**开始**时拼接的字符串（上例 `(`） |
| `separator` | 每次迭代之间拼接的**分隔符**（上例 `,`） |
| `close` | 该语句**结束**时拼接的字符串（上例 `)`） |

> [!warning] `collection` 的取值是坑
> - 传 **List** → `collection="list"`
> - 传 **数组** → `collection="array"`
> - 传 **Map 或 POJO 中的某个集合属性** → `collection="属性名"`
> 写错会报 `Parameter 'xxx' not found`。原文仅给出 `list` 一种情况，其余为常见用法补充。

> [!question] 自测（第三部分）
> 1. 9 个顶级元素的定义顺序是什么？哪个已废弃？
> 2. `#{}` 与 `${}` 的本质区别与注入风险？
> 3. `association` 的两种加载方式及其问题（N+1）？
> 4. 二级缓存生效的三个条件？
> 5. `where` 元素到底做了哪两件事？

---

## 第四部分 Java API（原编号 14）

> [!abstract] 本部分主线
> 不用 XML 也能玩转 MyBatis：这一层讲 **① 推荐的工程目录结构 ② `SqlSessionFactoryBuilder` 的 5 个 `build()` ③ `SqlSessionFactory` 的 6+ 个 `openSession()` ④ `SqlSession` 的四类方法族 ⑤ 用 `SelectBuilder`/`SqlBuilder` 在 Java 里拼 SQL**。

### 4.1 应用目录结构的最佳实践（原编号 1）

```
/my_application
	/bin
	/devlib
	/lib 		← MyBatis *.jar文件在这里。
	/src
	   /org/myapp/
		  /action
		  /data
		     /SqlMapConfig.xml ← MyBatis配置文件在这里，包括映射器类，XML配置，XML映射文件。
			 /BlogMapper.java
			 /BlogMapper.xml
		  /model
		  /service
		  /view
	   /properties	  			← 在你XML中配置的属性文件在这里。
	/test
      /org/myapp/
		  /action
		  /data
		     /SqlMapConfig.xml
			 /BlogMapper.java
			 /BlogMapper.xml
		  /model
		  /service
		  /view
	   /properties
    /web
	  /WEB-INF
	    /web.xml
```

> [!note] 三条结构约定
> 1. **`SqlMapConfig.xml` 放在 `/data` 包下**，与 Mapper 接口（`BlogMapper.java`）和映射文件（`BlogMapper.xml`）**同目录** —— 这样 `BlogMapper.xml` 能被自动发现。
> 2. `properties` 文件**与配置分离**，通过 `properties` 元素的 `resource` 引入。
> 3. `/test` 目录**镜像 `/src` 结构**，测试用独立的 `SqlMapConfig.xml` 与独立 properties。

### 4.2 SqlSession 概述（原编号 2）

1. 使用 MyBatis 的**主要 Java 接口就是 `SqlSession`**。可以使用这个接口来**执行命令、获取映射器和管理事务**。
2. 创建链：`SqlSessionFactoryBuilder` → `SqlSessionFactory` → `SqlSession`。
3. `SqlSessionFactoryBuilder` 可以从 **XML 配置、注解或手动配置 Java** 来创建 `SqlSessionFactory`。

### 4.3 SqlSessionFactoryBuilder（原编号 3）

`SqlSessionFactoryBuilder` 有 **五个 `build()` 方法**，每一种都允许你从不同的资源中创建一个 `SqlSessionFactory`：

```java
SqlSessionFactory build(Reader reader)
SqlSessionFactory build(Reader reader, String environment)
SqlSessionFactory build(Reader reader, Properties properties)
SqlSessionFactory build(Reader reader, String env, Properties props)
SqlSessionFactory build(Configuration config)
```

| 要点 | 说明 |
|---|---|
| `reader` | `SqlMapConfig.xml` 文件的 `Reader` 实例 |
| 可选参数 | `environment` 和 `properties` |
| `environment` 的作用 | 决定加载哪种环境，**包括数据源和事务管理器** |
| `properties` 的作用 | MyBatis 会加载那些 properties，在配置文件中可使用它们（**`${propName}` 语法**） |
| 最后一个 `build(Configuration)` | 使用一个 `Configuration` 实例 |

```xml
<environments default="development">
	<environment id="development">
		<transactionManager type="JDBC">
		…
		<dataSource type="POOLED">
		…
	</environment>
	<environment id="production">
		<transactionManager type="EXTERNAL">
		…
		<dataSource type="JNDI">
		…
	</environment>
</environments>
```

- 上述有**两个可选的环境**：`development` 和 `production`。
- **如果你指定了一个不合法的 environment，你会得到错误提示。**
- 如果调用了**没有 environment 参数**的 build 方法，就使用**默认的 environment**（上例中是 `development`）。

**纯 Java 配置示例（原样保留）**：

```java
DataSource dataSource = BaseDataTest.createBlogDataSource();
TransactionFactory transactionFactory = new JdbcTransactionFactory();
Environment environment = new Environment("development", transactionFactory, dataSource);
Configuration configuration = new Configuration(environment);
configuration.setLazyLoadingEnabled(true);
configuration.setEnhancementEnabled(true);
// 注册别名
configuration.getTypeAliasRegistry().registerAlias(Blog.class);
configuration.getTypeAliasRegistry().registerAlias(Post.class);
configuration.getTypeAliasRegistry().registerAlias(Author.class);
configuration.addMapper(BoundBlogMapper.class);
configuration.addMapper(BoundAuthorMapper.class);
SqlSessionFactoryBuilder builder = new SqlSessionFactoryBuilder();
SqlSessionFactory factory = builder.build(configuration);
```

> [!note] `Configuration` 类的地位
> `Configuration` 类**包含你需要了解 `SqlSessionFactory` 实例的所有内容**，它有**所有配置的开关**。XML 里的每一个 `<setting>` 都能在这里找到对应的 setter。

> [!warning] 注意
> 示例中 `<environment id="production">` 里出现 `transactionManager type="EXTERNAL"` —— 但 2.9 节只列出了 **`JDBC` 与 `MANAGED`** 两种内建类型。**此处原文前后不一致**，如实标注：`EXTERNAL` 并非 MyBatis 标准内建事务管理器类型（标准写法应为 `MANAGED` 或自定义的 `TransactionFactory` 全限定名）。

### 4.4 SqlSessionFactory（原编号 4）

`SqlSessionFactory` 有 **六个方法**可以用来创建 `SqlSession` 实例。通常来说，**决定选择哪个方法的要素有三个**：

| 要素 | 问题 |
|---|---|
| **Transaction（事务）** | 你想为 session 使用事务，还是使用自动提交（通常意味着很多数据库和/或 JDBC 驱动没有事务）？ |
| **Connection（连接）** | 你想 MyBatis 获得**来自配置的数据源**的连接，还是**提供你自己定义的连接**？ |
| **Execution（执行）** | 你想 MyBatis **复用预处理语句**和/或**批量更新语句**（包括插入和删除）吗？ |

**重载的 `openSession()` 方法**：

```java
SqlSession openSession()
// 开启自动提交，传递"true"
SqlSession openSession(boolean autoCommit)
/*
	提供自定义的连接，传递一个Connection实例给connection参数
	注意没有覆盖同时设置Connection和autoCommit两者的方法，因为MyBatis会使用
	当前connection对象提供自动提交的设置
*/
SqlSession openSession(Connection connection)
SqlSession openSession(TransactionIsolationLevel level)
SqlSession openSession(ExecutorType execType, TransactionIsolationLevel level)
/*
	ExecutorType定义了3个值:
	ExecutorType.SIMPLE
	这个执行器类型不做特殊的事情。它为每个语句的执行创建一个新的预处理语句。
	ExecutorType.REUSE
	这个执行器类型会复用预处理语句。
	ExecutorType.BATCH
	这个执行器会批量执行所有更新语句，如果SELECT在它们中间执行还会标定它们是
*/
SqlSession openSession(ExecutorType execType)
SqlSession openSession(ExecutorType execType, boolean autoCommit)
SqlSession openSession(ExecutorType execType, Connection connection)
// 在运行时你可以使用它来自检MyBatis的配置
Configuration getConfiguration();
```

**默认 `openSession()`（无参）创建的 `SqlSession` 具有以下特性**：

1. **会开启一个事务**（也就是**不自动提交**）。
2. 连接对象会从**由活动环境配置的数据源实例**中得到。
3. 事务隔离级别将会使用**驱动或数据源的默认设置**。
4. **预处理语句不会被复用，也不会批量处理更新**。

| `ExecutorType` | 行为 |
|---|---|
| `SIMPLE` | 不做特殊的事情；为**每个语句的执行创建一个新的预处理语句** |
| `REUSE` | **复用预处理语句** |
| `BATCH` | **批量执行所有更新语句**；如果 SELECT 在它们中间执行还会标定它们是（需 flush） |

> [!warning] 最经典的坑：insert 后数据库里没有数据
> `openSession()` **默认不自动提交**。插入后不调用 `session.commit()` 就关闭，事务会回滚。
> 需要自动提交请用 `openSession(true)`。

> [!warning] 注意
> 原文注释「没有覆盖同时设置 `Connection` 和 `autoCommit` 两者的方法，因为 MyBatis 会使用当前 connection 对象提供自动提交的设置」。

### 4.5 SqlSession（原编号 5）

#### 4.5.1 能力概述（原编号 1）

`SqlSession` 可以：
1. **执行所有执行语句的方法**；
2. **提交或回滚事务**；
3. **获取映射器实例**。

#### 4.5.2 语句执行方法（原编号 2）

这些方法被用来执行定义在 SQL 映射的 XML 文件中的 `SELECT`、`INSERT`、`UPDATE` 和 `DELETE` 语句。它们都会自行解释，**每一句都使用语句的 ID 属性和参数对象**；参数可以是**原生类型（自动装箱或包装类）、JavaBean、POJO 或 Map**。

```java
Object selectOne(String statement, Object parameter) // 如果多于一个，或者没有返回(或返回了null)，那么就会抛出异常
List selectList(String statement, Object parameter)
int insert(String statement, Object parameter)
int update(String statement, Object parameter)
int delete(String statement, Object parameter)
```

- 上述语句也有**不带参数**的版本，如 `Object selectOne(String statement)`。
- **三个高级版本**，允许你**限制返回行数的范围**，或者**提供自定义结果控制逻辑**，这通常用于大量的数据集合：

```java
List selectList(String statement, Object parameter, RowBounds rowBounds)
void select(String statement, Object parameter, ResultHandler handler)
void select(String statement, Object parameter, RowBounds rowBounds, ResultHandler handler)
```

**`RowBounds`（分页）**：

```java
int offset = 100;
int limit = 25;
RowBounds rowBounds = new RowBounds(offset, limit);
```

- `RowBounds` 参数会告诉 MyBatis **略过指定数量的记录**，还**限制返回结果的数量**。`RowBounds` 类有一个构造方法来接收 `offset` 和 `limit`。
- **不同的驱动会实现这方面的不同级别的效率。对于最佳的表现，使用结果集类型的 `SCROLL_SENSITIVE` 或 `SCROLL_INSENSITIVE`（只要不是 `FORWARD_ONLY`）**。

> [!warning] RowBounds 是「内存分页」
> `RowBounds` 是先把全部结果查出来再在**内存里跳过/截断**，**不是**数据库层面的 `LIMIT`。大数据集下性能很差 —— 真正分页请用 SQL 的 `limit/offset` 或分页插件。

**`ResultHandler`（逐行处理）**：

```java
public interface ResultHandler {
	void handleResult(ResultContext context);
}
```

- `ResultHandler` 参数允许你**按你喜欢的方式处理每一行**：可以添加到 List 中、创建 Map、Set，或**抛出每个结果而不是只保留总计**。
- `ResultContext` 参数给你访问结果对象本身的方法；大量结果对象被创建时，你可以使用**布尔返回值的 `stop()` 方法**来停止 MyBatis 加载更多的结果。

```java
private class MapResultHandler implements ResultHandler {
	private final Map mappedResults = new HashMap();

	@Override
	public void handleResult(ResultContext context) {
		Map map = (Map) context.getResultObject();
		mappedResults.put(map.get("key"), map.get("value"));
	}

	public Map getMappedResults() {
		return mappedResults;
	}

}
MapResultHandler handler = new MapResultHandler();
sqlSession.select(xxx,handler);
```

| 手段 | 用途 | 注意 |
|---|---|---|
| `RowBounds(offset, limit)` | 限制返回行数范围 | 内存分页，配合 `SCROLL_*` 结果集类型 |
| `ResultHandler` | 流式逐行处理 | 可用 `context.stop()` 提前终止，避免全量加载进内存 |

#### 4.5.3 事务控制方法（原编号 3）

**控制事务范围有四个方法**。当然，**如果你已经选择了自动提交，或你正在使用外部事务管理器，这就没有任何效果了**；如果你正在使用 JDBC 事务 `Connection` 实例来控制，那么这四个方法就会派上用场：

```java
void commit()
void commit(boolean force)
void rollback()
void rollback(boolean force)
```

#### 4.5.4 确保 SqlSession 被关闭（原编号 4）

```java
void close()
```

> [!warning] 最重要的事
> **你必须保证的最重要的事情是：你要关闭所打开的任何 session。使用 `try-finally`。**

### 4.6 SelectBuilder

> [!abstract] 本节定位
> 有时必须在 **Java 代码**中创建 SQL 语句的字符串。这种情况下 MyBatis 有另外一种特性来帮助你，减少典型的**加号、引号、新行、格式化问题**，以及**嵌入条件来处理多余的逗号或 AND**，使 SQL 结尾时看起来**很像 Java 代码而不是 SQL 语句**。

#### 4.6.1 SelectBuilder 的秘密（原编号 2）

- `SelectBuilder` 使用了 **静态引入 + `ThreadLocal` 变量**的组合，来开启简洁的语法，可以很容易地用条件进行隔行扫描，而且**为你保护所有 SQL 的格式**。
- 需要静态引入：

```java
import static org.mybatis.jdbc.SelectBuilder.*;
```

```java
public String selectBlogsSql() {
	BEGIN(); // Clears ThreadLocal variable
	SELECT("*");
	FROM("BLOG");
	return SQL();
}
```

**复杂实例（原样保留）**：

```java
private String selectPersonSql() {
	BEGIN(); // Clears ThreadLocal variable
	SELECT("P.ID, P.USERNAME, P.PASSWORD, P.FULL_NAME");
	SELECT("P.LAST_NAME, P.CREATED_ON, P.UPDATED_ON");
	FROM("PERSON P");
	FROM("ACCOUNT A");
	INNER_JOIN("DEPARTMENT D on D.ID = P.DEPARTMENT_ID");
	INNER_JOIN("COMPANY C on D.COMPANY_ID = C.ID");
	WHERE("P.ID = A.ID");
	WHERE("P.FIRST_NAME like ?");
	OR();
	WHERE("P.LAST_NAME like ?");
	GROUP_BY("P.ID");
	HAVING("P.LAST_NAME like ?");
	OR();
	HAVING("P.FIRST_NAME like ?");
	ORDER_BY("P.ID");
	ORDER_BY("P.FULL_NAME");
	return SQL();
}
```

> [!note] 返回值
> 它返回的是**拼接好的、使用绑定变量的 SQL 字符串**。

#### 4.6.2 条件 where（原编号 3）

```java
private String selectPersonLike(Person p){
	BEGIN(); // Clears ThreadLocal variable
	SELECT("P.ID, P.USERNAME, P.PASSWORD, P.FIRST_NAME,
	P.LAST_NAME");
	FROM("PERSON P");
	if (p.id != null) {
		WHERE("P.ID like #{id}");
	}
	if (p.firstName != null) {
		WHERE("P.FIRST_NAME like #{firstName}");
	}
	if (p.lastName != null) {
		WHERE("P.LAST_NAME like #{lastName}");
	}
	ORDER_BY("P.LAST_NAME");
	return SQL();
}
```

> [!note] 这就是「Java 版动态 SQL」
> 用 `if` + `WHERE(...)` 直接代替 XML 的 `<if>`；好处是**保证不会出现重复的 "AND" 和 "WHERE"**。

#### 4.6.3 BEGIN() / RESET()（原编号 4）

- **`BEGIN()` 方法清理 `ThreadLocal` 变量**，来确保你不会不小心执行了前面的状态；
- **`SQL()` 方法会基于这些调用，从最后一次调用 `BEGIN()` 开始组装你的 SQL 语句**；
- `BEGIN()` 有一个称为 **`RESET()`** 的代替方法。

#### 4.6.4 SelectBuilder API 全表（原编号 5）

| 方法 | 含义 | 可多次调用 |
|---|---|---|
| `SELECT(String)` | 开始或附加一个 `SELECT` 子句；参数会被**追加**在 SELECT 子句后面。参数通常是**逗号分隔的列名列表和别名** | 是 |
| `SELECT_DISTINCT(String)` | 同 `SELECT`，但在生成的查询语句中**添加 `DISTINCT` 关键字** | 是 |
| `FROM(String)` | 开始或附加一个 `FROM` 子句；参数通常是**表名或别名** | 是 |
| `JOIN(String)` | 附加 JOIN 子句 | — |
| `INNER_JOIN(String)` | 附加 `INNER JOIN` 子句 | — |
| `LEFT_OUTER_JOIN(String)` | 附加 `LEFT OUTER JOIN` 子句 | — |
| `RIGHT_OUTER_JOIN(String)` | 附加 `RIGHT OUTER JOIN` 子句 | — |
| `WHERE(String)` | 添加一个新的 `WHERE` 条件子句，**由 AND 自动串联起来**；使用 `OR()` 方法来分隔 OR 条件 | 是 |
| `OR()` | 使用 **OR** 来分隔当前 WHERE 子句的条件 | 是（**但一行上多次调用会生成不稳定的 SQL**） |
| `GROUP_BY(String)` | 附加一个新的 `GROUP BY` 子句，**由逗号自动串联** | 是 |
| `HAVING(String)` | 附加一个新的 `HAVING` 条件子句，**由 AND 自动串联**；使用 `OR()` 分隔 OR 条件 | 是 |
| `ORDER_BY(String)` | 附加一个新的 `ORDER BY` 子句，**由逗号串联** | 是 |
| `BEGIN()` / `RESET()` | 清理 `ThreadLocal` 状态 | 每次拼 SQL 前必调 |
| `SQL()` | 从最后一次 `BEGIN()` 开始组装并返回完整 SQL | 最后调用 |

> [!warning] `OR()` 的坑
> 原文明确提示：`OR()` 可以被多次调用，**但是在一行上多次调用会生成不稳定的 SQL**。

### 4.7 SqlBuilder

1. 和 `SelectBuilder` 相似，MyBatis 也包含一个**一般性的 `SqlBuilder`**。它包含 `SelectBuilder` 的**所有方法**，**还有构建 insert、update 和 delete 的方法**。
2. 需要静态引入：

```java
import static org.mybatis.jdbc.SqlBuilder.*;
```

#### 4.7.1 SqlBuilder 新增 API（原编号 3）

| 方法 | 含义 |
|---|---|
| `DELETE_FROM(String)` | 开始一个 **delete** 语句，要指定删除的表。**通常它后面要跟着一个 `WHERE` 语句！** |
| `INSERT_INTO(String)` | 开始一个 **insert** 语句，要指定插入的表。**后面要跟着一个或多个 `VALUES()` 调用** |
| `VALUES(String,String)` | 附加到 insert 语句后。**第一个参数是要插入的列名，第二个参数是要插入的值** |
| `UPDATE(String)` | 开始一个 **update** 语句，要指定更新的表。**后面要跟着一个或多个 `SET()` 调用，通常需要一个 `WHERE()` 调用** |
| `SET(String)` | 为更新语句附加 **"set" 内容的列表** |

#### 4.7.2 示例（原编号 4，原样保留）

```java
public String deletePersonSql() {
	BEGIN(); // Clears ThreadLocal variable
	DELETE_FROM("PERSON");
	WHERE("ID = ${id}");
	return SQL();
}

public String insertPersonSql() {
	BEGIN(); // Clears ThreadLocal variable
	INSERT_INTO("PERSON");
	VALUES("ID, FIRST_NAME", "${id}, ${firstName}");
	VALUES("LAST_NAME", "${lastName}");
	return SQL();
}

public String updatePersonSql() {
	BEGIN(); // Clears ThreadLocal variable
	UPDATE("PERSON");
	SET("FIRST_NAME = ${firstName}");
	WHERE("ID = ${id}");
	return SQL();
}
```

> [!warning] 注意 `${}` 的使用
> `SqlBuilder` 的三个示例里用的都是 `${id}` / `${firstName}` 形式的**字符串替换**（因为 builder 生成的是 SQL 文本，最终由 MyBatis 解析）。这与 3.7 节的注入风险一致：**外部传入的值仍应用 `#{}`**；本资料示例使用 `${}` 仅为演示拼接。

> [!info] 版本提示
> `SelectBuilder` / `SqlBuilder` 是 **MyBatis 3.0.x 时代的 API**（对应本文使用的 `mybatis-3.0.5.jar`），在 MyBatis 3.2+ 已被 `SQL` 类（`org.apache.ibatis.jdbc.SQL`）取代。复习时按「旧 API 已淘汰、新代码用 `SQL` 类」理解。

> [!question] 自测（第四部分）
> 1. `SqlSessionFactoryBuilder` 有几个 `build()`？分别接受什么？
> 2. 默认 `openSession()` 的四个特性？
> 3. `RowBounds` 是物理分页还是逻辑分页？
> 4. `ResultHandler` 如何提前终止加载？
> 5. `BEGIN()` 的作用是什么？

---

## 第五部分 MyBatis-Spring 集成

> [!abstract] 本部分主线
> MyBatis-Spring 解决三件事：**① 把 `SqlSessionFactory` 变成 **Spring** Bean（`SqlSessionFactoryBean`）② 把 MyBatis [[事务]]交给 Spring 的 `DataSourceTransactionManager` ③ 用 `SqlSessionTemplate`（线程安全）和 `MapperFactoryBean`/`MapperScannerConfigurer`（**动态代理**）让 DAO 层零实现代码。**

> [!warning] 语料缺失说明
> 原文 MyBatis-Spring 部分**直接从 `2.2 快速创建` 开始**，`2.1` 之前的章节（以及 `3.1`）在语料中**缺失**，此处如实标注，不编造。

### 5.1 快速创建（原编号 2.2）

要和 Spring 一起使用 MyBatis，你需要在 Spring 应用上下文中定义**至少两样东西**：

1. **一个 `SqlSessionFactory`**
2. **至少一个数据映射器类**

在 MyBatis-Spring 中，**`SqlSessionFactoryBean` 是用于创建 `SqlSessionFactory` 的**：

```xml
<bean id="sqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
	<property name="dataSource" ref="dataSource" />
</bean>
```

相同的 Java 代码：

```java
SqlSessionFactoryBean factoryBean = new SqlSessionFactoryBean();
SqlSessionFactory sessionFactory = factoryBean.getObject();
```

假设你有一个如下编写的数据映射器类：

```java
public interface UserMapper {
	@Select("SELECT * FROM user WHERE id = #{userId}")
	User getUser(@Param("userId") String userId);
}
```

那么可以使用 `MapperFactoryBean`，把接口加入到 Spring 中：

```xml
<bean id="userMapper" class="org.mybatis.spring.mapper.MapperFactoryBean">
	<property name="mapperInterface" value="org.mybatis.spring.sample.mapper.UserMapper" />
	<property name="sqlSessionFactory" ref="sqlSessionFactory" />
</bean>
```

一旦配置好，你可以**用注入其它任意 Spring bean 的相同方式直接注入映射器**到你的 business/service 对象中：

```java
public class FooServiceImpl implements FooService {
	private UserMapper userMapper;
	public void setUserMapper(UserMapper userMapper) {
		this.userMapper = userMapper;
	}
	public User doSomeBusinessStuff(String userId) {
		// 调用MyBatis数据方法现在只需一行代码：
		return this.userMapper.getUser(userId);
	}
}
```

> [!note] `MapperFactoryBean` 替你做的三件事
> 1. **`MapperFactoryBean` 处理 `SqlSession` 的创建和关闭**。
> 2. 如果使用了 Spring 的事务，那么**当事务完成时，session 将会提交或回滚**。
> 3. **任何异常都会被翻译成 Spring 的 `DataAccessException` 异常** —— 这就是 MyBatis 的 `PersistenceException` 到 Spring 异常体系的桥接。

### 5.2 SqlSessionFactoryBean 的属性（原编号 3.2）

1. `SqlSessionFactory` 有**一个必须的属性** —— **JDBC 的 `DataSource`**。这可以是任意的 `DataSource`，其配置应该和其它 Spring 数据库连接是一样的。
2. 一个通用的属性是 **`configLocation`**，它是用来**指定 MyBatis 的 XML 配置文件路径**的。

> [!warning] 关键限制（必考反直觉结论）
> **在 Spring 中使用 MyBatis，除 `settings` 和 `typeAliases` 元素之外，其他元素将会失效。**
> 即：`<environments>`、`<transactionManager>`、`<dataSource>`、`<properties>` 等在 Spring 里配了**也不生效**（数据源和事务交给 Spring 管）。
> （整合示例处又补充表述为：「类似属性只有在单独使用 MyBatis 时起作用，即通过 `sqlSessionFactoryBuilder.build` 方法创建 `SqlSessionFactory` 时」—— 与此处表述一致，不矛盾。）

3. 使用 **`mapperLocations`** 属性指定 **XML 格式的映射器配置文件**：

```xml
<bean id="testSqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
    <property name="configLocation" value="classpath:configuration.xml" />
	<property name="mapperLocations" value="classpath*:sample/config/mappers/**/*.xml" />
    <property name="dataSource" ref="testDataSource" />
</bean>
```

| 属性 | 是否必需 | 说明 |
|---|---|---|
| `dataSource` | **必需** | 任意 `DataSource`，与 Spring 其它数据库连接配置方式相同 |
| `configLocation` | 可选 | MyBatis XML 配置文件路径；仅 `settings`、`typeAliases` 生效 |
| `mapperLocations` | 可选 | XML 映射器文件位置，支持 `classpath*` 与 `**/*.xml` 通配 |
| `transactionFactoryClass` | 可选 | 见 5.3.2 容器管理事务 |

### 5.3 事务（原编号 4）

1. **一个使用 MyBatis-Spring 的主要原因是它允许 MyBatis 参与到 Spring 的事务管理中**。而不是给 MyBatis 创建一个新的特定的事务管理器，MyBatis-Spring **利用了存在于 Spring 中的 `DataSourceTransactionManager`**。
2. 一旦 Spring 的 `PlatformTransactionManager` 配置好了，你可以在 Spring 中以你通常的做法来配置事务。**`@Transactional` 注解和 AOP 样式的配置都是支持的**。
3. **在事务处理期间，一个单独的 `SqlSession` 对象将会被创建和使用。当事务完成时，这个 session 会以合适的方式提交或回滚。**
4. 一旦事务创建之后，**MyBatis-Spring 将会透明地管理事务**。

> [!warning] 事务期间禁止手动提交
> 原文：在事务处理期间**「不能够手动 commit 或 rollback 事务，否则抛出异常」**。

#### 5.3.1 标准配置（原编号 4.1）

要开启 Spring 的事务处理，在 Spring 的 XML 配置文件中简单创建一个 `DataSourceTransactionManager` 对象：

```xml
<bean id="transactionManager" class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
	<property name="dataSource" ref="dataSource" />
</bean>
```

> [!warning] 易错点
> **为事务管理器指定的 `DataSource` 必须和用来创建 `SqlSessionFactoryBean` 的是同一个数据源，否则事务管理器就无法工作了。**
> 这是最经典的「`@Transactional` 不回滚」原因 —— 两个 bean 引用了不同数据源。

#### 5.3.2 容器管理事务（原编号 4.2）

如果你正使用一个 **J2EE 容器**，应该如下配置：

```xml
<tx:jta-transaction-manager />
```

- Spring 会自动使用**任意存在的容器事务**，在上面**附加一个 `SqlSession`**。
- 如果没有开始事务，或者需要基于事务配置，Spring 会**开启一个新的容器管理事务**。
- 如果你想使用 **CMT**，而不想使用 Spring 的事务管理，你就必须配置 `SqlSessionFactoryBean` 来使用**基本的 MyBatis 的 `ManagedTransactionFactory`**，而不是其它任意的 Spring 事务管理器：

```xml
<bean id="sqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
	<property name="dataSource" ref="dataSource" />
	<property name="transactionFactoryClass" value="org.apache.ibatis.transaction.managed.ManagedTransactionFactory" />
</bean>
```

#### 5.3.3 编程式事务管理（原编号 4.3）

1. 当使用 MyBatis-Spring 时，bean 将会使用 **Spring 管理的 `SqlSession` 或映射器**来注入。**你不能在 Spring 管理的 `SqlSession` 上调用 `SqlSession.commit()`、`SqlSession.rollback()` 或 `SqlSession.close()` 方法。**
2. **如果这样做了，就会抛出 `UnsupportedOperationException` 异常。**
3. **无论连接是否设置为自动提交，`SqlSession` 数据方法的执行或在 Spring 事务之外任意调用映射器方法都将会自动被提交。**
4. 如果你想编程式地控制事务，可以如下：

```java
public class BankServiceImpl implements BankService {
	private UserMapper userMapper;
	private TransactionDefinition txDefinition;
	private PlatformTransactionManager txManager;

	public boolean transfer(Long fromId， Long toId， double amount) {
		TransactionStatus txStatus = txManager.getTransaction(txDefinition);
		boolean result = false;
		try {
			userMapper.insertUser(user)
			txManager.commit(txStatus);
		} catch (Exception e) {
			result = false;
			txManager.rollback(txStatus);
			System.out.println("Transfer Error!");
		}
		return result;
	}
}
```

配置文件：

```xml
<bean id="bankService" class="footmark.spring.core.tx.programmatic.origin.BankServiceImpl">
<property name="userMapper" ref="userMapper"/>
<property name="txManager" ref="transactionManager"/>
<property name="txDefinition">
	<bean class="org.springframework.transaction.support.DefaultTransactionDefinition">
		<property name="propagationBehaviorName" value="PROPAGATION_REQUIRED"/>
	</bean>
</property>
</bean>
```

- 其中的代码 `userMapper.insertUser(user);` 也可以换成和 `sqlSession` 有关的调用。

| 事务方式 | 配置手段 | 备注 |
|---|---|---|
| 声明式 | `@Transactional` 注解 / AOP 配置 | 推荐 |
| 容器管理（J2EE/CMT） | `<tx:jta-transaction-manager />`；纯 CMT 时用 `ManagedTransactionFactory` | 容器托管 |
| 编程式 | `PlatformTransactionManager` + `TransactionDefinition` | 需要精细控制时用 |

> [!warning] 原文代码笔误标注（三处）
> 1. `transfer(Long fromId， Long toId， double amount)` 中使用了**全角逗号「，」**，Java 源码中应为半角 `,`。
> 2. `userMapper.insertUser(user)` **缺少分号**。
> 3. 方法中声明的 `fromId`、`toId`、`amount` **三个参数在方法体内完全未被使用**，方法也没有返回 `true` 的路径 —— 此为原文示例代码不完整，如实标注。

### 5.4 使用 SqlSession（原编号 5）

- 使用 MyBatis-Spring 之后，**你不再需要直接使用 `SqlSessionFactory` 了**，因为你的 bean 可以通过**一个线程安全的 `SqlSession`** 来注入，基于 Spring 的事务配置来**自动提交、回滚、关闭 session**。

#### 5.4.1 SqlSessionTemplate（原编号 5.1）

1. **`SqlSessionTemplate` 是 MyBatis-Spring 的核心**。这个类负责**管理 MyBatis 的 `SqlSession`、调用 MyBatis 的 SQL 方法、翻译异常**。
2. **`SqlSessionTemplate` 是线程安全的，可以被多个 DAO 所共享使用**。
3. 它是 **Spring 对 `SqlSession` 的替换**，因为默认的 MyBatis 使用 `DefaultSqlSession`，而 `DefaultSqlSession`：
   - **不能参与到 Spring 事务中**；
   - **也不能被注入**；
   - 因为它是**线程不安全的**。
4. 当调用 SQL 方法时（包含从映射器 `getMapper()` 方法返回的方法），**`SqlSessionTemplate` 将会保证使用的 `SqlSession` 是和当前 Spring 的事务相关的**。此外，它**管理 session 的生命周期，包含必要的关闭、提交或回滚操作**。

**配置**：

```xml
<bean id="sqlSession" class="org.mybatis.spring.SqlSessionTemplate">
	<constructor-arg index="0" ref="sqlSessionFactory" />
</bean>
```

**DAO**：

```java
public class UserDaoImpl implements UserDao {
	private SqlSession sqlSession;
	public void setSqlSession(SqlSession sqlSession) {
		this.sqlSession = sqlSession;
	}
	public User getUser(String userId) {
		return (User) sqlSession.selectOne("org.mybatis.spring.sample.mapper.UserMapper.getUser", userId);
	}
}
```

**注入 `SqlSessionTemplate`**：

```xml
<bean id="userDao" class="org.mybatis.spring.sample.dao.UserDaoImpl">
	<property name="sqlSession" ref="sqlSession" />
</bean>
```

5. `SqlSessionTemplate` 有**一个使用 `ExecutorType` 作为参数的构造方法**。这允许你用来创建对象，比如，**一个批量 `SqlSession`**：

```xml
<bean id="sqlSession" class="org.mybatis.spring.SqlSessionTemplate">
	<constructor-arg index="0" ref="sqlSessionFactory" />
	<constructor-arg index="1" value="BATCH" />
</bean>
```

你所有的语句可以批量操作：

```java
public void insertUsers(User[] users) {
	SqlSession sqlSession = getSqlSession();
	for (User user : users) {
		sqlSession.insert("org.mybatis.spring.sample.mapper.UserMapper.insertUser", user);
	}
}
```

| 对比 | `DefaultSqlSession`（原生） | `SqlSessionTemplate`（Spring） |
|---|---|---|
| 线程安全 | **否** | **是**，可被多个 DAO 共享 |
| 能否参与 Spring 事务 | **否** | **是** |
| 能否被 Spring 注入 | **否** | 是 |
| 生命周期管理 | 手工 `open/close/commit` | 自动关闭/提交/回滚 |
| 构造参数 | `ExecutorType` / `autoCommit` / `Connection` | `SqlSessionFactory` + 可选 `ExecutorType` |

> [!warning] `BATCH` 模式下必须注意
> 用 `ExecutorType.BATCH` 时，语句会被攒起来直到 `flushStatements`；**在 Spring 事务外调用会自动提交**，事务内则由事务提交触发 flush。

#### 5.4.2 SqlSessionDaoSupport（原编号 5.2）

1. **`SqlSessionDaoSupport` 是一个抽象的支持类，用来为你提供 `SqlSession`。调用 `getSqlSession()` 方法你会得到一个 `SqlSessionTemplate`。**

```java
public class UserDaoImpl extends SqlSessionDaoSupport implements UserDao {
	public User getUser(String userId) {
		return (User) getSqlSession().selectOne("org.mybatis.spring.sample.mapper.UserMapper.getUser", userId);
	}
}
```

2. 配置：

```xml
<bean id="userDaoImpl3" class="com.xxt.ibatis.dbcp.dao.impl.UserDaoImpl3">
   <!--注入SqlSessionTemplate实例 -->
   <property name="sqlSessionTemplate" ref="sqlSessionTemplate" />
   <!--也可直接注入SqlSessionFactory实例，二者都指定时，SqlSessionFactory失效 -->
   <!-- <property name="sqlSessionFactory" ref="sqlSessionFactory" />
	-->
</bean>
```

> [!warning] 原文标题与类名不一致
> 本节标题原文写作 **`SqlSessionSupport`**，但正文与代码使用的类名是 **`SqlSessionDaoSupport`**。以 `SqlSessionDaoSupport` 为准。

> [!note] 注入二选一
> `sqlSessionTemplate` 与 `sqlSessionFactory` **二者都指定时，`SqlSessionFactory` 失效**（即 `SqlSessionTemplate` 优先）。

### 5.5 注入映射器（原编号 6）

- MyBatis-Spring 提供了一个**动态代理的实现：`MapperFactoryBean`**。这个类可以让你**直接注入数据映射器接口**到你的 service 层 bean 中。
- 当使用映射器时，**就如同调用 DAO 一样调用它们就可以了**，但是**你不需要编写任何 DAO 实现的代码**，因为 **MyBatis-Spring 将会为你创建代理**。

#### 5.5.1 MapperFactoryBean（原编号 6.1）

```xml
<bean id="userMapper" class="org.mybatis.spring.mapper.MapperFactoryBean">
	<property name="mapperInterface" value="org.mybatis.spring.sample.mapper.UserMapper" />
	<property name="sqlSessionFactory" ref="sqlSessionFactory" />
	<!--也可直接注入SqlSessionFactory实例，二者都指定时，SqlSessionFactory失效 -->
	<!-- <property name="sqlSessionTemplate" ref="sqlSessionTemplate" /> -->
</bean>
```

- **`MapperFactoryBean` 创建的代理类实现了 `UserMapper` 接口**，并且注入到应用程序中。
- 因为**代理创建在运行时环境中**，那么**指定的映射器必须是一个接口，而不是一个具体的实现类**。
- 如果 `UserMapper` 有一个对应的 MyBatis 的 XML 映射器文件，**如果 XML 文件在类路径的位置和映射器类相同时，它会被 `MapperFactoryBean` 自动解析**。**没有必要在 MyBatis 配置文件中去指定映射器，除非映射器的 XML 文件在不同的类路径下。**
- 直接在 business/service 对象中以和注入任意 Spring bean 的相同方式直接注入映射器：

```xml
<bean id="fooService" class="org.mybatis.spring.sample.mapper.FooServiceImpl">
	<property name="userMapper" ref="userMapper" />
</bean>
```

```java
public class FooServiceImpl implements FooService {
	private UserMapper userMapper;
	public void setUserMapper(UserMapper userMapper) {
		this.userMapper = userMapper;
	}
	public User doSomeBusinessStuff(String userId) {
		return this.userMapper.getUser(userId);
	}
}
```

> [!warning] 原文注释笔误
> 上面 bean 注释写「也可直接注入 `SqlSessionFactory` 实例，二者都指定时，`SqlSessionFactory` 失效」，但紧跟的示例代码是 `sqlSessionTemplate`。按 5.4.2 的同样表述，**应为「二者都指定时 `SqlSessionFactory` 失效」**（即 `sqlSessionTemplate` 优先）。原文两处注释文字相同而被注释的属性不同，如实标注。

#### 5.5.2 MapperScannerConfigurer（原编号 6.2）

1. **没有必要在 Spring 的 XML 配置文件中注册所有的映射器**。相反，你可以使用一个 `MapperScannerConfigurer`，它将会**查找类路径下的映射器并自动将它们创建成 `MapperFactoryBean`s**。

```xml
<bean class="org.mybatis.spring.mapper.MapperScannerConfigurer">
	<property name="basePackage" value="org.mybatis.spring.sample.mapper" />
</bean>
```

- **`basePackage` 属性是让你为映射器接口文件设置基本的包路径**。你可以使用**分号或逗号**作为分隔符设置**多于一个的包路径**。
- **每个映射器将会在指定的包路径中递归地被搜索到。**

2. **`MapperScannerConfigurer` 支持过滤由指定的创建接口或注解创建映射器**：

| 属性 | 含义 |
|---|---|
| `annotationClass` | 指定了**要寻找的注解名称** |
| `markerInterface` | 指定了**要寻找的父接口** |

- 如果两者都被指定了，**加入到接口中的映射器会匹配两种标准**。
- **默认情况下，这两个属性都是 `null`**，所以在基包中给定的**所有接口可以作为映射器加载**。
- **如果上述两个属性都指定了的话，那么 `MapperScannerConfigurer` 将取它们的并集，而不是交集。**

> [!warning] 反直觉结论（必考）
> `annotationClass` + `markerInterface` **同时指定时取并集（union），不是交集**。这与很多人的直觉相反。

3. **没有必要去指定 `SqlSessionFactory` 或 `SqlSessionTemplate`**，因为 `MapperScannerConfigurer` 将会创建 `MapperFactoryBean`，**之后自动装配**。
4. **但是，如果你使用了一个以上的 `DataSource`（因此也是多个的 `SqlSessionFactory`），那么自动装配可能会失效**。这种情况下，你可以使用 `sqlSessionFactory` 或 `sqlSessionTemplate` 属性来设置正确的工厂/模板：

```xml
<bean class="org.mybatis.spring.mapper.MapperScannerConfigurer">
	<property name="basePackage" value="org.mybatis.spring.sample.mapper" />
	<property name="sqlSessionFactory" ref="sqlSessionFactory" />
</bean>
```

| 方式 | 配置量 | 适用 |
|---|---|---|
| 逐个 `MapperFactoryBean` | 每个 Mapper 一个 bean | Mapper 少、需精细控制 |
| `MapperScannerConfigurer` | 一行 `basePackage` | Mapper 多（推荐）；多数据源时需显式指定 `sqlSessionFactory` |

### 5.6 整合实例（eg：一个整合的例子）

> [!tip] 定位
> 这是一份 **MyBatis 3.0.5 + mybatis-spring-1.0.1 + c3p0 + 注解式 Mapper** 的完整落地样例，按 1→9 步走一遍就能复现。

#### 5.6.1 依赖 JAR（第 1 步）

下载 **mybatis-3.0.5.jar** 和 **mybatis-spring-1.0.1.jar** 两个 JAR 包。

#### 5.6.2 全局配置文件 configuration.xml（第 2 步）

使用 MyBatis 必须有全局配置文件 `configuration.xml`，来配置 MyBatis 的缓存、延迟加载等一系列属性。

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration
    PUBLIC "-//ibatis.apache.org//DTD Config 3.0//EN"
    "http://ibatis.apache.org/dtd/ibatis-3-config.dtd">
<configuration>
    <settings>
         <!-- 全局映射器启用缓存 -->
        <setting name="cacheEnabled" value="true" />
                <!-- 查询时，关闭关联对象即时加载以提高性能 -->
        <setting name="lazyLoadingEnabled" value="true" />
                <!-- 设置关联对象加载的形态，此处为按需加载字段(加载字段由SQL指定)，不会加载关联表的所有字段，以提高性能 -->
        <setting name="aggressiveLazyLoading" value="false" />
                <!-- 对于未知的SQL查询，允许返回不同的结果集以达到通用的效果 -->
        <setting name="multipleResultSetsEnabled" value="true" />
                <!-- 允许使用列标签代替列名 -->
        <setting name="useColumnLabel" value="true" />
                <!-- 允许使用自定义的主键值(比如由程序生成的UUID 32位编码作为键值)，数据表的PK生成策略将被覆盖 -->
        <setting name="useGeneratedKeys" value="true" />
                <!-- 给予被嵌套的resultMap以字段-属性的映射支持 -->
        <setting name="autoMappingBehavior" value="FULL" />
                <!-- 对于批量更新操作缓存SQL以提高性能  -->
        <setting name="defaultExecutorType" value="BATCH" />
                <!-- 数据库超过25000秒仍未响应则超时 -->
        <setting name="defaultStatementTimeout" value="25000" />
    </settings>
        <!-- 全局别名设置，在映射文件中只需写别名，而不必写出整个类路径  -->
    <typeAliases>
         <typeAlias alias="TestBean"
        type="com.wotao.taotao.persist.test.dataobject.TestBean" />
    </typeAliases>
        <!-- 非注解的sql映射文件配置，如果使用mybatis注解，该mapper无需配置，但是如果mybatis注解中包含@resultMap注解，则mapper必须配置，
		给resultMap注解使用 -->
    <mappers>
        <mapper resource="persist/test/orm/test.xml" />
    </mappers>
</configuration>
```

| 实例中的 setting | 值 | 与 2.3 默认值的差异 |
|---|---|---|
| `cacheEnabled` | `true` | 同默认 |
| `lazyLoadingEnabled` | `true` | 同默认 |
| `aggressiveLazyLoading` | **`false`** | **默认 `true`，此处显式关掉** |
| `multipleResultSetsEnabled` | `true` | 同默认 |
| `useColumnLabel` | `true` | 同默认 |
| `useGeneratedKeys` | `true` | 同默认 |
| `autoMappingBehavior` | **`FULL`** | **默认 `PARTIAL`，此处放开** |
| `defaultExecutorType` | **`BATCH`** | **默认 `SIMPLE`，此处改批量** |
| `defaultStatementTimeout` | `25000` | 默认 `null`（不设置） |

> [!warning] 三处需注意
> 1. DOCTYPE 用的是 **`-//ibatis.apache.org//DTD Config 3.0//EN`**（老域名），与 1.1 节的 **`-//mybatis.org//DTD Config 3.0//EN`** 不同 —— 两者都是 MyBatis 3.0 时期可用的 DTD 声明，**原文前后不一致**，如实标注。
> 2. 注释「数据库超过 **25000 秒**仍未响应则超时」与 `defaultStatementTimeout` 的**毫秒**语义冲突，应为 **25000 毫秒（25 秒）**。
> 3. 本例配置了 `<mappers>`，与 5.2 节「除 settings 和 typeAliases 之外其他元素失效」的表述**存在张力**；原文给出的理由是「如果 MyBatis 注解中包含 `@ResultMap` 注解，则 mapper 必须配置」。两条信息并存，如实标注。

#### 5.6.3 c3p0 数据源（第 3 步）

```xml
 <bean id="testDataSource" class="com.mchange.v2.c3p0.ComboPooledDataSource"
	destroy-method="close">
			<!-- 数据库驱动 -->
	<property name="driverClass" value="${db.driver.class}" />
			<!-- 连接URL串 -->
	<property name="jdbcUrl" value="${db.url}" />
			<!-- 连接用户名 -->
	<property name="user" value="${db.username}" />
			<!-- 连接密码 -->
	<property name="password" value="${db.password}" />
			<!-- 初始化连接池时连接数量为5个 -->
	<property name="initialPoolSize" value="5" />
			<!-- 允许最小连接数量为5个 -->
	<property name="minPoolSize" value="5" />
			<!-- 允许最大连接数量为20个 -->
	<property name="maxPoolSize" value="20" />
			<!-- 允许连接池最大生成100个PreparedStatement对象 -->
	<property name="maxStatements" value="100" />
			<!-- 连接有效时间，连接超过3600秒未使用，则该连接丢弃 -->
	<property name="maxIdleTime" value="3600" />
			<!-- 连接用完时，一次产生的新连接步进值为2 -->
	<property name="acquireIncrement" value="2" />
			<!-- 获取连接失败后再尝试10次，再失败则返回DAOException异常 -->
	<property name="acquireRetryAttempts" value="10" />
			<!-- 获取下一次连接时最短间隔600毫秒，有助于提高性能 -->
	<property name="acquireRetryDelay" value="600" />
			<!-- 检查连接的有效性 -->
	<property name="testConnectionOnCheckin" value="true" />
			<!-- 每个1200秒检查连接对象状态 -->
	<property name="idleConnectionTestPeriod" value="1200" />
			<!-- 获取新连接的超时时间为10000毫秒 -->
	<property name="checkoutTimeout" value="10000" />
</bean>
```

| c3p0 属性 | 值 | 含义 |
|---|---|---|
| `initialPoolSize` | `5` | 初始化连接池时连接数量 |
| `minPoolSize` | `5` | 允许最小连接数量 |
| `maxPoolSize` | `20` | 允许最大连接数量 |
| `maxStatements` | `100` | 池最大生成 100 个 `PreparedStatement` 对象 |
| `maxIdleTime` | `3600` | 连接超过 3600 秒未使用则丢弃 |
| `acquireIncrement` | `2` | 连接用完时，一次新产生连接的步进值 |
| `acquireRetryAttempts` | `10` | 获取连接失败后再尝试 10 次，再失败返回 `DAOException` |
| `acquireRetryDelay` | `600` | 获取下一次连接时最短间隔 600 毫秒 |
| `testConnectionOnCheckin` | `true` | 检查连接的有效性 |
| `idleConnectionTestPeriod` | `1200` | 每 1200 秒检查连接对象状态 |
| `checkoutTimeout` | `10000` | 获取新连接的超时时间 10000 毫秒 |

> [!info] 与 MyBatis 内建 `POOLED` 的对照
> c3p0 的 `maxPoolSize=20` 对应 MyBatis `POOLED` 的 `poolMaximumActiveConnections`（默认 10）；`idleConnectionTestPeriod=1200` 对应 `poolPingConnectionsNotUsedFor`（默认 0）+ `poolPingEnabled`（默认 false）。**用第三方连接池时，MyBatis 的 `POOLED` 相关参数不再起作用。**

#### 5.6.4 sessionFactory 配置（第 4 步）

```xml
<bean id="testSqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
    <property name="configLocation" value="classpath:configuration.xml" />
    <property name="dataSource" ref="testDataSource" />
</bean>
```

#### 5.6.5 定义映射器 Bean（第 5 步）

`sessionFactory` 已经产生了，**由于我们用的 MyBatis 3 的注解，因此 Spring 的 `sqlSessionTemplate` 也不用配置了**，`sqlSessionTemplate` 也不用注入到 `BaseDAO` 中；相应的，我们需要**配置一个映射器接口来对应 `sqlSessionTemplate`**，该映射器接口定义了你自己的接口方法，**具体实现不用关心**：

```xml
<bean id="testMapper" class="org.mybatis.spring.mapper.MapperFactoryBean">
    <property name="sqlSessionFactory" ref="testSqlSessionFactory" />
    <property name="mapperInterface" value="com.wotao.taotao.persist.test.mapper.TestMapper" />
</bean>
```

#### 5.6.6 定义自己的 Mapper 与 DAO（第 6 步）

##### 5.6.6.1 使用非注解方法时用 sqlSessionTemplate（第 6.1 步）

1. 需要在 `configuration.xml` 中配置 `mappers`。
2. 配置：

```xml
<bean id="sqlSessionTemplate" class="org.mybatis.spring.SqlSessionTemplate">
	<constructor-arg index="0" ref="sqlSessionFactory" />
</bean>
```

3. 配置 DAO：

```xml
<bean id="testBaseDAO" class="com.test.dao.TestBaseDAO">
	<property name="sqlSessionTemplate" ref="sqlSessionTemplate" />
</bean>
```

#### 5.6.7 Mapper 类的定义（第 7 步）

```java
/*
定义在该命名空间内允许使用内置缓存，最大值为512个对象引用，读写默认是开启的，缓存内省刷新时间为默认
3600000毫秒
*/
@CacheNamespace(size = 512)
public interface TestMapper {
	/*
	提供查询的SQL语句，如果你不用这个注解，你也可以直接使用
	@Select("select * from ....")注解，把查询SQL抽取到一个类里面，方便管理，同时复杂的SQL也容易操作，type = TestSqlProvider.class
	就是存放SQL语句的类，而method = "getSql"表示get接口方法需要到TestSqlProvider类的getSql方法中获取SQL语句。
	*/
    @SelectProvider(type = TestSqlProvider.class, method = "getSql")
	/*
	一些查询的选项开关，比如useCache = true表示本次查询结果被缓存以提高下次查询速度，flushCache = false表示下次查询时
	不刷新缓存，timeout = 10000表示查询结果缓存10000秒。
	*/
    @Options(useCache = true, flushCache = false, timeout = 10000)
	/*
	表示sql查询@Results是以@Result为元素的数组，@Result表示单条属性-字段的映射关系，如：@Result(id = true, property = "id", column = "test_id",
	javaType = String.class, jdbcType = JdbcType.VARCHAR)可以简写为：@Result(id = true, property = "id", column = "test_id")，id = true
	表示这个test_id字段是个PK，查询时mybatis会给予必要的优化，应该说数组中所有的@Result组成了单个记录的映射关系，而@Results则单个记录的集
	合。
	*/
    @Results(value = {
            @Result(id = true, property = "id", column = "test_id", javaType = String.class, jdbcType = JdbcType.VARCHAR),
            @Result(property = "testText", column = "test_text", javaType = String.class, jdbcType = JdbcType.VARCHAR) })
	// 全局限定别名，定义查询参数在sql语句中的位置不再是顺序下标0,1,2,3....的形式，而是对应名称，该名称就在这里定义。
    public TestBean get(@Param("id") String id);


    @SelectProvider(type = TestSqlProvider.class, method = "getByTestTextSql")
    @Options(useCache = true, flushCache = false, timeout = 10000)
	/*
	可以解决复杂的映射关系，包括resultMap嵌套，鉴别器discriminator等等。注意一旦你启用该注解，
	你将不得不在你的映射文件中配置你的resultMap，而value = "getByTestText"即为映射文件中的resultMap ID(注意此处的value = "getByTestText"，必
	须是在映射文件中指定命名空间路径)。@ResultMap在某些简单场合可以用@Results代替，但是复杂查询，比如联合、嵌套查询@ResultMap就会显得解耦方便
	更容易管理。
	定义的映射文件
	<?xml version="1.0" encoding="UTF-8" ?>
	<!DOCTYPE mapper
	PUBLIC "-//ibatis.apache.org//DTD Mapper 3.0//EN"
	"http://ibatis.apache.org/dtd/ibatis-3-mapper.dtd">
	<mapper namespace="com.wotao.taotao.persist.test.mapper.TestMapper">
		<resultMap id="getByTestText" type="TestBean">
			<id property="id" column="test_id" javaType="string" jdbcType="VARCHAR" />
			<result property="testText" column="test_text" javaType="string" jdbcType="VARCHAR" />
		</resultMap>
	</mapper>
	注意文件中的namespace路径必须是使用@resultMap的类路径，此处是TestMapper，
	文件中 id="getByTestText"必须和@resultMap中的value = "getByTestText"
	*/
    @ResultMap(value = "getByTestText")
    public List<TestBean> getByTestText(@Param("testText") String testText);

    @SelectProvider(type = TestSqlProvider.class, method = "getAllSql")
    @Options(useCache = true, flushCache = false, timeout = 10000)
    @Results(value = {
            @Result(id = true, property = "id", column = "test_id", javaType = String.class, jdbcType = JdbcType.VARCHAR),
            @Result(property = "testText", column = "test_text", javaType = String.class, jdbcType = JdbcType.VARCHAR) })
    public List<TestBean> getAll();

	// 用法和含义@SelectProvider一样，只不过是用来插入数据库而用的。
    @InsertProvider(type = TestSqlProvider.class, method = "insertSql")
    @Options(flushCache = true, timeout = 20000)
    public void insert(@Param("testBean") TestBean testBean);

	// 用法和含义@SelectProvider一样，只不过是用来更新数据库而用的。
    @UpdateProvider(type = TestSqlProvider.class, method = "updateSql")
    @Options(flushCache = true, timeout = 20000)
	/*
	是一个自定义的对象，指定了sql语句中的表现形式，如果要在sql中引用对象里面的属性，只要使用testBean.id，testBean.textText即可，
	mybatis会通过反射找到这些属性值。
	*/
    public void update(@Param("testBean") TestBean testBean);

	// 用法和含义@SelectProvider一样，只不过是用来删除数据而用的。
    @DeleteProvider(type = TestSqlProvider.class, method = "deleteSql")
    @Options(flushCache = true, timeout = 20000)
    public void delete(@Param("id") String id);
}
```

**注解速查表**：

| 注解 | 作用 | 关键属性 |
|---|---|---|
| `@CacheNamespace(size = 512)` | 在该命名空间内**允许使用内置缓存**，最大 512 个对象引用；读写默认开启，缓存默认刷新时间 **3600000 毫秒** | `size` |
| `@SelectProvider` / `@InsertProvider` / `@UpdateProvider` / `@DeleteProvider` | 把 SQL 抽取到独立类中，`type` = 存放 SQL 的类，`method` = 获取 SQL 的方法名 | `type`, `method` |
| `@Options` | 查询/更新选项开关：`useCache=true` 结果被缓存；`flushCache=false` 下次查询不刷新缓存；`timeout=10000` 超时 | `useCache`, `flushCache`, `timeout` |
| `@Results` / `@Result` | `@Results` 是以 `@Result` 为元素的数组；`@Result` 表示单条属性-字段映射。`id=true` 表示字段是 **PK**，MyBatis 会给予必要优化 | `id`, `property`, `column`, `javaType`, `jdbcType` |
| `@Param("xxx")` | **全局限定别名** —— 参数在 SQL 中不再是顺序下标 `0,1,2,3...`，而是对应名称 | `value` |
| `@ResultMap("getByTestText")` | 引用映射文件中的 `resultMap` ID（必须指定命名空间路径），支持 resultMap 嵌套、`discriminator` 等复杂映射 | `value` |

> [!note] `@Results` vs `@ResultMap`
> - `@Results`：**内联**映射，适合简单场景；
> - `@ResultMap`：**引用 XML 中已定义的 resultMap**，适合**联合、嵌套查询**，解耦、易管理。
> - 一旦启用 `@ResultMap`，**必须在映射文件中配置对应的 resultMap**。

> [!note] `@Options` 的读写差异
> 查询方法：`@Options(useCache = true, flushCache = false, timeout = 10000)`；
> 写方法：`@Options(flushCache = true, timeout = 20000)` —— **写操作一律 `flushCache = true`**，与 3.11 节的 XML 写法一致。

#### 5.6.8 TestSqlProvider 的代码（第 8 步）

```java
public class TestSqlProvider {
    private static final String TABLE_NAME = "test";

    public String getSql(Map<String, Object> parameters) {
        String uid = (String) parameters.get("id");
        BEGIN();
        SELECT("test_id, test_text");
        FROM(TABLE_NAME);
        if (uid != null) {
            WHERE("test_id = #{id,javaType=string,jdbcType=VARCHAR}");
        }
        return SQL();
    }

    public String getAllSql() {
        BEGIN();
        SELECT("test_id, test_text");
        FROM(TABLE_NAME);
        return SQL();
    }

	/*
		如果你在testMapper中调用该方法的某个接口方法已经定义了参数@Param()，那么该方法的参数Map<String, Object> parameters即组装了
		@Param()定义的参数，比如testMapper接口方法中定义参数为@Param("testId"),@Param("testText")，那么parameters的形态就是：
		[key="testId",value=object1],[key="testText",value=object2]
	*/
    public String getByTestTextSql(Map<String, Object> parameters) {
        String tText = (String) parameters.get("testText");
        BEGIN();
        SELECT("test_id, test_text");
        FROM(TABLE_NAME);
        if (tText != null) {
            WHERE("test_text like #{testText,javaType=string,jdbcType=VARCHAR}");
        }
        return SQL();
    }

    public String insertSql() {
        BEGIN();
        INSERT_INTO(TABLE_NAME);
        VALUES("test_id", "#{testBean.id,javaType=string,jdbcType=VARCHAR}");
        VALUES("test_text", "#{testBean.testText,javaType=string,jdbcType=VARCHAR}");
        return SQL();
    }

    public String updateSql() {
        BEGIN();
        UPDATE(TABLE_NAME);
        SET("test_text = #{testBean.testText,javaType=string,jdbcType=VARCHAR}");
        WHERE("test_id = #{testBean.id,javaType=string,jdbcType=VARCHAR}");
        return SQL();
    }

    public String deleteSql() {
        BEGIN();
        DELETE_FROM(TABLE_NAME);
        WHERE("test_id = #{id,javaType=string,jdbcType=VARCHAR}");
        return SQL();
    }
}
```

> [!note] Provider 方法与 `@Param` 的联动
> 若 Mapper 接口方法定义了 `@Param("testId")`、`@Param("testText")`，那么 Provider 方法的 `Map<String, Object> parameters` 形态就是：
> `[key="testId", value=object1]`, `[key="testText", value=object2]`。
> 即 **`@Param` 声明的参数会被组装成一个 Map 传给 Provider**。

> [!info] 这是 4.6/4.7 的真实落地
> `BEGIN() / SELECT() / FROM() / WHERE() / INSERT_INTO() / VALUES() / UPDATE() / SET() / DELETE_FROM() / SQL()` 正好是 `SelectBuilder` + `SqlBuilder` 的 API 全集，验证了 4.7.1 的说法：**`SqlBuilder` 包含 `SelectBuilder` 的所有方法，外加 insert/update/delete**。

#### 5.6.9 把 Mapper 注入到 DAO（第 9 步）

最后记得**把你的 Mapper 接口注入到你的 DAO 类中**，在 DAO 中引用 Mapper 接口方法即可。`BaseDAO` 中的注解注入如下：

```java
@Repository("testBaseDAO")
public class TestBaseDAO {
	@Autowired
    public void setTestMapper(@Qualifier("testMapper") TestMapper testMapper) {
        this.testMapper = testMapper;
    }
}
```

> [!note] 全链路回顾
> `ComboPooledDataSource(c3p0)` → `SqlSessionFactoryBean(configLocation + dataSource)` → `MapperFactoryBean(sqlSessionFactory + mapperInterface)` → `@Autowired @Qualifier` 注入 DAO → DAO 直接调用 `TestMapper` 接口方法。
> 全程**没有一行 `openSession()` / `close()`**，事务由 Spring 的 `DataSourceTransactionManager` 托管。

> [!question] 自测（第五部分）
> 1. Spring 中 MyBatis 全局配置里哪些元素会失效？
> 2. 事务管理器的 DataSource 与 SqlSessionFactoryBean 的 DataSource 不一致会怎样？
> 3. 为什么 `DefaultSqlSession` 不能被注入，而 `SqlSessionTemplate` 可以？
> 4. `MapperScannerConfigurer` 同时指定 `annotationClass` 和 `markerInterface` 是并集还是交集？
> 5. `@Results` 与 `@ResultMap` 怎么选？

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 从 XML 构建 `SqlSessionFactory` 的三行 Java 代码是什么？不使用 XML 时又是哪几步？
> 2. 四类对象（`SqlSessionFactoryBuilder` / `SqlSessionFactory` / `SqlSession` / `Mapper 实例`）的最佳作用域、线程安全性、是否需要关闭分别是什么？
> 3. 命名空间必须存在的两个理由是什么？命名解析的两条规则是什么？
> 4. `mybatis-config.xml` 顶层元素的规定书写顺序是什么（至少背到 `environments` 之前）？
> 5. `properties` 三种来源的加载优先级是什么？哪一个优先级**最低**？
> 6. `settings` 里 `cacheEnabled`、`lazyLoadingEnabled`、`autoMappingBehavior`、`defaultExecutorType`、`defaultStatementTimeout` 的**默认值**分别是什么？三种 Executor 各自的行为？
> 7. 内建类型别名中 `int` 与 `_int` 的区别？举出 5 个别名及其映射类型。
> 8. 自定义类型处理器要实现哪个接口、哪三个方法？注册到 XML 后需要注意什么（MyBatis 会不会读数据库元信息）？
> 9. `objectFactory` 默认实现类叫什么？`create(type, constructorArgTypes, constructorArgs)` 支撑 resultMap 的哪个元素？
> 10. 插件可拦截的**四大对象**及其方法列表是什么？`Interceptor` 三个方法各自职责？漏掉 `invocation.proceed()` 会怎样？
> 11. 一个 `SqlSessionFactory` 能选几个 `environment`？想连两个数据库怎么办？
> 12. 两种事务管理器 `JDBC` 与 `MANAGED` 的行为差异？`MANAGED` 默认会不会关闭连接？如何阻止？
> 13. 三种数据源类型分别是什么？`POOLED` 的 `poolMaximumActiveConnections`、`poolMaximumCheckoutTime`、`poolPingEnabled` 默认值分别是多少？
> 14. Mapper XML 的 9 个顶级元素及其顺序？哪个已废弃、用什么替代？
> 15. `select` 元素的 11 个属性及默认值（重点：`flushCache=false`、`useCache=true`、`statementType=PREPARED`）。
> 16. `useGeneratedKeys` + `keyProperty` 与 `<selectKey order="BEFORE|AFTER">` 分别适用什么场景？
> 17. `#{}` 与 `${}` 的本质区别？`${}` 的注入风险与唯一合理用途？
> 18. `#{}` 的完整写法中 `javaType`、`jdbcType`、`typeHandler`、`numericScale`、`mode` 各自作用？`mode=OUT + jdbcType=CURSOR` 时**必须**配什么？
> 19. `resultType` 与 `resultMap` 的本质区别？（提示：MyBatis 内部返回类型其实都是什么）
> 20. `resultMap` 的全部子元素有哪些？`constructor` 下 `idArg` 与 `arg` 的区别？
> 21. `association` 的两种加载方式是什么？N+1 查询问题如何产生、如何缓解、缓解手段在什么情况下失效？
> 22. `association` 用 `javaType`，`collection` 用什么表示元素类型？`javaType` 能否省略？
> 23. `discriminator` 类比 Java 的什么语法？没有 `case` 匹配时会怎样？`extends` 的作用？
> 24. 一级缓存的 key 是什么？哪些操作会清空它？**在 Spring 中为什么一级缓存不起作用**？
> 25. 二级缓存生效需要哪几个条件？查询顺序（二级 → 一级 → DB）？四种 eviction 策略里默认哪个？`size` 默认值？
> 26. `readOnly=true` 与 `false` 的语义差异与并发风险？`serialize=true` 的前提条件是什么？
> 27. 自定义缓存要实现哪个接口？写出接口方法。增删改语句的 `flushCache` 默认值是多少、为什么？
> 28. `cache-ref` 解决什么问题？
> 29. 动态 SQL 的 `where` 元素到底做了哪两件事？`set` 元素剔除什么？`trim` 与它们的关系？
> 30. `choose/when/otherwise` 类比 Java 的什么？`foreach` 的 6 个属性分别是什么？传 List / 数组 / POJO 属性时 `collection` 各写什么？
> 31. `SqlSessionFactoryBuilder` 有几个 `build()`？`SqlSessionFactory` 有几个 `openSession()`？
> 32. 默认无参 `openSession()` 创建的 session 有哪 4 个特性？为什么「insert 后数据库里没数据」？
> 33. `RowBounds` 是物理分页还是逻辑分页？`ResultHandler` 如何提前终止加载？
> 34. `SelectBuilder` 与 `SqlBuilder` 的关系？`BEGIN()` 的作用？`SqlBuilder` 新增的 5 个方法？
> 35. Spring 中使用 MyBatis 时，全局配置里哪些元素会**失效**？
> 36. 事务管理器的 `DataSource` 与 `SqlSessionFactoryBean` 的 `DataSource` 不一致会有什么后果？
> 37. 为什么 `DefaultSqlSession` 不能被 Spring 注入，而 `SqlSessionTemplate` 可以？
> 38. `MapperScannerConfigurer` 的 `annotationClass` 与 `markerInterface` 同时指定时取**并集还是交集**？
> 39. `@Results`/`@Result` 与 `@ResultMap` 如何选？`@CacheNamespace(size=512)` 中 512 是什么含义？
> 40. Provider 类方法里的 `Map<String, Object> parameters` 与 Mapper 接口上的 `@Param` 是什么关系？

## 相关笔记

- [[MyBatis]]
- **ORM**
- **SqlSessionFactory**
- **SqlSession**
- **Mapper接口**
- **命名空间**
- **类型处理器**
- **插件机制**
- **数据源** / **连接池**
- [[事务]]
- **动态SQL**
- **结果映射**
- **延迟加载**
- **N+1查询问题**
- **一级缓存**
- **二级缓存**
- **动态代理**
- **Spring**

