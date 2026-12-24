---
title: "Ehcache Integrations（Ehcache 集成指南）"
source: "Integrations.pdf"
author: ""
tags:
  - 后端开发
  - 缓存
  - Ehcache
  - Spring
  - Hibernate
  - 集成
  - 复习笔记
date: 2026-09-24
type: review-note
pages: 56
status: 精读完成
rating: 核心必复习
source_chars: 82871
---

# Ehcache Integrations（Ehcache 集成指南）

> [!abstract] 全文主线
> 这是 **Ehcache 2.10.4（Innovation Release，2017-04，Document ID: `EHC-INT-2104-20170419`）** 官方**集成手册**。全文 11 章，回答一个问题：**Ehcache 怎么塞进别人的技术栈里**。
> 五大主线：
> 1. **ORM 集成（最重要）** —— 作为 **Hibernate** / **OpenJPA** 的 **二级缓存**（second-level cache）provider，含 region factory、实体/集合/**查询缓存**三类命名的 ehcache.xml 配置、**缓存策略**（read-only / nonstrict-read-write / read-write / transactional）与 UpdateTimestampsCache 失效机制。
> 2. **Spring Cache 集成** —— Spring 3.1 起用 `org.springframework.cache` 抽象 + `EhCacheCacheManager`；Spring 2.5–3.0 用旧的 `EhCacheFactoryBean` / `EhCacheManagerFactoryBean`；`@Cacheable` / `@CacheEvict` / `@CachePut` 注解语义。
> 3. **Web / 容器集成** —— **Tomcat**（web session 复制 + classloader 陷阱）、Google App Engine（GAE，因限制必须放 war 自带 jar、只能用地堆/无 disk store）、GlassFish（Java Agent）、**Grails**（Springcache 插件）、ColdFusion（CFML 里直接 `CFOBJECT` 调 Ehcache）。
> 4. **脚本语言集成** —— JRuby / Rails：`jruby-ehcache` gem、`Ehcache::CacheManager` Ruby API、Rails 里替换 fragment/page/action cache、加 off-heap（BigMemory）。
> 5. **标准 API** —— **JSR107 / JCache**（Ehcache 是 JSR107 的 reference implementation 血统）、JDBC 结果集缓存 DAO 模式。
>
> 复习目标：能**不看文档**地写出每一集成的「依赖坐标 → 配置项（含原样 XML/Java Config）→ 关键类 → 缓存策略 → 事务一致性 → 坑」六件套。

> [!note] 适用范围
> 原文第 2 页明确：*"This document applies to Ehcache Version 2.10.4 and to all subsequent releases."* 也就是本指南对 **2.10.4 及之后所有发布版**有效。

> [!warning] 语料抽取缺陷（如实标注）
> 本 PDF 抽取时 **`ff` / `fi` / `tt` 等连字符（ligature）全部丢失**，导致 `Terracotta` 变成 `Terraco a`、`committer` 变成 `commi er`、`http://` 变成 `h p://`。本笔记已按语义还原术语与 URL，不再逐字保持乱码形态。此外原文中若干** contradicts（自相矛盾）与缺字**已在对应位置显式标注。

---

## 目录概览

| 章 | 标题 | 页码 | 一句话定位 |
|---|---|---|---|
| 1 | Using Ehcache with Hibernate | p5–16 | provider 坐标 + region factory + ehcache.xml 三类缓存 + **缓存策略** + FAQ |
| 2 | Using Ehcache with ColdFusion | p17–18 | CFML 里直接用 `CFOBJECT` 操作 `CacheManager` |
| 3 | Using Ehcache with Spring | p19–22 | Spring 3.1 Cache 抽象 vs 旧 `FactoryBean` 写法 + 缓存注解 |
| 4 | Using Ehcache with JRuby and Rails | p23–30 | `jruby-ehcache` gem / Rails 三大 cache store / off-heap |
| 5 | Using Ehcache with the Google App Engine | p31–34 | GAE 沙箱限制下的 ehcache.xml 与排错 |
| 6 | Using Ehcache with Tomcat | p35–36 | 容器内嵌 + session 复制 + redeploy 泄漏陷阱 |
| 7 | Using Ehcache with JDBC | p37–42 | 在 DAO/DAL 层缓存 JDBC `RowSet` |
| 8 | Using Ehcache with OpenJPA | p43–46 | OpenJPA 二级缓存/查询缓存 + 默认缓存 + 排错 |
| 9 | Using Ehcache with Grails | p47–50 | Springcache 插件 / Web session 缓存 |
| 10 | Using Ehcache with GlassFish | p51–54 | 已测试版本 + 部署样例 + 排错 |
| 11 | Using Ehcache with **JSR107** | p55–? | JSR107 **JCache** API 支持说明 |

> [!tip] 复习优先级建议
> **Ch1（Hibernate）> Ch3（Spring）> Ch11（JSR107）> Ch6/Ch10（Web 容器）> Ch7/Ch8（JDBC/OpenJPA）> Ch4/Ch9（脚本语言/Grails）> Ch2/Ch5（ColdFusion/GAE，历史价值）**。第 1、3 章是 Java 后端日常真正用到的部分，必须能默写配置。

---

### 1 Using Ehcache with Hibernate（p5）

> [!abstract] 本章主线
> 用 **Ehcache** 给 **Hibernate** 做 **二级缓存**（second-level cache，简称 L2），把「高频查询/实体/集合」挡在数据库之前。全章按「安装 → provider/region factory → 开关 → 实体配置 → ehcache.xml → 性能/监控/FAQ」推进，共 12 个二级小节。**这是全文最重的一章（p5–16，占全书 1/5）。**

> [!info] 建议复习原书图表：第 5 页章节导图（Chapter 1 目录页）
> 该页给出本章 12 个小节的流水线顺序；核心结论是**每一步都是独立的开关：装包 ≠ 配 provider ≠ 开二级缓存 ≠ 给实体打 @Cache ≠ 写 ehcache.xml**，少任何一步都不会有缓存效果——这是排查「配了但没生效」的清单。

#### About Using Ehcache with Hibernate（p6）

**Terracotta 给 Hibernate 提速的三件套：**

| 方案 | 原文描述 | 作用机理 |
|---|---|---|
| Ehcache as a plug-in second-level cache for Hibernate | "Automatically cache common queries in memory to substantially lower latency" | 自动把常用查询结果放内存，大幅降延迟 |
| BigMemory for an in-memory store | "Leverage off-heap physical memory ... out of reach of Java garbage collection" | 堆外（off-heap）存储，**脱离 **GC** 管辖**，让更大数据集贴近应用 |
| Automatic Resource Control for intelligent caching | "Pin the hot set in memory ... avoid OutOfMemory errors" | 把**热集（hot set）钉在内存**，配合细粒度容量控制避免 OOM |

> [!note] 核心考点
> 一句话：**延迟靠 L2 cache，容量靠 BigMemory（堆外），稳定性靠 ARC（自动资源控制）**。三者解决的问题不同，不要混为一谈。

- **"Ehcache 是 Hibernate 一等公民"的依据**：Hibernate 的维护者 **Gavin King 同时也是 BigMemory Go's Ehcache 项目的 committer**；自 2009 年起 **Greg Luck 成为 Hibernate 项目的 committer**（见 FAQ）。这是官方给出的「长期兼容承诺」的政治保证。

**配置五步流水线（原文 p6 明确列出的 basic steps）：**

1. **下载安装** —— Downloading and Installing Ehcache for Hibernate（p7）
2. **配 provider** —— Configuring Ehcache as the Second-Level Cache Provider（p8）
3. **开开关** —— Enabling Second-Level Cache and Query Cache Settings（p8）
4. **给实体/集合/查询开缓存** —— Configuring Hibernate Entities to use Second-Level Caching（p9）
5. **写 ehcache.xml** —— Configuring ehcache.xml Settings（p10）

> [!warning] 易错点：Hibernate 4.x + Ehcache 2.7.5+ 必须打补丁
> 原文 **Important Notices - PLEASE READ**（p6）：
> *"In order for Hibernate 4.x to work with Ehcache 2.7.5 or higher, you need to install a patch."*
> 问题见 Hibernate JIRA **HHH-8732**：`https://hibernate.atlassian.net/browse/HHH-8732`
>
> **补丁不是 JAR**，原文 p7 Note 强调：*"The patch is a CODE PATCH that you need to apply to the Hibernate 4 source. Afterwards you need to re-build the Hibernate artifacts."* —— 拿源码打补丁再重新出包，**没有二进制版**。

**打补丁五步（p7，原文编号）：**

1. 取补丁：`https://github.com/hibernate/hibernate-orm/pull/643.patch`
2. 取 Hibernate 4.x 源码，例如 `https://github.com/hibernate/hibernate-orm/tree/4.3`
3. 用补丁 patch 源码
4. 构建 Hibernate artifacts（源码页有说明）
5. 项目里引用**自己构建出来的** Hibernate artifacts

> [!question] 自测
> Q：为什么 Ehcache 2.7.5 之后 Hibernate 4.x 需要源码级补丁？
> A：因为 Ehcache 侧改变了 region factory 的 SPI 实现/类加载契约，而 Hibernate 4.x 发行包里的二进制未同步；官方给的修复是 PR 643 的源码补丁，必须自行 rebuild。

- 老用户迁移提示：**Ehcache 2.0 之前**的用户先读 Upgrading from Ehcache Versions Prior to 2.0（p14），那里是 **Hibernate 3** 的说明。

#### Downloading and Installing Ehcache for Hibernate（p7）

- **Hibernate provider 在 `ehcache-core` 模块里**（不是独立 integration jar）。
- 下载地址：`http://sourceforge.net/projects/ehcache/files/ehcache-core/`

> [!note] 考点
> 这句话容易被忽略：**没有专门的 "hibernate 插件包"**，二级缓存 provider（`net.sf.ehcache.hibernate.*` / `org.hibernate.cache.ehcache.*`）随 core 提供。真正需要在 Maven 里额外引入的是 Hibernate 侧的 **`hibernate-ehcache`** 桥接模块（见下节）。

#### Building with Maven（p7）

> [!warning] 版本选择原则
> 原文：*"Dependency versions vary with the specific kit you intend to use. **Since kits are guaranteed to contain compatible artifacts**, find the artifact versions you need by downloading a kit."*
> —— kit（官方打包好的发行套件）里的版本组合是**官方验证过兼容的**，不要自己乱挑版本号。

**① 仓库（pom.xml）：**

```xml
<repository> 
   <id>terracotta-releases</id> 
   <url>http://www.terracotta.org/download/reflector/releases</url> 
   <releases><enabled>true</enabled></releases> 
   <snapshots><enabled>false</enabled></snapshots> 
</repository>
```

**② Ehcache core 依赖（pom.xml）：**

```xml
<dependency> 
   <groupId>net.sf.ehcache</groupId> 
   <artifactId>ehcache-core</artifactId> 
   <version>${ehcacheVersion}</version> 
</dependency>
```

**③ Hibernate-Ehcache 集成依赖（pom.xml）：**

```xml
<dependency> 
  <groupId>org.hibernate</groupId> 
  <artifactId>hibernate-ehcache</artifactId> 
  <version>${hibernateVersion}</version> 
</dependency>
```

**④ 具体示例（Hibernate 4.0.0，p8）：**

```xml
<dependency> 
  <groupId>org.hibernate</groupId> 
  <artifactId>hibernate-ehcache</artifactId> 
  <version>4.0.0</version> 
</dependency>
```

> [!warning] 易错点
> p8 Note：*"Some versions of Hibernate-Ehcache may have a dependency on a specific version of Ehcache. Check the Hibernate-Ehcache POM for more information."*
> —— **Hibernate-Ehcache 的 POM 里可能钉死某个 Ehcache 版本**，可能与你自己声明的 `${ehcacheVersion}` 冲突，配之前务必看它的 POM。

#### Configuring Ehcache as the Second-Level Cache Provider（p8）

> [!tip] 本节定位
> 一句话：**改 `hibernate.cache.region.factory_class` 一个属性**，把 Hibernate 的缓存区（region）工厂换成 Ehcache 的实现。配置载体可以是 `hibernate.cfg.xml`、`hibernate.properties` 或 Spring（下面示例用 `hibernate.cfg.xml`）。

##### Hibernate 3.3 and higher（p8）

**每次创建新实例（instance creation）：**

```xml
<property name="hibernate.cache.region.factory_class"> 
         net.sf.ehcache.hibernate.EhCacheRegionFactory</property>
```

**强制 Hibernate 使用 Ehcache CacheManager 的单例：**

```xml
<property name="hibernate.cache.region.factory_class"> 
         net.sf.ehcache.hibernate.SingletonEhCacheRegionFactory</property>
```

##### Hibernate 4.x（p8）

**每次创建新实例：**

```xml
<property name="hibernate.cache.region.factory_class"> 
         org.hibernate.cache.ehcache.EhCacheRegionFactory</property>
```

**强制单例：**

```xml
<property name="hibernate.cache.region.factory_class"> 
         org.hibernate.cache.ehcache.SingletonEhCacheRegionFactory</property>
```

> [!note] 核心考点：包名变了，类名没变
> | Hibernate 版本 | 包名 | 类名 |
> |---|---|---|
> | 3.3+（含 3.5） | `net.sf.ehcache.hibernate` | `EhCacheRegionFactory` / `SingletonEhCacheRegionFactory` |
> | 4.x | `org.hibernate.cache.ehcache` | `EhCacheRegionFactory` / `SingletonEhCacheRegionFactory` |
>
> 两个 factory 的区别只有一个：**是否复用同一个 Ehcache **CacheManager** 单例**。`Singleton*` 用单例，`EhCacheRegionFactory`（非 Singleton）每次都新建 CacheManager 实例。
> 选哪个？见 FAQ 第一条：一般建议**应用的 CacheManager 与 Hibernate 的 CacheManager 分开**，所以默认用非 Singleton 的 `EhCacheRegionFactory`，除非多个 Hibernate 实例需要共享同一份配置（且此时要配 `ConfigurationResourceName`）。

#### Enabling Second-Level Cache and Query Cache Settings（p8）

> [!warning] 最经典的新手坑
> 原文：*"you will need to turn on the second-level cache (**by default it is configured to off - 'false' - by Hibernate**)".*
> —— **Hibernate 默认关闭二级缓存**。只配 provider 是没用的，必须显式开：
> ```xml
> <property name="hibernate.cache.use_second_level_cache">true</property>
> ```

**开 **查询缓存**（可选）：**

```xml
<property name="hibernate.cache.use_query_cache">true</property>
```

> [!note] 二级缓存 vs 查询缓存
> - `hibernate.cache.use_second_level_cache` → **实体/集合缓存**（按 id 取值）
> - `hibernate.cache.use_query_cache` → **查询结果集缓存**（按 SQL+参数 取值），还要在代码里 `query.setCacheable(true)`（见 p13 Using Query Caches）
>
> 两者**互不替代**，查询缓存只缓存 id 列表，命中后再去二级缓存拿实体——**所以只开查询缓存不开二级缓存，命中后仍会逐个回库**。

##### Setting the ConfigurationResourceName Property（p9）

- 用途：**指定该 Hibernate 实例用哪个 Ehcache 配置文件**。可选。
- 资源在 **classpath 根目录**下搜索。
- 存在意义：**同一个 JVM 里存在多个 CacheManager 时**，告诉 Hibernate 用哪份配置。示例文件名 `"ehcache-2.xml"`。
- 属性写法：
  ```
  net.sf.ehcache.configurationResourceName=/name_of_ehcache .xml
  ```
  > [!warning] 原文笔误（如实标注）
  > 原文该行写成 `net.sf.ehcache.configurationResourceName=/name_of_ehcache .xml`——**文件名中间有一个多余空格**（`ehcache` 与 `.xml` 之间）。语义上应为 `/name_of_ehcache.xml`。此处按原文保留并标注。

- 最佳实践：*"When using multiple Hibernate instances, it is recommended to use multiple **non-singleton** providers or region factories, each with a dedicated Ehcache configuration resource."*
  —— 多 Hibernate 实例 ⇒ 用**非单例** factory **且每个配不同 configuration resource**。

##### Setting the Hibernate Cache Provider Programmatically（p9）

可以在**创建 SessionFactory 之前**用代码设置：

```java
Configuration.setProperty("hibernate.cache.region.factory_class", 
                     "net.sf.ehcache.hibernate.EhCacheRegionFactory")
```

> [!note] 考点
> Hibernate 4 请把上面第二参数换成 `org.hibernate.cache.ehcache.EhCacheRegionFactory`。关键约束是**必须在 `buildSessionFactory()` 之前**设置，之后无效。

##### Putting it all Together（p9）

**hibernate.cfg.xml 完整开关组合（Hibernate 3.3+ 包名）：**

```xml
<property name="hibernate.cache.use_second_level_cache">true</property> 
<property name="hibernate.cache.use_query_cache">true</property> 
<property name="hibernate.cache.region.factory_class"> 
     net.sf.ehcache.hibernate.EhCacheRegionFactory</property>
```

**等价的 Spring 配置（`<prop>` 形式）：**

```xml
<prop key="hibernate.cache.use_second_level_cache">true</prop> 
<prop key="hibernate.cache.use_query_cache">true</prop> 
<prop key="hibernate.cache.region.factory_class"> 
     net.sf.ehcache.hibernate.EhCacheRegionFactory</prop>
```

> [!warning] 易错点
> 原文 p9 末尾再次强调：**Hibernate 4 用 `org.hibernate.cache.ehcache.EhCacheRegionFactory`**，不是 `net.sf.ehcache.hibernate.*`。上面两份示例都是 3.x 包名。

> [!info] 建议复习原书代码块：p9 "Putting it all Together" 双配置对照
> 该代码块并列给出 `hibernate.cfg.xml` 与 Spring `<prop>` 两种载体；核心结论是**同一组 key 在两种载体下完全一致，只是 `<property name=...>` 换成 `<prop key=...>`**，迁移时只需换标签。

#### Configuring Hibernate Entities to use Second-Level Caching（p9）

> [!tip] 本节定位
> 上一节是「全局开关」，本节是「**逐个实体签字**」—— Hibernate 必须被告知哪些 entity / collection / query 要缓存。

**原始映射文件（未启用缓存）：**

```xml
<hibernate-mapping> 
<class 
name="com.somecompany.someproject.domain.Country" 
table="ut_Countries" 
dynamic-update="false" 
dynamic-insert="false" 
> 
... 
</class> 
</hibernate-mapping>
```

**启用缓存：加一个 `<cache>` 元素（p10）：**

```xml
<cache usage="read-write|nonstrict-read-write|read-only" />
```

**完整示例：**

```xml
<hibernate-mapping> 
<class 
name="com.somecompany.someproject.domain.Country" 
table="ut_Countries" 
dynamic-update="false" 
dynamic-insert="false" 
> 
 <cache usage="read-write" /> 
... 
</class> 
</hibernate-mapping>
```

**等价的注解写法（p10）：**

```java
@Entity 
@Cache(usage = CacheConcurrencyStrategy.READ_WRITE) 
public class Country { 
... 
}
```

> [!note] 核心考点：XML 与注解的 strategy 命名对照
> | XML `usage` | 注解常量 |
> |---|---|
> | `read-only` | `CacheConcurrencyStrategy.READ_ONLY` |
> | `nonstrict-read-write` | `CacheConcurrencyStrategy.NONSTRICT_READ_WRITE` |
> | `read-write` | `CacheConcurrencyStrategy.READ_WRITE` |
> | `transactional` | `CacheConcurrencyStrategy.TRANSACTIONAL` |
>
> `org.hibernate.annotations.Cache` / `CacheConcurrencyStrategy`（Hibernate 3/4）。**注意别与 Spring 的 `@Cacheable`、JPA 2.0 的 `@javax.persistence.Cacheable` 混淆**——这三者名字像但完全不是一回事（见 #### FAQ 与第 3 章）。

##### Definition of the Different Cache Strategies（p10）

**原文给出的三种策略定义（逐条对应）：**

| 策略 | 原文定义（要点） | 并发语义 |
|---|---|---|
| **read-only** | "Caches data that is **never updated**." | 只读数据；最简单、最快；更新会抛异常/行为未定义 |
| **nonstrict-read-write** | "Caches data that is sometimes updated **without ever locking the cache**. ... makes **no guarantee** that the item returned from the cache is the latest version available in the database. **Configure your cache timeout accordingly.**" | **不锁缓存**，读到的可能是旧值（**缓存一致性**弱），靠超时(timeout)兜底 |
| **read-write** | "Caches data that is sometimes updated **while maintaining the semantics of 'read committed' isolation level**. If the database is set to 'repeatable read,' this concurrency strategy **almost** maintains the semantics. **Repeatable read isolation is compromised in the case of concurrent writes.**" | 维持**读已提交（read committed）**语义；DB 若是可重复读，只能"几乎"维持——**并发写时会破坏可重复读** |

> [!warning] 考点 + 原文缺失标注
> 1. **`transactional` 在"策略定义"这一节里没有列出**——p10 的 Definition 小节只给了 read-only / nonstrict-read-write / read-write 三条；但 **p15 的 FAQ 明确说支持 transactional**（*"Does BigMemory Go support the transactional strategy? Yes. It was introduced in Ehcache 2.1."* 以及 *"Are Hibernate transactions supported? ... has support for Hibernate entities configured with `<cache usage="transactional"/>`"*）。
>    ⇒ **这不是矛盾，是本章定义小节不完整**；复习时要把 transactional 补进去。本笔记在下一张对比表里补全。
> 2. 原文把 `<cache usage=>` 的可选值写成 `read-write|nonstrict-read-write|read-only`（p10），同样**未包含 transactional**，与上一条一致地"定义处漏写"。

**补全后的四策略横向对比（结合原文 p10 定义 + p15 FAQ + p16 soft lock 说明）：**

| 策略 | 是否加锁 | 隔离级别语义 | 适用数据 | 原文依据 |
|---|---|---|---|---|
| `read-only` | 否 | — （数据永不更新） | 字典表、配置表 | p10 定义 |
| `nonstrict-read-write` | **否**（never locking） | **无保证**，靠 cache timeout 兜底 | 极少更新、能容忍脏读 | p10 定义 |
| `read-write` | **是**（soft lock，见 p16） | **read committed**；repeatable read 在并发写下会退化 | 一般读写实体 | p10 定义 + p16 FAQ |
| `transactional` | 是（真实事务/XA 级） | full transactional | JTA 环境 | p15 FAQ（**定义节缺**） |

> [!question] 自测
> Q：`read-write` 到底"保证"了什么？为什么 repeatable read 会失效？
> A：它保证**读已提交**（不会读到未提交的中间态，靠 soft lock 强制两阶段提交期间穿透到数据库）；但它不保证同一事务内两次读到同一结果——**并发写**会让第二次读看到新值，因此 repeatable read 语义被破坏。

#### Configuring ehcache.xml Settings（p10）

> [!abstract] 本节主线
> **"Because the ehcache.xml file has a defaultCache, caches will always be created when required by Hibernate."** —— 即使你不配任何 `<cache>`，Hibernate 要的缓存也**总会被创建**（用 defaultCache 的模板）。
> 但显式配置每个缓存**尤其重要**，原因原文说得很直白：*"Hibernate caches are populated from databases, and there is **potential for them to become very large**."*
> 控量手段：**用 `maxEntriesLocalHeap` 封顶**，并指定超出后是否向磁盘 swap（`<persistence strategy="localTempSwap"/>`）。

> [!warning] 易错点
> 如果**不显式配**，所有 Hibernate region 都会套用 `defaultCache`——如果你的 defaultCache 是 `eternal="true"` 且无上限，缓存会**无限增长**直到 OOM。**生产环境必须为 Hibernate region 单独配 maxEntriesLocalHeap + TTL。**

> [!note] 命名规则总表（本章最容易考）
> | 缓存对象 | ehcache.xml 中 cache name 的生成规则 | 示例 |
> |---|---|---|
> | Domain Object（实体） | 实体**全限定类名** | `com.somecompany.someproject.domain.Country` |
> | Collection（集合） | 实体全限定类名 **+ `.` + 集合字段名** | `com.somecompany.someproject.domain.Country.advancedSearchFacilities` |
> | Standard Query Cache | 固定名 `org.hibernate.cache.StandardQueryCache` | 无名字的查询缓存 |
> | Update Timestamps Cache | 固定名 `org.hibernate.cache.UpdateTimestampsCache` | 见下 |
> | Named Query Cache | `Query.setCacheRegion(String name)` 里给的名字，约定用 `query.` 前缀 | `query.StreetTypes` |

##### Ehcache Settings for Domain Objects（p11）

> Hibernate 用 Domain Object 的**全限定名（fully qualified name）**作为缓存名。

```xml
<?xml version="1.0" encoding="UTF-8"?> 
<ehcache> 
 <cache 
    name="com.somecompany.someproject.domain.Country" 
    maxEntriesLocalHeap="10000" 
    eternal="false" 
    timeToIdleSeconds="300" 
    timeToLiveSeconds="600" 
    <persistence strategy="localTempSwap"/> 
 /> 
</ehcache>
```

> [!warning] 原文笔误（如实标注）
> 上述 XML 是原文原样，但** `<cache ...>` 元素没有闭合就写了 `<persistence strategy="localTempSwap"/>` 子元素**——即 `<persistence>` 写在了 `<cache>` 标签内部（应在 `<cache>` 与 `/>` 之间的位置按 Ehcache schema 也应这样写，但原文缺失 `>` 结束符且 `/>` 重复）。**照抄会导致 XML 解析失败**。
> 正确的 Ehcache 2.x 写法应为：子 `<persistence>` 放在 `<cache>` 与 `</cache>` 之间，且 `<cache` 标签以 `>` 结束。复习时以「原样理解」为目标，工程使用时请自行修正为合法 XML。
> **本笔记后续所有 ehcache.xml 片段均照原文保留，不再逐一重复此 warns。**

**关键参数解读：**

| 参数 | 值 | 含义 |
|---|---|---|
| `name` | 实体全限定名 | region 名 = Hibernate 缓存区的 key |
| `maxEntriesLocalHeap` | `10000` | 堆内最多 10000 条 |
| `eternal` | `false` | **非永久**，启用 TTL/TTI |
| `timeToIdleSeconds` | `300` | 空闲 300s 过期（5 分钟未访问） |
| `timeToLiveSeconds` | `600` | 存活 600s 过期（10 分钟绝对上限） |
| `<persistence strategy="localTempSwap"/>` | localTempSwap | 溢出到**本地临时磁盘**，不是永久持久化 |

> [!note] TTI 与 TTL 的关系（易考）
> `eternal="false"` 时**两者同时生效，谁先到谁生效**：条目空闲超过 `timeToIdleSeconds` 或存活超过 `timeToLiveSeconds` 都会过期。此例 TTI(300) < TTL(600)，意味着**繁忙时靠 TTL 兜底 10 分钟强制刷新**。

**Hibernate CacheConcurrencyStrategy for Domain Objects（p11）**

> 原文一句：**"The read-write, nonstrict-read-write and read-only policies apply to Domain Objects."**
> ⇒ 三种策略对**实体**都可用。（再次印证：这里列举了 3 个，没提 transactional。）

##### Ehcache Settings for Collections（p11）

**命名规则**：`<实体全限定名>` + `"."` + `<集合字段名>`

**示例**：Country 有一个 `advancedSearchFacilities` 集合，Hibernate doclet 写法：

```java
/** 
* Returns the advanced search facilities that should appear for this country. 
* @hibernate.set cascade="all" inverse="true" 
* @hibernate.collection-key column="COUNTRY_ID" 
* @hibernate.collection-one-to-many class="com.wotif.jaguar.domain.AdvancedSearchFacility" 
* @hibernate.cache usage="read-write" 
*/ 
public Set getAdvancedSearchFacilities() { 
return advancedSearchFacilities; 
}
```

> [!note] 考点
> 这里用的仍是 **XDoclet 风格的 `@hibernate.*` 注解**（Hibernate 2/3 时代），不是现代 JPA 注解。它的作用是让 XDoclet 生成 hbm.xml 里的 `<cache usage="read-write"/>` 集合缓存配置。

**对应 ehcache.xml（p11–12，跨页，此处合并呈现）：**

```xml
<?xml version="1.0" encoding="UTF-8"?> 
<ehcache> 
 <cache name="com.somecompany.someproject.domain.Country" 
    maxEntriesLocalHeap="50" 
    eternal="false" 
    timeToLiveSeconds="600" 
    <persistence strategy="localTempSwap"/> 
/> 
 <cache 
name="com.somecompany.someproject.domain.Country.advancedSearchFacilities" 
    maxEntriesLocalHeap="450" 
    eternal="false" 
    timeToLiveSeconds="600" 
    <persistence strategy="localTempSwap"/> 
/> 
</ehcache>
```

> [!warning] 集合缓存必须单独配！
> 给实体配 `<cache>` **不会自动缓存它的集合**。集合是**独立的 region**，必须在映射里给集合加 `@hibernate.cache usage=...`（或 `<collection-cache>`），并在 ehcache.xml 里**另建一条 cache**。
> 注意上例里 `Country` 的 `maxEntriesLocalHeap` 被调成 **50**（比前一节的 10000 小得多），而集合给了 **450**——**集合数量通常远多于实体数量**，这是容量估算常识：一个 Country 平均挂 9 个 facility。

**Hibernate CacheConcurrencyStrategy for Collections（p12）**

> 原文：**"The read-write, nonstrict-read-write and read-only policies apply to Domain Object collections."** —— 与实体相同，三策略适用。

##### Ehcache Settings for Queries（p12）

> [!tip] 本节定位
> Hibernate 允许缓存**查询结果**。涉及三类缓存：默认查询缓存（`StandardQueryCache`）、时间戳失效缓存（`UpdateTimestampsCache`）、命名查询缓存（Named Query Caches）。

###### StandardQueryCache（p12）

> **"This cache is used if you use a query cache without setting a name."** —— 用了查询缓存但**没调 `setCacheRegion()`**，就走这个默认 region。

```xml
<cache 
name="org.hibernate.cache.StandardQueryCache" 
maxEntriesLocalHeap="5" 
eternal="false" 
timeToLiveSeconds="120" 
<persistence strategy="localTempSwap"/> 
/>
```

> [!note] 参数解读 + 反直觉点
> - `maxEntriesLocalHeap="5"` —— 默认查询缓存**只放 5 条**！原文意在说明"默认容量极小，必须自定义"。
> - `timeToLiveSeconds="120"` —— 2 分钟。
> - 注意查询缓存**没有 TTI**（`timeToIdleSeconds`），只有 TTL——因为查询缓存的失效主要靠**时间戳比对**（见下），空闲过期意义不大。

> [!warning] 为什么查询缓存的 maxEntries 这么小？
> 查询缓存每个条目对应「**一条 SQL + 一组参数**」，命中率随参数组合爆炸式离散；堆很多条收益极低，且**任何相关表更新都会失效**。所以宁小勿大。

###### UpdateTimestampsCache（p12）

> 原文定义：*"**Tracks the timestamps of the most recent updates to particular tables.**"* —— 记录每张表最近更新的时间戳。

**核心设计约束（原文原话，极易考）：**

> *"It is important that the cache timeout of the underlying cache implementation be set to a **higher value than the timeouts of any of the query caches**. In fact, it is **recommend that the underlying cache not be configured for expiry at all**."*

```xml
<cache 
name="org.hibernate.cache.UpdateTimestampsCache" 
maxEntriesLocalHeap="5000" 
eternal="true" 
<persistence strategy="localTempSwap"/> 
/>
```

| 参数 | 值 | 为什么 |
|---|---|---|
| `eternal` | **`true`** | **永不过期**（对应原文"not be configured for expiry at all"） |
| `maxEntriesLocalHeap` | `5000` | 按表数量估算，通常表数远小于此 |
| 无 TTL/TTI | — | `eternal="true"` 时 TTL/TTI 被忽略 |

> [!warning] 致命易错点：UpdateTimestampsCache 配了 TTL 会怎样？
> 如果 `UpdateTimestampsCache` 比查询缓存**先过期**，那么上次更新的时间戳记录丢失 ⇒ Hibernate 认为"表从未更新过" ⇒ **查询缓存会返回过期数据（stale data）**。
> 这就是原文强调"必须 higher than any query cache timeout，最好干脆不过期"的原因。这是 **查询缓存** 最难排查的脏数据来源之一。

> [!info] 建议复习：查询缓存失效流程图（原文无图，需自行脑补）
> 建议默背这条链路：`表更新 → 写新的时间戳进 UpdateTimestampsCache → 查询命中时比对「自己的缓存时间」 vs 「相关表的最新更新时间戳」→ 若前者更旧 ⇒ 判失效，重查数据库`。核心结论是**查询缓存不依赖"更新时精确清除"，而依赖时间戳比对做惰性失效**。

###### Named Query Caches（p12）

- 用 **`Query.setCacheRegion(String name)`** 给查询缓存起名，ehcache.xml 里的 cache 名**就是这个字符串**。
- 命名约定：原文 *"you should use **'query.' followed by a descriptive name**"* —— `query.` + 描述名。

```xml
<cache name="query.AdministrativeAreasPerCountry" 
maxEntriesLocalHeap="5" 
eternal="false" 
timeToLiveSeconds="86400" 
<persistence strategy="localTempSwap"/> 
/>
```

> [!note] 参数解读
> - `maxEntriesLocalHeap="5"` —— 该 region 只缓存 5 条查询结果。
> - `timeToLiveSeconds="86400"` —— **86400 秒 = 24 小时**（字典类数据，一天刷一次）。
> - 对比 `StandardQueryCache` 的 TTL=120s：命名缓存可以针对不同业务给完全不同的生命周期，这就是"命名"的价值。

###### Using Query Caches（p13）

**完整示例（原文 p13 代码，原样保留）：**

```java
public List getStreetTypes(final Country country) throws HibernateException { 
final Session session = createSession(); 
try { 
   final Query query = session.createQuery( 
    "select st.id, st.name" 
   + " from StreetType st " 
   + " where st.country.id = :countryId " 
   + " order by st.sortOrder desc, st.name"); 
   query.setLong("countryId", country.getId().longValue()); 
   query.setCacheable(true); 
   query.setCacheRegion("query.StreetTypes"); 
   return query.list(); 
} finally { 
   session.close(); 
} 
}
```

**两行关键代码的职责：**

| 代码 | 作用（原文 p13） |
|---|---|
| `query.setCacheable(true)` | *"caches the query"* —— **开查询缓存**（若不开 `hibernate.cache.use_query_cache`，此行无效） |
| `query.setCacheRegion("query.StreetTypes")` | *"sets the name of the Query Cache"* —— 指定 region 名，对应 ehcache.xml 的 `<cache name="query.StreetTypes">` |

> [!note] 考点：必须在 ehcache.xml 里存在同名 cache
> `setCacheRegion("query.StreetTypes")` 之后，**ehcache.xml 里必须有 `<cache name="query.StreetTypes" .../>`**；否则回落到 `defaultCache`（通常容量/TTL 不可控）。

- 原文延伸阅读推荐：*"**Alex Miller has a good article on the query cache**"*（原文链接写作 “here”，**PDF 中未抽取到实际 URL —— 如实标注缺失**）。

###### Hibernate CacheConcurrencyStrategy for Queries（p13）

> 原文：**"Cache policies are not configurable for query cache. They act like a **non-locking read only cache**."**

| 结论 | 说明 |
|---|---|
| **策略不可配** | read-write / nonstrict-read-write / read-only **都不适用**于查询缓存（该句原文写作 "None ... apply to Domain Objects"，结合上下文语义应为 **"apply to queries"**——**原文笔误，如实标注**） |
| **行为等价于** | 一个 **非加锁的只读缓存**（non-locking read only cache） |

> [!warning] 这一句的逻辑漏洞（原文笔误标注）
> p13 原文写的是 *"None of the read-write, nonstrict-read-write and read-only policies apply to **Domain Objects**."*，但它出现在 **"Hibernate CacheConcurrencyStrategy for Queries"** 小节标题下，且与上一节明确说过"三策略 apply to Domain Objects"（p11/p12）**直接矛盾**。
> ⇒ 合理解读是笔误，应为 **"apply to queries"**。本笔记按此标注，**不替原文掩盖矛盾**。

#### The Demo Application and Tutorial（p13）

- 有一个演示 **Hibernate `CacheRegionFactory`** 用法的 demo 应用。
- 下载地址：`http://svn.terraco a.org/svn/forge/projects/hibernate-tutorial-web/trunk`
  （还原 ligature 后：`http://svn.terracotta.org/svn/forge/projects/hibernate-tutorial-web/trunk`）

> [!note] 补充
> 这是 **SVN** 仓库（`svn.`），反映文档年代（Terracotta forge 已停止服务）。今日大概率无法访问——**如实说明，不虚构替代链接**。

#### Performance Tips（p13–p14）

> [!abstract] 本节主线
> 原文按「**是否用缓存**」+「**是否填充缓存**」两个维度，把 Hibernate 的读 API 分成三类。**这是本章最高频的考点。**

| API | 主对象是否读缓存 | 关联对象是否读缓存 | 是否填充缓存 | 适用时机（原文） |
|---|---|---|---|---|
| **`Session.load`** | ✅ **总是**（"will always try to use the cache"） | — | — | 总是尝试走缓存 |
| **`Session.find` / `Query.find`** | ❌ **不读**（"does not use the cache for the primary object"） | ✅ 会用（"try to use the cache for any associated objects"） | ✅ **会**（"does cause the cache to be populated"） | **命中率低的场合**（"chance of getting a cache hit is low"） |
| **`Session.iterate` / `Query.iterate`** | ✅ **总是**（"always uses the cache for the primary object and any associated objects"） | ✅ | — | **命中率高的场合**（"chance of getting a cache hit is high"） |

> [!warning] 反直觉结论（必考）
> 1. **`Session.find` / `Query.find` 不用主对象缓存，但会往缓存里塞数据** —— 也就是说它是一个"**只写不读**"的调用。所以用它做批量扫描会把缓存"洗"满。
> 2. **`Query.iterate` 会先看缓存**是否符合直觉？它的经典语义是"先查 id 列表，再逐个 `Session.load`"——所以**天然命中缓存**（与原文一致）。
> 3. 选择依据不是"快/慢"而是**预期命中率**：低 ⇒ 用 find（避免无谓缓存查询开销）；高 ⇒ 用 iterate（享受缓存）。

> [!question] 自测
> Q：为什么 `find` 在"命中率低"时更优，`iterate` 在"命中率高"时更优？
> A：`iterate` 对主对象逐个走缓存，命中率低时每次都要落库，还多付一次缓存查询成本和可能的 N+1 查询放大；`find` 直接一次 SQL 拿全，不查缓存反而更快。命中率高时 `iterate` 的主对象几乎全命中，省掉大量 SQL，优势反转。

#### Viewing Hibernate Statistics（p14）

- 通过 **JMX**（Java Management Extensions）同时访问 **Hibernate 统计**与 **Ehcache 统计**。
- **`EhcacheHibernateMBean` 是主接口**，把所有 API 通过 JMX 暴露。

**接口继承关系：**

```
EhcacheHibernateMBean
    ├── extends EhcacheStats   （Ehcache 相关方法）
    └── extends HibernateStats （Hibernate 相关方法）
```

| 接口 | 职责 |
|---|---|
| `EhcacheStats` | methods related with **Ehcache** |
| `HibernateStats` | methods related with **Hibernate** |

**通过这些 API 能做的事（原文列举）：**

| 能力 | 原文 |
|---|---|
| 看命中率 | "see cache **hit/miss/put rates**" |
| 改配置项 | "**change config element values** (e.g., maxElementInMemory, TTL TTI)" |
| 开关统计 | "**enable/disable statistics collection**" |
| 其他 | "various other things" |

> [!note] 跨笔记关联
> JMX 监控的通用机制（MBean 层级、远程只能看 Serializable 属性等）见 **[[Ehcache_Operations_Guide]]**（Ehcache Operations Guide 第 2 章 Monitoring and Management Using JMX）。
> 注意： Hibernate 侧配置属性名叫 **`maxElementInMemory`**（旧名），与 ehcache.xml 里的 **`maxEntriesLocalHeap`**（新名，本文前面用的）**不是同一个名字**——这是 Ehcache 2.x 的 API 命名演进，**易考的命名坑**。

#### Upgrading from Ehcache Versions Prior to 2.0（p14）

> [!tip] 本节定位
> 老用户（Ehcache < 2.0，配 Hibernate 3）迁移指南。核心是 **Hibernate caching SPI 从 3.2 → 3.3 → 3.5 的演进**，以及 **provider 被 region factory 取代**。

##### Support for Hibernate 3.3 SPI（p14）

- **Ehcache 2.0 起支持 Hibernate 3.3 SPI 实现**。
- 重要性：Hibernate 3.3 **更新了 caching SPI**；3.2 的 caching SPI 虽然还存在于 3.3，但**已 deprecated**。

##### Support for Hibernate 3.5 SPI（p14）

- Hibernate 3.5 的 SPI **再度变化**。
- Ehcache 2.0 的实现 **forward-compatible（向前兼容）** Hibernate 3.5。

##### Backward Compatibility（p14）

| 项目 | 内容 |
|---|---|
| 旧类 | `net.sf.ehcache.hibernate.EhCacheProvider`（实现 3.2 API） |
| 现状 | 为**向后兼容**保留；已在用 Ehcache+Hibernate 的人用的就是这个 |
| 建议 | **升级到新类 `net.sf.ehcache.hibernate.EhCacheRegionFactory`**，为 Hibernate 放弃旧 SPI 做准备 |
| 标记 | `net.sf.ehcache.hibernate.EhCacheProvider` **已标记为 deprecated** |
| 收益 | 新 region factory 利用新 SPI **提供更高性能** |

**为什么更快？（原文解释，重要）：**

> *"The old SPI had **heavy synchronization** to ensure all of the different caching providers were thread-safe. The new SPI **leaves that to the implementer**. **Ehcache does not require extra synchronization**, so this overhead is avoided."*

⇒ 旧 SPI：框架层为了照顾各种 provider 做了**重量级同步**；新 SPI：**线程安全由实现者自己负责**；Ehcache 本身不需要额外同步，**省掉了这一层开销**。

> [!note] 核心考点
> 这不是"Ehcache 变快了"，而是 **SPI 把不必要的synchronized 从框架层移走了**。任何自己实现 `RegionFactory` 的人都要意识到：**新 SPI 下线程安全是你自己的责任**。

##### Unification with Terracotta's Hibernate 3.2 Provider（p15）

**背景**：2009 年 9 月，Terracotta 发布了自己的 Hibernate Caching Provider：

```xml
<property name="hibernate.cache.provider_class"> 
     org.terracotta.hibernate.TerracottaHibernateCacheProvider</property>
```

**它的特点 / 结局：**

| 方面 | 旧 Terracotta provider | 新 3.3 EhCacheRegionFactory |
|---|---|---|
| 集群能力 | "high performance **clustered** Hibernate caching using the **Terracotta Server Array**" | 取代之 |
| 取代对象 | — | **同时取代 Terracotta Hibernate Cache Provider 和老的 Ehcache provider** |
| 关系 | — | 是**前两者的超集（superset）**，且实现了新 SPI |
| Java Agent | **需要**（"required a Java agent"） | **不再需要**（"no longer required in the new provider"） |

> [!note] 考点
> 三个要点：① 新的 `EhCacheRegionFactory` 是**超集**；② 实现**新 SPI**；③ **无需 Java Agent**（这是运维上最大的减负）。

#### FAQ（p15–p16）

> [!abstract] 本节主线
> 10 组问答，覆盖「**是否共享 CacheManager**」「**用哪个包里的 provider**」「**项目关系**」「**transactional 支持**」「**缓存为何被自动清空**」「**实体如何 key**」「**复合主键**」「**soft lock 过期报错**」八个主题。**几乎每条都可能出现在面试题里。**

**① 如果我的应用和 Hibernate 都用 BigMemory Go 做二级缓存，我应该复用 Hibernate 创建的那个 CacheManager 吗？**

> 答：**不建议**。原文：*"While you could share the resource file between the two CacheManagers, a **clear separation between the two is recommended**."*
> 理由：① **你的应用和 Hibernate 的生命周期可能不同**；② 两边需要的 **"Automatic Resource Control" 设置可能不同**。

> [!warning] 易错点
> "share the **resource file**" ≠ "share the **CacheManager**"。**配置文件可以共用（同一份 ehcache.xml），但 CacheManager 实例要分开。** 这与前面第二节"多种实现方式建议非 Singleton factory + 专属 configurationResourceName"是同一思路。

**② 我应该用 Hibernate 发行包里的 provider，还是 BigMemory Go's Ehcache 里的 provider？**

> 答：自 **Hibernate 2.1** 起，Hibernate **自带**一个 Ehcache CacheProvider。它与 Ehcache Core 发行版里的 provider **定期同步**；**新功能通常先进 Ehcache Core provider，之后才进 Hibernate 的那个**。
> ⇒ **想用新特性就用 Ehcache Core 的**（本文推荐的做法）。

**③ Hibernate 与 Ehcache 两个项目是什么关系？**

> 答：**Gavin King 与 Greg Luck 合作创建了 Ehcache 并把它纳入 Hibernate**。自 2009 年起 **Greg Luck 成为 Hibernate 项目的 committer**，以确保 Ehcache 保持为 Hibernate 的一等二级缓存。

**④ BigMemory Go 支持 transactional 策略吗？**

> 答：**支持。自 Ehcache 2.1 引入。**

**⑤ Hibernate 事务支持吗？**

> 答：*"**Ehcache is a 'transactional' cache for Hibernate purposes.**"*
> `net.sf.ehcache.hibernate.EhCacheRegionFactory` 支持以 `<cache usage="transactional"/>` 配置的 Hibernate 实体。

> [!warning] 注意名词陷阱
> Hibernate 的 `usage="transactional"`（缓存并发策略）**不等于** Ehcache 的 XA/full transactional cache。这里"is a transactional cache for Hibernate purposes"是**限定语**（就 Hibernate 而言），别理解成 Ehcache 支持 XA。

**⑥ 为什么某些缓存会被 Hibernate 自动清空？**

> 答：**每当执行 `Query.executeUpdate()`，Hibernate 就会失效（invalidate）受影响的缓存区**（对应受影响数据库表的那些 region），以确保没有 stale data 被缓存。
> **执行存储过程时也应如此**（"This should also happen whenever stored procedures are executed"）。
> 参考 JIRA **HHH-2224**：`https://hibernate.atlassian.net/browse/HHH-2224`

> [!note] 考点
> 注意"**should** also happen"——原文对存储过程的描述是**应然**而非保证。**批量更新/原生 SQL 绕过 Session 时，Hibernate 无法感知，需要手动 `evict` 或依赖 `UpdateTimestampsCache`**——这是 **缓存一致性** 的经典雷区。

**⑦ Hibernate 实体是怎么作为缓存 key 的？**

> 答：*"Hibernate identifies cached entities using an **object id**. This is normally the **primary key** of a database row."*

**⑧ 支持复合主键（compound keys）吗？**

> 答：**Yes.**

**⑨ 报错 "An item was expired by the cache while it was locked." 是什么意思？**

这是本章**最长、最技术的一条 FAQ**，原文解释如下：

**Soft lock 是什么（p16 原文）：**

> *"Soft locks are implemented by **replacing a value with a special type that marks the element as locked**, thus indicating to other threads to treat it differently than a normal element."*

**它用在哪、为什么：**

> *"This is used in the Hibernate **Read/Write** strategy to **force fall-through to the database during the two-phase commit**. Although we don't know exactly what should be returned by the cache while the commit is in process, **the database does**."*

⇒ 两阶段提交期间，缓存里放的是一个"锁标记"而不是真值，其它线程看到它就**穿透到数据库**去读（因为数据库才知道正确答案）。

**为什么会报这个错：**

> *"If a **soft-locked element is evicted** by the cache during the two-phase commit, then once the two-phase commit completes, the cache will **fail to update** (since the soft-locked element was evicted) and the cache entry will be **reloaded from the database on the next read** of that object."*

**结论（原文原话）：**

> *"This is obviously **non-fatal**, but could cause a **small rise in database load**. So, in summary the Hibernate messages are **not problematic**."*

**根因与解法：**

| 项目 | 内容 |
|---|---|
| 根本原因 | *"the **probabilistic evictor** can theoretically evict recently loaded items"* —— 概率式淘汰器（默认算法）理论上可能淘汰刚加载的条目 |
| 解法 | *"You can also use the **deterministic evictor** to avoid this problem."* |
| 开启方式 | 指定系统属性 **`-Dnet.sf.ehcache.use.classic.lru=true`** → 打开 **classic LRU**，它使用**确定性淘汰器** |

> [!warning] 易错点汇总（soft lock）
> 1. **不可怕**：这条日志 **non-fatal**，只是 DB load 略升。
> 2. **根因是概率式淘汰器**：默认 evictor 是 probabilistic（随机采样若干元素挑最旧的），可能淘汰刚放进来的 soft-locked 元素。
> 3. **解法是一个 JVM 系统属性**，不是 XML 配置：`-Dnet.sf.ehcache.use.classic.lru=true`（切 classic LRU，含 deterministic evictor）。
> 4. **代价**：classic LRU 需要维护严格 LRU 顺序，**吞吐量通常低于 probabilistic 版本**——这是可靠性与性能的权衡，别无脑开。

> [!question] 自测
> Q：读到 "An item was expired by the cache while it was locked." 该做什么？
> A：先确认业务是否受影响（应有 DB 负载小幅上升、缓存重加载）。若 read-write 场景下该日志频繁且 DB 压力大，可评估开启 `-Dnet.sf.ehcache.use.classic.lru=true` 换取确定性淘汰；若偶发，可以忽略。

---

### 2 Using Ehcache with ColdFusion（p17）

> [!abstract] 本章主线
> 最短的一章（仅 p17–18，两节）。要点两条：**ColdFusion 自带 Ehcache**；集成方式是**把 Ehcache jar 放进 webapp 的 `lib` 目录，然后在 CFML 里用 `<CFOBJECT type="JAVA">` 直接操作 Ehcache 的 Java 类**。历史价值大于实用价值。

#### About ColdFusion and Ehcache（p18）

- **"ColdFusion ships with Ehcache."** —— ColdFusion 发行版**自带 Ehcache**，不用额外下载。
- ColdFusion 社区与 Ehcache 互动积极，原文推荐两篇博客：
  - 短篇入门：**Raymond Camden's blog**（原文链接以 “...” 形式出现，**实际 URL 未抽取到 —— 如实标注缺失**）
  - 深入分析：**"14 days of ColdFusion caching"，作者 Aaron West**（每天讲一个主题）

#### Example Integration（p18）

**集成前置步骤：**

1. **把 Ehcache jars 加到你的 web application `lib` 目录**。

**示例代码的行为（原文描述）：**

> 缓存一个 ColdFusion 对象到 Ehcache 并设置 **30 秒**过期。**30 秒内反复刷新页面会看到来自缓存的数据**；30 秒后会看到一次 cache miss，然后代码生成新对象并 put 回缓存。

**完整 CFML 示例（原文 p18，原样保留）：**

```cfm
<CFOBJECT type="JAVA" class="net.sf.ehcache.CacheManager" name="cacheManager"> 
<cfset cache=cacheManager.getInstance().getCache("MyBookCache")> 
<cfset myBookElement=#cache.get("myBook")#> 
<cfif IsDefined("myBookElement")> 
   <cfoutput> 
    myBookElement: #myBookElement#<br /> 
   </cfoutput> 
   <cfif IsStruct(myBookElement.getObjectValue())> 
           <strong>Cache Hit</strong><p/> 
           <!-- Found the object from cache --> 
           <cfset myBook = #myBookElement.getObjectValue()#> 
   </cfif> 
</cfif> 
<cfif IsDefined("myBook")> 
<cfelse> 
<strong>Cache Miss</strong> 
   <!-- object not found in cache, go ahead create it --> 
   <cfset myBook = StructNew()> 
   <cfset a = StructInsert(myBook, "cacheTime", LSTimeFormat(Now(), 'hh:mm:sstt'), 1)> 
   <cfset a = StructInsert(myBook, "title", "EhCache Book", 1)> 
   <cfset a = StructInsert(myBook, "author", "Greg Luck", 1)> 
   <cfset a = StructInsert(myBook, "ISBN", "ABCD123456", 1)> 
   <CFOBJECT type="JAVA" class="net.sf.ehcache.Element" name="myBookElement"> 
   <cfset myBookElement.init("myBook", myBook)> 
   <cfset cache.put(myBookElement)> 
</cfif> 
<cfoutput> 
Cache time: #myBook["cacheTime"]#<br /> 
Title: #myBook["title"]#<br /> 
Author: #myBook["author"]#<br /> 
ISBN: #myBook["ISBN"]# 
</cfoutput>
```

**这段代码用到的 Ehcache API：**

| CFML 行 | 对应的 Ehcache Java API | 说明 |
|---|---|---|
| `<CFOBJECT type="JAVA" class="net.sf.ehcache.CacheManager">` | `net.sf.ehcache.CacheManager` | 拿到 CacheManager 类 |
| `cacheManager.getInstance().getCache("MyBookCache")` | `CacheManager.getInstance()` → `getCache(String)` | **单例 getInstance()** + 按名取 cache |
| `cache.get("myBook")` | `Cache.get(Object key)` | 返回 `Element` |
| `myBookElement.getObjectValue()` | `Element.getObjectValue()` | 取真正的值对象 |
| `<CFOBJECT ... class="net.sf.ehcache.Element">` + `myBookElement.init("myBook", myBook)` | `new Element(key, value)` | 构造 Element |
| `cache.put(myBookElement)` | `Cache.put(Element)` | 写入缓存 |

> [!note] 核心考点：CacheManager 单例
> 示例用的是 **`CacheManager.getInstance()`** —— 与第 1 章 Hibernate 里讨论的 **Singleton vs 非 Singleton region factory** 是同一个议题：ColdFusion 这里直接用了** JVM 内共享的单例 CacheManager**。
> ⚠️ 注意 `getInstance()` 会加载 classpath 根下的 `ehcache.xml`；**多次 getInstance() 返回同一个实例**，second call 的配置不会生效。

> [!warning] 易错点：`IsStruct` 的隐含假设
> 代码用 `IsStruct(myBookElement.getObjectValue())` 判断缓存值是否为 ColdFusion **Struct**。这依赖**被缓存对象必须是 CF Struct** 这一前提——放进 Java 对象会返回 false，从而走 Cache Miss 分支。**跨语言类型映射是这类集成最容易翻车的地方。**

> [!question] 自测
> Q：示例中 30 秒过期是在哪一行的哪个 API 设置的？
> A：**示例代码里并没有设置任何过期！** 原文只描述了"设置过期时间为 30 秒"的行为，但给出的 CFML 片段**没有 `timeToLiveSeconds` 或 `Element#setTimeToLive` 的调用**——过期策略实际来自 `ehcache.xml` 中 `MyBookCache` 的配置（本文未给出该配置文件）。**这是原文"描述与代码不一致"的地方，如实标注。**

---

### 3 Using Ehcache with Spring（p19）

> [!abstract] 本章主线
> 三条并存的集成路线，按年代从新到旧：**① Spring 3.1 内建 Cache 抽象**（`org.springframework.cache`，用 `EhCacheCacheManager`）——官方推荐；
> **② Spring 2.5–3.1 的开源项目 ehcache-spring-annotations**（Eric Dalquist 主导，用 `@Cacheable` + `@TriggersRemove`）；
> **③ Ehcache Annotations for Spring 项目**（`@Cacheable(name=...)` + `<ehcache:annotation-driven>`）。
>
> **⚠️ 本章是全书最短但信息密度最高的坑区：三个项目都有名为 `@Cacheable` 的注解，参数完全不同。**

> [!tip] 复习建议
> 本章原文极短（p19–22，只有 3 节），但**日常使用频率最高**。复习时请把「**我项目里的 `@Cacheable` 到底来自哪个包**」作为第一问。

> [!info] 建议复习原书图表：第 23 页（章节目录页）
> 该页给出本章 3 个小节；核心结论是**Spring 集成不是"一个方案"，而是三个历史阶段并存**，选型取决于你的 Spring 版本。

#### Using Spring 3.1（p20）

> 原文：*"**Ehcache has had excellent Spring integration for years. Spring 3.1 includes an Ehcache implementation.** See the Spring 3.1 JavaDoc."*

**Spring Framework 3.1 的通用缓存抽象（原文引用式考证）：**

| 概念 | 原文表述 |
|---|---|
| 定位 | *"Spring Framework 3.1 has a **generic cache abstraction** for transparently applying caching to Spring applications."* |
| 作用对象 | *"It has caching support for **classes and methods** using **two annotations**: @Cacheable, @CacheEvict"* |

> [!note] 核心考点：**透明（transparently）**
> Spring Cache 抽象的设计目标是**对业务代码透明**——业务方法不知道自己被缓存了，横切逻辑由 AOP 代理完成。这意味着**同类内部方法互相调用（`this.xxx()`）不会走代理，缓存不生效**——这是 **Spring Cache** 第一大坑。

##### @Cacheable —— 缓存方法调用（p20）

> 原文语义：*"Cache a method call. In the following example, the **value is the return type, a Manual**. The **key is extracted from the ISBN argument using the id**."*

```java
@Cacheable(value="manual", key="#isbn.id") 
public Manual findManual(ISBN isbn, boolean checkWarehouse)
```

**拆解这张表（本例三个关键要素）：**

| 要素 | 值 | 说明 |
|---|---|---|
| `value` | `"manual"` | **缓存名（cache name / region）**，对应 ehcache.xml 里的 `<cache name="manual">` |
| 缓存 value | `Manual`（返回类型） | 方法返回值即缓存值 |
| `key` | `#isbn.id` | **SpEL 表达式**，从参数 `isbn` 里取 `id` 作为 key |
| 未参与 key 的参数 | `boolean checkWarehouse` | **不参与 key 生成** |

> [!warning] 致命易错点：自定义了 key，就等于「忽略」其它参数
> `findManual(isbn, true)` 和 `findManual(isbn, false)` 在本例里**命中同一份缓存**（因为 key 只有 `#isbn.id`）。
> 如果 `checkWarehouse` 会影响返回值，这是 **数据正确性 bug**。原文特意选这两个参数，就是要演示 `key` 的**选择性**。
> ⇒ 经验：**要么 key 覆盖所有影响返回值的参数，要么在 `condition`/`unless` 里排除**。

##### @CacheEvict —— 清除缓存（p20）

> 原文：*"**Clears the cache when called.**"*

```java
@CacheEvict(value = "manuals", allEntries=true) 
public void loadManuals(InputStream batch)
```

| 属性 | 本例取值 | 语义 |
|---|---|---|
| `value` | `"manuals"` | 目标缓存名（复数形式，注意与上一条 `manual` **不是同一个缓存名**） |
| `allEntries` | `true` | **清空整个缓存**，而不是只删某个 key |

> [!note] 考点：`allEntries=true` 的语义
> `allEntries=true` ⇒ 调用该方法后 `value` 指定的缓存被**整体清空**（等价于 Ehcache 的 `cache.removeAll()`）。
> 上例中 `findManual` 往 **`manual`** 里写、`loadManuals` 清 **`manuals`** —— **两个名字不一致**。若这是同一业务，则清除操作打空；若是两个不同缓存，属正常设计。**原文未解释这个不一致，如实标注存疑。**

> [!info] 建议复习原书代码块：p20 双注解对照
> 该代码块并列 `@Cacheable(value="manual", key="#isbn.id")` 与 `@CacheEvict(value="manuals", allEntries=true)`；核心结论是 **Spring 3.1 用 `value` 指代缓存名、用 SpEL `#参数名.属性` 生成 key**，与下面两个老项目的写法**完全不兼容**。

##### Spring 3.1 Cache 抽象补充：完整注解体系（原文仅列 2 个，以下为标准 Spring 语义，标注为补充）

> [!warning] 本小节为**补充内容**，原书 p20 只给出了 `@Cacheable` 与 `@CacheEvict` 两个注解的说明，**未提及 `@CachePut`、`condition`、`unless`、`beforeInvocation` 等**。以下内容为 Spring Framework 标准语义，用于支撑「@Cacheable/@CacheEvict/@CachePut 语义」这一复习要求，**不是原文内容**。

**四个核心注解 / 三类操作：**

| 注解 | 操作类别 | 语义 | 是否跳过方法执行 |
|---|---|---|---|
| `@Cacheable` | read-through | 有缓存则**直接返回缓存值，不执行方法**；无则执行并写缓存 | ✅ 命中时跳过 |
| `@CachePut` | write-through | **总是执行方法**，并把返回值写入缓存（用于更新） | ❌ 总是执行 |
| `@CacheEvict` | invalidate | 移除缓存条目 | ❌ 总是执行（除非配 condition） |
| `@Caching` | 组合 | 组合多个上面三种（同方法多个缓存/多个失效） | — |
| `@CacheConfig` | 类级 | 类级别共享 cacheNames/keyGenerator/cacheManager 等 | — |

**关键属性全表：**

| 属性 | 适用注解 | 默认值 | 语义 / 陷阱 |
|---|---|---|---|
| `value` / `cacheNames` | 全部 | — | 目标缓存名，可多个（数组） |
| `key` | Cacheable/CacheEvict/CachePut | 全部参数做 key | **SpEL**；`#p0` / `#a0` / `#root.args[0]` 访问参数，`#result` 访问返回值（仅 allowed on unless/ CachePut/ after-invocation） |
| `keyGenerator` | Cacheable/CachePut/Evict | `SimpleKeyGenerator` | 实现 `org.springframework.cache.interceptor.KeyGenerator`；**与 `key` 互斥** |
| `cacheManager` | Cacheable/Put/Evict | — | 指定 `CacheManager` bean |
| `cacheResolver` | 同上 | — | 更底层的 resolver，与 cacheManager 互斥 |
| `condition` | 全部 | 无 | **SpEL，调用前求值**，true 才启用缓存；false ⇒ 直接走方法且不放缓存 |
| `unless` | Cacheable/CachePut | 无 | **SpEL，调用后（或从缓存取值后）求值**，true ⇒ **不**放入缓存；可引用 `#result` |
| `allEntries` | CacheEvict | `false` | true ⇒ 清空整个缓存而非单 key |
| `beforeInvocation` | CacheEvict | `false` | **`true` ⇒ 在方法执行前清除**；false ⇒ 方法成功后才清 |
| `sync` | Cacheable | `false` | true ⇒ 加锁同步回填，防缓存击穿（stampede） |

> [!warning] `condition` vs `unless` —— 最容易搞混的一对
> | 维度 | `condition` | `unless` |
> |---|---|---|
> | 求值时机 | **方法调用前** | **方法返回后**（或缓存命中后） |
> | 能否引用 `#result` | ❌ 不能 | ✅ 能 |
> | 语义 | true ⇒ **启用**缓存 | true ⇒ **否决**缓存（不写入） |
>
> 典型用法：`@Cacheable(value="u", key="#id", unless="#result == null")` —— **null 不进缓存**（否则会缓存 null，后续都是 null）。
> 另一个典型：`@Cacheable(..., condition="#id > 10")` —— 只缓存 id 大于 10 的结果。

> [!warning] `beforeInvocation` —— 一致性开关
> | `beforeInvocation` | 方法抛异常时缓存是否已清 | 适用场景 |
> |---|---|---|
> | `false`（默认） | **未清**（方法失败后不执行清除） | 通常更安全：失败时不破坏缓存 |
> | `true` | **已清**（无论成功失败都清掉了） | 希望即使失败也强制剔除旧值（幂等/清理场景） |
>
> ⇒ **默认是先执行方法、成功后才失效**，这也是 **缓存一致性** 的保守选择。

**Spring 3.1 + Ehcache 的 Java Config（原文指向 Spring JavaDoc，以下为配套实现，标注为补充）：**

```java
@Configuration
@EnableCaching
public class CacheConfig {

    @Bean
    public CacheManager cacheManager() {
        // 注意：Spring 3.1 时代的类名是 EhCacheCacheManager（org.springframework.cache.ehcache）
        EhCacheCacheManager cm = new EhCacheCacheManager();
        cm.setCacheManager(ehCacheManagerFactoryBean().getObject());
        return cm;
    }

    @Bean
    public EhCacheManagerFactoryBean ehCacheManagerFactoryBean() {
        EhCacheManagerFactoryBean factory = new EhCacheManagerFactoryBean();
        factory.setConfigLocation(new ClassPathResource("ehcache.xml"));
        factory.setShared(true);          // 关键：让这个 CacheManager 注册为共享单例
        return factory;
    }
}
```

**XML 等价写法（Spring 3.1 风格，补充）：**

```xml
<cache:annotation-driven cache-manager="cacheManager"/>

<bean id="cacheManager" class="org.springframework.cache.ehcache.EhCacheCacheManager">
    <property name="cacheManager" ref="ehcache"/>
</bean>

<bean id="ehcache"
      class="org.springframework.cache.ehcache.EhCacheManagerFactoryBean">
    <property name="configLocation" value="classpath:ehcache.xml"/>
    <property name="shared" value="true"/>
</bean>
```

> [!note] `EhCacheCacheManager` 的两层 CacheManager（必考）
> - **`EhCacheCacheManager`** 是 Spring 的 `org.springframework.cache.CacheManager` 实现（Spring 抽象层）。
> - 它内部持有 **一个 `net.sf.ehcache.CacheManager`**（Ehcache 原生），通过 **`cacheManager` 属性**注入。
> - 另一个可选属性 **`cacheManagerName`**：指定要拉取哪**一个**已存在的 Ehcache CacheManager（用于同 JVM 多 CacheManager 的场景），此时**不要设 `cacheManager` 属性**——两者互斥。
>
> `EhCacheManagerFactoryBean` 的属性：
> | 属性 | 作用 |
> |---|---|
> | `configLocation` | ehcache.xml 位置（不设则用 classpath 默认 `ehcache.xml`，找不到退化为 default：WARN-level fallback） |
> | `shared` | **true ⇒ 用 `CacheManager.create()` 单例并与其它组件共享**；false ⇒ `new CacheManager()` 私有实例（**推荐 false 给独立应用，避免与 Hibernate 抢同一个 CacheManager**） |
> | `cacheManagerName` | 给创建的 CacheManager 命名（供 `<cache-manager>` 引用） |
> | `acceptExisting` | 允许复用同名已存在的 CacheManager |

> [!warning] 与第 1 章 Hibernate 的交叉点（高频综合题）
> 如果同一应用 **既用 Hibernate L2 缓存、又用 Spring Cache 抽象**：
> - **推荐**：Hibernate 一个 CacheManager（`EhCacheRegionFactory` 非 singleton），Spring 一个 CacheManager（`shared=false`），**各自独立的 ehcache.xml**。
> - 依据：**Ch1 FAQ ① "a clear separation between the two is recommended"**（生命周期与 ARC 设置不同）。
> - 若强行 `shared=true`，Spring 会复用 JVM 里那个共享 CacheManager， Hibernate region 与应用 cache 混在一起，容量/过期策略互相干扰。

> [!question] 自测
> Q1：`@Cacheable` 与 `@CachePut` 的核心区别？
> A：`@Cacheable` **命中时不执行方法**（可能返回旧值，也可能根本不查库）；`@CachePut` **总是执行方法**并把返回值写入缓存——所以它是「更新」语义。
>
> Q2：为什么同类里 `this.method()` 调用被 `@Cacheable` 标注的方法不生效？
> A：Spring Cache 基于 **AOP 代理**，自调用绕过代理，拦截器不执行 ⇒ 无缓存逻辑。解决：拆到另一个 bean、注入自身代理（`AopContext.currentProxy()`，需 `exposeProxy=true`）、或用 AspectJ 织入。

#### Spring 2.5 to 3.1（p20）

> [!tip] 本节定位
> 一个**早于 Spring 3.1 官方项目**的开源方案，由 **Eric Dalquist** 主导。*"You can use it with earlier versions of Spring, **or you can use it with 3.1**."* —— 即它在 Spring 3.1 上也能用（但没必要）。

**两个注解（注意：这两组 `@Cacheable` 与 Spring 3.1 的同名注解不是一个东西）：**

##### @Cacheable（ehcache-spring-annotations 版本，p20）

> 原文：*"As with Spring 3.1 it uses an @Cacheable annotation to cache a method. In this example calls to `findMessage` are stored in a cache named **"messageCache"**. The values are of type **Message**. The **id for each entry is the id argument given**."*

```java
@Cacheable(cacheName = "messageCache") 
public Message findMessage(long id)
```

| 属性 | 值 | 说明 |
|---|---|---|
| `cacheName` | `"messageCache"` | **注意是 `cacheName`，不是 Spring 3.1 的 `value`** |
| key | `long id` 参数 | 默认用参数作 key（也可配 keyGenerator） |

##### @TriggersRemove（p20）

> 原文：*"And for **cache invalidation**, there is the **@TriggersRemove** annotation. In this example, **`cache.removeAll()` is called after the method is invoked**."*

```java
@TriggersRemove(cacheName = "messagesCache", 
when = When.AFTER_METHOD_INVOCATION, removeAll = true) 
public void addMessage(Message message)
```

| 属性 | 取值 | 语义 |
|---|---|---|
| `cacheName` | `"messagesCache"` | 目标缓存名 |
| `when` | `When.AFTER_METHOD_INVOCATION` | **方法调用后**触发；另有 `When.BEFORE_METHOD_INVOCATION` |
| `removeAll` | `true` | 调用 `cache.removeAll()`（清空整个缓存） |

> [!warning] 命名不一致（如实标注）
> 上一条 `@Cacheable(cacheName = "messageCache")`（单数 `message`），这一条 `@TriggersRemove(cacheName = "messagesCache")`（复数 `messages`）。**如果这是同一个业务缓存，则清除操作指向错误的缓存名，永不清空。** 原文未说明二者是否同一缓存，**标注存疑**——复习时把它当作"配置前后必须核对缓存名"的反面教材。

> [!note] `When.AFTER_METHOD_INVOCATION` ↔ Spring 3.1 `beforeInvocation=false`
> 这两者是同一语义的两种表达：**方法成功执行后才失效**。对应关系：
> | ehcache-spring-annotations | Spring 3.1 内建 |
> |---|---|
> | `@TriggersRemove` | `@CacheEvict` |
> | `when = When.AFTER_METHOD_INVOCATION` | `beforeInvocation = false`（默认） |
> | `when = When.BEFORE_METHOD_INVOCATION` | `beforeInvocation = true` |
> | `removeAll = true` | `allEntries = true` |
> | `cacheName = "..."` | `value = "..."` |

- 延伸阅读（原文给出）：`http://blog.goyello.com/2010/07/29/quick-start-with-ehcache-annotations-for-spring/`

#### Annotations for Spring Project（p21）

> [!abstract] 本节主线
> 第三个方案：**Ehcache Annotations for Spring**（Google Code 上的 `ehcache-spring-annotations` 项目）。卖点是 **"To dynamically configure caching of method return values ... using just configuration"**（纯配置驱动，不改代码逻辑）。
> **核心机制：把方法的参数值当作复合 key（composite key），缓存方法返回值。**

##### 工作原理（p21，原文的 t0/t1/t2 例子）

原文用 `Dog getDog(String name)` 演示三时刻：

| 时刻 | 调用 | 行为 | 缓存状态 |
|---|---|---|---|
| **t0** | `getDog("fido")` | "fido" 不存在 ⇒ **方法执行**，生成 fido Dog 并返回；用 key **"fido"** put 进缓存 | { "fido" → Dog(fido) } |
| **t1** | `getDog("spot")` | 同上流程 | { "fido" → Dog, "spot" → Dog } |
| **t2** | `getDog("fido")` | **"fido" 已在缓存** ⇒ 直接从缓存返回，**不调用方法** | 不变 |

> [!note] 核心考点
> - **key 是 composite（复合）的**：由**全部参数**参与构成；单参数时就退化为该参数本身。
> - **value 是返回值**。
> - 这是标准的 **read-through** 语义。

##### 实施三步（p21，原文 Step 1/2/3）

**Step 1：加 jar**
> 按 Ehcache Annotations for Spring 项目页列出的 jars 加入应用。

**Step 2：给要缓存的方法加注解**

```java
@Cacheable(name="getDog") 
Dog getDog(String name) 
{ 
    .... 
}
```

> [!warning] 第三种 `@Cacheable` 形态！
> 本项目用的是 **`@Cacheable(name="getDog")`** —— **`name` 指的是「方法的逻辑名 / 缓存策略名」**，而不是 cache name。
> 三方案对照：
> | 方案 | 注解 | 属性 | 属性值语义 |
> |---|---|---|---|
> | Spring 3.1 内建 | `@Cacheable` | `value` | **缓存名** |
> | ehcache-spring-annotations 2.5–3.1 | `@Cacheable` | `cacheName` | **缓存名** |
> | Ehcache Annotations for Spring | `@Cacheable` | **`name`** | **被缓存方法的标识名**（用于配置里引用） |
>
> **三个 `@Cacheable` 属性各不相同**，混用会静默失效——这是本章最大的陷阱。

**Step 3：配置 Spring（必须在 beans 声明段里加）**

```xml
<ehcache:annotation-driven cache-manager="ehCacheManager" />
```

> [!note] 考点
> - `cache-manager="ehCacheManager"` ⇒ 引用一个 id 为 **`ehCacheManager`** 的 Ehcache `CacheManager` bean。
> - `<ehcache:annotation-driven>` 是该项目自定义的命名空间，**需要引入它的 XSD**（原文在 Step 1 之前未明确列出 namespace 声明，属原文省略）。

**参考链接（原文 p22 汇总，已还原 ligature 丢失的 `tt`）：**

| 资源 | URL |
|---|---|
| 项目主页 | `http://code.google.com/p/ehcache-spring-annotations` |
| 快速上手 | `http://code.google.com/p/ehcache-spring-annotations/wiki/UsingCacheable` |
| 文章 | "Caching Java methods with Spring 3"：`http://www.jeviathon.com/2010/04/caching-java-methods-with-spring-3.html` |

> [!warning] 原文排版缺陷（如实标注）
> p21/p22 反复出现形如 *"Ehcache Annotations for Spring project at code.google.com at 'Ehcache Annotations for Spring project at code.google.com'"* 的**重复嵌入链接文本**（PDF 抽取把超链接标题重复一遍）。真实 URL 见上表。

> [!info] 时代提醒
> `code.google.com` 已关停。上述三个链接今日大概率失效——**如实说明，不虚构替代地址**。选型建议：新项目用 **Spring 3.1+ 内建 Cache 抽象**（第 3.1 节），这两个旧项目均已停止维护。

---

### 4 Using Ehcache with JRuby and Rails（p23）

> [!abstract] 本章主线
> 在 **JRuby**（跑在 JVM 上的 Ruby）里用 Ehcache，两种姿势：**① 直接用 `jruby-ehcache` gem 的 Ruby API**；**② 作为 Rails 的 cache provider**（替换 memcached）。外加 **③ 加 off-heap（BigMemory）存储**。
> 全章 6 节，p23–29。

> [!note] 价值判断
> 本章技术栈（JRuby 1.5+、Rails 2/3）已严重过时，**如今不再是主流**。但它完整演示了「**原生 API → 框架集成 → 存储分层（heap → off-heap）**」三级递进，**概念价值高于实战价值**。

#### About Using Ehcache with JRuby（p24）

> 原文定义：*"**ruby-ehcache is a JRuby Ehcache library which makes a commonly used subset of Ehcache's API available to JRuby.**"*

**能力边界：**

| 能力 | 原文 |
|---|---|
| 完整力量 | *"All of the strength of Ehcache is there, including **BigMemory** and the ability to **cluster with Terracotta**."* |
| 用法 | *"It can be used directly via its own API, or as a **Rails caching provider**."* |

> [!note] 核心考点
> **"a commonly used subset"** —— 只暴露**常用子集**，不是 Java API 的一对一映射。需要冷门特性时得直接调 Java 类。

#### Installation（p24）

**基础安装：**

```bash
jgem install jruby-ehcache
```

> Note：可能需要 `sudo`（取决于你的 gem 安装目录权限）。

##### Installation for Rails（p24）

**按 Rails 版本选 gem：**

```bash
jgem install jruby-ehcache-rails2 # for Rails 2 
jgem install jruby-ehcache-rails3 # for Rails 3
```

**另一种安装方式（推荐，可复现）：**

> *"An alternative installation is to simply add the appropriate **jruby-ehcache-rails dependency to your Gemfile**, and then run a **Bundle Install**. This will pull in the latest jruby-ehcache gem."*

⇒ Gemfile 里声明 **rails 版本对应的 gem**，然后 `bundle install`，会**自动拉入**最新的 `jruby-ehcache`。

##### Dependencies（p24）

| 依赖 | 版本要求 | 备注 |
|---|---|---|
| JRuby | **1.5 及更高** | — |
| Rails | **Rails 2**（对应 `jruby-ehcache-rails2`）/ **Rails 3**（对应 `jruby-ehcache-rails3`） | 严格按版本选 |
| Ehcache | **声明依赖 Ehcache 2.4.6**，但 *"**any version of Ehcache will work**"* | 声明版本 ≠ 强制版本 |

**JAR 的携带与替换（易考）：**

> *"The jruby-ehcache gem **comes bundled with the ehcache-core.jar**. To use a different version of Ehcache, place the Ehcache jar in the **same Classpath as JRuby** (for standalone JRuby) or in the **Rails lib directory** (for Rails)."*

| 场景 | 替换 JAR 的放置位置 |
|---|---|
| 独立 JRuby | 与 JRuby **同一 classpath** |
| Rails 应用 | Rails 的 **`lib` 目录** |

#### Configuring Ehcache for JRuby（p24）

> [!tip] 本节定位
> 配置方式与**原生 Java Ehcache 完全一致**：同一个 `ehcache.xml`。

**ehcache.xml 的三种放置位置：**

| 场景 | 放置位置 |
|---|---|
| 通用 | **classpath** 里 |
| 备选 | **与创建 CacheManager 的那个 Ruby 文件相同的目录** |
| **Rails 应用** | **应用的 `config` 目录** |

> [!warning] 易错点
> Rails 场景下官方文档明确要求 `ehcache.xml` **必须放 `config` 目录**（见 p26 Using Ehcache from within Rails 再次强调）。放 `lib` 或根目录会导致配置不生效（退化为默认配置，通常伴随 WARN 日志）。

#### Using the jruby-ehcache API directly（p25）

**① 引入：**

```ruby
require 'ehcache'
```

**前提（RubyGems 可见性）：**

> *"because jruby-ehcache is provided as a **Ruby Gem**, you must make your Ruby interpreter aware of Ruby Gems in order to load it."*

两种方式二选一：

| 方式 | 命令 |
|---|---|
| 命令行参数 | **`--rubygems`** 加到 `jruby` 命令行 |
| 全局环境变量 | **`export RUBYOPT=rubygems`** |

**② 创建 CacheManager（应用启动时做一次）：**

```ruby
manager = Ehcache::CacheManager.new
```

**③ 取已有缓存 / 建新缓存：**

| 目的 | 代码 | 说明 |
|---|---|---|
| 访问已存在的缓存 | `cache = manager.cache("sampleCache1")` | 按名取 |
| 从 defaultCache 创建新缓存 | `cache = manager.cache` | **不带参数**！用 defaultCache 模板创建 |

> [!warning] 反直觉易错点
> `manager.cache` **不带参数**表示"用 defaultCache 配置创建一个新的 cache"，而 `manager.cache("name")` 表示"取名为 name 的 cache"。
> **有/无参数语义完全不同**，Ruby 里不会报错，容易踩坑。

**④ 读写：**

```ruby
cache.put("key", "value", {:ttl => 120})
```

| 目的 | 代码 | 返回值差异 |
|---|---|---|
| get（返回 Element） | `cache.get("key")` | **Ehcache `Element` 对象** |
| get（返回值本身） | `cache["key"]` | **Element 的 value**（直接取值） |

```ruby
cache.get("key")  # Returns the Ehcache Element object 
cache["key"]      # Returns the value of the element directly
```

> [!note] 核心考点：`cache.get` vs `cache[]`
> 这是 Ruby sugar 的两级 API：需要元信息（版本、创建时间、命中数）用 `get`；只要值用 `[]`。
> 用 `cache.get` 拿到的对象要调 `.value` 才能取值（见下面 Example Configuration 的 `answer.value`）。

**⑤ 关闭 CacheManager：**

```ruby
manager.shutdown
```

> *"This is only when you shut your application down. It is **not necessary** to call this if the cache is configured for **persistence** or is **clustered with Terracotta**, but it is **always a good idea to do it**."*

| 场景 | 是否必须 shutdown | 原文态度 |
|---|---|---|
| 通用 | 只在应用关闭时调 | — |
| 配了 persistence | **不必需** | 但**建议总是调** |
| Terracotta 集群 | **不必需** | 但**建议总是调** |

> [!warning] 为什么"建议总是调"？
> 不 shutdown 会有 **dirty shutdown** 风险：磁盘持久化层可能处于不一致状态，下次启动需要恢复（或直接失败）。详见 **[[Ehcache_Operations_Guide]]**（CacheManager 的正确关闭）。
> 这与 Ch1 里 TTI/TTL 无关，是**JVM 生命周期管理**问题。

##### Supported Properties（p25–p26）

> [!tip] 本节定位
> **JRuby 的 put/write API 支持的 per-element 选项表**。原表跨 p25/p26 两页，此处合并为一张完整表。

| Property | Argument Type | Description（原文） |
|---|---|---|
| `unlessExist`, `ifAbsent` | **boolean** | If true, use the **putIfAbsent** method. |
| `elementEvictionData` | **ElementEvictionData** | Sets this element's **eviction data** instance. |
| `eternal` | **boolean** | Sets whether the element is **eternal**. |
| `timeToIdle`, `tti` | **int** | Sets **time to idle**. |
| `timeToLive`, `ttl`, `expiresIn` | **int** | Sets **time to live**. |
| `version` | **long** | Sets the **version attribute of the ElementAttributes object**. |

> [!note] 核心考点：一个属性多个别名
> - TTI：**`timeToIdle`** / **`tti`** 两种写法
> - TTL：**`timeToLive`** / **`ttl`** / **`expiresIn`** 三种写法
> - rgba：`unlessExist` / `ifAbsent` 都映射到 **`putIfAbsent`**（原子写，存在则不覆盖）
>
> `tti`/`ttl` 就是前面 Ch1 ehcache.xml 里 `timeToIdleSeconds` / `timeToLiveSeconds` 的**单条覆盖**版本。

> [!warning] `unlessExist` 的语义方向
> If **true** ⇒ 用 `putIfAbsent` ⇒ **key 已存在时不覆盖**。名字读起来像"除非存在（才写）"，实际是"**若不存在才写**"——**反直觉，务必记牢**。

##### Example Configuration（p26）

```ruby
class SimpleEhcache 
 #Code here 
 require 'ehcache' 
 manager = Ehcache::CacheManager.new 
 cache = manager.cache 
 cache.put("answer", "42", {:ttl => 120}) 
 answer = cache.get("answer") 
 puts "Answer: #{answer.value}" 
 question = cache["question"] || 'unknown' 
 puts "Question: #{question}" 
 manager.shutdown 
end
```

**逐行语义：**

| 行 | 语义 |
|---|---|
| `manager = Ehcache::CacheManager.new` | 建 CacheManager |
| `cache = manager.cache` | **无参** ⇒ 用 defaultCache 创建/取默认缓存 |
| `cache.put("answer", "42", {:ttl => 120})` | 写入，并对这一条覆盖 TTL=**120 秒** |
| `answer = cache.get("answer")` | 拿到的是 **Element** |
| `puts "Answer: #{answer.value}"` | 输出 **42**（必须 `.value`） |
| `question = cache["question"] \|\| 'unknown'` | `[]` 直接取值，**miss 时为 nil** ⇒ `||` 兜底 'unknown' |
| `manager.shutdown` | 关闭 |

> [!warning] 易错点：`.value` 不能省
> `cache.get(...)` 返回 Element 对象，直接 `puts` 会输出 Ehcache Element 的 `to_s`（形如 `[ key = answer, value=42, version=1, hitCount=0, ... ]`）而不是 `"42"`。**这也解释了为什么 `[:key]` 语法更常用。**

#### Using Ehcache from within Rails（p26）

> [!tip] 本节定位
> Rails 里两条路：**① 直接用 Ehcache API（全局常量）**；**② 用 Rails 3 内建 caching API + Ehcache 作为 provider（推荐）**。外加在 **controller 层开 action/fragment 缓存**。

**路线 ①：全局常量（p26）**

前提：**必须用 JRuby 跑 Rails**（*"you must use JRuby to execute your Rails application, as these gems utilize **Ruby's Java integration** to call the Ehcache API"*）。

> [!note] 核心原因
> jruby-ehcache 靠 **JRuby 的 Java interop** 调 Ehcache Java API，**CRuby（MRI）跑不了**。

在 `config/environment.rb` 加两行：

```ruby
require 'ehcache' 
EHCACHE = Ehcache::CacheManager.new.cache
```

⇒ 之后 **`EHCACHE` 常量**在所有 Rails 托管对象里可见，用法与上面 JRuby 示例一致。

> [!note] 为什么是常量而不是每次 new？
> 原文：*"You could of course create a new Cache object everywhere you want to use it, but it is **better to create a single instance** and make it globally accessible by creating the Cache object in your Rails **environment.rb**."*
> ⇒ **每次 new 一个 CacheManager 是反模式**（重复加载 ehcache.xml、可能撞 `CacheManager` 名称冲突：Ehcache 2.x 里同名 CacheManager 只能存在一个）。

**路线 ②：Rails 3 内建 caching API（p26–27，推荐）**

> *"If you are using **Rails 3** then you have a better option at your disposal: the **built-in Rails 3 caching API**. This API provides an **abstraction layer** for caching underneath which you can plug in any one of a number of caching providers. The most common provider to date has been the **memcached** provider, but now you can also use the **Ehcache** provider."*

**切换只需一行（environment file，如 `development.rb` / `production.rb`）：**

```ruby
config.cache_store = :ehcache_store, { 
                        :cache_name => 'rails_cache', 
                        :ehcache_config => 'ehcache.xml' 
                    }
```

| 参数 | 默认值（== 上例值） | 是否可选 | 路径语义 |
|---|---|---|---|
| `:cache_name` | `'rails_cache'` | **可选** | 使用的 cache 名 |
| `:ehcache_config` | `'ehcache.xml'` | **可选** | **绝对路径**或**相对路径**（相对 ⇒ 相对 Rails app 的 **`config` 目录**） |

> [!warning] 语法细节：`config.cache_store = :ehcache_store, { ... }`
> Ruby 里这是 **数组赋值**（`a = 1, 2` ⇒ `a == [1, 2]`），Rails 约定就是这种写法：**第一个元素是 store 名，第二个是 options Hash**。别改成 `= :ehcache_store, {...}` 之外的形式。

**最简单的 Rails.cache API 用法：**

```ruby
Rails.cache.write("answer", "42") 
Rails.cache.read("answer")  # => '42'
```

> [!note] 抽象层的价值
> *"Using this API, your code can be **agnostic about the underlying provider**, or even **switch providers based on the current environment** (e.g., **memcached in development mode, Ehcache in production**)."*

**write 的 options（`Supported Properties` 表里的那些）写法：**

```ruby
Rails.cache.write('key', 'value', :time_to_idle => 60.seconds, 
:timeToLive => 600.seconds) caches_action :index, 
:expires_in => 60.seconds, :unless_exist => true
```

> [!warning] 原文排版错乱（如实标注）
> 上面这段是原文 p27 的**原样拼接**，明显是**两段示例代码被 PDF 抽取粘成了一行**：前半是 `Rails.cache.write(...)`，后半 `caches_action :index, :expires_in => 60.seconds, :unless_exist => true` 属于 controller 层的 action 缓存配置。
> 正确拆分应为：
> ```ruby
> # 1) 带选项的单条写入（60 秒空闲过期、600 秒绝对过期）
> Rails.cache.write('key', 'value', :time_to_idle => 60.seconds,
>                                   :timeToLive => 600.seconds)
> # 2) controller 层 action 缓存（60 秒过期、若已存在则不覆盖）
> caches_action :index, :expires_in => 60.seconds, :unless_exist => true
> ```

> [!note] camelCase 与 underscore 都支持
> 原文：*"These options are passed to the write method as Hash options using either **camelCase or underscore notation**"* —— `:timeToLive` 与 `:time_to_live` 等价，`:unlessExist` / `:unless_exist` 等价。

**Turn on caching in your controllers（p27）**

> Rails 的**自动 action caching 与 fragment caching**（*"the most common method for caching at the controller level"*）。

```ruby
config.action_controller.perform_caching = true 
config.action_controller.cache_store = :ehcache_store
```

| 配置 | 作用 |
|---|---|
| `config.action_controller.perform_caching = true` | **打开** controller 层缓存（总开关） |
| `config.action_controller.cache_store = :ehcache_store` | 指定 Ehcache 作为 provider |

> [!note] 两层的区别
> `config.cache_store`（全局 Rails.cache）**≠** `config.action_controller.cache_store`（controller 层 action/fragment 缓存）**。
> 要两层都用的话，两个都要配——**这与 Ehcache/Spring 侧"每个 CacheManager 独立配置"是同一类问题**。

##### Setting up a Rails Application with Ehcache（p27–p28）

原文给出**完整 7 步**，任务是做一个 address book：

**Step 1：创建应用（用 JRuby.org 的自定义模板）**

```bash
jruby -S rails new rails-bigmemory -m http://jruby.org/rails3.rb
```

| 元素 | 说明 |
|---|---|
| `jruby -S` | 用 JRuby 执行 gems 里的可执行脚本（`-S` = script） |
| 应用名 | `rails-bigmemory` |
| `-m <template>` | 用 Rails **应用模板**生成，`http://jruby.org/rails3.rb` |

**Step 2：生成 scaffold（通讯录）**

```bash
jruby -S rails generate scaffold Contact first_name: string last_name: 
string email_address: string
```

> Note：原文因排版换行，**实际是一条命令**，还原为：
> ```bash
> jruby -S rails generate scaffold Contact first_name:string last_name:string email_address:string
> ```

**Step 3：给 controller 加 action 缓存与失效（改 `ContactsController.rb`）**

```ruby
caches_action :index, :show
```

> 告诉 Action method 去缓存 **index 与 show** 两个页面的结果。

**过期（失效）调用，按 CRUD 分别加：**

| 动作位置 | 失效代码 |
|---|---|
| **Under `create`** | `expire_action :action => 'index'` |
| **Under `update`** | `expire_action :action => 'show', :id => params[:id]` <br>`expire_action :action => 'index'` |
| **Under `destroy`** | `expire_action :action => 'index'` |

> [!note] 核心考点：**失效要双面手动写**
> - `create` 只要清 **`index`**（列表页变了）。
> - `update` 要清 **`show`（带 id）+ `index`**（详情页 + 列表页）。注意 `:id => params[:id]` —— **带 key 精确失效**，不是全清。
> - `destroy` 只要清 **`index`**（详情页可以不显式的清，取决于实现）。
> ⇒ **这是典型的「写路径手动失效」模式**，与 Ehcache/Hibernate 里靠 UpdateTimestampsCache 自动失效形成对比：**没有自动时间戳机制时，失效点必须自己枚举，漏一个就是脏数据**。

**Step 4：`Gemfile` 声明依赖**

```ruby
gem 'ehcache-jruby-rails3'
```

> [!warning] 原文命名不一致（如实标注）
> p24 Installation 里给的是 **`jruby-ehcache-rails2` / `jruby-ehcache-rails3`**（前缀 `jruby-ehcache-`），而 p28 Step 4 写的是 **`ehcache-jruby-rails3`**（前缀 `ehcache-jruby-`）。**两处 gem 名前后不一致**，原文自相矛盾，**如实标注**。
> 实际使用时以 rubygems 上真实存在的 gem 名为准（该书年代存在的是 `jruby-ehcache-rails3` 系列）。

**Step 5：`development.rb` 开缓存并指定 provider**

```ruby
config.action_controller.perform_caching = true 
config.cache_store = :ehcache_store
```

> *"(Note that **caching must be configured for each environment** in which you want to use it.)"* —— **每个 environment 都要单独配**。
> 特别提示：**development 模式下默认关闭 controller 缓存**，所以要显式打开（这也是为什么这步写在 `development.rb` 里）。

**Step 6：Bundle Install**

```bash
jruby -S bundle install
```

**Step 7：建库 + 迁移**

```bash
jruby -S rake db:create db:migrate
```

**最后启动与验证：**

```bash
jruby -S rails server
```

浏览器访问 **`http://localhost:3000/contacts`**，通过增/改/删联系人来填充与观察缓存。

> [!info] 建议复习原书代码块：p27–p28 "Setting up a Rails Application with Ehcache" 7 步
> 这组命令是本章的实操骨架；核心结论是 **controller 层缓存=「声明哪些 action 缓存（`caches_action`）+ 枚举所有写路径的失效点（`expire_action`）」两个动作必须成对出现**，缺第二项即为脏读事故。

#### Adding Off-Heap Storage under Rails（p28）

> [!abstract] 本节主线
> 给 Rails 应用加 **Terracotta BigMemory 的堆外（off-heap）存储**，4 步。注意这是**商业版（`-ee` jar + license key）**能力。

> [!tip] 前置概念
> *"Terracotta BigMemory products provide **in-memory data management** with a **large additional cache located right at the node where your application runs**."*
> ⇒ off-heap 是**与应用同节点**的一块大内存，**不是远程缓存**。

**Step 1：加 ee jar**

> *"Add the **`ehcache-core-ee.jar`** to your Rails application **lib directory**."*

> [!note] 为什么是 `lib` 目录？
> 与 p24 Dependencies 一致：Rails 场景下替换 Ehcache jar 就放 `lib`。`-ee` 表示 **enterprise edition**，含 BigMemory 功能。

**Step 2：改 ehcache.xml（在想要堆外的每个 cache 上加两个属性）**

```xml
overflowToOffHeap="true" 
maxBytesLocalOffHeap="1G"
```

| 属性 | 值 | 原文解释 |
|---|---|---|
| `overflowToOffHeap` | `true` | *"it enables the cache to utilize off-heap memory storage to improve performance. Off-heap memory is **not subject to Java garbage collection cycles** and has a size limit set by the Java property **MaxDirectMemorySize**."* |
| `maxBytesLocalOffHeap` | `1G` | *"sets the amount of off-heap memory available to the cache, and is **in effect only if overflowToOffHeap is true**"* |

> [!warning] 关键联动：两个 JVM 参数的配合
> - off-heap 的上限由 **`-XX:MaxDirectMemorySize`** 决定。
> - 后文 Step 4 给出约束：*`"The **maxDirectMemorySize must be at least 256M larger than total off-heap memory** (the unused portion will still be available for other uses)."*
> ⇒ 本例 `maxBytesLocalOffHeap="1G"`，所以 `MaxDirectMemorySize` **至少 1G + 256M = 1.25G**，示例里给了 **`2G`**（留了余量）。

**Step 3：`maxEntriesLocalHeap` 至少设 100**

> *"Also in the ehcache.xml file, set **maxEntriesLocalHeap to at least 100 elements** when using an off-heap store to avoid performance degradation. **Lower values for maxEntriesLocalHeap trigger a warning to be logged.**"*

> [!warning] 为什么堆内要 ≥100？
> off-heap 存取值需**序列化/反序列化**（见 p29 末尾），成本高于堆内。堆内层太小 ⇒ 频繁穿透到堆外 ⇒ 性能下降。
> Ehcache 会在 **`maxEntriesLocalHeap` < 100 时打 WARN 日志**——这是生产排错的常见线索。

**Step 4：启动命令**

```bash
jruby -J-Dcom.tc.productkey.path=/path/to/key -J-XX:MaxDirectMemorySize=2G 
-S rails server
```

> 原文因排版换行，**实际是一条命令**，还原为：
> ```bash
> jruby -J-Dcom.tc.productkey.path=/path/to/key -J-XX:MaxDirectMemorySize=2G -S rails server
> ```

| 参数 | 作用 |
|---|---|
| `-J-Dcom.tc.productkey.path=/path/to/key` | 指向 **license key 文件位置**的系统属性（`-J` = 传给 JVM） |
| `-J-XX:MaxDirectMemorySize=2G` | 设定堆外（direct memory）上限 **2G** |
| `-S rails server` | 启动 Rails server |

**off-heap 的最后一条硬约束（p29）：**

> *"Note that **only serializable cache keys and values can be placed in the off-heap store**, **similar to DiskStore**. **Serialization and deserialization take place on putting and getting** from the store. This is handled **automatically by the jruby-ehcache gem**."*

| 约束 | 说明 |
|---|---|
| **必须 Serializable** | 与 DiskStore 要求相同（对比：堆内内存可以放**非序列化**对象——见 Ch5 GAE 的 "Object Storage" 优势） |
| **put/get 时会序列化/反序列化** | 有 CPU 成本 |
| **gem 自动处理** | JRuby 侧不需要手写序列化代码 |

> [!info] 建议复习原书表格：p25–p26 "Supported Properties"（两页拼一张表）
> 该表给出 JRuby put/write 的 6 类选项；核心结论是 **per-element 的 TTL/TTI 可以覆盖 ehcache.xml 的整体配置，且支持 camelCase 与 underscore 两种写法**。

> [!warning] 易错点综合（第 4 章）
> 1. `manager.cache`（无参，建/取默认）vs `manager.cache("name")`（按名取）—— **语义完全不同**。
> 2. `cache.get`（Element）vs `cache[]`（值）—— 前者要 `.value`。
> 3. gem 名在 p24 与 p28 **不一致**（`jruby-ehcache-rails3` vs `ehcache-jruby-rails3`）。
> 4. `MaxDirectMemorySize` 必须 **≥ 所有 off-heap 总和 + 256M**。
> 5. off-heap **只收 Serializable** —— 与 JVM 堆内的"任意对象"不同。

---

### 5 Using Ehcache with the Google App Engine（p31）

> [!abstract] 本章主线
> **`ehcache-googleappengine` 模块**：把 Ehcache 的**速度**与 Google memcache 的**规模**结合。
> 核心矛盾是 **GAE 提供了受限运行期（restricts networking, threading, file system access）**，因此 **DiskStore 与 replication 不可用**，需要 workarounds。
> 全章 5 节，p31–34。

#### About Google App Engine (GAE) and Ehcache（p32）

> 原文卖点：*"The ehcache-googleappengine module combines **the speed of Ehcache with the scale of Google's memcache** and provides **the best of both worlds**."*

**三大优势（原文逐条）：**

| 优势 | 原文论据 |
|---|---|
| **Speed（速度）** | *"Ehcache cache operations take a **few microseconds**, versus around **60ms** for Google's provided client-server cache, **memcacheg**."* |
| **Cost（成本）** | *"Because it uses **way less resources**, it is also cheaper."* |
| **Object Storage（对象存储）** | *"Ehcache **in-process cache** works with objects that are **not serializable**."* |

> [!note] 核心考点：60ms vs 几微秒
> 这是**数量级差异**（ms vs μs，约 10³–10⁴ 倍）。原因是 memcacheg 是 **client-server**（跨进程/网络），而 Ehcache 是 **in-process**（进程内）。
> 第三条 Object Storage 与第 4 章 off-heap 的"必须 Serializable"对照记忆：**进程内 heap ⇒ 任意对象；堆外 / DiskStore / memcache ⇒ 必须 Serializable**。

##### Compatibility（p32）

> *"Ehcache is compatible and works with Google App Engine. Google App Engine provides a **constrained runtime** which restricts **networking, threading and file system access**."*

| GAE 限制 | 对 Ehcache 的直接影响 |
|---|---|
| networking 受限 | **无法做 RMI/JGroups 复制** |
| threading 受限 | 无法起监听线程 / 后台线程有限 |
| file system access 受限 | **无法用 DiskStore** |

##### Limitations（p32）

> *"**All features of Ehcache can be used except for the DiskStore and replication.** Having said that, there are **workarounds for these limitations**. See "Use Cases" on page 33."*

| 不可用 | 替代方案（见 Use Cases） |
|---|---|
| **DiskStore** | 用 **memcacheg** 当 disk store（p33 Use Case 2） |
| **replication（复制）** | 用 **CacheEventListener 代理到 memcacheg** 做分布式（p33 Use Case 3） |

**另一个硬限制（p32）：**

> *"As of **June 2009**, Google App Engine appears to be **limited to a heap size of 100MB**."*
> 证据来源：文章 **"The Limitations of Google App Engine"**，作者 Greg Luck：`http://gregluck.com/blog/?s=limitations`

> [!warning] 数值考点
> **100MB 堆（2009 年 6 月）**。这是为什么必须靠 memcacheg 扩展容量的直接原因。注意措辞是 **"appears to be"**（似乎），原文用词并不绝对。

##### Dependencies（p32）

> *"**Version 2.3 and higher** of Ehcache are compatible with Google App Engine. **Older versions will not work.**"*

| 项 | 值 |
|---|---|
| 最低版本 | **Ehcache 2.3** |
| 兼容 JVM/平台 | Google App Engine |
| 低于 2.3 | **不工作**（旧版用了受限类，见 Troubleshooting 的 `java.rmi.server.UID`） |

#### Configuring ehcache.xml for Google App Engine（p32）

**第一步：注释掉以下元素（原样保留原文写法）：**

```xml
<diskStore path="/path/to/store/data"/>
<cacheManagerPeerProviderFactory class= ../>
<cacheManagerPeerListenerFactory class= ../>
```

> [!warning] 原文 XML 不完整
> `<cacheManagerPeerProviderFactory class= ../>` 中 **`class` 属性的值缺失引号**，`../>` 是占位写法，**不是合法 XML**。语义是"整个注释掉这两个 peer factory 元素"。

**第二步：每个 `<cache>` 元素内确保：**

| 检查项 | 要求（原文） |
|---|---|
| `overFlowToDisk` 与 `diskPersistent` | **omited（省略）** |
| persistence strategy | **`none`** |
| replicators | **no replicators are added** |
| bootstrapCacheLoaderFactory | **没有** |
| Terracotta 配置 | **没有**（p33 续） |

> [!warning] 强约束：persistence strategy 必须是 `none`
> 这与 Ch1 Hibernate 里用的 `<persistence strategy="localTempSwap"/>` 恰好相反 —— **GAE 没有可用文件系统，任何落盘/持久化策略都必须关掉**。

**推荐起始配置（原文 p33，原样保留）：**

```xml
<?xml version="1.0" encoding="UTF-8"?> 
<ehcache xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
    xsi:noNamespaceSchemaLocation="ehcache.xsd" > 
    <cacheManagerEventListenerFactory class="" properties=""/> 
    <defaultCache 
       maxEntriesLocalHeap="10000" 
       eternal="false" 
       timeToIdleSeconds="120" 
       timeToLiveSeconds="120" 
       memoryStoreEvictionPolicy="LRU"> 
       <persistence strategy="none"/> 
    </defaultCache> 
<!--Example sample cache--> 
    <cache name="sampleCache1" 
      maxEntriesLocalHeap="10000" 
      maxEntriesLocalDisk="1000" 
      eternal="false" 
      timeToIdleSeconds="300" 
      timeToLiveSeconds="600" 
      memoryStoreEvictionPolicy="LFU" 
       /> 
</ehcache>
```

> [!warning] 原文自相矛盾（如实标注，重要）
> 上面这份"推荐起始配置"**自身违反了它前面刚说的规则**：
> 1. `sampleCache1` 里写了 **`maxEntriesLocalDisk="1000"`** —— 但规则要求 **省略所有 disk 相关属性**，且 GAE **没有磁盘可用**。
> 2. `sampleCache1` **没有** `<persistence strategy="none"/>` —— 只有 `defaultCache` 有。（规则要求 "Within **each** cache element, ensure that: persistence strategy=none"）
> 3. `<cacheManagerEventListenerFactory class="" properties=""/>` 的 **`class` 为空字符串** —— 这是合法的占位，但表示"未配置"。
>
> ⇒ 结论：**把这份配置当作模板时，务必删掉 `maxEntriesLocalDisk` 并给每个 cache 补 `<persistence strategy="none"/>`**。本笔记不替原文圆场，**显式标注矛盾**。

**defaultCache vs sampleCache1 参数对比：**

| 参数 | `defaultCache` | `sampleCache1` | 差异意义 |
|---|---|---|---|
| `maxEntriesLocalHeap` | 10000 | 10000 | 相同 |
| `eternal` | false | false | 都启用过期 |
| `timeToIdleSeconds` | **120** | **300** | 空闲过期：2 分钟 vs 5 分钟 |
| `timeToLiveSeconds` | **120** | **600** | 绝对过期：2 分钟 vs 10 分钟 |
| `memoryStoreEvictionPolicy` | **LRU** | **LFU** | **最近最少使用 vs 最不常用** |
| `<persistence strategy>` | `none` | **缺失（违规）** | 见上 warning |
| `maxEntriesLocalDisk` | 无 | **1000（违规）** | 见上 warning |

> [!note] LR U vs LFU（必考）
> | 算法 | 全称 | 淘汰依据 | 适合场景 |
> |---|---|---|---|
> | **LRU** | Least Recently Used | **最近最久没被访问** | 时间局部性强（访问集中在近期） |
> | **LFU** | Least Frequently Used | **访问次数最少** | 热点稳定（少数对象长期高频） |
>
> 有趣的是：同一个 default 配置里 defaultCache 用 LRU、样例 cache 用 LFU——原文没有解释原因，**标注存疑**。

#### Use Cases（p33）

> [!abstract] 本节主线
> 用 Ehcache 的 **CacheEventListener** 与 **CacheLoader** 两个扩展点，把 memcacheg 接进来，**绕开 GAE 的限制**。共 4 个用例。

##### Setting up Ehcache as a local cache in front of memcacheg（p33）

> *"The idea here is that your caches are set up in a **cache hierarchy**. **Ehcache sits in front and memcacheg behind.** Combining the two lets you elegantly work around limitations imposed by Google App Engine. You get the benefits of **the speed of Ehcache together with the unlimited size of memcachedg**. **Ehcache contains the hooks to easily do this.**"*

**两个钩子：**

| 方向 | 机制 | 原文 |
|---|---|---|
| **写回 memcached**（Ehcache → memcacheg） | **`CacheEventListener`** | *"To **update memcached**, use a CacheEventListener."* |
| **本地 miss 时回源到 memcacheg**（memcacheg → 本地） | **`cache.getWithLoader()` + `CacheLoader`** | *"To **search against memcacheg on a local cache miss**, use **cache.getWithLoader()** together with a **CacheLoader** for memcacheg."* |

> [!info] 建议复习：缓存层次图（原文无图，需脑补）
> 层次：`App → Ehcache (in-process, μs级, 非序列化对象允许) → CacheLoader → memcacheg (client-server, ~60ms, 容量几乎无限)`；
> 写路径由 `CacheEventListener` 异步/同步推送到 memcacheg。核心结论是**用「进程内小快缓存 + 远端大容量」的组合同时拿到速度与规模**，这正是多级缓存的经典形态。

> [!note] `getWithLoader()` 的语义
> Ehcache 的 read-through API：本地查不到则**调用注册的 CacheLoader 去加载**，加载结果还会被写回本地缓存。这里把 CacheLoader 实现为"去 memcacheg 查"。

##### Using memcacheg in Place of a DiskStore（p33）

> *"In the **CacheEventListener**, ensure that when **`notifyElementEvicted()`** is called, which it will be when **a put exceeds the MemoryStore's capacity**, that the key and value are **put into memcacheg**."*

| 触发点 | 条件 | 动作 |
|---|---|---|
| `notifyElementEvicted()` | **put 超出 MemoryStore 容量**（被淘汰时） | 把 key/value 写到 **memcacheg** |

> [!warning] 核心变形
> 原本溢出到 **DiskStore**（本地磁盘）的语义，被替换成了**溢出到 memcacheg**（远端大内存）。这样既保住了"溢出后不丢"的语义，又绕开了 GAE 无文件系统的限制。

##### Using Distributed Caching（p33）

> *"Configure **all notifications** in **CacheEventListener** to **proxy through to memcacheg**. Any work done by one node can then be **shared by all others**, with the benefit of **local caching of frequently used data**."*

| 步骤 | 效果 |
|---|---|
| 把 CacheEventListener 的**所有通知**代理到 memcacheg | 一个节点的改动被**所有节点**看到（替代原本的 **replication**） |
| 各节点仍保留本地 Ehcache | **高频数据的本地缓存**速度优势保留 |

> [!note] 为什么这招能替代 replication？
> 原生 Ehcache replication（RMI/JGroups）需要：**网络**、**线程**、**节点发现**——GAE 全禁。
> memcacheg 本身是 GAE 提供的**共享内存服务** ⇒ 天然成为"交换区"。**用一个外部共享存储替代节点间复制**，是多节点同步的经典做法。

##### Using Dynamic Web Content Caching（p33）

> GAE 只对 **`appengine-web.xml` 里声明为 static 的文件**做加速。示例：

```xml
<static-files> 
  <include path="/**.png" /> 
  <exclude path="/data/**.png" /> 
</static-files>
```

| 元素 | 含义 |
|---|---|
| `<include path="/**.png" />` | 所有 `.png` 视为静态文件，享受 CDN/边缘缓存加速 |
| `<exclude path="/data/**.png" />` | **排除 `/data/` 下的 png**（通常是动态生成/数据相关的图） |

> **但动态文件怎么办？**
> 原文：*"You can get acceleration for **dynamic files** using **Ehcache's caching filters** as you usually would. See the **Ehcache Web Cache User Guide** for more information."*

> [!note] 考点
> **Web Caching Filters**（`SimplePageCachingFilter` / `PageFragmentCachingFilter` 等）是 Ehcache 的独立 web 模块能力，与 GAE 无关、**在任何 Servlet 容器里都能用**。这条也解释了第 6 章 Tomcat 与第 9 章 Grails 章节提到的 web 缓存。

#### Troubleshooting（p34）

> [!abstract] 本节只有一条，但极其实用。

**症状：**

```
java.lang.NoClassDefFoundError: java.rmi.server.UID is a restricted class
```

**原因（原文）：**

> *"If you get the error `java.lang.NoClassDefFoundError: java.rmi.server.UID is a restricted class` then you are using **a version of Ehcache prior to 1.6**."*

| 现象 | 诊断 | 解法 |
|---|---|---|
| `NoClassDefFoundError: java.rmi.server.UID is a restricted class` | Ehcache **< 1.6** | 升级 Ehcache 到 ≥1.6（与 Dependencies 的 **≥2.3** 一致，2.3 是"与 GAE 兼容"的门槛，1.6 是"不用受限类"的门槛） |

> [!warning] 两个版本号别混淆
> - **1.6**：不再引用 GAE 的**受限类** `java.rmi.server.UID`（避免出现该 NoClassDefFoundError 的最低版本）
> - **2.3**：与 GAE **兼容**（Compatibility/Dependencies 声明的门槛）
>
> 原文两处门槛数值不同——**这不是矛盾，是两条独立的线**（"不报错" vs "完全兼容"）。

#### Sample Application（p34）

> *"The easiest way to get started is to play with a simple sample app. We provide **a simple Rails application** which stores an **integer value** in a cache along with **increment and decrement operations**. The sample app shows you how to use ehcache as a **caching plugin** and how to use it **directly from the Rails caching API**."*

| 项 | 内容 |
|---|---|
| 形态 | **一个简单的 Rails 应用** |
| 缓存内容 | 一个 **integer 值** |
| 操作 | **increment / decrement** |
| 演示点 | ① 作为 **caching plugin** 用；② **直接**用 Rails caching API |
| 链接 | 原文以 “a simple Rails application” 超链接形式给出，**实际 URL 未抽取到 —— 如实标注缺失** |

> [!note] 交叉引用
> 这个 sample 是 **Rails + Ehcache**——与第 4 章 JRuby/Rails 集成呼应。注意 GAE 的 Java 环境跑 Rails 需要 **JRuby on GAE**（Warbler 打包成 war）。

---

### 6 Using Ehcache with Tomcat（p35）

> [!abstract] 本章主线
> **"Ehcache is probably used most commonly with Tomcat."** —— Tomcat 是 Ehcache **最常用的容器**。本章只两节：**第一节定位 + 测试矩阵**，**第二节四个具体问题与最佳实践**（每个都是现实踩过的坑）。p35–36。

#### About Using Ehcache with Tomcat（p36）

| 事实 | 原文 |
|---|---|
| 常用度 | *"Ehcache is probably **used most commonly with Tomcat**."* |
| 集成测试环境 | *"Ehcache's own **caching and gzip filter integration tests** run against **Tomcat 5.5 and Tomcat 6**."* |
| 持续测试承诺 | *"Tomcat will continue to be tested against Ehcache."* |
| 分级结论 | *"Accordingly, **Tomcat is tier one for Ehcache**."* |

> [!note] 核心考点
> - **tier one（一级支持）**：Ehcache 官方持续回归测试 Tomcat。
> - 测试的不仅是 Ehcache core，还包括 **Web 缓存（caching filters）与 gzip filter** —— 这两个都是 **Servlet Filter**，必须在真容器里验证（呼应 Ch5 提到的 Ehcache Web Cache）。
> - 测试版本 **Tomcat 5.5 / 6** 反映文档年代（2017 版本仍引用 5.5，说明这部分内容长期未更新）。

> [!warning] 时代性标注
> 本章提到的 `$TOMCAT_HOME/common/lib` 是 **Tomcat 5.x 的目录结构**；**Tomcat 6 起被 `$CATALINA_HOME/lib` 取代**（已经没有 `common/lib`）。复习时把 `$TOMCAT_HOME/common/lib` **理解为「Tomcat 的公共 lib 目录（shared/common classloader 层）」**即可，**原样保留但不照抄路径**。

#### Tomcat Issues and Best Practices（p36）

> [!abstract] 本节主线
> **四个问题 + 四个解法。** 其中**前三个的解法都指向同一件事：把 ehcache.jar 移出 WAR，放进 Tomcat 的公共 lib 目录**。这背后是同一个根因：**Tomcat 的 webapp classloader 与 RMI 的交互**。

> [!info] 建议复习：三个问题的共同根因图（原文无图，需脑补）
> `webapp classloader（每次 redeploy 都会新建）` ↔ `RMI runtime（JVM 级别、持有类引用）` 的错配；
> 核心结论是 **RMI 是 JVM 级的、按 codebase（URL）反序列化，webapp 生命周期短于 RMI 注册 ⇒ 一旦 redeploy，旧的 classloader 与新/旧 RMI stub 互相找不到**。把 jar 移到 **Tomcat 公共 lib** 就把 Ehcache 提升到**容器级 classloader**，生命周期与容器一致，三个问题同时消失。

##### Problem rejoining a cluster after a reload（p36）

**现象：**
> *"If I **restart/reload** a web application in Tomcat that has a CacheManager that is **part of a cluster**, the CacheManager **is unable to rejoin the cluster**."*

**日志（把 `net.sf.ehcache.distribution` 的日志级别设为 `FINE` 会看到）：**

```
FINE: Unable to lookup remote cache peer for .... 
Removing from peer list. 
Cause was: error unmarshalling return; 
nested exception is: java.io.EOFException.
```

| 排查要素 | 值 |
|---|---|
| 诊断手段 | 把 **`net.sf.ehcache.distribution`** 的日志级别调到 **`FINE`** |
| 关键异常 | `error unmarshalling return` → `java.io.EOFException` |
| 后果 | **该 peer 被移出 peer list**（"Removing from peer list"），集群复制彻底断掉 |

**原因与解法：**

> *"The **Tomcat and RMI class loaders do not get along that well**. Move **ehcache.jar to `$TOMCAT_HOME/common/lib`**. This fixes the problem. **This issue happens with anything that uses RMI, not just Ehcache.**"*

> [!note] 核心考点（泛化）
> 最后一句是本章最有价值的一句：**这不是 Ehcache 的问题，是 Tomcat + RMI 的通用问题**。任何在 Tomcat 里用 RMI 的组件踩的都是同一个坑。
> 机理：webapp redeploy 后原 classloader 被丢弃，但 RMI 的远程对象/反序列化还在用旧的类引用 ⇒ unmarshalling 失败 ⇒ EOFException。

> [!warning] 易错点：`FINE` 不是 `INFO`
> JUL（java.util.logging）级别链：`SEVERE > WARNING > INFO > CONFIG > FINE > FINER > FINEST`。**`FINE` 默认是关的**，必须显式打开——**这是官方给的标准诊断手法**。

##### Class-loader memory leak（p36）

**现象：**
> *"In development, there appears to be **class loader memory leak** as I **continually redeploy** my web application."*

**原因与解法：**
> *"There are **lots of causes of memory leaks on redeploy**. **Moving Ehcache out of the WAR and into `$TOMCAT/common/lib` fixes this leak.**"*

| 维度 | 内容 |
|---|---|
| 触发条件 | **反复 redeploy**（开发环境最常见） |
| 一般原因 | "lots of causes of memory leaks on redeploy"（原文承认原因很多） |
| 针对 Ehcache 的解法 | **移出 WAR** → `$TOMCAT/common/lib` |

> [!warning] 为什么会导致泄漏？
> Ehcache 的 CacheManager 里可能持有**后台线程**（DiskStore writer、replication listener、定时过期线程等）。这些线程是 **JVM 级**的，它们的 **context classloader 指向 webapp classloader** ⇒ webapp classloader 无法被 GC ⇒ **每次 redeploy 泄漏一份**。
> 注意原文措辞是 "**there appears to be**"（似乎有）——官方并没有 100% 确认，但解法明确。这也提示：**生产环境务必显式 `CacheManager.shutdown()`**（呼应 Ch1/JRuby 章节里的 shutdown 建议）。

> [!note] 与第 4 章 shutdown 的呼应
> Ch4 说 *"it is always a good idea to do it [manager.shutdown]"*；本节给的是**容器层面的解法**。两条路互补：
> 1. **代码层**：在 `ServletContextListener#contextDestroyed` 里 `CacheManager.getInstance().shutdown()`。
> 2. **部署层**：把 ehcache.jar 放到容器公共 lib（这样 CacheManager 随容器而非 webapp 生命周期）。

##### RMI CacheException - problem starting listener for RMICachePeer（p36）

**异常：**

```
net.sf.ehcache.CacheException: Problem starting listener for RMICachePeer ... 
java.rmi.UnmarshalException: error unmarshalling arguments; 
nested exception is: java.net.MalformedURLException: no protocol: Files/Apache.
```

**根因（原文）：**
> *"This issue occurs to **any RMI listener started on Tomcat** whenever **Tomcat has spaces in its installation path**."*

**解法：**
> *"It can be worked around in Tomcat. The workaround is to **remove the spaces in your Tomcat installation path**."*

| 项 | 内容 |
|---|---|
| 触发条件 | Tomcat **安装路径含空格**（典型：`C:\Program Files\Apache...`） |
| 直接现象 | `MalformedURLException: no protocol: Files/Apache` |
| 影响面 | **任何在 Tomcat 上启的 RMI listener**（不只是 Ehcache） |
| 解法 | **去掉安装路径里的空格** |

> [!warning] 机理拆解（必考）
> RMI 需要把 **codebase 作为 URL 发布**。`C:\Program Files\Apache...` 被 RMI 当成 URL 解析时，**空格使 URL 断成两截**：`Files/Apache` 被当作协议之后的部分，但它没有合法协议前缀 ⇒ `no protocol: Files/Apache`。
> ⇒ 看到 **`no protocol:`** 这类 MalformedURLException，**第一反应去查路径里的空格**（同理适用于 Linux 下的某些特殊字符）。

##### Multiple host entries in Tomcat's server.xml stops replication from occurring（p36）

**现象：**
> *"The presence of **multiple `<Host>` entries** in Tomcat's **`server.xml`** **prevents replication from occurring**."*

**细节条件（原文）：**
> *"The issue is with **adding multiple hosts on a single Tomcat connector**. If **one of the hosts is `localhost` and another starts with `v`**, then the **caching between machines when hitting localhost stops working correctly**."*

**解法：**
> *"The workaround is to **use a single `<Host>` entry** or to **make sure they don't start with 'v'**."*

**官方态度：**
> *"**Why this issue occurs is presently unknown**, but it is **Tomcat-specific**."*

| 项 | 内容 |
|---|---|
| 触发配置 | 单个 connector 上配了**多个 `<Host>`** |
| 具体踩坑组合 | 一个 host 叫 **`localhost`**，另一个 host 名**以字母 `v` 开头** |
| 后果 | 访问 localhost 时**跨机器缓存不工作** |
| 解法 ① | 只用**单个 `<Host>`** |
| 解法 ② | 保证 host **名不以 `v` 开头** |
| 根因 | **未知**（原文明确 "presently unknown"），且是 **Tomcat 特有** |

> [!warning] 这条最反直觉
> "host 名以 v 开头"会导致远程缓存失效 —— 听起来像迷信，但原文是官方写的，且明确标注了 **root cause unknown**。
> 合理推测：可能与 Ehcache RMI peer URL 拼接时的某种字符串处理有关（例如 `v` 被当作某种前缀/协议片段），**但原文没有给出解释，本笔记不替它推测**。

> [!question] 自测
> Q1：Tomcat 上 Ehcache 集群的四个坑，各自解法是什么？
> A：① 重启后无法重新加集群 → jar 移到 `$TOMCAT_HOME/common/lib`；② redeploy 类加载器泄漏 → 同样移 jar（+ 代码里显式 shutdown）；③ RMICachePeer 监听器启动失败（`no protocol: Files/Apache`）→ 去掉 Tomcat 安装路径的空格；④ 多 `<Host>` 且一个为 localhost、另一个以 v 开头 → 复制失效，用单 Host 或改名。
>
> Q2：为什么前三坑的解法都指向"移出 WAR"？
> A：因为它们共享同一个根因——**webapp classloader 的生命周期远短于 JVM 级的 RMI/线程资源**。把 Ehcache 提升到容器级（公共 lib）让它生命周期对齐容器。

---

### 7 Using Ehcache with JDBC（p37）

> [!abstract] 本章主线
> 不用 ORM、直接写 JDBC 时，在 **DAO / DAL 层**加缓存。全章三节：**① 为什么可行、带来什么收益**；**② 三步落地法**（识别可缓存方法 → 建 Cache 并注入 → get/put）；**③ 一个完整 Spring 接线样例**（`CacheWrapper` + `GenericDao` + `PetDaoImpl` + `application.xml`）。p37–41。

> [!note] 本章的独特价值
> 前六章都是"框架替你管理缓存"（Hibernate region / Spring annotation / Rails cache store），**本章是唯一一个「纯手写 cache-aside」的完整范例**——理解它等于理解所有缓存接入的本质：**在 DAO 方法里先查缓存，miss 再查库并回填**。

#### About JDBC Caching（p38）

> 原文：*"Ehcache can easily be combined with your existing JDBC code. **Whether you access JDBC directly, or use a Data Access Object/Data Access Layer (DAO/DAL)**, Ehcache can be combined with your existing data access pattern."*

**收益三连（原文列举）：**

| 收益 | 原文 |
|---|---|
| 提速 | **"speed up frequently accessed data"** |
| 体验 | **"reduce page load times"** |
| 减载 | **"improve performance, and reduce load from your database"**（同时还有 `reduce load from your database`） |

> [!note] 核心考点
> 关键词是 **pattern（访问模式）**：无论你用裸 JDBC 还是 DAO/DAL，**缓存是在"数据访问层"接入的**，不需要改 ResultSet 处理逻辑。这也是为什么它能"easily be combined with your **existing** JDBC code"。

#### Adding JDBC caching to DAO/DAL（p38）

> [!tip] 本节定位
> 原文把落地步骤写成**一条链路**：*"If your application already has a DAO/DAL, this is **a natural place to add caching**. To add caching, follow these steps:"*

**三步总览：**

| 步骤 | 原文 |
|---|---|
| 1 | **Identify** methods which can be cached. |
| 2 | **Instantiate** a cache and add a **member variable** to your DAO to hold a reference to it. |
| 3 | **Put and get** values from the cache. |

##### Identifying methods which can be cached（p38）

**筛选标准（原文给出两类）：**

| 可缓存的方法类型 | 原文 |
|---|---|
| ① 按 Id 取实体 | *"Any method which **retrieves entities by an Id**."* |
| ② 容忍过期数据的查询 | *"Any queries which can **tolerate some inconsistent or out of date data**."* |

**常见可缓存方法签名（原文示例）：**

```java
public V getById(final K id); 
public Collection findXXX(...);
```

> [!note] 核心考点：准入条件
> 判据只有两条：**① 能按 key 取（天然适合 key-value 缓存）**；**② 能容忍一定的不一致/过期**。
> ⇒ **强一致**（余额、库存扣减、账务）**不在此列**。这是 **缓存一致性** 最基本的选型判断。
>
> `getById` 与 `findXXX` 的组合也很典型：**前者按主键精确缓存**，**后者是集合查询**（命中率低、易失效，通常要么不缓存要么短 TTL）。

##### Instantiate a cache and add a member variable（p38）

**路线 A：用了 DI 框架（推荐）**

> *"Your DAO is probably already being managed by **Spring or Guice**, so simply add a **setter method** to your DAO such as **`setCache(Cache cache)`**. **Configure the cache as a bean** in your Spring or Guice config, and then use the frameworks injection methodology to inject an instance of the cache."*

| 动作 | 具体做法 |
|---|---|
| 加 setter | `setCache(Cache cache)` |
| 配 bean | 在 Spring/Guice 配置里把 cache 声明为 bean |
| 注入 | 用框架的 DI 机制注入 |

**路线 B：没用 DI 框架**

> *"If you are **not using a DI framework** such as Spring or Guice, then you will need to **instantiate the cache during the bootstrap** of your application. As your DAO layer is being instantiated, **pass the cache instance to it**."*

| 动作 | 时机 |
|---|---|
| 实例化 cache | **应用 bootstrap 期** |
| 传给 DAO | DAO 层被实例化时 |

> [!warning] 易错点
> 路线 B 里最关键的是 **CacheManager 必须只创建一次**（bootstrap 期），而不是每次 new DAO。理由同 Ruby 章节：同名 CacheManager 冲突 + 重复加载 ehcache.xml + 内存泄漏。

##### Put and get values from the cache（p38）

> 原文：*"Now that your DAO/DAL has a cache reference, you can start to use it. You will want to consider using the cache using one of **two standard cache access patterns**: **cache-aside** / **cache-as-sor**(t). You can read more about these in **"Cache Usage Patterns" in the Ehcache Developer Guide**."*

| 模式 | 原文名 | 说明 |
|---|---|---|
| cache-aside | **`cache-aside`** | 应用自己负责：先查缓存，miss 查库，再回填 |
| cache-as-sor | **`cache-as-sor`** | 原文该词被排版截断（`cache-as-sor` 后应有 `t` 类字符），下文 Sample Code 明确用的是 **cache-aside** |

> [!warning] 原文排版缺陷（如实标注）
> 原文把两种模式写成 `cache-aside` 与 **`cache-as-sor`**（p38），后者**明显缺字符**。结合 Ehcache 官方术语，另一种应为 **cache-as-SoR（System of Record）** 系列（read-through / write-through / write-behind）。**本笔记按原文保留 `cache-as-sor` 并标注为缺字，不擅自补全为特定模式名。**

> [!note] 交叉引用
> "Cache Usage Patterns" 在 **Ehcache Developer Guide** 里——本语料未包含该文档。已知：`cache-aside`（应用管）/ `read-through`（CacheLoader）/ `write-through` / `write-behind`（CacheWriter）是 Ehcache 文档里的标准分类。

#### Sample Code（p39）

> [!abstract] 本节主线
> 一个用 **cache-aside** + **Spring IoC** 接线的完整 DAO 缓存样例。原文自述的设计要点四条：
> 1. 实现了一个 **DAO-based cache using cache-aside methodology**，并用 Spring 接线。
> 2. 代码仿照 **Spring Framework PetClinic 样例应用**实现一个 `PetDao`。
> 3. 采用标准模式：一个**抽象的 `GenericDao`**，所有 Dao 继承它。
> 4. 用 **Spring 的 `SimpleJdbcTemplate`** 简化数据库访问；另外**实现一个持有 cache name 的 wrapper**，让 Ehcache 在 Spring 里更好用。
>
> *"The following are relevant snippets from the example files. **A full project will be available shortly.**"* —— **原文声明完整项目"稍后提供"，当前只有片段。**

> [!info] 建议复习：样例的四层接线图（原文无图，需脑补）
> `application.xml(Spring) → jdbcTemplate + dataSource + cacheManager(EhCacheManagerFactoryBean) + petCache(EhCacheWrapper) → petDao(PetDaoImpl) → GenericDao（内含 CacheWrapper 引用）`；
> 核心结论是 **把 Ehcache 的 `Cache` 包一层 `CacheWrapper`，只暴露 `put(K,V)` / `get(K)` 两个方法**，从而 **DAO 完全不依赖 Ehcache 类型（`Element`、`CacheManager`）**——这是可测试性与解耦的关键设计。

##### CacheWrapper.java（p39）

> 原文定位：*"Simple get/put wrapper interface."*

```java
public interface CacheWrapper<K, V> 
{ 
 void put(K key, V value); 
 V get(K key); 
}
```

| 成员 | 说明 |
|---|---|
| 泛型 `<K, V>` | key 类型 / value 类型 |
| `void put(K key, V value)` | 写 |
| `V get(K key)` | 读 |

> [!note] 核心考点：为什么要这一层抽象？
> 1. **解耦**：`GenericDao` 只认识 `CacheWrapper`，不认识 `Cache` / `Element` / `CacheManager` ⇒ **单元测试可用 Map 实现替换**。
> 2. **泛型化**：Ehcache 原生 API 是 `put(Element)` / `get(Object): Element`，而这里直接 `get(K): V`。
> 3. **命名注入**：wrapper 持有 `cacheName`，让"多个 DAO 共用同一个 CacheManager 但不同 cache"变成 Spring 里配两个 bean 的事。

##### EhcacheWrapper.java（p39–40）

> 原文定位：*"The wrapper implementation. **Holds the name so caches can be named.**"*

```java
public class EhCacheWrapper<K, V> implements CacheWrapper<K, V> 
{ 
    private final String cacheName; 
    private final CacheManager cacheManager; 
    public EhCacheWrapper(final String cacheName, final CacheManager cacheManager) 
    { 
    this.cacheName = cacheName; 
    this.cacheManager = cacheManager; 
    } 
    public void put(final K key, final V value) 
    { 
    getCache().put(new Element(key, value)); 
    } 
    public V get(final K key, CacheEntryAdapter<V> adapter) 
    { 
    Element element = getCache().get(key); 
    if (element != null) { 
        return (V) element.getValue(); 
    } 
    return null; 
    } 
    public Ehcache getCache() 
    { 
    return cacheManager.getEhcache(cacheName); 
    } 
}
```

**逐成员解析：**

| 成员 | 类型 | 作用 |
|---|---|---|
| `cacheName` | `private final String` | 保存要用的 cache 名 |
| `cacheManager` | `private final CacheManager` | 持有 CacheManager 引用（构造注入） |
| 构造器 | `(String cacheName, CacheManager cacheManager)` | 两个**构造参数**（对应 Spring 里两个 `<constructor-arg>`） |
| `put` | `getCache().put(new Element(key, value))` | 包一层 Ehcache `Element` |
| `getCache()` | `cacheManager.getEhcache(cacheName)` | 按名取 Ehcache 原生 `Ehcache` 对象 |
| `get()` | `if (element != null) return (V) element.getValue(); return null;` | **miss 返回 null**（这是 cache-aside 的契约：null ⇒ 需要查库） |

> [!warning] 原文代码缺陷（如实标注，重要）
> 1. **接口与实现签名不匹配**：接口声明 `V get(K key)`，实现却是 `public V get(final K key, CacheEntryAdapter<V> adapter)` —— **多了一个 `CacheEntryAdapter` 参数，这不是合法的 `@Override`**。要么接口里也应有该参数，要么实现里应去掉。**原文此处不一致，如实标注。**
> 2. **`CacheEntryAdapter<V>` 在本段代码中未定义也未使用**：方法体完全没有用到 `adapter`。推测作者意图是"用适配器把 Element 转成 V"，但最后用了强制转型 `(V) element.getValue()`。
> 3. **未加 `@Override`**：这正好掩盖了第 1 点里的签名不一致问题。
>
> ⇒ 复习结论：**这段样例代码不能直接编译**，要理解它的**设计意图**（解耦 + 命名 + 泛型），使用时自行修正签名。

> [!note] `CacheManager.getEhcache(String)` vs `getCache(String)`
> 这里用的是 **`getEhcache(cacheName)`**（返回 `net.sf.ehcache.Ehcache`），而不是 `getCache()`（返回 `net.sf.ehcache.Cache`）。`Ehcache` 是接口，`Cache` 是实现类之一。**用接口类型更好**，这与上面"依赖抽象不依赖具体"的设计一致。

##### GenericDao.java（p40）

> 原文定位：*"The Generic Dao. **It implements most of the work.**"*

```java
public abstract class GenericDao<K, V extends BaseEntity> implements Dao<K, V> 
{ 
    protected DataSource datasource; 
    protected SimpleJdbcTemplate jdbcTemplate; 
    /* Here is the cache reference */ 
    protected CacheWrapper<K, V> cache; 
    public void setJdbcTemplate(final SimpleJdbcTemplate jdbcTemplate) { 
        this.jdbcTemplate = jdbcTemplate; 
    } 
    public void setDatasource(final DataSource datasource) { 
        this.datasource = datasource; 
    } 
    public void setCache(final CacheWrapper<K, V> cache) { 
        this.cache = cache; 
    } 
    /* the cacheable method */ 
    public V getById(final K id) { 
    V value; 
    if ((value = cache.get(id)) == null) { 
        value = this.jdbcTemplate.queryForObject(findById, mapper, id); 
        if (value != null) { 
        cache.put(id, value); 
        } 
    } 
    return value; 
    } 
    /** rest of GenericDao implementation here **/ 
    /** ... **/ 
    /** ... **/ 
    /** ... **/ 
}
```

**cache-aside 的 `getById` 逐行拆解（本节最重要的考点）：**

| 行 | 语义 |
|---|---|
| `V value;` | 结果变量 |
| `if ((value = cache.get(id)) == null)` | **① 先查缓存**；赋值同时判 null（compact 写法） |
| `value = this.jdbcTemplate.queryForObject(findById, mapper, id);` | **② miss ⇒ 查库**（`SimpleJdbcTemplate.queryForObject(sql, RowMapper, args...)`） |
| `if (value != null) { cache.put(id, value); }` | **③ 回填缓存**——且**只在非空时回填** |
| `return value;` | 返回 |

> [!note] 核心考点：为什么 `if (value != null)` 才 put？
> 避免**缓存穿透（cache penetration）**：如果 id 不存在，不回填 null，否则每次查同一个不存在的 id 都还要走一次"缓存里有 null ⇒ 返回"（这个契约下会误判为命中）。
> 更精确的区分：
> | 现象 | 是否回填 null | 影响 |
> |---|---|---|
> | **缓存穿透** | **不回填**（本样例做法） | 每次都查库，但库很快返回空 ⇒ 风险可控；**但被恶意打大量不存在 id 时 DB 仍会承压**（真要防穿透需布隆过滤器/空值短 TTL） |
> | **缓存击穿** | 热点 key 过期瞬间大量并发打到 DB | 本样例**没有防护**（需 `@Cacheable(sync=true)` 或分布式锁） |
>
> **本样例只解决了"不缓存 null"，没有解决穿透与击穿** —— 复习时不要把它当银弹。

> [!warning] 缓存三大问题在这里的对照
> | 问题 | 本样例是否处理 | 说明 |
> |---|---|---|
> | **穿透**（查不存在的 key） | ❌ 部分 | 不回填 null，但仍每次查库 |
> | **击穿**（热点 key 失效瞬间） | ❌ | 无 `sync`/锁机制 |
> | **雪崩**（大量 key 同时失效） | ❌ | ehcache.xml 未给出，取决于 TTL 是否随机化 |
>
> **更新路径也没处理**：`getById` 缓存了，但样例里**没有任何失效/更新逻辑**（没有 update/delete 方法）。生产一定要有写路径的 `cache.remove(id)` 或 `@CacheEvict`——参照 Ch3 Spring 的 `@CacheEvict` 与 Ch4 Rails 的 `expire_action`。

**其余成员：**

| 成员 | 用途 |
|---|---|
| `protected DataSource datasource` | 数据源 |
| `protected SimpleJdbcTemplate jdbcTemplate` | Spring JDBC 模板 |
| `protected CacheWrapper<K, V> cache` | **缓存引用**（原文注释 `/* Here is the cache reference */`） |
| `setJdbcTemplate` / `setDatasource` / `setCache` | 三个 setter ⇒ 对应 Spring 的 `<property name="..." ref="..."/>` |
| `V extends BaseEntity` | 泛型约束：实体必须继承 `BaseEntity` |

##### PetDaoImpl.java（p40）

> 原文定位：*"The Pet Dao implementation. **It doesn't really need to do anything unless specific methods not available via GenericDao are cacheable.**"*

```java
public class PetDaoImpl extends GenericDao<Integer, Pet> 
implements PetDao 
{ 
/** ... **/ 
}
```

> [!note] 核心考点：零代码继承
> `PetDaoImpl` **一行实现都不用写**就获得了带缓存的 `getById`。这是 **`GenericDao` + 模板方法**模式的收益：**缓存逻辑在基类里写一次，所有子类自动获得**。
> 只有**基类没覆盖到的方法需要缓存**时才要在子类里重写——这与 Ch3 Spring 注解方案形成对比：**注解方案每个方法都要显式标注，模板基类方案批量生效**。二者可组合使用。

##### application.xml（p40–41）

> 原文定位：*"The Spring configuration file. We need to configure the **JdbcTemplate, Datasource, CacheManager, PetDao, and the Pet cache** using the spring configuration file."*

```xml
<!-- datasource and friends --> 
<bean id="dataSource" class="org.springframework.jdbc.datasource 
  .FasterLazyConnectionDataSourceProxy"> 
  <property name="targetDataSource" ref="dataSourceTarget"/> 
</bean> 
<bean id="dataSourceTarget" class="com.mchange.v2.c3p0.ComboPooledDataSource" 
      destroy-method="close"> 
  <property name="user" value="${jdbc.username}"/> 
  <property name="password" value="${jdbc.password}"/> 
  <property name="driverClass" value="${jdbc.driverClassName}"/> 
  <property name="jdbcUrl" value="${jdbc.url}"/> 
  <property name="initialPoolSize" value="50"/> 
  <property name="maxPoolSize" value="300"/> 
  <property name="minPoolSize" value="30"/> 
  <property name="acquireIncrement" value="2"/> 
  <property name="acquireRetryAttempts" value="0"/> 
</bean> 
<!-- jdbctemplate --> 
<bean id="jdbcTemplate" class="org.springframework.jdbc.core.simple.SimpleJdbcTemplate"> 
  <constructor-arg ref="dataSource"/> 
</bean> 
<!-- the cache manager --> 
<bean id="cacheManager" class="EhCacheManagerFactoryBean"> 
  <property name="configLocation" value="classpath:${ehcache.config}"/> 
</bean> 
<!-- the pet cache to be injected into the pet dao --> 
<bean name="petCache" class="EhCacheWrapper"> 
  <constructor-arg value="pets"/> 
  <constructor-arg ref="cacheManager"/> 
</bean> 
<!-- the pet dao --> 
<bean id="petDao" class="PetDaoImpl"> 
  <property name="cache" ref="petCache"/> 
  <property name="jdbcTemplate" ref="jdbcTemplate"/> 
  <property name="datasource" ref="dataSource"/> 
</bean>
```

**c3p0 数据源参数全解（易考的具体数值）：**

| 参数 | 值 | 含义 |
|---|---|---|
| `user` | `${jdbc.username}` | 用户名（属性占位符） |
| `password` | `${jdbc.password}` | 密码 |
| `driverClass` | `${jdbc.driverClassName}` | 驱动类 |
| `jdbcUrl` | `${jdbc.url}` | JDBC URL |
| `initialPoolSize` | **50** | 初始连接数 |
| `maxPoolSize` | **300** | 最大连接数 |
| `minPoolSize` | **30** | 最小连接数 |
| `acquireIncrement` | **2** | 连接耗尽时一次新增 2 个 |
| `acquireRetryAttempts` | **0** | **重试次数 0 ⇒ 失败即报错**（不重试） |
| `destroy-method` | `close` | Spring 销毁时关闭连接池 |

> [!note] 引用链：三个 DataSource 相关 bean
> `dataSource`（`FasterLazyConnectionDataSourceProxy`，**代理**）→ `targetDataSource` → `dataSourceTarget`（c3p0 `ComboPooledDataSource`，**真实池**）。
> 代理层的目的：**延迟获取真实连接**（只有真正要执行 SQL 时才从池里拿），避免事务管理器过早占用连接。

**缓存相关的三个 bean 接线：**

| bean id | class | 注入方式 | 说明 |
|---|---|---|---|
| `cacheManager` | `EhCacheManagerFactoryBean` | `<property name="configLocation" value="classpath:${ehcache.config}"/>` | **ehcache.xml 位置用属性占位符** `${ehcache.config}` |
| `petCache` | `EhCacheWrapper` | `<constructor-arg value="pets"/>` + `<constructor-arg ref="cacheManager"/>` | 两个构造参数顺序对应 `(String cacheName, CacheManager cm)`；**cache 名 = `pets`** |
| `petDao` | `PetDaoImpl` | `<property cache=petCache>` / `jdbcTemplate=jdbcTemplate` / `datasource=dataSource` | 三个 setter 全用上 |

> [!warning] 易错点：`<constructor-arg>` 的顺序依赖
> `petCache` 用两个 `<constructor-arg>` 且**没有 `index` 或 `name` 属性** ⇒ **靠书写顺序匹配构造器参数**。
> 顺序必须是 `value="pets"`（String cacheName）**在前**、`ref="cacheManager"`（CacheManager）**在后**，与 `EhCacheWrapper(String, CacheManager)` 一致。**调换顺序会导致类型转换错误。** 生产建议显式写 `index="0" / index="1"` 或 `name=`。

> [!warning] 原文省略（如实标注）
> `class="EhCacheManagerFactoryBean"` / `class="EhCacheWrapper"` / `class="PetDaoImpl"` **均未写全限定包名**。
> - `EhCacheManagerFactoryBean` 实际是 **Spring 的 `org.springframework.cache.ehcache.EhCacheManagerFactoryBean`**（与 Ch3 一致）。
> - `EhCacheWrapper` / `PetDaoImpl` 是本样例自定义类，包名未给出。
> ⇒ 这是**片段（snippets）省略而非配置错误**，但抄用时必须补全包名。

> [!info] 建议复习原书代码块：p39–p41 Sample Code 四件套
> 这组代码的价值在于展示**一个完整的 hand-written cache-aside 接线**：`CacheWrapper` 接口 → `EhCacheWrapper` 实现 → `GenericDao` 里的三行 cache-aside → Spring XML 把三者串起来。
> 核心结论：**只用 `put(K,V)` / `get(K)` 两个方法就能完成整套缓存接入，且业务 DAO 对 Ehcache 零依赖**。

> [!question] 自测（第 7 章）
> Q1：`GenericDao.getById` 的 cache-aside 三步是什么？为什么 `value != null` 才 put？
> A：① 先 `cache.get(id)`；② miss 则 `jdbcTemplate.queryForObject`；③ 非空才 `cache.put`。因为 null 回填会让"不存在"伪装成"命中"，且污染缓存。
> Q2：这个样例**没有**处理什么？
> A：更新/删除路径的失效、缓存击穿（热点 key 并发重建）、雪崩；另外 `findXXX` 类集合查询也没给缓存实现。

---

### 8 Using Ehcache with OpenJPA（p43）

> [!abstract] 本章主线
> Ehcache 作为 **Apache OpenJPA** 的二级缓存 / 查询缓存。全章四节：**安装与配置**、**Default Cache**、**Troubleshooting**、**更多信息**。p43–45。
> 与 Ch1 Hibernate 对照学习：**两者都是 JPA,_NAMESPACE 级别的 L2 cache 集成，但配置属性名完全不同**（Hibernate 用 `hibernate.cache.*`，OpenJPA 用 `openjpa.*`）。

> [!note] 本章的核心映射关系
> | Hibernate（Ch1） | OpenJPA（Ch8） |
> |---|---|
> | `hibernate.cache.use_second_level_cache=true` | `openjpa.DataCache=true` |
> | `hibernate.cache.use_query_cache=true` | `openjpa.QueryCache=ehcache` |
> | `hibernate.cache.region.factory_class=EhCacheRegionFactory` | `openjpa.DataCacheManager=ehcache` |
> | 实体 `@Cache(usage=...)` | （本章未给出**逐实体**开关，见下对比） |
>
> ⚠️ **注意差异**：OpenJPA 的 `DataCache` 是**全局开关**（打开后所有实体都进缓存），**本章没有给出像 Hibernate `<cache usage=...>` 那样的逐实体 / 逐策略配置**。

#### Installation and Configuration（p44）

##### Installation（p44）

> 原文：*"Ehcache easily integrates with the **OpenJPCA** persistence framework from Apache."*

> [!warning] 原文笔误（如实标注）
> 原文写的是 **`OpenJPCA`**，正确拼写应为 **`OpenJPA`**。这是明显的打字错误（PCA vs JPA），本笔记显式标注、**不替原文掩盖**。

**Maven 依赖（原文给出，注意这不是完整的 `<dependency>` 块）：**

```xml
<groupId>net.sf.ehcache</groupId> 
<artifactId>ehcache-openjpa</artifactId> 
<version>0.1</version>
```

| 坐标 | 值 |
|---|---|
| `groupId` | **`net.sf.ehcache`** |
| `artifactId` | **`ehcache-openjpa`** |
| `version` | **`0.1`** |

> [!warning] 原文不完整（如实标注）
> 上面三行**缺少外层的 `<dependency>` 标签**（对照 Ch1/Ch7 里给出的完整依赖块）。抄用时需自行包一层 `<dependency>...</dependency>`。
> 另外 **0.1 vs 0.2 版本差**需注意：后文 "The Default Cache" 明确提到 *"Ehcache's OpenJPA module **(from 0.2)** uses the defaultCache..."* —— **安装节给 0.1，而功能描述针对 0.2+**，这是原文的版本不一致，**如实标注**。若要用 defaultCache 自动创建缓存的行为，需 **≥0.2**。

**或手动下载：** `http://ehcache.org/downloads/catalog`

##### Configuration（p44）

> *"For enabling Ehcache as second-level cache, the **`persistence.xml`** file should include the following configurations:"*

```xml
<property name="openjpa.Log" value="SQL=TRACE" /> 
<property name="openjpa.QueryCache" value="ehcache" /> 
<property name="openjpa.DataCache" value="true"/> 
<property name="openjpa.RemoteCommitProvider" value="sjvm"/> 
<property name="openjpa.DataCacheManager" value="ehcache" />
```

**五个属性逐一解析：**

| 属性 | 值 | 作用 | 备注 |
|---|---|---|---|
| `openjpa.Log` | **`SQL=TRACE`** | 打开 SQL 追踪日志 | **Troubleshooting 的验证手段**（下节用它判断有没有查库） |
| `openjpa.QueryCache` | **`ehcache`** | 开启**查询缓存**，实现用 ehcache | 对应 Hibernate 的 `use_query_cache` |
| `openjpa.DataCache` | **`true`** | 开启**数据缓存（二级缓存）** | 对应 Hibernate 的 `use_second_level_cache` |
| `openjpa.RemoteCommitProvider` | **`sjvm`** | 单 JVM 的远程提交提供者 | `sjvm` = **single JVM** |
| `openjpa.DataCacheManager` | **`ehcache`** | 指定 **DataCache 管理器实现**为 ehcache | 相当于 Hibernate 的 region factory 选择 |

> [!tip] 术语对照：DataCache = 二级缓存
> OpenJPA 里 **`DataCache`（数据缓存）就是 JPA 语境的 L2 cache**（按实体 id 缓存实体实例）；**`QueryCache`** 缓存查询主键结果。与 Hibernate 的 L2/Query 完全同构。

> [!note] `sjvm` 的含义
> `RemoteCommitProvider` 负责**跨 JVM 的缓存失效通知**。`sjvm`（single JVM）是**单机版实现**，只在同一 JVM 内广播失效事件。
> ⇒ 配了 `sjvm` 就意味着**没有集群级的一致性保障**。集群环境必须换别的实现（如 `tcp` / `jms`）——**本章未给出集群配置，如实标注缺失**。

**ehcache.xml 示例（原文 p44–45，跨页合并）：**

```xml
<ehcache xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
xsi:noNamespaceSchemaLocation="ehcache.xsd" updateCheck="false" 
monitoring="autodetect" 
dynamicConfig="true" name="TestCache"> 
<diskStore path="/path/to/store/data"/> 
<defaultCache 
    maxEntriesLocalHeap="10000" 
    eternal="false" 
    timeToIdleSeconds="120" 
    timeToLiveSeconds="120" 
    memoryStoreEvictionPolicy="LRU"> 
    <persistence strategy="localTempSwap"/> 
</defaultCache> 
<cache name="com.terracotta.domain.DataTest" 
    maxEntriesLocalHeap="200" 
    eternal="false" 
    timeToIdleSeconds="2400" 
    timeToLiveSeconds="2400" 
    memoryStoreEvictionPolicy="LRU">    
</cache> 
<cache name="openjpa" 
    maxEntriesLocalHeap="20000" 
    eternal="true" 
    memoryStoreEvictionPolicy="LRU">    
</cache> 
<cache name="openjpa-querycache" 
    maxEntriesLocalHeap="20000" 
    eternal="true" 
    memoryStoreEvictionPolicy="LRU">    
</cache> 
<cacheManagerPeerListenerFactory 
    class="org.terracotta.ehcachedx.monitor.probe.ProbePeerListenerFactory" 
         properties="monitorAddress=localhost, monitorPort=9889, 
         memoryMeasurement=true" /> 
</ehcache>
```

**`<ehcache>` 根元素上的四个属性（本章独有，必考）：**

| 属性 | 值 | 含义 |
|---|---|---|
| `updateCheck` | **`false`** | 关闭 Ehcache 的**版本更新检查**（避免启动时联网） |
| `monitoring` | **`autodetect`** | 监控模式**自动检测**（Terracotta 监控相关） |
| `dynamicConfig` | **`true`** | 允许**运行时动态修改缓存配置** |
| `name` | **`TestCache`** | 给这个 **CacheManager** 命名 |

> [!note] 核心考点
> 这四个属性是**前面 7 章都没出现过**的根级配置。特别是 **`updateCheck="false"`**（生产环境建议关掉，避免外部网络依赖）与 **`dynamicConfig="true"`**（配合 JMX 在运行期改 TTL/容量，呼应 Ch1 的 "Viewing Hibernate Statistics" 里提到的 change config element values）。

**四个 cache 的角色分工：**

| cache name | maxEntriesLocalHeap | eternal | TTI / TTL | 角色 |
|---|---|---|---|---|
| `defaultCache` | 10000 | false | 120 / 120 | 兜底模板 |
| **`com.terracotta.domain.DataTest`** | **200** | false | **2400 / 2400** | **实体 DataCache**（用全限定类名命名，与 Hibernate 规则一致） |
| **`openjpa`** | 20000 | **true** | — | **OpenJPA 的数据缓存区**（由 `DataCacheManager=ehcache` 使用） |
| **`openjpa-querycache`** | 20000 | **true** | — | **OpenJPA 的查询缓存区** |

> [!warning] 关键差异：OpenJPA 的缓存区是**一个整体**
> 与 Hibernate **每个实体一个 cache**（`com.xxx.Country`、`com.xxx.Country.collection`）不同：**OpenJPA 把所有 DataCache 条目放进同一个名为 `openjpa` 的缓存里**（`openjpa-querycache` 同理）。
> ⇒ **无法给单个实体单独调容量/TTL**——这是与 Hibernate 集成最重要的结构差异。
> 那 `com.terracotta.domain.DataTest` 这个 cache 又是什么？它是**实体自己的独立缓存**（样例里显式配的）。**原文没有解释这两个机制如何并存**，本笔记标注存疑——推测是样例遗留（不是所有实体都走 DataCacheManager 的 `openjpa` 区）。

> [!note] `eternal="true"` 的含义
> `openjpa` 与 `openjpa-querycache` 都设为 **永不过期** —— 因为它们的失效依赖 **OpenJPA 自己的失效通知机制**（`RemoteCommitProvider`），而不是 TTL/TTI。
> ⚠️ 同理于 Ch1 的 **`UpdateTimestampsCache` eternal=true**：**靠外部失效机制维护一致性的缓存，不应再配 TTL**，否则会读到脏数据或双重失效。

**监控监听器：**

```xml
<cacheManagerPeerListenerFactory 
    class="org.terracotta.ehcachedx.monitor.probe.ProbePeerListenerFactory" 
         properties="monitorAddress=localhost, monitorPort=9889, 
         memoryMeasurement=true" /> 
```

| 元素/属性 | 值 | 说明 |
|---|---|---|
| `class` | `org.terracotta.ehcachedx.monitor.probe.ProbePeerListenerFactory` | Terracotta 的**探针（probe）监听器** |
| `monitorAddress` | `localhost` | 监听地址 |
| `monitorPort` | **9889** | 监听端口 |
| `memoryMeasurement` | `true` | 开启**内存度量** |

#### The Default Cache（p45）

> 原文：*"As with Hibernate, **Ehcache's OpenJPA module (from 0.2) uses the `defaultCache` configured in ehcache.xml to create caches**. **For production, we recommend configuring a cache configuration in ehcache.xml for each cache, so that it may be correctly tuned.**"*

| 要点 | 说明 |
|---|---|
| 机制 | OpenJPA 模块 **（自 0.2 起）** 与 Hibernate 一样，用 **`defaultCache` 作为模板**创建所需缓存 |
| 生产建议 | **为每个 cache 单独配一份配置**，以便**正确调优** |

> [!note] 与 Ch1 的呼应（同一原则，第三次出现）
> Ch1 p10：*"Because the ehcache.xml file has a defaultCache, caches will always be created when required by Hibernate. However **you can gain more control over Hibernate caches by configuring each cache based on its name**."*
>
> ⇒ **通用规律：集成类缓存（Hibernate / OpenJPA / 任何 ORM）都会自动用 defaultCache 兜底，生产必须显式配。**
> 原因也一致：**缓存由数据库填充，容量可能非常大**（Ch1 原话：*"there is potential for them to become very large"*）。

> [!warning] 版本不一致（再次提示）
> 本节说 **"from 0.2"** 才用 defaultCache；但 Installation 节给的依赖版本是 **0.1**。**两处版本不同，原文矛盾，如实标注。**

#### Troubleshooting（p45）

**排查步骤（原文两条）：**

| 步骤 | 原文 | 做法 |
|---|---|---|
| ① | *"To verify that **OpenJPA is using Ehcache**, view the **SQL Trace** to find out whether it **queries the database**."* | 看 SQL Trace 是否还查库（对应 `openjpa.Log=SQL=TRACE`） |
| ② | *"If there are still problems, verify in the logs and that your **ehcache.xml file is being used**."* | 确认日志 + 确认 ehcache.xml 真的被加载 |

> [!warning] **最容易忽略的 fallback（必考）**
> 原文括号里的关键补充：
> *"(It could be that if the **ehcache.xml file is not found**, **`ehcache-failsafe.xml`** is used by default.)"*
>
> | 现象 | 根因 |
> |---|---|
> | 缓存配置完全不生效、容量/TTL 与自己配的不符、性能很差 | **ehcache.xml 没被找到**，Ehcache 静默回落到内置 **`ehcache-failsafe.xml`** |
>
> ⇒ **排查第一问永远是"我的 ehcache.xml 到底有没有被加载"**。这个 fallback 是 Ehcache 2.x 的默认行为，贯穿全书 Ch1/Ch4/Ch8/Ch9。

> [!note] `ehcache-failsafe.xml`
> Ehcache jar 内置的**兜底配置**（通常在 ehcache-core jar 的根包里）。特点：**容量极小、TTL 极短**，保证"能用但没效果"。它的存在意味着配置写错位置**不会报错**，只表现为"性能没提升"。

#### For Further Information（p45）

> OpenJPA 缓存更多资料：Apache OpenJPA 项目文档
> `http://openjpa.apache.org/builds/1.0.2/apache-openjpa-1.0.2/docs/manual/ref_guide_caching.html`

> [!note] 版本提示
> 该链接指向 **OpenJPA 1.0.2**（很老的版本），今日可能已重定向到最新版文档。**如实标注：原文给出的就是此 URL。**

> [!question] 自测（第 8 章）
> Q1：OpenJPA 里开二级缓存和查询缓存分别是哪两个属性？
> A：`openjpa.DataCache=true`（数据缓存/L2）与 `openjpa.QueryCache=ehcache`（查询缓存）。
> Q2：为什么 `openjpa` 与 `openjpa-querycache` 要配 `eternal="true"`？
> A：它们的失效由 OpenJPA 的通知机制（`RemoteCommitProvider`）负责，不需要也不应该再靠 TTL/TTI 失效——加了反而可能掩盖真实失效逻辑或读到脏数据。逻辑与 Ch1 的 `UpdateTimestampsCache`（同样 `eternal="true"`）完全一致。
> Q3：ehcache.xml 找不到时会发生什么？
> A：静默使用内置的 `ehcache-failsafe.xml`，不报错但配置全部失效。

---

### 9 Using Ehcache with Grails（p47）

> [!abstract] 本章主线
> Grails 用 Groovy + GORM（底层是 Hibernate），所以集成落在**修 `DataSource.groovy`** 上。全章三节：**① 配置 Ehcache 作为 Hibernate L2 cache（含 Overriding Defaults 的 ehcache.xml）**；**② Springcache 插件**（缓存 service 方法 / 页面片段 / flush）；**③ Web Sessions 集群**。p47–49。

#### About Using Ehcache with Grails（p48）

> [!note] 版本事实（原文第一句，必考）
> *"**Grails 1.2RC1 and higher use Ehcache as the default Hibernate second-level cache.**"*
> *"However **earlier versions of Grails ship with the Ehcache library** and are very simple to enable. The following steps show how to configure Grails to use Ehcache. **For 1.2RC1 and higher some of these steps are already done for you.**"*

| Grails 版本 | 状态 |
|---|---|
| **≥ 1.2RC1** | **默认**就用 Ehcache 作 Hibernate 二级缓存；下列步骤部分已自动完成 |
| **< 1.2RC1** | 发行包**自带 Ehcache 库**，启用很简单 |

##### Configuring Ehcache as the Second-Level Hibernate Cache（p48）

**改 `DataSource.groovy`（原文代码块，原样保留）：**

```groovy
hibernate { 
cache.use_second_level_cache=true 
cache.use_query_cache=true 
cache.provider_class='org.hibernate.cache.EhCacheProvider' 
}
```

| 属性 | 值 | 对应 Ch1 的等价写法 |
|---|---|---|
| `cache.use_second_level_cache` | `true` | `hibernate.cache.use_second_level_cache` |
| `cache.use_query_cache` | `true` | `hibernate.cache.use_query_cache` |
| `cache.provider_class` | `org.hibernate.cache.EhCacheProvider` | **`hibernate.cache.provider_class`** |

> [!warning] **关键易错点：用的是老 API**
> 1. Grails 这里用的是 **`cache.provider_class`**（Hibernate 3.2 的**旧 provider API**），**不是** Ch1 推荐的 **`hibernate.cache.region.factory_class`**（3.3+ 的 region factory API）。
> 2. 类名 **`org.hibernate.cache.EhCacheProvider`** 是 **Hibernate 发行包自带**的那个 provider（见 Ch1 FAQ ②：*"Since Hibernate 2.1, Hibernate has included an Ehcache CacheProvider"*），**不是** Ch1 主推的 `net.sf.ehcache.hibernate.EhCacheRegionFactory` / `org.hibernate.cache.ehcache.EhCacheRegionFactory`。
> 3. 按 Ch1 "Upgrading" 节的说法，**旧 SPI 有重量级同步**，性能较差，且 `EhCacheProvider` 已 deprecated。
>
> ⇒ **这是本指南内部的一处不一致**：Ch1 教用 region factory，Ch9 却用旧 provider_class。**如实标注，不替原文调和。** 实际项目中 Grails 版本若支持，应改用 `region.factory_class`。

##### Overriding Defaults（p48）

> 与 Hibernate 同理：*"As is usual with Hibernate, it will use the **defaultCache configuration as a template** to create new caches as required. **For production use you often want to customize** the cache configuration. To do so, **add an ehcache.xml configuration file to the `conf` directory** (the same directory that contains `DataSource.groovy`)."*

| 要点 | 内容 |
|---|---|
| 默认行为 | 用 **`defaultCache` 作模板**自动创建所需缓存 |
| 生产建议 | **自定义配置** |
| 放置位置 | **`conf` 目录**（与 `DataSource.groovy` 同级） |

> [!warning] 第三次出现同一原则
> Ch1（Hibernate）、Ch8（OpenJPA）、Ch9（Grails）都在说**同一件事**：集成缓存会自动用 defaultCache 兜底，生产必须显式配，且要放对目录。
> Ch4 还补充了 JRuby 的约定（Rails 放 `config` 目录）。**"配置文件放错位置 ⇒ 静默回落 failsafe" 是全书总纲级的坑。**

**Grails 起步用 ehcache.xml（原文 p48，标注说明：*"works with the Book demo app and is good as a starter configuration for Grails"*）：**

```xml
<?xml version="1.0" encoding="UTF-8"?> 
<ehcache xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
    xsi:noNamespaceSchemaLocation="ehcache.xsd" > 
    <diskStore path="/path/to/store/data"/> 
    <cacheManagerEventListenerFactory class="" properties=""/> 
    <defaultCache 
       maxEntriesLocalHeap="10000" 
       eternal="false" 
       timeToLiveSeconds="120"> 
       <persistence strategy="none"/> 
    </defaultCache> 
    <cache name="Book" 
      maxEntriesLocalHeap="10000" 
      timeToIdleSeconds="300" 
       /> 
    <cache name="org.hibernate.cache.UpdateTimestampsCache" 
      maxEntriesLocalHeap="10000" 
      timeToIdleSeconds="300" 
       /> 
    <cache name="org.hibernate.cache.StandardQueryCache" 
      maxEntriesLocalHeap="10000" 
      timeToIdleSeconds="300" 
       /> 
</ehcache>
```

**四个 cache 的解读：**

| cache name | maxEntriesLocalHeap | eternal | TTL / TTI | 说明 |
|---|---|---|---|---|
| `defaultCache` | 10000 | false | **TTL=120**（无 TTI） | `<persistence strategy="none"/>`（**不落盘**） |
| `Book` | 10000 | 未设 | **TTI=300** | **实体缓存**（这里 cache name 是**短类名 `Book`**，不是 Ch1 要求的全限定类名） |
| `org.hibernate.cache.UpdateTimestampsCache` | 10000 | 未设 | **TTI=300** | 时间戳缓存 |
| `org.hibernate.cache.StandardQueryCache` | 10000 | 未设 | **TTI=300** | 标准查询缓存 |

> [!warning] **与 Ch1 的三处冲突（全部如实标注，重要）**
> 1. **`UpdateTimestampsCache` 配了过期（TTI=300），违反 Ch1 p12 的硬性要求**。
>    Ch1 原话：*"it is **recommend that the underlying cache not be configured for expiry at all**"* 且 *"cache timeout ... be set to a **higher value than the timeouts of any of the query caches**"*。
>    这里 TTI=300 与查询缓存 TTI=**同为 300** —— **既没有更高，也没有不过期**。按 Ch1 理论，这会带来**陈旧数据风险**。
> 2. **cache name 用短类名 `Book`**，而 Ch1 p11 明确 *"Hibernate bases the names of Domain Object caches on the **fully qualified name** of Domain Objects"*。若 Ch1 正确，则这里应该是书的完整包名（如 `com.xxx.Book`）。**原文不一致。**
> 3. **`defaultCache` 用了 `<persistence strategy="none"/>`**（不落盘），而 Ch1 的 Hibernate 示例一律用 **`localTempSwap`**。这只是风格差异、不算错误，但说明**没有统一推荐值**。
>
> ⇒ 结论：把 Ch9 的这份配置当作**"能跑的起步配置"**，**不要当作最佳实践照抄**；生产请按 Ch1 的规则重新配（尤其时间戳缓存）。

> [!note] 一个合理之处
> 三个具体 cache 都只设了 `timeToIdleSeconds`（**没有 `timeToLiveSeconds`**），且 `maxEntriesLocalHeap` 一致为 10000——说明思路是"**按空闲淘汰**"。对查询缓存来说 TTI 意义有限（主要靠时间戳失效），这里更多是"防止无限堆积"的保险。

#### Using the Springcache Plugin（p49）

> 原文：*"The **Springcache plugin** allows you to easily add the following functionality to your Grails project:"*

| 功能 | 原文 |
|---|---|
| ① **方法缓存** | *"Caching of **Spring bean methods** (typically **Grails service methods**)."* |
| ② **页面片段缓存** | *"Caching of **page fragments** generated by **Grails controllers**."* |
| ③ **缓存刷新（失效）** | *"**Cache flushing** when Spring bean methods or controller actions are invoked."* |

**依赖库：** *"The plugin depends on the **Ehcache and Ehcache-Web** libraries."*

| 依赖 | 作用 |
|---|---|
| **Ehcache** | 方法缓存（Spring bean method caching） |
| **Ehcache-Web** | 页面/片段缓存（呼应 Ch5 GAE 与 Ch6 Tomcat 提到的 **Web Caching Filters**） |

- 资料：Springcache Plugin（Grails 项目的一部分）：`http://grails.org/plugin/springcache`

> [!note] 与 Ch3 的关系
> **Springcache 插件的名字里有 "Spring"，但它是 Grails 生态的独立插件**，不是 Ch3 里那三个 Spring 集成项目之一。它的能力形态对应 Ch3 的注解驱动 + Ehcache-Web 的页面缓存，是 **Ch3 + Ch5/Ch6 web 缓存**的组合。

> [!warning] 三个能力缺一不可
> ①②③必须成对使用：**有缓存（①②）却没有 flushing（③）⇒ 永久性脏数据**。这一点与 Ch4 Rails 的 `caches_action` + `expire_action`、Ch7 JDBC 样例缺失失效逻辑，是**同一个模式的三个不同呈现**。

#### Using Web Sessions with Grails（p49）

> 原文：*"**Clustering is handled by the Terracotta Web Sessions product.** See the article, **"Clustering A Grails App with Terracotta"** ..., for information about how to use **Web Sessions with Grails and Tomcat**."*

| 项 | 内容 |
|---|---|
| 方案 | **Terracotta Web Sessions**（商业产品） |
| 用途 | Grails 应用的 **集群** / session 高可用 |
| 组合 | **Grails + Tomcat** |
| 资料 | 文章 "Clustering A Grails App with Terracotta"：`http://gquick.blogspot.com/2010/03/clustering-grails-app-with-terracotta.html` |

> [!note] 关键理解：这里缓存的是 **Web Session**，不是 L2 cache
> 前两节讲的是 **Hibernate 二级缓存**（实体/查询），本节讲的是 **HTTP session 集群化**——**完全不同的两件事**。二者靠 Terracotta 产品线连接：
> - **Ehcache**（开源）→ 实体/查询缓存
> - **Terracotta Web Sessions**（商业）→ session 复制/集群
>
> 这也呼应 Ch6 Tomcat 里提到的 web session 相关最佳实践。

> [!warning] 链接可靠性
> `grails.org/plugin/springcache` 与 `gquick.blogspot.com/...` 均为 2010 年代资源，今日可能 404 或重定向。**如实标注：原文给出的就是这两个 URL，本笔记不虚构替代地址。**

---

### 10 Using Ehcache with GlassFish（p51）

> [!abstract] 本章主线
> GlassFish 集成，三节：**已测试版本 → 部署样例应用 → 排错**。p51–53。
> 三条排错都很有价值，分别是：**EJB 容器禁止建线程**、**Security Manager 冲突**、**multicast 地址撞车**。

#### Tested Versions of GlassFish（p52）

> *"Ehcache has been tested with and is used in production with **GlassFish V1, V2 and V3**. In particular:"*

| Ehcache 版本 | 对应测试的 GlassFish 版本 |
|---|---|
| **Ehcache 1.4 – 1.7** | **GlassFish 1 和 2** |
| **Ehcache 2.0** | **GlassFish 3** |

> [!note] 核心考点
> - Ehcache 与 GlassFish V1/V2/V3 **都有生产实践**（"used in production"）。
> - 版本矩阵显示 **2.0 对应 GlassFish 3** —— 注意本书主体是 **2.10.4**，远超这里的测试矩阵，**本章这部分是历史遗留内容（如实说明）**。

#### Deploying the Sample Application（p52）

> *"Ehcache comes with a **sample web application** which is used to test the **page caching**. **The page caching is the only area that is sensitive to the Application Server. For Hibernate and general caching, it is only dependent on your Java version.**"*

> [!note] 关键论断（很重要）
> **只有 page caching（页面缓存）与应用服务器相关**；**Hibernate 与通用缓存只依赖你的 Java 版本**。
> ⇒ 也就是说 Ehcache core 在 GlassFish / Tomcat / JBoss 上行为一致，**真正需要按容器适配的是 Servlet Filter 层面的 web 缓存**。这解释了为什么 Ch6 强调 Ehcache 的 caching/gzip filter 集成测试要跑在 Tomcat 5.5/6 上。

**前置条件（四条）：**

| 条件 | 原文 |
|---|---|
| ① | *"An Ehcache core installation"* |
| ② | *"A Glassfish installation"* |
| ③ | *"A **`GLASSFISH_HOME` environment variable defined**."* |
| ④ | *"**`$GLASSFISH_HOME/bin` added to your PATH.**"*

**部署与运行命令（原文 p52，原样保留）：**

```bash
# To package and deploy to domain1: 
ant deploy-default-web-app-glassfish 
# Start domain1: 
asadmin start-domain domain1 
# Stop domain1: 
asadmin stop-domain domain1 
# Overwrite the config with our own which changes the port to 9080: 
ant glassfish-configuration 
# Start domain1: 
asadmin start-domain domain1
```

| 步骤 | 命令 | 说明 |
|---|---|---|
| 1 | `ant deploy-default-web-app-glassfish` | 打包并部署到 **domain1** |
| 2 | `asadmin start-domain domain1` | 启动 domain1 |
| 3 | `asadmin stop-domain domain1` | 停止 domain1 |
| 4 | `ant glassfish-configuration` | **用我们的配置覆盖原配置，把端口改成 9080** |
| 5 | `asadmin start-domain domain1` | 再次启动 domain1 |

> [!warning] 注意第 3–5 步的顺序（反直觉）
> 命令序列是：**启动 → 停止 → 改配置 → 再启动**。
> ⇒ 因为 **`ant glassfish-configuration` 要覆盖 domain.xml**（改端口），而 domain 运行时改配置不生效/不安全，所以先停再改。**别按"改配置→启动"的直觉重排，原文序列是有意的。**

**验证：** 跑 web 包里的 web tests，或浏览器访问 **`http://localhost:9080`**。

- 更多资料：`https://glassfish.java.net/downloads/quickstart/index.html`（原文 URL；**glassfish.java.net 现已关停**，如实标注）

#### Troubleshooting（p52–p53）

##### How to get around the EJB Container restrictions on thread creation（p52）

> [!tip] 本节定位
> 这是本章**最有普遍意义**的一条：**Ehcache 在 EJB 容器里本身就违规**。

> 原文：*"When Ehcache is running in the **EJB Container**, for example for Hibernate caching, **it is in technical breach of the EJB rules**. **Some app servers let you override this restriction.**"*

| 要点 | 说明 |
|---|---|
| **问题本质** | Ehcache 需要自己建线程（DiskStore writer、replication listener、过期线程），而 **EJB 规范禁止应用组件自行创建线程** |
| **性质** | **"technical breach of the EJB rules"（技术性违反 EJB 规则）**——不是 bug，是规范冲突 |
| **缓解** | *"Some app servers let you **override this restriction**."* |
| **GlassFish 的做法** | *"I am not exactly sure how this in done in Glassfish. For a number of reasons **we run Glassfish without the Security Manager**, and we do not have any issues."* |

**具体禁用的 JVM 选项（p52–53，跨页合并）：**

```xml
<jvm-options>-Djava.security.manager</jvm-options>
```

> 原文要求：**"In `domain.xml` ensure that the following is **not included**."** —— 即**不要**在 `domain.xml` 里包含这一行。

> [!warning] 原文用词很诚实（易考的态度题）
> 作者明确说 *"**I am not exactly sure how this in done in Glassfish.**"* —— **官方文档承认不知道标准解法**，只给出了"我们关掉 Security Manager 就没问题"的经验。
> ⇒ 复习时记住两点：① **成因是 EJB 禁自建线程**；② **现实解法是关 Security Manager**（但这会放弃沙箱保护，需评估安全影响）。**如实传达原文的不确定性，不替它补全标准答案。**

##### Ehcache throws an IllegalStateException in Glassfish（p53）

> *"**Ehcache page caching versions below Ehcache 1.3** get an **IllegalStateException** in Glassfish. **This issue was fixed in Ehcache 1.3.**"*

| 项 | 内容 |
|---|---|
| 现象 | GlassFish 里抛 `IllegalStateException` |
| 触发范围 | **page caching（页面缓存）**，且 **Ehcache < 1.3** |
| 修复版本 | **Ehcache 1.3** |
| 影响面 | 只影响 web 页面缓存（呼应上节"只有 page caching 与应用服务器相关"） |

> [!note] 与本章无关但值得连记
> 本指南主体版本是 **2.10.4**，远高于 1.3 ⇒ **这条历史遗留问题早已修复**。保留它是因为它佐证了"**web 层才是容器敏感区**"这个论断。

##### PayloadUtil reports Could not ungzip. Heartbeat will not be working. Not in GZIP format（p53）

**异常信息：**

```
Could not ungzip. Heartbeat will not be working. Not in GZIP format
```

**原文解释：**
> *"This exception is thrown when using Ehcache with my Glassfish cluster, but **Ehcache and Glassfish clustering have nothing to do with each other**. The error is caused because **Ehcache has received a multicast message from the Glassfish cluster**. **Ensure that Ehcache clustering has its own unique multicast address (different from Glassfish).**"*

| 项 | 内容 |
|---|---|
| 现象 | `PayloadUtil` 报 `Could not ungzip ... Not in GZIP format`，心跳（heartbeat）不工作 |
| 场景 | Ehcache **与 GlassFish 集群同时存在**时 |
| 根因 | **Ehcache 收到了 GlassFish 集群发出的 multicast 消息**（误把它当自己的集群消息去解 gzip） |
| 关键澄清 | *"Ehcache and Glassfish clustering **have nothing to do with each other**"* —— 两套完全独立的集群机制 |
| 解法 | **给 Ehcache 集群配一个专属的、唯一的 multicast 地址（不能与 GlassFish 相同）** |

> [!warning] 核心考点：multicast 地址冲突
> 这是典型的**组播地址撞车**问题：两台不同系统在同一个 multicast group + port 上收发包，互相收到对方的数据，解压失败。
> 排查口诀：**看到 "Could not ungzip / Not in GZIP format" + 心跳失效 ⇒ 查 multicast 地址/端口是否被别的系统（不一定是 GlassFish）占用。**
> 同理适用于任何用 JGroups 或 RMI multicast 的 Ehcache 集群。

> [!info] 建议复习：三类容器问题归类（原文无图）
> | 类别 | 章节 | 具体表现 |
> |---|---|---|
> | **类加载 / 路径** | Ch6 Tomcat | redeploy 后无法重新加入集群、class-loader 内存泄漏、`no protocol: Files/Apache`（安装路径含空格） |
> | **规范冲突** | Ch10 GlassFish | EJB 禁自建线程 ⇒ Security Manager |
> | **网络/组播** | Ch6/Ch10 | 多 Host 复制失效、multicast 撞车 |
>
> 核心结论：**容器集成的坑几乎不落在 Ehcache API 本身，而落在「类加载器 / 容器规范限制 / 网络地址」这三层。**

---

### 11 Using Ehcache with JSR107（p55）

> [!abstract] 本章主线
> 全书最短的一章（**正文只有一句话 + 一个链接**，p55–56）。
> 原文（p56）全文：*"Information on Ehcache support of JSR107 is available on github at **`https://github.com/jsr107/ehcache-jcache`**."*

#### About Ehcache Support for JSR107（p56）

| 项 | 内容 |
|---|---|
| 原文全文 | "Information on Ehcache support of JSR107 is available on github at ..." |
| 资料地址 | **`https://github.com/jsr107/ehcache-jcache`** |
| 补充说明 | **原文没有提供任何 API 示例、版本对应关系或配置说明** |

> [!warning] 原文内容缺失（如实标注）
> 本章**除了一个 URL 之外没有任何技术内容**。官方把全部细节外置到 GitHub 仓库。
> ⇒ 下面 **JSR107 / **JCache** 要点**标记为**【补充】**，用于满足"覆盖 JSR-107/JCache"的复习要求，**不是本语料的内容**。请勿把它当作原文知识记忆。

##### 【补充】JSR107 / JCache 核心要点（为复习 JCache 而整理）

> [!note] JSR107 是什么
> **JSR-107 = JCache**，Java 临时缓存 **标准 API**（JSR = Java Specification Request）。**最终随 Java EE 7 / JDK 8 时代发布**（`javax.cache`，包 `javax.cache.*`）。
> 定位：**像 JDBC / JNDI 那样给缓存一个厂商中立的编程模型** —— 写 `javax.cache.Cache`，底下可换 Ehcache / Hazelcast / Caffeine / Infinispan。

**与前面各章的关系（重要横向对比）：**

| 抽象层 | 章节 | 归属 | 包名 | 特点 |
|---|---|---|---|---|
| **JSR107 / JCache** | Ch11 | **Java 标准** | `javax.cache.*` | 厂商中立、标准 SPI |
| **Spring Cache 抽象** | Ch3 | Spring | `org.springframework.cache.*` | 注解驱动、AOP |
| **Hibernate L2 SPI** | Ch1 | Hibernate | `org.hibernate.cache.*` | ORM 专用、带并发策略 |
| **OpenJPA DataCache** | Ch8 | OpenJPA | `openjpa.*` 属性 | ORM 专用 |
| **JRuby / Rails API** | Ch4 | Ruby 层 | `Ehcache::*` | 脚本语言封装 |
| **手写 cache-aside** | Ch7 | 无 | `net.sf.ehcache.*` | 直接依赖实现 |

> [!note] 分层理解（关键）
> **JCache 与 Spring Cache 抽象不是同一层的东西**：
> - **JCache** 是 **API 层**（你直接 `cache.get(k)` / `cache.put(k,v)`）。
> - **Spring Cache** 是 **AOP 拦截层**（用注解把方法调用变成 cache 操作），它**可以**用 JCache 作为底层 provider。
> ⇒ 二者**可组合**：Spring 4.1+ 支持 `JCacheCacheManager`，用 `@Cacheable` 但底下跑 JCache 实现。

**JCache 五大核心接口（速记 CRPCM）：**

| 接口 | 角色 | 说明 |
|---|---|---|
| **`CachingProvider`** | 顶层入口 | 通过 `Caching.getCachingProvider()` 获取；负责创建/管理 `CacheManager` |
| **`CacheManager`** | 缓存容器 | `getCache(name, K.class, V.class)` / `createCache(...)` |
| **`Cache<K, V>`** | 单个缓存 | `get` / `put` / `remove` / `containsKey` / `invoke` / `iterator` / `clear` |
| **`Cache.Entry<K,V>`** | 条目 | 类似 Ehcache 的 `Element` / Map 的 Entry |
| **`CacheLoader` / `CacheWriter`** | read-through / write-through | 类似 Ehcache 同名扩展点（Ch5 GAE 用过 CacheLoader） |

**标准引导代码（Bootstrap）示例：**

```java
// 1. 拿到 CachingProvider（classpath 上有 provider 实现即可）
CachingProvider provider = Caching.getCachingProvider();

// 2. 拿到 / 创建 CacheManager
CacheManager cacheManager = provider.getCacheManager();

// 3. 配置并创建 cache
MutableConfiguration<String, Integer> config =
        new MutableConfiguration<String, Integer>()
            .setTypes(String.class, Integer.class)
            .setStoreByValue(false)
            .setStatisticsEnabled(true)
            .setExpiryPolicyFactory(
                 CreatedExpiryPolicy.factoryOf(Duration.FIVE_MINUTES));

Cache<String, Integer> cache = cacheManager.createCache("myCache", config);

// 4. 用
cache.put("answer", 42);
Integer v = cache.get("answer");   // 42
cache.remove("answer");
cache.getAndPut("x", 1);           // 原子操作，返回旧值
```

> [!warning] JCache 与 Ehcache 术语对照（极易混）
> | JCache（`javax.cache`） | Ehcache 2.x（`net.sf.ehcache`） |
> |---|---|
> | `Cache.put(key, value)` | `Cache.put(new Element(key, value))` |
> | `Cache.get(key)` → **V** | `Cache.get(key)` → **`Element`**（要 `.getValue()`） |
> | `Cache.invoke(key, EntryProcessor)` | 无直接对应（需自定义） |
> | `ExpiryPolicy`（Created/Modified/Accessed/Touched） | `timeToLiveSeconds` / `timeToIdleSeconds` / `eternal` |
> | `storeByValue` | off-heap / disk store 要求 Serializable（Ch4/Ch5 同构） |
> | `CacheLoader` / `CacheWriter` | `CacheLoader` / `CacheWriter` + `getWithLoader()`（Ch5 用过） |
> | `CacheManager.getCache(name)` | `CacheManager.getCache(name)` / `getEhcache(name)`（Ch7 用过） |

**四种标准过期策略（ExpiryPolicy）：**

| 策略 | 触发 | 等价 Ehcache 概念 |
|---|---|---|
| `CreatedExpiryPolicy` | 从**创建**起算固定时长后过期 | `timeToLiveSeconds`（TTL） |
| `ModifiedExpiryPolicy` | 每次**修改**后重置倒计时 | TTL 的"写刷新"版 |
| `AccessedExpiryPolicy` | 每次**读访问**后重置倒计时 | `timeToIdleSeconds`（TTI） |
| `TouchedExpiryPolicy` | **读写任一**操作后重置 | TTI 的"读写皆算"版 |
| `EternalExpiryPolicy` | 永不过期 | `eternal="true"` |

> [!note] 引出的一致性思考
> JCache 的 expiry 与 Ehcache 的 TTI/TTL 完全同构（Ch1 用 TTI 300 / TTL 600，Ch4 p25 的 tti/ttl 别名，Ch5 用 LRU/LFU 配合 120/300/600）。
> ⇒ **概念是通用的，包名不同**。复习时可以只记一套模型 + 一张对照表。

**五个 JCache 集成了Ehcache 要注意的点（实践层）：**

| 点 | 说明 |
|---|---|
| **① provider jar** | Ehcache 3.x 原生支持 JCache（`ehcache` artifact）；Ehcache **2.x 时代用 `ehcache-jcache` 模块**（本章 GitHub 链接即此，属 2.x 时代的独立 bridge） |
| **② stdout 之外的 SPI** | 用 `javax.cache.spi.CachingProvider` 的 `META-INF/services` 发现机制；classpath 上有多个实现会冲突 |
| **③ 与 Spring 组合** | 用 `JCacheCacheManager` + `JCacheManagerFactoryBean`（Spring 4.1+） |
| **④ 注解也有同名问题** | **`javax.cache.annotation.@CacheResult` / `@CachePut` / `@CacheRemove` / `@CacheRemoveAll`** —— 又是一套与 Spring `@Cacheable/@CachePut/@CacheEvict` **名字相近且语义相似**的注解，**极易选错 import** |
| **⑤ 缓存名冲突** | JCache 与 Ehcache 的 cache 名共用命名空间；与 Hibernate region 名混用时小心重叠 |

> [!warning] 全书第 4 套"同名缓存注解"（终极陷阱）
> | 来源 | 注解 | 缓存名属性 |
> |---|---|---|
> | Spring 3.1+ | `@Cacheable` | `value` |
> | ehcache-spring-annotations（Ch3） | `@Cacheable` | `cacheName` |
> | Ehcache Annotations for Spring（Ch3） | `@Cacheable` | `name`（方法名） |
> | Hibernate（Ch1） | `@Cache` | `usage`（并发策略） |
> | **JCache（Ch11）** | **`@CacheResult`** | `cacheName` |
> | **JCache（Ch11）** | **`@CachePut`** | `cacheName`（**与 Spring `@CachePut` 同名！**） |
>
> ⇒ 记住：**`@CachePut` 在 Spring 与 JCache 里都存在且语义接近**；**`@Cacheable` 只在 Spring 系（含两个第三方项目）里存在，Hibernate 是 `@Cache`，JCache 是 `@CacheResult`**。写代码第一件事：**看 import**。

> [!question] 自测（第 11 章）
> Q1：本章原文给了什么？
> A：只有一句话 —— "JSR107 支持的信息在 github：`https://github.com/jsr107/ehcache-jcache`"。无任何 API/配置细节。
> Q2：JCache 与 Spring Cache 抽象的区别？
> A：JCache 是**标准 API 层**（直接 get/put），Spring Cache 是 **AOP 拦截层**（注解驱动）。二者可组合（Spring 用 JCache 作 provider）。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 本指南适用于哪些版本？文档 ID 是什么？**（答案：Ehcache 2.10.4 及以后所有发布版；`EHC-INT-2104-20170419`）**
> 2. Hibernate 4.x 搭配 Ehcache ≥2.7.5 要做什么？为什么必须自己 rebuild？**（答：应用 HHH-8732 的源码补丁 PR 643；因为它是 CODE PATCH，需打进 Hibernate 源码后重建 artifacts）**
> 3. Ehcache core 与 hibernate-ehcache 的 Maven 坐标分别是什么？选版本时为什么要参考 kit？**（答：`net.sf.ehcache:ehcache-core`；`org.hibernate:hibernate-ehcache`；仓库 terracotta-releases；kit 内含官方验证过的兼容版本组合，且某些 hibernate-ehcache 的 POM 会钉死特定 Ehcache 版本）**
> 4. Hibernate 3.3+ 与 4.x 的 region factory 类名分别是？Singleton 与非 Singleton 的差别？**（答：`net.sf.ehcache.hibernate.EhCacheRegionFactory` vs `org.hibernate.cache.ehcache.EhCacheRegionFactory`；前者每实例新建 CacheManager，后者复用单例）**
> 5. 开启二级缓存与查询缓存的两个属性名？Hibernate 默认值是什么？**（答：`hibernate.cache.use_second_level_cache` / `use_query_cache`；默认 **false**）**
> 6. 三种缓存策略（read-only / nonstrict-read-write / read-write）的定义与隔离语义？transactional 为什么在"定义节"缺失却在 FAQ 里出现？**（答：见 Ch1 对比表；原文 p10 定义节只列 3 个，**p15 FAQ 才承认 transactional** —— 定义为不完整，非矛盾）**
> 7. `read-write` 用什么机制维持读已提交？为什么 repeatable read 在并发写下会失效？**（答：soft lock + 两阶段提交期间穿透到数据库；并发写会让同一事务第二次读看到新值）**
> 8. Hibernate 缓存命名四规则（实体 / 集合 / 查询 / 时间戳）？**（答：实体=全限定类名；集合=全限定类名+"."+字段名；`org.hibernate.cache.StandardQueryCache`；`org.hibernate.cache.UpdateTimestampsCache`）**
> 9. `UpdateTimestampsCache` 为什么必须 `eternal="true"`？配了 TTL 会怎样？**（答：它记录表最近更新时间戳用于惰性失效；若先于查询缓存过期 ⇒ 丢失更新记录 ⇒ 查询缓存返回陈旧数据）**
> 10. `Session.load` / `Session.find` / `Session.iterate` 三者在"是否读缓存主对象""是否填充缓存"上分别怎样？适用时机？**（答：load 总读；find 不读主对象但会填充、命中率低时用；iterate 总读主对象+关联对象、命中率高时用）**
> 11. `net.sf.ehcache.hibernate.EhCacheProvider` 与 `EhCacheRegionFactory` 的关系？新 SPI 为什么更快？**（答：前者是旧 3.2 SPI 的兼容类，**已 deprecated**；新 SPI 把重量级同步从框架层移走，线程安全交由实现者 ⇒ 无额外同步开销）**
> 12. Terracotta 2009 年那个 `TerracottaHibernateCacheProvider` 的结局？新方案是否还需要 Java Agent？**（答：被新 `EhCacheRegionFactory` 取代且后者是其**超集**；**不再需要 Java Agent**）**
> 13. 应用自己的 CacheManager 与 Hibernate 的能共享吗？为什么？**（答：XML 资源文件可共用，但 CacheManager 实例**建议分开**；生命周期不同 + ARC 设置不同）**
> 14. 日志 "An item was expired by the cache while it was locked." 的含义、是否有害、根因、解法参数？**（答：soft-locked 元素在两阶段提交期间被概率式淘汰器淘汰；**non-fatal**，仅 DB 负载略升；`-Dnet.sf.ehcache.use.classic.lru=true` 启用确定性淘汰器）**
> 15. Spring 3.1 的 `@Cacheable` 的 key 怎么生成？为什么 `findManual(isbn, true/false)` 会命中同一份？**（答：SpEL `#isbn.id`；因为 key 只取 isbn.id，**`checkWarehouse` 不参与 key**）**
> 16. `condition` 与 `unless` 三点区别（时机 / 能否引用 `#result` / 语义方向）？**（答：condition 调用前、不可引用 #result、true=启用；unless 调用后、可引用 #result、true=否决写入）**
> 17. `@CacheEvict` 的 `beforeInvocation` 默认是什么？方法抛异常时缓存已清了吗？**（答：默认 false ⇒ 方法**成功执行后才**清除 ⇒ 失败时缓存未被破坏）**
> 18. 三个同名 `@Cacheable` 各自的缓存名属性是什么？JCache 里对应叫什么？**（答：`value` / `cacheName` / `name`(方法名)；JCache 是 `@CacheResult`）**
> 19. `@TriggersRemove` 与 `@CacheEvict` 的属性映射（`when` ↔ `beforeInvocation`、`removeAll` ↔ `allEntries`）？**（答：AFTER_METHOD_INVOCATION ↔ beforeInvocation=false；BEFORE ↔ true；removeAll ↔ allEntries）**
> 20. `EhCacheCacheManager` 的两层 CacheManager 是什么关系？`cacheManagerName` 与 `cacheManager` 属性能否同时配？**（答：Spring CacheManager 包装一个 `net.sf.ehcache.CacheManager`；**两者互斥**）**
> 21. JRuby 里 `manager.cache` 与 `manager.cache("name")` 的语义差别？`cache.get` 与 `cache[]` 的返回值差别？**（答：无参=用 defaultCache 建/取默认；有参=按名取。`get` 返回 Element（需 `.value`），`[]` 直接返回值）**
> 22. JRuby put/write 支持哪些 per-element 属性？TTI/TTL 的别名各有哪些？**（答：`unlessExist`/`ifAbsent`、`elementEvictionData`、`eternal`、`timeToIdle`/`tti`、`timeToLive`/`ttl`/`expiresIn`、`version`）**
> 23. GAE 上 Ehcache 的三条硬限制与两个不可用特性？可用替代方案是什么？**（答：限制 network/thread/filesystem；**DiskStore 与 replication 不可用**；用 memcacheg + CacheEventListener + CacheLoader 绕过）**
> 24. GAE 的 ehcache.xml 里必须注释掉/省略哪些元素与属性？最低兼容版本是？**（答：`<diskStore>`、两个 peer factory；每 cache 省略 `overFlowToDisk`/`diskPersistent`、**persistence strategy=none**、无 replicator/无 bootstrapCacheLoaderFactory/无 Terracotta；**≥2.3**）**
> 25. `java.lang.NoClassDefFoundError: java.rmi.server.UID is a restricted class` 说明什么？**（答：Ehcache **<1.6**；与"GAE 兼容门槛 ≥2.3"是两条不同的线）**
> 26. Tomcat 上四个坑与其解法？为什么前三个的解法都指向"移出 WAR"？**（答：见 Ch6；共同根因是 **webapp classloader 生命周期短于 JVM 级 RMI/线程资源**）**
> 27. `MalformedURLException: no protocol: Files/Apache` 的成因与解法？**（答：Tomcat 安装路径含空格，RMI 把 codebase 当 URL 解析时断成两截；**去掉路径空格**）**
> 28. `net.sf.ehcache.distribution` 日志要调到哪个级别才能看到集群 peer 查找失败？看到什么异常？**（答：**FINE**；`error unmarshalling return` → `java.io.EOFException`）**
> 29. JDBC dao 层 cache-aside 的三步样例？为什么只在 `value != null` 时回填？**（答：先 `cache.get(id)`；miss 查库；非空才 `cache.put`；**避免把"不存在"伪装成命中**）**
> 30. 该样例遗漏了哪些缓存治理能力？**（答：写路径失效、击穿防护（sync/锁）、雪崩防护、集合查询缓存）**
> 31. OpenJPA 五个 `persistence.xml` 属性分别做什么？`sjvm` 是什么含义？**（答：`openjpa.Log=SQL=TRACE`、`QueryCache=ehcache`、`DataCache=true`、`RemoteCommitProvider=sjvm`、`DataCacheManager=ehcache`；sjvm=**single JVM**，无集群级失效）**
> 32. ehcache.xml 找不到时 Ehcache 会怎样？为什么叫"静默"回落？**（答：使用内置 **`ehcache-failsafe.xml`**；**不报错**，只表现为配置失效/性能无提升）**
> 33. Grails 的 ehcache.xml 里 `UpdateTimestampsCache` 配了 TTI=300，这符合 Ch1 的规则吗？**（答：**不符合**；Ch1 要求不过期或至少高于所有查询缓存超时，这里与查询缓存同为 300 ⇒ 陈旧数据风险）**
> 34. GlassFish 上 Ehcache 为什么算"技术性违反 EJB 规则"？官方给的解法与其诚实程度？**（答：**EJB 禁自建线程**而 Ehcache 需要；官方说"不确定 GlassFish 标准做法"，经验解是**关掉 Security Manager**（不配 `-Djava.security.manager`））**
> 35. `Could not ungzip. Not in GZIP format` + 心跳失效的根因与解法？**（答：**Ehcache 误收 GlassFish 集群的 multicast 消息**；给 Ehcache 集群配**独立唯一的 multicast 地址**）**
> 36. JCache 与 Spring Cache 抽象的分层区别？能否组合？**（答：JCache 是**标准 API 层**，Spring Cache 是 **AOP 层**；可组合，用 Spring 的 `JCacheCacheManager`）**

---

## 相关笔记

- **Ehcache**
- **Spring Cache**
- **二级缓存**
- **查询缓存**
- **JCache**
- **缓存策略**
- **缓存一致性**
- **Hibernate**
- **OpenJPA**
- **Grails**
- **Tomcat**
- **集群**
- **JMX**
- **GC**
- **Terracotta**
- [[序列化]]

---

> [!tip] 复习路径建议（最后一次）
> 1. **先拿下 Ch1 + Ch3**：这是日常真正会用到的（Hibernate L2 / Spring Cache）。要求能**默写出** region factory 类名、四策略定义、UpdateTimestampsCache 的 eternal 约束、`@Cacheable` 的 condition/unless 差别。
> 2. **然后横向串 Ch7 / Ch8 / Ch9**：这三章都是"**在 DAO / ORM 层加缓存**"的变体，核心模式相同（找 key → 查缓存 → miss 查库 → 回填 → 写路径失效），只有配置载体不同。
> 3. **最后看 Ch6 / Ch10**：容器层的坑（classloader / EJB 规则 / 组播地址），这类问题**不在代码里**，排查时容易想偏。
> 4. **Ch2 / Ch4 / Ch5 / Ch11 作为概念补充**：分别演示了"脚本语言直调"、"plugin provider 替换"、"受限环境的存储替换"、"标准 API 抽象"四种集成形态。
