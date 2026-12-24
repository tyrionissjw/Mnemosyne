---
title: "JPA 完全复习笔记（JPA 核心 + Spring Data JPA）"
source: "59db8fc675f87dab.txt"
author: ""
tags:
  - Java/JPA
  - Java/Hibernate
  - Spring Data JPA
  - ORM
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 26544
---

# JPA 完全复习笔记（JPA 核心 + Spring Data JPA）

> [!abstract] 全书主线
> 一份"从零到能用"的 [[JPA]] 实战笔记，两个天然部分：
>
> **第一部分 JPA 核心（第 1~13 章）** —— 规范本身：ORM 元数据 / EntityManager / 实体状态机 / 关联映射 / JPQL / Join / 锁 / EntityGraph / Converter / Tagging。
> **第二部分 Spring Data JPA 专题（第 14~25 章）** —— 工程落地：Spring 集成配置 / Repository 家族 / `@Query` / 组合 Repository / Criteria 与 Specification / `@Modifying` / null 参数 / Repository Populator / 级联删除 / 全局自定义方法 / 多数据源。
>
> **一句话抓手**：JPA 的全部复杂度集中在三件事 —— **① 实体的四态转换（瞬时/托管/游离/删除）② 关联关系由谁维护（owning side / mappedBy）③ 什么时候发 SQL（延迟加载 + 脏检查 + flush）**。

> [!warning] 语料完整性说明（先读）
> 本语料为 DOCX 抽取，**所有 `pom.xml` 依赖、`persistence.xml`、Java 实体类/SQL 语句代码块在抽取时几乎全部丢失**，仅留下要点描述。
> 处理原则：
> - 凡标注 **⚠️ 补写** 的代码/配置，均为**按语义重建的标准写法**（便于复习时手敲），**不代表原文原文如此**；
> - 无法推断的一律标注 **「原文此处缺失」**，绝不编造；
> - **原文编号异常处全部如实标注**（清单见下）。
>
> 已发现的编号缺失（原文自身如此，不擅自重排）：
> | 位置 | 缺失情况 |
> |---|---|
> | 4.3 一级缓存和二级缓存 | 序号 ① 之后直接是 ④，**缺 ②③** |
> | 4.7 批量插入和更新 | 序号为 `1 → 2.2 → 3 → 4 → 4.1 → 4.2 → 6 → 7`，**缺 2（正文）、缺 5**，且出现孤立的 `2.2` |
> | 6.1 多对一 | 出现**两个序号 ③** |
> | 8. JPA Join Types | 从 2 开始（**缺 1**）；5.2 之后直接 7（**缺 6**） |
> | A Guide to JPA with Spring | 从 `2.1` 开始（**缺 1**） |
> | Introduction to Spring Data JPA | 从 2 开始（**缺 1**）；3.2 之后直接 5（**缺 4**）；再直接 7（**缺 6**） |
> | Spring Data Composable Repositories | 从 2 开始（**缺 1**）；3 之后直接 3.3（**缺 3.1、3.2**） |
> | Spring Data JPA and Null Parameters | 1 之后直接 3（**缺 2**） |
> | Adding a Method in All Repositories | 从 2 开始（**缺 1**） |
> | Spring JPA – Multiple Databases | 从 2 开始（**缺 1**） |
> | 13.2 锁模式别名 | 正文交替使用 `OPTIMISTIC_INCREMENT` 与 `OPTIMISTIC_FORCE_INCREMENT`，**标注为原文不一致** |

---

## 目录概览

### 第一部分 JPA 核心

| 章 | 主题 | 一句话要点 |
|---|---|---|
| 1 | JPA 宗旨与三者技术 | ORM 元数据 / API / JPQL |
| 2 | JPA 包括以下 3 方面的技术 | 同上展开 |
| 3 | JPA 开发环境 | `persistence.xml` + `hbm2ddl.auto` 四取值 |
| 4 | 基于 JPA 的 CRUD | 实体注解 / EntityManager / 一级二级缓存 / find vs getReference / merge 四场景 / 批量 |
| 5 | JPA 对象状态 | **四态 + 快照脏检查原理** |
| 6 | 对象关系 | 多对一 / 一对多 / 双向一对多 / 双向一对一 / 多对多 / `@JoinColumn` vs `mappedBy` |
| 7 | JPQL | Query 接口 / 四种 createXxx / Criteria / Specification / Querydsl |
| 8 | JPA Join Types | 隐式/显式 join、outer join、**join fetch** |
| 9 | TransactionRequiredException | 该异常的成因与解决 |
| 10 | JPA 效率优化（EntityGraph） | **N+1 问题**三解法 |
| 11 | JPA Attribute Converters | `@Converter` |
| 12 | A Simple Tagging Implementation with JPA | `@ElementCollection` |
| 13 | JPA 2.0 锁机制 | `@Version` + 五种 `LockModeType` |

### 第二部分 Spring Data JPA 专题

| 章 | 主题 |
|---|---|
| 14 | A Guide to JPA with Spring |
| 15 | Introduction to Spring Data JPA |
| 16 | Spring Data JPA `@Query` |
| 17 | `CrudRepository` / `JpaRepository` / `PagingAndSortingRepository` |
| 18 | Spring Data Composable Repositories |
| 19 | Use Criteria Queries in a Spring Data Application |
| 20 | Spring Data JPA `@Modifying` Annotation |
| 21 | Spring Data JPA and Null Parameters |
| 22 | Spring Data JPA Repository Populators |
| 23 | Spring Data JPA Delete and Relationships |
| 24 | Spring Data JPA – Adding a Method in All Repositories |
| 25 | Spring JPA – Multiple Databases |

---

# 第一部分 JPA 核心

> [!tip] 本篇定位
> **JPA 是规范，Hibernate 是实现。** 复习时始终分清：哪些是 **JPA 标准**（`@Entity`、`EntityManager`、`JPQL`、`LockModeType`），哪些是 **Hibernate 私有**（`hibernate.hbm2ddl.auto`、`@Length`、batch 参数）。

## 第 1 章 JPA 宗旨与实现

> **JPA 的宗旨是为 POJO 提供持久化标准规范**，由此可见，经过这几年的实践探索，**能够脱离容器独立运行，方便开发和测试的理念已经深入人心了。**
> **Hibernate 3.2+、TopLink 10.1.3 以及 OpenJPA 都提供了 JPA 的实现。**

| 定位 | 内容 |
|---|---|
| 规范（接口） | **JPA（Java Persistence API）** |
| 实现（Provider） | **Hibernate 3.2+**、**TopLink 10.1.3**、**OpenJPA** |
| 设计取向 | **脱离容器独立运行**，便于开发与测试（区别于 EJB2 时代的 Entity Bean） |

> [!note] 记忆锚点
> **JPA 让实体回归 POJO**：没有强制继承、没有强制接口、没有容器依赖 —— 这是它取代 Entity Bean 的根本原因。

## 第 2 章 JPA 包括以下 3 方面的技术

| # | 技术 | 要点 |
|---|---|---|
| 1 | **ORM 映射元数据** | **JPA 支持 XML 和 JDK 5.0 注解两种元数据的形式**，元数据描述**对象和表之间的映射关系**，框架据此将实体对象持久化到数据库表中 |
| 2 | **API** | 用来操作实体对象，**执行 CRUD 操作**，**框架在后台替代我们完成所有的事情，开发者从繁琐的 JDBC 和 SQL 代码中解脱出来** |
| 3 | **查询语言** | 这是持久化操作中很重要的一个方面，**通过面向对象而非面向数据库的查询语言查询数据，避免程序的 SQL 语句紧密耦合** |

> [!question] 自测
> Q：三种技术分别解决什么问题？
> A：**元数据 = 怎么映射**；**API = 怎么操作**；**JPQL = 怎么查**。缺一不可，这也是 ORM 的完整骨架。

## 第 3 章 JPA 开发环境

### 3.1 Maven 依赖

> [!info] 原文此处缺失
> 原文仅留 `①Maven依赖`，坐标代码块丢失。
> 回忆要点：**API 包 `javax.persistence:javax.persistence-api`（或 Hibernate 的 `hibernate-core`）+ 具体实现 provider + 数据库驱动**。

### 3.2 persistence.xml 文件

**在 classpath 下创建 `META-INF` 文件夹，将 `persistence.xml` 放入其中**，配置如下（原文 XML 代码块丢失）：

```xml
<!-- ⚠️ 补写 -->
<persistence xmlns="http://xmlns.jcp.org/xml/ns/persistence" version="2.1">
    <persistence-unit name="myPU" transaction-type="RESOURCE_LOCAL">
        <provider>org.hibernate.jpa.HibernatePersistenceProvider</provider>
        <class>com.demo.User</class>
        <properties>
            <property name="javax.persistence.jdbc.driver"   value="com.mysql.cj.jdbc.Driver"/>
            <property name="javax.persistence.jdbc.url"      value="jdbc:mysql://localhost:3306/test"/>
            <property name="javax.persistence.jdbc.user"     value="root"/>
            <property name="javax.persistence.jdbc.password" value="root"/>
            <property name="hibernate.hbm2ddl.auto"          value="update"/>
            <property name="hibernate.show_sql"              value="true"/>
        </properties>
    </persistence-unit>
</persistence>
```

> [!warning] 易错点
> 目录必须是 **`classpath/META-INF/persistence.xml`**，路径或大小写错了会报 **"No persistence unit named 'xxx' found"**。

### 3.3 一些其他配置：`hibernate.hbm2ddl.auto` 四取值（**必背**）

| 取值 | 行为 |
|---|---|
| **`create`** | **在启动的时候先删除被管理的实体对应的表，然后再创建 JPA 管理的实体类对应的表** |
| **`create-drop`** | **和 `create` 一致，只是在关闭系统之前会删除 JPA 管理的所有的表** |
| **`update`** | **在启动的时候检查实体类和表结构是否有变化，如果有，执行更新表结构相关的 SQL**。<br>**如果添加一个属性，JPA 可以帮我们在表中添加对应的列**；<br>**如果删除一个属性，JPA 不会帮我们去表中删除对应的列**；<br>**如果修改一个属性（类型），JPA 不会帮我们去表中删除对应的列** |
| **`validate`** | **在启动的时候检查实体类和表结构是否有变化，如果有，启动失败，抛出异常** |

### 3.4 上述配置的应用（按环境选型）

| 阶段 | 推荐取值 | 理由 |
|---|---|---|
| **开发阶段** | **`create` 或 `create-drop`** | **可以快速的创建对应的表结构** |
| **测试阶段** | **`update`** | **不要使用 create/create-drop，因为这样会将我们辛苦录入的测试数据删除**；用 update 在实体类修改时更新表结构即可 |
| **生产环境** | **`validate`** | **这样可以在启动阶段发现表结构相关的问题**，至于表结构的修改，**交给我们的 DBA 去完成** |

> [!warning] **本章第一易错点：`update` 只增不减**
> `update` 会**加列**，但**删属性不改表**、**改类型不改列**。
> 长期用 `update` 会积累一堆**僵尸列**，且字段类型改了数据表纹丝不动 ⇒ 上线后报类型转换错误。
> 生产一定要 **`validate` + 人工 DDL**（Flyway/Liquibase）。

> [!question] 自测
> 面试官问"生产为什么不能用 `update`"？答：① 只加不减，脏列累积；② 改类型不生效，埋雷；③ 多人多处启动会并发改表；④ 变更不可审计、不可回滚。

## 第 4 章 基于 JPA 的 CRUD

> [!tip] 本章是全笔记最长、最密的一章，细到注解的每个属性。

### 4.1 定义实体类

#### 4.1.0 ① `@GeneratedValue` —— 主键生成策略（**必背四选一**）

| strategy | 说明 | 注意 |
|---|---|---|
| **`AUTO`** | **把主键生成策略交给 JPA 厂商（Persistence Provider），由它根据具体的数据库选择合适的策略，可以是 Table/Sequence/Identity 中的一种。假如数据库是 Oracle，则选择 Sequence。** | **如果不做特别指定，默认是使用这种方式生成主键** |
| **`IDENTITY`** | **多数数据库支持 IDENTITY，数据库会在新行插入时自动给 ID 赋值，这也叫做 ID 自增长列**，比如 **MySQL 中可以在创建表时声明 `AUTO_INCREMENT`** | **该策略在 Oracle 数据库中不支持** |
| **`TABLE`** | **有时候为了不依赖于数据库的具体实现，在不同数据库之间更好的移植，可以在数据库中新建序列表来生成主键，序列表一般包含两个字段：第一个字段引用不同的关系表，第二个字段是该关系表的最大序号。这样，只需要一张序列就可以用于多张表的主键生成。** | **如果不指定表生成器，JPA 厂商会使用默认的表，比如 Hibernate 在 Oracle 数据库上会默认使用表 `hibernate_sequence`。**<br>**这种方式虽然通用性最好，所有的关系型数据库都支持，但是由于不能充分利用具体数据库的特性，建议不要优先使用。**<br>**如果要使用该 strategy，还需要 `@TableGenerator` 进行配合使用** |
| **`SEQUENCE`** | **Oracle 不支持 ID 自增长列而是使用序列的机制生成主键 ID**，对此可选用序列作为主键生成策略；**如果不指定序列生成器的名称，则使用厂商提供的默认序列生成器，比如 Hibernate 默认提供的序列名称为 `hibernate_sequence`** | Oracle 首选 |

> [!warning] **`IDENTITY` 会禁用批量插入**（关键联动考点，见 4.7.7）
> `IDENTITY` 要求**每次 insert 立刻回数据库拿自增 ID**，因此 Hibernate 无法攒多条 SQL 一起发 —— **会静默禁用 JDBC batch**。
> 需要批量插入时用 `SEQUENCE` 或 `TABLE`。

#### 4.1.0② `@Column` —— 属性与列的映射

**使用该注解可以对属性和列进行相关映射，可以贴在字段上，也可贴在 getter 方法上，但是必须是统一的，不能一部分在字段上，一部分在 getter 方法上。**

| 属性 | 含义 |
|---|---|
| `name` | **列名，通常，属性名和列名一致的时候，不需要指定，默认使用属性名作为列名** |
| `unique` | **唯一性约束** |
| `nullable` | **非空约束** |
| `insertable` | **`false` 表示在生成 insert 语句的时候不插入这一列的值** |
| `updatable` | **`false` 表示在生成 update 语句的时候不更新这一列的值** |
| `length` | **指定该列的长度** |
| `columnDefinition` | **自定义列的类型，默认是 JPA 根据属性的类型自动生成**（原文拼写 `columnDefination`，标准名 `columnDefinition`） |
| `precision` | **在使用 decimal 类型的时候指定总长度** |
| `scale` | **在使用 decimal 类型的时候指定小数位数** |

> [!warning] 易错点：字段 vs getter 二选一（**放置策略必须一致**）
> 一旦混用，**JPA 按"访问类型"只认其中一种**（访问类型由 `@Id` 标注的位置决定）——另一处的注解会被**完全忽略**，表现为"配了 `length`/`name` 却不生效"。

#### 4.1.0③ `@Temporal`

**指定日期类型的属性对应的列的类型（`date` / `datetime` / `timestamp`）。**

```java
@Temporal(TemporalType.TIMESTAMP) private Date createTime;
```

#### 4.1.0④ `@Transient`

**用于某字段，表示无需进行持久化映射**（该字段不参与建表、不参与 CRUD）。

> [!warning] 易错点
> 这是 **`javax.persistence.@Transient`**（JPA 的），**不是** Java 的 `transient` 关键字（后者是序列化语义）。
> 混用两者是常见 bug 源。

#### 4.1.0⑤ `@Basic` —— 基本类型映射

**一个基本类型会直接映射到数据的一个列上。这些基本类型包括：Java primitives and their wrapper classes、`String`、`java.math.BigInteger` and `java.math.BigDecimal`、various available date-time classes、enums、and any other type that implements `java.io.Serializable`。**

| 要点 | 说明 |
|---|---|
| 含义 | **`@Basic` 表示这个域说明它是一个基本类型并且 Hibernate 应该对它们使用标准映射** |
| 默认性 | **`@Basic` 是默认 Entity 类的属性的默认注解。即普通字段未加 `@Column` 注解，也会将其属性作为一个数据库的对应表的字段** |
| 属性一 `optional` | **布尔值，表示被注解的域是否可以为 null，默认为 `true`** |
| 属性二 `fetch` | **表示为 lazily 加载还是 eagerly 加载，默认是 EAGER。Lazy 加载适用于一个大型的 `Serializable` 对象** |

> [!note] **`@Basic` vs `@Column` 的分工（原文明确）**
> - **`@Basic` 的所有属性都是用于 JPA 实体类，而 `@Column` 的所有属性都用于数据库列。**
> - **`@Basic` 的 `optional` 定义一个实体域是否可以为 null；而 `@Column` 的 `nullable` 属性定义对应的数据库列是否为 null。**
>
> 记忆：**optional = Java 层；nullable = DDL 层。**

#### 4.1.0⑥ `@Embedded` And `@Embeddable`

| 注解 | 位置 | 作用 |
|---|---|---|
| **`@Embeddable`** | 被嵌入的类上 | **该属性表明该 Entity 会被嵌入到别的实体类**。<br>**如果不加该注解，直接将该类作为另一个 entity 类的域，那么在生成 SQL 的时候，那个域的类型就是 `tinyblob` 类似类型** |
| **`@Embedded`** | 宿主类的字段上 | **该注解用于嵌入一个 embed 实体类** |

**Attributes Override：**

> **可使用 `@AttributeOverrides` 和 `@AttributeOverride` 覆盖 embedded 实体类型的列属性。下面表示 `firstName` 映射到 `contact_first_name`。**

```java
// ⚠️ 补写
@Embedded
@AttributeOverrides({
    @AttributeOverride(name = "firstName", column = @Column(name = "contact_first_name"))
})
private Contact contact;
```

> **对于 `@Embedded` 和 `@Embeddable` 这两个属性只是用其中一个，和两个同时使用是一样的。**

> [!warning] 易错点
> 忘记 `@Embeddable` ⇒ 该字段被当成 `Serializable` ⇒ **落成 `tinyblob`/`varbinary` 列**，不可查询、不可索引。这是"莫名其妙多了一个 blob 列"的成因。

#### 4.1.0⑦ Difference Between `@Size`, `@Length`, and `@Column(length=value)`

| 注解 | 归属 | 作用 | 是否校验 | 是否影响 DDL |
|---|---|---|---|---|
| **`@Size`** | **Java 标准 JSR-330 的注解**（Bean Validation） | **用于校验属性长度** | **是** | 否 |
| **`@Length`** | **Hibernate 规范下的 `@Size`** | 校验 | **是** | 否 |
| **`@Column(length=value)`** | JPA | **表示生成的表的列的 varchar 长度** | **不提供校验** | **是** |

> **可以将 `@Column` 和 `@Size` 一起指定数据库列对应的属性，并且校验。**

```java
// ⚠️ 补写
@Column(length = 64)
@Size(min = 1, max = 64)
private String name;
```

> [!note] 一句话记忆
> **`@Column(length)` 管"表"，`@Size`/`@Length` 管"校验"**，两者互不替代，通常成对出现。

#### 4.1.0⑧ `@SqlResultSetMapping`

场景：**假设数据库有两张表，`SCHEDULE_DAYS` 通过 `employeeId` 关联到 `Employee` 表。**

- **`@SqlResultSetMapping` 用于实体类上。**
- **该注解有 3 种成员类型：`ColumnResult`、`ConstructorResult`、`EntityResult`。**

##### ColumnResult

> **映射的字段不是实体结果类型的字段，称为标量结果类型，借助 `@ColumnResult` 注解定义映射字段。**
> **很多时候不需要实体的全部字段，只需要部分字段，可以使用 `@ColumnResult` 进行字段映射。**
> **并且注解 `@ColumnResult` 的 `name` 元素的值为列名。**

> 注：**可包含多个 `@ColumnResult`**，如 `columns={@ColumnResult(name="employeeId"), @ColumnResult(name="employeeName")}`，**此时 `employeeId` 和 `employeeName` 就必须在 sql 中体现。**

> **测试：当多个 `@ColumnResult` 时，返回 `List<Object[]>`，`Object[]` 中是多个列。**

```java
// ⚠️ 补写
@SqlResultSetMapping(
    name = "EmpNameMapping",
    columns = { @ColumnResult(name = "employeeId"),
                @ColumnResult(name = "employeeName") }
)
```

> [!warning] 易错点
> `@ColumnResult` 的 `name` 是 **SQL 结果集的列名**（区分大小写，通常要用别名对齐）；**SQL 里没出现的列会报错**。

##### ConstructorResult

**它映射到一个对象。**
**使用 `@ConstructorResult`。需要指定 `targetClass` 以及 `columns`。**

> **如果 sql 查询的 column 顺序和之上定义不一致，会报错。使用 `*` 表示 table 列定义的顺序。**

```java
// ⚠️ 补写
@SqlResultSetMapping(
    name = "EmpDtoMapping",
    classes = @ConstructorResult(
        targetClass = EmployeeDto.class,
        columns = { @ColumnResult(name = "employeeId"),
                    @ColumnResult(name = "employeeName") }
    )
)
List<EmployeeDto> list = em.createNativeQuery(sql, "EmpDtoMapping").getResultList();
```

> [!note] 必须有对应签名的构造函数
> `targetClass` 里 **必须有一个参数类型与列一一对应、顺序完全一致的 public 构造函数**，否则运行时报错。

##### Entity Mapping

- **Single Entity**
- **Multiple Entities**

> [!info] 原文此处缺失
> 原文仅留两个小标题，无正文与代码。
> 要点：`@EntityResult(entityClass=..., fields={@FieldResult(...)})` 用于把 native SQL 的结果映射成一个/多个**实体**（区别于 ColumnResult 的标量与 ConstructorResult 的 DTO）。

#### 4.1.1 实体类默认值

**1、设置默认列值的第一种方法是直接将其设置为实体属性值：**

```java
private Integer age = 18;      // Java 层默认值
```

> **这种方式有一个缺点，当我们查看创建表的 SQL 时，没有任何默认值。**
> **因此如果将实体类中默认值属性设置为 null，不会报错**（插入时会显式写入 `null`）。

**2、为了在建表 SQL 中使用默认值，可以使用 `@Column` 的属性 `columnDefinition`：**

```java
@Column(columnDefinition = "int default 18")
private Integer age;
```

Create table sql（原文建表 SQL 片段缺失）。

> **上述方式无法通过设置某个属性为 null 然后去 save。**

> [!warning] 两种默认值的本质差异（易混淆）
> | 方式 | 默认值在哪 | 建表 DDL 有 DEFAULT 吗 | 显式设为 null 再 save |
> |---|---|---|---|
> | Java 字段初始化 | **应用层** | **没有** | **会报错**（原文：不会报错，指不会有默认值兜底而被写成 null；见下方标注） |
> | `columnDefinition` | **数据库层 DDL** | **有** | **无法如此使用**（原文明确："无法通过设置某个属性为 null 然后去 save"） |
>
> > [!note] 原文表述交代
> > 原文对第 1 种方式说"如果将实体类中默认值属性设置为 null，不会报错"，指的是**写入 null 这一行为本身合法**（若列允许 null）。
> > 对第 2 种方式说"无法通过设置某个属性为 null 然后去 save"，指的是**指望靠 Java null 去触发数据库默认值这条路走不通** —— 因为 Hibernate 生成的 insert 会**显式带上这一列**。两条表述并不矛盾，但字面容易绕晕，特此标注。

### 4.2 创建 EntityManager

#### 4.2.① `EntityManagerFactory`

> **JPA 通过加载 `META-INF/persistence.xml` 文件中配置的 persistence-unit 创建 `EntityManagerFactory` 对象，该对象相当于一个连接池对象，用来创建 `EntityManager`，是线程安全的，多线程可以共用同一个 `EntityManagerFactory`，创建该对象需要消耗较多的资源，所以通常一个项目只需要创建一个 `EntityManagerFactory` 对象。**

| 特性 | `EntityManagerFactory` |
|---|---|
| 类比 | **连接池** |
| 线程安全 | **是**（多线程共用） |
| 创建成本 | **消耗较多资源** |
| 数量 | **通常一个项目只创建一个** |

#### 4.2.② `EntityManager`

> **相当于一个连接对象，该对象线程不安全，所以，每次对数据库的访问应该创建一个新的 `EntityManager` 对象。**

| | `EntityManagerFactory` | `EntityManager` |
|---|---|---|
| 类比 | **连接池** | **连接** |
| 线程安全 | **安全**（共享） | **不安全**（每次新建） |
| 创建开销 | 大 | 小 |

> [!warning] **本章第一易错点：千万别把 `EntityManager` 做成共享字段**
> 多线程共享一个 `EntityManager` ⇒ 一级缓存串数据、`clear()` 互相清、**结果完全不可预测**。
> Spring 里通过 `@PersistenceContext` 注入的是**共享代理**（每次调用转发到事务绑定的真实 EM），看似单例实则安全 —— 这是 Spring 的功劳，**纯 JPA 环境不要模仿**。

### 4.3 一级缓存和二级缓存

> [!warning] 原文缺此节：编号缺失
> 原文序号 ① 之后直接是 ④，**缺 ②③**，无标题线索，如实标注。

#### 4.3.① 一级缓存

**在 `EntityManager` 中存在一个缓存区域，称之为一级缓存。**
**如果在同一个 `EntityManager` 中，查询相同 OID 的数据，会使用缓存数据。**
**在事务提交/关闭 `EntityManager` 之后，一级缓存会清空，所以在不同的 `EntityManager` 中使用不同的一级缓存。**
**一级缓存也可以使用下面的方法手动清除缓存数据：**

| 方法 | 作用 |
|---|---|
| **`detach`** | **清除一级缓存中指定的对象** |
| **`clear`** | **清除一级缓存中的所有的缓存数据** |

```java
em.clear();          // 清全部
em.detach(user);     // 清单个
```

#### 4.3.④ 二级缓存

**由于一级缓存的缓存能力是非常有限的，因为我们不会经常在一个 `EntityManager` 中查询相同的数据。**
**因此引入二级缓存是跨越持久化上下文的，是真正意义上的全局应用缓存，即使关闭 `EntityManager`，缓存依然存在。**

**如果二级缓存激活，JPA 会先从一级缓存中寻找实体，未找到再从二级缓存中寻找。**

> [!note] 查找顺序（必背）
> **一级缓存 → 二级缓存 → 数据库**

##### 二级缓存能缓存什么（**关键限定，原文明确**）

> **注意：二级缓存只能缓存通过 `EntityManager` 的 `find` 或 `getReference` 查询到的实体，以及通过实体的 getter 方法获取到的关联实体；**
> **而不能缓存通过 JPQL 查询获得的数据。**

##### 二级缓存带来的并发语义变化

> **当二级缓存有效时，就不能依靠事务来保护并发的数据，而是依靠锁策略，如在确认修改后，需要手工处理乐观锁失败等。**

##### 优缺点

> **二级缓存通常用来提高性能，同时，使用二级缓存可能会导致提取到"陈旧"数据，也会出现并发写的问题。**
> **所以二级缓存最好是用在经常阅读数据，比较少更新数据的情况，而不应该对重要数据使用二级缓存。**

| 项目 | 内容 |
|---|---|
| 优点 | **提高性能** |
| 缺点 | **可能提取到"陈旧"数据**；**出现并发写问题** |
| 适用 | **经常读、很少更新**的数据 |
| **不适用** | **重要数据**（如账户余额、库存） |

> [!warning] 易错点：JPQL 不进二级缓存
> 很多人以为开了二级缓存所有查询都加速 —— **JPQL 查询结果不缓存**（除非再开**查询缓存 Query Cache**）。
> 只有 `find()` / `getReference()` / 关联 getter 才走实体二级缓存。

### 4.4 测试

> [!info] 原文此处缺失
> 原文仅留标题，测试代码丢失。

### 4.5 find & getReference

① **JPA 中，根据主键查询数据可以使用下面两个方法完成：**

```java
<T> T find(Class<T> type, Object oid);
<T> T getReference(Class<T> type, Object oid);
```

**相同点：都是根据主键查询指定类型的数据。**

② 差异：

| | `find` | `getReference` |
|---|---|---|
| 何时发 SQL | **立即发送** | **延迟发送** —— **是在真实使用该对象的时候才会发送查询的 SQL 语句** |
| 查不到时 | **返回 `null`** | **结果不会是 null** |
| 能否用 `if null` 判断 | **可以** | **不能** |
| 表中无对应数据时 | 返回 null | **抛出异常（`EntityNotFoundException`）** |

> **③ JPA 使用动态代理机制实现延迟加载，覆写该对象中的所有的 getter 方法，在 getter 方法中执行查询当前对象的 SQL。**

```java
User u = em.getReference(User.class, 1L);   // 此刻不发 SQL，返回代理对象
System.out.println(u.getName());            // ← 第一次访问 getter 才发 SQL（必须还在托管状态）
```

> [!warning] **本章最强易错点：延迟加载脱离持久化上下文会炸**
> `getReference` 返回的是**代理**；如果在它还没被"真实使用"之前就把 `EntityManager` **关闭/清缓存**，之后再调 getter 会抛 **`LazyInitializationException`**（或 `EntityNotFoundException`）。
> 典型场景：Service 层返回代理给 Controller 再序列化 → 报错。解决办法：**在事务内访问一次属性**、用 `find`、或用 **join fetch / EntityGraph**（见第 8、10 章）。

> [!question] 自测
> Q：判断"某条记录是否存在"应该用哪个方法？为什么？
> A：**用 `find`**。因为只有 `find` 在查不到时返回 `null`；`getReference` 返回非 null 代理，判断不出存在性，反而取属性时抛异常。

### 4.6 merge 方法（**四个 Case，必背**）

> [!abstract] 一句话总纲
> **`merge` 的核心语义：把一个游离对象"拷"回持久化上下文，并返回**托管状态的新对象**—— 你原来的那个对象**依然是游离的**。

#### Case1：传入的对象没有 id

> **在这种情况下，调用 `merge` 方法，将返回一个新的对象（有 id），并对这个新的对象执行 insert 操作。**

#### Case2：传入的对象有 id，`EntityManager` 的缓存中没有该对象，数据库中没有该记录

> **在这种情况下，调用 `merge` 方法，将返回一个新的对象，并对该对象执行 insert 操作。新对象的 id 是数据库中这条记录的 id（比如自增长的 id），而不是我们自己传入的 id。（其实和情况 1 的结果是一样的）**

#### Case3：传入的对象有 id，`EntityManager` 的缓存没有该对象，数据库中有该记录

> **在这种情况下，调用 `merge` 方法，将会从数据库中查询对应的记录，生成新的对象，然后将我们传入的对象复制到新的对象，最后执行 update 操作。简单来说，就是更新操作。**

#### Case4：传入的对象有 id，`EntityManager` 的缓存有该对象

> **在这种情况下，调用 `merge` 方法，JPA 会把传入的对象赋值到 `EntityManager` 的缓存中的对象，然后对 `EntityManager` 缓存中的对象执行 update 操作。（和情况 3 的结果一样）**

| Case | 传入对象有 id | EM 缓存有 | DB 有 | 行为 | 返回值 |
|---|---|---|---|---|---|
| **1** | 否 | — | — | **insert** | **新对象（有 id）** |
| **2** | 是 | 否 | 否 | **insert** | **新对象，id 是数据库生成的（不是你传的）** |
| **3** | 是 | 否 | 是 | **select → copy → update** | 托管的新对象 |
| **4** | 是 | 是 | — | **copy 到缓存对象 → update** | 缓存中的对象 |

> [!warning] **本章第一易错点：忘了接收 `merge` 的返回值**
> ```java
> em.merge(user);        // ❌ 错误用法
> User managed = em.merge(user);   // ✅ 正确：用返回值
> ```
> 不接收返回值 ⇒ 你后续操作的仍是**游离对象**，**修改不会同步到数据库**。这是 JPA 新手第一大坑。

> [!warning] 易错点：`merge` ≠ `persist`
> | | `persist` | `merge` |
> |---|---|---|
> | 语义 | 新建（瞬时 → 托管） | **合并**（游离 → 新托管对象） |
> | 入参是否变托管 | **是**（同一个对象） | **否**（返回的是新对象） |
> | 对有 id 的对象 | 可能抛异常 | 走 update 分支 |

### 4.7 批量插入和更新

> [!warning] 原文缺此节：编号缺失
> 原文序号为 `1 → 2.2 → 3 → 4 → 4.1 → 4.2 → 6 → 7`，**缺第 2 节正文**（只留一个孤立的 `2.2`）与**第 5 节**，如实标注。

#### 4.7.1 假设如下 entity

（原文实体类代码缺失）

#### 4.7.2.2 Tracing SQL Queries

（原文 SQL 追踪配置缺失）

#### 4.7.3 Default Behaviour（默认行为）

**Hibernate 默认不使用 batch。如下代码产生 10 条 insert。**
**需要通过改变 `EntityManager` 的配置 `hibernate.jdbc.batch_size`，将其设置为一个正整数。**
**在 Spring Boot JPA 中，可使用 `spring.jpa.properties.hibernate.jdbc.batch_size=5` 设置。**

```properties
# ⚠️ 补写（原文给出的正是这条）
spring.jpa.properties.hibernate.jdbc.batch_size=5
```

```java
// ⚠️ 补写
for (int i = 1; i <= 10; i++) {
    em.persist(new Employee("emp" + i));
}
// batch_size 未开 ⇒ 10 条独立 INSERT
// batch_size=5   ⇒ 2 条批量 INSERT
```

#### 4.7.4 Batch Insert for Single Table

##### 4.7.4.1 Batch Insert without Explicit Flush

**Batch 有可能导致内存溢出，因为所有的数据都会缓存到一级缓存中。**

> [!warning] Batch 循环 OOM 风险
> `persist` 出来的**每个对象都被一级缓存（持久化上下文）持有引用**，一百万条 ⇒ **百万对象常驻堆内存** ⇒ **OOM**。

##### 4.7.4.2 Batch Insert with Explicit Flush

**为了减少内存压力，可以调用 `EntityManager.flush()` 和 `EntityManager.clear()`。前者让 Hibernate 将 SQL 发送到数据库，后者从内存中清除数据。**

```java
// ⚠️ 补写：教科书式的批量插入循环
for (int i = 1; i <= 1_000_000; i++) {
    em.persist(new Employee("emp" + i));
    if (i % batchSize == 0) {      // batchSize 与 hibernate.jdbc.batch_size 一致
        em.flush();
        em.clear();
    }
}
```

> [!note] 关键结论
> **`flush()` = 把攒的 SQL 发给数据库 + 执行；`clear()` = 清空持久化上下文释放内存。**
> 二者必须**成对出现**，缺 `flush` 会丢数据（未发送即被清），缺 `clear` 会 OOM。

#### 4.7.6 Batch Update

**为了批量更新，需要配置 `hibernate.order_updates` 和 `hibernate.jdbc.batch_versioned_data` 属性。**

```properties
# ⚠️ 补写
spring.jpa.properties.hibernate.order_updates=true
spring.jpa.properties.hibernate.jdbc.batch_versioned_data=true
```

#### 4.7.7 `@Id` Generation Strategy

> **如果实体使用 `GenerationType.IDENTITY` identifier 作为主键生成器，那么 Hibernate 会禁用批量。**

> [!warning] 与前文的联动考点
> `IDENTITY` 必须**立即回查自增 ID** ⇒ **无法攒批** ⇒ **batch 静默失效**。
> **所以"开了 batch_size 却没效果"的第一嫌疑对象就是主键策略。**

> [!question] 自测
> 要让批量插入真正生效，需要哪四件事？
> ① `hibernate.jdbc.batch_size` > 0；② 主键策略**不用 `IDENTITY`**（用 `SEQUENCE`/`TABLE`）；③ 循环中**周期性 `flush()` + `clear()`**；④ 若涉及改表顺序再加 `order_updates`。

## 第 5 章 JPA 对象状态

> [!abstract] 全章主线
> **JPA 中的实体对象拥有四种状态**：瞬时 / 托管 / 游离 / 删除。
> 这四态是整个 JPA 的"状态机"，理解它就理解了为什么"没调 merge 却发了 update"、"改了对象却没落库"这些现象。

### 5.① 瞬时状态（Transient / New）

**瞬时状态的实体就是一个普通的 java 对象，和持久化上下文无关联，数据库中也没有数据与之对应。**

```
new User()  →  瞬时状态
```

### 5.② 托管状态（Managed / Persistent）

**使用 `EntityManager` 进行 `find` 或者 `persist` 操作返回的对象即处于托管状态，此时该对象已经处于持久化上下文中，因此任何对于该实体的更新都会同步到数据库中。**

#### 原理（**脏检查 + 快照，必背**）

> **JPA 向一级缓存放入数据时，同时复制一份数据放入快照中。**
> **当使用 `commit()` 方法提交事务时，同时会清理一级缓存，这时会使用主键字段的值判断一级缓存中的对象和快照中的对象是否一致。**
> **如果两个对象中的属性发生变化，则执行 update 语句，将缓存的内容同步到数据库，并更新快照；如果一致，则不执行 update 语句。**
> **快照的作用就是确保一级缓存中的数据和数据库中的数据一致。**

```mermaid
flowchart LR
  A[查到实体] --> B[放入一级缓存]
  B --> C[同时复制一份到快照]
  C --> D{commit / flush}
  D -->|与快照不一致| E[执行 UPDATE 并更新快照]
  D -->|一致| F[不执行 UPDATE]
```

> [!note] 关键结论
> **托管对象的修改不需要调用任何方法**（不用 `merge`、不用 `update`）—— **由快照比对自动决定**。
> 这就是所谓"**自动脏检查（dirty checking）**"。

### 5.③ 游离状态（Detached）

**当事务提交后，处于托管状态的对象就转变为了游离状态。此时该对象已经不处于持久化上下文中，因此任何对于该对象的修改都不会同步到数据库中。**

```
commit()/close() 后 →  游离状态（改了也没用，除非 merge 回到托管）
```

### 5.④ 删除状态（Removed）

**当调用 `EntityManager` 对实体进行 `delete` 后，该实体对象就处于删除状态。其本质也就是一个瞬时状态的对象。**

### 5.⑤ Eg（原文示例）

> **我们并没有调用 merge 方法去更新 User 对象，为什么会发送 update 语句呢？**
> **根据上面的生命周期显示，对象在托管状态下，进行的任何修改会同步持久化。**

> [!warning] **本章第一易错点（也是全 JPA 最经典的一题）**
> ```java
> User u = em.find(User.class, 1L);   // 托管
> u.setName("new");                    // 什么都不用调
> tx.commit();                         // ← 这里自动发出 UPDATE
> ```
> **没有 `merge` 也会 UPDATE** —— 因为做了快照比对发现变了。
> 反过来，**游离对象改再多也不会 UPDATE**，必须 `merge`。

> [!question] 自测
> 四态转换画出来：`new` → (persist) → 托管 → (commit/close/detach/clear) → 游离 → (merge) → 托管 → (remove) → 删除 → (commit) → 瞬时。

## 第 6 章 对象关系

> [!tip] 本章是全笔记"关系映射"的总汇。抓住两条：
> **① 谁持有外键 ⇔ 谁是 owning side；② 双向关系必须由 `mappedBy` 指定一方放弃维护**，否则产生多余 SQL。

### 6.1 多对一关联关系（`@ManyToOne`）

① **两个实体类，`User` 和 `Order`，一个 `User` 可以有多个 `Order`，一个 `Order` 只能有一个 `User`。使用 `@ManyToOne` 注解映射多对一关联关系。**

Order 类部分定义（原文代码缺失）：

```java
// ⚠️ 补写
@Entity
public class Order {
    @Id @GeneratedValue private Long id;
    @ManyToOne(fetch = FetchType.LAZY)        // 默认其实是 EAGER
    @JoinColumn(name = "USER_ID")
    private User user;
}
```

② **插入 `user` 后会返回 id 也就是关联的列，然后 `order` 使用该值作为主键。**

③ **如果插入顺序颠倒，先插入 order，再插入 user。`order` 的 `USER_ID` 字段会先为空，在插入 user 之后，再进行 update order 表的操作。**
**因此，在多对一映射关系的情况下，建议先插入"一"的对象（user），再插入"多"的对象（order），减少 sql 语句可以提高效率。**

| 插入顺序 | SQL |
|---|---|
| **先 user 再 order（推荐）** | insert user + insert order（USER_ID 一次到位） |
| **先 order 再 user** | insert order（USER_ID=NULL）+ insert user + **update order** |

③（原文第二个 ③）**关联关系的查询：查询 order 会自动查询 user。**
**在 `@ManyToOne` 注解后面加上 `fetch` 属性来修改加载策略。**

> **使用懒加载，你会发现 JPA 先单表查询 Order，然后打印 order 信息。然后要打印 user 时，它才又执行了一次查询语句去查询 user。也就是，如果你没有使用到 user，它就不会查询 user。**

| FetchType | 行为 |
|---|---|
| **`FetchType.EAGER`**（`@ManyToOne` 默认） | **查 order 就立刻把 user 一起查出来** |
| **`FetchType.LAZY`** | **只在真正访问 `order.getUser()` 时才发第二条 SQL** |

> [!warning] 易错点：`@ManyToOne` 默认是 **EAGER**
> 与 `@OneToMany` 默认 LAZY 相反！这常常导致"查一条订单竟发出 N 条 SQL"。
> **建议显式写 `fetch = FetchType.LAZY`。**

④ **删除**（原文代码缺失）
⑤ **更新**（原文代码缺失）

### 6.2 一对多关联关系（`@OneToMany`）

User 类部分定义（原文代码缺失）：

```java
// ⚠️ 补写
@Entity
public class User {
    @Id @GeneratedValue private Long id;
    @OneToMany
    @JoinColumn(name = "USER_ID")     // ★ 注意：JoinColumn 关联的是 Order 表的字段
    private Set<Order> orders;
}
```

> **其中 `JoinColumn` 是其关联的表 Order 的字段。**

① **插入：无论如何调换插入顺序，结果都一样，和 `@ManyToOne` 不一样。**

② **查询**（原文代码缺失）

③ **删除：**

> **这样删除在多对一的时候会抛出外键约束异常，但是一对多可以。**
> **上述方法删除后，其 Order 字段的 `USER_ID` 置为空，但是数据仍然存在。这种方式不是我们想要的，可使用 `Cascade` 属性改为级联删除。**

| 行为 | 结果 |
|---|---|
| 直接删 User | Order 的 **`USER_ID` 被置为 NULL**，**Order 数据仍在**（孤儿数据） |
| 加 **`cascade = CascadeType.REMOVE`** | **级联删除关联 Order** |

> [!warning] 易错点
> **`@OneToMany` 单向关系里，`USER_ID` 这一更新是先解绑再删**，所以会额外发出 update。
> 想要"删父亲时一定删儿子"，**必须配 `cascade = REMOVE` 或 `orphanRemoval = true`**（后者还能删掉解除关联的孤儿）。

### 6.3 双向一对多关联关系

对于 user 类有（`@OneToMany`）／对于 customer 类有（`@ManyToOne`）（原文代码均缺失）。

① **插入：既要把 user 放到 order 中，也要把 order 加到 user 中。**

> **此时会有两次 update order 类的 user_id 的 SQL 执行，如果先插入 user，再插入 order，会有四次 update。**
> **要怎么解决执行多余的 update 语句呢？在这种一对多的情况下，我们可以指明由"一"的一方来维护关联关系：在 User 实体类中。使用了 `mappedBy` 之后，就不能使用 `@JoinColumn` 注解，否则抛异常。**
> **再次执行插入操作，一个 update 都不存在了。**

> [!info] 原文矛盾标注
> 原文此处说"指明由**'一'的一方（User）**来维护关联关系"，而同章结论 ② 说"要用 `mappedBy` 指明由**'多'的一方（Order）**中的 user 来维护关联关系"。
> **两处互相矛盾。**
> 正确语义是：**`mappedBy` 标注在 `@OneToMany`（User）一侧 ⇒ User 放弃维护 ⇒ 由"多"的一方（Order.user，持有外键）来维护**。
> **以 ② 的表述为准**（也与第 6.6 章 owning side 的定义一致），这里显式标注原文前后不一致。

② **在一对多和多对一的情况下，插入操作要先插入"一"的对象，再插入"多"的对象，这样可以减少 sql 语句。**
**如果是双向的，要使用 `mappedBy` 指明由"多"的一方（Order）中的 user 来维护关联关系。**

```java
// ⚠️ 补写：正确写法
// User（“一”侧，放弃维护）
@OneToMany(mappedBy = "user", cascade = CascadeType.ALL, orphanRemoval = true)
private Set<Order> orders;

// Order（“多”侧，持有外键 ⇒ owning side）
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "USER_ID")
private User user;
```

> [!warning] **`mappedBy` 与 `@JoinColumn` 互斥**
> 同一侧同时使用 ⇒ **抛异常**（"Associations marked as mappedBy must not define database mappings"）。

③ **查询：**

> **会抛出异常，这是因为我的 User 类和 Order 类都重写了 `toString()` 方法。打印一个对象其实就是调用它的 `toString()` 方法。而 User 中有 orders，Order 中有 user，互相调来调去，导致无限死循环下去，因此出现了栈溢出的异常。**

> [!warning] **本章高频事故：双向关系 + toString() ⇒ `StackOverflowError`**
> 解决办法（任选）：
> 1. **至少一侧的 `toString()` 不要包含对侧属性**（最推荐，也顺便避免 JSON 序列化死循环）；
> 2. 用 **DTO** 出参；
> 3. 配合 Jackson 的 **`@JsonManagedReference` / `@JsonBackReference`** 或 `@JsonIgnore`。
>
> 同理，**双向关系直接返回给前端做 JSON 序列化也会无限递归** —— 这是同一个问题的两种表现。

### 6.4 双向一对一关联关系（`@OneToOne`）

场景：**一个部门有一个经理，一个经理管一个部门。**

- **`Department` 类。不但在 `manager` 属性上设置了 `@OneToOne` 注解，同时也加入了 `@JoinColumn` 去配置 Department 表中的外键列 `manager_id`。**
- **在另一个实体类 `Manager` 上没有 `@JoinColumn`，该注解只配置在拥有外键的实体的属性上。**

① **插入：先插入不维护关系的一方（即没有外键的一方），即 `manager`。**

② **查询：**

| 查哪一方 | 行为 |
|---|---|
| **查询维护关联关系的一方（有外键的一方，Department）** | **执行了两次 SQL，既查询了 department，也查询了 manager**。**但我们此时只想要 department，不想要 manager。可以用 `fetch` 更改为懒加载策略。** |
| **查询不维护关联关系的一方（没有外键的一方，Manager）** | **运行发现，查询 manager 时，一定会去查 department，即使用 `fetch` 改为懒加载策略，结果也是一样的** |

> [!warning] **本章最强反直觉结论：`@OneToOne` 反向侧的 LAZY 不生效**
> 因为 Hibernate 要为 `manager.getDepartment()` 创建代理，**必须先知道"到底有没有 department"**（外键在对侧）⇒ **只能查一次才知道** ⇒ **懒加载被迫失效**（除非用字节码增强 `@LazyToOne` / 或改成共享主键 / 中间表）。
> 这就是 **N+1 在 `@OneToOne` 上的经典表现**。

③ **假设另一种关系，使用 `address` 的主键列 `user_id` 同时作为关联 `users` 表的外键。**

> **使用 `@MapsId` 在 Address 实体上的 `user_id` 列上，表示使用 `user_id` 列同时作为 address 的主键和外键。**

```java
// ⚠️ 补写：共享主键的一对一
@OneToOne
@MapsId
@JoinColumn(name = "user_id")
private User user;
```

④ **Using a Join Table**

> **假设 `Employee` 和 `Workstation` 这种 OneToOne 关系是可选的，即有时候 Employee 不必挂念一个 Workstation。那么在这种情况下，上述几种方式有可能导致外键列为 null。但是用如下方式，就不会出现 null 的情况。**

即用**中间表**存放关系：没有对应关系就**没有那一行**，而不是"外键列 null"。

| 一对一的三种实现 | 外键在哪 | 适用 |
|---|---|---|
| `@JoinColumn` | 某一方的表 | 关系必存在 |
| **`@MapsId`（共享主键）** | **主键即外键** | 强绑定、一一对应 |
| **`@JoinTable`（中间表）** | **独立关系表** | **关系可选（避免 null 列）** |

### 6.5 双向多对多（`@ManyToMany`）

1. **假设两方都和对方多个实例相关，则是双向多对多。例如，学生和课程。**
   **在 DB 中，可使用如下结构维护多对多关系。`Course_like` 被称为 join table，在其中外键的组合将是其复合主键。**

2. 实体定义（原文代码缺失）

3. **在 owner side 定义关联关系，这里在 `Student` 中定义。`joinColumns` 属性联系 owner side 的关系，`inverseJoinColumn` 表示另一个 side。**
   **在 target side，只需要提供关联的 owner side 上的属性名即可。**

```java
// ⚠️ 补写
// Student —— owning side
@ManyToMany
@JoinTable(name = "course_like",
           joinColumns = @JoinColumn(name = "student_id"),
           inverseJoinColumns = @JoinColumn(name = "course_id"))
private Set<Course> likedCourses;

// Course —— inverse side
@ManyToMany(mappedBy = "likedCourses")
private Set<Student> likes;
```

> [!warning] 易错点
> 多对多**必须只在 owning side 写 `@JoinTable`**，另一侧只能 `mappedBy`。两侧都写 ⇒ **生成两张中间表**，数据各写一半。
> 另外多对多默认 **LAZY**，且**级联要谨慎**：`CascadeType.ALL` 在多对多上极容易误删共享实体。

### 6.6 `@JoinColumn` 和 `mappedBy` 的区别（**必背**）

1. **在一个双向关系中，通常需要定义如下两部分：**

| 部分 | 名称 |
|---|---|
| 自身 | **the owning side** |
| 反向参考 | **inverse or the referencing side** |

2. 假设如下实体关系，one-to-many，`employee_id` 是外键。

3. **在一个 One-to-Many / Many-to-One 关系中，owning side 总是被定义在"多"（Many）的那一边，它总是定义在拥有外键的一边。**
   **Owning side 就是用 `@JoinColumn` 来定义。**
   因此 Email 实体的定义如下：`@JoinColumn(name="employee_id")` 表示 Email 实体有一个名称为 `employee_id` 的外键，引用主键属性值是 `id` 的 Employee 实体。

4. **除了定义 owning side，还需要定义 inverse or the referencing side。它用于映射到 owning side。**
   **使用 `@OneToMany` 的 `mappedBy` 属性定义 inverse or the referencing side，`mappedBy` 的值是在 owning side 的关联映射属性的名称（`Employee employee`）。**

| | owning side | inverse side |
|---|---|---|
| 位置 | **"Many" 的一边 / 持有外键的一边** | "One" 的一边 |
| 注解 | **`@JoinColumn`** | **`@OneToMany(mappedBy = ...)`** |
| `mappedBy` 的值 | — | **owning side 上的属性名**（不是列名、不是表名） |

> [!warning] **本章第一易错点：`mappedBy` 填的是"属性名"不是"列名"**
> ```java
> @OneToMany(mappedBy = "employee")       // ✅ Email 类里的 Employee 字段名
> @OneToMany(mappedBy = "employee_id")    // ❌ 写成外键列名 ⇒ 启动失败
> ```
>
> 另外：**inverse side 的修改不会被持久化**。只有改 owning side 的外键才会写库。所以 `user.getOrders().add(o)` 不生效，**必须 `order.setUser(user)`**。

> [!question] 自测
> Q：双向一对多里，只 `user.getOrders().add(order)` 然后保存，为什么关联没写进数据库？
> A：因为 `orders` 是 **inverse side（被 `mappedBy`）**，JPA **不根据它更新外键**。必须同时设置 owning side：`order.setUser(user)`。

## 第 7 章 JPQL

> [!tip] 本章从最底层的 `Query` 接口一路讲到 Querydsl，是"**查询能力的演进史**"。

### 7.1 Query 接口

| 方法 | 说明 |
|---|---|
| **`int executeUpdate()`** | **用于执行 update 或 delete 语句** |
| **`List getResultList()`** | **用于执行 select 语句并返回结果集实体列表** |
| **`Object getSingleResult()`** | **用于执行只返回单个结果实体的 select 语句** |
| **`Query setFirstResult(int startPosition)`** | **用于设置从哪个实体记录开始返回查询结果** |
| **`Query setMaxResults(int maxResult)`** | **用于设置返回结果实体的最大数。与 `setFirstResult` 结合使用可实现分页查询** |
| **`Query setFlushMode(FlushModeType flushMode)`** | **设置查询对象的 Flush 模式** |
| **`setHint(String hintName, Object value)`** | **设置与查询对象相关的特定供应商参数或提示信息。参数名及其取值需要参考特定 JPA 实现库提供商的文档。如果第二个参数无效将抛出 `IllegalArgumentException` 异常** |
| **`setParameter(int position, Object value)`** | **为查询语句的指定位置参数赋值。Position 指定参数序号，value 为赋给参数的值** |
| **`setParameter(int position, Date d, TemporalType type)`** | **为查询语句的指定位置参数赋 Date 值……`temporalType` 取 `TemporalType` 的枚举常量，包括 DATE、TIME 及 TIMESTAMP 三个，用于将 Java 的 Date 型值临时转换为数据库支持的日期时间类型（`java.sql.Date`、`java.sql.Time` 及 `java.sql.Timestamp`）** |
| **`setParameter(int position, Calendar c, TemporalType type)`** | **为查询语句的指定位置参数赋 Calendar 值……含义及取舍同前** |
| **`setParameter(String name, Object value)`** | **为查询语句的指定名称参数赋值** |
| **`setParameter(String name, Date d, TemporalType type)`** | **为查询语句的指定名称参数赋 Date 值。用法同前** |
| **`setParameter(String name, Calendar c, TemporalType type)`** | **为查询语句的指定名称参数设置 Calendar 值。name 为参数名，其它同前。该方法调用时如果参数位置或参数名不正确，或者所赋的参数值类型不匹配，将抛出 `IllegalArgumentException` 异常** |

#### 7.1.② FlushMode 两取值

| 枚举值 | 含义 |
|---|---|
| **`FlushModeType.AUTO`** | **为自动更新数据库记录** |
| **`FlushModeType.COMMIT`** | **为直到提交事务时才更新数据库记录** |

#### 7.1.②（原文第二个 ②）注意：类名 vs 表名（**易错规则**）

> **在 JPQL 中，如果是查询结果是对象，那么 `from` 关键字后面跟类名；如果查询结果是一个字段，那么要使用表名。**

例如（`User` 类对应 `t_user` 表）：

```java
// 查询对象：from + 类名
"from User where id = ?"

// 查询某个字段：select + 表的字段名
"select u.NAME from t_user where u.ID = ?"
```

> [!warning] 易错点：JPQL 大小写敏感
> **JPQL 的关键字不区分大小写，但实体名/属性名区分大小写**。
> `from user`（小写）会报错 —— 必须 `from User`（与 `@Entity` 类名一致）。

> [!question] 自测
> Q：`getSingleResult()` 的返回值要注意什么？
> A：**查不到结果会抛 `NoResultException`，查到多条会抛 `NonUniqueResultException`** —— 都不返回 null，必须 try-catch 或用 `getResultList().stream().findFirst()`。

### 7.2 createQuery

**默认情况下，如果只查询部分属性，则返回 `Object[]` 类型的结果，或者 `Object[]` 类型的 `List`；如果希望返回的是对象，可以这样写：**

```java
// ⚠️ 补写：构造器表达式
"select new com.demo.UserDto(u.id, u.name) from User u"
```

> [!note] 关键结论
> **JPQL 构造器表达式 `new 全限定类名(...)`** 是"部分字段查询 + 返回对象"的标准方案；DTO 必须有对应构造函数。

### 7.3 createNamedQuery

**适用于实体类前使用 `@NamedQuery` 标记的查询语句。**

```java
// ⚠️ 补写
@Entity
@NamedQuery(name = "User.findByName", query = "select u from User u where u.name = ?1")
public class User { ... }

em.createNamedQuery("User.findByName", User.class).setParameter(1, "tom").getResultList();
```

### 7.4 createNativeQuery

**适用于本地 SQL。**
**Native Query 返回的是一个 `List<Object[]>` 或者 `List<Object>`，前者是对应多个列，后者是一个列。**
**可以用如下方法转换 `query.getResultList()` 的具体类型。**
**另一种转换类型的方式是使用 `@SqlResultSetMapping`，它用于实体类上的注解，表示如何将实体类上的属性和结果集映射**（详见 4.1.0⑧）。

```java
// ⚠️ 补写
em.createNativeQuery("select id, name from t_user").getResultList();        // List<Object[]>
em.createNativeQuery("select name from t_user").getResultList();            // List<Object>
em.createNativeQuery(sql, "EmpDtoMapping").getResultList();                 // 用 @SqlResultSetMapping
em.createNativeQuery(sql, User.class).getResultList();                      // 直接映射实体
```

> [!warning] 易错点
> Native SQL **不能被二级缓存命中**，且**换库要改写**；能用 JPQL 就不用 native。

### 7.5 JPA Criteria

1. **Spring Data repository 很简单，定义类似如下接口就可实现查询。但如果查询条件增长，方法会越来越多，希望能动态组装条件。**
2. **有几种方式：JPA Criteria、Spring Data JPA Specification、Spring Data JPA Query DSL。**
3. **这里介绍 JPA Criteria。**

> **这个代码的问题是：**
> **① 由于每次要先建立 `CriteriaBuilder`、`CriteriaQuery`、`Root`，所以导致查询条件的重用和扩展性不是很好。**
> **② 程序可读性一般，并不能一目了然知道程序在干嘛。**

```java
// ⚠️ 补写
CriteriaBuilder cb = em.getCriteriaBuilder();
CriteriaQuery<User> cq = cb.createQuery(User.class);
Root<User> root = cq.from(User.class);
cq.where(cb.equal(root.get("name"), "tom"));
em.createQuery(cq).getResultList();
```

> [!note] 优缺点
> **优**：**编译期安全**（`root.get("name")` 若用 metamodel 就更安全）、**可动态拼条件**。
> **劣**：**样板代码多、可读性差**（原文两条批评）。⇒ 于是有了 Specification（7.6）。

### 7.6 Spring Data JPA Specifications

**由 7.5 可知，JPA Criteria 并不能很好解决扩展性问题，会有各种模板代码。此时使用 Spring Data JPA Specifications。**

| # | 内容 |
|---|---|
| **1. User Entity** | 实体类（原文代码缺失） |
| **2. Filter Using Specification** | **创建一个 `UserSpecification` 实现了 `Specification` 接口，该接口是 Spring JPA DATA 中用于构建查询的接口。** 该类包含基本的查询约束条件 |
| **3. The UserRepository** | **`JpaSpecificationExecutor` 用于构建复杂查询，它的方法的参数基本都是 `Specification` 类型** |
| **4. Test the Search Queries** | **`where` / `and` 用于联合 Specifications** |
| **5. Combine Specifications** | **自定义 `UserSpecificationsBuilder` 去创建链式 API 用于联合 Specification** |

```java
// ⚠️ 补写
public class UserSpecification implements Specification<User> {
    @Override
    public Predicate toPredicate(Root<User> root, CriteriaQuery<?> query, CriteriaBuilder cb) {
        return cb.equal(root.get("name"), "tom");
    }
}

public interface UserRepository extends JpaRepository<User, Long>, JpaSpecificationExecutor<User> { }
```

> [!info] 补：原文结尾残留的表格行
> 语料最后一行是一条表格记录：**`Page<T> findAll(Specification<T> spec, Pageable pageable)`** —— 这是 `JpaSpecificationExecutor` 的分页查询方法，正好印证第 3 点。
> 完整 `JpaSpecificationExecutor` 方法集：
>
> | 方法 | 说明 |
> |---|---|
> | `Optional<T> findOne(Specification<T> spec)` | 查单个 |
> | `List<T> findAll(Specification<T> spec)` | 查列表 |
> | **`Page<T> findAll(Specification<T> spec, Pageable pageable)`** | **分页 + 条件** |
> | `List<T> findAll(Specification<T> spec, Sort sort)` | 排序 + 条件 |
> | `long count(Specification<T> spec)` | 计数 |

### 7.7 Spring Data JPA and Querydsl

1. **在 7.6 中实现 Specifications 还是有些复杂，因此使用 Spring Data JPA and Querydsl。**
   **一个叫 Querydsl 的开源项目也提供了类似的解决方案，但是实现有所不同，提供了更友好的 API，而且不仅支持 JPA，还支持 hibernate，JDO，Lucene，JDBC 甚至是原始集合的查询。**

| 对比 | Querydsl |
|---|---|
| 相比 Specification | **API 更友好** |
| 支持范围 | **JPA、Hibernate、JDO、Lucene、JDBC、甚至原始集合** |

2. **Querydsl Configuration**（原文配置缺失）

3. **在 Spring 环境下，我们可以通过两种风格来使用 QueryDSL：**

| 风格 | 特点 |
|---|---|
| **① 使用 `JPAQueryFactory` 的原生 QueryDSL 风格** | **优势体现在功能强大，支持更复杂的查询业务。甚至可以用来进行更新和删除操作** |
| **② 基于 Spring Data 提供的 `QueryDslPredicateExecutor<T>` 的 Spring Data 风格** | **可以简化一些代码，使得查询更加优雅** |

#### 7.7.4 `JPAQueryFactory`

① **装配**（`@Bean JPAQueryFactory jpaQueryFactory(EntityManager em)`）
② **对实体类执行 maven annotation process 插件，会生成 `Qxxx`（xxx 为实体类名）的类，之后的操作基于 `Qxxx` 执行。**

```java
// ⚠️ 补写
QUser qUser = QUser.user;
List<User> list = jpaQueryFactory.selectFrom(qUser)
                                 .where(qUser.name.eq("tom"))
                                 .fetch();
```

③ **更新/删除**

```java
jpaQueryFactory.update(qUser).set(qUser.name, "jerry").where(qUser.id.eq(1L)).execute();
jpaQueryFactory.delete(qUser).where(qUser.id.eq(1L)).execute();
```

④ **查询：`select()` 和 `fetch()` 的几种常用写法**；**where 子句查询条件的几种常用写法**。
**如果你觉得上面的写法不够优雅，我们可以使用 QueryDSL 提供的 `BooleanBuilder` 来进行查询条件管理。**

```java
// ⚠️ 补写
BooleanBuilder builder = new BooleanBuilder();
if (name != null) builder.and(qUser.name.eq(name));
if (age  != null) builder.and(qUser.age.goe(age));
jpaQueryFactory.selectFrom(qUser).where(builder).fetch();
```

**使用 `BooleanBuilder`，更复杂的查询关系**；**多表查询**；**使用子查询**；**排序**（原文代码均缺失）。

#### 7.7.5 `QueryDslPredicateExecutor`

① **我们通常使用 Repository 来继承 `QueryDslPredicateExecutor<T>` 接口。通过注入 Repository 来使用。**

**`QueryDslPredicateExecutor<T>` 接口提供了 `findOne()`、`findAll()`、`count()`、`exists()` 四个方法来支持查询。**

**`findAll` 是从数据库中查出匹配的所有数据。提供了以下几个重载方法：**

| 重载 | 说明 |
|---|---|
| **`findAll(Predicate predicate)`** | 带条件 |
| **`findAll(OrderSpecifier<?>... orders)`** | **只带 QueryDSL 提供的 `OrderSpecifier` 方式实现排序而不带查询条件** |
| **`findAll(Predicate predicate, OrderSpecifier<?>... orders)`** | **既有条件又有排序** |
| **`findAll(Predicate predicate, Sort sort)`** | 条件 + Spring Sort |

> **第一个重载方法是不带排序的（此处指上述列表中的第一个），第二个重载方法是只带 OrderSpecifier 排序而不带查询条件的，而第三个方法则是既有条件又有排序的。**

> [!warning] 易错点
> `OrderSpecifier`（QueryDSL 的）与 `Sort`（Spring 的）**不要混用**：`findAll(sort)` 单独存在时是不支持 `OrderSpecifier` 的。

## 第 8 章 JPA Join Types

> [!warning] 原文缺此节：编号缺失
> 原文从 `2. Sample Data Model` 起，**缺第 1 节**；`5.2` 之后直接 `7. Fetch Joins`，**缺第 6 节**，如实标注。

### 8.2 Sample Data Model

（原文数据模型代码缺失）

### 8.3 Inner Joins

#### 8.3.1 Implicit Inner Join with Single-Valued Association Navigation

**由于 `Employee` 和 `Department` 有一个 `@ManyToOne` 的关系，因此查询 `Employee` 中的 `Department` 会隐式有一个 employee 表和 department 表的 inner join。**

```java
"select e.department from Employee e"    // 路径表达式 ⇒ 隐式 inner join
```

#### 8.3.2 Explicit Inner Join with Single-Valued Association

**SQL 语句中有 join，和上述隐式的结果一样。那么什么时候需要显示的 join？**

> **首先，JPA 只有在指定路径表达式的时候才会创建一个隐式 inner join。如 `select e.department from Employee e`；**
> **而如果是这样 `select d from Employee ...`，那么此时使用显示 inner join。**

```java
"select e.department from Employee e JOIN e.department d"   // 显式，效果相同但可给别名
```

#### 8.3.3 Explicit Inner Join with Collection-Valued Associations

**由于 `Employee` 和 `Phones` 是 `@OneToMany` 关系，即 Phones 在 Employee 中是集合。类型必须是集合，如果换成 `Phone.class`，就会报错。因为隐式 join 使用的路径表达式不支持集合。**
**因此可以使用显示的 inner join。**

```java
"select p from Employee e JOIN e.phones p"    // 必须显式
```

> [!warning] 易错点
> **集合 valued 关联不能走隐式 join（路径表达式）。** 想 join 集合必须显式写 `JOIN`。

### 8.4 Outer Join

**JPA 不支持隐式的 Right Join。**

| Join 类型 | 隐式支持? |
|---|---|
| Inner Join | **支持**（隐式/显式均可） |
| **Left Outer Join** | 可显式 `LEFT JOIN` |
| **Right Join** | **JPA 不支持隐式的 right join** |

### 8.5 Joins in the WHERE Clause

#### 8.5.1 With a Condition

（原文代码缺失）

#### 8.5.2 Without a Condition (Cartesian Product)

**笛卡尔积**（`FROM Employee e, Department d` 无条件 ⇒ 行数相乘）。

> [!warning] 易错点
> WHERE 子句里做多表连接而**忘记写连接条件** ⇒ **笛卡尔积**，数据量爆炸 & 查询变慢。写 JPQL 时优先用显式 `JOIN ... ON`。

### 8.7 Fetch Joins（**本章核心考点**）

**以下两个 query 的区别，前者只是返回 Department 实体，后者会返回 Department 和相关的 Employee。**
**这是因为在 `@OneToMany` 这个 mapping 上设置了 `FetchType.EAGER`（默认值），使用 join fetch 会返回 Department 相关联的实体。**

```
From Department d JOIN d.employee e
From Department d JOIN FETCH d.employee e
```

| 写法 | 返回 | 关联实体是否被加载 |
|---|---|---|
| **`JOIN d.employee e`（普通 join）** | **只返回 Department** | **不加载**（仅作为过滤条件；后续访问仍会再查 ⇒ N+1） |
| **`JOIN FETCH d.employee e`（fetch join）** | **Department，且相关的 Employee 已加载** | **加载**（一次性查出，避免 N+1） |

> [!note] 关键结论
> **`JOIN FETCH` 是解决 N+1 的最直接手段** —— 一条 SQL 把主实体 + 关联集合全取回。
> 代价：**结果集行数膨胀**（一对多时每个子行都会带一份父数据），需要 `DISTINCT` 去重；且无法与 `setMaxResults` 安全配合（分页会切错）。详见第 10 章。

## 第 9 章 TransactionRequiredException

### 9.1 成因

**该异常出现在当尝试执行一个修改数据库的操作但是没有设置事务时。**

### 9.2 正确做法

**将数据库操作包含在事务中。如果在 Spring Boot 环境中，可以实现它通过 `@Transactional`。**

```java
@Transactional
public void updateUser(User u) { em.merge(u); }
```

### 9.3 Transaction Support in Spring

① **如果需要更细粒度的事务控制，可使用 Spring 的 `TransactionTemplate`。它允许继续执行的代码之前立刻触发事务。**

```java
// ⚠️ 补写
transactionTemplate.execute(status -> { /* ... */ });
```

② **假设如下方法并且给该方法加入 `@Transactional`，由于是一个事务，可能导致在 update 出错但是 `sendEmail()` 仍然执行。**

```java
@Transactional
public void register(User u) {
    userRepo.update(u);      // 后续抛异常
    sendEmail();             // ← 因为同事务+未捕获，实际上会回滚；但原文指出的问题场景是"副作用不受回滚约束"
}
```

③ **为了避免上述情况，可使用**（原文代码缺失）

> [!note] 关键结论
> **数据库操作有事务回滚，但外部副作用（发邮件、发 MQ、写文件）不会回滚。**
> 正确做法：**把副作用移出事务**（如事务提交后再发送 —— `TransactionSynchronizationManager`、`@TransactionalEventListener(AFTER_COMMIT)`）。

> [!warning] 易错点：`TransactionTemplate` vs `@Transactional`
> | | `@Transactional` | `TransactionTemplate` |
> |---|---|---|
> | 粒度 | **方法级** | **代码块级**（更细） |
> | 依赖代理 | **是**（自调用失效！同类内部调用不走代理 ⇒ 事务不生效） | **否**（编程式） |
>
> **同类方法自调用导致 `@Transactional` 失效**是最经典的 Spring 事务坑。

## 第 10 章 JPA 效率优化（EntityGraph）

> [!abstract] 全章主线
> **N+1 问题的三种解法**：`FETCH JOIN`（JPQL 级）→ **`EntityGraph`（JPA 2.1 标准，注解级）**。

### 10.1 N+1 问题

**当我们使用 JPA 提供给我们的 find 方法时，如果查询出来的对象关联着另外 10 个对象，那么 JPA 将会发送 1+10 次查询（这个对象本身要查询一次，然后每个关联对象再查询一次）。**
**此时如果有 100 个用户正同时发送请求，这个时候就会产生 1100 次查询，这将会大大增加服务器的开销，因此我们要避免这个问题。**

```
1 次主查询 + N 次关联查询 = N+1
```

> [!warning] 为什么特别有害
> N+1 的**放大系数是 N**，且**在循环里逐条发 SQL**（网络往返 ×N）。因此 N 稍微大一点就让整个接口 RT 崩塌。
> **排查方法：打开 `hibernate.show_sql`，看到同一模式的 SQL 重复 N 遍 ⇒ 就是 N+1。**

### 10.2 Fetch Join

**在 JPA 中，我们可以使用 fetch join 来获取我们需要加载的关联实体。**

| | 内容 |
|---|---|
| **优点** | **它只需要一次查询就能够获取到我们需要的所有关联实体** |
| **缺点** | **不够灵活，选择不同的关联实体就要重写 JPQL 语句或者是用 Criteria API 来封装一个很好的接口，当一个对象有很多关联实体的时候，要重写很多的 JPQL 语句** |
| **适用** | **在实际开发中，关联实体的组合数量较少的情况下是可以用的** |

### 10.3 NamedEntityGraph

① **它是 JPA 2.1 新特性，用于设置懒加载需要加载的关联对象，并且支持多层关联，比如 `account.getRoles().get(0).getPages()`，来获取一个账号的某个角色所能访问的页面。**

Eg，三个实体（原文实体类代码缺失）。查询（原文代码缺失）。
**当查询如下属性时，`findOneByUsername` 只执行一次 SQL 语句。**

```java
// ⚠️ 补写
@Entity
@NamedEntityGraph(
    name = "Account.roles.pages",
    attributeNodes = {
        @NamedAttributeNode(value = "roles", subgraph = "pages"),
    },
    subgraphs = {
        @NamedSubgraph(name = "pages", attributeNodes = @NamedAttributeNode("pages"))
    }
)
public class Account { ... }

// 使用：用 hint 挂上
EntityGraph graph = em.getEntityGraph("Account.roles.pages");
Map<String, Object> hints = Map.of("javax.persistence.fetchgraph", graph);
Account a = em.find(Account.class, id, hints);          // 只发一条 SQL
```

> [!note] `EntityGraph` vs `JOIN FETCH`
> | | `JOIN FETCH` | `EntityGraph` |
> |---|---|---|
> | 定义位置 | **JPQL 语句里** | **实体类注解 / 程序式 API** |
> | 复用 | 每个组合写一条 JPQL | **一处定义多处用（Spring Data 里用 `@EntityGraph` 挂在方法上）** |
> | 灵活性 | 差（组合多 ⇒ JPQL 爆炸） | **好** |
> | 多层嵌套 | 写起来很啰嗦 | **`subgraph` 天然支持多层** |
>
> **结论：关联组合多 / 要多层 / 要复用 ⇒ 用 EntityGraph。**

> [!question] 自测
> Q：N+1 的三条解决路径是什么？
> A：① **`JOIN FETCH`**（改 JPQL）；② **`@EntityGraph`**（JPA 2.1）；③ **批量抓取 `hibernate.default_batch_fetch_size`**（把 N 次降为 N/batch 次，治标不治本但改动最小）。

## 第 11 章 JPA Attribute Converters

假设有实体类（原文代码缺失）。

**创建一个 converter 将 `PersonName` 属性转换为数据库对应的列。**
**需要通过 `@Converter` 注解，并且实现 `AttributeConverter` 接口。**
**它将 `PersonName` 的两个属性通过 `,` 拼接为一个字符串对应数据库的列。**

```java
// ⚠️ 补写
@Converter(autoApply = true)
public class PersonNameConverter implements AttributeConverter<PersonName, String> {
    @Override public String convertToDatabaseColumn(PersonName attribute) {
        return attribute == null ? null : attribute.getFirst() + "," + attribute.getLast();
    }
    @Override public PersonName convertToEntityAttribute(String dbData) {
        if (dbData == null) return null;
        String[] p = dbData.split(",");
        return new PersonName(p[0], p[1]);
    }
}
```

> [!warning] 易错点
> `AttributeConverter<X, Y>` 必须**显式写两个泛型**：**X = 实体属性类型，Y = 数据库列类型**。
> 另外：转换后这列在 JPQL 里**按 String 处理**，无法再按结构的字段查询 —— 复杂结构建议改用 `@Embeddable`。

## 第 12 章 A Simple Tagging Implementation with JPA

### 12.1 概述

**标签（tagging）模式是一个标准设计模式，用描述性的关键字对多项内容进行标记、分类和组织。**

### 12.2 Adding Tags

**在实体类中实现一个直接的标签：`List<String>`。使用该类型的域作为标签。**

> **`@ElementCollection` 定义基本类型或可嵌入类的实例的集合，它会创建一个表叫做 `STUDENT_TAGS` 让我们的 query 更加健壮。Entity 和该表的关系是 one-to-many。**
> **如果不加 `@ElementCollection` 注解，它会被存储为一个 blob 格式。**

```java
// ⚠️ 补写
@ElementCollection
@CollectionTable(name = "STUDENT_TAGS", joinColumns = @JoinColumn(name = "student_id"))
@Column(name = "tag")
private List<String> tags;
```

> [!warning] 易错点（与 4.1.0⑥ 呼应）
> **集合字段不加 `@ElementCollection` ⇒ 落成 blob 列 ⇒ 无法查询/索引**。
> 想要专门建关系表，就用 `@ElementCollection` + `@CollectionTable`。

### 12.3 Building Queries

#### 12.3.1 Searching Tags

**因为 tags 存储在另一个表中，我们需要和当前实体表做 join。**

#### 12.3.2 Filtering A Query

**和上述 searching tags 相近，它可以过滤在实体上的 query。**

## 第 13 章 JPA 2.0 锁机制

> [!abstract] 全章主线
> **乐观锁靠 `@Version` 版本号比对，悲观锁靠数据库 `SELECT ... FOR UPDATE`。**

### 13.1 内置乐观锁

1. **JPA 在其数据访问引擎中内置了乐观锁实现。如果不用考虑外部系统对数据库的更新操作，利用 JPA 提供的透明化乐观锁实现，将大大提升我们的生产力。**
   **JPA 为了保证 Update 过程中对象不会被外界修改，会在 save 方法实现中自动为目标对象加上 WRITE 锁。**
2. **`@Version` 注解，可以实现乐观锁功能。**

```java
@Version
private Integer version;      // 每次 update：SET version = version + 1 WHERE id = ? AND version = ?
```

> [!note] 机制
> UPDATE 时带上 `WHERE version = 读取时的值`；若别人已改，version 变了 ⇒ **匹配 0 行** ⇒ 抛 `OptimisticLockException`。
> **好处**：无需手工加锁、无阻塞；**前提**：实体必须有 `@Version` 字段。

### 13.2 锁模式

**JPA 提供我们两种不同的乐观锁模式（以及两个别名）：**

| 模式 | 别名 |
|---|---|
| **`OPTIMISTIC`** | **`READ`** —— 所有包含版本属性的实体获得乐观读锁 |
| **`OPTIMISTIC_FORCE_INCREMENT`** | **`WRITE`** —— 与 OPTIMISTIC 一样获得锁并**自动增加版本属性的值** |

> [!info] 原文不一致标注
> 原文在 13.2.② 中写作 **`OPTIMISTIC_INCREMENT`**，在 13.4.② 中写作 **`OPTIMISTIC_FORCE_INCREMENT`**。
> **JPA 标准名称是 `OPTIMISTIC_FORCE_INCREMENT`**（即 `LockModeType.OPTIMISTIC_FORCE_INCREMENT`），此处显式标注原文前后不一致。

① **`OPTIMISTIC` 以及 `READ` 锁，两者是同义词。但 JPA 规范建议我们在新应用中使用 `OPTIMISTIC`。**
**每当我们请求 `OPTIMISTIC` 模式时，总是在事务提交时进行版本检查，这样确保乐观锁可重复读的实现。它确保应该在下面情况下任何事务不能提交：**
- **已经更新或删除但未提交**
- **已经同时成功地更新或删除**

② **`OPTIMISTIC_INCREMENT`（应为 `OPTIMISTIC_FORCE_INCREMENT`）和 `WRITE` 也是同义词，但是前者更可取。**
**它必须满足与 `OPTIMISTIC` 模式相同的条件。然而，它并没有明确规定是否应该立即完成，或者是否应该推迟到提交或刷新。**
**总是累加实体版本（即使此时实体并没有改变）并在事务提交时进行版本检查，这样确保乐观锁可重复读的实现。**

### 13.3 JPA 的锁类型（`LockModeType`，**五个必背**）

| # | 类型 | 语义 |
|---|---|---|
| ① | **`LockModeType.OPTIMISTIC`** | **乐观锁定，默认的锁类型** |
| ② | **`LockModeType.OPTIMISTIC_FORCE_INCREMENT`** | **用另一个实体来锁住对当前实体的引用，就需要使用它。提交事务时，即使实体的状态在事务中没有更改，实体的版本列也会递增** |
| ③ | **`LockModeType.PESSIMISTIC_READ`** | **悲观锁定。只要事务读实体，实体管理器就锁定实体，直到事务完成锁才会解开。当你想使用重复读语义查询数据时使用这种锁模式，换句话说就是，当你想确保数据在连续读期间不被修改，这种锁模式不会阻碍其它事务读取数据** |
| ④ | **`LockModeType.PESSIMISTIC_WRITE`** | **悲观锁定。只要事务更新实体，实体管理器就会锁定实体。这种锁模式强制尝试修改实体数据的事务串行化，当多个并发更新事务出现更新失败几率较高时使用这种锁模式** |
| ⑤ | **`LockModeType.PESSIMISTIC_FORCE_INCREMENT`** | **当事务读实体时，实体管理器就锁定实体，当事务结束时会增加实体的版本属性，即使实体没有修改** |

#### 13.3.② 的 Book / Shelf 例子（**`@OptimisticLock` 为什么存在**）

> **假设我们有两个实体"书（Book）"和"书架（Shelf）"。我们可以将书添加到书架中，但是书不持有对其书架的引用。**
> **我们需要对所有移动书到其他书架的动作加锁，以避免一本书被放在 2 个书架上。**
> **为了锁住这个动作，光锁住当前的书架实体是不够的，因为书可能还没有放到某个书架上。锁住所有书架也不合理，因为他们在不同的事务中可能都是不同的。**
> **唯一合理的是锁住书实体本身，即使在我们这个例子中它并没有发生变化（因为它并不持有其书架的引用）。**

> [!note] 关键结论
> 这正是 **`OPTIMISTIC_FORCE_INCREMENT` 存在的理由**：
> **被修改的是"关系"，但关系不落在被锁实体的字段上** ⇒ 只能**强制让它的版本号递增**，从而让并发的两次"移动"互相冲突、后提交者失败。

#### PESSIMISTIC_READ vs PESSIMISTIC_WRITE

| | 读-读 | 读-写 | 典型 SQL |
|---|---|---|---|
| `PESSIMISTIC_READ` | **共享** | 阻塞写 | `SELECT ... FOR SHARE / LOCK IN SHARE MODE` |
| `PESSIMISTIC_WRITE` | 阻塞 | 阻塞 | **`SELECT ... FOR UPDATE`** |

### 13.4 使用乐观锁

① **对拥有版本属性实体，缺省情况下乐观锁是有效的。**
② **也可显式指定：**

```java
// ⚠️ 补写
em.find(Book.class, id, LockModeType.OPTIMISTIC_FORCE_INCREMENT);
// 或
em.lock(book, LockModeType.PESSIMISTIC_WRITE);
```

> [!warning] 易错点
> **悲观锁必须在事务内使用**（脱离事务会抛 `TransactionRequiredException` —— 呼应第 9 章），且一旦拿到就在事务结束才释放，**事务越长、锁竞争越激烈**。
>
> 另：**没有 `@Version` 字段的实体，乐观锁模式会降级/失效**（无法版本比对）。
---

# 第二部分 Spring Data JPA 专题

> [!tip] 本篇定位
> 从"JPA 能跑"走到"Spring 里工程化可用"。核心对象：**Repository 接口家族 + 查询派生机制 + 三个自定义扩展点（片段接口 / Specification / Querydsl）**。

## 第 14 章 A Guide to JPA with Spring

> [!warning] 原文缺此节：编号缺失
> 原文从 `2.1. Maven Dependencies` 起，**缺第 1 节**，如实标注。

### 14.2.1 Maven Dependencies

**`spring-boot-starter` 包含所有 Spring JPA 必要的自动化配置，`spring-boot-starter-data-jpa` 包含所有依赖。**

```xml
<!-- ⚠️ 补写 -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>runtime</scope>
</dependency>
```

### 14.2.2 Configuration

① **Spring Boot 配置 Hibernate 为默认的 JPA provider。因此没必要定义 `entityManagerFactory`，除非需要定制化它。**
② **对于内存数据库例如 H2 等，Spring Boot 自动配置数据源，如果相关的数据库依赖在 classpath 上。假设 maven 定义了如下依赖，那么无需配置 datasource bean。**
③ **但如果配置的是非内存数据库，如 mysql。需要配置 datasource bean。**
④ **或者也可以定义一个配置文件，配置项前缀以 `spring.datasource` 命名。Spring Boot 自动根据如下配置去配置一个数据源。**

```properties
# ⚠️ 补写
spring.datasource.url=jdbc:mysql://localhost:3306/test
spring.datasource.username=root
spring.datasource.password=root
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
```

> [!note] 决策链
> 有 H2/HSQL/Derby 依赖 ⇒ **零配置**；换 MySQL ⇒ **必须给 `spring.datasource.*`**。
> 想定制 EMF ⇒ 自己定义 `LocalContainerEntityManagerFactoryBean` Bean，Boot 会自动退让。

### 14.3 The JPA Spring Configuration with Java – in a non-Boot Project

① **为了在 Spring 项目（非 Spring Boot）中使用 JPA，需要定义一个 `EntityManager`。可以通过 Spring factory Bean 去定义，`EntityManager` 的实现有简单的 `LocalEntityManagerFactoryBean` 或者复杂灵活的 `LocalContainerEntityManagerFactoryBean`。**
② **另外也需要显式定义 `DataSource`。**
③ **最后一部分需要额外的 Hibernate 属性配置、`TransactionManager` 和 `exceptionTranslation` bean 配置。**

| Bean | 用途 |
|---|---|
| `DataSource` | 数据源 |
| `LocalContainerEntityManagerFactoryBean` | **创建 `EntityManagerFactory`** |
| `JpaTransactionManager` | **事务管理器** |
| `PersistenceExceptionTranslationPostProcessor` | **异常翻译**（把 JPA/Hibernate 异常转成 Spring `DataAccessException`） |

> [!note] `LocalEntityManagerFactoryBean` vs `LocalContainerEntityManagerFactoryBean`
> | | 简单版 | 复杂版 |
> |---|---|---|
> | 类名 | `LocalEntityManagerFactoryBean` | **`LocalContainerEntityManagerFactoryBean`** |
> | 适用场景 | **简单部署（仅 JPA 标准）** | **需要 DataSource / 自定义 provider / 包扫描** |
> | 推荐 | 少用 | **生产用这个** |

### 14.4 The JPA Spring Configuration with XML

（原文 XML 配置缺失）

### 14.5 Going Full XML-less

① **通常，JPA 需要在 classpath 下的 `META-INF` 定义一个 `persistence.xml` 文件。Spring 3.1 之后无需该文件。**
**`LocalContainerEntityManagerFactoryBean` 支持 `packagesToScan` 属性可以扫描包下的 `@Entity` 类。**
② **另外，对于在 `persistence.xml` 下定义的 JPA 属性，可直接使用 `factoryBean.setJpaProperties(this.additionalProperties());` 设置。**

```java
// ⚠️ 补写
@Bean
public LocalContainerEntityManagerFactoryBean entityManagerFactory(DataSource ds) {
    LocalContainerEntityManagerFactoryBean emf = new LocalContainerEntityManagerFactoryBean();
    emf.setDataSource(ds);
    emf.setPackagesToScan("com.demo.entity");      // 替代 persistence.xml 的 <class>
    emf.setJpaVendorAdapter(new HibernateJpaVendorAdapter());
    emf.setJpaProperties(additionalProperties());  // 替代 persistence.xml 的 <properties>
    return emf;
}
```

> [!note] 关键结论
> **`packagesToScan` + `setJpaProperties` 两个 API = 彻底告别 `persistence.xml`。**

### 14.6 The Maven Configuration

**对于 Spring，除了 `spring-core` 和持久化依赖外，还需要 JPA 和 Hibernate 的依赖。**

## 第 15 章 Introduction to Spring Data JPA

> [!warning] 原文缺此节：编号缺失
> 原文从 `2.` 起（**缺 1**）；`3.2` 后直接 `5.`（**缺 4**）；再直接 `7.`（**缺 6**）。如实标注。

### 15.2 The Spring Data generated DAO – No More DAO Implementations

**Spring Data 自动实现 DAO，不需要自己实现。只需要定义一个 DAO 接口并扩展 `JpaRepository` 接口即可，这样就有了一些基本的 CRUD 的功能。**

```java
// ⚠️ 补写
public interface UserRepository extends JpaRepository<User, Long> { }
```

> [!note] 关键结论
> **只写接口、不写实现类** —— Spring Data 在启动时生成代理实现。这就是 "No More DAO Implementations"。

### 15.3 Custom Access Method and Queries

**除了基本的 CRUD，为了支持更多的方法，可以有如下选项：**

| 选项 | 说明 |
|---|---|
| 1 | **在接口中定义一个新方法**（方法名派生查询） |
| 2 | **提供 JPQL query 通过 `@Query` 注解** |
| 3 | **使用 Spring Data 中的 Specification 和 Querydsl support** |
| 4 | **定义自定义查询通过 JPA Named Queries** |

#### 15.3.1 Automatic Custom Queries

**当 Spring Data 创建一个 Repository 的实现时，它会分析接口中方法并尝试自动通过方法名生成查询。**
Eg：**如果 entity 有一个名为 `name` 的 field 并且有 getter/setter，那么可以在下面 DAO 接口定义 `findByName`，它会自动生成正确的 query。**
**如果解析器无法匹配合适的 domain 类的 field 名称，那么抛出异常。**

```java
List<User> findByName(String name);          // ⇒ select ... where name = ?
List<User> findByNameAndAgeGreaterThan(String name, int age);
```

> [!warning] 易错点
> 方法名里的字段名必须**真实存在于实体**，写错 ⇒ **启动阶段抛异常**（这是好事，早失败早发现）。

#### 15.3.2 Manual Custom Queries

**自定义查询**（`@Query` 手写 JPQL / native SQL，见第 16 章）。

### 15.5 Spring Data Configuration

- **Xml 配置**（原文缺失）
- **自动 Spring Data 1.4，可使用 Java 配置**

```java
// ⚠️ 补写
@Configuration
@EnableJpaRepositories(basePackages = "com.demo.repository")
public class JpaConfig { }
```

### 15.7 The Maven Dependency

> [!info] 原文此处缺失
> 要点：`spring-data-jpa` + `spring-orm` + JPA provider（Hibernate）。

## 第 16 章 Spring Data JPA `@Query`

> [!warning] 原文缺此节：编号缺失
> 原文从 `2. Select Query` 起，**缺第 1 节**，如实标注。

### 16.2 Select Query

① **为了定义 Spring Data repository 方法执行的 SQL，可使用 `@Query`，它可包含 JPQL 或者 native SQL 去执行。**
② **`@Query` 注释优先于命名查询，命名查询用 `@NamedQuery` 注释或在 `orm.xml` 文件中定义。**
③ **最佳实践是将 `@Query` 置于方法之上，而不是使用 `@NamedQuery` 置于类上。**

#### 16.2.1 JPQL

**默认使用 JPQL。**

```java
@Query("select u from User u where u.name = ?1")
List<User> findByName(String name);
```

#### 16.2.2 Native

**使用 Native SQL，将 `nativeQuery` 属性设置为 `true`。**

```java
@Query(value = "select * from t_user where name = ?1", nativeQuery = true)
List<User> findByNameNative(String name);
```

### 16.3 Define Order in a Query

#### 16.3.1 Sorting for JPA Provided and Derived Methods

**对于那些 ootb（out of the box）的方法如 `findAll()`，可使用 `Sort` 对象定义 SQL 的 order by。**
**假设需要通过 name 列的值的长度排序，此时会抛出异常。**

> [!warning] 易错点
> `Sort` 只能按**属性名**排序，**不支持函数表达式**（如 `length(name)`）。
> 想按表达式排序 ⇒ 手写 `@Query` + `ORDER BY LENGTH(u.name)`。

#### 16.3.2 JPQL

**当使用 JPQL 时，sort 可被使用没有问题。**

#### 16.3.3 Native

**当使用 native sql 时，无法定义 sort。上述方法会抛出如下异常**（原文异常内容缺失）。

| 查询方式 | 能否用 `Sort` 参数 |
|---|---|
| 派生方法 / `findAll()` | **可以**（但仅限属性名） |
| `@Query` JPQL | **可以** |
| `@Query` nativeQuery | **不可以** |

### 16.4 Pagination

#### 16.4.1 JPQL

**传递一个 `PageRequest` 参数进行分页查询。**

```java
@Query("select u from User u where u.age > ?1")
Page<User> findByAgeGreaterThan(int age, Pageable pageable);
```

#### 16.4.2 Native

**为了让 native sql 支持分页，需要增加一个额外的属性 `countQuery`，它用于计算返回的结果的行数。**

```java
@Query(value = "select * from t_user where age > ?1",
       countQuery = "select count(*) from t_user where age > ?1",
       nativeQuery = true)
Page<User> findByAgeNative(int age, Pageable pageable);
```

> [!warning] 易错点
> Native 查询返回 `Page` **必须显式给 `countQuery`**，否则 Spring Data 会自动派生 count 语句，在复杂 SQL 上很容易出错。

### 16.5 Indexed Query Parameters

**两种方式去向 query 传递方法参数：**

#### 16.5.1 JPQL

**按顺序传递参数到 query 中的序号**（`?1`、`?2`…）

#### 16.5.2 Native

**和 JPQL 一样。**

### 16.6 Named Parameters

**也可使用命名参数，它使用 `@Param` 定义。**

#### 16.6.1 JPQL

```java
@Query("select u from User u where u.name = :name")
List<User> findByName(@Param("name") String name);
```

#### 16.6.2 Native

**与 JPQL 一样。**

> [!warning] 易错点
> Spring Boot 2.x 以后（Spring Data JPA 2.0+）**必须显式写 `@Param`**，否则编译不开启 `-parameters` 时 **`:name` 无法绑定**。

### 16.7 Collection Parameter

**假设 Query 中存在 `IN` 或者 `NOT IN`，此时可用 Collection 作为参数。**

```java
@Query("select u from User u where u.id in :ids")
List<User> findByIds(@Param("ids") List<Long> ids);
```

### 16.8 Update Queries with @Modifying

**`@Modifying` 注解用于更新数据库。**

#### 16.8.1 JPQL

**返回值表示有多少行数据被更新，indexed 和命名参数都可以用于 `@Modifying`。**

```java
@Modifying
@Query("update User u set u.name = :name where u.id = :id")
int updateName(@Param("id") Long id, @Param("name") String name);
```

#### 16.8.2 Native

（native 版同理）

#### 16.8.3 Inserts

（原文缺失；要点：`@Modifying` 也支持 `INSERT ... SELECT` 这类 DML）

> [!warning] 易错点
> **写了 INSERT/UPDATE/DELETE 的 `@Query` 不加 `@Modifying` ⇒ 抛 `InvalidDataAccessApiUsageException`**。详见第 20 章。

### 16.9 Dynamic Query

**当需要构建的 SQL 是基于运行时才能获取的条件或数据集时，此时无法使用上述静态 SQL，要使用动态 SQL。**

#### 16.9.1 Example of a Dynamic Query

**假设需要查询用户其 email 格式类似一组值，email1, email2, …, emailn，这些值是运行时获取。**
**因为 like 语句是动态组成，因此不知道要增加多少 like 语句在 sql 中。**
**首先需要自定义接口和实现完成动态 sql 的逻辑，其次需要扩展已有的 Repository，将其继承刚才的接口。**

#### 16.9.2 Custom Repositories and the JPA Criteria API

**对于自定义 Repository：**
① **创建一个自定义接口。**
② **实现它通过 JPA Criteria API 去创建动态 SQL。确保该实现类的名称是上述接口名 + `Impl`，Spring 会按照这样的格式去查找接口实现类。**

```java
// ⚠️ 补写：命名必须是「接口名 + Impl」（可配置后缀）
public interface UserRepositoryCustom { List<User> search(String keyword); }

public class UserRepositoryCustomImpl implements UserRepositoryCustom {
    @PersistenceContext private EntityManager em;
    @Override public List<User> search(String keyword) { /* Criteria API 拼装 */ }
}
```

> [!warning] **命名约定是最容易踩的坑**
> **实现类必须叫 `<自定义接口名>Impl`**（默认后缀 `Impl`），否则 Spring Data 找不到实现 ⇒ 启动报 "No property ... found" 或方法无法代理。
> 后缀可用 `@EnableJpaRepositories(repositoryImplementationPostfix = "Impl")` 改。

#### 16.9.3 Extending the Existing Repository

**继承刚才定义的接口：**

```java
public interface UserRepository extends JpaRepository<User, Long>, UserRepositoryCustom { }
```

#### 16.9.4 Using the Repository

（原文使用示例缺失）

## 第 17 章 CrudRepository, JpaRepository, and PagingAndSortingRepository in Spring Data

### 17.2 Spring Data Repositories

① **Each of these defines its own functionality:**

| 接口 | 功能 |
|---|---|
| **`CrudRepository`** | **提供 CRUD 功能** |
| **`PagingAndSortingRepository`** | **提供分页和排序功能** |
| **`JpaRepository`** | **提供 JPA 相关方法，例如 flush 持久化上下文和删除 batch 的 record** |

继承链：

```
CrudRepository  ←  PagingAndSortingRepository  ←  JpaRepository
```

② **假设有一个 Entity，Spring Data 会自动生成实现类以及实现方法基于接口中的命名。**

### 17.3 CrudRepository

（原文方法列表缺失）

| 主要方法（补充） |
|---|
| `save(S)` / `saveAll(Iterable)` |
| `findById(ID)` / `existsById(ID)` |
| `findAll()` / `findAllById(Iterable)` |
| `count()` |
| `delete(T)` / `deleteById(ID)` / `deleteAll()` |

### 17.4 PagingAndSortingRepository

**第二个方法用于分页。**
**`Pageable` 通过三个属性创建：需要显示的页码 / 每页的数量 / 排序。**

```java
// ⚠️ 补写
Pageable pageable = PageRequest.of(0, 10, Sort.by("name").descending());
Page<User> page = repo.findAll(pageable);
```

> [!warning] 易错点
> **页码从 0 开始**（`PageRequest.of(0, size)` 是第一页），API 与前端常见的"第 1 页"差 1 ⇒ **经典 off-by-one bug**。

### 17.5 JpaRepository

（原文方法列表缺失）

| 相对父接口的增强（补充） |
|---|
| `flush()`（**刷新持久化上下文**） |
| `saveAndFlush(S)` |
| `deleteInBatch(Iterable)` / `deleteAllInBatch()`（**批量删除**） |
| `getOne(ID)`（**懒加载引用**，等价于 `getReference`） |
| `findAll(Example<S>)` |

### 17.6 使用这些接口的缺点

① **过度耦合到这些 API，如 `Page` 或 `Pageable`。必须小心不要将其暴露给外部。**
② **通过继承 `CrudRepository` 将获取大部分持久化方法，这在大多数 case 下都很好，但如果需要定制一些方法，比如 `ReadOnlyRepository` 不想要 `save()`/`delete()` 方法时就没办法。**

> [!note] 关键结论
> - **不要把 `Pageable` / `Page` 直接作为 Controller 出参**（会把 Spring Data 类型泄漏到 API 契约）；应转 DTO。
> - 想要"只读 Repository" ⇒ **自定义基础接口 + `@NoRepositoryBean`**（见第 24 章）。

## 第 18 章 Spring Data Composable Repositories

> [!warning] 原文缺此节：编号缺失
> 原文从 `2.` 起（**缺 1**）；`3.` 后直接 `3.3.`（**缺 3.1、3.2**），如实标注。

### 18.2 Maven Dependencies

> [!info] 原文此处缺失
> 要点：同第 17 章的 `spring-boot-starter-data-jpa`。

### 18.3 Background

（总述缺失）

### 18.3.3 Custom Repositories

① **如果我们可以增强我们的 repository，通过编写一个片段接口并实现所需的功能。然后可以将其注入到我们自己的 JPA repository 中。**
② **定义 `CustomItemTypeRepository`（片段接口）。**
   **实现它（需要保证该实现类的命名是接口名 + `Impl`，这是默认的命名规则）。**
   **可通过如下配置改变**（后缀）。
③ **增强之前的 `ItemTypeRepository` 通过上述接口片段。**

```java
// ⚠️ 补写
public interface CustomItemTypeRepository { void deleteCustom(ItemType t); }

public class CustomItemTypeRepositoryImpl implements CustomItemTypeRepository { ... }

public interface ItemTypeRepository
        extends JpaRepository<ItemType, Long>, CustomItemTypeRepository { }   // ← 组合
```

> [!note] 关键结论
> 这就是"**组合优于继承**"在 Repository 上的落地：想加功能就**加一个片段接口**，不动原接口。

### 18.4 Composing Repositories Using Multiple Fragments

**Spring 5 前只能通过一个接口片段增强自己的 repository。在 Spring 5 中，可通过多个接口片段增强。**

```java
public interface MyRepo extends JpaRepository<User, Long>,
                                FragmentA, FragmentB, FragmentC { }   // Spring 5+ 支持多个片段
```

## 第 19 章 Use Criteria Queries in a Spring Data Application

### 19.1 Introduction

**Criteria API 提供一种编程的方式去创建查询，这样可以避免语法错误，因为它使用编译时检查使用 SQL 中的域名和类型是否正确。**
**缺点是需要写很多代码。**

| | 优点 | 缺点 |
|---|---|---|
| Criteria API | **编程式、避免语法错误**（配合 metamodel 可编译期检查） | **需要写很多代码** |

### 19.2 Sample Application

（原文实体类缺失）

### 19.3 @Repository Class

**需要将数据访问逻辑放在 `@Repository` bean 中，如果使用 Criteria API 需要 `EntityManager` 实例。**

流程四步：

1. **首先通过 `EntityManager` 获取 `CriteriaBuilder` 引用，它用于创建查询的不同部分。**
2. **使用 `CriteriaBuilder`，可以创建 `CriteriaQuery<Book>`，用于表示 query 以及结果集的类型（book）。**
3. **之后，创建 `Predicate` 用于构建 Where 条件，通过 `CriteriaQuery.where(Predicate...)`。**
4. **最后，创建 `TypedQuery<Book>` 用于查询结果集。**

**因为将该类注解为 `@Repository`，Spring 会启用 exception translation 对该类。**

```java
// ⚠️ 补写
@Repository
public class BookDaoImpl implements BookDao {
    @PersistenceContext private EntityManager em;

    public List<Book> findByAuthor(String author) {
        CriteriaBuilder cb = em.getCriteriaBuilder();
        CriteriaQuery<Book> cq = cb.createQuery(Book.class);
        Root<Book> root = cq.from(Book.class);
        Predicate p = cb.equal(root.get("author"), author);
        cq.where(p);
        TypedQuery<Book> q = em.createQuery(cq);
        return q.getResultList();
    }
}
```

### 19.4 Extending Repository with Custom Methods

① **可使用组合 repository。**
**定义一个接口片段，其中方法是用于 criteria query。**
**实现类。**
**之前的 Repository 接口可以继承它。**

**对于实现，假设希望 where 条件动态包含 `authorName` 或 `title`，那么可使用 `if` 去判断这两个值是否为空然后确定是否将其作为 where。**
**这种方式导致代码很难维护，多个 if 条件。因此，需要一种外部化这些 predicate 的方式，比如 JPA specifications。**

> [!note] 演进动机
> `if (x != null) predicates.add(...)` 一大堆 ⇒ **难维护** ⇒ 抽成 **Specification**（每个条件一个 Specification，可复用、可组合）。

### 19.5 Using JPA Specifications

① **Spring Data 引入了 `org.springframework.data.jpa.domain.Specification` 接口用于封装一个简单的 `Predicate`。**
② **可以提供方法去创建 `Specification`。**
③ **为了使用它们，我们的 Repository 必须扩展 `org.springframework.data.jpa.repository.JpaSpecificationExecutor<T>`。该接口定义一些方法如：**（见 7.6 的表）
④ **使用它们如下：**
⑤ **如果要使用多个 `Specification`，可使用 `Specification` 带的工具方法拼接。**
⑥ **这种方式让查询更加模块化，也无需像 Criteria API 写太多的样板代码。**
⑦ **这种方式不支持需要查询类型，如 grouping，返回一个不同的类等。**

```java
// ⚠️ 补写
Specification<User> hasName(String n) {
    return (root, query, cb) -> cb.equal(root.get("name"), n);
}
// 组合
repo.findAll(Specification.where(hasName("tom")).and(isAdult()));
```

> [!warning] Specification 的能力边界
> **不支持 `GROUP BY`、不支持自定义投影（返回不同类型）** —— 这类需求回退到 Criteria API 或 `@Query`。

## 第 20 章 Spring Data JPA `@Modifying` Annotation

### 20.2 Querying in Spring Data JPA

**Spring Data JPA 提供三种机制去查询数据库：**

| 机制 | 说明 |
|---|---|
| **Query methods** | **第一种方式使用方法名进行查询** |
| **`@Query` annotation** | **第二种注解方式可以使用 JPQL 和 SQL** |
| **Custom repository implementation** | 自定义实现 |

### 20.3 Using the @Modifying Annotation

**`@Modifying` annotation 用于增强 `@Query` 注解，使它不但用于查询也能用于 `INSERT`、`UPDATE`、`DELETE`，and even `DDL` queries。**

```java
@Modifying
@Query("update User u set u.name = ?1 where u.id = ?2")
int updateName(String name, Long id);
```

> [!warning] 不加 `@Modifying` 的后果
> 执行 update/delete 的 `@Query` 却没有 `@Modifying` ⇒ 抛 **`InvalidDataAccessApiUsageException`（"Executing an update/delete query"）**。
> 原因：Spring Data 按"查询"处理，`entityManager.createQuery()` 而非 `executeUpdate()`。

### 20.4 Managing the Persistence Context

① **上述 query 改变了持久化上下文中 entity 的状态，上下文变得失效了。一种解决方式是使用 `EntityManager.clear()` 去清除持久化上下文，这种方式会在下次操作时，让持久化上下文重新从数据库获取 entity。**
② **但是，这里我们不使用上述方法。而是使用 `@Modifying` 的 `clearAutomatically` property。通过这种方式保证持久化上下文被清除在查询执行后。**
③ **但是如果持久化上下文包含没有刷新的变化呢？此时，直接 clear 就会抛弃这些变化。可使用如下方式避免，它会让 `EntityManager` 在 query 执行前先执行刷新。**

```java
// ⚠️ 补写
@Modifying(clearAutomatically = true, flushAutomatically = true)
@Query("update User u set u.name = ?1 where u.id = ?2")
int updateName(String name, Long id);
```

| 属性 | 作用时机 | 目的 |
|---|---|---|
| **`clearAutomatically`** | **查询执行后** clear | **丢掉失效的一级缓存**，下次从库重取 ⇒ 避免读到旧数据 |
| **`flushAutomatically`** | **查询执行前** flush | **先把未刷新的变更写到库**，避免被 clear 丢掉 |

> [!warning] **本章第一易错点（经典陷阱）**
> 用 `@Modifying` 批量改完后立刻 `findById` ⇒ **拿到的是修改前的旧对象**。
> 因为 update 语句**绕过持久化上下文**直接改库，一级缓存里的实体没更新。
> **解决：`clearAutomatically = true`。**
>
> 但注意：加了 `clearAutomatically` **却没加 `flushAutomatically`** ⇒ **之前 persist 但还没 flush 的变更会被直接丢弃**。两者一般**成对使用**。

## 第 21 章 Spring Data JPA and Null Parameters

> [!warning] 原文缺此节：编号缺失
> 原文 `1.` 之后直接 `3.`（**缺 2**），如实标注。

### 21.1 Overview

**有时候需要查询数据并且给定域的值为 null，有时候需要忽略值为 null 的域。**

### 21.3 Ways to Handle Null Parameters

#### 21.3.1 IS NULL Query

**默认 repository 中方法参数为 null 会自动解释为 `IS NULL`。**

```java
repo.findByEmail(null);   // ⇒ where email is null
```

> [!warning] 易错点
> 传 null **不会**忽略该条件，而是变成 **`IS NULL`** —— 这与很多人以为的"null 参数被忽略"相反。

#### 21.3.2 Avoid null Parameter with Alternative Methods

**有时候需要忽略参数值为 null 并且不将相应的 field 加入到 where 语句，此时可以增加一个方法只包含不是 null 的参数如（假设 email 为 null）。**

**这种方式的缺点是如果增加了多个参数，那么需要各种参数组合的方法。**

| 参数个数 | 需要的方法数 |
|---|---|
| 1 | 2 |
| 3 | **8（2³）** ⇒ 组合爆炸 |

#### 21.3.3 Ignoring null Parameters Using the @Query Annotation

**为了解决上述问题，可如下使用 `@Query`。如果 email 是 null，那么这个语句会一直为 true，不会影响查询条件。**

```java
// ⚠️ 补写
@Query("select u from User u where (:email is null or u.email = :email)"
     + " and (:name is null or u.name = :name)")
List<User> find(@Param("email") String email, @Param("name") String name);
```

> [!note] 关键技巧
> **`:param is null or 字段 = :param`** 是最常用的"动态条件"写法，一个方法搞定所有组合。
> 代价：**SQL 可能变得不利于索引利用**（优化器未必能用上索引），数据量巨大时可考虑 Specification/Querydsl 动态拼 SQL。

## 第 22 章 Spring Data JPA Repository Populators

### 22.1 Introduction

**假设数据定义在 XML 或 JSON 中，可使用 Spring Data JPA repository populator 去支持将这些文件作为数据源。**

### 22.2 Sample Application

（原文实体类与 Repository 缺失）

### 22.3 JSON Repository Populators

- **在 `src/main/resources` 中创建 `fruit-data.json` 文件**
- **`Entity` 类的名称必须和 `_class` 一样，key 必须和 Entity 中字段名一样**
- **定义 repository populator bean 用于读取 `fruit-data.json` 文件，之后 JPA 接口就会用该 Repository 的实现去读取数据**

```json
// ⚠️ 补写
[
  { "_class": "com.demo.Fruit", "name": "apple", "price": 5 },
  { "_class": "com.demo.Fruit", "name": "banana", "price": 3 }
]
```

```java
// ⚠️ 补写
@Bean
public Jackson2RepositoryPopulatorFactoryBean repositoryPopulator() {
    return new Jackson2RepositoryPopulatorFactoryBean(
            new ClassPathResource("fruit-data.json"));
}
```

### 22.4 XML Repository Populators

- **在 `src/main/resources` 中有如下两个 xml（原文 XML 缺失）**
- **加入处理 xml 的 maven 依赖**
- **在实体类上定义 `@XmlRootElement`**
- **在 `@Configuration` 定义 XML Repository populator**

```java
// ⚠️ 补写
@Bean
public UnmarshallerRepositoryPopulatorFactoryBean xmlPopulator() {
    UnmarshallerRepositoryPopulatorFactoryBean fb = new UnmarshallerRepositoryPopulatorFactoryBean();
    fb.setResources(new Resource[]{ new ClassPathResource("fruit-data.xml") });
    return fb;
}
```

> [!note] 适用场景
> **容器初始化时灌基础数据**（字典表、演示数据、集成测试的 fixture）。**它不是生产数据迁移工具**。

## 第 23 章 Spring Data JPA Delete and Relationships

### 23.2 Sample Entity

（原文实体类缺失；相关 CRUD 接口缺失）

### 23.3 Delete from Repository

**通过 `CrudRepository` 中的 `deleteBy` 和 `deleteAll()` 删除。**

### 23.4 Derived Delete Query

**自己实现的 delete 方法必须以 `deleteBy` 开头，返回值是 `long` 表示删除的行数。**
**在 JPA 中进行 Persist 和 delete 需要一个事务，因此必须使用 `@Transactional` 注解。**

```java
@Transactional
long deleteByName(String name);
```

> [!warning] 易错点
> **派生删除方法不加 `@Transactional` ⇒ 抛 `TransactionRequiredException`**（呼应第 9 章）。
> 注意：Spring Data 自带的 `delete(T)`/`deleteById` 由 `SimpleJpaRepository` 上的 `@Transactional` 兜了；**自定义的删除方法必须自己加**。

### 23.5 Custom Delete Query

**它和 delete 方法的区别是，上述方式直接运行一个 delete 语句。而 delete 方法是先进行一次读取，再将读到的数据一个接一个删除。**

| 方式 | SQL | 性能 |
|---|---|---|
| **`deleteBy...`（派生 / Repository 自带）** | **`SELECT ...` 读出实体 → 逐条 `DELETE`** | 慢（2 次往返 + N 条 delete），**但会级联、会触发生命周期回调** |
| **`@Modifying @Query("delete from ...")`** | **一条 `DELETE`** | **快**，**但不级联、不触发 `@PreRemove`、不更新持久化上下文** |

> [!warning] 关键取舍
> 要"级联删除 + 审计/回调" ⇒ 用 **`delete()` 或配 `cascade`**；
> 要"几十万行高效清理" ⇒ 用 **`@Modifying` 的批量 delete**，但记得 **`clearAutomatically`**（见第 20 章）。

## 第 24 章 Spring Data JPA – Adding a Method in All Repositories

**需要给所有的 Repository 中加入一个方法。**

### 24.2 Defining a Base Repository Interface

**新创建一个接口定义需要增加的方法，该接口继承 `JpaRepository` 以便它有一些常规 JPA 方法。**
**`@NoRepositoryBean` 指示 Spring 不要创建该接口的实现，否则默认情况下，Spring 会自动创建所有 Repository 子接口的实现。**

```java
// ⚠️ 补写
@NoRepositoryBean                                  // ★ 关键：不为它生成代理
public interface ExtendedRepository<T, ID> extends JpaRepository<T, ID> {
    List<T> findByAttributeContainsText(String text);
}
```

> [!warning] 忘了 `@NoRepositoryBean` 的后果
> Spring Data 会把这个**中间接口当成 Repository bean 去实例化** ⇒ 启动失败（无法确定 domain 类型）。

### 24.3 Implementing a Base Class

**实现上述定义的接口。**
**`SimpleJpaRepository` 类是 Spring 默认类用于提供 repository 接口的实现。它要求构造方法包含 `JpaEntityInformation` and `EntityManager` 参数，用于调用父类构造函数。**

```java
// ⚠️ 补写
public class ExtendedRepositoryImpl<T, ID>
        extends SimpleJpaRepository<T, ID> implements ExtendedRepository<T, ID> {

    private final EntityManager em;

    public ExtendedRepositoryImpl(JpaEntityInformation<T, ?> ei, EntityManager em) {
        super(ei, em);
        this.em = em;
    }

    @Override public List<T> findByAttributeContainsText(String text) { /* ... */ }
}
```

### 24.4 JPA Configuration

**告知 Spring 使用自定义的 class 代替默认的去构建 repository 的实现，可使用 `repositoryBaseClass` 属性。**

```java
// ⚠️ 补写
@EnableJpaRepositories(
    basePackages = "com.demo.repository",
    repositoryBaseClass = ExtendedRepositoryImpl.class)
```

### 24.5 Creating an Entity Repository

**创建一个实体类。为该实体类创建 DAO，该 DAO 扩展于 `ExtendedRepository`。**
**此时，我们的 Repository 有自定义方法 `findByAttributeContainsText()`。**

### 24.6 Testing the Repository

（原文测试代码缺失）

> [!note] 关联
> 这正是第 17.6 章提到的"想要 `ReadOnlyRepository`（去掉 save/delete）"的实现路径：**自定义基类 + `@NoRepositoryBean` + `repositoryBaseClass`**。

## 第 25 章 Spring JPA – Multiple Databases

> [!warning] 原文缺此节：编号缺失
> 原文从 `2.` 起（**缺 1**），如实标注。

### 25.2 The Entities

**假设两个实体类代表不同数据库中的表。**（原文实体类缺失）

### 25.3 The JPA Repositories

（原文两个 Repository 接口缺失）

### 25.4 Configure JPA with Java

**需要有两种配置类，一个对 User，一个对 Product。每种配置类包含如下：**

| 组件 | 说明 |
|---|---|
| `DataSource` | 各库独立的数据源 |
| `EntityManagerFactory` | **各自的 `packagesToScan` 指定各自包名** |
| `TransactionManager` | **各自的 `JpaTransactionManager`** |
| `@EnableJpaRepositories` | **各自的 `basePackages` + `entityManagerFactoryRef` + `transactionManagerRef`** |

**`@Primary` 注解表示当有多个实现类时，标注该注解的实现类会被优先注入。当需要显式的 transactionManager 时，很有用。**

**对 product，有类似代码。**

```java
// ⚠️ 补写
@Configuration
@EnableTransactionManagement
@EnableJpaRepositories(
    basePackages = "com.demo.user",
    entityManagerFactoryRef = "userEntityManagerFactory",
    transactionManagerRef  = "userTransactionManager")
public class UserDbConfig { /* DataSource + EMF + TM，其中 user 标 @Primary */ }
```

> [!warning] **多数据源三大坑**
> 1. **两个库的实体必须分包隔离**（`packagesToScan` 不重叠），否则实体会被两边重复扫描。
> 2. **必须指定 `transactionManagerRef`**，否则默认用 `@Primary` 那个 ⇒ 事务作用错库。
> 3. **`@EnableJpaRepositories` 的 `basePackages` 也必须隔离**，否则 Repository 被注册两次。

### 25.5 Simple Test

**`@Test` 方法上使用不同的 transactionManager。**

```java
@Transactional("productTransactionManager")   // 显式指定
```

### 25.6 Multiple Databases in Spring Boot

**默认，Spring Boot 使用默认的前缀 `spring.datasource.*` 去配置 datasource。**
**配置第二个（用自定义前缀）。**
**类似上面定义 transactionManager 和 EntityManager，但此时 DataSource 可如下配置，datasource 配置在 `persistence-multiple-db-boot.properties` 定义。**

```properties
# ⚠️ 补写（Boot 情形）
spring.datasource.url=jdbc:mysql://localhost:3306/userdb
app.datasource.product.url=jdbc:mysql://localhost:3306/productdb
app.datasource.product.username=root
app.datasource.product.password=root
```

```java
@Bean
@ConfigurationProperties("app.datasource.product")     // ← 自定义前缀
public DataSourceProperties productDataSourceProperties() { return new DataSourceProperties(); }

@Bean
public DataSource productDataSource() {
    return productDataSourceProperties().initializeDataSourceBuilder().build();
}
```

> [!note] 关键结论
> Boot 里配第二个数据源的核心是 **`@ConfigurationProperties("自定义前缀")` + `DataSourceProperties`**，
> 再由它 `initializeDataSourceBuilder().build()` 得到 DataSource —— **不要**手抄一堆 `setUrl/setUsername`。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
>
> **规范与配置**
> 1. JPA 的三种实现？它的宗旨是什么？为什么强调"脱离容器"？
> 2. JPA 的三大技术组成分别起什么作用？
> 3. `persistence.xml` 必须放在哪个路径？放错会报什么？
> 4. **`hbm2ddl.auto` 四个取值的精确行为**？`update` 对"删属性/改类型"的处理？
> 5. **开发/测试/生产三个阶段分别该用哪个取值**，理由？
> 6. 生产为什么不能用 `update`？（至少答 3 条）
>
> **实体映射**
> 7. 四种主键生成策略（`AUTO/IDENTITY/TABLE/SEQUENCE`）的要点？默认哪个？Oracle 用哪个？
> 8. 哪个主键策略会禁用批量插入？为什么？
> 9. `@Column` 的九个属性分别是什么？（含 `insertable/updatable/precision/scale`）
> 10. `@Basic` 与 `@Column` 的分工？`optional` vs `nullable`？
> 11. `@Embeddable` 不加会落成什么列类型？
> 12. `@Size` / `@Length` / `@Column(length)` 三者归属与作用？
> 13. `@SqlResultSetMapping` 三种成员类型？多个 `@ColumnResult` 时返回什么类型？
> 14. 实体默认值的两种方式（`Java 字段初始化` vs `columnDefinition`）差异？
> 15. `EntityManagerFactory` 与 `EntityManager` 的类比、线程安全、数量？
> 16. 一级缓存的两个清除方法？
> 17. 二级缓存的查找顺序？**它能缓存 JPQL 查询结果吗**？优缺点与适用场景？
> 18. **`find` vs `getReference` 的四点差异**（何时发 SQL / 查不到如何 / 能否判 null / 实现机制）？
> 19. **merge 的四个 Case** 全背出来。忘了接收返回值会怎样？
> 20. 批量插入必须做的哪几件事？
> 21. **实体的四态**，托管状态的脏检查原理（快照怎么工作）？
> 22. 为什么"没调 merge 却发出 UPDATE"？
>
> **关系映射**
> 23. `@ManyToOne` 默认 fetch 是什么？`fetch` 属性怎么改？
> 24. 多对一插入为什么建议"先一后多"？
> 25. 一对多删除默认行为？怎么改成级联删除？
> 26. 双向一对多为什么会多发 update？怎么消除？
> 27. **`mappedBy` 之后还能用 `@JoinColumn` 吗**？会怎样？
> 28. 双向关系 + `toString()` 会出什么错？三种解决办法？
> 29. **双向一对一反向侧的 LAZY 为什么失效**？
> 30. `@MapsId` 的作用？三种一对一实现各自的适用？
> 31. 多对多 `@JoinTable` 的 `joinColumns` 与 `inverseJoinColumns` 各指谁？
> 32. **`mappedBy` 填的是属性名还是列名**？填错会怎样？
> 33. 只改 inverse side 为什么不会写库？
>
> **JPQL / 查询**
> 34. `Query` 接口的主要方法（`getResultList` / `getSingleResult` / `executeUpdate` / 分页 / FlushMode）？
> 35. `FlushModeType` 两个取值的语义？
> 36. **JPQL 里何时用类名、何时用表名**？举个例。
> 37. 只查部分属性默认返回什么？怎么返回对象？
> 38. native query 返回 `List<Object[]>` 还是 `List<Object>` 的判断依据？
> 39. Criteria API 的两个缺点？→ Specification 解决了什么、还有什么不支持？
> 40. Querydsl 两种使用风格各自的优劣？`Qxxx` 类怎么来的？
> 41. `QueryDslPredicateExecutor` 的四个方法？`findAll` 的四个重载分别是什么？
>
> **Join**
> 42. 隐式 inner join 何时发生？集合关联为什么必须显式 join？
> 43. JPA 不支持哪种隐式 join？
> 44. **`JOIN` 与 `JOIN FETCH` 的本质差别**？
>
> **事务与锁**
> 45. `TransactionRequiredException` 的成因与两类场景（`persist/delete`、悲观锁）？
> 46. `@Transactional` 自调用不生效怎么解？
> 47. 为什么要把发邮件移出事务？
> 48. 乐观锁靠什么注解实现？UPDATE 的 SQL 长什么样？
> 49. 五种 `LockModeType` 各自的语义？`PESSIMISTIC_READ` vs `PESSIMISTIC_WRITE`？
> 50. Book/Shelf 例子说明为什么需要 `OPTIMISTIC_FORCE_INCREMENT`？
>
> **性能与其他**
> 51. N+1 问题的定义与三解法？
> 52. EntityGraph vs JOIN FETCH 的取舍？
> 53. `AttributeConverter` 的两个泛型各是什么？
> 54. 集合字段不加 `@ElementCollection` 会怎样？`STUDENT_TAGS` 表怎么来的？
>
> **Spring Data JPA**
> 55. 四种自定义查询方式？
> 56. 自定义 Repository 实现类的命名约定是什么？
> 57. `Repository` 三接口的继承链与各自职责？
> 58. `Pageable` 三属性？页码从几开始？
> 59. 直接用 Repository 接口的两个缺点？
> 60. Spring 5 前后"组合 Repository"的能力差别？
> 61. `@Query` 的优先级 vs `@NamedQuery`？最佳实践位置？
> 62. **`Sort` 在 JPQL / native / 派生方法 三种情况下能否使用**？
> 63. native 查询分页必须加什么属性？为什么？
> 64. 不加 `@Modifying` 执行 update 会怎样？
> 65. **`clearAutomatically` 与 `flushAutomatically` 各自的时机与目的**？只加前者会有什么后果？
> 66. 方法参数为 null 的默认行为是 `IS NULL` 还是忽略？怎么做到忽略？
> 67. 派生删除 vs `@Modifying` 批量删除的差别（SQL 层面）？派生删除必须加什么注解？
> 68. `@NoRepositoryBean` 的作用？忘了会怎样？
> 69. 自定义全局 Repository 基类的四步？
> 70. 多数据源配置的三大坑？

## 相关笔记

- [[JPA]]
- **Hibernate**
- **Spring Data JPA**
- **ORM**
- **EntityManager**
- **持久化上下文**
- **一级缓存**
- **二级缓存**
- **脏检查**
- **JPQL**
- **Criteria API**
- **Specification**
- **Querydsl**
- **EntityGraph**
- **N+1问题**
- **乐观锁**
- **悲观锁**
- **TransactionTemplate**
- **Transactional**
- **多数据源**
- **Modifying**
- **Repository**

