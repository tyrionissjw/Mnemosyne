---
title: "Spring 揭秘"
source: "Spring 揭秘_new .pdf"
author: "王福强"
tags:
  - 后端开发
  - Spring
  - Java
  - IoC
  - AOP
  - 复习笔记
date: 2026-09-24
type: review-note
pages: 665
status: 精读完成
rating: 核心必复习
source_chars: 1074340
---

# Spring 揭秘

> [!abstract] 全局主线（合上书后应该还记得的那条线）
> 整本书回答一个问题：**为什么需要 Spring，以及 Spring 是怎么做到的**。
> 1. **起因**：**EJB** 的笨重编程模型把「分布式」强加给根本不需要分布式的中小型应用 → 测试难、绑定应用服务器、性能损耗不可接受。
> 2. **药方**：回到 **POJO**，用 **IoC容器** 把「依赖的获取」翻转成「依赖的注入」，用 **AOP** 把横切关注点（日志/安全/事务/缓存）从业务代码里剥离。
> 3. **IoC 主线**：`IoC 概念（第2章）→ IoC Service Provider 职责（第3章）→ [[BeanFactory]]（第4章）→ [[ApplicationContext]]（第5章）→ 注解时代（第6章）`。核心是「**注册 + 绑定 + 延迟/即时实例化**」三件事，以及 `bean` 从 `BeanDefinition` 到成品对象的**完整生命周期**。
> 4. **AOP 主线**：`AOP 概念与 Java 实现机制（第7章）→ Spring AOP 实现机制=代理（第8章）→ Spring AOP 一世（编程式 ProxyFactory，第9章）→ Spring AOP 二世（@AspectJ / Schema，第10章）→ 案例（第11章）`。核心是 `Joinpoint / Pointcut / Advice / Advisor / Aspect / Weaving` 六元组 + **JDK 动态代理 vs CGLIB 字节码增强**。
> 5. **数据访问主线**：统一异常层次体系（**DataAccessException**，第13章）→ `JdbcTemplate` 模板方法 + Callback（第14章）→ 各种 ORM 集成（第15章）→ 多数据源（第16章）。核心是「**模板方法模式固化不变流程，Callback 封装可变逻辑**」。
> 6. **事务主线**：事务 ACID 与家族成员（第17章）→ Java 局部/分布式事务（第18章）→ Spring 事务抽象三件套 `[[TransactionDefinition]] / [[TransactionStatus]] / [[PlatformTransactionManager]]`（第19章）→ 编程式 vs 声明式（第20章）。核心是「**事务管理与数据访问解耦，靠 **ThreadLocal** 绑定资源到线程**」。
> 7. **Web 主线**：从 Servlet → JSP → MVC（第22章）→ `DispatcherServlet` 与 `HandlerMapping / HandlerAdapter / ViewResolver / HandlerExceptionResolver`（第24、25章）→ 基于注解的 Controller（第26章）。
> 8. **J2EE 服务集成**：JNDI（第28章）、JMS（第29章）、E-mail（第30章）、任务调度与线程池（第31章）、远程方案 Remoting（第33章）。
>
> 一句话收尾：**Spring 的价值不在"多一个框架"，而在于它把"面向接口编程 + 模板方法 + 代理 + 策略 + 观察者"这些模式，落地成了可复用的基础设施。**

> [!tip] 怎么用这份笔记复习
> - 第 4 章（BeanFactory）与第 19/20 章（事务）、第 24/25 章（Spring MVC）是三个最密集的考点区，优先复习。
> - 每章都有 `[!question]` 自测，能答出来才算过关；答不出就回到对应页码看原书图表。
> - 本书基于 **Spring 2.5 / 3.0 展望** 时代（2009 年前后），与今天 Spring 5/6、Spring Boot 的差异见各处 `[!warning]`。

---

## 目录概览

| 部分 | 章 | 主题 | 起页 |
|---|---|---|---|
| 第一部分 掀起Spring的盖头来 | 第1章 | Spring 框架的由来 | p2 |
| 第二部分 Spring 的 IoC 容器 | 第2章 | IoC 的基本概念 | p10 |
| | 第3章 | 掌管大局的 IoC Service Provider | p18 |
| | 第4章 | Spring 的 IoC 容器之 BeanFactory | p22 |
| | 第5章 | Spring IoC 容器 ApplicationContext | p86 |
| | 第6章 | Spring IoC 容器之扩展篇 | p111 |
| 第三部分 Spring AOP 框架 | 第7章 | 一起来看 AOP | p122 |
| | 第8章 | Spring AOP 概述及其实现机制 | p135 |
| | 第9章 | Spring AOP 一世 | p143 |
| | 第10章 | Spring AOP 二世 | p198 |
| | 第11章 | AOP 应用案例 | p237 |
| | 第12章 | Spring AOP 之扩展篇 | p241 |
| 第四部分 使用Spring访问数据 | 第13章 | 统一的数据访问异常层次体系 | p249 |
| | 第14章 | JDBC API 的最佳实践 | p258 |
| | 第15章 | Spring 对各种 ORM 的集成 | p317 |
| | 第16章 | Spring 数据访问之扩展篇 | p345 |
| 第五部分 事务管理 | 第17章 | 有关事务的楔子 | p358 |
| | 第18章 | 群雄逐鹿下的 Java 事务管理 | p363 |
| | 第19章 | Spring 事务王国的架构 | p370 |
| | 第20章 | 使用 Spring 进行事务管理 | p393 |
| | 第21章 | Spring 事务管理之扩展篇 | p414 |
| 第六部分 Spring 的 Web MVC 框架 | 第22章 | 迈向 Spring MVC 的旅程 | p430 |
| | 第23章 | Spring MVC 初体验 | p441 |
| | 第24章 | 近距离接触 Spring MVC 主要角色 | p460 |
| | 第25章 | 认识更多 Spring MVC 家族成员 | p524 |
| | 第26章 | Spring MVC 中基于注解的 Controller | p557 |
| | 第27章 | Spring MVC 之扩展篇 | p577 |
| 第七部分 Spring 框架对 J2EE 服务的集成和支持 | 第28章 | Spring 框架内的 JNDI 支持 | p584 |
| | 第29章 | Spring 框架对 JMS 的集成 | p589 |
| | 第30章 | 使用 Spring 发送 E-mail | p610 |
| | 第31章 | Spring 中的任务调度和线程池支持 | p623 |
| | 第32章 | Spring 框架对 J2EE 服务的集成之扩展篇 | p640 |
| | 第33章 | Spring 远程方案 | p643 |

---

> [!info] 页码说明
> 正文页眉页码由语料的 PDF 页码换算（印刷页 = PDF 页 − 9），与书前目录的印刷页码存在 1～2 页偏差，属扫描抽取误差。定位以章节号为准。

---

## 第一部分 掀起Spring的盖头来

> [!abstract] 本部分主线
> 回答「**为什么会有 Spring**」：**EJB** 是分布式场景下的"重装骑兵"，被滥用到了根本不需要分布式的中小型应用上；Spring 以 **POJO** + **IoC容器** + **AOP** 提供"轻骑兵"方案。

### 第1章 Spring框架的由来（p2）

> [!tip] 本章定位
> 概念性章节，考点集中在「EJB 的三宗罪」「Spring 的模块骨架（生命之树）」「Spring 家族成员」三块。

#### 1.1 Spring之崛起（p2）

**核心事实**

| 项 | 内容 |
|---|---|
| Spring 诞生 | 2003 年 |
| 思想源头 | Rod Johnson 的著作 *One-On-One J2EE Development and Design* 中阐述的理念与原型 |
| 初衷 | 简化 Java EE 企业级应用开发，替代 EJB 时代的重量级开发 |
| 本书讨论的 EJB | 主要指 **EJB 1.x / 2.x**；EJB 3 已受 Spring 影响转向 POJO 轻量级方案 |

> [!note] EJB 被"革命"的两个根本原因（原书归纳）
> 1. **场景错配**：分布式架构只对"对安全性、可扩展性要求更高的大型企业级应用"划算；对这些应用，分布式带来的性能损失**可以容忍**。而**大多数**基于 J2EE 的中小应用，性能损失**完全不可接受**，反而增加开发/维护难度甚至导致项目失败。
> 2. **最佳实践未达标**：EJB 规范自称是 J2EE 企业级服务的最佳实践，实际未达预期——**Entity Bean（实体 Bean）被证明是失败的实践**。

**书中用"重装骑兵"类比 EJB 的三个致命弱点 → 对应 EJB 的真实问题**

| 重装骑兵 | EJB 对应问题 |
|---|---|
| 代价高昂（装备费可武装一小队轻步兵） | 必须引入带 **EJB Container 的应用服务器**（WebLogic / WebSphere），**授权费用高昂**；JBoss 虽开源，商业项目出于质量与售后仍选商业产品 |
| 列装/部署迟缓、机动性差 | **部署与测试困难**：复杂的类加载机制、复杂的部署描述符、过长的开发部署周期 |
| 只在合适地形才能冲锋 | **只有在分布式场景才能发挥最大益处**；不分场景滥用 → 交付缓慢或性能极差 |

> [!warning] 易错点：Spring 不是"取代" EJB
> 原书明确：**没有任何一种解决方案是普遍适用的**。「Spring 并不是要替代 EJB，而是给出 EJB 之外的另一种方案」，二者可以互补。若某场景 EJB 仍是最合适的，就该用它。
> 同样地，**Spring 自身也应考虑适用场景**。

#### 1.2 Spring框架概述（p3）

> [!note] Spring 的本质一句话
> **「为 POJO 提供各种服务，以简化基于 POJO 的 Java 应用程序开发」**——从 1.x 到 2.0 再到 2.5，本质始终未变。
> 类比：POJO = 地球；Spring 框架 = 包裹地球的大气层（提供生存/开发环境）。

> [!info] 建议复习原书图表：第 3 页 - 图 1-1（Spring 生命之树）
> 核心结论：**整个框架构建在 Core 核心模块之上**，上层模块依赖下层模块；近乎同一水平线的模块之间又相互独立——这就是"相互独立却又相互依赖"的含义。抓住这棵树就抓住了 Spring 的学习主线。

**Spring 生命之树（自底向上）**

| 层次 | 模块 | 提供的服务 | 本书对应章节 |
|---|---|---|---|
| 根基 | **Core 核心模块** | **IoC容器**（依赖注入方式管理对象依赖）+ 框架内部工具类（如 Spring 基础 IO 工具类） | 第 2–6 章 |
| 左干 | **AOP 模块** | 轻便但强大的 **AOP** 框架，**符合 AOP Alliance 规范、采用 Proxy 模式构建**，与 IoC 容器结合 | 第 7–12 章 |
| 再上 | **数据访问 + 事务管理** | JDBC 最佳实践；对 Hibernate / iBATIS / TopLink / JPA 形式统一的集成；**事务管理抽象层直接构建在 Spring AOP 之上**，提供编程式与声明式事务 | 第 13–21 章 |
| 再上 | **Java EE 服务集成** | JNDI、JMS、JavaMail 等；**Remoting 框架**用于远程访问/公开服务 | 第 28–33 章 |
| 分支 | **Web 模块** | 自有的 **Spring MVC**（角色职责分明），另有 Portlet MVC；不排斥 Struts / WebWork / JSF，提供集成；对多种 View 技术提供支持 | 第 22–27 章 |

> [!warning] 易错点：不要把 Spring 等同于 IoC 容器
> 原书注意项：**不要只将 Spring 看作一个 IoC 容器，也不要只将 Spring 与 AOP 挂钩**。它更是"简化任何 Java 应用的开发框架"，理论上可用于 J2SE / J2EE / J2ME 三个平台。

#### 1.3 Spring大观园（p5）

Spring 家族成员（**全部以 Apache License Version 2.0 发布**，合称 Spring Projects）：

| 成员 | 定位/关键事实 |
|---|---|
| **Spring Web Flow (SWF)** | 构建于 Spring Web MVC 之上，简化**复杂用户交互逻辑**的 Web 应用；让 Ajax 和 JSF 享受一等公民待遇 |
| **Spring Web Services** | 采用**契约优先（Contract-First）**、创建**文档驱动（Document-driven）** Web 服务 |
| **Spring Security** | 由 **Acegi Security** 发展而来；2.0 新增简化配置、RESTful 请求安全认证等 |
| **Spring Dynamic Modules (Spring-DM)** | Spring + **OSGi**；**SpringSource Application Platform 应用服务器就构建在 Spring-DM 之上** |
| **Spring Batch** | 轻量级批处理框架，由 SpringSource 与**埃森哲（Accenture）**合力打造 |
| **Spring Integration** | 企业集成（Enterprise Integration）方案，支持 *Enterprise Integration Patterns* 中的模式 |
| **Spring LDAP** | 由最初的 `LdapTemplate` 演化，**传承模板方法模式** |
| **Spring IDE** | Eclipse 插件，改善 Spring 应用开发体验 |
| **Spring Modules** | 把可选工具/附加类库**剥离出核心框架**统一管理（ANT、OSWorkflow、Apache OJB、低版本 iBATIS 等），避免核心框架臃肿 |
| **Spring JavaConfig** | 在 Spring 2.5 正式提供注解注入**之前**提出的基于注解的 DI 方案 |
| **Spring Rich Client** | 面向 **Swing** 的 GUI 开发框架（类比 Eclipse RCP 之于 SWT/JFace） |
| **Spring .NET** | SpringSource 为 .NET 平台打造的开源框架 |
| **Spring BeanDoc** | 根据配置文件信息**生成文档与图表**，直观呈现应用整体结构 |

> [!note] Spring Projects vs Spring Portfolio
> - **Spring Projects**：开源组合，靠社区推动，**没有任何主体/个人能保证反馈与支持及时有效**。
> - **Spring Portfolio**：SpringSource（原 **Interface21**）在 Spring Projects 之上提供的产品组合，提供**咨询、培训和支持服务**。成员：Spring Framework、Spring Security(Acegi)、Spring Web Flow、Spring Web Services、Spring-DM、Spring Batch、**Pitchfork**、**AspectJ**、Spring IDE、Spring .NET、Spring LDAP、Spring Rich Client、Spring Integration。
> - SpringSource 还吸纳了 Apache HTTPD / Tomcat / ActiveMQ 的主要开发人员。
> - `Portfolio` 原义为**证券投资组合**，此处指多个 Spring 家族相关产品的组合。

#### 1.4 小结（p8）

- 先介绍 Spring 崛起的**背景**，再从**总体**上了解 Spring 框架的构成，最后俯瞰整个 Spring 开发平台（Spring Projects + Spring Portfolio）。
- 引 Donald J. Trump：*"Before the dream lifts you into the clouds, make sure look hard at the facts on the ground."*（中文大意：**在被梦想搞得飘飘然之前，最好先让自己脚踏实地**）——所有家族成员都构建于 Spring 框架之上，**先掌握根基**。

---

## 第二部分 Spring 的 IoC 容器

> [!abstract] 本部分主线（第 2–6 章）
> `IoC 是什么（2）→ 谁来干这活（3）→ BeanFactory 怎么用（4）→ ApplicationContext 多了什么（5）→ 注解时代（6）`。
> 记忆锚点：**BeanFactory 是"汽车生产厂"，你送零件进去，从生产线终点取成品车。**

### 第2章 IoC的基本概念（p10）

> [!tip] 本章定位
> IoC 全章的地基。「三种注入方式对比」和「IoC 的附加值（可测试性、可重用性）」是必考小题。

#### 2.1 我们的理念是：让别人为你服务（p10）

| 术语 | 全称/别名 | 说明 |
|---|---|---|
| IoC | **Inversion of Control**，控制反转 | 别名 **依赖注入（Dependency Injection）** |
| 经典比喻 | 好莱坞原则 **"Don't call us, we will call you."**（你不用找我们，我们会找你的） | 最能表达"反转"的意味 |

**贯穿全书的示例场景：FX 新闻系统**

1. 从不同新闻社**订阅**新闻来源 → 2. 批处理程序**定时**到指定新闻服务器抓取 → 3. 存入本地数据库 → 4. 前台界面显示。

```java
// 代码清单2-1  FXNewsProvider 类的实现
public class FXNewsProvider
{
    private IFXNewsListener newsListener;
    private IFXNewsPersister newPersistener;
    public void getAadPersistNews()
    {
        String[] newsIds = newsListener.getAvailableNewsIds();
        if(ArrayUtils.isEmpty(newsIds))
        for(String newsId : newsIds)
        {
            FXNewsBean newsBean = newsListener.getNewsByPK(newsId);
            newPersistener.persistNews(newsBean);
            newsListener.postProcessIfNecessary(newsId);
        }
    }
}
```

**传统做法（主动获取依赖）——"事必躬亲"**

```java
// 代码清单2-2  构造 IFXNewsProvider 类的依赖类
public FXNewsProvider()
{
    newsListener  = new DowJonesNewsListener();
    newPersistener = new DowJonesNewsPersister();
}
```

> [!note] 核心考点：IoC 到底"反转"了什么
> - 传统方式：被注入对象**主动去"拉"（Pull）**依赖对象——`new` 直接构造，或经 **ServiceLocator**（J2EE 核心模式之一，通过引入中间代理者消除对象间复杂耦合）去取。共同点：**都是自己主动获取**。
> - IoC 方式：需要什么，**让别人（IoC Service Provider）"推"（Push）**过来。
> - 从被注入对象角度看：**依赖对象的取得方式发生了反转，控制也从被注入对象转到了 IoC Service Provider 那里**。
> - 一句话概括：**IoC 是一种可以帮助我们解耦各业务对象间依赖关系的对象绑定方式。**

> [!info] 建议复习原书图表：第 10 页 - 图 2-1 / 图 2-2
> - 图 2-1：被注入对象与依赖对象不再直接依赖，二者通过 **IoC Service Provider** 打交道，由后者统一管理并注入。
> - 图 2-2（"使用 IoC 前 / 使用 IoC 后"）：核心结论是**控制权从"自己去衣柜拿衣服"转移到"有人把衣服拿来给你穿上"**——依赖获取方向的反转，而非依赖关系的消失。

> [!warning] 概念分歧（原书主动声明）
> 本章**把 IoC 与依赖注入视为等同概念**讲解；但 *Expert Spring MVC and Web Flow*、*Expert One-on-One J2EE without EJB* 等书**把依赖注入看作 IoC 的一种方式**。复习时知道两种口径即可。

#### 2.2 手语，呼喊，还是心有灵犀（p11）

> [!note] 权威出处
> 三种依赖注入方式的权威总结来自 **Martin Fowler** 的文章 *"Inversion of Control Containers and the Dependency Injection pattern"*：
> **构造方法注入（constructor injection）／setter 方法注入（setter injection）／接口注入（interface injection）**。

##### 2.2.1 构造方法注入（p13）

```java
// 代码清单2-3  FXNewsProvider 构造方法定义
public FXNewsProvider(IFXNewsListener newsListner, IFXNewsPersister newsPersister)
{
    this.newsListener   = newsListner;
    this.newPersistener = newsPersister;
}
```

- 机制：被注入对象**在构造方法中声明依赖对象的参数列表**，外部（IoC 容器）据此知道它需要哪些依赖对象。
- **关键推论**：同一个对象不可能被构造两次 ⇒ **被注入对象的构造乃至整个生命周期应由 IoC Service Provider 管理**。
- 优点：对象构造完成后**即进入就绪状态，可马上使用**（"刚进酒吧门，啤酒已摆上桌"）。

##### 2.2.2 setter方法注入（p13）

```java
// 代码清单2-4  添加了 setter 方法声明的 FXNewsProvider
public class FXNewsProvider
{
    private IFXNewsListener newsListener;
    private IFXNewsPersister newPersistener;
    public IFXNewsListener getNewsListener() { return newsListener; }
    public void setNewsListener(IFXNewsListener newsListener) {
        this.newsListener = newsListener;
    }
    public IFXNewsPersister getNewPersistener() { return newPersistener; }
    public void setNewPersistener(IFXNewsPersister newPersistener) {
        this.newPersistener = newPersistener;
    }
}
```

- 机制：为依赖对象对应的**属性**添加 `setXXX()` 方法，外界调用 setter 注入。
- 特点：比构造方法注入**宽松**——对象构造完成后**再**注入也可以（"坐下后再决定要百威还是大雪"）。

##### 2.2.3 接口注入（p14）

- 机制：被注入对象必须**实现某个接口**（如 `IFXNewsListenerCallable`），该接口声明一个方法（方法名随意，如 `injectNewsListner`）用来注入依赖对象；IoC Service Provider 通过这个接口方法完成注入。示例中的 IoC Service Provider 为 `InjectionServiceContainer`。

> [!warning] 接口注入的关键约束（原书特别标注）
> **实现的接口叫什么、方法名叫什么都不重要**；**重要的是接口中声明方法的参数类型，必须是"被注入对象"所依赖对象的类型。**
> 历史：最早且使用最多的是 **Avalon** 项目；现已基本处于**"退役状态"**。

> [!info] 建议复习原书图表：第 13 页 - 图 2-3、图 2-4
> - 图 2-3：`FXNewsProvider` 实现 `IFXNewsListenerCallable`，由 `InjectionServiceContainer` 通过接口方法把 `DowJonesNewsListener` / `MarketWin24NewsListener` 注入。
> - 图 2-4（"只想要一杯啤酒，需要这样嘛"）：核心结论——接口注入**强制被注入对象戴上一顶"啤酒杯式的帽子"（实现不必要的接口），侵入性太强**，这是它衰落的直接原因。

##### 2.2.4 三种注入方式的比较（p15）

| 方式 | 优点 | 缺点 | 现状 |
|---|---|---|---|
| **接口注入** | — | **强制被注入对象实现不必要的接口，侵入性强** | 基本"退役"，不提倡 |
| **构造方法注入** | 对象构造完即就绪，可马上使用 | 依赖多时**参数列表很长**；反射构造对象时**对相同类型参数的处理困难**；**Java 中构造方法无法被继承、无法设置默认值**；非必须依赖可能要引入多个构造方法，参数数量变动维护不便 | 主流 |
| **setter 方法注入** | 方法可命名 ⇒ **描述性更好**；**可被继承**；**允许设置默认值**；**IDE 支持良好** | **对象无法在构造完成后马上进入就绪状态** | 主流 |

> [!note] 结论
> 构造方法注入与 setter 方法注入**侵入性弱、易于理解和使用**，是使用最多的两种；接口注入因侵入性强已不流行。

#### 2.3 IoC的附加值（p15）

**场景：新增一家新闻社 MarketWin24**

| | 不用 IoC | 用 IoC |
|---|---|---|
| 改动 | `FXNewsProvider` 与 `DowJonesNewsListener` 绑定，**无法重用**；只能继承出 `MarketWin24NewsProvider` 或重写一份 | **`FXNewsProvider` 一行不改**，只需注入新的 `MarketWin24NewsListener` |
| 数据访问 | — | 相同的 `DowJonesNewsPersister` 直接复用 |

```java
// 代码清单2-5  构建在 IoC 之上可重用的 FXNewsProvider 使用演示
FXNewsProvider dowJonesNewsProvider =
    new FXNewsProvider(new DowJonesNewsListener(),   new DowJonesNewsPersister());
FXNewsPrivider marketWin24NewsProvider =
    new FXNewsProvider(new MarketWin24NewsListener(), new DowJonesNewsPersister());
```

**附加值 2：可测试性（[[TDD]]）**

```java
// 代码清单2-6  测试新闻取得失败的 MockNewsListener 定义
public class MockNewsListener implements IFXNewsListener
{
    public String[] getAvailableNewsIds() {
        throw new FXNewsRetrieveFailureException();
    }
    public FXNewsBean getNewsByPK(String newsId) { /* TODO */ return null; }
    public void postProcessIfNecessary(String newsId) { /* TODO */ }
}

// 相应的 FXNewsProvider 的单元测试类
public class FXNewsProviderTest extends TestCase {
    private FXNewsProvider newsProvider;
    @Override
    protected void setup() throws Exception {
        super.setup();
        newsProvider = new FXNewsProvider(new MockNewsListener(), new MockNewsPersister());
    }
    @Override
    protected void tearDown() throws Exception {
        super.tearDown();
        newsProvider = null;
    }
    public void testGetAadPersistNewsWithoutResourceAvailable()
        newsProvider.getAadPersistNews();
        fail("Since MockNewsListener has no news support, " +
             "we should fail to get above.");
        catch(FXNewsRetrieveFailureException e)
    }
}
```

> [!note] 为什么 IoC 提升可测试性
> 不用 IoC 时 `DowJonesNewsListener` 的依赖**无法被排除**，单元测试无法开展；用 IoC 后可以按测试需要注入 `MockNewsListener` / `MockNewsPersister`，**单元测试毫无牵绊**。
> （代码清单 2-6 中 `try/catch` 的花括号在语料中缺失，属原书排版/OCR 问题。）

#### 2.4 小结（p17）

- IoC / 依赖注入的概念 + 三种基本注入方式 + IoC 的"附加值"（可重用、可测试）。
- 下一章进入 IoC 场景中的重要角色：**IoC Service Provider**。

> [!question] 第 2 章自测
> 1. IoC 反转的到底是什么？用"拉 / 推"说清楚。
> 2. 三种注入方式各自的致命缺点是什么？为什么接口注入退役了？
> 3. 为什么 Java 中"构造方法无法被继承"会成为构造方法注入的缺点？
> 4. 新增新闻社的场景下，用 IoC 与不用 IoC 的改动差异在哪？

---

### 第3章 掌管大局的IoC Service Provider（p18）

> [!tip] 本章定位
> 很短但很关键的一章：把"IoC 容器"抽象成 **IoC Service Provider** 角色，明确它**只干两件事**，以及**记录依赖关系的三种载体**。

**本章内容**：IoC Service Provider 的职责 / 运筹帷幄的秘密——IoC Service Provider 如何管理对象间的依赖关系

- `IoC Service Provider` 是**抽象概念**：可以是一段代码、一组相关类、也可以是通用 IoC 框架/容器实现。
- 代码清单 3-1 这种最朴素的绑定代码，也可以算作一个（过于简单的）IoC Service Provider：

```java
// 代码清单3-1  FXNewsProvider 相关依赖绑定代码
IFXNewsListener newsListener = new DowJonesNewsListener();
IFXNewsPersister newsPersister = new DowJonesNewsPersister();
FXNewsProvider newsProvider = new FXNewsProvider(newsListener, newsPersister);
newsProvider.getAadPersistNews();
```

> **Spring 的 IoC 容器就是一个提供依赖注入服务的 IoC Service Provider。**

#### 3.1 IoC Service Provider的职责（p18）

> [!note] 核心考点：两大职责
> 1. **业务对象的构建管理**——把对象的构建逻辑从**客户端对象**处剥离，避免污染业务对象实现。（"客户端对象"= 使用某个对象/服务的对象；A 引用 B，则 A 是 B 的客户端对象，不论 A 在 Service 层还是数据访问层。）
> 2. **业务对象间的依赖绑定**——**最艰巨也是最重要的职责，是它的最终使命**。做不到的话，业务对象再怎么"呼喊"也不会得到响应，**最常见的后果是收到一个 `NullPointerException`**。

#### 3.2 运筹帷幄的秘密——IoC Service Provider如何管理对象间的依赖关系（p19）

**引子**：服务生必须知道"顾客点的饮品 ↔ 库存饮品"的对应关系才能上酒；IoC Service Provider 同样必须**记录被注入对象与依赖对象之间的对应关系**。可用的记录载体：

- 最基本的**文本文件**
- 描述性较强的 **XML 文件**
- **编写代码**的方式注册
- （玩笑）甚至语音方式

> [!info] 建议复习原书图表：第 18 页 - 图 4-1（Spring 的 IoC 容器和 IoC Service Provider 之间的关系）
> 核心结论：**Spring 的 IoC 容器 ⊇ IoC Service Provider**——除基本 IoC 支持外，还提供 AOP 框架、企业级服务集成等"IoC 之外"的支持，二者服务范围**存在交集而非等同**。

**归纳：当前流行的 IoC Service Provider 使用的注册方式主要有三种**

##### 3.2.1 直接编码方式（p19）

- 支持者：**PicoContainer、Spring、Avalon** 等大部分 IoC 容器。
- 时机：**容器启动之前**，通过程序编码把被注入对象和依赖对象注册进容器，并明确相互的依赖注入关系。

```java
// 代码清单3-2  直接编码方式管理对象间的依赖注入关系
IoContainer container = ...;
container.register(FXNewsProvider.class, new FXNewsProvider());
container.register(IFXNewsListener.class, new DowJonesNewsListener());
FXNewsProvider newsProvider = (FXNewsProvider)container.get(FXNewsProvider.class);
newProvider.getAndPersistNews();
```

```java
// 代码清单3-3  直接编码形式管理基于接口注入的依赖注入关系
IoContainer container = ...;
container.register(FXNewsProvider.class, new FXNewsProvider());
container.register(IFXNewsListener.class, new DowJonesNewsListener());
container.bind(IFXNewsListenerCallable.class, container.get(IFXNewsListener.class));
FXNewsProvider newsProvider = (FXNewsProvider)container.get(FXNewsProvider.class);
newProvider.getAadPersistNews();
```

> [!note] 接口注入在编码方式下多出来的一步
> 除 `register` 外，还要用 `bind` 把**"注入标志接口"（`IFXNewsListenerCallable`）与相应依赖对象绑定**。容器在返回 `FXNewsProvider` **之前**依据该绑定信息完成注入，最终返回**已组装完毕**的对象。

##### 3.2.2 配置文件方式（p20）

- 载体：普通文本文件 / properties 文件 / **XML 文件（最常见）**。
- 采用者：**Spring IoC 容器**、在 PicoContainer 之上扩展的 **NanoContainer**。

```xml
<!-- 代码清单3-4  通过 Spring 的配置方式来管理 FXNewsProvider 的依赖注入关系 -->
<bean id="newsProvider" class="..FXNewsProvider">
    <property name="newsListener">
        <ref bean="djNewsListener"/>
    </property>
    <property name="newPersistener">
        <ref bean="djNewsPersister"/>
    </property>
</bean>
<bean id="djNewsListener"  class="..impl.DowJonesNewsListener"></bean>
<bean id="djNewsPersister" class="..impl.DowJonesNewsPersister"></bean>
```

```java
// 代码清单3-5  从读取配置文件完成对象组装的容器中获取 FXNewsProvider 并使用
container.readConfigurationFiles(...);
FXNewsProvider newsProvider = (FXNewsProvider)container.getBean("newsProvider");
newsProvider.getAadPersistNews();
```

##### 3.2.3 元数据方式（p21）

- 代表实现：**Google Guice**（**Bob Lee** 在 **Java 5 的注解和 Generic** 基础上开发的 IoC 框架）。

```java
// 代码清单3-6  使用 Guice 的注解标注依赖关系后的 FXNewsProvider 定义
public class FXNewsProvider
{
    private IFXNewsListener  newsListener;
    private IFXNewsPersister newPersistener;
    @Inject
    public FXNewsProvider(IFXNewsListener listener, IFXNewsPersister persister)
    {
        this.newsListener   = listener;
        this.newPersistener = persister;
    }
}
```

```java
// 代码清单3-7  FXNewsProvider 所使用的 Module 实现
public class NewsBindingModule extends AbstractModule
{
    @Override
    protected void configure() {
        bind(IFXNewsListener.class) .to(DowJonesNewsListener.class)  .in(Scopes.SINGLETON);
        bind(IFXNewsPersister.class).to(DowJonesNewsPersister.class) .in(Scopes.SINGLETON);
    }
}
```

```java
// 代码清单3-8  从 Guice 获取并使用最终绑定完成的 FXNewsProvider
Injector injector = Guice.createInjector(new NewsBindingModule());
FXNewsProvider newsProvider = injector.getInstance(FXNewsProvider.class);
newsProvider.getAndPersistNews();
```

> [!note] `@Inject` + `Module` 的分工
> `@Inject` 指明**"通过构造方法注入"**（注入方式在类上标注）；至于**"注入哪个实现、什么作用域"**，由 `Module` 的 `bind(...).to(...).in(Scopes.SINGLETON)` 提供。
> 原书结论：**注解最终也要通过代码处理来确定注入关系 ⇒ 注解方式可算作编码方式的一种特殊情况。**

#### 3.3 小结（p21）

- `IoC Service Provider` 只是为**简化概念**而提出的一般性概念；下一章由一般到特殊，进入 Spring 提供的 IoC 容器。

> [!question] 第 3 章自测
> 1. IoC Service Provider 的两大职责？哪个是"最终使命"？做不到的典型症状是什么？
> 2. 三种依赖管理方式的代表实现分别是什么（PicoContainer/Spring/Avalon、NanoContainer、Guice）？
> 3. Guice 中 `@Inject` 与 `Module` 各自负责什么信息？

---

### 第4章 Spring的IoC容器之BeanFactory（p22）

> [!abstract] 本章主线
> 全书中**最密的一章**。`容器选型（4 开头）→ 三种注册绑定方式（4.2）→ XML 配置全语法（4.3）→ 容器启动与 bean 生命周期（4.4）`。
> 复习优先级：**最高**。

**本章内容**：拥有 BeanFactory 之后的生活 / BeanFactory 的对象注册与依赖绑定方式 / BeanFactory 的 XML 之旅 / 容器背后的秘密

> [!note] Spring 提供两种容器类型
> | | **BeanFactory** | **ApplicationContext** |
> |---|---|---|
> | 定位 | **基础类型** IoC 容器，提供**完整** IoC 服务支持 | 在 BeanFactory 之上构建的**高级**容器实现，拥有 BeanFactory 的全部支持 |
> | 初始化策略（默认） | **延迟初始化（lazy-load）**：客户端访问某个受管对象时，才对该对象初始化并依赖注入 | **容器启动后全部初始化并绑定完成** |
> | 启动速度 / 资源占用 | 启动初期**速度快、所需资源有限** | **要求更多系统资源，启动时间更长** |
> | 额外特性 | — | **事件发布、国际化信息支持**等（第 5 章） |
> | 适用场景 | 资源有限、功能要求不严格 | 系统资源充足、要求更多功能 |

> [!info] 建议复习原书图表：第 22 页 - 图 4-2（BeanFactory 和 ApplicationContext 继承关系）
> 核心结论：**ApplicationContext 间接继承自 BeanFactory**（故称"构建于 BeanFactory 之上"），并额外继承 **`ApplicationEventPublisher`、`ResourcePatternResolver`、`MessageSource`** 等接口（另见 `ListableBeanFactory`、`HierarchicalBeanFactory`）。这三个额外接口正是第 5 章的主线。
> 另注：**未特殊指明时，以 BeanFactory 为中心讲述的内容同样适用于 ApplicationContext**。

**`BeanFactory` 的字面含义**：生产 Bean 的工厂。既然 Spring 提倡 **POJO**，把每个业务对象看作一个 **JavaBean**，就容易理解这个名字。
**比喻**：BeanFactory = 汽车生产厂——你从零件厂商取得零件送入工厂，只需从**生产线终点**取得成品汽车；中间如何组装无需关心。

#### 4.1 拥有BeanFactory之后的生活（p23）

> [!note] 核心结论："看起来"没太大变化
> 引入 BeanFactory 这类轻量级容器**不改变**应用的设计与开发流程——针对系统需求设计接口与实现类的做法不变。
> **唯一的变化：对象之间依赖关系的解决方式变了**——这就是所谓的**"拉拉扯扯的事情"**：
> - 之前：业务对象自己去 **"拉"（Pull）** 依赖对象；
> - 之后：需要依赖什么，让 BeanFactory 为我们 **"推"（Push）** 过来。
>
> 实践要点：**即使不使用 BeanFactory 之类的轻量级容器，开发中也应该尽量使用 IoC 模式。**

**FX 新闻系统的设计步骤（代码清单 4-2）**

```java
// 1-设计 FXNewsProvider 类用于普遍的新闻处理
public class FXNewsProvider
// 2-设计 IFXNewsListener 接口抽象各个新闻社不同的新闻获取方式，并给出相应实现类
public interface IFXNewsListener
以及
public class DowJonesNewsListener implements IFXNewsListener
// 3-设计 IFXNewsPersister 接口抽象不同数据访问方式，并实现相应的实现类
public interface IFXNewsPersister
以及
public class DowJonesNewsPersister implements IFXNewsPersister
```

```xml
<!-- 代码清单4-3  使用 BeanFactory 的 XML 配置方式实现业务对象间的依赖管理 -->
<beans>
    <bean id="djNewsProvider" class="..FXNewsProvider">
        <constructor-arg index="0">
            <ref bean="djNewsListener"/>
        </constructor-arg>
        <constructor-arg index="1">
            <ref bean="djNewsPersister"/>
        </constructor-arg>
    </bean>
</beans>
```

**入口类的三种写法（原书并列给出）**

```java
// ① BeanFactory 之前：直接 new
FXNewsProvider newsProvider = new FXNewsProvider();
newsProvider.getAndPersistNews();

// ② XmlBeanFactory（注意 ClassPathResource）
BeanFactory container =
    new XmlBeanFactory(new ClassPathResource("配置文件路径"));
FXNewsProvider newsProvider = (FXNewsProvider)container.getBean("djNewsProvider");
newsProvider.getAndPersistNews();

// ③ ClassPathXmlApplicationContext
ApplicationContext container =
    new ClassPathXmlApplicationContext("配置文件路径");
FXNewsProvider newsProvider = (FXNewsProvider)container.getBean("djNewsProvider");
newsProvider.getAndPersistNews();

// ④ FileSystemXmlApplicationContext
ApplicationContext container = new FileSystemXmlApplicationContext();
FXNewsProvider newsProvider = (FXNewsProvider)container.getBean("djNewsProvider");
newsProvider.getAndPersistNews();
```

> [!warning] 语料/原书问题标注
> 代码清单 4-2、4-3 中 `new FileSystemXmlApplicationContext()` **未传入配置文件路径**，且 4-3 的 `<beans>` 中只声明了 `djNewsProvider`，**未声明** `djNewsListener` / `djNewsPersister` 两个 bean——照抄会报 `NoSuchBeanDefinitionException`。原书此处是"概览式"写法，实际运行需补全。

#### 4.2 BeanFactory的对象注册与依赖绑定方式（p25）

> [!note] 术语：Configuration Metadata
> 在 Spring 的术语中，把 **BeanFactory 需要使用的对象注册和依赖绑定信息**称为 **Configuration Metadata**。4.2 的三个小节就是组织 Configuration Metadata 的三种方式。
> BeanFactory **几乎**支持 IoC Service Provider 的所有方式（"几乎"的原因见 4.2.3）。

##### 4.2.1 直接编码方式（p25）

> [!tip] 为什么还要学编码方式
> 原书观点：把它单独列为一种方式并不十分恰当（**不管什么方式，最终都需要编码才能"落实"**），但通过它可以**更清楚 BeanFactory 在底层如何运作**。

```java
// 代码清单4-4  通过编码方式使用 BeanFactory 实现 FX 新闻相关类的注册及绑定
public static void main(String[] args)
{
    DefaultListableBeanFactory beanRegistry = new DefaultListableBeanFactory();
    BeanFactory container = (BeanFactory)bindViaCode(beanRegistry);
    FXNewsProvider newsProvider = (FXNewsProvider)container.getBean("djNewsProvider");
    newsProvider.getAndPersistNews();
}

public static BeanFactory bindViaCode(BeanDefinitionRegistry registry)
{
    AbstractBeanDefinition newsProvider  = new RootBeanDefinition(FXNewsProvider.class, true);
    AbstractBeanDefinition newsListener  = new RootBeanDefinition(DowJonesNewsListener.class, true);
    AbstractBeanDefinition newsPersister = new RootBeanDefinition(DowJonesNewsPersister.class, true);
    // 将 bean 定义注册到容器中
    registry.registerBeanDefinition("djNewsProvider", newsProvider);
    registry.registerBeanDefinition("djListener",     newsListener);
    registry.registerBeanDefinition("djPersister",    newsPersister);
    // 指定依赖关系
    // 1.可以通过构造方法注入方式
    ConstructorArgumentValues argValues = new ConstructorArgumentValues();
    argValues.addIndexedArgumentValue(0, newsListener);
    argValues.addIndexedArgumentValue(1, newsPersister);
    newsProvider.setConstructorArgumentValues(argValues);
    // 2.或者通过setter方法注入方式
    MutablePropertyValues propertyValues = new MutablePropertyValues();
    propertyValues.addPropertyValue(new ropertyValue("newsListener",   newsListener));
    propertyValues.addPropertyValue(new PropertyValue("newPersistener", newsPersister));
    newsProvider.setPropertyValues(propertyValues);
    // 绑定完成
    return (BeanFactory)registry;
}
```

> [!note] 核心考点：BeanFactory / BeanDefinitionRegistry / BeanDefinition 三者关系
> - **`BeanFactory` 接口只定义如何访问**容器内管理的 Bean 的方法（`getBean` 等）；**具体实现类负责 Bean 的注册与管理工作**。
> - **`BeanDefinitionRegistry` 接口定义抽象了 Bean 的注册逻辑**；具体 BeanFactory 实现类（如 `DefaultListableBeanFactory`）实现该接口来管理注册。
> - **每一个受管对象，在容器中都有一个 `BeanDefinition` 实例与之对应**，负责保存对象的全部必要信息：**对应的 class 类型、是否是抽象类、构造方法参数以及其他属性等**。客户端请求对象时，BeanFactory 依据这些信息返回一个**完备可用**的对象实例。
> - `BeanDefinition` 的两个主要实现类：**`RootBeanDefinition`、`ChildBeanDefinition`**。
>
> 比喻：**BeanDefinitionRegistry 就像图书馆的书架**（真正存放书的地方），你借书还书是跟图书馆（BeanFactory）打交道，但书放在书架上——书架就是图书馆的 "BookDefinitionRegistry"。

> [!info] 建议复习原书图表：第 25 页 - 图 4-3
> `DefaultListableBeanFactory` **间接实现** `BeanFactory`、**直接实现** `BeanDefinitionRegistry`；`AbstractBeanDefinition` 下挂 `RootBeanDefinition` 与 `ChildBeanDefinition`。
> 核心结论：**"访问"（BeanFactory）与"注册"（BeanDefinitionRegistry）是两个正交的职责，由同一个实现类承担**。

**流程拆解**

1. `main` 中构造 `DefaultListableBeanFactory` 作为 `BeanDefinitionRegistry`，交给 `bindViaCode` 做注册与依赖管理，再用返回的 `BeanFactory` 取对象、执行逻辑。
2. `bindViaCode` 中用 `RootBeanDefinition` 构造各业务对象的 `BeanDefinition` → `registerBeanDefinition` 注册到 `BeanDefinitionRegistry` → 因 `FXNewsProvider` 采用**构造方法注入**，用 `ConstructorArgumentValues` 注入依赖（代码中为演示也展示了 setter 注入）。

> [!warning] 两个易错点
> 1. **要运行这段代码，必须把 setter 方法注入部分的 4 行注释掉**（否则构造方法注入与 setter 注入冲突/重复）。
> 2. **最后一行的强制类型转换 `(BeanFactory)registry` 有特定场景**：因为传入的 `DefaultListableBeanFactory` **同时实现了 `BeanFactory` 和 `BeanDefinitionRegistry`** 才成立；**单纯的 `BeanDefinitionRegistry` 是无法强制转换到 `BeanFactory` 类型的！**
> 3. 语料中 `new ropertyValue(...)` 应为 `new PropertyValue(...)`（OCR 缺字）。

##### 4.2.2 外部配置文件方式（p27）

**Spring IoC 容器支持两种配置文件格式**：**Properties 文件格式** 和 **XML 文件格式**（也可引入自己的文件格式）。

> [!note] 统一的外部配置处理流程（非常重要）
> 1. 针对不同的外部配置文件格式，给出相应的 **`BeanDefinitionReader` 实现类**；
> 2. `BeanDefinitionReader` 负责**读取配置文件内容并映射到 `BeanDefinition`**；
> 3. 映射后的 `BeanDefinition` **注册到一个 `BeanDefinitionRegistry`**；
> 4. `BeanDefinitionRegistry` 完成 Bean 的注册和加载。
>
> 分工：**解析文件格式、装配 BeanDefinition 等大部分工作由 `BeanDefinitionReader` 做，`BeanDefinitionRegistry` 只不过负责保管**。

```java
BeanDefinitionRegistry beanRegistry = <某个 BeanDefinitionRegistry 实现类，通常为
                                        DefaultListableBeanFactory>；
BeanDefinitionReader beanDefinitionReader = new BeanDefinitionReaderImpl(beanRegistry);
beanDefinitionReader.loadBeanDefinitions("配置文件路径");
// 现在我们就取得了 一个可用的 BeanDefinitionRegistry 实例
```

**1. Properties 配置格式的加载**

- 实现类：**`org.springframework.beans.factory.support.PropertiesBeanDefinitionReader`**。

```properties
# 代码清单4-5  Properties 格式表达的依赖注入配置内容
djNewsProvider.(class) = ..FXNewsProvider
# ---------- 通过构造方法注入的时候 ---------------
djNewsProvider.$0(ref) = djListener
djNewsProvider.$1(ref) = djPersister
# ---------- 通过setter方法注入的时候 ----------
# djNewsProvider.newsListener(ref)    = djListener
# djNewsProvider.newPersistener(ref)  = djPersister
djListener.(class)  = ..impl.DowJonesNewsListener
djPersister.(class) = ..impl.DowJonesNewsPersister
```

**Properties 语法要点（三条）**

| 语法 | 含义 |
|---|---|
| `<beanName>.(class) = 全限定类名` | 指定该 bean 的实现类。旧写法 `<beanName>.class = ...` 在 **Spring 1.2.6 之后不再提倡** |
| `<beanName>.$<number>(ref) = 目标beanName` | 构造方法注入：`$0`/`$1` 表示**构造方法的第 1/第 2 个参数** |
| `<beanName>.<属性名>(ref) = 目标beanName` | setter 方法注入：用**属性名称**指定注入位置 |

> [!warning] `(ref)` 千万别漏
> `(ref)` 表示所依赖的是**引用对象**，而不是普通类型。**如果不加 `(ref)`，`PropertiesBeanDefinitionReader` 会把 `djListener`、`djPersister` 当作简单的 `String` 类型注入，异常不可避免。**
> 这也印证了 2.2.4 的差异：**构造方法注入无法用参数名称标识注入位置（只能用 `$0`/`$1` 序号），setter 注入可以用属性名称明确标识**。

```java
// 代码清单4-6  加载 Properties 配置的 BeanFactory 的使用演示
public static void main(String[] args)
{
    DefaultListableBeanFactory beanRegistry = new DefaultListableBeanFactory();
    BeanFactory container = (BeanFactory)bindViaPropertiesFile(beanRegistry);
    FXNewsProvider newsProvider = (FXNewsProvider)container.getBean("djNewsProvider");
    newsProvider.getAadPersistNews();
}
public static BeanFactory bindViaPropertiesFile(BeanDefinitionRegistry registry)
{
    PropertiesBeanDefinitionReader reader = new PropertiesBeanDefinitionReader(registry);
    reader.loadBeanDefinitions("classpath：../../binding-config.properties");
    return (BeanFactory)registry;
}
```

> [!note] 可扩展性
> `PropertiesBeanDefinitionReader` 是按 **Spring 自己的文件配置规则**加载的；若不满足可**按自己的规则实现自己的 Reader**（把编码方式的代码改造后放进自己的 Reader 即可）——当然这有"重新发明轮子"之嫌。

**2. XML 配置格式的加载**

- **XML 是 Spring 支持最完整、功能最强大的表达方式**（得益于 XML 良好的语义表达能力 + Spring 自始至终保持 XML 配置加载的统一性）。
- 格式约束演进：**Spring 2.x 之前用 DTD（Document Type Definition）；之后引入基于 XSD（XML Schema Definition）的约束方式**。原基于 DTD 的方式依然有效，因为从 DTD 转向 XSD 只是"形式"上的转变。

```xml
<!-- 代码清单4-7  FX 新闻系统相关类对应 XML 格式的配置内容 -->
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE beans PUBLIC "-//SPRING//DTD BEAN//EN"
    "http://www.springframework.org/dtd/spring-beans.dtd">
<beans>
    <bean id="djNewsProvider" class="..FXNewsProvider">
        <constructor-arg index="0">
            <ref bean="djNewsListener"/>
        </constructor-arg>
        <constructor-arg index="1">
            <ref bean="djNewsPersister"/>
        </constructor-arg>
    </bean>
    <bean id="djNewsListener"  class="..impl.DowJonesNewsListener"></bean>
    <bean id="djNewsPersister" class="..impl.DowJonesNewsPersister"></bean>
</beans>
```

```java
// 代码清单4-8  加载 XML 配置文件的 BeanFactory 的使用演示
public static void main(String[] args)
{
    DefaultListableBeanFactory beanRegistry = new DefaultListableBeanFactory();
    BeanFactory container = (BeanFactory)bindViaXMLFile(beanRegistry);
    FXNewsProvider newsProvider = (FXNewsProvider)container.getBean("djNewsProvider");
    newsProvider.getAadPersistNews();
}
public static BeanFactory bindViaXMLFile(BeanDefinitionRegistry registry)
{
    XmlBeanDefinitionReader reader = new XmlBeanDefinitionReader(registry);
    reader.loadBeanDefinitions("classpath：../news-config.xml");
    return (BeanFactory)registry;
    // 或者直接
    // return new XmlBeanFactory(new ClassPathResource("../news-config.xml"));
}
```

> [!note] 两个现成的 Reader / 一个快捷实现
> - Properties → **`PropertiesBeanDefinitionReader`**
> - XML → **`XmlBeanDefinitionReader`**（读取 Spring 指定格式的 XML 并解析，映射到 `BeanDefinition`，加载到 `BeanDefinitionRegistry`，此处即 `DefaultListableBeanFactory`）
> - Spring 还在 `DefaultListableBeanFactory` 基础上构建了 **简化 XML 加载的 `XmlBeanFactory` 实现**——一行 `new XmlBeanFactory(new ClassPathResource(...))` 完成加载与初始化。
> - 若默认 XML 格式不够用，可扩展 `XmlBeanDefinitionReader` 或直接实现自己的 `BeanDefinitionReader`。

##### 4.2.3 注解方式（p31）

> [!warning] 为什么 4.2 说 BeanFactory "几乎"支持所有方式（两个原因）
> 1. **在 Spring 2.5 发布之前，Spring 框架并没有正式支持基于注解方式的依赖注入**；
> 2. Spring 2.5 的注解注入，**如果不使用 `classpath-scanning` 功能的话，仍然部分依赖于"基于 XML 配置文件"的依赖注入方式**。
>
> 前提：**注解是 Java 5 之后才引入的**，故以下内容只适用于 **Spring 2.5 以及 Java 5 或更高版本**。

```java
// 代码清单4-9  使用指定注解标注后的 FXNews 相关类
@Component
public class FXNewsProvider
{
    @Autowired
    private IFXNewsListener  newsListener;
    @Autowired
    private IFXNewsPersister newPersistener;

    public FXNewsProvider(IFXNewsListener newsListner, IFXNewsPersister newsPersister)
    {
        this.newsListener   = newsListner;
        this.newPersistener = newsPersister;
    }
}

@Component
public class DowJonesNewsListener implements IFXNewsListener

@Component
public class DowJonesNewsPersister implements IFXNewsPersister
```

> [!note] `@Autowired` 与 `@Component` 的分工
> - **`@Autowired` 是主角**：告知 Spring 容器**需要为当前对象注入哪些依赖对象**。
> - **`@Component` 是配角**：配合 Spring 2.5 新增的 **`classpath-scanning`** 功能使用，标记"这个类要被容器管理"。

```xml
<!-- 代码清单4-10  配置使用 classpath-scanning 功能 -->
<?xml version="1.0" encoding="UTF-8" ?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:tx="http://www.springframework.org/schema/tx"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans-2.5.xsd
           http://www.springframework.org/schema/context
           http://www.springframework.org/schema/context/spring-context-2.5.xsd
           http://www.springframework.org/schema/tx
           http://www.springframework.org/schema/tx/spring-tx-2.5.xsd">
    <context:component-scan base-package="cn.spring21.project.base.package"/>
</beans>
```

- **`<context:component-scan/>`**：到指定的 `base-package` 下**扫描被标注的类**，找到后**加入容器管理**，并根据它们标注的 `@Autowired` **注入符合条件的依赖对象**。
- 原书把这个 XML 片段称为触发注解注入的**"触发器"**。

> [!question] 第 4 章（4.1–4.2）自测
> 1. BeanFactory 与 ApplicationContext 在**默认初始化策略**上的差别？各自适用什么场景？
> 2. `BeanDefinitionRegistry` 与 `BeanFactory` 的职责分别是什么？为什么 `(BeanFactory)registry` 的强转只在特定实现下成立？
> 3. 一个受管对象在容器中以什么形式存在？它保存了哪些信息？
> 4. Properties 配置中 `$0(ref)` 与 `newsListener(ref)` 的区别？漏掉 `(ref)` 会怎样？
> 5. XML 配置从 DTD 转向 XSD 发生在哪个版本？转向是"形式"还是"语义"变化？
> 6. 为什么注解方式在 Spring 2.5 仍"部分依赖 XML"？

#### 4.3 BeanFactory的XML之旅（p33）

> [!tip] 本节定位
> **Spring XML 配置语法的"字典"**。<beans> 属性 → <bean> 属性 → 注入元素 → 继承 → scope → 工厂方法与 FactoryBean → 方法注入。这一节必须能默写。

##### 4.3.1 `<beans>`和`<bean>`（p33）

> [!note] 统一格式 + 两种文档声明
> 所有使用 XML 加载配置的 Spring IoC 容器（含 BeanFactory / ApplicationContext 的全部 XML 实现）**使用统一的 XML 格式**。
> - **Spring 2.0 之前**：格式由 Spring 提供的 **DTD** 规定，配置文件头部必须有：
>   ```xml
>   <?xml version="1.0" encoding="UTF-8" ?>
>   <!DOCTYPE beans PUBLIC "-//SPRING//DTD BEAN//EN"
>       "http://www.springframework.org/dtd/spring-beans.dtd">
>   <beans>
>   </beans>
>   ```
> - **Spring 2.0 之后**：在保持向前兼容的前提下**引入基于 XML Schema 的文档声明**（见下）。

```xml
<!-- 代码清单4-11  基于 XSD 的 Spring 配置文件文档声明 -->
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:util="http://www.springframework.org/schema/util"
       xmlns:jee="http://www.springframework.org/schema/jee"
       xmlns:lang="http://www.springframework.org/schema/lang"
       xmlns:aop="http://www.springframework.org/schema/aop"
       xmlns:tx="http://www.springframework.org/schema/tx"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans-2.0.xsd
           http://www.springframework.org/schema/util
           http://www.springframework.org/schema/util/spring-util-2.0.xsd
           http://www.springframework.org/schema/jee
           http://www.springframework.org/schema/jee/spring-jee-2.0.xsd
           http://www.springframework.org/schema/lang
           http://www.springframework.org/schema/lang/spring-lang-2.0.xsd
           http://www.springframework.org/schema/aop
           http://www.springframework.org/schema/aop/spring-aop-2.0.xsd
           http://www.springframework.org/schema/tx
           http://www.springframework.org/schema/tx/spring-tx-2.0.xsd">
</beans>
```

**命名由来**：所有注册到容器的业务对象在 Spring 中称为 **Bean**，所以每个对象在 XML 中对应一个 `<bean>` 元素；把这些 `<bean>` 组织起来的就是 `<beans>`。

**1. `<beans>` 之唯我独尊**

`<beans>` 是 XML 配置文件中**最顶层**的元素，下面可包含 **0 或 1 个 `<description>`**、**多个 `<bean>`** 以及 **`<import>` 或 `<alias>`**。

> [!note] `<beans>` 的 5 个统一默认行为属性（必背）
> | 属性 | 取值 | 默认值 | 作用 |
> |---|---|---|---|
> | `default-lazy-init` | `true` / `false` | **`false`** | 是否对**所有** `<bean>` 延迟初始化 |
> | `default-autowire` | `no`、`byName`、`byType`、`constructor`、`autodetect` | **`no`** | 全体 bean 使用哪一种默认自动绑定方式 |
> | `default-dependency-check` | `none`、`objects`、`simple`、`all` | **`none`**（不做依赖检查） | 统一的依赖检查级别 |
> | `default-init-method` | 方法名 | — | 统一指定初始化方法名，省去每个 `<bean>` 重复指定 |
> | `default-destroy-method` | 方法名 | — | 统一指定对象销毁方法名 |
>
> 原书意图：当你发现**对大部分 `<bean>` 都在重复设置某些行为**时，回头用 `<beans>` 统一设置，减少不必要的工作。

> [!info] 建议复习原书图表：第 33 页 - 图 4-4（`<beans>` 的结构）
> 核心结论：**`<beans>` 是"统帅"**，通过上面 5 个 `default-*` 属性对所辖 `<bean>` 做**统一默认行为设置**；子元素为 0/1 个 `<description>` + 多个 `<bean>` / `<import>` / `<alias>`。

**2. `<description>`、`<import>` 和 `<alias>`**

| 元素 | 用途 | 用法/评价 |
|---|---|---|
| `<description>` | 在配置文件中指定**描述性信息** | 通常省略 |
| `<import>` | 在**主配置文件中引用其依赖的配置文件**，如 A.xml 中的 bean 依赖 B.xml 中的 bean：`<import resource="B.xml"/>` | 原书评价：**"这个功能在我看来价值不大"**，因为容器**可以同时加载多个配置**，没必要非通过一个配置文件加载全部 |
| `<alias>` | 为 `<bean>` 起"外号"，**通常为了减少输入**。如 `<alias name="dataSourceForMasterDatabase" alias="masterDataSource"/>` | 之后用原名或别名引用都可以 |

> [!warning] 原书对 `<import>` 的主观评价属于"作者观点"，不是 Spring 的最佳实践结论。多模块加载的简化方案见 5.4 节。

##### 4.3.2 孤孤单单一个人（p35）

（即"孤孤单单一个 Bean"）

```xml
<bean id="djNewsListener" class="..impl.DowJonesNewsListener">
</bean>
```

**`id` 属性**

- 作用：指定当前注册对象的 **beanName**（唯一标志，如同身份证号）。
- **并非任何情况都必须指定 `id`**——如后面会提到的**内部 `<bean>`**、以及**不需要根据 beanName 明确依赖关系的场合**，可以省略。

**`name` 属性（指定别名）**

```xml
<bean id="djNewsListener"
      name="/news/djNewsListener,dowJonesNewsListener"
      class="..impl.DowJonesNewsListener">
</bean>
```

> [!note] `name` 比 `id` 灵活在哪
> 1. `name` 可以使用 **`id` 不能使用的字符**，比如 `/`；
> 2. `name` 可以通过**逗号、空格或者冒号**分割指定**多个** name。
> 3. `name` 的作用与用 `<alias>` 指定多个别名**基本相同**：
>    ```xml
>    <alias name="djNewsListener" alias="/news/djNewsListener"/>
>    <alias name="djNewsListener" alias="dowJonesNewsListener"/>
>    ```

**`class` 属性**

- 每个注册到容器的对象都需要通过 `class` 指定其类型，**否则容器不知道这个对象是"何方神圣"**。
- **大部分情况下必须指定**；少数情况不需要——如**使用抽象配置模板时**（见 4.3.4）。

##### 4.3.3 Help Me, Help You（p36）

> [!tip] 标题出处
> 这句话是电影 *Jerry Maguire* 中女巫的一句台词，用来类比多个 `<bean>` 之间的关系：**互相依赖，互相帮助以完成同一目标**。

**1. 构造方法注入的 XML 之道 —— `<constructor-arg>`**

```xml
<!-- 标准形式 -->
<bean id="djNewsProvider" class="..FXNewsProvider">
    <constructor-arg>
        <ref bean="djNewsListener"/>
    </constructor-arg>
    <constructor-arg>
        <ref bean="djNewsPersister"/>
    </constructor-arg>
</bean>

<!-- 简写形式（效果完全相同） -->
<bean id="djNewsProvider" class="..FXNewsProvider">
    <constructor-arg ref="djNewsListener"/>
    <constructor-arg ref="djNewsPersister"/>
</bean>
```

> [!warning] 何时必须请出 `type` / `index`
> 当容器加载 XML 配置时**无法明确配置项与构造方法参数列表的一一对应关系**：
> - **对象存在多个构造方法，参数列表数目相同而类型不同** → 用 `type`
> - **构造方法同时传入至少两个类型相同的对象** → 用 `index`

```java
// 代码清单4-12  随意声明的一个业务对象定义（两个单参构造方法，类型不同）
public class MockBusinessObject {
    private String dependency1;
    private int    dependency2;
    public MockBusinessObject(String dependency) { this.dependency1 = dependency; }
    public MockBusinessObject(int dependency)    { this.dependency2 = dependency; }
    @Override
    public String toString() {
        return new ToStringBuilder(this)
                  .append("dependency1", dependency1)
                  .append("dependency2", dependency2).toString();
    }
}
```

| 配置 | 实际调用的构造方法 | 控制台输出 |
|---|---|---|
| `<constructor-arg><value>111111</value></constructor-arg>` | **第一个**（`String`） | `..MockBusinessObject@f73c1[dependency1=111111,dependency2=0]` |
| `<constructor-arg type="int"><value>111111</value></constructor-arg>` | **第二个**（`int`） | `..MockBusinessObject@f73c1[dependency1=<null>,dependency2=111111]` |

```java
// 代码清单4-13  两个 String 参数的构造方法
public class MockBusinessObject {
    private String dependency1;
    private String dependency2;
    public MockBusinessObject(String dependency1, String dependency2) {
        this.dependency1 = dependency1;
        this.dependency2 = dependency2;
    }
}
```

| 配置 | 结果 |
|---|---|
| `<constructor-arg value="11111"/>` + `<constructor-arg value="22222"/>` | `..MockBusinessObject@lef8cf3[dependency1=11111,dependency2=22222]` |
| **颠倒配置项顺序**：`22222` 在前、`11111` 在后 | 互换成功（**说明：顺序初步对应时 Spring 可正常工作**） |
| `<constructor-arg index="1" value="11111"/>` + `<constructor-arg index="0" value="22222"/>` | `..MockBusinessObject@ecd7e[dependency1=22222,dependency2=11111]` |

> [!warning] `index` 从 **0** 开始
> 与数组下标一致：第一个参数 `index="0"`，第二个 `index="1"`，依此类推。

**2. setter 方法注入的 XML 之道 —— `<property>`**

```xml
<bean id="djNewsProvider" class="..FXNewsProvider">
    <property name="newsListener">
        <ref bean="djNewsListener"/>
    </property>
    <property name="newPersistener">
        <ref bean="djNewsPersister"/>
    </property>
</bean>

<!-- 简化形式 -->
<bean id="djNewsProvider" class="..FXNewsProvider">
    <property name="newsListener"   ref="djNewsListener"/>
    <property name="newPersistener" ref="djNewsPersister"/>
</bean>
```

- `<property>` 的 **`name` 属性**用于指定**该 property 将注入的对象所对应的实例变量名称**；之后通过 **`value` / `ref` 属性**或**内嵌的其他元素**指定具体依赖。

> [!warning] 用 `<property>` 做 setter 注入的前提
> **请确保你的对象提供了默认的构造方法（无参构造方法）**——因为容器得先 `new` 出来才能 setter。
> （原书此处明确提示。）

> [!note] `<property>` 与 `<constructor-arg>` 并非水火不容
> 可以同时使用：
> ```xml
> <bean id="mockBO" class="..MockBusinessObject">
>     <constructor-arg value="11111"/>
>     <property name="dependency2" value="22222"/>
> </bean>
> ```
> 前提（代码清单 4-14）：`MockBusinessObject` 提供一个**只有一个 String 参数的构造方法**，且为 `dependency2` 提供相应 setter。

**3. `<property>` 和 `<constructor-arg>` 中可用的配置项**

> [!note] 通用性
> 以下内嵌元素对 `<property>` 和 `<constructor-arg>` **都是通用的**。共 9 个：**`bean`、`ref`、`idref`、`value`、`null`、`list`、`set`、`map`、`props`**。

**(1) `<value>`** — 注入简单数据类型

```xml
<constructor-arg>
    <value>111111</value>
</constructor-arg>
<property name="attributeName">
    <value>222222</value>
</property>

<!-- 简化形式（此时 value 作为上层元素的"属性"身份出现） -->
<constructor-arg value="111111"/>
<property name="attributeName" value="222222"/>
```

- 不仅可指定 `String`，还可指定 Java **原始类型及其包装器类型**（`int`、`Integer` 等）；**容器在注入时会做适当的转换工作**。
- **`<value>` 是最"底层"的元素，内部不能再嵌套其他元素**。

**(2) `<ref>`** — 引用容器中的其他对象实例

```xml
<!-- 代码清单4-15  <ref> 及其 local、parent 和 bean 属性的使用 -->
<constructor-arg>
    <ref local="djNewsPersister"/>
</constructor-arg>
或者
<constructor-arg>
    <ref parent="djNewsPersister"/>
</constructor-arg>
或者
<constructor-arg>
    <ref bean="djNewsPersister"/>
</constructor-arg>
```

| 属性 | 含义 | 限制 |
|---|---|---|
| `local` | 与当前配置的对象**在同一个配置文件**中的对象定义名称 | **可获得 XML 解析器的 id 约束验证支持** |
| `parent` | **位于当前容器的父容器**中定义的对象引用 | 只能引用父容器 |
| `bean` | **基本上通吃** | 通常情况下直接使用 `bean` 即可 |

> [!note] 容器的层次结构（配合 `parent` 理解）
> BeanFactory 可以**分层次**（通过实现 `HierarchicalBeanFactory` 接口）：容器 A 初始化时可先加载容器 B 中的所有对象定义，再加载自身的，这样 **B 就是 A 的父容器**，A 可引用 B 中的所有对象定义。
> ```java
> BeanFactory parentContainer = new XmlBeanFactory(new ClassPathResource("父容器配置文件路径"));
> BeanFactory childContainer  = new XmlBeanFactory(new ClassPathResource("子容器配置文件路径"), parentContainer);
> ```
> `childContainer` 中定义的对象若通过 `parent` 指定依赖，则**只能引用 `parentContainer` 中的对象定义**。

> [!warning] `<ref>` 的定义是 `<!ELEMENT ref EMPTY>` —— 它下面**没有其他子元素可用**。

**(3) `<idref>`** — 注入依赖对象的**名称**而非引用

```xml
<!-- 用 value 也能达到目的，但…… -->
<property name="newsListenerBeanName">
    <value>djNewsListener</value>
</property>

<!-- 使用 idref 才最为合适 -->
<property name="newsListenerBeanName">
    <idref bean="djNewsListener"/>
</property>
```

> [!note] `<idref>` 的价值：把错误提前
> 用 `<idref>`，**容器在解析配置的时候就能帮你检查这个 beanName 是否存在**，而不用等到运行时才发现 beanName 对应的对象实例不存在——**"输错名字的问题很常见"**。也可用 `local` 而非 `bean`，但 `bean` 比较通用。

**(4) 内部 `<bean>`**

- 用途：当某个依赖对象**只有当前一个对象引用**，或**不想让其他对象通过 `<ref>` 引用到它**时，把它内嵌，将私有对象定义**仅局限在当前对象**。
- 例：`DowJonesNewsListener` 实际上只有道琼斯的 `FXNewsProvider` 会使用。

```xml
<!-- 代码清单4-16  内部 <bean> 的配置演示 -->
<bean id="djNewsProvider" class="..FXNewsProvider">
    <constructor-arg index="0">
        <bean class="..impl.DowJonesNewsListener">
        </bean>
    </constructor-arg>
    <constructor-arg index="1">
        <ref bean="djNewsPersister"/>
    </constructor-arg>
</bean>
```

> [!warning] 内部 `<bean>` 的 `id` 不是必须的
> 因为只有当前对象引用它。**如果愿意指定 `id` 也无所谓**（`<bean id="djNewsListener" class="...">`）。
> 内部 `<bean>` 只是**位置上有差异，配置项与其他 `<bean>` 没有任何差别**——它若还依赖其他对象，照常配置即可。

**(5) `<list>`** — 对应 `java.util.List` 及其子类**或数组类型**

```java
// 代码清单4-17
public class MockDemoObject
{
    private List   param1;
    private String[] param2;
    // 相应的 setter 和 getter 方法
}
```
```xml
<property name="param1">
    <list>
        <value>something</value>
        <ref bean="someBeanName"/>
        <bean class="..."/>
    </list>
</property>
<property name="param2">
    <list>
        <value>stringValue1</value>
        <value>stringValue2</value>
    </list>
</property>
```

> [!warning] 不推荐的实践
> `<list>` 内部可以嵌套其他元素、可以像 `param1` 那样**夹杂配置**，但原书明确指出：**"从好的编程实践来说，这样的处理并不恰当，除非你真的知道自己在做什么！"**（此处只为演示。）

**(6) `<set>`** — 对应 `java.util.Set` 或其子类，**无序**

```xml
<!-- 代码清单4-18 -->
<property name="valueSet">
    <set>
        <value>something</value>
        <ref bean="someBeanName"/>
        <bean class="..."/>
        <list>
        </list>
    </set>
</property>
```

> [!warning] 多层嵌套 + 多元素混杂的后果
> 语法上完全允许，但原书警告：**"估计 `ClassCastException` 会很愿意来亲近你，而这跟容器或者配置一点儿关系也没有。"**

**(7) `<map>`** — 对应 `java.util.Map` 或其子类

```xml
<!-- 代码清单4-19 -->
<property name="mapping">
    <map>
        <entry key="strValueKey">
            <value>something</value>
        </entry>
        <entry>
            <key>objectKey</key>
            <ref bean="someObject"/>
        </entry>
        <entry key-ref="lstKey">
            <list>
            </list>
        </entry>
    </map>
</property>
```

- `<map>` 可内嵌**任意多个 `<entry>`**，每个 `<entry>` 需要**一个键和一个值**。
- **指定键**：可用 `<entry>` 的属性 **`key` 或 `key-ref`**，也可用内嵌元素 **`<key>`**——两种等效。`<key>` 内部可使用上述任何元素（从 `<value>` 到复杂 Collection）。
- **指定值**：`<entry>` 内部除 `<key>` 外的其他元素都可用来指定值（还包括 `<props>`）。简单类型/单一引用可直接用 `<entry>` 的 **`value` 或 `value-ref`** 属性。
- **`key` 用于指定简单类型的键，`key-ref` 用于指定对象引用作为键。**

```xml
<!-- 代码清单4-20  简化版的 <map> 配置使用演示 -->
<property name="valueSet">
    <map>
        <entry key="strValueKey" value="something"/>
        <entry key-ref="" value-ref="someObject"/>
        <entry key-ref="lstKey">
            <list>
            </list>
        </entry>
    </map>
</property>
```
> （语料中 `<entry key-ref="">` 为空，疑为 OCR 缺失，原文应为某个 beanName。）

**(8) `<props>`** — 简化/特殊化的 map，对应 `java.util.Properties`

```xml
<!-- 代码清单4-21 -->
<property name="valueSet">
    <props>
        <prop key="author">fujohnwang@gmail.com</prop>
        <prop key="support">support@spring21.cn</prop>
    </props>
</property>
```

- 因为 `Properties` **只能指定 String 类型的键和值**，所以配置简化很多，只有固定格式。
- **`<prop>` 内部没有任何元素可以使用，只能指定字符串**——这由 `java.util.Properties` 的语义决定。

**(9) `<null/>`**

```xml
<!-- 代码清单4-22 -->
<property name="param1">
    <null/>
</property>
<property name="param2">
    <null/>
</property>
```

> [!warning] `<value></value>` 得到的是 `""` 而不是 `null`
> 对 String 类型，若以 `<value></value>` 方式注入，结果是**空字符串**；**要注入 `null` 必须用 `<null/>`**（不限于 String，对象同样适用）。
> 原书吐槽：*"实际上就相当于 `private String param1=null;` ……虽然这里看起来没有太大意义！"*

**4. `depends-on`**

- 场景：**没有通过 `<ref>` 等元素明确指定 A 依赖 B**，但要求容器**在实例化 A 之前首先实例化 B**。
- 典型场景：**拥有静态代码块初始化代码**（如 log4j 的 `DOMConfigurator.configure(...)`）或**数据库驱动注册**之类。

```xml
<bean id="classAInstance" class="...ClassA" depends-on="configSetup"/>
<bean id="configSetup"    class="SystemConfigurationSetup"/>

<!-- 多个依赖用逗号分割 -->
<bean id="classAInstance" class="...ClassA" depends-on="configSetup,configSetup2,..."/>
<bean id="configSetup"    class="SystemConfigurationSetup"/>
<bean id="configSetup2"   class="SystemConfigurationSetup2"/>
```

> [!note] 原书的自我修正
> 举 log4j 在静态代码块中初始化的例子"**在实际系统中其实不是很合适**，因为通常在应用程序的主入口类初始化日志就可以了"——此处主要是给出 `depends-on` 的可能使用场景。

**5. `autowire`**

> [!note] Spring 提供 5 种自动绑定模式：`no`、`byName`、`byType`、`constructor`、`autodetect`

| 模式 | 机制 | 注意 |
|---|---|---|
| **`no`** | **容器默认值**，不采用任何自动绑定，完全依赖手工配置 | `<bean id="beanName" class="..."/>` 与 `<bean ... autowire="no"/>` **等效** |
| **`byName`** | 按**类中声明的实例变量名称**与 XML 中 bean 定义的 **beanName** 匹配 | 需两个条件：① 只指定 `autowire="byName"` 不显式指定依赖；② 被依赖 bean 的 **`id` 必须与类的实例变量名相同**（如 `Foo` 有 `private Bar emphasisAttribute;`，则 bean 的 `id` 必须是 `emphasisAttribute`） |
| **`byType`** | 容器分析当前 bean 的依赖对象类型，到**所有 bean 定义中寻找类型相同者** | 找不到就**不做设置**；**找到多个则容器报错**（"解决不了该选用哪一个"）⇒ **容器只存在一个符合条件的依赖时 byType 才发挥最大作用** |
| **`constructor`** | 针对**构造方法参数的类型**进行自动绑定，**同样属于 byType 类型的绑定** | 匹配的是**构造方法参数类型**而非实例属性类型；找到多个同样报错 |
| **`autodetect`** | **byType 与 constructor 的结合体** | 若对象**拥有默认无参构造方法，优先 byType**；否则用 **constructor**；若 constructor 绑定后还有其他属性未绑定，容器**再用 byType 对剩余属性绑定** |

```java
// 代码清单4-23  constructor 类型自动绑定的使用场景演示
public class Foo
{
    private Bar bar;
    public Foo(Bar arg)
    {
        this.bar = arg;
    }
}
```
```xml
<bean id="foo" class="...Foo" autowire="constructor"/>
<bean id="bar" class="...Bar">
</bean>
```

> [!warning] 自动绑定的两条硬规则
> 1. **手工明确指定的绑定关系总会覆盖自动绑定模式的行为。**
> 2. **自动绑定只应用于"原生类型、String 类型以及 Classes 类型以外"的对象类型**——对"原生类型、String 类型和 Classes 类型"**以及这些类型的数组**应用自动绑定是**无效的**。

**自动绑定 vs 手动明确绑定（原书利弊对照）**

| | 自动绑定 |
|---|---|
| **优点** | ① 某种程度上**有效减少**手动敲入配置信息的工作量；② 某些情况下**为当前对象增加新的依赖关系也不需要改配置**，只要容器中存在相应依赖对象 |
| **缺点** | ① **不如明确依赖关系一目了然**，需要在类定义与配置文件（甚至多个配置文件）之间来回转换才能取得信息；② **某些情况下导致系统行为异常或不可预知**——byType 下新增一个同类型 bean 定义**整个系统就会崩溃**，byName 下把同名 bean 定义的**类型换掉**就会出问题，且都在不经意间发生；③ **可能无法获得某些工具的良好支持**，比如 **Spring IDE** |

> [!note] 原书立场
> "通常情况下，只要有良好的 XML 编辑器支持，我不会介意多敲那几个字符。起码自己可以对整个系统的行为有完全的把握。"
> 另：**`<beans>` 的 `default-autowire` 默认值为 `no`**；要让所有 bean 都用 byType：
> ```xml
> <beans default-autowire="byType">
>     <bean id="..." class="..."/>
> </beans>
> ```

**6. `dependency-check`**

- 用途：对每个 `<bean>` 所依赖的对象做**最终检查**，**主要与自动绑定结合使用**，保证自动绑定完成后确认每个依赖是否按预期注入。
- 4 种检查级别：

| 取值 | 含义 |
|---|---|
| `none` | **不做依赖检查**（默认值；与不指定该属性等效） |
| `simple` | 对**简单属性类型以及相关的 collection** 做依赖检查，**对象引用类型除外** |
| `object` | **只对对象引用类型**依赖进行检查 |
| `all` | `simple` + `object`：简单属性类型、相应 collection **和**所有对象引用类型的依赖全查 |

> [!note] 原书对该功能的评价
> **"总地来说，控制得力的话，这个依赖检查的功能我们基本可以不考虑使用。"** 理由：某些时候用 setter 注入就是为了保留"可设可不设"的灵活性，依赖检查反而添乱——**尤其在手动明确绑定时**。

**7. `lazy-init`**

> [!note] 主要作用对象：ApplicationContext
> 与 BeanFactory 不同，**ApplicationContext 在容器启动时会马上对所有的"singleton 的 bean 定义"进行实例化操作**。这个默认行为通常是好的（**有问题可以在第一时间发现**），但有时出于**容器启动时间**等考虑想改变，就用 `lazy-init`。

```xml
<bean id="lazy-init-bean"     class="..." lazy-init="true"/>
<bean id="not-lazy-init-bean" class="..."/>
<!-- 容器启动时只默认实例化 not-lazy-init-bean -->
```

> [!warning] 延迟初始化会"泡汤"的经典场景
> 仅指定 `lazy-init="true"` **并不意味着容器一定会延迟初始化该 bean**。如果某个**非延迟初始化**的 bean 依赖它，按依赖决定的顺序，容器仍会**先实例化**它：
> ```xml
> <bean id="lazy-init-bean" class="..." lazy-init="true"/>
> <bean id="not-lazy-init-bean" class="...">
>     <property name="propName">
>         <ref bean="lazy-init-bean"/>
>     </property>
> </bean>
> ```
> **要保证 `lazy-init-bean` 一定被延迟初始化，必须保证依赖于它的其他 bean 定义也同样设置为延迟初始化。**

```xml
<!-- 代码清单4-24  通过 <beans> 设置统一的延迟初始化行为 -->
<beans default-lazy-init="true">
    <bean id="lazy-init-bean" class="..."/>
    <bean id="not-lazy-init-bean" class="...">
        <property name="propName">
            <ref bean="lazy-init-bean"/>
        </property>
    </bean>
</beans>
```

##### 4.3.4 继承？我也会！（p50）

**问题**：`SpecificFXNewsProvider extends FXNewsProvider`，二者使用**相同的 `IFXNewsPersister`（`DowJonesNewsPersister`）**。

```java
class SpecificFXNewsProvider extends FXNewsProvider
{
    private IFXNewsListener  newsListener;
    private IFXNewsPersister newPersistener;
}
```

**写法 1（代码清单 4-25）：冗余，且没表现纵向关系** —— 两个 bean 各自重复配置 `newPersistener`。

**写法 2（代码清单 4-26）：用 `parent` 属性继承**

```xml
<bean id="superNewsProvider" class="..FXNewsProvider">
    <property name="newsListener">
        <ref bean="djNewsListener"/>
    </property>
    <property name="newPersistener">
        <ref bean="djNewsPersister"/>
    </property>
</bean>
<bean id="subNewsProvider" parent="superNewsProvider"
      class="..SpecificFXNewsProvider">
    <property name="newsListener">
        <ref bean="specificNewsListener"/>
    </property>
</bean>
```

- `subNewsProvider` 通过 **`parent="superNewsProvider"`** 继承父定义默认值，**只需更改特定属性**，不必全部重定义。

**写法 3（代码清单 4-27）：`parent` + `abstract` ⇒ 配置模板化**

```xml
<bean id="newsProviderTemplate" abstract="true">
    <property name="newPersistener">
        <ref bean="djNewsPersister"/>
    </property>
</bean>
<bean id="superNewsProvider" parent="newsProviderTemplate"
      class="..FXNewsProvider">
    <property name="newsListener">
        <ref bean="djNewsListener"/>
    </property>
</bean>
<bean id="subNewsProvider" parent="newsProviderTemplate"
      class="..SpecificFXNewsProvider">
    <property name="newsListener">
        <ref bean="specificNewsListener"/>
    </property>
</bean>
```

> [!note] `abstract="true"` 的两个含义
> 1. **这个 bean 定义不需要实例化**，只是一个**配置模板**，不对应任何对象——这就是 4.3.2 提到的**可以不指定 `class` 属性的少数场景之一**（当然同时指定 `class` 和 `abstract="true"` 也可以）。
> 2. **容器在初始化对象实例时不会关注 `abstract="true"` 的 bean 定义**——**对 ApplicationContext 尤其重要**，因为它默认启动时实例化所有 bean，**只有标志为 abstract 的 bean 除外**。
> 价值：当多个 bean 定义拥有多个相同默认属性配置时，模板化带来很大便利。

##### 4.3.5 bean的scope（p51）

> [!note] scope 的定义（原书强调"理解词义"优先于"翻译"）
> **scope 用来声明容器中的对象所应该处的限定场景或者说该对象的存活时间**：容器在对象**进入其相应 scope 之前**生成并装配这些对象，在该对象**不再处于这些 scope 的限定之后**，容器通常会**销毁**这些对象。
> 比喻：社会 = 容器，"中学教师"这个类定义初始化后**只能局限在中学这样的场景中**，"中学"就是中学教师的 scope。

**scope 家族与演进**

| scope | 引入版本 | 适用范围 |
|---|---|---|
| `singleton`、`prototype` | **Spring 最初就提供** | 通用 |
| `request`、`session`、`global session` | **Spring 2.0 之后新增** | **只能在 Web 应用中使用**（只有与支持 Web 应用的 ApplicationContext 配合使用才合理） |

> [!note] 指定方式的版本差异（重要）
> ```xml
> <!-- DTD：用 singleton 属性 -->
> <bean id="mockObject1" class="...MockBusinessObject" singleton="false"/>
> <!-- XSD：用 scope 属性 -->
> <bean id="mockObject2" class="...MockBusinessObject" scope="prototype"/>
> ```
> **`scope` 属性只能在 XSD 格式的文档声明中使用。**

**1. `singleton`**

- 标记为 singleton scope 的对象定义，**在 Spring 的 IoC 容器中只存在一个实例**，所有对该对象的引用**共享这个实例**。
- 生命周期：**从容器启动、因第一次被请求而初始化之后，一直存活到容器退出**——与 IoC 容器"几乎"拥有相同的"寿命"。

> [!warning] 不要与 GoF 的 Singleton 模式混淆（原书特别强调）
> | | 保证者 | 保证范围 |
> |---|---|---|
> | Spring 的 `singleton` bean | **容器**保证 | **同一个容器中**只存在一个共享实例 |
> | GoF [[单例模式]] Singleton 模式 | 模式自身保证 | **同一个 Classloader 中**只存在一个该类型实例 |

**singleton 的两个特性**

| 维度 | 说明 | 比喻 |
|---|---|---|
| **对象实例数量** | 一个容器中只存在一个共享实例，所有依赖都引用这一单一实例 | 每个幼儿园都有**一个滑梯**，小朋友们**共同使用**这一个滑梯 ⇒ 对幼儿园容器来说，**滑梯就是一个 singleton 的 bean** |
| **对象存活时间** | 从容器启动 / 第一次被请求而实例化开始，**只要容器不销毁或退出就一直存活** | — |

> [!info] 建议复习原书图表：第 51 页 - 图 4-5（singleton scope，引自 Spring 参考文档）
> 核心结论：**同一共享实例会被注入到每一个协作对象中**——所有协作者拿到的是同一个对象引用，因此 singleton bean 必须是**无状态或状态可共享**的。

**不指定 scope 时 singleton 是默认值**，以下三种配置效果相同：
```xml
<!-- DTD or XSD -->
<bean id="mockObject1" class="...MockBusinessObject"/>
<!-- DTD -->
<bean id="mockObject1" class="...MockBusinessObject" singleton="true"/>
<!-- XSD -->
<bean id="mockObject1" class="...MockBusinessObject" scope="singleton"/>
```

**2. `prototype`**

- 容器在接到该类型对象的请求时，**每次都重新生成一个新的对象实例**给请求方。
- **只要准备完毕并且对象实例返回给请求方之后，容器就不再拥有当前返回对象的引用**——请求方**自己负责后继生命周期的管理，包括销毁**。容器"任由这个对象实例自生自灭"。

> [!info] 建议复习原书图表：第 52 页 - 图 4-6（prototype scope，引自 Spring 参考文档）
> 核心结论：**协作对象每次都会引用一个全新创建的 prototype 类型的对象实例**——`accountDao` 声明为 prototype 后，每个注入它的 bean 拿到的都是不同实例。

**幼儿园分苹果的比喻（记牢这个）**

| scope | 分苹果的结果 |
|---|---|
| `prototype` | 每个小朋友领到**一个新的苹果**，发完之后容器不管了——"**吃完后要记得把果核扔到果皮箱哦**"（= 请求方负责销毁） |
| `singleton` | **所有小朋友共吃一个苹果**——第一个咬一口，下一个吃多少不知道，**吃到只剩果核时下一个小朋友肯定要哭鼻子** |

> [!note] 什么时候该用 prototype
> **请求方不能共享使用的对象类型**，通常是**有状态的**对象，比如**保存每个顾客信息的对象**。
> 两种写法等效：
> ```xml
> <!-- DTD -->
> <bean id="mockObject1" class="...MockBusinessObject" singleton="false"/>
> <!-- XSD -->
> <bean id="mockObject1" class="...MockBusinessObject" scope="prototype"/>
> ```

**3. `request`、`session` 和 `global session`**

> [!warning] 只能用 `scope` 属性指定这三种
> 也就是说，**不得不使用基于 XSD 文档声明的 XML 配置文件格式**。
> 它们是 Spring 2.0 之后新增，只适用于 Web 应用，通常与 **`XmlWebApplicationContext`** 共同使用。

| scope | 配置示例 | 语义 |
|---|---|---|
| `request` | `<bean id="requestProcessor" class="...RequestProcessor" scope="request"/>` | `XmlWebApplicationContext` **为每个 HTTP 请求创建一个全新的 `RequestProcessor`**，请求结束后生命周期即告结束。同时 10 个 HTTP 请求 ⇒ **10 个全新的、互不干扰的实例**。**从不是很严格的意义上说，request 可以看作 prototype 的一种特例**（场景更具体，语义差不多） |
| `session` | `<bean id="userPreferences" class="com.foo.UserPreferences" scope="session"/>` | 容器**为每个独立的 session 创建属于自己的全新 `UserPreferences` 实例**。与 request 相比，**除存活时间可能更长外没什么差别**。放到 session 中最普遍的信息是**用户登录信息** |
| `global session` | `<bean id="userPreferences" class="com.foo.UserPreferences" scope="globalSession"/>` | **只有应用在基于 portlet 的 Web 应用程序中才有意义**，映射到 **portlet 的 global 范围的 session**；若在**普通基于 servlet 的 Web 应用**中使用，容器**会将其作为普通的 session 类型的 scope 对待** |

**4. 自定义 scope 类型**

- Spring 2.0 之后容器提供了 **scope 的扩展点**。
- **默认的 `singleton` 和 `prototype` 是硬编码到代码中的**；而 **`request`、`session`、`global session` 和自定义 scope 属于可扩展的 scope 行列**，它们都实现了 **`org.springframework.beans.factory.config.Scope`** 接口：

```java
public interface Scope {
    Object get(String name, ObjectFactory objectFactory);
    Object remove(String name);
    void registerDestructionCallback(String name, Runnable callback);
    String getConversationId();
}
```

- 实现自己的 scope：**`get` 和 `remove` 方法必须实现**，其余非必须。

```java
// 代码清单4-28  自定义的 ThreadScope 的定义
public class ThreadScope implements Scope {
    private final ThreadLocal threadScope = new ThreadLocal() {
        protected Object initialValue() {
            return new HashMap();
        }
    };
    public Object get(String name, ObjectFactory objectFactory) {
        Map scope = (Map) threadScope.get();
        Object object = scope.get(name);
        if(object==null) {
            object = objectFactory.getObject();
            scope.put(name, object);
        }
        return object;
    }
    public Object remove(String name) {
        Map scope = (Map) threadScope.get();
        return scope.remove(name);
    }
    public void registerDestructionCallback(String name, Runnable callback) {
    }
}
```
> （更多 Scope 实例参见同一站点的文章 *"More fun with Spring scopes"*，其中提到 **`PageScope`** 的实现。）

**注册自定义 scope 的两种方式**

```java
// ① 编码方式：ConfigurableBeanFactory#registerScope
void registerScope(String scopeName, Scope scope);

Scope threadScope = new ThreadScope();
beanFactory.registerScope("thread", threadScope);
```

```xml
<!-- ② 配置方式：CustomScopeConfigurer（它是一个 BeanFactoryPostProcessor） -->
<!-- 代码清单4-29  使用 CustomScopeConfigurer 注册自定义 scope -->
<bean class="org.springframework.beans.factory.config.CustomScopeConfigurer">
    <property name="scopes">
        <map>
            <entry key="thread" value="com.foo.ThreadScope"/>
        </map>
    </property>
</bean>
```

- `registerScope` 的参数：`scopeName` = bean 定义中可用的名称（如 Spring 自带的 `request`/`session`）；`scope` = Scope 实现类实例。
- **ApplicationContext 可以自动识别并加载 `BeanFactoryPostProcessor`**，所以在 ApplicationContext 中可以直接用 `CustomScopeConfigurer` 在配置文件里注册。

```xml
<bean id="beanName" class="..." scope="thread">
    <aop:scoped-proxy/>
</bean>
```

> [!note] `<aop:scoped-proxy/>` 的作用（此处只提概念，详见 AOP 部分）
> **使用了自定义 scope 的 bean 定义，需要该元素来为其在合适的时间创建和销毁相应的代理对象实例**；对 `request`、`session`、`global session` 来说**也是如此**。

##### 4.3.6 工厂方法与FactoryBean（p56）

**问题背景**

```java
// 代码清单4-30  依赖于某一 BarInterface 接口的 Foo 类定义
public class Foo
{
    private BarInterface barInstance;
    public Foo()
    {   // 我们应该避免这样做
        // instance = new BarInterfaceImpl();
    }
    // ...
}
```

- 强调"面向接口编程"的同时有个死角：总归需要一种方式把**声明依赖接口的对象**与**接口实现类**关联起来。
- 类是我们自己设计的 ⇒ 可以用依赖注入解耦；**但依赖第三方库时**，接口与实现类的耦合需要**其他方式**避免 ⇒ **工厂方法（Factory Method）模式**。

```java
// 代码清单4-31  使用了工厂方法模式的 Foo 类可能定义
public class Foo
{
    private BarInterface barInterface;
    public Foo()
    {
        // barInterface = BarInterfaceFactory.getInstance();
        // 或者
        // barInterface = new BarInterfaceFactory().getInstance();
    }
}
```

> [!tip] 工厂方法模式的价值
> 主体对象**只依赖工厂类**；具体实现类有变更时**只变更工厂类，主体对象不需要做任何变动**。
> Spring 的 IoC 容器对此提供了集成支持——我们要做的只是**把工厂类返回的具体接口实现类注入给主体对象**。

**1. 静态工厂方法（Static Factory Method）**

```java
public class StaticBarInterfaceFactory
{
    public static BarInterface getInstance()
    {
        return new BarInterfaceImpl();
    }
}
```

```xml
<bean id="foo" class="...Foo">
    <property name="barInterface">
        <ref bean="bar"/>
    </property>
</bean>
<bean id="bar" class="...StaticBarInterfaceFactory" factory-method="getInstance"/>
```

> [!note] 语义（核心考点）
> - **`class` 指定静态工厂方法类，`factory-method` 指定工厂方法名称**。
> - 容器调用该静态方法并返回**方法调用后的结果**，即 `BarInterfaceImpl` 的实例。
> - ⇒ **为 `foo` 注入的 `bar` 实际上是 `BarInterfaceImpl` 的实例（方法调用的结果），而不是静态工厂方法类 `StaticBarInterfaceFactory` 本身**。
> - **工厂方法类的类型与工厂方法返回的类型没有必然的相同关系**。

**带参数的静态工厂方法**

```java
public class StaticBarInterfaceFactory
{
    public static BarInterface getInstance(Foobar foobar)
    {
        return new BarInterfaceImpl(foobar);
    }
}
```

```xml
<!-- 代码清单4-32  使用 <constructor-arg> 调用含有参数的工厂方法 -->
<bean id="foo" class="...Foo">
    <property name="barInterface">
        <ref bean="bar"/>
    </property>
</bean>
<bean id="bar" class="...StaticBarInterfaceFactory" factory-method="getInstance">
    <constructor-arg>
        <ref bean="foobar"/>
    </constructor-arg>
</bean>
<bean id="foobar" class="...FooBar"/>
```

> [!warning] 易混淆点（原书特别提示）
> 针对静态工厂方法实现类的 bean 定义，**`<constructor-arg>` 传入的是「工厂方法的参数」，而不是静态工厂方法实现类的构造方法的参数**（该类也没有提供显式的构造方法）。

**2. 非静态工厂方法（Instance Factory Method）**

```java
public class NonStaticBarInterfaceFactory
{
    public BarInterface getInstance()
    {
        return new BarInterfaceImpl();
    }
}
```

```xml
<bean id="foo" class="...Foo">
    <property name="barInterface">
        <ref bean="bar"/>
    </property>
</bean>
<bean id="barFactory" class="...NonStaticBarInterfaceFactory"/>
<bean id="bar" factory-bean="barFactory" factory-method="getInstance"/>
```

| | 静态工厂方法 | 非静态工厂方法 |
|---|---|---|
| 指定工厂来源 | **`class`** 属性指定工厂方法所在**类的类型** | **`factory-bean`** 属性指定**工厂类实例**（工厂类自身作为一个正常 bean 注册） |
| 指定方法名 | `factory-method` | `factory-method`（**相同**） |
| 传参 | `<constructor-arg>` | `<constructor-arg>`（**处理方式相似**） |

**3. `FactoryBean`**

> [!warning] 别把 FactoryBean 和 BeanFactory 搞混（原书明确提示）
> **`FactoryBean`，其主语是 Bean，定语为 Factory**——它本身与其他注册到容器的对象一样**只是一个 Bean**，只不过**这种类型的 Bean 本身就是生产对象的工厂（Factory）**。

**什么时候用 `FactoryBean`**

1. 某些对象的**实例化过程过于烦琐，通过 XML 配置过于复杂**，宁愿用 Java 代码完成实例化；
2. 某些**第三方库不能直接注册到 Spring 容器**。

> 此时实现 `org.springframework.beans.factory.FactoryBean` 接口给出自己的对象实例化逻辑。**不使用 FactoryBean 而自己实现工厂方法类也可以**，但 **FactoryBean 是 Spring 提供的"制式装备"**。

```java
public interface FactoryBean {
    Object getObject() throws Exception;
    Class  getObjectType();
    boolean isSingleton();
}
```

| 方法 | 语义 |
|---|---|
| `getObject()` | **返回该 FactoryBean "生产"的对象实例**——你需要在这里给出自己的对象实例化逻辑 |
| `getObjectType()` | 仅返回 `getObject()` 所返回对象的类型；**如果预先无法确定，返回 `null`** |
| `isSingleton()` | 表明 `getObject()` 所"生产"的对象**是否要以 singleton 形式存在于容器中**；是则 `true`，否则 `false` |

```java
// 代码清单4-33  NextDayDateFactoryBean 的定义代码（想每次得到的日期都是第二天）
import org.joda.time.DateTime;
import org.springframework.beans.factory.FactoryBean;
public class NextDayDateFactoryBean implements FactoryBean {
```

```java
    public Object getObject() throws Exception {
        return new DateTime().plusDays(1);
    }
    public Class getObjectType() {
        return DateTime.class;
    }
    public boolean isSingleton() {
        return false;
    }
}
```

**使用 `FactoryBean`（配置上看不出与平常的 bean 定义有何不同）**

```xml
<bean id="nextDayDateDisplayer" class="...NextDayDateDisplayer">
    <property name="dateOfNextDay">
        <ref bean="nextDayDate"/>
    </property>
</bean>
<bean id="nextDayDate" class="...NextDayDateFactoryBean">
</bean>
```

```java
public class NextDayDateDisplayer
{
    private DateTime dateOfNextDay;
    // 相应的 setter 方法
    // ...
}
```

> [!note] FactoryBean 的"魔力"（核心考点）
> `NextDayDateDisplayer` 声明的依赖 `dateOfNextDay` 类型是 **`DateTime`，而不是 `NextDayDateFactoryBean`**。
> ⇒ **FactoryBean 类型的 bean 定义，通过正常的 id 引用，容器返回的是 FactoryBean 所"生产"的对象类型，而非 FactoryBean 实现本身。**
> 如果**一定要取得 FactoryBean 本身**，可以在 bean 定义的 id 前加前缀 **`&`**。

```java
// 代码清单4-34  使用 & 获取 FactoryBean 的实例演示
Object nextDayDate = container.getBean("nextDayDate");
assertTrue(nextDayDate instanceof DateTime);
Object factoryBean = container.getBean("&nextDayDate");
assertTrue(factoryBean instanceof FactoryBean);
assertTrue(factoryBean instanceof NextDayDateFactoryBean);
Object factoryValue = ((FactoryBean)factoryBean).getObject();
assertTrue(factoryValue instanceof DateTime);
assertNotSame(nextDayDate, factoryValue);
assertEquals(((DateTime) nextDayDate).getDayOfYear(), ((DateTime) factoryValue).getDayOfYear());
```

> [!note] 记住 `BeanFactory` 里的这个常量
> 代码清单 4-1 中 `BeanFactory` 接口定义的 **`String FACTORY_BEAN_PREFIX = "&"`**（语料中该行常量值缺失，实际就是 `"&"`）——它就是上面 `&` 前缀的来源。

**Spring 容器内部常见的 FactoryBean 实现**：`JndiObjectFactoryBean`、`LocalSessionFactoryBean`、`SqlMapClientFactoryBean`、`ProxyFactoryBean`、`TransactionProxyFactoryBean`。

##### 4.3.7 偷梁换柱之术（p61）

> [!tip] 标题含义
> 讲的是 **方法注入（Method Injection）** 与 **方法替换（Method Replacement）**——两个 Spring 容器较为独特的功能特性。

**引子：prototype 在容器中的使用"陷阱"**

```java
// 代码清单4-35  MockNewsPersister 的定义以及相关配置
public class MockNewsPersister implements IFXNewsPersister {
    private FXNewsBean newsBean;
    public void persistNews(FXNewsBean bean) {
        persistNewes();
    }
    public void persistNews()
    {
        System.out.println("persist bean:"+getNewsBean());
    }
    public FXNewsBean getNewsBean() {
        return newsBean;
    }
    public void setNewsBean(FXNewsBean newsBean) {
        this.newsBean = newsBean;
    }
}
```
```xml
<bean id="newsBean" class="..domain.FXNewsBean" singleton="false">
</bean>
<bean id="mockPersister" class="..impl.MockNewsPersister">
    <property name="newsBean">
        <ref bean="newsBean"/>
    </property>
</bean>
```

```java
BeanFactory container = new XmlBeanFactory(new ClassPathResource(...));
MockNewsPersister persister = (MockNewsPersister)container.getBean("mockPersister");
persister.persistNews();
persister.persistNews();
```

**实际输出（反直觉！）**

```
persist bean:..domain.FXNewsBean@1662dc8
persist bean:..domain.FXNewsBean@1662dc8
```

> [!warning] 为什么 prototype 失效了（必考陷阱）
> 问题**不出在 FXNewsBean 的 scope 类型**，而**出在实例的取得方式上**。
> 容器把一个 FXNewsBean 实例注入 `MockNewsPersister` 之后，**`MockNewsPersister` 就一直持有这个实例的引用**；虽然每次都调用 `getNewsBean()`，但返回的都是**第一次注入的那个实例**。
> ⇒ **第一次注入后，`MockNewsPersister` 再也没有重新向容器申请新的实例**，容器自然也不会重新注入。
> 解决关键：**保证 `getNewsBean()` 每次从容器中取得新实例，而不是返回其持有的单一实例。**

**1. 方法注入**

方法声明必须符合的规格定义：

```
<public|protected> [abstract] <return-type> theMethodName(no-arguments);
```

- 该方法**必须能够被子类实现或者覆写**，因为**容器会为要进行方法注入的对象使用 CGLIB 动态生成一个子类实现，从而替代当前对象**。

```xml
<bean id="newsBean" class="..domain.FXNewsBean" singleton="false">
</bean>
<bean id="mockPersister" class="..impl.MockNewsPersister">
    <lookup-method name="getNewsBean" bean="newsBean"/>
</bean>
```

- **`<lookup-method>` 的 `name` 属性指定需要注入的方法名，`bean` 属性指定需要注入的对象**。当 `getNewsBean` 被调用时，容器**每次返回一个新的 FXNewsBean 类型实例**。

```
persist bean:..domain.FXNewsBean@18aaa1e
persist bean:..domain.FXNewsBean@a6aeed
```

> [!note] 原书的三点提示
> 1. **FXNewsBean 的取得实际上可以在相应方法中按需要自行实例化**，而不一定非要注册到容器中——此处只是为了引入 prototype 的使用"陷阱"及方法注入功能。
> 2. 最终输出的对象引用数字**不一定与书中相同**，只需关注**每次同时输出的结果是否相同**即可说明问题。
> 3. 语料中 `< lookup -me thod ...>` 的空格系 OCR 产物，正确写法是 `<lookup-method .../>`。

**2. 殊途同归（另外两种解决方式）**

**(a) 使用 `BeanFactoryAware` 接口**

```java
public interface BeanFactoryAware {
    void setBeanFactory(BeanFactory beanFactory) throws BeansException;
}
```
- 容器在实例化实现了该接口的 bean 的过程中，**会自动将容器本身注入该 bean**。

```java
// 代码清单4-36  实现了 BeanFactoryAware 接口的 MockNewsPersister 及相关配置
public class MockNewsPersister implements IFXNewsPersister,BeanFactoryAware {
    private BeanFactory beanFactory;
    public void setBeanFactory(BeanFactory bf) throws BeansException {
        this.beanFactory = bf;
    }
    public void persistNews(FXNewsBean bean) {
        persistNews();
    }
    public void persistNews()
    {
        System.out.println("persist bean:"+getNewsBean());
    }
    public FXNewsBean getNewsBean() {
        return beanFactory.getBean("newsBean");
    }
}
```
```xml
<bean id="newsBean" class="..domain.FXNewsBean" singleton="false">
</bean>
<bean id="mockPersister" class="..impl.MockNewsPersister">
</bean>
```
```
persist bean:..domain.FXNewsBean@121cc40
persist bean:..domain.FXNewsBean@1e893df
```
> 原书结论：**方法注入动态生成的子类，完成的是与以上类似的逻辑，只不过实现细节上不同而已。**

> [!warning] 代价
> 让业务对象实现 `BeanFactoryAware` ⇒ **业务对象与 Spring 容器 API 直接耦合**（侵入性）。若只为了豁免这一次耦合，方法注入更干净。

**(b) 使用 `ObjectFactoryCreatingFactoryBean`**

- 它是 Spring 提供的一个 **`FactoryBean`** 实现，**返回一个 `ObjectFactory` 实例**；该 `ObjectFactory` 可以为我们返回容器管理的相关对象。
- **`ObjectFactoryCreatingFactoryBean` 实现了 `BeanFactoryAware` 接口**，它返回的 `ObjectFactory` 只是特定于与 Spring 容器交互的一个实现。
- 好处：**隔离了客户端对象对 `BeanFactory` 的直接引用**。

```java
// 代码清单4-37  使用 ObjectFactory 的 MockNewsPersister 定义
public class MockNewsPersister implements IFXNewsPersister {
    private ObjectFactory newsBeanFactory;
    public void persistNews(FXNewsBean bean) {
        persistNews();
    }
    public void persistNews()
    {
        System.out.println("persist bean:"+getNewsBean());
    }
    public FXNewsBean getNewsBean() {
        return newsBeanFactory.getObject();
    }
    public void setNewsBeanFactory(ObjectFactory newsBeanFactory) {
        this.newsBeanFactory = newsBeanFactory;
    }
}
```
```xml
<!-- 代码清单4-38  使用 ObjectFactoryCreatingFactoryBean 的相关配置 -->
<bean id="newsBean" class="..domain.FXNewsBean" singleton="false">
</bean>
<bean id="newsBeanFactory" class="org.springframework.beans.factory.config.
                                  ObjectFactoryCreatingFactoryBean">
    <property name="targetBeanName">
        <idref bean="newsBean"/>
    </property>
</bean>
<bean id="mockPersister" class="..impl.MockNewsPersister">
    <property name="newsBeanFactory">
        <ref bean="newsBeanFactory"/>
    </property>
</bean>
```
```
persist bean:..domain.FXNewsBean@ecd7e
persist bean:..domain.FXNewsBean@1d520c4
```

> [!tip] 替代方案
> 也可以使用 **`ServiceLocatorFactoryBean`** 代替 `ObjectFactoryCreatingFactoryBean`——**它可以让我们自定义工厂接口，而不用非要使用 Spring 的 `ObjectFactory`**。

**3. 方法替换**

> [!note] 方法注入 vs 方法替换
> - **方法注入**：通过相应方法为主体对象**注入依赖对象**（关注"返回值"）。
> - **方法替换**：在**方法实现层面**，用新的方法实现**覆盖掉原来某个方法的实现逻辑**。**基本上可以认为，方法替换可以帮助我们实现简单的方法拦截功能**——"我们现在可是在不知不觉中迈上了 AOP 的大道哦！"

**步骤 1：实现 `MethodReplacer`**

```java
// 代码清单4-39  FXNewsProviderMethodReplacer 类的定义
public class FXNewsProviderMethodReplacer implements MethodReplacer {
    private static final transient Log logger =
        LogFactory.getLog(FXNewsProviderMethodReplacer.class);
    public Object reimplement(Object target, Method method, Object[] args)
    throws Throwable {
        logger.info("before executing method["+method.getName()+
        "] on Object["+target.getClass().getName()+"].");
        System.out.println("sorry,We will do nothing this time.");
        logger.info("end of executing method["+method.getName()+
        "] on Object["+target.getClass().getName()+"].");
        return null;
    }
}
```

**步骤 2：用 `<replaced-method>` 配置**

```xml
<!-- 代码清单4-40  FXNewsProvider 中使用方法替换的相关配置 -->
<bean id="djNewsProvider" class="..FXNewsProvider">
    <constructor-arg index="0">
        <ref bean="djNewsListener"/>
    </constructor-arg>
    <constructor-arg index="1">
        <ref bean="djNewsPersister"/>
    </constructor-arg>
    <replaced-method name="getAndPersistNews" replacer="providerReplacer">
    </replaced-method>
</bean>
<bean id="providerReplacer" class="..FXNewsProviderMethodReplacer">
</bean>
<!-- 其他 bean 配置 -->
```

**实际输出**

```
771 [main] INFO ..FXNewsProviderMethodReplacer
-before executing method[getAndPersistNews]
on Object[..FXNewsProvider$$EnhancerByCGLIB$$3fa709d3].
sorry,We will do nothing this time.
771 [main] INFO ..FXNewsProviderMethodReplacer
-end of executing method[getAndPersistNews]
on Object[..FXNewsProvider$$EnhancerByCGLIB$$3fa709d3].
```

> [!note] 从输出能读出的两个事实
> 1. 类名变成 `..FXNewsProvider$$EnhancerByCGLIB$$3fa709d3` ⇒ **方法替换同样是通过 CGLIB 生成子类实现的**。
> 2. 原有 `getAndPersistNews` 逻辑被**完全替换**，现在"基本上什么也没做"。

> [!warning] 原书的两点告诫
> 1. **"这里只是为了演示方法替换的功能，不要真的这么做。要使用也要用在好的地方。"**
> 2. **这种方式刚引入的时候执行效率不是很高**；"当你充分了解并应用 Spring AOP 之后，我想你也不会再回头求助这个特色功能。"
> 3. 如果要替换的方法**存在参数**，或对象**存在多个重载方法**，可以在 `<replaced-method>` 内部通过 **`<arg-type>`** 明确指定将要替换的方法参数类型。

#### 4.4 容器背后的秘密（p66）

> [!abstract] 本节主线
> 从"会用"到"懂原理"。Spring 容器实现**分为两个阶段**：**容器启动阶段**（收集对象管理信息）与 **Bean 实例化阶段**（用生产线生产产品）。
> 记忆锚点：**"第一阶段只是根据图纸装配生产线，第二阶段就是使用装配好的生产线来生产具体的产品。"**

> [!info] 建议复习原书图表：第 65 页 - 图 4-7（"Mag1c Happens Here"，摘自 Spring 官方参考文档）
> 核心结论：容器内部被简化成一个"黑匣子"，标注 *Magic Happens Here*——本节的目的就是打开这个黑匣子。

##### 4.4.1 "战略性观望"（p66）

- 容器以某种方式加载 **Configuration Metadata**（通常是 XML），据此绑定整个系统的对象，最终组装成可用的轻量级容器应用系统。
- **两个阶段**（图 4-8）：**容器启动阶段** + **Bean 实例化阶段**。Spring 在这两个阶段**都加入了相应的容器扩展点**，以便加入自定义扩展逻辑。

**1. 容器启动阶段**

1. 通过某种途径**加载 Configuration MetaData**；
2. 除代码方式较直接外，大部分情况容器依赖 **`BeanDefinitionReader`** 对 Configuration MetaData **进行解析和分析**；
3. 将分析后的信息**编组为相应的 `BeanDefinition`**；
4. 把这些保存了 bean 定义必要信息的 `BeanDefinition` **注册到相应的 `BeanDefinitionRegistry`** ⇒ 容器启动工作完成。

> [!info] 建议复习原书图表：第 66 页 - 图 4-9（XML 配置信息到 BeanDefinition 的映射）
> 核心结论：XML 中的 `<bean id=".." class="..">` **最终被映射成一个 `BeanDefinition` 对象**——配置只是"信息的载体"，容器内部真正操作的是 `BeanDefinition`。
> 该阶段的工作是**准备性的**，重点更加侧重于**对象管理信息的收集**；一些验证性或辅助性工作也可以在此完成。

**2. Bean 实例化阶段**

- 触发条件：**请求方通过容器的 `getBean` 方法明确请求某个对象**，或者**因依赖关系容器需要隐式调用 `getBean` 方法**。
- 流程：容器**首先检查所请求的对象之前是否已经初始化** → 没有则根据注册的 `BeanDefinition` 所提供的信息**实例化被请求对象并为其注入依赖** → 若该对象**实现了某些回调接口，也会根据回调接口的要求装配它** → 装配完毕后**立即返回请求方使用**。

##### 4.4.2 插手"容器的启动"（p67）

> [!note] `BeanFactoryPostProcessor` 是什么
> 容器扩展机制：**允许我们在容器实例化相应对象之前，对注册到容器的 `BeanDefinition` 所保存的信息做相应的修改**。
> 相当于**在容器实现的第一阶段最后加入一道工序**——修改 bean 定义的某些属性、为 bean 定义增加其他信息等。

- 接口：**`org.springframework.beans.factory.config.BeanFactoryPostProcessor`**。
- 一个容器可能拥有多个 `BeanFactoryPostProcessor`，此时实现类**可以同时实现 `org.springframework.core.Ordered` 接口**，以保证按预先设定的顺序执行（**如果顺序紧要的话**）。
- Spring 已提供几个现成实现，所以大多时候**很少自己去实现**。常用的两个：`PropertyPlaceholderConfigurer`、`PropertyOverrideConfigurer`；另有 `CustomEditorConfigurer` 用于注册自定义 `PropertyEditor`。

> [!warning] 两种容器的应用方式不同（必考）
> | 容器 | 如何应用 BeanFactoryPostProcessor |
> |---|---|
> | **BeanFactory** | **必须手动编码应用**（容器不会自动识别） |
> | **ApplicationContext** | **自动识别配置文件中的 BeanFactoryPostProcessor 并应用**，只需在 XML 中把它配置成一个 bean 即可 |

```java
// 代码清单4-41  手动装配 BeanFactory 使用的 BeanFactoryPostProcessor
// 声明将被后处理的 BeanFactory 实例
ConfigurableListableBeanFactory beanFactory = new XmlBeanFactory(new ClassPathResource("..."));
// 声明要使用的 BeanFactoryPostProcessor
PropertyPlaceholderConfigurer propertyPostProcessor = new PropertyPlaceholderConfigurer();
propertyPostProcessor.setLocation(new ClassPathResource("..."));
// 执行后处理操作
propertyPostProcessor.postProcessBeanFactory(beanFactory);
```
```xml
<!-- 代码清单4-42  通过 ApplicationContext 使用 BeanFactoryPostProcessor -->
<beans>
    <bean class="org.springframework.beans.factory.config.PropertyPlaceholderConfigurer">
        <property name="locations">
            <list>
                <value>conf/jdbc.properties</value>
                <value>conf/mail.properties</value>
            </list>
        </property>
    </bean>
</beans>
```

**1. `PropertyPlaceholderConfigurer`（占位符）**

- 目的：**不想将系统管理相关的信息（数据库连接、邮件服务器等）同业务对象配置混杂到 XML 中**，以免部署/维护期间因改动繁杂的 XML 而出现问题 ⇒ 单独放到 properties 文件。
- 机制：允许在 XML 中使用**占位符（Placeholder）** `${...}`，并把占位符所代表的资源单独配置到 properties 文件中加载。

```xml
<!-- 代码清单4-43  使用了占位符的数据源配置 -->
<bean id="dataSource" class="org.apache.commons.dbcp.BasicDataSource"
      destroy-method="close">
    <property name="url">
        <value>${jdbc.url}</value>
    </property>
    <property name="driverClassName">
        <value>${jdbc.driver}</value>
    </property>
    <property name="username">
        <value>${jdbc.username}</value>
    </property>
    <property name="password">
        <value>${jdbc.password}</value>
    </property>
    <property name="testOnBorrow">
        <value>true</value>
    </property>
    <property name="testOnReturn">
        <value>true</value>
    </property>
    <property name="testWhileIdle">
        <value>true</value>
    </property>
    <property name="minEvictableIdleTimeMillis">
        <value>180000</value>
    </property>
    <property name="timeBetweenEvictionRunsMillis">
        <value>360000</value>
    </property>
    <property name="validationQuery">
        <value>SELECT 1</value>
    </property>
    <property name="maxActive">
        <value>100</value>
    </property>
</bean>
```

```properties
jdbc.url=jdbc:mysql://server/MAIN?useUnicode=true&characterEncoding=ms932&
failOverReadOnly=false&roundRobinLoadBalance=true
jdbc.driver=com.mysql.jdbc.Driver
jdbc.username=your username
jdbc.password=your password
```

> [!note] 时机（核心考点）
> 当 BeanFactory 在第一阶段加载完成所有配置信息时，**BeanFactory 中保存的对象属性信息还只是以占位符的形式存在**（如 `${jdbc.url}`）。当 `PropertyPlaceholderConfigurer` 作为 `BeanFactoryPostProcessor` 被应用时，它**用 properties 配置文件中的信息替换相应 BeanDefinition 中占位符所表示的属性值**。**进入第二阶段实例化 bean 时，属性值就是最终替换完成的了。**

> [!note] `PropertyPlaceholderConfigurer` 还会检查 `System` 的 Properties
> 不单从配置的 properties 文件加载，**同时还会检查 Java 的 `System` 类中的 Properties**，可通过 `setSystemPropertiesMode()` / `setSystemPropertiesModeName()` 控制：

| 模式 | 含义 |
|---|---|
| `SYSTEM_PROPERTIES_MODE_FALLBACK` | **默认模式**——properties 文件中找不到相应配置项时，到 `System` 的 Properties 中查找 |
| `SYSTEM_PROPERTIES_MODE_NEVER` | 不检查 System 的 Properties |
| `SYSTEM_PROPERTIES_MODE_OVERRIDE` | 覆盖 System 的 Properties |

**2. `PropertyOverrideConfigurer`（覆盖替换）**

- 原书比喻：`PropertyPlaceholderConfigurer` 做的是"**明事**"（占位符明确表明 property 与 properties 配置项的对应关系）；`PropertyOverrideConfigurer` 做的有点儿"**神不知鬼不觉**"。
- 作用：可以对容器中**任何你想处理的 bean 定义的 property 信息进行覆盖替换**。

```properties
# pool-adjustment.properties
dataSource.minEvictableIdleTimeMillis=1000
dataSource.maxActive=50
```
```xml
<bean class="org.springframework.beans.factory.config.PropertyOverrideConfigurer">
    <property name="location" value="pool-adjustment.properties"/>
</bean>
```

> [!warning] 三个关键规则
> 1. **配置规则：`beanName.propertyName=value`**——键以 XML 中 bean 定义的 **beanName**（通常是 `id` 指定的值）开头，后面跟被覆盖的 property 名称。
> 2. **这种覆盖替换对于 bean 定义来说是透明的**——只看 XML 根本看不出哪个 bean 的哪个 property 会被覆盖，只有查看 properties 文件才知道。
> 3. **多个 `PropertyOverrideConfigurer` 对同一 bean 的同一 property 处理时，最后一个将会生效**；**properties 中没有提供的配置项继续使用原来 XML 中的默认值**。
> 4. 加密/解密：`PropertyResourceConfigurer`（两者的父类）提供 **`protected` 方法 `convertPropertyValue`**，允许子类覆盖，对配置项做转换（如解密后再覆盖）。

**3. `CustomEditorConfigurer`（类型转换）**

- 与另两者不同：**它是另一种类型的 `BeanFactoryPostProcessor`，只是辅助性地将后期会用到的信息注册到容器，对 `BeanDefinition` 没有做任何变动**。

> [!note] 为什么需要它
> XML（或 properties 等媒介）记载的**都是 String 类型**——容器从 XML 读取的都是字符串，而最终应用程序由**各种类型的对象**构成。要完成 **String → 具体对象**的转换，就需要转换规则相关的信息，`CustomEditorConfigurer` 就是用来传达这些信息的。

- Spring 内部通过 **JavaBean 的 `PropertyEditor`** 完成 String 到其他类型的转换。
- 容器采用 JavaBean 框架内**默认的 PropertyEditor 搜寻逻辑**，从而继承了对**原生类型**以及 **`java.lang.String`、`java.awt.Color`、`java.awt.Font`** 等类型的转换支持。
- Spring 自身实现的 PropertyEditor **大部分位于 `org.springframework.beans.propertyeditors` 包下**：

| PropertyEditor | 功能 |
|---|---|
| `StringArrayPropertyEditor` | 将符合 **CSV 格式**的字符串转换成 `String[]`，**默认以逗号分隔**，可指定自定义分隔符。`ByteArrayPropertyEditor`、`CharArrayPropertyEditor` 属类似功能 |
| `ClassEditor` | 根据 String 类型的 class 名称直接转换成相应 `Class` 对象（相当于 `Class.forName(String)`）；可用 `String[]` 形式传入以达成与 `ClassArrayEditor` 同样的目的 |
| `FileEditor` | 对应 `java.io.File`；同属资源定位的还有 `InputStreamEditor`、`URLEditor` |
| `LocaleEditor` | 针对 `java.util.Locale` |
| `PatternEditor` | 针对 **Java SE 1.4 之后**才引入的 `java.util.regex.Pattern` |

> 以上这些**容器通常会默认加载使用**，所以即使不告诉容器如何转换，也能正确工作。**只有当指定类型不在其中时，才需要给出自定义 `PropertyEditor` 并通过 `CustomEditorConfigurer` 告知容器。**

**自定义 `PropertyEditor`（示例：支持 `yyyy/MM/dd` 日期格式）**

```java
// 代码清单4-44  DatePropertyEditor 定义
public class DatePropertyEditor extends PropertyEditorSupport {
    private String datePattern;
    @Override
    public void setAsText(String text) throws IllegalArgumentException {
        DateTimeFormatter dateTimeFormatter = DateTimeFormat.forPattern(getDatePattern());
        Date dateValue = dateTimeFormatter.parseDateTime(text).toDate();
        setValue(dateValue);
    }
    public String getDatePattern() {
        return datePattern;
    }
    public void setDatePattern(String datePattern) {
        this.datePattern = datePattern;
    }
}
```

> [!tip] 实现要点
> 通常**直接继承 `java.beans.PropertyEditorSupport`** 以避免实现 `java.beans.PropertyEditor` 接口的全部方法。
> - 只支持**单向**（String → 对象）：只覆写 **`setAsText(String)`** 即可；
> - 要支持**双向**：还要覆写 **`getAsText()`**。

```java
// 代码清单4-45  DateFoo 的定义声明以及相关配置
public class DateFoo {
    private Date date;
    public Date getDate() { return date; }
    public void setDate(Date date) { this.date = date; }
}
```
```xml
<bean id="dateFoo" class="...DateFoo">
    <property name="date">
        <value>2007/10/16</value>
    </property>
</bean>
```
> **默认情况下，Spring 容器找不到合适的 PropertyEditor 把 "2007/10/16" 转换成 `java.util.Date`** ⇒ 必须注册。

```java
// BeanFactory（如 XmlBeanFactory）需要手动应用
XmlBeanFactory beanFactory = new XmlBeanFactory(new ClassPathResource(...));
CustomEditorConfigurer ceConfigurer = new CustomEditorConfigurer();
Map customerEditors = new HashMap();
customerEditors.put(java.util.Date.class, new DatePropertyEditor());
ceConfigurer.setCustomEditors(customerEditors);
ceConfigurer.postProcessBeanFactory(beanFactory);
```

```xml
<!-- 代码清单4-46  使用 CustomEditorConfigurer 注册自定义 DatePropertyEditor 到容器 -->
<bean class="org.springframework.beans.factory.config.CustomEditorConfigurer">
    <property name="customEditors">
        <map>
            <entry key="java.util.Date">
                <ref bean="datePropertyEditor"/>
            </entry>
        </map>
    </property>
</bean>
<bean id="datePropertyEditor" class="...DatePropertyEditor">
    <property name="datePattern">
        <value>yyyy/MM/dd</value>
    </property>
</bean>
```

> [!note] 版本演进：`customEditors` → `propertyEditorRegistrars`
> **Spring 2.0 之前**通常通过 `CustomEditorConfigurer` 的 **`customEditors`** 属性指定；**2.0 之后比较提倡使用 `propertyEditorRegistrars` 属性**，此时需要给出 `org.springframework.beans.PropertyEditorRegistrar` 的实现：

```java
// 代码清单4-47  DatePropertyEditorRegistrar 定义
public class DatePropertyEditorRegistrar implements PropertyEditorRegistrar {
    private PropertyEditor propertyEditor;
    public void registerCustomEditors(PropertyEditorRegistry peRegistry) {
        peRegistry.registerCustomEditor(java.util.Date.class, getPropertyEditor());
    }
    public PropertyEditor getPropertyEditor() { return propertyEditor; }
    public void setPropertyEditor(PropertyEditor propertyEditor) {
        this.propertyEditor = propertyEditor;
    }
}
```
```xml
<!-- 代码清单4-48  通过 propertyEditorRegistrars 注册自定义 PropertyEditor -->
<bean class="org.springframework.beans.factory.config.CustomEditorConfigurer">
    <property name="propertyEditorRegistrars">
        <list>
            <ref bean="datePropertyEditorRegistrar"/>
        </list>
    </property>
</bean>
<bean id="datePropertyEditorRegistrar" class="...DatePropertyEditorRegistrar">
    <property name="propertyEditor">
        <ref bean="datePropertyEditor"/>
    </property>
</bean>
<bean id="datePropertyEditor" class="...DatePropertyEditor">
    <property name="datePattern">
        <value>yyyy/MM/dd</value>
    </property>
</bean>
```
> 有其他扩展类型的 PropertyEditor，可以在 `propertyEditorRegistrars` 的 `<list>` 中一并指定。

##### 4.4.3 了解bean的一生（p74）

> [!abstract] bean 的完整生命周期（全书最重要的流程之一，建议能默写）
> 1. **Bean 的实例化** → 返回 `BeanWrapper`
> 2. **设置对象属性**（依赖注入）
> 3. **检查 Aware 接口**并注入相应依赖
> 4. **`BeanPostProcessor` 前置处理**（`postProcessBeforeInitialization`）
> 5. **`InitializingBean#afterPropertiesSet()`**
> 6. **`init-method`**（自定义初始化方法）
> 7. **`BeanPostProcessor` 后置处理**（`postProcessAfterInitialization`）
> 8. 对象**就绪、可被使用**
> 9. 容器关闭时：**`DisposableBean#destroy()`** → **`destroy-method`**
>
> （第 3、4 步的顺序在原书中是"Aware 接口 → BeanPostProcessor 前置处理"；注意 ApplicationContext 的几个 Aware 接口其实是**通过 `BeanPostProcessor` 方式处理**的。）

**`getBean()` 何时真正触发实例化**

- 容器启动之后**并不会马上实例化相应的 bean 定义**——此时容器仅拥有所有对象的 `BeanDefinition`。
- 只有当**对应某个 bean 定义的 `getBean()` 方法第一次被调用**（显式或隐式）时，Bean 实例化阶段的活动才会被触发；**第二次调用则直接返回容器缓存的第一次实例化的对象实例**（**prototype 类型 bean 除外**）。
- `getBean()` 内部发现该 bean 定义之前没有被实例化之后，会通过 **`createBean()`** 方法进行具体的对象实例化。

**隐式调用 `getBean()` 的两种情况**

| 情况 | 说明 |
|---|---|
| **① BeanFactory 的延迟初始化** | 对象 A 被请求而需要第一次实例化时，若其依赖的对象 B 之前也没被实例化，**容器会先实例化 B 以及 A 依赖的其他尚未实例化的对象**——这是容器内部调用 `getBean()`，对本次请求的请求方是隐式的 |
| **② ApplicationContext 启动即实例化** | ApplicationContext **依然遵循两个阶段**，只不过它**在启动阶段活动完成之后，紧接着调用注册到该容器的所有 bean 定义的实例化方法 `getBean()`**——这就是为什么拿到 ApplicationContext 引用时容器内所有对象已全部实例化完成。**可查看 `org.springframework.context.support.AbstractApplicationContext` 的 `refresh()` 方法验证** |

> [!info] 建议复习原书图表：第 74 页 - 图 4-10（Bean 的实例化过程）
> 核心结论：实例化过程被明确切成若干"步骤"，每一步都对应一个可扩展点（Aware / BeanPostProcessor 前置 / InitializingBean / init-method / BeanPostProcessor 后置）。**这张图是理解 Spring 生命周期扩展机制的地图。**

> [!tip] 源码位置（原书提示）
> - `getBean()` 完整实现逻辑：`org.springframework.beans.factory.support.AbstractBeanFactory`
> - `createBean()` 全貌：`org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory`

**1. Bean 的实例化与 `BeanWrapper`**

> [!note] 实例化策略 = 策略模式（[[策略模式]]）
> 容器内部采用**策略模式（Strategy Pattern）**决定采用何种方式初始化 bean 实例，通常通过**反射**或者 **CGLIB 动态字节码生成**来初始化相应的 bean 实例或者动态生成其子类。

| 类 | 能力 |
|---|---|
| `org.springframework.beans.factory.support.InstantiationStrategy` | 实例化策略的**抽象接口** |
| `SimpleInstantiationStrategy` | 其直接子类，实现简单的对象实例化功能，**可以通过反射实例化对象，但不支持方法注入方式的对象实例化** |
| `CglibSubclassingInstantiationStrategy` | 继承 `SimpleInstantiationStrategy` 的反射实例化功能，**并通过 CGLIB 的动态字节码生成功能动态生成某个类的子类**，进而满足方法注入所需的对象实例化需求 |

- **默认情况下，容器内部采用的是 `CglibSubclassingInstantiationStrategy`。**（这也解释了 4.3.7 的方法注入/替换为什么能看到 `$$EnhancerByCGLIB$$`。）

> [!note] 为什么要返回 `BeanWrapper` 而不是原始对象
> 容器**不是直接返回构造完成的对象实例**，而是**以 `BeanWrapper` 对构造完成的对象实例进行包裹，返回相应的 `BeanWrapper` 实例**——目的就是为了第二步"**设置对象属性**"。

- `BeanWrapper` 的实现类：`org.springframework.beans.BeanWrapperImpl`。
- 继承关系（三个接口合体）：
  - **`org.springframework.beans.PropertyAccessor`** —— 以**统一的方式**对对象属性进行访问；
  - **`PropertyEditorRegistry`** —— **这就是 `CustomEditorConfigurer` 注册的那些 `PropertyEditor` 的归宿！**
  - **`TypeConverter`**

> [!note] 关键衔接点（容易考）
> 在第一步构造完成对象之后，Spring **根据对象实例构造一个 `BeanWrapperImpl` 实例，然后将之前 `CustomEditorConfigurer` 注册的 `PropertyEditor` 复制一份给 `BeanWrapperImpl` 实例**（这就是 `BeanWrapper` 同时又是 `PropertyEditorRegistry` 的原因）。**这样 `BeanWrapper` 转换类型、设置对象属性值时就不会无从下手了。**

```java
// 代码清单4-49  使用 BeanWrapper 操作对象
Object provider  = Class.forName("package.name.FXNewsProvider").newInstance();
Object listener  = Class.forName("package.name.DowJonesNewsListener").newInstance();
Object persister = Class.forName("package.name.DowJonesNewsPersister").newInstance();
BeanWrapper newsProvider = new BeanWrapperImpl(provider);
newsProvider.setPropertyValue("newsListener",  listener);
newsProvider.setPropertyValue("newPersistener", persister);
assertTrue(newsProvider.getWrappedInstance() instanceof FXNewsProvider);
assertSame(provider, newsProvider.getWrappedInstance());
assertSame(listener, newsProvider.getPropertyValue("newsListener"));
assertSame(persister, newsProvider.getPropertyValue("newPersistener"));
```

```java
// 代码清单4-50  直接使用 Java 反射 API 操作对象（忽略了异常处理相关代码）
Object provider  = Class.forName("package.name.FXNewsProvider").newInstance();
Object listener  = Class.forName("package.name.DowJonesNewsListener").newInstance();
Object persister = Class.forName("package.name.DowJonesNewsPersister").newInstance();
Class providerClazz = provider.getClass();
Field listenerField = providerClazz.getField("newsListener");
listenerField.set(provider, listener);
Field persisterField = providerClazz.getField("newsListener");
persisterField.set(provider, persister);
assertSame(listener, listenerField.get(provider));
assertSame(persister, persisterField.get(provider));
```

> [!warning] 原书代码笔误标注
> 代码清单 4-50 中 `persisterField = providerClazz.getField("newsListener")` —— **两个 Field 都取的是 `"newsListener"`，第二个应为 `"newPersistener"`**。这是原书（或语料 OCR）的错误，原样标注，不要照抄。

**2. 各色的 Aware 接口**

对象实例化完成并且相关属性及依赖设置完成之后，**Spring 容器会检查当前对象实例是否实现了一系列以 `Aware` 命名结尾的接口定义**，若是，则将这些 Aware 接口定义中规定的依赖注入给当前对象实例。

**针对 BeanFactory 类型容器的 3 个**

| 接口 | 注入什么 |
|---|---|
| `org.springframework.beans.factory.BeanNameAware` | 将该对象实例的 bean 定义对应的 **beanName** 设置到当前对象实例 |
| `org.springframework.beans.factory.BeanClassLoaderAware` | 将**加载当前 bean 的 Classloader** 注入当前对象实例（**默认会使用加载 `org.springframework.util.ClassUtils` 类的 Classloader**） |
| `org.springframework.beans.factory.BeanFactoryAware` | **BeanFactory 容器将自身设置到当前对象实例**（4.3.7 中用它每次获取 prototype 类型 bean 的不同实例） |

**针对 ApplicationContext 类型容器的 4 个**

| 接口 | 注入什么 |
|---|---|
| `org.springframework.context.ResourceLoaderAware` | ApplicationContext 实现了 Spring 的 `ResourceLoader` 接口 ⇒ 将**当前 ApplicationContext 自身**设置到对象实例 |
| `org.springframework.context.ApplicationEventPublisherAware` | ApplicationContext 还实现了 `ApplicationEventPublisher` 接口 ⇒ 将**自身**注入当前对象 |
| `org.springframework.context.MessageSourceAware` | ApplicationContext 通过 `MessageSource` 接口提供国际化信息支持（**I18n, Internationalization**），它自身就实现了 `MessageSource` ⇒ 将**自身**注入 |
| `org.springframework.context.ApplicationContextAware` | 将**自身**注入当前对象实例 |

> [!warning] 实现机理不同（易混淆）
> BeanFactory 的 3 个 Aware 由容器**直接检测注入**；ApplicationContext 的 4 个 Aware **在检测并设置依赖的实现机理上有所不同，使用的是下面将要说到的 `BeanPostProcessor` 方式**。
> 原书说明：**设置 Aware 接口这一步与 BeanPostProcessor 是相邻的**，故放在一起讲。

**3. `BeanPostProcessor`**

> [!note] 如何与 `BeanFactoryPostProcessor` 区分（必考）
> - **`BeanPostProcessor` 存在于「对象实例化阶段」**
> - **`BeanFactoryPostProcessor` 存在于「容器启动阶段」**
>
> 与 `BeanFactoryPostProcessor` 通常处理容器内**所有符合条件的 `BeanDefinition`** 类似，**`BeanPostProcessor` 会处理容器内所有符合条件的「实例化后的对象实例」**。

```java
public interface BeanPostProcessor
{
    Object postProcessBeforeInitialization(Object bean, String beanName) throws
        BeansException;
    Object postProcessAfterInitialization(Object bean, String beanName) throws
        BeansException;
}
```

- `postProcessBeforeInitialization()` = 图 4-10 中 **BeanPostProcessor 前置处理**那一步；
- `postProcessAfterInitialization()` = 图 4-10 中 **BeanPostProcessor 后置处理**那一步。
- **两个方法都传入了原来的对象实例的引用** ⇒ 几乎可以对传入的对象实例执行**任何操作**（常见场景：**处理标记接口实现类**、**为当前对象提供代理实现**）。
- **Spring 的 AOP 更多地使用 `BeanPostProcessor` 来为对象生成相应的代理对象**，如 `org.springframework.aop.framework.autoproxy.BeanNameAutoProxyCreator`。

```java
// 代码清单4-51  postProcessBeforeInitialization 方法定义
// （ApplicationContextAwareProcessor 的实现 —— 说明 ApplicationContext 的 Aware 如何被处理）
public Object postProcessBeforeInitialization(Object bean, String beanName) throws
BeansException {
    if (bean instanceof ResourceLoaderAware) {
        ((ResourceLoaderAware) bean).setResourceLoader(this.applicationContext);
    }
    if (bean instanceof ApplicationEventPublisherAware) {
        ((ApplicationEventPublisherAware) bean).setApplicationEventPublisher
        (this.applicationContext);
    }
    if (bean instanceof MessageSourceAware) {
        ((MessageSourceAware) bean).setMessageSource(this.applicationContext);
    }
    if (bean instanceof ApplicationContextAware) {
        ((ApplicationContextAware) bean).setApplicationContext(this.applicationContext);
    }
    return bean;
}
```

**自定义 `BeanPostProcessor` 三步走（场景：为所有 `IFXNewsListener` 实现类统一解密服务器连接密码）**

**(1) 声明标记接口并让实现类实现它**

```java
// 代码清单4-52  PasswordDecodable 接口声明以及相关的 IFXNewsListener 实现类
public interface PasswordDecodable {
    String getEncodedPassword();
    void setDecodedPassword(String password);
}

public class DowJonesNewsListener implements IFXNewsListener,PasswordDecodable {
    private String password;
    public String[] getAvailableNewsIds() { /* 省略 */ }
    public FXNewsBean getNewsByPK(String newsId) { /* 省略 */ }
    public void postProcessIfNecessary(String newsId) { /* 省略 */ }
    public String getEncodedPassword() { return this.password; }
    public void setDecodedPassword(String password) { this.password = password; }
}
```

**(2) 实现 `BeanPostProcessor`**

```java
// 代码清单4-53  用于解密的自定义 BeanPostProcessor 实现类
public class PasswordDecodePostProcessor implements BeanPostProcessor {
    public Object postProcessAfterInitialization(Object object, String beanName)
    throws BeansException {
        return object;
    }
    public Object postProcessBeforeInitialization(Object object, String beanName)
    throws BeansException {
        if(object instanceof PasswordDecodable)
        {
            String encodedPassword = ((PasswordDecodable)object).getEncodedPassword();
            String decodedPassword = decodePassword(encodedPassword);
            ((PasswordDecodable)object).setDecodedPassword(decodedPassword);
        }
        return object;
    }
    private String decodePassword(String encodedPassword) {
        // 实现解码逻辑
        return encodedPassword;
    }
}
```
> 注：如果有其他方式可以区分将要处理的对象实例，那么声明类似的**标记接口（Marker Interface）**就不是必须的。

**(3) 注册到容器**

```java
// BeanFactory：手工编码，调用 ConfigurableBeanFactory#addBeanPostProcessor
ConfigurableBeanFactory beanFactory = new XmlBeanFactory(new ClassPathResource(...));
beanFactory.addBeanPostProcessor(new PasswordDecodePostProcessor());
// getBean();
```
```xml
<!-- ApplicationContext：直接配置成 bean，容器自动识别并加载 -->
<beans>
    <bean id="PasswordDecodePostProcessor" class="package.name.PasswordDecodePostProcessor">
        <!-- 如果需要，注入必要的依赖 -->
    </bean>
</beans>
```

> [!tip] 特殊类型：`InstantiationAwareBeanPostProcessor`（会造成"短路"）
> `org.springframework.beans.factory.config.InstantiationAwareBeanPostProcessor` 的**执行时机与通常的 BeanPostProcessor 不同**：
> 在**实例化 bean 对象步骤之前**，容器会首先检查是否注册了该类型的 BeanPostProcessor。若有，**首先用它来构造对象实例；构造成功后直接返回，而不会按照"正规的流程"继续执行** ⇒ 这就是它可能造成**"短路"**的原因。
> 通常都是 Spring 容器内部用它做**动态对象代理**等工作，**我们使用普通的 BeanPostProcessor 实现就可以**。

**4. `InitializingBean` 和 `init-method`**

```java
public interface InitializingBean {
    void afterPropertiesSet() throws Exception;
}
```

- 时机：**在对象实例化过程调用过"BeanPostProcessor 的前置处理"之后**，会接着检测当前对象是否实现了 `InitializingBean` 接口，若是则调用 **`afterPropertiesSet()`** 进一步调整对象实例的状态。
- 场景：某些业务对象**实例化完成后还不能处于可以使用状态**，可在该方法中完成后续处理。

> [!warning] 侵入性问题 → 引出 `init-method`
> `InitializingBean` 在 Spring 容器内部广泛使用，但**如果让业务对象实现这个接口，则显得 Spring 容器比较具有侵入性**。所以 Spring 提供另一种方式：**在 XML 中使用 `<bean>` 的 `init-method` 属性**。
> - 好处：自定义初始化操作**可以以任何方式命名**，不再受制于 `afterPropertiesSet()`。
> - 若系统规定所有业务对象的自定义初始化操作都命名为 `init()`，可用**顶层 `<beans>` 的 `default-init-method`** 统一指定，省去挨个设置。

```java
// 代码清单4-54  DateCalculator 封装类定义（集成 ObjectLab Kit 的外汇交易日计算）
public class FXTradeDateCalculator {
    public static final DateTimeFormatter FRONT_DATE_FORMATTER =
        DateTimeFormat.forPattern("yyyyMMdd");
    private static final Set<LocalDate> holidaySet = new HashSet<LocalDate>();
    private static final String holidayKey = "JPY";
    private SqlMapClientTemplate sqlMapClientTemplate;
    public FXTradeDateCalculator(SqlMapClientTemplate sqlMapClientTemplate)
    {
        this.sqlMapClientTemplate = sqlMapClientTemplate;
    }
    public void setupHolidays()
    {
        List holidays = getSystemHolidays();
        if(!ListUtils.isEmpty(holidays))
        {
            for(int i=0,size=holidays.size();i<size;i++)
            {
                String holiday = (String)holidays.get(i);
                LocalDate date =
                    FRONT_DATE_FORMATTER.parseDateTime(holiday).toLocalDate();
                holidaySet.add(date);
            }
        }
        LocalDateKitCalculatorsFactory
            .getDefaultInstance().registerHolidays(holidayKey, holidaySet);
    }
    public DateCalculator<LocalDate> getForwardDateCalculator()
    {
        return LocalDateKitCalculatorsFactory
            .getDefaultInstance()
            .getDateCalculator(holidayKey, HolidayHandlerType.FORWARD);
    }
    public DateCalculator<LocalDate> getBackwardDateCalculator()
    {
        return LocalDateKitCalculatorsFactory
            .getDefaultInstance()
            .getDateCalculator(holidayKey, HolidayHandlerType.BACKWARD);
    }
    public List getSystemHolidays()
    {
        return getSqlMapClientTemplate()
            .queryForList("CommonContext.holiday", null);
    }
}
```
```xml
<!-- 代码清单4-55  使用 init-method 保证封装类的初始化方法得以执行 -->
<beans>
    <bean id="tradeDateCalculator" class="FXTradeDateCalculator"
          init-method="setupHolidays">
        <constructor-arg>
            <ref bean="sqlMapClientTemplate"/>
        </constructor-arg>
    </bean>
    <bean id="sqlMapClientTemplate"
          class="org.springframework.orm.ibatis.SqlMapClientTemplate">
    </bean>
</beans>
```

> [!note] 何时才需要两者都用
> "**可以认为在 `InitializingBean` 和 `init-method` 中任选其一就可以帮你完成类似的初始化工作。除非……除非你真的那么'幸运'，居然需要在同一个业务对象上按照先后顺序执行两个初始化方法。**"
> 此时：既实现 `InitializingBean` 的 `afterPropertiesSet()`，又提供自定义初始化方法（**执行顺序：先 `afterPropertiesSet()`，后 `init-method`**）。

**5. `DisposableBean` 与 `destroy-method`**

- 当一切设置、注入、调用完成之后，**容器将检查 singleton 类型的 bean 实例**：
  - 是否实现了 **`org.springframework.beans.factory.DisposableBean`** 接口；或
  - 其对应的 bean 定义是否通过 **`<bean>` 的 `destroy-method` 属性**指定了自定义的对象销毁方法。
- 若是 ⇒ **为该实例注册一个用于对象销毁的回调（Callback）**，以便在这些 **singleton 类型的对象实例销毁之前执行销毁逻辑**。

```xml
<!-- 代码清单4-56  使用了自定义销毁方法的数据源配置定义 -->
<bean id="dataSource" class="org.apache.commons.dbcp.BasicDataSource"
      destroy-method="close">
    <property name="url">
        <value>${jdbc.url}</value>
    </property>
    <property name="driverClassName">
        <value>${jdbc.driver}</value>
    </property>
    <property name="username">
        <value>${jdbc.username}</value>
    </property>
    <property name="password">
        <value>${jdbc.password}</value>
    </property>
</bean>
```

> [!warning] 销毁逻辑不会自动执行 —— 必须"告知容器"（重要陷阱）
> 回调方法注册后，返回的对象实例即处于使用状态；**只有该对象实例不再被使用时才会执行自定义销毁逻辑**（通常也就是 Spring 容器关闭的时候）。**但 Spring 容器在关闭之前，不会聪明到自动调用这些回调方法。**
> - **BeanFactory**：需在独立应用程序的主程序退出之前（或其他合适时机）**调用 `ConfigurableBeanFactory` 提供的 `destroySingletons()`** 销毁容器中管理的所有 singleton 类型对象实例。
> - **ApplicationContext**：`AbstractApplicationContext` 提供 **`registerShutdownHook()`** 方法，底层使用**标准的 `Runtime` 类的 `addShutdownHook()`** 方式来调用相应 bean 对象的销毁逻辑，保证 **JVM 退出之前**执行。它注册的 shutdownHook 还**包括 ApplicationContext 相关的事件发布**等。

```java
// 代码清单4-57  使用 ConfigurableBeanFactory 的 destroySingletons() 方法触发销毁对象行为
public class ApplicationLauncher
{
    public static void main(String[] args) {
        BasicConfigurator.configure();
        BeanFactory container = new XmlBeanFactory(new ClassPathResource(...));
        BusinessObject bean = (BusinessObject)container.getBean("...");
        bean.doSth();
        ((ConfigurableListableBeanFactory) container).destroySingletons();
        // 应用程序退出，容器关闭
    }
}
```
```java
// 代码清单4-58  使用 registerShutdownHook() 方法注册并触发对象销毁逻辑回调行为
public class ApplicationLauncher
{
    public static void main(String[] args) {
        BasicConfigurator.configure();
        BeanFactory container = new ClassPathXmlApplicationContext(...);
        ((AbstractApplicationContext)container).registerShutdownHook();
        BusinessObject bean = (BusinessObject)container.getBean("...");
        bean.doSth();
        // 应用程序退出，容器关闭
    }
}
```

> [!warning] 两点补充
> 1. **如果不能在合适的时机调用 `destroySingletons()`，那么所有实现了 `DisposableBean` 接口的对象实例或者声明了 `destroy-method` 的 bean 定义对应的对象实例，它们的自定义对象销毁逻辑就形同虚设，因为根本就不会被执行！**
> 2. Spring 2.0 引入自定义 scope 后，使用自定义 scope 的相关对象实例的销毁逻辑也应在合适时机被调用；**但所有这些规则不包含 prototype 类型的 bean 实例**——prototype 对象实例在容器实例化并返回给请求方之后，**容器就不再管理这种类型对象实例的生命周期了**。

#### 4.5 小结（p85）

- Spring 的 IoC 容器主要有两种：**BeanFactory** 和 **ApplicationContext**。
- 本章先总体介绍两种容器，再转入重点 **BeanFactory 基础容器**：对比使用 BeanFactory 开发前后的差别 → BeanFactory 作为具体 IoC Service Provider 如何支持各种对象注册与依赖关系绑定 → **XML 自始至终都是 Spring IoC 容器支持最完善的 Configuration Metadata 提供方式**，故从 XML 入手深入挖掘 BeanFactory（以及 ApplicationContext）的各种潜力 → 最后探索容器实现背后的奥秘。
- **BeanFactory 是 Spring 提供的基础 IoC 容器，但不是唯一的 IoC 容器**；ApplicationContext 构建于 BeanFactory 之上，提供了许多 BeanFactory 之外的特性。

> [!question] 第 4 章自测（覆盖 4.3–4.5）
> 1. `<beans>` 的 5 个 `default-*` 属性分别是什么？默认值各是多少？
> 2. 内部 `<bean>` 与 `<ref>` 引用的区别？内部 bean 必须指定 id 吗？
> 3. `<value></value>` 与 `<null/>` 注入 String 的区别？
> 4. `autowire` 的 5 种模式？`autodetect` 的选择逻辑？对哪些类型自动绑定无效？
> 5. `lazy-init="true"` 为什么会失效？如何从根上保证延迟初始化？
> 6. singleton bean 与 GoF Singleton 模式的区别？prototype 的"苹果比喻"说明了什么？
> 7. 自定义 scope 要怎么做？`Scope` 接口哪两个方法必须实现？注册方式有哪两种？
> 8. 静态工厂方法 vs 非静态工厂方法的配置差异？`<constructor-arg>` 在此处传的是什么参数？
> 9. 如何取得 `FactoryBean` 本身？`getBean("x")` 与 `getBean("&x")` 各返回什么？
> 10. prototype 注入到 singleton 后"失效"的原因是什么？有哪三种解法？
> 11. 容器实现的两个阶段各自做什么？`BeanFactoryPostProcessor` 与 `BeanPostProcessor` 分别作用于哪个阶段？
> 12. `PropertyPlaceholderConfigurer` / `PropertyOverrideConfigurer` / `CustomEditorConfigurer` 三者职责差异？`PropertyOverrideConfigurer` 的配置规则？
> 13. 默认的实例化策略实现类是什么？为什么返回 `BeanWrapper` 而不是原始对象？
> 14. BeanFactory 的 3 个 Aware 接口 + ApplicationContext 的 4 个 Aware 接口分别注入什么？后者的实现机理是什么？
> 15. `InitializingBean` 与 `init-method` 的执行先后？`destroy-method` 为什么可能"形同虚设"？

---

### 第5章 Spring IoC容器ApplicationContext（p86）

> [!abstract] 本章主线
> ApplicationContext 在 BeanFactory 之外多出来的东西：**统一资源加载策略（5.1）→ 国际化信息支持（5.2）→ 容器内部事件发布（5.3）→ 多配置模块加载的简化（5.4）**。
> 记忆锚点：**图 4-2 中 ApplicationContext 额外继承的 3 个接口：`ResourcePatternResolver`、`MessageSource`、`ApplicationEventPublisher`，正好对应 5.1 / 5.2 / 5.3。**

**ApplicationContext 相对 BeanFactory 扩展的功能**：
`BeanFactoryPostProcessor`、`BeanPostProcessor` 以及**其他特殊类型 bean 的自动识别**、**容器启动后 bean 实例的自动初始化**、**国际化的信息支持**、**容器内事件发布**等——"青出于蓝而胜于蓝"。

**Spring 为 ApplicationContext 提供的常用实现**

| 实现类 | 加载来源 |
|---|---|
| `org.springframework.context.support.FileSystemXmlApplicationContext` | 默认**从文件系统**加载 bean 定义以及相关资源 |
| `org.springframework.context.support.ClassPathXmlApplicationContext` | 默认**从 Classpath** 加载 bean 定义以及相关资源 |
| `org.springframework.web.context.support.XmlWebApplicationContext` | **用于 Web 应用程序**的 ApplicationContext 实现（第六部分详述） |

#### 5.1 统一资源加载策略（p86）

**为什么需要：先说 `java.net.URL` 的两个"名不副实"**

| 问题 | 说明 |
|---|---|
| **① 说是"统一"资源定位，实现却很狭隘** | 基本实现**只限于网络形式发布的资源的查找和定位**，基本上只提供基于 **HTTP、FTP、File** 等协议（`sun.net.www.protocol` 包下所支持的协议）的资源定位功能。虽然提供了扩展接口，但**从一开始其自身的"定位"就已经趋于狭隘**。而资源可以以**二进制对象、字节流、文件**等任何形式存在，也可以存在于**文件系统、Classpath、URL 可定位的地方**等任何场所 |
| **② 职责划分不清** | **资源的查找和资源的表示没有一个清晰的界限**——资源查找后返回的形式多种多样，**没有一个统一的抽象**。理想情况：查找完成后返回给客户端的应该是**一个统一的资源抽象接口**，客户端如何处理资源应由**资源抽象接口**界定，而不应成为**资源的定位者和查找者**同时要关心的事情 |

⇒ 在这个前提下，Spring 提出了一套基于 **`org.springframework.core.io.Resource`** 和 **`org.springframework.core.io.ResourceLoader`** 接口的**资源抽象和加载策略**。

##### 5.1.1 Spring中的Resource（p87）

- `Resource` 接口作为**所有资源的抽象和访问接口**（Spring 框架内部使用）。之前构造 BeanFactory 时已经接触过：
  ```java
  BeanFactory beanFactory = new XmlBeanFactory(new ClassPathResource(...));
  ```
- `Resource` 接口**可以根据资源的不同类型、或者资源所处的不同场合，给出相应的具体实现**；这些实现类可在 **`org.springframework.core.io` 包**下找到。

| Resource 实现 | 说明 |
|---|---|
| **`ByteArrayResource`** | 将**字节（byte）数组**提供的数据作为一种资源封装；若通过 `InputStream` 形式访问，该实现会**根据字节数组的数据构造相应的 `ByteArrayInputStream` 并返回** |
| **`ClassPathResource`** | 从 **Java 应用程序的 ClassPath** 中加载具体资源并封装，可以使用**指定的类加载器（ClassLoader）**或者**给定的类**进行资源加载 |
| **`FileSystemResource`** | 对 **`java.io.File`** 类型的封装，所以可以以**文件**或者 **URL** 的形式访问 |

| **`UrlResource`** | 通过 **`java.net.URL`** 进行的具体资源查找定位的实现类，**内部委派 URL 进行具体的资源操作** |
| **`InputStreamResource`** | 将给定的 `InputStream` 视为一种资源的 Resource 实现类，**较为少用**。可能的情况下，以 `ByteArrayResource` 以及其他形式资源实现代之 |

> 若以上实现还不能满足要求，可以**实现 `org.springframework.core.io.Resource` 接口**给出自己的实现。

```java
// 代码清单5-1  Resource 接口定义
public interface Resource extends InputStreamSource {
    boolean exists();
    boolean isOpen();
    URL getURL() throws IOException;
    File getFile() throws IOException;
    Resource createRelative(String relativePath) throws IOException;
    String getFilename();
    String getDescription();
}
public interface InputStreamSource {
    InputStream getInputStream() throws IOException;
}
```

- `Resource` 定义了 **7 个方法**，可以**查询资源状态、访问资源内容，甚至根据当前资源创建新的相对资源**。
- 真要实现自定义 Resource，**没必要直接实现该接口**，可以**继承 `org.springframework.core.io.AbstractResource` 抽象类**，然后根据具体资源特征覆盖相应方法。

##### 5.1.2 ResourceLoader，"更广义的URL"（p87）

> [!note] 职责划分
> 资源有了，但**如何查找和定位这些资源，则是 `ResourceLoader` 的职责**。
> `org.springframework.core.io.ResourceLoader` 接口是**资源查找定位策略的统一抽象**，具体的查找定位策略由相应的实现类给出。原书评价：**"把 ResourceLoader 称作统一资源定位器或许才更恰当一些吧！"**

```java
public interface ResourceLoader {
    String CLASSPATH_URL_PREFIX = ResourceUtils.CLASSPATH_URL_PREFIX;
    Resource getResource(String location);
    ClassLoader getClassLoader();
}
```
- 其中最主要的是 **`Resource getResource(String location)`**——根据指定的资源位置定位到具体的资源实例。

**1. 可用的 `ResourceLoader`**

**`DefaultResourceLoader`** —— `ResourceLoader` 的默认实现类（`org.springframework.core.io.DefaultResourceLoader`），默认查找逻辑：

1. **首先检查资源路径是否以 `classpath:` 前缀打头** → 是则尝试构造 **`ClassPathResource`** 类型资源并返回；
2. 否则，**(a)** 尝试通过 **URL** 根据资源路径定位资源，若没有抛出 `MalformedURLException`，则构造 **`UrlResource`** 类型资源并返回；**(b)** 若还是无法定位，则**委派 `getResourceByPath(String)` 方法**来定位——`DefaultResourceLoader` 的 `getResourceByPath(String)` 默认实现逻辑是**构造 `ClassPathResource` 类型的资源并返回**。

```java
// 代码清单5-2  DefaultResourceLoader 使用演示
ResourceLoader resourceLoader = new DefaultResourceLoader();
Resource fakeFileResource = resourceLoader.getResource("D:/spring21site/README");
assertTrue(fakeFileResource instanceof ClassPathResource);
assertFalse(fakeFileResource.exists());
Resource urlResource1 = resourceLoader.getResource("file:D:/spring21site/README");
assertTrue(urlResource1 instanceof UrlResource);
Resource urlResource2 = resourceLoader.getResource("http://www.spring21.cn");
assertTrue(urlResource2 instanceof UrlResource);
try{
    fakeFileResource.getFile();
    fail("no such file with path["+fakeFileResource.getFilename()+"] exists in classpath");
}
catch(FileNotFoundException e){
    //
}
try{
    urlResource1.getFile();
}
catch(FileNotFoundException e){
    fail();
}
```

> [!warning] 反直觉结论（必考）
> `fakeFileResource` 的类型**并不是我们所预期的 `FileSystemResource`，而是 `ClassPathResource`**——这是由 `DefaultResourceLoader` 的资源查找逻辑决定的。
> **如果最终没有找到符合条件的相应资源，`getResourceByPath(String)` 方法就会构造一个实际上并不存在的资源并返回**（不报错！）。
> 而**指定有协议前缀的资源路径**，通过 URL 能够定位，所以返回的都是 **`UrlResource`** 类型。

**`FileSystemResourceLoader`**

- 为避免 `DefaultResourceLoader` 在最后 `getResourceByPath(String)` 方法上的**不恰当处理**，可以使用 `org.springframework.core.io.FileSystemResourceLoader`。
- 它**继承自 `DefaultResourceLoader`，但覆写了 `getResourceByPath(String)` 方法**，使之**从文件系统加载资源并以 `FileSystemResource` 类型返回**。

```java
// 代码清单5-3  使用 FileSystemResourceLoader
public void testResourceTypesWithFileSystemResourceLoader()
{
    ResourceLoader resourceLoader = new FileSystemResourceLoader();
    Resource fileResource = resourceLoader.getResource("D:/spring21site/README");
    assertTrue(fileResource instanceof FileSystemResource);
    assertTrue(fileResource.exists());
    Resource UrlResource = resourceLoader.getResource("file:D:/spring21site/README");
    assertTrue(UrlResource instanceof UrlResource);
}
```

> [!note] 同类手法
> **`FileSystemXmlApplicationContext`** 也是覆写了 `getResourceByPath(String)` 方法的逻辑，以改变 `DefaultResourceLoader` 的默认资源加载行为，**最终从文件系统中加载并返回 `FileSystemResource` 类型的资源**。

**2. `ResourcePatternResolver` —— 批量查找的 `ResourceLoader`**

- `ResourceLoader` 每次只能根据资源路径返回**确定的单个** `Resource` 实例；`ResourcePatternResolver` 则可以根据**指定的资源路径匹配模式**，每次返回**多个** `Resource` 实例。

```java
public interface ResourcePatternResolver extends ResourceLoader {
    String CLASSPATH_ALL_URL_PREFIX = "classpath*:";
    Resource[] getResources(String locationPattern) throws IOException;
}
```

- 在继承 `ResourceLoader` 的基础上引入 **`Resource[] getResources(String)`**，并引入**新的协议前缀 `classpath*:`**。

> [!note] `PathMatchingResourcePatternResolver` —— 最常用的实现（`org.springframework.core.io.support` 包）
> 它**集所有技能于一身**：
> 1. 支持 **ResourceLoader 级别的资源加载**；
> 2. 支持**基于 Ant 风格的路径匹配模式**（类似于 `**/*.suffix` 之类的路径形式）；
> 3. 支持 `ResourcePatternResolver` 新增的 **`classpath*:` 前缀**。
>
> 构造时可**指定一个 `ResourceLoader`**；不指定则内部**默认构造一个 `DefaultResourceLoader` 实例**。它内部会把**匹配后确定的资源路径委派给它的 ResourceLoader 来查找和定位**。

```java
// 不指定 ResourceLoader 时，行为与 DefaultResourceLoader 基本相同（只存在返回 Resource 数量上的差异）
ResourcePatternResolver resourceResolver = new PathMatchingResourcePatternResolver();
Resource fileResource = resourceResolver.getResource("D:/spring21site/README");
assertTrue(fileResource instanceof ClassPathResource);
assertFalse(fileResource.exists());

// 代码清单5-4  替换 DefaultResourceLoader 后的 PathMatchingResourcePatternResolver
public void testResourceTypesWithPathMatchingResourcePatternResolver()
{
    ResourcePatternResolver resourceResolver = new PathMatchingResourcePatternResolver();
    Resource fileResource = resourceResolver.getResource("D:/spring21site/README");
    assertTrue(fileResource instanceof ClassPathResource);
    assertFalse(fileResource.exists());
    resourceResolver = new PathMatchingResourcePatternResolver(new
        FileSystemResourceLoader());
    fileResource = resourceResolver.getResource("D:/spring21site/README");
    assertTrue(fileResource instanceof FileSystemResource);
    assertTrue(fileResource.exists());
}
```

> [!info] 建议复习原书图表：第 89 页 - 图 5-1（Resource 和 ResourceLoader 类层次图）
> 核心结论：**`Resource`（资源抽象）与 `ResourceLoader`（查找定位策略）是两个正交的抽象**——这正是原书批评 `java.net.URL` "职责划分不清"给出的答案。

##### 5.1.3 ApplicationContext与ResourceLoader（p90）

> [!note] ApplicationContext 支持统一资源加载策略的"真相"
> 回头看图 4-2：**ApplicationContext 继承了 `ResourcePatternResolver`，当然就间接实现了 `ResourceLoader` 接口**。所以**任何 ApplicationContext 实现都可以看作是一个 `ResourceLoader` 甚至 `ResourcePatternResolver`**。

**`AbstractApplicationContext` 的两个继承/组合关系**

| 关系 | 说明 |
|---|---|
| **继承 `DefaultResourceLoader`** | 所以它的 `getResource(String)` **直接沿用 `DefaultResourceLoader` 的实现** |
| **组合一个 `resourcePatternResolver`** | 内部声明的字段类型是 `ResourcePatternResolver`，**对应实例类型为 `PathMatchingResourcePatternResolver`**，用来实现 `Resource[] getResources(String)` |

> **关键点**：`PathMatchingResourcePatternResolver` 构造时会接受一个 `ResourceLoader`，而 `AbstractApplicationContext` 本身又继承自 `DefaultResourceLoader`，**当然就直接把自身给"贡献"了**。
> ⇒ **ApplicationContext 的实现类在作为 `ResourceLoader` 或 `ResourcePatternResolver` 时候的行为，完全就是委派给了 `PathMatchingResourcePatternResolver` 和 `DefaultResourceLoader` 来做。**

> [!info] 建议复习原书图表：第 90 页 - 图 5-2（AbstractApplicationContext 作为 ResourceLoader 和 ResourcePatternResolver）
> 核心结论：`AbstractApplicationContext` **继承** `DefaultResourceLoader`（获得 `getResource`）、**持有（has）** `PathMatchingResourcePatternResolver`（获得 `getResources`）；`ResourcePatternResolver` 接口又继承 `ResourceLoader`。

**1. 扮演 `ResourceLoader` 的角色**

```java
// 代码清单5-5  以 ResourceLoader 身份登场的 ApplicationContext
ResourceLoader resourceLoader = new ClassPathXmlApplicationContext("配置文件路径");
// 或者
// ResourceLoader resourceLoader = new FileSystemXmlApplicationContext("配置文件路径");
Resource fileResource = resourceLoader.getResource("D:/spring21site/README");
assertTrue(fileResource instanceof ClassPathResource);
assertFalse(fileResource.exists());
Resource urlResource2 = resourceLoader.getResource("http://www.spring21.cn");
assertTrue(urlResource2 instanceof UrlResource);
```
> 原书评价：这样做属于"**大材小用**"。

**2. `ResourceLoader` 类型的注入**

- **方式 A（推荐、无侵入）**：为 bean **注入容器中声明的某个具体的 `ResourceLoader` 实现**，bean 无需实现任何接口，直接按构造方法注入或 setter 注入规则声明依赖。

```xml
<bean id="resourceLoader" class="org.springframework.core.io.DefaultResourceLoader">
</bean>
<bean id="fooBar" class="...FooBar">
    <property name="resourceLoader">
        <ref bean="resourceLoader"/>
    </property>
</bean>
```

- **方式 B（依赖 Spring API，但简洁）**：让 bean 实现 **`ResourceLoaderAware`** 或 **`ApplicationContextAware`**。

```java
// 代码清单5-6  依赖于 ResourceLoader 的实例类（未实现 Aware）
public class FooBar {
    private ResourceLoader resourceLoader;
    public void foo(String location)
    {
        System.out.println(getResourceLoader().getResource(location).getClass());
    }
    public ResourceLoader getResourceLoader() { return resourceLoader; }
    public void setResourceLoader(ResourceLoader resourceLoader) {
        this.resourceLoader = resourceLoader;
    }
}

// 代码清单5-7  实现了 ResourceLoaderAware 或者 ApplicationContextAware 接口的实例类
public class FooBar implements ResourceLoaderAware{
    private ResourceLoader resourceLoader;
    public void foo(String location)
    {
        System.out.println(getResourceLoader().getResource(location).getClass());
    }
    public ResourceLoader getResourceLoader() { return resourceLoader; }
    public void setResourceLoader(ResourceLoader resourceLoader) {
        this.resourceLoader = resourceLoader;
    }
}
public class FooBar implements ApplicationContextAware{
    private ResourceLoader resourceLoader;
    public void foo(String location)
    {
        System.out.println(getResourceLoader().getResource(location).getClass());
    }
    public ResourceLoader getResourceLoader() { return resourceLoader; }
    public void setApplicationContext(ApplicationContext ctx)
    throws BeansException {
        this.resourceLoader = ctx;
    }
}
```
```xml
<!-- 配置只剩下 -->
<bean id="fooBar" class="...FooBar">
</bean>
```

> [!note] 为什么 ApplicationContext 容器本身就是一个 ResourceLoader，不必再单独提供一个实例
> **"直接将当前的 ApplicationContext 容器作为 ResourceLoader 注入不就行了？"** 而 `ResourceLoaderAware` / `ApplicationContextAware` 正好帮我们做到这一点——**容器启动时会自动将当前 ApplicationContext 容器本身注入到 FooBar 中，因为 ApplicationContext 类型容器可以自动识别 Aware 接口**。
> 选型建议：**如果应用场景仅使用 `ResourceLoader` 类型即可满足需求，那么还是使用 `ResourceLoaderAware` 比较合适，`ApplicationContextAware` 相对来说过于宽泛**（当然使用也未尝不可）。

**3. `Resource` 类型的注入**

> [!warning] BeanFactory 与 ApplicationContext 的差异（重要）
> **默认情况下，BeanFactory 容器不会为 `org.springframework.core.io.Resource` 类型提供相应的 `PropertyEditor`** ⇒ 如果要注入 Resource 类型，**需要注册自定义的 PropertyEditor 到 BeanFactory 容器**。
> **对于 ApplicationContext 来说，我们无需这么做**——ApplicationContext 容器**可以正确识别 Resource 类型并转换后注入相关对象**。

```java
// 代码清单5-8  依赖于 Resource 的 XMailer 类定义
public class XMailer {
    private Resource template;
    public void sendMail(Map mailCtx)
    {
        // String mailContext = merge(getTemplate().getInputStream(), mailCtx);
    }
    public Resource getTemplate() { return template; }
    public void setTemplate(Resource template) { this.template = template; }
}
```
```xml
<bean id="mailer" class="...XMailer">
    <property name="template" value="..resources.default_template.vm"/>
</bean>
```

> [!note] 奥秘揭晓
> **ApplicationContext 启动伊始，会通过 `org.springframework.beans.support.ResourceEditorRegistrar` 来注册 Spring 提供的针对 Resource 类型的 PropertyEditor 实现到容器中，这个 PropertyEditor 叫做 `org.springframework.core.io.ResourceEditor`。**
> `ResourceEditor` 怎么实现？——**把配置文件中的路径让 ApplicationContext 作为 ResourceLoader 给你定位一下就得了**。
> 若要依赖**一组 Resource**：Spring 提供了 **`org.springframework.core.io.support.ResourceArrayPropertyEditor`**，只需通过 **`CustomEditorConfigurer`** 告知容器即可。

**4. 在特定情况下，ApplicationContext 的 Resource 加载行为**

**协议前缀集合**（Spring 在 URL 原有 `file:`、`http:`、`ftp:` 基础上做了扩展）：

| 前缀 | 由谁引入 | 语义 |
|---|---|---|
| **`classpath:`** | `ResourceLoader` 新增 | 明确告知容器**从 classpath 中加载资源** |
| **`classpath*:`** | `ResourcePatternResolver` 新增 | 与 `classpath:` 的**唯一区别**就在于：**如果能够在 classpath 中找到多个指定的资源，则返回多个** |

```java
// 代码中使用协议前缀
ResourceLoader resourceLoader = new
    FileSystemXmlApplicationContext("classpath:conf/container-conf.xml");
```
```xml
<!-- 配置中使用协议前缀 -->
<bean id="..." class="...">
    <property name="...">
        <value>classpath:resource/template.vm</value>
    </property>
</bean>
```

**两类容器的默认行为对比**

| 容器 | 实例化时（加载 bean 定义配置文件） | 作为 ResourceLoader 加载其他资源时 |
|---|---|---|
| **`ClassPathXmlApplicationContext`** | **即使不指明 `classpath:` / `classpath*:` 前缀，也默认从 classpath 加载**。`new ClassPathXmlApplicationContext("conf/appContext.xml")` 与 `new ClassPathXmlApplicationContext("classpath:conf/appContext.xml")` **效果相同** | **不指定路径前缀时，也不会从文件系统加载，而是像实例化时一样从 Classpath 加载** |
| **`FileSystemXmlApplicationContext`** | **默认从文件系统加载**：`new FileSystemXmlApplicationContext("conf/appContext.xml")` 会尝试从文件系统加载 bean 定义文件 | **默认从文件系统加载**；可以用 `classpath:` 前缀强制改为从 Classpath 加载 |

- **原因**：`FileSystemXmlApplicationContext` 与 `org.springframework.core.io.FileSystemResourceLoader` 一样，**也覆写了 `DefaultResourceLoader` 的 `getResourceByPath(String)` 方法**，逻辑跟 `FileSystemResourceLoader` 一模一样。加了 `classpath:` 前缀后，它对应的是 **`ClassPathResource` 类型的资源，而不是默认的 `FileSystemResource` 类型资源**。

> [!warning] 一个容易踩的坑（原书特别标注）
> **即使在 `FileSystemXmlApplicationContext` 实例化启动时，通过 `classpath:` 前缀强制让它从 Classpath 中加载 bean 定义文件，但这也仅限于容器的实例化并加载 bean 定义文件这个特定阶段。**
> **容器实例化并启动后，作为 ResourceLoader 来加载资源，如果不是每个地方都使用 `classpath:` 前缀强制它从 Classpath 中加载资源，`FileSystemXmlApplicationContext` 还会默认从文件系统中加载资源。**

#### 5.2 国际化信息支持（I18n / MessageSource）（p95）

> [!tip] I18n 命名由来
> **`Internationalization`** —— 单词的开头字母 `I` 和结尾字母 `n` 中间有 **18 个字母**，所以通常简写为 **I18n**。

##### 5.2.1 Java SE提供的国际化支持（p95）

> 全面了解 Java 中的 I18n，建议参考 O'Reilly 出版的 *Java Internationalization*。
> Java 中的国际化信息处理主要涉及两个类：**`java.util.Locale`** 和 **`java.util.ResourceBundle`**。

**1. `Locale`**

- 不同的 `Locale` 代表不同的国家和地区，每个国家和地区在 Locale 这里都有相应的**简写代码**表示，包括**语言代码**以及**国家代码**，这些代码是 **ISO 标准代码**。

| 常量 | 含义 | 代码表示 |
|---|---|---|
| `Locale.CHINA` | 中国 | **`zh_CN`** |
| `Locale.US` | 美国地区 | **`en_US`** |
| `Locale.ENGLISH` | 美国和英国等英语地区（统一表示） | **`en`**（只有语言代码） |

```java
Locale(String language)
Locale(String language, String country)
Locale(String language, String country, String variant)
```
```java
Locale china = new Locale("zh","CN");   // 相当于 Locale.CHINA
```
> 常用的 Locale 都提供有静态常量，不用自己重新构造；不常用的则需要根据相应国家和地区及语言来构造。

**2. `ResourceBundle`**

- 用来**保存特定于某个 Locale 的信息**（可以是 `String` 类型信息，也可以是任何类型的对象）。
- `ResourceBundle` 管理一组信息序列，**所有信息序列有统一的一个 `basename`**，然后特定的 Locale 的信息可以根据 **`basename` 后追加的语言或者地区代码**来区分。

```
messages.properties
messages_zh.properties
messages_zh_CN.properties
messages_en.properties
messages_en_US.properties
```

- 文件名中的 **`messages` 部分称作 ResourceBundle 将加载的资源的 `basename`**，其他语言或地区的资源在 basename 的基础上追加 Locale 特定代码。

```properties
# messages_zh_CN.properties 文件中
menu.file=文件（{0}）
menu.edit=编辑
# messages_en_US.properties 文件中
menu.file=File({0})
menu.edit=Edit
```

> [!warning] 编码规定（易错）
> **按照规定，properties 文件内容是以 ISO-8859-1 编码的**，所以实际上 `messages_zh_CN.properties` 中各个键对应的内容**是不应该以中文提供的**，应该使用 **`native2ascii`** 或者类似的相关工具进行转码。（书中举例直接写中文只是为了说明差别。）

- 用法：通过 `ResourceBundle.getBundle(String baseName, Locale locale)` 取得不同 Locale 对应的 `ResourceBundle`，然后根据资源的键取得相应 Locale 的资源条目内容。
- **结合 `ResourceBundle` 和 `Locale`，就能够实现应用程序的国际化信息支持。**

##### 5.2.2 MessageSource与ApplicationContext（p97）

Spring 在 Java SE 的国际化支持之上，**进一步抽象了国际化信息的访问接口 `org.springframework.context.MessageSource`**：

```java
public interface MessageSource {
    String getMessage(String code, Object[] args, String defaultMessage, Locale locale);
    String getMessage(String code, Object[] args, Locale locale) throws NoSuchMessageException;
    String getMessage(MessageSourceResolvable resolvable, Locale locale) throws
        NoSuchMessageException;
}
```

| 方法 | 语义 |
|---|---|
| `getMessage(code, args, defaultMessage, locale)` | 根据资源条目的键（`code`）、信息参数以及 Locale 查找信息，**如果对应信息没有找到，则返回指定的 `defaultMessage`** |
| `getMessage(code, args, locale)` | 同上，但**因为没有指定默认信息，找不到时抛出 `NoSuchMessageException`** |
| `getMessage(MessageSourceResolvable, locale)` | 使用 **`MessageSourceResolvable`** 对象对资源条目的键、信息参数等进行封装，将其作为查询参数；**查找不到则抛出 `NoSuchMessageException`** |

> [!note] 抽象的价值
> 传入相应的 **Locale、资源的键以及相应参数**就可以取得相应的信息，**再也不用先根据 Locale 取得 `ResourceBundle`，然后再从 `ResourceBundle` 查询信息了**。

**ApplicationContext 也是一个 `MessageSource`**——它除了实现 `ResourceLoader` 之外，还实现了 `MessageSource` 接口。

> [!warning] 约定：bean 名必须是 `messageSource`
> **默认情况下，ApplicationContext 将委派容器中一个名称为 `messageSource` 的 `MessageSource` 接口实现来完成 MessageSource 应该完成的职责。**
> **如果找不到这样一个名字的 MessageSource 实现，ApplicationContext 内部会默认实例化一个不含任何内容的 `StaticMessageSource` 实例**，以保证相应的方法调用。

```xml
<!-- 代码清单5-9  ApplicationContext 容器内使用的 messageSource 的配置实例 -->
<beans>
    <bean id="messageSource" class="org.springframework.context.support.
                                    ResourceBundleMessageSource">
        <property name="basenames">
            <list>
                <value>messages</value>
                <value>errorcodes</value>
            </list>
        </property>
    </bean>
</beans>
```
```java
ApplicationContext ctx = ...;
String fileMenuName = ctx.getMessage("menu.file", new Object[]{"F"}, Locale.US);
String editMenuName = ctx.getMessage("menu.file", null, Locale.US);
assertEquals("File(F)", fileMenuName);
assertEquals("Edit", editMenuName);
```

**1. 可用的 MessageSource 实现（Spring 提供三种）**

| 实现 | 定位 | 关键特性 |
|---|---|---|
| **`StaticMessageSource`** | `MessageSource` 接口的简单实现，**可以通过编程的方式添加信息条目** | **多用于测试，不应该用于正式的生产环境** |
| **`ResourceBundleMessageSource`** | 基于标准的 `java.util.ResourceBundle` 实现（对其父类 `AbstractMessageSource` 的行为进行了扩展） | **提供对多个 ResourceBundle 的缓存以提高查询速度**；对**参数化信息和非参数化信息的处理进行了优化**；对用于参数化信息格式化的 **`MessageFormat` 实例也进行了缓存**。**它是最常用的、用于正式生产环境下的 MessageSource 实现** |
| **`ReloadableResourceBundleMessageSource`** | 同样基于标准的 `java.util.ResourceBundle` 构建 | 通过 **`cacheSeconds` 属性**可以指定时间段，以**定期刷新并检查底层的 properties 资源文件是否有变更**。对于 properties 资源文件的加载方式也与 `ResourceBundleMessageSource` 有所不同，**可以通过 `ResourceLoader` 来加载信息资源文件**。**应该避免将信息资源文件放到 classpath 中**，因为这无助于它定期加载文件变更 |

> [!note] 三种实现都可以**独立于容器**在独立运行（Standalone 形式）的应用程序中使用，而**并非只能依托 ApplicationContext**。

```java
// 代码清单5-10  三种 MessageSource 实现类的简单使用演示
StaticMessageSource messageSource = new StaticMessageSource();
messageSource.addMessage("menu.file", Locale.US, "File");
messageSource.addMessage("menu.edit", Locale.US, "Edit");
assertEquals("File(F)", messageSource.getMessage("menu.file", new Object[]{"F"}, Locale.US));
assertEquals("Edit", messageSource.getMessage("menu.edit", null,"Edit", Locale.US));

ResourceBundleMessageSource messageSource = new ResourceBundleMessageSource();
messageSource.setBasenames(new String[] {"conf/messages"});   // 从 classpath 加载资源文件
assertEquals("File(F)", messageSource.getMessage("menu.file", new Object[]{"F"}, Locale.US));

ReloadableResourceBundleMessageSource messageSource = new
ReloadableResourceBundleMessageSource();
messageSource.setBasenames(new String[] {"file:conf/messages"});  // 从文件系统加载资源文件
assertEquals("File(F)", messageSource.getMessage("menu.file", new Object[]{"F"},
Locale.US));
```

> [!info] 建议复习原书图表：第 98 页 - 图 5-3（MessageSource 类层次结构）
> 核心结论：`AbstractMessageSource` 是三种实现的共同父类；若三种实现仍不能满足要求，**直接继承 `AbstractMessageSource` 然后覆写几个方法就行**，甚至可以直接实现 `MessageSource` 接口。

**2. `MessageSourceAware` 和 `MessageSource` 的注入**

- ApplicationContext 启动时**会自动识别容器中类型为 `MessageSourceAware` 的 bean 定义，并将自身作为 `MessageSource` 注入相应对象实例**。
- 但原书立场：这样一来**该业务对象对 ApplicationContext 容器的依赖性就太强了，显得容器具有较强的侵入性**。

> [!tip] 推荐做法：普通依赖注入
> **直接通过构造方法注入或者 setter 方法注入的方式声明依赖即可**，只要配置 bean 定义时，**将 ApplicationContext 容器内部的那个 `messageSource` 注入该业务对象**。

```java
// 代码清单5-11  依赖于 MessageSource 的 Validator 类定义以及相关注入配置
public class Validator
{
    private MessageSource messageSource;
    public ValidateResult validate(Object target)
    {
        // 执行相应验证逻辑
        // 如果有错误，通过 messageSource.getMessage(...) 获取相应信息并放入验证结果对象中
        // 返回验证结果（return result)
    }
    public MessageSource getMessageSource() { return messageSource; }
    public void setMessageSource(MessageSource msgSource) {
        this.messageSource = msgSource;
    }
    // …
}
```
```xml
<beans>
    <bean id="messageSource"
          class="org.springframework.context.support.ResourceBundleMessageSource">
        <property name="basenames">
            <list>
                <value>messages</value>
                <value>errorcodes</value>
            </list>
        </property>
    </bean>
    <bean id="validator" class="...Validator">
        <property name="messageSource" ref="messageSource"/>
    </bean>
</beans>
```

> [!note] 为什么 ApplicationContext 还要实现 MessageSource 接口
> 在**独立运行的应用程序（Standalone Application）**中，直接使用 MessageSource 的相应实现类就行；
> 但在 **Web 应用程序**中，**通常会公开 ApplicationContext 给视图（View）层**，这样**通过标签（tag）就可以直接访问国际化信息了**（第六部分详述）。

#### 5.3 容器内部事件发布（p100）

> [!abstract] 本节主线
> Java SE 标准自定义事件三角色（事件类型 / 监听器 / 发布者）→ Spring 容器内的对应物（`ApplicationEvent` / `ApplicationListener` / `ApplicationContext` 作为 `ApplicationEventPublisher`）→ 底层委派给 `ApplicationEventMulticaster`。

##### 5.3.1 自定义事件发布（p100）

Java SE 提供了实现自定义事件发布（Custom Event publication）功能的基础类：**`java.util.EventObject`** 类和 **`java.util.EventListener`** 接口。所有自定义事件类型可通过**扩展 `EventObject`** 来实现，事件监听器则**扩展自 `EventListener`**。

**步骤 1：给出自定义事件类型**

```java
// 代码清单5-12  针对方法执行事件的自定义事件类型定义
public class MethodExecutionEvent extends EventObject {
    private static final long serialVersionUID = -71960369269303337L;
    private String methodName;
    public MethodExecutionEvent(Object source) {
        super(source);
    }
    public MethodExecutionEvent(Object source,String methodName)
    {
        super(source);
        this.methodName = methodName;
    }
    public String getMethodName() { return methodName; }
    public void setMethodName(String methodName) { this.methodName = methodName; }
}
```

**步骤 2：定义并实现自定义事件监听器接口**

```java
// 代码清单5-13  自定义事件监听器 MethodExecutionEventListener 定义
public interface MethodExecutionEventListener extends EventListener {
    /**
     * 处理方法开始执行的时候发布的 MethodExecutionEvent 事件
     */
    void onMethodBegin(MethodExecutionEvent evt);
    /**
     * 处理方法执行将结束时候发布的 MethodExecutionEvent 事件
     */
    void onMethodEnd(MethodExecutionEvent evt);
}
```

```java
// 代码清单5-14  自定义事件监听器具体实现类 SimpleMethodExecutionEventListener 的定义
public class SimpleMethodExecutionEventListener implements
MethodExecutionEventListener {
    public void onMethodBegin(MethodExecutionEvent evt) {
        String methodName = evt.getMethodName();
        System.out.println("start to execute the method["+methodName+"].");
    }
    public void onMethodEnd(MethodExecutionEvent evt) {
        String methodName = evt.getMethodName();
        System.out.println("finished to execute the method["+methodName+"].");
    }
}
```

**步骤 3：组合事件类和监听器，发布事件**

```java
// 代码清单5-15  MethodExeuctionEventPublisher 事件发布者类定义
public class MethodExeuctionEventPublisher {
    private List<MethodExecutionEventListener> listeners = new
        ArrayList<MethodExecutionEventListener>();
    public void methodToMonitor()
    {
        MethodExecutionEvent event2Publish =
            new MethodExecutionEvent(this,"methodToMonitor");
        publishEvent(MethodExecutionStatus.BEGIN,event2Publish);
        // 执行实际的方法逻辑
        // ...
        publishEvent(MethodExecutionStatus.END,event2Publish);
    }
    protected void publishEvent(MethodExecutionStatus status,
    MethodExecutionEvent methodExecutionEvent) {
        List<MethodExecutionEventListener> copyListeners =
            new ArrayList<MethodExecutionEventListener>(listeners);
        for(MethodExecutionEventListener listener:copyListeners)
        {
            if(MethodExecutionStatus.BEGIN.equals(status))
                listener.onMethodBegin(methodExecutionEvent);
            else
                listener.onMethodEnd(methodExecutionEvent);
        }
    }
    public void addMethodExecutionEventListener(MethodExecutionEventListener listener)
    {
        this.listeners.add(listener);
    }
    public void removeListener(MethodExecutionEventListener listener)
    {
        if(this.listeners.contains(listener))
            this.listeners.remove(listener);
    }
    public void removeAllListeners()
    {
        this.listeners.clear();
    }
    public static void main(String[] args) {
        MethodExeuctionEventPublisher eventPublisher = new MethodExeuctionEventPublisher();
        eventPublisher.addMethodExecutionEventListener(new
            SimpleMethodExecutionEventListener());
        eventPublisher.methodToMonitor();
    }
}
```

> [!note] 事件发布者关注的两点
> 1. **具体时点上自定义事件的发布**：注意实现中对事件发布时点的监听器列表做了**一个安全复制（safe-copy）**，以**避免事件处理期间事件监听器的注册或移除操作影响处理过程**。另外**事件的发布是顺序执行**，所以为了不影响处理性能，**事件监听器的处理逻辑应该尽量简短**。
> 2. **自定义事件监听器的管理**：**容易出现问题的情况是，如果没有提供 remove 事件监听器的方法，那么注册的监听器实例会一直被引用，即使已经过期或废弃不用也依然存在 ⇒ 这会导致隐性的内存泄漏**（在任何事件监听器的处理上都可能出现这种问题）。

> [!info] 建议复习原书图表：第 103 页 - 图 5-4（自定义事件发布类结构图）
> 核心结论：整个 Java SE 标准自定义事件实现涉及**三个角色**——**自定义的事件类型、自定义的事件监听器、自定义的事件发布者**；事件类型继承 `java.io.Serializable`（经 `EventObject`）。

##### 5.3.2 Spring的容器内事件发布类结构分析（p103）

> [!note] 核心机制
> Spring 的 ApplicationContext 容器内部允许以 **`org.springframework.context.ApplicationEvent`** 的形式发布事件；**容器内注册的 `org.springframework.context.ApplicationListener` 类型的 bean 定义会被 ApplicationContext 容器自动识别**，它们负责监听容器内发布的所有 `ApplicationEvent` 类型的事件。

**三个角色**

| 角色 | 类/接口 | 说明 |
|---|---|---|
| **事件类型** | **`ApplicationEvent`** | Spring 容器内自定义事件类型，**继承自 `java.util.EventObject`，它是一个抽象类**，需要根据情况提供相应子类以区分不同情况 |
| **监听器** | **`ApplicationListener`** | 容器内使用的自定义事件监听器接口定义，**继承自 `java.util.EventListener`**。**ApplicationContext 容器在启动时，会自动识别并加载 EventListener 类型 bean 定义**，一旦容器内有事件发布将通知它们 |
| **发布者** | **`ApplicationContext`** | ApplicationContext 接口定义**还继承了 `ApplicationEventPublisher` 接口**，该接口提供 **`void publishEvent(ApplicationEvent event)`** 方法定义 ⇒ **ApplicationContext 容器担当的就是事件发布者的角色** |

**`ApplicationEvent` 默认提供的三个实现**

| 事件 | 发布时机 |
|---|---|
| **`ContextClosedEvent`** | **ApplicationContext 容器在即将关闭的时候**发布的事件类型 |
| **`ContextRefreshedEvent`** | **ApplicationContext 容器在初始化或者刷新的时候**发布的事件类型 |
| **`RequestHandledEvent`** | **Web 请求处理后**发布的事件；其有一子类 **`ServletRequestHandledEvent`** 提供特定于 Java EE 的 Servlet 相关事件 |

**实际实现：转包给 `ApplicationEventMulticaster`**

> ApplicationContext 容器的具体实现类**在实现事件的发布和事件监听器的注册方面并没事必躬亲，而是把这些活儿转包给了一个称作 `org.springframework.context.event.ApplicationEventMulticaster` 的接口**。

| 类 | 职责 |
|---|---|
| **`ApplicationEventMulticaster`**（接口） | 定义了**具体事件监听器的注册管理**以及**事件发布**的方法 |
| **`AbstractApplicationEventMulticaster`**（抽象实现类） | **实现了事件监听器的管理功能**；**出于灵活性和扩展性考虑，事件的发布功能则委托给了其子类** |
| **`SimpleApplicationEventMulticaster`**（子类实现） | **添加了事件发布功能的实现**；**默认使用了 `SyncTaskExecutor` 进行事件的发布** ⇒ **事件是同步顺序发布的** |

> [!note] 性能优化点
> 为了避免 `SyncTaskExecutor` 同步顺序发布**可能存在的性能问题**，我们可以**为其提供其他类型的 `TaskExecutor` 实现类**（`TaskExecutor` 的概念见第 31 章）。

> [!note] 容器启动时的检查（重要）
> **因为 ApplicationContext 容器的事件发布功能全部委托给了 `ApplicationEventMulticaster` 来做，所以容器启动伊始，就会检查容器内是否存在名称为 `applicationEventMulticaster` 的 `ApplicationEventMulticaster` 对象实例**：
> - **有的话就使用提供的实现**；
> - **没有则默认初始化一个 `SimpleApplicationEventMulticaster`** 作为将会使用的 `ApplicationEventMulticaster`。

> [!info] 建议复习原书图表：第 104 页 - 图 5-5（Spring 容器内事件发布实现类图）
> 核心结论：**ApplicationContext 只做门面，真正的"广播"由 `ApplicationEventMulticaster` 完成**；替换它只需在容器中放一个名为 `applicationEventMulticaster` 的 bean。

##### 5.3.3 Spring容器内事件发布的应用（p105）

> [!warning] 适用边界（原书明确）
> Spring 的 ApplicationContext 容器内的事件发布机制，**主要用于单一容器内的简单消息通知和处理，并不适合分布式、多进程、多容器之间的事件通知**。虽然可以通过 Spring 的 Remoting 支持"曲折一点"来实现较为复杂的需求，但是难免**弊大于利，失大于得**。其他消息机制处理较复杂场景或许更合适。

**为业务对象注入 `ApplicationEventPublisher` 的两种方式**

| 方式 | 说明 |
|---|---|
| **实现 `ApplicationEventPublisherAware` 接口** | ApplicationContext 类型容器启动时**会自动识别该类型的 bean 定义并将 ApplicationContext 容器本身作为 ApplicationEventPublisher 注入当前对象**（因为 ApplicationContext 容器本身就是一个 ApplicationEventPublisher） |
| **实现 `ApplicationContextAware` 接口** | 既然 ApplicationContext 本身就是一个 ApplicationEventPublisher，通过这种方式**几乎达到第一种方式相同的效果** |

**1. `MethodExecutionEvent` 的改装**

> [!note] 改装的关键原因
> 因为 **`ApplicationListener` 只通过 `void onApplicationEvent(ApplicationEvent event)` 这一个事件处理方法来处理事件**，所以现在**要在事件类中尽量保存必要的信息**（比如把"开始/结束"状态也放进事件里，而不是靠两个不同的回调方法区分）。

```java
// 代码清单5-16  改装后的 MethodExecutionEvent 类定义
public class MethodExecutionEvent extends ApplicationEvent {
    private static final long serialVersionUID = -71960369269303337L;
    private String methodName;
    private MethodExecutionStatus methodExecutionStatus;
    public MethodExecutionEvent(Object source) {
        super(source);
    }
    public MethodExecutionEvent(Object source,String methodName,
    MethodExecutionStatus methodExecutionStatus)
    {
        super(source);
        this.methodName = methodName;
        this.methodExecutionStatus = methodExecutionStatus;
    }
    public String getMethodName() { return methodName; }
    public void setMethodName(String methodName) { this.methodName = methodName; }
    public MethodExecutionStatus getMethodExecutionStatus() {
        return methodExecutionStatus;
    }
    public void setMethodExecutionStatus(MethodExecutionStatus methodExecutionStatus) {
        this.methodExecutionStatus = methodExecutionStatus;
    }
}
```

**2. `MethodExecutionEventListener`**

```java
public class MethodExecutionEventListener implements ApplicationListener {
    public void onApplicationEvent(ApplicationEvent evt) {
        if(evt instanceof MethodExecutionEvent)
        {   // 执行处理逻辑
        }
    }
}
```
> 注意：现在的 `MethodExecutionEventListener` **不再是接口，而是具体的 `ApplicationListener` 实现类**——`ApplicationListener` 已取代了原来 `MethodExecutionEventListener` 的角色。

**3. `MethodExeuctionEventPublisher` 改造**

```java
// 代码清单5-17  改造后的 MethodExeuctionEventPublisher 定义
public class MethodExeuctionEventPublisher implements ApplicationEventPublisherAware {
    private ApplicationEventPublisher eventPublisher;
    public void methodToMonitor()
    {
        MethodExecutionEvent beginEvt = new
            MethodExecutionEvent(this,"methodToMonitor",MethodExecutionStatus.BEGIN);
        this.eventPublisher.publishEvent(beginEvt);
        // 执行实际方法逻辑
        // ...
        MethodExecutionEvent endEvt = new
            MethodExecutionEvent(this,"methodToMonitor",MethodExecutionStatus.END);
        this.eventPublisher.publishEvent(endEvt);
    }
    public void setApplicationEventPublisher(ApplicationEventPublisher appCtx) {
        this.eventPublisher = appCtx;
    }
}
```

**4. 注册到 ApplicationContext 容器**

```xml
<bean id="methodExecListener" class="...MethodExecutionEventListener">
</bean>
<bean id="evtPublisher" class="...MethodExeuctionEventPublisher">
</bean>
```

> [!tip] 原书的两个延伸提示
> 1. **"如果尝试在每次发布事件的时候，将当前系统时间或者其他信息也通过 MethodExecutionEvent 传给具体的 ApplicationListener 处理，情况是否有所改观呢？你完全可以通过这样的方式来监控系统性能了！要知道，完全可以在这个的基础上往简单的 AOP 迈进哦！"**
> 2. Spring 的容器内事件发布机制**初步看来无法脱离容器单独使用**，不过**直接使用 `ApplicationEventMulticaster` 接口进行事件发布**也可以做到。

#### 5.4 多配置模块加载的简化（p107）

> [!note] 原书的定位判断
> "实际上，这也不算 ApplicationContext 比较突出的特色功能，只是**相对于 BeanFactory 来说，在这一点上做得更好**罢了。"

**为什么要拆分配置**：避免整个团队因某个资源独占而无法并行、高效地完成工作 ⇒ 通常将整个系统的配置信息**按照某种关注点进行分割**（按功能模块或按系统划分的层次等）。

| 容器 | 加载多个配置文件的写法 |
|---|---|
| **ApplicationContext** | **只要以 `String[]` 形式传入这些配置文件所在的路径**，即可构造并启动容器；**甚至可以使用通配符** |
| **BeanFactory** | 需要动用过多的代码（层层父子容器） |

```java
// 代码清单5-18  使用 ApplicationContext 加载多个配置文件
String[] locations = new String[]{ "conf/dao-tier.springxml",
                                   "conf/view-tier.springxml",
                                   "conf/business-tier.springxml"};
ApplicationContext container = new FileSystemXmlApplicationContext(locations);
// 或者
ApplicationContext container = new ClassPathXmlApplicationContext(locations);
// 甚至于使用通配符
ApplicationContext container = new FileSystemXmlApplicationContext("conf/**/*.springxml");
```

```java
// BeanFactory 的"损"对比（层层父子容器）
BeanFactory parentFactory  = new XmlBeanFactory(new FileSystemResource("conf/dao-tier.springxml"));
BeanFactory subFactory     = new XmlBeanFactory(new FileSystemResource("conf/view-tier.springxml"),parentFactory);
BeanFactory subsubFactory  = new XmlBeanFactory(new FileSystemResource("conf/business-tier.springxml"),subFactory);
BeanFactory container      = new XmlBeanFactory(new FileSystemResource("..."),sub...Factory);
```

> [!warning] `<import>` 方式的问题
> 也可以在主配置文件中使用 `<import>` 分别加载其余的配置文件，容器只加载主配置文件即可。**但使用 `<import>` 的问题在于：需要时刻关注主配置文件与其他配置文件的一致性。**

**`ClassPathXmlApplicationContext` 的另一个便利**：可以通过**指定 Classpath 中的某个类所处位置**来加载相应配置文件（例子来自 Spring 参考文档）：

```
com/
  foo/
    services.xml
    daos.xml
    MessengerService.class
```
```java
ApplicationContext ctx = new ClassPathXmlApplicationContext(
    new String[] {"services.xml", "daos.xml"}, MessengerService.class);
```
⇒ **不用指定每个配置文件的完整路径名**。

#### 5.5 小结（p110）

- ApplicationContext 是 Spring 在 BeanFactory 基础容器之上提供的另一个 IoC 容器实现，拥有许多 BeanFactory 所没有的特性：**统一的资源加载策略、国际化信息支持、容器内事件发布以及简化的多配置文件加载功能**。

> [!question] 第 5 章自测
> 1. Spring 为什么说 `java.net.URL` "名不副实"？给的两个理由是什么？
> 2. `DefaultResourceLoader` 的三段式查找逻辑？为什么 `getResource("D:/xx")` 得到的是 `ClassPathResource`？
> 3. `ResourceLoader` 与 `ResourcePatternResolver` 的区别？`classpath:` 与 `classpath*:` 的区别？
> 4. `AbstractApplicationContext` 如何同时具备 `getResource` 和 `getResources` 能力（继承 + 组合）？
> 5. 注入 `Resource` 类型时，BeanFactory 与 ApplicationContext 的差异？`ResourceEditor` 是怎么实现转换的？
> 6. `FileSystemXmlApplicationContext` 加了 `classpath:` 前缀后，容器启动后作为 ResourceLoader 的默认行为会改变吗？
> 7. `Locale.CHINA` / `Locale.US` / `Locale.ENGLISH` 的代码表示？
> 8. 三种 `MessageSource` 实现的适用场景？`messageSource` 这个 bean 名为什么必须是它？找不到会怎样？
> 9. `ApplicationEvent` 默认提供的三个实现分别何时发布？
> 10. `SimpleApplicationEventMulticaster` 默认用什么 `TaskExecutor`？有什么性能隐患？如何替换整个 Multicaster？
> 11. Spring 容器事件机制的适用边界是什么？

---

### 第6章 Spring IoC容器之扩展篇（p111）

> [!tip] 本章定位
> 承上启下：把 XML 时代的"自动绑定"平滑过渡到注解时代，并展望 Spring 3.0。**`@Autowired` 的本质 = 注解版的 byType 自动绑定**，这一句是理解全章的钥匙。

**本章内容**：Spring 2.5 的基于注解的依赖注入 / Spring 3.0 展望

#### 6.1 Spring 2.5的基于注解的依赖注入（p111）

> [!note] 一致性
> Spring 2.5 提供的基于注解的依赖注入功能**延续了 Spring 框架内在 IoC 容器设计与实现上的一致性**：**除了依赖关系的"表达"方式上的不同，底层的实现机制基本上保持一致**。
> 原书提示："基于 XML 配置方式的**自动绑定功能**，就是我们再次邂逅的第一位老朋友……"

##### 6.1.1 注解版的自动绑定（@Autowired）（p111）

**1. 从自动绑定（autowire）到 `@Autowired`**

```xml
<!-- XML 自动绑定版本 -->
<beans default-autowire="byType">
    <bean id="newsProvider" class="..FXNewsProvider" autowire="byType"/>
    <bean id="djNewsListener"  class="..DowJonesNewsListener"/>
    <bean id="djNewsPersister" class="..DowJonesNewsPersister"/>
</beans>
```

- 可以通过 **`default-autowire`** 指定默认的自动绑定方式，也可以通过每个 bean 定义上的 **`autowire`** 指定各自的自动绑定方式——**它们都是触发容器对相应对象给予依赖注入的标志**。
- **将自动绑定的标志用注解来表示时，也就得到了基于注解的依赖注入**，或者更确切地称为**基于注解的自动绑定**。

> [!note] `@Autowired` 的三个可标注位置
> 1. **域（Field）/ 属性（Property）**——**不管它们声明的访问限制符是 `private`、`protected` 还是 `public`**，只要标注了 `@Autowired`，它们所需要的依赖注入需求就都能够被满足；
> 2. **构造方法定义（Constructor）**——**相当于抢夺了原有自动绑定功能中 "constructor" 方式的权利**，它将**根据构造方法参数类型**来决定将什么样的依赖对象注入给当前对象；
> 3. **方法定义（Method）**——**不仅可以标注于传统的 setter 方法之上，而且还可以标注于任意名称的方法定义之上，只要该方法定义了需要被注入的参数**。

```java
// 代码清单6-1  使用 @Autowired 标注后的 FXNewsProvider（标注于构造方法）
public class FXNewsProvider
{
    private IFXNewsListener  newsListener;
    private IFXNewsPersister newPersistener;
    @Autowired
    public FXNewsProvider(IFXNewsListener newsListner, IFXNewsPersister newsPersister)
    {
        this.newsListener   = newsListner;
        this.newPersistener = newsPersister;
    }
}

// 标注于域（private 也可以）
public class FXNewsProvider
{
    @Autowired
    private IFXNewsListener  newsListener;
    @Autowired
    private IFXNewsPersister newPersistener;
}

// 代码清单6-2  标注于方法之上的 @Autowired 代码示例（任意方法名 setup）
public class FXNewsProvider
{
    private IFXNewsListener  newsListener;
    private IFXNewsPersister newPersistener;
    @Autowired
    public void setup(IFXNewsListener newsListener, IFXNewsPersister newPersistener)
    {
        this.newsListener   = newsListener;
        this.newPersistener = newPersistener;
    }
}
```

> [!note] `@Autowired` 比 byType 更灵活/更强大
> **与原有的 byType 类型的自动绑定方式类似，`@Autowired` 也是按照类型匹配进行依赖注入的**，只不过它比 byType 更加灵活、更加强大（体现在上面三个可标注位置）。

**容器如何知道哪些类标注了 `@Autowired`？**

```xml
<!-- 使用 @Autowired 之后，配置文件中就只剩下了一个个孤伶伶的 bean 定义 -->
<beans>
    <bean id="newsProvider"   class="..FXNewsProvider"/>
    <bean id="djNewsListener"  class="..DowJonesNewsListener"/>
    <bean id="djNewsPersister" class="..DowJonesNewsPersister"/>
</beans>
```

```java
// 代码清单6-3  容器遍历 @Autowired 并进行依赖注入的原型代码示例
Object[] beans = ...;
for(Object bean:beans)
{
    if(autowiredExistsOnField(bean))
    {
        Field f = getQulifiedField(bean);
        setAccessiableIfNecessary(f);
        f.set(getBeanByTypeFromContainer());
    }
    if(autowiredExistsOnConstructor(bean))
        ...
    if(autowiredExistsOnMethod(bean))
        ...
}
```

> [!note] 实现者：`AutowiredAnnotationBeanPostProcessor`（核心考点）
> 我们可以提供一个 Spring IoC 容器使用的 **`BeanPostProcessor` 自定义实现**，让它**在实例化 bean 定义的过程中检查当前对象是否有 `@Autowired` 标注的依赖需要注入**。
> **`org.springframework.beans.factory.annotation.AutowiredAnnotationBeanPostProcessor`** 就是 Spring 提供的用于这一目的的 `BeanPostProcessor` 实现 ⇒ **不用自己去实现它了**。

```xml
<beans>
    <bean class="org.springframework.beans.factory.annotation.
                 AutowiredAnnotationBeanPostProcessor"/>
    <bean id="newsProvider"   class="..FXNewsProvider"/>
    <bean id="djNewsListener"  class="..DowJonesNewsListener"/>
    <bean id="djNewsPersister" class="..DowJonesNewsPersister"/>
</beans>
```

> [!warning] 两个前提
> 1. **这需要使用 `ApplicationContext` 类型的容器**，否则还得做点儿多余的准备工作（因为 BeanFactory 不会自动识别 `BeanPostProcessor`，需手工 `addBeanPostProcessor`——呼应 4.4.3）。
> 2. 原书吐槽：**"看着依赖注入相关的信息，一半分散在 Java 源代码中（`@Autowired` 标注的信息），一半依然留在 XML 配置文件里，你心里一定觉得很不爽……这不是折腾人吗？"** ⇒ 这就引出 6.1.3 的 **classpath-scanning**。

**2. `@Qualifier` 的陪伴**

> [!note] 问题与解法
> **`@Autowired` 是按照类型进行匹配的**——当标注的依赖在容器中**只能找到一个实例**与之对应时还好；**要是能够同时找到两个或者多个同一类型的对象实例**，容器就不知道该选哪个 ⇒ 需要用某种方式告诉它。
> **`@Qualifier` 实际上是 byName 自动绑定的注解版**——既然容器无法自己从多个同一类型的实例中选取，我们就**用 `@Qualifier` 直接点名要哪个**。

```xml
<beans>
    <bean class="org.springframework.beans.factory.annotation.
                 AutowiredAnnotationBeanPostProcessor"/>
    <bean id="newsProvider"       class="..FXNewsProvider"/>
    <bean id="djNewsListener"     class="..DowJonesNewsListener"/>
    <bean id="reutersNewsListner" class="..ReutersNewsListener"/>
    <bean id="djNewsPersister"    class="..DowJonesNewsPersister"/>
</beans>
```
```java
// 标注于属性域
public class FXNewsProvider
{
    @Autowired
    @Qualifier("reutersNewsListner")
    private IFXNewsListener  newsListener;
    @Autowired
    private IFXNewsPersister newPersistener;
}

// 代码清单6-4  标注于方法参数之上的 @Qualifier
public class FXNewsProvider
{
    @Autowired
    public void setup(@Qualifier("reutersNewsListner") IFXNewsListener
    newsListener, IFXNewsPersister newPersistener)
    {
        this.newsListener   = newsListener;
        this.newPersistener = newPersistener;
    }
}
```

> 除此之外，**`@Qualifier` 还可以用于标注注解类型**，这主要用于**自定义 `@Qualifier`** 的场合（详见 Spring 2.5 参考文档）。

##### 6.1.2 @Autowired之外的选择——使用JSR250标注依赖注入关系（p113）

> [!note] 另一套注解
> Spring 2.5 的基于注解的依赖注入，除 Spring 提供的 `@Autowired` + `@Qualifier` 之外，**还可以使用 JSR250 的 `@Resource`、`@PostConstruct` 以及 `@PreDestroy`** 对相应类进行标注，这同样可以达到依赖注入的目的。

**`@Resource`**

> [!warning] 行为准则不同（对比考点）
> **`@Resource` 遵循的是 byName 自动绑定形式的行为准则**——IoC 容器将根据 `@Resource` 所指定的**名称**，到容器中查找 **beanName 与之对应的实例**，然后将查找到的对象实例注入给 `@Resource` 所标注的对象。（而 `@Autowired` 默认 byType。）

```java
public class FXNewsProvider
{
    @Resource(name="djNewsListener")
    private IFXNewsListener  newsListener;
    @Resource(name="djNewsPersister")
    private IFXNewsPersister newPersistener;
}
```
- JSR250 规定：如果 `@Resource` 标注于属性域或者方法之上，相应的容器将负责把指定的资源注入给当前对象 ⇒ **除了直接在属性域上标注，还可以在构造方法或者普通方法定义上标注 `@Resource`，这与 `@Autowired` 能够存在的地方大致相同**。

**`@PostConstruct` 与 `@PreDestroy`**

> [!note] 它们不属于依赖注入
> **确切地说，`@PostConstruct` 和 `@PreDestroy` 不是服务于依赖注入的，它们主要用于标注对象生命周期管理相关方法**——**这与 Spring 的 `InitializingBean` 和 `DisposableBean` 接口，以及配置项中的 `init-method` 和 `destroy-method` 起到类似的作用**。

```java
// 代码清单6-5  使用 @PostConstruct 和 @PreDestroy 标注对象的生命周期管理方法
public class LifecycleEnabledClass
{
```

```java
    @PostConstruct
    public void setup()
    {
    }
    @PreDestroy
    public void destroy()
```
> （代码清单 6-5 结尾在语料中被截断，`destroy()` 方法体缺失。）

> [!note] 同样需要 `BeanPostProcessor` 牵线搭桥
> **"天上永远不会掉馅饼"**——就像 `@Autowired` 需要 `AutowiredAnnotationBeanPostProcessor` 一样，**JSR250 的这些注解同样需要一个 `BeanPostProcessor` 帮助它们实现自身的价值**，它就是 **`org.springframework.context.annotation.CommonAnnotationBeanPostProcessor`**。

```xml
<beans>
    <bean class="org.springframework.context.annotation.CommonAnnotationBeanPostProcessor"/>
    <bean id="newsProvider"   class="..FXNewsProvider"/>
    <bean id="djNewsListener"  class="..DowJonesNewsListener"/>
    <bean id="djNewsPersister" class="..DowJonesNewsPersister"/>
</beans>
```

**一劳永逸：`<context:annotation-config/>`**

```xml
<!-- 代码清单6-6  使用 <context:annotation-config/> 激活注解的相关功能 -->
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:p="http://www.springframework.org/schema/p"
       xsi:schemaLocation="
       http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans-2.5.xsd
       http://www.springframework.org/schema/context
       http://www.springframework.org/schema/context/spring-context-2.5.xsd">
    <context:annotation-config/>
    <bean id="newsProvider" class="..FXNewsProvider"/>
    <!-- 其他 bean 定义 -->
</beans>
```

> [!note] "一举四得"
> `<context:annotation-config>` **不但帮我们把 `AutowiredAnnotationBeanPostProcessor` 和 `CommonAnnotationBeanPostProcessor` 注册到容器，同时还会把 `PersistenceAnnotationBeanPostProcessor` 和 `RequiredAnnotationBeanPostProcessor` 一并进行注册**——可谓一举四得。

> [!warning] 派系问题
> Spring 的 `@Autowired` + `@Qualifier` 和 JSR250 的 `@Resource` 等注解**属于两个派系**。要实现依赖注入的话，**使用一个派别的注解就可以了**。既然 `<context:annotation-config>` 对两个派系都提供了 BeanPostProcessor 的支持，**混合使用也是没有问题的，只要别造成使用上的混乱就行**。

##### 6.1.3 将革命进行得更彻底一些（classpath-scanning功能介绍）（p115）

**要解决的问题**：到目前为止，我们还是需要将相应对象的 bean 定义**一个个地添加到 IoC 容器的配置文件中**，唯一区别只是不用在配置文件中明确指定依赖关系了。**既然用注解表达依赖注入关系，为什么不搞得彻底一点儿，将那些几乎"光秃秃"的 bean 定义从配置文件中彻底消灭？**

> [!note] classpath-scanning 的工作流程
> 1. 使用相应注解标注组成应用程序的相关类；
> 2. **`classpath-scanning` 功能从某一顶层包（base package）开始扫描**；
> 3. **扫描到某个类标注了相应的注解之后，就会提取该类的相关信息，构建对应的 `BeanDefinition`**；
> 4. **把构建完的 `BeanDefinition` 注册到容器**；
> 5. 之后 `BeanPostProcessor` 为 `@Autowired` / `@Resource` 所提供的注入"有东西拿"了。

```xml
<!--  classpath-scanning 功能的触发由 <context:component-scan> 决定 -->
<!--  只能在 XSD 形式（也只能是 XSD 形式）的配置文件中添加 -->
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans-2.5.xsd
           http://www.springframework.org/schema/context
           http://www.springframework.org/schema/context/spring-context-2.5.xsd">
    <context:component-scan base-package="org.spring21"/>
</beans>
```
> 提示：**如果要扫描的类定义存在于不同的源码包下面，也可以为 `base-package` 指定多个以逗号分隔的扫描路径。**

**可扫描的注解类型**

| 注解 | 语义 |
|---|---|
| **`@Component`** | `<context:component-scan>` **默认扫描的注解类型** |
| **`@Repository`** | 在 `@Component` 语义基础上**细化**后的注解 |
| **`@Service`** | 同上 |
| **`@Controller`** | 同上 |

> [!note] 选型建议
> **`@Component` 的语义更广、更宽泛，而 `@Repository`、`@Service` 和 `@Controller` 的语义则更具体。所以，同样对于服务层的类定义来说，使用 `@Service` 标注它，要比使用 `@Component` 更为确切。**

```java
// 代码清单6-7  使用 @Component 标注后的 FXNews 相关类定义
@Component
public class FXNewsProvider
@Autowired
private IFXNewsListener  newsListener;
@Autowired
private IFXNewsPersister newPersistener;

@Component("djNewsListener")
public class DowJonesNewsListener implements IFXNewsListener

@Component
public class DowJonesNewsPersister implements IFXNewsPersister
```

> [!note] 默认命名规则
> `<context:component-scan>` 扫描相关类定义并添加到容器时，**会使用一种默认的命名规则来生成那些添加到容器的 bean 定义的名称（beanName）**。比如 `DowJonesNewsPersister` 通过默认命名规则将获得 **`dowJonesNewsPersister`** 作为 bean 定义名称。
> 想改变这一默认行为，可以像上面 `DowJonesNewsListener` 对应的 `@Component` 那样，**指定一个自定义的名称**。
> **另一种方法**：使用自定义实现的 **`BeanNameGenerator`**，通过 `<context:component-scan>` 的 **`name-generator` 属性**指定我们自己的 `BeanNameGenerator` 实现类来替换掉默认的。

```java
ApplicationContext ctx = new ClassPathXmlApplicationContext("../conf.xml");
FXNewProvider provider = (FXNewProvider)ctx.getBean("FXNewsProvider");
provider.getAndPersistNews();
```

> [!warning] 命名规则的"小小的差异"（原书脚注）
> 上面通过 **`FXNewsProvider`（首字母大写）** 作为 bean 定义名称来获取实例——**对于开头都是大写的类名来说，bean 定义名称实际上就相当于类名，这与默认的命名生成规则有些小小的差异**。

> [!note] `<context:component-scan>` "多管闲事"
> 我们没有使用 `<context:annotation-config>` 甚至没有直接添加相应 BeanPostProcessor，**`FXNewsProvider` 仍然获得了依赖注入**——因为这个得怪 `<context:component-scan>` "多管闲事"，**它同时将 `AutowiredAnnotationBeanPostProcessor` 和 `CommonAnnotationBeanPostProcessor` 一并注册到了容器中**。
> 如果非要自己通过 `<context:annotation-config>` 或直接添加相关 BeanPostProcessor 来满足需求，**可以将 `<context:component-scan>` 的 `annotation-config` 属性值从默认的 `true` 改为 `false`**。

```xml
<!-- 代码清单6-8  <context:component-scan> 部分嵌套配置项的使用示例 -->
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans-2.5.xsd
           http://www.springframework.org/schema/context
           http://www.springframework.org/schema/context/spring-context-2.5.xsd">
    <context:component-scan base-package="org.spring21">
        <context:include-filter type="annotation"
                                expression="cn.spring21.annotation.FXService"/>
        <context:exclude-filter type="aspectj" expression="..."/>
    </context:component-scan>
</beans>
```

> [!note] 过滤器的 4 种 type
> **`include-filter` 和 `exclude-filter` 可以使用的 `type` 类型有 `annotation`、`assignable`、`regex` 和 `aspectj` 四种。**
> 上例中：**增加了 `@FXService` 作为新的被扫描注解对象**，并**使用 aspectj 表达式排除某些扫描结果**。
> （语料中 `exclude-filter` 的 `expression` 值因 OCR 排版错位在下一行，实际应为某个 AspectJ 表达式。）

#### 6.2 Spring 3.0展望（p117）

> [!tip] 本节是"展望"，属于历史视角，复习时知道方向即可
> **Java 5 是 Java 平台发展史上的一个里程碑**，带来了**泛型（Generics）**、**注解**等新特性。Spring 3.0 的发布将顺应这种形势，**对现有的 API 进行全线升级**（"现有代码库将接受一个大手术"）。

**泛型化的例子（Spring 3.0 M2）**

```java
public interface FactoryBean<T> {
    T getObject() throws Exception;
    Class<? extends T> getObjectType();
    boolean isSingleton();
}
public interface ApplicationListener<E extends ApplicationEvent> extends EventListener {
    void onApplicationEvent(E event);
}
```

> [!note] "泛型"的译名（原书观点）
> "generics 有的翻译成'模板'，有的翻译成'泛型'。如果硬要翻译的话，我倾向于'泛型'，因为'模板'已经有了其他的含义，很容易引起混淆以及交流障碍。"

**设想：基于注解的工厂方法（Annotation-based Factory method）**

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface FactoryMethod {
}

public class AnyFactory {
    @FactoryMethod
    public <T> T create(Class<T> clazz)
    {   // 创建并返回相应的实例
        try {
            return clazz.newInstance();
        } catch (InstantiationException e) {
            // …
            return null;
        } catch (IllegalAccessException e) {
            return null;
        }
    }
}
```

> [!note] 两种可能的实现思路
> 1. **classpath-scanning 时顺带处理**：在对标注了 `@Component` 或其他注解的类进行处理的同时，**也稍带检查一下当前类是否也标注了 `@FactoryMethod`**；如果是，**则进一步将工厂方法相关信息添加到相应的 `BeanDefinition`**。
> 2. **新增一个 `BeanFactoryPostProcessor` 实现类**：由它**统一做 `@FactoryMethod` 的相关处理**。不过这需要 `BeanFactoryPostProcessor` 接口开放更多一些的接口（Spring 3.0 M2 的 Javadoc 中可以发现这样的迹象）。

#### 6.3 小结（p119）

- Spring 最初并不支持基于注解的依赖注入；Spring 2.5 引入时**在"维护整个框架设计与实现的一致性"与"引入这种依赖注入方式对整个框架的冲击"之间做出了权衡**。最终结果：**整体上保持了框架内的一致性，同时又提供了足够的基于注解的依赖注入表达能力**。
- **"虽然我们还会部分地依赖于容器的配置文件，但通过 20% 的工作却可以带来 80% 的效果，这本身已经是最好的结果了。"**
- 实际开发的"坎儿"：**对于第三方提供的类库，肯定没法给其中的相关类标注 `@Component` 之类的注解** ⇒ 此时**结合使用基于配置文件的依赖注入方式**。**毕竟，基于 XML 的依赖注入方式是 Spring 提供的最基本、也最为强大的表达方式了！**

> [!question] 第 6 章自测
> 1. `@Autowired` 有哪三个可标注位置？它本质是哪种自动绑定的注解版？
> 2. 让 `@Autowired` 生效的 `BeanPostProcessor` 叫什么？JSR250 的呢？`<context:annotation-config/>` 一共注册了几个？
> 3. `@Autowired` 与 `@Resource` 的匹配准则差异（byType vs byName）？
> 4. `@PostConstruct` / `@PreDestroy` 对应 Spring 的哪些机制？
> 5. `<context:component-scan>` 默认扫描哪 4 个注解？默认 beanName 生成规则？如何改变？
> 6. 为什么没配 `<context:annotation-config>`，`@Autowired` 也能生效？如何关掉这个"多管闲事"？
> 7. include/exclude-filter 有哪 4 种 type？

---

## 第三部分 Spring AOP框架

> [!abstract] 本部分主线（第 7–12 章）
> `AOP 概念与 Java 实现机制（7）→ Spring AOP 实现机制 = 代理模式 + 动态代理 + CGLIB（8）→ Spring AOP 一世：编程式 ProxyFactory（9）→ Spring AOP 二世：@AspectJ 与基于 Schema 的 AOP（10）→ 案例（11）→ 扩展（12）`。
> 记忆锚点：**Spring AOP 只支持方法执行（Method Execution）类型的 Joinpoint；Aspect 之于 AOP = Class 之于 OOP。**

### 第7章 一起来看AOP（p122）

> [!tip] 本章定位
> 纯概念章，但**AOP 六元组（Joinpoint / Pointcut / Advice / Aspect / Weaving / Target Object）必须背下来**，后面 5 章全部建立在它之上。

**本章内容**：AOP 的尴尬 / AOP 走向现实 / Java 平台上的 AOP 实现机制 / AOP 国家的公民

**背景**：软件开发一直在寻求更高效、更易维护甚至更易扩展的方式。
- 提高开发效率 ⇒ 对开发使用的语言进行抽象（从汇编到各种高级语言）；
- 便于维护和扩展 ⇒ 对某些相同的功能进行归类并使之模块化（从**过程化编程 Procedural Programming** 到**面向对象编程 OOP**）。

> [!note] OOP/OOSD 的死角（引入 AOP 的动机）
> 以 CREDIT 项目（贷款业务管理系统）为例：
> - **业务需求**（顾客贷款申请、顾客信息管理、贷款信息管理、贷款发放回收等）⇒ 通过面向对象方法**很容易按照功能划分模块并完成开发**；**需求与其具体实现之间的关系基本上是一对一的**，可以在系统中某一个确定的点找到针对这种需求的实现。
> - **系统需求**（为调试/监控加的**日志记录**、方法执行前的**安全检查**等）⇒ **要将这些需求以面向对象的方式实现并集成到整个系统中，就不是一个需求对应一个实现那么简单了**。这些需求的实现代码会**遍及所有业务对象**。
>
> **随着业务对象增加，对应关系会从 1:1 变成 1:3、1:4、1:100 甚至更多** ⇒ 开发和维护难度急剧上升。
>
> ⇒ **AOP 全称为 Aspect-Oriented Programming，中文通常翻译为面向方面编程**。使用 AOP，我们可以对类似于 **Logging 和 Security 等系统需求进行模块化的组织**，简化系统需求与实现之间的对比关系。
> **这些系统需求是系统中的横切关注点（cross-cutting concern）**——就像一把把刀"恶狠狠"地**横切**到我们组织良好的各个业务功能模块之上。**AOP 引入了 `Aspect` 的概念，用来以模块化的形式对系统中的横切关注点进行封装。`Aspect` 之对于 AOP，就相当于 `Class` 之对于 OOP。**

> [!info] 建议复习原书图表：第 123 页 - 图 7-1 / 图 7-2 / 第 124 页 - 图 7-3
> - 图 7-1：业务需求模块之间关系清晰（一对一）。
> - 图 7-2：加入日志记录与安全检查后，一个系统需求对应多个业务对象实现（1:N）。
> - 图 7-3：核心结论——**系统需求是"横切"到业务功能模块之上的横切关注点**，OOP 无法模块化它们，这正是 AOP 要补的位。

#### 7.1 AOP的尴尬（p124）

> [!note] 核心比喻：积木与维度
> - Class 类型的积木块**在一个空间面上摆放**，Aspect 类型的积木块**在另一个空间面上摆放** ⇒ 得到一座**立体的**美丽城堡。
> - **OOP 的空间 + AOP 的空间就可以构建一个完美的系统**。
> - **但由于当前技术所限，我们可以构造出 AOP 使用的各个积木块，却无法构建属于 AOP 的独有空间。**

**俄罗斯方块的比喻**

| 比喻元素 | 对应现实 |
|---|---|
| 俄罗斯方块的游戏空间 | **OOP 现在的空间** |
| 那几个特定形状的砖头 | 系统业务模块划分（"就那儿个特定的砖头形状"） |
| 想方设法把每一层填满 | 用 OOP 解决所有问题 |
| **最省事的办法** | **从我们所处的维度，直接使用合适的砖头把遗漏的空间填补上** |
| AOP 应该在另一个空间内才能提供最大便利 | **AOP 现在没有主权** |

> [!warning] 关键结论（一句话记住）
> **现时代的 AOP 实现都需要"寄生"于 OOP 的主权领土中，系统的维度也依然保持曾经 OOP 持有的"维度世界纪录"。**
> 这就是所谓"AOP 的尴尬"——AOP 不是取代 OOP，而是**寄生**在 OOP 之上的补足。

#### 7.2 AOP走向现实（p125）

**AOL 概念**：与 OOP 需要相应的语言支持一样，AOP 也需要某种语言以帮助实现相应的概念实体，统称这些实现 AOP 的语言为 **AOL（Aspect-Oriented Language）**（原书调侃：不要跟 American On Line 混淆）。

> [!note] AOL 与系统实现语言的关系
> - **AOL 可以与系统实现语言相同**（如系统实现语言为 Java，相应的 AOL 也可以为 Java）；
> - **AOL 并非一定要与系统实现语言相同**，它也可以是其他语言，比如 **AspectJ 是扩展自 Java 的一种 AOL**，显然与系统实现语言属于不同的两种语言。

**已有的 AOP 语言扩展**：`AspectJ`、`AspectC`、`AspectC++`、`Aspect.Net`、`AspectL (Lisp)`、`AspectPHP` …

> [!note] 两个关键术语
> 1. **宿主语言 / 寄生语言**：**系统实现语言通常称为系统中使用的 AOL 的"寄生语言"**。
> 2. **织入（Weave）**：**将 AOP 组件集成到 OOP 组件的过程，在 AOP 中称之为织入（Weave）过程**。
>    **织入过程是处于 AOP 和 OOP 的开发过程之外的，而且对于整个系统的实现是透明的**——开发者只需关注业务需求实现或系统需求实现，开发完成后通过织入过程将整个软件系统集成。

> [!info] 历史
> Xerox 公司的 **PARC（Palo Alto Research Center）**提出 AOP 的早期理论之后，Java 业界各种 AOP 框架就如雨后春笋般涌现。

##### 7.2.1 静态AOP时代（p125）

- 即**第一代 AOP**，以**最初的 AspectJ** 为杰出代表。
- 特点：**相应的横切关注点以 Aspect 形式实现之后，会通过特定的编译器，将实现后的 Aspect 编译并织入到系统的静态类中**。比如 AspectJ 会使用 **`ajc` 编译器**将各个 Aspect 以 **Java 字节码**的形式编译到系统的各个功能模块中。
- **EJB 所提供的声明性事务等 AOP 关注点的实现，也应该归入第一代 AOP 行列**（实现机制不同，但特点一样）。

| | 说明 |
|---|---|
| **优点** | **Aspect 直接以 Java 字节码的形式编译到 Java 类中，Java 虚拟机可以像通常一样加载 Java 类运行**（因为编译完成的 Aspect 是完全符合 Java 类规范的），**不会对整个系统的运行造成任何的性能损失** |
| **缺点** | **灵活性不够**——如果横切关注点需要改变织入到系统的位置，**就需要重新修改 Aspect 定义文件，然后使用编译器重新编译 Aspect 并重新织入到系统中** |

##### 7.2.2 动态AOP时代（p126）

- 又称**第二代 AOP**，大都**通过语言提供的各种动态特性来实现 Aspect 织入到当前系统的过程**。**JBoss AOP、Spring AOP 以及 Nanning** 等都属于此列。
- **在 AspectJ 融合了 AspectWerkz 框架之后，也引入了动态织入的行为**，从而成为现在 Java 界**唯一一个同时支持静态 AOP 和动态 AOP 特性的 AOP 实现产品**。

| | 说明 |
|---|---|
| **特点** | 第二代 AOP 的 AOL **大都采用 Java 语言实现**，AOP 的各种概念实体全部都是普通的 Java 类，**很容易开发和集成**；Aspect 跟 Class 一样最终以 Class 身份作为系统的一等公民存在 |
| **与静态 AOP 最大的不同** | **AOP 的织入过程在系统运行开始之后进行**，而不是预先编译到系统类中 |
| **配置载体** | **织入信息大都采用外部 XML 文件格式保存** ⇒ **可以在调整织入点以及织入逻辑单元的同时，不必变更系统其他模块；甚至在系统运行的时候，也可以动态更改织入逻辑** |
| **代价** | **不可避免地引入性能问题**——因为动态 AOP 的实现产品**大都在类加载或者系统运行期间，采用对系统字节码进行操作的方式**来完成 Aspect 到系统的织入，难免造成一定的运行时性能损失。**但随着 JVM 版本的提升，对反射以及字节码操作技术的更好支持，这样的性能损失在逐渐减少，大多数情况下可以容忍** |

#### 7.3 Java平台上的AOP实现机制（p126）

> [!abstract] 五种机制（必背对比表）
> 动态代理 / 动态字节码增强 / Java 代码生成 / 自定义类加载器 / AOL 扩展

##### 7.3.1 动态代理（p126）

- **JDK 1.3 之后引入了动态代理（Dynamic Proxy）机制**，可以在运行期间**为相应的接口（Interface）动态生成对应的代理对象**。
- 做法：**将横切关注点逻辑封装到动态代理的 `InvocationHandler` 中**，然后在系统运行期间，根据横切关注点需要织入的模块位置，将横切逻辑织入到相应的代理类中。

| 优点/缺点 | 说明 |
|---|---|
| **唯一缺点（或优点）** | **所有需要织入横切关注点逻辑的模块类都得实现相应的接口**，因为**动态代理机制只针对接口有效** |
| 性能 | 动态代理是在运行期间使用反射，相对于编译后的静态类的执行，**性能上可能稍逊一些** |

> **Spring AOP 默认情况下采用这种机制实现 AOP 机能。Nanning 也是，只支持动态代理机制。**

##### 7.3.2 动态字节码增强（p126）

- 原理：**只要交给 Java 虚拟机运行的文件符合 Java class 规范，程序的运行就没有问题**。通常 class 文件由 `javac` 编译而成，但**也可以使用 ASM 或者 CGLIB 等 Java 工具库，在程序运行期间动态构建字节码的 class 文件**。
- 做法：**为需要织入横切逻辑的模块类在运行期间，通过动态字节码增强技术生成相应的子类，将横切逻辑加到这些子类中**，让应用程序在执行期间使用的是这些动态生成的子类。

| | 说明 |
|---|---|
| **相对动态代理的优势** | **即使模块类没有实现相应的接口，我们依然可以对其进行扩展**，而不像动态代理那样受限于接口 |
| **不足** | **如果需要扩展的类以及类中的实例方法等声明为 `final` 的话，则无法对其进行子类化的扩展** |

> **Spring AOP 在无法采用动态代理机制进行 AOP 功能扩展的时候，会使用 CGLIB 库的动态字节码增强支持来实现 AOP 的功能扩展。**

##### 7.3.3 Java代码生成（p127）

- 如果你接触过早期的 EJB 开发，就已经接触了这种类型的 AOP 实现：
  - 容器内**声明性事务支持**；
  - **CMP 类型的实体 Bean 只需要声明接口，而不用给出相应的接口实现类**；
  - 大多数应用服务器提供商都会提供**特定的 EJB 部署工具**。
- **事务属于跨越整个系统的一种横切关注点，所以 EJB 容器提供的声明性事务支持属于一种 AOP 功能模块实现**，但早期 EJB 容器在实现这一功能时**大多会采用 Java 代码生成技术**——这就是我们不需要提供 CMP 的接口实现类的原因。
- 流程：**EJB 容器根据部署描述符文件提供的织入信息，为相应的功能模块类生成对应的 Java 代码，然后通过部署工具或者部署接口编译 Java 代码生成相应的 Java 类**。
- 现状：**这种方式比较古老，也就早期的 EJB 容器使用最多，现在已经退休了。**

##### 7.3.4 自定义类加载器（p127）

- 原理：**所有的 Java 程序的 class 都要通过相应的类加载器（Classloader）加载到 Java 虚拟机之后才可以运行**。默认的类加载器会读取 class 字节码文件并按规范解析加载。**如果我们能够在这个 class 文件加载到虚拟机运行期间，将横切逻辑织入到 class 文件的话**，就完成了 AOP 和 OOP 的融合。
- 做法：**自定义类加载器通过读取外部文件规定的织入规则和必要信息，在加载 class 文件期间就可以将横切逻辑添加到系统模块类的现有逻辑中，然后将改动后的 class 交给 Java 虚拟机运行**（原书："偷梁换柱得漂亮，不是吗？"）。

| | 说明 |
|---|---|
| **优势** | **通过类加载器，我们基本可以对大部分类以及相应的实例进行织入，功能与之前的几种方式相比当然强大很多** |
| **最大问题** | **类加载器本身的使用**——**某些应用服务器会控制整个的类加载体系**，所以在这样的场景下使用可能会造成一定的问题 |

> **JBoss AOP 和已经并入 AspectJ 项目的 AspectWerkz 框架都是采用自定义类加载器的方式实现。**

##### 7.3.5 AOL扩展（p127）

- **AOL 扩展是最强大、也最难掌握的一种方式**，前面提到的 **AspectJ** 就属于这种方式。
- 特点：**AOP 的各种概念在 AOL 中大都有一一对应的实体**，我们可以使用扩展过的 AOL 实现任何 AOP 概念实体甚至 OOP 概念实体（比如 Aspect 以及 Class）。

| 优点 | 说明 |
|---|---|
| 表达力 | **所有的 AOP 概念在 AOL 中得到了最完美的表达**；横切关注点逻辑在进行织入之前，可以自由自在地存活在自己的"国度"中 |
| 类型检查 | **具有强类型检查**，基本可以对横切关注点要切入的系统运行时点有更全面的控制 |
| 性能 | **可以编译到静态类以提升系统运行性能**；**Java 虚拟机可以像加载平常类那样加载已经织入相应逻辑的 AOP 组件所在的类文件并运行** |

> [!warning] 代价与原书立场
> **该方式强大的代价就是：你需要重新学习一门扩展了旧有的语言的 AOL 或者全新的 AOL。**
> 原书建议：**"建议你在看完 Spring AOP 框架之后，再做你的决定，因为我们的观点一贯是 K.I.S.S.（Keep It Simple Stupid）。"**

#### 7.4 AOP国家的公民（p128）

> [!warning] 术语说明（原书明确）
> 因为 AOP 的一些术语在各个框架中可能存在差异，**没有一个统一的规定**，所以下面大部分概念**都是以 AspectJ 中的概念为主线**，穿插其他 AOP 框架中特有概念的说明。
> 另外，**AOP 的一些术语本来就不统一，所以各个概念会以英文原文阐述，而不会给出相应的中文翻译**——"只要你知道这个单词代表的 AOP 语意就可以了，就好像你知道 'Spring' 代表一个 Java 框架……而没有必要非要跟人说'这个春天框架怎么怎么的'"。

##### 7.4.1 Joinpoint（p128）

**定义**：**要进行织入过程，我们需要知道在系统的哪些执行点上进行织入操作，这些将要在其之上进行织入操作的系统执行点就称之为 `Joinpoint`。**

> [!info] 建议复习原书图表：第 128 页 - 图 7-6（一般程序流程图）
> 以 `HelloBean` 为例：可以在 **HelloBean 初始化的执行点**织入、在 **`helloMethod` 方法被调用的执行点**织入、在 **`helloMethod` 方法内部执行的开始时点**织入、在 **`message` 字段被设置或者取得的执行点**织入。
> 核心结论：**基本上，只要允许，程序执行过程中的任何时点都可以作为横切逻辑的织入点，而所有这些执行时点都是 Joinpoints。**

**常见的 Joinpoint 类型**

| Joinpoint 类型 | 说明 |
|---|---|
| **方法调用（Method Call）** | **当某个方法被调用的时候所处的程序执行点**（图 7-6 中后面三个"圆圈"标记的时点） |
| **方法调用执行（Method Call execution）** | 称之为**方法执行**或许更简洁，**代表的是某个方法内部执行开始时点**，应与"方法调用"类型区分 |
| **构造方法调用（Constructor Call）** | 程序执行过程中**对某个对象调用其构造方法进行初始化的时点** |
| **构造方法执行（Constructor Call Execution）** | **某个对象构造方法内部执行的开始时点**，与构造方法调用的关系类似于方法执行与方法调用 |
| **字段设置（Field Set）** | 对象的某个属性**通过方法被设置或者直接被设置的时点**。本质是对象的属性被设置，**通过 setter 方法设置还是直接设置触发的时点是相同的** |
| **字段获取（Field Get）** | 对象相应属性**被访问的时点**，可以通过 getter 方法访问，也可以直接访问 |
| **异常处理执行（Exception Handler Execution）** | 程序执行过程中，**在某些类型异常抛出后，对应的异常处理逻辑执行的时点** |
| **类初始化（Class initialization）** | **类中某些静态类型或者静态块的初始化时点** |

> [!note] 方法调用 vs 方法执行（重要区分）
> **方法调用（method call）是在调用对象上的执行点，而方法执行（method execution）则是在被调用到的方法逻辑执行的时点。对于同一对象，方法调用要先于方法执行。**

```java
// 代码清单7-1  初始化型 Joinpoint 示例
class FooBar
{
    static
    {
        // 初始化 log4j
        BasicConfigurator.configure();
    }
    private Foo attribute;
    // 其他方法定义
}
```

> [!warning] 并非所有时点都受支持
> **比如程序中某个循环开始的时点也可以作为一种 Joinpoint，但较难捕捉，所以现在的 AOP 产品大都不支持该类型的 Joinpoint。**（某些位置具体实现产品捕捉困难，或"付出太多却可能收效甚微"。）

##### 7.4.2 Pointcut（p130）

**定义**：**`Pointcut` 概念代表的是 `Joinpoint` 的表述方式。** 将横切逻辑织入当前系统的过程中，**需要参照 Pointcut 规定的 Joinpoint 信息，才可以知道应该往系统的哪些 Joinpoint 上织入横切逻辑**。

- 例：**"系统中 HelloBean 类的 `helloMethod()` 方法被调用的所有 Joinpoint"**——这就是用自然语言声明的一个 Pointcut，它指定了系统中符合条件的一组 Joinpoint。

**1. Pointcut 的表述方式**

| 方式 | 特点 | 使用者 |
|---|---|---|
| **直接指定 Joinpoint 所在方法名称** | 表述方式**比较简单，而且功能单一**，通常只限于支持方法级别 Joinpoint 的 AOP 框架；**通常只限于 Joinpoint 较少且较为简单的情况** | 简单的 AOP 框架 |
| **正则表达式** | **比较普遍的表达方式**，可以充分利用正则表达式的强大功能来归纳表述需要符合某种条件的多组 Joinpoint | **几乎现在大部分的 Java 平台的 AOP 产品都支持，包括 JBoss AOP、Spring AOP 以及 AspectWerkz** |
| **使用特定的 Pointcut 表述语言** | **最为强大、灵活性最好**，但具体实现起来可能过于复杂（需要设计语法、实现解释器等） | **AspectJ** |

> [!note] Spring 的进步
> **Spring 从发布 2.0 版本之后，借助于 AspectJ 的 Pointcut 表述语言解释器，现在也支持使用 AspectJ 的 Pointcut 表述语言来指定 Pointcut。**

**2. Pointcut 运算**

> 假设某一学校中的每个学生都算作单独的 Joinpoint（表 7-1）：

| Pointcut 声明 | Pointcut 声明的意思 |
|---|---|
| `Pointcut.Males` | 全校所有男同学 |
| `Pointcut.Females` | 全校所有女同学 |
| `Pointcut.MalesOfGrade2Class1` | 二年级一班所有男同学 |
| `Pointcut.FemalesOfGrade2Class1` | 二年级一班所有女同学 |

> 表 7-2（Pointcut 逻辑运算示例，语料中该表 OCR 错位，逻辑含义如下）：

| 逻辑运算 | 运算结果 |
|---|---|
| `Pointcut.MalesOfGrade2Class1 || Pointcut.FemalesOfGrade2Class1` | 二年级一班全体学生 |
| `Pointcut.Males || Pointcut.Females` | 全校学生 |

> [!note] 语法差异
> **具体使用的逻辑运算语法会因 AOP 产品实现的不同而不同**——比如在 **Spring 的配置文件中使用 `and`、`or` 等单词作为逻辑运算符**，而在 **AspectJ 中则可以使用 `&&` 以及 `||`**（"不要忘了，AspectJ 可是扩展自 Java 的哦，所以运算符能相同就相同了"）。

##### 7.4.3 Advice（p131）

**定义**：**`Advice` 是单一横切关注点逻辑的载体，它代表将会织入到 Joinpoint 的横切逻辑。如果将 `Aspect` 比作 OOP 中的 `Class`，那么 `Advice` 就相当于 `Class` 中的 `Method`。**

**1. Before Advice**

- **在 Joinpoint 指定位置之前执行的 Advice 类型**。通常**不会中断程序执行流程**，但如果必要，**可以通过在 Before Advice 中抛出异常的方式来中断当前程序流程**。
- 如果将被织入到**方法执行类型的 Joinpoint**，那么这个 Before Advice 就会**先于方法执行而执行**。
- 常见用途：**做一些系统的初始化工作，比如设置系统初始值、获取必要系统资源等**。要用它封装安全检查的逻辑"也不是不可以"，但**通常情况下我们会使用另一种形式的 Advice**。

**2. After Advice**（可细分为三种）

| 类型 | 执行条件 |
|---|---|
| **After returning Advice** | **只有当前 Joinpoint 处执行流程正常完成后**（比如方法执行正常返回而没有抛出异常），才会执行 |
| **After throwing Advice**（又称 **Throws Advice**） | **只有在当前 Joinpoint 执行过程中抛出异常的情况下**，才会执行 |
| **After Advice**（或许称 **After (Finally) Advice** 更为确切） | **不管 Joinpoint 处执行流程是正常终了还是抛出异常都会执行，就好像 Java 中的 `finally` 块一样** |

> [!info] 建议复习原书图表：第 132 页 - 图 7-8（各种 Advice 的执行时机）
> 以方法执行类型的 Joinpoint 为例，代码结构为 `try { // method logic; return; } catch(Exception e) { // ex process } finally { // final process }`：
> - **Before Advice** 在 `try` 之前；
> - **After Returning Advice** 在正常 `return` 处；
> - **After Throwing Advice** 在 `catch` 块；
> - **After (Finally) Advice** 在 `finally` 块。
> 核心结论：**这四种 Advice 与 Java 的 try/catch/finally 结构一一对应，记住这张图就记住了执行时机。**

**3. Around Advice**

- **AOP Alliance 属下的 AOP 实现大都采用拦截器（Interceptor）的叫法**，但完成的功能是一样的。
- **Around Advice 对附加其上的 Joinpoint 进行"包裹"，可以在 Joinpoint 之前和之后都执行相应的逻辑，甚至于中断或者忽略 Joinpoint 处原来程序流程的执行**。
- **既然 Around Advice 可以在前后都执行逻辑，那么它自然可以完成 Before Advice 和 After Advice 的功能。不过通常情况下，还是应该根据场景选用更为具体的 Advice 类型。**

> [!tip] 原书的汉字比喻（很形象）
> "Around" 这个字，**中间的那一"口"就是 Joinpoint，上下一横就好像是要执行的逻辑**：
> - **正常情况**：像一个 **"巨"** 字——执行完 Joinpoint 之前的逻辑后，**会接着走 Joinpoint**，然后才是 Joinpoint 之后的逻辑。
> - **"居心叵测"**：当我们只是希望在 Joinpoint 之前和之后执行横切逻辑，而**忽略原来 Joinpoint 处的逻辑执行**的时候，就是"居心叵测"了。

> **应用场景非常广泛**——**J2EE 中 Servlet 规范提供的 `Filter` 功能实际上就是 Around Advice 的一种体现**。使用它，我们就可以完成"资源初始化"、"安全检查"之类横切系统的关注点。

**4. Introduction**

- **在 AspectJ 中称 Inter-Type Declaration，在 JBoss AOP 中称 Mixin**，都指的是同一种类型的 Advice。
- **与之前的几种 Advice 类型不同，`Introduction` 不是根据横切逻辑在 Joinpoint 处的执行时机来区分的，而是根据它可以完成的功能而区别于其他 Advice 类型。**
- 功能：**`Introduction` 可以为原有的对象添加新的特性或者行为**。比喻："你是一个普通公民，当让你穿军装、带军帽，添加了军人类型的 Introduction 之后，你就拥有军人的特性或者行为。"

> [!note] 性能对比
> **AspectJ 采用静态织入的形式，那么对象在使用的时候，Introduction 逻辑已经是编译织入完成的 ⇒ 理论上来说，AspectJ 提供的 Introduction 类型的 Advice，在现有 Java 平台上的 AOP 实现中是性能最好的。**
> **而像 JBoss AOP 或者 Spring AOP 等采用动态织入的 AOP 实现，Introduction 的性能则要稍逊一筹。**

##### 7.4.4 Aspect（p133）

**定义**：**`Aspect` 是对系统中的横切关注点逻辑进行模块化封装的 AOP 概念实体。通常情况下，`Aspect` 可以包含多个 `Pointcut` 以及相关 `Advice` 定义。**

```java
// 代码清单7-2  AspectJ 风格定义的 Aspect 声明
aspect AjStyleAspect
{
    // pointcut 定义
    pointcut query(): call(public * get*(*));
    pointcut update(): execution(public void update*(..));
    // advice 定义
    before(): query() {}
    after() returning: update() {}
}
```

> [!note] Spring AOP 的对应情况
> **Spring AOP 最初没有"完全"确切的实体对应真正的 Aspect 的概念。在 2.0 发布后，因为集成了 AspectJ，所以可以通过使用 `@AspectJ` 的注解并结合普通的 POJO 来声明 Aspect。**

##### 7.4.5 织入和织入器（p133）

> 毛主席诗句："一桥飞架南北，天堑变通途"——**织入（Weaving）过程就是飞架 AOP 和 OOP 的那座桥**。只有经过织入过程之后，以 Aspect 模块化的横切关注点才会集成到 OOP 的现存系统中。**完成织入过程的那个人，就称之为织入器（Weaver）。**

| AOP 实现 | 织入器 |
|---|---|
| **AspectJ** | 专门的编译器 **`ajc`** |
| **JBoss AOP** | **自定义的类加载器** |
| **Spring AOP** | 使用一组类来完成最终的织入操作，**`ProxyFactory` 类则是 Spring AOP 中最通用的织入器** |

> 总之，**Java 平台各 AOP 实现的织入器形式不一而足，唯一相同的就是它们的职责，即完成横切关注点逻辑到系统的最终织入。**

##### 7.4.6 目标对象（p133）

**定义**：**符合 Pointcut 所指定的条件，将在织入过程中被织入横切逻辑的对象，称为目标对象（Target Object）。**

> [!info] 建议复习原书图表：第 133 页 - 图 7-9（把所有这些概念组织到一个场景后的全景图）
> 核心结论：`Aspect = Pointcut + Advice`，织入器（Weaver）依据 Pointcut 找到目标对象（Target Object）的 Joinpoint，把 Advice 织入进去——**这六个概念构成了 AOP 的完整闭环。**

#### 7.5 小结（p134）

- AOP 是近年流行起来的一种软件开发模式。本章先简短介绍 AOP 产生的背景，然后**对 Java 平台上各种 AOP 框架及产品的实现原理和方式进行了简单的剖析**，再介绍 AOP 王国中的各位公民，在此基础上开始真正的 Spring AOP 之旅。

> [!question] 第 7 章自测
> 1. 为什么 OOP 无法模块化"系统需求"？横切关注点指什么？
> 2. "AOP 的尴尬"指什么？为什么说 AOP 现在"寄生"于 OOP？
> 3. 静态 AOP 与动态 AOP 的优缺点对比？
> 4. Java 平台上实现 AOP 的五种机制？各自的局限？Spring AOP 默认用哪个、兜底用哪个？
> 5. Joinpoint 的 8 种常见类型？方法调用与方法执行的区别？
> 6. Pointcut 的三种表述方式？Spring 2.0 起额外支持哪种？
> 7. Advice 的四种（含 After 三种细分）执行时机？Around 与 Servlet Filter 的关系？
> 8. Introduction 是什么？为什么 AspectJ 的 Introduction 性能最好？

---

### 第8章 Spring AOP概述及其实现机制（p135）

**本章内容**：Spring AOP 概述 / Spring AOP 的实现机制

#### 8.1 Spring AOP概述（p135）

> [!note] 地位
> **Spring AOP 是 Spring 核心框架的重要组成部分**，通常认为它**与 Spring 的 IoC 容器以及 Spring 框架对其他 Java EE 服务的集成共同组成了 Spring 框架的"质量三角"**。

> [!info] 建议复习原书图表：第 135 页 - 图 8-1（Spring 框架的"质量三角"）
> 核心结论：三个顶点分别是 **Spring AOP**、**Spring IoC 容器**、**轻量级服务抽象（对其他 Java EE 服务的集成）**——三者共同支撑 Spring 框架。

**Spring AOP 的设计哲学**

| 要点 | 说明 |
|---|---|
| **AOL = Java** | Spring AOP 采用 **Java 作为 AOP 的实现语言（AOL）**，较之像 AspectJ 那种语言扩展型的 AOP 实现，**可以更快捷地融入开发过程，学习曲线相对要平滑得多** |
| **"20% / 80%"** | **"它不打算将所有的 AOP 需求全部囊括在内，而是要以有限的 20% 的 AOP 支持，来满足 80% 的 AOP 需求"** |
| **兜底方案** | **如果觉得 Spring AOP 无法满足你所需要的那 80% 之外的需求，那么求助于 AspectJ 好了，Spring AOP 对 AspectJ 也提供了很好的集成** |
| **稳定性** | **Spring AOP 从最初的框架发布以来，一直保持稳定的 AOP 模型。即使 2.0 引入了 AspectJ 的支持，但总的设计和实现依然延续最初的设想，也就是使用动态代理机制，构建基于 Java 语言的简单而强大的 AOP 框架** |

#### 8.2 Spring AOP的实现机制（p136）

> [!note] 核心结论
> **Spring AOP 属于第二代 AOP，采用动态代理机制和字节码生成技术实现。**
> 与最初的 AspectJ 采用编译器将横切逻辑织入目标对象不同，**动态代理机制和字节码生成都是在运行期间为目标对象生成一个代理对象，而将横切逻辑织入到这个代理对象中，系统最终使用的是织入了横切逻辑的代理对象，而不是真正的目标对象。**

##### 8.2.1 设计模式之代理模式（p136）

**代理的现实类比**：房地产中介、网络代理……**代理处于访问者与被访问者之间，可以隔离这两者之间的直接交互**，访问者与代理打交道就好像在跟被访问者打交道一样。**代理能够在转发访问请求之前或者之后加入特定的逻辑**（如安全访问限制，或者像房产中介那样抽取一定的中介费）。

**代理模式涉及的 4 种角色**（图 8-2）

| 角色 | 说明 |
|---|---|
| **`ISubject`** | **该接口是对被访问者或者被访问资源的抽象**。在严格的设计模式中，这样的抽象接口是必须的；但往宽了说，**某些场景下不使用类似的统一抽象接口也是可以的** |
| **`SubjectImpl`** | **被访问者或者被访问资源的具体实现类**（你要访问某位明星，`SubjectImpl` 就是那位明星；你要买房子，`SubjectImpl` 就是房主） |
| **`SubjectProxy`** | **被访问者或者被访问资源的代理实现类**，**该类持有一个 `ISubject` 接口的具体实例**（此处即 `SubjectImpl` 的实例） |
| **`Client`** | **代表访问者的抽象角色**，将会访问 `ISubject` 类型的对象或者资源。**Client 无法直接请求其真正要访问的资源 `SubjectImpl`，而是必须要通过 `ISubject` 资源的访问代理类 `SubjectProxy` 进行** |

> [!info] 建议复习原书图表：第 137 页 - 图 8-3（`SubjectImpl` 和 `SubjectProxy` 之间的调用关系）
> `SubjectImpl` 和 `SubjectProxy` 都实现了相同的接口 `ISubject`，而 `SubjectProxy` 内部持有 `SubjectImpl` 的引用。
> 核心结论：**`SubjectProxy.request()` 中可以在 `subject.request()` 前后插入逻辑（pre-process / post-process），甚至可以不转发请求**——这就是横切逻辑的落脚点。

**在转发请求前后能做什么**

1. **在转发之前记录方法执行开始时间，在转发之后记录结束时间** ⇒ 对 `request()` 执行时间进行检测；
2. **只在转发之后对返回结果进行覆盖，返回不同的值**；
3. **甚至不做请求转发** ⇒ 不会有 `SubjectImpl` 的访问发生（"如果你不希望某人访问你的 SubjectImpl，这种场景正好适合"）。

> [!note] 与 AOP 的衔接
> **代理对象 `SubjectProxy` 就像是 `SubjectImpl` 的影子，只不过这个影子通常拥有更多的功能。如果 `SubjectImpl` 是系统中的 Joinpoint 所在的对象（即目标对象），那么就可以为这个目标对象创建一个代理对象，然后将横切逻辑添加到这个代理对象中。系统使用这个代理对象运行的时候，原有逻辑的实现和横切逻辑就完全融合到一个系统中。**

**静态代理的致命问题**

```java
// 代码清单8-1  ServiceControlSubjectProxy 定义
// 需求：拦截系统中所有的 request() 方法，每天午夜 0 点到次日 6 点之间，request 调用不被接受
public class ServiceControlSubjectProxy implements ISubject {
    private static final Logger logger = LogFactory.getLog(ServiceControlSubjectProxy.class);
    private ISubject subject;
    public ServiceControlSubjectProxy(ISubject s)
    {
        this.subject = s;
    }
    public String request() {
        TimeOfDay startTime   = new TimeOfDay(0,0,0);
        TimeOfDay endTime     = new TimeOfDay(5,59,59);
        TimeOfDay currentTime = new TimeOfDay();
        if(currentTime.isAfter(startTime) && currentTime.isBefore(endTime))
            return null;
        String originalResult = subject.request();
        return "Proxy:" + originalResult;
    }
}
```
```java
ISubject target = new SubjectImpl();
ISubject finalSubject = new ServiceControlSubjectProxy(target);
finalSubject.request();
// 访问控制相关逻辑已经包含在请求的处理逻辑中
```

```java
// 代码清单8-2  IRequestable 及其实现类
public interface IRequestable
{
    void request();
}
public class RequestableImpl implements IRequestable
{
    public void request()
    {
        System.out.println("request processed in RequestableImpl");
    }
}
```
```java
// 代码清单8-3  ServiceControlRequestableProxy 定义
public class ServiceControlRequestableProxy implements IRequestable {
    private static final Logger logger =
        LogFactory.getLog(ServiceControlRequestableProxy.class);
    private IRequestable requestable;
    public ServiceControlRequestableProxy(IRequestable requestable)
    {
        this.requestable = requestable;
    }
    public void request() {
        TimeOfDay startTime   = new TimeOfDay(0,0,0);
        TimeOfDay endTime     = new TimeOfDay(5,59,59);
        TimeOfDay currentTime = new TimeOfDay();
        if(currentTime.isAfter(startTime) && currentTime.isBefore(endTime))
            return;
        requestable.request();
    }
}
```
```java
IRequestable target = new RequestableImpl();
IRequestable proxy  = new ServiceControlRequestableProxy(target);
proxy.request();
// 横切逻辑现在已经织入到代理对象中
```

> [!warning] 静态代理的死穴（必考）
> **虽然 Joinpoint 相同（`request()` 方法的执行），但是对应的目标对象类型是不一样的。针对不一样的目标对象类型，我们要为其单独实现一个代理对象。而实际上，这些代理对象所要添加的横切逻辑是一样的。**
> **当系统中存在成百上千的符合 Pointcut 匹配条件的目标对象时（悲观点说，目标对象类型都不同），我们就要为这成百上千的目标对象创建成百上千的代理对象……这么玩会死人的！**
> ⇒ 结论：**为对应的目标对象创建静态代理，原理上可行，但具体应用上存在问题**，所以要寻找其他方法。

##### 8.2.2 动态代理（p139）

> **JDK 1.3 之后引入了一种称之为动态代理（Dynamic Proxy）的机制**。使用该机制，**我们可以为指定的接口在系统运行期间动态地生成代理对象**，从而走出最初使用静态代理实现 AOP 的窘境。

**实现组成**：**一个类和一个接口**——**`java.lang.reflect.Proxy` 类**和 **`java.lang.reflect.InvocationHandler` 接口**。

```java
// 代码清单8-4  RequestCtrlInvocationHandler 定义
public class RequestCtrlInvocationHandler implements InvocationHandler {
    private static final Log logger =
        LogFactory.getLog(RequestCtrlInvocationHandler.class);
    private Object target;
    public RequestCtrlInvocationHandler(Object target)
    {
        this.target = target;
    }
    public Object invoke(Object proxy, Method method, Object[] args)
    throws Throwable {
        if(method.getName().equals("request"))
        {
            TimeOfDay startTime   = new TimeOfDay(0,0,0);
            TimeOfDay endTime     = new TimeOfDay(5,59,59);
            TimeOfDay currentTime = new TimeOfDay();
            if(currentTime.isAfter(startTime) && currentTime.isBefore(endTime))
            {
                logger.warn("service is not available now.");
                return null;
            }
            return method.invoke(target, args);
        }
        return null;
    }
}
```

```java
// 代码清单8-5  使用 Proxy 和 RequestCtrlInvocationHandler 生成代理实例
ISubject subject = (ISubject)Proxy.newProxyInstance(
    ProxyRunner.class.getClassLoader(),
    new Class[]{ISubject.class},
    new RequestCtrlInvocationHandler(new SubjectImpl()));
subject.request();

IRequestable requestable = (IRequestable)Proxy.newProxyInstance(
    ProxyRunner.class.getClassLoader(),
    new Class[]{IRequestable.class},
    new RequestCtrlInvocationHandler(new RequestableImpl()));
requestable.request();
```

> [!note] 三个关键结论
> 1. **即使还有更多的目标对象类型，只要它们依然织入的横切逻辑相同，用 `RequestCtrlInvocationHandler` 一个类并通过 `Proxy` 为它们生成相应的动态代理实例就可以满足要求。**
> 2. **当 `Proxy` 动态生成的代理对象上相应的接口方法被调用时，对应的 `InvocationHandler` 就会拦截相应的方法调用，并进行相应处理。**
> 3. **`InvocationHandler` 就是我们实现横切逻辑的地方，它是横切逻辑的载体，作用跟 `Advice` 是一样的。** ⇒ 在使用动态代理机制实现 AOP 的过程中，**可以在 `InvocationHandler` 的基础上细化程序结构，并根据 Advice 的类型分化出对应不同 Advice 类型的程序结构**（稍后就能看到 Spring AOP 中的不同 Advice 类型实现以及结构规格）。

> [!warning] 动态代理的局限
> **因为动态代理机制只能对实现了相应 Interface 的类使用，如果某个类没有实现任何的 Interface 就无法使用动态代理机制为其生成相应的动态代理对象。**

> [!note] Spring AOP 的默认策略（必考）
> 1. **默认情况下，如果 Spring AOP 发现目标对象实现了相应 Interface，则采用动态代理机制为其生成代理对象实例；**
> 2. **而如果目标对象没有实现任何 Interface，Spring AOP 会尝试使用一个称为 CGLIB（Code Generation Library）的开源的动态字节码生成类库，为目标对象生成动态的代理对象实例。**

> [!tip] 延伸阅读
> 参考 `java.lang.reflect.Proxy` 和 `java.lang.reflect.InvocationHandler` 的 Javadoc；*Java Reflection in Action*（Manning, 2005）有一章专门讲解动态代理机制。

##### 8.2.3 动态字节码生成（p141）

**原理**：**我们可以对目标对象进行继承扩展，为其生成相应的子类，而子类可以通过覆写来扩展父类的行为，只要将横切逻辑的实现放到子类中，然后让系统使用扩展后的目标对象的子类，就可以达到与代理模式相同的效果了。`Subclass instanceof Superclass == true`，不是吗？**

> [!info] 建议复习原书图表：第 141 页 - 图 8-5（CGLIB 的继承扩展）
> 核心结论：**CGLIB 通过生成目标类的子类来扩展行为**，与 JDK 动态代理的"实现同一接口"路线不同——因此它**不要求目标类实现接口**，但**无法覆写 `final` 方法**。

- **但使用继承的方式扩展对象定义，也不能像静态代理模式那样，为每个不同类型的目标对象都单独创建相应的扩展子类 ⇒ 我们要借助于 CGLIB 这样的动态字节码生成库，在系统运行期间动态地为目标对象生成相应的扩展子类。**

```java
// 演示目标类（没有实现任何接口）
public class Requestable {
    public void request()
    {
        System.out.println("rq in Requestable without implementing any interface");
    }
}
```

> **CGLIB 可以对实现了某种接口的类，或者没有实现任何接口的类进行扩展。** 但已经可以使用动态代理机制来扩展实现了某种接口的目标类，所以这里主要演示**没有实现任何接口的目标类**如何使用 CGLIB 扩展。

```java
// 代码清单8-6  RequestCtrlCallback 类定义
public class RequestCtrlCallback implements MethodInterceptor {
    private static final Log logger =
        LogFactory.getLog(RequestCtrlCallback.class);
    public Object intercept(Object object, Method method, Object[] args,
    MethodProxy proxy) throws Throwable {
        if(method.getName().equals("request"))
        {
            TimeOfDay startTime   = new TimeOfDay(0,0,0);
            TimeOfDay endTime     = new TimeOfDay(5,59,59);
            TimeOfDay currentTime = new TimeOfDay();
            if(currentTime.isAfter(startTime) && currentTime.isBefore(endTime))
            {
                logger.warn("service is not available now.");
                return null;
            }
            return proxy.invokeSuper(object, args);
        }
        return null;
    }
}
```
```java
Enhancer enhancer = new Enhancer();
enhancer.setSuperclass(Requestable.class);
enhancer.setCallback(new RequestCtrlCallback());
Requestable proxy = (Requestable)enhancer.create();
proxy.request();
```

> [!note] 要点
> - 要实现 `net.sf.cglib.proxy.Callback`，但**更多的时候会直接使用 `net.sf.cglib.proxy.MethodInterceptor` 接口**（`MethodInterceptor` 扩展了 `Callback` 接口）。
> - **通过为 `enhancer` 指定需要生成的子类对应的父类，以及 Callback 实现，`enhancer` 最终为我们生成了需要的代理对象实例。**
> - **使用 CGLIB 对类进行扩展的唯一限制就是无法对 `final` 方法进行覆写。**
> - CGLIB 官网：`http://cglib.sourceforge.net`（原书吐槽："能够找到的文档不是很多，这个应该算 CGLIB 的缺憾吧……读其代码或许更切实际一些。"）

#### 8.3 小结（p142）

- 在进入 Spring AOP 的腹地之前，先对 Spring AOP 的概况进行了介绍，接着一起探索了 Spring AOP 的实现机制，**包括最原始的代理模式，直至最终的动态代理与动态字节码生成**。

> [!question] 第 8 章自测
> 1. Spring 框架的"质量三角"是哪三个？
> 2. Spring AOP 的"20% / 80%"设计哲学是什么意思？
> 3. 代理模式的 4 种角色？`SubjectProxy` 能在转发前后做什么？
> 4. 静态代理为什么"会死人"？动态代理如何解决？
> 5. `Proxy` + `InvocationHandler` 的配合关系？`InvocationHandler` 对应 AOP 的哪个概念？
> 6. Spring AOP 什么时候用 JDK 动态代理、什么时候用 CGLIB？
> 7. CGLIB 的唯一限制是什么？`Enhancer` 的三步用法？

---

### 第9章 Spring AOP一世（p143）

> [!abstract] 本章主线
> **Spring AOP 第一代（Spring 2.0 之前）的编程式用法**：`Joinpoint（9.1）→ Pointcut（9.2）→ Advice（9.3）→ Aspect/Advisor（9.4）→ 织入 ProxyFactory（9.5）→ TargetSource（9.6）`。
> 记忆锚点：**Spring AOP 只支持方法执行（Method Execution）类型的 Joinpoint**。

**本章内容**：Spring AOP 中的 Joinpoint / Spring AOP 中的 Pointcut / Spring AOP 中的 Advice / Spring AOP 中的 Aspect / Spring AOP 的织入 / TargetSource

> [!note] 两代划分
> **从 Spring 的 AOP 框架第一次发布，到 Spring 2.0 发布之前的 AOP 实现，是 Spring 第一代 AOP 实现。Spring 2.0 发布后的 AOP 实现是第二代。**
> **不过划分归划分，Spring AOP 的底层实现机制却一直没变，唯一改变的，是各种 AOP 概念实体的表现形式以及 Spring AOP 的使用方式。**

#### 9.1 Spring AOP中的Joinpoint（p143）

> [!warning] 核心限制（必考）
> **在 Spring AOP 中，仅支持方法级别的 Joinpoint。更确切地说，只支持方法执行（Method Execution）类型的 Joinpoint。**
> 虽然 Spring AOP 仅提供方法拦截，但是**在实际的开发过程中，这已经可以满足 80% 的开发需求了**。

**三个原因**

| # | 原因 |
|---|---|
| **(1)** | Spring AOP 要提供一个**简单而强大的 AOP 框架**，**并不想因大而全使得框架本身过于臃肿**。"如果能够仅付出 20% 的努力，就能够得到 80% 的回报，这难道不是很好吗？"——**K.I.S.S.（Keep It Simple, Stupid）原则**指导我们抛弃旧有的 EJB2 时代的思想和模式，它同样适用在这里 |
| **(2)** | **对于类中属性（Field）级别的 Joinpoint，如果提供这个级别的拦截支持，那么就破坏了面向对象的封装**，而且**完全可以通过对 setter 和 getter 方法的拦截达到同样的目的** |
| **(3)** | **如果应用需求非常特殊，完全超出了 Spring AOP 提供的那 80% 的需求支持，不妨求助于现有的其他 AOP 实现产品，如 AspectJ**。目前来看，**AspectJ 是 Java 平台对 AOP 支持最完善的产品**，同时 Spring AOP 也提供了对 AspectJ 的支持。（**不过需要注意的是，AspectJ 也不是完全支持所有类型的 Joinpoint，如程序中的循环结构。**） |

#### 9.2 Spring AOP中的Pointcut（p144）

**顶层抽象**：Spring 中以接口定义 **`org.springframework.aop.Pointcut`** 作为其 AOP 框架中所有 Pointcut 的最顶层抽象。

```java
public interface Pointcut {
    ClassFilter getClassFilter();
    MethodMatcher getMethodMatcher();
    Pointcut TRUE = TruePointcut.INSTANCE;
}
```

> [!note] 为什么把类型匹配和方法匹配分开定义
> **`ClassFilter` 和 `MethodMatcher` 分别用于匹配将被执行织入操作的对象以及相应的方法。** 之所以将类型匹配和方法匹配分开定义，是因为：
> 1. **可以重用不同级别的匹配定义**；
> 2. **可以在不同的级别或者相同的级别上进行组合操作**；
> 3. **或者强制让某个子类只覆写（Override）相应的方法定义**等。

**`ClassFilter`** —— 对 Joinpoint 所处的对象进行 **Class 级别的类型匹配**

```java
public interface ClassFilter {
    boolean matches(Class clazz);
    ClassFilter TRUE = TrueClassFilter.INSTANCE;
}
```

- **当织入的目标对象的 Class 类型与 Pointcut 所规定的类型相符时，`matches` 方法将会返回 `true`，否则返回 `false`**（意味着不会对这个类型的目标对象进行织入操作）。

```java
public class FooClassFilter{
    public boolean matches(Class clazz){
        return Foo.class.equals(clazz);
    }
}
```
> 如果类型对所捕捉的 Joinpoint 无所谓，**Pointcut 中使用的 `ClassFilter` 可以直接使用 `ClassFilter TRUE = TrueClassFilter.INSTANCE;`**——当 Pointcut 中返回的 ClassFilter 类型为该类型实例时，**Pointcut 的匹配将会针对系统中所有的目标类以及它们的实例进行**。

**`MethodMatcher`** —— 相对复杂，"重头戏可不能单薄"

```java
public interface MethodMatcher {
    boolean matches(Method method, Class targetClass);
    boolean isRuntime();
    boolean matches(Method method, Class targetClass, Object[] args);
    MethodMatcher TRUE = TrueMethodMatcher.INSTANCE;
}
```

> [!note] 两个 `matches` 方法的分界线就是 `isRuntime()` 方法
> 在对对象具体方法进行拦截的时候，**可以忽略每次方法执行的时候调用者传入的参数，也可以每次都检查这些方法调用参数，以强化拦截条件**。
> 以 `public boolean login(String username, String password)` 为例：
> - 只想在 `login` 方法之前**插入计数功能** ⇒ `login` 方法的参数对于 Joinpoint 捕捉**就是可以忽略的**；
> - 想在用户登录时**对某个用户做单独处理**（如不让其登录或给予特殊权限）⇒ **这个方法的参数就是在匹配 Joinpoint 的时候必须要考虑的**。

| | **StaticMethodMatcher** | **DynamicMethodMatcher** |
|---|---|---|
| `isRuntime()` | **返回 `false`** | **返回 `true`** |
| 是否考虑方法参数 | **不会考虑具体 Joinpoint 的方法参数** | **每次都对方法调用的参数进行匹配检查** |
| 执行的 matches 方法 | **只有 `boolean matches(Method method, Class targetClass)` 将被执行**，它的匹配结果将会成为其所属的 Pointcut 主要依据 | 当 `matches(Method, Class)` 也返回 `true` 时，**三个参数的 `matches` 方法将被执行，以进一步检查匹配条件** |
| 性能 | **对于同样类型的方法匹配结果，可以在框架内部缓存以提高性能** | **因为每次都要对方法参数进行检查，无法对匹配结果进行缓存，所以匹配效率相对于 StaticMethodMatcher 来说要差** |
| 建议 | — | **大部分情况下，StaticMethodMatcher 已经可以满足需要，最好避免使用 DynamicMethodMatcher 类型** |

> [!warning] 短路规则
> **如果 `boolean matches(Method method, Class targetClass)` 返回 `false`，那么不管这个 MethodMatcher 是 StaticMethodMatcher 还是 DynamicMethodMatcher，该结果已经是最终的匹配结果——三个参数的 matches 方法那铁定是执行不了了。**

> [!note] Pointcut 的两大分类
> 在 MethodMatcher 类型的基础上，**Pointcut 可以分为两类，即 `StaticMethodMatcherPointcut` 和 `DynamicMethodMatcherPointcut`。**
> **因为 `StaticMethodMatcherPointcut` 具有明显的性能优势，所以 Spring 为其提供了更多支持。**

> [!info] 建议复习原书图表：第 145 页 - 图 9-1（Pointcut 局部"族谱"）
> 核心结论：Pointcut 家族按"静态匹配 / 动态匹配"分叉，静态分支（StaticMethodMatcherPointcut）在 Spring 中支持更多、性能更好。

##### 9.2.1 常见的Pointcut（p146）

> [!info] 建议复习原书图表：第 146 页 - 图 9-2（常见的 Pointcut）
> 核心结论：Spring 提供的常用 Pointcut 实现有 5 类——`NameMatchMethodPointcut`、正则系（`JdkRegexpMethodPointcut` / `Perl5RegexpMethodPointcut`）、`AnnotationMatchingPointcut`、`ComposablePointcut`、`ControlFlowPointcut`。选择时优先用现成的，再考虑自定义。

**1. `NameMatchMethodPointcut`**

- **最简单的 Pointcut 实现**，属于 **`StaticMethodMatcherPointcut` 的子类**。可以根据自身指定的**一组方法名称**与 Joinpoint 处的方法的方法名称进行匹配。

```java
NameMatchMethodPointcut pointcut = new NameMatchMethodPointcut();
pointcut.setMappedName("matches");
// 或者传入多个方法名
pointcut.setMappedNames(new String[]{"matches","isRuntime"});
```

> [!warning] 局限
> **`NameMatchMethodPointcut` 无法对重载（Overload）的方法名进行匹配**，因为它只对方法名进行匹配，**不会考虑参数相关信息，而且也没有提供可以指定参数匹配信息的途径**。

- 支持 **`*` 通配符**实现简单的模糊匹配：

```java
pointcut.setMappedNames(new String[]{"match*", "*matches", "mat*es"});
```
> 如果基于 `*` 通配符的 `NameMatchMethodPointcut` 依然无法满足对多个特定 Joinpoint 的匹配需要，**那么使用正则表达式好了**。

**2. `JdkRegexpMethodPointcut` 和 `Perl5RegexpMethodPointcut`**

- **`StaticMethodMatcherPointcut` 的子类中有一个专门提供基于正则表达式的实现分支**，以抽象类 **`AbstractRegexpMethodPointcut`** 为首。与 `NameMatchMethodPointcut` 类似，**`AbstractRegexpMethodPointcut` 声明了 `pattern` 和 `patterns` 属性，可以指定一个或者多个正则表达式的匹配模式（Pattern）**。其下设两种具体实现。

| 实现 | 基础 | 环境要求 |
|---|---|---|
| **`JdkRegexpMethodPointcut`** | 基于 **JDK 1.4 之后引入的 JDK 标准正则表达式** | **应用程序必须运行在 1.4 或者更高版本的 JVM 之上** |
| **`Perl5RegexpMethodPointcut`** | 使用 **Jakarta ORO** 提供正则表达式支持 | **使用前请先将 Jakarta ORO 的 jar 包加入应用程序的 classpath** |

```java
JdkRegexpMethodPointcut pointcut = new JdkRegexpMethodPointcut();
pointcut.setPattern(".*match.*");
// 或者
pointcut.setPatterns(new String[]{".*match.*", ".*matches"});
```

> [!warning] 关键差异：正则必须匹配"整个方法签名"（必考）
> **使用正则表达式来匹配相应的 Joinpoint 所处的方法时，正则表达式的匹配模式必须以匹配整个方法签名（Method Signature）的形式指定，而不能像 `NameMatchMethodPointcut` 那样仅给出匹配的方法名称。**
>
> 示例：对 `cn.spring21.sample.Bar#doSth()`：
> - 用 `.*doSth.*` ⇒ **会匹配**（相当于 `cn.spring21.demo.Bar.doSth`）✅
> - 用 `doSth.*` ⇒ **无法捕捉** ❌
> - 更确切的写法（转义）：`cn\.spring21\.sample\.Bar\.doSth`
>
> 两条共同注意事项：
> 1. **可以通过 `pattern` 或者 `patterns` 属性指定一个或者多个正则表达式的匹配模式；**
> 2. **指定的正则表达式匹配模式应该覆盖匹配整个方法签名，而不是只指定到方法名称部分。**

**3. `AnnotationMatchingPointcut`**

> [!note] 前提：**只能用在使用 JDK 5 或者更高版本的应用中**，因为**注解是在 Java 5（Tiger）发布后才有的**。

- 功能：**根据目标对象中是否存在指定类型的注解来匹配 Joinpoint**。

```java
// 代码清单9-1  用于 Class 级别和 Method 级别的注解定义
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
public @interface ClassLevelAnnotation {
}
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface MethodLevelAnnotation {
}
```
```java
// 代码清单9-2  两个注解的使用示例
@ClassLevelAnnotation
public class GenericTargetObject {
    @MethodLevelAnnotation
    public void gMethod1()
    {
        System.out.println("gMethod1");
    }
    public void gMethod2()
    {
        System.out.println("gMethod2");
    }
}
```

**三种定义方式 → 三种匹配行为**

| 定义 | 匹配行为 |
|---|---|
| `new AnnotationMatchingPointcut(ClassLevelAnnotation.class)` | **仅指定类级别的注解** ⇒ `GenericTargetObject` 类中**所有方法执行的时候将全部匹配，不管该方法指定注解还是没有指定**。也可用静态方法：`AnnotationMatchingPointcut.forClassAnnotation(ClassLevelAnnotation.class)` |
| `AnnotationMatchingPointcut.forMethodAnnotation(MethodLevelAnnotation.class)` | **只指定方法级别的注解而忽略类级别的注解** ⇒ **仅匹配特定的、标注了指定注解的方法定义，而忽略其他方法**。**对于 `GenericTargetObject` 或者其他类中任何方法来说，只要它标注了 `@MethodLevelAnnotation`，则这些方法将都会被匹配并织入相应的横切逻辑** |
| `new AnnotationMatchingPointcut(ClassLevelAnnotation.class, MethodLevelAnnotation.class)` | **同时限定类级别注解和方法级别注解** ⇒ 进一步缩小"包围圈"。**只有标注了 `@ClassLevelAnnotation` 的类定义中同时标注了 `@MethodLevelAnnotation` 的方法才会被匹配，二者缺一不可**。对 `GenericTargetObject` 来说，**只有 `gMethod1()` 会被拦截，`gMethod2()` 不会** |

> [!note] 原书视角
> **注解作为外部配置方式的另一种应用配置方式（或者更高一步，Attribute-Oriented Programming），已经愈发受到更多开发人员的青睐**——从早期的 **XDoclet、Jakarta Commons Attributes**，到 **Java 5 引入正式的注解支持**。
> **不过，注解配置方式与外部的配置方式并不冲突，只要合理利用，二者都可以发挥更大的作用。**

**4. `ComposablePointcut`**

- **Spring AOP 提供的可以进行 Pointcut 逻辑运算的 Pointcut 实现**。它可以进行 Pointcut 之间的**"并"（union）以及"交"（intersection）运算**。

```java
ComposablePointcut pointcut1 = new ComposablePointcut(classFilter1, methodMatcher1);
ComposablePointcut pointcut2 = ...;
ComposablePointcut unitedPointcut = pointcut1.union(pointcut2);
ComposablePointcut intersectionPointcut = pointcut1.intersection(unitedPointcut);
assertEquals(pointcut1, intersectionPointcut);

// 复用 classFilter1 / methodMatcher1 并与 Pointcut 做逻辑组合
ComposablePointcut pointcut3 = pointcut2.union(classFilter1).intersection(methodMatcher1);
```

- **如果只想进行 Pointcut 与 Pointcut 之间的逻辑组合运算**，Spring AOP 提供了 **`org.springframework.aop.support.Pointcuts`** 工具类：

```java
Pointcut pointcut1 = ...;
Pointcut pointcut2 = ...;
Pointcut unitedPointcut = Pointcuts.union(pointcut1, pointcut2);
Pointcut intersectionPointcut = Pointcuts.intersection(pointcut1, pointcut2);
```

**5. `ControlFlowPointcut`**

> [!warning] 最特殊的 Pointcut
> **较之其他类型的 Pointcut 类型，最最最特殊的 Pointcut 类型**——在理解和使用上都需要多付出点儿脑细胞。**虽然不是很常用，但某些场合可能需要用到。**

> [!note] 与其他 Pointcut 的本质区别
> **`ControlFlowPointcut` 匹配程序的调用流，不是对某个方法执行所在的 Joinpoint 处的单一特征进行匹配。**

```java
// 代码清单9-3  目标对象及其调用类定义
public class TargetObject
{
    public void method1()
    { ... }
}
// 调用类
public class TargetCaller
{
    private TargetObject target;
    public void callMethod()
    {
        target.method1();
    }
    public void setTarget(TargetObject target)
    {
        this.target = target;
    }
}
```

| 用其他 Pointcut | 用 `ControlFlowPointcut` |
|---|---|
| **只能指定在 `TargetObject` 的 `method1` 方法每次执行的时候都织入横切逻辑**——一旦指定 `method1` 处为 Joinpoint，**对该方法的执行进行拦截是必定的，不管 `method1` 是被谁调用** | **可以指定只有当 `TargetObject` 的 `method1` 方法在 `TargetCaller` 类所声明的方法中被调用的时候，才对 `method1` 方法进行拦截**，其他地方调用 `method1` 则**不拦截** |

```java
// 代码清单9-4  ControlFlowPointcut 的使用示例
ControlFlowPointcut pointcut = new ControlFlowPointcut(TargetCaller.class);
Advice advice = ...;
TargetObject target = new TargetObject();
TargetObject targetObjectToUse = weaver.weave(advice).to(target).accordingTo(pointcut);
// advice 的逻辑在这里将不会被触发执行
targetObjectToUse.method1();
// advice 的逻辑在这里将被触发执行
// 因为 TargetCaller 的 callMethod() 将调用 method1
// 正像 ControlFlowPointcut(TargetCaller.class) 所规定的那样
TargetCaller caller = new TargetCaller();
caller.setTarget(targetObjectToUse);
caller.callMethod();
```

> [!note] 两个细节
> 1. **如果在 `ControlFlowPointcut` 的构造方法中单独指定 `Class` 类型的参数，那么 `ControlFlowPointcut` 将尝试匹配指定的 Class 中声明的所有方法**，跟目标对象的 Joinpoint 处的方法流程组合。
>    如果只想完成"`TargetCaller.callMethod()` 调用 `TargetObject.method1()`"这样的流程匹配，而忽略 `TargetCaller` 中其他方法与 `TargetObject` 中方法的 Control Flow 匹配，**可以同时传入第二个参数，即调用方法的名称**：
>    ```java
>    ControlFlowPointcut pointcut = new ControlFlowPointcut(TargetCaller.class, "callMethod");
>    ```
> 2. **因为 `ControlFlowPointcut` 类型的 Pointcut 需要在运行期间检查程序的调用栈，而且每次方法调用都需要检查，所以性能比较差。如果不是十分必要，应该尽量避免这种 Pointcut 的使用。**

> [!warning] 语料提示
> 代码清单 9-4 中的 **`weaver` 为虚构概念，不是 Spring 中的织入器实现**（原书脚注），仅用于示意。

##### 9.2.2 扩展Pointcut（Customize Pointcut）（p151）

> 要自定义 Pointcut，**不用白手起家**——Spring AOP 已经提供了相应的扩展抽象类支持，**只需要继承相应的抽象父类，然后实现或者覆写相应方法逻辑即可**。
> Spring AOP 的 Pointcut 类型可以划分为 **`StaticMethodMatcherPointcut`** 和 **`DynamicMethodMatcherPointcut`** 两类 ⇒ 通常在这两个抽象类的基础上实现相应子类。

**1. 自定义 `StaticMethodMatcherPointcut`**

`StaticMethodMatcherPointcut` 根据自身语义，为其子类提供了如下几个方面的默认实现：

| 默认实现 | 说明 |
|---|---|
| **忽略类的类型匹配** | `getClassFilter()` 返回 `ClassFilter.TRUE`。如果具体子类需要对目标对象的类型做进一步限制，可以通过 **`public void setClassFilter(ClassFilter classFilter)`** 方法设置相应的 `ClassFilter` 实现 |
| **MethodMatcher 的 `isRuntime()` 返回 `false`** | 因为是 StaticMethodMatcherPointcut |
| **三个参数的 `matches` 方法抛出 `UnsupportedOperationException` 异常** | **以表示该方法不应该被调用到** |

⇒ **最终我们需要做的就是实现两个参数的 `matches` 方法**。

```java
// 捕捉系统里数据访问层的数据访问对象中的查询方法所在的 Joinpoint
public class QueryMethodPointcut extends StaticMethodMatcherPointcut {
    public boolean matches(Method method, Class clazz) {
        return method.getName().startsWith("get")
            && clazz.getPackage().getName().startsWith("dao");
    }
}
```

> [!warning] 原书提醒
> **使用现有的 Pointcut 类型完全可以满足相同的需求，所以在实现自定义的 Pointcut 之前，务必先查看一下是否已经有可用的 Pointcut 实现！**

**2. 自定义 `DynamicMethodMatcherPointcut`**

`DynamicMethodMatcherPointcut` 也为其子类提供了部分便利：

| 默认实现 | 说明 |
|---|---|
| **`getClassFilter()` 方法返回 `ClassFilter.TRUE`** | 如果需要对特定的目标对象类型进行限定，**子类只要覆写这个方法即可** |
| **对应的 MethodMatcher 的 `isRuntime` 总是返回 `true`** | 同时，**`StaticMethodMatcherPointcut` 提供了两个参数的 `matches` 方法的实现，默认直接返回 `true`** |

⇒ **要实现自定义 `DynamicMethodMatcherPointcut`，通常情况下我们只需要实现三个参数的 `matches` 方法逻辑即可。**

```java
// 代码清单9-5  自定义 DynamicMethodMatcherPointcut 实现示例
public class PKeySpecificQueryMethodPointcut extends DynamicMethodMatcherPointcut {
    public boolean matches(Method method, Class clazz, Object[] args) {
        if(method.getName().startsWith("get")
            && clazz.getPackage().getName().startsWith("dao"))
        {
            if(!ArrayUtils.isEmpty(args))
            {
                return StringUtils.equals("12345", args[0].toString());
            }
        }
        return false;
    }
}
```

> [!tip] 优化建议
> **如果愿意，我们也可以覆写一下两个参数的 `matches` 方法**，这样**不用每次都得到三个参数的 matches 方法执行的时候才检查所有的条件**（先做静态部分筛选，再做动态参数检查）。

##### 9.2.3 IoC容器中的Pointcut（p152）

- **Spring 中的 Pointcut 实现都是普通的 Java 对象**，所以**同样可以通过 Spring 的 IoC 容器来注册并使用它们**。
- 如果某个 Pointcut 自身需要某种依赖，可以通过 IoC 容器为其注入；或者如果容器中的某个对象需要依赖于某个 Pointcut，也可以把这个 Pointcut 注入到依赖对象中。

> [!note] 原书提醒
> **通常在使用 Spring AOP 的过程中，不会直接将某个 Pointcut 注册到容器，然后公开给容器中的对象使用。**（稍后详述。）
> **不过，将各个 Pointcut 以独立的形式注册到容器使用是完全合情合理的**：

```xml
<bean id="nameMatchPointcut"
      class="org.springframework.aop.support.NameMatchMethodPointcut">
    <property name="mappedNames">
        <list>
            <value>methodName1</value>
            <value>methodName2</value>
        </list>
    </property>
</bean>
```

#### 9.3 Spring AOP中的Advice（p153）

> [!note] 标准化
> **Spring AOP 加入了开源组织 AOP Alliance（`http://aopalliance.sourceforge.net/`），目的在于标准化 AOP 的使用，促进各个 AOP 实现产品之间的可交互性。** 鉴于此，**Spring 中的 Advice 实现全部遵循 AOP Alliance 规定的接口**。
> （原书脚注：**更确切地说，是 Rod Johnson 本人**加入了。）

> [!info] 建议复习原书图表：第 153 页 - 图 9-4（Spring 中 Advice 略图）
> 根接口是 **`org.aopalliance.aop.Advice`**，下面分支为 **`BeforeAdvice`、`AfterAdvice`、`org.aopalliance.intercept.Interceptor`** 等。
> 核心结论：**Spring 的 Advice 全部是 AOP Alliance 标准接口的子类型**（`Introduction` 型的 Advice 除外，单独讲解）。

> [!note] Advice 的两大分类标准
> **在 Spring 中，Advice 按照其自身实例（instance）能否在目标对象类的所有实例中共享这一标准，可以划分为两大类：**
> - **`per-class` 类型** —— 实例可以在目标对象类的**所有实例之间共享**
> - **`per-instance` 类型** —— **不会在目标类所有对象实例之间共享**，而是**为不同的实例对象保存它们各自的状态以及相关逻辑**

##### 9.3.1 per-class类型的Advice（p153）

> [!note] per-class 的定义
> **该类型的 Advice 的实例可以在目标对象类的所有实例之间共享。这种类型的 Advice 通常只是提供方法拦截的功能，不会为目标对象类保存任何状态或者添加新的特性。**
> **除了图 9-4 中没有列出的 `Introduction` 类型的 Advice 不属于 per-class 类型的 Advice 之外，图 9-4 中的所有 Advice 均属此列。**
> per-class 类型的 Advice 将会是我们最常接触的 Advice 类型。

**1. Before Advice**

- **Before Advice 所实现的横切逻辑将在相应的 Joinpoint 之前执行**，在 Before Advice 执行完成之后，**程序执行流程将从 Joinpoint 处继续执行**，所以 **Before Advice 通常不会打断程序的执行流程。但是如果必要，也可以通过抛出相应异常的形式中断程序流程。**

```java
public interface MethodBeforeAdvice extends BeforeAdvice {
    void before(Method method, Object[] args, Object target) throws Throwable;
}
```

> [!note] 标志接口
> **`MethodBeforeAdvice` 继承了 `BeforeAdvice`，而 `BeforeAdvice` 与 AOP Alliance 的 `Advice` 一样，都是标志接口，其中没有定义任何方法。**
> **`org.springframework.aop.BeforeAdvice` 接口没有定义方法的另一个原因在于考虑到将来的可扩展性——如果需要，可以引入支持属性级别拦截的 Before Advice 支持。**

```java
// 代码清单9-6  ResourceSetupBeforeAdvice 定义
// 场景：系统需要在文件系统的指定位置生成数据文件，创建之前需要首先检查这些指定位置是否存在
public class ResourceSetupBeforeAdvice implements MethodBeforeAdvice {
    private Resource resource;
    public ResourceSetupBeforeAdvice(Resource resource)
    {
        this.resource = resource;
    }
    public void before(Method method, Object[] args, Object target)
    throws Throwable {
        if(!resource.exists())
        {
            FileUtils.forceMkdir(resource.getFile());
        }
    }
}
```

**2. Throws Advice**

- Spring 中以接口定义 **`org.springframework.aop.ThrowsAdvice`** 对应通常 AOP 概念中的 **After Throwing Advice**。
- **虽然该接口没有定义任何方法，但是在实现相应的 `ThrowsAdvice` 的时候，我们的方法定义需要遵循如下规则**：

```
void afterThrowing([Method, args, target], ThrowableSubclass);
```

> **其中，`[]` 中的三个参数可以省略。我们可以根据将要拦截的 `Throwable` 的不同类型，在同一个 `ThrowsAdvice` 中实现多个 `afterThrowing` 方法。框架将会使用 Java 反射机制（Java Reflection）来调用这些方法。**

```java
// 代码清单9-7  ExceptionBarrierThrowsAdvice 定义
public class ExceptionBarrierThrowsAdvice implements ThrowsAdvice {
    public void afterThrowing(Throwable t)
    {   // 普通异常处理逻辑
    }
    public void afterThrowing(RuntimeException e)
    {   // 运行时异常处理逻辑
    }
    public void afterThrowing(Method m, Object[] args, Object target, ApplicationException e)
    {   // 处理应用程序生成的异常
    }
}
```

```java
// 代码清单9-8  ExceptionBarrierThrowsAdvice 定义（通过 email 通知监控人员）
public class ExceptionBarrierThrowsAdvice implements ThrowsAdvice {
    private JavaMailSender mailSender;
    private String[] receiptions;
    public void afterThrowing(Method m, Object[] args, Object target, RuntimeException e)
    {
        final String exceptionMessage = ExceptionUtils.getFullStackTrace(e);
        getMailSender().send(new MimeMessagePreparator(){
            public void prepare(MimeMessage message) throws Exception {
                MimeMessageHelper helper = new MimeMessageHelper(message);
                helper.setSubject("...");
                helper.setTo(getReceiptions());
                helper.setText(exceptionMessage);
            }});
    }
    public JavaMailSender getMailSender() { return mailSender; }
    public void setMailSender(JavaMailSender mailSender) { this.mailSender = mailSender; }
    public String[] getReceiptions() { return receiptions; }
    public void setReceiptions(String[] receiptions) { this.receiptions = receiptions; }
}
```
> 该实现使用了 **Spring 为 JavaMail 服务提供的抽象层**（详见第 30 章）。
> **`ThrowsAdvice` 通常用于对系统中特定的异常情况进行监控，以统一的方式对所发生的异常进行处理，我们可以在一种称之为 Fault Barrier 的模式中使用它。**

**3. After Returning Advice**

```java
public interface AfterReturningAdvice extends AfterAdvice {
    void afterReturning(Object returnValue, Method method, Object[] args, Object target)
        throws Throwable;
}
```

- **通过 Spring 中的 `AfterReturningAdvice`，我们可以访问当前 Joinpoint 的方法返回值、方法、方法参数以及所在的目标对象。**

> [!warning] Spring 的 `AfterReturningAdvice` 有两点"缩水"（原书明确指出）
> 1. **因为只有方法正常返回的情况下，`AfterReturningAdvice` 才会执行，所以用来处理资源清理之类的工作并不合适。**
> 2. **虽然 Spring 的 `AfterReturningAdvice` 可以访问到方法的返回值，但不可以更改返回值。这一点与通常的 `AfterReturningAdvice` 的特性有所出入**——好在**如果真想这么做，通过其他 Advice 类型还是可以做到的，如稍后即将隆重推出的 Spring 中的 Around Advice 实现**。
> ⇒ **因为不能对方法返回值进行更改，所以其应用场景大受影响。**

```java
// 代码清单9-9  TaskExecutionAfterReturningAdvice 的定义
// 场景：FX 的批处理程序在正常完成之后会往数据库的指定表中插入运行状态，供运营人员验证
public class TaskExecutionAfterReturningAdvice implements AfterReturningAdvice {
    private SqlMapClientTemplate sqlMapClientTemplate;
    public void afterReturning(Object returnValue, Method m, Object[] args,
    Object target) throws Throwable {
        Class clazz = target.getClass();
        getSqlMapClientTemplate().insert("BATCH.insertTaskStatus", clazz.getName());
    }
    public SqlMapClientTemplate getSqlMapClientTemplate() {
        return sqlMapClientTemplate;
    }
    public void setSqlMapClientTemplate(SqlMapClientTemplate sqlMapClientTemplate) {
        this.sqlMapClientTemplate = sqlMapClientTemplate;
    }
}
```

**4. Around Advice**

> [!note] 为什么需要它（原书给出的两个缺口）
> 1. **Spring AOP 没有提供 `After (Finally) Advice`**，使得我们**没有一个合适的 Advice 类型来承担类似于系统资源清理之类的横切逻辑**；
> 2. **Spring AOP 的 `AfterReturningAdvice` 不能更改 Joinpoint 所在方法的返回值**，使得我们在方法正常返回后无法对其进行更多干预。
> ⇒ **有了 Around Advice，这些问题就都不是问题了。**

> **Spring 中没有直接定义对应 Around Advice 的实现接口，而是直接采用 AOP Alliance 的标准接口，即 `org.aopalliance.intercept.MethodInterceptor`**：

```java
public interface MethodInterceptor extends Interceptor {
    Object invoke(MethodInvocation invocation) throws Throwable;
}
```

- **`MethodInterceptor` 作为 Around Advice 那可是神通广大！之前提到的几种 Advice 能完成的事情，对于 `MethodInterceptor` 来说简直是不在话下。**
- 应用场景：**系统安全验证及检查、系统各处的性能检测、简单的日志记录以及系统附加行为的添加**等。

```java
// 代码清单9-10  PerformanceMethodInterceptor 定义（检测系统某些方法的执行性能）
public class PerformanceMethodInterceptor implements MethodInterceptor {
    private final Log logger = LogFactory.getLog(this.getClass());
    public Object invoke(MethodInvocation invocation) throws Throwable {
        StopWatch watch = new StopWatch();
        try
        {
            watch.start();
            return invocation.proceed();
        }
        finally
        {
            watch.stop();
            if(logger.isInfoEnabled())
            {
                logger.info(watch.toString());
            }
        }
    }
}
```

> [!warning] `proceed()` 的"短路"风险（必考）
> **通过调用 `MethodInvocation` 的 `proceed()` 方法，可以让程序执行继续沿着调用链传播**，这是通常我们所希望的行为。
> **如果我们在哪一个 `MethodInterceptor` 中没有调用 `proceed()`，那么程序的执行将会在当前 `MethodInterceptor` 处"短路"，Joinpoint 上的调用链将被中断，同一 Joinpoint 上的其他 `MethodInterceptor` 的逻辑以及 Joinpoint 处的方法逻辑将不会被执行。**
> **除非你真的知道自己在做什么，否则，不要忘记调用 `proceed()` 方法哦！**
> 另外，**我们还可以通过 `MethodInvocation` 对象取得 Joinpoint 的更多信息**。

```java
// 代码清单9-11  DiscountMethodInterceptor 定义（商场优惠期间所有商品打折）
public class DiscountMethodInterceptor implements MethodInterceptor {
    private static final Integer DEFAULT_DISCOUNT_RATIO = 80;
    private static final IntRange RATIO_RANGE = new IntRange(5,95);
    private Integer discountRatio = DEFAULT_DISCOUNT_RATIO;
    private boolean campaignAvailable;
    public Object invoke(MethodInvocation invocation) throws Throwable {
        Object returnValue = invocation.proceed();
        if(RATIO_RANGE.containsInteger(getDiscountRatio()) && isCampaignAvailable())
        {
            return ((Integer)returnValue)*getDiscountRatio()/100;
        }
        return returnValue;
    }
    private boolean isCampaignAvailable() { return campaignAvailable; }
    public void setCampaignAvailable(boolean campaignAvailable) {
        this.campaignAvailable = campaignAvailable;
    }
    public Integer getDiscountRatio() { return discountRatio; }
    public void setDiscountRatio(Integer discountRatio) {
        this.discountRatio = discountRatio;
    }
}
```

```java
// 编程方式使用
DiscountMethodInterceptor interceptor = new DiscountMethodInterceptor();
interceptor.setCampaignAvailable(true);
interceptor.setDiscountRatio(90);
// 现在可以将其添加到相应的 Aspect 中使用
```
```xml
<!-- 更多时候直接集成到 IoC 容器（这些 Advice 实现都是普通的 POJO） -->
<bean id="discountInterceptor" class="...DiscountMethodInterceptor">
    <property name="campaignAvailable" value="true"/>
    <property name="discountRatio" value="90"/>
</bean>
```

> [!note] 原书对"日志记录"作为 AOP 示例的评价（值得记住）
> **"虽然大多数讲述 AOP 的资料或者书籍都喜欢以日志记录作为例子，但是那只是理论上的，在实际的操作过程中实现的难度却比较大。"** 原因：
> 1. **系统中日志记录点很多，位置也很灵活，不可能只限于方法调用的开始或者结束等位置**——**即使像 AspectJ 这样支持很多 Joinpoint 类型的 AOP 实现产品，也无法保证能够捕捉到程序流程中的任何一个点**；
> 2. **日志记录需要的某些特定的上下文信息在取得的方式上也无定规**。
> ⇒ 这两点造成日志记录无法完全地以 AOP 的方式进行，**但简单的日志记录功能以现有的 AOP 产品支持还是可以的**。

##### 9.3.2 per-instance类型的Advice（p159）

> [!note] 与 per-class 的区别（原书的打卡机比喻）
> 如果员工是一类人，那么公司的每一名员工就是员工类的不同对象实例。
> - **每个员工上班之前，公司设置了一个 per-class 类型的 Advice 进行"上班活动"的一个拦截，即打卡机——所有的员工都共用同一个打卡机。**
> - **当每个员工进入各自的位置之后，他们就会使用各自的电脑进行工作，而他们各自的电脑就好像 per-instance 类型的 Advice 一样，每个电脑保存了每个员工自己的资料。**

> **在 Spring AOP 中，`Introduction` 就是唯一的一种 per-instance 型 Advice。**

**`Introduction`**

- 功能：**`Introduction` 可以在不改动目标类定义的情况下，为目标类添加新的属性以及行为。**
- 比喻：**"这就好比我们开发人员，如果公司人员紧张，没有配备测试人员，那么通常就会给我们扣上一顶'测试人员'的帽子，让我们同时进行系统的测试工作，实际上，你还是你，只不过多了点儿事情而已。"**
- **在 Spring 中，为目标对象添加新的属性和行为必须声明相应的接口以及相应的实现。这样，再通过特定的拦截器将新的接口定义以及实现类中的逻辑附加到目标对象之上。之后，目标对象（确切地说是目标对象的代理对象）就拥有了新的状态和行为。**
- **这个特定的拦截器就是 `org.springframework.aop.IntroductionInterceptor`**：

```java
public interface IntroductionInterceptor extends MethodInterceptor,
DynamicIntroductionAdvice {
}
public interface DynamicIntroductionAdvice extends Advice {
    boolean implementsInterface(Class intf);
}
```

> [!note] 双继承的意义
> 1. **通过 `DynamicIntroductionAdvice`，我们可以界定当前的 `IntroductionInterceptor` 为哪些接口类提供相应的拦截功能。**
> 2. **通过 `MethodInterceptor`，`IntroductionInterceptor` 就可以处理新添加的接口上的方法调用了**——**毕竟，原来的目标对象不会处理自己认为没有的东西啊**。
> 3. **通常情况下，对于 `IntroductionInterceptor` 来说，如果是新增加的接口上的方法调用，不必去调用 `MethodInterceptor` 的 `proceed()` 方法**——**毕竟，当前位置已经是"航程"的终点了（当前被拦截的方法实际上就是整个调用链中要最终执行的唯一方法）**。

> [!info] 建议复习原书图表：第 160 页 - 图 9-5（Introduction 相关类结构图）
> 核心结论：**两条分支**——**以 `DynamicIntroductionAdvice` 为首的"动态分支"**（运行时再判定可应用到的目标接口类型）**和以 `IntroductionInfo` 为首的"静态可配置分支"**（`Class[] getInterfaces()`，**实现类必须返回预定的目标接口类型**，织入时**就不需要指定目标接口类型了，因为它本身就带有这些必要的信息**）。

**Spring 提供的两个现成实现类**

**① `DelegatingIntroductionInterceptor`**

> **从名字也可以看得出来，`DelegatingIntroductionInterceptor` 不会自己实现将要添加到目标对象上的新的逻辑行为，而是委派（delegate）给其他实现类。**

以"为 `Developer` 添加测试人员职能"为例（代码清单 9-12、9-13）：

```java
public interface IDeveloper {
    void developSoftware();
}
public class Developer implements IDeveloper {
    public void developSoftware() {
        System.out.println("I am happy with programming.");
    }
}
```
```java
// (1) 为新的状态和行为定义接口
public interface ITester {
    boolean isBusyAsTester();
    void testSoftware();
}
// (2) 给出新接口的实现类
public class Tester implements ITester {
    private boolean busyAsTester;
    public void testSoftware() {
        System.out.println("I will ensure the quality.");
    }
    public boolean isBusyAsTester() { return busyAsTester; }
    public void setBusyAsTester(boolean busyAsTester) { this.busyAsTester = busyAsTester; }
}
// (3) 通过 DelegatingIntroductionInterceptor 进行 Introduction 的拦截
ITester delegate = new Tester();
DelegatingIntroductionInterceptor interceptor = new
    DelegatingIntroductionInterceptor(delegate);
// 进行织入
ITester tester = (ITester)weaver.weave(developer).with(interceptor).getProxy();
tester.testSoftware();
```
> **我们可以在接口实现类中添加相应的属性甚至辅助方法，就跟实现通常的业务对象一样。**

> [!warning] 重要局限（原书明确指出）
> **虽然 `DelegatingIntroductionInterceptor` 是 Introduction 型 Advice 的一个实现，但你可能料想不到的是，它其实是个"伪军"——因为它的实现根本就没有兑现 Introduction 作为 per-instance 型 Advice 的承诺。**
> **实际上，`DelegatingIntroductionInterceptor` 会使用它所持有的一个 "delegate" 接口实例，供同一目标类的所有实例共享使用。**——"你想啊，就持有一个接口实现类的实例对象，它往哪里去放对应各个目标对象实例的状态啊？"
> ⇒ **如果要真的想严格达到 Introduction 型 Advice 所宣称的那样的效果，我们不能使用 `DelegatingIntroductionInterceptor`，而是要使用它的兄弟 `DelegatePerTargetObjectIntroductionInterceptor`。**

**② `DelegatePerTargetObjectIntroductionInterceptor`**

> [!note] 机制
> **`DelegatePerTargetObjectIntroductionInterceptor` 会在内部持有一个目标对象与相应 Introduction 逻辑实现类之间的映射关系。**
> **当每个目标对象上的新定义的接口方法被调用的时候，它会拦截这些调用，然后以目标对象实例作为键，到它持有的那个映射关系中取得对应当前目标对象实例的 Introduction 实现类实例。**
> **如果根据当前目标对象实例没有找到对应的 Introduction 实现类实例，它将会为其创建一个新的，然后添加到映射关系中。**

```java
// 使用上唯一的区别在于构造方式：不是自己构造 delegate 接口实例，而是告知相应的
// delegate 接口类型和对应实现类的类型
DelegatePerTargetObjectIntroductionInterceptor interceptor =
    new DelegatePerTargetObjectIntroductionInterceptor(DelegateImpl.class, IDelegate.class);
```

> [!warning] 扩展性吐槽（原书观点）
> **不知为什么，`DelegatingIntroductionInterceptor` 和 `DelegatePerTargetObjectIntroductionInterceptor` 自身实现上对扩展有所限制——实例变量没有提供可以公开给子类的途径，一些应该声明为 `protected` 以便子类共享的方法也没有放开，而是声明为 `private`。**
> - **`DelegatingIntroductionInterceptor` 倒是可以通过它的无参数的构造方法进行扩展，但要求子类必须同时实现新的 Introduction 逻辑的接口；**
> - **`DelegatePerTargetObjectIntroductionInterceptor` 干脆就没有发现什么有用的可扩展点。**
> ⇒ 原书结论：**"直接扩展这两个类跟直接扩展 `IntroductionInterceptor` 相比，好像也没有太多优势，希望 Spring Team 之后能够修改这两个类。"**

```java
// 代码清单9-14  扩展 DelegatingIntroductionInterceptor 的示例
// 场景：Developer 要开发的时候，若其作为 Tester 本身也在忙活，Developer 要"罢工"
public class TesterFeatureIntroductionInterceptor extends
DelegatingIntroductionInterceptor implements ITester
{
    private static final long serialVersionUID = 3387097489523045796L;
    private boolean busyAsTester;
    @Override
    public Object invoke(MethodInvocation mi) throws Throwable {
        if(isBusyAsTester()
            && StringUtils.contains(mi.getMethod().getName(), "developSoftware"))
        {
            throw new RuntimeException("你想累死我呀？");
        }
        return super.invoke(mi);
    }
    public boolean isBusyAsTester() { return busyAsTester; }
    public void setBusyAsTester(boolean busyAsTester) { this.busyAsTester = busyAsTester; }
    public void testSoftware() {
        System.out.println("I will ensure the quality.");
    }
}
```

> [!note] 性能（呼应 7.4.3）
> **与 AspectJ 直接通过编译器将 Introduction 织入目标对象不同，Spring AOP 采用的是动态代理机制，在性能上，Introduction 型的 Advice 要逊色不少。如果有必要，可以考虑采用 AspectJ 的 Introduction 实现。**

#### 9.4 Spring AOP中的Aspect（p163）

> [!note] Advisor = Spring 中的 Aspect（核心考点）
> **`Advisor` 代表 Spring 中的 Aspect。但是，与正常的 Aspect 不同，`Advisor` 通常只持有一个 `Pointcut` 和一个 `Advice`。**
> **而理论上，Aspect 定义中可以有多个 Pointcut 和多个 Advice，所以，我们可以认为 `Advisor` 是一种特殊的 Aspect。**
> （原书说明：Spring 中最初没有完全明确的 Aspect 的概念，但这并不意味着就没有，只不过 Spring 中的这个 Aspect 在实现和特性上有所特殊而已。）

> [!info] 建议复习原书图表：第 163 页 - 图 9-6（Advisor 分支）
> **Advisor 简单划分为两个分支**：
> 1. **以 `org.springframework.aop.PointcutAdvisor` 为首**；
> 2. **以 `org.springframework.aop.IntroductionAdvisor` 为头儿**。

##### 9.4.1 PointcutAdvisor家族（p164）

> **`org.springframework.aop.PointcutAdvisor` 才是真正的定义一个 Pointcut 和一个 Advice 的 Advisor**，大部分的 Advisor 实现全都是 `PointcutAdvisor` 的"部下"。

**1. `DefaultPointcutAdvisor`**

- **`DefaultPointcutAdvisor` 是 `PointcutAdvisor` 的"大弟子"，是最通用的 `PointcutAdvisor` 实现。**
- **除了不能为其指定 `Introduction` 类型的 Advice 之外，剩下的任何类型的 Pointcut、任何类型的 Advice 都可以通过 `DefaultPointcutAdvisor` 来使用。**

```java
// 代码清单9-15  DefaultPointcutAdvisor 使用示例
Pointcut pointcut = ...;   // 任何 Pointcut 类型
Advice advice = ...;       // 除 Introduction 类型外的任何 Advice 类型
DefaultPointcutAdvisor advisor = new DefaultPointcutAdvisor(pointcut, advice);
// 或者
DefaultPointcutAdvisor advisor = new DefaultPointcutAdvisor(advice);
advisor.setPointcut(pointcut);
// 或者
DefaultPointcutAdvisor advisor = new DefaultPointcutAdvisor();
advisor.setPointcut(pointcut);
advisor.setAdvice(advice);
```

> [!note] 原书说明
> **"此处给出代码并不是让你在实际的环境中就这么用，而是为了演示事实的真相。实际 Spring 中任何的 bean 都可以通过 IoC 容器来管理，Spring AOP 中的任何概念对此也同样适用。大多数时候，我们会通过 IoC 容器来注册和使用 Spring AOP 的各种概念实体。"**

```xml
<!-- 代码清单9-16  通过 IoC 容器注册管理 DefaultPointcutAdvisor 相关类 -->
<bean id="pointcut" class="...">
</bean>
<bean id="advice" class="...">
</bean>
<bean id="advisor" class="org.springframework.aop.support.DefaultPointcutAdvisor">
    <property name="pointcut" ref="pointcut"/>
    <property name="advice" ref="advice"/>
</bean>
```

**2. `NameMatchMethodPointcutAdvisor`**

- **`NameMatchMethodPointcutAdvisor` 是细化后的 `DefaultPointcutAdvisor`，它限定了自身可使用的 Pointcut 类型为 `NameMatchMethodPointcut`，并且外部不可更改。**
- **对于使用的 Advice 来说，除了 `Introduction`，其他任何类型的 Advice 都可以使用。**
- **`NameMatchMethodPointcutAdvisor` 内部持有一个 `NameMatchMethodPointcut` 类型的 Pointcut 实例。当通过它公开的 `setMappedName` 和 `setMappedNames` 方法设置将被拦截的方法名称的时候，实际上是在操作它所持有的这个 `NameMatchMethodPointcut` 实例。**

```java
Advice advice = ...;   // 任何类型的 Advice（Introduction 类型除外）
NameMatchMethodPointcutAdvisor advisor = new NameMatchMethodPointcutAdvisor(advice);
advisor.setMappedName("methodName2Intercept");
// 或者
NameMatchMethodPointcutAdvisor advisor = new NameMatchMethodPointcutAdvisor(advice);
advisor.setMappedNames(new String[]{"method1", "method2"});
```
```xml
<!-- 代码清单9-17  通过 IoC 容器配置使用 NameMatchMethodPointcutAdvisor -->
<bean id="advice" class="...">
</bean>
<bean id="advisor" class="org.springframework.aop.support.NameMatchMethodPointcutAdvisor">
    <property name="advice">
        <ref bean="advice"/>
    </property>
    <property name="mappedNames">
        <value>method1</value>
    </property>
</bean>
```

**3. `RegexpMethodPointcutAdvisor`**

- **与 `NameMatchMethodPointcutAdvisor` 类似，`RegexpMethodPointcutAdvisor` 也限定了自身可以使用的 Pointcut 的类型，即只能通过正则表达式为其设置相应的 Pointcut。**
- **`RegexpMethodPointcutAdvisor` 自身内部持有一个 `AbstractRegexpMethodPointcut` 的实例。**
- **`AbstractRegexpMethodPointcut` 有两个实现类，即 `Perl5RegexpMethodPointcut` 和 `JdkRegexpMethodPointcut`。默认情况下，`RegexpMethodPointcutAdvisor` 会使用 `JdkRegexpMethodPointcut`。如果要强制使用 `Perl5RegexpMethodPointcut`，那么可以通过 `RegexpMethodPointcutAdvisor` 的 `setPerl5(boolean)` 达成所愿。**

```xml
<!-- 代码清单9-18  通过 IoC 容器配置使用 RegexpMethodPointcutAdvisor 示例 -->
<bean id="advice" class="...">
</bean>
<bean id="advisor" class="org.springframework.aop.support.RegexpMethodPointcutAdvisor">
    <property name="pattern">
        <value>cn\.spring21\..*\..*\.methodNamePattern</value>
    </property>
    <property name="advice">
        <ref bean="advice"/>
    </property>
    <property name="perl5">
        <value>false</value>
    </property>
</bean>
```

**4. `DefaultBeanFactoryPointcutAdvisor`**

> [!note] 定位
> **`DefaultBeanFactoryPointcutAdvisor` 是使用比较少的一个 Advisor 实现，因为自身绑定到了 `BeanFactory`，所以要使用它，我们的应用铁定要绑定到 Spring 的 IoC 容器了。而且，通常情况下，`DefaultPointcutAdvisor` 已经完全可以满足需求。**
>
> **作用是：我们可以通过容器中的 Advice 注册的 beanName 来关联对应的 Advice。只有当对应的 Pointcut 匹配成功之后，才去实例化对应的 Advice，减少了容器启动初期 Advisor 和 Advice 之间的耦合性。**

```xml
<!-- 代码清单9-19  DefaultBeanFactoryPointcutAdvisor 使用示例 -->
<bean id="advice" class="...">
</bean>
<bean id="pointcut" class="org.springframework.aop.support.NameMatchMethodPointcut">
    <property name="mappedName" value="doSth"/>
</bean>
<bean id="advisor" class="org.springframework.aop.support.DefaultBeanFactoryPointcutAdvisor">
    <property name="pointcut" ref="pointcut"/>
    <property name="adviceBeanName" value="advice"/>
</bean>
```
> **注意，对应 advice 的配置属性名称为 `adviceBeanName`，而它的值就对应 advice 的 beanName。** 除了这一点，与 `DefaultPointcutAdvisor` 使用并无二致。

##### 9.4.2 IntroductionAdvisor分支（p167）

> [!note] 与 `PointcutAdvisor` 的最本质区别
> **`IntroductionAdvisor` 只能应用于类级别的拦截，只能使用 `Introduction` 型的 Advice，而不能像 `PointcutAdvisor` 那样，可以使用任何类型的 Pointcut，以及差不多任何类型的 Advice。**
> **也就是说，`IntroductionAdvisor` 纯粹就是为 `Introduction` 而生的。**

- **`IntroductionAdvisor` 的类层次比较简单，只有一个默认实现 `DefaultIntroductionAdvisor`。**

```xml
<!-- 代码清单9-20  DefaultIntroductionAdvisor 使用示例 -->
<bean id="introductionInterceptor" class="org.springframework.aop.support.
                                          DelegatingIntroductionInterceptor">
    <constructor-arg>
        <bean class="...DelegateImpl">
        </bean>
    </constructor-arg>
</bean>
<bean id="introductionAdvisor" class="org.springframework.aop.support.
                                      DefaultIntroductionAdvisor">
    <constructor-arg ref="introductionInterceptor"/>
    <constructor-arg><value>...IDelegateInterface</value></constructor-arg>
</bean>
```

> [!note] 也可以指定一个 `IntroductionInfo` 对象来构造
> **因为 `IntroductionInfo` 可以提供必要的目标接口类型**（见代码清单 9-21）：
> ```xml
> <bean id="introductionAdvisor" class="org.springframework.aop.support.
>                                       DefaultIntroductionAdvisor">
>     <constructor-arg index="0" ref="introductionInterceptor"/>
>     <constructor-arg index="1" ref="introductionInterceptor"/>
> </bean>
> ```
> **不用奇怪为什么传入两个 "introductionInterceptor"，它们两个其实是不一样的——前者是作为 Introduction 型的 Advice 实例，后者则是作为 `IntroductionInfo` 的实例。不要忘了 `DelegatingIntroductionInterceptor` 实现了 `IntroductionInfo` 接口哦！**

##### 9.4.3 Ordered的作用（p168）

> [!note] 为什么需要顺序
> **系统中只存在单一的横切关注点的情况很少**，大多数时候都会有多个横切关注点需要处理 ⇒ 系统实现中就会有多个 Advisor。**当其中的某些 Advisor 的 Pointcut 匹配了同一个 Joinpoint 的时候，就会在这同一个 Joinpoint 处执行多个 Advice 的横切逻辑。**
> - 如果这些 Advisor 所关联的 Advice 之间**没有很强的优先级依赖关系**，那么谁先执行、谁后执行都不会造成任何影响；
> - **而一旦这几个需要在同一 Joinpoint 处执行的 Advice 逻辑存在优先顺序依赖的话，就需要我们来干预了，否则系统的行为就会偏离我们的预想。**

**原书的真实案例（值得记住）**

> 同事大鹏："头儿，这个任务初始化的时候抛出异常但没被我们的 `ThrowsAdvice` 截获，帮看一下呗？"——**查了一下 Pointcut 的正则表达式定义，没错啊，应该能捕获到。** 最后查到**抛出异常的是应用到同一个方法的 Advice 所抛出的**，才猛然醒悟……

**场景**：两个 Advisor——
- **`PermissionAuthAdvisor`**：进行权限检查，当检查到当前调用没有权限的时候，抛出相应异常；
- **`ExceptionBarrierAdvisor`**：使用一个 `ThrowsAdvice` 对系统中的所有需要检测的异常进行拦截。

| 声明顺序 | 结果 |
|---|---|
| 先 `ExceptionBarrierAdvisor`、后 `PermissionAuthAdvisor` | **即使 `PermissionAuthAdvisor` 的 Advice 抛出异常，我们的 `ExceptionBarrierAdvisor` 也可以捕获该异常并进行系统内统一处理** ✅ |
| 先 `PermissionAuthAdvisor`、后 `ExceptionBarrierAdvisor` | **在 `PermissionAuthAdvisor` 的 Advice 抛出异常之后，`ExceptionBarrierAdvisor` 并没有起作用** ❌ |

> [!info] 建议复习原书图表：第 169 页 - 图 9-9（Ordered 作用示意图）
> 核心结论：**order 值越低，优先级越高，越"外层"**。
> - 正常情况（ExceptionBarrier 在外、PermissionAuth 在内）：**当调用流程在 `PermissionAuthAdvisor` 中出现问题时，甚至是在目标对象上出现问题时，`ExceptionBarrierAdvisor` 会在调用流程返回的时候捕获到相应异常**；
> - 调换顺序后：**调用流程已经经过了 `ExceptionBarrierAdvisor`，所以它根本无法捕获 `PermissionAuthAdvisor` 上的异常**（虽然目标对象上的问题可以捕获到）。
> ⇒ **异常拦截器必须放在"外层"（order 更小）才能捕获内层抛出的异常。**

> [!note] 顺序规则
> 1. **Spring 在处理同一 Joinpoint 处的多个 Advice 的时候，实际上会按照指定的顺序和优先级来执行它们；顺序号决定优先级，顺序号越小，优先级越高，优先级排在前面的将被优先执行。**
> 2. **我们可以从 0 或者 1 开始指定，因为小于 0 的顺序号原则上由 Spring AOP 框架内部使用。**
> 3. **默认情况下，如果我们不明确指定各个 Advisor 的执行顺序，那么 Spring 会按照它们的声明顺序来应用它们，最先声明的顺序号最小但优先级最大，其次次之。**

> [!tip] 最彻底的解决方法
> **虽然我们可以通过调整配置中各个 Advisor 声明的顺序来避免以上问题，但是这并非最彻底的解决方法。最彻底的方法就是，为每个 Advisor 明确指定顺序号。**
> **各个 Advisor 实现类其实已经实现了 `org.springframework.core.Ordered` 接口，我们无需自己去实现这个接口了，所要做的只是直接在配置的时候指定顺序号。**

```xml
<!-- 代码清单9-22  明确指定各个 Advisor 的顺序号的示例 -->
<bean id="permissionAuthAdvisor" class="...PermissionAuthAdvisor">
    <property name="order" value="1"/>
</bean>
<bean id="exceptionBarrierAdvisor" class="...ExceptionBarrierAdvisor">
    <property name="order" value="0"/>
</bean>
```

#### 9.5 Spring AOP的织入（p170）

> [!note] 织入器对比（呼应 7.4.5）
> | AOP 实现 | 织入器 |
> |---|---|
> | **AspectJ** | **`ajc` 编译器** |
> | **JBoss AOP** | **自定义的 ClassLoader** |
> | **Spring AOP** | **`org.springframework.aop.framework.ProxyFactory`** |

##### 9.5.1 如何与ProxyFactory打交道（p170）

> **`ProxyFactory` 并非 Spring AOP 中唯一可用的织入器，而是最基本的一个织入器实现**，所以就从最基本的这个织入器开始。

```java
ProxyFactory weaver = new ProxyFactory(yourTargetObject);
// 或者
// ProxyFactory weaver = new ProxyFactory();
// weaver.setTarget(task);
Advisor advisor = ...;
weaver.addAdvisor(advisor);
Object proxyObject = weaver.getProxy();
// 现在可以使用 proxyObject 了
```

> [!note] 使用 `ProxyFactory` 只需要指定两个最基本的东西
> 1. **要对其进行织入的目标对象**——可以通过 `ProxyFactory` 的构造方法直接传入，也可以在 `ProxyFactory` 构造完成之后通过相应的 setter 方法设置。
> 2. **将要应用到目标对象的 Aspect（在 Spring 里面叫做 Advisor）**。

> [!warning] `addAdvice` 的内部行为（重要）
> 除了可以指定相应的 Advisor 之外，还可以**直接使用 `weaver.addAdvice(...)` 指定各种类型的 Advice**，框架内部会做不同处理：
> - **对于 `Introduction` 之外的 Advice 类型，`ProxyFactory` 内部就会为这些 Advice 构造相应的 Advisor，只不过在为它们构造的 Advisor 中使用的 Pointcut 为 `Pointcut.TRUE`** ⇒ **这些"没穿衣服"的 Advice 将被应用到系统中所有可识别的 Joinpoint 处**。
> - **而如果添加的 Advice 类型是 `Introduction` 类型，则会根据该 Introduction 的具体类型进行区分：**
>   - **如果是 `IntroductionInfo` 的子类实现**，**因为它本身包含了必要的描述信息，框架内部会为其构造一个 `DefaultIntroductionAdvisor`**；
>   - **如果是 `DynamicIntroductionAdvice` 的子类实现**，**框架内部将抛出 `AopConfigException` 异常**（**因为无法从 `DynamicIntroductionAdvice` 取得必要的目标对象信息**）。

**目标类型示例（后续演示用）**

```java
public interface ITask
{
    void execute(TaskExecutionContext ctx);
}
public class MockTask implements ITask {
    public void execute(TaskExecutionContext ctx) {
        System.out.println("task executed.");
    }
}
```

有了要拦截的目标类，还得有织入到 Joinpoint 处的横切逻辑，本节统一使用之前定义的 `PerformanceMethodInterceptor`（**AOP** 的性能监控拦截器，代码清单 9-23）。

##### 基于接口的代理（p172）

```java
MockTask task = new MockTask();
ProxyFactory weaver = new ProxyFactory(task);
weaver.setInterfaces(new Class[]{ITask.class});
NameMatchMethodPointcutAdvisor advisor = new NameMatchMethodPointcutAdvisor();
advisor.setMappedName("execute");
advisor.setAdvice(new PerformanceMethodInterceptor());
weaver.addAdvisor(advisor);
ITask proxyObject = (ITask) weaver.getProxy();
proxyObject.execute(null);
```

如果不明确调用 `setInterfaces()`，结果**等效**——`ProxyFactory` 只要检测到目标类实现了接口，就按面向接口进行代理：

```java
MockTask task = new MockTask();
ProxyFactory weaver = new ProxyFactory(task);
NameMatchMethodPointcutAdvisor advisor = new NameMatchMethodPointcutAdvisor();
advisor.setMappedName("execute");
advisor.setAdvice(new PerformanceMethodInterceptor());
weaver.addAdvisor(advisor);
ITask proxyObject = (ITask) weaver.getProxy();
proxyObject.execute(null);
```

两种写法输出一致：

```text
task executed.
60 [main] INFO  ...PerformanceMethodInterceptor - 0:00.000
```

> [!note] 基于接口代理的判定规则
> 只要目标类实现了**至少一个接口**，不管有没有通过 `setInterfaces()` 明确指定，**只要不把 `ProxyFactory` 的 `optimize` 和 `proxyTargetClass` 两个属性设为 true**，就一律走基于接口的代理（JDK 动态代理）。

> [!question] 看你是否真正了解了动态代理
> 织入之后把代理对象强制转型为 `MockTask`（而不是 `ITask`），行不行？
> ```java
> ITask proxyObject = (ITask) weaver.getProxy();
> // 那么，将取得代理对象强制转型为 MockTask 呢——
> // (MockTask) proxyObject  ← 这样的强制转型，你觉得能行吗？
> ```
> **答案是不可以，程序最终将抛出 `java.lang.ClassCastException`。**
> 原因回到 **AOP** 的代理模式：**接口的具体实现类和这个具体实现类的代理对象是同一层面的对象**，可以把两者都强制转型为接口类型，但**无法把代理对象强制转型为接口实现类类型**。
> 放到本场景：`MockTask` 可以转型为 `ITask`，代理对象也可以转型为 `ITask`，但代理对象转型为 `MockTask` 一定出问题。
> 佐证：`System.out.println(proxyObject.getClass());` 输出 `class $Proxy0`——它是运行时生成的接口代理类，不是 `MockTask` 的子类。

##### 基于类的代理（p173）

目标类没有实现任何接口时，默认走 CGLIB。演示用的无接口目标类：

```java
public class Executable {
    public void execute() {
        System.out.println("Executable without any Interfaces");
    }
}
```

```java
ProxyFactory weaver = new ProxyFactory(new Executable());
NameMatchMethodPointcutAdvisor advisor = new NameMatchMethodPointcutAdvisor();
advisor.setMappedName("execute");
advisor.setAdvice(new PerformanceMethodInterceptor());
weaver.addAdvisor(advisor);
Executable proxyObject = (Executable) weaver.getProxy();
proxyObject.execute();
System.out.println(proxyObject.getClass());
```

```text
Executable without any Interfaces
2143 [main] INFO  ...PerformanceMethodInterceptor - 0:00.000
class ...Executable$$EnhancerByCGLIB$$9a62f0d3
```

即使目标类实现了接口，也可用 `proxyTargetClass` 强制走基于类的代理：

```java
ProxyFactory weaver = new ProxyFactory(new MockTask());
weaver.setProxyTargetClass(true);
NameMatchMethodPointcutAdvisor advisor = new NameMatchMethodPointcutAdvisor();
advisor.setMappedName("execute");
advisor.setAdvice(new PerformanceMethodInterceptor());
weaver.addAdvisor(advisor);
MockTask proxyObject = (MockTask) weaver.getProxy();
proxyObject.execute(null);
System.out.println(proxyObject.getClass());
```

```text
task executed.
311 [main] INFO  ...PerformanceMethodInterceptor - 0:00.000
class ...MockTask$$EnhancerByCGLIB$$4b£6056
```

此时可以直接转型为 `MockTask`（CGLIB 生成的是目标类的**子类**）。另外把 `optimize` 设为 `true` 也会走基于类的代理。

> [!note] ProxyFactory 采用「基于类的代理」的三种情况（满足任意一种）
> | 条件 | 说明 |
> |---|---|
> | 目标类没有实现任何接口 | 不管 `proxyTargetClass` 值是什么 |
> | `proxyTargetClass == true` | 强制基于类 |
> | `optimize == true` | 强制基于类 |

##### Introduction 的织入（p174）

单独列出，是因为 Introduction 型 Advice 特殊：

- Introduction 为已存在的对象类型**添加新的行为**，只能应用于**对象级别**的拦截，而不是通常 Advice 的**方法级别**拦截 ⇒ 织入时**不需要指定 Pointcut，只需要指定目标接口类型**。
- Spring 的 Introduction 支持**只能通过接口定义**为当前对象添加新行为 ⇒ 织入时必须指定新织入的**接口类型**。

代码清单 9-24（基于接口的代理 + Introduction）：

```java
ProxyFactory weaver = new ProxyFactory(new Developer());
weaver.setInterfaces(new Class[]{IDeveloper.class, ITester.class});
TesterFeatureIntroductionInterceptor advice = new TesterFeatureIntroductionInterceptor();
weaver.addAdvice(advice);
// DefaultIntroductionAdvisor advisor = new DefaultIntroductionAdvisor(advice, advice);
// weaver.addAdvisor(advisor);
Object proxy = weaver.getProxy();
((ITester) proxy).testSoftware();
((IDeveloper) proxy).developSoftware();
```

> [!note] 为什么直接 `addAdvice` 也行
> `TesterFeatureIntroductionInterceptor` 是 `IntroductionInfo` 的子类，`ProxyFactory` 内部会自动创建一个 `DefaultIntroductionAdvisor`，等价于上面注释掉的两行。

代码清单 9-25（基于类的代理 + Introduction）：

```java
ProxyFactory weaver = new ProxyFactory(new Developer());
weaver.setProxyTargetClass(true);
weaver.setInterfaces(new Class[]{ITester.class});
TesterFeatureIntroductionInterceptor advice = new TesterFeatureIntroductionInterceptor();
weaver.addAdvice(advice);
Object proxy = weaver.getProxy();
((ITester) proxy).testSoftware();
((Developer) proxy).developSoftware();
```

> [!warning] 两个易错点
> 1. 通过 `setProxyTargetClass(true)` 强制基于类代理后，代理对象要转型为 `Developer`（类）而不是 `IDeveloper`（接口）。
> 2. **Introduction 的 Advice 以及 Advisor 不能跟其他 Advice/Advisor 混用**。要织入 Introduction，只能使用 `IntroductionAdvisor` 或其子类，不能使用其他组合。
> 3. 对 Introduction 织入时，**新添加的接口类型必须通过 `setInterfaces` 指定**；而原目标对象采用基于接口还是基于类的代理形式，可以自由选择。

#### 9.5.2 看清 ProxyFactory 的本质（p175）

> [!tip] 本节定位
> 知其表而不知其里，充其量只能算"画匠"。本节涉及的**类全部来自 `org.springframework.aop.framework` 包**，目标是搞清楚 `ProxyFactory` 内部为什么会有 9.5.1 里那些"好像偶然"的行为。

**第一层：`AopProxy`——代理实现机制的抽象**

```java
public interface AopProxy {
    Object getProxy();
    Object getProxy(ClassLoader classLoader);
}
```

Spring AOP 用 `AopProxy` 对不同代理实现机制做适度抽象，目前提供两种实现：

| AopProxy 实现 | 机制 | 备注 |
|---|---|---|
| `JdkDynamicAopProxy` | JDK 动态代理 | 动态代理需要通过 `InvocationHandler` 提供调用拦截，所以它**同时实现了 `InvocationHandler`** |
| `Cglib2AopProxy` | CGLIB 字节码增强 | 生成目标类的子类 |

> [!info] 建议复习原书图表：第 176 页 - 图 9-10 AopProxy 相关结构图 —— 一眼看清 `AopProxy` 接口下挂 `Cglib2AopProxy` 与 `JdkDynamicAopProxy`，且后者额外实现 `InvocationHandler`。

**第二层：`AopProxyFactory`——抽象工厂**

```java
public interface AopProxyFactory {
    AopProxy createAopProxy(AdvisedSupport config) throws AopConfigException;
}
```

实际实现类现在就一个：`DefaultAopProxyFactory`，逻辑（伪代码）：

```java
if (config.isOptimize() || config.isProxyTargetClass() || hasNoUserSuppliedProxyInterfaces(config)) {
    // 创建 Cglib2AopProxy 实例，并返回
}
else {
    // 创建 JdkDynamicAopProxy 实例，并返回
}
```

> [!note] 这就是 9.5.1 那三种"基于类的代理"条件的唯一出处
> `isOptimize()` 或 `isProxyTargetClass()` 返回 true，或者**目标对象没有实现任何接口** ⇒ CGLIB；否则 ⇒ 动态代理。**条件判断集中在这里，而不是散落在 `ProxyFactory` 里。**

**第三层：`AdvisedSupport`——生成代理对象所需信息的载体**

它承载的信息分两类：

| 信息类别 | 载体 | 内容 |
|---|---|---|
| 控制信息 | `ProxyConfig`（`AdvisedSupport` 的父类） | 生成代理对象时应该采取哪些行为措施 |
| 必要信息 | `Advised`（`AdvisedSupport` 实现的接口） | 目标类、Advice、Advisor 等 |

`ProxyConfig` 就是一个普通 JavaBean，定义了 **5 个 boolean 属性**：

| 属性 | 作用 | 默认值 |
|---|---|---|
| `proxyTargetClass` | `true` ⇒ 使用 CGLIB 对目标对象进行代理 | `false` |
| `optimize` | 告知代理对象是否需要进一步优化（如生成后再增删 Advice 可忽略该变动）；**为 `true` 时也使用 CGLIB** | `false` |
| `opaque` | 控制生成的代理对象是否可以强制转型为 `Advised` | `false`（= 任何生成的代理对象都可强转为 `Advised`） |
| `exposeProxy` | 生成代理对象时把当前代理对象绑定到 `AopContext`（基于 **ThreadLocal**），使目标对象可以访问当前代理对象 | `false`（出于性能考虑） |
| `frozen` | `true` ⇒ 配置完成后不容许更改（如不能对 Advice 做任何变动），可优化生成性能 | `false` |

> [!note] `Advised` 接口的用途
> 默认情况下 Spring AOP 返回的**代理对象都可以强制转型为 `Advised`**，从而访问/添加/移除该代理对象持有的 Advisor——**即使代理对象已经生成完毕**。直接操作 `Advised` 更多用于**测试场景**，用来检查生成的代理对象是否符合预期。

> [!info] 建议复习原书图表：第 177 页 - 图 9-11 AdvisedSupport 类层次图 —— `ProxyConfig`（控制信息）与 `Advised`（必要信息）两条线在 `AdvisedSupport` 汇合，这是理解整个 `org.springframework.aop.framework` 包的枢纽。

**第四层：`ProxyCreatorSupport` 与 `ProxyFactory`**

- `ProxyCreatorSupport` 继承 `AdvisedSupport`，内部持有 `AopProxyFactory` 实例（默认 `DefaultAopProxyFactory`，可通过构造方法或 setter 替换），把公用逻辑抽到这里。
- `ProxyFactory` 继承 `ProxyCreatorSupport`，**集 AopProxy 与 AdvisedSupport 于一身**：
  - **设置生成代理对象所需的相关信息** ⇒ `AdvisedSupport` 的职责
  - **取得最终生成的代理对象** ⇒ `AopProxy` 的职责

> [!info] 建议复习原书图表：第 178 页 - 图 9-12 ProxyFactory 继承层次类图；第 179 页 - 图 9-13 ProxyFactory 的"兄弟" —— `ProxyFactory` 并非唯一织入器，同门还有 `ProxyFactoryBean`（本节后面）与 `AspectJProxyFactory`（第 10 章）。

#### 9.5.3 容器中的织入器 —— ProxyFactoryBean（p179）

> [!tip] 断词很重要
> 应该断成 **Proxy + FactoryBean**，而不是 ProxyFactory + Bean。也就是说，**`ProxyFactoryBean` 本质上是一个用来生产 Proxy 的 `FactoryBean`**。
> 回顾 **IoC容器** 中 `FactoryBean` 的语义：容器中某个对象持有 `FactoryBean` 的引用时，取得的**不是 `FactoryBean` 本身**，而是其 `getObject()` 返回的对象。所以依赖 `ProxyFactoryBean` 的对象拿到的是**代理对象**——这就是它能在容器中游刃有余的原因。

**1. ProxyFactoryBean 的本质**

因为它与 `ProxyFactory` 共有父类 `ProxyCreatorSupport`，而父类中"设置目标对象、配置其他部件、生成对应 AopProxy"的工作基本已完成，所以 `getObject()` 只需通过父类的 `createAopProxy()` 取得 `AopProxy`，然后 `return aopProxy.getProxy()`。

代码清单 9-26 `ProxyFactoryBean.getObject()`：

```java
public Object getObject() throws BeansException {
    initializeAdvisorChain();
    if (isSingleton()) {
        return getSingletonInstance();
    }
    else {
        if (this.targetName == null) {
            logger.warn("Using non-singleton proxies with singleton targets is often undesirable. " +
                        "Enable prototype proxies by setting the 'targetName' property.");
        }
        return newPrototypeInstance();
    }
}
```

| `singleton` | 行为 | 代价 |
|---|---|---|
| `true`（默认） | 第一次生成代理对象后用内部实例变量 `singletonInstance`（`Object` 类型）**缓存**，之后所有请求返回这一缓存实例 | 无 |
| `false` | 每次都重新检测各项设置、为当前调用准备一套新环境，再返回**新的代理对象** | **生成性能有损失**；且未设 `targetName` 时会打 warn 日志 |

**2. ProxyFactoryBean 的使用**

它继承了父类 `ProxyCreatorSupport` 的全部配置项，另外添加了自己的独有属性：

| 属性 | 说明 |
|---|---|
| `proxyInterfaces` | `Collection` 类型，用 `<list>` 指定一个或多个要代理的接口类型；与 `interfaces` 属性**完全等效**（用 `proxyInterfaces` 只是为了配置风格统一）。即使不指定，`ProxyFactoryBean` 也会自动检测目标对象所实现的接口 |
| `autodetectInterfaces` | 默认 `true`——没有明确指定要代理的接口类型时，自动检测目标对象实现的接口类型并进行基于接口的代理 |
| `interceptorNames` | 指定多个将要织入目标对象的 Advice / 拦截器 / Advisor，不用再一个个 `addAdvice()` / `addAdvisor()`。两个特性见下 |
| `singleton` | 默认 `true`。**只有需要返回有状态的代理对象时**（如使用 Introduction 的场合）才设为 `false` |

> [!warning] `interceptorNames` 的两个特性
> 1. 如果没有明确为 `ProxyFactoryBean` 设置目标对象，**可以在 `interceptorNames` 的最后一个元素位置放置目标对象的 bean 定义名称**——这是个特例，大部分情况下仍建议明确指定目标对象。
> 2. 在某个元素名称后加 `*` 通配符，可以让 `ProxyFactoryBean` 在容器中**搜寻所有符合条件的 Advisor** 并应用到目标对象，Spring 参考文档称其为 **global advisor**。

代码清单 9-27 global advisor 用法：

```xml
<bean id="proxy" class="org.springframework.aop.framework.ProxyFactoryBean">
    <property name="target" ref="..."/>
    <property name="interceptorNames">
        <list>
            <value>global*</value>
        </list>
    </property>
</bean>
<bean id="global_debug" class="org.springframework.aop.interceptor.DebugInterceptor"/>
<bean id="global_performance" class="org.springframework.aop.interceptor.PerformanceMonitorInterceptor"/>
```

代码清单 9-28 基于接口的代理完整配置：

```xml
<bean id="pointcut" class="org.springframework.aop.support.NameMatchMethodPointcut">
    <property name="mappedName" value="execute"/>
</bean>
<bean id="performanceInterceptor" class="...advice.PerformanceMethodInterceptor"/>
<bean id="performanceAdvisor" class="org.springframework.aop.support.DefaultPointcutAdvisor">
    <property name="pointcut">
        <ref bean="pointcut"/>
    </property>
    <property name="advice">
        <ref bean="performanceInterceptor"/>
    </property>
</bean>
<bean id="task" class="...MockTask"/>
<bean id="taskProxy" class="org.springframework.aop.framework.ProxyFactoryBean">
    <property name="target">
        <ref bean="task"/>
    </property>
    <property name="proxyInterfaces">
        <list>
            <value>.*.ITask</value>
        </list>
    </property>
    <property name="interceptorNames">
        <list>
            <value>performanceAdvisor</value>
        </list>
    </property>
</bean>
```

现在从 Pointcut 到 Advice 再到 Advisor、从目标对象到代理对象，**全部由 IoC 容器统一管理**。

> [!warning] 初学者最容易犯的错误
> 把**目标对象 `task`** 而不是**代理对象 `taskProxy`** 注入依赖的主体对象——把没有织入任何横切逻辑的目标对象注入进去，**一定不会产生任何拦截效果**。
> **推荐实践**：如果没有其他依赖关系指向目标对象，就把目标对象声明为**内部 bean**，从根上杜绝误引用。

代码清单 9-29 内部 bean 写法（并因 `autodetectInterfaces` 默认 `true` 而省略 `proxyInterfaces`）：

```xml
<bean id="taskProxy" class="org.springframework.aop.framework.ProxyFactoryBean">
    <property name="target">
        <bean class="...MockTask"/>
    </property>
    <property name="interceptorNames">
        <list>
            <value>performanceAdvisor</value>
        </list>
    </property>
</bean>
```

如果没有指定要代理的接口类型，并且目标对象也没有实现任何接口 ⇒ `ProxyFactoryBean` 会采用基于类的代理。即使目标对象实现了接口，也可以强制基于类代理（代码清单 9-30）：

```xml
<bean id="taskProxy" class="org.springframework.aop.framework.ProxyFactoryBean">
    <property name="target">
        <bean class="...MockTask"/>
    </property>
    <property name="proxyTargetClass">
        <value>true</value>
    </property>
    <property name="interceptorNames">
        <list>
            <value>performanceAdvisor</value>
        </list>
    </property>
</bean>
```

此时客户端要转型为目标对象的具体类型：

```java
ApplicationContext ctx = ...;
// ITask task = (ITask) ctx.getBean("taskProxy");   ← 不行
MockTask task = (MockTask) ctx.getBean("taskProxy");
task.execute(null);
```

> [!tip] 什么时候必须 `proxyTargetClass=true`
> 依赖的第三方库中的某些类出于简单实用的目的没有面向接口编程，自然没有实现任何接口；我们自己设计的类也可能故意不实现接口。这时只能用 `proxyTargetClass=true` 来解决代理问题。

**Introduction 的织入（p183）**

引入 `ICounter` 接口及实现类，将其行为与状态添加到 `ITask` 的相应实现类中。代码清单 9-31：

```java
public interface ICounter {
    void resetCounter();
    int getCounter();
}
public class CounterImpl implements ICounter {
    private int counter;
    public int getCounter() {
        counter++;
        return counter;
    }
    public void resetCounter() {
        counter = 0;
    }
}
```

代码清单 9-32 配置：

```xml
<bean id="task" class="...MockTask" singleton="false"/>
<bean id="introducedTask" class="org.springframework.aop.framework.ProxyFactoryBean"
      singleton="false">
    <property name="targetName">
        <value>task</value>
    </property>
    <property name="proxyInterfaces">
        <list>
            <value>...ITask</value>
            <value>...ICounter</value>
        </list>
    </property>
    <property name="interceptorNames">
        <list>
            <value>introductionInterceptor</value>
        </list>
    </property>
</bean>
<bean id="introductionInterceptor"
      class="org.springframework.aop.support.DelegatingIntroductionInterceptor"
      singleton="false">
    <constructor-arg>
        <bean class="...CounterImpl"/>
    </constructor-arg>
</bean>
```

```java
ApplicationContext ctx = new ClassPathXmlApplicationContext(...);
Object proxy1 = ctx.getBean("introducedTask");
Object proxy2 = ctx.getBean("introducedTask");
System.out.println(((ICounter) proxy1).getCounter());
System.out.println(((ICounter) proxy1).getCounter());
System.out.println(((ICounter) proxy2).getCounter());
```

> [!warning] 三个 bean 的 scope 必须全部是 prototype（singleton="false"）
> 目标对象的 bean 定义、`ProxyFactoryBean` 的 bean 定义、相应 `IntroductionInterceptor` 的 bean 定义，**全部声明为 prototype**，并且这里使用的是 **`targetName` 而不是 `target` 来指定目标对象**——用 `<ref>` 指定 prototype 类型的依赖会被"固定"成同一个实例（详见本书 IoC 容器部分）。只有这样才能保证每次取得的代理对象都持有各自独有的状态和行为。
> 原书给出的输出示例为「1 / 2 / 1」（说明 proxy1 与 proxy2 各自独立）；**语料中第三个数字 OCR 丢失**，此处按语义补全为 1，实际以原书为准。

> [!note] `DelegatingIntroductionInterceptor` 是"伪军"
> 如果不是采用 prototype 的 scope 为每一个代理对象都分配一个该类型实例，就无法保证各代理对象拥有各自的状态。若改用 `DelegatePerTargetObjectIntroductionInterceptor`，则**可以共用一个该类型的 Advice 实例**（即使用 singleton 的 scope），见代码清单 9-33：

```xml
<bean id="task" class="...MockTask" singleton="false"/>
<bean id="introducedTask" class="org.springframework.aop.framework.ProxyFactoryBean"
      singleton="false">
    <property name="target"><ref bean="task"/></property>
    <property name="proxyInterfaces">
        <value>...ITask</value>
        <value>...ICounter</value>
    </property>
    <property name="interceptorNames">
        <value>introductionInterceptor</value>
    </property>
</bean>
<bean id="introductionInterceptor"
      class="org.springframework.aop.support.DelegatePerTargetObjectIntroductionInterceptor">
    <constructor-arg index="0">
        <value>...CounterImpl</value>
    </constructor-arg>
    <constructor-arg index="1">
        <value>...ICounter</value>
    </constructor-arg>
</bean>
```

> [!note] 自定义 `IntroductionInterceptor` 时，请根据情况设置 `introductionInterceptor` 的 scope 以保证状态独立性。

#### 9.5.4 加快织入的自动化进程（p185）

> [!tip] 问题起点
> 在 IoC 容器中使用 `ProxyFactoryBean` 固然不错，但**要为每个目标对象各写一份 `ProxyFactoryBean` 配置**。系统里业务对象那么多，一个个配置"估计得累得吐血"。
> 提示：如果系统小、横切关注点不多、目标对象少，简单地用 `ProxyFactoryBean` 也不失为合适方式。

**1. 自动代理得以实现的原理**

- 必须以 Spring 的 IoC 容器为依托，更进一步说，需要使用 **`ApplicationContext` 类型的 IoC 容器**（虽然可以进一步编码让 `BeanFactory` 也支持，但既然要自动，还是一步到位的好）。
- 实现建立在 IoC 容器的 **`BeanPostProcessor`** 概念之上：通过 `BeanPostProcessor` 遍历容器中所有 bean 并对其进行操作，在 bean 实例化时**为其生成代理对象并返回，而不是返回实例化后的目标对象本身**。

代码清单 9-34 自动代理实现原理伪代码：

```java
for (bean in IoC container) {
    检查当前bean定义是否符合拦截条件；
    如果符合拦截条件，则 {
        Object proxy = createProxyFor(bean);
        return proxy;
    }
    否则 {
        Object instance = createInstance(bean);
        return instance;
    }
}
```

`createProxyFor(bean)` 的细节就是使用 `ProxyFactory` 或 `ProxyFactoryBean`。关键在**第一行：如何知道拦截条件**：

| 拦截条件的提供方式 | 举例 |
|---|---|
| 外部配置文件传入 | 容器配置文件中注册的 `Pointcut` 以及 `Advisor` 等 |
| 类定义文件中的元数据 | Jakarta Commons Attributes、Java 5 注解（直接在代码类中标注 Pointcut 等拦截信息） |

不管采用哪种方式，都可以提供相应的自动代理实现类来读取这些信息并自动生成代理对象。

**2. 可用的 AutoProxyCreator**

`org.springframework.aop.framework.autoproxy` 包中提供两个常用的 `AutoProxyCreator`：

> [!note] 半自动 vs 全自动
> - **`BeanNameAutoProxyCreator`** —— 比作**半自动步枪**：需要你指定目标对象对应的 beanName 列表。
> - **`DefaultAdvisorAutoProxyCreator`** —— 比作**全自动步枪**：只需在配置文件中注册一下，剩下的事情它全部搞定。

`BeanNameAutoProxyCreator`：

- `beanNames`：指定要对容器中的哪些 bean 自动生成代理对象。
- `interceptorNames`：指定将要应用到目标对象的拦截器、Advice 或 Advisor。
- 可以注册**多个** `BeanNameAutoProxyCreator` 以细化横切逻辑的织入范围。

代码清单 9-35：

```xml
<bean id="target1" class="..."/>
<bean id="target2" class="..."/>
<bean id="mockTask" class="..."/>
<bean id="fakeTask" class="..."/>
<bean id="taskThrowsAdvice" class="...TaskThrowsAdvice"/>
<bean id="performanceInterceptor" class="...PerformanceMethodInterceptor"/>

<bean class="org.springframework.aop.framework.autoproxy.BeanNameAutoProxyCreator">
    <property name="beanNames">
        <list>
            <value>target1</value>
            <value>target2</value>
        </list>
    </property>
    <property name="interceptorNames">
        <value>taskThrowsAdvice</value>
    </property>
</bean>
<bean class="org.springframework.aop.framework.autoproxy.BeanNameAutoProxyCreator">
    <property name="beanNames">
        <list>
            <value>mockTask</value>
            <value>fakeTask</value>
        </list>
    </property>
    <property name="interceptorNames">
        <value>performanceInterceptor</value>
    </property>
</bean>
```

代码清单 9-36 用 `*` 通配符简化配置（如服务层 bean 都以 `service` 结尾）：

```xml
<bean class="org.springframework.aop.framework.autoproxy.BeanNameAutoProxyCreator">
    <property name="beanNames">
        <list>
            <value>target*</value>
            <value>*service</value>
        </list>
    </property>
    <property name="interceptorNames">
        <list>
            <value>performanceInterceptor</value>
        </list>
    </property>
</bean>
```

> [!tip] 容器配置小诀窍（与 `BeanNameAutoProxyCreator` 无关，任何类似场合都能用）
> 对于 `String[]` 型的数组，可以不用 `<list>` 元素，直接用逗号分隔各个元素：
> ```xml
> <bean class="org.springframework.aop.framework.autoproxy.BeanNameAutoProxyCreator">
>     <property name="beanNames">
>         <value>target*,*Task,*service</value>
>     </property>
>     <property name="interceptorNames">
>         <list>
>             <value>performanceInterceptor</value>
>         </list>
>     </property>
> </bean>
> ```

`DefaultAdvisorAutoProxyCreator`（代码清单 9-37）：

```xml
<bean class="org.springframework.aop.framework.autoproxy.DefaultAdvisorAutoProxyCreator"/>
```

```xml
<bean id="target1" class="..."/>
<bean id="target2" class="..."/>
<bean id="mockTask" class="..."/>
<bean id="fakeTask" class="..."/>

<bean id="logAdvisor" class="org.springframework.aop.support.DefaultPointcutAdvisor">
    <property name="pointcut">...</property>
    <property name="advice">
        <bean id="performanceInterceptor" class="...PerformanceMethodInterceptor"/>
    </property>
</bean>
<bean id="logAdvisor" class="org.springframework.aop.support.DefaultPointcutAdvisor">
    <property name="pointcut">...</property>
    <property name="advice">
        <bean id="taskThrowsAdvice" class="...TaskThrowsAdvice"/>
    </property>
</bean>
```

> [!note] `DefaultAdvisorAutoProxyCreator` 只对 Advisor 有效
> 注册到容器后，它自动搜寻容器内的**所有 Advisor**，根据各 Advisor 提供的拦截信息为符合条件的目标对象生成代理对象。**只有 Advisor 才既有 Pointcut 信息以捕捉符合条件的目标对象，又有相应的 Advice** —— 单独的 Advice 没有 Pointcut，无法判断"是否符合条件"。
> 之后从容器中取得的对象实例，就都是已织入横切逻辑的代理对象了，**除非该对象不符合 Pointcut 规定的拦截条件**。

> [!warning] `DefaultAdvisorAutoProxyCreator` 的两条实践建议
> 1. 因为它处理范围比较大，**为避免将不必要的横切逻辑织入到不需要的目标对象之上，应该尽最大程度细化各个 Advisor 的定义**；或者转而使用 `BeanNameAutoProxyCreator` 进行更加细粒度的织入范围控制。
> 2. 如果系统中有许多目标对象类**无法采用"基于接口的代理"形式**进行拦截，就必须明确告知 AOP 框架采用"基于类的代理"。使用自动代理之前，可能需要为每个 `ProxyFactoryBean` 都指定 `proxyTargetClass`；**而使用自动代理之后，因为所有 `AutoProxyCreator` 的父类都继承自 `ProxyConfig`，所以只需在具体 `AutoProxyCreator` 上设置一次 `proxyTargetClass`**，就能控制所有代理对象的生成形式：
> ```xml
> <bean class="org.springframework.aop.framework.autoproxy.DefaultAdvisorAutoProxyCreator">
>     <property name="proxyTargetClass">
>         <value>true</value>
>     </property>
> </bean>
> ```

##### 扩展 AutoProxyCreator（p189）

如果 `BeanNameAutoProxyCreator` 和 `DefaultAdvisorAutoProxyCreator` 都不能满足要求，或者想要其他方式的自动代理（比如基于元数据的方式），可以在 Spring AOP 提供的 **`AbstractAutoProxyCreator`** 或者 **`AbstractAdvisorAutoProxyCreator`** 基础之上实现相应的子类，而不用什么都重新开始。子类中**只需要提供"规则/匹配"一类的逻辑**，必要时也可以覆写相应逻辑。

> [!note] 关键实现机制：AutoProxyCreator 都是 `InstantiationAwareBeanPostProcessor`
> 所有的 `AutoProxyCreator` 都是 `InstantiationAwareBeanPostProcessor`，这种类型的 `BeanPostProcessor` 与普通的 `BeanPostProcessor` 有所不同：
> **当 Spring IoC 容器检测到有 `InstantiationAwareBeanPostProcessor` 类型的 `BeanPostProcessor` 时，会直接通过其中的逻辑构造对象实例返回，而不会走正常的对象实例化流程**——也就是所谓的"短路"。这样，相应的 `AutoProxyCreator` 会直接构造目标对象的代理对象返回，而不是原来的目标对象。

> [!info] 建议复习原书图表：第 190 页 - 图 9-14 AutoProxyCreator 实现结构类图 —— 从 `BeanPostProcessor` → `InstantiationAwareBeanPostProcessor` → `AbstractAutoProxyCreator`，其下分出 `BeanNameAutoProxyCreator` 与 `AbstractAdvisorAutoProxyCreator`，后者再派生 `DefaultAdvisorAutoProxyCreator` 与 `AspectJAwareAdvisorAutoProxyCreator`（子类 `AnnotationAwareAspectJAutoProxyCreator`）。这张图是第 9 章与第 10 章的衔接点。

- **`AspectJAwareAdvisorAutoProxyCreator`** 是 Spring 2.0 之后的 `AutoProxyCreator` 实现，也算是一个 `AutoProxyCreator` 的自定义实现。
- 它的子类 **`AnnotationAwareAspectJAutoProxyCreator`** 可以支持根据 Java 5 的注解捕获信息以完成自动代理（详见 10.1.1 节）。
- Spring AOP 还支持基于 Jakarta Commons Attributes 元数据的自动代理机制，但随着 Java 5 注解的普及，原书不再解释——**原理无非是"拦截信息的提供方式不同"而已**。如果想使用基于元数据的自动代理而又不能升级到 Java 5，可参照 Spring 参考文档。

### 9.6 TargetSource（p190）

> [!tip] 本节定位
> 除了 `setTarget()` 指定具体目标对象、`setTargetName()` 指定目标对象在 IoC 容器中的 bean 定义名称之外，**还有第三种方式：通过 `setTargetSource()` 指定目标对象**。

`TargetSource` 的作用**就好像是为目标对象在外面加了一个壳，或者说它就像是目标对象的容器**。当每个针对目标对象的方法调用经历层层拦截而到达调用链的终点时，就该调用目标对象上定义的方法了——但这时 Spring AOP 做了点儿手脚：**它不是直接调用目标对象上的方法，而是通过"插足于"调用链与实际目标对象之间的某个 `TargetSource` 来取得具体目标对象，然后再调用从 `TargetSource` 中取得的目标对象上的相应方法**。

> [!info] 建议复习原书图表：第 191 页 - 图 9-15 TargetSource 示意图 —— 调用链末端并不直接打在目标对象上，而是先经 `TargetSource.getTarget()` 取对象。这是理解 TargetSource 全部玩法的关键一图。

- 通常情况下，无论是通过 `setTarget()` 还是 `setTargetName()` 设置的目标对象，**框架内部都会通过一个 `TargetSource` 实现类对其进行封装** ⇒ 框架内部以统一的方式处理调用链终点的目标对象。
- **`TargetSource` 最主要的特性**：**每次的方法调用都会触发 `TargetSource` 的 `getTarget()` 方法**，由它决定本次调用作用于哪个具体对象实例。由此可以：
  - 提供一个目标对象池，每次从池中取得；
  - 让一个 `TargetSource` 实现类持有多个目标对象实例，然后按某种规则在每次方法调用时返回相应的目标对象实例。
- 也可以让 `TargetSource` 只持有一个目标对象实例 ⇒ 这就是 `ProxyFactory` / `ProxyFactoryBean` 处理目标对象的通常方式，它们内部会构造一个 **`org.springframework.aop.target.SingletonTargetSource`** 实例，而 `SingletonTargetSource` 会针对每次方法调用都返回同一个目标对象实例的引用。

#### 9.6.1 可用的 TargetSource 实现类（p191）

以下 `TargetSource` 实现类**全部位于 `org.springframework.aop.target` 包**中。

**1. `SingletonTargetSource`**

使用最多的 `TargetSource` 实现类（虽然我们可能并不知道）——通过 `ProxyFactoryBean` 的 `setTarget()` 设置完目标对象之后，其内部会自行使用一个 `SingletonTargetSource` 对设置的目标对象进行封装。实现很简单：内部只持有一个目标对象，每次方法调用到达时都返回这同一个目标对象。

代码清单 9-38：

```xml
<bean id="target" class="..."/>
<bean id="singletonTargetSource" class="org.springframework.aop.target.SingletonTargetSource">
    <constructor-arg>
        <ref bean="target"/>
    </constructor-arg>
</bean>
<bean id="targetProxy" class="org.springframework.aop.framework.ProxyFactoryBean">
    <property name="targetSource">
        <ref bean="singletonTargetSource"/>
    </property>
    <property name="interceptorNames">
        <list>
            <value>anyInterceptor</value>
        </list>
    </property>
</bean>
```

> [!note] 该实例其实没有什么太大意义——设置一个 `SingletonTargetSource` 型的 TargetSource，其实跟直接 `setTarget()` 是等效的。

**2. `PrototypeTargetSource`（p192）**

与 `SingletonTargetSource` 正好相反：每次方法调用到达调用链终点、即将调用目标对象上的方法时，都会返回一个**新的目标对象实例**。

代码清单 9-39：

```xml
<bean id="target" class="..." singleton="false"/>
<bean id="prototypeTargetSource" class="org.springframework.aop.target.PrototypeTargetSource">
    <property name="targetBeanName">
        <value>target</value>
    </property>
</bean>
<bean id="targetProxy" class="org.springframework.aop.framework.ProxyFactoryBean">
    <property name="targetSource">
        <ref bean="prototypeTargetSource"/>
    </property>
    <property name="interceptorNames">
        <list>
            <value>anyInterceptor</value>
        </list>
    </property>
</bean>
```

> [!warning] `PrototypeTargetSource` 每次都要返回新实例，所以有两点必须注意
> 1. 目标对象的 bean 定义**声明的 scope 必须为 prototype**。
> 2. 通过 **`targetBeanName`** 属性指定目标对象的 bean 定义名称，**而不是引用**（`<ref>`）——道理与第 4 章讲解 IoC 容器时相同：用 `<ref>` 引用 prototype 依赖会被"固定"成同一个实例。

代码清单 9-40 单元测试（应得 Green Bar）：

```java
public void testPrototypeTargetSource() throws Exception {
    Object proxy = ctx.getBean("targetProxy");
    Object targetObject0 = ((Advised) proxy).getTargetSource().getTarget();
    Object targetObject1 = ((Advised) proxy).getTargetSource().getTarget();
    Object targetObject2 = ((Advised) proxy).getTargetSource().getTarget();
    assertNotSame(targetObject0, targetObject1);
    assertNotSame(targetObject1, targetObject2);
    assertNotSame(targetObject0, targetObject2);
}
```

**3. `HotSwappableTargetSource`（p193）**

> [!note] 这是作者认为比较有用的一个 `TargetSource` 实现
> 用它封装目标对象，可以让我们在**应用程序运行的时候**，根据某种特定条件**动态地替换目标对象类的具体实现**，而所有这些**对于调用者来说都是透明的**。比如 `IService` 有多个实现类，程序启动后默认实现出了问题，可以马上切换到另一个实现上。

- 替换方法声明：**`public Object swap(Object newTarget)`** —— 用新的目标对象实例将旧的目标对象实例替换掉，**该方法会返回被替换的旧的目标对象实例**。
- 构造时必须提供一个默认的目标对象实例（代码清单 9-41）：

```xml
<bean id="task" class="org.darrenstudio.books.unveilspring.aop.advisor.MockTask"/>
<bean id="hotSwapTargetSource" class="org.springframework.aop.target.HotSwappableTargetSource">
    <constructor-arg>
        <ref bean="task"/>
    </constructor-arg>
</bean>
<bean id="taskProxy" class="org.springframework.aop.framework.ProxyFactoryBean">
    <property name="targetSource" ref="hotSwapTargetSource"/>
    <property name="interceptorNames">
        <list>
            <value>anyInterceptor</value>
        </list>
    </property>
</bean>
```

代码清单 9-42 运行时替换：

```java
Object proxy = ctx.getBean("taskProxy");
Object initTarget = ((Advised) proxy).getTargetSource().getTarget();
HotSwappableTargetSource hotSwapTargetSource =
    (HotSwappableTargetSource) ctx.getBean("hotSwapTargetSource");
Object oldTarget = hotSwapTargetSource.swap(new ITask() {
    public void execute(TaskExecutionContext ctx) {
        // 省略
    }
});
Object newTarget = ((Advised) proxy).getTargetSource().getTarget();
assertSame(initTarget, oldTarget);
assertNotSame(initTarget, newTarget);
```

> [!tip] 实战场景：双数据源互换
> 作者曾在 2005 年用 `HotSwappableTargetSource` 解决**双数据源的互换问题**：两个数据库双机热备，一个挂掉就把程序迅速切换到另一个数据库。做法是**捕捉数据库相关异常**，捕捉到必要的切换信息后调用 `swap()` 用新的数据源替换旧的数据源。
> 推而广之：可以在某个拦截器中持有 `HotSwappableTargetSource` 的引用，一旦满足相应条件就调用 `swap()`；也可以设置定时任务持有其引用，每隔一段时间用新的目标对象置换掉旧的。

**4. `CommonsPoolTargetSource`（p194）**

有时不想每次都返回新对象，而是想返回**有限数目**的目标对象实例——这些目标对象实例"地位"平等，就像数据库连接池中的那些 `Connection`。`CommonsPoolTargetSource` 使用现有的 **Jakarta Commons Pool** 提供对象池支持，用法跟 `PrototypeTargetSource` 差别不大（代码清单 9-43）：

```xml
<bean id="target" class="..." singleton="false"/>
<bean id="poolingTargetSource" class="org.springframework.aop.target.CommonsPoolTargetSource">
    <property name="targetBeanName">
        <value>target</value>
    </property>
</bean>
<bean id="targetProxy" class="org.springframework.aop.framework.ProxyFactoryBean">
    <property name="targetSource">
        <ref bean="poolingTargetSource"/>
    </property>
    <property name="interceptorNames">
        <list>
            <value>anyInterceptor</value>
        </list>
    </property>
</bean>
```

> [!note] 注意事项与扩展点
> 1. 与 `PrototypeTargetSource` 差不多——**要使用 prototype 型 scope 的 bean 定义**。
> 2. `CommonsPoolTargetSource` 还有许多控制对象池的可配置属性，比如**对象池的大小、初始对象数量**等，都可以在配置中指定（详见其 Javadoc）。
> 3. 如果它不能满足要求，或者因为其他原因不能使用 Jakarta Commons Pool，可以通过扩展 **`org.springframework.aop.target.AbstractPoolingTargetSource`** 实现自己的对象池化 `TargetSource`。

**5. `ThreadLocalTargetSource`（p195）**

想为不同的线程调用提供不同的目标对象时使用 `org.springframework.aop.target.ThreadLocalTargetSource`，它可以保证各自线程上对目标对象的调用被分配到**当前线程对应的那个目标对象实例**上。其实它**无非就是对 JDK 标准的 `ThreadLocal` 进行了简单的封装而已**（**ThreadLocal**）。

代码清单 9-44：

```xml
<bean id="target" class="..." singleton="false"/>
<bean id="threadLocalTargetSource"
      class="org.springframework.aop.target.ThreadLocalTargetSource">
    <property name="targetBeanName">
        <value>target</value>
    </property>
</bean>
<bean id="targetProxy" class="org.springframework.aop.framework.ProxyFactoryBean">
    <property name="targetSource">
        <ref bean="threadLocalTargetSource"/>
    </property>
    <property name="interceptorNames">
        <list>
            <value>anyInterceptor</value>
        </list>
    </property>
</bean>
```

> [!warning] 别忘记把目标对象 bean 定义的 scope 设置成 prototype——毕竟每个线程起码得有自己的目标对象实例。**要是非设置成 singleton，Spring AOP 会"给你好看"——异常伺候。**

> [!note] 五种内置 TargetSource 横向对比
> | 实现类 | 每次 `getTarget()` 返回 | 目标对象 scope 要求 | 典型场景 |
> |---|---|---|---|
> | `SingletonTargetSource` | 同一个实例 | 无（框架默认封装方式） | 默认；与直接 `setTarget()` 等效 |
> | `PrototypeTargetSource` | 全新的实例 | **prototype** | 无状态、需实例隔离 |
> | `HotSwappableTargetSource` | 当前实例（可 `swap()` 替换） | singleton 即可 | 运行时热切换（双数据源） |
> | `CommonsPoolTargetSource` | 对象池中的一个实例 | **prototype** | 数量有限、创建昂贵的对象 |
> | `ThreadLocalTargetSource` | 当前线程绑定的实例 | **prototype** | 线程隔离 |

#### 9.6.2 自定义 TargetSource（p195）

`TargetSource` 接口（继承 `TargetClassAware`）只定义了 4 个方法：

```java
public interface TargetSource extends TargetClassAware {
    Class getTargetClass();
    boolean isStatic();
    Object getTarget() throws Exception;
    void releaseTarget(Object target) throws Exception;
}
```

| 方法 | 语义 |
|---|---|
| `getTargetClass()` | 返回目标对象类型 |
| `isStatic()` | 表明是否要返回同一个目标对象实例。`SingletonTargetSource` 的这个方法肯定返回 `true`，其他实现根据情况，**通常返回 `false`** |
| `getTarget()` | **核心**——要返回哪个目标对象实例，完全由它说了算 |
| `releaseTarget(Object)` | 具体调用过程结束时，如果 `isStatic()` 为 `false`，则会调用它以释放当前调用的目标对象。但**是否需要释放完全由实现的需要决定，大部分时候该方法可以空着不实现** |

代码清单 9-45 自定义 `AlternativeTargetSource`（内部计数器，**计数器为奇数时返回第一个目标对象实例，否则返回第二个**）：

```java
public class AlternativeTargetSource implements TargetSource {
    private ITask alternativeTaskOne;
    private ITask alternativeTaskTwo;
    private int counter;

    public AlternativeTargetSource(ITask task1, ITask task2) {
        this.alternativeTaskOne = task1;
        this.alternativeTaskTwo = task2;
    }

    public Object getTarget() throws Exception {
        try {
            if (counter % 2 == 0)
                return alternativeTaskTwo;
            else
                return alternativeTaskOne;
        }
        finally {
            counter++;
        }
    }

    public Class getTargetClass() {
        return ITask.class;
    }

    public boolean isStatic() {
        return false;
    }

    public void releaseTarget(Object arg0) throws Exception {
        // 什么也不做
    }
}
```

代码清单 9-46 使用：

```java
ITask task1 = new ITask() {
    public void execute(TaskExecutionContext ctx) {
        System.out.println("execute in Task1.");
    }
};
ITask task2 = new ITask() {
    public void execute(TaskExecutionContext ctx) {
        System.out.println("execute in Task2.");
    }
};
ProxyFactory pf = new ProxyFactory();
TargetSource targetSource = new AlternativeTargetSource(task1, task2);
pf.setTargetSource(targetSource);
Object proxy = pf.getProxy();
((ITask) proxy).execute(null);
((ITask) proxy).execute(null);
((ITask) proxy).execute(null);
((ITask) proxy).execute(null);
((ITask) proxy).execute(null);
```

输出（多次方法调用所发生的目标对象实际上是**交错变换**的）：

```text
execute in Task2.
execute in Task1.
execute in Task2.
execute in Task1.
execute in Task2.
```

> [!note] 为什么第一次输出的是 Task2
> 计数器从 0 开始，且 `getTarget()` 在 `finally` 中自增 ⇒ 第 1 次调用时 `counter = 0`，走 `counter % 2 == 0` 分支返回 `alternativeTaskTwo`。
> 这个 `TargetSource` 实现本身没有太大意义，但扩展一下就说不定了——**主要价值在于可以根据应用的具体场景给出特定的 `TargetSource` 实现**。
> 如果自定义 `TargetSource` 不在乎是否依赖 Spring 的 IoC 容器，也可以考虑直接基于 `org.springframework.aop.target` 包中的几个抽象类进行扩展，省却部分劳烦。

#### 9.7 小结（p197）

> [!note] 本章的核心结论
> 本章详尽剖析了 Spring AOP 中的各种概念和实现原理，**这些概念和实现原理是 Spring AOP 发布之初就确定的，是整个框架的基础**。纵使框架版本如何升级，甚至为 Spring AOP 加入更多特性，在升级和加入特性的过程中，也将**一直秉承 Spring AOP 的这些理念**。
> 了解 Spring AOP 框架发布之初就确立的各种概念和原理，可以帮助我们更好地理解和使用 Spring AOP，甚至帮助我们去**扩展** Spring AOP。而接下来要讲述的，就是 Spring 2.0 之后对 Spring AOP 进行的扩展。

> [!question] 第 9 章自测清单
> 1. Spring AOP 为什么**只支持方法执行（Method Execution）类型的 Joinpoint**？请说出 3 条理由。
> 2. `Pointcut` 接口由哪两个部分组成？`ClassFilter` 与 `MethodMatcher` 各自负责什么？静态 Pointcut 与动态 Pointcut 的差别与性能代价？
> 3. Spring AOP 提供了哪些现成的 Pointcut 实现？`ControlFlowPointcut` 的匹配依据是什么？
> 4. per-class 与 per-instance 两类 Advice 的差别是什么？各举出代表接口。
> 5. `MethodBeforeAdvice` / `ThrowsAdvice` / `AfterReturningAdvice` / `MethodInterceptor` 各自能拿到什么信息、能做什么、不能做什么？
> 6. 为什么 Introduction 只能应用于对象级别的拦截？为什么 Introduction 的 Advice/Advisor 不能与其他 Advice/Advisor 混用？
> 7. Spring 里的 Aspect 叫什么？`PointcutAdvisor` 家族有哪些代表实现？`Ordered` 的顺序号语义到底是"越大越优先"还是"越小越优先"？
> 8. `ProxyFactory` 会在哪三种情况下采用基于类的代理？`ProxyConfig` 的 5 个 boolean 属性（`proxyTargetClass` / `optimize` / `opaque` / `exposeProxy` / `frozen`）各管什么？默认值分别是什么？
> 9. `ProxyFactoryBean` 应该怎样断词？`getObject()` 在 `singleton=true` 与 `false` 时行为有何不同？为什么 `singleton=false` 时要用 `targetName` 而不是 `<ref>`？
> 10. `interceptorNames` 的两个特性是什么？什么叫 global advisor？为什么建议把目标对象配成内部 bean？
> 11. `BeanNameAutoProxyCreator` 与 `DefaultAdvisorAutoProxyCreator` 的差异？为什么后者**只对 Advisor 有效**？
> 12. 自动代理为什么必须依托 `ApplicationContext`？`InstantiationAwareBeanPostProcessor` 相比普通 `BeanPostProcessor` "短路"在哪里？
> 13. `TargetSource` 的 4 个方法分别是什么？`isStatic()` 为 `false` 时框架会额外调用哪个方法？
> 14. 五种内置 `TargetSource` 各适用于什么场景？哪些必须把目标对象声明为 prototype？

---

## 第 10 章 Spring AOP 二世（p198）

> [!abstract] 本章主线
> Spring 框架 2.0 版本发布之后，Spring AOP 增加了新的特性（更准确地说是**新的使用方式**），两条主线：
> 1. **`@AspectJ` 形式的 Spring AOP** —— 支持 AspectJ 发布的 @AspectJ 形式的 AOP 实现方式。现在可以直接使用 **POJO** 来定义 Aspect 以及相关的 Advice，并使用一套标准的注解标注这些 POJO，Spring AOP 会根据注解信息查找相关的 Aspect 定义，并将其声明的横切逻辑织入当前系统。
> 2. **基于 Schema 的 AOP** —— 简化了的 XML 配置方式。使用新的基于 XSD 的配置方式，可以使用 `aop` 独有的命名空间，并且注册和使用 POJO 形式实现的 AOP 概念实体；因为引入了 AspectJ 的 Pointcut 描述语言，也可以在新的配置方式中使用 AspectJ 形式的 Pointcut 表达式。
>
> 这只是从**使用的角度**来看。如果从更"本质"一点儿的角度分析，2.0 之后最主要的其实是下面两点：
> 1. 可以使用 POJO 声明 Aspect 和相关的 Advice，**而再也不用像 1.x 版本中那样，要实现特定的 Advice 就需要实现规定的接口**。
> 2. 获得了新的 Pointcut 表述方式（引入 AspectJ 的 Pointcut 描述语言），**再也不用在"直接指定方法名"还是"使用正则表达式"之间选择了**。至于基于 XSD 的简化配置方式，应该算是锦上添花之作。

> [!warning] Spring AOP 集成了 AspectJ，但只是"借来 AspectJ 的皮大衣用一下"（高频考点）
> 底层各种概念的实现以及织入方式，**依然使用的是 Spring AOP 原先的实现体系**。
> 作者的比喻：这就好像我们中国人说中国话，而英语在世界上较为普及、影响力较广，我们可以学习英语、把英语拿过来为我所用，但本质上我们还是中国人，而不是英国人。
> **换句话说，Spring AOP 还是 Spring AOP，只不过多学了门外语而已。**
> 具体到实现：Spring AOP **只使用 AspectJ 的类库进行 Pointcut 的解析和匹配**，最终的实现机制还是 Spring AOP 最初的架构——也就是**使用代理模式处理横切逻辑的织入**。

### 10.1 @AspectJ 形式的 Spring AOP（p198）

`@AspectJ` 代表一种定义 Aspect 的风格，它让我们能够以 POJO 的形式定义 Aspect，**没有其他接口定义限制**。唯一需要的，就是使用相应的注解标注这些 Aspect 定义的 POJO 类。之后，Spring AOP 会根据标注的注解搜索这些 Aspect 定义类，然后将其织入系统。

> [!note] 好处
> 这种方式是从 AspectJ 所引入的，**定义的 Aspect 类基本上可以在 Spring AOP 和 AspectJ 之间通用**。

#### 10.1.1 @AspectJ 形式 AOP 使用之先睹为快（p198）

如果把之前 `PerformanceMethodInterceptor` 定义的横切逻辑以 @AspectJ 形式实现，首先得定义一个 Aspect——**以最普通的 POJO 来定义这个 Aspect 就可以**。重构后的 `PerformanceMethodInterceptor` 见代码清单 10-1：

```java
@Aspect
public class PerformanceTraceAspect {
    private final Log logger = LogFactory.getLog(PerformanceTraceAspect.class);

    @Pointcut("execution(public void *.method1()) || execution(public void *.method2())")
    public void pointcutName() {}

    @Around("pointcutName()")
    public Object performanceTrace(ProceedingJoinPoint joinpoint) throws Throwable {
        Stopwatch watch = new Stopwatch();
        try {
            watch.start();
            return joinpoint.proceed();
        }
        finally {
            watch.stop();
            if (logger.isInfoEnabled()) {
                logger.info("PT in method[" +
                            joinpoint.getSignature().getName() +
                            "] >>> " + watch.toString());
            }
        }
    }
}
```

> [!note] 定义这个 Aspect 需要做三件事
> 1. **再无需像 1.x 时代的 Spring AOP 那样实现相应的接口**；
> 2. 唯一要做的就是为这个 Aspect 类加上 **`@Aspect`** 注解——稍后可以根据这个"印记"来判断 Classpath 中哪些类是我们要找的 Aspect；
> 3. Aspect 中可以定义多个 Pointcut 以及多个 Advice，所以还要通过 **`@Pointcut`** 注解指定 Pointcut 定义，通过 **`@Around`** 等注解来指定哪些方法定义了相应的 Advice 逻辑。

假设有如下目标对象类定义：

```java
public class Foo {
    public void method1() {
        System.out.println("method1 execution.");
    }
    public void method2() {
        System.out.println("method2 execution.");
    }
}
```

现在有**两种方式**将 Aspect 定义织入这个目标对象类，实现对符合 Pointcut 定义的 Joinpoint（也就是方法执行）进行拦截。

**方式 1：编程方式织入**

还记得讲解 `ProxyFactory` 时提到过它的另一个"兄弟"吗？那就是 **`org.springframework.aop.aspectj.annotation.AspectJProxyFactory`**。

```java
AspectJProxyFactory weaver = new AspectJProxyFactory();
weaver.setProxyTargetClass(true);
weaver.setTarget(new Foo());
weaver.addAspect(PerformanceTraceAspect.class);
Object proxy = weaver.getProxy();
((Foo) proxy).method1();
((Foo) proxy).method2();
```

> [!note] `AspectJProxyFactory` 的使用与 `ProxyFactory` 没有太大差别，只不过多了 **`addAspect()`** 方法，通过该方法可以直接添加相应的 Aspect 定义。**实际上，如果我们愿意，完全可以把 `AspectJProxyFactory` 当作 `ProxyFactory` 来用。**

**方式 2：通过自动代理织入（推荐）**

针对 @AspectJ 风格的 AOP，Spring AOP 专门提供了一个 `AutoProxyCreator` 实现类进行自动代理，以免去过多编码和配置工作，即 **`org.springframework.aop.aspectj.annotation.AnnotationAwareAspectJAutoProxyCreator`**。它是在 `AbstractAdvisorAutoProxyCreator` 基础上给出的一个扩展类，**直接父类是 `AspectJAwareAdvisorAutoProxyCreator`**。

与其他 `AutoProxyCreator` 一样，只需在 IoC 容器的配置文件中注册一下即可：

```xml
<bean class="org.springframework.aop.aspectj.annotation.AnnotationAwareAspectJAutoProxyCreator">
    <property name="proxyTargetClass" value="true"></property>
</bean>
<bean id="performanceAspect"
      class="org.darrenstudio.books.unveilspring.aop.aspectj.PerformanceTraceAspect"/>
<bean id="target" class="Foo"/>
```

```java
ApplicationContext ctx = new ClassPathXmlApplicationContext("...");
Object proxy = ctx.getBean("target");
((Foo) proxy).method1();
((Foo) proxy).method2();
```

`AnnotationAwareAspectJAutoProxyCreator` 会自动搜集 IoC 容器中注册的 Aspect，并应用到符合 Pointcut 定义的各个目标对象上。**如果把 target 作为依赖对象注入其他的 bean 定义，那么依赖的主体对象现在持有的也是被代理过的目标对象。**

基于 XSD 的更简洁配置方式（代码清单 10-2）：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:aop="http://www.springframework.org/schema/aop"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans-2.0.xsd
       http://www.springframework.org/schema/aop
       http://www.springframework.org/schema/aop/spring-aop-2.0.xsd">

    <aop:aspectj-autoproxy proxy-target-class="true">
    </aop:aspectj-autoproxy>

    <bean id="target" class="org.darrenstudio.books.unveilspring.aop.aspectj.Foo">
    </bean>
    <bean id="performanceAspect"
          class="org.darrenstudio.books.unveilspring.aop.aspectj.PerformanceTraceAspect"/>
</beans>
```

通过面向 `aop` 命名空间的 **`<aop:aspectj-autoproxy>`**，可以达到与基于 DTD 的配置方式中直接声明 `AnnotationAwareAspectJAutoProxyCreator` 相同的效果——**该元素背后的工作实际上就是由 `AnnotationAwareAspectJAutoProxyCreator` 来做的**。另外，不要忘了将 aop 命名空间的 Schema 定义引入 XSD 定义。

> [!warning] 两个必须记住的注意点
> 1. 使用 @AspectJ 形式的 AOP 时，**应该尽量使用容器内的自动代理支持**；通常，只有出于**测试目的**才会使用编程的方式进行直接的织入操作。而且在使用过程中你会发现，**这两种织入方式是有差异的，一些行为并不统一**。
> 2. 从现在开始，只要使用到 @AspectJ 形式的 AOP，就**不要忘了将 `aspectjweaver.jar` 和 `aspectjrt.jar` 加入到应用程序的 Classpath 中**——因为有些具体工作是要求助于 AspectJ 的类库的。

#### 10.1.2 @AspectJ 形式的 Pointcut（p201）

在 Spring 框架发布 2.0 版本之前，Spring AOP 没有像 AspectJ 那样正式的 Pointcut 描述语言，而且只支持方法级别的拦截，所以通常情况下"简单的方法名指定"以及"正则表达式"两种方式基本可以很好地达到目的。2.0 之后 Spring AOP 集成了 AspectJ 的部分功能，其中就包括 **AspectJ 的 Pointcut 描述语言支持**。

**1. @AspectJ 形式 Pointcut 的声明方式**

@AspectJ 形式的 Pointcut 声明**依附在 `@Aspect` 所标注的 Aspect 定义类之内**：通过使用 **`org.aspectj.lang.annotation.Pointcut`** 这个注解，指定 AspectJ 形式的 Pointcut 表达式之后，将这个指定了相应表达式的注解标注到 Aspect 定义类的某个方法上即可（代码清单 10-3）：

```java
@Aspect
public class YourAspect {
    @Pointcut("aspectj style pointcut expression")   // pointcut_expression
    public void pointcutMethod1() {}                 // pointcut_signature

    @Pointcut("aspectj style pointcut expression")   // pointcut_expression
    private void pointcutMethod2() {}                // pointcut_signature
}
```

@AspectJ 形式的 Pointcut 声明包含如下两个部分：

| 组成 | 说明 |
|---|---|
| **Pointcut Expression** | 载体为 `@Pointcut`，该注解是**方法级别的注解**，所以 **Pointcut Expression 不能脱离某个方法单独声明**；Pointcut Expression 附着于其上的方法称为该 Pointcut Expression 的 **Pointcut Signature**。Pointcut Expression 是**真正规定 Pointcut 匹配规则**的地方，由两部分组成：① **Pointcut 标志符（Pointcut Designator）**——表明该 Pointcut 将以什么样的行为来匹配表达式；② **表达式匹配模式**——在标志符之内指定具体的匹配模式 |
| **Pointcut Signature** | 具体化为一个方法定义，它是 Pointcut Expression 的载体。**除了返回类型必须是 `void` 之外，没有其他限制**。方法修饰符所起的作用与 Java 语言中语义相同：`public` 型的 Pointcut Signature 可以在**其他 Aspect 定义中引用**，`private` 则**只能在当前 Aspect 定义中引用** |

可以将 Pointcut Signature 作为相应 Pointcut Expression 的**标志符**，在 Pointcut Expression 的定义中取代重复的 Pointcut 表达式定义（代码清单 10-4）：

```java
@Aspect
public class YourAspect {
    @Pointcut("execution(void method1())")   // pointcut_expression
    public void method1Execution() {}        // pointcut_signature

    @Pointcut("method1Execution()")          // pointcut_expression
    private void stillMethod1Execution() {}  // pointcut_signature
}
```

`stillMethod1Execution()` 的 Pointcut Expression 通过第一个 Pointcut 定义的 Pointcut Signature（即 `method1Execution()`）引用了第一个 Pointcut 定义，所以**这两个 Pointcut 定义的规则是一样的**。

AspectJ Pointcut 表达式支持通过 **`&&`、`||` 以及 `!`** 逻辑运算符进行 Pointcut 表达式之间的逻辑运算，运算符可以应用于具体的 Pointcut 表达式，以及相应的 Pointcut Signature（代码清单 10-5）：

```java
@Aspect
public class YourAspect {
    @Pointcut("execution(void method1())")
    private void method1Exec() {}

    @Pointcut("execution(void method2())")
    private void method2Exec() {}

    @Pointcut("execution(void method1()) || execution(void method2())")
    public void bothMethodExec() {}

    @Pointcut("method1Exec() || method2Exec()")
    public void bothMethodExec2() {}
}
```

> [!tip] 公用 Pointcut 的组织方式（代码清单 10-6）
> 对于一个系统中能够公用或者统一管理的一类 Pointcut，完全可以声明一个**专门的 Aspect** 来定义这些 Pointcut：
> ```java
> @Aspect
> public class SystemCommonsAspect {
>     @Pointcut("pointcut expression")
>     public void commonPointcut1() {}
>
>     @Pointcut("pointcut expression")
>     public void commonPointcut2() {}
> }
> ```
> 然后在其他 Aspect 定义的 Pointcut 定义中引用它们，以避免重复定义：
> ```java
> @Aspect
> public class OtherAspect {
>     @Pointcut("package.SystemCommonsAspect.commonPointcut1() || " +
>               "package.SystemCommonsAspect.commonPointcut2()")
>     public void compositePointcutDefinition() {}
> }
> ```
> 注意：因为前两个简单的 Pointcut 定义只需要在当前 Aspect 内引用，所以声明为 `private`；**也完全可以将其声明为 `public` 型的，这样其他 Aspect 中的 Pointcut 定义同样可以引用得到**。

**2. @AspectJ 形式 Pointcut 表达式的标志符（p203）**

> [!warning] 重要限制（高频考点）
> AspectJ 的 Pointcut 表达式可用标志符很丰富，基本上可以囊括所有 Joinpoint 类型的表述。**但是，因为 Spring AOP 只支持方法级别的 Joinpoint**，所以可以通过 `AspectJExpressionPointcut` 指定的 AspectJ 形式的 Pointcut 表达式**是有一定限制的**——我们只能使用 AspectJ 的 Pointcut 表述语言中的**少数几种标志符**。

**`execution`（p204）**

Spring AOP 仅支持方法执行类型的 Joinpoint，所以 **`execution` 将会是使用最多的标志符**，用来匹配拥有指定方法签名的 Joinpoint。使用 `execution` 标志符的 Pointcut 表达式的规定格式如下：

```text
execution(modifiers-pattern? ret-type-pattern declaring-type-pattern?
          name-pattern(param-pattern) throws-pattern?)
```

其中，**方法的返回类型、方法名以及参数部分的匹配模式是必须指定的**，其他部分的匹配模式可以省略。

假设拥有以下类定义：

```java
public class Foo {
    public void doSomething(String arg) {
        ...
    }
}
```

| 表达式 | 说明 |
|---|---|
| `execution(public void Foo.doSomething(String))` | 完整写法，匹配 `Foo.doSomething` 的方法执行 |
| `execution(void doSomething(String))` | 因为部分匹配模式可以省略，简化后的写法 |

`execution` 表达式中可以使用两种通配符 `*`、`..`：

| 通配符 | 可用位置与语义 |
|---|---|
| `*` | 可用于**任何部分**的匹配模式中，匹配**相邻的多个字符**（一个 word）。例如可简化成 `execution(* *(String))`（注意：这样简化后匹配的范围要比原表达式广得多）；也可以在方法参数匹配模式中使用：`execution(* *(*))` 表示**只有一个参数**的方法，参数类型可以为任何类型 |
| `..` | 只能在**两个位置**使用：① `declaring-type-pattern` 规定的位置——可以指定多个层次的类型声明；② 方法参数匹配模式的位置——表示该方法可以有 **0 到多个参数**，参数类型不限 |

```text
execution(void cn.spring21.*.doSomething(*))
// 只指定到 cn.spring21 这一层下的所有类型

execution(void cn.spring21..*.doSomething(*))
// 可以匹配 cn.spring21 包下的所有类型，以及 cn.spring21 下层包下声明的所有类型

execution(void doSomething(..))
// 该方法可以有 0 到多个参数，参数类型不限
// 注意：如果在这里使用 * ，只能匹配一个参数

execution(void doSomething(String,..))
// 匹配两个参数的 doSomething 方法，第一个参数为 String 类型，第二个参数类型不限

execution(void doSomething(..,String))
// 匹配拥有多个参数的 doSomething 方法，之前几个参数类型不限，但最后一个参数类型必须为 String

execution(void doSomething(*,String,..))
// 第一个参数类型不限，第二个参数类型为 String，其他剩余参数数量、类型均不限
```

**`within`（p205）**

`within` 标志符**只接受类型声明**，它将会匹配指定类型下所有的 Joinpoint。不过因为 Spring AOP 只支持方法级别的 Joinpoint，所以**在为 `within` 指定某个类后，它将匹配指定类所声明的所有方法执行**。

```text
within(cn.spring21.aop.target.MockTarget)
// 在 Spring AOP 中将会匹配 MockTarget 类中的所有方法声明

within(cn.spring21.aop.target.*)
// 匹配 cn.spring21.aop.target 包下所有类型内部的方法级别的 Joinpoint

within(cn.spring21.aop..*)
// 匹配 cn.spring21.aop.target 以及其子包下所有类型的内部方法级别的 Joinpoint
```

**`this` 和 `target`（p205）**

之所以把这两个标志符放在一起讲，是因为通过对比可以更清楚地了解它们各自的语义。

在 **AspectJ** 中：`this` 指代**调用方法一方所在的对象（caller）**，`target` 指代**被调用方法所在的对象（callee）**。通常可以同时使用这两个标志符限定方法的调用关系——比如 Object1、Object2 都会调用 Object3 的某个方法，那么 `this(Object2) && target(Object3)` **只会当 Object2 调用 Object3 上的方法时才匹配**，而 Object1 调用 Object3 上的方法则不会被匹配。

> [!warning] Spring AOP 中的 `this` / `target` 语义**有别于** AspectJ 中的原始语义（高频考点）
> - **`this` 指代的是目标对象的代理对象**：使用 `this(ObjectType)` 作为 Pointcut 定义时，当**目标对象的代理对象是 `ObjectType` 类型**时，该 Pointcut 定义将匹配 `ObjectType` 类型中所有的 Joinpoint（在 Spring AOP 中当然就是所有的方法执行）。
> - **`target` 如其名，指代的就是目标对象**：使用 `target(ObjectType)` 时，当**目标对象是 `ObjectType` 类型**时，该 Pointcut 定义将匹配 `ObjectType` 类型的目标对象内定义的所有 Joinpoint。

从代理模式来看，代理对象通常跟目标对象的类型是相同的——因为目标对象与它的代理对象实现同一个接口；即使使用 CGLIB，目标对象的代理对象属于目标对象的**子类型**。所以**单独使用 `this` 或者 `target` 指定类型，起到的限定作用其实是差不多的**。

```java
public class TargetFoo implements ProxyInterface {
    ...
}
public interface ProxyInterface {
}
```

| 表达式 | 基于接口的代理 | 基于类的代理 |
|---|---|---|
| `this(ProxyInterface)` / `target(ProxyInterface)` | 效果差不多（代理对象同样实现了该接口） | 效果差不多（代理对象继承了目标对象，自然也继承了其实现的接口） |
| `this(TargetFoo)` / `target(TargetFoo)` | **出现分歧**：`target(TargetFoo)` 可以匹配（目标对象确实是 `TargetFoo` 类型），而 `this(TargetFoo)` **不可以**（代理对象是 `ProxyInterface` 类型，不是 `TargetFoo`） | 语义基本相同（代理对象是 `TargetFoo` 的子类） |

通常 `this` 和 `target` 标志符都是在 Pointcut 表达式中**与其他标志符结合使用**，以进一步加强匹配的限定规则：

```text
execution(void cn.spring21.*.doSomething(*)) && this(TargetFoo)
// 或者
execution(void cn.spring21.*.doSomething(*)) && target(ProxyInterface)
```

也可以把 `this` 和 `target` **结合到一个 Pointcut 定义中**，这样在目标对象和代理对象关注的类型不同时，可以达到严格匹配规则的目的。让 `TargetFoo` 再多实现一个接口（代码清单 10-7）：

```java
public class TargetFoo implements ProxyInterface, ProxyInterface2 {
    ...
}
public interface ProxyInterface {
}
public interface ProxyInterface2 {
}
```

```text
this(ProxyInterface) && target(ProxyInterface2)
```

当为目标对象生成代理对象时，如果声明**只对 `ProxyInterface` 接口进行代理**，那么以上 Pointcut 表达式可以匹配 `TargetFoo`；如果还有其他 `ProxyInterface` 实现类，但它们**没有同时实现 `ProxyInterface2`**，那么这些实现类则不会被匹配。

> [!note] 反向场景：Introduction
> 除了上面这种"代理对象实现的接口比目标对象少"的情况，对于 **Introduction** 来说，**代理对象所实现的接口数量通常比目标对象多**，也同样可以同时使用 `this` 和 `target` 进一步限定匹配规则：
> ```text
> this(IntroductionInterface) && target(TargetObjectType)
> ```
> 因为 Introduction 为目标对象动态添加了新的接口，但**新的接口是添加到目标对象的代理对象上的**，所以这一点上 `this` 和 `target` 可以指定的特性是有差异的。
> 总之：在理解 `this`/`target` 匹配行为的基础上，**应该尽量将 `this` 和 `target` 标志符与其他标志符一起使用**。

**`args`（p207）**

作用是**捕捉拥有指定参数类型、指定参数数量的方法级 Joinpoint，而不管该方法在什么类型中被声明**。

```text
args(cn.spring21.unveilspring.domain.User)
```

那么如下方法签名都将被该 Pointcut 匹配：

```java
public class Foo {
    public boolean login(User user) { ... }
}
public class Bar {
    public boolean isLogin(User user) { ... }
}
```

> [!warning] `args` 与 `execution` 的本质差别：**动态 vs 静态**
> - 使用 `execution` 标志符可以直接明确指定方法参数类型，但它是**静态匹配**。
> - `args` 标志符会**在运行期间动态检查参数类型**。即使方法签名声明为 `public boolean login(Object user);`，只要**传入的是 `User` 类型的实例**，使用 `args` 标志符的 Pointcut 表达式依然可以捕捉到该 Joinpoint；
> - 而类似于 `execution(* *(User))` 这样的 Pointcut 表达式**无法捕捉**以上形式声明的 Joinpoint，因为它是静态的 Pointcut。

**`@within`（p207）**

如果使用 `@within` 指定了某种类型的注解，那么**只要对象标注了该类型的注解**，使用该标志符的 Pointcut 表达式将匹配该对象内部所有 Joinpoint（对 Spring AOP 来说，当然就是对象内部声明的所有方法级 Joinpoint）。

```java
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.METHOD, ElementType.TYPE})
public @interface AnyJoinpointAnnotation {
}
```

```java
@AnyJoinpointAnnotation
public class Foo {
    public void method1() {}
    public void method2() {}
}
```

```text
@within(AnyJoinpointAnnotation)
```

`Foo` 类中的 `method1`、`method2` 等方法将全部被该 Pointcut 表达式所匹配；其他类如果也标注了该注解，也会被一概纳入囊中。

> [!warning] `@within` **只接受注解类型**，并对**被指定注解类型所标注的类**生效。

**`@target`（p208）**

如果**目标对象**拥有 `@target` 标志符所指定的注解类型，那么目标对象内部所有的 Joinpoint 将被匹配（对 Spring AOP 来说就是目标对象中所有的方法级别 Joinpoint）。

```text
@target(AnyJoinpointAnnotation)
```

只要当前的目标对象像上面的 `Foo` 那样标注了 `@AnyJoinpointAnnotation`，则其内部所有方法级别 Joinpoint 将被匹配。

> [!note] 在 Spring AOP 中，`@within` 与 `@target` 没有太大的区别——**只不过 `@within` 属于静态匹配，而 `@target` 则是在运行时动态匹配 Joinpoint**。

**`@args`（p208）**

使用 `@args` 标志符的 Pointcut 表达式会尝试检查当前方法级 Joinpoint 的**方法参数类型**。如果该次传入的参数类型拥有 `@args` 所指定的注解，当前 Joinpoint 将被匹配，否则不会被匹配。

> [!info] 建议复习原书图表：第 209 页 - 图 10-1 @args 标志符的匹配行为示意 —— 第一次方法调用传入 `InterceptableOne` 类型的实例，而该类型没有标注指定注解（`@AnyJoinpointAnnotation`），所以当前方法执行**不会**被匹配；第二次方法调用传入 `InterceptableTwo`，它标注了 `@AnyJoinpointAnnotation`，所以这次方法执行**会**被匹配。

`@args` 会尝试对系统中所有对象的每次方法执行的参数，都进行指定的注解的动态检查。**只要参数类型标注有 `@args` 指定的注解类型，当前方法执行就将匹配**——至于参数类型具体是什么，它并不十分关心。

> [!warning] `@args` 的两个注意点
> 1. `@args` **只接受注解类型声明**。
> 2. 作者尝试在同一个 `@args` 标志符中同时指定两个注解（类似于 `@args(annotationType1, annotationType2)`），但 **Spring AOP 不予理会**。解决办法：**使用逻辑运算符**（如 `&& args(...) && @args(...)`）。

**`@annotation`（p209）**

使用 `@annotation` 标志符的 Pointcut 表达式，会尝试检查系统中所有对象的所有方法级别 Joinpoint。**如果被检测的方法标注有 `@annotation` 标志符所指定的注解类型**，那么当前方法所在的 Joinpoint 将被匹配。

应用场景：假设要对系统中的**事务管理**进行统一管理，除了声明性事务处理之外，也可以通过团队内部规定的使用注解的方式管理事务——开发人员希望对某个方法加事务控制时，只要用相应的注解标注一下即可：

```java
public class MockService {
    @Transactional
    public void service() {
        ...
    }
}
```

之后只要通过以下 Pointcut 表达式，就可以匹配所有这些标注了 `@Transactional` 的方法，然后为其织入事务控制逻辑：

```text
@annotation(org.springframework.transaction.annotation.Transactional)
```

> [!warning] `@annotation` 所接受的注解类型**只应用于方法级别**，即标注了 `@Target({ElementType.METHOD})` 的注解声明。
> 另外：**所有以 `@` 开头的标志符，都只能指定注解类型参数**，而且注解只有 **Java 5 甚至之后才有效**——要用这些，系统必须已升级到 Java 5 或更高版本的 JVM。

**Spring AOP 中 @AspectJ Pointcut 标志符的完整清单与限制**

| 标志符 | 作用 | 备注 |
|---|---|---|
| `execution` | 匹配拥有指定方法签名的 Joinpoint | **使用最多**；静态匹配 |
| `within` | 只接受类型声明，匹配指定类型下所有方法执行 | 静态匹配 |
| `this` | 匹配**代理对象**为指定类型时 | **语义有别于 AspectJ**（AspectJ 中指 caller） |
| `target` | 匹配**目标对象**为指定类型时 | **语义有别于 AspectJ**（AspectJ 中指 callee） |
| `args` | 按参数类型/数量捕捉方法级 Joinpoint | **运行时动态**检查 |
| `@within` | 匹配**被指定注解标注的类**内部所有 Joinpoint | 静态匹配 |
| `@target` | 匹配**目标对象标注了指定注解**的所有 Joinpoint | 运行时动态匹配 |
| `@args` | 匹配**传入参数类型标注了指定注解**的方法执行 | 运行时动态检查；只接受注解类型 |
| `@annotation` | 匹配**方法上标注了指定注解**的 Joinpoint | 只接受 `@Target(METHOD)` 的注解 |

> [!warning] 在 Spring AOP 中只允许使用以上列出的几种标志符（高频考点）
> AspectJ 中同样可以使用的 **`initialization`、`get`、`set`、`handler` 等标志符，在 Spring AOP 中是不支持的**。如果通过 `@Pointcut` 设置了包含这些不支持标志符的 Pointcut 表达式，**Spring AOP 将抛出 `IllegalArgumentException` 而拒绝这种"无礼请求"**。
> 毕竟，Spring AOP 只是借用一下 AspectJ 的 Pointcut 表述语言，而**底层的 Joinpoint 类型匹配却依然是 Spring 最初的承诺**。
> 即使是在 Spring AOP 中可以使用的 AspectJ 标志符，它们的语义跟 AspectJ 中的最初语义也会或多或少有所偏差。**与其说 Spring AOP 现在可以使用 AspectJ 的 Pointcut 表述语言，不如说 Spring AOP 借用了 AspectJ 的 Pointcut 表述语言的"外衣"，而实际上底层的语义和最终匹配却还是沿用 Spring AOP 最初的机制。**
> 另外，将来 Spring AOP 还可以在原来表达式的基础上增加新的标志符，如 **`bean`**（Spring 2.5 中已提供正式支持）——而这种 `bean` 标志符在 AspectJ 的 Pointcut 表述语言中是不存在的。AspectJ 扩展了 Java 语言，现在 Spring AOP 的 Pointcut 表达式则要扩展 AspectJ 的 Pointcut 表达式了。
> 可参照 *The AspectJ Programming Guide* 获得有关 Pointcut 表达式以及相关标志符的详细信息。

##### 3. @AspectJ 形式的 Pointcut 在 Spring AOP 中的真实面目（p210）

实际上，**@AspectJ 形式声明的所有 Pointcut 表达式，在 Spring AOP 内部都会通过解析，转化成具体的 `Pointcut` 对象**。因为 Spring AOP 有自己的 Pointcut 定义结构，所以这些 @AspectJ 形式的 Pointcut 表达式，最终会转化成一个专门面向 AspectJ 的 Pointcut 实现：

**`org.springframework.aop.aspectj.AspectJExpressionPointcut`** 代表 Spring AOP 中面向 AspectJ 的 Pointcut 表达形式。虽然它会使用 AspectJ 的相应支持，**但依然遵循 Spring AOP 的 Pointcut 定义规范**。

> [!info] 建议复习原书图表：第 210 页 - 图 10-2 AspectJ Pointcut 扩展的类图 —— 从 `Pointcut` → `ExpressionPointcut` → `AbstractExpressionPointcut` → `AspectJExpressionPointcut`。定义 `ExpressionPointcut` 和 `AbstractExpressionPointcut` 主要是为了以后的扩展性：如果还有 AspectJ 的 Pointcut 描述语言之外的形式，可以在这两个的基础上进行集成。

转化与匹配流程：

1. `AspectJProxyFactory` 或 `AnnotationAwareAspectJAutoProxyCreator` **反射获取** Aspect 中 `@Pointcut` 定义的 AspectJ 形式的 Pointcut 定义之后，在 Spring AOP 框架内部都会构造一个对应的 **`AspectJExpressionPointcut`** 对象实例，它内部持有通过反射获得的 `@Pointcut` 表达式。
2. `AspectJExpressionPointcut` 属于 Spring AOP 的 Pointcut 定义之一，所以 **Spring AOP 框架内部处理 Pointcut 匹配的逻辑不需要改变**，依然使用原来的匹配机制，即通过 `ClassFilter` 和 `MethodMatcher` 进行具体 Joinpoint 的匹配工作。
3. 不过，`AspectJExpressionPointcut` 在实现 `ClassFilter` 和 `MethodMatcher` 相应方法逻辑的时候，**会委托 AspectJ 类库的相关类来做具体的工作**：
   - 委托 AspectJ 类库中的 **`PointcutParser`** 对它所持有的 AspectJ 形式的 Pointcut 表达式进行解析；
   - 解析完成之后返回一个 **`PointcutExpression`** 对象（依然是 AspectJ 类库中的类）；
   - 之后，匹配与否就直接委托这个 `PointcutExpression` 对象的相关方法进行处理了。

> [!note] `AspectJExpressionPointcut` 也可以脱离 @AspectJ 单独使用
> 它属于面向 AspectJ 的 Pointcut 实现，所以可以像 Spring AOP 中其他各种 Pointcut 实现类那样来使用它。只不过，构造完成后不是为它设置要拦截的方法名或者正则表达式，而是设置 @AspectJ 形式的 Pointcut 表达式：
> ```java
> AspectJExpressionPointcut pointcut = new AspectJExpressionPointcut();
> pointcut.setExpression("execution(* someMethodName(*,..))");
> // 可以使用状态
> ```
> 使用 @AspectJ 形式的 AOP 时没有必要通过编码来使用它（直接在 Aspect 中通过 `@Pointcut` 指定要简洁得多）。**但如果愿意，完全可以在 1.x 版本的 Spring AOP 中使用 `AspectJExpressionPointcut` 类型的 Pointcut 来指定具体的 Pointcut 定义**——并不是说它只有在 @AspectJ 形式的 AOP 中才可以使用。

#### 10.1.3 @AspectJ 形式的 Advice（p211）

@AspectJ 形式的 Advice 定义，实际上就是**使用 `@Aspect` 标注的 Aspect 定义类中的普通方法**。只不过，这些方法需要针对不同的 Advice 类型使用对应的注解进行标注。

| 注解 | 用途 |
|---|---|
| `@Before` | 标注 **Before Advice** 定义所在的方法 |
| `@AfterReturning` | 标注 **After Returning Advice** 定义所在的方法 |
| `@AfterThrowing` | 标注 **After Throwing Advice** 定义所在的方法，也就是在 Spring AOP 中称为 `ThrowsAdvice` 的那种 Advice 类型 |
| `@After` | 标注 **After(finally) Advice** 定义所在的方法。**1.x 版本的 Spring AOP 中没有对应这种类型的 Advice 接口定义或者实现** |
| `@Around` | 标注 **Around Advice** 定义所在的方法，也就是常说的**拦截器**类型的 Advice |
| `@DeclareParents` | 标注 **Introduction** 类型的 Advice，但该注解对应标注对象的**域（Field）**，而不是方法（Method） |

> [!note] 两条通用规则
> 1. 除了 `@DeclareParents` 比较不同之外，其他用于标注不同类型 Advice 的注解，**全部都是方法级别的注解定义，只能用于标注方法定义**。
> 2. 各种 Advice 最终织入到什么位置，是**由相应的 Pointcut 定义决定**的，所以需要为这些用于标注 Advice 的注解指定对应的 Pointcut 定义——**可以直接指定 @AspectJ 形式的 Pointcut 表达式，也可以指定单独声明的 `@Pointcut` 类型定义的 Pointcut Signature**（不包括 `@DeclareParents`，它的使用会单独详述）。

代码清单 10-8：

```java
@Aspect
public class MockAspect {
    @Pointcut("execution(* destroy(*))")
    public void destroy() {}

    @Before("execution(public void *.method1(String))")
    public void setUpResourceFolder() { ... }

    @After("destroy()")
    public void cleanUpResourcesIfNecessary() { ... }
}
```

**1. Before Advice（p212）**

以 @AspectJ 形式声明 Before Advice，只需要在 Aspect 定义类中定义相应的方法，然后使用 **`org.aspectj.lang.annotation.Before`** 标注该方法即可。代码清单 10-9（把之前的 `ResourceSetupBeforeAdvice` 移植到 @AspectJ 形式）：

```java
@Aspect
public class ResourceSetupAspect {
    private Resource resource;

    @Before("execution(boolean *.execute())")
    public void setupResourcesBefore() throws Throwable {
        if (!getResource().exists()) {
            FileUtils.forceMkdir(getResource().getFile());
        }
    }

    public Resource getResource() {
        return resource;
    }
    public void setResource(Resource resource) {
        this.resource = resource;
    }
}
```

> [!note] `org.aspectj.lang.annotation.Before` 的 `value` 成员变量**必须指定**
> 可以直接指定 Pointcut 表达式，也可以指定单独声明的 Pointcut 定义的 Pointcut Signature（代码清单 10-10）：
> ```java
> @Aspect
> public class ResourceSetupAspect {
>     private Resource resource;
>
>     @Pointcut("execution(boolean *.execute())")
>     private void resourceSetupJoinpoints() {}
>
>     @Before("resourceSetupJoinpoints()")
>     public void setupResourcesBefore() throws Throwable {
>         if (!getResource().exists()) {
>             FileUtils.forceMkdir(getResource().getFile());
>         }
>     }
> }
> ```

**在 Advice 定义中访问 Joinpoint 处的方法参数——两种方式**

| 方式 | 做法 | 可取得的信息 |
|---|---|---|
| ① 通过 `org.aspectj.lang.JoinPoint` | 把 Advice 方法的**第一个参数**声明为 `JoinPoint` 类型 | `getArgs()` 取方法参数值；`getThis()` 取当前**代理对象**；`getTarget()` 取当前**目标对象**；`getSignature()` 取当前 Joinpoint 处的**方法签名** |
| ② 通过 `args` 标志符绑定 | 在 Advice 方法上声明需要的参数，然后在 Pointcut 定义中使用 `args` 把这些声明的参数绑定到调用 | 直接拿到强类型的参数值 |

方式 ①：

```java
public void setupResourcesBefore(JoinPoint joinpoint) throws Throwable {
    joinpoint.getArgs();
    // ...
}
```

> [!note] 通常情况下，如果不需要这些信息，`JoinPoint` 的方法参数声明是可以省略的。

方式 ②——当 `args` 标志符**接受的不是具体的对象类型，而是某个参数名称**时，它会将这个参数名称对应的参数值**绑定到对 Advice 方法的调用**：

```java
@Before(value = "execution(boolean *.execute(String,..)) && args(taskName)")
public void setupResourcesBefore(String taskName) throws Throwable {
    // 访问 taskName 参数
}
```

> [!warning] `args` 指定的参数名称**必须与 Advice 定义所在方法的参数名称相同**（这里 `args` 指定的值和 `setupResourcesBefore` 方法的参数名都是 `taskName`）。

如果 Advice 引用的是独立的 Pointcut 定义，使用 `args` 绑定的形式也是大同小异：

```java
@Pointcut("execution(boolean *.execute(String,..)) && args(taskName)")
private void resourceSetupJoinpoints(String taskName) {}

@Before(value = "resourceSetupJoinpoints(taskName)")
public void setupResourcesBefore(String taskName) throws Throwable { ... }
```

也可以**同时使用** `JoinPoint` 与 `args` 参数名称绑定功能：

```java
@Before(value = "execution(boolean *.execute(String,..)) && args(taskName)")
public void setupResourcesBefore(JoinPoint joinpoint, String taskName) throws Throwable {
    // access 'taskName' argument
}
```

> [!warning] `org.aspectj.lang.JoinPoint` **永远处于第一个参数位置**。

> [!note] 两条规则的进一步推广
> 1. 在 @AspectJ 形式的 Advice 声明方式中，**不只 Before Advice 的方法第一个参数可以声明为 `JoinPoint` 类型**——实际上，**除了 Around Advice 和 Introduction 不可以这么用之外，余下的 Advice 类型的方法声明都遵循这个规则**。
> 2. **不只可以使用 `args` 标志符来绑定参数声明到方法**——实际上，Pointcut 标志符中，除了 `execution` 标志符不会直接指定对象类型之外，**其他像 `this`、`target`、`@within`、`@target`、`@annotation`、`@args` 等原本都是指定对象类型的，它们与 `args` 一样**：在这样的场合下，如果它们指定的是**参数名称**，那么所起的作用与 `args` 在参数绑定场合中的作用类似。
> ```java
> @Before(value = "execution(boolean *.execute(String,..)) && args(taskName) && @annotation(txInfo)")
> public void setupResourcesBefore(String taskName, Transactional txInfo) throws Throwable {
>     // 访问 'taskName' 参数
>     // 通过 txInfo 参数访问事务控制相关信息
> }
> ```
> 当目标对象上 Joinpoint 处的方法标注了 `org.springframework.transaction.annotation.Transactional`，可以通过这种方式取得其事务设置的详细信息（**事务管理**）。

**2. After Throwing Advice（p214）**

使用 **`org.aspectj.lang.annotation.AfterThrowing`** 标注 Aspect 定义中的相应方法。把 `ExceptionBarrierThrowsAdvice` 移植到 @AspectJ 形式（代码清单 10-11）：

```java
@Aspect
public class ExceptionBarrierAspect {
    private JavaMailSender mailSender;
    private String[] receiptions;

    @AfterThrowing(pointcut = "execution(boolean *.execute(String,..))",
                   throwing = "e")
    public void afterThrowing(RuntimeException e) {
        final String exceptionMessage = ExceptionUtils.getFullStackTrace(e);
        getMailSender().send(new MimeMessagePreparator() {
            public void prepare(MimeMessage message) throws Exception {
                MimeMessageHelper helper = new MimeMessageHelper(message);
                helper.setSubject("...");
                helper.setTo(getReceiptions());
                helper.setText(exceptionMessage);
            }
        });
    }

    public JavaMailSender getMailSender() { return mailSender; }
    public void setMailSender(JavaMailSender mailSender) { this.mailSender = mailSender; }
    public String[] getReceiptions() { return receiptions; }
    public void setReceiptions(String[] receiptions) { this.receiptions = receiptions; }
}
```

> [!note] `@AfterThrowing` 的独特属性：`throwing`
> 通过它可以限定 Advice 定义方法的**参数名**，并在方法调用的时候**将相应的异常绑定到具体方法参数上**。这里用 `throwing="e"` 把 `RuntimeException` 类型的异常绑定到 `afterThrowing` 方法，从而可以访问具体的异常信息。
> - 如果不需要访问具体异常，就声明没有任何参数的方法，也不用明确指定注解的哪个属性对应哪个值：
>   ```java
>   @AfterThrowing("execution(boolean *.execute(String,..))")
>   public void afterThrowing() {}
>   ```
> - 如果既要访问具体异常信息，还需要访问其他信息，就结合上述两种方式：
>   ```java
>   @AfterThrowing(pointcut = "execution(boolean *.execute(String,..))", throwing = "e")
>   public void afterThrowing(JoinPoint joinpoint, RuntimeException e) { ... }
>   ```
>   是使用 `JoinPoint` 的"一站式服务"，还是使用 `args` 等标志符的"专职服务"，完全看个人喜好。
> - 与 1.x 中的 `ThrowsAdvice` 可以**同时针对不同的异常类型声明不同的方法**进行处理一样，也可以在 Aspect 中针对多个不同的异常类型，声明不同的 After Throwing Advice 的方法定义。

**3. After Returning Advice（p216）**

使用 **`org.aspectj.lang.annotation.AfterReturning`** 标注 Aspect 定义中的相应方法。把之前的 `TaskExecutionAfterReturningAdvice` 移植过来（代码清单 10-12）：

```java
@Aspect
public class TaskExecutionCompletionAspect {
    private SqlMapClientTemplate sqlMapClientTemplate;

    @AfterReturning("execution(boolean *.execute(String,..))")
    public void taskExecutionCompleted(JoinPoint jp) {
        Class clazz = jp.getTarget().getClass();
        getSqlMapClientTemplate().insert("BATCH.insertTaskStatus", clazz.getName());
    }

    public SqlMapClientTemplate getSqlMapClientTemplate() { return sqlMapClientTemplate; }
    public void setSqlMapClientTemplate(SqlMapClientTemplate sqlMapClientTemplate) {
        this.sqlMapClientTemplate = sqlMapClientTemplate;
    }
}
```

> [!note] 访问返回值：通过 `@AfterReturning` 的 **`returning`** 属性将返回值绑定到 Advice 定义所在的方法
> ```java
> @AfterReturning(pointcut = "execution(boolean *.execute(String,..))",
>                 returning = "retValue")
> public void taskExecutionCompleted(JoinPoint jp, boolean retValue) {
>     // 通过 'retValue' 参数访问返回值
> }
> ```

**4. After(Finally) Advice（p216）**

> [!note] 为什么需要它
> 最初 **1.x 版本发布的 Spring AOP 中没有专门针对 After(Finally) Advice 类型的接口定义**，所以通常我们会通过使用 **Around Advice（或者说拦截器）** 来达到与使用 After(Finally) Advice 相同的目的。**2.0 之后，通过 @AspectJ 形式的 AOP 就能够在 Aspect 中直接声明这种类型的 Advice。**

通过 **`org.aspectj.lang.annotation.After`** 对 Aspect 定义的相应方法进行标注。

> [!note] 关键语义
> 对于匹配的 Joinpoint 处的方法执行来说，**不管该方法是正常执行返回，还是执行过程中抛出异常而非正常返回，都会触发其上的 After(Finally) Advice 执行**。所以 **After(Finally) Advice 适合用于释放某些系统资源的场景**（网络连接释放、数据库资源释放等）。

代码清单 10-13（清理临时目录）：

```java
@Aspect
public class SystemCleanerAspect {
    private Resource resource;

    @After("execution(boolean *.execute(String,..))")
    public void cleanUpResourcesIfNecessary() throws Throwable {
        if (getResource().exists()) {
            FileUtils.forceDelete(getResource().getFile());
        }
    }

    public Resource getResource() { return resource; }
    public void setResource(Resource resource) { this.resource = resource; }
}
```

**5. Around Advice（p217）**

使用 **`org.aspectj.lang.annotation.Around`** 标注 Aspect 中 Around Advice 所定义的方法。

> [!warning] Around Advice 的方法定义与其他 Advice 类型不同（高频考点）
> - Before Advice、After Throwing Advice、After Returning Advice 以及 After Advice 的方法定义**第一个参数可以为 `JoinPoint` 类型，而且是可选的**；
> - 而 **Around Advice 的方法定义第一个参数必须是 `org.aspectj.lang.ProceedingJoinPoint` 类型**（`org.aspectj.lang.JoinPoint` 的子类），**而且必须指定**。通常情况下，需要通过 `ProceedingJoinPoint` 的 **`proceed()`** 方法继续调用链的执行。

代码清单 10-14（把 `PerformanceMethodInterceptor` 逻辑移植到 @AspectJ 形式的 Around Advice）：

```java
@Aspect
public class PerformanceTraceAspect {
    private final Log logger = LogFactory.getLog(PerformanceTraceAspect.class);

    @Around("execution(boolean *.execute(String,..))")
    public Object performanceTrace(ProceedingJoinPoint joinpoint) throws Throwable {
        StopWatch watch = new StopWatch();
        try {
            watch.start();
            return joinpoint.proceed();
        }
        finally {
            watch.stop();
            if (logger.isInfoEnabled()) {
                logger.info(watch.toString());
            }
        }
    }
}
```

> [!note] 可以根据情况决定是否调用 `proceed()` 方法，**甚至调用多少次**。

还可以调用**带 `Object[]` 参数的 `proceed()` 方法**——`Object[]` 代表方法参数列表，通常在**修改方法调用参数值**的时候使用（代码清单 10-15）：

```java
@Around("execution(boolean *.execute(String,..)) && args(taskName)")
public Object performanceTrace(ProceedingJoinPoint joinpoint, String taskName) throws Throwable {
    StopWatch watch = new StopWatch();
    try {
        String modifiedTaskName = processTaskName(taskName);
        watch.start();
        return joinpoint.proceed(new Object[]{modifiedTaskName});
    }
    finally {
        watch.stop();
        if (logger.isInfoEnabled()) {
            logger.info(watch.toString());
        }
    }
}
```

> [!warning] 如果有多个参数，应该**按照方法定义的顺序指定**，以便定义的 Around Advice 可以在 Spring AOP 及 AspectJ 之间通用。

**6. Introduction（p218）**

> [!warning] @AspectJ 形式声明的 Introduction 完全不同于之前提过的任何 Advice
> 这回**不是使用注解对 Aspect 中各 Advice 的定义方法进行标注，而是对 Aspect 中的实例变量定义进行标注**。

我们知道，在 Spring 中 Introduction 的实现是**通过将需要添加的新的行为逻辑，以新的接口定义增加到目标对象上**。要以 @AspectJ 形式声明 Introduction，需要在 Aspect 中声明一个**实例变量**，它的类型对应的就是**新增加的接口类型**，然后使用 **`org.aspectj.lang.annotation.DeclareParents`** 对其进行标注；通过 `@DeclareParents` 指定**新接口定义的实现类**以及**将要加诸其上的目标对象**。

以讲解 `ProxyFactoryBean` 部分的 `ITask` 以及 `ICounter` 作为实例对象，将 `ICounter` 的行为逻辑加到 `ITask` 类型的目标实现类上（`ITask` 的实现类是 `MockTask`，`ICounter` 的实现类是 `CounterImpl`）：

```java
@Aspect
public class IntroductionAspect {
    @DeclareParents(
        value = "...MockTask",
        defaultImpl = CounterImpl.class
    )
    public ICounter counter;
}
```

> [!note] 该定义的三个注意点
> 1. **`@DeclareParents` 所归属的域定义类型为 `ICounter`**，也就是将为目标对象新增加的对象类型。
> 2. 通过 `@DeclareParents` 的 **`value`** 属性，可以指定将要应用到的目标对象。现在只指定了单一的目标对象，**还可以通过通配符指定一批目标对象**：
>    ```java
>    @DeclareParents(
>        value = "cn.spring21.unveilspring.service.*",
>        defaultImpl = CounterImpl.class
>    )
>    public ICounter counter;
>    ```
> 3. 通过 `@DeclareParents` 的 **`defaultImpl`** 属性，可以指定新增加的接口定义的实现类（这里 `ICounter` 的实现类为 `CounterImpl`）。

将这个 Aspect 定义注册到 Spring 的 IoC 容器：

```xml
<aop:aspectj-autoproxy proxy-target-class="true">
</aop:aspectj-autoproxy>
<bean id="task" class="...MockTask" scope="prototype">
</bean>
<bean id="counterIntroduction" class="...IntroductionAspect"></bean>
```

并通过编程形式对目标对象进行访问：

```java
ApplicationContext ctx = new ClassPathXmlApplicationContext("...");
Object task1 = ctx.getBean("task");
Object task2 = ctx.getBean("task");
System.out.println(((ICounter) task1).getCounter());
System.out.println(((ICounter) task1).getCounter());
System.out.println(((ICounter) task2).getCounter());
```

会发现，**不同的目标对象现在对应着不同的 `ICounter` 实例**，因为每个方法调用后返回的状态都是各自的。

> [!warning] Introduction 属于 **per-instance 类型的 Advice**，所以**不要忘记目标对象的 scope 通常情况下应该设置为 prototype**。当然，某些情况下可能会特意设置为 singleton 的 scope，也未可知。

#### 10.1.4 @AspectJ 中的 Aspect 更多话题（p220）

简单的 POJO + `@Aspect` 就是一个 @AspectJ 形式的 Aspect。不过，跟 Aspect 有关的几个话题有必要进一步讲一下。

**1. Advice 的执行顺序（p220）**

对于多个 Advice 来说，如果它们引用的 Pointcut 定义恰好匹配同一个 Joinpoint，那么在这同一个 Joinpoint 上，这些 Advice 该按照什么顺序执行？应该从两个角度来看。

**① 当这些 Advice 都声明在同一个 Aspect 内时**

这些 Advice 的执行顺序**由它们在 Aspect 中的声明顺序决定**——**最先声明的 Advice 拥有最高的优先级**。对于 **Before Advice** 来说，拥有最高优先级的最先运行；而对于 **After Returning Advice**，拥有最高优先级的则是**最后运行**。

代码清单 10-16：

```java
@Aspect
public class MultiAdvicesAspect {
    @Pointcut("execution(boolean *.execute(String,..))")
    public void taskExecution() {}

    @Before("taskExecution()")
    public void beforeOne() {
        System.out.println("before One");
    }

    @Before("taskExecution()")
    public void beforeTwo() {
        System.out.println("before Two");
    }

    @AfterReturning("taskExecution()")
    public void afterReturningOne() {
        System.out.println("after returning one");
    }

    @AfterReturning("taskExecution()")
    public void afterReturningTwo() {
        System.out.println("after returning two");
    }
}
```

织入目标对象后的输出：

```text
before One
before Two
task executed.
after returning two
after returning one
```

> [!warning] 尤其注意 After Returning Advice 的输出顺序
> `afterReturningOne()` 先于 `afterReturningTwo()` 声明，**拥有较高的优先级，但因为它属于 After Returning Advice，所以要晚于 `afterReturningTwo()` 执行**。其他类型的 Advice 执行可以按照这个规则依此类推。

**② 当这些 Advice 声明在不同的 Aspect 内时**

这时需要用到 Spring 的 **`org.springframework.core.Ordered`** 接口——**只需要让相应的 Aspect 定义实现 `Ordered` 接口即可，否则 Advice 的执行顺序是不确定的**。

`Ordered` 的语义与 9.4.3 节所讲述的一样：**`Ordered.getOrder()` 方法返回较小值的 Aspect，其内部所声明的 Advice 拥有较高优先级**；返回值较大的 Aspect，其内部声明的 Advice 则拥有较低的执行优先级。

代码清单 10-17（再声明一个 Aspect，让它的一个 Before Advice 也引用 `MultiAdvicesAspect` 定义的 Pointcut）：

```java
public class AnotherAspect implements Ordered {
    private final Log logger = LogFactory.getLog(PerformanceTraceAspect.class);

    @Before("package.MultiAdvicesAspect.taskExecution()")
    public void doBefore() {
        System.out.println("before in AnotherAspect");
    }

    public int getOrder() {
        return 100;
    }
}
```

同时让 `MultiAdvicesAspect` 也实现 `Ordered` 接口，并先将 `getOrder()` 的返回值定为 **20**，那么当将这两个 Aspect 同时织入同一个目标对象时，输出变为：

```text
before One
before Two
before in AnotherAspect
task executed.
after returning two
after returning one
```

因为 `MultiAdvicesAspect`（order=20）比 `AnotherAspect`（order=100）拥有的执行优先级较高，所以它内部的两个 Before Advice 要比 `AnotherAspect` 内部的 Before Advice 优先执行。

> [!warning] 用 `Ordered` 限定 Aspect 内 Advice 执行顺序时，两种情况必须区分（高频考点）
> 1. **如果用 Spring 的 IoC 容器注册并使用这些 Aspect**，让自动代理机制处理这些横切逻辑到目标对象的织入，那么多个 Aspect 内的 Advice 执行顺序正是如以上所声明的那样（由 `Ordered` 决定）。
> 2. **如果通过编程的方式来使用这些 Aspect，情况就大不一样了**——Aspect 内的 Advice 执行顺序**完全由添加到 `AspectJProxyFactory` 的顺序来决定**，而**不是 `Ordered` 接口所规定的顺序**。如果采用如下代码将 `MultiAdvicesAspect` 和 `AnotherAspect` 织入目标对象的话，`AnotherAspect` 内的 Advice 要比 `MultiAdvicesAspect` 内的 Advice 优先执行：
>    ```java
>    AspectJProxyFactory weaver = new AspectJProxyFactory();
>    weaver.setProxyTargetClass(true);
>    weaver.setTarget(new MockTask());
>    weaver.addAspect(new AnotherAspect());
>    weaver.addAspect(new MultiAdvicesAspect());
>    MockTask task = (MockTask) weaver.getProxy();
>    task.execute(null);
>    ```
>    **如果先通过 `addAspect` 添加 `MultiAdvicesAspect`，后添加 `AnotherAspect`，才会跟使用 `Ordered` 接口并通过自动织入所达到的效果一样。**

**2. Aspect 的实例化模式（p222）**

对于注册到容器的各个 Aspect，它们**默认的实例化模式（Aspect instantiation model）采用的是 `singleton`**——也就是说，在容器中会实例化并持有每个 Aspect 定义的单一实例（行为上恰好与容器的 singleton 型 scope 的行为相吻合）。

除了 singleton 的实例化模式，AspectJ 还支持 `perthis`、`pertarget`、`percflow`、`percflowbelow` 以及 `pertypewithin` 等实例化模式，不过 **Spring 2.0 之后的 AOP 只支持默认的 `singleton`、`perthis` 和 `pertarget` 三种实例化模式**。

要想指定相应 Aspect 的实例化模式，可以通过 `@Aspect` 定义 `perthis` 或者 `pertarget` 语句。如果想让 `MultiAdvicesAspect` 的实例化模式从默认的 singleton 变为 `perthis`，可以如下指定：

```java
@Aspect("perthis(execution(boolean *.execute(String,..)))")
public class MultiAdvicesAspect {
    @Pointcut("execution(boolean *.execute(String,..))")
    public void taskExecution() {}
    ...
}
```

| 实例化模式 | 语义 |
|---|---|
| `singleton`（默认） | 容器中实例化并持有每个 Aspect 定义的单一实例 |
| `perthis(...)` | 在 `perthis` 指定的 Pointcut 定义匹配之后，**为相应的代理对象实例化各自的 Aspect 实例** |
| `pertarget(...)` | **为匹配的单独的目标对象实例化相应 Aspect 实例** |

> [!note] 可以在 `perthis` 或者 `pertarget` 语句中，使用 Pointcut 定义的 **Pointcut Signature** 代替直接的 Pointcut 表达式定义。

> [!warning] 使用 `perthis` / `pertarget` 之后的两个配套要求
> 1. 将这些 Aspect 注册到容器时，**不能为其 bean 定义指定 singleton 的 scope，否则会出现异常**。毕竟，容器先限定了只有一个实例，就不能为每一个代理对象或者目标对象实例化相应实例。
>    ```xml
>    <aop:aspectj-autoproxy proxy-target-class="true">
>    </aop:aspectj-autoproxy>
>    <bean id="task" class="...MockTask" scope="prototype">
>    </bean>
>    <bean id="multiAdvicesAspect" class="...MultiAdvicesAspect" scope="prototype"/>
>    ```
> 2. 为了 `perthis` 和 `pertarget` 能够正常工作，**也应该考虑将相应的目标对象的 scope 设置为 prototype 或者其他自定义 scope 类型**。

### 10.2 基于 Schema 的 AOP（p223）

基于 Schema 的 AOP 是 Spring 2.0 发布之后新增加的一种 AOP 使用方式，可以从如下两个角度看待：

| 视角 | 说明 |
|---|---|
| **配置方式的改变** | Spring 框架从 1.x 版本升级到 2.x 版本之后，提倡的容器配置方式**从基于 DTD 的 XML 转向了基于 Schema 的 XML**，进一步提高了配置方式的灵活性和可扩展性。同时，新的基于 Schema 的配置方式为 Spring 的 AOP 功能**专门提供了独有的命名空间**——原来 1.x 中基于 DTD 的 AOP 配置方式，可以稍微转换一下配置方式就移植到基于 Schema 的 AOP。所以从这一点来说，**基于 Schema 的 AOP 只是配置方式的改变**（当然，这只是从本质上说，还有少许新的 AOP 特性实际上是可用的） |
| **@AspectJ 形式 AOP 的折中** | 要使用 @AspectJ 形式的 AOP，**必须要求使用 Java 5 或者更高版本的 JDK 或 JRE**，因为注解是 Java 5 发布之后才引入的特性。如果我们**不得不使用 Java 5 之前的版本，而又想使用基于 POJO 的 Aspect 声明方式**，这时就可以使用基于 Schema 的 Spring AOP。使用它，我们依然可以用 POJO 声明 Aspect 以及相关的 Advice，**不过不需要注解标注了，直接通过 Schema 的配置文件进行配置就可以**；@AspectJ 形式的 Pointcut 表达式也全都可以配置到基于 Schema 的配置文件中。

要使用基于 Schema 的 AOP，IoC 容器的配置文件应该使用基于 Schema 的 XML，同时在文件头中增加针对 AOP 的命名空间声明（代码清单 10-18）：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:aop="http://www.springframework.org/schema/aop"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans-2.0.xsd
       http://www.springframework.org/schema/aop
       http://www.springframework.org/schema/aop/spring-aop-2.0.xsd">

    <!-- 相关定义 -->
</beans>
```

添加了 `aop` 的命名空间声明之后，就可以使用 aop 命名空间内的各种配置元素了。

#### 10.2.1 基于 Schema 的 AOP 配置概览（p223）

新的基于 Schema 的 AOP 配置方式，针对 Pointcut、Advisor 以及 Aspect 等概念提供了独立的配置元素，**所有这些配置元素都包含在统一的配置元素 `<aop:config>` 中**（代码清单 10-19）：

```xml
<aop:config>
    <!-- aop 相关概念元素 -->
</aop:config>
```

> [!note] `<aop:config>` 只有一个属性 `proxy-target-class`
> 它对应 `ProxyConfig` 中的 `proxyTargetClass` 属性，即通过该属性可以控制是使用**基于接口的代理**还是**基于类的代理**（代码清单 10-20）：
> ```xml
> <aop:config proxy-target-class="false">
>     <!-- 其他 aop 概念元素定义 -->
> </aop:config>
> ```

`<aop:config>` 内部可以有**三个子元素**：`<aop:pointcut>`、`<aop:advisor>` 和 `<aop:aspect>`，**它们三个必须按照顺序进行配置**（代码清单 10-21）：

```xml
<aop:config proxy-target-class="false">
    <aop:pointcut/>
    <aop:advisor/>
    <aop:aspect></aop:aspect>
</aop:config>
```

> [!note] 在这个顺序的基础上，可以根据需要声明**多个并列的相同元素**。另外，还可以在同一个配置文件中配置**多个 `<aop:config>`**（代码清单 10-22）：
> ```xml
> <aop:config proxy-target-class="false">
>     <aop:pointcut/>
>     <aop:advisor/>
>     <aop:aspect></aop:aspect>
> </aop:config>
> <aop:config proxy-target-class="true">
>     <aop:pointcut/>
>     <aop:advisor/>
>     <aop:aspect></aop:aspect>
> </aop:config>
> ```

> [!note] `<aop:config>` 的底层实现
> 对于 `<aop:config>` 来说，**底层基本上是使用 1.x 中的自动代理机制实现的**——相应的自动代理实现类会根据该元素内部对应的 Pointcut、Advisor 以及 Aspect 的子元素取得必要的织入信息，然后为容器内注册的 bean 进行自动代理。所以，如果愿意，**不用 `<aop:config>`，而依然使用明确指定 `AutoProxyCreator` 实现类的方式也是可以的**。

> [!warning] 两种方式最好不要一起使用
> 通常情况下，使用 `<aop:config>` 和直接使用 `AutoProxyCreator` 两种方式**最好不要一起使用**，因为这可能造成一些问题（比如某些 Advice 逻辑没有织入系统）。在 Spring 的参考文档和 Support 论坛上都提到过这个问题。

#### 10.2.2 向基于 Schema 的 AOP 迁移（p225）

**1. 单纯的迁移**

1.x 版本的 Spring AOP 通过 **Advisor** 的概念对横切关注点进行封装：把相应的 Pointcut 定义和 Advice 定义注册到容器之后（通常是在基于 DTD 的 XML 配置文件中），通过声明相应的 Advisor 实现，将这些 Pointcut 以及 Advice 定义装配到一起，最后通过某个 `AutoProxyCreator` 进行最后的织入。

在转向 2.x 版本基于 Schema 的配置方式之后，**这些概念实际上是相同的，唯一需要改变的是具体配置方式的改变**：现在使用 **`<aop:advisor>`** 取代各种具体的 Advisor 实现类的 bean 定义声明，使用 **`<aop:config>`** 取代 `AutoProxyCreator`。

如果把 `PerformanceMethodInterceptor` 通过基于 Schema 的方式进行配置，配置文件看起来将如代码清单 10-23 所示：

```xml
<aop:config>
    <aop:advisor id="performanceAdvisor"
                 pointcut-ref="targetPointcut"
                 advice-ref="performanceInterceptor"
                 order="1"/>
</aop:config>
<bean id="targetPointcut" class="org.springframework.aop.support.JdkRegexpMethodPointcut">
    <property name="pattern" value="..."/>
</bean>
<bean id="performanceInterceptor" class="...PerformanceMethodInterceptor">
</bean>
```

- 对于 `PerformanceMethodInterceptor` 和它对应的 Pointcut 的 bean 定义来说，与之前基于 DTD 的配置方式**没有什么改变**，按照通常的注册方式就可以。当然，对于 Pointcut 的定义来说，可以替换任何我们喜欢用的 Pointcut 实现类。
- 在 `<aop:config>` 中使用 `<aop:advisor>` 配置相应的 Advisor（也就是特定于 Spring AOP 的 Aspect）。`<aop:advisor>` 有如下几个属性可供使用：

| 属性 | 说明 |
|---|---|
| `id` | 指定当前 Advisor 定义的标志 id |
| `pointcut-ref` | 指定当前 Advisor 所对应的 Pointcut 定义，需要指定容器中注册的具体的 Pointcut 对象引用 |
| `advice-ref` | 指定当前 Advisor 对应的 Advice 对象引用 |
| `order` | 指定当前 Advisor 的顺序号（因为基本上所有的 Advisor 实现都实现了 `Ordered` 接口） |

> [!note] 基本上，**`<aop:advisor>` 就是一个个具体的 Advisor 的 bean 定义的对等体**。

**2. 深入挖掘 `<aop:advisor>`（p226）**

对于 `<aop:advisor>` 所使用的 Pointcut 定义来说，除了可以使用 `pointcut-ref` 来指定具体的 1.x 版本中各种 Pointcut 实现类的引用，还有如下两种选择：

**① 使用 `pointcut` 而不是 `pointcut-ref`**

`<aop:advisor>` 还有一个 **`pointcut`** 属性，但它**不对之前的 aop 开放**。通过该属性，**只能指定 AspectJ 形式的 Pointcut 表达式**，所以如果要使用它，**不要忘记将 AspectJ 的类库添加到应用程序的 Classpath 中**（代码清单 10-24）：

```xml
<aop:config>
    <aop:advisor id="performanceAdvisor"
                 pointcut="execution(public void *.doSomething(..))"
                 advice-ref="performanceInterceptor"
                 order="1"/>
</aop:config>
<bean id="performanceInterceptor" class="...PerformanceMethodInterceptor">
</bean>
```

现在直接通过 `pointcut` 属性指定 AspectJ 形式的 Pointcut 表达式就可以，不用为了当前的 Advisor 定义单独声明一个 Pointcut 实现类的 bean 定义引用。

**② 使用 `<aop:pointcut>`（p227）**

`<aop:config>` 内部可以有一个或者多个 `<aop:pointcut>` 声明，这些声明因为是独立定义的，所以可以被 `<aop:advisor>` 甚至 `<aop:aspect>` 所引用。可以依然使用 `<aop:advisor>` 的 `pointcut-ref` 属性指定 Pointcut 定义的引用，不过这次不是指向 1.x 版本中独立声明的 Pointcut 对象引用，而是指向 `<aop:pointcut>`（代码清单 10-25）：

```xml
<aop:config>
    <aop:pointcut id="myPointcut"
                  type="regex"
                  expression="cn.spring21..*.doSomething"/>
    <aop:advisor id="performanceAdvisor"
                 pointcut-ref="myPointcut"
                 advice-ref="performanceInterceptor"
                 order="1"/>
</aop:config>
<bean id="performanceInterceptor" class="...PerformanceMethodInterceptor">
</bean>
```

- 如果指定 `<aop:pointcut>` 的 **`type` 为 `regex`**，那么可以为 `expression` 指定**正则表达式形式**的 Pointcut 描述。
- 如果指定 `type` 为 **`aspectj`**，那么可以为 `expression` 指定 **AspectJ 形式**的 Pointcut 表达式。
- **默认情况下不明确指定 `type`，将按照 AspectJ 形式的 Pointcut 表达式进行解析。**

> [!warning] 原书指出的框架缺陷：`type="regex"` 实际不生效
> 不得不提到的是，**关于 `type` 的语义只是理论上的**：实际上，当指定 `type` 的值为 `regex` 时，框架在处理表达式解析的时候**依然采用的是 AspectJ 形式的解析规则**。作者在 Spring Support 论坛上提到过这个问题，回答是 `AopNamespaceHandler` 可能忽略了这种情况的处理（**JIRA SPR-4180 issue**）。
> **所以，如果这个问题在新的 Spring 版本中没有修正，应该避免使用 `type` 为 `regex` 的形式。**

> [!note] 三种组合的定性（重要）
> - `type="regex"` 的 `<aop:pointcut>` + `<aop:advisor>`，或者 `<aop:advisor>` + 独立的 Pointcut 对象声明 ⇒ **是在以新的配置方式来使用 1.x 版本的 AOP**，没有任何附加；
> - `type="aspectj"` 的 `<aop:pointcut>` + `<aop:advisor>`，或者直接通过 `pointcut` 属性来使用 `<aop:advisor>` ⇒ **是扩展了 1.x 版本的 AOP**，可以让 1.x 版本的 AOP 使用 AspectJ 形式的 Pointcut 表达式。

#### 10.2.3 @AspectJ 到"基于 Schema 的 AOP"迁移（p227）

如果想使用 @AspectJ 形式的 Aspect 和 Advice 声明方式，而又不能使用 Java 5 甚至更高版本的 JVM，或者就是想使用基于 XML 配置文件的 AOP 使用方式，那么基于 Schema 的 AOP 可以满足这方面的要求。

@AspectJ 形式的 AOP 采用相应的注解来标注必要的信息（哪个对象是 Aspect 定义、Aspect 定义中哪个方法对应的是什么类型的 Advice 声明、Pointcut 的定义是什么等）。使用基于 Schema 的 AOP 之后，**Aspect 和 Advice 的定义还是基于 POJO 的，不过那些通过注解表达的信息全部都移到了 XSD 形式的配置文件中**。

**1. 基于 Schema 的 Aspect 声明**

由两部分组成：Aspect 的定义 + Aspect 到容器的配置。

- **Aspect 的定义**：依然使用 POJO 来声明 Aspect，只不过**用不用 `@Aspect` 来标注这个 POJO 已经不再重要**，因为 Aspect 的信息将通过 Schema 配置文件来捕捉。

```java
public class SchemaBasedAspect {
    public void method1() { ... }
    public void method2() { ... }
}
```

- **Aspect 定义到容器的配置**：把 `SchemaBasedAspect` 像通常的 bean 定义那样注册到容器之后，需要使用 `<aop:aspect>` 来引用它：

```xml
<aop:config>
    <aop:aspect id="myAspect" ref="schemaBasedAspect" order="2">
    </aop:aspect>
</aop:config>

<bean id="schemaBasedAspect" class="...SchemaBasedAspect"></bean>
```

> [!note] `<aop:aspect>` 是 `<aop:config>` 的子元素，它有三个属性
> | 属性 | 说明 |
> |---|---|
> | `id` | Aspect 定义在配置文件中的标志 id |
> | `ref` | 通过 ref 指向 Aspect 定义对应的容器内的 bean 定义 |
> | `order` | Aspect 定义对应的顺序号，用于控制 Aspect 内定义的 Advice 在同一个 Joinpoint 的执行顺序 |

**2. 基于 Schema 的 Pointcut 声明（p228）**

基于 Schema 的 Pointcut 声明（使用 `<aop:pointcut>`）可以位于**两个位置**：

| 位置 | 可见范围 |
|---|---|
| 直接声明到 `<aop:config>` 下面 | 可以在其余的 Advisor 定义和 Aspect 定义中**共享引用** |
| `<aop:aspect>` 元素内部 | **只能在其所声明的 `<aop:aspect>` 内部引用**，相当于修饰符为 `private` 的定义 |

不管 `<aop:pointcut>` 声明位于什么位置，它们的**可配置项是相同的**，唯一不同的就是它们可以引用的范围。

```xml
<aop:config>
    <aop:aspect id="myAspect" ref="schemaBasedAspect" order="2">
        <aop:pointcut id="privatePointcut"
                      expression="execution(public void *.doSth())"/>
    </aop:aspect>
</aop:config>
<bean id="schemaBasedAspect" class="...SchemaBasedAspect"></bean>
```

> [!note] 通常情况下，直接通过 `expression` 指定 Pointcut 表达式就可以了。如果使用了 Java 5 或者更高版本，而且以 @AspectJ 形式声明了 Aspect，那么可以在 `expression` 中指定 Pointcut 定义的 **Pointcut Signature**：
> ```xml
> <aop:pointcut id="privatePointcut"
>               expression="cn.spring21.unveilspring.SystemCommonsAspect.servicePointcut()"/>
> ```
> （以上内容假设 `SystemCommonsAspect` 类中以 @AspectJ 形式定义了系统中公用的 Pointcut 定义。）

> [!warning] XML 中不能使用 `&&`
> 因为通常 Pointcut 可以进行逻辑运算，AspectJ 语法中的逻辑运算符是 `&&`、`||` 和 `!`，而**在 XML 中 `&&` 是限制字符**，所以在基于 Schema 的 AOP 中，我们使用 **`and`、`or` 和 `not`** 来代替原始的逻辑运算符。**当框架内部解析这些 Pointcut 表达式时，将会对表达式中的 `and`、`or`、`not` 关键字进行替换。**

**3. 基于 Schema 的 Advice 声明（p229）**

Advice 的声明也分为两部分：Advice 的定义 + Advice 到容器的配置。

对于 Advice 的定义来说很简单，实际上就是 Aspect 定义类中的一个个方法定义，**方法参数按照需要进行声明**。除了 **Around Advice 对应的方法定义第一个参数必须是 `ProceedingJoinPoint` 类型**外，其他类型的 Advice 定义对应的方法声明没有太多说头。

**Before Advice** —— 配置元素是位于 `<aop:aspect>` 内的 `<aop:before>`：

```java
public class SchemaBasedAspect {
    private final Log logger = LogFactory.getLog(SchemaBasedAspect.class);

    public void doBefore(JoinPoint jp) {
        if (logger.isInfoEnabled())
            logger.info("before method [" + jp.getSignature().getName() + "] execution.");
    }
}
```

```xml
<aop:config>
    <aop:aspect id="" ref="schemaBasedAspect" order="2">
        <aop:pointcut id="privatePointcut"
                      expression="execution(public void *.doSth())"/>
        <aop:before pointcut-ref="privatePointcut" method="doBefore"/>
    </aop:aspect>
</aop:config>
<bean id="schemaBasedAspect" class="...SchemaBasedAspect"></bean>
```

> [!note] 通过 `<aop:before>` 的 `pointcut-ref` 指定 Before Advice 所引用的 Pointcut 定义；同样可以使用它的 **`pointcut`** 属性直接指定具体的 Pointcut 表达式。因为 Advice 定义属于 Aspect 内定义的方法，所以配置 Advice 的时候可以通过 **`<aop:before>` 的 `method` 属性**指定具体的 Before Advice 对应的方法名称。

**After Returning Advice** —— 使用 `<aop:aspect>` 内的 `<aop:after-returning>`（代码清单 10-26 给出方法定义）：

```java
public class SchemaBasedAspect {
    private final Log logger = LogFactory.getLog(SchemaBasedAspect.class);

    public void doBefore(JoinPoint jp) {
        if (logger.isInfoEnabled())
            logger.info("before method [" + jp.getSignature().getName() + "] execution.");
    }

    public void doAfterReturning(JoinPoint jp) {
        if (logger.isInfoEnabled())
            logger.info("method [" + jp.getSignature().getName() + "] completed successfully.");
    }
}
```

```xml
<aop:config>
    <aop:aspect id="" ref="schemaBasedAspect" order="2">
        <aop:pointcut id="privatePointcut"
                      expression="execution(public void *.doSth())"/>
        <aop:before pointcut-ref="privatePointcut" method="doBefore"/>
        <aop:after-returning pointcut-ref="privatePointcut" method="doAfterReturning"/>
    </aop:aspect>
</aop:config>
<bean id="schemaBasedAspect" class="...SchemaBasedAspect"></bean>
```

需要访问返回值时，通过 `<aop:after-returning>` 的 **`returning`** 属性指定返回参数名称，并在 After Returning Advice 对应的方法定义的参数列表中增加返回值的声明：

```xml
<aop:after-returning pointcut-ref="privatePointcut" method="doAfterReturning"
                     returning="retValue"/>
```

```java
public void doAfterReturning(JoinPoint jp, Object retValue) {
    if (logger.isInfoEnabled()) {
        logger.info("method [" + jp.getSignature().getName() + "] completed successfully.");
        logger.info("return value: " + retValue);
    }
}
```

> [!warning] 通过 `returning` 指定的值，**需要与方法声明中的参数名称相同**。

**After Throwing Advice（p231）** —— 使用 `<aop:aspect>` 内的 `<aop:after-throwing>`（代码清单 10-27、10-28）：

```java
public class SchemaBasedAspect {
    private final Log logger = LogFactory.getLog(SchemaBasedAspect.class);

    public void doBefore(JoinPoint jp) { ... }
    public void doAfterReturning(JoinPoint jp) { ... }

    public void doAfterThrowing(RuntimeException e) {
        logger.error(ExceptionUtils.getFullStackTrace(e));
    }
}
```

```xml
<aop:config>
    <aop:aspect id="myAspect" ref="schemaBasedAspect" order="2">
        <aop:pointcut id="privatePointcut"
                      expression="execution(public void *.doSth())"/>
        <aop:before pointcut-ref="privatePointcut" method="doBefore"/>
        <aop:after-returning pointcut-ref="privatePointcut" method="doAfterReturning"/>
        <aop:after-throwing pointcut-ref="privatePointcut"
                            method="doAfterThrowing" throwing="e"/>
    </aop:aspect>
</aop:config>
<bean id="schemaBasedAspect" class="...SchemaBasedAspect"></bean>
```

> [!warning] 同样要注意的是，**`throwing` 指定的值要与方法定义的参数名称相同**。

**After (Finally) Advice（p232）** —— 使用 `<aop:aspect>` 中的 `<aop:after>`（代码清单 10-29、10-30）：

```java
public class SchemaBasedAspect {
    private final Log logger = LogFactory.getLog(SchemaBasedAspect.class);

    public void doBefore(JoinPoint jp) { ... }
    public void doAfterReturning(JoinPoint jp) { ... }
    public void doAfterThrowing(RuntimeException e) {
        logger.error(ExceptionUtils.getFullStackTrace(e));
    }

    public void doAfter() {
        logger.warn("release system resources, etc.");
    }
}
```

```xml
<aop:config>
    <aop:aspect id="Aspect" ref="schemaBasedAspect" order="2">
        <aop:pointcut id="privatePointcut"
                      expression="execution(public void *.doSth())"/>
        <aop:before pointcut-ref="privatePointcut" method="doBefore"/>
        <aop:after-returning pointcut-ref="privatePointcut" method="doAfterReturning"/>
        <aop:after-throwing pointcut-ref="privatePointcut" method="doAfterThrowing" throwing="e"/>
        <aop:after pointcut-ref="privatePointcut" method="doAfter"/>
    </aop:aspect>
</aop:config>
<bean id="schemaBasedAspect" class="...SchemaBasedAspect"></bean>
```

**Around Advice（p232）** —— 使用 `<aop:aspect>` 内的 `<aop:around>`（代码清单 10-31、10-32）：

```java
public class SchemaBasedAspect {
    private final Log logger = LogFactory.getLog(SchemaBasedAspect.class);

    public void doBefore(JoinPoint jp) { ... }
    public void doAfterReturning(JoinPoint jp) { ... }
    public void doAfterThrowing(RuntimeException e) { ... }
    public void doAfter() { ... }

    public Object doProfile(ProceedingJoinPoint pjp) throws Throwable {
        Stopwatch watch = new Stopwatch();
        try {
            watch.start();
            return pjp.proceed();
        }
        finally {
            watch.stop();
            if (logger.isInfoEnabled()) {
                logger.info(watch);
            }
        }
    }
}
```

```xml
<aop:config>
    <aop:aspect id="myAspect" ref="schemaBasedAspect" order="2">
        <aop:pointcut id="privatePointcut"
                      expression="execution(public void *.doSth())"/>
        <aop:before pointcut-ref="privatePointcut" method="doBefore"/>
        <aop:after-returning pointcut-ref="privatePointcut" method="doAfterReturning"/>
        <aop:after-throwing pointcut-ref="privatePointcut" method="doAfterThrowing" throwing="e"/>
        <aop:after pointcut-ref="privatePointcut" method="doAfter"/>
        <aop:around pointcut-ref="privatePointcut" method="doProfile"/>
    </aop:aspect>
</aop:config>
<bean id="schemaBasedAspect" class="...SchemaBasedAspect"></bean>
```

> [!warning] Around Advice 的方法定义唯一区别：**第一个参数必须是 `org.aspectj.lang.ProceedingJoinPoint` 类型，而且是必须指定的**——不像其他几个 Advice 对应的方法定义，第一个参数类型为 `org.aspectj.lang.JoinPoint` 而且可以根据需要决定是否声明。
> 实际上，Around Advice 对应的方法定义与 @AspectJ 形式的一样，唯一的不同就是后者使用 `@Around` 标注相关信息，而前者将这些信息移到了 XML 配置文件中。

> [!note] 基于 Schema 的六种 Advice 配置元素速查
> | Advice 类型 | 配置元素 | 绑定属性 |
> |---|---|---|
> | Before | `<aop:before>` | `method` |
> | After Returning | `<aop:after-returning>` | `method` + `returning` |
> | After Throwing | `<aop:after-throwing>` | `method` + `throwing` |
> | After(Finally) | `<aop:after>` | `method` |
> | Around | `<aop:around>` | `method` |
> | Introduction | `<aop:declare-parents>` | `types-matching` + `implement-interface` + `default-impl` |
>
> 每个元素都可以用 `pointcut-ref` 引用 Pointcut，或用 `pointcut` 直接写 AspectJ 表达式。

**Introduction（p234）**

在原来 @AspectJ 形式的 AOP 中，我们通过在 Aspect 中为目标对象声明新增加的接口类型的实例变量，然后在这个变量基础上标注注解的方式来声明 Introduction。现在转向基于 Schema 的 AOP 之后，**我们不用在 Aspect 中定义任何东西，现在所有的信息全部通过 Schema 形式的配置文件进行配置**。唯一要做的，就是根据 Introduction 的需要，实现新的接口以及该接口的实现类，然后通过基于 Schema 的配置文件将其注册到容器就可以了。

如果要为目标对象增加计数功能，那么在定义了 `ICounter` 接口和它的实现类 `CounterImpl` 之后，可以通过 XSD 形式的配置文件对 Introduction 的定义进行配置（代码清单 10-33）：

```xml
<aop:aspect id="myAspect" ref="genericSchemaBasedAspect" order="2">
    <aop:pointcut id="privatePointcut"
                  expression="execution(public void *.doSth())"/>
    <aop:before pointcut-ref="privatePointcut" method="doBefore"/>
    <aop:after-returning pointcut-ref="privatePointcut" method="doAfterReturning"
                         returning="retValue"/>
    <aop:after-throwing pointcut-ref="privatePointcut" method="doAfterThrowing" throwing="e"/>
    <aop:after pointcut-ref="privatePointcut" method="doAfter"/>
    <aop:around pointcut-ref="privatePointcut" method="doProfile"/>
    <aop:declare-parents types-matching="cn.spring21.unveilspring.target.*"
                         implement-interface="cn.spring21.unveilspring.Introduction.ICounter"
                         default-impl="cn.spring21.unveilspring.Introduction.CounterImpl"/>
</aop:aspect>
```

> [!note] `<aop:declare-parents>` 的三个属性
> | 属性 | 说明 |
> |---|---|
> | `types-matching` | 用于对哪些目标对象进行 Introduction 逻辑的织入 |
> | `implement-interface` | 新增加的 Introduction 行为的接口定义类型 |
> | `default-impl` | 新增加的 Introduction 行为的接口定义的默认实现类 |
>
> 在将该配置加入容器的基于 Schema 的配置文件之后，所有 `cn.spring21.unveilspring.target` 包下的目标对象将被添加 `ICounter` 接口定义的行为。

**4. 其他需要关注的地方（p235）**

- **Advice 的参数化**：与 @AspectJ 形式的 AOP 一样，在基于 Schema 的 AOP 中，Aspect 内声明的各个 Advice 对应的方法定义，可以接受指定类型的参数声明，**只要按照规定的顺序声明参数即可**。在各个 Advice 对应的 Pointcut 定义中通过 `args`、`@annotation` 等标志符指定了要绑定的参数名称之后，就可以在相应的 Advice 方法上声明对应的参数。当 Advice 逻辑被调用时，这些参数的参数值将被绑定到方法调用。
  如果要明确这些参数名称，也可以通过各个 Advice 对应的 Schema 配置元素的 **`arg-names`** 属性明确指定。**不过通常情况下，只要按照顺序定义 Pointcut 和 Advice 方法的参数声明，就可以省去 `arg-names` 的使用。**
- **Advice 的执行顺序**：当多个 Advice 需要在同一个 Joinpoint 处执行时，执行顺序与之前在 @AspectJ 形式的 AOP 部分提及的内容相同——**同一个 Aspect 内声明的多个 Advice，优先级由它们的声明顺序决定，最先声明的 Advice 拥有较高的优先级；位于多个不同 Aspect 内的 Advice，它们的执行顺序由 Aspect 的顺序决定，具体语义以 `Ordered` 接口定义为准**。在基于 Schema 的 AOP 中，要指定 Aspect 的顺序号，可以通过 `<aop:aspect>` 的 **`order`** 属性进行：
  ```xml
  <aop:aspect id="..." ref="..." order="100">
  </aop:aspect>
  ```
- **Aspect 的实例化模式**：@AspectJ 形式的 AOP 除了支持默认的 `singleton` 模式的实例化，还支持 `perthis` 和 `pertarget` 实例化模式。不过，**对于基于 Schema 的 AOP 来说，它的 Aspect 只支持 `singleton` 实例化模式**。

#### 10.3 小结（p235）

到目前为止，我们接触了如下**三种 Spring AOP 的使用方式**：

| 方式 | 特点 |
|---|---|
| **Spring AOP 1.x 版本**发布的**基于接口定义的 Advice 声明方式** | 各种类型的 Advice 定义**需要实现特定的接口**，Advice 的管理可以通过 IoC 容器或者直接编程来进行。该方式从 Spring AOP 发布以来一直工作得很好，我们将其称为**第一代 Spring AOP** |
| **@AspectJ 形式的 AOP**（Spring 2.0 之后新增） | 只需要**以 POJO 的形式**声明相应的 Aspect 和 Advice，然后通过相应的注解标注一下即可。好处是：**各种信息的管理统一到了一个位置**；由于 IDE 的重构支持，AOP 实现的管理更加方便高效；**只需要使用注解标注 POJO 中的 Advice 定义方法即可，而不用实现规定的接口来实现各种 Advice 类型** |
| **基于 Schema 的 AOP**（Spring 2.0 之后新增） | 融合了第一代 Spring AOP 和 @AspectJ 形式的 AOP 优点，**不但完全支持第一代 Spring AOP 的配置需求**，而且在 @AspectJ 形式的 AOP 的基础之上进行了改装：依然可以通过 POJO 声明 Aspect 和 Advice 定义，不过通过相应注解表达的各种信息，**转移到了 XSD 形式的容器配置文件中** |

> [!tip] 作者的选择与理由
> 如何在三种方式之间进行选择，应该依照**当前应用环境、各种工具支持、整体团队对各种方式的熟悉程度**等不同情况来权衡利弊。如果先抛开其他限制，作者会选择 **@AspectJ 形式的 AOP**，理由如下：
> 1. Aspect 和 Advice 的声明**完全基于最普通的 POJO**。
> 2. 使用**注解作为配置信息的载体**，在当前 IDE 良好支持的大好前景下，**重构不再是问题**。
> 3. **AOP 概念实体的声明和相关配置全部集中于一处管理**——当你为了修改一点儿功能而要在多个文件之间"徜徉"的时候，就会发现将所有信息统一于一处管理的好处。
> 4. **强类型的方法参数声明**，再也不用直接操作 `Object`，从而避免了信息的查找、对象的强制类型转换等琐事。
> 5. 通过 Aspect 将**公用的 Pointcut 定义模块化管理**。

> [!note] 但现实约束往往由不得一厢情愿
> 要使用 @AspectJ 形式的 AOP，首先一点就是应用程序需要**运行于 Java 5 以及更高版本的 Java 虚拟机之上**，而现在许多应用程序还依赖于 1.4.2 甚至更低版本的 JDK 或 JRE。这时可以选择**基于 Schema 的 AOP**——它允许我们使用 POJO 来声明相应的 Aspect 和 Advice 定义，但是不要求使用 Java 5 以上版本的 Java 虚拟机。除了一些细小的功能限制外，基于 Schema 的 AOP 可以算是继承了 @AspectJ 形式的 AOP 的大部分优点。
> **如果能够升级到 Spring 2.x 版本，但是却无法使用 Java 5，那么基于 Schema 的 AOP 将是最佳选择。** 它将 AOP 实体的实现和相应配置划分到两个不同的位置，在各种部件的管理上可能不是很方便，也无法获得重构的好处——不过随着 IDE 对 XML 的支持越来越好，这些问题最终将得到解决（使用 Eclipse 3.x 编辑 Spring 的配置文件时，已经可以在 Java 文件和 XML 之间跳转了）。

> [!warning] 第一代 Spring AOP 并没有退出历史舞台（重要结论）
> 随着 2.x 版本的 Spring AOP 发布，第一代 Spring AOP 好像可以退出历史舞台了，但实际上**它依然扮演着重要的角色**。不要忘了，在 2.x 版本的 AOP 中，**不论是对 AspectJ 集成还是基于 Schema 的 AOP 的实现，最终的底层实现还是基于第一代 Spring AOP 的各种理念和实体**。
> 虽然第一代 Spring AOP 不像 2.x 之后能够直接通过 POJO 声明 Aspect 和 Advice，但是它的 Advice 实现依然拥有很强的表现力。**在功能的实现方面，三种方式实际上是等效的。**
> 既然 2.0 发布后配置文件已经从 DTD 转向提倡的 XSD 形式，对于"第一代 Spring AOP"的配置也不妨转向"基于 Schema 的 AOP"的配置，即所谓**"新瓶装旧酒"**。

> [!info] 补充
> Spring 参考文档中有一部分内容专门介绍如何将 AspectJ 集成到 Spring 应用程序中。因为已经完全偏重于 AspectJ 和集成的话题，原书不做介绍。如果应用程序使用了 AspectJ，同时还要使用 Spring，那么在集成这两者的时候，可以参照 Spring 参考文档的这部分内容。
> 下一章关注使用 AOP 的一些最佳实践。

> [!question] 第 10 章自测清单
> 1. Spring 2.0 之后的两条新主线是什么？为什么说 Spring AOP 只是"借来 AspectJ 的皮大衣"？
> 2. 用 POJO 声明一个 @AspectJ 形式的 Aspect 需要哪几类注解？`@Around` 方法第一个参数的类型与约束是什么？
> 3. @AspectJ 形式的 Pointcut 声明由哪两部分组成？Pointcut Signature 方法定义的唯一限制是什么？`public` 与 `private` 的差别？
> 4. `execution` 表达式的必填部分是什么？`*` 与 `..` 各能用在哪些位置？
> 5. Spring AOP 中 `this` 与 `target` 的语义与 AspectJ 有何不同？为什么单独用它们时效果差不多、用具体类型时又出现分歧？
> 6. `args` 与 `execution` 在参数匹配上的核心差别（动态 vs 静态）是什么？
> 7. `@within` / `@target` / `@args` / `@annotation` 各自匹配的对象是什么？哪些是静态匹配、哪些是运行时动态匹配？
> 8. Spring AOP 不支持哪些 AspectJ 标志符？用了会抛什么异常？
> 9. `AspectJExpressionPointcut` 在 Spring AOP 内部的角色是什么？它把解析和匹配委托给了 AspectJ 的哪些类？
> 10. 同一个 Aspect 内多个 Advice 的执行顺序如何决定？不同 Aspect 之间呢？编程方式织入时 `Ordered` 还有效吗？
> 11. Aspect 有哪几种实例化模式？Spring AOP 支持哪三种？用 `perthis`/`pertarget` 时对 bean 的 scope 有何要求？
> 12. `<aop:config>` 下三个子元素的**顺序**是什么？`proxy-target-class` 对应哪个类的哪个属性？
> 13. `<aop:advisor>` 有哪四个属性？`pointcut` 属性与 `pointcut-ref` 的差别？
> 14. 原书指出的 `type="regex"` 缺陷是什么（JIRA 编号）？XML 中为何用 `and`/`or`/`not` 取代 `&&`/`||`/`!`？
> 15. 基于 Schema 的 AOP 中六种 Advice 分别对应哪些配置元素、哪些绑定属性？基于 Schema 的 Aspect 只支持哪种实例化模式？

---

## 第 11 章 AOP 应用案例（p237）

> [!abstract] 本章内容
> 在结束有关 Spring AOP 的话题之前，有必要从最一般的层面上对适合使用 AOP 的场景做一简单的介绍。如果称这些场景为 **AOP 的最佳实践**，其实未尝不可。
> - 异常处理
> - 安全检查
> - 缓存

### 11.1 异常处理（p237）

> [!tip] 你可能已经在用 AOP 做异常处理，只是不知道它叫 Fault Barrier
> 作者也是在看到 dev2dev 网站上的一篇文章 *"Effective Java Exception"* 之后，才知道原来这种异常的处理方式还对应这么一个有趣的术语。

#### 11.1.1 Java 异常处理（p237）

> [!info] 建议复习原书图表：第 238 页 - 图 11-1 Java 异常层次体系简图 —— `Throwable` 下分 `Error`/`RuntimeException`（unchecked）与 `Exception` 其余分支（checked），这是理解 Fault Barrier 只处理 unchecked 的前提。

Java 在引入 **Checked Exception** 的基础上为其自身的异常处理添加了少许的新意。Java 中的异常类型分为如下两类：

| 分类 | 范围 | 编译器行为 |
|---|---|---|
| **unchecked exception** | `java.lang.Error` 和 `java.lang.RuntimeException` 及其子类 | 编译器**不会**对这些类型的异常进行编译期检查。因为 `java.lang.Error` 我们通常关心不着，所以**狭义上将 `java.lang.RuntimeException` 及其子类姑且称为 unchecked exception 也是可以的** |
| **checked exception** | `java.lang.Exception` 及其子类，但**除去 `java.lang.RuntimeException` 分支** | 一旦在程序的方法定义中声明了将会抛出 checked exception，调用程序就必须对这些异常进行处理，而且**编译器会在编译期间对这些异常类型进行检查** |

> [!note] 二者的应用场景（原书观点）
> - **unchecked exception** 通常对应系统中的**严重异常情况**，这些情况应用程序一般**无法恢复**——比如数据库挂掉、网线连接中断、服务器崩溃等。所以 unchecked exception 所提供的信息**一般不是为应用程序准备的，而是为人准备的**，确切地说，是为了能够让系统维护人员根据所提供的信息来判定到底哪里出了问题，以便人工干预。
> - **checked exception** 引入 Java 后一直备受争议，但这与概念本身没有任何关系——是否被应用于合适的场合是由人来决定的，而不是概念本身。checked exception 通常用于表明系统中的某些**罕见的非正常状态**。对于一个业务方法来说，使用错误号（ErrorCode）的时代是通过返回之类的数字表明一些非正常状态，现在可以通过**抛出不同类型的 checked exception** 来表明这些非正常状态，并要求调用方对其进行处理，而**编译器对 checked exception 的检查可以进一步加强这种契约关系**。通常 checked exception 是**可恢复的，也是意料之中的**，它所提供的信息是**面向应用程序**的，应用程序可以根据系统逻辑对不同的 checked exception 类型进行有针对性的处理。

在技术文章 *"Effective Java Exception"* 中，作者将 **unchecked exception 对应的情况称之为 Fault**，而将 **checked exception 对应的情况称之为 Contingency**。而 **Fault Barrier 要处理的，就是对应 Fault 的情况，即 unchecked exception**。

#### 11.1.2 Fault Barrier（p238）

- 对于 **checked exception** 来说，不同的类型可以有不同的处理方式，这完全是由系统逻辑来决定的，调用方可以根据不同的类型有针对性地进行处理。
- 反过来，对于 **unchecked exception** 来说，区分不同类型则**没有太多必要**——因为不管应用程序抛出何种类型的 unchecked exception，**最终都是需要人来进行干预**，只要 unchecked exception 能够提供足够的信息，相应人员就可以进行处理，**几乎就是无差别对待**。

> [!note] Fault Barrier 的由来：把散落的相同逻辑归并于一处
> 当系统中多个地方都可能抛出 unchecked exception 的时候，在引入 Fault Barrier 概念之前，我们可能会在**每个调用的最顶层**分别添加异常处理逻辑对其进行处理。而就像前面所说的那样，unchecked exception 实际上可以做的事情很少，**通常就是记录日志、通知相应人员**。所以，**这些相同的逻辑实现可以归并于一处进行处理，而不是让它们散落到系统的各处**。
> 也就是说，对于系统中的 Fault 来说，它实际上就是一种**横切关注点（cross-cutting concern）**。

鉴于此，完全可以实现一个对应 Fault 处理的 Aspect，让其对系统中的所有可能的 Fault 情况进行统一的处理。**这个专职于处理 Fault 的 Aspect，我们就称之为 Fault Barrier。**

> [!tip] 本书已有的实例
> 实际上，从讲解 Spring AOP 的 **Throws Advice** 开始，本书就提供了一个 Fault Barrier 的实现实例。在该实例中，我们通过**电子邮件**的方式将系统中的 Fault 情况（也就是以 unchecked exception 形式给出的信息）转发给相关人员，并记录到日志。当然，如果可能，还可以加入更多的处理，比如分析 unchecked exception 信息、为相关人员提供更加友好的系统信息等。

> [!warning] 概念总有特例
> 任何的概念都会有特例，对于异常来说也是如此——比如 **unchecked exception 也可以被相应的方法声明并被调用方捕获**。不过前面也说了，篇幅有限，无法完全囊括所有内容。

### 11.2 安全检查（p239）

> [!tip] 从 Filter 说起
> 如果你已经使用 Java 开发 Web 应用程序多年，那么一定不会对 `Filter` 感到陌生。`javax.servlet.Filter` 是 **Servlet 规范为我们提供的一种 AOP 支持**，通过它，我们可以为基于 Servlet 的 Web 应用添加相应的**资源访问控制**（当然，还可以做很多其他事情）。
> 不过，**基于 Filter 的 Web 应用的资源访问控制，仅仅是特定领域的安全检查需求**。实际上，通过 AOP，我们可以为**任何类型的应用**添加相应的安全支持。

在介绍 **AOP** 概念的时候就曾经提到过，**安全检查属于系统的一种横切关注点**。按照原先的方法进行系统开发，势必让这些安全检查逻辑散落系统各处，所以对付它的最好办法就是用 AOP。在将系统中可能需要安全检查的点排查清楚之后，我们就可以为这些点织入安全检查的逻辑了。

要为系统中某个点添加安全支持，最简单的办法就是**提供一个拦截器，对所有访问该点的调用进行拦截**。所以，对于基本的安全检查的 Aspect 实现来说，如代码清单 11-1 所示：

```java
@Aspect
public class SecurityAspect {
    @Around("...")
    public Object doCheck(ProceedingJoinPoint pjp) throws Throwable {
        if (isIllegalRequest(pjp)) {
            throw new SecurityCheckingException("necessary information");
        }
        return pjp.proceed();
    }
}
```

> [!note] 不要重新发明轮子
> 既然我们崇尚"不重新发明轮子"，在动手之前，有必要使用 Google 搜索一下是否有现成的，免去人力物力的浪费。
> 实际上，作为基于 Spring 平台的一套安全框架，**Acegi 框架（也就是最新的 Spring Security）** 已经可以说在企业级应用的安全领域声名远扬了。它在 Spring 基础上，提供了完备的**系统认证、授权、访问控制**等安全检查功能。Acegi 框架最初是独立于 Spring 开发的，现在已经**并入 Spring Portfolio，更名为 Spring Security**（可在 `http://www.acegisecurity.org/` 获得有关 Acegi 的更多信息）。

### 11.3 缓存（p240）

**AOP** 应用的另一个主要场景是为系统**透明地添加缓存支持**。缓存可以在很大程度上提升系统的性能，但它**不是业务需求，而是系统需求**。在现有方法论的基础上为系统添加缓存支持，就会因为系统中缓存需求的广泛分布，造成实现上的代码散落。

为了避免需要添加的缓存实现逻辑影响业务逻辑的实现，我们可以让**缓存的实现独立于业务对象的实现之外**，将系统中的缓存需求通过 AOP 的 Aspect 进行封装，只在系统中某个点确切需要缓存支持的情况下，才为其织入。

使用 AOP 为系统添加缓存很简单，如代码清单 11-2 所示：

```java
@Aspect
public class CachingAspect {
    private static Map cache = new LRUMap();

    @Around
    public Object doCache(ProceedingJoinPoint pjp, Object key) throws Throwable {
        if (cache.containsKey(key)) {
            return cache.get(key);
        }
        else {
            Object retValue = pjp.proceed();
            cache.put(key, retValue);
            return retValue;
        }
    }
}
```

> [!warning] 代码示例**没有添加同步逻辑**，在生产环境下实现类似功能的时候需要考虑到这一点。

在没有使用 AOP 之前，要为系统某个地方加入缓存的话，恐怕也是以差不多的逻辑实现的。不过，现在不需要这么做了，原因如下：

- 现在已经有许多现成的 Caching 产品实现，如 **EhCache、JBossCache** 等。
- **Spring Modules** 项目提供了对现有 Caching 产品的集成，这样就可以通过**外部声明的方式**为系统中的 Joinpoint 添加 Caching 支持。

可以从 `https://springmodules.devjava.net/` 获得更多有关 Spring Modules 项目的信息。另外，dev2dev 网站有一篇文章 *"Declarative Caching Services for Spring"* 专门介绍了如何通过 Spring Cache 为应用程序添加声明性的 Caching 支持。

#### 11.4 小结（p240）

本章给出了几种常见的 AOP 应用场景（或最佳实践），以帮助读者扩展 AOP 的应用思路。但实际上，**AOP 的应用场景可以很广，而不只局限于本章罗列的这几种情况**。关于 AOP 的更多应用场景和最佳实践，需要读者在实际开发中自己去挖掘，去探索。

---

## 第 12 章 Spring AOP 之扩展篇（p241）

> [!abstract] 本章内容
> - 有关公开当前调用的代理对象的探讨

### 12.1 有关公开当前调用的代理对象的探讨（p241）

> [!tip] 这个话题应该从**同一个对象内的嵌套方法调用拦截失效**说起。

#### 12.1.1 问题的现象（p241）

假设我们有如代码清单 12-1 所示的目标对象类定义（当然，这样的类定义可以映射到系统中的任何可能的业务对象）：

```java
public class NestableInvocationBO {
    public void method1() {
        method2();
        System.out.println("method1 executed!");
    }

    public void method2() {
        System.out.println("method2 executed!");
    }
}
```

该类定义中需要我们关注的是：**它的某个方法会调用同一对象上定义的其他方法**。这通常是比较常见的——在 `NestableInvocationBO` 类中，`method1` 方法调用了同一对象的 `method2` 方法。

现在要使用 Spring AOP 拦截该类定义的 `method1` 和 `method2` 方法，比如加入一个简单的性能检测逻辑。那么可以定义一个 `PerformanceTraceAspect`（代码清单 12-2）：

```java
@Aspect
public class PerformanceTraceAspect {
    private final Log logger = LogFactory.getLog(PerformanceTraceAspect.class);

    @Pointcut("execution(public void *.method1())")
    public void method1() {}

    @Pointcut("execution(public void *.method2())")
    public void method2() {}

    @Pointcut("method1() || method2()")
    public void compositePointcut() {}

    @Around("compositePointcut()")
    public Object performanceTrace(ProceedingJoinPoint joinpoint) throws Throwable {
        StopWatch watch = new StopWatch();
        try {
            watch.start();
            return joinpoint.proceed();
        }
        finally {
            watch.stop();
            if (logger.isInfoEnabled()) {
                logger.info("PT in method[" +
                            joinpoint.getSignature().getName() +
                            "] >>> " + watch.toString());
            }
        }
    }
}
```

Around Advice 定义会拦截 `compositePointcut()` 所指定的 Joinpoint，即 `method1` 或者 `method2` 的执行。

如果将 `PerformanceTraceAspect` 中定义的横切逻辑织入 `NestableInvocationBO`，然后运行如下代码并查看结果：

```java
AspectJProxyFactory weaver = new AspectJProxyFactory(new NestableInvocationBO());
weaver.setProxyTargetClass(true);
weaver.addAspect(PerformanceTraceAspect.class);
Object proxy = weaver.getProxy();
((NestableInvocationBO) proxy).method2();
((NestableInvocationBO) proxy).method1();
```

会得到如下的输出结果：

```text
method2 executed!
701 [main] INFO  ...PerformanceTraceAspect - PT in method[method2] >>> 0:00:00.000
method2 executed!
701 [main] INFO  ...PerformanceTraceAspect - PT in method[method1] >>> 0:00:00.000
```

> [!question] 发现问题没有？
> 当我们**从外部直接调用** `NestableInvocationBO` 对象的 `method2` 的时候，因为该方法签名匹配 `PerformanceTraceAspect` 中 Around Advice 所对应的 Pointcut 定义，所以 Around Advice 逻辑得以执行，也就是说 `PerformanceTraceAspect` **拦截 `method2` 的执行成功了**。
> 但是，当调用 `method1` 的时候，却**只有 `method1` 方法的执行拦截成功，而 `method1` 方法内部的 `method2` 方法执行却没有被拦截**——因为输出日志中只有 `PT in method[method1]` 的信息。

#### 12.1.2 原因的分析（p242）

这种结果的出现，**归根结底是由 Spring AOP 的实现机制造成的**。我们知道，Spring AOP 采用**代理模式**实现 AOP，具体的横切逻辑会被添加到动态生成的代理对象中，只要调用的是目标对象的代理对象上的方法，通常就可以保证目标对象上的方法执行可以被拦截。就像 `NestableInvocationBO` 的 `method2` 方法执行一样，当我们调用代理对象上的 `method2` 的时候，目标对象的 `method2` 就会被成功拦截。

不过，代理模式的实现机制在处理方法调用的时序方面，会给使用这种机制实现的 AOP 产品造成一个小小的"缺憾"。我们来看一般的代理对象方法与目标对象方法的调用时序：

```java
proxy.method2() {
    记录方法调用开始时间；
    target.method2();
    记录方法调用结束时间；
    计算消耗的时间并记录到日志；
}
```

> [!note] 关键：**在代理对象方法中，不管你如何添加横切逻辑，也不管你添加多少横切逻辑，有一点是确定的——你终归需要调用目标对象上的同一方法来执行最初所定义的方法逻辑。**
> - 如果目标对象中原始方法调用**依赖于其他对象**，那没问题——我们可以为目标对象注入所依赖对象的代理，并且可以保证相应 Joinpoint 被拦截并织入横切逻辑。
> - 而一旦目标对象中的原始方法调用**直接调用自身方法**的时候（也就是说，它依赖于自身所定义的其他方法），问题就来了。

> [!info] 建议复习原书图表：第 243 页 - 图 12-1 同一对象内部方法嵌套调用示意图 —— 调用从 `ProxyObject.method1()` 进入，经历层层拦截器后转向 `TargetObject.method1()`；此后调用流程全都走在 `TargetObject` 之上，`method1` 调用的是 `TargetObject` 上的 `method2`，而不是 `ProxyObject` 上的 `method2`。**而针对 `method2` 的横切逻辑只织入到了 `ProxyObject` 上的 `method2` 方法中**，所以 `method1` 中所调用的 `method2` 没有能够被成功拦截。这是本章最重要的一张图。

#### 12.1.3 解决方案（p243）

知道了原因，我们就可以"对症下药"了：

> [!note] 解决思路
> 当目标对象依赖于**其他对象**时，我们可以通过为目标对象注入依赖对象的代理对象，来解决相应的拦截问题。那么，当目标对象**依赖于自身**时，我们也可以尝试**将目标对象的代理对象公开给它**，只要让目标对象调用**自身代理对象**上的相应方法，就可以解决内部调用的方法没有被拦截的问题。

Spring AOP 提供了 **`AopContext`** 来公开当前目标对象的代理对象，只要在目标对象中使用 **`AopContext.currentProxy()`** 就可以取得当前目标对象所对应的代理对象。现在，重构目标对象，让它直接调用它的代理对象的相应方法（代码清单 12-3）：

```java
public class NestableInvocationBO {
    public void method1() {
        ((NestableInvocationBO) AopContext.currentProxy()).method2();
        System.out.println("method1 executed!");
    }

    public void method2() {
        System.out.println("method2 executed!");
    }
}
```

> [!warning] 要使 `AopContext.currentProxy()` 生效，必须在生成代理对象前把 `ProxyConfig`（或其相应子类）的 **`exposeProxy`** 属性设置为 `true`（这正是 9.5.2 节 `ProxyConfig` 五个 boolean 属性之一的用武之地）：

```java
AspectJProxyFactory weaver = new AspectJProxyFactory(new NestableInvocationBO());
weaver.setProxyTargetClass(true);
weaver.setExposeProxy(true);
weaver.addAspect(PerformanceTraceAspect.class);
Object proxy = weaver.getProxy();
((NestableInvocationBO) proxy).method2();
((NestableInvocationBO) proxy).method1();
```

现在，我们得到了想要的拦截结果：

```text
method2 executed!
611 [main] INFO  ...PerformanceTraceAspect - PT in method[method2] >>> 0:00:00.000
method2 executed!
611 [main] INFO  ...PerformanceTraceAspect - PT in method[method2] >>> 0:00:00.000
method1 executed!
611 [main] INFO  ...PerformanceTraceAspect - PT in method[method1] >>> 0:00:00.000
```

任何匹配 Pointcut 定义的 `method2` 都得到了成功拦截。

> [!warning] 问题是解决了，但解决的方式不是很雅观
> 因为我们的**目标对象都直接绑定到了 Spring AOP 的具体 API 上**了。所以，我们考虑重构目标对象定义。既然我们知道能够通过 `AopContext.currentProxy()` 取得当前目标对象对应的代理对象，那完全可以在目标对象中**声明对其代理对象的依赖，而由 IoC 容器来帮助我们注入这个代理对象**。
> 注入的方式可以不一而足（原书列举了 4 种）：
> 1. 在目标对象中声明一个实例变量作为其代理对象的引用，然后由**构造方法注入或者 setter 方法注入**将 `AopContext.currentProxy()` 取得的 `Object` 注入给这个声明的实例变量。
> 2. 在目标对象中声明一个 getter 方法，如 `getThis()`，然后通过 Spring 的 IoC 容器的**方法注入或者方法替换**，将这个方法的逻辑替换为 `return AopContext.currentProxy();`。这样，在调用自身方法的时候，直接通过 `getThis().method2();` 就可以了。
> 3. 声明一个 **wrapper 类**，并且让目标对象依赖于这个类。在 Wrapper 类中直接声明一个 `getProxy()` 或者类似的方法，将 `return AopContext.currentProxy();` 类似逻辑添加到这个方法中，目标对象只需要 `getWrapper().getProxy()` 就可以取得相应的代理对象。**Wrapper 类分离了目标对象与 Spring API 的直接耦合**。至于让这个 Wrapper 以 Utility 类出现，还是在目标对象中直接构造，或者依赖注入到目标对象，这就由你来定了。
> 4. 为类似的目标对象声明**统一的接口定义**，然后通过 **`BeanPostProcessor` 处理这些接口实现类**，将实现类的某个"取得当前对象的代理对象"的方法逻辑覆盖掉。这与方法替换所使用的原理一样，只不过可以借助 Spring 的 IoC 容器进行**批量处理**而已。

> [!note] 本质原因与替代方案
> 实际上，**这种情况的出现仅仅是因为 Spring AOP 采用的是代理机制实现**。如果像 AspectJ 那样，直接将横切逻辑织入目标对象，那么**代理对象和目标对象实际上就合为一体了**，调用也不会出现这样的问题。
> 如果你觉得以上处理方式不好接受，那么改用 AspectJ 也无妨。不过，使用中同样会遇到这样或那样的问题，这简直是一定的。作者的建议是：**用自己感觉合适的产品或者做事方式**。

#### 12.2 小结（p245）

在本部分内容结束之前，本章揭示了 Spring AOP 实现机制导致的一个小小的陷阱，并通过分析问题产生的原因给出了解决方案，同时也在某些方面给出了适当的扩展讨论。

应该说，**Spring AOP 作为一个轻量级的 AOP 框架，在简单与强大之间取得了很好的平衡**。合理地使用 Spring AOP，将帮助我们更快更好地完成各种工作。

> [!question] 第 11、12 章自测清单
> 1. 什么叫 **Fault Barrier**？为什么它只处理 unchecked exception 而不处理 checked exception？
> 2. 为什么安全检查是横切关注点？`javax.servlet.Filter` 与 AOP 的关系是什么？现成的轮子叫什么？
> 3. 用 AOP 添加缓存时，Aspect 的基本写法是什么？生产环境还缺什么？
> 4. **同一个对象内的嵌套方法调用为什么拦截失效**？请用调用时序/图 12-1 解释。
> 5. 要让 `AopContext.currentProxy()` 生效，必须设置哪个类的哪个属性？默认值是什么？
> 6. 原书给出了几种"把代理对象公开给目标对象"的解耦方案？分别是什么？

---

# 第四部分 · 使用 Spring 访问数据（p247）

> [!abstract] 本部分主线
> 为了简化 Java 应用程序开发，Spring 的数据访问层主要可以划分为如下三个部分：
> 1. **统一的数据访问异常层次体系（Consistent Exception Hierarchy）** —— Spring 框架将特定的数据访问技术相关的异常（Exception）进行**转译**，然后封装为一套标准的异常层次体系。通过这套标准异常层次体系，不管使用的数据访问技术如何变化，客户端对象只需要捕获并处理这套标准的异常就可以，再也不需要因为所使用的数据访问技术变更或者迁移而对自身代码做任何改动。
> 2. **JDBC（Java DataBase Connectivity，Java 数据库连接）API 的最佳实践** —— JDBC 作为一套数据访问标准是很成功的，它规范了各个数据库厂商之间的数据访问接口，极大地推动了 RDBMS（Relational DataBase Management System，关系数据库管理系统）在 Java 平台上的迅速普及。不过，任何事物都有瑕疵，虽然作为一套标准 JDBC 很成功，但在其 API 的设计和使用上则显不足：
>    - **`SQLException` 没有将自身作为标准的职责履行到底**，各种具体的异常信息全部让各个数据库提供商自行定义，从而导致应用程序需要根据具体的数据库提供商来判定异常中所包含的信息是什么意思。
>    - **JDBC API 较为贴近底层，使用上比较烦琐**。如果不做适当的封装，在使用上很容易造成问题，如数据库连接没有释放，就是最容易看到的情况。
>    Spring 框架针对 JDBC API 使用上的种种问题，提出了相应的改进方案。
> 3. **以统一的方式对各种 ORM 方案的集成** —— 除了使用标准的 JDBC 进行数据的访问，现在使用比较多的就是 **ORM（Object Relational Mapping，对象-关系映射）**，用来屏蔽对象与关系数据库之间结构的非一致性。大部分的 ORM API 在使用上都非常相似，所以 Spring 也以与 JDBC API 的最佳实践同样的方式，集成了现有的各种 ORM 方案，同时，也将这些 ORM 特定的异常纳入了它的统一的异常层次体系。
>
> 总地来说，**Spring 的数据访问层实际上就是以"统一数据访问异常体系"为核心，"JDBC API 的最佳实践"和"统一集成各种 ORM 方案"为两翼，为 Java 平台的数据访问铺就了一条平坦的大道**。
>
> 本部分篇章：第 13 章 统一的数据访问异常层次体系 / 第 14 章 JDBC API 的最佳实践 / 第 15 章 对各种 ORM 的集成 / 第 16 章 Spring 数据访问之扩展篇。

---

## 第 13 章 统一的数据访问异常层次体系（p249）

> [!abstract] 本章内容
> - DAO 模式的背景
> - 梦想照进现实
> - 发现问题，解决问题
> - 不重新发明轮子
>
> 要了解 Spring 为什么要提供统一的数据访问异常层次体系，我们得先从 **DAO 模式**说起。

### 13.1 DAO 模式的背景（p249）

不管是一个逻辑简单的小软件系统，还是一个关系复杂的大软件系统，都可能涉及对相关数据的访问和存储，而这些数据的存储机制和访问方式往往随场景不同而各异。为了统一和简化相关的数据访问操作，**J2EE 核心模式提出了 DAO（Data Access Object，数据访问对象）模式**。使用 DAO 模式，可以**完全分离数据的访问和存储**，很好地**屏蔽了各种数据访问方式的差异性**。不论数据存储在普通的文本文件或者 csv 文件，还是关系数据库（RDBMS）或者 LDAP（Lightweight Directory Access Protocol，轻量级目录访问协议）系统中，使用 DAO 模式访问数据的客户端代码可以完全忽视这种差异，而以统一的接口来访问相应数据。

以访问顾客信息为例。使用 DAO 模式访问顾客数据，首先需要声明一个数据访问对象接口定义：

```java
public interface ICustomerDao {
    Customer findCustomerByPK(String customerId);
    void updateCustomerStatus(Customer customer);
    // ...
}
```

对于客户端代码来说，如通常的服务层代码（代码清单 13-1），只需要声明依赖该数据访问接口即可，所有的数据访问全部通过该接口进行：

```java
public class CustomerService {
    private ICustomerDao customerDao;

    public void disableCustomerCampaign(String customerId) {
        Customer customer = getCustomerDao().findCustomerByPK(customerId);
        customer.setCampainStatus(CampainStatus.DISABLE);
        getCustomerDao().updateCustomerStatus(customer);
    }

    public ICustomerDao getCustomerDao() {
        return customerDao;
    }
    public void setCustomerDao(ICustomerDao customerDao) {
        this.customerDao = customerDao;
    }
}
```

即使以后因为数据存储机制发生变化而导致 DAO 接口的实现类发生变化，客户端代码也不需要做任何的调整（当然，如果设计不当，依然会存在需要调整客户端代码的情况）。

通常情况下，顾客信息存储于关系数据库中，所以相应地我们会提供一个基于 JDBC 的 DAO 接口实现类（代码清单 13-2）：

```java
public class JdbcCustomerDao implements ICustomerDao {
    public Customer findCustomerByPK(String customerId) {
        // TODO Auto-generated method stub
        return null;
    }
    public void updateCustomerStatus(Customer customer) {
        // TODO Auto-generated method stub
    }
}
```

可能随着系统需求的变更，顾客信息需要转移到 LDAP 服务，或者转而使用其他企业位于 LDAP 服务中的顾客信息，又或者别人要使用我们的 `CustomerService`，但他们使用不同的数据存储机制，这时就需要提供一个基于 LDAP 的数据访问对象（代码清单 13-3）：

```java
public class LdapCustomerDao implements ICustomerDao {
    public Customer findCustomerByPK(String customerId) {
        // TODO Auto-generated method stub
        return null;
    }
    public void updateCustomerStatus(Customer customer) {
        // TODO Auto-generated method stub
    }
}
```

> [!note] DAO 模式的价值
> 即使数据访问接口的实现类随着需求而发生变化，客户端代码（这里是 `CustomerService`）也可以完全忽视这种变化，**唯一需要变动的地方可能只是 Factory 对象的几行代码，甚至只是 IoC 容器配置文件中简单的实现类替换而已**。所以，**DAO 模式对屏蔽不同数据访问机制的差异性起到举足轻重的作用**。

### 13.2 梦想照进现实（p251）

为了简化概念的描述，前面针对 DAO 的例子省略了部分细节，比如**接口与实现之间的某种依赖性**。不管是 `JdbcCustomerDao` 还是 `LdapCustomerDao`，都省略了最基本的东西，即**数据访问机制特定的代码**。当引入这些特定于数据访问机制的代码时，问题就产生了——**最明显的莫过于特定于数据访问机制的异常处理**。

当把具体的 JDBC 代码充实到 `JdbcCustomerDao` 时（代码清单 13-4），看看哪里不对头：

```java
public Customer findCustomerByPK(String customerId) {
    Connection con = null;
    try {
        con = getDataSource().getConnection();
        // ...
        Customer cust = ...;
        return cust;
    }
    catch (SQLException e) {
        // 是抛出呢？还是在当前位置处理呢？
    }
    finally {
        releaseConnection(con);
    }
}

private void releaseConnection(Connection con) {
    // TODO Auto-generated method stub
}
```

使用 JDBC 进行数据访问，当其间出现问题的时候，JDBC API 会抛出 **`SQLException`** 来表明问题的发生。而 **`SQLException` 属于 checked exception**，所以我们的 DAO 实现类需要捕获这种异常并进行处理。

那么，该如何处理 DAO 实现类中捕获的 `SQLException` 呢？

- **直接在 DAO 实现类处理掉？** 可是这样的话，客户端代码如何得知在数据访问期间发生了问题？
- 所以，只好**先将 `SQLException` 抛给客户端**，进而 DAO 实现类的相应方法签名也需要修正为抛出 `SQLException`：
  ```java
  public Customer findCustomerByPK(String customerId) throws SQLException {
  }
  ```
  相应地，DAO 接口定义中的相应方法签名也需要做如下修改：
  ```java
  public interface ICustomerDao {
      Customer findCustomerByPK(String customerId) throws SQLException;
      void updateCustomerStatus(Customer customer);
      // ...
  }
  ```

> [!warning] 可是，这样就解决问题了吗？
> **问题 1**：我们的数据访问接口对于客户端来说是通用的，不管数据访问对象因为数据访问机制的不同而如何变更，客户端代码不应该受其牵连。但是，现在因为使用 JDBC 做数据访问需要抛出特定的 `SQLException`，那么客户端代码就需要捕获该异常并做相应的处理——**这是与数据访问对象模式的设计初衷相背离的**。
> **问题 2**：在引入另一种数据访问机制时，问题更是接踵而来。当加入 `LdapCustomerDao` 实现时，`LdapCustomerDao` 需要抛出 **`NamingException`**。如果要保证 `LdapCustomerDao.findCustomerByPK` 方法实现了 `ICustomerDao` 中的方法，那么就需要更改 `ICustomerDao` 的方法签名：
> ```java
> Customer findCustomerByPK(String customerId) throws SQLException, NamingException;
> ```
> 糟糕不是吗？**我们又把统一的访问接口给改了**，相应的客户端代码又要捕捉 `NamingException` 做相应的处理。如果随着不同数据访问对象实现的增多，以及考虑数据访问对象中其他数据访问方法，这种糟糕的情况不得继续下去吗？
> **也就是说，因为数据访问机制的不同，我们的数据访问接口的定义现在变成了空中楼阁，我们无法最终定义并确定这个接口。**

### 13.3 发现问题，解决问题（p252）

问题出现了，我们就应该尝试解决问题，因为我们实在不忍舍弃 DAO 模式所描述的那幅场景。那么如何来避免以上问题呢？

**(1) 将特定异常封装为 unchecked exception 后抛出**

既然直接在 DAO 实现类内部处理 `SQLException` 这条路走不通，而将 `SQLException` 直接抛出又不可行，那么将 `SQLException` 或者其他特定的数据访问异常**进行封装后再抛出**又会如何？如果要这么做，以什么类型的异常进行封装然后再抛出呢？是 checked exception 还是 unchecked exception？

> [!note] 结论：用 **unchecked exception** 封装
> 大部分的、或者说所有的数据访问操作抛出的异常，**对于客户端来说是系统的 Fault，客户端是无法有效处理的**——比如数据库操作失败、无法取得相应资源等。客户端对这些情况最有效的处理方式就是**不做处理**（当然如果必要，捕捉后处理也是可以的，比如捕捉相应异常后重试等）。
> 所以，**将 `SQLException` 以及其他特定于数据访问机制的异常，以 unchecked exception 进行封装然后抛出，是比较合适的**。
> 因为 **unchecked exception 不需要编译器检查**，`ICustomerDao` 的数据访问方法就可恢复其本来面目而实现"大同"：
> ```java
> Customer findCustomerByPK(String customerId);
> ```
> 各个 DAO 实现类内部，只要将 `SQLException` 或者其他特定的数据访问异常，以 unchecked exception 进行封装即可（代码清单 13-5）：
> ```java
> public Customer findCustomerByPK(String customerId) {
>     Connection con = null;
>     try {
>         con = getDataSource().getConnection();
>         // ...
>         Customer cust = ...;
>         return cust;
>     }
>     catch (SQLException e) {
>         throw new RuntimeException(e);
>     }
>     finally {
>         releaseConnection(con);
>     }
> }
> ```
> 现在，**统一数据访问接口定义的问题解决了**。

**(2) 仅有 `RuntimeException` 还不够 —— 需要"异常的分类转译（Exception Translation）"**

以 `RuntimeException` 形式将特定的数据访问异常转换后抛出，虽然解决了统一数据访问接口的问题，但是该方案依然不够周全。以 `SQLException` 为例，**各个数据库提供商通过 `SQLException` 表达具体的错误信息时，所采用的方式是不同的**：

- 有的数据库提供商采用 `SQLException` 的 **`ErrorCode`** 作为具体的错误信息标准；
- 有的数据库提供商则通过 `SQLException` 的 **`SQLState`** 来返回详细的错误信息。

即使将 `SQLException` 封装后抛出给客户端对象，当客户端对象需要了解具体的错误信息时，依然需要根据数据库提供商的不同，采取不同的信息提取方式。**要知道，将这种错误信息的具体处理分散到各个客户端对象中处理是何等的糟糕？我们应该向客户端对象屏蔽这种差异性！**

> [!note] 如何屏蔽这种差异性？答案当然是**异常的分类转译（Exception Translation）**，分两步：
> **a) 不应该将对特定的数据访问异常的错误信息提取工作留给客户端对象，而是应该由 DAO 实现类或者某个工具类以统一的方式进行处理。** 暂且让具体的 DAO 实现类来做这个工作，那么对于 `JdbcCustomerDao` 来说，捕获异常后的处理就如代码清单 13-6 所示（伪代码）：
> ```java
> try {
>     // ...
> }
> catch (SQLException e) {
>     if (isMysqlVendor()) {
>         // 按照 Mysql 数据库的规则分析信息(e)然后抛出
>         throw new RuntimeException(e);
>     }
>     if (isOracleVendor()) {
>         // 按照 Oracle 数据库的规则分析信息(e)然后抛出
>         throw new RuntimeException(e);
>     }
>     // ...
> }
> ```
> **b) 信息是提取出来了，可是，只通过 `RuntimeException` 一个异常类型，还不足以区分不同的错误类型。** 我们需要**将数据访问期间发生的错误进行分类，然后为具体的错误分类分配一个对应的异常类型**。比如：
> - 数据库连接不上、LDAP 服务器连接失败 ⇒ 我们认为它们同属于**获取资源失败** ⇒ 分配 `RuntimeException` 的子类型 **`ResourceFailureException`**；
> - 主键冲突或者其他资源冲突 ⇒ 我们认为它们属于**数据一致性冲突** ⇒ 分配 `RuntimeException` 的另一个子类型 **`DataIntegrityViolationException`**；
> - 其他的分类和异常类型以此类推。
>
> 这样，就有了如代码清单 13-7 所示的异常处理逻辑（细化异常转译类型）：
> ```java
> try {
>     // ...
> }
> catch (SQLException e) {
>     if (isMysqlVendor()) {
>         if (1049 == e.getErrorCode())
>             throw new ResourceFailureException(e);
>         else if (1062 == e.getErrorCode())
>             throw new DataIntegrityViolationException(e);
>         else
>             ...
>     }
>     if (isOracleVendor()) {
>         int[] resourceFailureCodes = {17002, 17447};
>         int[] dataIntegrationViolationCode = {1, 1400, 1722, 2291};
>         if (ArrayUtils.contains(resourceFailureCodes, e.getErrorCode()))
>             throw new ResourceFailureException(e);
>         else if (ArrayUtils.contains(dataIntegrationViolationCode, e.getErrorCode()))
>             throw new DataIntegrityViolationException(e);
>         else
>             ...
>     }
> }
> ```

> [!note] 最终结论
> **不论采用的是什么数据库服务器，也不论采用的是什么数据访问方式**（除了示例所提到的基于 JDBC 的数据访问方式，还有其他的数据访问方式），**只要将它们自身的异常，通过某种方式转译为以上提到的这几种异常类型，对于客户端对象来说，只需要关注这几种类型的异常，就可以知道到底出了什么问题**，甚至系统监控人员也可以直接根据日志信息判断问题之所在。
> 说到底，**在一套语义完整的异常体系定义完成之后，不管数据访问方式如何变换，只要相应的数据访问方式能够将自身的异常转译到这套语义完整的异常体系定义之内，对于客户端对象来说，自身的数据访问异常处理逻辑从此就是岿然不动的**。
> 实际上，我们需要的只是**一套 unchecked exception 类型的、面向数据访问领域的异常层次体系**。

### 13.4 不重新发明轮子（p254）

现在，我们知道了 unchecked exception 类型的、面向数据访问领域的异常层次体系存在的必要性。马上着手设计和实现它？**不，我们已经有了现成的"轮子"啦！那就是 Spring 提供的数据访问异常层次体系。**

Spring 框架中统一的异常层次体系所涉及的大部分异常类型都定义在 **`org.springframework.dao`** 包中，处于这个体系的所有异常类型均以 **`org.springframework.dao.DataAccessException`** 为"统领"，然后根据职能划分为不同的异常子类型。

> [!info] 建议复习原书图表：第 255 页 - 图 13-1 异常层次体系简图 —— `DataAccessException` 之下按职能分出 `CleanupFailureDataAccessException`、`DataAccessResourceFailureException`、`DataSourceLookupFailureException`、`ConcurrencyFailureException`、`InvalidDataAccessApiUsageException`、`InvalidDataAccessResourceUsageException`、`DataRetrievalFailureException`、`PermissionDeniedDataAccessException`、`DataIntegrityViolationException`、`UncategorizedDataAccessException` 等分支。这是整个 Spring 数据访问层的"纲"。

| 异常类型 | 触发场景 |
|---|---|
| **`CleanupFailureDataAccessException`** | **已经成功完成相应的数据访问操作，要对使用的资源进行清理却失败**的时候抛出。比如使用 JDBC 进行数据访问，查询或者更新数据操作完成之后需要关闭相应的数据库连接，如果在**关闭连接的过程中出现 `SQLException`**，那么数据库连接没有被释放，导致资源清理失败 |
| **`DataAccessResourceFailureException`** | 在**无法访问相应的数据资源**的情况下抛出。最常见的场景就是**数据库服务器挂掉**——这时，连接数据库的应用程序可以通过捕获该异常了解到是数据库服务器端出现了问题。对于 JDBC 来说，在数据库服务器挂掉之后会抛出其针对 JDBC 的具体子类型 **`org.springframework.jdbc.CannotGetJdbcConnectionException`** |
| **`DataSourceLookupFailureException`** | 当尝试对 **JNDI**（Java Naming and Directory Interface，Java 命名和目录接口）服务上或者其他位置上的 `DataSource` 进行查找，而**查找失败**的时候可以抛出 |
| **`ConcurrencyFailureException`** | **并发进行数据访问操作失败**的时候抛出。比如无法取得相应的数据库锁，或者**乐观锁更新冲突**等情况 |
| **`InvalidDataAccessApiUsageException`** | 通常该异常的出现**不是因为数据资源出现了问题，而是因为我们以错误的方式使用了特定的数据访问 API**。比如使用 Spring 的 `JdbcTemplate` 的 `getForObject()` 方法进行查询操作，而传入的 SQL 查询却返回多行结果，就会抛出该异常——因为 `getForObject()` 语义上只返回一个结果对象，所以我们应该使用能够返回多行记录的查询方法 |
| **`InvalidDataAccessResourceUsageException`** | 以**错误的方式访问数据资源**时抛出。比如要访问数据库资源却传入了错误的 SQL，或者以其他错误方式访问数据库。各种数据访问方式会根据自身情况抛出其子类以进一步区分详细的错误情况——基于 JDBC 的数据访问会抛出 **`org.springframework.jdbc.BadSqlGrammarException`**（表示访问操作传入了错误格式的 SQL）；基于 Hibernate 的数据访问会抛出 **`HibernateQueryException`**（表示访问操作传入的 HQL 语法有问题）。**`InvalidDataAccessResourceUsageException` 的特定子类由相应的数据访问实现方式提供** |
| **`DataRetrievalFailureException`** | 在**要获取预期的数据却失败**的时候抛出。比如已知某顾客存在，我们要根据该顾客号获取顾客信息却失败了的时候 |
| **`PermissionDeniedDataAccessException`** | 尝试访问某些数据，而**自身却没有相应权限**的情况下抛出。如果某个用户没有被授予相应权限，而尝试进行权限之外的操作的时候，就会导致该异常的发生 |
| **`DataIntegrityViolationException`** | 顾名思义，**数据一致性冲突异常**——在我们尝试更新数据却**违反了数据一致性检查**的情况下抛出。如数据库中已经存在主键为 1 的记录，我们又尝试插入同样主键记录的时候，无疑将触发该异常 |
| **`UncategorizedDataAccessException`** | 出现**其他无法详细分类**的数据访问异常时抛出。该异常定义为 **`abstract`**——如果对于特定的数据访问方式来说，以上的异常类型无法描述当前数据访问方式中特定的异常情况，那么可以通过**扩展 `UncategorizedDataAccessException`** 来进一步细化特定的数据访问异常类型 |

> [!info] 建议复习原书图表：第 255 页 - 图 13-2 ConcurrencyFailureException 相关层次关系图 —— `ConcurrencyFailureException` 下分 `OptimisticLockingFailureException`（对应数据库更新时候出现**乐观锁冲突**的情况）与 `PessimisticLockingFailureException`（自然对应的是**悲观锁冲突**）；后者还可以再细分为 `CannotAcquireLockException` 和 `CannotSerializeTransactionException` 等特定的异常类型。

> [!note] `DataIntegrityViolationException` 的特殊之处：它可以被"捕获并处理"
> 通常，系统中抛出 `DataIntegrityViolationException` 表示系统的哪个部分出现了问题，这时需要相关人员来查找到底哪个地方出现了问题。
> **但也不排除抛出 `DataIntegrityViolationException` 后，可以忽略这种冲突，而将插入操作改为更新操作的情况。** 假设在某个场景中有这样的系统逻辑：当向数据库中插入某条记录出现主键冲突的时候，就改为更新这条记录。要实现这样的逻辑，我们就可以捕获 `DataIntegrityViolationException` 然后进行处理（代码清单 13-8），**而不是像通常的 `DataAccessException` 那样，在程序中不做捕获也不做处理**：
> ```java
> try {
>     // 在当前位置执行数据访问
>     // 因为主键冲突导致插入记录失败
> }
> catch (DataIntegrityViolationException e) {
>     logger.warn("PK Violation With ...");
>     // 执行更新以取代插入操作
> }
> ```

整个的 Spring 异常层次体系骨架结构就是这个样子，在实际运用中可以参考 Spring 的 Javadoc 获取这些异常类型和它们的子类型的更多信息。

#### 13.5 小结（p257）

Spring 提供的统一的数据访问异常层次体系，**在整个 Spring 数据访问层中起到了提纲挈领的作用**。在本章中，我们一起分析了这个数据访问异常层次体系出现的背景以及其演化过程，最后给出了针对它的详细介绍。

在各位已经对 Spring 的数据访问异常层次体系了如指掌之后，接下来我们将一起来了解 Spring 数据访问层的另一个主要特色，即 **JDBC API 最佳实践**（**DataAccessException**）。

---

## 第 14 章 JDBC API 的最佳实践（p258）

> [!abstract] 本章内容
> - 基于 Template 的 JDBC 使用方式
> - 基于操作对象的 JDBC 使用方式
>
> Spring 提供了两种使用 JDBC API 的最佳实践：一种是以 **`JdbcTemplate`** 为核心的**基于 Template 的 JDBC 使用方式**，另一种则是在 `JdbcTemplate` 基础之上构建的**基于操作对象的 JDBC 使用方式**。下面先从基于 Template 的 JDBC 使用方式开始看起。

### 14.1 基于 Template 的 JDBC 使用方式（p258）

基于 Template 的 JDBC 使用方式的最初设想和原型，需要追溯到 **Rod Johnson 在 2003 年出版的《Expert One-on-One J2EE Design and Development》一书**。在该书的 *"Practical Data Access（数据访问实践）"* 一章中，Rod 针对 JDBC 使用中的一些问题提出了一套改进的实践原型，并最终将该原型完善后在 Spring 框架中发布。

#### 14.1.1 JDBC 的尴尬（p258）

JDBC 作为 Java 平台访问关系数据库的标准 API，其成功是有目共睹的——几乎所有 Java 平台的数据访问，都直接地或者间接地使用了 JDBC，它是整个 Java 平台面向关系数据库进行数据访问的基石。

> [!note] 作为一个**标准**，JDBC 无疑是成功的。但要说 JDBC 在实际的**使用过程中**也是受人欢迎的，则不尽然了。
> JDBC 标准主要面向较为底层的数据库操作，所以在设计过程中比较贴近底层以提供尽可能多的功能特色。从这个角度来说，JDBC API 的设计无可厚非。**可是，过于贴近底层的 API 设计，对于开发人员的使用来说就不一定是好事了**：即使执行简单的查询或者更新，开发人员也要按照 API 的规矩写上一大堆雷同的代码。

对于通常的项目开发来说，如果层次划分明确，数据访问逻辑一般在相应的 DAO 中实现。根据功能模块的划分，可能每个开发人员都会分得或多或少的实现相应 DAO 的任务。假设开发人员 A 在分得 DAO 实现任务之后开始开发，他可能开发了如代码清单 14-1 所示的 DAO 实现代码：

```java
public class DAOWithA implements IDAO {
    private final Log logger = LogFactory.getLog(DAOWithA.class);

    public int updateSomething(String sql) {
        int count;
        Connection con = null;
        Statement stmt = null;
        try {
            con = getDataSource().getConnection();
            stmt = con.createStatement();
            count = stmt.executeUpdate(sql);
            stmt.close();
            stmt = null;
        }
        catch (SQLException e) {
            throw new DaoException(e);
        }
        finally {
            if (stmt != null) {
                try {
                    stmt.close();
                }
                catch (SQLException ex) {
                    logger.warn("failed to close statement: " + ex);
                }
            }
            if (con != null) {
                try {
                    con.close();
                }
                catch (SQLException e) {
                    logger.warn("failed to close Connection: " + ex);
                }
            }
        }
        return count;
    }
}
```

而 B 所负责的 DAO 实现中，可能也有类似的更新操作。无疑，B 也要像 A 这样，在他的 DAO 中写下同样的一堆 JDBC 代码，类似的情况可以扩展到 C、D 等开发人员。

> [!warning] 如果每个开发人员都能够严格地按照 JDBC 编程规范进行编码还好，起码能够保证该避免的问题都能够避免掉，虽然每次都是重复基本相同的一堆代码。**但有一个事实是：一个团队中的开发人员是有差别的**——可能有的开发人员有好的编程习惯并按照规范保证 DAO 实现没有问题，但无法保证其他开发人员也能够如此。

很多人都或多或少地见过代码清单 14-2 所示的代码吧？

```java
Connection con = null;
try {
    con = getDataSource().getConnection();
    Statement stmt1 = con.createStatement();
    ResultSet rs1 = stmt1.executeQuery(sql);
    while (rs1.next()) {
        String someValue = rs.getString(1);
        Statement stmt2 = con.createStatement();
        ResultSet rs2 = stmt2.executeQuery(sql2);
        while (rs1.next()) {          // ← 注意这里！
            String innerValue = rs2.getString();
            rs2.close();
            rs2 = null;
            stmt2.close();
            stmt2 = null;
        }
        rs1.close();
        rs1 = null;
        stmt1.close();
        stmt1 = null;
    }
}
catch (SQLException e) {
    throw new DaoException(e);
}
finally {
    if (con != null) {
        try {
            con.close();
        }
        catch (SQLException e) {
            logger.warn("failed to close Connection: " + ex);
        }
    }
}
```

> [!warning] 上面这段代码的两个典型错误
> 1. **遍历 `rs2` 却写成了 `rs1`** —— `while (rs1.next())` 出现在内层循环，本应是 `rs2.next()`。"错误往往出在不经意之间，就跟上面的代码一样，你明明要对 `rs2` 进行遍历，却鬼使神差地写成了 `rs1`——真是一个不小的'惊喜'！"
> 2. 嵌套 `Statement`/`ResultSet` 的清理不完整（JDBC 驱动程序是否支持嵌套的结果集也先放一边不提）。

这其实只是 API 的使用过程中的一处小插曲。当你看到应用程序中那儿十甚至上百的使用 JDBC 实现的各个 DAO 实现类的时候，我可以保证你将能够发现更多的"惊喜"：

- `Statement` 使用完后没关闭，而想着让 `Connection` 关闭的时候一并关闭——这倒是省事儿了，**可是并非所有的驱动程序都有这样的行为**；
- 创建了多个 `ResultSet` 或者 `Statement`，最后却只清理了最外层的，而忽视了里层的；
- 好不容易忙活完 `try` 子句里面的数据访问逻辑，却完全忽视了使用的 **`Connection` 还没有释放**。

> [!note] 除了 API 的使用，JDBC 规范在制定数据访问异常处理的时候也没能够"将革命进行到底"：
> 1. 在最初的 JDBC 规范中，**通过一个 `SQLException` 类型来包括一切数据访问异常情况**。将 `SQLException` 声明为 checked exception 合适与否我们之前已经提过，显然这是一个需要改进的地方（最新版本的 JDBC 规范也就这一点进行了改进）。
> 2. 除此之外，`SQLException` **没有采用将具体的异常情况子类化**以进一步抽象不同的数据访问异常情况，而是采用 **`ErrorCode`** 的方式来区分数据访问过程中所出现的不同异常情况。其实这也没什么，只要能够区分具体错误情况就行——**但是，JDBC 规范却把 `ErrorCode` 的规范制定留给了各个数据库提供商**（当然，可能并非有意，或者有什么难言之隐）。这导致：
>    - 不同提供商提供的数据库对应不同的 `ErrorCode`；
>    - 应用程序在捕获 `SQLException` 之后，**还要先看看当前使用的是什么数据库**，然后再从 `SQLException` 中通过 `getErrorCode()` 取得相应 `ErrorCode`，并与数据库提供商提供的 `ErrorCode` 列表进行对比，最终才能搞清楚到底哪里出了问题。
>    - **如果当初 JDBC 规范能够明确规定"ErrorCode=1 代表数据库连接不上，ErrorCode=2 代表要访问的表不存在……"，现在处理 `SQLException` 的时候也不会如此痛苦了。**

> [!info] 补充
> Java 平台从 1.1 版本开始引入 JDBC，迄今已经经历了几个大的版本变动。**JDBC 标准的制定也吸取了 Spring 框架的 JDBC 抽象层的部分经验**（比如对数据访问异常的层次体系的处理方面），我们可以在最新的 JDBC 规范中看到这些改进后的亮点。

针对 JDBC API 在使用中容易出错、使用烦琐的问题，以及 `SQLException` 对数据访问异常处理能力不足尚待改进等情况，Spring 框架提出了一套针对 JDBC 使用方面的框架类，以改进 JDBC API 使用过程中的种种不便甚至不合理之处，帮助我们进一步提高开发过程中使用 JDBC 进行数据访问的开发效率。

#### 14.1.2 JdbcTemplate 的诞生（p261）

为了解决 JDBC API 在实际使用中的种种尴尬局面，Spring 框架提出了 **`org.springframework.jdbc.core.JdbcTemplate`** 作为数据访问的 **Helper 类**。

> [!note] `JdbcTemplate` 的地位（高频考点）
> **`JdbcTemplate` 是整个 Spring 数据抽象层提供的所有 JDBC API 最佳实践的基础**，框架内其他更加方便的 Helper 类以及更高层次的抽象，**全部构建于 `JdbcTemplate` 之上**。抓住 `JdbcTemplate`，就抓住了 Spring 框架 JDBC API 最佳实践的核心。

概括地说，`JdbcTemplate` 主要关注如下两个事情：

1. **封装所有基于 JDBC 的数据访问代码，以统一的格式和规范来使用 JDBC API**。所有基于 JDBC 的数据访问需求现在全部通过 `JdbcTemplate` 进行，从而**避免了让烦琐易错的基于 JDBC API 的数据访问代码散落于系统各处**。
2. **对 `SQLException` 所提供的异常信息在框架内进行统一转译**，将基于 JDBC 的数据访问异常**纳入 Spring 自身的异常层次体系中**，统一了数据接口的定义，简化了客户端代码对数据访问异常的处理。

> [!warning] 原书脚注补充
> 这里主要是从 `JdbcTemplate` 简化 JDBC 使用的角度来看待它所关注的事情。稍后你将看到，**实际上，为了集成 Spring 的事务抽象框架，`JdbcTemplate` 在实现的时候还需要关注更多事情**。

**1. 模板方法模式简介（p262）**

因为 `JdbcTemplate` 主要是通过**模板方法模式**对基于 JDBC 的数据访问代码进行统一封装，所以在详细了解 `JdbcTemplate` 的实现之前，有必要先简单回顾一下**模板方法模式**。

**模板方法模式（Template Method Pattern）** 主要用于**对算法或者行为逻辑进行封装**，即如果多个类中存在某些相似的算法逻辑或者行为逻辑，可以将这些相似的逻辑提取到模板方法类中实现，然后让相应的子类根据需要实现某些自定义的逻辑。

举个例子：所有汽车，不管是宝马还是夏利，它们的驾驶流程基本是固定的。实际上，除了少数细节不同，大部分的流程是一样的：

1. 点火启动汽车；
2. 踩刹车，挂前进挡位（**手动挡和自动挡这一步存在差异**）；
3. 放下手动制动器（俗称手刹）；
4. 踩油门启动车辆运行。

那么，我们可以声明一个模板方法类，将确定的行为以模板的形式定义，而将不同的行为留给相应的子类实现（代码清单 14-3）：

```java
public abstract class Vehicle {
    public final void drive() {
        startTheEngine();      // 点火启动汽车
        putIntoGear();         // 踩刹车，挂前进挡位
        looseHandBrake();      // 放下手动制动器
        stepOnTheGasAndGo();   // 踩油门启动车辆运行
    }

    protected abstract void putIntoGear();

    private void stepOnTheGasAndGo() {
        // ...
    }
    private void looseHandBrake() {
        // ...
    }
    private void startTheEngine() {
        // ...
    }
}
```

> [!note] `drive()` 方法就是我们声明的**模板方法**，它声明为 **`final`**，也就是说，**方法内的逻辑是不可变更的**。
> 车辆的入档因自动挡车辆和手动挡车辆而有所不同，所以将 **`putIntoGear()`** 声明为抽象方法留给相应的具体子类实现（代码清单 14-4）：

```java
// 自动挡汽车
public class VehicleAT extends Vehicle {
    @Override
    protected void putIntoGear() {
        // 挂前进挡位
    }
}

// 手动挡汽车
public class VehicleMT extends Vehicle {
    @Override
    protected void putIntoGear() {
        // 踩离合器
        // 挂前进挡位
    }
}
```

这样一来，就不需要每个子类中都声明并实现共有的逻辑，而只需要每个子类实现特有的逻辑就行了。

**2. JdbcTemplate 的演化（p263）**

如果我们回头看一下最初的直接使用 JDBC API 进行数据访问的代码，就会发现，不管这些代码是由谁负责的，也不管这些代码所实现的数据访问逻辑如何，**除了小部分的差异之外，所有这些代码几乎都是按照同样的一套流程下来的**：

1. `con = getDataSource().getConnection();` —— **取得数据库连接**。
2. `stmt = con.createStatement();` 或者 `ps = con.prepareStatement("...");` —— 根据 `Connection` 创建相应的 `Statement` 或者 `PreparedStatement`。
3. `stmt.executeUpdate(sql);` 或者 `ps.executeUpdate(...);` —— 根据传入的 SQL 语句或者参数，借助 `Statement` 或者 `PreparedStatement` 进行数据库的更新或者查询。如果是查询操作，那么可以按如下代码对结果集进行遍历，抽取查询后的结果：
   ```java
   ResultSet rs = stmt.executeQuery(sql);
   while (rs.next()) {
       processResultRow(rs);
   }
   ```
4. `stmt.close(); stmt = null;` —— 关闭相应的 `Statement` 或者 `PreparedStatement`。
5. `catch (SQLException e) { ... }` —— 处理相应的数据库访问异常。
6. `finally { con.close(); }` —— 关闭数据库连接以避免连接泄漏导致系统崩溃。

对于多个 DAO 中充斥的几乎相同的 JDBC API 的使用代码，我们也可以**采用模板方法模式**对这些基于 JDBC API 的数据访问代码进行重构，杜绝因个人使用不当所导致的种种问题。我们所要做的，只是将共有的一些行为提取到模板方法类中，而特有的操作（比如每次执行不同的更新，或者每次针对不同的查询结果进行不同的处理等行为）则放入具体子类中。这样，我们就有了一个 `JdbcTemplate` 的雏形（代码清单 14-5）：

```java
public abstract class JdbcTemplate {
    public final Object execute(String sql) {
        Connection con = null;
        Statement stmt = null;
        try {
            con = getConnection();
            stmt = con.createStatement();
            Object retValue = executeWithStatement(stmt, sql);
            return retValue;
        }
        catch (SQLException e) {
            DataAccessException ex = translateSQLException(e);
            throw ex;
        }
        finally {
            closeStatement(stmt);
            releaseConnection(con);
        }
    }

    protected abstract Object executeWithStatement(Statement stmt, String sql);
    // 其他方法定义
}
```

这样处理之后，JDBC 代码的使用得到了规范（进行数据访问的时候，每次使用的 JDBC 代码都几乎相同），异常处理和连接释放等问题也得到了统一的管理。

> [!warning] 只使用模板方法模式还不足以提供方便的数据访问 Helper 类
> 顶着 `abstract` 帽子的 `JdbcTemplate` 作为 Helper 类**不能够独立使用**暂且不说，**让我们每次进行数据访问的时候都要给出一个相应的子类实现，这也实在太不地道了**。
> 所以，Spring 框架在实现 `JdbcTemplate` 的时候，除了使用模板方法模式之外，**还引入了相应的 Callback 接口定义，以避免每次使用该 Helper 类的时候都需要进行子类化**。

引入称为 **`StatementCallback`** 的接口定义之后：

```java
public interface StatementCallback {
    Object doWithStatement(Statement stmt);
}
```

我们的 `JdbcTemplate` 就可以摆脱 `abstract` 的帽子，作为一个真正的 Helper 类而独立存在了（代码清单 14-6）：

```java
public class JdbcTemplate {
    public final Object execute(StatementCallback callback) {
        Connection con = null;
        Statement stmt = null;
        try {
            con = getConnection();
            stmt = con.createStatement();
            Object retValue = callback.doWithStatement(stmt);
            return retValue;
        }
        catch (SQLException e) {
            DataAccessException ex = translateSQLException(e);
            throw ex;
        }
        finally {
            closeStatement(stmt);
            releaseConnection(con);
        }
    }
    // ... 其他方法定义
}
```

要在相应的 DAO 实现类中使用 `JdbcTemplate`，A 只要根据情况提供参数和相应的 `StatementCallback` 就行了：

```java
JdbcTemplate jdbcTemplate = ...;
final String sql = "update...";
StatementCallback callback = new StatementCallback() {
    public Object doWithStatement(Statement stmt) {
        return new Integer(stmt.executeUpdate(sql));
    }
};
jdbcTemplate.execute(callback);
```

现在，**开发人员只需要关心与数据访问逻辑相关的东西，对于 JDBC 底层相关的细节则不用过多地考虑**。最主要的是，令人恼火的**数据库连接没释放**的问题，将再也不会来烦我们了。

> [!note] Callback 接口与模板方法类之间的关系（精辟总结）
> 可以看作是**服务与被服务的关系**：模板方法类想要 Callback 做事，就要**提供相应的资源**（在这里是通过 `doWithStatement` 方法公开 `Statement` 给 Callback）；Callback 使用提供的资源做事，完事之后，**模板方法类来处理公开的资源，Callback 接口不需要关心这些**。
> 另外：**Java 中没有 Ruby 语言类似的 Block 的语法结构，所以我们只好使用匿名内部类来完成同样的功能**。幸运的是，匿名内部类也不算难用。现在对于要不要在 Java 中引入 Closure 语法结构的讨论也在进行中，据说 Java 7 中将会引入对 Closure 的支持，那时或许就可以直接使用 Closure 语法来代替匿名内部类了。

到此为止，我们说的只是 `JdbcTemplate` 实现的中心思想。实际上，`JdbcTemplate` 在实现的细节上要考虑许多的东西，所以，还是来看一下 Spring 中的 `JdbcTemplate` 到底是一个什么样的实现结构吧！

> [!info] 建议复习原书图表：第 265 页 - 图 14-1 JdbcTemplate 继承层次 —— `JdbcOperations`（接口）← `JdbcTemplate`，`JdbcTemplate` 的直接父类是抽象类 `org.springframework.jdbc.support.JdbcAccessor`。

- **`org.springframework.jdbc.core.JdbcOperations`** 接口定义**界定了 `JdbcTemplate` 可以使用的 JDBC 操作集合**，该接口提供的操作声明，**从查询到更新无所不包**（详情可查询该接口定义的 Javadoc 了解其中定义的所有可用的 JDBC 操作）。
- **`JdbcTemplate` 的直接父类是 `org.springframework.jdbc.support.JdbcAccessor`**，这是一个抽象类，主要为子类提供一些公用的属性：

| 属性 | 说明 |
|---|---|
| **`DataSource`** | `javax.sql.DataSource` 是 **JDBC 2.0 之后引入的接口定义**，用来替代基于 `java.sql.DriverManager` 的数据库连接创建方式。`DataSource` 的角色可以看作 **JDBC 的连接工厂（ConnectionFactory）**，具体实现可以引入对数据库连接的**缓冲池**以及**分布式事务**支持。所以，基本上 **`javax.sql.DataSource` 现在应该作为获取数据库资源的统一接口**。**Spring 数据访问层对数据库资源的访问，全部建立在 `javax.sql.DataSource` 标准接口之上**，通过超类 `JdbcAccessor`，`JdbcTemplate` 自然也是以此为基准 |
| **`SQLExceptionTranslator`** | Spring 将对 `SQLException` 转译这一工作**抽象为特定的接口**，也就是 **`org.springframework.jdbc.support.SQLExceptionTranslator`**。通过超类 `JdbcAccessor` 定义的有关设置或者获取 `SQLExceptionTranslator` 的方法，`JdbcTemplate` 可以在处理 `SQLException` 的时候，**委托具体的 `SQLExceptionTranslator` 实现来进行 `SQLException` 的转译** |

这样，在 `JdbcAccessor` 的支持下，`JdbcTemplate` 就开始为了实现 `JdbcOperations` 所规定的目标而努力奋斗了。

**`JdbcTemplate` 中各种模板方法按照"通过相应 Callback 接口所公开的 API 自由度"的大小，可以简单划分为如下 4 组：**

| 分组 | 公开的回调接口 / 句柄 | 说明 |
|---|---|---|
| **面向 `Connection` 的模板方法** | `org.springframework.jdbc.core.ConnectionCallback` 公开 `java.sql.Connection` | 虽然关于 `Connection` 的获取和释放不需要关心，但通过 `ConnectionCallback` 所公开的 **API 使用自由度还是很大**，所以**除非特殊情况（比如集成遗留系统的数据访问），通常情况下应避免直接使用面向 `Connection` 层面的模板方法进行数据访问** |
| **面向 `Statement` 的模板方法** | `org.springframework.jdbc.core.StatementCallback` 公开 `java.sql.Statement` | 主要处理**基于静态的 SQL** 的数据访问请求。该方式**缩小了回调接口内的权限范围，但是提高了 API 使用上的安全性和便捷性** |
| **面向 `PreparedStatement` 的模板方法** | `PreparedStatementCreator` 公开 `Connection` 以允许 `PreparedStatement` 的创建；创建后再公开给 `PreparedStatementCallback` | 对于使用**包含查询参数的 SQL** 请求来说，使用 `PreparedStatement` 可以让我们**免于 SQL 注入的攻击**；而在使用 `PreparedStatement` 之前，需要根据传入的包含参数的 SQL 对其进行创建 |
| **面向 `CallableStatement` 的模板方法** | `CallableStatementCreator` 公开 `Connection` 以创建 `CallableStatement`；之后再通过 `CallableStatementCallback` 公开创建的 `CallableStatement` 操作句柄 | JDBC 支持使用 `CallableStatement` 进行**数据库存储过程**的访问 |

> [!note] 每一组中的模板方法都有一个**核心的方法实现**，其他属于同一组的重载的模板方法，会调用这个核心的方法实现来完成最终的工作。
> 以面向 `Statement` 的模板方法分组为例，使用 `StatementCallback` 回调接口作为方法参数的 `execute()` 方法是这一组模板方法的核心实现（代码清单 14-7，摘自 Spring 框架 `JdbcTemplate` 源码）：

```java
public Object execute(StatementCallback action) throws DataAccessException {
    Assert.notNull(action, "Callback object must not be null");

    Connection con = DataSourceUtils.getConnection(getDataSource());
    Statement stmt = null;
    try {
        Connection conToUse = con;
        if (this.nativeJdbcExtractor != null &&
            this.nativeJdbcExtractor.isNativeConnectionNecessaryForNativeStatements()) {
            conToUse = this.nativeJdbcExtractor.getNativeConnection(con);
        }
        stmt = conToUse.createStatement();
        applyStatementSettings(stmt);
        Statement stmtToUse = stmt;
        if (this.nativeJdbcExtractor != null) {
            stmtToUse = this.nativeJdbcExtractor.getNativeStatement(stmt);
        }
        Object result = action.doInStatement(stmtToUse);
        handleWarnings(stmt.getWarnings());
        return result;
    }
    catch (SQLException ex) {
        // Release Connection early, to avoid potential connection pool deadlock
        // in the case when the exception translator hasn't been initialized yet.
        JdbcUtils.closeStatement(stmt);
        stmt = null;
        DataSourceUtils.releaseConnection(con, getDataSource());
        con = null;
        throw getExceptionTranslator().translate("StatementCallback", getSql(action), ex);
    }
    finally {
        JdbcUtils.closeStatement(stmt);
        DataSourceUtils.releaseConnection(con, getDataSource());
    }
}
```

其他模板方法会根据自身的方法签名，构建相应的 `StatementCallback` 实例以调用 `execute(StatementCallback)` 方法（代码清单 14-8，摘自 `JdbcTemplate` 源码）：

```java
public void execute(final String sql) throws DataAccessException {
    if (logger.isDebugEnabled()) {
        logger.debug("Executing SQL statement [" + sql + "]");
    }
    class ExecuteStatementCallback implements StatementCallback, SqlProvider {
        public Object doInStatement(Statement stmt) throws SQLException {
            stmt.execute(sql);
            return null;
        }
        public String getSql() {
            return sql;
        }
    }
    execute(new ExecuteStatementCallback());
}
```

> [!note] 同一组内的模板方法，可以根据使用的方便性进行增加，只要在实现的时候，将相应条件以对应该组的回调接口进行封装，最终调用当前组的核心模板方法即可。

**3. 使用 `DataSourceUtils` 进行 `Connection` 的管理（p268）**

如果你稍微关注 `JdbcTemplate` 的实现代码，就会发现 `JdbcTemplate` 在取得具体的数据库 `Connection` 的时候，**不是**从相应的 `DataSource` 中通过 `getConnection()` 方法直接取得可用的 `Connection` 对象：

```java
Connection con = dataSource.getConnection();   // ← JdbcTemplate 没这么做
```

而是使用了一个 **`DataSourceUtils` 工具类**从指定的 `DataSource` 中取得相应的 `Connection`：

```java
Connection con = DataSourceUtils.getConnection(getDataSource());
```

> [!note] 这是为什么呢？
> 实际上，如果我们要实现一个**功能单一**的 `JdbcTemplate` 的话，通过 `DataSource` 来 `getConnection()` 是完全可以的。只不过，**Spring 所提供的 `JdbcTemplate` 要关注更多的东西**，所以，在从 `DataSource` 中取得连接的时候需要多做一点儿事情而已。
> **`org.springframework.jdbc.datasource.DataSourceUtils`** 提供相应的方法，用来从指定的 `DataSource` 获取或者释放连接。与直接从 `DataSource` 取得 `Connection` 不同，**`DataSourceUtils` 会将取得的 `Connection` 绑定到当前线程，以便在使用 Spring 提供的统一事务抽象层进行事务管理的时候使用**（**事务管理**，详见本书事务管理部分）。

**4. 使用 `NativeJdbcExtractor` 来获得"真相"（p268）**

对于 `DataSource` 实现来说，特别是 **J2EE 应用服务器所提供的 `DataSource` 实现**，出于事务管理或者其他有关资源管理的目的，当从这些 `DataSource` 实现中请求相应的 `Connection` 以及相关的 `Statement` 的时候，**它们会返回对应最初 `Connection` 以及 `Statement` 对象的代理对象**。

这么一处理，我们就得忽略各种 `Connection` 的特异性，而只能以 `java.sql.Connection` 接口定义的方式使用它。可是，**如果我们要获得数据库驱动程序提供的原始 `Connection` 实现类**（例如 `oracle.jdbc.OracleConnection`），以便使用**特定于数据库的特色功能**的话，使用 `DataSource` 所返回的代理类将无法做到。

所以，这也就是为什么 `JdbcTemplate` 在使用具体的 `Connection` 或者 `Statement` 之前，会**首先检查是否要使用驱动程序提供的具体实现类，而不是相应的代理对象**：

```java
if (this.nativeJdbcExtractor != null) {
    // Extract native JDBC Connection, castable to OracleConnection or the like.
    conToUse = this.nativeJdbcExtractor.getNativeConnection(con);
}
if (this.nativeJdbcExtractor != null) {
    stmtToUse = this.nativeJdbcExtractor.getNativeStatement(stmt);
}
```

`JdbcTemplate` 内部定义了一个 **`NativeJdbcExtractor`** 类型的实例变量，当我们想要使用数据库驱动所提供的原始 API 的时候，可以通过 `JdbcTemplate` 的 **`setNativeJdbcExtractor(NativeJdbcExtractor)`** 方法设置相应的 `NativeJdbcExtractor` 实现类。这样，设置后的 `NativeJdbcExtractor` 实现类将负责**剥离相应的代理对象，取得真正的目标对象供我们使用**。

> [!note] Spring 默认提供的 `NativeJdbcExtractor` 实现类（`org.springframework.jdbc.support.nativejdbc` 包）
> | 实现类 | 面向的数据源 |
> |---|---|
> | `CommonsDbcpNativeJdbcExtractor` | Jakarta Commons DBCP 数据库连接池 |
> | `C3P0NativeJdbcExtractor` | C3P0 数据库连接池 |
> | `WebLogicNativeJdbcExtractor` | WebLogic |
> | `WebSphereNativeJdbcExtractor` | WebSphere |

**5. 控制 `JdbcTemplate` 的行为（p269）**

`JdbcTemplate` 在通过 `Statement` 或者 `PreparedStatement` 等进行具体的数据操作之前，会调用如下所示的代码：

```java
applyStatementSettings(stmt);
// 或者
applyStatementSettings(ps);
// 或者
applyStatementSettings(cs);
```

从代码清单 14-9 中可以看出，通过该方法，我们可以**控制查询的一些行为**，比如控制每次取得的最大结果集，以及查询的超时时间（timeout）等：

```java
protected void applyStatementSettings(Statement stmt) throws SQLException {
    int fetchSize = getFetchSize();
    if (fetchSize > 0) {
        stmt.setFetchSize(fetchSize);
    }
    int maxRows = getMaxRows();
    if (maxRows > 0) {
        stmt.setMaxRows(maxRows);
    }
    DataSourceUtils.applyTimeout(stmt, getDataSource(), getQueryTimeout());
}
```

> [!tip] 三个可控属性
> 可以通过相应的 setter 方法对 `JdbcTemplate` 声明的 **`fetchSize`**、**`maxRows`** 以及 **`queryTimeout`** 属性进行设置。比如，如果某个查询可能返回的结果集很大，一次抽取的话可能导致程序内存溢出（`OutOfMemory`），那么我们就可以通过设置 `fetchSize` 来指定每次最多抽取 1000 行：
> ```java
> JdbcTemplate jt = new JdbcTemplate(dataSource);
> jt.setFetchSize(1000);
> // 使用 jt 进行数据访问
> ```

**6. `SQLException` 到 `DataAccessException` 体系的转译（p270）**

因为 `JdbcTemplate` 直接操作 JDBC API，所以它需要捕获在此期间可能发生的 `SQLException` 并进行处理，**处理的宗旨是将 `SQLException` 转译到 Spring 的数据访问异常层次体系，以统一数据访问异常的处理方式**。

`JdbcTemplate` 将这部分工作转交给了 **`org.springframework.jdbc.support.SQLExceptionTranslator`** 接口来完成：

```java
public interface SQLExceptionTranslator {
    DataAccessException translate(String task, String sql, SQLException sqlEx);
}
```

该接口有两个主要实现类：`org.springframework.jdbc.support.SQLErrorCodeSQLExceptionTranslator` 和 `org.springframework.jdbc.support.SQLStateSQLExceptionTranslator`。

> [!info] 建议复习原书图表：第 270 页 - 图 14-2 SQLExceptionTranslator 体系 —— `SQLExceptionTranslator`（接口）下挂 `SQLErrorCodeSQLExceptionTranslator`、`SQLStateSQLExceptionTranslator` 以及 `SQLExceptionSubclassTranslator`。
> **图 14-2 中的 `SQLExceptionSubclassTranslator` 是 Spring 2.5 新增加的 `SQLExceptionTranslator` 实现类**，主要用于将**随 JDK 6 发布的 JDBC 4 版本中新定义的异常体系**转化到 Spring 的数据访问异常体系。对于之前的版本，该实现类自然是用不上了。

| 实现类 | 转译依据 | 特点 |
|---|---|---|
| **`SQLErrorCodeSQLExceptionTranslator`** | 基于 `SQLException` 所返回的 **`ErrorCode`** 进行异常转译 | **通常情况下，根据各数据库提供商所提供的 ErrorCode 进行分析要比基于 SQLState 的方式准确得多**。**默认情况下，`JdbcTemplate` 采用 `SQLErrorCodeSQLExceptionTranslator` 进行 `SQLException` 的转译工作** |
| **`SQLStateSQLExceptionTranslator`** | 基于 `SQLException.getSQLState()` 所返回的信息进行异常转译 | 虽然基于 `SQLState` 的方式**理论上应该是最通用的**（因为 `SQLState` 要求符合 XOPEN SQLstate 规范或者 SQL 99 规范），**但各数据库厂商在执行上存在差异**，所以更多时候我们偏向于基于 `ErrorCode` 的方式。**只有当通过 ErrorCode 方式无法提供足够信息的时候，才会转而求助于 `SQLStateSQLExceptionTranslator`** |

> [!note] `SQLErrorCodeSQLExceptionTranslator` 进行异常转译的**流程**（4 步）
> 1. `SQLErrorCodeSQLExceptionTranslator` 中定义了如下的自定义异常转译方法：
>    ```java
>    DataAccessException customTranslate(String task, String sql, SQLException sqlEx)
>    ```
>    程序流程**首先会检查该自定义异常转译方法是否能够对当前传入的 `SQLException` 进行转译**——如果可以，则直接返回转译后的 `DataAccessException` 类型；**如果该方法返回 `null`，则表示当前方法无法对传入的 `SQLException` 进行转译，程序流程将进入下一步**。（在 `SQLErrorCodeSQLExceptionTranslator` 中，该方法**直接返回 `null`**，所以程序流程进入下一步。）
> 2. **如果应用程序运行于 Java 6 之上**，那么 `SQLErrorCodeSQLExceptionTranslator` 会尝试让 **`SQLExceptionSubclassTranslator`** 进行异常的转译。对于使用 Java 6 之前版本的应用来说，这一步基本可以忽略，了解即可。
> 3. 使用 **`org.springframework.jdbc.support.SQLErrorCodesFactory`** 所加载的 **`SQLErrorCodes`** 进行异常转译。其中，`SQLErrorCodesFactory` 加载 `SQLErrorCodes` 的流程为：
>    - 加载位于 **Spring 发布 jar 包中 `org/springframework/jdbc/support/sql-error-codes.xml`** 路径下的、记载了各个数据库提供商 ErrorCode 的配置文件，提取相应的 `SQLErrorCodes`；
>    - **如果发现当前应用的 Classpath 的根路径下存在名称为 `sql-error-codes.xml` 的配置文件，则加载该文件内容，并覆盖默认的 ErrorCode 定义**。
> 4. 如果基于 ErrorCode 的异常转译还是搞不定的话，`SQLErrorCodeSQLExceptionTranslator` 将**求助于 `SQLStateSQLExceptionTranslator`**，最后使用基于 `SQLState` 的方式进行 `SQLException` 到 Spring 数据访问异常体系的转译工作。

> [!note] 可以在两个点插入自定义的异常转译逻辑
> **(a) 流程的第一步**首先检查 `customTranslate` 方法是否可以完成转译工作，`SQLErrorCodeSQLExceptionTranslator` 默认实现返回 `null`，不做自定义的转译工作。所以，**可以继承 `SQLErrorCodeSQLExceptionTranslator` 以实现它的一个子类，在子类中覆写该方法**，然后使用这个子类替换 `SQLErrorCodeSQLExceptionTranslator`。
> **(b)** `SQLErrorCodesFactory` 在为 `SQLErrorCodeSQLExceptionTranslator` 加载 ErrorCode 配置文件的时候，会**尝试从 Classpath 的根路径下加载自定义的名称为 `sql-error-codes.xml` 的配置文件以覆盖默认的定义**。

**方式一：扩展 `SQLErrorCodeSQLExceptionTranslator`（p272）**

扩展 `SQLErrorCodeSQLExceptionTranslator` 以做到自定义异常转译，虽然是最直接有效的方式，却算不上方便。首先，需要定义 `SQLErrorCodeSQLExceptionTranslator` 的子类，然后如代码清单 14-10 所示覆写它的 `customTranslate` 方法：

```java
public class ToySqlExceptionTranslator extends SQLErrorCodeSQLExceptionTranslator {
    @Override
    protected DataAccessException customTranslate(String task, String sql, SQLException sqlEx) {
        if (sqlEx.getErrorCode() == 123456) {
            String msg = new StringBuffer()
                            .append("Unexpected data access exception raised when executing ")
                            .append(task)
                            .append(" with SQL '")
                            .append(sql)
                            .toString();
            return new UnexpectedDataAccessException(msg, sqlEx);
        }
        return null;
    }
}
```

> [!note] 在这里，假设当数据库返回的错误码为 `123456` 的时候，将抛出 `UnexpectedDataAccessException` 类型的异常（或者其他自定义的 `DataAccessException` 实现）；**除此之外，返回 `null` 以保证其他的异常转译依然采用超类 `SQLErrorCodeSQLExceptionTranslator` 原来的逻辑进行**。

为了能够让自定义的异常转译逻辑生效，我们需要让 `JdbcTemplate` 使用我们的 `ToySqlExceptionTranslator`，而不是默认的 `SQLErrorCodeSQLExceptionTranslator`：

```java
DataSource dataSource = ...;
JdbcTemplate jdbcTemplate = new JdbcTemplate(dataSource);
// 设置自定义的 SQLErrorCodeSQLExceptionTranslator
SQLErrorCodeSQLExceptionTranslator sqlExTranslator = new ToySqlExceptionTranslator();
sqlExTranslator.setDataSource(dataSource);
jdbcTemplate.setExceptionTranslator(sqlExTranslator);
// 现在可以使用 jdbcTemplate 进行数据访问了
```

**方式二：提供 `sql-error-codes.xml` 自定义配置（p273）**

在 **Classpath 的根路径下**放置名称为 **`sql-error-codes.xml`** 的配置文件，格式需要与默认的 `org/springframework/jdbc/support/sql-error-codes.xml` 文件格式相同。

`org/springframework/jdbc/support/sql-error-codes.xml` 的内容摘录如代码清单 14-11 所示：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE beans PUBLIC "-//SPRING//DTD BEAN 2.0//EN" "http://www.springframework.org/dtd/spring-beans-2.0.dtd">
<!--
  - Default SQL error codes for well-known databases.
  - Can be overridden by definitions in a "sql-error-codes.xml" file
  - in the root of the class path.
  ...
  -->
<beans>
    <bean id="DB2" class="org.springframework.jdbc.support.SQLErrorCodes">
        <property name="databaseProductName">
            <value>DB2*</value>
        </property>
        <property name="badSqlGrammarCodes">
            <value>-204,-301,-408</value>
        </property>
        <property name="dataAccessResourceFailureCodes">
            <value>-904</value>
        </property>
        <property name="dataIntegrityViolationCodes">
            <value>-803</value>
        </property>
        <property name="deadlockLoserCodes">
            <value>-911,-913</value>
        </property>
    </bean>
</beans>
```

> [!note] 实际上，它就是一个基本的基于 DTD 的 Spring IoC 容器配置文件，只不过，配置的 class 类型是固定的。该配置文件**针对每个数据库类型都提供了一个 `org.springframework.jdbc.support.SQLErrorCodes` 类型的 bean 定义**，然后根据各个数据库的情况，通过相应的 setter 方法为 `SQLErrorCodes` 设置合适的"各数据库产品别名"以及相应的错误码。

要扩展异常转译，我们可以根据情况提供 Classpath 根路径下的 `sql-error-codes.xml` 配置文件内容：

- **如果默认的 `org/springframework/jdbc/support/sql-error-codes.xml` 配置文件中，缺少对应当前应用程序所使用的数据库的 bean 定义配置**，那么直接复制现有的某个 bean 定义到 Classpath 根路径下的 `sql-error-codes.xml` 中，然后修改相应属性值即可。如代码清单 14-12 添加了一个针对虚构的 `MyDB` 的 `SQLErrorCodes` 类型 bean 定义：

```xml
<bean id="MyDB" class="org.springframework.jdbc.support.SQLErrorCodes">
    <property name="databaseProductName">
        <value>MyDBAlias</value>
    </property>
    <property name="badSqlGrammarCodes">
        <value>000</value>
    </property>
    <property name="dataAccessResourceFailureCodes">
        <value>111</value>
    </property>
    <property name="dataIntegrityViolationCodes">
        <value>222</value>
    </property>
    <property name="deadlockLoserCodes">
        <value>333</value>
    </property>
</bean>
```

> [!warning] 注意，我们把数据库名称改为了 `MyDB` 之类，相应的错误号也做了改变。当然，这毕竟是例子，所有的东西都是伪造的——如果真要提供这样的配置，内容需要根据具体的数据库信息才可进行。

- **如果需要扩展的自定义异常在转译的时候是针对现有的数据库**，那么我们就从 `org/springframework/jdbc/support/sql-error-codes.xml` 中，复制对应应用程序使用的数据库的 bean 定义内容，到 Classpath 根路径下的 `sql-error-codes.xml` 中。只不过，现在我们要**增加新的元素**（代码清单 14-13，为 DB2 数据库的异常转译增加自定义转译逻辑）：

```xml
<bean id="DB2" class="org.springframework.jdbc.support.SQLErrorCodes">
    <property name="databaseProductName">
        <value>DB2*</value>
    </property>
    <property name="customTranslations">
        <list>
            <bean class="org.springframework.jdbc.support.CustomSQLErrorCodesTranslation">
                <property name="errorCodes">
                    <value>123456</value>
                </property>
                <property name="exceptionClass">
                    <value>...ToySqlExceptionTranslator</value>
                </property>
            </bean>
        </list>
    </property>
</bean>
```

> [!note] 通过 `SQLErrorCodes` 的 **`customTranslations`** 属性传入要扩展的自定义异常转译的必要信息即可。
> `customTranslations` 是 **`org.springframework.jdbc.support.CustomSQLErrorCodesTranslation` 类型数组**，我们可以通过该属性指定多个 `CustomSQLErrorCodesTranslation` 实例。而 **`CustomSQLErrorCodesTranslation` 可以简单看作 ErrorCode 到异常类型的映射包装类，仅此而已**。
> 基本上，**使用 Classpath 根路径下的 `sql-error-codes.xml` 就是简单的配置，便可以完成自定义异常转译的扩展工作**。

#### 14.1.3 JdbcTemplate 和它的兄弟们（p274）

> [!tip] 作者的态度
> 之前对 `JdbcTemplate` 的实现原理和细节说了那么多，**无非是想让读者知道，当需要一个类似的轮子的时候，我们该如何去造一个出来**。但是，**当有现成的轮子存在的时候，我希望我们去使用这个现成的轮子，而不是耗费人力物力去重造一个**。所以，下面主要是告诉读者有哪些轮子可用，这些轮子又是如何使用的。

最初，Spring 框架只提供了 `JdbcTemplate` 这一个实现。但随着 Java 版本升级，并且考虑到使用中的便利性等问题，Spring 在新发布的版本中又为 `JdbcTemplate` 添加了**两位兄弟**：

| 兄弟 | 定位 |
|---|---|
| **`org.springframework.jdbc.core.simple.SimpleJdbcTemplate`** | 主要面向 **Java 5** 提供的一些便利 |
| **`org.springframework.jdbc.core.namedparam.NamedParameterJdbcTemplate`** | 可以在 SQL 中**使用名称代替原先使用的 `?` 占位符** |

**1. 使用 `JdbcTemplate` 进行数据访问**

**初始化 `JdbcTemplate`**

`JdbcTemplate` 的初始化很容易，只要通过构造方法传入它所使用的 `DataSource` 就可以。如果使用 Jakarta Commons DBCP，那么初始化代码如代码清单 14-14 所示：

```java
BasicDataSource dataSource = new BasicDataSource();
dataSource.setDriverClassName("com.mysql.jdbc.Driver");
dataSource.setUrl("jdbc:mysql://localhost/mysql?useUnicode=true&amp;characterEncoding=" +
                  "utf8&amp;failOverReadOnly=false&amp;roundRobinLoadBalance=true");
dataSource.setUsername("user");
dataSource.setPassword("password");
JdbcTemplate jdbcTemplate = new JdbcTemplate(dataSource);
// 现在可以使用 jdbcTemplate 进行数据访问了
```

我们也可以通过无参数的构造方法来实例化 `JdbcTemplate`，然后通过 `setDataSource()` 来设置所使用的 `DataSource`。

当然，这仅限于使用编码的方式来初始化 `JdbcTemplate`。如果应用程序使用 Spring 的 IoC 容器，那么 `JdbcTemplate` 的初始化工作就可以转移到容器的配置文件中（代码清单 14-15）：

```xml
<bean id="dataSource" class="org.apache.commons.dbcp.BasicDataSource" destroy-method="close">
    <property name="url">
        <value>${jdbc.url}</value>
    </property>
    <property name="driverClassName">
        <value>${jdbc.driver}</value>
    </property>
    <property name="username">
        <value>${jdbc.username}</value>
    </property>
    <property name="password">
        <value>${jdbc.password}</value>
    </property>
</bean>
<bean id="jdbcTemplate" class="org.springframework.jdbc.core.JdbcTemplate">
    <property name="dataSource">
        <ref bean="dataSource"/>
    </property>
</bean>
```

之后，想把 `JdbcTemplate` 注入哪个依赖于它的对象都可以。不过，这里需要注意的不是 `JdbcTemplate` 的配置，而是 **`DataSource` 的配置**——我们使用了自定义的销毁对象的回调方法（`destroy-method="close"`），**以确保应用退出后，数据库连接可以关闭**。

**使用 `JdbcTemplate` 查询数据（p276）**

`JdbcTemplate` 针对数据查询提供了多个重载的模板方法，我们可以根据需要选用不同的模板方法。如果查询很简单，只是传入相应 SQL 或者相关参数，然后取得一个结果，那么我们可以选择如下一组便利的模板方法：

```java
int    queryForInt(String sql)
int    queryForInt(String sql, Object[] args)
long   queryForLong(String sql)
long   queryForLong(String sql, Object[] args)
Object queryForObject(String sql, Class requiredType)
Object queryForObject(String sql, Object[] args, Class requiredType)
Map    queryForMap(String sql)
Map    queryForMap(String sql, Object[] args)
```

```java
int age = jdbcTemplate.queryForInt("select age from customer where customerId=?",
                                   new Object[]{new Integer(100)});
long interval = jdbcTemplate.queryForLong("select count(customerId) from customer");
String customerName = jdbcTemplate.queryForString("select username from customer where customerId=110");
Map singleCustomer = jdbcTemplate.queryForMap("select * from customer limit 1");
```

- `queryForMap` 方法与其他方法的不同之处在于，它的查询结果以 **`java.util.Map`** 形式返回，**Map 的键对应所查询表的列名，Map 的值是对应键所在列的值**。
- 这组模板方法主要用于**单一结果**的查询，**使用的时候也请确保 SQL 查询所返回的结果是单一的**，否则，`JdbcTemplate` 将抛出 **`org.springframework.dao.IncorrectResultSizeDataAccessException`**（这正是 13.4 节 `InvalidDataAccessApiUsageException` 的典型例子）。

如果查询的结果将返回多行，而我们又不在乎它们是否拥有较强的类型约束，那么以下模板方法可以帮助我们：

```java
List queryForList(String sql)
List queryForList(String sql, Object[] args)
```

`queryForList` 方法根据传入的 SQL 以及相应的参数执行查询，将查询的结果以 `java.util.List` 的形式返回，**返回的 `java.util.List` 中的每个元素都是 `java.util.Map` 类型，分别对应结果集中的一行**，Map 的键为每列的列名，而 Map 的值就是当前行列名对应的值。

如果这些还不足以满足我们的查询需要，那么就更进一步，使用相应的 **Callback 接口**对查询结果的返回进行定制。用于查询的回调接口定义主要有以下三种：

| Callback 接口 | 定义 | 职责 |
|---|---|---|
| **`org.springframework.jdbc.core.ResultSetExtractor`** | `Object extractData(ResultSet rs) throws SQLException, DataAccessException;` | 基本上属于 **`JdbcTemplate` 内部使用的 Callback 接口**。相对于下面两个 Callback 接口来说，**`ResultSetExtractor` 拥有更多的控制权，因为使用它，我们需要自行处理 `ResultSet`**。在直接处理完 `ResultSet` 之后，我们可以将处理后的结果以任何想要的形式组装后返回 |
| **`org.springframework.jdbc.core.RowCallbackHandler`** | `void processRow(ResultSet rs) throws SQLException;` | 相对于 `ResultSetExtractor` 来说，**只关注单行结果的处理**，处理后的结果可以根据需要存放到当前 `RowCallbackHandler` 对象内，或者使用 `JdbcTemplate` 的程序上下文中 |
| **`org.springframework.jdbc.core.RowMapper`** | `Object mapRow(ResultSet rs, int rowNum) throws SQLException;` | **`ResultSetExtractor` 的精简版**，功能类似于 `RowCallbackHandler`，也只关注处理单行的结果。不过，处理后的结果会由 `ResultSetExtractor` 实现类进行组合 |

场景：数据库表 `customer` 中存在多行信息，对该表查询后，我们需要将每行的顾客信息都映射到域对象 `Customer` 中，并以 `java.util.List` 的形式返回所有的查询结果。代码清单 14-16：

```java
List customerList = (List) jdbcTemplate.query("select * from customer", new ResultSetExtractor() {
    public Object extractData(ResultSet rs) throws SQLException, DataAccessException {
        List customers = new ArrayList();
        while (rs.next()) {
            Customer customer = new Customer();
            customer.setFirstName(rs.getString(1));
            customer.setLastName(rs.getString(2));
            // ...
            customers.add(customer);
        }
        return customers;
    }
});

List customerList = jdbcTemplate.query("select * from customer", new RowMapper() {
    public Object mapRow(ResultSet rs, int rowNumber) throws SQLException {
        Customer customer = new Customer();
        customer.setFirstName(rs.getString(1));
        customer.setLastName(rs.getString(2));
        return customer;
    }
});

final List customerList = new ArrayList();
jdbcTemplate.query("select * from customer", new RowCallbackHandler() {
    public void processRow(ResultSet rs) throws SQLException {
        Customer customer = new Customer();
        customer.setFirstName(rs.getString(1));
        customer.setLastName(rs.getString(2));
        customerList.add(customer);
    }
});
```

> [!note] 三种 Callback 的差异（重要）
> 1. **使用三种 Callback 接口作为参数的 `query` 方法的返回值不同**：
>    - 以 `ResultSetExtractor` 作为方法参数的 `query` 方法返回 **`Object`** 型结果，要使用查询结果，我们需要对其进行**强制转型**；
>    - 以 `RowMapper` 接口作为方法参数的 `query` 方法**直接返回 `List` 型的结果**；
>    - 以 `RowCallbackHandler` 作为方法参数的 `query` 方法，**返回值为 `void`**。
> 2. **使用 `ResultSetExtractor`**：需要自己声明集合类、自己遍历 `ResultSet`、自己根据每行数据组装 `Customer` 对象、自己将组装后的 `Customer` 对象添加到集合类中，方法最终只负责将组装完成的集合返回。
> 3. **使用 `RowMapper` 比直接使用 `ResultSetExtractor` 要方便得多**，只负责处理单行结果就行。剩下的工作全部是 `JdbcTemplate` 内部的事情了——实际上，`JdbcTemplate` 内部会使用一个 `ResultSetExtractor` 实现类来做其余的工作，即 **`org.springframework.jdbc.core.RowMapperResultSetExtractor`**，它内部持有一个 `RowMapper` 实例的引用。当处理结果集的时候，会将单行数据的处理委派给其所持有的 `RowMapper` 实例，而其余工作它负责：
>    ```java
>    public Object extractData(ResultSet rs) throws SQLException {
>        List results = (this.rowsExpected > 0 ? new ArrayList(this.rowsExpected) : new ArrayList());
>        int rowNum = 0;
>        while (rs.next()) {
>            results.add(this.rowMapper.mapRow(rs, rowNum++));
>        }
>        return results;
>    }
>    ```
> 4. **虽然 `RowCallbackHandler` 与 `RowMapper` 同是处理单行数据，但是除了要处理单行结果，`RowCallbackHandler` 还得负责最终结果的组装和获取工作**（这里我们使用当前上下文声明的 `List` 取得最终查询结果）。不过，我们也可以单独声明一个 `RowCallbackHandler` 实现类，在其中声明相应的集合类，这样可以通过该 `RowCallbackHandler` 实现类取得最终查询结果（代码清单 14-17）：
>    ```java
>    public class GenericRowCallbackHandler implements RowCallbackHandler {
>        private List collections = new ArrayList();
>
>        public void processRow(ResultSet rs) throws SQLException {
>            Customer customer = new Customer();
>            customer.setFirstName(rs.getString(1));
>            customer.setLastName(rs.getString(2));
>            // ...
>            collections.add(customer);
>        }
>
>        public List getResults() {
>            return collections;
>        }
>    }
>
>    GenericRowCallbackHandler handler = new GenericRowCallbackHandler();
>    jdbcTemplate.query("select * from customer", handler);
>    List customerList = handler.getResults();
>    ```
>    （该使用方式看起来是很明了了，不过 `GenericRowCallbackHandler` 的通用性却不佳。）

> [!note] `RowCallbackHandler` 也是处理单行数据，那么谁来做遍历 `ResultSet` 的工作呢？
> **`RowCallbackHandlerResultSetExtractor`** —— 它其实也是一个 `ResultSetExtractor` 实现类，是 **`JdbcTemplate` 一个内部静态类**（定义见代码清单 14-18）：
> ```java
> private static class RowCallbackHandlerResultSetExtractor implements ResultSetExtractor {
>     private final RowCallbackHandler rch;
>
>     public RowCallbackHandlerResultSetExtractor(RowCallbackHandler rch) {
>         this.rch = rch;
>     }
>
>     public Object extractData(ResultSet rs) throws SQLException {
>         while (rs.next()) {
>             this.rch.processRow(rs);
>         }
>         return null;
>     }
> }
> ```
> **总地来说，归根结底内部工作是由 `ResultSetExtractor` 做，`RowCallbackHandler` 和 `RowMapper` 只是为了帮助我们简化使用上的操作而已。所以，在实际使用中，`RowCallbackHandler` 和 `RowMapper` 才是最常用的选择。**

**基于 `JdbcTemplate` 的数据更新（p279）**

相对于查询来说，使用 `JdbcTemplate` 进行数据更新就没有那么多说道了。不管是要对数据库进行数据插入，还是更新甚至删除，我们都可以通过 `JdbcTemplate` 所提供的一组重载的 `update()` 模板方法进行：

```java
int update(String sql)
int update(String sql, Object[] args)
int update(String sql, Object[] args, int[] argTypes)
```

```java
// 插入数据
jdbcTemplate.update("insert into customer(customerName,age) values('darren',...)");

// 更新数据
int affectedRows = jdbcTemplate.update("update customer set customerName='Daniel' where customerId=101");
// 或者
int affectedRows = jdbcTemplate.update("update customer set customerName=?,age=? where customerId=?",
                                       new Object[]{"Daniel", new Integer(36), new Integer(101)});

// 删除数据
int deletedRowCount = jdbcTemplate.update("delete from customer where customerId between 1 and 100");
```

通常情况下，接受简单的 SQL 以及相关参数的 `update` 方法就能够满足数据更新的需要。不过，如果我们觉得有必要对更新操作有更多的控制权，那么可以使用与 `PreparedStatement` 相关的 Callback 接口——这包括使用 **`PreparedStatementCreator`** 创建 `PreparedStatement`、使用 **`PreparedStatementSetter`** 对相关占位符进行设置等（代码清单 14-19）：

```java
// 使用 int update(String sql, PreparedStatementSetter pss) 方法
int affectedRows = jdbcTemplate.update("update customer set customerName=?,age=? where customerId=?",
    new PreparedStatementSetter() {
        public void setValues(PreparedStatement ps) throws SQLException {
            ps.setString(1, "Daniel");
            ps.setInt(2, 36);
            ps.setInt(3, 101);
        }
    });

// int update(PreparedStatementCreator psc) 方法
int affectedRows = jdbcTemplate.update(new PreparedStatementCreator() {
    public PreparedStatement createPreparedStatement(Connection con) throws SQLException {
        PreparedStatement ps = con.prepareStatement(
            "update customer set customerName=?,age=? where customerId=?");
        ps.setString(1, "Daniel");
        ps.setInt(2, 36);
        ps.setInt(3, 101);
        return ps;
    }
});
```

> [!note] 使用 `update` 方法进行数据更新，**可以获得最终更新操作所影响的记录数目**；而且，如果不单单指定一个 SQL 作为参数的话，`JdbcTemplate` 内部会构造相应的 `PreparedStatement` 进行实际的更新操作。
> 除了使用 `update` 方法，我们还可以通过**只接受 SQL 语句作为参数的 `execute()` 方法**进行数据更新。该方法**没有返回值**，更加适合那种不需要返回值的操作，比如删除表、创建表等操作：
> ```java
> jdbcTemplate.execute("create table customer (...)");
> // 或者
> jdbcTemplate.execute("drop table customer");
> ```
> 至于其他重载的 `execute()` 方法，相对来说**过于贴近 JDBC API** 了，通常情况下我们没有必要使用；某些时候为了集成遗留系统中某些基于 JDBC 的数据访问代码，倒是有可能需要求助于这些 `execute` 方法。

**批量更新数据（p280）**

对于"更新同一数据表"的多笔更新操作来说，我们可以使用 JDBC 的**批量更新（BatchUpdate）**功能对这些更新操作进行统一提交执行，以避免每一笔更新都单独执行，这样可以大大提高更新的执行效率。

`JdbcTemplate` 提供了如下两个重载的 `batchUpdate()` 方法支持批量更新操作：

```java
int[] batchUpdate(String[] sql)
int[] batchUpdate(String sql, BatchPreparedStatementSetter pss)
```

> [!note] 这两个方法在执行批量更新之前，会**首先检查使用的 JDBC 驱动程序是否支持批量更新的功能**：如果支持，则进行正常的批量更新；**如果驱动程序不支持该功能，则会单独执行每一笔更新操作**。

假设我们要将传入的新增加顾客列表的信息增加到数据库，那么就可以使用 `JdbcTemplate` 的批量更新支持来完成这一任务（代码清单 14-20）：

```java
public int[] insertNewCustomers(final List customers) {
    return jdbcTemplate.batchUpdate("insert into customer values(?,?)",
        new BatchPreparedStatementSetter() {
            public int getBatchSize() {
                return customers.size();
            }

            public void setValues(PreparedStatement ps, int i) throws SQLException {
                Customer customer = (Customer) customers.get(i);
                ps.setString(1, customer.getFirstName());
                ps.setString(2, customer.getLastName());
            }
        });
}
```

> [!note] 因为更新语句中涉及参数，所以使用 **`BatchPreparedStatementSetter`** 回调接口来对批量更新中每次更新所需要的参数进行设置。`BatchPreparedStatementSetter` 有如下两个方法需要我们实现：
> | 方法 | 说明 |
> |---|---|
> | `int getBatchSize()` | 返回批量更新的数目。因为我们要对通过 `List` 传入的所有顾客信息进行更新，所以当前批量更新的数目就是当前 `List` 中所有的顾客数目 |
> | `void setValues(PreparedStatement ps, int i)` | 设置具体的更新数据。其中第二个 `int` 型的参数对应的是**每笔更新的索引**，我们就是根据这个索引从 `customers` 列表中取得相应的信息进行设置的 |
>
> **Spring 的批量更新相对于直接使用 JDBC 会有微小的性能损失。不过，当某些极端情况下（每个事务 100 万更新），使用 Spring 的批量更新可以取得很好的性能。**

**调用存储过程（p281）**

> [!note] 为什么用存储过程
> 存储过程是**定义于数据库服务器端的计算单元**。对于涉及多表数据而只使用 SQL 无法完成的计算，我们可以通过在数据库服务器端编写并部署存储过程的方式来实现。相对于将这些计算逻辑转移到客户端进行，**使用存储过程的好处在于可以避免像客户端计算那样在网络间来回传送数据导致的性能损失，因为存储过程的所有计算全部在服务器端完成**。如果计算涉及多个数据表、大量的数据查询和更新，那么使用存储过程代替客户端计算是比较合适的做法。
> **存储过程（Stored Procedure）不是核心 SQL 标准的一部分**，所以并非所有关系数据库都提供对存储过程的支持。但存储过程在许多企业应用中具有重要地位，所以 **JDBC 标准也通过提供 `CallableStatement` 支持对现有存储过程的调用**。

假设我们有以下的存储过程（MySQL 的定义语法）：

```sql
CREATE PROCEDURE CountTable(IN tableName varchar(1000), OUT sqlStr varchar(1000), INOUT v INT)
BEGIN
    set @flag = v;
    set @sql = CONCAT('select count(*) into @res from ', tableName, ' where ACTIVE_FLAG=?');
    PREPARE stmt FROM @sql;
    EXECUTE stmt using @flag;
    DEALLOCATE PREPARE stmt;
    set v = @res;
    set sqlStr = @sql;
END
```

该存储过程定义了 3 个参数：

| 参数 | 方向 | 类型 |
|---|---|---|
| `tableName` | **IN** | 字符串类型 |
| `sqlStr` | **OUT** | 字符串类型 |
| `v` | **INOUT** | INT 类型 |

对存储过程的调用基本上就是：**设置相应的 IN 参数，声明 OUT 参数，在 `CallableStatement` 执行后，再根据 OUT 参数取得执行结果**这么一个流程。代码清单 14-21 演示的是**没有使用 `JdbcTemplate`、直接使用 JDBC 调用存储过程**的代码示例：

```java
Connection conn = null;
CallableStatement stat = null;
try {
    conn = dataSource.getConnection();
    stat = conn.prepareCall("{call CountTable(?,?,?)}");
    stat.setString(1, "TableName");
    stat.setInt(3, 1);
    stat.registerOutParameter(2, Types.VARCHAR);
    stat.registerOutParameter(3, Types.INTEGER);
    stat.execute();
    String sql = stat.getString(2);
    int count = stat.getInt(3);
    System.out.println("SQL:" + sql);
    System.out.println("Record count = " + count);
}
catch (Exception dx) {
    dx.printStackTrace();
}
finally {
    if (null != stat) try { stat.close(); } catch (Exception dx) {}
    if (null != conn) try { conn.close(); } catch (Exception dx) {}
}
```

`JdbcTemplate` 同样对存储过程的调用进行了模板化处理，对于同一存储过程，使用 `JdbcTemplate` 后是这个样子（代码清单 14-22）：

```java
Object result = jdbcTemplate.execute("{call CountTable(?,?,?)}", new CallableStatementCallback() {
    public Object doInCallableStatement(CallableStatement cs)
        throws SQLException, DataAccessException {
        // 声明并设置 IN/OUT 参数
        cs.setString(1, "tableName");
        cs.setInt(3, 1);
        cs.registerOutParameter(2, Types.VARCHAR);
        cs.registerOutParameter(3, Types.INTEGER);
        // 执行 CallableStatement
        cs.execute();
        // 抽取结果并返回
        Map result = new HashMap();
        result.put("SQL", cs.getString(2));
        result.put("COUNT", cs.getInt(3));
        return result;
    }
});
```

我们直接使用 `CallableStatementCallback` 回调接口所公开的 `CallableStatement` 对象句柄进行调用操作，**而无需关心 `CallableStatement` 以及 `Connection` 等资源的管理问题**。

或者我们可以把 `CallableStatementCallback` 的部分职能划分出去，一部分由 **`CallableStatementCreator`** 这个 Callback 接口分担（代码清单 14-23）：

```java
Object result = jdbcTemplate.execute(new CallableStatementCreator() {
    public CallableStatement createCallableStatement(Connection con) throws SQLException {
        CallableStatement cs = con.prepareCall("{call CountTable(?,?,?)}");
        cs.setString(1, "tableName");
        cs.setInt(3, 1);
        cs.registerOutParameter(2, Types.VARCHAR);
        cs.registerOutParameter(3, Types.INTEGER);
        return cs;
    }
}, new CallableStatementCallback() {
    public Object doInCallableStatement(CallableStatement cs)
        throws SQLException, DataAccessException {
        cs.execute();
        // 抽取结果并返回
        Map result = new HashMap();
        result.put("SQL", cs.getString(2));
        result.put("COUNT", cs.getInt(3));
        return result;
    }
});
```

除了以上两种调用存储过程的方法，我们还可以使用 `JdbcTemplate` 提供的另一个调用存储过程的模板方法：

```java
Map call(CallableStatementCreator csc, List declaredParameters)
```

> [!note] 该模板方法的主要好处是**可以通过 `List` 指定存储过程的参数列表**，之后，`JdbcTemplate` 会根据指定的参数列表所提供的参数信息**为我们组装调用结果，并以 `Map` 形式返回**。
> `declaredParameters` 参数列表中的元素，需要是 **`org.springframework.jdbc.core.SqlParameter` 类型或者相关子类**，**声明顺序和参数类型要与实际存储过程定义的参数顺序和类型相同**。

代码清单 14-24：

```java
List<SqlParameter> parameters = new ArrayList<SqlParameter>();
parameters.add(new SqlParameter(Types.VARCHAR));
parameters.add(new SqlOutParameter("SQL", Types.VARCHAR));
parameters.add(new SqlInOutParameter("COUNT", Types.INTEGER));

Map result = jdbcTemplate.call(new CallableStatementCreator() {
    public CallableStatement createCallableStatement(Connection con) throws SQLException {
        CallableStatement cs = con.prepareCall("{call CountTable(?,?,?)}");
        cs.setString(1, "tableName");
        cs.setInt(3, 1);
        cs.registerOutParameter(2, Types.VARCHAR);
        cs.registerOutParameter(3, Types.INTEGER);
        return cs;
    }
}, parameters);

System.out.println(result.get("SQL"));
System.out.println(result.get("COUNT"));
```

> [!tip] 使用 `JdbcTemplate` 的存储过程调用方法，我们不用关注资源释放之类的问题，只关注相关参数和结果的处理即可。**虽然可以省却资源管理的烦恼，但使用相关回调接口使得使用 `JdbcTemplate` 进行存储过程调用并不是那么令人赏心悦目**——如果你不满意此种烦琐，那么没关系，稍后将介绍 Spring 中另一种存储过程调用方式。

**递增主键生成策略的抽象（p283）**

在为关系数据库增加数据时，**新增数据的主键生成**一直是一个需要关注的问题。对于数据主键的生成值通常有两种选择：

| 选择 | 说明 | 优劣 |
|---|---|---|
| **第一种：在数据库服务器端**，使用不同的数据库厂商提供的主键生成策略支持 | 可以**充分利用数据库的特性以及优化措施** | **可移植性比较差**，而且某些情况下可能造成数据库的过多负担 |
| **第二种：直接在应用程序的客户端**，根据某些算法生成需要的数据主键 | **可以分担服务器的负担**，而且主键的生成策略可以根据情况进行调整 | **灵活性很好，性能也可能随着系统架构的不同而有所提升** |

在设计某些应用程序的时候，出于主键生成策略的**可移植性或者性能**方面的考虑，会在应用程序客户端采用某种主键生成抽象策略，以统一的方式进行主键生成的管理。**大部分情况下，递增的主键生成策略是我们在这种情况下使用最多的主键生成策略**。现在，**Spring 对递增的主键生成策略进行了适当的抽象，针对不同的关系数据库给出了相应的主键生成实现类，帮助我们统一基于递增策略的主键生成**。

Spring 的 **`org.springframework.jdbc.support.incrementer`** 包下是针对递增主键生成策略的相关接口定义和实现类，**`org.springframework.jdbc.support.incrementer.DataFieldMaxValueIncrementer`** 是这个体系的顶层接口定义：

```java
public interface DataFieldMaxValueIncrementer {
    int nextIntValue() throws DataAccessException;
    long nextLongValue() throws DataAccessException;
    String nextStringValue() throws DataAccessException;
}
```

根据不同数据库对递增主键生成的支持，`DataFieldMaxValueIncrementer` 的相关实现类可以分为如下两类：

| 类别 | 说明 |
|---|---|
| **基于独立主键表的 `DataFieldMaxValueIncrementer`** | 依赖于**为每一个数据表单独定义的主键表**，主键表中定义的主键可以根据需要获取并递增，并且**可以设置每次获取的 `CacheSize` 以减少访问数据库资源的频度**。Spring 为 **HSQLDB** 和 **MySQL** 数据库提供的就是基于这种策略的 `DataFieldMaxValueIncrementer` 实现 |
| **基于数据库 Sequence 的 `DataFieldMaxValueIncrementer`** | 像 **DB2** 或者 **Oracle** 等数据库，数据库本身支持基于 **Sequence** 的主键生成，所以 Spring 在数据库本身的 Sequence 的基础上，为 **DB2、Oracle 和 PostgreSQL** 等支持 Sequence 的数据库，提供了基于 Sequence 的 `DataFieldMaxValueIncrementer` 实现类 |

> [!info] 建议复习原书图表：第 285 页 - 图 14-3 DataFieldMaxValueIncrementer 继承层次图 —— `DataFieldMaxValueIncrementer`（接口）→ `AbstractDataFieldMaxValueIncrementer`（抽象基类），其下分两支：`AbstractSequenceMaxValueIncrementer` 支（`DB2SequenceMaxValueIncrementer`、`OracleSequenceMaxValueIncrementer`、`PostgreSQLSequenceMaxValueIncrementer`）与独立主键表支（`HsqlMaxValueIncrementer`、`MySQLMaxValueIncrementer`）。

**基于独立主键表的 `DataFieldMaxValueIncrementer`（p286）**

`HsqlMaxValueIncrementer` 和 `MySQLMaxValueIncrementer` 继承自 `AbstractDataFieldMaxValueIncrementer`，是**依赖主键定义表**的 `DataFieldMaxValueIncrementer` 实现。要使用这两种实现，**我们需要为相应的表定义对应的主键表，以保存相应的主键值**。

还记得在第 2 章中提到的 FX News 吗？假设我们采用如下代码中的表定义来保存各种新闻内容：

```sql
CREATE TABLE fx_news (
    news_id    bigint(20)   NOT NULL,
    news_title varchar(25)  NOT NULL,
    news_body  text         NOT NULL,
    PRIMARY KEY (news_id)
)
```

`news_id` 为该表的主键。要使用 `MySQLMaxValueIncrementer`（或者 `HsqlMaxValueIncrementer`）在每次插入数据的时候为该字段生成主键值，**还需要定义对应于 `fx_news` 表的主键表**，用来计算并保持当前主键值：

```sql
CREATE TABLE fx_news_key (
    value bigint(20) NOT NULL default 0,
    PRIMARY KEY (value)
) engine=MYISAM;

insert into fx_news_key values(0);
```

> [!note] 为了减少事务开销，我们将 `fx_news_key` 主键表的引擎设置为 **MYISAM，而不是 InnoDB**。

有了这些，我们就可以在应用程序中使用 `MySQLMaxValueIncrementer` 生成递增主键，并向关系数据库插入新增数据了：

```java
DataSource dataSource = ...;
JdbcTemplate jdbcTemplate = new JdbcTemplate(dataSource);
DataFieldMaxValueIncrementer incrementer =
    new MySQLMaxValueIncrementer(dataSource, "fx_news_key", "value");
((MySQLMaxValueIncrementer) incrementer).setCacheSize(5);
jdbcTemplate.update("insert into fx_news (news_id, news_title, news_body) values (?,?,?)",
                    new Object[]{incrementer.nextLongValue(), "title", "body"});
```

> [!note] 我们需要为 `MySQLMaxValueIncrementer` 提供一个 `DataSource`，以及**对应主键表的表名和相应的列**。如果需要，我们还可以指定 **`cacheSize`**，以便每次取得多个值在本地缓存，从而减少数据库访问次数。**可以通过设置 `cacheSize` 进行本地的主键值缓存，是 `MySQLMaxValueIncrementer` 和 `HsqlMaxValueIncrementer` 比较实用的一个特色。**

通常情况下，使用 Spring 的 IoC 容器来配置相应的 `DataFieldMaxValueIncrementer` 要方便得多。这样，在整个应用程序中，那些需要递增主键生成的类，都可以很容易地获取 `DataFieldMaxValueIncrementer` 相应实现类的注入（代码清单 14-25）：

```xml
<bean id="dataSource" class="org.apache.commons.dbcp.BasicDataSource" destroy-method="close">
    <property name="url">
        <value>${jdbc.url}</value>
    </property>
    <property name="driverClassName">
        <value>${jdbc.driver}</value>
    </property>
    <property name="username">
        <value>${jdbc.username}</value>
    </property>
    <property name="password">
        <value>${jdbc.password}</value>
    </property>
</bean>

<bean id="incrementer" class="org.springframework.jdbc.support.incrementer.MySQLMaxValueIncrementer">
    <property name="dataSource" ref="dataSource"/>
    <property name="incrementerName" value="fx_news_key"/>
    <property name="columnName" value="value"/>
</bean>
<bean id="jdbcTemplate" class="org.springframework.jdbc.core.JdbcTemplate">
    <property name="dataSource" ref="dataSource"/>
</bean>
<bean id="djNewsPersister" class="..DowJonesNewsPersister">
    <property name="incrementer" ref="incrementer"/>
    <property name="jdbcTemplate" ref="jdbcTemplate"/>
</bean>
```

> [!warning] 使用容器管理的 `DataFieldMaxValueIncrementer` 需要注意一个问题
> 使用 IoC 容器来管理相应的 `DataFieldMaxValueIncrementer`，可以将系统中所有的 `DataFieldMaxValueIncrementer` 实例集中到一个配置模块中，以便于管理和使用。不过，**虽然容器中的各个 `DataFieldMaxValueIncrementer` 在系统中可以共享，但即使在系统不使用的情况下，相应的实例也不会释放，除非系统退出**。
> 所以，**对于系统资源紧张的应用来说，在合适的时机，根据需要实例化相应的 `DataFieldMaxValueIncrementer` 来使用，也不失为合适的方式**。

**基于数据库 Sequence 的 `DataFieldMaxValueIncrementer`（p287）**

对于提供了 **Sequence** 支持的数据库来说，`DataFieldMaxValueIncrementer` 实现体系专门在 `AbstractDataFieldMaxValueIncrementer` 的基础上，开辟了一个面向基于 Sequence 的 `DataFieldMaxValueIncrementer` 实现分支，以 **`AbstractSequenceMaxValueIncrementer`** 作为这个分支的统一超类。Spring 为支持 Sequence 的 DB2、Oracle 和 PostgreSQL 数据库提供了相应的 `DataFieldMaxValueIncrementer` 实现类：

- `DB2SequenceMaxValueIncrementer`
- `OracleSequenceMaxValueIncrementer`
- `PostgreSQLSequenceMaxValueIncrementer`

要使用基于 Sequence 的 `DataFieldMaxValueIncrementer`，**只要数据库中定义了相应的 Sequence 就可以**。以 Oracle 数据库为例，同样针对 `fx_news` 表，我们现在不使用主键表，而是为其定义一个 Sequence：

```sql
CREATE SEQUENCE fx_news_seq
INCREMENT BY 1
START WITH 1
NOMAXVALUE
NOCYCLE
NOCACHE;
```

之后，我们只要在构造 `OracleSequenceMaxValueIncrementer` 的时候，告知对应的 Sequence 名称即可：

```java
DataSource dataSource = ...;
JdbcTemplate jdbcTemplate = new JdbcTemplate(dataSource);
DataFieldMaxValueIncrementer incrementer =
    new OracleSequenceMaxValueIncrementer(dataSource, "fx_news_seq");
jdbcTemplate.update("insert into fx_news(news_id,news_title,news_body) values(?,?,?)",
                    new Object[]{incrementer.nextLongValue(), "title", "body"});
```

> [!warning] 与基于主键表的方式的关键差别：批量取值只能在 Sequence 定义中指定
> **如果想每次取得一批数据，那么需要在 Sequence 的定义中指定，而无法在客户端调用的时候决定是每次取一个数据还是一批数据**：
> ```sql
> CREATE SEQUENCE fx_news_seq
> INCREMENT BY 1
> START WITH 1
> NOMAXVALUE
> NOCYCLE
> CACHE 20;
> ```
> 对比：基于主键表的方式可以在客户端通过 `setCacheSize()` 决定。

当然，如果应用程序构建在 Spring 的 IoC 容器上，从基于主键表的 `DataFieldMaxValueIncrementer` 实现类变为基于 Sequence 的 `DataFieldMaxValueIncrementer` 实现类，**只是简单的配置更改而已**（代码清单 14-26）：

```xml
<bean id="dataSource" class="org.apache.commons.dbcp.BasicDataSource" destroy-method="close">
</bean>
<bean id="incrementer"
      class="org.springframework.jdbc.support.incrementer.OracleSequenceMaxValueIncrementer">
    <property name="dataSource" ref="dataSource"/>
    <property name="incrementerName" value="fx_news_seq"/>
</bean>
<bean id="djNewsPersister" class="...DowJonesNewsPersister">
    <property name="incrementer" ref="incrementer"/>
    <property name="jdbcTemplate" ref="jdbcTemplate"/>
</bean>
```

其他的 bean 定义和使用 `DataFieldMaxValueIncrementer` 的类逻辑基本不用动。

> [!note] 总之，如果需要递增的主键生成策略，**根据应用程序使用的数据库选用相应的 `DataFieldMaxValueIncrementer` 实现类即可**。如果 Spring 框架没有提供针对当前应用程序所用数据库的 `DataFieldMaxValueIncrementer` 实现类，那么不妨在 **`AbstractDataFieldMaxValueIncrementer` 或者 `AbstractSequenceMaxValueIncrementer`** 的基础上扩展一个。

**Spring 中的 LOB 类型处理（p288）**

**LOB（Large OBject）** 指的是数据库中能够存取**大量数据**的数据类型。按照存储的具体数据形式，LOB 类型通常分为 **BLOB** 和 **CLOB** 两种类型：

| 类型 | 全称 | 用途 |
|---|---|---|
| **BLOB** | Binary Large OBject | 主要用于存放**数据量比较大的二进制类型数据**，如比较大的图像、Word 文档之类的二进制文件 |
| **CLOB** | Character Large Object | 主要用于存放**数据量比较大的文本类型数据** |

> [!info] 原书脚注
> ① Oracle 9i 数据库中 LOB 类型可以存储的数据量可以高达 4GB；Oracle 10g 中 LOB 类型的容量甚至可以达到 8TB 到 128TB 之间，当然，这还要取决于数据库是如何进行配置的。
> ② 实际上，如果对 LOB 类型细分的话，具体类型要多得多，比如 Oracle 中就有 BLOB、CLOB、NCLOB、BFILE 等，其他数据库也有各种对应 LOB 的类型定义。只能说，BLOB 和 CLOB 是比较有代表性的 LOB 类型。

因为 LOB 类型针对的是大数据量数据，所以在处理数据的方式上与处理其他类型数据不同。虽然 JDBC 标准对 LOB 类型数据操作已经进行了标准化的规定，但是，**或许是历史性原因，某些数据库在处理 LOB 数据的时候，需要使用数据库特定的 API 才能处理，比如 Oracle**。通常情况下，我们的应用程序数据访问逻辑要根据后台的数据库类型进行相应的调整。

除 Oracle 之外，其他数据库在进行 LOB 字段的更新和读取的时候，与通常的字段类型没有太多差别，大都是通过 `PreparedStatement` 的相应方法设置 LOB 的值，然后通过 `ResultSet` 的相应方法获取结果集中的 LOB 数据。假设我们有如下的表定义用于存放图像文件的相关数据（以 MySQL 方式定义）：

```sql
CREATE TABLE images (
    id          int(11)      NOT NULL,
    filename    varchar(200) NOT NULL,
    entity      blob         NOT NULL,
    description text         NULL,
    PRIMARY KEY (id)
)
```

只要不是 Oracle 数据库，我们就可以如代码清单 14-27 所示，按照通常的 JDBC 操作方式对 BLOB 类型进行更新和读取：

```java
// —— 将文件数据以二进制流的形式存入 BLOB ——
File imageFile = new File("snow_image.jpg");
InputStream ins = new FileInputStream(imageFile);
Connection con = dataSource.getConnection();
PreparedStatement ps = con.prepareStatement(
    "insert into images(id,filename,entity,description) values(?,?,?,?)");
ps.setInt(1, 1);
ps.setString(2, "snow_image.jpg");
ps.setBinaryStream(3, ins, (int) imageFile.length());
ps.setString(4, "nothing to say");
ps.executeUpdate();
ps.close();
con.close();
IOUtils.closeQuietly(ins);

// —— 以二进制流的形式读取数据 ——
File imageFile = new File("snow_image_copy.jpg");
InputStream ins = null;
Connection con = dataSource.getConnection();
Statement stmt = con.createStatement();
ResultSet rs = stmt.executeQuery("select entity from images where id=1");
while (rs.next()) {
    ins = rs.getBinaryStream(1);
}
rs.close();
stmt.close();
con.close();
OutputStream ous = new FileOutputStream(imageFile);
IOUtils.write(IOUtils.toByteArray(ins), ous);
IOUtils.closeQuietly(ins);
IOUtils.closeQuietly(ous);
```

> [!note] 我们直接使用 `PreparedStatement` 的 **`setBinaryStream()`** 方法对 BLOB 类型数据进行存储，使用 `ResultSet` 的 **`getBinaryStream()`** 方法对 BLOB 数据进行读取（也可以使用针对 `Object` 和 `byte[]` 类型的 `PreparedStatement` 的 `setXXX()` 方法或者 `ResultSet` 的 `getXXX()` 方法对 BLOB 数据进行存储，更多信息请参考 JDBC 文档）。

**可是一旦使用 Oracle 数据库，麻烦就来了**——我们只能通过 Oracle 驱动程序提供的 **`oracle.sql.BLOB`** 或者 **`oracle.sql.CLOB`** 实现类对 LOB 数据进行操作，而无法通过标准的 JDBC API 进行。在 Oracle 9i 中，如果我们要同样地插入一笔数据，代码如代码清单 14-28 所示：

```java
Connection con = ...;
Statement stmt = con.createStatement();
// 1. 要插入一笔 BLOB 数据，需要先插入 empty blob 以占位
stmt.executeUpdate("insert into images (id, filename, entity, description) " +
                   "values(1, 'snow_image.jpg', empty_blob(), 'no desc')");
// 2. 取回对应记录的 BLOB 的 locator，然后通过 locator 写入数据
ResultSet rs = stmt.executeQuery("select entity from images where id=1");
rs.next();
BLOB blob = ((OracleResultSet) rs).getBLOB(1);
File imageFile = new File("snow_image.jpg");
InputStream ins = new FileInputStream(imageFile);
OutputStream ous = blob.getBinaryOutputStream();
IOUtils.write(IOUtils.toByteArray(ins), ous);
IOUtils.closeQuietly(ins);
IOUtils.closeQuietly(ous);
rs.close();
stmt.close();
con.close();
```

对于查询来说，也要通过 `oracle.sql.BLOB` 或者 `oracle.sql.CLOB` 实现类进行（代码清单 14-29）：

```java
Connection con = ...;
Statement stmt = con.createStatement();
ResultSet rs = stmt.executeQuery("select entity from images where id=1");
rs.next();
BLOB blob = ((OracleResultSet) rs).getBLOB(1);
// 使用 blob.getBinaryStream() 或者 getBytes() 方法处理结果即可
rs.close();
stmt.close();
con.close();
```

> [!note] Spring 的应对：`LobHandler`
> 鉴于对 LOB 数据处理方式的不一致性，Spring 在 **`org.springframework.jdbc.support.lob`** 包下面，提出了一套 LOB 数据处理类，**用于屏蔽各数据库驱动在处理 LOB 数据方式上的差异性**。
> **`org.springframework.jdbc.support.lob.LobHandler`** 接口是 Spring 框架得以屏蔽 LOB 数据处理差异性的核心，它只定义了对 BLOB 和 CLOB 数据的操作接口，而具体的实现则留给具体的实现类来做（代码清单 14-30）：
> ```java
> public interface LobHandler {
>     byte[] getBlobAsBytes(ResultSet rs, String columnName) throws SQLException;
>     byte[] getBlobAsBytes(ResultSet rs, int columnIndex) throws SQLException;
>     InputStream getBlobAsBinaryStream(ResultSet rs, String columnName) throws SQLException;
>     InputStream getBlobAsBinaryStream(ResultSet rs, int columnIndex) throws SQLException;
>
>     String getClobAsString(ResultSet rs, String columnName) throws SQLException;
>     String getClobAsString(ResultSet rs, int columnIndex) throws SQLException;
>     InputStream getClobAsAsciiStream(ResultSet rs, String columnName) throws SQLException;
>     InputStream getClobAsAsciiStream(ResultSet rs, int columnIndex) throws SQLException;
>     Reader getClobAsCharacterStream(ResultSet rs, String columnName) throws SQLException;
>     Reader getClobAsCharacterStream(ResultSet rs, int columnIndex) throws SQLException;
>
>     LobCreator getLobCreator();
> }
> ```

> [!note] `LobHandler` 的第二个角色：`LobCreator` 的生产工厂
> 从 `LobHandler` 定义的最后一行应该看得出来。**`LobCreator` 的职责主要在于 LOB 数据的创建**，它让我们能够以统一的方式创建 LOB 数据，我们将在**插入或者更新** LOB 数据的时候使用它。

> [!info] 建议复习原书图表：第 291 页 - 图 14-4 LobHandler 的继承关系 —— `LobHandler`（接口）→ `AbstractLobHandler`（抽象类，将同一组的重载方法其中一个的逻辑委托给另一个，例如 `getBlobAsBytes(rs, columnName)` 委托给 `getBlobAsBytes(rs, rs.findColumn(columnName))`）→ `OracleLobHandler` 与 `DefaultLobHandler`。

| 实现类 | 说明 |
|---|---|
| **`OracleLobHandler`** | 专门针对 **Oracle** 数据库的 `LobHandler` 实现，**通过 Oracle 数据库驱动的原始 API 进行 LOB 数据的操作**。因为要用到驱动程序的原始 API，所以在使用 `OracleLobHandler` 的时候，我们需要**根据情况为它提供相应的 `NativeJdbcExtractor` 实现**。比如，如果我们通过 Commons DBCP 数据库连接池管理 Oracle 数据库连接的话，那么在使用 `OracleLobHandler` 进行 LOB 数据处理之前，需要为其设置 `CommonsDbcpNativeJdbcExtractor`：<br>`java OracleLobHandler lobHandler = new OracleLobHandler(); lobHandler.setNativeJdbcExtractor(new CommonsDbcpNativeJdbcExtractor()); // 处于可以使用状态的 lobHandler` |
| **`DefaultLobHandler`** | **除了 Oracle 之外，大多数数据库**可以使用 `DefaultLobHandler` 作为它们的 `LobHandler` 实现来操作 LOB 数据。**`DefaultLobHandler` 主要通过标准的 JDBC API 来创建和访问 LOB 数据** |

> [!note] 现在，对 `images` 表的数据进行创建和访问就不会因为数据库的变动而做相应的调整了。**要调整的只是选择使用哪个 `LobHandler` 实现类而已，而通常这只需要调整一行配置即可。**

使用 `JdbcTemplate` 对 LOB 数据进行操作，我们通常使用 **`org.springframework.jdbc.core.support.AbstractLobCreatingPreparedStatementCallback`** 作为 Callback 接口，该类构造的时候接受一个 `LobHandler` 作为构造方法参数（代码清单 14-31）：

```java
final File imageFile = new File("snow_image.jpg");
final InputStream ins = new FileInputStream(imageFile);
LobHandler lobHandler = new DefaultLobHandler();
jdbcTemplate.execute("insert into images (id, filename, entity, description) values (?,?,?,?)",
    new AbstractLobCreatingPreparedStatementCallback(lobHandler) {
        @Override
        protected void setValues(PreparedStatement ps, LobCreator lobCreator)
            throws SQLException, DataAccessException {
            ps.setInt(1, 2);
            ps.setString(2, "snow_image.jpg");
            lobCreator.setBlobAsBinaryStream(ps, 3, ins, (int) imageFile.length());
            ps.setString(4, "nothing to say");
        }
    });
IOUtils.closeQuietly(ins);
```

查询数据的访问代码则看起来如代码清单 14-32 所示：

```java
final LobHandler lobHandler = new DefaultLobHandler();
InputStream ins = (InputStream) jdbcTemplate.queryForObject(
    "select entity from images where id=1", new RowMapper() {
        public Object mapRow(ResultSet rs, int row) throws SQLException {
            return lobHandler.getBlobAsBinaryStream(rs, 1);
        }
    });
// 将 LOB 数据写入文件
File imageFile = new File("snow_image_copy.jpg");
OutputStream ous = new FileOutputStream(imageFile);
IOUtils.write(IOUtils.toByteArray(ins), ous);
IOUtils.closeQuietly(ins);
IOUtils.closeQuietly(ous);
```

对于查询来说，**如果是特定于 LOB 结果的处理，通常使用 `org.springframework.jdbc.core.support.AbstractLobStreamingResultSetExtractor` 作为结果集的回调处理接口**（代码清单 14-33）：

```java
final OutputStream ous = new FileOutputStream(imageFile);
jdbcTemplate.query("select entity from images where id=1",
    new AbstractLobStreamingResultSetExtractor() {
        @Override
        protected void streamData(ResultSet rs) throws SQLException,
            IOException, DataAccessException {
            InputStream ins = lobHandler.getBlobAsBinaryStream(rs, 1);
            IOUtils.write(IOUtils.toByteArray(ins), ous);
            IOUtils.closeQuietly(ins);
        }
    });
IOUtils.closeQuietly(ous);
```

> [!tip] 现在要对读取后的数据作何处理，**直接在 `streamData` 方法中指定就可以了**。
> 如果应用程序使用 Spring 的 IoC 容器，我们可以将 `LobHandler` 的定义追加到容器的配置文件中。如果因为数据库的变动需要变换 `LobHandler` 具体实现类，那也只需做简单的配置变更。**所以，作者强烈建议使用 Spring 的 IoC 容器管理整个应用的配置和运行。**

**2. `NamedParameterJdbcTemplate`（p293）**

对于每次调用都需要动态指定查询或者更新参数的 SQL 来说，通常或者说自始至终，我们都是通过 **`?`** 作为 SQL 参数的占位符的。**有了 `NamedParameterJdbcTemplate` 的支持之后，我们就可以通过容易记忆或者更加有语义的符号来作为 SQL 中的参数占位符**。

```sql
-- 前
select count(*) from images where filename=?
-- 后
select count(*) from images where filename=:filename
```

> [!note] `:filename` 就是**命名的参数符号**（如果你用过 Ruby，是不是会觉得很熟悉呢）。

**`NamedParameterJdbcTemplate` 的功能**

```java
DataSource dataSource = ...;
NamedParameterJdbcTemplate npJdbcTemplate = new NamedParameterJdbcTemplate(dataSource);
SqlParameterSource parameterSource = new MapSqlParameterSource("filename", "snow_image.jpg");
int count = npJdbcTemplate.queryForInt(
    "select count(*) from images where filename=:filename", parameterSource);
// 根据需要处理或使用 count 结果
```

现在使用 `NamedParameterJdbcTemplate`，**不是通过 `Object[]` 数组的形式为相应占位符提供参数值，而是通过 `org.springframework.jdbc.core.namedparam.SqlParameterSource` 接口**。该接口定义有两个实现类：

| 实现类 | 说明 |
|---|---|
| **`MapSqlParameterSource`** | 持有一个 `Map` 实例，所有的命名参数符号以及它们的值都存入这个持有的 `Map` 实例中。如果 SQL 中存在不止一个命名参数符号，可以通过 `MapSqlParameterSource` 的 **`addValue(String, Object)`** 方法添加多个命名参数符号及相关值 |
| **`BeanPropertySqlParameterSource`** | 允许我们对 **bean 对象**进行封装，并使用相应的 bean 对象的**属性值**作为命名参数符号的值 |

```java
// 如果 SQL 是：
// select count(*) from images where filename=:filename and description=:description
SqlParameterSource parameterSource = new MapSqlParameterSource("filename", "snow_image.jpg");
parameterSource = parameterSource.addValue("description", "something");
npJdbcTemplate.queryForInt(SQL, parameterSource);
```

> [!note] 因为 `MapSqlParameterSource` 实际上就是对 `Map` 的一个封装，所以 `NamedParameterJdbcTemplate` **也提供了使用 `Map` 作为方法参数的重载的模板方法**，我们也可以直接使用 `Map` 来替代相应的 `SqlParameterSource` 实例（不只 `MapSqlParameterSource`）：
> ```java
> DataSource dataSource = ...;
> NamedParameterJdbcTemplate npJdbcTemplate = new NamedParameterJdbcTemplate(dataSource);
> Map parameters = new HashMap();
> parameters.put("filename", "snow_image.jpg");
> parameters.put("description", "something");
> int count = npJdbcTemplate.queryForInt(SQL, parameters);
> ```

如果 `images` 表对应的域对象（domain object）定义如代码清单 14-34 所示：

```java
public class Image {
    private int id;
    private String filename;
    private byte[] entity;
    private String description;

    public String getFilename() {
        return this.filename;
    }
    public String getDescription() {
        return this.description;
    }
    // 其他 setter/getter 方法定义
}
```

那么我们可以使用 `BeanPropertySqlParameterSource` 对其进行封装，然后作为参数传给 `NamedParameterJdbcTemplate` 进行数据访问：

```java
DataSource dataSource = ...;
NamedParameterJdbcTemplate npJdbcTemplate = new NamedParameterJdbcTemplate(dataSource);
Image image = new Image();
image.setFilename("snow_image.jpg");
image.setDescription("nothing to say");
SqlParameterSource parameterSource = new BeanPropertySqlParameterSource(image);
int count = npJdbcTemplate.queryForInt(SQL, parameterSource);
```

> [!warning] 使用 `BeanPropertySqlParameterSource` 唯一需要注意的就是，**SQL 中的命名参数符号的名称应该与 bean 对象定义的属性名称一致**。
> 当然，对于使用 `BeanPropertySqlParameterSource` 的情况，**最好是通过方法参数直接传入 bean 对象**。要是在方法内部自己构造 bean 对象，然后又通过 `BeanPropertySqlParameterSource` 进行封装，显然是有些烦琐了。

**`NamedParameterJdbcTemplate` 的实现原理（p295）**

其实，在有了 `JdbcTemplate` 的基础之后，要实现 `NamedParameterJdbcTemplate` 就容易得多了——**`NamedParameterJdbcTemplate` 只需要提供 `JdbcTemplate` 之外的特性就可以**。

- `NamedParameterJdbcTemplate` **内部持有一个 `org.springframework.jdbc.core.JdbcOperations` 实例**，而 `JdbcTemplate` 是 `JdbcOperations` 的唯一实现类，所以说**"`NamedParameterJdbcTemplate` 内部有一个 `JdbcTemplate`"** 更直接一些。顺理成章地，如果我们已经有了一个 `JdbcTemplate` 的实例，而又想构造一个 `NamedParameterJdbcTemplate`，那么除了可以传入相应的 `DataSource` 作为参数，**也可以传入现有的 `JdbcTemplate` 作为参数**：

```java
DataSource dataSource = ...;
NamedParameterJdbcTemplate npJdbcTemplate = new NamedParameterJdbcTemplate(dataSource);
// 或者已经存在一个 JdbcTemplate 实例
JdbcTemplate jdbcTemplate = ...;
NamedParameterJdbcTemplate npJdbcTemplate = new NamedParameterJdbcTemplate(jdbcTemplate);
```

- 要通过 `NamedParameterJdbcTemplate` 获取内部持有的 `JdbcTemplate` 实例，可以通过其 **`getJdbcOperations()`** 方法：
  ```java
  NamedParameterJdbcTemplate npJdbcTemplate = new NamedParameterJdbcTemplate(jdbcTemplate);
  JdbcOperations jdbcOper = npJdbcTemplate.getJdbcOperations();
  assertSame(jdbcTemplate, jdbcOper);
  ```
- `NamedParameterJdbcTemplate` 的 `getJdbcOperations()` 方法实际上是其父接口 **`org.springframework.jdbc.core.namedparam.NamedParameterJdbcOperations`** 定义的。该接口定义的一组方法接受使用命名参数符号的 SQL 和 `SqlParameterSource` 或者 `Map` 作为方法参数，而具体的实现是由 `NamedParameterJdbcTemplate` 来做的。

> [!note] 执行流程（一句话）
> `NamedParameterJdbcTemplate` 的模板方法开始执行，首先借助于 **`NamedParameterUtils`** 工具类对传入的使用了命名参数符号的 SQL 进行解析，**然后使用旧的 `?` 占位符替换掉 SQL 中相应的命名参数符号**；之后，根据替换后的 SQL 和从 `SqlParameterSource` 中解析出来的参数信息，**直接调用内部持有的 `JdbcTemplate` 实例来执行更新或者查询操作**即可。
> **基本上，`NamedParameterJdbcTemplate` 的实现就是在 `JdbcTemplate` 基础上添加了一层解析网。**

**3. `SimpleJdbcTemplate`（p295）**

`SimpleJdbcTemplate` 是 Spring 为构建在 **Java 5 或者更高版本** Java 上的应用程序提供的**更加便利的 `JdbcTemplate` 实现**。要使用 `SimpleJdbcTemplate`，需先确认你的 Java 版本是否符合要求。

> [!note] `SimpleJdbcTemplate` **集 `JdbcTemplate` 和 `NamedParameterJdbcTemplate` 的功能于一身**，并且在这二者上添加了 **Java 5 之后引入的动态参数（varargs）、自动拆箱解箱（autoboxing）和泛型（generic）** 的支持。现在，我们可以：
> - 使用**动态参数**的形式取代 `Object[]` 参数的形式；
> - 利用**自动拆箱解箱**功能避免原始类型到相应封装类型的转换；
> - 声明**强类型的返回值类型**，而不是只有 `Object`。

代码清单 14-35：

```java
DataSource dataSource = ...;
SimpleJdbcTemplate sjt = new SimpleJdbcTemplate(dataSource);
final LobHandler lobHandler = new DefaultLobHandler();
String SQL = "select * from images where filename=? and description=?";
ParameterizedRowMapper<Image> rowMapper = new ParameterizedRowMapper<Image>() {
    public Image mapRow(ResultSet rs, int row) throws SQLException {
        Image image = new Image();
        image.setId(rs.getInt(1));
        image.setFilename(rs.getString(2));
        image.setEntity(lobHandler.getBlobAsBytes(rs, 3));
        image.setDescription(rs.getString(4));
        return image;
    }
};
Image image = sjt.queryForObject(SQL, rowMapper, "snow_image.jpg", "nothing to say");
System.out.println(image.getDescription());
```

> [!note] 另外，`SimpleJdbcTemplate` 还声明了一部分模板方法，可以接受**使用命名参数符号作为占位符的 SQL** 语句以及以 `Map` 或者 `SqlParameterSource` 的形式传入的参数。**这部分模板方法会将执行逻辑委派给 `SimpleJdbcTemplate` 内部持有的 `NamedParameterJdbcTemplate` 实例**，这也就是为什么会说 `SimpleJdbcTemplate` 集 `JdbcTemplate` 和 `NamedParameterJdbcTemplate` 的功能于一身。
> 可以通过 `SimpleJdbcTemplate.getNamedParameterJdbcOperations()` 方法获得 `NamedParameterJdbcTemplate` 的实例引用，而通过 `SimpleJdbcTemplate.getJdbcOperations()` 获得 `JdbcTemplate` 的实例引用：
> ```java
> SimpleJdbcTemplate sjdbcTemplate = ...;
> NamedParameterJdbcOperations npjdbcOper = sjdbcTemplate.getNamedParameterJdbcOperations();
> JdbcOperations jdbcOper = sjdbcTemplate.getJdbcOperations();
> ```
> **从这里可以看出来，`SimpleJdbcTemplate` 的最终工作还是委派给了 `JdbcTemplate`，它本身只是在 `JdbcTemplate` 和 `NamedParameterJdbcTemplate` 基础上加了部分 Java 5 的功能修饰。**
> 如果说 `NamedParameterJdbcTemplate` 是在 `JdbcTemplate` 的基础上加了一层网，那么，**`SimpleJdbcTemplate` 则是又在 `NamedParameterJdbcTemplate` 的基础上套了另一层网而已**。

#### 14.1.4 Spring 中的 DataSource（p296）

Spring 的数据访问框架在数据库资源的管理上**全部采用 JDBC 2.0 标准之后引入的 `javax.sql.DataSource` 接口作为标准**，无论是对 JDBC 的直接访问还是各种 ORM 方案的集成，皆是如此。鉴于 `DataSource` 的重要地位，我们有必要对其做进一步的了解。

**1. DataSource 的种类**

`DataSource` 的**基本角色是 `ConnectionFactory`**，所有的数据库连接将通过 `DataSource` 接口统一管理。`DataSource` 实现类根据功能强弱可以划分为以下三类：

| 种类 | 说明 |
|---|---|
| **简单的 `DataSource` 实现** | 通常**只提供作为 `ConnectionFactory` 角色的基本功能**。更多时候，我们会使用这类 `DataSource` 实现进行**开发或者测试，而绝不会用于正式的生产环境** |
| **拥有连接缓冲池的 `DataSource` 实现** | 除了提供作为 `ConnectionFactory` 角色的基本功能之外，**内部还会通过连接缓冲池对数据库连接进行管理**。**生产环境下的 `DataSource` 全都属于这一类** |
| **支持分布式事务的 `DataSource` 实现类** | 确切地说，这一类的 `DataSource` 实现类应该是 **`javax.sql.XADataSource` 的实现类**，从 `XADataSource` 返回的数据库连接类型为 `javax.sql.XAConnection`，而 `XAConnection` 扩展了 `javax.sql.PooledConnection`，所以也可以看出来，**支持分布式事务的 `DataSource` 实现类，同样支持数据库连接的缓冲** |

**(a) 简单的 `DataSource` 实现**

Spring 在 `org.springframework.jdbc.datasource` 包下提供了如下两个简单的 `DataSource` 实现：

- **`org.springframework.jdbc.datasource.DriverManagerDataSource`** —— 顾名思义，`DriverManagerDataSource` 的提出主要是为了**替换最古老的基于 `java.sql.DriverManager` 获取连接的方式**。如果你从最初的 1.x 版本就开始使用 JDBC，那么应该还记得最初是如何进行数据库连接的（代码清单 14-36，此处忽略了异常处理）：
  ```java
  // 1. 初始化 Driver 类
  Class.forName("driverClassName", true, getClass().getClassLoader());
  // 2. 由 DriverManager 取得连接
  String jdbcUrl = ...;
  Properties connectionInfo = new Properties();
  connectionInfo.put("user", "...");
  connectionInfo.put("password", "...");
  Connection con = DriverManager.getConnection(jdbcUrl, connectionInfo);
  ```
  > [!note] 当每次向 `DriverManager` 请求一个数据库连接的时候，`DriverManager` 都会**返回一个新的数据库连接**。实际上，**`DriverManagerDataSource` 就是对这种行为以 `DataSource` 标准接口进行封装后的产物**——当每次通过 `DriverManagerDataSource` 的 `getConnection()` 方法请求连接的时候，它也会每次返回一个新的数据库连接。也就是说，**`DriverManagerDataSource` 没有提供连接缓冲池的功能，在某些情况下应该避免将其应用于生产环境。**

  我们可以通过编程的方式或者通过 Spring 的 IoC 容器来使用 `DriverManagerDataSource`，唯一要做的就是提供必要的连接信息：

  ```xml
  <bean id="dataSource"
        class="org.springframework.jdbc.datasource.DriverManagerDataSource"
        destroy-method="close">
      <property name="driverClassName" value="com.mysql.jdbc.Driver"/>
      <property name="url" value="jdbc:mysql://localhost/mysql?useUnicode=true&amp;characterEncoding=utf8"/>
      <property name="username" value="..."/>
      <property name="password" value="..."/>
  </bean>
  ```

- **`org.springframework.jdbc.datasource.SingleConnectionDataSource`** —— 是在 `DriverManagerDataSource` 的基础上构建的一个比较有意思的 `DataSource` 实现。在每次请求的时候，`DriverManagerDataSource` 都返回新的数据库连接，**而 `SingleConnectionDataSource` 则是每次都返回同一个数据库连接**——也就是说，`SingleConnectionDataSource` 只管理并返回一个数据库连接，或者可以说是，**维护一个 singleton 的 `Connection` 的 `ConnectionFactory`**。
  > [!warning] 从 `SingleConnectionDataSource` 取得的 `Connection`，**在被调用方通过 `close()` 方法关闭之后，当再次从 `SingleConnectionDataSource` 请求数据库连接时，将抛出 `SQLException`**。
  > 所以，如果我们想即使从 `SingleConnectionDataSource` 返回的 `Connection` 对象的 `close()` 方法被调用，连接也不关闭，可以通过 `SingleConnectionDataSource` 的 **`setSuppressClose(boolean)`** 方法将 `SingleConnectionDataSource` 的 **`suppressClose`** 设置为 `true`。此后，只要 `SingleConnectionDataSource` 不被销毁，那么从它那里返回的 `Connection` 对象将一直存在。
  > `SingleConnectionDataSource` 提供了多个构造方法，可以像 `DriverManagerDataSource` 那样构造，也可以**对现有的数据库连接进行封装**：
  > ```java
  > Connection availableConnection = ...;
  > SingleConnectionDataSource dataSource =
  >     new SingleConnectionDataSource(availableConnection, true);
  > ```
  > 对于**遗留系统和现有系统的集成**，这种方式或许会有意想不到的帮助。

**(b) 拥有连接缓冲池的 `DataSource` 实现（p297）**

这一类 `DataSource` 实现，除了提供作为 `ConnectionFactory` 角色的基本功能之外，内部还会通过**连接缓冲池**对数据库连接进行管理。**生产环境下的 `DataSource` 全都属于这一类**。使用数据库连接缓冲池，可以在系统启动之初就初始化一定数量的数据库连接以备用；**返回给客户端的 `Connection` 对象通过 `close()` 方法被关闭，实际上只是被返回给缓冲池，而不是真正的被关闭**——这极大地促进了数据库连接资源的复用，进而提高系统性能。

> [!note] **Jakarta Commons DBCP 和 C3P0 是这类 `DataSource` 实现中的代表**（当然，WebLogic、WebSphere、JBoss 等应用服务器提供的 `DataSource` 实现也属于这个范畴）。**我们可以在独立的应用程序（standalone application）中使用它们，而不用非要绑定到应用服务器。**

C3P0 的配置示例：

```xml
<bean id="dataSource" class="com.mchange.v2.c3p0.ComboPooledDataSource">
    <property name="driverClass" value="com.mysql.jdbc.Driver"/>
    <property name="jdbcUrl" value="${jdbc.url}"/>
    <property name="user" value="${jdbc.username}"/>
    <property name="password" value="${jdbc.password}"/>
</bean>
```

> [!note] `ComboPooledDataSource` 是 C3P0 提供的 `DataSource` 实现，除了可以指定基本的连接信息，也可以指定**初始连接数、最小连接数、最大连接数**等参数。更多的信息可以参照 C3P0 的 API 文档。

**(c) 支持分布式事务的 `DataSource` 实现类**

> [!warning] **除非应用程序确实需要分布式事务，否则，我们没有理由使用这一类的 `DataSource` 实现**，通常的拥有连接缓冲池的 `DataSource` 实现类就足够了。而且，**通常只有比较重量级的应用服务器才会提供支持分布式事务的 `DataSource`，比如 BEA 的 WebLogic 或者 IBM 的 WebSphere 等**。

> [!note] 纵观整个 `DataSource` 家族，**DBCP 和 C3P0 将是我们最常用的 `DataSource` 实现，无论开发、测试还是生产环境**。最重要的是，我们可以在 Spring 容器中很容易地配置和使用它们。

**2. DataSource 的访问方式（p298）**

我们可以在本地构造并持有相应的 `DataSource` 实现，也可以将相应的 `DataSource` 绑定到命名服务，这完全取决于当前应用程序的使用场景。不过，**`DataSource` 的位置将决定我们获取 `DataSource` 支持的不同方式**。

| 访问方式 | 说明 |
|---|---|
| **本地 `DataSource` 访问** | 如果我们在当前应用程序的上下文中构造并持有了相应的 `DataSource` 实现，那么可以通过本地的 `DataSource` 引用对其进行访问。**这将是最常用的方式，无论是在独立的应用程序中还是在应用服务器中。**只要将相应的 `DataSource` 实现类所在的 jar 包加入应用程序的 Classpath，我们就可以直接构造并访问它；**而使用 Spring 的 IoC 容器来管理本地的 `DataSource` 资源将是最为理想的方式**——只要在容器的配置文件中进行简单的配置即可，容器中任何需要该资源的对象都可以获得依赖注入。否则，或许得自己构建一个专门用于该 `DataSource` 存取的 Singleton 对象，以供相应对象调用 |
| **远程 `DataSource` 访问** | 对于各种应用服务器提供的特有的 `DataSource` 实现，或者绑定到应用服务器命名服务的独立的 `DataSource` 实现，我们需要通过 **JNDI** 对其进行访问。**对于运行于应用服务器的程序或者分布式应用来说，通过 JNDI 访问 `DataSource` 将是较为常见的方式** |

在 Spring 的 IoC 容器中，我们可以通过 **`org.springframework.jndi.JndiObjectFactoryBean`** 对这些 `DataSource` 进行访问：

```xml
<bean id="dataSource" class="org.springframework.jndi.JndiObjectFactoryBean">
    <property name="jndiName">
        <value>java:env/MyDataSource</value>
    </property>
</bean>
```

> [!note] `JndiObjectFactoryBean` 是一个 `FactoryBean` 实现，**容器中对其引用获得的将是 `getObject()` 所返回的对象，而不是 `JndiObjectFactoryBean` 本身**——在这里当然就是我们要用的 `DataSource`。

如果已经迁移到 Spring 2.x，并且使用的是基于 XSD 的配置格式，那么我们可以直接使用 **`<jndi:lookup>`** 查找应用服务器上的 `DataSource`（代码清单 14-37）：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:jee="http://www.springframework.org/schema/jee"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans-2.0.xsd
       http://www.springframework.org/schema/jee
       http://www.springframework.org/schema/jee/spring-jee-2.0.xsd">

    <jndi:lookup id="dataSource" jndi-name="java:env/MyDataSource"/>
</beans>
```

> [!note] 相对于通过直接指定 `JndiObjectFactoryBean` 来进行 JNDI 查找而言，**基于 XSD 的方式显然简洁多了**，而且所达到的效果是相同的——只不过，在使用前，**不要忘记将 `jee` 的命名空间加入配置文件**。

**3. 自定义 `DataSource` 实现（p299）**

除了可以使用现有的各种 `DataSource` 实现，Spring 在 `org.springframework.jdbc.datasource` 包下还提供了部分类帮助我们自定义实现相应的 `DataSource`（前提是**当前需求实在是比较特殊**）。

**(a) 新建 `DataSource` 实现**

要实现一个新的 `DataSource`，我们可以扩展 **`org.springframework.jdbc.datasource.AbstractDataSource`**，这是专门用于 `DataSource` 实现的扩展基类。它的一个直接实现类我们已经接触过了，就是 `DriverManagerDataSource`（而 `SingleConnectionDataSource` 则继承了 `DriverManagerDataSource`，算是 `AbstractDataSource` 的间接子类）。

在 Spring 框架中，`AbstractDataSource` 除了 `DriverManagerDataSource` 这一个直接子类外，还有一个 **`org.springframework.jdbc.datasource.lookup.AbstractRoutingDataSource`** 实现类，这个类的作用比较特殊，但某些场景下应该很有用处。

> [!note] `AbstractRoutingDataSource` **会持有一组 `DataSource`，当它的 `getConnection()` 被调用的时候，会根据条件从这组 `DataSource` 中查找符合条件的 `DataSource`，然后调用查找取得的 `DataSource` 上的 `getConnection()`**。**如果应用程序中有多个数据库，并且需要根据情况让应用程序访问不同的数据库，那么扩展并实现 `AbstractRoutingDataSource` 的一个子类将是我们的最佳选择。**
> 要扩展 `AbstractRoutingDataSource`，实际上只需要实现一个查找方法的逻辑即可：
> ```java
> protected abstract Object determineCurrentLookupKey();
> ```
> **每次 `getConnection()` 请求将被导向哪个 `DataSource`，将由这个方法的逻辑来决定。**

> [!info] 建议复习原书图表：第 300 页 - 图 14-5 AbstractRoutingDataSource 的整个场景 —— 多个目标 `DataSource` 挂在一个 `AbstractRoutingDataSource` 之下，由 `determineCurrentLookupKey()` 决定路由到哪一个。

当然，到目前为止，都是 Spring 提供的 `AbstractDataSource` 扩展类。**在我们的应用需求比较特殊，且找不到符合条件的 `DataSource` 的时候，那么也可以像 `DriverManagerDataSource` 或者 `AbstractRoutingDataSource` 那样，直接扩展 `AbstractDataSource` 来实现我们自己的 `DataSource`**。

**(b) 为现有 `DataSource` 添加新行为**

要自定义 `DataSource` 实现，除了直接扩展 `AbstractDataSource` 或者它的相关子类之外，我们还有另一个选择，那就是 **`org.springframework.jdbc.datasource.DelegatingDataSource`**。

> [!note] `DelegatingDataSource` 的作用是，它**自身持有一个其他的 `DataSource` 实例作为目标对象**，当 `getConnection()` 等方法被调用的时候，`DelegatingDataSource` 会将调用**转发（或者说委派）**给持有的这个 `DataSource` 实例。**`DelegatingDataSource` 本身在转发这些调用之前没有做任何事情**，这是没有任何意义的——**要发挥 `DelegatingDataSource` 的作用，我们在实现 `DelegatingDataSource` 子类的时候，需要覆写相应的方法，在转发方法调用之前添加相应的自定义逻辑**。这听起来像是 **AOP** 的领域了，不过，**目标对象和 Joinpoint 则是限定死的**。

在 Spring 框架中，`DelegatingDataSource` 有几个现成的实现类：

| 实现类 | 作用 |
|---|---|
| **`UserCredentialsDataSourceAdapter`** | 可以为现有的 `DataSource` **加入验证信息**。通过它的 `getConnection()` 方法获取 `Connection` 的时候，它会根据自身的 `username` 和 `password` 信息，调用自身持有的 `DataSource` 目标对象的 **`getConnection(username, password)`** 方法以获取 `Connection`。**如果没有 `username` 和 `password` 的信息，再调用没有参数的 `getConnection()`** |
| **`TransactionAwareDataSourceProxy`** | 会对一个 `DataSource` 目标对象进行封装，**所有从 `TransactionAwareDataSourceProxy` 取得的 `Connection` 将自动加入 Spring 的事务管理**（**事务管理**，详见下一部分内容）。要想加入 Spring 的事务管理，我们需要使用 `DataSourceUtils` 类进行 `Connection` 的管理（`JdbcTemplate` 内部就是这么做的），**`TransactionAwareDataSourceProxy` 内部在对 `DataSource` 目标对象的 `Connection` 管理上，也是使用 `DataSourceUtils` 进行的**。所以，**即使现在客户端使用 JDBC API 直接从 `TransactionAwareDataSourceProxy` 取得 `Connection`，该 `Connection` 也将纳入 Spring 的事务管理**——如下两种方式将产生相同的效果：<br>`java DataSource dataSource = ...; Connection con = DataSourceUtils.getConnection(dataSource); // 两种方式取得的 Connection 都可以加入 Spring 管理的事务 TransactionAwareDataSourceProxy txDataSource = new TransactionAwareDataSourceProxy(dataSource); Connection txAwareConnection = txDataSource.getConnection();` |
| **`LazyConnectionDataSourceProxy`** | 通过 `LazyConnectionDataSourceProxy` 取得的 `Connection` 对象是一个**代理对象**，该代理对象可以保证**当 `Connection` 被使用的时候才会从 `LazyConnectionDataSourceProxy` 持有的 `DataSource` 目标对象上获取** |

我们可以根据情况选用这些现成的实现类，或者决定是否要根据需求去实现自己的。

#### 14.1.5 JdbcDaoSupport（p301）

如果现在来实现一个 DAO 的话，肯定不会像原来那样使用底层的 JDBC API 来实现它了。最起码，我们会使用相应的 `DataSource` 提供数据库连接、使用 `JdbcTemplate` 进行数据库操作，基本上类似代码清单 14-38 所演示的内容：

```java
public class GenericDao implements IDaoInterface {
    private DataSource dataSource;
    private JdbcTemplate jdbcTemplate;

    public GenericDao(DataSource ds, JdbcTemplate jt) {
        this.dataSource = ds;
        this.jdbcTemplate = jt;
    }

    public void update(DomainObject obj) {
        getJdbcTemplate().update("...");
    }
    // setter 和 getter 方法定义
}
```

单个的 DAO 实现这么做是没有问题的，但**当存在多个类似的 DAO 实现的时候，我们就会考虑重构这些 DAO 实现类，将 `DataSource` 和 `JdbcTemplate` 全部提取到统一的超类中**。不过，这部分工作 Spring 已经为我们做了——它直接提供了 **`org.springframework.jdbc.core.support.JdbcDaoSupport`** 作为所有基于 JDBC 进行数据访问的 DAO 实现类的超类。所以，DAO 直接继承 `JdbcDaoSupport` 就可以：

```java
public class GenericDao extends JdbcDaoSupport implements IDaoInterface {
    public void update(DomainObject obj) {
        getJdbcTemplate().update("...");
    }
    // setter 方法定义
}
```

至此，基于 `JdbcTemplate` 方式进行数据访问的所有内容就告一段落了，我们要进入下一单元——**基于操作对象的 JDBC 使用方式**。

### 14.2 基于操作对象的 JDBC 使用方式（p302）

Spring 除了提供基于 Template 形式的 JDBC 使用方式，还**对各种数据库操作以面向对象的形式进行建模**，为我们使用 JDBC 进行数据访问提供了另一种视角。

在这种基于操作对象的 JDBC 使用方式中，**查询、更新、调用存储过程等数据访问操作，被抽象为操作对象**。这些操作对象统一定义在 **`org.springframework.jdbc.object`** 包下，以 **`org.springframework.jdbc.object.RdbmsOperation`** 作为整个操作对象体系的顶层抽象定义。

> [!info] 建议复习原书图表：第 302 页 - 图 14-6 操作对象的体系 —— `RdbmsOperation`（抽象类）→ `SqlOperation` / `SqlCall`，其中 `SqlOperation` 下分 `SqlQuery`（抽象）与 `SqlUpdate`，`SqlCall` 下为 `StoredProcedure`。

- **`RdbmsOperation` 是一个抽象类**，它提供了所有子类所需要的公共设施，包括：
  - 当前数据库操作对应的 **SQL 语句的声明**；
  - **参数列表处理**；
  - 进行底层数据库操作所必需的 **`JdbcTemplate` 实例**等。
- **所有的操作对象最终的数据访问都是通过 `JdbcTemplate` 进行的**——这一点可以让我们清楚：**实际上，基于操作对象的 JDBC 使用方式与基于 `JdbcTemplate` 的 JDBC 使用方式是统一的，只不过对待概念的视角上有所不同而已**。

根据数据访问操作，`RdbmsOperation` 分为**三个主要分支**：

| 分支 | 代表类 | 说明 |
|---|---|---|
| **查询操作对象分支** | `org.springframework.jdbc.object.SqlQuery`（抽象类） | 该分支的"首脑"，它为子类提供了各种执行数据查询操作的方法实现，**不过，查询结果的处理留给子类来实现** |
| **更新操作对象分支** | `org.springframework.jdbc.object.SqlUpdate` | 该分支的主要实现类，**它是实体类**，我们可以直接使用它进行数据库更新操作，也可以对其进行扩展，比如，在子类中提供基于强类型参数的更新方法定义 |
| **存储过程对象分支** | `org.springframework.jdbc.object.StoredProcedure`（而不是它的父类 `SqlCall`） | 因为 **`SqlCall` 的主要作用是根据调用信息构建相应的 `CallableStatementCreator`**，而 **`StoredProcedure` 在 `SqlCall` 的基础上提供了执行调用存储过程的方法定义** |

> [!note] `SqlQuery` 和 `SqlUpdate` 的父类是 **`org.springframework.jdbc.object.SqlOperation`**，该类的主要工作是**根据提供的 SQL 语句和参数列表信息，为子类 `SqlQuery` 和 `SqlUpdate` 提供相应的 `PreparedStatementCreator`**。这样，`SqlQuery` 和 `SqlUpdate` 直接根据父类提供的 `PreparedStatementCreator` 进行数据的查询和更新即可。

#### 14.2.1 基于操作对象的查询（p303）

> [!info] 建议复习原书图表：第 303 页 - 图 14-7 查询操作对象体系 —— 相对于其他操作对象定义分支来说，**查询操作对象的定义体系看起来要"繁盛"得多**：`SqlQuery` → `MappingSqlQueryWithParameters` → `MappingSqlQuery`，另有 `SqlFunction`、`UpdatableSqlQuery` 等。

**1. `MappingSqlQueryWithParameters`**

`SqlQuery` 作为 `MappingSqlQueryWithParameters` 这一分支的父类，**只定义了执行数据查询操作的各种方法，而处理查询结果的工作则留给了具体子类**——相应子类需要实现 `SqlQuery` 定义的如下抽象方法，以返回处理查询结果的 `RowMapper` 对象：

```java
protected abstract RowMapper newRowMapper(Object[] parameters, Map context);
```

`MappingSqlQueryWithParameters` 对象提供了该方法的实现，返回了 `MappingSqlQueryWithParameters` 的**内部类 `RowMapperImpl`** 的实例，作为处理查询结果所需要的 `RowMapper`（代码清单 14-39）：

```java
protected class RowMapperImpl implements RowMapper {
    private final Object[] params;
    private final Map context;

    /**
     * Use an array results. More efficient if we know how many results to expect
     */
    public RowMapperImpl(Object[] parameters, Map context) {
        this.params = parameters;
        this.context = context;
    }

    public Object mapRow(ResultSet rs, int rowNum) throws SQLException {
        return MappingSqlQueryWithParameters.this.mapRow(rs, rowNum, this.params, this.context);
    }
}
```

不过，`RowMapperImpl` 在实现 `RowMapper` 的 `mapRow` 方法的时候，将具体的处理逻辑**转发给了 `MappingSqlQueryWithParameters` 的 `mapRow` 方法**：

```java
protected abstract Object mapRow(ResultSet rs, int rowNum, Object[] parameters, Map context)
    throws SQLException;
```

所以，要使用 `MappingSqlQueryWithParameters` 进行数据查询，**我们得提供它的子类，然后实现这个 `mapRow` 方法以处理查询结果**。

代码清单 14-40（针对 `fx_news` 表的查询）：

```java
public class FXNewsQueryWithParameters extends MappingSqlQueryWithParameters {
    private static final String QUERY_SQL = "select * from fx_news where news_title = ?";

    public FXNewsQueryWithParameters(DataSource dataSource) {
        super(dataSource, QUERY_SQL);
        declareParameter(new SqlParameter(java.sql.Types.VARCHAR));
        compile();
    }

    @Override
    protected Object mapRow(ResultSet rs, int row, Object[] parameters, Map context)
        throws SQLException {
        FXNewsBean newsBean = new FXNewsBean();
        newsBean.setNewsId(rs.getString(1));
        newsBean.setNewsTitle(rs.getString(2));
        newsBean.setNewsBody(rs.getString(3));
        return newsBean;
    }
}
```

> [!note] 关于 `FXNewsQueryWithParameters` 的定义，有几点需要说明（**通常，这些点将同样应用于其他操作对象**）：
> 1. **所有的操作对象都需要一个 `DataSource` 用于访问数据库。** 底层使用 `JdbcTemplate` 进行最终的数据访问操作的事实，让操作对象需要一个 `DataSource` 变得很自然。
> 2. **在使用操作对象（`RdbmsOperation`）之前，需要调用 `compile()` 方法对操作对象所必需的各种参数进行检查和设置，只有 `compile()` 通过之后，当前操作对象才可以使用。** 所以，我们在 `FXNewsQueryWithParameters` 的构造方法最后调用了 `compile()` 方法，这样 `FXNewsQueryWithParameters` 一旦构造完成即可付诸使用。
> 3. **`declareParameter()` 方法用于为操作对象指明所对应的 SQL 语句中各种参数类型**，该方法接受 `org.springframework.jdbc.core.SqlParameter` 及其子类作为参数。因为 SQL 中有 `news_title` 这一参数，所以我们使用 `declareParameter()` 告知操作对象这一参数的相关信息。
>    > [!warning] **`declareParameter()` 必须在 `compile()` 之前进行。**
> 4. 使用 `mapRow` 方法与结合使用 `JdbcTemplate` 和 `RowMapper` 处理查询结果没有太大区别，唯一需要关注的是最后两个方法参数（见下）。

要使用 `FXNewsQueryWithParameters`，我们只需要为它提供一个 `DataSource`，剩下的就是取得查询结果进行处理：

```java
DataSource dataSource = ...;   // DBCP 或者 C3P0 或者其他数据源实现
FXNewsQueryWithParameters query = new FXNewsQueryWithParameters(dataSource);
List news = query.execute("FX Market Rocks");
for (int i = 0, size = news.size(); i < size; i++) {
    FXNewsBean bean = (FXNewsBean) news.get(i);
    System.out.println(bean);
}
```

> [!note] 如果多个 DAO 都需要用到 `FXNewsQueryWithParameters` 所提供的查询逻辑的话，我们可以将同一个 `FXNewsQueryWithParameters` 实例分别注入这些需要的对象中——**`compile()` 后的 `FXNewsQueryWithParameters` 是线程安全的**。

**回头看一下 `mapRow` 方法的最后两个参数：**

| 参数 | 说明 |
|---|---|
| **`Object[] parameters`** | 调用 `execute` 方法或者其他查询方法所传入的**参数值列表**。比如我们在上面调用 `execute` 方法的时候传入了一个参数值 `"FX Market Rocks"`，那么就可以通过 `parameters` 获取这个值——我们在 `mapRow` 中查看 `parameters[0]`，对应的应该就是 `"FX Market Rocks"`。（不过，处理查询结果的时候，好像很少要用到 SQL 对应的参数值吧？） |
| **`Map context`** | 对于查询操作对象所定义的查询方法来说，**每组查询方法通常对应一个可以传入 `Map` 作为参数的重载方法**：<br>`java List execute(Object[] params) List execute(Object[] params, Map context) Object findObject(String p1) Object findObject(String p1, Map context)`<br>该参数的作用在于，**可以为查询结果的处理传入更多信息**。我们可以在 `mapRow` 方法中使用这些传入的信息对查询结果进行某些处理 |

代码清单 14-41、14-42（用 `context` 传入新闻标题前缀）：

```java
FXNewsQueryWithParameters query = new FXNewsQueryWithParameters(dataSource);
Map context = new HashMap();
context.put("PREFIX", "FX");
List news = query.execute("title", context);
for (int i = 0, size = news.size(); i < size; i++) {
    FXNewsBean bean = (FXNewsBean) news.get(i);
    System.out.println(bean);
}
```

```java
@Override
protected Object mapRow(ResultSet rs, int row, Object[] parameters, Map context)
    throws SQLException {
    String prefix = (String) context.get("PREFIX");
    FXNewsBean newsBean = new FXNewsBean();
    newsBean.setNewsId(rs.getString(1));
    newsBean.setNewsTitle(prefix + rs.getString(2));
    newsBean.setNewsBody(rs.getString(3));
    return newsBean;
}
```

> [!note] 当然，`context` 传入的信息并不限于简单的字符串前缀，这要根据当前的应用场景来决定。
> 可以看出，**`mapRow` 方法的最后两个参数在日常开发中并非经常用到**，因此，Spring 框架给出了 `MappingSqlQueryWithParameters` 的另一个子类，即 **`MappingSqlQuery`**。

**2. `MappingSqlQuery`（p307）**

`MappingSqlQuery` 继承了 `MappingSqlQueryWithParameters`，然后实现了 `MappingSqlQueryWithParameters` 拥有 4 个参数的 `mapRow` 方法，实现的方法逻辑如下所示：

```java
protected final Object mapRow(ResultSet rs, int rowNum, Object[] parameters, Map context)
    throws SQLException {
    return mapRow(rs, rowNum);
}
```

`MappingSqlQuery` 对该方法的实现，实际上只是**去掉了最后的两个方法参数**，然后又重新为子类公开了**只有前两个方法参数的 `mapRow` 方法**：

```java
protected abstract Object mapRow(ResultSet rs, int rowNum) throws SQLException;
```

这样，要通过扩展 `MappingSqlQuery` 进行数据查询的话，只需要实现拥有两个参数的 `mapRow` 方法就可以。定义同样的查询，使用 `MappingSqlQuery` 进行查询对象定义的话，看起来如代码清单 14-43 所示：

```java
public class FXNewsQuery extends MappingSqlQuery {
    private static final String QUERY_SQL = "select * from fx_news where news_title = ?";

    public FXNewsQuery(DataSource dataSource) {
        super(dataSource, QUERY_SQL);
        declareParameter(new SqlParameter(Types.VARCHAR));
        compile();
    }

    @Override
    protected Object mapRow(ResultSet rs, int row) throws SQLException {
        FXNewsBean newsBean = new FXNewsBean();
        newsBean.setNewsId(rs.getString(1));
        newsBean.setNewsTitle(rs.getString(2));
        newsBean.setNewsBody(rs.getString(3));
        return newsBean;
    }
}
```

> [!note] 除了要实现的 `mapRow` 方法不同，与直接继承 `MappingSqlQueryWithParameters` 并无二致。至于怎么使用这个 `FXNewsQuery`，与 `FXNewsQueryWithParameters` 的使用简直是一模一样的。
> **通过继承 `MappingSqlQuery` 实现查询操作对象，与结合 `RowMapper` 使用 `JdbcTemplate` 实际上应该是对等的，所以，如果在结果集的处理上没有其他附加条件的话，`MappingSqlQuery` 将是我们最经常使用的查询操作对象实现了。**

**3. `SqlFunction`（p307）**

`SqlFunction` 是**职责更加专一**的查询操作对象，它负责的是**只返回一行并且一列的查询结果的查询**。`SqlFunction` 本身的目的就是为了调用只返回单一查询结果的简单查询，比如 `select count(*) from fx_news` 或者 `select sysdate from dual`。

> [!note] 其他的 `SqlQuery` 子类都是抽象类，**`SqlFunction` 本身则为实体类**，我们可以直接实例化 `SqlFunction` 并调用相应的查询方法。

代码清单 14-44：

```java
DataSource dataSource = ...;   // DBCP 或者 C3P0 或者其他数据源实现
SqlFunction function = new SqlFunction(dataSource, "select count(*) from fx_news");
function.compile();
int count = function.run();
// 或者
SqlFunction f = new SqlFunction(dataSource, "select current_timestamp() from fx_news limit 1");
f.compile();
Object currentTime = f.runGeneric();
assertTrue(currentTime instanceof java.sql.Timestamp);
```

- `SqlFunction` 的 **`run()`** 方法返回 **`int`** 型结果，**`runGeneric()`** 方法返回 **`Object`** 型结果，二者都可以接收参数。
- 因为 `SqlFunction` 同样属于 `RdbmsOperation`，所以使用之前，**不要忘记调用它的 `compile()` 方法**。

**4. `UpdatableSqlQuery`（p308）**

`UpdatableSqlQuery` 主要对应**可更新结果集**的查询。通过它，我们可以**对查询后的结果进行更新操作**。

> [!note] 通常情况下，如果数据库中的某些数据需要统一的更新，我们可以将这些数据查询出来，然后再分批更新回数据库。不过，**既然我们的主要目的是更新，而查询的结果是次要的，那么可以在可更新结果集上进行类似操作**，而 `UpdatableSqlQuery` 就是为此而生。

要使用 `UpdatableSqlQuery`，只需要继承它，然后实现 `updateRow` 方法即可：

```java
protected abstract Object updateRow(ResultSet rs, int rowNum, Map context) throws SQLException;
```

假设我们要将 `fx_news` 中所有新闻标题的首字母全部变为大写，那么我们可以有类似代码清单 14-45 的 `UpdatableSqlQuery` 实现类：

```java
public class CapitalTitleUpdateableSqlQuery extends UpdatableSqlQuery {
    public CapitalTitleUpdateableSqlQuery(DataSource dataSource, String sql) {
        super(dataSource, sql);
        compile();
    }

    @Override
    protected Object updateRow(ResultSet rs, int row, Map context) throws SQLException {
        String title = rs.getString("news_title");
        rs.updateString("news_title", StringUtils.capitalize(title));
        return null;
    }
}
```

使用该实现类与使用其他的 `SqlQuery` 类似，只不过**现在的查询结果对于我们来说已经没有太大用处了**：

```java
DataSource dataSource = ...;   // DBCP 或者 C3P0 或者其他数据源实现
String sql = "select * from fx_news";
CapitalTitleUpdateableSqlQuery updatableQuery =
    new CapitalTitleUpdateableSqlQuery(dataSource, sql);
updatableQuery.execute();
```

> [!note] 可能你也注意到了，`updateRow` 方法最后一个参数为 `Map context`，**它的作用与我们在讲解 `MappingSqlQueryWithParameters` 的 `mapRow` 方法的时候所提到的最后一个参数是一样的**。在我们使用可更新结果集对查询结果进行更新的过程中，**如果需要某些外部信息的话，我们可以在调用 `UpdatableSqlQuery` 数据访问操作方法的时候通过 `Map` 传入，而在 `updateRow` 方法中通过 `Map context` 参数取得**。

**5. 基于操作对象的 LOB 查询（p309）**

在讲解 `JdbcTemplate` 的时候，我们讲解了如何使用 `JdbcTemplate` 对 LOB 型数据进行查询。现在，我们要说的是**使用查询操作对象进行 LOB 型数据的查询**。

> [!note] **实际上，不管是使用 `JdbcTemplate` 还是使用查询操作对象，LOB 数据都是由具体的 `LobHandler` 来处理的**。要在查询操作对象中对 LOB 型的查询结果进行处理，**只要为具体的查询操作对象提供相应的 `LobHandler` 就行了**。

同样是对 `images` 表进行查询，使用 `LobHandler` 处理 LOB 数据的查询操作对象如代码清单 14-46 所示：

```java
public class LobHandlingSqlQuery extends MappingSqlQuery {
    private static final String SQL = "select * from images where id=?";
    private LobHandler lobHandler = new DefaultLobHandler();

    public LobHandlingSqlQuery(DataSource dataSource) {
        setDataSource(dataSource);
        setSql(SQL);
        declareParameter(new SqlParameter(Types.INTEGER));
        compile();
    }

    @Override
    protected Object mapRow(ResultSet rs, int row) throws SQLException {
        Image image = new Image();
        image.setId(rs.getInt(1));
        image.setFilename(rs.getString(2));
        image.setEntity(lobHandler.getBlobAsBytes(rs, 3));
        image.setDescription(rs.getString(4));
        return image;
    }

    public LobHandler getLobHandler() {
        return lobHandler;
    }
    public void setLobHandler(LobHandler lobHandler) {
        this.lobHandler = lobHandler;
    }
}
```

> [!note] 当前的查询操作对象 `LobHandlingSqlQuery` 扩展了 `MappingSqlQuery`；根据具体应用情况，**我们同样可以扩展其他 `SqlQuery` 类**。在 `LobHandlingSqlQuery` 中，我们使用 `LobHandler` 将 BLOB 型的图像文件数据以 `byte[]` 的形式取得，供查询调用方处理。

```java
LobHandlingSqlQuery lobQuery = new LobHandlingSqlQuery(dataSource);
List images = lobQuery.execute(1);
Image image = (Image) images.get(0);
FileUtils.writeByteArrayToFile(new File(image.getFilename()), image.getEntity());
```

（在这里，我们是将从数据库中取得的、转换为 `byte[]` 的 BLOB 数据写入了文件系统。）

#### 14.2.2 基于操作对象的更新（p310）

Spring 提供的用于更新的操作对象主要有两个，即 **`SqlUpdate`** 和 **`BatchSqlUpdate`**，前者主要用于基本的更新操作，后者则主要用于进行批量更新操作。

**1. `SqlUpdate`**

`SqlUpdate` 与 `SqlQuery` 同样继承自 `SqlOperation`，所以**它的所有的更新操作全部基于 `SqlOperation` 父类所返回的 `PreparedStatementCreator` 进行**。

`SqlUpdate` 是**实体类**，我们可以直接使用它进行数据更新，而不用必须继承它然后通过子类来使用：

```java
String updateSql = "update fx_news set news_title=? where news_id=?";
SqlUpdate sqlUpdate = new SqlUpdate(dataSource, updateSql);
sqlUpdate.declareParameter(new SqlParameter(Types.VARCHAR));
sqlUpdate.declareParameter(new SqlParameter(Types.INTEGER));
sqlUpdate.compile();
int affectedRows = sqlUpdate.update(new Object[]{"New Title", new Integer(1)});
```

> [!warning] 直接使用 `SqlUpdate` 需要注意的就是，每次我们都需要根据情况，通过 `declareParameter` 声明相应的 SQL 占位符参数，并且最后，**不要忘了最主要的，一定要在调用 `compile` 方法之后，才可以调用相应的 `update` 方法进行数据更新操作**。

除了直接使用 `SqlUpdate` 进行数据更新，我们也可以通过继承的方式来使用它，这样我们可以得到的好处有如下几点：

- **封装具体的更新操作**，将初始化 `SqlUpdate` 的各个步骤统一到一处管理，避免遗漏（通常，`declareParameter` 和 `compile` 方法在直接使用的时候难免出现遗漏的情况）。
- **提供强类型参数的更新操作方法**，以取代弱类型参数的更新方法，进一步强化调用方与被调用方的契约关系。

代码清单 14-47：

```java
public class NewsTitleSqlUpdate extends SqlUpdate {
    private static final String TITLE_UPDATE_SQL =
        "update fx_news set news_title=? where news_id=?";

    public NewsTitleSqlUpdate(DataSource dataSource) {
        super(dataSource, TITLE_UPDATE_SQL);
        declareParameter(new SqlParameter(Types.VARCHAR));
        declareParameter(new SqlParameter(Types.INTEGER));
        compile();
    }

    public int updateTitleById(String newTitle, int id) {
        return update(new Object[]{newTitle, new Integer(id)});
    }
}
```

而现在对于调用方来说，使用 `NewsTitleSqlUpdate` 进行数据更新要比直接使用 `SqlUpdate` 简洁得多：

```java
NewsTitleSqlUpdate update = new NewsTitleSqlUpdate(dataSource);
int affectedRows = update.updateTitleById("new title", 1);
```

> [!tip] 是直接使用 `SqlUpdate` 还是子类化后再使用，完全可以根据应用的具体情况来决定
> **如果某个更新操作的可重用性很强，那么针对该更新操作，子类化 `SqlUpdate` 后再使用比较合适。而如果某个更新操作在很少的场景用到，那么直接使用 `SqlUpdate` 则比较合适。**

**2. `BatchSqlUpdate`（p312）**

在 Spring 中，除了使用 `JdbcTemplate` 进行数据的批量更新之外，**`BatchSqlUpdate` 为我们提供了另一种选择**。`BatchSqlUpdate` 底层也是 `JdbcTemplate` 结合 `BatchPreparedStatementSetter` 进行批量更新，没有更多的奥秘。

`BatchSqlUpdate` 同 `SqlUpdate` 一样也是**实体类**，所以我们可以直接使用它。如果我们要将获得的新闻条目批量更新到数据库，那么可以使用代码清单 14-48 所示的代码进行：

```java
public void batchInsertFXNews(List<FXNewsBean> newsList) {
    BatchSqlUpdate batchUpdate = new BatchSqlUpdate(dataSource);
    batchUpdate.setSql("INSERT INTO fx_news(news_id, news_title, news_body) VALUES(?, ?, ?)");
    batchUpdate.declareParameter(new SqlParameter(Types.BIGINT));
    batchUpdate.declareParameter(new SqlParameter(Types.VARCHAR));
    batchUpdate.declareParameter(new SqlParameter(Types.LONGVARCHAR));
    batchUpdate.compile();

    for (FXNewsBean bean : newsList) {
        batchUpdate.update(new Object[]{bean.getNewsId(), bean.getNewsTitle(), bean.getNewsBody()});
    }
    batchUpdate.flush();
}
```

> [!note] `BatchSqlUpdate` 的"货车"比喻（务必记住）
> 我们使用 `BatchSqlUpdate` 的 `update` 方法将数据添加到**批量更新的队列**中，**当队列数量等于 `batchSize` 的时候，将会自动触发批量更新操作**，否则，数据只是被添加到更新队列而已。所以，**最后需要调用 `flush()` 方法以确保所有的记录都更新到数据库**。
> 从这个角度来看，`BatchSqlUpdate` 就像货车一样，**货物装满即发车**（数据量达到 `batchSize`，就进行批量更新）；当最后就剩下一点儿货物的时候，因为没有再多的货物可装载了，同样也得发这最后一趟——**`flush()` 方法就是这最后一趟车**，确保即使数据量没有达到规定的 `batchSize`，剩下的数据也得更新到数据库中。
> 我们可以通过 **`setBatchSize(int)`** 方法对 `batchSize` 进行调整，**默认为 5000**，只有当默认值不足以满足应用的批量更新性能要求的时候，才有必要对该数值进行调优。另外，与 `SqlUpdate` 的使用一样，如果感觉直接使用 `BatchSqlUpdate` 过于烦琐的话，我们也可以通过扩展它对其进行封装。

**基于操作对象的 LOB 更新（p312）**

借助于 `LobHandler`，我们同样可以使用更新操作对象对 LOB 型数据进行更新操作。假设数据库中存放在 `images` 表的数据，对应某个文件名的图片文件需要替换，我们就可以提供一个支持 LOB 数据更新的 `SqlUpdate`，对旧有的图片数据进行更新替换（代码清单 14-49）：

```java
public class ImageLobDataUpdate extends SqlUpdate {
    private static final String SQL = "update images set entity=? where filename=?";
    private LobHandler lobHandler = new DefaultLobHandler();

    public ImageLobDataUpdate(DataSource dataSource) {
        super(dataSource, SQL);
        declareParameter(new SqlParameter(Types.BLOB));
        declareParameter(new SqlParameter(Types.VARCHAR));
        compile();
    }

    public int replaceImageData(String filename, File imageFile) throws IOException {
        InputStream ins = null;
        try {
            ins = new FileInputStream(imageFile);
            SqlLobValue lobValue = new SqlLobValue((int) imageFile.length(), getLobHandler());
            return update(new Object[]{lobValue, filename});
        }
        finally {
            IOUtils.closeQuietly(ins);
        }
    }

    public LobHandler getLobHandler() {
        return lobHandler;
    }
    public void setLobHandler(LobHandler lobHandler) {
        this.lobHandler = lobHandler;
    }
}
```

> [!note] 关于 `ImageLobDataUpdate` 的三点说明
> 1. 要对 LOB 数据进行处理，我们需要一个 `LobHandler`，所以我们一开始就声明了一个 `LobHandler`，**默认情况下是采用 `DefaultLobHandler`，但如果数据库是 Oracle，那么可以通过 `setLobHandler` 替换掉默认的 `LobHandler`**。
> 2. 因为我们要更新的 `entity` 字段是 BLOB 型，所以我们在使用 `declareParameter` 声明 SQL 中相应占位符参数的类型的时候，采用的是 **`java.sql.Types.BLOB`**：
>    ```java
>    declareParameter(new SqlParameter(Types.BLOB));
>    ```
>    其他的 LOB 类型处理需要根据具体应用场景进行调整。
> 3. 在更新操作对象中，要为 LOB 型占位符参数提供参数值，需要使用 **`org.springframework.jdbc.core.support.SqlLobValue`**。**`SqlLobValue` 将使用给定的 `LobHandler` 对具体的 LOB 数据进行处理**（`SqlLobValue` 的 Javadoc 中同样有结合 `SqlLobValue` 和 `JdbcTemplate` 进行 LOB 数据更新的示例）。

有了 `ImageLobDataUpdate`，剩下我们做的就是提供要替换的图片文件，指定要对数据库中哪个文件名对应的数据进行更新替换：

```java
ImageLobDataUpdate update = new ImageLobDataUpdate(dataSource);
update.replaceImageData("snow_image.jpg", new File("..."));
```

#### 14.2.3 基于操作对象的存储过程调用（p313）

在讲解 `JdbcTemplate` 的时候，我们介绍过如何使用 `JdbcTemplate` 和相应的 Callback 接口来调用存储过程。**现在，我们可以将 `JdbcTemplate` 和那些 Callback 接口放在脑后，因为专门针对存储过程调用的操作对象为我们带来了更便捷的方式。**

**`StoredProcedure`**

`org.springframework.jdbc.object.StoredProcedure` 是对应存储过程调用的操作对象，它**通过其父类 `org.springframework.jdbc.object.SqlCall` 获得相应的底层 API 支持（`CallableStatementCreator`）**，然后在此基础上构建了调用存储过程的执行方法。

`StoredProcedure` 是**抽象类**，所以需要实现相应子类，以封装对特定存储过程的调用。代码清单 14-50（对应前面定义的 `CountTable` 存储过程）：

```java
public class CountTableStoredProcedure extends StoredProcedure {
    private static final String PROCEDURE_NAME = "CountTable";
    public static final String IN_PARAMETER_NAME = "tableName";
    public static final String OUT_PARAMETER_NAME = "sqlStr";
    public static final String INOUT_PARAMETER_NAME = "v";

    public CountTableStoredProcedure(DataSource dataSource) {
        super(dataSource, PROCEDURE_NAME);
        // if setFunction(true);
        declareParameter(new SqlParameter(IN_PARAMETER_NAME, Types.VARCHAR));
        declareParameter(new SqlOutParameter(OUT_PARAMETER_NAME, Types.VARCHAR));
        declareParameter(new SqlInOutParameter(INOUT_PARAMETER_NAME, Types.INTEGER));
        compile();
    }

    public CountTableResult doCountTable(String tableName, Integer v) {
        Map paraMap = new HashMap();
        paraMap.put(IN_PARAMETER_NAME, tableName);
        paraMap.put(INOUT_PARAMETER_NAME, v);
        Map resultMap = execute(paraMap);
        CountTableResult result = new CountTableResult();
        result.setSql((String) resultMap.get(OUT_PARAMETER_NAME));
        result.setCount((Integer) resultMap.get(INOUT_PARAMETER_NAME));
        return result;
    }
}
```

> [!note] 该存储过程操作对象有四个细节必须关注
> 1. **存储过程操作对象对应的 SQL 是存储过程的名称，而不是真正意义上的 SQL 语句。** 当调用 `compile` 方法的时候，`StoredProcedure` 的父类 `SqlCall` 会根据提供的存储过程名称，**拼装真正意义上的、符合 SQL92 标准的存储过程调用语句**，类似于 `{ call CountTable(?,?,?) }` 的形式。
>    （因为我们的 `CountTableStoredProcedure` 只针对 `CountTable` 存储过程调用，所以该存储过程的名称在类一开始就声明为常量。如果有多个存储过程的参数顺序相同、结果处理也一样的话，我们也可以将存储过程的名称声明为变量，这完全要取决于具体的应用场景。）
> 2. **在构造方法中，我们将 `setFunction(true);` 注释掉了，因为我们调用的 `CountTable` 不是一个 Function。** 如果要调用的存储过程类型为 **Function** 的话，我们需要通过该方法将 `function` 的值设置为 `true`，以告知 `StoredProcedure` 在处理调用的时候区别对待。
> 3. **在 `compile` 之前通过 `declareParameter` 声明参数，这几乎是雷打不动的惯例**。不过，在 `StoredProcedure` 中使用 `declareParameter` 的时候却要有所注意：
>    - **随着存储过程参数类型为 `IN`、`OUT` 和 `INOUT` 的类型差异，`declareParameter` 接受的参数类型也应该对应 `SqlParameter`、`SqlOutParameter` 和 `SqlInOutParameter`**；
>    - **`SqlParameter`、`SqlOutParameter` 和 `SqlInOutParameter` 的相应实例在构造的时候，必须指定对应的参数名称**——因为在调用存储过程的时候，**需要根据名称传入参数，更需要根据名称取得调用结果**。
> 4. `StoredProcedure` 提供了 `execute` 方法执行存储过程调用，**允许通过 `Map` 的形式传入调用所需要的 `IN` 或者 `INOUT` 类型的参数值**，所以，在构建参数 Map 的时候，**该 map 中的键应该与调用 `declareParameter` 方法声明的参数名称相同**。另外，`execute` 执行后返回的结果也是 `Map` 形式，**从该结果 Map 中取得具体的结果值的时候，也是通过 `declareParameter` 中声明的 OUT/INOUT 参数名作为键来获取的**——所以，这就是我们将各个参数的名称在类定义的开始声明为常量的原因：
>    ```java
>    public static final String IN_PARAMETER_NAME = "tableName";
>    public static final String OUT_PARAMETER_NAME = "sqlStr";
>    public static final String INOUT_PARAMETER_NAME = "v";
>    ```
>    **无论是输入参数 Map 还是输出参数结果对应的 Map，它们中的键应该与通过 `declareParameter` 方法声明的参数名称一一对应。**

> [!note] 通过扩展 `StoredProcedure`，不但**封装了参数的声明和结果的提取**，还**为调用方提供了强类型的调用方法**——现在，调用方可以通过 `doCountTable` 方法的强类型参数声明传入参数值，并取得强类型的 `CountTableResult` 对象作为结果，而不是泛泛的一个 `Map`。
> 对于存储过程的调用者来说，它们的代码现在可以简洁到两行代码：
> ```java
> // DataSource dataSource = ...;
> CountTableStoredProcedure storedProcedure = new CountTableStoredProcedure(dataSource);
> CountTableResult result = storedProcedure.doCountTable("tableName", 1);
> ```

> [!note] `StoredProcedure` 提供了**两个 `execute` 方法**执行存储过程的调用：一个就是我们刚才使用的**通过 `Map` 提供输入参数**的 `execute` 方法，另一个则是**使用 `ParameterMapper` 类型提供输入参数**的 `execute` 方法。
> **为什么要提供这个使用 `ParameterMapper` 类型提供输入参数的 `execute` 方法呢？**
> **`ParameterMapper` 定义的 callback 方法公开了相应的 `Connection`。** 如果说在构造输入参数列表的时候必须用到 `Connection` 的话，`ParameterMapper` 恰好可以提供支持。比如，**Oracle 中定义的存储过程接收数组类型作为参数，而在 Oracle 中，只能通过 `oracle.sql.ARRAY` 和相应的 `oracle.sql.ArrayDescriptor` 来定义数组类型的参数，而 `ARRAY` 和 `ArrayDescriptor` 都需要用到相应的 `Connection` 进行构造**。所以，对于 Oracle 中需要使用数组传入参数的存储过程来说，我们可以通过与代码清单 14-51 类似的代码进行调用：
> ```java
> public class OracleStoredProcedure {
>     public Map call(...) {
>         ParameterMapper paramMapper = new ParameterMapper() {
>             public Map createMap(Connection connection) throws SQLException {
>                 Map inMap = new HashMap();
>                 Integer[] params = new Integer[]{new Integer(1), new Integer(2)};
>                 ArrayDescriptor desc = new ArrayDescriptor("Numbers", connection);
>                 ARRAY nums = new ARRAY(desc, connection, params);
>                 inMap.put("ArrayParameterName", nums);
>                 // ...
>                 return inMap;
>             }
>         };
>         return execute(paramMapper);
>     }
> }
> ```
> 当然，`CountTableStoredProcedure` 在调用存储过程的时候也可以使用 `ParameterMapper` 传入相应的调用参数。只不过，**`ParameterMapper` 的 `createMap` 方法公开的 `Connection` 对于我们来说没有太大用处**。

> [!info] 补充
> 有关通过 `StoredProcedure` 调用存储过程的更多信息，尤其是对 Oracle 数据库的存储过程的调用，可以参考 *Professional Java Development with the Spring Framework* 一书，其中提到了 `StoredProcedure` 的更多特性；另外，Spring 的 support 论坛中也有更多相关内容。

#### 14.3 小结（p316）

JDBC 在 Java 平台上的数据访问领域一直占据重要地位，但在日常的开发过程中，糟糕的实践方式让 JDBC 的使用多少有些声名狼藉。Spring 框架针对 JDBC API 在日常使用中暴露出来的种种问题，提供了一套有针对性的最佳实践方式，**包括基于 `JdbcTemplate` 和基于操作对象的实践方式**。

本章讲述了 Spring 框架提供的两种 JDBC API 的最佳实践方式，并详尽阐述了这两种最佳实践方式的实现原理和使用方式。

> [!note] 不过，要访问数据，JDBC 并非唯一的选择。在 ORM 如此盛行的年代，不提及 Java 平台上强大的 ORM 家族，或许有些说不过去。接下来，我们就一起来看一下 Spring 框架是如何为现有的各种 ORM 解决方案提供封装和集成的。

> [!question] 第 14 章自测清单
> 1. `JdbcTemplate` 主要关注哪两件事情？为什么它**不是**抽象类（引入 Callback 的意义）？
> 2. `JdbcTemplate` 的四组模板方法分别是面向哪些 API 的？为什么应避免直接使用面向 `Connection` 的模板方法？
> 3. `JdbcTemplate` 为什么用 `DataSourceUtils.getConnection()` 而不是 `dataSource.getConnection()`？
> 4. `NativeJdbcExtractor` 解决什么问题？Spring 默认提供了哪几个实现？
> 5. `applyStatementSettings()` 能控制哪三个属性？
> 6. `SQLExceptionTranslator` 有哪两个主要实现？各自依据什么转译？**默认使用哪一个**？
> 7. `SQLErrorCodeSQLExceptionTranslator` 的转译流程分哪 4 步？自定义异常转译有哪两个插入点？
> 8. 三种查询回调接口 `ResultSetExtractor` / `RowCallbackHandler` / `RowMapper` 各自的返回值与职责差别？`RowMapper` 背后由哪个类驱动？
> 9. `NamedParameterJdbcTemplate` 的实现原理（一句话）？`SimpleJdbcTemplate` 又是什么关系？
> 10. Spring 中 `DataSource` 有哪三大类？`DriverManagerDataSource` 与 `SingleConnectionDataSource` 的差别？`suppressClose` 的作用？
> 11. `AbstractRoutingDataSource` 只需实现哪个方法？`DelegatingDataSource` 的三个现成实现类各解决什么问题？
> 12. 基于操作对象的 JDBC 使用方式中，`RdbmsOperation` 分哪三个分支？使用操作对象前必须调用什么方法？`declareParameter` 与 `compile` 的顺序？
> 13. `MappingSqlQueryWithParameters` 与 `MappingSqlQuery` 的差别？`UpdatableSqlQuery` 要实现哪个方法？
> 14. `BatchSqlUpdate` 的 `batchSize` 默认值是多少？为什么最后必须调用 `flush()`？
> 15. 用 `StoredProcedure` 调用存储过程时，`declareParameter` 要根据 IN/OUT/INOUT 分别使用哪三个类？参数 Map 的键从哪里来？

---

## 第 15 章 Spring 对各种 ORM 的集成（p317）

> [!abstract] Spring 对当前各种流行的 ORM 解决方案的集成主要体现在以下几个方面
> 1. **统一的资源管理方式。** 因为在使用各种 ORM 过程中，都会遇到与 JDBC 相似的资源管理问题，所以 Spring 框架**以一致的方式，封装了各种使用 ORM 的功能**，从而确保在整个 Spring 框架中，**不管是使用 JDBC 还是使用 ORM，它们的使用方式以及资源管理方式都是统一的**。
> 2. **特定于 ORM 的数据访问异常到 Spring 统一异常体系的转译。** 为了能够让客户端只关注这个异常体系，而不用过多关注当前应用使用的是何种特定的数据访问技术，Spring 在集成各种 ORM 解决方案的时候，**自然要转译它们特定的数据访问异常，并纳入 Spring 统一的异常层次体系之下**（**DataAccessException**）。
> 3. **统一的数据访问事务管理及控制方式。** Spring 为各种数据访问方式（不只是 ORM）提供的另一种统一的"公共设施"，就是它的**事务管理抽象层**。通过这个事务管理抽象层，可以接管各种数据访问方式的特定事务管理，然后以统一的方式管理和控制（**事务管理**，详见第五部分）。
>
> 另外，**如果使用 Spring 的 IoC 容器来构建应用，那么 IoC 容器将在以上所提到的各个方面的基础上，为应用程序提供更多附加值。**

> [!note] 支持范围的变化
> Spring 框架提供集成支持的 ORM 解决方案包括 **Hibernate、iBATIS、JDO、Oracle TopLink、Apache OJB** 等。不过，随着 Spring 版本的升级，**Spring 核心包里对各种 ORM 解决方案的支持范围在逐渐缩小，对旧有版本 ORM 解决方案的支持逐步转给了 Spring Modules 子项目**。
> **到 Spring 2.5 之后，Spring 核心包中提供的 ORM 集成支持只包括 Hibernate 3、iBATIS 2、JDO、JPA 以及 Oracle 的 TopLink。**
> 原书不会详细介绍所有这些 ORM 的集成情况，因为**在集成的方式上，几乎可以用"千篇一律"来形容**。但是，**Spring 的集成方式比较统一并不意味着所有的 ORM 解决方案都是一样的**——我们应该根据具体的场景，来决定使用何种 ORM 解决方案（需求上的因素也好，经济上的因素也罢，甚至技术上的因素，等等），而这些好像都与 Spring 对 ORM 解决方案的集成没有太多关系。**Spring 对 ORM 的集成，只是为了让我们能够在使用 ORM 的过程中活得更加舒服一些。**

以下内容将主要围绕 Spring 对 **Hibernate 3** 和 **iBATIS 2** 这两种 ORM 方案的集成来进行讲述，最后会对其他 ORM 方案的集成做一定的概述。

### 15.1 Spring 对 Hibernate 的集成（p318）

在当今 Java 的各种 ORM 解决方案中，**Hibernate 凭借其先期的优势以及后期的持续跟进，无疑已经成为基于 ORM 进行数据访问的事实标准**。

> [!info] 原书声明
> 本节内容侧重于 Spring 框架如何对 Hibernate 的集成，所以不会对 Hibernate 各种特性进行事无巨细的介绍。有关 Hibernate 的更多内容请参考官方文档，或者相关书籍——《Hibernate 基础教程》（人民邮电出版社，2008.2）和《Hibernate 实战》（人民邮电出版社，2008.4），这两本书是优秀的 Hibernate 著作。

#### 15.1.1 旧日"冬眠"的时光（p318）

> [!tip] 为什么要"旧事重提"
> 现在说起三四年前的 Hibernate 项目实践，可能有人会嗤之以鼻。不过，"**子曰：温故而知新**"，从过去吸取养分然后继续前进才是我们的最终目的。**即使在去年的项目中，作者依然可以看到有的项目因为类似的 Hibernate 使用方式导致数据库泄漏事件，甚至在很长一段时间内才清理干净，这就更加坚定了作者要旧事重提的决心。**

需要先从 **Hibernate 参考文档所提供的 Session 管理工具类**说起（代码清单 15-1，摘自 Hibernate 2.1.8 参考文档）：

```java
public class HibernateUtil {
    private static Log log = LogFactory.getLog(HibernateUtil.class);
    private static final SessionFactory sessionFactory;

    static {
        try {
            // Create the SessionFactory
            sessionFactory = new Configuration().configure().buildSessionFactory();
        } catch (Throwable ex) {
            log.error("Initial SessionFactory creation failed.", ex);
            throw new ExceptionInInitializerError(ex);
        }
    }

    public static final ThreadLocal session = new ThreadLocal();

    public static Session currentSession() throws HibernateException {
        Session s = (Session) session.get();
        // Open a new Session, if this Thread has none yet
        if (s == null) {
            s = sessionFactory.openSession();
            session.set(s);
        }
        return s;
    }

    public static void closeSession() throws HibernateException {
        Session s = (Session) session.get();
        session.set(null);
        if (s != null)
            s.close();
    }
}
```

`HibernateUtil` 的作用是对 **Session 的初始化、获取以及释放进行统一的管理**。**坦诚地说，只从 `HibernateUtil` 本身来说，我们没有太多可以指摘的**——但是，**当大部分人都按照代码清单 15-2 中示例代码的样子来使用 `HibernateUtil` 的时候，问题就比较容易出现了**：

```java
Session session = HibernateUtil.currentSession();
Transaction tx = session.beginTransaction();
Cat princess = new Cat();
princess.setName("Princess");
princess.setSex('F');
princess.setWeight(7.4f);
session.save(princess);
tx.commit();
HibernateUtil.closeSession();
```

> [!warning] 仅关注这段使用代码好像没有什么不妥之处，可是，**以同样的方式铺开到整个团队的开发中的话，就真的不妥了**（p320）。
> 对于一个团队来说，**工作的分配通常是按照功能模块划分的，而不是按照应用程序的分层划分的**。这就意味着，每个开发人员通常要负责自己模块中每层的各种功能实现——具体点儿说就是，每个开发人员都需要负责自己功能模块中的 DAO 以及 Service 层对象开发。
> 为了能够给每个开发人员开发 DAO 以及 Service 对象提供适度的"公共设施"，我们通常会将 Hibernate 的使用进行适当的封装，将公用的一些行为抽象到父类中定义，这样，我们就有了类似代码清单 15-3 所示的 DAO 父类实现：

```java
public abstract class AbstractHibernateDao {
    private Session session = null;
    private Transaction transaction = null;

    public AbstractHibernateDao() throws HibernateException {
        session = HibernateUtil.currentSession();
    }

    public Session getCurrentSession() {
        return this.session;
    }
    public Transaction beginTransaction() {
        return getCurrentSession().beginTransaction();
    }
    public void commit() {
        if (this.transaction != null)
            this.transaction.commit();
    }
    public void rollback() {
        if (this.transaction != null)
            this.transaction.rollback();
    }
    public void closeSession() {
        HibernateUtil.closeSession();
    }
}
```

开发人员要实现 DAO，需要继承该 `AbstractHibernateDao`，并在构造方法中调用父类的构造方法。这样一旦子类实例化完毕，即可获得相应的 Session 进行数据访问（代码清单 15-4）：

```java
public class FooHibernateDao extends AbstractHibernateDao implements IBarDao {
    public FooHibernateDao() {
        super();
    }

    public void saveOperation(Object po) {
        getCurrentSession().save(po);
    }
}
```

因为事务控制通常在 Service 层，所以 `FooHibernateDao` 中没有过多涉及特定的事务 API 以及 Session 管理的代码。不过，**在仔细看加入这些相关逻辑的 Service 实现类之后，就会发现以这种方式使用 Hibernate 会是一种多么糟糕的体验**（代码清单 15-5，p321）：

```java
public class FooService {
    private FooHibernateDao dao;

    public void someBusinessLogic() throws Exception {
        try {
            getDao().beginTransaction();
            Object mockPO = new Object();
            getDao().saveOperation(mockPO);
            getDao().commit();
        }
        catch (HibernateException e) {
            getDao().rollback();
            throw e;
        }
        catch (Exception e) {
            getDao().rollback();
            throw e;
        }
        finally {
            getDao().closeSession();
        }
    }

    public FooHibernateDao getDao() { return dao; }
    public void setDao(FooHibernateDao dao) { this.dao = dao; }
}
```

> [!warning] 问题所在：一个 Service 方法里同时纠缠了太多方面
> 如果只是一个类或一个方法，即使这样处理，只要谨慎一些，还是可以保证程序的正常运行的。可是，**在团队中充斥着各色开发人员的时候，当编程规范不能得到严格执行的时候**，这样的 Hibernate 使用方式以及类似结构的程序设计，对于整个团队来说都不是一件容易的事情。
> **要关注事务管理，同时需要关注资源（Session）的管理，还需要适度进行异常的处理**——也许每个开发人员都精明能干，但当所有这一切凑在一起的时候，就难免会有疏漏了。这其实也不难解释，以这样的实践方式来使用 Hibernate 为什么会时不时发生资源泄漏之类的事故。
> 当然，以上示例只是抽象出来的、以分散的 Hibernate API 封装来使用 Hibernate 进行数据访问的方式中的一种。实际上，**只是同时关注数据访问中的多个方面，并且没有合适的封装方式来使用 Hibernate**，项目中类似于这样的代码应该并不少见，而这直接影响到软件产品的质量——这才是我们应该重点关注的。
> **所以，我们应该寻求新的 Hibernate 实践，将开发人员从复杂的数据访问 API 的使用中解放出来**，使其能够更加高效地工作，从而促进整个软件产品质量的提高。

#### 15.1.2 "春天"里的"冬眠"（p321）

鉴于 Hibernate API 的使用在具体项目实践过程中，也**存在类似于 JDBC API 使用中资源管理以及异常的处理之类的普遍问题**，Spring 在 `JdbcTemplate` 的成功理念下，**对 Hibernate 的使用以相同的方式进行了封装**，从而使得我们不用在资源管理以及异常处理方面投入过多的精力；同时，**Spring 对所有的数据访问技术相关的事务管理，也通过 AOP 的形式剥离出去**，进一步避免了过多的方面纠缠在一起的困境（**AOP**、**事务管理**）。

**1. `HibernateTemplate` 的登场（p322）**

对于旧日的 Hibernate 操作的封装方式来说，没有能够对 Session 资源的管理，以及数据访问异常进行更为集中合理的处理。所以，**Spring 提供了 `HibernateTemplate` 对 Hibernate 的使用进行模板化封装，并且在模板方法内部统一进行数据访问异常的处理**。

**基于 `HibernateTemplate` 的 Session 资源管理**

> [!note] `Session` 是使用 Hibernate 与关系数据库进行数据访问的"纽带"，所有的数据访问操作必须经由 `Session` 的支持才能完成。
> 对于日常开发来说，我们应该更多关注的是**如何使用 `Session` 进行数据访问**，而至于 `Session` 的获取以及释放等资源管理问题，则**应该尽可能从频繁的数据访问代码中解脱出去，以避免过多方面的纠缠**。
> **过去的 Hibernate 使用方式，就是因为每个开发人员都需要同时关注 Session 资源的管理，以及具体的基于 Session 的数据访问逻辑，才会出现稍有不慎就出现资源泄漏的情况。**
> **`HibernateTemplate` 统一对 `Session` 的获取以及释放等管理逻辑进行封装，将 Session 管理尽量保持在一处进行；而对于不同的数据访问需求，`HibernateTemplate` 提供了 `HibernateCallback` 回调接口，以便调用方可以根据各自的数据访问需求进行定制，完全不会限制 Hibernate 任何功能的发挥。**

与 `JdbcTemplate` 的实现相似，`HibernateTemplate` **所有的模板方法以一个主要的模板方法为中心**，该方法通过 `HibernateCallback` 回调接口为调用方公开 Session 资源以进行数据访问（代码清单 15-6，核心模板方法定义摘录）：

```java
public Object execute(HibernateCallback action, boolean exposeNativeSession) throws DataAccessException {
    Assert.notNull(action, "Callback object must not be null");

    Session session = getSession();
    boolean existingTransaction = (!isAlwaysUseNewSession() && (!isAllowCreate() ||
        SessionFactoryUtils.isSessionTransactional(session, getSessionFactory())));
    if (existingTransaction) {
        logger.debug("Found thread-bound Session for HibernateTemplate");
    }

    FlushMode previousFlushMode = null;
    try {
        previousFlushMode = applyFlushMode(session, existingTransaction);
        enableFilters(session);
        Session sessionToExpose = (exposeNativeSession ? session : createSessionProxy(session));
        Object result = action.doInHibernate(sessionToExpose);
        flushIfNecessary(session, existingTransaction);
        return result;
    }
    catch (HibernateException ex) {
        throw convertHibernateAccessException(ex);
    }
    catch (SQLException ex) {
        throw convertJdbcAccessException(ex);
    }
    catch (RuntimeException ex) {
        // Callback code threw application exception.
        throw ex;
    }
    finally {
        if (existingTransaction) {
            logger.debug("Not closing pre-bound Hibernate Session after HibernateTemplate");
            disableFilters(session);
            if (previousFlushMode != null) {
                session.setFlushMode(previousFlushMode);
            }
        }
        else {
            // Never use deferred close for an explicitly new Session.
            if (isAlwaysUseNewSession()) {
                SessionFactoryUtils.closeSession(session);
            }
            else {
                SessionFactoryUtils.closeSessionOrRegisterDeferredClose(session, getSessionFactory());
            }
        }
    }
}
```

> [!note] 因为该模板方法要处理的方面很多，所以看起来比较复杂。不过，**让我们先把事务管理相关的代码搁置一边，对该模板方法进行简化**，这样就比较容易看出该模板方法的真面目了（代码清单 15-7，p323）：

```java
public Object execute(HibernateCallback action, boolean exposeNativeSession) throws DataAccessException {
    Assert.notNull(action, "Callback object must not be null");
    Session session = getSession();
    try {
        Object result = action.doInHibernate(session);
        return result;
    }
    catch (HibernateException ex) {
        throw convertHibernateAccessException(ex);
    }
    catch (SQLException ex) {
        throw convertJdbcAccessException(ex);
    }
    catch (RuntimeException ex) {
        // Callback code threw application exception.
        throw ex;
    }
    finally {
        closeSession(session);
    }
}
```

> [!note] **实际上，去除事务相关的代码，为 Hibernate 操作提供一个模板方法就这么简单**：只要将 Session 资源的管理纳入一个模板方法，而不是让它任意地散落到代码各处，我们就可以在很大程度上避免 Session 资源泄漏的危险。
> 如果愿意，我们可以在这个主要模板方法的基础上，为 `HibernateTemplate` 添加更多的数据访问操作，**所有之后添加的模板方法最终都通过该主要模板方法执行数据访问**——当然，这部分工作 Spring 也已经为我们做了，基本上也不需要我们自己劳神。

**特定于 Hibernate 的数据访问异常转译（p324）**

在简化后的 `HibernateTemplate` 核心模板方法中，除了对 Session 资源管理的代码，还需要我们关注的就是**数据访问异常的处理**。

- **Hibernate 3 之前的 Hibernate 数据访问异常类型是 checked exception**，自然而然地就会出现本章开头的一幕——客户端需要根据特定的数据访问方式，捕获并处理特定于数据访问技术的异常类型。**Spring 从开始对 Hibernate 2 提供支持的时候，就提供了 `SessionFactoryUtils` 工具类**，帮助实现从 `HibernateException` 到 Spring 统一异常体系的转译。
- 随着越来越多的开发人员对 **unchecked exception 在数据访问领域存在合理性**的认同，**Hibernate 3 之后的 `HibernateException` 也改为了 unchecked exception 类型**，但**将 unchecked exception 的 `HibernateException` 转译到 Spring 的异常体系依然是值得做的一件事情**。

`SessionFactoryUtils` 类提供了 `convertHibernateAccessException` 静态方法进行 `HibernateException` 到 Spring 异常体系的转译：

```java
public static DataAccessException convertHibernateAccessException(HibernateException ex)
```

> [!note] `HibernateTemplate` 内部在实现 `HibernateException` 的异常转译的时候，**最终也是委派该方法进行的**。至于模板方法中需要处理的 `SQLException`，**`HibernateTemplate` 则将这部分的转译工作转交给了 `SQLExceptionTranslator`**——通过学习前面的 `JdbcTemplate`，我们对其并不陌生。
> 如果使用 `HibernateTemplate` 进行基于 Hibernate 的数据访问，**我们无需关心具体的异常转译**，因为 `HibernateTemplate` 内部可以很好地处理这一点。不过，**即使不能够使用 `HibernateTemplate`，也没关系**——在基于 Hibernate 数据访问代码中，依然可以借助 `SessionFactoryUtils` 的 `convertHibernateAccessException` 方法进行异常的转译。

**基本数据访问操作（p324）**

**`HibernateOperations` 接口定义了能够通过 `HibernateTemplate` 使用的所有基于 Hibernate 的数据访问方法**，`HibernateTemplate` 实现了该接口（`HibernateOperations` 的定义实在是太长，这里不详细罗列，在使用的过程中可以参考 `HibernateTemplate` 或者 `HibernateOperations` 的 Javadoc 文档）。

**要使用 `HibernateTemplate` 进行数据访问，只要为其提供一个可以使用的 `SessionFactory` 实例即可。** 通过编程的方式提供还是通过 Spring 的 IoC 容器进行注入，完全可以根据具体应用场景来决定。

**(1) 基于 `HibernateTemplate` 的查询**（p325）——`HibernateTemplate` 为查询操作提供的模板方法比较丰富，主要分为如下 4 组：

| 分组 | 说明 |
|---|---|
| **`get` 模板方法** | 可以让我们**通过指定的主键**从数据库中获取相应的对象数据。**如果指定的主键没有对应的数据，该组方法将返回 `null`**（这与 `Session` 的 `get` 方法的行为是一致的） |
| **`load` 模板方法** | 与 `get` 组模板方法相近，也是通过指定的主键到数据库加载相应的对象数据。**但如果指定的主键没有对应的数据，该方法将抛出数据访问异常，而不是返回 `null`**（与 `Session` 中的 `load` 方法的行为也是一致的） |
| **`find` 模板方法** | 还可以细分为如下几种：<br>• **`find` 模板方法** —— 可以传入相应 HQL 语句进行查询，将查询结果以 `List` 的形式返回。**`find` 组模板方法指定的 HQL 中如果有占位符的话，只能通过 `?` 指定**。<br>• **`findByNamedParam` 模板方法** —— 与 `find` 模板方法的行为相近，只不过**可以指定使用命名参数占位符的 HQL 语句**进行查询。<br>• **`findByNamedQuery` 模板方法** —— **NamedQuery 是指定义于 Hibernate 的映射文件中的 HQL 查询定义**，`findByNamedQuery` 模板方法对应的 HQL 中的参数占位符使用 `?`。<br>• **`findByNamedQueryAndNamedParam` 模板方法** —— 是 `findByNamedQuery` 模板方法的补充，**可以使用命名参数占位符替代 `?` 占位符**来指定 HQL 查询语句 |
| **`iterate` 模板方法** | 将按照方法指定的 HQL 查询语句以及相关参数执行查询，**查询结果以迭代器（iterator）的形式返回，而不是 `List`**。**在一次查询数据量比较大且占用系统过多资源的情况下，通常使用 `iterate` 模板方法进行查询**（直接使用 `Session` 的 `iterate` 方法进行查询也应出于同样目的） |

如果要对 `fx_news` 中指定的记录进行查询，可以使用如下代码进行：

```java
SessionFactory sessionFactory = ...;
HibernateTemplate hibernateTemplate = new HibernateTemplate(sessionFactory);
Object po = hibernateTemplate.get(FXNewsBean.class, new Integer(1));
if (po == null)
    // 没有查找到指定记录
    ;
else
    // 处理 FXNewsBean 相应信息
    ;
```

> [!note] 要让这段代码运行，前提是 Hibernate 的映射文件以及 PO（Persistent Object）等准备就绪。有关如何配置 Hibernate 进行数据访问的内容，请参照 Hibernate 的参考文档以及相关书籍。

**(2) 基于 `HibernateTemplate` 的更新** ——我们这里的更新属于**广义上的更新**，包括数据的插入、更新和删除操作。`HibernateTemplate` 为这些具体的操作同样提供了完善的模板方法支持：

| 分组 | 说明 |
|---|---|
| **`save` 组模板方法** | 包括 `save` 和 `saveOrUpdate` 两组重载的模板方法。**前者将在本地构建的持久化对象插入数据库，后者则根据情况来决定是插入还是更新**方法参数所提供的持久化对象 |
| **`update` 组模板方法** | 对应当前 Session 的持久化对象的部分信息被修改后，可以通过 `update` 方法将修改后的信息更新到后台数据库，以保持持久化对象与数据库数据的一致性 |
| **`delete` 组模板方法** | 将指定的持久化对象所对应的信息记录，清除出后台存储媒介（通常是从数据库中删除）。**`deleteAll()` 方法允许一次指定多个将要被删除的持久化对象实例** |

```java
DataFieldMaxValueIncrementer incrementer = ...;
String pk = incrementer.nextStringValue();
FXNewsBean po = new FXNewsBean();
po.setNewsId(pk);
po.setNewsTitle("***");
po.setNewsBody("***");
SessionFactory sessionFactory = ...;
HibernateTemplate hibernateTemplate = new HibernateTemplate(sessionFactory);
hibernateTemplate.save(po);
po.setNewsBody("new content");
hibernateTemplate.update(po);
hibernateTemplate.delete(po);
```

**2. Spring 中的 `SessionFactory` 的配置及获取（p326）**

> [!note] **Hibernate 的 `SessionFactory`，就好像 JDBC 的 `DataSource`，它是所有数据访问资源的发源地。** 只有获取了 `SessionFactory` 的支持，后继的数据访问才能继续，**这也是为什么 `HibernateTemplate` 必须拥有一个 `SessionFactory` 才能工作的原因**。

要配置并构建一个 `SessionFactory`，最简单的方法就是直接通过编程的方式获得：

```java
Configuration cfg = new Configuration()
    .addResource("mappingResource.hbm.xml")
    .setProperty("hibernate.dialect", "org.hibernate.dialect.MySQLInnoDBDialect");
SessionFactory sessionFactory = cfg.buildSessionFactory();
// sessionFactory 处于可用状态
```

不过，这里要说的是**在 Spring 中如何配置和获取 `SessionFactory`**，这些基本的方式就先放在一边不谈。

**`LocalSessionFactoryBean`（p326）**

Spring 采用 **`FactoryBean`** 的形式对 `SessionFactory` 的配置和获取进行封装，**`org.springframework.orm.hibernate3.LocalSessionFactoryBean`** 将是我们在 Spring 中配置和获取 `SessionFactory` 最为常用的方式。（Hibernate 2 的版本对应 `org.springframework.orm.hibernate.LocalSessionFactoryBean`。）

`LocalSessionFactoryBean` 作为一个 `FactoryBean` 实现，**其对应的 `getObject()` 方法将返回 `SessionFactory` 类型的对象**。我们可以通过 `LocalSessionFactoryBean` 配置 Hibernate 数据访问相关的所有资源，**包括 `DataSource`、配置文件位置、映射文件位置甚至于处理 LOB 数据的 `LobHandler`**。

代码清单 15-9 给出了 `LocalSessionFactoryBean` 在 Spring 的 IoC 容器中的常见配置情况：

```xml
<bean id="dataSource" class="org.apache.commons.dbcp.BasicDataSource" destroy-method="close">
    <property name="url">
        <value>${jdbc.url}</value>
    </property>
    <property name="driverClassName">
        <value>${jdbc.driver}</value>
    </property>
    <property name="username">
        <value>${jdbc.username}</value>
    </property>
    <property name="password">
        <value>${jdbc.password}</value>
    </property>
</bean>
<bean id="sessionFactory"
      class="org.springframework.orm.hibernate3.LocalSessionFactoryBean">
    <property name="dataSource" ref="dataSource"/>
    <property name="configLocation">
        <value>org/spring21/hibernate/hibernate.cfg.xml</value>
    </property>
</bean>
```

> [!warning] 关键实现细节：为什么用容器内的 `DataSource`
> **Spring 为了能够以统一的方式对各种数据访问方式的事务管理进行抽象，在通过 `LocalSessionFactoryBean` 构建 `SessionFactory` 的时候，使用的是容器内定义的 `DataSource` 定义，而不是使用 Hibernate 内部的 `ConnectionProvider`。**
> 实际上，在构建 `SessionFactory` 的实际过程中，**Spring 将根据传入的 `DataSource` 来决定为将要构建的 `SessionFactory` 提供什么样的 `ConnectionProvider` 实现**。这些 `ConnectionProvider` 实现包括 **`LocalDataSourceConnectionProvider`** 以及 **`TransactionAwareDataSourceConnectionProvider`**——我们可以在 `LocalSessionFactoryBean` 同一包下面找到它们。

在代码清单 15-9 所示的容器配置文件中，只通过 `configLocation` 就完成了整个的 `LocalSessionFactoryBean` 的配置，这是因为**通常的 `hibernate.cfg.xml` 配置文件中已经包含了几乎所有必需的配置信息**，包括映射文件资源、各种 Hibernate 配置参数等。不过，**也可以像代码清单 15-10 所示，通过 `LocalSessionFactoryBean` 单独指定这些配置项**：

```xml
<bean id="sessionFactory" class="org.springframework.orm.hibernate3.LocalSessionFactoryBean">
    <property name="dataSource" ref="dataSource"/>
    <property name="mappingResources">
        <list>
            <value>cn/spring21/.../mapping1.hbm.xml</value>
            <value>cn/spring21/.../mapping2.hbm.xml</value>
            <value>cn/spring21/.../mapping3.hbm.xml</value>
            <value>...</value>
        </list>
    </property>
    <property name="hibernateProperties">
        <props>
            <prop key="hibernate.dialect">org.hibernate.dialect.MySQLDialect</prop>
            <prop key="...">...</prop>
        </props>
    </property>
</bean>
```

> [!note] 当然，**如果没有特殊目的，将所有的 Hibernate 配置信息保存到 Hibernate 指定的配置文件中统一管理，才是比较合适的做法**。更多 `LocalSessionFactoryBean` 的可配置项请参考 Javadoc 文档。

**`AnnotationSessionFactoryBean`（p327）**

Hibernate 从 2 版本就支持**基于 XML 的映射文件**来定义映射信息。不过，ORM 的映射信息可以通过多种方式来表达。随着 Java 5 的普及，越来越多的开发人员喜欢使用 **Java 5 中的注解**来记录一些元数据信息，Hibernate 在这一点上自然也不落后——**通过 Hibernate 注解的支持，Hibernate 中使用的映射信息也可以通过注解的形式来表达**。而 **`AnnotationSessionFactoryBean`** 就是为那些**通过注解获取映射信息的 `SessionFactory` 的配置以及构建**而准备的。

`AnnotationSessionFactoryBean` 是在 `LocalSessionFactoryBean` 基础上构建的，除了可以指定 `LocalSessionFactoryBean` 的配置项之外，`AnnotationSessionFactoryBean` 追加定义了几个专门用于获取注解元数据定义类的配置项，包括 **`annotatedClasses`、`annotatedPackages` 以及 `configurationClass`**。代码清单 15-11 是 `AnnotationSessionFactoryBean` 的简单配置实例：

```xml
<bean id="sessionFactory"
      class="org.springframework.orm.hibernate3.annotation.AnnotationSessionFactoryBean">
    <property name="dataSource" ref="dataSource"/>
    <property name="annotatedClasses">
        <value>cn.spring21.mapping.AnnotationMappingClass1</value>
        <value>cn.spring21.mapping.AnnotationMappingClass1</value>
    </property>
    <property name="annotatedPackages">
        <list>
            <value>cn.spring21.packages</value>
        </list>
    </property>
</bean>
```

> [!note] 有关可用的注解类型可以参照 Hibernate Annotation 项目文档，因为这属于 Hibernate 部分的内容，此处不会过多讲述。
> **因为标注有映射信息注解的类也可以在 `hibernate.cfg.xml` 之类的统一的配置文件中配置，所以，这种情况下也可以不使用 `annotatedClasses` 之类的属性，直接使用一个 `configLocation` 属性配置即可搞定。**

**通过 JNDI 获取 `SessionFactory`（p328）**

除了可以在本地直接构建 `SessionFactory` 实例使用，或者通过 Spring 的 IoC 容器注册 `LocalSessionFactoryBean` 或者 `AnnotationSessionFactoryBean` 来获取相应的 `SessionFactory` 支持，我们也可以**将 `SessionFactory` 绑定到服务器端的 JNDI 服务上**，当需要使用的时候，可以通过 JNDI 查询来获得。

> [!warning] 但将 `SessionFactory` 通过 JNDI 或者 JCA 绑定到具体的容器中是否必要，却有值得商榷的地方
> **通过 `LocalSessionFactoryBean` 或者 `AnnotationSessionFactoryBean`，在 Spring 容器中本地定义并获取 `SessionFactory`，对于通常的应用程序来说是最为合适的方式，而通过 JNDI 绑定到具体容器则无法获取任何益处。**
> `SessionFactory` 所持有的配置信息以及资源**很大一部分是应用程序独有的**（比如 Domain Object），**这不同于 `DataSource`**——将这些独有的信息绑定到 JNDI 再去获取，**就好像你自己家的电视机必须放到一个地方去保管，而你要看的时候，还需要到那个地方去申请领回一样**。
> 但对于某些场景来说，通过 JCA 来注册 `SessionFactory` 确实可以获得一定的优势，**如结合 EJB 使用的时候**。
> **总之，是否要通过 JNDI 来获取 `SessionFactory` 应该根据具体应用程序的场景来决定，但一般情况下，基于 Spring IoC 容器的 `SessionFactory` 配置及构建，就已经是最佳方案了。**

**3. `HibernateDaoSupport`（p328）**

与 `JdbcDaoSupport` 所完成的使命相同——即使我们可以在 DAO 中直接使用 `HibernateTemplate` 进行数据访问，但**也没有必要每个开发人员在各自的每个 DAO 实现类中都声明一个 `HibernateTemplate` 的实例**。通常我们会提供一个 DAO 的基类，其中声明这样一个实例，子类只需要使用父类提供的 `HibernateTemplate` 进行数据访问操作即可。

`HibernateDaoSupport` 的出现**让我们免于重新去发明这种基于 `HibernateTemplate` 的 DAO 基类的轮子**——在实现基于 `HibernateTemplate` 的 DAO 实现类的时候，我们直接继承 `HibernateDaoSupport` 就可以获得 `HibernateTemplate` 的数据访问支持（代码清单 15-12，p329）：

```java
public class FooHibernateDao extends HibernateDaoSupport implements IFooDao {
    public void insertNews(FXNewsBean newsBean) {
        getHibernateTemplate().save(newsBean);
    }

    public void deleteNews(Object po) {
        getHibernateTemplate().delete(po);
    }
}
```

> [!note] `HibernateDaoSupport` 还为子类公开了异常转译的方法：
> ```java
> protected final DataAccessException convertHibernateAccessException(HibernateException ex)
> ```
> **即使在具体的 DAO 实现类中使用原始的 Hibernate API 进行数据访问，只要我们继承了 `HibernateDaoSupport`，也可以获得 `HibernateException` 到 Spring 统一异常体系的转译支持。**

### 15.2 Spring 对 iBATIS 的集成（p329）

> [!tip] 作者的比喻（很好记）
> 如果将 **Hibernate 比做自动步枪**，而将 **JDBC 比做手动步枪**的话，那么 **iBATIS 就得算是半自动步枪**。
> iBATIS 并没有像 Hibernate 之类的 ORM 解决方案那样提供完备的 ORM 特性（包括对象查询语言、透明持久化等），但 iBATIS 却以其他的优势在这百花争艳的 ORM 武林中占有一席之地。**相对于其他完备的 ORM 产品来说，iBATIS 学习曲线很低——你以及你的团队只要精通 SQL，那基本上就没有太多问题。**（上手快绝不是吹出来的，因为作者亲身经历了带领一个之前没有任何 iBATIS 经验的团队的开发过程。）
> **如果想以更加灵活的方式使用 JDBC，而且不想引入过于复杂的 ORM 产品却想使用一定的 ORM 特性，那么，iBATIS 应该是我们的最佳选择。**

不过，既然 iBATIS 也是一种依赖于数据资源的访问技术，那么，通常也避免不了像 JDBC 以及 Hibernate 在具体的使用过程中所遇到的**资源管理、异常处理**等各种方面的问题。所以，为了能够在实际的开发过程中使用最佳的 iBATIS 实践方式，先让我们一起来探索一下 iBATIS 最佳实践的"前生"和"今世"吧！

#### 15.2.1 iBATIS 实践之"前生"篇（p329）

在 iBATIS 中，通常是通过 **`com.ibatis.sqlmap.client.SqlMapClient`** 进行数据访问的。当然，在使用之前，我们需要先构建一个可用的实例（代码清单 15-13）：

```java
Reader reader = null;
SqlMapClient sqlMap = null;
try {
    String resource = "com/ibatis/example/sqlMap-config.xml";
    reader = Resources.getResourceAsReader(resource);
    sqlMap = SqlMapClientBuilder.buildSqlMapClient(reader);
}
catch (IOException e) {
    e.printStackTrace();   // 不要这样做
}
// sqlMap 现在处于可用状态
```

与其他 ORM 一样，**iBATIS 同样需要一个总的配置文件来获取具体的 SQL 映射文件**。根据该配置文件所提供的配置信息，就可以使用 `SqlMapClientBuilder` 来构建一个可用的 `SqlMapClient` 实例了。而这之后，是通过 Singleton 方式还是工厂方式将这个实例公开给系统，就完全由你来决定了。

通常，我们可以通过以下**三种方式**来使用 `SqlMapClient` 进行数据访问：

| 方式 | 说明 |
|---|---|
| **① 基于 `SqlMapClient` 的自动提交事务型简单数据访问** | 应该说，`SqlMapClient` 对于资源的管理已经进行了足够的封装，**使用 `SqlMapClient` 进行自动提交事务性质的数据访问，根本就不用考虑太多资源管理的问题**。例如：<br>`java Map parameters = new HashMap(); parameters.put("parameterName", value); Object result = sqlMap.queryForObject("System.getSystemAttribute", parameters);` |
| **② 基于 `SqlMapClient` 的非自动提交事务型数据访问** | 虽然直接使用 `SqlMapClient` 进行数据访问可以暂时不考虑资源管理问题，但是**在数据访问代码中加入事务控制代码以及异常处理代码之后，事情看起来就不像开始那么清爽了**（代码清单 15-14，p330） |
| **③ 基于 `SqlMapSession` 的数据访问** | 另外，也可以**从 `SqlMapClient` 中获取 `SqlMapSession`，由自己来管理数据访问资源以及相关的事务控制和异常处理**（代码清单 15-15，p331） |

代码清单 15-14：

```java
try {
    sqlMap.startTransaction();
    sqlMap.update("mappingStatement");
    sqlMap.commitTransaction();
}
catch (SQLException e) {
    e.printStackTrace();   // 不要这样做
}
finally {
    try {
        sqlMap.endTransaction();
    } catch (SQLException e) {
        e.printStackTrace();   // 不要这样做
    }
}
```

代码清单 15-15：

```java
SqlMapSession session = null;
try {
    session = sqlMap.openSession();
    session.startTransaction();
    session.update("...");
    session.commitTransaction();
}
catch (SQLException e) {
    e.printStackTrace();   // 不要这样做
}
finally {
    if (session != null) {
        try {
            session.endTransaction();
        } catch (SQLException e) {
            e.printStackTrace();   // 不要这样做
        }
        session.close();
    }
}
```

> [!note] 这种方式可能获取少许的性能优势，不过**通常与第二种直接使用 `SqlMapClient` 进行数据访问没有太大分别，只不过把一些原来由 `SqlMapClient` 管理的任务拿过来自己管理而已**。
> **实际上，可以看出，除了基于 `SqlMapClient` 的自动提交事务性的数据访问方式之外，其他两种方式在引入事务管理和异常处理甚至资源管理等方面的代码之后，整个的数据访问代码就变得有些难以管理了。** 如果让每个开发人员在实现 DAO 的时候，或者在 Service 层管理事务的时候都使用与上面几乎相同的代码，而不是采用某种方式统一管理一下，那么整个系统的稳定性和产品质量就可能存在问题了。

#### 15.2.2 iBATIS 实践之"今世"篇（p331）

因为 Spring 在集成 iBATIS 的时候，还要考虑**将它的事务控制也纳入 Spring 统一的事务管理抽象层**，所以使用了**基于 `SqlMapSession` 的数据访问方式**对 iBATIS 进行集成。这种方式更为灵活，可以**将 iBATIS 内部可以直接指定的数据源以及事务管理器等"设备"转由外部提供**，如使用 Spring 的 IoC 容器为其注入。

**`org.springframework.orm.ibatis.SqlMapClientTemplate`** 是 Spring 为基于 iBATIS 的数据访问操作提供的模板方法类。我们可以通过 `SqlMapClientTemplate` 结合 **`org.springframework.orm.ibatis.SqlMapClientCallback`** 回调接口完成所有基于 iBATIS 的数据访问操作。**`SqlMapClientTemplate` 管理事务、异常处理、资源管理等方面的事情，而 `SqlMapClientCallback` 则使得开发人员专注于具体的数据访问逻辑。**

**`SqlMapClientTemplate` 的实现**

`SqlMapClientTemplate` 中的 **`execute(SqlMapClientCallback)`** 方法是整个 `SqlMapClientTemplate` 实现的核心：

```java
public Object execute(SqlMapClientCallback action) throws DataAccessException
```

**所有其他的模板方法都是在该模板方法的基础上为了进一步提供便利而提供的。** `execute(SqlMapClientCallback)` 模板方法以统一的方式，对基于 iBATIS 的数据访问操作进行了封装并于一处管理，**可谓集资源管理、异常处理以及事务控制机能于一身**（其定义的代码摘录如代码清单 15-16 所示）。

#### 16.2.3 结束语（p355）

两种多数据源管理方式并非互斥，实际落地时有两点必须注意：

**（1）两种模式可以组合**

| 组合方式 | 做法 | 效果 |
|---|---|---|
| 「合纵连横」整体并入「主权独立」 | 把一个 `AbstractRoutingDataSource` 当作**一个**数据源，注入到多个 `JdbcTemplate` 之一 | 图 16-3：合纵连横争取主权独立 |
| 「主权独立」并入「合纵连横」 | 先把多个数据源分别注入上层对象，再把「上层对象 + 数据源」作为整体并入路由场景 | 图 16-4：从主权独立并入合纵连横 |

> [!warning] 复杂度警告
> 作者明确提醒：组合之前先**全面评估整体情况**，复杂度引入过多并非必要。能不用组合就别用。

**（2）Hibernate 场景不能直接套用 JdbcTemplate 的路由思路**

- 「主权独立」：iBATIS / Hibernate 与 JDBC 类似，把独立数据源注入给 `SqlMapClientTemplate` 或 `SessionFactory` 即可。
- 「合纵连横」：把多个数据源注入 Hibernate 的 `SessionFactory`（通过 `LocalSessionFactoryBean`）后 `HibernateTemplate` 直接引用 `SessionFactory`——**开启二级缓存时会有问题**。

> [!warning] Hibernate 二级缓存 + 多数据源的坑
> 二级缓存与 `SessionFactory` 挂钩。若缓存中存有与当前 `DataSource` 挂钩的内容，此时切换到下一个 `DataSource`，缓存内容必须**清空或同步**，否则并发下必然出现脏数据。
> 解决思路：若不需要二级缓存，或可容忍不一致，可直接注入；否则改用第二种组合——**以 `SessionFactory` 级替代 `DataSource` 级**，自己提供一个 `AbstractRoutingSessionFactory`（仿照 `AbstractRoutingDataSource`），用一个 `SessionFactory` 屏蔽多个具体 `SessionFactory`。用设计模式还是 AOP 实现，取决于你自己。

> [!info] 建议复习原书图表：第 355 页 - 图 16-3 / 第 356 页 - 图 16-4
> 核心结论：两种多数据源管理模式可自由组合；Hibernate 场景应把路由层级从 DataSource 上移到 SessionFactory，以规避二级缓存与数据源切换的冲突。

#### 16.3 Spring 3.0 展望（p356）

> [!note] 本节是作者写作时（Spring 2.x 时代）的前瞻，属于**历史视角**，复习时重在理解演进方向

| 方向 | 作者预测 | 说明 |
|---|---|---|
| `JdbcTemplate` 泛型化 | Java 5 全面升级后，`JdbcTemplate` 会被「重新塑造」 | `SimpleJdbcTemplate` 之前有「担此重任」之势，但 3.0 API 大修后它**可能保留但局限于特定场景**；泛型化后的 `JdbcTemplate` 仍是主力 |
| 操作对象方式收缩 | 除 `StoredProcedure` 外，其他操作对象（`SqlQuery`/`SqlUpdate`/`SqlFunction`…）**不再推荐** | 实践中只有 `StoredProcedure` 确切降低了存储过程调用复杂度，其余都能被 `JdbcTemplate` 轻松替代 |
| ORM 集成向 JPA 倾斜 | 随 JPA 规范推行，各 ORM 差异被弱化；JPA 2.0 制定中 | Spring 团队表示将尽早支持 JPA 2.0 |
| 放弃 TopLink | TopLink 一直缺乏关注 | 预计 Spring 3.0 放弃对 Toplink 的集成支持 |

#### 16.4 小结（p356）

- 本章引申了 Spring 数据访问层中「**模板方法模式 + Callback 接口**」相结合的问题处理理念，借助 `FTPClientTemplate` / `HttpClientTemplate` 示例引导举一反三。
- 本章分析并阐述了数据访问中**多数据源管理**的问题（主权独立 / 合纵连横）。

> [!question] 第 16 章 自测题
> 1. 「模板方法模式 + Callback」解决的是哪类问题？为什么不能只靠模板方法？
> 2. 自行封装一个 `XXXTemplate` 需要设计哪几个角色？`FTPClientCallback` 的接口签名该如何定义？
> 3. `HttpClientTemplate` 与 `FTPClientTemplate` 的封装思路有何共通点？
> 4. 「主权独立」与「合纵连横」两种多数据源管理方式的本质区别是什么？各自适用什么场景？
> 5. `AbstractRoutingDataSource` 需要覆写哪个方法？它的 `targetDataSources` 用什么类型的 key？
> 6. 为什么 `PrototypeLoadBalanceDataSource` 要把 scope 设为 `prototype`？设为 singleton 会怎样？
> 7. `MapDataSourceLookup` 的作用是什么？与 JNDI 查找相比优势在哪？
> 8. 两种多数据源方式如何组合？分别对应图 16-3 和图 16-4 的哪种情形？
> 9. Hibernate 场景下直接套用 DataSource 路由会踩什么坑？应如何规避？

---

## 第五部分 事务管理

> [!abstract] 第五部分主线
> 本部分从「楔子」起步，目标是阐述 **Spring 事务管理抽象层**的理念与实现：
> 1. **认识事务本身**（第 17 章）：ACID 四属性、四种隔离级别与并发问题、事务家族成员（RM / TM / TPM / Application）、全局事务与局部事务。
> 2. **群雄逐鹿的 Java 事务管理**（第 18 章）：Java 平台局部事务 API（JDBC / Hibernate / JMS / JCA）与分布式事务 API（JTA / JCA），并反思现有 API 的四大问题。
> 3. **Spring 事务王国架构**（第 19 章）：`PlatformTransactionManager` / `TransactionDefinition` / `TransactionStatus` 三接口，以及「资源绑定到线程」的实现原理。
> 4. **使用 Spring 进行事务管理**（第 20 章）：编程式（`TransactionTemplate` / `PlatformTransactionManager`）与声明式（XML / 注解）。
> 5. **扩展篇**（第 21 章）：`TransactionSynchronization`、多事务管理器等。

> [!tip] 复习定位
> 事务是本书承上启下的部分：它把第四部分的**数据访问**与第三部分的 **AOP** 缝合在一起——声明式事务本质就是一个 `TransactionInterceptor` + 自动代理。复习时务必把「资源绑定线程」这条暗线贯穿始终。

### 第 17 章 有关事务的楔子（p357）

> [!tip] 本章内容
> - 认识事务本身（ACID）
> - 初识事务家族成员

#### 17.1 认识事务本身（p358）

**事务存在的目的**：软件系统需要相应的数据资源（数据库、文件系统等）保存系统状态；对这些资源的访问必须加以限定，才能保证系统始终处于「正确」状态。

> [!note] 事务的定义
> **事务就是以可控的方式对数据资源进行访问的一组操作。** 为保证执行前后数据资源承载的系统状态始终「正确」，事务本身持有 4 个限定属性——**ACID**。

**1. 原子性（Atomicity）**

- 事务所包含的全部操作是一个**不可分割的整体**。
- 要么全部提交成功，要么只要其中一个操作失败就全部失败。
- 作者比喻：钢七连的口号要从「不抛弃，不放弃」改成「**要么不抛弃，要么就全部放弃**」。

**2. 一致性（Consistency）**

- 事务所包含的操作不能违反数据资源的**一致性检查**。
- 事务执行前数据处于某个一致性状态，执行后**依然**要保持一致性状态。

> [!info] 证券系统转账示例（务必记住这组数字）
> 初始：银行账户 8 万 + 证券账户 2 万 = 总计 10 万。
> 转账事务：从银行账户转 5 万到证券账户。
> 正确结果：银行账户 3 万 + 证券账户 7 万 = **总计仍是 10 万**。
> 若事务结束后总和不是 10 万，系统就处于**不一致状态**。使用事务的目的之一就是避免这种状态。

**3. 隔离性（Isolation）**

- 规定各个事务之间**相互影响的程度**，主要面向**并发访问（Concurrency）**，兼顾一致性。
- 两个或更多事务同时访问同一数据资源时，**不同的隔离级别**决定了各自的访问行为。

> [!note] 四种隔离级别（由弱到强）与并发问题对照表（核心考点）

| 隔离级别 | 脏读 Dirty Read | 不可重复读 Non-Repeatable Read | 幻读 Phantom Read | 说明 |
|---|---|---|---|---|
| `Read Uncommitted` | ✗ 无法避免 | ✗ 无法避免 | ✗ 无法避免 | 最低隔离级别；一个事务可以读到另一个事务**未提交**的更新结果；以低隔离度换取高性能 |
| `Read Committed` | ✓ 可避免 | ✗ 无法避免 | ✗ 无法避免 | **大部分数据库的默认隔离级别**；只有提交后才能被其他事务读到 |
| `Repeatable Read` | ✓ 可避免 | ✓ 可避免 | ✗ 无法避免 | 保证整个事务过程中对同一笔数据读取结果相同，不论其他事务是否更新/提交 |
| `Serializable` | ✓ 可避免 | ✓ 可避免 | ✓ 可避免 | 最严格、最安全、**性能最差**；所有事务依次顺序执行，并发度下降、吞吐上不去；实际很少使用 |

三个并发问题的精确定义：

- **脏读**：事务 A 更新了数据但未提交，事务 B 就能「看到」该更新结果；若 A 回滚，B 之前看到的就是**一箱脏数据**。
- **不可重复读取**：同一事务在整个过程中对**同一笔数据**多次读取，每次结果不同（因为事务 B 的更新操作穿插其间）。→ 针对**单笔记录**。
- **幻读**：同样一个查询在整个事务过程中多次执行后，查询所得的**结果集**不一样（因为事务 B 的插入/删除操作穿插其间）。→ 针对**多笔记录**。

> [!warning] 数据库支持度差异（易错点）
> - 大多数数据库默认隔离级别是 `Read Committed`；**只有 HSQLDB 使用 `Read Uncommitted` 作为默认**。
> - **并非所有数据库都支持全部 4 种**：例如 **Oracle 只支持 `Read Committed` 和 `Serializable`**。
> - 若指定的隔离级别当前数据库不支持，数据库会**采用默认隔离级别代替**你指定的级别。
> - EJB / Spring / JDBC 都允许指定这 4 种，但**最终是否以指定级别执行由底层数据资源决定**。

> [!info] 建议复习原书图表：第 360 页 - 图 17-1 隔离程度与并发性、一致性之间的关系
> 核心结论：**隔离性与系统并发性成反比，与数据一致性成正比**。隔离度越高 → 并发性越差 → 性能越差，但一致性越有保障。实践原则：**保证数据一致性的考虑，应优于对系统性能的考虑**。

**4. 持久性（Durability）**

- 一旦整个事务操作成功提交，对数据所做的变更将被记载并**不可逆转**（"生米煮成熟饭"）。
- 即使发生系统灾难，之前事务所做的变更也可以**找回并恢复**。
- 实现手段：数据库等 RDBMS 通常通过**冗余存储**或**多数据网络备份**来保证。

#### 17.2 初识事务家族成员（p360）

**典型事务处理场景中的参与者**

| 角色 | 全称 / 简称 | 职责 |
|---|---|---|
| **RM** | Resource Manager | 存储并管理系统数据资源的状态。数据库服务器、JMS 消息服务器等都是相应的 RM |
| **TPM** | Transaction Processing Monitor（TP Monitor） | 在**分布式事务**场景中协调包含多个 RM 的事务处理；通常对应特定的软件中间件（Middleware）。J2EE 规范中的**应用服务器（Application Server）**担当的就是 TPM 角色 |
| **TM** | Transaction Manager | TPM 中的**核心模块**，直接负责多 RM 之间事务处理的协调工作，并提供**事务界定（Transaction Demarcation）**、**事务上下文传播（Transaction Context Propagation）**等功能接口 |
| **Application** | — | 以独立形式存在或运行于容器中的应用程序，可认为是**事务边界的触发点** |

> [!note] 并非每个事务场景都会出现全部参与者。按整个事务中涉及的 **RM 多寡**划分，事务分为两类：**全局事务**与**局部事务**。

**全局事务（Global Transaction / Distributed Transaction）**

- 整个事务处理过程中有**多个 RM 参与** → 需要引入 TPM 协调。
- TPM 采用**两阶段提交（Two-Phase Commit, 2PC）**协议保证整个事务的 ACID 属性。

> [!info] 建议复习原书图表：第 361 页 - 图 17-2 全局事务示意图
> 核心结论：所有应用程序提交的事务请求都要先经 TPM 调配，由 **TM 统一协调**，TM 使用两阶段提交协议协调多 RM。
> **经典比喻——西方婚礼**：牧师/主持 = TM；两位新人 = 两个 RM。牧师分别询问双方是否愿意 → 双方都答 "I do" 则宣布结为夫妻（**事务提交成功**）；任何一方有异议 → 婚礼无法继续，整个事务提交失败，双方都**回滚（Rollback）**到之前的单身状态。

**局部事务（Local Transaction）**

- 当前事务**只有一个 RM 参与**（例如只更新一个数据库，或只向一个消息队列发送消息）。

> [!info] 建议复习原书图表：第 361 页 - 图 17-3 局部事务示意图
> 核心结论：只有一个 RM，无需引入 TPM，应用程序**直接与 RM 打交道**，直接使用 RM 的**内置事务支持**。这样既极大减少事务处理复杂度，又避免了引入 TPM 协调多 RM 的性能负担。

> [!warning] 最易混淆的一点（高频考点）
> **局部事务与全局事务的区分在于「事务中涉及多少 RM」，而不是「系统中实际有多少 RM」。**
> 即使系统中存在多个数据库，只要**当前事务**只更新一个数据库，它就应算作**局部事务**（虽然此时也可以启用全局事务）。
> 另外：TP Monitor 实现时通常**会检测参与事务的 RM 数目**，若只有单一 RM 参与会做一定优化，避免两阶段提交的负担。但即便如此，**直接采用局部事务中 RM 内置的事务支持，无论复杂度还是效率都更胜一筹**。

#### 17.3 小结（p362）

本章回顾了事务的基本概念与背景（ACID、隔离级别、RM/TM/TPM、全局/局部事务），属于**更高抽象层次**的内容。下一步将进入 Java 平台具体提供了哪些事务处理支持。

> [!question] 第 17 章 自测题
> 1. 事务的四个 ACID 属性分别是什么？各用一句话概括。
> 2. 「钢七连」的口号用来比喻哪个属性？原话怎么改？
> 3. 证券账户 8 万 / 2 万转账 5 万的例子说明了什么？
> 4. 四种隔离级别从弱到强依次是什么？各自能避免/不能避免哪些并发问题？
> 5. 脏读、不可重复读、幻读的区别？哪些针对单笔记录、哪些针对多笔记录？
> 6. 哪种数据库默认隔离级别是 Read Uncommitted？Oracle 支持哪几种？
> 7. 指定的隔离级别数据库不支持时会怎样？
> 8. RM / TM / TPM / Application 各自职责是什么？TM 与 TPM 是什么关系？
> 9. 两阶段提交的「西方婚礼」比喻中，牧师、新人分别对应什么？
> 10. 系统里有 3 个数据库，但当前事务只更新其中 1 个——这是全局事务还是局部事务？为什么？
> 11. 单一 RM 参与的事务，为什么直接走局部事务比走 TPM 更优？

---

### 第 18 章 群雄逐鹿下的 Java 事务管理（p363）

> [!tip] 本章内容
> 按**从局部事务场景到全局事务场景**的顺序，介绍各场景下 Java 平台准备了哪些可用的事务处理 API。开发人员通常只通过相应产品提供的 API 访问事务资源、在业务逻辑中界定事务边界。

#### 18.1 Java 平台的局部事务支持（p363）

> [!note] 核心特征
> 在 Java 的局部事务场景中，事务管理的具体处理方式**随所使用的数据访问技术不同而各异**。我们不是使用专用的事务 API，而是通过当前数据访问技术提供的**基于 connection 的 API** 来管理事务。
> ⚠️ 这里的 "connection" **不是特指** `java.sql.Connection`，而是泛指应用程序与事务资源之间的**通信通道**：JDBC → `java.sql.Connection`；Hibernate → `Session`，诸如此类。

**（1）数据库资源：JDBC 的局部事务**

把 `java.sql.Connection` 的 **AutoCommit 设为 false**，改为手动提交来控制整个事务的提交或回滚。

```java
// 代码清单 18-1  JDBC 局部事务管理代码示例
Connection connection = null;
boolean rollback = false;
try {
    connection = dataSource.getConnection();
    connection.setAutoCommit(false);
    // 使用 JDBC 进行数据访问
    connection.commit();
}
catch (SQLException e) {
    e.printStackTrace();          // 不要这样做
    rollback = true;
}
finally {
    if (connection != null) {
        if (rollback) {
            try {
                connection.rollback();
            } catch (SQLException e) {
                e.printStackTrace();  // 不要这样做
            }
        }
        else {
            try {
                connection.close();
            } catch (SQLException e) {
                e.printStackTrace();  // 不要这样做
            }
        }
    }
}
```

> [!warning] 原书代码中的瑕疵
> 代码清单 18-1 的 `finally` 块中，非回滚分支只调用 `connection.close()` 而没有在回滚分支中关闭连接——回滚路径存在**连接泄漏**风险。原书代码中 `e.printStackTrace()` 处均标注了 "不要这样做"，意思是生产环境不应只打印堆栈。

**（2）数据库资源：Hibernate 的局部事务**

```java
// 代码清单 18-2  Hibernate API 的事务管理代码示例
Session session = null;
Transaction transaction = null;
try {
    session = sessionFactory.openSession();
    transaction = session.beginTransaction();
    // 使用 Hibernate 进行数据访问
    session.flush();
    transaction.commit();
}
catch (HibernateException e) {
    transaction.rollback();
}
finally {
    session.close();
}
```

> [!note] 补充
> 我们可以通过**配置**来决定让 Hibernate 使用基于 JDBC Connection 的局部事务管理，还是让它使用分布式的事务管理。JDO、TopLink、JPA 同样都在各自的数据访问 API 上提供了相应的事务管理支持。

**（3）消息服务资源：JMS 的局部事务**

```java
// 代码清单 18-3  JMS 局部事务管理代码示例
boolean rollback = false;
Connection con = null;
Session session = null;
try {
    con = cf.createConnection();
    session = con.createSession(true, Session.AUTO_ACKNOWLEDGE);
    // 使用 JMS API 处理响应消息
    session.commit();
}
catch (JMSException e) {
    e.printStackTrace();   // 不要这样做
    rollback = true;
}
finally {
    if (con != null) {
        if (rollback) {
            try { session.rollback(); }
            catch (JMSException e1) { e1.printStackTrace(); }
        }
        else {
            try { con.close(); }
            catch (JMSException e) { e.printStackTrace(); }
        }
    }
}
```

> [!note] 关键点
> 通过 `javax.jms.Connection` 的 `createSession(transacted, acknowledgeMode)` 创建 Session 时，**第一个参数指定为 `true`**，即要求创建一个**事务型**的 `javax.jms.Session` 实例，之后就可以根据情况提交和回滚事务。

**（4）其他：JCA 的局部事务**

- 可借助 **JCA（Java Connector Architecture）** 管理局部事务。
- JCA 允许通过 `javax.resource.spi.LocalTransaction` 接口公开局部事务控制接口。
- ⚠️ 限制：**JCA 只能与 Java EE 应用服务器集成**，通过 JCA 访问事务资源的应用程序需要绑定到相应的 Java EE 服务器。

#### 18.2 Java 平台的分布式事务支持（p365）

> [!note] Java 平台上的分布式事务管理主要通过 **JTA（Java Transaction API）** 或 **JCA（Java Connector Architecture）** 提供支持。

#### 18.2.1 基于 JTA 的分布式事务管理（p366）

- **JTA** 是 Sun 公司提出的**标准化分布式事务访问的 Java 接口规范**。
- JTA 规范**只定义了一套 Java 接口**，具体实现留给相应提供商；各 Java EE 应用服务器需要提供对 JTA 的支持。
- 除了绑定到应用服务器的 JTA 实现，Java 平台上也存在几个**独立的成熟 JTA 实现产品**：

| 产品 | 主页 |
|---|---|
| **JOTM** | http://jotm.objectweb.org/index.html |
| **Atomikos** | http://www.atomikos.com/home.html |
| **JBoss Transactions** | http://labs.jboss.com/jbosstm/ |

使用 JTA 进行分布式事务管理通常有**两种方式**：直接使用 JTA 接口的**编程式事务管理**，以及基于应用服务器的**声明性事务管理**。

**（1）JTA 编程事务管理**

通常使用 `javax.transaction.UserTransaction` 接口进行，各应用服务器都提供了针对它的 **JNDI 查找服务**。

```java
// 代码清单 18-4  使用 JTA 进行分布式事务管理的代码示例
try {
    UserTransaction ut = (UserTransaction)ctx.lookup("javax.transaction.UserTransaction");
    ut.begin();
    // 事务操作
    ut.commit();
} catch (NamingException e) {
    e.printStackTrace();
} catch (NotSupportedException e) {
    e.printStackTrace();
} catch (SystemException e) {
    e.printStackTrace();
} catch (SecurityException e) {
    e.printStackTrace();
} catch (IllegalStateException e) {
    e.printStackTrace();
} catch (RollbackException e) {
    e.printStackTrace();
} catch (HeuristicMixedException e) {
    e.printStackTrace();
} catch (HeuristicRollbackException e) {
    e.printStackTrace();
}
```

> [!warning] 这段代码的「反模式」价值
> 一次简单的事务界定（JNDI 查找 + begin + commit），却引出了 **7~8 个必须处理的异常**。这正是后文 18.3 要批判的「事务处理 API 的多样性」与「checked exception 泛滥」的直接例证。

在 EJB 中可直接通过 `javax.ejb.EJBContext` 获得 `UserTransaction` 引用（主要用于 **BMT，Bean Managed Transaction**）：

```java
UserTransaction ut = ctx.getUserTransaction();
```

**（2）JTA 声明性事务管理**

限于 **CMT（Container Managed Transaction）** 的情况。JTA 的使用只限于 EJB 容器内部，对应用程序**完全透明**；唯一要做的工作是在部署描述符中指定事务属性。

```xml
<!-- 代码清单 18-5  EJB CMT 声明式事务配置示例 -->
<enterprise-beans>
    <session>
        <display-name>your Enterprise Java Bean</display-name>
        <ejb-name>YourBean</ejb-name>
        <home>...</home>
        <remote>...</remote>
        <ejb-class>...YourBean</ejb-class>
        <session-type>Stateless</session-type>
        <transaction-type>Container</transaction-type>
    </session>
</enterprise-beans>
<assembly-descriptor>
    <container-transaction>
        <method>
            <ejb-name>YourBean</ejb-name>
            <method-name>*</method-name>
        </method>
        <trans-attribute>Required</trans-attribute>
    </container-transaction>
</assembly-descriptor>
```

- `<transaction-type>Container</transaction-type>`：让 **EJB 容器**来管理事务。
- `<trans-attribute>Required</trans-attribute>` + `<method-name>*</method-name>`：所有方法执行都需要相应事务支持。
- 效果：应用程序内部再也不用充斥各种事务管理的相关代码。

#### 18.2.2 基于 JCA 的分布式事务管理（p367）

- **JCA 规范主要面向 EIS（Enterprise Information System）集成**：通过为遗留 EIS 系统和 Java EE 应用服务器指定**统一的通信标准**，实现各种服务上的互通。
- 应用服务器通过 JCA 把 EIS 系统集成进来后，EIS 系统中的事务资源也可以加入 Java EE 应用的**全局事务**。
- ⚠️ 关键结论：**要在应用程序中控制这种跨系统的分布式事务，最终还是通过 JTA 来进行的，JCA 更多提供的是「资源集成」。**

> [!note] 一句话总结
> **在 Java 平台上管理分布式事务，JTA 是唯一的标准接口。** JCA 负责「把资源接进来」，JTA 负责「把事务管起来」。

#### 18.3 继续前行之前的反思（p367）

Java 平台的事务管理 API「高中低档一应俱全」是好事，但**过多的事务管理策略选择**也造成问题：

**问题 1：局部事务的管理绑定到了具体的数据访问方式**

| 数据访问技术 | 控制局部事务必须使用的 API |
|---|---|
| JDBC | `java.sql.Connection` |
| Hibernate | `org.hibernate.Session` + `org.hibernate.Transaction` |
| 其他（JDO / TopLink / JPA …） | 各自特定的数据访问 API |

后果：事务管理代码与数据访问代码甚至业务逻辑代码**相互混杂**；若不做逻辑隔离，直接导致数据访问代码和业务逻辑代码的**可重用性降低**，事务管理代码在数据访问层和业务服务层**到处散落**。
根因：各种数据访问方式只提供了**简单的事务 API**，但**没有更高层次的抽象**来隔离事务与数据访问的过紧耦合。

**问题 2：事务的异常处理**

- 事务处理过程中出现的异常应该都是**不可恢复**的 → 应该抛出 **unchecked exception**，并且有**一个统一的父类**便于客户端处理。
- 现状：① 没有一个**统一的事务相关异常体系**；② 许多事务管理代码抛出的依然是 **checked exception**，强制客户端捕捉处理（`UserTransaction` 一次简单界定引出七八个异常）。

**问题 3：事务处理 API 的多样性**

- 对开发人员来说，所谓事务管理最多也就是**界定一下事务边界**（规定事务在什么地方开始、什么地方结束）。
- 但为了达到这个目的，却要在各种数据访问 API 或 JTA 之间徘徊。**多种选择的优势反而变得繁杂而不易管理。**

**问题 4：CMT 声明式事务的局限**

- CMT 优点：业务对象中不混杂任何事务管理代码，通过简单配置交由容器管理，**很好地分离了事务管理与具体数据资源访问之间的耦合**。
- 局限：**必须借助 EJB 容器**（且组件须以 EJB 形式实现）才能得到这种好处。要么花钱买应用服务器授权，要么为并不强烈需要应用服务器的应用引入应用服务器——**都不太容易让人接受**。

> [!note] 由此引出 Spring 事务抽象框架要解决的 4 个问题（承上启下的关键）
> 1. 能否对众多基于数据访问 API 的**局部事务操作**进行合理抽象，隔离事务管理与数据资源访问的过分耦合？
> 2. 能否在合适的地方将各种场景下事务处理抛出的 **checked exception** 进行合适的**转译**，屏蔽因使用不同事务 API 造成的差异性？
> 3. 既然事务管理需求本质上就是**事务界定**，能否对**事务界定操作进行统一抽象**，以统一编程模型进行事务管理？
> 4. 能否突破**必须依赖 EJB 容器**的限制，寻求一种能够为**普通 Java 对象（POJO）提供声明式事务**的方式？
>
> → **Spring 的事务抽象框架正是这个解决方案。**

#### 18.4 小结（p369）

回顾了 Java 平台上事务管理的相关内容（局部事务与全局事务的支持），并对现有支持进行了剖析，表达了改进想法。接下来正式开始 Spring 事务抽象层之旅。

> [!question] 第 18 章 自测题
> 1. JDBC / Hibernate / JMS 各自的局部事务控制 API 是什么？
> 2. 书中「connection」一词在事务语境下的准确含义是什么？
> 3. `javax.jms.Connection.createSession()` 的第一个参数设为 `true` 意味着什么？
> 4. JCA 管理局部事务用的是哪个接口？它有什么部署限制？
> 5. JTA 规范本身是接口还是实现？列举 3 个独立的 JTA 实现产品。
> 6. 代码清单 18-4 使用 `UserTransaction` 时要处理哪几个异常？这说明了什么？
> 7. BMT 与 CMT 分别是什么？EJB 中如何取得 `UserTransaction`？
> 8. 代码清单 18-5 中 `<transaction-type>` 与 `<trans-attribute>` 分别起什么作用？
> 9. JCA 与 JTA 在分布式事务中的分工是什么？为什么说「JTA 是唯一标准接口」？
> 10. 作者总结的 Java 平台事务管理四大问题分别是什么？
> 11. Spring 事务抽象框架要解决的 4 个问题是什么？

---

### 第 19 章 Spring 事务王国的架构（p370）

> [!tip] 本章定位
> Spring 事务框架将事务管理相关的关注点进行**适当分离**并**合理抽象**，打造了一套使用方便却功能强大的事务管理「利器」：
> - 可按**统一的编程模型**进行事务编程，不用关心所使用的数据访问技术以及具体访问什么类型的事务资源；
> - 与 Spring 的**数据访问支持紧密结合**；
> - 结合 **AOP** 框架，带来**原来只有 CMT 才有的声明式事务管理**，却**无需绑定到任何应用服务器**。

> [!note] 设计理念的基本原则（一句话）
> **让事务管理的关注点与数据访问关注点相分离。**
> - 在业务层使用事务的抽象 API 进行**事务界定**时，不需要关心事务资源是什么——对**不同事务资源**的管理由相应的框架实现类操心。
> - 在数据访问层对可能参与事务的数据资源进行访问时，只需要使用相应的**数据访问 API**——当前事务资源如何参与事务由事务框架类打理。
>
> 两个关注点清晰分离后，开发人员唯一要关心的就是：**通过抽象后的事务管理 API 对当前事务进行界定**。

```java
// 代码清单 19-1  使用事务管理抽象 API 进行事务界定的代码示例
public class FooService
{
    private PlatformTransactionManager transactionManager;

    public void serviceMethod()
    {
        TransactionDefinition definition = ...;
        TransactionStatus txStatus = getTransactionManager().getTransaction(definition);
        try
        {
            // dao1.doDataAccess();
            // dao2.doDataAccess();
            // ...
        }
        catch (DataAccessException e)
        {
            getTransactionManager().rollback(txStatus);
            throw e;
        }
        catch (OtherNecessaryException e)
        {
            getTransactionManager().rollback(txStatus);
            throw e;
        }
        getTransactionManager().commit(txStatus);
    }

    public PlatformTransactionManager getTransactionManager() {
        return transactionManager;
    }

    public void setTransactionManager(PlatformTransactionManager transactionManager) {
        this.transactionManager = transactionManager;
    }
}
```

> [!note] 这段代码的重大意义
> **不管数据访问方式如何变换，事务管理实现也可以岿然不动。** 有了统一的事务管理编程模型，「声明式事务管理」就很自然地成为**锦上添花**之作——从此事务管理就是事务管理，数据访问只关心数据访问。

#### 19.1 统一中原的过程（p370）

**核心接口定义**

`org.springframework.transaction.PlatformTransactionManager` 是 Spring 事务抽象架构的**核心接口**，主要作用是为应用程序提供**事务界定的统一方式**：

```java
public interface PlatformTransactionManager {
    TransactionStatus getTransaction(TransactionDefinition definition) throws TransactionException;
    void commit(TransactionStatus status) throws TransactionException;
    void rollback(TransactionStatus status) throws TransactionException;
}
```

> [!tip] 战略比喻
> `PlatformTransactionManager` 是整个事务抽象策略的**顶层接口**，就好像**战略蓝图**；战略的具体实施则由相应的 `PlatformTransactionManager` **实现类**来执行。

**先自己想一想：如果要实现一个针对 JDBC 的 `PlatformTransactionManager`，该怎么做？**

**第 1 步：认清问题——同一个事务中的多个 DAO 必须共用同一个 `Connection`**

- 层次划分清晰的应用：事务管理放在 **Service 层**，数据访问逻辑放在 **DAO 层**。
- 目的：① 不因把事务管理代码放在 DAO 层而降低数据访问逻辑的重用性；② 可在 Service 层根据逻辑决定提交或回滚。
- Service 对象通常需要在**同一个业务方法中调用多个 DAO 的方法**。

> [!info] 建议复习原书图表：第 371 页 - 图 19-1 普通情况下的事务管理代码
> 核心结论：JDBC 的局部事务控制由**同一个 `java.sql.Connection`** 完成，所以保证两个 DAO 的数据访问处于同一事务，就必须保证它们使用**同一个 Connection**。

**第 2 步：直觉方案 connection-passing —— 不可行**

```java
// 图 19-2  connection-passing 方式的事务管理代码
public void serviceMethod()
{
    Object txObject = transactionManager.beginTransaction();
    Connection connection = (Connection) txObject;
    dao1.doDataAccess(connection);
    dao2.doDataAccess(connection);
    transactionManager.commitTransaction(txObject);
}
```

> [!warning] 为什么 connection-passing 不可行（重要论证）
> - 只要把「获取 Connection 并设 AutoCommit」与「用 Connection 提交事务」的代码重构进 `beginTransaction()` / `commitTransaction()`，针对 JDBC 的局部事务整合看似「咫尺之遥」。
> - **但最致命的问题**：① 事务管理代码**无法摆脱 `java.sql.Connection` 的纠缠**；② **数据访问对象的定义被绑定到具体的数据访问技术**——现在用 JDBC 就要在 DAO 方法签名上声明 `java.sql.Connection`，那用 Hibernate 是不是又要声明 `Session`？
> - **结论：做法不可行，但「传递 Connection」的理念是对的，错的是实施方法。**

**第 3 步：正确方案——把事务资源绑定到当前调用线程**

> [!note] 核心机制（全书事务篇的基石）
> 把整个事务对应的 `java.sql.Connection` 实例放到**统一的一个地方**，无论谁要使用该资源，都从这同一个地方获取 → 解除事务管理代码与数据访问代码之间通过 `Connection` 的「**直接**」耦合。
> 具体流程：
> 1. 事务开始之前取得一个 `java.sql.Connection`；
> 2. 将这个 Connection **绑定到当前的调用线程**；
> 3. 数据访问对象在使用 Connection 进行数据访问时，**从当前线程上取得**这个绑定的实例；
> 4. 所有 DAO 都用这个 Connection 完成数据访问后，用它**提交或回滚事务**；
> 5. **解除**它到当前线程的绑定。

> [!info] 建议复习原书图表：第 373 页 - 图 19-3 `java.sql.Connection` 绑定到线程示意图
> 核心结论与比喻：`java.sql.Connection` 就像**大河上的一条船**，从启航（事务开始）到航程结束（事务完成）整个期间，大河沿岸都可以与该船打交道。至于发「木船」还是「铁轮」要看情况——**发 JDBC 的船就是 `Connection`，发 Hibernate 的船就是 `Session`**。

**第 4 步：原型代码**

```java
// 代码清单 19-2  TransactionResourceManager 原型定义代码示例
public class TransactionResourceManager
{
    private static ThreadLocal resources = new ThreadLocal();

    public static Object getResource()
    {
        return resources.get();
    }

    public static void bindResource(Object resource)
    {
        resources.set(resource);
    }

    public static Object unbindResource()
    {
        Object res = getResource();
        resources.set(null);
        return res;
    }
}
```

```java
// 代码清单 19-3  针对 JDBC 的 PlatformTransactionManager 原型
public class JdbcTransactionManager implements PlatformTransactionManager
{
    private DataSource dataSource;

    public JdbcTransactionManager(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    public TransactionStatus getTransaction(TransactionDefinition definition)
      throws TransactionException {
        Connection connection;
        try {
            connection = dataSource.getConnection();
            TransactionResourceManager.bindResource(connection);
            return new DefaultTransactionStatus(connection, true, true, false, true, null);
        }
        catch (SQLException e) {
            throw new CannotCreateTransactionException("can't get connection for tx", e);
        }
    }

    public void rollback(TransactionStatus txStatus) throws TransactionException {
        Connection connection = (Connection) TransactionResourceManager.unbindResource();
        try {
            connection.rollback();
        }
        catch (SQLException e) {
            throw new UnexpectedRollbackException("rollback failed with SQLException", e);
        }
        finally {
            try {
                connection.close();
            } catch (SQLException e) {
                // 记录异常信息，但通常不会有进一步有效的处理
            }
        }
    }

    public void commit(TransactionStatus txStatus) throws TransactionException {
        Connection connection = (Connection) TransactionResourceManager.unbindResource();
        try {
            connection.commit();
        }
        catch (SQLException e) {
            throw new TransactionSystemException("commit failed with SQLException", e);
        }
        finally {
            try {
                connection.close();
            } catch (SQLException e) {
                // 记录异常信息，但通常不会有进一步有效的处理
            }
        }
    }
}
```

DAO 侧直接从这个地方取连接：

```java
public class FooJdbcDao implements IDao {
    public void doDataAccess() {
        Connection con = (Connection) TransactionResourceManager.getResource();
        // ...
    }
}
```

> [!warning] 原型 ≠ 生产实现
> 作者明确说明：以上代码实例都是**简化后的模型**，不要试图应用于生产环境。原型代码永远只是原型，真正实现还要考虑很多东西（见下文两大遗留问题）。

**第 5 步：原型遗留的两个问题**

**（1）如何保证 `PlatformTransactionManager` 的相应方法以正确的顺序被调用？**
如果哪个方法没被正确调用，会造成**资源泄漏**以及事务管理代码混乱。→ 稍后介绍 Spring 编程式事务管理（`TransactionTemplate`）时会讲到 Spring 如何解决。

**（2）数据访问对象被强制依赖 `TransactionResourceManager`，且无事务场景取不到连接怎么办？**
- DAO 接口定义不再因 connection-passing 而改变契约了，但现在却**强制每个 DAO 使用 `TransactionResourceManager` 获取资源**。
- 如果当前 DAO 不想参与跨多个数据操作的事务，甚至**不想/不能使用**类似的事务管理支持，是否就取不到 Connection 了？

> [!note] 答案——`DataSourceUtils`（与第四部分无缝衔接的关键）
> 还记得第四部分讲过的 `org.springframework.jdbc.datasource.DataSourceUtils` 工具类吗？当时只强调了它提供的**异常转译**能力；实际上，**`DataSourceUtils` 最主要的工作是对 Connection 的管理**：
> - 它会从类似 `TransactionResourceManager` 的类（Spring 中对应 `org.springframework.transaction.support.TransactionSynchronizationManager`）那里获取 Connection 资源；
> - 如果当前线程**之前没有绑定任何 Connection**，它就通过数据访问对象的 `DataSource` 引用**获取新的 Connection**；
> - 否则就使用**绑定的那个 Connection**。
>
> **这就是为什么强调：当我们要使用 Spring 提供的事务支持时，必须通过 `DataSourceUtils` 来获取连接。** 它提供了 Spring 事务管理框架在数据访问层所需的基础设施中不可或缺的一部分。
> 而 `JdbcTemplate` 等类**内部已经使用 `DataSourceUtils` 来管理连接**，所以我们不用操心这些细节。**从这里也可以看出，Spring 的事务管理与它的数据访问框架是紧密结合的。**

> [!info] 各数据访问技术对应的 Utils 类（对照记忆）
> | 数据访问技术 | 对应的 Utils 工具类 |
> |---|---|
> | JDBC | `DataSourceUtils` |
> | Hibernate | `SessionFactoryUtils` |
> | JDO | `PersistenceManagerFactoryUtils` |
>
> 它们的作用与 `DataSourceUtils` 相同：除了提供**异常转译**功能，更多地被用于**数据访问资源的管理工作**，以配合对应的 `PlatformTransactionManager` 实现类进行事务管理。

> [!tip] 举一反三
> 各个 `PlatformTransactionManager` 实现类的**基本思路与原型基本吻合**。理解了针对 JDBC 的实现，其他实现类基本上就是**平推**。

#### 19.2 和平年代（p376）

> [!note] Spring 事务抽象的 3 个主要接口
> `PlatformTransactionManager`、`TransactionDefinition`、`TransactionStatus`，三者以 `PlatformTransactionManager` 为中心，**互为犄角**（作者戏称有点儿「晋西北铁三角」的味道）。

| 接口 | 职责 |
|---|---|
| `org.springframework.transaction.PlatformTransactionManager` | **负责界定事务边界** |
| `org.springframework.transaction.TransactionDefinition` | **负责定义事务相关属性**，包括隔离级别、传播行为等；`PlatformTransactionManager` 将**根据**它的属性定义来开启相关事务 |
| `org.springframework.transaction.TransactionStatus` | 事务开启之后到事务结束期间的**事务状态**由它负责；也可以通过它对事务进行**有限的控制** |

> [!info] 建议复习原书图表：第 376 页 - 图 19-4 Spring 事务抽象接口关系图
> 核心结论：三接口以 `PlatformTransactionManager` 为中心互为犄角——`PM.getTransaction(Definition) → Status → PM.commit/rollback(Status)`。

#### 19.2.1 TransactionDefinition（p376）

**（1）接口定义了哪些事务属性**

- 事务的**隔离（Isolation）级别**
- 事务的**传播行为（Propagation Behavior）**
- 事务的**超时时间（Timeout）**
- 是否为**只读（Readonly）**事务

**隔离级别常量（5 个）**

| 常量 | 对应隔离级别 | 效果 |
|---|---|---|
| `ISOLATION_DEFAULT` | 使用**数据库默认**的隔离级别 | 通常情况下是 `Read Committed` |
| `ISOLATION_READ_UNCOMMITTED` | Read Uncommitted | 无法避免脏读、不可重复读和幻读 |
| `ISOLATION_READ_COMMITTED` | Read Committed | 可避免脏读，无法避免不可重复读和幻读 |
| `ISOLATION_REPEATABLE_READ` | Repeatable Read | 可避免脏读和不可重复读，不能避免幻读 |
| `ISOLATION_SERIALIZABLE` | Serializable | 可避免脏读、不可重复读、幻读；**并发性效率最低** |

**传播行为（Propagation Behavior）——核心考点**

> [!note] 定义
> 事务的传播行为表示**整个事务处理过程所跨越的业务对象，将以什么样的行为参与事务**（将在**声明式事务**中更多地依赖该属性）。
> 示例：`FoobarService` 调用 `FooService` 和 `BarService` 两个方法时，两个业务方法可以**各自指定**自己的事务传播行为。

> [!info] 建议复习原书图表：第 377 页 - 图 19-5 业务方法的传播行为
> 核心结论：`FooService` 的传播行为指定为 **Required** → 当前存在事务则**加入**当前事务（直接加入 `FoobarService` 启动的事务 1）；`BarService` 的传播行为指定为 **RequiresNew** → 无论当前是否存在事务都**重新启动一个事务**（使用自己启动的事务 2）。

> [!warning] `PROPAGATION_NESTED` 是 **Spring 特有**的，其余传播行为的语义与 EJB CMT 基本相同。

| 传播行为 | 语义 | 典型场景 |
|---|---|---|
| **`PROPAGATION_REQUIRED`** | 当前存在事务则**加入**；不存在则**创建新事务**。总之**至少保证在一个事务中运行** | **默认传播行为**，最常用 |
| **`PROPAGATION_SUPPORTS`** | 当前存在事务则**加入**；不存在事务则**直接执行**（非事务方式） | 查询方法。若当前被其他已开启事务的方法调用，可加入并**洞察**当前事务对数据资源所做的更新 |
| **`PROPAGATION_MANDATORY`** | **强制要求当前存在事务**，不存在则**抛出异常** | 某方法需要事务支持，但**自身又不管理事务提交或回滚**。可参照《Java Transaction Design Strategies》一书对 REQUIRED 与 MANDATORY 的比较 |
| **`PROPAGATION_REQUIRES_NEW`** | 不管当前是否存在事务，**都创建新事务**；若当前存在事务则将其**挂起（Suspend）** | 某业务对象所做的事情**不想影响到外层事务**。例：业务方法要更新日志信息，即使日志更新失败，也不想因其回滚而影响外层事务成功提交 |
| **`PROPAGATION_NOT_SUPPORTED`** | **不支持当前事务**，在**没有事务**的情况下执行；若当前存在事务，原则上将其**挂起**（是否支持挂起要看对应的 `PlatformTransactionManager` 实现） | 与 `SUPPORTS` 的区别见下 |
| **`PROPAGATION_NEVER`** | **永远不需要**当前存在事务；如果存在当前事务，则**抛出异常** | 强制非事务执行 |
| **`PROPAGATION_NESTED`** | 存在当前事务则在当前事务的一个**嵌套事务**中执行；否则与 `PROPAGATION_REQUIRED` 行为类似（创建新事务） | 见下文详解 |

> [!note] `PROPAGATION_SUPPORTS` vs `PROPAGATION_NOT_SUPPORTED`（图 19-6）
> 场景：`A.service()` 先更新数据库，然后调用 `B.service()` 进行查询。
> - `B.service()` 为 **SUPPORTS** → 会加入 A 的事务，**能读取** A 之前所做的最新更新结果。
> - `B.service()` 为 **NOT_SUPPORTED** → 事务被挂起，**无法读取**最新更新结果（因为 A 的事务此时尚未提交，除非隔离级别是 Read Uncommitted）。

> [!info] 建议复习原书图表：第 379 页 - 图 19-7 `PROPAGATION_REQUIRES_NEW` 与 `PROPAGATION_NESTED` 创建的事务的区别
> 核心结论（高频考点）：
> - **`REQUIRES_NEW`**：新事务与外层事务属于**同一个「档次」，地位相同**。新事务运行时**外层事务被暂时挂起**；二者**拥有各自独立的状态而互不干扰**。
> - **`NESTED`**：创建的嵌套事务**寄生于当前外层事务，地位比外层事务「小一号」**。内部嵌套事务运行时**外层事务也处于 active 状态**；它是外层事务的**内部子事务（Sub-Transaction）**，处理内容属于外层事务的一部分，**不能独立于外层事务而存在**，并且**与外层事务共有事务状态**。这也是它被称为「内部嵌套事务」的原因。

`PROPAGATION_NESTED` 的典型应用场景——**把大事务划分为多个小事务，外层事务根据各内部嵌套事务的执行结果选择不同流程**：

```java
// 代码清单 19-4  嵌套事务使用示例代码

/**
 * PROPAGATION_REQUIRED
 */
A.service()
{
    try {
        // PROPAGATION_NESTED
        B.service();
    }
    catch (Exception e) {
        // PROPAGATION_NESTED
        C.service();
    }
}
```

> [!note] 场景解释
> `A.service()` 调用 `B.service()` 向数据库插入一批业务数据；当插入出错（如**主键冲突**）时，在当前事务中捕捉前一个方法抛出的异常，然后选择另一个更新数据的业务方法 `C.service()` 来执行。此时把 B、C 的传播行为指定为 `PROPAGATION_NESTED`。
> ⚠️ 作者附注：如果只是检测单条数据插入的主键冲突然后改为更新，更多时候会直接在**一个数据访问方法**中解决。

> [!warning] `PROPAGATION_NESTED` 的支持度（易错点）
> **并非所有 `PlatformTransactionManager` 实现都支持 `PROPAGATION_NESTED`。**
> - 目前只有 `org.springframework.jdbc.datasource.DataSourceTransactionManager` 在**使用 JDBC 3.0 数据库驱动**的情况下才支持（当然数据库和相应驱动也需提供支持）；
> - 某些 `JtaTransactionManager` 也可能提供支持，但 **JTA 规范并没有要求**提供对嵌套事务的支持。
>
> 传播行为的使用最好建立在充分理解的基础上；**除非特殊场景，`PROPAGATION_REQUIRED` 是最常用的选择。**

**超时与只读**

- `TransactionDefinition` 提供 `TIMEOUT_DEFAULT` 常量定义，用于指定事务的**超时时间**；`TIMEOUT_DEFAULT` **默认值为 -1**，表示采用当前事务系统默认的超时时间。可通过 `TransactionDefinition` 的具体实现类提供**自定义**的事务超时时间。
- 最后一个重要信息：将要创建的是否是一个**只读（Readonly）**事务。
  - ⚠️ 只读事务**仅仅是给相应的 ResourceManager 提供一种优化的提示**，**最终是否提供优化由具体的 ResourceManager 决定**。
  - 对于一些查询来说，通常希望它们采用只读事务。

**（2）`TransactionDefinition` 相关实现——「两派」**

> [!info] 建议复习原书图表：第 381 页 - 图 19-8 `TransactionDefinition` 继承层次图
> 核心结论：按**编程式事务**场景和**声明式事务**场景划分为两个分支——这只是出于「每个类在相应场景中出现的频率」考虑，并**不是说**声明式场景的实现类不能在编程式场景中使用。

| 实现类 | 位置 | 要点 |
|---|---|---|
| **`DefaultTransactionDefinition`** | `org.springframework.transaction.support` | `TransactionDefinition` 的**默认实现类**，提供各事务属性的默认值，可通过 setter 更改 |
| **`TransactionTemplate`** | `org.springframework.transaction.support` | Spring 提供的**编程式事务管理模板方法类**；它直接（继承/实现）`DefaultTransactionDefinition`，所以使用时可直接通过 `TransactionTemplate` 本身提供事务控制属性 |
| **`TransactionAttribute`** | `org.springframework.transaction.interceptor` | **继承 `TransactionDefinition` 的接口定义**，主要面向使用 **Spring AOP 进行声明式事务管理**的场合 |
| **`DefaultTransactionAttribute`** | 同上 | `TransactionAttribute` 的默认实现类，**同时继承 `DefaultTransactionDefinition`**，在其基础上增加了 `rollbackOn` 的实现 |
| **`RuleBasedTransactionAttribute`** | 同上 | 允许**同时指定多个回滚规则** |
| **`DelegatingTransactionAttribute`** | 同上 | **抽象类**，存在目的就是**被子类化**；会把所有方法调用**委派**给另一个具体的 `TransactionAttribute` 实现类 |

**`DefaultTransactionDefinition` 的默认值（必须背下来）**

```text
propagationBehavior = PROPAGATION_REQUIRED
isolationLevel      = ISOLATION_DEFAULT
timeout             = TIMEOUT_DEFAULT
readonly            = false
```

**`TransactionAttribute` 新增的方法**

```java
boolean rollbackOn(Throwable ex);
```

> [!note] 意义
> 通过这个新增方法，我们可以**通过声明的方式指定业务方法在抛出哪些异常的情况下可以回滚事务**。
> `DefaultTransactionAttribute` 的实现指定了：**当异常类型为 unchecked exception 的情况下将回滚事务**。（这与第 13 章「数据访问异常体系」的设计理念一脉相承。）

**`RuleBasedTransactionAttribute` 的回滚规则**

- 允许同时指定**多个回滚规则**；
- 这些规则以包含 `org.springframework.transaction.interceptor.RollbackRuleAttribute` 或 `org.springframework.transaction.interceptor.NoRollbackRuleAttribute` 的 **List** 形式提供；
- `rollbackOn` 将使用传入的**异常类型与这些回滚规则进行匹配**，然后再决定是否回滚事务。

> [!warning] `DelegatingTransactionAttribute` 的使用注意
> 它会将所有方法调用委派给另一个具体的 `TransactionAttribute` 实现类（如 `DefaultTransactionAttribute` 或 `RuleBasedTransactionAttribute`）。
> **如果不是简单的直接委派（即附加了自己的逻辑），否则实现一个 `DelegatingTransactionAttribute` 是没有任何意义的。**

#### 19.2.2 TransactionStatus（p382）

`org.springframework.transaction.TransactionStatus` 接口定义表示**整个事务处理过程中的事务状态**，更多时候将在**编程式事务**中使用。

> [!note] 事务处理过程中可以用 `TransactionStatus` 做的三件事
> 1. 使用 `TransactionStatus` 提供的相应方法**查询事务状态**；
> 2. 通过 **`setRollbackOnly()`** 方法标记当前事务以使其**回滚**；
> 3. 如果相应的 `PlatformTransactionManager` **支持 Savepoint**，可以通过 `TransactionStatus` 在**当前事务中创建内部嵌套事务**。

> [!info] 建议复习原书图表：第 382 页 - 图 19-9 `TransactionStatus` 继承层次
> 核心结论：
> - **`org.springframework.transaction.SavepointManager`**：在 **JDBC 3.0** 的基础上，对 **Savepoint** 的支持提供的抽象。通过继承 `SavepointManager`，`TransactionStatus` 获得**管理 Savepoint 的能力**，从而支持创建**内部嵌套事务**（这正是 `PROPAGATION_NESTED` 的底层依托）。
> - **`AbstractTransactionStatus`**（`org.springframework.transaction.support`）：`TransactionStatus` 的抽象类实现，主要为其他实现子类提供一些「公共设施」。它下面主要有两个子类：
>   - **`DefaultTransactionStatus`** —— Spring 事务框架**内部使用的主要** `TransactionStatus` 实现类，各个 `TransactionManager` 的实现大都借助它来承载事务状态信息；
>   - **`SimpleTransactionStatus`** —— 在 Spring 框架内部的实现中**没有使用到**，目前来看**主要用于测试目的**。

#### 19.2.3 PlatformTransactionManager（p382）

> [!note] 设计模式
> `PlatformTransactionManager` 的整个抽象体系基于 **Strategy 模式**：由 `PlatformTransactionManager` 对**事务界定**进行统一抽象，而**具体的界定策略的实现**则交由具体的实现类。

**（1）实现类概览**

`PlatformTransactionManager` 的实现类可划分为**面向局部事务**和**面向全局事务**两个分支。

**表 19-1 数据访问技术与 `PlatformTransactionManager` 实现类对应关系（必背表）**

| 数据访问技术 | `PlatformTransactionManager` 实现类 |
|---|---|
| JDBC / iBATIS | `DataSourceTransactionManager` |
| Hibernate | `HibernateTransactionManager` |
| JDO | `JdoTransactionManager` |
| JPA (Java Persistence API) | `JpaTransactionManager` |
| TopLink | `TopLinkTransactionManager` |
| JMS | `JmsTransactionManager` |
| JCA LocalTransaction | `CciLocalTransactionManager` |

> [!note] 关于 `CciLocalTransactionManager`
> - **CCI** = **Common Client Interface** 的缩写。
> - `CciLocalTransactionManager` 主要面向 **JCA 的局部事务**。
> - 本书不打算对 JCA 集成做过多阐述；若实际项目需要使用 JCA 进行 EIS 系统集成，可从 Spring 参考文档获取相关信息。
>
> **有了这些实现类，使用 Spring 事务抽象框架时，只需要根据当前使用的数据访问技术选择对应的 `PlatformTransactionManager` 实现类即可。**

> [!tip] 混合数据访问技术的经典提示（高频面试题）
> 如果应用程序需要**同时使用 Hibernate 以及 JDBC（或 iBATIS）**进行数据访问，那么可以使用 **`HibernateTransactionManager`** 对基于 Hibernate 和 JDBC（或 iBATIS）的事务进行**统一管理**——**只要 Hibernate 的 `SessionFactory` 和 JDBC（或 iBATIS）引用的是同一个 `DataSource`**。
> **为什么？** 因为 `HibernateTransactionManager` 会把 Hibernate 的 `Session`/`Transaction` 对应的底层 `Connection` 绑定到当前线程；JDBC / iBATIS 侧通过 `DataSourceUtils`（`JdbcTemplate` 内部已使用）从线程上取连接，二者取到的就是**同一个 `Connection`**，自然处于同一事务中。

**（2）面向全局事务的实现类：`JtaTransactionManager`（p383）**

`org.springframework.transaction.jta.JtaTransactionManager` 是 Spring 提供的支持分布式事务的 `PlatformTransactionManager` 实现。

> [!note] 为什么需要 `JtaTransactionManager` 而不是直接用 JTA？（直接使用 JTA 规范接口的 2 个问题）
> 1. **`UserTransaction` 接口使用复杂**（一长串异常处理已在代码清单 18-4 见过），且它公开的**事务管理能力有限**——对于事务的**挂起（Suspend）**以及**恢复（Resume）**操作，**只有 JTA 的 `TransactionManager` 才支持**。
> 2. **JTA 规范并没有明确要求对 `TransactionManager` 的支持** → 虽然当下各个 JTA 提供商都提供了 `TransactionManager` 的实现，但在应用服务器中**公开的位置各有差异**。为了进一步支持 `REQUIRES_NEW` 和 `NOT_SUPPORTED` 之类需要挂起/恢复的传播行为，需要通过**不同的方式**来获取不同 JTA 提供商公开的 `TransactionManager` 实现。

`JtaTransactionManager` 对**各种 JTA 实现**提供的分布式事务支持进行了**统一封装**，但它所有的事务管理操作**最终都会委派给具体的实现**完成。

> [!tip] 扩展点
> - 典型场景：直接使用 `JtaTransactionManager` 即可。
> - 若需要使用各 JTA 产品的 `TransactionManager` 特性，可以为 `JtaTransactionManager` **注入**这些 JTA 产品 `javax.transaction.TransactionManager` 的实现（可通过应用服务器获取，也可直接使用本地定义的独立 JTA 实现如 JOTM / Atomikos 的 `TransactionManager`）。
> - **能够为 `JtaTransactionManager` 提供具体的 `TransactionManager` 实现，为我们扩展 `JtaTransactionManager` 提供了很好的一个切入点。**

**`JtaTransactionManager` 的子类**

| 子类 | 面向场景 |
|---|---|
| `OC4JJtaTransactionManager` | 基于 **Oracle OC4J** 的 JTA 分布式事务管理 |
| `WebLogicJtaTransactionManager` | 基于 **WebLogic** 的 JTA 分布式事务管理 |

> [!warning] 选型建议（原书明确观点）
> 在这些特定服务器情况下，需要使用具体子类代替通常的 `JtaTransactionManager`。
> 但**大多数情况下，较好的做法是**：使用 Spring 提供的 **FactoryBean 机制**来获取不同 JTA 提供商提供的 `TransactionManager` 实现，然后**注入** `JtaTransactionManager` 使用。
> `org.springframework.transaction.jta` 包下，Spring 提供了面向 **JOTM、WebLogic 和 WebSphere** 的 `TransactionManager` 查找 FactoryBean 实现；如有需要也可自行实现其他产品的查找 FactoryBean。

> [!note] 事务管理策略转换的成本（Spring 事务抽象的最大价值之一）
> 有了 Spring 的事务抽象框架，**事务管理策略的转换也只是简单的配置文件变更**：
> - 最初只需处理单一资源的事务管理 → 选用局部场景中面向具体数据访问技术的 `PlatformTransactionManager` 实现（最佳选择）。
> - 后来需要引入分布式资源的事务管理 → 只是从某个局部 `PlatformTransactionManager` 实现**转向 `JtaTransactionManager`**。
> - 无论编程式注入还是通过 **IoC容器** 注入，对应用程序都不会造成很大冲击。

**（3）窥一斑而知全豹：`DataSourceTransactionManager` 剖析（p384）**

`PlatformTransactionManager` 的各个子类在实现时基本遵循**统一的结构和理念**，所以选择 `DataSourceTransactionManager` 作为切入点。开始前先了解 3 个概念：

| 概念 | 说明 |
|---|---|
| **transaction object** | 承载了**当前事务的必要信息**，`PlatformTransactionManager` 实现类可以根据它所提供的信息来决定如何处理当前事务。概念类似于 JTA 规范中的 `javax.transaction.Transaction` 定义 |
| **`TransactionSynchronization`** | 可以注册到事务处理过程中的**回调接口**，就像是事务处理的**事件监听器**。当事务处理的某些规定时点发生时，会调用它上面的一些方法来执行相应回调逻辑（如在事务完成后清理相应的系统资源）。Spring 定义的 `TransactionSynchronization` 类似于 JTA 的 `javax.transaction.Synchronization`，但**提供了更多的回调方法** |
| **`TransactionSynchronizationManager`** | 类似于 JTA 的 `javax.transaction.TransactionSynchronizationRegistry`，通过它来管理 `TransactionSynchronization`、当前事务状态以及**具体的事务资源**。它就是原型中提到的 `java.sql.Connection` / Hibernate `Session` **绑定资源的目的地**。从名字也可看出，它更多关注与事务相关的 Synchronization 的管理 |

> [!warning] 概念适用范围
> 这些概念**只限于局部场景中对应的 `PlatformTransactionManager` 实现类**使用；`JtaTransactionManager` 直接使用对应 JTA 产品提供的设施（记得吗？`JtaTransactionManager` 的最终工作都委派给具体的 JTA 实现产品）。

**（4）设计模式：Strategy + 模板方法（p385）**

> [!info] 建议复习原书图表：第 385 页 - 图 19-10 `DataSourceTransactionManager` 的实现层次
> 核心结论：
> - 从**顶层抽象**层次看，整个框架以 **Strategy 模式**为基础：`PlatformTransactionManager` 作为顶层抽象接口，具体实现交给不同的实现类，使用对象可根据场景选择或替换。
> - 从**各个实现类的继承层次**看，Spring 事务框架的实现更多地依赖 **模板方法模式**。

`org.springframework.transaction.support.AbstractPlatformTransactionManager` 是 `DataSourceTransactionManager` 的父类，以模板方法的形式封装了**固定的事务处理逻辑**，将与**事务资源相关**的操作以 `protected` 或 `abstract` 方法的形式留给子类实现。

> [!note] `AbstractPlatformTransactionManager` 替子类实现的固定事务内部处理逻辑（6 条）
> 1. 判定是否存在当前事务，然后根据判断结果执行不同的处理逻辑；
> 2. 结合是否存在当前事务的情况，根据 `TransactionDefinition` 中指定的**传播行为**的不同语义执行后继逻辑；
> 3. 根据情况**挂起或者恢复**事务；
> 4. 提交事务之前检查 **readonly** 字段是否被设置，如果是的话，**以事务的回滚代替事务的提交**；
> 5. 在事务回滚的情况下，**清理并恢复事务状态**；
> 6. 如果事务的 synchronization 处于 active 状态，在事务处理的规定时点**触发注册的 Synchronization 回调接口**。

**主要模板方法（都是 `final` / `protected final`，子类无法覆写）**

```java
public final TransactionStatus getTransaction(TransactionDefinition definition) throws TransactionException
public final void rollback(TransactionStatus status) throws TransactionException
public final void commit(TransactionStatus status) throws TransactionException
protected final SuspendedResourcesHolder suspend(Object transaction) throws TransactionException
protected final void resume(Object transaction, SuspendedResourcesHolder resourcesHolder) throws TransactionException
```

**（5）`getTransaction(TransactionDefinition)` 处理流程（p386）**

主要目的是**开启一个事务**，但需要先判断之前是否存在事务：存在则根据传播行为决定**挂起当前事务还是抛出异常**；不存在也要根据传播行为语义决定如何处理。

> [!note] 作者说明
> 因为 UML Sequence 图对于条件判断等逻辑无法以恰当方式表示，画 Activity 图又过大不便显示，所以最后决定以**文字描述**的方式进行。

**步骤 1：获取 transaction object，判断是否存在当前事务**

```java
Object transaction = doGetTransaction();
```

两点申明：
- 获取的 transaction object **类型因具体实现类不同而异**：`DataSourceTransactionManager` 返回 `DataSourceTransactionManager.DataSourceTransactionObject` 类型实例，`HibernateTransactionManager` 返回 `HibernateTransactionManager.HibernateTransactionObject` 类型实例，等等。`AbstractPlatformTransactionManager` **不需要知道**具体类型，因为对 transaction object 的依赖都将通过**方法参数**传递，只要具体实现类取得参数后知道如何转型就行——所以这一步返回 **`Object` 类型**。
- `doGetTransaction()` 是 `getTransaction(TransactionDefinition)` 模板方法公开给子类实现的 **abstract 方法**。`DataSourceTransactionManager` 实现时，会从 `TransactionSynchronizationManager` 获取绑定的资源，然后添加到 `DataSourceTransactionObject` 之后返回；其他子类采用类似逻辑。

**步骤 2：获取 debug 日志状态（与事务流程关系不大）**

```java
boolean debugEnabled = logger.isDebugEnabled();
if (debugEnabled) {
    logger.debug("Using transaction object [" + transaction + "]");
}
```

`debugEnabled` 将以**方法参数**的形式在各方法调用间传递，以避免每次都调用 `logger.isDebugEnabled()`。

**步骤 3：检查 `TransactionDefinition` 参数合法性**

```java
if (definition == null) {
    // Use defaults if no transaction definition given.
    definition = new DefaultTransactionDefinition();
}
```

参数为 null 时创建 `DefaultTransactionDefinition` 实例以提供默认的事务定义数据。

**步骤 4：判断是否存在当前事务并分支处理**

```java
if (isExistingTransaction(transaction)) {
    // Existing transaction found -> check propagation behavior to find out how to behave.
    return handleExistingTransaction(definition, transaction, debugEnabled);
}
```

- 默认情况下 `isExistingTransaction(transaction)` 返回 **false**，需要具体子类根据情况**覆写**。
- `DataSourceTransactionManager` 的实现：

```java
DataSourceTransactionObject txObject = (DataSourceTransactionObject) transaction;
return (txObject.getConnectionHolder() != null && txObject.getConnectionHolder().isTransactionActive());
```

- `HibernateTransactionManager` 则将 transaction 强制转型为 `HibernateTransactionObject` 后根据其记载的信息判断。其他实现类依此类推。

> [!note] 关键认知
> 不管 `isExistingTransaction(transaction)` 返回结果如何，下面的处理**主体上都是以 `TransactionDefinition` 中的传播行为为中心**进行的。比如同样是 `PROPAGATION_REQUIRED`，在「存在当前事务」与「不存在当前事务」两种情况下处理不同——前者使用之前的事务，后者创建新事务。

**（a）存在当前事务 → `handleExistingTransaction(...)` 统一处理**

| 传播行为 | 处理方式 |
|---|---|
| **`PROPAGATION_NEVER`** | **抛出异常**并退出：`throw new IllegalTransactionStateException("Existing transaction found for transaction marked with propagation 'never'")`。由 `PROPAGATION_NEVER` 的语义决定 |
| **`PROPAGATION_NOT_SUPPORTED`** | **挂起当前事务**，然后返回。`Object suspendedResources = suspend(transaction);` 再 `return newTransactionStatus(definition, null, false, newSynchronization, debugEnabled, suspendedResources);` —— 因为不需要事务，返回的 `DefaultTransactionStatus` **不包含 transaction object 的信息**（构造方法第二个参数为 `null`） |
| **`PROPAGATION_REQUIRES_NEW`** | **同样挂起当前事务**，并**开始一个新的事务**并返回：先 `suspend(transaction)`，再 `doBegin(transaction, definition)`；若 `doBegin` 抛出 `TransactionException`，则 **`resume(transaction, suspendedResources)` 恢复之前挂起的事务**（若恢复也失败，日志记录 "Inner transaction begin exception overridden by outer transaction resume exception" 并抛出 resume 异常） |
| **`PROPAGATION_NESTED`** | 根据情况创建嵌套事务（通过 **Savepoint** 或 JTA 的 `TransactionManager`） |
| **`PROPAGATION_SUPPORTS` / `PROPAGATION_REQUIRED`** 等其他情况 | 直接构建 `TransactionStatus` 返回 |

`PROPAGATION_NESTED` 的分支细节（p388）：

```java
if (definition.getPropagationBehavior() == TransactionDefinition.PROPAGATION_NESTED) {
    if (!isNestedTransactionAllowed()) {
        throw new NestedTransactionNotSupportedException(
            "Transaction manager does not allow nested transactions by default - " +
            "specify 'nestedTransactionAllowed' property with value 'true'");
    }
    if (debugEnabled) {
        logger.debug("Creating nested transaction with name [" + definition.getName() + "]");
    }
    if (useSavepointForNestedTransaction()) {
        // Create savepoint within existing Spring-managed transaction,
        // through the SavepointManager API implemented by TransactionStatus.
        // Usually uses JDBC 3.0 savepoints. Never activates Spring synchronization.
        DefaultTransactionStatus status =
            newTransactionStatus(definition, transaction, false, false, debugEnabled, null);
        status.createAndHoldSavepoint();
        return status;
    }
    else {
        // Nested transaction through nested begin and commit/rollback calls.
        // Usually only for JTA: Spring synchronization might get activated here
        // in case of a pre-existing JTA transaction.
        doBegin(transaction, definition);
        boolean newSynchronization = (getTransactionSynchronization() != SYNCHRONIZATION_NEVER);
        return newTransactionStatus(definition, transaction, true, newSynchronization, debugEnabled, null);
    }
}
```

> [!note] `PROPAGATION_NESTED` 两条实现路径
> 1. **Savepoint 路径**（`useSavepointForNestedTransaction()` 默认返回 **true**）：`DataSourceTransactionManager` 支持使用 Savepoint 创建嵌套事务，通过 `TransactionStatus`（实现了 `SavepointManager`）创建相应 Savepoint 并返回。**通常使用 JDBC 3.0 savepoints，且从不激活 Spring synchronization。**
> 2. **nested begin / commit-rollback 路径**：`JtaTransactionManager` 要依赖于具体 JTA 产品的 `TransactionManager` 提供嵌套事务支持，因此它**需要覆写** `useSavepointForNestedTransaction()` 返回 false。

> [!note] `validateExistingTransaction`
> 若需要检查事务状态匹配情况，则对当前存在事务与传入 definition 中定义的**隔离级别与 Readonly 属性**进行检查，不吻合则抛出异常：
> ```java
> if (isValidateExistingTransaction()) {
>     // validate isolation
>     // validate read only
> }
> ```
> `AbstractPlatformTransactionManager` 的 `validateExistingTransaction` 属性**默认值为 `false`**。若想进一步加强事务属性之间的一致性，可将其设置为 `true`。

**（b）不存在当前事务**

- 传播行为是 **`PROPAGATION_MANDATORY`** → **抛出异常**（根据 MANDATORY 语义，理当如此）。
- 传播行为是 **`PROPAGATION_REQUIRED` / `PROPAGATION_REQUIRES_NEW` / `PROPAGATION_NESTED`** → **开启新的事务**：

```java
if (definition.getPropagationBehavior() == TransactionDefinition.PROPAGATION_REQUIRED ||
    definition.getPropagationBehavior() == TransactionDefinition.PROPAGATION_REQUIRES_NEW ||
    definition.getPropagationBehavior() == TransactionDefinition.PROPAGATION_NESTED) {
    SuspendedResourcesHolder suspendedResources = suspend(null);
    if (debugEnabled) { logger.debug("Creating new transaction with name [" + definition.getName() + "]:" + definition); }
    try {
        doBegin(transaction, definition);
    }
    catch (TransactionException ex) {
        resume(null, suspendedResources);
        throw ex;
    }
    boolean newSynchronization = (getTransactionSynchronization() != SYNCHRONIZATION_NEVER);
    return newTransactionStatus(definition, transaction, true, newSynchronization, debugEnabled, suspendedResources);
}
```

> [!question] 为什么在 `doBegin` 之前先调用**传入 null** 的 `suspend()`？
> 因为考虑到如果有注册的 Synchronization，需要**暂时将这些与将要开启的新事务无关的 Synchronization 先放一边**。

- 剩下的其他情况 → 返回**不包含任何 transaction object 的 `TransactionStatus`**。这种情况下虽然是「空的事务」，但**有可能需要处理**在事务过程中相关的 Synchronization。

`DataSourceTransactionManager` 的 `doBegin()`（p388）：首先检查传入的 transaction，提取必要信息判断之前是否存在绑定的 connection 信息；**如果没有，则从 `DataSource` 中获取新的 connection，然后将其 AutoCommit 状态改为 `false`，并绑定到 `TransactionSynchronizationManager`**。期间也会涉及事务定义的应用以及条件检查等逻辑。

> [!note] 小结
> 从 `getTransaction(TransactionDefinition)` 的逻辑可以看出：`AbstractPlatformTransactionManager` 更多关注的是**事务处理过程中的总体逻辑**，而跟**具体事务资源相关的处理则交给了具体的子类**来实现。

**（6）`rollback(...)` 与 `commit(...)`（p390）**

事务处理的完成有两种情况——回滚事务或提交事务。因为提交过程中可能需要处理回滚逻辑，以 `commit(TransactionStatus)` 的实现流程为主来看。

**第 1 步：检查 `rollBackOnly` 状态**

因为在事务处理过程中可以通过 `TransactionStatus` 的 **`setRollbackOnly()`** 方法标记事务回滚，所以 `commit(TransactionStatus)` 在具体提交事务之前会**检查 rollBackOnly 状态**；如果该状态被设置，那么**转而执行事务的回滚操作**。

> [!note] `rollback(TransactionStatus)` 的逻辑主要包含 3 点
> **① 回滚事务（又分 3 种情况）**
> - 如果是**嵌套事务** → 通过 `TransactionStatus` **释放 Savepoint**；
> - 如果 `TransactionStatus` 表示当前事务是**一个新的事务** → 调用子类的 **`doRollback(TransactionStatus)`** 真正回滚事务（abstract 方法，子类必须实现）。`DataSourceTransactionManager` 的实现是调用 `connection.rollback()`；`HibernateTransactionManager` 则使用 Session 对应的 `Transaction` 的 `rollback()` 方法；其他子类依此类推；
> - 如果当前存在事务，并且 **rollBackOnly 状态被设置** → 调用由子类实现的 **`doSetRollbackOnly(TransactionStatus)`**，各子类实现通常会将当前的 transaction object 的状态设置为 rollBackOnly。
>
> **② 触发 Synchronization 事件**
> 回滚时触发的事件比提交时**要少**，只有 `triggerBeforeCompletion(status)` 和 `triggerAfterCompletion(...)`。
>
> **③ 清理事务资源**
> - 设置 `TransactionStatus` 的 `completed` 为完成状态；
> - 清理与当前事务相关的 Synchronization；
> - 调用 **`doCleanupAfterCompletion()`** 释放事务资源，并**解除到 `TransactionSynchronizationManager` 的资源绑定**。对于 `DataSourceTransactionManager` 来说，就是**关闭数据库连接**，然后解除对 DataSource 对应资源的绑定；
> - 如果之前有挂起的事务，**恢复挂起的事务**。

**第 2 步：如果 rollBackOnly 状态没被设置，则执行正常的事务提交操作**

`commit(TransactionStatus)` 的其他逻辑与 `rollback(TransactionStatus)` 基本相似，只是几个具体操作有差别：

| 环节 | `commit` vs `rollback` 的差异 |
|---|---|
| 事务动作 | 回滚变成提交，也涉及几种情况：① 决定是否提前检测**全局的 rollBackOnly 标志**——如果最外层事务已被标记为 rollBackOnly 且 `failEarlyOnGlobalRollbackOnly` 为 true，则抛出 `UnexpectedRollbackException`（见代码清单 19-5）；② 提交事务之前发现 `TransactionStatus` 持有 Savepoint 则**释放它**（处理嵌套事务的提交）；③ 如果 `TransactionStatus` 表示要提交的事务是一个**新的事务**，则调用子类的 **`doCommit(TransactionStatus)`**（abstract 方法）实现提交——`DataSourceTransactionManager` 直接调用 `connection.commit()`，其他子类使用自身的局部事务 API |
| Synchronization 事件 | 触发的事件比 `rollback` 中**要多**，包括 `triggerBeforeCommit()`、`triggerBeforeCompletion()`、`triggerAfterCommit()` 和 `triggerAfterCompletion()` |
| 提交失败回滚 | 如果 `AbstractPlatformTransactionManager` 的 **`rollbackOnCommitFailure`** 状态被设置为 `true`，表示若事务提交过程中出现异常**需要回滚事务**；`commit(TransactionStatus)` 会捕获相应异常并检测到该字段被设置时回滚事务。**`rollbackOnCommitFailure` 的默认值是 `false`**，表示即使提交过程中出现异常，也不回滚事务 |
| 资源清理 | 与 `rollback(TransactionStatus)` 一样需要在最后进行事务资源清理 |

```java
// 代码清单 19-5  提前检测全局 rollBackOnly 标志的代码片段
boolean globalRollbackOnly = false;
if (status.isNewTransaction() || isFailEarlyOnGlobalRollbackOnly()) {
    globalRollbackOnly = status.isGlobalRollbackOnly();
}
if (globalRollbackOnly) {
    throw new UnexpectedRollbackException(
        "Transaction silently rolled back because it has been marked as rollback-only");
}
```

**（7）`suspend` 与 `resume`（p391）**

> [!note] 逻辑很好理解
> - **`suspend`**：把 `TransactionSynchronizationManager` 上当前事务对应的 **Synchronization 信息以及资源**获取到 **`SuspendedResourcesHolder`** 中，然后**解除这些绑定**。
> - **`resume`**：将 `SuspendedResourcesHolder` 中保持的信息**重新绑定**到 `TransactionSynchronizationManager`。

> [!tip] 回看原型的意义
> 如果将 `AbstractPlatformTransactionManager` 中处理 **Synchronization 回调**以及**事务传播行为**的逻辑剥离一下，就会发现：整个的逻辑流程就是**本章开始部分展示的实现原型**所表达的那样。

> [!info] 建议复习原书图表：第 392 页 - 图 19-11 模板类与实现类之间的纽带
> 核心结论：`AbstractPlatformTransactionManager` 需要子类实现或者覆写的方法一览（三个子类分支 `DataSourceTransactionManager` / `HibernateTransactionManager` / `JtaTransactionManager` 各自提供实现）：
> `doGetTransaction`、`isExistingTransaction`、`doBegin`、`doSuspend`、`doRollback`、`doSetRollbackOnly`、`doResume`、`doCommit`、`doCleanupAfterCompletion`、`shouldCommitOnGlobalRollbackOnly`、`useSavepointForNestedTransaction`。
> 对于各个子类来说，无非就是**根据自身需要管理的资源和事务管理 API 提供这些方法的实现**而已。

#### 19.3 小结（p392）

- 为了帮助理解整个 Spring 事务管理抽象框架的设计和实现，本章在「统一中原」的过程中**推导并实现了相应的 `PlatformTransactionManager` 以及相关原型实现**。
- 随后在原型基础上，对框架中的主要类进行了介绍和分析，尤其对 **`DataSourceTransactionManager` 的实现做了剖析**，以期「以点带面」地帮助理解各 `PlatformTransactionManager` 通用的实现原理。

> [!question] 第 19 章 自测题
> 1. 代码清单 19-1 的 `FooService` 展示了什么价值？为什么说「不管数据访问方式如何变换，事务管理实现也可以岿然不动」？
> 2. `PlatformTransactionManager` 接口定义的 3 个方法分别是什么？
> 3. connection-passing 为什么不可行？它的「致命问题」是什么？
> 4. Spring 事务框架把事务资源绑定到什么上？绑定/解绑的时机分别是什么？
> 5. 图 19-3 的「大河上的一条船」比喻中，JDBC 与 Hibernate 分别发的是什么「船」？
> 6. `DataSourceUtils` 在事务管理中扮演什么角色？为什么说使用 Spring 事务支持时必须通过它获取连接？
> 7. 列出 JDBC / Hibernate / JDO 对应的 Utils 工具类。
> 8. Spring 事务抽象的 3 个主要接口各自职责是什么？
> 9. `TransactionDefinition` 定义了哪 4 类事务属性？5 个隔离级别常量分别是什么？
> 10. `DefaultTransactionDefinition` 的 4 个默认值是什么？
> 11. 7 种传播行为的语义分别是什么？`SUPPORTS` 与 `NOT_SUPPORTED` 的区别（图 19-6 场景）？
> 12. `REQUIRES_NEW` 与 `NESTED` 的本质区别是什么（「档次」与「寄生」）？
> 13. `PROPAGATION_NESTED` 的支持情况如何？为什么？
> 14. `TIMEOUT_DEFAULT` 默认值是多少？只读事务的语义是什么？
> 15. `TransactionAttribute` 相比 `TransactionDefinition` 新增了什么方法？`DefaultTransactionAttribute` 默认的回滚规则是什么？
> 16. `TransactionStatus` 能做的 3 件事是什么？`SavepointManager` 与嵌套事务的关系？
> 17. `DefaultTransactionStatus` 与 `SimpleTransactionStatus` 的用途差异？
> 18. 表 19-1 中 JDBC/iBATIS、Hibernate、JDO、JPA、TopLink、JMS、JCA 分别对应什么实现类？
> 19. 为什么 Hibernate + JDBC 混合访问时用 `HibernateTransactionManager` 就能统一事务？前提是什么？
> 20. 为什么需要 `JtaTransactionManager` 而不直接用 `UserTransaction`？
> 21. transaction object / `TransactionSynchronization` / `TransactionSynchronizationManager` 三个概念分别是什么？
> 22. `AbstractPlatformTransactionManager` 替子类实现了哪 6 条固定逻辑？5 个主要模板方法是什么？
> 23. `getTransaction()` 流程的 4 个步骤是什么？「存在当前事务」时 `NEVER` / `NOT_SUPPORTED` / `REQUIRES_NEW` / `NESTED` 分别如何处理？
> 24. 为什么在 `doBegin` 之前先调用 `suspend(null)`？
> 25. `rollbackOnCommitFailure` 与 `validateExistingTransaction` 的默认值分别是什么？
> 26. 回滚时触发哪些 Synchronization 事件？提交时呢？

---

### 第 20 章 使用 Spring 进行事务管理（p393）

> [!tip] 本章内容
> - 编程式事务管理
> - 声明式事务管理
>
> 事务管理的实施通常有两种方式；对于这两种方式的支持，Spring 事务框架可以说是**青出于蓝而胜于蓝**。

#### 20.1 编程式事务管理（p393）

通过 Spring 进行编程式事务管理有**两种方式**：
1. 直接使用 `PlatformTransactionManager`；
2. 使用更方便的 `TransactionTemplate`。

> [!tip] 作者推荐
> 二者各有优缺点，但**总体上来说，推荐使用 `TransactionTemplate` 进行编程式事务管理**。

#### 20.1.1 直接使用 `PlatformTransactionManager`（p393）

```java
// 代码清单 20-1  直接使用 PlatformTransactionManager 进行编程事务管理的代码示例
DefaultTransactionDefinition definition = new DefaultTransactionDefinition();
definition.setTimeout(20);
TransactionStatus txStatus = transactionManager.getTransaction(definition);
try {
    // 业务逻辑实现
}
catch (ApplicationException e) {
    transactionManager.rollback(txStatus);
    throw e;
}
catch (RuntimeException e) {
    transactionManager.rollback(txStatus);
    throw e;
}
catch (Error e) {
    transactionManager.rollback(txStatus);
    throw e;
}
transactionManager.commit(txStatus);
```

- 只要为 `transactionManager` 提供合适的 `PlatformTransactionManager` 实现，结合 `TransactionDefinition` 开启事务，并结合 `TransactionStatus` 回滚或提交事务，就可以完成整个事务管理。
- **优点**：可以**完全控制**整个事务处理过程。
- **缺点（很明显）**：
  - 从「抽象事务操作以屏蔽不同事务管理 API 差异」的角度看，`PlatformTransactionManager` 可能已经足够了；
  - 但从**应用程序开发**的角度看，却**依然过于底层**——期间的这些异常处理就够忙活的了；
  - 如果在每个需要事务管理的地方全都使用它，**重复代码的数量将是惊人的**。

> [!note] 引出 `TransactionTemplate`（与第四部分呼应）
> 鉴于使用 `PlatformTransactionManager` 进行事务管理的**流程比较固定**，各个事务管理期间只有**部分逻辑存在差异**，可以考虑**像 Spring 的数据访问层那样**，使用**模板方法模式与 Callback 相结合**的方式对其进行封装 → 这就是 `TransactionTemplate`。

#### 20.1.2 使用 `TransactionTemplate`（p394）

`org.springframework.transaction.support.TransactionTemplate` 对与 `PlatformTransactionManager` 相关的**事务界定操作以及相关的异常处理**进行了**模板化封装**；开发人员更多地只需关注通过相应的 **Callback 接口**提供具体的事务界定内容。

**Spring 为 `TransactionTemplate` 提供的两个 Callback 接口**

| 接口 | 区别 |
|---|---|
| `TransactionCallback` | **需要返回执行结果** |
| `TransactionCallbackWithoutResult` | **不需要返回结果** |

> [!note] 二者的唯一区别就是是否需要返回执行结果。

```java
// 代码清单 20-2  使用 TransactionTemplate 进行编程式事务管理的代码示例
TransactionTemplate txTemplate = ...;

Object result = txTemplate.execute(new TransactionCallback(){
    public Object doInTransaction(TransactionStatus txStatus) {
        Object result = null;
        // 各种事务操作……
        return result;
    }});

// 或者
txTemplate.execute(new TransactionCallbackWithoutResult(){
    @Override
    protected void doInTransactionWithoutResult(TransactionStatus txStatus) {
        // 事务操作1
        // 事务操作2
        // ...
    }});
```

> [!note] `TransactionTemplate` 的异常处理约定
> `TransactionTemplate` 会捕捉 `TransactionCallback` 或 `TransactionCallbackWithoutResult` 事务操作中抛出的 **unchecked exception** 并**回滚事务**，然后把该 unchecked exception 抛给上层处理。
> 所以现在我们**只需要处理特定于应用程序的异常**即可，不用像直接使用 `PlatformTransactionManager` 那样对所有可能的异常都进行处理。
> 如果事务处理期间没有任何问题，`TransactionTemplate` 最终会为我们**提交事务**。

**让当前事务回滚的两种方式**

**（1）抛出 unchecked exception**

`TransactionTemplate` 会为我们处理事务的回滚。如果事务操作中可能抛出 **checked exception**，那么就得在 Callback 内部捕获，然后**转译为 unchecked exception** 后抛出：

```java
// 代码清单 20-3  checked exception 转译的代码示例
txTemplate.execute(new TransactionCallbackWithoutResult() {
    @Override
    protected void doInTransactionWithoutResult(TransactionStatus txStatus) {
        try {
            // ...
        }
        catch (CheckedException e) {
            // 抛出特定的异常类型以避免一般情况下使用的 RuntimeException
            throw new RuntimeException(e);
        }
    }});
```

**（2）使用 Callback 接口公开的 `TransactionStatus` 将事务标记为 rollBackOnly**

`TransactionTemplate` 在最终提交事务的时候，如果检测到 **rollBackOnly 标志状态被设置**，将**把提交事务改为回滚事务**：

```java
// 代码清单 20-4  使用 setRollbackOnly 的代码示例
txTemplate.execute(new TransactionCallbackWithoutResult(){
    @Override
    protected void doInTransactionWithoutResult(TransactionStatus txStatus) {
        boolean needRollback = false;
        if (needRollback) {
            txStatus.setRollbackOnly();
        }
    }});
```

> [!note] 「一箭双雕」的场景（p395）
> 对于事务操作中可能抛出的 checked exception，如果**既想回滚事务，又不想让它以 unchecked exception 的形式向上层传播**，就不能通过转译的方式处理——可以通过 `TransactionStatus` 设置 rollBackOnly 来达到以上「一箭双雕」的目的：

```java
// 代码清单 20-5  捕获 checked exception 并标记回滚的代码示例
txTemplate.execute(new TransactionCallbackWithoutResult() {
    @Override
    protected void doInTransactionWithoutResult(TransactionStatus txStatus) {
        try {
            // ...
        }
        catch (CheckedException e) {
            logger.warn("Transaction is Rolled back!", e);
            txStatus.setRollbackOnly();
        }
    }});
```

> [!warning] 血泪教训（务必牢记）
> 这种情况下，**千万不要只 `txStatus.setRollbackOnly()` 而忘记记录日志**！
> 虽然你可能知道 "swallow exception" 是不对的，但这个位置确实容易忽略日志的记录，从而造成**事务回滚了而我们却不知道**。
> 当发现数据库中本来应该删除的数据却依然存在，并且日志中也没有任何异常信息的时候，你就得**花很长时间**来想到底哪里出了问题了——**难道是程序没运行？才怪！**

> [!warning] `TransactionTemplate` 的能力边界
> `TransactionTemplate` **无法处理当事务操作中需要向上层抛出原来的 checked exception 的情况**。
> 原因：`TransactionCallback` 或 `TransactionCallbackWithoutResult` 的**方法定义中没有声明抛出任何 checked exception**。
> → 直接使用 `PlatformTransactionManager` 则没有这样的限制。

#### 20.1.3 编程创建基于 Savepoint 的嵌套事务（p396）

`TransactionStatus` 不但可以在事务处理期间通过 `setRollbackOnly()` 干预事务状态，作为 **`SavepointManager`**，它也可以帮助我们使用 **Savepoint 机制来创建嵌套事务**。

> [!info] 银行账户转账示例（p396）
> 场景：不是从一个账户转到另一个账户，而是**从一个账户转到两个账户——一个主账户、一个备用账户**。如果向主账户转账失败，则将金额转入备用账户。**总之，金额从第一个账户取出之后，必须存入两个账户的其中一个**，以保证整个事务的完整性。

```java
// 代码清单 20-6  使用 TransactionStatus 创建基于 Savepoint 的嵌套事务的代码示例
txTemplate.execute(new TransactionCallbackWithoutResult() {
    @Override
    protected void doInTransactionWithoutResult(TransactionStatus txStatus) {
        BigDecimal transferAmount = new BigDecimal("20000");
        try {
            withdraw(WITHDRAW_ACCOUNT_ID, transferAmount);
            Object savePointBeforeDeposit = txStatus.createSavepoint();
            try {
                deposit(MAIN_ACCOUNT_ID, transferAmount);
            }
            catch (DepositException ex) {
                logger.warn("rollback to savepoint for main account transfer failure", ex);
                txStatus.rollbackToSavepoint(savePointBeforeDeposit);
                deposit(SECONDARY_ACCOUNT_ID, transferAmount);
            }
            finally {
                txStatus.releaseSavepoint(savePointBeforeDeposit);
            }
        }
        catch (TransferException e) {
            logger.warn("failed to complete transfer operation!", e);
            txStatus.setRollbackOnly();
        }
    }});
```

> [!note] 两点补充
> - 如果在转账期间的异常是 **unchecked exception**，最外层的捕捉 `TransferException` 是没有太多必要的（这种情况下 `TransactionTemplate` 将**自动回滚事务**）。
> - **使用 Savepoint 创建嵌套事务的好处**：即使 `deposit` 过程中涉及**多笔数据的更新**，通过 `txStatus.rollbackToSavepoint(savePointBeforeDeposit)` 也可以将这些数据恢复到**没有存入金额之前的状态**，而**不会破坏当前事务的完整性**。
>   ⚠️ 如果在这里通过传播行为是 `PROPAGATION_REQUIRES_NEW` 的 `TransactionDefinition` 创建一个新的事务，虽然 deposit 过程中出现问题也可以回滚数据，但**取款与存款的操作就不在同一个事务中了**（取款在当前事务，存款在另一个新的事务），这**无疑违反了事务的 ACID 属性**。

> [!warning] 使用限制
> 使用 `TransactionStatus` 创建基于 Savepoint 的嵌套事务**需要底层的 `PlatformTransactionManager` 实现类的支持**，当前**只有在 JDBC 3.0 驱动下的 `DataSourceTransactionManager` 可用**。
> 而且这**并非创建嵌套事务的唯一方式，也并非最方便的方式**——实际上更倾向于使用**结合 `PROPAGATION_NESTED` 传播行为的声明式事务管理方式**。

#### 20.2 声明式事务管理（p397）

> [!note] 动机
> 直接使用编程式事务管理的**不足**就是：**事务管理代码与业务逻辑代码相互混杂**。
> 而声明式事务管理则可以避免这种不同系统关注点之间的纠缠，使得事务管理代码不用再去影响具体业务逻辑的实现。

#### 20.2.1 引子（p397）

> [!tip] 核心洞察
> 声明式事务实际上并没有想象中那么神秘。在我们将事务管理这一**横切关注点**从原来硬编码事务管理逻辑的系统中剥离出来后，就会发现，声明式事务已经在「幸福终点站」那里等着我们了。

**思路演进（三步）**

**第 1 步：最土的办法——为每个 Service 提供一个 `TransactionFacade`**

把事务管理逻辑集中到 `TransactionFacade` 中，Service 实现类可以对事务管理一无所知，只要保证针对所有 Service 的调用**必须走 `TransactionFacade`** 即可。

> [!info] 建议复习原书图表：第 398 页 - 图 20-1 `TransactionFacade` 场景示意图
> 核心结论：`TransactionFacade` → `txManager.beginTransaction()` → `fooService.txService()` → `txManager.commit()`；而 `fooService.nonTxService()` 则直接绕过。
> **评价**：这种方法确实可以实现事务管理代码与业务逻辑代码之间的分离，**但如果不做一些变通，在实际开发中也不会带来更多好处**——难道你想为每个 Service 对象都实现一个对应的 `TransactionFacade` 对象吗？

**第 2 步：动态代理就是为了这个而设计的**

- 事务管理本身就是一种**横切关注点**，与其他横切关注点本质上没有任何区别。
- 完全可以为其提供相应的 **Advice 实现**，然后织入到系统中需要该横切逻辑的 **Joinpoint** 处。
- 要做的就是提供一个**拦截器**：在业务方法执行开始之前**开启一个事务**，当方法执行完成或者异常退出的时候**提交事务或者回滚事务**。

```java
// 代码清单 20-7  PrototypeTransactionInterceptor 原型实现
public class PrototypeTransactionInterceptor implements MethodInterceptor
{
    private PlatformTransactionManager transactionManager;

    public Object invoke(MethodInvocation invocation) throws Throwable {
        Method method = invocation.getMethod();
        TransactionDefinition definition = getTransactionDefinitionByMethod(method);
        TransactionStatus txStatus = transactionManager.getTransaction(definition);
        Object result = null;
        try {
            result = invocation.proceed();
        }
        catch (Throwable t) {
            if (needRollbackOn(t)) {
                transactionManager.rollback(txStatus);
            }
            else {
                transactionManager.commit(txStatus);
            }
            throw t;
        }
        transactionManager.commit(txStatus);
        return result;
    }

    protected boolean needRollbackOn(Throwable t) {
        // TODO ...更多实现细节
        return false;
    }

    protected TransactionDefinition getTransactionDefinitionByMethod(Method method) {
        // TODO ...更多实现细节
        return null;
    }

    public PlatformTransactionManager getTransactionManager() { return transactionManager; }

    public void setTransactionManager(PlatformTransactionManager transactionManager) {
        this.transactionManager = transactionManager;
    }
}
```

**第 3 步：实现拦截器过程中发现的两个「不好确定」的逻辑**

| 问题 | 内容 | 解决方式 |
|---|---|---|
| ① 方法是否需要事务？事务信息从哪来？ | 针对每个对象业务方法的拦截，需要知道该方法**是否需要事务支持**；如果需要，针对该事务的 `TransactionDefinition` 相关信息又从哪里获取？ | 需要提供某种方式来**记载业务方法与对应的事务信息之间的映射关系**，拦截器只要查询这种映射关系即可。可以把映射信息写死到拦截器实现类中，但**将它们放在外部配置文件（properties / XML）或者 Java 源代码的注解中**才是当下比较流行的方式——这种映射信息正规来讲叫做**驱动事务的元数据（Metadata）** |
| ② 异常处理 | 如果调用方法过程中抛出异常，如何对这些异常进行处理？哪些异常抛出的情况下需要回滚事务，哪些不需要？ | 还记得 `TransactionDefinition` 部分提到的用于声明式事务的 **`TransactionAttribute`** 吗？其实**仅需要将「在什么异常类型抛出的情况下需要回滚事务」的信息补充到默认的 `TransactionDefinition` 定义中**，用于事务处理的拦截器根据获得的 `TransactionDefinition` 提供的该信息，就能够决定出现异常的情况下应该如何结束事务。**而 `TransactionAttribute` 就是增加了异常回滚信息的 `TransactionDefinition` 定义**——用 `TransactionAttribute` 实现类代替默认的 `TransactionDefinition` 实现类创建事务不就结了？ |

> [!note] 结论
> 有了类似于 `PrototypeTransactionInterceptor` 这样的 AOP 装备的支持，系统的事务管理就变成了**只需要在元数据中声明相应的事务控制信息**。
> Spring 提供了用于声明式事务管理的一切设施（使用 `org.springframework.transaction.interceptor.TransactionInterceptor` 代替原型中的 `PrototypeTransactionInterceptor`）；对我们来说，所要做的只是决定要使用 **XML 元数据驱动**还是**注解元数据驱动**的声明式事务管理。

#### 20.2.2 XML 元数据驱动的声明式事务（p399）

Spring 允许我们在 **IoC容器** 的配置文件中直接指定事务相关的元数据。从 1.x 版本发展到 2.x 版本，**不管配置形式如何变化，所要达到的目的以及底层的机制是不变的**，配置形式的演化只是为了**能够更加简洁方便**。

> [!note] 4 种配置方式（从 Spring 1.x 到 2.x）
> 1. 使用 `ProxyFactory`（`ProxyFactoryBean`）+ `TransactionInterceptor`
> 2. 使用「一站式」的 `TransactionProxyFactoryBean`
> 3. 使用 `BeanNameAutoProxyCreator`
> 4. 使用 **Spring 2.x 的声明事务配置方式**

**统一示例模型：`QuoteService`（p400）**

> [!tip] 换个口味
> 总是 `FooService` 或者 `BarService` 可能大家都看烦了，所以这回打算搭建一个 **`QuoteService`**——不管它应用于一般的证券系统还是外汇系统，通过它能够**查询报价信息**，必要的话也可以**更新底层数据内容**。现在的 `QuoteService` **不是一个远程服务**（第 33 章将介绍如何通过 Spring 将 `QuoteService` 以远程服务的方式公开出来）。

```java
// 服务接口（面向接口编程为管理问题域提供了很好的抽象方式）
public interface IQuoteService {
    Quote getQuote();
    Quote getQuoteByDateTime(DateTime dateTime);
    void saveQuote(Quote quote);
    void updateQuote(Quote quote);
    void deleteQuote(Quote quote);
}
```

```java
// 代码清单 20-8  QuoteService 实现
public class QuoteService implements IQuoteService
{
    private JdbcTemplate jdbcTemplate;

    public Quote getQuote() {
        return (Quote) getJdbcTemplate().queryForObject(..., new RowMapper() {
            public Object mapRow(ResultSet rs, int row) throws SQLException {
                Quote quote = new Quote();
                return quote;
            }});
    }

    public Quote getQuoteByDateTime(DateTime dateTime) {
        throw new NotImplementedException();
    }
    public void saveQuote(Quote quote) {
        throw new NotImplementedException();
    }
    public void updateQuote(Quote quote) {
        throw new NotImplementedException();
    }
    public void deleteQuote(Quote quote) {
        throw new NotImplementedException();
    }

    public JdbcTemplate getJdbcTemplate() { return jdbcTemplate; }
    public void setJdbcTemplate(JdbcTemplate jdbcTemplate) { this.jdbcTemplate = jdbcTemplate; }
}
```

> [!note] 示例说明
> 这里只是为了说明针对 `QuoteService` 的事务管理，所以暂且直接使用 `JdbcTemplate` 进行数据访问。如果系统需要进一步抽象，可以将数据访问逻辑提取到 DAO 层，屏蔽数据访问技术造成的差异。
> 仅给出一个方法的实现，其余的先抛出 `NotImplementedException`——当系统运行时，这可以告诉我们**还有工作没有完成**。

**方式 1：使用 `ProxyFactoryBean` + `TransactionInterceptor`（p401）**

> [!note] 本质认知（重要）
> XML 元数据驱动的声明式事务，本质上来说，是为 `TransactionInterceptor` **提供需要的 `TransactionDefinition`（具体来说是 `TransactionAttribute`）信息**。
> 而至于说将 `TransactionInterceptor` 给出的事务管理相关的横切逻辑加到相应业务对象上的过程，**纯粹就是一个 **AOP** 的配置过程**。
> 所以最基本的方式当然就是直接通过 `ProxyFactoryBean`（或者 `ProxyFactory`）完成事务管理这一横切关注点到系统的**织入**工作。

```xml
<!-- 代码清单 20-9  使用 ProxyFactoryBean 和 TransactionInterceptor 进行事务管理的配置示例 -->
<beans>
    <bean id="dataSource" class="org.apache.commons.dbcp.BasicDataSource" destroy-method="close">
        <property name="url" value="jdbc:mysql://localhost/databaseName"/>
        <property name="driverClassName" value="com.mysql.jdbc.Driver"/>
        <property name="username" value="..."/>
        <property name="password" value="..."/>
    </bean>

    <bean id="jdbcTemplate" class="org.springframework.jdbc.core.JdbcTemplate">
        <property name="dataSource" ref="dataSource"/>
    </bean>

    <bean id="transactionManager" class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
        <property name="dataSource" ref="dataSource"/>
    </bean>

    <bean id="transactionInterceptor" class="org.springframework.transaction.interceptor.TransactionInterceptor">
        <property name="transactionManager" ref="transactionManager"/>
        <property name="transactionAttributes">
            <props>
                <prop key="getQuote*">PROPAGATION_SUPPORTS,readonly,timeout_20</prop>
                <prop key="saveQuote*">PROPAGATION_REQUIRED</prop>
                <prop key="updateQuote*">PROPAGATION_REQUIRED</prop>
                <prop key="deleteQuote*">PROPAGATION_REQUIRED</prop>
            </props>
        </property>
    </bean>

    <bean id="quoteServiceTarget" class="...QuoteService">
        <property name="jdbcTemplate" ref="jdbcTemplate"/>
    </bean>

    <bean id="quoteService" class="org.springframework.aop.framework.ProxyFactoryBean">
        <property name="target" ref="quoteServiceTarget"/>
        <property name="proxyInterfaces" value="...IQuoteService"/>
        <property name="interceptorNames">
            <list>
                <value>transactionInterceptor</value>
            </list>
        </property>
    </bean>

    <bean id="client" class="...QuoteSerivceClient">
        <property name="quoteService" ref="quoteService"/>
    </bean>
</beans>
```

> [!note] 运行验证
> 一般意义上，`QuoteServiceClient` 是使用 `QuoteService` 的应用类。当通过它调用 `QuoteService` 的业务方法时，**除了 `getQuote()` 方法之外**，其他方法（如 `saveQuote(quote)` 等）因为抛出了 **unchecked 的 `NotImplementedException`，从而导致事务自动回滚**——这说明声明式事务生效了。

```
1094 [main] DEBUG ...TransactionSynchronizationManager - Initialising transaction synchronization
1094 [main] DEBUG ...TransactionInterceptor - Getting transaction for [...IQuoteService.saveQuote]
1094 [main] DEBUG ...TransactionInterceptor - Completing transaction for [...IQuoteService.saveQuote] after exception:
    org.apache.commons.lang.NotImplementedException: Code is not implemented
1094 [main] DEBUG ...RuleBasedTransactionAttribute - Applying rules to determine whether transaction should rollback on
    org.apache.commons.lang.NotImplementedException: Code is not implemented
1094 [main] DEBUG ...RuleBasedTransactionAttribute - Winning rollback rule is: null
1094 [main] DEBUG ...RuleBasedTransactionAttribute - No relevant rollback rule found: applying superclass default
1094 [main] DEBUG ...DataSourceTransactionManager - Triggering beforeCompletion synchronization
1094 [main] DEBUG ...DataSourceTransactionManager - Initiating transaction rollback
1094 [main] DEBUG ...DataSourceTransactionManager - Rolling back JDBC transaction on Connection [...PoolableConnection@b7efal]
1094 [main] DEBUG ...DataSourceTransactionManager - Triggering afterCompletion synchronization
1094 [main] DEBUG ...TransactionSynchronizationManager - Clearing transaction synchronization
```

> [!info] 这段日志的价值
> 完整展示了声明式事务的一次运行轨迹：`TransactionInterceptor` 开启事务 → 业务方法抛异常 → `RuleBasedTransactionAttribute` 应用回滚规则（发现无相关规则，退回父类默认：unchecked exception 回滚）→ 触发 beforeCompletion synchronization → 发起回滚 → 触发 afterCompletion synchronization → 清理 synchronization。

**要使声明式事务起作用，需要几个方面协同工作**

| 要素 | 说明 | 本例配置 |
|---|---|---|
| ① 事务要管理的**具体数据资源类型** | 要对数据库提供的数据资源进行事务操作，所以需要 `dataSource` 的定义——这是事务操作的**基础** | `<bean id="dataSource" class="org.apache.commons.dbcp.BasicDataSource" destroy-method="close">` |
| ② 采用的**数据访问技术** | 本例采用 JDBC，即直接使用 `JdbcTemplate` | `<bean id="jdbcTemplate" class="org.springframework.jdbc.core.JdbcTemplate">` |
| ③ **特定的事务管理器实现** | 数据访问技术与事务管理器的类型是**一一对应**的 | `DataSourceTransactionManager` |
| ④ `TransactionInterceptor` 提供的**业务方法拦截功能** | 整个声明式事务的主体 | 见下文 |

> [!warning] 数据访问技术与事务管理器必须匹配（否则「驴唇不对马嘴」）
> 作者比喻：**让 A 公司的老板来管理 B 公司的事务，B 公司的员工当然可以不理他。**
> - `QuoteService` 用 **Hibernate** 进行数据访问 → 请提供 **`HibernateTransactionManager`** 作为事务管理器；
> - `QuoteService` 用 **JDO** 进行数据访问 → 请将 `DataSourceTransactionManager` 替换为 **`JdoTransactionManager`**；
> - 以此类推。

**`TransactionInterceptor` 是如何知道「哪个方法加什么事务」的？（p403）**

`TransactionInterceptor` 所需要的业务对象上每个业务方法的事务管理信息，通过 `org.springframework.transaction.interceptor.TransactionAttributeSource` 接口获取：

```java
public interface TransactionAttributeSource {
    TransactionAttribute getTransactionAttribute(Method method, Class targetClass);
}
```

通常，`TransactionAttributeSource` 的具体实现类以不同的形式存储了从不同位置获取的事务管理元数据信息：

| 实现类 | 存储 Key |
|---|---|
| `NameMatchTransactionAttributeSource` | 以**方法名**作为映射信息的 Key |
| `MethodMapTransactionAttributeSource` | 直接以对应每个方法的 **`Method` 实例**作为 Key |
| `AnnotationTransactionAttributeSource` | 直接从**源代码中的注解**中获取对应每个业务方法的事务管理信息 |

通常通过如下两个属性为 `TransactionInterceptor` 设置需要的 `TransactionAttributeSource`：

| 属性 | 说明 |
|---|---|
| **`transactionAttributes`**（`Properties` 类型） | 刚才就是使用它设置的映射信息；`TransactionInterceptor` 内部将通过它提供的信息**构造一个 `NameMatchTransactionAttributeSource` 类型**的 `TransactionAttributeSource` 使用 |
| **`transactionAttributeSource`** | 直接可用的 `TransactionAttributeSource` 类型，但在 IoC 容器配置文件中指定的是 **String 形式**，所以容器将通过 `org.springframework.transaction.interceptor.TransactionAttributeSourceEditor` 对 String 形式的值进行**转换**，再设置给 `TransactionInterceptor`。转换后的具体实现类为 **`MethodMapTransactionAttributeSource`** |

```xml
<!-- 代码清单 20-10  通过 transactionAttributeSource 设置元数据的示例 -->
<property name="transactionAttributeSource">
    <value>
        org.spring21.package.IQuoteService.getQuote*=PROPAGATION_SUPPORTS,readonly,timeout_20
        org.spring21.package.IQuoteService.saveQuote=PROPAGATION_REQUIRED
        org.spring21.package.IQuoteService.updateQuote=PROPAGATION_REQUIRED
        org.spring21.package.IQuoteService.deleteQuote=PROPAGATION_REQUIRED
    </value>
</property>
```

> [!warning] 唯一需要注意的就是：现在需要指定**全限定的类名和方法名**。
> ⚠️ 原书此处有一句脚注不完整：「也可以通过 `transactionAttributeSources` 属性指定元数据信息，它（与）`transactionAttributeSource` 的……」——（原书正文在此处被截断/识别不全，此处如实标注）。

**通过 Spring AOP 将业务对象与 `TransactionInterceptor` 绑定（p404）**

```xml
<!-- 代码清单 20-11  AOP 织入部分 -->
<bean id="quoteServiceTarget" class="...QuoteService">
    <property name="jdbcTemplate" ref="jdbcTemplate"/>
</bean>

<bean id="quoteService" class="org.springframework.aop.framework.ProxyFactoryBean">
    <property name="target" ref="quoteServiceTarget"/>
    <property name="proxyInterfaces" value="...IQuoteService"/>
    <property name="interceptorNames">
        <list>
            <value>transactionInterceptor</value>
        </list>
    </property>
</bean>

<bean id="client" class="...QuoteSerivceClient">
    <property name="quoteService" ref="quoteService"/>
</bean>
```

> [!warning] 最常见的踩坑点
> **一定不要把 `quoteServiceTarget` 当作 `quoteService` 而注入给需要的对象**——否则事务管理不生效那就怨不得别人了。
> （这与第 12 章讲的「嵌套调用无法被拦截」是同一类问题：注入目标对象本身会绕过代理。）

**元数据中事务属性指定规则（p405）**

以 String 形式给出的事务属性是有一定规则的，这个规则由 `org.springframework.transaction.interceptor.TransactionAttributeEditor` 类来界定——它负责将 String 形式给出的事务属性**转换为具体的 `TransactionAttribute` 实现（具体为 `RuleBasedTransactionAttribute`）**。

```text
PROPAGATION_NAME[,ISOLATION_NAME][,readonly][,timeout_NNN][,+Exception1][,-Exception2]
```

> [!note] 各区段说明（**除 `PROPAGATION_NAME` 是必须的之外，其他规则可以根据需要决定是否需要指定，各个区段之间以逗号分隔**）

| 区段 | 含义 |
|---|---|
| `PROPAGATION_NAME` | **必填**。对应 `org.springframework.transaction.TransactionDefinition` 中定义的与传播行为相关的常量名，即 `PROPAGATION_REQUIRED`、`PROPAGATION_REQUIRES_NEW`、`PROPAGATION_SUPPORTS`、`PROPAGATION_MANDATORY`、`PROPAGATION_NESTED`、`PROPAGATION_NOT_SUPPORTED` 和 `PROPAGATION_NEVER` |
| `ISOLATION_NAME` | 对应 `TransactionDefinition` 中定义的与隔离级别相关的常量名，即 `ISOLATION_DEFAULT`、`ISOLATION_READ_UNCOMMITTED`、`ISOLATION_READ_COMMITTED`、`ISOLATION_REPEATABLE_READ` 和 `ISOLATION_SERIALIZABLE` |
| `readonly` | 如果需要将当前事务标明为**只读事务**，那么追加该值即可 |
| `timeout_NNN` | 指定事务的**超时时间**，需要以 `timeout_` 为前缀，后面加数字的形式，如 `timeout_20` 限定超时时间为 20 秒 |
| `+Exception1` / `-Exception2` | **自定义异常回滚规则**。前缀**加号（+）**后跟具体异常类型表示**即使业务方法抛出该异常也同样提交事务**；前缀**减号（-）**后跟具体异常类型表示**业务方法抛出该异常的时候回滚事务** |

```text
serviceMethod,PROPAGATION_REQUIRED,-QuoteException
```

> [!note] 自定义异常回滚规则的实际用途
> 因为 **unchecked exception 默认会自动回滚**，所以通过自定义异常回滚规则**主要是指定 checked exception 类型的应用异常**。

> [!tip] 承上启下
> 使用 `ProxyFactoryBean` 和 `TransactionInterceptor` 实现声明式事务，可以**从最低层次上理解** Spring 提供的声明式事务是如何运作的。
> 不过，为了减少配置量、进一步提高开发效率，我们会探索更加便捷的方式——`TransactionProxyFactoryBean` 就向这一目标更迈进了一步。

**方式 2：使用「一站式」的 `TransactionProxyFactoryBean`（p405）**

> [!note] 本质
> `TransactionProxyFactoryBean` 是**专门面向事务管理的 `ProxyFactoryBean`**，它**直接将 `TransactionInterceptor` 纳入自身进行管理**。使用它代替 `ProxyFactoryBean` 进行声明式事务管理，**不需要单独声明 `TransactionInterceptor` 的 bean 定义**——有关事务的元数据、事务管理器等信息，全都通过 `TransactionProxyFactoryBean` 的 bean 定义指定即可。

```xml
<!-- 代码清单 20-12  使用 TransactionProxyFactoryBean 进行声明式事务管理配置代码示例 -->
<beans>
    <bean id="dataSource" class="org.apache.commons.dbcp.BasicDataSource" destroy-method="close">
        <property name="url" value="jdbc:mysql://localhost/dbName"/>
        <property name="driverClassName" value="com.mysql.jdbc.Driver"/>
        <property name="username" value="..."/>
        <property name="password" value="..."/>
    </bean>

    <bean id="jdbcTemplate" class="org.springframework.jdbc.core.JdbcTemplate">
        <property name="dataSource" ref="dataSource"/>
    </bean>

    <bean id="transactionManager" class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
        <property name="dataSource" ref="dataSource"/>
    </bean>

    <bean id="quoteServiceTarget" class="...QuoteService">
        <property name="jdbcTemplate" ref="jdbcTemplate"/>
    </bean>

    <bean id="quoteService" class="org.springframework.transaction.interceptor.TransactionProxyFactoryBean">
        <property name="target" ref="quoteServiceTarget"/>
        <property name="proxyInterfaces" value="...IQuoteService"/>
        <property name="transactionManager" ref="transactionManager"/>
        <property name="transactionAttributes">
            <props>
                <prop key="getQuote*">PROPAGATION_SUPPORTS,readonly,timeout_10</prop>
                <prop key="saveQuote">PROPAGATION_REQUIRED</prop>
                <prop key="updateQuote">PROPAGATION_REQUIRED</prop>
                <prop key="deleteQuote">PROPAGATION_REQUIRED</prop>
            </props>
        </property>
    </bean>

    <bean id="client" class="...QuoteSerivceClient">
        <property name="quoteService" ref="quoteService"/>
    </bean>
</beans>
```

> [!note] 价值
> 现在，`TransactionProxyFactoryBean` **集 `ProxyFactoryBean` 和 `TransactionInterceptor` 于一身**，一心一意地为声明式事务管理做贡献了。

**用 bean 定义模板简化配置（p406）**

针对 `TransactionProxyFactoryBean` 的 bean 定义看起来不是那么苗条，如果每个需要声明式事务的业务对象都来这么一下子，配置量可着实不轻松。所以通常使用 **bean 定义模板**的方式简化：

```xml
<!-- 代码清单 20-13  使用 bean 定义模板方式简化 TransactionProxyFactoryBean 的配置 -->
<bean id="txProxyFactoryBean" class="org.springframework.transaction.interceptor.TransactionProxyFactoryBean"
      abstract="true">
    <property name="proxyInterfaces" value="...IQuoteService"/>
    <property name="transactionManager" ref="transactionManager"/>
    <property name="transactionAttributes">
        <props>
            <prop key="getQuote*">PROPAGATION_SUPPORTS,readonly,timeout_10</prop>
            <prop key="saveQuote">PROPAGATION_REQUIRED</prop>
            <prop key="updateQuote">PROPAGATION_REQUIRED</prop>
            <prop key="deleteQuote">PROPAGATION_REQUIRED</prop>
        </props>
    </property>
</bean>

<bean id="quoteService" parent="txProxyFactoryBean">
    <property name="target" ref="quoteServiceTarget"/>
</bean>

<bean id="quoteService2" parent="txProxyFactoryBean">
    <property name="target" ref="otherQuoteServiceTarget"/>
</bean>
```

> [!note] 效果与局限
> 将共有的一些属性提取到 `txProxyFactoryBean` 的 bean 定义模板中，就可以减少每次配置单独业务对象对应的 bean 定义的工作量。
> 相对于直接使用 `ProxyFactoryBean` + `TransactionInterceptor`，`TransactionProxyFactoryBean` 可以将声明式事务相关的关注点**集中起来**，一定程度上减少了配置的工作量。
> **但**：如果应用程序中仅有少量的业务对象需要配置声明式事务，配置量还算说得过去；一旦需要声明式事务的业务对象数量增加，采用这种近乎「**手工作坊式**」的配置方式就会「拖后腿」了。这时自然会想到 **AOP 中的自动代理机制**。

**方式 3：使用 `BeanNameAutoProxyCreator`（p407）**

使用 `BeanNameAutoProxyCreator` 进行声明式事务管理**进一步简化了配置的工作量**。当所有的声明式事务相关装备**一次到位**之后，要为新的业务对象添加声明式事务支持，**唯一要做的**就是：在为该业务对象添加 bean 定义的时候，同时将它的 **beanName 添加到 `BeanNameAutoProxyCreator` 管理的 `beanNames` 列表中**。

```xml
<!-- 代码清单 20-14  使用 BeanNameAutoProxyCreator 为业务对象提供声明式事务支持 -->
<beans>
    <bean id="dataSource" class="org.apache.commons.dbcp.BasicDataSource" destroy-method="close">
        <property name="url" value="jdbc:mysql://localhost/databaseName"/>
        <property name="driverClassName" value="com.mysql.jdbc.Driver"/>
        <property name="username" value="..."/>
        <property name="password" value="..."/>
    </bean>

    <bean id="jdbcTemplate" class="org.springframework.jdbc.core.JdbcTemplate">
        <property name="dataSource" ref="dataSource"/>
    </bean>

    <bean id="transactionManager" class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
        <property name="dataSource" ref="dataSource"/>
    </bean>

    <bean id="transactionInterceptor" class="org.springframework.transaction.interceptor.TransactionInterceptor">
        <property name="transactionManager" ref="transactionManager"/>
        <property name="transactionAttributeSource">
            <value>
                org.spring21.package.IQuoteService.getQuote*=PROPAGATION_SUPPORTS,readonly,timeout_10
                org.spring21.package.IQuoteService.saveQuote=PROPAGATION_REQUIRED
                org.spring21.package.IQuoteService.updateQuote=PROPAGATION_REQUIRED
                org.spring21.package.IQuoteService.deleteQuote=PROPAGATION_REQUIRED
            </value>
        </property>
    </bean>

    <bean id="autoProxyCreator" class="org.springframework.aop.framework.autoproxy.BeanNameAutoProxyCreator">
        <property name="interceptorNames">
            <list>
                <value>transactionInterceptor</value>
            </list>
        </property>
        <property name="beanNames">
            <list>
                <idref bean="quoteService"/>
            </list>
        </property>
    </bean>

    <bean id="quoteService" class="...QuoteService">
        <property name="jdbcTemplate" ref="jdbcTemplate"/>
    </bean>

    <bean id="client" class="...QuoteSerivceClient">
        <property name="quoteService" ref="quoteService"/>
    </bean>
</beans>
```

> [!note] 说明
> 现在，我们只需要正常地向 IoC 容器的配置文件中增加相应的业务对象 bean 定义，`BeanNameAutoProxyCreator` 将根据 `TransactionInterceptor` 提供的事务管理功能，为添加到它的 `beanNames` 列表的所有业务对象**自动添加事务支持**（当然，本质上是为其**生成动态代理对象**）。
> 无论应用中业务对象数量多少，使用 `BeanNameAutoProxyCreator` 都可以很便捷地处理这些业务对象的声明式事务需求。

**方式 4：使用 Spring 2.x 的声明事务配置方式（p408）**

Spring 2.x 后提供的基于 **XML Schema** 的配置方式，专门为事务管理提供了一个单独的命名空间用于简化配置。结合新的 `tx` 命名空间，现在的声明式事务管理看起来要清晰许多：

```xml
<!-- 代码清单 20-15  基于 XSD 的声明式事务配置代码示例 -->
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:util="http://www.springframework.org/schema/util"
       xmlns:jee="http://www.springframework.org/schema/jee"
       xmlns:lang="http://www.springframework.org/schema/lang"
       xmlns:aop="http://www.springframework.org/schema/aop"
       xmlns:tx="http://www.springframework.org/schema/tx"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans-2.0.xsd
           http://www.springframework.org/schema/aop
           http://www.springframework.org/schema/aop/spring-aop-2.0.xsd
           http://www.springframework.org/schema/tx
           http://www.springframework.org/schema/tx/spring-tx-2.0.xsd">

    <aop:config>
        <aop:pointcut id="txServices"
                      expression="execution(* cn.spring21.unveilspring.IQuoteService.*(..))"/>
        <aop:advisor pointcut-ref="txServices" advice-ref="txAdvice"/>
    </aop:config>

    <tx:advice id="txAdvice" transaction-manager="transactionManager">
        <tx:attributes>
            <tx:method name="getQuote*" propagation="SUPPORTS" read-only="true" timeout="10"/>
            <tx:method name="saveQuote"/>
            <tx:method name="updateQuote"/>
            <tx:method name="deleteQuote"/>
        </tx:attributes>
    </tx:advice>

    <bean id="dataSource" class="org.apache.commons.dbcp.BasicDataSource" destroy-method="close">
        <property name="url" value="jdbc:mysql://localhost/dbName"/>
        <property name="driverClassName" value="com.mysql.jdbc.Driver"/>
        <property name="username" value="..."/>
        <property name="password" value="..."/>
    </bean>
    <bean id="jdbcTemplate" class="org.springframework.jdbc.core.JdbcTemplate">
        <property name="dataSource" ref="dataSource"/>
    </bean>
    <bean id="transactionManager" class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
        <property name="dataSource" ref="dataSource"/>
    </bean>
    <bean id="quoteService" class="...QuoteService">
        <property name="jdbcTemplate" ref="jdbcTemplate"/>
    </bean>
    <bean id="client" class="...QuoteSerivceClient">
        <property name="quoteService" ref="quoteService"/>
    </bean>
</beans>
```

> [!note] `<tx:advice>` 解析
> `<tx:advice>` 是**专门为声明事务 Advice 而设置的配置元素，底层当然还是我们的 `TransactionInterceptor`，只是披一件新衣裳而已。**
> - `transaction-manager` 指定它要使用的事务管理器是哪一个；**如果容器中事务管理器的 beanName 恰好就是 `transactionManager`，那么可以不明确指定**。
> - `<tx:advice>` 内部由 `<tx:attributes>` 提供声明式事务所需要的元数据映射信息，每条映射信息对应一个 `<tx:method/>` 元素声明。
> - `<tx:method/>` **只有 `name` 属性是必须指定的**，其他属性代表事务定义的其他内容：`propagation` 指定传播行为、`isolation` 指定隔离度、`timeout` 指定事务的超时时间等。**如果不明确指定的话，将采用 `DefaultTransactionDefinition` 的设置内容。**

**表 20-1 `<tx:method/>` 属性对照表（p410）**

| 属性名 | 说明 |
|---|---|
| `name` | 事务元数据将要加之于上的**业务方法名称**，可以使用 `*` 通配符 |
| `propagation` | 事务的**传播行为**，不明确指定的话**默认值为 `REQUIRED`**。⚠️ 该名称**去掉了 `TransactionDefinition` 中常量名称的前缀**，指定时需要注意 |
| `isolation` | 用于指定事务的**隔离度**，不明确指定的话**默认值为 `default`**（也是 `TransactionDefinition` 中常量名称去掉前缀） |
| `timeout` | 事务的**超时时间**，**默认值为 -1** |
| `read-only` | 指定事务是否为**只读事务**，默认值为 `false` |
| `rollback-for` | 用于指定能够**触发事务回滚的异常类型**，例如 `rollback-for="cn.spring21.unveilspring.QuoteException"`；如果有**多个异常类型**需要指定，各类型之间可以通过**逗号分隔** |
| `no-rollback-for` | 与 `rollback-for` **正好相反**，即使抛出 `no-rollback-for` 指定的异常类型也**不回滚事务** |

> [!note] 剩下的工作就是 AOP 配置
> 通过 `<tx:advice>` 指定的事务信息，需要 **Spring AOP 的支持才能织入到具体的业务对象**，所以剩下的工作实际上是 AOP 的配置了（`<aop:config>` + `<aop:pointcut>` + `<aop:advisor>`）。
> 在 Spring AOP 部分已经说过，**`<aop:config>` 底层也是依赖于自动代理机制**。
> 作者感言：**新的基于 XSD 的配置方式，只是换了一身简洁明快的外衣，而我想让大家看到的，则是外衣里面的东西。**

#### 20.2.3 注解元数据驱动的声明式事务（p410）

> [!note] 基本原理
> 随着 Java 5（Tiger）的发布，注解越来越受到开发人员的关注和喜爱。如果你的应用程序构建在 **Java 5 或者更高版本的虚拟机**上，那么也可以使用 Spring 提供的基于注解的声明式事务管理。
> 原理：将对应业务方法的事务元数据**直接通过注解标注到业务方法或者业务方法所在的对象上**，然后在业务方法执行期间，通过**反射**读取标注在该业务方法上的注解所包含的元数据信息，最终将根据读取的信息为业务方法**构建事务管理的支持**。
>
> ⚠️ 即使不使用 Java 5，也不意味着不能使用源码中的元数据驱动的声明式事务，比如可以使用 **commons attributes**（http://commons.apache.org/attributes/）。但 Java 5 的注解可以带来更多的东西，比如**编译器检查、IDE 良好的重构支持**等。

**`@Transactional` 注解定义（p410）**

```java
// 代码清单 20-16  Transactional 的定义
@Target({ElementType.METHOD, ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Inherited
@Documented
public @interface Transactional
{
    Propagation propagation() default Propagation.REQUIRED;
    Isolation isolation() default Isolation.DEFAULT;
    int timeout() default TransactionDefinition.TIMEOUT_DEFAULT;
    boolean readOnly() default false;
    Class<? extends Throwable>[] rollbackFor() default {};
    String[] rollbackForClassName() default {};
    Class<? extends Throwable>[] noRollbackFor() default {};
    String[] noRollbackForClassName() default {};
}
```

> [!note] 与 `<tx:method/>` 的对应
> 通过 `@Transactional` 可以指定**与 `<tx:method/>` 几乎相同的信息**。当然，现在**不用指定方法名称**了，因为 `@Transactional` 直接标注到了业务方法或者业务方法所在的对象定义上。

```java
// 代码清单 20-17  使用 @Transactional 标注事务管理目标类的代码示例
@Transactional
public class QuoteService implements IQuoteService
{
    private JdbcTemplate jdbcTemplate;

    @Transactional(propagation=Propagation.SUPPORTS, readOnly=true, timeout=20)
    public Quote getQuote() {
        return (Quote) getJdbcTemplate().queryForObject("SELECT * FROM fx_quote where quote_id=211", new RowMapper() {
            public Object mapRow(ResultSet rs, int row) throws SQLException {
                Quote quote = new Quote();
                // ...
                return quote;
            }});
    }

    @Transactional(propagation=Propagation.SUPPORTS, readOnly=true, timeout=20)
    public Quote getQuoteByDateTime(DateTime dateTime) {
        throw new NotImplementedException();
    }
    public void saveQuote(Quote quote) {
        throw new NotImplementedException();
    }
    public void updateQuote(Quote quote) {
        throw new NotImplementedException();
    }
    public void deleteQuote(Quote quote) {
        throw new NotImplementedException();
    }

    public JdbcTemplate getJdbcTemplate() { return jdbcTemplate; }
    public void setJdbcTemplate(JdbcTemplate jdbcTemplate) { this.jdbcTemplate = jdbcTemplate; }
}
```

> [!note] 类级别与方法级别的继承关系（p412）
> - 如果将 `@Transactional` 标注为**对象级别**，对象中的方法将「**继承**」该对象级别上的 `@Transactional` 的事务管理元数据信息。
> - 如果某个方法有特殊的事务管理需求，可以在**方法级别**添加更加详细的 `@Transactional` 设定（比如 `getQuote*` 方法）。
> - 通过将相同的事务管理行为**提取到对象级别的 `@Transactional`**，可以有效地**减少标注的数量**。
> - 如果不为 `@Transactional` 指定自定义的一些设定，它也会像 `<tx:method/>` 那样采用与 `DefaultTransactionDefinition` 一样的事务定义内容。

**`@Transactional` 只是一个标志——必须有基础设施去读取它（p412）**

> [!warning] 关键认知
> 只通过 `@Transactional` 标注业务对象以及对象中的业务方法，**并不会为业务方法带来任何事务管理的支持**。`@Transactional` **只是一个标志而已**，需要我们在执行业务方法的时候**通过反射读取这些信息，并根据这些信息构建事务**，才能使这些声明的事务行为生效。

```java
// 代码清单 20-18  @Transactional 声明式事务实现原型代码示例
public Quote getQuote()
{
    try {
        Method method = quoteService.getClass().getDeclaredMethod("getQuote", null);
        boolean isTxAnnotationPresent = method.isAnnotationPresent(Transactional.class);
        if (!isTxAnnotationPresent) {
            return (Quote) quoteService.getQuote();
        }
        Transactional txInfo = method.getAnnotation(Transactional.class);
        TransactionTemplate transactionTemplate = new TransactionTemplate(transactionManager);
        if (!txInfo.propagation().equals(Propagation.REQUIRED)) {
            transactionTemplate.setPropagationBehavior(txInfo.propagation().value());
        }
        if (txInfo.readOnly()) {
            transactionTemplate.setReadOnly(true);
        }
        return (Quote) transactionTemplate.execute(new TransactionCallback() {
            public Object doInTransaction(TransactionStatus txStatus) {
                return quoteService.getQuote();
            }});
    } catch (SecurityException e) {
        e.printStackTrace();  // 不要这样做
        return null;
    } catch (NoSuchMethodException e) {
        e.printStackTrace();  // 不要这样做
        return null;
    }
}
```

> [!tip] 好消息：不用自己写这些底层逻辑
> 通过在容器的配置文件中指定**如下一行配置**，这些「搜寻注解、读取内容、构建事务」等工作**全都由 Spring 的 IoC 容器搞定**：
> ```xml
> <tx:annotation-driven transaction-manager="transactionManager"/>
> ```

**所以，使用注解元数据驱动的声明式事务管理，基本上就只需要做两件事：**

1. **使用 `@Transactional` 标注相应的业务对象以及相关业务方法。** 这一步通常由业务对象的开发者统一负责，`@Transactional` 的使用使得**元数据以及业务逻辑的实现全部集中到了一处**，有了 IDE 的支持，管理起来更是得心应手。
2. **在容器的配置文件中设定事务基础设施。** 我们需要添加 `<tx:annotation-driven transaction-manager="transactionManager"/>` 以便有人使用我们所标注的 `@Transactional`；并且需要给出相应的事务管理器——要进行事务管理，没有它可不行。

```xml
<!-- 代码清单 20-19  使用 @Transactional 进行声明式事务管理的完整配置代码示例 -->
<tx:annotation-driven transaction-manager="transactionManager"/>

<bean id="transactionManager" class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
    <property name="dataSource" ref="dataSource"/>
</bean>

<bean id="dataSource" class="org.apache.commons.dbcp.BasicDataSource" destroy-method="close">
    <property name="url" value="jdbc:mysql://localhost/dbName"/>
    <property name="driverClassName" value="com.mysql.jdbc.Driver"/>
    <property name="username" value="..."/>
    <property name="password" value="..."/>
</bean>

<bean id="jdbcTemplate" class="org.springframework.jdbc.core.JdbcTemplate">
    <property name="dataSource" ref="dataSource"/>
</bean>

<bean id="quoteService" class="...QuoteService">
    <property name="jdbcTemplate" ref="jdbcTemplate"/>
</bean>

<bean id="client" class="...QuoteSerivceClient">
    <property name="quoteService" ref="quoteService"/>
</bean>
```

> [!warning] Spring 的官方建议（高频考点）
> **Spring 推荐 `@Transactional` 标注于具体的业务实现类或者实现类的业务方法上。**
> **之所以如此**，是因为 Spring AOP 可以采用两种方式来生成代理对象（**动态代理**或者 **CGLIB**）：
> - 如果将 `@Transactional` 标注于**业务接口的定义**上，那么当使用**动态代理**机制构建代理对象时，读取接口定义上的 `@Transactional` 信息是**没有问题**的；
> - **可是当使用 CGLIB 构建代理对象的时候，则无法读取接口上定义的 `@Transactional` 数据。**

#### 20.3 小结（p413）

本章主要阐述了如何使用 Spring 事务抽象框架进行事务管理的相关内容，分别就**编程式事务管理**和**声明式事务管理**进行了详细阐述。

> [!question] 第 20 章 自测题
> 1. 编程式事务管理的两种方式是什么？作者推荐哪一种？为什么？
> 2. 直接使用 `PlatformTransactionManager` 的缺点是什么？
> 3. `TransactionTemplate` 提供的两个 Callback 接口是什么？唯一区别是什么？
> 4. `TransactionTemplate` 对异常的处理约定是什么（哪些异常会自动回滚）？
> 5. 让当前事务回滚的两种方式分别是什么？各自的适用场景？
> 6. 只 `setRollbackOnly()` 而不记录日志会有什么后果？
> 7. `TransactionTemplate` 无法处理什么情况？原因是什么？
> 8. 用 Savepoint 创建嵌套事务的银行转账示例中，`createSavepoint` / `rollbackToSavepoint` / `releaseSavepoint` 分别在什么时候调用？
> 9. 为什么该场景不能用 `PROPAGATION_REQUIRES_NEW` 代替 Savepoint？
> 10. 基于 Savepoint 的嵌套事务需要什么底层支持？
> 11. 从 `TransactionFacade` 到「动态代理拦截器」的思路演进是怎样的？
> 12. `PrototypeTransactionInterceptor` 原型暴露了哪两个「不好确定」的逻辑？分别怎么解决？
> 13. 为什么说 `TransactionAttribute` 就是「增加了异常回滚信息的 `TransactionDefinition`」？
> 14. XML 元数据驱动的 4 种配置方式分别是什么？
> 15. `TransactionAttributeSource` 接口的三个实现类分别以什么作为 Key 存储元数据？
> 16. `transactionAttributes` 与 `transactionAttributeSource` 两个属性分别会构造出哪种 `TransactionAttributeSource` 实现？
> 17. 使用 `ProxyFactoryBean` 时最常见的踩坑点是什么？
> 18. String 形式事务属性的完整规则是什么？`+Exception` 与 `-Exception` 分别代表什么？
> 19. 为什么说 `TransactionProxyFactoryBean` 是「一站式」的？如何用 bean 定义模板简化？
> 20. `BeanNameAutoProxyCreator` 相比前两种方式简化了什么？
> 21. 表 20-1 中 `<tx:method/>` 的各属性默认值分别是什么？
> 22. `<tx:advice>` 底层是什么？`transaction-manager` 属性何时可以省略？
> 23. `@Transactional` 的定义中有哪些属性？默认值分别是什么？
> 24. 类级别与方法级别的 `@Transactional` 是什么关系？
> 25. 为什么只标注 `@Transactional` 不会生效？需要加什么配置？
> 26. 为什么 Spring 推荐把 `@Transactional` 标注在实现类而非接口上？

---

### 第 21 章 Spring 事务管理之扩展篇（p414）

> [!tip] 本章内容
> - 理解并活用 `ThreadLocal`
> - 谈 Strategy 模式在开发过程中的应用
> - Spring 与 JTA 背后的奥秘

#### 21.1 理解并活用 ThreadLocal（p414）

> [!note] 本章动机
> 之前在事务管理器实现原型的讲解中，展示了 `ThreadLocal` 在 Spring 事务管理框架中所起的**核心作用**（通过 `ThreadLocal` 避免 connection-passing 方式的尴尬）。但作者认为**这只是反映了 `ThreadLocal` 使用中的一个侧面**，为了让大家更加深入理解并在之后的开发活动中灵活使用它，特增加了本章内容。

#### 21.1.1 理解 `ThreadLocal` 的存在背景（p414）

- `ThreadLocal` 是 Java 语言提供的用于支持**线程局部变量（thread-local variable）**的标准实现类。
- 可以在称为 **Thread-Specific Storage Pattern** 的多线程编程模式中一窥 `ThreadLocal` 的典型应用场景（《Java 多线程设计模式》一书中有详细介绍）。

> [!note] 澄清社区争论（作者的核心观点）
> 国内 Java 技术社区对 `ThreadLocal` 的理解百家争鸣：有的将 `ThreadLocal` 和 `synchronized` 放在一起讨论；有的说它们之间没有任何关系；还有的说 `ThreadLocal` 不是用来解决多线程环境下的对象共享问题的。
> **作者认为这些都没有说到点子上。**

> [!info] 「打架」比喻：保证线程安全的两种策略（p425）
> 假设你就是系统中的一个对象，出门遇到三名歹徒，你毫无退路只能一搏。
>
> **策略一：同步（Synchronization）** —— 你是个练家子，身边无人相助，只能同时对付三名歹徒。为不受伤害，你辗转腾挪、左躲右闪，尽量保证每一时刻**只对付一名歹徒**，以便最终全身而退。如果把三名歹徒对你的攻击顺序比作三个线程，你实际上是在用**同步**的方式来管理这三个线程对你的访问。
> **评价**：使用同步方式来管理多个线程对对象状态的访问以保证线程安全是**最常用**的方式。但你需要很辛苦地对待，稍一不慎就有可能受伤。
>
> **策略二：避免共享（ThreadLocal）** —— 「我要是孙悟空有多好」：揪一撮猴毛一吹，化作多个分身，「小的们，给我上！」现在再也不用苦熬了，**让一个分身对付一个歹徒**，让他们在各自的线程内各自折腾去吧！不用一对三，当然也就不可能破坏到我的完好状态。
> **评价**：通过**避免对象的共享**，同样达到线程安全的目的。都在各自的线程内跟各自的分身折腾，**自然也就不需要同步对单一共享资源的访问了**。**`ThreadLocal` 的出现，实际上就是帮助我们以策略二的方式来管理程序的线程安全。**

> [!note] 结论（务必记住）
> - **同步和 `ThreadLocal` 在横向上可能没有任何的关系，但从纵向上看，它们实际上都服务于同一个目的——帮助我们实现应用程序的线程安全。**
> - 说「`ThreadLocal` 不是用来解决多线程环境下对象共享问题的」也就更好解释了：它**是通过避免对象的共享来保证应用程序实现中的线程安全**。
> - **共享对象是 `ThreadLocal` 尽量避免的**。如果要管理的对象非要共享，`ThreadLocal` 自然不会理会这码子事儿了。
> - 实践原则：**只要当前环境允许，能不共享的尽量不要共享，反而更容易管理应用程序的线程安全。**

#### 21.1.2 理解 `ThreadLocal` 的实现（p425）

> [!note] 核心机制
> 虽然是通过 `ThreadLocal` 来设置特定于各个线程的数据资源，但 **`ThreadLocal` 自身不会保存这些特定的数据资源**。因为数据资源是特定于线程的，自然是由**每个线程自己来管理**。
> 每个 `Thread` 类都有一个 `ThreadLocal.ThreadLocalMap` 类型的名为 **`threadLocals`** 的实例变量，它就是保持那些通过 `ThreadLocal` 设置给这个线程的数据资源的地方。

```java
// ThreadLocal.set(data) 的等价逻辑
Thread thread = Thread.currentThread();
ThreadLocalMap threadlocalmap = thread.threadLocals;
// ...
threadlocalmap.set(this, obj);     // 以当前 ThreadLocal 作为 Key
```

> [!note] 要点
> - 当通过 `ThreadLocal` 的 `set(data)` 方法设置数据的时候，`ThreadLocal` 会**首先获取当前线程的引用**，然后通过该引用获取当前线程持有的 `threadLocals`，最后**以当前 `ThreadLocal` 作为 Key**，将要设置的数据设置到当前线程。
> - 至于余下的 `get()` 之类的方法，基本上也是同样的道理：都是首先取得当前线程，然后根据每个方法的语义，对当前线程所持有的 `threadLocals` 中的数据进行操作。
> - **`ThreadLocal` 就好像是一个窗口**：通过这个窗口，我们可以将特定于线程的数据资源**绑定**到当前线程，也可以**获取**绑定的数据资源，更可以**解除**之前绑定到当前线程的数据资源。在整个线程的生命周期内，我们都可以通过 `ThreadLocal` 这个窗口与当前线程打交道。

> [!info] 建议复习原书图表：第 426 页 - 图 21-1 公交线路和车站与线程和 ThreadLocal 之间的类比示意图
> 核心结论：
> - 城市中的各条公交线路 = 系统中的**一个个线程**；
> - 各条公交线路上的公交车辆 = `Thread` 的 **`threadLocals`**，用来运送特定于该条线路的乘客（**数据资源**）；
> - 公交线路沿线设置的多个**乘车点（Stop）** = **`ThreadLocal`**。
> - 虽然同一个乘车点可能会有多条公交线路共用，但同一时间，乘客只会搭乘他要乘坐并且当前经过的公交车。这与 `ThreadLocal` 和 `Thread` 的关系类似：虽然同一个 `ThreadLocal` 可以为多个线程指定数据资源，但**只会将数据资源指定到当前的线程**。

#### 21.1.3 `ThreadLocal` 的应用场景（p416）

> [!info] 建议复习原书图表：第 426 页 - 图 21-2 ThreadLocal 功能分析图
> 核心结论——可以从**两个维度**看待并灵活应用 `ThreadLocal`（两个方面不是严格独立的，更多时候相互依存、紧密结合）：
> - **横向上看**：更着眼于 `ThreadLocal` **横跨多个线程**的能力（这当然是 `ThreadLocal` 最初的目的所在）。为了以更加简单的方式来管理应用程序的线程安全，`ThreadLocal` 干脆**将没有必要共享的对象不共享，直接为每个线程分配一份各自特定的数据资源**。
> - **纵向上看**：着眼于 `ThreadLocal` 在**单一线程内**可以发挥的能力——通过 `ThreadLocal` 设置的特定于各个线程的数据资源，可以随着所在线程的执行流程「**随波逐流**」。

**具体应用场景（4 类）**

**（1）管理应用程序实现中的线程安全**

- 对于某些**有状态的或者非线程安全的对象**，我们可以在多线程程序中为每个线程都分配**相应的副本**，而不是让多个线程共享该类型的某个对象，从而避免了需要协调多个线程对这些对象进行访问的「危险」工作。
- **典型例子：`Connection`**。`Connection` 对象就属于那种**有状态并且非线程安全**的类。为了保证多个线程使用 `Connection` 进行数据访问过程中的安全，我们通过 `ThreadLocal` 为每个线程分配一个它们各自持有的 `Connection`，从而**避免了对单一 Connection 资源的争用**。
- 毕竟，**在 JDBC 中是一个 `Connection` 对应一个事务**。如果所有的线程都共用一个 `Connection`，那么整个事务管理就有点儿失控的感觉了。

> [!note] 与前文呼应
> 之前以简化形式展示 Spring 事务框架如何管理 `Connection` 时，只是强调了**使用 `ThreadLocal` 来避免 "connection passing" 的尴尬**；而实际上，**通过 `ThreadLocal` 来保证 `Connection` 在多线程环境下的正确使用，应该也是 Spring 事务框架使用 `ThreadLocal` 进行 `Connection` 管理的原因之一**。

**（2）实现当前程序执行流程内的数据传递**

- 这种场景下更多关注的是在**单一的线程环境**中使用 `ThreadLocal`。
- 在剥离线程安全等因素的考虑之后，**"connection passing" 实际上就可以看作这个场景下的一例**。
- 其他例子：
  - 通过 `ThreadLocal` 来**跟踪保存在线程内的日志序列**——在程序执行的任何必要执行点将系统跟踪信息添加到 `ThreadLocal`，然后在合适的时点取出分析；
  - 通过 `ThreadLocal` 来**保存某种全局变量**——在线程内执行流程的某个时点设置该全局变量，然后在合适的位置获取其值以做某些判断工作等。
- **只要你愿意，任何合适的数据都可以通过「`ThreadLocal` 在单一线程内传递数据」这一功能进行传递。**

> [!warning] 风险与最佳实践
> 采用 `ThreadLocal` 进行当前执行流程内的数据传递，可以**避免耦合性很强的方法参数形式的数据传递方式**。
> **但这有些像是让数据随着「暗流」漂泊的意思，一旦处理不当就会出现「触礁」之类的事故**，比如**资源没有适当的清理导致系统行为差异**。
> → **通常应该通过一组框架类来规范并屏蔽对 `ThreadLocal` 的直接操作，尽量避免应用代码的直接接触。**

**（3）某些情况下的性能优化**

- 有些情况下，系统中一些**没有必要共享的对象被设置成了共享**。为了保证线程安全以及对象状态的正确，往往就得通过**同步**等方式对多线程的访问进行管理和控制。这时各个线程在走到该共享对象的时候就得**排队**，一个一个地访问，显然将严重影响系统的处理性能。
- 比喻：**去银行取款的时候就一个窗口在营业，而你又急着取钱**。
- 所以，**能够避免共享的时候就尽量不要共享，多开几个营业窗口，要比单一营业窗口的处理速度快得多**。
- 某些情况下，通过 `ThreadLocal` 这种「**以空间换时间**」的方式来管理对象访问，可以收到更好的响应效果。

**（4）per-thread Singleton**

- 当某项资源的**初始化代价有些大**，并且在整个执行流程中还会**多次访问**它的时候，为了避免在访问时每次都需要去初始化该项资源，我们可以在**第一次将该资源初始化完成之后**，直接通过 `ThreadLocal` 将其绑定到当前线程；之后，所有对该资源的访问都从当前线程获取即可。
- 这实际上与「实现当前程序执行流程内的数据传递」的应用场景很相似，不过该场景**更侧重于资源管理**。

#### 21.1.4 使用 `ThreadLocal` 管理多数据源切换的条件（p417）

> [!note] 问题背景
> 第 16 章介绍了如何实现一个简单的 `AbstractRoutingDataSource` 原型来管理多个数据源之间的切换。当时的原型实现可能让你觉得过于简单而不甚真实——它只需要**内部条件**就可以实现数据源切换的判断。
> **更多时候，需要外部条件的介入**，这就会有一个问题：**如何为 `AbstractRoutingDataSource` 的实现子类传入这些外部条件相关的数据？** `ThreadLocal` 这个时候就可以派上用场。

**思路**
- 通过 `ThreadLocal` **保存每个数据源所对应的标志**（该标志以**枚举类**的形式给出）；
- `AbstractRoutingDataSource` 在通过 `determineCurrentLookupKey()` 获取对应数据源的键值的时候，**直接从 `ThreadLocal` 获取当前线程所持有的数据源对应标志然后返回**；
- 至于「什么情况下使用哪个具体的数据源」的问题，则由应用程序的需求来决定——只要在必要的地方，将所要使用的具体数据源的对应标志通过 `ThreadLocal` **绑定到当前线程**即可。

**完整实现流程（5 步）**

**第 1 步：给出枚举类（假设有 MAIN、INFO 和 DBLINK 三个数据源）**

```java
public enum DataSources {
    MAIN, INFO, DBLINK;
}
```

**第 2 步：定义所使用的 `ThreadLocal`（「没有车站，我们可没法上车啊！」）**

```java
// 代码清单 21-1  持有数据源标志的 ThreadLocal 的 DataSourceTypeManager 定义
public class DataSourceTypeManager
{
    private static final ThreadLocal<DataSources> dsTypes = new ThreadLocal<DataSources>() {
        @Override
        protected DataSources initialValue() {
            return DataSources.MAIN;
        }
    };

    public static DataSources get()
    {
        return dsTypes.get();
    }

    public static void set(DataSources dataSourceType)
    {
        dsTypes.set(dataSourceType);
    }

    public static void reset()
    {
        dsTypes.set(DataSources.MAIN);
    }
}
```

**第 3 步：实现 `AbstractRoutingDataSource`**

```java
public class ThreadLocalVariableRoutingDataSource extends AbstractRoutingDataSource {
    @Override
    protected Object determineCurrentLookupKey() {
        return DataSourceTypeManager.get();
    }
}
```

**第 4 步：注册到 IoC 容器**

```xml
<!-- 代码清单 21-2  基于 ThreadLocal 的多数据源切换相关类配置 -->
<bean id="mainDataSource" class="org.apache.commons.dbcp.BasicDataSource" destroy-method="close">
    <property name="url" value="..."/>
    <property name="driverClassName" value="..."/>
    <property name="username" value="..."/>
    <property name="password" value="..."/>
</bean>
<bean id="infoDataSource" class="org.apache.commons.dbcp.BasicDataSource" destroy-method="close">
    <!-- ... -->
</bean>
<bean id="dblinkDataSource" class="org.apache.commons.dbcp.BasicDataSource" destroy-method="close">
    <!-- ... -->
</bean>

<bean id="dataSource" class="...ThreadLocalVariableRoutingDataSource">
    <property name="defaultTargetDataSource" ref="..."/>
    <property name="targetDataSources">
        <map key-type="...DataSources">
            <entry key="MAIN" value-ref="mainDataSource"/>
            <entry key="INFO" value-ref="infoDataSource"/>
            <entry key="DBLINK" value-ref="dblinkDataSource"/>
        </map>
    </property>
</bean>
```

> [!warning] 配置注意点
> 我们在配置 `ThreadLocalVariableRoutingDataSource` 所使用的多个目标数据源的时候，使用了 `<map>` 的 **`key-type` 属性指明了键值的类型**，否则就得通过其他的方式来确定枚举类的各值作为 key 与目标数据源之间的对应关系。

**第 5 步：使数据源切换生效**

```java
DataSourceTypeManager.set(DataSources.INFO);
// 或者
DataSourceTypeManager.set(DataSources.DBLINK);
// ...
// 此后通过 ThreadLocalVariableRoutingDataSource 所进行的数据访问，则会使用我们所设定的具体数据源
```

> [!tip] 放置位置的建议
> 至于说以上代码要放在什么地方，**可以因应用程序而异**：
> - 可以在**程序或者某个线程启动之后**进行设置；
> - 也可以在**某个 AOP 的拦截器中**，根据条件判断来进行设定以实现数据源的切换；
> - 等等。

#### 21.2 谈 Strategy 模式在开发过程中的应用（p420）

> [!note] Strategy 模式本意
> **封装一系列可以互相替换的算法逻辑，使得具体算法的演化独立于使用它们的客户端代码。**

**反面示例：信贷系统还款方式计算（p420）**

场景：信贷系统通常提供多种还款方式（**等额本金还款**、**等额本息还款**、**一次还本付息**等），针对每位顾客所选择的还款方式，需要按照具体逻辑计算每次所需归还的本金以及利息的额度。

```java
// 代码清单 21-3  使用多重条件语句实现多种算法逻辑的代码示例
public RepaymentDetails calculateRepayment(BigDecimal totalAmount, String customerId)
{
    RepaymentDetails details = new RepaymentDetails();
    Object type = getRepaymentTypeByCustomerId(customerId);
    if (isEqualInterestRepaymentType(type))
    {
        BigDecimal interest = getEqualInterestOfCentrelBank();
        YearMonthDay repaymentInterval = getRepaymentIntervalByCustomerId(customerId);
        // 根据 totalAmount 和其他数据执行计算
    }
    if (isEqualPrincipalRepaymentType(type))
    {
        BigDecimal interest = getStandardInterestOfCentrelBank();
        YearMonthDay repaymentInterval = getRepaymentIntervalByCustomerId(customerId);
        // 根据 totalAmount 和其他数据执行计算
    }
    if (isOnceForAll(type))
    {
        BigDecimal interest = getStandardInterestOfCentrelBank();
        // 根据 totalAmount 和其他数据执行计算
    }
    return details;
}
```

> [!warning] 这种实现方式的问题（即使做进一步改进，只要总体结构上不做任何变更，问题依然存在）
> 1. **客户端代码与算法逻辑代码相互混杂**，导致客户端代码过于复杂并且后期难以维护；
> 2. **混杂的算法逻辑代码与客户端代码耦合性太强**，算法的变更或者添加新的算法都会直接导致客户端代码的调整，使得客户端代码和算法逻辑代码**无法独立演化**；
> 3. 几乎同一逻辑单元内实现的各种算法，**无可避免地需要多重的条件语句**来区分针对不同算法所使用的数据或者对应算法的特定逻辑实现。

> [!info] 建议复习原书图表：第 431 页 - 图 21-3 `RepaymentStrategy` 场景图
> 核心结论：使用 Strategy 模式重构后——先通过 `RepaymentStrategy` 定义来**抽象还款逻辑算法**，然后针对不同的还款方式给出 `RepaymentStrategy` 定义的不同实现（`EqualInterestStrategy` / `EqualPrincipalStrategy` / `OnceForAllStrategy`）。对于使用还款逻辑的客户端代码（`StrategyContext`）来说，它**只需要获取相应的 `RepaymentStrategy` 引用，并调用接口公开的计算接口即可**。客户端代码只需要跟策略接口打交道，而算法的变更以及添加，对于使用策略接口进行计算操作的客户端代码来说**几乎没有任何影响**。

> [!note] 作者的重要洞察（p421）
> **虽然 Strategy 模式定义上强调的是对「算法」的封装，但我们不应该只着眼「算法」一词。实际上，只要能够有效地剥离客户端代码与特定关注点之间的依赖关系，Strategy 模式就应该进入考虑之列。**
> **在这一点上，Spring 框架的事务抽象就是一个很好的范例**：通过将使用不同事务管理 API 进行事务管理的界定行为进行统一的抽象，客户端代码可以以透明的方式使用 `PlatformTransactionManager` 这一策略接口进行事务界定；即使具体的事务策略需要变更，对于客户端代码来说也不会造成过大的冲击。

**Spring 框架中使用 Strategy 模式的其他位置**

| 位置 | 策略接口 | 具体实现类 |
|---|---|---|
| IoC 容器实例化 bean | `InstantiationStrategy` | `CglibSubclassingInstantiationStrategy`、`SimpleInstantiationStrategy` |
| Validation 框架 | `org.springframework.validation.Validator` | 根据具体场景提供不同的验证逻辑，差异对客户端透明 |
| 事务抽象框架 | `PlatformTransactionManager` | `DataSourceTransactionManager` / `HibernateTransactionManager` / `JtaTransactionManager` 等 |

> [!note] 其他框架中的 Strategy 模式
> 最常用的 **jakarta commons logging** 中，**`Log` 接口就是一个策略接口**，`Jdk14Logger`、`Log4JLogger` 以及 `SimpleLog` 等都是具体的策略实现类。
> **可见，只要针对同一件事情有多种选择的时候，我们都可以考虑用 Strategy 模式来统一一下抽象接口，为客户端代码谋福祉。**

**客户端代码使用 Strategy 模式的两种方式（p421）**

> [!note] Strategy 模式的重点在于**通过统一的抽象，向客户端屏蔽其所依赖的具体行为**，但该模式**并没有关注客户端代码应该如何来使用这些行为**。

| 方式 | 说明 | 处理办法 |
|---|---|---|
| **① 客户端整个生命周期内只依赖于单一的策略** | Spring 提供的事务抽象可归属这一类。使用 `PlatformTransactionManager` 进行事务界定的客户端代码，在其整个生命周期内只依赖于**一个**实现类（或 `DataSourceTransactionManager`，或 `HibernateTransactionManager` 等） | 这种情况**比较容易处理**，直接为客户端代码**注入**所需要的策略实现类即可 |
| **② 客户端整个生命周期内可能动态依赖多个策略** | 还款场景中，客户端需要根据**每个顾客**选择的还款方式，来决定使用哪个策略实现类为其计算对应的还款明细 | 见下文 |

> [!warning] 方式 ② 的尴尬（p432）
> 你会发现：**Strategy 模式通常宣称的「可以避免多重条件语句」的问题，其实只是将其转移给了客户端代码而已**：

```java
// 代码清单 21-4  客户端动态选择策略的代码示例（条件语句只是被转移了）
RepaymentStrategy strategy = fallbackStrategy();

public RepaymentDetails calculateRepayment(BigDecimal totalAmount, String customerId)
{
    Object type = getRepaymentTypeByCustomerId(customerId);
    if (isEqualInterestRepaymentType(type))
    {
        strategy = new EqualInterestStrategy();
    }
    if (isEqualPrincipalRepaymentType(type))
    {
        strategy = new EqualPrincipalStrategy();
    }
    if (isOnceForAll(type))
    {
        strategy = new OnceForAllStrategy();
    }
    return strategy.performCalculation();
}
```

**解决办法：提前准备一个「具体策略类型 ↔ 对应条件」的关系映射（3 步）**

**第 1 步：在客户端代码中声明一个对关系映射的依赖**

```java
public class StrategyContext {
    private Map<Object, RepaymentStrategy> strategyMapping;
    // setter/getter 方法
}
```

**第 2 步：通过 IoC 容器注入所有客户端可能动态依赖的策略实现类实例**

```xml
<!-- 代码清单 21-5  策略关系映射配置示例 -->
<bean id="strategyContext" class="...StrategyContext">
    <property name="strategyMapping">
        <ref local="strategyMapping"/>
    </property>
</bean>

<util:map id="strategyMapping">
    <entry key="EQUAL_INTEREST">
        <bean class="...EqualInterestStrategy"></bean>
    </entry>
    <entry key="EQUAL_PRINCIPAL">
        <bean class="...EqualPrincipalStrategy"></bean>
    </entry>
    <entry key="ONCE_FOR_ALL">
        <bean class="...OnceForAllStrategy"></bean>
    </entry>
</util:map>
```

**第 3 步：在计算还款明细的方法中，直接从关系映射中获取具体的策略**

```java
// 代码清单 21-6  根据关系映射获取具体策略的代码示例
RepaymentStrategy strategy = fallbackStrategy();

public RepaymentDetails calculateRepayment(BigDecimal totalAmount, String customerId)
{
    Object type = getRepaymentTypeByCustomerId(customerId);
    RepaymentStrategy strategy = strategyMapping.get(type);
    // 检查约束条件
    if (strategy == null) {
        strategy = fallbackStrategy();
    }
    return strategy.performCalculation();
}
```

> [!tip] 补充
> 除了使用 IoC 容器注入映射关系，我们还可以将对应应用程序的映射关系放到**数据库**或者**其他外部配置文件**，甚至**注解**中。
> ⚠️ 通过 IoC 容器**一次注入多个策略实例，可能需要占用多一些的系统资源**；对于资源紧要的应用来说，可以考虑**通过反射等方式按需构建具体策略实例**。

> [!note] 结语
> 在系统中合理地使用 Strategy 模式可以使得系统向着「**高内聚，低耦合**」的理想方向迈进，在改善应用程序代码结构的同时，进一步提高产品质量。
> 实际上，**Strategy 模式更是多态（Polymorphism）的完美体现**——当你的 OO 内功修炼到「炉火纯青」的时候，你会发现，所谓的 Strategy 模式的概念，在你的脑海中或许已经淡然了。

#### 21.3 Spring 与 JTA 背后的奥秘（p422）

> [!note] 普遍说法
> 无论是 Spring 的参考文档，还是大多数介绍 Spring 的书籍，在提到使用 Spring 的 `JtaTransactionManager` 进行分布式事务管理的时候，**都强调需要使用从应用服务器的 JNDI 服务获取的 `dataSource`，而不是本地配置的普通 `dataSource`。**

> [!info] 建议复习原书图表：第 423 页 - 图 21-4 `JtaTransactionManager` 和 `DataSource` 之间的是与非
> 核心结论：**推荐** `JndiObjectFactoryBean` 从 JNDI 获取的 `dataSource` 搭配 `JtaTransactionManager`；**不推荐** 本地定义的 C3P0 `ComboPooledDataSource` 搭配 `JtaTransactionManager`。

**那么原因是什么呢？**

**常识对比**：事务管理是要加之于具体的事务资源上的，所以通常的 `PlatformTransactionManager` 实现都会有相对应的事务资源的引用——`DataSourceTransactionManager` 需要指定 `DataSource`，`HibernateTransactionManager` 需要指定 `SessionFactory`。

```xml
<!-- 代码清单 21-7  使用 DataSourceTransactionManager 的配置示例 -->
<bean id="dataSource" class="com.mchange.v2.c3p0.ComboPooledDataSource" destroy-method="close">
    <property name="driverClass" value="${jdbc.driverClassName}"/>
    <property name="jdbcUrl" value="${jdbc.url}"/>
    <property name="user" value="${jdbc.username}"/>
    <property name="password" value="${jdbc.password}"/>
</bean>

<bean id="transactionManager" class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
    <property name="dataSource" ref="dataSource"/>
</bean>
```

> [!question] 核心疑问
> 从常识上来讲，像 `DataSourceTransactionManager` 这样才是正常的情况。可是我们也看到，**`JtaTransactionManager` 确实没有明确指定依赖于哪个资源，却依然能够将需要加入分布式事务的资源纳入其管理范围。它是怎么做到的呢？**

**追根溯源：JTA 规范与 X/Open**

> [!note] 前提
> 在介绍 `JtaTransactionManager` 的时候我们说到：`JtaTransactionManager` 只是对各种具体的 **JTA 实现产品**提供的分布式事务管理功能进行了封装，它会将最终的工作**委派给具体的 JTA 实现**来做。所以追根溯源，我们不得不追到 JTA 规范以及 JTA 实现中。
> （作者注：JTA 规范本身**不到 100 页**，想要更深入地了解 JTA 的内容的话，翻一下也无妨。）

**第 1 步：RM 必须提供 `XAResource` 支持**

- 具体的事务资源（RDBMS、MessageQueue 等）要加入 JTA 管理的分布式事务，**JTA 规范要求其实现 `javax.transaction.xa.XAResource` 接口**。
- 所以希望加入 JTA 管理的分布式事务的 **RM（Resource Manager）通常会提供相应的适配器（Adaptor）**，用于提供基于 `XAResource` 的分布式事务交互能力——**比如关系数据库提供的支持 XA 的 JDBC 驱动程序，就是这样的适配器**。
- 这样，所有资源管理与事务交互的工作，基本上就由 RM 的适配器来统一管理了。

> [!info] 建议复习原书图表：第 425 页 - 图 21-5 TM 与 RM 之间的通信
> 核心结论：RM 拥有 `XAResource` 支持之后，JTA 的 `javax.transaction.TransactionManager`（称其为 **JTA TransactionManager**，区别于 Spring 的 `JtaTransactionManager`）与 RM 之间就可以进行通信。**适配器通常都有应答能力**，这样在 JTA TransactionManager 使用两阶段提交协议管理分布式事务的过程中，可以同每个 RM 进行交互。

**第 2 步：ApplicationServer 负责协调 TM 与 RM**

> [!warning] 关键
> **JTA TransactionManager 在事务管理过程中要与哪些 RM 打交道，却不是由它自己说了算的。想要参与 JTA 分布式事务的 RM 何时何地甚至怎样加入 JTA TransactionManager 管理的分布式事务，也不是每个 RM 自己说了算。**
> **JTA TransactionManager 与各个 RM 之间的联系要由 ApplicationServer（一般意义上的 TP Monitor）来进行协调！**
> ApplicationServer 为基于 JTA 的分布式事务**提供运行时环境**，并负责**协调 JTA TransactionManager 与各 RM 之间的交互**。

**完整交互流程（5 步）**

1. **绑定与获取**：ApplicationServer 一开始当然要先通过 **JNDI 绑定**它的 JTA 实现中的 `UserTransaction` 或者 `TransactionManager` 具体实现类，这样客户端应用程序就可以通过 JNDI 获取它们。现在客户端应用程序想要开始一个分布式事务，进而 `UserTransaction` 或者 `TransactionManager` 的相应方法被调用。
2. **分配 Xid**：ApplicationServer 内部会要求 TransactionManager 为当前事务**分配一个唯一的标志（以 `Xid` 表示）**，然后开始事务，并将**当前事务绑定到当前线程**。
3. **获取 TransactionalResource**：客户端跟 ApplicationServer 要求相应的数据资源进行数据访问，ApplicationServer 会跟 **RM 的适配器**要一个事务资源对象（我们暂且称之为 **TransactionalResource**）。该资源对象包含**两部分**：① JTA TransactionManager 需要与之交互的 **`XAResource`**；② 要公开给客户端应用程序使用的 **`Connection` 资源**。取得 TransactionalResource 之后，ApplicationServer 要做两件事情：
   - **(a)** 从 TransactionalResource 中取得 `XAResource` 给 TransactionManager，TransactionManager 开始通过获得的这个 `XAResource` 与 RM 进行交互。实际上，现在 TransactionManager 只是调用 **`XAResource.start(xid)`** 方法通知 RM **开始记录**。
   - **(b)** 然后再把与 `XAResource` 属于**同一个 TransactionalResource** 的 `Connection` 传给客户端应用程序使用，然后客户端应用程序就可以使用这个 Connection 进行数据访问操作了。
4. **关闭 Connection，结束记录**：客户端应用程序数据访问操作完成，**关闭**之前 ApplicationServer 传给的 `Connection`。ApplicationServer 在感知到 Connection 被关闭之后，会通知 TransactionManager，TransactionManager 则调用与这个 Connection 属于同一个 TransactionalResource 的 `XAResource` 的 **`end(xid)`** 方法结束事务记录。如果在当前分布式事务期间还有使用其他 RM 进行的数据操作，ApplicationServer 以几乎同样的方式从 RM 的适配器那里获取 TransactionalResource 类似的对象，然后协调 TransactionManager 完成余下的工作。
5. **两阶段提交**：当客户端通过 `UserTransaction` 或者 `TransactionManager` 的相应方法要求结束事务的时候，ApplicationServer 就会通知 TransactionManager 使用**两阶段提交协议**提交当前事务：
   - **(a)** TransactionManager 调用 `XAResource` 的 **`prepare(xid)`** 方法通知各个 RM **准备**提交事务；
   - **(b)** 如果各个 `XAResource` 回答全部 OK，TransactionManager 调用 `XAResource` 的 **`commit(xid)`** 方法通知各个 RM **最终提交**事务。

> [!info] 建议复习原书图表：第 426 页 - 图 21-6 ApplicationServer 协调分布式事务示意图
> 核心结论（**这正是「必须使用 JNDI DataSource」的真正原因**）：
> 各个 RM 确实参与到了 JTA TransactionManager 所管理的分布式事务中，只不过**参与的过程由 ApplicationServer 对客户端应用程序屏蔽了**。
> **之所以要求客户端应用程序通过应用服务器的 JNDI 获取 DataSource 等资源，是因为只有使用 ApplicationServer 公开的、与 `XAResource` 绑定到同一 `TransactionalResource` 的 `Connection`，才可以保证客户端应用程序所做的所有数据访问操作能够加入 ApplicationServer 所协调的分布式事务中。**
> ApplicationServer 为客户端应用程序公开与当前分布式事务相关的 Connection 的方式，就是**实现一个 `DataSource`，然后把该 DataSource 绑定到 JNDI**——这样客户端应用程序就可以通过从 JNDI 取得的 DataSource 中获取与事务相关的 Connection 了。
> **如果使用本地定义的 `DataSource`，因为它与当前分布式事务不发生任何关系，所以也就根本不可能参与到分布式事务中去。**

**例外：独立 JTA 实现（Atomikos / JOTM）**

> [!warning] 前提不成立的情况
> 如果我们使用的 JTA 实现**不是相应的 ApplicationServer 提供的**（比如可以独立使用的 **Atomikos** 或者 **JOTM** 等 JTA 实现），**要求我们从应用服务器的 JNDI 服务取得相应的 `DataSource` 这一前提也是不成立的**。
> 这时，我们**直接使用各个 JTA 产品提供的 `DataSource` 封装类**进行数据访问即可。**与 ApplicationServer 屏蔽掉 RM 与 TransactionManager 之间的关系一样，这些产品也有与 ApplicationServer 完成同样工作的角色**，为我们关联具体的 RM 与当前产品的 TransactionManager。

```xml
<!-- 代码清单 21-8  在 Spring 中使用 Atomikos 进行分布式事务的配置示例 -->
<bean id="datasource1" class="com.atomikos.jdbc.SimpleDataSourceBean"
      init-method="init" destroy-method="close">
    <property name="uniqueResourceName" value="XADBMS_ONE"/>
    <property name="xaDataSourceClassName" value="COM.FirstSQL.Dbcp.DbcpXADataSource"/>
    <property name="xaDataSourceProperties" value="user=username;portNumber=8000"/>
    <property name="exclusiveConnectionMode" value="true"/>
</bean>

<bean id="datasource2" class="com.atomikos.jdbc.SimpleDataSourceBean"
      init-method="init" destroy-method="close">
    <property name="uniqueResourceName" value="XADBMS_TWO"/>
    <property name="xaDataSourceClassName" value="COM.FirstSQL.Dbcp.DbcpXADataSource"/>
    <property name="xaDataSourceProperties" value="user=username;portNumber=8000"/>
    <property name="exclusiveConnectionMode" value="true"/>
</bean>

<bean id="atomikosTransactionManager" class="com.atomikos.icatch.jta.UserTransactionManager"
      init-method="init" destroy-method="close">
    <property name="forceShutdown" value="true"/>
</bean>

<bean id="atomikosUserTransaction" class="com.atomikos.icatch.jta.UserTransactionImp">
    <property name="transactionTimeout" value="200"/>
</bean>

<bean id="springTransactionManager" class="org.springframework.transaction.jta.JtaTransactionManager">
    <property name="transactionManager" ref="atomikosTransactionManager"/>
    <property name="userTransaction" ref="atomikosUserTransaction"/>
</bean>

<bean id="dao" class="...">
    <property name="dataSource" ref="datasource1"/>
</bean>
```

> [!note] 配置要点
> 我们需要**告知 Spring 的 `JtaTransactionManager` 使用 Atomikos 的 `userTransaction` 和 `transactionManager` 实现**。而至于 Atomikos 的 `userTransaction` 和 `transactionManager` **到底如何与 RM（数据库、消息队列以及其他）进行交互，那就是 Atomikos 的事情了。**

> [!warning] 不要被名字迷惑
> **不要被 Atomikos 的 `SimpleDataSourceBean` 的名字给迷惑了。**
> 另外，只要应用程序使用的数据库提供了**有 XA 支持的数据库驱动**，我们就可以通过 `SimpleDataSourceBean` 来配置需要的支持 XA 的 `DataSource`，但各个参数的设置需要参考相应驱动程序的文档。
> 比如：**多个 Atomikos 的 `SimpleDataSourceBean` 存在的情况下，它们对应的 `uniqueResourceName` 必须是不同的！**

**Spring 2.x 的简化配置（p426）**

Spring 2.1 版本发布后，在 XSD 的配置中，可使用 `tx` 命名空间下**专门为 `JtaTransactionManager` 提供的配置元素**来简化其配置：

```xml
<tx:jta-transaction-manager/>
```

> [!note] 当然，如果需要，也可以通过内嵌的 `<property>` 指定使用自定义的 `userTransaction` 或者 `transactionManager`。

#### 21.4 小结（p427）

作为 Spring 事务抽象框架的扩展篇，本章主要挖掘了事务抽象框架中有关 **`ThreadLocal` 的实践**、**策略模式的实践**，以及**分布式事务管理的简单分析**这三点内容。作者希望以这些内容为砖，能够引出更多的玉。

> [!question] 第 21 章 自测题
> 1. 「打架」比喻中，同步与 `ThreadLocal` 分别对应哪种策略？
> 2. 同步与 `ThreadLocal` 的横向与纵向关系分别是怎样的？
> 3. `ThreadLocal` 自身保存数据吗？数据实际存在哪里？以什么作为 Key？
> 4. 公交线路比喻中，线路 / 公交车辆 / 乘车点 / 乘客分别对应什么？
> 5. 从横向和纵向两个维度看，`ThreadLocal` 各有什么能力？
> 6. 列举 `ThreadLocal` 的 4 类应用场景，并各举一例。
> 7. 为什么 `Connection` 特别适合用 `ThreadLocal` 管理？
> 8. 用 `ThreadLocal` 传递数据有什么风险？最佳实践是什么？
> 9. 「以空间换时间」在 `ThreadLocal` 场景下指什么？
> 10. per-thread Singleton 适用于什么情况？
> 11. 用 `ThreadLocal` 管理多数据源切换时，`determineCurrentLookupKey()` 该返回什么？配置 `<map>` 时为何要加 `key-type`？
> 12. Strategy 模式的定义是什么？作者强调不应只着眼哪个词？
> 13. 信贷系统还款示例中，多重条件语句实现有哪 3 个问题？
> 14. Spring 中哪些地方使用了 Strategy 模式？jakarta commons logging 中的策略接口是什么？
> 15. 客户端使用 Strategy 模式的两种方式分别是什么？
> 16. 为什么说 Strategy 模式「避免多重条件语句」只是把问题转移给了客户端？如何解决？
> 17. 为什么 `JtaTransactionManager` 推荐使用 JNDI 获取的 DataSource？
> 18. RM 要参与 JTA 分布式事务必须实现哪个接口？XA JDBC 驱动扮演什么角色？
> 19. TransactionalResource 包含哪两部分？`start(xid)` / `end(xid)` / `prepare(xid)` / `commit(xid)` 分别在什么时候被调用？
> 20. 使用 Atomikos 等独立 JTA 实现时，还必须使用 JNDI DataSource 吗？为什么？
> 21. `<tx:jta-transaction-manager/>` 的作用是什么？

---

## 第六部分 Spring Web MVC 框架

> [!tip] 学前提醒（原书明确要求）
> 学习本部分内容之前，希望你已经对 **Servlet 以及 JSP** 有了基本的了解。如果情况并非如此，不妨先放下这部分内容，回头参阅一下 Servlet 以及 JSP 的书籍或相关资料，有了知识储备之后再继续。

> [!abstract] 第六部分主线
> - **第 22 章 迈向 Spring MVC 的旅程**：Servlet 独行天下 → JSP 繁盛一时 → Servlet 与 JSP 联盟（JSP Model 1 / Model 2）→ MVC 与 Web MVC → 请求驱动 vs 事件驱动的 Web 框架 → Front Controller + Page Controller。
> - **第 23 章 Spring MVC 初体验**：鸟瞰 Spring MVC（`DispatcherServlet` / `HandlerMapping` / `Controller` / `ViewResolver` / `View`）；动手开发 simpleFX。
> - **第 24 章 近距离接触 Spring MVC 主要角色**：各主要角色的实现原理与配置细节。
> - **第 25 章 认识更多 Spring MVC 家族成员**：`HandlerInterceptor`、`HandlerExceptionResolver`、文件上传、国际化等。
> - **第 26 章 基于注解的 Controller**：Spring 2.5 的 `@Controller` / `@RequestMapping`。
> - **第 27 章 Spring MVC 之扩展篇**。

### 第 22 章 迈向 Spring MVC 的旅程（p430）

> [!tip] 本章内容
> - Servlet 独行天下的时代
> - 繁盛一时的 JSP 时代
> - Servlet 与 JSP 的联盟
> - 数英雄人物，还看今朝
>
> 「**子曰：温故而知新**」——回顾整个 Java 平台上的 Web 开发历程，将极大有助于理解当前各个 Web 开发框架存在的背景和先进性，最主要的是有助于**平滑过渡到 Spring MVC 的世界**中去。

#### 22.1 Servlet 独行天下的时代（p430）

> [!note] Servlet 的历史地位
> Servlet 是当年 Java 平台上**第一个用于 Web 开发的技术**。相对于 **CGI（Common Gateway Interface）** 时代来说，Servlet 的提出是一个很大的进步：
> - 它运行于 **Web 容器（Web Container）** 之内，提供了 **Session** 和**对象生命周期管理**等功能；
> - 最主要的，**Servlet 依然是 Java 类**，从中直接访问 Java 平台的各种服务并使用相应的 API 支持是很自然的事情（比如调用业务对象、使用 JDBC 进行数据访问等）。

**Servlet 的强项与它的「原罪」**

- 强项：**无缝衔接业务对象与 Web 层对象之间的调用**，以及**二进制显示内容的输出**等。
- 原罪：在当时开发人员只有 Servlet 这一种技术可以选择的时候（或许是不得不、或许是盲从、或许根本就是图一时的省事儿），**单一的 Servlet 被赋予了过多的使命**。最常见的就是称为「**神奇 Servlet（Magic Servlet）**」的恶习——开发人员会将各种逻辑混杂于一处，包括**流程控制逻辑、视图显示逻辑、业务逻辑、数据访问逻辑**等，这就造成了后期系统的难以维护等一系列问题。

```java
// 代码清单 22-1  模拟神奇 Servlet 的代码示例
public class MockMagicServlet extends javax.servlet.http.HttpServlet implements javax.servlet.Servlet {
    private static final long serialVersionUID = 3122666927067658103L;

    protected void doGet(HttpServletRequest request, HttpServletResponse response)
        throws ServletException, IOException {
        doPost(request, response);
    }

    protected void doPost(HttpServletRequest request, HttpServletResponse response)
        throws ServletException, IOException {
        String parameter1 = request.getParameter("paramName1");
        String parameter2 = request.getParameter("paramName2");
        // ...
        response.setContentType("text/html");
        PrintWriter out = response.getWriter();
        out.println("<HTML>");
        out.println("<HEAD><TITLE>Page Title</TITLE><HEAD>");
        out.println("<BODY>");
        out.println("<table width=\"200\" border=\"1\">");
        out.println("<tr><td>Title1</td><td>Title2</td><td>Title3</td></tr>");
        String SQL = "select * from SomeTable where Column1=? and Column2=?";
        Connection con = getConnection();
        try {
            PreparedStatement ps = con.prepareStatement(SQL);
            ps.setString(1, parameter1);
            ps.setInt(2, Integer.parseInt(parameter2));
            // 其他可能的参数设置……
            ResultSet rs = ps.executeQuery();
            while (rs.next()) {
                out.println("<tr>");
                out.println("<td>" + rs.getString(1) + "</td>");
                out.println("<td>" + rs.getString(2) + "</td>");
                // ...
                out.println("</tr>");
            }
            rs.close();
            ps.close();
        } catch (SQLException e) {
            e.printStackTrace();   // 不要这样做
        }
        closeConnection(con);
        out.println("</table>");
        out.println("<BODY>");
        out.println("<HTML>");
        out.close();
    }
}
```

> [!warning] 问题
> 代码的可读性极差先放一边不说，单就「**数据访问逻辑和业务处理逻辑与对应的视图渲染逻辑相互混杂**」这一点来说，就已让今天的我们觉得该 Servlet 的实现如此不堪入目。**没有将相应的关注点进行明确的分离，直接导致相应的逻辑无法重用，进而造成后期系统难以维护。**

**第一次重构：把数据访问/业务逻辑剥离出去（p431）**

假设已能将这部分逻辑剥离到相应的数据访问对象，并提供了相应的 `MockServletService` 封装一系列的数据访问逻辑（事务管理逻辑等），那么重构后的 `MockMagicServlet` 代码：

```java
// 代码清单 22-2  重构后的 MockMagicServlet 代码片段摘录示例
protected void doPost(HttpServletRequest request, HttpServletResponse response)
    throws ServletException, IOException {
    String parameter1 = request.getParameter("paramName1");
    String parameter2 = request.getParameter("paramName2");
    // ...
    List<InfoBean> infoList = MockServletService.query(parameter1, parameter2);
    response.setContentType("text/html");
    PrintWriter out = response.getWriter();
    out.println("<HTML>");
    out.println("<HEAD><TITLE>Page Title</TITLE><HEAD>");
    out.println("<BODY>");
    out.println("<table width=\"200\" border=\"1\">");
    out.println("<tr><td>Title1</td><td>Title2</td><td>Title3</td></tr>");
    for (InfoBean infoBean : infoList) {
        out.println("<tr>");
        out.println("<td>" + infoBean.getColumn1() + "</td>");
        out.println("<td>" + infoBean.getColumn2() + "</td>");
        // ...
        out.println("</tr>");
    }
    out.println("</table>");
    out.println("<BODY>");
    out.println("<HTML>");
    out.close();
}
```

> [!warning] 依然没有摆脱 `out.println`（p432）
> 「睡噢，清爽多了，不是吗？不过，我们依然没有摆脱那些烦人的 `out.println`。」而对于还处于懵懂状态的 Servlet 开发时代来说，这些 `out.println` **可不只是烦人而已**：
> 1. **「神奇 Servlet」的存在并不意味着一个 Web 应用程序中只存在一个 Servlet 实现。** 实际上，Servlet 时代之初更多是使用「**一个 Servlet 对应处理一个 Web 请求**」的方式。对于简单的 Web 应用，用于生成视图的 `out.println` 语句分散的程度看起来还不算夸张；**可是随着应用规模的扩展，开发和维护这些 `out.println` 的工作量将是何等的恐怖？**
> 2. **页面逻辑膨胀后几乎无法「纵观全局」。** 暂且不谈开发人员大都不熟悉 (X)HTML 等页面标记语言，就算熟知，要在浩瀚的 `out.println` 中寻找要更改的位置，并且保证更改过程中不会造成之前的显示逻辑的破坏，又是谈何容易！**即使是使用 Jakarta ECS（ElementConstructionSet）这样的类库，我想也不会减去多少维护这些 `out.println` 的痛苦。**
> 3. **视图逻辑以 Java 代码的形式写死到 Servlet 中**，所以如果视图逻辑需要变动，就得更改 Servlet 的代码并**重新编译**。开发人员或许会说视图逻辑不归我们管（那是美工和前台开发人员的工作），可是写死到 Java 代码中的视图逻辑，你又能逃脱了干系不成？

> [!note] 结论
> 令人遗憾的是，**仅靠 Servlet 一人之力，我们无法解决视图逻辑与 Servlet 紧密耦合的问题**。好消息是，这个时候有了 **JSP** 前来救驾。

> [!tip] 作者的提醒
> 请稍微关注以上的 Servlet 代码——并不是因为它臻于完美，而是因为**不管这之后的 Web 应用的开发如何演化，都将以该 Servlet 为基础进行**。

#### 22.2 繁盛一时的 JSP 时代（p432）

> [!note] JSP 的使命
> 为了能够将 Servlet 中的视图渲染逻辑以独立的单元抽取出来，我们通常使用「**模板化（templating）**」的方法。**JSP 的提出，成为 Java 平台上开发 Web 应用程序事实上的模板化视图标准。**

```jsp
<!-- 代码清单 22-3  抽取出的视图渲染逻辑模板定义代码示例 -->
<%@ page contentType="text/html" %>
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>
<html>
<head>
<meta content="text/html; charset=utf-8" http-equiv="Content-Type" />
<title>Page Title</title>
</head>
<body>
<table border="1">
    <tr><td>Title1</td><td>Title2</td><td>Title3</td></tr>
    <c:forEach items="${infoList}" var="infoBean">
    <tr>
        <td>${ infoBean.column1 }</td>
        <td>${ infoBean.column2 }</td>
        <td>${ infoBean.column3 }</td>
    </tr>
    </c:forEach>
</table>
</body>
</html>
```

现在由 JSP 专职负责视图的渲染工作，`MockMagicServlet` 得以进一步解脱（p433）：

```java
// 代码清单 22-4  进一步重构后的 MockMagicServlet 实现代码片段摘录示例
protected void doPost(HttpServletRequest request, HttpServletResponse response)
    throws ServletException, IOException {
    String parameter1 = request.getParameter("paramName1");
    String parameter2 = request.getParameter("paramName2");
    // ...
    List<InfoBean> infoList = MockServletService.query(parameter1, parameter2);
    request.setAttribute("infoList", infoList);
    forward(request, response, "view.jsp");
}

protected void forward(HttpServletRequest request, HttpServletResponse response, String viewPath)
    throws ServletException, IOException {
    RequestDispatcher requestDispatcher =
        getServletContext().getRequestDispatcher(viewPath);
    requestDispatcher.forward(request, response);
}
```

> [!warning] 「啊哈，看起来我们离成功仅是一步之遥啦！但是，不好意思，在此之前，我们还需经历一段曲折的日子。」

**JSP 的「不良诱惑」：为什么没能一步到位？（p434）**

如果当初开发人员或「技术布道者」能够**严格地界定 JSP 的基本使命**，我们早就迈入了 Web MVC 的世界。**JSP 与其他模板技术有一个主要的区别：它最终是编译为 Servlet 来运行的，这一层关系使得 JSP 拥有比其他通用模板技术更大的能量。**

| 诱惑表现 | 说明 |
|---|---|
| **① 可直接在 JSP 中编写 Java 代码** | 通过 Scriptlet，只要愿意，**任何的应用程序逻辑几乎都能够融入 JSP 广阔的「胸襟」**。作者回忆自己写的第一个 Web 应用程序：整个应用几乎都是 JSP 文件组成，几乎什么逻辑全部通过 Scriptlet 编写在 JSP 文件中，甚至于数据库连接代码。**那几年无论是技术社区还是技术书籍，倡导的也都是类似理念**——比如介绍 JSP 的书籍，即使不应该放到 JSP 内的逻辑，也全都写入 JSP 的实例中，使得你不上当都难。**如果说我们之前创造了「神奇 Servlet」，那么现在创造的则是「神奇 JSP」** |
| **② 省却了 web.xml 的映射配置** | 使用 Servlet 处理 Web 请求，需要在 `web.xml` 中注册请求 URL 与具体处理 Servlet 之间的映射关系（最初是「一个 Web 请求对应一个 Servlet」），于是 `web.xml` 中就过多地充斥着映射配置信息。**使用 JSP 的话则可以省却这些烦琐，直接通过链接就可以，无需任何配置**——这也助长了「超频」使用 JSP 的「歪风」，直接使用 JSP 替代 Servlet 处理 Web 请求。对于简单的应用或许还理得清楚，一旦应用规模上来，**分散于各个 JSP 文件中的流程控制信息，无异于一张杂乱无章的网**，令人理不清、道不明 |

```xml
<!-- 代码清单 22-5  web.xml 中 Servlet 与请求映射关系配置示例 -->
<!-- Servlet 定义 -->
<servlet>
    <servlet-name>MockMagicServlet</servlet-name>
    <servlet-class>package.name.MockMagicServlet</servlet-class>
</servlet>
<servlet>
    <servlet-name>OtherServlet</servlet-name>
    <servlet-class>package.name.OtherServlet</servlet-class>
</servlet>
<!-- 映射关系定义 -->
<servlet-mapping>
    <servlet-name>MockMagicServlet</servlet-name>
    <url-pattern>/requestPath1</url-pattern>
</servlet-mapping>
<servlet-mapping>
    <servlet-name>OtherServlet</servlet-name>
    <url-pattern>/requestPath2</url-pattern>
</servlet-mapping>
```

```jsp
<!-- 代码清单 22-6  包揽全部职能的 JSP 代码示例 -->
<%@page import="java.sql.DriverManager" %>
<%@page import="java.sql.Connection"%>
<%@page import="java.sql.PreparedStatement"%>
<%@page import="java.sql.ResultSet"%>
<%@page import="java.sql.SQLException"%>
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1">
<title>title here</title>
</head>
<body>
<table>
<tr><td>Title1</td><td>Title2</td><td>Title3</td></tr>
<%
    String parameter1 = request.getParameter("paramName1");
    String parameter2 = request.getParameter("paramName2");
    String SQL = "select * from SomeTable where Column1=? and Column2=?";
    Class.forName("your.driver.class.name");
    Connection con = DriverManager.getConnection("serverAddress");
    try {
        PreparedStatement ps = con.prepareStatement(SQL);
        ps.setString(1, parameter1);
        ps.setInt(2, Integer.parseInt(parameter2));
        // 其他可能的参数设置……
        ResultSet rs = ps.executeQuery();
        while (rs.next()) {
%>
<tr>
    <td><%=rs.getString(1) %></td>
    <td><%=rs.getString(2) %></td>
    <td><%=rs.getString(3) %></td>
</tr>
<%
        }
        rs.close();
        ps.close();
    } catch (SQLException e) {
        e.printStackTrace();   // 不要这样做
    }
    con.close();
%>
</table>
</body>
</html>
```

> [!note] 「神奇 JSP」的诞生与 JSP Model 1（p435）
> 本该行使简单的视图渲染功能的 JSP，现在已经完全替代了 Servlet 而一统天下——我们不需要 `MockMagicServlet` 了，取而代之的是原先设想用于剥离视图渲染逻辑的 JSP，而现在**它自身已经不只是一个视图模板了**。
> **历史是相似的**：当初为了解决「神奇 Servlet」的问题而被迫分离应用的各种关注点，现在 JSP 又以相似的步伐重蹈「神奇 Servlet」的覆辙。不光我们注意到了，**SUN 公司也注意到了，所以这也促使了 JSP Model 1 的诞生**。

> [!info] 建议复习原书图表：第 435 页 - 图 22-1 JSP Model 1 示意图
> 核心结论：在 JSP 独大的世界中**引入 JavaBean**，通过 JavaBean 对相关业务逻辑的封装，我们完成了**初步的关注点分离**。
> **但 JSP Model 1 的提出并没有进一步限定 JSP 的基本职责**——本该一心关注视图渲染逻辑的 JSP，现在依然紧握着本该是 Servlet 强项的 **Web 流程管理功能**不放。**看来，革命尚未成功，我们依然需要努力。**

> [!warning] 原书的两点补充
> - 单独使用 JSP 阶段的 Web 开发还存在许多弊端，可以从 **Rod Johnson 的《Expert One-on-One J2EE Design and Development》** 一书中了解更多详情。
> - JSP Model 1 也有其先进性：**可以用它快速地构建 Web 应用程序的原型**，但是**切记，不要以这种架构用于实际的生产环境**。

#### 22.3 Servlet 与 JSP 的联盟（p436）

> [!note] 回到正确的起点
> 让我们回到 JSP 时代的开始，在那里我们让 **JSP 作为视图模板而存在**——不管它有多大的能耐，**只让它负责视图的渲染工作**。这样对于 JSP 来说，只需要**页面开发人员（表现层 / presentation layer 开发人员）**来负责和管理即可；而已经剥离了视图渲染逻辑的 Servlet 现在只负责**请求处理流程的控制以及与业务层的交互**，这部分工作则由 **Java 开发人员**来负责。

> [!info] 建议复习原书图表：第 436 页 - 图 22-2 JSP Model 2 示意图
> 核心结论：通过结合 Servlet 和 JSP，并且引入封装业务层逻辑的 **JavaBean**，我们得到了 JSP Model 1 的升级版架构，即 **JSP Model 2**。
> 由 Servlet 管理 Web 请求的处理流程、由 JSP 专职视图的渲染，并由 JavaBean 封装业务逻辑并负责与数据层进行交互。**JSP Model 2 的提出可以说是 Java 平台 Web 应用开发过程中一个里程碑**，它促进了 Web 开发领域至今一直沿用的 **MVC 设计模式**的广泛应用。

**MVC 与 Web MVC（p436）**

> [!info] 建议复习原书图表：第 437 页 - 图 22-3 MVC 模式组件关系图
> **最初意义上的 MVC（Model-View-Controller，模型-视图-控制器）** 中各组件的作用：
> - **控制器**：负责接收视图发送的请求并进行处理，它会根据请求条件**通知模型进行应用程序状态的更新**，之后**选择合适的视图**显示给用户。
> - **模型**：通常封装了应用的逻辑以及数据状态。当控制器通知模型进行状态更新的时候，模型封装的相应逻辑将被调用。执行完成后，模型通常会通过**事件机制通知视图**状态更新完毕，从而视图可以显示最新的数据状态。
> - **视图**：面向用户的接口。当用户通过视图发起某种请求的时候，视图将这些请求转发给控制器进行处理。处理流程流经控制器和模型之后，最终视图将接收到模型的状态更新通知，然后视图将结合模型数据，更新自身的显示。

> [!note] MVC → Web MVC 的关键调整（重要考点）
> 最初意义上的 MVC 模式，在**视图与模型间的数据同步工作是采用从模型 Push 到视图的形式**完成的。
> **而对于 Web 应用来说，局限于所用的协议以及使用场景，无法实现从模型 Push 数据到视图这样的功能。** 所以只能对 MVC 中组件的最初作用定义做适当的调整：
> - 由**控制器**与模型进行交互，在原来「通知模型更新应用程序状态」的基础上**还要获取模型更新的结果数据**，然后将更新的模型数据**一并转发给视图**。
> - 也就是说，我们现在**改由控制器从模型中 Pull 数据给视图**——这种意义上的 MVC 称为 **Web MVC**，也就是现在大多数 Web 开发框架所使用的架构模式。

**JSP Model 2 在实践中遇到的问题（p437）**

从 JSP Model 2 架构示意图上可以看到，**Servlet 是作为控制器的角色存在的**，但该架构示意图并没有进一步规定具体应用中到底是只需要一个控制器还是使用多个控制器，这就造成两种情况：

| 方式 | 问题 |
|---|---|
| **① 使用多个 Servlet 作为控制器**（「一个 Servlet 对应一个 Web 请求」） | 需要为每个请求处理流程都定义一个 Servlet，并借助 Web 容器的 URL 映射匹配能力来解决 Web 请求到具体处理 Servlet 的映射。于是需要在 `web.xml` 中为每个 Servlet 都提供定义并添加 URL 映射 —— **随着应用规模的增加，`web.xml` 的体积将愈加庞大**。最主要的，**系统中的所有 Web 请求的处理流程将各自分散管理，没有一种集中管理的方式**，不利于整个系统的开发和维护。所以这种方式逐步淡出了视野，并更多侧重于下面这种方式 |
| **② 使用单一 Servlet 作为集中控制器** | 所有 Web 处理请求全部经由这个单一的 Servlet 控制器来进行。相对于原先的情况，请求的处理现在**有了一个集中管理的位置**，也不用顾虑 `web.xml` 文件内容是否会因 Web 请求流程的增多而膨胀。**但却遇到了新的问题：我们避免了 `web.xml` 文件的膨胀，却将这种膨胀变相地带到了 Servlet 控制器类中** |

方式 ② 的两个新问题：

1. **URL 分析逻辑硬编码**：因为现在所有的 Web 请求都映射到了集中的 Servlet 控制器来处理，所以控制器类需要**自己来根据 Web 请求的 URL 信息进行分析**，以判断处理流程的流向——显然**无法再借助 Web 容器的 URL 映射匹配能力**来完成这个工作了。早期来说，这些逻辑都是**硬编码到 Servlet 控制器中**的。这些逻辑往往不能重用，而且最主要的，一旦写死，要调整 URL 映射的处理就得修改 Servlet 控制器的代码**并重新编译**，**灵活性和可扩展性根本无从谈起**。
2. **流程分支与处理逻辑硬编码**：分析完 URL 映射关系之后，Servlet 控制器就可以根据结果来选择执行哪些处理流程，硬编码的问题再次出现了。那个时候的控制器 Servlet 类，大都是**将处理流程和处理逻辑硬编码到自身**——无论是流程分支的调整，还是具体每个分支的处理逻辑的调整，都不可避免地要对 Servlet 控制器的实现代码进行一番「或大或小」的手术。当然，下一个应用开始之后，这些处理流程的转发逻辑以及其他通用逻辑，就**无法复用**到下一个应用程序中了。

> [!note] 结论
> 不过，情况并没有所看到的那么坏——**引入合适的设计模式，可以避免早期单一 Servlet 控制器所面临的问题**，所以这种方式依然是我们比较倾向使用的控制器实践方式。
> **制约 JSP Model 2 发展的，就是将流程控制等通用相关逻辑进行硬编码的实践方式**，这直接导致了 JSP Model 2 架构的**不可重用性**。每次启动新的 Web 应用程序的开发工作，通常又得从头编写 Servlet 控制器的 URL 分析以及流程控制等 Web 层通用逻辑。
> → 这促使我们寻找途径，**去除架构中控制逻辑的硬编码，并尽可能地重用 Web 应用程序开发过程中的一些通用逻辑**。而在 JSP Model 2 架构基础上发展起来的**各种 Web MVC 应用框架**，恰好顺应了历史的需求。

#### 22.4 数英雄人物，还看今朝（p438）

> [!note] Web 框架存在的意义
> 它们为 Web 应用程序的开发提供了**一定的可复用的基础设施**，这样开发人员只需要关注特定于每个应用的逻辑开发工作，而不需要每次都重复那些可以统一处理的通用逻辑。

**当前 Web 开发框架的两种类型**

| 类型 | 别名 | 思想 | 代表 |
|---|---|---|---|
| **请求驱动的 Web 框架**（request-driven / request-response framework） | — | 顾名思义，这种框架是基于 **Servlet 的请求/响应（request/response）处理模型**构建的。这类开发框架大都以 **Web MVC 模式**为指导，在 **JSP Model 2 架构基础上「进化」而来** | 几乎是整个 Java 平台 Web 开发框架事实标准的 **Struts**、优雅轻便的 **WebWork**，以及 **Spring MVC** |
| **事件驱动的 Web 开发框架**（event-driven web framework） | **基于组件的 Web 开发框架**（component-based framework）更好理解一些 | 采用与 **Swing** 等 GUI 开发框架类似的思想，**将视图组件化**，由视图中的相应组件触发事件，进而驱动整个处理流程 | 最初的 **Tapestry**（http://tapestry.apache.org/）以及现在的 **JSF（Java Server Faces）** |

> [!note] Spring MVC 属于**请求驱动的 Web 框架**，所以本书要对这种类型的框架给予更多的笔墨。

**请求驱动框架如何解决 JSP Model 2 的问题？（p439）**

> [!info] 建议复习原书图表：第 439 页 - 图 22-4 引入 Front Controller 模式后的控制器实现结构
> 核心结论：这些框架通常会结合 **Front Controller** 以及 **Page Controller** 模式（参照 Martin Fowler 的《Patterns of Enterprise Application Architecture》一书），对单一 Servlet 控制器做进一步的改进，对原先过于耦合的各种控制器逻辑进行逐步的分离。
> 具体来说：**由原来的单一 Servlet 作为整个应用程序的 Front Controller**。该 Servlet 接收到具体的 Web 处理请求之后，会**参照预先可配置的映射信息**，将待处理的 Web 处理请求**转发给次一级的控制器（sub-controller）**来处理。
> - 控制器 Servlet 接收到 Web 处理请求之后，会对 Web 请求的 **URL 信息进行分析**，然后根据分析结果，并**参照外部可配置的流程规则**，将当前 Web 请求转发给次一级的控制器类进行处理。
> - 现在，作为 Front Controller 的 Servlet 和次级控制器类**共同组成**了整个应用程序的控制器。原先单一的控制器 Servlet 通过**将流程控制信息外部化**，并**分离具体的 Web 请求处理逻辑给次级控制器类**进行处理的方式，**瘦身为灵活而可复用的担当 Front Controller 的 Servlet**。
> - 有了这样的关注点分离之后，我们就**极大地提高了整个 Web 应用中控制器逻辑的可复用性**。

> [!tip] 对照 Struts 理解（p440）
> - **`ActionServlet`** 是整个框架的 **Front Controller**，负责分发具体的 Web 请求；
> - **`Action`** 是**次级控制器**，`ActionServlet` 分发的具体 Web 请求将由被选中的 `Action` 来处理；
> - 为了避免控制流程的硬编码，`ActionServlet` 将从 **`struts-config.xml`** 中读取请求的 URL 与具体的 `Action` 之间的映射关系，进而正确地转发 Web 请求给相应的 `Action` 进行处理。
>
> 当然，各个 Web 框架中实现相应角色的具体实现类或许不同，但所要达到的目的是一样的。而且，有些框架还在以上实现结构的基础上，进一步细化了框架中可能复用的逻辑。

> [!note] 作者对 Spring MVC 的评价
> **Spring MVC 可以说是集之前各个 Web 框架的优点于一身，并且还有进一步的发展。** 虽然最初考虑到 Struts 的市场地位，我并不看好 Spring MVC，但是在深入了解它之后，我改变了最初的想法。相信当你更多地了解 Spring MVC 之后，也会深深地迷恋于此。

#### 22.5 小结（p440）

本章主要回顾了 Java 平台上以往的 Web 开发历程：从 **Servlet 出现之初独当一面**的时候开始，进而经历了 **JSP 繁盛一时**的时代，然后就是 **Servlet 和 JSP 结盟**，最终演化到现在 **Web 开发框架盛行**的年代。

> [!question] 第 22 章 自测题
> 1. 什么是「神奇 Servlet」？它混杂了哪几类逻辑？
> 2. 第一次重构（剥离 Service）之后，遗留的核心问题是什么？
> 3. `out.println` 输出视图有哪 3 个方面的问题？
> 4. JSP 与其他模板技术的主要区别是什么？这带来了什么「不良诱惑」？
> 5. 什么是「神奇 JSP」？它为何会诞生？
> 6. JSP Model 1 解决了什么问题？还有什么遗留问题？
> 7. JSP Model 2 由哪三者构成？为什么说它是里程碑？
> 8. 最初意义上的 MVC 中，模型与视图之间如何同步？为什么 Web 应用做不到？
> 9. Web MVC 与经典 MVC 的关键区别是什么（Push vs Pull）？
> 10. JSP Model 2 中「多 Servlet 控制器」与「单一 Servlet 控制器」各自的问题是什么？
> 11. Web 开发框架的两大类型是什么？各举 2 个代表。
> 12. Front Controller + Page Controller 如何解决硬编码问题？
> 13. Struts 中 `ActionServlet` / `Action` / `struts-config.xml` 分别对应 Front Controller 模式中的什么角色？

---

### 第 23 章 Spring MVC 初体验（p441）

> [!tip] 为什么要选择 Spring MVC（作者的三点理由）
> 作者不想标榜 Spring MVC 比其他的 Web 框架有多好。如果你之前使用 Struts 开发，并且有足够的实践经验和过硬的技能，并且 Struts 也能够满足你的需要，那么这种情况下换另一种新的开发框架或许不是一个好主意。**但如果你是第一次选择 Web 开发框架**，考虑到以下几点，Spring MVC 还是可以进入重点考虑之列：
> 1. **关注点的合理而完全的分离 + 明确的角色建模**。在框架的控制器的实现方面，Spring MVC 对请求处理期间涉及的各种关注点进行了合理而完全的分离，并且明确设置了相应的角色用于建模并处理整个生命周期中的各个关注点，包括：设置 **`HandlerMapping`** 用于处理 Web 请求与具体请求处理控制器之间的映射匹配；设置 **`LocaleResolver`** 用于国际化处理；设置 **`ViewResolver`** 用于灵活的视图选择等。**而这些角色所处理的关注点，在此前的大部分 Web 开发框架中都没有明确划分，或者只是部分分离出来，而现在它们都是可扩展、可替换的。**
> 2. **逻辑命名视图策略（logical named view）**。从表现（presentation）层面来看，Spring 运用逻辑命名视图策略，通过引入 **`ViewResolver`** 和 **`View`**，清晰地分离了**视图类型的选择和渲染（Render）** 与**具体控制器**之间的耦合，使得各种视图技术可以很容易地集成到 Spring MVC 框架中。不管是使用 JSP/JSTL 作为视图技术，还是使用 Velocity/FreeMarker，甚至 PDF/Excel 等二进制格式的视图形式，要启用它们，现在只是简单的配置工作而已。
> 3. **与 Spring 中间层的天然集成**。Spring MVC 独有的特色得益于它「出身名门」——它可以很容易并且很自然地得到自家「兄弟」的支持，从 **IoC容器** 提供的依赖注入支持，到 Spring **AOP** 的支持，以及数据访问层、**事务管理** 层的支持等。**Spring 提供的良好的中间层支持，是之前许多 Web 开发框架都缺少的东西**，而这个是 Spring MVC 与生俱来的。所以即使在使用其他的 Web 开发框架，我们也应该寻求集成 Spring 框架在应用中间层的支持。

#### 23.1 鸟瞰 Spring MVC（p442）

> [!note] 总体思路
> Spring MVC 框架的处理控制器的实现策略，与其他的请求驱动的 Web 框架在总体思路上是相似的——通过引入 **Front Controller** 和 **Page Controller** 的概念来分离流程控制逻辑与具体的 Web 请求处理逻辑。
> - **`org.springframework.web.servlet.DispatcherServlet`** 就是 Spring MVC 框架中的 **Front Controller**，它负责接收并处理**所有的** Web 请求，只不过针对具体的处理逻辑，它会委派给它的下一级控制器去实现。
> - **`org.springframework.web.servlet.mvc.Controller`** 则对应 **Page Controller** 的角色定义。

> [!info] 建议复习原书图表：第 442 页 - 图 23-1 Spring MVC 中的 Front Controller 和 Page Controller
> 核心结论：`DispatcherServlet`（Front Controller）→ 委派 → `Controller`（Page Controller）。
> ⚠️ 术语约定：为了简化并且避免 MVC 模式中的 C 与 Spring 提供的 `org.springframework.web.servlet.mvc.Controller` 相互混淆，本书将后者**简称为 Spring Controller**。

**先回顾一个普通控制器 Servlet 会做哪些工作（p442）**

以 JSP Model 2 架构中提到的 `MockMagicServlet` 为例，它在处理 Web 请求的过程中所做的工作可简单归纳为三点：

1. **获取请求信息**（请求路径、各种参数值等）：
   ```java
   String parameter1 = request.getParameter("paramName1");
   String parameter2 = request.getParameter("paramName2");
   // ...
   ```
2. **根据请求信息，调用具体的服务对象处理具体的 Web 请求**：
   ```java
   List<InfoBean> infoList = MockServletService.query(parameter1, parameter2);
   ```
3. **处理完成后，将要在视图中显示的模型数据通过 request 进行传递，最后通过 `RequestDispatcher` 选择具体的 JSP 视图并显示**：
   ```java
   request.setAttribute("infoList", infoList);
   forward(request, response, "view.jsp");
   ```

> [!note] 关键洞察
> 有了以上 `MockMagicServlet` 处理流程的剖析作为基础，现在再来看 `DispatcherServlet` 在整个 Web 请求处理过程中所做的事情，就会发现：**`DispatcherServlet` 在实现上并没有太多不同或者说改变，唯一的差异或者改变是，`DispatcherServlet` 将各项工作细化并分离给了较为独立的角色来完成。**

**`DispatcherServlet` 的处理流程（三大角色）**

**1. `HandlerMapping` 先生（Web 请求的处理协调人）（p443）**

既然 `DispatcherServlet` 是整个框架的 Front Controller，当将它注册到 `web.xml` 时，就注定了它要**服务于规定的一组 Web 请求**（而不是单独的一个 Web 请求）的命运。

```xml
<!-- 代码清单 23-1  DispatcherServlet 在 web.xml 中的配置代码示例 -->
<servlet>
    <servlet-name>dispatcher</servlet-name>
    <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
    <load-on-startup>2</load-on-startup>
</servlet>
<servlet-mapping>
    <servlet-name>dispatcher</servlet-name>
    <url-pattern>*.do</url-pattern>
</servlet-mapping>
```

> [!note] 问题
> 不能够像「一个 Web 请求对应一个 Servlet」那样获取 Web 容器对 URL 映射匹配的支持，`DispatcherServlet` 现在**只好自己来处理具体的 Web 请求和具体的处理类之间的映射关系匹配**了。

**对于映射匹配来说，具体的处理方式或者说策略可能多种多样**，完全可能随着应用程序，甚至每个具体的 Web 请求的不同而发生变化：

| 策略 | 示例 |
|---|---|
| **「掐头去尾」** | 将 Web 请求的 URL 路径**去除前面的上下文路径（context path）和最后的扩展名**，取最终剩下的路径信息作为匹配结果。`http://www.noSuchName.com/yourapp/resource.html` → 最终以 **`resource`** 作为匹配结果 |
| **以某个参数的值作为匹配标准** | 当发现请求的路径中存在 `controller` 这个参数的话，其值就会被作为匹配结果用来调用具体的处理类。`http://www.noSuchName.com/yourapp/resource.html?controller=yourController` → 匹配结果就是 **`yourController`** |
| **以 cookie 或 session 中的某些信息作为匹配标准** | 比如针对某个客户的 Web 请求，全部转发给一个处理类进行处理 |
| **惯例/约定优于配置** | 甚至于，结合 Ruby On Rails 的理念，我们在开发中规定一些惯例或者说约定，然后以这些惯例或约定来解析 Web 请求的 URL 路径信息，以获取具体的处理类匹配 |

> [!note] 结论
> 可见，**要将映射匹配的逻辑写死到 `DispatcherServlet`，是无法有效扩展的**，而且匹配的方式也可能随着需求而变化。所以，Spring MVC 为了能够灵活地处理映射的匹配，引入了 **`org.springframework.web.servlet.HandlerMapping`** 来**专门管理 Web 请求到具体的处理类之间的映射关系**。
> 在 Web 请求到达 `DispatcherServlet` 之后，Dispatcher 将寻求具体的 `HandlerMapping` 实例，以获取对应当前 Web 请求的具体处理类，即 `org.springframework.web.servlet.Controller`。

> [!warning] 原书声明
> 该处理流程的描述主要是为了便于读者理解，**并不十分确切**，`DispatcherServlet` 实际的处理流程要关注更多的细节；但在此基础上稍后将扩展它，以便读者可以循序渐进地全面掌握 Spring MVC 框架。

**2. `org.springframework.web.servlet.Controller`（Web 请求的具体处理者）（p444）**

- 它是对应 `DispatcherServlet` 的**次级控制器**，本身实现了对应某个具体 Web 请求的处理逻辑。
- 在所使用的 `HandlerMapping` 查找到当前 Web 请求对应哪个 `Controller` 的具体实例之后，`DispatcherServlet` 即可获得 `HandlerMapping` 所返回的结果，并调用 `Controller` 的处理方法来处理当前的 Web 请求。
- `Controller` 的处理方法执行完毕之后，将返回一个 **`org.springframework.web.servlet.ModelAndView`** 实例。

> [!note] `ModelAndView` 包含两部分信息
> 1. **视图的逻辑名称**（或者具体的视图实例）。`DispatcherServlet` 将根据该视图的逻辑名称，来决定为用户显示哪个视图。
> 2. **模型数据**。视图渲染过程中需要将这些模型数据并入视图的显示中。
>
> 有了 `ModelAndView` 所包含的视图与模型二者的信息之后，`DispatcherServlet` 就可着手视图的渲染工作了。

**3. `ViewResolver` 和 `View`（视图独立战争的领导者）（p444）**

> [!question] 为什么不可以直接 `forward` 到 JSP？
> 按照 `MockMagicServlet` 的处理流程，我们已经走到了最后一步，即选择并转到最终的 JSP 视图文件：
> ```java
> request.setAttribute("infoList", infoList);
> forward(request, response, "view.jsp");
> ```
> **但是，对于一个 Web 框架来说，我们是不可以这么简单处理的。为什么呢？**
> 不要忘了，现在可用的视图技术可不只 JSP 一家——**Velocity、FreeMarker 等通用的模板引擎**都可以帮助我们构建相应的视图，而它们**是不依赖于 request 对象来传递模型数据的**，甚至我们也不只依赖 JSP 专用的 `RequestDispatcher` 来输出最终的视图。否则，我们也没有必要通过 `ModelAndView` 来返回视图以及模型数据了，**直接在 Controller 内部完成视图的渲染工作就可以了，不是吗？**
> 鉴于此，Spring 提出了一套基于 **`ViewResolver`** 和 **`View`** 接口的 **Web 视图处理抽象层**，以屏蔽 Web 框架在使用不同的 Web 视图技术时候的差异性。

**Spring MVC 如何以统一的方式将模型数据纳入不同的视图形式？**

> [!note] 底层基础（`HttpServletResponse` 的两种输出能力）
> 撇开 JSP 使用的 `RequestDispatcher` 不谈，**Servlet 自身就提供了两种最基本的视图输出方式**。我要向客户端输出的视图类型，可以分为**文本**和**二进制**两种方式：
> - JSP/JSTL、Velocity/Freemarker 等最终的输出结果都是以 **(X)HTML 等标记文本**形式表现的；
> - **PDF/Excel 之类则属于二进制内容**行列。
>
> 对于这两种形式的视图内容的输出，**Servlet 自身公开给我们的 `HttpServletResponse` 已经足够可以应付了**。

```java
// 代码清单 23-2  通过 HttpServletResponse 输出视图数据的代码示例
// 使用 Servlet 输出标记文本视图
String markupText = ...;
PrintWriter writer = response.getWriter();
writer.write(markupText);
writer.close();

// 使用 Servlet 输出二进制格式视图
byte[] binaryContext = ...;
ServletOutputStream out = response.getOutputStream();
out.write(binaryContext);
out.flush();
out.close();
```

> [!note] 统一的四步伪代码
> 在 `HttpServletResponse` 可以同时支持文本形式和二进制形式的视图输出的前提下，只要在最终将视图数据通过 `HttpServletResponse` 输出之前，借助于**不同的视图技术 API** 并结合**模型数据**和**相应的模板文件**，就能生成最终的视图结果：
> ```text
> 1. 获取模型（Model）数据；
> 2. 获取视图模板文件（比如 .vm、.ftl 等）；
> 3. 结合视图模板和模型数据，使用相应的视图技术 API 生成最终视图结果；
> 4. 将视图结果通过 HttpServletResponse 输出到客户端；
> 5. 完成！
> ```
> 这样，不管最终生成的视图内容如何，我们都可以**以几乎相同的方式输出它们**。

> [!warning] 唯一的问题
> 我们**不可以将每个视图的生成代码都纳入 `DispatcherServlet` 的职权范围**——毕竟，每种视图技术的生成代码是不同的，而且所使用的视图技术也可能随着具体环境而变化。
> **→ Spring MVC 通过引入 `org.springframework.web.servlet.View` 接口定义，来统一地抽象视图的生成策略。**

> [!info] 建议复习原书图表：第 445 页 - 图 23-2 视图抽象策略示意图
> 核心结论：之后 `DispatcherServlet` 只需要根据 Spring Controller 处理完毕后通过 `ModelAndView` 返回的**逻辑视图名称**查找到具体的 `View` 实现，然后**委派该具体 `View` 实现类**来根据模型数据，输出具体的视图内容即可。
> - 现在，**视图模板与模型数据的合并逻辑，以及合并后的视图结果的输出逻辑，全部封装到了相应的 `View` 实现类中**。
> - `DispatcherServlet` 只需要根据 `ModelAndView` 返回的信息，选择具体的 `View` 实现类做最终的具体工作即可。
> - 不过，与 `HandlerMapping` 帮助 `DispatcherServlet` 查找具体的 Spring Controller 以处理 Web 请求类似，`DispatcherServlet` 现在需要依赖于某一个 **`org.springframework.web.servlet.ViewResolver`** 来帮它处理**逻辑视图名与具体的 `View` 实例之间的映射对应关系**。
> - `ViewResolver` 将根据 `ModelAndView` 中的逻辑视图名查找相应的 `View` 实现类，然后将查找的结果返回 `DispatcherServlet`。`DispatcherServlet` 最终会将 `ModelAndView` 中的模型数据交给返回的 `View` 来处理最终的视图渲染工作。

> [!info] 建议复习原书图表：第 446 页 - 图 23-3 Spring MVC 中各角色交互图（Sequence 图）
> 核心结论：完整交互链路 `DispatcherServlet` → `HandlerMapping` → `Controller` → `ViewResolver` → `View`。至此，整个 `DispatcherServlet` 的处理流程即告结束。

#### 23.2 实践出真知（p446）

> [!tip] 示例应用：simpleFX
> 一个外汇交易系统与其他的软件系统在本质上没有任何差别，为了能够便于一些数据的管理，我们也需要一个**用于后台管理的应用程序**。既然是讲解 Spring MVC，我们打算以 **Web 应用程序的形式**来开发后台管理功能，这个用于后台管理的 Web 应用程序暂且称其为 **simpleFX**（因为不打算完全实现它所有的功能，只要能够通过几个功能的开发阐明 Spring MVC 的相应特点即可）。

> [!info] 建议复习原书图表：第 446 页 - 图 23-4 后台管理程序显示布局示意图
> 核心结论：左边的各个 **FunctionSet** 表示相应的管理功能集合，通过点击这些 FunctionSet 的链接来触发相应的管理请求；剩下的部分为主画面显示。
>
> 本次要开发的是一个简单的**显示外汇交易当天评价汇率**请求处理流程。点击相应的链接之后，可以获取当天评价汇率的显示信息：
>
> | Currency Pair | RATE |
> |---|---|
> | USD/JPY | 121.53 |
> | EUR/USD | 1.8950 |
>
> ⚠️ 术语背景（原书脚注）：外汇交易市场分为两类，一个是**银行间市场**，一个是**客户市场**。客户市场会以银行间市场每天 9 点 55 分发布的银行间汇率作为 **TTM（中间值）**，然后在 TTM 汇率的基础上发送相应的交易汇率给客户进行交易。外汇系统中通常都会保存每一天的 TTM 汇率；这里为了简化流程、避免参数的传递，只检索当天的 TTM 汇率。

#### 23.2.1 Spring MVC 应用的物理结构（p447）

一个基于 Spring MVC 框架的 Web 应用，**依然是一个遵循 Servlet 规范的 Web 应用程序**，自然也就拥有一个遵循 Servlet 规范的 Web 应用程序应有的**目录结构和相应的部署描述符（Deployment Descriptor）文件**。只不过在此基础上，基于 Spring MVC 框架的 Web 应用会**再增加两个（或者多个）配置文件**。

> [!info] 建议复习原书图表：第 447 页 - 图 23-6 Spring MVC 配置结构示意图
> 核心结论：以 `web.xml` 作为出发点（它是所有基于 Servlet 规范的 Web 应用程序都有的东西），图右边是 `web.xml` 的具体内容。当然在这个部署描述符文件中还可以根据需要添加其他元素，比如可能需要进行字符编码的转换（会增加一个 Filter 的定义），或者添加 welcome 文件列表以及异常处理页面相关内容等。不过为了避免混淆视听，这里仅挑了与 Spring MVC 有关的元素进行重点阐述。

**1. `ContextLoaderListener` 与 `/WEB-INF/applicationContext.xml`（p448）**

从 `web.xml` 开始，我们首先通过 `<listener>` 元素增加了一个 `ServletContextListener` 的定义，即 **`org.springframework.web.context.ContextLoaderListener`**。

> [!note] `ContextLoaderListener` 的职责
> 它**将为整个的 Web 应用程序加载顶层的 `WebApplicationContext`（ROOT WebApplicationContext）**。该顶层 `WebApplicationContext` 主要用于提供应用所使用的**中间层服务**——所使用的数据源（`DataSource`）定义、数据访问对象（DAO）定义、服务对象（Services）定义等，都在这个 `WebApplicationContext` 中注册。
> **你完全可以将其比作独立运行的应用程序中我们所使用的 `ClassPathXmlApplicationContext` 或者 `FileSystemXmlApplicationContext`**，只不过 `WebApplicationContext` **专门用于 Web 环境下**——在这种容器中，我们可以使用在讲解 Spring 的 **IoC容器** 部分提到的**自定义 scope** 来注册相应的 bean 定义，包括 **`request`、`session`** 等。

- `ContextLoaderListener` 加载的 `WebApplicationContext` 的**默认配置文件路径为 `/WEB-INF/applicationContext.xml`**。
- 该文件符合通用的 Spring IoC 容器配置文件格式。
- **实际开发中**，不管是出于团队并行开发效率的考虑，还是出于便于管理的因素考虑，**很少会使用默认的单一的 `/WEB-INF/applicationContext.xml` 来管理整个 Web 应用程序的所有中间层服务对象**。我们要么会按照应用程序的层次进行配置文件的分割，要么会按照系统功能模块进行配置文件的分割。
- 当存在多个分割后的配置文件的时候，`ContextLoaderListener` 的默认加载行为将成为我们的制约。这时可以通过在 `web.xml` 中**指定名称为 `contextConfigLocation` 的配置参数**来打破默认行为的制约：

```xml
<!-- 代码清单 23-3  contextConfigLocation 配置参数使用代码示例 -->
<context-param>
    <param-name>contextConfigLocation</param-name>
    <param-value>/WEB-INF/applicationContext.xml /WEB-INF/applicationContext-module1.xml</param-value>
</context-param>
<listener>
    <listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
</listener>
```

> [!note] 补充
> - 我们可以在 `<param-value>` 中通过**逗号或者空格**来分割多个配置文件路径，甚至使用 **ANT 类型的路径表达式**。更多信息可以参阅 `org.springframework.web.context.ContextLoader` 类的 Javadoc 文档，因为 **`ContextLoaderListener` 最终委派该类进行 `WebApplicationContext` 的加载**。
> - **如果你不得不继续使用 Servlet 2.2 的 Web 容器，或者那些并不支持 `ServletContextListener` 特性的 Servlet 2.3 容器，那么不得不放弃 `ContextLoaderListener`，转而使用 `org.springframework.web.context.ContextLoaderServlet`。**

> [!note] 顶层 WAC 绑定到 `ServletContext`（p449）
> `ContextLoaderListener` 或者 `ContextLoaderServlet` 加载相应路径下的容器配置文件，并在构建完成相应的顶层 `WebApplicationContext` 后，**将该顶层 `WebApplicationContext` 绑定到 `ServletContext`**。如果想获取绑定到 `ServletContext` 的 `WebApplicationContext`，我们可以使用 **`org.springframework.web.context.support.WebApplicationContextUtils`**——这样就**不需要知道**顶层 `WebApplicationContext` 绑定到 `ServletContext` 的时候使用的 Key 是什么：

```java
WebApplicationContext wac =
    WebApplicationContextUtils.getWebApplicationContext(getServletContext());
// 或者
WebApplicationContext wac =
    WebApplicationContextUtils.getRequiredWebApplicationContext(getServletContext());
wac.getBean("serviceBeanName");
```

> [!tip] 这段说明的重大意义
> 绑定到 `ServletContext` 的顶层 `WebApplicationContext` **并非只能在基于 Spring MVC 的 Web 应用程序中使用**。通过 `ContextLoaderListener` / `ContextLoaderServlet` 将其绑定到 `ServletContext`，**任何类型的 Web 应用程序**（当然指的是基于 Java 平台技术的），只要能够获取 `ServletContext` 的引用，就能获取并使用该 `WebApplicationContext`。
> 换句话说：**即使当前使用的 Web 开发框架没有类似于 Spring 提供的基于 IoC 容器的中间层业务对象管理支持，通过在 `web.xml` 中注册 `ContextLoaderListener` 或者 `ContextLoaderServlet`，也可以获取这种支持。所谓的集成 Spring 与第三方 Web 应用框架，最多只是在此基础上做进一步的扩展。**

**2. `DispatcherServlet` 与 `XXX-servlet.xml`（p449）**

对于 `web.xml` 中 `org.springframework.web.servlet.DispatcherServlet` 的注册，表面看起来并无太多玄机，与注册其他 Servlet 并无二致，**但事实并非如此**。

> [!note] 与 Struts 的对照
> 我们说过，`DispatcherServlet` 是基于 Spring MVC 框架 Web 应用程序的 **Front Controller**，它将负责几乎所有对应当前 Web 应用程序的 Web 请求的处理。
> 如果我们之前使用过 Struts 框架的话，那么可以将 `DispatcherServlet` 比作 Struts 框架中的 **`ActionServlet`**，实际上二者所完成的工作，性质上应该是一致的：
> - Struts 中的 `ActionServlet` 会从外部的 **`struts-config.xml`** 配置文件中读取 Web 处理过程中所需要的各种数据，包括 form bean 定义、action 以及 action mapping 等；
> - 与之类似，**`DispatcherServlet` 也使用了一个外部化的配置文件**，用来配置 Spring MVC 框架在处理 Web 请求过程中所涉及的各个组件，包括 **`HandlerMapping` 定义、`Controller` 定义、`ViewResolver` 定义等**。

> [!note] 配置文件命名规则（重要）
> 该外部化的配置文件存在的默认路径也是 `/WEB-INF/`，**名称需要参照 `web.xml` 中定义的 `DispatcherServlet` 的 `<servlet-name>` 来决定**：
> - 如果定义的 `DispatcherServlet` 对应的 `<servlet-name>` 为 `controller`，那么默认配置文件即对应 **`/WEB-INF/controller-servlet.xml`**；
> - 如果定义 `DispatcherServlet` 的 `<servlet-name>` 为 `simplefx`，那么它的配置文件名称就应该为 **`simplefx-servlet.xml`**；
> - 以此类推。即：**`DispatcherServlet` 对应的默认配置文件名称，将在 `<servlet-name>` 的值的基础上后缀 `-servlet.xml`**。

`<servlet-name>-servlet.xml` 与 `/WEB-INF/applicationContext.xml` 相同，**也符合 Spring IoC 容器配置文件格式**。只不过相对于 `/WEB-INF/applicationContext.xml` 来说，它有自己的职责——**主要负责配置基于 Spring MVC 框架的 Web 应用程序所使用的各种 Web 层组件**。

```xml
<!-- 代码清单 23-4  <servlet-name>-servlet.xml 配置代码示例 -->
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:p="http://www.springframework.org/schema/p"
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans-2.5.xsd
           http://www.springframework.org/schema/context
           http://www.springframework.org/schema/context/spring-context-2.5.xsd">
    <!-- ... -->

    <bean id="handlerMapping"
          class="org.springframework.web.servlet.handler.BeanNameUrlHandlerMapping">
    </bean>

    <bean id="viewResolver"
          class="org.springframework.web.servlet.view.InternalResourceViewResolver">
        <property name="prefix" value="/WEB-INF/jsp/"/>
        <property name="suffix" value=".jsp"/>
    </bean>

    <bean name="/infoList.do" class="...InfoListController">
    </bean>
</beans>
```

> [!note] 父子容器关系（核心考点）
> `DispatcherServlet` 启动之后将加载 `<servlet-name>-servlet.xml` 配置文件，并构建相应的 `WebApplicationContext`。**该 `WebApplicationContext` 将以 `ContextLoaderListener` 所加载的顶层 `WebApplicationContext`（ROOT WebApplicationContext）作为父容器（Parent ApplicationContext）**。
> 这样，如果需要，`<servlet-name>-servlet.xml` 中注册的各种**面向 Web 层的组件，也可以注入来自顶层 `WebApplicationContext` 的依赖**了。

> [!info] 建议复习原书图表：第 451 页 - 图 23-7 顶层（ROOT）的 WAC 和特定于 DispatcherServlet 的 WAC 之间的逻辑依赖关系
> 核心结论：ROOT `WebApplicationContext`（中间层：DataSource / DAO / Service）← 父 → 特定于 `DispatcherServlet` 的 `WebApplicationContext`（Web 层：HandlerMapping / Controller / ViewResolver）。请求/响应由 `DispatcherServlet` 处理。

**分割 `<servlet-name>-servlet.xml`**

即使 Web 层通常很薄，但随着 Web 应用程序的开发进程，单一的 `<servlet-name>-servlet.xml` 文件**有可能成为团队并行开发的瓶颈**，或者其身材也可能会越加臃肿。出于这些因素考虑，我们需要寻求分割单一文件的解决方法——**`DispatcherServlet` 的 `contextConfigLocation` 初始化参数**就是为此而生的：

```xml
<!-- 代码清单 23-5  DispatcherServlet 的 contextConfigLocation 初始化参数配置代码示例 -->
<servlet>
    <servlet-name>controller</servlet-name>
    <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
    <init-param>
        <param-name>contextConfigLocation</param-name>
        <param-value>/WEB-INF/controller-servlet.xml, /WEB-INF/module1-servlet.xml, ...</param-value>
    </init-param>
    <load-on-startup>2</load-on-startup>
</servlet>
<servlet-mapping>
    <servlet-name>controller</servlet-name>
    <url-pattern>*.do</url-pattern>
</servlet-mapping>
```

> [!note] 我们可以指定多个配置文件，用**逗号或空格**来分隔。更多定制 `DispatcherServlet` 的信息，可以参照 Spring 参考文档或者相应类的 Javadoc。

#### 23.2.2 按部就班地开始工作（p451）

> [!info] 建议复习原书图表：第 452 页 - 图 23-8 当日评价汇率 Web 处理流程演示
> 核心结论：从浏览器中点击后台管理画面的相应链接之后，Web 请求将被发送到 `DispatcherServlet` 进行处理；`DispatcherServlet` 将寻求相应的 `HandlerMapping` 对 Web 请求进行分析，然后调用匹配结果对应的 `Controller` 实现（当前场景即我们要实现的 **`TTMRateListController`**）。`TTMRateListController` 处理完毕将**视图名称 `ttmRateList` 和模型数据**一同返回，然后 `DispatcherServlet` 则借助于相应的 `ViewResolver`，根据返回的视图名选择相应的视图（`RateList.jsp`）并显示。

**步骤概况**

**（1）配置基础装备（p452）**

每个符合 Java EE 规范的 Web 应用程序都需要符合相应的目录结构。工作之初我们需要构建 Web 应用的基础结构——现在的 IDE 通常都有良好的 Web 开发支持（使用 Eclipse IDE 的话，添加 **WTP（Web Tools Platform）** 或者 **MyEclipse** 插件的支持即可），剩下的只是按照 Wizard 的说明构建一个 Web 应用的工程就行了。这里要建立的是 **simpleFX 工程**。工程建立之后，还有两件事情要做：

**a) 配置 `web.xml`** —— 需要将 `org.springframework.web.servlet.DispatcherServlet` 和 `org.springframework.web.context.ContextLoaderListener` 通过 `<servlet>` 和 `<listener>` 元素添加到 `web.xml` 部署描述符文件中。另外出于其他目的考虑，还可以添加相应的 Filter 以及 `ServletContextListener` 以处理**字符编码**和 **Log4j 初始化**等配置内容，这些完全根据当前应用程序的需求情况来决定。

```xml
<!-- 代码清单 23-6  simplefx 的 web.xml 配置示例 -->
<web-app ...>
    <display-name>simplefx</display-name>

    <filter>
        <filter-name>encodingFilter</filter-name>
        <filter-class>org.springframework.web.filter.CharacterEncodingFilter</filter-class>
        <init-param>
            <param-name>encoding</param-name>
            <param-value>UTF-8</param-value>
        </init-param>
    </filter>
    <filter-mapping>
        <filter-name>encodingFilter</filter-name>
        <servlet-name>controller</servlet-name>
    </filter-mapping>

    <listener>
        <listener-class>org.springframework.web.util.Log4jConfigListener</listener-class>
    </listener>
    <listener>
        <listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
    </listener>

    <servlet>
        <servlet-name>controller</servlet-name>
        <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
        <load-on-startup>2</load-on-startup>
    </servlet>
    <servlet-mapping>
        <servlet-name>controller</servlet-name>
        <url-pattern>*.do</url-pattern>
    </servlet-mapping>

    <welcome-file-list>
        <welcome-file>index.jsp</welcome-file>
    </welcome-file-list>
</web-app>
```

> [!note] 其他配置元素可能随着内容的深入继续添加。

**b) `WebApplicationContext` 文件的添加** —— 需要在 `/WEB-INF/` 目录下添加 `DispatcherServlet` 与 `ContextLoaderListener` 对应的 `WebApplicationContext` 配置文件（`/WEB-INF/applicationContext.xml` 和 `/WEB-INF/[servlet-name]-servlet.xml`）。这些全可以从 **Spring 下载文件包中的 sample 目录下任何一个 Web 应用程序**中复制过来，只不过需要根据命名规则修改相应的文件名称。当然，复制过来的文件内容最好是清空，只保留可以在当前应用中能够通用的配置内容。对于我们 simpleFX 来说，暂且清空对应的两个 `WebApplicationContext` 配置文件内容。

> [!note] 以上基础设施构建完成之后，我们开始「盖楼」。

**（2）开发独立的业务逻辑（p453）**

> [!note] 设计原则（重要）
> 对于一个设计良好的 Web 应用程序来说，**虽然 Web 层依赖于业务层对象，但业务层却不应该对 Web 层有任何的依赖**。**Web 层只应该看作是公开业务逻辑的一种视角或者交互方式。**
> 这样做（或者说这样看待系统）的好处在于：**业务层可以独立设计并实现，而不需要关心最终通过什么手段将服务公开给用户。**
> 鉴于这样的理念，我们完全可以从业务层开始着手设计和实现我们的当日评价汇率显示逻辑——而且在稍后介绍 **Spring Remoting** 支持的时候，你将会更深地感受到这种看待系统的视角所带给我们的系统设计与实现的福利。

**a) 域对象（Domain Object）**

```java
// 代码清单 23-7  TTMRate 域对象定义代码示例
public class TTMRate implements Serializable
{
    private static final long serialVersionUID = 2641189625594925925L;
    private TradeDate frontDate;
    private String currencyPair;
    private BigDecimal value;

    public TTMRate(TradeDate frontDate, String currencyPair, BigDecimal value)
    {
        this.frontDate = frontDate;
        this.currencyPair = currencyPair;
        this.value = value;
    }

    public TradeDate getFrontDate() { return frontDate; }
    public void setFrontDate(TradeDate frontDate) { this.frontDate = frontDate; }
    public String getCurrencyPair() { return currencyPair; }
    public void setCurrencyPair(String currencyPair) { this.currencyPair = currencyPair; }
    public BigDecimal getValue() { return value; }
    public void setValue(BigDecimal value) { this.value = value; }
    // 其他方法定义，比如 toString() 等
}
```

> [!note] 每个营业日内对应系统中可交易的货币对，都存在一个评价汇率，所以 `TTMRate` 中定义了必需的三个字段分别对应**营业日、货币对和对应的评价汇率值**。

**b) 服务接口**

```java
public interface ITTMRateService {
    List<TTMRate> getTTMRatesToday();
}
```

> [!note] 只要客户端调用 `getTTMRatesToday()` 方法，就将返回当前营业日内，系统所支持的所有货币对对应的评价汇率。

**c) Mock 实现（p454）**

单有接口并不能工作，还需要给出相应的实现。正常情况下需要结合相应的数据访问对象构建一个 `ITTMRateService` 的实现，以便能够从系统数据库中获取真正生产环境下的数据。**不过本书不打算这么做**——出于简化实例考虑，现在只实现一个 `ITTMRateService` 的 **Mock 对象**：

```java
// 代码清单 23-8  ITTMRateService 的 Mock 对象实现代码示例
public class MockTTMRateService implements ITTMRateService
{
    public List<TTMRate> getTTMRatesToday()
    {
        TradeDate tradeDate20080302 = TradeDate.valueOf("20080302");
        TTMRate USD_JPY = new TTMRate(tradeDate20080302, "USD/JPY", new BigDecimal("121.53"));
        TTMRate EUR_USD = new TTMRate(tradeDate20080302, "EUR/USD", new BigDecimal("1.8950"));
        List<TTMRate> rateList = new ArrayList<TTMRate>();
        rateList.add(USD_JPY);
        rateList.add(EUR_USD);
        return rateList;
    }
}
```

> [!note] 我们假设当天营业日对应 `20080302`，并将对应该日期的 **USD/JPY（121.53）** 和 **EUR/USD（1.8950）** 两货币对的评价汇率信息添加到返回列表中。

**d) 注册到顶层 `WebApplicationContext`（p455）**

整个 Web 应用的中间层服务支持，默认都是通过 `/WEB-INF/applicationContext.xml`（顶层容器）提供的，所以现在要将 `ITTMRateService` 的实现增加到 Web 应用程序顶层容器的配置文件中：

```xml
<!-- 代码清单 23-9  增加 ITTMRateService 定义的 WebApplicationContext 配置示例 -->
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:p="http://www.springframework.org/schema/p"
       xmlns:aop="http://www.springframework.org/schema/aop"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:jee="http://www.springframework.org/schema/jee"
       xmlns:tx="http://www.springframework.org/schema/tx"
       xsi:schemaLocation="
           http://www.springframework.org/schema/aop
           http://www.springframework.org/schema/aop/spring-aop-2.5.xsd
           http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans-2.5.xsd
           http://www.springframework.org/schema/context
           http://www.springframework.org/schema/context/spring-context-2.5.xsd
           http://www.springframework.org/schema/jee
           http://www.springframework.org/schema/jee/spring-jee-2.5.xsd
           http://www.springframework.org/schema/tx
           http://www.springframework.org/schema/tx/spring-tx-2.5.xsd">

    <bean id="ttmRateService"
          class="...spring21.simplefx.service.MockTTMRateService">
    </bean>
</beans>
```

> [!note] 真实环境下，我们可能还需要向该容器配置文件中添加**数据源（`DataSource`）** 等一系列依赖对象。在此之后，我们才真正开始 Web 层的开发。

**（3）添加 Web 请求入口（p455）**

要让用户能够通过 Web 方式访问我们的评价汇率服务，得为用户提供一个入口点。首先在后台管理的主画面左侧的 FunctionSet 中添加超链接：

```html
<a href="<c:url value='ttmRateList.do'/>">当日评价汇率</a>
```

在用户点击该链接之后，浏览器将以 `http://host:port/simplefx/ttmRateList.do` 的形式向服务器发起请求。

> [!note] 我们在 `web.xml` 中将所有以 `.do` 结尾的请求模式都映射给了 `DispatcherServlet` 来处理。接下来的事情就由 `DispatcherServlet` 接手了。

**（4）添加 `HandlerMapping`（p455）**

`DispatcherServlet` 在接收到 Web 请求之后，将寻求相应的 `HandlerMapping` 进行 Web 请求到具体的 Controller 实现的匹配。Spring MVC 框架默认提供了多个 `HandlerMapping` 的实现；当前暂且使用 **`org.springframework.web.servlet.handler.BeanNameUrlHandlerMapping`**，它将**根据 URL 与 Controller 的 bean 定义的名称进行匹配**。现在将它添加到 `DispatcherServlet` 特定的 `WebApplicationContext`，即 `/WEB-INF/controller-servlet.xml`：

```xml
<!-- 代码清单 23-10  BeanNameUrlHandlerMapping 配置相关代码示例 -->
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:p="http://www.springframework.org/schema/p"
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans-2.5.xsd
           http://www.springframework.org/schema/context
           http://www.springframework.org/schema/context/spring-context-2.5.xsd">

    <bean id="handlerMapping"
          class="org.springframework.web.servlet.handler.BeanNameUrlHandlerMapping">
    </bean>
</beans>
```

> [!note] 实际上这个 bean 定义并非必须
> **如果没有配置任何 `HandlerMapping` 的话，Spring MVC 也会默认使用 `BeanNameUrlHandlerMapping` 进行 URL 到具体 Controller 的匹配。** 所以以上的 bean 定义并非必须的。
> 但这样做的目的是要**明确告知你：`DispatcherServlet` 所使用的 `HandlerMapping` 要在哪里进行配置**。稍后你还将看到，如果默认的 `HandlerMapping` 的匹配模式并不讨人喜欢，我们还可以**替换掉它**，转而使用自己喜欢的 `HandlerMapping` 实现。

> [!note] 匹配结果
> 我们使用 `BeanNameUrlHandlerMapping` 进行 URL 到具体 Controller 的匹配之后，它将根据 `http://host:port/simplefx/ttmRateList.do` 这一 URL 信息，**在当前容器内寻找名称为 `/ttmRateList.do` 的 Controller 定义**——这将是我们下一步要实现的东西。

**（5）实现对应的 Controller 并添加到配置文件（p456）**

针对当前评价汇率的 Web 请求，我们需要实现一个 Controller 来处理它。通常情况下，我们会扩展 Spring MVC 的 **`org.springframework.web.servlet.mvc.AbstractController`** 来实现具体的 Controller。正如处理流程图（图 23-8）所演示的那样，我们的 Controller 名称为 **`TTMRateListController`**：

```java
// 代码清单 23-11  TTMRateListController 定义代码示例
public class TTMRateListController extends AbstractController{
    private ITTMRateService ttmRateService;
    private String viewName;

    @Override
    protected ModelAndView handleRequestInternal(HttpServletRequest request,
            HttpServletResponse response) throws Exception {
        List<TTMRate> ttmRateList = getTtmRateService().getTTMRatesToday();
        ModelAndView mav = new ModelAndView(getViewName());
        mav.addObject("ttmRates", ttmRateList);
        return mav;
    }

    public ITTMRateService getTtmRateService() { return ttmRateService; }
    public void setTtmRateService(ITTMRateService ttmRateService) {
        this.ttmRateService = ttmRateService;
    }
    public String getViewName() { return viewName; }
    public void setViewName(String viewName) { this.viewName = viewName; }
}
```

> [!note] 说明
> 在 `TTMRateListController` 中，我们注入了 `ITTMRateService` 并借助它获取了当日的评价汇率列表。`viewName` 是将要转向的**逻辑视图名称**，可以将它写死到代码；不过，**通过 `WebApplicationContext` 的依赖注入，我们可以获取更多的灵活度**。在视图名称和要显示的模型数据全都获取之后，我们构造了一个 `ModelAndView` 来封装这两部分信息，并返回。

只是实现了 `TTMRateListController`，`DispatcherServlet` 并不会知道它的存在，也不会知道如何引用到它，所以还得将它添加到 `DispatcherServlet` 特定的 `WebApplicationContext` 中。现在 `/WEB-INF/controller-servlet.xml` 看起来更加充实了：

```xml
<!-- 代码清单 23-12  controller-servlet.xml 配置示例 -->
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:p="http://www.springframework.org/schema/p"
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans-2.5.xsd
           http://www.springframework.org/schema/context
           http://www.springframework.org/schema/context/spring-context-2.5.xsd">

    <bean id="handlerMapping"
          class="org.springframework.web.servlet.handler.BeanNameUrlHandlerMapping">
    </bean>

    <bean name="/ttmRateList.do" class="...TTMRateListController">
        <property name="ttmRateService" ref="ttmRateService"/>
        <property name="viewName" value="ttmRateList"/>
    </bean>
</beans>
```

> [!warning] 两点注意（p457）
> 1. `TTMRateListController` 的 `ttmRateService` 注入的依赖**来自** `org.springframework.web.context.ContextLoaderListener` 所加载的顶层 `WebApplicationContext`——我们说过，`DispatcherServlet` 特定的 `WebApplicationContext` **以顶层 `WebApplicationContext` 作为父容器**。
> 2. **`BeanNameUrlHandlerMapping` 要求相应的 Controller 的 bean 定义名称以 `/` 开头**，所以我们得使用 `<bean>` 的 **`name` 属性**（而非 `id`）来标志 Controller 对应的 bean 定义。

**（6）添加 `ViewResolver`（p457）**

`TTMRateListController` 通过 `ModelAndView` 返回了一个逻辑视图名 `ttmRateList`，而 `DispatcherServlet` 要根据这个逻辑视图名查找相应的视图实现，就需要一个 `ViewResolver` 来帮它。

> [!note] 目前我们还不能在 `DispatcherServlet` 的特定 `WebApplicationContext` 中找到一个 `ViewResolver` 的实现，所以至少将添加一个，否则也太令 `DispatcherServlet` 失望了。

Spring MVC 也为 `ViewResolver` 提供了多种实现，当前决定使用比较普及的 **JSP/JSTL** 作为视图技术，所以将 **`org.springframework.web.servlet.view.InternalResourceViewResolver`** 加到了 `DispatcherServlet` 特定的 `WebApplicationContext` 中：

```xml
<!-- 代码清单 23-13  添加 ViewResolver 后的配置示例 -->
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:p="http://www.springframework.org/schema/p"
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans-2.5.xsd
           http://www.springframework.org/schema/context
           http://www.springframework.org/schema/context/spring-context-2.5.xsd">

    <bean id="handlerMapping"
          class="org.springframework.web.servlet.handler.BeanNameUrlHandlerMapping">
    </bean>

    <bean name="/ttmRateList.do" class="...TTMRateListController">
        <property name="ttmRateService" ref="ttmRateService"/>
        <property name="viewName" value="ttmRateList"/>
    </bean>

    <bean id="viewResolver"
          class="org.springframework.web.servlet.view.InternalResourceViewResolver">
        <property name="prefix" value="/WEB-INF/jsp/"/>
        <property name="suffix" value=".jsp"/>
    </bean>
</beans>
```

> [!note] 拼接规则（p458）
> 我们为 `InternalResourceViewResolver` 指定了 **`prefix`** 和 **`suffix`** 两个属性的自定义值。这样，当我们的逻辑视图名（`viewName`）为 `ttmRateList` 的时候，`InternalResourceViewResolver` 将去寻找 **`[prefix] + viewName + [suffix]`** 名称的视图模板文件，也就是 **`/WEB-INF/jsp/ttmRateList.jsp`**——不过看来该 JSP 文件还没有创建。

**（7）实现相应视图（p458）**

我们得提供 `InternalResourceViewResolver` 根据逻辑视图名所查找的视图模板文件 `/WEB-INF/jsp/ttmRateList.jsp`：

```jsp
<!-- 代码清单 23-14  ttmRateList.jsp 视图模板定义代码示例 -->
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8" %>
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
<title>Insert title here</title>
</head>
<body>
<table width="517" border="1" align="center" cellpadding="0" cellspacing="0" bordercolor="#33FFFF">
    <CAPTION>当日评价汇率</CAPTION>
    <tr bgcolor="#999900">
        <td width="250"><div align="center">Currency Pair</div></td>
        <td width="261"><div align="center">TTM RATE</div></td>
    </tr>
    <c:forEach items="${ttmRates}" var="ttmRate">
    <tr>
        <td><div align="center">${ttmRate.currencyPair}</div></td>
        <td><div align="center">${ttmRate.value}</div></td>
    </tr>
    </c:forEach>
</table>
</body>
```

> [!warning] 视图技术的使用纪律
> 我们使用 **JSTL** 对模板中的显示逻辑进行管理，将在 `TTMRateListController` 中添加到 `ModelAndView` 的模型数据取出来并进行显示；也可以使用自己熟悉的自定义 Taglib，比如 Struts 的自定义 Taglib，或者 Spring MVC 提供的自定义 Taglib。
> **但绝不要使用 Scriptlet 来做这个工作**——原因我们之前已经说过了（见 22.2 节「神奇 JSP」）。

> [!tip] 作者提示
> 对于这种表格数据的显示，你也可以使用 **DisplayTag** 或者 **eXtremeTable** 等开源的 Taglib，这将大大减少我们的重复工作，提高工作效率。

> [!note] 在我们完成以上工作并将 simpleFX 部署到 Tomcat 或者其他的 Web Container 甚至应用服务器之后，我们将见到之初所预期的画面。很是令人振奋，不是吗？

#### 23.3 小结（p459）

在深入 Spring MVC 腹地之前，为了帮助尽快融入到 Spring MVC 的世界中，本章首先从总体上对 Spring MVC 的设计和实现流程进行了简单的介绍；实例通常是快速了解一件事物的最好方式，所以在简单分析了基于 Spring MVC 的 Web 应用程序物理结构之后，一起开发了实例应用 **simpleFX**。

> [!question] 第 23 章 自测题
> 1. 作者给出的选择 Spring MVC 的三点理由是什么？
> 2. `DispatcherServlet` 与 `Controller` 分别对应哪种模式？为什么把后者简称为 Spring Controller？
> 3. 普通控制器 Servlet 处理 Web 请求的三步是什么？
> 4. `HandlerMapping` 存在的必要性是什么？列举 4 种可能的映射策略。
> 5. `ModelAndView` 包含哪两部分信息？
> 6. 为什么不可以直接用 `RequestDispatcher` forward 到 JSP？
> 7. `HttpServletResponse` 输出视图的两种方式分别是什么？各自的典型视图技术？
> 8. `View` 与 `ViewResolver` 的职责分别是什么？
> 9. `ContextLoaderListener` 加载的默认配置文件路径是什么？如何自定义？
> 10. 顶层 `WebApplicationContext` 与 `DispatcherServlet` 特定的 `WebApplicationContext` 是什么关系？
> 11. 如何获取绑定到 `ServletContext` 的顶层 WAC？用什么工具类？
> 12. Servlet 2.2 或不支持 `ServletContextListener` 的容器该用什么替代？
> 13. `DispatcherServlet` 的默认配置文件名如何确定？
> 14. 如何分割 `DispatcherServlet` 的配置文件？
> 15. `web.xml` 中除了 `DispatcherServlet` 和 `ContextLoaderListener`，还配置了什么（字符编码 / Log4j）？
> 16. `BeanNameUrlHandlerMapping` 是否必须显式配置？为什么？
> 17. 为什么 Controller 的 bean 定义要用 `name` 而不是 `id`？
> 18. `InternalResourceViewResolver` 的 `prefix` / `suffix` 如何与逻辑视图名拼接？
> 19. 视图模板中为什么禁止使用 Scriptlet？

---

### 第 24 章 近距离接触 Spring MVC 主要角色（p460）

> [!tip] 本章内容
> - 忙碌的协调人 `HandlerMapping`
> - 我们亲密伙伴 `Controller`
> - `ModelAndView`
> - 视图定位器 `ViewResolver`
> - 各司其职的 `View`

> [!note] 本章动机
> 要恭喜你的是：**即使不再继续余下的旅程，你也已经能够处理 Spring MVC Web 应用开发过程中 80% 的场景**，但却可能不得不重复处理 Web 开发过程中的某些方面，比如 **Locale 的设置、数据的绑定和验证、form 页面的显示和提交**等。为了能够避免每个处理流程都需要实现这些东西，Spring MVC 提供了**更细粒度的组件支持**——虽然我们同样可以实现这么一套组件体系，但已经有先行者替我们做了这部分工作，岂不是更好？

#### 24.1 忙碌的协调人 HandlerMapping（p460）

`HandlerMapping` 帮助 `DispatcherServlet` 进行 Web 请求的 URL 到具体处理类的匹配。

> [!note] 为什么叫 `HandlerMapping` 而不是 `ControllerMapping`？（重要）
> **在 Spring MVC 中，并不只局限于使用 `org.springframework.web.servlet.mvc.Controller` 作为 `DispatcherServlet` 的次级控制器来进行具体的 Web 请求的处理。**
> 实际上，我们也可以使用其他类型的次级控制器，包括：Spring MVC 提供的除了 `Controller` 之外的次级控制器类型，或者**第三方 Web 开发框架中的 Page Controller 组件（如 Struts 的 `Action`）**。
> **而所有这些次级控制器类型，在 Spring MVC 中都称作 `Handler`**——我想这就是 `HandlerMapping` 这一名称的由来了。`HandlerMapping` 要处理的也就是到相应 `Handler` 之间的映射关系。
>
> 如果你接触过 Struts 框架的话，可以将 `HandlerMapping` 与 Struts 框架的 **`ActionMapping`** 概念进行类比，只不过 **`HandlerMapping` 的职责更加明确，使用上也更加灵活**。

```java
public interface HandlerMapping {
    String PATH_WITHIN_HANDLER_MAPPING_ATTRIBUTE = HandlerMapping.class.getName() + ".pathWithinHandlerMapping";
    HandlerExecutionChain getHandler(HttpServletRequest request) throws Exception;
}
```

> [!warning] 一个「自曝其短」的细节
> 刚看到该接口的定义你或许会说我糊弄人：「`HandlerMapping` 返回给 `DispatcherServlet` 的，哪里是一个 Controller 啊？明明是一个 **`HandlerExecutionChain`** 嘛！」
> 各位毋需动怒，`HandlerMapping` 接口定义的确如此，不过我所言也非虚啊，只不过**为了简化概念而已**。我想，各位不想还没了解 Spring MVC 大体是什么东西的时候，就吃上一顿「概念大餐」吧？
> 即使现在，我也不打算带大家详细了解这个返回的 `HandlerExecutionChain` 到底是个什么东西。**目前为止，只需要大家知道，`HandlerExecutionChain` 中确实包含了用于处理具体 Web 请求的 `Handler`，仅此而已。**

#### 24.1.1 可用的 HandlerMapping（p461）

Spring MVC 默认提供了多个 `HandlerMapping` 的实现供我们使用，这当然包括最初所接触的 `BeanNameUrlHandlerMapping`，除此之外还有：

| 实现类 | 说明 |
|---|---|
| **`SimpleUrlHandlerMapping`** | 较之 `BeanNameUrlHandlerMapping`，该实现类**进一步解除了请求 URL 与 Handler 的 beanName 之间的耦合**，并且支持更灵活的映射表达方式 |
| **`ControllerClassNameHandlerMapping`** | 将在第 27 章中接触到它 |
| **`DefaultAnnotationHandlerMapping`** | Spring 2.5 之后的 Spring MVC 引入了基于注解的配置方式，将在第 26 章中详细了解它 |

**`SimpleUrlHandlerMapping`（p461）**

> [!info] 建议复习原书图表：第 461 页 - 图 24-1 `BeanNameUrlHandlerMapping` 的映射处理示意图
> 核心结论：使用 `BeanNameUrlHandlerMapping` 进行 Web 请求到具体 Handler 的映射管理，需要我们保证**视图模板中的请求路径，必须与容器中对应的 Handler 的 beanName 一致**。
> **也就是说，`BeanNameUrlHandlerMapping` 只做了一个传达，并没有对请求路径与 Handler 之间的映射做更多的关注（有点儿不动脑子的意思）。**
> - **从好的方面说**：遵循 **Convention Over Configuration** 的理念可以减少配置量，提高开发效率；
> - **从坏的方面说**：`BeanNameUrlHandlerMapping` **强制我们的 Handler 的 bean 定义名称，必须去匹配视图中的链接路径**。如果表现层和 Web 层分别由不同的人员开发，并且人员之间没有合适的交流渠道，那么就有些令双方人员勉为其难了。

> [!note] `SimpleUrlHandlerMapping` 改进
> `SimpleUrlHandlerMapping` 比 `BeanNameUrlHandlerMapping` 做的工作要多一些，**可以说尽到了自己作为中间人的那份职责**。它**允许视图一方和 Handler 一方自由活动**，只不过最后由 `SimpleUrlHandlerMapping` 进行撮合。

```xml
<!-- 代码清单 24-1  使用 SimpleUrlHandlerMapping 的配置示例 -->
<beans ...>
    <bean id="handlerMapping"
          class="org.springframework.web.servlet.handler.SimpleUrlHandlerMapping">
        <property name="mappings">
            <props>
                <prop key="/ttmRateList.do">ttmRateListController</prop>
            </props>
        </property>
    </bean>

    <bean name="ttmRateListController" class="...TTMRateListController">
        <property name="ttmRateService" ref="ttmRateService"></property>
        <property name="viewName" value="ttmRateList"></property>
    </bean>

    <bean id="viewResolver"
          class="org.springframework.web.servlet.view.InternalResourceViewResolver">
        <property name="prefix" value="/WEB-INF/jsp/"/>
        <property name="suffix" value=".jsp"/>
    </bean>
</beans>
```

> [!info] 建议复习原书图表：第 462 页 - 图 24-2 `SimpleUrlHandlerMapping` 映射管理示意图
> 核心结论：现在，`TTMRateListController` 可以起任何名字，视图中的链接也可以独立提供，只需要通过 `SimpleUrlHandlerMapping` 明确指定一下二者的对应关系就行——**`SimpleUrlHandlerMapping` 不对二者做任何限制**。

**`SimpleUrlHandlerMapping` 的另一个好处：ANT 风格的路径模式匹配（p462）**

这样我们就可以通过各种表达式，将**一组或者多组拥有某种相似特征的 Web 处理请求映射给相应的 Handler** 处理：

```xml
<!-- 代码清单 24-2  SimpleUrlHandlerMapping 的另一个使用配置代码示例 -->
<bean id="handlerMapping"
      class="org.springframework.web.servlet.handler.SimpleUrlHandlerMapping">
    <property name="mappings">
        <value>
            /ttmRateList.do=ttmRateListController
            /*.do=genericListingController
            /user*.do=userManagerController
            /module/*.do=ModuleInOneController
        </value>
    </property>
</bean>
```

> [!tip] 选型态度
> 当然，说了这些**不是说 `SimpleUrlHandlerMapping` 要比 `BeanNameUrlHandlerMapping` 有多好**。我们更注重的是，在开发的过程中，可以**根据情况，灵活地选用相应的 `HandlerMapping` 来使用**。

> [!question] 注意！你发现同样是 `SimpleUrlHandlerMapping` 的 `mappings` 属性，我们用了 `<props>` 和 `<value>` 两种不同的元素进行配置，你不知道到底哪一个对？是不是写错了？
> **难道你忘了 Spring 提供的 `org.springframework.beans.propertyeditors.PropertiesEditor` 是用来干什么的了吗？**（`PropertiesEditor` 负责将 String 形式的值转换为 `Properties` 对象，所以两种写法等价。）

#### 24.1.2 HandlerMapping 执行序列（Chain Of HandlerMapping）（p463）

在基于 Spring MVC 的 Web 应用程序中，我们可以为 `DispatcherServlet` 提供**多个** `HandlerMapping` 供其使用。

> [!note] 执行规则
> `DispatcherServlet` 在选用 `HandlerMapping` 的过程中，将根据我们所指定的一系列 `HandlerMapping` 的**优先级进行排序**，然后**优先使用优先级在前的 `HandlerMapping`**：
> - 如果当前的 `HandlerMapping` **能够返回可用的 Handler**，`DispatcherServlet` 则使用当前返回的 Handler 进行 Web 请求的处理，**而不再继续询问其他的 `HandlerMapping`**；
> - 否则，`DispatcherServlet` 将继续按照各个 `HandlerMapping` 的优先级进行询问，**直到获取一个可用的 Handler 为止**。

> [!note] 优先级规定
> `HandlerMapping` 的优先级规定遵循 Spring 框架内一贯的 **`Ordered` 接口**所规定的语义。**Spring MVC 中可用的 `HandlerMapping` 实现全都实现了 `Ordered` 接口。**

```xml
<!-- 代码清单 24-3  指定 HandlerMapping 优先级配置代码示例 -->
<bean id="handlerMapping" class="org.springframework.web.servlet.handler.SimpleUrlHandlerMapping">
    <property name="order" value="1"/>
    <property name="mappings">
        <value>
            ...
        </value>
    </property>
</bean>

<bean id="defaultHandlerMapping"
      class="org.springframework.web.servlet.handler.BeanNameUrlHandlerMapping">
</bean>
```

> [!warning] 默认值
> **如果不为 `HandlerMapping` 明确指定 `order`，那么默认值为 `Integer.MAX_VALUE`，对应最低优先级。** 所以，拥有 `order` 值为 1 的 `SimpleUrlHandlerMapping` 较之 `BeanNameUrlHandlerMapping` 优先被调用。

#### 24.2 我们的亲密伙伴 Controller（p464）

> [!note] 地位
> `Controller` 是 Spring MVC 框架支持的用于处理具体 Web 请求的 **Handler 类型之一**。在使用 Spring MVC 框架开发 Web 应用程序过程中，它是我们接触最多的角色——几乎每个请求流程的实现都需要与 Controller 打交道（否则具体的处理逻辑写到哪里去呢？），所以称其为「亲密伙伴」也不为过。

```java
public interface Controller {
    ModelAndView handleRequest(HttpServletRequest request, HttpServletResponse response) throws Exception;
}
```

> [!question] 为什么要有一套 Controller 继承体系？
> 要实现一个具体的 Controller，我们当然可以直接实现 `Controller` 接口。**直接实现 `Controller` 接口当然没有问题，这让我们可以随心所欲地实现 Web 处理过程中的所有关注点，但这通常需要我们关注更多底层的细节**，比如：
> - 请求参数的抽取
> - 请求编码的设定
> - 国际化信息的处理
> - Session 数据的管理
>
> 而实际上，**可能这些细节或者关注点是所有的 Controller 都需要的**，我们就应该想办法让这些通用的逻辑可以以某种方式被复用。**这也就是 Spring MVC 提供了一套 Controller 实现体系的原因**——它帮助我们更好地处理了 Web 请求处理过程中的某些通用关注点。

> [!info] 建议复习原书图表：第 464 页 - 图 24-3 Controller 层次体系
> 核心结论：为了便于理解，不妨把 Controller 划分为两大门派（见下表）。

| 门派 | 成员 | 特点 |
|---|---|---|
| **自由挥洒派** | **`AbstractController`**、**`MultiActionController`** | 之所以归为自由挥洒一派，是因为**基本上只要你熟悉 Servlet API，就可以随意处理 Web 请求了**。如果你是从 Servlet 时代走过来的，那么会发现这一派的做事风格让你觉得很亲切：从 `HttpServletRequest` 中获取参数，然后验证，调用业务层逻辑，最终返回一个 `ModelAndView`，**甚至你都可以直接通过 `HttpServletResponse` 输出最终的视图**。不过自由倒是自由了，**杂七杂八要处理的细节也很多**，所以使用之前最好先考察一下当前场景是否合适。如果要处理的底层细节过多，那么不妨求助一下「规范操作派」的各位仁兄 |
| **规范操作派** | 以 **`BaseCommandController`** 为首 | 对 Web 处理过程中的某些通用逻辑做了进一步的**规范化封装**处理，规范化的方面主要包括：<br>① **自动抽取请求参数并绑定到指定的对象**；<br>② 提供了**统一的数据验证方式**——`BaseCommandController` 及其子类可以接收一组 `org.springframework.validation.Validator` 以进行数据验证，我们可以根据具体数据提供相应的 `Validator` 实现；<br>③ **规范化了表单（Form）请求的处理流程**，并且对简单的多页面表单请求处理提供支持。<br>虽然这套「制度」对我们的自由挥洒进行了限定，但只要我们熟悉了这套规则，依然可以游刃于其间 |

#### 24.2.1 AbstractController（p464）

> [!note] 地位
> `AbstractController` 是整个 Controller 继承层次的**起源**（多少有点儿少林正宗弟子的意味）。该类通过**模板方法模式（Template Method Pattern）** 帮我们解决了如下几个通用关注点：
> 1. 管理当前 Controller **所支持的请求方法类型（GET/POST）**；
> 2. 管理**页面的缓存设置**，即是否允许浏览器缓存当前页面；
> 3. 管理执行流程在**会话（Session）上的同步**。
>
> 而我们所要做的，只不过是在 `AbstractController` 所公开的 **`handleRequestInternal(request, response)`** 模板方法中实现具体 Web 请求处理过程中的其他逻辑。
>
> ⚠️ 有关 `AbstractController` 所处理的通用关注点的设置参数，可以参考 Spring 文档或者 `AbstractController` 类的 Javadoc。

**扩展评价汇率请求处理流程（p465）**

> [!note] 需求
> `TTMRateListController` 只获取当日评价汇率。为了一般化评价汇率显示功能，我们希望能够**检索指定营业日的评价汇率**——当用户没有明确指定营业日的时候，返回当日评价汇率，否则返回指定营业日对应的评价汇率。而这也正是大多生产环境下 Web 应用的需求形式。

> [!info] 术语（原书脚注）
> **Spring MVC 中的 Command 对象类似于 Struts 的 FormBean 的概念**，只不过**并不强制实现或者扩展规定的类型定义**——几乎任何类型的对象都可以，但**最好是 JavaBean**，这样 Spring MVC 可以充分使用 **`PropertyEditor`** 机制进行数据绑定过程中的类型转换。

**重构步骤**

**（1）重构业务层接口及实现（p466）**

```java
public interface ITTMRateService {
    List<TTMRate> getTTMRatesByTradeDate(TradeDate tradeDate);
}
```

```java
// 代码清单 24-4  重构后的 MockTTMRateService 定义代码示例
public class MockTTMRateService implements ITTMRateService{
    private Map<TradeDate, List> mockData = new HashMap<TradeDate, List>();

    public MockTTMRateService() {
        TradeDate tradeDate20080302 = TradeDate.valueOf("20080302");
        TTMRate USD_JPY = new TTMRate(tradeDate20080302, "USD/JPY", new BigDecimal("121.53"));
        TTMRate EUR_USD = new TTMRate(tradeDate20080302, "EUR/USD", new BigDecimal("1.8950"));
        List<TTMRate> ratesOf20080302 = new ArrayList<TTMRate>();
        ratesOf20080302.add(USD_JPY);
        ratesOf20080302.add(EUR_USD);
        mockData.put(tradeDate20080302, ratesOf20080302);
        // 添加更多模拟数据
        // mockData.put(TradeDate.today(), ...);
    }

    public List<TTMRate> getTTMRatesByTradeDate(TradeDate tradeDate) {
        List<TTMRate> ttmRateList = mockData.get(tradeDate);
        if (ttmRateList == null)
            return new ArrayList<TTMRate>();
        return ttmRateList;
    }
}
```

> [!note] 当然，只有出于测试目的才像我们这样构造数据，实际系统中通常需要从数据库中抽取相应的评价汇率。但不管怎么样，我们暂且有了一个可用的 `ITTMRateService` 实现了。既然早先我们已经将 `MockTTMRateService` 添加到了顶层 `WebApplicationContext` 中，现在可以免去这一步，直接进入 Web 层的重构工作。

**（2）重构 `TTMRateListController`（p466）**

```java
// 代码清单 24-5  重构后的 TTMRateListController 定义
public class TTMRateListController extends AbstractController{
    private ITTMRateService ttmRateService;
    private String viewName;

    @Override
    protected ModelAndView handleRequestInternal(HttpServletRequest request,
            HttpServletResponse response) throws Exception {
        ModelAndView mav = new ModelAndView(getViewName());
        List<TTMRate> ttmRateList = null;
        // if(request.getParameter("tradeDate")){ ... } 更好的选择
        String tradeDateStr = ServletRequestUtils.getStringParameter(request, "tradeDate");
        TradeDate tradeDate = TradeDate.today();
        // 可以根据情况在这里添加验证逻辑
        if (StringUtils.isNotEmpty(tradeDateStr)) {
            tradeDate = TradeDate.valueOf(tradeDateStr);
            mav.addObject("tradeDate", tradeDateStr);
        }
        ttmRateList = getTtmRateService().getTTMRatesByTradeDate(tradeDate);
        mav.addObject("ttmRates", ttmRateList);
        return mav;
    }
    // getter/setter 方法定义等
    // ...
}
```

> [!warning] 原书代码说明
> 代码清单 24-5 中注释掉的 `// if(request.getParameter("tradeDate")){ ... }` 是 OCR 造成的残缺片段，原意是用来对比「直接 `request.getParameter`」与「更好的选择 `ServletRequestUtils.getStringParameter`」。这里如实标注。
> 另外作者说明：**实际上我们还是对 `TTMRateListController` 处理的流程做了简化**。实际情况可能是，当检查到获取的营业日字符串不合法的时候，需要将相应的错误信息也添加到 `ModelAndView`，然后在视图中显示。

**（3）修改视图模板（p467）**

现在需要添加一个表单，以便用户可以输入要查询的营业日：

```jsp
<!-- 代码清单 24-6  修改后的 JSP 模板文件 -->
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
<title>Insert title here</title>
</head>
<body>
<form name="" method="post" action="<c:url value='ttmRateList.do'/>">
    <label>营业日
        <input type="text" name="tradeDate" value="${tradeDate}">
    </label>
    <label>
        <input type="submit" name="Submit" value="检索">
    </label>
</form>
<table width="517" border="1" cellpadding="0" cellspacing="0" bordercolor="#33FFFF">
    <CAPTION> 当日评价汇率 </CAPTION>
    <tr bgcolor="#999900">
        <td width="250"><div align="center">Currency Pair</div></td>
        <td width="261"><div align="center">TTM RATE</div></td>
    </tr>
    <c:forEach items="${ttmRates}" var="ttmRate">
    <tr>
        <td><div align="center">${ttmRate.currencyPair}</div></td>
        <td><div align="center">${ttmRate.value}</div></td>
    </tr>
    </c:forEach>
</body>
</html>
```

> [!note] 相对最初的示例代码来说，我们只是多增加了一个表单的 HTML 定义。其中 `<input>` 所传递的参数名称 **`tradeDate`**，恰好对应 `TTMRateListController` 获取的参数名称——**这个是最底层的契约**。
> 整个示例要用于实际生产环境还存在需要改进的地方，比如：更规范的数据合法性验证、错误流程的追加、视图中错误信息的显示，甚至于视图的美化等。但我们已经通过它构建了通向更加完善的处理流程的基础。

> [!info] 建议复习原书图表：第 468 页 - 图 24-4 重构后的画面显示
> 核心结论：页面上出现营业日输入框（值 `20080302`）与「检索」按钮，下方表格显示 USD/JPY 121.53 与 EUR/USD 1.8950。

> [!tip] 选型建议（p468）
> 正如我们所看到的，**虽然直接继承 `AbstractController` 实现 Web 处理逻辑没有太多限制，但往往需要关注太多的细节**（比如参数抽取、数据验证之类）。所以：
> - 对于**简单的 Web 请求**，可以通过这种方式来处理；
> - 如果**涉及表单相关的 Web 请求**，最好是使用 **`BaseCommandController` 一族**的相应子类进行扩展，如稍后将介绍的 **`SimpleFormController`**。

#### 24.2.2 MultiActionController（p468）

> [!note] 定位
> `MultiActionController` 一旦出马，就**身兼数职**。对于**一组逻辑上相近的 Web 请求**来说（比如针对同一对象的 **CRUD（Create-Read-Update-Delete）** 操作，或者针对同一对象甚至多个对象的一组查询操作），我们可以将这些 Web 请求交给 `MultiActionController` 来**统一处理**，而不用分别为每个 Web 请求单独实现一个继承 `AbstractController` 的处理类。
> **`MultiActionController` 类似于 Struts 1.1 框架的 `DispatchAction`，但比 `DispatchAction` 要复杂并且灵活得多。**

`MultiActionController` **继承了 `AbstractController`**，所以也就拥有了 `AbstractController` 所处理的那些通用关注点的能力。除此之外，它还提供了以下功能：

| 功能 | 说明 |
|---|---|
| **① 请求参数到 command 对象的绑定** | 这看起来多少有点儿多管 `BaseCommandController` 闲事的意思——因为正规上说，`BaseCommandController` 才是提供数据绑定功能的始祖。不过，`BaseCommandController` 提供的数据绑定和验证**更多地服务于其子类的流程控制**，而 `MultiActionController` 提供的数据绑定能力则**比较独立，有点儿你爱用不用的意思** |
| **② 通过 `Validator` 的数据验证** | 这个功能与 `MultiActionController` 的数据绑定是一起的——一旦启用了到 Command 对象的数据绑定，那么绑定过程中 `MultiActionController` 会**自动调用我们注册的一系列 `Validator` 进行数据验证**。当然，**即使不用数据绑定功能，也同样可以自行决定是否调用相应的 `Validator`** |
| **③ 细化的异常处理方法** | 可以定义一系列的**异常处理方法**，用于处理 Web 请求处理过程中所抛出的特定类型的异常 |

**Web 请求处理方法的签名要求（p469）**

为了在 `MultiActionController` 中处理多个 Web 请求，我们需要定义多个 Web 请求处理方法，分别对应每个 Web 请求的处理。这些方法可以定义在 `MultiActionController` 的子类中，也可以定义在某一个将来可以指定给 `MultiActionController` 的**委派对象（delegate）** 内，**但 Web 请求处理方法的签名必须符合一定的要求**：

```java
(ModelAndView | Map | void) method_name(HttpServletRequest request, HttpServletResponse response[, (HttpSession session | Object command)]);
```

> [!note] 签名规则
> - Web 请求处理方法的**名称可以取任何有意义的名字**；
> - 但**前两个方法参数是必须的**；
> - **第三个参数是可选的**，可以是 `HttpSession` 类型也可以是 `Object` 类型。如果是 `Object` 类型，则表明对应的是 **Command 对象**，那么 `MultiActionController` 就会帮我们**绑定数据并执行数据验证**了。

**方法返回值的三种（四种）语义**

| 返回值 | 语义 |
|---|---|
| **`ModelAndView`** | 表明是正常的 Web 处理方法，后继的 `ViewResolver` 和 `View` 处理流程，依照之前的 `DispatcherServlet` 的流程进行 |
| **`Map`** | 表明**只返回了模型数据，而没有返回逻辑视图名**。这时，将寻求**默认的视图名**——这个工作由 **`org.springframework.web.servlet.RequestToViewNameTranslator`** 负责（该类将在第 27 章中详细介绍）。这里只需要知道，它能**按照某种规则提供一个默认的逻辑视图名** |
| **`void`** | 则表明**既没有返回模型数据，也没有返回逻辑视图名**。这时，我们认为，**当前 Web 请求处理方法自行处理掉了视图的渲染和输出** |
| **`String`**（Spring 2.5 新增） | 代表**逻辑视图名**，没有相关的模型数据 |

```java
// 代码清单 24-7  通常的 MultiActionController 定义示例
public class GenericCRUDMultiActionController extends MultiActionController {
    public Map list(HttpServletRequest request, HttpServletResponse response){
        ...
    }
    public ModelAndView delete(HttpServletRequest request, HttpServletResponse response) {
        ...
    }
    public ModelAndView update(HttpServletRequest request, HttpServletResponse response, Object command) {
        ...
    }
}
```

> [!question] 剩下我们所要做的，就是如何在每个方法内实现当前 Controller 要完成的功能。
> **不过，我们肯定有一个问题：如何让 `MultiActionController` 知道具体哪个 Web 请求进来之后，将由哪个方法来处理它？** → **答案是 `MethodNameResolver`。**

**1. `MultiActionController` 的助理 `MethodNameResolver`（p469）**

`org.springframework.web.servlet.mvc.multiaction.MethodNameResolver` 的主要职责就是**帮助 `MultiActionController` 决定当前 Web 请求应该交给哪个方法来处理**：

```java
public interface MethodNameResolver {
    String getHandlerMethodName(HttpServletRequest request) throws NoSuchRequestHandlingMethodException;
}
```

```java
// MultiActionController 的处理逻辑
protected ModelAndView handleRequestInternal(HttpServletRequest request,
        HttpServletResponse response) throws Exception {
    try {
        String methodName = this.methodNameResolver.getHandlerMethodName(request);
        return invokeNamedMethod(methodName, request, response);
    }
    catch (NoSuchRequestHandlingMethodException ex) {
        return handleNoSuchRequestHandlingMethod(ex, request, response);
    }
}
```

> [!note] `MethodNameResolver` 为 `MultiActionController` 提供了灵活的 Web 请求到对应处理方法的映射策略，包括**根据 Web 请求的 URL 进行映射**，或者**根据某个参数值进行映射**等。在考虑提供自定义的 `MethodNameResolver` 之前，我们有必要先了解一下 Spring MVC 都提供了哪几个可用的实现，以免误入「重新发明轮子」之地。

**`MethodNameResolver` 本身作为一个策略接口定义，在 Spring MVC 框架内默认提供了如下三种策略实现：**

**（1）`InternalPathMethodNameResolver`（p470）**

- **如果没有为 `MultiActionController` 明确指定任何 `MethodNameResolver`，默认将使用 `InternalPathMethodNameResolver`** 作为 `MethodNameResolver` 实现，以进行 Web 请求与具体处理方法之间的映射解析。
- **`InternalPathMethodNameResolver` 将提取 URL 最后一个 `/` 之后的部分并去除扩展名，作为要返回的方法名称。**

| URL | 对应处理方法 |
|---|---|
| `/simplefx/macontroller/listing.do` | `listing` |
| `/simplefx/macontroller/create.do` | `create` |
| `/simplefx/macontroller/update.do` | `update` |
| `/simplefx/macontroller/delete.do` | `delete` |

> [!note] 如果将 `/simplefx/macontroller/*` 通过 `HandlerMapping` 指定映射到某个 `MultiActionController` 实现来处理，那么对应以上 4 组 URL 的 Web 请求，将分别由这个 `MultiActionController` 的 `listing`、`create`、`update` 以及 `delete` 四个方法来处理。

我们也可以通过设定 `InternalPathMethodNameResolver` 的 **`prefix`** 和 **`suffix`** 来有限地修饰映射行为：

```xml
<bean id="internalPathMethodNameResolver"
      class="org.springframework.web.servlet.mvc.multiaction.InternalPathMethodNameResolver">
    <property name="prefix" value="rate_"/>
</bean>
```

> [!note] 当使用如上的 `InternalPathMethodNameResolver` 定义来映射刚才 4 组 URL 的时候，对应的处理方法名应该变成 **`rate_listing`、`rate_create`、`rate_update` 以及 `rate_delete`**。

> [!warning] 注意
> **除非需要指定 `prefix` 或者 `suffix` 这样的额外属性，作为默认 `MethodNameResolver` 实现的 `InternalPathMethodNameResolver`，并不需要明确添加到容器中。**

**（2）`PropertiesMethodNameResolver`（p470）**

> [!note] 与 `InternalPathMethodNameResolver` 的关系
> `PropertiesMethodNameResolver` 与 `InternalPathMethodNameResolver` 的**唯一相同点在于，它们都是基于请求的 URL 进行映射**（二者有共同的父类 —— `AbstractUrlMethodNameResolver`）。
> **如果从 `HandlerMapping` 与 `MethodNameResolver` 都是处理映射这一点来看：`InternalPathMethodNameResolver` 相当于 `BeanNameUrlHandlerMapping`，而 `PropertiesMethodNameResolver` 则相当于 `SimpleUrlHandlerMapping`。**
> 它比 `InternalPathMethodNameResolver` 灵活（原文用「聪明」形容）。

通过 `PropertiesMethodNameResolver` 可以指定**完全匹配的映射关系**，或者使用 **ANT 形式的路径匹配模式**所表达的映射关系：

```xml
<bean id="propsMethodNameResolver"
      class="org.springframework.web.servlet.mvc.multiaction.PropertiesMethodNameResolver">
    <property name="mappings">
        <value>
            /listing.do=listingRates
            /update.do=updateRate
            /create.do=addNewRate
        </value>
    </property>
</bean>
```

> [!note] **`MultiActionController` 中定义的方法不允许重载**，所以映射中只需要指定方法名即可，不需要任何参数信息。

**（3）`ParameterMethodNameResolver`（p471）**

> [!note] 结合 `ParameterMethodNameResolver` 使用的 `MultiActionController`，应该是最贴近 **Struts 1.1 的 `DispatchAction`** 的行为。不过，`ParameterMethodNameResolver` 赋予了 `MultiActionController` 比 `DispatchAction` 更灵活多变的请求到处理方法的映射方式。

`ParameterMethodNameResolver` 允许我们：
- **策略一：根据请求中某个参数的值作为映射后的方法名**
- **策略二：使用请求中一组参数来映射处理方法名称**

**策略一（p471）**

> [!info] 建议复习原书图表：第 471 页 - 图 24-5 `paramName` 属性决定的映射示意图
> 核心结论：在 Web 请求提交之后，我们可以附带一个参数，专门指定由 `MultiActionController` 的哪个方法来处理当前请求。
> - **`ParameterMethodNameResolver` 默认检测的参数名称为 `action`**，恰好如图 24-5 所示。我们也可以通过 `ParameterMethodNameResolver` 的 **`setParamName(String)`** 方法来更改默认的参数名称。
> - 如果指定 `paramName` 为 `methodName`：
>   ```xml
>   <bean class="org.springframework.web.servlet.mvc.multiaction.ParameterMethodNameResolver">
>       <property name="paramName" value="methodName"/>
>   </bean>
>   ```
>   那么 HTTP GET 形式发送的 URL 看起来就类似于 `http://host:port/simplefx/macontroller?methodName=list`。
>   ⚠️ 当然，以 HTTP GET 形式演示可以让你有一个直观的认识，你**同样可以通过 HTTP POST 的形式**发送该参数（可能需要在客户端根据事件做些手脚，玩过 HTML 和 Javascript 的应该都知道）。

**策略二（p472）**

> [!info] 建议复习原书图表：第 472 页 - 图 24-6 `methodParamNames` 属性决定的映射示意图
> 核心结论：在某个页面中存在**多种行为选择**的时候，可以让**每一种行为对应一个参数**，这样在 Web 请求提交之后，`ParameterMethodNameResolver` 可以根据提交后的行为参数来调用相应的处理方法。
> - 我们通过 **`methodParamNames`** 属性为 `ParameterMethodNameResolver` 指定**一组要检测的参数名**。`ParameterMethodNameResolver` 将以指定的一组参数名作为基准，对 Web 请求中的参数进行检测。**如果发现存在其中某个参数，则将当前 Web 请求映射到与参数相同名称的处理方法。**
> - 假设图 24-6 中只为 `methodParamNames` 指定 `list` 和 `update` 两个值，那么在名称为 `delete` 的 submit 按钮提交之后，`ParameterMethodNameResolver` 将**无视该参数的存在**，这时就**可能导致当前请求找不到相应的处理方法进行处理**的问题。
> - **保险起见，最好通过 `ParameterMethodNameResolver` 的 `defaultMethodName` 属性指定一个默认处理方法**：
>   ```xml
>   <bean class="org.springframework.web.servlet.mvc.multiaction.ParameterMethodNameResolver">
>       <property name="methodParamNames" value="list,update,delete"/>
>       <property name="defaultMethodName" value="list"/>
>   </bean>
>   ```

> [!warning] 两种策略同时使用的优先级
> 如果 `ParameterMethodNameResolver` 的 **`methodParamNames`** 和 **`paramName`** 两个属性都设置了的话，那意味着两种策略同时使用。这时，**以 `methodParamNames` 属性为代表的映射策略将被优先考虑**。

> [!note] 小结
> 基本上，这三种 `MethodNameResolver` 就可以满足我们日常开发的需要了。如果实在没有合适的，那再去实现一个也不晚——**要做的只不过是替换一下具体的 `MethodNameResolver` 策略实现类而已。这也就是 `MultiActionController` 比 Struts 1.1 的 `DispatchAction` 更具灵性之所在了。**

**2. `MultiActionController` 应用演示（p473）**

> [!info] 场景：操作员组权限管理
> 因为评价汇率通常是不能够更新或者删除的，所以为了演示 `MultiActionController`，我们得重新寻找一个场景。在 SimpleFX 的后台管理程序中，**操作员属于不同的组（Group）**，每个组的管理权限不同——有的组可以读取或者更新管理信息，而有的组可能只能读取信息。我们可以：
> - **增加**这样的组；
> - **更新**某个组的权限；
> - 甚至**删除**某个组。
>
> **这些针对同一实体的操作请求，我们可以将它们映射到同一个 `MultiActionController` 进行处理。**

> [!info] 建议复习原书图表：第 473 页 - 图 24-7 操作员组权限管理实现流程概略
> 核心结论：点击后台管理画面相应链接发起 Web 请求之后，我们将**操作员组管理相关的 Web 请求全部交由 `MultiActionController` 来处理**。
> - `MultiActionController` 的**默认处理方法为 `list`**，即罗列当前系统中与组相关的信息列表。这时，我们进入了 `groupAdmin.jsp` 渲染的视图画面。
> - 该画面有**创建、更新和删除三个提交按钮**，分别对应操作员组的创建、更新以及删除操作。**任何一个提交按钮触发的表单提交，都将再次映射给我们的 `MultiActionController` 处理**——它将根据提交的参数来决定调用哪个方法进行处理工作。
> - 总之，到目前为止，**不管是最初的 list 请求还是之后整个表单的提交（存在三种提交分支情况），最终处理都是经由 `MultiActionController` 进行的**。`MultiActionController` 对逻辑相近的一组 Web 请求进行管理的特点在这里彰显无遗。
> - `MultiActionController` 的不同处理方法执行之后，会根据当前场景将处理流程**重定向到后继不同的分支流程**上，比如，创建或者更新处理请求最终将被导向相应的表单页面进行后继操作——而这已经超出 `MultiActionController` 的处理范围（属于稍后 `SimpleFormController` 的处理范围）了。

**（1）构建业务层支持（p473）** —— 只要达成「需要一个 `IGroupAdminService` 和 `IGroupAdminService` 的实现类」这样的共识即可，如何将它们添加到相应的顶层 `WebApplicationContext` 就不必多提了。

**（2）构建 `MultiActionController`（p474）**

使用 `MultiActionController` 进行一组 Web 请求的处理有**两种实现方式**：

| 方式 | 特点 |
|---|---|
| **① 继承 `MultiActionController`** | — |
| **② 为 `MultiActionController` 提供一个委派对象** | 好处在于，**委派对象不需要继承任何父类或者接口**，可以说是「干净利落，无牵无挂」。所以我们就用它了 |

我们初步决定使用 `ParameterMethodNameResolver` 对请求方法进行映射，具体来说，就是为 **`methodParamNames`** 指定 `create`、`update` 和 `delete` 作为要映射的参数，同时以 **`list`** 作为默认的方法：

```xml
<bean id="methodNameResolver"
      class="org.springframework.web.servlet.mvc.multiaction.ParameterMethodNameResolver">
    <property name="methodParamNames" value="create,update,delete"/>
    <property name="defaultMethodName" value="list"/>
</bean>
```

```java
// 代码清单 24-8  GroupAdminDelegate 委派对象定义代码摘录
public class GroupAdminDelegate {
    private IGroupAdminService groupAdminService;
    private String listViewName;
    private String createViewName;
    private String updateViewName;
    private String deleteSuccessViewName;

    public ModelAndView list(HttpServletRequest request, HttpServletResponse response)
        throws Exception
    {
        List<AdminGroup> groups = getGroupAdminService().getAvailableGroups();
        ModelAndView mav = new ModelAndView(getListViewName());
        mav.addObject("groups", groups);
        return mav;
    }

    public ModelAndView create(HttpServletRequest request, HttpServletResponse response)
        throws Exception
    {
        return new ModelAndView(getCreateViewName());
    }

    public ModelAndView delete(HttpServletRequest request, HttpServletResponse response,
        AdminGroup group) throws Exception
    {
        getGroupAdminService().deleteGroup(group);
        ModelAndView mav = new ModelAndView(getDeleteSuccessViewName());
        return mav;
    }

    public ModelAndView update(HttpServletRequest request, HttpServletResponse response,
        AdminGroup group) throws Exception
    {
        return new ModelAndView(getUpdateViewName(), "groupName", group.getGroupName());
    }

    // getter&setter 方法定义等
}
```

> [!warning] 原书说明
> 为了突出重点，整个 `GroupAdminDelegate` 的实现**忽略了部分细节上的东西**，比如异常的处理，以及相应情况下的视图跳转等。你在实现真实环境下的 `MultiActionController` 逻辑的时候，应该将这些逻辑添加进去，比如，**直接使用 `MultiActionController` 可以定义异常处理方法的能力（custom exception handler method）**。

有了 `MultiActionController` 使用的委派对象实现和 `MethodNameResolver`，我们就能够在 `WebApplicationContext` 中为操作员组权限管理相关的 Web 请求提供可用的 `MultiActionController` 了：

```xml
<!-- 代码清单 24-9  MultiActionController 相关配置代码示例 -->
<bean name="/groupAdmin.do"
      class="org.springframework.web.servlet.mvc.multiaction.MultiActionController">
    <property name="delegate" ref="groupAdminDelegate"/>
    <property name="methodNameResolver" ref="methodNameResolver"/>
</bean>

<bean id="methodNameResolver"
      class="org.springframework.web.servlet.mvc.multiaction.ParameterMethodNameResolver">
    <property name="methodParamNames" value="create,update,delete"/>
    <property name="defaultMethodName" value="list"></property>
</bean>

<bean id="groupAdminDelegate" class="cn.spring21.simplefx.controllers.GroupAdminDelegate">
    <property name="groupAdminService" ref="groupAdminService"/>
    <property name="listViewName" value="groupAdmin"/>
    <property name="createViewName" value="redirect:createGroup.do"/>
    <property name="updateViewName" value="redirect:updateGroup.do"/>
    <property name="deleteSuccessViewName" value="redirect:groupAdmin.do"/>
</bean>
```

> [!note] 通过 `MultiActionController` 的 **`delegate` 属性**，我们指定了它要使用的委派对象。**`MultiActionController` 内部将使用反射机制调用相应 `MethodNameResolver` 所返回的处理方法。**

> [!tip] 重定向前缀
> 指定的逻辑视图名可以添加相应的**前缀（prefix）**，比如 **`redirect:viewName`**，将以**重定向（redirect）** 的形式跳转到相应的视图。有关视图的**转发（forward）和重定向（redirect）**，将在稍后 `ViewResolver` / `View` 部分详细介绍。

**（3）构建组权限管理默认视图（p475）**

默认到 `/groupAdmin.do` 的 Web 请求将被引导到 `groupAdmin.jsp` 模板所渲染的视图画面。在这里，我们将根据情况选择要对操作员组做哪些操作。**但不管具体操作是什么，最终该页面提交的请求将同样由我们的 `MultiActionController` 进行处理。**

```jsp
<!-- 代码清单 24-10  groupAdmin.jsp 视图模板代码示例 -->
<jsp:root version="1.2" xmlns:jsp="http://java.sun.com/JSP/Page"
          xmlns:display="urn:jsptld:http://displaytag.sf.net">
<jsp:directive.page contentType="text/html; charset=UTF8"/>
<jsp:include page="/WEB-INF/jsp/header.jsp" flush="true"/>
<jsp:body>
<form action="groupAdmin.do" method="post">
    <input name="create" type="submit" id="create" value="创建"/>
    <input name="update" type="submit" id="update" value="更新"/>
    <input name="delete" type="submit" id="delete" value="删除"/>
    <display:table name="groups" id="groups">
        <display:column title="选择">
            <input name="groupName" type="radio" value="${group.groupName}"/>
        </display:column>
        <display:column title="组名" property="groupName"></display:column>
    </display:table>
</jsp:body>
</jsp:root>
```

> [!note] 我们使用了 **DisplayTag** 进行了信息列表的输出。希望你能够在该模板的基础上进行完善，以进一步提升用户的体验，比如：如果用户要执行更新/删除操作，应该选取相应的组，否则我们应该给予友好的提示。

> [!warning] `MultiActionController` 的局限（p476）
> `MultiActionController` 可以帮助我们集中管理一组 Web 请求的处理逻辑，但**因为需要通过反射调用相应的处理方法，所以自身也就失去了编译期间检查等好处**。
> 另外，虽然 `MultiActionController` 也提供了数据绑定和数据验证功能，但**并没有在表单的处理上做更多的流程定义**，在允许开发人员有更多的发挥余地的同时，也可能引入风险：
> 1. **滥用 `MultiActionController`**，进而导致同一个 `MultiActionController` 处理的职责过多、体积臃肿而难以维护；
> 2. **表单数据的处理上可能每个开发人员都有一套单独的处理方式**，造成后期维护困难。
>
> **总之，要在合适的场景使用 `MultiActionController`。如果涉及单一复杂的表单交互，尽量使用即将上场的 `SimpleFormController` 进行处理。**

#### 24.2.3 SimpleFormController（p476）

> [!note] 出身
> 作为「规范操作派」当门大弟子，`SimpleFormController` 首先继承了该派「掌门人」**`BaseCommandController`** 的**自动数据绑定**和**通过 `Validator` 的数据验证**功能。
> 不过，`BaseCommandController` 也只传授 `SimpleFormController` 以上两种主要能力，却没有传授打通「经脉之法」。还好，`BaseCommandController` 后继有人！**`AbstractFormController` 在 `BaseCommandController` 的「武功」基础上，发展了一套模板化的 form 处理流程**——至此，**从数据的封装、验证，再到处理流程的模板化，整个规范化体系即告建立完成**，而 **`SimpleFormController`** 以及稍后为各位详细介绍的 **`AbstractWizardFormController`** 从一出生，就被纳入了这套规范化体系。

> [!note] 分工
> - **`SimpleFormController`** 专门面向**单一表单**的处理；
> - **`AbstractWizardFormController`** 则提供**多页面面向导**的交互能力。

**1. 了解数据绑定（p477）**

> [!note] 数据绑定的价值
> 在 Web 应用程序中使用数据绑定的最主要好处就是：**我们再也不用自己通过 `request.getParameter(String)` 方法遍历获取每个请求参数，然后根据需要转型为自己需要的类型了。**
> Spring MVC 提供的数据绑定功能**帮助我们自动提取 `HttpServletRequest` 中的相应参数，然后转型为需要的对象类型**。**我们唯一需要做的，就是为数据绑定提供一个目标对象**——这个目标对象在 Spring 中称为 **Command 对象**（之前说过，它类似于 Struts 1 中 FormBean 的概念）。此后的 Web 处理逻辑**直接同数据绑定完成的 Command 对象打交道即可**。

**指定 Command 对象类型的两种方式**

```xml
<!-- 方式一：通过 commandClass 属性设置 -->
<bean id="commandController" class="...AnySubClassOfBaseCommandControllers">
    <property name="commandClass" value="...Command"/>
</bean>
```

```java
// 方式二：直接在子类的构造方法中设定
public class BindingDemoController extends SimpleFormController {
    public BindingDemoController() {
        setCommandClass(Command.class);
        // 进行其他必要设置
    }
}
```

**那么，Spring MVC 在数据绑定过程中，是如何将请求参数绑定到我们所指定的 Command 对象上的呢？（p477）**

> [!note] 数据绑定的过程可简单概括如下
> **(1)** 在 Web 请求到达之后，Spring MVC 某个框架类将**提取当前 Web 请求中的所有参数名称**，然后遍历它，以获取对应每个参数的值；获取的参数名与参数值通常放入一个值对象（**`PropertyValue`**）中。最终我们将拥有所有需要绑定的参数和参数值的一个集合（Collection）。
> **(2)** 有了即将绑定到目标 Command 对象的数据来源之后，我们即可将这些数据**根据 Command 对象中各个域属性定义的类型进行数据转型**，然后设置到 Command 对象上。

> [!note] 老朋友 `BeanWrapperImpl` 登场（与第一部分呼应）
> 在这个过程中我们将碰到我们的老朋友 **`BeanWrapperImpl`**——还记得 **IoC容器** 讲解内容中 `BeanWrapper` 第一次登场的场景吗？
> ```java
> BeanWrapper beanWrapper = new BeanWrapperImpl(command);
> ```
> `BeanWrapperImpl` 会将 Command 对象纳入自身管理范围，然后**比照参数名与 Command 对象的属性对应关系**，以进行参数值到 Command 对象属性的设置；而**参数值与 Command 对象属性间类型差异性的转换工作，则由 `BeanWrapperImpl` 所依赖的一系列自定义 `PropertyEditor` 负责**。
> 如果 `BeanWrapperImpl` 所使用的默认的 `PropertyEditor` 没有提供对某一种类型的支持，我们也可以添加自定义的 `PropertyEditor`。
> ⚠️ **你可以在 `org.springframework.beans.PropertyEditorRegistrySupport` 的代码中发现所有默认注册的 `PropertyEditor` 类型。**

**参数名称与 Command 对象属性之间的对应关系如何确定？**

```java
// 代码清单 24-11  Command 对象相关定义类代码示例
public class CustomerMetadata
{
    private String address;
    private String zipCode;
    private List<PhoneNumber> phoneNumbers = new ArrayList<PhoneNumber>();

    public CustomerMetadata() {
        phoneNumbers.add(new PhoneNumber());
    }
    // getter 和 setter 方法定义
}

public class PhoneNumber {
    private String areaCode;
    private String number;
    public String getAreaCode() { return areaCode; }
    public void setAreaCode(String areaCode) { this.areaCode = areaCode; }
    public String getNumber() { return number; }
    public void setNumber(String number) { this.number = number; }
    // toString() 等方法定义
}
```

那么，为了能够让请求参数对应到 Command 对象的相应属性，我们需要按照如下格式定义可能发送的参数名称：

```html
<input type="text" name="address"/>
<input type="text" name="zipCode"/>
<input type="text" name="phoneNumbers[0].number"/>
```

> [!note] 规则：**参数的名称对应 Command 对象的属性名称。** 对于**嵌套的集合类型**，Spring MVC 还允许使用类似于 **JSTL** 和 **OGNL（Object-Graph Navigation Language）** 的语法来定义简单的表达式，例如 `phoneNumbers[0].number`。

**表 24-1 部分表达式实例（p479）**

| 表达式 | 说明 |
|---|---|
| `mapping[key].number`<br>`mapping['key'].number`<br>`mapping["key"].number` | 对于 **Map 类型**的集合，`[]` 运算符（请允许我这么说）可以通过**三种形式**指定的 key 匹配 Command 对象中 Map 类型集合对应的元素 |
| `list[0].number`<br>`array[1].number`<br>`list['1'].number` | 与 Map 类型对应的表达式中的 `[]` 运算符所接受的参数不同，对于 **List 或者 Array 类型**的集合，`[]` 运算符现在接受的是**索引值（index）** 而不是 key |

> [!warning] 嵌套表达式的陷阱（重要）
> 只要我们按照以上规则指定合适的参数名称，`BaseCommandController` 及其子类就可以保证这些参数的参数值将被正确地绑定到 Command 对象及其嵌套对象上。
> **不过，在使用嵌套表达式的时候，需要注意：必须保证中间环节对象不能为空。**
> 如果我们**在构造 `CustomerMetadata` 的时候不为 `phoneNumbers` 属性添加至少一个元素**的话，那么 `phoneNumbers[0].number` 将抛给你「亲切的」 **`NullPointerException`**——因为这个时候你的 `phoneNumbers` 列表中根本就不存在第一个元素（`phoneNumbers[0] == null`），何来 `null.setNumber(...)` 之理呢？
>
> ⚠️ 有关绑定的参数表达式与 Command 对象属性之间的设置，可以进一步参照 Spring 参考文档的 **"Bean manipulation and the BeanWrapper"** 内容。

> [!note] 封装形式
> 从参数获取到参数转型并绑定到 Command 对象，这整个流程最终以 **`org.springframework.web.bind.ServletRequestDataBinder`** 的形式进行了封装。该类常见使用代码如下所示：

```java
CustomerMetadata customerMetadata = new CustomerMetadata();
ServletRequestDataBinder dataBinder = new ServletRequestDataBinder(customerMetadata);
// 如果必要的话，可以先进行 dataBinder.registerCustomEditor(...)
dataBinder.bind(request);
Errors errors = binder.getErrors();
```

> [!note] 当然，我们不用自己去写这些几乎固定套路的代码——**`BaseCommandController` 及其子类将负责调用该类完成整个绑定过程，并返回已经绑定数据的 Command 对象**。而之后，我们只需要使用数据绑定完成的 Command 对象进行后继处理就行了，比如，即刻对 Command 对象绑定后的数据进行数据验证工作。

**2. Spring 框架数据验证简介（p479）**

> [!note] 适用范围
> Spring 框架提供的数据验证支持**并不只局限于 Spring MVC 内部使用**——从数据验证类所在的包名就能看出来，即 **`org.springframework.validation`**。只要愿意，我们完全可以在独立运行的应用程序中使用 Spring 的数据验证功能。

**核心类：`Validator` 与 `Errors`**

- **`org.springframework.validation.Validator`** —— **负责实现具体的验证逻辑**；
- **`org.springframework.validation.Errors`** —— **负责承载验证过程中出现的错误信息**；
- 二者之间的纽带则是 `Validator` 接口定义的主要验证方法 **`validate(target, errors)`**。

```java
public interface Validator {
    boolean supports(Class clazz);
    void validate(Object target, Errors errors);
}
```

> [!note] `supports(Class)` 的作用
> `Validator` 具体实现类可以在执行验证逻辑的过程中，**随时将验证中的错误信息添加到通过方法参数传入的 `Errors` 对象内**，这样验证逻辑执行完成之后，我们就可通过 `Errors` 检索验证结果啦！
> 至于 `Validator` 接口中的 **`supports(Class)`** 方法定义，是为了**进一步限定 `Validator` 实现类的职责**。除非你想压缩「人力成本」，把所有的数据验证工作全都交给一个 `Validator` 实现类去做——不过，那样的话这个 `Validator` 就惨了！

```java
// 代码清单 24-12  CustomerMetadata 相关的 Validator 实现类代码示例
public class CustomerMetaDataValidator implements Validator {
    private PhoneNumberValidator phoneNumberValidator;

    public CustomerMetaDataValidator(PhoneNumberValidator phoneNumberValidator) {
        this.phoneNumberValidator = phoneNumberValidator;
    }

    public boolean supports(Class clazz) {
        return ClassUtils.isAssignable(clazz, CustomerMetadata.class);
    }

    public void validate(Object target, Errors errors) {
        CustomerMetadata customerMetadata = (CustomerMetadata) target;
        ValidationUtils.rejectIfEmpty(errors, "address", "address.empty");
        ValidationUtils.rejectIfEmpty(errors, "zipCode", "zipcode.empty");

        List<PhoneNumber> phoneNumbers = customerMetadata.getPhoneNumbers();
        if (CollectionUtils.isNotEmpty(phoneNumbers)) {
            for (int i = 0, size = phoneNumbers.size(); i < size; i++) {
                PhoneNumber phone = (PhoneNumber) phoneNumbers.get(i);
                errors.pushNestedPath("phoneNumbers[" + i + "]");
                ValidationUtils.invokeValidator(phoneNumberValidator, phone, errors);
                errors.popNestedPath();
            }
        }
    }
}

public class PhoneNumberValidator implements Validator {
    public boolean supports(Class clazz) {
        return ClassUtils.isAssignable(clazz, PhoneNumber.class);
    }
    public void validate(Object target, Errors errors) {
        PhoneNumber phoneNumber = (PhoneNumber) target;
        if (phoneNumber == null) {
            errors.reject("errorCodes.phoneNumber.is.null");
            return;
        }
        if (!StringUtils.isNumeric(phoneNumber.getAreaCode()))
            errors.rejectValue("areaCode", "areaCode.not.numeric", "areaCode can't be empty!");
        if (!StringUtils.isNumeric(phoneNumber.getNumber()))
            errors.rejectValue("number", "phoneNumber.not.numeric");
    }
}
```

> [!note] 关于两个 Validator 的解读（p480）
> **当然，也可以将 `CustomerMetadata` 所特有的 `PhoneNumber` 的验证逻辑一并合在 `CustomerMetaDataValidator` 中实现。不过，为了能够各司其职，还是为 `PhoneNumber` 的验证逻辑提供一个单独可复用的 `Validator` 实现比较合适。**

**（1）`PhoneNumberValidator` 中需要关注的地方**

我们之所以先从 `PhoneNumberValidator` 开始，是因为这个 `Validator` 实现比较单纯，可以演示通常的 `Validator` 实现场景。
**一个 `Validator` 实现类，首先应该通过 `supports(Class)` 方法界定自身负责的验证范围，然后才是具体的验证逻辑。「细化社会分工」，这很重要！**

> [!note] 两种错误类型（核心考点）
> 具体的验证逻辑通常针对**两种数据实体**：一种就是**被验证对象本身**，另一种就是**被验证对象的相应属性**。
> - 如果**被验证对象本身**都不能通过验证，那么这种错误我们称之为 **Global Error**。这时，我们使用 `Errors` 的 **`reject(String, ...)`** 这组方法，向 `Errors` 中添加相应的错误信息。
> - 如果**被验证对象的某个属性域**不能够通过验证，那么我们称这种错误为 **Field Error**。这时，我们要使用 `Errors` 的 **`rejectValue(String, String, ...)`** 这组方法向 `Errors` 中添加相应的错误信息。
>
> **两个方法的差别**：`reject(String, ...)` 方法**第一个参数是错误信息对应的 errorCode**；而 `rejectValue(String, String, ...)` 方法**第一个参数是未能通过验证的属性域的名称，第二个参数才是对应错误信息的 errorCode**。

```java
errors.reject(errorCode);                    // Global Error with Type of ObjectError
errors.rejectValue(field, errorCode, ...);   // Field Error with Type of FieldError
```

**（2）`CustomerMetaDataValidator` 中有两个比较重要的点（p481）**

> [!note] ① `ValidationUtils.rejectIfEmpty(...)`
> 对于不能通过数据验证逻辑的属性域，最基本的做法是通过 `Errors` 对象的 `rejectValue(String, String, ...)` 方法将其信息添加到 `Errors` 对象。
> 不过，**如果对应某个对象域的验证仅限于「是否为空」这样的逻辑的话**，我们也可以使用 **`ValidationUtils`** 这个工具类所提供的一组 **`rejectIfEmpty(...)`** 方法来达到同样的目的。这也就是我们在验证 `CustomerMetadata` 对象的 `address` 和 `zipCode` 两个对象域的时候使用 `ValidationUtils` 的原因。

> [!warning] ② 嵌套属性域验证必须用 `pushNestedPath` / `popNestedPath`（重要考点）
> 如果要对当前对象的**嵌套属性域**进行验证，我们需要在调用对应嵌套对象的 `Validator` 实现类之前，调用 `Errors` 的 **`pushNestedPath(String path)`** 方法来明确当前被验证对象的**上下文路径**，并且在调用之后，通过 **`popNestedPath()`** 恢复之前的上下文路径。
> **否则**，当 `Errors` 对象绑定对应嵌套对象属性的错误信息的时候，会**认为该属性是上层目标对象上的属性**，这时就会出现绑定上的异常了。
>
> **具体推演**：如果我们不使用 `pushNestedPath(String path)` 方法，`Errors` 在记录 `number` 对应的错误信息的时候，同时需要记录对应该属性的值，那么它就会根据当前属性域对应的表达式到 Command 对象上获取。可是当它根据 `number` 到 `CustomerMetadata` 上查找的时候，就会发现，根本就找不到 `CustomerMetadata` 上有一个叫做 `number` 的属性域，自然就会抛出异常。
> **可是**，如果在此之前我们通过 `pushNestedPath(String path)` 方法改变 `Errors` 注册属性域错误信息所使用的上下文路径（比如变成 `phoneNumber[0]`），那么当 `Errors` 注册 `number` 对应的错误信息的时候，就会以 **`phoneNumber[0].number`** 到 `CustomerMetadata` 获取对应的属性值。现在，自然就没有问题了。

> [!note] 基本上，实现一个 `Validator` 要注意的地方也就这些了。我想，了解了以上这些实现细节之后，让你再去实现任意一个 `Validator`，你应该不会「手软」了吧！

**调用 `Validator` 执行验证的普通场景（p482）**

```java
// 代码清单 24-13  调用具体 Validator 实现类执行数据验证逻辑的代码示例
CustomerMetaDataValidator validator = new CustomerMetaDataValidator(new PhoneNumberValidator());
CustomerMetadata md = new CustomerMetadata();
// 为 Command 对象设置测试数据
BindException errors = new BindException(md, "customerMd");
ValidationUtils.invokeValidator(validator, md, errors);
assertTrue(errors.hasErrors());
Map map = errors.getBindingResult().getModel();
BindingResult result = (BindingResult)map.get("org.springframework.validation.BindingResult.customerMd");
// 遍历 BindingResult 以取得可用的错误信息
```

> [!note] 我们只需要构造一个具体的 Command 对象实例（`CustomerMetadata`）以及一个 `Errors` 实例（`BindException`），然后通过 `ValidationUtils` 调用对应的 `Validator` 实现类（不使用 `ValidationUtils` 直接调用 `Validator` 的 `validate()` 方法也一样）。调用完成之后，即数据验证完成，如果存在验证错误（可以通过 `errors.hasErrors()` 获知），我们可以遍历之前传入的 `errors` 以获取相应的错误信息，然后根据具体应用程序的场景做后继处理。

**在 Spring MVC 中如何挂接 `Validator`？（p482）**

在 Spring MVC 中，以上 `Validator` 实现类的执行以及后继错误信息的处理，**将由 `BaseCommandController` 或者其子类接管**。我们通常不需要操心这些细节，**唯一需要我们做的是，通过相应的 setter 方法，为 `BaseCommandController` 或者其子类（比如前面的 `SimpleFormController`）提供需要使用的 `Validator` 实现**：

```xml
<bean id="commandController" class="...SubClassOfBaseCommandController">
    <property name="validators">
        <list>
            <ref bean="validator1"/>
            <ref bean="validator2"/>
            ...
        </list>
    </property>
</bean>
```

> [!tip] 声明式数据验证
> 在实际的项目开发过程中，除了使用以上编程方式实现数据验证工作，我们还可以借助于 **Commons Validator**（http://commons.apache.org/validator/）或者 **Valang**（http://opensource.atlassian.com/confluence/spring/display/MODULES/Using+Valang+validator）实现**声明式的数据验证**。详细内容可以参考《Expert Spring MVC and Web Flow》一书，其中对使用 Valang 进行声明式数据验证进行了详尽的介绍。

**3. 深入表单（form）处理流程（p483）**

> [!note] 重要性
> `SimpleFormController` 及其父类 `AbstractFormController` 最主要的一个特点就是**对表单的处理流程进行了统一**。可以毫不夸张地说，**只要掌握了 `AbstractFormController` 以及其子类的表单处理流程，我们就基本掌握了整个本派（当然指的是「规范操作派」）武功之精髓。**

- **`AbstractFormController` 以模板方法模式从顶层界定了主体上的流程处理逻辑**，而处理流程中某一特定的动作则留给其子类 `SimpleFormController`（以及 `AbstractWizardFormController`）实现。
- 但以模板方法模式实现的整个流程控制，**并非真得就像「模板」所听起来那样的死板**——我们可以通过**覆写其中的某些方法**以添加自定义的行为逻辑，体现了整个流程的可扩展性和灵活性。

> [!info] 建议复习原书图表：第 483 页 - 图 24-9 `SimpleFormController` 处理流程图
> 核心结论：整个流程被 `isFormSubmission(request)` 的判定结果划分为**「表单显示阶段」** 与**「处理表单提交阶段」** 两个逻辑处理区段。
> （图中所有像 `formBackingObject()` 方法那样**下面加横线的方法，都是可以覆写以添加自定义行为的地方**——这是 `SimpleFormController` 为我们提供的扩展点。）

**判定入口：`isFormSubmission(request)`**

在 Web 请求到达 `SimpleFormController` 之后，它将首先通过方法 `isFormSubmission(request)` 判明当前请求是否为表单提交请求：

```java
protected boolean isFormSubmission(HttpServletRequest request) {
    return "POST".equals(request.getMethod());
}
```

> [!note] **也就是说，只要是以 POST 形式发送的 Web 请求，`SimpleFormController` 将认为当前 Web 请求即为表单提交。我们可以通过覆写该方法以改变默认的判定标准。**

---

**表单显示阶段流程分析（p484）**

**（1）创建或者获取表单对应的 Backing Object**

> [!note] 名词解释
> 我也不知道为什么将该对象叫做 **formBackingObject**——**实际上它就是对应绑定表单数据的 Command 对象**。不过，我想我们只要知道这个对象干什么的就可以了，没有必要在名字上深究。

- 此时 **`formBackingObject()`** 方法将**默认通过反射实例化**我们为 `SimpleFormController` 指定的 Command 对象实例。
- 对于像「新添加某个实体到系统数据库」这样的场景来说，`formBackingObject()` 方法的默认行为就足够了——**对于之前不存在的实体，添加到系统之前，它本来就是一个「空白」对象嘛！**
- **但是某些时候 `formBackingObject()` 的默认行为不能符合当前场景需求**。比如，如果我要**更新一个实体的信息**，那么在为用户显示表单的时候，**就应该将要更新的实体的数据加载到表单中**，以便用户在原有数据的基础上进行更改。这时，我们就需要**覆写 `formBackingObject()` 方法**，改为自己管理 Form Backing Object 的初始化（比如从数据库中加载数据到将要返回给表单显示的 Form Backing Object 中）。

**（2）初始化 `DataBinder`**

因为 `BaseCommandController` 门下所有门徒都采用将请求参数绑定到 Command 对象的处理方式（这当然也包括 `SimpleFormController`），所以我们就得在执行请求参数到 Command 对象的数据绑定之前，**初始化一个可用的 `DataBinder` 实例**——具体点儿说，就是我们在 24.2.3 节第 1 小节所介绍的 **`ServletRequestDataBinder`**。

在有了一个可用的 `ServletRequestDataBinder` 之后，我们可以对其进行定制，比如**添加自定义的 `PropertyEditor` 以支持某些特殊数据类型的数据绑定**，或者**排除某些不想绑定的请求参数**。这些定制行为可以通过覆写 **`initBinder(...)`** 方法引入：

```java
@Override
protected void initBinder(HttpServletRequest request, ServletRequestDataBinder binder) throws Exception {
    PropertyEditor propertyEditor = ...;
    binder.registerCustomEditor(SpecialClass.class, propertyEditor);
    binder.setDisallowedFields(new String[]{"parameter1", "parameter2"});
}
```

> [!note] `ServletRequestDataBinder` 准备完毕之后，就可以随时用于数据绑定操作了。

**（3）执行数据绑定（p485）**

> [!note] **这一步只有在 `bindOnNewForm` 属性被设置为 `true` 的情况下才会触发执行。**
> **`bindOnNewForm` 默认值是 `false`**，所以，通常情况下是不会在显示表单之前执行任何绑定操作的。
> **但是**，如果针对 `SimpleFormController` 发起的**初次请求中存在某些参数，并且我们想将它们绑定到创建好的 Command 对象**，那么就可以在 `SimpleFormController` 的构造方法或者 bean 定义上设置 **`bindOnNewForm` 为 `true`**，剩下的事情就交给 `SimpleFormController` 去管了。

```java
// 代码清单 24-14  bindOnNewForm 属性设置代码示例
public class YourFormController extends SimpleFormController
{
    public YourFormController()
    {
        setBindOnNewForm(true);
        // ...其他设置，如 setCommandClass(...)
    }
}
```

```xml
<!-- 或者 -->
<bean id="..." class="...YourFormController">
    <property name="bindOnNewForm" value="true"/>
</bean>
```

> [!note] 在将 `bindOnNewForm` 设置为 `true` 触发了数据绑定操作之后，`ServletRequestDataBinder` 的 **`bind(request)`** 方法将被调用，从而完成要求的数据绑定。之后，如果我们想对绑定后的 Command 对象做进一步的定制，可以覆写 **`onBindOnNewForm(...)`** 方法以插入自定义逻辑。

**（4）处理表单的显示（p485）**

在最终显示表单页面之前，还有最后一点儿工作要做：

> [!note] ① `sessionForm` 属性
> 如果 `SimpleFormController` 的 **`sessionForm`** 属性被设置为 `true` 的话（实际上是其父类 `AbstractFormController` 定义的该属性），我们会将绑定后的 Command 对象**存入 `HttpSession`**。
> 这样在提交表单之后（也就是「处理表单提交阶段」），可以**重新获取该 Command 对象，而不是又重新生成一个**——那样的话，之前对 Command 对象的数据定制将不复存在。

> [!note] ② `referenceData(...)` —— Form Backing Object 之外的附加数据（p485）
> **Form Backing Object 更多地面向表单的各个字段，与表单中的字段形成双向的绑定关系**（比如 `AdminGroup` 的 `groupName` 属性对应表单中的 `<input name="groupName" type="radio" value="${group.groupName}"/>`）。
> **但某些情况下，表单页面的显示还需要 Form Backing Object 所包含的数据之外的信息**——比如，如果我们的表单中需要提供某种**动态信息的可选择下拉列表**，那么这时可能就需要从数据库中抽取将构建下拉列表所需要的数据。**这种类型的数据信息可以通过覆写 `referenceData(...)` 方法来提供**，`SimpleFormController` 将会把通过 `referenceData(...)` 返回的模型数据**添加到即将返回的 `ModelAndView` 中**。

```java
// 代码清单 24-15  假设下拉列表框显示一年中的 12 个月
@Override
protected Map referenceData(HttpServletRequest request, Object command, Errors errors) throws Exception {
    Map data = new HashMap();
    List<String> months = new ArrayList<String>();
    months.add("January");
    months.add("February");
    // 添加其他月份……
    data.put("months", months);
    return data;
}
```

```jsp
<!-- 代码清单 24-16  使用 referenceData() 方法返回数据的视图模板代码示例 -->
<select name="monthOfCreation">
    <c:forEach var="month" items="${months}">
    <c:choose>
        <c:when test="${month eq monthOfCreation}">
            <option value="${month}" selected="true">${month}</option>
        </c:when>
        <c:otherwise>
            <option value="${month}">${month}</option>
        </c:otherwise>
    </c:choose>
    </c:forEach>
</select>
```

> [!note] 关键区分（高频考点）
> **`referenceData(...)` 所返回的应该是对应要遍历的数据，而我们的 Form Backing Object 中存放的实际上只是遍历的数据中的某个值。**
> 具体到我们的示例就是：视图模板中 **`${monthOfCreation}`** 对应的值，应该**来自我们的 Form Backing Object**；而 **`${months}`** 则**来自 `referenceData(...)` 方法**。
> **总地来说：`referenceData(...)` 是返回可供选择的数据列表，而 Form Backing Object 通常只是保存数据列表中选择后的那个值。** 当然，将这样的数据一并添加到 Form Backing Object 返回也是可以的，但各自的语义也就有些含混了。
> ⚠️ 以上模板代码只是为了演示，实际开发中，直接使用 Spring 提供的标签库（taglib）要方便得多。

> [!note] 收尾
> 在以上准备工作完成之后，`SimpleFormController` 就会将所有这些「搜刮」来的数据一并放到某个 `ModelAndView` 实例中并返回（该 `ModelAndView` 将使用 **`formView`** 属性所指定的逻辑视图名）。剩下会发生什么我想你已经知道了。

---

**处理表单提交阶段的流程分析（p486）**

**（1）获取要绑定的目标对象**

用户提交表单之后，我们首先会判断 `SimpleFormController` 的 **`sessionForm` 属性是否为 `true`**：
- 如果是，我们将**从 `HttpSession` 中获取之前已经存入的 Command 对象**；
- 否则，与「表单显示阶段」一样，**通过 `formBackingObject()` 方法重新生成一个 Command 对象**以备后继数据绑定之用。

> [!note] 实际上，除了做一下简单的条件判断，该步骤与「表单显示阶段」的同一步骤目的是相同的，都是为了能够为后继操作提供一个 Command 对象。

**（2）初始化 `DataBinder`** —— 这一步与「表单显示阶段」同一步骤完全相同。

**（3）执行数据绑定 / 数据验证（p487）**

在用户通过表单提交数据之后，我们需要将这些新的数据绑定到 Command 对象。在绑定的实现上，与「表单显示阶段」同一步骤原理相同，**只不过，绑定完成后为我们提供的扩展点是 `onBind(...)` 方法**——我们可以覆写该方法对绑定后的 Command 对象做进一步的定制。

> [!warning] 与显示表单阶段不同：完成数据绑定之后，还需要对用户提交的数据进行验证
> 否则，非法的数据将有可能危害整个系统的安全。通常，数据验证可以在**两个地方**进行：
> 1. **客户端**——通过客户端脚本（比如 JavaScript）做初步的数据验证。各浏览器对同一脚本的支持存在差异先不提，**最主要的问题是，如果有意，用户可以较易避开客户端通过脚本提供的这段数据验证「安全网」**。
> 2. **服务器端**——所以，我们得在另一个地方拉起最主要的一道数据验证「安全网」。**而我们当前所处的位置就是 `SimpleFormController` 为我们提供的构筑服务器端数据验证「安全网」的地方。**
>
> **数据验证逻辑的执行实际上是不需要我们关心的。** 要实现服务器端数据验证，我们所要做的**只是为 `SimpleFormController` 指定一组用于对当前表单提交的数据进行数据验证的 `Validator` 实现类**就行了——也就是说，**我们是通过配置相应的 `Validator` 来提供具体的数据验证逻辑的**。
>
> 虽然 `Validator` 的调用我们不能干预，但是，**如果需要在数据验证完成后对 Command 对象做一些「手脚」，我们还是有机会的**——通过覆写 **`onBindAndValidate(...)`** 方法，我们可以在继续剩下的逻辑之前插入一些自定义逻辑。

**（4）处理表单提交（p487）**

胜利就在眼前，不过少安毋躁——在允许我们调用相应的业务对象处理最终的数据之前，`SimpleFormController` 还要做进一步的「安检」工作：

> [!note] 安检步骤
> ① **检查数据验证后是否存在验证错误**。如果存在验证错误，它将会把处理流程**导向「显示表单阶段」的最后一步**，也就是说，**重新显示表单页面**。只不过，这时表单页面除了显示最初的数据之外，**还得显示相应的验证错误信息**。
>
> ② **如果没有验证错误，`SimpleFormController` 再检查一下当前 Web 请求是否只是一个 `FormChangeRequest`**——也就是说，当前 Web 请求**只是对表单的数据进行了一些变动，而不是最终的提交**。这时，我们依然不能处理数据，**而是需要将视图重新导向表单的显示页面**，就与刚才出现验证错误时候我们所做的一样。不过，在将流程导向表单页面显示之前，我们可以通过覆写 **`onFormChange()`** 方法添加某些自定义逻辑，比如更改 Command 对象数据状态。
>
> ⚠️ **注意：`SimpleFormController` 的 `isFormChangeRequest(...)` 返回 false，即不支持该类型 Web 请求，我们可以通过覆写该方法以提供自定义的判定标准。**

在以上这些检查通过之后，我们就可以真正地处理表单提交的数据了。`SimpleFormController` 允许我们在如下两个方面提供表单数据的处理逻辑实现：

| 方式 | 说明 |
|---|---|
| **① 覆写 `doSubmitAction(Object command)`** | 添加针对当前表单数据的处理逻辑，**最常见的就是直接调用相应的服务对象**。`doSubmitAction(command)` 方法执行之后，`SimpleFormController` 将构建一个 `ModelAndView`，**将视图导向 `successView` 属性所指定的视图** |
| **② 直接覆写 `onSubmit(...)`** | **实际上，`doSubmitAction(command)` 只是 `onSubmit(...)` 方法所公开的一个回调方法**——当前者执行完毕之后，**是由 `onSubmit(...)` 来构建相应的 `ModelAndView` 以「打扫战场」的**。所以，如果感觉 `doSubmitAction(command)` 方法不能为我们提供更大的发挥余地，我们完全可以直接覆写 `onSubmit(...)` 方法来实现具体的处理逻辑，只不过**在最后要自己构建一个 `ModelAndView` 并返回**。当然，通常情况下，直接覆写 `doSubmitAction(command)` 方法应该就足够了 |

> [!warning] 注意：`SimpleFormController` 提供了**重载的 `onSubmit(...)` 方法**，我们可以根据需要选择覆写哪个。
> 在视图被导向 `successView` 属性所指定的页面之后，我们的表单处理流程就算结束了。

> [!tip] 作者的安慰（p488）
> 整个流程处理逻辑看起来可能很复杂，让人有些望而却步。**但实际上，要实现一个 `SimpleFormController` 以处理与表单的交互很简单**——通常也就是设置一下要绑定的 Command 对象，然后覆写一下 `doSubmitAction(command)` 方法即可。至于其他，像是否要添加 `Validator`、是否要将 Command 对象存入 session，以及要不要在表单显示之前就进行数据绑定之类的逻辑，**完全可以根据应用程序的需求进行添加**。

```java
// 代码清单 24-17  最简单的 SimpleFormController 实现类代码示例
public class HelloWorldFormController extends SimpleFormController {
    public HelloWorldFormController(){
        setCommandClass(YourCommandObject.class);
        setCommandName("optional");
    }
    @Override
    protected void doSubmitAction(Object command) throws Exception {
        System.out.println("Hello, we have got a command to process:" + command.toString());
    }
}
```

> [!note] 当然，HelloWorld 通常只是一个玩具，还是让我带你进入更真实一些的世界吧！

**4. `SimpleFormController` 应用演示（p488）**

书接上回：我们为了演示 `MultiActionController` 的使用而引入了操作员组管理的处理场景，当时虽然给出了整个的流程，但只对使用 `MultiActionController` 实现的部分进行了介绍。现在我们要完成图 24-7 中整个流程图的**后半部分**实现。

> [!note] 场景
> 在用户通过组管理画面 `groupAdmin.jsp` 提交「添加新操作员组」或者「更新某个操作员组」的请求之后，`MultiActionController` 实现会将这两种请求**转发给后继的 Controller 进行处理**。正如我们所看到的那样，不管是要添加数据还是要更新数据，**都需要首先为用户提供一个表单页面，然后再对用户通过表单提交的数据进行处理**。这里所谓的后继 Controller，**通过继承 `SimpleFormController` 来实现是最为合适的方式**。

**添加新的操作员组实现流程（p488）**

> [!info] 建议复习原书图表：第 489 页 - 图 24-10 添加新操作员组的视图页面
> 核心结论：页面包含「组名」输入框，以及一张权限表（行：SWAP 设定 / SWAP 历史记录 / Order 管理 / 资金管理；列：读取 / 更新），底部有「描述」文本域与「创建」按钮。
> **虽然组名是区分各个组的主要标志，但本质上来说，各个组之间的本质差别则是每个组所持有的权限。我们添加新组也好，更新旧组也好，说白了，是对每个组所持有的权限进行操作。**

**（1）业务层逻辑说明（p489）**

新建组的时候会有一套**默认的权限序列**供我们选择，这些默认的权限序列需要通过某个服务对象取得。所以，除了之前的 `IGroupAdminService` 及其实现类之外，现在还得提供一个 **`IAuthorityService`** 以及它的实现类：

```java
// 代码清单 24-18  IAuthorityService 及其实现类定义代码
public interface IAuthorityService
{
    List<AuthorityRule> getAvailableAuthorityRules();
}

public class MockAuthorityService implements IAuthorityService
{
    public List<AuthorityRule> getAvailableAuthorityRules() {
        List<AuthorityRule> rules = new ArrayList<AuthorityRule>();
        AuthorityRule swapSettingRule = new AuthorityRule();
        swapSettingRule.setId(1L);
        swapSettingRule.setAuthorityName("SWAP设定");
        rules.add(swapSettingRule);
        AuthorityRule swapHistoryMgtRule = new AuthorityRule();
        swapHistoryMgtRule.setAuthorityName("SWAP历史记录");
        swapHistoryMgtRule.setId(2L);
        rules.add(swapHistoryMgtRule);
        AuthorityRule orderMgtRule = new AuthorityRule();
        orderMgtRule.setAuthorityName("Order管理");
        orderMgtRule.setId(3L);
        rules.add(orderMgtRule);
        AuthorityRule cashflowMgtRule = new AuthorityRule();
        cashflowMgtRule.setAuthorityName("资金管理");
        cashflowMgtRule.setId(4L);
        rules.add(cashflowMgtRule);
        return rules;
    }
}
```

> [!note] 实际系统中，我们可能需要从数据库提取相应数据，以具体的实现类来替换掉当前提供的模拟数据实现类 `MockAuthorityService`。

**（2）构建处理请求的 `SimpleFormController` 实现类（p490）**

```java
// 代码清单 24-19  GroupCreateController 定义代码
public class GroupCreateController extends SimpleFormController
{
    private IGroupAdminService groupAdminService;
    private IAuthorityService authorityService;

    public GroupCreateController()
    {
        setCommandClass(AdminGroup.class);
        setCommandName("adminGroup");
    }

    @Override
    protected Object formBackingObject(HttpServletRequest request)
        throws Exception {
        AdminGroup group = new AdminGroup();
        List<AuthorityRule> rules = getAuthorityService().getAvailableAuthorityRules();
        group.setRules(rules);
        return group;
    }

    @Override
    protected void doSubmitAction(Object command) throws Exception {
        getGroupAdminService().createGroup((AdminGroup)command);
    }

    // getter&setter 方法定义
}
```

> [!note] 该实现可能需要关注的点（p490）
> ① **在构造方法内**，我们通过 **`setCommandClass(...)`** 方法为 `GroupCreateController` 指定了将要使用的 Command 对象的类型，并且通过 **`setCommandName(...)`** 方法重新设置了 `GroupCreateController` 对应使用的 Command 对象的名称——**视图模板将会根据该名称绑定 Command 对象数据到表单**。
> ⚠️ `setCommandName(...)` 的调用**并非必须的**，如果不明确设置 Command 名称的话，**`getCommandName()` 的值为 `"command"`**，也就是说，默认情况下，我们可以在视图中使用 `${command.property}` 的形式访问 Command 对象的属性值。
>
> ② **我们覆写了 `formBackingObject(...)` 方法**。默认的 `formBackingObject(...)` 只是通过反射初始化了一个「空白」的 Command 对象。在我们的场景中，这样的行为是不够的——**即使是新建组，我们也需要提供一组默认的权限供新建组时候选择**。所以，我们通过覆写 `formBackingObject()` 方法来自定义 Command 对象的初始化，在实例化 Command 对象的基础上，同时为其添加了附加数据，即默认的权限序列。
>
> ③ **在组建立成功之后**，我们就会重新将视图导向最初的操作员组信息列表视图（`groupAdmin.jsp`），并不需要传递多余的数据。所以，我们只需要覆写 **`doSubmitAction(command)`** 方法来处理表单提交的数据即可。

`GroupCreateController` 实现完成之后，需要将它添加到 `WebApplicationContext` 中，以便提供相应依赖的注入以及进一步细化对象配置：

```xml
<bean name="/createGroup.do"
      class="cn.spring21.simplefx.controllers.GroupCreateController">
    <property name="groupAdminService" ref="groupAdminService"/>
    <property name="authorityService" ref="authorityService"/>
    <property name="validator" ref="adminGroupValidator"/>
    <property name="formView" value="createGroup"/>
    <property name="successView" value="redirect:groupAdmin.do"/>
</bean>
```

> [!note] 属性分类（p491）
> - `groupAdminService` 和 `authorityService` 两个属性分别对应当前 Controller 实现所依赖的服务对象，它们随着应用和流程不同而变化。
> - 而 **`validator`（或者 `validators`）、`formView` 和 `successView` 属性则是每个 `SimpleFormController` 实现类都应该提供的**，尤其是 **`formView` 和 `successView`**——`SimpleFormController` 最终将根据这两个属性把视图导向表单页面以及表单处理成功后的页面。

```java
public class AdminGroupValidator implements Validator {
    public boolean supports(Class clazz) {
        return ClassUtils.isAssignable(clazz, AdminGroup.class);
    }
    public void validate(Object target, Errors errors) {
        ValidationUtils.rejectIfEmptyOrWhitespace(errors, "groupName", "group.name.empty");
    }
}
```

> [!note] 我们的验证逻辑很简单，只是不允许新建组的组名为空而已。
> **为了能够获取数据验证失败后的确切的错误信息**，我们得在应用的**顶层 `WebApplicationContext`** 中定义一个 `MessageSource` 实现，**名称为 `messageSource`**。这样，当需要显示错误信息的时候，在根据验证结果显示错误信息的代码中，就可以根据 `Errors` 中的错误码（error Code）从 `WebApplicationContext` 中获取具体的错误信息了：

```xml
<bean id="messageSource" class="org.springframework.context.support.ResourceBundleMessageSource">
    <property name="basename" value="messages"></property>
</bean>
```

> [!tip] 关于 `MessageSource` 的更多信息可以回顾本书第二部分的相关内容（**IoC容器** 的国际化支持）。

**（3）构建视图（p491）**

```jsp
<!-- 代码清单 24-20  对应的 JSP 视图模板代码示例 -->
<jsp:root version="1.2" xmlns:jsp="http://java.sun.com/JSP/Page"
          xmlns:display="urn:jsptld:http://displaytag.sf.net"
          xmlns:c="urn:jsptld:http://java.sun.com/jsp/jstl/core"
          xmlns:form="urn:jsptld:http://www.springframework.org/tags/form">
<jsp:directive.page contentType="text/html; charset=UTF8"/>
<jsp:include page="/WEB-INF/jsp/header.jsp" flush="true"/>
<jsp:body>
<form:form commandName="adminGroup">
    <form:errors path="*"></form:errors><br/>
    组名：<form:input path="groupName"/>
    <input type="submit" value="创建" name="create"/><br/>
    <display:table name="adminGroup.rules" id="row">
        <display:column property="authorityName" title="权限"></display:column>
        <display:column title="读取">
            <form:checkbox path="rules[${row_rowNum-1}].canRead"/>
        </display:column>
        <display:column title="更新">
            <form:checkbox path="rules[${row_rowNum-1}].canWrite"/>
        </display:column>
    </display:table>
    描述：<br/>
    <form:textarea path="description" cols="80"/>
</form:form>
</jsp:body>
</jsp:root>
```

> [!note] 我们混杂了 **DisplayTag** 和 **Spring 的 form 标签库（TagLibrary）** 两种标签库进行模板内容的表达。有关它们的使用和更多细节可以参考相应文档，这里就不再赘述了。需要强调如下几点（p492）：
> 1. **因为我们在 `GroupCreateController` 的构造方法中，将 Command 对象的默认名称从 `"command"` 变成了 `"adminGroup"`**，所以使用 Spring 的 form 标签的时候，需要通过 **`commandName`** 明确指定当前对象的名称。
> 2. **不管使用什么标签或者表达式语言（EL，Expression Language）来表达模板内容，如果想让 Spring MVC 帮我们将表单参数自动绑定到 Command 对象，一定要保证表单中的各个元素的 `name` 属性使用了正确的表达式**，例如 `rules[0].canRead` 或者 `rules[0].canWrite`。

**更新现有操作员组信息的实现流程（p492）**

> [!info] 建议复习原书图表：第 492 页 - 图 24-11 更新管理组页面示意图
> 核心结论：更新页面与新建组的页面几乎完全相同，**唯一的区别只是提交按钮的名字从「创建」变成了「更新」**。页面顶部显示组名（如 `AdminGroupOne`），底部有「返回组管理画面」链接。

**（1）构建处理表单的 `SimpleFormController`（p493）**

当用户要更新一个组的信息的时候，他将在现有的「组信息列表」页面选择要更新的组，然后提交更新请求。接收到请求的 `MultiActionController` 将通过**重定向**的方式，将后继流程控制权转交给我们的 `SimpleFormController` 实现类。我们的实现类同样需要知道用户要更新的是哪一个组。所以，在 `MultiActionController` 的实现类 `GroupAdminDelegate` 中，我们将 `groupName` 添加到了返回的 `ModelAndView` 中。这样，重定向之后，发起请求的路径将类似于：

```text
http://host:port/simplefx/updateGroup.do?groupName=AdminGroupOne
```

该路径对应的 Web 请求将被映射给我们的 `SimpleFormController` 处理。

```java
// 代码清单 24-21  GroupUpdateController 定义代码
public class GroupUpdateController extends SimpleFormController {
    private IGroupAdminService groupAdminService;
    private IAuthorityService authorityService;

    public GroupUpdateController()
    {
        setCommandClass(AdminGroup.class);
        setCommandName("adminGroup");
        setSessionForm(true);
        setBindOnNewForm(true);
    }

    @Override
    protected void onBindOnNewForm(HttpServletRequest request, Object command)
        throws Exception {
        AdminGroup group = (AdminGroup) command;
        List<AuthorityRule> rules = getAuthorityRulesFor(group);
        group.setRules(rules);
    }

    @Override
    protected ModelAndView onSubmit(Object command) throws Exception {
        AdminGroup group = (AdminGroup)command;
        getGroupAdminService().updateGroup(group);
        ModelAndView mav = new ModelAndView(getSuccessView());
        mav.addObject("groupName", group.getGroupName());
        return mav;
    }

    // getter 方法、setter 方法以及其他 helper 方法定义
}
```

> [!note] 与 `GroupCreateController` 的差异（p494）
> **① 在构造方法中，我们启用了两个新的属性，即 `sessionForm` 和 `bindOnNewForm`：**
> - 通过 **`setSessionForm(true)`**，我们告知 `GroupUpdateController` 在处理「表单显示」到「表单提交」的整个过程中，**将使用保存到 `HttpSession` 的同一个 Command 对象，而不是每次都新建一个**。
> - 最初发起请求的路径为 `http://host:port/simplefx/updateGroup.do?groupName=AdminGroupOne`，这意味着我们需要获取 `groupName` 参数以确定对哪一个组进行数据更新。过去，我们当然是通过 `request.getParameter("groupName")` 来获取参数值。**但 `SimpleFormController` 的第一个特色就是支持参数到 Command 对象的绑定**，所以，我们通过将 **`bindOnNewForm` 设置为 `true`** 来告知 `GroupUpdateController` **在「显示表单阶段」就进行参数绑定**。
>
> **② 我们覆写了 `onBindOnNewForm(...)` 方法**——该操作与设置 `bindOnNewForm` 属性为 `true` 是**如影随形**的。在参数绑定到 Command 对象之后，我们就得根据绑定到 Command 对象的参数值，**来加载操作员组的原有信息到表单显示**。现在看来，加载原有数据的逻辑也只能在 `onBindOnNewForm()` 方法内添加了。
> **不过，实际上，要达成类似的效果，我们也可以在 `formBackingObject(...)` 中进行**（见代码清单 24-22）——**但在 `formBackingObject()` 中添加加载数据的逻辑，就要自己去处理参数获取等工作。有自动绑定参数的功能放着不用，多少有些违反门规的意思吧！**
>
> **③ 处理最终表单提交请求的时候，我们覆写了 `onSubmit(...)` 方法以取得更大的权限。** 因为像 `GroupCreateController` 那样只覆写一个 `doSubmitAction(...)` 方法在这里是不够的——我们希望在更新成功之后，**依然将视图导向更新页面**。这时，我们就得提供请求参数，以便 `GroupUpdateController` 能够根据这个参数正确显示页面数据。所以，我们得向返回的 `ModelAndView` 中添加参数，而 **`doSubmitAction(...)` 是不公开 `ModelAndView` 给我们的**。

```java
// 代码清单 24-22  通过 formBackingObject(..) 返回初始数据的代码示例
@Override
protected Object formBackingObject(HttpServletRequest request)
    throws Exception {
    AdminGroup group = new AdminGroup();
    String groupName = ServletRequestUtils.getStringParameter(request, "groupName");
    group.setGroupName(groupName);
    List<AuthorityRule> rules = getAuthorityRulesFor(group);
    group.setRules(rules);
    return group;
}
```

```xml
<bean name="/updateGroup.do" class="cn.spring21.simplefx.controllers.GroupUpdateController">
    <property name="groupAdminService" ref="groupAdminService"/>
    <property name="authorityService" ref="authorityService"/>
    <property name="validator" ref="adminGroupValidator"/>
    <property name="formView" value="updateGroup"/>
    <property name="successView" value="redirect:updateGroup.do"/>
</bean>
```

**（2）构建视图（p494）**

```jsp
<!-- 代码清单 24-23  组信息更新页面代码示例 -->
<jsp:root version="1.2" xmlns:jsp="http://java.sun.com/JSP/Page"
          xmlns:display="urn:jsptld:http://displaytag.sf.net"
          xmlns:c="urn:jsptld:http://java.sun.com/jsp/jstl/core"
          xmlns:form="urn:jsptld:http://www.springframework.org/tags/form">
<jsp:directive.page contentType="text/html; charset=UTF8"/>
<jsp:include page="/WEB-INF/jsp/header.jsp" flush="true"/>
<jsp:body>
<form:form commandName="adminGroup" action="updateGroup.do">
    <form:errors path="*"></form:errors><br/>
    组名:<form:input path="groupName" readonly="true"/>
    <input type="submit" value="更新" name="update"/>
    <br/>
    <display:table name="adminGroup.rules" id="row">
        <display:column property="authorityName" title="权限"></display:column>
        <display:column title="读取">
            <form:checkbox path="rules[${row_rowNum-1}].canRead"/>
        </display:column>
        <display:column title="更新">
            <form:checkbox path="rules[${row_rowNum-1}].canWrite"/>
        </display:column>
    </display:table>
    描述:
    <form:textarea path="description" cols="80"/>
</form:form>
<hr/>
<a href="groupAdmin.do">返回组管理画面</a>
</jsp:body>
</jsp:root>
```

> [!warning] 追加一个很容易「丈二和尚摸不着头脑」的问题（p495）
> **问题的关键在于 `<form:form>` 的 `action` 属性。** 如果我们不明确指定该属性的话，**表单将提交到最初 Web 请求发起的路径**。这会造成什么问题呢？
>
> 以我们当前更新组的 Web 请求为例：在 `MultiActionController` 重定向 Web 请求之后，发送到 `GroupUpdateController` 处理的 Web 请求路径对应是 `/simplefx/updateGroup.do?groupName=AdminGroupOne`。表单显示的时候，`GroupUpdateController` 抽取参数绑定到 Command 对象，然后在视图中，`groupName` 的值将被赋予 `<form:input path="groupName" readonly="true"/>`——到这里没有任何问题。
>
> **现在用户提交表单，如果我们没有明确指定 `action` 属性指向何处，那么表单默认提交到发起请求的路径，也就是 `/simplefx/updateGroup.do?groupName=AdminGroupOne`。这样，路径中存在一个 `groupName` 参数，表单中也存在一个 `groupName` 参数**（`<form:input path="groupName" readonly="true"/>` 也将以 `groupName` 为参数名被提交）。**数据绑定的时候，`GroupUpdateController` 将发现当前请求中存在两个 `groupName` 参数，就会将它们当作一个 `String[]` 数组而绑定给 Command 对象的 `groupName` 属性**——结果可想而知。我们最终要处理的 Command 对象的 `groupName` 可能变成了 `AdminGroupOne,AdminGroupOne`。而实际上，应该为 `"AdminGroupOne"`。
>
> **至于解决方法，当然是重新明确指定一下 `action` 对应的提交路径。**

> [!note] 至此 `SimpleFormController` 的旅程已到终点了，不知你是否已经完全掌握该类的秉性了呢？（什么？还没有？那只能自己再查阅更多相关资料咯！）

#### 24.2.4 AbstractWizardFormController（p496）

> [!note] 场景
> 在使用 Eclipse 或者 Netbeans 之类的 IDE 进行开发的时候，如果我们新建一个工程或者文件，这些 IDE 通常都会提供**多步的向导**帮助我们一步一步完成相应部件的创建。在某些 Web 应用程序中，也存在类似的操作场景——比如，要注册某个网站的会员，注册过程可能就包括多步，每一步会提示输入某一方面的信息，以帮助我们简化操作流程。
> **对于这种向导式的简单的多页面流程实现，我们可以求助于 `AbstractWizardFormController`**，它可以帮助我们简化类似场景的开发工作。

> [!warning] 适用范围（原书明确限定）
> 实际上，**`AbstractWizardFormController` 也只是面向简单的多页面流程处理**——它所管理的多个页面表单中的数据，**最终都是绑定到同一个 Command 对象上的**，只不过是每个页面绑定一部分而已。
> **如果要在 Web 应用程序中处理更复杂的页面流程交互，建议集成 Spring Web Flow**（http://www.springframework.org/webflow）。《Expert Spring MVC and Web Flow》一书对 Spring Web Flow 进行了详尽的介绍。

**1. `AbstractWizardFormController` 详解（p496）**

> [!info] 建议复习原书图表：第 496 页 - 图 24-12 `AbstractWizardFormController` 的 Web 请求处理流程
> 核心结论：`AbstractWizardFormController` 实现类本质上依然是像 `SimpleFormController` 那样，**分两个阶段来管理表单页面的处理**，只不过**是从逻辑上将单个表单页面划分为了多个表单页面，而最终绑定数据的 Command 对象却只有一个**。
> Page1、Page2 和 Page3 是组成向导流程的页面，这些页面提交的 Web 请求将**统一由我们的 `AbstractWizardFormController` 接收并处理**。

**说白了，`AbstractWizardFormController` 实现类就是要处理组成向导流程的所有页面所发起的 Web 请求。** 但与 `SimpleFormController` 处理单个表单页面不同，`AbstractWizardFormController` 要**管理多个表单页面的显示以及提交数据的处理工作**。

> [!question] 它如何知道当前该显示哪个页面？又如何判断哪个页面提交的请求是最终的结束向导流程的 Web 请求呢？
> **`AbstractWizardFormController` 将根据每个页面请求所包含的特定参数来决定如何对当前请求进行处理。这些特定的参数我们可以分为如下三类：**

| 参数 | 表示形式 | 语义 |
|---|---|---|
| **`PARAM_TARGET`** | **`_target` + 后缀页面索引**，比如 `_target0`、`_target1` … | 用于**指定目标页面**。当 `AbstractWizardFormController` 实现类接收到这种类型的参数的时候，它只是**将当前请求中的相应参数绑定到 Command 对象上，然后根据 `PARAM_TARGET` 参数后缀的目标页面索引显示相应的页面** |
| **`PARAM_FINISH`** | **`_finish`** | 如果接收到该参数，则表示**整个向导流程结束**，可以调用 **`processFinish(...)`** 方法处理最终的表单数据，并将页面转向任何一个想要转到的页面 |
| **`PARAM_CANCEL`** | **`_cancel`** | 当接收到该参数的时候，表示**用户要取消当前的向导流程**。⚠️ **默认情况下，`AbstractWizardFormController` 不支持该参数的处理**，但我们可以**通过覆写 `processCancel(...)` 方法来改变这种默认行为**——唯一要做的，可能只是返回一个 `ModelAndView` 实例，其中只包含了一个逻辑视图名 |

> [!note] 本质总结
> `AbstractWizardFormController` 将根据 **`_targetX`** 参数决定**显示表单页面的某一部分**（对应到视图那就是显示哪个向导页面）。在该向导页面提交请求之后，`AbstractWizardFormController` 会**把它显示并提交的那部分数据绑定到唯一的那个 Command 对象上**；只有在所有向导页面都提交之后，Command 对象的数据才算绑定完成。**从这样的角度来说，`AbstractWizardFormController` 只不过是将一部分信息划分为多步来显示和处理罢了。**
>
> 我们在向导（Wizard）最终结束的画面提交 **`_finish`** 参数之后，`AbstractWizardFormController` 将从 Command 对象获取到所有向导页面（Wizard Page）搜集来的数据，然后它就可以调用 **`processFinish(...)`** 方法开始「压轴戏」了。
> **实际上，在实现 `AbstractWizardFormController` 的时候，也只有 `processFinish(...)` 方法是需要我们必须去实现的。**

> [!tip] 作者补充
> 我想，以上的分析内容已经足以说明 `AbstractWizardFormController` 的底细。不过，如果你还意犹未尽的话，不妨再研读一下《Expert Spring MVC and Web Flow》一书——像如何提供数据验证、如何覆写某些方法以添加扩展逻辑之类的细节，该书都有提及。相信我，因为我已经读过了。

**2. `AbstractWizardFormController` 实例（p497）**

> [!note] 示例场景：购车意愿问卷调查
> 我搜刮了 FX 系统的前台和后台的所有场景，也没有找到一个需要向导的流程。所以，为了演示 `AbstractWizardFormController` 的使用，我也不能免俗，创造了一个调查问卷的场景。**我们将分三步引导用户完成对购车意愿的问卷调查。**
> 为了分步显示调查的内容，我们提供了 4 个页面分别显示整体的某一部分内容：
> 1. **`welcome.jsp`** —— 问卷调查向导的**开始页面**，提供简单的说明信息（图 24-13：「欢迎参与模拟购车意愿调查！本问卷调查分两步，您将在完成整个问卷调查之后看到总的调查结果」）。
> 2. **`carManufacturers.jsp`** —— 该页面将提供**汽车厂商信息列表**供用户选择（图 24-14：日系车 / 欧系车 / 美系车 / 国产车 / 其他，底部「下一步」按钮）。
> 3. **`carPriceScope.jsp`** —— 向导流程中**最后一个问卷调查页面**，显示意愿购车价格区间，点击「结束问卷」提交按钮即结束当前问卷（图 24-15）。
> 4. **`surveyResult.jsp`** —— **确切地讲，该页面不能算向导的一部分**，它只是调查结束后的一个**结果显示页面**，对应的是图 24-12 中的 **successView**（图 24-16：汽车厂商调查结果 + 价格区间调查结果两张表）。

**（1）构建业务层支持（p498）**

```java
public interface ICarSurveyService {
    List<String> getAvailableCarManufacturers();
    List<String> getAvailableCarPriceScope();
    SurveyResult addSurveyForSum(CarTrend carTrend);
}
```

> [!note] 前两个方法将分别返回可供用户选择的调查选项，最后一个方法会将当前用户的问卷调查结果添加到系统中，然后返回一个目前为止总的调查结果。
> 当然，要让 `ICarSurveyService` 帮忙，我们依然需要给出它的一个实现类。不过，因为这个 MockObject 实现要添加模拟数据，所以看起来太长，这里就不做罗列了（感兴趣可以猜猜是怎么玩的）。反正实际系统中，我们不可能捏造数据，大都是从数据库中抽取，对吧？**不管怎么样，在有了 `ICarSurveyService` 的实现类之后，一定不要忘了添加到顶层 `WebApplicationContext` 中**，以便相应的 Controller 能够获得它的鼎力支持。

```java
// 代码清单 24-24  CarTrend 类定义代码
public class CarTrend {
    private String carFrom;
    private String carPriceScope;
    public String getCarFrom() { return carFrom; }
    public void setCarFrom(String carFrom) { this.carFrom = carFrom; }
    public String getCarPriceScope() { return carPriceScope; }
    public void setCarPriceScope(String carPriceScope) { this.carPriceScope = carPriceScope; }
}
```

> [!note] `CarTrend` 类是我们将使用的 **Command 对象类型**（当然，我们并非让「作为 Command 对象」成为它存在的唯一目的），其两个属性（property）将分别保存当前用户提交的不同类型的问卷结果。

```java
// 代码清单 24-25  SurveyResult 类定义代码
public class SurveyResult {
    private List<CarManufacturerStatus> carManufacturerStatus;
    private List<CarPriceScopeStatus> carPriceScopeStatus;

    public SurveyResult()
    {
        carManufacturerStatus = new ArrayList<CarManufacturerStatus>();
        carPriceScopeStatus = new ArrayList<CarPriceScopeStatus>();
    }
    public List<CarManufacturerStatus> getCarManufacturerStatus() { return carManufacturerStatus; }
    public void setCarManufacturerStatus(List<CarManufacturerStatus> carManufacturerStatus) {
        this.carManufacturerStatus = carManufacturerStatus;
    }
    public List<CarPriceScopeStatus> getCarPriceScopeSatus() { return carPriceScopeStatus; }
    public void setCarPriceScopeSatus(List<CarPriceScopeStatus> carPriceScopeSatus) {
        this.carPriceScopeStatus = carPriceScopeSatus;
    }
}
```

> [!note] `SurveyResult` 只用来保存每种问卷调查项以及每项的最终结果数据。对于 `SurveyResult` 中涉及的两个值对象，我想就不用浪费篇幅了——它们只是保持每项的名称和结果值而已。

**（2）构建 `AbstractWizardFormController` 实现类（p500）**

```java
// 代码清单 24-26  CarTrendSurveyWizardController 类定义代码
public class CarTrendSurveyWizardController extends AbstractWizardFormController {
    private ICarSurveyService carSurveyService;
    private String successView;

    public CarTrendSurveyWizardController()
    {
        setCommandClass(CarTrend.class);
    }

    @Override
    protected Map referenceData(HttpServletRequest request, int page)
        throws Exception {
        Map rData = new HashMap();
        switch(page)
        {
            case 1:
                List<String> carManufacturers = getCarSurveyService().getAvailableCarManufacturers();
                rData.put("carManufacturers", carManufacturers);
                return rData;
            case 2:
                List<String> carPriceScopes = getCarSurveyService().getAvailableCarPriceScope();
                rData.put("carPriceScopes", carPriceScopes);
                return rData;
            default:
                return null;
        }
    }

    @Override
    protected ModelAndView processFinish(HttpServletRequest arg0,
            HttpServletResponse arg1, Object command, BindException arg3)
        throws Exception {
        CarTrend currentCarTrend = (CarTrend) command;
        SurveyResult sr = getCarSurveyService().addSurveyForSum(currentCarTrend);
        ModelAndView mav = new ModelAndView(getSuccessView());
        mav.addObject("surveyResult", sr);
        return mav;
    }
    // getter 和 setter 方法定义
}
```

> [!note] 要点（p501）
> - 对于「提供依赖的服务对象」和「在构造函数中指定 Command 对象的类型」这些固定动作，估计你都熟知了，无需再提。
> - **`successView` 是我们特地添加的一个属性**，用于提供问卷结束后应该导向的视图名称。**不要将它与 `SimpleFormController` 的 `successView` 混淆**——`SimpleFormController` 已经为我们定义了这么一个属性，而 **`AbstractWizardFormController` 没有，所以，要用，我们就得自己定义**。
> - 如果对于单个表单页面来说，要为其提供附加显示数据，当然是通过 `referenceData(...)` 方法进行啦。**比较幸运的是，在 `AbstractWizardFormController` 实现类中，我们也是通过覆写 `referenceData(...)` 方法做同样的工作。只不过，该 `referenceData(...)` 方法要多一个 `page` 参数**，用于标识返回的数据到底要给哪个向导页面使用——谁让我们现在要管理多个页面的显示呢！
>
> > [!warning] **注意：页面的索引是以 0 开始的**，尽量遵循的是数组索引的「传统习俗」——`_target` 参数也是一个道理，**`_target0` 指的是向导的第一个页面，`_target1` 指的是第二个页面，依次类推**。
>
> - **实现一个 `AbstractWizardFormController` 必须要提供的覆写方法就是 `processFinish(...)`。** 我们在该方法中调用服务对象将当前的调查结果告知系统，然后将返回的总的问卷调查情况，通过 `ModelAndView` 公开给下一个页面，也就是 `successView` 对应的最终结果显示页面。

```xml
<!-- CarTrendSurveyWizardController 添加到特定于 DispatcherServlet 的 WebApplicationContext 的情况 -->
<bean name="/survey.do"
      class="cn.spring21.simplefx.controllers.CarTrendSurveyWizardController">
    <property name="carSurveyService" ref="carSurveyService"/>
    <property name="successView" value="surveyResult"/>
    <property name="pages" value="welcome,carManufacturers,carPriceScope"/>
</bean>
```

> [!note] **`AbstractWizardFormController` 需要知道所有组成向导流程的页面，所以我们得通过 `pages` 属性告知一下。**
> ⚠️ **注意：`pages` 属性为 `String[]` 类型**，所以，在通过 `value` 指定多个视图名的时候，我们采用**逗号分隔多个视图名**。为了清晰，也可以采用嵌套的 `<list>` 进行相同效果的表达。

**（3）构建视图模板（p502）**

> [!note] 有关视图模板，我想只展示中间两个的代码就能够说明问题了（见代码清单 24-27，`/WEB-INF/jsp/carManufacturers.jsp`）。

```jsp
<jsp:root version="1.2" xmlns:jsp="http://java.sun.com/JSP/Page"
          xmlns:display="urn:jsptld:http://displaytag.sf.net"
          xmlns:c="urn:jsptld:http://java.sun.com/jsp/jstl/core"
          xmlns:form="urn:jsptld:http://www.springframework.org/tags/form">
<jsp:directive.page contentType="text/html; charset=UTF8"/>
<!-- ... -->
</jsp:root>
```

> [!warning] 原书此处两个 JSP 模板文件的 OCR 破损严重（`carManufacturers.jsp` / `carPriceScope.jsp` 的标签几乎全部糊掉）。下面按原书意图还原可读版本，**标签名与属性名是还原结果，非逐字照抄**。

**`/WEB-INF/jsp/carManufacturers.jsp`（续，核心片段）**

```jsp
<jsp:include page="/WEB-INF/jsp/header.jsp" flush="true"/>
<jsp:body>
<form:form>
    <display:table name="carManufacturers" id="carManufacturer">
        <display:caption>汽车厂商</display:caption>
        <display:column>
            <form:radiobutton path="carFrom"
                              label="${carManufacturer}"
                              value="${carManufacturer}"/>
        </display:column>
    </display:table>
    <input type="submit" name="_target0" value="上一步"/>
    <input type="submit" name="_target2" value="下一步"/>
</form:form>
</jsp:body>
</jsp:root>
```

**`/WEB-INF/jsp/carPriceScope.jsp`（最后一个向导页）**

```jsp
<jsp:root version="1.2" xmlns:jsp="http://java.sun.com/JSP/Page"
          xmlns:display="urn:jsptld:http://displaytag.sf.net"
          xmlns:c="urn:jsptld:http://java.sun.com/jsp/jstl/core"
          xmlns:form="urn:jsptld:http://www.springframework.org/tags/form">
<jsp:directive.page contentType="text/html; charset=UTF8"/>
<jsp:include page="/WEB-INF/jsp/header.jsp" flush="true"/>
<jsp:body>
<form:form>
    <display:table name="carPriceScopes" id="scope">
        <display:caption>价格区间</display:caption>
        <display:column>
            <form:radiobutton path="carPriceScope" value="${scope}" label="${scope}"/>
        </display:column>
    </display:table>
    <input type="submit" name="_target1" value="上一步"/>
    <input type="submit" name="_finish"  value="结束问卷"/>
</form:form>
</jsp:body>
</jsp:root>
```

> [!note] 要点（p503）
> 其实，主要是想让你看看 **`_target` 参数和 `_finish` 参数**的样子。至于如何显示页面，其实可以因人、因项目、因太多原因而变化。
> - 中间页：`_target0`（回到第 1 页）/ `_target2`（去第 3 页）——**数字是目标页的 0 基索引**。
> - 末页：`_target1`（回退）+ `_finish`（提交整个向导）。

#### 24.2.5 其他可用的 Controller 实现（p503）

除了已经了解的两大门派的几位主要弟子，Spring MVC 的 `Controller` 体系下还有几个用于不同目的的实现类：

| Controller 实现 | 定位 | 用法 | 关键属性 / 模板方法 |
| --- | --- | --- | --- |
| `AbstractCommandController` | **规范操作派里的少数派**：继承 `BaseCommandController` 的数据绑定与验证能力，自身又定义了简单请求流程 | **必须继承使用** | 覆写 `handle(request, response, command, errors)` |
| `ParameterizableViewController` | 无处理逻辑，只返回带指定逻辑视图名的 `ModelAndView` | 直接配置 bean | `viewName` |
| `UrlFilenameViewController` | 一次搞定**一组**静态视图文件的直接返回 | 直接配置 bean | `prefix` / `suffix` |
| `ServletForwardingController` | 把对当前 Controller 的请求 **Forward** 给应用中某个 Servlet | 直接配置 bean | `servletName` |
| `ServletWrappingController` | 把应用中某个 Servlet 直接**包装**为 Controller，请求实际由被包装的 Servlet 处理 | 直接配置 bean | `servletClass` 等 |

`AbstractCommandController` 的请求处理方法摘录（说明它只是个「加强型 `AbstractController`」）：

```java
protected ModelAndView handleRequestInternal(HttpServletRequest request,
        HttpServletResponse response) throws Exception {
    Object command = getCommand(request);
    ServletRequestDataBinder binder = bindAndValidate(request, command);
    BindException errors = new BindException(binder.getBindingResult());
    return handle(request, response, command, errors);
}
```

> [!tip] 类比
> 继承 `AbstractCommandController` 只需要实现 `handle(...)` 模板方法，因为之前数据绑定和验证都已经搞定了 —— 这就好比继承 `AbstractController` 时只负责实现 `handleRequestInternal(...)`，而像页面缓存的设置等功能，则由 `AbstractController` 这个父类帮我们搞定。

```xml
<!-- ParameterizableViewController：把对具体视图的直接请求纳入 Spring MVC 统一处理体系 -->
<bean name="/simpleFileRequest.do"
      class="org.springframework.web.servlet.mvc.ParameterizableViewController">
    <property name="viewName" value="help/Help4sth"/>
</bean>
```

> [!note] 使用 `ParameterizableViewController` 的主要目的是：帮助我们将「对具体视图的直接请求」纳入到 Spring MVC 的统一处理体系之下，这样，我们依然可以**依赖于 `ViewResolver` 的映射能力向客户端屏蔽不同视图类型的差异性**。

```xml
<!-- UrlFilenameViewController：/WEB-INF/jsp/help/ 下的帮助页面全权交给它 -->
<bean name="/help/**"
      class="org.springframework.web.servlet.mvc.UrlFilenameViewController">
    <property name="prefix" value="help/"/>
</bean>
```

客户端链接（对应 `/WEB-INF/jsp/help/Help4sth.jsp`）：

```html
<a href="help/Help4sth.do">Q&A Help</a>
```

> [!warning] 注意
> **除了 `AbstractCommandController` 希望并且也必须继承使用之外，其他几个 Controller 实现都不是以继承为目的而存在的，只需要相应的配置即可使用。**

> [!info] 建议复习原书图表：第 505 页 - 图 24-16（Controller 继承体系）
> 核心结论：`AbstractController`（自由挥洒派）与 `BaseCommandController`（规范操作派）构成两大分支，`AbstractCommandController` 属于后者但不面向表单，`SimpleFormController`/`AbstractWizardFormController` 才接管表单与向导。

### 24.3 ModelAndView（p505）

通常，`Controller` 在将 Web 请求处理完成后，会返回一个 `ModelAndView` 实例①（①：**也可返回 `null`，表示 Controller 内部自行处理视图的渲染**）。该实例包含两部分内容：

- **视图相关内容**：可以是逻辑视图名称（logic named view），也可以是具体的 `View` 实例；
- **模型数据**：视图渲染过程中将会把这些模型数据合并入最终的视图输出。

> [!abstract] 定位
> `ModelAndView` 实际上就是一个**数据对象**。不过通过该数据对象，我们却可以**解除具体的 Web 请求处理 Controller 与视图渲染之间的紧密耦合**，使得两个方面能够独立演化。

为了方便实例化，`ModelAndView` 定义了两组参数各异的构造方法：

```java
// 第一组：以逻辑视图名标志视图
public ModelAndView(String viewName)
public ModelAndView(String viewName, Map model)
public ModelAndView(String viewName, String modelName, Object modelObject)
// 第二组：直接以 View 实例标志视图
public ModelAndView(View view)
public ModelAndView(View view, Map model)
public ModelAndView(View view, String modelName, Object modelObject)
// 另有默认无参构造
public ModelAndView()
```

> [!note] 三组构造方法的取舍
> - 每组**第一个**构造方法只接受视图信息 → 构造完成后得通过 `addAllObjects(...)` 或 `addObject(...)` 实例方法添加模型数据；
> - 每组**第二个**构造方法可同时指定视图信息和模型数据信息，**一步到位**；
> - 如果添加到模型的只有一个数据对象，可用每组**第三个**构造方法（第二个的简化版）；
> - 使用默认无参构造则之后必须用其它实例方法设置视图和模型数据（"听起来有点儿像废话哦"）。

#### 24.3.1 ModelAndView 中的视图信息（p505）

如果 `ModelAndView` 中直接返回了具体的 `View` 实例，那么 `DispatcherServlet` 将直接从 `ModelAndView` 中获取该 `View` 实例并渲染视图：

```java
View view = null;
/* ... */
view = mv.getView();
view.render(mv.getModelInternal(), request, response);
```

否则（当然是返回逻辑视图名称啦），`DispatcherServlet` 将寻求 `ViewResolver` 的帮助，根据逻辑视图名称获取一个可用的 `View` 实例，然后再渲染视图：

```java
View view = null;
/* ... */
view = resolveViewName(mv.getViewName(), mv.getModelInternal(), locale, request);
view.render(mv.getModelInternal(), request, response);
```

> [!warning] 实践建议
> 虽然通过 `ModelAndView` 可以保存视图的逻辑名称或者具体的 `View` 实现类，但我们**更倾向于使用逻辑视图名来标志视图**。这样可以给我们的视图选择带来很大的灵活性，**除非必要，尽量不要直接返回具体的 `View` 实例**。

#### 24.3.2 ModelAndView 中的模型数据（p506）

`ModelAndView` 以 **`org.springframework.ui.ModelMap`** 的形式来保持模型数据 —— 通过构造方法传入的或者通过实例方法添加的模型数据都将添加到这个 `ModelMap` 中，并在视图渲染阶段由具体的 `View` 实现类来获取并使用。

```java
ModelAndView mav = new ModelAndView("viewName");
List<String> monthsOfYear = ...;
mav.addObject("monthsOfYear", monthsOfYear);   // Key 必须与视图模板中的标志符对应
```

> [!note] 不同视图技术公开模型数据的方式
> - **基于 JSP/JSTL 模板的视图实现**：通常是将模型数据通过 `HttpServletRequest` 的**属性（Attribute）**形式公开给具体的模板；
> - **基于 Velocity 之类的通用模板引擎**：将 `ModelAndView` 中的模型数据复制到它们自己的数据获取上下文中，比如 Velocity 的 `Context`；
> - **但不管什么视图类型**，对应的视图模板都将可以通过添加到 `ModelAndView` 的模型数据的**键（Key）**来获取模型数据，并合并到最终的视图输出结果中。

> [!info] 建议复习原书图表：第 506 页 - 图 24-17 模型数据与视图模板的对应关系
> 核心结论：`ModelAndView` 中 `addObject(key, value)` 的 key，必须与视图模板中的标识符（如 `${monthsOfYear}`）一一对应，这是模型数据能被渲染出来的唯一纽带。

### 24.4 视图定位器 ViewResolver（p506）

`ViewResolver` 的主要职责是：根据 `Controller` 所返回的 `ModelAndView` 中的逻辑视图名，为 `DispatcherServlet` 返回一个可用的 `View` 实例。

```java
public interface ViewResolver {
    View resolveViewName(String viewName, Locale locale) throws Exception;
}
```

> [!note] 为什么要传 `Locale`？
> 传入 `Locale` 的目的是，**在需要的情况下，可以根据 `Locale` 的不同返回不同的视图实例**，这对于支持国际化的视图是必要的。

**缓存：`AbstractCachingViewResolver`**

| 事实 | 说明 |
| --- | --- |
| 直接实现 `ViewResolver` 的 | 只有 `org.springframework.web.servlet.view.BeanNameViewResolver` |
| 其余实现类 | 都直接或间接继承自 `AbstractCachingViewResolver` |
| 为什么要缓存 | 针对每次请求都重新实例化 `View` 将可能为 Web 应用程序带来性能上的损失 |
| 默认行为 | `AbstractCachingViewResolver` **默认启用** View 的缓存功能，对生产环境来说是合理的默认值 |
| 开发/测试期 | 想即刻反映修改结果，可通过 **`setCache(false)`** 暂时关闭缓存功能 |

#### 24.4.1 可用的 ViewResolver 实现类（p507）

Spring MVC 提供的 `ViewResolver` 可划分为两类：

**1. 面向单一视图类型的 ViewResolver（`UrlBasedViewResolver` 家族）**

| 特性 | 说明 |
| --- | --- |
| 正宗名称 | `UrlBasedViewResolver`（它们都直接或间接继承自该类） |
| 是否需配置映射关系 | **不需要**。通常只要指定视图模板所在位置，它就按照逻辑视图名抓取模板文件、构造对应 `View` 实例并返回 |
| 为什么叫"单一视图类型" | 该类别中每个具体实现**只负责一种 View 类型的映射**，`ViewResolver` 与 `View` 之间是**一比一** |

主要实现类：

| 实现类 | 对应 View 类型 | 说明 |
| --- | --- | --- |
| `InternalResourceViewResolver` | `InternalResourceView`（JSP） | **使用最多**。若 `DispatcherServlet` 初始化时在自己的 `WebApplicationContext` 中找不到至少一个 `ViewResolver`，它将作为**默认** `ViewResolver` 使用 |
| `FreeMarkerViewResolver` | `FreeMarkerView` | 到指定位置获取 `.ftl` 模板文件 |
| `VelocityViewResolver` | `VelocityView` | 到指定位置获取 `.vm` 模板文件 |
| `JasperReportsViewResolver` | `AbstractJasperReportsView` 子类 | 如 `JasperReportsCsvView` / `JasperReportsHtmlView` 等 |
| `XsltViewResolver` | `XsltView` | 只负责查找并返回 `XsltView` 类型的 View 实例 |

> [!note] 名字由来
> 通常 JSP 文件都是由 Web 容器内部处理的，所以 `internal resource`（内部资源）的名字可能因此而来吧。

启用方式（以 `VelocityViewResolver` 为例，其余举一反三）：

```xml
<bean id="viewResolver"
      class="org.springframework.web.servlet.view.velocity.VelocityViewResolver">
    <property name="prefix" value="/velocity/"/>
    <property name="suffix" value=".vm"/>
</bean>
```

> [!note] 查找公式
> 最基本的用法是：`prefix` 指定模板所在路径，`suffix` 指定模板文件后缀名。获取逻辑视图名之后，相应 `ViewResolver` 内部就能够按照 **`[prefix] + viewName + [suffix]`** 这样的 URL 找到对应的模板文件，并构造对应的 `View` 实例返回。

**2. 面向多视图类型的 ViewResolver**

| 特性 | 说明 |
| --- | --- |
| 是否需配置映射关系 | **需要**通过某种配置方式明确指定逻辑视图名与具体视图之间的映射关系 |
| 代价 | 可能带来配置上的烦琐 |
| 好处 | 可以**顾及多种视图类型**的映射管理，更加灵活 |

三个主要实现类：`ResourceBundleViewResolver`、`XmlViewResolver`、`BeanNameViewResolver`。

**`ResourceBundleViewResolver`**

- 继承了 `ResourceBundle` **国际化**支持的能力，是**所有 `ViewResolver` 实现类中唯一提供视图国际化支持**的；
- 映射关系保存在 **properties** 文件中，格式符合 Spring IoC 容器的 properties 配置格式，内部通过 `PropertiesBeanDefinitionReader` 加载；
- 根据逻辑视图名查找的操作，实际上也就简化为 `beanFactory.getBean(viewName)` 的形式（当然，实际上要做的事情会多一些）。

```xml
<bean id="resourceBundleViewResolver"
      class="org.springframework.web.servlet.view.ResourceBundleViewResolver"/>
<!-- 不配置时：默认从 classpath 根路径加载以 views 为 basename 的 properties 文件
     如 views.properties、views_zh_CN.properties …
     可通过 setBasename(String) / setBasenames(String[]) 变更 -->
```

典型的 `views.properties` 内容：

```properties
viewTemplate.class=org.springframework.web.servlet.view.InternalResourceView
viewTemplate.(abstract)=true
help/HelpForSomething.(parent)=viewTemplate
help/HelpForSomething.url=/WEB-INF/jsp/help/HelpForSomething.jsp
hello.class=org.springframework.web.servlet.view.velocity.VelocityView
hello.url=cn/spring21/simplefx/resources/velocity/hello.vm
# 其他视图定义……
```

> [!note] 视图 bean 定义主要属性只有两个：`class` 和 `url`。如果想避免每次为同一类型的视图指定某些共同属性，也可以**定义一个模板声明，然后通过 `parent` 引用该模板声明** —— 这些特性在第二部分（IoC 容器）中我们已经领教过了。

> [!warning] 通用模板引擎的附加配置（p509）
> 如果要在 `ResourceBundleViewResolver` 中使用 **Velocity / Freemarker** 之类通用模板引擎渲染的视图，那么需要在 `WebApplicationContext` 中**追加相应配置**，使得视图渲染阶段能够获取模板引擎的支持。**实际上，单独使用 `VelocityViewResolver` 或者 `FreeMarkerViewResolver` 也需要同样的配置。**

```xml
<bean id="velocityConfig"
      class="org.springframework.web.servlet.view.velocity.VelocityConfigurer">
    <property name="configLocation" value="/WEB-INF/velocity-config.properties"/>
</bean>
```

`velocity-config.properties` 示例：

```properties
resource.loader = classpath
classpath.resource.loader.description = Classpath Resource Loader
classpath.resource.loader.class = \
    org.apache.velocity.runtime.resource.loader.ClasspathResourceLoader
classpath.resource.loader.path = .
velocimacro.library =
```

> [!tip] 建议
> 对于 Velocity（或者 FreeMarker）的模板文件，最好像上面配置所指定的那样，将它们放入应用程序的 **classpath** 中进行加载，而**不是依赖于默认的文件系统加载行为**。

**`XmlViewResolver`**

与 `ResourceBundleViewResolver` 最主要的区别就是**所采用的配置文件格式不同**：按 Spring IoC 容器接受的 **XML** 配置格式来加载映射信息。

> [!warning] 原书代码清单 24-28（XmlViewResolver 的配置文件内容）在 OCR 中退化为一张不可识别的图片，下方 XML 为按其上文 properties 等价语义还原，**非原书逐字原文**。

```xml
<bean name="viewTemplate"
      class="org.springframework.web.servlet.view.InternalResourceView"
      abstract="true"/>
<bean name="help/HelpForSomething" parent="viewTemplate">
    <property name="url" value="/WEB-INF/jsp/help/HelpForSomething.jsp"/>
</bean>
<bean name="hello"
      class="org.springframework.web.servlet.view.velocity.VelocityView"
      p:url="cn/spring21/simplefx/resources/velocity/hello.vm"/>
```

```xml
<!-- 默认加载 /WEB-INF/views.xml；可通过 location 改变这一默认行为 -->
<bean id="xmlViewResolver"
      class="org.springframework.web.servlet.view.XmlViewResolver">
    <property name="location" value="classpath:views.xml"/>
</bean>
```

> [!warning] `XmlViewResolver` **并不支持视图的国际化（i18n）**，如果必须对国际化视图给予支持，需要使用 `ResourceBundleViewResolver`。

**`BeanNameViewResolver`**

- 可以认为是 `XmlViewResolver` 的**原型版或者简化版**；
- 可以**直接将 View 实例注册到当前 `DispatcherServlet` 所使用的 `WebApplicationContext` 中**，而不用像 `XmlViewResolver` 那样另辟一块地；
- 多用于**快速搭建应用框架原型，或者构建小型的 Web 应用程序**；对于正常的基于 Spring MVC 的 Web 应用程序，应该避免将可以分离出来的视图配置信息一并加入到 `DispatcherServlet` 的 `WebApplicationContext` 中。

```xml
<bean id="beanNameViewResolver"
      class="org.springframework.web.servlet.view.BeanNameViewResolver"/>
```

> [!note] 三者本质相同
> 这三种 `ViewResolver` 在本质上是一样的，只不过是配置的**表现形式**上存在差异而已。最终的配置信息都将转换为 Spring IoC 容器中管理的 `View` 实例，`BeanNameViewResolver` 应该是最初的实现原型吧！

#### 24.4.2 ViewResolver 查找序列（Chain Of ViewResolver）（p510）

> [!abstract] 核心
> `DispatcherServlet` 不但可以接受多个 `HandlerMapping` 以处理 Web 请求到具体 Handler 的映射，**也可以接受多个 `ViewResolver` 以处理视图的查找**。

查找流程：

1. `DispatcherServlet` 初始化时，将**根据类型**扫描自己的 `WebApplicationContext` 中定义的 `ViewResolver`；
2. 如果存在多个 `ViewResolver` 定义，`DispatcherServlet` 将根据这些 `ViewResolver` 的**优先级进行排序**；
3. 需要根据逻辑视图名查找具体 `View` 实例时，**按排序后的顺序遍历**，只要期间任何一个 `ViewResolver` 返回**非空**的 `View` 实例，当前查找即告结束；
4. 如果没能在当前 `WebApplicationContext` 中找到任何 `ViewResolver` 定义，它将使用 **`InternalResourceViewResolver`** 作为默认的 `ViewResolver`。

```xml
<bean id="resourceBundleViewResolver"
      class="org.springframework.web.servlet.view.ResourceBundleViewResolver">
    <property name="order" value="1"/>
</bean>

<bean id="viewResolver"
      class="org.springframework.web.servlet.view.InternalResourceViewResolver">
    <property name="prefix" value="/WEB-INF/jsp/"/>
    <property name="suffix" value=".jsp"/>
</bean>
```

| 规则 | 说明 |
| --- | --- |
| 优先级标准 | 使用 **`Ordered` 接口**作为标准（这已经成为 Spring 框架内设定优先级方式的惯例） |
| bean 的 id/name | 是**任意**的，`DispatcherServlet` 将按照**类型**来获取 `ViewResolver` |
| 默认优先级 | 未指定 `order` 时默认值为 **`Integer.MAX_VALUE`**，对应**最低**优先级 |

> [!warning] 高频踩坑（p511）
> 如果为 `DispatcherServlet` 指定多个 `ViewResolver` 的话，**不要给予 `InternalResourceViewResolver` 以及其他 `UrlBasedViewResolver` 子类过高的优先级**，因为这些 `ViewResolver` **即使找不到相应的视图，也不会返回 `null`** 以给我们轮询下一个 `ViewResolver` 的机会。这样，我们所指定的其他 `ViewResolver` 实际上就形同虚设。
> 合理的处理方式是：给予 **`ResourceBundleViewResolver` 或者 `XmlViewResolver`** 这种能够通过返回 `null` 以表明无法找到相应视图的 `ViewResolver` **较高**的优先级，而只是将 `InternalResourceViewResolver`（或者其他类似行为的 `ViewResolver`）添加为**较低优先级** `ViewResolver`，以作为 `DispatcherServlet` 的后备查找对象。

### 24.5 各司其职的 View（p511）

`org.springframework.web.servlet.View` 是 Spring MVC 中将原本可能存在于 `DispatcherServlet` 中的视图渲染逻辑**得以剥离出来的关键组件**。通过引入该策略抽象接口，我们可以极具灵活地支持各种视图渲染技术。

```java
public interface View {
    String getContentType();
    void render(Map model, HttpServletRequest request, HttpServletResponse response)
        throws Exception;
}
```

> [!note] 职责划分
> 各种 `View` 实现类主要的职责就是在 `render(...)` 方法中实现最终的视图渲染工作，但这些对 `DispatcherServlet` 来说**是透明的**。`DispatcherServlet` 只是直接接触 `ViewResolver` 所返回的 `View` 接口，获得相应引用后把视图渲染工作转交给返回的 `View` 实例即可。至于该 `View` 实例是什么类型、具体如何完成工作，`DispatcherServlet` 是无须关心的。

#### 24.5.1 View 实现原理回顾（p512）

> [!abstract] 一句话原理
> 当前绝大多数视图渲染技术都是构建在**模板**的原理上：**一个 `View` 实现类所要做的，就是使用相应的技术 API 将模板与最终提供的模型数据合并到一起，最终输出结果页面给客户端。**

生活中的同构类比：

| 场景 | 模板 | 数据 | 结果 |
| --- | --- | --- | --- |
| 蛋糕师傅做蛋糕 | 木制/金属**模子** | 不同成分的**面团** | 统一样式却不同口味的蛋糕 |
| 篆刻方印盖章 | **方印** | 不同颜色的**印泥** | 同一式样但不同颜色的图案 |
| Web 视图渲染 | JSP / Velocity / XSL 模板文件 | `ModelAndView` 中的**模型数据** | 最终 HTML / PDF / Excel 页面 |

> [!info] 建议复习原书图表：第 512 页 - 图 24-18 使用模板的工作原理
> 核心结论：不管是生活中还是视图渲染过程中，只要使用模板这种模式，工作原理就是一条路子下来的 —— 模板 + 数据 → 合并（merge）→ 输出。

**原型代码 1：基于 JSP 的 View 实现（代码清单 24-29）**

```java
public class JspView implements View {
    private String jspTemplateFileLocation;

    public String getContentType() {
        return "text/html;charset=UTF-8";
    }

    public void render(Map model, HttpServletRequest request,
            HttpServletResponse response) throws Exception {
        response.setContentType(getContentType());
        exposeModelToRequest(model, request);
        request.getRequestDispatcher(jspTemplateFileLocation)
               .forward(request, response);
    }

    protected void exposeModelToRequest(Map model, HttpServletRequest request) {
        if (!model.isEmpty()) {
            Iterator<Map.Entry> iter = model.entrySet().iterator();
            while (iter.hasNext()) {
                Map.Entry entry = iter.next();
                String attrName  = (String) entry.getKey();
                Object attrValue = entry.getValue();
                request.setAttribute(attrName, attrValue);
            }
        }
    }
    // getter 和 setter 方法定义……
}
```

> [!note] JSP 模板文件与模型数据的合并（merge）操作将由 **Web 容器（比如 Tomcat）**来完成，所以这里我们只是通过 Servlet API 将合并的工作转发给 Web 容器即可。

**原型代码 2：基于 Velocity 的 View 实现（代码清单 24-30）**

```java
public class VelocityView implements View {
    private String vmTemplateLocation;
    private VelocityEngine engine;

    public String getContentType() {
        return "text/html;charset=UTF-8";
    }

    public void render(Map model, HttpServletRequest request,
            HttpServletResponse response) throws Exception {
        response.setContentType(getContentType());
        Context ctx = new VelocityContext();
        copyMapToContext(model, ctx);
        engine.mergeTemplate(vmTemplateLocation, ctx, response.getWriter());
    }

    protected static void copyMapToContext(Map source, Context ctx) {
        Iterator iter = source.keySet().iterator();
        while (iter.hasNext()) {
            String key   = (String) iter.next();
            Object value = source.get(key);
            ctx.put(key, value);
        }
    }
    // getter 和 setter 方法定义……
}
```

**原型代码 3：基于 Excel 的 View 实现（代码清单 24-31）**

```java
public class ExcelView implements View {
    private String xlsTemplateLocation;

    public String getContentType() {
        return "application/vnd.ms-excel";
    }

    public void render(Map model, HttpServletRequest request,
            HttpServletResponse response) throws Exception {
        response.setContentType(getContentType());
        // 1. 定位模板位置
        HSSFWorkbook workbook = readInExcelTemplate(xlsTemplateLocation);
        // 2. 合并数据和模板
        mergeModelWithTemplate(model, workbook);
        // 3. 输出到客户端
        ServletOutputStream out = response.getOutputStream();
        workbook.write(out);
        out.flush();
    }

    private void mergeModelWithTemplate(Map model, HSSFWorkbook workbook) {
        workbook.getSheetAt(1).getRow(1).getCell((short)1)
                .setCellValue((String) model.get("dataKey"));
        // …
    }

    protected HSSFWorkbook readInExcelTemplate(String location) throws Exception {
        File xlsFile = new File(location);
        InputStream ins = new FileInputStream(xlsFile);
        POIFSFileSystem fs = new POIFSFileSystem(ins);
        return new HSSFWorkbook(fs);
    }
    // getter 和 setter 方法定义……
}
```

> [!note] 虽然只是原型代码，但已经足够说明问题了。实际上，**Spring MVC 提供的针对各种视图技术的 `View` 实现也是按照同一条路子走下来的**，只不过比我们的原型代码要严谨罢了。

#### 24.5.2 可用的 View 实现类（p515）

Spring MVC 提供的 `View` 实现类都直接或间接继承自 `org.springframework.web.servlet.view.AbstractView`，该类定义了大多数 View 实现类都要的一些属性和简单的模板化的实现流程。

**`AbstractView` 定义的公共属性**

| 属性 | 默认值 | 说明 |
| --- | --- | --- |
| `contentType` | `DEFAULT_CONTENT_TYPE` = **`text/html;charset=ISO-8859-1`** | 可通过 setter 更改 |
| `requestContextAttribute` | `null` | 要公开给视图模板使用的 `org.springframework.web.servlet.support.RequestContext` 对应的属性名。比如 `setRequestContextAttribute("rc")` 后，视图模板中可通过 `rc` 引用该 `RequestContext` |
| `staticAttributes` | 空 `HashMap` | 页眉、页脚等**静态属性**，加入后 `AbstractView` 将保证它们一并放入模型数据，最终一起公开给视图模板 |

> [!tip] 何时需要公开 `RequestContext`
> 通常情况下，**如果使用 Spring 提供的自定义标签，那么不需要公开相应的 `RequestContext`**；但如果不使用 Spring 提供的自定义标签，那么为了能够访问处理过程中所返回的错误信息等，就需要通过公开给视图模板的 `RequestContext` 来进行了。

静态属性的配置与访问：

```xml
<bean name="viewTemplate"
      class="org.springframework.web.servlet.view.InternalResourceView"
      abstract="true"
      p:attributesCSV="copyright=spring21.cn,author=johnwang"/>
```

```jsp
Author: ${author}<br/>
Copyright: ${copyright}
```

> [!note] 除了通过 `attributesCSV` 属性以 CSV 字符串形式传入多个静态属性，我们还可以通过 **`attributes` 属性以 `Properties` 的形式**传入静态属性，或者通过 **`attributesMap` 属性以 `Map` 的形式**传入静态参数。

**`AbstractView` 定义的模板化方法流程**

1. 将添加的**静态属性全部导入**到现有的模型数据 `Map` 中，以便后继流程在合并视图模板的时候可以获取这些数据；
2. 如果 `requestContextAttribute` 被设置（默认为 `null`），则将其**一并导入**现有的模型数据 `Map` 中；
3. 根据是否要产生**下载内容**，设置相应的 HTTP Headers；
4. 公开 **`renderMergedOutputModel(...)`** 模板方法给子类实现。

**两级"总统领"**

| 父类 | 提供的公共设施 | 管辖范围 |
| --- | --- | --- |
| `AbstractView` | `contentType` / `requestContextAttribute` / `staticAttributes` + 上述 4 步模板流程 | 那些**不需要指定 url** 的 View 实现类大都归于其门下 |
| `AbstractUrlBasedView` | 只有一个 `String` 型的 **`url`** | 那些**需要根据模板路径读入模板文件**的 View 实现，大都属于其门下 |

**1. 使用 JSP 技术的 View 实现**

| 实现类 | 说明 |
| --- | --- |
| `org.springframework.web.servlet.view.InternalResourceView` | 面向 JSP 技术的**主要** View 实现类 |
| `org.springframework.web.servlet.view.JstlView` | 面向单一 JSP 模板，支持 JSTL |
| `org.springframework.web.servlet.view.tiles.TilesView` | 使用 Struts 的 Tiles 视图技术，支持**复合** JSP 视图（Tiles 1.x） |
| `org.springframework.web.servlet.view.tiles.TilesJstlView` | 同上，带 JSTL 支持 |

> [!note] `InternalResourceView` 与 `JstlView` 的区别
> 二者区别只在于：**J2EE 1.4 之前的 Web 应用程序不支持 JSTL**，所以这些 Web 应用程序只能使用 `InternalResourceView`；之后的 Web 应用程序因为支持 JSTL，使用 `JstlView` 没有问题。`TilesView` 和 `TilesJstlView` 之间的区别与此类似。
> Spring 2.5 之后也引入了对 **Tiles 2**（`http://tiles.apache.org/`）的支持，对应的 `TilesView` 实现位于 `org.springframework.web.servlet.view.tiles2` 包下面，与 `...view.tiles` 包下面的 Tiles 1.x 版本相区分。

切换 `viewClass` 即可切换具体 View 类型：

```xml
<bean id="viewResolver"
      class="org.springframework.web.servlet.view.InternalResourceViewResolver">
    <property name="viewClass" value="org.springframework.web.servlet.view.JstlView"/>
    <property name="prefix" value="/WEB-INF/jsp/"/>
    <property name="suffix" value=".jsp"/>
</bean>
```

Tiles 视图需要额外提供 `DefinitionsFactory`（由 `TilesConfigurer` 完成）：

```xml
<bean id="tilesConfigurer"
      class="org.springframework.web.servlet.view.tiles.TilesConfigurer">
    <property name="definitions">
        <list>
            <value>/WEB-INF/defs/tiles-def1.xml</value>
            <value>/WEB-INF/defs/tiles-def2.xml</value>
        </list>
    </property>
</bean>
```

> [!info] 建议复习原书图表：第 516 页 - 图 24-19 `InternalResourceView` / `JstlView` / `TilesView` 的继承层次
> 核心结论：四者分属 `AbstractUrlBasedView` 门下，`JstlView` 继承 `InternalResourceView`，`TilesJstlView` 继承 `TilesView`。

**2. 使用通用模板技术的 View 实现**

主流是 **Velocity** 和 **FreeMarker**，Spring MVC 提供 `FreeMarkerView` 和 `VelocityView`，二者有共同的父类 **`AbstractTemplateView`**。

`AbstractTemplateView` 定义的 boolean 属性（决定"是否公开暴露某些数据给最终的合并过程"）：

| 属性 | 默认值 | 说明 |
| --- | --- | --- |
| `exposeRequestAttributes` | `false` | 是否需要将 request 中的**所有属性**公开给合并过程 |
| `allowRequestOverride` | `false` | 是否允许 request 中的属性**覆盖** `ModelAndView` 中同名的 attribute |
| `exposeSessionAttributes` | `false` | 是否要将 session 中的属性公开给合并过程 |
| `allowSessionOverride` | `false` | 是否允许 session 中同名的属性覆盖掉返回的 `ModelAndView` 中的属性 |
| `exposeSpringMacroHelpers` | `true` | 是否需要为 Spring 提供的宏（macro）公开一个 `RequestContext`，默认以 **`springMacroRequestContext`** 为键公开 |

> [!note] `VelocityView` 自身还允许通过 `dateToolAttribute` 和 `numberToolAttribute` 公开 **Velocity Tools**（`http://velocity.apache.org/tools/devel/`）的 `DateTool` 和 `NumberTool` 给模板使用。

> [!warning] 使用 `FreeMarkerView` / `VelocityView` 时，**不要忘记通过 `FreeMarkerConfigurer` 和 `VelocityConfigurer` 为它们提供渲染过程中使用的模板引擎支持**。

> [!info] 建议复习原书图表：第 517 页 - 图 24-20 使用通用模板技术的 View 实现
> 核心结论：`AbstractTemplateView` → `FreeMarkerView` / `VelocityView`，二者理念同源、继承层次对称。

**3. 面向二进制文档格式的 View 实现**

主要指 **Excel** 和 **PDF** 形式的文档视图。通过设定合适的 `contentType`，并且本地有相应的应用程序的话，这些文档将可以在浏览器中**直接打开**，而不是下载保存。

| 抽象类 | 底层 API | 能力 | 子类需实现的模板方法 |
| --- | --- | --- | --- |
| `AbstractExcelView` | Apache POI（`http://poi.apache.org/`） | 支持**读入** Excel 模板文件 | `buildExcelDocument(...)` |
| `AbstractJExcelView` | JExcel API（`http://www.andykhan.com/jexcelapi/`） | 同样支持读入现有 Excel 模板文件 | `buildExcelDocument(...)` |
| `AbstractPdfView` | iText | **无法读入 PDF 形式的模板文件**（API 限制），只能创建新 PDF | `buildPdfDocument(...)` |

> [!note] Excel 的 Locale 化模板读入顺序（类似于 ResourceBundle）
> 1. `fileLocation_zh_CN.xls`
> 2. `fileLocation_zh.xls`
> 3. `fileLocation.xls`
>
> 也就是说，我们可以为不同地区的用户提供不同的视图文件。

> [!tip] 因为面向二进制文档格式的 View 实现**没有一个统一的模板形式**，所以 Spring MVC 无法提供通用的 View 实现类，只能在抽象父类中提供部分共同逻辑，而具体的模型数据如何融入视图的显示逻辑，则需要子类在相应的模板方法中给出。
> 另外，**面向二进制文档格式的 View 实现没有一个特定于它的 `ViewResolver`**，所以我们通常需要使用**面向多视图类型的 `ViewResolver`**。

**4. 面向 JasperReport 的 View 实现（p518）**

允许输出 JasperReport 生成的各种格式的报表文件：**HTML / CSV / Excel / PDF**。只要在 `ModelAndView` 中将要合并到报表的数据返回，相应 View 实现就会按指定格式输出到客户端。

| 实现类 | 说明 |
| --- | --- |
| `AbstractJasperReportsSingleFormatView`（抽象） | 只负责输出单一类型的报表文件；实现模板读入与数据合并，把不同报表格式的输出通过**模板方法**下发给子类 |
| ↳ `JasperReportsCsvView` | 输出 CSV |
| ↳ `JasperReportsHtmlView` | 输出 HTML |
| ↳ `JasperReportsPdfView` | 输出 PDF |
| ↳ `JasperReportsXlsView` | 输出 Excel |
| `JasperReportsMultiFormatView` | 允许**根据 `ModelAndView` 中某个模型数据的值**决定输出何种格式；默认使用 **`format`** 作为键，可通过 `setFormatKey(String)` 更改 |

```java
ModelAndView mav = new ModelAndView(...);
mav.addObject("format", "pdf");
/* ... */
return mav;
// => JasperReportsMultiFormatView 最终将通过 JasperReportsPdfView 输出 PDF 格式的报表文档
```

> [!info] 建议复习原书表格：第 519 页 - 表 24-2 format 的值与具体 View 实现类之间的关系
> | format 值 | 具体 View 类型 |
> | --- | --- |
> | `csv` | `JasperReportsCsvView` |
> | `html` | `JasperReportsHtmlView` |
> | `pdf` | `JasperReportsPdfView` |
> | `xls` | `JasperReportsXlsView` |
>
> 可通过 `setFormatMappings(Properties)` 更改这一默认映射行为。

```properties
reportView.class=org.springframework.web.servlet.view.jasperreports.JasperReportsPdfView
reportView.url=/WEB-INF/reports/jasperReportTemplate.jasper
reportView.reportDataKey=customJrDataSource
```

> [!note] `reportDataKey` 作为 `ModelAndView` 中 JasperReport 需要的数据源（`JRDataSource`）的键，**通常是必须的**。

**5. 使用 XSLT 技术的 View 实现（p519）**

| 实现类 | 用法 |
| --- | --- |
| `AbstractXsltView` | 需实现一个子类，覆写模板方法 **`Source createXsltSource(...)`**，在该方法中将 Model 中的数据转换为 `javax.xml.transform.Source` 类型返回 |
| `XsltView` | 省却实现子类的麻烦，只需在 `ModelAndView` 中返回指定键标志的 `javax.xml.transform.Source` 实例 |

```java
// 代码清单 24-32：AbstractXsltView 子类
public class SimpleXsltView extends AbstractXsltView {
    @Override
    protected Source createXsltSource(Map model, String root,
            HttpServletRequest request, HttpServletResponse response) throws Exception {
        Document document =
            DocumentBuilderFactory.newInstance().newDocumentBuilder().newDocument();
        Element rootElement = document.createElement(root);
        String author = (String) model.get("Author");
        Element authorNode = document.createElement("author");
        authorNode.setTextContent(author);
        rootElement.appendChild(authorNode);
        return new DOMSource(rootElement);
    }
}
```

```properties
simpleXslt.class=SimpleXsltView
simpleXslt.stylesheetLocation=/WEB-INF/xsl/simpleStyleSheet.xslt
```

```java
// 使用 XsltView：在 ModelAndView 中返回指定键的 Source
ModelAndView mav = new ModelAndView(...);
Source source = ...;
mav.addObject("xmlSource", source);
return mav;
```

```properties
xsltViewDemo.class=org.springframework.web.servlet.view.xslt.XsltView
xsltViewDemo.url=/WEB-INF/xsl/simpleStyleSheet.xslt
xsltViewDemo.sourceKey=xmlSource
```

> [!warning] 使用这两类 View 的主要工作应该在于 **XSLT 式样表文件的编写**，至于 View 的使用只不过是配置一下罢了。不过，不管怎么样，**除非你的应用程序之前有一致的要求，使用 XSLT 终归会强制你提供特定类型的数据，慎用。**

**6. `RedirectView` 和逻辑视图名前缀（p520）**

`org.springframework.web.servlet.view.RedirectView` 会对指定的 URL 做**重定向**操作：

| `http10Compatible` | 重定向实现方式 |
| --- | --- |
| `true` | 直接通过 `HttpServletResponse` 的 **`sendRedirect(...)`** 方法 |
| `false` | 通过设置 **HTTP 状态码（303）** 以及 HTTP Header（**`Location`**）达到同样的目的 |

> [!note] 在此之前，`RedirectView` 会将 `ModelAndView` 中的**模型数据附加到指定的 URL 后部**，然后对 URL 进行编码。

```java
ModelAndView mav = new ModelAndView();
RedirectView view = new RedirectView("addUser.do");
mav.setView(view);
return mav;
```

更简洁的等价写法 —— **在逻辑视图名中使用 `redirect:` 或 `forward:` 前缀**：

```java
ModelAndView mav = new ModelAndView("redirect:addUser.do");
return mav;
```

> [!tip] 当然，我们可能更愿意将逻辑视图名以**注入**的方式取得，这在最初的 simpleFX 实例中我们已经领教过了。

#### 24.5.3 自定义 View 实现（p521）

**场景**：FX 系统中的交易等各类信息需要以报表的形式提供给相应顾客以及后台管理员。用户点击链接后，需要返回相应的 **PDF 或者 CSV** 格式的报表文件进行显示。

> [!question] 为什么 Spring MVC 自带的 `AbstractPdfView` / `AbstractExcelView` / JasperReport 系列都不合适？
> 它们都属于那种**根据 Web 请求实时生成报表文件并输出**的逻辑范畴。但 FX 系统的报表根据法律要求**需要保存 3～5 年的时间**，这些报表将是法律依据，每个顾客的信息、每笔数据的信息都不能遗漏。所以在 FX 系统中，这些报表是通过**批处理（Batch）**在某一个时段全部输出的，输出后的信息保存于数据库中。当前台画面或后台画面请求相应报表文件时，**只需要根据请求信息到数据库中获取具体的文件名，并将对应的文件输出到客户端即可**。

自定义 `View` 实现类 `StaticPdfView`（代码清单 24-33）：

```java
public class StaticPdfView extends AbstractUrlBasedView {
    public StaticPdfView() {
        setContentType("application/pdf");
    }

    @Override
    protected void renderMergedOutputModel(Map model, HttpServletRequest request,
            HttpServletResponse response) throws Exception {
        response.setContentType(getContentType());
        InputStream  ins = new FileInputStream(getUrl());
        OutputStream out = response.getOutputStream();
        IOUtils.copy(ins, out);
        out.flush();
        IOUtils.closeQuietly(ins);
        IOUtils.closeQuietly(out);
    }
}
```

> [!note] 只是根据 `url` 信息读取文件，然后通过 `response` 输出到客户端即可。而 `View` 实现类里面所要做的不就是这些吗？**根据具体场景构建视图内容，然后通过 `HttpServletResponse` 的 `Writer` 或者 `OutputStream`，将构建后的视图内容输出到客户端** —— 就这点儿工作！

> [!note] 为什么不用 `ViewResolver` 来找 `StaticPdfView`（p522）
> - 通常的 `ViewResolver` 实现都继承了 `AbstractCachingViewResolver` **默认开启的缓存功能**，所以通过 `ViewResolver` 来查找并使用 `StaticPdfView` 并非合适的方式；
> - 当前场景中 `StaticPdfView` 所需要的 **`url` 信息是从数据库获取的**，显然无法通过相应 `ViewResolver` 进行定义（当然，不排除其他场景下结合 `ViewResolver` 使用 `StaticPdfView` 的情形）。
>
> 鉴于以上两点，在相应的 **Controller 内部直接构造 `StaticPdfView` 的实例并返回**，或许是比较合适的做法。

`StaticPdfUrlViewController`（代码清单 24-34）：

```java
public class StaticPdfUrlViewController extends AbstractController {
    @Override
    protected ModelAndView handleRequestInternal(HttpServletRequest request,
            HttpServletResponse response) throws Exception {
        ModelAndView mav = new ModelAndView();
        View view = constructView(request);
        mav.setView(view);
        mav.addObject(...);   // 如果必要，添加其他模型数据
        return mav;
    }

    private View constructView(HttpServletRequest request) {
        String pdfFilePath = getPdfFileLocation(request);
        StaticPdfView view = new StaticPdfView();
        view.setUrl(pdfFilePath);
        return view;
    }

    protected String getPdfFileLocation(HttpServletRequest request) {
        // 根据请求从数据库中取得相应的 url 信息
        String url = ...;
        return url;
    }
}
```

> [!note] 在 Controller 中是**直接返回 `View` 实例**还是**返回逻辑视图名**，需要根据情况权衡。**在大多数情况下，推荐使用返回逻辑视图名的做法，但不排除直接返回 `View` 实例的情况。**

> [!warning] 注意（p523）
> 通常，自定义 `View` 实现类需要结合相应的 `ViewResolver` 才能使用，**直接在 `Controller` 中实例化 `View` 并非大部分情况下的做法**。对某类 `View` 来说，完全可以为其单独声明一个 `ViewResolver`，指定合适的优先级别（通过 `order` 属性）。即使现用的 `ViewResolver` 无法满足需要，为某类 `View` 实现类提供自定义的 `ViewResolver` 实现类也并非难事。

> [!question] 自测
> 类似 `StaticPdfView` 这样的 View 实现，除了在 Controller 中直接实例化，**是否可以为其提供一个自定义的 `ViewResolver` 呢？**（提示：`ViewResolver` 接口只有一个 `resolveViewName(viewName, locale)` 方法。）

### 24.6 小结（p523）

> [!abstract] 五虎将
> `HandlerMapping`、`Controller`、`ModelAndView`、`ViewResolver` 和 `View` 可以算是 Spring MVC 框架中的**「五虎将」**，它们共同组成了 Spring MVC 框架的强大躯干。
> 不过，这五个角色**并非 Spring MVC 的全部**，没有了其他角色的支持，Spring MVC 也不会看起来这么饱满。接下来要看 Spring MVC 家族中的其他成员。

## 第25章 认识更多 Spring MVC 家族成员（p524）

> [!tip] 本章定位
> 到目前为止我们主要认识了 Spring MVC 框架的五大主要角色，它们是 `HandlerMapping`、`Controller`、`ModelAndView`、`ViewResolver` 和 `View`，在 `DispatcherServlet` 处理 Web 请求的过程中，它们顺序承担了相应的职责。
> 它们就好像 Spring MVC 的**「骨架」**，有了它们，即使整个框架看起来就像是个「骷髅兵」，在某种程度上已经具备战斗力。为了能够让整个 Spring MVC 框架看起来更加饱满，我们还有一段路程要走。

本章将依次经过的「地点」：

| 成员 | 在流程中的位置 / 作用 |
| --- | --- |
| **`MultipartResolver`** | 位于 `HandlerMapping` **之前**；如果有文件上传的请求，它将会大展身手 |
| **`HandlerInterceptor`** | 对处理流程进行**拦截**，拦截位置有**三个**地方可以选择 |
| **`HandlerAdapter`** | Spring MVC 并不只是支持 `Controller` 一种 Handler 类型，`HandlerAdapter` 可以帮助我们使用**其他类型的 Handler** |
| **`HandlerExceptionResolver`** | 处理具体 Web 请求的过程中相应 Handler 出现异常情况怎么办？它提供一种**框架内的标准处理方式** |
| **`LocaleResolver`** | 有了它，根据用户的 `Locale` 显示不同的视图变得很容易 |
| **`ThemeResolver`** | 用户可以选择不同的**主题（Theme）**，`ThemeResolver` 正是为此而生 |

> [!info] 建议复习原书图表：第 524 页 - 图 25-1 三万英尺鸟瞰 Spring MVC 处理流程的逻辑结构 ／ 第 525 页 - 图 25-2「地图」
> 核心结论：**已经走过的「地点」只有图标、没有文字说明，而要经过的新「地名」则都有标注**（MultipartResolver → HandlerInterceptor → HandlerAdapter → HandlerExceptionResolver → LocaleResolver → ThemeResolver）。

### 25.1 文件上传与 MultipartResolver（p525）

如果要在基于 Spring MVC 的 Web 应用程序中通过表单上传文件，那么 `MultipartResolver` 将是在服务器端处理文件上传的主要组件。

> [!note] 背景：为什么需要 `multipart/form-data`
> HTML 页面中的表单最初所采用的 **`application/x-www-form-urlencoded`** 编码方式，并不足以满足文件上传的需要。所以，**RFC 1867**（`http://www.ietf.org/rfc/rfc1867.html`）在此基础上增加了 **`multipart/form-data`** 编码方式以支持基于表单的文件上传。

```html
<FORM action="..." method="post" enctype="multipart/form-data">
    <INPUT NAME="fileElement" TYPE="file">
    <INPUT TYPE="submit" VALUE="Upload">
</FORM>
```

> [!abstract] 编解码契约
> 客户端浏览器将按照 **RFC 1867** 所规定的格式，对提交表单内容进行编码；**服务器端只需要根据 RFC 1867 规定的格式对请求中的信息进行解码**，就可获得客户端表单提交的数据，包括上传的文件。

既然 RFC 1867 所规定的规则是一定的，我们没有必要每次都根据这一规则分析每一请求中的信息 —— 既然是通用的逻辑，当然也就有通用的类库：

| 类库 | 时期 |
| --- | --- |
| `com.jspsmart.upload`（SmartUpload） | 早期 |
| Oreilly 的 **COS** | 早期 |
| **Commons FileUpload**（`http://commons.apache.org/fileupload/`） | **现在使用最多** |

> [!note] Spring 的抽象
> Spring MVC 框架底层实际上也是使用了以上几种类库，只不过，通过 **`org.springframework.web.multipart.MultipartResolver`** 接口的抽象，Spring MVC 将**具体选用哪一种类库的权利留给了我们**。

#### 25.1.1 使用 MultipartResolver 进行文件上传的简单分析（p526）

```java
public interface MultipartResolver {
    boolean isMultipart(HttpServletRequest request);
    MultipartHttpServletRequest resolveMultipart(HttpServletRequest request)
        throws MultipartException;
    void cleanupMultipart(MultipartHttpServletRequest request);
}
```

**`DispatcherServlet` 的处理时序**

1. Web 请求到达 `DispatcherServlet` 并等待处理时，`DispatcherServlet` 首先会检查能否从自己的 `WebApplicationContext` 中找到一个名称为 **`multipartResolver`**（由 `DispatcherServlet` 的常量 **`MULTIPART_RESOLVER_BEAN_NAME`** 所决定）的 `MultipartResolver` 实例；
2. 如果能够获得一个 `MultipartResolver` 的实例，`DispatcherServlet` 将通过 `MultipartResolver` 的 **`isMultipart(request)`** 方法检查当前 Web 请求是否为 multipart 类型；
3. 如果是，`DispatcherServlet` 将调用 `MultipartResolver` 的 **`resolveMultipart(request)`** 方法，并返回一个 `MultipartHttpServletRequest` 供后继处理流程使用；**否则，直接返回最初的 `HttpServletRequest`**；
4. 后继处理流程中的组件（通常是相应的 `Controller`）使用 `MultipartHttpServletRequest` 处理完相应的 Web 请求后，`DispatcherServlet` 将**保证**调用 `MultipartResolver` 的 **`cleanupMultipart(...)`** 方法，释放处理文件上传过程中所占用的系统资源 —— 这样，整个文件上传的生命周期即告结束。

> [!warning] 注意 bean 名是**固定**的
> 这个 bean 的 id/name **必须是 `multipartResolver`** —— 因为 `DispatcherServlet` 是按 `MULTIPART_RESOLVER_BEAN_NAME` 这个常量值去查找的，与 `ViewResolver`「按类型查找、id 任意」的规则**不同**。

> [!tip] 「偷梁换柱」
> 当 Web 请求类型为 multipart 的时候，`resolveMultipart(request)` 所返回的 `MultipartHttpServletRequest` 将被作为后继处理流程所依赖的 `HttpServletRequest` 而使用 —— 也就是说，对应最初请求的 `HttpServletRequest` 将被**「偷梁换柱」**为 `MultipartHttpServletRequest`。这就是典型的 **`Decorator` 模式**应用。

```java
public interface MultipartHttpServletRequest
        extends HttpServletRequest, MultipartRequest {
}

public interface MultipartRequest {
    Iterator getFileNames();
    MultipartFile getFile(String name);
    Map getFileMap();
}
```

```java
MultipartHttpServletRequest request = (MultipartHttpServletRequest) originalRequest;
MultipartFile file = request.getFile("fileParameter");
```

> [!note] 至于要将 `MultipartFile` 中保存的上传文件存入数据库，还是写入文件系统，那就看个人喜好或者应用场景的需要了。

**Spring MVC 提供的两个实现类**

| 实现类 | 底层类库 | 返回的 Request 类型 |
| --- | --- | --- |
| `org.springframework.web.multipart.commons.CommonsMultipartResolver` | **Commons FileUpload** | `DefaultMultipartHttpServletRequest` |
| `org.springframework.web.multipart.cos.CosMultipartResolver` | **Oreilly COS** | `CosMultipartHttpServletRequest` |

```xml
<bean id="multipartResolver"
      class="org.springframework.web.multipart.commons.CommonsMultipartResolver"
      p:maxUploadSize="1000000"/>
```

> [!note] 要启用 Spring MVC 框架内的文件上传支持，**本质上讲，就是选择以上两个实现类中的哪一个，然后将最终的选择添加到 `DispatcherServlet` 的 `WebApplicationContext`**。每个 `MultipartResolver` 都会有附加的属性定义以限定文件上传的行为（如 `maxUploadSize`），可以参阅 Javadoc 获得详细信息。

#### 25.1.2 文件上传实践（p528）

**第 1 步**：添加一个 `MultipartResolver` 的实例（`CommonsMultipartResolver` 或 `CosMultipartResolver`）到 `DispatcherServlet` 的 `WebApplicationContext` 中。

**第 2 步**：写表单 —— 有了 `MultipartResolver` 返回的 `MultipartHttpServletRequest` 实例，表单中的 `<INPUT TYPE="file" ...>` 元素**完全可以与普通的文本域那样享受同等对待**。

```html
<form:form method="post" enctype="multipart/form-data" action="fileupload.do">
    选择上传文件：<input name="fileToUpload" type="file"/><br/>
    文件说明：<textarea name="comment"></textarea>
    <input name="submit" type="submit" value="上传"/>
</form:form>
```

**方案 A：扩展 `AbstractController`（代码清单 25-1）**

```java
public class FileUploadController extends AbstractController {
    @Override
    protected ModelAndView handleRequestInternal(HttpServletRequest request,
            HttpServletResponse response) throws Exception {
        MultipartHttpServletRequest multipartRequest =
            (MultipartHttpServletRequest) request;
        MultipartFile multipartFile = multipartRequest.getFile("fileToUpload");
        String fileComment = multipartRequest.getParameter("comment");
        byte[] fileContent = multipartFile.getBytes();
        // 根据情况保存到数据库或者其他地方
        ModelAndView mav = new ModelAndView();
        // 添加必要的模型数据以及视图信息
        return mav;
    }
}
```

> [!note] 我们的 Controller 实现看起来与使用 Servlet 处理通常的 Web 请求没有太大差别。
> 但是，在 Spring MVC 的 Controller 家族中，**通常由 `SimpleFormController` 专门处理表单的提交**，所以，扩展 `SimpleFormController` 才是比较合适的做法。不过在此之前，我们得为数据绑定提供一个 **Command 对象**。

**方案 B：扩展 `SimpleFormController`**

Command 对象（代码清单 25-2）：

```java
public class FileUploadingCommand {
    private MultipartFile fileToUpload;
    private String comment;
    // getter 和 setter 方法定义……

    @Override
    public String toString() {
        return new ToStringBuilder(this)
                .append("fileToUpload", fileToUpload)
                .append("comment", comment)
                .toString();
    }
}
```

Controller（代码清单 25-3）：

```java
public class FileUploadFormController extends SimpleFormController {
    public FileUploadFormController() {
        super.setCommandClass(FileUploadingCommand.class);
    }

    @Override
    protected void doSubmitAction(Object command) throws Exception {
        FileUploadingCommand commandBean = (FileUploadingCommand) command;
        MultipartFile multipartFile = commandBean.getFileToUpload();
        String comment = commandBean.getComment();
        FileUtils.writeByteArrayToFile(new File("..."), multipartFile.getBytes());
        // …
    }
}
```

> [!warning] 重构动机（p529）
> 如果将 `type="file"` 类型的 input 绑定到 Spring MVC 框架提供的 `MultipartFile` 类型，**可能会让我们的 Command 对象过于依赖 Spring 框架的 API**。况且，获取 `MultipartFile` 的引用之后，我们依然需要将它按照 `byte[]`（或者数据流 `Stream` 或者字符串）的形式进行存储。所以，为了避免这些不便，我们也可以**直接将 Command 对象中对应的字段类型声明为 `byte[]` 或者 `String` 类型**。

重构后的 Command 对象（代码清单 25-4）：

```java
public class FileUploadingCommand {
    private byte[] fileToUpload;
    private String comment;
    // getter 和 setter 方法定义……

    @Override
    public String toString() {
        return new ToStringBuilder(this)
                .append("fileToUpload", fileToUpload)
                .append("comment", comment)
                .toString();
    }
}
```

为了在数据绑定过程中数据能够成功转型，我们需要为 `DataBinder` 添加相应的**自定义 `PropertyEditor`** 实现 —— 覆写 `SimpleFormController` 的 **`initBinder(...)`** 方法可以达到这个目的。最终版本（代码清单 25-5）：

```java
public class FileUploadFormController extends SimpleFormController {
    public FileUploadFormController() {
        super.setCommandClass(FileUploadingCommand.class);
    }

    @Override
    protected void doSubmitAction(Object command) throws Exception {
        FileUploadingCommand commandBean = (FileUploadingCommand) command;
        byte[] fileContent = commandBean.getFileToUpload();
        String comment = commandBean.getComment();
        FileUtils.writeByteArrayToFile(new File("..."), fileContent);
    }

    @Override
    protected void initBinder(HttpServletRequest request,
            ServletRequestDataBinder binder) throws Exception {
        super.initBinder(request, binder);
        binder.registerCustomEditor(byte[].class, new ByteArrayMultipartFileEditor());
    }
}
```

> [!note] Spring MVC 默认提供的两个自定义 `PropertyEditor` 实现类
> | 实现类 | 负责的转换 |
> | --- | --- |
> | `org.springframework.web.multipart.support.ByteArrayMultipartFileEditor` | `MultipartFile` → **`byte[]`** |
> | `org.springframework.web.multipart.support.StringMultipartFileEditor` | `MultipartFile` → **`String`** |
>
> 如果使用 `StringMultipartFileEditor` 的话，Command 对象中对应文件的属性需要声明为 **`String`** 类型，**这通常对应文本文件上传的情形**。

> [!question] 自测
> 1. `DispatcherServlet` 是按**名字**还是按**类型**查找 `MultipartResolver`？与 `ViewResolver` 的查找方式有何不同？
> 2. `MultipartHttpServletRequest` 让文件上传变得简单的关键是什么？（提示：Decorator 模式 + `MultipartRequest` 接口）
> 3. 为什么推荐把 Command 对象里的文件字段声明为 `byte[]`/`String` 而不是 `MultipartFile`？

### 25.2 Handler 与 HandlerAdapter（p530）

#### 25.2.1 问题的起源（p530）

> [!warning] 澄清事实
> 最初为了降低理解的难度，我们说「`HandlerMapping` 将会通过 `HandlerExecutionChain` 返回一个 `Controller` 用于具体 Web 请求的处理」。现在我们要进一步澄清事实：**`HandlerExecutionChain` 所返回的用于处理 Web 请求的处理对象，可以不只是 `Controller` 一种类型。在 Spring MVC 中，任何可以用于 Web 请求处理的处理对象统称为 `Handler`。`Controller` 是 `Handler` 的一种特殊类型。**

`HandlerMapping` 通过 `HandlerExecutionChain` 所返回的是一个 **`Object` 类型的 Handler 对象**，而并没有限定说只能是 `Controller` 类型。所以，一般意义上讲，任何类型的 Handler 都可以在 Spring MVC 中使用，比如 **Struts 的 Action** 和 **WebWork 的 Action** 等，只要它们是用于处理 Web 请求的处理对象就行。

> [!question] 但这对 `DispatcherServlet` 来说就有问题了
> 它如何来判断我们到底使用的是什么类型的 Handler，又如何决定调用 Handler 对象的哪个方法来处理 Web 请求呢？
> 显然，在 `DispatcherServlet` 中直接硬编码 `if-else` 来枚举每一种可能的 Handler 类型是**不具任何扩展性**的。为了能够以统一的方式调用各种类型的 Handler，`DispatcherServlet` 将不同 Handler 的调用职责转交给了 **`HandlerAdapter`** 这个角色。

```java
public interface HandlerAdapter {
    boolean supports(Object handler);
    ModelAndView handle(HttpServletRequest request, HttpServletResponse response,
                        Object handler) throws Exception;
    long getLastModified(HttpServletRequest request, Object handler);
}
```

> [!abstract] 「接口」如其名
> `HandlerAdapter` 将作为一个**适配器**，屏蔽不同 Handler 类型给 `DispatcherServlet` 所造成的"困扰"（所谓 **Adapter Pattern** 应该也就是为了这种类似的目的吧）。`HandlerAdapter` 得以成为 `DispatcherServlet` 和不同 Handler 的**"中间人"**，要归功于它的两个主要方法，即 **`supports(...)`** 和 **`handle(...)`**。至于 **`getLastModified(...)`** 方法，它的主要目的只是为返回给客户端的 **`Last-Modified`** 这个 HTTP 头提供相应的时间值 —— 如果我们不想支持该功能，**直接返回 `-1`** 即可。

**调用时序（代码清单 25-6，伪代码形式）**

```java
Object handler = <HandlerMapping>.getHandler(request).getHandler();
/* ... */
HandlerAdapter handlerAdapterToUse = null;
HandlerAdapter[] handlerAdapters = ...;
for (HandlerAdapter ha : handlerAdapters) {
    if (ha.supports(handler)) {
        handlerAdapterToUse = ha;
        break;
    }
}
if (handlerAdapterToUse == null) {
    throw exception for no handlerAdapter found to use;
}
ModelAndView mav = handlerAdapterToUse.handle(request, response, handler);
```

> [!note] 收益
> 现在 `DispatcherServlet` 只需要面对 `HandlerAdapter` 提供的**统一接口**，而不需要面对纷繁复杂的 Handler 类型。**支持新的 Handler 类型，意味着只需要为 `DispatcherServlet` 提供新的 `HandlerAdapter` 实现即可** —— 无论我们想在 Spring MVC 中使用什么类型的 Handler，只要同时为 `DispatcherServlet` 提供对应该 Handler 的 `HandlerAdapter` 实现就成，`DispatcherServlet` **无须任何变动**。

> [!question] 待解的三个问题（p531）
> 1. 如果 `Controller` 只是一种特殊类型的 Handler，那么 Spring MVC 是否还提供了其他可用的 Handler 类型呢？如果要提供我们自己的 Handler 类型又需要考虑哪些事情呢？
> 2. 如何实现一个具体的 `HandlerAdapter`？Spring MVC 有提供现成的实现吗？
> 3. 如果想使用自定义的 Handler，并且提供了对应的 `HandlerAdapter` 实现，要通过什么方式告知 `DispatcherServlet` 来使用它们？

#### 25.2.2 深入了解 Handler（p531）

**1. 可用的 Handler 类型**

除了 `Controller`，Spring MVC 还提供了一种与 **WebWork 的 Action** 功能类似的 Handler 实现，即 `org.springframework.web.servlet.mvc.throwaway.ThrowawayController`。该接口只定义了一个方法：

```java
public interface ThrowawayController {
    ModelAndView execute() throws Exception;
}
```

> [!note] `ThrowawayController` 的奥秘倒是不在这个处理方法上
> 使用 `ThrowawayController` 类型的 Handler 的最大优势是，**不需要依赖任何 Servlet API，并且能够为它们定义状态**，这使得 `ThrowawayController` 具有良好的**可测试性**。

```java
public class SuchASimpleThrowawayController implements ThrowawayController {
    private String parameter1;
    private int    parameter2;
    // 其他必要的属性定义……

    public ModelAndView execute() throws Exception {
        // MockService.doSthWith(parameter1, parameter2, ...)
        ModelAndView mav = new ModelAndView();
        // 设置视图及模型数据信息
        return mav;
    }

    public String getParameter1() { return parameter1; }
    public void setParameter1(String parameter1) { this.parameter1 = parameter1; }
    public int getParameter2() { return parameter2; }
    public void setParameter2(int parameter2) { this.parameter2 = parameter2; }
    // getter 和 setter 等方法定义……
}
```

> [!abstract] 分工
> `ThrowawayController` 既提供处理逻辑的实现，又提供处理逻辑所需要的数据声明；**框架类负责使用 Servlet API 提供到 `ThrowawayController` 所声明的数据的绑定**；`ThrowawayController` 实现类只需要使用绑定后的数据即可，根本不需要关心 Servlet API 是什么东西。

> [!warning] 两个关键约束（p532）
> 1. `ThrowawayController` 不同于 `Controller`，它**拥有状态**（这些状态值将由框架提供数据绑定），所以，添加到 `WebApplicationContext` 使用的 `ThrowawayController` 需要使用 **`prototype` 类型的 scope**；
> 2. 顾名思义 `ThrowawayController` 执行后将被**丢弃**，下次有新的 Web 请求需要同一类型的 `ThrowawayController` 处理，将获得一个新的实例。

```xml
<bean id="suchAThrowawayController"
      class="...SuchASimpleThrowawayController"
      scope="prototype"/>
```

> [!warning] 版本提示（重要）
> **在 Spring 2.5 中，`ThrowawayController` 已经是不推荐使用（`deprecated`）状态，预计将在 Spring 3.0 中删除，取而代之的是使用基于注解的 Handler 类型。** 如果你能够升级到 Spring 2.5，那么还是选用基于注解的 Handler 吧！

**2. 自定义 Handler（p532）**

可以说，自定义 Handler 对于 Handler 类型来说**并没有任何限制**，任何我们喜欢的形式都可以。如果不喜欢 `Controller`，也不喜欢 `ThrowawayController`，那么可以定义自己的 `MyHandler`，甚至**不需要强制 Handler 实现任何接口**，仅是一个简单的 POJO 对象，只要能有办法知道该类就是用于 Web 请求处理的 Handler 类就行 —— 比如用**注解**标注一下，然后通过反射机制就可获知哪些对象是用于 Web 请求处理的 Handler：

```java
@Handler
public class AnyType {
    // …
}
```

> [!tip] 关键认知
> 虽说对 Handler **自身**没有任何限制，但是要让我们的 Handler 登上"历史舞台"发挥它的作用，却需要有能够给予帮助的**"左膀右臂"** —— 为我们的 Handler 提供**必要的 `HandlerMapping` 和 `HandlerAdapter`**，这才是真正让 Handler 自身没有任何限制的原因所在。

- **`HandlerMapping` 负责查找相应的 Handler** —— 要想调用 Handler，首先需要提供一个能够识别该 Handler 的 `HandlerMapping` 实现。比如，无论是 `BeanNameUrlHandlerMapping` 还是 `SimpleUrlHandlerMapping`，它们都可以获取并返回 `Controller` 类型或者 `ThrowawayController` 类型的 Handler。如果可以通过它们告知 `DispatcherServlet` 我们的 Handler 存在，那还好；否则，我们就不得不提供一个能够识别我们自己 Handler 类型的 `HandlerMapping`。**Spring 2.5 就提供了特定的 `DefaultAnnotationHandlerMapping`，处理新提供的基于注解的 Handler 的查找。**
- **必须提供一个 `HandlerAdapter`** —— 实际上，并非只有我们的自定义 Handler 要"受此礼遇"，**所有 Spring MVC 框架内的 Handler 都提供有相对应的 `HandlerAdapter` 实现**：

| Handler 类型 | 对应的 HandlerAdapter |
| --- | --- |
| `Controller` | `org.springframework.web.servlet.mvc.SimpleControllerHandlerAdapter` |
| `ThrowawayController` | `org.springframework.web.servlet.mvc.throwaway.ThrowawayControllerHandlerAdapter` |
| Spring 2.5 新增的基于注解的 Handler | `org.springframework.web.servlet.mvc.annotation.AnnotationMethodHandlerAdapter` |

> [!note] 这是一个"传统"，我们也得遵守。不过话又说回来了，**保持框架设计的统一性确实非常重要**。

#### 25.2.3 近看 HandlerAdapter 的奥秘（p533）

实际上，为具体的 Handler 类型提供一个 `HandlerAdapter` 实现类非常简单 —— 主要工作只是调用这个 `HandlerAdapter`"认识"的 Handler 的 Web 请求处理方法，然后将处理结果转换为 `DispatcherServlet` 统一使用的 `ModelAndView` 就行。

**代码清单 25-8：`SimpleControllerHandlerAdapter`**

```java
public class SimpleControllerHandlerAdapter implements HandlerAdapter {
    public boolean supports(Object handler) {
        return (handler instanceof Controller);
    }

    public ModelAndView handle(HttpServletRequest request, HttpServletResponse response,
            Object handler) throws Exception {
        return ((Controller) handler).handleRequest(request, response);
    }

    public long getLastModified(HttpServletRequest request, Object handler) {
        if (handler instanceof LastModified) {
            return ((LastModified) handler).getLastModified(request);
        }
        return -1L;
    }
}
```

> [!note] 逐句解读
> - `supports` 方法决定了它**只认识 `Controller` 一个人**，所以，在 `handle(...)` 方法中，直接将 `Object` 类型的 Handler 强制转型为 `Controller`，然后调用其 `handleRequest(...)` 即可。
> - 因为 `Controller` 的 `handleRequest(...)` 方法可以返回已经组装好的 `ModelAndView`，所以就直接返回了。
> - `getLastModified(...)`：如果 Handler 同时实现了 `LastModified` 接口则委托之，否则返回 `-1`（不支持）。

**代码清单 25-9：假设要在 Spring MVC 中使用 Struts 1.x 的 Action 作为 Handler**

```java
public class StrutsActionHandlerAdapter implements HandlerAdapter {
    public boolean supports(Object handler) {
        return (handler instanceof Action);
    }

    public ModelAndView handle(HttpServletRequest request,
            HttpServletResponse response, Object handler) throws Exception {
        Action action = (Action) handler;
        ActionMapping actionMapping = getActionMapping();
        ActionForm actionForm = createAndBindToActionForm(request, response);
        ActionForward forward =
            action.execute(actionMapping, actionForm, request, response);
        View view = constructViewAccordingToActionForward(forward);
        return new ModelAndView(view);
    }

    public long getLastModified(HttpServletRequest req, Object handler) {
        return -1;
    }

    private ActionForm createAndBindToActionForm(HttpServletRequest request,
            HttpServletResponse response) { /* … */ }

    private ActionMapping getActionMapping() { /* … */ }

    private View constructViewAccordingToActionForward(ActionForward forward) { /* … */ }
}
```

> [!abstract] 结论（p535）
> 显然，**只要能够给出对应的 `HandlerAdapter` 实现，任何类型的 Handler 都可以纳入 Spring MVC 使用。**

#### 25.2.4 告知 Handler 与 HandlerAdapter 的存在（p535）

三步走：

| 步骤 | 内容 |
| --- | --- |
| ① 提供能"感知"我们 Handler 的 `HandlerMapping` | 如果现有 `HandlerMapping` 实现可以"感知"到我们的 Handler，则可以省去自定义 `HandlerMapping` 的工作；**但依然需要将使用的 `HandlerMapping` 添加到 `DispatcherServlet` 的 `WebApplicationContext` 中**，除非我们使用默认的 `BeanNameUrlHandlerMapping` |
| ② 提供能调用该 Handler 类型的 `HandlerAdapter` | 同样是通过**将 `HandlerAdapter` 实现类添加到 `WebApplicationContext`** 完成 |
| ③ 把每个 Handler 都添加到 `DispatcherServlet` 的 `WebApplicationContext` 中 | 当然，如果你的 `HandlerMapping` 不需要容器的支持也可以返回一个可用的 Handler 实例，那么这一步可以免掉 |

```xml
<bean id="anyName" class="...MyHandlerAdapter">
    <!-- 必要的属性设置 -->
</bean>
```

> [!note] 后备默认 `HandlerAdapter`（p535-536）
> 可以向 `DispatcherServlet` 的 `WebApplicationContext` 中添加**多个** `HandlerAdapter`，`DispatcherServlet` 将**根据类型自动检测**容器内可用的 `HandlerAdapter` 实例。如果无法找到可用的 `HandlerAdapter`，`DispatcherServlet` 将启用后备的几个**默认** `HandlerAdapter` 实现：
> - `org.springframework.web.servlet.mvc.HttpRequestHandlerAdapter`
> - `org.springframework.web.servlet.mvc.SimpleControllerHandlerAdapter`
> - `org.springframework.web.servlet.mvc.throwaway.ThrowawayControllerHandlerAdapter`
> - `org.springframework.web.servlet.mvc.annotation.AnnotationMethodHandlerAdapter`

> [!warning] 关键陷阱（p536）
> 也就是说，如果使用的 Handler 是现存 Handler 类型，那么无须在 `DispatcherServlet` 的 `WebApplicationContext` 中做任何配置，默认的 `HandlerAdapter` 已经足够了。**不过，如果需要添加这些 `HandlerAdapter` 类型之外的 `HandlerAdapter` 实现，并且我们依然希望同时使用这些默认 `HandlerAdapter` 所支持的 Handler 的话，那就需要在添加我们的自定义 `HandlerAdapter` 的基础上，同时添加以上几种默认的 `HandlerAdapter` 实现**（见代码清单 25-10）。

```xml
<bean id="anyName" class="...MyHandlerAdapter">
    <!-- 必要的属性设置 -->
</bean>
<bean id="..." class="org.springframework.web.servlet.mvc.HttpRequestHandlerAdapter">
    <!-- 必要的属性设置 -->
</bean>
<bean id="..." class="org.springframework.web.servlet.mvc.SimpleControllerHandlerAdapter">
    <!-- 必要的属性设置 -->
</bean>
<bean id="..." class="org.springframework.web.servlet.mvc.throwaway.ThrowawayControllerHandlerAdapter">
    <!-- 必要的属性设置 -->
</bean>
<bean id="..." class="org.springframework.web.servlet.mvc.annotation.AnnotationMethodHandlerAdapter">
    <!-- 必要的属性设置 -->
</bean>
```

> [!question] 自测
> 1. `HandlerMapping` 返回的 Handler 是什么类型？为什么 `DispatcherServlet` 不能直接调用它？
> 2. `HandlerAdapter` 三个方法各自的职责？`getLastModified` 返回 `-1` 意味着什么？
> 3. 一旦自己注册了自定义 `HandlerAdapter`，为什么必须把 4 个默认 Adapter 也一并显式注册？

### 25.3 框架内处理流程拦截与 HandlerInterceptor（p536）

前面已经讲述了，`HandlerMapping` 返回的用于处理具体 Web 请求的 Handler 对象，是通过一个 **`HandlerExecutionChain`** 对象进行封装的（这在 `HandlerMapping` 的接口定义上可以看出来），我们却一直没有对这个 `HandlerExecutionChain` 做进一步的解释 —— 现在是彻底揭开这个谜团的时候了。

> [!abstract] `HandlerExecutionChain` 的真身
> 说白了，`HandlerExecutionChain` 就是一个**数据载体**，它包含了两方面的数据：
> 1. 用于处理 Web 请求的 **Handler**；
> 2. **一组随同 Handler 一起返回的 `HandlerInterceptor`** —— 这组 `HandlerInterceptor` 可以在 Handler 的执行前后对处理流程进行**拦截**操作。

```java
public interface HandlerInterceptor {
    boolean preHandle(HttpServletRequest request, HttpServletResponse response,
                      Object handler) throws Exception;
    void postHandle(HttpServletRequest request, HttpServletResponse response,
                    Object handler, ModelAndView modelAndView) throws Exception;
    void afterCompletion(HttpServletRequest request, HttpServletResponse response,
                         Object handler, Exception ex) throws Exception;
}
```

| 拦截方法 | 执行时机 | 能否阻断流程 | 典型用途 |
| --- | --- | --- | --- |
| **`preHandle(...)`** | 在相应的 `HandlerAdapter` 调用具体的 Handler 处理 Web 请求**之前** | **能**（唯一能阻断的地方） | 必要条件检查、权限校验 |
| **`postHandle(...)`** | `HandlerAdapter` 调用具体 Handler 处理完 Web 请求**之后**，并且在**视图的解析和渲染之前** | **不能**（返回 `void`） | 获取 `ModelAndView` 并做后处理：添加统一的模型数据、变更已有数据 |
| **`afterCompletion(...)`** | 框架内整个处理流程结束之后，**或者说视图都渲染完了的时候**；**不管是否发生异常都会执行** | **不能**（返回 `void`，且已是尾声） | 统一的异常处理（可拿到 `Exception` 引用）、资源清理 |

> [!note] `preHandle` 的 boolean 返回值语义（p537）
> - **`true`** 表明允许后继处理流程继续执行。如果当前 `HandlerInterceptor` 位于所在 `HandlerInterceptor` 链之前或者中间位置，那么后继 `HandlerInterceptor` 的 `preHandle(...)` 将继续执行。如果 `HandlerInterceptor` 是所在 `HandlerInterceptor` 链的**最后一个**，那么处理 Web 请求的 Handler 将允许执行。
> - **`false`** 表明 `preHandle(...)` 方法**不允许后继流程的继续执行**，包括 `HandlerInterceptor` 链中的其他 `HandlerInterceptor` 以及其后的 Handler。在这种情况下，通常认为 **`preHandle(...)` 方法内部已经自行处理掉了当前的 Web 请求**。当然，**通过抛出相应的异常的方式，也可以达到与返回 `false` 同样的阻断效果**。

> [!info] 建议复习原书图表：第 524 页 - 图 23-2（原书如此标注）/ 第 536 页 HandlerInterceptor 的三个拦截位置
> 核心结论：三个拦截点分别是 Handler **执行前**、Handler **执行后（视图渲染前）**、**整个流程完成后（视图渲染后）**。

#### 25.3.1 可用的 HandlerInterceptor 实现（p537）

做任何事情之前我们都会先去找一下有没有现成的"锤子"。通过查看 `HandlerInterceptor` 的继承层次，我们可以发现四五个实现类：`UserRoleAuthorizationInterceptor`、`WebContentInterceptor`、`LocaleChangeInterceptor` 以及 `ThemeChangeInterceptor` 等（后两者留待 `LocaleResolver` 和 `ThemeResolver` 章节）。

**`org.springframework.web.servlet.handler.UserRoleAuthorizationInterceptor`**

- 允许我们通过 `HttpServletRequest` 的 **`isUserInRole(...)`** 方法，使用指定的一组**用户角色（UserRoles）**对当前请求进行验证；
- 如果验证通不过，将**默认返回 HTTP 的 403 状态码，即 forbidden**；
- 可通过覆写 **`handleNotAuthorized(...)`** 方法改变这种默认行为，比如将请求导向一个信息页面；
- 将**循环遍历**这组指定的用户角色对当前请求进行验证。

```xml
<bean id="userRolesAuthHandlerInterceptor"
      class="org.springframework.web.servlet.handler.UserRoleAuthorizationInterceptor">
    <property name="authorizedRoles">
        <list>
            <value>Admin</value>
        </list>
    </property>
</bean>
```

**`org.springframework.web.servlet.mvc.WebContentInterceptor`（p538）**

对处理流程的拦截主要做三件事情：

| 检查项 | 配置方式 | 不通过时的行为 |
| --- | --- | --- |
| **请求方法类型**是否在支持方法之列 | `setSupportedMethods(...)` | 抛出 **`HttpRequestMethodNotSupportedException`** 从而阻断后继处理流程。通常用于进一步限定请求的方法类型，比如设 `supportedMethods` 只为 `POST` 一种，不支持 GET 或其他 |
| **必要的 Session 实例** | `requireSession` 属性设为 `true` | 若当前请求不能返回一个已经存在的 Session 实例，抛出 **`HttpSessionRequiredException`** 阻断后继处理流程 |
| **缓存时间**，并通过设置相应 HTTP 头（Header）控制缓存行为 | `setCacheSeconds(...)` | 通过设置用于缓存管理的 HTTP 头对请求内容对应的缓存行为进行管理；可通过 **`useCacheControlHeader`** 或 **`useExpiresHeader`** 属性进一步明确是使用 HTTP 1.1 的 **Cache-Control** 指令还是 HTTP 1.0 的 **Expires** 指令 |

```xml
<bean id="webContentInterceptor"
      class="org.springframework.web.servlet.mvc.WebContentInterceptor"
      p:cacheSeconds="30" p:supportedMethods="POST"/>
```

> [!note] 除此之外，我们还可以通过 **`setCacheMappings(...)`** 方法，进一步明确指定**不同请求与其缓存时间之间的细粒度映射关系**。

> [!warning] 注意
> **`UserRoleAuthorizationInterceptor` 和 `WebContentInterceptor` 都是只在 `preHandle(...)` 拦截方法中实现了相应的拦截逻辑** —— 我想，你应该已经从它们能够"阻断后继处理流程"的功能上看出这一点。

#### 25.3.2 自定义实现 HandlerInterceptor（p538）

**业务场景**：FX 系统宣称全天 24 小时都可交易，但实际上，每天都会有少量的时间用于做 **rollover** 操作，以便对系统状态进行调整。而**这段时间是不能为顾客提供交易服务的**。所以要对顾客的交易行为进行限制：当市场处于关闭状态的时候，将不予处理用户的请求。

**代码清单 25-11：`MarketAccessInterceptor`**

```java
public class MarketAccessInterceptor extends HandlerInterceptorAdapter {
    private static final Log logger = LogFactory.getLog(MarketAccessInterceptor.class);
    private String marketClosedPageUrl;
    private IMarketStatusMonitor marketStatusMonitor;

    @Override
    public boolean preHandle(HttpServletRequest request,
            HttpServletResponse response, Object handler) throws Exception {
        if (getMarketStatusMonitor().isMarketClosed()) {
            InternalResourceView view = new InternalResourceView();
            view.setUrl(getMarketClosedPageUrl());
            view.render(null, request, response);
            if (logger.isInfoEnabled()) {
                logger.info("since market has been close, "
                    + "we will redirect the user request to market-close information page.");
            }
            return false;
        }
        return true;
    }
    // getter 和 setter 方法定义……
}
```

```xml
<bean id="marketAccessInterceptor"
      class="cn.spring21.simplefx.interceptor.MarketAccessInterceptor">
    <property name="marketClosedPageUrl"
              value="/WEB-INF/jsp/marketCloseNotification.jsp"/>
    <property name="marketStatusMonitor" ref="marketStatusMonitor"/>
</bean>
```

> [!note] `IMarketStatusMonitor` 提供了检查市场状态所需要的服务，至于是让它通过检查数据库状态还是检查其他数据源来完成这项使命，那就不是 `MarketAccessInterceptor` 所要关心的啦！
> `marketClosedPageUrl` 属性指定市场关闭后请求将被转向的信息页面路径，因为我们在 `MarketAccessInterceptor` 内部通过 `InternalResourceView` 来渲染视图，所以指定的路径指向 **JSP** 形式的视图模板。不过，如果想要 `MarketAccessInterceptor` 拥有更好的扩展性，**改为直接注入相应的 `View` 也无妨**。

> [!tip] 为什么继承 `HandlerInterceptorAdapter` 而不是直接实现 `HandlerInterceptor`？（p539）
> 实际上，如果你足够细心的话，就会发现这是 **Java 平台 API 设计上的一个"光荣传统"**：对于那些需要经常被扩展、而又包含多个方法需要实现的接口声明，通常情况下，使用者并非每次都希望提供所有接口方法的实现逻辑。为了避免在实现这些接口的时候每次都要去实现接口定义中的所有方法，对应 API 的设计者通常都会提供一个 **`XXXAdapter` 类专门用于子类化的需要**，避免实现所有接口方法的烦琐。
> - 典型例子：AWT/Swing 中的各种事件监听器（`EventListener`）接口定义通常都会定义多个事件回调方法，`java.awt.event.MouseListener` 就定义了 5 个：`mouseClicked` / `mousePressed` / `mouseReleased` / `mouseEntered` / `mouseExited`。但通常我们可能只希望处理鼠标点击等一两个动作，每次直接实现 `MouseListener` 接口则比较烦琐 —— **`MouseAdapter`** 将帮助我们减轻子类化时候的"压力"，直接继承它然后覆写需要实现的那个方法即可。
>
> ⚠️ **只不过，不要将它与 Adapter 模式（Adapter Pattern）里的那个 Adapter 相混淆！** —— `HandlerInterceptorAdapter` 是"空实现基类（用于子类化）"，`HandlerAdapter` 才是适配器模式。

#### 25.3.3 HandlerInterceptor 寻根（p540）

`HandlerInterceptor` 和 Handler 实际上**"本是同根生"**。如果我们从 `HandlerInterceptor` 所处的位置溯源而上（按照 **`HandlerInterceptor` → `HandlerExecutionChain` → `HandlerMapping`** 的顺序），则会发现 **`HandlerMapping` 是其最终的发源地**：

> [!abstract] 关键结论
> **`AbstractHandlerMapping`** 作为几乎所有 `HandlerMapping` 实现类的父类，提供了 **`setInterceptors(...)`** 方法以接受一组指定的 `HandlerInterceptor` 实例。所以，要使我们的 `HandlerInterceptor` 发挥作用，**只要将它添加到相应的 `HandlerMapping` 即可**。

```xml
<bean id="handlerMapping"
      class="org.springframework.web.servlet.handler.BeanNameUrlHandlerMapping">
    <property name="interceptors">
        <list>
            <ref bean="userRolesAuthHandlerInterceptor"/>
            <ref bean="webContentInterceptor"/>
            <ref bean="marketAccessInterceptor"/>
        </list>
    </property>
</bean>
```

> [!note] 这些指定的 `HandlerInterceptor` 将**随同处理具体 Web 请求的 Handler 一起返回**（以 `HandlerExecutionChain` 的形式），并对 Web 请求的处理流程进行拦截。

> [!tip] 结合 Chaining Of HandlerMapping 细化拦截范围（p541）
> 我们可以在同一 Spring MVC 应用程序中指定**多个拥有不同优先级的 `HandlerMapping`**，每个 `HandlerMapping` 管理自己所负责的一组 Web 请求处理的映射关系。在 `HandlerInterceptor` 结合 `HandlerMapping` 的这一特性之后，**就可以细化 Web 请求处理流程的拦截范围** —— 我们可以只赋予某一 `HandlerMapping` 相应的 `HandlerInterceptor` 实例，这样，该 `HandlerInterceptor` 就可以**只拦截这一 `HandlerMapping` 所管理的那一组处理 Web 请求的 Handler**。相对于只有一个 `HandlerMapping` 的情况，这样的处理方式使 `HandlerInterceptor` 的使用更加地灵活。

#### 25.3.4 HandlerInterceptor 之外的选择（p541）

在 Spring MVC 中，**并非只有 `HandlerInterceptor` 才能对 Web 请求的处理流程进行拦截并做相应的处理**。既然 Spring MVC 同样基于 Servlet API 构建，那么 Servlet 提供的规范设施自然也可以在使用 Spring MVC 的 Web 应用程序中使用 —— 能够提供拦截能力的 Servlet 标准组件 **`Filter`**，就成为使用 `HandlerInterceptor` 之外的选择。

| 维度 | `HandlerInterceptor` | Servlet `Filter` |
| --- | --- | --- |
| 位置 | 位于 **`DispatcherServlet` 之后**（`DispatcherServlet` 内部） | 位于 **`DispatcherServlet` 之前** |
| 拦截粒度 | **细粒度**：Handler 执行**之前**、Handler 执行**之后**、整个 `DispatcherServlet` 内部处理流程**完成时**，共 3 个插入点 | **粗粒度**：只能对进出 Servlet 的请求做"宏观调控" |
| 拦截范围 | 指定给 `HandlerMapping`，可对 `HandlerMapping` 所管理的**多组映射处理关系**进行拦截；结合 Chaining 可对不同 `HandlerMapping` 应用不同 Interceptor | 常被映射到某个 servlet，或者**一组符合某种 URL 匹配模式的访问资源** |
| 执行优先级 | 较低 | **更高**（在 servlet 层面拦截 `DispatcherServlet`） |
| 生命周期管理 | 由 Spring IoC 容器管理，可享受依赖注入 | 由 **Web 容器**管理，需要在 `web.xml` 中配置 |
| 适用场景 | 需要**细化处理流程**的拦截逻辑时 | 对 Web 应用程序中的一些**普遍关注点**进行统一处理 |

> [!abstract] 一句话总结（p542）
> **`HandlerInterceptor` 带给我们的是一种具有高灵活性的细粒度的请求处理流程拦截方案**；而 `Filter` 提供的拦截方式更像是一种对 Web 应用程序的**"宏观调控"**。通常情况下，使用 `Filter` 对于 Web 应用程序中的一些普遍关注点进行统一处理是比较适合的，**一旦需要细化处理流程的拦截逻辑，可以再转而求助于 `HandlerInterceptor`**。

**`DelegatingFilterProxy`：让 Filter 也能享受 IoC 服务（p542）**

> [!question] 痛点
> `Filter` 是 Servlet 标准组件，需要在 `web.xml` 中配置，这就意味着其生命周期管理更多是由 **Web 容器**进行管理的。如果我们的 `Filter` 在实现期间需要某些服务的支持，尤其是当前 Spring MVC 应用的 `WebApplicationContext` 中的某些服务的支持，我们不得不采用某种**过度耦合的绑定机制或者查找方式**来获取这些服务的支持。

`org.springframework.web.filter.DelegatingFilterProxy` 应运而生：

- 顾名思义，它的作用是**作为一个 Filter 的 Proxy 对象**，当真正需要执行拦截操作的时候，它将把具体的工作**委派**给它所对应的一个 Filter 委派对象；
- 在物理结构上，`DelegatingFilterProxy` 位于 **`web.xml`** 中承担 Filter 的原始使命，而它所委派的那个 Filter 对象（做实际工作的那个家伙）却可以**置身于 `WebApplicationContext` 中，充分享受 Spring 的 IoC 容器所提供的各项服务**；
- 基本上所有"脏活儿"（dirty work）都是由 `DelegatingFilterProxy` 来做的，包括：从绑定到 `ServletContext` 的 `WebApplicationContext` 中获取其将使用的 Filter 委派对象，然后读取原始的 Filter 配置信息，并设置给委派对象使用等。只有在这些准备工作都完成之后，我们才能使用真正依赖的那个 Filter 对象。

**代码清单 25-12：享受 IoC 服务的 Filter 实现类**

```java
public class AnyFilter implements Filter {
    private IAuthorityService authorityService;
    private IAnySerivce        anyServiceYouWant;

    public void init(FilterConfig config) throws ServletException {
        // 如果需要的话，做必要的初始化工作
    }

    public void doFilter(ServletRequest request, ServletResponse response,
            FilterChain filterChain) throws IOException, ServletException {
        // 使用注入的服务实现相应的逻辑
        filterChain.doFilter(request, response);
    }

    public void destroy() {
        // 可能必要的对象销毁逻辑
    }

    public IAuthorityService getAuthorityService() { return authorityService; }
    public void setAuthorityService(IAuthorityService authorityService) {
        this.authorityService = authorityService;
    }
    public IAnySerivce getAnyServiceYouWant() { return anyServiceYouWant; }
    public void setAnyServiceYouWant(IAnySerivce anyServiceYouWant) {
        this.anyServiceYouWant = anyServiceYouWant;
    }
}
```

> [!info] 建议复习原书图表：第 541 页 - 图 23-3（原书如此标注）Servlet Filter 与 HandlerInterceptor 的位置对比 ／ 第 542 页 - 图 25-4 `DelegatingFilterProxy` 与其 Filter 委派对象之间的关系
> 核心结论：**`DelegatingFilterProxy` 在 `web.xml` 中占位，真正的 Filter 实现活在被 Spring 管理的 `WebApplicationContext` 里**，从而可以自由注入服务。

> [!question] 自测
> 1. `HandlerExecutionChain` 到底装着哪两样东西？
> 2. 三个拦截方法里，**唯一能阻断流程**的是哪个？返回 `false` 时框架认为发生了什么？
> 3. 自定义 Interceptor 时为什么推荐继承 `HandlerInterceptorAdapter`？它和 `HandlerAdapter`（适配器模式）是一回事吗？
> 4. Interceptor 要挂在哪里才会生效？（提示：溯源到 `AbstractHandlerMapping`）

只要将我们自己的 Filter 实现添加到 `WebApplicationContext` 管理，该 Filter 实现类就可获得所需要的依赖注入：

```xml
<bean id="anyCustomerFilter" class="...AnyFilter">
    <property name="authorityService" ref="..."/>
    <property name="anyServiceYouWant" ref="..."/>
</bean>
```

> [!note] **委派关系如何确定？（p543）**
> 要想让这个原来本该在 `web.xml` 中配置生效、而现在却在 `WebApplicationContext` 中的 Filter 发挥作用，我们需要让它与 `DelegatingFilterProxy` 发生关系才行。而让 `WebApplicationContext` 中的 Filter 实例成为 `DelegatingFilterProxy` 的代理对象的**默认关系标志，就是容器中 Filter 实例的 `beanName`** —— **只需要保证其 `beanName` 与 `DelegatingFilterProxy` 所对应的 `<filter-name>` 的值相同，就能确定二者之间的委派关系**。

**代码清单 25-13：`DelegatingFilterProxy` 在 `web.xml` 中的配置**

```xml
<filter>
    <filter-name>anyCustomerFilter</filter-name>
    <filter-class>org.springframework.web.filter.DelegatingFilterProxy</filter-class>
</filter>
<filter-mapping>
    <filter-name>anyCustomerFilter</filter-name>
    <url-pattern>*</url-pattern>
    <!-- 或者 <servlet-name>*</servlet-name> -->
</filter-mapping>
```

> [!note] `DelegatingFilterProxy` 将根据 `<filter-name>` 的值到 `WebApplicationContext` 中抓取对应的 Filter 实例作为其委派对象来使用，在这里也就是 `anyCustomerFilter` 所对应的 Filter 实例。

> [!warning] 生命周期管理的差异（p544）
> 在使用 `DelegatingFilterProxy` 的场景中，**具体 Filter 实例的生命周期默认是由 `WebApplicationContext` 容器进行管理的** —— 也就是说，Filter 的标准生命周期管理方法 `init(...)` 和 `destroy()`，对于 `WebApplicationContext` 容器来说**没有特殊的意义**，`DelegatingFilterProxy` 默认**不负责调用**具体 Filter 实例的这两个方法。
>
> 如果我们希望改变这一场景中默认的生命周期管理方式（即希望由默认的 `WebApplicationContext` 容器管理**转向原始的 Web 容器管理**），那么可以通过将 `DelegatingFilterProxy` 的 **`targetFilterLifecycle`** 属性值从默认的 `false` 设置为 `true` 以完成这一转变：

```xml
<filter>
    <filter-name>anyCustomerFilter</filter-name>
    <filter-class>org.springframework.web.filter.DelegatingFilterProxy</filter-class>
    <init-param>
        <param-name>targetFilterLifecycle</param-name>
        <param-value>true</param-value>
    </init-param>
</filter>
```

此时 `DelegatingFilterProxy` 从 `WebApplicationContext` 中获取到 Filter 委派对象实例之后，将负责调用该委派对象的 `init(...)` 初始化方法，销毁的操作也是同样道理。

> [!note] 除 `DelegatingFilterProxy` 之外，Spring MVC 还在 `org.springframework.web.filter` 包中提供了**多个** Filter 实现类，我们可以在实际开发中根据情况选用它们，详细情况可参考 Spring 框架提供的 Javadoc 文档。

### 25.4 框架内的异常处理与 HandlerExceptionResolver（p544）

在介绍下一位出场选手之前，我们先来简单回顾一下之前讲述的两种 Handler 类型的定义：

```java
public interface Controller {
    ModelAndView handleRequest(HttpServletRequest request, HttpServletResponse response)
        throws Exception;
}

public interface ThrowawayController {
    ModelAndView execute() throws Exception;
}
```

> [!quote] 《Effective Java》中的异常处理最佳实践
> **总是要单独地声明被检查的异常，并且利用 Javadoc 的 `@throws` 标记准确地记录下每个异常被抛出的条件。如果一个方法可能会抛出多个异常类，那么不要使用"快捷方式"，即声明它会抛出这些异常类的某个超类。作为一个极端的例子，永远不要声明一个方法"throws Exception"，或者更差的做法，"throws Throwable"。**

> [!question] 矛盾：Handler 接口直接 `throws Exception`，不是明显违反最佳实践吗？
> 对于上面的 Handler 处理方法定义来说，直接抛出异常的做法看起来直接违反了这段描述所倡导的异常处理最佳实践标准，而且**框架开发者也承认这一点**。不过，让我们换一个角度再来看这样的接口设计：
> 作为框架类的 Handler，其应用的场景可能千差万别，而且在处理各个场景的 Web 请求的过程中，Handler 自身或者 Handler 所依赖的各种业务对象所可能抛出的 **checked exception** 也是不一而足。试想，如何让 Handler 来预知那些可能抛出的异常类型呢？**就好像牛顿当年只能感慨"我能够计算出天体的运行轨迹，却难以预料到……"一样**，如果让 Handler 还去走最佳实践的那条路，显然后果也好不到哪里去，而且应该根本就达不到最初所设想的目的。所以，框架实现者可能不得不"退而求其次"，转而 `throws Exception`。
> **而且，这并非尽是坏处** —— 现在的 Handler 接口**不会对所有可能抛出的异常类型做任何的限制**。

> [!tip] 想限定异常类型？照样可以
> 虽然最为顶层的 Handler 接口定义直接 `throws Exception`，但如果愿意，我们依然可以通过覆写 Handler 的子类来进一步限定处理方法可能抛出的异常类型：

```java
public class ExceptionRaisingController extends AbstractController {
    @Override
    protected ModelAndView handleRequestInternal(HttpServletRequest arg0,
            HttpServletResponse arg1) throws TradeRateExpireException {
        throw new TradeRateExpireException("test exception");
        // …
    }
}
```

对于类似的子类实现，使用它们的**客户端代码**同样可以明确所要处理的具体异常情况。

> [!abstract] 最强后盾
> 当然，Handler 接口定义能够如此设计和实现，其背后**最强大的支持者当属即将登场的 `HandlerExceptionResolver`** —— 是它提供的框架内统一的异常处理方式，让 `throws Exception` 看起来更加"理直气壮"。

#### `HandlerExceptionResolver` 的作用范围与定位（p545）

```java
public interface HandlerExceptionResolver {
    ModelAndView resolveException(HttpServletRequest request,
                                   HttpServletResponse response,
                                   Object handler, Exception ex);
}
```

| 要点 | 说明 |
| --- | --- |
| **处理范围** | **仅限于 Handler 查找以及 Handler 执行期间**（图 25-2 中矩形所圈定的范围） |
| **与 Handler 的关系** | 最不一般 —— 它们就好像**双子座两兄弟**：如果 Handler 执行过程中没有任何异常，将以 `ModelAndView` 的形式返回后继流程要用的视图和模型数据信息；**一旦出现异常情况，`HandlerExceptionResolver` 将接手异常情况的处理，处理完成后，将同样以 `ModelAndView` 的形式返回后继处理流程要使用的视图和模型数据信息** |
| **唯一区别** | `HandlerExceptionResolver` 所返回的 `ModelAndView` 中所包含的信息是**错误信息页面**和**相关异常的信息** |
| **后续流程** | 与 Handler 处理后返回的 `ModelAndView`"殊途同归" —— 之后 `DispatcherServlet` 将寻求 `ViewResolver` 和 `View` 对这些返回的信息进行处理 |

> [!note] "试想一下，不是兄弟，`HandlerExceptionResolver` 为什么要专门替 Handler 收拾各种烂摊子呢？"

#### `SimpleMappingExceptionResolver`（p546）

从 `HandlerExceptionResolver` 的"家谱"上看，它在 Spring MVC 框架中有点儿"人丁不旺"的意思 —— 框架**只提供了 `org.springframework.web.servlet.handler.SimpleMappingExceptionResolver` 这一个可用的实现类**。不过，通常情况下，它已经足够完成主要使命了。

**核心机制**：使用 **`Properties`** 来管理**具体异常类型**与**所要转向的错误页面**之间的映射对应关系。大部分情况下，通过 `Properties` 类型的 **`exceptionMappings`** 属性指定具体的映射关系，将是使用它进行异常处理所要做的**主要的工作**。

**代码清单 25-14：`SimpleMappingExceptionResolver` 的使用配置示例**

```xml
<bean name="handlerExResolver"
      class="org.springframework.web.servlet.handler.SimpleMappingExceptionResolver">
    <property name="defaultErrorView" value="defaultErrorViewName"/>
    <property name="exceptionMappings">
        <props>
            <prop key="TradeRateExpireException">tradeRateExpireErrorPage</prop>
            <!-- … -->
            <prop key="java.lang.Exception">.*</prop>
        </props>
    </property>
</bean>
```

> [!note] `SimpleMappingExceptionResolver` 内部将**遍历 `exceptionMappings` 的所有元素，寻找其中与当前抛出的异常类型"最接近"的映射项**，并将其对应的值作为错误信息页面的逻辑视图名，然后封装到 `ModelAndView` 中返回以供后继处理流程使用。

> [!warning] ⚠️ 重大陷阱：异常匹配不是类型匹配，而是**类名的字符串局部匹配**（p546-547）
> `SimpleMappingExceptionResolver` 在将当前抛出的异常类型与 `exceptionMappings` 中相应映射进行匹配的时候，**采用的不是类型匹配，而是根据类名进行匹配**；更进一步说，是**使用类名字符串的局部匹配原则**。
>
> 假设我们有如下映射关系：
> | 映射键 | 映射值 |
> | --- | --- |
> | `Exception` | `page1` |
> | `TradeRateExpireException` | `page2` |
> | `exceptions.TradeRateExpireException` | `page3` |
>
> 如果当前抛出的异常类型是 `a.b.c.exceptions.TradeRateExpireException`，那么最终匹配结果**可能不是我们想要的 `page2`，而是 `page1`**。
>
> **为什么？** `SimpleMappingExceptionResolver` 使用 `String` 的 **`indexOf(...)`** 方法来判断当前抛出异常类型的类名（`a.b.c.exceptions.TradeRateExpireException`）是否在 `exceptionMappings` 所指定的各项映射中的**键值**中存在，如果存在的话，则首先认为存在的映射项为匹配结果，并且同时**限定查找的 `depth` 的上下限**。如果余下的其他映射项的匹配不足以进一步缩小 `depth` 的上下限，那么最初的匹配结果将作为最终结果。
> 在我们的映射中，对 `Exception` 的匹配已经将 `depth` 的上下限限定在了 **`[0, 0]`**，所以即使下面有更加合适的匹配结果，也不能够进一步缩小该 `depth` 上下限范围，那么 `Exception` 对应的 `page1` 就作为结果返回。而实际上，我们想要的是 `TradeRateExpireException`，甚至于最差也应该是 `exceptions.TradeRateExpireException`。
>
> **显然 `SimpleMappingExceptionResolver` 这种处理方式并不合适。不过，如果你要使用它的话，则需要了解该实现类在这部分逻辑实现上的"陷阱"，以免预料之外的情况发生了却找不到原因。**

> [!tip] 规避方案
> 为了避免 `SimpleMappingExceptionResolver` 的这种 `indexOf(...)` 匹配方式可能造成的"误解"，**建议在指定映射中的异常名称的时候，全部使用全限定类名（Full Qualified Class Name）**。这样，就会进一步强制 `SimpleMappingExceptionResolver` 去做类名的**完全匹配**，从而最大限度地避免以上问题的发生。

**其它可用属性（p547）**

| 属性 | 作用 |
| --- | --- |
| `defaultErrorView` | 用于指定一个**默认的**错误信息页面对应的逻辑视图名。当无法通过 `exceptionMappings` 查找到可用的视图名的时候，`defaultErrorView` 所指定的默认视图名将被返回 |
| `defaultStatusCode` | 可以指定异常情况下默认返回给客户端的 **HTTP 状态码**。比如设为 **500**（`SC_INTERNAL_SERVER_ERROR`）或者 **404**（`SC_NOT_FOUND`）。该属性是**可选**的 |
| `exceptionAttribute` | 如果我们想要在错误信息页面中对抛出的异常进行访问，那么可以设定 `exceptionAttribute` 的值，然后以设定后的值作为键，在错误信息页面中获取抛出的异常实例。**即使不设定，依然可以在错误信息页面中使用默认值 `exception` 获取相应的异常实例**。另外，如果**不想将异常公开给客户端页面**的话，则可以将 `exceptionAttribute` 的值设为 **`null`** |
| `mappedHandlers` / `mappedHandlerClasses` | 如果不指定，将**捕获和处理所有的 Handler** 抛出的异常。可以通过这两个属性来限定这种默认行为，比如只指定对某几个 Handler 或者某几种 Handler 类型所抛出的异常进行处理 |

> [!note] 多个 `HandlerExceptionResolver` 与 `Ordered`（p548）
> `SimpleMappingExceptionResolver` 的 **`order`** 属性带来的特性 —— 在 Spring MVC 框架中，我们可以按照优先级顺序指定多个 `HandlerMapping` 以及 `ViewResolver` 的实例来帮助我们细化相应关注点的处理，**而 `HandlerExceptionResolver` 则是框架内第三个拥有这种能力的**！也就是说，如果我们在 `DispatcherServlet` 的 `WebApplicationContext` 中指定多个 `HandlerExceptionResolver` 实例的话，`DispatcherServlet` 将根据它们的**优先级顺序**选取合适的实例进行异常处理。优先级的控制方式**依然是通过 `Ordered` 接口**来进行（代码清单 25-15）。

```xml
<bean name="handlerExResolver1"
      class="org.springframework.web.servlet.handler.SimpleMappingExceptionResolver">
    <property name="order" value="1"/>
    <!-- … -->
</bean>
<bean name="handlerExResolver2"
      class="org.springframework.web.servlet.handler.SimpleMappingExceptionResolver">
    <property name="order" value="2"/>
    <!-- … -->
</bean>
```

> [!warning] 使用多个 `HandlerExceptionResolver` 时的注意点（p548）
> **名称依然不重要，`DispatcherServlet` 将依然通过类型来获取和使用容器中所指定的多个 `HandlerExceptionResolver` 实例。**
> - 如果通过 `mappedHandlers` 或者 `mappedHandlerClasses` 属性为某个 `SimpleMappingExceptionResolver` 指定**一组目标 Handler**，那么，该 Resolver 的 `exceptionMappings` 和 `defaultErrorView` 将**只属于这一组指定的目标 Handler**。如果这之外的 Handler 抛出异常，那么将把"控制权"转给下一个 Resolver。
> - 可是**如果没有指定 `mappedHandlers` 和 `mappedHandlerClasses`**，那么 `exceptionMappings` 和 `defaultErrorView` 将**用于所有的 Handler**。这个时候，本来可能不想让当前 `SimpleMappingExceptionResolver` 处理的异常类型被抛出，而当前 Resolver 自身又找不到合适的处理匹配结果，那么**它就会以 `defaultErrorView` 作为最后的救命稻草**，返回以 `defaultErrorView` 作为视图的 `ModelAndView`。
> - **如果当前 `HandlerExceptionResolver` 具有较高的优先级，那么即使较低优先级的 `HandlerExceptionResolver` 的 `exceptionMappings` 有对应当前抛出异常类型的处理映射关系，也绝对没有机会"崭露头脚"了。**

> [!question] 自测
> 1. `HandlerExceptionResolver` 的处理范围是什么？（Handler 查找 + Handler 执行期间）
> 2. `SimpleMappingExceptionResolver` 匹配异常用的是类型匹配还是字符串匹配？如何规避其陷阱？
> 3. 想在错误页面里拿到异常对象，用哪个属性？不想暴露给客户端又该怎么设？

### 25.5 国际化视图与 LocaleResolver（p548）

> [!abstract] 背景
> 网络拉近了人与人之间的距离。即使相隔千里，人们也可以通过网络互相了解对方的信息和文化。但是，不管怎么说，在"地球村"没有统一的"官方语言"之前，不同地区的不同语言依然是人们能够互相交流的一道障碍。所以，现在的 Web 应用程序尤其是企业级的应用，都会提供国际化的信息支持，以便可以根据访问者的 `Locale` 信息为他们提供相应语言的信息内容。**为用户提供国际化视图支持自然成为 Spring MVC 框架不可或缺的一部分。**

> [!question] 起点与追问
> 在 `ViewResolver` 根据逻辑视图名解析视图的时候，`ViewResolver` 的 **`resolveViewName(viewName, locale)`** 方法除了接受要解析的逻辑视图名作为参数之外，**还同时接受一个 `Locale` 类型对象**。这样，`ViewResolver` 就可以根据 `Locale` 的不同而返回针对不同 `Locale` 的视图实例。
> 到此为止，好像没有必要再往下看了 —— `ViewResolver` 的设计已经足以完成国际化视图支持的使命了，不是吗？难道 `ResourceBundleViewResolver` 不就是很好的例证吗？
> **实际上，从 `ViewResolver` 这个层次上来讲，情况确实如此。但是，我们可曾想过，`ViewResolver` 所接受的 `Locale` 实例是从何而来的呢？如何获取用户所对应的 `Locale` 呢？**

可以有多种方式获取用户通过浏览器提交的 Web 请求所对应的 `Locale` 值：

- 根据 HTTP 的 **`Accept-Language`** 协议头进行解析；
- 读取用户浏览器端存储的相应 **Cookie** 值；
- ……

鉴于有如此多不同的处理方式，Spring MVC 使用 `org.springframework.web.servlet.LocaleResolver` 接口定义对各种可能的 `Locale` 值的获取／解析方式进行**统一的策略抽象**：

```java
public interface LocaleResolver {
    Locale resolveLocale(HttpServletRequest request);
    void setLocale(HttpServletRequest request, HttpServletResponse response, Locale locale);
}
```

> [!note] 作为策略接口，`LocaleResolver` 主要完成两个工作：
> 1. 由 **`resolveLocale(request)`** 方法负责根据当前 Locale 解析策略获取当前请求对应的 `Locale` 值；
> 2. 如果当前策略支持 `Locale` 的更改，那么可以通过 **`setLocale(...)`** 方法对当前策略默认取得的 `Locale` 值进行变更。

#### 25.5.1 可用的 LocaleResolver（p549）

| 实现类 | 策略 | 能否 `setLocale` 变更 |
| --- | --- | --- |
| **`FixedLocaleResolver`** | 最简单的实现类。一旦指定给它一个 `Locale` 值，它将**一直持有并返回这个 `Locale` 保持不变** | **不能**（策略本身就是保持不变） |
| **`AcceptHeaderLocaleResolver`** | 用户通过客户端浏览器提交 Web 请求之后，HTTP 的 **`Accept-Language`** 协议头将随同 Web 请求一同发送给服务器端进行处理；它的策略就是根据 `Accept-Language` 协议头来解析并返回当前 Web 请求对应的 `Locale` 值 | **不能**（我们无法更改 `Accept-Language` 协议头） |
| **`SessionLocaleResolver`** | 将根据**指定键值从 Session 中获取**相应的 `Locale`。初始的时候可以为其指定一个默认的 `Locale`。如果既无法从 Session 获取可用的 `Locale` 值，又没有初始化的默认 `Locale`，那么它将**采用 `AcceptHeaderLocaleResolver` 的策略**获取 Web 请求对应的 `Locale` 值 | **能**（以 Session 进行 Locale 管理） |
| **`CookieLocaleResolver`** | 通过读取客户端的**指定 Cookie** 获取相应的 `Locale` 值。初始之初就可以为其指定一个默认返回的 `Locale` 值。当无法从 Cookie 获取相应 `Locale` 时，转而返回这个默认值；如果以上尝试均告失败，那么也就不得不与 `SessionLocaleResolver` 那样，转而使用 `AcceptHeaderLocaleResolver` 的策略来获取 `Locale` 值了 | **能**（只要客户端浏览器不禁止 Cookie，我们就可以对 Cookie 中的数据进行更新） |

> [!note] 以上实现类**全部位于 `org.springframework.web.servlet.i18n` 包中**。可以根据当前 Web 应用程序的需要选择使用其中任何一个，有关各个实现类的 API 细节不妨参照相应类的 Javadoc。

#### 25.5.2 LocaleResolver 的足迹（p550）

```xml
<bean id="localeResolver"
      class="org.springframework.web.servlet.i18n.SessionLocaleResolver"
      p:defaultLocale="zh_CN"/>
```

> [!warning] bean 名是必须的
> 在把要使用的 `LocaleResolver` 实现类添加到容器的过程中需要注意，**名称 `localeResolver` 是必须的**。因为 `DispatcherServlet` 在初始化的时候，将**按照该指定名称**到 `WebApplicationContext` 中去查找可用的 `LocaleResolver` 实例。**如果找不到，`DispatcherServlet` 将使用默认的 `FixedLocaleResolver`。**

`LocaleResolver` 在 Web 请求处理过程中走过的几个时间点：

| 时点 | 发生的事 |
| --- | --- |
| **① 处理请求之前** | 在 `DispatcherServlet` 要处理接收到的 Web 请求之前，它会将其在初始化的时候获取的 `LocaleResolver` 实例，以及通过该 `LocaleResolver` 解析后的 `Locale` 值，**以 `LocaleContext` 的形式绑定到当前线程**。这样，在需要的时候，后继处理流程就可以通过绑定的 `LocaleContext` 获得当前 `Locale` 值以及使用的 `LocaleResolver` |
| **② `ViewResolver` 行动之前** | 流程按照之前所描述的顺序执行，在 `ViewResolver` 行动之前，`DispatcherServlet` 将使用初始化时获取到的 `LocaleResolver` 进行 `Locale` 的解析，然后 `ViewResolver` 就可以使用该 `LocaleResolver` 所返回的 `Locale` 进行视图查找了 —— **到这里，我们就明白了 `ViewResolver` 是如何获得客户端请求对应的 `Locale` 值的** |
| **③ 视图内部访问 Locale** | `ViewResolver` 从"宏观上"解决了对应不同 `Locale` 的视图选取问题，不过，如果我们要在**具体的视图内**访问 `Locale` 信息该怎么办？原则上来说，我们是通过 **`org.springframework.web.servlet.support.RequestContext`** 访问必要的国际化信息，包括当前请求对应的 `Locale`、应用使用的 `LocaleResolver`，以及 `MessageSource` 中的国际化信息。如果使用 JSP 作为视图技术，那么直接使用 Spring MVC 提供的自定义 Tag 就可以，比如 **`<spring:message code="..."/>`**（因为它底层就是通过 `RequestContext` 完成相应功能的）。但是，如果使用 **Velocity / FreeMarker** 之类的视图技术，我们就不得不**直接使用 `RequestContext`** 来完成这些相关信息的访问了 —— 而**通过设置 `AbstractView` 的 `requestContextAttribute` 属性**可以让我们在这些视图中获取到 `RequestContext` 的支持 |
| **④ 清理** | 最后一步是清理的工作：`DispatcherServlet` 将**恢复以 `LocaleContext` 形式绑定到当前线程的 Locale 相关信息** |

#### 25.5.3 Locale 的变更与 LocaleChangeInterceptor（p551）

> [!question] 需求
> 当访问各种支持国际化信息页面的网站的时候，即使本地的默认 `Locale` 使得服务器返回的是英文的信息页面，我们依然可以点击页面中的相应链接更改这一结果，比如点击"中文版"切换到中文信息页面。**在基于 Spring MVC 的 Web 应用中，我们要如何实现这一功能呢？**

已介绍的 4 种 `LocaleResolver` 策略实现中，前两种（`FixedLocaleResolver`、`AcceptHeaderLocaleResolver`）显然**不支持 Locale 的变更**。所以，如果要实现根据用户选择来切换 `Locale` 这样的功能需求，**我们只能选择 `SessionLocaleResolver` 或者 `CookieLocaleResolver`**。

> [!abstract] `LocaleChangeInterceptor` 的工作原理
> 国际化信息页面的选择是由 `ViewResolver` 所接受的 `Locale` 决定的。要让用户能够变更到其他语言内容的信息页面，我们只要**根据用户提交的请求内容变更 `Locale` 值**即可。
> `LocaleChangeInterceptor` 的工作原理十分简单：它**根据某一个请求参数获取要切换到的 `Locale` 信息**（该参数**默认名称为 `locale`**），然后通过相应 `LocaleResolver` 实现类的 **`setLocale(...)`** 方法，使用新获取的 `Locale` 信息**替换掉**所使用的 `LocaleResolver` 默认策略所返回的 `Locale` 值。

**代码清单 25-16：`LocaleChangeInterceptor` 使用配置示例**

```xml
<bean id="handlerMapping"
      class="org.springframework.web.servlet.handler.BeanNameUrlHandlerMapping">
    <property name="interceptors">
        <list>
            <ref bean="marketAccessInterceptor"/>
            <ref bean="localeChangeInterceptor"/>
        </list>
    </property>
</bean>

<bean id="localeChangeInterceptor"
      class="org.springframework.web.servlet.i18n.LocaleChangeInterceptor">
    <property name="paramName" value="lang"/>
</bean>

<bean id="localeResolver"
      class="org.springframework.web.servlet.i18n.CookieLocaleResolver"
      p:defaultLocale="en_US"/>
```

> [!note] 如果我们以类似 `http://host:port/simplefx/anyAction.do?lang=zh_CN` 或者 `http://host:port/simplefx/anyAction.do?lang=ja` 这样的请求形式发送处理请求，那么所期望的视图页面就会展现在眼前了 —— 因为我们配置 `LocaleChangeInterceptor` 时使用 **`lang`** 作为标志参数。
> **如果你认为使用默认标志参数即可，那么不要对 `LocaleChangeInterceptor` 的 `paramName` 属性做任何配置。** 这样，`http://host:port/simplefx/anyAction.do?locale=zh_CN` 形式的请求将完成同样的功能。

### 25.6 主题（Theme）与 ThemeResolver（p552）

> [!tip] 主题的本质
> 不管是使用 Windows 操作系统还是使用 Linux 操作系统，当我们对某种风格的桌面主题感到厌烦的时候，我们就会安装并切换到某种新的桌面主题上。对于 Web 应用程序来说，为了能够给用户提供更丰富的交互体验，也同样可以提供类似桌面主题的功能。**实际上，不管是什么场景下的主题（Theme）功能，它们在本质上都是类似的，无非就是变更一下显示的材质风格：**
> - 对于操作系统的桌面主题，可能是图标样式或者工具条颜色等变更一下；
> - 对于 Web 应用程序来说，可能就是对影响整体风格显示的**背景图片**，或者某些固定部位的**颜色**做一些变更。
>
> **这就好像我们人穿衣服一样，每天换上不同风格样式的衣服，实际上就是在变换主题啦！**

#### 25.6.1 提供主题资源的 ThemeSource（p552）

通常，Web 应用程序的主题是由一些能够影响整体应用显示的**静态资源**组成的，比如固定位置的背景图片、能够影响页面显示风格的 **CSS（层叠样式表）**文件等。在 Spring MVC 中，`org.springframework.ui.context.ThemeSource` 负责管理针对各个主题的这些静态资源：

```java
public interface ThemeSource {
    Theme getTheme(String themeName);
}
```

> [!note] `ThemeSource` 可以根据指定的主题名称（`themeName`）查找并返回对应的 `Theme` 实例。这样，客户端就可以使用 `Theme` 实例中的相应资源来定制视图的显示。

> [!abstract] `DispatcherServlet` 拿到的 `ThemeSource` 就是 `WebApplicationContext` 本身
> 为了能够通过 `ThemeSource` 获取相应的主题资源，`DispatcherServlet` 会在处理 Web 请求之前获取可用的 `ThemeSource` 实例，以便能够根据客户端的请求返回相应的主题资源。**而实际上 `DispatcherServlet` 获取的 `ThemeSource` 实例就是它自身所使用的 `WebApplicationContext` —— 因为 `WebApplicationContext` 本身就是一个 `ThemeSource`（它自己实现了 `ThemeSource` 接口）。**
> 事情到这里并没有完：虽然 `WebApplicationContext` 身为 `ThemeSource`，但**它和它的实现类一概不干实活**，当有主题相关的请求需要处理的时候，它们都是将工作**委派给某个 `ThemeSource` 的具体实现类**，比如 **`org.springframework.ui.context.support.ResourceBundleThemeSource`**。

**`ResourceBundleThemeSource`：以 properties 文件定义每个主题所持有的各项资源**

```properties
# default.properties
theme.background.image=../images/default-bg-image.jpg
theme.css=,,,

# blue.properties
theme.background.image=../images/blue-bg-image.jpg
theme.css=,,,
```

我们分别在 `default.properties` 和 `blue.properties` 中定义 `default` 和 `blue` 两个主题对应的材质资源。这样，在具体视图中，我们就可以根据这些主题资源文件中的代码，查找相应的主题资源并应用到视图。

```jsp
<!-- 使用 JSP 时：直接用 Spring 提供的 theme 自定义标签访问主题资源 -->
<%@ taglib prefix="spring" uri="http://www.springframework.org/tags" %>
<style type="text/css">
body {
    background-image: url(<spring:theme code="theme.background.image"/>);
}
</style>
```

**代码清单 25-17：在 Velocity 视图模板中访问主题相关信息**

```
# in velocity template file
<html>
<style type="text/css">
body {
    background-image: url(${rc.getThemeMessage("theme.background-image")});
}
</style>
```

> [!note] 如果使用其他视图技术，比如 Velocity / FreeMarker 等，就可以通过**为相应视图公开 `RequestContext`** 的方式来访问主题的相关信息（上面示例中的 `rc`）。

> [!note] `ResourceBundleThemeSource` 基于 Java 标准的 `ResourceBundle` 构建，所以**它同样也支持不同 Locale 下的主题**。比如，同样是 `blue` 主题，在默认 `Locale` 下所使用的主题资源与在其他 `Locale` 下所使用的主题资源就可能不同，那么，我们可以按照 `ResourceBundle` 国际化支持规则，提供同一主题不同 Locale 下的主题资源定义：

```properties
# blue.properties
theme.background.image=../images/blue-bg-image.jpg
theme.css=...

# blue_zh_CN.properties
theme.background.image=../images/blue-bg-image-with-chinese-characters.jpg
theme.css=...
```

现在，如果用户对应中文的 `Locale` 并且选择使用 `blue` 这一主题的话，`ResourceBundleThemeSource` 将从 **`blue_zh_CN.properties`** 资源文件中为其返回对应的主题资源。

```xml
<bean id="themeSource"
      class="org.springframework.ui.context.support.ResourceBundleThemeSource"
      p:basenamePrefix="cn.spring21.simplefx.resources."/>
```

> [!warning] 两个约束（p554）
> 1. **所配置的 `ResourceBundleThemeSource` 实例的 bean 定义名称必须是 `themeSource`** —— 因为默认情况下，`WebApplicationContext` 就是将所有主题相关的请求处理委派给拥有这一名称的 `ThemeSource` 实例。
> 2. 默认情况下，`ResourceBundleThemeSource` 将根据主题名称到 **classpath 的根路径下**查找相应的 properties 文件，这当然就要求我们将所有主题 properties 资源文件放到 classpath 的根路径下。不过，我们可以通过其 **`basenamePrefix`** 属性定制查找起始路径，就像上面的代码示例所演示的那样，**唯一需要注意的就是前缀需要以 `.` 结束**。

> [!note] 在 `DispatcherServlet` 有了可用的 `ThemeSource` 之后，就会把它绑定到 `HttpServletRequest` 的属性上，等着后面谁来用了。那么到底是谁来用呢？

#### 25.6.2 管理主题的 ThemeResolver（p554）

> [!question] 主题名称又该如何定夺？
> 现在，通过指定的主题名称，我们就能够从 `DispatcherServlet` 所使用的 `ThemeSource` 那里获取主题对应的各项资源，然后视图就能够根据这些主题资源来定制视图显示。`ThemeSource` 已经准备就绪了，**那主题名称又该如何定夺呢？** 显然，我们得通过某种方式**获取用户当前所选择的主题**才行 —— 否则，我们怎么知道使用哪个主题名称到 `ThemeSource` 查找要用的主题资源呢？

> [!abstract] 对称设计
> **为了获取并管理用户的 Locale 信息，Spring MVC 提供了 `LocaleResolver`；与此类似，为了获取并管理用户所选择的主题，Spring MVC 提供了 `ThemeResolver`。**

```java
public interface ThemeResolver {
    String resolveThemeName(HttpServletRequest request);
    void setThemeName(HttpServletRequest request, HttpServletResponse response,
                       String themeName);
}
```

| 实现类 | 载体 / 策略 | 能否变更 |
| --- | --- | --- |
| **`FixedThemeResolver`** | **如果我们不明确为 `DispatcherServlet` 指定任何 `ThemeResolver` 实例供其使用，`DispatcherServlet` 将默认使用 `FixedThemeResolver` 来管理用户的主题。** 顾名思义，一旦指定了主题之后，**主题将保持不变** | **不能**（对它进行 `setThemeName(...)` 操作显然是不行的） |
| **`SessionThemeResolver`** | `HttpSession` 是它得以生存的土壤。它将按照指定的属性名称到 **Session** 中获取用户的主题。如果找不到，则使用默认的主题，这可以通过其 **`defaultThemeName`** 属性进行指定 | **能**（我们可以对 Session 的属性进行设置） |
| **`CookieThemeResolver`** | 以 **Cookie** 作为主题信息的载体。只要用户端浏览器不禁止 Cookie 的使用，我们就可以使用它对用户选择的主题进行管理，**包括获取和更新** | **能** |

> [!note] **除了不能像 `LocaleResolver` 那样通过 HTTP 的 `Accept-Language` 协议头来获取主题信息之外，`ThemeResolver` 可以使用 `LocaleResolver` 所使用的其他三种策略来获取并且管理用户的主题。**

```xml
<bean id="themeResolver"
      class="org.springframework.web.servlet.theme.SessionThemeResolver"
      p:defaultThemeName="default"/>
```

> [!warning] 注册到容器的 bean 定义名称 **`themeResolver`** 是必须的（p555）—— 因为 `DispatcherServlet` 初始化的时候将根据这一名称从其自己的 `WebApplicationContext` 中获取可用的 `ThemeResolver` 实例。

#### 25.6.3 切换主题的 ThemeChangeInterceptor（p555）

> [!note] 如果用户永远只能使用一种风格的主题，那么显然提供主题的功能就没有了任何的意义。**只有允许用户根据喜好切换主题，才能够体现主题功能丰富用户体验的价值。**
> 在 Spring MVC 中，**用户要切换 Locale 有 `LocaleChangeInterceptor` 来帮忙，而用户要切换主题的时候，也同样有 `ThemeChangeInterceptor` 来帮忙。** 只要将用户选择要切换到的主题以某个参数提交到服务器端处理，`ThemeChangeInterceptor` 就能够根据这一参数重新设置用户所使用的主题，之后，视图就可以获取切换后的主题来定制视图的显示了。

**代码清单 25-18**

```xml
<bean id="handlerMapping"
      class="org.springframework.web.servlet.handler.BeanNameUrlHandlerMapping">
    <property name="interceptors">
        <list>
            <ref bean="themeChangeInterceptor"/>
            <ref bean="marketAccessInterceptor"/>
            <ref bean="localeChangeInterceptor"/>
        </list>
    </property>
</bean>

<bean id="themeChangeInterceptor"
      class="org.springframework.web.servlet.theme.ThemeChangeInterceptor"/>
```

> [!note] `ThemeChangeInterceptor` **默认以名称为 `theme` 的参数**作为要切换的主题名称。比如，以 `http://host:port/simplefx/anyrequest.do?theme=blue` 形式发送的 Web 请求，将最终被切换到 **blue** 主题显示风格。
> 如果我们不想使用 `theme` 作为标志参数，那么可以通过设置 `ThemeChangeInterceptor` 的 **`paramName`** 属性变更这一默认使用的标志参数。

### 25.7 小结（p556）

> [!abstract] 家族成员全览
> 至此，我们基本上已经认识了 Spring MVC 家族的所有成员，包括 **`MultipartResolver`、`HandlerAdapter`、`HandlerInterceptor`、`HandlerExceptionResolver`、`LocaleResolver` 以及 `ThemeResolver`**，也了解了这些家族成员之间的关系和它们各自的功能。
> 应该说，到此为止，整个 Spring MVC 的介绍就该打住了。但是，各种新的技术理念层出不穷，为了能够进一步简化基于 Spring MVC 的开发，Spring 团队从来没有停下追求新理念的脚步。接下来，我们将看到 Spring MVC 框架是如何在现有框架结构的基础上支持各种新的开发理念的 —— **首先映入眼帘的，则是 Spring 2.5 发布后新引入的基于注解的 Controller。**

> [!question] 第 25 章自测
> 1. `MultipartResolver`、`LocaleResolver`、`ThemeResolver` 三者的 bean 名分别被约定成什么？如果写错会怎样？
> 2. `HandlerAdapter` 解决的是什么问题？Spring 提供的 4 个默认 Adapter 分别对应哪些 Handler？
> 3. `HandlerInterceptor` 的三个拦截点分别在流程的什么位置？唯一能阻断流程的是哪一个？
> 4. `DelegatingFilterProxy` 是如何把 `web.xml` 里的 Filter 与容器中的 Filter bean 关联起来的？
> 5. `SimpleMappingExceptionResolver` 的异常匹配算法有什么缺陷？如何规避？
> 6. 想让用户点击"中文版"切换语言，需要哪三样东西配合？

## 第26章 基于注解的 Controller（p557）

> [!tip] 本章内容
> - 初识基于注解的 Controller
> - 基于注解的 Controller 原型分析
> - 近看基于注解的 Controller
>
> **随着 Java 5（Tiger）的发布，注解越来越受到开发人员的喜爱。顺应形势，Spring MVC 在 Spring 2.5 发布中新添加了一种基于注解的 Controller 形式。借助于与 Spring 2.5 一同发布的容器内 `<context:component-scan>` 功能支持，基于注解的 Controller 几乎可以达到 XML 零配置，进而极大地提高我们的开发效率。**

### 26.1 初识基于注解的 Controller（p557）

> [!abstract] 对比
> 在 Spring MVC 框架中，**传统的 Handler 类型**，比如 `Controller` 或者 `ThrowawayController`，**都需要具体实现类继承某个基类或者实现某个接口**；而使用**基于注解的 Controller** 的话，则**没有这样的限制** —— 实际上，基于注解的 Controller 就是一个**普通的 POJO**，只是使用某些注解附加了一些相关的元数据信息而已。

```java
@Controller
@RequestMapping("/helloAnnoController.anno")
public class AnyTypeYouLikeController {

    @RequestMapping(method = {RequestMethod.GET, RequestMethod.POST})
    public String processWebRequest() {
        return "anno/helloAnnoController";
    }
}
```

| 特征 | 说明 |
| --- | --- |
| **无继承 / 无实现** | `AnyTypeYouLikeController` 无拘无束，**不需要实现任何强制接口类型，或者去继承哪个父类** |
| **不依赖 Servlet API** | 最主要的是也不需要去依赖 Servlet API，甚至 Spring MVC 相关的 API —— 它只作为一个普通的 POJO 而存在 |
| **必须有区分标志** | 不过，应用程序中类似的 POJO 到处可见，**如果不能通过某种方式加以区分，Spring MVC 显然无法知道到底哪个 POJO 才是用于 Web 请求处理的 Controller 实现类** —— 纵使要"大海捞针"，我们也得知道"针"到底是个什么样子不是？ |

> [!note] 传统的 `Controller` 或者 `ThrowawayController` 通过**接口类型**作为标志的方式（来让框架识别），基于注解的（Controller 则通过……）

而基于注解的 Controller 则采用**标注于具体实现类上的某种类型的注解**作为标志。在 `AnyTypeYouLikeController` 类的定义中，我们使用 **`@Controller`** 和 **`@RequestMapping`** 两种类型的注解来标注该类，以告知 Spring MVC 框架诸如 `AnyTypeYouLikeController` 可以作为处理某一 Web 请求的 Controller 实现类。

原则上来说，只需要在 `WebApplicationContext` 中添加如下配置：

```xml
<context:component-scan base-package="your.controller.package"/>
```

然后将各种基于注解的 Controller 实现类定义在 `your.controller.package` 下即可。**剩下的事情，像如何获取并调用这些基于注解的 Controller 等，就由 Spring MVC 框架帮我们全部揽下来了。**

> [!note] 对于 `/helloAnnoController.anno` 形式的请求，Spring MVC 将使用 `AnyTypeYouLikeController` 作为处理请求的 Handler，并调用标注了 `@RequestMapping` 的 `processWebRequest()` 方法进行当前 Web 请求的处理。

> [!tip] 收益总结
> 较之传统的 Handler 类型，使用基于注解的 Controller 是不是看起来要简洁得多？基本上，只要在指定的包下面定义用于处理 Web 请求的 Handler 对象（任何你我甚至喜欢的对象类型），然后使用指定的注解类型标注它们就行，**完全省却了在 Java 文件与 XML 配置文件之间切换的烦恼**。最主要的是，**这些基于注解的 Controller 甚至不依赖于 Servlet API**。
> 不得不承认，对于日常开发来说，事情确实简单了不少。**但是，难道你就不想一探基于注解的 Controller 之下到底隐藏着什么样的秘密吗？如果没有 Spring MVC 框架背后的某种支持，你想啊，孤零零的一个使用某种注解类型标注的 POJO，又能够发挥什么样的作用呢？**

### 26.2 基于注解的 Controller 原型分析（p558）

> [!abstract] 前提共识
> 在我们完全明白 Spring MVC 框架的整个结构之后，添加一个基于注解的 Controller 已经不再是什么高难度动作了。**对于 Spring MVC 框架来说，基于注解的 Controller 和传统的 `Controller` 或者 `ThrowawayController` 在本质上并没什么区别，它们全都是框架内用于处理 Web 请求的 Handler。** 如果我们可以达成这样的共识，那么理解基于注解的 Controller 的运作机制就并非难事了。

基于注解的 Controller 是 **Spring 2.5 之后才出现的 Handler 形式**。我们不妨先让自己回到"史前文明"，看一下要在 Spring 2.5 之前版本的 Spring MVC 中使用基于注解的 Controller 需要做哪些工作 —— **问题实际上就简化为"如何实现自定义的 Handler 类型"，对吗？**

显然，基于注解的 Controller 这种类型的 Handler 定义我们已经有了（只是一些添加了某种类型注解标注的 POJO 而已），下面要做的是搞清楚两个问题：

| 问题 | 行话翻译 |
| --- | --- |
| ① 如何让 Spring MVC 框架类（其实就是 `DispatcherServlet`）知道当前 Web 请求应该由哪个基于注解的 Controller 处理？ | 需要**提供相应的 `HandlerMapping`** 以处理 Web 请求到 Handler 的映射关系 |
| ② 如何让 Spring MVC 框架类知道调用基于注解的 Controller 的哪个方法来处理具体的 Web 请求？ | 需要**提供相应的 `HandlerAdapter`** 以调用并执行自定义 Handler 的处理逻辑 |

> [!note] 如果没记错的话，在 25.2 节，我们已经提到自定义 Handler 的时候需要考虑到这两点。

#### 26.2.1 自定义用于基于注解的 Controller 的 HandlerMapping（p558）

在基于注解的 Controller 中，当前实现类将用于哪个 Web 请求的处理是由相应的注解标注的 —— 比如，`@RequestMapping("/helloAnnoController.anno")` 标注的 `AnyTypeYouLikeController` 将用于 URL 为 `/helloAnnoController.anno` 的 Web 请求处理。**这些注解中的信息，我们需要通过 Java 的反射机制（Java Reflection）来读取。**

> [!warning] 无论是现有的 `BeanNameUrlHandlerMapping` 还是 `SimpleUrlHandlerMapping`，显然都没有提供通过反射读取注解中映射信息的功能。所以，我们不得不为基于注解的 Controller 提供特定的 `HandlerMapping` 实现。

**原理**：我们所要做的事情只是**遍历所有可用的基于注解的 Controller 实现类，然后根据请求的路径信息，与实现类中的注解所标注的请求处理映射信息进行比对**。如果当前基于注解的 Controller 实现类的注解所包含的信息与请求的路径信息相匹配，那么就返回当前这一基于注解的 Controller 实现类即可。

**代码清单 26-1：根据注解信息提供 Web 请求映射功能的 HandlerMapping 原型代码示例**

```java
public class AnnotationBasedHandlerMapping implements HandlerMapping {
    private List<HandlerInterceptor> handlerInterceptors;

    public HandlerExecutionChain getHandler(HttpServletRequest request) throws Exception {
        HandlerExecutionChain chain = null;
        Object[] annotationControllers = getAvailableAnnotationControllers();
        for (Object annotationController : annotationControllers) {
            Class<?> clazz = annotationController.getClass();
            if (clazz.isAnnotationPresent(RequestMapping.class)) {
                RequestMapping mapping = clazz.getAnnotation(RequestMapping.class);
                if (matches(mapping, request)) {
                    chain = new HandlerExecutionChain(annotationController);
                    if (!CollectionUtils.isEmpty(getHandlerInterceptors())) {
                        chain.addInterceptors(getHandlerInterceptors().toArray(
                            new HandlerInterceptor[getHandlerInterceptors().size()]));
                    }
                    break;
                }
            }
        }
        return chain;
    }

    protected Object[] getAvailableAnnotationControllers() {
        // TODO
    }

    protected boolean matches(RequestMapping mapping, HttpServletRequest request) {
        // TODO
    }

    public List<HandlerInterceptor> getHandlerInterceptors() { /* … */ }
    public void setHandlerInterceptors(List<HandlerInterceptor> handlerInterceptors) { /* … */ }
}
```

> [!note] 我们可能存在疑问的地方是后面的两个辅助方法，即 `getAvailableAnnotationControllers()` 和 `matches(...)`。
> - **`getAvailableAnnotationControllers()`** 方法用于获取所有基于注解的 Controller 实现类。如果你愿意，当然可以把所有标注了注解的 Controller 实现类添加到 `WebApplicationContext`，然后注入给我们的 `AnnotationBasedHandlerMapping`，并在该方法中直接返回。**不过，使用基于注解的 Controller 的一个优势就在于，不需要在 `WebApplicationContext` 中添加任何配置。所以，即使能这么做，我们也不应如此。**
> - **`matches(...)`** 方法的实现逻辑完全就是一个"获取 `@RequestMapping` 所包含的信息，然后与当前请求进行对比"的过程。这可以借助于某些框架类进行匹配，比如 **`org.springframework.util.PathMatcher`** 和 **`org.springframework.web.util.UrlPathHelper`** 等。当然，如果你不辞辛苦，完全凭一己之力去写所有匹配代码来完成这一工作也是可以的。

> [!note] 现在，只需要将我们的 `AnnotationBasedHandlerMapping` 添加到 `DispatcherServlet` 的 `WebApplicationContext`，理论上它就能正确处理 Web 请求到具体基于注解的 Controller 之间的映射关系。**但原型终归是原型**，它只是帮助我们简化问题的难度，从而了解一件事情本质上的东西。要应用于实际环境还有许多路要走，好在，这段路已经有人走过了。

**官方实现：`DefaultAnnotationHandlerMapping`（p560）**

> [!abstract] 正如我们所预料的那样，Spring 2.5 中基于注解的 Controller 确实依赖于某一个官方的 `HandlerMapping` 实现来处理映射关系，那就是 **`org.springframework.web.servlet.annotation.DefaultAnnotationHandlerMapping`**。
> - `DefaultAnnotationHandlerMapping` 在实现原理上与我们的 `AnnotationBasedHandlerMapping` 原型相似，**它会首先扫描应用程序的 Classpath，通过反射获取所有标注了 `@Controller` 的对象**，之后就可以像 `AnnotationBasedHandlerMapping` 所展示的那样来完成一个 `HandlerMapping` 的职责了。
> - **至于扫描 Classpath 然后获取标注了 `@Controller` 的对象这样的工作，是由 `<context:component-scan/>` 来完成的。**
> - **这也就是为什么需要我们的基于注解的 Controller 实现类必须标注 `@Controller` 类型的这一注解的原因** —— 因为 `<context:component-scan/>` 只是**内置了对 `@Controller` 的支持**，但并不一定内置了其他你所需要的注解类型的支持。如果你不想使用 `@Controller`，那么就得自己实现扫描 classpath 并获取相应 Controller 对象的逻辑。不过那又何苦呢？

> [!warning] 两个重要提示（p560）
> 1. `DefaultAnnotationHandlerMapping` 实现逻辑要比 `AnnotationBasedHandlerMapping` 原型**复杂得多**。随着后面对基于注解的 Controller 特性的深入，我们就会认识到这一点。
> 2. **在 2.5 版本的 Spring MVC 中，`DefaultAnnotationHandlerMapping` 将在 `DispatcherServlet` 初始化的时候就被默认启用**（随同一起的还有 `BeanNameUrlHandlerMapping`）。**除非想要定制它的某些行为，大多数情况下，并不需要在 `DispatcherServlet` 的 `WebApplicationContext` 中明确地声明它。**

#### 26.2.2 自定义用于基于注解的 Controller 的 HandlerAdapter（p560）

有了针对基于注解的 Controller 的 `HandlerMapping` 实现，只是完成了一半的工作。要让基于注解的 Controller 真正工作起来，我们还需要完成剩下的那一半，即实现针对基于注解的 Controller 的自定义 `HandlerAdapter`。

> [!note] `HandlerMapping` 返回了处理 Web 请求的某个基于注解的 Controller 实例，而 `DispatcherServlet` 并不知道应该去调用该实例的哪个方法来处理 Web 请求。为了能够以统一的方式调用各种类型的 Handler，`DispatcherServlet` 需要一个针对基于注解的 Controller 的 `HandlerAdapter` 实现。**这跟"传统的 `Controller` 需要一个 `SimpleControllerHandlerAdapter`，`ThrowawayController` 需要一个 `ThrowawayControllerHandlerAdapter`"是一个道理。**

> [!question] 如何找到"Web 请求处理方法"？
> 我们知道，对于传统的 `Controller` 来说，`SimpleControllerHandlerAdapter` 只需要调用其接口中所定义的 `handleRequest(...)` 方法即可；对于 `ThrowawayController` 情况也是相似的，`ThrowawayControllerHandlerAdapter` 知道 `execute()` 方法就是 `ThrowawayController` 所定义的 Web 请求处理方法。**而基于注解的 Controller 显然无法找到这样的契约关系。**
> 不过，我们依然可以找到特定于它的 Web 请求处理方法，那就是**使用 `@RequestMapping` 标注的方法定义**。（`@RequestMapping` 可以有两种用途，我们稍后详述。）

**代码清单 26-2：对应基于注解的 Controller 的 HandlerAdapter 原型代码示例**

```java
public class AnnotationControllerHandlerAdapter implements HandlerAdapter {
    public boolean supports(Object handler) {
        Class<?> clazz = handler.getClass();
        return clazz.isAnnotationPresent(Controller.class)
            || clazz.isAnnotationPresent(RequestMapping.class);
    }

    public ModelAndView handle(HttpServletRequest request,
            HttpServletResponse response, Object handler) throws Exception {
        Method[] methods = handler.getClass().getDeclaredMethods();
        for (Method method : methods) {
            if (method.isAnnotationPresent(RequestMapping.class)) {
                ModelAndView mav = invokeAndReturn(method, handler, request);
                return mav;
            }
        }
        response.sendError(HttpServletResponse.SC_NOT_FOUND);
        return null;
    }

    private ModelAndView invokeAndReturn(Method method, Object handler,
            HttpServletRequest request) {
        // 1. 使用 DataBinder 或者其他装备将 request 参数绑定到方法参数
        Object[] parameterValues = bind(request, method);
        // 2. 使用绑定后获得的相应参数调用方法
        Object returnValue = method.invoke(handler, parameterValues);
        ModelAndView mav = new ModelAndView();
        if (returnValue instanceof String) {
            mav.setViewName((String) returnValue);
        } else if (returnValue instanceof ModelMap) {
            mav.addAllObjects((ModelMap) returnValue);
        } else {
            // …
        }
        return mav;
    }

    public long getLastModified(HttpServletRequest arg0, Object arg1) {
        return -1;
    }
}
```

> [!warning] 原型未涉及的复杂性（p562）—— 一个真正用于生产环境下的 `HandlerAdapter` 实现类要考虑的事情很多，我们的原型实现因为要将问题简化，所以并没有涉及：
> 1. **如何根据 `@RequestMapping` 提供的各种信息来决定是否调用当前方法？** 我们的原型只要发现当前方法标注有 `@RequestMapping`，即认为它就是将被调用的 Web 请求处理方法，那么**即使 `@RequestMapping` 指定了 `method={RequestMethod.POST}`，我们同样可能在 Web 请求以 GET 形式发送的时候调用当前方法，这显然是违反 `@RequestMapping` 语义的**。
> 2. **如何在数据绑定期间决定将哪个请求参数绑定到方法的哪个参数上？** 通过现有的反射 API 可以获取当前方法的**参数类型**，但**无法获取方法参数的名称**，单靠反射 API 显然无法识别请求参数到方法参数一对一的映射关系，也就无法实现正确的数据绑定。**为了解决这个问题，Spring 2.5 在实现类似功能的时候，使用了 ObjectWeb 的 ASM（`http://asm.objectweb.org/`）类库帮助解决方法参数名称的获取问题。**
> 3. **方法参数同样可能持有相应的注解** —— 显然需要为这些标注有相应注解的方法参数的处理提供更多的分支逻辑，以兼容所有可能的情况，比如：如果指定 Web 请求参数中的 `author` 需要绑定到处理方法的 `name` 方法参数上去，我们可能需要定义处理方法如下：
>    ```java
>    public String processMethod(@RequestParam("author") String name, ...) { … }
>    ```
>    这种情况下，我们不能依赖默认的"请求参数与方法参数名称匹配"的原则进行数据绑定，而**应该以 `@RequestParam` 指定的绑定原则为准**。
> 4. **如果基于注解的 Controller 中某些数据需要通过 `HttpSession` 进行管理，而基于注解的 Controller 又不依赖于任何 Servlet API，该如何在 `HandlerAdapter` 中提供代码逻辑支持呢？**
> 5. **基于注解的 Controller 的请求处理方法返回值有没有限制？** 如果有，可以定义哪些类型？如果没有，`HandlerAdapter` 要如何枚举所有可能的返回值类型呢？我们的原型中只是考虑了两种类型。**在 Spring 2.5 的基于注解的 Controller 中，处理方法的返回值类型只能有规定的几种**，所以这个问题选择了比较简单的解决方案。
> 6. **如果基于注解的 Controller 需要访问模型数据或者返回某些模型数据，`HandlerAdapter` 可以通过哪些方式提供支持？** 是让具体的处理方法通过返回值将模型参数返回，然后由 `HandlerAdapter` 添加到要返回给 `DispatcherServlet` 使用的 `ModelAndView` 中，还是由 `HandlerAdapter` 实现为基于注解的 Controller 传递一个能够进行模型数据访问的对象引用？

> [!abstract] 说了这么多，实际上就一个目的
> 实现一个针对基于注解的 Controller 的 `HandlerAdapter` 的目的是明确的，那就是**将请求信息绑定到具体的 Controller 实例，然后调用相应的处理方法，并将返回结果以 `ModelAndView` 的形式返回给 `DispatcherServlet` 使用**。但是，要实现这样一个 `HandlerAdapter` 的工作量和要考虑的关注点是很多的。**所以，理解原理就好，如果要使用这样一个 `HandlerAdapter` 实现类，还是使用 Spring 2.5 提供的官方支持吧！**

**官方实现：`AnnotationMethodHandlerAdapter`（p562）**

> [!note] Spring 2.5 中为基于注解的 Controller 提供的 `HandlerAdapter` 实现类是 **`org.springframework.web.servlet.mvc.annotation.AnnotationMethodHandlerAdapter`**。该类为我们考虑并实现了以上提到的几乎所有问题，甚至还要更全面。
> **默认情况下，2.5 版本的 `DispatcherServlet` 将在初始化的时候就实例化了一个 `AnnotationMethodHandlerAdapter`，用于支持基于注解的 Controller。** 我想，如果没有对 `AnnotationMethodHandlerAdapter` 的定制需求的话，通常就不用在 `DispatcherServlet` 的 `WebApplicationContext` 中明确地声明一个该类的 bean 定义了。

### 26.3 近看基于注解的 Controller（p562）

> [!tip] 引入场景：报表保存期限设定功能
> 只介绍各种相关概念，难免会枯燥乏味。我们不妨引入一个场景，在这个场景的基础上逐步了解基于注解的 Controller 相关的各个方面。
> 在我们的 FX 系统中，**无论是面向顾客的报表还是法定报表，按照相关法律规定，都需要存储指定的年限以上，比如至少存储 5 年。这个期限是可选的，针对每个报表可能情况各异，所以，我们需要一个针对每个报表存储期限的设定功能。**
> 下面就将以这一功能的开发为背景，来详细介绍基于注解的 Controller 的各项特性。

> [!info] 建议复习原书图表：第 563 页 - 图 26-1 报表保存设定的视图效果
> 核心结论：这是一个典型的"表单显示 + 表单提交"双阶段页面，正好对应下面 `displayReportSettings`（GET）与 `updateReportSetting`（POST）两个处理方法。

#### 26.3.1 声明基于注解的 Controller（p563）

一个基于注解的 Controller 实现类，**在真正成为一个 Controller 之前，只是一个普通的 POJO**。我们可以先给出一个概念上的对象类定义：

```java
public class ReportSettingAnnotationController {
    /* … */
}
```

到目前为止，我们只是先假定，它将用于报表设定功能相关的 Web 请求的处理。**为了让它成为一个真正基于注解的 Controller，我们还有许多事情要做！**

**1. 再谈 `@Controller`（p564）**

```java
@Controller
public class ReportSettingAnnotationController {
}
```

> [!abstract] `@Controller` 是基于注解的 Controller 的**身份象征**，它主要有如下两个作用：
> 1. **使用 `<context:component-scan/>` 之后，标注了 `@Controller` 的对象可以被纳入 Spring 的 IoC 容器进行管理**，这样，就可以为其提供依赖注入等服务；
> 2. **在 `DefaultAnnotationHandlerMapping` 查找对应的 Controller 以处理当前 Web 请求的时候，可以将标注了 `@Controller` 的对象定义列入被考虑的范畴。**
>
> **所以，对于每一个"基于注解的 Controller"的实现类来说，`@Controller` 是必须的！**

**2. `@RequestMapping` 详解（p564）**

> [!note] 只拥有 `@Controller` 这一个标志性注解，并不能让 Spring MVC 框架知道针对当前 Web 请求应该调用哪个基于注解的 Controller 实现类。**我们需要通过 `@RequestMapping` 为 `DefaultAnnotationHandlerMapping` 提供必要的映射信息。**

`@RequestMapping` **可以被标注于类型声明或者方法声明上**：

- 如果声明在**类型定义**上，那么 `@RequestMapping` 通常作为**请求处理映射信息的提供者**；
- 如果声明在**方法定义**上，那么 `@RequestMapping` 更多的是为了**表明当前方法定义是一个 Web 请求处理方法**。当然，这并不妨碍它同时提供请求处理相关的映射信息。

鉴于 `@RequestMapping` 的**双重身份**，我们通常可以通过如下两种组合方式来使用它：

**组合方式一：类型上提供映射信息 + 方法上标志处理方法（代码清单 26-3）**

```java
@Controller
@RequestMapping("/reportSetting.anno")
public class ReportSettingAnnotationController {
    @RequestMapping(method = RequestMethod.GET)
    public String displayReportSettings(...) { /* … */ }

    @RequestMapping(method = RequestMethod.POST)
    public String updateReportSetting(...) { /* … */ }
}
```

> [!note] 类型定义上标注的 `@RequestMapping("/reportSetting.anno")` 使得**所有提交到 `/reportSetting.anno` 的 Web 请求都将由 `ReportSettingAnnotationController` 来处理**。但是：
> - 以 **GET** 方法提交的 HTTP 请求将由 `@RequestMapping(method=RequestMethod.GET)` 所标注的 `displayReportSettings(...)` 方法来处理；
> - 以 **POST** 方法提交的 HTTP 请求将由 `@RequestMapping(method=RequestMethod.POST)` 所标注的 `updateReportSetting(...)` 方法来处理。
>
> 这让我们能够**像 `SimpleFormController` 那样，同时提供表单的显示和处理功能**。

**在方法级别使用 `@RequestMapping` 限定请求的处理范围时，可以指定两个属性：`method` 和 `params`。**

> [!tip] 使用 `params` 属性，可以达到与使用 `ParameterMethodNameResolver` 作为 `MethodNameResolver` 的 `MultiActionController` 类似的功能。

`params` 的两种表达式形式：

| 形式 | 语义 | 示例 |
| --- | --- | --- |
| **`parameterName=parameterValue`** | 表达式的前半部分（参数名）通常相同，由后面的**参数值**部分来区分并限定请求的处理范围 | `@RequestMapping(params="locale=en", method={RequestMethod.POST})` |
| **`parameter`** | 只为每个 `@RequestMapping` 的 `params` 提供某个**参数名**，由**请求中是否存在某一参数**来决定将当前请求交给哪个方法处理 | `@RequestMapping(params="delete", method={RequestMethod.POST})` |

**代码清单 26-4：结合 `params` 使用示例一**

```java
@Controller
@RequestMapping("/requestUrl.anno")
public class MockMultiActionAnnotationController {
    @RequestMapping(params="locale=en",  method={RequestMethod.POST})
    public String processMethodOne(...) { /* … */ }

    @RequestMapping(params="locale=zh", method={RequestMethod.POST})
    public String processMethodTwo(...) { /* … */ }
}
```

> [!note] 如果通过 `http://.../application/requestUrl.anno?parameterName=value` 形式发送请求，那么**不同的 value 值将决定当前 Web 请求由哪个方法定义进行处理**。

**代码清单 26-5：结合 `params` 使用示例二**

```java
@Controller
@RequestMapping("/requestUrl.anno")
public class MockMultiActionAnnotationController {
    @RequestMapping(params="delete", method={RequestMethod.POST})
    public void processMethodOne() { /* … */ }

    @RequestMapping(params="update", method={RequestMethod.POST})
    public void processMethodTwo() { /* … */ }
}
```

**组合方式二：`@RequestMapping` 全部标注于方法定义上，类型定义不标注任何 `@RequestMapping`（代码清单 26-6）**

```java
@Controller
public class MultiActionAnnotationController {
    @RequestMapping("/request1.anno")
    public String processMethod1() { /* … */ }

    @RequestMapping(value="/request2.anno", method={RequestMethod.POST})
    public ModelMap processMethod2() { /* … */ }

    @RequestMapping(value="/request3.anno",
                    method={RequestMethod.GET, RequestMethod.POST})
    public void processMethod3() { /* … */ }
}
```

> [!note] 如果我们想让同一个基于注解的 Controller 实现类中**不同的方法定义对应不同的 Web 请求处理**，那么可以为每个方法定义都提供一个 `@RequestMapping`，而每个 `@RequestMapping` 将提供 Web 请求处理所需要的所有信息。**这种形式的基于注解的 Controller 定义类似于结合 `ParameterMethodNameResolver` 使用的 `MultiActionController`。**
> 现在，`MultiActionAnnotationController` 将可以服务于多个不同的 Web 请求的处理。**基本上，这两种组合方式已经可以囊括所有可能的情况了。**

> [!warning] 注意（p566）
> **不管你将使用哪种方式，启用了 `params` 的 `@RequestMapping` 只允许用于方法定义上。对启用了 `method` 属性的 `@RequestMapping` 也是同样道理。**

**3. 请求处理方法签名规则说明（p566）**

我们使用 `@Controller` 标注 `ReportSettingAnnotationController`，使它成为了一个基于注解的 Controller；又使用 `@RequestMapping` 限定它要处理的 Web 请求，以及该类的哪些方法定义将作为 Web 请求的处理方法。**下一步要搞清楚的，就是如何来定义那些由 `@RequestMapping` 标注了的 Web 请求处理方法。**

> [!note] 只是使用 `@RequestMapping` 标注这些方法，并不能让它们成为你肚子里的蛔虫，我们还是得自己去实现相应的处理逻辑。不过，在这之前，我们得先对用于 Web 请求处理的方法定义做"约法三章"。

使用 `@RequestMapping` 标注的 Web 请求处理方法的签名**比较灵活，我们几乎可以声明并使用任何类型的方法参数**。不过，**以下几种类型的方法参数将拥有更多语义** —— 它们均来自框架内部（或者说 `AnnotationMethodHandlerAdapter`）所管理的对象引用，通过声明这些类型的方法参数，我们就可以获得请求处理过程中所需要的各种依赖：

| 特殊参数类型 | 获得的引用 / 语义 |
| --- | --- |
| **`HttpServletRequest` / `HttpServletResponse` / `HttpSession`** | 框架类将保证该方法被调用的时候会被传入当前对应对象实例 |
| **`org.springframework.web.context.request.WebRequest`** | 与声明 request/response/session 类型的参数效果类似，将在当前处理方法中获得可用的 `WebRequest` 实例 |
| **`java.util.Locale`** | 通过相应 `LocaleResolver` 所返回的对应当前 Web 请求的 `Locale` |
| **`java.io.InputStream` / `java.io.Reader`** | 用于访问对应当前 Web 请求的 request 的内容，相当于声明了 `HttpServletRequest` 类型参数后调用 `request.getInputStream()` 或者 `request.getReader()` 所获得的对象引用 |
| **`java.io.OutputStream` / `java.io.Writer`** | 它们来自 `response.getOutputStream()` 和 `response.getWriter()`，所以，我们可以通过它们向客户端写入相应的数据 |
| **`java.util.Map` / `org.springframework.ui.ModelMap`** | **如果声明了 `Map` 或者 `ModelMap` 类型的方法参数，那么现在可以对模型数据为所欲为了** —— 要获得相应数据也好，添加相应数据也好，这些数据都将反映到视图所对应的模型数据上 |
| **标注了 `@RequestParam` 或 `@ModelAttribute` 的方法参数** | 相应方法参数将根据这两个注解的语义获得相应的对象值 |
| **`org.springframework.validation.Errors` / `BindingResult`** | 用于对 Command 对象进行数据验证的 `Errors` 或者 `BindingResult` 对象。可以向这两种类型的方法参数查询数据验证的结果，也可以在执行相应 `Validator` 进行数据验证之后，向它们添加验证数据 |
| **`org.springframework.web.bind.support.SessionStatus`** | 主要用于管理请求处理之后 Session 的状态，比如**清除 Session 中的指定数据** |

```java
// request 参数示例
@RequestMapping("…")
public void processMethod(HttpServletRequest request, ...) { /* … */ }

// ModelMap 参数示例
@RequestMapping("…")
public void processMethod1(ModelMap model) {
    // 添加模型数据
    model.addAttribute("commandObject", ...);
    // 也可以获取相应模型数据
    Object cmd = model.get("command");
}
```

> [!question] `ModelMap` 是怎么做到"传进去、又带出来"的？你或许会很诧异这怎么可能？
> 实际上，这并不难理解啊。如下所示的原型代码或许可以更容易看清楚到底发生了什么：
> ```java
> ModelAndView mav = ...;
> ModelMap modelMap = new ModelMap();
> // 调用
> processMethod(modelMap);
> // 将模型数据添加到 ModelAndView
> mav.addAllObjects(modelMap);
> return mav;
> ```
> **框架类只需要在调用具体处理方法的时候，将事先初始化的 `Map` 或者 `ModelMap` 实例传给要调用的方法即可，调用完成后，再把其中的数据添加到要返回给视图的 `ModelAndView` 就成了。** 如果你能理解这一点，也就可以触类旁通了 —— 这里所说的这几种特殊类型的方法参数声明得以被特殊对待，基本上都是类似的道理。

**代码清单 26-7：`BindingResult` 使用代码示例**

```java
public String processMethod(@ModelAttribute("command") ReportSettings reportSettings,
                            BindingResult result) {
    Validator validator = ...;
    ValidationUtils.invokeValidator(validator, reportSettings, result);
    if (result.hasErrors()) {
        return FORM_VIEW_NAME;
    }
    return "otherViewName";
}
```

> [!warning] `Errors` / `BindingResult` 的声明顺序限制（p568）
> **声明 `Errors` 或者 `BindingResult` 类型的方法参数有一个限制，它们的声明必须紧跟 Command 对象定义。** 在我们的代码示例中，`BindingResult` 声明紧跟在 Command 对象 `ReportSettings` 之后，**而其他类型的方法参数声明是没有任何顺序限制的**。

**请求处理方法的返回值类型只能有 4 种形式（p568）**

| 返回值类型 | 语义 |
| --- | --- |
| **`org.springframework.web.servlet.ModelAndView`** | 这个不用多说了吧，视图信息和模型信息都能通过它返回 |
| **`java.lang.String`** | 该类型返回值代表**逻辑视图名**，模型数据需要以其他形式提供，比如为处理方法声明一个 `ModelMap` 类型的参数 |
| **`org.springframework.ui.ModelMap`** | `ModelMap` 类型返回值**只包含了模型数据信息而没有视图信息**，框架类将根据**请求的路径，按照默认规则提取相应的逻辑视图名**来使用 |
| **`void`** | 没有任何返回值，**视图信息需要从请求路径中提取默认值**，模型数据需要通过其他形式提供。结合只返回 `String` 类型和只返回 `ModelMap` 类型两种情况下的处理逻辑，也就不难想象框架类将如何处理 `void` 类型的返回值了 |

```java
// ModelMap 返回值时，逻辑视图名从请求路径提取
@RequestMapping("/simple.anno")
public ModelMap processMethod() {
    /* … */
}
// 以上方法定义中，"simple" 将被作为逻辑视图名而使用
```

> [!note] 总之，**为了简化框架类的实现逻辑，处理方法的返回值只允许以上 4 种形式**。开发中将选择哪种类型，完全因人而异。

> [!note] 除了以上列举的这几种特殊类型的方法参数声明，**如果请求处理方法存在其他类型的方法参数声明的话，框架类会根据方法参数的名称、类型，或者注解标志，将 Web 请求的相应参数绑定到这些参数上。**

#### 26.3.2 请求参数到方法参数的绑定（p569）

如果基于注解的 Controller 的处理方法声明的参数类型属于我们规定的那几种特殊类型，那么框架类将为这些特殊类型的方法参数提供框架内管理的相应对象的引用；**而如果处理方法所声明的方法参数类型在规定的几种特殊类型之外，那么 Spring MVC 将根据某些规则把请求参数绑定到这些方法参数上。**

**1. 默认绑定行为（p569）**

> [!abstract] 默认绑定行为是指根据**名称匹配原则**进行的数据绑定。**当请求中的参数名与方法参数名称一致的时候，相应的参数值将被绑定到对应的方法参数上。**

```html
<a href="<c:url value="/pOne.anno?age=30&author=Darren"/>">...</a>
```

```java
@RequestMapping("/pOne.anno")
public String processMethodOne(int age, String author) {
    // assertEquals(30, age);
    // assertEquals("Darren", author);
    return "anno/pOne";
}
```

> [!note] 当在处理方法中实现相应处理逻辑的时候，**框架类可以保证请求参数已经完成类型转换，并绑定到该方法的对应参数上**。这实际上是一个契约关系 —— 只要保证请求参数与方法参数名称的一致，数据绑定就能够顺利完成。

> [!warning] 名称不一致会怎样？（p569）
> 但是，如果把 `int age` 方法参数改为 `int ageOfAuthor`，绑定就会出现问题 —— 因为框架类无法在请求中找到一个名字为 `ageOfAuthor` 的请求参数。这时，`int ageOfAuthor` 会被绑定一个 **`null`** 值，而 **`int` 以及其他原始类型（primitive）是无法接受 `null` 值的，所以在转型期间就会抛出 `org.springframework.beans.TypeMismatchException`**。
> **如果参数类型是 `String` 或者其他引用类型，那么绑定完成后纯粹就是一个 `null` 值了。**

除了可以为基于注解的 Controller 的处理方法定义多个简单的参数类型，我们同样可以指定 **JavaBean** 对象引用（代码清单 26-8）：

```java
@RequestMapping("/pOne.anno")
public String processMethodOne(int age, String author, Book book) {
    /* … */
    return "anno/pOne";
}

public class Book {
    private String bookName;
    private String bookPublisher;
    // getter 和 setter 方法……
}
```

```html
<a href="<c:url value="/pOne.anno?age=30&author=Darren&bookName=UnveilSpring&bookPublisher=unknown"/>">...</a>
```

> [!note] 只要同样保证**请求参数名称能够与指定的 JavaBean 对应的属性名称匹配**，数据绑定就能正确完成。
> 同样的道理，**如果像 `SimpleFormController` 那样需要一个 Command 对象，直接在基于注解的 Controller 的处理方法上，声明一个要使用的 Command 对象类型的方法参数即可。可以说是既方便又快捷。**

**2. 使用 `@RequestParam` 明确地指定绑定关系（p570）**

默认的绑定行为需要我们严格遵守**命名一致性原则**。如果我们对此不满，想自定义绑定关系，可以求助于 `@RequestParam`。

> [!note] `@RequestParam` **只可以标注于方法参数之上**。在为我们的请求处理方法的某个方法参数标注相应的 `@RequestParam` 之后，框架类可以根据 `@RequestParam` 的信息，重新考虑要将哪个请求参数绑定到当前方法参数上。

```java
@RequestMapping("/pOne.anno")
public String processMethodOne(@RequestParam("age") int ageOfAuthor,
                               String author, Book book) {
    /* … */
}
```

> [!note] 现在，如果我们同样以 `http://.../app/pOne.anno?age=30` 的形式发送 Web 请求，那么 `age` 请求参数将按照 `@RequestParam` 的指示绑定到 **`ageOfAuthor`** 方法参数上。

| `@RequestParam` 的 `required` 属性 | 行为 |
| --- | --- |
| **`true`（默认值）** | 要求指定的请求参数**必须存在**；**默认情况下，如果 `@RequestParam` 所指定的请求参数不存在，绑定过程中将抛出异常** |
| **`false`** | 允许 `@RequestParam` 指定的请求参数"时不时地外出休假"（在当前请求中可以存在，也可以不存在）。**如果当前请求中找不到指定名称的请求参数，那么对应的方法参数将获得相应数据类型的默认值** |

```java
@RequestMapping("/pOne.anno")
public String processMethodOne(@RequestParam(value="age", required=false) int ageOfAuthor, ...) {
    /* … */
}
```

**3. 添加自定义数据绑定规则（p570）**

Spring 框架提供的数据绑定采用 **JavaBean 规范的 `PropertyEditor` 机制**进行数据转换。大多数情况下，默认注册的 `PropertyEditor` 实现类就能够满足常见数据类型的转换需求，但特殊类型的转换情况依然存在，这时我们就需要为框架提供针对特殊数据类型转换的自定义 `PropertyEditor` 实现。

在基于注解的 Controller 中，我们可以通过两种方式达到这一目的，**其一是「使用 `@InitBinder` 标注的初始化方法」**：

> [!note] 在 `SimpleFormController` 或者其兄弟类中，如果我们想要对它们所使用的 `DataBinder` 做进一步地定制，通常的做法是覆写父类的 `initBinder(...)` 方法。**在基于注解的 Controller 中，做法与之相似。** 我们只需要在 Controller 实现类中声明任意一个方法，然后使用 **`@InitBinder`** 对该方法进行标注。这样，**框架类在数据绑定之前，将保证该标注了 `@InitBinder` 的初始化方法被调用**。

**代码清单 26-9：`@InitBinder` 声明初始化方法的代码示例**

```java
@Controller
@RequestMapping("/reportSetting.anno")
public class ReportSettingAnnotationController {
    @InitBinder
    public void customizeDataBinder(WebDataBinder dataBinder) {
        PropertyEditor propEditor = ...;
        dataBinder.registerCustomEditor(SomeDataType.class, propEditor);
    }

    @RequestMapping(method = RequestMethod.GET)
    public String displayReportSettings(...) { /* … */ }

    @RequestMapping(method = RequestMethod.POST)
    public String updateReportSetting(...) { /* … */ }
}
```

> [!warning] `@InitBinder` 初始化方法的两个约束（p571）
> 1. **初始化方法不能有返回值**；
> 2. 而且**至少应该有一个类型为 `org.springframework.web.bind.WebDataBinder` 的方法参数** —— 否则，是要对哪个 `DataBinder` 进行定制呢？声明 `WebDataBinder` 类型的方法参数，使得框架可以将它所使用的 `DataBinder` 引用传给我们，以做进一步的定制操作。

> [!note] 初始化方法的方法参数**除了不能使用 Command 对象以及相关的 `Errors`/`BindingResult` 对象之外**，一个典型的基于注解的 Controller 的处理方法可以使用的方法参数类型都可以使用。不过，大多情况下，**在 `WebDataBinder` 之后提供一个 `WebRequest` 或者 `Locale` 对象就足够了** —— 这允许我们根据情况对 `DataBinder` 做相应定制。

**其二是「指定自定义的 `WebBindingInitializer`」（p571）**

> [!question] 动机
> 使用 `@InitBinder` 标注的初始化方法**只能对一个 Controller 对应的 `DataBinder` 做定制**。如果某些 Controller 可以共享相同的一段定制逻辑 —— 比如，几个 Controller 实现类都用到了某一特殊数据类型的绑定，那么它们就可能使用同一个 `PropertyEditor` 实例。这时，**为 `AnnotationMethodHandlerAdapter` 指定一个自定义的 `org.springframework.web.bind.support.WebBindingInitializer` 实例，可以避免在每个 Controller 中都重复定义几乎相同逻辑的 `@InitBinder` 初始化方法。**

**代码清单 26-10：自定义 `WebBindingInitializer` 实现类**

```java
public class GenericBindingInitializer implements WebBindingInitializer {
    public void initBinder(WebDataBinder binder, WebRequest request) {
        PropertyEditor propEditorOne = ...;
        binder.registerCustomEditor(SomeDataType.class, propEditorOne);
        // 如果需要，可以注册更多 PropertyEditor
    }
}
```

为了让它可以为多个基于注解的 Controller 的数据绑定提供服务，我们在 `DispatcherServlet` 的 `WebApplicationContext` 中添加如下配置内容：

```xml
<bean class="org.springframework.web.servlet.mvc.annotation.AnnotationMethodHandlerAdapter">
    <property name="webBindingInitializer">
        <bean class="...GenericBindingInitializer"/>
    </property>
</bean>
```

> [!warning] 注意
> `AnnotationMethodHandlerAdapter` 是 Spring MVC 框架为基于注解的 Controller 提供的 `HandlerAdapter` 实现类。**如果没有在 `DispatcherServlet` 的 `WebApplicationContext` 中明确指定的话，`DispatcherServlet` 将默认初始化一个该类的实例来使用。** 现在我们想为它提供自定义的 `WebBindingInitializer` 实现，**所以，不得不在 `DispatcherServlet` 的 `WebApplicationContext` 中明确指定一个该类对应的 bean 定义了。**
> `DispatcherServlet` 现在可以根据类型获取这一 `AnnotationMethodHandlerAdapter` 来处理基于注解的 Controller。

#### 26.3.3 使用 `@ModelAttribute` 访问模型数据（p572）

> [!note] 在介绍 `@ModelAttribute` 之前，我们要先完成 `ReportSettingAnnotationController` 的一部分功能 —— 已有的功能介绍已经可以完成 80% 的工作了。

**代码清单 26-11：初步充实完善后的 `ReportSettingAnnotationController` 定义**

```java
@Controller
@RequestMapping("/reportSetting.anno")
public class ReportSettingAnnotationController {
    public static final String FORM_VIEW_NAME = "anno/reportSetting";

    @Autowired
    private IReportSettingManager reportSettingManager;

    @RequestMapping(method = RequestMethod.GET)
    public String displayReportSettings(ModelMap model) {
        ReportSettings reportSettings = getReportSettingManager().getReportSettings();
        model.addAttribute("command", reportSettings);
        return FORM_VIEW_NAME;
    }

    @RequestMapping(method = RequestMethod.POST)
    public String updateReportSetting(...) { /* … */ }

    // 对应 reportSettingManager 的 setter/getter 方法定义
}
```

> [!note] 使用 Spring 2.5 的 **`@Autowired`** 为 `ReportSettingAnnotationController` 提供 `IReportSettingManager` 依赖的注入，**这样可以避免通过 XML 配置来完成依赖注入关系的确定**。

要为视图渲染提供更多模型数据，除了像上面这样通过 `ModelMap` 方法参数直接添加之外，基于注解的 Controller 还为我们提供了另一种选择，那就是使用 **`@ModelAttribute`**。

> [!abstract] `@ModelAttribute` 可以应用在**方法级别**和**方法参数**上
> - **标注在方法上**：该方法所返回的数据将被添加到模型数据中。**这类似于 `SimpleFormController` 的 `referenceData` 方法完成的工作**。
> - **标注在方法参数上**：从模型数据中"取"出相应数据并绑定到该参数。

**代码清单 26-12：使用方法级别的 `@ModelAttribute`**

```java
@Controller
@RequestMapping("/reportSetting.anno")
public class ReportSettingAnnotationController {
    public static final String FORM_VIEW_NAME = "anno/reportSetting";

    @Autowired
    private IReportSettingManager reportSettingManager;

    @ModelAttribute("command")
    public ReportSettings referenceDataLikeMethod() {
        ReportSettings reportSettings = getReportSettingManager().getReportSettings();
        return reportSettings;
    }

    @RequestMapping(method = RequestMethod.GET)
    public String displayReportSettings(ModelMap model) {
        return FORM_VIEW_NAME;
    }

    @RequestMapping(method = RequestMethod.POST)
    public String updateReportSetting(...) { /* … */ }

    // 对应 reportSettingManager 的 getter 和 setter 方法
}
```

> [!note] `referenceDataLikeMethod()` 方法所返回的数据将以 `@ModelAttribute("command")` 所指定的 **`command`** 作为键值添加到模型数据中。
> **标注在方法级别上的 `@ModelAttribute` 只提供了对模型数据的"存"操作。如果将 `@ModelAttribute` 标注到处理方法的方法参数上的话（也就是应用在方法参数级别），那么"存取操作"就算圆满了。**

**代码清单 26-13：标注于方法参数的 `@ModelAttribute` 使用代码示例**

```java
@Controller
@RequestMapping("/reportSetting.anno")
public class ReportSettingAnnotationController {
    public static final String FORM_VIEW_NAME = "anno/reportSetting";

    @Autowired
    private IReportSettingManager reportSettingManager;

    @RequestMapping(method = RequestMethod.GET)
    public String displayReportSettings(ModelMap model) {
        ReportSettings reportSettings = getReportSettingManager().getReportSettings();
        model.addAttribute("command", reportSettings);
        return FORM_VIEW_NAME;
    }

    @RequestMapping(method = RequestMethod.POST)
    public String updateReportSetting(@ModelAttribute("command") ReportSettings reportSettings,
                                      BindingResult result, SessionStatus status) {
        if (result.hasErrors()) {
            return FORM_VIEW_NAME;
        }
        getReportSettingManager().updateReportSettings(reportSettings);
        status.setComplete();
        return "redirect:reportSetting.anno";
    }
    // 对应 reportSettingManager 的 getter 和 setter 方法定义
}
```

> [!note] 框架类将保证在调用 `updateReportSetting(...)` 方法处理请求提交的时候，**从模型数据中获得以 `@ModelAttribute("command")` 标注的 `ReportSettings reportSettings`**。`ReportSettings reportSettings` 在该方法定义中**同时身兼 Command 对象的重任**，所以，我们在该参数之后同时添加了 `BindingResult result` 作为第二个方法参数。通过 `BindingResult result`，我们可以获得数据绑定结果，然后根据结果来决定后继流程该如何处理。

> [!question] 那么，`SessionStatus` 在这里是干什么的呢？
> **如果我们现在使用以上的 `ReportSettingAnnotationController` 处理表单提交，就会发现 `updateReportSetting(...)` 方法不能"正确"地工作。为什么呢？** 我们在 GET 方法请求中放到模型数据中的 Command 对象，与 POST 方法提交的请求中从模型数据中获取的 Command 对象是**不同的** —— 因为**这是两个独立的请求**。
> **为了保证 GET 请求和 POST 请求使用模型数据中同一个 Command 对象，我们需要将 GET 请求中的 Command 对象存入 Session 中。** 这样，POST 形式的请求就可以从 Session 中获取同一个 Command 对象了。但是，如何在基于注解的 Controller 中做到这一点呢？**答案就是使用 `@SessionAttributes`。**

#### 26.3.4 通过 `@SessionAttributes` 管理 Session 数据（p574）

为了能够访问 Session，我们当然可以为每个处理方法声明一个 `HttpSession` 类型的方法参数，不过，**这看起来比较"土"**。更多时候，我们可以借助 **`@SessionAttributes`** 来标注哪些数据需要通过 Session 进行管理。

> [!note] `@SessionAttributes` **只应用在类型声明上**。

**代码清单 26-14：`@SessionAttributes` 使用代码示例**

```java
@Controller
@RequestMapping("/reportSetting.anno")
@SessionAttributes({"command"})
public class ReportSettingAnnotationController {
    public static final String FORM_VIEW_NAME = "anno/reportSetting";

    @Autowired
    private IReportSettingManager reportSettingManager;

    @RequestMapping(method = RequestMethod.GET)
    public String displayReportSettings(ModelMap model) {
        ReportSettings reportSettings = getReportSettingManager().getReportSettings();
        model.addAttribute("command", reportSettings);
        return FORM_VIEW_NAME;
    }

    @RequestMapping(method = RequestMethod.POST)
    public String updateReportSetting(@ModelAttribute("command") ReportSettings reportSettings,
                                      BindingResult result, SessionStatus status) {
        if (result.hasErrors()) {
            return FORM_VIEW_NAME;
        }
        getReportSettingManager().updateReportSettings(reportSettings);
        status.setComplete();
        return "redirect:reportSetting.anno";
    }
    // 对应 reportSettingManager 的 getter 和 setter 方法定义
}
```

> [!abstract] 一句话机制（p575）
> **在 GET 请求中添加到模型数据的 Command 对象将被存入 Session，而在 POST 请求处理期间从模型数据获得的，就是当初存入 Session 的同一个 Command 对象了。`SessionStatus` 的作用是将使用完的数据清除出 Session。**

> [!note] `@SessionAttributes` 允许以**属性名称**或者**类型**两种方法，来表明将哪些数据通过 Session 进行管理。以上我们使用的是指定属性名称的方式，但通过类型来指定也是可行的：
> ```java
> @SessionAttributes(types = ReportSettings.class)
> ```
> 两种指定方式可以在开发过程中根据情况选用。

**代码清单 26-15：`ReportSettingAnnotationController` 对应的视图模板代码示例**

> [!warning] 原书该 JSP 片段 OCR 破损严重（`sample.jsp` 的 `display:table` / `form:radiobutton` 标签几乎全部糊掉）。下面按原书意图还原可读版本，**标签名与属性名为还原结果，非逐字照抄**。

```jsp
<form:form action="reportSetting.anno">
    <form:errors path="*"/><br/>
    <display:table name="command.reportSettings" id="row">
        <display:caption>报表保存期限设定</display:caption>
        <display:column property="reportName" title="报表名称"/>
        <display:column title="保存期限">
            <form:radiobutton path="reportSettings[${row_rowNum - 1}].holdingYears"
                              value="5"  label="五年"/>
            <form:radiobutton path="reportSettings[${row_rowNum - 1}].holdingYears"
                              value="10" label="十年"/>
        </display:column>
    </display:table>
    <input type="submit" value="更新"/>
</form:form>
```

> [!note] 到此为止，我们接触了基于注解的 Controller 所有的特性。如果我们使用代码清单 26-15 给出的视图模板结合最终完成的 `ReportSettingAnnotationController`，那么，最初设定的功能需求即告完成。
> 最后，希望你能在使用基于注解的 Controller 过程中融入更多的轻松与快乐！

### 26.4 小结（p576）

> [!abstract] Spring 2.5 中新添加的基于注解的 Controller 形式，可以让我们以更加灵活高效的方式开发基于 Spring MVC 的 Web 应用。**实际上，这种基于注解的 Controller 形式并没太多新意，只是在现有 Spring MVC 框架的基础上做出的自定义功能扩展。** 本章在分析基于注解的 Controller 形式的实现原理的基础上，对基于注解的 Controller 形式给出了详细的介绍，并进行了深入地剖析。

> [!question] 第 26 章自测
> 1. 基于注解的 Controller 背后需要哪两个框架角色支撑？官方实现分别叫什么？它们是否需要在 XML 中显式声明？
> 2. 为什么必须标注 `@Controller` 而不能只标注 `@RequestMapping`？
> 3. `@RequestMapping` 标注在类型上与方法上，语义有何不同？`params` 有哪两种表达式形式？
> 4. 请求处理方法支持哪些"特殊"参数类型？`BindingResult` 的声明位置有什么限制？
> 5. 返回值只允许哪 4 种？返回 `ModelMap` 或 `void` 时视图名从哪来？
> 6. `@RequestParam` 的 `required` 默认为何？设为 `false` 后找不到参数会怎样？原始类型 `int` 绑定失败会抛什么异常？
> 7. `@InitBinder` 与自定义 `WebBindingInitializer` 各自的适用范围？
> 8. 为什么需要 `@SessionAttributes` + `SessionStatus`？（GET 与 POST 是两个独立请求）

## 第27章 Spring MVC 之扩展篇（p577）

> [!tip] 本章内容
> - Spring MVC 也 Convention Over Configuration
> - Spring 3.0 展望
> - 小结

### 27.1 Spring MVC 也 Convention Over Configuration（p577）

随着 **Ruby On Rails** 这一 Web 开发框架的流行，**Convention Over Configuration** 的理念也越来越受到大家的欢迎。而 Spring MVC 的良好设计，也使得扩展它并加入 Convention Over Configuration 的元素变得并非什么难事。

> [!warning] 注意（版本语境）
> **Spring MVC 提供的 Convention Over Configuration 支持，是在 Spring 2.0 发布之后引入的。在 Spring 2.5 发布之后，我们更倾向于基于注解的 Controller。** 在扩展篇依然对 Spring MVC 中 Convention over Configuration 进行介绍的目的是，**帮助大家扩展思路，让大家可以进一步地了解 Spring MVC 的良好设计所赋予我们"扩展现有框架的能力"**。

#### 27.1.1 Convention Over Configuration 简介（p577）

> [!abstract] 定义
> Convention Over Configuration，国内技术社区通常称其为**"惯例优于配置"**或者**"惯例优先原则"**。它所倡导的理念是：**如果系统中某些映射关系可以通过事先约定的规则确定，那么优先使用事先约定的规则来确定当前映射关系**，这样可以避免将所有的映射关系通过配置的方式来表述，进而大大减少配置量，提高开发效率。

**对照示例：ORM 中的 PO 与数据库表映射**

| 做法 | 说明 |
| --- | --- |
| Java 平台 ORM 产品早先的做法 | PO（Persistence Object）与数据库表之间的映射关系，大多是通过**配置文件**来表述的 |
| Ruby On Rails 的 **ActiveRecord** | 按照**约定规则**，直接根据对象类名推测该类所映射到的数据库表。比如 `User` 类将映射到 `users` 数据库表 —— **对象与数据库表之间的命名约定确定了二者之间的映射关系，而不需要任何附加的配置文件来明确这一点** |

> [!note] 权衡（p577）
> Java 平台最初更多偏重于使用外部配置，是因为**外部配置可以带给应用程序和开发人员很大的灵活性**。但随着系统规模的增长，配置的工作量显然也是有增无减；通过 Convention Over Configuration 的方式，**虽然失去了部分的灵活性，但可以极大减少配置的工作量，提高日常开发效率**。权衡利弊之后，我们就可以做出自己的选择了。

> [!tip] Convention 与 Configuration 不是对立关系
> 实际上，Convention Over Configuration 的理念与使用外部配置**并不冲突**。使用 Convention Over Configuration **并不意味着我们就丢弃外部配置方式**，我们依然可以通过外部配置来**覆盖**默认约定所确定的映射关系。甚至，在通过事先的约定无法确定所需要的映射关系的情况下，**外部配置将成为"后备军"以确保万无一失**。
> **所以，在 Convention Over Configuration 中，Convention 与 Configuration 的关系更多是协作关系，只不过 Convention 会优先上场罢啦！** 从这一角度来说，将 Convention Over Configuration 称为**"约定优先于配置"**或许更贴切一些。

#### 27.1.2 Spring MVC 中的 Convention Over Configuration（p578）

Spring 从来不会将好的理念和实践方式拒之门外，所以，**Spring 框架发布 2.0 版本的同时，为 Spring MVC 添加了 Convention Over Configuration 的支持**，并借此进一步简化了 Spring MVC Web 框架的使用。

**我们先对 Web 请求处理过程中所涉及的各个角色之间的映射关系做事先约定：**

| 约定项 | 内容 |
| --- | --- |
| 客户端请求 | `http://server:port/application/sample.do` |
| Handler | 服务器端将根据请求的 URL，选用类名为 **`SampleController`** 的 Handler 来处理当前请求 |
| 视图 | 请求处理完成后，同样根据请求的 URL，选择名称为 **`sample.jsp`** 的模板文件进行视图渲染 |

**1. Web 请求与 Handler 之间的约定（p578）**

在 Spring MVC 中，Web 请求与请求处理 Handler 之间的关系是由 `HandlerMapping` 来管理的。不过，通常情况下使用的 `BeanNameUrlHandlerMapping` 或者 `SimpleUrlHandlerMapping` **都是通过配置来管理请求与 Handler 之间的映射关系，要使用 Convention Over Configuration 显然不能依靠它们**。

官方实现：**`org.springframework.web.servlet.mvc.support.ControllerClassNameHandlerMapping`**（2.0 版本之后提供）。

**约定规则**

| Handler 类型 | 规则 | 示例 |
| --- | --- | --- |
| **简单的 Controller 实现** | 将**去除 `Controller` 后缀的类名**作为映射的请求路径 | `CoCController` → `/coc*`；`SpringController` → `/spring*` |
| **`MultiActionController`** | 采用了类似 Servlet 映射中的**前缀映射规则** | `CoCController` → `/coc/*`；`SpringController` → `/spring/*` |

> [!note] 默认情况下，转换后的结果**均为小写**，但我们可以通过将 `ControllerClassNameHandlerMapping` 的 **`caseSensitive`** 设置为 `true` 更改这一默认行为。
> 对于 `MultiActionController`，结合 **`InternalPathMethodNameResolver`** 使用的话，恰好可以达到与 Ruby On Rails 通常做法类似的映射效果。

**可定制属性**

| 属性 | 作用 | 示例 |
| --- | --- | --- |
| **`pathPrefix`** | 允许在默认约定规则的基础上，让相应的 Controller 去处理带有**指定路径前缀**的请求 | 设 `pathPrefix="module"` 后，`SampleController` 处理的请求变成 `http://server:port/application/module/sample.do` |
| **`basePackage`** | 按功能模块分包时，用包名余下部分作为路径前缀 | 见下 |
| **`excludedClasses` / `excludedPackages`** | 允许将某些 Controller 实现类排除在 `ControllerClassNameHandlerMapping` 所管理的映射之外 | — |

```xml
<bean id="cocHandlerMapping"
      class="org.springframework.web.servlet.mvc.support.ControllerClassNameHandlerMapping"
      p:order="1" p:pathPrefix="module"/>
```

**`basePackage` 示例（p579）**：假设我们的 Controller 实现类按照功能模块划分，定义在不同的包下：

| 类 | 请求路径 |
| --- | --- |
| `cn.spring21.simplefx.controller.group.SampleController` | `group/sample.do` |
| `cn.spring21.simplefx.controller.rate.SampleController` | `rate/sample.do` |
| `cn.spring21.simplefx.controller.report.SampleController` | `report/sample.do` |

（将 `basePackage` 设定为 `cn.spring21.simplefx.controller.` 时）—— **这对于按照功能模块进行管理的实践比较实用。**

> [!note] **如果没有为 `DispatcherServlet` 明确声明一个可用的 `HandlerMapping` 实例，那么 `DispatcherServlet` 将在初始化的时候默认启用一个 `ControllerClassNameHandlerMapping`（随同的还有 `BeanNameUrlHandlerMapping`）。** 除非要对 `ControllerClassNameHandlerMapping` 的约定规则进行定制，通常情况下，**不需要在 `DispatcherServlet` 的 `WebApplicationContext` 中声明它**，就能使用 Convention Over Configuration 的支持了。

```xml
<!-- 现在，要为 http://server:port/application/sample.do 形式的请求提供 Controller 实现，
     只需要按照约定定义一个 SampleController，然后注册到 IoC 容器中即可 -->
<bean id="sample" class="...SampleController"/>
```

> [!tip] 对比
> 如果是使用 `BeanNameUrlHandlerMapping` 或者 `SimpleUrlHandlerMapping`，除了添加 Controller 的 bean 定义之外，**还得添加映射信息的配置。现在，这些都可以免了**。

> [!warning] 注意
> 最初在注册相应 Controller 实例的时候，可能**必须指定符合约定的 bean 定义名称**，比如 `id="sample"`。不过，**最新的 Spring 中，即使不声明 bean 定义名称也是可以的。**

**2. ModelAndView 中的约定（p579）**

在相应的视图模板访问模型数据的时候，需要根据数据项的键（key）来获取对应的数据值。所以，通常情况下，我们都是按照如下形式将模型数据添加到 `ModelAndView` 的：

```java
ModelAndView mav = new ModelAndView();
mav.addObject("key1", value1);
mav.addObject("key2", value2);
```

但现在引入 Convention Over Configuration 理念之后，**即使我们不指定添加到 `ModelAndView` 中的数据所对应的键，按照约定，`ModelAndView` 依然可以为添加的数据提供一个默认的键（key）来标志它**：

```java
ModelAndView mav = new ModelAndView();
Customer cust = ...;
mav.addObject(cust);
// -> key = "customer"

Customer[] customers = ...;
mav.addObject(customers);
// -> key = "customerList"
```

> [!note] 默认键生成规则（p580）
> - 如果添加的数据类型为**单一对象**的话，**数据对应的类名转换为小写**，即为其所对应的键；
> - 而如果添加的数据类型为**集合或者数组**的话，**集合或者数组中的对象类型所对应的类名转换为小写然后添加 `List` 后缀**所得的结果，将作为其在模型中的键（key）。

**3. Web 请求与视图之间的约定（p580）**

相应 Controller 处理完当前 Web 请求之后，会通过 `ModelAndView` 返回后继流程要使用的逻辑视图名。但通常情况下，我们都是明确指定 `ModelAndView` 所返回的逻辑视图名是什么 —— **对于 Convention Over Configuration 来说，这显然是多此一举的**。所以，要朝着 Convention Over Configuration 迈进的话，我们就不应该每次去明确指定当前请求对应的逻辑视图名是什么。**可是，这样的话，`ViewResolver` 如何决定返回哪个视图呢？**

> [!question] 坦率地讲
> 不能从 `ModelAndView` 中取得一个逻辑视图名的话，**`ViewResolver` 确实无能为力** —— 它不能凭空造一个视图出来，或者随便挑一个返回；而且，**`ViewResolver` 接口定义中并不涉及 `HttpServletRequest`，它显然也无法根据请求的 URL 来推测可能使用的逻辑视图名是哪个**。

**解决方案：`RequestToViewNameTranslator`**

为了让 `ViewResolver` 能够从请求 URL 中根据约定提取默认的逻辑视图名，Spring MVC 引入了 `org.springframework.web.servlet.RequestToViewNameTranslator`。**当框架内部不能从 `ModelAndView` 中获取可用的逻辑视图名的时候，由 `RequestToViewNameTranslator` 根据约定从当前请求的 URL 中提取。** 显然，该接口必定与 `HttpServletRequest` 有所关联：

```java
public interface RequestToViewNameTranslator {
    String getViewName(HttpServletRequest request) throws Exception;
}
```

> [!note] 在 `RequestToViewNameTranslator` 按照约定从请求的 URL 中提取到可用的逻辑视图名之后，`ViewResolver` 就可以正常工作了。

**官方实现：`DefaultRequestToViewNameTranslator`（p580）**

> [!note] `RequestToViewNameTranslator` 接口在 Spring MVC 框架内**只有一个实现**，即 `org.springframework.web.servlet.view.DefaultRequestToViewNameTranslator`。**`DispatcherServlet` 在初始化的时候，将默认使用该实现类来处理 Convention Over Configuration 情况下请求 URL 到视图的映射关系。**
> `DefaultRequestToViewNameTranslator` 在处理请求到视图名的映射关系的时候，**行为上与 `ControllerClassNameHandlerMapping` 处理请求到 Handler 的映射关系是类似的**：
> - `http://.../application/sample.do` → **`sample`**
> - `http://.../application/module/sample.do` → **`module/sample`**
>
> 另外，我们同样可以通过 `DefaultRequestToViewNameTranslator` 的相应属性对默认的映射约定进行定制，比如通过 **`prefix`** 或者 **`suffix`** 属性为默认提取的视图名添加相应的前缀或者后缀等。

> [!note] 当 `ViewResolver` 根据 `RequestToViewNameTranslator` 从请求 URL 中提取的逻辑视图名返回对应的视图的时候，**整个按照 Convention Over Configuration 方式处理 Web 请求的过程就算完成了！**

### 27.2 Spring 3.0 展望（p581）

> [!abstract] 在 Spring 3.0 中，针对 Spring MVC 的更新幅度应该算是最大的了吧！

| 方向 | 内容 |
| --- | --- |
| **① 注解驱动进一步强化** | 首先，在 Spring 2.5 发布之后，"基于注解的 Controller"就已经成为最被推荐的 Spring MVC 实践方式。在 Spring 3.0 中，这种实践倡导将被进一步增强 —— **Spring MVC 将更倾向于成为 Spring `@MVC`**，以注解驱动的 Spring MVC 开发将在 Spring 3.0 中红遍整个天 |
| **② 可能追加对 JSF 2.0 的正式支持** | 其次，Spring 团队在发布了 Spring 3.0 M2 之后的博客中阐述到，他们还可能考虑在 Spring 3.0 中追加对 **JSF 2.0** 的正式支持，**但这依然没有成为定局** —— 能不能成为现实，还要看增加这样的支持是否会对现有的 Spring MVC 框架造成很大的变更，或者也有可能针对 JSF 2.0 变更现有的 Spring MVC 实现架构。所有这些都只能在 Spring 3.0 发布之后才可知晓 |
| **③ REST 支持成为重头戏** | 在 Spring 3.0 中，针对 **REST** 的支持将成为重头戏。根据 Spring 团队博客上的相关信息可以知道（可参看 `http://blog.springsource.com/2009/03/08/rest-in-spring-3-mvc/`），**针对 REST 的支持将被集成到 Spring MVC 的核心当中**，这将大大简化使用 Spring MVC 或者说 Spring `@MVC` 开发 REST 应用的难度 |

**Spring 3.0 将为 Spring MVC 更新／增加如下装备（p581）**

| 装备 | 说明 |
| --- | --- |
| **`ContentNegotiatingViewResolver`** | 为了能够适应 REST 对视图类型显示的需要，自定义的 `ViewResolver` 被引入 |
| **URI Template** | 结合 `@PathVariable`，我们可以定义满足 URI Template 形式的请求处理映射（见下） |
| **各种新的 View 实现** | 这包括 `AbstractAtomFeedView`、`AbstractRssFeedView`、`MarshallingView` 以及 `JacksonJsonView` |
| **`HiddenHttpMethodFilter`** | 虽然 HTTP 定义有 **PUT、POST、GET 和 DELETE** 四种方法，但通常 **HTML 只支持 GET 和 POST 两种**。要实现 REST 形式的服务，我们就得"曲线救国"，比如通过 JavaScript 来发送相应请求。`HiddenHttpMethodFilter` 是一个 Servlet 的 Filter 实现，其作用在于**它可以拦截并转换相应的请求方法，使得这一切对后端透明**。Spring 3.0 中通过**增强的 form 标签库**和 `HiddenHttpMethodFilter` 为基于 REST 的应用开发提供了一套完备的服务 |

```java
// 以下代码摘自 SpringSource Blog
@RequestMapping(value = "/hotels/{hotel}/bookings/{booking}", method = RequestMethod.GET)
public String getBooking(@PathVariable("hotel") long hotelId,
                         @PathVariable("booking") long bookingId, Model model) {
    Hotel hotel = hotelService.getHotel(hotelId);
    Booking booking = hotel.getBooking(bookingId);
    model.addAttribute("booking", booking);
    return "bookings";
}
```

> [!note] 通过 `@PathVariable` 标注的方法参数将被绑定请求映射中相应位置的值。比如，针对以上代码定义，**在 `/hotels/1/bookings/2` 的情况下，`1` 将被绑定到 `hotelId` 方法参数，而 `2` 将被绑定到 `bookingId` 方法参数**。

> [!note] 另外，Spring 3.0 也将对 **Spring Portal MVC** 进行升级，以支持 **Portlet 2.0 API**。与 Spring MVC 将更倾向于 `@MVC` 相类似，Spring Portal MVC 注定也将向这个方向发展，相应的注解将被添加或者被强化。
> 总之，让我们拭目以待，期待 Spring 3.0 为我们带来更多的惊喜！

### 27.3 小结（p582）

> [!abstract] 显然，Spring MVC 良好的架构设计使得引入 Convention Over Configuration 的理念变得极其轻松 —— **只提供一个自定义的 `HandlerMapping` 和扩展的 `RequestToViewNameTranslator` 就搞定了**。
> 实际上，纵观 Spring MVC，我们会发现，无论是 Spring 2.5 后引入基于注解的 Controller，还是 Spring 2.0 之后引入的 Convention Over Configuration，**它们都是在保持 Spring MVC 框架总体一致性的基础上添加的自定义扩展而已**。如果需要，我们同样可以通过扩展 Spring MVC 来引入更多新的特性或者理念，不是吗？

> [!question] 第 27 章自测
> 1. Convention Over Configuration 与"零配置"是一回事吗？外部配置在其中扮演什么角色？
> 2. `ControllerClassNameHandlerMapping` 对普通 Controller 与 `MultiActionController` 的映射约定有何不同？
> 3. `mav.addObject(obj)` 不指定 key 时，单一对象与集合分别生成什么 key？
> 4. `ModelAndView` 里没有视图名时，是谁来补位的？接口名叫什么？默认实现是什么？

---

# 第七部分 Spring 框架对 J2EE 服务的集成和支持（p583）

> [!abstract] 部分导言
> **Java EE（原来的 J2EE）平台由许多企业级应用服务组成，比如 JMS、JTA、JavaMail 等，这些服务规范所给出的 API 设计虽然强大，但往往过于底层。如果不能对这些 API 的使用做适当封装，开发人员在日常开发过程中势必消耗大量的精力在 API 的研读或者重复劳动上。**
> 鉴于此，**Spring 框架通过近乎一致的方式对每种 Java EE 服务的使用进行了合适的封装**，以此来帮助我们简化日常的开发工作。这正是本部分将要展示的内容。

本部分覆盖的章节：

| 章 | 主题 |
| --- | --- |
| 第 28 章 | Spring 框架内的 JNDI 支持 |
| 第 29 章 | Spring 框架对 JMS 的集成 |
| 第 30 章 | 使用 Spring 发送 E-mail |
| 第 31 章 | Spring 中的任务调度和线程池支持 |
| 第 32 章 | Spring 框架对 J2EE 服务集成之扩展篇 |
| 第 33 章 | Spring 远程方案 |

## 第28章 Spring 框架内的 JNDI 支持（p584）

### 28.1 JNDI 简单回顾（p584）

**JNDI**（Java Naming and Directory Interface，Java 命名与目录接口），其主要目的是为了**统一各种命名与目录服务（naming service / directory service）的访问接口** —— **这与 JDBC 规范的提出目的有异曲同工之妙**。

整个 JNDI 的架构由 **API** 和 **SPI**（Service Provider Interface）两部分组成：

| 层 | 公开给谁 | 作用 |
| --- | --- | --- |
| **JNDI API** | 主要公开给 **Java 应用程序**使用 | 它为 Java 应用程序访问各种命名与目录服务提供了**统一的接口**。不管 Java 应用程序将访问的命名和目录服务如何变换，只要 Java 应用程序是通过 JNDI API 进行命名和目录服务访问的，就可以"无视"各种具体命名和目录服务的差异和变更 |
| **JNDI SPI** | 主要公开给具体命名或者目录服务**提供商（Vendor）**使用 | 它为各种具体的命名和目录服务产品提供了一个**扩展层**。提供商如果愿意加入 JNDI 规范的行列，就可以根据 JNDI SPI 规范，给出针对自己命名或者目录服务产品的 SPI 实现，然后集成到 JNDI 架构中。除非你被委以重任，要为某种命名和目录服务产品提供 JNDI 的 SPI 实现，**大部分情况下，我们都只是直接跟 JNDI 的 API 打交道** |

> [!info] 建议复习原书图表：第 584 页 - 图 28-1 JNDI 架构示意图
> 核心结论：**上层 Java 应用 → JNDI API → JNDI SPI → 各种具体命名/目录服务产品**，"统一接口 + 可插拔实现"与 JDBC 完全同构。

> [!warning] 注意（p585）
> JNDI 的架构设计拥有良好的**通用性**（从 API 角度）和**扩展性**（从 SPI 角度），这使得我们可以以统一的方式访问任何命名与目录服务，只要有相应的 SPI 实现就行。不过，或许你也注意到了，**大多数时候，我们是直接使用 Java 应用服务器所提供的 JNDI 服务实现**（各个应用服务器需要根据 Java EE 规范提供相应的 JNDI 服务）。**但不要让这种特例蒙蔽了我们的双眼，JNDI 实际上很强大的哦！**

> [!abstract] JNDI 在 Java EE 平台上的核心价值：隔离层
> 在 Java EE 平台上，**JNDI 更多的是为资源的访问和部署提供一个"隔离层"**。如果我们通过 JNDI 进行相应资源的部署，并通过 JNDI 对这些绑定到 JNDI 服务的资源进行访问，那么，**对资源进行访问的应用程序以及具体资源的部署就都能够独立演化** —— 即使系统管理员因为某些原因要对某些资源的部署做相应的调整，**使用 JNDI 对这些资源进行访问的应用程序也不会因此受影响**。

> [!note] 现有的许多 Java EE 服务都依赖于 JNDI 来访问相应资源，比如 **JMS 需要通过 JNDI 获取 `ConnectionFactory`，EJB 需要通过 JNDI 获取 HOME 接口的引用**等。为了使大家能够更好地理解 Spring 框架对这些 Java EE 服务的集成，出于铺垫的考虑，我们不得不把了解"Spring 对 JNDI 的支持"作为我们本部分探索之旅的始发站。现在要发车啦！
> 更多有关 JNDI 的信息可以参考 Sun 公司提供的 "The JNDI Tutorial"（`http://java.sun.com/products/jndi/tutorial/`）或者网上的相关资源。

### 28.2 Spring 框架内 JNDI 访问的基石 —— JndiTemplate（p585）

实际上，相对于 JDBC API 来说，JNDI API 的使用看起来要简单得多。不过，与我们所要达到的要求还有一定的距离。

**代码清单 28-1：JNDI API 的使用示例（传统风格）**

```java
public DataSource getDataSourceInTraditionalStyle() throws NamingException {
    Hashtable env = new Hashtable();
    env.put(Context.INITIAL_CONTEXT_FACTORY, "...");
    env.put(Context.PROVIDER_URL, "...");
    // 其他可用的设置……
    Context context = null;
    try {
        context = new InitialContext(env);
        return (DataSource) context.lookup("jdbc/yourDataSource");
    } finally {
        if (context != null) {
            // …（原书此处代码片段在 OCR 中被截断）
        }
    }
}
```

> [!warning] 原书代码清单 28-1 的 `finally` 块在 OCR 中被截断（只留下 `if (context != null) {`），上方 `context.close()` 为按 JNDI 惯用写法补全。

> [!warning] 原书代码清单 28-1 中两处 `catch` 块内都只写了 `e.printStackTrace(); // 不要这样做` —— 这是**反面示例**，作者特意标注"不要这样做"。实际应使用日志框架记录。

> [!abstract] 痛点（p586）
> 实际上，在代码清单 28-1 中，**我们只需要一个 DataSource**。我想其中只有 `(DataSource) context.lookup("jdbc/yourDataSource")` 对我们是紧要的。**要是每次通过 JNDI 来获取相应的资源引用，都书写这么一堆逻辑近乎不变的代码，肯定是怎么看怎么不爽啦！**
> 你可以说这是一个传统，你也可以说这是 Spring 框架在 API 设计上的一致性 —— **模板方法模式在这里又一次与我们相遇了。**

Spring 框架提供了 **`org.springframework.jndi.JndiTemplate`** 这一 Helper 类以帮助我们简化一系列的 JNDI 操作，**包括对象的查找、绑定或者解除绑定等**。

**代码清单 28-2：`JndiTemplate` 的核心方法定义**

```java
public Object execute(JndiCallback contextCallback) throws NamingException {
    Context ctx = createInitialContext();
    try {
        return contextCallback.doInContext(ctx);
    } finally {
        try {
            ctx.close();
        } catch (NamingException ex) {
            logger.debug("Could not close JNDI InitialContext", ex);
        }
    }
}
```

> [!note] `JndiCallback` 回调接口负责提供具体的 JNDI 访问逻辑，而**底层的 JNDI 基础设施管理则由当前模板方法来负责**。**在 JNDI 访问逻辑需要进一步定制的时候，我们才会考虑 `execute` 方法加 `JndiCallback` 的使用模式**；对于常见的 JNDI 访问操作，`JndiTemplate` 在 `execute()` 核心模板方法上构建的各种便利模板方法将是首选。

**对比：使用 `JndiTemplate` 与传统 API 的差别（p586）**

```java
public DataSource getDataSourceViaJndiTemplate() throws NamingException {
    Properties env = new Properties();
    env.setProperty(Context.INITIAL_CONTEXT_FACTORY, "...");
    env.setProperty(Context.PROVIDER_URL, "...");
    // 其他可能的设置……
    JndiTemplate jndiTemplate = new JndiTemplate(env);
    return (DataSource) jndiTemplate.lookup("jdbc/yourDataSource");
}
```

> [!tip] 更好的做法是把 `JndiTemplate` 交给 IoC 容器（p586）
> 当然，实际情况下我们不会把初始化 JNDI 的环境设置数据硬编码到代码中，**将 `JndiTemplate` 添加到 Spring 的 IoC 容器然后注入给依赖的对象或许会更好**：

```xml
<bean id="jndiTemplate" class="org.springframework.jndi.JndiTemplate">
    <property name="environment">
        <props>
            <prop key="java.naming.factory.initial">...</prop>
            <prop key="java.naming.provider.url">...</prop>
        </props>
    </property>
</bean>
```

> [!note] 现在，谁需要 JNDI 访问支持，将 `JndiTemplate` 注入给它就行。而且，**我想现在访问 JNDI 的代码就真的只有一行啦。**

### 28.3 JNDI 对象的依赖注入 —— `JndiObjectFactoryBean`（p587）

> [!warning] 不要滥用 `JndiTemplate`
> 尽管 `JndiTemplate` 在一定程度上简化了 JNDI 的访问操作，但并不意味着我们就可以不分场合地滥用 `JndiTemplate`。**那些依赖于绑定到 JNDI 服务某项资源的对象，实际上并不关心该项资源到底是来自 JNDI 服务还是其他位置**，所以，如果我们在这些对象内直接使用 `JndiTemplate` 甚至是 JNDI 的 `Context` 为其获取相应依赖的话，**势必造成当前业务对象与 Spring API 和 JNDI API 的过紧耦合**。

> [!abstract] 解决思路
> 为了避免这种问题，我们应该**将 JNDI 资源访问相关逻辑剥离出当前对象**，由其他辅助对象来实现这些逻辑，并将辅助对象获取到的被依赖对象**注入**到需要它的对象中。Spring 框架提供的 **`org.springframework.jndi.JndiObjectFactoryBean`** 将帮助我们完成类似的使命。

`JndiObjectFactoryBean` 是 Spring 的 **`FactoryBean`** 实现类，负责根据请求的 JNDI 名称，查找并返回绑定到 JNDI 服务的相应资源引用。**帮助 `JndiObjectFactoryBean` 完成所有 JNDI 访问操作的，自然就是 `JndiTemplate`。**

> [!note] 鉴于 `FactoryBean` 的特殊性质，当我们把 `JndiObjectFactoryBean` 作为依赖注入给相应对象之后，**该对象获取的依赖对象将是 `JndiObjectFactoryBean` 通过 JNDI 所获取的资源引用，而不是 `JndiObjectFactoryBean` 本身**。

```java
public class DataSourceRequired {
    private DataSource dataSource;
    // getter 和 setter 等方法定义……
}
```

```xml
<bean id="dataSource"
      class="org.springframework.jndi.JndiObjectFactoryBean"
      p:jndiName="jdbc/yourDataSource"/>

<bean id="target" class="...DataSourceRequired" p:dataSource-ref="dataSource"/>
```

> [!tip] Spring 2.0 之后的简化写法（p587）
> 当然，Spring 2.0 发布之后，以上配置内容在**引入了 `jee` 命名空间的 XSD 配置文件**中可以进一步简化：

```xml
<jee:jndi-lookup id="dataSource" jndi-name="jdbc/yourDataSource"/>
<bean id="target" class="..DataSourceRequired" p:dataSource-ref="dataSource"/>
```

> [!note] 不管最终我们将使用何种配置形式，我们的目的都是相同的，那就是**通过 `JndiObjectFactoryBean` 的存在，让对象与其所依赖的对象与 JNDI 不发生任何的耦合。**

**表 28-1：`JndiObjectFactoryBean` 行为定制属性表（p588）**

| 属性 | 默认值 | 行为 |
| --- | --- | --- |
| **`lookupOnStartup`** | `true` | 该属性默认值使得 `JndiObjectFactoryBean` **在实例化之初就查找并获取 `jndiName` 属性所对应的 JNDI 资源**。如果将其设置为 `false`，**需要同时设置 `proxyInterfaces` 属性以表明 JNDI 资源所对应类型**。这样，`JndiObjectFactoryBean` 将通过 **`JndiObjectTargetSource`** 返回请求类型的一个**代理对象**，从而可以在**被请求的时候再执行查找** |
| **`cache`** | `true` | 默认值使得 `JndiObjectFactoryBean` 将**缓存查找结果**。如果要避免查找结果的缓存，可以将其设置为 `false`，**并同时指定 `proxyInterfaces`** —— 因为 `JndiObjectFactoryBean` 背后将使用 `JndiObjectTargetSource` 构建查找的代理对象，**采用基于接口的代理机制，所以 `proxyInterfaces` 在这两种情况下是必须的** |
| **`defaultObject`** | `null` | 当查找失败的时候，**如果 `defaultObject` 非空**， `JndiObjectFactoryBean` 可以将其作为**后备结果返回**，**否则将抛出异常** |

> [!note] 从表 28-1 中我们可以知道，**当将 `lookupOnStartup` 和 `cache` 设置为 `false` 的时候，需要指定 `proxyInterfaces` 属性以使得 `JndiObjectTargetSource` 可以构建相应的代理对象。**
> 这个 `JndiObjectTargetSource` 实际上就是 **AOP 的 `TargetSource` 实现**，它的默认行为与 `JndiObjectFactoryBean` 类似，也是默认情况下在实例化的时候执行查找，然后缓存查找结果。不过同样可以通过 `lookupOnStartup` 和 `cache` 属性来变更它的这种默认行为。
> **所以，基本上 `JndiObjectFactoryBean` 和 `JndiObjectTargetSource` 可以满足相同的查找需求，在使用的时候根据情况选择其中一个就可以了。**

### 28.4 小结（p588）

> [!abstract] 为了能够为之后 Java EE 平台上各种企业级应用服务的介绍做铺垫，我们首先在本章对 JNDI 进行"开刀"：首先一起简单回顾了 JNDI 相关内容，然后详细介绍了 Spring 框架为 JNDI 提供的集成服务。**接下来，我们将进入 JMS 的领地，看一下 Spring 框架都为 JMS 做了哪些。**

> [!question] 第 28 章自测
> 1. JNDI 架构由哪两层组成？分别面向谁？
> 2. JNDI 在 Java EE 平台上最重要的价值是什么？（"隔离层"）
> 3. `JndiTemplate` 的核心 `execute` 方法做了什么？与 `JdbcTemplate` 的套路有何共性？
> 4. 为什么推荐用 `JndiObjectFactoryBean` 而不是在业务对象里直接用 `JndiTemplate`？
> 5. `JndiObjectFactoryBean` 的 `lookupOnStartup=false` 或 `cache=false` 时，**必须**同时指定哪个属性？为什么？

## 第29章 Spring 框架对 JMS 的集成（p589）

> [!tip] 本章内容
> - 说说 JMS 的身世
> - 使用 JMS API 进行应用开发的传统套路
> - Spring 改进后的 JMS 实战格斗术

### 29.1 说说 JMS 的身世（p589）

在 JMS 横空出世之前，存在多种 **MOM**（Message-Oriented Middleware，面向消息中间件）产品。在企业信息系统中使用这些 MOM，通常不得不使用各个 MOM 产品特定的访问 API（可能有 C 语言实现的，也可能有 C++ 或者 Java 语言实现的）。**为了能够让 Java 平台上使用消息机制开发的应用程序有一个统一的访问不同 MOM 产品的方式，JMS 规范（JSR 914）就此诞生了！**

> [!note] JMS 是一套 **API 接口规范**。因为各种 MOM 产品的功能特性可能多种多样，**JMS 规范在规范本身的实现复杂度与功能支持的广度上做了一个权衡**，使得开发复杂的企业级消息应用应保无忧。

**JMS 规范有两个主要版本，即 JMS 1.02 和 JMS 1.1。在 JMS 1.02 规范中定义了如下两种明确的消息域模型（Messaging Domain）：**

| 消息域模型 | 说明 | 类比 |
| --- | --- | --- |
| **点对点模式（Point-to-Point，简称 PTP）** | 消息发送者将消息发送到指定的**消息队列（Queue）**，消息接收者也是从同一消息队列中顺序获取数据，并对获取的消息进行处理 | 类似于多线程环境下的**"生产者-消费者"**场景 |
| **发布订阅模式（Publish/Subscribe，即 Pub/Sub）** | 消息发送者将消息发送到指定的**消息主题（Topic）**，**多个**消息接收者可以从相应主题中获取某个相同消息的**拷贝**并进行处理 | 很接近生活中的**报纸和杂志订阅**场景：不同的杂志社/报社就相当于消息发送者，他们发行的期刊就相当于不同的主题。如果我们订阅了其中某些主题（期刊报刊），那么每个人可以获得同一主题（报纸期刊）的一份副本（消息），然后每个人怎么读这些消息那就因人（消息接收者）而异了 |

> [!note] **JMS 1.02 规范为这两种消息域模型分别定义了两套独立的消息访问 API 接口设计，但 JMS 1.1 之后更倾向于采用较为通用的消息访问 API 接口**，也就是说，**可以使用一套通用的 API 访问现有的两种消息域模型**。
> **如果是新开发的系统，应该尽量使用 JMS 1.1 之后提出的新的通用访问 API**，因为将来可能不赞成使用之前 JMS 1.02 规范中为每种消息域模型单独提供的 API 接口设计。

**一个典型的 JMS 应用通常由以下几个部分组成（p590）**

| 组成部分 | 说明 |
| --- | --- |
| **JMS 类型的客户端程序（JMS Client）** | 使用 Java 语言编写的用于发送或者接收消息的程序 —— 这实际上也正是我们开发人员所要实现的东西 |
| **非 JMS 类型的客户端程序（Non-JMS Client）** | 使用相应消息系统或者产品提供的**本地 API** 而不是 JMS API 来进行消息访问的程序。**在 JMS 规范没有诞生之前，这种类型的客户端应该是比较常见的** |
| **消息（Message）** | 作为消息应用，传递的当然是各种消息。**JMS 规定了 5 种消息类型**：`StreamMessage`、`BytesMessage`、`MapMessage`、`TextMessage`、`ObjectMessage`（另有 `Message` 基类型），可以根据具体应用场景选择处理合适类型的消息 |
| **JMS Provider** | JMS 规范指定了一系列的 API 接口，而加入 JMS 规范的各种 MOM 产品，需要根据规范提供特定于它们自身产品的 JMS API 接口实现，以及各种相关的服务（比如消息的存储转发等）。**这些特定于 MOM 产品的 JMS API 接口实现以及相关功能实现就称之为 JMS Provider**。现有的实现有 **Apache ActiveMQ**（`http://activemq.apache.org/`）、**JBoss Messaging**（`http://www.jboss.org/jbossmessaging/`）以及 **IBM WebSphere MQ** 等 |
| **受管理对象（Administered Object）** | 为了向不同 JMS 类型客户端程序屏蔽各种 JMS Provider 之间的差异性，系统管理员可以将某些特定类型的对象，通过 JMS Provider 提供的管理工具**提前配置到系统中**。这些提前配置到系统然后再交给 JMS 类型客户端使用的对象就叫做受管理对象 |

**受管理对象有如下两种类型：**

- **`ConnectionFactory`** —— 客户端需要通过 `ConnectionFactory` 获取相应的 `Connection`，并创建其他相关对象才能访问消息系统中的消息；
- **`Destination`** —— 即消息发送或者接收的目的地。依消息域模型的不同，`Destination` 可以划分为更加具体的**消息队列（Queue）**和**消息主题（Topic）**两种类型。

> [!abstract] JNDI 的"隔离层"作用，在这里可见一斑
> 通常，受管理对象被绑定到相应的 **JNDI 服务**。这样，客户端只需要通过 JNDI 查找指定的接口类型并使用即可，**根本不需要知道这些受管理对象所对应的具体实现到底是什么类型**。届时替换其他类型的 JMS Provider 只需要重新配置受管理对象并绑定到 JNDI，**而这些不会对客户端造成任何影响**。

> [!note] 使用 JMS 可以帮助我们构建**低耦合且极具灵活性**的应用系统：
> - **从大的方面讲**，我们可以使用 JMS 集成各种遗留系统，或者搭建既有系统与新开发的系统之间的通信桥梁，比如各种金融或者信贷系统 —— 之前可能多使用 MainFrame 架构，而新的应用可能构建于 PC，那么通过 JMS 可以很好地集成这些不同类型的系统并使它们共同工作；
> - **从小的方面讲**，JMS 同样可以用于系统中各个组件之间的交互和通信。不过，**因为引入了分布式概念，在这种场景下使用 JMS 需要确保其必要性**。

> [!tip] 提示（p590）
> 要了解 JMS，最好的做法就是**通读一遍 JMS 规范（JMS Specification）文档**，短短 **140 页**的内容足以让我们了解 JMS 的来龙去脉。当然，这并非理解余下内容的必要条件。不过，**要是需要使用 JMS 开发系统的话，还是建议通读一遍 JMS 规范定义文档**。

### 29.2 使用 JMS API 进行应用开发的传统套路（p590）

无论是 JMS 规范还是有关介绍 JMS 的大部分文章，它们所给出的代码示例大都是使用 **JMS 原始 API** 进行编写的。这当然有助于我们近距离地接触 JMS API，**但实际工作中要是同样按照这一套路走下来的话，或许我们就该反思一下了** —— 因为实例的演示和实际的开发终究会有距离的。对于 JMS 的使用来说，情况也是如此。

**代码清单 29-1：使用原始 API 发送消息的代码示例**

```java
lookupCFViaJNDI();
/* … */
ConnectionFactory connectionFactory = ...;
Destination dest = lookupDestViaJNDI();
Connection con = null;
Session session = null;
try {
    con = connectionFactory.createConnection();
    session = con.createSession(false, Session.AUTO_ACKNOWLEDGE);
    MessageProducer messageProducer = session.createProducer(dest);
    TextMessage message = session.createTextMessage();
    message.setText("Hi");
    messageProducer.send(message);
    messageProducer.close();
    session.close();
} catch (JMSException e) {
    e.printStackTrace(); // 不要这样做
} finally {
    if (con != null) {
        try {
            con.close();
        } catch (JMSException e) {
            e.printStackTrace(); // 不要这样做
        }
    }
}
```

**用自然语言描述，发送消息的 7 个步骤（p592）**

1. 首先，从 **JNDI** 获取 JMS 的受管理对象，即 `ConnectionFactory` 和稍后要用到的一个或者多个 `Destination` 引用；
2. 使用获取的 `ConnectionFactory` 创建发送消息用的 `Connection`；
3. 使用 `Connection` 创建发送消息用的 `Session`；
4. 使用 `Session` 创建发送消息用的 `MessageProducer`；
5. 使用 `Session` 创建将被发送的消息；
6. 调用 `MessageProducer` 发送创建完的消息到指定的 `Destination`；
7. 最后做资源清理，包括关闭 `MessageProducer`、`Session` 以及 `Connection`。

> [!note] 而且**对于接收消息的功能实现来说，整个步骤其实也很相似**。唯一不同的就是，现在要使用 `Session` 创建接收消息的 **`MessageConsumer`**，并调用 `Connection` 的 **`start()`** 方法开始传送消息以便接收并处理它。
> **而像从 JNDI 获取相关受管理对象，创建 Connection，创建 Session 以及最后的资源清理这些步骤，几乎任何情况下都没有太大差别。**

> [!warning] JMS 自身设计上的一个问题：异常处理设定不当（p592）
> JMS 从整体上来说是很成功的，只不过因为**过于接近底层**，从而导致在实际开发过程中使用过于烦琐。除此之外，其自身设计上还有一个问题，那就是**对异常处理的设定不当** —— **JMS 规范虽然设计了一套以 `JMSException` 为首的异常类体系，但它们都归属于 checked exception**。对于消息的发送和接收过程中出现的异常，**我们难道真的能够有效地处理吗？答案显然是否定的** —— 网络出现问题，程序只能无可奈何。**所以，`JMSException` 最初更应该设计为 unchecked exception。** 还好，现在 Spring 对这一问题也给予了适度的关注。

### 29.3 Spring 改进后的 JMS 实战格斗术（p592）

#### 29.3.1 消息发送和同步接收（p592）

> [!abstract] `org.springframework.jms.core.JmsTemplate` 是 Spring 框架为 **JMS 消息发送**以及**同步消息接收**场景提供的核心支持。该类以**模板方法模式**对 JMS API 使用上的传统套路进行了封装，很好地避免了各种相关代码的重复和散落。

**1. `JmsTemplate` 亲密接触（p592）**

> [!note] `JmsTemplate` **唯一必须依赖的就是一个 JMS 的 `ConnectionFactory`** —— 无论通过什么方式满足这一条件（通过 JNDI 获取也好，本地实例引用也好），只要这一条件得以满足，`JmsTemplate` 即可马上进入工作状态：
> ```java
> ConnectionFactory cf = ...;
> JmsTemplate jmsTemplate = new JmsTemplate(cf);
> ```
> **这与 `JdbcTemplate` 需要一个 `DataSource` 是同样的道理。**

**代码清单 29-2：`JmsTemplate` 核心模板方法原型代码示例**

```java
public Object execute(SessionCallback action, boolean startConnection) throws JmsException {
    try {
        // 1. 获取相应的 connection
        // 2. 创建相应的 session
        return action.doInJms(sessionToUse);
    } catch (JMSException e) {
        // 转换并抛出相应异常……
    } finally {
        // 清理相应资源
    }
}
```

> [!note] 该方法通过 **`SessionCallback`** 回调接口为用户提供自定义逻辑介入点，而**资源管理等一系列其他问题则由当前模板方法统一管理**。
> **`startConnection` 参数告知当前模板方法，是否要调用 `Connection` 的 `start()` 方法开始传送消息。** 对于发送消息的操作来说，该操作不是必须的。**如果当前要处理的是消息接收，那 `startConnection` 参数应该给予 `true` 值。**

```java
// 简化版 execute：不启动 Connection，确切地讲，只能用在发送消息的时候
public Object execute(SessionCallback action) throws JmsException {
    return execute(action, false);
}
```

> [!note] `JmsTemplate` 的 `execute()` 方法加上 `SessionCallback` 回调接口可以给予我们最大的操作权限，但它们并不是最快捷的方式 —— **除非我们确实要对消息发送的步骤做更多的定制**。大部分情况下，直接使用 `JmsTemplate` 构建在核心模板方法上的其他模板方法要更划算一些。

**`JmsTemplate` 的模板方法大略上划分为三类**：① 专门用于消息的发送；② 用于消息的同步接收；③ 使用 `QueueBrowser` 检查消息队列的情况。

**（1）`JmsTemplate` 的消息发送模板方法（p593）—— 可进一步划分为三组**

**a) 使用 `ProducerCallback` 的模板方法**

```java
public interface ProducerCallback {
    Object doInJms(Session session, MessageProducer producer) throws JMSException;
}
```

```java
// 使用 SessionCallback：需要自己创建并关闭 MessageProducer（代码清单 29-3）
jmsTemplate.execute(new SessionCallback() {
    public Object doInJms(Session session) throws JMSException {
        ObjectMessage requestMessage = session.createObjectMessage();
        MessageProducer producer = createProducer(session, destination);
        try {
            producer.send(requestMessage);
        } finally {
            JmsUtils.closeMessageProducer(producer);
        }
        return null;
    }
});

// 使用 ProducerCallback：不需要自己管理 MessageProducer 的创建和关闭
jmsTemplate.execute(new ProducerCallback() {
    public Object doInJms(Session session, MessageProducer producer) throws JMSException {
        Message message = session.createObjectMessage();
        producer.send(destination, message);
        return null;
    }
});
```

**b) 使用 `MessageCreator` 的模板方法（p594）**

> [!note] 通常，`JmsTemplate` 中以 **`send(...)`** 命名的模板方法可以接受 `MessageCreator` 作为参数。这里的 `MessageCreator` 将负责发送的消息的创建和相关处理；`send(...)` 方法最终只需要直接发送 `MessageCreator` 创建完的消息即可。

```java
jmsTemplate.send(new MessageCreator() {
    public Message createMessage(Session session) throws JMSException {
        ObjectMessage message = session.createObjectMessage();
        // 或者 message = session.createTextMessage(); 等
        return message;
    }
});
```

> [!note] `send(...)` 方法除了可以接受 `MessageCreator` 作为参数，还可以接受 **`String` 型或者 `Destination` 类型参数**，用于标志消息发送的 `Destination`。**如果没有为 `send(...)` 方法指定消息发送的 Destination 相关信息，消息默认将被发送到为 `JmsTemplate` 指定的默认 `Destination`。**

**c) 使用 `MessageConverter` 的模板方法（p594）**

```java
public interface MessageConverter {
    Message toMessage(Object object, Session session)
        throws JMSException, MessageConversionException;
    Object fromMessage(Message message)
        throws JMSException, MessageConversionException;
}
```

> [!note] `toMessage(...)` 方法负责将相应的对象转换为 JMS 的 `Message` 以便发送，而 `fromMessage(...)` 则负责将 JMS 的 `Message` 转型为应用程序所使用的对象类型。所以，**`convertAndSend(...)` 这类模板方法可以接受任何类型的对象（`String` 类型、`Map` 类型以及 `Object` 类型等）**，`MessageConverter` 将负责把这些对象转换为合适的 `Message` 类型发送。

```java
jmsTemplate.convertAndSend("text message");
// 或者
jmsTemplate.convertAndSend(new AnyBean(...));
```

> [!note] 这显然要比使用 `MessageCreator` 自己创建 JMS 的 `Message` 实例简洁得多。
> **`JmsTemplate` 默认使用的 `MessageConverter` 实现为 `org.springframework.jms.support.converter.SimpleMessageConverter`** —— 它可以满足 **`String` 类型、`byte` 数组、`Map` 以及可序列化对象（`Serializable`）** 与 JMS 对应 `Message` 之间的相互转换。如果我们需要支持更多类型，可以实现自己的 `MessageConverter`，然后通过 **`messageConverter`** 属性设置给 `JmsTemplate` 并启用它。

> [!tip] `convertAndSend(...)` 系列还有一个特性：可以同时指定一个 **`MessagePostProcessor`**，通过它可以在消息发送之前对消息做进一步的后处理（p595）：

```java
Object yourMessage = ...;
jmsTemplate.convertAndSend(yourMessage, new MessagePostProcessor() {
    public Message postProcessMessage(Message message) throws JMSException {
        message.setStringProperty("STOCK-MARKET", "NASDAQ");
        return message;
    }
});
```

> [!note] 我们在消息发送之前为消息设置了相应的 **Property**，以便接收方可以根据该 Property 使用相应的 **Message Selector** 选取／过滤要接收的消息。

**（2）`JmsTemplate` 的同步消息接收模板方法（p595）**

| 派别 | 方法名 | 说明 |
| --- | --- | --- |
| **a) 直接同步接收** | `receive(...)` | 最简单。如果要指定参数的话，`receive(...)` 只接受 `String` 类型或者 `Destination` 类型的参数作为消息接收的 `Destination`。如果不指定任何参数，那么 `receive(...)` 将直接从 `JmsTemplate` 的默认 `Destination` 中接收消息 |
| **b) 可指定 MessageSelector 表达式** | `receiveSelected(...)` | JMS 提供的 **Message Selector** 机能，可以让消息接收方指定接收符合某种条件的消息 |
| **c) 使用 `MessageConverter`** | `receiveAndConvert(...)` | 如果说 `receive()` 和 `receiveSelected(...)` 所返回的都是原始的 JMS `Message` 类型的话，那么 `receiveAndConvert(...)` 返回的则是**由 `Message` 转型后的对象类型** |
| **d) 结合 selector 表达式和 `MessageConverter`** | `receiveSelectedAndConvert(...)` | 既想使用 `MessageConverter`，又想同时使用 Message Selector 机能时选用 |

```java
Message receivedMessage = jmsTemplate.receiveSelected("STOCK-MARKET = 'NASDAQ'");
// 处理接收到的信息……

String textMessage     = (String) jmsTemplate.receiveAndConvert();
Map    mapMessage      = (Map)    jmsTemplate.receiveAndConvert();
Object objectMessage   = jmsTemplate.receiveAndConvert();
```

> [!warning] 超时陷阱（p595）
> **`JmsTemplate` 提供的所有同步消息接收模板方法都没有提供相应参数，用于指定消息接收的超时时间（Timeout）。默认情况下，它们都将无限期地等待，这将阻塞当前调用线程。**
> 在实际使用中，最好是根据场景为消息的接收指定一个合适的超时时间，可以通过 **`JmsTemplate` 的 `receiveTimeout` 属性**设定。

**（3）检查消息队列情况的模板方法（p596）**

> [!note] JMS 规范提供的 **`QueueBrowser`** 允许我们查看某一消息队列的情况。不过，**"只能看不能碰"**。`JmsTemplate` 同样为这种情况下的 API 使用进行了封装，封装后的模板方法可以简单划分为两组：

```java
public interface BrowserCallback {
    Object doInJms(Session session, QueueBrowser browser) throws JMSException;
}
```

| 组 | 方法名 | 说明 |
| --- | --- | --- |
| **a) 不使用 MessageSelector** | `browse(...)` | 可以接受 `BrowserCallback` 作为回调接口。我们可以提供自定义的 `BrowserCallback` 实现，在其中使用模板方法公开给我们的 `QueueBrowser` 进行消息队列的检查。**至于 `QueueBrowser` 如何创建和关闭，那就由 `browse(...)` 模板方法操心就行了** |
| **b) 使用 MessageSelector** | `browseSelected(...)` | 较之 `browse` 那组模板方法多了一个功能，那就是**可以同时指定一个 selector 表达式** |

**`defaultDestination` 与 `DestinationResolver`（p596）**

> [!note] 无论是用于消息发送还是用于同步消息接收的模板方法，它们当中都会有一个**不需要指定 `Destination` 的重载方法**。这得益于 `JmsTemplate` 的 **`defaultDestination`** 属性所指定的默认 `Destination`。
> - 如果系统中有多个消息被发送到同一个 `Destination`，或者从同一个 `Destination` 接收，那么将该 `Destination` 设置为所使用的 `JmsTemplate` 的 `defaultDestination` 将是合适的做法。
> - **甚至，即使我们在发送消息或者接收消息的时候指定了要使用的 `Destination`，但如果指定的 `Destination` 找不到的话，`JmsTemplate` 也会使用 `defaultDestination` 指定的默认 `Destination` 作为"后备力量"。**
> - 所以，通常情况下，通过 `defaultDestination` 为 `JmsTemplate` 设置一个默认的 `Destination` 还是有必要的。

> [!tip] 为 `JmsTemplate` 指定默认的 `Destination` **并不意味着**我们从此以后就只能向这个默认的 `Destination` 发送消息或者从它那里同步接收消息 —— 我们依然可以在调用消息发送或者接收方法的时候指定其他的 `Destination`。这时，指定 `Destination` 的方式可以有两种：**一种是指定直接的 `Destination` 类型实例，另一种是以 `String` 形式给出**。对于后者来说，`JmsTemplate` 需要 **`DestinationResolver`** 的帮忙，把 `String` 类型的 Destination 名称转换为具体的 `Destination` 实例：

```java
public interface DestinationResolver {
    Destination resolveDestinationName(Session session, String destinationName,
                                       boolean pubSubDomain) throws JMSException;
}
```

| `DestinationResolver` 实现类 | 说明 |
| --- | --- |
| **`DynamicDestinationResolver`** | **`JmsTemplate` 默认使用的 `DestinationResolver` 实现**，它将根据 `destinationName` 创建**动态**的 `Destination` 实例 |
| **`JndiDestinationResolver`** | 对于**事先配置到 JNDI 的 `Destination`**，我们需要使用 `JndiDestinationResolver`。这个时候，就可以通过设置 `JmsTemplate` 的（相应属性）以某一 `JndiDestinationResolver` 替换默认的 `DynamicDestinationResolver` |
| **`BeanFactoryDestinationResolver`** | 如果可以将 `Destination` 以 bean 定义的形式添加到 Spring 的 IoC 容器的话，`BeanFactoryDestinationResolver` 将可以保证根据 `destinationName` 去容器中获取**相同 `beanName`** 的 `Destination` 实例 |

> [!note] `DynamicDestinationResolver` 和 `JndiDestinationResolver` 是比较常用的 `DestinationResolver` 实现类，这可以因 JMS Provider 的不同以及应用的场景需求而发生变化。不过，现有的 `DestinationResolver` 实现类已经足够用了。**如果还有什么特殊需求的话，实现 `DestinationResolver` 也不难 —— 只有一个接口方法要实现而已。**

**表 29-1：`JmsTemplate` 部分属性说明（p597）**

| 属性 | 默认值 | 说明 |
| --- | --- | --- |
| **`pubSubNoLocal`** | `false` | 是否禁止传输当前 `Connection` 发布的消息 |
| **`pubSubDomain`** | `false` | 默认值为 `false`，即**使用点对点消息域模型**。`JmsTemplate` 可以根据 `pubSubDomain` 值来决定 `Destination` 的具体类型。当然，**在 JMS 1.1 中，这通常是不必要的** |
| **`explicitQosEnabled`** | `false` | 标志是否需要启用指定的 **`deliveryMode`、`priority` 和 `timeToLive`** 对消息传输行为进行定制。**默认值是忽略这些设定**。如果将 `explicitQosEnabled` 的值设置为 `true`，那么 `deliveryMode`、`priority` 和 `timeToLive` 对应的属性值将被应用到消息传送过程中 |
| （另）**`receiveTimeout`** | — | 同步接收的超时时间。默认无限期等待，会阻塞当前调用线程 |
| （另）**`defaultDestination`** | — | 默认目的地，同时作为指定 Destination 找不到时的"后备力量" |
| （另）**`messageConverter`** | `SimpleMessageConverter` | 负责对象与 `Message` 之间的相互转换 |

> [!note] `JmsTemplate` 看起来可能比较庞大，但实际上，**其实现原理并不复杂**，尤其是，Spring 框架内使用**模板方法模式加上相应回调接口**的 API 封装方式，我们已经再熟悉不过了。

> [!warning] 版本注意（p597）
> **`JmsTemplate` 主要面向的是 JMS 1.1 规范。如果你不得不依然使用 JMS 1.02 规范进行开发，那么，使用 `org.springframework.jms.core.JmsTemplate102` 即可。Spring 为 JMS 提供的各种装备，对应 JMS 1.02 规范的，都较之 JMS 1.1 的相关类名后缀 `102`**，比如，除了 `JmsTemplate102`，还有 `SimpleMessageConverter102` 等。

**2. 同步消息处理场景浅析（p597）**

> [!tip] 场景：用户验证服务
> 外汇交易系统中大量使用 JMS 进行交互，比如系统与银行之间的交互，不过，这涉及银行内部的一些处理细节，通常我们是无法了解的。所以，我们改变以往的策略，转而构建一个**简化版的 JMS 同步消息处理场景**：
> **在这个场景中，服务器端提供通用的用户验证服务；在客户端以 JMS 消息的形式发送验证请求之后，服务器端将接收这些验证请求并进行处理；一旦处理完毕，则将验证结果同样以 JMS 消息的形式发送给请求的客户端；客户端只有接收到通过验证后的反馈结果才能进行其他操作。**

> [!info] 建议复习原书图表：第 597 页 - 图 29-1 验证服务 JMS 同步消息交互原型图
> 核心结论：客户端 ←→ Request Queue / Response Queue ←→ 服务端；**客户端发送消息后同步等待**（阻塞）服务端的验证结果。
> 虽然整个原型图看起来比较简单，**但如果你有心的话，完全可以在这幅图的基础上扩展出更加实用的系统架构图**。这丝毫没有夸张之意 —— 对于我们开发的 Java EE 应用程序来说如是，**对于网络游戏服务器端的架构也同样如此**。

**方案演进（三种设想）**

| 方案 | 做法 | 评价 |
| --- | --- | --- |
| **① 每客户端一对专用队列** | 为验证请求信息预先配置一个专用消息队列 `authRequestQueue`；同时为验证结果信息也同样配置一个专用消息队列 `authResponseQueue`。客户端将验证请求信息发送到 `authRequestQueue` 之后，就可以马上进入同步消息接收状态，从 `authResponseQueue` 中接收返回消息 | 如果这一场景中只有一个或者几个客户端需要验证服务，这样的设想实现是比较合适的，**它在性能与队列管理复杂度之间取得了一个很好的平衡**。但是，**随着连接客户端的增加，我们是否要为每个客户端都维护一对儿 `authRequestQueue` 和 `authResponseQueue` 呢？** 虽然这么做可以保证性能不受损失，**但消息队列的管理复杂度将直线上升，这是不可取的** |
| **② 单一队列 + Message Selector** | 使用单一的 `authRequestQueue` 接收所有客户端发送的验证请求信息，并使用同样单一的一个 `authResponseQueue` 返回验证后的结果信息。**为了保证客户端只接收到自己对应的验证信息，我们需要一个 Message Selector 来帮助客户端过滤掉它不感兴趣的那部分** | 比方案①要更加丰满和成熟。但也不尽然 —— **使用 Message Selector 会引入一定的性能损耗**。不过，当前的方案还是可以使用的 |
| **③ Temporary Destination（临时队列）** | 让每个客户端在发送验证请求消息之前，**首先创建一个临时的消息队列（Temporary Queue），然后将这一创建好的临时消息队列设置为当前要发送消息的 `JMSReplyTo`**。在服务端处理完请求消息之后，就可以根据当前消息的 `JMSReplyTo`，将验证信息返回到客户端指定的临时消息队列中，客户端直接从自己创建的临时消息队列中接收消息即可 | 最终方案 |

**方案②的实现代码（代码清单 29-4，p599）**

```java
final AuthRequest authReq = new AuthRequest();
authReq.setUserId(...);
authReq.setPassword(...);

String messageSelector = SystemMessageProperties.REQUEST_ID + " = '" + requestId + "'";

getJmsTemplate().convertAndSend(getRequestDest(), authReq, new MessagePostProcessor() {
    public Message postProcessMessage(Message message) throws JMSException {
        message.setStringProperty(SystemMessageProperties.REQUEST_ID, requestId);
        return message;
    }
});

Message responseMessage =
    getJmsTemplate().receiveSelected(getResponseDest(), messageSelector);
processMessage(responseMessage);
```

> [!note] `SystemMessageProperties.REQUEST_ID` 只是一个常量，用于标志 Message Selector 使用的 JMS Message 的 Property。
> **要以当前这个方案实现客户端的主要理由是，它基本上反映了 `JmsTemplate` 的绝大多数的技能**，不是吗？

> [!warning] 注意（p600）
> **Temporary Destination 的存活时间通常与创建它的 `Connection` 相挂钩。** 为了保证这一点，我们通常可以使用 **`execute(SessionCallback)`** 模板方法（或者其他方式，只要保证消息的发送和接收与使用的 `Temporary Destination` 处于同一 `Connection` 下即可）。

**代码清单 29-5：Temporary Queue 实现同步消息接收的代码示例（p600-601）**

```java
final AuthRequest authReq = new AuthRequest();
authReq.setUserId(...);
authReq.setPassword(...);

getJmsTemplate().execute(new SessionCallback() {
    public Object doInJms(Session session) throws JMSException {
        ObjectMessage message = session.createObjectMessage();
        message.setObject(authReq);

        TemporaryQueue responseDestination = session.createTemporaryQueue();
        message.setJMSReplyTo(responseDestination);

        MessageProducer producer = session.createProducer(getRequestDest());
        try {
            producer.send(message);
        } finally {
            JmsUtils.closeMessageProducer(producer);
        }

        MessageConsumer consumer = session.createConsumer(responseDestination);
        try {
            Message receivedMessage = consumer.receive(10000L);
            processMessage(receivedMessage);
        } finally {
            JmsUtils.closeMessageConsumer(consumer);
        }
        return null;
    }
}, true);   // ← startConnection = true
```

> [!tip] 评价（p601）
> **使用 Temporary Queue，可以避免事先创建大量的 `Destination`，同时又不用因为从单一消息队列接收消息而必须使用 Message Selector，可谓一举两得，何乐而不为呢？**
> 不过，**世界无绝对** —— 到底要采用哪种方式处理消息发送和同步的消息接收，需要你根据自己应用程序的当前场景来决定。

> [!warning] 注意
> **以上所描述的每一种使用场景都不是普遍适用的，我们需要根据具体的应用场景来权衡利弊，并最终决定哪一种才是最适合当前应用场景的处理方式。**

#### 29.3.2 异步消息接收（p601）

在一个典型的 J2EE 场景中，处理异步消息的标准组件通常就是一个**消息驱动 Bean（Message-Driven Bean，简称 MDB）**。不过，**要使用消息驱动 Bean 来处理异步消息通信的话，我们的应用就不得不依赖于 EJB 容器（EJB Container）**。

> [!abstract] 为了避免进行异步消息处理的应用程序对 EJB 容器的依赖，Spring 提供了 **`MessageListenerContainer`**。借助于 `MessageListenerContainer` 的支持，我们现在可以创建**消息驱动 POJO（Message-Driven POJO，简称 MDP）**来处理异步消息。

> [!warning] 版本注意（p601）
> **Spring 提供的异步消息支持是在 2.0 之后引入的，如果你不得不使用 Spring 1.x 版本，那么只能获得 `JmsTemplate` 同步消息发送和接收的好处。**

**1. 了解 `MessageListenerContainer`（p601）**

> [!note] `MessageListenerContainer` 之所以叫做 `MessageListenerContainer`，是因为**用于处理消息的消息驱动 POJO 必须实现 `MessageListener` 接口，而 `MessageListenerContainer` 本身就负责管理这些实现了 `MessageListener` 的消息驱动 POJO 对象**。
> 这其实就跟消息驱动 Bean 的生存环境一样 —— 所有的消息驱动 Bean 都需要实现 `MessageListener` 接口，而至于从哪里接收消息、接收到的消息最终如何分配给具体的消息驱动 Bean 来处理，那就完全是 EJB 容器的责任了。
> **不负责任地讲，`MessageListenerContainer` 实际上是接管了 EJB 容器在异步消息接收处理领域的部分职责**，好在这种接管行为确实为应用程序带来了**更轻量级的异步消息处理方案**，这也就是为什么消息驱动 POJO 现在是如此地受人欢迎。

**往简单了讲，`MessageListenerContainer` 就有两个职责：**

1. 负责到指定的 `Destination` 接收符合处理条件的消息；
2. 将接收到的消息通过某种策略**转发**给指定类型的 `MessageListener` 实现类来处理。

> [!note] 不过，实际的 `MessageListenerContainer` 需要关注的不只是这两点。既然要将应用程序彻底地从 JMS API 的使用和管理中解放出来，真正的 `MessageListenerContainer` 实现类还需要关注 **`Connection`、`Session` 等一系列对象的生命周期管理、异常的处理，甚至消息处理过程中涉及的本地事务与全局事务相关的种种关注点**。
> **说白了，`MessageListenerContainer` 把"脏活儿累活儿"全部揽到自己的身上，我们只要在自己的 `MessageListener` 实现类中处理已经分给我们的 `Message` 就成了。**

**Spring 框架默认提供了三种 `MessageListenerContainer` 实现类（p602）**

| 实现类 | 实现原理 | 特点 / 注意 |
| --- | --- | --- |
| **（1）`SimpleMessageListenerContainer`** | 三种中最简单的。它采用 JMS 规范提供的**标准异步消息接收方式**来接收消息，即通过 `MessageConsumer.setMessageListener(...)` 设定用于异步消息处理的 `MessageListener`。为了能够扩展处理性能，它可以在初始化的时候**同时指定创建多个 `Session`** 用于消息处理 | **性能扩展方面发挥余地不是很大** —— 它允许指定一个 `TaskExecutor` 用于消息处理的调度；**如果没有明确指定任何 `TaskExecutor` 的话，为其指定的 `MessageListener` 将在 JMS Provider 的当前线程中处理消息，直到处理完成之前，将一直阻塞 JMS Provider 的当前线程** |
| **（2）`DefaultMessageListenerContainer`** | 虽然它用于异步消息处理，但**实现原理却有些"背道而驰"** —— 它在接收指定 `Destination` 的消息的时候，**不像 `SimpleMessageListenerContainer` 那样使用 JMS 规范的标准装备，而是反其道而行之，转而使用同步的接收方法**。这当然有些"大逆不道"的味道，但这样的处理方式却可以给予它更大的发展空间：**借助于相应的 `TaskExecutor`，它可以同时启动多个线程循环调用 JMS 的同步消息接收方法，而接收到的消息的处理则完全在自己的线程内进行，可以说互不干扰，这比依赖于 JMS Provider 的调度策略要灵活得多** | **如果没有什么特殊需求的话，`DefaultMessageListenerContainer` 将是我们使用最多的 `MessageListenerContainer`** |
| **（3）`ServerSessionMessageListenerContainer`** | **JMS 规范中规定的 `ServerSessionPool` SPI 并非强制所有的 JMS Provider 都提供支持，它是可选的。** 所以使用它之前有一点需要确认：**你所使用的 JMS Provider 是否支持 `ServerSessionPool`？如果答案是"否"的话，`DefaultMessageListenerContainer` 才是合适的选择。** 它是 Spring 使用 JMS 规范中"Chapter 8 JMS Application Server Facilities"一章中规定的标准 API 构建的 `MessageListenerContainer` 实现 | — |

**代码清单 29-6：`SimpleMessageListenerContainer` 原理原型代码（p602）**

```java
int concurrentCount = 5;
Destination destination = // 接收消息使用到的 Destination
MessageListener messageListener = // 处理消息用的 MessageListener 实例
// 最好是注入相应的 ConnectionFactory 实例
ConnectionFactory connectionFactory = new ActiveMQConnectionFactory();
Connection connection = connectionFactory.createConnection();
Session[] concurrentSessions = new Session[concurrentCount];
MessageConsumer[] concurrentConsumers = new MessageConsumer[concurrentCount];
for (int i = 0; i < concurrentCount; i++) {
    concurrentSessions[i] = connection.createSession(false, Session.AUTO_ACKNOWLEDGE);
    concurrentConsumers[i] = concurrentSessions[i].createConsumer(destination);
    concurrentConsumers[i].setMessageListener(messageListener);
}
connection.start();
```

**代码清单 29-7：`DefaultMessageListenerContainer` 原理原型代码（p603）**

```java
int concurrentCount = 5;
ConnectionFactory connectionFactory = new ActiveMQConnectionFactory();
final JmsTemplate jmsTemplate = new JmsTemplate(connectionFactory);
Runnable processor = new Runnable() {
    public void run() {
        while (containerAlive) {
            Message message = jmsTemplate.receive(getDestination());
            getMessageListener().onMessage(message);
        }
    }
};
Thread[] threads = new Thread[concurrentCount];
for (Thread thread : threads) {
    thread = new Thread(processor);
    thread.start();
}
```

> [!note] 当然，`DefaultMessageListenerContainer` 不可能如此简单，不过，原理上是相似的，只不过比我们的原型做了更多抽象的工作而已：
> - **`DefaultMessageListenerContainer` 内部的消息接收和分发不是像我们那样每次都创建新的线程，而是将调度的工作转给了相应的 `TaskExecutor`。**
> - 而且，**`DefaultMessageListenerContainer` 内部也不是真的使用了 `JmsTemplate`，我们只是为了简化原型代码才引入 `JmsTemplate`。**
> - `DefaultMessageListenerContainer` 所做的工作要比原型所做的更多，更加严谨。

**将 `MessageListenerContainer` 纳入 IoC 容器（p604）**

> [!note] **所有的 `MessageListenerContainer` 都实现了 `org.springframework.context.Lifecycle` 接口**，所以，只要我们将具体的 `MessageListenerContainer` 实现类添加到 Spring 的 IoC 容器，**IoC 容器将保证相应的 `MessageListenerContainer` 得以运行**：

```xml
<bean id="messageListenerContainer"
      class="org.springframework.jms.listener.DefaultMessageListenerContainer">
    <property name="connectionFactory" ref="connectionFactory"/>
    <property name="destination"      ref="authRequestQueue"/>
    <property name="messageListener"  ref="authReqListener"/>
</bean>
```

> [!tip] Spring 2.5 之后的 `jms` 命名空间简化写法（p604）
> 如果我们感觉以上的内容不够简洁，让人无法容忍，那好消息是，**Spring 2.5 之后，为基于 XSD 的配置引入了 `jms` 专有的命名空间**，同样的配置内容现在可以配置如下（使用之前不要忘了把 `jms` 的命名空间声明添加到配置文件中）：

```xml
<jms:listener-container>
    <jms:listener destination="authRequestQueue" ref="authReqListener"/>
</jms:listener-container>
```

> [!note] **因为 `<listener-container>` 有比较合理的默认值，所以，许多东西我们可以不做明确指定**，比如 `connectionFactory`。`<jms:listener-container>` 实际上定义有许多可以对其行为进行定制的属性，**最明了的文档当然就是 `spring-jms.xsd`**，你可以在 Spring 2.5 发行包的 `dist/resources` 目录下找到它。不过通常不用这么做 —— 如果有一个支持 XSD 的 XML 编辑器，使用 "Code Assist" 功能就直接可以获得相应提示了。

**2. 消息驱动 POJO（p605）**

> [!abstract] 一个 POJO 能够转变为一个消息驱动 POJO，最主要的差别就在于它头上的那顶帽子 —— 当然，我是指 **`MessageListener` 接口**。`MessageListener` 是**消息驱动 POJO 身份的象征**，所以，**消息驱动 POJO 必须实现 `MessageListener` 接口**。
> **好在，这是一个消息驱动 POJO 所需要面对的唯一限制** —— 除此之外，无论你继承什么父类，实现什么其他的接口，那都是你的自由了。

```java
public class YourMDPImpl implements MessageListener {
    public void onMessage(Message msg) {
        try {
            // 处理消息
        } catch (JMSException e) {
            throw JmsUtils.convertJmsAccessException(e);
        }
    }
}
```

```xml
<jms:listener-container>
    <jms:listener destination="..." ref="yourMDP"/>
</jms:listener-container>

<bean id="yourMDP" class="...">
    <!-- 可能的依赖注入对象 -->
</bean>
```

> [!note] 这看起来跟普通的对象定义没有太大差别，不是吗？**如果需要其他依赖的话，为其声明依赖，然后通过 IoC 容器注入即可**。现在只要将这个 `YourMDPImpl` 添加到容器，并与相应的 `MessageListenerContainer` 相关联，它就可以借助于 `MessageListenerContainer` 的支持，进行异步的消息处理了。**整个基于 `MessageListenerContainer` 的消息驱动 POJO 开发，实际上就这么简单。**

**服务端实战：代码清单 29-8 用于处理验证消息的消息驱动 POJO（p605）**

```java
public class AuthRequestListener implements MessageListener {
    private JmsTemplate jmsTemplate;
    private MessageConverter messageConverter = new SimpleMessageConverter();
    private IUserAuthService userAuthService;

    public void onMessage(Message msg) {
        try {
            AuthRequest authRequest = (AuthRequest) getMessageConverter().fromMessage(msg);
            AuthResponse authResponse = getUserAuthService().processAuthRequest(authRequest);
            getJmsTemplate().convertAndSend(msg.getJMSReplyTo(), authResponse);
        } catch (JMSException e) {
            throw JmsUtils.convertJmsAccessException(e);
        }
    }
    // getter 和 setter 方法定义……
}
```

> [!note] `AuthRequestListener` 将通过一个 `IUserAuthService` 对客户端通过 JMS 消息发送的验证请求进行处理，然后将验证结果再次打包成 JMS 消息，发送回请求的客户端。**因为我们在客户端是通过创建 `TemporaryQueue` 来指定消息接收的 `Destination`，所以，`AuthRequestListener` 将取得的 `JMSReplyTo` 对应的值作为最终消息发送的 `Destination`。** 整个过程就像代码所展示的那么简单。

**代码清单 29-9：`AuthRequestListener` 相关配置示例（p606）**

```xml
<jms:listener-container>
    <jms:listener destination="authRequestQueue" ref="authReqListener"
                  selector="JMSReplyTo IS NOT NULL"/>
</jms:listener-container>

<bean id="authReqListener" class="...AuthRequestListener">
    <property name="userAuthService" ref="userAuthService"/>
    <property name="jmsTemplate"     ref="producerTemplate"/>
</bean>

<bean id="userAuthService" class="...UserAuthServiceImpl"/>
```

**第二顶帽子：`SessionAwareMessageListener`（p606）**

```java
public interface SessionAwareMessageListener {
    void onMessage(Message message, Session session) throws javax.jms.JMSException;
}
```

> [!note] `SessionAwareMessageListener` 使得我们可以**在接触要处理的消息的同时，获得对应的 `Session` 的引用**。如果我们要使用接收消息的 `Session` 做更多的工作，`SessionAwareMessageListener` 可是不二之选哦！
> **Spring 提供的所有 `MessageListenerContainer` 都支持 `MessageListener` 和 `SessionAwareMessageListener` 两种类型的消息驱动 POJO。** 所以，使用 `SessionAwareMessageListener`，**除了会使我们绑定到 Spring 框架的 API 上之外，不会有任何其他的后顾之忧**。不过，是否使用它，最终的决定权还是在你的手里。

**第三顶帽子（其实是没有帽子）：`MessageListenerAdapter`（p606）**

> [!question] 好啦，或许你会说，这两顶帽子我看着都不爽，能不能不要？
> **好的，没问题！** 如果我们不想自己的 POJO 实现 `MessageListener` 和 `SessionAwareMessageListener` 两者中任一接口，那么**把要实现这些接口的强制责任推给其他"人"就好了**，而 **Spring 提供的 `MessageListenerAdapter` 实际上就是做这个工作的！**

> [!abstract] 机制
> `MessageListenerAdapter` 同时实现了 `MessageListener` 和 `SessionAwareMessageListener` 两个接口。所以，将它与某个 `MessageListenerContainer` 挂钩之后，`MessageListenerAdapter` 就可以行使异步消息处理的职责。
> **`MessageListenerAdapter` 可以接受一个委派对象**。当 `MessageListenerContainer` 将消息交给 `MessageListenerAdapter` 处理的时候，`MessageListenerAdapter` 实际上是把真正的处理**委派**给了它所持有的那个委派对象。**要想我们的 POJO 不实现任何消息驱动 POJO 的相关接口，只要将它设置为 `MessageListenerAdapter` 所使用的委派对象即可。**

> [!note] **实际上，我们完全可以将刚才的 `AuthRequestListener` 看作是原型版的 `MessageListenerAdapter`**，真正的 `MessageListenerAdapter` 所做的事情与其差不了多少。在 `AuthRequestListener` 中，`userAuthService` 实际上就是我们不想实现任何消息驱动 POJO 的相关接口的 POJO 对象。

**`AuthRequestListener`（原型）与 `MessageListenerAdapter` 的对比（p607）**

| 对比项 | `AuthRequestListener`（原型） | `MessageListenerAdapter` |
| --- | --- | --- |
| 委派对象类型 | 只能委派 `IUserAuthService` 类型的对象 | **允许使用任意类型的委派对象，然后通过反射调用处理方法** |
| 消息与对象的转换 | 使用 `MessageConverter` | 同样使用 `MessageConverter` |
| 返回消息的发送 | 使用 `JmsTemplate` 发送 | 因为有 `onMessage(message, session)` 方法公开的 `Session`，所以**直接通过 `Session` 创建发送消息的相关对象** |
| 返回消息的 Destination | 将请求消息的 `JMSReplyTo` 作为返回消息的 `Destination` | **只有在委派对象处理方法有返回值的情况下才这么做**；如果委派对象的处理方法不返回任何值（`void`），那么**不会发送返回信息** |

> [!note] 通过这样的对比，你是否已经可以实现一个自己的 `MessageListenerAdapter` 了呢？**不过，要真的实现一个自己的 `MessageListenerAdapter` 还是免了吧！Spring 提供的 `MessageListenerAdapter` 已经够用了。**

**代码清单 29-10：`MessageListenerAdapter` 使用示例（p607）**

```xml
<jms:listener-container>
    <jms:listener destination="authRequestQueue" ref="msgListener"
                  selector="JMSReplyTo IS NOT NULL"/>
</jms:listener-container>

<bean id="msgListener"
      class="org.springframework.jms.listener.adapter.MessageListenerAdapter">
    <property name="delegate" ref="userAuthService"/>
    <property name="defaultListenerMethod" value="processAuthRequest"/>
</bean>

<bean id="userAuthService" class="...UserAuthServiceImpl"/>
```

> [!warning] 这里唯一需要注意的就是
> 我们为 `MessageListenerAdapter` 指定了委派对象为 `userAuthService` 的同时，**还指定了其 `defaultListenerMethod` 属性** —— 该属性是告诉 `MessageListenerAdapter` 通过反射应该调用委派对象的哪个方法。**如果不明确指定 `defaultListenerMethod` 值的话，`MessageListenerAdapter` 将使用默认值 `handleMessage` 作为将被调用的委派对象的处理方法名称。**
> 有关 `MessageListenerAdapter` 的更多定制属性，请参考该类的 Javadoc 文档，比如它所使用的 `MessageConverter` 和 `DestinationResolver` 等。

#### 29.3.3 JMS 相关异常处理（p607）

JMS 规范定义了一套完整的异常类层次体系，以 **`javax.jms.JMSException`** 为首，下设多种标准的异常类型，比如 `IllegalStateException`、`InvalidDestinationException`、`InvalidSelectorException` 等。

> [!question] 问题在哪？（p608）
> **从异常层次体系的设定上来说，这没太多可挑剔的，但是，整个的 `JMSException` 异常层次体系是以 checked exception 为基准的。** 这就意味着，**所有 JMS 相关的方法要么在方法内部捕获它们并处理，要么就在每个方法声明中声明这些可能抛出的异常**。可是，**对于应用程序来说，即使是捕获了这些异常，通常情况下也无法有效地处理。将 `JMSException` 的异常体系建立在 unchecked exception 类型基础上要更合理一些。**

> [!abstract] Spring 的解决方案
> **Spring 在原有 `JMSException` 异常层次体系的基础上提出了一套使用 unchecked exception 声明的异常层次体系，以 `JmsException` 为代表（⚠️ 注意 `JmsException` 和 `JMSException` 的区别）**，下面的其他多种异常类型则**直接映射到 JMSException 的异常体系中同名的异常类** —— **二者名称相同，只有 unchecked exception 和 checked exception 之分**。

> [!info] 建议复习原书表格：第 608 页 - 表 29-2 Spring 的 JMS 异常层次体系
> | Spring 提供的异常类型 | 对应 JMS 规范中定义的异常类型 |
> | --- | --- |
> | `org.springframework.jms.JmsException` | `javax.jms.JMSException` |
> | `org.springframework.jms.IllegalStateException` | `javax.jms.IllegalStateException` |
> | `org.springframework.jms.InvalidClientIDException` | `javax.jms.InvalidClientIDException` |
> | `org.springframework.jms.InvalidDestinationException` | `javax.jms.InvalidDestinationException` |
> | `org.springframework.jms.InvalidSelectorException` | `javax.jms.InvalidSelectorException` |
>
> 核心结论：**同名映射，只是 checked → unchecked**。了解更多 `JmsException` 相关异常类型请参考 Spring 的 Javadoc 文档，**这些异常类型全部定义在 `org.springframework.jms` 包下**。

> [!note] **`org.springframework.jms.support.JmsUtils`** 工具类的 **`convertJmsAccessException(JMSException)`** 方法，提供了从 JMS 的标准异常到 Spring 的 JMS 异常的**转译（translate）**支持。
> **如果我们是使用 `JmsTemplate` 或者 `MessageListenerContainer`，那么这样的异常转译已经由它们内部搞定了。只有在不使用它们的情况下，我们才会考虑 `JmsUtils` 的这项辅助能力。**

#### 29.3.4 框架内的事务管理支持（p608）

使用原始的 JMS API 进行消息的事务控制，是在创建 `Session` 的时候决定的：

```java
boolean sessionTransacted = true;
Connection connection = ...;
Session session = connection.createSession(sessionTransacted, Session.AUTO_ACKNOWLEDGE);
```

> [!note] 既然 `JmsTemplate` 已经对消息处理过程中涉及的 API 使用进行了封装，对于消息的事务控制自然也不能例外。实际上，**Spring 专门提供了针对 JMS 的 `PlatformTransactionManager` 实现，即 `JmsTransactionManager`** —— 这表明**整个 JMS 相关的事务控制已经纳入了 Spring 的统一事务控制抽象层**中，`JmsTemplate` 和某些 `MessageListenerContainer` 的部分工作，就是使得自己能够加入到 Spring 统一事务抽象层这一大家族。

**对于 JMS 相关的事务控制，我们可以有多种选择：**

| 场景 | 方案 |
| --- | --- |
| **① 事务只需要局限于消息处理** | 我们可以直接指定 `JmsTemplate` 或者相应 `MessageListenerContainer` 的 **`sessionTransacted`** 属性为 `true`，来使用 **JMS 本地的事务控制** |
| **② 消息处理过程中需要同时考虑消息以及数据访问相关的事务控制** | 做进一步的划分（见下） |
| ↳ ②a **消息的发送／接收与数据访问之间不需要严格的事务界定** | 可以让二者使用**各自的事务管理器**进行事务控制，即前者使用 **`JmsTransactionManager`**，而后者使用 **`DataSourceTransactionManager`** 或者其他相关事务管理器 |
| ↳ ②b **必须保证消息的发送／接收与数据访问处于同一事务中** | 那么我们就得使用 **`JtaTransactionManager`** 来管理全局性事务。**不过，这需要我们使用的 JMS Provider 提供分布式的事务支持** |

```java
// ① 的示例
ConnectionFactory connectionFactory = ...;
JmsTemplate jmsTemplate = new JmsTemplate(connectionFactory);
jmsTemplate.setSessionTransacted(true);
```

> [!warning] 总地来说（p609）
> **在没有确实必要的情况下，应该尽量避免使用 `JtaTransactionManager` 开启全局事务控制。你需要根据具体场景来权衡各方案的复杂度与性能损耗之间的关系。**

### 29.4 小结（p609）

> [!abstract] 消息机制在系统集成以及大型企业级应用中应用很广，可谓"不可或缺"之人才。**JMS 是 Java 平台为统一消息中间件产品的访问方式而提出的规范标准，但规范与应用之间毕竟存在差距。** 本章我们分析了 JMS 规范在应用中存在的一些问题或者说尴尬之处，然后引入 Spring 框架为简化基于 JMS 的应用开发所提供的各项"便利"，涵盖了 Spring 框架为**消息发送和同步消息接收、异步消息接收、JMS 相关异常处理以及 JMS 相关场景下的事务处理**等内容。

> [!question] 第 29 章自测
> 1. JMS 1.02 定义了哪两种消息域模型？JMS 1.1 之后有何变化？5 种消息类型分别是什么？
> 2. 受管理对象有哪两类？为什么通常绑定到 JNDI？
> 3. `JmsTemplate` 的 `execute(SessionCallback, boolean)` 中 boolean 参数含义？默认简化版适用于什么场景？
> 4. 消息发送模板方法有哪三组（回调接口分别是什么）？同步接收模板方法有哪四组？
> 5. 同步接收默认会不会超时？如何设置？
> 6. 三种 `DestinationResolver` 实现各自适用什么场景？
> 7. 三种 `MessageListenerContainer` 的实现原理有何不同？最常用的是哪个？为什么？
> 8. 消息驱动 POJO 有哪三顶"帽子"？`MessageListenerAdapter` 的默认处理方法名是什么？
> 9. Spring 的 `JmsException` 与 JMS 的 `JMSException` 有何区别？由谁负责转译？

## 第30章 使用 Spring 发送 E-mail（p610）

> [!tip] 本章内容
> - 思甜前，先忆苦
> - Spring 的 E-mail 抽象层分析
> - Spring 的 E-mail 支持在实际开发中的应用

### 30.1 思甜前，先忆苦（p610）

E-mail 本身的发展史可以说比互联网都要久远，其应用如此广泛，以至于我们可以在很多场合发现它的身影，这当然也包括我们日常所开发的各种应用程序。**许多应用程序场景中都会用到 E-mail，下面是常见的情况：**

| 场景 | 说明 |
| --- | --- |
| **账户申请确认** | 用户通过浏览器或者移动设备中请了某一系统账户，系统应用程序通常会将用户最终申请结果，**以 E-mail 的方式发送给用户进行确认** |
| **定期报表 / 宣传资料推送** | 对于某些财务相关的系统来说，可能会**定期地**通过 E-mail 向系统中符合特定条件的用户发送指定的财务报表；或者出于宣传的考虑，如果用户订阅了某种服务，会定期通过 E-mail 形式发送宣传资料，等等 |
| **系统监控告警** | 再有的就是系统监控 —— 如果应用程序出现问题，通常情况下，可以通过 E-mail 的形式通知系统管理员 |

> [!note] Java 平台上有许多 E-mail 的解决方案，而**使用范围最广、名声也是最响的，自然非 Sun 的 JavaMail**（`http://java.sun.com/products/javamail/`）**莫属了**。**JavaMail 虽说强大，但 API 的使用比较烦琐** —— 如果不能找到一种合适的方式来管理 JavaMail API 的使用，**即使发送一封简单的 E-mail 也并非易事**。

> [!abstract] Spring 的 E-mail 抽象层
> 鉴于 Java 平台 E-mail 解决方案的多样性，以及 JavaMail 在实际开发中不够友好的表现，**Spring 提出了一套 E-mail 抽象层来简化应用程序中发送 E-mail 相关的开发工作**。
> Spring 的 E-mail 抽象层**主要对 JavaMail 和 COS（`com.oreilly.servlet` 包提供的 E-mail 解决方案）这两种 E-mail 解决方案提供支持**。不过，**COS 只支持简单文本邮件的发送**，而且，**Spring 2.5 之后就取消了对它的支持**。所以，余下的内容我们将主要以 **JavaMail** 为核心展开，虽然会在合适的位置顺带提及 COS 的相关信息。

**代码清单 30-1：通常情况下使用 JavaMail API 进行邮件发送的代码示例（p611）**

```java
String  host          = "your.mail.host";
String  username      = "...";
String  password      = "...";
String  protocal      = "...";
String  mailSubject   = "邮件标题";
String  mailContext   = "邮件内容";
String  mailEncoding  = "UTF-8";
boolean plainTextMail = false;   // 是否发送普通文本文件

Properties props = new Properties();
props.put("mail.smtp.auth", "true");
Transport transport = null;
try {
    Session session = Session.getDefaultInstance(props, null);
    MimeMessage message = new MimeMessage(session);
    message.setRecipients(RecipientType.TO,
        new Address[] { new InternetAddress("toUser@gmail.com") });
    message.setRecipient(RecipientType.CC, new InternetAddress("toUser@gmail.com"));
    message.setFrom(new InternetAddress("fromUser@somne.com"));
    message.setSubject(mailSubject, mailEncoding);
    if (plainTextMail) {
        message.setText(mailContext, mailEncoding);
    } else {
        Multipart multipart = new MimeMultipart();
        BodyPart bodyPart = new MimeBodyPart();
        bodyPart.setText(mailContext);
        multipart.addBodyPart(bodyPart);
        bodyPart = new MimeBodyPart();
        FileDataSource fds = new FileDataSource("attachment.dat"); // 添加附件
        bodyPart.setDataHandler(new DataHandler(fds));
        bodyPart.setFileName(fds.getName());
        multipart.addBodyPart(bodyPart);
        message.setContent(multipart);
    }
    transport = session.getTransport(protocal);
    transport.connect(host, username, password);
    transport.sendMessage(message, message.getAllRecipients());
} catch (Exception e) {
    // 根据情况处理异常
} finally {
    if (transport != null) {
        try {
            transport.close();
        } catch (MessagingException e) {
            e.printStackTrace(); // 不要这样做
        }
    }
}
```

> [!warning] 痛点总结（p612）
> 虽然引入相应的变量声明使得这段代码看起来更长，但是，即使忽略最初的变量声明对这段代码长度的贡献，我们依然可以发现，**直接使用 JavaMail API 发送一封邮件真的不是什么省心的事情**。
> 每次使用 JavaMail API 发送邮件，我们都需要：① 设置 JavaMail 的 `Session` 需要的某些属性 → ② 根据 `Session` 构建相应的 `MimeMessage` 实例 → ③ 在构建完的 `MimeMessage` 实例上设置将要发送的消息的方方面面 → ④ 消息准备完成后，才能通过 `Transport` 连接到邮件服务器，并发送准备好的邮件信息 → ⑤ 最后还不要忘了异常的处理和 `Transport` 的关闭。
> **而实际上，在这整个过程中，每次发送的时候我们都要关心的，可能只是要发送什么样的邮件内容，至于如何连接到邮件服务器之类的琐事，最好让它们离我们远远的，不是吗？**
> 所以，既然我们不想每次发送邮件都写这么一堆代码，自然就得考虑对整个过程进行适度地封装，以避免每次重复编码带给我们的烦恼。

> [!tip] JavaMail 已经推出这么长的时间了，你在使用的过程中应该早就注意到了其使用上的烦琐 —— **也许你早就已经实现了自己对 JavaMail API 的封装，也许直接使用了 Jakarta Commons E-mail**（`http://commons.apache.org/email/`）**对 JavaMail 的封装实现**。这里将介绍另一种选择，那就是 **Spring 框架提供的 E-mail 抽象层，它让 JavaMail 的使用之路不再泥泞难行。**

### 30.2 Spring 的 E-mail 抽象层分析（p612）

> [!abstract] Spring 所提供的 E-mail 抽象层主要体现在两个层次，即 **`MailMessage` 抽象层次**和 **`MailSender` 抽象层次**。

> [!info] 建议复习原书图表：第 612 页 - 图 30-1 Spring 的 E-mail 抽象层设计示意图
> 核心结论：`MailSender`（接口）→ `CosMailSenderImpl` / `JavaMailSender`（接口）→ `JavaMailSenderImpl`；`MailMessage`（接口）→ `SimpleMailMessage` / `MimeMailMessage`。**上层的 `MailSender` 只发送 `SimpleMailMessage`，扩展的 `JavaMailSender` 才能发送 `MimeMailMessage`。**

**1. `MailMessage` 抽象层次（p612）**

`MailMessage` 抽象层次旨在**对要发送的邮件信息进行抽象和建模**。`MailMessage` 作为该层次的统领，定义了一套标准的邮件信息操作方式。

> [!note] 如果使用 JavaMail API 设置接收方地址之类的信息，必须通过 JavaMail API 定义的 `RecipientType` 来指定接收方类型：
> ```java
> message.setRecipient(RecipientType.CC, new InternetAddress("..."));
> ```
> 那么，使用 `MailMessage`，我们**直接调用语义明确的 setter 方法**来进行同样的操作即可：
> ```java
> mailMessage.setTo("...");
> mailMessage.setCc("...");
> mailMessage.setBcc("...");
> ```

> [!abstract] 这种抽象最主要的好处就是
> **可以让我们不需要关心最终底层使用的是什么样的 E-mail 解决方案，完全以一种统一的方式来准备将要发送的邮件信息就可以了。**

`MailMessage` 主要有两个实现类：

| 实现类 | 代表 |
| --- | --- |
| **`SimpleMailMessage`** | 代表**普通的文本邮件**（plain text mail） |
| **`MimeMailMessage`** | 代表能够发送更丰富内容的 **MIME**（Multipurpose Internet Mail Extensions）类型的邮件信息。**`MimeMailMessage` 是构建在 JavaMail 的 `MimeMessage` 上的** —— 除了可以像 `SimpleMailMessage` 那样指定普通的文本作为要发送的邮件内容，**只要是 `MimeMessage` 能够添加到邮件的内容，对于 `MimeMailMessage` 来说都不在话下**。**HTML 形式的邮件信息、添加了附件的邮件信息，都可以由 `MimeMailMessage` 统一构建并最终被发送** |

**2. `MailSender` 抽象层次（p613）**

> [!note] 有了要发送的邮件信息之后，剩下的当然就是找个人来发送它们，而这也正是 `MailSender` 抽象层次所要做的事情。**`MailSender` 抽象接口的主要目的就是屏蔽掉各种 E-mail 解决方案的差异性** —— 不管底层的 E-mail 解决方案如何变换，**我们只要把使用这些 E-mail 解决方案实现的 `MailSender` 实现类注入给依赖 `MailSender` 接口的对象即可，当前对象不需要知道具体的 `MailSender` 实现类是哪一个。**

```java
public interface MailSender {
    void send(SimpleMailMessage simpleMessage) throws MailException;
    void send(SimpleMailMessage[] simpleMessages) throws MailException;
}
```

> [!note] **发送 `SimpleMailMessage` 的方法定义注定了直接的 `MailSender` 实现类只能发送普通的文本邮件**，而 **COS 类库恰好也只支持普通文本邮件**，所以，**`CosMailSenderImpl` 就成为了第一个 `MailSender` 的直接实现类**。

```java
// 1. 准备要发送的邮件信息
SimpleMailMessage message = new SimpleMailMessage();
message.setTo("...");
message.setFrom("...");
message.setSubject("just a plain text mail");
message.setText("anything you like");

// 2. 设置 MailSender 并发送邮件
MailSender mailSender = new CosMailSenderImpl();
setUpMailSender(mailSender);   // mailSender.setHost(...)
mailSender.send(message);
```

> [!warning] `CosMailSenderImpl` 的两点局限（p614）
> 1. 因为 `CosMailSenderImpl` 的功能很简单，所以，**没有办法指定邮件服务器所需要的必要的验证信息**；
> 2. 而且，**使用 `CosMailSenderImpl` 发送的 `SimpleMailMessage` 也不能指定 `replyTo` 和 `sentDate`**。
>
> **大部分情况下，我们不太可能会考虑在生产环境下的应用程序中使用它，这也正是 Spring 2.5 之后就不再提供 `CosMailSenderImpl` 的原因了。**

> [!abstract] 看来，我们只好寻找更好的"继承人"了
> **`JavaMailSender` 扩展自 `MailSender`，在 `MailSender` 发送普通文本文件功能基础上，添加了发送 MIME 邮件的功能。大多数情况下，我们使用 `JavaMailSender` 就行了，因为使用它发送什么形式的邮件都没有问题。** 从刚才的图 30-1 上我们也能发现，`JavaMailSender` 发送的邮件形式指向了 `SimpleMailMessage` 和 `MimeMailMessage` 两种类型。

> [!note] **`JavaMailSender` 唯一的一个实现类 `JavaMailSenderImpl` 使用 JavaMail API 实现**，它完成了对 JavaMail API 的最终封装，**可以说是最初使用 JavaMail API 发送邮件所经历的痛苦的终结者**。至于 `JavaMailSenderImpl` 封装 JavaMail API 使用的方法，我不说你也应该猜出个大概 —— **又是模板方法模式唱主角**。

**代码清单 30-3：`JavaMailSenderImpl` 实现类相关模板方法代码摘录（p614）**

```java
public void doSend(MimeMessage[] mimeMessages) {
    // 预处理
    Transport transport = getTransport(getSession());
    transport.connect(getHost(), getPort(), getUsername(), getPassword());
    try {
        for (int i = 0; i < mimeMessages.length; i++) {
            MimeMessage mimeMessage = mimeMessages[i];
            transport.sendMessage(mimeMessage, mimeMessage.getAllRecipients());
        }
    } finally {
        transport.close();
    }
    // 后处理，比如异常的处理
}
```

> [!note] `JavaMailSender` 提供了两种常用的邮件发送方式：一种是**直接外部创建要发送的 `MailMessage` 实例，然后传给 `JavaMailSender` 发送**；另一种则是**使用 `JavaMailSender` 公开给我们的 `MimeMessagePreparator` 回调接口**。

#### 30.2.1 直接创建邮件消息并发送（p614）

在发送邮件之前，我们先设定好要用于发送邮件的 `JavaMailSender`：

```java
JavaMailSender  mailSender     = new JavaMailSenderImpl();
JavaMailSenderImpl javaMailSender = (JavaMailSenderImpl) mailSender;
javaMailSender.setHost("...");
javaMailSender.setUsername("...");
javaMailSender.setPassword("...");
Properties javaMailProps = new Properties();
javaMailProps.put("mail.smtp.auth", "true");
javaMailSender.setJavaMailProperties(javaMailProps);
// mailSender 现在可以使用
```

> [!note] 当然，所有这些都可以在 Spring 的 IoC 容器中以一个 bean 定义搞定，代码只是出于演示的目的。实际开发中，只需要声明 `JavaMailSenderImpl` 的依赖，然后将类似代码清单 30-4 所示的 bean 定义注入给相应的依赖对象即可。

**代码清单 30-4：`JavaMailSenderImpl` 配置代码示例**

```xml
<bean id="javaMailSender"
      class="org.springframework.mail.javamail.JavaMailSenderImpl">
    <property name="host"     value="..."/>
    <property name="username" value="..."/>
    <property name="password" value="..."/>
    <property name="javaMailProperties">
        <props>
            <prop key="mail.smtp.auth">true</prop>
        </props>
    </property>
</bean>
```

> [!tip] 提示（p615）
> **实例化一个可用的 `JavaMailSenderImpl` 可以有两种方式**：第一种就是像我们这样，直接指定本地的一些配置属性；**另一种方式就是直接指定 JavaMail 的 `Session`。对于那些可以获取绑定到 JNDI 服务的 Session 的应用程序来说，后一种方式就是为其量身定做的。**

> [!warning] 关键约束
> **因为 JavaMail 的 `MimeMessage` 不能独立于 `Session` 而创建，所以只有在有了可用的 `JavaMailSender` 之后，我们才能开始创建要发送的邮件信息**，而这一目的要通过 `JavaMailSender` 的 **`createMimeMessage()`** 方法来达成：

```java
MimeMessage     javaMailMessage = mailSender.createMimeMessage();
MimeMailMessage messageWrapper  = new MimeMailMessage(javaMailMessage);
messageWrapper.setTo("...");
messageWrapper.setFrom("...");
messageWrapper.setSubject("...");
messageWrapper.setText("...");
// 其他设定……
mailSender.send(messageWrapper.getMimeMessage());
```

> [!note] 在准备要发送的邮件信息的时候，当然可以直接使用 JavaMail 的 `MimeMessage`，**但是，那样就不得不自己通过 JavaMail 的 `Multipart` 或者 `BodyPart` 来组装要发送的邮件内容**。所以，我们使用了 Spring 提供的 **`MimeMailMessage`** 对 `createMimeMessage()` 返回的 `MimeMessage` 做简单的**"包装"** —— 现在，直接调用相应的 setter 方法设定邮件内容就可以了。在邮件准备完毕之后，最后当然就是直接调用 `JavaMailSender` 的 `send()` 方法发送。**整个过程就是如此。**

> [!question] 自己调用 `createMimeMessage()` 创建邮件实例当然没有什么大不了。不过，**如果能够将创建邮件实例的工作从我们这里给砍掉的话，那岂不是更省事儿？这就是 `MimeMessagePreparator` 的工作。**

#### 30.2.2 使用 `MimeMessagePreparator` 发送邮件（p615）

`JavaMailSender` 除了提供 `send(MimeMessage[] | MimeMessage)` 形式的邮件发送方法定义之外，还提供了使用 **`MimeMessagePreparator`** 回调接口的邮件发送方法。

> [!abstract] `MimeMessagePreparator` 作为回调接口，**可以获得 `JavaMailSender` 公开给它的 `MimeMessage` 实例**。这样，我们只要在 `MimeMessagePreparator` 内一心一意地准备邮件内容就可以了，**至于这个 `MimeMessage` 是怎么创建的、由谁创建的，就无需去操心了**。

```java
mailSender.send(new MimeMessagePreparator() {
    public void prepare(MimeMessage message) throws Exception {
        MimeMailMessage messageWrapper = new MimeMailMessage(message);
        messageWrapper.setTo("...");
        messageWrapper.setFrom("...");
        messageWrapper.setSubject("...");
        messageWrapper.setText("...");
    }
});
```

> [!warning] `MimeMailMessage` 的封装比较弱（p616）
> 实际上，`MimeMailMessage` 提供的封装支持比较弱。正如我们所看到的那样，**我们只能设定一些基本的信息，但是，要想以同样的 setter 方式来设定如邮件的附件等信息的话，`MimeMailMessage` 就有些力不从心了。**
> 不过，总有后继者 —— **`MimeMessageHelper` 可以帮助我们完成更加丰富的邮件内容设定**。

**代码清单 30-5：`MimeMessageHelper` 使用代码示例（p616）**

```java
mailSender.send(new MimeMessagePreparator() {
    public void prepare(MimeMessage message) throws Exception {
        MimeMessageHelper messageHelper =
            new MimeMessageHelper(message, true, "UTF-8");
        messageHelper.setFrom("...");
        messageHelper.setTo("...");
        messageHelper.setSubject("...");
        StringBuilder builder = new StringBuilder(
            "<html><head><meta http-equiv=\"Content-Type\""
          + " content=\"text/html; charset=utf-8\"></head><body><pre>");
        builder.append(" <img src=\"cid:inlinePic\"/>");
        builder.append("</pre></body></html>");
        messageHelper.setText(builder.toString(), true);      // true = HTML
        messageHelper.addInline("inlinePic", new ClassPathResource("img/picture.gif"));
        messageHelper.addAttachment("tilUnm.pdf", new ClassPathResource("yourFile.pdf"));
    }
});
```

> [!note] 使用 `MimeMessageHelper`，**让我们再也不用去操心 `Multipart` 以及 `BodyPart` 之间的关系，以及如何组合它们**。现在，我们只要根据需要，以统一的 setter 方式添加必要的邮件内容就行了，不亦乐乎？

> [!warning] 重要提示（p616）
> **`JavaMailSender` 结合 `MimeMessagePreparator` 和 `MimeMessageHelper` 的组合，是使用 `JavaMailSender` 发送邮件的最常用方式。** 有关 `MimeMessageHelper` 的更多细节，不妨在开发过程中参阅该类的 Javadoc 文档，其中有详细的功能设定说明。

### 30.3 Spring 的 E-mail 支持在实际开发中的应用（p616）

> [!question] 为什么要用邮件模板？（p616）
> 实际开发中，**我们不可能像实例那样，直接通过字符串的拼接来创建所要发送的邮件的具体内容**。更多时候，我们会使用**系统指定的邮件模板**。当发送给用户的邮件内容需要变更的时候（比如公司迁址，需要变更新的地址或者电话之类细节），**我们不想挨个类地去改代码，而使用邮件模板的话，只要修改一下邮件模板就可以了**。

> [!note] 从现在开始，我将向你展示如何在 Spring 中使用其 E-mail 支持来发送**基于模板的电子邮件**。虽然主要以 **Velocity** 作为使用的模板技术，但使用其他模板技术（比如 FreeMarker）在道理上是相同的，只可能会存在少许具体操作上的差异。

**邮件模板（`magicHouse.vm`，放在 Classpath 根路径下）**

```
来到魔法屋，就得听我的指示，我来选出符合条件的人，你来决定他们的命运！
嗯，轮到你了！${player}
```

> [!note] 以上邮件模板内容可以以 vm 模板文件形式保存，**也可以存入数据库中**，这里先暂且将其存入 `magicHouse.vm` 文件，并将该文件放在 Classpath 的根路径下。

**代码清单 30-6：抽象后的邮件发送接口（p617）**

```java
public interface ITemplateMailAgent {
    /**
     * convenient sending method with only recipient.TO <br/>
     */
    void sendMail(String receiver, String subject, String templateKey,
                  Map<String, Object> context);

    /**
     * central method to send E-mail with template support. <br/>
     * @param receivers Recipients as a Parameter wrapper object.
     * @param templateKey the identity of the template to use.
     * @param context contains data that will be merged into template.
     */
    void sendMail(Recipients receivers, String subject, String templateKey,
                  Map<String, Object> context);
}
```

> [!note] 当然，该抽象接口定义并不完善。如果要实际使用的话，或许要添加更多的方法来提供更为全面的支持；甚至，如果你觉得这种方法签名定义不爽，那就改成自己喜欢的风格。

**代码清单 30-7：基于 Velocity 的 `ITemplateMailAgent` 实现类（p617）**

```java
public class VelocityTemplateMailAgent implements ITemplateMailAgent {
    private final String DEFAULT_SENDER   = "sender@XXX.com.cn";
    private final String DEFAULT_ENCODING = "UTF-8";
    private String mailFrom     = DEFAULT_SENDER;
    private String mailEncoding = DEFAULT_ENCODING;
    private JavaMailSender javaMailSender;
    private VelocityEngine velocityEngine;

    public void sendMail(String receiver, String subject, String templateKey,
                         Map<String, Object> context) {
        Recipients recipients = new Recipients(receiver);
        sendMail(recipients, subject, templateKey, context);
    }

    public void sendMail(final Recipients receivers, final String subject,
                         String templateKey, Map<String, Object> context) {
        validateRecipients(receivers);
        Validate.notEmpty(templateKey);
        StringWriter writer = new StringWriter();
        VelocityEngineUtils.mergeTemplate(velocityEngine, templateKey,
                                          getMailEncoding(), context, writer);
        final String mailText = writer.toString();   // mail content is ready
        getJavaMailSender().send(new MimeMessagePreparator() {
            public void prepare(MimeMessage message) throws Exception {
                MimeMessageHelper helper = new MimeMessageHelper(message, getMailEncoding());
                helper.setFrom(getMailFrom());
                helper.setTo(receivers.getTo());
                if (!CollectionUtils.isEmpty(receivers.getCcList())) {
                    helper.setCc(receivers.getCc());
                }
                if (!CollectionUtils.isEmpty(receivers.getBccList())) {
                    helper.setBcc(receivers.getBcc());
                }
                helper.setSubject(subject);
                helper.setText(mailText);
            }
        });
    }

    private void validateRecipients(Recipients receivers) { /* … */ }
    // 用于依赖注入的 getter 和 setter 方法定义……
}
```

> [!abstract] `VelocityTemplateMailAgent` 的实现逻辑依赖于两个主要组件，**这可以推而广之到使用其他模板技术的 `ITemplateMailAgent` 实现类中**：
> 1. **模板引擎 —— `VelocityEngine`**：我们需要使用具体的模板引擎来合并具体的邮件模板和要发送的数据，合并后的结果自然就成为我们将要最终发送的邮件内容；
> 2. **`JavaMailSender`**：没有 `JavaMailSender` 的支持，我们好像也发送不了邮件吧？（当然，使用其他 E-mail 封装方案则另当别论。）

> [!warning] 注意（p618）
> **`VelocityTemplateMailAgent` 的当前实现只支持基于邮件模板的普通文本邮件的发送。如果要支持 MIME 邮件，那需要做更多的工作**，你不妨自己尝试一下。

**代码清单 30-8：`VelocityTemplateMailAgent` 及其相关实现类使用配置示例（p618）**

```xml
<bean id="cpLoaderVelocityEngine"
      class="org.springframework.ui.velocity.VelocityEngineFactoryBean">
    <property name="configLocation"
              value="classpath:cn/spring21/conf/velocity-config.properties"/>
</bean>

<bean id="javaMailSender"
      class="org.springframework.mail.javamail.JavaMailSenderImpl">
    <property name="host"     value="..."/>
    <property name="username" value="..."/>
    <property name="password" value="..."/>
    <property name="javaMailProperties">
        <props>
            <prop key="mail.smtp.auth">true</prop>
        </props>
    </property>
</bean>

<bean id="templateMailAgent"
      class="org.darrenstudio.books.unveilspring.mail.template.VelocityTemplateMailAgent">
    <property name="javaMailSender"  ref="javaMailSender"/>
    <property name="velocityEngine"  ref="cpLoaderVelocityEngine"/>
</bean>
```

> [!note] `VelocityTemplateMailAgent` 所依赖的 `VelocityEngine` 是我们通过 Spring 提供的 **`VelocityEngineFactoryBean`** 注入给它的。`VelocityEngineFactoryBean` 作为一个 `FactoryBean` 实现，封装了一个 `VelocityEngine` 相关的设定，使我们可以**以简单 bean 的形式**将 `VelocityEngine` 添加到 Spring 的 IoC 容器进行管理（在 Spring MVC 部分，我们也应该接触过该类了）。

`velocity-config.properties` 配置内容：

```properties
resource.loader = classpath
classpath.resource.loader.description = Classpath Resource Loader
classpath.resource.loader.class = \
    org.apache.velocity.runtime.resource.loader.ClasspathResourceLoader
velocimacro.library =
```

> [!note] 我们的 `velocity-config.properties` 配置，使得 `VelocityEngine` 将从 **Classpath** 加载 vm 模板文件。

**发送邮件（p619）**

```java
VelocityTemplateMailAgent mailAgent = ...;   // 通过 IoC 容器注入或者查找相应实例
Map<String, Object> context = new HashMap<String, Object>();
context.put("player", "孙小美");
mailAgent.sendMail("fujohnwang@gmail.com", "邮件标题", "magicHouse.vm", context);
```

> [!info] 建议复习原书图表：第 619 页 - 图 30-2 邮件接收效果演示图
> 核心结论：模板中的 `${player}` 被正确替换为 `孙小美`，**模板 + 数据 → 合并 → 邮件正文** 的链路打通。
> 像收件人、邮件标题，以及合并到邮件模板的数据，通常需要我们根据应用程序的上下文来获得。

> [!note] 有关结合 Velocity 模板和 Spring 发送邮件的内容，最新的 Spring 文档中都有介绍。不过，如果我没有记错的话，**最早提出这种实战思路的是一篇文章 "Sending Velocity-Based E-Mail With Spring"**，如果你感兴趣的话，不妨根据本书后面的参考资料找这篇文章读读。

**进阶：把邮件模板存进数据库（p619-622）**

> [!question] 动机
> 将模板文件放入应用程序的 Classpath 或者直接放到文件系统中，有时候会因为应用程序场景的变化产生些许不便。比如，**多个应用程序都需要访问同一模板内容的话，这些应用程序可能需要将同一份模板分别打包**，或者通过其他途径来访问文件系统中存放的同一份模板文件。所以，出于这些场景的考虑，**我们的模板文件也会被放入某种类型的数据存储服务中，比如数据库或者目录服务器上**。
> 这种情况下，我们就需要在使用 `VelocityTemplateMailAgent` 之前做点儿附加工作，以便让 `VelocityEngine` 可以加载位于特定数据存储服务中的邮件模板。

**切换 `ResourceLoader`：`ClasspathResourceLoader` → `DataSourceResourceLoader`**

**代码清单 30-9：使用 `DataSourceResourceLoader` 的配置示例（p620）**

```properties
resource.loader = ds
ds.resource.loader.public.name = DataSource
ds.resource.loader.description = Velocity DataSource Resource Loader
ds.resource.loader.class = \
    org.apache.velocity.runtime.resource.loader.DataSourceResourceLoader
ds.resource.loader.resource.datasource = java:comp/env/jdbc/Velocity
ds.resource.loader.resource.table = mail_templates
ds.resource.loader.resource.keycolumn = TEMPLATE_KEY
ds.resource.loader.resource.templatecolumn = TEMPLATE_DEFINIATION
ds.resource.loader.resource.timestampcolumn = UPDATE_DATE
ds.resource.loader.cache = false
ds.resource.loader.modificationCheckInterval = 60
```

> [!warning] 问题（p620）
> 从中可以看出，**`DataSourceResourceLoader` 只能使用从 JNDI 获取的 `DataSource` 来加载模板资源**。如果要使用**外部独立的数据源**，那么需要做类似如下的编码工作：

```java
DataSourceResourceLoader ds = new DataSourceResourceLoader();
DataSource dataSource = ...;                 // 可以从其他地方注入
ds.setDataSource(dataSource);
velocityEngine.setProperty("ds.resource-loader.instance", ds);
```

> [!question] 但 `VelocityEngineFactoryBean` 没有合适的 setter
> 如果 Spring 的 `VelocityEngineFactoryBean` 提供了 `setResourceLoader(...)` 的方法的话（**实际上该名称的方法确实提供了，但却是接受 Spring 的 `ResourceLoader` 类型作为方法参数，而不是 Velocity 的 `ResourceLoader` 类型**），我们可以通过一个 `FactoryBean` 来封装以上代码所示的对 `DataSourceResourceLoader` 进行设定的相关逻辑 —— **但不巧，事情没有按照我们所预想的方向发展，我们得另寻他路。**

> [!tip] 突破口（p620）
> **`VelocityEngineFactoryBean` 定义了一个 `postProcessVelocityEngine(VelocityEngine)` 方法。该方法为 `protected`，可以允许子类覆写它**，以对 `VelocityEngineFactoryBean` 所管理的 `VelocityEngine` 实例做进一步的定制。所以，我们可以从这里着手，解决 `DataSourceResourceLoader` 使用外部独立数据源的问题。**既然 `VelocityEngineFactoryBean` 没有提供我们所需要的设置选项，那我们就扩展它。**

**代码清单 30-10：扩展后的 `ExtendedVelocityEngineFactoryBean`（p620-621）**

```java
public class ExtendedVelocityEngineFactoryBean extends VelocityEngineFactoryBean {
    private DataSource dataSource;

    @Override
    protected void postProcessVelocityEngine(VelocityEngine velocityEngine)
            throws IOException, VelocityException {
        super.postProcessVelocityEngine(velocityEngine);
        DataSourceResourceLoader resourceLoader = new DataSourceResourceLoader();
        resourceLoader.setDataSource(dataSource);
        velocityEngine.setProperty("ds.resource.loader.instance", resourceLoader);
    }

    public DataSource getDataSource() { return dataSource; }
    public void setDataSource(DataSource dataSource) { this.dataSource = dataSource; }
}
```

> [!note] 现在，以 `ExtendedVelocityEngineFactoryBean` 替换掉最初的 `VelocityEngineFactoryBean`，并注入给 `VelocityTemplateMailAgent`，我们的 `VelocityTemplateMailAgent` 就可以从数据库来加载邮件模板了。
> **不过好事多磨**，在此之前需要注意余下的两个问题：

**(1) 注释掉配置文件中冲突的内容（代码清单 30-11）**

```properties
ds.resource.loader.public.name = DataSource
ds.resource.loader.description = Velocity DataSource Resource Loader
# ds.resource.loader.class = org.apache.velocity.runtime.resource.loader.DataSourceResourceLoader
# ds.resource.loader.resource.datasource = java:comp/env/jdbc/Velocity
ds.resource.loader.resource.table = mail_templates
ds.resource.loader.resource.keycolumn = TEMPLATE_KEY
ds.resource.loader.resource.templatecolumn = TEMPLATE_DEFINIATION
ds.resource.loader.resource.timestampcolumn = UPDATE_DATE
```

> [!warning] **启用了使用外部数据源的 `DataSourceResourceLoader` 之后，`velocity-config.properties` 中有关内容需要注释掉（或者直接删掉），否则，Velocity 依然会沿用配置文件中的配置内容。**

**(2) 建表并导入模板内容（p621）**

```sql
CREATE TABLE mail_templates (
    TEMPLATE_KEY           varchar(25) NOT NULL,
    TEMPLATE_DEFINIATION   text        NOT NULL,
    UPDATE_DATE            datetime    NOT NULL,
    CREATED_DATE           datetime    NOT NULL,
    PRIMARY KEY (TEMPLATE_KEY)
);
```

> [!note] 至于实际系统中要以什么作为表名、以什么列唯一标志模板、以及以什么列来保存模板内容，**那是你自己的事情了，无非就是更改一下 `velocity-config.properties` 的配置内容而已**。

```sql
insert into mail_templates values('rich4',
  '来到魔法屋，就得听我的指示，我来选出符合条件的人，你来决定他们的命运！\n嗯，轮到你了！${player}',
  now(), now());
```

```java
VelocityTemplateMailAgent mailAgent = ...;   // 通过 IoC 容器注入或者查找相应实例
Map<String, Object> context = new HashMap<String, Object>();
context.put("player", "孙小美");
mailAgent.sendMail("fujohnwang@gmail.com", "邮件标题", "rich4", context);
```

> [!note] 那使用 `VelocityTemplateMailAgent` 进行邮件发送的如上代码，可以获得与从 Classpath 或者文件系统加载邮件模板同样的效果 —— **其实只是模板文件名换成了数据库表中的标志键。**

> [!question] 提示与思考（p622）
> 以上几种场景都是基于 Velocity 进行介绍的。如果你愿意使用其他模板技术，可以在此基础上进行适度的调整，也可以达到同样的目的。
> **实际上，不使用 Velocity 的 `DataSourceResourceLoader`，我们同样可以达到从数据库获取邮件模板的目的，而且还要更加灵活，适用范围也更广 —— 能猜到是什么吗？**（想想 Spring 的数据访问相关内容。）

### 30.4 小结（p622）

> [!abstract] 与 Java EE 平台上许多 API 的境遇类似，**JavaMail API 虽强大，但依然没能摆脱实际应用中的烦琐**。本章我们先忆苦，简单回顾了早些时候 JavaMail API 的实践之路，在此基础上，我们引入 Spring 的 Mail 抽象层相关内容 —— 我们一起了解了 Spring 的 Mail 抽象层的方方面面，同时也对 Spring 的 Mail 抽象层在实际开发用的应用场景进行了简单的探索。

> [!question] 第 30 章自测
> 1. Spring 的 E-mail 抽象层有哪两个层次？各自的接口与实现分别是什么？
> 2. `MailSender` 只能发什么类型的邮件？为什么 `CosMailSenderImpl` 被弃用？
> 3. 为什么必须先有 `JavaMailSender` 才能创建 `MimeMessage`？
> 4. 发送富文本/带附件邮件，最常用的是哪三件套组合？
> 5. 自己实现基于模板的邮件发送，需要依赖哪两个组件？

## 第31章 Spring 中的任务调度和线程池支持（p623）

> [!tip] 本章内容
> - Spring 与 Quartz
> - Spring `TaskExecutor` 的真相

> [!abstract] 部分导言
> 在我们眼中，或许批处理（Batch Processing）是那么的不引人注目，**但不可否认的一点是，几乎所有的企业级应用程序都会或多或少地依赖于相关的批处理程序**。可以说，**批处理在企业级应用程序中占据重要地位**，这或许也正是 Spring 框架的娘家 **Interface21（现在叫 SpringSource）** 要特地发起 **Spring Batch**（`http://static.springframework.org/spring-batch/`）子项目的原因吧！

> [!note] 为了能够有效地管理批处理程序中的各种批处理任务（Batch Job），我们通常会根据当前场景需求，选用某种合适的**任务调度程序（Job Scheduler）**。至于可供我们选择的调度程序，则可能随需求的不同而变化：
> - **操作系统自身提供的简单任务调度功能支持**（比如 Unix/Linux 的 **cron**，或者 Windows 的**"计划任务"**）；
> - **开源的调度程序实现**（比如 OpenSymphony 的 **Quartz**）；
> - **功能更为强劲的商业产品**（比如 BMC 的 **CONTROL-M** 或者 CA 的 **AutoSys**）。
>
> **可以说是不一而足**。虽然商业产品可以提供更多更强劲的功能支持（比如灾难恢复、运行期间任务状态监控等），**但在需求不是很复杂的情况下，使用商业产品显得有些"大材小用"的感觉**。对于一般的任务调度需求，普通的任务调度程序就能满足要求，比如 OpenSymphony 的 Quartz。
> **JDK 1.3 之后引入的 `Timer` 和 OpenSymphony 的 Quartz 是我们即将开幕的这场戏的主角**，尤其是在有 Spring 做它们后盾的情况下。

### 31.1 Spring 与 Quartz（p623）

#### 31.1.1 初识 Quartz（p623）

**Quartz** 是 OpenSymphony（`http://www.opensymphony.com/`）开发的一款**开源的任务调度框架（或者说任务调度引擎）**。相对于 JDK 的 `Timer` 之类的简单任务调度程序来说，Quartz 拥有更为全面的功能支持：

| 能力 | 说明 |
| --- | --- |
| 允许批处理任务状态的**持久化** | 并且提供不同的持久化策略支持 |
| **批处理任务的远程调度** | — |
| 提供**基于 Web 的监控接口** | — |
| **集群支持** | — |
| **插件式的可扩展性** | — |

> [!note] 要想完全理解和使用 Quartz 所有的功能特性，或许需要些许时日。不过，如果想快速上手使用 Quartz 进行任务调度的话，**仅理解 Quartz 相关的几个基本概念**，或许真的使得这一想法变得可行。

**Quartz 拥有明确的角色划分，分别对应处理任务调度过程中的各种相关关注点：**

| 角色 | 说明 |
| --- | --- |
| **`Job`** | 代表将被调度的任务。**一个任务要想让 Quartz 能够调度它，`Job` 的帽子是必须戴上的** |
| **`JobDetail`** | `JobDetail` 的主要职能是**提供 `Job` 执行的上下文信息**。`Job` 所依赖的某些配置信息可以通过 `JobDetail` 提供，**二者通过 `JobDataMap` 进行数据交互** |
| **`Trigger`** | `Trigger` 用于**触发**被调度任务的执行，可以根据不同的触发条件，提供不同的 `Trigger` 实现 |
| **`Scheduler`** | **Quartz 的核心调度程序**，负责管理所有相关的 `Trigger` 和 `JobDetail`，是最终掌管调度任务生杀大权的"人" |

> [!info] 建议复习原书图表：第 624 页 - 图 31-1 Quartz 相关概念/角色关系示意图
> 核心结论：`Scheduler` 管理多个 `Trigger` 与多个 `JobDetail`；**通常情况下，一个 `Trigger` 只能用于一个 `Job`，但多个 `Trigger` 可以用于同一 `Job`** —— 这一特性可以帮助我们实现更加复杂的调度需求。

**代码清单 31-1：`FXNewsJob` 定义代码（p624）**

```java
public class FXNewsJob implements Job {
    private FXNewsProvider fxNewsProvider;

    public void execute(JobExecutionContext jobExecCtx) throws JobExecutionException {
        getFxNewsProvider().getAndPersistNews();
    }

    public FXNewsProvider getFxNewsProvider() { return fxNewsProvider; }
    public void setFxNewsProvider(FXNewsProvider fxNewsProvider) {
        this.fxNewsProvider = fxNewsProvider;
    }
}
```

> [!note] 还记得我们最初的 `FXNewsProvider` 吗？现在该是让它真正上场的时间了！现在，我们构建 `FXNewsJob`，以便 Quartz 可以定时调度它去抓取相应的外汇新闻信息。

**有了要调度的任务，接下来需要考虑的问题就是，应该在什么样的时机下调用它 —— 而这也正是 `Trigger` 存在的意义。**

> [!note] Quartz 中最经常使用也是主要的两种 `Trigger` 实现类：

| Trigger | 说明 | 示例 |
| --- | --- | --- |
| **`SimpleTrigger`** | 可以指定**简单的基于时间间隔**的调度规则 | `new SimpleTrigger("triggerName", Scheduler.DEFAULT_GROUP, new Date(), null, SimpleTrigger.REPEAT_INDEFINITELY, 60000)` |
| **`CronTrigger`** | 可以类似于 Unix/Linux 操作系统中 **Cron** 程序所使用的表达式来指定调度规则 | `new CronTrigger("cronTriggerName", Scheduler.DEFAULT_GROUP, "0 0/1 * * * ?")` |

> [!note] 以上两个 Trigger 定义**完成同样的功能** —— 将使得对应的调度任务**每隔一分钟被调度一次**。
> **Quartz 中的每一个 Trigger 都归属于相应的组，在它们各自的组中需要有唯一的名称。** 在我们的定义中，我们让 `simpleTrigger` 和 `cronTrigger` 同样归属于 `Scheduler` 的默认组。
> **通常情况下，仅使用 `CronTrigger` 即可满足所有的调度需求** —— 尤其是 `CronTrigger`，**要发挥它的最大能量，足够熟悉 cron 表达式是必须的**。

**在 `Job` 和 `Trigger` 都具备之后，我们就该通过 `Scheduler` 将它们关联起来并进行最终的任务调度（p625）**

```java
Scheduler scheduler = new StdSchedulerFactory().getScheduler();
scheduler.start();

JobDetail jobDetail = new JobDetail("jobName", Scheduler.DEFAULT_GROUP, FXNewsJob.class);
Trigger cronTrigger = new CronTrigger("cronTriggerName", Scheduler.DEFAULT_GROUP, "0 0/1 * * * ?");
scheduler.scheduleJob(jobDetail, cronTrigger);
```

> [!note] **`Scheduler` 是从相应的 `Factory` 中获取的。在使用获取到的 `Scheduler` 进行任务调度之前，需要 `start()` 该 `Scheduler`。**
> **我们可以发现，相应的 `Job` 不是由我们直接实例化，而是通过 `JobDetail` 以 `Class` 类型提供的** —— 也就是说，**`Scheduler` 将通过反射来实例化并执行相应的调度任务**。在 `start()` 之后再调用 `Scheduler` 的 `scheduleJob(...)` 方法，我们的 `FXNewsJob` 就算被提交执行了。整个过程看起来好像并不像想象的那么难，不是吗？

> [!question] ⚠️ 灵魂拷问（p625-626）
> 原理上来说，使用 Quartz 进行任务调度的基本过程就是这个样子。**不过，你觉得我们的 `FXNewsJob` 可以被正确地调度吗？**
> **实际上，我根本就没有去运行这段调度程序，因为我知道它注定执行不了 —— 它所依赖的所有相关对象都没有实例化，它又怎么会成功运行呢？**（`FXNewsJob.fxNewsProvider` 是 `null`）
> **为了让被调度的任务能够享受依赖注入等一系列服务，也为了让 Quartz 的使用更加便捷和可配置，Spring 对 Quartz 的集成需求自然也就该浮出水面了。**

> [!tip] 有关 Quartz 框架的更多信息可以参考 OpenSymphony 官方网站提供的详细文档。另外，**《Quartz Job Scheduling Framework》** 一书对 Quartz 框架给予了全面的介绍，阅读此书是了解 Quartz 的最佳途径。

#### 31.1.2 融入 Spring 大家庭的 Quartz（p626）

> [!abstract] Spring 对 Quartz 的集成主要体现在**使用的便利性**上，比如：为各种 Quartz 相关的概念实体（`Job`、`JobDetail` 等）**提供合理的默认值**，或者提供**更加接近普通 bean 风格的配置形式**等。**当然，最主要的，纳入 Spring 框架管理的 Quartz，将很自然地获得依赖注入和 AOP 等相关服务。**

> [!tip] 关键抓手（p626）
> **在对 Quartz（甚至 `Timer`）的集成过程中，Spring 基本上是清一色地采用了 `FactoryBean` 这一"制式装备"。只要抓住这一特点，整个 Spring 对 Quartz 的集成就变得容易理解多了。**

**1. Job 的实现策略（p626）**

在 Quartz 中，每一 `Job` 所需要的执行上下文（Execution Context）信息是由其对应的 `JobDetail` 提供的，**二者通过 `JobDataMap` 进行数据通信**：

```java
JobDetail jobDetail = new JobDetail("jobName", Scheduler.DEFAULT_GROUP, HelloWorldJob.class);
jobDetail.getJobDataMap().put("message", "helloWorld");
jobDetail.getJobDataMap().put("counter", 10);
```

```java
public class HelloWorldJob implements Job {
    public void execute(JobExecutionContext ctx) throws JobExecutionException {
        JobDataMap jobDataMap = ctx.getJobDetail().getJobDataMap();
        String message = jobDataMap.getString("message");
        int counter    = jobDataMap.getInt("counter");
        // …
    }
}
```

> [!note] **为了改善具体 `Job` 实现类获取上下文信息的"生态环境"，Spring 提供了 `org.springframework.scheduling.quartz.QuartzJobBean`。** 在实现 `Job` 的时候，**通过继承 `QuartzJobBean`，而不是直接实现 `Job` 接口**，可以让我们在 Job 实现类中，**直接以 bean 属性的形式访问当前 Job 执行的上下文信息**。

**代码清单 31-2：`QuartzJobBean` 实现代码示例（p626）**

```java
public class HelloWorldJobExtendingQuartzJobBean extends QuartzJobBean {
    private String message;
    private int    counter;

    @Override
    protected void executeInternal(JobExecutionContext arg0) throws JobExecutionException {
        // getMessage() 并使用
        // getCounter() 并使用
    }

    public String getMessage() { return message; }
    public void setMessage(String message) { this.message = message; }
    public int getCounter() { return counter; }
    public void setCounter(int counter) { this.counter = counter; }
}
```

> [!note] `QuartzJobBean` 所做的工作，将**保证上下文信息在 `executeInternal(JobExecutionContext)` 方法执行之前被逐一注入到相应的 bean 属性中**。

> [!warning] 但作者并不推荐 `QuartzJobBean`（p627）
> 如果只从 Job 执行上下文信息的获取这一点来看，`QuartzJobBean` 算是一种进步。**但实际上，`QuartzJobBean` 本身的极具侵入性，却使得它基本上丧失存在的价值** —— 如果某一 Job 实现确实需要在执行之前做一些后处理的话（比如刚才的获取执行上下文信息），**那么完全可以提供相应的后处理机制来实现，而没有必要非得强制人家去继承某一父类，不是吗？**
> 不过，这或许是 Quartz 历史遗留问题导致的。**在 1.5 或者更高版本之后，Quartz 提供了一种 `JobFactory` 机制，允许对要执行的 Job 进行定制** —— 这样，相应的 Job 实现就不需要受到任何父类继承的限制了。
> **Spring 提供的 `org.springframework.scheduling.quartz.SpringBeanJobFactory` 就是能够完成 `QuartzJobBean` 同样使命的 `JobFactory` 实现。所以，如果你能够使用 Quartz 1.5 或者更高版本，那么把 `QuartzJobBean` 完全放到脑后吧！**

**2. JobDetail 的更多选择（p627）**

按照 Quartz 的惯例，一个典型的 Job 实现类，最终需要一个对应的 `JobDetail` 来帮助提供执行的上下文信息。现在，我们可以通过 **`org.springframework.scheduling.quartz.JobDetailBean`** 来创建和配置相应 Job 所对应的 `JobDetail` 实例：

**代码清单 31-3：`JobDetailBean` 配置代码示例（p627）**

```xml
<bean id="fxNewsJobDetail"
      class="org.springframework.scheduling.quartz.JobDetailBean">
    <property name="jobClass"
              value="HelloWorldJob | HelloWorldJobExtendingQuartzJobBean"/>
    <property name="jobDataAsMap">
        <map>
            <entry key="message"><value>HelloWorld</value></entry>
            <entry key="counter"><value>10</value></entry>
        </map>
    </property>
</bean>
```

> [!note] 可以看到，**原先通过编码指定的 Job 类型和添加到 JobDataMap 的执行上下文信息，现在全部可以通过配置的方式完成设置**。而且，**原先编码实例化 `JobDetail` 的时候必须指定 `JobDetail` 所在的组和组内的唯一标志名称，现在即使我们不明确指定，`JobDetailBean` 也会提供合理的默认值**（**以 bean 定义的名称作为 `JobDetail` 的名称，使用 `DEFAULT` 组作为 `jobDetail` 的组**）。

> [!tip] `MethodInvokingJobDetailFactoryBean` 或许更加讨人喜爱（p627-628）
> **对于将被调度的业务逻辑来说，合理情况下，应该以独立的形式而存在，不应该因为某些业务逻辑可能会被调度执行，就将它们直接编码到 Job 实现类中**（或者 `Timer` 的 `TimerTask` 中）。这样，当需要对它们进行调度的时候，只需要根据当前情况提供相应的 Job 实现类，让 Job 实现类在调度方法中调用相应业务对象即可 —— **我们的 `FXNewsProvider` 和 `FXNewsJob` 之间的关系，实际上就是如此**。
> **不过，要是调度程序执行的业务逻辑涉及多个独立的业务对象，我们可能就得为每个业务对象都提供一个薄薄的实现类了，而实际上，这些 Job 实现类中可能也只是调用业务对象方法的一行代码而已。`MethodInvokingJobDetailFactoryBean` 的出现可以让我们避免这种尴尬。**

```xml
<bean id="jobDetail"
      class="org.springframework.scheduling.quartz.MethodInvokingJobDetailFactoryBean">
    <property name="targetObject" ref="fxNewsProvider"/>
    <!-- … -->
</bean>
```

> [!note] 实际上，对于 `FXNewsProvider` 的执行调度来说，我们也确实没有提供单独的 `FXNewsJob` 实现，而是**直接让 `MethodInvokingJobDetailFactoryBean` 帮我们在执行的时候直接调用 `FXNewsProvider` 的相应方法**。

```xml
<bean id="jobDetail"
      class="org.springframework.scheduling.quartz.MethodInvokingJobDetailFactoryBean">
    <property name="targetObject" ref="fxNewsProvider"/>
    <property name="targetMethod" value="getAndPersistNews"/>
</bean>
```

> [!note] 使用 `MethodInvokingJobDetailFactoryBean`，**我们只需要指定调度执行的时候应该调用哪个对象实例的哪个方法就可以了**，`MethodInvokingJobDetailFactoryBean` 将根据这些信息，**通过反射完成指定业务方法的调用**。

> [!question] 至于 `MethodInvokingJobDetailFactoryBean` 作为 `JobDetail` 为什么能够接受**非 Job 类型**的对象作为 Job（`FXNewsProvider` 之类的对象并不需要实现 `Job` 之类的接口），原理上实际也很简单：
> **`MethodInvokingJobDetailFactoryBean` 会在内部构建相应的 Job 实现类**（`MethodInvokingJobDetailFactoryBean.MethodInvokingJob` 或者 `MethodInvokingJobDetailFactoryBean.StatefulMethodInvokingJob`），这些 Job 实现类会在合适的时机调用指定给 `MethodInvokingJobDetailFactoryBean` 的业务对象上的业务方法。**所以，你看，`MethodInvokingJobDetailFactoryBean` 实际上并没有"推卸"它作为 JobDetail 必须管理 Job 类型调度任务的责任。**

> [!warning] ⚠️ 局限（p628）
> **`MethodInvokingJobDetailFactoryBean` 虽然给我们提供了很大的便利，但是，通过它所返回的 `JobDetail` 信息是【不可序列化】的**，从而也就**无法保存或者说持久化**。所以，**对于状态紧要的调度任务来说，还是应该给出具体的 Job 实现类，并结合 `JobDetailBean` 进行管理。**

> [!note] 有关 `JobDetailBean` 和 `MethodInvokingJobDetailFactoryBean` 的更多配置项，在实际开发过程中请直接参考相应类的 Javadoc 文档。

**3. Trigger 的可配置化（p628）**

> [!note] Quartz 的两种 Trigger 实现 `SimpleTrigger` 和 `CronTrigger`，实际上已经可以作为普通的 JavaBean 添加到 Spring 的 IoC 容器进行管理。但是，**在实例化的时候，它们都需要指定相应的管理组和组内唯一标志名称**。考虑到这一点，**Spring 分别为它们提供了对应的 `SimpleTriggerBean` 和 `CronTriggerBean` 封装类**。
> `SimpleTriggerBean` 和 `CronTriggerBean` **可以提供合理的默认值**，比如**以 bean 定义名称直接作为 Trigger 名称，以 `DEFAULT` 组作为 trigger 默认的组**等，从而免去每次都要指定所在组和组内标志名称的琐事。**当然，`SimpleTriggerBean` 和 `CronTriggerBean` 也同样是采用 `FactoryBean` 机制实现的。**
> 基本上，原先 `SimpleTrigger` 和 `CronTrigger` 所拥有的属性，在配置 `SimpleTriggerBean` 和 `CronTriggerBean` 的时候都可以使用。

**代码清单 31-4：`SimpleTriggerBean` 和 `CronTriggerBean` 配置代码示例（p629）**

```xml
<bean id="simpleTrigger"
      class="org.springframework.scheduling.quartz.SimpleTriggerBean">
    <property name="jobDetail"      ref="jobDetail"/>
    <property name="repeatInterval" value="3000"/>
</bean>

<bean id="cronTrigger"
      class="org.springframework.scheduling.quartz.CronTriggerBean">
    <property name="jobDetail"      ref="jobDetail"/>
    <property name="cronExpression" value="0 0/1 * * * ?"/>
</bean>
```

> [!tip] 为什么要给 Trigger 指定 `jobDetail`？
> **对于二者来说，共同的配置项就是 `jobDetail`。** 在最初介绍 Quartz 的时候我们提过，**每个 Trigger 都只对应一个 Job**（或者说 `JobDetail`，因为 Job 和 JobDetail 通常是一对一的）。所以，**为了让 Quartz 的 `Scheduler` 在调度的时候可以直接以 `scheduler.scheduleJob(trigger);` 的形式，而不是最初的 `scheduler.scheduleJob(jobDetail, cronTrigger);` 形式进行调度**，我们通常需要在配置 Trigger 的时候将与之关联的 `JobDetail` 指定给它。

**棘手调度需求的两个解决方向（p629）**

> [!note] 在实际开发过程中，通常会遇到比较棘手的调度需求。对于这种情况，**使用单一的 Trigger 往往达不到效果，即使是采用表达能力较强的 `CronTrigger` 也是如此**。这时，我们不妨从以下两种方向进行考虑。

| 方向 | 做法 |
| --- | --- |
| **① 组合多个 Trigger（取并集）** | **虽然一个 Trigger 同时只能对应一个 Job，但是多个 Trigger 所对应的 Job 却可以是同一个**。所以，我们可以通过组合多个 Trigger 的形式来指定同一 Job 的调度规则 —— 一个 Trigger 完成总调度规则的一个规则子集，**最终所有 Trigger 的规则自己取并集就是最终我们所需要的调度规则** |
| **② Trigger + Calendar（取差集）** | 多个 Trigger 规则的附加或许更多的是为了**补足单一 Trigger 调度规则覆盖范围不够**的问题。**如果单一 Trigger 的规则覆盖范围足够大，只是覆盖范围内有小部分调度规则需要剔除，我们可以结合 Trigger 与 Quartz 提供的 Calendar 来达成最终所需要的调度规则** —— **Trigger 负责提供覆盖范围足够广的调度规则，而 Calendar 负责排除这一规则范围内不需要的部分** |

> [!info] 建议复习原书图表：第 629 页 - 图 31-2 多个 Trigger 规则取并集 ／ 第 630 页 - 图 31-3 Trigger 覆盖范围 − Calendar 排除部分 = 最终调度规则
> 核心结论：**并集靠多 Trigger，差集靠 Calendar**。有关 Calendar 和 `HolidayCalendar` 的信息，可以参考 Quartz 相关文档。

**4. Scheduler 的新家（p630）**

> [!note] `Scheduler` 本来就是从相应的 `Factory` 中来的（`Scheduler scheduler = new StdSchedulerFactory().getScheduler();`），所以，**使用 `FactoryBean` 对其进行封装看起来也是很自然的事**。
> Spring 提供了 **`org.springframework.scheduling.quartz.SchedulerFactoryBean`** 对 Quartz `Scheduler` 进行管理 —— 通过它，我们可以为所管理的 `Scheduler` 实例注册相应的 **Trigger、Calendar** 等系列"装备"。当然，大部分时候，或许只是注册必要的 Trigger：

```xml
<bean id="scheduler"
      class="org.springframework.scheduling.quartz.SchedulerFactoryBean">
    <property name="triggers">
        <list>
            <ref bean="newsTrigger"/>
            <ref bean="simpleTrigger"/>
        </list>
    </property>
</bean>
```

> [!abstract] 生命周期自动托管（p630）
> **`SchedulerFactoryBean` 所管理的 `Scheduler` 将随 `ApplicationContext` 的实例化自动启动，随 `ApplicationContext` 的关闭自动关闭。** 所以，在将调度过程中所需要的所有对象实例添加到 IoC 容器之后，**只要实例化 `SchedulerFactoryBean` 所在的 `ApplicationContext`，`Scheduler` 即开始执行正式的任务调度**：

```java
public static void main(String[] args) {
    ApplicationContext ctx =
        new ClassPathXmlApplicationContext(".../container-config-location.xml");
    ((AbstractApplicationContext) ctx).registerShutdownHook();
}
```

> [!note] 大部分情况下，我们都会在 IoC 容器启动之前将所有任务调度相关的对象配备完毕，所以，容器启动之后，并不需要获取 `SchedulerFactoryBean` 所管理的 `Scheduler` 实例。**不过，如果在运行期间依然需要动态注册某些调度任务的话**，可以从 `ApplicationContext` 中获取 `SchedulerFactoryBean` 对应的对象实例，并**强制转型为 `Scheduler` 类型**：

```java
ApplicationContext ctx =
    new ClassPathXmlApplicationContext(".../container-config-location.xml");
((AbstractApplicationContext) ctx).registerShutdownHook();

Scheduler scheduler = (Scheduler) ctx.getBean("scheduler");
scheduler.addJob(newJobDetail, true);
// 如果必要，使用 scheduler 进一步操作……
```

> [!tip] 至于为什么将 `SchedulerFactoryBean` 强制转型为 `Scheduler`，我想就不必解释了 —— 如果你不清楚，那么回头看一下 `FactoryBean` 的特性（取到的是它 `getObject()` 的产品，而非它本身）。

**代码清单 31-5：`FXNewsProvider` 相关任务调度类配置代码示例（p631）**

```xml
<!-- 其他可能依赖的 bean 定义 -->
<bean id="fxNewsProvider"
      class="org.darrenstudio.books.unveilspring.news.FXNewsProvider"
      p:newsListener-ref="newsListener" p:newsPersister-ref="newsPersister"/>

<bean id="jobDetail"
      class="org.springframework.scheduling.quartz.MethodInvokingJobDetailFactoryBean">
    <property name="targetObject" ref="fxNewsProvider"/>
    <property name="targetMethod" value="getAndPersistNews"/>
</bean>

<bean id="newsTrigger"
      class="org.springframework.scheduling.quartz.CronTriggerBean">
    <property name="jobDetail"      ref="jobDetail"/>
    <property name="cronExpression" value="0 0/1 * * * ?"/>
</bean>

<bean id="scheduler"
      class="org.springframework.scheduling.quartz.SchedulerFactoryBean">
    <property name="triggers">
        <list>
            <ref bean="newsTrigger"/>
        </list>
    </property>
</bean>
```

> [!note] 这或许可以帮助你回顾一下从"原生态的 Quartz"走到"Spring 中的 Quartz"这整个旅程。实际上，**如果要添加新的调度任务的话，基本上也就是在重复以上这一配置过程**，只不过每一调度任务特定的细节还是需要我们时刻关注的。

### 31.2 Spring 对 JDK Timer 的集成（p631）

#### 31.2.1 JDK Timer 小记（p631）

> [!abstract] `Timer` 是随 **JDK 1.3** 的发布而引入的任务调度"标准装备"，但**无论是在设计与实现上，还是在整体的功能支持上，`Timer` 都无法与 Quartz 相媲美**：
> - **`Timer` 没有明确的 Trigger 的概念** —— 一般意义上来讲，**`Timer` 自身肩负着 `Scheduler` 和 `Trigger` 的双重使命**；
> - 而且，**不像 Quartz 可以通过 cron 表达式指定复杂的调度规则，`Timer` 基本上只提供 `SimpleTrigger` 类似的调度行为支持**。
>
> 所以，**大部分时候，我们会优先考虑使用 Quartz 作为任务调度框架**。不过，**世事无绝对** —— 如果当前的任务调度需求十分简单，而且在使用第三方类库有限制的情况下，**`Timer` 也不失为一种经济实惠的选择**。

**代码清单 31-6：`FXNewsTimerTask` 实现代码示例（p632）**

```java
public class FXNewsTimerTask extends TimerTask {
    private FXNewsProvider fxNewsProvider;

    @Override
    public void run() {
        getFxNewsProvider().getAndPersistNews();
    }

    public FXNewsProvider getFxNewsProvider() { return fxNewsProvider; }
    public void setFxNewsProvider(FXNewsProvider fxNewsProvider) {
        this.fxNewsProvider = fxNewsProvider;
    }
}
```

```java
FXNewsTimerTask task = new FXNewsTimerTask();
Timer timer = new Timer("schedulerMain[optional]");
timer.schedule(task, 0, 60000);
```

> [!note] 因为**所有经由 `Timer` 进行调度的任务都需要继承 `TimerTask`**，所以，我们首先需要提供 `FXNewsProvider` 对应的 `TimerTask` 实现。
> **现在，我们应该可以感受到将业务逻辑尽可能剥离到独立业务对象的好处** —— 如果当初直接将要调度的业务逻辑写入 Job 实现类，那么现在或许又得重蹈覆辙，在 `TimerTask` 实现类中重新复制一遍了。

> [!warning] 喔！看起来这要比使用 Quartz 简单多了。**不过，就跟使用编程方式演示 Quartz 的使用一样，这里的代码也只是原则上按照规则办事，而实际上，在 `FXNewsTimerTask` 没有获得相应的依赖注入之前，整段代码是无法正常运行的。** 所以，如你所愿，我们马上进入 Spring 对 Timer 的集成内容。

#### 31.2.2 Spring 集成后的 JDK Timer（p632）

**1. 逃离 `TimerTask` 的魔咒（p632）**

> [!note] 原则上讲，任何将由 `Timer` 进行调度的任务都需要继承自 `TimerTask`。说把相应的业务对象压得喘不过气来显然有点儿夸张了，**但在这个处处讲求"非强制，少侵入"的时代，这一强制要求显然也不是很受人欢迎**。不过，好在我们可以将这项硬性规定的实现转给其他人代为"打理" —— 这样，原本就是自由身的业务对象可以继续无拘无束，而**这个代替业务对象行使 `TimerTask` 职责的人，则可以是 Spring 提供的 `MethodInvokingTimerTaskFactoryBean`**。

> [!tip] 实际上，将为 Quartz 提供的 `MethodInvokingJobDetailFactoryBean` 与 `MethodInvokingTimerTaskFactoryBean` 做对比，也就不难理解 `MethodInvokingTimerTaskFactoryBean` 的存在目的了。**在我们为某一业务对象披上 `MethodInvokingTimerTaskFactoryBean` 这一外衣之后，它就真得看起来是个 `TimerTask` 了。**

```xml
<bean id="fxNewsProvider"
      class="org.darrenstudio.books.unveilspring.news.FXNewsProvider"
      p:newsListener-ref="newsListener"
      p:newsPersister-ref="newsPersister"/>

<bean id="task"
      class="org.springframework.scheduling.timer.MethodInvokingTimerTaskFactoryBean">
    <property name="targetObject" ref="fxNewsProvider"/>
    <property name="targetMethod" value="getAndPersistNews"/>
</bean>
```

> [!note] 现在的 `MethodInvokingTimerTaskFactoryBean` 将代替 `FXNewsProvider` 作为一个 `TimerTask`，**只是在真正需要执行调度逻辑的时候，才会根据我们指定的信息，通过反射来调用指定实例上的指定方法**。显然，`MethodInvokingTimerTaskFactoryBean` 与 `FXNewsProvider` 的组合，给出了完成 `FXNewsTimerTask` 同一功能的另一种选择 —— 而至于最终选择哪种，那看来得因人而异了。

**2. `TimerTask` 的模块化封装 —— `ScheduledTimerTask`（p633）**

> [!question] 问题
> 传统的 `TimerTask` 对应的 Trigger 信息是在**将 `TimerTask` 提交 `Timer` 调度的时候指定的**：
> ```java
> timer.schedule(task, 0, 60000);
> ```
> **每一 `TimerTask` 与其对应的 Trigger 信息之间没有一种紧密的关联关系。**
>
> **Spring 提供了 `ScheduledTimerTask`，对 `TimerTask` 和与之相关的 Trigger 信息进行模块化封装，使得我们可以以一种统一的方式来管理 `TimerTask` 及其对应的 Trigger 信息。**

```xml
<bean id="scheduledTask"
      class="org.springframework.scheduling.timer.ScheduledTimerTask">
    <property name="timerTask" ref="task"/>
    <property name="period"    value="3000"/>
</bean>
```

> [!note] 在有了封装了所有 `TimerTask` 和相关 Trigger 信息的 `ScheduledTimerTask` 实例之后，**`Timer` 就可以根据 `ScheduledTimerTask` 所提供的信息，对相应 `TimerTask` 进行调度了**。

**3. Timer 的新家 —— `TimerFactoryBean`（p633）**

> [!note] **Spring 通过 `TimerFactoryBean` 对 JDK 的 `Timer` 进行封装。** 在我们将"以 `ScheduledTimerTask` 形式封装好的调度的任务"提交给 `TimerFactoryBean` 之后，**`TimerFactoryBean` 内部将提取每一 `ScheduledTimerTask` 所包含的 `TimerTask` 以及相关的 Trigger 信息，从而决定调用 `Timer` 的哪个调度方法对当前 `ScheduledTimerTask` 所包含的 `TimerTask` 进行调度**。

**代码清单 31-7：`TimerFactoryBean` 运行原理示意代码（p633-634）**

```java
ScheduledTimerTask[] stt = ...;
for (ScheduledTimerTask task : stt) {
    if (task.isOneTimeTask()) {
        timer.schedule(task.getTimerTask(), task.getDelay());
    } else {
        if (task.isFixedRate()) {
            timer.scheduleAtFixedRate(task.getTimerTask(), task.getDelay(), task.getPeriod());
        } else {
            timer.schedule(task.getTimerTask(), task.getDelay(), task.getPeriod());
        }
    }
}
```

```xml
<bean id="scheduler"
      class="org.springframework.scheduling.timer.TimerFactoryBean">
    <property name="scheduledTimerTasks">
        <list>
            <ref bean="scheduledTask"/>
        </list>
    </property>
</bean>
```

> [!info] 建议复习原书图表：第 634 页 - 图 31-4 Spring 中的 Timer 相关概念实体关系图
> 核心结论：`MethodInvokingTimerTaskFactoryBean`（包装业务对象为 TimerTask）→ `ScheduledTimerTask`（TimerTask + Trigger 信息）→ `TimerFactoryBean`（真正的 Timer）。**三层结构，与 Quartz 那套一一对应。**
> 当然，最主要的是，在我们使用了 Quartz 和 Timer 两种任务调度方案对同一功能的调度给予实现之后，**通过对比这两种方案，你又有何想法呢？**

### 31.3 Executor 的孪生兄弟 TaskExecutor（p634）

**Java 5 为我们带来了一套崭新的任务执行框架（task execution framework），该框架以 `Executor` 为首：**

```java
public interface Executor {
    void execute(Runnable task);
}
```

> [!abstract] 虽然该顶层抽象接口 `Executor` 看起来是那么简单，但所带来的好处却并不简单：
> **`Executor` 这一抽象的意义在于，可以将任务的提交（task submission）和任务的执行（task execution）策略分隔开来，解除二者之间的耦合性** —— 以 `Runnable` 类型界定的任务提交之后，**最终会以什么样的策略执行、什么时间执行、交给谁执行等等，完全由不同的 `Executor` 实现类负责，提交任务的客户端完全可以忽略后者的实现细节**。
> **所以，虽然大部分时间我们会使用像 `ThreadPoolExecutor` 之类提供线程池（ThreadPool）且以异步方式执行任务的 `Executor` 实现，但 `Executor` 自身的语义却并不只限于线程池。**

> [!note] **`Executor` 任务执行框架提供了许多功能强劲的 `Executor` 实现类，但是，这些都是基于 Java 5 的。** 如果我们要在之前版本的 Java 平台上使用的话，显然就得做一些兼容性的工作 —— **而 Spring 2.0 之后提出的 `TaskExecutor`，实际上就是为了这个目的而生的**。现在，我们可以在 **Java 1.4 或者 Java 5** 上使用 `TaskExecutor` 完成 `Executor` 同样的使命，**因为二者的定义实际上没有什么实质上的差别**：

```java
public interface TaskExecutor {
    void execute(Runnable task);
}
```

> [!note] 当然，最主要的是，**Spring 为 `TaskExecutor` 提供了足够的实现类选择**；而且，即使 `TaskExecutor` 没有相应的实现类与某个 `Executor` 提供的功能相对应，**Spring 也提供了"飞架 `TaskExecutor` 和 `Executor` 的桥"** —— 这些应该让 `TaskExecutor` 的使用没有任何后顾之忧。

#### 31.3.1 可用的 TaskExecutor（p635）

> [!note] Spring 框架内部提供了一系列的 `TaskExecutor` 实现类，这些实现类可以完成几乎所有使用场景的覆盖，**所以，大多数情况下，我们没有必要自己去实现某个 `TaskExecutor`**。即使我们真的需要去实现新的 `TaskExecutor`，也应该首先来了解一下 Spring 都为我们提供了哪些现有的 `TaskExecutor` 实现。

**1. `SyncTaskExecutor`（p635）**

> [!note] **提交给 `SyncTaskExecutor` 的任务将直接在当前调用线程中执行**，所以该类的定义也是出奇地简单：

```java
public class SyncTaskExecutor implements TaskExecutor, Serializable {
    public void execute(Runnable task) {
        Assert.notNull(task, "Runnable must not be null");
        task.run();
    }
}
```

> [!tip] **更多时候，我们只会在测试的时候想到它。**

**2. `SimpleAsyncTaskExecutor`（p635）**

> [!note] `SimpleAsyncTaskExecutor` 提供的任务执行策略十分简单和直观 —— **它提供最基础的异步执行能力，而实现的方式则是为每个任务都创建新的线程**，所以，原型代码看起来是如下的形式：

```java
public class SimpleAsyncTaskExecutor implements TaskExecutor {
    public void execute(Runnable task) {
        new Thread(task).start();
    }
}
```

> [!note] 不过 `SimpleAsyncTaskExecutor` 的实现实际上比我们的原型代码要复杂一些。**起码，`SimpleAsyncTaskExecutor` 提供了相应的属性，以控制创建的线程数目上限**：

```xml
<bean id="simpleAsyncTaskExecutor"
      class="org.springframework.core.task.SimpleAsyncTaskExecutor">
    <property name="concurrencyLimit" value="100"/>
</bean>
```

> [!warning] **如果不做明确设置，`SimpleAsyncTaskExecutor` 对于可以创建的线程数目没有任何限制。**

**3. `ThreadPoolTaskExecutor`（p636）**

> [!abstract] 既然 `SimpleAsyncTaskExecutor` 每次都要创建新的线程的做法不可取，**`ThreadPoolTaskExecutor` 改用线程池来管理并重用处理任务异步执行的工作线程**。实际上，**`ThreadPoolTaskExecutor` 只是对标准的 `java.util.concurrent.ThreadPoolExecutor` 进行了封装**，只不过**可以通过类似 JavaBean 的风格进行配置**。当然，**封装后的 `java.util.concurrent.ThreadPoolExecutor` 最终还是以 `TaskExecutor` 类型公开给客户端代码使用的**。

| 实现类 | 封装对象 | 适用平台 |
| --- | --- | --- |
| **`org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor`** | Java 5 的 `java.util.concurrent.ThreadPoolExecutor` | Java 5+ |
| **`org.springframework.scheduling.backportconcurrent.ThreadPoolTaskExecutor`** | JSR-166 backport 的 `ThreadPoolTaskExecutor` | **Java 1.4** |

```xml
<bean id="threadPoolTaskExecutor"
      class="org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor">
    <property name="corePoolSize"   value="10"/>
    <property name="maxPoolSize"    value="20"/>
    <property name="queueCapacity"  value="20"/>
</bean>
```

> [!note] 更多定制属性及相关信息可以在使用的时候参照相应类的 Javadoc。**通常情况下，`ThreadPoolTaskExecutor` 将是我们的首要选择。**

**4. `ConcurrentTaskExecutor`（p636）**

> [!abstract] **`ConcurrentTaskExecutor` 为 Java 5 的 `Executor` 和 Spring 的 `TaskExecutor` 搭建了一道桥梁**，使得我们可以将 `Executor` 框架下的某些实现类以 `TaskExecutor` 的形式公开出来。
> 如果我们感觉 `ThreadPoolTaskExecutor` 封装的 `java.util.concurrent.ThreadPoolExecutor` 不足以满足当前场景需要，那么可以构建需要的 `Executor` 实例（比如通过 `Executors.newXXXThreadPool()`），然后以 `ConcurrentTaskExecutor` 对其进行封装 —— **封装后获得的 `ConcurrentTaskExecutor` 即获得相应 `Executor` 的能力，但它现在是以 `TaskExecutor` 的样子示人**。

```java
Executor executor = Executors.newScheduledThreadPool(10);
TaskExecutor taskExecutor = new ConcurrentTaskExecutor(executor);
```

> [!tip] 如果我们使用 Spring 的 IoC 容器来配置使用 `ConcurrentTaskExecutor`，那么可以直接配置它所封装的 `Executor` 实例，或者通过 `FactoryBean` 机制对它所使用的 `Executor` 实例做进一步定制。

> [!note] 在如上代码示例中，`Executors.newScheduledThreadPool()` 返回的实例是一个 **`ScheduledThreadPoolExecutor`** —— **因为 JDK Timer 在任务调度的时候存在一些问题**，比如**因某一轮任务执行延迟导致后继执行没能够即时触发**，或者**如果调度中某个任务执行期间抛出运行时异常，可能导致后继任务无法被调度**。所以，**在 Java 5 之后，既有 Timer 身手、又没 Timer 缺陷的 `ScheduledThreadPoolExecutor` 就成为了 JDK Timer 的继任者**。**如果应用程序构建在 Java 5 或者更高版本的平台上，那么，即使 Spring 提供了 Timer 的任务调度支持，也不要考虑使用 Timer 了。**

> [!warning] 注意（p637）
> **与 `ThreadPoolTaskExecutor` 一样，`ConcurrentTaskExecutor` 也存在两个版本** —— 一个面向 Java 5，一个面向 JSR-166 backport，**使用的时候可不要混淆哦！**

**5（原书标为 6）. `TimerTaskExecutor`、`SimpleThreadPoolTaskExecutor` 与 `WorkManagerTaskExecutor`（p637）**

> [!note] 之所以将这三个实现类放到一起，是因为**它们实在是太相似了 —— 因为它们都是使用特定的调度程序（Job Scheduler）来执行提交给它们的任务**。

| 实现类 | 底层 |
| --- | --- |
| **`TimerTaskExecutor`** | 内部持有一个 **`Timer`** 的引用。在任务提交给它执行之后，**它将对 `Runnable` 类型提交的任务以 `TimerTask` 形式进行包装，然后就转交给它所持有的那个 `Timer` 来调度执行了** |
| **`SimpleThreadPoolTaskExecutor`** | 扩展自 **Quartz 的 `SimpleThreadPool`**，它使用 `SimpleThreadPool` 的 `runInThread(task)` 方法来执行提交的任务 |
| **`WorkManagerTaskExecutor`** | **CommonJ** 是 BEA 和 IBM 联手搞的一套应用服务器端的任务调度实现规范，`WorkManagerTaskExecutor` 就是使用 CommonJ 的 `WorkManager` 构建的 |

```java
// TimerTaskExecutor 的原型代码
public class PrototypeTimerTaskExecutor implements TaskExecutor {
    private Timer timer = new Timer();
    public void execute(final Runnable task) {
        timer.schedule(new TimerTask() {
            @Override
            public void run() { task.run(); }
        }, new Date());
    }
}
```

> [!note] 实际的 `TimerTaskExecutor` 实现做了更多的关注点分离，并提供了更详细的设定选项 —— **以 `Runnable` 提交的 task 实际上是以 `org.springframework.scheduling.timer.DelegatingTimerTask` 的形式单独封装的，而不是匿名内部类**；而像**执行延时（delay）之类属性也是可配置的**。
> 至于 `SimpleThreadPoolTaskExecutor`，**我想，如果不是总绑定到 Quartz，或者想将 `SimpleThreadPoolTaskExecutor` 提供给 Quartz 以替换默认的 `SimpleThreadPool` 使用，通常应该不会考虑使用它吧！**

#### 31.3.2 TaskExecutor 使用实例（p637）

> [!tip] 场景
> 假设我们的 `FXNewsProvider` 在通过 **FTP** 接收到新闻文件之后，**想对接收到的文件进行并行处理，以提高处理速度**。那么，我们可以考虑**将单一新闻文件的处理逻辑进行 `Runnable` 形式的任务封装，然后提交给相应的 `TaskExecutor` 进行处理**。

**代码清单 31-8：新闻文件处理任务（p638）**

```java
public class NewsProcessingTask implements Runnable {
    private IFXNewsListener  listener;
    private IFXNewsPersister persister;
    private String newsId;

    public NewsProcessingTask(IFXNewsListener listener, IFXNewsPersister persister,
                              String newsId) {
        this.listener  = listener;
        this.persister = persister;
        this.newsId    = newsId;
    }

    public void run() {
        FXNewsBean newsBean = getListener().getNewsByPK(newsId);
        getPersister().persistNews(newsBean);
        getListener().postProcessIfNecessary(newsId);
    }
    // getter 和 setter……
}
```

**代码清单 31-9：`RefactoredFXNewsProvider`（p638）**

```java
public class RefactoredFXNewsProvider {
    private IFXNewsListener  newsListener;
    private IFXNewsPersister newPersistener;
    private TaskExecutor     taskExecutor;

    public void process() {
        String[] newsIds = newsListener.getAvailableNewsIds();
        if (ArrayUtils.isEmpty(newsIds)) {
            return;
        }
        for (String newsId : newsIds) {
            NewsProcessingTask task = new NewsProcessingTask(
                    getNewsListener(), getNewPersistener(), newsId);
            getTaskExecutor().execute(task);
        }
    }
    // getter 和 setter 方法定义……
}
```

**代码清单 31-10：对应配置（p638-639）**

```xml
<!-- 其他可能依赖的 bean 定义 -->
<bean id="taskExecutor"
      class="org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor">
    <property name="corePoolSize"  value="10"/>
    <property name="maxPoolSize"   value="20"/>
    <property name="queueCapacity" value="20"/>
</bean>

<bean id="rFxNewsProvider" class="...RefactoredFXNewsProvider">
    <property name="newsListener"   ref="newsListener"/>
    <property name="newPersistener" ref="newPersistener"/>
    <property name="taskExecutor"   ref="taskExecutor"/>
</bean>
```

> [!abstract] 关键收益（p639）
> 现在，我们只要为 `RefactoredFXNewsProvider` 提供必需的依赖就可使之开始工作。**实际上，只要声明依赖的是 `TaskExecutor` 接口，最终使用哪一种 `TaskExecutor` 实现（实际上也正是选择任务的执行策略）完全可以在部署的时候决定，无非只是配置文件的些许改动而已。**

> [!warning] 作者的自我批评（脚注，p638）
> **从 `FXNewsProvider` → `RefactoredFXNewsProvider` 重构，我们可以感到当初没有使用面向接口编程所带给我们的些许尴尬**：原来依赖于 `FXNewsProvider` 的客户端代码现在或许同样要受此重构之牵连，而**如果当初提供抽象接口，那么现在只需提供新的实现类，然后直接替换掉旧的实现类而已**。不过，要是直接在 `FXNewsProvider` 上动手术，也可以避免对客户端代码的牵连吧！

### 31.4 小结（p639）

> [!abstract] 本章我们对 Spring 框架提供集成支持的几种任务调度程序进行了"身世"分析，这包括 **Quartz、JDK Timer 以及 Spring 提供的 `TaskExecutor`**。在阅读完本章内容之后，你应该可以根据自身应用的情况，做出最终的选择。

> [!question] 第 31 章自测
> 1. Quartz 的四个核心角色是什么？一个 Trigger 能对应几个 Job？反过来呢？
> 2. 为什么原生的 `FXNewsJob` 调度注定执行不了？Spring 如何解决这个问题？
> 3. Spring 集成 Quartz 时清一色使用了什么机制？（`FactoryBean`）
> 4. `QuartzJobBean` 为什么不推荐？替代方案是什么（需 Quartz 什么版本）？
> 5. `MethodInvokingJobDetailFactoryBean` 最大的局限是什么？
> 6. 棘手的调度规则：多 Trigger 是什么运算？加 Calendar 是什么运算？
> 7. `SchedulerFactoryBean` 的生命周期如何被托管？运行期想动态加任务怎么办？
> 8. JDK Timer 相比 Quartz 有哪些不足？Java 5 之后推荐用什么替代？
> 9. `TaskExecutor` 与 `Executor` 的关系？列举 4 种以上 `TaskExecutor` 实现及其执行策略。

## 第32章 Spring 框架对 J2EE 服务的集成之扩展篇（p640）

> [!tip] 本章内容
> - `MailMonitor` 的延伸
> - Spring 3.0 展望

### 32.1 MailMonitor 的延伸（p640）

> [!question] 你或许会纳闷？什么是 MailMonitor？从它能够延伸出什么？
> **`MailMonitor` 是我曾经参与的信贷项目（CREDIT）中的一个批处理程序** —— 该批处理程序将检查 CREDIT 系统向顾客发送的各类邮件是否发送成功，**如果发现邮件标题中含有发送失败的信息关键字，则对这些错误邮件进行接收并分析，将分析后的信息存入各种数据表，然后再将处理后的邮件删除**。

> [!abstract] 为什么拿它开刀
> 可以说整个 `MailMonitor` 批处理的需求和实现都很简单。之所以拿它开刀，是因为**它的应用需求并不难理解，而且"麻雀虽小，五脏俱全"** —— **对 `MailMonitor` 的剖析，可以让我们从整体上回顾一下 Spring 对各种 Java EE 服务的集成支持。**

> [!warning] 原书的代码清单 32-1 是作者 04 年的"黑历史"代码，OCR 破损严重（`ServletAuthUtils`、`IMonitorRequestProcessor`、JavaMail 的 `Store`/`Folder`/`URLName` 等片段大量糊掉）。下面按原书行文还原可读版本，**非逐字照抄原文**。

**代码清单 32-1：04 年版的 `MailMonitorJob`**

```java
public class MailMonitorJob extends QuartzJobBean {
    private static final Logger logger = Logger.getLogger(MailMonitorJob.class);
    private ServletAuthUtils authUtils;
    private List keyword;
    private IMonitorRequestProcessor requestProcessor;

    protected void executeInternal(JobExecutionContext context)
            throws JobExecutionException {
        Store store = null;
        Folder f = null;
        try {
            Properties prop = System.getProperties();
            Session session = Session.getDefaultInstance(prop, null);
            ServletAuthResult result = authUtils.auth();
            String host     = result.getSmtpServer();
            String user     = result.getSmtpUser();
            String password = result.getSmtpPassword();
            URLName url = new URLName("pop3", host, 143, "INBOX", user, password);
            store = session.getStore(url);
            store.connect(host, user, password);
            f = store.getFolder("INBOX");
            if (f == null || !f.exists()) {
                return;
            }
            f.open(Folder.READ_WRITE);
            if (!f.isOpen()) {
                return;
            }
            Message[] messages = f.getMessages();
            if (ArrayUtils.isEmpty(messages)) {
                if (logger.isInfoEnabled()) {
                    logger.info("No Message Exists in the mail-list.");
                }
                return;
            }
            processFailureMessages(messages);
        } catch (Exception e) {
            throw new JobExecutionException(e);
        } finally {
            closeFolder(f);
            closeStore(store);
        }
    }
    // 其他 helper 方法定义……
}
```

**在审视这段代码的时候，我们可以发现以下这些问题或者需要改进的地方（甚至更多）：**

| 问题 | 改进方向 |
| --- | --- |
| **① 直接继承了 Spring 的 `QuartzJobBean`** | 在介绍 Spring 对 Quartz 的集成的时候我们提到，**虽然 `QuartzJobBean` 可以让我们的批处理任务实现类获得配置的好处，但其极强的侵入性使得它的存在已经不合时宜**。显然，**让我们的 `MailMonitorJob` 脱离 `QuartzJobBean` 是我们重构所需要做的第一个工作** |
| **② 邮件接收和邮件处理相关功能关注点没有进行合理的分离** —— JavaMail API 的使用代码与邮件处理相关代码相互纠缠，这使得整段代码的重用性和可扩展性极差 | 需要做两项工作（见下） |

> [!tip] 针对问题②的两项重构（p642）
> - **剥离使用 JavaMail API 实现的邮件接收功能到独立的 Helper 类**，使得该 Helper 类可以提供可重用的邮件接收基础设施代码。**Spring 提供了 `MailSender` 和 `JavaMailSender` 等基础设施用于邮件的发送，可并没有提供对邮件接收功能的集成设施 —— 我们的 Helper 就是要完成这一功能。** 而至于如何来实现这个用于邮件接收的 Helper 类，**参照之前 Spring 给予我们的经验或者 `JavaMailSenderImpl` 的实现，我想你心中早就有数了** —— **虽然邮件信息接收后的解析和处理不好统一，但是 API 相关的资源管理等都可以模板化**。至于最终实现，我就不再啰嗦了。
> - **最初的 `MailMonitor` 实现，是将发送失败的邮件信息的处理逻辑整个放在了 `MailMonitorJob` 内实现，而且处理邮件信息的方式也只是简单的循环依次处理**：
>   ```java
>   Message[] messages = ...;  // 接收到的 message
>   for (Message message : messages) {
>       // 解析 message
>       // 接着存储解析后的 message 信息
>       // 从邮件服务器删除该 message
>   }
>   ```
>   **对这种情况的重构，我们可以引入 `TaskExecutor` 来解耦任务的提交和执行** —— 这不但可以将邮件处理逻辑以任务（Task）的形式进行合适粒度的封装，而且还可以引入灵活的任务处理策略，**何乐而不为呢？**

> [!abstract] 收束（p642）
> **如果我们能够从这几个方面对最初的 `MailMonitor` 进行重构，我们基本就完成了从 Spring 的 `MailSender` 抽象层到任务调度和 `TaskExecutor` 的基本回顾**；牵强一点儿，**再让 JavaMail 的 `Session` 从 JNDI 获取，那么也就剩下 JMS 没有顾及到了**。
> 但是我想，**如果我们能够从 `MailMonitor` 这只"麻雀"的剖析中引申出去的话，是不是可以发现更加广阔的天地呢？实际上，这也正是我所希望的！**

### 32.2 Spring 3.0 展望（p642）

**Java 5 中，JSR 166（Concurrency Utilities）的引入，对于 Java 平台来说可谓意义深远。Spring 3.0 中将继续倾注更多热情在对并发的支持上，这包括：**

| 方向 | 内容 |
| --- | --- |
| **更新 `TaskExecutor` 抽象接口** | 以便更好地与现有的 `java.util.concurrent` 进行集成 |
| **为 `Callable` 和 `Future` 提供一等公民待遇** | 为 `ExecutorService` 和 `ThreadFactory` 提供相应的集成支持，**以便它们能够更好地融入 Spring 容器的怀抱** |
| **提供异步方法调用支持** | 这可以通过 Spring 3.0 新添加的 **`@Async`** 或者 EJB 3.1 中的 **`@Asynchronous`** 进行触发 |
| **为任务调度（scheduling）提供独立的命名空间（namespace）** | Spring 3.0 中还可能提供 |

> [!note] 将大大简化相应的配置。**最后要提到的就是，Spring 3.0 中会提供使用 Cron 表达式的 Timer。** 至于长什么样子，我们只能"走着瞧"了。

### 32.3 小结（p643）

> [!abstract] 本章主要想就着对 `MailMonitor` 的剖析和重构，帮助你进一步巩固本部分 Spring 对各种 Java EE 服务的集成相关内容。

> [!question] 第 32 章自测
> 1. 你自己的项目里有没有类似的"小而全"的批处理程序？它把哪几类关注点纠缠在了一起？
> 2. 邮件接收的 Helper 类应该按什么套路设计？（提示：`JavaMailSenderImpl` 的模板方法模式）
> 3. 用 `TaskExecutor` 重构"循环依次处理"能带来哪两个好处？

## 第33章 Spring 远程方案（p643）

> [!tip] 本章内容
> - 从"对面交谈"到"千里传声"
> - Spring Remoting 架构分析
> - Spring Remoting 提供的远程服务支持
> - 扩展 Spring Remoting
> - Spring Remoting 之扩展篇

### 33.1 从"对面交谈"到"千里传声"（p643）

> [!abstract] 用《拳皇》里的八神与草薙做比喻
> 话说某日，八神突发要跟草薙对决之念头，便直接走上街头去堵草薙。**在二人面对面站定之后，八神便直接向草薙发话，要求决斗云云，草薙当然可以接受其挑战，也可以拒绝之。**
> **不要误会，我不是在讨论《拳皇》，实际上是要讨论对象间的调用。确切地说，是本地调用。** 你难道不觉得这个场景跟对象间的本地调用很相似吗？因为**八神对象需要请求草薙对象做什么事情的时候可以直接找到对方**（在本地调用中就相当于能够直接获得对方的引用），所以直接发送"对决"调用请求即可。至于调用的结果，那完全要看被调用的草薙对象如何处理调用请求了 —— **如果他答应八神对象的"对决"调用请求，那相当于调用正常返回；相反，如果回绝，那跟我们的业务对象通过抛出业务相关异常来表示调用失败又是多么地相似。**

| 场景 | 映射到软件 |
| --- | --- |
| **图 33-1 对决之"本地调用"版** | 八神能直接找到草薙 → **本地调用** |
| **图 33-2 对决之"远程调用"版** | 草薙不在当前进程中，他现在**身在异乡** → **远程调用** |

> [!note] 大部分时间，我们都是在开发这种由本地调用组成的软件系统，甚至于在继续余下内容之前，Spring 框架为我们所提供的各种帮助也大多是局限于此。**不过，并不是什么事情都会按照我们的意愿行事** —— 当八神再次想与草薙对决的时候，情况发生变化了……
> 八神当然希望能够面对面地跟草薙挑明，但不巧的是，草薙现在不在本地。**这种情况下，八神该怎么跟草薙进行交流呢？不嫌慢并且草薙那边有固定地址，那写信吧！如果等不及，并且草薙现在没有固定地址，那有电话也行啊！什么？电话也没有，那能上网不？MSN 或者 Skype 都行 —— 甚至于不管什么手段，只要能够跟草薙对象联系上，把对决的请求发送给他然后获得相应答复就行啊！**
> **你看，就因为两个对象相隔太远，只要它们需要交流，我们就不得不想尽各种办法把它们联系到一起。** 现实世界中，我们可以通过电话、IM（Instant Messaging）软件等；**当把草薙和八神化作两个位于不同进程、或者不同主机上运行的对象的时候，我们就得使用其他方式，比如 RMI、EJB、Web 服务等手段 —— 现在，我们进入了分布式应用的地盘。**

**两种引入远程机制的动因**

| 动因 | 说明 |
| --- | --- |
| **"被逼无奈"型** | 像草薙和八神这种，因为**地域界限**（映射到远程访问就是**进程间或者主机间的界限**）而不得不采用各种远程方式进行相互访问的情况。比如位于中国的某个应用需要访问位于美国某台主机上的某种服务，那么它就不得不采用某种远程方式来完成服务的访问 |
| **"自愿"型** | 对于某些应用来说，引入某些远程机制从而实现分布式架构，却是它们本身"自愿"的 —— 因为它们可以从分布式架构中获取它们需要的东西，比如：**通过负载均衡以扩展系统性能、通过多台并行主机让系统获得"灾难恢复"的能力、通过统一部署简化系统维护** 等等 |

> [!warning] 代价（p645）
> 当然，我们可以列举更多。但是，**任何东西的获取都是有"机会成本"存在的** —— 分布式架构带给我们的好处也同样需要付出相应的代价，**最为突出的问题就是整个系统的复杂度突增**。相对于本地调用来说，我们现在要**饱受网络延迟之苦，要考虑并处理多个请求对同一对象（或者组件）的并发访问问题**。如果系统出现故障，我们大多无法处理，因为既可能是网络问题，也可能是被访问端出现故障。
> **总之，现在我们要考虑太多太多 —— 这或许也正是为什么 Martin Fowler 提出的分布式对象第一原则是"不要分布你的对象"的原因吧！**
>
> **那是不是因为分布式架构的复杂度，我们就真得不去分布我们的对象了呢？这应该由应用场景来决定。** 既然分布式架构利弊都有，我们就需要权衡 —— **当我们的应用能够从分布式场景中获得更多的"利"的时候，采用分布式架构是合理的；而只能获得少的"利"，甚至"微利"的时候，采用分布式架构反而是不合适的。**

> [!abstract] 对 EJB 的客观评价与 Spring 的立场（p645）
> 对 Java 开发人员来说，一提到分布式架构，第一个跃入脑海的多半就是 **EJB**（我指的是 EJB 1.x～2.x）。**应该说，在处理分布式需求方面，EJB 表现还是不错的** —— 部分功能方面的设计失败，并不能掩盖 EJB 在分布式处理方面的不错表现。但是，为什么现在受它诟病那么多呢？
> EJB 中部分功能设计（比如**实体 Bean（Entity Bean）**）确实为败笔，**但更多时候，EJB 的诟病却是由其提供分布式服务的本质而招致的** —— **分布式架构本身就会为整个应用引入过多的复杂度，所以，对分布式功能提供支持的 EJB 自然也就简单不到哪儿去。**
>
> **在我们倡导 Without EJB 的开发模式的时候，更多是因为我们所处的应用环境并不需要引入分布式的概念 —— Spring 提倡的轻量级开发方案不是彻底地否定 EJB，而是否定对 EJB 的滥用，或者更广一些，对各种技术方案在不恰当环境中的滥用。**

> [!note] 帕累托法则（Pareto Principle，也叫 80/20 法则）
> 如果按照帕累托法则进行划分的话，**我们日常所开发的应用大都属于不需要分布式架构的那 80% 之列**，那么正常情况下，我们就不应该引入分布式的概念 —— **但是对 EJB 的滥用却使得这 80% 的净土也让分布式的复杂度所污染**。
> 这就好像你本来不需要的东西，别人一定要硬塞给你一样，到时候沉得拿不动还是小事，还要跟你耍银子的话，那岂不更惨？**难道当年那些不需要 EJB 提供分布式支持的应用，被硬是扣上 EJB 这顶沉重的帽子，与此不是很相似吗？**
>
> 鉴于此，**Spring 才提出 Without EJB 的理念** —— **Spring 的开发理念希望我们轻装上阵，在系统设计和开发之初，只需要关注核心业务之类关注点，对于像分布式之类的需求暂且扔到一边，待需要用的时候再添加也不迟。况且，只要设计良好，为现有系统添加分布式访问能力也并不像我们想象的那么棘手** —— 尤其是在有了 Spring Remoting 的相关框架类支持之后，完成从本地调用到远程调用的转变变得更是得心应手。所以，还是赶快开始我们的 Spring Remoting 之旅吧！

### 33.2 Spring Remoting 架构分析（p645）

> [!abstract] 核心机制
> 为了帮助我们简化公开和访问远程服务的相关工作，**Spring Remoting 推出了 `Service Exporter` 和 `Service Accessor` 组合**。通过该魅力组合，**我们可以统一的风格将本地服务以远程的形式公开出去，也可以统一的风格来访问远程服务**。在 Spring Remoting 为我们准备好了针对不同远程机制的"Service Exporter 和 Service Accessor 组合"之后，**我们所要做的，也就剩下简单的配置工作了**。

#### 33.2.1 Spring Remoting 之远程访问异常体系（p645）

> [!question] 远程访问异常是哪一类异常？
> 对于本地调用来说，我们从来就不会操心这些，因为它在那种场景下并不存在 —— **远程访问异常纯粹是引入分布式架构，需要通过各种远程机制进行服务访问后的产物**。
> 当八神对象通过电话这种远程机制调用草薙对象服务方法的时候，**有可能电话线路出现故障，也有可能草薙的手机没电或者关机 —— 这不同于本地调用时候草薙对象抛出的业务相关异常。对于远程访问期间出现的这类异常情况，调用端通常无法有效处理** —— 我想电话线路故障，即使八神对着电话一个劲地吼，电话线路也不太可能自动恢复正常工作吧？**对于其他远程机制，也是同样的道理。**

> [!note] **鉴于我们通常无法有效处理远程访问异常的事实，Spring Remoting 框架提出了一套 unchecked exception 类型的远程访问异常体系**（图 33-3）。
> **对于这些异常，远程服务调用方既可以任其在调用栈中向上传播，由外层决定如何对其进行处理，也可以自己捕捉以决定如何处置。**
> 当然，最主要的 —— **现有的各种远程方案都有自己特定的远程访问异常类型，采用 Spring Remoting 的这套标准远程访问异常体系之后，各种远程方案特定的异常类型将被转译。这样，远程方案的变动起码在异常处理这一层次上，不会对调用方造成太大的影响。**

#### 33.2.2 统一风格的远程服务公开与访问方式（p646）

我们可以在分布式系统中发现多种远程交互方式，比如面向消息中间件（MOM）使用的 **Message Passing** 方式，或者数据库管理系统（DBMS）所使用的**共享存储区（Shared Repository）**方式，**但最基本也最广为人知的却应该是 RPC（Remote Procedure Call）方式**。而 **Spring Remoting 提供的远程服务公开以及访问方式，基本上就是建立在 RPC 的行为基础上的**。

> [!note] RPC 远程交互方式建立在**客户端/服务器（Client/Server）模型**上。在客户端/服务器模型中，**由客户端发起调用请求，请求数据（比如请求的函数名以及参数等）通过相应的协议传输到服务器端（Server），再交给被请求的服务进行处理，最后的处理结果再传送给请求发起的客户端。在处理结果返回之前，客户端通常是阻塞（Blocking）状态。**
> **对于一个设计良好的系统来说，不太可能会将远程交互相关的细节全部都附加给业务对象**（服务器端的也好，客户端的也好）—— 如果那样的话，业务对象将陷入远程交互细节之类的泥潭，而无暇顾及真正该其关心的业务逻辑实现。**所以，将服务器端以及客户端业务对象通过远程机制进行交互这一关注点单独剥离到相应的角色来处理，就成为很自然的一件事情。Spring Remoting 所做的工作实际上就是如此。**

**Service Exporter 与 Service Accessor 的职责**

| 角色 | 职责 |
| --- | --- |
| **`Service Exporter`** | 主要负责**远程服务对象的公开工作**。具体点儿说就是：负责根据使用的远程机制（RMI 也好，EJB 也好，Hessian 也好，等等）**接收服务请求，然后对请求内容进行解组（unmarshaling）**；根据解组后的请求内容**调用本地服务对象**（对于是远程对象的服务对象，对于 Exporter 来说就是本地对象了）；调用完成后，将调用结果**重新编组（marshaling）然后发送到请求客户端** |
| **`Service Accessor`** | 主要职责当然是**帮助客户端对远程服务对象进行远程访问**。在客户端发起调用请求之后，相应的 Service Accessor 将**对请求内容进行编组**，然后根据所使用的远程机制（RMI、Web 服务等）对编组后的请求内容进行发送。**在接收到 Service Exporter 发送回的调用结果之后，再对调用结果进行解组，并把解组后的调用结果传给本地的客户端对象使用** |

> [!abstract] 收益（p647）
> **在引入"Service Exporter 和 Service Accessor 组合"之后，无论是客户端对象还是远程服务对象都落得个"无远程声，一身轻"** —— 它们只需要关注自己应该关注的业务逻辑即可，对于远程交互之类的事情，就全部扔具体的 Service Exporter 和 Service Accessor 实现类去处理了。
> **这就跟八神和草薙通过电话这种远程机制进行交互一样 —— 至于电话如何将语音信号编组为模拟信号或者数字信号，八神和草薙根本就不需要去关心，他们所要做的只是发话和回话而已。** 这也恰好正是为什么图 33-4 与图 33-2"对决之'远程调用'版"看起来如此相似 —— **Service Exporter 和 Service Accessor 不就相当于生活场景中被叫方和主叫方的电话或者 MSN 等 IM 客户端吗？**

> [!info] 建议复习原书图表：第 647 页 - 图 33-4 Spring Remoting 远程交互示意图
> 核心结论：**边界（Bounds）左侧 = 远程服务访问端（Accessor），右侧 = 远程服务端（Exporter）**；两侧的业务对象对"远程"这件事完全无感。

> [!tip] 推广：几乎是"放之 Remoting 世界而皆准"的结论（p647）
> 实际上，**Spring 提供的"Service Exporter 和 Service Accessor 组合"完全就是软件架构中处理远程调用的基本模式的一个缩影**。从 Spring Remoting 对各种远程机制的支持推广开来，我们可以得出一个"几乎"是"放之 Remoting 世界而皆准"的结论：
> - **任何的软件系统，如果它要将本地的服务以远程的形式公开给他人使用，通常都会设置一个类似 Service Exporter 的角色来负责远程交互的细节** —— 在现有的 Remoting 模式中，Service Exporter 的角色通常称为 **Invoker**；
> - 相对地，**当本地对象或者组件需要依赖于以远程的形式公开的某一服务的时候，系统中也通常会设置一个类似于 Service Accessor 的角色负责处理与远程服务的交互工作** —— 在现有的 Remoting 模式中，Service Accessor 的角色通常称为 **Requestor**。
>
> **不过，Spring Remoting 的 Service Accessor 要比 Requestor 更进一步 —— 更确切地讲，应该属于 Client Proxy**，因为它们**几乎都是清一色的 `ProxyFactoryBean`**，可以为本地调用方提供远程服务的代理对象，**从而使得本地调用方只需要跟远程服务接口打交道，完全不需要像"过程化编程"时代的 RPC 那样需要直接跟 Requestor 打交道 —— 这使得本地调用或者远程调用的事实对本地调用方来说是完全透明的**。

> [!note] 说这么多，唯一的目的就是：**当 Spring Remoting 所提供的对各种远程机制的支持不能满足我们需要的时候，我们完全可以"依葫芦画瓢"，以几乎相同的 Remoting 模式来实现自己的远程方案。** 不过，Spring Remoting 为现在各种远程机制所提供的支持已经足够丰富了。所以，**在考虑自己提供基于某种远程机制的远程方案之前，我们应该首先对 Spring Remoting 所提供的各种方案给予足够的重视**，否则，重新赶工所浪费的人力物力就看起来有些可惜了！

> [!warning] 注意（p648）
> **Spring Remoting 提供的远程方案通常都是基于无状态的远程服务**，这使得整个系统的演化可以更加灵活。**如果当前场景"确实"需要有状态的远程交互，那么可以考虑 EJB 的有状态的 Session Bean 或者其他方案** —— 但前提一定要明确，**只有真正必要的时候才这么做**。

### 33.3 Spring Remoting 提供的远程服务支持（p648）

> [!tip] 贯穿全章的示例：`ITTMRateService`
> 在开始了解 Spring Remoting 提供的各种远程方案支持之前，我们需要有一个可以讨论的基石 —— **你还记得 Spring MVC 部分中提到的 `ITTMRateService` 吗？** 当时我们是通过它提供获取 TTM 汇率的服务，然后通过 web 应用的形式将请求结果公开给客户端浏览器；**而现在，我们将使用各种远程方案把同一个 `ITTMRateService` 公开给不同的客户端使用**（图 33-5）。
> **你将看到，通过 Spring Remoting 以远程方式公开一个本地服务是多么简单，而客户端应用访问这一远程服务又是多么的省事。**

> [!abstract] 更重要的理念（p648）
> 虽然我们当前场景中使用的是单一业务对象的 Remoting，但是这完全可以扩展到整个应用的场景中。**只要应用程序的业务层设计良好，我们后期完全可以根据不同的客户端类型需求，使用对应的远程机制将业务层提供的服务以远程方式公开出去** —— 整个应用的灵活性和可扩展性可见一斑！
> **从这个角度来讲，我们更应该坚持以业务逻辑为中心的开发准则** —— **无论什么情况下，系统中的业务逻辑都应该以较为独立的形式存在，这些业务逻辑只应该关注自己所关注的东西，依赖自己最需要依赖的对象。而至于谁将使用它们，将以什么样的形式使用它们，不应该是业务逻辑实现所需要关心的事情。**
> 我们要对业务对象进行任务调度也好，对业务对象通过远程公开使用也好，业务对象实现期间根本就不需要关心 —— **当这些需求涌现的时候，可以在业务对象的基础上为它们提供相应的 Wrapper 或者 Facade。让这些 Wrapper 或者 Facade 帮助当前业务对象独当一面，只有真正需要业务逻辑的时候，再将实质性的请求委派给业务对象处理。**
>
> **我想，Spring Remoting 带给我们的不只是一套现成的框架类以供我们使用。从一个侧面上来看，它向我们传达的是一种理念 —— 以业务逻辑为中心进行开发的理念。坚持这种理念，整个系统的演化将变得不再举步维艰。**

#### 33.3.1 基于 RMI 的 Remoting 方案（p648）

> [!note] **RMI 是 Java SE 平台标准的远程机制，它采用 Java 的序列化（Java Serialization）机制进行远程数据传输。** Spring Remoting 对现有的 RMI 使用进行了封装，**在支持传统的 RMI 编程的基础上，还引入了 RMI Invoker 机制来进一步解除业务对象与 RMI 使用之间的耦合。**

**1. 通过 RMI 公开远程服务（p649）**

按照 RMI 的要求，要想将某个服务通过 RMI 公开出去，它的接口定义必须符合某些要求：

```java
public interface ITTMRateService extends Remote {
    List<TTMRate> getTTMRatesByTradeDate(TradeDate tradeDate) throws RemoteException;
}
```

> [!note] 另外，**业务接口中定义的方法参数和返回值都必须符合 Java 序列化的要求**。因为我们的 `TradeDate` 使用了 JodaTime 的 `DateTimeFormatter`，该类不符合要求，所以，我们暂且将其定义为 `transient`，以避免序列化问题：

```java
private final transient DateTimeFormatter defaultDateTimeFormatter =
        DateTimeFormat.forPattern("yyyyMMdd");
```

**代码清单 33-1：通过 Spring Remoting 以 RMI 公开服务**

```xml
<!-- # server-config.xml -->
<bean id="ttmService" class="...MockTTMRateService"/>

<bean id="ttmServiceWithRMIRemoting"
      class="org.springframework.remoting.rmi.RmiServiceExporter">
    <!-- with serviceName, we can access it with URL like [rmi://host:port/serviceName] -->
    <property name="serviceName"      value="TtmService"/>
    <property name="serviceInterface" value="...ITTMRateService"/>
    <property name="service"          ref="ttmService"/>
    <property name="registryPort"     value="1099"/>
</bean>
```

> [!note] 现在，RMI 客户端可以从 **`rmi://yourhost:1099/TtmService`** 对我们的 `ITTMRateService` 服务进行访问了。

> [!question] 但这样对吗？
> 应该说，RMI 需要相应的业务接口实现 `Remote` 接口，以及抛出 `RemoteException` 等要求并不过分 —— 毕竟，要在茫茫"类"海中寻找需要 RMI 服务的类终究需要某些标志吧？**但是，将这些要求直接加诸到我们的业务接口定义以及实现类上，那就是我们的不对了！**
> **我们已经说了，业务对象只需要关心业务逻辑相关的关注点，对于使用它的方式，它应该一概不管 —— 可现在我们显然是逆之而行了。**
> 实际上，**我们完全可以把 RMI 需要业务接口戴上的那顶帽子转扣在别人头上，找个经纪人而已嘛**，当真正需要的时候再找我们的业务对象也不迟啊！

**RMI Invoker 机制（p649-650）**

> [!abstract] Spring Remoting 引入了 **RMI Invoker** 的机制，来避免 `Remote` 接口以及 `RemoteException` 对业务接口和相应实现类的侵入。所以，**如下这样保持我们最初的 `ITTMRateService` 定义不变**：
> ```java
> public interface ITTMRateService {
>     List<TTMRate> getTTMRatesByTradeDate(TradeDate tradeDate);
> }
> ```
> **使用同样的 `RmiServiceExporter`，同样的配置，我们依然可以将 `ITTMRateService` 以 RMI 的形式公开给相应客户端使用** —— 只不过，`RmiServiceExporter` 现在使用的是 Spring 提供的 **RMI Invoker 机制**，而不是最初的 RMI 经典方式。

```java
public interface RmiInvocationHandler extends Remote {
    public String getTargetInterfaceName() throws RemoteException;
    public Object invoke(RemoteInvocation invocation)
        throws RemoteException, NoSuchMethodException,
               IllegalAccessException, InvocationTargetException;
}
```

> [!note] 可以看到，**`Remote` 接口和 `RemoteException` 现在全部扣在了 `RmiInvocationHandler` 的头上。**
> **`RmiServiceExporter` 检测到业务接口没有符合 RMI 要求的时候，它就会使用 RMI Invoker 机制**，从 `invoke(RemoteInvocation)` 方法的参数中获取被调用的业务方法信息，**然后通过反射调用目的业务对象的方法** —— **这也就是业务接口得以从 RMI 的束缚中解脱的全部奥秘了。**

> [!warning] 重要限制（p650）
> **因为 RMI Invoker 使用的是特定的传输对象（`RemoteInvocation`），所以对 RMI Invoker 公开的业务对象，只能通过 Spring Remoting 提供的 `RmiProxyFactoryBean` 进行访问。**
> **而对于按照 RMI 要求公开的服务接口，通过 `RmiServiceExporter` 公开之后，除了可以使用 `RmiProxyFactoryBean` 进行访问之外，普通的 RMI 客户端也同样可以访问。**

**2. 通过 RMI 访问远程服务（p650）**

```java
public class TMServiceClient {
    private ITTMRateService ttmService;
    public void doSth() {
        List<TTMRate> ttmRates =
            getTtmService().getTTMRatesByTradeDate(TradeDate.valueOf("20080302"));
        // …
    }
    // getter 和 setter 方法定义……
}
```

```xml
<!-- # Client-config.xml -->
<bean id="ttmService"
      class="org.springframework.remoting.rmi.RmiProxyFactoryBean">
    <property name="serviceUrl"       value="rmi://yourhost:1099/TtmService"/>
    <property name="serviceInterface" value="...ITTMRateService"/>
</bean>

<bean id="client" class="...TMServiceClient">
    <property name="ttmService" ref="ttmService"/>
</bean>
```

> [!abstract] `RmiProxyFactoryBean` 使得 `TMServiceClient` 对 `ITTMRateService` 的依赖变得透明。**虽然现在的 `ITTMRateService` 是以远程调用方式进行访问的，可是 `TMServiceClient` 却是浑然不知 —— 或许依然以为是在以本地调用的方式使用 `ITTMRateService` 呢！**

#### 33.3.2 基于 HTTP 的轻量级 Remoting 方案（p651）

**Spring Remoting 提供了三种基于 HTTP 的远程方案：**

| 方案 | 说明 |
| --- | --- |
| **Spring HTTP Invoker** | Spring 框架自行开发 |
| **Hessian** | 基于 Caucho 的 Hessian 远程方案 |
| **Burlap** | 基于 Caucho 的 Burlap 远程方案 |

**1. 基于 HTTP 远程方案的实现原型分析（p651）**

> [!tip] 你其实早就用过了
> 实际上要理解基于 HTTP 的远程方案是如何实现的并不困难 —— **即使你之前没有开发过任何 Web 应用程序，一旦完成了 Spring MVC 之旅，我就可以十分肯定地告诉你，你实际上已经使用基于 HTTP 的远程方案很久了！难道你通过浏览器这种特定的客户端所请求的，不就是远程的服务器上的各种服务吗？**

> [!abstract] 要将一个本地服务以 HTTP 的方式公开给远程客户端使用（当然，并不仅限于浏览器），**最简单的办法就是为其提供一个 Servlet 实现**，让该 Servlet 统一接收客户端调用请求，然后根据请求调用本地的服务对象，并最终将调用结果返回给相应的客户端。
> **不过，要为每个服务对象都提供一个 Servlet 实现显然有些冗余了，而且，我们通常也无法在 Servlet 中直接获取到 Spring 的 IoC 容器的各种服务。鉴于 Spring MVC 已经有现成的 `DispatcherServlet` 可用的情况下，要公开相应的服务对象，实际上只需要提供相应的 Controller 即可 —— 哦，确切地讲，是 Handler。**
> **因为 Spring Remoting 为各种基于 HTTP 的远程方案所提供的 Service Exporter 实现，实际上都属于另一种类型的 Handler，即 `HttpRequestHandler`。**

```java
public interface HttpRequestHandler {
    void handleRequest(HttpServletRequest request, HttpServletResponse response)
        throws ServletException, IOException;
}
```

**代码清单 33-2：用于 HTTP Remoting 的 `HttpRequestHandler` 原型代码示例（p651）**

```java
public class PrototypeServiceExporter implements HttpRequestHandler {
    private IYourServiceType yourService;

    public void handleRequest(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        Object requestData = getMethodNameAndArgumentsOfServiceMethod(request);
        Object result      = invokeServiceMethod(yourService, requestData);
        writeInvocationResultToClient(result, response);
    }
    // setter 方法、getter 方法和其他 helper 方法定义……
}
```

```xml
<bean name="/yourServiceExposedViaHttp" class="...PrototypeServiceExporter">
    <property name="yourService" ref="yourService"/>
</bean>
```

> [!note] 当把类似的 `PrototypeServiceExporter` 添加到 `DispatcherServlet` 的上下文之后，**我们是不是就可以通过如下的 URL 进行访问了呢？**
> ```
> http://host:port/application/yourServiceExposedViaHttp
> ```
> 当然，**现在我们通过该 URL 发送的请求内容，要变成所调用的远程服务的方法名以及相关的调用参数了。**
> **通过 HTTP 公开远程服务实际上就是这么回事，写写相应的 Handler 而已。不过，使用 Spring Remoting 之后，这些 Handler 都不用我们写**，因为 Spring Remoting 已经提供了现成的实现（图 33-6）—— 我们所要做的，就剩下在使用的时候简单配置一下它们了！

> [!info] 建议复习原书图表：第 652 页 - 图 33-6 基于 HTTP 的 Service Exporter 示意图
> 核心结论：`HttpInvokerServiceExporter`、`HessianServiceExporter`、`BurlapServiceExporter` 都实现 **`HttpRequestHandler`** 接口 —— 因此都能挂到 `DispatcherServlet` 下并享受 IoC 容器的全部服务。

> [!note] **对于相应客户端如何访问各种基于 HTTP 的远程服务的处理方式，Spring Remoting 采用的是 `ProxyFactoryBean` 的形式。** 这样做的好处我们已经了解了 —— 相应的 `ProxyFactoryBean` 负责将远程服务接口的代理对象注入给客户端，这样，客户端调用方就可以透明的方式访问这些服务。
> **在实现细节上，不用说也能猜得到** —— 当调用方调用远程服务代理对象的相应方法的时候，`ProxyFactoryBean` 内的 **`MethodInterceptor`** 就可以对调用进行拦截，然后将拦截到的方法调用信息编组发送到服务端。
> 至于将请求数据序列化并发送的功能实现，这就有点儿"八仙过海，各显神通"的味道了 —— **虽然请求的数据内容基本相同（基本上都是要调用的方法名和相应方法参数），但因为各家所采用的数据序列化机制不同，在发送这些请求数据的时候，就得区别对待**：
> - 对于 **HTTP Invoker** 来说，它采用的是**标准的 Java 序列化机制**，所以，我们可以通过数据流将请求数据发送给服务器端；
> - 而对于 **Hessian 和 Burlap** 来讲，因为数据的发送和编组已经有相应的类负责了（比如对应 Hessian 的 `HessianProxyFactory`），**Spring Remoting 的 Service Accessor 实现只是借用这些现成的实现类来发送请求数据而已**。

**2. Spring HTTP Invoker（p652）**

> [!note] **Spring 的 HTTP Invoker 采用标准的 Java 序列化机制** —— 这与基于 RMI 的远程方式相同。**如果你使用 RMI 过程中遭受防火墙之类因素的困扰，又不忍舍弃使用功能强大的标准 Java 数据序列化机制的好处，那么 HTTP Invoker 或许应该成为你考虑的对象。**

**代码清单 33-3：用于 Remoting 的 `DispatcherServlet` 配置示例（p652-653）**

```xml
<!-- # web.xml -->
<servlet>
    <servlet-name>remoting</servlet-name>
    <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
    <load-on-startup>4</load-on-startup>
</servlet>
<servlet-mapping>
    <servlet-name>remoting</servlet-name>
    <url-pattern>/remoting/*</url-pattern>
</servlet-mapping>
```

> [!note] 要通过 HTTP Invoker 机制公开一个本地服务，我们使用 `org.springframework.remoting.httpinvoker.HttpInvokerServiceExporter`。**但是既然它是一个 `HttpRequestHandler`，要想让它开始工作，我们首先需要将它挂接到某个 `DispatcherServlet` 上。** 如果你有现成的 Spring MVC 应用所使用的 `DispatcherServlet`，那么使用现成的也可以 —— **不过，重新设立一个 `DispatcherServlet` 专门负责 HTTP 形式的远程调用，或许能让整个应用看起来更"整齐"一些。**

```xml
<!-- # remoting-servlet.xml -->
<bean name="/ttmServiceViaHttpInvoker"
      class="org.springframework.remoting.httpinvoker.HttpInvokerServiceExporter">
    <property name="serviceInterface" value="...ITTMRateService"/>
    <property name="service"          ref="ttmRateService"/>
</bean>
```

> [!note] 假设我们已经将 `ITTMRateService` 的实现类添加到了 Web 应用的顶层 `ApplicationContext` 中。在这些全部完备之后，相应的远程调用客户端应该可以从
> **`http://host:port/application/remoting/ttmServiceViaHttpInvoker`**
> 访问到我们通过 HTTP Invoker 公开出去的 `ITTMRateService` 服务。

**代码清单 33-4：`HttpInvokerProxyFactoryBean` 使用配置示例（p653）**

```xml
<!-- # client.xml -->
<bean id="ttmServiceViaHttpInvoker"
      class="org.springframework.remoting.httpinvoker.HttpInvokerProxyFactoryBean">
    <property name="serviceUrl"
              value="http://yourhost:8080/application/remoting/ttmServiceViaHttpInvoker"/>
    <property name="serviceInterface" value="...ITTMRateService"/>
</bean>

<bean id="client" class="...TMServiceClient">
    <property name="ttmService" ref="ttmServiceViaHttpInvoker"/>
</bean>
```

> [!abstract] 显然，**是使用 RMI 还是 HTTP Invoker 进行远程访问，对于我们的 `TMServiceClient` 来说，完全没有太大的影响。最终决定使用什么机制来访问远程公开的某个服务，唯一要做的，也就是为其提供 Spring Remoting 已经实现的各种不同的 `ProxyFactoryBean` 型的 Service Accessor 而已。**

**3. Caucho Hessian 和 Burlap（p653）**

> [!note] **Hessian 和 Burlap 分别采用二进制形式和 XML 文本形式进行数据传输过程中的序列化，而非采用标准的 Java 序列化机制。** 不过，这并不妨害二者的优秀表现。
> 实际上，**Caucho 已经为我们提供了通过 Hessian 和 Burlap 公开和访问相应远程服务的支持**，但是，**在我们使用 Spring 框架进行开发过程中，这些支持无法获取像依赖注入之类的服务** —— 比如，**Hessian 和 Burlap 需要为每一个需要公开的服务对象都提供对应的 Servlet 实现，显然，这些实现是无法获得依赖注入的好处的**。
> 所以，**Spring Remoting 通过 `DispatcherServlet` 统一了这片土地** —— **当 `HessianServiceExporter` 和 `BurlapServiceExporter` 以 `HttpRequestHandler` 的身份出现的时候，它们自然获得了 Spring 框架的各种服务。**

**代码清单 33-5：通过 Hessian / Burlap 公开服务（p654）**

```xml
<!-- # ...-servlet.xml -->
<bean name="/ttmServiceViaHessian"
      class="org.springframework.remoting.caucho.HessianServiceExporter">
    <property name="serviceInterface" value="...ITTMRateService"/>
    <property name="service"          ref="ttmRateService"/>
</bean>

<bean name="/ttmServiceViaBurlap"
      class="org.springframework.remoting.caucho.BurlapServiceExporter">
    <property name="serviceInterface" value="...ITTMRateService"/>
    <property name="service"          ref="ttmRateService"/>
</bean>
```

> [!note] 只要业务对象设计良好，本地调用自然没的说，**就是要去远程公开它，现在也只是添加相应的"外围设备"而已。**

**代码清单 33-6：通过 Hessian / Burlap 访问服务（p654-655）**

```xml
<!-- # client.xml -->
<bean id="ttmServiceViaBurlap"
      class="org.springframework.remoting.caucho.BurlapProxyFactoryBean">
    <property name="serviceUrl"
              value="http://yourhost:8080/application/remoting/ttmServiceViaBurlap"/>
    <property name="serviceInterface" value="...ITTMRateService"/>
</bean>

<bean id="ttmServiceViaHessian"
      class="org.springframework.remoting.caucho.HessianProxyFactoryBean">
    <property name="serviceUrl"
              value="http://yourhost:8080/application/remoting/ttmServiceViaHessian"/>
    <property name="serviceInterface" value="...ITTMRateService"/>
</bean>

<bean id="client" class="...TMServiceClient">
    <property name="ttmService" ref="ttmServiceViaHessian 或者 ttmServiceViaBurlap"/>
</bean>
```

> [!note] **客户端到底要通过什么样的方式来访问远程服务，看来只是简单的配置更改了。**
> 有关 Hessian、Burlap 和 Http Invoker 的更多特性，**比如安全验证之类，也可以通过相应 Service Exporter/Accessor 的配置项进行定义**。实际需要的时候，不妨直接查阅对应的 Javadoc 文档。

#### 33.3.3 基于 Web 服务的远程方案（p655）

> [!note] Spring Remoting 从最初就对 **JAX-RPC** 标准的 Web 服务提供支持。**随着 JAX-RPC 的后继者 JAX-WS 后浪推前浪之势，Spring 在 2.5 发布之后，又添加了对基于 JAX-WS 标准的 Web 服务的相应支持。但不管采用什么样的 Web 服务标准，在 Spring 中的访问风格基本都是一致的 —— 依然是抽象概念上的 Service Exporter 和 Service Accessor，只不过具体的实现细节不同而已。**

**1. 通过 Web 服务公开远程服务（p655）**

> [!warning] 如果说 Spring 为其他远程方案提供的 Service Exporter 和 Service Accessor 实现都是均衡发展的话，**那么它对 Web 服务的支持就有些"偏袒"的意味了** —— 在使用 Web 服务以远程方式公开本地服务方面，**Spring 并没有像其他远程方案那样为其提供完备的 Service Exporter 实现**，除了一个简单的 **`ServletEndpointSupport`** 可供我们驱使之外，标准的 Spring 框架内再没有相关的更多支持。出现这种状况的原因如下所述：

| 原因 | 说明 |
| --- | --- |
| **① 超出 Spring Remoting 的本意** | 要实现一套完备的 Web 服务开发框架需要付出很多的努力。**在 Spring Remoting 框架内实现一套完备的 Web 服务开发框架，显然已经超出了 Spring Remoting 只是希望提供轻量级远程方案的本意。** 不过，虽然不能将一套完备的 Web 服务开发框架直接放到 Spring 框架内发布（可能带来开发、管理和维护上的问题），**但是却完全可以使用 Spring 框架的理念单独在次一级的项目中开发一套 Web 服务框架 —— 属于 Spring 框架子项目的 Spring Web Services**（`http://static.springframework.org/spring-ws/site/`）**恰好就提供了这么一套 Web 服务开发框架** |
| **② 各家方式各异，难以统一** | 现在已经存在许多成熟的 Web 服务开发框架 —— 除了 Spring Web Services，还有 **Apache 的 Axis/Axis2**、**Codehaus 的 XFire**（`http://xfire.codehaus.org/`），以及现在合并了 XFire 和 Celtix 演化完成的 **Apache CXF**（`http://cxf.apache.org/`）项目。**但各种 Web 服务开发框架的实现，在公开具体服务的时候都有特定于自己的方式，所以，看来 Spring 框架在统一这一问题的处理方面确实也有些无能为力了** |

> [!note] 虽然 Spring 没有为以 Web 服务形式远程公开相应服务提供太多支持，**但我们通常可以使用相应 Web 服务开发框架提供的各种手段，尤其像 XFire 和 CXF，它们与 Spring 框架可以很好地集成**。我们不妨以 **CXF** 为例，看一下它是如何将本地业务对象以 Web 服务的形式公开出去的。
> **`org.springframework.remoting.jaxrpc.ServletEndpointSupport` 为我们实现 JAX-RPC 中 Servlet 类型的 Endpoint 提供了便利支持，可以让我们在实现类中获取 Spring 的 `ApplicationContext` 容器的支持。** 如果需要的话，可以扩展该类实现自己的 Servlet 类型 Endpoint。

```java
@WebService
public interface ITTMRateService {
    List<TTMRate> getTTMRatesByTradeDate(TradeDate tradeDate);
}
```

**代码清单 33-7：通过 CXF 公开 Web 服务的配置（p656）**

```xml
<!-- # server-config.xml -->
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:jaxws="http://cxf.apache.org/jaxws"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans-2.5.xsd
           http://cxf.apache.org/jaxws http://cxf.apache.org/schemas/jaxws.xsd">

    <import resource="classpath:META-INF/cxf/cxf.xml"/>
    <import resource="classpath:META-INF/cxf/cxf-extension-soap.xml"/>
    <import resource="classpath:META-INF/cxf/cxf-servlet.xml"/>

    <jaxws:endpoint id="ttmServiceViaCXF" address="/ttmServiceViaCXF"
                    implementor="#ttmRateService"/>

    <bean id="ttmRateService" class="...service.MockTTMRateService"/>
</beans>
```

> [!note] **`<jaxws:endpoint>` 背后是 `JaxWsServerFactoryBean` 在支撑，`JaxWsServerFactoryBean` 在这里实际上就是我们的 Service Exporter** —— 所以，**CXF 从总体理念上都是与 Spring 的 Remoting 理念保持着步调一致的。**

> [!warning] 注意（p656）
> 实际上，要让我们的 `ITTMRateService` 真正以 Web 服务公开出去，我们还有部分细节需要处理 —— **按照 CXF 的配置要求，如果要通过 HTTP 形式将当前服务公开出去的话，我们需要向 `web.xml` 添加 `CXFServlet` 相关定义，并让 Spring 的 `ContextLoaderListener` 加载我们上面的 `ApplicationContext` 配置文件**。具体细节请参考 CXF 配置文档。
> 另外，**我们的 `TradeDate` 和 `TTMRate` 都需要做相应改动，以满足相应的要求**（该做哪些手脚，请参考 JAX-WS 规范文档，这跟 Spring 无关）。**`<jaxws:endpoint>` 的 `implementor` 属性通常指定实现类；如果要引用现有的 bean 定义的话，则加 `#` 前缀**（我们恰好就是这么做的）。

**2. 通过 Web 服务访问远程服务（p656）**

要访问刚才通过 CXF 公开出来的 Web 服务，**最直接的方式就是使用 CXF 同时提供的 Service Accessor 实现，即 `org.apache.cxf.jaxws.JaxWsProxyFactoryBean`**，而且，在 CXF 提供了自定义命名空间的情况下，我们可以很容易地在客户端的 `ApplicationContext` 配置文件中添加该 Service Accessor 的定义并使用。

**代码清单 33-8：通过 CXF 访问 Web 服务配置代码示例（p657）**

```xml
<!-- # client.xml -->
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:jaxws="http://cxf.apache.org/jaxws"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans-2.5.xsd
           http://cxf.apache.org/jaxws http://cxf.apache.org/schemas/jaxws.xsd">

    <import resource="classpath:META-INF/cxf/cxf.xml"/>
    <import resource="classpath:META-INF/cxf/cxf-extension-soap.xml"/>
    <import resource="classpath:META-INF/cxf/cxf-servlet.xml"/>

    <bean id="client" class="...TMServiceClient">
        <property name="ttmService" ref="ttmServiceViaCXF"/>
    </bean>

    <jaxws:client id="ttmServiceViaCXF"
                  address="http://yourhost:8080/application/cxf/ttmServiceViaCXF"
                  serviceClass="...ITTMRateService"/>
</beans>
```

> [!note] 我想，`<jaxws:client>` 背后的奥秘现在看来应该不难理解吧？

**表 33-1：Spring 为 Web 服务提供的 Service Accessor 实现（p657）**

| WS 类型 | Service Accessor |
| --- | --- |
| **JAX-RPC** | `org.springframework.remoting.jaxrpc.LocalJaxRpcServiceFactoryBean`<br/>`org.springframework.remoting.jaxrpc.JaxRpcPortProxyFactoryBean` |
| **JAX-WS** | `org.springframework.remoting.jaxws.LocalJaxWsServiceFactoryBean`<br/>`org.springframework.remoting.jaxws.JaxWsPortProxyFactoryBean` |

**代码清单 33-9：使用 `JaxWsPortProxyFactoryBean` 访问同一服务（p657）**

```xml
<bean id="client" class="...TMServiceClient">
    <property name="ttmService" ref="ttmServiceViaCXF"/>
</bean>

<bean id="ttmServiceViaCXF"
      class="org.springframework.remoting.jaxws.JaxWsPortProxyFactoryBean">
    <property name="serviceInterface"  value="...ITTMRateService"/>
    <property name="wsdlDocumentUrl"
              value="http://localhost:8080/simplefx/cxf/ttmServiceViaCXF?WSDL"/>
    <property name="namespaceUri"      value="http://service.simplefx.spring21.cn/"/>
    <property name="serviceName"       value="MockTTMRateServiceService"/>
    <property name="portName"          value="MockTTMRateServicePort"/>
</bean>
```

> [!note] **`JaxWsPortProxyFactoryBean` 定义的各种属性，比如 `namespaceUri`、`serviceName` 和 `portName` 分别对应 WSDL 文件中的 `targetNamespace`、服务名称以及端口名称。** 我想，通过 `wsdlDocumentUrl` 访问到 WSDL 文件之后，这些信息不难找到（代码清单 33-9 中是我的本地应用对应的各种属性值）。

> [!tip] 俗话说得好，"功夫在诗外"
> 要发挥 Spring Remoting 提供的这些 Web 服务相关的 Service Accessor 实现类的功效，**除了参考相应的 Javadoc 之外，我想，我们不得不首先去理解 JAX-RPC 和 JAX-WS 以及其他 Web 服务规范吧？**
> **目前为止，我们说的其实都是一个问题，那就是 —— 不管我们使用的 Service Accessor 实现类怎么变换，客户端调用代码却可以"我自岿然不动"，唯一变动的只是简单的配置变换而已。我想，Spring Remoting 的 Service Accessor 的魅力就在这里。**
> 所以，**如果某些情况下，Spring Remoting 没有为我们提供相应的 Service Accessor 实现的话，就算我们"依葫芦画瓢"开发一个也不是什么难事吧？** 当然，如果大多数远程方案都能够像 CXF 那样事先提供现成的 Service Accessor 实现类，那就实在太好了。

#### 33.3.4 基于 JMS 的远程方案（p658）

> [!note] 要说 Spring 中基于 JMS 的远程方案，那一定要提到 **Codehaus 的 Lingo**（`http://lingo.codehaus.org/Home`）。**早在 Spring 2.5 发布了对基于 JMS 的远程方案的官方支持之前，Lingo 就已经活跃在战斗第一线了。** Lingo 的远程消息架构完全遵循 Spring Remoting 的 Service Exporter 和 Service Accessor 统一实现风格，而且提供了对各种远程消息模式的支持。**即使是在 Spring 2.5 引入了官方标准 JMS 远程方案之后，Lingo 依然是值得我们关注的** —— 当然，既然我们主要关注的是 Spring Remoting 标准方案，下面我们还是要围绕着 Spring Remoting 提供的基于 JMS 远程方案进行阐述。
> **Lingo 拥有许多 Spring Remoting 标准 JMS 远程方案所没有的特性。** 如果 Spring Remoting 提供的标准 JMS 远程方案无法满足我们的当前场景需求，不妨转而拜访 Lingo 试试。

**1. 基于 JMS 的远程方案实现分析（p658）**

> [!note] 在我们已经了解了 Spring 对 JMS 的集成相关内容之后，要理解 Spring Remoting 提供的基于 JMS 的远程方案也就要简单多了。我们开门见山吧！
> 在 JMS 场景中，两个不同的对象或者组件需要相互通信，基本上都是通过指定的 `Destination` 作为"桥梁"。在同步场景中，客户端对象发送消息到指定的 `Destination`，服务端对象即可从同样的 `Destination` 中接收客户端发送的消息进行处理。**如果处理需要返回结果，那么服务端对象通常将结果以 JMS 消息的形式发送到请求消息的 `JMSReplyTo` 指定的 `Destination` 中。** 这样，客户端即可从其当初为请求消息设置的 `JMSReplyTo` 对应的 `Destination` 中获取处理结果消息。
> **实际上，Spring Remoting 提供的基于 JMS 的远程方案运作方式与此基本相同，只不过，发送的消息形式是固定的** —— 在通常的同步场景中，我们或许可以发送任何希望的消息类型，**而在 Spring Remoting 的基于 JMS 的远程方案中，我们发送的消息类型为对应 `RemoteInvocation` 类型的 `ObjectMessage`。**

**完整流程（p658-659）**

| 步骤 | 说明 |
| --- | --- |
| **①** | 在客户端通过指定的服务接口调用相应的业务方法之后，对应的 Service Accessor 将通过 **`MethodInterceptor`** 对服务接口上的业务方法调用进行拦截 |
| **②** | 然后将调用信息（通常是方法名和相应的方法参数）以 **`RemoteInvocation`** 进行封装，并创建为 **`ObjectMessage`** 以发送 |
| **③** | **但是，发送请求消息之前，Service Accessor 有一件事情要做，那就是创建一个 `Temporary Queue` 以作为调用结果返回的 `Destination`。`Temporary Queue` 创建之后，把它设置为要发送的 `ObjectMessage` 的 `JMSReplyTo` 就可以开始发送了** |
| **④** | 公开远程服务的 Service Exporter 将从与 Service Accessor 发送消息使用的**同一个 `Destination`** 中接收请求消息，然后对实际消息类型为 `RemoteInvocation` 的 `ObjectMessage` 进行**解码**，提取 `RemoteInvocation` 中的调用信息，并**通过反射调用本地业务对象对应的业务方法** |
| **⑤** | 在调用完成之后，Service Exporter 将同样对调用结果进行封装（封装为 **`RemoteInvocationResult`**） |
| **⑥** | 最后，Service Exporter 会将封装后的调用结果消息发送到请求消息的 `JMSReplyTo` 指定的 `Destination`（我们在发送消息的时候已经创建它了） |
| **⑦** | 在 Service Accessor **以同步的形式**从其最初创建的 `Temporary Queue` 中接收到调用结果消息之后，即可把消息解码然后返回给客户端调用对象 —— 至此，整个过程即告完成 |

> [!info] 建议复习原书图表：第 659 页 - 图 33-7 JMS Remoting 方案实现原理示意图
> 核心结论：**图 33-7 所展示的情景跟我们使用 Temporary Queue 完成 JMS 同步消息发送和接收的结构图（图 29-4）没有什么差别** —— 远程调用 = JMS 同步请求/响应 + 固定消息类型（`RemoteInvocation` / `RemoteInvocationResult`）。

**2. 通过 JMS 公开和访问远程服务（p659）**

**共用基础设施（两端都要用）**

```xml
<!-- # jms-remoting-common.xml -->
<util:properties id="jndiEnv" location="classpath:jndi.properties"/>

<jee:jndi-lookup id="connectionFactory" jndi-name="ConnectionFactory"
                 environment-ref="jndiEnv"/>

<jee:jndi-lookup id="remotingQueue" jndi-name="dynamicQueues/remoting"
                 environment-ref="jndiEnv"/>
```

> [!note] 我们这里依然使用 **ActiveMQ**，但并不是必要的，你也可以选择其他的 JMS Provider 实现，这完全要根据实际情况来决定。

**代码清单 33-10：通过 `JmsInvokerServiceExporter` 公开 `ITTMRateService`（p659-660）**

```xml
<!-- # server.xml -->
<bean id="ttmRateService" class="...MockTTMRateService"/>

<bean id="ttmServiceExporter"
      class="org.springframework.jms.remoting.JmsInvokerServiceExporter">
    <property name="serviceInterface" value="...ITTMRateService"/>
    <property name="service"          ref="ttmRateService"/>
</bean>

<bean class="org.springframework.jms.listener.DefaultMessageListenerContainer">
    <property name="connectionFactory"   ref="connectionFactory"/>
    <property name="destination"         ref="remotingQueue"/>
    <property name="concurrentConsumers" value="3"/>
    <property name="messageListener"     ref="ttmServiceExporter"/>
</bean>
```

> [!note] **在基于 JMS 的远程方案中，对应的 Service Exporter 实现是 `org.springframework.jms.remoting.JmsInvokerServiceExporter`。它实际上是一个消息驱动 POJO —— 因为它实现了 `SessionAwareMessageListener` 接口**（希望你还记得它与 `MessageListener` 的区别）。所以，**要使用 `JmsInvokerServiceExporter` 公开 `ITTMRateService` 服务，看来只需要将它挂接到相应的 `MessageListenerContainer` 就好。**
> 现在，`JmsInvokerServiceExporter` 可以迎接任何对 `ITTMRateService` 的调用请求了！

> [!warning] ⚠️ 原书作者实测的坑（p660）
> **我们使用通常的 bean 定义形式来使用 `DefaultMessageListenerContainer` 或者 `SimpleMessageListenerContainer`，而没有使用新添加的 `jms` 命名空间下的 `<jms:listener-container>` + `<jms:listener>`。**
> **因为这会导致服务端接收不到调用消息 —— 具体原因我也不清楚，猜测可能是 `<jms:listener-container>` + `<jms:listener>` 的 handler 有部分细节没有处理造成的。**

**代码清单 33-11：访问基于 JMS 的远程服务（p660）**

```xml
<!-- # client.xml -->
<bean id="client" class="...TMServiceClient">
    <property name="ttmService" ref="ttmServiceViaJms"/>
</bean>

<bean id="ttmServiceViaJms"
      class="org.springframework.jms.remoting.JmsInvokerProxyFactoryBean">
    <property name="serviceInterface"  value="...ITTMRateService"/>
    <property name="connectionFactory" ref="connectionFactory"/>
    <property name="queue"             ref="remotingQueue"/>
</bean>
```

> [!note] 若要访问基于 JMS 的远程服务，我们使用的 Service Accessor 实现类为 **`org.springframework.jms.remoting.JmsInvokerProxyFactoryBean`** —— 它既然要发送消息到指定的 `Destination`，自然需要一些必要的装备设置。
> **虽然我们数次更换了 `TMServiceClient` 所使用的 `ITTMRateService`，但"可怜却又如此舒服"的 `TMServiceClient` 依然对于自己使用的 `ITTMRateService` 实现类在哪里是浑然未知 —— 幸哉！**

### 33.4 扩展 Spring Remoting（p660）

> [!note] 通常情况下，Spring Remoting 提供的各种 Service Accessor 以及 Service Exporter 实现类已经可以满足我们大部分的应用场景需要。**即使默认设置不能满足需要，通过各 Service Accessor 和 Service Exporter 的相应属性设置也可以进一步定制它们的行为**。但不可否认的是，总会有特殊的需求场景出现。这时，**我们可以考虑引入自定义的 `RemoteInvocationFactory` 和 `RemoteInvocationExecutor` 来扩展 Spring Remoting 的相应远程方案。**

> [!abstract] "一个中心，两个基本点"（p661）
> **Spring Remoting 提供的基于 RMI、HTTP Invoker 和 JMS 的远程方案建立在几乎相同的实现结构上。用一句话来总结的话，整个实现结构就是"一个中心，两个基本点"** —— 即以 **`RemoteInvocation`** 为中心，以 **`RemoteInvocationFactory`** 和 **`RemoteInvocationExecutor`** 为两个基本点（图 33-8）。

**代码清单 33-12：`RemoteInvocation` 实现代码片段摘录（p661）**

```java
public class RemoteInvocation implements Serializable {
    private String    methodName;
    private Class[]   parameterTypes;
    private Object[]  arguments;
    private Map       attributes;   // ***这里是我们的扩展点***

    // 构造方法定义……

    public void addAttribute(String key, Serializable value) throws IllegalStateException {
        if (this.attributes == null) {
            this.attributes = new HashMap();
        }
        if (this.attributes.containsKey(key)) {
            throw new IllegalStateException("There is already an attribute with key " + key + " bound");
        }
        this.attributes.put(key, value);
    }

    public Object invoke(Object targetObject) throws NoSuchMethodException,
            IllegalAccessException, InvocationTargetException {
        Method method = targetObject.getClass().getMethod(this.methodName, this.parameterTypes);
        return method.invoke(targetObject, this.arguments);
    }
}
```

> [!note] **`RemoteInvocation` 是整个实现结构的核心，它实际上就是一个数据对象，封装了远程调用上下文信息。**
> **大多数情况下，`RemoteInvocation` 传输的远程调用上下文只包括前面三项信息**，即调用的方法名称（`methodName`）、调用的方法的参数类型（`parameterTypes`）以及调用的方法的参数值（`arguments`）。**但是，我们可以通过 `RemoteInvocation` 的 `attributes` 属性添加更多自定义的调用信息 —— 而这也正是我们可以使用的扩展点。**

**两个基本点之一：`RemoteInvocationFactory`（p662）**

```java
public interface RemoteInvocationFactory {
    RemoteInvocation createRemoteInvocation(MethodInvocation methodInvocation);
}
```

> [!note] 在基于 RMI、Http Invoker 和 JMS 的远程方案对应的 Service Accessor 通过相应的 `MethodInterceptor` 拦截到对远程对象的方法调用之后，**这些 Service Accessor 会把"将调用信息封装为 `RemoteInvocation`"这样的工作交给相应的 `RemoteInvocationFactory` 去做**，因为这是 `RemoteInvocationFactory` 的主要职责。
> **Spring Remoting 为 `RemoteInvocationFactory` 只提供了一个默认实现类 `DefaultRemoteInvocationFactory`。** 该类的行为只从 `createRemoteInvocation(MethodInvocation)` 方法的 `MethodInvocation` 参数中**抽取必要的方法名、方法参数类型和方法参数值信息**，然后把这些信息添加到 `RemoteInvocation` 并返回。
> **显然，如果我们想要 `RemoteInvocation` 携带更多信息，那么 `DefaultRemoteInvocationFactory` 看来是帮不上什么忙了，只能是自定义一个 `RemoteInvocationFactory` 实现。**

**两个基本点之二：`RemoteInvocationExecutor`（p662）**

> [!note] `RemoteInvocationFactory` 将远程调用信息以 `RemoteInvocation` 的形式返回给相应的 Service Accessor 之后，Service Accessor 就可以将 `RemoteInvocation` 对象发送给相应的 Service Exporter 进行处理了。**对应 RMI、HTTP Invoker 和 JMS 的 Service Exporter 实现接收到 `RemoteInvocation` 形式的远程调用信息之后，会将"根据 `RemoteInvocation` 封装的调用信息调用相应业务方法"的工作转交给一个 `RemoteInvocationExecutor`** —— 现在，"两个基本点"全部到齐了！
> `RemoteInvocationExecutor` 将根据 `RemoteInvocation` 的调用信息，调用指定的业务对象上对应的业务方法。**最直接的实现当然是通过反射进行调用，而这也正是 `RemoteInvocationExecutor` 的默认实现类 `DefaultRemoteInvocationExecutor` 所做的。** 只不过，**`DefaultRemoteInvocationExecutor` 更懒，它直接把调用委派给了 `RemoteInvocation` 本身** —— `RemoteInvocation` 定义的唯一行为 `invoke(Object)` 恰好就是为 `RemoteInvocationExecutor` 准备的。
>
> **在自定义的 `RemoteInvocationFactory` 向 `RemoteInvocation` 中添加了方法名、方法参数类型和方法参数值之外的调用信息之后，`DefaultRemoteInvocationExecutor` 的默认行为看来是将无视这些信息了。所以相对的，如果我们提供了自定义的 `RemoteInvocationFactory`，为了它提供的"多余"信息能够有人关注，那么也同时提供一个自定义的 `RemoteInvocationExecutor` 实现吧！**

**装配方式（p662-663）**

```java
// Service Accessor 侧
setRemoteInvocationFactory(RemoteInvocationFactory);
// Service Exporter 侧
setRemoteInvocationExecutor(RemoteInvocationExecutor);
```

> [!tip] 典型应用场景（p663）
> 通过自定义 `RemoteInvocationFactory` / `RemoteInvocationExecutor` 来扩展 Spring Remoting 的整个过程就是这样。至于你要如何发挥它的作用，完全由你决定。**最可能想到的可能就是将客户端的某些验证信息添加到 `RemoteInvocation`，然后在远程服务端由相应的 `RemoteInvocationExecutor` 对这些信息进行处理，以决定相应服务的具体调用策略。** 至于更多的扩展场景，不妨放开你的思绪，让它尽情地飞翔吧！

> [!warning] 适用范围（p663）
> **基于自定义 `RemoteInvocationFactory` / `RemoteInvocationExecutor` 的扩展方案，只适合于 Spring Remoting 提供的基于 RMI、HTTP Invoker 和 JMS 的远程方案。**
> **至于像基于 Hessian/Burlap 和 Web 服务的远程方案，因为它们有自己的传输机制和处理方式，要扩展它们，更多可能需要通过继承并覆写相应处理方法的方式进行。** 这当然要具体情况具体分析 —— **如果能够通过外围设施，比如 AOP，就能够解决相应问题的话，最好的扩展策略当然就是不扩展。**

### 33.5 Spring Remoting 之扩展篇（p663）

#### 33.5.1 拉开 JMX 演出的序幕（p663）

> [!question] 引子：IoC 容器启动慢
> 在使用 Spring 进行应用开发的过程中，尤其是 **Standalone** 形式的应用程序，**随着系统中类定义的增长，IoC 容器启动速度将变得越来越慢**。虽然 Spring 2.5 发布之后对容器的启动性能进行了优化，使得这一时间消耗进一步减少，但某些场景下，这一问题仍然值得关注并加以解决。

**为了加快 IoC 容器的启动时间，我们可以像下面这样做：**

| 做法 | 说明 |
| --- | --- |
| **① 精简每次启动所需要加载的 bean 定义** | 比如在测试场景中，如果只用到一两个相关 bean 定义，那么只加载那些必须的 bean 定义即可。**当然，这需要事先对 bean 定义的管理进行细分，以良好的组织结构对系统中所有的 bean 定义进行管理** |
| **② 延迟加载相关的 bean 定义** | **默认情况下，`ApplicationContext` 会在容器启动的时候将所有的 bean 都实例化，这是造成容器启动慢的一个原因。** 那么我们就可以尝试改变 `ApplicationContext` 的默认行为，让某些 bean 定义的实例化过程延后，甚至让所有的 bean 定义都延迟加载 —— **通过 `<bean>` 的 `lazy-init` 或者 `<beans>` 的 `default-lazy-init` 属性，我们可以达到这种目的** |

> [!note] 除了像这些方法那样从容器本身的特性进行考虑以改进启动速度，**我们还可以从其他方面进行考虑** —— 下面就是我曾经考虑的一种方式：
> **FX 系统中的 Rollover 需要在特定的时间点关闭市场终止交易，对系统状态进行调整。Rollover 完成之后，再开启市场，让用户可以继续进行外汇交易。如果规定的关闭市场时间是 6:10，那么 6:11 分才关闭市场应该是不可容忍的。**
> 在这一前提下，我希望对 Rollover 程序做出改进，避免 Spring 的 IoC 容器启动时间过长进而导致市场关闭时间的延迟。**我们的设想是这样的 —— 既然每次启动应用程序都要有容器启动上的损耗，我们就避免频繁启动，让整个 Rollover 应用程序以某种服务的形式存在。当需要关闭市场或者开启市场的时候，只需要运营人员通过某种远程机制将关闭和开启市场的请求发送给 Rollover 处理。**
> **大略上来说，如果远程调用上的时间损耗能够小于容器启动上的时间损耗，那么我们显然就赚到了。**

> [!abstract] 为什么这次不选 Spring Remoting？
> 我们已经了解了 Spring Remoting 提供的各种远程方案，**但这次不打算使用它们**（虽然它们也可以实现这一需求），**因为我们认为这更贴近于对系统进行管理的场景，所以，JMX（Java Management Extension）将成为我们最终的选择。**
> **JMX 为我们对系统中的各种资源进行管理提供了统一的框架支持。** 随着各个产品对 JMX 的广泛应用，JMX 正越来越受人瞩目 —— **如果你还在以被动的形式去管理应用程序以及相应资源，那么现在该是借助于 JMX 转向主动防御的时候了。**
> 在你初步或者熟知 JMX 之后，希望你一鼓作气，接着踏上 Spring 中 JMX 相关旅程 —— **你会发现 Spring 为 JMX 开发带来的各种便利，同时也会发现许多似曾相识的身影，尤其是当 JSR 160（JMX Remote API）相关的内容浮出水面的时候，Spring Remoting 中的相关理念更应该跃入你的脑海。**

> [!quote] 作者的话
> 遗憾的是，我不能继续陪各位踏上后继的旅程。"革命尚未成功，诸位仍需努力" —— **尝试着自己去挖掘 Spring 中的各种"宝藏"，或许你能够发现更多。希望你在完成 Spring 的 JMX 之旅之后，能够为我们的"容器启动慢"这一问题给出一个完美的解决答案。**

#### 33.5.2 Spring 3.0 展望（p664）

现有的 Spring Remoting 框架将随着技术和理念的发展而发展。在这一前提下，我们可以设想：

| 设想 | 内容 |
| --- | --- |
| **REST 形式的远程调用** | **既然 Spring 3.0 将为 Spring MVC 添加 REST 支持，那么基于 REST 形式的远程调用是否也应该被给予足够重视呢？** |
| **Web 服务的轻量化** | **Web 服务（Web Service）的开发将越来越向着更轻量级的方向发展** —— 如果现有的基础装备不够完善，那我们将继续完善这些现有的基础装备；如果有新的理念出现，我们将奋起直追，添加相应的支持 |

> [!note] **实际上，Spring 3.0 也是要这么做的。**
> **Spring 3.0 将在推出针对 Spring MVC 的 REST 支持的同时，也将隆重推出 REST 服务访问的客户端支持，也就是 `RestTemplate`。**
> 我可以把 `RestTemplate` 放到数据访问部分，因为它确实也可以属于那一类；我同样也可以把它放在 Spring MVC 部分进行说明，因为它跟 REST 息息相关；**但合计来合计去，还是放在 Remoting 部分提到它合适一些，虽然它本身孤零零的，并不太符合 Remoting 框架的基本架构。**
> 不过，把 `RestTemplate` 和 Spring Remoting 中对 Web 服务的支持进行对比，**多少还是有相似性的（它们都侧重于客户端访问支持）。**
> **从 `RestTemplate` 的名字也能猜到，它又是一个"模板方法模式"在 Spring 框架中的经典范例** —— 至于实现细节，我想就不用赘述了吧？如果你对如何使用它很感兴趣，那倒是可以参考一下 Spring 团队的博客：`http://blog.springsource.com/2009/03/27/rest-in-spring-3-resttemplate/`，其中对 `RestTemplate` 的使用进行了详细的介绍。

> [!note] 在 Web 服务开发过程中，经常需要进行数据的**编组和解组**。要实现这一目的，我们有多种选择，比如 **JAXB、Castor、XStream** 等。**Spring 3.0 中将提供一个抽象层 OXM（Object/XML Mapping）用来屏蔽这些不同解决方案之间的差异性** —— 这将是一套全新的 API，大家可以拭目以待哦！

> [!quote] 结语（p665）
> **这个世界上好像没有什么是不变的，唯一不变的是时间，但我们不能去跟时间抗衡。既然变化是不可避免的，那就让我们拥抱变化，拥抱新的 Spring 吧！**

> [!question] 第 33 章自测
> 1. 为什么说"不要分布你的对象"？引入分布式的两类动因分别是什么？Spring 对 EJB 的真实态度是什么？
> 2. `Service Exporter` 与 `Service Accessor` 各自的职责？在通用 Remoting 模式中它们通常叫什么？Spring 的 Accessor 更确切地说属于什么？
> 3. Spring Remoting 的远程访问异常体系为什么要设计成 unchecked？
> 4. RMI 经典方式对业务接口有哪两条强制要求？RMI Invoker 如何解除？带来什么访问限制？
> 5. 三种基于 HTTP 的远程方案各自用什么序列化？它们的 Exporter 都实现了哪个接口？
> 6. Spring 为什么没有为 Web 服务提供完备的 Exporter？
> 7. 基于 JMS 的 Remoting：请求/响应分别封装成什么对象？返回地址用什么机制？
> 8. "一个中心，两个基本点"指什么？扩展点在哪里？适用于哪些远程方案？

---

## 复习检查清单

> [!question] 第一部分（Spring 的 IoC 容器）
> 1. 你能说出 `BeanFactory` 与 `ApplicationContext` 的定位差异，以及后者额外提供的四大特性吗？
> 2. IoC Service Provider 的三种依赖注入方式各自的适用场景？为什么说"构造器注入 + Setter 注入"常常组合使用？
> 3. `BeanDefinition` 在容器里究竟扮演什么角色？`BeanDefinitionRegistry` 与 `BeanFactory` 为何要一分为二？
> 4. bean 的 `scope`（`singleton` / `prototype` / `request` / `session` / `globalSession`）各自的语义与陷阱？
> 5. bean 的完整生命周期：从 `BeanDefinition` 到 `getBean()` 返回，中间经过了哪些扩展点（`BeanFactoryPostProcessor`、`BeanPostProcessor`、`InstantiationAwareBeanPostProcessor`、`InitializingBean`、`init-method`、`DisposableBean`、`destroy-method` 等）？
> 6. `<lookup-method>` 与 `FactoryBean`、`ObjectFactoryCreatingFactoryBean`、`ServiceLocatorFactoryBean` 分别是如何解决"单例依赖原型"问题的？

> [!question] 第二部分 · 第三部分（Spring AOP）
> 7. `Joinpoint`、`Pointcut`、`Advice`、`Aspect`、`Weaving`、`Target`、`Introduction` 这几个术语，你能各用一句话讲清楚吗？
> 8. Spring AOP **只支持方法执行（Method Execution）类型的 Joinpoint**，这是由什么决定的？
> 9. `Pointcut` 表达式里 `execution` / `within` / `this` / `target` / `args` / `@annotation` 各自匹配什么？`*` 与 `..` 的区别？
> 10. `Advisor` 与 `Aspect` 的关系？`Ordered` 接口里数值大小与优先级的关系？
> 11. `ProxyFactory`、`ProxyFactoryBean`、`AspectJProxyFactory`、`AutoProxyCreator` 分别在什么场景下使用？
> 12. `TargetSource` 有什么用？`HotSwappableTargetSource` 能解决什么问题？
> 13. `@AspectJ` 与 Schema-based AOP（`<aop:config>`）的配置风格差异？Spring 只是"借用"了 AspectJ 的什么？
> 14. **嵌套调用无法被拦截**的原因是什么？`AopContext.currentProxy()` 与 `exposeProxy` 如何破局？代价是什么？⚠️ 高频考点

> [!question] 第四部分（数据访问）
> 15. `DataAccessException` 体系为什么设计成 unchecked？它如何做到"屏蔽不同持久化技术的异常差异"？
> 16. `JdbcTemplate` 如何用"模板方法 + Callback"消除样板代码？`DataSourceUtils` 解决了什么关键问题？为什么不直接用 `DataSource#getConnection()`？
> 17. `SQLExceptionTranslator` 的查找顺序？`sql-error-codes.xml` 是什么？
> 18. `NamedParameterJdbcTemplate` / `SimpleJdbcTemplate` 各自解决什么痛点？
> 19. 多数据源切换：`AbstractRoutingDataSource` + `ThreadLocal` 的实现套路是什么？两种组合模式（"主权独立"与"合纵连横"）各自的取舍？
> 20. LOB 处理为什么要 `LobHandler` + `LobCreator`？

> [!question] 第五部分（事务管理）⚠️ 最核心
> 21. ACID 四个特性各指什么？四种隔离级别分别解决什么问题？脏读 / 不可重复读 / 幻读的区别？
> 22. 全局事务与本地事务的区别？2PC 的过程？
> 23. `PlatformTransactionManager` / `TransactionDefinition` / `TransactionStatus` 三剑客各自的职责？
> 24. **7 种传播行为**你能背出来吗？`REQUIRES_NEW` 与 `NESTED` 的本质区别是什么？（一个挂起外层、同级别；一个寄生于外层、靠 Savepoint）
> 25. 事务资源为什么要绑定到线程（`ThreadLocal`）？为什么必须用 `DataSourceUtils` / `SessionFactoryUtils` 获取资源？
> 26. `TransactionSynchronizationManager` 与 `TransactionSynchronization` 能让我们做什么？
> 27. 编程式事务：`TransactionTemplate` + `TransactionCallback` 的写法？抛异常、调用 `setRollbackOnly()`、`setRollbackOnly` 之外的回滚方式有哪些？
> 28. 声明式事务的 4 种 XML 配置方式 + `@Transactional` 注解方式，各自的适用场合？
> 29. **`@Transactional` 标注在接口上还是实现类上？为什么？**（CGLIB 与 JDK 动态代理的差异）⚠️ 高频考点

> [!question] 第六部分（Spring Web MVC）
> 30. 从 Servlet → JSP → JSP Model 1/2 → MVC → Web MVC 的演化脉络？Pull vs Push 的区别？
> 31. `DispatcherServlet` 的完整处理流程？`HandlerMapping` → `HandlerAdapter` → `Handler` → `ModelAndView` → `ViewResolver` → `View` 各环节职责？
> 32. ROOT `WebApplicationContext` 与 `DispatcherServlet` 的 `WebApplicationContext` 的父子关系？`ContextLoaderListener` 与 `contextConfigLocation` 的作用？
> 33. 哪些 bean 的 **名称是固定**的（`multipartResolver`、`localeResolver`、`themeResolver`），哪些是**按类型**查找的（`HandlerMapping`、`HandlerAdapter`、`ViewResolver`、`HandlerExceptionResolver`）？⚠️ 易混
> 34. `SimpleFormController` 的"表单显示"与"表单提交"两条流程各自经过哪些回调方法？（`formBackingObject` / `initBinder` / `referenceData` / `onBindAndValidate` / `doSubmitAction` 等）
> 35. `Validator` 的 `reject` 与 `rejectValue` 的区别？`pushNestedPath` 解决什么问题？
> 36. `ViewResolver` 链：为什么**不能**给 `InternalResourceViewResolver`（以及其它 `UrlBasedViewResolver` 子类）过高优先级？
> 37. 基于注解的 Controller：为什么必须标 `@Controller`？请求处理方法支持哪些特殊参数类型？返回值只允许哪 4 种？`BindingResult` 的声明位置有什么限制？
> 38. Convention Over Configuration：`ControllerClassNameHandlerMapping` 的映射约定？`ModelAndView` 默认 key 生成规则？视图名缺失时由谁补位？

> [!question] 第七部分（J2EE 服务集成）
> 39. `JndiTemplate` / `JndiObjectFactoryBean` 各自的定位？后者的 `cache=false` 时为什么必须指定 `proxyInterfaces`？
> 40. `JmsTemplate` 的三类模板方法？三种 `MessageListenerContainer` 的实现原理差异？最常用哪个，为什么？
> 41. 消息驱动 POJO 的"三顶帽子"？`MessageListenerAdapter` 的默认处理方法名是什么？
> 42. Spring 的 Mail 抽象层两个层次？发送富文本/带附件邮件的最常用三件套是什么？
> 43. `TaskExecutor` 与 `Executor` 的关系？列举 4 种以上实现及其执行策略差异？
> 44. Spring Remoting 的 `Service Exporter` / `Service Accessor` 各自的职责？"一个中心，两个基本点"指什么？

## 相关笔记

- **IoC容器** —— `BeanFactory` / `ApplicationContext` / `BeanDefinition` / 依赖注入三种方式
- **AOP** —— `Joinpoint` / `Pointcut` / `Advice` / `Aspect` / 织入与代理机制
- **事务管理** —— ACID、隔离级别、7 种传播行为、声明式事务
- **Spring MVC** —— `DispatcherServlet` / `HandlerMapping` / `Controller` / `ModelAndView` / `ViewResolver` / `View`
- **JdbcTemplate** —— 模板方法 + Callback、`DataSourceUtils`、`SQLExceptionTranslator`
- **ThreadLocal** —— 事务资源绑定、多数据源路由、4 种典型使用场景
- **JTA** —— `UserTransaction` / `XAResource` / `Xid` / 2PC 与应用服务器协调
- [[JMS]] —— `JmsTemplate` / `MessageListenerContainer` / 消息驱动 POJO
- **JNDI** —— API/SPI 双层架构、受管理对象、"隔离层"价值
- [[Quartz]] —— `Job` / `JobDetail` / `Trigger` / `Scheduler` 四角色
- **Spring Remoting** —— `Service Exporter` / `Service Accessor`、`RemoteInvocation`
- [[设计模式]] —— 模板方法模式（贯穿全书的 API 封装套路）、策略模式、适配器模式、装饰器模式、责任链模式

> [!tip] 复习建议
> 全书最值得反复回看的章节：**第 17～21 章（事务管理）**、**第 7～12 章（AOP）**、**第 23～26 章（Spring Web MVC）**。
> 全书最值得记住的一句话：**"模板方法模式 + 回调接口"是 Spring 封装一切底层 API（JDBC / JNDI / JMS / JavaMail / RestTemplate）的统一套路。**

