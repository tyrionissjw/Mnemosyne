---
title: "Java XP编程（Ant / JUnit / Cactus / HttpUnit / JMeter 实战）"
source: "748228f7e2432f3a.txt"
author: ""
tags:
  - 测试/单元测试
  - 测试/容器内测试
  - 测试/功能测试
  - 构建工具/Ant
  - 测试/JMeter
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 44718
---

# Java XP编程（Ant / JUnit / Cactus / HttpUnit / JMeter 实战）

> [!abstract] 全书/全集主线
> 一条 **XP（极限编程）工程化** 的完整工具链：
> **Ant 把构建自动化（第 4 / 5 / 12 章）→ Ant 与 JUnit 整合让测试进构建（第 7 章）→ Cactus 做「容器内」测试（第 8 章）→ HttpUnit 做功能测试（第 9 章）→ JMeter 做性能测试（第 10 章）。**
>
> 三种测试层次的分工（第 8 章开篇给出的"正确的测试方法"，必背）：
>
> | 层次 | 工具 | 定位 |
> |---|---|---|
> | **逻辑验证** | **mock** | **隔离外部依赖，验证代码逻辑** |
> | **整合测试** | **Cactus** | **在真实容器（Servlet/JSP/Filter）内跑测试** |
> | **功能性测试** | **HttpUnit** 之类 | **从外部访问服务器，检查响应** |
>
> 另：**Cactus 用于一个与部署容器交互的冒烟测试。**

> [!tip] 复习建议
> 本文内容分两大块：**Ant 任务参考手册**（查用型，记参数表）+ **Cactus / HttpUnit 实战**（理解型，记生命周期与隐含对象）。
> 重点记三张表：**Ant 顶级/内在目标推荐命名**（§4.3）、**Cactus `ServletTestCase` 六阶段生命周期**（§8.5）、**Cactus 四个隐含对象**（§8.6.4）。

> [!warning] 语料编号说明（如实标注）
> 原文编号**不连续且跨章跳号**（如 `4.3.7` 之后直接是 `4.7.8`；`4.9.1` 之后是 `5.0.0`；再跳到 `12.5.5`；然后是第 7/8/9/10 章）。
> 本文**严格保留原文编号**，跳号处不做重排、不做补写。

---

## 第一部分 Ant 构建自动化

> [!abstract] 本部分主线
> **Ant 是什么（跨平台 + 构建即文档）→ 项目/目标/任务三要素 → 标准目标命名 → 七大基础用法（范例、特性、路径、条件、过滤器、嵌套构建、tstamp）→ 任务参考手册（4.7 / 4.8 / 4.9 / 5.0 / 12.x）。**

### 4.1 概述

> [!note] 三条要点（必背）
> 1. **Ant 是一个能使程序自动化构建的工具。**
> 2. **Ant 由 Java 实现，因此它能跨平台操作而不依赖 OS 的功能和命令。**
> 3. **Ant 的建立和部署周期是完全自动的。**
>    **另一个使用 Ant 的好处是其脚本在建立和部署的自动化过程中实际上对此次的构建过程进行了文档化。**

| 特性 | 说明 |
|---|---|
| **实现语言** | **Java** |
| **跨平台原理** | **不依赖 OS 的功能和命令** |
| **自动化程度** | **建立和部署周期完全自动** |
| **附加价值** | **构建脚本 = 构建过程的文档**（脚本即文档） |

> [!tip] "脚本即文档"的含义
> 构建流程不再藏在某人的脑子里或某份会过期的 Wiki 里，而是**固化成可执行、可版本化的脚本**——这与 [[测试基础]] 里"单测是最有效的文档"是同一种思想。

> [!question] 自测
> 为什么 Ant 能跨平台？使用 Ant 除了自动化之外还有什么额外收益？

### 4.2 Ant 使用基础

#### 4.2.1 项目、目标和任务

> [!note] 三要素层级（必背）
> **Ant 的构建脚本文本，也叫构建文件（buildfile），用 XML 编写。**
>
> ```
> project（项目，每个构建文件一个）
>   └── target（目标，多个）
>         └── task（任务，一系列）
> ```
>
> **一个任务负责执行诸如拷贝文件、编译一个项目或建立一个 JAR 文件之类的功能。**

| 要素 | 说明 |
|---|---|
| **project** | **每一个构建文件包含一个项目元素** |
| **target** | **每个项目元素又包含多个目标元素**；**目标可以理解为任何和特性的集合** |
| **task** | **每个目标元素又包含一系列任务元素**；负责具体动作（**拷贝文件、编译项目、建立 JAR**） |

> [!note] 目标之间的依赖（必背）
> **使用 `depends` 属性来声明某个目标依赖于另一个目标。**
> **目标可以依赖于其他目标的完成，意味着如果它依赖的目标没有完成，则不能启动这个目标。**
> 原文例子：**比如生成 jar 前必须先编译 class 文件。**

**完整示例（原文代码原样保留）**：

```xml
<!-- 必须有如下声明 因为ant是xml文件 -->
<?xml version="1.0" encoding="UTF-8"?>
<!-- 
	 name：项目名称
	 default：当命令行(即调用时)中没有指定目标时所使用的默认目标(可选)
	 basedir：项目的工作目录或根目录，默认值是构建文件的父目录
-->
<project name="my project" default="all" basedir=".">
	<!-- 假设执行命令ant -f a.xml all，则任务的执行顺序是all目标中
		 depends定义的值 -->
	<target name="all" depends="clean, fetch, build, test">
		....
	</target>
	<target name="clean">
		....
	</target>	
	<target name="fetch">
		....
	</target>		
	<target name="build" depends="clean, fetch">
		....
	</target>	
	<target name="fetch" depends="build">
		....
	</target>		
</project>	
```

**`<project>` 三大属性（必背）**：

| 属性 | 含义 |
|---|---|
| **`name`** | **项目名称** |
| **`default`** | **当命令行（即调用时）中没有指定目标时所使用的默认目标（可选）** |
| **`basedir`** | **项目的工作目录或根目录，默认值是构建文件的父目录** |

> [!warning] 原文示例瑕疵（显式标注，2 处）
> 1. **`fetch` 目标被定义了两次**（第 3 个 `<target name="fetch">` 无依赖，第 5 个 `<target name="fetch" depends="build">` 依赖 build）。**重复定义目标名，Ant 会以最后一个为准。**
> 2. **存在循环依赖**：`build → fetch`（第 4 个目标），而 `fetch → build`（第 5 个目标）。**一旦采用最后一个 fetch 定义，build 与 fetch 互相依赖，会形成环。**
>    **原文示例自相矛盾，按原文保留并标注，不代为修正。**

> [!note] 执行顺序规则
> **假设执行命令 `ant -f a.xml all`，则任务的执行顺序是 `all` 目标中 `depends` 定义的值。**
> `depends="clean, fetch, build, test"` → 按**从左到右**依次执行依赖目标，最后执行 `all` 自身。

> [!question] 自测
> 1. buildfile 三要素的层级关系？
> 2. `depends` 的作用？`default` 属性什么时候生效？`basedir` 默认值是什么？

### 4.3 标准目标

> [!note] Ant 顶级目标的推荐命名（必背）

| 目标名 | 含义 |
|---|---|
| **`test`** | **运行 JUnit 测试** |
| **`clean`** | **清空输出目录** |
| **`deploy`** | **将 JAR 和 WAR 等文件装载到执行系统中** |
| **`publish`** | **输出源代码和二进制文件到发布站点** |
| **`fetch`** | **从 CVS 树得到最新源代码** |
| **`docs/javadocs`** | **输出文本文件** |
| **`all`** | **执行清除、获取、建立、测试、文档和部署** |
| **`main`** | **默认的构建过程（常规建立或建立并测试）** |

> [!note] Ant 内在目标的推荐命名（必背）

| 目标名 | 含义 |
|---|---|
| **`init`** | **初始化特性和执行其他任务的初始化** |
| **`init-debug`** | **初始化调试特性** |
| **`init-release`** | **初始化发布特性** |
| **`compile`** | **执行实际编译** |
| **`link/jar`** | **建立 JAR 文件** |

> [!note] 两级目标的区别
> - **顶级目标**：面向使用者（**`all` / `main` / `test` / `clean` / `deploy` / `publish` / `fetch` / `docs`**）
> - **内在目标**：构建内部的实现步骤（**`init` / `init-debug` / `init-release` / `compile` / `link` 或 `jar`**）

#### 4.3.1 范例

> [!note] 目标
> **建立一个输出目录，随后编译一个 `HelloWorld.java` 的源代码文件，编译文件存放在输出目录下。**
> **假设 `HelloWorld` 文件的 package 为 `xptoolkit`，放在 `.src/xptoolkit` 下。**

```xml
<project name="hello" default="comiple">
	<target name="prepare">
		<mkdir dir="/tmp/classes"/>
	</target>
	<target name="compile" depends="prepare">
		<javac srcdir="./src" destdir="tmp/classes"/>
	</target>
</projet>
```

> [!note] 原文对该例的解读（要点）
> 1. **该 hello 项目指定了 `compile` 目标作为默认目标。**
> 2. **`compile` 目标有一个 `javac` 的任务，它是一个 Ant 的内建任务。**
> 3. **通过 `srcdir` 来指定编译位置，`destdir` 指定输出文件的目录。**
> 4. **由于项目的默认目录就是当前工作目录，`javac` 任务将在当前工作目录下找一个名为 `src` 的（`srcdir="./src"`）目录。**

| 属性 | 作用 |
|---|---|
| **`srcdir`** | **指定编译位置（源码目录）** |
| **`destdir`** | **指定输出文件的目录** |

> [!warning] 原文笔误（如实标注，3 处）
> 1. **`default="comiple"`** —— 应为 **`compile`**（`comiple` 拼写错乱）。**这会导致 Ant 找不到名为 `comiple` 的目标而报错。**
> 2. **`destdir="tmp/classes"`** —— 与 `<mkdir dir="/tmp/classes"/>` 不一致（**少了一个前导斜杠**），会输出到**相对路径** `tmp/classes` 而非 `/tmp/classes`。
> 3. **结束标签 `</projet>`** —— 应为 **`</project>`**（缺 `c`）。**同样的笔误在后文 §4.3.2、§4.3.3 的示例中重复出现。**

**Windows 下配置 Ant 工作环境（原文脚本原样保留）**：

```bat
setenv.bat
set JAVA_HOME=%USER_ROOT%\jdk
CLASSPATH=%USER_ROOT%\jdk\lib\tools.jar;%CLASSPATH%
set ANT_HOME=%USER_ROOT%\tools\Ant
PATH=%PAHT%;%ANT_HOME%\bin
```

> [!note] 两种配置方式
> **需要配置 Ant 的工作环境（Windows 下），可以直接使用环境变量也可以使用脚本设置 Ant 的目录。**

| 环境变量 | 值（示例） |
|---|---|
| **`JAVA_HOME`** | `%USER_ROOT%\jdk` |
| **`CLASSPATH`** | `%USER_ROOT%\jdk\lib\tools.jar;%CLASSPATH%` |
| **`ANT_HOME`** | `%USER_ROOT%\tools\Ant` |
| **`PATH`** | `%ANT_HOME%\bin`（追加） |

> [!warning] 原文笔误（如实标注）
> 最后一行写作 **`PATH=%PAHT%;%ANT_HOME%\bin`** —— **`%PAHT%`** 应为 **`%PATH%`**（字母顺序错乱），且该行**缺少 `set`** 前缀（其余三行都有）。
> **按原文保留并标注。**
> 另：`setenv.bat` 出现在脚本第一行，是**文件名标注**而非可执行语句。**按原文保留。**

#### 4.3.2 使用特性

> [!note] 核心概念
> **Ant 中的特性和 `System.getProperty()` 类似，可以在任务的属性中使用之前定义的特性。**

```xml
<project name="hello" default="comiple">
	<!-- 定义特性 -->
	<property name="outputdir" value="/tmp"/>
	
	<target name="prepare">
		<!-- 使用特性 -->
		<mkdir dir="${outputdir}/classes"/>
	</target>
	<target name="compile" depends="prepare">
		<javac srcdir="./src" destdir="${outputdir}/classes"/>
	</target>
</projet>
```

| 操作 | 语法 |
|---|---|
| **定义特性** | **`<property name="outputdir" value="/tmp"/>`** |
| **使用特性** | **`${outputdir}`**（在任意任务属性中引用） |

> [!note] 价值
> 把路径/版本号等**集中到 `<property>`**，避免散落在各 target 里硬编码——改一处即可。

> [!warning] 原文笔误延续
> 本例同样存在 **`default="comiple"`** 与 **`</projet>`** 两处笔误。**按原文保留并标注。**

#### 4.3.3 路径设置和 fileset 设置

> [!note] 四条要点
> 1. **Ant 能够设置 classpath，使用路径元素标签（`pathelement`），有两种路径元素的属性：路径（`path`）和位置（`location`）。**
> 2. **`pathelement location` 设置了一个 JAR 文件或目录；`pathelement path` 设置了一个用分号来分隔的一系列位置（目录或 Jar 文件），形如 classpath 的环境变量。**
> 3. **`fileset` 元素可以定义某个目录下的一组文件；当类库文件（jar 文件）在同一个目录下而不想根据它们的名称来指定，使用 fileset 很方便。**
> 4. **下面的范例使用 `log4j.jar` 作为第三方 jar。**

| 元素 | 属性 | 语义 |
|---|---|---|
| **`<pathelement>`** | **`location`** | **设置一个 JAR 文件或目录** |
| **`<pathelement>`** | **`path`** | **设置一个用分号分隔的一系列位置（目录或 JAR），形如 classpath 环境变量** |
| **`<fileset>`** | **`dir`** + `<include name="..."/>` | **定义某个目录下的一组文件** |

```xml
<project name="hello" default="compile">
	<!-- 定义特性 -->
	<property name="outputdir" value="/tmp"/>
	<property name="lib" value="../lib" />
	
	<path id="1">
		<pathelement location="." />
		<pathelement location="${lib}/log4j.jar"/>
	</path>
	
	<path id="2">
		<pathelement path=".;${lib}/log4j.jar"/>
	</path>
	
	<!-- 包含所有存在于${lib}下的jar文件 -->
	<path id="3">		
		<pathelement location="."/>
		<fileset dir="${lib}">
			<include name="**/*.jar" />
		</fileset>
	</path>

	<target name="compile" >
		<javac srcdir="./src" destdir="${outputdir}/classes">
			<!-- 定义classpath子元素代表classpath路径，并且使用它的参考id属性refid -->
			<classpath refid="1" />
		</javac>
		
		<javac srcdir="./src" destdir="${outputdir}/classes">
			<classpath refid="2" />
		</javac>
		
		<javac srcdir="./src" destdir="${outputdir}/classes">
			<!-- 内建路径 -->
			<classpath id="1" >
				<pathelement location="." />
				<pathelement location="${lib}/log4j.jar"/>
			</classpath>
		</javac>		
	</target>
</projet>
```

**三种 classpath 写法对照（本节核心，必背）**：

| 写法 | 定义处 | 引用处 | 特点 |
|---|---|---|---|
| **① 外部 `<path id="1">` + `refid`** | `<path id="1"><pathelement location="."/><pathelement location="${lib}/log4j.jar"/></path>` | `<classpath refid="1" />` | **可复用**（多个任务共享同一路径定义） |
| **② 外部 `<path id="2">` + `refid`** | `<path id="2"><pathelement path=".;${lib}/log4j.jar"/></path>` | `<classpath refid="2" />` | **可复用；用 `path` 属性一次写多个位置（分号分隔）** |
| **③ 内建 `<classpath>`** | 无（直接写在 `javac` 内） | — | **内联，不可复用** |

> [!note] `fileset` 通配（`path id="3"`）
> ```xml
> <fileset dir="${lib}">
>     <include name="**/*.jar" />
> </fileset>
> ```
> **`**/*.jar`** = 递归匹配 `${lib}` 下所有 `.jar`。**原文注释：包含所有存在于 `${lib}` 下的 jar 文件。**

> [!warning] 原文瑕疵（如实标注）
> 1. **结束标签 `</projet>`**（应为 `</project>`）—— 与前文同样的笔误。
> 2. **③ 的内建 `<classpath id="1">` 与 ① 的 `<path id="1">` 使用了同一个 id `1`** —— **id 重复**，容易混淆（虽然 Ant 允许，但语义上不规范）。**按原文保留并标注。**

#### 4.3.4 条件性目标

> [!note] 使用场景
> **并不总是需要执行一个目标。只有当一个特性被设置或者只有一个特性不被设置的时候才执行目标。**
> 原文场景：**假设开发环境是 Windows 而生产环境是 Linux，开发环境可能与生产环境中的一些路径不同，此时可以使用条件性目标区分。**

```xml
<project name="hello" default="run">
	<!-- 设置生产环境的特性 -->
	<target name="setupProduction" if="production">
		<property name="lib" value=".."/>
		<property name="outputdir" value=".."/>
	</target>
	<!-- 设置开发环境的特性 -->
	<target name="setupDevelopment" unless="production">
		<property name="lib" value=".."/>
		<property name="outputdir" value=".."/>
	</target>	
	
	<target name="setup" depends="setupProduction,setupDevelopment"/>
	
	<target name="run" depends="setup">
		<echo message="${lib} ${outputdir}"/>
	</target>
</project>
```

> [!note] `if` 与 `unless` 的语义（必背）

| 属性 | 语义（原文） |
|---|---|
| **`if="production"`** | **目标会在 `production` 特性被设置时才会执行** |
| **`unless="production"`** | **目标会在 `production` 特性没有被设置时才执行** |

**命令行传参（原文示例）**：

```bash
ant -f build4.xml -Dproduction=true
```

> [!note] 原文两条说明（考点）
> 1. **`run` 是项目默认的目标，因此在命令中没有加入 `run`。**
> 2. **由于设置了 `production`（不管其值是 `true` 还是 `false`），因此执行 `setupProduction` 这个目标。**
>    **如果不设置 `production` 属性，如 `ant -f build4.xml`，则执行 `setupDevelopment` 这个目标。**

| 命令 | 执行的目标 |
|---|---|
| **`ant -f build4.xml -Dproduction=true`** | **`setupProduction`** |
| **`ant -f build4.xml`**（不设 production） | **`setupDevelopment`** |

> [!warning] 易错点：`if` 只看"是否被设置"，**不看值**
> 原文明确：**"不管其值是 `true` 还是 `false`"** —— 只要用 `-Dproduction=xxx` 传了（哪怕 `-Dproduction=false`），`if="production"` 就成立。
> 这正是"条件性目标"最容易踩的坑：**`-Dproduction=false` 仍会走生产分支。**

> [!note] 聚合技巧
> `<target name="setup" depends="setupProduction,setupDevelopment"/>` —— **用一个空目标聚合两个互斥分支**，
> 无论哪边命中，`setup` 都"完成"，其后的 `run` 才能执行。

#### 4.3.5 使用过滤器

> [!note] 使用场景
> **过滤器可以在特定环境下把文件中一些值替换为另一些合适的值。**
> 原文场景：**假设有一个产品数据库和一个开发数据库，当部署产品或开发环境时，希望在部署描述符或者属性文件中与数据库相对应的 JDBC URL 采用不同的值，使其对应正确的数据库。**

```xml
<project name="hello" default="run">
	<target name="setupProduction" if="production">
		<filter token="jdbc_url" value="jdbc::production" />
	</target>
	<target name="setupDevelopment" unless="production">
		<filter token="jdbc_url" value="jdbc::developement" />
	</target>	
	
	<target name="setup" depends="setupProduction,setupDevelopment"/>
	
	<target name="run" depends="setup">
	    <copy todir="/production/properties" filtering="true">
			<fileset dir="/src/properties"/>
		</copy>
	</target>
</project>
```

**第二种写法：使用过滤文件（`filtersfile`）**：

```xml
<project name="access" default="show" basedir=".">
    <!--
        将一组需要过滤的值写入一个过滤文件,过滤文件的
        格式与一般的属性文件相同,如下:
        month=12
        year=2008
    -->
    <filter filtersfile="filter.properties"/> 

    <!--
        定义一个过滤器
    -->
    <filter token="time" value="14时7分"/>

    <target name="show">
        <mkdir dir="dest"/>
        <!-- 
			在copy中添加filtering属性启动过滤器 
			凡是包含@year@,@month@,@time@的字符进行替换(是指src文件夹下面文件中的内容,不是指文件名)			
		-->
        <copy todir="dest" filtering="true">
            <fileset dir="src"/>
        </copy>
    </target>
</project>	
```

> [!note] 两个核心元素

| 元素 | 属性 | 语义 |
|---|---|---|
| **`<filter>`** | **`token` / `value`** | **定义一个过滤器：把 `@token@` 替换为 `value`** |
| **`<filter>`** | **`filtersfile`** | **从属性文件批量加载一组过滤值**（格式同 `.properties`：`month=12`、`year=2008`） |
| **`<copy>`** | **`filtering="true"`** | **在 copy 时启用过滤器** |

> [!warning] 易错点：过滤的是**文件内容**，不是文件名
> 原文明确：**"凡是包含 `@year@`、`@month@`、`@time@` 的字符进行替换（是指 src 文件夹下面文件中的内容，不是指文件名）"。**

> [!note] 原文对示例的解读（要点）
> 1. **`setupDevelopment` 和 `setupProduction` 仍然基于 `production` 特性被有条件执行，但此时不使用特性的设置，通过 `filter` 设置达到同样目的。**
> 2. **在 `setupProduction` 目标中过滤设置为 `jdbc::production`；在 `run` 目标中的 `copy` 任务打开过滤，并将过滤器应用到 fileset 中的所有文件中。**
> 3. **`copy` 任务将从 `/src/properties` 目录中递归复制所有文件到 `/production/properties` 目录中；当 `production` 特性被设置时，采用 `jdbc::production` 替换文件中所有的 `@jdbc_url@` 字符串。**

> [!warning] 原文笔误（如实标注）
> 开发环境过滤值写作 **`jdbc::developement`** —— 应为 **`development`**（多了一个 `e`）。**按原文保留并标注。**

> [!question] 自测
> 1. 过滤器替换的是文件名还是文件内容？被替换的标记写法是什么？
> 2. `filtersfile` 的格式是什么？举个键值例子。
> 3. 如何在 `copy` 时启用过滤？

#### 4.3.6 嵌套构建

> [!note] 使用场景
> **每一个项目都有其独立的目录和构造文件，一个大型项目可能依赖其他一系列项目。**
> **Ant 允许一个构建文件调用其他构建文件，使用嵌套构建文件的方法来构建许多项目和他们依赖的项目。**

**三种调用方式（必背）**：

```xml
<!-- ① 调用另一个构建文件，并传递一个特性 -->
<ant antfile="./hello/build.xml">
  <property name="production" value="true" />
</ant>

<!-- ② 只指定目录：调用该目录下的默认构建文件 build.xml -->
<ant dir="./hello" />

<!-- ③ 指定运行其中的 run 目标 -->
<ant antfile="./hello/build.xml" target="run"/>
```

| 方式 | 写法 | 效果 |
|---|---|---|
| ① | **`<ant antfile="./hello/build.xml"><property name="production" value="true" /></ant>`** | **嵌套调用指定构建文件，并传递特性 `production=true`** |
| ② | **`<ant dir="./hello" />`** | **调用该目录下的默认构建文件 `build.xml`** |
| ③ | **`<ant antfile="./hello/build.xml" target="run"/>`** | **调用指定构建文件，并指定运行其中的 `run` 目标** |

> [!note] 补充要点
> **Ant 命令是运行指定的构建文件，也可以选择构建文件所在的目录。**

#### 4.3.7 tstamp 标签

> [!note] 作用与三个内置属性（必背）
> **基于当前时间在项目中设置几个关于当前日期和时间的属性：**

| 属性 | 格式 |
|---|---|
| **`DSTAMP`** | **形如 `"yyyymmdd"` 的日期** |
| **`TSTAMP`** | **形如 `"hhmm"` 的时间** |
| **`TODAY`** | **形如 `"月份 日期 年份"` 的当前日期** |

```xml
<project name="portal" basedir=".">
<property name="lib.dir" value="lib" />
<tstamp/>
<target name="init">
<echo message="${TODAY}" />
<echo message="${DSTAMP}" />
<echo message="${TSTAMP}" />
</target>
</project>
```

**实际输出（原文给出，真实数值）**：

```
[echo] January 13 2007
[echo] 20070113
[echo] 1321
```

| 输出行 | 对应属性 | 值 |
|---|---|---|
| 1 | **`${TODAY}`** | **January 13 2007** |
| 2 | **`${DSTAMP}`** | **20070113** |
| 3 | **`${TSTAMP}`** | **1321**（13:21） |

**自定义格式（第二种写法）**：

```xml
<tstamp>
<format property="TODAY" pattern="yyyy-MM-dd" locale="cn" />
</tstamp>
<tstamp>
<format property="NOW" pattern="yyyy-MM-dd HH-mm-ss" locale="cn" />
</tstamp>
```

> [!note] `<format>` 的三个属性

| 属性 | 语义 | 示例值 |
|---|---|---|
| **`property`** | **要设置的属性名** | `TODAY` / `NOW` |
| **`pattern`** | **日期格式** | `yyyy-MM-dd` / `yyyy-MM-dd HH-mm-ss` |
| **`locale`** | **地区** | `cn` |

> [!note] 用途
> **自己设定日期和时间的格式，以便你在 Ant 脚本文件中随时使用这些时间属性**（典型用途：**给构建产物加时间戳、生成带日期的版本目录**）。

### Ant 关键任务

> [!abstract] 本部分主线
> Ant 任务参考手册。按原文编号排列：`4.7.x`（Ant / antcall）→ `4.8.x`（available / echo / fail / property / taskdef / chmod / copy / delete / mkdir）→ `4.9.x`（move / touch）→ `5.0.x`（apply / java）→ `12.5.x`（javac / sql）→ `12.6.x`（jar / war / zip / unzip）→ `12.7.x`（replace / mail）→ `12.8.2`（get）→ `12.9.1`（junit）。

### 4.7.8 Ant 任务

> [!note] 作用
> **Ant 任务是从当前运行的 Ant 脚本中运行 Ant 的构建文件。**

```xml
<ANT antfile="[ant文件名]" />
```

> **这句话会运行项目的默认目标。**

| 参数 | 语义 |
|---|---|
| **`antfile`*** | **要运行的 Ant 文件名，默认值是 `build.xml`** |
| **`dir`** | **Ant 文件所在目录。这个文件的根目录在 `project` 标签的 `basedir` 参数中指定** |
| **`target`** | **指定一个要运行的目标，目标的在 ant 文件中** |
| **`output`** | **用来存储 ant 脚本的输出** |

> [!warning] 原文笔误
> 参数名写作 **`anfile*`**（缺 `t`），而示例标签用的是 `antfile`。**按原文保留并标注。**
> 另：示例写成 **`<ANT ...>` 大写**，Ant 标签实际**大小写不敏感**，此处按原文保留。

### 4.7.9 antcall 任务

> [!note] 作用
> **`antcall` 任务会运行一个 Ant 目标。**

```xml
<antcall target="[目标]" />
```

> **所有在该目标所依赖的 Ant 目标也将被执行，然后才开始执行所指定的目标。**

| 参数 | 语义 |
|---|---|
| **`target`*** | **要执行的目标名称** |

**嵌套参数 `param`**：

| 嵌套参数 | 语义 |
|---|---|
| **`param`** | **在目标中的任务运行前所要设置的特性** |
| **`name`** | **要被赋值的特性的名称** |
| **`value`** | **赋给特性的值** |

```xml
<antcall target="xx">
	<param name="xx" value="xx"/>
</antcall>
```

> [!note] `<ant>` vs `<antcall>`（对比，必背）

| | **`<ant>`**（§4.7.8） | **`<antcall>`**（§4.7.9） |
|---|---|---|
| 调用对象 | **另一个构建文件** | **当前构建文件内的一个目标** |
| 关键参数 | `antfile` / `dir` / `target` / `output` | `target` + 嵌套 `param` |
| 依赖执行 | 运行目标所在文件的默认目标（或指定 target） | **先执行该目标依赖的所有目标，再执行目标本身** |

### 4.8.1 available 任务

> [!note] 作用
> **可以用一个 `available` 任务来判断一个文件、类、或者 JVM 的特性是否可用。**
> **如果所判断特性不存在，任务就会把所给出的特性设置成 `false`（默认是 `true`）。**

```xml
<available file="[资源]" property="[特性]" />
```

**参数表（必背）**：

| 参数 | 语义 |
|---|---|
| **`property`*** | **要被赋值的特性名称，在 property 任务中被定义过** |
| **`value`** | **当资源可用时会赋给特性的值。默认是 `true`** |
| **`classname`** | **一个类文件的名称，用来判断该类是否可用** |
| **`classpath`** | **当寻找 `classname` 属性指定的类文件时所用的路径** |
| **`classpathref`** | **作用与 `classpath` 相同，只是这个路径已经以路径元素的形式被定义在一个构建文件中** |
| **`resource`** | **一个 JVM 资源的名称，用来判断该资源是否可用** |

```xml
<!-- 判断类是否可用 -->
<available classname="[类文件]" property="[特性]" />
<!-- 带 classpath -->
<available classname="[类文件]" classpath="[类路径]" property="[特性]"/>
<!-- 带 classpathref（配合已定义的 path） -->
<path id="[特性]">
	<pathelement path="[路径]"/>
</path>
<target...>
	<available classname="[类文件]" classpathref="[路径的特性]" property="[特性]"/>
<target>
```

> [!warning] 原文笔误
> 最后一个示例的结束标签写作 **`<target>`**（应为 **`</target>`**，缺少斜杠）。**按原文保留并标注。**

### 4.8.2 echo 任务

> [!note] 作用
> **`echo` 任务向 Ant 系统的输出或指定文件发送信息。**

```xml
<echo message="test">
</echo>
```

| 参数 | 语义 |
|---|---|
| **`message`*** | **要显示的信息文本** |
| **`file`** | **将信息输出到指定的文件名称** |
| **`append`** | **`true` 表示会添加到由 `file` 元素指定的文件末尾。默认是 `false`** |

### 4.8.3 fail 任务

> [!note] 作用
> **`fail` 任务将停止当前的执行。**

```xml
<fail/>
```

> [!note] 典型用法
> 配合 `available` / 条件性目标：当必需的依赖缺失时**主动让构建失败**，而不是继续执行到一半报莫名错误。

### 4.8.4 property 任务

> [!note] 作用
> **`property` 任务通过给名字赋值来创建特性。**
> **在当前项目外设置的特性不能在当前项目中重新赋值。**

```xml
<property name="[特性]" value="[特性值]" />
```

**参数表（必背）**：

| 参数 | 语义 | 示例 |
|---|---|---|
| **`name` / `value`** | **特性名 / 特性值** | `<property name="[特性]" value="[特性值]" />` |
| **`refid`** | **一个用来指向 `path` 中的 "id" 参数指定的属性名字** | `<property refid="[特性]">` |
| **`file`** | **引用一个外部特性文件** | `<property file="[文件名]">` |
| **`location`** | **以绝对路径的方式引用一个外部特性文件，内容与上面相同** | `<property location="[绝对路径]">` |
| **`enviroment`** | **指定一个访问当前系统特性的前缀** | `<property enviroment="[绝对路径]">` |

> [!warning] 易错点：特性**不可重赋值**
> **在当前项目外设置的特性不能在当前项目中重新赋值** —— 即命令行的 `-Dxxx=yyy` 优先级最高，**构建文件里再 `<property name="xxx">` 也改不动它**。
> 这正是 §4.3.4「`-Dproduction=false` 仍走生产分支」的底层原因。

> [!warning] 原文笔误
> 参数名 **`enviroment`** —— 标准写法为 **`environment`**（缺 `n`）。**按原文保留并标注。**

### 4.8.5 taskdef 任务

> [!note] 作用
> **通过执行 java 类来执行一个用户定制的任务。**

```xml
<taskref name="[任务]" classname="[java类]" />
```

| 参数 | 语义 |
|---|---|
| **`name`*** | **任务名称** |
| **`classname`*** | **类全名** |
| **`classpath`** | **寻找类时所使用的类路径** |

```xml
<taskdef name="[任务]" classname="[java类]" classpath="[类路径]" />
```

> [!warning] 原文笔误（重要）
> 示例第一行写作 **`<taskref ...>`**，而本节标题与第二个示例都是 **`taskdef`**。
> **Ant 中只有 `taskdef`，没有 `taskref`。按原文保留并标注笔误。**

### 4.8.6 chmod 任务

> [!note] 作用
> **`chmod` 任务可以改变 Unix 系统下文档访问权限。**

```xml
<chmod file="文件" perm="访问权限" />
```

| 参数 | 语义 |
|---|---|
| **`file`*** | **要改变的文件或目录** |
| **`dir`** | **指定一个目录，其下所有的文件和目录都要改变** |
| **`perm`** | **目标文件和目录将被设置成该访问权限。读、写和执行** |
| **`defaultexcludes`** | **可被设为 `true` 或 `false`，表示是否使用不包含的默认设置** |
| **`includes`** | **一个用逗号隔开的包含在文件集内的模式列表，所有不包含在列表中的文件都将被排斥在文件集外** |
| **`includesfile`** | **一个保存了文件模式的文件源，所有不包含在列表中的文件都将被排斥在文件集外** |
| **`excludes`** | **一个用逗号隔开的不包含在文件集内的模式列表，所有不包含在列表中的文件都将被包含在文件集外** |
| **`excludesfiles`** | **一个保存了文件模式的文件源，所有不包含在列表中的文件都将被包含在文件集外** |
| **`type`** | **`file`、`dir`、`both`。默认为 `file`。`file` 表示只发送文件名作为系统命令；`dir` 命令发送目录名来决定要运行哪些文件；`both` 命令表示同时使用文件和目录名** |

```xml
<chmod dir="路径" perm="访问权限" />
```

**嵌套参数**：**`fileset`：指定一个文件集合。**

> [!warning] 原文笔误
> 参数名 **`excludesfiles`** —— 标准写法为 **`excludesfile`**（多了一个 `s`）。**按原文保留并标注。**

### 4.8.7 copy 任务

> [!note] 作用
> **创建拷贝并放在指定目录。**

```xml
<copy file="文件名" todir="目录"/>
```

> **如果源文件比目标文件还要老，那么文件拷贝不执行，除非指定了 `overwrite` 参数。**
> **也可以使用这个命令将源文件拷贝成一个不同名字的文件。**

**参数表（必背）**：

| 参数 | 语义 |
|---|---|
| **`file`*** | **源文件/文件夹名称** |
| **`todir`*** | **目标目录名称** |
| **`tofile`** | **目标文件名** |
| **`overwrite`** | **当被设置成 `yes` 时，目标文件会被无条件覆盖。默认为 `no`** |
| **`filtering`** | **设置为 `yes` 时，标记过滤器会被打开** |
| **`flatten`** | **设置为 `yes` 时，目标文件与源文件名称被认为是一致的，同时忽略目录结构、就好像目录树被展开。默认为 `no`** |
| **`includeEmptyDirs`** | **设置为 `no`，文件集中的空目录不会被创建到目标上去。默认是 `yes`** |
| **`preservelastmodifed`** | **设置为 `yes`，参数可以使目标文件和源文件有相同创建日期** |

**嵌套参数**：**`fileset`：指定一个文件集合。**

> [!warning] 易错点：`copy` 默认按**时间戳**跳过
> **源文件比目标文件老 → 不拷贝**。想强制覆盖必须 `overwrite="yes"`。
> `filtering="yes"`（§4.3.5）与 `flatten="yes"` 是 `copy` 最常用的两个进阶开关。

> [!warning] 原文笔误
> **`preservelastmodifed`** —— 标准写法为 **`preservelastmodified`**（缺 `i`）。**按原文保留并标注。**

### 4.8.8 delete 任务

> [!note] 作用
> **`delete` 任务可以把一个文件或一个文件结构从目录中删除。**

```xml
<delete file="/lib/foo.jar"/>
```

> **如果文件或目录不存在，`delete` 任务将会中断，除非 `quiet` 参数设置为 `true`。**

| 参数 | 语义 |
|---|---|
| **`file`*** | **要删除的文件名称** |
| **`dir`** | **要删除的目录名称** |
| **`verbose`** | **当此参数被设置成 `false` 时，删除的文件不会在执行时显示出来。默认为 `true`** |
| **`quiet`** | **当设为 `true`，即使文件不存在，构建过程也不会失败。那些指出文件或目录不存在的消息也会被忽略。默认值是 `false`** |
| **`includeEmptyDirs`** | **此参数设置为 `true`，并且使用文件集时，表示空目录也会被删除。默认为 `false`** |

```xml
<delete dir=".../foo" />
```

**嵌套参数**：**`fileset`：指定一个文件集**；**`mapper`**。

> [!warning] 易错点：删不存在的目录会构建失败
> 默认 `quiet=false` → **文件或目录不存在就中断构建**。
> **`clean` 目标里通常应设 `quiet="true"`**（或配合 `failonerror="false"`），否则首次构建（目录还没建过）就会红。

### 4.8.9 mkdir 任务

> [!note] 作用
> **`mkdir` 任务可以创建一个目录结构，或者在需要时添加目录。**

```xml
<mkdir dir="[目录]"/>
```

| 参数 | 语义 |
|---|---|
| **`dir`*** | **要创建的目录名称** |

> [!note] 幂等性
> **`mkdir` 会按需创建整条路径，已存在则不报错** —— 这是它可以安全地放在 `prepare`/`init` 目标里的原因。

### 4.9.0 move 任务

> [!note] 作用
> **`move` 任务能够删除源文件或者单个目录，同时在一个新的地方创建一个拷贝。**

```xml
<move file="[文件]" todir="[目录]" />
```

> **将 `fileset` 参数和 `move` 任务同时使用能够让你成批的移动文件和目录。这个命令也能将源文件以不同的名称移到目的地。**

| 参数 | 语义 |
|---|---|
| **`file`*** | **要移动的源文件** |
| **`tofile`** | **移动后文件名称** |
| **`todir`*** | **目标目录** |
| **`overwrite`** | **设为 `yes` 时，尽管源文件比目标文件老，目标文件也会被覆盖。默认为 `no`** |
| **`filtering`** | **设置为 `true`，过滤器打开。默认为 `off`** |
| **`includeEmptyDirs`** | **此参数设置为 `no`，文件集中空目录不会移动。默认为 `yes`** |

```xml
<move file="[文件]" tofile="[new文件]" todir="[目录]" />
```

**嵌套参数**：**`fileset`：指定一个文件集**；**`mapper`**。

### 4.9.1 touch 任务

> [!note] 作用
> **如果没有特别指定了一个时间，那么 `touch` 任务能够把文件的修改时间改为当前的时间。**
> **如果文件不存在，那么就创建一个新文件。**

```xml
<touch file="文件"/>
```

| 参数 | 语义 |
|---|---|
| **`file`*** | **要操作或创建的文件名称** |
| **`millis`** | **从 1970 年 1 月算起的时间，此时间将作为文件的修改时间** |
| **`datatime`** | **以 `"MM/DD/YYYY HH:MM AM"` 形式指定的修改时间** |

```xml
<touch file="[文件]" datetime="01/01/2000 12:00 am"/>
```

> [!warning] 原文笔误（同一参数两种拼法）
> 参数表写 **`datatime`**，示例写 **`datetime`**。**按原文保留并标注不一致**（正确为 `datetime`）。

### 5.0.0 执行外部任务

> [!note] 作用
> **能够激活其他程序或脚本。**

#### 5.0.1 apply 任务

> [!note] 作用与原理
> **`apply`、`exec` 和 `execon` 任务都类似。**
> **`apply` 在运行程序的同时使用文件集合映射。**
> **文件集定义了一组文件，可以作为一个整体被可执行的程序访问。**
> **而映射提供一种避免不必要的程序被运行的功能 —— 这是通过不断检查比较源文件和目标文件的时间和日期来实现的。**

```xml
<apply executable="[命令]" dest="[路径]" />
```

**参数表（必背）**：

| 参数 | 语义 |
|---|---|
| **`executable`*** | **可执行的文件名字** |
| **`dest`*** | **包含目标文件的目录** |
| **`dir`** | **系统命令的工作目录** |
| **`os`** | **该命令能够运行的操作系统列表** |
| **`output`** | **一个用来存储命令输出的文件** |
| **`timeout`** | **一个以毫秒为单位的时间间隔，在这段时间后运行将被中断** |
| **`failoneerror`** | **当程序返回一个非 0 值，构建失败** |
| **`parallel`** | **被设为 `true`，文件将被当做参数追加，而不是作为另外单独执行的文件。默认是 `false`** |
| **`type`** | **可以是 `file`、`dir`、`both`。默认为 `file`。当为 `file` 表示只发送文件名作为系统命令；`dir` 命令发送目录名决定要运行哪些文件；`both` 是所有** |

**嵌套参数（必背）**：

| 嵌套参数 | 语义 |
|---|---|
| **`fileset`** | **文件集合** |
| **`arg`** | **命名的命名参数** |
| **`srcfile`** | **一些特殊情况，有些参数在文件名前有些在后，参数位置通过 `srcfile` 分隔** |
| **`targetfile`** | **用这个参数使用 `apply` 任务的 `dest` 参数可以指出哪些文件是用来当做目标的。就像 `srcfile` 参数一样。用来确定目标文件在命令行参数中的位置** |
| **`env`** | **运行时可用的值**（嵌套：`key` / `value` / `path` / `file`） |

```xml
<apply executable="[xx]">
	<arg value="xx"/>
	<srcfile/>
	<arg value="xx"/>
</apply>
```

**完整实战示例：批量压缩 CSS/JS（原文原样保留）**：

```xml
// ant的批处理任务
<apply executable="java"  
               dest="目的地"  
               failonerror="true"  
               parallel="并行执行">  
	<fileset dir="css源地址" includes="**/*.css"/>  
		<arg line="-jar"/>  
		<arg path="yuicompressor.jar"/>  
		<arg line="--charset ${charset}"/>  
		<srcfile/>      
		<arg line="-o"/>  
		<targetfile/>  
	<mapper type="regexp" from="^(.*)\.(css|js)$" to="\1-min.\2"/>  
</apply>  
```

> [!note] 原文对该例的解读（必背）
> **用 fileset 的每个文件替换掉 `srcfile`，并且经过 mapper 转换后，用转换后包含完整路径的文件名替换掉 `targetfile`，达到了对文件集合中的每个文件逐一执行 `yuicompressor` 的目的。**

```
fileset 中每个文件
   → 替换 <srcfile/> 的位置
      → 经 <mapper type="regexp" from="^(.*)\.(css|js)$" to="\1-min.\2"/> 转换
         → 转换后的完整路径替换 <targetfile/> 的位置
```

| 要素 | 值 |
|---|---|
| **可执行文件** | **java** |
| **使用的 jar** | **`yuicompressor.jar`** |
| **mapper 规则** | **`^(.*)\.(css|js)$` → `\1-min.\2`**（`a.css` → `a-min.css`） |

> [!warning] 原文笔误
> 参数表写 **`failoneerror`**，示例写 **`failonerror`**。**按原文保留并标注不一致**（Ant 标准为 `failonerror`）。

#### 5.0.2 java 任务

> [!note] 作用
> **用来执行一个 java 类。**

```xml
<java classname="java类"/>
```

**参数表（必背）**：

| 参数 | 语义 |
|---|---|
| **`classname`*** | **要执行的 java 类** |
| **`classpath`** | **执行 java 程序时所用的类路径** |
| **`classpathref`** | （引用已定义的 path） |
| **`fork`** | **`yes` 或 `no`。`yes` 是一个新的 JVM 被实例化用来执行，默认 `yes`** |
| **`jvm`** | **与 `fork` 一起使用。激活 java 编译器。默认为 `"java"`** |
| **`jvmargs`** | **与 `fork` 一起使用。指定激活 JVM 时要传递的参数** |
| **`maxmemory`** | **与 `fork` 一起使用。指定分配给 JVM 的最大内存** |
| **`failonerror`** | **当 `fork` 为 `yes` 时有效，当它为 `true` 时，表示如果命令返回非零值就停止构建** |
| **`dir`** | **与 `fork` 参数一起使用。指定 JVM 工作目录** |
| **`output`** | **指定一个用于接收 JVM 的输出** |

**嵌套参数**：**`arg`**（java 程序的命令行参数）、**`jvmarg`**（JVM 的命令行参数）、**`sysproperty`**（嵌套 `key` / `value` / `path` / `file`）、**`classpath`**。

> [!warning] 易错点：`fork` 是多个参数的前置条件
> **`jvm` / `jvmargs` / `maxmemory` / `dir` / `failonerror` 都要求 `fork="yes"` 才生效。**
> 其中 **`fork` 默认值是 `yes`**（与 `javac` 的 `fork` 默认 `no` 相反，见 §12.5.5）。

### 12.5.5 javac 任务

> [!note] 作用
> **这个命令用于编译 java 源代码，与 ANT 运行时所处的 JVM 相同。**

```xml
<javac srcdir="目录" />
```

**参数表（必背）**：

| 参数 | 语义 |
|---|---|
| **`srcdir`*** | **java 包所在目录** |
| **`destdir`** | **编译后类文件所在目录** |
| **`includes`** | **必须包括的文件模式的列表，以逗号或空格分隔。如果忽略，将包括所有文件** |
| **`includesfile`** | **指定一个包含很多 include 的文件，同样可以用通配符来指定** |
| **`excludes`** | **必须排除的文件模式的列表，以逗号或空格分隔。如果忽略，将不会排除任何文件（默认排除的文件除外）** |
| **`excludesfile`** | **指定一个包含很多 exclude 的文件，同样可以用通配符来指定** |
| **`classpath`** | **类路径** |
| **`extdirs`** | **扩展文件的路径** |
| **`encoding`** | **源文件编码方式** |
| **`debug`** | **当被设为 `on` 时，编译器产生的调试信息可以输出，默认 `off`** |
| **`optimize`** | **当设置 `on` 时，编译器优化编译过程，默认 `off`** |
| **`target`** | **根据特定的 vm 版本生成 class 文件** |
| **`verbose`** | **要求编译器输出详细信息，默认 `no`** |
| **`includeAntRuntime`** | **指出是否应在类路径中包括 Ant 运行时程序库，默认为 `yes`** |
| **`includeJavaRuntime`** | **指出是否应在类路径中包括来自执行 VM 的默认运行时程序库，默认为 `no`** |
| **`failonerror`** | **Ant 任务在出现编译错误的情况下是否继续执行，默认值为 `True`，这意味着即使遇到错误也要继续执行** |
| **`fork`** | **是否执行外部的 javac，默认 `no`** |
| **`executable`** | **当 `fork="yes"` 时，所执行的 javac 的完整路径。默认的是当前跑 ant 的 java 版本，`fork="no"` 就忽略** |

**嵌套参数**：**`fileset`**（指定一个文件集合）、**`src`**（与 `srcdir` 相同）、**`classpath`**。

**指定特定 JDK 编译（原文示例原样保留）**：

```xml
<javac srcdir="${src}"
destdir="${build}"
fork="yes"
executable="/opt/java/jdk1.1/bin/javac"
compiler="javac1.1"/>
```

| 参数 | 值 |
|---|---|
| **`fork`** | **`yes`** |
| **`executable`** | **`/opt/java/jdk1.1/bin/javac`** |
| **`compiler`** | **`javac1.1`** |

> [!warning] 易错点：`failonerror` 的表述（原文措辞需注意）
> 原文：**"默认值为 True，这意味着即使遇到错误也要继续执行"**。
> 按字面理解，`failonerror=True` 通常应表示"遇错即失败"。**原文此处表述含混（"默认 True" 与"即使遇到错误也要继续执行"在语义上相悖），如实标注，不代为修正。**
> 实践建议：**明确写出 `failonerror` 的值**，不要依赖默认。

> [!note] `includeAntRuntime` / `includeJavaRuntime` 的默认值相反
> | 参数 | 默认值 |
> |---|---|
> | **`includeAntRuntime`** | **`yes`** |
> | **`includeJavaRuntime`** | **`no`** |

### 12.5.6 sql 任务

> [!note] 作用
> **使用它可以通过 JDBC 执行语句。**

```xml
<sql driver="[java类]" 
     url="数据库地址"
	 userid="用户名"
	 password="密码"
	 src="文件"/>
```

**不带 `src` 的写法（直接内联 SQL）**：

```xml
<sql driver="[java类]" 
     url="数据库地址"
	 userid="用户名"
	 password="密码">
select * from foo 
insert into foo  values (1,2,3)
</sql>	 
```

**参数表（必背）**：

| 参数 | 语义 |
|---|---|
| **`src`** | **包含有 sql 语句，其中语句用分号分割，而注释使用双斜杠 `//` 或破折号 `——`** |
| **`autocommit`** | **当此参数被设置成 `"true"` 时，事务将在执行完成后提交。默认值是 `false`** |
| **`print`** | **当设为 `true`，将显示 sql 语句所返回的输出。默认是 `false`** |
| **`showheaders`** | **当设置为 `false`，列头将隐去。默认是 `true`** |
| **`output`** | **指定文件保存系统的输出信息，默认是 `"System.out"`** |
| **`classpath`** | **装入驱动程序的类路径** |
| **`onerror`** | **可选值 `"continue"`、`"stop"`、`"abort"` 之一。用于 Ant 如何处理错误** |

**`onerror` 三选一（必背）**：

| 值 | 行为 |
|---|---|
| **`continue`** | **显示错误，但执行不停止** |
| **`stop`** | **终止 Ant 的执行，并进行事务处理** |
| **`abort`** | **终止 Ant 的执行，不做事务处理** |

**嵌套参数**：**`transaction`**（用同一连接执行几个命令）、**`src`**、**`classpath`**。

### 12.6 文件库任务

> [!note] 作用
> **用于将类和其他文件打包，并将其并入库文件中。如 JAR 和 WAR。**

#### 12.6.1 jar 任务

> [!note] 作用
> **`jar` 任务用于创建一个 java 类型的 JAR 文件。**

```xml
<jar jarfile="[jar文件]" basedir="[目录]" />
```

| 参数 | 语义 |
|---|---|
| **`jarfile`*** | **要创建的 JAR 文件名称** |
| **`basedir`** | **递归生成 JAR 文件的目录** |
| **`compress`** | **`true` 或 `false`。当设为 `false` 时，不使用压缩。默认 `true`** |
| **`includes`** | **必须包括的文件模式的列表，以逗号或空格分隔。如果忽略，将包括所有文件** |
| **`includesfile`** | **指定一个包含很多 include 的文件，同样可以用通配符来指定** |
| **`excludes`** | **必须排除的文件模式的列表，以逗号或空格分隔。如果忽略，将不会排除任何文件（默认排除的文件除外）** |
| **`excludesfile`** | **指定一个包含很多 exclude 的文件，同样可以用通配符来指定** |
| **`defaultexcludes`** | **`yes` 或 `no`，`yes` 使默认的不包含项起作用。默认值为 `no`** |

#### 12.6.2 war 任务

> [!note] 作用
> **`war` 任务用来创建一个 java 的 WAR 文件。**

```xml
<war warfile="[文件名]" webxml="[文件名]" />
	<fileset dir="[路径]" />
		<lib dir="[路径]">
		</lib>
	</fileset>
</war>
```

| 参数 | 语义 |
|---|---|
| **`warfile`** | **要创建的 war 文件名** |
| **`webxml`** | **指定 `web.xml` 文件为 WAR 文件的配置描述文件** |
| **`basedir`** | **指定一个目录，其中包含要被放进 WAR 包内的文件。默认为项目定义中的根目录** |
| **`compress`** | **`true` 或 `false`。当设为 `false` 时，不使用压缩。默认 `true`** |
| **`includes` / `includesfile` / `excludes` / `excludesfile` / `defaultexcludes`** | 同 `jar` 任务 |

**嵌套参数（必背）**：

| 嵌套参数 | 语义 |
|---|---|
| **`lib`** | **指定要进入 WAR 的 `WEB-INF/lib` 目录的文件。Lib 目录下所有的文件在 Web 程序运行时都变的可用** |
| **`fileset`** | **指定一个文件集合** |
| **`classes`** | **指定要进入 WAR 的 `WEB-INF/Classes` 目录的文件。Classes 下所有文件为已编译的 Web 应用程序文件** |
| **`webinf`** | **指定要进入 WAR 的 `WEB-INF` 目录的文件**（嵌套 `fileset`） |

#### 12.6.3 zip 任务

> [!note] 作用
> **`zip` 任务用来创建一个 Zip 类型的压缩文件。**

```xml
<zip zipFile="[文件]" basedir="[路径]"/>
```

| 参数 | 语义 |
|---|---|
| **`zipfile`*** | **要创建的 Zip 文件名称** |
| **`basedir`** | **指定一个目录，其中包含有要被放进 Zip 包内的文件。默认值为项目中定义的根目录** |
| **`compress`** / **`includes`** / **`includesfile`** / **`excludes`** / **`excludesfile`** / **`defaultexcludes`** | 同 `jar` 任务 |

**嵌套参数**：**`fileset`：指定一个文件集合。**

> [!warning] 原文笔误
> 示例标签写作 **`zipFile`**（大写 F），参数表写作 **`zipfile`**。**XML 属性名大小写敏感，按原文保留并标注不一致**（Ant 标准属性为 `zipfile`）。

#### 12.6.4 unjar、unzip 和 unwar 任务

> [!note] 作用
> **`unzip` 任务可以展开 Zip 类型的压缩包，同时也适用于 WAR 和 JAR 文件。**

```xml
<unzip src="[文件名]" dest="[目录]" />
```

| 参数 | 语义 |
|---|---|
| **`src`** | **指定要展开的文件包** |
| **`dest`** | **指定一个目录，包内文件将被展开到这个目录中** |

### 12.7 文件读写和控制

#### 12.7.1 replace 任务

> [!note] 作用
> **可以在一个文本文件中寻找并替换字符串。**

```xml
<replace file="[文件名]" token="[替换值]" />
```

| 参数 | 语义 |
|---|---|
| **`file`*** | **指定要进行替换的文件** |
| **`dir`** | **指定进行替换的文件所在目录** |
| **`token`*** | **指定文件中要被替换的字符串文件** |
| **`value`** | **用来替换标记的值。默认是空字符串** |
| **`propertyFile`** | **一个每行含有"名称/值"对的文件。这个文件提供给嵌套参数中的 `replacefilter` 参数使用，其作用使用来同时进行多字符串替换** |
| **`includes` / `includesfile` / `excludes` / `excludesfile` / `defaultexcludes`** | 同前 |

**完整示例（原文原样保留）**：

```xml
<replace dir="../test" value="foo@126.com" includes="**/*.template" token="@emailAddress"/>
<replace dir="../test" value="foo@126.com" includes="**/*.template" propertyFile="../test/p/mail.properties"/>
	<replacefilter token="$project.name$"/>
	<replacefilter token="$mail.link$" value="www.baidu.com"/>
	<replacefilter token="$build.time$" property="build.time"/>
</replace>
```

**嵌套参数 `replacefilter`（必背）**：

| 嵌套参数 | 语义 |
|---|---|
| **`token`** | **指定一段用来被替换的文本** |
| **`value`** | **用来替换标记的文件。默认是空字符串** |
| **`property`** | **通过特性指定的替换被替换文本的文本** |

> [!note] 两种替换模式
> 1. **单值替换**：`<replace ... token="@emailAddress" value="foo@126.com"/>` —— 一个 token 换一个值
> 2. **多值替换**：`<replace ... propertyFile="...">` + 多个 `<replacefilter>` —— **一次替换多个 token**（`$project.name$` / `$mail.link$` / `$build.time$`）

> [!warning] 原文瑕疵
> 第二行 `<replace ...>` 标签**未自闭合**（以 `>` 结尾而非 `/>`），其内嵌的 `<replacefilter>` 才是它的子元素。
> 但**第一行是独立自闭合的**。**按原文保留，标注两行关系需自行解读。**

#### 12.7.2 mail 任务

> [!note] 作用
> **发送基于 STMP 协议的电子邮件。**

```xml
<mail from="foo" tolist="bla" subject="无法编译" files="error.log" />
```

| 参数 | 语义 |
|---|---|
| **`from`** | **发送者电子邮件** |
| **`toList`** | **接收者电子邮件，如有多个用逗号隔开** |
| **`message`** | **电子邮件的正文部分** |
| **`files`** | **包含邮件正文的文件列表** |
| **`mailhost`** | **邮件服务器的主机名称** |
| **`subject`** | **指定电子邮件的主题** |

> [!warning] 原文笔误
> 1. 协议写作 **STMP** —— 标准写法为 **SMTP**（字母顺序错乱）。
> 2. 示例用 **`tolist`**，参数表写 **`toList`**。**按原文保留并标注不一致。**

> [!tip] 典型用途
> **构建失败时自动发邮件通知**（`subject="无法编译"` + `files="error.log"`）——这是早期 CI 的常见做法。

### 12.8.2 get 任务

> [!note] 作用
> **`get` 任务可以从一个 URL 下载一个文件。**

| 参数 | 语义 |
|---|---|
| **`src`*** | **指定要下载文件的 URL** |
| **`dest`*** | **所下载文件保存的名称和位置** |
| **`verbose`** | **`on` 或 `off`。当设为 `on` 时，消息被禁用** |
| **`ignorerrors`** | **`true` 或 `false`。当设为 `true` 时，遇到错误，构建过程不会失败** |
| **`usetimestamp`** | **布尔值，可取 `"true"` 或 `"false"`。当为 `true` 时，系统将比较文件的时间和日期，只有当文件比 `dest` 参数指定的文件新时才会被下载** |

> [!warning] 原文笔误
> **`ignorerrors`** —— 应为 **`ignoreerrors`**（缺 `e`）。**按原文保留并标注。**

> [!note] `usetimestamp` 的价值
> 相当于**增量下载**：本地已存在且比远端新 → 跳过。**与 `copy` 的时间戳跳过机制同源。**

### 12.9.1 junit 任务

> [!note] 作用
> **`junit` 任务的功能是运行在 JUnit 的测试框架开发的单元测试。**

**参数表（必背）**：

| 参数 | 语义 |
|---|---|
| **`printsummary`** | **当 `on` 时，每个测试显示一行统计信息** |
| **`fork`** | **当 `on` 时，测试将在不同于 Ant 所运行的 JVM 上运行** |
| **`haltonerror`** | **当 `on` 时，如果测试失败，构建就失败** |
| **`haltonfailure`** | **当 `on` 时，测试未通过，构建就失败** |
| **`timeout`** | **如果某个测试在给定时间内还没结束，就终止它。毫秒为单位** |
| **`maxmemory`** | **指定分配给 JVM 的最大内存** |
| **`jvm`** | **用来激活新的 JVM 的命令，默认是 `java`** |
| **`dir`** | **指定新的 JVM 运行目录** |

**嵌套参数（必背）**：

| 嵌套参数 | 语义 |
|---|---|
| **`classpath`** | **允许任务更加有效的使用路径和类路径** |
| **`jvmarg`** | **允许特性传递到新的 JVM 中**：`<jvmarg value="-Dfoo=baz" />` |
| **`sysproperty`** | **允许测试类运行时使用的特性**：`<sysproperty key="foo" value="bla" />` |
| **`formatter`** | **指定测试结果输出格式**（见下表） |
| **`test`** | **运行单个的 JUnit 测试**（`name` / `todir` / `outfile`） |
| **`batchtest`** | **在一个嵌套文件集上运行多个 JUnit 测试** |

**`formatter` 的属性（必背）**：

| 属性 | 语义 |
|---|---|
| **`type`** | **`xml`、`plain`。`"plain"` 输出一个文本文件；`"xml"` 输出 XML 文件** |
| **`classname`** | **指定用户自己的格式化类的名称** |
| **`usefile`** | **当为 `false` 时，输出不会保存在文件** |

**`test` 的属性**：

| 属性 | 语义 |
|---|---|
| **`name`** | **要运行的测试类的名称** |
| **`todir`** | **写入报表文件的目录** |
| **`outfile`** | **指定报表文件的名称** |

> [!note] `fork` 的意义（联系 §5.0.2）
> **`fork="on"` 让测试跑在独立的 JVM 上** —— 好处：① 可用 `maxmemory` / `jvm` 单独配置；② 测试崩溃不会拖垮 Ant 自身；③ 隔离 classpath。
> 代价：**启动新 JVM 有开销**。

> [!question] 自测（Ant 任务手册）
> 1. `<ant>` 与 `<antcall>` 的区别？
> 2. `available` 判断资源不存在时，特性被设成什么？
> 3. `copy` 在什么情况下会跳过拷贝？如何强制覆盖？
> 4. `delete` 遇到不存在的目录，默认会怎样？怎么让它不失败？
> 5. `javac` 的 `includeAntRuntime` / `includeJavaRuntime` / `fork` 默认值分别是什么？
> 6. `sql` 的 `onerror` 三个取值的行为差异？
> 7. `war` 的 `lib` / `classes` / `webinf` 分别对应 WEB-INF 下哪个目录？
> 8. `junit` 任务的 `fork` 有什么用？`formatter` 的 `type` 有哪两种？
> 9. `apply` 是怎么做到"对文件集合逐个执行外部程序"的？（srcfile / mapper / targetfile）

---

## 第二部分 JUnit 与 Ant 整合

### 第 7 章 JUnit 与 Ant 整合

> [!abstract] 本章主线
> **Ant 能把构建、部署、测试串成一条自动化流水线**；本章给出**整合所需 JAR** 与**一份完整的 buildfile**（编译 → 跑 JUnit → 生成 XML/HTML 报告）。

> [!note] 三条要点
> 1. **Ant 能够将构建、部署以及测试的过程自动化。Ant 有好几个标签支持 JUnit。**
> 2. **为了整合，需要使用 XSLT 提供的 JAR 文件 `optional.jar`。**
>    **并且需要将 JUnit 的 JAR 文件以及 `optional` 复制到 Ant 的 Classpath 中。**
>    **最简单的放入 classpath 的方法是将它们放入 `ANT_HOME/lib` 文件夹下。**
> 3. **使用下面的 Ant 构建文件，它就放在 `ANT_HOME` 下。**

**整合所需 JAR（必背）**：

| JAR | 作用 |
|---|---|
| **JUnit 的 JAR** | JUnit 测试框架本身 |
| **`optional.jar`**（由 XSLT 提供） | **`junit` 任务标签的解析在此 JAR 中** |

> [!note] 放置位置
> **最简单的放入 classpath 的方法是将它们放入 `ANT_HOME/lib` 文件夹下。**

**完整构建文件（原文代码原样保留）**：

```xml
<project name="junitSample" default="test">
	<target name="init">
		<!-- 用于保存输出目录 -->
		<property name="outdir" value="/tmp/junitSample" />
	</target>
	
	<!-- 建立输出目录 -->
	<target name="prepare" depends="init">
		<mkdir dir="${outdir}"/>
	</target>
	
	<!-- 编译junit的源代码并将结果放在输出目录中 -->
	<target name="compile" depends="prepare">
		<javac srcdir="." destdir="${outdir}" classpath="junit.jar"/>
	</target>
	
	<target name="test" depends="comiple">
		<!-- junit任务标签的解析在optional.jar中 -->
		<junit printsummary="true">
			<!-- 
				用于列出详细报告
				1、可以将plain修改为xml，则测试结果输出为xml格式。同时需要将
				usefile修改为true(或直接移除usefile这个属性)，构建后会在当前
				目录建立一个TEST-junit.samples.AllTests.xml，其中有测试的详细
				报告
			-->
			<formatter type="plain" usefile="false"/>
			
			<!-- 定义准备执行的测试案例的名称 -->
			<test name="junit.sample.AllTests"/>
			
			<!-- 定义之前编译的junit源码所在位置 -->
			<classpath>
				<pathelement location="${outdir}" />
			</classpath>
		</junit>
		
		<!-- 它利用XSLT将xml转换为HTML文件-->
		<junitreport todir="./reports">
			<fileset dir=".">
				<include name="TEST-*.xml"/>
			</fileset>
			<report foramt="frames" todir="./report/html"/>
		</junitreport>		
	</target>
</project>
```

**执行流程（按 target 依赖链）**：

```
test（默认目标）
  └── compile
        └── prepare
              └── init（定义 outdir = /tmp/junitSample）
                    ↓
              mkdir ${outdir}
                    ↓
        javac（srcdir=".", destdir="${outdir}", classpath="junit.jar"）
                    ↓
  junit（printsummary="true"）
        ├── <formatter type="plain" usefile="false"/>   输出详细报告到控制台
        ├── <test name="junit.sample.AllTests"/>        指定要跑的测试类
        └── <classpath><pathelement location="${outdir}"/></classpath>
                    ↓
  junitreport（todir="./reports"）
        ├── <fileset dir="."><include name="TEST-*.xml"/></fileset>
        └── <report format="frames" todir="./report/html"/>
```

**四个 target 的职责（必背）**：

| target | 依赖 | 职责 |
|---|---|---|
| **`init`** | — | **定义输出目录特性 `outdir` = `/tmp/junitSample`** |
| **`prepare`** | `init` | **建立输出目录 `<mkdir dir="${outdir}"/>`** |
| **`compile`** | `prepare` | **编译 JUnit 源代码，结果放入输出目录** |
| **`test`** | `compile` | **跑 `<junit>` + 生成报告 `<junitreport>`** |

> [!note] `formatter` 的两种输出模式（考点）

| 配置 | 效果 |
|---|---|
| **`<formatter type="plain" usefile="false"/>`** | **输出纯文本报告到控制台（不落文件）** |
| **`<formatter type="xml" usefile="true"/>`**（或移除 `usefile`） | **测试结果输出为 XML 格式**；**构建后会在当前目录建立 `TEST-junit.samples.AllTests.xml`，其中有测试的详细报告** |

> [!note] `junitreport` 的作用
> **它利用 XSLT 将 xml 转换为 HTML 文件。**

| 元素 | 属性 | 语义 |
|---|---|---|
| **`<junitreport>`** | **`todir="./reports"`** | 报告输出目录 |
| **`<fileset>`** | **`dir="."` + `<include name="TEST-*.xml"/>`** | **收集所有 `TEST-*.xml` 结果文件** |
| **`<report>`** | **`format="frames"`、`todir="./report/html"`** | **生成带框架（frames）的 HTML 报告** |

> [!warning] 原文笔误（如实标注，3 处）
> 1. **`<target name="test" depends="comiple">`** —— 应为 **`compile`**（`comiple` 拼写错乱）。**这会导致构建找不到 `comiple` 目标而直接失败。**（与 §4.3.1 的 `default="comiple"` 是同一类笔误）
> 2. **`<report foramt="frames" ...>`** —— 应为 **`format`**（`foramt` 字母顺序错乱）。
> 3. `<test name="junit.sample.AllTests"/>` 与注释里的 `TEST-junit.samples.AllTests.xml` **包名不一致**（`sample` vs `samples`）。**原文前后不一致，按原文保留并标注。**

> [!info] 图表索引
> 本章无图。核心结论：**JUnit 与 Ant 整合 = 把测试变成构建的一个 target，测试结果经 `formatter` 落 XML、再经 `junitreport`(XSLT) 转 HTML，从而实现"每次构建自动生成可浏览的测试报告"。**

> [!question] 自测
> 1. 整合 JUnit 与 Ant 需要哪两个 JAR？放在哪？
> 2. `optional.jar` 的作用是什么？
> 3. `formatter` 的 `plain` 与 `xml` 各有什么效果？`usefile` 的作用？
> 4. `junitreport` 用什么技术把 XML 转成 HTML？输出目录是？

---

## 第三部分 使用 Cactus 做容器内测试

> [!abstract] 本部分主线
> **测试层次定位（mock / Cactus / HttpUnit）→ Cactus 工作原理（redirectors + 双实例）→ 服务端/客户端安装 → `ServletTestCase` 六阶段生命周期 → `beginXxx` / 隐含对象 / `setUp` / `testXxx` / `endXxx` → Filter 测试 → JSP 与自定义标签测试。**

### 第 8 章 使用 Cactus 做容器内测试

> [!note] 正确的测试方法（三层，必背）
> **包括 mock 的逻辑验证范围、Cactus 的整合测试和使用诸如 HttpUnit 之类代码框架的功能性测试。**
> **Cactus 用于一个与部署容器交互的冒烟测试。**

> [!note] Cactus 的工作机制（必背）
> **Cactus 通过提供一些名为 "redirectors（转向器）" 的对象进行工作，这些对象作为容器的入口点。**
> **这些转向器的执行容器内的 Cactus 测试案例，并提供诸如 `HttpServletRequest`、`PageContext` 和 `FilterChain` 对象的访问代理。**

| 概念 | 说明 |
|---|---|
| **redirectors（转向器）** | **容器的入口点**；执行容器内的 Cactus 测试案例 |
| **提供的代理对象** | **`HttpServletRequest`、`PageContext`、`FilterChain`** 等 |

#### 8.0 Cactus 与 HttpUnit 的定位差异（必背）

> [!note] 原文对比
> **Cactus 更适面向单元，被设计用来测试指定类和方法的行为动作的；而 HttpUnit 是设计用来检测对指定服务器中资源的请求。**
>
> 原文例子：
> - **一个 Cactus 测试定位于 `HelloWorldServlet` 的行为**
> - **一个 HttpUnit 测试定位于 `http://localhost/hello/HelloWorldServlet` 路径** —— **这个路径可以调用某些 filter 或允许访问 `HelloWorldServlet` 前验证用户过程等。Cactus 只是测试这个过程中的一部分。**
>
> **有时候它们的区分也不是很明显** —— **比如一个简单的 servlet 可能独立负责向相应中填充一些数据。这种情况下，Cactus 和 HttpUnit 功能一致。**

| | **Cactus** | **HttpUnit** |
|---|---|---|
| 定位 | **更面向单元** | **检测对指定服务器中资源的请求** |
| 测试对象 | **指定类和方法的行为动作**（如 `HelloWorldServlet` 类本身） | **某个 URL 路径**（如 `http://localhost/hello/HelloWorldServlet`） |
| 覆盖范围 | **只测试整个请求处理过程中的一部分** | **覆盖 filter、鉴权等完整链路** |
| 重叠场景 | **简单 servlet（独立填充响应数据）时，二者功能一致** | 同左 |

> [!warning] 原文笔误
> 本节多处写作 **`HlloWorldServlet`**（缺 `e`）、**`Cacuts`**（字母顺序错乱）。**按原文保留并标注。**
> 另：**"更适面向单元"** 应为 **"更适合面向单元"**（缺"合"）。**按原文保留。**

### 8.4 安装 Cactus

> [!note] 两个安装位置（必背）
> **包括两个地方：**
> 1. **客户端**：**组织请求并发送到 Web 容器**
> 2. **服务器端**：**测试实际执行的地方**

| 端 | 职责 |
|---|---|
| **客户端** | **组织请求并发送到 Web 容器** |
| **服务器端** | **测试实际执行的地方** |

#### 8.4.1 服务器端安装

> [!note] 四个步骤（必背）
>
> | # | 步骤 |
> |---|---|
> | ① | **将 Cactus 类库添加到服务器类路径中（即 `WEB-INF/lib` 目录下）** |
> | ② | **将测试类放在服务器的类路径中，使用 ant 保证测试类最新** |
> | ③ | **将被测试的类放在服务器的类路径中** |
> | ④ | **映射 URL 到各种 Cactus 转向器。即在 `web.xml` 中增加映射** |

**完整 `web.xml` 配置（原文代码原样保留）**：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://java.sun.com/xml/ns/javaee" xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd" id="WebApp_ID" version="2.5">
 <!-- Servlet Redirector for Cactus -->
 <servlet>
    <servlet-name>ServletRedirector</servlet-name>
    <servlet-class>org.apache.cactus.server.ServletTestRedirector</servlet-class>
 </servlet>
 
 <servlet-mapping>
    <servlet-name>ServletRedirector</servlet-name>
    <url-pattern>/ServletRedirector</url-pattern>
 </servlet-mapping>
 
 <!-- FilterRedirector for Cactus -->
 <filter>
    <filter-name>FilterRedirector</filter-name>
    <filter-class>org.apache.cactus.server.FilterTestRedirector</filter-class>
 </filter>
 
 <filter-mapping>
    <filter-name>FilterRedirector</filter-name>
    <url-pattern>/FilterRedirector</url-pattern>
 </filter-mapping>
 
 <!-- JspRedirector for Cactus -->
  <servlet>
    <servlet-name>JspRedirector</servlet-name>
    <jsp-file>/jspRedirector.jsp</jsp-file>  
  </servlet>
  
  <servlet-mapping>
    <servlet-name>JspRedirector</servlet-name>
    <url-pattern>/JspRedirector</url-pattern>
  </servlet-mapping>
</web-app>
```

**三种转向器对照表（必背）**：

| 转向器 | 类型 | 类 / 文件 | URL 映射 |
|---|---|---|---|
| **ServletRedirector** | `<servlet>` | **`org.apache.cactus.server.ServletTestRedirector`** | **`/ServletRedirector`** |
| **FilterRedirector** | `<filter>` | **`org.apache.cactus.server.FilterTestRedirector`** | **`/FilterRedirector`** |
| **JspRedirector** | `<servlet>` + `<jsp-file>` | **`/jspRedirector.jsp`** | **`/JspRedirector`** |

> [!note] 对应关系（后面各节的测试基类）
> | 转向器 | 对应测试基类 |
> |---|---|
> | **ServletRedirector** | **`ServletTestCase`**（§8.5、§8.6） |
> | **FilterRedirector** | **`FilterTestCase`**（§8.8） |
> | **JspRedirector** | **`JspTestCase`**（§8.9） |

#### 8.4.2 客户端安装

> [!note] 三个步骤（必背）
>
> | # | 步骤 |
> |---|---|
> | ① | **保证 Cactus 类库添加到客户端类路径** |
> | ② | **将自己的 Cactus 测试案例放入客户端类路径** |
> | ③ | **建立一个 `cactus.properties` 的特性文件，并将其放入类路径。该配置文件配置对应服务器安装过程中映射的转向器的 URL 条目，用于将客户端测试运行的内部请求转向到服务器端测试** |

**`cactus.properties` 配置示例（原文原样保留）**：

```properties
cactus.servletRedirectorURL=http://localhost:8080/MyTDD/ServletRedirector/
cactus.filterRedirectorURL=http://localhost:8080/MyTDD/FilterRedirector/
cactus.jspRedirectorURL=http://localhost:8080/MyTDD/JspRedirector/
cactus.contextURL = http://localhost:8080/MyTDD
```

| 配置项 | 值 |
|---|---|
| **`cactus.servletRedirectorURL`** | **`http://localhost:8080/MyTDD/ServletRedirector/`** |
| **`cactus.filterRedirectorURL`** | **`http://localhost:8080/MyTDD/FilterRedirector/`** |
| **`cactus.jspRedirectorURL`** | **`http://localhost:8080/MyTDD/JspRedirector/`** |
| **`cactus.contextURL`** | **`http://localhost:8080/MyTDD`** |

> [!note] 关键理解
> **`cactus.properties` 的作用 = 告诉客户端"该把内部请求发到哪个 URL 去触发服务器端的测试"。**
> 这些 URL **必须与 §8.4.1 在 `web.xml` 里配置的转向器映射一一对应**。

### 8.5 Cactus 系统架构

> [!note] 核心机制（必背）
> **为了在 Web 服务器中生成有效的隐含对象，Cactus 需要复制 HTTP 交互的请求/响应循环。**
> **为了完成这个（同时也允许 Web 服务器返回响应），Cactus 测试案例由两个实例完成执行，这两个实例当做一个来运行：第一个在客户端，另一个在服务器端。**
> **这两个对象不共享状态。**

```
客户端 JVM                          服务器端（容器）
┌─────────────────┐                ┌─────────────────┐
│  TestCase 拷贝 A │  ──HTTP──►    │  TestCase 拷贝 B │
│  beginXxx()     │                │  setUp()        │
│  endXxx()       │  ◄──结果──     │  testXxx()      │
└─────────────────┘                │  tearDown()     │
                                   └─────────────────┘
         ↑ 两个实例不共享状态（实例变量互不可见）
```

> [!warning] 易错点（本架构最关键的坑）
> **两个实例不共享状态** —— 在 `beginXxx()` 里给实例变量赋值，**在 `testXxx()` 里读不到**（见 §8.5.4 的 `null` 例子）。

#### 8.5.1 ServletTestCase 的生命周期（六阶段，必背）

> [!note] 六个阶段（原文 ①-⑥）

| 阶段 | 发生位置 | 说明 |
|---|---|---|
| **① 开始执行** | **客户端** | **由 JUnit 的测试运行器启动，其测试方法由传入构造函数的名字来选择** |
| **② `beginXxx()` 方法** | **客户端** | **基于待测试方法的名字**（假设待测试方法名为 `testAbc()`，则该 begin 方法名称需为 `beginAbc()`），**`ServletTestCase` 将在 `TestCase` 中寻找并执行名为 `beginXxx()` 的方法** |
| **③ 调用转向器 Servlet** | 客户端 → 服务器 | **在 `beginXxx()` 方法执行完成后，`ServletTestCase` 打开一个与转向器 servlet 的 HTTP 连接。除了发送在 `beginXxx` 中增加的任何请求参数，Cactus 发送一些内部参数来指定在服务器上执行哪一个测试** |
| **④ 服务器端安装** | **服务器端** | **当转向器 servlet 收到请求，它检查其内部参数并实例化一个服务器中正确测试案例的新拷贝。一旦其类被实例化，转向器 servlet 使用反射复制标准的 servlet 变量（request、response 等）到新的测试案例实例中。这些变量是转向器 servlet 有效变量的包装器** |
| **⑤ 服务器端执行** | **服务器端** | **一旦服务器测试案例被完全初始化，服务器端执行即开始。其 `setUp()`、`testXxx()` 和 `tearDown()` 方法在此刻执行。该测试结果的返回值（包括失败或异常）被捕获包装在一个 scope 变量中** |
| **⑥ 结果集合和后处理** | 服务器 → 客户端 | **一旦测试完成了执行，客户端向转向器 servlet 发出另一个请求以询问测试结果。其转向器 servlet 从应用程序的 scope 变量中取得结果，并发送到客户端。如果有异常保存在结果中，他们将被重新抛出，使 JUnit 测试运行器正常对它们进行记录。如果结构成功返回（不包含抛出异常的情况），客户端将执行一个 `endXxx()` 方法。`endXxx()` 方法得到一个 `WebResponse` 参数，它包含了向客户端写的任何数据。利用他对响应的内容执行断言。测试过程在 `endXxx()` 方法后表示完成** |

**完整时序（一张图记全）**：

```
① JUnit 启动（客户端）
        ↓
② beginXxx(WebRequest)        ← 客户端，设置请求参数
        ↓
③ 打开 HTTP 连接到 ServletRedirector（带上 beginXxx 的参数 + Cactus 内部参数）
        ↓
④ 服务器端：转向器实例化 TestCase 新拷贝，反射注入 request/response/session/config
        ↓
⑤ 服务器端：setUp() → testXxx() → tearDown()，结果存入 scope 变量
        ↓
⑥ 客户端再次请求取结果
        ├─ 有异常 → 重新抛出，JUnit 记录
        └─ 成功   → 执行 endXxx(WebResponse)，对响应内容做断言 → 测试完成
```

> [!warning] 原文笔误（如实标注）
> 1. 阶段 ② 原文写作 **"该 begin 方法名称需为 `beingAbc()`"** —— 应为 **`beginAbc()`**（`being` → `begin`）。**同样的笔误在 §8.6.3 重复出现。**
> 2. 阶段 ⑤ 写作 **`tearDwon()`** —— 应为 **`tearDown()`**（字母顺序错乱）。
> 3. 阶段 ⑥ 写作 **"如果结构成功返回"** —— 应为 **"如果结果成功返回"**。
> **以上均按原文保留并标注。**

#### 8.5.2 示例一：服务器端不涉及 Servlet 的测试

> [!note] 前提
> **测试前启动 tomcat。**
> **服务器端（由于该类不是 Servlet，无需在 web.xml 中配置）**：

```java
public class SessionMapper {
	public static Map mapRequestToSession(HttpServletRequest request) {
		HttpSession session = request.getSession();
		Map paramMap = new HashMap();
		for (Enumeration e = request.getParameterNames() ; e.hasMoreElements() ;) {
			String paramName = (String)e.nextElement();
			String paramValue = request.getParameter(paramName);
			session.setAttribute(paramName, paramValue);
			paramMap.put(paramName, paramValue);
		}
		return paramMap;
	}
}
```

**客户端（在客户端执行 junit 测试即可）**：

```java
public class MapperTest extends ServletTestCase {
	/*
	 * 该方法在客户端执行，设置了请求参数
	 */
	public void beginSessionMapper(WebRequest clientSideRequest) {
		clientSideRequest.addParameter("xp", "rules!");
	}
	
	/*
	 * 为了执行测试，在客户端使用一个普通的JUnit测试运行器来执行测试。
	 * 这个测试执行后，Cactus自动发生一个HTTP请求到servlet转向器来指定MaperTest
	 * 应当被实例化并且testMapRequestToSession()方法被调用。服务器运行测试，
	 * 并将结果返回客户端用Cactus解释
	 */
	public void testSessionMapper() {
		// request是ServletTestCase的变量，它包装了HttpServletReqeust
		Map map  = SessionMapper.mapRequestToSession(request);
		// session是ServletTestCase的变量
		String val = (String)session.getAttribute("xp");
		assertEquals("rules", val);
		val = (String)map.get("xp");
		assertEquals("rules!", val);
	}
}
```

| 要素 | 值 |
|---|---|
| **`beginSessionMapper` 设置的参数** | **`xp` = `rules!`** |
| **测试断言 1** | **`session.getAttribute("xp")` == `"rules"`** |
| **测试断言 2** | **`map.get("xp")` == `"rules!"`** |

> [!warning] 原文代码瑕疵（显式标注，**这是一个真实的逻辑错误**）
> `beginSessionMapper` 传入的参数值是 **`"rules!"`**（带感叹号），
> 但 `testSessionMapper` 的第一条断言写的是 **`assertEquals("rules", val)`**（**不带感叹号**），
> 而第二条断言才是 **`assertEquals("rules!", val)`**（带感叹号）。
>
> 由于 `session.setAttribute(paramName, paramValue)` 与 `paramMap.put(paramName, paramValue)` 写入的是**同一个值 `rules!`**，
> **第一条断言 `assertEquals("rules", val)` 必然失败**（`"rules!"` ≠ `"rules"`）。
>
> **原文示例前后不自洽，如实标注，不代为修改数据。**

> [!warning] 原文笔误（其余 3 处）
> 1. 注释中写作 **`MaperTest`**（缺 `p`），类名实为 `MapperTest`
> 2. 注释提到 **`testMapRequestToSession()`**，但实际测试方法名是 **`testSessionMapper()`**
> 3. 注释写作 **`HttpServletReqeust`**（字母顺序错乱），应为 `HttpServletRequest`

#### 8.5.3 示例二：服务器端涉及 Servlet 的 Cactus 测试

**待测试的 Servlet（原文代码原样保留）**：

```java
public class MapperServlet extends HttpServlet {
	public void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		Map paramMap = SessionMapper.mapRequestToSession(request);
		PrintWriter writer = response.getWriter();
		Set mapEntries = paramMap.entrySet();
		Map.Entry e = null;
		for (Iterator it = mapEntries.iterator(); it.hasNext() ;) {
			Map.Entry entry = (Map.Entry)it.next();
			String entryStr = entry.getKey()+"="+entry.getValue();
			if (useAllCaps()) {
				entryStr = entryStr.toUpperCase();
			}
			writer.println(entryStr);
		}
	}
	
	public boolean useAllCaps() {
		String useAllCapsStr = getServletConfig().getInitParameter("ALL_CAPS");
		return useAllCapsStr!= null && useAllCapsStr.equalsIgnoreCase("true");
	}
}
```

**测试该 Servlet 的 TestCase（原文代码原样保留）**：

```java
public class MapperServletTest extends ServletTestCase {
	private MapperServlet servlet;
	
	public MapperServletTest(String name) {
		super(name);
	}
	
	public void beginDoGet(WebRequest request) {
		request.addParameter("foo", "manchu");
	}
	
	public void setUp() throws Exception {
		// 设置servlet初始化参数
		this.config.setInitParameter("ALL_CAPS", "true");
		servlet = new MapperServlet();
		servlet.init(config);
	}
	
	public void testDoGet() throws Exception {
		servlet.doGet(request, response);
		String value = (String)session.getAttribute("foo");
		assertEquals("request param not mapped into Session", "manchu", value);
	}
	
	public void endDoGet(WebResponse response) throws Exception {
		String responseString = response.getText();
		/**
			该处打印：
			>>>>CACTUS_TESTMETHOD=TESTDOGET
				CACTUS_AUTOMATICSESSION=TRUE
				FOO=MANCHU(设置的参数，其余参数是Cactus自动添加的)
				CACTUS_SERVICE=CALL_TEST
				CACTUS_TESTCLASS=COM.SJW.TEST.MAPPERSERVLETTEST

		**/
		System.out.println(">>>>"+responseString);
		boolean paramInResponse = responseString.indexOf("FOO=MANCHU") > -1;
		assertTrue("param not found in response", paramInResponse);
	}
	
	public static Test suite() {
		TestSuite suite = new TestSuite(MapperServletTest.class);
		return suite;
	}
	
	public static void main(String[] args) {
		junit.textui.TestRunner.run(suite());
	}
}
```

**三段方法的分工（本节核心，必背）**：

| 方法 | 执行位置 | 作用 |
|---|---|---|
| **`beginDoGet(WebRequest)`** | **客户端** | **设置请求参数**：`foo` = `manchu` |
| **`setUp()`** | **服务器端** | **设置 servlet 初始化参数 `ALL_CAPS=true`，实例化并 `init` 被测 Servlet** |
| **`testDoGet()`** | **服务器端** | **调用 `servlet.doGet(request, response)`，验证参数被映射到 session** |
| **`endDoGet(WebResponse)`** | **客户端** | **验证服务器写回的响应文本中包含 `FOO=MANCHU`** |

> [!note] 实际响应输出（原文给出，真实内容）
> ```
> >>>>CACTUS_TESTMETHOD=TESTDOGET
>     CACTUS_AUTOMATICSESSION=TRUE
>     FOO=MANCHU(设置的参数，其余参数是Cactus自动添加的)
>     CACTUS_SERVICE=CALL_TEST
>     CACTUS_TESTCLASS=COM.SJW.TEST.MAPPERSERVLETTEST
> ```
>
> 关键观察：
> 1. **`FOO=MANCHU`** —— 因为 `ALL_CAPS=true`，`entryStr.toUpperCase()` 把 `foo=manchu` 变成了大写。
> 2. **其余 `CACTUS_*` 参数是 Cactus 自动添加的**（`CACTUS_TESTMETHOD` / `CACTUS_AUTOMATICSESSION` / `CACTUS_SERVICE` / `CACTUS_TESTCLASS`）。
> 3. `endDoGet` 用 **`responseString.indexOf("FOO=MANCHU") > -1`** 来断言响应内容。

> [!note] `ALL_CAPS` 的作用链
> ```
> config.setInitParameter("ALL_CAPS", "true")     ← setUp() 里设置
>   → servlet.init(config)                         ← 传给 ServletConfig
>     → getServletConfig().getInitParameter("ALL_CAPS")   ← useAllCaps() 读取
>       → equalsIgnoreCase("true") → true
>         → entryStr.toUpperCase()                  ← 输出变大写
> ```

#### 8.5.4 注意事项：两个实例不共享状态（必背）

```java
public class MapperTest extends ServletTestCase {
	private String str = null;

	public void beginSessionMapper(WebRequest clientSideRequest) {
		str = "aaa";
	}
	
	public void testSessionMapper() {
		System.out.println("....."+str); 
	}
}	
```

> [!warning] 核心结论（本节最重要的考点）
> **这样设置，在 `testSessionMapper()` 将输出 `...null`，因为 `beginXxx()` 方法在一个测试案例的不同拷贝中执行。**
> **如果要使用实例变量 `str`，可以在 `setUp()` 方法中初始化。**

| 方法 | 所在实例 | 能否看到 `str = "aaa"` |
|---|---|---|
| **`beginSessionMapper()`** | **客户端拷贝** | ✅ 自己设的 |
| **`testSessionMapper()`** | **服务器端拷贝** | ❌ **输出 `null`** |

> [!note] 正确的做法
> **在 `setUp()` 中初始化实例变量** —— 因为 `setUp()` 与 `testXxx()` **都在服务器端同一份拷贝里执行**（§8.5.1 阶段 ⑤）。

### 8.6 ServletTestCase 的方法细节

#### 8.6.3 beginXxx() 方法

> [!note] 命名与定位（必背）
> **基于待测试方法的名字**（假设有待测试方法名为 `testAbc()`，则该 begin 方法名称需为 `beginAbc()`），
> **`ServletTestCase` 将在 `TestCase` 中寻找并执行名为 `beginXxx()` 的方法。**
> **该方法用来设置测试时需要的请求参数，该方法的运行在测试前并且运行于客户端。**

> [!note] 三个要点
> 1. **`beginXxx()` 必须接收一个变量 `WebRequest`，它表示一个客户端请求，`ServletTestCase` 会将其发送到转向器 servlet。最后参数被复制到测试案例的请求实例变量中。**
> 2. **`beginXxx()` 方法是运行在一个与服务器端上的测试案例不同的拷贝，该拷贝唯一与服务器端交互的方法就是通过 `WebRequest`。**
> 3. **`WebRequest` 的常用方法**：

| `WebRequest` 方法 | 语义 |
|---|---|
| **`addCookie()`** | **增加 request 的 cookie** |
| **`addHeader()`** | **增加 request 的 header** |
| **`addParameter()`** | **增加 request 的 parameter** |
| **`setMethod()`** | **设置请求将使用的 HTTP 方法** |
| **`setAutomaticSession()`** | **是否为这个请求建立一个会话，默认是 `true`。如果设置为 `false`，`ServletTestCase` 中的会话实例变量将不被转向器实例化** |

> [!warning] 原文笔误
> 原文写作 **"该 begin 方法名称需为 `beingAbc()`"**（`being` → `begin`）。**与 §8.5.1 阶段 ② 同样的笔误，按原文保留并标注。**

> [!note] `setAutomaticSession(false)` 的后果
> **`ServletTestCase` 中的 `session` 实例变量将不被转向器实例化** —— 此时测试里访问 `session` 会得到 `null`。
> 这正好对应前面响应里看到的 **`CACTUS_AUTOMATICSESSION=TRUE`**（默认开启）。

#### 8.6.4 隐含对象

> [!note] 核心概念
> **隐含对象作为 `ServletTestCase` 的公共变量存在。**
> **服务器端可以将这些变量作为参数传递到需要它们的被测试的方法中。**
> **服务器端方法可以将这些变量（四个：`request`、`response`、`session`、`config`）作为参数传递到它们被测试的方法中。**
> **这些变量在 `setUp()` 方法前初始化，并只在运行在服务器上的测试案例的拷贝中有效（它们在客户端为空值）。**

**四个隐含对象（必背）**：

| 变量 | 实现 / 来源 | 说明 |
|---|---|---|
| **`request`** | **请求变量实现了 `HttpServletRequest`。真实类是 `org.apache.cactus.server.HttpServletRequestWrapper`** | **它几乎把所有调用都委托给 `HttpServletRequest`。唯一的例外就是返回关于 URL 信息的方法 —— 这些方法返回在 `beginXxx()` 方法中使用 `ServletTestRequest.setURL()` 指定的模拟 URL** |
| **`response`** | **该变量被设置为实际的响应对象** | **它被传递到转向器 servlet 的 `doGet()`/`doPost()` 方法中** |
| **`session`** | **包含 `HttpServletRequest.getSession(true)` 返回的结果** | — |
| **`config`** | **包含 `ServletConfig` 对象的一个包装版本** | **不同之处是对其初始化参数的处理。除了可以返回转向器 servlet 的 init 参数（在 web.xml 中定义），也可以使用 `setInitParameter()` 进一步设置 init 参数。这个方法的设置优先于转向器 servlet 的值。通过 config 也可以利用 `getServletContext()` 得到被包装的 `ServletContext`** |

> [!warning] 易错点一：隐含对象**只在服务器端有效**
> **它们在客户端为空值** —— 在 `beginXxx()` / `endXxx()` 里访问 `request` / `session` 等会拿到 `null`。

> [!warning] 易错点二：`config.setInitParameter()` 的优先级
> **这个方法的设置优先于转向器 servlet 的值**（即在 `web.xml` 里定义的 init 参数）。
> 这正是 §8.5.3 中 `setUp()` 里 `this.config.setInitParameter("ALL_CAPS", "true")` 能生效的原因 —— **无需改 `web.xml`**。

> [!note] `request` 的 URL 例外（细节考点）
> **`HttpServletRequestWrapper` 几乎把所有调用都委托给真实的 `HttpServletRequest`，
> 唯一的例外是返回 URL 信息的方法 —— 它们返回 `beginXxx()` 中用 `ServletTestRequest.setURL()` 指定的模拟 URL。**
> 即：**URL 是可控的模拟值，其余一切都是真实的。**

#### 8.6.5 setUp() 和 tearDown()

> [!note] 两条要点
> 1. **所有隐含对象在这两个方法中有效。**
> 2. **上述例子中在 `setUp()` 方法里初始化一个 `MapperServlet` 的实例，而且它使用修改后的 `config` 对象。**
>    **这样的做法使 Cactus 的"单元"性更明显 —— 该代码框架并不调用 servlet，只是提供访问容器的途径。**

> [!note] 关键理解（本节价值）
> **Cactus 并不通过 HTTP 去"调用"Servlet，而是直接 `new` 出 Servlet 实例、`init(config)`，再把真实的 `request`/`response` 交给它。**
> → 既**拿到了真实的容器对象**（这是普通单元测试做不到的），又**保持了单元测试的直接性**（不走 HTTP 全链路）。

#### 8.6.6 testXxx()

> [!note] 要点
> **`testXxx()` 中也可以不使用隐含对象，测试方法可以依赖任何依赖容器服务的代码，比如查询 JNDI 等。**

> [!tip] 推论
> `testXxx()` 跑在**真实容器内**，所以诸如 **JNDI 查找、EJB 调用、容器管理的事务** 等"只有容器里才有"的服务，在这里都能真实使用 —— **这是 Cactus 相对纯 mock 单元测试的核心优势。**

#### 8.6.7 endXxx()

> [!note] 四条要点（必背）
> 1. **这个方法只有从服务器得到在服务端执行的结果以后才被调用。如果结果中不包含任何失败或错误，`endXxx()` 就被调用。**
>    **该方法用来验证由服务器发送的最后输出。**
> 2. **`servlet` 的隐含对象在 `endXxx()` 中无效，在服务端执行过程中设置的任何实例变量在 `endXxx()` 也无效。**
> 3. **`endXxx()` 可以有两种 `WebResponse` 作为参数**，分别是 **`org.apache.cactus.WebResponse`** 和 **`com.meterware.httpunit.WebResponse`**，**它们提供了不同的断言能力**。
> 4. 两种 `WebResponse` 的能力：

| `WebResponse` 实现 | 提供的能力 |
|---|---|
| **Cactus 的 `WebResponse`** | **`getText()` 将服务器响应转换一个可以进行搜索的字符串**；**`getTextAsArray()` 转换为一个字符串数组**；**也提供了得到和执行 cookie 的断言的方法，如 `getCookies()` 和 `getCookie(String)`** |
| **HttpUnit 的 `WebResponse`** | **`getLinks()` 返回一个 `WebLink` 对象的数组，提供对其目标 URL 的访问**；**`getDom()` 返回隐含的 HTML 文档相应 Node**；**`getText()` 方法返回包含原始 HTML 字符串** |

> [!warning] 易错点：`endXxx()` 里拿不到服务端的状态
> **隐含对象无效 + 服务端设置的实例变量也无效** —— 因为 `endXxx()` 跑在**客户端拷贝**上（§8.5.1 阶段 ⑥）。
> 它**唯一能用的就是 `WebResponse`（服务器写回的响应内容）**。

### 8.8 Filter 测试

> [!note] 首选方法（必背）
> **验证过滤器链动作的首选方法是将它传递给一个模拟 `FilterChain` 对象，并断言这个模拟对象是否确实收到一个 `doFilter()` 方法的调用。**

**待测试的 Filter（原文代码原样保留）**：

```java
public class AuthFilter implements Filter {
	private FilterConfig config;

	@Override
	public void destroy() {
		// TODO Auto-generated method stub
		
	}

	@Override
	public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) throws IOException, ServletException {
		String loginPage = config.getInitParameter("LOGIN_PAGE");
		HttpSession session = ((HttpServletRequest)request).getSession();
		Object user = session.getAttribute("USER");
		if (user != null) {
			chain.doFilter(request, response);
		} else {
			RequestDispatcher rd = request.getRequestDispatcher(loginPage);
			rd.forward(request, response);
		}
		
	}

	@Override
	public void init(FilterConfig config) throws ServletException {
		this.config = config;
		
	}
}
```

**模拟的 FilterChain（RecordingChain）**：

```java
/*
 * 用于记录是否调用doFilter()来返回true或false
 * 如果需要实现更复杂的行为(比如像response中写入一些数据)，可以
 * 使用实现FilterChain的方式去做
 */
class RecordingChain implements FilterChain {
	boolean doFilterInvoked = false;
	@Override
	public void doFilter(ServletRequest arg0, ServletResponse arg1) throws IOException, ServletException {
		this.doFilterInvoked = true;
	}
	
	public boolean verify() {
		return this.doFilterInvoked;
	}
}
```

**TestCase（原文代码原样保留）**：

```java
public class AuthFilterTest extends FilterTestCase {
	private AuthFilter filter;
	private RecordingChain recordingChain;
	
	public void setUp() throws Exception {
		filter = new AuthFilter();
		filter.init(config);
		// 设置初始化参数而不需要在web.xml中设置
		config.setInitParameter("LOGIN_PAGE", "/login_test.html");
		recordingChain = new RecordingChain();
	}
	
	/*
	 * 在两个状态中验证过滤器的动作：登陆和未登录
	 */
	public void testDoFilter() throws Exception {
		RecordingChain recordingChain = new RecordingChain();
		request.getSession().setAttribute("USER", "not a real user");
		filter.doFilter(request, response, recordingChain);
		assertTrue(recordingChain.verify());
	}
	
	public void testNoUser() throws Exception {
		RecordingChain recordingChain = new RecordingChain();
		filter.doFilter(request, response, recordingChain);
		assertTrue(!recordingChain.verify());
	}
	
	public void endNoUser(WebResponse response) {
		/*
		 * 由于AuthFilter中如果User对象不存在，则转向到初始化参数中的html，
		 * 因此，必须在根目录下放入login_test.html。否则该测试无法通过。
		 * 另外，该html中的内容必须是”test login page contents“
		 */
		String text = response.getText();
		assertEquals("test login page contents", text);
	}
}
```

**两个测试用例对照（必背）**：

| 测试方法 | 前置条件 | 期望 `chain.doFilter()` | 断言 |
|---|---|---|---|
| **`testDoFilter()`** | **`session` 中放了 `USER`**（`"not a real user"`） | **被调用** | **`assertTrue(recordingChain.verify())`** |
| **`testNoUser()`** | **`session` 中没有 `USER`** | **未被调用**（走 forward 到 login 页） | **`assertTrue(!recordingChain.verify())`** |
| **`endNoUser(WebResponse)`** | — | — | **响应文本 == `"test login page contents"`** |

> [!note] `RecordingChain` 的设计要点（这是一个典型的 **Spy**，对比第 3 章 **测试替身**）
> | 要素 | 说明 |
> |---|---|
> | **核心状态** | **`boolean doFilterInvoked = false`** |
> | **记录动作** | **`doFilter()` 被调用时置为 `true`** |
> | **验证接口** | **`verify()` 返回 `doFilterInvoked`** |
> | **扩展** | **如果需要实现更复杂的行为（比如向 response 中写入一些数据），可以使用实现 FilterChain 的方式去做** |

> [!note] 关键前提（原文明确）
> **由于 `AuthFilter` 中如果 `User` 对象不存在，则转向到初始化参数中的 html，因此，必须在根目录下放入 `login_test.html`。否则该测试无法通过。**
> **另外，该 html 中的内容必须是 `test login page contents`。**

> [!note] 基类对应关系
> **`AuthFilterTest extends FilterTestCase`** —— 对应 §8.4.1 中 `web.xml` 里配置的 **`FilterRedirector`**（`org.apache.cactus.server.FilterTestRedirector`）。
> 而 `setUp()` 里用的 **`config`** 就是 §8.6.4 的四个隐含对象之一（此处为 `FilterConfig` 的包装）。

> [!warning] 原文小瑕疵
> `setUp()` 里初始化了成员变量 `recordingChain`，但两个测试方法**各自又新建了局部的 `recordingChain`**（同名遮蔽）。
> **成员变量实际未被使用**。**按原文保留并标注。**

### 8.9 JSPTestCase 和自定义标签

> [!note] 三条要点
> 1. **`JspTestCase` 是用来检测依赖于 JSP API 的代码，特别是那些指定所需的 `pageContext` 和每个 JSP 页面中的外部有效对象。**
> 2. **可以通过让 `JspTestCase` 映射 JSP 所依赖的对象的模拟版本到适当范围后把控制转发给被测试的 JSP。随后 JSP 的输出可以在 `endXXX()` 中验证。**
> 3. 对应转向器：**需要一个 JSP（`jspRedirector.jsp`）来测试方法**（见 §8.4.1 的 JspRedirector）。

#### 8.9.1 测试简单的标签

**待测试标签（输出 `simple tag` 到 `JspWriter` 并忽略 Body）**：

```java
public class ExampleTag extends BodyTagSupport {
	public int doStartTag() {
		try {
			JspWriter out = pageContext.getOut();
			out.print("simple tag");
		} catch(IOException ex) {
			ex.printStackTrace();
		}
		// 忽略body部分
		return SKIP_BODY;
	}
}
```

**TestCase（原文代码原样保留）**：

```java
/*
 * 1、JspTestCase和ServletTestCase唯一的不同是需要使用一个JSP
 * (jspRedirector.jsp)来测试方法。并在ServletTestCase提供的
 * 四个变量的基础上，提供两个额外的JSP中的隐含变量：pageContext和out
 * 2、该类展示了任何jsp测试方法的步骤：
 * ①根据规范建立标签，独立调用标签处理类的生命周期方法
 * ②根据需要检查response
 * 这样的测试不能验证整个Tag，因为它不能与Tag生成的java类交互
 *  
 */
public class ExampleTagTest extends JspTestCase {
	private ExampleTag tag;
	
	public void setUp() {		
		// 标签实例化
		tag = new ExampleTag();
		// 设置pageContext，该对象允许访问所有Servlet隐含对象，以及这个页面的输出器
		tag.setPageContext(this.pageContext);
	}
	
	/*
	 * 校验标签的动作，是否有正确的返回值
	 */
	public void testDoStartTag() {
		System.out.println("testDoStartTag");
		int result = tag.doStartTag();
		assertEquals(tag.SKIP_BODY, result);
	}
	
	/*
	 * 校验标签是否输出正确字符串，该方法通过检查响应内容校验
	 */
	public void endDoStartTag(WebResponse resp) {
		String response = resp.getText();
		System.out.println(">>>>>>>"+response);
		boolean contains = response.indexOf("simple tag")>-1;
		assert(contains);
	}
}
```

> [!note] `JspTestCase` vs `ServletTestCase`（必背）
> **`JspTestCase` 和 `ServletTestCase` 唯一的不同是需要使用一个 JSP（`jspRedirector.jsp`）来测试方法。**
> **并在 `ServletTestCase` 提供的四个变量的基础上，提供两个额外的 JSP 中的隐含变量：`pageContext` 和 `out`。**

| 基类 | 隐含变量 |
|---|---|
| **`ServletTestCase`** | **`request`、`response`、`session`、`config`（4 个）** |
| **`JspTestCase`** | **上述 4 个 + `pageContext` + `out`（6 个）** |

> [!note] JSP 测试方法的两步（原文，必背）
> 1. **根据规范建立标签，独立调用标签处理类的生命周期方法**
> 2. **根据需要检查 response**
>
> **这样的测试不能验证整个 Tag，因为它不能与 Tag 生成的 java 类交互。**

> [!warning] 原文代码瑕疵
> `endDoStartTag` 中使用了 **`assert(contains);`** —— 这是 **Java 语言内置的 `assert` 关键字**（需 `-ea` 开启），
> **不是 JUnit 的断言**，失败时抛 `AssertionError` 而非 JUnit 的 `AssertionFailedError`。
> **应改用 `assertTrue(...)`。按原文保留并标注。**

#### 8.9.2 测试标签属性和页面交互

> [!note] 要点
> **自定义的 tag 的属性通过 tag 类的 setter 方法实现，在标签处理方法（`doStartTag()`）开始之前调用。**
> **标签属性到方法的映射在标签库描述符文件中指定。**
> **在 `setUp()` 方法中调用标签类的 setter 设置属性。**

```
标签属性（JSP 中书写）
  → 标签库描述符（TLD）中声明
    → 映射到 tag 类的 setter 方法
      → 在 doStartTag() 之前被调用
```

#### 8.9.3 测试 Body 标签

**`ProductLink` 标签（把内容转换为超链接）**：

```xml
<example:productLink productId="3">
	test
</example:productLink>
```

**标签类（原文代码原样保留）**：

```java
public class ProductLinkTag extends BodyTagSupport {
	private String productId;
	
	public void setProductId(String id) {
		this.productId = productId;
	}
	
	/*  
	 *  BodyTagSupport用于定义带body的自定义标签，尝试写一个标签，这个标签可以迭代显示标签主体里面的内容，迭代的次数由标签的属性指定
	 *  0.BodyTagSupport继承自TagSupport类
	 *  1.当容器创建一个新的标签实例后，通过setPageContext(TagSupport类的方法)来设置标签的页面上下文. 
		2.使用setParent方法设置这个标签的上一级标签，如果没有上一级嵌套，设置为null. 
		3.设置标签的属性，这个属性在标签库描述文件中定义，如果没有定义属性，就不调用此类方法. 
		4.调用doStartTag方法，这个方法可以返回EVAL_BODY_INCLUDE和SKIP_BODY，当返回EVAL_BODY_INCLUDE时，
		     就计算标签的body，如果返回SKIP_BODY，就不再计算标签的body. 
		5.调用setBodyContent设置当前的BodyContent. 
		6.调用doInitBody，如果计算BodyContent时需要进行一些初始化，就在这个方法中进行. 
		7.每次计算完Body后调用doAfterBody，如果返回EVAL_BODY_TAG，表示继续计算一次Body，直到返回SKIP_BODY才继续往下执行. 
		8.调用doEndTag方法，这个方法可以返回EVAL_PAGE或者SKIP_PAGE，当返回EVAL_PAGE时，容器将在标签结束时继续计算JSP页
		     面其他的部分；如果返回SKIP_PAGE，容器将在标签结束时停止计算JSP页面其他的部分. 
		9.调用release()方法释放标签程序占用的任何资源。 
	 */
	public int doAfterBody() throws JspTagException {
		try {
			JspWriter writer = bodyContent.getEnclosingWriter();
			writer.print("<a href='product.jsp?id="+productId+"'>");
			bodyContent.writeOut(writer);
			writer.println("<a/>");
		} catch(IOException e) {
			throw new JspTagException(e.toString());
		}
		return BodyTag.EVAL_PAGE;
	}
}
```

**`BodyTagSupport` / `TagSupport` 生命周期九步（原文注释整理，必背）**：

| # | 步骤 | 说明 |
|---|---|---|
| 0 | **继承关系** | **`BodyTagSupport` 继承自 `TagSupport` 类** |
| 1 | **`setPageContext`** | **容器创建新标签实例后，通过 `setPageContext`（`TagSupport` 的方法）设置标签的页面上下文** |
| 2 | **`setParent`** | **设置上一级标签；如果没有上一级嵌套，设置为 `null`** |
| 3 | **设置标签属性** | **属性在标签库描述文件中定义；如果没有定义属性，就不调用此类方法** |
| 4 | **`doStartTag`** | **可返回 `EVAL_BODY_INCLUDE` 或 `SKIP_BODY`。返回 `EVAL_BODY_INCLUDE` 时计算标签 body；返回 `SKIP_BODY` 时不计算** |
| 5 | **`setBodyContent`** | **设置当前的 `BodyContent`** |
| 6 | **`doInitBody`** | **如果计算 `BodyContent` 时需要进行一些初始化，就在这个方法中进行** |
| 7 | **`doAfterBody`** | **每次计算完 Body 后调用；返回 `EVAL_BODY_TAG` 表示继续计算一次 Body，直到返回 `SKIP_BODY` 才继续往下执行** |
| 8 | **`doEndTag`** | **可返回 `EVAL_PAGE` 或 `SKIP_PAGE`。`EVAL_PAGE` 表示容器在标签结束时继续计算 JSP 页面其他部分；`SKIP_PAGE` 表示停止计算** |
| 9 | **`release()`** | **释放标签程序占用的任何资源** |

**`BodyContent` 的包装机制（原文长注释，本节最难理解的考点，必背）**：

> [!note] 三层 JspWriter 包装（用嵌套标签例子说明）
> 对于两层嵌套标签：
> ```xml
> <c:parent>
>     parent1
>        <c:child>
>             child
>        </c:child>
>     parent2
> </c:parent>
> ```
>
> **① 阶段**：容器遇到 `<c:parent>` 起始标签 → 创建 `BodyContent` 对象，**包装真正的响应流**（`response.getWriter()` 得到的流），
> 让隐含的 `out` 引用指向该 `BodyContent`。形成**两层**包装：**最内层 = 真正的响应流，最外层 = `<c:parent>` 的 BodyContent**。
> 容器对 `<c:parent>` 正文求值，把 `"parent1"` 写入 `out` → **最外层内容是 `parent1`，最内层真正响应流无内容**。
> 接着遇到 `<c:child>` 起始标签 → 再创建一个 `BodyContent`，**包装 `out` 当前指向的 JspWriter**，让 `out` 指向新的 `BodyContent`。
> 形成**三层**包装：最内层 = 真正响应流，中间层 = `<c:parent>` 的 BodyContent，最外层 = `<c:child>` 的 BodyContent。
> 遇到字符串 `"child"` 写入 `out` → **最内层无内容，中间层 `parent1`，最外层 `child`**。
>
> **② 阶段**：**流包装嵌套的顺序和标签嵌套的顺序正好是反向的**。**`out` 引用总是指向最外层的 JspWriter。**
>
> **③ 阶段**：遇到 `</c:child>` 结束标签 → 把该层 JspWriter 的全部内容**写入内层 JspWriter**，然后该层从包装层次中剥离，
> `out` 重新指向最外层。此时**三层变两层**：最内层（真正响应流）无内容，最外层（`<c:parent>` 的 JspWriter）内容为 **`"parent1 child"`**。
> 遇到 `"parent2"` 写入 → 最外层内容为 **`"parent1 child parent2"`**。
> 最后遇到 `</c:parent>` → 把内容写入内层并剥离，**包装层次中只剩下真正的响应流，内容是 `"parent1 child parent2"`**。

| 阶段 | 包装层数 | 各层内容 |
|---|---|---|
| 遇到 `<c:parent>` 并写入 `parent1` | 2 | 最外层 = `parent1`；最内层（响应流）= 空 |
| 遇到 `<c:child>` 并写入 `child` | 3 | 最外层（child）= `child`；中间层（parent）= `parent1`；最内层（响应流）= 空 |
| 遇到 `</c:child>` | 2 | 最外层（parent）= **`parent1 child`**；最内层（响应流）= 空 |
| 写入 `parent2` | 2 | 最外层（parent）= **`parent1 child parent2`** |
| 遇到 `</c:parent>` | 1 | **只剩响应流，内容 = `parent1 child parent2`** |

> [!note] `BodyContent` 的关键 API（本例用到的）
> ```java
> JspWriter writer = bodyContent.getEnclosingWriter();   // 拿到外层（被包装的）JspWriter
> writer.print("<a href='product.jsp?id="+productId+"'>");
> bodyContent.writeOut(writer);                          // 把 body 内容写出去
> writer.println("<a/>");
> return BodyTag.EVAL_PAGE;
> ```
>
> **`BodyContent` 类继承了 `JspWriter`，同时又对 `JspWriter` 实现了包装模式（wrapper），实质就是 `JspWriter` 的层层包装。**

**TestCase（原文代码原样保留）**：

```java
public class ProductLinkTagTest extends JspTestCase {
	private ProductLinkTag tag;
	
	public void setUp() throws Exception {
		tag = new ProductLinkTag();
		tag.setPageContext(this.pageContext);
		// 返回一个嵌套于前一个JspWriter的BodyContent对象
		out = pageContext.pushBody();
		tag.setBodyContent((BodyContent)out);
		// 非必要，因为ProductLinkTag没有实现该方法
		tag.doInitBody();
	}
	
	public void testDoAfterBody() throws Exception {
		tag.setProductId("test");
		// 相当于打印
		out.print("b");
		int afterBodyResult = tag.doAfterBody();
		assertEquals(tag.EVAL_PAGE, afterBodyResult);
	}
	
	// 使用HttpUnit的WebResponse
	public void endDoAfterBody(WebResponse resp) throws Exception {
		// 在之前指定的文本中查找联接，需要和testDoAfterBody()中out.print()参数一致
		WebLink link = resp.getLinkWith("b");
		assertNotNull(link);
		String pointsTo = link.getURLString();
		assertEquals("c",pointsTo);
	}
}
```

| 要素 | 值 |
|---|---|
| **`setUp()` 关键调用** | **`out = pageContext.pushBody()`**（返回一个嵌套于前一个 JspWriter 的 BodyContent） |
| **`tag.setBodyContent((BodyContent)out)`** | 把 BodyContent 交给标签 |
| **`tag.doInitBody()`** | **非必要**（`ProductLinkTag` 未实现该方法） |
| **`out.print("b")`** | 相当于打印 body 内容 |
| **断言** | **`tag.doAfterBody()` 返回 `tag.EVAL_PAGE`** |
| **`endDoAfterBody`** | **用 HttpUnit 的 `WebResponse.getLinkWith("b")` 查找链接，并断言 URL** |

> [!warning] 原文代码瑕疵（**真实 bug，重要**）
> ```java
> public void setProductId(String id) {
>     this.productId = productId;   // ← 把字段赋给自己！
> }
> ```
> **形参名是 `id`，但赋值的却是 `this.productId = productId` —— 把字段赋给字段自身，`id` 从未被使用。**
> 正确写法应为 **`this.productId = id;`**。
> **这会导致 `productId` 永远为 `null`，生成的链接变成 `product.jsp?id=null`。**
> **按原文保留并显式标注此 bug。**

> [!warning] 原文示例不自洽
> `endDoAfterBody` 断言 **`link.getURLString()` 等于 `"c"`**，
> 但标签生成的 URL 应为 **`product.jsp?id=test`**（`setProductId("test")`）。
> **原文示例前后不一致，如实标注，不代为修正。**
> 另：注释说"需要查找联接" —— **"联接"应为"链接"**。**按原文保留。**

> [!question] 自测（Cactus 部分）
> 1. 三层测试分别用什么工具？Cactus 定位是什么？
> 2. Cactus 的 redirectors 是什么？提供哪些对象的访问代理？
> 3. 服务端安装四步？三种转向器的类名与 URL 映射？
> 4. `cactus.properties` 里四个配置项？
> 5. `ServletTestCase` 生命周期六阶段？`beginXxx` / `setUp` / `testXxx` / `endXxx` 各在哪一端执行？
> 6. 为什么 `beginXxx()` 里设的实例变量在 `testXxx()` 里读不到？
> 7. 四个隐含对象分别是什么？`config.setInitParameter()` 的优先级？
> 8. `endXxx()` 里能用什么？两种 `WebResponse` 分别提供什么能力？
> 9. Filter 测试的"首选方法"是什么？`RecordingChain` 怎么工作？
> 10. `JspTestCase` 比 `ServletTestCase` 多哪两个隐含变量？
> 11. `BodyTagSupport` 生命周期九步？`BodyContent` 的包装机制（三层例子的最终输出是什么）？

---

## 第四部分 使用 HttpUnit 进行功能测试

> [!abstract] 本部分主线
> **HttpUnit 的定位（不是单元测试，是功能测试）→ 两大功能团（`WebClient` + 响应验证）→ 五个实战场景（取内容 / 带参访问 / 链接 / 表格 / 表单）→ 高级话题（DOM 检查 / Header 与 Cookies）。**

### 第 9 章 使用 HttpUnit 进行功能测试

> [!note] 三条定位要点（必背）
> 1. **HttpUnit 不是单元测试，它更接近功能测试，在外部询问服务器并检查接收的响应。**
> 2. **它不是直接从 JUnit 扩展而来，意味着它可以脱离测试环境独立运行（可能从 java 应用程序内发送 Http 请求到远程服务器）。**
> 3. **HttpUnit 为构建复杂测试提供平台但是付出很高代价** —— **一个 web 页面的测试案例可能在多种错误方式下提交表单，需要为每一个可能编写测试，然而测试代码中存在大量的重复操作只伴随少量的变化（比如表单中需要填写哪个字段）。**

| 维度 | 说明 |
|---|---|
| **测试层次** | **更接近功能测试**（不是单元测试） |
| **工作方式** | **在外部询问服务器并检查接收的响应** |
| **与 JUnit 的关系** | **不是直接从 JUnit 扩展而来** → **可脱离测试环境独立运行**（甚至从普通 Java 程序发请求到远程服务器） |
| **代价** | **测试用例数量多、重复度高**（一个页面可能有多种错误提交方式，每种都要写测试） |

> [!warning] 易错点：HttpUnit 可以不用 JUnit
> 因为它**不继承 JUnit**，所以**可以当作一个普通的 HTTP 客户端库**使用（爬虫、自动化脚本等场景）。
> 但**要跑成自动化测试，仍需和 JUnit 结合**（见 §9.3.1 第 2 点）。

### 9.3 HttpUnit 基础

> [!note] 两个功能团（必背）
> HttpUnit 可以看成两个功能团：
> 1. **一个维持状态、提供发送请求和接收响应功能的 web 客户端**
> 2. **简化验证响应内容的各种方法（用于对个体页面进行单元测试）**
>
> **两者结合使用，能够验证诸如页面流程之类的复杂行为。**

> [!note] 与 JUnit 的关系
> **HttpUnit 需要和 JUnit 结合使用。**

#### 9.3.1 WebClient（客户端）功能介绍

> [!note] 三个核心类（必背）
> 1. **HttpUnit 的 `WebClient` 类模拟一个客户端，它是一个抽象类，`WebConversation` 是供程序员使用。**
> 2. **`WebConversation` 扮演了如 Web 浏览器之类的角色**：**维护客户端状态，包括诸如 cookies、相关 URL 以及页面框设置之类的持续响应头，并且允许某个用户发送请求到指定资源和得到响应。**
> 3. **`WebRequest` 代表一个向远程服务器发起的请求，`WebResponse` 将回复压缩。**

| 类 | 角色 / 语义 |
|---|---|
| **`WebClient`** | **抽象基类**，模拟一个客户端 |
| **`WebConversation`** | **供程序员使用的实现类**；**扮演 Web 浏览器的角色**；**维护 cookies、相关 URL、页面框设置等持续响应头**；**允许发送请求到指定资源并得到响应** |
| **`WebRequest`** | **代表一个向远程服务器发起的请求** |
| **`WebResponse`** | **将回复（响应）压缩/封装** |

```
WebConversation（浏览器）
   │
   ├── 维护状态：cookies / 相关 URL / 页面框设置（frames）
   │
   ├── 发送 WebRequest  ──►  远程服务器
   │                              │
   └── 接收 WebResponse  ◄────────┘
```

#### 9.3.2 HttpUnit 测试案例（补）

> [!abstract] 本节主线
> 五个实战场景：**① 直接获取页面内容 → ② 通过 GET/POST 带参访问 → ③ 处理链接 → ④ 处理表格 → ⑤ 处理表单。**

##### 9.3.2.1 直接获取页面内容

```java
public class GetContentTest extends TestCase {
	private WebConversation conversation; 
	public void setUp() {
		conversation = new WebConversation();
	}
	
	public void testGetContent() throws IOException, SAXException {
		// 方法1
		WebRequest request = new GetMethodWebRequest("http://localhost:8080/MyTDD/HelloWorld.html");
		// 如果找不到网页，則會引发HttpNotFoundException，由于不是断言错误
		WebResponse response = conversation.getResponse(request);
		System.out.println(response.getText());
		// 方法2(如果找不到网页，則會引发HttpNotFoundException，由于不是断言错误)
		WebResponse wr = conversation.getResponse("http://localhost:8080/MyTDD/HelloWorld.html");		
		System.out.println(wr.getText());
	}
	
	public static Test suite() {
		return new TestSuite(GetContentTest.class);
	}
	
	public static void main(String[] args) {
		junit.textui.TestRunner.run(suite());
	}
}
```

**两种获取方式（必背）**：

| 方式 | 写法 | 说明 |
|---|---|---|
| **方法 1** | **`new GetMethodWebRequest(url)` → `conversation.getResponse(request)`** | **先构造 `WebRequest` 对象，再取响应**（可进一步设置参数/头） |
| **方法 2** | **`conversation.getResponse(url)`** | **直接传 URL 字符串，一步到位** |

> [!note] 结果
> **会获取 `HelloWorld.html` 源代码**（`response.getText()`）。

> [!warning] 易错点：`HttpNotFoundException` **不是断言错误**
> 原文明确：**如果找不到网页，则会引发 `HttpNotFoundException`，由于不是断言错误。**
> 即：它是**异常**（会导致测试 error），**不是 assertion failure** —— 两者在 JUnit 报告里分类不同。

##### 9.3.2.2 通过 Get/POST 方法访问页面并加入参数

```java
public void testGetContentWithArg()throws IOException, SAXException {	
	WebRequest request = new GetMethodWebRequest("http://localhost:8080/MyTDD/HelloWorld.jsp");		
	// post方法：WebRequest request = new PostMethodWebRequest("http://localhost:8080/MyTDD/HelloWorld.jsp");		
	request.setParameter("userName", "史嘉伟");
	// 如果找不到网页，則會引发HttpNotFoundException，由于不是断言错误
	WebResponse response = conversation.getResponse(request);
	System.out.println(response.getText());		
}
```

| 请求方式 | 类 |
|---|---|
| **GET** | **`GetMethodWebRequest`** |
| **POST** | **`PostMethodWebRequest`** |

> [!note] 设置参数
> **`request.setParameter("userName", "史嘉伟")`** —— 参数名 `userName`，值 `史嘉伟`。

##### 9.3.2.3 处理页面中的链接

> [!note] 场景
> **找到页面中的某一个链接，模拟用户单击行为，获得它指向的文件内容。**
> **比如在 `HelloWorld.html` 中有一个链接，显示为 `TestLink`，它指向另一个页面 `TestLink.html`。**

```java
public void testLink() throws IOException, SAXException {
	WebResponse wr = conversation.getResponse("http://localhost:8080/MyTDD/HelloWorld.html");
	// 获得连接对象
	WebLink link = wr.getLinkWith("TestLink");
	// 模拟单击
	link.click();
	WebResponse responseNew = conversation.getCurrentPage();
	System.out.println(responseNew.getText());
}
```

**三步流程（必背）**：

| 步骤 | API |
|---|---|
| ① 获取链接对象 | **`wr.getLinkWith("TestLink")`** → `WebLink` |
| ② 模拟单击 | **`link.click()`** |
| ③ 取当前页面 | **`conversation.getCurrentPage()`** → `WebResponse` |

> [!note] 关键理解
> **`WebConversation` 维护状态**（§9.3.1），所以 `click()` 之后**当前页面真的变了**，
> 用 **`getCurrentPage()`** 就能拿到点击后的页面 —— 这正是"**验证页面流转**"的基础。

##### 9.3.2.4 处理页面中的表格

> [!note] 要点
> **HttpUnit 使用数组来处理页面中多个表格，可以用 `resp.getTables()` 获取页面所有表格对象。**
> **它们依照页面中出现的顺序保存。**

**示例表格**：

```html
<table>
	<tr>
		<td>1</td>
		<td>2</td>
	</tr>
	<tr>
		<td>3</td>
		<td>4</td>
	</tr>
</table>
```

```java
public void testTable() throws IOException, SAXException {
	WebResponse resp = conversation.getResponse("http://localhost:8080/MyTDD/HelloWorld.html");
	WebTable webTable = resp.getTables()[0];
	// 将表格对象的内容传递给字符数组
	String[][] datas = webTable.asText();
	// 循环显示表格
	int i=0;
	int j=0;
	while (i<datas.length) {
		j=0;
		while (j<datas[0].length) {
			System.out.println("表格中第"+(i+1)+"行第"+(j+1)+"列的内容是："+datas[i][j]);
			++j;
		}
		++i;
	}
	assertEquals(3, webTable.getColumnCount());
	TableCell cell = webTable.getTableCell(1, 0);
	assertEquals("4", cell.getText());	
	assertEquals(1, cell.getColSpan());
}
```

**表格 API（必背）**：

| API | 语义 |
|---|---|
| **`resp.getTables()`** | **获取页面所有表格对象（数组），依页面出现顺序保存** |
| **`webTable.asText()`** | **将表格内容转换为二维字符串数组 `String[][]`** |
| **`webTable.getColumnCount()`** | **列数** |
| **`webTable.getTableCell(row, col)`** | **取指定单元格 → `TableCell`** |
| **`cell.getText()`** | **单元格文本** |
| **`cell.getColSpan()`** | **单元格横向跨度** |

> [!warning] 原文示例矛盾（显式标注，2 处）
> 示例表格是 **2 行 × 2 列**（`1 2` / `3 4`），但示例中：
> 1. **`assertEquals(3, webTable.getColumnCount())`** —— 实际列数应为 **2**，不是 **3**
> 2. **`webTable.getTableCell(1, 0)`** 取的是**第 1 行第 0 列**，值为 **`3`**；但断言写的是 **`assertEquals("4", cell.getText())`**
>
> **两处断言与表格数据均不自洽。按原文保留并标注，不代为修正。**
> （若想取到 `"4"`，应为 `getTableCell(1, 1)`。）

##### 9.3.2.5 处理页面中的表单

**示例表单**：

```html
<form id="aa" action="HelloWorld.jsp">
	<input type="text" value="aa" name="aa"/>
	<input type="submit" value="bb" name="bb"/>
	<select name="cc">
	  	<option value ="volvo">Volvo</option>
	  	<option value ="saab">Saab</option>
	  	<option value="opel">Opel</option>
	  	<option value="audi">Audi</option>
	</select> 
</form>
```

```java
public void testForm() throws IOException, SAXException {
	WebResponse response = conversation.getResponse("http://localhost:8080/MyTDD/HelloWorld.html");
	// 获得对应的表单对象
	WebForm webForm = response.getForms()[0];
	// 或者使用：WebForm webForm = response.getFormWithName("feedName");
	WebRequest loginRequest = webForm.getRequest();
	// 设置表单的值
	loginRequest.setParameter("aa", "1");
	loginRequest.setParameter("cc", "opel");
	// 获得表单中所有控件的名字
	String[] pNames = webForm.getParameterNames();
	for (int i=0 ; i<pNames.length ; i++) {
		System.out.println("第"+(i+1)+"个控件的名字是"+pNames[i]+",里的内容是"
				+webForm.getParameterValue(pNames[i]));
	}
	// 验证下拉框
	String[] usefulnessValues = webForm.getOptionValues("cc");
	String[] expectedValues = {"volvo", "saab","opel"}; 
	//assertArraysEqual(usefulnessValues, expectedValues);	
}
```

**表单 API（必背）**：

| API | 语义 |
|---|---|
| **`response.getForms()`** | **获取页面所有表单（数组）** |
| **`response.getFormWithName("feedName")`** | **按名字获取表单** |
| **`webForm.getRequest()`** | **由表单生成 `WebRequest`（用于提交）** |
| **`loginRequest.setParameter(name, value)`** | **设置表单字段值** |
| **`webForm.getParameterNames()`** | **获取表单中所有控件的名字** |
| **`webForm.getParameterValue(name)`** | **获取控件当前值** |
| **`webForm.getOptionValues("cc")`** | **获取下拉框（select）的所有选项值** |

> [!note] 表单处理四步
> ```
> ① response.getForms()[0]        取表单
>   → ② webForm.getRequest()      生成可提交的 request
>     → ③ setParameter(...)       填字段
>       → ④ 提交并验证响应
> ```

> [!warning] 原文示例瑕疵（如实标注，2 处）
> 1. **下拉框断言被注释掉了**：`//assertArraysEqual(usefulnessValues, expectedValues);`
>    且 **`expectedValues = {"volvo", "saab", "opel"}`** 只有 3 项，**而实际表单有 4 个 option（还有 `audi`）** ——
>    **即使取消注释，该断言也不会通过**。**按原文保留并标注。**
> 2. 注释 `// 或者使用：WebForm webForm = response.getFormWithName("feedName");` 中的 **`"feedName"`** 与示例表单的 **`id="aa"`** 不一致。**按原文保留。**

### 9.4 HttpUnit 的高级话题

#### 9.4.1 DOM 检查

> [!note] 原理（必背）
> **HttpUnit 提供一个将 HTML 文档或者其中某个部分作为 DOM 来检查的能力。**
> **它使用 JTidy 技术使服务器响应变成一个内存 DOM，使其内容被随机读取。**
> **几乎所有 HttpUnit 的断言能力（例如 `WebResponse.getTables()`）都依赖于 DOM 在包中的处理。**

| 要素 | 说明 |
|---|---|
| **底层技术** | **JTidy** |
| **机制** | **把服务器响应变成一个内存 DOM**，**使其内容被随机读取** |
| **重要性** | **几乎所有 HttpUnit 的断言能力（如 `getTables()`）都依赖于 DOM 处理** |

**示例：通过 DOM 找到 `<caption>` 元素的值（原文代码原样保留）**：

```java
public void testFindCaption() throws Exception {
	WebResponse wr = wc.getResponse("http://localhost:8080/MyTDD/report.html");
	WebTable wt = wr.getTables()[0];
	TableCell cell = wt.getTableCell(0,0);
	if (cell != null) {
		Node node = cell.getDOM();
		Element element = (Element)node;
		NodeList listOfCaptions = element.getElementsByTagName("caption");
		Node firstCaption = listOfCaptions.item(0);
		Node contents = firstCaption.getFirstChild();
		// 返回sales
		System.out.println(contents.getNodeValue());
	}
}
```

**DOM 遍历链条（必背）**：

```
WebResponse
  → getTables()[0]                      WebTable
    → getTableCell(0,0)                 TableCell
      → getDOM()                        Node
        → (Element) node                Element
          → getElementsByTagName("caption")   NodeList
            → item(0)                   Node（第一个 caption）
              → getFirstChild()         Node（文本节点）
                → getNodeValue()        String
```

> [!warning] 原文笔误 / 不一致（如实标注）
> 注释写 **"返回 sales"**，而示例表格中第一个 `<caption>` 的内容是 **`Sales`**（首字母大写）。**按原文保留并标注大小写差异。**
> 另：外层的 `<caption>` 内容是 **`Sales & forcecast`**（原文如此，疑为 `forecast` 的拼写错误）。**按原文保留。**

> [!note] 何时需要直接用 DOM
> 当 HttpUnit 提供的**高层 API**（`getTables` / `getLinkWith` / `getForms`）**表达不了你的断言**时，下钻到 DOM 用标准 DOM API 自行遍历。

#### 9.4.2 Header 和 Cookies

> [!note] `WebConversation` 侧（请求头与 Cookie）

| API | 语义 |
|---|---|
| **`setHeaderField(String fieldName, String fieldValue)`** | **设置请求头**。**如果将一个头字段设置为 `null`，意味着从所有随后的请求中删除头** |
| **`setAuthorization(String userName, String password)`** | **特殊头的简便方法**（认证） |
| **`getCookieNames()`** | **返回所有 cookie 的名字** |
| **`getCookieValue()`** | **返回一个单独的 cookie 值** |
| **`addCookie(String name, String value)`** | **为 cookie 列增加一个 cookie 来发送** |

> [!warning] 易错点：**没有删除 cookie 的方法**
> 原文明确：**`WebConversation` ... 没有删除 cookie 的方法。**
> 想"删"只能通过：**① 新建 `WebConversation`**；**② 用 `setHeaderField(name, null)` 删头**（但那只针对 header）。

> [!note] `WebConversation` 保存头的行为
> **`WebConversation` 保存了所有头，这些头将和每一个请求一起发送到 Web 服务器。**

> [!note] `WebResponse` 侧（检测新 Cookie）

| API | 语义 |
|---|---|
| **`getNewCookieNames()`** | **检测新 Cookie 的名字** |
| **`getNewCookieValue()`** | **检测新 Cookie 的值** |

> [!note] 分工总结（必背）

| 对象 | 职责 |
|---|---|
| **`WebConversation`** | **发请求前/中**：**维护要发送的 header 与 cookie**（`setHeaderField` / `addCookie` / `getCookieNames`） |
| **`WebResponse`** | **收到响应后**：**检测服务器下发的新 cookie**（`getNewCookieNames` / `getNewCookieValue`） |

> [!question] 自测（HttpUnit 部分）
> 1. HttpUnit 为什么"不是单元测试"？它为什么不依赖 JUnit 也能跑？
> 2. HttpUnit 的两个功能团是什么？
> 3. `WebClient` / `WebConversation` / `WebRequest` / `WebResponse` 分别是什么？
> 4. GET 与 POST 分别用哪个类？
> 5. 模拟点击链接的三步？
> 6. 表格 API：`getTables()` / `asText()` / `getTableCell()` / `getColSpan()`？
> 7. 表单 API：`getForms()` / `getFormWithName()` / `getRequest()` / `getOptionValues()`？
> 8. HttpUnit 的 DOM 能力基于什么技术？为什么几乎所有断言都依赖它？
> 9. `WebConversation` 有删除 cookie 的方法吗？想"删"怎么办？
> 10. `WebResponse` 用什么方法检测服务器下发的新 cookie？

---

## 第五部分 使用 JMeter 测试程序性能

### 第 10 章 使用 JMeter 测试程序性能

> [!warning] 本章语料完整性声明
> 第 10 章语料**极不完整** —— 仅包含一句开篇忠告与 §10.2 概述的两小段，**后续小节（安装、脚本编写、监听器、结果分析等）全部缺失**，
> 语料末尾还有大量空行。**本章能提炼的内容如实写出，缺失部分显式标注"原文缺此节"，不做任何补写。**

> [!note] 开篇忠告（原文第 1 条，也是本章最重要的一句）
> **不要等到项目快结束时才开始进行性能测试工作。**

> [!tip] 为什么这句是重点
> 这是**性能测试的时机原则**：性能问题往往与架构/设计强相关，**越晚发现，返工成本越高**。
> 与 [[测试基础]] §16.1「越早发现缺陷其修复成本越低」是同一条规律在性能领域的体现。

### 10.2 JMeter 概述

> [!note] 两条要点（必背）
> 1. **用来建立加载测试工作并测量系统性能的工具，它是 100% 的 Java 桌面应用。**
>    **它能够测试 HTTP、FTP 以及带有 java 数据库连接（JDBC）支持的 RDBMS 做性能测试。也可以编写插件测试 SOAP 等。**
> 2. **可以使用 JMeter 模拟过载操作，它是多线程框架，可以多个线程同时并发取样。**
>    **也可以使用 JMeter 测试不同负载模式下的系统性能，如大量更新操作、大量查询操作、大量事务处理等。**

**JMeter 能力清单（必背）**：

| 维度 | 说明 |
|---|---|
| **性质** | **100% 的 Java 桌面应用** |
| **用途** | **建立加载测试工作并测量系统性能** |
| **内置支持的协议/对象** | **`HTTP`、`FTP`、带有 JDBC 支持的 `RDBMS`** |
| **可扩展** | **可以编写插件测试 SOAP 等** |
| **并发机制** | **多线程框架，可以多个线程同时并发取样** |
| **可模拟的场景** | **过载操作**；**大量更新操作、大量查询操作、大量事务处理**等不同负载模式 |

> [!note] 关键机制：多线程并发取样
> **它是多线程框架，可以多个线程同时并发取样** —— 即：**一个线程 = 一个虚拟用户**，多线程并行发请求，从而产生并发压力。

> [!warning] 原文缺失清单（如实标注，不补写）
> 第 10 章以下内容在语料中**完全缺失**：
> 1. JMeter 的安装与启动（GUI / 非 GUI）
> 2. **测试计划（Test Plan）、线程组（Thread Group）、取样器（Sampler）、监听器（Listener）** 的编写步骤
> 3. 断言、参数化（CSV Data Set Config）、关联（提取器）、定时器
> 4. 聚合报告字段含义与结果判读（Average / 90% Line / Throughput 等）
> 5. 分布式压测
> 6. 性能瓶颈定位方法
>
> **原文缺以上各节。**
> 可配套参考本 Vault 中的 **[[JMeter]]**（`测试/性能测试/JMeter.md`）——该篇同样标注为残片（338 字），包含一份 Step by Step 操作流水与单 Tomcat vs 集群的异常率对比（18% → 0.91%）。

> [!question] 自测
> 1. 性能测试应该什么时候开始做？
> 2. JMeter 是什么类型的应用？内置支持哪些协议？如何扩展？
> 3. JMeter 产生并发压力的机制是什么？能模拟哪些负载模式？
> 4. 本章语料缺失了哪些内容？

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> **第一部分 Ant**
> 1. Ant 为什么能跨平台？"构建即文档"是什么意思？
> 2. buildfile 的 project / target / task 三要素层级？`depends` 的作用？
> 3. `<project>` 的 name / default / basedir 三个属性？basedir 默认值？
> 4. Ant 顶级目标与内在目标的推荐命名各有哪些？
> 5. `<property>` 怎么定义与引用特性？特性的重赋值规则？
> 6. `pathelement` 的 location 与 path 有什么区别？`fileset` 解决什么问题？
> 7. `if` / `unless` 的语义？`-Dproduction=false` 会走哪个分支？为什么？
> 8. 过滤器替换的是文件名还是文件内容？`filtersfile` 的格式？
> 9. `<ant>` 的三种调用方式？`<ant>` 与 `<antcall>` 的区别？
> 10. `tstamp` 的三个内置属性与格式？如何自定义格式？
> 11. `copy` 在什么情况下跳过？`delete` 遇到不存在的文件默认怎样？`mkdir` 是否幂等？
> 12. `javac` 的 `fork` / `includeAntRuntime` / `includeJavaRuntime` 默认值？
> 13. `sql` 的 `onerror` 三个取值的行为差异？
> 14. `war` 的 `lib` / `classes` / `webinf` 分别对应哪个目录？
> 15. `apply` 如何用 `srcfile` + `mapper` + `targetfile` 对文件集逐个执行外部程序？
> 16. `junit` 任务的 `fork` 有什么用？`formatter` 的两种 type？
>
> **第二部分 JUnit 与 Ant 整合**
> 17. 整合需要哪两个 JAR？放在哪？`optional.jar` 的作用？
> 18. 示例 buildfile 的四个 target 及依赖链？
> 19. `formatter` 的 `plain` 与 `xml` 各有什么效果？`usefile=false` 意味着什么？
> 20. `junitreport` 用什么技术把 XML 转成 HTML？
>
> **第三部分 Cactus**
> 21. 三层测试分别用什么工具？Cactus 与 HttpUnit 的定位差异？
> 22. Cactus 的 redirectors 是什么？提供哪些对象的访问代理？
> 23. 服务端安装四步？三种转向器的类名与 URL 映射？分别对应哪个测试基类？
> 24. 客户端安装三步？`cactus.properties` 的四个配置项？
> 25. `ServletTestCase` 生命周期六阶段？各发生在客户端还是服务器端？
> 26. 为什么 `beginXxx()` 里设的实例变量在 `testXxx()` 里读不到？正确做法是什么？
> 27. 四个隐含对象分别是什么？`config.setInitParameter()` 与 web.xml 谁的优先级高？
> 28. `request` 的 URL 信息为什么是模拟值？
> 29. `endXxx()` 什么时候被调用？里面能用什么？两种 `WebResponse` 各提供什么？
> 30. Filter 测试的"首选方法"是什么？`RecordingChain` 如何记录与验证？
> 31. `JspTestCase` 比 `ServletTestCase` 多哪两个隐含变量？
> 32. `BodyTagSupport` 生命周期九步？BodyContent 三层包装例子的最终输出是什么？
>
> **第四部分 HttpUnit**
> 33. HttpUnit 为什么不是单元测试？它能否脱离 JUnit 运行？
> 34. HttpUnit 的两个功能团？`WebClient` / `WebConversation` / `WebRequest` / `WebResponse` 各是什么？
> 35. GET 与 POST 分别用哪个类？模拟点击链接的三步 API？
> 36. 表格与表单各有哪些核心 API？
> 37. HttpUnit 的 DOM 能力基于什么技术？为什么几乎所有断言都依赖它？
> 38. `WebConversation` 能删除 cookie 吗？`WebResponse` 如何检测新 cookie？
>
> **第五部分 JMeter**
> 39. 性能测试应该什么时候开始？JMeter 是什么类型的应用？
> 40. JMeter 内置支持哪些协议？如何扩展？并发机制是什么？
>
> **原文标注类**
> 41. 本文标注了哪些"原文笔误"？（至少说出 10 处，如 `comiple`、`</projet>`、`%PAHT%`、`taskref`、`beingAbc`、`foramt`、`HlloWorldServlet`、`setProductId` 的自我赋值 bug 等）
> 42. 哪些示例被标注为"原文矛盾/不自洽"？（至少说出 5 处）
> 43. 第 10 章语料缺失了哪些内容？

## 相关笔记

- [[JMeter]]
- [[单元测试]]
- **集成测试**
- **JUnit**
- **Ant**
- **Cactus**
- **HttpUnit**
- **性能测试**
- **测试替身**
- **Mockito**
- **功能测试**
- **回归测试**
- [[持续集成]]
- [[Servlet]]
- [[JSP]]
- **DOM**



