---
title: "通用 Mapper"
source: "14b300b295fc4414.txt"
author: ""
tags:
  - 后端开发
  - MyBatis
  - 通用 Mapper
  - 代码生成
  - 复习笔记
date: 2026-09-23
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 12020
---

# 通用 Mapper

> [!abstract] 主线
> 本文从 **MyBatis Generator**（MBG）的 XML 配置和代码生成边界出发，说明 Provider 注解如何动态提供 SQL，再解释 tk.mybatis 通用 Mapper 利用“泛型实体类型 + JPA 映射注解 + `MappedStatement`/`SqlSource` 替换”复用单表 CRUD 的机制，最后覆盖纯 MyBatis、Spring、Spring Boot、Example 与专用代码生成器的集成要点。

> [!warning] 语料完整性
> 原文多次出现“配置如下”“代码如下”“如下例”却没有保留对应 XML/Java 代码和属性明细，若干标题下完全无正文。本笔记只整理可提取信息，并明确标出缺失，不补造配置。

## MyBatis Generator 详解

MBG 通过数据库元数据内省表结构，生成实体、Mapper 接口和 SQL 映射，主要消除简单 CRUD 的初始样板；连接查询、复杂动态查询和存储过程仍需手写 SQL/对象代码。

> [!note] 生成器边界
> MBG 擅长“数据库结构 → 基础访问工件”，不是通用查询设计器。表结构频繁变化时仍要处理重新生成与自定义代码的边界。

### 添加依赖

原文仅保留标题，依赖坐标和版本片段缺失。实际使用时必须让 MBG、MyBatis、通用 Mapper 与 Spring 集成版本互相兼容。

### 配置 generatorConfig.xml

配置决定数据库连接、生成模型、XML、客户端接口和目标表；`<context>` 的子元素有严格顺序，不能任意排列。

#### 配置文件头

原文配置文件头示例缺失。通常需要 XML 声明及 MBG 配置 DTD，但这里不臆造具体版本或 URL。

#### 根节点<generatorConfiguration>

根节点包裹属性、classpath 和一个或多个 context。原文只保留标题，没有完整根节点示例。

#### <generatorConfiguration>子元素

##### <properties> 元素

可通过 `resource` 或 `url` 二选一加载外部属性文件，随后以 `${property}` 引用，适合 JDBC 参数和 `targetProject`。两属性同时出现会报错。

##### <classPathEntry> 元素

常用于指定 JDBC 驱动 jar。原文指出只在两类加载中有效：

1. 加载 JDBC 驱动以**数据库内省**。
2. JavaModelGenerator 加载根类并检查可重写方法。

最佳实践部分更推荐把驱动放入统一项目 classpath，以减少开发者环境差异。

##### <context> 元素

至少一个 `<context>`，必选属性 `id` 用来唯一标识可执行环境。它把数据库连接、目标运行时、模型、SQL map、客户端和表配置组成一套生成任务。

`defaultModelType`：

| 值 | 生成方式 | 适用判断 |
|---|---|---|
| `conditional` | 类似 hierarchical，但仅单字段主键时不单独生成主键类 | 默认值 |
| `flat` | 每表一个实体，包含全部字段 | 最简单，原文推荐 |
| `hierarchical` | 主键、普通字段、BLOB 可能拆类并保持继承关系 | 结构复杂，使用成本高 |

`targetRuntime` 可选 `MyBatis3`（默认）、`MyBatis3Simple`、`Ibatis2Java2`、`Ibatis2Java5`。`introspectedColumnImpl` 可指定 `IntrospectedColumn` 扩展实现。

> [!warning] 顺序是配置契约
> context 子元素在 DTD 中有严格顺序。元素都写对但排列错误，MBG 仍会拒绝配置。

原文在此引出“分隔符”：MySQL 表名如 ``user info`` 含空格，必须用反引号包裹；SQL 关键字列名也需要分隔。

###### <property>

支持的 context property 包括：`autoDelimitKeywords`、`beginningDelimiter`、`endingDelimiter`、`javaFileEncoding`、`javaFormatter`、`xmlFormatter`。

- MySQL 中默认双引号分隔符不合适时，将 beginning/ending delimiter 都设为反引号。
- `autoDelimitKeywords=true` 使关键字表名/列名自动加分隔符。
- `javaFileEncoding` 指定生成 Java 文件编码，默认跟随平台。
- formatter 可替换 Java/XML 输出格式器。

> [!warning] 原文配置片段缺失
> 文中写“配置如下”，但实际 XML 未被抽取，不能据此还原属性标签。

###### <plugin>

`<plugin>` 注册 MBG 插件，用于介入生成过程。原文没有给出 type 或配置实例。

###### <commentGenerator>

可用 `type` 指定实现 `org.mybatis.generator.api.CommentGenerator` 且有默认构造器的类；特殊值 `DEFAULT` 使用内置实现。

- 默认时间戳注释会让每次生成产生版本控制噪音，可选择抑制。
- 自定义实现可通过 `IntrospectedColumn#getRemarks()` 写入数据库字段备注，还可定制类、getter/setter 和 XML 注释。
- 原文后文要求保留 `@mbggenerated` 标记，供重新生成时识别可覆盖内容。

###### <jdbcConnection>

必选且只能一个。必选属性：`driverClass`、`connectionURL`；可选属性：`userId`、`password`。

> [!warning] 凭证管理
> 不应把生产用户名和密码硬编码提交到 generatorConfig.xml；应通过外部属性或受控环境注入，并避免把含秘密的文件纳入版本库。

###### <javaTypeResolver>

控制 JDBC 类型到 Java 类型的映射。`type` 可替换默认 resolver；`forceBigDecimals=true` 强制把 DECIMAL/NUMERIC 映射为 `java.math.BigDecimal`，默认 false。原文提到“默认转换规则”和配置示例，但内容缺失。

###### <javaModelGenerator>

控制实体类生成。`targetPackage`、`targetProject` 等必选属性的具体清单在语料中缺失。`defaultModelType=flat` 时通常每表生成一个实体。

###### <sqlMapGenerator>

- `targetRuntime=iBATIS2` 时必须配置。
- `targetRuntime=MyBatis3` 时，当 `javaClientGenerator` 需要 XML 才必须配置。
- 无 `javaClientGenerator` 但有 `sqlMapGenerator`：只生成实体与 XML。
- 两者都无：只生成实体。

具体两个必选属性和唯一 property 名在语料中缺失。

###### <javaClientGenerator>

不配置就不生成 Mapper 接口。原文称有 3 个必选属性、1 个可选属性及若干 property，但名称和示例未抽取。

###### <table>

至少一个，可多个；只有匹配的表会生成工件。`tableName` 必选，支持 SQL 通配符。子元素包括：

- `<generatedKey>`：0 或 1 个。
- `<columnRenamingRule>`：0 或 1 个。
- `<columnOverride>`：0 或多个。
- `<ignoreColumn>`：0 或多个。

###### <generatedKey> 元素（原文 H6）

配置 identity 或 sequence 主键；MBG 会在 insert 映射中生成 `<selectKey>`。原文称有两个必选和两个可选属性，但属性名缺失。

###### <columnRenamingRule> 元素（原文 H6）

用正则在生成属性名前批量去除/替换列名前缀：`searchString` 必选，`replaceString` 可选且默认空串。若某列命中 `<columnOverride>`，override 优先，重命名规则对该列不生效。

###### <columnOverride> 元素（原文 H6）

可配置多个，用来覆盖 MBG 对指定列自动推导的属性。具体属性列表在语料中缺失。

### MyBatis Generator最佳实践

1. `defaultModelType="flat"`：每表一个实体，维护和调用简单。
2. 注释中保留 `@mbggenerated`，让重新生成能识别并替换生成代码，避免 XML 重复。
3. 尽量不直接修改生成文件；自定义内容放扩展接口、插件或独立文件。
4. JDBC 驱动放统一 classpath，而非每人单配 `<classPathEntry>`。
5. CHAR 列可配 `<property name="trimStrings" value="true" />` 去除填充空格。
6. `javaClientGenerator type="XMLMAPPER"` 让 SQL 与 Java 接口分离。
7. 表存在自动主键时配置 `<generatedKey>`，保证重复生成一致。

> [!warning] 生成覆盖边界
> 是否依赖 `@mbggenerated`、覆盖哪些文件与 XML merge 行为受 MBG 版本和插件影响。执行生成前应查看 diff，并把手写扩展放在不会被覆盖的位置。

## MyBatis3的新功能

MyBatis 3 增加 Provider 注解：`@SelectProvider`、`@UpdateProvider`、`@InsertProvider`、`@DeleteProvider`，由 Java 方法返回 SQL。

### 使用@SelectProvider

`@SelectProvider` 标在 Mapper 接口方法上，通过 `type` 指定 provider 类、`method` 指定生成 SQL 的 public 方法；返回值必须为 `String`，方法可为 static。`@ResultMap` 用于把查询结果映射到实体。

> [!warning] 原文拼写
> 多处 `@SelectProvide` 少了末尾 `r`，正确名称是 `@SelectProvider`；`RecordSet` 在此语境通常应为 `ResultSet`。

参数规则：

- 无参数：Mapper 方法和 provider 方法都无参数。
- 单参数：可直接接收；若 Mapper 参数加 `@Param`，provider 侧按原文需接收 `Map<String,Object>`。
- 多参数：provider 接收 Map；有 `@Param` 时用注解值作 key，未标注时依赖框架生成的参数键，不能凭语料中的“参数顺序”假设跨版本名称。

原文提到 `UserMapper.java` 和多个示例，但代码均缺失。

## MyBatis 为什么需要通用 Mapper ?

MBG 在字段频繁变化时需要反复生成与比对，基础 CRUD 也会产生大量 XML。通用 Mapper 结合部分 JPA 注解描述“实体—表—列”，让业务 Mapper 继承通用泛型接口即可获得单表 CRUD，并允许扩展公共方法。

| 方案 | 优点 | 代价 |
|---|---|---|
| MBG 静态生成 | SQL/接口可见、可审查 | schema 变化要重新生成，XML 体量大 |
| 通用 Mapper | 基础 CRUD 复用，业务文件精简 | 运行期机制更隐式，依赖实体注解正确 |
| 手写 Mapper | SQL 控制最强 | 重复劳动多 |

## MyBatis 通用 Mapper 实现原理

### 基本原理

1. 通用方法定义为带泛型的接口；业务 Mapper 继承并绑定实体类型。
2. 通过 Java **反射**解析接口泛型，得到 `entityClass`。
3. 读取实体上的 JPA `@Table`、`@Id`、`@Column` 等注解，建立实体与数据库映射。
4. 根据通用方法语义生成 SQL/XML 脚本文本；为减少依赖，原实现采用 Java 字符串拼接，模板引擎虽灵活但增加依赖。
5. MyBatis 的 `@SelectProvider` 先形成 `ProviderSqlSource`；它根据 provider 返回 SQL 再构造 `StaticSqlSource`，后者支持 `#{param}`，但不能直接解释 `<if>`、`<where>`。
6. 通用 Mapper 利用 provider 机制先获得正常 `MappedStatement`，再由 `ms.id` 反查接口与方法、解析泛型实体、拼出 `<script>` 包裹的动态 XML SQL。
7. 用 `XMLLanguageDriver#createSqlSource()` 把动态脚本变成真正 `SqlSource`，再通过反射替换原 `ProviderSqlSource`；正常执行时原 provider 不再运行。

> [!note] “过河拆桥”的含义
> Provider 只是让 MyBatis 建立方法对应的 `MappedStatement`；初始化阶段替换其 `SqlSource` 后，请求直接执行动态 SQL 节点树。这也是通用 Mapper 能复用 MyBatis 参数、namespace 和 XML 动态标签能力的关键。

替换时机随环境变化：

| 环境 | 替换入口 |
|---|---|
| 纯 MyBatis | 初始化 `SqlSessionFactory` 时遍历 `configuration.getMappedStatements()` |
| Spring | 扩展 `MapperScannerConfigurer` / `MapperFactoryBean`，在 `checkDaoConfig` 阶段替换 |
| Spring Boot | starter 注入 `List<SqlSessionFactory>` 后处理 |

> [!warning] 反射替换内部对象的风险
> 该机制依赖 MyBatis 内部结构、初始化顺序与 `MappedStatement` 唯一性。升级框架时必须做兼容测试，避免反射字段变化或过早执行 statement。

### 实现一个简单的通用 Mapper

#### 定义通用接口方法

Provider 只用于初始化时生成对应 `MappedStatement`，不会作为最终 SQL 执行路径。原文接口代码缺失。

#### 替换 SqlSource

`changeMs` 从 `msId` 得到 Mapper 接口与实体泛型，通过反射读取 bean 字段，拼接 `<if>` 等动态标签；因为使用 `XMLLanguageDriver`，脚本外层必须包 `<script>`。生成新 `SqlSource` 后反射替换旧值。原文代码缺失。

#### 测试

原文仅保留标题，没有测试代码、断言或结果。至少应验证空字段选择性更新、主键、关键字列、生成 SQL 参数绑定及不同数据库方言。

## 集成通用 Mapper

### Java 编码方式集成

#### 添加依赖

语料称支持 MyBatis 3.2.4+，但未保留依赖坐标/版本。该兼容信息明显较旧，当前项目应以所用通用 Mapper 版本说明为准。

#### 编写代码集成

可在创建 `SqlSessionFactory` 前替换 `Configuration`，或创建后获取 `session.getConfiguration()` 并处理所有通用方法；原文更推荐创建后方式。

“创建前”方案使用 `tk.mybatis.mapper.session.Configuration` 替换 `org.apache.ibatis.session.Configuration`。配置代码和原理正文缺失。

### Spring 集成

#### 添加依赖

原文称在现有 Spring + MyBatis 依赖基础上增加通用 Mapper 依赖，但 XML 坐标缺失。

#### 和 Spring 集成

可用 XML 或注解配置。

##### XML 配置

###### 使用 MapperScannerConfigurer

把官方 `org.mybatis.spring.mapper.MapperScannerConfigurer` 替换为 `tk.mybatis.spring.mapper.MapperScannerConfigurer`，主要区别是包名前缀。特殊配置示例缺失。

###### XML 配置使用 Configuration

当第三方也需要自己的 scanner 时，可使用 `tk.mybatis.mapper.session.Configuration`，要求语料所述 MyBatis 3.4.0+、mybatis-spring 1.3.0+。该方式不读取 `mybatis-config.xml`，改由 Spring setter 和 `mapperProperties` 配置，再注入 `SqlSessionFactoryBean`。

###### 使用 @MapperScan 注解

必须区分 `tk.mybatis.spring.annotation.MapperScan` 与官方同名注解。tk 版本增加的两个属性在语料中缺失；`mapperHelperRef` 优先级高于 `properties`，二选一配置。两种示例均缺失。

### Spring Boot 集成

可选 starter 自动配置，或 `@MapperScan` 手工配置。

#### mapper-spring-boot-starter

- 未使用 `@MapperScan` 时，接口需加 `@Mapper` 才能被发现。
- 引入通用 Mapper starter 可与官方 starter 同时存在，但语料称官方自动配置不会生效。
- 使用 `mapper.*` 前缀配置通用 Mapper。

> [!warning] 自动配置冲突
> starter 条件和排除规则随版本变化。若同时引入多个 MyBatis starter，应检查实际生效的 auto-configuration、扫描范围与 `SqlSessionFactory` 数量。

## Example 用法

通用 Mapper 的 Example 方法分为一个参数和两个参数版本，`example` 形参声明为 `Object`。以下各节只有标题，缺少原始 API 与示例，不能据此推断具体版本方法签名。

### MBG 生成的 Example

原文仅有“日志”二字，没有生成类结构或调用代码。

### 动态 SQL

原文内容缺失。

### 排序

原文内容缺失。

### 去重

原文内容缺失。

### 设置查询列

原文内容缺失。

### Example.builder 方式

原文内容缺失。使用前需确认当前版本是否提供 builder、字段名是字符串还是常量，以及空条件行为。

## 通用 Mapper 专用代码生成器

### 简单介绍

专用生成器在普通 Model 基础上增加 `@Table`、`@Id`、`@Column` 等注解，使运行时能建立实体与表/字段映射。

### 使用Java编码方式运行MBG

需要 MBG 与通用 Mapper 依赖。原文编号从“2”开始，且未保留 Java 启动代码。

### generatorConfig.xml"

> [!warning] 标题笔误
> 原始标题末尾多出一个双引号：`generatorConfig.xml"`。本节按原文保留标题，实际文件名应为 `generatorConfig.xml`。

相较普通配置，关键是增加通用 Mapper 插件；`mappers` 指定生成 Mapper 接口要继承的基础接口，也可指定自定义 BaseMapper。原文插件 XML 片段缺失。

| 参数 | 默认值 | 作用 |
|---|---|---|
| `caseSensitive` | `false` | 数据库区分大小写时设 true，确保如 `USER` 生成 `@Table(name="USER")` |
| `forceAnnotation` | `false` | true 时即使名称相同也强制生成 `@Table`/`@Column` |
| `beginningDelimiter` / `endingDelimiter` | 未给出 | 为关键字表名/列名指定分隔符 |
| `useMapperCommentGenerator` | `true` | 使用通用 Mapper 注释生成器；原文称字段备注目前支持 MySQL/Oracle |
| `generateColumnConsts` | 未给出 | 在 model 中生成字段名常量，便于 Example 查询 |
| `lombok` | 未给出 | 逗号列出要生成的 Lombok 注解 |

原文给出的 Lombok 配置片段：

```xml
<property name="lombok" value="Getter,Setter,ToString,Accessors"/>
```

它对应 `@Getter`、`@Setter`、`@ToString`、`@Accessors(chain = true)`。必须确保构建期已配置 Lombok annotation processor。

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. MBG 能消除哪些 CRUD 工作，哪些复杂 SQL 仍需手写？
> 2. `conditional`、`flat`、`hierarchical` 三种 modelType 有何区别？
> 3. `<properties>` 的 `resource` 与 `url` 为什么只能二选一？
> 4. MySQL 关键字表名为什么要同时配置 beginning/ending delimiter？
> 5. `<commentGenerator>` 与 `@mbggenerated` 如何影响重复生成和版本控制？
> 6. `forceBigDecimals` 控制哪两种 JDBC 类型？
> 7. 不配置 `<javaClientGenerator>` 与 `<sqlMapGenerator>` 时分别生成什么？
> 8. `<columnOverride>` 与 `<columnRenamingRule>` 同时命中时谁优先？
> 9. `@SelectProvider` 的 type/method 有哪些要求，多参数如何传递？
> 10. 通用 Mapper 如何从泛型接口找到实体类型？
> 11. `ProviderSqlSource`、`StaticSqlSource` 与动态 XML `SqlSource` 的关系是什么？
> 12. 为什么动态脚本必须包 `<script>` 再交给 `XMLLanguageDriver`？
> 13. 纯 MyBatis、Spring、Spring Boot 的 SqlSource 替换时机有何不同？
> 14. `tk.mybatis` 与官方 `MapperScannerConfigurer` / `@MapperScan` 为什么不能混淆？
> 15. 通用 Mapper starter 下接口如何被扫描？
> 16. `caseSensitive`、`forceAnnotation`、`generateColumnConsts` 各解决什么问题？
> 17. 哪些章节因语料缺失不能据此构造配置或 API？
> 18. 升级 MyBatis/通用 Mapper 时，为什么反射替换机制需要回归测试？

## 相关笔记

- [[MyBatis]]
- **MyBatis Generator**
- [[通用 Mapper]]
- **MappedStatement**
- **SqlSource**
- **ProviderSqlSource**
- **XMLLanguageDriver**
- **Java反射**
- **JPA注解**
- **Spring Boot自动配置**
- **数据库内省**
- **代码生成**
- **动态SQL**
- **Lombok**
