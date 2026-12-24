---
title: Maven
source: "4066ad735295d230.txt; ec6a946c8b099030.txt; 7bbabbde6989effc.txt; 6cb5b17e1c561bbf.txt"
author: ""
tags:
  - 构建工具
  - Maven
  - Java
  - 依赖管理
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 14026
---

# Maven

> [!abstract] 全文主线
> [[Maven]] 通过 POM 坐标描述项目，以约定目录组织源码，以依赖机制连接构件，以仓库解析和缓存构件，再由三套生命周期把清理、构建、测试、打包、安装、部署映射到插件 Goal。复习主线：**POM 与坐标 → 依赖范围/传递/冲突 → 仓库解析 → 生命周期、阶段、插件与 Goal**。

> [!warning] 语料版本
> 材料来自较早版本 Maven 书稿，部分默认 Java 编译级别、插件版本和仓库环境明显具有时代性；笔记保留原文事实并标注，不能直接当作当前工具默认值。

## 第一部分 使用入门

### 第3章 Maven使用入门

#### 3.1 编写 POM

- Maven 项目的核心是 `pom.xml`。
- POM（Project Object Model，项目对象模型）描述项目基本信息、构建方式与依赖。
- `<project>` 是所有 POM 的根元素，可声明命名空间与 XSD；这些属性虽非构建必需，但可帮助第三方工具编辑和校验。
- `<modelVersion>` 指定 POM 模型版本；原文针对 Maven 2/3，值只能是 `4.0.0`。

项目基本坐标：

| 元素 | 作用 | 原文示例/约束 |
|---|---|---|
| `groupId` | 标识组织或项目组 | Google Code 上的 myapp 可用 `com.googlecode.myapp` |
| `artifactId` | 组内唯一构件 ID | 同一 group 下区分子项目 |
| `version` | 构件版本 | 与前两者共同唯一定位构件 |
| `name` | 可读项目名 | 非必需 |

> [!note] 坐标
> `groupId:artifactId:version` 是依赖解析的身份核心；文件名只是仓库布局的派生结果。

> [!info] 原文缺失
> 本节 POM XML 没有被抽取，无法原样保留命名空间和完整元素顺序。

#### 3.2 编写主代码

Maven 的默认约定：

| 内容 | 默认目录 |
|---|---|
| 主 Java 代码 | `src/main/java` |
| 测试 Java 代码 | `src/test/java` |
| POM | 项目根目录的 `pom.xml` |

- 主包名通常基于 `groupId` 与 `artifactId`；原文示例为 `com.jlivenxu.mvnbook.helloworld`。
- 依赖 `scope=test` 时只对测试代码有效：测试代码可导入 JUnit，主代码导入则编译失败。
- 不声明 scope 时默认是 `compile`，对主代码与测试代码都有效。

原文执行：

```bash
mvn clean test
```

构建在 `compiler:testCompile` 失败，提示需 `-source 5` 或更高才能使用 `@Test` 等注解。原文解释是当时 `compiler` 插件默认只支持 Java 1.3，需要配置为 Java 5。

> [!warning] 历史默认值
> Java 1.3/Java 5 是材料当时的插件默认与修复目标，不应复制为现代项目的编译配置。复习重点是：**源码使用的语言特性必须与编译插件 source/target 配置一致**。

#### 3.4 打包和运行

1. POM 不指定 packaging 时，默认打包为 `jar`。
2. 执行：

```bash
mvn clean package
```

3. 默认产物名遵循 `artifactId-version.jar`，原文示例为 `hello-world-1.0-SNAPSHOT.jar`；可用 `finalName` 改名。
4. 让其他本地 Maven 项目可依赖该构件：

```bash
mvn clean install
```

`install` 把项目 POM 与 JAR 放入本地仓库。

普通 JAR 即使含 `main` 方法，也不会自动在 `META-INF/MANIFEST.MF` 写入 `Main-Class`，因此不能直接作为可执行 JAR；原文使用 `maven-shade-plugin` 生成可执行 JAR，但配置块缺失。

#### 3.5 使用 Archetype 生成项目骨架

`maven-archetype` 按 Maven 约定生成项目骨架，避免手工建立 POM、`src/main/java` 与测试目录。

> [!warning] Maven 2 与 Maven 3 差异
> 原文称 Maven 2 不指定 Archetype 版本时可能下载最新甚至不稳定 SNAPSHOT，运行有失败风险；Maven 3 不指定版本时只解析最新稳定版。长期使用仍应显式固定脚手架版本，保证构建可重复。

> [!info] 原文缺失
> Archetype 命令及交互参数没有被抽取。

## 第二部分 坐标与依赖

### 第5章 坐标和依赖

#### 5.2 坐标详解

完整坐标由 `groupId`、`artifactId`、`version`、`packaging`、`classifier` 等元素描述。

| 元素 | 必需性 | 含义 |
|---|---|---|
| `groupId` | 必需 | 实际项目/组织，通常按域名反写；Spring Framework 下可有多个 Maven 模块 |
| `artifactId` | 必需 | 实际项目中的模块，推荐以实际项目名作前缀，如 `spring-core`、`spring-context` |
| `version` | 必需 | 构件版本 |
| `packaging` | 可选，默认 `jar` | 打包方式 |
| `classifier` | 不能直接在当前项目坐标中定义 | 区分主构件的附属构件，如 `javadoc`、`sources` |

附属构件例：

```text
nexus-indexer-2.0.0-javadoc.jar
nexus-indexer-2.0.0-sources.jar
```

> [!note] 坐标与文件名
> `classifier` 产生同一 GAV 下的附属产物；`javadoc`/`sources` 不是另一个 artifactId，而是主构件的变体。

#### 5.5 依赖范围

Maven 分别为三类阶段构造 classpath：

1. 编译主代码的 compile classpath。
2. 编译/执行测试的 test classpath。
3. 实际运行项目的 runtime classpath。

`<scope>` 控制依赖进入哪些 classpath。语料明确提到的范围有 `compile`（默认）、`test`、`provided`、`runtime`，但原始完整范围表缺失。

| scope | 本语料明确行为 |
|---|---|
| `compile` | 默认；主代码和测试代码均可用，并参与传递 |
| `test` | 只对测试有效；主代码导入会编译失败，不向下传递 |
| `provided` | 传递受到严格限制，见 5.6.2 |
| `runtime` | 运行期使用；传递时 compile 依赖会变成 runtime |

> [!warning] 不完整范围表
> 原文在“有以下几种依赖范围”后丢失了表格，因此这里不补写未出现的 scope 和完整 classpath 真值表。

#### 5.6 传递性依赖

项目声明直接依赖后，Maven 继续读取该构件 POM 并解析它的依赖。例如：

```text
当前项目 → org.springframework:spring-core:2.5.6
spring-core:2.5.6 → commons-logging（scope 未声明，因此为 compile）
```

原文给出中央仓库 POM 路径，但 URL 存在旧域名/抽取拼写，笔记不重复为当前可用地址。

##### 5.6.2 传递性依赖和依赖范围

按原文规则整理：

| 下游依赖声明的 scope | 传递结果 |
|---|---|
| `compile` | 传递性依赖范围与上游直接依赖范围一致 |
| `test` | 不传递 |
| `provided` | 只在上游直接依赖也为 `provided` 时传递，结果仍为 `provided` |
| `runtime` | 通常与上游直接依赖范围一致；上游为 `compile` 时，结果为 `runtime` |

> [!warning] 表述边界
> 语料使用“第一直接依赖/第二直接依赖”描述矩阵，但没有保留原表头。以上按原句整理行为，不擅自补全所有组合。

#### 5.7 依赖调解

当传递依赖引入同一构件的多个版本时，Maven 必须只选一个：

1. **路径最近者优先**：

```text
A → B → C → X:1.0   # 距离 3
A → D → X:2.0       # 距离 2，胜出
```

因此使用 `X:2.0`。

2. **第一声明者优先**（路径等长）：

```text
A → B → Y:1.0
A → C → Y:2.0
```

Maven 2.0.8 及以前结果不确定；从 Maven 2.0.9 起，若 B 在 POM 中声明于 C 之前，则 `Y:1.0` 胜出。

> [!note] 调解口诀
> 先比路径长度，再比第一层依赖在 POM 中的声明顺序。

#### 5.8 可选依赖

关系：

```text
A → B
B → X（optional）
B → Y（optional）
```

X、Y 只影响 B，不会传递给 A。若 A 实际使用 B 的 MySQL 特性，A 必须显式声明 `mysql-connector-java`。

适用例：B 同时支持 MySQL 与 Oracle，两种驱动分别支撑互斥特性，使用方只需其中一种。

> [!warning] 设计信号
> 原文认为理想情况下不应依赖 optional 掩盖多职责。更好的模块化是把 MySQL 与 Oracle 支持拆成相同 groupId、不同 artifactId 的 Maven 项目，符合**单一职责原则**。

#### 5.9 最佳实践

##### 5.9.1 排除依赖

当第三方依赖传递进不稳定 SNAPSHOT 时：

1. 在直接依赖下用 `exclusion` 排除传递构件。
2. 当前项目显式声明该类库的稳定正式版本。
3. `exclusion` 只需 `groupId + artifactId`，无需 version。

原因：Maven 调解后的依赖图中，同一 `groupId + artifactId` 不会同时保留多个 version。

> [!info] 原文缺失
> `<exclusions>` XML 代码块未被抽取。

##### 5.9.2 归类依赖

用 `<properties>` 集中定义版本。原文定义 `springframework.version=2.5.6`，POM 中 `${springframework.version}` 在构建时替换为 `2.5.6`。

> [!note] 价值
> 同组构件共享一个版本属性，可减少散落版本号和升级遗漏。

##### 5.9.3 优化依赖

Maven 解析直接依赖、传递依赖、scope 和冲突后得到 Resolved Dependencies。原文提出三类检查：

1. 查看已解析依赖列表。
2. 查看依赖树。
3. 分析已使用但未声明、已声明但未使用的依赖。

命令文本在抽取中缺失。

| 分析结果 | 风险 | 处理 |
|---|---|---|
| Used undeclared dependencies | 项目直接 import，但只靠别的直接依赖传递进来；升级上游时版本可能静默变化 | 对代码直接使用的库显式声明 |
| Unused declared dependencies | 声明后未在编译/测试中检测到使用 | 不要机械删除；运行期依赖可能无法被分析发现 |

原文案例删除 `spring-context` 后仍能编译、测试、打包，因为它由 `spring-context-support` 传递进入 classpath；这正是“使用但未声明”的脆弱依赖。

## 第三部分 仓库

### 第6章 仓库

#### 6.1 何为 Maven 仓库

任何依赖、插件或项目构建输出都称为**构件**，每个构件由坐标唯一标识。仓库是所有 Maven 项目共享构件的统一位置：项目只在 POM 声明坐标，Maven 在编译等阶段按坐标找到文件；项目自己的输出也可安装到仓库供其他项目使用。

#### 6.2 仓库的布局

仓库路径由坐标确定：

```text
groupId路径/artifactId/version/artifactId-version[-classifier].packaging
```

示例坐标 `log4j:log4j:1.2.15` 对应：

```text
log4j/log4j/1.2.15/log4j-1.2.15.jar
```

若 classifier 为 `jdk15`：

```text
log4j/log4j/1.2.15/log4j-1.2.15-jdk15.jar
```

> [!warning] 原文路径疑似 OCR 错误
> 语料把文件名写成 `log4j:log4j:1.2.15.jar`，与它自己给出的 `groupId/artifactId/version/jarname` 规则及常规文件名不一致；冒号也不适合作 Windows 文件名。笔记按坐标推导式整理，并保留此差异。

#### 6.3 仓库的分类

Maven 只区分两类仓库：

| 类型 | 说明 |
|---|---|
| 本地仓库 | 当前用户机器上的构件缓存与本地安装目标 |
| 远程仓库 | 网络仓库；包括中央仓库、私服及其他第三方仓库 |

解析顺序：先查本地；本地没有或需要检查更新时访问远程；下载后写入本地，再供构建使用。中央仓库是 Maven 默认配置的远程仓库，私服是特殊的远程仓库。

##### 6.3.1 本地仓库

- Maven 安装目录没有传统 `lib/` 依赖目录；编译与测试都从本地仓库按坐标取依赖。
- 默认目录：用户目录下的 `.m2/repository/`。
- 修改默认地址：编辑 `~/.m2/settings.xml`。
- 用户级 `settings.xml` 默认可能不存在，可从 `$M2_HOME/conf/settings.xml` 复制后修改。
- 本地构件来源：远程下载；或本地项目执行：

```bash
mvn clean install
```

> [!warning] 原文路径错误
> 原文把 Linux 示例也写成 Windows 的 `C:\Users\...`，且 `M2_HOME`/`settings.xml` 有 OCR 错字。可确认的跨平台结论只有“用户主目录下 `.m2/repository`”。

##### 6.3.3 中央仓库

- 初始本地仓库为空，Maven 至少需要一个远程仓库。
- 中央仓库配置来自所有项目继承的 Super POM。
- 原文 Maven 3 示例在 `$M2_HOME/lib/maven-model-builder-3.0.jar` 内的 `org/apache/maven/model/pom-4.0.0.xml`；Maven 2 路径类似 `$M2_HOME/lib/maven-2.2.1-uber.jar`。
- 原文语义表明中央仓库的 snapshots 下载默认关闭，但 `enabled` 的字面值在抽取中乱码。

> [!note] 原编号
> 语料从 6.3.1 跳到 6.3.3，没有 6.3.2；笔记不补造缺失小节。

#### 6.4 远程仓库的配置

中央仓库不含项目所需构件时，可声明其他远程仓库。

| 配置 | 行为 |
|---|---|
| `id` | 必须唯一，否则同 ID 配置会被覆盖 |
| `releases.enabled=true` | 允许下载发布版 |
| `snapshots.enabled=false` | 禁止下载快照版 |
| `updatePolicy=daily` | 默认每天检查一次 |
| `updatePolicy=never` | 从不检查 |
| `updatePolicy=always` | 每次构建检查 |
| `updatePolicy=interval:X` | 每 X 分钟检查 |
| `checksumPolicy=warn` | 校验失败时警告 |
| `checksumPolicy=fail` | 校验失败导致构建失败 |
| `checksumPolicy=ignore` | 忽略校验失败 |

##### 6.4.1 远程仓库的认证

认证信息必须放在 `settings.xml`，其 `id` 与远程仓库 ID 对应。用户名/密码配置块未被抽取。

> [!warning] 凭据位置
> 项目 POM 用于共享构建描述；用户凭据放 `settings.xml`，避免随项目源码提交。

##### 6.4.2 部署至远程仓库

在 POM 的 `distributionManagement` 中分别配置：

- `repository`：发布版本仓库。
- `snapshotRepository`：快照版本仓库。

原文命令抽取为 `mvn dean deploy`，其中 `dean` 疑似 OCR 错误；按 Maven 生命周期语义应核对为：

```bash
mvn clean deploy
```

当前版本为 SNAPSHOT 时部署到快照仓库，否则部署到发布仓库。

#### 6.5 快照版本

协同案例：模块 B 开发时持续依赖尚未发布的模块 A 2.1。

1. A 使用版本 `2.1-SNAPSHOT` 并部署到组织私服。
2. Maven 为每次部署的构件添加时间戳。
3. B 仍声明 `2.1-SNAPSHOT`，构建时按更新策略寻找最新快照。
4. 默认每日检查；可用 `-U` 强制检查。原文缺少空格，整理为：

```bash
mvn clean install -U
```

5. 测试稳定后，把 `2.1-SNAPSHOT` 改成唯一、固定的发布版 `2.1`。

| 版本 | 仓库实体 | 稳定性 |
|---|---|---|
| `2.1` | 对应唯一发布构件 | 固定 |
| `2.1-SNAPSHOT` | 对应多个不同时间戳构件 | 可变 |

> [!warning] 使用边界
> SNAPSHOT 只应在组织内部、可控的模块协作中使用。依赖组织外快照会导致同一 POM 今天成功、明天失败。

#### 6.6 从仓库解析依赖的机制

```text
1. scope=system → 直接从本地文件系统解析
2. 根据坐标计算仓库路径 → 先查本地仓库
3. 显式发布版本 → 按顺序遍历远程仓库，下载后使用
4. RELEASE/LATEST → 按 updatePolicy 合并远程与本地 metadata，求真实版本
5. SNAPSHOT → 按 updatePolicy 合并 metadata，求最新时间戳快照
6. 时间戳快照下载后 → 复制为非时间戳 SNAPSHOT 文件并使用
```

元数据路径：

```text
groupId/artifactId/version/maven-metadata.xml
```

- `latest` 指向所有版本中的最新版本，原文示例为 `1.4.2-SNAPSHOT`。
- `release` 指向最新发布版，原文示例为 `1.4.0`。
- 原文说明 Maven 3 不再支持在依赖声明中使用 `LATEST` 和 `RELEASE`；它们会让同一声明在不同时间解析出不同版本，破坏构建确定性。

> [!note] 可重复构建
> 显式固定版本比“最新”别名可靠；SNAPSHOT 也应限制在明确可控的开发阶段。

## 第四部分 生命周期与插件

### 第7章 Maven生命周期

#### 7.1 何为生命周期

Maven 生命周期抽象并统一项目的清理、初始化、编译、测试、打包、集成测试、验证、部署与站点生成。

- 生命周期本身是抽象流程，**不执行具体工作**。
- 实际任务由插件 Goal 完成，类似**模板方法模式**：生命周期给出稳定骨架，插件填充步骤。
- 每个阶段可绑定一个或多个 Goal。
- Maven 已为常见阶段提供默认绑定，例如 `maven-compiler-plugin` 编译、`maven-surefire-plugin` 测试。

> [!note] 三个概念
> Lifecycle 是整体流程，Phase 是流程阶段，Goal 是插件里的可执行任务；真正运行的是 Goal。

#### 7.2 生命周期详解

##### 7.2.1 三套生命周期

Maven 有三套彼此独立的生命周期：

| Lifecycle | 目的 |
|---|---|
| `clean` | 清理项目 |
| `default` | 构建项目 |
| `site` | 生成/发布项目站点 |

同一生命周期内 Phase 有序，调用后面的阶段会顺序执行它之前的阶段：

```text
pre-clean            → 只执行 pre-clean
clean                → pre-clean → clean
post-clean           → pre-clean → clean → post-clean
```

三套生命周期之间不会隐式触发：调用 `clean` 不会执行 `default` 的任何阶段。

##### 7.2.2 clean 生命周期

```text
pre-clean → clean → post-clean
```

- `pre-clean`：清理前工作。
- `clean`：删除上一次构建生成的文件。
- `post-clean`：清理后工作。

##### 7.2.3 default 生命周期

`default` 定义实际构建所需的完整阶段，是三套生命周期的核心。原文在“包含的阶段如下”之后丢失清单，不能补造完整顺序。

##### 7.2.4 site 生命周期

根据 POM 信息生成并发布项目站点，便于团队交流与发布项目信息。阶段清单在抽取中缺失。

##### 7.2.5 命令行与生命周期

命令行运行 Maven 的主要方式是调用 Phase；执行某阶段时，会运行当前生命周期从起点到该阶段的全部前置 Phase，并触发它们绑定的 Goal。

#### 7.3 插件目标

插件是独立构件，Maven 核心分发包因而可小于 **3 MB**；需要时再下载插件。

一个插件可提供多个 Goal。`maven-dependency-plugin` 的例子：

| Goal | 作用 |
|---|---|
| `dependency:analyze` | 分析使用但未声明、声明但未使用的依赖 |
| `dependency:tree` | 输出依赖树，追踪传递来源 |
| `dependency:list` | 列出已解析依赖 |

命名规则：`插件前缀:目标`。

#### 7.4 插件绑定

生命周期 Phase 与插件 Goal 绑定后才能完成构建。例如：

```text
default 生命周期 compile Phase
  ↔ maven-compiler-plugin:compile Goal
  → 编译项目主代码
```

##### 7.4.1 内置绑定

- Maven 为主要阶段预置 Goal，让常规项目少配置即可构建。
- clean 生命周期的 `clean` Phase 绑定 `maven-clean-plugin:clean`，用于删除输出目录。
- default 生命周期的绑定取决于 POM `<packaging>`；`jar` 是最常用且默认的打包类型。
- JAR 的完整内置绑定表在抽取中缺失。

##### 7.4.2 自定义绑定

源码 JAR 案例：

1. 使用 `maven-source-plugin`。
2. Goal 为 `jar-no-fork`。
3. 把它绑定到 default 生命周期的 `verify`，在集成测试后、安装构件前生成源码包。
4. POM `<build><plugins>` 声明插件；`<executions>` 下每个 `<execution>` 配一个任务。
5. 原文任务 ID 为 `mtach-sources`；`phase` 在抽取中写成 `phrase`，应按原 POM 核验。
6. `<goals>` 指定 `jar-no-fork`。

原文命令抽取成 `mvnverify`，按语义应为：

```bash
mvn verify
```

产物后缀为 `-sources.jar`。原文还指出删除显式 `<phase>` 后，执行 verify 仍可触发，是因为 Goal 有默认绑定阶段；可用 `maven-help-plugin` 查看 `Bound to phase`。

多个 Goal 绑定到同一 Phase 时，按插件声明先后顺序执行。

> [!warning] 插件执行顺序
> 同阶段多插件不能假设并行或按 artifactId 排序；POM 声明顺序会影响执行次序。

#### 7.5 插件配置

##### 7.5.1 命令行插件配置

用系统属性形式向 Goal 传参数：

```text
-D参数键=参数值
```

适合临时覆盖。

##### 7.5.2 POM 中插件全局配置

对项目全生命周期中不变或很少变化的参数，在插件声明处全局配置；该插件的所有 Goal 执行都继承配置。

##### 7.5.3 POM 中插件任务配置

可在单个 `<execution>` 下给同一插件的某次任务配置不同参数。原文以“`maven-autorun-plugin:run` 调用 Ant 任务”为例，并提到绑定多个阶段、每次使用不同配置。

> [!warning] 名称疑点
> `maven-autorun-plugin` 可能是 OCR/原文笔误；语料没有 POM 坐标，不能据此确认真实 artifactId。

#### 7.6.2 使用 maven-help-plugin 描述插件

除在线文档外，可借助 `maven-help-plugin` 获取插件、Goal 参数与默认绑定等详细信息。命令在抽取中缺失；原文没有 7.6.1。

#### 7.7 从命令行调用插件

有两条执行路径：

1. 调用生命周期 Phase，间接执行绑定的 Goal。
2. 直接调用 `前缀:goal`，适合不应每次构建都运行的任务，例如 `dependency:tree`。

原文比较了缩写命令与完整插件坐标命令，但两行具体命令丢失。目标前缀让 Maven 从 `help` 等前缀找到 `maven-help-plugin` 的 artifactId。

#### 7.8 插件解析机制

##### 7.8.1 插件仓库

- 插件和普通依赖一样按坐标存入 Maven 仓库：先查本地，不存在时再查远程并下载。
- Maven 区分依赖远程仓库与插件远程仓库。
- 依赖使用 `<repositories><repository>`。
- 插件使用 `<pluginRepositories><pluginRepository>`。

> [!warning] 仓库配置不互通
> 只配置 dependency repository 不代表 Maven 会去那里找插件；插件仓库需要独立声明。

##### 7.8.2 插件的默认 groupId

官方插件的 groupId 可省略。原文抽取为 `org.apache,maven.Plugins`，存在逗号和大小写错误；按 Maven 坐标格式应核对为 `org.apache.maven.plugins`。

##### 7.8.3 解析插件版本

1. 核心插件版本由 Super POM 预设，例如 `maven-clean-plugin`、`maven-compiler-plugin`。
2. 非核心插件未声明版本时，Maven 会检查仓库并选择版本。
3. 原文称 Maven 2 会解析到 latest，甚至可能得到 SNAPSHOT。
4. 应始终显式固定插件版本，避免新版本行为变化使原构建突然失败。

> [!note] 可重复构建的两个固定点
> 依赖版本要固定，插件版本也要固定；只固定业务依赖而让构建插件漂移，仍不能保证构建可重复。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. POM 的 `modelVersion`、`groupId`、`artifactId`、`version`、`packaging`、`classifier` 分别表示什么？
> 2. Maven 主代码和测试代码默认目录是什么？`test` 与默认 `compile` scope 对 classpath 有什么影响？
> 3. `mvn clean package` 与 `mvn clean install` 的产物去向有何不同？
> 4. 普通 JAR 为什么不能直接运行？原文用哪个插件生成可执行 JAR？
> 5. classifier 如何体现在仓库路径和文件名中？
> 6. 传递依赖的 scope 规则中，`test`、`provided`、`runtime` 分别如何传播？
> 7. 依赖调解的“路径最近”和“第一声明”如何先后生效？
> 8. optional 依赖为什么不会传给上游项目？数据库驱动案例更好的模块化方案是什么？
> 9. `exclusion` 为什么只写 `groupId + artifactId`，不写 version？
> 10. Used undeclared 与 Unused declared 各有什么风险？为何后者不能机械删除？
> 11. 本地、中央、私服三者是什么关系？构件解析为什么总先查本地？
> 12. `updatePolicy` 与 `checksumPolicy` 各有哪些原文取值？
> 13. SNAPSHOT 如何借时间戳实现持续交付？`-U` 做什么？为什么不应依赖外部 SNAPSHOT？
> 14. 显式发布版、`LATEST/RELEASE`、SNAPSHOT 分别如何通过 metadata 解析？
> 15. Lifecycle、Phase、Goal 的区别是什么？调用后置 Phase 时为什么会执行前置 Phase？
> 16. clean、default、site 三套生命周期为何彼此独立？
> 17. `dependency:analyze`、`dependency:tree`、`dependency:list` 分别解决什么问题？
> 18. 内置绑定与自定义绑定有何差别？同一 Phase 多个 Goal 的顺序如何决定？
> 19. 命令行 `-D`、插件全局配置、execution 任务配置分别适合什么参数？
> 20. 依赖仓库与插件仓库为何要分别配置？为什么必须显式固定插件版本？

## 相关笔记

- [[Maven]]
- **POM**
- **项目坐标**
- **依赖管理**
- **依赖传递**
- **依赖调解**
- **Maven仓库**
- **私服**
- **SNAPSHOT**
- **可重复构建**
- **Maven生命周期**
- **Maven插件**
- **模板方法模式**
- **单一职责原则**
- **构件**
