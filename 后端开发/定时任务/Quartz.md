---
title: "Quartz"
source: "69b0bbd8e63e054d.txt"
author: ""
tags:
  - 后端开发
  - 定时任务
  - Quartz
  - 任务调度
  - Cron
  - Spring
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 58104
---

# Quartz

> [!abstract] 全文主线
> [[Quartz]] 对任务调度做了三层抽象：**Job（做什么）+ Trigger（什么时候做）+ Scheduler（容器）**，其中 `JobDetail` 是 Job 的**定义实例**（注册到 Scheduler 的是 JobDetail 而不是 Job 类）。
> 本文按原文 `13.2 快速进阶 → 13.2.x 各专题 → 13.3 在 Spring 中使用 Quartz` 展开：核心概念 → `SimpleTrigger` / `CronTrigger` / `NthIncludedDayTrigger` → `Calendar` 排除区间 → `JobStore`（RAM / JDBC，**12 张表**）→ 三类监听器 → 插件机制 → RMI 远程调度 → J2EE 容器集成 → **集群**（靠数据库表感知 + 检入机制）→ 使用技巧 → `quartz.properties` / `quartz_jobs.xml` → **Spring** 的 `JobDetailBean` / `MethodInvokingJobDetailFactoryBean` / `TriggerBean` / `SchedulerFactoryBean`。
> 读完应能：独立写出一个可运行的调度程序；手写 Cron 表达式并解释 `L / W / # / C` 四个特殊字符；配出 JDBC JobStore 与集群；说出 `RAMJobStore` 与 `JobStoreTX` / `JobStoreCMT` 的选型依据。

> [!note] 版本与包名提示
> 原文示例使用 **Quartz 1.x 风格的 API 与包名**（`org.quartz.impl.jdbcjobstore.JobStoreTX`、`new JobDetail(name, group, class)` 构造器、`SimpleTrigger` 公开构造器等）。同时原文大量把 `jdbcjobstore` 误写为 **`jdbcstore`**，笔记中按语义还原为 `jdbcjobstore` 并标注。

> [!info] 目录概览
> | 编号 | 主题 |
> |---|---|
> | 13.2 | Quartz 快速进阶（目录结构、依赖 jar） |
> | 13.2.1 | Quartz 基础（Job / JobDetail / Trigger / Calendar / Scheduler） |
> | 13.3.2 | 使用 SimpleTrigger（**原文编号错乱，位置在 13.2.1 之后**） |
> | 13.2.3 | 使用 CronTrigger |
> | 13.2.4 | 使用 Calendar |
> | 13.2.5 | 任务调度信息存储（JobStore） |
> | 13.2.6 | 监听器 |
> | 13.2.7 | Quartz 插件 |
> | 13.2.8 | Quartz RMI |
> | 13.2.9 | 在 J2EE 容器中使用 Quartz |
> | 13.2.10 | Quartz 应用集群 |
> | 13.2.10 | 使用技巧（**原文与上一节重号**） |
> | 13.2.11 | Quartz.properties 配置 |
> | 13.2.12 | quartz_jobs.xml |
> | 13.3 | 在 Spring 中使用 Quartz |

---

## 一、Quartz 快速进阶

### 13.2 Quartz 快速进阶

#### 13.2.1 Quartz 目录结构

> [!warning] 原文笔误标注
> 原文标题写作「Quartz **唱功**目录结构」，疑为「**常用**目录结构」的输入错误，本笔记按「目录结构」理解并标注。

| 目录名 | 存放内容 |
|---|---|
| `Doc` | 文档 |
| `doc/api` | **JavaDoc** |
| `doc/dbTables` | **创建 Quartz 数据库对象的脚本** |
| `Examples` | 例子 |
| `Lib` | Quartz 使用的第三方 Jar |
| `src/java/org/quartz` | Quartz **客户端程序源代码，公有 API** |
| `src/java/org/quartz/core` | Quartz **服务端程序源代码，私有 API** |
| `src/java/org/quartz/simpl` | Quartz 提供的**不依赖第三方产品的简单实现** |
| `src/java/org/quartz/impl` | **依赖于第三方产品的支持模块实现** |
| `src/java/org/quartz/utils` | 辅助类和工具组件 |

#### 13.2.2 依赖的 jar

| jar | 是否必须 | 触发条件 |
|---|---|---|
| `commons-beanutils.jar` | **必须** | — |
| `commons-collections.jar` | **必须** | — |
| `quartz.jar` | **必须** | — |
| `commons-logging.jar` | **必须** | — |
| `commons-dbcp-1.1.jar` | 条件 | **用到数据库作为作业存储** |
| `jdbc2_0-stdex.jar` | 条件 | **用到数据库作为作业存储** |
| `jta.jar` | 条件 | **用到数据库作为作业存储** |
| `commons-digester.jar` | 条件 | **使用了某些插件就用到** |
| `commons-pool-1.1.jar` | 条件 | （DBCP 连接池） |
| `javamail.jar` | 条件 | **发送 e-mail 用到** |
| `activation.jar` | 条件 | **JavaMail 用到** |

#### 13.2.3 Quartz 基础

> [!note] 三个核心概念
> **Quartz 对任务领域进行高度抽象，提供「调度器、任务、触发器」这 3 个概念。**

##### 13.2.3.1 Job

**① 基本接口：**

- **每一个 Quartz Job 必须实现 `org.quartz.Job` 接口，这个接口仅有一个方法 `void execute(JobExecutionContext context)`**。
- **实现该接口定义需要执行的任务；调度器只管调用 `execute`，不管执行结果**，**除了在作业执行中出问题会抛出异常**。
- **`JobExecutionContext` 封装了 Quartz 的运行时环境和当前正在执行的 Job**，可以**访问调度信息、作业和作业上的触发器以及更多信息**。

**② `StatefulJob` 子接口（有状态任务，高频考点）：**

| 维度 | 无状态 Job（普通 `Job`） | 有状态 Job（`StatefulJob`） |
|---|---|---|
| 接口性质 | 普通接口 | **`StatefulJob` 是标记接口，没有方法**——**需要让 Quartz 知道不同的任务类型，以便采用不同的方案** |
| `JobDataMap` | **执行时拥有自己的 `JobDataMap` 复制**，对它的改变**不会影响下次执行** | **共享一个 `JobDataMap`**，**每次执行时对 `JobDataMap` 的更改会对下次执行产生影响** |
| 并发性 | **并发执行** | **串行执行** |

> [!warning] 有状态 Job 的阻塞行为（必背）
> **对于有状态 Job，如果建立了两个 trigger，它们都是每隔 5 分钟执行——框架会先执行一个，另一个阻塞直到第一个结束。**
> 原文明确建议：**需要考虑更多因素，避免使用有状态 Job。**

**③ Job 的易失性（Volatility）：**

- **一个易失性的 Job 是在程序关闭后不会被持久化。**
- 设置方式：**调用 `JobDetail` 的 `setVolatility(true)`**。
- **当使用持久化的 Job 时，不应该使用 `RAMJobStore`。**

**④ Job 的持久性（Durability）：**

- **Job 和 Trigger 的默认行为是：当 Trigger 完成了所有触发、Job 在没有 Trigger 与之关联时，它们就会被从 JobStore 中移除。**
- **但假如设置为 Job 持久性的，即使成了「孤儿 Job」也不会从 JobStore 移除**——这样就保证**无论何时，为这个 Job 增加一个 Trigger，它就可以恢复执行**。
- 调用 `JobDetail` 的方法：

```java
public void setDurability(boolean shouldDurability)
```

**⑤ Job 可恢复性（RequestRecovery）：**

- **当一个 Job 还在执行中时，Scheduler 经历了一次非预期的关闭，在 Scheduler 重启之后，可恢复的 Job 还会再次执行。这个 Job 会从头开始重新执行。**

```java
// true 重新执行  false 不重新执行
public void setRequestRecovery(boolean shouldRequest)
```

**⑥ 从 Scheduler 中移除 Job（两种方式）：**

| 方式 | 适用 |
|---|---|
| **移除与这个 Job 相关的所有 Trigger** | **适用于非持久性 Job** |
| **调用 `Scheduler` 的 `deleteJob`** | 通用 |

```java
public boolean deleteJob(String jobName, String groupName) throws SchedulerException
```

**⑦ 中断 Job（长时间运行 Job）：**

- 使用 **`org.quartz.InterruptableJob`** 接口，它提供一个方法：

```java
public void interrupt() throws UnableToInterruptJobException
```

- **Scheduler 中断时会调用 `interrupt()` 方法，之后的逻辑就取决于如何自己处理 job 逻辑。**

```java
class CheckForInterruptJob implements InterruptableJob {
     private boolean jobInterrupted = false;
     private int counter = 5;
     private boolean jobFinished = false;

     public void interrupt() throws UnableToInterruptJobException {
          jobInterrupted = true;
     }

     public void execute(JobExecutionContext context)
               throws JobExecutionException {
          while (!jobInterrupted && !jobFinished) {
               if (counter <= 0) {
                    jobFinished = true;
               }
               try {
                    Thread.sleep(3000);
               } catch (InterruptedException e) {
               }
          }
          if (jobFinished) {

          } else if (jobInterrupted) {

          }
     }
}
```

> [!warning] 原文代码标注
> 上例在原文中**多出一个结尾的 `}`**，且 `counter` **从未递减**（`counter <= 0` 条件永远不成立，仅靠 `interrupt()` 才能退出循环）。**原文示例代码存在该缺陷，如实标注，不代为修正。**

##### 13.2.3.2 JobDetail

> [!note] 4 条关键事实（必背）
> 1. **Quartz 在每次执行 Job 时，都重新创建一个 Job 实例；Job 的任何实例在执行结束后会消失。**
> 2. **对于部署在 Scheduler 上的每一个 Job 只创建一个 `JobDetail` 实例。**
> 3. **一个 Job 对应多个 Trigger，但一个 Trigger 只能对应一个 Job。**
> 4. **`JobDetail` 是作为 Job 实例进行定义，它被注册到 Scheduler 上而不是 Job 本身；Job 类是作为 `JobDetail` 的一部分。**

**为什么这样设计：**
> **因为同一时刻仅有一个线程去执行 Job 类的实例，甚至是并发执行同一 Job 也是如此；它通过运行时 `newInstance()` 的反射调用机制实例化 Job。**

**`JobDataMap` 与最佳实践：**

- **Job 运行时信息保存在 `JobDataMap` 实例中。**
- **`Trigger` 自身也可以拥有 `JobDataMap`**——**不管是有状态的还是无状态的任务，在任务执行期间 Trigger 的 `JobDataMap` 所做的更改都不会持久化，即不会对下次任务的执行产生影响**。
- **最佳实践：使用 `JobExecutionContext` 的 `getMergedJobDataMap()` 方法获取 job 和 trigger 中 `JobDataMap` 的并集**，它能够在 Job 中使用。

```java
public class ScanDirectoryJob implements Job {
	public void execute(JobExecutionContext context) throws JobExecutionException {
		JobDetail jobDetail = context.getJobDetail();
		// 在 job 定义中定义的名字
		String jobName = jobDetail.getName();

		/**
		 * JobDetail 持有一个 JobDataMap 的引用。它中有为指定 Job 配置的自定义属性。
		 */
		JobDataMap dataMap = jobDetail.getJobDataMap();
		String dirName = dataMap.getString("SCAN_DIR");
		if (dirName == null) {
			throw new JobExecutionException("目录没配置");
		}

		File dir = new File(dirName);
		if (!dir.exists()) {
			// execute 方法中异常都选择抛出 JobExecutionException
			throw new JobExecutionException("无效的目录: "+dirName);
		}
	}
}
```

##### 13.2.3.3 Trigger

**① 定义**：**它是一个类，描述 Job 执行的时间触发规则。主要三个 Trigger：`SimpleTrigger`、`CronTrigger`、`NthIncludeDayTrigger`。**

**② `SimpleTrigger`：**

- **Simple 对于设置和使用是最为简单的一种 Quartz Trigger。它是为那种需要在特定的日期/时间启动，且以一个可能的间隔时间重复，执行 n 次的 Job 所设计的。**

```java
Trigger trigger = new SimpleTrigger("my tigger", Scheduler.DEFAULT_GROUP, new Date(), null,
                                    SimpleTrigger.REPEAT_INDEFINITELY, 600000L);
```

- **存在几个变种的构造方法：**

```java
public SimpleTrigger(String name, String group);
public SimpleTrigger(String name, String group, String jobName, String jobGroup,
                     Date startTime, Date endTime, int repeatCount, long repeatInterval);
```

> [!warning] 原文笔误标注（本小节 4 处）
> 原文写作 `new SimpleThreadTrigger(...)`（`SimpleThreadTrigger` 不存在，应为 **`SimpleTrigger`**）、`Scheduler.DEAFAULT_GROUP`（应为 **`DEFAULT_GROUP`**）、`SimpleTirgger.REPEAT_INDEFINITELY`（应为 **`SimpleTrigger`**）。本笔记已还原。

**③ `CronTrigger`：允许设定非常复杂的触发时间表**（详见 13.2.3）。

**④ `NthIncludedDayTrigger`：**

- **它设计用于在不同间隔类型的第几天执行 Job。例如，你要在每个月的 15 号执行 Job，用 `NthIncludedDayTrigger` 就再合适不过。**

```java
NthIncludedDayTrigger trigger = new NthIncludedDayTrigger("MyTrigger", Scheduler.DEFAULT_GROUP);
trigger.setN(15);
trigger.setIntervalType(NthIncludedDayTrigger.INTERVAL_TYPE_MONTHLY);
```

**⑤ 为一个 Job 使用多个 Trigger：**

```java
scheduler.scheduleJob(jobDetail, trigger1);
scheduler.scheduleJob(jobDetail, trigger2);
```

##### 13.2.3.4 Calendar

- **它是一个接口，`org.quartz.Calendar` 和 `java.util.Calendar` 不同**——**它是一些日历特定时间点的集合**。
- **一个 Trigger 可以和多个 Calendar 关联，以便排除或包含某些时间点。**

> [!warning] 原文笔误标注
> 原文写作 `java.util.Canlendar`（缺 `e`），正确为 `java.util.Calendar`。

##### 13.2.3.5 Scheduler

**① 容器的基本性质：**

- **代表一个 Quartz 的独立运行容器**，**`Trigger` 和 `JobDetail` 可以注册到其中**。
- **两者在 Scheduler 中拥有各自的组以及名称**；**组和名称是 Scheduler 查找定位容器中某一对象的依据，必须各自唯一，重复增加会抛出异常**。
- **Scheduler 可以将 Trigger 绑定到某一 JobDetail 中，当 Trigger 触发时，Job 就会执行。**
- **`Scheduler` 拥有一个 `SchedulerContext` 维护上下文信息**；**Job 和 Trigger 都可以访问 `SchedulerContext` 内的信息**；**`SchedulerContext` 为保存和获取数据提供多个 `putXxx()` 和 `getXxx()` 方法**。

**② 主 API 与代理结构：**

- **`org.quartz.Scheduler` 是 Quartz 的主要 API**；**对于 Quartz 用户来说，多数时候与框架交互都是发生于 Scheduler 之上的**。
- **这个 Scheduler 实现（有两个实现：`StdScheduler` 和 `RemoteScheduler`）是一个代理**，**对其中方法的调用会传递到 `org.quartz.core.QuartzScheduler` 实例上**。
- **`QuartzScheduler` 对于客户端是不可见的，不存在与此实例的直接交互。**
- **`QuartzScheduler` 掌控着整个作业调度流程，它是一个引擎，驱动着整个框架。**

**③ 主处理线程 `QuartzSchedulerThread`：**

- **当 `QuartzScheduler` 被创建时，它会创建一个 `org.quartz.core.QuartzSchedulerThread` 类的实例。**
- **`QuartzSchedulerThread` 包含有「何时下一个 Job 将被触发」的处理循环。**
- **它是一个线程，作为一个非守护线程运行在正常优先级下。**

**主要处理循环的职责（当 Scheduler 正在运行时）：**

1. **检查是否有转换为 standby 模式的请求**；**假如 `standby()` 方法被调用，等待继续的信号**；
2. **询问 JobStore 下次要被触发的 Trigger**；**如果没有 Trigger 待触发，等待一小段时间后再次检查**；
3. **假如有一个可用的 Trigger，等待触发它的确切时间的到来**；
4. **时间到了，为 Trigger 获取到 `triggerFiredBundle`**；
5. **使用 Scheduler 和 `triggerFiredBundle` 为 Job 创建一个 `JobRunShell` 实例**；
6. **告诉 ThreadPool 在可能时运行 `JobRunShell` 实例**。

**④ `QuartzSchedulerResources` 与线程池：**

- **当工厂创建 Scheduler 实例时，它还会传递给 Scheduler 一个 `org.quartz.core.QuartzSchedulerResources` 实例。**
- **`QuartzSchedulerResources` 被包含在 `QuartzSchedulerThread` 中，它有一个 `ThreadPool` 实例，提供一个工作者线程池来负责执行 Job。**
- **在 Quartz 中，`ThreadPool` 是由 `org.quartz.spi.ThreadPool` 接口表示的**——**因为 Quartz 是 JDK 1.5 之前产生的，因此 Quartz 仍然使用自己的 ThreadPool 替代 Java（的线程池）**。
- **提供一个名为 `org.quartz.simpl.SimpleThreadPool` 的具体实现类。**
- **`SimpleThreadPool` 有一个固定数目的工作者线程，在加载之后就不再增多或减少。**

**⑤ 什么是 Quartz 工作者线程：**

- **Quartz 不会在 main 线程中处理 job**——**如果这么做，会严重降低应用的可扩展性**。相应的，**Quartz 把线程管理的职责委托给分散的组件**。
- **对于一般的 Quartz 设置，都是用 `SimpleThreadPool` 类处理线程的管理**；**`SimpleThreadPool` 创建一定数量的 `WorkerThread` 实例**来使 Job 能在分散的线程中处理；**`WorkerThread` 是定义在 `SimpleThreadPool` 中的内部类，它实质上就是一个线程**。
- 调度过程：**当 `QuartzSchedulerThread` 请求 `ThreadPool` 去运行 `JobRunShell` 实例，`ThreadPool` 就检查是否有一个可用的工作者线程**；**假如所有已配置的工作者线程都是忙的，`ThreadPool` 就等待直到一个变为可用**；**当一个工作者线程可用，并且有一个 `JobRunShell` 等待执行，工作者线程就会调用 `JobRunShell` 的 `run()` 方法**。
- **Quartz 框架允许改变所用的 `ThreadPool` 实现**：**替换类必须实现 `org.quartz.spi.ThreadPool` 接口**，**但是框架只支持通过文件中配置的方式改变 `ThreadPool` 的实现类**（例如随时基于需求改变线程数量，甚至从应用服务器中获得工作者线程）。
- **`JobRunShell` 的 `run()` 方法**：**虽然 `WorkerThread` 是真正的 Java 线程，`JobRunShell` 类也实现了 `Runnable` 接口**。**`JobRunShell` 的目的是调用 Job 的 `execute` 方法**；不仅如此，**它还要负责通知 Job 和 Trigger 监听器，在运行完成后还得更新此次执行的 Trigger 信息**。

**⑥ 使用工厂模式创建 Scheduler 实例：**

- **`org.quartz.SchedulerFactory` 接口是工厂接口**；**`SchedulerFactory` 就是用来产生 Scheduler 实例的**。
- **当实例被创建后，就会存储到一个仓库（`org.quartz.impl.SchedulerRepository`）**，**它还提供了通过一个 `ClassLoader` 查询实例的机制**。
- **要使用 `Scheduler` 实例，客户端必须从工厂（和随同的仓库中）使用不同的方法调用来获取它们**——即**通过一个工厂创建一个 Scheduler 实例并获取到它需要经过两次方法调用**。

**两种不同类型的 `SchedulerFactory`：**

**A. `StdSchedulerFactory`——依赖一系列属性决定如何产生 Scheduler 实例，可通过 3 种途径提供属性：**

| # | 途径 |
|---|---|
| ① | 通过 **`java.util.Properties` 实例**提供 |
| ② | 通过 **外部属性文件**提供 |
| ③ | 通过 **含有属性文件内容的 `java.io.InputStream`** 提供 |

```java
public Scheduler getSchedulerWithStdSchedulerFactory() {
	StdSchedulerFactory factory = new StdSchedulerFactory();
	Properties props = new Properties();
	// 向工厂传递两个属性，这两个属性是必须的，因为它们并没有指定默认值
	props.put(StdSchedulerFactory.PROP_THREAD_POOL_CLASS, "org.quartz.simpl.SimpleThreadPool");
	props.put("org.quartz.threadPool.threadCount", 10);
	Scheduler scheduler = null;
	try {
		/*
			① 初始化工厂方法 initialize，但是硬编码的例子不好。有其他 API 代替硬编码的方法：
				public void initialize(String filename) throws SchedulerException; // 使用外部文件，外部文件必须在 classpath 下
				public void initialize(InputStream propertiesStream) throws SchedulerException;
		 */
		factory.initialize(props);
		scheduler = factory.getScheduler();
		/**
		 * 	② 如果使用无参数的 initialize，那么 StdSchedulerFactory 会试图从名为 quartz.properties 的文件中加载它们。
			   假如使用无参数的 initialize，StdSchedulerFactory 会执行以下几个步骤加载属性：
				a. 检查 System.getProperty("org.quartz.properties") 中是否设置了别的文件名
				b. 否则，使用 quartz.properties 作为要加载的文件名
				c. 试图从当前工作目录中加载这个文件
				d. 试图从系统 classpath 下加载这个文件
				注：第四步总能成功，因为 Quartz Jar 包中有一个默认的 quartz.properties 文件。假如你想使用另一个替代
				文件，你必须自己创建一个并确保它在 classpath 上。
			③ 在静态方法 getDefaultScheduler() 方法中调用了空的构造方法。假如之前未调用过任何 initialize() 方法，那么无参
			的 initialize() 方法会被调用。按照 ② 中的顺序加载配置文件。
		 */
		scheduler = StdSchedulerFactory.getDefaultScheduler();
	} catch(SchedulerException ex) {
		ex.printStackTrace();
	}
	return scheduler;
}
```

> [!note] 无参 `initialize()` 的属性加载顺序（4 步，必背）
> 1. 检查 **`System.getProperty("org.quartz.properties")`** 是否设置了别的文件名；
> 2. 否则，使用 **`quartz.properties`** 作为要加载的文件名；
> 3. **试图从当前工作目录**中加载这个文件；
> 4. **试图从系统 classpath 下**加载这个文件——**第 4 步总能成功，因为 Quartz Jar 包中有一个默认的 `quartz.properties`**。

**B. `DirectSchedulerFactory`：**

```java
public Scheduler getSchedulerWithDirectSchedulerFactory() {
	// 获得工厂实例
	DirectSchedulerFactory factory = DirectSchedulerFactory.getInstance();
	try {
		/*
		 * ① 获取实例后必须调用其中一个 createXXX 方法去初始化它。例子中调用 createVolatileScheduler() 方法告诉
		 * 	  工厂以 10 个工作者线程初始化自己。必须在调用 getScheduler 方法获取 Scheduler 实例前去调用 createXXX
		 * 	  方法，因为它告诉工厂如何配置要创建的 Scheduler 实例。
		 * ② 假如需要一个标准的 Scheduler，可以调用下面三个方法中的一个：
		 * public void createScheduler(ThreadPool threadPool, JobStore jobStore) throws SchedulerException;
		 * public void createScheduler(String scheduleName, String id, ThreadPool threadPool, JobStore jobStore) ...
		 * public void createScheduler(String schedulerName, String schedulerInstanceId, ThreadPool threadPool, JobStore jobStore, String rmiRegistryHost, int rmiRegistryPort, long idleWaitTime, long dbFailureRetryInterval) throws SchedulerException;
		 */
		factory.createVolatileScheduler(10);

		// 获取 Scheduler 实例
		Scheduler scheduler = factory.getScheduler();
		scheduler.start();
	} catch(SchedulerException ex) {
		ex.printStackTrace();
	}
	return null;
}
```

> [!warning] 顺序强制（必背）
> **必须在调用 `getScheduler()` 之前先调用 `createXXX()` 方法**，因为后者告诉工厂如何配置要创建的 Scheduler 实例。
>
> 另注意：**原文该示例方法最后 `return null;` 而非返回 `scheduler`**——**原文示例代码缺陷**，如实标注。

**⑦ Scheduler 的操作：`start()` / `standby()` / `shutdown()`**

```java
public void op() throws SchedulerException {
	Scheduler scheduler = StdSchedulerFactory.getDefaultScheduler();
	scheduler.start();
	scheduler.standby();
	scheduler.shutdown();
}
```

| 方法 | 说明 |
|---|---|
| **`start()`** | **在刚得到一个新的 Scheduler 实例，或者 Scheduler 被设置为 standby 模式后，你才可以调用 `start()`。只要调用了 `shutdown()` 方法，你就不能调用 Scheduler 实例的 `start()` 方法了**——**这是因为 `shutdown()` 方法销毁了为 Scheduler 创建的所有资源（线程、数据库链接等）**。**假如你在 `shutdown()` 之后调用 `start()` 方法，将收到 `SchedulerException` 异常** |
| **`standby()`** | **模式会导致 Scheduler 暂时停止查找 Job 去执行**。**假如你的 Scheduler 是从数据库中获取到的 Job 信息，这时候需要重启库，可以 `standby()`，之后再调用 `start()` 重新启动** |
| **`shutdown()`** | **来停止 Scheduler**。还有一个有参数的同名方法 **`shutdown(boolean waitForJobsComplete)`**——**该方法为 `true` 表示是否让正在执行的 Job 正常执行完成才停止 Scheduler**。**无参数的方法相当于 `shutdown(false)`** |

> [!note] 分组与唯一性（补充 2 条）
> - **多个 Trigger 和 JobDetail 可以分不同组注册到 Scheduler 中**；**如果不显式指定所属的组，Scheduler 放入它们到默认组，即 `Scheduler.DEFAULT_GROUP`**。
> - **组名和名称组成了对象的全名，同一类型 Trigger 或 JobDetail 的全名不能相同。**
> - **Scheduler 本身就是一个容器。**

### 13.3.2 使用 SimpleTrigger（原文编号错乱）

> [!warning] 原文编号错乱标注
> 原文本节编号为 **`13.3.2`**，但它出现在 `13.2.1` 与 `13.2.3` 之间，按主题应属于 **`13.2.2`**。本笔记**照抄原文编号 `13.3.2`** 并在此标注不一致，避免与真正的 13.3 章混淆。

**完整示例：**

```java
public class SimpleJob implements Job {
	public void execute(JobExecutionContext ctx) {
		String name = ctx.getTrigger().getName();
	}

	public static void main(String[] as) {
		JobDetail jobDetail = new JobDetail("job_1", "jgroup1", SimpleJob.class);
		jobDetail.getJobDataMap().put("SCAN_DIR", "E:\\Books");

		SimpleTrigger st = new SimpleTrigger("trigger_1", "tgroup1");
		st.setStartTime(new Date()); // 开始时间
		st.setRepeatInterval(2000);  // 重复间隔时间
		st.setRepeatCount(100);      // 重复次数
		// 指定运行结束时间，当运行次数和时间范围冲突时，超过时间范围的任务不被执行
		st.setEndTime(new Date(System.currentTimeMillis()+60000L));

		Scheduler scheduler = new StdSchedulerFactory().getScheduler();
		scheduler.scheduleJob(jobDetail, st); // 注册 Job 和 SimpleTrigger
		scheduler.start();
		//  暂停调度
		if (!scheduler.isInStandbyMode()) {
			scheduler.standby();
		}
		// 做一些有用的事
		System.out.println("....");
		scheduler.start();
	}
}
```

> [!warning] 原文笔误标注
> 原文写作 `st.setRepeatTime(2000)`，Quartz 中实际方法名为 **`setRepeatInterval(long)`**，本笔记已还原。

**建立 Job 与 Trigger 关联的另一种方式（分两步注册）：**

```java
JobDetail jobDetail = new JobDetail("job_1", "jgroup1", SimpleJob.class);
SimpleTrigger st = new SimpleTrigger("trigger_1", "tgroup1");
...
st.setJobGroup("jgroup1");
st.setJobName("job_1");
scheduler.addJob(jobDetail, true); // 注册 Job
scheduler.scheduleJob(st);
```

> [!warning] 两条强制约束（必背）
> 1. **通过这种方式注册 Trigger，必须指定 Job 的组名和名称，否则调用 `scheduleJob(Trigger)` 报错。**
> 2. **引用的 `JobDetail` 对象必须已经存在于 Scheduler 中，即这四行代码顺序不能变。**

**使用 `TriggerUtils` 工具类：**

> **该工具类不仅提供众多获取特定时间的方法，还拥有多个获取常见 Trigger 的方法：**

| 方法 | 作用 |
|---|---|
| `makeSecondlyTrigger(String trigName)` | 创建一个**每秒执行一次**的 Trigger |
| `makeSecondlyTrigger(int seconds)` | 创建一个**每 x 秒激发一次**的 Trigger |
| `makeWeeklyTrigger(String trigName, int dayOfWeek, int hour, int min)` | 创建**每一个星期某一特定时间点执行一次**的 Trigger |
| `makeImmediateTrigger(0, 0)` | **用来立即执行一个 Job**。**第一个参数是将要触发的次数，第二个参数是执行的间隔时间** |

### 13.2.3 使用 CronTrigger

**① 定位**：**`CronTrigger` 支持日历相关的重复时间间隔（比如每月第一个周一执行），而不是简单的周期时间间隔。**

#### 13.2.3.1 Cron 表达式

**② 基本形式**：**使用类似于 Linux 下的 Cron 表达式定义时间规则，由 6 或 7 个空格分隔的时间字段组成。**

| 时间域名 | 允许值 | 允许的特殊字符 |
|---|---|---|
| **秒** | 0-59 | `, - * /` |
| **分钟** | 0-59 | `, - * /` |
| **小时** | 0-23 | `, - * /` |
| **日期** | 1-31 | `, - * ? / L W C` |
| **月份** | 1-12 | `, - * /` |
| **星期** | 1-7 | `, - * ? / L C #` |
| **年（可选）** | 空值 1970-2099 | `, - * /` |

**③ 通配符含义（必背）：**

| 字符 | 含义 |
|---|---|
| **`*`** | **可用在所有时间字段中，表示对应时间域的每一个时刻**，如 `*` 在分钟字段时表示「每分钟」 |
| **`?`** | **该字段只在日期和星期字段中使用**，它通常指定「**无意义的值**」，**相当于占位符** |
| **`-`** | 表达**一个范围**，如在小时中是 `10-12`，表示 10 点到 12 点 |
| **`,`** | 表达**一个列表值**，如在星期字段中使用 `MON,WED,FRI`，表示星期一、星期三和星期五 |
| **`/`** | **`x/y` 表达一个等步长序列，`x` 为起始值，`y` 为增量步长值**。如在分钟字段中使用 `0/15`，则表示为 `0,15,30,45` 秒 |
| **`L`** | **只在日期和星期字段中使用，代表 "Last"**。在**日期**字段中表示**这个月份的最后一天**（一月的 31 号、非闰年二月的 28 号）；在**星期**中表示**星期六，等同于 7**。**如果 `L` 出现在星期字段里且前面有一个数值 X，则表示「每个月最后一个星期几」**，例如 **`6L` 表示该月的最后一个星期五** |
| **`W`** | **只能出现在日期字段里，是对前导日期的修饰，意思是 "workDay"，表示离该日期最近的工作日**。**`15W` 表示离该月 15 号最近的工作日**：15 号是周六 → 匹配 **14 号周五**；15 号是周日 → 匹配 **16 号周一**；15 号是周二 → 结果就是 **15 号周二**。**关联的日期不能够跨月**——**指定 `1W`，如果 1 号是周六，结果匹配的是 3 号周一，而非上个月的最后一天**。**`W` 字符串只能指定单一日期，不能指定日期范围** |
| **`LW`** | **当月最后一个工作日** |
| **`#`** | **只能在星期字段中使用，表示当月某个工作日**。**`6#3` 表示当月的第三个星期五**（6 表示星期五，#3 表示当前第三个）；**`4#5` 表示当月第五个星期三**；**假设当月没有第五个星期三，则忽略** |
| **`C`** | **只能在日期和星期字段中使用，代表 "Calendar"**。**计划所关联的日期，如果日期没有被关联，则相当于日历中所有日期**。**`5C` 在日期字段中相当于 5 日以后的第一天**；**`1C` 在星期字段相当于星期日后的第一天** |

> [!note] 大小写规则
> **Cron 表达式对特殊字符大小写不敏感，对代表星期的英文缩写大小写也不敏感。**

#### 13.2.3.2 Cron 使用示例

```java
public static void main(String[] args) {
	JobDetail jobDetail = new JobDetail("job_1", "jgroup1", SimpleJob.class);
	CronTrigger cronTrigger = new CronTrigger("trigger1_2", "tgroup1");
	CronExpression cexp = new CronExpression("0/5 * * * * ?");
	cronTrigger.setCronExpression(cexp);
	...
	scheduler.start();

	Thread.currentThread().sleep(60000);
}
```

- **每 5 秒触发一次运行**。
- **通过 `sleep()` 的方式使主线程睡眠一段时间，使调度器可以继续执行调度任务工作。否则，调度器启动后，因为主线程马上退出，寄生于主线程的调度器也将关闭。测试时，使用这种方式使任务线程不被提前终止。**

> [!warning] 原文笔误标注
> 原文写作 `CronExcpression` 与 `setCronExcepression(...)`，正确为 **`CronExpression`** 与 **`setCronExpression(...)`**。

#### 13.2.3.3 为 CronTrigger 使用起止日期

**① 默认触发时机：**

- **Cron 表达式是用来决定一个 Trigger 被触发执行一个 Job 的日期和次数。当创建一个 `CronTrigger` 实例后，假如没有为它指定一个开始时间，这个 Trigger 当然会假定是在依赖于 Cron 表达式尽早地被触发。**
- 例子：使用表达式 **`0 * 14-20 * * ?`**——**一旦运行了这个表达式 trigger，假如当前是下午 2 点后（但是不超过 7:59PM），它将会立即触发。如果是下午 2 点前，它会等到 2:00 触发第一次。**

**② 用 `setStartTime()` 和 `setEndTime()` 形成一个「定时箱」：**

```java
CronTrigger trigger = new CronTrigger("MyTrigger", null, "0 * 14-20 * * ?");
Calendar cal = Calendar.getInstance();
cal.add(Calendar.DATE, 1);
trigger.setStartTime(cal.getTime());
cal.add(Calendar.DATE, 2);
trigger.setEndTime(cal.getTime());
```

- 语义：**希望这个计划值直到下一天才开始，并且只执行两天。**

### 13.2.4 使用 Calendar

**① 用途**：**实际调度应用中，不会一成不变地按照某个特定周期执行调度任务，当需要在特殊日期中有特殊处理时，Quartz 的 Calendar 专门用于屏蔽一个时间区间，使 Trigger 在这个区间中不被触发。**

**② 接口**：**所有的 Quartz Calendar 必须实现 `org.quartz.Calendar` 接口**，它包含几个方法：

```java
public long getNextIncludeTime(long timeStamp);
public boolean isTimeIncluded(long timeStamp);
```

**③ 精度**：**由于接口的方法是 `long` 型的，因此 Calendar 能够排除的时间细致到毫秒级别。**

**④ Quartz 已提供的实现：**

| 实现类 | 作用 |
|---|---|
| `org.quartz.impl.calendar.BaseCalendar` | **为高级的 Calendar 实现了基本功能**（可用于自己的 Calendar 实现的基类） |
| `org.quartz.impl.calendar.WeeklyCalendar` | **排除星期中的一天或多天**，可以用于排除周末 |
| `org.quartz.impl.calendar.MonthlyCalendar` | **排除月份中的数天**，可用于排除每个月的最后一天 |
| `org.quartz.impl.calendar.AnnualCalendar` | **排除年中的一天或多天** |
| `org.quartz.impl.calendar.HolidayCalendar` | **特别用于从 trigger 中排除节假日** |

**⑤ 使用步骤（4 步）**：**只需要简单地实例化，并加入你要排除的日期，然后用 Scheduler 注册它。最后把这个 Calendar 实例与你想要使用该 Calendar 的每一个 Trigger 实例关联起来。**

**示例：每小时执行一次，将五一和国庆排除**

```java
import java.util.Calendar;
/*
	为什么不选择使用 HolidayCalendar，因为 HolidayCalendar 需要考虑年份，
	如果希望在后面三年每年都排除 7 月 4 号这个日期，你需要把三年中每个日
	期都作为要排除的项，而 AnnualCalendar 可为每年设定要排除的日期。
*/
AnnualCalendar holidays = new AnnualCalendar();
// 五一
Calendar laborDay = new GregorianCalendar();
laborDay.add(Calendar.MONTH, 5);
laborDay.add(Calendar.DATE, 1);
// 国庆
Calendar nationalDay = new GregorianCalendar();
nationalDay.add(Calendar.MONTH, 10);
nationalDay.add(Calendar.DATE, 1);

ArrayList<Calendar> calendars = new ArrayList<Calendar>();
calendars.add(laborDay);
calendars.add(nationalDay);
// 加入排除的日期
holidays.setDaysExcluded(calendars);
// 向调度器注册日历
scheduler.addCalendar("holidays", holidays, false, false);
// 4 月 1 号上午 10 点
Date runDate = TriggerUtils.getDateOf(0,0,10,1,4);
JobDetail jobDetail = new JobDetail("job_1", "jgroup1", SimpleJob.class);
SimpleTrigger trigger = new SimpleTrigger("trigger1", "group1",
	runDate, null, SimpleTrigger.REPEAT_INDEFINITELY, 60*60*1000L);
// 让 trigger 应用指定规则
trigger.setCalendarName("holidays");
```

> [!warning] 选型提示（原文明确）
> **`HolidayCalendar` 需要考虑年份**——多年重复排除同一个日期时应改用 **`AnnualCalendar`**，后者**可为每年设定要排除的日期**。

> [!warning] 原文代码缺陷标注
> 上例中 `laborDay` / `nationalDay` 使用 `new GregorianCalendar()` 当前时间再 `add(MONTH, 5)` / `add(DATE, 1)`，并非构造「5 月 1 日 / 10 月 1 日」的字面日期；**原文的日期构造方式与注释语义不符**，如实标注。

### 13.2.5 任务调度信息存储

#### 13.2.5.1 JobStore 的作用

- **Quartz 用 `JobStore` 对 Job、Trigger、Calendar 和 Scheduler 数据提供一种存储机制。**
- **Scheduler 应用已配置的 JobStore 来存储和获取到部署信息，并决定正被触发执行的 Job 的职责。**
- **所有的关于「哪个 Job 要执行」和「以什么时间来执行」的信息都来自 JobStore。**

#### 13.2.5.2 JobStore 接口

- **Quartz 为所有类型的 Job 存储提供一个接口，这个接口位于 `org.quartz.spi` 包中，叫做 `JobStore`。所有 Job 存储机制都必须实现该接口。**
- **`JobStore` 接口的 API 可归纳为下面几类**：**Job 相关的 API、Trigger 相关的 API、Calendar 相关的 API、Scheduler 相关的 API**。
- **Quartz 的使用者从不访问或是查看 `JobStore` 接口的具体类，它们被 Quartz Scheduler 在运行期间内部使用来获取 Job 和 Trigger 信息。**

#### 13.2.5.3 使用内存来存储 Scheduler 信息（RAMJobStore）

- **Quartz 直接可用的配置就是把 Job 和 Trigger 信息存储在内存中**，由 **`org.quartz.simpl.RAMJobStore`** 类提供。
- **`RAMJobStore` 是 Quartz 的默认配置**——**除非你改变了配置，否则在任何 Quartz 应用中都将使用 `RAMJobStore`**。

**三个好处：**

| # | 好处 |
|---|---|
| a | **`RAMJobStore` 是配置最简单的 JobStore：已经给你配置好了的**。当你下载并安装 Quartz 后，就已为你配置了 |
| b | **使用 `RAMJobStore` 作为存储机制**，能在默认的 `quartz.properties` 文件中看到：`org.quartz.jobStore.class = org.quartz.simpl.RAMJobStore` |
| c | **`RAMJobStore` 的速度（快）** |

> [!warning] RAMJobStore 的易失性（必背）
> **job 可以设置一个易失性的属性，当这个易失性的属性设置为 `false` 时，Job 将会在应用关闭后持久化下来。但这个属性对 `RAMJobStore` 不起作用。**
> 即：**内存 JobStore 下，无论 Job 的 `volatility` 怎么设，进程退出调度信息都会丢。**

#### 13.2.5.4 使用持久性的 JobStore

> [!warning] 原文编号缺失
> 原文在「3、使用内存来存储 Scheduler 信息」之后**直接跳到「5、使用持久性的 JobStore」，缺 4**，如实标注。

**① 有两种类型的持久性 JobStore，每种类型都有独特的持久化机制。**

**② 类层次：**

```
org.quartz.impl.jdbcjobstore.JobStoreSupport   （抽象类，实现 JobStore 接口）
        ├── org.quartz.impl.jdbcjobstore.JobStoreTX
        └── org.quartz.impl.jdbcjobstore.JobStoreCMT
```

- **`JobStoreSupport` 是一个抽象类，并且实现了 `JobStore` 接口，它为所有基于 JDBC 的 JobStore 提供基本功能。**

**③ 数据库表：JobStore 是基于 JDBC 的，它需要使用 12 张表来进行持久化，脚本位于 `<quartz_home>/docs/dbTables`。**

| 表名 | 存储内容 |
|---|---|
| `QRTZ_CALENDARS` | **以 Blob 类型存储 Quartz 的 Calendar 信息** |
| `QRTZ_TRIGGERS` | **存储已配置的 Trigger 的信息** |
| `QRTZ_SIMPLE_TRIGGERS` | **存储简单的 Trigger，包括重复次数、间隔，以及已触发的次数** |
| `QRTZ_CRON_TRIGGERS` | **存储 Cron Trigger，包括 Cron 表达式和时区信息** |
| `QRTZ_BLOB_TRIGGERS` | **Trigger 作为 Blob 类型存储**（用于 Quartz 用户用 JDBC 创建自己定制的 Trigger 类型，JobStore 并不知道如何存储实例的时候） |
| `QRTZ_FIRED_TRIGGERS` | **存储与已触发的 Trigger 相关的状态信息，以及相联 Job 的执行信息** |
| `QRTZ_PAUSED_TRIGGER_GRPS` | **存储已暂停的 Trigger 组的信息** |
| `QRTZ_SCHEDULER_STATE` | **存储少量的有关 Scheduler 的状态信息，和别的 Scheduler 实例（假如是用于一个集群中）** |
| `QRTZ_LOCKS` | **存储程序的悲观锁的信息（假如使用了悲观锁）** |
| `QRTZ_JOB_DETAILS` | **存储每一个已配置的 Job 的详细信息** |
| `QRTZ_JOB_LISTENERS` | **存储有关已配置的 `JobListener` 的信息** |
| `QRTZ_TRIGGER_LISTENERS` | **存储已配置的 `TriggerListener` 的信息** |

#### 13.2.5.5 使用 JobStoreTX

- **`JobStoreTX` 类设计为用于独立环境，表示在其中不存在与应用容器的事务集成。**
- **它可以在容器中使用，但不是设计让它的事务特性受容器管理，而是 Quartz 自己管理事务。**

#### 13.2.5.6 使用 JobStoreTX 前需要配置的属性

> [!note] 配置顺序
> **配置它们的顺序无关，只要保证第一次运行前做了配置。**

| # | 属性 | 默认值 / 示例 | 说明 |
|---|---|---|---|
| ① | `org.quartz.jobStore.class` | `org.quartz.impl.jdbcjobstore.JobStoreTX` | 指定 JobStore 实现类 |
| ② | `org.quartz.jobStore.driverDelegateClass` | 如 Oracle 用 `...oracle.OracleDelegate` | **就像 JDBC API 依赖于专属于某个数据库平台的 JDBC 驱动，Quartz 依赖于某个 `DriverDelegate` 来与给定数据库进行通信**。**Scheduler 通过 JobStore 对数据库的调用是委托给一个 `DriverDelegate` 实例**。**所有 `DriverDelegate` 类都继承 `org.quartz.impl.jdbcjobstore.StdDriverDelegate`**——该类只有所有代理可用的、平台无关性的基本功能 |
| ③ | `org.quartz.jobStore.tablePrefix` | `QRTZ_` / 可改为 `SCHEDULER2_` | **当需要创建多套这些表时，需要改变每套表的前缀**。**数据库表的名字和列名都定义在 `org.quartz.impl.jdbcjobstore.Constants` 接口中，这个接口被 `JobStoreSupport` 实现** |
| ④ | `org.quartz.jobStore.userProperties` | **`false`** | **该属性指示持久性 JobStore 所有在 `JobDataMap` 中的值都是字符串，因此能以键-值对存储，而不需要以序列化的形式存储到 BLOB 列中** |
| ⑤ | `org.quartz.jobStore.misfireThreshold` | **`60000`** | **在 trigger 被认为是「错过触发（misfire）」之前，Scheduler 还容许 Trigger 通过它的下次触发时间的毫秒数。默认值是 60000（60 秒）**。**这个不仅限于 JDBC-JobStore，也可以作为 `RAMJobStore` 的参数** |
| ⑥ | `org.quartz.jobStore.isClustered` | **`false`** | **设置为 `true` 打开集群特性**。**如果有多个 Quartz 使用同一套数据库，这个属性就必须是 `true`** |
| ⑦ | `org.quartz.jobStore.clusterCheckinInterval` | **`15000`** | **设置一个频度（毫秒），用于实例报告给集群中的其他实例**。**这会影响到侦测失败实例的灵敏度**。**它只用于 `isClustered` 是 `true` 的时候** |
| ⑧ | `org.quartz.jobStore.maxMisfiresToHandleAtATime` | **`20`** | **这是 JobStore 能处理的错过触发的 Trigger 的最大数量**。**处理太多（超过两打）很快会导致数据库表被锁定够长的时间，这样就妨碍了触发别的（还未错过触发）trigger 执行的性能** |
| ⑨ | `org.quartz.jobStore.dontSetAutoCommitFalse` | **`false`** | **设置为 `true` 会告诉 Quartz 从数据源获取的连接后不要调用它的 `setAutoCommit(false)` 方法**。适用于「驱动会抱怨本来就是关闭的又来调用这个方法」的少数情况。**大多数驱动都要求调用 `setAutoCommit(false)`，所以默认 `false`** |
| j | `org.quartz.jobStore.selectWithLockSQL` | `SELECT * FROM {0}LOCKS WHERE LOCK_NAME = ? FOR UPDATE` | **必须是一个从 LOCKS 表查询一行并对这行记录加锁的 SQL 语句**。**`{0}` 会在运行期间被前面你配置的 `TABLE_PREFIX` 所替换** |
| k | `org.quartz.jobStore.txIsolationLevelSerializable` | **`false`** | **值为 `true` 时告知 Quartz（当使用 JobStoreTX 或 CMT）调用 JDBC 连接的 `setTransactionIsolation(Connection.TRANSACTION_SERIALIZABLE)` 方法**。**这有助于阻止某些数据库在高负载和长时间事务时锁的超时** |

> [!warning] misfire 专题小结 + 语料边界标注
> 本文涉及的 misfire 相关内容共 4 处：
> 1. **`misfireThreshold = 60000`（60 秒）**：**判定「错过触发」的宽限阈值**，超过它才算 misfire。
> 2. **`maxMisfiresToHandleAtATime = 20`**：**一次能处理的 misfire Trigger 上限**，设太大会长时间锁表、拖累正常 trigger。
> 3. **`TriggerListener.triggerMisfired(Trigger)`** 回调：**Trigger 错过触发时由 Scheduler 调用**（实现要尽量短小，否则会产生骨牌效应）。
> 4. **监听器应用场合之一：捕获错过的触发并重新部署。**
>
> > [!warning] 语料边界（不编造）
> > **原文并未给出 `SimpleTrigger` / `CronTrigger` 各自的 misfire 指令常量（如 `MISFIRE_INSTRUCTION_*` 系列）及其策略语义**，本笔记**不代为补全**，复习时须另查官方文档。

#### 13.2.5.7 为 JobStoreTX 创建数据源

**① 数据源来源**：**当使用持久性 JobStore 时，Quartz 需要一个数据源。Quartz 自身并不提供 DataSource 的所有功能，默认的，它使用另一个开源框架，叫做 Commons DBCP，或者可以通过 JNDI 查找应用服务器中定义的 DataSource。**

**② `quartz.properties` 中 DataSource 属性：**

| 属性 | 是否必须 | 说明 |
|---|---|---|
| `org.quartz.dataSource.NAME.driver` | **必须配置** | **JDBC 驱动类的全限名** |
| `org.quartz.dataSource.NAME.URL` | **必须配置** | **连接到数据库的 URL（主机、端口等）** |
| `org.quartz.dataSource.NAME.user` | 非必须 | 用于连接数据库的用户名 |
| `org.quartz.dataSource.NAME.password` | 非必须 | 用于连接数据库的密码 |
| `org.quartz.dataSource.NAME.maxConnections` | 非必须 | **DataSource 在连接池中创建的最大连接数** |
| `org.quartz.dataSource.NAME.validationQuery` | 非必须 | **一个可选的 SQL 查询字符串，DataSource 用它来侦测并替换失败/断开的连接** |

**③ 命名规则**：**配置时，只需要将 `NAME` 替换成自己选择的名字，并保证所有属性的 `NAME` 都相同即可。**

**④ 关联到 JobStore：**

```properties
org.quartz.jobStore.dataSource = <DS_NAME>
```

- **`<DS_NAME>` 应该与指定给这个 DataSource 配置的名字相匹配。之后这个值就会传递给 `JobStoreSupport`，并且对于你的 `JobStoreTX` 就可用了，这样连接就可以被获取并传递到 `DriverDelegate` 实例。**

> [!warning] 原文笔误标注
> 原文属性写作 `validationQuary`，Quartz 实际属性名为 **`validationQuery`**，本笔记已还原。

**⑤ 通过配置文件调整任务信息的保存策略：**

- **在 `quartz.jar` 中包含一个 `quartz.properties` 文件并提供了默认设置。如果需要调整默认设置，则可以在类路径下建立一个新的 `quartz.properties`，它自动覆盖默认的。**

```properties
# 默认的：
# org.quartz.jobStore.class=org.quartz.simpl.RAMJobStore
# 改为：
org.quartz.jobStore.class=org.quartz.impl.jdbcjobstore.JobStoreTX   # 指定策略
org.quartz.jobStore.tablePrefix=QRTZ_                                # 数据库表前缀
org.quartz.jobStore.dataSource=qzDS                                  # 数据源
# 配置数据源
org.quartz.dataSource.qzDS.driver=...
org.quartz.dataSource.qzDS.URL=..
org.quartz.dataSource.qzDS.user=..
org.quartz.dataSource.qzDS.password=...
```

- **必须事先在数据库中建立 Quartz 数据库表。**

> [!warning] 原文配置矛盾标注
> 原文这段示例的数据源属性前缀写的是 **`org.quartz.jobStore.dataSource.qzDS.driver`**（应为 `org.quartz.dataSource.qzDS.driver`），与本节 ② 中给出的 `org.quartz.dataSource.NAME.xxx` 格式**相互矛盾**。本笔记按 ② 的正确格式理解，并如实标注原文不一致。

**⑥ 从数据库恢复调度任务：**

```java
public class JDBCJobStoreRunner {
	public static void main(String[] args) {
		try {
			SchedulerFactory sf = new StdSchedulerFactory();
			Scheduler scheduler = sf.getScheduler();
			// 获取调度器中所有触发器组
			String[] triggerGroups = scheduler.getTriggerGroupNames();
			for (int i=0 ; i<triggerGroups.length ; i++) {
				// 所有在组中的 trigger 名称
				String[] triggers = scheduler.getTriggerNames(triggerGroups[i]);
				for (int j=0 ; j<triggers.length ; j++) {
					// 获取 Trigger
					Trigger tg = scheduler.getTrigger(triggers[j], triggerGroups[i]);
					// 名称相同
					if (tg instanceof SimpleTrigger && tg.getFullName().equals("tgroup1.trigger1_1")) {
						// 重新调度关联该 trigger 的任务
						scheduler.rescheduleJob(triggers[j], triggerGroups[i], tg);
					}
				}
			}
			scheduler.start();
		} catch(Exception e) {

		}
	}
}
```

> [!warning] 重要坑（必背）
> **如果使用数据库持久化方式，运行一次 job 后，再次运行会报错**——**因为每次调用 `scheduler.scheduleJob()` 时，Quartz 都会将 `JobDetail` 和 `Trigger` 的信息保存在数据库中，如果数据库中有同名的 `JobDetail` 和 `Trigger`，异常就产生了。**

> [!warning] 原文笔误标注
> 原文写作 `scheduler.getTriggerGroupName()`（缺 `s`）与 `scheduler.reschedulJob(...)`（缺 `e`），正确分别为 **`getTriggerGroupNames()`** 与 **`rescheduleJob(...)`**，本笔记已还原。

### 13.2.6 监听器

> [!note] 定位与三类监听器
> **当某个事件发生时，监听器提供了一种方便且非侵入的机制来获得这一通知。**
> **Quartz 提供了三种类型的监听器：监听 Job、监听 Trigger、监听 Scheduler 自身。**

#### 13.2.6.1 实现监听

**三步实现监听：**

1. **创建一个 Java 类实现监听器接口**；
2. **用你的应用中特定的逻辑实现监听器接口的所有方法**（**有些方法不感兴趣的话，可以进行空实现**）；
3. **注册监听器**——**监听器要接收到方法回调，Scheduler 必须能够获知监听实例，这是通过注册监听器实现的**。

#### 13.2.6.2 全局监听器与非全局监听器

| 类型 | 接收范围 | 特性 |
|---|---|---|
| **全局监听器** | **能接受所有的 Job / Trigger 的事件通知** | **全局监听器是主动意识的，它们监听任何事件** |
| **非全局监听器（标准监听器）** | **只能接收到那些在其上已注册了监听器的 Job 和 Trigger 事件** | **非全局监听器是被动意识的**，它们**在所关注的 trigger 或 job 执行前什么事也不做**；**比全局监听器而言更适用于修改或增加 Job 执行的工作，类似装饰器** |

> [!warning] 原文编号缺失
> 原文本节列表中「2、实现监听」之后**直接到「4、全局监听器和非全局监听器」，缺 3**，如实标注。

#### 13.2.6.3 监听 Job 事件

```java
public interface JobListener {
	public String getName();
	public void jobToBeExecuted(JobExecutionContext context);
	public void jobExecutionVetoed(JobExecutionContext context);
	public void jobWasExecuted(JobExecutionContext context, JobExecutionException jobException);
}
```

| 方法 | 调用时机 |
|---|---|
| `getName()` | **返回一个字符串用以说明 `JobListener` 的名称**。**对于注册为全局的监听器，`getName()` 主要用于记录日志**；**对于由特定 Job 引用的 `JobListener`，注册在 `JobDetail` 上的监听器名称必须匹配从监听器上 `getName()` 方法的返回值** |
| `jobToBeExecuted()` | **Scheduler 在 `JobDetail` 将要执行时调用这个方法** |
| `jobExecutionVetoed()` | **Scheduler 在 `JobDetail` 即将被执行，但又被 `TriggerListener` 否决了时调用这个方法** |
| `jobWasExecuted()` | **Scheduler 在 `JobDetail` 被执行后调用这个方法** |

**注册方式：**

```java
// a. 注册全局的 JobListener
scheduler.scheduleJob(jobDetail, trigger);
JobListener jobListener = new SimpleJobListener("SimpleJobListener");
scheduler.addGlobalJobListener(jobListener);   // 全局
scheduler.start();

// b. 注册非全局的 JobListener
JobListener jobListener = new SimpleJobListener("SimpleJobListener");
scheduler.addJobListener(jobListener);         // 非全局
jobDetail.addJobListener(jobListener.getName());
scheduler.scheduleJob(jobDetail, trigger);
scheduler.start();
```

> [!warning] 顺序强制（必背）
> 1. **对于非全局的 `JobListener`，它应该在任何引用到它的 `JobDetail` 使用 `scheduleJob()` 或者是 `addJob()` 方法之前被注册。**
> 2. **接下来，`JobListener` 的名字要被设置给 `JobDetail`——注意是名字不是实例**，它通过调用 `addJobListener` 方法并传入名称来完成，**它的名称必须是 `jobListener.getName()` 的返回值**。
> 3. **否则，Scheduler 不能根据名称找到监听器，它会抛出一个 `SchedulerException` 异常。**
> 4. **这两步顺序不能颠倒，之后才能使用 `scheduleJob` 将 `jobDetail` 注册给 scheduler。**

> [!warning] 原文矛盾标注
> 接口定义中方法名写作 **`jobExecutedVetoed`**（`Executed`），而随后的解释文字写作 **`jobExecutionVetoed`**（`Execution`）。**原文前后不一致**；Quartz 实际方法名为 **`jobExecutionVetoed`**，本笔记按后者还原并标注。

#### 13.2.6.4 监听 Trigger 事件

```java
public interface TriggerListener {
	public String getName();
	public void triggerFired(Trigger trigger, JobExecutionContext context);
	public boolean vetoJobExecution(Trigger trigger, JobExecutionContext context);
	public void triggerMisfired(Trigger trigger);
	public void triggerComplete(Trigger trigger, JobExecutionContext context, int triggerInstructionCode);
}
```

| 方法 | 语义 |
|---|---|
| `getName()` | **和 `JobListener` 一样，返回一个字符串用于说明监听器的名称**。**对于非全局的 `TriggerListener`，在 `addTriggerListener()` 方法给定的名称必须与监听器的 `getName()` 返回值一样** |
| `triggerFired()` | **当与监听器相关联的 trigger 被触发（进入 trigger 前），Job 上的 `execute()` 方法将要被执行时，Scheduler 就调用这个方法**。**在全局 `TriggerListener` 下，这个方法为所有 Trigger 调用** |
| `vetoJobExecution()` | **在 Trigger 触发后（离开 trigger 时），Job 将要被执行时由 Scheduler 调用这个方法**。**`TriggerListener` 给了一个选择否决 Job 的执行**。**假如返回 `true`，这个 Job 将不会为此次 Trigger 触发而得到执行** |
| `triggerMisfired()` | **Scheduler 调用这个方法是在 Trigger 错过触发时**。**应当关注这个方法的逻辑**——**当出现需要错过触发的 Trigger 时，长逻辑会导致骨牌效应**。**因此尽量保持这个方法小** |
| `triggerComplete()` | **Trigger 被触发并且完成了 Job 的执行时，Scheduler 调用这个方法** |

**注册：**

```java
// ② 注册一个全局的 TriggerListener
TriggerListener triggerListener = new SimpleTriggerListener("aaa");
scheduler.addGlobalTriggerListener(triggerListener);
Trigger trigger = TriggerUtils.makeSecondlyTrigger(10);
...
scheduler.scheduleJob(jobDetail, trigger);
scheduler.start();

// ③ 注册非全局 TriggerListener
TriggerListener triggerListener = new SimpleTriggerListener("aaa");
scheduler.addTriggerListener(triggerListener);
Trigger trigger = TriggerUtils.makeSecondlyTrigger(10);
...
trigger.addTriggerListener(triggerListener.getName());
scheduler.scheduleJob(jobDetail, trigger);
scheduler.start();
```

> [!warning] 原文笔误标注
> 原文多处写作 `scheduler.schedulerJob(...)`，正确方法名为 **`scheduler.scheduleJob(...)`**，本笔记已还原。

#### 13.2.6.5 监听 Scheduler 事件

```java
public interface SchedulerListener {
	public void jobScheduled(Trigger trigger);
	public void jobUnscheduled(String triggerName, String triggerGroup);
	public void triggerFinalized(Trigger trigger);
	public void triggersPaused(String triggerName, String triggerGroup);
	public void triggersResumed(String triggerName, String triggerGroup);
	public void jobsPaused(String jobName, String jobGroup);
	public void jobsResumed(String jobName, String jobGroup);
	public void schedulerError(String msg, SchedulerException cause);
	public void schedulerShutdown();
}
```

| 方法 | 语义 |
|---|---|
| `jobScheduled` / `jobUnscheduled` | **Scheduler 中有新的 `JobDetail` 部署或卸载时调用这两个相应的方法** |
| `triggerFinalized` | **当一个 Trigger 来到了再也不会触发的状态时调用这个方法** |
| `triggersPaused` | **当一个 Trigger 或 Trigger 组被暂停时**。**假如是 Trigger 组的话，`triggerName` 参数将为 `null`** |
| `triggersResumed` | **发生在一个 Trigger 或 Trigger 组从暂停中恢复时**。**假如是 Trigger 组的话，`triggerName` 参数将为 `null`** |
| `jobsPaused` | **当一个或一组 `JobDetail` 暂停时调用这个方法** |
| `jobsResumed` | **当一个或一组 Job 从暂停上恢复时调用这个方法**。**假如是一个 Job 组，`jobName` 参数为 `null`** |
| `schedulerError` | **在 Scheduler 的正常运行期间产生一个严重的错误时调用**。典型情形：**初始化 job 类的问题、试图去找到下一个 Trigger 的问题、jobStore 中重复的问题、数据存储连接的问题**。**你可以使用 `SchedulerException` 的 `getErrorCode()` 或者 `getUnderlyingException()` 方法获得更详细的错误信息** |
| `schedulerShutdown` | **Scheduler 调用这个方法通知 `SchedulerListener`：Scheduler 将要关闭** |

**使用方式：**

```java
scheduler = StdSchedulerFactory.getDefaultScheduler();
SchedulerListener schedulerListener = new SimpleSchedulerListener();
scheduler.addSchedulerListener(schedulerListener);
scheduler.start();
JobDetail jobDetail = ....
Trigger trigger = ...
scheduler.scheduleJob(jobDetail, trigger);
```

> [!note] 启动顺序的用意（必背）
> **Scheduler 创建后是在 Job 注册之前启动的**，这使得 **job 部署时 `SchedulerListener` 的 `jobScheduled()` 方法能得到调用**；**trigger 被定义为只执行两次，也在 Scheduler 创建之后被注册，能强制 `triggerFinalized` 方法被调用，因为 Trigger 不再有机会触发。**

> [!warning] 原文笔误标注
> 原文把接口声明写作 `public class SchedulerListener`（应为 `interface`），且参数写作 `jobScheduled(Trigger tirgger)`（`tirgger` 拼写倒置），本笔记已还原。

#### 13.2.6.6 监听器中的线程使用

> [!warning] 线程模型（必背）
> 1. **监听器的方法的时序是固定的，即一个方法执行完再执行另一个方法。**
> 2. **在 Job 执行前后，调用 Job 的 `execute()` 方法的同一个线程被用于调用 `JobListener` 和 `TriggerListener` 的方法。**
> 3. **不应该在监听器中实现一个长运行逻辑，因为监听器方法的线程和执行 Job 是同一个线程。**

**监听器的应用场合（原文列举）：**

| # | 场合 |
|---|---|
| a | **Quartz 自带的监听器接口的插件可以用于记录所有的 Job 的日志和触发历史**：分别为 **`org.quartz.plugins.history.LoggingJobHistoryPlugin`** 和 **`org.quartz.plugins.history.LoggingTriggerHistoryPlugin`** |
| b | **捕获错过的触发和重新部署** |
| c | **成功执行完一个 Job 后发送一个 e-mail** |
| d | **基于数据库中设置的标记否决 Job 的执行** |
| f | **基于一个 Job 的执行成功或失败部署其他的 Job** |
| g | **基于一个 Job 的实际运行时间** |

> [!warning] 原文笔误标注（2 处）
> 1. 原文 a 中写作 **`LoggingJobHistory`**（缺 `Plugin` 后缀），后文 13.2.7 中写作 `LoggingJobHistoryPlugin`，本笔记统一为后者。
> 2. 场合编号从 d **直接跳到 f，缺 e**，如实标注。

### 13.2.7 Quartz 插件

> [!note] 定位
> **Quartz 框架提供了几种用于扩展平台能力的方式。其中有监听器，另外就是以 Quartz 插件的方式。**
> **一个 Quartz 插件就是一个实现了 `org.quartz.spi.SchedulerPlugin` 接口的 Java 类，并且被作为插件注册给了 Scheduler。**

#### 13.2.7.1 SchedulerPlugin 接口

```java
public interface SchedulerPlugin {
	public void initialize(String name, Scheduler scheduler) throws SchedulerException;
	public void start();
	public void shutdown();
}
```

**`SchedulerPlugin` 的方法是在 Scheduler 的初始化和启动期间被调用，Scheduler 会调用每一个已注册插件的三个方法。**

**`initialize()` 方法：**
- **在 Scheduler 的创建期间被调用**——**当 `StdSchedulerFactory` 的 `getScheduler()` 方法被调用后，这个工厂就调用所有注册的插件 `initialize()` 方法**。
- **插件不能同 `DirectSchedulerFactory` 一起使用。**
- **虽然 Scheduler 作为 `initialize()` 的参数，但它此时并未完全创建好，因此它和 Scheduler 交互的时候应该尽量保持短的时间。例如，不应该试图在 `initialize()` 方法中去部署任何 Job。**
- **假如初始化插件的时候发生了问题，你应当抛出一个 `org.quartz.SchedulerConfigException` 异常，这个异常是 `SchedulerException` 的子类**——**这能阻止插件的继续加载，并停止了它与 Scheduler 后面的交互**。

**`start()` 方法：**
- **Scheduler 实例调用 `start()` 方法让插件知道它可以执行任何需要的启动动作了。例如，假如你有 Job 要部署，那个时候就可以部署它们了。**

**`shutdown()` 方法：**
- **被调用来通知插件 Scheduler 将要关闭了。这是给插件一个清理资源的时机，如数据库链接等。**

> [!warning] 重要限制（必背）
> **Scheduler 不会作为参数传递给 `start()` 和 `shutdown()`**——**如果需要在这两个方法中访问 Scheduler，必须把 scheduler 存放在插件的一个实例变量中，并在 `initialize()` 方法激活的时候将传递给该方法作为参数的 Scheduler 赋给实例变量**。

#### 13.2.7.2 创建 Quartz 插件

- **当 `SchedulerFactory` 首次初始化的时候，从 `quartz.properties` 文件中搜寻你所配置的 Quartz 插件，创建这个插件的实例**——**这个插件必须有一个无参的构造方法**，**它是通过 `java.lang.Class` 的 `newInstance()` 方法创建插件的实例**。

**示例：`JobLoaderPlugin`（从目录加载所有 Job XML）**

```java
public class JobLoaderPlugin implements SchedulerPlugin {
     // The directory to load jobs from
     private String jobsDirectory;

     // An array of File objects
     private File[] jobFiles = null;

     private String pluginName;

     private Scheduler scheduler;

     private boolean validateXML = true;

     private boolean validateSchema = true;

     public JobLoaderPlugin() {
     }

     public void initialize(String name, final Scheduler scheduler)
               throws SchedulerException {

          this.pluginName = name;
          this.scheduler = scheduler;

          logger.debug("Registering Plugin " + pluginName);
          // Load the job definitions from the specified directory
		  loadJobs();
	}
	private void loadJobs() throws SchedulerException {
		 File dir = null;
		 // Check directory
		 if (getJobsDirectory() == null || !(dir = new File(getJobsDirectory())).exists()) {
			  throw new SchedulerConfigException(
						"The jobs directory was missing " + jobsDirectory);
		 }
		 logger.info("Loading jobs from " + dir.getName());
		 // Only XML files, filtering out any directories
		 this.jobFiles = dir.listFiles(new XMLFileOnlyFilter());
	}

	public void start() {
		 processJobs();
	}

	public void shutdown() {
		 // nothing to clean up
	}

	public void processJobs() {
		 // There should be at least one job
		 if (getJobFiles() == null || getJobFiles().length == 0) {
			  return;
		 }

		 JobSchedulingDataProcessor processor =
			  new JobSchedulingDataProcessor(
				   true, isValidateXML(), isValidateSchema());

		 int size = getJobFiles().length;
		 for (int i = 0; i < size; i++) {
			  File jobFile = getJobFiles()[i];

			  String fileName = jobFile.getAbsolutePath();
			  logger.debug("Loading job file: " + fileName);

			  try {
				  processor.processFileAndScheduleJobs(
					   fileName, scheduler, true);
			  } catch (Exception ex) {
				   logger.error("Error loading jobs: " + fileName);
				   logger.error(ex);
			  }
		  }
   }
}
```

**③ 扩展思路（原文给出）：**

- **`org.quartz.plugins.xml.JobInitializationPlugin` 插件负责搜索 `quartz_job.xml` 文件并从中加载 Job 和 Trigger 信息。**
- **不从数据库而是从 XML 加载 job 信息，在开发阶段很有用。**
- **可以扩展该插件的思路：用一个目录来存储 Job XML 文件，然后使用一个插件，Scheduler 就会加载任何存在的 Job 文件了。这允许你在 Scheduler 启动时简单从指定的目录中添加或移除 Job 文件来增加或删除 Job。**
- **`loadJobs()` 方法使用从 `quartz.properties` 文件传入的 `jobsDirectory` 所指示的目录中获取所有 xml 文件。此时 scheduler 还没有初始化好，因此不能在此时部署 job。**
- **`processJobs()` 方法对 Job 文件的处理是通过一个 `JobSchedulingDataProcessor` 实例来完成的。调用 `processFileAndScheduleJobs()` 方法并传入文件名、Scheduler 实例和一个布尔值告诉它是否覆盖已有的 Job。调用完成后，该 job 就被部署了。**

> [!warning] 原文笔误标注
> 原文此处文件名写作 **`quartz_job.xml`**（单数），而 13.2.7.6 与 13.2.11 中写的是 **`quartz_jobs.xml`**（复数）。**原文前后不一致**，本笔记照原文各自保留并标注。

#### 13.2.7.3 注册你的插件

```properties
org.quartz.plugin.<pluginName>.class = <fully_qualified_class_name_of_plugin>
```

- **Quartz 通过找寻 `org.quartz.plugin.<pluginName>.class` 这个关键词项，接着试图初始化等号右边的类的实例，并假定它是一个插件。**
- **格式：`<plugin prefix>.<pluginName><.class>=<fully qualified Plugin class name>`**
  - **`<plugin prefix>` 总是 `org.quartz.plugin`**；
  - **`<pluginName>` 是你指派的唯一的名字**；**要指定插件类，使用后缀 `.class`**；
  - **右边是插件类的全限名**。

#### 13.2.7.4 向插件传递参数

- **多数插件需要配置，并不希望进行硬编码。通过在 `quartz.properties` 进行配置提供参数是好方法。**
- **Scheduler 寻找所有能匹配如下格式的其他属性：**

```properties
<plugin prefix>.<plugin name>.<property name>=<some value>
```

```properties
org.quartz.plugin.jobLoader.jobsDirectory = c://test
```

> [!warning] 两条限制（必背）
> 1. **这些属性都必须是插件类的 JavaBean 属性，也就是必须有对应的 set/get 方法。**
> 2. **Quartz 框架可以把属性值转换成插件指定的类型——假定是原始类型，它能将 `1` 转换成 `int`，但是不能转换为 `Integer`。**

#### 13.2.7.5 使用多个插件

> [!warning] 顺序问题
> **可以在 `quartz.properties` 中注册多个插件。然而，加载和初始化的顺序却不能保证。**
> **为了规避这一限制，可以创建一个 Quartz 插件作为「父插件」，然后以给定的顺序加载其他多个插件。**

```properties
org.quartz.plugin.parentPlugin.class = com.sjw.quartz.chapter8.ParentPlugin
org.quartz.plugin.parentPlugin.childPluginNames
= org.quartz.plugins.history.LoggingJobHistoryPlugin,org.quartz.plugin.history.LoggingTriggerHistoryPlugin
```

```java
public class ParentPlugin implements SchedulerPlugin {
    // A list of child plug-ins
    private List childPlugins = new ArrayList();

    private String childPluginNames;
    private String pluginName;
    private Scheduler scheduler;

    public ParentPlugin() {
    }

	public void initialize(String name, final Scheduler scheduler)
              throws SchedulerException {
         this.pluginName = name;
         this.scheduler = scheduler;

         logger.info("Searching for child plugins to load");

         // The child plug-ins are comma-separated
         StringTokenizer tokenizer =
              new StringTokenizer(childPluginNames, ",");

         while (tokenizer.hasMoreElements()) {
              String pluginClassname = tokenizer.nextToken();

              try {
                   Class pluginClass = Class.forName(pluginClassname);
                   Object obj = pluginClass.newInstance();

                   // Make sure the specified class is a plug-in
                   if (obj instanceof SchedulerPlugin) {
                        // Initialize the Plugin
                        SchedulerPlugin childPlugin = (SchedulerPlugin) obj;
                        childPlugin.initialize(pluginClassname, scheduler);
                        // Store the child plug-in in the list
                        childPlugins.add(childPlugin);
                   } else {
                        // Skip loading class
                        logger.error("Class is not a plugin " + pluginClass);
                   }
              } catch (Exception ex) {
                   // On error, log and go to next child plug-in
                   logger.error("Error loading plugin " + pluginClassname, ex);
              }
         }
    }
    public void start() {
         int size = childPlugins.size();
         for (int i = 0; i < size; i++) {
              SchedulerPlugin childPlugin = ((SchedulerPlugin) childPlugins.get(i));
              logger.info("Starting Child Plugin " + childPlugin);
              childPlugin.start();
         }
    }
    public void shutdown() {
         int size = childPlugins.size();
         for (int i = 0; i < size; i++) {
              SchedulerPlugin childPlugin = ((SchedulerPlugin) childPlugins.get(i));
              logger.info("Stopping Plugin " + childPlugin);
              childPlugin.shutdown();
         }
    }
}
```

#### 13.2.7.6 Quartz 工具插件

**① `JobInitializationPlugin`**

- **它的作用是从一个 XML 文件中加载 Job 和 Trigger 信息（默认文件名是 `quartz_jobs.xml`）**。
- **你可以通过 `quartz.properties` 文件中为这个插件设定 `filename` 参数来配置文件名。**

**② `JobInitializationPluginMultiple`**

- **它类似于上面的插件，它支持从多个 xml 上加载而非一个，通过文件名逗号分隔。**
- **这个插件有一个用处是它能够定期扫描 xml 是否修改，并在有改变时重新加载 Job 信息。**
- **它是通过 `org.quartz.jobs.FileScanListener` 来加入这一行为。**

**③ `LoggingJobHistoryPlugin`**

- **它是用来记录 job 的日志历史的，应用的是 commons-logging 框架。这包括 Job 的执行还有任何 Job 被否决的日志。**
- **这个插件允许配置日志消息，但也提供了默认的消息格式。格式可以指定 Job 的哪些字段会包括在消息中。能为下列事件提供分离的消息格式：**

| 消息属性 | 触发事件 |
|---|---|
| `jobFailedMessage` | **在 job 执行失败时记录** |
| `jobSuccessMessage` | **在 job 完成执行时记录** |
| `jobToBeFiredMessage` | **在 job 即将执行时记录** |
| `jobWasVetoedMessage` | **在 job 要被否决时记录** |

```properties
org.quartz.plugin.jobHistory.class=org.quartz.plugins.history.LoggingJobHistoryPlugin
org.quartz.plugin.jobHistory.jobToBeFiredMessage=Job {0} is about to be fired at: {2, date, HH:mm:ss MM/dd/yyyy}
```

**Job 消息格式可用的数据元素：**

| 元素 | 数据类型 | 描述 |
|---|---|---|
| 0 | `String` | **Job 的名称** |
| 1 | `String` | **Job 组的名称** |
| 2 | `Date` | **当前日期** |
| 3 | `String` | **Trigger 的名称** |
| 4 | `String` | **Trigger 组的名称** |
| 5 | `Date` | **调度的触发时间** |
| 6 | `Date` | **调度的下一触发时间** |
| 7 | `Integer` | **`JobExecutionContext` 的触发次数** |

**④ `LoggingTriggerHistoryPlugin`**

- **这个插件相当于 Job 的历史插件，只是它用于 Trigger 的历史信息。可以为如下 Trigger 事件提供日志消息格式：**

| 消息属性 | 触发事件 |
|---|---|
| `triggerCompleteMessage` | **在 Trigger 完成了所有的触发再也不被触发时记录** |
| `triggerFireMessage` | **在 Trigger 触发时记录** |
| `triggerMisfiredMessage` | **在错过触发之后记录** |

**Trigger 消息格式可用的数据元素：**

| 元素 | 数据类型 | 描述 |
|---|---|---|
| 0 | `String` | **Trigger 的名称** |
| 1 | `String` | **Trigger 组的名称** |
| 2 | `Date` | **调度的触发时间** |
| 3 | `Date` | **Trigger 下一次触发时间** |
| 4 | `Date` | **Trigger 实际触发时间** |
| 5 | `String` | **Job 的名称** |
| 6 | `String` | **Job 组的名称** |
| 7 | `Integer` | **`JobExecutionContext` 的触发次数** |

**⑤ `ShutdownHookPlugin`**

- **这个插件捕获 JVM 的关闭事件并强制关闭 Scheduler。**
- 目的：**主要是让 Scheduler 能执行一个「干净」的关闭。**
- 机制：**当这个插件的 `initialize()` 方法被调用时，它会加入一个新的 `java.lang.Thread` 到 JVM 中。** JVM 获取到关闭事件由两个事件之一所导致：
  - **当最后一个非守护线程退出或调用了 `System.exit()` 方法时的程序正常退出**；
  - **JVM 响应用户输入后被终止，如用户按下了 Ctrl+C，或是系统范围的事件，像用户注销或系统关闭。**
- **当 JVM 获取到关闭通知后，它对关闭线程执行一次回调并给这个线程以运行的机会。对 `ShutdownHookPlugin` 来说，`run()` 方法就会调用 Scheduler，并告诉它作出关闭操作。**
- **默认时，会传递一个布尔值 `true` 来调用 Scheduler 的 `shutdown()` 方法（要在 `quartz.properties` 中配置 `ShutdownHookPlugin` 的属性 `cleanShutdown` 为 `false` 才改变）**——**这就等于告诉 Scheduler 执行一个「干净」的关闭，这意味着 Scheduler 将要等待所有正在执行着的 Trigger 结束后才停止。**

> [!warning] 原文语句不通标注
> 原文「默认时，会传递一个布尔值 `true` 来调用 Scheduler 的 `shutdown()` 方法**（就要在 quartz.properties 中配置 ShutdownHookPlugin 的属性 cleanShutdown 为 false）**」——括号内容表示**取消干净关闭**应把 `cleanShutdown` 设为 `false`，与前后文语义衔接生硬，本笔记按此义重述并标注原文表述不清。

### 13.2.8 Quartz RMI

#### 13.2.8.1 为什么把 RMI 和 Quartz 相结合

- **一种情况是：有这样一个调度器，它要应多个客户端请求进行动态 Job 部署。**
- **由于客户端程序在自己所在的地址空间或者 JVM 中需要以一种方式与调度器交谈，因此借助 RMI，运行在一个地址空间（或 JVM）的对象可自由调用另一 JVM 对象。**

#### 13.2.8.2 RMI 概览

| # | 要点 |
|---|---|
| ① | **RMI 是一种允许运行在一个地址空间的对象与另一地址空间的对象进行通信的机制。这两个地址空间可能存在于同一机器上或者不在同一机器上，它是一种面向对象的远程过程调用机制（RPC）** |
| ② | **RMI 是基于职责分离的**——**接口定义与实现分离，允许一个主要关注于接口定义的客户端与实现了接口定义的服务端分离（可能是物理的）**。**客户端有一个接口，通过接口可以调用服务，然而服务的实现是驻留在另一台机器上的**。**因此，客户端调用一个对象上的方法时，实际上是调用客户端 JVM 的一个代理方法，这个代理知道如何与服务器端通信** |
| ③ | **每个 Java RMI 都包括以下三个部分** |

**RMI 的三个组成部分：**

| 组成 | 职责 |
|---|---|
| **a. RMI 服务器** | **责任是创建服务对象（客户端要调用其上的方法）并使之对于远程客户端可见**。**RMI 服务器跑在一个标准的 JVM 中**。**这些服务对象也是标准的 Java 对象，不仅提供远程调用，也能在本地调用** |
| **b. RMI 客户端** | **是一个运行在不同于服务器的 JVM 的 Java 程序**。**它可以是与 RMI 服务端同一台机器，或者是分布在不同的机器上**。**客户端程序通过从 RMI 注册表中查找获取到服务对象的引用** |
| **c. RMI 对象注册表** | **RMI 客户端和服务器都要用 RMI 对象注册表**。**当服务端想要一个对象对远程客户端可用时，它就要把这个对象（连同一个唯一名称）注册到注册表上**。**服务对象注册之后，RMI 客户端在这个对象上调用的方法就能被找到了** |

**④ RMI 必须具备的：使用 `RMISecurityManager`**

- **为了保证安全性，RMI 服务程序必须安装一个特定的安全管理器，叫做 `RMISecurityManager`。它运用了 java 安全策略文件来决定什么权限应赋予 RMI 应用。**
- **默认的，Java 查找 `JRE_HOME/lib/security` 目录下的 `java.security` 策略文件。**
- **一个策略文件的配置条目如下：**

```
grant { permission java.security.ALLPermission; };
```

- 说明：**赋予了程序完全的访问权限，一般是让程序先工作起来，再紧缩你的安全策略。**

#### 13.2.8.3 创建 Quartz RMI 服务端

| 属性 | 默认值 | 说明 |
|---|---|---|
| `org.quartz.scheduler.rmi.export` | **`false`** | **假设要使 quartz 调度器作为一个可用的 RMI 对象，这个标记必须设置为 `true`** |
| `org.quartz.scheduler.rmi.registerHost` | **`localhost`** | **这是运行 RMI 注册表所在的主机** |
| `org.quartz.scheduler.rmi.registerPort` | **`1099`** | **这是 RMI 注册服务监听所用的端口（通常是 1099）** |
| `org.quartz.scheduler.rmi.createRegister` | **`never`** | **这项决定了 Quartz 是否会创建 RMI 注册服务**。**如果不希望 Quartz 创建服务就设置为 `false` 或 `never`**；**如果希望 Quartz 首先尝试去使用已经存在的注册服务，如果失败的话就自行创建一个，就设置为 `true` 或 `as_needed`**。**假如注册服务创建好了，它会使用给定的 `registryPort` 绑定到所给的 `registerHost` 上**。**假如配置了服务端自动启动注册服务，那么 RMI 注册服务器与 RMI 服务端就是同一个机器上的** |
| `org.quartz.scheduler.rmi.serverPort` | **`-1`** | **这是 Quartz 调度器所绑定的端口号，其中监听到来的连接**。**默认，RMI 服务会随机选择一个端口号作为调度器绑定到 RMI 注册服务的端口** |

> [!warning] 原文笔误标注
> 原文表格中把 `org.quartz.scheduler` 写作 **`org.quartz. shceduler`**（含空格且 `shceduler` 拼写倒置），本笔记已还原。另 `export fasle(默认值)` 中 `fasle` 应为 `false`。

#### 13.2.8.4 创建 RMI 客户端

| 属性 | 默认值 | 说明 |
|---|---|---|
| `org.quartz.scheduler.rmi.proxy` | **`false`** | **假如希望连接到远程服务器端设为 `true`，同时指定 rmi 注册服务器进程所在的地址和端口** |
| `org.quartz.scheduler.rmi.registryHost` | **`localhost`** | **运行 RMI 注册服务所在主机** |
| `org.quartz.scheduler.rmi.registryPort` | **`1099`** | **运行 RMI 注册服务所监听的端口** |
| `org.quartz.scheduler.instanceName` | — | **在 RMI 客户端和服务器端必须一致。否则，客户端将无法在注册服务中查找到服务对象** |

#### 13.2.8.5 RMI 示例代码

```java
public class QuartzRMI {
	// 创建 RMI 服务端，除了设置 RMISecurityManager，基本代码没变化，全是因为配置文件。
	public void runServer() throws Exception {
		/*
		 * 为清晰起见，把 quartz.properties 文件更名为 server.properties。这时候要告诉 Quartz RMI
		 * 服务端去加载新命名的文件而不是默认的 quartz.properties 文件
		 */
		System.setProperty("org.quartz.properties", "server.properties");

		// 我们加载了一个新的安全管理器(SecurityManager)，以便能够赋予 RMI 服务端必须的权限
		if (System.getSecurityManager() == null) {
			System.setSecurityManager(new java.rmi.RMISecurityManager());
		}
		Scheduler scheduler = StdSchedulerFactory.getDefaultScheduler();
		scheduler.start();
		// 服务器被设置成控制台运行的，因此一旦调度器启动之后，直至用户在控制台上键入 exit。
		BufferedReader rdr = new BufferedReader(
				new InputStreamReader(System.in));
		while (true) {
			System.out.print("Type 'exit' to shutdown server: ");
			if ("exit".equals(rdr.readLine())) {
				break;
			}
		}
		scheduler.shutdown(true);
	}

	public void runClient() throws Exception {
		/*
		 * 把 quartz.properties 文件更名为 client.properties 告诉客户端从更名后的文件中加载属性。
		 */
		System.setProperty("org.quartz.properties", "client.properties");

		/*
		 * 无需告诉客户端需要一个远程调度器。StdSchedulerFactory 中的代码会判断如果需要 rmiProxy 为 true 时，
		 * 一个新的 RemoteScheduler 将被初始化并返回。
		 */
		Scheduler scheduler = StdSchedulerFactory.getDefaultScheduler();
		JobDetail job = new JobDetail("remotelyAddedJob", "default",
				ScanDirectoryJob.class);
		JobDataMap map = new JobDataMap();
		map.put("msg", "Your remotely added job has executed!");
		job.setJobDataMap(map);
		CronTrigger trigger = new CronTrigger("remotelyAddedTrigger",
				"default", "remotelyAddedJob", "default", new Date(), null,
				"/5 * * ? * *");
		scheduler.scheduleJob(job, trigger);
	}
}
```

> [!note] 两个关键机制
> 1. **通过 `System.setProperty("org.quartz.properties", "server.properties")`** 切换配置文件名——这正是 13.2.3.5 中「检查 `System.getProperty("org.quartz.properties")`」这条加载规则的实战用法。
> 2. **客户端无需显式声明远程**——**`StdSchedulerFactory` 中的代码会判断：如果 `rmi.proxy` 为 `true`，一个新的 `RemoteScheduler` 将被初始化并返回。**

### 13.2.9 在 J2EE 容器中使用 Quartz

**1. 修改 `web.xml`：**

```xml
<servlet>
	<servlet-name>QuartzServlet</servlet-name>
	<servlet-class>org.quartz.ee.servlet.QuartzInitializerServlet</servlet-class>
	<load-on-startup>1</load-on-startup>
</servlet>

<servlet-mapping>
	<servlet-name>QuartzServlet</servlet-name>
	<url-pattern>/servlet/QuartzServlet</url-pattern>
</servlet-mapping>
```

- **因为 `<load-on-startup>` 为 1，表示 J2EE 容器启动时 servlet 自动加载和初始化。因此配置的 job 会自动启动。**
- **通过这个 servlet 去启动 Quartz 调度器，我们规避了容器中创建线程的约束，因为容器允许 servlet 去创建用户线程。**
- **另外，`QuartzInitializerListener` 实现了 `javax.servlet.ServletContextListener` 接口，它可以替代 `QuartzInitializerServlet`。**

**2. 将 `quartz.properties` 文件放入到 Web 应用的 `WEB-INF/classes` 目录中去。**

**3. 将 `quartz_jobs.xml` 文件放入到 Web 应用的 `WEB-INF/classes` 目录中去。**

> [!warning] 原文笔误标注（2 处）
> 1. 原文 `<servlet-name>` 写作 **`QuartzServlert`**（`Servlert` 拼写倒置），而 `<servlet-mapping>` 中写作 `QuartzServlet`——**同一份配置里前后不一致**，本笔记统一为 `QuartzServlet`。
> 2. 原文写作 `java.servlet.ServletContextListener`，正确包名是 **`javax.servlet.ServletContextListener`**（缺 `x`），本笔记已还原。

### 13.2.10 Quartz 应用集群

#### 13.2.10.1 Quartz 应用集群的好处

| 好处 | 定义 |
|---|---|
| **① 高可用性** | **指以高百分率的时间服务于客户**。**一个应用经常失败但仍然可达到高可用性；另一方面，一个应用可能只宕掉一次但是随后处在宕机状态很长时间，可用性就低了**。**因此，计量可用性不是应用的宕机次数，而是宕机状态经历的总时间** |
| **② 伸缩性** | **意味着为增进自身的能力，可以动态增加新的资源（如硬件）到应用环境中的能力**。**在一个可伸缩的应用中，为达到增进能力的做法不涉及到改变代码或是设计** |
| **③ 负载均衡** | **Quartz 使用随机算法提供最低限度负载均衡的能力**。**集群中的每个 scheduler 实例尝试以 Scheduler 所允许尽量快的速度触发已部署的 Trigger**。**Scheduler 实例通过触发自己的 Trigger 来竞争（使用数据库）得到执行 Job 的权利**。**当某个 Job 的 Trigger 被触发时，别的 Scheduler 实例就不再试图触发这一 Trigger 了，直到下一次触发时间的到来** |

#### 13.2.10.2 Quartz 集群是如何工作的

**① 节点特性（必背）：**

- **一个 Quartz 集群中的每个节点是一个独立的 Quartz 应用，它又管理着其他的节点。**
- **必须对每个节点单独地启停。**
- **不像许多应用服务器的集群，独立的 Quartz 节点并不与其他的节点或是管理节点通信**——**Quartz 集群是通过数据库表来感知到另一应用的**。
- **Quartz 集群仅能使用 JDBC JobStore 工作，而不能使用 `RAMJobStore`。**

**② Quartz Scheduler 在集群中的启动：**

- **Quartz Scheduler 自身察觉不到被集群的，只有配置给 Scheduler 的 JDBC JobStore 才知道。**
- **当 Quartz Scheduler 启动时，它调用 JobStore 的 `schedulerStarted()` 方法**——顾名思义，**它告诉 JobStore：Scheduler 已启动了**。
- **`schedulerStarted()` 方法在 `JobStoreSupport` 类中被实现**。**`JobStoreSupport` 类使用 `quartz.properties` 文件中适当的设置确定 Scheduler 实例是否参与到集群中。**
- **假如配置了集群，一个新的 `ClusterManager` 类的实例就被创建、初始化并启动**。**`ClusterManager` 在 `JobStoreSupport` 中是一个内部类，它继承了 `Thread`，定期运行，对 Scheduler 实例执行检入的功能**。**Scheduler 也要查看是否有任何一个别的集群节点失败了**。
- **检入操作发生的周期是基于一个配置属性的**（即 `clusterCheckinInterval`）。

**③ 侦测失败的 Scheduler 节点：**

- **当一个 Scheduler 实例执行检入的例程时，它会查看是否有其他的 Scheduler 实例在达到它们所预期的时间还未检入。**
- **这是通过检查 `SCHEDULER_STATE` 表并寻找 Scheduler 记录在 `LAST_CHECK_TIME` 列的值是否早于 `org.quartz.jobStore.clusterCheckinInterval` 属性值。**
- **如果一个或多个节点还没有检入，那么运行中的 Scheduler 就假定它们失败了。**

**④ 时钟同步（重要）：**

- **如果在时钟不同步的节点上运行，会得到异常的结果。**
- **这是因为节点通过时间戳通知其他的实例它自己的最后入检时间：**
  - **假如时钟过快，那么运行中的 Scheduler 意识不到该节点已经宕机**；
  - **假如（时钟）过慢，另一个节点会认定该节点宕机并试图接过它的 job 重新运行。**

**⑤ 从故障实例中恢复 Job：**

- **当一个 Scheduler 实例在执行某个 Job 时失败了，有可能由另一正常工作的 Scheduler 实例接过这个 Job 重新运行。**
- **要实现这种行为，配置给 `JobDetail` 对象的 Job 可恢复属性必须设置为 `true`。**
- **如果设置为 `false`，则 Scheduler 运行一个 Job 失败后，该 Job 不会重新执行**，而是**由另一个 Scheduler 实例在下一次触发事件触发（如果还会被触发的话）**。
- **Scheduler 实例出现故障后多快能被侦测到，决定于每个 Scheduler 的检入间隔。**

#### 13.2.10.3 配置 Quartz 使用集群

```properties
org.quartz.scheduler.instanceName = TestScheduler1
org.quartz.scheduler.instanceId = instance_one
# 这两个属性用于多处，用在 JDBC JobStore 中和数据库来唯一标识实例
org.quartz.jobStore.misfireThreshold = 60000
org.quartz.jobStore.class = org.quartz.impl.jdbcjobstore.JobStoreTX
org.quartz.jobStore.driverDelegateClass = org.quartz.impl.jdbcjobstore.MSSQLDelegate
org.quartz.jobStore.tablePrefix = QRTZ_
org.quartz.jobStore.dataSource = myDS
# 告诉 Scheduler 实例要参与到一个集群当中
org.quartz.jobStore.isClustered = true
# 定义了 Scheduler 实例检入到数据库中的频率(毫秒为单位)。Scheduler 检查是否其他的实例到了它们应当检入的时候未检入；
# 这能指出一个失败的 Scheduler 实例，且当前 Scheduler 会以此来接管任何执行失败并可恢复的 Job。通过检入操作，
# Scheduler 也会更新自身的状态记录。clusterCheckinInterval 越小，Scheduler 节点检查失败的 Scheduler 实例就越频繁。
# 默认值是 15000 (即 15 秒)
org.quartz.jobStore.clusterCheckinInterval = 20000
# JobStore 的数据源必须是不受管理的数据源(即不受应用服务器管理)
org.quartz.dataSource.myDS.driver = net.sourceforge.jtds.jdbc.Driver
org.quartz.dataSource.myDS.URL = jdbc:jtds:sqlserver://localhost:1433/quartz
org.quartz.dataSource.myDS.user = admin
org.quartz.dataSource.myDS.password = admin
org.quartz.dataSource.myDS.maxConnections = 10
```

> [!warning] 两条硬性约束（必背）
> 1. **`org.quartz.jobStore.isClustered = true`** 是参与集群的开关。
> 2. **JobStore 的数据源必须是不受管理的数据源（即不受应用服务器管理）**——因此集群场景下用 **`JobStoreTX`** 而非 `JobStoreCMT`。

#### 13.2.10.4 Quartz 集群中的具体问题

| # | 问题 | 结论 / 变通 |
|---|---|---|
| ① | **指派 Job 给特定的集群节点** | **目前在集群中没办法这么做**。变通：**创建一个非集群的 Quartz 应用与集群中的节点并行运行，并且要使用独立的一套数据库表或单独的 `JobInitializationPlugin` 用到的 XML 文件**——**不要让非集群的实例指向集群所用的同一套数据库表** |
| ② | **在集群中的每一个节点上运行 Job** | **当前还没有一种方式能让某一个 Job 实例在集群中的每一个节点上都运行**。最好的办法：**使用一个非集群的实例与集群的每一个节点并行运行，并且要使用独立的一套数据库表或单独的 `JobInitializationPlugin` 和 `RAMJobStore` 用到的 XML 文件** |
| ③ | 时钟 | **使用时间服务器（Internet time server, ITS）同步时间** |
| ④ | **从集群获取正在执行的 Job 列表** | **使用 JDBC 访问 Quartz 的表，或者使用 RMI 特性依次连接到每一个节点，使用该节点上的 Scheduler 实例查询当前正在执行的 Job** |
| ⑤ | **在集群中使用全局监听器** | **仍然可以使用 Job 和 Trigger 监听器**。在集群环境中，**Job 和 Trigger 在哪个 Scheduler 上执行的，就通知这个 Scheduler 实例上的监听器**——**因为 Job 和 Trigger 只会在单节点上执行，也就只会通知那个节点上的监听器** |

### 13.2.10 使用技巧（原文与上一节重号）

> [!warning] 原文编号重号标注
> 原文此处**再次使用 `13.2.10`** 作为「使用技巧」的编号，与「Quartz 应用集群」**重号**。本笔记照原文编号保留并标注。

**1. Job 与 Trigger 的加入时机**

- **当通过工厂获取一个 Scheduler 实例后，就可以启动它，并向其中加入需要的 Job 和 Trigger。**
- **你既可以在 Scheduler 启动之前，也可以在 Scheduler 启动之后加入 Job 和 Trigger。**

**2. 多配置文件**

- **Quartz 支持多个配置文件，这就允许创建多个不同版本的 Scheduler。**
- **要使用不同的配置文件，可以使用 `StdSchedulerFactory` 的 `initialize("xxx")` 方法。**

**3. 创建仅触发一次且立即执行的 Job**

```java
TriggerUtils.makeImmediateTrigger(0, 0);
```

- 即 **`repeatCount` 和 `repeatInterval` 都是 `0`**。

**4. 替换已经部署的 Job**

```java
// ① 新建一个 JobDetail，其 Job 名和组名必须和要替换的 Job 一样
JobDetail jobDetail = new JobDetail("CheckEmailJob", Scheduler.DEFAULT_GROUP, CheckEmailJob.class);
// ② 修改 JobDataMap
jobDetail.getJobDataMap().put("xxx", "....");
jobDetail.getJobDataMap().put("xxx", "....");
jobDetail.getJobDataMap().put("xxx", "....");
...
scheduler.scheduleJob(jobDetail, trigger);
// true 表示替换已经部署的 JobDetail
scheduler.addJob(jobDetail, true);
```

**5. 更新已经存在的 Trigger**

```java
sched.rescheduleJob(jobName, Scheduler.DEFAULT_GROUP, newTrigger);
```

**6. 列出 Scheduler 下的所有 Job**

```java
String[] jobGroups = scheduler.getJobGroupNames();
int numOfJobGroups = jobGroups.length;
for (int i = 0; i < numOfJobGroups; i++) {
 System.out.println("Group: "  + jobGroups[i]
	 + " contains the following jobs");

 String[] jobsInGroup = scheduler.getJobNames(jobGroups[i]);
 int numOfJobsInGroup = jobsInGroup.length;

 for (int j = 0; j < numOfJobsInGroup; j++) {
   System.out.println(" - "  + jobsInGroup[j]);
 }
}
```

> [!warning] 原文笔误标注
> 原文写作 `jobDetail.getJobDataMap.put(...)`（**缺括号**，应为 `getJobDataMap().put(...)`）与 `scheduler.addJob(JobDetail, true)`（**参数写成类型名 `JobDetail`，应为变量 `jobDetail`**），本笔记已还原。

### 13.2.11 Quartz.properties 配置

> [!note] 文件放置规则（必背）
> **必须在应用中包含 `quartz.properties`。假如使用散装（exploded format）形式部署应用，应该把 `quartz.properties` 文件放置在类加载器能够加载的目录下。**（所谓散装就是不打成一个 JAR、WAR、EAR 或其他 java 包。）**例如，如果有一个 `classes` 目录（比如一个 WEB 应用的 `WEB-INF/classes` 目录），就可以把 `quartz.properties` 文件放在那。假如以打包的形式部署，应该将属性文件放在包的根下。对待 `quartz_jobs.xml` 同理。**

**完整示例（原文给出，含注释）：**

```properties
#===============================================================
# 调度器属性
#===============================================================
# 分别设置调度器的实例名和实例ID
# instanceName 每个 Scheduler 必须给定一个名称来标识。
# 当在同一个程序中有多个实例时，这个名称作为客户代码识别是哪个 Scheduler 而用。
# 假如你用到了集群特性，你就必须为集群中的每一个实例使用相同的名称，以使它们成为"逻辑上" 是同一个 Scheduler
#
# instanceName 属性的默认值是 QuartzScheduler
# instanceId 必须在调度器实例中保持唯一，假如需要 Quartz 自动生成，则设置为 AUTO。如果
# Quartz 是运行在非集群环境中，那么自动产生的值将是 NON_CLUSTERED。如果是在集群
# 环境中使用 Quartz，这个值会是主机名加上当前的日期和时间。
org.quartz.scheduler.instanceName = QuartzScheduler
org.quartz.scheduler.instanceId = AUTO

#===============================================================
# 线程属性
#===============================================================
# threadCount 控制多少个工作者线程被创建来处理 Job，至少为 1。没有设定最大值，但是最好不要超过 100
# 这个属性没有默认值，必须指定
#
# threadPriority 控制工作者线程的优先级。最大值是常量 10(java 中 MAX_PRIORITY)。最小值为 1(java 中
# MIN_PRIORITY)。默认为 5
#
# class 控制线程池类，该类实现了 org.quartz.spi.ThreadPool 接口。Quartz 自带的线程池是 SimpleThreadPool
# 它满足一般需求。这个属性没有默认值，必须为其指定
org.quartz.threadPool.threadCount = 5
org.quartz.threadPool.threadPriority = 5
org.quartz.threadPool.class = org.quartz.simpl.SimpleThreadPool

#===============================================================
# 作业存储设置
#===============================================================
# org.quartz.jobStore.class 表示 Job 和 Trigger 信息是被如何存储的。org.quartz.simpl.RAMJobStore
# 表示存储在内存中。假如不希望在 JVM 退出时丢失调度信息，可以使用关系数据库来存储这些信息。
org.quartz.jobStore.class = org.quartz.simpl.RAMJobStore

#===============================================================
# 插件配置
#===============================================================
# 一个声明式框架的方法就是通过新加实现了 org.quartz.spi.SchedulerPlugin 接口的类，该接口有三个方法
#
# JobInitializationPlugin 是一个自带的插件，它会在 classpath 中搜索名为 quartz_jobs.xml 的文件并从中
# 加载 Job 和 Trigger 信息
#
# 当 Quartz 启动后读取 quartz.properties 文件，然后初始化插件。它会传递上面配置的所有属性给插件
# 这时候插件也就得到通知去搜索不同的文件
org.quartz.plugin.jobInitializer.class = org.quartz.plugins.xml.JobInitializationPlugin
org.quartz.plugin.jobInitializer.fileName = quartz_jobs.xml
org.quartz.plugin.jobInitializer.overWriteExistingJobs = true
org.quartz.plugin.jobInitializer.failOnFileNotFound = true
org.quartz.plugin.jobInitializer.validating=false
```

> [!note] 三个必记结论
> 1. **`threadCount` 至少为 1，没有最大值，但最好不要超过 100；这个属性没有默认值，必须指定。**
> 2. **`threadPriority` 最大 10（`MAX_PRIORITY`）、最小 1（`MIN_PRIORITY`）、默认 5。**
> 3. **`threadPool.class` 没有默认值，必须指定；Quartz 自带实现是 `SimpleThreadPool`。**

> [!warning] 原文笔误标注
> 原文写作 `org.quartz.shceduler.instanceId`（`shceduler` 拼写倒置），正确为 **`org.quartz.scheduler.instanceId`**，本笔记已还原。

### 13.2.12 quartz_jobs.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<quartz>
	<!--
		对于声明式，监听器实现必须包含一个 setName 方法。另外，必须有一个无参
		的构造函数
	 -->
	<job-listener class-name="com.sjw.quartz.SimpleJobListener" name="SimpleJobListener">
    </job-listener>
	<job>
		<job-detail>
			<name>ScanDirectory</name>
			<group>Default</group>
			<!-- 引用监听器 -->
			<job-listener-ref>SimpleJobListener</job-listener-ref>
			<job-class>com.sjw.quartz.chapter3.ScanDirectoryJob</job-class>
		     <volatility>false</volatility>
		     <durability>false</durability>
		     <recover>false</recover>
		     <job-data-map allows-transient-data="true">
		         <entry>
					 <key>SCAN_DIR</key>
					 <value>E:\\Books</value>
		       </entry>
		     </job-data-map>
		 </job-detail>

		 <trigger>
			 <simple>
			   <name>scanTrigger</name>
			   <group>DEFAULT</group>
			   <job-name>ScanDirectory</job-name>
			   <job-group>DEFAULT</job-group>

			   <!-- 重复执行次数 -1 表示无限执行 -->
			   <repeat-count>-1</repeat-count>
			   <repeat-interval>10000</repeat-interval>
			 </simple>
		</trigger>
	</job>
</quartz>
```

| 元素 | 含义 |
|---|---|
| `<job-listener class-name name>` | 声明式注册监听器。**监听器实现必须包含一个 `setName` 方法，并且必须有一个无参的构造函数** |
| `<job-listener-ref>` | **引用监听器**（填监听器名称） |
| `<volatility>` | 对应 Job 的**易失性**（`false` = 程序关闭后会被持久化） |
| `<durability>` | 对应 Job 的**持久性**（`false` = 孤儿 Job 会被移除） |
| `<recover>` | 对应 Job 的**可恢复性**（`false` = 不重新执行） |
| `<job-data-map allows-transient-data="true">` | Job 的 `JobDataMap` 键值 |
| `<repeat-count>` | **重复执行次数，`-1` 表示无限执行** |
| `<repeat-interval>` | 重复间隔（毫秒），此处 10000 = 10 秒 |

---

## 二、在 Spring 中使用 Quartz

> [!tip] 本章定位
> **Spring 为创建 Scheduler、Trigger 和 JobDetail 提供了 `FactoryBean`。此外还提供一些工具类直接将 Bean 封装成合法的任务。**

### 13.3.1 创建 JobDetail（两种方式）

| 方式 | 做法 | 适用 |
|---|---|---|
| **方式一** | **用户可以直接使用 `JobDetail` 在 Spring 中配置，但是 `JobDetail` 使用带参数的构造函数，对于 Spring 来说难以配置。因此 Spring 扩展 `JobDetail` 提供了一个易于配置的 `JobDetailBean`** | 正规 Job 实现类 |
| **方式二** | **Spring 提供了一个 `MethodInvokingJobDetailFactoryBean`，通过这个 FactoryBean 可以将 Spring 容器中的 Bean 方法包装成一个 Quartz 任务，这样就不必为 Job 创建对应的类** | 已有业务 Bean 的方法 |

#### 13.3.1.1 JobDetailBean

**`JobDetailBean` 扩展自 `JobDetail`。Bean 的名字即是任务的名字，如果没有指定所属组，使用默认组。除 `JobDetail` 的属性外，还有以下属性：**

| 属性 | 类型 | 说明 |
|---|---|---|
| `jobClass` | `Class` | **实现 Job 接口的任务类** |
| `beanName` | `String` | **默认为 Bean 的 id 名**；该属性显式指定 bean 的名称，**它对应任务的名称** |
| `jobDataAsMap` | `Map` | **为任务所对应的 `JobDataMap` 提供值**。提供这个值是因为**用户无法在 Spring 配置文件中为 `JobDataMap` 类型的属性提供信息**，所以 Spring 通过 `jobDataAsMap` 设置 `JobDataMap` 值 |
| `applicationContextJobDataKey` | `String` | **用户可以将 `ApplicationContext` 引用保存到 `JobDataMap` 中，以便访问**。**需要指定一个 key 用以在 `JobDataAsMap` 中保存 `ApplicationContext`**；**如果不设置此键，`JobDetailBean` 就不将 `ApplicationContext` 放入 `JobDataMap` 中** |
| `jobListenerNames` | `String[]` | **指定注册在 Scheduler 中的 `JobListener` 名称，以便让这些监听器对本任务的事件进行监听** |

```xml
<bean name="jobDetail" class="...JobDetailBean"
	p:jobClass="com.sjw.MyJob"
	p:applicationContextJobDataKey="ac">
	<property name="jobDataAsMap">
		<map>
			<entry key="size" value="10"/>
		</map>
	</property>
	<property name="jobListenerNames" value="GenericJobListener,TestJobListener"/>
</bean>
```

```java
public class MyJob implements Job {
	public void execute(JobExecutionContext ctx) {
		Map dataMap = ctx.getJobDetail().getJobDataMap();
		String size = (String)dataMap.get("size");
		ApplicationContext ac = (ApplicationContext)dataMap.get("ac");
	}
}
```

> [!warning] 与有状态性联动
> **可以对 `dataMap` 中的值进行更改：如果 `MyJob` 还实现了 `StatefulJob` 接口，那么（更改）对下一次执行有影响，否则不影响以后执行。**

#### 13.3.1.2 MethodInvokingJobDetailFactoryBean

> [!note] 解决什么痛点
> **通常任务都定义在一个业务类方法中。这时，为了满足 Quartz Job 接口的规定，还需要定义一个引用业务方法的实现类。为了避免创建这个只包含一行调用代码的 Job 实现类，Spring 使用 `MethodInvokingJobDetailFactoryBean`。**

```xml
<bean id="jobDetail_1"
	class="...MethodInvokingJobDetailFactoryBean"
	p:targetObject-ref="myService"
	p:targetMethod="doJob"
	p:concurrent="false"/>
<bean id="myService" class="..."/>
```

| 要点 | 说明 |
|---|---|
| 作用 | **将 `myService#doJob()` 方法封装成一个任务** |
| `concurrent` | **指定任务类型**。**默认情况下封装为无状态任务**；**如果希望目标封装为有状态任务，仅需要将 `concurrent` 设置为 `false` 就可以了，则任务不能并发执行** |
| `doJob()` 方法要求 | **既可以是 static，也可以是非 static 的，但是不能拥有入参以及返回值** |
| **限制（必背）** | **通过该方式产生的 `JobDetail` 不能被序列化，所以不能被持久化到数据库中。如果希望使用持久化任务，只能创建正规的 Job 实现类** |

> [!warning] 反直觉点
> **`concurrent = false` ⇒ 有状态 ⇒ 不能并发**。名字是 `concurrent`（并发），但 `false` 才等价于 `StatefulJob`。别搞反。

> [!warning] 原文笔误标注
> 原文 XML 写作 `p:concurent="false/>`：`concurent` 缺 `r`（应为 `concurrent`），且**属性值缺少右引号、标签缺少 `>`**。另 bean id 写作 `jobDeatail`（`Deatail` 拼写倒置），应为 `jobDetail`。本笔记已还原。

### 13.3.2 创建 Trigger

> **Spring 为 `SimpleTrigger` 和 `CronTrigger` 提供了 Bean 风格的 `SimpleTriggerBean` 和 `CronTriggerBean`。**

#### 13.3.2.1 SimpleTriggerBean

**默认情况下，通过 `SimpleTriggerBean` 配置的 Trigger 名称即为 Bean 的名称，属于默认组。它在 `SimpleTrigger` 的基础上增加了以下属性：**

| 属性 | 类型 | 说明 |
|---|---|---|
| `jobDetail` | `JobDetail` | **对应的 `JobDetail`（以上两种方式创建的都可以引用）** |
| `beanName` | `String` | **默认为 Bean 的 id 名**；通过该属性显式指定 Bean 名称，**对应 Trigger 名称** |
| `jobDataAsMap` | `Map` | **以 Map 类型为 Trigger 关联的 `JobDataMap` 提供值** |
| `startDelay` | `long` | **延迟多少时间开始触发，默认为 0，单位毫秒** |
| `triggerListenerNames` | `String[]` | **指定注册在 Scheduler 中的 `TriggerListener` 名称，以便让这些监听器对本任务的事件进行监听** |

```xml
<bean id="simpleTrigger" class="..SimpleTriggerBean"
	p:jobDetail-ref="jobDetail"
	p:startDelay="1000"
	p:repeatInterval="2000"
	p:repeatCount="100">
	<property name="jobDataAsMap">
		<map>
			<entry key="count" value="10"/>
		</map>
	</property>
</bean>
```

- 语义：**延迟 1 秒执行，时间间隔为 2 秒，重复执行 100 次。**

#### 13.3.2.2 CronTriggerBean

**配置方法与 `SimpleTriggerBean` 类似：**

```xml
<bean id="cronTrigger" class="..CronTriggerBean"
	p:jobDetail-ref="jobDetail"
	p:cronExpression="0/5 * * * * ?"/>
```

### 13.3.3 创建 Scheduler

> [!note] 为什么用 `SchedulerFactoryBean`
> **Quartz 的 `SchedulerFactory` 是标准的工厂类，不太适合在 Spring 环境下使用。此外，为了保证 Scheduler 能够感知 Spring 容器的生命周期，在 Spring 容器启动后 Scheduler 自动开始工作，Spring 关闭前自动关闭 Scheduler。**

**`SchedulerFactoryBean` 的大致功能：**

| # | 功能 |
|---|---|
| 1 | **以更具 Bean 风格的方式为 Scheduler 提供配置信息** |
| 2 | **让 Scheduler 和 Spring 容器的生命周期建立关联** |
| 3 | **通过属性配置的方式代替 Quartz 自身的配置文件** |

```xml
<bean id="scheduler" class="...SchedulerFactoryBean">
	<property name="triggers">
		<list>
			<ref bean="simpleTrigger"/>
		</list>
	</property>
	<property name="schedulerContextAsMap">
		<map>
			<entry key="timeout" value="30"/>
		</map>
	</property>
	<property name="configLocation" value="....quartz.properties"/>
</bean>
```

**其他属性：**

| 属性 | 类型 | 说明 |
|---|---|---|
| `calendars` | `Map` | **通过该属性向 Scheduler 注册 Calendar** |
| `jobDetails` | `JobDetail[]` | **通过该属性向 Scheduler 注册 JobDetail** |
| `autoStartup` | `boolean` | **默认为 `true`，表示在 `SchedulerFactoryBean` 初始化后马上启动 Scheduler**；**如果设置为 `false`，需要手动启动** |
| `startupDelay` | `int` | **在 `SchedulerFactoryBean` 初始化完成后，延迟多少秒启动 Scheduler，默认为 0**。**除非有需要立即执行的任务，一般情况下，可以通过该属性让 Scheduler 延迟一小段时间后启动，以便让 Spring 能够更快初始化容器中剩余的 Bean** |

> [!note] 动态注册
> **一般情况，我们不总是在部署时就确定需要执行的任务，往往需要根据业务需求动态产生触发器和任务。用户可以在运行期间通过代码调用 `SchedulerFactoryBean` 获取 Scheduler 实例，然后动态注册触发器和任务。**

> [!warning] 原文 XML 缺陷标注
> 原文 `<list>` 中写作 `<ref bean="simpleTrigger">`（**标签未自闭合**），正确应为 `<ref bean="simpleTrigger"/>`，本笔记已还原。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. Quartz 的三个核心抽象是什么？`JobDetail` 与 `Job` 的关系（注册到 Scheduler 的是谁）？
> 2. 为什么 Quartz 每次执行都重新 new 一个 Job 实例？一个 Job 能对应几个 Trigger？一个 Trigger 能对应几个 Job？
> 3. `StatefulJob` 与无状态 Job 在 `JobDataMap` 与并发性上的差异？为什么原文建议避免使用有状态 Job？
> 4. Job 的**易失性 / 持久性 / 可恢复性**三个属性各自的语义与设置方法？孤儿 Job 默认会怎样？
> 5. 移除 Job 的两种方式？中断长任务用哪个接口？
> 6. 获取 Job + Trigger 的 `JobDataMap` 并集的最佳实践是哪个方法？Trigger 侧 `JobDataMap` 的修改会不会持久化？
> 7. 三种 Trigger 分别是什么？`NthIncludedDayTrigger` 适用于什么场景（举例）？
> 8. `org.quartz.Calendar` 和 `java.util.Calendar` 的区别？一个 Trigger 能关联几个 Calendar？
> 9. Scheduler 的两个实现类是什么？用户调用的 `Scheduler` 最终把调用传给谁？
> 10. 主处理线程 `QuartzSchedulerThread` 是守护线程吗？它循环里的 6 个职责步骤是什么？
> 11. `SimpleThreadPool` 的线程数加载后能否增减？`JobRunShell` 除了调 `execute()` 还负责什么？
> 12. `StdSchedulerFactory` 无参 `initialize()` 的属性加载 4 步顺序是什么？为什么第 4 步总能成功？
> 13. `DirectSchedulerFactory` 的使用顺序约束是什么？
> 14. `start()` / `standby()` / `shutdown(boolean)` 各自的语义？`shutdown()` 后再 `start()` 会怎样？无参 `shutdown()` 等价于什么？
> 15. 组名 + 名称的作用？默认组叫什么？
> 16. 用 `scheduleJob(Trigger)` 单独注册 Trigger 的两条前置条件是什么？
> 17. `TriggerUtils.makeImmediateTrigger(0, 0)` 的两个参数含义？
> 18. Cron 表达式有哪 6/7 个字段？年字段的取值？
> 19. `?` 能用在哪些字段？`L` 在日期字段与星期字段的语义差别？`6L` 是什么意思？
> 20. `15W` 的三种情况分别是几号？`1W` 为什么不会跨到上个月？`W` 能否指定日期范围？
> 21. `6#3` 与 `4#5` 分别表示什么？当月没有第五个星期三会怎样？
> 22. `5C` 和 `1C` 分别表示什么？Cron 表达式对大小写敏感吗？
> 23. 为什么 Cron 示例末尾要 `Thread.sleep(60000)`？
> 24. `0 * 14-20 * * ?` 在下午 2 点前启动和下午 3 点启动，第一次触发分别是什么时候？
> 25. 五种内置 Calendar 实现各自排除什么？`HolidayCalendar` 与 `AnnualCalendar` 的选型差异？
> 26. `RAMJobStore` 的三个好处？Job 的 `volatility=false` 对 `RAMJobStore` 有效吗？
> 27. JDBC JobStore 需要几张表？`QRTZ_FIRED_TRIGGERS` / `QRTZ_LOCKS` / `QRTZ_SCHEDULER_STATE` 各存什么？
> 28. `JobStoreSupport` 的两个子类是什么？`JobStoreTX` 适用于什么环境？谁管理事务？
> 29. `driverDelegateClass` 的作用？`StdDriverDelegate` 的定位？Oracle 用什么 Delegate？
> 30. `misfireThreshold` 默认值与含义？`maxMisfiresToHandleAtATime` 默认多少、设太大的后果？
> 31. `dontSetAutoCommitFalse` 与 `txIsolationLevelSerializable` 各自解决什么问题？
> 32. `selectWithLockSQL` 中的 `{0}` 会被替换成什么？
> 33. DataSource 的 6 个属性中哪些是必须配置的？`NAME` 命名规则？如何把数据源关联给 JobStore？
> 34. 为什么数据库持久化方式下「运行一次 job 后再运行会报错」？
> 35. 三类监听器分别监听什么？全局 vs 非全局监听器的区别与适用场景？
> 36. `JobListener` 的 4 个方法各自调用时机？非全局 `JobListener` 注册的顺序约束是什么？
> 37. `TriggerListener.vetoJobExecution()` 返回 `true` 会怎样？`triggerMisfired()` 为什么必须保持短小？
> 38. `SchedulerListener` 有哪 9 个方法？`triggersPaused` 中组暂停时 `triggerName` 是什么值？
> 39. 监听器方法用的是不是执行 Job 的同一个线程？由此得出什么编码约束？
> 40. 插件接口 `SchedulerPlugin` 的三个方法？`initialize()` 中为什么不能部署 Job？初始化失败应抛什么异常？
> 41. `start()` 和 `shutdown()` 拿不到 Scheduler 参数，怎么解决？
> 42. 插件必须有什么构造方法？属性注入的两条限制（JavaBean 属性 / `int` 与 `Integer`）？
> 43. 多个插件的加载顺序问题怎么解决？
> 44. `JobInitializationPlugin` 默认加载哪个文件？`JobInitializationPluginMultiple` 多做了什么？
> 45. `LoggingJobHistoryPlugin` 的 4 个消息属性？Job 消息元素 0/2/5/7 分别是什么？
> 46. `ShutdownHookPlugin` 的作用与「干净关闭」的含义？
> 47. RMI 的三个组成部分？为什么必须装 `RMISecurityManager`？
> 48. Quartz RMI 服务端 5 个配置项与默认值？`createRegister` 的 `never` / `as_needed` 区别？
> 49. RMI 客户端与服务端哪个属性必须一致？不一致会怎样？
> 50. 在 J2EE 容器中启动 Quartz 用哪个 Servlet？为什么用 Servlet 能规避「容器不允许创建线程」的约束？替代方案是什么？
> 51. `quartz.properties` 与 `quartz_jobs.xml` 在 Web 应用中放哪个目录？
> 52. 集群的三大好处？可用性用什么度量（宕机次数还是总时间）？
> 53. 集群节点之间如何感知彼此？能否用 `RAMJobStore`？负载均衡机制是什么？
> 54. 集群中谁负责检入？检入周期由哪个属性控制？如何判定某节点失败（查哪张表哪一列）？
> 55. 时钟过快 / 过慢分别会导致什么问题？怎么解决？
> 56. 故障实例的 Job 想被接管重跑，`JobDetail` 要设什么属性？设为 false 会怎样？
> 57. 集群场景下为什么数据源必须「不受应用服务器管理」？
> 58. 集群中「指派 Job 给特定节点」和「每个节点都跑一次 Job」分别怎么变通？
> 59. 集群中全局监听器会收到哪些事件通知？为什么？
> 60. 替换已部署 Job 的步骤？更新已存在 Trigger 用什么方法？列出所有 Job 用哪两个 API？
> 61. `threadCount` / `threadPriority` / `threadPool.class` 的默认值与约束（哪些必须指定）？
> 62. `instanceId = AUTO` 在非集群与集群环境下分别生成什么值？
> 63. `quartz_jobs.xml` 中 `<volatility>` / `<durability>` / `<recover>` 三个元素对应 Job 的哪些属性？`<repeat-count>` 为 `-1` 表示什么？
> 64. Spring 创建 JobDetail 的两种方式？`MethodInvokingJobDetailFactoryBean` 的 `concurrent=false` 意味着什么？它有什么致命限制？
> 65. `applicationContextJobDataKey` 的作用？不设置会怎样？
> 66. `SimpleTriggerBean` 比 `SimpleTrigger` 多出哪几个属性？`startDelay` 单位是什么？
> 67. `SchedulerFactoryBean` 的三大功能？`autoStartup` / `startupDelay` 的默认值与用途？

## 相关笔记

- [[Quartz]]
- **定时任务**
- **任务调度**
- **Cron表达式**
- **JobStore**
- **RAMJobStore**
- [[JDBC]]
- **RMI**
- **Spring**
- [[Servlet]]
- **集群**
- [[负载均衡]]
- **高可用**
- **ThreadPool**
- **JNDI**
- **数据库事务**
