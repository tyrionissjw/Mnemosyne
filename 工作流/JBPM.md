---
title: JBPM
source: "5f59e03f8177886a.txt; 3b9aa379adfa6161.txt; 60067606e8b494d4.txt; f2b2d97e3f3fc645.txt; 1f07f25fb02ae100.txt; 7c15da98684f6a33.txt; cee2f388245d7b4d.txt; 078f578522f6b90d.txt; dc7f8431e32f4b3f.txt; 6988b04388016d93.txt; 3774273eae895ddd.txt; afce4580e12b37c6.txt; b1c2d31cdfbf64c7.txt; 9ef3ab5789e3412c.txt; 0ad260a8f884515a.txt"
author: ""
tags:
  - 工作流
  - BPM
  - jBPM4
  - Java
  - 流程引擎
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 182464
---

# JBPM

> [!abstract] 全文主线
> 本合集围绕 jBPM 4 展开：先用 **BPM**、**工作流**、WfMC 参考模型界定系统边界，再完成安装配置与 Service API 操作，深入 **jPDL** 流程定义、变量、脚本、任务、异步执行、邮件、历史日志、Spring 集成，最后回到 **PVM** 的执行模型与中国式流程需求。贯穿全书的骨架是：**流程定义 → 部署 → 流程实例/执行 → 活动/转移 → 任务/变量/外部服务 → 历史与运维**。

> [!warning] 版本与语料边界
> 资料以 jBPM 3/4 和较早 Java 企业技术栈为主。大量代码、XML、图表在文本抽取中可能不完整；笔记只保留读到的 API、配置和结论，遇到缺失或矛盾会明确标注，不把历史接口当作当前版本事实。

## 第一部分 基础、安装与 API

### 第1章 工作流基础

#### 1.1 基本概念

| 概念 | 定义 |
|---|---|
| BPM（Business Process Management） | 业务流程管理 |
| 工作流 | 全部或部分由计算机支持或自动处理的业务过程 |
| WFMS（Workflow Management System） | 通过执行计算机可解释的流程定义，定义、管理并执行一组业务流程的软件系统 |

WFMS 的目标：让工作在正确时间由期望人员执行，并允许在自动化业务过程里插入人工执行与干预。

##### 1.1.1 工作流思想和企业现代管理

工作流常与 BPR（Business Process Re-engineering，业务过程重组）结合。BPR 对企业核心流程进行评估、分析、模拟、定义和实施；工作流把业务逻辑与 IT 操作支持分离，使企业能通过修改过程规则重定义业务过程。

BPR 三原则：

1. **以客户为中心**：客户可以来自企业内部或外部，不以“上司”为服务中心。
2. **以流程为中心**：跨部门协同完成端到端流程，合并多余部门与重叠流程。
3. **改进必须显效**：流程变化应产生可观察的效果。

组织影响：

- 组织结构扁平化。
- 出现跨部门“流程团队”，可临时也可长期存在；原文以 Windchill 产品团队为例，由市场、销售、技术等部门协作。

> [!warning] 原文措辞
> 原文称工作流是实现 BPR 的“最嘉方法”，应为“最佳方法”的笔误；该判断是原文观点，不代表工作流是所有组织变革的唯一方案。

#### 1.2 工作流管理系统参考模型

##### 1.2.1 工作流管理系统参考模型

WfMC（Workflow Management Coalition，工作流管理联盟）参考模型以工作流引擎为核心，并定义外围接口。

**工作流引擎：**

1. 解释由流程定义工具提供的流程定义。
2. 创建并调度流程实例。
3. 推进条件流转、分支聚合和父子流程。
4. 分配、接收、提交人工或自动任务，并计算、持久化状态。
5. 管理其他接口，执行流程定义中的外部脚本。

| 接口 | 职责 |
|---|---|
| 接口 1：流程定义工具 | 设计可实例化的业务流程；定义通常为 XML，可遵循 XPDL、BPEL 等标准 |
| 接口 2：工作流客户端应用 | 提供任务列表、表单、流程列表和查询，让人处理任务 |
| 接口 3：执行外部应用 | 调用专用第三方系统，让外部应用参与流程；原文称与接口 2 功能类似 |
| 接口 4：其他工作流应用接口服务 | 原文只保留名称，没有职责说明 |
| 接口 5：管理和监控工具 | 功能管理、实时监控、控制、效率和覆盖面分析，为流程优化提供数据 |

> [!info] 建议复习原书图表：WfMC 工作流管理系统参考模型
> 核心结论：引擎负责解释与推进状态，定义工具、客户端、外部应用、其他引擎及监控能力通过接口与核心解耦。

#### 1.4 JBPM

- jBPM 是面向流程编程的框架，也是 JBoss 企业中间件组成部分。
- jBPM 3 使用“无限状态机”控制流程实例变迁；jBPM 4 引入 PVM（Process Virtual Machine，流程虚拟机）。
- JBoss 生态还包括 Seam、Drools、Hibernate 等，可通过接口协作。
- 原文组合方案：`jBPM + Drools + JBoss ESB` 提供 SOA 方案。

jBPM 4 特点：

| 特点 | 具体含义 |
|---|---|
| 嵌入式工作流引擎 | 可作为依赖 JAR 嵌入应用，不强制依赖特定中间件/服务器；可与事务和持久化集成 |
| 可插拔架构 | 基于 IoC，各模块可选装，便于扩展 |
| 易扩展流程语言 | 可在统一执行模型上扩展流程语义 |

> [!note] 定位
> jBPM 不是完整业务系统，而是可嵌入的流程基础设施；组织、表单、业务数据和权限仍需应用集成。

### 第2章 安装和配置JBpm

> [!tip] 本章定位
> 演示版安装脚本一次完成 Tomcat、HSQLDB、示例流程、控制台与设计器；生产复习重点是路径限制、数据库配置、运行时类库和流程归档部署。

> [!warning] 路径约束
> jBPM 4 主目录不要包含非英文字符和空格。

#### 2.2 安装步骤

进入 `${jbpm.home}/install` 执行：

```bash
ant demo.setup.tomcat
```

后台动作：

1. 安装 Tomcat 到 `${jbpm.home}/apache-tomcat-6.0.20`；jBPM 4.3 使用 Tomcat 6.0.20。
2. 把 jBPM 安装进 Tomcat。
3. 安装并后台启动 HSQLDB。
4. 创建数据库表。
5. 从 `${jbpm.home}/example` 构建 `example.bar` 业务流程归档，并发布到 jBPM 数据库。
6. 从 `${jbpm.home}/install/src/demo/example.indetities.sql` 初始化用户组。
7. 安装 Eclipse 到 `${jbpm.home}/eclipse`。
8. 启动 Eclipse。
9. 安装 jBPM Web 控制台。
10. 安装 Signavio Web 设计器。
11. 启动 Tomcat（或由安装脚本选择的 JBoss）。

不希望自动安装/启动 Eclipse 时，在 `install/build.xml` 中注释：

```xml
<!--
<antcall target="install.eclipse" />
<antcall target="start.eclipse" />
-->
```

可提前把 Tomcat ZIP 放入 `install/downloads`，避免在线下载。

常用 Ant 目标：

| 命令 | 作用 |
|---|---|
| `ant demo.teardown.tomcat` | 停止 Tomcat 与 HSQLDB |
| `ant create.user.webapp` | 在 `install/generated/user-webapp` 创建含全部 jBPM 依赖 JAR 的最小 J2EE 应用 |
| `ant hsqldb.databasemanager` | 启动 HSQLDB 管理控制台 |
| `ant install.tomcat` | 安装 downloads 中的 Tomcat |
| `ant install.jbpm.into.tomcat` | 把 jBPM 部署到 Tomcat |
| `ant install.example.into.tomcat` | 部署示例流程 |
| `ant install.signavio.into.tomcat` | 安装 Signavio 设计器 |
| `ant start.tomcat` | 启动 Tomcat |
| `ant start.hsqldb.server` | 启动 HSQLDB |

> [!warning] 原文拼写
> `example.indetities.sql`、`JbpmDelopyTask` 等名称可能含原书/OCR 拼写错误；实际文件和类名应以安装包为准。

##### 2.3.1 关于配置文件

安装特定数据库：

1. 修改 `${jbpm.home}/install/jdbc/xxx.properties`，`xxx` 为数据库软件名。
2. 执行：

```bash
ant -Ddatabase=mysql demo.setup.tomcat
```

#### 2.5 安装到Tomcat

`ant install.jbpm.into.tomcat` 对 Tomcat 的主要变更：

1. 把 jBPM、第三方依赖和数据库驱动复制到 `${tomcat.home}/lib`。
2. 向 `${tomcat.home}/webapp` 部署：
   - `jbpmeditor.war`：Signavio 流程设计器。
   - `jbpm-console.war`：jBPM 控制台。
   - `gwt-console-server.war`：GWT 控制台服务。
3. 把控制台流程分析所需 BIRT 模板及依赖放到 `${tomcat.home}/birt`。
4. 修改 `${tomcat.home}/conf/server.xml`，配置控制台用户认证数据源。

##### 2.6.1 jBPM Web流程设计器简介

- Signavio 输出 jPDL，可与 Eclipse GPD 互相导入。
- 流程定义文件存磁盘，位置由 `jbpmeditor.war/WEB-INF/web.xml` 的 `fileSystemRootDirectory` 指定。
- 默认目录：`$jbpm_home/signavio-repository`。
- 把 `jbpmeditor.war` 复制到另一 Tomcat 可部署设计器，但仍需核对其存储目录配置。

#### 2.7 安装完毕-检验

原文验收入口：

```text
http://localhost:8080/jbpmeditor/p/explorer
http://localhost:8080/jbpm-console
```

控制台示例凭据：`alex/password`。

> [!warning] 示例凭据
> 这是演示环境默认账号，不可用于生产部署。

### 3.0 关于Eclipse配置

##### 3.0.1 安装图形化设计流程器(GPD)

- GPD = Graph Process Designer。
- jBPM 4 流程通常保存为 `.jpdl.xml`，遵循 jPDL 规范，由运行时引擎解释执行。
- 安装包路径：`${jbpm.home}/install/src/gpd/jbpm-gpd-site.zip`。

##### 3.0.2 配置环境

1. 在 `jBPM4-Runtime Locations` 指定 jBPM 4 根目录。
2. 建立 User Library，加入 `${jbpm.home}/lib` 下全部 JAR 与 `${jbpm.home}/jbpm.jar`。
3. 配置 `.jpdl.xml` 校验文件 `${jbpm.home}/src/jpdl.xsd`。

##### 3.0.3 导入范例

导入 `${jbpm.home}/examples` 目录。

### 4.0 把流程部署到服务器上去

jBPM 4 支持把流程定义与相关资源打成 JAR 部署到服务所连接的数据库，该归档称为**业务流程归档**。

#### 4.1 部署流程定义和资源文件

Ant 部署任务类：`org.jbpm.pvm.internal.ant.JbpmDelopyTask`。后面的 XML 使用 `JbpmDeployTask`，说明前一个类名存在拼写矛盾，应以运行代码为准。

部署机制：

1. 可部署单个或一组业务流程归档。
2. 读取 `jbpm.cfg.xml` 的 JDBC 配置，直接写数据库；运行前必须保证数据库在线。
3. 扫描归档内所有 `.jpdl.xml`，作为 jPDL 流程定义解析。
4. 其他资源也持久化到数据库，统一编号存于 `jbpm4_lob`。
5. 资源通过 `RepositoryService.getResourceAsStream` 读取。

语料只保留了 4 个接口参数中的 2 个：

| 属性 | 类型 | 默认值 | 必填 | 说明 |
|---|---|---|---|---|
| `file` | 文件 | 无 | 可选 | `.xml` 直接作为定义部署；`.bar`/`.jar` 等 `*ar` 作为流程归档 |
| `cfg` | 文件 | `jbpm.cfg.xml` | 可选 | 指定配置文件；默认找 classpath 根目录，显式路径必须在 taskdef classpath 内 |

> [!info] 原文缺失
> 文中称有 4 个参数，但只抽取出 `file`、`cfg`，另外 2 个参数不可恢复。

#### 4.2 部署流程Java类的3个方法

| 方法 | 位置 | 类加载优先级/特点 |
|---|---|---|
| 1 | 业务流程归档根目录 | 按 `/com/mytrade/Order.class` 搜索；按部署信息与类加载上下文组合键缓存 |
| 2 | 应用服务器类库，如 Tomcat `lib` | 最高优先级，适合共享流程 Java 类 |
| 3 | Web 应用 `WEB-INF/classes` 或 `WEB-INF/lib` | 次高优先级，由 jBPM Web 应用加载 |

#### 4.3 部署业务流程定义

前置：classpath 根目录的 `jdbpm.xxx.cfg.xml` 配好数据库连接，数据库服务正常。原文文件名含 `jdbpm`，与其他位置的 `jbpm.cfg.xml` 不一致，需按实际文件核对。

**方式一：Ant 部署 `process.jar`。原始 XML：**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project name="jbpm4examples.deployment">
   <property name="jbpm.home" value="jbpm-4.3"/>  
   <!-- 定义依赖库和配置文件 -->
	<target name="jbpm.libs.path">
		<path id="jbpm.libs.incl.dependencies">
			<pathelement location="${jbpm.home}/examples/target/classes" />
			<fileset dir="${jbpm.home}">
				<include name="jbpm.jar" />
			</fileset>
			<fileset dir="${jbpm.home}/lib" />
		</path>
	</target>
  <!-- 打包流程定义文件和资源文件 -->
	<target name="process.jar" depends="jbpm.libs.path">
		<mkdir dir="${jbpm.home}/examples/target/classes" />
		<javac srcdir="${jbpm.home}/examples/src"
           destdir="${jbpm.home}/examples/target/classes"
			     source="1.6"
           classpathref="jbpm.libs.incl.dependencies" />
		<copy todir="${jbpm.home}/examples/target/classes">
			<fileset dir="${jbpm.home}/examples/src">
				<exclude name="**/*.java" />
			</fileset>
		</copy>
		<jar destfile="${jbpm.home}/examples/target/process.jar" >
			<fileset dir="${jbpm.home}/examples/target/classes">
				<include name="**/*.class" />
			</fileset>
		</jar>
	</target>  
    
    <target name="create.and.deploy.process" 
		      depends="jbpm.libs.path, process.jar"> 
		<taskdef name="jbpm-deploy" classname="org.jbpm.pvm.internal.ant.JbpmDeployTask" classpathref="jbpm.libs.incl.dependencies" />
		<jbpm-deploy file="${jbpm.home}/examples/target/process.jar" />        
    </target>  
</project>    
```

**方式二：Java API。原始代码：**

```java
public class Test extends JbpmTestCase {
	// 单元测试保存流程定义的部署Id
	String deploymentId;
	
	@Override
	protected void setUp() throws Exception {
		super.setUp();
		// 部署流程定义到数据库中
		deploymentId = repositoryService.createDeployment().addResourceFromClasspath("process.jpdl.xml").deploy();
		
	}
	
	@Override
    // test()方法执行完成后调用
	protected void tearDown() throws Exception {
        /**
            将物理清除deploymentId对应的流程定义以及其所有相关资源，并关联清除基于此流程定义
            的流程实例、活动实例、任务、历史流程实例等运行时以及历史的流程实体记录
        **/
		repositoryService.deleteDeployment(deploymentId);
		super.tearDown();
	}
	
	public void test() {
		;
	}
}
```

> [!warning] 删除部署的级联影响
> `repositoryService.deleteDeployment(deploymentId)` 在原示例中会物理清除定义、资源以及关联运行时/历史实体。它适合测试清理，不应无确认用于生产数据。

### 第5章 使用jBPM4 Service API控制流程

#### 5.1 流程定义、流程实例和执行的概念

| 概念 | 类比 | 运行含义 |
|---|---|---|
| 流程定义 | Java Class | 用活动节点与转移线描述业务步骤 |
| 流程实例 | Java Object | 某个流程定义的一次运行 |
| 执行（Execution） | 执行树节点 | 表示一条实际执行路径，可派生并行子执行 |

流程实例是一棵执行树：启动时只有根执行；并发时产生子执行，最终再汇聚到根执行。

> [!note] 为什么用树
> 单条路径可用一个 Execution 表达；并行分支要求同时存在多个子 Execution，而它们仍属于同一个流程实例。

#### 5.2 流程引擎API

`org.jbpm.api.ProcessEngine` 是全部 Service API 的入口，由 `Configuration` 按配置构建，且线程安全，可被所有请求共享。

```java
ProcessEngine processEngine = Configuration.getProcessEngine();
```

默认读取 classpath 根目录的 `jbpm.cfg.xml`。指定其他资源：

```java
ProcessEngine processEngine = new Configuration().setResource("xxx.xml").buildProcessEngine();
```

获取六个服务：

```java
RepositoryService repositoryService = processEngine.getRepositoryService();
ExecutionService executionService = processEngine.getExecutionService();
TaskService taskService = processEngine.getTaskService();
HistoryService historyService = processEngine.getHistoryService();
ManagementService ..
IndentityService...
```

原文最后两行代码不完整，且 `IndentityService` 疑为拼写错误。六个服务也可通过 `processEngine.get(Class<T>)` 或 `processEngine.get(String)` 获取。

| Service | 职责 |
|---|---|
| `RepositoryService` | 流程定义与资源的部署、查询、删除 |
| `ExecutionService` | 启动流程实例、推进 Execution、设置流程变量 |
| `ManagementService` | jBPM 4.3 中主要查询、执行异步 Job |
| `TaskService` | 人工任务创建、提交、查询、保存、删除 |
| `HistoryService` | 查询历史实例/活动，统计平均时长与转移次数 |
| `IdentityService` | 用户、用户组和成员关系 |

这些 Service 继承 `AbstractServiceImpl`，后者依赖 `CommandService`。客户端请求被封装成 `org.jbpm.api.cmd.Command` 实现，如 `StartExecutionCmd`、`SignalCmd`、`SetVariablesCmd`，体现**命令模式**。

#### 5.3 利用API部署流程

```java
String deploymentId = repositoryService.createDeployment().addResourceFromClasspath("process.jpdl.xml").deploy();
```

- `addResourceFromXxx` 可从文件、Web URL、字符串、InputStream 或 ZIP 流加入资源。
- 部署内容以字节数组存储。
- `.jpdl.xml` 被识别为流程定义；表单、Java 类、脚本等作为其他资源。
- 引擎给流程定义分配 ID：`{key}-{version}`。
- 未指定 key 时，以流程 name 为基础，把非字母数字字符替换为 `_`。
- name 与 key 唯一对应。
- 未指定 version 时自动分配；同 key 再部署版本递增，首次为 1。

原文定义：

```xml
<process name="hello world" xmlns="http://jbpm.org/4.3/jpdl">
..
</process>
```

派生结果：

```text
name: hello world
key: hello_world
version: 1
id: hello_world-1
```

#### 5.4 通过API删除已部署流程

```java
repositoryService.deleteDeployment(deploymentId);
```

这是物理删除；若仍有未完成流程实例，会报错。级联删除定义及实例：

```java
repositoryService.deleteDeploymentCascade(deploymentId);
```

> [!warning] 级联删除
> Cascade 会同时删除运行中/历史关联数据。测试 `tearDown` 可用，生产必须先确认影响范围。

#### 5.5 使用API发起新的流程实例

##### 5.5.1 发起流程实例的常规方法

按 key 启动最新版本：

```java
ProcessInstance pi = executionService.startProcessInstanceByKey("ICL");
```

按定义 ID 启动特定版本：

```java
ProcessInstance pi = executionService.startProcessInstanceById("ICL-1");
```

##### 5.5.2 指定业务键发起流程实例

业务键把技术流程实例与订单号、保单号等业务实例关联，并要求在该流程 key 的所有版本实例范围内唯一。

```java
ProcessInstance processIntsance = executionService.startProcessInstanceByKey("ICL", "CL1926");
String id = processInstance.getId();
```

生成 ID：

```text
{processDefinitionKey}.{processInstanceKey}
ICL.CL1926
```

> [!warning] 原文变量拼写
> 第一行变量是 `processIntsance`，第二行读取 `processInstance`，二者不一致；代码按原文保留，实际编译前必须修正。

##### 5.5.3 指定变量发起流程实例

```java
Map<String, Object> var = new HashMap<String, Object>();
var.put("customName", "alex")
var.put("type", "Accident");
ProcessInstance pi = executionService.startProcessInstanceByKey("ICL", var);
```

> [!warning] 原代码缺少分号
> `var.put("customName", "alex")` 行末没有 `;`，这是原始语料中的代码错误。

#### 5.6 唤醒一个等待状态的执行

`state`、`task` 等活动会使 Execution 进入 Wait State，直到收到 signal。`ExecutionService.signalExecution*` 需要的是**正确 Execution ID**。

并发/定时器场景中，流程实例可能停在根执行而实际等待点属于子执行。推荐在 state 的 start 事件监听器中获取当前执行 ID：

```xml
<state name="wait">
<on event="start">
    <event-listener class="org.jbpm.examples.StartExternalWork"/>
</on>
..
</state>
```

监听器中通过 `execution.getId()` 保存准确 ID，外部工作完成后发信号。原文调用：

```java
executionService.singalExecutionById(executionId);
```

> [!warning] API 拼写
> 原文写 `singalExecutionById`，同节其他代码写 `signalExecutionById`，前者是拼写错误迹象。

不推荐的“按活动名寻找执行”方式：

```java
// 发起流程实例
ProcessInstance pi = exeService.startProcessInstanceByKey("ICL");
// 或者获取流程实例
// ProcessInstance pi = exeService.findProcessInstanceById(pi.getId());
// 假设流程在当前活动名为“external work”中等待
Execution execution = pi.findActiveExecutionIn("external work");
// 获取执行ID
String executionId = execution.getId();
ProcessInstance pi = exeService.signalExecutionById(executionId)
```

该写法把客户端与流程活动名紧耦合，且最后一行重复声明 `pi`、缺少分号；只保留为原文反例。

#### 5.7 任务服务API

`TaskService` 面向 task 活动产生的人机任务。

查询个人任务：

```java
List<Task> taskList = taskService.findPersonalTasks("alexmiller");
```

读取/写入任务变量：

```java
long taskId = task.getId();
// Task的Id为taskId的任务中任务变量名集合
Set<String> varNames = taskService.getVariableNames(taskId);
// 读取任务变量
HashMap<String, Object> variables = taskService.getVariables(taskId, varNames);
// 或自行设置任务变量
// variables = new HashMap<String, Object>();
// 设置"key-value"形式的任务变量
variables.put("category", "small");
variables.put("lires", 14242);
// 将变量存入任务
taskService.setVariables(taskId, variables);
```

四种完成方式：

```java
// 根据指定的任务ID完成任务
taskService.completeTask(taskId);
// 根据指定的任务ID，同时设入变量，完成任务
taskService.completeTask(taskId, variables);
// 指定outcome, 即下一步的转移路径，完成任务
taskService.completeTask(taskId, String outcome);
// 指定下一步转义路径，同时设入变量，完成任务
taskService.completeTask(taskId, String outcome, variables);
```

完成前传入的任务变量会同步为流程变量。Outcome 规则：

| 流出转移 | `getOutcomes` | 无 outcome 完成 | `outcome=null` | 合法名称 | 错误名称 |
|---|---|---|---|---|---|
| 一个匿名 | `{null}` | 走匿名线 | 走匿名线 | 不适用 | 异常 |
| 一个命名 `myName` | `{myName}` | 走唯一命名线 | 异常 | `myName` 成功 | 异常 |
| 多个，含一个匿名 | `{null,...names}` | 走匿名线 | 走匿名线 | 命中对应线 | 异常 |
| 多个，全部命名 | `{...names}` | 异常 | 异常 | 命中对应线 | 异常 |

候选人机制：

- 候选人可为用户或用户组。
- Claim/接收任务是排他操作，接收后该用户成为 assignee，其他候选人不能再接收。
- 一般只有 assignee 能办理，除非启用代理人模式。
- 未分配的候选任务对用户只应暴露“接收任务”，接收后再展示表单与完成操作。

#### 5.8 历史服务API

流程事件不断写入历史表，用于查询已完成实例和活动。

```java
List<HistoryProcessInstance> historyProcessInstances = 
        historyService
        .createHistoryPorcessInstanceQuery()
       // 查询ID为"ICL-1"的流程定义
       .processDefinitionId("ICL-1")
       // 返回的结果集按开始时间正序排序
       .orderAsc(HistoryProcessInstanceQuery.PROPERTY_STARTTIME).list();
```

```java
List<HistoryActivityInstance> historyActInsts = 
        historyService
        .createHistoryActivityInstanceQuery();
       // 查询ID为"ICL-1"的流程定义
       .processDefinitionId("ICL-1")
       // 名称为"a"的活动实例
       .activityName("a").list();
```

> [!warning] 原代码链断裂
> 第二段在 `createHistoryActivityInstanceQuery()` 后多了分号，后续链式调用不能编译；第一段 `createHistoryPorcessInstanceQuery` 中 `Porcess` 也疑似拼写错误。均按原文保留。

历史分析 API 原文：

```java
// 流程中每个活动的平均执行时间
Map<String, Long> historySerivce.avgDurationPerActivity(processDefinitionId)       
// 获取指定活动定义每个转移的经过次数
Map<String, Integer> historySerivce.choiceDistribution(String processDefinitionId, String activityName);
```

这里 `historySerivce` 拼写错误，且第一行不像合法 Java 声明；核心语义是“活动平均耗时”和“指定活动各转移次数”。

#### 5.9 管理服务API

jBPM 4.3 的 ManagementService 主要管理异步 Job：

```java
public interface ManagementService {
  // 执行指定ID的job
  void executeJob(String jobId);
  // 获取Job查询接口
  JobQuery createJobQuery();
}
```

```java
public interface JobQuery {
    // 查询所有的消息Job
    JobQuery messages();
    // 查询所有的定时器Job
    JobQuery timers();  
    // 查询属于指定流程实例的Job
   JobQuery processInstanceId(String processInstanceId); 
   // 查询由于异常回滚而产生的Job
   JobQuery exception(boolean hasException);
   // 将查询结果根据指定属性正序排序
   JobQuery orderAsc(String property);
   // 将查询结果根据指定属性逆序排序
  JobQuery orderDesc(String property);
  // 用于支持查询结果分页
  JobQuery page(int firstResult, int maxResults);
  // 执行查询返回Job列表
  List<Job> list();
  // 执行查询返回单个Job
  Job uniqueResult();
  // 执行查询，返回结果集数量。相当于count(*)
  long count();
}
```

#### 5.10 查询API

查询 API 通常从主要实体创建 Query，再链式过滤、排序、分页并取结果。若统一 API 不满足，也可直接用 Hibernate HQL 查询数据库。

```java
List<ProcessInstance> results = executionService
                // 获取流程查询实例对象
                .createProcessInstanceQuery()
                // 指定流程定义ID
                .processDefinitionId("my_process_definition")
                // 设定"未挂起"为过滤条件
                .notSuspended()
                // 分页
                .page(0, 50)
                // 执行查询获取结果
                .list();
```

几乎每个 Service 都提供对应 Query 创建方法。

#### 5.11 例程：部署并通过代码执行一个简单流程

流程定义原文：

```xml
<?xml version="1.0" encoding="UTF-8"?>

<process name="process" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="215,120,48,48" name="start">
      <transition g="-61,-25" name="to state" to="state"/>
   </start>
   <!-- state活动是等待活动。需要收到一个外部的执行信号才能流转通过 -->
   <state g="209,226,92,52" name="state">
      <transition g="-54,-25" name="to task" to="task"/>
   </state>
   <!-- task活动时等待活动。分配给Alex，Alex办理完成提交任务后才能流转通过 -->
   <task g="201,348,92,52" name="task" assignee="alex">
      <transition name="to end" to="end" g="-53,-25"/>
   </task>
   <end g="250,445,48,48" name="end"/>
</process>
```

执行路径：`start → state（signal）→ task（alex 完成）→ end`。

测试代码原文：

```java
public class Chapter5 extends JbpmTestCase {
	// 单元测试保存流程定义的部署Id
	String deploymentId;

	@Override
	protected void setUp() throws Exception {
		super.setUp();
		// 部署流程定义到数据库中
		deploymentId = repositoryService.createDeployment().addResourceFromClasspath("process.jpdl.xml").deploy();

	}

	@Override
	// test()方法执行完成后调用
	protected void tearDown() throws Exception {
		/**
		 * 将物理清除deploymentId对应的流程定义以及其所有相关资源，并关联清除基于此流程定义
		 * 的流程实例、活动实例、任务、历史流程实例等运行时以及历史的流程实体记录
		 **/
		repositoryService.deleteDeploymentCascade(deploymentId);
		super.tearDown();
	}

	public void test() {
		// 根据已部署的流程定义的名称process，发起流程实例
		ProcessInstance processInstance = executionService.startProcessInstanceByKey("process");
		// 获取流程实例ID
		String pid = processInstance.getId();
		// 获取当前活动的执行对象(state活动)
		Execution executionInState = processInstance.findActiveExecutionIn("state");
        // 断言流程实例在state状态下等待
		assertNotNull(executionInState);
		// 发出信号结束当前活动，继续流程执行
		executionService.signalExecutionById(executionInState.getId());
		// 从持久化层获取"最新"的流程实例对象
		processInstance = executionService.findProcessInstanceById(pid);
		// 获取当前活动的执行对象(task任务)
		Execution executionTask = processInstance.findActiveExecutionIn("task");
		assertNotNull(executionTask);
		// 获取用户Alex的任务，即task活动产生的任务
		Task task = taskService.findPersonalTasks("alex").get(0);
		// 完成任务
		taskService.completeTask(task.getId());
		//创建历史任务查询
		HistoryTask historyTask = historyService.createHistoryTaskQuery().taskId(task.getId()).uniqueResult();
		assertNotNull(historyTask);
		// 断言该流程实例已经结束
		assertProcessInstanceEnded(pid);
		// 使用历史服务：创建历史流程实例查询
		HistoryProcessInstance historyProcInst = historyService.createHistoryProcessInstanceQuery().processInstanceId(pid).uniqueResult();
		assertNotNull(historyProcInst);
	}
}
```

> [!question] 自测
> 为什么 signal 后要用流程实例 ID 重新查询 `ProcessInstance`，而不是继续假设内存中的旧对象已经反映最新持久化状态？

## 第二部分 jPDL 流程定义语言

### 第6章 掌握jBPM流程定义语言

> [!abstract] 本章主线
> jPDL 用 XML 把业务流程表示成“活动 + 转移”。控制活动决定路径与并发，自动活动执行 Java/脚本/SQL/邮件，事件监听器横切生命周期，`continue` 决定事务边界与异步 Job，用户代码通过统一接口和注入机制扩展引擎。

jPDL（Java Process Definition Language）是 jBPM 4 的流程定义语言。原文典型定义：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- 声明流程定义的名称属性，指定遵循的xml schema名称空间属性 -->
<process name="process" xmlns="http://jbpm.org/4.3/jpdl">
<!-- 定义"开始"活动(必须)，并指定下一步活动的"转移元素" -->
   <start g="215,120,48,48" name="start">
      <transition g="-61,-25" name="to state" to="state"/>
   </start>
   <!-- 定义一个"状态"活动，并指定两个"转移"元素 -->
   <state g="209,226,92,52" name="state">
      <transition g="-54,-25" name="to task" to="check supplier data"/>
      <transition " name="to task1" to="Error"/>
   </state>
   <!-- 定义一个"判断"活动，也指定两个"转移"元素 -->
   <decision name="Check supplier data">
    <transition name="nok" to="Error"/>
    <transition name="nok" to="Completed"/>
   </decision>
   <!-- 定义结束活动(必须) -->
   <end name="Completed"/>
   <!-- 定义出错"结束"的活动，这是根据业务的需要来选择定义的 -->
   <end name="Error"/>
</process>
```

> [!warning] 原始 XML 错误
> 第二个 state transition 多出孤立的 `"`，decision 的两条 transition 都叫 `nok`。代码按原文保留，不能直接部署。

几乎所有活动共有：`name` 属性，以及 0..* 个 `transition` 流出转移。

#### 6.1 process(流程)

`process` 是顶级且必需元素：

```xml
<process>
...
</process>
```

| 属性 | 类型 | 必需 | 规则 |
|---|---|---|---|
| `name` | 文本 | 是 | 面向最终用户的流程标签 |
| `key` | 字母/数字/下划线 | 否 | 省略时由 name 生成，非字母数字替换为 `_`；同 key 可有多版本 |
| `version` | 整数 | 否 | 同 `key:name` 每次部署递增，首次为 1 |

同一流程定义的各版本要求 `key:name` 组合一致。

子元素：

| 元素 | 数量 | 说明 |
|---|---:|---|
| `description` | 0..1 | 描述 |
| activities | 1..* | start、state、decision 等活动；至少有一个 start |

#### 6.2 流程控制活动

控制活动包括：`start`、`state`、`decision`、`fork/join`、`end`、`task`、`sub-process`、`custom`。

##### 6.2.1 start(开始活动)

- 指明流程实例入口。
- 普通流程有且只有一个 start；group 中的 start 是例外。
- `name` 为可选文本；没有流入转移指向 start 时可不指定。

##### 6.2.2 state(状态活动)

state 在外部干预前进入 Wait State；引擎收到 signal 后继续。除通用 `name`、`transition` 外没有独特属性，且可以没有 transition。

串行状态推进原文：

```text
start--->state(a)--->state(b)--->state(c)---->end
```

```java
ProcessInstance processInstance = executionService.startProcessInstanceByKey("start");
Execution executionInA = processInstance.findActiveExecutionIn(“a”);
procesInstance = executionService.signalExcutionById(executionInA.getId());
Execution executionInB = processInstance.findActiveExecutionIn(“b”);
procesInstance = executionService.signalExcutionById(executionInB.getId());
...
```

> [!warning] 原始代码问题
> 代码含弯引号、`procesInstance` 与 `signalExcutionById` 拼写问题，按原文保留用于识别流程，不可直接编译。

state 可有多个流出转移：

```text
                         |---accept---> submit document(state)
start--->wait for response
                         |---reject---> try again(state)
```

```xml
<state name="wait for response">
  <transition name="accept"   to="submit document" />
  <transition name="reject"   to="try again" />
</state>
<state name="submit document" />  
```

##### 6.2.3 decision(判断活动)

decision 从多个路径中选择一个。按定义顺序检查，最先成功分配的条件决定转移。三种决策方式：

**a. transition 内 `condition`**

- 遇到第一个 condition=true 或没有 condition 的 transition，立即走该转移。
- `expr` 必需，表达条件。
- `lang` 可选，默认来自 `jbpm.default.scriptmanager.xml`，通常为 jUEL/EL。

```xml
<process name="DecisionConditions" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="39,182,48,48">
      <transition  to="evaluate document" g="-100,-25"/>
   </start>
   <decision name="evaluate document" g="223,182,48,48">
     <!-- 两个条件转移表达式 -->
      <transition name="to state1" to="state1" g="-70,-25">
        <!-- 变量content等于good -->
        <condition expr="#{content=='good'}" />
      </transition>
      <transition name="to state2" to="state2" g="-70,-25">
        <condition expr="#{content=='bad'}" />
      </transition>
      <!-- 无条件转移 -->
      <transition name="to state3" to="state3" g="-70,-25"/>
   </decision>
   <state name="state1" g="439,104,92,52"/>
   <state name="state2" g="441,221,92,52"/>
   <state name="state3" g="442,352,92,52"/>
</process>
```

```java
Map<String, Object> variables = new HashMap<String, Object>();
variables.put("content", "good");
ProcessInstance processInstance = executionService.startProcessInstanceByKey("DecisionConditions", variables);                  
// 断言流程实例流向了submit document活动
assertTrue(processInstance.isActive("state1"));
```

**b. decision 的 `expr` 属性**

表达式直接返回流出 transition 名称；`lang` 规则同上。

```xml
<process name="DecisionConditions" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="39,182,48,48">
      <transition  to="evaluate document" g="-100,-25"/>
   </start>
   <!-- "#{content}"即为判断表达式，在这里会返回变量content的字符串值 -->
   <decision name="evaluate document" expr="#{content}">
      <!-- content值为to state1时的转移 -->
      <transition name="to state1" to="state1" g="-70,-25"/>
      <transition name="to state2" to="state2" g="-70,-25"/>
      <transition name="to state3" to="state3" g="-70,-25"/>
   </decision>
   <state name="state1" g="439,104,92,52"/>
   <state name="state2" g="441,221,92,52"/>
   <state name="state3" g="442,352,92,52"/>
</process>
```

原文测试仍把 `content` 设为 `good`，却断言进入 `state1`；而定义要求表达式返回 transition 名 `to state1`。两者存在不一致：

```java
Map<String, Object> variables = new HashMap<String, Object>();
variables.put("content", "good");
ProcessInstance processInstance = executionService.startProcessInstanceByKey("DecisionConditions", variables);                  
// 断言流程实例流向了submit document活动
assertTrue(processInstance.isActive("state1"));
```

**c. `handler` 元素**

复杂业务判断实现 `DecisionHandler`，返回 transition 名称：

```java
public interface DecisionHandler {
    // 这个接口就一个方法，提供流程实例的执行上下问(execution)作为参数，需要返回字符串的转移名称
    String decide(OpenExecution execution);
}
```

```xml
<process name="DecisionConditions" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="39,182,48,48">
      <transition  to="evaluate document" g="-100,-25"/>
   </start>
   <decision name="evaluate document">
      <!-- 所有流程判断逻辑都被委派给该类 -->
      <handler class="xxx.ContentEvaluation" />
      <transition name="to state1" to="state1" g="-70,-25"/>
      <transition name="to state2" to="state2" g="-70,-25"/>
      <transition name="to state3" to="state3" g="-70,-25"/>
   </decision>
   <state name="state1" g="439,104,92,52"/>
   <state name="state2" g="441,221,92,52"/>
   <state name="state3" g="442,352,92,52"/>
</process>
```

```java
public class ContentEvaluation implements DecisionHandler {
	private static final long serialVersionUID = 1L;

	public String decide(OpenExecution execution) {
		// 获取流程变量content
		String content = (String)execution.getVariable("content");
		if (content.equals("you're great")) {
			return "to state1";
		}
		if (content.equals("you're bad")) {
			return "to state2";
		}		
		return "to state3";
	}
}
```

原文客户端仍传 `good` 却断言 `state1`；按 Handler 代码会返回 `to state3`，这是明确矛盾：

```java
Map<String, Object> variables = new HashMap<String, Object>();
variables.put("content", "good");
ProcessInstance processInstance = executionService.startProcessInstanceByKey("DecisionConditions", variables);                  
// 断言流程实例流向了submit document活动
assertTrue(processInstance.isActive("state1"));
```

> [!warning] decision 与 state 的无匹配差异
> decision 没有任何条件满足时抛异常；state 有多个流出转移而调用方未匹配时，原文称会走第一个流出转移。

##### 6.2.4 fork-join(分支/聚合活动)

`fork` 从主干创建并行分支；`join` 等待分支并聚合回一条主干。fork 有 `name` 和多个流出 transition。

join 独特属性：

| 属性 | 类型 | 默认 | 规则 |
|---|---|---|---|
| `multiplicity` | integer | 流入转移数 | 收到指定数量后聚合并沿唯一流出转移继续；其余未到分支被忽略；不能大于定义的流入数 |
| `lockmode` | `none/read/upgrade/upgrade_nowait/write` | `upgrade` | Hibernate 锁模式，用于降低并发聚合事务互锁/死锁风险 |

原始 jPDL：

```xml
<?xml version="1.0" encoding="UTF-8"?>

<process name="ConcurrentGraphBased" xmlns="http://jbpm.org/4.3/jpdl">
   <start  g="16,102,48,48">
      <transition to="fork" g="-63,-25"/>
   </start>
   <fork name="fork" g="96,102,48,48">
      <transition  to="send invoice" g="-70,-25"/>
      <transition  to="load truck" g="-70,-25"/>
      <transition  to="print shipping documents" g="-70,-25"/>
   </fork>
   <state name="send invoice" g="176,16,92,52">
      <transition  to="final join" g="-61,-25"/>
   </state>
   <state name="load truck" g="176,100,92,52">
      <transition to="shipping join" g="-61,-25"/>
   </state>
   <state name="print shipping documents" g="176,184,92,52">
      <transition  to="shipping join" g="-61,-25"/>
   </state>
   <!-- 分支活动load truck和print shipping documents在此聚合 -->
   <join name="shipping join" g="504,18,48,48">
      <transition to="drive trunck to destination" g="-62,-25"/>
   </join>
   <state name="drive trunck to destination" g="380,69,92,52">
      <transition  to="final join" g="-61,-25"/>
   </state>
   <!-- 先前聚合的drive trunck to destination活动和最初的3个分支之一的send invoice活动
        在此完成最终聚合 
        如果是<join name="final join" multiplicity="3">，则会报错，因为没有3个分支流入
   -->
   <join name="final join">
        <transition to="end"/>
   </join>
   <end name="end" g="584,18,48,48"/>
</process>
```

测试代码：

```java
public void test() {
    ProcessInstance processInstance = executionService.startProcessInstanceByKey("ConcurrentGraphBased");
    String pid = processInstance.getId();
    // 构造一个活动名称集合以验证分支。设置3个分支活动的名称
    Set<String> expectedActivityNames = new HashSet<String>();
    expectedActivityNames.add("send invoice");
    expectedActivityNames.add("load truck");
    expectedActivityNames.add("print shipping documents");
    // 断言当前活动即为产生的3个分支
    assertEquals(expectedActivityNames, processInstance.findActiveActivityNames());
    // 发出执行信号通过"send invoice"活动，这时候流程会在最后的聚合活动"final join"上等待其他分支到来
    String sendInvoiceExecutionId = processInstance.findActiveExecutionIn("send invoice").getId();
    processInstance = executionService.signalExecutionById(sendInvoiceExecutionId);
    // 在活动名称集合中移除"send invoice"活动
    expectedActivityNames.remove("send invoice");
    assertNotNull(processInstance.findActiveExecutionIn("load truck"));
    assertNotNull(processInstance.findActiveExecutionIn("print shipping documents"));
    String loadTruckExecutionId = processInstance.findActiveExecutionIn("load truck").getId();
    processInstance = executionService.signalExecutionById(loadTruckExecutionId);
    // 在活动名称集合中移除"load truck"活动
    expectedActivityNames.remove("load truck");			
    String printShippingExecutionId = processInstance.findActiveExecutionIn("print shipping documents").getId();
    processInstance = executionService.signalExecutionById(printShippingExecutionId);			
    // 在活动名称集合中移除"print shipping documents"活动
    expectedActivityNames.remove("print shipping documents");	
    // 断言通过了第一个聚合"shipping join"，到达了"drive trunck to  destination"活动
    expectedActivityNames.add("drive trunck to destination");
    assertEquals(expectedActivityNames, processInstance.findActiveActivityNames());
    assertNotNull(processInstance.findActiveExecutionIn("drive trunck to destination"));
    // 发出执行信号通过"drive trunck to  destination"活动
    String driveTruckExecutionId = processInstance.findActiveExecutionIn("drive trunck to destination").getId();
    processInstance = executionService.signalExecutionById(driveTruckExecutionId);			
    // 最终的聚合活动"final join"等到了它的最后一个流入转移后，流向end活动，所以流程结束
    assertNull(executionService.findExecutionById(pid));
}
```

> [!info] 建议复习原书图表：ConcurrentGraphBased 两级 join 流程图
> 核心结论：`load truck` 与 `print shipping documents` 先在 `shipping join` 聚合，再与 `send invoice` 在 `final join` 汇合；join 的实际流入数决定 multiplicity 上限。

##### 6.2.5 end(结束活动)

- 普通 end 终结到达它的 Execution；原文指出其他并发活动可能继续保留。
- `ends="execution"` 用于控制结束范围，但原文表格同时称默认 `processinstance` 会结束整个实例，措辞与前句有歧义，应结合版本文档核对。

| 属性 | 值 | 默认 | 说明 |
|---|---|---|---|
| `ends` | `processinstance` / `execution` | `processinstance` | 原文称控制到达 end 时结束整个实例或当前执行 |

多 end 示例：

```xml
<process name="EndMultiple" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="16,102,48,48">
      <transition to="get return code"/>
   </start>  
   <state name="get return code" g="203,130,186,75">
      <transition name="200" to="end1" g="-59,-32"/>
      <transition name="400" to="end2" g="-62,-25"/>
      <transition name="500" to="end3" g="-62,-25"/>
   </state>
    <end g="612,52,48,48" name="end1"/>
   <end name="end2" g="650,176,48,48"/>
   <end name="end3" g="633,306,48,48"/>
</process>                         
```

```java
ProcessInstance processInstance = executionService.startProcessInstanceByKey("EndMultiple");
String executionId = processInstance.getId();
// 指定转移名称：400
processInstance = executionService.signalExecutionById(executionId, "400");
// 断言流程实例结束
assertTrue(processInstance.isEnded());
```

结束状态：

- 普通 end 可用 `state` 自定义状态，通过 `processInstance.getState()` 读取。
- `end-cancel` 约定 state=`cancel`。
- `end-error` 约定 state=`error`。
- 三者都可结束流程，但暴露的 state 不同。

##### 6.2.6 task(人工活动)

`task` 处理人机交互，核心是 assignee、candidate、AssignmentHandler、swimlane、任务变量和邮件提醒。

**1. 分配者（Assignee）**

| 属性 | 类型 | 必需 | 含义 |
|---|---|---|---|
| `assignee` | 表达式 | 否 | 被分配用户 ID |

```xml
<process name="TaskAssignee" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="108,176,48,48">
      <transition to="review"/>
   </start>
   <!-- EL表达式 "#{order.owner}"的值在这里表示分配者ID -->
   <task name="review" g="341,195,92,52" assignee="#{order.owner}">
      <transition to="wait"/>
   </task>
   <state name=""wait"" g="685,217,92,52"/>
</process>
```

`assignee` 默认按 EL 解析：先从流程变量取 `order`，再调用 `getOwner()` 得到用户 ID。

```java
Map<String, Object> variables = new HashMap<String, Object>();
variables.put("order", new Order("alex"));
ProcessInstance processInstance = executionService.startProcessInstanceByKey("TaskAssignee", variables);
// 用户alex的任务列表
List<Task> taskList = taskService.findPersonalTasks("alex");
```

> [!warning] 原始 XML 错误
> 多个示例写成 `<state name=""wait"" ...>`，双引号嵌套非法；应回看源文件修正，笔记保留原样。

**2. 候选者**

| 属性 | 含义 |
|---|---|
| `candidate-groups` | 逗号分隔用户组 ID，组成员成为候选人 |
| `candidate-users` | 逗号分隔用户 ID，列表用户成为候选人 |

```xml
<process name="TaskCandidate" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="108,176,48,48">
      <transition to="review"/>
   </start>
   <!-- 字符串引用一个用户组:sales-dept -->
   <task name="review" g="341,195,92,52" candidate-groups="sales-dept">
      <transition to="wait"/>
   </task>
   <state name=""wait"" g="685,217,92,52"/>
</process>
```

先创建组和用户：

```java
// 创建sales-dept组
identityService.createGroup("sales-dept");
// 创建用户alex
identityService.createUser("alex","alex","Alex", "Miller");
// 将alex加入sales-dept组
identityService.createMembership("alex", "sales-dept");
```

- 未 Claim 前不出现在个人 Assigned Task 列表，而在候选人的 Group Task 列表。
- 原文分别使用 `taskService.getAssignedTasks("alex")` 与 `taskService.findGroupTasks("alex")`。
- 接收任务：

```java
taskService.takeTask(task.getId(), "alex");
```

接收后 alex 成为 assignee，任务从所有候选列表消失并进入 alex 个人任务列表。

**3. AssignmentHandler**

```java
public interface AssignmentHandler {
    // 在assignable对象中设置分配者和候选者
    void assign(Assignable assignable, OpenExecution execution) throws Exception;
}
```

```java
public class AssignTask implements AssignmentHandler {
	private static final long serialVersionUID = 1L;
	private String assignee;
	public void assign(Assignable assignable, OpenExecution execution) {
		assignable.setAssignee(assignee);
	}
}
```

`Assignable` 是 Task 与 Swimlane 的共同接口，所以处理器可用于 task 或 swimlane。

```xml
<process name="TaskCandidate" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="108,176,48,48">
      <transition to="review"/>
   </start>
   <!-- 字符串引用一个用户组:sales-dept -->
   <task name="review" g="341,195,92,52" candidate-groups="sales-dept">
        <assignment-handler class="xxx">
            <field name="assignee">
                <string value="alex"/>
            </field>
        </assignment-handler>
        <transition to="wait"/>
   </task>
   <state name=""wait"" g="685,217,92,52"/>
</process>
```

```java
// 发起流程实例
executionService.startProcessInstanceByKey("TaskAssignmentHandler");
// alex是通过jPDL定义注入的任务分配者
List<Task> taskList = taskService.findPersonalTasks("alex");
// 断言alex有一个任务
assertEquals(1, taskList.size());
Task task = taskList.get(0);
// 断言任务名称如定义的"review"
assertEquals("review", task.getName());
// 断言任务的分配者
assertEquals("alex", task.getAssignee());
```

**4. 泳道任务**

Swimlane 是流程级“全局用户组/分配规则”；多个 task 引用同一泳道后，共享已确定的 assignee/candidates。

| 元素/属性 | 必需 | 含义 |
|---|---|---|
| task.`swimlane` | 否 | 引用流程中泳道名 |
| swimlane.`name` | 是 | 被 task 引用的名称 |
| swimlane.`assignee` | 否 | 单个用户 ID 表达式 |
| swimlane.`candidate-groups` | 否 | 组 ID 列表 |
| swimlane.`candidate-users` | 否 | 用户 ID 列表 |

```xml
<process name="TaskSwimlane" xmlns="http://jbpm.org/4.3/jpdl">
   <swimlane name="sales representative" candidate-groups="sales-dept" />
   <start g="108,176,48,48">
      <transition to="enter order data"/>
   </start>
   <task name="enter order data" g="341,195,92,52" swimlane="sales representative">
      <transition to="calculate quote"/>
   </task>
   <task name="calculate quote" swimlane="sales representative">
   </task>
</process>
```

```java
indentityService.createGroup("sales-dept");
indentityService.createMembership("alex", "sales-dept");
taskService.takeTask(task.getId(), "alex");
taskService.completeTask(taskId);
taskList = taskService.findPersonalTasks("alex");
assertEquals(1, taskList.size());
task = taksList.get(0);
// 断言是否为预期的任何和分配者
assertEquals("calculate quote", task.getName());
assertEquals("alex", task.getAssignee());
```

Claim 第一个任务后，alex 被固化为该流程实例中泳道的 assignee，后续 `calculate quote` 直接分给 alex。

> [!warning] 原始代码拼写
> `indentityService`、`taksList` 均为原文拼写，不能直接编译。

**5. 任务变量**

任务可读入/更新流程变量，也可拥有自己的局部任务变量。任务表单读取两类变量，用户输入先写入任务变量，再按需要输出为流程变量。

```xml
<process name="TaskVariables" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="108,176,48,48">
      <transition to="review"/>
   </start>
   <task name="review" g="341,195,92,52" assignee="alex">
      <transition to="wait"/>
   </task>
   <state name=""wait"" g="685,217,92,52"/>
</process>
```

```java
// 拿到被分配给alex的任务
List<Task> taskList = taskService.findPersonalTasks("alex");
Task task = taskList.get(0);
long taskId = task.getId();
// 根据任务ID获取任务变量
Set<String> variableNames = taskService.getVariablesNames(taskId);
// 拿到所有的任务变量。任务变量以Map对象的方式提供
Map<String, Object> variables = taskService.getVariables(taskId, variableNames);
// 操作任务变量，可以添加(或更新，如果Map中存在同名键的话)
varaibles.put("category", "small");
varaibles.put("lires", 92358);
// 将任务变量设置到任务中
taskService.setVariables(taskId, variables);
```

> [!warning] 原始代码拼写
> `getVariablesNames` 与前章 `getVariableNames` 不一致；`varaibles` 也拼错。需按 jBPM 4 实际 API 核对。

**6. 任务提醒邮件**

- `notification`：任务进入个人列表时立即提醒，默认模板 `task-notification`。
- `reminder`：延迟并可重复提醒，直到任务办理。
- 自定义模板可在 `process-engine-context` 的配置中声明。

| 元素/属性 | 默认 | 含义 |
|---|---|---|
| `notification` | 0..1 | 分配时发信 |
| `reminder` | 0..1 | 延迟/循环提醒 |
| `continue` | `sync` | `sync/async/exclusive` 发送模式 |
| `duedate` | 无，必需 | 首次提醒延迟 |
| `repeate` | 无，可选 | 重复间隔；原文拼作 `repeate`，XML 示例使用 `repeat` |

```xml
<process name="TaskReminder" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="108,176,48,48">
      <transition to="review"/>
   </start>
   <task name="review" g="341,195,92,52" assignee="alex">
      <!-- 这表示任务产生后，立即以异步发送发送邮件提醒-->
      <notification />
      <!-- 这表示任务产生2天后，开始发送提醒邮件，如果任务得不到处理，
       每隔1天再提醒一次-->
      <reminder duedate="2 days" repeat="1 day" />
      <transition to="wait"/>
   </task>
   <state name=""wait"" g="685,217,92,52"/>
</process>
```

> [!warning] 注释与配置矛盾
> 注释称 notification“异步发送”，但元素没有设置 `continue="async"`，而表格称默认 `sync`。按定义应以实际属性为准。

##### 6.2.7 sub-process(子流程活动)

子流程把复杂业务拆成可独立定义、组合和重用的流程。父流程进入 `sub-process` 时创建子流程实例并等待；子流程结束后父流程继续。

属性：

| 属性 | 必需 | 说明 |
|---|---|---|
| `sub-process-id` | 与 key 二选一 | 按流程定义 ID 固定引用特定版本 |
| `sub-process-key` | 与 id 二选一 | 按 key 引用，每次活动执行时解析最新版本 |
| `outcome` | 有 `outcome-value` 时必需 | 子流程结束时求值，用来选择父流程流出转移 |

输入/输出元素：

| 元素 | 数量 | 方向 |
|---|---:|---|
| `parameter-in` | 0..* | 父流程变量/表达式 → 子流程变量 |
| `parameter-out` | 0..* | 子流程变量/表达式 → 父流程变量 |

`parameter-in`：`subvar` 是子流程目标变量；`var` 与 `expr` 二选一，分别从父流程按变量名或表达式取值；语言默认 EL。`parameter-out` 则反向把子流程值送回父流程。原文参数表第二个 `subvar` 疑应是脚本语言属性，表头与字段名存在抽取错误。

`outcome-value` 是 0..1 个表达式；其值与 sub-process 的 outcome 相等时，父流程走该 transition。原始片段：

```xml
...
<!-- 在这里定义一个outcome属性，它引用变量result -->
<sub-process name="review"  sub-process-key="SubProcessReview" outcome="#{result}">
<!-- 在这个流出转移，定义与outcome属性呼应的outcome-value值。即如果outcome等于99.9，
    则子流程结束后，父流程会通过名称为ok的转移，继续执行。-->
<transition name="ok" to="next step">
    <outcome-value>
        <double value="99.9"/>
    </outcome-value>
</transition>
</transition name="nok"   to="update"/>
...
```

> [!warning] 原始 XML 错误
> 最后一行 `</transition name=.../>` 不是合法 XML；应为开始标签形式，但这里不擅自改写。

父流程输入/输出示例：

```xml
<process name="SubProcessDocument" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="108,176,48,48">
      <transition to="review"/>
   </start>
   <sub-process name="review" sub-process-key="SubProcessReview" g="322,180,92,52">
      <!-- 父流程变量document输入子流程，对应的子流程变量名也为document -->
      <parameter-in var="document" subvar="document" />
      <!-- 子流程将变量result返回父流程，对应的父流程变量名为reviewResult -->
      <parameter-out var="reviewResult" subvar="result" />
      <transition to="wait"/>
   </sub-process>
   <state name="wait" g="678,207,92,52"/>
</process>
```

```xml
<process name="SubProcessReview" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="108,176,48,48">
      <transition to="get approval"/>
   </start>
   <task assignee="alex" name="get approval" g="302,183,80,40">
      <transition to="end"/>
   </task>
   <end name=""end"" g="771,232,48,48"/>
</process>
```

测试代码：

```java
public class Chapter6_5 extends JbpmTestCase {
	// 单元测试保存流程定义的部署Id
	String deploymentId;
	String deploymentId1;

	@Override
	protected void setUp() throws Exception {
		super.setUp();
		// 部署流程定义到数据库中
		deploymentId = repositoryService.createDeployment().addResourceFromClasspath("process7.jpdl.xml").deploy();
		deploymentId1 = repositoryService.createDeployment().addResourceFromClasspath("process8.jpdl.xml").deploy();
	}

	@Override
	// test()方法执行完成后调用
	protected void tearDown() throws Exception {
		/**
		 * 将物理清除deploymentId对应的流程定义以及其所有相关资源，并关联清除基于此流程定义
		 * 的流程实例、活动实例、任务、历史流程实例等运行时以及历史的流程实体记录
		 **/
		repositoryService.deleteDeploymentCascade(deploymentId);
		repositoryService.deleteDeploymentCascade(deploymentId1);
		super.tearDown();
	}

	public void test() {
		Map<String, Object> variables = new HashMap<String, Object>();
		variables.put("document", "This is a small Test");
		/**
		    根据定义父流程实例会立即到达子流程活动，这时一个SubProcessReview子流程实例会被
		    创建并与父流程实例关联。SubProcessReview子流程实例立即到达get approval任务，这个
		    任务被分配给了用户alex
		 */
		ProcessInstance processInstance = executionService.startProcessInstanceByKey("SubProcessDocument", variables);
		List<Task> taskList = taskService.findPersonalTasks("alex");
		Task task = taskList.get(0);
		// 在子流程中拿到父流程实例输入的document变量
		String document = (String)taskService.getVariable(task.getId(), "document");
		assertEquals("This is a small Test", document);
		// 在子流程任务上设置一个变量result(实际业务中使用表单设置)
		 variables = new HashMap<String, Object>();
		 variables.put("result", "accept");
		 // 这个result任务变量会作为子流程变量返回父流程实例
		 taskService.setVariables(task.getId(), variables);		 
		 // 完成这个任务。根据定义，这会结束子流程实例
		 taskService.completeTask(task.getId());
		 /**
		  	当子流程实例结束后，子流程中的result变量返回到父流程的reviewResult变量中，同时父流程实例会收到
		  	子流程结束返回的信号，然后离开review(子流程)活动，继续下一步执行：		  	
		  */
		 processInstance = executionService.findProcessInstanceById(processInstance.getId());
		 // 断言父流程通过子流程活动，到达下一步wait活动
		 assertNotNull(processInstance.findActiveExecutionIn("wait"));
		 String result = (String)executionService.getVariable(processInstance.getId(), "reviewResult");
		 assertEquals("accept", result);
	}
}
```

> [!warning] 原始 XML/参数方向疑点
> 子流程 `<end name=""end"">` 引号非法；`parameter-out var="reviewResult" subvar="result"` 与原文表格对 var/subvar 的描述存在对调迹象。代码行为表明 `result → reviewResult`，应以运行测试为准。

**用 outcome 影响父流程转移：**

```xml
<process name="SubProcessDocument">
<start>
    <transition to="review"/>
</start>    
<sub-process name="review"  sub-process-key="SubProcessReview" outcome="#{result}">
<!-- 在这个流出转移，定义与outcome属性呼应的outcome-value值。即如果outcome等于99.9，
    则子流程结束后，父流程会通过名称为ok的转移，继续执行。-->
<transition name="ok" to="next step">
    <outcome-value>
        <double value="99.9"/>
    </outcome-value>
</transition>
</transition name="nok"   to="update"/>
...
</process>
```

原文客户端却把任务变量 `result` 设为字符串 `ok`，而定义比较 double `99.9`，二者矛盾：

```java
ProcessInstance processInstance = executionService.startProcessInstanceByKey("SubProcessDocument");
List<Task> taskList=taskService.findPersonalTasks("alex");
Task task = taskList.get(0);
Map<String, Object> variables = new HashMap<String, Object>();
variables.put("result", "ok");
// 完成任务，结束子流程
taskService.completeTask(task.getId());
processInstance = executionService.findProcessInstanceById(processInstance.getId());
// 回到父流程，断言通过ok转移到到达了"next step"活动
assertNotNull(processInstance.findActiveExecutionIn("next step"));
```

**用子流程 end 名自动匹配父流程 transition 名：**

```xml
<process name="SubProcessReview" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="108,176,48,48">
      <transition to="get approval"/>
   </start>
   <task assignee="alex" name="get approval" g="302,183,80,40">
      <transition to="ok" to="ok"/>
      <transition to="nok" to="nok"/>
      <transition to="reject" to="reject"/>
   </task>
   <end name="ok" g="771,232,48,48"/>
   <end name="nok" g="771,232,48,48"/>
   <end name="reject" g="771,232,48,48"/>
</process>
```

```java
ProcessInstance processInstance = executionService.startProcessInstanceByKey("SubProcessDocument");
List<Task> taskList=taskService.findPersonalTasks("alex");
Task task = taskList.get(0);
// 使alex的任务流向ok转移，根据定义，子流程也会在名称为"ok"的end活动上结束：
taskService.completeTask(task.getId(), "ok");
// 子流程实例结束于ok的end，根据名称关联机制，父流程会通过名称为ok的转移，进入"next step"活动
processInstance = executionService.findProcessInstanceById(processInstance.getId());
// 回到父流程，断言通过ok转移到到达了"next step"活动
assertNotNull(processInstance.findActiveExecutionIn("next step"));
```

> [!warning] 原始 transition 重复属性
> 子流程 XML 写成 `<transition to="ok" to="ok"/>` 等重复 `to`，缺少明确的 `name`，不是合法的“按 end 名匹配”示例；需回看原文件修复。

##### 6.2.8 自定义活动

原始 jPDL：

```xml
<process name="Custom" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="108,176,48,48">
      <transition to="print dots"/>
   </start>
   <end g="771,232,48,48" name="end"/>
   <custom name="print dots" class="com.sjw.demo.PrintDocs" g="411,213,92,52">
      <transition to="end"/>
   </custom>
</process>
```

`PrintDocs` 实现 `ExternalActivityBehaviour`。两个方法：

| 方法 | 调用时机 | 职责 |
|---|---|---|
| `execute(ActivityExecution)` | 进入活动 | 执行业务逻辑；可 `waitForSignal()` 或直接 `take(...)` |
| `signal(ActivityExecution,String,Map)` | 等待活动收到信号 | 处理离开逻辑，按 signalName 选择流出转移 |

```java
public class PrintDocs implements ExternalActivityBehaviour {
	public void execute(ActivityExecution execution) {
		// 这里执行自定义处理逻辑
		//....
		// 使流程进入等待状态
		execution.waitForSignal();
		// 或者调用execution.take(sianalName)在这里发出执行信号，不等待而直接完成活动
		// execution.take(singalName);
	}
	
	public void signal(ActivityExecution execution, String signalName, Map<String, ?> parameters) {
		// 活动收到执行信号后，进入到这里，同样可以处理自定义逻辑
		// 调用该方法，使流程继续执行，进入下一步活动
		execution.take(signalName);
	}
}
```

> [!warning] 原文拼写
> 注释中的 `sianalName` / `singalName` 均应与参数 `signalName` 对照，不可复制进代码。

#### 6.3 自动活动

自动活动无需人工干预，可通过流程变量消费人工环节产生的数据。jBPM 4 内置：`java`、`script`、`hql`、`sql`、`mail`。

##### 6.3.1 Java

Java 活动调用指定对象的方法。

| 属性 | 必需 | 说明 |
|---|---|---|
| `class` | 与 `expr` 二选一 | 完整类名；用户代码类加载器加载；需无参构造；延迟创建并随流程定义缓存 |
| `expr` | 与 `class` 二选一 | 表达式返回含目标方法的对象 |
| `method` | 是 | 调用的方法名 |
| `var` | 否 | 保存方法返回值的流程变量名 |
| `field` 子元素 | 0..* | 调用前向对象字段注入值 |
| `arg` 子元素 | 0..* | 按顺序提供方法参数 |

原始 jPDL：

```xml
<process name="Java" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="108,176,48,48">
      <transition to="greet"/>
   </start>
   <end g="771,232,48,48" name="end"/>
   <!-- 定义java活动，调用JohnDoe对象的hello方法(不是static的也可以)，
         并将执行结果存储到流程实例变量answer中 -->
   <java name="greet" g="288,193,92,52" 
        class="com.sjw.demo.JohnDoe"
        method="hello"
        var="answer">
     <!-- 为此对象的成员域注入state注入值fine -->
      <field name="state">
        <string value="fine"/>
      </field>
      <!-- 为调用的hello方法提供一个字符串参数 -->
      <arg>
        <string value="hi, how are you?"/>
      </arg>
      <transition to="shake hand"/>
   </java>
   <!-- 在这里通过表达式调用一个名词为hand的流程变量对象shake方法，结果保存在
          流程变量hand中(又回存到自己中) -->
   <java name="shake hand" g="508,223,92,52"
      expr="#{hand}"
      method="shake"
      var="hand">
      <!-- 通过表达式引用流程变量，为shake方法提供2个参数(按先后顺序) 
            这两个参数根据表达式计算得出，那么需要在调用shake方法前设置
            jonesmoe对象变量，joesome对象具有一个名为handshakes的Map
            域类型成员域，handshakes Map中有force和duration键即可。
      -->
      <arg>
        <object expr="#{joesmoe.handshakes.force}"/>
      </arg>      
      <arg>
        <object expr="#{joesmoe.handshakes.duration}"/>
      </arg>       
      <transition to="end"/>
   </java>
</process>
```

三个参数类需实现 `Serializable`：

```java
public class JohnDoe implements Serializable {
	String state;
	public String hello(String msg) {
		if (msg.indexOf("how are you") != -1) {
			return "I am fine "+state;
		}
		return null;
	}
}
public class Hand implements Serializable {
	private boolean isShaken;

	public Hand shake(Integer force, Integer duration) {
		if (force > 3 && duration > 7)
			isShaken = true;
		return this;
	}
}
public class JoeSmoe implements Serializable {
    static Map<String ,Integer> handshakes = new HashMap<String, Integer>();
    {
        handshakes.put("force", 5);
        handshakes.put("duration", 12);
    }
    // 有了该get方法，即可在流程定义的EL表达式中这样引用#{joesmoe.handshakes}
    public Map<String, Integer> getHandShakes() {
        return handshakes;
    }
}
```

```java
Map<String, Object> variables = new HashMap<String, Object>();
variables.put("hand", new Hand());
variables.put("joesmoe", new JoeSmoe());
ProcessInstance processInstance = executionService.startProcessInstanceByKey("Java", variables);
```

流程无等待活动，因此启动调用返回时已经到达 end。

> [!warning] JavaBean 命名疑点
> EL 写 `handshakes`，getter 是 `getHandShakes()`；大小写属性解析需按表达式引擎验证。原注释还混用 `jonesmoe/joesome/joesmoe`。

##### 6.3.2 script(脚本活动)

脚本适合比 Java 类调用更简单的自动逻辑。默认语言是 jUEL；`jbpm.default.scriptmanager.xml` 可注册符合原文所称 JSR-233 的其他脚本语言。

> [!warning] 标准编号疑点
> 原文写 `JSR-233`，Java Scripting API 的编号应回查原资料；笔记不擅自替换。

**脚本表达式：**

| 属性 | 默认 | 必需 | 说明 |
|---|---|---|---|
| `expr` | 无 | 是 | 短表达式 |
| `lang` | jUEL | 否 | 脚本语言 |
| `var` | 无 | 否 | 保存返回值的流程变量 |

```xml
<process name="ScriptExpression" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="108,176,48,48">
      <transition to="invoke script"/>
   </start>
   <script name="invoke script" g="474,211,92,52"
            expr="Send packet to #{order.address}"
            var="text">
      <transition to="wait"/>
   </script>
   <state name="wait"/>
</process>
```

```java
public class Order implements Serializable {
	private String address;
	
	public Order(String address) {
		this.address = address;
	}
    // getter and setter
...
```

```java
Map<String, Object> variables = new HashMap<String, Object>();
variables.put("order",  new Order("Berlin"));
Execution execution = executionService.startProcessInstanceByKey("ScriptExpression", variables);
String executionId = execution.getId();
String text = (String)executionService.getVariable(executionId, "text");
assertTextPresent("Send packet to Berlin", text);    
```

**脚本文本：** 多行脚本放在 `<text>`，此时保留 `lang`、`var`，不用 `expr`。

```xml
<process name="ScriptExpression" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="108,176,48,48">
      <transition to="invoke script"/>
   </start>
   <script name="invoke script" g="474,211,92,52"
            var="text">
      <text>
        Send packet to #{order.address}
      </text>
      <transition to="wait"/>
   </script>
   <state name="wait"/>
</process>
```

> [!info] 原文缺失
> 标题序列从 6.3.2 跳到 6.3.4，`6.3.3 hql` 只有自动活动清单中的名称，没有具体内容。

##### 6.3.4 sql(结构化查询语言活动)

SQL 活动直接查询流程数据库，把结果放入流程变量。

| 属性/元素 | 默认/数量 | 说明 |
|---|---|---|
| `var` | 可选 | 结果变量名 |
| `unique` | `false` | true 调 `uniqueResult()`；false 调 `list()` |
| `query` | 恰好 1 | SQL 文本 |
| `parameter` | 0..* | 外部参数 |

- 单行 RecordSet 返回 `Object[]`。
- 多行结果返回 `Collection<Object[]>`。

```xml
<process name="Sql" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="108,176,48,48">
      <transition to="get task objects"/>
   </start>
   <sql name="get task objects" g="474,211,92,52"
            var="taskObjects">
      <query>
        select DBID_, NAME
      </query>
      <transition to="wait"/>
   </script>
   <state name="wait"/>
</process>
```

```java
Execution execution = executionService.startProcessInstanceByKey("Sql");
String exeId = execution.getId();
Collection<Object[]> taskObjects = (Collection<Object[]>)executionService.getVariable(exeId, "taskObjects");
```

> [!warning] 原始 XML 错误
> `<sql>` 被 `</script>` 结束，且 SQL `select DBID_, NAME` 没有 FROM；示例按原文保留，不能执行。

##### 6.3.5 mail(邮件活动)

mail 活动向一个或多个地址发信。内容可直接定义，也可引用 `process-engine-context` 中的 `mail-template`；模板能读流程变量。

| 属性/元素 | 数量 | 说明 |
|---|---:|---|
| `template` | 可选 | 配置中的模板名；找不到时回退到本活动 text/html |
| `from` | 0..1 | 发件人 |
| `to` | 0..1 | 收件人 |
| `cc` | 0..1 | 抄送 |
| `bcc` | 0..1 | 密送 |
| `subject` | 1 | 主题 |
| `text` | 0..1 | 纯文本正文 |
| `html` | 0..1 | HTML 正文；与 text 二选一 |
| `attachments` | 0..1 | URL、classpath 或本地文件附件 |

`jbpm.mail.properties`：

```properties
mail.smtp.host=<smtp服务器地址>
mail.smtp.port=<smtp端口>
mail.from=<默认发件人地址>
```

原始 jPDL：

```xml
<process name="Sql" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="108,176,48,48">
        <transition to="send rectify note"/>
   </start>
   <mail name="send rectify note">
        <!--  定义收件人 -->
        <to addresses="user@example.com"/>
        <!-- 定义抄送收件人，这里定义了用户bb和整个用户组innerparty -->
        <cc users="bb" groups="innerparty"/>
        <!-- 定义密送收人 -->
        <bcc   groups="thinkpol"/>
        <!-- 定义邮件主题 -->
        <subject>rectify ${newspaper}</subject>
        <!-- 以下是纯文本形式的电子邮件内容，其中还引用了2个流程变量 -->
        <!-- text元素和html元素在同一个mail活动中只能存在其一，因此先将
              text元素注释掉 -->
              <!-- 
         <text>${newspaper} ${date} reporting</text>
          -->
          <!-- html为mail活动定义HTML形式的电子邮件 -->
          <html>
            <table>
                <tr>
                    <td>${newspaper}</td><td>${date}</td>
                </tr>
            </table>
          </html>
          <!-- 为此邮件指定3个附件，来自Web URL，classpath，本地文件系统 -->
          <attachments>
            <attachment url="http://www.baidu.com/"/>
            <attachment resource="jbpm.cfg.xml"/>
            <attachment file="D:/jaxb1/gac.xsd"/>
          </attachments>
          <transition to="wait"/>
   </mail>
    <state g="791,160,80,40" name="wait"/>
</process>
```

> [!warning] 示例边界
> 流程名仍为 `Sql`，本地附件路径硬编码，且示例使用 HTTP URL；这些都是原始演示值，不应照搬到生产。

#### 6.4 事件

事件把横切逻辑插入流程、活动、任务生命周期，具有 AOP 思想，且不显示在流程图中。

- Event 定位执行点，如流程实例开始、活动结束。
- Listener 在执行经过该点时运行。
- 自动活动（java/script/sql 等）可充当 Listener，也可实现接口：

```java
public interface EventListener extends Serializable {
    void notify(EventListenerExecution execution) throws Exception;
}
```

`<on>` 可放在 `<process>` 或任意活动内；`event` 必需，原文只支持 `start` / `end`。Transition take 事件直接把 Listener 放入 `<transition>`，无需 `<on>`。

| 子元素 | 数量 | 说明 |
|---|---:|---|
| `event-listener` | 0..* | 自定义 EventListener |
| 自动活动 | 0..* | java、script、hql 等作为监听器 |

Listener 属性：

| 属性 | 默认 | 说明 |
|---|---|---|
| `propagation` | `disabled` | `enabled/disabled/true/false/on/off`，是否接收子元素传播事件 |
| `continue` | `sync` | `sync/async/exclusive`，是否异步且不阻断流程 |

##### 6.4.1 事件监听

```xml
<process name="EventListener" xmlns="http://jbpm.org/4.3/jpdl">
   <!-- 流程全局的事件监听器。在这里捕获流程实例启动的事件(event="start")，
        由LogListener监听处理 -->
   <on event="start">
    <event-listener class="com.sjw.demo.LogListener">
        <field name="msg">
            <string value="start on process definition"/>
        </field>
    </event-listener>
   </on>
   <start g="108,176,48,48">
      <transition to="wait"/>
   </start>
   <state name="wait" g="352,184,92,52">
       <!-- 在这里捕获wait活动开始(event="start")的事件，同样使用LogListener来处理 -->
      <on event="start">
        <event-listener class="com.sjw.demo.LogListener">
            <field name="msg">
                <string value="start on activity wait"/>
            </field>
        </event-listener>
      </on>
      <!-- 在这里捕获wait活动结束(event="end")的事件，同样使用LogListener来处理 -->
      <on event="end">
        <event-listener class="com.sjw.demo.LogListener">
            <field name="msg">
                <string value="end on activity wait"/>
            </field>
        </event-listener>        
      </on>
      <transition to="park">
      <!-- 无需定义on元素 -->
        <event-listener class="com.sjw.demo.LogListener">
            <field name="msg">
                <string value="take transition"/>
            </field>
        </event-listener>           
      </transition>
   </state>
   <state name="park" g="759,207,92,52"/>
</process>
```

```java
public class LogListener implements EventListener {
	private static final long serialVersionUID = -7304142719654693971L;
	// jPDL中通过定义<field>元素，为这个变量注入值
	private String msg;
	public void notify(EventListenerExecution execution) {
		// 通过EventListenerExecution对象，可以获取所有流程变量
		List<String> logs = (List<String>)execution.getVariable("logs");
		if (logs == null) {
			logs = new ArrayList<String>();
			execution.setVariable("logs", logs);
		}
		logs.add(msg);
		execution.setVariable("logs", logs);
	}
}
```

```java
ProcessInstance processInstance = executionService.startProcessInstanceByKey("EventListener");
Execution execution = processInstance.findActiveExecutionIn("wait");
executionService.signalExecutionById(execution.getId());	
System.out.println("Log: "+executionService.getVariable(execution.getId(), "logs"));
```

```text
Log: [start on process definition, start on activity wait, end on activity wait, take transition]
```

##### 6.4.2 事件传播

默认 `propagation=false`，Listener 只响应当前元素事件；设为 `enabled`/`true` 后，父元素 Listener 可接收子元素事件。

```xml
<process name="EventListenerPropagation" xmlns="http://jbpm.org/4.3/jpdl">
   <!-- 流程全局的事件监听器。在这里捕获流程实例启动的事件(event="start")，
        由LogListener监听处理 -->
   <on event="start">
   <!--该事件监听器支持传播，因为定义在全局， 也即所有活动的start事件都被捕获-->
    <event-listener class="com.sjw.demo.LogListener" propagation="enabled">
        <field name="msg">
            <string value="start on"/>
        </field>
    </event-listener>
   </on>
   <start g="108,176,48,48">
      <transition to="wait"/>
   </start>
   <!--wait活动的start事件将被捕获-->
   <state name="wait" g="352,184,92,52">     
      <transition to="park"/>   
   </state>
   <!--park活动的start事件将被捕获-->
   <state name="park" g="759,207,92,52"/>
</process>
```

```java
public class LogListener implements EventListener {
	private static final long serialVersionUID = -7304142719654693971L;
	// jPDL中通过定义<field>元素，为这个变量注入值
	private String msg;
	public void notify(EventListenerExecution execution) {
		// 通过EventListenerExecution对象，可以获取所有流程变量
		List<String> logs = (List<String>)execution.getVariable("logs");
		if (logs == null) {
			logs = new ArrayList<String>();
			execution.setVariable("logs", logs);
		}
		String actName = ((ExecutionImpl)execution).getActivityName();
        /**
            结合流程定义，该事件监听器定义在流程全局，因此它首先将监听到流程实例的
            start事件，而在此事件中，活动名称(actName)为null，所以需要使用process替换
        **/
        logs.add(msg+((actName==null) ? "process":actName));
        execution.setVariable("logs", logs);
	}
}
```

```java
ProcessInstance processInstance = executionService.startProcessInstanceByKey("EventListenerPropagation");
Execution execution = processInstance.findActiveExecutionIn("wait");
// 通过wait活动
executionService.signalExecutionById(execution.getId());
// 根据事件传播定义，流程实例的执行先后触发了process流程全局、wait活动、park活动的3个start事件
List<String> expectedLogs = new ArrayList<String>();
expectedLogs.add("start on process");
expectedLogs.add("start on wait");
expectedLogs.add("start on park");
List<String> logs = (List<String>)executionService.getVariable(processInstance.getId(), "logs");
// 断言3条日志信息
assertEquals(3, logs.size());
// 断言日志结果如期
assertEquals(expectedLogs, logs);
```

##### 6.4.3 处理异常事件

jBPM 3 旧式异常处理器：

```xml
<exception-handler exception-class="java.lang.Exception">
    <action-class="com.sample.BPMExceptionHandler"/>
</exception-handler>
```

原文明示“不要这样做”：Java 异常可改变控制流，而 jBPM 3 Handler 捕获后引擎可能像没发生异常一样继续；未捕获异常则抛给调用 `signalExecutionXxx` 等 API 的客户端。

jBPM 4 废除 `exception-handler`，推荐事件监听：

1. 在可能出错的事件点设置 Listener。
2. 捕获业务异常后设置流程变量。
3. 可发邮件或 JMS 消息报告。
4. 用后续 decision 按异常变量选择补偿/异常路径。
5. 若要当前事务失败，则重新抛出异常，让事务回滚，并设计补偿使实例回到期望状态。

> [!warning] 异常不是普通分支
> 吞掉异常并继续会隐藏失败；应明确选择“记录并转异常路径”或“重新抛出并回滚”，不能两者都不做。

#### 6.5 异步执行

默认同步语义：`startProcessInstanceById`、`signalExecutionById` 在调用线程中持续执行，直到 Wait State 或流程结束才返回。

同步优点：

- 易与业务事务整合。
- 流程错误立即返回调用方。
- 两个等待点之间的短自动活动通常适合一个事务完成。

长耗时或无需等待的自动活动可设 `continue`：

| 值 | 事务与并发语义 |
|---|---|
| `sync` | 默认，使用当前事务同步执行 |
| `async` | 当前事务提交，活动在新事务中由异步 Job 执行 |
| `exclusive` | 独占异步；同一流程实例的 Job 排他执行，降低聚合时乐观锁冲突，开销更高，集群环境重要 |

> [!note] 事务边界
> 进入异步点时先把消息作为当前事务的一部分持久化并提交，调用方立即返回；Job 再开启新事务继续。

##### 6.5.1 异步活动

```xml
<process name="AsyncActivity" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="108,176,48,48">
      <transition to="generate pdf"/>
   </start>
   <!-- 对于一些大型文档来说，即使是自动生成PDF，也比较消耗时间，因此我们有把流程中
         诸如此类的自动活动定义为异步执行的需求：continue="async" -->
   <java name="generate pdf"
           continue="async"
           class="com.sjw.demo.Application"
           method="generatePdf"
           g="251,196,165,95">
      <transition to="calculate primes"/>
   </java>
   <java name="calculate primes" g="534,232,171,76"
            continue="async"
            class="com.sjw.demo.Application"
            method="calculatePrimes">
      <transition to="end1" g="-62,-25"/>
   </java>
   <end name="end1" g="892,267,48,48"/>   
</process>
```

```java
public class Application implements Serializable {
  private static final long serialVersionUID = 1L;
  public void generatePdf() throws InterruptedException {
    Thread.sleep(1000);
  }

  public void calculatePrimes() throws InterruptedException {
	  Thread.sleep(2000);
  }
}
```

生产由 `job-executor` 自动取 Job；测试不启执行器，以 `ManagementService.executeJob` 手工推进：

```java
ProcessInstance processInstance = executionService.startProcessInstanceByKey("AsyncActivity");
String processId = processInstance.getId();		
// 根据定义，在这里断言流程实例处于异步执行状态
assertEquals(Execution.STATE_ASYNC, processInstance.getState());
// 获取此流程实例异步消息队列中的第1条消息(Job)
Job job = managementService.createJobQuery().processInstanceId(processId).uniqueResult();
// 手工执行异步消息
managementService.executeJob(job.getId());
processInstance = executionService.findProcessInstanceById(processId);
// 由于还有一步消息，所以断言流程实例仍然处于异步执行状态
assertEquals(Execution.STATE_ASYNC, processInstance.getState());
// 获取此流程实例异步消息队列中的第2条消息(Job)
job = managementService.createJobQuery().processInstanceId(processId).uniqueResult();
// 手工执行异步消息
managementService.executeJob(job.getId());
// 断言实例运行结束
assertNull(executionService.findProcessInstanceById(processId));
```

若移除两个 `continue="async"`，启动 API 会阻塞约 3 秒，直到两个同步任务结束；保留时首次启动只创建第一条异步消息并立即返回。

##### 6.5.2 异步分支/聚合

```xml
<process name="AsyncFork" xmlns="http://jbpm.org/4.3/jpdl">
    <start g="108,296,48,48">
        <transition to="fork" />
    </start>
    <fork g="306,296,48,48" name="fork">
        <!-- 在这里定义：并行的流程分支以独占方式 异步执行 -->
        <on event="end" continue="exclusive" />
        <transition to="ship goods" />
        <transition to="send bill" />
    </fork>
    <java name="ship goods" g="487,214,139,52" 
        class="com.sjw.demo.Application"
        method="shipGoods">
        <transition to="join" />
    </java>
    <java name="send bill" g="537,401,135,52" 
        class="com.sjw.demo.Application"
        method="sendBill">
        <transition to="join" />
    </java>
    <!-- 流程在这里聚集，结束 -->
    <join name="join" g="801,316,48,48">
        <transition to="end1" />
    </join>
    <end g="911,291,48,48" name="end1" />
</process>
```

`<on event="end" continue="exclusive"/>` 使两个分支活动以独占异步方式执行。两个 Job 分别持久化、在各自事务执行；排他调度避免它们同时读写同一 Execution，在 join 聚合时触发乐观锁失败。

```java
public class Application implements Serializable {
	private static final long serialVersionUID = 1L;
	public void shipGoods() throws InterruptedException {
		System.out.println("shipGoods begin");
		Thread.sleep(5000);
		System.out.println("shipGoods finished");
	}

	public void sendBill() throws InterruptedException {
		System.out.println("sendBill begin");
		Thread.sleep(5000);
		System.out.println("sendBill finished");
	}
}
```

```java
ProcessInstance processInstance = executionService.startProcessInstanceByKey("AsyncFork");
String processId = processInstance.getId();
List<Job> jobs = managementService.createJobQuery().processInstanceId(processId).list();
// 有两个分支，所以可以断言有两条异步消息
assertEquals(2, jobs.size());
Job job = jobs.get(0);
// 手工执行其一
managementService.executeJob(job.getId());
job = jobs.get(1);
// 手工执行其二
managementService.executeJob(job.getId());
Date endTime = historyService.createHistoryProcessInstanceQuery().
        processInstanceId(processInstance.getId()).
        uniqueResult().
        getEndTime();
System.out.println(endTime);
```

原文顺序输出表明两个 5 秒任务串行执行，第二个紧接第一个，最终打印结束时间；这与 exclusive 的排他语义一致。

#### 6.6 用户代码

jBPM 扩展点：

```java
public interface ExternalActivityBehaviour extends ActivityBehaviour {
  void execute(ActivityExecution execution) throws Exception;
  void signal(ActivityExecution execution, String signalName, Map<String, ?> parameters) throws Exception;
}
```

```java
public interface EventListener extends Serializable {
  void notify(EventListenerExecution execution) throws Exception;
}
```

```java
public interface AssignmentHandler extends Serializable {
  void assign(Assignable assignable, OpenExecution execution) throws Exception;
}
```

```java
public interface DecisionHandler extends Serializable {
  String decide(OpenExecution execution);
}
```

对应关系：

| jPDL 扩展点 | 接口 |
|---|---|
| `custom` | `ExternalActivityBehaviour` |
| `event-listener` | `EventListener` |
| task 的 `assignment-handler` | `AssignmentHandler` |
| decision 的 `handler` | `DecisionHandler` |

##### 6.6.1 用户代码定义

| 属性 | 必需 | 生命周期 |
|---|---|---|
| `class` | 与 `expr` 二选一 | 每个流程定义初始化一次，实例随定义缓存 |
| `expr` | 与 `class` 二选一 | 每次使用时求值，结果不缓存 |

注入元素：

| 元素 | 数量 | 方式 |
|---|---:|---|
| `field` | 0..* | 直接注入成员域 |
| `property` | 0..* | 调 setter 注入属性 |

值子元素可为 `string`、`int`、`true`、`object` 等；`object` 的类型需支持反射初始化。

##### 6.6.2 用户代码的类加载

流程定义部署时，自定义代码可作为资源持久化；流程定义被缓存时，按 class 引用创建的用户代码对象也随定义缓存。因此对象字段不能承担每次执行动态变化的状态：

```java
public class TestListener implements EventListener {
    // 这个成员变量的值不能被保存，因为每次TestListener对象初始化都会清空它
    private String testField;
    ..
}
```

动态值应通过表达式在执行上下文中解析：

```xml
<event-listener class="TestListener">
    <field name="testField">
        <string value="#{variable.name}"/>
    </field>
</event-listener>
```

> [!warning] 共享实例状态
> 用户代码对象可能被流程定义缓存并跨实例复用。不要把某个流程实例的可变数据存在 Listener/Handler 成员字段中；应放进 Execution/流程变量。

### 第7章 流程变量

> [!abstract] 本章主线
> 流程变量绑定 Execution 并遵循父子作用域可见性；引擎按类型选择持久化策略，Serializable 是兜底但成本高。长期流程应只保存轻量流程数据或业务主键，不保存庞大领域对象。

启动实例时传变量的 API 原文：

```java
// 在通过流程定义ID发起流程实例时，设置流程变量
ProcessInstance startProcessInstanceById(String processDefinition, Map<String, Object> variables);
// 在通过流程定义ID发起流程实例时，设置流程变量和流程实例业务键
ProcessInstance startProcessInstanceById(String processDefinition, Map<String, Object> variables,
   String processInstanceKey);
// 在通过流程定义唯一键(可以指定流程定义的版本)发起流程实例时，设置流程变量
ProcessInstance startProcessInstanceByKey(String processDefinition, Map<String, Object> variables);
// 在通过流程定义唯一键(可以指定流程定义的版本)发起流程实例时，设置流程变量和流程实例业务键
ProcessInstance startProcessInstanceByKey(String processDefinition, Map<String, Object> variables,
    String processInstanceKey);
```

ExecutionService 变量操作：

```java
void setVariable(String executionId, String name, Object value);
void setVariables(String executionId, Map<String, ?> variables);
Object getVariable(String executionId, String name);
Object getVariables(String executionId, String variableName);
Set<String> getVariableNames(String executionId);
Map<String, Object> getVariables(String executionId, Set<String> variableNames);
```

> [!warning] 原始签名疑点
> 第四个方法按注释应“获取一个指定名称的变量”，但签名写 `Object getVariables(...)`，与上一行重复且方法名为复数，疑为抽取/原文错误。

TaskService 有类似 API，把 `executionId` 换成 `taskId`，操作任务绑定变量。

用户代码中的 Execution API 原文：

```java
Object getVariable(String key)
void setVariable(Map<String, ?> variables)
boolean hasVariable(String key)
boolean removeVariable(Srring key)
void removeVariables()
boolean hasVariables()
Set<String> getVariableKeys()
Map<String, Object> getVariables()
void createVariable(String key, Object value)
void createVariable(String key, Object value, String typeName)
```

> [!warning] 原始签名疑点
> `setVariable(Map...)` 从参数看更像批量方法，`Srring` 也拼错；应以实际 jBPM 4 API 为准。

#### 7.1 变量作用域

- 默认变量创建在顶级流程实例，称流程变量，全流程可见。
- 每个 Execution 都是一个变量作用域。
- 子 Execution 可见自己的变量和所有上级 Execution 变量。
- 流程实例是根 Execution，因此其变量对子执行可见。
- `createVariable` 可在 ActivityExecution/EventListenerExecution 等子执行上创建局部变量，父流程实例不可见。
- 原文称流程变量动态创建，“第一次访问即创建”；该表述与读/写 API 的触发点不够明确，需结合实现核对。

> [!info] 建议复习原书图表：Execution 树与变量作用域
> 核心结论：变量查找沿子执行向父执行可见，反向不可见；局部变量可遮蔽或隔离分支数据。

#### 7.2 变量类型

支持：String、Long 等简单类型、`byte[]`、`char[]`、long/String 主键的 Hibernate Entity，以及任意 Serializable。

引擎按预定顺序匹配类型，第一个成功类型决定持久化方式。Serializable 覆盖面最大，是最后兜底。

> [!warning] LOB 成本
> 除非必要，不要把变量存为 Serializable；它会在 `JBPM4_LOB` 增加一两条二进制记录，比简单类型数据库读写成本高。

#### 7.3 变量的自动更新

原文称 jBPM 4.3“自后”支持已序列化变量自动更新：用户代码取出持久化对象并原地修改，不必再次显式 set。

```java
public class UpdateSerializedVariables implements ActivityBehaviour {
    public void execute(ActivityExecution execution) {
        Set<String> messages = (Set<String>)execution.getVariable("message");
        // 修改之前已经持久化的流程变量
        messages.clear();
        messages.add("a");
    }
}
```

检测机制：事务提交前重新序列化对象，将新字节数组与读取时保存的原字节数组比较；不同则持久化更新。

> [!warning] 性能含义
> 自动脏检查需要序列化与字节比较，变量越大成本越高，也进一步说明流程上下文应保持轻量。

#### 7.5 小结

不要把整个 `Ticket` 领域对象塞进流程变量。推荐：

```text
业务数据库保存 Ticket 完整对象
流程实例只保存 ticketId
需要业务信息时按 ticketId 查询
```

这样把业务数据生命周期与流程状态解耦，减少 LOB、序列化兼容和流程定义升级负担。原文没有 7.4，小节编号直接到 7.5。

### 第8章 流程脚本

#### 8.1 Java统一表达式语言

jUEL（Java Unified Expression Language）简称 EL。原文归纳三类能力：

1. 动态读取 request 中 JavaBean、数据结构和内置对象。
2. 动态写数据，例如把表单输入写入 JavaBean。
3. 调用对象 public 方法，包括 static public 方法。

##### 8.1.2 值和方法表达式

EL 分两类：

| 类型 | 能力 |
|---|---|
| 值表达式 | 读取或设置值；右值只读，左值可读写 |
| 方法表达式 | 调用方法并返回结果 |

语法：

- `${...}`：原文称即时求值的右值表达式。
- `#{...}`：延迟求值，可作右值或左值。
- 方法表达式必须使用 `#{...}`，因为方法可能在容器生命周期的不同阶段调用。
- `#{object.method}` 与 `#{object["method"]}` 等价。
- `value="#{bean.method}"` 调用 bean 的 method，并把结果存入 value。

枚举属性必须提供 getter：

```java
public enum Suit {
    hearts {
        @Override
        public String getDesc() {
            return this.desc;
        }
    },
    spades {
        @Override
        public String getDesc() {
            return this.desc;
        }
    }
    ...
    ;
    public String desc="Suit Desc";
    public abstract String getDesc();
}
```

```text
${mySuit.desc}
```

> [!warning] 示例不可直接编译
> 枚举代码含 `...` 占位符；其目的只是说明 EL 通过 getter 读取 `desc`。

> [!note] 脚本与流程变量
> jPDL 中的 assignee、decision、Java 活动参数和 script 都依赖 EL；表达式可读写 Execution 变量，因此变量命名和作用域直接决定脚本结果。

## 第10章 深入jBPM

> [!abstract] 第10章主线
> 第10章讲 jPDL 的"高级装饰能力"：用 **timer** 给等待活动加超时与重复提醒、用 **工作日历** 区分自然时间与工作时间、用 **group活动** 做流程阶段编组、用 **jms活动** 与外部系统异步通信、用 **历史会话监听链** 做审计留痕、用 **FreeMarker** 做自定义 Web 任务表单、最后用 **流程实例迁移** 让运行中的实例平滑切换到新版流程定义。

> [!warning] 本章小节编号缺失 10.3
> 抽取出的语料从 `10.2 使用group活动编组流程` 直接跳到 `10.4 使用jms活动`，**没有 10.3**。原文目录里 10.3 的具体标题未被抽取，此处不做推测补全。

### 10.1 timer(定时器)能为您做什么

1. **timer 的两大功能**
   ① timer 可以定义在 `transition`（转移）元素中。当流程陷入 `state`、`task`、`sub-process` 等**等待活动**时，可以在该等待活动的 transition 上定义 timer；时间耗尽即触发转移。
   ② timer 可以定义在等待活动的**用户代码**中：负责事件监听的 `on` 元素支持 `timeout` 事件；当 `on` 监听 timeout 事件时，**`timer` 元素必须是该 `on` 元素的第一个子元素**。流程执行进入该等待活动时定时器被激活；若停留时间超过 `duedate`，事件被触发；执行离开该等待活动后，timer 被取消。

2. **timer 元素只有两个属性**

| 属性 | 类型 | 默认值 | 是否必需 | 描述 |
|---|---|---|---|---|
| `duedate` | 持续时间表达式 | 无 | **必需** | 指定多长时间后 timer 被触发 |
| `repeate` | 持续时间表达式 | 无 | 可选 | 第一次触发后，每隔多久再触发一次，是持续过程（例如 10 分钟） |

> [!warning] 属性名拼写：`repeate` 而非 `repeat`
> 属性表格里写的是 `repeate`，但 10.1.6 示例的 jPDL 中实际写作 `repeat="10 seconds"`。**原文前后拼写不一致**，此处两者都保留；使用时以源码为准核对。

#### 10.1.1 持续时间表达式(用于timer元素)

1. 语法：

```
quantity[business] {
    second|seconds|minute|minutes|hour|hours|day|days|week|weeks|month|months
    |year|years
}
```

- ① `quantity` 是正整数，描述时间的值。
- ② `business` 参数**可选**：带 `business` 表示按**工作日历**计算；不带则按**自然日历**（公历）计算。工作日历按预先配置的规则去除节假日与休息时间，只考虑工作时间。
- ③ 最后加上时间单位（second / minute / hour / day / week / month / year，单复数均可）。

> [!note] 考点：自然日历 vs 工作日历
> `10 minutes` 与 `10 business minutes` 在跨休息时段时结果完全不同；工作日历会把非工作时间"跳过"。

#### 10.1.2 工作日历

1. jBPM4.3 中系统默认的工作日历配置位于 classpath 根目录下的 `jbpm.businesscalendar.cfg.xml`：

```xml
<jbpm-configuration>
  <process-engine-context>
  <!-- 在business-calendar节点内配置工作时间 -->
    <business-calendar>
      <monday    hours="9:00-12:00 and 12:30-17:00"/>
      <tuesday   hours="9:00-12:00 and 12:30-17:00"/>
      <wednesday hours="9:00-12:00 and 12:30-17:00"/>
      <thursday  hours="9:00-12:00 and 12:30-17:00"/>
      <friday    hours="9:00-12:00 and 12:30-17:00"/>
      <holiday period="01/07/2008 - 31/08/2008"/>
    </business-calendar>
  </process-engine-context>  
</jbpm-configuration>
```

- ① 含义：工作时间为周一至周五 9:00–12:00 与 12:30–17:00；并指定 2008-07-01 至 2008-08-31 为假日。
- ② 上述配置基于默认实现类 `org.jbpm.pvm.internal.cal.BusinessCalendarImpl` 生效；若能满足需求，只需在 `<business-calendar>` 节点里调整工作时间。
- ③ 若默认实现无法满足需求，可自行实现 `org.jbpm.pvm.internal.cal.BusinessCalendar` 接口定制：

```java
public class CustomBusinessCalendar implements BusinessCalendar {
	/*
	     用来计算从一个时间点date，依据工作日历算法经过duration后，
	     到达的时间点。这个到达的时间点被返回
	 */
	@Override
	public Date add(Date date, String duration) {
		if ("birthday".equals(duration)) {
			// duration只简单接受一种参数birthday，并返回固定的时间点
			GregorianCalendar cal = new GregorianCalendar();
			cal.set(Calendar.MONTH, Calendar.DECEMBER);
			cal.set(Calendar.DAY_OF_MONTH, 22);
			return cal.getTime();
		}
		return null;
	}
}
```

- ④ `duration` 可通过 `new Duration(String duration)` 构造成 `org.jbpm.pvm.internal.cal.Duration` 类型对象，该对象即表示持续时间表达式。
- ⑤ 在 `jbpm.cfg.xml` 中添加如下配置使定制工作日历生效：

```xml
<process-engine-context>
    <object-class="xxx.CustomBusinessCalendar"/>
</process-engine-context>
```

> [!warning] 原文配置疑似缺属性名
> 上面第 ⑤ 条写作 `<object-class="xxx.CustomBusinessCalendar"/>`，缺少 `class` 之类的属性名（正常应为 `<object class="..."/>`）。**原样保留，未做修正**，实际配置请回看源文件。

#### 10.1.3 定时转移

1. jPDL：

```xml
<process name="TimerTransition" xmlns="http://jbpm.org/4.3/jpdl">
    <start g="97,154,48,48">
      <transition to="guardedWait"/>
    </start>
   <state g="286,158,257,82" name="guardedWait">
      <transition name="go to" to="next step" g="-45,-25"/>
      <transition name="timeout" to="escalation" g="-63,-25">
        <timer duedate="10 seconds"/>
      </transition>
   </state>
   <state g="317,393,166,60" name="escalation"/>
   <state g="773,184,124,53" name="next step"/>
</process>
```

流程发起后会在 `guardedWait` 等待，同时在 `timeout` 转移上创建定时器，10 秒钟后触发转移。

2. 测试代码：

```java
Execution processInstance = executionService.startProcessInstanceByKey("TimerTransition");
/**
    定时器的产生表现为一条Job记录被创建，jBPM引擎会使用jobExecutor来自动执行这个Job。
    在代码中使用managementService模拟定时器被触发、执行
    如果定时器在被触发之前，即在10分钟内发出执行信号离开guardedWait活动，
    则该定时器产生的Job会被自动清除
 */
Job job = managementService.createJobQuery().timers().processInstanceId(processInstance.getId()).uniqueResult();
managementService.executeJob(job.getId());
processInstance = executionService.findExecutionById(processInstance.getId());
```

> [!warning] 注释与代码不一致：10 秒 vs 10 分钟
> jPDL 中 `duedate="10 seconds"`，但测试注释写"在 10 分钟内发出执行信号"。**原文矛盾**，两者原样保留。

> [!note] 考点：定时器 = Job 记录
> 定时器不是内存里的线程，而是**持久化的一条 Job 记录**；由 `jobExecutor` 自动执行，测试中可用 `managementService.executeJob(job.getId())` 手动触发。离开等待活动时该 Job 被自动清除。

#### 10.1.4 定时事件

1. jPDL：

```xml
<process name="TimerEvent" xmlns="http://jbpm.org/4.3/jpdl">
    <start g="97,154,48,48">
      <transition to="guardedWait"/>
    </start>
   <state g="286,158,257,82" name="guardedWait">
      <on event="timeout">
        <!-- timer元素为timeout事件的必须元素。这里表示当流程在guardedWait活动时
                如果停留了10秒钟，则触发timeout(超时)事件 
        -->
        <timer duedate="10 seconds"/>
        <!-- 事件监听器Escalate被用来处理此超时事件 -->
        <event-listener class="com.sjw.demo.Escalate"/>
      </on>
      <transition g="-45,-25" name="go to" to="next step"/>
   </state>
   <state g="773,184,124,53" name="next step"/>
</process>
```

事件监听器：

```java
public class Escalate implements EventListener {
	public void notify(EventListenerExecution execution) {
		// 设置流程变量escalation的值为true来标识事件被触发
		execution.setVariable("escalation", Boolean.TRUE);
	}
}
```

测试代码：

```java
// 发起TimerEvent的流程实例
ProcessInstance processInstance = executionService.startProcessInstanceByKey("TimerEvent");
// 流程的执行一旦进入guardedWait活动，根据定义，timeout事件监听器的Job会立即产生，
Job job = managementService.createJobQuery().processInstanceId(processInstance.getId()).uniqueResult();
// 立即执行此Job，模拟timeout事件的触发
managementService.executeJob(job.getId());
processInstance = executionService.findProcessInstanceById(processInstance.getId());
Set<String> expectedActivityNames = new HashSet<String>();
expectedActivityNames.add("guardedWait");
/**
 因为我们在事件监听器Escalate中并没有发出执行信号使流程通过当前活动，因此断言流程实例
 仍然停留在 guardedWait活动是成立的
 */
 assertEquals(expectedActivityNames, processInstance.findActiveActivityNames());
 // 断言在事件监听器Escalate中设置流程变量标识成功，即证明事件被触发了
 assertEquals(Boolean.TRUE, executionService.getVariable(processInstance.getId(), "escalation"));
```

正常情况下，如果流程实例的 `guaredWait` 活动在 10 分钟内被完成，定时器被取消，`Escalate` 监听器不会执行，相关 Job 记录在持久层被**物理删除**。

> [!tip] 定时转移 vs 定时事件
> - 定时**转移**：timer 挂在 `<transition>` 上，超时后**自动沿转移走**。
> - 定时**事件**：timer 挂在 `<on event="timeout">` 里，超时后**执行监听器**，监听器不发出 signal，因此流程**仍停留在原活动**（这正是上面断言成立的原因）。

#### 10.1.5 工作日历定时

1. jPDL：

```xml
<process name="TimerBusinessTime" xmlns="http://jbpm.org/4.3/jpdl">
    <start g="97,154,48,48">
      <transition to="guardedWait"/>
    </start>
   <state g="286,158,257,82" name="guardedWait">
      <transition name="go to" to="next step" g="-45,-25"/>
      <transition name="timeout" to="escalation" g="-63,-25">
        <!-- 表示如果在当前活动停留9个"工作小时"后，将触发此timeout转移 -->
        <timer duedate="9 business hours"/>
      </transition>
   </state>
   <state g="317,393,166,60" name="escalation"/>
   <state g="773,184,124,53" name="next step"/>
</process>
```

假设 jBPM4 默认工作日历定义为：

```xml
...
 <business-calendar>
      <monday    hours="9:00-12:00 and 12:30-17:00"/>
      <tuesday   hours="9:00-12:00 and 12:30-17:00"/>
...
```

在默认工作日历下，假设 `TimerBusinessTime` 流程实例在**周一上午 11:30** 发起且一直未被处理，那么经过 9 个工作小时后，即**周二下午 13:00**，流程实例将经 `timeout` 转移离开 `guaredWait` 到达 `escalation`。

> [!question] 自测：手算一遍 9 business hours
> 周一 11:30 → 12:00 计 0.5h；下午 12:30 → 17:00 计 4.5h（周一合计 5h）；剩余 4h 落在周二上午 9:00 → 13:00（中间不含午休）。结论：周二 13:00。

#### 10.1.6 定时重复

1. jPDL：

```xml
<process name="TimerEvent" xmlns="http://jbpm.org/4.3/jpdl">
    <start g="97,154,48,48">
      <transition to="guardedWait"/>
    </start>
   <state g="286,158,257,82" name="guardedWait">
      <on event="timeout">
        <!-- 
            repeat属性的值10 seconds，表示在timeout事件被触发后，每隔10秒钟，
            事件监听器Escalate都会被执行一次
        -->
        <timer duedate="10 minutes" repeat="10 seconds"/>
        <event-listener class="com.sjw.demo.Escalate"/>
      </on>
      <transition g="-45,-25" name="go to" to="next step"/>
   </state>
   <state g="773,184,124,53" name="next step"/>
</process>
```

10 分钟后 timeout 事件第一次被触发（`Escalate` 第一次执行），之后每隔 10 秒反复触发，直到 `guardedWait` 活动被执行信号结束。

> [!note] 考点：重复定时器的终止条件
> 重复定时器**不会自己停**，只能靠流程离开该等待活动（signal）来终止。这就是"催办/升级"场景的实现方式。

### 10.2 使用group活动编组流程

1. group 活动**没有被 Eclipse 图形化流程设计器支持**，因此虽然可以在 jPDL 中定义，但**无法正常显示**。
2. 一对 `<group>` 标签可以把流程定义中的若干**连续活动**包含起来，实现按业务划分流程的"阶段"。与 `sub-process`（子流程）不同，**使用 group 不会产生新的流程定义**。
3. group 活动支持的元素：

| 元素 | 数目 | 描述 |
|---|---|---|
| `any activity`(任何活动) | 0..* | group 组中包含的其他活动 |
| `transition` | 0..* | group 的流出转移，即 group 活动的出口 |

4. jPDL：

```xml
<process name="GroupSimple" xmlns="http://jbpm.org/4.3/jpdl">
    <start g="97,154,48,48">
      <!-- 进入group活动evaluate document-->
      <transition to="evaluate document"/>
    </start>
    <group name="evaluate document">
        <start>
            <transition to="distribute docuemnt"/>
        </start>
        <state name="distribute docuemnt">
            <transition to="collect feedBack"/>
        </state>
        <state name="collect feedBack">
            <!-- 指向结束活动end，在这里离开group活动-->
            <transition name="approved" to="done" />
            <transition name="rejected" to="update document" />
        </state>
        <state name="update document">
            <transition  to="distribute docuemnt" />
        </state>
       <!-- group活动分组可以以一个end活动来标识结束，但不是必需的 -->
        <end name="done"/>
        <!-- group活动的出口 -->
        <transition to="publish document" />
    </group>
    <state name="publish document" />
</process>
```

5. 测试代码（原文为片段）：

```java
...
// approved转移指向group的end活动，即在这里离开group活动evaluate document
processInstance = executionService.signalExecutionById(pid, "approved");
// 断言流程实例处于group活动的下一步"publish document"
assertTrue(processInstance.isActive("publish document"))
```

6. group 活动几乎具备所有通用活动特性，还有若干**独特功能**：
   ① 可以在 group 活动上设置 `timer`，定时触发整组活动。
   ② group 活动可以有**多个 start 活动和多个 end 活动**，既可多个转移流入，也可多个转移流出：

```xml
...
<!--  当流程的执行进入group活动时，这两个start活动将同时并发开始执行 --> 
<group name="evaluate project">
    <start name="play">
        <transition to="distribute docuemnt"/>
    </start>
    <state name="distribute docuemnt" />
    ...
    <end name="document finished"/>
    <start name="plan">
        <transition to="make planning" />
    </start>
    <state name="make planning" />
    ..
    <end name="planning finished"/>
    <transition to="public ..."/>
</group>
...
```

   ③ group 支持**外部活动直接转移到其内部活动**，内部活动也可直接转移到外部活动，流入流出极其灵活。

> [!warning] 原文笔误
> 示例中活动名写作 `distribute docuemnt`（应为 `document`）、结尾 `<transition to="public ..."/>` 被省略号截断。原样保留，未做修正。

> [!question] 自测：group 与 sub-process 的区别？
> group 只是**编组/阶段**，不产生新流程定义、不产生子流程实例；sub-process 会产生独立的流程定义与子流程实例，可用 `parameter-in/out` 传参、用 `outcome-value` 影响父流程走向。

### 10.4 使用jms活动

1. jBPM4 提供 `jms` 活动以支持发送 [[JMS]] 消息。目前支持三种：**文本（TextMessage）、Map 对象（MapMessage）、序列化 Object 对象（ObjectMessage）**。
2. jms 活动的属性：

| 属性 | 类型 | 默认值 | 必需 | 备注 |
|---|---|---|---|---|
| `connection-factory` | JNDI 名称 | 无 | 是 | JMS 连接工厂的 JNDI 名称 |
| `destination` | JNDI 名称 | 无 | 是 | JMS Queue 或 Topic 的 JNDI 名称 |
| `transacted` | 布尔 {true\|false} | true | 可选 | 指定 JMS 消息发送是否被包含在事务里 |
| `acknowledge` | {auto\|client\|dups-ok} | 可选 | 可选 | 指定 JMS 消息的应答模式 |

3. JMS 子元素：

| 子元素 | 数目 | 说明 |
|---|---|---|
| `text` | 0..1 | 用来作为 JMS 消息发送的字符串 |
| `object` | 0..1 | 用来作为 JMS 消息发送的序列化 Java Object 对象 |
| `map` | 0..1 | 用来作为 JMS 消息发送的 Java Map 对象 |

jms 活动的消息**必须使用上面 3 个元素之一**，分别生成 `TextMessage`、`ObjectMessage`、`MapMessage`。

#### 10.4.1 模拟JMS服务

1. 为了"方便"测试，jBPM4 提供了**模拟的 JMS 服务**来测试 jms 活动。
2. `JbpmTestCase` 基于原始 JMS API 实现了如下 JMS 服务"模拟器"，可模拟等同于真实 JMS 应用的环境：

| API | 说明 |
|---|---|
| `jmsConsumeMessageFromQueue(String connectionFactoryJndiName, String queueJndiName, long timeout, boolean transacted, int acknowledgeMode)` | 从队列中消费一条消息 |
| `jmsConsumeMessageFromQueue(String connectionFactoryJndiName, String queueJndiName)` | 从队列中消费一条消息，默认参数：`timeout=1000`、`transacted=true`、`acknowledgeMode=Session.AUTO_ACKNOWLEDGE` |
| `jmsAssertQueueEmpty(String connectionFactoryJndiName, String queueJndiName, long timeout, boolean transacted, int acknowledgeMode)` | 断言指定的消息队列为空 |
| `jmsAssertQueueEmptyXA(String connectionFactoryJndiName, String queueJndiName, long timeout)` | 在 XA 事务控制下断言队列为空 |
| `jmsStartTopicListener(String connectionFactoryJndiName, String topicJndiName, boolean transacted, int acknowledgeMode)` | 开始监听消息主题，返回 `JmsTopicListener` |
| `jmsStartTopicListenerXA(String connectionFactoryJndiName, String topicJndiName)` | 在 XA 事务控制下监听主题，返回 `JmsTopicListener` |
| `JmsTopicListener.getNextMessage(long timeout)` | 获取消息主题下一条消息 |
| `JmsTopicListener.stop()` | 停止对消息主题监听 |

3. `JbpmTestCase` 基于 **Mockrunner** 项目包装了如下 API，可在独立运行环境中模拟 JMS 服务提供者，**无需启动任何 JMS 应用服务器**：

```java
// 创建一个消息队列
void jmsCreateQueue(String connectionFactoryJndiName, String queueJndiName)
// 删除一个消息队列
void jmsRemoveQueue(String connectionFactoryJndiName, String queueJndiName)
// 创建一个消息主题
void jmsCreateTopic(String connectionFactoryJndiName, String topicJndiName)
// 删除一个消息主题
void jmsRemoveTopic(String connectionFactoryJndiName, String topicJndiName)
```

测试时在 `setUp` / `tearDown` 中创建和删除消息队列，模拟一个 JMS 应用服务器环境：

```java
protected void setUp() throws Exception {
    super.setUp();
    jmsCreateQueue("java:/JmsXA", "queue/ProductQueue");
}
protected void tearDown() throws Exception {    
    jmsRemoveQueue("java:/JmsXA", "queue/ProductQueue");
    super.tearDown();
}
```

> [!warning] JNDI 名前后不一致
> 此处的示例用 `java:/JmsXA`，而 10.4.2 起的示例用 `java:JmsXA`（少一个斜杠）。**原文两处写法不同**，均原样保留。

#### 10.4.2 JMS文本消息

1. jPDL：`start ------> Send Message(jms) -------> wait(state)`

```xml
<process name="JmsQueueText" xmlns="http://jbpm.org/4.3/jpdl">
   <start name="start1" g="151,134,48,48">
      <transition to="Send Message"/>
   </start>
   <jms name="Send Message" g="315,178,144,69"
        connection-factory="java:JmsXA"
        destination="queue/jbpm-test-queue"
        transacted="false">
        <!-- text元素指定文本格式的消息体 -->
        <text>This is the Body</text>
      <transition to="wait"/>
   </jms>
   <state name="wait" g="516,163,92,52"/>
</process>
```

测试代码：

```java
public class Chapter6_16 extends JbpmTestCase {
	// 单元测试保存流程定义的部署Id
	String deploymentId;

	@Override
	protected void setUp() throws Exception {
		super.setUp();
		// 部署流程定义到数据库中
		deploymentId = repositoryService.createDeployment().addResourceFromClasspath("process22.jpdl.xml").deploy();
		// 创建一个JMS消息队列
		jmsCreateQueue("java:JmsXA", "queue/jbpm-test-queue");
	}

	@Override
	// test()方法执行完成后调用
	protected void tearDown() throws Exception {
		// 删除一个JMS消息队列
		this.jmsRemoveQueue("java:JmsXA", "queue/jbpm-test-queue");
		repositoryService.deleteDeploymentCascade(deploymentId);		
		super.tearDown();
	}

	public void test() throws JMSException {
		executionService.startProcessInstanceByKey("JmsQueueText");
		TextMessage textMsg = (TextMessage)jmsConsumeMessageFromQueue("java:JmsXA",
				"queue/jbpm-test-queue",
				1000,false,Session.AUTO_ACKNOWLEDGE);
		assertEquals("This is the Body", textMsg.getText());
	}
}
```

#### 10.4.3 JMS Object消息

1. jPDL：`start ------> Send Message(jms) -------> wait(state)`

```xml
<process name="JmsQueueObj" xmlns="http://jbpm.org/4.3/jpdl">
   <start name="start1" g="151,134,48,48">
      <transition to="Send Message"/>
   </start>
   <jms name="Send Message" g="315,178,144,69"
        connection-factory="java:JmsXA"
        destination="queue/jbpm-test-queue"
        transacted="false">
        <!-- 指定一个名为object的流程变量对象作为消息的内容发送 -->
        <object expr="${object}">
      <transition to="wait"/>
   </jms>
   <state name="wait" g="516,163,92,52"/>
</process>
```

测试代码（注意 `setUp` 和 `tearDown` 中必须有创建和删除 JMS 消息的代码）：

```java
Map<String, Object> var = new HashMap<String, Object>();
// 设置流程变量，作为Jms消息发送参数
var.put("object","this is a object");
executionService.startProcessInstanceByKey("JmsQueueText", var);
ObjectMessage objMessage = (ObjectMessage)jmsConsumeMessageFromQueue("java:JmsXA",
				"queue/jbpm-test-queue",
				1000,false,Session.AUTO_ACKNOWLEDGE);
assertEquals("This is the Body", objMessage.getObject());
```

> [!warning] 示例存在多处矛盾（原样保留，未修正）
> 1. `<object expr="${object}">` **未闭合**（缺 `/>` 或 `</object>`）。
> 2. 流程定义名为 `JmsQueueObj`，测试却 `startProcessInstanceByKey("JmsQueueText")`（用的是 10.4.2 的流程名）。
> 3. 变量放入的是 `"this is a object"`，断言却是 `"This is the Body"`。
> 三者互相矛盾，实际使用时必须回看源文件核对。

#### 10.4.4 JMS Map消息

1. jPDL：`start ------> Send Message(jms) -------> wait(state)`

```xml
<process name="JmsQueueMap" xmlns="http://jbpm.org/4.3/jpdl">
   <start name="start1" g="151,134,48,48">
      <transition to="Send Message"/>
   </start>
   <jms name="Send Message" g="315,178,144,69"
        connection-factory="java:JmsXA"
        destination="queue/jbpm-test-queue"
        transacted="false">
        <!-- 在map元素中使用entry元素定义"键-值"结构的Map消息 -->
        <map>
            <entry>
                <key><string value="x"/></key>
                <key><string value="foo"/></key>
            </entry>
        </map>
      <transition to="wait"/>
   </jms>
   <state name="wait" g="516,163,92,52"/>
</process>
```

测试代码（注意 `setUp` 和 `tearDown` 中必须有创建和删除 JMS 消息的代码）：

```java
executionService.startProcessInstanceByKey("JmsQueueMap");
MapMessage mapMessage = (MapMessage)jmsConsumeMessageFromQueue("java:JmsXA",
				"queue/jbpm-test-queue",
				1000,false,Session.AUTO_ACKNOWLEDGE);
assertTrue(mapMessage.itemExists("x"))
assertEquals("foo", mapMessage.getObject("x"));
```

> [!warning] Map 消息示例结构可疑
> `<entry>` 内出现**两个 `<key>`**（`<string value="x"/>` 与 `<string value="foo"/>`），而测试期望的是 `x → foo` 的键值映射；正常结构应为 key + value 成对。原文如此，保留原样并标注矛盾。

### 10.5 历史会话监听链

1. 流程实例生命周期中会经历很多事件（流程实例创建、任务分配、活动结束等）。这一系列"历史事件"在发生时都会被工作流引擎**默认的"历史会话"**处理，记录发生时间等历史信息，然后写入持久层数据库。
2. jBPM4 允许开发者**自定义历史事件监听器**；当监听的历史事件被触发时，自定义历史会话也会被调用。
3. 在 jBPM4 配置文件的 `transaction-context` 节点中配置自己的历史会话，**多个即代表链**：

```xml
...
<transaction-context>
    <history-sessions>
        <object class="....MyProcessStartListener" />
        <object class="....MyProcessEndListener" />
    </history-sessions>
</transaction-context>
```

jBPM4 默认配置文件 `jbpm.default.cfg.xml` 中系统默认的历史配置：

```xml
<transaction-context>
    <history-sessions>
        <object class="org.jbpm.pvm.internal.history.HistorySessionImpl" />
    </history-sessions>
</transaction-context>
```

4. 历史会话必须实现 `org.jbpm.pvm.internal.history.HistorySession` 接口：

```java
public class MyProcessStartListener implements HistorySession {
    @Override
    public void process(HistoryEvent historyEvent) {
        /**
            根据实际的需要捕获响应的历史事件(historyEvent)，这里，只处理
            流程实例创建的事件-------ProcessInstanceCreate
        **/
        if (historyEvent instanceof ProcessInstanceCreate) {
            ...
        }
    }
}
```

5. 可以根据 `HistoryEvent` 对象判断具体的历史事件类型：

| 历史事件类型 | 含义 |
|---|---|
| `ActivityEnd` | 活动结束 |
| `ActivityStart` | 活动开始 |
| `AutomaticEnd` | 自动活动结束，即流程陷入等待状态 |
| `DecisionEnd` | 判断活动结束 |
| `ProcessInstanceCreate` | 流程实例创建 |
| `ProcessInstanceEnd` | 流程实例结束 |
| `ProcessInstanceMigration` | 流程实例合并 |
| `TaskActivityStart` | 任务活动开始 |
| `TaskAssign` | 任务分配 |
| `TaskComplete` | 任务完成，继续自活动结束(ActivityEnd)事件 |
| `TaskCreated` | 任务创建 |
| `TaskDelete` | 任务被删除，区别于任务完成(TaskComplete)事件 |
| `TaskUpdated` | 任务更新 |
| `VariableCreate` | 变量创建 |
| `VairableUpdated` | 变量更新 |

> [!warning] `VairableUpdated` 拼写
> 原文写 `VairableUpdated`（而非 `VariableUpdated`），与同表的 `VariableCreate` 不一致。原样保留，可能是 OCR/笔误。

> [!note] 考点：历史会话 vs 事件监听器（`<on>`）
> `<on>` 事件监听器是**流程定义级**、写在 jPDL 里、随流程定义部署；历史会话监听链是**引擎级**、写在 `jbpm.cfg.xml` 的 `transaction-context` 里，对所有流程实例生效，更适合做统一审计。

### 10.6 自定义Web任务表单

1. 在 jBPM4 中使用 Web 任务表单，可以通过 `form` 属性把表单绑定在 `task` 活动或 `start` 活动上。配置了基于 **FreeMarker** 模板库的表单会自动被渲染并显示给用户。

#### 10.6.1 基本思路

1. `start` 活动和 `task` 活动的定义支持 `form` 属性，`form` 属性的值即对表单的引用。无论引用的是 jsp 表单还是 ftl（FreeMarker 模板）表单，**jBPM4 工作流引擎本身并不解释这个属性，只负责持久化它**。
2. jPDL：

```xml
<process name="VacationRequest" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="50,178,48,48" name="start" form="com/sjw/demo/request_vacation.ftl">
      <transition to="verify_request"/>
   </start>
   <task name="verify_request" g="349,189,242,52" form="com/sjw/demo/request_request.ftl">
      <transition to="end1"/>
      <transition to="end2"/>
   </task>
   <end name="end1" g="824,149,48,48"/>
   <end name="end2" g="852,332,48,48"/>
</process>
```

> [!tip] 引擎不解释 form，只存储
> 渲染动作由 **jBPM4 Web Console** 完成；换成自研前端时，需要自己读取 `form` 属性值并渲染。

#### 10.6.2 表单格式

1. jBPM4 Web Console 可以渲染 ftl 任务模板的工作流客户端应用。基于 Web Console 的 ftl 任务表单结构是可以包含**任意文本的 HTML 页面**，但必须包含一个 `form` 元素，遵循以下规范：

| 序号 | 规范 |
|---|---|
| ① | 需要以 `ftl` 为扩展名 |
| ② | 必须部署到 jBPM4 持久化资源库中：`deployment.addResourceFromClasspath("...");` |
| ③ | `form` 元素的 `action` 属性必须是 `${form.action}` |
| ④ | `form` 元素的 `enctype` 属性必须是 `multipart/form-data` |
| ⑤ | form 元素中的**每个输入控件**会成为**同名的流程变量** |
| ⑥ | **所有流程变量**都会寻找 form 元素中**同名的输入控件**，注入值 |
| ⑦ | form 中可以预设一个名称为 `outcome` 的控件，任务完成后该控件的值将指示流程的下一步**转移名称** |

2. `verify_request.ftl`：

```html
<html>
	<head>
	   <title>hi</title>
	</head>
	<body>
		<!-- form元素是必须的，如果用在jBPM4 Web Console上，其action属性
			也是固定的-->
		<form action="${form.action}" method="Post" enctype="multipart/form-data">
			<!-- jBPM4 Web Console会自动将下面这两个流程变量的值注入页面-->
			<h3>your employee, ${employee_name} would like to go on vacation</h3>
			Number of days: ${number_of_days}<br/>
			<hr/>
			<!-- 下面这个输入控件和reason变量绑定-->
			<input type="textarea" name="reason"/><br/>
			<!-- 这个submit控件的名称为outcome，则点击提交任务后，jBPM4 Web
				Console将根据其值选择流程的转移-->
			<input type="submit" name="outcome" value="${transition}">
		</form>
	</body>
</html>
```

3. jPDL：

```xml
<process name="VacationRequest" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="50,178,48,48" name="start" form="com/sjw/demo/request_vacation.ftl">
      <transition to="verify_request"/>
   </start>
   <task name="verify_request" g="349,189,242,52" form="verify_request.ftl" assignee="alex">
      <transition name="end" to="end1"/>
      <transition to="end2"/>
   </task>
   <end name="end1" g="824,149,48,48"/>
   <end name="end2" g="852,332,48,48"/>
</process>
```

4. 测试代码：

```java
public class Chapter6_17 extends JbpmTestCase {
	// 单元测试保存流程定义的部署Id
	String deploymentId;

	@Override
	protected void setUp() throws Exception {
		super.setUp();
		// 部署流程定义和verify_request.ftl到数据库中
		deploymentId = repositoryService.createDeployment().addResourceFromClasspath("process23.jpdl.xml")
				.addResourceFromClasspath("verify_request.ftl").deploy();

	}

	@Override
	// test()方法执行完成后调用
	protected void tearDown() throws Exception {
		repositoryService.deleteDeploymentCascade(deploymentId);
		super.tearDown();
	}

	public void test() throws JMSException {
        // 必须为模板中使用的变量定义，否则模板展示时报错
		Map<String, Object> vars = new HashMap<String, Object>();
		vars.put("employee_name", "sjw");
		vars.put("number_of_days", 5);
		vars.put("transition", "end");
		ProcessInstance pi = executionService.startProcessInstanceByKey("VacationRequest", vars);
	}
}
```

注意部署 jPDL.xml 文件和 ftl 文件的方式（两者都要 `addResourceFromClasspath`）。

> [!warning] 两处 jPDL 的 form 路径写法不同
> 10.6.1 中 task 的 form 为 `com/sjw/demo/request_request.ftl`，10.6.2 中同一 task 的 form 为 `verify_request.ftl`。原文不一致，保留原样。
> 另外 `test() throws JMSException` 与本例无关（应为复制自 JMS 示例的残留）。

### 10.7 流程实例的自动迁移

1. 一般情况下，流程定义版本升级后，会使用**最新版本**发起流程实例；如果需要，也可以指定一个**旧版本**发起。但**已经存在的流程实例会一直绑定在发起它们的流程定义下，直到结束**。
2. 客户对该功能提出了变更需求：
   ① 当基于旧流程定义的实例不再重要时，要求：新流程定义发布后，这些旧实例需要被**立即无条件终止**。
   ② 需要对**所有或特定**的旧流程实例进行迁移，把基于旧定义运行中的实例按一定规则**切换到新版本定义**上。
3. jBPM4 提供了 `migrate-instance` 流程定义元素，可较好支持上述两种需求。目前 **jBPM4.3 已稳定支持 `state` 活动的迁移实现，但其他活动的迁移覆盖不如预期**。
4. 下面 4 个小节都基于这个原始流程进行迁移。`processOrignal.jpdl.xml`：
   `start ----> a(state) ----> b(state) ----> c(state) ----> end`

```xml
<process name="foobar" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="215,120,48,48" name="start">
      <transition to="a"/>
   </start>
   <state name="a" g="236,218,92,52">
      <transition to="b"/>
   </state>
   <state name="b" g="275,311,92,52">
      <transition to="c"/>
   </state>
   <state name="c" g="369,397,92,52">
      <transition to="end"/>
   </state>
   <end g="433,483,48,48" name="end"/>
</process>
```

> [!warning] 原文术语与文件名笔误
> 正文写的是 `migrate-instance` 元素，而 jPDL 里实际写作 `<migrate-instances />`（带 s）；文件名 `processOrignal.jpdl.xml` 应为 `Original`。均原样保留。

> [!info] 迁移能力边界
> 官方明示：**只有 `state` 活动迁移稳定**，`task`/`fork`/`sub-process` 等覆盖不佳。生产上做版本升级必须先在测试环境验证迁移结果。

#### 10.7.1 简单的流程实例迁移

1. 若新版本流程定义相对旧版本满足如下条件即可简单迁移：
   ① 流程定义**结构相同**，覆盖旧流程定义的所有活动名称；
   ② 允许新流程定义**新增活动**，但旧流程定义的所有活动在新流程定义中都存在。
2. 这样做的意义之一：可以把**新的事件监听定义"强加"在旧的流程实例上**。
3. 在旧流程定义基础上修改的新流程定义 jPDL：`start---->a(state)---->b(state)---->c(state)---->end`

```xml
<process name="foobar" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="215,120,48,48" name="start">
      <transition to="a"/>
   </start>
   <state name="a" g="236,218,92,52">
      <transition to="b"/>
   </state>
   <state name="b" g="275,311,92,52">
      <transition to="c"/>
   </state>
   <state name="c" g="369,397,92,52">
      <transition to="end"/>
   </state>
   <end g="433,483,48,48" name="end"/>
   <!-- 标识实例迁移的元素在此 -->
   <migrate-instances />
</process>
```

实例迁移元素 `migrate-instances` **只有一个属性 `action`，默认为 `migrate`**。

4. 假设上面的新 `foobar` 流程定义被部署，而旧的 `foobar` 已有两个实例在运行（一个停在 `a`，一个停在 `b`），那么这两个实例就会被"迁移"。

5. 代码：

```java
public class Chapter6_Orignal extends JbpmTestCase {
	// 单元测试保存流程定义的部署Id
	String deploymentId;
	List<String> deploymentIds = new ArrayList<String>();

	@Override
	protected void setUp() throws Exception {
		super.setUp();
		
	}

	@Override
	// test()方法执行完成后调用
	protected void tearDown() throws Exception {
		//repositoryService.deleteDeploymentCascade(deploymentId);
		//super.tearDown();
	}

	public void test() throws JMSException {
		// 部署旧版本的foobar流程定义
		ProcessDefinition p1 = this.deployProcessDefinition("processOrignal.jpdl.xml");
		// 发起流程实例，并将流程实例执行到指定的活动。这里将旧流程定义的实例执行到a活动
		ProcessInstance pi1 = this.startProcAndSignalTo(p1, "a");
		// 将旧流程定义指定行到b活动
		ProcessInstance pi2 = this.startProcAndSignalTo(p1, "b");
		// 部署新版本的foobar流程定义
		ProcessDefinition p2 = this.deployProcessDefinition("processNew1.jpdl.xml");
		// 获取新版本流程定义迁移后的两个实例：pi1和pi2
		pi1 = executionService.findProcessInstanceById(pi1.getId());
		pi2 = executionService.findProcessInstanceById(pi2.getId());
		// p2.getId()获取新流程定义的ID，在这里断言流程实例已经绑定到新流程。
		assertEquals(p2.getId(), pi1.getProcessDefinitionId());
		assertEquals(p2.getId(), pi2.getProcessDefinitionId());
		// 断言被迁移后的流程实例的当前活动没有收到影响
		assertEquals(pi1, pi1.findActiveExecutionIn("a"));
		assertEquals(pi2, pi2.findActiveExecutionIn("b"));
	}
	
	// 部署指定路径下的流程定义
	protected ProcessDefinition deployProcessDefinition(String procFilePath) {
		String deploymentId = repositoryService.createDeployment().addResourceFromClasspath(procFilePath).deploy();
		deploymentIds.add(deploymentId);
		return repositoryService.createProcessDefinitionQuery().deploymentId(deploymentId).uniqueResult();
	}
	
	// 根据流程定义发起实例、并执行到指定活动
	protected ProcessInstance startProcAndSignalTo(ProcessDefinition procDef, String actName) {
		// 发起流程实例
		ProcessInstance procInst = executionService.startProcessInstanceById(procDef.getId());
		// 不断推动流程前进，直到到达指定活动
		while (!procInst.isActive(actName)) {
			procInst = executionService.signalExecutionById(procInst.getId());
		}
		return procInst; 
	}
}
```

> [!note] 考点：简单迁移的两个断言
> 迁移后要断言**两件事**：① `getProcessDefinitionId()` 已切换到新定义 ID；② `findActiveExecutionIn(活动名)` 证明**当前活动未变**（停在 a 的还在 a，停在 b 的还在 b）。

#### 10.7.2 终止流程实例运行的迁移

1. 大多数业务要求：新流程定义产生后，依赖旧流程定义的实例**自动结束**。该需求由 `migrate-instances` 元素的 `action="end"` 满足：

```xml
<process name="foobar" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="215,120,48,48" name="start">
      <transition to="a"/>
   </start>
   <state name="a" g="236,218,92,52">
      <transition to="b"/>
   </state>
   <state name="b" g="275,311,92,52">
      <transition to="c"/>
   </state>
   <state name="c" g="369,397,92,52">
      <transition to="end"/>
   </state>
   <end g="433,483,48,48" name="end"/>
   <!-- 标识实例迁移的元素在此 -->
   <migrate-instances action="end"/>
</process>
```

2. 同样部署新旧两套流程定义、发起两条旧实例（在部署新定义之前），一条到 `a`、一条到 `b`。不同的是这两条实例将**被终止**：

```java
// 部署旧版本的foobar流程定义
ProcessDefinition p1 = this.deployProcessDefinition("processOrignal.jpdl.xml");
// 发起流程实例，并将流程实例执行到指定的活动。这里将旧流程定义的实例执行到a活动
ProcessInstance pi1 = this.startProcAndSignalTo(p1, "a");
// 将旧流程定义指定行到b活动
ProcessInstance pi2 = this.startProcAndSignalTo(p1, "b");
// 部署新版本的foobar流程定义
ProcessDefinition p2 = this.deployProcessDefinition("processNew1.jpdl.xml");
// 断言流程实例已经终止
assertProcessInstanceEnded(pi1);
assertProcessInstanceEnded(pi2);
```

3. 被 `migrate-instances` 元素终止的流程实例，状态会被设置为 **`aborted`**，并持久化到数据库中。

> [!warning] 10.7.2 与 10.7.1 的部署文件名相同
> 两处都部署 `processNew1.jpdl.xml`，但行为（迁移 vs 终止）只由 `action` 属性决定。若照抄示例，务必确认 `processNew1.jpdl.xml` 里到底是 `<migrate-instances/>` 还是 `<migrate-instances action="end"/>`。

#### 10.7.3 应用活动映射的迁移

1. 在复杂迁移场景中，需要把**旧流程定义的活动映射到新流程定义的活动**。典型场景：
   ① 新版本流程定义**删除**了旧版本中的某些活动；
   ② 旧版本中的某些活动名称在新版本中被**改名**。
   为此 `migrate-instances` 提供了 `activity-mapping` 子元素，该元素**必需**两个属性：

| 属性 | 含义 |
|---|---|
| `old-name` | 映射的源，旧版本流程定义的活动名称 |
| `new-name` | 映射的目标，新版本流程定义的活动名称 |

2. 新 jPDL：

```
新流程：start---->a(state)---->b(state)---->c(state)---->d(state)----->end 
                                    |                                                       |
                                    |----------|                    |-------------|
                                                   |                    |
旧流程：start---->a(state)---->b(state)---->c(state)----->end
```

```xml
<process name="foobar" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="215,120,48,48" name="start">
      <transition to="a"/>
   </start>
   <state name="a" g="236,218,92,52">
      <transition to="b"/>
   </state>
   <state name="b" g="275,311,92,52">
      <transition to="c"/>
   </state>
   <state name="c" g="369,397,92,52">
      <transition to="end"/>
   </state>
   <end g="433,483,48,48" name="end"/>
   <!-- 标识实例迁移的元素在此 -->
   <migrate-instances>
      <!-- 映射旧定义的b活动到新定义的a活动 -->
      <activity-mapping new-name="a" old-name="b"/>
      <!-- 映射旧定义的c活动到新定义的d活动 -->
      <activity-mapping new-name="d" old-name="c"/>
   </migrate-instances>
</process>
```

3. 新流程定义发布后：旧实例若在 `b` 等待，则被切换到新的 `a`；若在 `c` 等待，则被切换到新的 `d`。单元测试：

```java
// 部署旧版本的foobar流程定义
ProcessDefinition p1 = this.deployProcessDefinition("processOrignal.jpdl.xml");
// 基于旧流程定义发起3个实例，分别指向a,b,c活动
ProcessInstance pi1 = this.startProcAndSignalTo(p1, "a");
ProcessInstance pi2 = this.startProcAndSignalTo(p1, "b");
ProcessInstance pi3 = this.startProcAndSignalTo(p1, "c");
ProcessDefinition p2 = this.deployProcessDefinition("processNew2.jpdl.xml");
// 获取经过迁移后的实例
pi1 = executionService.findProcessInstanceById(pi1.getId());
pi2 = executionService.findProcessInstanceById(pi2.getId());
pi3 = executionService.findProcessInstanceById(pi3.getId());
// 断言流程定义已经切换到新版本
assertEquals(p2.getId(), pi1.getProcessDefinitionId());
assertEquals(p2.getId(), pi2.getProcessDefinitionId());
assertEquals(p2.getId(), pi3.getProcessDefinitionId());
// 根据迁移的规则，经过迁移后，断言a活动仍然在a活动
assertEquals(pi1, pi1.findActiveExecutionIn("a"));
// 断言b活动被映射到了a活动
assertEquals(pi2, pi2.findActiveExecutionIn("a"));
// 断言c活动被映射到了d活动
assertEquals(pi3, pi3.findActiveExecutionIn("d"));
// 以下3个流程实例分别继续执行
pi1 = executionService.signalExecutionById(pi1.getId());
pi2 = executionService.signalExecutionById(pi2.getId());
// 这里流程实例pi2被执行了2次
pi2 = executionService.signalExecutionById(pi2.getId());
pi3 = executionService.signalExecutionById(pi3.getId());
// 断言，根据新流程定义a活动执行到了b活动
assertEquals(pi1, pi1.findActiveExecutionIn("b"));
// 由于实例2执行了2次，所有它由a到了c
assertEquals(pi2, pi2.findActiveExecutionIn("c"));
// 位于活动d的流程实例3经过一次执行，就结束了
assertTrue(pi3.isEnded());
```

> [!question] 自测：为什么 pi1 与 pi2 迁移后都在 a，signal 一次后结果却不同？
> signal 一次后：pi1 从 `a` 到 `b`；pi2 也从 `a` 出发到 `b`，但它被多 signal 了一次，于是到达 `c`。pi3 在 `d`，新流程里 `d` 的下一个转移指向 `end`，因此一次 signal 即 `isEnded()`。

#### 10.7.4 自定义迁移处理器

1. 当上述三种方式仍不能满足需求时，可以使用**自定义迁移处理器**实现自己的逻辑。
2. 自定义迁移处理器需要实现的接口是 `org.jpbm.pvm.internal.migration.MigrationHandler`：

```java
public interface MigrationHandler {
    // 实现自定义逻迁移逻辑，3个参数分别是：新流程定义对象、当前流程实例对象和迁移描述对象
    void migrateInstance(ProcessDefinition newProcessDefinition,
        ProcessInstnace processInstnace,
        MigrationDescriptor migrationDescriptor);
}
```

> [!warning] 接口全限定名与参数类型拼写错误（原文如此）
> 包名写作 `org.jpbm.pvm.internal.migration`（应为 `org.jbpm...`）；参数类型写作 `ProcessInstnace`、变量名 `processInstnace`（应为 `ProcessInstance`）；注释也写作"自定义逻迁移逻辑"（缺"辑"）。**全部原样保留**，实际编码请以 jBPM4 jar 中的真实接口为准。

3. 迁移处理器需要在 jPDL 中作为 `migration-handler` 元素的属性指定。**一旦指定了自定义迁移处理器，此流程定义所需迁移的实例都会在执行完系统默认迁移逻辑后，再被自定义迁移处理器处理**；若设定了 `migrate-instances` 的 `action="end"`，则自定义处理器会在流程实例**结束之前**被调用——因此可以通过定制逻辑**设定特殊的流程实例结束状态**。

```xml
<process name="foobar" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="215,120,48,48" name="start">
      <transition to="a"/>
   </start>
   <state name="a" g="236,218,92,52">
      <transition to="b"/>
   </state>
   <state name="b" g="275,311,92,52">
      <transition to="c"/>
   </state>
   <state name="c" g="369,397,92,52">
      <transition to="end"/>
   </state>
   <end g="433,483,48,48" name="end"/>
   <!-- 标识实例迁移的元素在此 -->
   <migrate-instances>
      <!-- 通过class属性指定迁移处理器 -->
       <migration-handler class="..."/>
   </migrate-instances>
</process>
```

4. `MigrationHandler` 的实现：

```java
public class MigrationHandlerImpl implements MigrationHandler {
	@Override
	 // 实现自定义逻迁移逻辑，3个参数分别是：新流程定义对象、当前流程实例对象和迁移描述对象
	public void migrateInstance(ProcessDefinition newProcessDefinition, ProcessInstance processInstance, MigrationDescriptor migrationDescriptor) {
		// 获取流程实例执行服务
		ExecutionService executionService = EnvironmentImpl.getFromCurrent(ExecutionService.class);
		if (executionService == null)
			return;
		// 这是自定义迁移逻辑：结束基于旧流程定义的实例，并设置其状态为"aborted by migration"(因为迁移而中止)
		executionService.endProcessInstance(processInstance.getId(), "aborted by migration");
	}
}
```

5. 测试代码：

```java
ProcessDefinition pd1 = this.deployProcessDefinition("processOrignal.jpdl.xml");
ProcessInstance pi1 = this.startProcAndSignalTo(pd1, "a");
ProcessInstance pi2 = this.startProcAndSignalTo(pd1, "b");
// 断言流程实例未结束
assertNotNull(pi1);
assertNotNull(pi2);
// 部署新流程定义
this.deployProcessDefinition("processNew3.jpdl.xml");
// 根据自定义迁移处理逻辑，流程实例被结束
this.assertProcessInstanceEnded(pi1.getId());
this.assertProcessInstanceEnded(pi2.getId());
```

> [!warning] 实现类签名与接口声明不一致
> 接口声明的参数类型是 `ProcessInstnace`，而实现类中写的是 `ProcessInstance`。二者若照抄无法构成合法重写（`@Override`），说明原文至少有其一为笔误/排版错误。保留原样，实际使用时统一为 `ProcessInstance`。

> [!note] 考点：四种迁移方式对比
> | 方式 | jPDL 写法 | 效果 |
> |---|---|---|
> | 简单迁移 | `<migrate-instances />` | 旧实例切到新定义，活动名不变 |
> | 终止迁移 | `<migrate-instances action="end"/>` | 旧实例被终止，状态 `aborted` |
> | 活动映射迁移 | `<activity-mapping new-name="" old-name=""/>` | 旧活动按映射落到新活动 |
> | 自定义处理器 | `<migration-handler class="..."/>` | 默认迁移后再执行自定逻辑，可定制结束状态 |

## 第12章 流程虚拟机原理

> [!abstract] 第12章主线
> **PVM**（Process Virtual Machine，流程虚拟机）是 jBPM4 的**内核抽象层**：它把"流程如何流转"与"活动具体做什么"彻底解耦。jPDL 只是 PVM 接口的一个官方实现，如同 Hibernate 之于 JPA。

1. jBPM4 PVM 的设计初衷：通过**实现接口和定制插件**的方式兼容多种流程定义语言和流程场景活动，为所有业务流程提供一套**通用 API**。无论是对 jBPM 原有流程定义语言做扩展，还是重新实现一套专用流程定义语言，都可以通过实现 PVM 的接口规范完成。
2. 本质上，PVM 是一种**特定可执行的图形化开发框架**；基于 PVM 规范的流程定义可以实例化为"执行流"，它拥有可表现为图形的数据结构。可以把 PVM 看作 JVM 或 JPA 之类的引擎/标准，共同之处在于：
   - ① **如同 JVM**：只要完全实现了 PVM 的接口规范，PVM 的流程虚拟机就可以通过这些接口执行你"设计"的任务业务流程定义。
   - ② **如同 JPA**：PVM 定制了一套 Java 接口标准供你实现；**jPDL 就是这套接口的官方实现**，就像 Hibernate3 对于 JPA 标准的实现一样。

### 12.1 PVM的架构

1. 具体地说，PVM 把**流程定义**从具体的**活动行为**中剥离出来。PVM 仅负责从流程的一个活动到下一个活动中**提取流程的执行上下文**，将活动的具体行为**委派给定制、可插拔的 Java 类**，并提供一组活动行为 API 作为 PVM 与活动行为实现代码之间的接口。因此本质上，**jPDL 流程定义语言及其解释代码仅仅是一系列流程活动行为的实现和解析器**。

2. 从 PVM 的角度看一条业务流程的生命周期，首先业务流程被定义出来：

```
submit loan request
            |
        evaluate----reject-------->
            |    approve                   |
        wire money                       |
            |                                    |
        archive                              |
            |                                    |
        end<-------------------------|
```

- ① 流程定义可看作**静态的业务过程模板**，由**活动（Activity）**和**转移（Transition）**组成。活动的行为被封装在该类型活动定义的实现中，各种类型的活动定义组成整个流程结构。

3. 组成 PVM 流程定义的几个要素的结构类图：

```
CompositeElementImpl<------聚合---------|
            ||| 继承                                         |
|-----------------------------------|              |
|                                                |              |
ProcessDefinitionImpl          ActivityImpl<---------------------------------->TransitionImpl
```

- `ProcessDefinitionImpl`（流程定义）和 `ActivityImpl`（活动定义）都需要**继承** `CompositeElementImpl`；而活动定义**内聚于** `CompositeElementImpl`，使流程定义拥有包含多个活动定义的能力，同时也赋予**活动可以包含活动**的特性（例如 `group` 活动可包含多个不同类型的活动）。
- 活动定义与转移定义 `TransitionImpl` 的**互相聚合**关系表明：
  - ① 活动可以具有多个**流入转移**（`incomningTransitions`）
  - ② 活动可以具有多个**流出转移**（`outgoingTransitions`）
  - ③ 转移**只能**从一个源活动到一个目的活动

> [!warning] `incomningTransitions` 拼写
> 原文写 `incomningTransitions`（多了一个 n），应为 `incomingTransitions`。原样保留。

4. PVM **没有包含任何具体活动类型的实现**，它只提供执行环境和一组 API，这些 API 由具体活动类型去实现。活动**可以是等待状态**，这意味着可以把活动的控制权交给流程控制系统的外部（例如人工任务活动或异步执行）。**当流程实例陷入等待状态，表示流程实例的上下文需要被持久化到数据库中，相关事务也要被提交**。

5. 流程的"**根执行（Root Execution）**"已经和流程实例**合二为一**，但一个流程实例仍然可以生成多个"**子执行**"。每个执行都可视为一个指向当前活动的指针：

```
                submit loan request
                    |
                evaluate----reject-------->
                    |    approve                   |
exe--------->wire money                    |
                    |                                    |
                archive                              |
                    |                                    |
                end<-------------------------|
```

注：`exe`（执行）总是指向流程实例当前活动。

6. `ExecutionImpl` 是**自我依赖**的（有实例变量 `Collection<ExecutionImpl> executions`），即可以有多个子执行。这也证明：必要时流程实例（根执行）可分解为若干子执行（executions）**并行运行**；每个子执行必然持有对其父执行的引用（实例变量 `ExecutionImpl superProcessExecution`）。每个执行都和一个（当前）活动 `ActivityImpl` 关联（实例变量 `ActivityImpl activity`），即执行是指向当前活动的"**指针**"。

> [!note] 考点：PVM 三个核心实现类的关系
> `ProcessDefinitionImpl` / `ActivityImpl` 都继承 `CompositeElementImpl`（因此可嵌套）；`ActivityImpl` 与 `TransitionImpl` 双向聚合（流入/流出）；`ExecutionImpl` 自依赖形成**执行树**，根执行 = 流程实例。

> [!info] 建议复习原书图表：第12章 - 流程定义结构类图
> 结论：**流程定义 = 活动 + 转移的图结构**；活动可嵌套（group/sub-process）；转移严格一对一（源→目的）。执行流（Execution）是指向图中当前节点的"指针"，可分裂成树以支持并发。

### 12.2 PVM的实现

1. jBoss 系列产品已经在 PVM 基础上完成了 **jPDL、BPEL 和 Seam PageFlow** 三个实现。

> [!tip] 一句话记住 PVM 的定位
> PVM 不做流程语言，只做"图 + 执行指针 + 可插拔活动行为"的运行时；jPDL / BPEL / PageFlow 都是跑在它上面的**语言实现**。

## 第13章 jBPM的设计思想

> [!abstract] 第13章主线
> 一句话概括 jBPM4 的设计哲学：**不要修改 jBPM，要扩展 jBPM**——因为 jBPM 的架构是开放的。本章从 API 设计、执行环境、命令模式、服务设计、历史处理、持久化表结构六个角度拆解这套开放性，最后给出一个"客户化任务查询命令"的完整扩展示例。

1. **不要尝试修改 jBPM，尝试扩展 jBPM，因为 jBPM 的架构是开放的。**

### 13.1 API设计

1. jBPM4 工作流引擎的核心 **PVM**，主要依靠 **4 组服务 API** 支持各种不同执行模式下的流程工作。这 4 组"核心"服务 API 包括：

| 序号 | 服务 | 说明 |
|---|---|---|
| ① | **流程定义服务**：Process Service | 流程定义相关 |
| ② | **流程执行服务**：Execution Service | 流程实例执行相关 |
| ③ | **流程管理服务**：Management Service | Job 等管理 |
| ④ | **指令服务**：Command Service | 命令执行通道 |

应用程序通过这 4 组 API 与 PVM 进行数据交互，这些交互都在**支持事务的持久模式**下运行。这 4 组服务 API 中有很多需要被 jBPM4 客户端应用开发者经常使用，例如：

```
Process Service                         Execution Service                       Management Service
        |                                                      |                                                    |
        |---------------------------------------|--------------------------------------|
                                                               |
|------------------------Command Service(包含多个拦截器Interceptor)---------------|  
|                                   |                                                                                            |
|                                   |                                                                                            |
|                                   |                                                                                            |
|       -------------------- |                                                                                            |
|       |                                                                                                                        |
|       |                                                                                                                        |
|  指令集(Commands)------客户端API                                                                      |
|--------------------------------------运行时环境-------------------------------------------|  
```

一些服务 API 例如：
- `ExecutionService.startProcessInstnaceByKey`：发起流程实例
- `TaskService.completeTask`：完成任务

2. 开发者还可以直接使用**客户端 API** 执行一些流程操作。客户端 API 是核心工作流程模型对外暴露的公共方法，**客户端 API 不会进行任何持久化操作**。实际上，客户端 API **直接操作工作流模型上的执行对象**，操作结果需要通过调用相应的**服务 API** 保存才能持久化到数据库中。
   一些客户端 API 例如：
   - `ProcessInstance.getName`：获取流程实例名称
   - `Task.setAssignee`：设置任务分配者

> [!warning] 原文拼写
> `startProcessInstnaceByKey`（应为 `startProcessInstanceByKey`）。原样保留。

> [!note] 考点：服务 API vs 客户端 API
> **服务 API 会持久化**（走 CommandService、受事务控制）；**客户端 API 只改内存模型**，必须再调用服务 API 保存。混淆二者会导致"改了但没入库"。

3. 以下介绍**活动 API** 和**事件监听 API**，属于流程定义的范畴。

#### 13.1.1 活动API

1. 活动 API 被用来提供流程活动**在运行时**的行为，因此每一个类型的活动实际上是一种**流程组件**。所有活动类型都需要实现 `ActivityBehaviour` 接口，该接口提供控制流程执行的方法：

```java
public interface ActivityBehaviour  {
  // 当执行对象到达活动的行为时，参数即为指向对象
  void execute(ActivityExecution execution) throws Exception;
}
```

通过提供活动执行对象（`ActivityExecution`）使这个活动具有"有所作为"的能力。执行对象的类型必须实现 `ActivityExecution` 接口，该接口定义了活动所能执行的**控制流程推进**的所有方法：

```java
public interface ActivityExecution extends OpenExecution {
    // 获取活动名称
    String getActivityName();
    // 等待执行信号
    void waitForSignal();
    // 以下是选定的转移路径的相关方法
    void takeDefaultTransition();
    void take(String transitionName);
    // 执行子活动
    void execute(String activityName);
    // 以下是完成活动执行的相关方法
    void end();
    void end(String state);
    // 设置活动优先级
    void setPriority(int priority);
}
```

> [!tip] `waitForSignal()` 是"等待活动"的本质
> `state`、`task`、`sub-process` 这类等待活动，实现里就是调用 `execution.waitForSignal()` 把控制权交出并**持久化上下文、提交事务**；之后靠外部 signal 唤醒。

#### 13.1.2 事件监听API

1. 事件监听 API 用来实现用户定制的事件监听。事件监听可以处理被监听到的流程事件，它与活动 API **唯一的区别是不能控制流程执行**：

```java
public interface EventListener extends Serializable {
  void notify(EventListenerExecution execution) throws Exception;
}
```

`EventListenerExecution` 与活动 API 中的参数 `ActivityExecution` 相同之处是都继承自 `OpenExecution` 接口，但不同的是 `EventListenerExecution` 中的方法就只剩下一个：

```java
public interface EventListenerExecution extends OpenExecution {
    void setPriority(int priority);
}
```

因此**流程推进路径必然无法被事件监听器所改变**。

> [!note] 考点：为什么监听器改不了流程走向？
> 因为它只拿到 `setPriority`，没有 `take()` / `end()` / `waitForSignal()`。想改变走向必须写**活动**（`ActivityBehaviour`）。这也解释了 10.1.4 中 `Escalate` 只设置了变量、流程仍停在 `guardedWait`。

### 13.2 执行环境设计

1. 为了使流程在不同事务环境下执行（如 JavaEE、Spring 等），PVM 提供一个**执行环境对象**，根据配置的环境执行**服务延迟加载**、**获取事务管理服务**等操作。
2. 执行环境通过 `EnviromentFactory`（环境工厂）对象创建。目前 jBPM4 有两个环境工厂的实现：
   - ① `ProcessEngineImpl`：**默认的 JavaEE 环境**支持
   - ② `SpringProcessEngine`：基于 **Spring 框架**的环境支持
3. 获取默认环境工厂对象的代码：

```java
ConfigurationImpl cfg = new ConfigurationImpl();
// 指定当前环境的配置文件
cfg.setResource("jbpm.cfg.xml");
// 创建环境工厂对象
EnviromentFactory enviromentFactory = new ProcessEngineImpl(cfg);
// 可以执行任意流程操作：
Enviroment enviroment = enviromentFactory.openEnviroment();
try {
    // 这里获取PVM资源，执行任意流程操作
    enviroment.get(Session.class);
} finally {
    enviromentFactory.close();
}
```

注：通过 `Enviroment` 对象获取的流程服务**受到事务控制**。

4. 也可以通过 `Configuration` 类加载默认的配置文件，方便获取各项流程服务，而不需要直接操作 `Enviroment` 对象：

```java
ProcessEngine processEngine = Configuration.getProcessEngine();
RepositoryService repositoryService = processEngine.get(RepositoryService.class);
```

> [!warning] `Enviroment` / `EnviromentFactory` 拼写
> 原文多处写作 `Enviroment`、`EnviromentFactory`、`openEnviroment`（正确应为 `Environment`）。注意 13.7 示例代码中又写回了正确的 `Environment`。**两种写法均原样保留**，实际编码以 jBPM4 jar 为准。

### 13.3 命令设计

1. jBPM4 采用 **Command（命令）模式**作为实现流程逻辑的核心思想。所有"命令"都需要继承 `Command` 接口，在这个接口提供的"环境块"（即 `execute` 方法）中实现逻辑：

```java
public interface Command<T> extends Serializable {
    T execute(Enviroment enviroment) throws Exception;
}
```

**每个"命令"都是一个独立的事务操作**，即每一个 `execute` 方法的实现都被一个 Hibernate 事务所包含。

2. jBPM4 鼓励用户定制自己的"**用户命令**"，去实现特定的业务需求。如：

```java
public class MyUserCommand implements Command<Void> {
    public void execute(Enviroment enviroment) throws Exception {
        // 从环境对象中获取执行服务
        ExecutionService exeService = enviroment.get(ExecutionService.class);
        // 利用执行服务完成逻辑，这里的executionId可以是由类构造方法设置的成员域
        executionService.signalExectuionById(executionId);
        ...       
    }
}
```

可以使用流程引擎来执行命令：

```java
ProcessEngine processEngine = Configuration.getProcessEngine();
processEngine.execute(new MyUserCommand());
```

> [!warning] 示例签名不一致（原文如此）
> ① `implements Command<Void>` 却把 `execute` 声明为 `void`（应为 `Void execute(...)` 并返回 null）。
> ② `signalExectuionById` 拼写（应为 `signalExecutionById`）。
> ③ 局部变量声明为 `exeService`，下面调用的是 `executionService`。
> 原样保留，未改写为可编译版本。

### 13.4 服务设计

1. jBPM4 的服务 API 提供给外部（如客户端应用）作为操作工作流引擎的通道，也被用来对外暴露 PVM 持久化操作的调用。
2. 目前 jBPM4 对外提供很多服务，如 `RepositoryService`、`ExecutionService`、`ManagementService`。
3. 因为 jBPM4 中**所有的流程逻辑都被封装成为命令（Command）**，因此这 3 个服务方法的实现其实都在执行命令。所有 PVM 命令都统一**委派给 `CommandService`** 去调用，`CommandService` 接口如下：

```java
public interface CommandService {
    // 用来标识一般情况下的CommandService实现：在同一个线程中使用一个事务执行所有命令
    String NAME_TX_REQUIRED_COMMAND_SERVICE = "txRequestCommandService";
    // 用来标识CommandService的另一种实现：为每个命令的执行新开启一个事务
    String NAME_NEW_TX_REQUIRED_COMMND_SERVICE = "newTxRequestCommandService";
    // 执行命令。
    <T> T execute(Command<T> command);
}
```

即假如调用 `executionService.signalExecutionById(execution.getId());`，实际后台执行过程：
- ① `ExecutionServiceImpl.signalExecutionById(execution.getId());`（`ExecutionServiceImpl` 是接口 `ExecutionService` 的实现）
- ② 由于这些服务都继承 `AbstractServiceImpl`，而 `AbstractServiceImpl` 有一个实例变量 `CommandService`，因此它们直接使用该变量调用 `CommandService` 的 `execute` 方法，其中的 `Command` 参数是一个命令 `SignalCmd`：

```java
commandService.execute(new SignalCmd(executionId, null, null));
```

4. jBPM4 默认的配置文件 `jbpm.default.cfg.xml` 中设置了如下服务：

```xml
<jbpm-configuration>
  ...
  <process-engine-context>   
    <repository-service />
    <repository-cache />
    <execution-service />
    <history-service />
    <management-service />
    <identity-service />
    <task-service />
...
```

`CommandService` 的实现也需要在配置文件中指定。`CommandService` 的整体实现可以看成是**环绕在命令周围的一群拦截器（Interceptor）组成的一条"职责链"**。可以组合不同的拦截器、按不同顺序、在不同环境下实现不同的持久化事务策略。

5. jBPM4 在配置文件 `jbpm.tx.hibernate.cfg.xml` 中描述其 `CommandService` 的各种实现策略：

```xml
<jbpm-configuration>

  <process-engine-context>
    <!-- 一般情况下的CommandService实现 -->
    <command-service name="txRequiredCommandService">
      <skip-interceptor />
      <retry-interceptor />
      <environment-interceptor />
      <standard-transaction-interceptor />
    </command-service>
    <!-- 对每个命令新启事务的CommandService实现 -->
    <command-service name="newTxRequiredCommandService">
      <retry-interceptor />
      <environment-interceptor policy="requiresNew" />
      <standard-transaction-interceptor />
    </command-service>
...
```

- ① 各个服务（如 `repository-sercice`、`execution-service`）将会按照需要**选择合适的 CommandService** 执行命令。**`CommandService` 本身就是拦截器**——没错，各种拦截器（例如 `retry-interceptor`）实现正是 `CommandService` 接口。若干个 `CommandService` 被配置成**责任链**来拦截命令的调用，这样各个服务就可以选择不同的策略（由不同的职责链决定）去执行命令，而**无须变更命令本身**。
- ② 以 `newTxRequiredCommandService` 的实现为例，根据配置，它在调用一条命令时会依次执行：

| 拦截器 | 作用 |
|---|---|
| `retry-interceptor` | 在数据库**乐观锁失败**时，捕获 Hibernate 的 `StaleObjectExceptions`，并**重新尝试**调用命令 |
| `environment-interceptor` | 为命令的调用提供一个环境对象 `EnviromentImpl` |
| `standard-transaction-interceptor` | 初始化一个标准事务对象（`StandardTransaction`），Hibernate 的会话/事务会被这个标准事务作为一个**资源**使用 |

最后由默认的 `DefaultCommandService` 来调用命令。当然，jBPM4 也支持其他方式调用命令，通过配置可以使用。

> [!warning] 原文拼写与截断
> `repository-sercice`（应为 `repository-service`）、`NAME_NEW_TX_REQUIRED_COMMND_SERVICE`（`COMMND`）、以及 13.4 第 5 条结尾"通过配置可以使用："**后文缺失**（原文被截断）。原样保留并标注缺失。

> [!info] 建议复习原书图表：第13章 - 服务 API 与 CommandService 结构图
> 结论：三层结构 —— **服务 API（Repository/Execution/Management/Task...）→ CommandService 拦截器链 → 指令集（Commands）→ 运行时环境**；客户端 API 直接作用于模型，不经过 CommandService，因此不持久化。

### 13.5 历史流程处理原理

1. 在 jBPM4 中，整个流程实例执行过程的**各个关键阶段**都加入了"将流程实例数据存入历史库"的**历史事件触发器**，实现了把已完成的流程实例及其数据归入专门的**历史流程数据表**的机制。
2. 具体实现原理：
   - ① 历史事件在流程实例运行过程中被触发，然后根据**分类被分发到配置好的 `HistorySession`** 中：所有历史事件都会委派给一个 `HistorySession` 接口处理。它的默认实现 **`HistorySessionImpl`** 将调用相应的历史事件对象（`HistoryEvent`）的 `process` 方法执行处理逻辑。
   - ② `HistoryEvent` 是**临时事件**，即此类型的事件**本身不会被持久化**。在 `HistoryEvent` 对象的 `process` 方法中，**历史实体被构建**，例如 `HistoryPorcessInstance`、`HistoryActivityInstance` 等。
   - ③ 同时在 `process` 方法中，历史事件创建的**历史实体与当前的流程实体是对应、归并的关系**。例如 `PorcessInstanceCreate` 事件会创建 `HistoryProcessInstance` 对象和持久化数据记录；`ProcessInstanceEnd` 事件设置对应的 `HistoryProcessInstance` 对象和持久化数据记录的**状态属性值为"结束"**。

> [!warning] 原文拼写
> `HistoryPorcessInstance`、`PorcessInstanceCreate`（应为 `Process`）。原样保留。

3. **流程历史库**：
   - ① 当流程实例或活动实例结束时，就会向流程历史库中写入数据。这些数据对于运行中的流程来说都是**过时的**。流程历史库使用 **5 张数据表**维护着 **4 种实体**的历史信息：

| 历史实体 | 查询 API |
|---|---|
| (历史)流程实例 | `historyService.createHistoryProcessInstanceQuery` |
| (历史)活动实例 | `historyService.createHistoryActivityInstanceQuery` |
| (历史)任务 | `historyService.createHistoryTaskQuery` |
| (历史)流程变量 | `historyService.createHistoryDetailQuery` |

   - ② 另外，每种流程实体的历史运行细节都被专门的"**历史细节表**"保存。`HistoryService` 根据历史细节表提供诸如：
     - `avgDurationPreActivity(processDefinitionId)`：**获取活动平均执行时间**
     - `choiceDistribution(processDefinitionId, activityName)`：**获取活动转移选择次数**
     等方法供流程数据分析调用。

> [!note] 考点：历史库的价值
> 历史库与运行时库分离，运行时只保留"活"的数据（结束后即清理/归档），历史库保留全过程用于**审计与流程挖掘**（平均耗时、分支选择分布）。

### 13.6 数据持久化设计

1. 目前 jBPM4 是基于 **Hibernate** 框架的。
2. jBPM4 流程定义资源和实例运行时数据表：

| 数据表 | 内容 |
|---|---|
| `JBPM4_DEPLOYMENT` | 流程定义的**部署记录** |
| `JBPM4_DEPLOYPROP` | 已部署的流程定义的**具体属性** |
| `JBPM4_LOB` | 流程定义的相关资源，包括 jPDL XML、图片、用户代码 Java 类等，以**二进制格式**统一存储 |
| `JBPM4_JOB` | 异步活动或定时执行的 **Job 记录** |
| `JBPM4_VARIABLE` | 流程实例的变量 |
| `JBPM4_EXECUTION` | 流程实例及执行对象 |
| `JBPM4_SWIMLANE` | 任务泳道（属于**流程定义**的数据） |
| `JBPM4_PARTICIPATION` | 任务参与者（属于**流程实例**的数据） |
| `JBPM4_TASK` | 流程实例的任务记录 |

3. jBPM4 流程历史数据表：

| 数据表 | 内容 |
|---|---|
| `JBPM4_HIST_PROINST` | 历史的流程实例记录 |
| `JBPM4_HIST_ACTINST` | 历史的活动实例记录 |
| `JBPM4_HIST_TASK` | 历史的任务实例记录 |
| `JBPM4_HIST_VAR` | 历史的流程变量数据 |
| `JBPM4_HIST_DETAIL` | 流程实例、活动实例、任务实例运行过程中的**历史明细数据**，为效率分析等流程数据挖掘提供基础数据 |

4. jBPM4 身份认证数据表：

| 数据表 | 内容 |
|---|---|
| `JBPM4_ID_USER` | 用户记录 |
| `JBPM4_ID_MEMBERSHIP` | 用户和用户组之间的关联关系 |
| `JBPM4_ID_GROUP` | 用户组记录 |

> [!question] 自测：17 张表分几类？
> 运行时/定义类 9 张（DEPLOYMENT、DEPLOYPROP、LOB、JOB、VARIABLE、EXECUTION、SWIMLANE、PARTICIPATION、TASK）+ 历史类 5 张（HIST_*）+ 身份类 3 张（ID_*）。注意 **SWIMLANE 属于定义数据，PARTICIPATION 属于实例数据**——这是易错点。

### 13.7 扩展jBPM4的API满足客户化的需求

1. jBPM 本身提供的 API 不能满足所有的业务流程，所以可以**尝试去扩展 jBPM 的 API**，而不是搞一套复杂或混乱的流程定义模型。
2. 可以**定制查询服务**：假设你想用很多属性来过滤任务列表，例如按优先级、日期、执行人、任务名称等条件获取任务列表。显然，用目前 jBPM4 的 `TaskService` 查询接口实现比较麻烦，可以**扩展 jBPM4 的命令服务**，实现一个"客户化任务查询命令"：

```java
// 实现Command接口，成为定制的jBPM4命令
public class CustomTaskQueryCommand implements Command<List<Task>> {
	private static final long serialVersionUID = -3437074735395800903L;
	private int taskPriority; // 任务优先级
	private String taskDescLike; // 任务描述(模糊查询)
	private Date taskCreateFrom; // 任务创建时间范围-起始
	private Date taskCreateTo;	// 任务创建时间范围-结束
	
	public CustomTaskQueryCommand(int taskPriority, String taskDescLike, 
			Date taskCreateFrom, Date taskCreateTo) {
		this.taskPriority = taskPriority;
		this.taskDescLike = taskDescLike;
		this.taskCreateFrom = taskCreateFrom;
		this.taskCreateTo = taskCreateTo;
	}

	@Override
	public List<Task> execute(Environment environment) throws Exception {
		// 从Enviroment对象中可以获取包括Hibernate会话在内的所有工作流引擎运行时资源
		Session session = environment.get(Session.class);
		// 使用Hibernate3的条件查询API
		Criteria criteria = session.createCriteria(TaskImpl.class);
		// 任务的字段属性在Hibernate配置文件jbpm.task.hbm.xml中可以看到
		// 设置任务优先级参数到对应字段priority
		if (taskPriority != 0)
			criteria.add(Restrictions.eq("priority", taskPriority));
		// 设置任务描述参数到对应字段description，注意这里是模糊查询
		if (taskDescLike != null)
			criteria.add(Restrictions.like("description", "%"+taskDescLike+"%"));
		// 设置任务的创建时间范围，即设定createTime所在的区间范围
		if (taskCreateFrom != null && taskCreateTo != null)
			criteria.add(Restrictions.between("createTime", taskCreateFrom, taskCreateTo));
		List<?> list = criteria.list();
		return (List<Task>)list;
	}
}
```

测试代码：

```java
public class Chapter13_1 extends JbpmTestCase {
		@Override
		protected void setUp() throws Exception {
			super.setUp();
			// 创建3个任务，分别给他们设置优先级和描述属性，创建时间即为当前系统时间
			// 创建名为laundry的任务
			Task task = taskService.newTask();
			task.setName("laundry");
			task.setPriority(10);
			task.setDescription("This is a laundry task.");
			String taskLaundryId = taskService.saveTask(task);
			// 创建名为dishes的任务
			task = taskService.newTask();
			task.setName("dishes");
			task.setPriority(20);
			task.setDescription("This is a dishes task.");
			String taskDishesId = taskService.saveTask(task);	
			// 创建名为iron的任务
			task = taskService.newTask();
			task.setName("iron");
			task.setPriority(30);
			task.setDescription("This is a iron task.");
			String taskIronId = taskService.saveTask(task);					
		}

		@Override
		// test()方法执行完成后调用
		protected void tearDown() throws Exception {			
			//super.tearDown();
		}

		public void test() {
			// 任务的创建时间自1999年12月22日起
			Calendar createFrom = Calendar.getInstance();
			createFrom.set(1999, 11, 22);
			// 至当前时间为止
			Calendar createTo = Calendar.getInstance();
			/*
			 *  构造"自定义任务查询命令"对象，在构造方法中设置查询条件：任务优先级为20，任务描述
			 *  包含"dishes task"，时间范围...
			 */
			Command<List<Task>> taskQueryCmd = new CustomTaskQueryCommand(20, "dishes task", 
					createFrom.getTime(), createTo.getTime());	
			// 通过Configuration.getProcessEngine方法拿到当前的流程引擎对象，执行"自定义任务查询"命令
			List<Task> tasks = Configuration.getProcessEngine().execute(taskQueryCmd);
			assertEquals(1, tasks.size());
			assertEquals("dishes", tasks.get(0).getName());
			assertEquals("This is a dishes task.", tasks.get(0).getDescription());
		
		}
}
```

> [!tip] 定制命令的标准套路
> ① 实现 `Command<T>` 并定义 `serialVersionUID`（命令可序列化）；② 在 `execute(Environment)` 里用 `environment.get(Session.class)` 拿到 Hibernate `Session`；③ 直接用 Hibernate `Criteria`/HQL 查询 `TaskImpl` 等实现类；④ 用 `Configuration.getProcessEngine().execute(cmd)` 执行，自动获得事务与重试。

> [!note] 考点：为什么用定制命令而不是拼 TaskService 查询？
> 因为命令直接运行在**引擎的运行时环境**里，能拿到 `Session`、`Environment` 等全部资源，并自动享有事务、重试拦截器；而服务 API 的查询接口是固定封装，复杂组合条件很难表达。

## 第14章 随需而配的jBPM4

1. 官方发布的 `jbpm.jar` 根路径中包含了一些**默认提供的配置文件**，用户可以选择包含或排除某些功能——通过向 `jbpm.cfg.xml` 中导入选定的配置文件，例如：

```xml
<import resource="jbpm.default.cfg.xml" />
```

2. 这些默认提供的配置文件如下：

| 配置文件 | 作用 |
|---|---|
| `jbpm.default.cfg.xml` | 流程引擎的主配置文件 |
| `jbpm.identity.cfg.xml`、`jbpm.jboss.idm.cfg.xml` | 身份认证相关的配置文件 |
| `jbpm.jbossremote.cfg.xml` | 基于 JBoss 应用服务器实现**分布式远程调用**的配置文件 |
| `jbpm.jobexecutor.cfg.xml` | Job 执行器配置文件，用于配置**异步活动和定时器 Job** 的执行策略 |
| `jbpm.task.lifecycle.xml` | 任务生命周期状态定义的配置文件。默认有开启(open)、挂起(suspended)、取消(cancelled)、完成(completed) 四种状态 |
| `jbpm.tx.hibernate.cfg.xml`、`jbpm.tx.jta.cfg.xml`、`jbpm.tx.spring.cfg.xml` | Hibernate 事务、JTA 事务和 Spring 事务的配置文件 |
| `jbpm.variable.types.xml` | 流程变量**数据类型映射**的配置文件 |
| `jbpm.wire.bindings.xml`、`jbpm.jpdl.bindings.xml` | 基于 jBPM4 的 **IoC 架构**，将引擎组件绑定在运行环境中的配置文件 |
| `jbpm.businesscalendar.cfg.xml` | 工作日历的配置文件 |

### 14.1 配置文件设计概要

1. 一个典型的 jBPM4 总体配置文件 `jbpm.cfg.xml` 如下：

```xml
<jbpm-configuration>
  <import resource="jbpm.default.cfg.xml" />
  <import resource="jbpm.businesscalendar.cfg.xml" />
  <import resource="jbpm.tx.hibernate.cfg.xml" />
  <import resource="jbpm.jpdl.cfg.xml" />
  <import resource="jbpm.bpmn.cfg.xml" />
  <import resource="jbpm.identity.cfg.xml" />
  <import resource="jbpm.mail.templates.examples.xml" />
</jbpm-configuration>
```

其中 `jbpm.default.cfg.xml` 包含了默认的关键配置。

2. 当需要增加现有功能时，可以考虑导入其他配置文件或修改配置。例如：若需在 **JTA 环境**中运行 jBPM4，则导入 `jbpm.tx.jta.cfg.xml` 替换 `jbpm.tx.hibernate.cfg.xml`。也可以直接在 `jbpm.cfg.xml` 中指定配置项，**替换**导入的配置文件中的配置。

> [!warning] 小节编号缺失 14.2
> 语料从 `14.1 配置文件设计概要` 直接跳到 `14.3 配置身份认证组件`，**没有 14.2**。原文目录该节标题未被抽取，不做推测补全。

### 14.3 配置身份认证组件(组织适配器)

1. 目前 jBPM4 提供两套身份认证实现：
   - ① `IdentitySessionImpl`：jBPM4 **默认**的身份认证组件
   - ② `JBossIdmIdentitySessionImp`：针对 JBoss 应用服务器 **IDM** 身份认证机制的实现

> [!warning] 类名结尾：`Imp` 而非 `Impl`
> 原文写 `JBossIdmIdentitySessionImp`（少一个 `l`）。原样保留。

2. 如果要**定制自己的身份认证组件**：
   - ① 删除 `jbpm.cfg.xml` 中的如下配置：

```xml
<import resource="jbpm.identity.cfg.xml" />
```

   - ② 在 `jbpm.cfg.xml` 中加入如下配置：

```xml
<transaction-context>
    <object class="...."/>
</transaction-context>
```

3. 定制身份认证组件，需要实现如下接口：

```java
public interface IndentitySession {
    // 创建一个用户对象(User)，返回用户ID
    String create(String userId, String givenName, String familyName, String
        businessEmail);
    // 根据用户Id获取用户对象
    User findUserById(String userId);
    // 根据用户Id数组获取用户列表
    List<User> findUsersById(String... userIds);
    // 获取所有用户的列表
    List<User> findUsers();
    // 删除用户
    void deleteUser(String userId);
    // 创建一个用户组，返回用户组Id
    Strng createGroup(String groupName, String groupType, String parentGroupId);
    // 根据用户组ID获取用户对象
    List<User> findUserByGroup(String groupId);
    // 根据用户组ID获取用户组对象
    Group findGroupById(String groupId);
    // 根据用户ID和用户组类型获取用户组列表
    List<Group> findGroupByUserAndGroupType(String userId, String groupType);
    // 根据用户ID获取其所属的用户组列表(表明一个用户可以属于多个用户组)
    List<Group> findGroupByUser(String userId);
    // 删除用户组
    void deleteGroup(String groupId);
    // 关联用户和用户组，并设置用户在组中的角色(这个角色属性可以不设置)
    void createMembership(String userId, String groupId, String role);
    // 删除用户组和用户的关系
    void deleteMembership(String userId, String groupId, String role);
}
```

还要实现客户化的 `User` 和 `Group` 类型才行。**`IdentitySession`、`User`、`Group` 这 3 个接口可以视为 jBPM4 的"组织适配器"体系**——这也是一套较新的组织权限系统定义：用户可以通过实现、扩展这 3 个接口来**适配任何已有的组织权限系统**，即抛弃 jBPM4 自带的组织权限数据表，基于自己的实现重整整个权限系统的持久层。

> [!warning] 接口名与返回值拼写错误（原文如此）
> 接口名写作 `IndentitySession`（应为 `IdentitySession`）；`createGroup` 返回类型写作 `Strng`（应为 `String`）。两处原样保留。

> [!note] 考点：为什么要做"组织适配器"
> 企业里通常已有自己的用户/组织/权限系统。实现 `IdentitySession` + `User` + `Group`，就能让 jBPM4 的 `assignee` / `candidate-groups` / `swimlane` 直接引用**自建系统的用户与组**，避免数据双写。

## 第15章 异步工作执行器

1. 对于 jPDL 中定义的**异步活动**和**定时工作**，jBPM 利用**事务性的异步消息和定时器 Job** 来实现。这两者都不属于标准 Java 平台提供的功能，因此 jBPM4 使用了支持**集群环境**的 `JobExecutor` 组件来执行异步消息和定时器 Job。

### 15.1 设计原理

1. 默认情况下，当调用一个服务（如 `TaskService`、`ExecutionService`）的方法时，整个调用的生命周期会在**同一个线程**中，且这个线程由**客户端应用发起**（例如一个 HTTP 请求）。
2. 大多数情况下，自动活动执行不需要太多时间，上述方式完全满足要求。而当自动活动时间过长、或需要等到指定时间执行时，可以**将一个活动标记为异步**：工作流引擎执行到此活动时，不在主线程（客户端发起调用的线程）中执行它，而是**开启一个线程执行它**。此机制也被用于执行定时器和异步邮件。如图所示：

```
异步活动--------job------>数据库
                                        |       |
                                        |       |
                                查询job  完成job
                                        |        |
                       |----------->指令服务<----------|
                       |                                              |
              接受job命令                                   执行job命令
                       |                                              |
                       |                                              |
                    job分发线程----job---------->job执行线程池
```

- ① 流程执行过程中，当遭遇异步活动或定时器工作时，工作流引擎**首先创建一个相应的 Job 对象到数据库中**，这个 Job 对象主要描述**执行时间**和**需要执行的逻辑**。注意：**创建 Job 的机制是可插拔的**，意味着以后可以使用 JMS、JCR 等技术替换。
- ② `JobExecutor` 随工作流引擎启动开始运行，会**不断扫描数据库中的 Job 对象**，识别可执行的 Job。`JobExecutor` 也是一个管理器，管理着以下组件：

| 组件 | 说明 |
|---|---|
| a. 共享阻塞队列 | 临时存储可执行 Job 的 **ID**。"可执行"表示当前时间已到达或超过该 Job 的执行时间 |
| b. Job 分发线程 | 不断从数据库扫描"可执行的 Job"；通过 `CommandService` 调用预设命令，因此**默认自动启用事务**（被事务拦截器封装）。若 Job 暂时没机会执行，分发线程会把该 Job 的 ID 放入共享阻塞队列，直到队列满；**队列满时线程被 JVM 自动锁定**，直到队列中 Job 被执行完成空出位置，或数据库中已扫描不到可执行 Job（会等待一段配置好的时间确认） |
| c. Job 执行线程池 | 传送和执行 Job 的线程池，线程数量可配置，该数量会影响共享阻塞队列的大小。每个执行线程从队列获取 1 个 Job 处理；队列会阻塞执行线程直到有 Job；一旦有 Job 立即被等待的线程处理。获取到 Job 后，执行线程利用 `CommandService` 执行一个专用命令，**在事务控制中完成该 Job**——因此 Job 在各个执行线程（而非主线程）中完整执行 |

> [!warning] 并发与顺序的取舍
> Job 在线程池中执行，因此 **Job 的执行顺序是未知的**；但**一个事务只会有一个 Job 被完成**。要注意 Job 具有**独占属性**，所有设定了独占属性的 Job 会被**按照触发顺序依次执行**完成。

> [!tip] 独占（exclusive）属性怎么选
> 需要保证同一流程实例的 Job 按序执行时，把 Job 设为独占（对应 jPDL 中 `continue="exclusive"`）；只要求吞吐、不关心顺序时可并发执行。

### 15.2 配置使用

1. 启用 `JobExecutor` 非常简单，只需在 `jbpm.cfg.xml` 中导入：

```xml
<import resource="jbpm.jobexecutor.cfg.xml"/>
```

2. 在 `jbpm.jobexecutor.cfg.xml` 中，可以通过 `job-executor` 配置节点调整异步工作执行器的属性：

```xml
<jbpm-configuration>
  <process-engine-context>
    <job-executor />
  </process-engine-context>
</jbpm-configuration>
```

在 `<job-executor>` 元素中可加入如下属性：

| 属性 | 含义 |
|---|---|
| `threads` | 定义 Job 执行线程池的容量（**默认为 3** 个） |
| `idle` | 定义 Job 分发线程在数据库中扫描可执行 Job 的间隔时间（**毫秒**，默认 **5000**） |
| `idle-max` | 每当扫描数据库出现一个异常时，`idle` 设定的间隔时间会**翻倍**，直到达到 `idle-max` 设定的时间为止 |
| `lock-millis` | 定义一个 Job 被 Job 分发线程读取之后经过多久会被执行线程锁定（毫秒）。用于预防多个 Job 执行线程访问同一个 Job 时（**集群**情况）出现死锁 |

> [!note] 考点：集群下为什么需要 lock-millis
> 多个节点的 JobExecutor 会同时扫描同一张 Job 表；`lock-millis` 给 Job 加"锁定窗口"，保证同一 Job 不会被两个节点同时执行，避免死锁与重复执行。

## 第16章 深入jBPM4电子邮件支持

1. jBPM4 利用 **Java Mail** 来实现电子邮件服务。JavaMail 可作为 JavaSE 平台的一个可选组件包，并且被**默认包含在 Java EE 平台**中。

> [!warning] 原文笔误：`JavaMmail`
> 第 1 条写作 `JavaMmail`（多一个 M）。原样保留。

### 16.1 电子邮件的产生

1. jBPM4 使用"**邮件生产者**"来生成电子邮件对象。所谓邮件生成者都需要实现 `org.jbpm.pvm.internal.email.spi.MailProducer` 接口。默认地，邮件生产者应该可以接受外部提供者的电子邮件收件人地址。
2. jBPM4 提供了默认的邮件生产者实现：**`MailProducerImpl`**。默认邮件生产者可以根据"**模板**"生成**文本或 HTML** 内容的邮件体和附件。模板有两种设置方式：
   - ① 在 jPDL 流程定义中的 `mail` 活动**内部定义**
   - ② 在 jBPM4 配置文件中的 `process-engine-context` 节点**配置**

   模板**可以含表达式、流程变量**。

3. 以下是在 `mail` 活动内部定义的邮件模板 jPDL 示例：

```xml
<!-- 指定邮件中表达式使用的脚本语言类型-->
<mail name="MailAct" language="juel">
    <!-- 以下开始电子邮件模板定义： -->
    <!-- 发件人列表(以英文半角逗号分隔)。发件人可以是直接电子邮件地址或具有电子邮件属性的jBPM4
        用户或用户组名称 -->
    <from addresses='alex@renren.com'/>
    <!-- 收件人列表(以英文半角逗号分隔)。收件人包括以下分类：to-普通收件人，cc-抄送收件人，bcc-密送
          收件人。收件人可以是直接电子邮件地址或具有电子邮件属性的的jBPM4用户或用户组名称 -->
    <to addresses="joe@qq.com, nick@msn.com"/>
    <cc users='dick'/>
    <bcc groups='fansgroup, innerparty'/>
    <!-- 电子邮件的主题。这里引用流程变量 -->
    <subject>Hello, Part ${part} </subject>
    <!-- 纯文本格式的电子邮件内容。在这里引用流程变量 -->
    <text>Daily ${date} reporting</text>
    <!-- 在html元素中定义一段XHTML文本，可作为HTML格式的电子邮件内容 -->
    <html>
        <table>
            <tr>
                <td>Daily</td>
                <td>${date}</td>
                ..
            </tr>
        </table>
    </html>
    <!-- 电子邮件中的附件。获取附件资源的方式可以是:url-web地址上的资源；resource-classpath中的资源；
    file-本地文本系统中的资源 -->
    <attachments>
        <attachment url='http://www.baidu.com/xx.html'/>
        <attachment resource='org/example/sample.jsp'/>
        <attachment file='${user.home}/.cfg'/>
    </attachments>
</mail>
```

注：电子邮件**每个自定义部分**都可以使用表达式脚本、引用流程变量。

| 元素 | 说明 |
|---|---|
| `<from addresses="..."/>` | 发件人列表（英文半角逗号分隔），可为邮件地址，也可为**具有电子邮件属性的 jBPM4 用户或用户组名称** |
| `<to addresses="..."/>` | 普通收件人 |
| `<cc users='dick'/>` | 抄送（此处用 `users` 引用 jBPM4 用户） |
| `<bcc groups='...'/>` | 密送（此处用 `groups` 引用 jBPM4 用户组） |
| `<subject>` / `<text>` / `<html>` | 主题 / 纯文本正文 / XHTML 正文 |
| `<attachments>` | 附件；获取方式 `url`（web 地址）、`resource`（classpath）、`file`（本地文件系统） |

4. 在 jBPM4 配置文件的 `process-engine-context` 节点可以配置"**全局电子邮件模板**"。上面流程定义中 `mail` 活动内的所有元素都可以原封不动转移到全局模板配置中：

```xml
<jbpm-configuration>
    <process-engine-context>
        <mail-template name="my-template">
            <from addresses='alex@renren.com'/>
            <to addresses="joe@qq.com, nick@msn.com"/>
            <cc users='dick'/>
            <bcc groups='fansgroup, innerparty'/>
            <subject>Hello, Part ${part} </subject>
            <text>Daily ${date} reporting</text>            
        </mail-template>
    </process-engine-context>
</jbpm-configuration>
```

- ① 每个全局电子邮件模板**必须有一个全应用程序内唯一的名称**；流程定义的 `mail` 活动即可在其 `template` 属性中通过引用模板名称来使用全局模板：

```xml
<process name="ProcessMail" xmlns="http://jbpm.org/4.3/jpdl">
    <mail name="MailAct" template="my-template"/>    
</process>
```

> [!note] 考点：局部模板 vs 全局模板
> 局部模板写在 `<mail>` 内部，随流程定义走；全局模板写在 `process-engine-context` 的 `<mail-template>` 里，可被多个流程定义通过 `template="名称"` 复用，改模板**不需要重新部署流程**。

### 16.2 电子邮件服务器

1. JavaMail **只提供邮件的构建服务，并不提供邮件服务器**，只需在配置文件中为 jBPM 指定邮件服务器即可。
2. 邮件服务器的配置需要在 jBPM4 配置文件的 `mail-server` 节点定义，在其中指定一个 **SMTP** 邮件服务器来发送电子邮件消息。
3. 所有标准 JavaMail 支持的属性都可以在 jBPM4 配置文件中使用。下面是一个最简单的邮件服务器配置，使用 `<session-properties>` 子节点指定 SMTP 属性：

```xml
<jbpm-configuration>
    <transaction-context>
        ..
        <mail-session>
            <mail-server>
                <session-properties>
                    <property name="mail.smtp.host" value="localhost" />
                    <property name="mail.smtp.port" value="2525" />
                    <!-- 默认的发件人电子邮件地址。即如果在电子邮件构建中没有指定From属性，则会
                        使用此参数的值作为发件人电子邮件地址 -->
                    <property name="mail.from" value="nore@jbpm4.com" />
                </session-properties>
            </mail-server>
        </mail-session>
    </transaction-context>
</jbpm-configuration>
```

4. 也可以在 properties 文件中配置电子邮件服务器，例如 `jbpm.mail.properties`：

```properties
mail.smtp.host  localhost
mail.smtp.port  2525
mail.from         nore@jbpm4.com
```

然后在 jBPM4 配置文件中引用此 properties 文件：

```xml
<jbpm-configuration>
    <transaction-context>
        ..
        <mail-session>
            <mail-server>
                <session-properties resource="jbpm.mail.properties" />
            </mail-server>
        </mail-session>
    </transaction-context>
</jbpm-configuration>
```

5. jBPM4 **支持多 SMTP 服务器**配置：需要在配置文件中定义多个 `mail-server` 节点，同时使用 `address-filter`（地址过滤器）节点定义每个 `mail-server` 的处理域。`address-filter` 使用**正则表达式**过滤收件人电子邮件地址，使不同类型的收件人地址被不同的 mail-server 发送：

```xml
<jbpm-configuration>
    <transaction-context>
        ..
        <mail-session>
            <mail-server>
                <!-- 此电子邮件服务器将处理后缀为"@jbpm4.com"的收件人地址 -->
                <address-filter>
                    <include>.+@jbpm4.com</include>
                </address-filter>
                <session-properties>
                    <property name="mail.smtp.host" value="localhost" />
                    <property name="mail.smtp.port" value="2525" />
                    <property name="mail.from" value="nore@jbpm4.com" />
                </session-properties>                
            </mail-server>
            <mail-server>
                <!-- 此电子邮件服务器将处理后缀非"@jbpm4.com"的收件人地址 -->
                <address-filter>
                    <exclude>.+@jbpm4.com</exclude>
                </address-filter>
                <session-properties>
                    <property name="mail.smtp.host" value="localhost" />
                    <property name="mail.smtp.port" value="2525" />
                    <property name="mail.from" value="nore@jbpm4.com" />
                </session-properties>                
            </mail-server>            
        </mail-session>
    </transaction-context>
</jbpm-configuration>
```

- ① `address-filter` 按以下规则处理电子邮件分发（**优先级由高至低**）：
  - a. 属于 **include 且非 exclude** 的电子邮件地址
  - b. 属于**非 include 和非 exclude** 的电子邮件地址
  - c. 属于**非 exclude** 的电子邮件地址

> [!question] 自测：两条规则的优先级怎么理解？
> 最具体的匹配（include 命中且未被 exclude）优先；其次是"两边都没命中"的默认服务器；最后是"只被 exclude 排除之外"的兜底服务器。

### 16.3 电子邮件扩展

1. jBPM4 使用"邮件生产者"生成电子邮件对象。若默认实现 `MailProducerImpl` 不能满足需求，可以**自定义邮件生产者**生成特定的邮件。
2. `MailProducer` 接口：

```java
public interface MailProducer {
    Collection<Message> produce(Execution execution);
}
```

`produce` 方法被注入流程实例的执行对象 `execution`，`execution` 能获取足够多的流程实例数据，从而结合业务需求生成标准的 Java 电子邮件消息：`javax.mail.Message` 对象。这些 `Message` 对象将会被配置好的 `mail-session` 发送出去。

3. 一个常见的扩展需求：**自定义电子邮件附件**。下面这个例子扩展默认的 jBPM4 电子邮件生产者，用来向每条分发的电子邮件添加自定义附件：

```java
public class CustomMailProducer extends MailProducerImpl {
	// 覆盖默认的添加附件方法
	@Override
	protected void addAttachments(Execution execution, Multipart multipart) {
		// 这里简单的自定义一个附件
		try {
			javax.activation.DataHandler.DataHandler[] attachmentDatas = new DataHandler[] {new DataHandler(new URL("http://jbpm4.com/jbpm.gif"))};
			// 执行默认的逻辑
			super.addAttachments(execution, multipart);
			for (DataHandler attachmentData : attachmentDatas) {
				// 创建一个附件的容器
				javax.mail.BodyPart.BodyPart attachmentPart = new javax.mail.internet.MimeBodyPart();
				// 在容器中设置附件
				attachmentPart.setDataHandler(attachmentData);
				// 将附件加入当前邮件对象
				multipart.addBodyPart(attachmentPart);
			}
		} catch (MalformedURLException e) {
			e.printStackTrace();
		} catch (MessagingException e) {
			e.printStackTrace();
		}
		
	}
}
```

> [!warning] 示例中的类型写法不合常规（原文如此）
> `javax.activation.DataHandler.DataHandler[]`、`javax.mail.BodyPart.BodyPart` 这种"类.类"的写法并非合法 Java 类型引用（正确应为 `javax.activation.DataHandler[]`、`javax.mail.BodyPart`）。原样保留，未改写为"可编译版本"。

## 第17章 系统日志

### 17.1 配置日志

1. jBPM4 的系统日志由 **PVM** 管理。PVM 支持两套不同的日志工具：
   - ① **Java Logging API**：jBPM4 **默认**，由 `java.util.logging` 工具包提供
   - ② **log4j**
2. jBPM4 提供了一个统一的日志工具 `org.jbpm.internal.log.Log` 类，可以使用如下代码获取系统日志对象：

```java
private static Log log = Log.getLog(YourClass.class.getName());
```

jBPM4 的系统日志分为 **5 个输出级别**，根据严重程度由低至高依次为：

| 级别 | 用途 |
|---|---|
| ① `TRACE` | 一般用于程序输出的跟踪 |
| ② `DEBUG` | 一般用于程序调试 |
| ③ `INFO` | 一般用于程序运行关键信息打印 |
| ④ `WARN` | 一般用于在系统发生不致命异常时，给予警告 |
| ⑤ `ERROR` | 当系统发生致命异常时，记录异常信息 |

可以选择上述 5 个输出级别之一记录系统日志：

```java
// 非ERROR日志输出级别，都提供了isXxxEnabled预判方法。先行预判是否允许此级别的日志，是最佳实践
if (log.isDebugEnabled()) {
    log.debug("...");
}
```

3. PVM 根据如下规则选择日志工具：
   - ① 如果 Context ClassLoader 在 **classpath 根下发现 `logging.properties` 文件**，则 PVM 使用 Java Logging API 记录系统日志（`logging.properties` 是 Java Logging API 的默认配置文件）。
   - ② 如果 Context ClassLoader 在 classpath 中**发现了 log4j 的类库**，则 PVM 使用 log4j。对 log4j 类库的检测**依据 `org.apache.log4j.LogManager` 类是否存在**来判定。
   - ③ 如果上述都没发现，PVM 使用 Java Logging API。

> [!tip] 最佳实践：先 `isXxxEnabled()` 再打印
> 避免字符串拼接在无谓的情况下执行，尤其是 DEBUG/TRACE 级别的日志。

### 17.2 日志输出级别

1. PVM 使用 **Java 类名**作为日志的归属类型。
2. 如果需要了解 PVM 运行时的底层行为，请打开 **DEBUG** 级别（对应 Java Logging 配置的 **FINE** 级别）；如果打开 **Trace** 级别（对应 **FINEST**），那么日志会很多。

以下是 `logging.properties` 文件中日志输出级别定义的片段：

```properties
org.jbpm.level = FINE
# 对日志输出级别作用域的定义以"类全名片段+level"的格式标识。
# 以下是设置PVM日志输出范围为FINE级别的片段
org.jbpm.pvm.internal.tx.level=FINE
org.jbpm.pvm.internal.wire.level=FINE
```

### 17.3 Java Logging API日志

1. PVM 的默认日志工具是 Java Logging API。在 Java Logging API 的输出级别配置中，与 PVM 内置的 5 个输出级别存在如下映射关系（左侧为 PVM 内置级别，右侧为 Java Logging API 级别）：

| PVM 级别 | Java Logging API 级别 |
|---|---|
| TRACE | FINEST |
| DEBUG | FINE |
| INFO | INFO |
| WARN | WARING |
| ERROR | SEVERE |

Java Logging API 还有 `CONFIG` 和 `FINER` 两个级别的定义，但 **PVM 中没有使用**。

> [!warning] `WARING` 拼写
> 原文把 Java Logging 的 `WARNING` 写作 `WARING`。原样保留。

2. Java Logging API 提供众多类型的 **Handler**（对应 Log4j 里的 Appender）来处理不同的日志目的地，例如：
   - `java.util.logging.ConsoleHandler`：将日志打印到控制台
   - `java.util.logging.FileHandler`：将日志打印到文件系统

3. 以下是一个 `logging.properties` 配置文件中 Handler 部分的片段，同时配置并使用了 ConsoleHandler 和 FileHandler，将日志输出到控制台和文件系统：

```properties
# 指定要用到的Handler
handlers = java.util.logging.ConsoleHandler, java.util.logging.FileHandler
# 将Apache Common-Logging的日志也定向过来
redirect.commons.logging = enabled
# 以下是对控制台日志的全局定义
java.util.logging.ConsoleHandler.level = FINEST
# 使用PVM的日志格式化器
java.util.logging.ConsoleHandler.formatter = org.jbpm.internal.log.LogFormatter
# 以下是对文件系统日志的全局定义
java.util.logging.FileHandler.level = FINEST
# 使用Java Logging API提供的日志格式化器
java.util.logging.FileHandler.formatter = java.util.logging.SimpleFormatter
# 设置日志文件的存储路径
java.util.logging.FileHandler.pattern = /JBPM4.log
# 如果日志已经存在，则以追加方式写入
java.util.logging.FileHandler.append = true
# 设置每个日志文件的最大容量，单位:字节(byte)。
# 如果日志文件满了，则将此日志文件加上整数编号(从0开始)的扩展名归档，然后产生一个新的
日志文件
# 如果此参数为0，则表示日志文件的容量无限。这也是默认的日志文件容量策略
java.util.logging.FileHandler.limit = 5000
# 设置日志文件的最大数量(如果数量到了，则覆盖循环)。默认值为1
java.util.logging.FileHandler.count = 10
```

### 17.4 利用持久化层日志进行调试

1. **技巧一**：打开包 `org.hibernate.sql` 的跟踪日志，可以显示所有执行的 SQL 语句；打开包 `org.hibernate.type` 的跟踪日志，可以显示 SQL 查询中设置的参数值。配置如下：

```properties
org.hibernate.SQL.level=FINEST
org.hibernate.type.level=FINEST
```

> [!info] 原文表述与配置略有出入
> 正文说"打开包 `org.hibernate.sql`"，配置片段写的是 `org.hibernate.SQL`（Hibernate 中该 logger 实际名为 `org.hibernate.SQL`）。两者原样保留。

2. **技巧二**：关闭 Hibernate 的批处理机制，这样 SQL 语句会**立即得到执行**，方便同步跟踪代码；如果有异常也会在第一时间抛出，方便定位异常。需要在 Hibernate 配置文件（一般为 `*hibernate.cfg.xml`）里做如下设置：

```xml
<property name="hibernate.jdbc.batch_size">0</property>
```

3. **技巧三**：在 Hibernate 配置文件中设置允许输出执行的 SQL 语句细节到控制台：

```properties
hibernate.show_sql = true
hibernate.format_sql = true
hibernate.use_sql_comments = true
```

> [!note] 考点：三个调试技巧分别解决什么
> ① 看 SQL 与绑定参数（SQL/type 包 FINEST）；② 关批处量让 SQL 立即执行（`batch_size=0`），异常即时暴露；③ `show/format/use_sql_comments` 打印格式化后的 SQL 与注释，便于阅读。

## 第18章 jBPM4与Spring的集成

1. jBPM4 支持**嵌入到各种框架环境**中使用。

### 18.1 集成的目标

1. Spring 框架集成 jBPM4，只要达成两个目标，就是基本成功：
   - ① **持久化集成**：默认地，jBPM4 为**每个客户端操作开启一个事务**，在此事务中调用 API。而在通常的 Spring 应用中，访问一般来自 Web 的 **HTTP 请求**，然后在此 Http 请求线程中通过调用 Spring Bean 的方法**进入事务边界**。这与标准 jBPM4 事务处理方式不同，因此 jBPM4 提供相应工具，把**自身的持久化事务管理权交给 Spring 框架**。
   - ② **服务集成**：默认地，jBPM4 的客户端通过**硬编码**获取各种工作流服务接口。现在需要把这些 jBPM4 服务接口**集成到 Spring 的 IoC 架构**中，作为 Spring Bean，经由依赖注入供客户端应用调用。

> [!note] 考点：两个集成目标 = 事务 + Bean
> 事务交给 Spring（`jbpm.tx.spring.cfg.xml`）；服务变成 Spring Bean（`SpringHelper` + `factory-method`）。

### 18.2 为集成配置jBPM4

1. 首先，需要把 jBPM4 默认的 Hibernate 事务管理替换为 Spring 事务管理配置，即在 jBPM4 主配置文件 `jbpm.cfg.xml` 中将

```xml
<import resource="jbpm.tx.hibernate.cfg.xml" />
```

替换为

```xml
<import resource="jbpm.tx.spring.cfg.xml" />
```

2. `jbpm.tx.spring.cfg.xml`：

```xml
<!-- 支持Spring框架标识 -->
<jbpm-configuration spring="enabled">
  <process-engine-context>
    <command-service name="txRequiredCommandService">
      <skip-interceptor />
      <retry-interceptor />
      <environment-interceptor />
      <!-- 将默认的<standard-transaction-interceptor />替换为spring-transaction-interceptor
            (Spring事务拦截器)-->
      <spring-transaction-interceptor />
    </command-service>

    <command-service name="newTxRequiredCommandService">
      <retry-interceptor />
      <environment-interceptor policy="requiresNew" />
      <!-- 将默认的<standard-transaction-interceptor />替换为spring-transaction-interceptor
            (Spring事务拦截器)-->
      <spring-transaction-interceptor policy="requiresNew"/>
    </command-service>

   <!-- 如果希望事务只由Spring管理，将transaction节点从transaction-context中删除，
        这会强制工作流引擎从Spring中搜索当前持久化会话-->
  <transaction-context>
    <transaction type="spring"/>    
    <hibernate-session current="true"/>
  </transaction-context>
  </process-engine-context>
</jbpm-configuration>
```

| 关键节点 | 作用 |
|---|---|
| `<jbpm-configuration spring="enabled">` | 声明启用 Spring 支持 |
| `<spring-transaction-interceptor />` | 替换默认的 `<standard-transaction-interceptor />`，把命令执行纳入 Spring 事务 |
| `policy="requiresNew"` | newTx 命令服务使用 **requiresNew** 传播行为（始终新起事务） |
| `<transaction type="spring"/>` | 事务类型为 Spring；**删除该节点**会强制引擎从 Spring 中搜索当前持久化会话 |
| `<hibernate-session current="true"/>` | 使用当前会话 |

3. 根据上面 `jbpm.tx.spring.cfg.xml` 的配置，工作流引擎使用**默认 Spring 配置文件 `applicationContext.xml`** 中的事务管理器。若需要为 jBPM4 指定其他 Spring 配置文件，请在 `jbpm.cfg.xml` 中做如下配置：

```xml
<jbpm-configuration>
...
  <process-engine-context>
    <string name="spring.cfg" value="applicationContext.xml" />
  </process-engine-context>
...  
</jbpm-configuration>  
```

4. 工作流引擎使用 **`spring.cfg` 这个上下文常量**定位 Spring 配置文件。`jbpm.tx.spring.cfg.xml` 中的 `spring-transaction-interceptor` 节点默认会使用 Spring 配置文件中名为 **`transactionManager`** 的事务管理器；但如果 Spring 配置文件中有多个事务管理器，需要通过如下配置指明到底使用哪个：

```xml
<spring-transaction-interceptor transaction-manager="transactionManager2" policy="requiresNew"/>
```

### 18.3 为集成配置Spring

1. 上面的配置已经把 jBPM4 的事务管理权交给 Spring。下面配置将 jBPM4 的**服务**配置在 Spring 框架中，使客户端能够通过 Spring 的 getBean 机制调用 jBPM4 服务。`applicationContext.xml`（放在调用 jBPM4 的客户端的包下）：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"  
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
  xmlns:context="http://www.springframework.org/schema/context" 
  xmlns:aop="http://www.springframework.org/schema/aop" 
  xmlns:tx="http://www.springframework.org/schema/tx" 
  xsi:schemaLocation="http://www.springframework.org/schema/beans  
	   http://www.springframework.org/schema/beans/spring-beans-3.0.xsd
	   http://www.springframework.org/schema/context
	   http://www.springframework.org/schema/context/spring-context-3.0.xsd
       http://www.springframework.org/schema/tx
	   http://www.springframework.org/schema/tx/spring-tx-3.0.xsd   
	   http://www.springframework.org/schema/aop
	   http://www.springframework.org/schema/aop/spring-aop-3.0.xsd">	
       <!-- Hibernate会话工厂，jBPM4持久化必备 -->
    <bean id="sessionFactory" class="org.springframework.orm.hibernate3.LocalSessionFactoryBean">
        <property name="configLocation">
            <!-- jbpm.hibernate.cfg.xml是Hibernate配置文件，jBPM4中必有 -->
            <value>classpath:jbpm.hibernate.cfg.xml</value>
        </property>    
    </bean>      
    <!-- 将jBPM配置导入Spring控制 -->
    <bean id="jbpmSpringHelper" class="org.jbpm.pvm.internal.processengine.SpringHelper">
        <!-- 指定jBPM主配置文件。如果jbpm.cfg.xml存在classpath根下(默认值)，jbpmCfg属性的配置是可以删除的 -->
        <property name="jbpmCfg">
            <value>jbpm.cfg.xml</value>
        </property>
    </bean>
    <!-- 通过工厂方法，将工作流引擎对象配置为一个Spring Bean，方便Spring环境下使用 -->
   <bean id="processEngine" factory-bean="jbpmSpringHelper" factory-method="createProcessEngine" />
   <!-- 使用processEngine Bean的工厂方法创建RepositoryService Bean，流程资源库服务的Spring Bean -->
   <bean id="repositoryService" factory-bean="processEngine" factory-method="getRepositoryService" />
   <!-- 使用processEngine Bean的工厂方法创建ExecutionService Bean，流程执行服务的Spring Bean -->
   <bean id="executionService" factory-bean="processEngine" factory-method="getExecutionService" />
   <!-- Spring的事务管理器 -->
   <bean id="transactionManager" class="org.springframework.orm.hibernate3.HibernateTransactionManager">
        <property name="sessionFactory">
            <ref bean="sessionFactory" />
        </property>
   </bean>
</beans> 
```

> [!tip] 装配链路一句话
> `jbpm.hibernate.cfg.xml` → `sessionFactory` → `transactionManager`；`SpringHelper(jbpmCfg=jbpm.cfg.xml)` → `processEngine` → `repositoryService` / `executionService`（均用 `factory-bean` + `factory-method`）。

### 18.4 使用

1. 在 `java` 活动的定义中通过**表达式引用 Spring Bean 实例**：

```xml
<process name="SpringInteg" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="108,176,48,48">
      <transition to="echo"/>      
   </start>
   
   <java name="echo" g="288,193,92,52" 
        expr="#{helloService}"
        method="greet">
       <transition name="to end" to="end"/>
   </java>
   
   <end g="771,232,48,48" name="end"/>
</process>
```

2. 测试代码：

```java
public class SpringIntegration extends AbstractTransactionalSpringJbpmTestCase {
	public void test() throws Exception {
		super.setUp();
		String deploymentId = repositoryService.createDeployment().addResourceFromClasspath("processSpring.jpdl.xml").deploy();
		ProcessInstance processInstance = executionService.startProcessInstanceByKey("SpringIntegration");
		String pid = processInstance.getId();		
		String exeId = processInstance.getExecution("echo").getId();		
		repositoryService.deleteDeploymentCascade(deploymentId);
		super.tearDown();
	}
}
```

> [!warning] 示例前后不一致（原样保留）
> 1. jPDL 中 `process name="SpringInteg"`，而测试 `startProcessInstanceByKey("SpringIntegration")`——两者不一致。
> 2. jPDL 中 java 活动引用 `#{helloService}`，但 `applicationContext.xml` 片段中**并未定义 `helloService` Bean**，原文缺失该 Bean 的配置。
> 3. 部署的是 `processSpring.jpdl.xml`，与上面的 jPDL 文件名未对应。

## 第20章 中国特色的jBPM实现

> [!abstract] 第20章主线
> jBPM 是按**西方流程管理思想**设计的框架，关注的是"如何辅助开发者更容易地让流程运行完成"，**而不是"记录流程运行的历史和轨迹"**。因此 jBPM 从设计上就没有考虑"**回退 / 取回 / 会签 / 委派**"这些中国特色需求。本章逐一给出这些需求的**扩展实现方案**：退回、取回、会签、委派、自由流。

1. 国内的工作流管理系统主要应用在以下业务领域：
   - ① **电子政务**：最常见的场景是各种各样的行政审批流程
   - ② **企业协同办公**：例如电信、电力等企业的工单
   - ③ 企业的**采购合同、销售合同**等常用业务流程的审批和管理
2. jBPM 作为一款基于西方流程管理思想设计的工作流框架，更多关注的是"如何辅助开发者更容易地让流程运行完成"，而不是"记录流程运行的历史和轨迹"。因此 jBPM 项目**从设计上就没有考虑"回退"、"取回"、"会签"、"委派"等业务**。

> [!note] 考点：为什么 jBPM 原生不支持这些？
> 西方 BPM 强调流程**向前推进 + 事后审计**；中国特色 OA 强调**过程可逆、可干预**。因此这些能力必须靠 **动态创建转移 + 自定义命令 + 直接删除历史记录** 来扩展实现——这也是本章所有方案共同的技术底色。

### 20.1 退回(Rollback)

1. 退回是针对当前用户"**代办任务（task）**"的操作，即当前用户主动退回代办任务到**上一步骤**。
2. 目的：当用户接收任务后，发现**不应由自己办理**此任务，或**上一步任务的办理有严重业务错误**，那么就需要将此任务退回给上一步任务的办理者重新办理。
3. **解决思路**：
   - ① 识别出"**具有退回能力**"的任务活动
   - ② 在流程定义中为具有退回能力的任务活动设置**专门处理退回逻辑的监听器**
   - ③ "退回监听器"接收一个参数，用于指定**退回的目的地活动 ID**——因为退回目的地和发起点可能间隔多个活动，该参数可以使用**流程变量**，在流程运行时动态算出
   - ④ 退回监听器**动态创建一条转移路径**，指向退回目的地
   - ⑤ 编写"退回任务"的**服务 API**，供客户端调用
   - ⑥ 如果退回操作引起了业务"损失"，还需要在退回服务 API 的实现中考虑"**补偿**"。如果退回操作需要清除"历史痕迹"，还需要在退回服务 API 的实现中**删除相关的历史活动记录**
4. 对于 jPDL：`start ------> outlay apply(task，需要被退回的) -------> leader audit(task,有退回能力的) -----> end`

```xml
<?xml version="1.0" encoding="UTF-8"?>

<process name="Rollback" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="39,182,48,48">
      <transition to="outlay apply"/>
   </start>
   <!-- 费用申请活动，作为退回目的地 -->
   <task name="outlay apply" assignee="Jack" g="262,211,173,62">
      <transition to="leader audit"/>
   </task>
   <!-- 领导审批活动，定位为"具有退回到 outlay apply活动的能力" -->
   <task name="leader audit" assignee="Alex" g="628,214,167,60">
      <on event="start">
        <event-listener class="com.sjw.demo.RollbackListener">
            <field name="m_rollbackTo">
                <string value="outlay apply" />
            </field>
        </event-listener>
      </on>
      <transition to="end1"/>
   </task>
   <end name="end1" g="1030,256,48,48"/>
</process>
```

> [!warning] 原文编号重复
> 20.1 中出现了两个"2、"（一个是"这么做的目的"，一个是"退回监听器"），编号重复。原样保留。

退回监听器：

```java
public class RollbackListener implements EventListener {
	private String m_rollbackTo; // 退回目的地，通过流程定义注入
	private static ProcessEngine processEngine = Configuration.getProcessEngine();

	// 增加一条用于退回的路径
	@Override
	public void notify(EventListenerExecution execution) throws Exception {
		ProcessInstance processInstance = execution.getProcessInstance();		
		String processDefinitionId = processInstance.getProcessDefinitionId();
		// 获取流程定义对象ProcessDefinition
		ProcessDefinitionImpl processDefinition = (ProcessDefinitionImpl) processEngine.getRepositoryService().createProcessDefinitionQuery()
				.processDefinitionId(processDefinitionId).uniqueResult();
		// 获取退回目的地的活动定义对象
		ActivityImpl toActivityImpl = processDefinition.findActivity(m_rollbackTo);
		if (toActivityImpl == null) {
			throw new Exception("error");
		}
		// 获取当前活动定义对象
		ActivityImpl fromActivityImpl = ((ExecutionImpl)execution).getActivity();
		// 在这里建立建立退回的转移路径
		TransitionImpl transition = fromActivityImpl.createOutgoingTransition();
		transition.setName(fromActivityImpl.getName()+" to "+this.m_rollbackTo);
		transition.setDestination(toActivityImpl);
	}
}
```

客户端调用服务：

```java
public class TaskRollbackService {	
	private static final ProcessEngine processEngine = Configuration.getProcessEngine();
	private static final TaskService taskService = processEngine.getTaskService();
	
	// 处理客户端要求退回任务的请求
	public void completeTaskRollback(String taskId, String rollbackToActName) {
		Task task = taskService.getTask(taskId);
		// 调用TaskService的completeTask方法完成任务
		taskService.completeTask(task.getId(), task.getActivityName()+" to "+rollbackToActName);
		
	}
}
```

测试：

```java
// 发起流程
ProcessInstance processInstance = executionService.startProcessInstanceByKey("Rollback");
final String pid = processInstance.getId();
// 正常办理第一条任务
final Task taskOutlayApply = taskService.findPersonalTasks("Jack").get(0);
taskService.completeTask(taskOutlayApply.getId());
// 断言到达第二个任务
processInstance = executionService.findProcessInstanceById(pid);
assertTrue(processInstance.isActive("leader audit"));
// "领导审批"未通过，调用退回任务服务API
Task taskLeaderAudit = taskService.findPersonalTasks("Alex").get(0);
TaskRollbackService taskRollbackService = new TaskRollbackService();
taskRollbackService.completeTaskRollback(taskLeaderAudit.getId(), "outlay apply");
// 断言已经退回
processInstance = executionService.findProcessInstanceById(pid);
assertTrue(processInstance.isActive("outlay apply"));			
```

5. 当需要加入"清除历史痕迹"和"业务补偿"逻辑时，可以使用 jBPM4 提供的**命令模型**去实现 `completeTaskRollback` 的逻辑，将会受到事务的控制。例如：

```java
Congifuration.getProcessEngine().execute(new Command<Void>(final String taskId, final String rollbackToActName){
    public void execute(Enviroment environment) throws Exception {
        HistoryService historyService = environment.get(HistoryService.class);
        ...
    }
});
```

> [!warning] 该命令示例无法编译（原文如此）
> `Congifuration`（应为 `Configuration`）；`new Command<Void>(参数)` 这不是合法的匿名类写法（构造参数应通过外部 final 变量或自定义类构造器传入）；`execute` 返回 `void` 而非 `Void`。原样保留，仅作示意。

> [!tip] 退回方案的关键技巧
> **在 `<on event="start">` 里动态 `createOutgoingTransition()` 造一条"回程路"**，然后完成当前任务时以该转移名作为 outcome 走回去。转移名约定为 `当前活动 + " to " + 目的地活动`。

### 20.2 取回(Withdraw)

1. 取回又名"**撤销**"，是针对当前用户**已办任务**的操作，即将已办的历史任务**重新置回代办状态**。
2. 目的：假设有如下串行的简单流程

```
活动1 ---> 任务活动2(王二) -----> 任务活动3(李三、张三) ----> 活动4
```

   - ① 任务活动 2 的办理人**王二**提交任务后，流程到达任务活动 3，这时任务办理人**李三**就会收到一个待办任务；但在李三办理之前，王二突然从历史任务发现**自己填写的表单有误**。这时王二需要将李三的待办任务**撤销**，取回自己已成为历史的任务重新办理，再交给李三。
   - ② 如果任务活动 3 有两个候选人——李三和张三，那么王二在办理任务时需根据业务需求选择下一步提交给谁。但由于王二**判断失误**，把本应提交给张三的提交给了李三，那么在李三重新办理之前，王二需要将提交给李三的任务**撤销**，取回后重新提交给张三办理。

3. 如果下一步办理者**已经办理完成**了任务，或流程已经流转了若干步骤（甚至还可能走了分支），那么此时执行取回操作的**业务损失就比较大，是否值得，需要权衡**。
4. 假设**只能取回到上一步活动**，实现这种"取回"的思路：
   - ① 为取回的目的地设计一个"**取回监听器**"，使此活动具有从下一步活动转移回来的路径，即赋予此活动的任务**具有被取回的能力**
   - ② 遵循 jBPM4 的**命令设计模式**，基于用户历史任务设计一个"**取回命令**"，在这个命令中：结束当前活动的所有任务并**清除当前活动的历史痕迹**，然后转移到取回目的地活动——**这里必须使用 jBPM4 命令设计模式**，因为这涉及**两步数据库写操作，需要受到事务控制**
   - ③ 如果取回操作引发了重要业务的"损失"，则需要在取回命令中"**补偿**"之。当然，如果业务损失太严重（例如下一步任务已经开始办理），则可以在取回命令中"**拒绝**"
5. jPDL：`start ------> outlay apply(task) -------> leader audit(task) -----> end`

```xml
<?xml version="1.0" encoding="UTF-8"?>

<process name="Withdraw" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="39,182,48,48">
      <transition to="outlay apply"/>
   </start>
   <task name="outlay apply" assignee="Jack" g="262,211,173,62">
     <!-- 在取回的目活动的流出转移中设置"取回监听器"，使得此活动的历史任务具有被取回的能力 -->
      <transition to="leader audit">
        <event-listener class="com.sjw.demo.WithdrawListener" />        
      </transition>
   </task>
   <!-- 当流程运行到此活动时，任务可以被取回 -->
   <task name="leader audit" assignee="Alex" g="628,214,167,60">
      <transition to="end1"/>
   </task>
   <end name="end1" g="1030,256,48,48"/>
</process>
```

> [!warning] 原文笔误
> 注释中"取回的目活动"应为"取回的目的地活动"。原样保留。

6. `WithdrawListener`：

```java
public class WithdrawListener implements EventListener {

	// 唯一目标是动态创建一条用于取回的路径
	@Override
	public void notify(EventListenerExecution execution) throws Exception {
		TransitionImpl transition = ((ExecutionImpl)execution).getTransition();
		// 获得取回发生点活动定义的对象
		ActivityImpl withdrawFrom = transition.getDestination();
		// 获得取回目的地活动定义的对象
		ActivityImpl withdrawBackto = transition.getSource();
		// 这里做一个简单的取回合理性判断，现实使用应该加入更多逻辑
		if (withdrawFrom == null || withdrawBackto == null) {
			throw new Exception();
		}
		// 为取回动态创建一条转移路径
		TransitionImpl newTran = withdrawFrom.createOutgoingTransition();
		newTran.setName(withdrawFrom.getName()+" to "+withdrawBackto.getName());
		newTran.setDestination(withdrawBackto);
	}
}
```

7. 取回命令：

```java
public class WithdrawCommand implements Command<Void> {
	private static Log logger = Log.getLog(WithdrawCommand.class.getName());
	// 流程实例Id和取回目的地名称，通过构造函数传入
	private String pid;
	private String withdrawToActName;

	// 有客户端的历史任务列表提供
	public WithdrawCommand(String pid, String withdrawToActName) {
		this.pid = pid;
		this.withdrawToActName = withdrawToActName;
	}

	@Override
	public Void execute(Environment environment) throws Exception {
		ExecutionService executionService = environment.get(ExecutionService.class);
		TaskService taskService = environment.get(TaskService.class);
		HistoryService historyService = environment.get(HistoryService.class);
		// 由于jBPM4没有清除历史数据的服务API，所以需要通过获取Hibernate Session对象直接操作持久层
		Session session = environment.get(Session.class);
		// 获取当前活动名称集合
		Execution exec = executionService.findExecutionById(pid);
		Set<String> actNames = exec.findActiveActivityNames();
		// 这里做取回合法性判断：如果当前活动不唯一则不允许取回。在实际业务中，应该加入更多的判断逻辑
		if (actNames == null || actNames.size() == 0) {
			throw new Exception("没有可取回的活动");
		}
		if (actNames.size() > 1) {
			throw new Exception("存在多个可以取回的活动");
		}
		String actName = actNames.iterator().next();
		String withdrawPath = actName + " to " + withdrawToActName;
		// 获取当前活动的任务
		List<Task> tasks = taskService.createTaskQuery().processInstanceId(pid).activityName(actName).list();
		for (Task task : tasks) {
			// 结束任务(即取回任务)。如果completeTask执行失败，很可能是因为withdrawPath不存在，这说明当前
			// 活动已非取回目的地活动的下一步了...实际应用中可以据此规则做进一步的异常处理
			taskService.completeTask(task.getId(), withdrawPath);
		}
		// 这里清除当前活动的历史痕迹，即删除当前活动实例以及其历史任务
		HistoryActivityInstanceImpl hActInst = (HistoryActivityInstanceImpl) historyService.createHistoryActivityInstanceQuery()
				.activityName(actName).executionId(pid).uniqueResult();
		session.delete(hActInst);
		return null;
	}
}
```

8. 测试：

```java
ProcessInstance processInstance = executionService.startProcessInstanceByKey("Withdraw");
String pid = processInstance.getId();
// 首先正常完成第1任务，即完成费用申请活动
Task taskOutlayApply = taskService.findPersonalTasks("Jack").get(0);
taskService.completeTask(taskOutlayApply.getId());
// 断言流程实例已经执行到第2任务，即领导审批活动
processInstance = executionService.findProcessInstanceById(pid);
assertTrue(processInstance.isActive("leader audit"));
// 在这里模拟来自客户端历史任务列表中的操作：取回任务---这个操作应该是由用户Jack发起的
Configuration.getProcessEngine().execute(new WithdrawCommand(pid, "outlay apply"));
// 取回成功。验证历史痕迹已经消除
List<HistoryTask> hTasks = historyService.createHistoryTaskQuery().assignee("Alex").list();
// 断言任务的办理人Alex已无历史任务
assertEquals(0, hTasks.size());
List<HistoryActivityInstance> hActInsts = historyService.createHistoryActivityInstanceQuery().activityName("leader audit").list();
// 断言领导审批活动的历史不存在
assertEquals(0, hActInsts.size());
processInstance = executionService.findProcessInstanceById(pid);
// 断言任务已经取回，即费用申请活动重新(被激活)称为当前活动
assertTrue(processInstance.isActive("outlay apply"));
```

> [!note] 考点：退回 vs 取回
> | 维度 | 退回 Rollback | 取回 Withdraw |
> |---|---|---|
> | 操作对象 | 当前**待办**任务 | 当前用户**已办**的历史任务 |
> | 发起者 | 当前办理人 | 上一步办理人 |
> | 触发时机 | 到达下一步活动后、尚未办理前 | 下一步活动已激活但尚未办理 |
> | 实现方式 | 监听器建转移 + 服务 API | 监听器建转移 + **自定义 Command（需事务）** + 删除历史 |
> | 是否清历史 | 可选 | **必须**（否则历史里残留已撤销记录） |

### 20.3 会签

1. **会签**：流程中某个业务需要经过**多个人表决**，并且根据表决意见的汇总结果，匹配设定的规则，决定流程的走向。会签是审批流程中常见的需求。
2. 会签可分为**单步会签**（只使用一个活动处理会签业务）和**多步会签**（会签业务由多个活动组成）。
3. **单步会签**常见，主要解决方案是在会签活动的"**主任务**"基础上**动态创建若干子任务**来实现。在 jBPM4 架构上，具体实现思路：
   - ① 编写专门用于会签活动的**任务分配处理器**（实现 `AssignmentHandler`），在这个处理器中**从流程变量获取参加会签的用户 ID**，并为这些用户**动态创建"会签任务"对象**
   - ② 编写专门用于完成"会签任务"的**命令**，取代 `TaskService.completeTask` 方法。在这个命令中需要设置会签的业务逻辑，有 **4 种情况**：

| 规则 | 含义 |
|---|---|
| a. **一票否决制** | 参加会签的用户中任何一个人不同意，会签活动结束，进入"会签否决"转移；若所有会签用户都同意，则进入"会签通过"转移 |
| b. **一票通过制** | 与一票否决制完全相反 |
| c. **按比例否决制** | 等全部参加会签用户提交任务后，根据他们提交的意见，按比例（如"少数服从多数"）决定是否进入"会签否决"转移 |
| d. **意见收集制** | 仅仅收集全部参加会签用户的意见（一般通过任务表单），即全部会签用户提交任务后，会签活动结束 |

4. **多步会签**较复杂，建议使用"**动态创建子流程**"的方法实现。对于更复杂的业务场景，例如第三方业务系统（财务系统等）接入会签，则可以考虑使用 **`jms` 活动发送消息并监听第三方业务系统应答**的方式，异步地实现会签需求。
5. jPDL：

```
                    start
                        |
                        |
            JointlySign(Task)
<__________|
|                       |
|                       |
carryout          |
|                       |
|---------------->end
```

```xml
<?xml version="1.0" encoding="UTF-8"?>

<process name="JointlySign" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="284,57,48,48">
      <transition name="to JointlySign" to="JointlySign" g="-104,-25"/>
   </start>

   <task name="JointlySign" g="336,171,208,63">
      <!-- JointlySignAssignments是会签活动的任务分配处理器，这个处理器根据
        participants成员域的定义的"会签参与者"动态创建出相应的子任务 -->
      <assignment-handler class="com.sjw.demo.JointlySignAssignment">
      <!-- 在这里定义参与会签的3个用户。当然，您可以赋予participants一个流程变量
         的值，这样就可以动态决定参与会签的人了，例如可以通过会签的上一步任务表单
         选定会签的用户 -->
        <field name="participants">
            <list>
                <string value="Alex" />
                <string value="Jack" />
                <string value="Vance" />
            </list>
        </field>        
      </assignment-handler>
      <!-- 会签通过，则流向下面这个转移。此规则由客户端指定，当然也可以考虑在配置"约定" -->
      <transition name="to carryOut" to="carryOut" g="-88,-25"/>
      <!-- 会签否决，则流向下面这个转移。此规则由客户端指定，当然也可以考虑在配置"约定" -->
      <transition name="to end1" to="end1" g="-62,-25"/>
   </task>
   <!-- 执行会签决议 -->
   <state name="carryOut" g="74,263,92,52">
      <transition name="to end1" to="end1" g="-62,-25"/>
   </state>
   <!-- 流程结束 -->
   <end name="end1" g="310,387,48,48"/>
</process>    
```

`AssignmentHandler`：

```java
public class JointSignAssignment implements AssignmentHandler {
	private final static ProcessEngine processEngine = Configuration.getProcessEngine();
	private final static TaskService taskService = processEngine.getTaskService();
	private List<String> participants;

	@Override
	public void assign(Assignable assignable, OpenExecution execution) throws Exception {
		String pid = execution.getProcessInstance().getId();
		// 获取会签活动的"主"任务对象，因为我们需要基于此任务为所有会签参与者创建子任务
		Task task = taskService.createTaskQuery().processInstanceId(pid)
				.activityName(execution.getName()).uniqueResult();
		// 创建会签子任务
		createSubTasks(task);
	}
	
	private void createSubTasks(Task task) {
		if (participants != null) {
			for (String participant : participants) {
				/* 基于主任务为该会签参与者创建子任务
					Task subTask = taskService.newTask(task.getId());
					设置该会签参与者为子任务的分配者
					subTask.setAssignee(participant);
					taskService.addTaskParticipatingUser(task.getId(), participant, Participation.CLIENT);
					1、这样做是不行的，因为taskService.newTask方法会立即持久化子任务以及历史，而此时主任
                    务的事务还未提交，因此保存subTask时会出现主任务历史无法关联的异常
					2、如果使用Task subTask = taskService.newTask();脱离主任务创建子任务，虽然不会在持久化
					时出错，但是和主任务无关联，造成会签子任务无归属，不受流程控制。
				 */				
				//正确做法：使用主任务Task对象的API创建
				
				// 使用主任务对象的方法createSubTask(不会触发持久化操作)为该会签参与者创建子任务
				Task subTask = ((OpenTask)task).createSubTask();
				//  设置该会签参与者为子任务的分配者
				subTask.setAssignee(participant);
				/*
				 *  以下操作的意义：关联会签用户到主任务。Participation.CLIENT表示此任务用户是主任务的
				 *  使用者之一，虽然不可以直接操作主任务，但可以对主任务添加注释，可以用做将会签意见
				 *  保存为主任务注释的目的。
				 *	 ①除任务分配者(assignee)外，与任务有关的用户、用户组都被称为任务的参与者，这包括
				 *  后选者(Candidate)
				 *  ②jBPM4支持的任务参与者类型如下：
				 *   Participation.CANDIDATE:候选者。只能查看该任务并发表注释
				 *   Participation.OWNER：所有者。可以对该任务做人任何事
				 *   Participation.CLIENT：客户。被定义为该任务结果的受用者，只能查看该任务并发表注释
				 *   Participation.VIEWR：查看者
				 *   Participation.REPLACED_ASSIGNEE：被取代的分配者。表示此用户曾经是该任务的分配
				 *   者，但被取代了，因此记录在这里	
				 */
				taskService.addTaskParticipatingUser(task.getId(), participant, Participation.CLIENT);
			}
		}
	}
}
```

| 参与者类型 | 含义 |
|---|---|
| `Participation.CANDIDATE` | **候选者**。只能查看该任务并发表注释 |
| `Participation.OWNER` | **所有者**。可以对该任务做任何事 |
| `Participation.CLIENT` | **客户**。被定义为该任务结果的受用者，只能查看该任务并发表注释 |
| `Participation.VIEWR` | 查看者 |
| `Participation.REPLACED_ASSIGNEE` | **被取代的分配者**。表示此用户曾经是该任务的分配者，但被取代了，因此记录在这里 |

> [!warning] 类名不一致（原文如此）
> jPDL 中 `<assignment-handler class="com.sjw.demo.JointlySignAssignment">`，而 Java 类名写作 `JointSignAssignment`（少一个 `ly`）。两者不一致，原样保留。另注释中"主任务"应为"主任务"、"后选者"应为"候选者"、"做人任何事"应为"做任何事"、`Participation.VIEWR`（应为 `VIEWER`）——均为原文笔误。

> [!danger] 会签子任务创建的两个坑（原文重点）
> 1. 用 `taskService.newTask(task.getId())` 建子任务 → **会立即持久化子任务及历史**，而主任务事务尚未提交，导致"主任务历史无法关联"异常。
> 2. 用 `taskService.newTask()` 脱离主任务建子任务 → 不报错，但**与主任务无关联**，子任务不受流程控制。
> **正确做法**：`((OpenTask)task).createSubTask()`，由主任务对象创建，**不触发持久化**，随主任务事务一起提交。

会签命令（基于**一票否决**业务逻辑）：

```java
public class SubmitJoinsignTaskCmd implements Command<Boolean> {
	// 这个常量用来标识传递会签意见的"任务变量"名称
	public static final String VAR_SIGN = "Sign";
	// 当会签通过时，流向的转移名称。由客户端通过构造方法传入
	private String transitionNamePass;
	// 当会签否决时，流向的转移名称。由客户端通过构造方法传入
	private String transitionNameNoPass;
	// 主任务ID。由客户端通过构造方法传入
	private String parentTaskId;
	// 主任务对象。运行时计算得出
	private Task parentTask;
	// 流程实例ID。运行时计算得出
	private String pid;
	// 会签任务对象。有客户端通过setter方法注入
	private Task joinsignTask;
	
	public void setJoinsignTask(Task joinsignTask) {
		this.joinsignTask = joinsignTask;
	}
	
	public String getPid() {
		return pid;
	}
	
	public SubmitJoinsignTaskCmd(String parentTaskId, String transitionNamePass, String transitionNameNoPass) {
		this.transitionNameNoPass = transitionNameNoPass;
		this.transitionNamePass = transitionNamePass;
		this.parentTaskId = parentTaskId;
	}
		
	@Override
	public Boolean execute(Environment environment) throws Exception {
		// 此处仅需要使用到任务服务
		TaskService taskService = environment.get(TaskService.class);
		// 计算出主任和流程实例ID
		this.parentTask = taskService.getTask(parentTaskId);
		this.pid = parentTask.getExecutionId();
		// 获取当前会签任务
		String joinsignTaskId = joinsignTask.getId();
		// 从当前会签任务的任务变量中提取'会签意见"
		String sign = (String)taskService.getVariable(joinsignTaskId, VAR_SIGN);
		// 设定一个规则，如果会签意见为"false"、"no"或“不同意"，则表否决
		if (sign != null && (sign.toLowerCase().equals("false") || sign.toLowerCase().equals("no") || sign.equals("不同意"))) {
			// 根据一票否决，一旦存在否定，则结束会签活动。
			// 首先结束会签任务
			taskService.completeTask(joinsignTaskId);
			// 然后，为主任务增加一条会签意见的注释记录，以备日后查询
			taskService.addTaskComment(parentTaskId, "User: "+joinsignTask.getAssignee()+", Sign: "+sign);
			// 最后，结束主任务并流向预先定义的会签否决转移
			taskService.completeTask(parentTaskId, transitionNameNoPass);
			// 表示会签结束
			return true;
		}
		/*** 会签任务为肯定意见时处理 ***/
		// 完成会签任务
		taskService.completeTask(joinsignTaskId);
		// 为主任务增加一条会签意见的注释记录
		taskService.addTaskComment(parentTaskId, "User: "+joinsignTask.getAssignee()+", Sign: "+sign);
		// 判断是否还有会签"子任务"
		if (taskService.getSubTasks(parentTaskId).size() == 0) {
			// 如无已会签"子任务"，则表明会签全体同意，会签活动结束，需要:结束主任务，并流向会签通过转移
			taskService.completeTask(parentTaskId, transitionNamePass);
			// 表示会签结束
			return true;
		}
		// 表示会签活动未结束
		return false;
	}
}
```

测试：

```java
// 发起流程
ProcessInstance processInstance = executionService.startProcessInstanceByKey("JointlySign");
String pid = processInstance.getId();
// 获取会签活动的主任务
Task task = taskService.createTaskQuery().processInstanceId(pid)
        .activityName(processInstance.findActiveActivityNames().iterator().next()).uniqueResult();
List<Task> subTasks = taskService.getSubTasks(task.getId());
// 断言产生3条子任务
assertEquals(3, subTasks.size());
/**** 模拟第一种情况，会签被否决 ****/
String taskId = task.getId();
// 
SubmitJoinsignTaskCmd submitJoinsignTaskCmd = new SubmitJoinsignTaskCmd(taskId, "to carryOut", "to end1");
// 获取会签用户Jack的任务
Task jackTask = taskService.findPersonalTasks("Jack").get(0);
Map<String, Object> jackVar = new HashMap<String,Object>();
jackVar.put(SubmitJoinsignTaskCmd.VAR_SIGN, "no");
// 模拟不同意
taskService.setVariables(jackTask.getId(), jackVar);
submitJoinsignTaskCmd.setJoinsignTask(jackTask);
boolean result = Configuration.getProcessEngine().execute(submitJoinsignTaskCmd);
// 断言会签已经完成
assertTrue(result);
// 断言流程结束
assertProcessInstanceEnded(submitJoinsignTaskCmd.getPid());
```

> [!question] 自测：一票否决命令为什么返回 Boolean？
> 返回 `true` 表示**会签活动结束**（已走通过或否决转移），`false` 表示还有未提交的子任务、会签仍在进行中。客户端据此判断是否刷新流程状态。

### 20.4 委派

1. **委派**，又称**代理**，是一种很常见的任务再分配机制。
2. 实际业务中：任务已经分配给 A 用户，但由于某种原因，A 用户不方便办理，需要委派给 "B" 用户（即**代理人**）办理，这就是委派的业务场景。
3. 解决委派的**两种思路**：
   - ① **不新创建任务**。直接修改原始任务的分配人（`assignee`）属性，即将 `assignee=A` 修改为 `assignee=B`。但这样会彻底切断任务与原始分配人的关联关系，因此还需要调用 `taskService.addTaskParticipatingUser` 将任务的原始分配人作为一种**特定的参与者类型**与此任务建立关联；以及调用 `taskService.addTaskComment` 方法为此任务添加关于代理的注释，以备历史查询。同时客户端还需要提供相应的"委派的任务"列表，供**收回委派**需求使用。**这种方式支持任务被多次委派**。
   - ② **新创建委派任务**。在原始任务的基础上为委派**创建子任务**，供代理人用户办理。需要同步原始任务和其子任务的业务数据；另外需要单独为委派任务的提交操作自定义一个"**委派任务提交**"命令，在这个命令中同时完成原任务以及子任务。**这种方式支持任务被委派给多个人办理**。
4. **第一种思路**：

jPDL：`start ---------> Alex's task(task) -------> end`

```xml
<process name="Delegate" xmlns="http://jbpm.org/4.3/jpdl">
   <start g="39,182,48,48">
      <transition name="to Alex's Task" to="Alex's Task" g="-104,-25"/>
   </start>
   <!-- 这个任务被定义分配给Alex。 -->
   <task name="Alex's Task" g="297,213,139,59" assignee="Alex" form="testTask.form">
      <transition name="to end1" to="end1" g="-62,-25"/>
   </task>
   <end name="end1" g="658,232,48,48"/>
</process>
```

供客户端调用的"任务委派"命令：

```java
public class TaskDelegateCmd implements Command<Void> {
	private String taskId;
	private String delegateUserId;
	
	public TaskDelegateCmd(String taskId, String delegateUserId) {
		this.taskId = taskId;
		this.delegateUserId = delegateUserId;
	}

	
	@Override
	public Void execute(Environment environment) throws Exception {
		TaskService taskService = environment.get(TaskService.class);
		// 获取需要委派的任务对象
		Task task = taskService.getTask(taskId);
		// 将任务的原分配者设置为REPLACED_ASSIGNEE类型的参与者保存
		taskService.addTaskParticipatingUser(taskId, task.getAssignee(), Participation.REPLACED_ASSIGNEE);
		// 为任务增加一条注释，记录委派的明细，以备历史查询
		taskService.addTaskComment(taskId, "Delegate");
		// 将任务的分配者设置为委派用户
		task.setAssignee(delegateUserId);
		// 保存任务对象的改动，持久化
		taskService.saveTask(task);
		return null;
	}

}
```

测试：

```java
ProcessInstance processInstance = executionService.startProcessInstanceByKey("Delegate");
String pid = processInstance.getId();
// 获取需要被委派的任务。根据定义，这个任务初始是被分配给用户Alex的
Task oTask = taskService.findPersonalTasks("Alex").get(0);
// 执行"任务委派"命令，将任务委派给用户Jack
Configuration.getProcessEngine().execute(new TaskDelegateCmd(oTask.getId(), "Jack"));
// 现在，用户Jack获取自己的委派任务
Task delegateTask = taskService.findPersonalTasks("Jack").get(0);	
List<Participation> participations = taskService.getTaskParticipations(delegateTask.getId());
// 断言该任务具有一个参与者，即任务的原始分配者
assertEquals(1, participations.size());
// 用户Jack完成委派任务
taskService.completeTask(delegateTask.getId());
// 断言流程结束
assertProcessInstanceEnded(pid);
// 获取历史任务查询接口
HistoryTaskQuery historyTaskQuery = historyService.createHistoryTaskQuery();
// 由于用户Alex已将任务委派给用户Jack处理，因此历史查询中无用户Alex的历史任务，只有用户Jack的历史任务
assertEquals(0, historyTaskQuery.assignee("Alex").list().size());
assertEquals(1, historyTaskQuery.assignee("Jack").list().size());
HistoryTask hTask = historyTaskQuery.assignee("Jack").uniqueResult();
// 获取该任务的注释对象
HistoryComment comment = (HistoryComment)historyService.createHistoryDetailQuery().taskId(hTask.getId()).uniqueResult();
// 获取此任务的参与者
List<Participation> hParticipation = taskService.getTaskParticipations(hTask.getId());
// 断言参与者数量为0.即证明任务提交，对应的参与者信息即被删除，因此无法从任务的参与者记录中追溯历史痕迹
assertEquals(0, hParticipation.size());
```

> [!warning] 委派方案①的历史追溯缺陷
> 原文明确指出：任务提交后**参与者信息被删除**，因此"无法从任务的参与者记录中追溯历史痕迹"。要留痕只能依赖 `addTaskComment` 写入的注释（保存在 `JBPM4_HIST_DETAIL`）。这是该方案的**已知短板**。

5. **第二种思路**：
   - ① 在"任务委派"命令中根据原始任务**新创建一个子任务**作为委派任务，分配给代理用户：

```java
public Task execute(Environment environment) throws Exception {
    TaskService taskService = envrionment.get(TaskServcie.class);
    Task task = taskService.get(taskId);
    String delegateMsg = "delegate";
    taskService.addTaskComment(taskId, delegateMsg);
    // 在这里创建用于委派的子任务
    TaskImpl delegateTask = ((TaskImpl)task).createSubTask();
    // 分配给代理用户
    delegateTask.setAssingee(delegateUserId);
    delegateTask.setDescription(delegateMsg);
    // 以下操作将原始任务的关键数据(例如任务名称、任务表单)复制给委派任务使用
    delegateTask.setName(task.getName());
    delegateTask.setFormResourceName(task.getFormResourceName());
    //...
    // 分别保存原始任务和委派任务
    taskService.saveTask(task);
    taskService.saveTask(delegateTask);
    return delegateTask;
}
```

   - ② 需要提供一个"**委派任务提交**"命令，以同时完成委派任务和原始任务，结束活动实例：

```java
public void execute(Environment environment) throws Exception {
    TaskService taskService = envrionment.get(TaskServcie.class);
    // 根据委派任务获取原始任务
    TaskImpl delegateTask = (TaskImpl)taskService.getTask(delegateTaskId);
    Task oTask = delegateTask.getSuperTask();
    // 分别完成委派任务和原始任务
    taskService.completeTask(delegateTask.getId());
    taskService.completeTask(oTask.getId());
    return null;
}
```

> [!warning] 第二种思路的示例代码拼写错误较多（原文如此）
> `envrionment`（应为 `environment`）、`TaskServcie`（应为 `TaskService`）、`taskService.get(taskId)`（应为 `getTask`）、`setAssingee`（应为 `setAssignee`）；第二个片段声明 `void execute` 却 `return null`。均原样保留。

> [!note] 考点：委派两种思路怎么选？
> | 思路 | 做法 | 支持 | 代价 |
> |---|---|---|---|
> | ① 改 assignee | 原分配者存为 `REPLACED_ASSIGNEE` 参与者 + 加注释 | 可**多次**委派 | 历史参与者会被清，需靠注释留痕 |
> | ② 建子任务 | 主任务下 `createSubTask()` 给代理人 | 可委派给**多人** | 需同步业务数据 + 自定义"委派提交"命令同时完成父子任务 |

### 20.5 自由流

1. **自由流**就是流程运行过程中需要在**原本并没有转移路径的活动之间"自由"流转**。
2. 一般**不推荐**使用自由流的方式解决业务问题：既然使用了工作流架构，在流程定义阶段就应该能识别业务活动之间的所有转移路径并加以连接，这样流程才是**透明、规范**的。如果在运行过程中根据个人意志在单个流程实例中动态决定和创建活动之间的转移路径，无疑这样的流程定义是**无法有效监控**的。
3. 在**特殊的业务**下可以使用自由流程，比如一类"特殊"用户拥有使用自由流的权限。
4. 自由流的实现在"退回"和"取回"已经有了方法，一般扩展实现自由流的步骤如下：
   - ① 对客户端应用暴露一个"**执行自由流**"的功能操作，并要求客户端提供一个"**转移目的地活动名称**"作为参数
   - ② 实现 `Command` 接口，自定义一个"**自由转移**"命令，在调用时为该命令注入转移目的地活动名称参数。然后自由转移命令使用该名称作为**目的地名称**，使用**当前活动名称作为源活动名称**，动态创建一条自由转移路径，在完成当前活动/任务后通过此转移

> [!warning] 原文编号重复
> 20.5 中出现两个"2、"（一个是"一般不推荐..."，一个是"在特殊的业务下..."）。原样保留。

> [!note] 考点：自由流 = 退回/取回的通用化
> 退回与取回只是"目的地固定为上一活动"的自由流。把目的地参数化（用流程变量或客户端入参），就是自由流。

> [!question] 自测：为什么自由流不被推荐？
> 因为转移路径在**运行期动态创建**，流程定义里看不到，导致流程**不可审计、不可监控、不可复现**；仅在少数特殊业务（如领导特批）下谨慎开放。

## 复习检查清单

> [!question] 第1章 工作流基础
> 1. 工作流系统的核心价值是什么？**工作流** 与"业务系统里写死状态机"的本质区别在哪？
> 2. 流程定义、流程实例、执行（Execution）三者是什么关系？

> [!question] 第2章 安装和配置 jBPM
> 1. `ant demo.setup.tomcat` 做了哪几件事？
> 2. 用 `JbpmDeployTask` 部署与用 `repositoryService.createDeployment()` 部署的区别？删除部署要用哪个 API（注意 cascade）？
> 3. GPD 与 Signavio 各自解决什么问题？

> [!question] 第5章 使用 jBPM4 Service API 控制流程
> 1. 六个 Service 分别管什么？**ProcessEngine** 如何获取？
> 2. `startProcessInstanceByKey` 与 `startProcessInstanceById` 的区别？业务键（business key）怎么用？
> 3. `completeTask` 四种重载与 outcome 的匹配规则是什么？outcome 找不到转移时会怎样？
> 4. 为什么 jBPM4 的服务方法都走 **CommandService**？

> [!question] 第6章 掌握 jPDL 流程定义语言
> 1. `start` / `state` / `decision` / `fork-join` / `end` / `task` / `sub-process` / `custom` 各自的关键属性？
> 2. decision 的三种实现方式（condition / expression / handler）分别怎么写？
> 3. `java` / `script` / `hql` / `sql` / `mail` 自动活动的 jPDL 写法？
> 4. `<on event="start|end">` 的 `propagation` 与 `continue` 属性含义？
> 5. `continue="sync|async|exclusive"` 三者的区别与 Job 的产生时机？
> 6. 用户代码四大接口：`ExternalActivityBehaviour` / `EventListener` / `AssignmentHandler` / `DecisionHandler` 分别在什么场景实现？

> [!question] 第7章 流程变量 / 第8章 流程脚本
> 1. 变量的作用域层次（流程实例 / 执行 / 任务）与自动更新机制？
> 2. 什么时候变量会被自动写回数据库？大对象（LOB）有什么限制？
> 3. jUEL 的**值表达式**与**方法表达式**语法差别？EL 如何读写 Execution 变量？

> [!question] 第10章 深入 jBPM
> 1. `timer` 的两个属性、两种挂法（转移上 / `<on event="timeout">` 里）行为差异？
> 2. 持续时间表达式语法？`business` 关键字如何用工作日历计算？
> 3. `group` 与 `sub-process` 的本质区别（是否产生新流程定义）？
> 4. `jms` 活动三种子元素分别生成什么类型的 Message？
> 5. 历史会话监听链配在哪个节点？15 种 `HistoryEvent` 能说出几种？
> 6. ftl 任务表单的 7 条规范？`outcome` 控件的作用？
> 7. 四种流程实例迁移方式的 jPDL 写法与效果？`aborted` 状态从哪来？

> [!question] 第12章 流程虚拟机原理
> 1. 为什么说 PVM 像 JVM / JPA？jPDL 与 PVM 是什么关系？
> 2. `CompositeElementImpl` / `ProcessDefinitionImpl` / `ActivityImpl` / `TransitionImpl` 的继承与聚合关系？
> 3. `ExecutionImpl` 为什么是"自我依赖"的？根执行与子执行？

> [!question] 第13章 jBPM 的设计思想
> 1. 4 组核心服务 API 是哪 4 组？服务 API 与客户端 API 的本质区别（是否持久化）？
> 2. `ActivityBehaviour` 与 `EventListener` 的能力差异（谁能改流程走向）？
> 3. CommandService 的拦截器职责链包含哪些拦截器？各自做什么？
> 4. 17 张表分几类？`JBPM4_SWIMLANE` 与 `JBPM4_PARTICIPATION` 分别属于定义还是实例？
> 5. 定制一个查询命令的标准步骤？

> [!question] 第14章 随需而配的 jBPM4
> 1. 默认提供的配置文件各管什么？如何在 JTA 环境下换事务配置？
> 2. "组织适配器"由哪 3 个接口组成？自定义后能带来什么好处？

> [!question] 第15章 异步工作执行器
> 1. Job 从产生到执行经历哪几个组件（分发线程 / 共享阻塞队列 / 执行线程池）？
> 2. `job-executor` 的 4 个属性 `threads` / `idle` / `idle-max` / `lock-millis` 各自含义与默认值？
> 3. 为什么集群下需要 `lock-millis`？独占（exclusive）Job 解决什么问题？

> [!question] 第16章 电子邮件支持
> 1. 邮件模板的两种设置方式？局部模板 vs 全局模板如何引用？
> 2. `address-filter` 的 3 条分发优先级规则？
> 3. 自定义附件要扩展哪个类、覆盖哪个方法？

> [!question] 第17章 系统日志
> 1. PVM 选择日志工具的 3 条判定规则？
> 2. PVM 5 个日志级别与 Java Logging API 级别的映射？
> 3. 调试持久层的 3 个技巧分别是什么配置？

> [!question] 第18章 与 Spring 集成
> 1. 集成的两个目标是什么？分别靠什么配置达成？
> 2. `spring.cfg` 常量、默认事务管理器 Bean 名、多事务管理器时如何指定？
> 3. `SpringHelper` → `processEngine` → 各 Service 的 Bean 装配链路？

> [!question] 第20章 中国特色的 jBPM 实现
> 1. 退回 / 取回 / 会签 / 委派 / 自由流 五种需求的共同技术底色是什么（动态创建转移 + 自定义 Command + 删历史）？
> 2. 退回与取回的差异（操作对象、发起者、是否必须清历史）？
> 3. 会签四种表决规则？创建会签子任务的两个坑与正确做法？
> 4. 委派两种思路各自支持什么（多次委派 / 委派给多人）、代价是什么？
> 5. 为什么自由流不被推荐？

> [!tip] 全书一句话复盘
> jBPM4 = **PVM（图 + 执行树 + 可插拔活动行为）** + **jPDL（语言实现）** + **六个 Service（全部走 CommandService 拦截器链）** + **JobExecutor（异步与定时）** + **Hibernate 持久层（17 张表）**；中国特色需求靠 **动态建转移 + 自定义 Command + 直接删历史** 扩展。

## 相关笔记

- [[Shiro]] —— 权限模型（角色 / `资源:操作:实例`）可与 jBPM4 的任务 `assignee` / `candidate-groups` / **swimlane** 结合，做任务级授权
- [[OAuth 2]] —— 若把 jBPM4 的 Service API 包装成 REST 服务对外暴露，需要 OAuth 2 保护（授权码模式 + scope）
- [[Maven]] —— jBPM4 依赖与 `jbpm.jar` 的引入、仓库与版本调解
- **Git** —— 流程定义（`*.jpdl.xml`）本身也是源码，版本化管理 + PR Review
- [[数据格式]] —— 流程变量序列化、jPDL 的 XML 解析，与 **FreeMarker** 表单渲染的关系
- **PVM** / **jPDL** / **jBPM4** —— 本笔记核心主题
- **工作流** / **BPM** —— 领域上层概念
- **ProcessEngine** / **CommandService** —— 引擎与命令模式
- **timer** / **工作日历** / **JobExecutor** —— 定时与异步
- **流程实例迁移** / **历史会话监听链** —— 运维与审计

> [!info] 原文已知缺失与矛盾汇总（复习时留意）
> 1. **第10章缺 10.3、第14章缺 14.2** —— 语料未抽取，笔记未补全。
> 2. **拼写/笔误**：`JbpmDelopyTask`、`incomningTransitions`、`IndentitySession`、`Strng`、`Enviroment`、`VairableUpdated`、`signalExectuionById`、`startProcessInstnaceByKey`、`HistoryPorcessInstance`、`Participation.VIEWR`、`envrionment`、`TaskServcie`、`setAssingee`、`Congifuration`、`org.jpbm.pvm.internal.migration.MigrationHandler`、`ProcessInstnace` 等。
> 3. **示例自相矛盾**：10.4.3（流程名与断言不符）、10.6（form 路径两种写法）、18.4（流程名 `SpringInteg` vs `SpringIntegration`、`helloService` Bean 未定义）、20.3（handler 类名 `JointlySignAssignment` vs `JointSignAssignment`）、13.3（`Command<Void>` 与 `void execute`）。
> 4. **代码不可直接编译**：16.3 的 `javax.activation.DataHandler.DataHandler[]` 写法、20.1 的 `new Command<Void>(参数)` 匿名类写法、18.3 中缺失的 `helloService` Bean。
> 以上均在对应位置以 `[!warning]` 标注，未做"修正性改写"。