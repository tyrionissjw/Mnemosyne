---
title: "Jenkins 2: Up and Running"
source: "1f34c9ffb103bec6.txt"
author: "Brent Laster"
tags:
  - 运维/DevOps
  - Jenkins
  - CI-CD
  - Pipeline-as-Code
  - 复习笔记
date: 2026-09-26
type: review-note
pages: 563
status: 精读中
rating: 核心必复习
source_chars: 904918
---

# Jenkins 2: Up and Running

> [!abstract] 全书主线
> Jenkins 2 的核心变化不是简单升级 UI，而是把传统“在控制器 Web 表单里配置 Job”迁移为 **Pipeline as Code**：用受版本控制的 `Jenkinsfile` 描述从源码、构建、测试、质量检查、制品管理到部署发布的完整 **CI/CD** 流程。全书沿着“基础执行模型 → 流程控制 → 通知与安全 → **共享库**与 Declarative 语法 → 项目类型与 Blue Ocean → 迁移 → OS/分析工具/制品/容器集成 → 自动化接口与排障”展开。
>
> 复习时抓住三条线：① `master/node/agent/executor/workspace` 如何决定代码在哪里运行；② **Declarative Pipeline** 与 **Scripted Pipeline** 如何通过 Jenkins DSL、Groovy 和插件表达流程；③ 凭据、权限、脚本审批、持久化与外部集成如何把“能跑”提升为“可治理、可恢复、可扩展”。

> [!warning] 版本边界
> 本书出版于 2018 年，界面、插件名称和部分术语可能已变化（例如书中使用 `master/slave` 旧称）。笔记忠实保留原书行为与代码；实际部署时应再核对当前 Jenkins 与插件文档。

## 目录概览

| 章节 | 页码 | 复习主轴 |
|---|---:|---|
| 第 1 章 Introducing Jenkins 2 | p29 | Jenkins 2 与 Jenkins 1 的差异、Jenkinsfile、Declarative、Blue Ocean、新 Job 类型与兼容性 |
| 第 2 章 The Foundations | p51 | Scripted/Declarative、master/node/agent/executor、DSL、Snippet Generator、Replay |
| 第 3 章 Pipeline Execution Flow | p87 | 触发器、`input`、参数、超时/重试/等待、并发、并行、条件与后处理 |
| 第 4 章 Notifications and Reports | p133 | 邮件、协作服务、HTML 报告 |
| 第 5 章 Access and Security | p161 | 安全域、授权、凭据、RBAC、脚本审批、Groovy Sandbox、Vault |
| 第 6 章 Extending Your Pipeline | p211 | 可信/不可信、内部/外部 **共享库**、目录结构与动态加载 |
| 第 7 章 Declarative Pipelines | p243 | Declarative 的结构、全部核心指令、非声明式代码与校验 |
| 第 8 章 Understanding Project Types | p279 | Freestyle、Maven、Pipeline、External、Matrix、Folder、Multibranch、GitHub/Bitbucket |
| 第 9 章 The Blue Ocean Interface | p343 | Dashboard、项目页、Run 页与可视化编辑器 |
| 第 10 章 Conversions | p407 | Freestyle→Scripted→Jenkinsfile→Declarative 的迁移策略 |
| 第 11 章 Integration with the OS | p459 | `sh`/`bat`/`powershell`、环境变量、workspace、文件目录操作 |
| 第 12 章 Integrating Analysis Tools | p481 | SonarQube、Quality Gate、JaCoCo 与 Pipeline 集成 |
| 第 13 章 Integrating Artifact Management | p505 | Artifactory、上传下载、保留策略、晋级、归档与 fingerprint |
| 第 14 章 Integrating Containers | p525 | Docker cloud/agent、动态容器、Docker Pipeline 全局变量 |
| 第 15 章 Other Interfaces | p555 | SSH/CLI/REST API/Script Console 自动化 |
| 第 16 章 Troubleshooting | p571 | step 深挖、CPS/序列化、异常、审批、系统日志、时间戳、durability |

---

## 导读

### Foreword（p19）

> [!tip] 阅读定位
> Jenkins 正从“classic Jenkins”迁移到“modern Jenkins”：前者依赖服务器端 Web 表单和零散 Job，后者把 `Jenkinsfile` 放进 Git 仓库，并用单页应用查看执行结果。本书的价值是把社区里分散在搜索结果、邮件列表和 issue 中的现代用法组织成系统路径。

- 自动化需求增长，推动 Jenkins 自身从界面配置转向代码配置。
- 迁移阻力不仅来自工具，还来自用户惯性以及传统 Jenkins 知识存量。
- 目标读者既包括初学者，也包括已经使用 Jenkins 多年的维护者。

### Preface（p21）

#### How to Use This Book（p21）

| 目标 | 推荐路线 |
|---|---|
| 快速掌握基础 | 先读第 1、2 章，再动手写基础 Pipeline；遇到问题按专题查阅 |
| 从传统 Job 迁移 | 先读第 10 章获得转换思路，再按需回查其他章 |
| 创建大型 Pipeline | 重点看第 10～14 章，同时不能忽略第 5 章安全 |
| 自动化 Jenkins 本身 | 看第 15 章的 CLI、REST API 与 Script Console |
| 排查问题 | 先看各章 note/warning，再看第 16 章通用排障 |

> [!warning] 技术时效性
> Jenkins 与插件迭代很快。原书提供的是 Jenkins 2 的机制基础与 2018 年时点的实践参考，不应把截图或插件行为当作永久不变的事实。

#### Conventions Used in This Book（p22）

| 排版 | 含义 |
|---|---|
| Italic | 新术语、URL、邮件地址、文件名与扩展名 |
| Constant width | 程序清单、代码元素、变量、函数、数据库、数据类型、环境变量、语句、关键字 |
| Constant width bold | 用户应逐字输入的命令或文本 |
| `<Constant width in angle brackets>` | 由用户或上下文替换的占位内容 |

#### Important Note About Code Examples in This Book（p24）

> [!warning] 代码换行陷阱
> 纸面宽度不足时，代码行会被排版系统折到下一行，通常**不会附加续行字符**。复现代码时要根据命令语义与缩进判断它是否原本属于同一行，不能把版面换行机械复制成语法换行。

#### A Note About the Figures in This Book（p24）

- 截图和图形受采集、缩放方式影响，清晰度可能不同。
- Jenkins 核心和插件频繁发布新版本，书中界面可能与当前环境不同。

---

## 正文

### 第 1 章 Introducing Jenkins 2（p29）

> [!abstract] 本章主线
> 从三个问题建立迁移认知：Jenkins 2 带来了哪些关键能力；为什么要从表单式 Job 转向代码化流水线；Jenkins 2 与旧版本、旧插件和旧 Pipeline 到底能否共存。

Jenkins 2 面向不同角色的收益：

| 角色 | 直接收益 |
|---|---|
| 开发者 | Pipeline 用代码表达，开发体验更自然 |
| DevOps/运维 | 流水线可像业务源码一样维护、审查和演进 |
| 测试人员 | 可利用并行能力放大测试吞吐 |
| 管理者 | 可对流水线代码采用与源码相同的质量治理 |
| 既有 Jenkins 用户 | 从传统 Job 迁移到 Pipeline-as-Code，扩展技能边界 |

#### 1.1 What Is Jenkins 2?（p30）

Jenkins 2 在本书中是一个相对宽泛的称呼，指**原生强调 Pipeline-as-Code、Jenkinsfile 及相关现代能力的新一代 Jenkins 使用方式**，不是说所有功能都首次出现在 2.x：部分能力早已由 Jenkins 1.x 插件提供，但 2.x 把它们提升为首选核心交互模型。

| 传统 Jenkins | Jenkins 2 取向 |
|---|---|
| 在 Web 表单中逐项定义 Job | 用 Jenkins DSL 和 Groovy 编程描述 Pipeline |
| Job 定义主要保存在 `$JENKINS_HOME` 的配置文件中 | `Jenkinsfile` 可与项目源码一起存入 SCM |
| 流程逻辑分散在多个 Job 与插件配置中 | 流程成为可阅读、评审、复用的代码 |
| GUI 是主要创建与维护入口 | GUI、代码、可视化编辑器协同工作 |

- **DSL（Domain-Specific Language）** 是面向 Jenkins 任务的“领域语言”，基于 [[Groovy]]，封装了 Jenkins 特定的 step 与结构。
- 例如 `node` 表示以编程方式选择承载某段 Pipeline 的执行节点。
- Jenkins 很早就内置 Groovy 引擎，用于高级脚本与访问 Web UI 未暴露的功能；Jenkins 2 则让 Groovy-based DSL 成为用户主路径的构件。

> [!note] 核心考点
> Jenkins 2 的“新”既来自核心产品方向，也来自已有插件的大版本升级和新插件。不要把“2.x”误解成所有能力都由 core 独立提供。

##### 1.1.1 The Jenkinsfile（p31）

`Jenkinsfile` 把 Pipeline 定义从 Jenkins 实例中剥离出来，作为普通文本与项目源码共同管理：

1. 在 Pipeline 项目的文本区域中编写 Jenkins DSL；或将其保存为源码仓库中的 `Jenkinsfile`。
2. 利用 SCM 获得提交历史、diff、代码评审、分支隔离和回滚能力。
3. Jenkins 在仓库/分支中发现 `Jenkinsfile` 后，把它当作**标记文件**，识别该分支可执行。
4. Jenkins 隐式知道对应的 SCM 项目和分支，加载并执行文件中的代码。
5. 大型 Pipeline 可把公共代码抽到 Shared Libraries，也可通过 DSL 动态加载外部代码。

| 方案 | 特性 |
|---|---|
| 旧式 XML 配置 | 位于 Jenkins home；通常需 Jenkins UI 才易查看、理解和修改，直接编辑 XML 困难 |
| JobConfigHistory 插件 | 能记录 XML 配置变更历史并查看每次差异，但仍围绕实例内配置 |
| `Jenkinsfile` | 定义与源码共存；天然使用 SCM 版本控制；按项目与分支区分，可调用共享库 |

> [!info] 建议复习原书图表：第 31 页 - 图 1-1
> 核心结论：`Jenkinsfile` 与应用源码共同存入 Git 后，交付流程本身也进入“提交—评审—追踪—回滚”的软件工程闭环。

> [!warning] 易错点
> 一个 Jenkins 实例可以处理很多 `Jenkinsfile`；它们由所在项目与分支区分。`Jenkinsfile` 不是整个 Jenkins 实例只能存在一份的全局配置文件。

##### 1.1.2 Declarative Pipelines（p32）

| 维度 | Scripted Pipeline | Declarative Pipeline |
|---|---|---|
| 本质 | Groovy 程序中嵌入 Jenkins DSL step | 在 Jenkins DSL 上增加固定、可预期的结构 |
| 控制流 | 主要由 Groovy 构造管理 | 主要由声明式 section/directive 管理 |
| 后处理 | 常用 `try-catch-finally` 模拟 | 提供内建 `post` 机制，可按构建状态通知/处理 |
| 错误检查 | 往往在 Groovy 执行时暴露，traceback 较长 | 可针对 Pipeline 结构提前校验，错误通常更聚焦 |
| 使用门槛 | 灵活，但要求更多 Groovy 编程知识 | 更接近传统 Freestyle UI 的工作流装配思维 |

原书用于展示增强错误检查的代码如下；其中 `stae` 为原文故意/实际出现的拼写错误，笔记不修正：

```groovy
pipeline {
   agent any
   stages {
      stae('Source') {
         git branch: 'test', url: 'git@diyvb:repos/gradle-greetings'
         stash name: 'test-sources', includes: 'build.gradle,/src/test'
      }
      stage('Build') {
         
      }
   }
}
```

> [!warning] 原文代码错误
> `stae('Source')` 应触发 Declarative 结构/DSL 校验错误；这是图 1-2 所演示的对象。不要为了“代码能跑”而静默改成 `stage`，否则会丢失原书论证。

> [!info] 建议复习原书图表：第 34 页 - 图 1-2
> 核心结论：Declarative Pipeline 能理解“你想声明 Jenkins 阶段”这一层结构，因此可比纯 Groovy traceback 更直接地指出错误位置。

##### 1.1.3 Blue Ocean Interface（p34）

**Blue Ocean** 建立在 Declarative Pipeline 的结构化信息之上：

- 把每个 `stage` 可视化，显示成功/失败与进度。
- 可点击每个独立部分直接查看对应日志，而不必只读一整段控制台输出。
- 提供基础可视化编辑器，帮助用户构造 Pipeline。
- 第 9 章专门讲解 Dashboard、项目页、Run 页和编辑器。

> [!info] 建议复习原书图表：第 35 页 - 图 1-3
> 核心结论：结构化 Pipeline 不只改进语法校验，还提供可视化语义；阶段边界直接变成运行状态和日志导航边界。

##### 1.1.4 New Job Types in Jenkins 2（p35）

新 Job 类型围绕 Pipeline-as-Code 与 Jenkinsfile，目标是自动发现/创建流水线并组织项目。它们是否出现在“New Item”中取决于相应插件是否安装；安装过程接受 recommended plugins，通常会获得本书讨论的类型。

> [!note] 术语约定
> 原书在本上下文中交替使用 `job`、`item`、`project`。Jenkins 欢迎页文案说“create new jobs”，实际菜单项标为“New Item”。

> [!info] 建议复习原书图表：第 36～37 页 - 图 1-4、图 1-5
> 核心结论：Jenkins 2 保留 Freestyle，同时增加面向 Pipeline、文件夹、组织和多分支的项目入口；现代能力依赖插件组合，而非安装 core 后天然全部存在。

###### 1.1.4.1 Pipeline（p37）

- 用 Jenkins DSL 编写 Pipeline，是全书主要项目类型。
- 同时支持 Scripted 与 Declarative 两种语法。
- Pipeline 项目中的脚本可以进一步迁移为源码库中的 `Jenkinsfile`。

###### 1.1.4.2 Folder（p37）

- Folder 用于把项目分组，本身不是一种执行型项目。
- 它不同于 Dashboard 上仅用于过滤项目列表的传统 View：Folder 类似操作系统目录，**文件夹名会成为项目路径的一部分**。

###### 1.1.4.3 Organization（p38）

- 针对能把仓库组织为 organization 的 SCM 平台；原书时点支持 GitHub 与 Bitbucket。
- 每个仓库可包含 `Jenkinsfile`，Jenkins 据此创建并运行 Pipeline。
- 在权限足够时，Jenkins 可在托管平台自动设置 organization webhook。
- 仓库发生变化 → webhook 通知 Jenkins → Jenkins 检测 `Jenkinsfile` 标记 → 执行其中命令。

###### 1.1.4.4 Multibranch Pipeline（p38）

- 同样以 `Jenkinsfile` 为标记。
- 项目中新建且包含 `Jenkinsfile` 的分支时，Jenkins 自动为该分支创建独立项目。
- 原书说明它可用于任意 Git 或 Subversion 仓库。
- 与 Organization 项目的区别：前者围绕**单个仓库中的多个分支**，后者围绕**组织下的多个仓库**。

> [!question] 阶段自测
> 为什么 JobConfigHistory 不能完全替代 `Jenkinsfile`？Organization 项目与 Multibranch Pipeline 各自在哪个层级自动发现工作？Declarative Pipeline 的结构为何能同时改进错误消息与 Blue Ocean 可视化？

#### 1.2 Reasons for the Shift（p38）

##### 1.2.1 DevOps Movement（p38）

[[持续集成]]、**持续交付**和持续部署并非新概念，但行业预期已经从“最终目标”变为“工具默认应该支持的起点”。Jenkins 作为工作流自动化工具，如果不能原生承载 DevOps 与 continuous practices，工具本身就会成为阻力。

##### 1.2.2 Assembling Pipelines（p39）

单个 Freestyle Job 并不难配置，难点在于把多个 Job 组装成从 commit 到 deployment 的连续流水线：

- core 能在一个 Job 结束后触发另一个 Job，但跨 Job 共享 workspace、参数与数据经常需要专用插件或技巧。
- Job 粒度与 Pipeline 粒度不一致：前者是独立任务，后者需要端到端状态、数据和控制流。
- Jenkins 2 把 Pipeline 提升为一等实体，而不是把“多个 Job 连起来”的偶然结果。

##### 1.2.3 Resumability（p39）

- Pipeline 要具备 **durability/resumability**：控制节点重启后，agent 上的任务继续执行，或 Pipeline 能从中断状态恢复。
- 兼容 Jenkins 2 的插件需要能序列化状态，以便控制节点重启后恢复。
- 旧版本中断后，维护者往往只能翻日志推断断点，或者从头重跑。

> [!warning] 易错点
> “任务在 agent 上跑”不自动等于“控制节点重启后可恢复”。Pipeline 及参与插件持有的状态对象必须可序列化；`NotSerializableException` 会在第 16 章成为核心排障主题。

##### 1.2.4 Configurability（p39）

传统 Web 表单适合简单、固定选项，但不适合频繁迭代和带判断的流程：调整步骤顺序可能涉及多次点击、拖拽和输入；插件 UI 也可能没有暴露底层工具的全部参数。文本 Pipeline 则可在编辑器中直接重排、diff，并使用编程控制流。

##### 1.2.5 Sharing Workspaces（p40）

| 传统隔离的优点 | 跨 Job 流水线的代价 |
|---|---|
| 每个 Job 独立 workspace，避免互相覆盖数据 | 后续 Job 若需要同一制品，可能重复构建 |
| 单 Job 的源码与构建环境清晰 | 借制品库中转需要每个 Job 增加上传/下载步骤 |
| 故障边界较小 | 共享 workspace 需自定义路径、参数传递或专用插件 |

Jenkins 2 DSL 提供更直接的文件跨 workspace 共享能力，减少为了“把上一步结果带到下一步”而堆叠的配置。

##### 1.2.6 Specialized Knowledge（p40）

旧模式下，程序里很自然的数据传递、流程控制和外部调用，在 Jenkins 中常依赖“正确诀窍”。这使 Pipeline 能力被少数熟悉插件与配置细节的人垄断，不利于团队维护。

##### 1.2.7 Access to Logic（p40）

Job 数据保存在 `$JENKINS_HOME` 的 XML，逻辑却散落于 Job 页面与全局配置。理解多 Job 流水线需要滚动多个页面、来回核对表单值；变更评审、调试、协作和交接都很困难。

##### 1.2.8 Pipeline Source Management（p40）

- 旧 Job 的“源码”是 XML：难读、难直接修改，也不设计为与应用源码同库管理。
- 配置与源码成为两套对象、两种管理方式。
- 插件虽可记录变化，但审计仍依赖 Jenkins 实例；普通文本的 SCM history/diff 更自然。

##### 1.2.9 Competition（p41）

外部工具也推动 Jenkins 演化。例如原书提到 Pivotal Concourse：用容器执行 Job，并以 YAML 描述 Pipeline。Jenkins 必须提供同类 Pipeline-as-Code 体验来保持竞争力。

#### 1.3 Meeting the Challenges（p41）

Jenkins 2 的对应解法：

1. **Pipeline 一等化**：应用直接理解、展示和管理 Pipeline。
2. **可编程**：不再局限于配置界面，可加入逻辑、工作流与异常处理。
3. **结构化 DSL**：用 Jenkins 领域语义描述步骤。
4. **减少表单依赖**：脚本可直接存于 Job，也可完全独立为 `Jenkinsfile`。
5. **源码同库**：Pipeline 和应用源码一起进入 SCM。
6. **文件共享**：DSL 提供跨 workspace 传递文件的功能。
7. **容器支持**：增强 Docker 集成。
8. **恢复能力**：结合可序列化状态，在重启后续跑。

结果是 Pipeline 更易维护、测试和审计，也能用常规编程构造处理异常。

#### 1.4 Compatibility（p41）

绝大多数传统 Freestyle 功能在 Pipeline 中都有对应实现，但不保证一一映射，也不保证只有一种实现：可能是 core step、插件 step，或用 Groovy 模拟。

##### 1.4.1 Pipeline Compatibility（p42）

以“构建结束后总是发送邮件”为例：Freestyle 有专门的 post-build 表单；Scripted 没有内建的通用后处理结构，要依赖 Groovy `try-catch-finally`：

```groovy
node {
        try {
            // do some work
        }
        catch(e) {
            currentBuild.result = "FAILED"
            throw e
        }
        finally {
            mail to:"buildAdmin@mycompany.com", 
              subject:"STATUS FOR PROJECT: ${currentBuild.fullDisplayName}", 
              body: "RESULT: ${currentBuild.result}"  
        }
}
```

- `catch(e)` 把 `currentBuild.result` 设为 `"FAILED"` 后继续 `throw e`，避免吞掉失败。
- `finally` 无论成功失败都会执行 `mail`。
- 前提是 Jenkins 已完成全局邮件配置。

Declarative 用内建 `post { always { ... } }` 表达相同意图：

```groovy
pipeline {
    agent any
    stages {
        stage ("dowork") {
           steps {
              // do some work
           }      
        }
    }
    post {
       always {
          mail to:"buildAdmin@mycompany.com",
            subject:"STATUS FOR PROJECT: ${currentBuild.fullDisplayName}",
            body: "RESULT: ${currentBuild.result}"  
       }
    }
}
```

> [!info] 建议复习原书图表：第 42 页 - 图 1-6
> 核心结论：Freestyle 的 post-build 是 UI 概念；迁移到 Scripted 时要用控制流复刻，迁移到 Declarative 时则可映射到 `post` 结构。

##### 1.4.2 Plugin Compatibility（p43）

插件兼容 Pipeline 的两类核心要求：

| 要求 | 具体含义 | 不满足的后果 |
|---|---|---|
| Surviving restarts | 有状态对象可序列化、状态可记录 | 控制节点重启后无法恢复 Pipeline |
| Scriptable APIs | 原先表单配置可表达为兼容 Groovy 的 Pipeline step/API | 功能只能在 Freestyle UI 使用，无法可靠写入 Jenkinsfile |

###### 1.4.2.1 Surviving restarts（p43）

Java/Groovy 构造并非天然都可序列化，插件可能需要显著改造。对不可序列化代码，有时可调整写法规避，第 16 章给出处理方式。

###### 1.4.2.2 Providing scriptable APIs（p44）

表单中的 `Foo` 输入项迁移后，往往变成 DSL 调用的命名参数 `Foo: value`。以 Artifactory 为例，原书保留的 Pipeline 配置代码为：

```groovy
// Define new Artifactory server based on our configuration
def server = Artifactory.server "LocalArtifactory"
// Create a new Artifactory for Gradle object
def artifactoryGradle = Artifactory.newGradleBuild()
    artifactoryGradle.tool = "gradle4" // Tool name from Jenkins configuration
    artifactoryGradle.deployer repo:'libs-snapshot-local', server:server
    artifactoryGradle.resolver repo:'remote-repos', server:server
```

实际操作部分：

```groovy
// buildinfo configuration
def buildInfo = Artifactory.newBuildInfo()
buildInfo.env.capture = true
// Deploy Maven descriptors to Artifactory
artifactoryGradle.deployer.deployMavenDescriptors = true
// extra gradle configurations
artifactoryGradle.deployer.artifactDeploymentPatterns.addExclude("*.jar")
artifactoryGradle.usesPlugin = false
// run the Gradle piece to deploy
artifactoryGradle.run buildFile: 'build.gradle'
                      tasks: 'cleanartifactoryPublish'
                      buildInfo: buildInfo
// publish build info
server.publishBuildInfo buildInfo
```

> [!warning] 原文代码疑似缺失分隔符
> `artifactoryGradle.run` 的 `buildFile`、`tasks`、`buildInfo` 在抽取文本中没有逗号或显式续行符。原书前言已说明排版折行通常不附续行字符；这里按“代码原样保留”记录，实际使用前应对照原书版面/插件语法，不能擅自认定它可直接执行。

Pipeline 也可以引用传统 UI 中已配置的全局工具：

```groovy
stage('Compile') { // Compile and do unit testing
    // Run gradle to execute compile
    sh "${tool 'gradle3.2'}/bin/gradle clean build"
}
```

`tool 'gradle3.2'` 按名称返回 Global Tool Configuration 中的安装位置；Declarative 另有 `tools` directive。

> [!info] 建议复习原书图表：第 44～47 页 - 图 1-7～图 1-10
> 核心结论：插件从 UI 兼容走向 Pipeline 兼容，需要同时暴露配置 API 与执行 API；Pipeline 仍可复用 Jenkins 的全局工具配置，而不是把所有路径硬编码进脚本。

###### 1.4.2.3 Global Configuration（p48）

| 页面 | 记忆法 | 典型对象 |
|---|---|---|
| Configure System | systems ≈ servers（都以 s 开头） | 服务器、服务端连接及系统级设置 |
| Global Tool Configuration | tool 常是独立可执行程序 | Git、Gradle 等工具安装 |

这只是便于入门的经验分类，并非严格定义。

##### 1.4.3 Checking Compatibility（p48）

- 可查社区维护的 GitHub 插件 Pipeline compatibility 页面。
- 可查 Jenkins.io 的 Pipeline Steps Reference，确认哪些插件暴露了 Pipeline step。
- 两处信息都可能滞后，最终仍需结合已安装插件版本与本实例的 Snippet Generator 验证。

> [!info] 建议复习原书图表：第 49 页 - 图 1-11
> 核心结论：插件“能安装”不等于“能在 Pipeline 中可靠调用”；兼容性检查至少要覆盖可脚本化 API 与重启恢复能力。

#### 1.5 Summary（p49）

> [!note] 第 1 章压缩结论
> Jenkins 2 保留 Freestyle 兼容路径，但把核心抽象从 Job 转到 Pipeline；以 `Jenkinsfile` 解耦实例内 XML，以 Scripted 提供灵活性、以 Declarative 提供结构，以 Multibranch/Organization 自动发现分支与仓库。迁移前同时检查语法功能映射、插件 API 与状态序列化能力。

---

### 第 2 章 The Foundations（p51）

> [!abstract] 本章主线
> 建立写 Pipeline 前必须统一的四类基础：Scripted/Declarative 两种语法，master/node/agent/executor 执行系统，`node → stage → step` 的 DSL 结构，以及 Jenkins 提供的编辑、生成、运行、日志和 Replay 支持环境。

#### 2.1 Syntax: Scripted Pipelines Versus Declarative Pipelines（p52）

Scripted 是命令式：脚本自己定义逻辑和控制流，异常处理更依赖 Groovy。Declarative 是声明式：按预定义 section 描述期望状态/结果，由 section 类型决定执行行为。

原书等价示例：

```groovy
// Scripted Pipeline
node('worker_node1') {
    stage('Source') { // Get code
        // get code from our Git repository
        git 'git@diyvb2:/home/git/repositories/workshop.git'
    }
    stage('Compile') { // Compile and do unit testing
       // run Gradle to execute compile and unit testing
       sh "gradle clean compileJava test"
    }
}
// Declarative Pipeline
pipeline {
    agent {label 'worker_node1'}
    stages {
        stage('Source') { // Get code
            steps {
                // get code from our Git repository
                git 'git@diyvb2:/home/git/repositories/workshop.git'
            }
        }
        stage('Compile') { // Compile and do unit testing
            steps {
                // run Gradle to execute compile and unit testing
                sh "gradle clean compileJava test"
            }
        }
    }
}
```

结构映射：Scripted 的 `node('worker_node1')` 对应 Declarative 的 `agent {label 'worker_node1'}`；Declarative 要用顶层 `pipeline`、`stages`，并在每个 `stage` 内显式加入 `steps`。

##### 2.1.1 Choosing Between Scripted and Declarative Syntax（p53）

| 维度 | Scripted | Declarative |
|---|---|---|
| 优势 | section/声明较少；可大量使用过程式代码；接近普通程序；传统 Pipeline-as-Code 用户熟悉；自定义灵活；能表达复杂工作流 | 结构清晰；更接近传统 Jenkins 表单 section；可读性与一致性较强；Blue Ocean 可生成；通知等概念有直接映射；语法检查与定位更好 |
| 代价 | 通常要写更多程序；校验主要限于 Groovy；与传统 Jenkins UI 心智距离远；同一简单流程可能更复杂 | 迭代逻辑支持较弱；原书时仍在演进；结构刚性；对复杂/高度定制工作流适配较差 |
| 适用 | 熟悉编程、需要高级控制流的 power user | 新 Pipeline 用户、强调规范和维护、流程可由内建结构覆盖的团队 |

> [!note] 选择原则
> 不是“Declarative 永远优于 Scripted”。先看流程复杂度、内建 directive 覆盖度、维护者技能和长期一致性。多数需求两者都能实现，差异是表达成本与治理方式。

#### 2.2 Systems: Masters, Nodes, Agents, and Executors（p54）

一台机器可运行多个 Jenkins 实例，因此“系统/机器”与 Jenkins 的逻辑执行实体不能简单等同。

##### 2.2.1 Master（p55）

- Jenkins 实例的主要控制系统，可访问全部配置、选项和 Job 列表。
- 未指定其他系统时，它可能是默认执行位置。
- 不应承载重型任务：计算资源会与调度/管理职责竞争。
- 在 master 上运行的 Job 继承其对数据、配置与操作的高权限，安全影响更大。
- 阻塞操作会降低控制面的持续响应能力。

> [!warning] 术语与安全
> 本书沿用 2018 年的 `master`/`slave` 术语；现代 Jenkins 文档通常使用 controller/agent。无论名称如何，原则不变：控制面避免运行不可信或重负载构建。

##### 2.2.2 Node（p55）

`node` 是 Jenkins 2 中“可运行 Jenkins Job 的系统”的通称，可涵盖 master/controller、agent，甚至 Docker 容器。安装一定有控制节点，但不建议把普通构建调度到控制节点。

##### 2.2.3 Agent（p55）

- 对应旧称 slave，泛指非控制节点上的执行端。
- 由控制节点管理并按需/按标签分配，可按 OS 分工，也可让多个 agent 并行测试。
- 通常只安装轻量 Jenkins client，并限制资源访问，降低负载与安全面。
- 关系：agent 运行在 node 上；Scripted 用 `node` step 分配，Declarative 用 `agent` directive 分配。

###### 2.2.3.1 Directives Versus Steps（p56）

Scripted 的 `node` 是会触发动作的 **step**：在带 agent 的 node 上分配 executor，并运行闭包内代码。

```groovy
// Scripted Pipeline
node('worker') {
    stage('Source') { // Get code
        // Get code from our Git repository
```

Declarative 的 `agent` 是 **directive**；除 `agent none` 外，会导致分配 node：

```groovy
// Declarative Pipeline
pipeline {
    agent {label:'worker'}
    stages {
        stage('Source') { // Get code
```

> [!warning] 原文片段不完整
> 上述两个代码块在语料中就是截断示例，没有闭合花括号；仅用于比较关键词，不可直接执行。

##### 2.2.4 Executor（p56）

- executor 是 node/agent 上运行一个 Job 的槽位。
- 一个 node 可有 0 个或多个 executor。
- executor 数量定义该节点可同时运行多少个 Job。
- Job 到达节点时若无空闲槽位，就进入等待，直到 executor 可用。

> [!info] 建议复习原书图表：第 57 页 - 图 2-1
> 核心结论：controller/master 负责控制，node 提供运行位置，agent 是节点上的 Jenkins 执行端，executor 决定该节点的并发容量；四者不是同义词。

##### 2.2.5 Creating Nodes（p57）

原书 UI 操作路径：

1. 登录 Jenkins，进入 **Manage Jenkins**。
2. 选择 **Manage Nodes**。
3. 点击 **New Node**，填写名称、类型及参数。
4. 设置 executor 数量。
5. 若连接需要身份认证，先配置 credentials（第 5 章）。
6. 仅当节点需要覆盖控制节点的默认值时，设置 `Environment variables` 与 `Tool Locations`。
7. 配置 Labels，供 Pipeline 定向调度。

> [!info] 建议复习原书图表：第 57～58 页 - 图 2-2～图 2-4
> 核心结论：节点配置同时决定连接方式、并发槽位、环境/工具覆盖和调度标签；executor 与 label 是 Pipeline 能否及时落到正确环境的关键。

###### 2.2.5.1 A quick note about node labels（p59）

Label 的三类用途：

1. 用唯一 label 指定某一节点。
2. 给多个节点相同 label，形成节点类别。
3. 描述处理相关特征，如 `Windows`、`West Coast`；原书推荐这种语义化方式。

多个 label 在配置框中以空格分隔；label 名自身含空格时需加引号。

#### 2.3 Structure: Working with the Jenkins DSL（p59）

Jenkins DSL 基于 Groovy，领域是构建 Pipeline。Groovy 便于构造 DSL，但主 Pipeline 过度依赖复杂 Groovy 会降低非 Groovy 开发者的可读性与可维护性。建议把复杂、迭代性强或其他语言实现的逻辑移到 **共享库**。

原书最小 Scripted Pipeline：

```groovy
node ('worker1') {
     stage('Source') { // for display purposes
      // Get some code from our Git repository
      git 'https://github.com/brentlaster/gradle-greetings.git'
      }
}
```

##### 2.3.1 node（p60）

`node('worker1')` 的执行语义：

1. `worker1` 必须是 Jenkins 已知的 node label。
2. 将代码绑定到该节点上的 Jenkins agent。
3. 连接节点并为代码建立 workspace。
4. 等待可用 executor。
5. executor 可用后，在该 workspace 执行闭包中的代码。

省略 label 时：若控制节点配置成默认执行节点，Job 可能在那里运行；否则空 label（Declarative 对应 `agent any`）选择任一节点上第一个可用 executor。

Label 支持逻辑组合。原书示例把 `linux` 作为 OS 特征、`east` 作为位置特征：

```groovy
node("linux && east")  {
```

- `&&` 表示同时匹配，`||` 表示任一匹配。
- `{}` 是 **Groovy Closure**，界定 node 对应代码块；closure 也可作为值传递，最后一条语句是返回值。

> [!warning] 调度陷阱
> 空 label 的“任意节点”不等于“安全且环境正确的节点”。节点工具、OS、网络权限和凭据能力不一致时，应使用表达能力特征的 label，而不是依赖抢到的第一个 executor。

###### 2.3.1.1 Leveraging Multiple Labels on a Node（p61）

推荐用多个正交维度描述节点，例如所有 Linux 节点带 `linux`，再按位置带 `east`/`west`。Pipeline 可用逻辑表达式组合特征，不必为每种组合创建硬编码节点名。

###### 2.3.1.2 Nodes and Mappings（p62）

节点可放入 mapping，将并行分支名映射到不同执行环境：

```groovy
parallel (
            win: { node ('win64'){
             ...
             }},
            linux: { node ('ubuntu') {
             ...
             }},
          )
```

##### 2.3.2 stage（p62）

- `stage` closure 对 DSL 命令与逻辑分组，必须有名称。
- 原书时点它主要用于输出中标识阶段，本身不承担业务动作。
- 阶段粒度由作者决定；推荐映射传统交付流水线的独立环节：源码、编译、单元测试、集成测试等。

##### 2.3.3 steps（p63）

step 是 Jenkins DSL 的最低功能单位，不是 Groovy 命令，但可与 Groovy 构造组合。简单 Git step：

```groovy
git 'https://github.com/brentlaster/gradle-greetings.git'
```

###### 2.3.3.1 Understanding step syntax（p63）

Jenkins DSL step 期望 mapped/named parameters。多参数短写：

```groovy
git branch: 'test', 
    url: 'https://github.com/brentlaster/gradle-greetings.git'
```

其本质是 Groovy map `[key: value, key: value]`，并利用 Groovy 可省略参数圆括号的语法。完整形式：

```groovy
git([branch: 'test', 
   url: 'http://github.com/brentlaster/gradle-greetings.git'])
```

如果只传唯一必需参数，可省略参数名：

```groovy
git 'https://github.com/brentlaster/gradle-greetings.git'
```

若命名参数非必需，则默认参数通常是 `script`。Windows `bat` 的完整与简写：

```groovy
bat([script: 'echo hi'])
```

```groovy
bat 'echo hi'
```

> [!warning] 参数规则
> 一旦指定多个参数，就必须给每个参数命名。另需注意原文示例在 HTTP/HTTPS URL 上存在差异：短写与第一个多参数示例是 `https://`，完整 map 示例是 `http://`；笔记按原文保留，不替其统一。

> [!info] 建议复习原书图表：第 64 页 - 图 2-5
> 核心结论：`node` 决定资源与 workspace，`stage` 提供流程可见边界，step 执行最小 Jenkins 能力；三层结构从“在哪里”逐层收敛到“哪一段”和“做什么”。

#### 2.4 Supporting Environment: Developing a Pipeline Script（p64）

Pipeline 脚本可存在于两处：

| 位置 | 用途与约束 |
|---|---|
| Pipeline 类型 Job 内 | 用 Jenkins 内置编辑器学习、试验、运行；依赖实例内配置 |
| 外部 `Jenkinsfile` | 与源码共同存储，可用任意编辑器；调用外部例程等写法可能需调整 |

##### 2.4.1 Starting a Pipeline Project（p65）

1. 新建 Item，选择 `Pipeline` 类型。
2. General 等页面仍是熟悉的 Web 表单，可按需配置。
3. 切换到 Pipeline tab，在文本区输入 Pipeline script。
4. 各 section 可通过 tab 跳转，也可滚动到达。
5. Blue Ocean 为 Declarative Pipeline 另提供可视化编辑器，详见第 9 章。

> [!info] 建议复习原书图表：第 65～66 页 - 图 2-6、图 2-7
> 核心结论：Pipeline 项目保留传统 Job 的外围配置，同时把流程主体集中到脚本编辑区；这是从 UI 配置过渡到 Jenkinsfile 的中间形态。

##### 2.4.2 The Editor（p66）

###### 2.4.2.1 Syntax checking（p66）

编辑器尽可能检查 Groovy 语法与引用，在问题行旁显示带 `X` 的红色方块。但新依赖/导入尚未解析时可能误报，因此红叉是提示，不是绝对判定。

###### 2.4.2.2 Extended error information（p67）

悬停红色 `X` 可显示完整错误文本，比行旁图标提供更多定位信息。

###### 2.4.2.3 Autocomplete（p67）

输入 `{` 时编辑器会自动补 `}`。习惯手动闭合括号的用户可能再次输入 `}`，导致多余括号和编译失败。

> [!warning] 编辑器易错点
> 自动补全是在输入习惯层面制造的语法风险；看到末尾括号报错时，先检查是否重复闭合，而不是立即怀疑 Pipeline DSL。

> [!info] 建议复习原书图表：第 67 页 - 图 2-8～图 2-10
> 核心结论：内置编辑器提供即时语法标记、悬停详情和括号补全，但不能替代真实执行与依赖解析。

##### 2.4.3 Working with the Snippet Generator（p68）

**Snippet Generator** 是 Pipeline Syntax 帮助向导，用于解决“知道要做什么，却不知道插件 step 名和参数”的问题：

1. 在 Pipeline tab 底部点击 **Pipeline Syntax**。
2. 在 **Sample Step** 下拉框选择目标 step，例如 `git`。
3. 查看在线帮助与动态出现的命名参数字段。
4. 接受默认值，或取消相应 checkbox 后填写覆盖值。
5. 点击生成 Pipeline script。
6. 将生成的 Groovy DSL 复制进目标 `stage`。

其内容由已安装插件提供的 Pipeline step 定义播种和更新，所以**不同 Jenkins 实例的 Snippet Generator 内容不同**。

默认 Git 示例生成后放入阶段：

```groovy
     stage('Source') {
      // Get some code from our Git repository
           git 'https://github.com/brentlaster/gradle-greetings.git'
     }
```

> [!info] 建议复习原书图表：第 68～72 页 - 图 2-11～图 2-14
> 核心结论：Snippet Generator 把传统表单体验转换为可复制的 DSL，是插件能力发现、参数校对和学习 Pipeline 语法的首选入口；生成结果受本实例插件集合约束。

###### 2.4.3.1 Polling and Changelog Options（p72）

- `poll: false`：SCM 变化不会被自动检测并触发重建；若不设为 `false`，Job 配置了 polling 且至少运行过一次后，源码变化可触发下一次运行。
- `changelog: false`：Jenkins 不计算触发新运行的 changes，Job 输出的 Changes section 也不会展示；收益只是降低一部分 SCM 负载。

##### 2.4.4 Running a Pipeline（p73）

传统 Jenkins 常把源码、编译、测试、分析拆成多个 Freestyle Job，再通过上游/下游触发串联；Build Pipeline 插件用相连的彩色方块可视化。Jenkins 2 的 Pipeline 项目则用一个脚本承载全流程，以 `stage {}` 标识大步骤。

原书添加 Build 阶段的完整示例：

```groovy
node ('worker1') {
     stage('Source') {
      // Get some code from our Git repository
         git 'https://github.com/brentlaster/gradle-greetings.git'
     }
     stage('Build') {
      // TO-DO: Execute the gradle build associated with this project
         sh 'echo gradle build will go here'
     }
}
```

- `sh` 在 Unix-like 节点调用 shell；Windows 对应 `bat`。
- 首次保存但未运行时，Stage View 显示无数据。
- 点击 **Build Now** 后执行；每行对应一次 build，每列对应一个 stage，每个 tile 对应某次 build 中某个 stage，tile 内显示耗时。

| Stage View 颜色 | 含义 |
|---|---|
| Blue stripes | 正在处理 |
| White | 尚未运行 |
| Rose stripes | 该阶段失败 |
| Green | 该阶段成功 |
| Rose | 该阶段成功，但下游阶段失败 |

> [!warning] 颜色会回溯变化
> 某 tile 当下成功时是绿色；如果后续 stage 失败，它可能变为浅玫瑰色，表示“自身成功但整条下游失败”。若 Source 先失败，Build 不会尝试：Source 为条纹玫瑰色，Build 为白色。

###### 2.4.4.1 Viewing logs（p76）

- 传统入口：点击 Console Output 或 Build History 中构建旁的彩色球。
- Stage View：悬停某次运行的某个 stage tile，点击弹层中的 **Logs**，查看该阶段局部日志。
- 若启用自动刷新，页面刷新可能关闭日志弹窗；可点右上角 **DISABLE AUTO REFRESH**。

> [!info] 建议复习原书图表：第 73～77 页 - 图 2-15～图 2-20
> 核心结论：Stage View 用“运行×阶段”矩阵代替传统多 Job 连线图，并把耗时、状态与局部日志统一到 stage 粒度。

###### 2.4.4.2 Stage View with errors（p78）

若把 Windows 命令：

```groovy
bat  'echo gradle build will go here' 
```

原样放到 Linux 节点执行，Build 阶段失败，提示 `Windows Batch Script Batch scripts can only be run on Windows nodes.`。Source 成功但因下游失败显示浅玫瑰色；Build 显示失败条纹。若失败发生在该 stage 第一条可执行语句，局部日志可能没有比弹层错误更多的信息。

> [!info] 建议复习原书图表：第 78～79 页 - 图 2-21、图 2-22
> 核心结论：Stage View 不仅标识失败 stage，还区分“本阶段失败”“本阶段未执行”“本阶段成功但下游失败”，有助于快速确定故障传播方向。

##### 2.4.5 Replay（p80）

**Replay** 用于对某次运行的 Pipeline 代码做**临时修改并重跑**：

1. 从失败 Job 的 Console Output 进入 **Replay**。
2. 在类似 Pipeline tab 的编辑窗口修改代码，例如把 Linux 上错误的 `bat` 改回 `sh`。
3. 点击 **Run**，Jenkins 以修改后的脚本创建新的 build record。
4. 原 Pipeline 项目保存的代码不变；验证成功后仍需回到真实代码源提交修复。

> [!warning] Replay 不是持久修复
> Replay 只记录一次试验运行，不会覆盖 Pipeline Job 或 SCM 中的原始代码。把 Replay 成功误当成修复已提交，会让下一次正常构建再次失败。

CLI 也提供 `replay-pipeline`，原书命令如下：

```bash
java -jar ~/jenkins-cli.jar -s http://<jenkins-url>
  replay-pipeline "<Name>" < Jenkinsfile
```

###### 2.4.5.1 Replay and Source Code Versions（p84）

| Checkout 写法 | Replay 较早运行时拉取的源码 |
|---|---|
| 直接 SCM step，如 `git` | 原书时点总是拉取仓库**最新代码** |
| Jenkinsfile 中通用 `checkout scm` | 拉取该次原始运行时对应的代码 |

> [!warning] 可重复性陷阱
> Replay 的 Pipeline 脚本可以来自旧运行，但直接 `git` 拉到的应用源码可能已是最新版本，形成“旧流程脚本 + 新业务源码”的混合实验。需要复现历史构建时优先确认 checkout 语义。

> [!info] 建议复习原书图表：第 80～83 页 - 图 2-23～图 2-26
> 核心结论：Replay 把调试修改隔离到新 build record，保护原定义；它适合快速验证，不替代 SCM 中的正式变更。

###### 2.4.5.2 Pipeline Testing Framework（p84）

Jenkins Pipeline Unit 通过 mock 执行测试 Pipeline 配置和条件逻辑：

- 可 mock 内建 Jenkins 命令与 Job 配置。
- 可查看完整执行 stacktrace，并对 trace 做程序化搜索与回归比较。
- 把测试类引入 Gradle/Maven 项目，以类似 JUnit 的方式执行。
- 可测试 Pipeline 函数和 Shared Libraries。
- 原书时点使用门槛较高：Pipeline 代码需包进可加载执行的外部例程式结构，大多数 step 还需特殊 mapping 代码 mock。

#### 2.5 Summary（p84）

> [!note] 第 2 章压缩结论
> Scripted/Declarative 决定表达风格；node/agent 决定执行位置，executor 决定并发槽位；`node → stage → step` 决定 DSL 层级；编辑器、Snippet Generator、Stage View、局部日志与 Replay 组成开发调试闭环。

---

### 第 3 章 Pipeline Execution Flow（p87）

> [!abstract] 本章主线
> Pipeline 将传统 Job chaining 与 Conditional BuildStep 扩展为可编程执行流：先定义触发和人工输入，再用 timeout/retry/sleep/waitUntil 控制等待，以 lock/milestone/concurrency/parallel 管理并发，最后处理条件执行与 post-processing，并比较 Scripted 和 Declarative 写法。

#### 3.1 Triggering Jobs（p88）

三种触发配置入口：

| Pipeline 形态 | 入口 | 合并/优先级 |
|---|---|---|
| Jenkins 内 Pipeline Job | General 配置区的传统 trigger UI | UI 配置直接生效 |
| Scripted Pipeline | 通常在 Pipeline 前放 `properties` block | 与 UI properties 合并，**UI 优先** |
| Declarative Pipeline | `triggers` directive | 在声明式结构中定义 |

> [!warning] 特殊项目类型
> 本节 trigger 不适用于 Multibranch Pipeline、GitHub Organization 或 Bitbucket Team/Project Job；这些项目通过 `Jenkinsfile` 识别，并通常由变更 webhook 等方式触发。

##### 3.1.1 Build After Other Projects Are Built（p88）

可在一个或多个上游项目以 stable、unstable 或 failed 状态结束后触发。Scripted 示例：Job1 成功后构建。

```groovy
properties([
  pipelineTriggers([
    upstream(
      threshold: hudson.model.Result.SUCCESS,
      upstreamProjects: 'Job1'
    )
  ])
])
```

- 多个 Job 用逗号分隔。
- 多分支 Job 可在 Job 名后加 `/分支名`，例如 `'Job1/master'`。

##### 3.1.2 Build Periodically（p89）

定时构建类似 cron，适合周期任务或错开资源竞争；持续集成更应围绕 SCM 变更触发。

Scripted：周一到周五 9:00。

```groovy
properties([pipelineTriggers([cron('0 9 * * 1-5')])])
```

原书给出的 Declarative 片段：

```groovy
triggers { cron(0 9 * * 1-5) 
```

> [!warning] 原文片段疑似不完整
> 上述 Declarative 代码既未闭合 `}`，cron 表达式也未加引号；按要求原样保留。实际 Jenkinsfile 应使用当前 Declarative 语法校验，不要直接复制该截断片段。

###### 3.1.2.1 Cron syntax（p89）

Jenkins cron 使用 5 个空格分隔字段：

| 顺序 | 字段 | 范围 |
|---:|---|---|
| 1 | MINUTES | 0–59 |
| 2 | HOURS | 0–23 |
| 3 | DAYMONTH | 1–31 |
| 4 | MONTH | 1–12 |
| 5 | DAYWEEK | 0–7，0 和 7 都是星期日 |

- `*/<value>` 表示每隔 `<value>`，例如 `*/5` 每 5 分钟。
- Jenkins 特有 `H`：根据项目名 hash 得到范围内稳定偏移，避免大量 Job 同时启动。
- `H` 不是每次随机；同一项目值随时间保持稳定。
- 可附范围，例如 `H(0-30)`；推荐使用以分散负载。

原书示例：

```groovy
// Start a pipeline execution at 15 minutes past the hour
triggers { cron(15 * * * *) }
// Scan for SCM changes at 20-minute intervals
triggers { pollSCM(*/20 * * * *) }
// Start a pipeline session at some point between
// 0 and 30 minutes after the hour
triggers { cron(H(0,30) * * * *) }
// Start a pipeline execution at 9 a.m. Monday through Friday
triggers { cron(0 9 * * 1-5) }
```

###### 3.1.2.2 Advanced cron Syntax（p91）

```text
# every fifteen minutes (perhaps at :07, :22, :37, :52)
H/15 * * * *
# every ten minutes in the first half of every hour
# (three times, perhaps at :04, :14, :24)
H(0-29)/10 * * * *
# once every two hours at 45 minutes past the hour
# starting at 9:45 AM and finishing at 3:45 PM every
# weekday
45 9-16/2 * * 1-5
# once in every two hours slot between 9 AM and 5 PM
# every weekday (perhaps at 10:38 AM, 12:38 PM,
# 2:38 PM, 4:38 PM)
H H(9-16)/2 * * 1-5
# once a day on the 1st and 15th of every month except
# December
H H 1,15 1-11 *
```

- `H H(0-7) * * *`：在 00:00～07:59 间选择稳定时刻。
- 日字段上的短周期 `*/3` 或 `H/3` 在月末不规则：月份天数不同，`H` 又只从 1～28 选值，可能产生 3～6 天间隔。
- 空行与 `#` 开头行被忽略。
- 支持 `@yearly`、`@annually`、`@monthly`、`@weekly`、`@daily`、`@midnight`、`@hourly`；别名使用 hash 自动均衡。
- `@hourly` 等价于 `H * * * *`，不保证整点；`@midnight` 实际是 00:00～02:59 的某个稳定时刻。

> [!warning] cron 易错点
> Jenkins 的 `H` 是负载均衡哈希，不等于字面小时字段，也不等于运行时随机数。尤其不要把 `@midnight` 理解为严格 00:00。

##### 3.1.3 GitHub Hook Trigger for GitSCM Polling（p92）

- GitHub push hook 在仓库变更时通知 Jenkins。
- Jenkins 收到 hook 后调用 SCM polling 功能，因此 SCM polling 也必须配置。
- Scripted property：

```groovy
properties([pipelineTriggers([githubPush()])])
```

- 原书时点没有对应的专用 Declarative 语法。

##### 3.1.4 Poll SCM（p92）

周期扫描 SCM，发现更新后处理变化；成本取决于 SCM 类型、扫描内容量和频率，可能非常消耗资源。

```groovy
properties([pipelineTriggers([pollSCM('*/30 * * * *')])])
```

原书 Declarative 片段：

```groovy
triggers { pollSCM(*/30 * * * *) }
```

> [!warning] Webhook 与 Polling
> Webhook 是事件通知，poll SCM 是主动扫描；原书 GitHub hook 方案收到通知后仍调用 Jenkins SCM polling。不要仅勾选一侧就假设集成完整。

##### 3.1.5 Quiet Period（p92）

quiet period 是从检测到触发到 Jenkins 真正执行之间的等待偏移，可错开同时频繁变化的 Job；未指定时使用全局值。原书时点 `build` step 有 `quietPeriod` option，但没有直接的 Pipeline 全局 option/step，可考虑 Throttle Concurrent Builds 插件的 `throttle()` 模拟部分效果。

##### 3.1.6 Trigger Builds Remotely（p92）

可访问特定 Job URL 并携带 authorization token，由 hook 或脚本远程触发。启用 CSRF 防护时还需 crumb，详见输入步骤的 URL 示例。

#### 3.2 User Input（p93）

Pipeline 通过 `input` step 暂停并获取用户决定/参数。Scripted 可接受传统 Jenkins Job 的多种参数；Declarative 的 `parameters` directive 支持其中一个子集。

##### 3.2.1 input（p93）

最小示例：

```groovy
input 'Continue to next stage?'
```

- 默认显示消息与 `Proceed`/`Abort`。
- Proceed 继续；Abort 在当前点停止，状态为 `aborted`。
- Stage View 显示对话框；Console Output 显示继续/停止链接。

> [!warning] input 会占用 executor
> `input` 放在 `node` block 中时，Pipeline 暂停期间仍占用该节点 executor。审批可能持续数小时甚至数天，应避免在持有稀缺执行资源时等待人工输入。

###### 3.2.1.1 Message (`message`)（p95）

要显示的消息，也可为空：`input ''`。

###### 3.2.1.2 Custom ID (`id`)（p95）

自定义 ID 供 REST API 等外部自动化识别；不提供则自动生成唯一 ID。

```groovy
input id: 'ctns-prompt', message: 'Continue to the next stage?'
```

原书的响应 URL 格式：

```text
http://[jenkins-base-url]/job/[job_name]/[build_id]/input/Ctns-prompt/
proceedEmpty
```

或：

```text
http://[jenkins-base-url]/job/[job_name]/[build_id]/input/Ctns-prompt/
abort
```

原书特别提示 URL 中参数名首字母大写；示例 ID 代码为 `ctns-prompt`，URL 抽取文本为 `Ctns-prompt`。

###### 3.2.1.3 URLs and Crumbs（p96）

启用推荐的 CSRF 防护后，所有 POST 需带 crumb。原书命令原样保留：

```bash
CSRF_TOKEN=
 $(curl -s 'http://<username>:<password
 or token>@<jenkins base
 url>/crumbIssuer/api/xml?xpath=
concat(//crumbRequestField,":",//crumb)')
```

查看变量：

```bash
$ echo $CSRF_TOKEN
Jenkins-Crumb:0cd0babef95a70d0836c3f3e5bc4eea8
```

携带 token POST：

```bash
$ curl --user <userid>:<password or token> 
 -H "$CSRF_TOKEN" -X POST 
 -s <jenkins base url>/job/<job name>/<build number>/
input/
 <input parameter with 1st letter capped>/proceedEmpty
```

不带 crumb 会得到 HTTP `403`。

> [!warning] 安全与排版
> 示例把凭据放在 URL/命令行中，并受纸面折行影响；生产环境不得硬编码或泄露真实密码/token，应使用 Jenkins 凭据机制，并按当前 Jenkins API/CLI 规范重组命令。

###### 3.2.1.4 OK button caption (`ok`)（p96）

```groovy
input message: '<message text>', ok: 'Yes'
```

把默认 `Proceed` 按钮改为 `Yes`。

###### 3.2.1.5 Allowed submitter (`submitter`)（p96）

```groovy
input message: '<message text>', submitter: 'user1,user2'
```

- 逗号分隔用户 ID 或组名，**不要加空格**。
- 原书提醒：至少在某些情形下，不在名单中的用户仍可能有权 abort；不能把 `submitter` 简单当成完整授权边界。

###### 3.2.1.6 Parameter to store the approving submitter (`submitterParameter`)（p97）

没有其他 input 参数时，返回值变量直接得到审批者：

```groovy
def resp = input id: 'ctns-prompt', message: 
   'Continue to the next stage?', submitterParameter: 'approver'
   echo "Answered by ${resp}"
```

同时存在其他参数时，返回 map，按 `submitterParameter` 名读取：

```groovy
 def resp = input id: 'ctns-prompt', message: 
  'Continue to the next stage?', 
  parameters: [string(defaultValue: '', description: '',
  name: 'para1')], submitterParameter: 'approver'
  echo "Answered by " + resp['approver']
```

##### 3.2.2 Parameters（p97）

###### 3.2.2.1 Boolean（p98）

参数：Name、Default Value、Description；返回 `java.lang.boolean`。

```groovy
def answer = input message: '<message>', 
 parameters: [booleanParam(defaultValue: true, 
 description: 'Prerelease setting', name: 'prerelease')]
```

###### 3.2.2.2 Choice（p98）

参数：Name、Choices、Description；第一个 choice 是默认值。最简单格式是以换行分隔的单个字符串：

```groovy
def choice = input message: '<message>', 
 parameters: [choice(choices: "choice1\nchoice2\nchoice3\nchoice4\n",
 description: 'Choose an option', name: 'Options')]
```

Jenkins 2.112 之前 Snippet Generator 曾生成以下错误代码，并导致 `java.lang.IllegalArgumentException`：

```groovy
input message: '<message>', 
    parameters: [choice(choices: ['choice1', 'choice2',
    'choice3', 'choice4'],
    description: 'Choose an option', name: 'Options')]
```

> [!warning] 版本陷阱
> 遇到 Choice 参数的 `IllegalArgumentException`，应升级到 Jenkins 2.112 或更高（按原书时点），或改用换行字符串语法。不要盲信旧版 Snippet Generator 输出。

###### 3.2.2.3 Credentials（p99）

可选类型包括 Any、Username with password、Docker Host Certificate Authentication、SSH Username with private key、Secret file、Secret text、Certificate。`required: true` 只保证必须选择，**不保证该凭据有效或当前 build 有权使用**。

SSH key 示例：

```groovy
def creds = input message: '<message>', 
 parameters: [[$class: 'CredentialsParameterDefinition', credentialType: 
 'com.cloudbees.jenkins.plugins.sshcredentials.impl.BasicSSHUserPrivateKey',
 defaultValue: 'jenkins2-ssh', description: 'SSH key for access',
 name: 'SSH', required: true]]
 echo creds
```

返回并打印的是所选 credential ID。用户名密码示例：

```groovy
def creds = input message: '',  parameters: [[$class:
   'CredentialsParameterDefinition', credentialType:
   'com.cloudbees.plugins.credentials.impl.UsernamePasswordCredentialsImpl',
   defaultValue: '', description: 'Enter username and password',
   name: 'User And Pass', required: true]]
```

这不是直接输入用户名和密码，而是选择已有 credential 或新增 credential。

###### 3.2.2.4 File（p101）

```groovy
def selectedFile = input message: '<message>', 
 parameters: [file(description: 'Choose file to upload', name: 'local')]
```

返回 `hudson.FilePath`；其部分方法默认不允许 Pipeline script 使用，需管理员审批。

> [!warning] 原书明确记录的缺陷
> 在写作时，File 参数虽能选文件，但文件不会被上传或放到 File Location 指定位置。此处不是笔记推断；使用前必须核对当前 Jenkins 版本是否已修复。

###### 3.2.2.5 List Subversion tags（p101）

参数包括 Name、Repository URL、Credentials、Tag Filter、Default Value、最大标签数、按日期/名称倒序选项。Tag Filter 是正则；Default Value 只在 SVN polling 等功能需要时使用。Jenkins 会测试仓库可达性，必要时要求凭据。

```groovy
def tag = input message: '<message>', 
 parameters: [[$class: 'ListSubversionTagsParameterDefinition',
 credentialsId: 'jenkins2-ssh', defaultValue: '', maxTags: '',
 name: 'LocalSVN', reverseByDate: false, reverseByName: false,
 tagsDir: 'file:///svnrepos/gradle-demo', tagsFilter: 'rel_*']]
```

###### 3.2.2.6 Multiline String（p102）

```groovy
def lines = input message: '<message>', 
 parameters: [text(defaultValue: '''line 1
 line 2
 line 3''', description: '', name: 'Input Lines')]
```

Groovy 三引号保留跨行内容，UI 对应多行输入框。

###### 3.2.2.7 Password（p102）

```groovy
def pw = input message: '<message>', 
 parameters: [password(defaultValue: '', 
 description: 'Enter your password.', name: 'passwd')] 
```

用户输入时文本隐藏；参数包括 Name、Default Value、Description。

###### 3.2.2.8 Run（p103）

用于从指定 Job 中选择某次已执行 build。过滤范围：All Builds（含运行中）、Completed Builds、Successful Builds（含 stable 与 unstable）、Stable Builds Only。

```groovy
def selection = input message: '<message>', 
 parameters: [run(description: 'Choose a run of the project',
 filter: 'ALL', name: 'RUN', projectName: 'pipe1')]
 echo "selection is ${selection}"
```

输出形如：

```text
selection is <project name> #<run number>
```

###### 3.2.2.9 String（p103）

```groovy
def resp = input message: '<message>', parameters: [string(defaultValue: '',
   description: 'Enter response', name: 'Response')]
```

与 Password 不同，输入值不隐藏。

##### 3.2.3 Return Values from Multiple Input Parameters（p103）

| 参数数量 | `input` 返回值 |
|---:|---|
| 0 | `null` |
| 1 | 该参数的直接值 |
| 多个 | 以参数名为 key 的 map |

用户名与密码的多参数示例：

```groovy
 def loginInfo = input message: 'Login',
      parameters: [string(defaultValue: '', description: 
        'Enter Userid:', name: 'userid'),
         password(defaultValue: '',
         description: 'Enter Password:', name: 'passwd')]
       echo "Username = " + loginInfo['userid']
       echo "Password = ${loginInfo['passwd']}"
       echo loginInfo.userid + " " + loginInfo.passwd
```

> [!warning] 示例中的敏感信息
> 原书为演示 map 访问而 `echo` 密码。生产 Pipeline 不应把密码输出到日志；应使用 **Jenkins Credentials** 绑定与掩码机制。

##### 3.2.4 Parameters and Declarative Pipelines（p104）

Declarative 不适合在普通结构中创建局部变量，因此输入参数有三种路径。

###### 3.2.4.1 Using the parameters section（p104）

推荐做法是在 `pipeline` 中声明 `parameters`，运行时通过 `params.<NAME>` 访问：

```groovy
pipeline {
    agent any
    parameters {
        string(name: 'USERID', defaultValue: '', 
         description: 'Enter your userid')
    }
    stages {
        stage('Login') {
            steps {
                echo "Active user is now ${params.USERID}"
            }
        }
    }
}
```

代码中的声明还会实例化 Job 的 “This build is parameterized” 配置。

> [!info] 建议复习原书图表：第 104～105 页 - 图 3-7
> 核心结论：Declarative 参数是 Pipeline 模型的一部分，参数声明、Job 参数化 UI 与 `params` 运行时对象形成一致映射。

###### 3.2.4.2 Using the Jenkins application to parameterize the build（p105）

若 Pipeline 是 Jenkins 实例内手动创建的 Job，可在 General 中勾选 “This project is parameterized”，按传统 UI 定义参数，然后直接引用：

```groovy
pipeline {
    agent any
    stages {
        stage('Login') {
            steps {
                echo "Active user is now ${params.USERID}"
            }
        }
    }
}
```

也可把参数放在 Pipeline 前的 `properties`：

```groovy
properties ([
    parameters ([
        string(defaultValue: '', description: '', name : 'USERID')
    ])
])
pipeline {
    agent any
    stages {
        stage('Login') {
            steps {
                echo "Active user is now ${params.USERID}"
            }
        }
    }
}
```

> [!warning] 不推荐用于生产
> 这种方式只在 Jenkins 应用内特定 Job 范围工作，而且会覆盖该 Job 在 Jenkins 中已有 properties。它适合原型验证，不适合作为长期生产定义。

###### 3.2.4.3 Using a script block（p107）

`script` block 允许在 Declarative 边界内使用非声明式语法，包括定义局部变量；变量作用域被限制在 block 内，外部引用会报 `no such property`。完整示例接续下一段语料。

Declarative 中把 `input` 的返回值保存在局部变量后，只有同一 `script` block 内能访问：

```groovy
 stage ('Input') {
           steps {  
              script {
                 def resp = input message: '<message>', 
                  parameters: [string(defaultValue: '',
                  description: 'Enter response 1',
                  name: 'RESPONSE1'), string(defaultValue: '',
                  description: 'Enter response 2', name: 'RESPONSE2')]
                 echo "${resp.RESPONSE1}"
              }
              echo "${resp.RESPONSE2}"
           }
}
```

第一条 `echo` 正常；第二条在作用域外，会报 `no such property`。

需要跨 block 使用时，可写入 `env`：

```groovy
stage ('Input') {
       steps {  
              script {
                 env.RESP1 = input message: '<message>', parameters: [
                    string(defaultValue: '', description: 'Enter response 1',
                    name: 'RESPONSE1')]
                 env.RESP2 = input message: '<message>', parameters: [
                    string(defaultValue: '', description: 'Enter response 2',
                    name: 'RESPONSE2')]
                 echo "${env.RESP1}"
              }
              echo "${env.RESP2}"
           }
        }
```

- 两个独立 `input` 分别赋给 `env.RESP1`、`env.RESP2`，每个变量只含对应输入。
- 若一个 `input` 含多个参数再整体赋给环境变量，值形如 `<parameter_name>=<input_value>, ...`，之后必须自行解析。

> [!warning] 作用域与数据模型
> `script` 只放 Declarative 无法表达的最小代码；把复杂 map 字符串化塞进环境变量会引入解析和转义问题。能用 `parameters` directive 时优先用 `params`。

###### 3.2.4.4 Using external code（p108）

把输入逻辑抽到共享库 `vars/getUser.groovy`：

```groovy
#!/usr/bin/env groovy
def call(String prompt1 = 'Please enter your data', String prompt2 = 'Please 
enter your data') {
   def resp = input message: '<message>', parameters: [string(defaultValue: '', 
description: prompt1, name: 'RESPONSE1'), string(defaultValue: '', description: 
prompt2, name: 'RESPONSE2')]
   echo "${resp.RESPONSE1}"
   echo "${resp.RESPONSE2}"
   // do something with the input
}
```

加载名为 `Utilities` 的库并调用：

```groovy
@Library('Utilities')_
pipeline {
    agent any
    stages {
        stage ('Input') {
           steps {
              getUser 'Enter response 1','Enter response 2'
           }
        }
    }
}
```

Blue Ocean 编辑器主要理解 Declarative，非声明式语法可能被忽略或表现异常；将复杂逻辑移入库可保持主 Jenkinsfile 结构清晰，但也意味着不能假设可视化编辑器能完整往返编辑它。

#### 3.3 Flow Control Options（p109）

##### 3.3.1 timeout（p109）

```groovy
timeout(time:60, unit: 'SECONDS') { 
  // processing to be timed out inside this block
}
```

- 默认时间单位是分钟；只给 `time` 时按分钟解释。
- 超时抛异常；未捕获就 abort Pipeline。
- 最佳实践：所有可能暂停的 step（尤其 `input`、`waitUntil`）外包 `timeout`。

10 秒等待输入：

```groovy
node {
    def response
    stage('input') {
       timeout(time:10, unit:'SECONDS') {
          response = input message: 'User', 
           parameters: [string(defaultValue: 'user1', 
           description: 'Enter Userid:', name: 'userid')]
       }
       echo "Username = " + response
    }
}
```

若希望超时后使用默认值并继续，捕获异常：

```groovy
node {
    def response
    stage('input') {
       try {
         timeout(time:10, unit:'SECONDS') {
            response = input message: 'User', 
             parameters: [string(defaultValue: 'user1',
             description: 'Enter Userid:', name: 'userid')]
         }
       }
       catch (err) {
          response = 'user1'
       }
    }
}
```

> [!warning] 超时也是异常
> `timeout` 不是“自动跳过并继续”；它以异常终止 block。要降级继续，必须显式捕获并决定默认值，同时谨慎区分“超时”与 block 内其他真实错误。

##### 3.3.2 retry（p111）

```groovy
retry(<n>) { // processing }
```

闭包中发生异常就重试，最多 `n` 次；达到上限仍异常则 abort，除非外层再捕获。

##### 3.3.3 sleep（p111）

默认单位秒：`sleep 5` 等待 5 秒。指定单位：

```groovy
sleep time: 5, unit: 'MINUTES'
```

##### 3.3.4 waitUntil（p111）

```groovy
waitUntil { // processing that returns true or false }
```

- closure 返回 `true` 才结束等待。
- 返回 `false` 后延时重试。
- 抛异常则立即退出并报错。
- 退避从 0.25 秒开始，每轮乘 1.2：`0.25, 0.3, 0.36, 0.43, 0.51...`。

等待 marker 文件，`sh returnStatus: true` 返回退出码：

```groovy
 timeout(time:15, unit:'SECONDS') {
    waitUntil {
       def ret = sh returnStatus: true, 
         script: 'test -e /home/jenkins2/marker.txt'
       return (ret == 0)
    }
 }
```

等待 Docker 容器内 REST API 可用；异常转换为 `false`，总等待受 120 秒 timeout 限制：

```groovy
       timeout(time: 120, unit: 'SECONDS') {
          waitUntil {
             try {
                sh "docker exec ${webContainer.id} curl
                   --silent http://127.0.0.1:8080/roar/api/v1/registry 
                   1>test/output/entries.txt"
                return true
             }
             catch (exception) {
                return false
             }
          }
       }
```

> [!warning] 无限等待与错误吞没
> `waitUntil` 若永不返回 true 会无限执行，所以应套 `timeout`。把所有异常一概转换成 `false` 也可能掩盖永久配置错误；原书示例适用于“服务尚未就绪”这一可恢复前提。

> [!note] `sh` 返回值考点
> 默认 `sh` 非零退出码会抛异常；指定 `returnStatus: true` 后返回数值状态码，可用 `ret == 0` 转为轮询条件。这是 Pipeline 调试中区分“捕获输出”“捕获状态”“让异常冒泡”的关键。

#### 3.4 Dealing with Concurrency（p113）

并发有两面：不同节点并行执行测试可缩短耗时；同一 Job 的多个 build 或多个 Job 同时修改共享资源则会竞争。Jenkins 用 lock、milestone、禁并发属性与 parallel 分别处理资源互斥、淘汰过期构建、构建级串行和任务级并行。

##### 3.4.1 Locking Resources with the `lock` Step（p114）

依赖 Lockable Resources 插件。`lock` 是阻塞 step，直到闭包完成才释放资源。资源可表示 node、agent、资源集合，也可只是用于互斥的名字；全局未定义的资源名会自动添加。

锁定单一资源：

```groovy
lock('worker_node1') {
  // steps to do on worker_node1
}
```

按 label 锁定 3 个资源：

```groovy
lock(label: 'docker-node', quantity: 3) {
    // steps
}
```

- 给 label 不给 `quantity`：锁定所有匹配资源。
- `quantity` 表示“至少要预留多少个该类资源才能继续”。
- `inversePrecedence: true`：资源释放后最新 build 优先；默认按请求顺序授予。

Declarative stage 中锁定特定构建节点：

```groovy
stage('Build') {
   // Run the gradle build
   steps {
      lock('worker_node1') {
         sh 'gradle clean build -x test'
      }
   }
}
```

取得锁的日志：

```text
[Pipeline] stage
[Pipeline] { (Build)
[Pipeline] lock
00:00:02.858 Trying to acquire lock on [worker_node1]
00:00:02.864 Resource [worker_node1] did not exist. Created.
00:00:02.864 Lock acquired on [worker_node1]
[Pipeline] {
[Pipeline] tool
[Pipeline] sh
00:00:02.925 [gradle-demo-simple-pipe] Running shell script
00:00:03.213 + /usr/share/gradle/bin/gradle clean build -x test
00:00:06.671 Starting a Gradle Daemon 
...
00:00:16.887
00:00:16.887 BUILD SUCCESSFUL
00:00:16.887
00:00:16.887 Total time: 13.16 secs
[Pipeline] }
00:00:17.187 Lock released on resource [worker_node1]
[Pipeline] // lock
```

等待锁的日志：

```text
[Pipeline] // stage
[Pipeline] stage
[Pipeline] { (Build)
[Pipeline] lock
00:00:03.262 Trying to acquire lock on [worker_node1]
00:00:03.262 Found 0 available resource(s). Waiting for correct
 amount: 1.
00:00:03.262 [worker_node1] is locked, waiting...
```

##### 3.4.2 Controlling Concurrent Builds with Milestones（p115）

`milestone` 防止较旧 build 在较新 build 已越过关键点后继续推进并覆盖新状态：

```groovy
    sh "'${gradleLoc}/bin/gradle' clean build"
}
milestone label: 'After build', ordinal: 1
stage("NotifyOnFailure") {
```

规则：

1. 正常情况下 build 按 build number 顺序越过 milestone。
2. 较新 build 已通过某 milestone，较旧 build 到达时 abort。
3. 某 build 通过 milestone 时，Jenkins 会 abort 那些已通过前一 milestone、但尚未通过当前 milestone 的旧 build。
4. 旧 build 先通过时，不会因新 build 尚未通过而被 abort。
5. 若并发 build 按启动顺序到达，所有 build 都可通过。

参数 `label` 显示于 build log；`ordinal` 默认自动生成，主要在运行期间增删 milestone 时显式设置。

> [!info] 建议复习原书图表：第 116 页 - 图 3-11、图 3-12
> 核心结论：milestone 不是资源锁，而是“新鲜度闸门”；它主动取消落后的旧构建，防止旧版本在较晚时刻覆盖较新版本的部署或共享状态。

##### 3.4.3 Restricting Concurrency in Multibranch Pipelines（p117）

让 Multibranch Pipeline 同一时刻只构建一个分支，其他分支请求排队。

Scripted：

```groovy
properties([disableConcurrentBuilds()])
```

Declarative：

```groovy
options {
    disableConcurrentBuilds()
}
```

##### 3.4.4 Running Tasks in Parallel（p117）

###### 3.4.4.1 Traditional `parallel` syntax（p118）

传统 `parallel` 接收 map，key 是并行分支名，value 通常是包含 Pipeline steps 的 closure。分支各自包在不同 `node` 上可获得最佳并行度；不指定具体 node 时，Jenkins 使用空闲节点。

> [!warning] Map 是硬要求
> 传统 `parallel` 不传 map 就不会并行；而且该旧语法的 `parallel` block 内不能使用 `stage`，这与 Declarative Pipeline 1.2 新语法不同。

动态构造 map：

```groovy
node ('worker_node1') {
   stage("Parallel Demo") {
   // Run steps in parallel
      // The map we'll store the steps in
      def stepsToRun = [:]
      for (int i = 1; i < 5; i++) {
         stepsToRun["Step${i}"] = { node {
            echo "start"
            sleep 5
            echo "done"
         }}
      }
      // Actually run the steps in parallel
      //  parallel takes a map as an argument,
      parallel stepsToRun
   }
}
```

直接把 map 传给 `parallel`，在两个节点各跑一个测试：

```groovy
stage ('Test') {
// execute required unit tests in parallel
   parallel (
      master: { node ('master'){
         sh '/opt/gradle-2.7/bin/gradle -D test.single=TestExample1 test'
      }},
      worker2: { node ('worker_node2'){
         sh '/opt/gradle-2.7/bin/gradle -D test.single=TestExample2 test'
      }},
   )
}
```

这里会遇到 workspace 问题：初始 build 在其他 node 的 workspace 完成，新节点没有源码/构建文件。

###### 3.4.4.2 `stash` and `unstash`（p120）

语法：

```groovy
stash name: "<name>" [includes: "<pattern>" excludes: "<pattern>"]
unstash "<name>"
```

- `stash` 按 include/exclude 模式暂存文件并命名。
- `unstash` 在另一个 stage/node 以名称恢复副本。
- Jenkins stash 与 `git stash` 无关：Git 保存尚未提交的工作区与 index 内容；Jenkins stash 用于 Pipeline 节点间共享文件。
- 不适合大量、需版本追踪的二进制文件；这类内容应使用 Artifactory/Nexus 等 **制品仓库**。

原书跨节点示例：

```groovy
stages {
   
   stage('Source') {
      git branch: 'test', url: 'git@diyv:repos/gradle-greetings'
      stash name: 'test-source', includes: 'build.gradle,src/test/'
   }
  ...
   stage ('Test') {
   // execute required unit tests in parallel
      parallel (
         master: { node ('master') {
            unstash 'test-sources'
            sh '/opt/gradle-2.7/bin/gradle -D test.single=TestExample1 test'
         }},
         worker2: { node ('worker_node2') {
            unstash 'test-sources'
            sh '/opt/gradle-2.7/bin/gradle -D test.single=TestExample2 test'
         }},
      )
   }
}
```

> [!warning] 原文命名矛盾
> `stash` 使用名称 `'test-source'`，两个 `unstash` 却读取 `'test-sources'`，单复数不一致。按原样保留；直接运行会找不到 stash，应在实际代码中统一名称。

###### 3.4.4.3 Parallel Test Executor Plugin（p123）

插件依据一次测试运行的耗时，用 `splitTests` 把测试划成耗时大致均衡的组，再映射到 `parallel`，最好每组对应独立 node。前提：测试产生 JUnit-compatible XML，并且测试工具能读取文件形式的 exclusion list。

###### 3.4.4.4 Alternative parallel syntax for Declarative Pipelines（p123）

Declarative Pipeline 1.2（2017-09）引入结构化并行：在 stage 内用 `parallel`，每个 branch 直接定义嵌套 `stage`、自己的 `agent` 和 `steps`，无需手建 map 或显式 `node`。

```groovy
 stage('Unit Test') {
           parallel{
               stage ('Util unit tests') {
                  agent { label 'worker_node2' }
                  steps {
                     cleanWs()
                     unstash 'ws-src'
                     gbuild4 ':util:test'
                  }
                   
               }
               stage ('API unit tests set 1') {
                  agent { label 'worker_node3'}
                  steps {
                     // always run with a new workspace
                     cleanWs()
                     unstash 'ws-src'
                     gbuild4 '-D test.single=TestExample1* :api:test'
                  }
               }
               stage ('API unit tests set 2') {
                   agent { label 'worker_node2' }
                   steps {
                      // always run with a new workspace
                      cleanWs()
                      unstash 'ws-src'
                      gbuild4 '-D test.single=TestExample2* :api:test'
                   }
               }
           }
       }
```

> [!info] 建议复习原书图表：第 123～124 页 - 图 3-16、图 3-17
> 核心结论：新 Declarative 并行语法把每个并行 branch 暴露为独立子 stage，因此结构更一致、输出也按 branch 分离；传统 map 语法只显示一组聚合输出。

###### 3.4.4.5 `parallel` and `failFast`（p124）

`failFast: true` 使任一 branch 失败时终止其他正在运行的 branches：

```groovy
pipeline {
    agent any
    stages {
       stage ('Parallel') {
          steps {
             parallel (
                'group1': {
                    timestamps {
                       catchError {
                          sleep 10
                          echo 'Completed group1 processing'
                       }
                    }
                 },
                 'group2': {
                     sleep 5
                     error 'Error in group2 processing'
                 },
                 failFast: true
              )
          }
       }
    }
}
```

5 秒后 group2 用 `error` 失败，group1 原本睡眠 10 秒，会在第 5 秒被终止；去掉 `failFast` 或设为 `false`，group2 失败但 group1 会继续完成。

#### 3.5 Conditional Execution（p127）

Scripted 直接使用 Groovy/Java 条件：

```groovy
node ('worker_node1') {
    def responses = null
    stage('selection') {
        responses = input message: 'Enter branch and select build type',
         parameters:[string(defaultValue: '', description: '', 
         name: 'BRANCH_NAME'),choice(choices: 'DEBUG\nRELEASE\nTEST',
          description: '', name: 'BUILD_TYPE')]
    }
    stage('process') {
        if ((responses.BRANCH_NAME == 'master') && 
            (responses.BUILD_TYPE == 'RELEASE')) {
            echo "Kicking off production build\n"
        }
    }
}
```

Declarative 用 `when` + `allOf` + `expression`：

```groovy
pipeline {
   agent any
      parameters {
         string(defaultValue: '',
               description: '',
               name : 'BRANCH_NAME')
        choice (
            choices: 'DEBUG\nRELEASE\nTEST',
            description: '',
            name : 'BUILD_TYPE')
      }
   stages {
      stage('process') {
         when {
            allOf {
               expression {params.BRANCH_NAME == "master"}
               expression {params.BUILD_TYPE == 'RELEASE'}
            }
         }
         steps {
            echo "Kicking off production build\n"
         }
      }
   }
}
```

映射关系：`if (A && B)` ↔ `when { allOf { expression { A }; expression { B } } }`；参数由 Declarative `parameters` 预先声明并通过 `params` 访问。

#### 3.6 Post-Processing（p128）

##### 3.6.1 Scripted Pipelines Post-Processing（p129）

###### 3.6.1.1 `try-catch-finally`（p129）

```groovy
def err = null
try {
   // pipeline code
   node ('node-name') {
      stage ('first stage') {
         ...
      } // end of last stage
   }
} 
catch (err) { 
   currentBuild.result = "FAILURE"
} 
finally {
   (currentBuild.result != "ABORTED"){
       // Send email notifications for builds that failed 
       //  or are unstable
   }
}
```

- catch 中显式设置 `currentBuild.result = "FAILURE"`，使结果符合预期。
- finally 可按状态发送通知；示例排除 `ABORTED`。
- 若把 try-catch 放进 `node`，节点分配阶段抛出的错误捕获不到，也可能因此无法发送通知。
- 需要向上层传播错误时，可在 finally 再次 throw。

> [!warning] 原文代码疑似语法缺失
> `finally` 中 `(currentBuild.result != "ABORTED"){` 看起来缺少 `if`。按原文保留；实际 Groovy 应核对并修正控制语句。

###### 3.6.1.2 `catchError`（p130）

`catchError` 捕获 block 异常，把总体 build 标为失败，却从 block 后继续执行，适合失败后仍发送通知：

```groovy
node ('node-name') {
   catchError {
      stage ('first stage') {
         ...
      } // end of last stage
   }
   // step to send email notifications 
}
```

概念等价形式：

```groovy
node ('node-name') {
    try {
       stage ('first stage') {
         ...
       } // end of last stage
    } catch (err) {
       echo "Caught: ${err}"
       currentBuild.result = 'FAILURE'
    }
    // step to send email notifications 
}
```

##### 3.6.2 Declarative Pipelines and Post-Processing（p131）

`post` 可放在 stage 末尾、整个 pipeline 末尾，或两处都放。

| condition | 触发条件 |
|---|---|
| `always` | 始终执行 |
| `changed` | 当前 build 状态与上一 build 不同 |
| `success` | 当前 build 成功 |
| `failure` | 当前 build 失败 |
| `unstable` | 当前 build 为 unstable |

原书全局 post 结构：

```groovy
      }
    } // end stages
    post {
       always {
          echo "Build stage complete"
       }
       failure {
          echo "Build failed"
          mail body: 'build failed', subject: 'Build failed!',
             to: 'devops@company.com'
        }
        success {
          echo "Build succeeded"
          mail body: 'build succeeded', subject: 'Build Succeeded',
             to: 'devops@company.com'
        }
    }
} // end pipeline
```

post 不只用于通知，也可归档 artifact 等。

#### 3.7 Summary（p132）

> [!note] 第 3 章压缩结论
> 触发器决定何时开始，input/parameters 决定人工数据，timeout/retry/waitUntil 决定等待失败策略，lock/milestone/disableConcurrentBuilds/parallel 决定并发语义，when 决定条件路径，try-catch-finally/catchError/post 决定收尾。每一种机制都要明确它是“阻塞、抛异常、继续、取消旧构建，还是终止并行分支”。

---

### 第 4 章 Notifications and Reports（p133）

> [!abstract] 本章主线
> 自动化不只要执行，还要把状态主动送达，并把 Pipeline 产生的报告暴露到易访问位置。本章从基础/扩展邮件延伸到 Slack、HipChat 等协作服务，最后处理 HTML 报告发布。

#### 4.1 Notifications（p133）

通知通常放在 post-processing：Scripted 常用 `try-catch-finally`/`catchError`，Declarative 用 `post`。除邮件外，即时通信插件还能控制消息颜色等显示属性。

##### 4.1.1 Email（p134）

邮件选项位于 **Manage Jenkins → Configure System**。

###### 4.1.1.1 Jenkins Location（p134）

- **System Admin e-mail address** 是 Jenkins 发给项目所有者邮件时的预期 From 地址，必填；可只写邮箱，也可带实例名称。
- 管理员地址通常只在邮件 header 深处出现，实际表面发件人还可能受后续用户/邮件配置影响。
- **Jenkins URL** 无法由 Jenkins 自动可靠检测，虽可保留 `localhost:8080`，但通知邮件中的链接使用这里的值，因此应配置收件人可访问、可点击的 URL。

> [!info] 建议复习原书图表：第 134 页 - 图 4-1
> 核心结论：通知中的链接质量取决于 Jenkins Location，而不是收件人浏览器当前地址；生产环境若保留 localhost，邮件链接对其他用户不可用。

原书展示的邮件头片段：

```text
X-Received: by 10.55.93.197 with SMTP id r188mr35950021qkb.277.1502803051345;
 Tue, 15 Aug 2017 06:17:31 -0700 (PDT)
Received: from diyvb2 (sas08001.nat.sas.com. [149.173.8.1])
```

邮件头继续显示实际发件与 Jenkins 原始 From 的区别：

```text
 by smtp.gmail.com with ESMTPSA id 131sm6301940qki.23.2017.08.15.06.17.30
 for <bcl@nclasters.org >
 (version=TLS1 cipher=ECDHE-RSA-AES128-SHA bits=128/128);
 Tue, 15 Aug 2017 06:17:30 -0700 (PDT)
From: jenkins-demo@gmail.com
X-Google-Original-From: jenkins-notifications@myserver.com
Date: Tue, 15 Aug 2017 09:17:30 -0400 (EDT)
Reply-To: no-reply@jenkins.foo
To: bcl@nclasters.org
Message-ID: <2007092803.5.1502803050373.JavaMail.jenkins@diyvb2>
Subject: Test email #6
MIME-Version: 1.0
Content-Type: text/plain; charset=UTF-8
Content-Transfer-Encoding: 7bit
```

###### 4.1.1.2 E-mail Notification（p135）

- SMTP server 留空时默认 localhost。
- SSL 默认端口 `465`；非 SSL 默认 `25`。
- Reply-To Address 可选。
- 应使用页面底部测试邮件功能；失败常显示 Java traceback，常见原因是用户名/密码错误或收件地址错误。

> [!info] 建议复习原书图表：第 135～136 页 - 图 4-2、图 4-3
> 核心结论：先验证全局 SMTP，再调 Pipeline；否则 DSL、post 条件与邮件基础设施故障会混在一起。

###### 4.1.1.3 Sending email in pipelines（p136）

Scripted Pipeline：

```groovy
node ('worker_node1') {
  try {
      ...
    }
    currentBuild.result = 'SUCCESS'
  }
  catch (err) {
    currentBuild.result = 'FAILURE'
  }
  finally {
    mail to: 'bcl@nclasters.org',
      subject: "Status of pipeline: ${currentBuild.fullDisplayName}",
      body: "${env.BUILD_URL} has result ${currentBuild.result}"
  }
}
```

Declarative Pipeline：

```groovy
pipeline {
  agent any
  stages {
   ...
  }
  post {
    always {
       mail to: 'bcl@nclasters.org',
          subject: "Status of pipeline: ${currentBuild.fullDisplayName}",
          body: "${env.BUILD_URL} has result ${currentBuild.result}"
    }
  }
}
```

> [!warning] 必须显式考虑 build result
> Pipeline step 不一定显式设置 `currentBuild.result`；结果未设置时，邮件中可能显示 `null`。Scripted 示例因此在成功/失败路径分别赋值。Declarative 还可按 `success`、`failure` 等 post condition 拆分通知。

###### 4.1.1.4 Extended email notifications（p138）

Email Extension（email-ext）插件增加三类能力：动态 Subject/Body、按用户角色选择 Recipients、按条件定义 Triggers；但原书时点全局 trigger 只作用于 Freestyle 的 Editable Email Notifications，不直接适用于 Pipeline。

**Global configuration（p138）**：

| 选项 | 作用 |
|---|---|
| Use List-ID Email Header | 给所有邮件加 list-id，便于过滤并避开自动回复 |
| Add `Precedence: bulk` | 减少邮件系统向 Jenkins 自动回复 |
| Reply To List | 逗号分隔多个回复地址 |
| Emergency reroute | 临时把全部 Jenkins 邮件只重定向到指定收件人 |
| Excluded Recipients | 从其他机制生成的收件列表中排除地址 |

**Content（p140）**：Default Subject、Maximum Attachment Size（MB，所有附件累计）、Default Content；Default Pre-send/Post-send Script 可运行 Groovy 修改邮件前后行为。可用 `$BUILD_NUMBER`、`$PROJECT_NAME` 等 token；脚本可引用为 `${DEFAULT_PRESEND_SCRIPT}`、`${DEFAULT_POSTSEND_SCRIPT}`。

> [!warning] Pipeline 兼容缺口
> 原书时点 `emailext` 无法使用这些全局默认内容字段；pre-send/post-send script 在 Pipeline step 中也疑似失效，脚本拿不到 build 等预期对象。必须按当前插件版本验证。

**Recipients（p141）**：

| Provider | 收件人 |
|---|---|
| Culprits | 从上一个未损坏 build 到当前之间的变更提交者；若上一次失败，还包含其 culprit |
| Developers | 当前 changeset 中所有变更作者 |
| Requestor | 手动触发 build 的用户 |
| FailingTestSuspects | 测试开始失败的 build 及此前连续失败 build 的提交者/请求者 |
| FirstFailingBuildSuspects | 使 build 开始失败的可疑用户 |
| UpstreamCommitters | 触发当前 build 的上游 build 提交者 |

原书 `$class` 写法：

```groovy
emailext body: 'body goes here',
 recipientProviders: [[$class: 'CulpritsRecipientProvider'],
 [$class: 'DevelopersRecipientProvider'],
 [$class: 'RequesterRecipientProvider'], 
 [$class: 'FailingTestSuspectsRecipientProvider'],
 [$class: 'FirstFailingBuildSuspectsRecipientProvider'],
 [$class: 'UpstreamComitterRecipientProvider']],
 subject: 'subject goes here'
```

附加并压缩日志：

```groovy
attachLog: true, compressLog:true
```

包含 HTML、日志、动态结果和多种收件人的完整示例：

```groovy
emailext attachLog: true, body:
   """<p>EXECUTED: Job <b>\'${env.JOB_NAME}:${env.BUILD_NUMBER})\'
   </b></p><p>View console output at "<a href="${env.BUILD_URL}"> 
   ${env.JOB_NAME}:${env.BUILD_NUMBER}</a>"</p> 
     <p><i>(Build log is attached.)</i></p>""", 
    compressLog: true,
    recipientProviders: [[$class: 'DevelopersRecipientProvider'], 
     [$class: 'RequesterRecipientProvider']],
    replyTo: 'do-not-reply@company.com', 
    subject: "Status: ${currentBuild.result?:'SUCCESS'} - 
    Job \'${env.JOB_NAME}:${env.BUILD_NUMBER}\'", 
    to: 'bcl@nclasters.org Brent.Laster@domain.com'
```

关键语义：

- 三个双引号是 Groovy 多行字符串。
- 正文含 HTML 时，全局 email-ext content type 要设为 HTML。
- 需插值的字符串使用双引号。
- `${currentBuild.result?:'SUCCESS'}` 是 Groovy Elvis operator：结果为 null 时用 `SUCCESS`，因为 Jenkins 中 null 可表示成功。
- `replyTo` 单独设置回复地址；`to` 中多个地址以空格分隔。

##### 4.1.2 Collaboration Services（p144）

###### 4.1.2.1 Slack notifications（p144）

依赖 Slack Notification 插件，最终通过 `slackSend` 发消息。

**Setup in Slack（p144）**：先有 Slack account、team、channel，再启用 Jenkins CI integration，取得 base URL 与 token。token 不应明文放入 Jenkins 全局配置，应建 `Secret text` credential。

**Global configuration in Jenkins（p146）**：填写 base URL、team subdomain、默认 channel，并在 Integration Token Credential ID 选择凭据；此时明文 Integration Token 留空。`IsBot User?` 要配套 bot token credentials。最后用 Test Connection 验证。

> [!warning] 凭据原则
> 外部协作平台 token 是 secret，不应硬编码进 Jenkinsfile 或普通配置字段；保存为 Jenkins credential，并只引用 credential ID。

**Webhooks in Slack（p147）**：原书称新方案为 outgoing webhook，即 Slack 向 Jenkins 暴露的公共 endpoint 发送 payload；需在 Slack team 中启用 outgoing webhook，取得 token，再在 Jenkins 全局配置 token 与 endpoint。

> [!info] 建议复习原书图表：第 145～149 页 - 图 4-8～图 4-15
> 核心结论：Slack 集成分为平台侧授权与 Jenkins 侧全局配置；无论 token 还是 webhook，都必须把 secret 与 Pipeline 代码分离，并先做连接测试。

**Sending Slack notifications in a job（p149）**：

```groovy
slackSend  "Build ${env.BUILD_NUMBER} completed for ${env.JOB_NAME}."
```

带链接（原书格式）：

```groovy
slackSend "Build ${env.BUILD_NUMBER} completed for
${env.JOB_NAME}.  Details: (<${env.BUILD_URL} | here >)"
```

带颜色与链接：

```groovy
slackSend color: 'good', message: "Build ${env.BUILD_NUMBER}
 completed for  ${env.JOB_NAME}.  Details: (<${env.BUILD_URL} |
 here >)"
```

- 预定义色：`good` 深绿、`warning` 橙黄、`danger` 深红；也可用 6 位 RGB hex。
- `#000000` 黑，`#FFFFFF` 白，`#FF0000` 红，`#00FF00` 绿，`#FFFF00` 黄，`#FF00FF` 紫。
- `failOnError: true`：通知发送失败时 abort 当前运行。
- 其他参数可覆盖全局 Slack 设置，在 Pipeline Syntax 中选择 `slackSend` 并展开 Advanced 查看。

###### 4.1.2.2 HipChat notifications（p152）

依赖 HipChat Notification 插件，提供 `hipchatSend`。原书时点同时支持 v1/v2 API，推荐 v2；两种 token 都必须放进 Jenkins `Secret text` credential，HipChat 全局配置不像 Slack 那样允许明文 token。

**Setup（p152）**：v1 从 room 的 Integrations 选择 Jenkins tile 获取 token；v2 可创建带 Send Notification scope 的 personal token。

**Global configuration（p153）**：

- Server 默认 `api.hipchat.com`；私有部署时改为实际地址。
- 使用 v2 则勾选对应 checkbox，v1 留空。
- Room name 区分大小写，也可用 HipChat ID；多个值逗号分隔。
- v1 可修改 sender ID，默认 `Jenkins`。
- Card Provider 无特殊需要保持 `Default cards`。
- 用 Test configuration 验证，成功显示 `Test Notification Sent`。
- Default notifications 只有 Freestyle 加了 HipChat Notifications post-build action 且 Job 无专用通知时生效；Pipeline 已显式调用 step，因此不适用。

**Sending HipChat notifications in a job（p155）**：

```groovy
 hipchatSend "Build Started: ${env.JOB_NAME} ${env.BUILD_NUMBER}" 
```

颜色只能是 `GREEN`、`YELLOW`、`RED`、`PURPLE`、`GRAY`、`RANDOM`，默认 `GRAY`。`notify: true` 触发声音/移动端通知；`textFormat: true` 发纯文本，默认 `false` 即 HTML。

HTML 链接：

```groovy
hipchatSend "Build ${env.BUILD_NUMBER} completed for
   ${env.JOB_NAME}. Details: <a href=${env.BUILD_URL}>
   here</a>"
```

完整示例：

```groovy
 hipchatSend color: 'GREEN',
      notify: true,
      message: "Build ${env.BUILD_NUMBER} completed for
      ${env.JOB_NAME}.  Details: <a href=${env.BUILD_URL}>here</a>"
```

> [!warning] 集成时效性
> 本节记录的是出版时 Slack/HipChat API 与插件行为，外部协作服务变化快。应以插件索引和当前平台 API 为准，尤其不要默认旧 token/webhook 流程仍可用。

#### 4.2 Reports（p156）

SonarQube、JaCoCo 等工具可用 badge、图表或链接把报告整合进 Job 输出；其他工具只在 workspace 相对路径生成 HTML，跨运行查找困难。HTML Publisher 插件用 Pipeline step 发布并可归档报告。

##### 4.2.1 Publishing HTML Reports（p157）

假设 Gradle 多模块项目含 `api`、`util`，测试报告位于 `<component>/build/reports/test/index.html`。发布 API 报告：

```groovy
publishHTML (target: [
      allowMissing: false,
      alwaysLinkToLastBuild: false,
      keepAll: true,
      reportDir: 'api/build/reports/test',
      reportFiles: 'index.html',
      reportName: "API Unit Testing Results"
    ])
```

| 参数 | 行为 |
|---|---|
| `allowMissing` | `false` 时报告缺失导致 build 失败 |
| `alwaysLinkToLastBuild` | `true` 时当前 build 失败也链接最近一次成功报告 |
| `keepAll` | `true` 归档所有成功 build 报告；否则仅保留最近一次成功报告 |
| `reportDir` | 相对 Jenkins workspace 的报告目录 |
| `reportFiles` | HTML 文件名；多个以逗号分隔 |
| `reportName` | Job 输出页左侧链接名称 |

并行节点产生报告时，先 `unstash` 再在 Scripted `finally` 发布：

```groovy
  finally {
      
      unstash 'api-reports'
      
      publishHTML (target: [
         allowMissing: false,
         alwaysLinkToLastBuild: false,
         keepAll: true,
         reportDir: 'api/build/reports/test',
         reportFiles: 'index.html',
         reportName: "API Unit Testing Results"
    ])
    
      unstash 'util-reports'
      
      publishHTML (target: [
         allowMissing: false,
         alwaysLinkToLastBuild: false,
         keepAll: true,
         reportDir: 'util/build/reports/test',
         reportFiles: 'index.html',
         reportName: "Util Unit Testing Results"
    ])
   }
```

Declarative 可在 `post` 中做同类处理。

> [!info] 建议复习原书图表：第 159 页 - 图 4-22
> 核心结论：`publishHTML` 把 workspace 内部文件提升为 Job 页面稳定入口；`keepAll` 和 `alwaysLinkToLastBuild` 分别控制历史保留与失败时链接语义。

#### 4.3 Summary（p159）

> [!note] 第 4 章压缩结论
> 通知链路要分层验证：全局连接与凭据 → Pipeline step → post 条件 → 消息内容/收件人；报告链路则是生成 → 跨节点收集 → 发布 → 保留。长消息与通用通知逻辑适合封装进共享库，避免 Jenkinsfile 被字符串细节淹没。

---

### 第 5 章 Access and Security（p161）

> [!abstract] 本章主线
> Pipeline 允许调用 Groovy、Jenkins 功能与外部方法，能力边界扩大也放大误操作和恶意代码风险。本章从全局 authentication/authorization 开始，经凭据模型、RBAC、Pipeline 凭据绑定与脚本审批，最终扩展到 Vault 短期凭据。

#### 5.1 Securing Jenkins（p161）

Jenkins 2.0 之前默认关闭安全；2.0 起默认启用，安装时要求读取隐藏文件中的初始密码并创建首个用户。安全配置入口是 **Manage Jenkins → Configure Global Security**。

##### 5.1.1 Enabling Security（p162）

勾选 Enable security 后，配置两个正交维度：

| 维度 | Jenkins 名称 | 问题 |
|---|---|---|
| Authentication | Security Realm | 用户如何证明“我是谁” |
| Authorization | Authorization | 已认证用户“能做什么” |

默认情况下，登录用户拥有完全控制，匿名用户无访问。勾选 Disable remember me 会移除登录页的 “Remember me on this computer”。

> [!warning] 认证不等于安全
> 允许任何人自助注册，再给所有登录用户几乎全部权限，效果接近完全开放。安全策略必须同时审查身份来源与授权范围。

###### 5.1.1.1 Access Control—Security Realm（p163）

| Realm | 机制与适用场景 |
|---|---|
| Delegate to servlet container | 委托 Jetty/Tomcat 等容器；依赖容器配置，适合兼容既有投入；v1.163 前曾是默认 |
| Jenkins’ own user database | Jenkins 内部用户列表；适合小型基础环境；还可能包含 commit message 提到的用户；自助 signup 默认关闭 |
| LDAP | 接入企业目录，可配置多个不同 LDAP server |
| Unix user/group database | 使用宿主 Unix 用户名密码和组；用户与组同名时给组加 `@`；可能需把 Jenkins 加入 `shadow` 组 |

###### 5.1.1.2 Access Control—Authorization（p164）

| 策略 | 权限模型 | 风险/用途 |
|---|---|---|
| Anyone can do anything | 包括匿名用户在内全部可信 | 不推荐；仅极少数完全可信隔离环境 |
| Legacy mode | `admin` 全权，其余只读 | 模拟 v1.164 前行为 |
| Logged-in users can do anything | 登录后全权，可选匿名只读 | 可审计身份，但权限非常宽 |
| Matrix-based security | 用户/组 × Overall/Job/Run 等具体权限矩阵 | 精细控制；默认含 Anonymous/Authenticated Users |
| Project-based matrix authorization | 在全局矩阵外，每个项目再配置矩阵 | 可按项目限制，并选择继承 parent/global 或不继承 |

> [!info] 建议复习原书图表：第 165 页 - 图 5-2、图 5-3
> 核心结论：Matrix 把权限拆到操作粒度；Project-based Matrix 再加入资源粒度。最小权限需要同时处理全局基线与项目继承。

##### 5.1.2 Other Global Security Settings（p165）

###### 5.1.2.1 Markup formatter（p166）

Job/build description 等自由文本可选 plain text 或 Safe HTML。Safe HTML 只允许 bold、italic、hyperlink 等不应执行危险操作的构造，以降低注入风险。

###### 5.1.2.2 Agents（p166）

这里配置通过 JNLP 启动 agent 的 TCP port。通常随机端口；固定端口便于防火墙只开放一个端口。完全不用 JNLP 时选择 Disable 缩小攻击面；另可指定 JNLP protocol 版本。

###### 5.1.2.3 Prevent Cross-Site Request Forgery exploits（p166）

启用 crumb 验证，防止已登录用户被诱导执行非预期请求；代理兼容子选项用于避免 proxy 过滤 crumb trail 信息。

###### 5.1.2.4 CLI（p166）

Jenkins 2.54 起提供更安全的 HTTP/SSH 模式。旧 CLI remoting 因 Java serialization 等机制带来安全风险，且慢、难理解；`Enable CLI over Remoting` 默认关闭，只应在明确理解风险且必须兼容旧环境时开启。

###### 5.1.2.5 Plugin manager（p167）

`Use browser for metadata download` 通常关闭，让 Jenkins 自己下载插件 metadata；无明确理由不应改为浏览器下载。

###### 5.1.2.6 Access Control for Builds（p167）

Authorize Project 插件允许每个项目指定以何种授权身份运行 build：全局部分决定项目可选的授权用户类型；Job 页面增加 Authorization 项，选择实际运行身份。

###### 5.1.2.7 Hidden security warnings（p168）

Jenkins 2.40 起可直接显示 update site 针对已安装组件的安全警告。列表中勾选的 warning 显示，未勾选的隐藏。另有 agent-to-master access control，限制 agent 可发给 controller 的命令；如插件确需特殊交互，可调整规则。

> [!warning] 不要把“隐藏警告”当成“修复风险”
> 取消勾选只影响显示，不会修补漏洞。正确处理是评估受影响组件并升级、移除或缓解。

###### 5.1.2.8 SSH server（p169）

Jenkins 可作为 SSH server 执行部分 CLI 命令，某些插件也会使用。需要时配置固定端口以简化防护，或随机端口避冲突；不用时 Disable，避免暴露开放端口。

#### 5.2 Credentials in Jenkins（p170）

Credentials 插件随 Jenkins 安装，供用户管理凭据，也提供插件 API 以存取 credential。

| 凭据类型 | 示例用途 |
|---|---|
| Username with password | SCM 访问；可作为一个组合项或分开使用 |
| Docker certificates directories | 原书时点已 deprecated |
| Docker host certificate authentication | Docker daemon TLS |
| SSH username with private key | 部署到服务器 |
| Secret ZIP/file | 文件形式秘密 |
| Secret text | API token、随机字符串 |
| Certificate | Java KeyStore 中证书/证书链 |

Jenkins 默认使用内部加密 credential store，也可通过 Credentials API 接入外部 store。

> [!warning] `JENKINS_HOME` 是根信任边界
> 内部 credential store 位于 `JENKINS_HOME`，加密密钥也在该目录，尤其是 `JENKINS_HOME/secrets`。攻击者若取得文件系统访问，可同时拿到密文与密钥；因此 UI 权限控制不能替代主机文件系统保护。

Credential 还绑定 **context**。Jenkins 自身是 root context；Job、用户、build agent、folder 是下级 context，插件也可定义新 context。context 层级决定 credential 可见范围。

##### 5.2.1 Credential Scopes（p171）

| Scope | 可见性与用途 |
|---|---|
| `System` | root/Jenkins 系统级；只暴露给系统与后台任务，如连接 build node/agent |
| `Global` | 默认；对当前 context 及所有 child contexts 可见，通常用于让 Job 使用 |
| `User` | 每用户；仅当 Jenkins thread 以该用户身份认证时可用 |

> [!warning] 名称误区
> Global 不一定是“整个 Jenkins 无条件可见”，而是从其所属 context 向下可见；System 反而更靠近 root，却不应暴露给普通 Job。

##### 5.2.2 Credential Domains（p172）

Domain 用共同名称分组 credential，并通过 hostname、URL pattern 等 specification 限定适用目标。Jenkins 至少有 global domain；它没有 specification，因此可用于任意目标。自建 domain 若不设置 specification，效果等同 global domain。

##### 5.2.3 Credential Providers（p172）

| Provider | Context / Scope | UI 路径 |
|---|---|---|
| System credentials provider | root；System、Global | Jenkins → Credentials → System |
| User credentials provider | per-user；User；其他用户不可见 | Jenkins → `<username>`/People → Credentials → User |
| Folder credentials provider | per-folder；对 folder 及 children 使用 Global scope | Jenkins → `<folder>` → Credentials → Folder |
| BlueOcean credentials provider | Blue Ocean 界面及从中创建/访问的 item | Blue Ocean 上下文 |

所有 provider 都可与 credential domain 配合。

##### 5.2.4 Credential Stores（p172）

Provider 通过 store 向 Jenkins 暴露 credential。store 绑定具体 context，可属于 global domain 或自定义 domain，并支持一组 domains。内部 store 保存真实 credential；外部 store 可能只是平面引用，也可能提供 metadata、query、租约等高级服务（如 Vault）。

#### 5.3 Administering Credentials（p173）

Configure Credentials 可控制：允许 Jenkins 解析哪些 provider、哪些 credential type，以及特定 provider 包含/排除哪些 type。

##### 5.3.1 Selecting Credential Providers（p173）

默认 `All available`；选择 `Exclude selected` 或 `Only selected` 后，用 checkbox 构造 provider 黑名单或白名单。

##### 5.3.2 Selecting Credential Types（p174）

同样默认 `All available`；可按类型 `Exclude selected` 或 `Only selected`，限制 Jenkins 可解析与配置的凭据种类。

##### 5.3.3 Specifying Credential Types by Provider（p174）

Restrictions 区域可为指定 provider 逐项 include/exclude credential type，进一步收紧组合；此项可选，多个 provider/type 的规则需分别添加。

##### 5.3.4 Limiting Access for Build Jobs（p175）

Jenkins 内部操作与系统连接多以 System 级权限运行，但 build Job 通常不应获得同等权限。Authorize Project 插件在全局安全页和每个 Job 增加控制，选择 Job 的运行授权身份。

#### 5.4 Creating and Managing Credentials（p175）

每个拥有 credential store 的 context 都会出现 Credentials 操作：系统入口在 Jenkins 顶层，用户入口在 People → 用户，folder 入口在目标 folder。

凭据页面三块信息：

1. 当前及 parent context 可用 credentials：Type、Provider、Store、Domain、ID、Name。
2. 当前 context stores：Provider、Store、Domains。
3. parent context stores：同样三列。

同 ID credential 若被 parent context 的条目遮蔽，表中会灰显。

##### 5.4.1 Context Links（p178）

| 对象 | 点击链接 | 点击下拉箭头 |
|---|---|---|
| Store | 查看 store 内 domains | 新建 domain |
| Built-in domain | 查看该 domain credentials | 新建 credential |
| Custom domain | 查看 credentials | 新建 credential、配置或删除 domain |
| Credential | 查看 usage 记录 | 更新、移动或删除 credential |

> [!warning] 移动限制
> 原书时点 credential 只能在**同一 store 的 domains 之间移动**，不能跨 store 移动。

##### 5.4.2 Adding a New Domain and Credential（p179）

1. 从 context link 或 Credentials 菜单进入 Add Domain。
2. 填 Domain Name、Description。
3. 选择 Specification 类型，例如 Hostname，并配置 pattern。
4. 新建 credential，选择 username/password、SSH key、secret file 等 kind。
5. 填真实访问值、ID 与 description。
6. 建议显式给简短有语义的 ID；不填会生成很长的随机 ID，Jenkinsfile 手工引用困难。

> [!info] 建议复习原书图表：第 179～181 页 - 图 5-17～图 5-21
> 核心结论：domain specification 不是装饰分类，而是候选过滤器；credential ID 是 Pipeline 稳定引用，因此应可读但不能包含秘密本身。

##### 5.4.3 Using the New Domain and Credential（p181）

示例 domain 的 hostname pattern 是 `*-ec1.mysite.com`。新建 SSH agent 时输入 `primary-ec1.mysite.com`，匹配后该 domain 的 SSH credential 出现在下拉列表；不匹配则不出现。无论匹配与否，global domain credential 默认仍可选。

> [!info] 建议复习原书图表：第 181～182 页 - 图 5-22、图 5-23
> 核心结论：domain 通过目标属性缩小可选凭据集合，减少错用；它不是单独的授权系统，global domain 仍会提供广泛候选。

#### 5.5 Advanced Credentials: Role-Based Access（p183）

Role-based Authorization Strategy 插件把权限集合定义为 role，再把用户/组加入 role：

| Role 类型 | 范围 |
|---|---|
| Global roles | 跨项目，包含 Job、Run、SCM 等权限 |
| Project roles | 针对匹配项目的 Job/Run 权限 |
| Slave roles | 管理匹配 node 的权限；Assign 页称 Node roles |

插件还提供 Role Strategy Macros，按 item 特征决定 role 适用对象。

##### 5.5.1 Basic Use（p183）

安装插件并启用 Jenkins security 后：

1. 在 Global Security → Authorization 选择 **Role-Based Strategy** 并保存。
2. Manage Jenkins 出现 **Manage and Assign Roles**。
3. 入口包含 Manage Roles、Assign Roles、Role Strategy Macros。

##### 5.5.2 Manage Roles（p185）

权限矩阵的行是 role，列是 Overall、Credentials、Agent 等类别中的具体权限。勾选授予，取消撤销。Project/Slave role 还必须提供正则 pattern，分别匹配完整项目名（含 folder path）或 node name；Global role 无 pattern。

###### 5.5.2.1 Defining Role Patterns（p185）

- pattern 是正则且默认区分大小写。
- 名称以 `Daily` 开头可用原书示意 `Daily-*`。
- 不区分大小写可加 `(?i)`，如 `(?i)Daily-*`。

> [!warning] 原书正则示例需谨慎
> 在标准正则中 `Daily-*` 表示 `Daily` 后跟零个或多个连字符，不等于“任意后缀”；常见意图通常写作 `Daily-.*`。此处原样记录原书示例，不擅自改写，实际配置应测试匹配结果。

###### 5.5.2.2 Global role example（p186）

默认 `admin` 有全部权限。新增 `job-admin` 时只授予管理 Job 所需权限，避免复制全局 admin。还应建立面向 built-in `authenticated` group 的基础 role，例如仅 `Overall/Read`，否则已登录用户未必有基本入口。

###### 5.5.2.3 Project example（p187）

以 daily/weekly 项目为例，创建 `daily-job-admin` 并让 pattern 匹配以 daily 开头的项目/目录，再授予相应管理权限；另建 weekly admin 和普通 daily/weekly user roles。

> [!warning] 权限优先级
> Global role 中已授予的权限会覆盖 Project role 中的缺失项，后者不能“拒绝”前者。若项目 role 用于增量授权，Global 只给所有人共同需要的最小基线，再在 Project role 增加权限。

###### 5.5.2.4 Slave role example（p188）

为名称以 `node-day` 开头的节点建立管理 role，再按矩阵授予 node 管理权限；weekly 节点同理。这样项目管理权与节点管理权可分离。

##### 5.5.3 Assign Roles（p190）

Assign Roles 页的现代名称映射：`Item roles` = Manage Roles 中的 `Project roles`；`Node roles` = `Slave roles`。每节行是用户/组、列是已定义 role；输入用户/组名、Add，再勾选角色。内建 `authenticated` group 可直接输入并分配基础 role。

###### 5.5.3.1 Dealing with invalid users（p192）

表单初始允许任意名称，保存时才验证。无效用户/组回到页面后带删除线，可点行两端红色 `X` 删除。

###### 5.5.3.2 Verifying the roles setup（p192）

不要只看矩阵，应以不同测试账户登录验证：全 Job admin 能看全部项目；day admin 仅看 daily 且有 Configure；day 普通用户仅看 daily 且无 Configure。

##### 5.5.4 Role Strategy Macros（p194）

原书时点仅列出 `BuildableJob` macro，用于只匹配可构建 Job（disabled Job 通常不可构建，没有 Build Now）。在 Manage Roles 的 Role 字段以 `@` 前缀引用，例如 `@BuildableJob`；Applicable Role Types 指示可用于哪类 role，本例是 Project role。

> [!info] 建议复习原书图表：第 194～195 页 - 图 5-44～图 5-48
> 核心结论：普通 weekly role 能看到 disabled 的 weekly Job；分配 `@BuildableJob` role 后只看到实际可构建项目。Macro 把静态名称匹配扩展为按对象状态筛选。

#### 5.6 Working with Credentials in the Pipeline（p196）

##### 5.6.1 Username and Password（p196）

先安装 Credentials Binding 插件，并在 Jenkins 创建 username/password credential。绑定模板：

```groovy
withCredentials([usernamePassword(credentialsId: '<ID>',
 passwordVariable: '<variable to hold password>',
 usernameVariable: '<variable to hold username>')])
```

`credentialsId` 选定凭据，用户名与密码只在 block 对应变量中暴露。

##### 5.6.2 SSH Keys（p196）

```groovy
withCredentials([sshUserPrivateKey(credentialsId: '<credentials-id>', 
  keyFileVariable: 'MYKEYFILE',
  passphraseVariable: 'PASSPHRASE',
  usernameVariable: 'USERNAME')])
   {
     // some block
   }
```

替代方式是安装 SSH Agent 插件：

```groovy
sshagent([<credentials id>]) { }
```

##### 5.6.3 Token Credentials（p197）

```groovy
node {
  withCredentials([string(credentialsId: '<token>', variable: 'TOKEN')]) 
  {
    sh '''
      set +x
      curl -H "Token: $TOKEN" https://some.api/
    '''
  }
}
```

- shell 三引号容纳多行脚本。
- `set +x` 禁止 shell 把含 token 的命令展开打印到日志。
- 其他 credential 类型可用 Snippet Generator 选择 `withCredentials` binding。

> [!warning] 掩码不是无限安全
> 凭据只应在最小 block 内暴露；必须避免 Groovy 字符串提前插值、命令 tracing、归档含秘密文件或把变量显式 `echo`。原书示例用单引号三引号让 `$TOKEN` 在 shell 内展开。

#### 5.7 Controlling Script Security（p198）

Script Security 插件应对 Pipeline 可执行任意脚本的风险。Declarative 的固定结构减少任意 Groovy，但不能取代权限控制。默认只有 `Overall/Administer` 可任意写/跑脚本；其他用户受 script approval 与 Groovy Sandbox 约束。

> [!warning] Deprecated dangerous permissions
> 旧版曾有 `Overall/Run Scripts`、`Overall/Upload Plugins`、`Overall/Configure Update Center`，因威力接近 Administer 被弃用。原书指出可设系统属性恢复，但这是不安全兼容开关：
>
> `org.jenkinsci.plugins.rolestrategy.permissions.DangerousPermissionHandlingMode.enableDangerousPermissions=true`

##### 5.7.1 Script Checking（p199）

管理员创建/保存的 script 自动批准并加入 approved list，此后任何人可运行。非管理员运行未在列表中的 script 会被禁止并等待管理员审批；原因是脚本可访问 Jenkins 内部对象，例如 `rawBuild`，既有安全风险也有技术风险。

##### 5.7.2 Script Approval（p200）

未批准 script 的请求进入队列。管理员到 **Manage Jenkins → In-process Script Approval**，对完整 script 选择 approve 或 deny。

##### 5.7.3 Groovy Sandboxing（p201）

勾选 Pipeline 编辑区底部 **Use Groovy Sandbox** 后：

- 只调用 Jenkins whitelist 方法的脚本无需逐个批准。
- 调用非白名单 method 时立即阻止，并把 method signature 放入审批队列。
- 管理员可选 Approve、Deny、Approve assuming permission check。
- `Approve assuming permission check` 仅在真实用户调用且其 Jenkins 权限允许该操作时放行；批准后签名进入内部 whitelist。

> [!info] 建议复习原书图表：第 199～202 页 - 图 5-51～图 5-57
> 核心结论：完整 script approval 信任整段代码；Sandbox 则按 method signature 放行。后者降低重复审批，但批准高危签名仍可能扩大所有沙箱脚本的能力。

#### 5.8 Using Jenkins Credentials with Vault（p203）

**HashiCorp Vault** 不只是存 secret，还提供 lease、key revocation、token generation、audit 与多种 auth backend。Jenkins 通过 backend 认证，获得临时 token，再在 Pipeline 拉取 credential。

##### 5.8.1 Approach（p204）

原书用 CLI + Vault dev mode 演示，并在 Jenkins 使用 Vault plugin；也可通过 REST API 或 shell。dev mode 仅用于实验，不能用于生产。

##### 5.8.2 Setup（p204）

```bash
vault server -dev
```

Dev mode 启动即 unsealed；默认模式为 sealed，需要重建 master key 后才能解密。

```bash
export VAULT_ADDR='http://127.0.0.1:8200'
```

##### 5.8.3 Creating a Policy（p204）

Vault 可类比文件系统，以 `secret` 为 root path；policy 定义 path 上 `read`、`list` 等 capabilities。

```bash
echo 'path "secret/example" {
   capabilities = ["read", "list"]
}' | vault policy-write jenkins-example -
```

预期输出：

```text
Policy 'jenkins-example' written.
```

##### 5.8.4 Authentication（p205）

Jenkins 不直接获得路径权限，而是得到绑定 policy 的 token；token 类似登录 session。Vault auth backend 负责两件事：处理不同认证类型；给用户分配 policies 与 identity。可用 GitHub、Google Cloud、Kubernetes、AWS、LDAP 等 backend，Jenkins 服务通常用 AppRole。

###### 5.8.4.1 AppRole（p205）

启用：

```bash
vault auth-enable approle
```

输出：

```text
Successfully enabled 'approle' at 'approle'!
```

AppRole 需要 `role-id`（角色）与短期 `secret-id`（临时访问 secret 的 token）。把 role 绑定前述 policy，并设置 TTL：

```bash
vault write auth/approle/role/jenkins-example
 secret_id_ttl=200m token_ttl=20m token_max_tll=40m
 policies=jenkins-example
```

```text
Success! Data written to: auth/approle/role/jenkins-example
```

> [!warning] 原文参数疑似拼写错误
> 命令写的是 `token_max_tll=40m`，通常 TTL 缩写应为 `ttl`。按原文保留，实际执行前需核对 Vault 版本命令。

读取 role-id：

```bash
vault read auth/approle/role/jenkins-example/role-id
```

```text
Key     Value
---     -----
role_id 5e50c99a-1b96-e747-f310-81451b78977c
```

建立允许生成 secret-id 的 policy：

```bash
echo 'path "auth/approle/role/jenkins-example" {
  capabilities = ["read", "create", "update"]
}' | vault policy-write jenkins -
```

```text
Policy 'jenkins' written.
```

生成 secret-id：

```bash
vault write auth/approle/role/jenkins-example
  secret_id_ttl=100m
  token_ttl=200m token_max_ttl=300m
  policies=jenkins-example
vault write -f auth/approle/role/jenkins-example/secret-id
```

```text
Key                     Value
---                     -----
secret_id               eba9887f-afa7-5e0a-9b55-5cfbf1668a6d
secret_id_accessor      2323f05f-5312-895a-3902-46250cbed6a4
```

`secret_id_accessor` 可查询 secret-id 属性或删除它，而无需分享 secret-id 本体。

> [!warning] 示例值不可复用
> 上述 UUID 是书中演示输出，不是可用凭据。真实 role-id/secret-id 不应进入 Jenkinsfile、日志或笔记库。

##### 5.8.5 Using Vault in Jenkins（p207）

安装 Vault plugin 后可选：Vault AppRole credential、Vault GitHub Token credential（原书时点需 PAT，不用 OAuth）、Vault Token credential、Vault Token File credential。

- AppRole credential 填 role-id、secret-id，适合服务认证。
- secret-id 有有限生命周期，静态保存只适合足够长寿命的 ID。
- Token File 让 Jenkins 从文件读 token，外部进程可在过期前刷新文件；自动轮换更平滑，但文件暴露也降低安全性。
- 全局配置位于 Manage Jenkins → Configure System：填写 Vault URL，选择 credential。
- Folder 也可单独配置 Vault Plugin，实现范围化覆盖。

###### 5.8.5.1 Using Vault in a Pipeline（p209）

定义 secret path、key 与目标环境变量；原书时点似乎不支持 Declarative：

```groovy
// define the secrets we want to access and the env variables
// we want to put the retrieved values in
def secrets = [
  [$class: 'VaultSecret', path: 'secret/example', secretValues: 
    [[$class: 'VaultSecretValue', envVar: 'msg', vaultKey: 'value']]
]]
```

通过 `wrap` 注入：

```groovy
// inside this block our credentials will be accessible as env variables
wrap([$class: 'VaultBuildWrapper', vaultSecrets: secrets]) {
  def myMsg = "The message is $msg"
  ...
}
```

`wrap` 调用 Freestyle 中的 build wrapper/environment configuration，只在 block 内建立环境。

Pipeline 也可提供局部 Vault 配置：

```groovy
 def configuration = [$class: 'VaultConfiguration',
                       vaultUrl: 'http://127.0.0.1:8200',
                       vaultCredentialId: 'approle-example']
```

```groovy
// inside this block our credentials will be accessible as env variables
wrap([$class: 'VaultBuildWrapper', configuration: configuration, 
vaultSecrets: secrets]) {
  def myMsg = "The message is $msg"
  ...
}
```

#### 5.9 Summary（p210）

> [!note] 第 5 章压缩结论
> Jenkins 安全是多层组合：Security Realm 做认证，Authorization/RBAC 做最小权限，credential context/scope/domain/provider/store 控制秘密候选与可见性，`withCredentials`/Vault 限定运行时暴露，Script Approval/Sandbox 限制代码能力。还必须保护 `JENKINS_HOME`、关闭不用的端口/旧协议并持续处理安全公告。

---

### 第 6 章 Extending Your Pipeline（p211）

> [!abstract] 本章主线
> **共享库**把共用函数、约定与复杂实现从 Jenkinsfile 抽离到 SCM：统一调用方式、形成高级构件、隐藏复杂度，并用 convention over configuration 降低每条 Pipeline 的装配成本。

#### 6.1 Trusted Versus Untrusted Libraries（p211）

| 类型 | 能力 | 治理要求 |
|---|---|---|
| Trusted library | 可调用任意 Java、Jenkins API、插件和 Groovy 方法 | 修改权限必须严格受 SCM 权限与评审控制；可能造成破坏的代码应放在这里并接受监督 |
| Untrusted library | 只能调用受限方法，不能自由访问 Jenkins 内部对象 | 在 Groovy Sandbox 运行；非 whitelist 方法停止执行并等待管理员审批 |

Library 的 scope 影响 trust：Jenkins root 配置的 global library 对全部 Job 可用且受信任；folder 等特定 Job 集合范围配置的 library 不受信任。

> [!warning] “Trusted”不是代码质量标签
> 它表示绕过 Sandbox、拥有高权限 API 能力。把未经严格评审的仓库设成 trusted，相当于把 Jenkins 控制面能力交给该仓库提交者。

#### 6.2 Internal Versus External Libraries（p212）

本节完整内容接续下一段语料。

共享库按源码仓库位置还分为 internal 与 external；internal 是 Jenkins 实例自带仓库的旧式方案，external 是更常见的独立 SCM 仓库。

##### 6.2.1 Internal Libraries（p212）

Jenkins 2 内部 Git 仓库固定名 `workflowLibs.git`，用于内部库或测试；其中内容对所有 script 都是 trusted，push 用户必须有管理权限。

###### 6.2.1.1 SSH access（p213）

1. Manage Jenkins → Configure Global Security 配置 SSHD 高位端口，避免 privileged port。
2. 在 `http://<jenkins-url>/user/<userid>/configure` 的 SSH Public Keys 添加用户公钥。
3. 克隆：

```bash
git clone ssh://<userid>@<system-name>:<port>/workflowLibs.git
```

原书实例：

```bash
git clone ssh://jenkins2@localhost:22222/workflowLibs.git
```

###### 6.2.1.2 HTTP access（p214）

```bash
git clone http://localhost:8080/workflowLibs.git
```

可能报：

```text
Error: RPC failed; HTTP 403 curl 22 The requested URL 
returned error: 403 No valid crumb was included in the
 request
fatal: The remote end hung up unexpectedly
```

原书建议先重新登录；仍失败时可临时关闭 CSRF 防护。

> [!warning] 不应以关闭 CSRF 作为常态修复
> 这是书中针对旧版 internal Git 的权宜说明。生产环境应优先修复认证/crumb/插件兼容问题，并保持 CSRF 防护开启。

初次克隆为空，创建 master：

```bash
cd workflowLibs
git checkout -b master
```

##### 6.2.2 External Libraries（p215）

配置三要素：library name（脚本引用名）、SCM retrieval、可选 default version（branch/tag）。

- `Load implicitly`：每个 Pipeline 自动加载。
- `Allow default version to be overridden`：允许脚本指定版本：

```groovy
@Library('libname@version')_
```

- `Include @Library changes in recent job changes`：library 变更进入 build changeset；annotation 可覆盖：

```groovy
@Library(value="libname[@version]", changelog=true|false)
```

###### 6.2.2.1 Getting a Library from the Source Repository（p216）

**Modern SCM** 使用新版 API 按名称获取指定版本，大多数 SCM plugin 已支持，优先选择。

**Legacy SCM**：在 SCM specification 某处加入：

```text
${library.<your library name>.version}
```

Git 可放 refspec，SVN 可放 URL 末尾，使 Jenkins 展开为目标版本。Branch Specifier 可是 branch/tag；Git tag 推荐全限定 `refs/tags/<tag>`。可 Add Branch 拉多个分支，再由 default version 选择默认。若永远取固定 branch 最新代码，某些情况下可省版本占位符。

#### 6.3 Using Libraries in Your Pipeline Script（p217）

##### 6.3.1 Automatic Downloading of Libraries from Source Control（p218）

每次 Job 开始时，Jenkins 自动取得 internal `workflowLibs.git` 与已声明 external libraries 的正确内容，放到本次运行 workspace。

##### 6.3.2 Loading Libraries into Your Script（p218）

Internal global library 有内容就自动加载；external 可设 implicit。implicit 后仍可导入特定 methods：

```groovy
// importing a collection of methods
import static org.demo.Utilities.*
```

###### 6.3.2.1 The `@Library` annotation（p219）

基本语法：

```groovy
@Library('<libname>[@<version>]')_ [<import statement>]
```

规则：name 必需；version 前加 `@`，可为 tag/branch/revision；可接 import 限定方法；不写 import 默认导入全部，但 annotation 后必须用 `_` 作为被注解占位；一次可逗号分隔多个库。

```groovy
// Load the default version of a library
@Library('myLib')_
// Override the default version and load a specific version of a library
@Library('yourLib@2.0')_
// Accessing multiple libraries with one statement
@Library(['myLib', 'yourLib@master'])_
// Annotation with import
@Library('myLib@1.0') import static org.demo.Utilities.*
```

Annotation 放在 Scripted 的 `node` 或 Declarative 的 `pipeline` 之前。Declarative 虽支持，但 block 外代码可能混淆，优先其他加载方式。

###### 6.3.2.2 The `library` step（p220）

Jenkins 2.7 起可在 Pipeline 任意位置动态加载，参数可使用变量：

```groovy
library "<libname>[@<version>]"
```

```groovy
library "<libname>@$<BRANCH_NAME>"
```

###### 6.3.2.3 The `libraries` directive（p220）

Declarative 原生写法：

```groovy
pipeline {
     agent any
     libraries {
        lib("mylib@master")
        lib("alib")
    }
    stages {
       ...
```

#### 6.4 Library Scope Within Jenkins Items（p221）

Folder、Multibranch Pipeline、GitHub Organization、Bitbucket Team/Project 都可定义仅作用于本范围的 library。root implicit library 对所有 Job 可用；folder implicit 只自动注入该 folder 下 Job。局部范围库一律 untrusted，在 Groovy Sandbox 中运行。

> [!info] 建议复习原书图表：第 221 页 - 图 6-8
> 核心结论：library scope 同时决定可见性与信任模型；global/root 扩散最广且 trusted，局部库更隔离但受 Sandbox 限制。

#### 6.5 Library Structure（p221）

共享库顶层固定三棵目录：

| 目录 | 内容 |
|---|---|
| `src/` | 标准 Java package 目录结构下的 Groovy class/code，加入 classpath |
| `vars/` | 全局变量与可像 DSL step 一样调用的脚本；可配同名 `.txt` 文档 |
| `resources/` | 外部库需要的非 Groovy 文件，以字符串加载 |

##### 6.5.1 Sample Library Routine（p222）

目标一：调用全局 Gradle 并加 timestamps。

```groovy
timestamps {
      <path-to-gradle-home>/bin/gradle <tasks>
}
```

目标二：执行命令、捕获 stdout、trim 后输出：

```groovy
def commandOutput
timestamps {
   commandOutput = sh(script: "${<command-to-run>}", 
   returnStdout: true).trim()
}
echo commandOutput
```

###### 6.5.1.1 `src`（p223）

简单 package method：

```groovy
// org.demo.buildUtils
package org.demo
def timedGradleBuild(tasks) {
   timestamps {
      sh "${tool 'gradle3.2'}/bin/gradle ${tasks}"
   }
}
```

调用：

```groovy
def myUtils = new org.demo.buildUtils()
git "<gradle project to clone>"
myUtils.timedGradleBuild("clean build")
```

封装为 class，通过构造函数传 `steps`：

```groovy
// org.demo.buildUtils
package org.demo
class buildUtils implements Serializable {
    def steps
    buildUtils(steps) { this.steps = steps}
       def timedGradleBuild(tasks) {
       def gradleHome = steps.tool 'gradle3.2'
       steps.timestamps {
            steps.sh "${gradleHome}/bin/gradle ${tasks}"
       }
    }
}
```

class 必须 `implements Serializable`，Pipeline 停止/重启时才能保存状态。调用：

```groovy
@Library('bldtools') import org.conf.buildUtils.*
def bldtools = new buildUtils(steps)
node {
      git "<gradle project to clone>"
      bldtools.timedGradleBuild 'clean build'
}
```

同时传入 `env` 和 `steps`：

```groovy
// org.demo.buildUtils
package org.demo
class buildUtils implements Serializable {
    def env
    def steps
    buildUtils(env,steps) {
       this.env = env
       this.steps = steps
    }
    def timedGradleBuild(tasks) {
       def gradleHome = steps.tool 'gradle3.2'
       steps.sh "echo Building for ${env.BUILD_TAG}"
       steps.timestamps {
          steps.sh "${gradleHome}/bin/gradle ${tasks}"
       }    
    }
}
```

更简单的是把整个 script object 传给 static method：

```groovy
// org.demo.buildUtils
package org.demo
class buildUtils {
   static def timedGradleBuild(script,tasks) {
      def gradleHome = script.tool 'gradle3.2'
      script.sh "echo Building for ${script.env.BUILD_TAG}"
      script.timestamps {
         script.sh "${gradleHome}/bin/gradle ${tasks}"
      }    
   }
}
```

```groovy
@Library('<library-name>') import static org.demo.buildUtils.*
node {
    git "<gradle project to clone>"
    timedGradleBuild this, 'clean build'
}
```

###### 6.5.1.2 `vars`（p225）

basename 必须是合法 Groovy identifier；同名 `<basename>.txt` 可写 Markdown/HTML 帮助。

```groovy
// vars/timedCommand.groovy
def setCommand(commandToRun) {
    cmd = commandToRun
}
def getCommand() {
    cmd
}
def runCommand() {
   timestamps {
      cmdOut = sh (script:"${cmd}", returnStdout:true).trim()
   }
}
def getOutput() {
   cmdOut
}
```

`cmd`、`cmdOut` 是按需创建对象，不是字段。调用：

```groovy
node {
      timedCommand.cmd = 'ls -la'
      echo timedCommand.cmd 
      timedCommand.runCommand()
      echo timedCommand.getOutput()
}
```

同名 `.txt` 在变量代码至少成功执行一次后，内容进入 Pipeline Syntax → Global Variable Reference，实现库 API 自文档化。

**像 step 一样调用 global variable**：定义 `call`。

```groovy
// vars/timedCommand2
def call (String cmd) {
   timestamps {
      cmdOutput = echo sh (script:"${cmd}", returnStdout:true).trim()
   }
   echo cmdOutput
   writeFile
}
```

加入日志路径：

```groovy
// vars/timedCommand2
def call (String cmd, String logFilePath) {
   timestamps {
      cmdOutput = sh (script:"${cmd}", returnStdout:true).trim()
   }
   echo cmdOutput
   writeFile file: "${logFilePath}", text: "${cmdOutput}"
}
```

```groovy
timedCommand2 'ls -la', 'listing.log'
```

接收 closure：

```groovy
// vars/timedCommand3
def call(Closure commands) { 
   timestamps {
      commands() 
   }
}
```

```groovy
timedCommand3 {
       def content = readFile file: '<path to huge datafile>' 
       sh "<some processing on content>"      
       writeFile file: '<path to transformed file>', text: content
       echo "Done"
}
```

按平台包 node：

```groovy
// vars/timedCommandWindows.groovy
def call(Closure commands) { 
   node('windows') {
       timestamps {
          commands() 
       }
   }
}
// vars/timedCommandLinux.groovy
def call(Closure commands) { 
   node('linux') {
       timestamps {
          commands() 
       }
   }
}
```

用 closure delegate 收集命名配置：

```groovy
// vars/timedCommand4.groovy
def call(body) {
    // collect assignments passed in into our mapping
    def settings = [:]
    body.resolveStrategy = Closure.DELEGATE_FIRST
    body.delegate = settings
    body()
    // now, time the commands
   timestamps {
      cmdOutput = echo sh (script:"${settings.cmd}", returnStdout:true).trim()
   }
   echo cmdOutput
   writeFile file: '${settings.logFilePath}', text: '${cmdOutput}'
}
```

```groovy
node {
    timedCommand4 {
        cmd = 'sleep 5'
        logfilePath = 'log.out'
    }
}
```

> [!warning] 原文示例存在变量/插值矛盾
> 调用处写 `logfilePath`（小写 f），实现读取 `settings.logFilePath`（大写 F）；`writeFile` 又用单引号 `'${...}'`，Groovy 不会插值。按原文保留，实际使用需统一名称并改为可插值字符串。

###### 6.5.1.3 `resources`（p232）

`libraryResource` 把 external library 中非 Groovy 资源读成字符串：

```groovy
def datafile = libraryResource 'org/conf/data/lib/datafile.ext'
```

也可加载外部 shell：

```groovy
 def myExternalScript = 
   libraryResource 'externalCommands.sh'
 sh myLatestScript
```

> [!warning] 原文变量疑似不一致
> 加载结果赋给 `myExternalScript`，执行却是 `sh myLatestScript`。按原文保留；隐藏式加载脚本还会掩盖危险代码，必须受评审。

###### 6.5.1.4 Mapping `library` Step Calls to `src` and `vars`（p232）

`library` step 在脚本已编译后执行，因此能直接暴露 `vars` global variables，却不能像 `@Library` 那样预先修改 classpath 后 import `src` class。可根据返回值用全限定路径访问 static method：

```groovy
library('<libname>').com.mypipe.demo.Utilities.myStaticMethod
```

```groovy
node ('worker_node1') {
    stage('Source') { // Get code
       // Get code from the source repository
       git url: 'http://github.com/brentlaster/greetings.git',
          branch: 'demo'
    }
    stage('Compile') { // Compile and do unit testing
       // Run Gradle
       library('Utilities').org.demo.BuildUtils3.timedGradleBuild
          this, 'clean build'
    }
}
```

#### 6.6 Using Third-Party Libraries（p233）

Trusted library 可用 Groovy Grape 的 `@Grab` 从 Maven repository 拉依赖；Groovy Sandbox 不支持。

```groovy
// vars/timedCommand5
@Grab('org.apache.commons:commons-lang3:3.4+')
import org.apache.commons.lang.time.StopWatch
def call(String cmdToRun) {
      def sw = new StopWatch()
      def proc = "$cmdToRun".execute()
      sw.start()
      proc.waitFor()
      sw.stop()
      println("The process took ${(sw.getTime()/1000).toString()} seconds.\n")
}
```

```groovy
node {
         timedCommand5("sleep 10")        
}
```

#### 6.7 Loading Code Directly（p234）

文件末尾必须 `return this;`，让 `load` 得到正确 script scope：

```groovy
def call(String cmd, String logFilePath) {
   timestamps {
      cmdOutput = sh (script:"${cmd}", returnStdout:true).trim()
   }
   echo cmdOutput
   writeFile file: "${logFilePath}", text: "${cmdOutput}"
}
return this;
```

```groovy
node {
   def myProc = load '/home/diyuser2/timedCommand2.groovy'
   myProc 'ls -la', 'command.log'
}
```

若方法名不是 `call`，需显式调用：

```groovy
def timedCommmand(String cmd, String logFilePath) {
```

```groovy
myProc.timedCommand("sleep 5","command.log")
```

> [!warning] 原文拼写矛盾
> 定义是 `timedCommmand`（三个 m），调用是 `timedCommand`（两个 m），按原文保留；直接执行会找不到方法。

#### 6.8 Loading Code from an External SCM（p235）

Pipeline Remote Loader 插件提供 `fileLoader`，可从 Git/GitHub/SVN 直接加载，而不注册 shared library：

```groovy
def timestampProc = fileLoader.fromGit('jenkins/pipeline/timedCommand',
        'https://github.com/brentlaster/utilities.git', 'master', null, '')
timestampProc.timedCommand("ls -la","command.log")
```

原书明确提醒该插件已不再维护；它在 Shared Libraries 成熟前更有价值，不宜作为新方案首选。

#### 6.9 Replaying External Code and Libraries（p236）

Replay 不只编辑主 Pipeline，还可显示 `load`、`fileLoader` 代码和 untrusted library 的所有组成文件；可同时临时修改并运行，但不会写回主脚本或远端库。Trusted library 不提供同样的随意 Replay 编辑边界。

> [!info] 建议复习原书图表：第 237～239 页 - 图 6-17～图 6-19
> 核心结论：Replay 对外部代码的可见性取决于信任模型；untrusted library 既受 Sandbox 限制，也可纳入一次性调试视图。

#### 6.10 A Closer Look at Trusted Versus Untrusted Code（p239）

受限调用：

```groovy
println "ELAPSED TIME: ${currentBuild.rawBuild.getTimestampString()}"
```

主脚本在 Sandbox 或 folder/multibranch/organization 等 untrusted library 中执行会抛 `RejectedAccessException`；移入 trusted global shared library 后，即使主脚本仍在 Sandbox，库代码也能成功调用。

> [!warning] 不要用 trusted library 绕过合理限制
> 这种技术能力只能用于经审计的封装。把任意用户输入或任意方法调用代理进 trusted library，会破坏 Sandbox 的安全边界。

#### 6.11 Summary（p242）

> [!note] 第 6 章压缩结论
> 优先 external SCM + 明确版本；按 `src/vars/resources` 组织；Declarative 用 `libraries`，编译前静态类型需求用 `@Library`，运行期动态加载用 `library`；库 class 要可序列化，复杂 DSL 通过 `steps/script` 注入；global trusted library 必须采用高强度代码评审。

---

### 第 7 章 Declarative Pipelines（p243）

> [!abstract] 本章主线
> Declarative 以强制结构换取可读性、Jenkins 语义校验和 Blue Ocean 可编辑性：`pipeline` 包住 section/directive，`stages → stage → steps` 表达主流程，`agent/environment/tools/options/triggers/parameters/libraries/when/post` 声明运行环境与行为。

#### 7.1 Motivation（p244）

##### 7.1.1 Not Intuitive（p244）

Scripted 从有 section、help 与控件引导的 UI 跳到自由脚本，流程阶段的结构与顺序不再显然；部分传统 Jenkins 能力甚至没有直接 DSL construct。

##### 7.1.2 Getting Groovy（p244）

DSL 本身不要求精通 Groovy，但功能缺口、异常处理和校验常迫使用户理解 Groovy；错误也多以 Groovy traceback 而非 Jenkins 领域消息出现。

##### 7.1.3 Additional Assembly Required（p245）

Scripted 需手写 post-build 异常路径：

```groovy
node {
  try {
    sendEmailStarted()
    stage('Source') {...}
    stage('Build')  {...}
    ...
    sendEmailSuccess()
  } catch (err) {
    currentBuild.result = "FAILED"
    sendEmailFail()
    throw err
  }
}
```

Declarative 仍是 Pipeline-as-Code，可写在 Pipeline tab 或 Jenkinsfile，但用内建 post 等结构减少额外装配。

#### 7.2 The Structure（p246）

##### 7.2.1 Block（p246）

Block 是 `{}` 包围的 Groovy closure；通常特指最外层必需的：

```groovy
pipeline {
 // code in declarative syntax 
}
```

##### 7.2.2 Section（p246）

- `stages`：包住主流程全部 stage directives。
- `steps`：包住 stage 内 DSL steps，与 environment 等区分。
- 原文写作 `posts`，但实际结构示例和后文使用 `post`：可位于 stage 或 pipeline 末尾，按状态执行后处理。

原书结构示例：

```groovy
pipeline {
  agent any
  stages { 
     stage('name1') { 
       steps {      
          ...
       } 
       post {
         ...
       }
     }
     stage('name2') {
       steps {
          ...
       }
     }
  }
  post {
    ...
  } 
}
```

##### 7.2.3 Directives（p247）

Directive 可定义值（`agent`）、配置行为（`triggers`）或指定动作结构（`stage`）。原文定时例为 `triggers { cron ('0 7 0 0 1-5') }`，但它含 6 个字段，与本书其他位置 Jenkins 五字段 cron 说明矛盾。

> [!warning] 原文 cron 矛盾
> Jenkins cron 按本书定义应为 5 字段；`0 7 0 0 1-5` 有 6 字段，不能直接使用。若意图是工作日 7:00，应以当前 Jenkins 校验为准。

##### 7.2.4 Steps（p247）

`steps` 是 section 名；其内部 `git`、`sh`、`echo` 等每条 Jenkins DSL statement 才是 step。

##### 7.2.5 Conditionals（p248）

两类：stage 中 `when` 决定是否执行；`post` 中 condition 按 success/failure 等 build 状态决定后处理。

```groovy
stage ('build') {
  when {  
    branch 'foo' 
  } 
  <steps> 
}
```

#### 7.3 The Building Blocks（p248）

> [!info] 建议复习原书图表：第 249 页 - 图 7-2
> 核心结论：`pipeline` 是最外层必需 block；实线项必需、虚线项可选；部分 directive 可同时出现在 pipeline 与 stage 级，局部声明覆盖同名全局值。

##### 7.3.1 `pipeline`（p249）

```groovy
pipeline { 
   // pipeline code
}
```

Declarative 顶层必需，标识整个项目模型。

##### 7.3.2 `agent`（p250）

顶层 agent 是默认执行位置且必需（可用 `none`）；stage 可覆盖。

| 形式 | 语义 |
|---|---|
| `agent any` | 任意已定义 agent，不考虑 label |
| `agent none` | 顶层不分配，按 stage 单独指定 |
| `agent { label "<label>" }` | 选任一具有该 label 的 agent |

Label 不支持 regex/wildcard，但多个 node 可共享同一 label。

###### 7.3.2.1 Labels and custom workspaces（p251）

```groovy
agent { 
   label {
      label "<labelname>" 
      customWorkspace "<desired directory>"
   }
}
```

也可用 `node` 闭包帮助区分 Docker agent 的 label：

```groovy
agent { 
   node {
      label "<labelname>" 
       ... 
```

###### 7.3.2.2 Agents and Docker（p251）

现有 image 短写：

```groovy
agent { docker '<image>' }
```

从 Docker Hub 拉 image，在动态 provisioned node 的 container 内运行。长写法支持 `image`、宿主节点 `label` 与 container `args`：

```groovy
agent {
   docker {
      image "image-name"
      label "worker-node"
      args "-v /dir:dir"
   }
} 
```

Dockerfile 短写要求 repository root 有 `Dockerfile`：

```groovy
agent { dockerfile true }
```

长写法支持替代路径/名称、host label、container args：

```groovy
agent {
   dockerfile {
      filename "<subdir/dockerfile name>"
      label "<agent label>"
      args "-v /dir:dir"
   }
} 
```

###### 7.3.2.3 Using the same node for Docker and non-Docker stages（p253）

```groovy
pipeline { 
    agent {label 'linux'}
```

stage 内：

```groovy
stage 'abc' {
   agent { 
      docker { 
         image 'ubuntu:16.6'
         reuseNode true 
```

`reuseNode true` 复用顶层 agent 对应 node 与 workspace 来托管 container。

##### 7.3.3 `environment`（p253）

顶层定义对所有 steps 可见；stage 内定义仅在该 stage 可见。同名局部值覆盖全局，不同名则叠加。

```groovy
environment {
               TIMEZONE = "eastern"
}
```

可引用已有变量：

```groovy
environment {   
               TIMEZONE = "eastern"
               TIMEZONE_DS = "${TIMEZONE}_daylight_savings"
}
```

凭据 ID 可绑定成变量：

```groovy
environment {
               ADMIN_USER = credentials('admin-user')
}
```

##### 7.3.4 `tools`（p254）

把 Global Tool Configuration 中命名工具自动安装并加入 agent PATH。没有 agent（只有顶层 `agent none`）时无效；Docker/Dockerfile agent 也不支持，容器镜像应预装工具。

```groovy
tools {                                                   
   gradle "gradle3.2"
}
```

原书 Declarative 类型：`ant`、`git`、`gradle`、`jdk`、`jgit`、`jgitapache`、`maven`；其他类型报 `Invalid tool type`。

Scripted `tool` step 可用 class 类型，例如：

```groovy
tool name: 'sq-scanner', 
   type: 'hudson.plugins.sonar.SonarRunnerInstallation'
```

通常无需 `type`，只有全局两个不同工具类型重名时用于区分。Declarative 可直接执行 PATH 上工具：

```groovy
steps {
   sh 'gradle clean compile' 
}
```

也可由参数选择工具版本：

```groovy
pipeline {
    agent any
    parameters {
       string(name: 'gradleTool', defaultValue: 'gradle3',
              description: 'Gradle Version')
    }
    tools {
       gradle  "${params.gradleTool}"
    } 
```

原书时点第一次运行无法先获得参数，因此可能只能使用 default。

##### 7.3.5 `options`（p257）

映射 General tab 中 project-level 选项。例：

```groovy
options {
   buildDiscarder(logRotator(numToKeepStr:’3’))
}
```

> [!warning] 原文引号
> `numToKeepStr:’3’` 使用弯引号，不能直接作为 Groovy ASCII quote；按原文保留。

阻止 Jenkinsfile 隐式 `checkout scm`：

```groovy
options {
               skipDefaultCheckout()
}
```

使用后若需要源码，必须在后续显式 checkout。

| Option | 语义 | 示例 |
|---|---|---|
| `buildDiscarder` | 保留指定次数的 console output/artifacts | `options { buildDiscarder(logRotator(numToKeepStr: '10')) }` |
| `disableConcurrentBuilds` | 禁止同一 Pipeline 并发执行 | `options { disableConcurrentBuilds() }` |
| `retry` | 整条 Pipeline 失败后重试指定次数 | `options { retry(2) }` |
| `skipDefaultCheckout` | 移除 Jenkinsfile 隐式 `checkout scm` | `skipDefaultCheckout()` |
| `skipStagesAfterUnstable` | 某 stage 使 build unstable 后跳过剩余 stages | `options { skipStagesAfterUnstable()}` |
| `timeout` | 整条 Pipeline 超时后 abort | `options { timeout(time: 15, unit: 'MINUTES') }` |
| `timestamps` | 全流程 console 加时间戳；需 Timestamper plugin | `options { timestamps() }` |

Scripted 没有全局 options，需包裹全部代码：

```groovy
timeout(time: 2, unit: 'MINUTES') {
  // pipeline processing
}
```

##### 7.3.6 `triggers`（p260）

不适用于由 Jenkinsfile + webhook 等机制触发的 Multibranch/GitHub Organization/Bitbucket Team Project。原书列 `cron`、`pollSCM`、`upstream`、`githubPush`。

```groovy
triggers { 
    upstream(upstreamProjects: 'jobA,jobB', threshold:
        hudson.model.Result.SUCCESS) 
}
```

```groovy
triggers { githubPush() }
```

原书提到 `bitbucketPush` 据说存在，但当时插件版本中无法验证；属于明确缺失/不确定项。

Cron 示例原样保留：

```groovy
// Start a pipeline execution at 10 minutes past the hour 
triggers { cron(10 * * * *) }
// Scan for SCM changes at 10-minute intervals
triggers { pollSCM(*/10 * * * *) }
// Start a pipeline session at some point between 0 and 30 minutes after 
// the hour
triggers { cron(H(0,30) * * * *) }
// Start a pipeline execution at 8 a.m. Monday through Friday
triggers { cron(0 8 * * * 1-5) }
```

> [!warning] 原文代码字段矛盾
> 最后一条 `cron(0 8 * * * 1-5)` 有 6 个字段，而同节定义是 5 字段；多个表达式也未加引号。按原文保留，实际应由 Declarative validator 校验。

##### 7.3.7 `parameters`（p262）

输入可来自用户或 API，等价于 UI 的 “This build is parameterized”。

```groovy
parameters { booleanParam(defaultValue: false, 
 description: 'test run?', name: 'testRun')}
```

```groovy
parameters{ choice(choices: 'Windows-1\nLinux-2', description: 
 'Which platform?', name: 'platform')}
```

```groovy
parameters{ file(fileLocation: '', description: 'Select the file to
 upload')}
```

```groovy
parameters{ text(defaultValue: 'No message', description: 
 'Enter your message', name: 'userMsg')
```

```groovy
parameters{ password(defaultValue: "userpass1", description: 
'User password?', name: 'userPW')}
```

Run 参数提供环境变量：`PARAMETER_NAME`（build URL）、`_JOBNAME`、`_NUMBER`、`_NAME`、`_RESULT`。

```groovy
parameters{ run(name: "Last success", description: 
 'Last successful project', project: 'project1', 
 filter: 'Successful Builds')}
```

```groovy
parameters{ string(defaultValue: "Linux", 
 description: 'What platform?', name: 'platform')}
```

使用 `params`：

```groovy
pipeline {
   agent any
   parameters{ 
      string(defaultValue: "maintainer", 
             description: 'Enter user role:', name: 'userRole')
   }
   stages {
      stage('listVals') {
          steps {
            echo "User's role = ${params.userRole}"
          }
      } 
   }
 }
```

> [!warning] 首次执行悖论
> 原书时点第一次运行脚本时参数尚未由 Jenkins 发现，因此不弹输入；第二次起才出现。使用 `params.<name>` 并提供 default，至少能让首跑取得默认值。

##### 7.3.8 `libraries`（p265）

```groovy
pipeline {
     agent any
     libraries {
        lib("mylib@master")
        lib("alib")
    }
    stages {
       ...
```

`@` 后指定版本；共享库还能封装 Declarative 中不能直接书写的非声明式代码。

##### 7.3.9 `stages`（p266）

`stages` 必需且至少包含一个 `stage`：

```groovy
pipeline {
  agent any
  stages {
     stage('name1') {
       steps {      
          ...
       } 
```

###### 7.3.9.1 `stage`（p266）

每个 stage 至少有 name 和 `steps`；可有局部 `environment`、`tools`、`agent`。局部同名值覆盖全局；局部新增不同名值与全局集合合并。

###### 7.3.9.2 `steps`（p266）

```groovy
steps {
    <individual steps - i.e., DSL statements>
}
```

可放 `echo`、`archiveArtifacts`、`git`、`mail` 等 DSL；不可直接放赋值、if-then 等非 DSL Groovy。

###### 7.3.9.3 Conditional execution of a stage（p267）

`when` 只在 stage 级可用。

按 branch（name 或 Ant-style pattern）：

```groovy
stage('debug_build') {
   when {
      branch 'test'
   }
   ...
}
```

按环境变量：

```groovy
    stage('debug_build') {
       when {
          environment name: "BUILD_CONFIG", value: "DEBUG"
       }
       ...
    }
```

按 Groovy expression（结果非 false/null 才执行）：

```groovy
stage('debug_build') {
   when {
      expression {
          echo "Checking for debug build parameter..."
          expression { return params.DEBUG_BUILD }
   }
   ...
}
```

> [!warning] 原文 expression 片段结构可疑
> 示例在 `expression` 内又嵌套 `expression`，且花括号不完整；按语料原样保留，不应直接复制。

逻辑组合：

```groovy
when {
   allOf {
      environment name: "BUILD_CONFIG", value: "DEBUG"
      branch 'test'            
   }
}
```

```groovy
when {
   anyOf {
      environment name: "BUILD_CONFIG", value: "DEBUG"
      branch 'test'            
   }
}
```

```groovy
when {
   not {
      branch 'prod'            
   }
}
```

##### 7.3.10 `post`（p269）

可选地位于 pipeline 或 stage 末尾；condition 有 `always`、`changed`、`success`、`failure`、`unstable`。原书提到 `aborted` 被 CloudBees 员工称为“weird”，不推荐使用。

```groovy
stage('Build') {
   steps {
      gradle 'clean build'
      ...
   }
   post {
        always {
          echo "Build stage complete"
        }
       failure{
          echo "Build failed"
          mail body: <some text>, subject: 'Build failed!', 
to: 'devops@mycompany.com'
        }
        success {
          echo "Build succeeded"
          archiveArtifacts '**/*'
        }
      }
 }
```

#### 7.4 Dealing with Nondeclarative Code（p270）

在 `steps` 直接写以下赋值会报 `Expected a step`：

```groovy
def server = Artifactory.server 'my-server-id'
def rtGradle = Artifactory.newGradleBuild()
rtGradle.tool = 'gradle tool name'
```

##### 7.4.1 Check Your Plugins（p271）

先检查插件新版是否已提供 Declarative 兼容接口，且应定期复查。

##### 7.4.2 Create a Shared Library（p271）

首选把非声明式实现封装到 Shared Library，再从 Declarative 像 step 一样调用。

##### 7.4.3 Place Code Outside of the Pipeline Block（p271）

语法上可把 Scripted 代码放在 `pipeline {}` 前，但混合风格难维护、可能干扰 parser；Blue Ocean editor 只理解 pipeline block，保存时会删掉外部代码。

##### 7.4.4 The `script` Statement（p272）

不想建共享库时，在最小范围内包 `script`：

```groovy
stage('stage1') {
  <declarative code>
  script {
    def server = Artifactory.server 'my-server-id'
    def rtGradle = Artifactory.newGradleBuild()
    rtGradle.tool = 'gradle tool name'
  } 
  <declarative code>
```

##### 7.4.5 Using `parallel` in a Stage（p272）

`parallel` 可作为 stage 中唯一 step，既可用传统 map branches，也可用 Declarative 1.2 的 nested stages；本节原文只给截断片段：

```groovy
stage ('Unit Test') {
   steps  {
      parallel(
         set1 : {
              ...
```

```groovy
 stage('Unit Test') {
           parallel{
               stage ('set1') {
                  agent { label 'worker_node2' }
                  steps {
```

#### 7.5 Script Checking and Error Reporting（p273）

Declarative 在执行前按 DSL structure、argument type 与工具可用性校验，并给出 line/column；所需工具/版本未安装会停止。

Scripted 拼错 `stage`：

```groovy
@Library('Utilities') import static org.foo.Utilities.*
node ('worker_node1') {
    stae('Source') { // for display purposes
      // Get some code from our Git repository
      git 'git@diyvb:repos/gradle-greetings.git'
   }
   stage('Build') {
...
```

Declarative 拼错：

```groovy
pipeline {
   // ensure we have the needed tools
   // run on worker node 1
   agent label:''
   stages {
      stae('Source') {
         git branch: 'test', url: 'git@diyvb:repos/gradle-greetings.git'
         stash name: 'test-sources', includes: 'build.gradle,src/test/'
      }
      stage('Build') 
      ...
```

典型 DSL-oriented error：

```text
WorkflowScript: 15: Expected a step @ line 15, column 16.
```

#### 7.6 Declarative Pipelines and the Blue Ocean Interface（p276）

Declarative 的固定 `pipeline/stages/stage/steps` 结构可双向映射可视化：解析成图，也从控件生成代码。Scripted 仍可在 Blue Ocean 看 stage、点日志与错误，但不能深入 step，也无法在 editor 创建/编辑，因为没有标准 `pipeline` block 与 `steps` section。

#### 7.7 Summary（p276）

> [!note] 第 7 章压缩结论
> Declarative 的优势是结构化治理，不是消灭 Groovy：内建 directive 覆盖常规需求，`script`/共享库承接例外。若大量逻辑都需逃逸到 Scripted，说明该流程可能更适合直接使用 Scripted Pipeline。

---

### 第 8 章 Understanding Project Types（p279）

> [!abstract] 本章主线
> 先把 General、SCM、Trigger、Build Environment、Build、Post-Build 等公共 UI 配置映射成 Pipeline DSL，再辨别传统执行型项目、工具专用项目、矩阵/外部项目与自动发现型 Multibranch/Organization 项目。

#### 8.1 Common Project Options（p279）

##### 8.1.1 General（p279）

###### 8.1.1.1 Discard old builds（p280）

Log Rotation 可按天数或 build 数保留 workspace/artifact；Advanced 可只限制 artifact。Scripted：

```groovy
properties([buildDiscarder(logRotator(artifactDaysToKeepStr: '',
   artifactNumToKeepStr: '', daysToKeepStr: '3', numToKeepStr: '5')),
   pipelineTriggers([])])
```

Declarative：

```groovy
options {
    buildDiscarder(logRotator(numToKeepStr:'5'))
}
```

###### 8.1.1.2 GitHub project（p281）

GitHub plugin 使 Changes 等页面链接项目，并支持变更触发；Jenkins URL 必须从公网/托管平台可达。Scripted property：

```groovy
properties([[$class: 'GithubProjectProperty', 
   displayName: '', 
   projectUrlStr: 'http://github.com/brentlaster/sampleproject/'],
   pipelineTriggers([])]
```

###### 8.1.1.3 This project is parameterized（p282）

UI 定义各类参数；Pipeline 对应见第 3、7 章。

###### 8.1.1.4 Throttle builds（p282）

限制指定时间窗口内 build 数量。原书时点 properties 生成写法疑似损坏，Declarative options 也缺失：

```groovy
properties([[$class: 'JobPropertyImpl', 
   throttle: [count: 1, durationName: 'hour']], pipelineTriggers([])])
```

###### 8.1.1.5 Disable this project（p282）

UI checkbox 禁用/重启项目；Pipeline 项目在 Build Triggers tab 有 disable 选项。

###### 8.1.1.6 Execute concurrent builds if necessary（p282）

传统项目默认不并发；勾选后 executor 足够即可并发，普通 workspace 名后加 `@#` 隔离。若设置 custom workspace，所有并发 build 共用同一路径，存在覆盖风险。Pipeline 语义相反：默认允许，用以下代码禁止：

```groovy
properties([disableConcurrentBuilds()])
```

```groovy
options { disableConcurrentBuilds() }
```

###### 8.1.1.7 Restrict where this project can be run（p283）

UI 输入 node labels；Scripted 对应 `node`，Declarative 对应 `agent`。

###### 8.1.1.8 Quiet period（p283）

触发后在 queue 等指定秒数；未设则继承 Configure System 全局 quiet period。早期 CVS 用于等待一组文件提交完成。下游构建延迟：

```groovy
build job: 'myJob', quietPeriod: 5
```

###### 8.1.1.9 Retry count（p284）

SCM checkout 失败重试次数，尝试间隔 10 秒；未设则继承全局值。是否属于可重试失败由 SCM plugin 定义。Pipeline 也有通用 `retry` step。

###### 8.1.1.10 Block build when upstream/downstream project is building（p284）

当直接或传递上游/下游在构建或排队时阻止当前 Job。Pipeline `build` 默认 `wait: true` 等待下游；不等待：

```groovy
build job: 'declar2', wait: false
```

等待时返回对象可检查 build result 与属性。

###### 8.1.1.11 Use custom workspace（p285）

可为绝对路径，或相对 node root；通常应让 Jenkins 管理。Declarative 用 agent `customWorkspace`，通用 Pipeline 还可用 `dir`、`ws`。

###### 8.1.1.12 Display name（p285）

仅 UI 展示，可重名：

```groovy
currentBuild.displayName = <project name>
currentBuild.description = <project description>
```

###### 8.1.1.13 Keep the build logs of dependencies（p285）

覆盖关联 dependency 的 log rotation，确保其日志与当前项目日志同期可用。

##### 8.1.2 Source Code Management（p286）

公共字段是 Repository URL（HTTPS/SSH）、Credentials、Revision（branch/tag 等）。通用 checkout：

```groovy
checkout([$class: 'GitSCM', branches: [[name: '*/master']],
 doGenerateSubmoduleConfigurations: false, extensions: [],
 submoduleCfg: [], userRemoteConfigs: [[credentialsId: 
'localUser', 
 url:'git@diyvb2:/home/git/repositories/shared_libraries']]])
```

Git 专用 step 更简洁：

```groovy
git credentialsId: 'localUser', url:
 'git@diyvb2:/home/git/repositories/shared_libraries'
```

有 dedicated SCM step 时优先；没有时退回 `checkout`，复杂配置用 Snippet Generator 生成。

##### 8.1.3 Build Triggers（p287）

###### 8.1.3.1 Trigger builds remotely（p288）

UI 生成带 authorization token 的 Job URL，可用 curl/wget/网页触发：

```bash
 curl http://localhost:8080/job/freestyle2/build?token
  =MY_TRIGGER_TOKEN
```

安全 Jenkins 若匿名无 read 权限还需认证。Build Token Root 插件提供允许匿名触发的替代 URL，但会扩大入口。Pipeline 内同实例优先 `build` step；外部实例可 `sh` 调 curl/wget。

###### 8.1.3.2 Building after other projects are built（p288）

```groovy
properties([pipelineTriggers([upstream
 (threshold: 'SUCCESS',
 upstreamProjects: 'upstream-project')])])
```

###### 8.1.3.3 Build periodically（p289）

```groovy
properties([pipelineTriggers([cron('H/15 * * * *')])])
```

###### 8.1.3.4 GitHub hook trigger for Git polling（p289）

1. 安装 GitHub Integration plugin。
2. Configure System 配 API URL；公共 GitHub 默认 `https://api.github.com`，企业版填自建 URL。
3. 用 PAT credential；自动建 webhook 的 token 至少需原书所述 `admin:repo_hook` scope。
4. 自动模式勾 Manage hooks；Jenkins 在 GitHub 建 webhook。手动模式在 GitHub 项目自行创建。
5. Jenkins endpoint 必须可从 GitHub 访问。
6. Project General 勾 GitHub project 并填 URL；Build Triggers 勾 GitHub hook trigger for GitSCM polling。
7. push → webhook → Jenkins SCM polling → build。

Pipeline property：

```groovy
properties([pipelineTriggers([githubPush()])])
```

完整示例：

```groovy
properties([[$class: 'GithubProjectProperty',
    displayName: '',
    projectUrlStr: 
       'http://github.com/bclasterorg/greetings.git/'],
    pipelineTriggers([githubPush()])])
git url: 'https://github.com/bclasterorg/greetings.git',
    branch: 'master'
```

可能需手动运行一次后自动通知才生效。原书对 `bitbucketPush` 仍无法确认，要求按插件版本验证。

###### 8.1.3.5 Poll SCM（p295）

poll 是定时查变化，不是定时无条件构建。`Ignore post-commit hooks` 可防 hook 与 polling 双触发。

```groovy
properties([pipelineTriggers
([pollSCM(ignorePostCommitHooks: true, scmpoll_spec:
 'H/15 * * * *')])])
```

##### 8.1.4 Build Environment（p295）

###### 8.1.4.1 Delete workspace before build starts（p296）

Pipeline 对应 `deleteDir`（清目录）与 `cleanWs`（清 workspace）。

###### 8.1.4.2 Provide configuration files（p296）

Config File Provider 插件流程：Manage Jenkins → Managed files → 选择类型 → 在创建时修改自动生成的长 ID（之后不能改）→ 填内容。Job 中选择 File；Target 为空放临时位置；Variable 给步骤引用路径；Replace Tokens 依赖 Token Macro plugin。

配置文件 token：

```text
${ENV, var="<variable-name>"}  
```

Pipeline：

```groovy
 configFileProvider(
        [configFile(fileId: 'my-groovy-script',
        variable: 'MY_GROOVY_SCRIPT',
        replaceTokens:true)]) {
             sh "cat ${MY_GROOVY_SCRIPT}"
        }
```

多个文件：

```groovy
 configFileProvider(
        [configFile(fileId: 'my-custom-file',
        variable: 'MY_CUSTOM_FILE',
        replaceTokens:true),
        configFile(fileId: 'my-groovy-script',
        variable: 'MY_GROOVY_SCRIPT',
        replaceTokens:true)]) {
             sh "cat ${MY_GROOVY_SCRIPT}"
        }
```

Block 结束后临时文件删除。Maven 等配置类型可能还需 credential。

###### 8.1.4.3 Abort the build if it’s stuck（p301）

| Strategy | 判断方式 |
|---|---|
| Absolute | 固定超时 |
| Deadline | `HH:MM:SS`/`HH:MM` 绝对截止时间 |
| Elastic | 最近 n 次成功 build 平均耗时的百分比 |
| Likely stuck | 远超历史运行耗时 |
| No Activity | 距最后一次日志输出超过指定秒数 |

可把 timeout 毫秒数注入环境变量，超时后可 fail、abort、写 run description；description 中 `{0}` 替换为分钟数。原书测试命令：

```bash
echo $MY_TIMEOUT
sleep 4m
```

3 分钟 timeout 时输出含 `180000` 毫秒。Pipeline block：

```groovy
timeout(time: 1, unit: 'HOURS') {
    // block of code
}
```

###### 8.1.4.4 Add timestamps to console output（p303）

```groovy
timestamps { 
  // block of code
}
```

UI 还可切换 clock time/elapsed time 或隐藏时间戳。

###### 8.1.4.5 Use secret text(s) or files(s)（p304）

Credentials Binding 把 Jenkins credential 绑定为环境变量：

```groovy
withCredentials([usernameColonPassword(credentialsId:
     'mysql-access', variable: 'MY_ACCESS_CREDS')]) {
    // block of code in which you can use the variable
}
```

另有 `withAnt` 对应 Ant 环境设置。

###### 8.1.4.6 Other build environment options（p305）

选项集合由插件决定，例如 Artifactory 可增加 Ant/Gradle/Maven integration；查字段 help 与插件页面。

##### 8.1.5 Build（p305）

Job 主逻辑所在；Freestyle 最开放，Maven/Ivy 专用。可用步骤高度依赖项目类型与插件，Pipeline 对应能力分散在各 DSL step。

##### 8.1.6 Post-Build Actions（p305）

Scripted 无内建 section，用 try-catch-finally/catchError；Declarative 用 `post`。

#### 8.2 Types of Projects（p306）

| 分类 | 项目类型 |
|---|---|
| 开放配置 | Freestyle、Pipeline |
| 应用专用 | Maven、Ivy |
| 高级/特殊用例 | Multiconfiguration、External Job |
| 组织 | Folder、Multibranch、GitHub Organization、Bitbucket Team/Project |
| 自动配置/构建 | Multibranch、GitHub Organization、Bitbucket Team/Project |

##### 8.2.1 Freestyle Projects（p306）

传统通用 Job，单项目易配置；Build 常调用 shell/Windows batch。Pipeline 对应 `sh`/`bat`。

##### 8.2.2 The Maven Project Type（p307）

用于自动触发依赖下游 Job、部署 Maven repository、只重建变更 module、按 module 展示 test result。Pre Steps 与 Post Steps 夹住主 Maven build；主区域设置 root POM、goals、options。成功后 Jenkins 可自动 archive artifacts，并从 build 页 Modules 进入 artifact/module、执行 redeploy。

##### 8.2.3 The Pipeline Project Type（p310）

Pipeline 用结构化 Groovy script 代替 Build 表单，支持 Scripted/Declarative；定义可在 Job 内或外部 Jenkinsfile。

- Definition=`Pipeline script`：使用页面文本框，可选 Groovy Sandbox。
- Definition=`Pipeline script from SCM`：配置 SCM location/revision 与 Script Path；推荐仓库 root 的默认 `Jenkinsfile`。
- Lightweight checkout：先只取 Jenkinsfile，避免为读 Jenkinsfile 和执行 `checkout scm` 两次拉全仓库；并非所有 SCM plugin 支持。
- Multibranch/Organization 子项可看到只读 `Pipeline from multibranch configuration`，不可保存修改。

> [!warning] UI 隐式依赖
> UI 定义的 parameters/options 会影响实例内 Pipeline，却不会随脚本迁移到 Jenkinsfile。最佳实践是把行为完整写入脚本，避免“离开当前 Jenkins 实例就丢配置”。

##### 8.2.4 The External Job Project Type（p312）

用于让 Jenkins 监控外部进程。创建项目只需名称；外部系统需 `jenkins-external-tool-monitor`，Debian 可能安装：

```bash
sudo apt-get install jenkins-external-tool-monitor
```

否则从 Jenkins WAR 的 `WEB-INF\Lib` 提取：`jenkins-core-*.jar`、`remoting-*.jar`、`ant-*.jar`、`commons-io-*.jar`、`commons-lang-*.jar`、`jna-posix-*.jar`、`xstream-*.jar`。

调用语法：

```bash
java -jar jenkins-core-<version-#>.jar <jenkins project name>\
 <shell executable> <command or file to monitor>
```

示例：

```bash
export JENKINS_HOME=http://localhost:8080
java -jar jenkins-core-2.46.2.jar extern1 sh list.sh
```

`extern1` 必须匹配 Jenkins Job 名；`sh` 可在 Windows 换 `cmd`，脚本换 `.bat`。外部 wrapper 执行后把结果回传到 Jenkins Job。

###### Java Issues Running External Jobs（p315）

较新版本的 external job 功能，执行 `java` 启动外部 Job 时可能报错：

```
Exception in thread "main"
java.lang.NoClassDefFoundError:
 javax/servlet/ServletContextListener
    at java.lang.ClassLoader.defineClass1(Native Method)
    at java.lang.ClassLoader.defineClass
       (ClassLoader.java:763)
    at java.security.SecureClassLoader.defineClass
       (SecureClassLoader.java:142)
```

绕过办法（原书自称为 kludge，不优雅但可用）：找到 `javax.servlet-api-<version number>.jar`，**复制到 JRE 的 `lib/ext` 子目录**。

> [!warning] 这是权宜之计
> 把 servlet API jar 塞进 JRE 的 `lib/ext` 会作用于该 JRE 上的所有程序，属于全局副作用，生产环境应优先寻找正规依赖修复方式。

> [!info] 建议复习原书图表：第 315 页 - 图 8-40
> 外部监控 Job 的 console output。核心结论：外部进程的结果会被**回传并呈现为 Jenkins Job 的 console output**，因此排障入口仍在 Jenkins 构建日志。

##### 8.2.5 The Multiconfiguration Project Type（p315）

> [!abstract] 核心价值
> Multiconfiguration（矩阵项目）把“参数组合爆炸”从人工维护 N×M 个 Job 收敛成 **1 个 Job + 若干 axis**。Jenkins 按 axis 的笛卡尔积生成 combination，每个 combination 成为一个子构建。

| 场景 | 传统做法 | Multiconfiguration |
|---|---|---|
| 5 种浏览器 × 5 种操作系统 | 25 个 Job | 1 个 Job + 2 个 axis |
| N 个 region × M 个 job family | N×M 个 Job | 1 个 Job + 2 个 axis |

除通用配置段外，此类项目多出一个 **Configuration Matrix** 区段，用来定义 axis。每个 axis 需要 **Name**（会成为构建步骤里的环境变量）和 **Definition**。三种 axis：

| Axis 类型 | 取值 / 语法 | 用途 |
|---|---|---|
| Slaves | 节点名，或节点上的 label | 指定要迭代的一组节点 |
| Label expression | 高级表达式，如 `label1&&label2` | 用 label + 运算符筛选节点（只有**同时**具备两个 label 的节点才入选） |
| User-defined axis | 自定义的一组值 | 迭代自定义维度 |

> [!note] axis 名 → 环境变量
> 配置 axis 时填的 **Name 会成为构建步骤里可直接引用的环境变量**。例如 axis 名分别为 `region` 与 `job_family`，build step 里就能用 echo 把它们打印出来。

示例环境（Table 8-1. Available worker nodes）：

| Name | Labels |
|---|---|
| worker_node1 | northwest open region1 |
| worker_node2 | northeast open region2 |
| worker_node3 | southwest restricted region3 |

示例用例：为若干区域的若干“公司职位族”生成网页。axis 一为 region（与节点一对一），axis 二为 job family：`development` / `infrastructure` / `management` / `testing`。

> [!info] 建议复习原书图表：第 317-319 页 - 图 8-41 ~ 8-45
> - 图 8-41：在配置里定义两个 axis。核心结论是 **Slaves axis 可按 Labels 或 Individual Nodes（节点名）两种方式挑节点**。
> - 图 8-42：build step 里通过环境变量引用 axis 名。核心结论是 axis 名→环境变量这一映射就是矩阵项目的**传参通道**。
> - 图 8-43：按 axis 组合生成的 Job 矩阵。核心结论是 Jenkins 自动展开**笛卡尔积**，矩阵里的蓝色球可下钻。
> - 图 8-44：下钻某个 combination 的结果页。
> - 图 8-45：矩阵中某个具体 Job 的 console output。

> [!warning] axis 数量的可维护性上限
> 可以使用两个以上 axis，但组合数按乘积增长，**在输出里导航会迅速变得难以忍受**。

Matrix Configuration 区段的附加选项：

| 选项 | 作用 |
|---|---|
| Combination filter | 默认构建 axis 的**全部组合**；用表达式过滤，如 `!(job_family=="management" && region=="northwest")` 表示排除 management 在 northwest 的组合。注意判等用**双等号 `==`** |
| Run each configuration sequentially | 让 Jenkins **一个一个**构建各组合（而非并行），典型用于共享资源互相踩踏的场景 |
| Execute touchstone builds first | 先跑一组构建作为 **sanity check**。启用后出现两个字段：① 一个 combination filter 指定先跑哪些；② 后续处理继续所必须满足的条件，可选 **Stable 或 Unstable** |

> [!info] 建议复习原书图表：第 320 页 - 图 8-46 / 8-47
> 图 8-46 配置 touchstone builds；图 8-47 是启用 touchstone 后整体 console output。核心结论：touchstone 构建**先执行，并以其结果作为整批是否继续的门槛**，且总日志里有下钻各 combination 输出的链接。

###### Pipeline compatibility（p320）

> [!warning] 没有等价的单个 Pipeline step
> Multiconfiguration 项目**没有**被封装成单个 pipeline step。在 **Scripted Pipeline** 里要靠 **Groovy 循环构造 task map + `parallel` step** 自己实现。

与上例等价的 pipeline 代码（原书注明基于 CloudBees 示例）：

```groovy
def axisRegions = ["northwest","northeast","southwest"]
def axisJobFamilies = ["developers","infrastructure",
 "management","testing"]
def myTasks = [:]
for(int i=0; i< axisRegions.size(); i++) {
    def axisRegionSetting = axisRegions[i]
    for(int j=0; j< axisJobFamilies.size(); j++) {
        def axisJobFamilySetting = axisJobFamilies[j]
        myTasks["${axisRegionSetting}/${axisJobFamilySetting}"] = {
            node(axisRegionSetting) {
                println "Running task on job family ${axisJobFamilySetting}
                  for region ${axisRegionSetting}"
                
            }
        }
    }
}
stage ("BuildMatrix") {
    parallel myTasks
}
```

要点拆解：

| 代码点 | 说明 |
|---|---|
| `myTasks["${axisRegionSetting}/${axisJobFamilySetting}"]` | map 的 key 决定并行分支的**展示名**，带上两个 axis 值才能在日志/界面里区分 |
| `node(axisRegionSetting)` | 直接把 axis 值当节点 label 用 |
| `def axisRegionSetting = axisRegions[i]` | 在循环体内用**局部变量做快照**，规避 Groovy 闭包晚绑定导致所有分支拿到同一个循环末值 |
| `stage("BuildMatrix") { parallel myTasks }` | 用 `parallel` 一次性并发展开，语法详见第 3 章 |

> [!question] 自测
> 为什么矩阵项目的 Groovy 等价实现里，每个 task 的 key 必须带 region/family？如果把 key 写成一个固定字符串会怎样？

##### 8.2.6 Ivy Projects（p321）

Ivy 项目用 Ivy 相关文件（`ivy.xml`、`build.xml` 等）提供简化的构建操作与附加功能。

- 除本章开头讲的通用 options/sections 外，关键是 **Ivy Module Configuration** 区段：可基于 `ivy.xml`、`build.xml` 及其他文件构建（图 8-48）。
- 需要路径的字段**相对于所用 workspace**。若是标准结构 + 直接了当的构建，大多数字段用默认值即可——但**实际 targets 必须自己填**。

> [!warning] Targets 下方有两个 Advanced 按钮
> - **上面那个**：展开 "Build with" 区段的高级选项，例如指定另一个名字的 build file。
> - **下面那个**：展开 Ivy Module Configuration 区段的通用高级选项，其中包含"把 modules 构建为独立 job"。

> [!info] 建议复习原书图表：第 321-323 页 - 图 8-48 ~ 8-51
> 图 8-48 基础配置；图 8-49 展开的两组 Advanced 选项；图 8-50 Ivy 构建的 console output（左侧列出被执行过的 Ant targets 及其链接）；图 8-51 通过 Ivy job 输出页左侧的 **Modules** 菜单进入各 module 的构建信息。核心结论：Ivy 项目把 Ant/Ivy 的 target 与 module 结构**直接暴露成 Jenkins 里可导航的对象**。

##### 8.2.7 Folders（p323）

> [!abstract] Folder ≠ View
> 传统 **view 只是在 dashboard 上过滤/裁剪 Job 列表**（通过主项目列表顶部的 "+" tab 配置）；Folder 则是真正的**命名空间容器**，能承载共享库与独立权限，并把命名空间变成 Job 全名的一部分。

Folder 让一组 Job 共享四样东西：

| 能力 | 说明 |
|---|---|
| A container | 真正容纳一组 Job 的容器（区别于只做显示过滤的 view） |
| A namespace | 该命名空间会成为 **Job 路径的一部分** |
| Shared libraries | Folder 可拥有**只属于该 folder 内项目**的共享库 |
| Separate permissions | 前提：安装 **Role-Based Authorization Strategy plugin** 并配置 role-based 权限（详见第 5 章） |

###### Creating a folder（p325）

从 Jenkins dashboard 选择 Folder item（图 8-53）并输入名字 → 进入 folder 配置页（图 8-54）。配置页自上而下：

| 区域 | 内容 |
|---|---|
| 顶部 | Display Name（对外展示名）、Description |
| Health metrics | 标识 folder 内 item 的哪些属性参与整体健康度。**截至本书写作时只有一种："Child item with worst health"**；另有 **Recursive** 选项决定是否让子 folder 中的 item 也参与该指标 |
| Properties | 有没有内容取决于已安装插件；用于定义该 folder（及子 folder）内 item 专属的工具或配置，例如 JIRA project configuration |
| Pipeline Libraries | 配置对 folder 结构内所有 job 可见的共享库。字段/设置与全局共享库相同（详见第 6 章），**两处差异**：① 这些库**不是 trusted**，不能像全局共享库那样做未审批的调用或方法调用；② 只对 folder 结构内的 item 可见 |
| Pipeline Model Definitions | 指定可运行 Docker 的 agent label 与 folder 级 Docker registry |

> [!warning] Folder 级共享库不是 Trusted Library
> Folder 共享库**不能**发起未审批调用（unapproved calls / method invocations）。这直接决定了某些 Groovy/系统级代码能否写在里面。

> [!note] 为什么需要 Pipeline Model Definition
> Jenkins **默认假设所有 agent 都能运行 Docker pipeline**。在 Windows 这类传统上无法直接跑 Docker daemon 的环境里该假设不成立：如果 pipeline 没显式指定 agent、又被调度到不能跑 Docker 的节点上，pipeline 就跑不起来。解决办法：给能跑 Docker 的 agent 打 label，在此处填上该 label，Jenkins 就会为 folder 中"需要 Docker 但未显式指定 agent"的 item 选用这些 agent；同理可指定只作用于该 folder 的 Docker registry（图 8-54）。

###### Creating items in a folder（p326）

- 切到 Folder 项目后，页面中央有 "create new jobs" 链接，左侧菜单也有 New Item（图 8-55）；左侧另有 **Delete Folder**。
- 新建的 item 归属于 folder 的命名空间，**全名包含该命名空间**——就像在操作系统目录里创建文件。
- 正如目录里还能建目录，**folder 里也能再建 folder**。

> [!tip] Views Within Folders
> Folder 主页顶部有两个小 tab：`All`（列出 folder 内全部 Job，等同 dashboard 的 All）和 `+`（进入配置 folder 内自定义 list view 的界面）。

###### Moving existing items into a folder（p327）

- 打开 item 主页，点击左侧 lefthand menu 里**形似手推车（hand truck）的 move 图标**；也可以直接在 job 的 URL 末尾追加 `/move`。
- 随后用下拉列表选择目标 folder，点 **Move** 按钮（图 8-56）。
- 想把 item 从 folder 移回 Jenkins 顶层，在目标列表里选择 **"Jenkins"**。

###### Managing permissions for folders（p328）

- 需要为 folder 内 item 单独管理权限时，使用 **Role-based Authorization Strategy plugin**：可围绕 Jenkins 中的 item 定义 role 与 group，特别适合多个团队共用一个 Jenkins 实例的场景。
- 管理员可以在 folder 内围绕每个已定义 role 建 group；team leader 可被授权管理该 folder 内 group 的成员。
- 该插件详见第 5 章。

##### 8.2.8 Multibranch Pipeline Projects（p328）

> [!abstract] 本质
> Multibranch Pipeline ≈ **一个 Folder 项目 + 每个分支一个 Job**。判定标记是**分支里有没有 Jenkinsfile**，扫描过程称为 **branch indexing**。

###### Configuration（p328）

创建 Multibranch Pipeline 项目时，通常指向的是**一个 SCM 仓库**而不是某个具体分支（图 8-57）。

| 配置段 | 要点 |
|---|---|
| Branch Sources → Behaviors | 默认含 **"Discover branches"**：探查 SCM 仓库有哪些分支并为它们建 Job。用 Add 按钮可加更多 behavior（由具体 SCM plugin 提供）：按 pattern 忽略分支、指定 clone 选项、清理 workspace 等 |
| Property strategy | 二选一：**All branches get the same properties** / **Named branches get different properties**（后者可指定若干命名分支 + 属性；当前唯一可用属性是 **"Suppress SCM triggering"**，即抑制该分支的常规 commit 触发） |
| Build Configuration | 当前只有一个选项：**"by Jenkinsfile"** —— 在检出项目的根目录找 `Jenkinsfile`。下方 Script Path 可改路径，但**建议保持默认以便标准化** |
| Scan Multibranch Pipeline Triggers | 可设为 **"Periodically if not otherwise run"**；这是常规通知机制（commit trigger 等）失效时的兜底，间隔即"你愿意为等待检查变更所接受的最长时间" |
| 其余区段 | 与 Folder 项目相同：Health metrics、Pipeline Libraries、Pipeline Model Definition（见 "Folders" p295） |

###### Branch indexing（p330）

初始配置后 Jenkins 执行 branch indexing，在各分支中查找 Jenkinsfile；找到就自动为该分支建 Job 并构建。日志里能看到 Jenkins 检查分支**是否满足"有 Jenkinsfile"这一 criterion**，满足则触发构建，左下 Build 区能看到构建在跑（图 8-58）。索引完成后，Multibranch 项目里就有与各匹配分支对应的 Job（图 8-59）。

###### Individual job output and configuration（p331）

- 可下钻到每个自动生成的 Job，看到 **Stage View 形式**的输出/构建结果页。
- 页上有 **View Configuration** 链接，进到该单独 Job 的配置页，能看到 General、Build Triggers 等常见区段，也能勾选和输入。
- **但页面底部没有 Save 或 Apply 按钮**——该配置由上层 Multibranch Pipeline 项目的 branch indexing 生成，**只读**。

> [!warning] 看似能改，实际改不了
> Multibranch 子 Job 的配置页可交互但无法保存。正确做法是**修改 Jenkinsfile**，而不是改 Job 配置——这也正是 **Pipeline as Code** 想要的行为约束。

###### Incorporating new branches（p331）

场景：本地 Git 仓库里 `master` 无 Jenkinsfile（故无 Job）、`test` 有 Jenkinsfile（故有 Job）。从 `test` 切出新分支 `newbranch`（继承包括 Jenkinsfile 在内的所有文件）并 push 回远程 → 触发 branch indexing（图 8-60）→ Jenkins 判定 newbranch **"Met criteria"**（即有 Jenkinsfile）→ 为其创建新 Job（图 8-61）并启动构建（图 8-62）。

> [!tip] 分支实验的边际成本
> 该机制让"随手开分支做实验"自动获得对应 Jenkins Job，不需要人工建 Job。

> [!warning] Branch Indexing Versus Build Now（原书专门提示）
> 手动触发有两条路：① 左侧菜单 **Scan Multibranch Pipeline Now**（跑 branch indexing）；② 对单个 Job 点 **Build Now**。
> 注意：**即便已经用 Build Now 构建过同一份变更，再跑一次 branch indexing 仍会为同一变更再构建一次**，即产生重复构建。

##### 8.2.9 GitHub Organization Projects（p333）

- GitHub Organization 是一组 GitHub 项目的集合，并提供建 **team**（对若干项目有不同访问权限的组）的基础设施。典型用途：把公司的项目集合收在同一个伞形结构下。
- 结构上最容易的理解方式：**一组 Multibranch Pipeline 项目的集合**——organization 里每个 repository 对应一个 multibranch 区域；每个含 Jenkinsfile 的分支对应一个 Job。

> [!note] 其他 organization 类型
> Bitbucket 仓库同样可以有 "organization" 项目（见 8.2.10），以后还可能增加其他类型；本节机制通用。

###### Creating a GitHub Organization project（p334）

1. 前置：安装 **GitHub plugin**，并在 **Configure System** 里配置好 GitHub server（见 "GitHub project" p253）。
2. New Item 选择 GitHub Organization（图 8-63），填写项目名。
3. 告诉 Jenkins **organization 名**并提供访问所需 credentials（图 8-64）。

> [!tip] Credentials for GitHub
> Jenkins 可以基于你的 GitHub 用户名与密码生成 **token 类型凭据**（详见 "GitHub hook trigger for Git polling" p261）。

其余配置：

- 可添加额外的 advanced behaviors，大多围绕**自动发现**或**分支/项目/PR 的包含与排除**；多数字段旁有 help 按钮。若目标只是"让 Jenkins 处理所有带 Jenkinsfile 的项目和分支"，通常**无需修改**。
- 其余选项与前面章节一致：项目本地共享库、health metrics、pipeline model definition（Docker agent）。
- 页面最后一项需特别说明：**Automatic branch project triggering → "Branch names to build automatically"**，填**正则表达式**指定触发时实际构建哪些分支。它**不阻止 Jenkins 自动创建 Job，只阻止在有变更时构建**。默认正则是让所有分支都构建。

###### Webhooks（p335）

- Webhook 让应用向 GitHub **"订阅"事件**；事件发生时向指定外部 URL 发出 **HTTP POST** 通知，并携带附加配置的 **payload**（图 8-66）。
- 权限足够时，**Jenkins 甚至可以自动创建 webhook**（图 8-65）。
- 生效前提：Jenkins 必须能访问 GitHub organization 以建立 webhook；且 **GitHub 必须能访问 Jenkins 才能完成 POST**。

> [!warning] 网络可达性是硬约束
> 若 Jenkins URL 位于**防火墙之后**，GitHub 无法完成 POST，organization 项目的自动触发链路会断。

- 除 push 型 webhook 外，还可用左上角菜单 **"Scan Organization"** 主动扫描 organization 的 PR 或更新，等价于**对该 organization 下每个项目重跑一次 branch indexing**（图 8-67）。

> [!info] 建议复习原书图表：第 336-337 页 - 图 8-65 / 8-66 / 8-67
> 图 8-65 GitHub webhook 配置界面；图 8-66 webhook payload 片段；图 8-67 重新扫描 organization。核心结论：webhook payload 携带事件细节，Jenkins 据此判断要构建哪个分支/PR；而 Scan Organization 是 webhook 之外的人工兜底手段。

##### 8.2.10 Bitbucket Team/Project Projects（p338）

| 名称 | 含义 |
|---|---|
| Bitbucket Team | 公共 Bitbucket 站点上某个 team 关联的一组项目 |
| Bitbucket Project | 企业内安装的 **Bitbucket Server** 实例 |

- 功能由 **Bitbucket Branch Source plugin** 提供；在 New Item 列表里选择该类型（图 8-68）。
- 配置与 GitHub Organization 项目几乎相同（图 8-69）：
  - 前置条件：Jenkins 里已有 **username/password 凭据**，且是登录 Bitbucket 用的**邮箱地址与密码**。
  - 唯一的"坑"：**Owner 字段必须是已在 Bitbucket 上建好的 team name（不是 username）**，且**不能含连字符、空格等特殊字符**——这是 Bitbucket 的存储形式（虽然显示可能不同）。

> [!warning] Owner 填错是最常见的配置失败点
> 填成个人 username，或用了带连字符/空格的显示名，都会导致扫描不到项目。

- 之后的工作流与 GitHub Organization 基本一致：用凭据连接 → 扫描 Owner 指定 team 下的项目 → 为每个合格 repository 建 Multibranch Pipeline 项目（图 8-70）→ repository 内含 Jenkinsfile 的分支触发构建（图 8-71）。

##### 8.2.11 Project Icons（p341）

为便于在 list view 里区分项目类型，Jenkins 2 引入了额外图标（图 8-72，位于 "S" 列）：

| 序号 | 图标代表 |
|---|---|
| 1 | 传统常见 Jenkins job |
| 2 | 已完整配置的 **Bitbucket** organization 项目（取站点上已配置 organization 的图标） |
| 3 | 来自 GitHub 的简单项目 |
| 4 | 已完整配置的 **GitHub** organization 项目 |
| 5 | **尚未配置完成**的 GitHub Organization 项目 |
| 6 | **尚未配置完成**的 Bitbucket Team/Project 项目 |
| 7 | Folder 项目/结构 |
| 8 | Multibranch Pipeline 项目 |

> [!note] 图 8-70 里的另一类图标
> 该图中三个 item 的图标表示存放在 Bitbucket 中的 Git 项目。

##### Summary（p341）

- 本章深入讲解了 Jenkins 用户可用的常见项目类型。全书虽聚焦 Pipeline 项目，Jenkins 仍支持**大量仍在使用、仍有价值的 legacy 类型**；Jenkins 2 又新增了一批类型。
- 新类型的关键能力：**以 Jenkinsfile 为标记，自动发现 SCM 中可构建的项目**，并为含 Jenkinsfile 的分支自动创建 Job。
- Folder 类型把分支 Job 聚合成一个 Multibranch Pipeline 配置；若干 folder 又可组成 GitHub Organization 或 Bitbucket Team/Project 配置。
- 除项目类型本身外，还覆盖了许多通用配置选项及可用的对应 pipeline 语句。
- 收获：既能为用例选对类型（若不是 Pipeline），也具备把既有功能转换成 pipeline 形式的背景。
- 下一章进入 Jenkins 的新界面 Blue Ocean，并看本章讨论的 pipeline 导向项目类型在该界面中的样子。

> [!warning] 原文疑似笔误
> 原文 Summary 中写作 "a GitHub Organization **Organization** or Bitbucket Team/Project configuration"，"Organization" 重复。笔记按原文标注，不作改写。

---

### 第 9 章 The Blue Ocean Interface（p343）

> [!abstract] 本章主线
> Blue Ocean 是与 **Declarative Pipeline** 并列的 Jenkins 2 另一关键创新。它把 pipeline 的 **stage 定义**直接映射成图形元素（halo 圆环 + 颜色 + 符号），并额外提供**可视化 Pipeline 编辑器**。
>
> 本章分两部分：**Part 1** 用 Blue Ocean 观察与管理已有 pipeline 的执行和输出；**Part 2** 用编辑器创建、编辑、调试 pipeline。

Blue Ocean 能力清单（p343）：

| # | 能力 |
|---|---|
| 1 | 提供 pipeline 处理过程的图形化表示 |
| 2 | 提供图形界面创建新的 Declarative Pipeline |
| 3 | 以 **stage 粒度**分段展示处理过程，并可在该层级下钻日志 |
| 4 | 支持 Multibranch Pipeline 项目的**分支视图** |
| 5 | 支持 Multibranch Pipeline 项目的 **pull request** |
| 6 | 提供从源码管理仓库创建 pipeline 的**引导式设置** |
| 7 | 提供基于"加 stage、加 step"的 pipeline 编辑器（**点选 + 输入**结合） |
| 8 | 相比 Stage View **更好地表达并行 stage** |
| 9 | 提供回到 classic（legacy）Jenkins 视图的链接 |

> [!note] 界面如何“长出”图形
> Blue Ocean **以 pipeline 中的 stage 定义为锚点**生成图形元素：圆形图标与颜色表示处理进度与成功/失败状态；日志可按 step 分段查看并点开细节。

> [!warning] Existing Issues（原书明示的技术时效）
> 本书写作时 Blue Ocean 的正式发布仍相对早期，**超出基础核心功能时可能遇到不少问题**。尤其是 **pipeline 编辑器无法录入或处理某些对 Declarative Pipeline 合法的语法**。原书会在出现处标注并尽量给出 workaround；实践中应先查 Blue Ocean 与 Jenkins 最新版本是否已修复。

#### 9.1 Part 1: Managing Existing Pipelines（p344）

按屏幕逐个走查：Dashboard → Project-Specific Page → Run Page。

> [!tip] 复习定位
> 9.1 解决"怎么看已有 pipeline"；9.2 解决"怎么用编辑器写 pipeline"。

##### 9.1.1 The Dashboard（p344）

- 入口一：Jenkins dashboard 左侧主菜单里有启动 Blue Ocean 的菜单项（图 9-1）。
- 入口二：浏览器直接访问 **`<your Jenkins URL>/blue`**。
- 两者都打开 Blue Ocean dashboard（图 9-2）。

> [!note] Dashboard ≡ Pipelines 页
> 该 dashboard 映射到更具体的 "pipelines" URL，所以也可称作 **pipelines 页**。它聚焦 Pipeline 项目，但**所有 job 都会出现在这里**。

导航元素一览：

| 位置 | 元素 | 作用 |
|---|---|---|
| 顶部蓝条 | Jenkins / Pipelines 链接 | 回到本页（例如搜索过滤后想恢复完整列表） |
| 顶部蓝条 | Administration | 进入传统 **Manage Jenkins** 管理页 |
| 顶部蓝条 | 方框 + 右箭头图标 | 回到 classic Jenkins dashboard |
| 顶部蓝条 | Logout | 登出 |
| 第二行 | Pipelines | 与上一行的 Pipelines 同作用 |
| 第二行 | 放大镜 | 搜索：输入表达式按名称过滤 pipeline（例：输入 `o` → 只显示名字含 o 的项目，图 9-3） |
| 第二行 | New Pipeline 按钮 | 创建新 pipeline（本章另一节讲） |
| 页面底部 | 文本 | 显示当前 **Blue Ocean 版本**与其所运行的 **Jenkins 版本** |

项目行字段（Table 9-1. Dashboard field descriptions）：

| 字段 | 说明 |
|---|---|
| Name | 项目名 |
| Health | Jenkins 健康指示（最近几次运行的成功或失败） |
| Branches | 仅对 Multibranch Pipeline 项目有效：各分支最近构建的状态 |
| PR | 若存在活跃 pull request（如 GitHub 项目），显示未处理 PR 的数量 |
| Star icon | 切换该项目为 "favorite" |

- Name 与 Health 指示与 classic Jenkins 视图相同。
- Branches 列**只对**新式 Multibranch Pipeline 项目有意义（详见第 8 章）。
- PR 列只在存在活跃 PR 时出现（PR 详见本章后文）。

###### Favorites（p348）

- 最后一列（无列名）的星标可把项目加为 favorite：即在页顶 **Favorites 区**生成该项目的快捷方式（图 9-4）。再点一次星标即移除——星标本质是 **toggle**。
- favorite 快捷方式右侧提供若干选项（后文讲）。

> [!warning] Favorites 的容器陷阱
> 无论星标出现在行内还是 header 里，用途都是切换 favorite 状态。但若条目是**其他条目的容器**（如内含多个 job 的 Multibranch Pipeline 项目），favoriting **只有在能确定"默认对象"时才生效**——例如 Multibranch 项目会 favorite **master 分支**。若找不到合适的默认值，会报错：
>
> ```
> Favoriting Error
> No default branch (e.g. "master") to favorite.
> ```

点击 dashboard 上任一项目即进入该项目专属页面。

##### 9.1.2 The Project-Specific Page（p349）

- 顶部是我们熟悉的 Blue Ocean header：Jenkins、Pipelines、Administration、Go to Classic、Logout。
- 下方大蓝条：表示项目最近一次运行健康状况的图标（如太阳）、pipeline 名（也是到该 pipeline activity 页的链接）、星标；其后的**齿轮图标**是回到该 pipeline job 的 **classic 配置页**的直链。
- 每个项目页都有三个视图：**Activity / Branches / Pull Requests**。下面分别看简单（单分支）Job 与 Multibranch Job 在这三个视图下的功能。

###### Simple pipeline Activity view（p349）

- Activity 视图 = 该 pipeline 的**全部活动（运行）**，是默认视图，包含该 pipeline 所有已执行分支的运行。
- 若从 dashboard 选了一个**尚未运行过**的 job，会看到图 9-5 那样的界面。
- 用左上角或对话框里的 **Run** 按钮启动运行；运行中左侧圆形图标（halo）会**逐渐填充**；最右列图标可用于**停止**运行（图 9-6）。

Blue Ocean 状态—颜色—符号映射（Table 9-2）：

| Status | Color | Symbol |
|---|---|---|
| Successful | Green | Check mark |
| Unstable | Yellow | Exclamation point |
| Failed | Red | X character |
| In progress | Blue | None |
| Not run yet | Gray | None |

> [!note] “Halo”术语约定
> 运行中的 job / stage 会显示一个**逐渐被填充的圆环轮廓**，原书在后续章节统一称其为 **halo**。执行完成后 halo 被填满、着色并加上状态符号（如图 9-6）。

- 除用 Run 触发新运行外，列表里**历史运行可用行尾的圆形箭头（rerun）图标重放**（图 9-7），这就是 **Replay**：重跑当时那份当前代码（详见第 2 章）。
- 页面上还有 **Go to Classic** 图标（右上角的方框 + 右箭头），是 Blue Ocean 跨屏通用元素。在简单 pipeline 的 Activity 视图里点它，会进到该 job 的 **Stage View**（图 9-8）。

###### Simple pipeline Branches and Pull Requests views（p352）

- 与 Activity 同一行还有 **Branches** 和 **Pull Requests** 两个 tab。它们**对所有 pipeline 都展示，但只对 Multibranch Pipeline 有意义**。
- 对非 Multibranch Pipeline 点击任一 tab，只会弹出错误对话框说明不适用，并给出了解更多信息的链接。

###### Multibranch Pipeline Activity view（p352）

- 图 9-9。每行代表某个分支的一次运行；点击行内任意位置（最右列图标除外）会打开该次运行的详情屏。
- 各列名与取值大多自解释，唯独最后一列需注意：点那个**圆形箭头**会重跑该次运行（对历史运行而言即 replay）。启动后左侧 Status 列变 halo，行尾图标变成可用于停止构建的图标——与简单 pipeline 一致。
- 若同一次运行含多次提交，"Latest message" 旁会出现 **"n commits"** 通知（图 9-10），点击进该次运行详情屏。
- **Branch 列头本身可作为过滤器**：点击列头会变成可编辑字段，可从下拉选或输入分支名（图 9-11）；点分支名右侧的 **"X"** 关闭过滤视图。
- Go to Classic 是**上下文相关**的：此处点它会进到 Multibranch Pipeline 项目的 classic 页面（图 9-12）。

###### Multibranch Pipeline Branches view（p354）

- Activity 视图展示所有分支的所有运行；**Branches tab 则在更高层级把各分支当作独立 job** 来操作（图 9-13）。
- 每行 = 一个分支：左侧是整体健康指示与该分支最近运行状态，随后是分支名和最后更新它的 **SHA1 commit**。
- "Latest message" 字段多数情况下是 **"Branch indexing"**——因为那是 Jenkins 扫描变更时跑的进程。
- 点击行（末尾四个图标除外）进该分支最近一次运行的详情屏。
- 行尾四个可点图标（Table 9-3）：

| 图标 | 用途 |
|---|---|
| Play（circle with arrowhead） | 在该分支上执行一次新的 pipeline 运行 |
| Activity（circle with clock hands） | 切到**按该分支过滤**的 Activity 视图 |
| Pipeline editor（pencil） | 在该分支的 pipeline 上打开 pipeline 编辑器（**若 pipeline 非声明式可能抛错**） |
| Favorite（star） | 切换该分支在界面中的 favorite 状态 |

###### Multibranch Pipeline Pull Requests view（p355）

**Pull Request 背景**（以 GitHub 为例）：PR 是把新的或更新后的代码合并进 GitHub 上既有仓库的**门禁机制**，来源有两种：

1. 用户 **fork** 他人的 GitHub 仓库，在自己的 fork 里做改动，想贡献回原项目；
2. 用户在既有项目里**新建分支**，代码打算合并进另一个分支。

两种情况下用户都能在 GitHub 界面创建正式 PR，说明来源与请求合并的目标；目标项目/分支的 owner 审阅后，若认为合适（且能干净合并），就合并进来，即"接受"该 PR。Jenkins 可以展示**来自项目 fork 的 PR**，并自动尝试构建它们，以帮助验证 PR 是否可安全接受与合并。

- 当关联 GitHub 项目存在来自 fork 的 open PR 时，它们会出现在 Pull Requests 视图（图 9-14），带状态、完成时间等常规列，以及 rerun 选项。
- 例中 **PR 4** 在 Jenkins 尝试构建时发生冲突。由于 Jenkins 与 GitHub 的连接已建立，"Jenkins 无法正确构建"这一事实也会**回显到 GitHub 界面**（图 9-15）。
- 处理选择：不接受 PR（关闭它），或解决冲突（本地改完 push 回去，或直接在 GitHub 上改）。例中直接在 GitHub 解决冲突并提交合并（图 9-16）。
- 冲突解决并合并回 GitHub 后，**Jenkins 自动检测到并重建该 PR**（图 9-17），这次构建成功；GitHub 侧显示 **"All checks have passed"**（图 9-18）。
- 接着在 GitHub 上用 **"Merge pull request"** 合并（图 9-19）。
- 合并后，下一个刷新间隔 Jenkins 会执行 branch indexing，检测到分支因合并 PR 而产生的新变更并**重建该分支**（图 9-20），同时加上"涉及多次提交"的 tag。
- PR 一旦合并，也会从 Pull Requests 视图中移除。

> [!info] 建议复习原书图表：第 356-359 页 - 图 9-14 ~ 9-20
> 这组图串起 PR 的完整生命周期：PR 构建冲突 → GitHub 侧回显 → 解决冲突 → Jenkins 自动重建 → checks 全绿 → 合并 → 分支重建 → PR 从列表消失。核心结论：Jenkins 与 GitHub 是**双向联动**的——Jenkins 的构建结果会成为 GitHub 的 check 状态，GitHub 的合并动作又反向触发 Jenkins 的 branch indexing。

##### 9.1.3 The Run Page（p360）

- 图 9-21 展示 Blue Ocean 中正在运行的 pipeline job。与其他页面一样有通用图形元素与可切换的 tab，但**无论选哪个 tab，顶部那条大横幅（"status banner"）始终保留**。

status banner 信息布局（p360）：

| 区域 | 内容 |
|---|---|
| 运行时背景色 | **蓝色**（表示正在运行） |
| 左上角 | halo，表示整体 job 完成度 |
| 紧随其后 | job 名、run number、四个 tab，以及已在其他页面见过的图标（含停止进行中构建 / 未运行时启动的按钮） |
| 下一行左侧 | 分支名、最后 commit 的 SHA1 |
| 下一行右侧 time 列 | **上**：本次运行已耗时（若已结束则为总耗时）；**下**：该 job 上次运行时间 |
| 该行中间 | 本次运行所纳入的变更信息（通常即触发这次运行的原因） |

- 主运行页里可切换的四个 tab：**Pipeline / Changes / Tests / Artifacts**。

###### Pipeline（p360）

- 图 9-22。banner 下方是该 pipeline 的图形表示，粒度为 **stage**，每个 stage 用一个 halo 表示；**并行编码/执行的 stage，其 halo 排在同一列**。

> [!note] 并行 stage 的表述差异
> 在 stage 内的 `parallel` step 里用传统 map 语法时，Blue Ocean 把各分支表示为**独立的 stage**；原书为简化，一律把这些 halo 称作 "stages"。而在 **Declarative Pipeline 1.2** 语法中，每个 parallel 分支本来就是真正的独立 stage（见第 7 章）。

- 每个 stage 执行时其 halo 相应更新；完成后 halo 被着色并加上表示成功/失败/unstable 的符号（见 "Blue Ocean Color Codes and Symbols" p322）。
- **部分填充的 halo** = 该 stage 的工作正在进行；**灰色/空的 halo** = 该 stage 尚未被处理。
- 图形表示下方是按 step 分段的日志区；另一个特性是**屏幕其他部分会按当前激活的 stage 做过滤**。运行结束后点击某 stage 的 halo 即可激活它；**任一时刻有且只有一个 stage 处于激活状态**（并行 stage 除外）。

> [!note] Skipped Stages
> Blue Ocean 还能显示 "skipped" stage——即 **Declarative Pipeline** 中因 `when` 语句而未执行的条件 stage（条件语句见第 7 章）。

###### Step logs（p362）

Pipeline 视图底部的区域可查看 pipeline 任一 stage 的日志，并按 **step** 分段；显示的 step 集合取决于上方图形表示里当前选中的 stage。

每个 step 在 stage 里显示为单独一行。step 日志条目的字段（Table 9-4）：

| 字段 | 表示形式 | 用途 |
|---|---|---|
| Status | 颜色码 + 符号（与前述方案一致） | 显示该 pipeline step 的状态（成功/失败等） |
| Show log | 折叠时为**右箭头 `>`**，展开时为**下箭头 `V`** | 切换是否显示该 step 的详细日志 |
| Description | 实际 step 与描述 | 显示 step（命令）及其描述，与 **Snippet Generator** 一致 |
| Duration | 时间（通常为秒） | 显示本次运行中该 step 的执行耗时 |

###### Combined Steps（p363）

若两个或更多 step 被合并进同一条命令，它们在该区域**仍会被拆成独立的 step 行**。例如 pipeline 里有：

```groovy
sh "${tool 'gradle32'}/bin/gradle build"
```

`tool` 与 `sh` 会显示为**两行**；但由于 `tool` step 包含在 `sh` step 之内，它没有独立的日志条目，**展开 tool 那一行不会看到任何额外信息**。

> [!warning] 合并 step 的日志陷阱
> 组合命令里被嵌套的那个 step（如 `tool`）在 Blue Ocean 里可见但**无法展开出日志**。排障时要看外层 step（如 `sh`）的日志。

- 另外，某些 step（如 mail step）**可能没有任何日志输出**；另一些可能只反映一个结果，例如 "Build Succeeded"。
- 该区域的主要收益：**选中 stage → 选中 stage 里的 step → 只看这个 step 的日志**。点击行第二列的 `>` 展开日志，符号变 `V`；再点一次折叠。

> [!info] 建议复习原书图表：第 363 页 - 图 9-23
> 展开了所选 stage（Test）中若干 step 日志的 Pipeline 视图，同时可注意**其中一个 stage 处于 failed 状态**。核心结论：日志可按 stage/step 两级精确定位，失败 stage 在图形上一眼可辨。

- 在 step 行集合的**正上方最右侧**还有两个日志相关图标：
  | 图标 | 作用 |
  |---|---|
  | 方框 + 斜向箭头 | 在全屏新窗口里显示所选 step 的日志 |
  | 向下箭头 | **下载**一份日志副本 |

###### Changes（p364）

Changes tab 展示本次运行在源码管理中所做的**变更集合**（图 9-24）。字段说明（Table 9-5）：

| 字段 | 说明 |
|---|---|
| Commit | Git commit SHA1 的**一部分**（足以唯一标识） |
| Author | 提交者的用户 ID |
| Message | 提交时填写的说明 |
| Date | 最近一次运行的日期（若距上次运行不足 24 小时，则显示时间） |

> [!tip] 可直接跳转到源码系统
> 该界面可以选中并点击任一 commit，**跳转到源码管理系统里的对应变更**。例如点击高亮的 commit 会跳到 GitHub 上该 commit 的详情页（图 9-25）。

> [!note] 与 classic 视图的关系
> Changes 屏上的信息是 **classic 视图 build output 屏信息的子集**（图 9-26）——Blue Ocean 做了精简。

###### Tests（p366）

JUnit 这类插件可以归档测试结果并让 Jenkins 汇报。假设 pipeline 里有真正跑测试的 step，可用如下代码归档测试结果：

```groovy
junit '**/build/reports/**/*.xml'
```

这类代码通常放在"总是执行"的后处理里：

| Pipeline 类型 | 写法 |
|---|---|
| **Declarative Pipeline** | `post { always { junit '**/build/reports/**/*.xml' } }` |
| **Scripted Pipeline** | 放在 `try-catch-finally` 的 `finally` 块里：`finally { junit 'build/reports/**/*.xml' }` |

- classic 视图里，Jenkins 基于这类 step 能生成测试成功/失败的**趋势报告**，以及失败测试的详情屏（图 9-27）。
- Blue Ocean 的 Tests 视图提供类似的失败测试详情屏：
  - 若**没有**包含归档测试的 step → 显示 "There are no tests archived for this run."
  - 若**全部通过** → 显示类似图 9-28 的提示。
- pipeline 通常会配置为：**测试失败把构建结果置为 "unstable"**，在 Blue Ocean 中用**黄色 + 感叹号**表示，Tests 视图显示 unstable 状态与失败测试详情（图 9-29）。
- 可以**展开每个失败测试的行**查看相关日志，就像 Pipeline tab 上的 step 日志一样。

###### Artifacts（p367）

若 pipeline 配置了产出并归档制品，Artifacts 页可查看、打开或下载这些制品；对应 classic 视图里的 **Build Artifacts** 部分（图 9-30）。

归档 step 的简单形式：

```groovy
archive 'build/libs/**/*.jar'
```

同样通常放在"总是执行"的后处理里：

| Pipeline 类型 | 写法 |
|---|---|
| Declarative | `post { always { archive 'build/libs/**/*.jar' } }` |
| Scripted | `finally { archive 'build/libs/**/*.jar' }` |

Artifacts 视图要点（图 9-31）：

- 列表第一项总是 **`pipeline.log`**——本次 pipeline 运行的日志，**即使没有归档任何其他制品也始终可用**。
- 最右侧图标可**单件下载**制品；点击制品名可"打开"制品（除 pipeline log 外，多数制品的"打开"实际就是下载）。
- 底部有 **Download All** 按钮，可把所有列出的制品**一次打包成 ZIP 下载**（图 9-32）。

> [!note] 制品与测试结果不止两处可访问
> 除了 Blue Ocean 的 run 屏和 classic 视图，这两类信息也能从 Job 的 **Stage View** 访问（图 9-33）：顶部中间附近可访问 artifacts，顶部右侧是测试趋势图。

> [!info] 建议复习原书图表：第 369-370 页 - 图 9-32 / 9-33
> 图 9-32 展示把所有制品打包为 ZIP 下载；图 9-33 展示 Stage View 中的 Last Successful Artifacts 与 Test Result Trend 图。核心结论：**同一份测试/制品数据在 classic、Blue Ocean、Stage View 三个入口都能取到**，只是呈现粒度不同。

#### 9.2 Part 2: Working with the Blue Ocean Editor（p370）

> [!abstract] 定位
> Pipeline 编辑器让你（**在能力范围内**）通过更可视化的界面创建与更新 pipeline 及其组成部分。本部分覆盖两个用例：① 为一个尚无 Jenkinsfile 的项目创建新 pipeline；② 用编辑器在已有 pipeline 里增删改内容。

##### 9.2.1 Creating a New Pipeline Without an Existing Jenkinsfile（p370）

已有 Jenkinsfile 是改动的良好基础，但**也可以从零创建**——事实上这是用 Blue Ocean 创建新 pipeline 时的默认工作流。

步骤（图 9-34 ~ 9-41）：

1. 若 Jenkins 里还没有任何 pipeline，打开 Blue Ocean 会看到图 9-34 那样的空状态，直接点对话框里的按钮创建。
2. 若已有 pipeline 项目，它们会出现在 dashboard 的 pipelines 列表里；此时点 dashboard 右上角的 **New Pipeline** 按钮。
3. 选择源码仓库位置（图 9-35）。可选：**Git**（你有访问权限的 Git 仓库）、**GitHub**、**GitHub Enterprise**、**Bitbucket Cloud**、**Bitbucket Server**。示例选 GitHub。
4. 连接 GitHub 需要 **access token**（图 9-36）。这个 token 需你**自己在 GitHub 上生成**：已有则粘贴；没有则点 "Create an access key here" 链接直达 GitHub（会先让你登录，再进入创建 token 的界面，图 9-37）。
5. 创建 token 界面上 **Jenkins 所需的权限已经被预先勾选**；你只需在 "Token description" 字段填点内容，滚到底部点 **"Generate token"**（图 9-38）。
6. 复制 token 粘回 Jenkins，点 **Connect**；Jenkins 会访问你的 GitHub 账号并列出可选 organization（图 9-39）。
7. 选定 organization 后，列出其中的 repositories（图 9-40），有搜索框可过滤；选择 repository 后点 **Create Pipeline**。
8. 若所选 repository **已有 Jenkinsfile**，Jenkins 会自动尝试按该文件创建 pipeline 实例并运行；若**没有**（图 9-41，示例仓库 `blue-ocean-demo`），Jenkins 会报告这一点并给出创建 pipeline 的按钮。

> [!note] Progress Indicators
> 向导过程中，左侧有一条竖线用熟悉的 **halo** 跟踪进度：进行中的步骤 halo 是**蓝色空心**，完成的步骤 halo 变**绿色、填充并打勾**。这是**刻意**与 Blue Ocean 展示 pipeline stage 的方式保持一致。

##### 9.2.2 Working in the Editor（p375）

> [!abstract] 编辑器的基本思路
> 不是纯手打 Declarative Pipeline 代码，而是**GUI 元素（如从列表选择）+ 少量输入**混合来创建 pipeline 主体；保存时 Jenkins **补全必要语法**，把你的改动落成 Jenkinsfile 里的 Declarative Pipeline，随后可 commit 并 push 回项目仓库。

初始界面（图 9-42）元素：

| 区域 | 元素 |
|---|---|
| 顶行 | 本章前面讲过的标准 Jenkins "primary" 链接 |
| 第二行 | 仓库名（**不是链接**）、Cancel 按钮（退出编辑器）、Save 按钮（保存改动） |
| 主区左侧 | **Start halo** 用线连到一个空 halo；第二个 halo 里的 `+` 表示可点击**添加新 stage** |
| 主区右侧 | 指定 pipeline 元素、选择或输入其取值的地方 |

###### Specifying global parts of the pipeline（p375）

以指定 agent 为例：

1. **Pipeline Settings** 区段的 **Agent** 字段有下拉列表可选 agent 类型（图 9-43）。示例选择 **`node`**（使用可用的标准节点）。
2. 随即弹出 **Label\*** 文本框，填入 label，示例用 `worker_node1`（图 9-44）。
3. 对应的 Jenkinsfile 代码即：

```groovy
pipeline {
   agent{label 'worker_node1'}
```

4. 其下可添加 environment variables。示例设置变量 `COMPLETED_MSG` = `"Build done!"`：点击 Name 与 Value 标签右侧带 `+` 的圆，弹出文本框输入（图 9-45）。
5. 对应代码：

```groovy
pipeline {
   agent{label 'worker_node1'}
   environment {
      COMPLETED_MSG = "Build done!"
  }
```

> [!note] Other Global Sections
> 第 7 章讲过，`environment` 只是 Declarative Pipeline 结构里**多个全局区段之一**。截至本书写作时，**其他全局区段在编辑器里还没有各自的 GUI 界面**，预计后续会逐步增加。

###### Entry Errors（p378）

在编辑器字段里输入非法内容时，编辑器会**弹出提示**说明问题所在。例如把环境变量名写成 `COMPLETED-MSG`，编辑器会报错（图 9-46），因为**连字符不是环境变量名的合法字符**。

- 同时会看到 "A stage is required" 提示，因为此时还没添加 stage。
- 若已添加 stage 且 stage 内有错误或非法代码，会看到类似图 9-47 的提示。

> [!warning] Save 按钮只有“整体”语义
> 顶行的 **Save** 按钮用于**保存整个 pipeline 并更新源码控制**；你正在添加的**单个片段没有 Save/Apply 按钮**。实际上你的修改**已在编辑器里自动保存**，直接点击屏幕其他部分继续即可。

###### Adding a new stage（p379）

点击主区左侧带 `+` 的 halo（图 9-48）会发生：

| 区域 | 变化 |
|---|---|
| 左侧 | ① 被点击的 halo **被填充并变蓝**，表示它是当前正在编辑的 stage；② 其下方新增一个带 `+` 的 halo，用于**添加并行运行的 step**；③ 其右侧新增一个带 `+` 的 halo，用于**添加下一个 stage** |
| 右侧 | ① 出现输入 stage 名称的区域；② 出现**为该 stage 添加 step** 的按钮 |

示例把 stage 命名为 **"Source"**（图 9-49）。

> [!warning] Additional Commands 的 Delete 会删整个 stage
> 在输入 stage 名的那一行末尾有省略号 `...`，点击会弹出额外命令。此处只有一个选项 **Delete**，而它会删除**整个 stage**（不只是名字），用之前务必确认。

###### Adding a step to a stage（p381）

- **每个 stage 必须至少有一个 step**；若没加 step 就想离开 stage 定义，编辑器会显示错误提示。
- 点 **"+ Add step"** 按钮，右侧选择面板变成可用 step 类型列表（图 9-50）；可滚动查找，也可在搜索框输入。
- 示例为 Source stage 选用 **GitSCM**：搜索框输入 `git` 快速找到 "Git" step（图 9-51）。
- 选中后出现一组待填参数文本框；注意 **Url 字段旁的 `*` 表示必填**。主要要填的是仓库路径（图 9-52）。

> [!warning] 加 step 前先确认选中了正确的 halo
> 在左侧图示里**确认正确的 stage（halo）被选中**，否则 step 会加到错误的 stage 上。

###### Saving and committing pipeline changes（p383）

点击 Save 弹出图 9-53 的对话框：

- 字段自解释；示例填一句简单描述，并选择 **commit 到一个新分支**（因为 pipeline 还在开发中，之后随时可合并回 master）。填完如图 9-54。
- 点 **"Save & run"** 后 Jenkins 会更新代码、commit 并 push 到 GitHub；稍后可在 GitHub 上看到新分支及其中的新 Jenkinsfile（图 9-55）。
- 在 GitHub 上打开该 Jenkinsfile，可以看到**由编辑器操作生成的代码**（图 9-56）。

> [!info] 建议复习原书图表：第 385 页 - 图 9-56
> GitHub 上生成的 Jenkinsfile 内容。核心结论：编辑器产出的就是**普通 Declarative Jenkinsfile**，可以脱离 Blue Ocean 直接审阅与修改——这正是"编辑器只是生成器，权威仍是代码"的体现。

- 代码更新后 Jenkins 立即启动构建：运行中左侧列 halo 随进度更新，最右侧图标可停止（图 9-57）。
- 构建完成后（图 9-58）：左侧 halo **填充、变绿、打勾**表示成功；最右侧图标变成**圆形箭头**，表示可 rerun。

##### 9.2.3 Editing an Existing Pipeline（p387）

- 对 multibranch 项目，切到 **Branches 视图**，在目标分支那一行点击**倒数第二个图标（铅笔）**即可打开编辑器（图 9-59）。
- 要在 Source stage **之后（而非并行）**新增 stage，点击 Source stage 右侧那个带 `+` 的圆；然后在右侧把新 stage 命名为 **"Build"**（图 9-60）。
- Build stage 要调用 Gradle：先在 Jenkins **global configuration** 里配置了一个名为 **`gradle4`** 的 Gradle 版本（图 9-61）。
- pipeline 里用 Declarative 的 **tool step** 指定该版本并确保可用：在 Steps 区找到 "tool" 条目，Name 字段填 `gradle4`（**Type 字段此种情况可留空**，图 9-62）。加好后 stage 定义如图 9-63。
- 真正调用 Gradle 时用 **Shell Script step（`sh`）**，只需让 Gradle 执行 build task。若写成 pipeline 代码，与 tool step 合起来是：

```groovy
tool 'gradle4'
sh 'gradle build'
```

在编辑器里则选择 Shell Script step，并把剩余命令作为参数填入（图 9-64）。选中 Build halo 后，含多个 step 的 Build stage 如图 9-65。

> [!warning] No Starting or Ending Quote
> 在编辑器 step 窗口里输入命令时，**不要加首尾引号**；加了 Jenkins 无法正确解析。

- 保存并提交/推送回 `pipe1` 分支（图 9-66）。

##### 9.2.4 Importing and Editing Existing Pipelines（p391）

- 前面讲过如何让 Blue Ocean 指向已有的 GitHub organization/repository，并可让它**自动发现 organization 中各分支里已有的 Jenkinsfile**。若找到 Jenkinsfile，就直接 **import → 为该分支建 job → 尝试执行**。
- 但**导入到不同环境时不保证 pipeline 所需环境依然存在**（除非导入到相同或复制的系统）。例如把刚创建的 pipeline 导入另一个 Jenkins 实例：分支 Job 被正确建起来了，但原本成功的 Job 现在**失败**（图 9-67）。

###### Simple debugging and editing of an existing pipeline（p392）

排障流程：

1. 在 Activity 视图点击失败那一行，下钻到该次运行 → 从图形上看到**失败的 stage 是 Build**（图 9-68）。
2. 在 pipeline 图形下方查看该 stage 的 step 日志，看到失败原因（图 9-69）：pipeline 试图调用 **`gradle4`**，而该系统上并没有这个全局定义的工具。

> [!tip] Looking at Log（原书汇总的日志查看要点）
> - 即使有多个 step，**失败的那个仍会被标示出来**。
> - 点击 step 的 "header" 行（含 `X` 的那一行）任意位置可**切换展开/折叠**该 step 的日志。
> - 折叠时 header 行第二个符号是 `>`；展开时是 `V`。
> - 点右上（step 日志上方）**斜向上箭头**图标：在新窗口打开所选 step 的日志（类似 console output）。
> - 点**向下箭头 + 下划线**图标：把日志**下载**为单独文件。

3. 去该系统的 **Global Tool Configuration** 核实：可从 Blue Ocean 屏右上角 `X` 退出，再在 dashboard 点 Administration 进入 Manage Jenkins。查看 Gradle installations（图 9-70），发现 Gradle 名字是 **`gradle32`** 而非 `gradle4`。
4. 修法取舍：

| 方案 | 评价 |
|---|---|
| 把全局 Gradle 配置改名以匹配 | 可能**破坏其他依赖该名字的既有 job** |
| 再加一个具有新名字的引用 | 可行，但增加配置冗余 |
| **在 Blue Ocean 里编辑 job 以匹配本系统配置** | 本例采用 |

5. 回到 Branches 视图，`pipe1` 分支上有铅笔图标（图 9-71）→ 进入编辑器。
6. 编辑器不知道你要改哪个 stage/step，默认停在初始的 **"Pipeline Settings"** 点（图 9-72）。
7. 选中 **Build stage halo**，右侧上下文切换为该 stage 及其 steps（图 9-73）。
8. 点击 "Use a tool from a predefined Tool Installation" 那块并按需编辑（图 9-74）。
9. 保存并 commit 回仓库：Save Pipeline 对话框里**可指定不同分支**；本例因为是给另一个系统改的、且可能还有后续问题，新分支名为 **`pipe2`**（图 9-75）。保存后 Blue Ocean commit/push 到 `pipe2` 并构建更新。

###### Debugging editor issues（p396）

更复杂的例子：把两条语句合并成一条。

目标：从

```groovy
stage('Build') {
   steps {
      tool 'gradle32'
      sh 'gradle build'
   }
}
```

简化为

```groovy
stage('Build') {
   steps {
      sh "${tool 'gradle32'}/bin/gradle build"
   }
}
```

操作：在主页面选中 Build stage 的 halo → 右侧显示该 stage 现有 steps（图 9-76）→ 选中 tool step（"Use a tool from a predefined Tool Installation"）并下钻 → 点击右上 `...` 选择 **Delete** 删除该 step（图 9-77）→ 选中剩下的 shell script step 改成合并后的命令（图 9-78）→ 保存并提交到新分支 `pipe3`（图 9-79）。

**结果：这次保存提交后 pipeline 构建失败**（图 9-80）。

排障：唯一改动就是删掉独立 tool step + 建了合并 step，问题必在此处；但在编辑器里看该命令仍然是对的。下钻到该次运行、展开 step 日志，看到这样一条信息（图 9-81），其第 2 行结尾是：

```
.../script.sh: Bad substitution
```

进一步去检查**生成并 commit/push 到 GitHub 的 Jenkinsfile**（图 9-82），注意第 16 行：

```groovy
    sh '${tool \'gradle32\'}/bin/gradle build'
```

> [!warning] Blue Ocean 编辑器的引号 bug（原书明示）
> 这不是我们输入的引号。编辑器把整条命令**用单引号包起来，并把 `gradle32` 周围的引号做了转义**。要让该命令工作需要**双引号**以保证 `tool` 调用返回值被正确插值，但**编辑器引擎无法自动识别这种需求**，一律用单引号包裹并转义内部引号。这属于"编辑器尚未按应有方式工作"的功能缺陷。

- 尝试在编辑器里**显式输入双引号**也**无效**：错误信息相同，生成的 Jenkinsfile 行变成

```groovy
   sh '"${tool \'gradle32\'}/bin/gradle build"'
```

同样不正确。

- 变通方案对比：

| 方案 | 评价 |
|---|---|
| 脱离编辑器，把 Jenkinsfile 拉下来手工修引号再 push 回去 | 可行 |
| 在编辑器里换成**不含引号混用**的写法 | 编辑器内可行 |
| "kludge"：直接写 Gradle 全路径，把全局配置里 `GRADLE_HOME` 的值填进去，如 `/usr/share/gradle/bin/gradle build` | 可用但不优雅 |
| **更干净**：恢复成原来分开的 `tool` + `sh` 两个 step，再保存 | 原书推荐 |

> [!note] Editor Development（原书提醒）
> 该引号问题存在于本书写作时，**你读到时可能已被修复**。但"**检查生成的 Jenkinsfile**"这一排障思路对其他情形依然适用。

###### Adding code not supported in the editor（p401）

即使编辑器持续演进，仍会遇到**某些构造不被支持**的情况——即便它们属于声明式语法。

示例：想用 Declarative 的 **`post` section** 总是打印一条 "build done" 消息（已有环境变量 `COMPLETED_MSG` 存着该字符串）。

- 通过编辑器**加一个 echo step 是可以的**；但截至本书写作时，**没有好的方式通过编辑器添加 `post` section**。
- 此类情况下的做法：**脱离 Jenkins，拉取最新生成的 Jenkinsfile，手工改好再 push 回去**。修改后的部分代码如下：

```groovy
...
    stage('Build') {
      steps {
        sh "${tool 'gradle32'}/bin/gradle build"
      }
    }
  }
  environment {
    COMPLETED_MSG = 'Build done!'
  }
  post {
    always {
      sh 'echo $COMPLETED_MSG'
    }
  }
}
```

- 改好后可在编辑器里再跑 pipeline。由于新增的不是新 stage，**不会有新的 halo**；但 step 日志里能看到这段代码被执行，且可像其他 step 一样查看日志详情（图 9-83）。

> [!info] 建议复习原书图表：第 402 页 - 图 9-83
> 运行外部改过的 Jenkinsfile（含新增 post section）。核心结论：**Blue Ocean 能忠实执行它自己无法编辑的代码**，只是不为其生成图形节点——这从反面说明 Jenkinsfile 才是权威，编辑器只是可选的编写辅助。

##### 9.2.5 Working with Pipelines from Non-GitHub Repositories（p403）

在编辑器里使用非 GitHub 仓库时，**主要差异只是连接方式**：

| 仓库类型 | 连接方式 |
|---|---|
| 本地 Git 仓库 | 提供 **SSH 风格 URL** 连接；Blue Ocean 检测到后会**生成一把公钥**用于访问，你需要**把该公钥注册到 Git 服务器**（有 shell 权限的话，可能只需把它追加到服务器上的 `authorized_keys` 文件），见图 9-84 |
| Bitbucket Cloud | 填 Bitbucket **user ID（邮箱地址）** 与 **password**，然后继续（图 9-85） |
| GitHub Enterprise / Bitbucket Server | 先告诉 Jenkins 你的服务器位于何处 |

> [!warning] 默认 pipeline 名冲突
> 图 9-84 还展示了另一种情况：若 **pipeline 的默认名字在 Jenkins 中已存在**，Jenkins 会要求你为这里创建的 pipeline 副本**另起一个名字**。

- 小结：编辑器包含了为 GitHub 构造与编辑 pipeline 所需的**大部分**部件，但**并非全部**——有些部分仍须手工录入与更新。

##### Summary（p405）

- Blue Ocean 是 Jenkins 的新可视化界面，能以图形方式展示已有 pipeline，并提供与 Jenkins classic 视图中大多数熟悉的页面（dashboard、run detail 等）。
- 它还具备为**尚无 Jenkinsfile** 的仓库创建与编辑 pipeline 的能力。
- **Blue Ocean 与 Declarative Pipeline 配合最好**——事实上它**只能创建和/或编辑这一种** pipeline。它也很适合多分支项目，并与 Git/GitHub/Bitbucket 的各种公有与本地环境良好集成。
- 展示 pipeline 时，Blue Ocean 的亮点是**按所选 stage 将日志按 build step 分段**；并提供本次 pipeline 更新的变更视图、完成/失败的测试、pipeline 产出的制品；还能显示 GitHub 项目的 PR（**前提是 PR 来自 fork**）。
- 对新手而言，Blue Ocean 的图形界面与点选式操作（如定义新 stage、新 step）在熟悉工作流后很简单，是入门的好方式。
- **但对于更复杂的 pipeline（以及 Blue Ocean 尚不支持某些语法的地方），直接在界面之外编辑和开发 Jenkinsfile 可能更好。**
- 下一章看 Jenkins 2 中可能遇到的各类转换场景。

---

### 第 10 章 Conversions（p407）

> [!abstract] 本章主线
> Jenkins 2 提供了多种表达 pipeline 的方式：传统 Freestyle job、写在 Jenkins 应用里的 pipeline 代码、存在 Jenkinsfile 里的 pipeline 代码；且代码可用 **Scripted Pipeline** 或 **Declarative Pipeline** 语法。因此**几乎必然会需要在这些形式之间做转换**。本章聚焦三类转换：
>
> 1. Freestyle job → Jenkins 应用内的 pipeline
> 2. Scripted Pipeline → Jenkinsfile
> 3. Scripted Pipeline → Declarative Pipeline

> [!note] "Freestyle" 的宽泛用法
> 本章用 "Freestyle" 泛指**任何通过 web 表单创建的传统 Jenkins job 或 pipeline**，最常见的是 Freestyle job 类型，但也可能用其他类型；对其他类型，本章的概念与讨论同样适用。

> [!tip] 本章定位与前提
> 本章不追求穷尽每个转换细节，而是给出**指导原则 + 精选示例**，让你足以举一反三。另：本章**假设你已读过其他章节**，熟悉 Snippet Generator 等概念与工具（否则可按目录或索引回查）。

#### 10.1 Common Preparation（p408）

> [!abstract] 转换前的准备清单
> 开始转换前有几件通用事项值得考虑。虽非绝对要求，但能省掉后续返工。**多数条目以问题形式给出**，用来提醒你提前收集既有 pipeline 的信息。

##### 10.1.1 Logic and Accuracy（p408）

- 转换前**务必确认既有 pipeline 能如期运行并成功完成**。
- 这不代表不能在转换时重新设计或重构部分流程，但**拥有一条能跑通的既有 pipeline，你就有了可对照的基准**，用来比对结果与逻辑。

> [!warning] 先绿再迁
> 不要在既有 pipeline 本身就是红的情况下开始转换——否则无法区分失败来自"转换错误"还是"原本就坏"。

##### 10.1.2 Project Type（p408）

Jenkins 2 引入了此前没有的多种项目类型与结构。此时值得考虑转换后的 pipeline job 是否更适合放进：

| 结构 | 适用条件 |
|---|---|
| Jenkins folder 结构 | 需要命名空间/分组与独立权限 |
| Multibranch Pipeline 项目 | 能用上 Jenkinsfile 且有多个分支 |
| GitHub Organization / Bitbucket Team/Project 项目 | 已有相应 organization/team 配置 |

各类新项目类型详见第 8 章。

##### 10.1.3 Systems（p408）

关于节点，需要回答：

- pipeline 当前使用哪些节点？新 pipeline 是否仍能访问它们，还是需要新搭？
- 所用每个系统的 **label** 分别是什么？
- 是否有东西跑在 **master 节点**上？如果是，它适合跑在 master 上的 **lightweight executor** 吗？
- 是否需要在节点配置里**追加 label** 以适配新 pipeline？

##### 10.1.4 Access（p409）

- pipeline 各部分运行需要哪些**资源访问权限或用户权限**？
- 是否需要某些**凭据**，或需要定义并配置新的/额外的凭据？
- 从 Freestyle 迁到 Multibranch Pipeline 或 GitHub Organization/Bitbucket Team 项目时，要确保**能访问外部仓库里的代码**，并搭建好配套部件，例如 GitHub 项目的 **webhook**（见第 8 章）。
- 若打算创建或使用 **共享库**，要决定它们是**全局的还是非全局的**，以及**谁有权更新**（详见第 6 章）。

##### 10.1.5 Global Configuration（p409）

- 好消息：告诉 Jenkins 全局工具在哪里的**基本流程没变**——在 **Global Tool Configuration**（或 System Configuration，取决于工具）里加一条，指定**名字**与**安装位置**。多数情况下这部分**无需显著改动**。
- 但值得复核一遍配置，看看是否有更新（或不同）版本的必要；这同时也能刷新你对"有哪些可用工具、如何访问"的认知。

##### 10.1.6 Plugins（p409）

Jenkins 的大部分功能来自插件，因此需要装对插件。要点：

- 有没有需要做的更新？
- 若从 Freestyle 转到 Pipeline 项目：**Freestyle job 里的操作是否有对应的 pipeline DSL 命令？**
- 插件要与 Jenkins 2 新特性兼容，必须从传统版本升级。主要有**两条准则**：
  1. 必须能**在重启后存活**（即**可序列化**）。
  2. 需要提供能与 pipeline DSL 代码集成的 **step**。

> [!note] 迁移某项技术的第一要务
> 想迁移某项具体技术到 Jenkins pipeline 时，第一件事是**确保已安装与该 pipeline DSL 兼容的插件更新版本**。可查 **Pipeline Steps Reference** 或 **Plugin Compatibility with GitHub** 之类的站点确认兼容性。

##### 10.1.7 Shared Libraries（p410）

- **共享库**是把需要复用、需要封装复杂度、或出于安全原因必须隔离出去的代码**分门别类**的便利手段。
- 考虑既有 pipeline 里是否有这类功能想移进共享库；如果有，**建议尽早动手写共享库**，以确认它真能如你所想地工作、且能被你的代码调用。
- 这些考量同样适用于**外部加载的代码**（external loaded code，同样在第 6 章讨论），如果你选择用它替代共享库。

#### 10.2 Converting a Freestyle Pipeline to a Scripted Pipeline（p410）

> [!abstract] 示例背景
> 作者在其培训课程里用若干 Freestyle job 实现了一条部署流水线：**每个方块由一个 Jenkins job 实现，成功后链式触发下一个 job**（图 10-1、图 10-2，每个 job 有映射到流水线某部分的描述性名称）。

> [!info] 建议复习原书图表：第 410-411 页 - 图 10-1 / 10-2
> 图 10-1 是典型部署流水线的组成部分；图 10-2 是同一条流水线被表达为一串传统 Freestyle job。核心结论：**"一个 Freestyle job ≈ pipeline 的一个 stage"** 是本节的映射基石。
>
> 另注意原书提示：图 10-1 中的 "stage" **并不指 Jenkins pipeline 的 stage**，只是描述流水线中一个区段的说法。

示例流水线用到的技术（Table 10-1）：

| 名称 | 用途 |
|---|---|
| Jenkins | 工作流管理 / 编排 |
| Git | 源码管理 |
| Gradle | 构建自动化 |
| SonarQube | 代码分析与度量 |
| JaCoCo | 代码覆盖率 |
| Artifactory | 二进制制品存储与管理 |
| Docker | 容器与镜像创建 |

该流水线执行的任务：

1. 获取指定源码
2. 编译源码并运行单元测试
3. 运行简化的集成测试（使用测试数据库）
4. 用 SonarQube（度量）与 JaCoCo（覆盖率）做代码分析
5. 组装制品
6. 把制品发布到制品仓库（Artifactory）
7. 取出最新制品
8. 部署到 Docker 容器中做功能测试
9. 部署供公开使用

应用本身是一个简单 web app，底层使用 MySQL 数据库并暴露一个简单 REST API（图 10-3）。底层 Gradle 项目由**四个子项目**组成：API、数据访问、工具代码、web 相关代码。

> [!note] 示例的定位
> 原书明确说这是一个**非常简单、刻意构造**的流水线示例，目的是展示持续交付流水线/工作流的主要部分。

##### 10.2.1 Scripted or Declarative?（p412）

> [!abstract] 转换前的关键选择
> 从传统 Freestyle job 转到 pipeline 时，一上来就要选 **Scripted 还是 Declarative**。主要考量因素是**你的 pipeline 的复杂度**。

- Declarative Pipeline 结构在一定程度上就是为了**让 Freestyle 用户更容易转换到 Pipeline 实现**而设计的；手段之一是提供与 Freestyle job 各区段**结构相似**的区段（图 10-4）。
- 这种对应关系让 Declarative 成为**简单 pipeline 转换的诱人选择**——前提是**所有部分都能用声明式格式表达**。
- 但当前"某些构造与插件在 Declarative Pipeline 中受限"的问题，会让它**在初次转换时颇具挑战**。

> [!warning] 因此本书的路线
> 先演示**传统 pipeline → Scripted Pipeline**，之后再展示 **Scripted → Declarative** 的转换。这与"直接上手 Declarative"的直觉相反，是本书的有意选择。

##### 10.2.2 Source（p414）

转换 Freestyle pipeline 时的起步动作：**找到与你想要创建的 pipeline stage 相对应的配置区段**。例如要创建拉取源码的 Source stage，就先在 Freestyle 项目里找 **SCM 区段**（示例项目里，取源码原本与另一个 job 绑在一起，但让它作为独立 stage 更合适）。

###### Choosing How to Map Traditional Jobs to Pipeline Stages（p414）

- 概览：单个 Freestyle job 往往适合转成 pipeline 的一个 stage。例如旧的 **Build Pipeline plugin** 对一串 Freestyle job 的表示（图 10-5）**非常像** Jenkins 2 pipeline 的 Stage View 表示。
- 通用准则：**若有多个 Freestyle job 串成链，就为每个 job 创建对应的一个 stage**。

> [!warning] 该准则的前提
> 它假设你的每个 Freestyle job **只做一件事**。现实中不一定：有人用单个 job 完成"拉源码 + 构建 + 跑单元测试"，也有人用三个 job 串起来分别做。两种都是合法用例，各有适用场景。

- 两种情形都能在 pipeline 里建模：可以是一个 stage 做完三件事，也可以是三个 stage 各做一件。

> [!tip] 初学者的推荐做法
> 刚学 pipeline 时，推荐**拆出更多独立 stage**，让每种操作/功能彼此隔离，而不是在一个 stage 里混做多类操作。理由：你正从"有引导的 web 表单界面"转向"编程界面"，**把过程切成更小的块能简化这个转变**。
>
> 更细的粒度还有两个好处：① stage 失败时更容易快速定位问题；② 目前 **Jenkins pipeline 里没有特别好的"临时禁用某个 stage"的办法**，只能注释掉，或在 Replay 时移除它（Replay 详见第 2 章）；而啃错误报告/traceback 本身就很痛苦。

> [!warning] 工具“自动多做”会破坏 stage 粒度
> 尤其当工具试图自动替你完成多种功能时，你可能需要**覆盖工具行为或强制它在某个 stage 里少做一点**。
>
> 典型例子：**Gradle 的"约定优于配置"**。对 Java 项目，若源码在标准 Maven 风格目录结构下，Gradle 能自动检测并构建；同理，若 Gradle 在相应目录结构里检测到测试文件，就**假定它们是单元测试，并把构建与执行它们并入同一个 task**。因此 Gradle 的 `build` task 会**自动包含**构建与执行单元测试。
>
> 这类效果通常可在应用侧缓解，例如给 Gradle 传 **`-x` 选项**告诉它**不要**运行某个 task，即便它认为自己可以也应该运行。

###### Mapping Web Fields to Pipeline Steps（p415）

图 10-6 展示 Freestyle 项目里 GitSCM 配置的区段（其他 SCM 的配置类似）。由此可以识别出需要的参数。

转换时一个合理的问题是：**是否已有对应的 DSL step 可以复用？**

> [!note] 表单字段 → step 参数
> 传统 Jenkins 表单里要求填写的取值与选项，**很多已经变成了传给对应 step 的命名参数**。因此往往可以**根据旧表单的字段名/选项名，大致推断出 step 的命名参数叫什么**。

要确认答案，就去 **Snippet Generator**（任一 pipeline job 页面左侧菜单的 **Pipeline Syntax** 链接）里找名字相关的 step。本例中找到名为 **`git`** 的 step，选中后出现的表单字段与我们正在用的很相似（图 10-7）。填入取值后点 **Generate Pipeline Script** 即可得到可用于 pipeline 的 step。

把 Snippet Generator 生成的代码包进 stage 闭包，再包进一个简单的 `node` step，即可在 pipeline job 里试跑（假设我们正把它插进一个新建的 pipeline 项目）：

```groovy
node ('worker_node1'){
   stage('Source'){ 
      git branch: 'lab1', credentialsId: 'jenkins2-ssh', 
      url: '/opt/git/pipeline.git'
   }
}
```

- 若直接在 Jenkins 的 Pipeline 项目里写，保存后让 Jenkins 立即构建即可：**Jenkins 会立即报告语法错误**；没有错误就执行并构建该 stage。
- 是否成功可通过 **Stage View**（图 10-8）判断；需要更多细节则看 Console Log。

> [!tip] Working Directly in Jenkins Versus in a Jenkinsfile
> 本章后面才会详细讲 Jenkinsfile，但即便你已经理解它，**在转换期间通常更简单的是直接把代码插进你在 Jenkins 应用里创建的一个 Pipeline 类型项目**。
>
> | 方式 | 步骤 |
> |---|---|
> | 用 Jenkinsfile | 创建一个能引用/找到 Jenkinsfile 的项目 → 用编辑器改 Jenkinsfile → **commit 并 push** 到源码仓库 → 出错后再改、再 commit/push |
> | 直接在 Jenkins 的 Pipeline 项目里写 | 直接输入代码 → 保存 → 构建（**无需先在源码控制里外部编辑或更新代码**） |
>
> 结论：**转换期间先直接在 Jenkins 里把东西跑通，再转成 Jenkinsfile（本章后面讲）。**

> [!note] 这套方法的适用边界
> "取 Freestyle job 的参数 → 填进 Snippet Generator → 结果放进 stage 闭包 → 试跑"这条路相当直接。对于**提供了简单 DSL step（并有数据供 Snippet Generator 使用）的插件**，往往能让你很接近目标。更复杂的情况可能需要**多个 step**，尤其当需要额外配置、或需要为操作准备一个环境时；后一种情形通常还会用到某种 **"with..." DSL 块**。

> [!info] Generic SCM Step（p419）
> 这里用的 `git` DSL step 只是 pipeline **通用 DSL step 的专用形式**。若改用通用形式，大致如下（注意原书因版面宽度折行，实际应为一条语句）：
>
> ```groovy
> checkout([$class: 'GitSCM', branches: name: '*/lab1',
>      userRemoteConfigs: **url: '/opt/git/pipeline.git'**])
> ```

##### 10.2.3 Compile（p419）

拉下源码后，大多数 pipeline 都会有某种 "build" stage。有些情况下它不止编译，还可能产出交付物和/或执行既定单元测试。

- 图 10-9 是一个 Freestyle job 调用构建工具 Gradle 跑一系列 task 的例子。注意 **Gradle Version 字段选择了由名字 `gradle3` 标识的特定 Gradle 版本**。
- 该名字映射回我们系统上安装的一个特定 Gradle 版本，由 **Global Tool Configuration** 中的 `gradle3` 名字标识。这是传统方式：**先在 Jenkins 装插件，再给全局安装起个名字来引用该安装**（图 10-10）。

> [!warning] Tool Default Versions
> Freestyle 项目里合法地**不按名选择特定版本而只用 "default" 版本**是可以的，只要 Jenkins 检查的路径上存在该应用的一个版本即可。
> 但**依赖外部路径访问工具不是最佳实践**。可能的例外是像 Git 这类"任一时刻通常只有一个版本在使用、且不频繁更新"的工具。即便如此，为**清晰、消除歧义、便于排障**，在 Jenkins 里配置具体版本仍是首选。

示例 Freestyle job 引用的多个 Gradle task：

| task | 作用 |
|---|---|
| `clean` | 清理构建输出 |
| `compileJava` | 编译 Java 源码 |
| `test` | 尝试编译并测试它找到的 Java 测试用例 |
| `artifactoryPublish` | 尝试把指定构建类型（如 Java 的 JAR 或 WAR）发布到 Artifactory 这类"归档仓库" |

- **`-x` 选项**是告诉 Gradle **不要**执行该 task 的开关。此处放在 `artifactoryPublish` 之前，是因为 Gradle 会根据它对"我们构建中集成了 Artifactory"的判断**自动尝试执行**该 task。Artifactory 集成详见第 13 章；为简化，本转换示例不纳入。
- 转成本节 pipeline stage 时，先决定是否在 stage 里做完全相同的操作集。为简化：**Compile pipeline stage 只执行 `clean` 与 `compileJava`**；不做 `test`（留给另一个 stage），也暂不需要 `artifactoryPublish`。

> [!note] Deciding What to Include in a Stage
> 为什么把 `test` 留到另一个 stage？可能有几个理由：
> ① 想把功能**分开**，避免一个 stage 负担过重，并能**轻松识别特定 step 的成功或失败**；
> ② 想在**不同节点或多个节点**上（若并行有意义）处理某个（或一组）操作，或可能在**容器**里而非普通节点上跑；
> ③ 可能希望在执行特定功能前有一次**人工交接或检查**。

于是实际 Gradle 调用变成：

```bash
gradle clean compileJava -x test
```

再次用 `-x` 告诉它不要做 test 处理（留给另一个 stage）。正常情况下，若 Gradle 在预期位置发现测试文件，它会**自动**替我们做这件事（这是 Gradle "约定优于配置" 默认行为的例子）。测试文件是否存在，取决于 `git` step 拉下来的源码集里是否包含它们。

###### 没有 gradle step 时怎么办（p421）

先去 Snippet Generator 查有没有对应 step。**截至写作时没有名为 `gradle` 的 step**，但会看到一个名为 **`build`** 的 step，第一眼很有希望。

> [!warning] 找到看似可用的 step，务必确认它真做你想做的事
> 最简单的确认方式是点击该 step 下方最近的 **help 图标**（内含问号的蓝色按钮），查看说明（图 10-11）。
> 本例中查看后发现：`build` step **不是**调用构建工具的通用 step，而是**用于触发构建整个 Jenkins job** 的 step——不是我们要的。这是"名字像但语义不同"的典型陷阱。

那么没有对应 DSL step 时如何调用 Gradle？

> [!note] 通用规律
> **多数情况下，如果你有一个可执行程序要运行（如这里的 Gradle），而没有同名的 DSL step，这就是一个信号：你需要退回用 shell 调用来运行它。**

DSL 提供两个执行 shell 的 step：

| step | 用途 |
|---|---|
| `sh` | 在 **Unix 类系统**上执行 shell 调用 |
| `bat` | 在 **Windows 系统**上执行 shell 调用 |

（详见 Snippet Generator 与第 11 章。）

在 Snippet Generator 找到 `sh` 并填入我们认为的命令，得到生成的 Groovy 脚本命令：

```groovy
sh 'gradle clean compileJava -x test'
```

这在 Gradle 位于 Jenkins 总能找到的路径上时可用。但原 Freestyle 项目引用的是**一个特定的 Gradle 安装**（Jenkins 系统里全局定义的那个），转换时也要引用同一个安装版本。

###### 用 tool step 引用全局工具（p422）

Jenkins DSL 包含一个专为此目的设计的 step：**`tool`**。其帮助文本：

> Binds a tool installation to a variable (the tool home directory is returned). Only tools already configured in Configure System are available here. If the original tool installer has the auto-provision feature, then the tool will be installed as required.

- 给定 Global Tool Configuration 里的工具名，`tool` step 会返回对应的 **`<tool>_NAME`** 值。回顾图 10-10 的 Gradle 全局设置：

```groovy
tool 'gradle3'
```

应返回：

```
/usr/share/gradle
```

- Scripted Pipeline 里的一种做法：定义变量捕获该值，再并入 shell step：

```groovy
def gradleHome = tool 'gradle3' 
sh "${gradleHome}/bin/gradle clean compileJava -x test"
```

> [!note] Interpreting Values and Quotes
> `${<name>}` 是告诉 Groovy 用它处赋给 `<name>` 的值替换该片段。**使用这种插值时必须改用双引号**，因为双引号才允许此类插值。

- **优点**：`def gradleHome` 可放在 Scripted Pipeline 的全局位置（`node` 定义内、任何 stage 之外），随处引用。
- **缺点**：**在 Declarative Pipeline 里不工作**。
- 也可以把两行合并成单次调用（外面套 stage 闭包）：

```groovy
stage('Compile') {
        sh "'${tool 'gradle3'}/bin/gradle' clean compileJava -x test"
}
```

`sh` step 在此处的机制回顾：

1. `sh` 是内置 DSL step，在 Unix shell 中执行内容。
2. **双引号是必需的**，以便 `${tool 'gradle3'}` 被插值（解析成值）。
3. `'${tool 'gradle3'}/bin/gradle'` 这一段依次做了：
   - 以 `'gradle3'` 为参数调用 `tool` DSL step → 在 Global Tool Configuration 中查找 `gradle3` → 把字符串中该部分映射为 `gradle3` 对应的 **`GRADLE_HOME`** 值；
   - 把返回值替换进字符串 → 得到具体的 Gradle 可执行路径 **`/usr/share/gradle/bin/gradle`**；
   - 用解析后的路径执行指定的 Gradle task，即在 shell 中运行 `/usr/share/gradle/bin/gradle clean compileJava -x test`。

##### 10.2.4 Unit Tests（p424）

- 历史上，在 Jenkins 里管理多个项目时**并行运行**是个挑战；Join、Build Flow 等插件有一些支持机制，但不一定直观。pipeline 环境的好处之一是可以用 **`parallel` DSL step** 轻松脚本化并行处理。
- 通常适合并行的场景：处理**大批量单元测试**，尤其是能拆成多个独立集合时。
- "Dealing with Concurrency" p85 有更详细的并行设置讨论，此处只讲要点。

> [!note] Traditional Versus Alternative Parallel Syntax
> 传统方式：用 **`parallel` step + map 参数**。随 **Declarative Pipeline 1.2** 发布，新增了一种替代语法：允许定义 **stage**（而非 map 元素）来处理每条并行路径。
> 本节示例使用**传统 map 方式**，因为它在 **Scripted 与 Declarative 里都能用**。若用 Declarative 且想用新语法，见第 3 章与第 7 章。

- `parallel` 的关键是它**接受一个 map**：map 的 **key 只是标识不同分支的标签**，**value 是实际要执行的代码块**。为分摊负载，可在每个代码块外面套 `node` 块，确保每个分支跑在不同节点上。
- 示例：Gradle 示例项目子项目 **`api`** 的一组测试，Java 程序命名为 `Test1.java`、`Test2.java` … 直到 `Test29.java`。有两个已定义节点 `node1`、`node2`：所有 `Test1*` 跑在 node1，所有 `Test2*` 跑在 node2。用 Gradle 的 **`-D test.single=<pattern>`** 系统参数传入要跑的测试集。
- 把 parallel 包进 stage（**当前若使用 parallel，它应是该 stage 内唯一的 step**）：

```groovy
stage('Unit Test') {
        parallel (
           tester1: { node ('worker_node1'){
             sh "'${tool 'gradle3'}/bin/gradle' -D test.single=Test1* 
                :api:test"
           }},
           tester2: { node ('worker_node2'){
             sh "'${tool 'gradle3'}/bin/gradle' -D test.single=Test2* 
                :api:test"
           }},
        )
}
```

> [!warning] 原书代码行的版面折行
> 上面 `sh` 那两行在原书中因纸面宽度被折到下一行（`:api:test` 被折到第二行）。按 Preface 的提示，实际复现时应视其为**同一条命令**。

- 代码解读：直接调用 `parallel` DSL step 并传入 map；map 由 `tester1`、`tester2` 两个分支组成（key = 分支标识，value = 代码块）；每个代码块又由 node 指定 + 调用 shell 执行具体 Gradle 命令组成；Gradle 命令指定一个测试子集，并调用 **`api` 子项目的 `test` task**。
- 另一种写法：先声明一个 map，再跑一段代码填充 map 元素，最后调用 `parallel` 并**只传 map 名**（第 3 章有示例）。

###### Distributing content across nodes（p425）

- 并行时用不同节点（或节点类别）分摊负载，但带来一个容易忽略的要求：**如何让同样的内容出现在多个节点上**。
- 一个解法是在每个节点上重复 Source step 拉代码，但这**冗余且在周期和资源上昂贵**。
- DSL 提供了简单方案：**`stash` 与 `unstash`**（第 3 章讲过，此处为便于参考简要复述）。顾名思义：从一个节点创建内容 "stash"，再在其他节点上 "unstash"。

`stash` 的基本形式接受一组逗号分隔的 includes（或 excludes）与一个 name：

```
stash name: "<name>" [includes: "<pattern>" excludes: "<pattern>"]
```

- 思路：通过名字和/或模式指定要包含或排除的文件集；stash 本身也有名字供引用。简化做法是在 Source stage 里取完源码**立刻**加 stash：

```groovy
stage('Source'){
      git branch: 'lab1', credentialsId: 'jenkins2-ssh', 
         url: '/opt/git/pipeline.git'
      stash includes: 'api/**, dataaccess/**, util/**, build.gradle, 
         settings.gradle', name: 'testreqs'
 }
```

- 之后在 pipeline 中任何需要该文件集的地方（不同 stage、node 或 parallel 分支均可），传 stash 名给 `unstash`：

```
unstash "<name>"
```

> [!warning] Appropriate Use of stash
> 这里的 stash **不同于 Git 的 stash**（Git 的 stash 用于暂存工作目录与暂存区中**尚未提交**的内容）。
> 可 stash 的内容范围很广，但**对于长期存储与检索大量内容，存入 Artifactory 这类制品仓库（第 13 章）是更好的选择**。

###### Cleaning out workspaces（p426）

- 使用 stash 且跨多节点运行时，**每次先清理 workspace 是好习惯**：**Jenkins 不保证 workspace 是干净的，也不保证它们会随时间持久存在**。
- 装了 **Workspace Cleanup plugin** 就可用 **`cleanWs`** step 完成。

> [!note] Alternative Ways to Clean the Workspace
> - **`cleanWs()` 是推荐的**清理 workspace 方式。
> - **`deleteDir()`** 在某些情况下也可选，但**用途更受限**：**只对当前节点有效，且必须指向该目录**（两者详见第 11 章）。
> - 早期 Jenkins 2 没有 `cleanWs` DSL step，调用插件函数必须**通过通用 `step` DSL step 间接指向类**：
>
> ```groovy
> step([$class: 'WsCleanup'])
> ```
>
> 在更老的 pipeline 里会见到这种写法，**截至写作时仍是有效语法**，但**更推荐直接的 `cleanWs()` 调用**。

加入 workspace 清理与 unstash 后，并行单元测试 stage：

```groovy
stage('Unit Test') {
        parallel (
           tester1: { node ('worker_node1'){
               cleanWs()
               unstash 'testreqs'
               sh "'${tool 'gradle3'}/bin/gradle' -D test.single=Test1*
                 :api:test"
            }},
            tester2: { node ('worker_node2'){
                cleanWs()
                unstash 'testreqs'
                sh "'${tool 'gradle3'}/bin/gradle' -D test.single=Test2*
                  :api:test"
            }},
        )
    }
```

- 执行这部分 pipeline 时，在 Console Log 里能看到 **tester1 与 tester2 分支的命令交织出现**（第 3 章也有示例）。

> [!tip] Parallel Test Executor Plugin（p428）
> 在你有了一次良好的单元测试运行之后，该插件提供的工具会尝试**评估各测试的运行耗时**，然后创建 **include / exclude 文件**把测试拆成合适的组，分布到各节点以获得**最佳并行度与负载均衡**。
>
> **但截至写作时该插件有两个问题，使其在多数情况下难以使用：**
> 1. 它**依赖于"它被使用之前的那次运行"是一次跑完所有单元测试用例的良好运行**。
> 2. 它要求构建工具**能接受 include 或 exclude 文件**来运行（**目前 Maven 支持**）。

##### 10.2.5 Integration Testing（p428）

集成测试形式多样。示例 Freestyle pipeline 里有一个 job 利用 **Gradle SourceSets** 定义了一个 `integrationTest` task，类似于 Java plugin 提供的 Gradle 默认 `test` task（上一节用 `test` task 做单元测试）。

这里还用到一项**更通用**的技术：为 web app **使用一个测试数据库**来跑。具体地，用**一条命令**创建测试数据库，从外部 SQL 文件把输入重定向进 MySQL。Freestyle job 里是一个 shell step：

```bash
mysql -u<username> -p<password> registry_test < registry_test.sql
```

有意思的是**如何把用户名与密码提供给该命令**。传统上有几种选择：

| 方式 | 评价 |
|---|---|
| 硬编码用户名与密码 | **完全不安全，坏实践** |
| 手工设为环境变量 | 略好一些，但仍**暴露过多信息** |
| 通过参数提供 | **每次都依赖输入**，在自动化环境中不理想 |
| 从外部文件读取 | 提供了一定隔离，但**需在 Jenkins 之外维护数据** |
| 借助插件注入，如 **Credentials Binding plugin** | **最直接、最安全**的方式 |

- **Credentials Binding plugin** 允许把已在 Jenkins 中设置的凭据（如用户名与密码）**绑定到变量**，再把变量传给构建步骤（示例用例见图 10-12）。
- Jenkins pipeline DSL 也有对应 step：**`withCredentials`**。与 Freestyle 版本一样，它接受**要使用的凭据绑定类型**，然后让你指定**接收凭据实际值的变量**；这些变量可在块内替代凭据使用，**从而避免凭据值被暴露**（创建与使用凭据的更多细节与示例见第 5 章）。
- 本例假设已配置名为 **`mysql_credentials`** 的凭据，包含访问系统 MySQL 数据库的**分离的用户名与密码**。翻译 Freestyle 示例后：

```groovy
withCredentials([usernamePassword(credentialsId: 'mysql_credentials',
  passwordVariable: 'MY_SQL_USER', usernameVariable: 'MY_SQL_PASS')])
{
   sh "mysql -u$MY_SQL_USER -p$MY_SQL_PASS registry_test < registry_test.sql"
}
```

通用形式：

```groovy
withCredentials(...) {
    sh "..."
}
```

> [!warning] 原文疑似矛盾（变量命名与使用相反）
> 示例中 `passwordVariable` 被命名为 `MY_SQL_USER`，而 `usernameVariable` 被命名为 `MY_SQL_PASS`；但下面的 `sh` 却用 `-u$MY_SQL_USER`（用户名位）和 `-p$MY_SQL_PASS`（密码位）。**按变量语义这正好相反**——若照抄，会把密码当用户名、把用户名当密码传给 `mysql`。笔记按原文保留，但**实际使用时必须核对变量名与其承载的值是否匹配**。

> [!note] About with* Steps
> 以 **`with`** 开头的 step 通常用于**引用某个全局实体，并把与之关联的环境应用到一段被包裹的操作上**。这些全局实体可以是**凭据**（`withCredentials`）、**服务器**（第 12 章的 `withSonarQubeEnv` 块）、**通用环境变量**（`withEnv`），乃至更重量级的支撑件如 **Docker 容器**（`withDockerContainer`）。详见第 11 章。

###### Gradle SourceSets（p430）

- 集成测试 stage 的其余部分依赖 Gradle 构建工具支持的 **SourceSets** 机制。**SourceSet** 就是定义一组源文件及其自有环境与结构的方式。
- 处理 Java 文件（及相应的 Gradle Java plugin）时，Gradle **按约定**配有两个默认 SourceSet：**`main`**（主项目源码）与 **`test`**（任何用 Java 编写的关联测试用例）。前面并行单元测试处理用的就是 `test` SourceSet 的基本功能。
- Gradle 允许为 SourceSet 定义 **classpath、输出路径、目录结构**等，以便正确编译与访问。还可以**基于已有 SourceSet 创建新 SourceSet 并修改其特征**——一种 SourceSet 的"**继承**"。
- 本例中：基于默认 `test` SourceSet 创建了 **`integrationTest`** SourceSet，又基于 `integrationTest` 创建了 **`functionalTest`** SourceSet。（原书不给更多细节，因为这不是 Gradle 教材。）
- 结论：一旦通过 `withCredentials` 把 registry 数据库准备就绪，就能调用 Gradle 运行新的 `integrationTest` task：

```groovy
 sh "'${tool 'gradle3'}/bin/gradle' integrationTest"
```

此处再次注意：**用 `tool` step 取得 `GRADLE_HOME` 路径**，以及**双引号与单引号混用**的必要性。

- 到此，转换后 pipeline 的**核心初始 stage 完成**：能拉源码、构建它，并在多个层面测试它。剩余主要部分需要与各自外部应用做更细致的集成；为控制本章的范围与篇幅，细节留给各自章节，下一节只讲高层思路。

##### 10.2.6 Migrating the Next Parts of the Pipeline（p431）

- 至此已覆盖两个关键技术领域：**源码管理（Git）** 与 **构建与测试（Gradle）**。这些 stage 构成了**最小 pipeline**，足以确认代码语法正确且功能在隔离测试中可用。
- 此后要逐级建立对代码的信心：引入**源码分析**（用 SonarQube 采集度量）、部署到更完整的测试环境（如 **Docker 容器**）；同时确保能存储与取回 pipeline 产出的**带版本制品**（本例用 Artifactory）。
- 这些技术及其与 Jenkins（和 pipeline-as-code）的集成值得单独成章：**SonarQube 见第 12 章，Artifactory 见第 13 章**。此处只作高层触及。

###### Source code analysis（p431）

- 测试只能保证我们写的代码**做了我们想做的事**，却**不能对源码本身的质量给出反馈**。源码分析可以为流经 pipeline 的任何代码提供这种反馈。
- 源码分析泛指一组质量度量：使用最佳实践、产出对已知失败条件免疫的代码、评估技术债、通过测试确定代码覆盖率等。
- 度量集合宽泛多样。**度量得分通过衡量代码对一组规则的符合程度获得**；**每个度量区域都可以定义阈值**；**一组阈值可被当作 "quality gate"**——对 pipeline 中被分析代码的**通过/失败判据**。
- **SonarQube** 是提供此类分析的应用之一。与 Jenkins 集成需要三件事：① 搭好 **SonarQube server**；② Jenkins 装 **SonarQube plugin**；③ 安装并配置一个独立程序 **"scanner"/"runner"**。
- 可以在 SonarQube 里定义 **webhook**，在分析完成后通知 Jenkins；**同一通知会让 Jenkins 知道代码通过还是未通过 quality gate**。
- 第 12 章详述 SonarQube 集成，还会看代码覆盖率工具 **Jacoco**（Java Code Coverage），它集成 Jenkins 提供"我们的测试对源码覆盖得有多好"的数据。

###### Incorporating an artifact repository（p432）

- 制品仓库用于存储、管理和**跟踪二进制制品**，正如源码管理仓库之于源码。它让用户与自动化流程（Jenkins job 或 pipeline stage）确保自己在用**期望版本的制品**。

| 仓库类型 | 用途 |
|---|---|
| **resolution / resolver repositories** | 存放依赖的仓库 |
| **distribution repositories** | 存放生成内容供后续使用或分发的仓库 |

- 制品可以是某些操作所需的**外部依赖**，也可以是当前流程生成的、供后续使用或分发的产物。这些仓库可以是 **Maven、Ivy、Gradle** 等多种标准格式——**重要的层面是版本化**。

###### Setting version information with parameters（p432）

- 原 Freestyle pipeline 用**参数**作为覆盖默认版本信息的方式（图 10-13），然后用这些值（或默认值）来设置放入制品仓库的 **WAR 文件版本**。
- 做法是操纵 Gradle 的 **`gradle.properties`** 文件里的属性。理想情况下应通过 web 表单的清晰集成把这些值作为属性传给 Gradle，但 **Gradle 与 Freestyle 项目的集成没有好办法做到**，于是退回到调用一组使用 Unix **`sed`** 的 shell 命令做文本替换（图 10-14）。
- 在 Scripted Pipeline 里也可以用 `sh` 跑一串直接的 shell 命令。但本转换选择**把这些命令放进一个单独脚本，存放在另一个源码仓库**（图 10-15）——此处主要是**示范性**的，展示命令如何**从远端站点存储与加载**。
- 这样做的收益：① **抽象出操作**，便于日后改实现；② **避免把 step 硬编码进 pipeline**；③ 允许更开放的代码共享。
- 在新 pipeline 里可用 **Pipeline Remote Loader plugin** 从远端位置加载脚本。装了该插件后，DSL 提供 **`fileLoader.fromGit(...)`** 方法加载 Git 仓库中存储的内容（其他 SCM 也有对应方法）。作为 Assemble stage 的开头：

```groovy
   stage('Assemble') { // assemble WAR file
      def workspace = env.WORKSPACE
      def setPropertiesProc = fileLoader.fromGit('jenkins/pipeline/
      updateGradleProperties','https://github.com/brentlaster/utilities.git',
      'master', null, '')
      setPropertiesProc.updateGradleProperties(
         "${workspace}/gradle.properties",
         "${params.MAJOR_VERSION}",
         "${params.MINOR_VERSION}",
         "${params.PATCH_VERSION}",
         "${params.BUILD_STAGE}")
```

> [!warning] 原书折行 + 插件已不推荐
> ① `fileLoader.fromGit` 的第一个参数 `jenkins/pipeline/updateGradleProperties` 在原书中被版面折断了，实际是一个完整路径字符串。
> ② **The Pipeline Remote Loader Plugin** 此处仅用于示范一种技术；它是在**共享库功能完全实现之前**创建的，**某个时点可能会被弃用**。**共享库提供了分离代码的替代方式**（见第 6 章）。

- 处理制品的版本化是与制品仓库集成的重要部分，此外还有与你选择的应用的**整体集成**。第 13 章讨论与 **Artifactory Community Edition**（最常见的制品管理工具之一的免费版本）的集成：如何在 Jenkins 里全局配置、如何集成进 Freestyle job 的传统 web 表单（含定义 **resolution / deployment 仓库**的字段，以及关于向仓库发布什么的可选项）。
- 转换到 pipeline 环境：定义指向所需 server 与仓库的**变量**；另外，根据集成类型不同，还有**代表"Artifactory + 构建项目"组合功能的特定对象**，这些组合对象让我们能在构建应用里**直接调用** Artifactory 功能。详见第 13 章；第 14 章讲容器。

###### Using containers in a pipeline（p435）

- 容器在 pipeline 中越来越普遍。这里的"容器"指 **Linux Containers (LXC) 的高层编排应用**：让我们在单个 Linux 容器内定义并运行多个隔离的 Linux 系统，**达成 VM 的许多目标而没有其开销**。其中最流行的是 **Docker**。
- 历史上，Freestyle 项目里集成 Docker 主要围绕：通过 **Docker Cloud plugin** 把它当 agent 用，或**直接通过 shell 命令调用**。
- 在 Jenkins 2 pipeline 里现在有**四种** Docker 集成方式：

| # | 方式 |
|---|---|
| 1 | 配置为 "cloud"，即运行由 **Docker plugin** 提供的**独立 Jenkins agent** |
| 2 | 通过 **Declarative Pipeline 提供的构造**作为 **agent** 运行 |
| 3 | 在 pipeline 内部使用 **docker 全局变量**（由 **Docker Pipeline plugin** 提供） |
| 4 | 通过 **shell 调用**直接调用 Docker |

- Docker (cloud) plugin 对 pipeline 作者仍可用；此外在 pipeline 里还能**从镜像创建新容器并在其中轻松执行命令**。
- 被迁移的传统 pipeline 用 Docker 作为**隔离、可重复的环境**来部署制品做功能测试；迁移到 Scripted Pipeline 后走得更远：第 14 章展示如何**创建一个带有与 Jenkins 全局配置不同版本工具的镜像**，并把 pipeline 命令传给该容器，在其提供的隔离环境中执行。
- 最简单做法是用 **`withDockerContainer`** 这个 with 块；Jenkins 2 的 Docker 集成还提供内置 **Docker 全局变量**，其 **`inside`** 方法也可使用。
- 两者的好处：它们**自动处理大量 Docker 使用中的搭建与拆除**——例如**自动拉取镜像**（若本地没有）、**启动容器**、并**把 Jenkins workspace 挂载为容器中的卷**（假设有文件系统访问）。
- 另一个关键点（在 Declarative Pipeline 里）：DSL 提供多种方式**轻松定义基于 Docker 容器的 agent**——可基于**某个 Docker 镜像**，也可基于 **Dockerfile**。这些机制大大简化了在 pipeline 中更广泛地集成容器化。详见第 14 章。

> [!note] Integration with Output
> 对于传统上会在 Jenkins job 构建历史里加 "**badges**"（到应用的快捷方式）的工具（如 **Artifactory**、**SonarQube**），**转换成 Pipeline 后这些 badge 仍会被加上**。不过，**console log 里来自该应用的输出可能看起来不同**，取决于 pipeline 里使用的代码。

- 到此完成"传统 pipeline job → Scripted Pipeline"的转换。接下来看 Scripted Pipeline → Jenkinsfile。

#### 10.3 Converting from a Jenkins Pipeline Project to a Jenkinsfile（p437）

> [!abstract] 什么是 Jenkinsfile
> Jenkinsfile 就是一份**存放在源码控制中、与 Jenkins 分离**的 pipeline（带少量修改），通常与项目源码在同一仓库。Jenkins 应用里的项目可以指向该源码仓库，**检测到 Jenkinsfile 的存在**，并基于文件中定义的 pipeline 执行构建。

存放在外部文件里的优点：

| # | 优点 |
|---|---|
| 1 | pipeline 规格**存进源码控制**（与项目源码一样），改动可追踪、pipeline 代码可被**评审** |
| 2 | 从含 Jenkinsfile 的分支新建的分支**自动拥有自己的 Jenkinsfile**（继承自父分支） |
| 3 | Jenkins 能**检测到 Jenkinsfile 的存在，甚至基于它自动创建新 job** |

- 历史上，用 Jenkinsfile 而非直接在 Jenkins 里创建 pipeline 的**主要缺点是反馈延迟**：你必须先暂存、提交、推送 Jenkinsfile 到源码控制，再在 Jenkins 里跑一个指向它的 job，才知道它语法是否正确、能否工作。
- **对脚本式语法的 Jenkinsfile 这仍然成立**。但现在有了 **Pipeline Linter** 工具，可通过**命令行调用**校验**声明式语法**的 Jenkinsfile，从而**在放进源码控制之前**发现语法问题。

> [!abstract] Using the Pipeline Linter Tool for Declarative Jenkinsfiles（p437）
> 允许在 push 进源码控制**之前**校验声明式语法的 Jenkinsfile；否则代码只能由 Jenkins 指向源码控制并运行来校验。linter 的价值：**允许在 Jenkins 界面之外、源码控制之外校验语法，节省时间**。
>
> 该工具通常作为 **Jenkins 内建命令**运行，因此可经 **SSH**、**CLI 接口（已弃用）** 或 **Jenkins REST API（HTTP POST）** 调用；也可以作为一个 **pipeline step** 运行。
>
> **Prerequisites**：用命令行接口需要 Jenkins 已配置为可处理 SSH 或 CLI 调用（第 15 章）；用 REST API 时若启用了 **CSRF 保护**（第 5 章），需先从 Jenkins 获取一个 **"crumb"**（第 15 章讲获取方法）。

四种调用方式：

| 方式 | 命令 |
|---|---|
| 经 SSH | `ssh [-l <username>] -p <jenkins ssh port> <hostname or localhost> declarative-linter < Jenkinsfile` |
| 经 CLI（**已弃用**） | `java -jar [<path to jar>/]jenkins-cli.jar -s <hostname such as http://localhost:8080> -auth <username>:<password or token> declarative-linter < Jenkinsfile` |
| 经 REST API | `curl --user <username>:<password> -X POST -H <Jenkins crumb value> -F "jenkinsfile=<Jenkinsfile" <jenkins url>/pipeline-model-converter/validate` |
| 作为 pipeline step | `validateDeclarativePipeline("<path to file>")` |

- 注意：命令**不接受参数**，而是把 Jenkinsfile **重定向**进命令（`< Jenkinsfile`）。
- REST API 那条里的 `"jenkinsfile=<Jenkinsfile"` 参数中**有一个真实的 `<`（小于号）**。
- CLI 方式需要启用**已弃用的 CLI Remoting mode** 并能访问 `jenkins-cli.jar`（第 15 章解释为何该协议被弃用）；`-auth` 选项见第 15 章，也可用 username/password 选项。
- 校验成功的输出：

```
Jenkinsfile successfully validated.
```

- 有语法问题的输出示例：

```
Errors encountered validating Jenkinsfile:
WorkflowScript: 2: Undefined section "agnt" @ line 2, column 3.
     agnt {
     ^
WorkflowScript: 20: Undefined section "environ" @ line 20, 
column 3.
     environ {
     ^
WorkflowScript: 1: Missing required section "agent" @ line 1, 
column 1.
   pipeline {
   ^
```

- 作为 pipeline step 运行的示例 job：

```groovy
node {
    def valid = validateDeclarativePipeline("<path to file>")
    echo "result = ${valid}"
}
```

优点是**不需要特殊设置**（除非你认为写个小程序算特殊设置）。

> [!tip] Developing Jenkinsfiles（p439）
> 一个常用且有效的方式：**先在 Jenkins 应用里以 Pipeline 项目的形式开发 pipeline 代码**，享受**快速周转与反馈**；等 pipeline 跑得让你满意后，再按本节流程转成 Jenkinsfile。

##### 10.3.1 Approach（p440）

标准转换步骤：

1. 由于 Jenkinsfile 与源码同处源码仓库，先确保你有一份 **clone / checkout / pull** 出来的项目源码副本；然后在合适的分支创建一个名为 **`Jenkinsfile`** 的新文件。
2. 把 Jenkins 项目里**跑通的 pipeline 代码复制粘贴**进 Jenkinsfile（若还没在 Jenkins 建 Pipeline 项目，就直接写新代码）。
3. 最佳实践：在脚本顶部加一个标识，把它标为 **Groovy 脚本**——通常是文件第一行加 **`#!groovy`**。
4. **把所有"从 Jenkinsfile 所在同一源码仓库拉取源码"的行改成 `checkout scm`**。这是一种简化：Jenkins 既然被指向该位置去找 Jenkinsfile，就已经知道仓库位置了；而且若你新建了一个继承同一份 Jenkinsfile 的分支，`checkout scm` **会基于该版本的 Jenkinsfile 所在位置从正确的分支取代码**，从而免去修改源码控制命令。
5. 图 10-16 是在 Jenkins 应用里创建的示例 pipeline 的一部分；图 10-17 是转成 Jenkinsfile 后的同一份代码。

> [!warning] Replay and checkout scm Step Versus Specific SCM Step（p441）
> Jenkins 有 **replay** 功能（第 2 章讲过）：可编辑并重跑任何已完成运行（成功或失败）的一个改动版本。入口是某次运行的页面左侧 **Replay** 菜单项。主要用途是**验证潜在修复或做原型**——让你检查代码改动会如何影响 job 的运行。改动会触发**另一次运行**，但**不会把改动持久化到当前代码中**（即便被重放的是当前那次运行）。
>
> **但重放使用"具体 SCM step"（如 `git`）的代码时有潜在问题：无论原始运行拉下来的是哪个版本的代码，只要该 step 所用分支在原始运行之后被更新过，replay 就会拉最新代码。**
>
> | 场景 | 代码 | 结果 |
> |---|---|---|
> | 具体 step | `git branch: 'decl', url: 'git@diyvb2:/opt/git/gradle-demo'` | **replay 拉到最新 revision** |
> | 通用 step | `checkout scm` | **replay 拉回该运行原本关联的 revision** |
>
> 原书给出的完整证据链（同一 revision 序列：初始 `3235c1f8…` → 新提交 `6c75694b…`）：
>
> - 用 `git` step 时：Build #1 得到 `Revision: 3235c1f8…`；新增提交后 Build #2 得到 `Revision: 6c75694b…`；**但此时 replay run #1（Build #5，日志显示 `Replayed #1 (diff)`）得到的是 `Revision: 6c75694b…`——最新的那个，而不是 run #1 原本拉的那个**。
> - 用 `checkout scm` 时：最新一次构建 Build #2 得到 `Revision: 6c75694b…`；而 **replay #1（Build #3，日志显示 `Replayed #1 (diff)`）得到 `Revision: 3235c1f8…`**——**拉回了与该运行原本关联的 revision**。
>
> 结论：若你用的是**具体 SCM step**，且代码库在你重放的那次运行之后发生过变化，这一点务必留意。

###### Migrating parameter usage to Jenkinsfiles（p443）

- 截至写作时：若在 Jenkins 应用里直接创建 pipeline（Pipeline 项目），可以用传统方式在 Pipeline job 界面定义参数（**"This project is parameterized"** 选项），然后在 pipeline 代码里引用。例如在 Jenkins pipeline job 界面定义一组版本信息参数（图 10-18）。
- 在 pipeline 脚本里可以这样引用（示例中被传给一个更新属性文件的函数）：

```groovy
        setPropertiesProc.updateGradleProperties(
                      "${workspace}/gradle.properties",
                      "${params.MAJOR_VERSION}",
                      "${params.MINOR_VERSION}",
                      "${params.PATCH_VERSION}",
                      "${params.BUILD_STAGE}")
```

- 注意：**这些参数不必在 pipeline 代码里定义**，因为它们定义在 Jenkins 的 job 里。**但迁到 Jenkinsfile 后就不再可用，因此必须在 pipeline 代码里自行定义。**
- 拿到语法的最简单办法：用 **Snippet Generator** —— 选择 **`input`** step，然后在 **Parameters** 区填入与在 Jenkins job 里定义参数时相同类型的信息（图 10-19）。
- 之后就得到可复制进 Jenkinsfile 的 Groovy 语法/代码：

```groovy
    def userInput
    stage('Parameters') {
       userInput = input message:
    'Enter version changes (if any):',
         parameters: [
            string(defaultValue: '1', description: '', 
              name: 'MAJOR_VERSION'),
            string(defaultValue: '1', description: '', 
              name: 'MINOR_VERSION'),
            string(defaultValue: env.BUILD_NUMBER, description: '', 
              name: 'PATCH_VERSION'),
            string(defaultValue: 'SNAPSHOT', description: '', 
              name: 'BUILD_STAGE')]
               major_version = userInput.MAJOR_VERSION
               minor_version = userInput.MINOR_VERSION
               patch_version = userInput.PATCH_VERSION
               build_stage = userInput.BUILD_STAGE
    }
```

- 图 10-20 是加了这段参数定义代码后的 Jenkinsfile。注意两个设计：① 在 **pipeline stages 之外定义了一个"全局"变量**，以便在多个 stage 里引用这些输入值；② **定义了一个单独的 stage 来收集输入**（非必需，但形成了漂亮的逻辑分隔）。
- 之后只需把 Jenkinsfile 里引用这些参数值的代码改成用 **`userInput` 对象**而非 `params`：

```groovy
   setPropertiesProc.updateGradleProperties(
                      "${workspace}/gradle.properties",
                      "${userInput.MAJOR_VERSION}",
                      "${userInput.MINOR_VERSION}",
                      "${userInput.PATCH_VERSION}",
                      "${userInput.BUILD_STAGE}")
```

- 关于 input 与 parameters 的更多信息见第 3 章。

##### 10.3.2 Final Steps（p446）

- 转换（或创建）完 Jenkinsfile 后，需要把它更新进源码控制。**这里没什么特别的**——用你平时对任何 pipeline 源码所用的源码控制操作即可。

> [!tip] Validation of Declarative Jenkinsfiles
> push 到源码控制之前，一个有用的步骤是：把声明式语法的 Jenkinsfile 用 **`declarative-linter`** 命令跑一遍（见 p409 的 "Using the Pipeline Linter Tool for Declarative Jenkinsfiles"）。

- 剩下要做的：在 Jenkins 应用里建一个能使用 Jenkinsfile 的项目，并把项目指向该文件位置，以便找到并执行 pipeline 代码。用 **Multibranch Pipeline** 等新项目类型完成此事的细节见第 8 章。
- 但也有办法用 **Jenkins 里既有的项目**来做——值得一提，因为这是完成转换的另一种途径，或者你只是想专门测试一个 Jenkinsfile 而不想创建 Multibranch Pipeline 项目。

###### Including a Jenkinsfile back into a native Jenkins project（p447）

- 另一种从 Jenkins 应用引用 Jenkinsfile 的方式：让**单个 pipeline 项目**指向你的 Jenkinsfile。这消除了 Multibranch Pipeline 项目的部分开销，并**允许一些配置在 Jenkins 里发生**——例如配置通用 job 项（如**保留策略**），或在 job 本身里加参数。

操作步骤：

1. 需要一个类型为 **Pipeline** 的 job；在其配置页滚到或选中 **Pipeline** 区段。
2. 该区段有个 **Definition** 字段，默认为 "Pipeline script"。字段末尾有个箭头可展开列表，点它并选择 **"Pipeline script from SCM"**（图 10-21）。
3. 随后出现新字段 **SCM**，从列表选择你的 SCM。
4. 选定后页面会追加更多字段用于指定 SCM 仓库位置。例如选 **Git** 就要填 **Repository URL** 与 **Branches**，指向包含目标 Jenkinsfile 的源码控制项目。
5. 其余保持默认；保存改动后选 **Build Now**，即基于 Jenkinsfile 里的代码构建 pipeline。

###### Copy and Paste from Jenkinsfile via Replay（p448）

- 第二种、不太优雅的把 Jenkinsfile 代码带回 Pipeline 项目的方式：从 **Replay 屏幕复制粘贴**。Replay 命令（第 2 章引入）允许用户**临时修改**某 job 在被重放那次运行时的 pipeline 代码版本。
- 通常，对于基于远端仓库里 Jenkinsfile 的 **multibranch 或 organization 项目**，你**无法在 Jenkins 里直接访问 Jenkinsfile 的代码**。但如果你在这样项目的一次已完成运行上调用 Replay，它会**把 Jenkinsfile 里的代码加载到 Replay 屏幕的窗口中**；然后你就可以复制粘贴到一个新的 Pipeline 类型项目里做实验。

#### 10.4 Converting from a Scripted Pipeline to a Declarative Pipeline（p448）

> [!abstract] 为什么转
> 对熟悉编程、或需要在 pipeline 里揉进 Groovy 构造的人来说，**Scripted Pipeline** 提供最大灵活性。但某个时点你可能想转向更形式化的声明式语法。理由：
>
> 1. 与 **Blue Ocean** 界面**更好、更紧密的集成**
> 2. 基于 Jenkins DSL 的**形式化语法检查与错误报告**
> 3. 与**传统 Jenkins web 表单的结构与流程**更接近
> 4. 对熟悉 Jenkins 但**不熟悉 Groovy** 的人**更易理解与维护**
>
> **Declarative Pipeline** 可以用在 Scripted Pipeline 能用的任何地方，包括 Jenkins 应用内与作为 Jenkinsfile。

- 不可能穷尽所有可能出现的转换情形，因此只看一个**小的代表性示例**来示范基本技术；你应该能由此**外推**来处理自己更大的 pipeline。

> [!note] Converting the Other Way
> 当然某天你也可能想把 **Declarative 转回 Scripted**。一般来说**这应该更容易**——因为你从**更形式化、更受限**的语法走向**更灵活**的语法。本书不给出这类转换的示例，但你应该能**反向执行本节做的同类操作**来完成它。

##### 10.4.1 Sample Pipeline（p449）

示例 pipeline（以 Jenkinsfile 形式给出；转成 Jenkinsfile 的方法在上一节讲过）：

```groovy
#!groovy
@Library('Utilities@1.5')_
node ('worker_node1') {
try {
      stage('Source') {
         // always run with a new workspace
         cleanWs()
         checkout scm
         stash name: 'test-sources', includes: 'build.gradle,src/test/'
      }
      stage('Build') {
         // run the gradle build
         gbuild2 'clean build -x test'
      }
      stage ('Test') {
         // execute required unit tests in parallel
         parallel (
            worker2: { node ('worker_node2'){
               // always run with a new workspace
               cleanWs()
               unstash 'test-sources'
               gbuild2 '-D test.single=TestExample1 test'
            }},
            worker3: { node ('worker_node3'){
               // always run with a new workspace
               cleanWs()
               unstash 'test-sources'
               gbuild2 '-D test.single=TestExample2 test'
            }},
         )
      }
   }
   catch (err) {
      echo "Caught: ${err}"
   }
   stage ('Notify') {
        mailUser('<email address>', "Finished")
   }
}
```

结构解读：

| 片段 | 作用 |
|---|---|
| `#!groovy` | 顶部的 **Groovy 标识** |
| `@Library('Utilities@1.5')_` | 加载名为 **`Utilities`**（版本 1.5）的**共享库**；该库含一个构建例程 **`gbuild2`**，封装了 Gradle 构建调用 |
| `node ('worker_node1') { ... }` | Scripted 风格：整个 pipeline 跑在指定节点上 |
| `stage('Source')` | `cleanWs()` → `checkout scm` → `stash name: 'test-sources', includes: 'build.gradle,src/test/'` |
| `stage('Build')` | `gbuild2 'clean build -x test'` |
| `stage ('Test')` | `parallel` 两个分支 `worker2` / `worker3`，各自 `node` → `cleanWs()` → `unstash 'test-sources'` → `gbuild2 '-D test.single=TestExampleN test'` |
| `try / catch (err)` | 包住三个 stage，`catch` 里 `echo "Caught: ${err}"` |
| `stage ('Notify')` | 在 try-catch **之外**，`mailUser('<email address>', "Finished")` |

- Source stage 先清理 workspace，再拉下源码。注意这里再次使用 **`checkout scm`** step（见 p412 "Approach" 的解释：由于 Jenkinsfile 与源码存在一起，这已足够）……

（见 p412 "Approach" 的解释：由于 Jenkinsfile 与项目源码存在一起，Jenkins 能据此解释出要 checkout 的 SCM 位置。）最后，该 stage 创建一个 **testware 的 stash**，稍后与 Test stage 共享。

- **Build stage** 只是调用共享库里的例程构建一组 Gradle target，**省略了 test target**（交给下一 stage 处理）。
- **Test stage** 利用 pipeline DSL 的 `parallel` step 创建**两个分支并行运行，各自跑在不同的节点上**。每个分支的代码里：清理 workspace → 把 stash 的内容 unstash 到该节点使 testware 就位 → 调用共享库例程构建并运行特定的测试集。
- 最后，pipeline 末尾有一个 **Notify** stage，只调用共享库例程通知用户 pipeline 已完成。它被放在**最末尾、`try-catch` 块之外**，从而**总是被执行**，即便其他 stage 中发生了异常。这模拟了传统 Freestyle job 的 **post-build actions** 处理——无论构建过程中完成（或未完成）了什么，它总在构建的末尾执行。

##### 10.4.2 The Conversion（p450）

理解了这条简单 Scripted Pipeline 的组织方式后，看把它转成声明式格式需要做什么。**做法围绕更新 pipeline 的整体结构**，同时把一些编程构造替换为声明式构造。

> [!tip] Converting in a Separate Branch
> 对 Jenkinsfile 做这类转换时，一个有用的策略是**先从现有分支切出一个独立分支**。这样你可以在新分支里改 pipeline，同时**保留旧的作为当前的参考与生产版本**——以防万一。
> 该策略在"创建一个指向新分支的独立 Jenkins job 来测试转换后的 pipeline，之后再投入生产"这个语境下同样有用。
> 若你在 Jenkins 里使用 **Multibranch Pipeline 项目**，Jenkins 能**自动检测到含转换后 Jenkinsfile 的新分支并为其创建一个 job**。转换与测试完成后，可把转换后的 Jenkinsfile **合并回第一个分支**以替换原文件（如果需要）。

###### Starting at the start（p451）

需要在 pipeline 脚本的开头部分做几处改动：

- 保留 `#!groovy` 行作为"这是 Jenkins 脚本"的指示；
- 把 Declarative Pipeline 里的**所有东西包进一个 `pipeline` 闭包**；
- 把此处的 `node` 定义换成 **agent 声明**；
- 可以**移除 `@Library` 块**，因为在声明式模型中会以另一种方式做这件事。

翻译即把：

```groovy
@Library('Utilities@1.5') _
node ('worker_node1') {
```

改成：

```groovy
pipeline {
   agent{ label 'worker_node1'}
```

###### Adding the libraries directive（p451）

- Declarative Pipeline 有称为 **directives** 的特殊区段：它们是**预定义的占位符**，用于指定特定类型的信息。**根据 directive 的名字，Jenkins 知道要对闭包内的声明做特定类型的处理。**
- Declarative 有一个专门的 **`libraries`** directive 用于指定要加载的**共享库**。语法上它可以**紧跟在上一步的 agent 声明之下**（在 `agent {` 行之下、`try {` 行之前）：

```groovy
libraries {
      lib('Utilities@1.5')
}
```

###### Stages（p452）

- 除 directives 外，Declarative Pipeline 还有 **stages**。它们与 Scripted 里的类似，但**必须全部被包在一个更大的闭包里**。
- 在 Declarative 里，stage 集合需要被包进 **`stages` 闭包**。由于我们在 Scripted Pipeline 里用 Groovy 的 `try-catch` 机制包住了所有 stage，可以**直接用 `stages` 闭包替换它**。

> [!warning] 这里的替换只是"位置便利"
> 原书明确提示：这**并不暗示功能等价的替换**，只是**基于文件中各行位置的便利替换**。

- 即把：

```groovy
 try {
```

改成：

```groovy
    stages {   
```

- 此时 pipeline 顶部形如：

```groovy
#!groovy
pipeline {
    agent{ label 'worker_node1'}
    libraries {
         lib('Utilities@1.5')
    }
    stages {
         stage('Source') {
```

###### Steps（p452）

- 在声明式结构里，一个 stage 内**每组单独的 step 都需要被包进一个 `steps` 闭包**。因此（**Notify 那个除外**）**每个 stage 区段都要在语句外面加 `steps` 闭包**。
- 由于本例的 stage 里不加其他 directive，只需在每个 `stage (…) {` 行后加 `steps {`，并在每个 stage 末尾加一个闭合 `}`。
- 例如改动后 Source stage 开头：

```groovy
stage('Source') {
   steps {
      cleanWs()
      checkout scm
      stash name: 'test-sources', includes: 'build.gradle,src/test/'
   }
}
```

- **Build 与 Test stage 也要加 `steps {}` 闭包**。

###### Post-build processing（p452）

- 声明式语法里有 **`post`** 区段，可用来**模拟 Freestyle job 的 post-build actions**。因此可以用声明式 `post` 区段替换脚本式的 `catch` 区段。这是一个多步过程。
- 在 Jenkinsfile 里，这转化为**移除 pipeline 中的 `catch` 与 `Notify` 块**。（注意：由于原来的 `node` 闭包，这些之后**仍应有一个闭合括号**。）要移除的行：

```groovy
catch (err) {
      echo "Caught: ${err}"
}
stage ('Notify') {
      mailUser('<email address>', "Finished")
}
```

- 然后在文件中这些行被删除的位置，在 **pipeline 块的最后一个闭合括号之前**加入 `post` 区段：

```groovy
post {
   always {
      echo "Build stage complete"
   }
   failure {
      echo "Build failed"
      mail body: 'build failed', subject: 'Build failed!', 
        to: '<email address>'
   }
   success {
      echo "Build succeeded"
      mail body: 'build succeeded', subject: 'Build Succeeded', 
        to: '<email address>'
   }
}
```

> [!note] 条件块的作用
> 注意这里使用了条件（**`always` / `failure` / `success`**），使我们能**基于构建结果以不同方式响应**。这些构造在第 3 章有更详细的讨论。

##### 10.4.3 Completed Conversion（p454）

此时这条简单 Scripted Pipeline 到 Declarative Pipeline 的转换完成。最终形式：

```groovy
#!groovy
pipeline {
   agent{ label 'worker_node1'}
   libraries {
      lib('Utilities@1.5')
   }
   stages {
      stage('Source') {
         steps {
            cleanWs()
            checkout scm
            stash name: 'test-sources',
                  includes: 'build.gradle, src/test/'
         }
      }
      stage('Build') {
         // run the gradle build
         steps {
            gbuild2 'clean build -x test'
         }
      }
      stage ('Test') {
         // execute required unit tests in parallel
         steps {
            parallel (
               worker2: { node ('worker_node2'){
                  // always run with a new workspace
                  cleanWs()
                  unstash 'test-sources'
                  gbuild2 '-D test.single=TestExample1 test'
               }},
               worker3: { node ('worker_node3'){
                  // always run with a new workspace
                  cleanWs()
                  unstash 'test-sources'
                  gbuild2 '-D test.single=TestExample3 test'
               }},
            )
         }
      }
   } // end stages
   post {
      always {
         echo "Build stage complete"
      }
      failure {
         echo "Build failed"
         mail body: 'build failed', subject: 'Build failed!', 
           to: '<your email address>'
      }
      success {
         echo "Build succeeded"
         mail body: 'build succeeded', subject: 'Build Succeeded',
           to: '<your email address>'
      }
   }
} // end pipeline
```

> [!warning] 原文前后不一致（TestExample2 vs TestExample3）
> 示例 pipeline（p449）中 `worker3` 分支用的是 **`TestExample2`**，而"转换完成"版本（p454）中同一个分支写成了 **`TestExample3`**。笔记两处均按原文保留，未作统一——**实际使用时确保并行分支跑的是不同的测试集**。

- 之后就可以把这些改动保存进 Jenkinsfile、更新到源码控制，并让你的 Jenkins job 指向含 Declarative Pipeline 的新 Jenkinsfile（具体做法见本章前面"转成 Jenkinsfile"一节的末尾）。

#### 10.5 General Guidance for Conversions（p455）

本章覆盖了把既有 Freestyle 项目转成 Scripted Pipeline、把 pipeline 转成 Jenkinsfile、以及把 Scripted Pipeline 转成 Declarative Pipeline 的一些基本概念。虽未覆盖所有潜在情形，但已覆盖的应能为其他情形提供指引。

把传统 Freestyle 项目转成 Jenkins pipeline 的思路可简要总结为下面这份**执行清单**：

| # | 步骤 |
|---|---|
| 1 | 确保你有一条**可用的参考 pipeline** 作为起点 |
| 2 | 对一组项目，考虑它们是否适合放进 Jenkins 的 **folder 结构** |
| 3 | 若你有（或能创建）**GitHub organization 或 Bitbucket team**，考虑是否适合；若适合，在 Jenkins 里创建对应 item |
| 4 | 对有多分支的项目，考虑 **Multibranch Pipeline** 项目类型是否合适；若合适，在 Jenkins 里创建对应 item |
| 5 | 确保你所需访问的**所有 server 与工具的期望版本**已安装或可访问 |
| 6 | 确保这些在 Jenkins 里**全局配置**好 |
| 7 | 确保安装了**最新的 Jenkins 集成插件**，以便（有望）拥有可在 pipeline 中使用的**现代 DSL step** |
| 8 | 确保你在 Jenkins 里配好了**所有需要的凭据**——**尤其是从一个 Jenkins 环境迁移到另一个时** |
| 9 | 确保已搭好所需的**所有 node 与 agent**，并带有**恰当的 label** |

对每个 job 的实际处理，**review 并记下**：

- job 在哪里运行（slave node、container 等）
- 访问了哪些 server、用什么凭据
- 访问了哪些工具/应用、用什么凭据
- 使用了什么文件系统访问（若有）以及它是如何被调用的

> [!note] 随后的设计决策
> 10. 拿着这些信息，考虑是否要创建新的**共享库**来封装任何信息；若要，**先做这个，并验证这些例程能被正常调用**。
> 11. 识别你可能**总是希望发生**的任何最终处理（例如无论结果如何都发邮件）。若合适，考虑用 **`try-catch`** 构造来处理。
> 12. **定义 stage**。对 pipeline job 中**每个联系某个 server、运行某个工具、或执行某个特定关键 pass/fail 功能**的区段，考虑该区段应成为 pipeline 里的独立 stage，还是整个 job 作为一个 stage 或其他划分方式。这很大程度上取决于你此前 pipeline 的**功能划分粒度**。
>
> **通用规则：为每个与特定 application、server 和/或 repository 打交道的部分创建一个 stage。** 若该功能的 pass/fail 对整体 pipeline 有显著意义，它大概就该有自己的 stage。**通常一开始把 pipeline 拆成更小的 stage 更好——尤其在你学习 pipeline DSL 与语法的阶段**，这能简化处理、隔离问题以及编码/调试。

> [!tip] 先搭骨架
> 13. **编写 pipeline 的基本骨架**：定义空的 `node` 块与 `stage` 块。此时你只是在定义形如 `item ('Name') { }` 的东西，以勾出整体框架与流程。
> **另一个有用的步骤是在每个 stage 里放一个简单的处理占位符**（例如 `echo this is where processing for stage <name> goes`），然后跑一遍 pipeline 验证整体结构与节点使用是否符合预期。

14. 对每个 stage，定义它**需要什么输入与输出**：是否需要参数作为输入，或需要设置环境变量？是否需要来自另一个 stage 的对象，或需要向另一个 stage 提供对象？若是，考虑 **`stash`/`unstash`** 功能或制品仓库。**务必考虑为任何可能无限期暂停 pipeline 的输入加上 timeout。**
15. stage 内是否有合适的**并行处理**？若有，为 `parallel` step 的各分支定义合理划分，包括各自应跑在哪些节点上。
16. stage 内是否有**尚未被另行处理**的 shell step（例如尚未迁移到共享库或外部文件）？考虑是用 **`sh` 或 `bat`** 命令作为 shell step 调用，还是放进一个待加载执行的外部文件，或放进共享库。
17. 有了上述全部信息后，**确定要在 stage 里调用的 DSL step**；识别你可能需要的任何 **Groovy 构造**（例如定义实例变量）。若不确定某功能是否存在对应 step，**查与 Jenkins 集成的那个插件的页面**；若不确定某个 step 的语法，**查 Snippet Generator**。
18. 若找不到合适的 DSL step，**考虑写一个 shell step 调用该应用**。注意 **`sh` step 有选项可以返回比默认更多的调用信息**。若你熟悉编程并愿意深挖，你可能能识别出插件中可用的特定类，并**通过 `step` step 直接调用它们**。
19. **编写 pipeline**，填充你先前为每个 stage 创建的框架；执行并按需调试。**每填好一个 stage，就可以跑一次 pipeline 验证它可用，再继续下一个。** 再次提醒：**通常在 Jenkins 的 Pipeline 项目区域里编写更容易**，然后按本章流程把代码转移到 Jenkinsfile。
20. 务必也编写**你希望在捕获异常时或 pipeline 末尾发生的任何处理**，例如发邮件通知。

##### Summary（p457）

有了本章的指导与示例，以及关于特定应用集成的相关章节，你应该能很好地规划与执行任何需要的转换。

下一章看如何充分利用 `sh` 与 `bat` DSL step，以及与 OS 集成的其他方面。

---

### 第 11 章 Integration with the OS (Shells, Workspaces, Environments, and Files)（p459）

> [!abstract] 本章主线
> 虽然看起来几乎每个应用都有插件、每个功能都有 pipeline step，**仍会有你需要做某个没有对应 step 的操作的时候**。若该操作**能在操作系统里通过 shell step 完成**，就可以用 pipeline 的内建 step 执行它。这些内建 step 在**返回值**方面提供了若干集成点，可用于 pipeline 中的后续动作或决策点。
>
> 本章覆盖四类集成：**Shell steps → 环境变量 → workspace → 文件与目录**。

- **Shell**：内建 step 允许把命令传给操作系统执行。
- **环境**：两个层面——**Jenkins 运行所在的外部环境**与**脚本局部的继承环境**。除读写环境变量外，Jenkins 还包含一个 **block step**，允许闭包内的 step 使用一个**隔离的环境**。
- **Workspace**：也构成 pipeline 环境的一部分。Jenkins 有几个 workspace 相关 step，当你需要更精细地管理自定义 workspace 时值得了解。
- **文件与目录**：pipeline 包含**一组有限的 step** 用于最常见的操作；**插件极大地扩展了这个集合**。

#### 11.1 Using Shell Steps（p460）

先看一组允许把命令传给操作系统执行的 step。Linux/Unix 与 Windows 有各自的 step，但它们**提供的选项几乎相同**。

> [!note] Setting the Shell Executable（p460）
> 几乎所有情况下你都可以让 Jenkins **默认**拾取 shell 可执行文件。但若出于某种原因想指定不同的 shell 可执行文件，可以在 **Configure System** 屏上设置（图 11-1）。

##### 11.1.1 The sh Step（p460）

大概是 pipeline 中**最通用**的 step：若没有专门的 step 做你需要的事、或没有专门集成某个应用的 step，你通常都能想出一个 shell 命令加参数来做，然后用 `sh` step 执行它。

默认语法很直接：

```groovy
sh '<shell command string>'
```

默认形式在**返回信息**方面与 pipeline 的集成不多。下面是一些有用的选项（p461）：

| 选项 | 说明 |
|---|---|
| `script` | 要执行的操作，以字符串表达。**这是默认参数**，所以若只用这一个参数就不必写 `script`。**允许多行，但需要用三引号括起来** |
| `encoding` | 输出的编码，以字符串表达。**只在需要用非默认值（UTF-8）时才设置** |
| `returnStdout` | Boolean。默认 `false` → stdout 只打印到 console log；设为 `true` → stdout **作为字符串从 step 返回**。（提示：需要时可用 `trim()` 去掉尾随换行） |
| `returnStatus` | Boolean。默认 `false` → **非零状态码会导致 step 失败并抛异常**；设为 `true` → **状态码成为 step 的返回码**，你可拿它检查并据此行动 |

> [!warning] Return Values（两条硬规则）
> 1. 每次调用 shell step **只能设置 `returnStdout` 或 `returnStatus` 其中之一**。
> 2. 使用 `returnStdout` 时，**任何 stderr 输出仍会进入 console log**。

- 简单示例（把输出"重定向"到变量）：

```groovy
def listing = sh script: 'ls -la /', returnStdout:true
```

###### set Options（p461）

- 默认地，**shell 不会因脚本中出错而停止**，它会愉快地尝试执行所有行。这通常不是你想要的——**尤其当你把 shell 命令用作 pipeline 脚本的一部分时**。
- 因此 Jenkins 的 `sh` step **自动包含 `set -e` 选项**：告诉 shell 在某一行遇到错误时**停止执行、不再运行脚本剩余行**。

> [!note] set
> 若不熟悉 `set`：它只是一个内置 OS 命令，用于**设置或取消设置选项与位置参数**。

示例脚本（第一行的 `echo` 被拼错成 `ech`）：

```groovy
 sh '''ech LINE1
       echo LINE2'''
```

在 Jenkins 里运行会得到：

```
[Pipeline] {
[Pipeline] sh
[sh-test2] Running shell script
+ ech LINE1
/home/jenkins2/worker_node3/workspace/sh-test2@tmp ... ech: not found
[Pipeline] }
[Pipeline] // node
[Pipeline] End of Pipeline
ERROR: script returned exit code 127
Finished: FAILURE
```

注意脚本在 Jenkins 遇到第一个坏行后**就停止执行了**。

若你**希望** Jenkins 无论某行有问题都执行脚本所有行，可在开头加 **`set +e`** 语句关掉"坏行后停止"功能：

```
[Pipeline] {
[Pipeline] sh
[sh-test2] Running shell script
+ set +e
+ ech LINE1
/home/jenkins2/worker_node3/workspace/sh-test2@tmp ... ech: not found
+ echo LINE2
LINE2
[Pipeline] }
[Pipeline] // node
[Pipeline] End of Pipeline
Finished: SUCCESS
```

> [!warning] `set +e` 会把失败"洗白"
> 注意：即便脚本有同样的错误，该 step **没有"失败"**；剩余行被执行了，而且 Jenkins 把这次脚本运行报为 **SUCCESS**。**不要为了图省事全局加 `set +e`。**

- 你可能还注意到：运行的每条 shell 命令前都带一个 **`+`** 号被打印出来。这是因为 Jenkins 自动设置了另一个选项 **`-x`**：告诉 `sh` step **回显它正在执行的每条 OS 命令**。若想关掉，可在 `sh` step 里加 **`set +x`**。
- 若想同时关掉两个选项，可合并在一条 set 命令里：

```groovy
    sh '''set +xe
          ech LINE1
          echo LINE2'''
```

输出：

```
[Pipeline] {
[Pipeline] sh
[sh-test2] Running shell script
+ set +xe
/home/jenkins2/worker_node1/workspace/sh-test2@tmp ... ech: not found
LINE2
[Pipeline] }
[Pipeline] // node
[Pipeline] End of Pipeline
Finished: SUCCESS
```

注意：除了我们用来关掉它的那条 set 行外，**不再有以 `+` 开头的行**。

###### Language interpreters（p463）

使用 `sh` step 的一个较少人知的技巧：**可以在第一行加一个解释器，然后执行该解释器所指定语言的程序**。示例（设置变量并用不同语言打印问候）：

```groovy
node {
   sh 'export NAME=Jenkins; echo Hello, $NAME from shell!'
   sh '''#!/usr/bin/perl
       my $name = "Jenkins";
       print "Hello, $name from Perl!\n";'''
   sh '''#!/usr/bin/python
name="Jenkins"
print('Hello {} from Python!'.format(name))'''
}
```

- 注意 Perl 与 Python 示例都把**解释器放在第一行**。
- 还要注意**仍需遵守特定语言的要求**——例如 Python 语句**没有任何缩进**。

###### Executing shell scripts from shared libraries（p464）

- 通常我们认为共享库是 Groovy 代码；Groovy 函数当然也能像其他 pipeline 代码一样调用 `sh` step。但**也有办法从库中加载并执行标准 shell 脚本**。
- 诀窍在于把脚本放进 **`resources` 目录**。该目录通常用于非程序性资源（如数据文件），典型是库例程所需的 JSON 或 YAML 文件；但**你可以在这里存放任何类型的文件，包括 shell 脚本**。
- 存放在该区域的 shell 脚本可用标准 **`libraryResource`** step 加载；加载后可直接把它传给 `sh` pipeline step 执行。

Scripted Pipeline 示例：

```groovy
def myExternalScript = libraryResource 'externalCommands.sh'
sh myExternalScript
```

Declarative Pipeline 里**不能用 `def`**，可用"把 `libraryResource` 命令当作待插值变量"的技巧：

```groovy
     sh "${libraryResource 'ws-get-latest.sh'}"
```

> [!warning] Take Care When Using sh to Directly Interpret Shell Scripts
> **能直接从库的 resources 区执行脚本，不代表这是最好或最安全的方式**。如第 6 章所讨论，**向库推送内容的访问应当被管控**。**更好的做法是直接把 shell 命令写进你的 pipeline 脚本，让它们清晰可见**。此处描述该功能只是因为它在某些情况下可能有用。

###### Checking the Platform（p464）

- 有时你手上的节点基于不同平台——有些是 Linux/Mac，有些是 Windows。pipeline 包含一个简单的 step 用于检查**所在节点运行在哪个平台**上。
- 该 step 叫 **`isUnix`**：**不接受参数**，是一个简单的 Boolean 检查。**节点运行在 Linux/Mac 时返回 `true`，运行在 Windows 时返回 `false`**。据此可判断需要执行哪种 shell step：

```groovy
if (isUnix()) {
   sh "ls -latr"
}
else {
   bat "dir /o:d"
}
```

##### 11.1.2 The bat Step（p465）

如同 `sh` step 之于 Linux 操作，Windows 操作有对应的 **`bat`** step。它**与 `sh` step 有相同的选项**：

| 选项 | 说明 |
|---|---|
| `script` | 要执行的操作，字符串形式；**默认参数**；多行需三引号 |
| `encoding` | 输出编码；**只在需要非默认 UTF-8 时设置** |
| `returnStdout` | Boolean。默认 `false` → stdout 只打印到 console log；`true` → 作为字符串返回（可用 `trim()` 去尾随换行） |
| `returnStatus` | Boolean。默认 `false` → 非零状态码使 step 失败并抛异常；`true` → 状态码成为返回码 |

> [!warning] Return Values（同样两条）
> 每次调用 **`bat`** step **只能设置 `returnStdout` 或 `returnStatus` 之一**；用 `returnStdout` 时**任何 stderr 输出仍会进 console log**。

- 简单示例：

```groovy
bat returnStatus: true, script: 'echo Hello Jenkins!'
```

- 从共享库执行 batch 脚本：与 `sh` 一样，batch 脚本也可存放在共享库的 `resources` 区并直接执行（背景与重要注意事项见 p436 "Executing shell scripts from shared libraries"）。

```groovy
   def test = libraryResource 'test.bat'
   bat test
```

Declarative 形式：

```groovy
     bat "${libraryResource 'test.bat'}"
```

##### 11.1.3 The powershell Step（p466）

若你是 PowerShell 用户并安装了 **PowerShell plugin**，可在 Windows node/agent 上使用 **`powershell`** step。它与 `sh`、`bat` **有相同的选项**（`script` / `encoding` / `returnStdout` / `returnStatus`），Return Values 的两条规则同样适用。

- 简单示例：

```groovy
powershell returnStatus: true, script: 'Write-Host "Hello Jenkins!"'
```

- 从共享库执行 PowerShell 脚本：

```groovy
   def psscript = libraryResource 'ps-script.ps1'
   powershell psscript
```

Declarative 形式：

```groovy
    powershell "${libraryResource 'ps-script.ps1'}"
```

> [!tip] Using Shell Steps for Prototyping or Conversions（p467）
> 除提供"做我们没有其他 step 可做的事"的直接途径外，shell step 还有一个好处：**可用于原型开发或把脚本转换为 pipeline**。
> 也就是说：在开发 pipeline 或把别的脚本转换成 pipeline 时，**临时加一个 `sh` 或 `bat` step 让它先跑起来可能更快更容易**，之后再换成插件里那个语法精确的专用 step。

#### 11.2 Working with Environment Variables（p468）

- Jenkins pipeline 脚本里的环境变量可以**多种方式**轻松引用。例如这四行都打印当前 `PATH` 环境变量的值：

```groovy
 echo "${env.PATH}"
 echo "${PATH}"
 echo env.PATH
 echo PATH
```

- **但这只在没有名为 `PATH` 的局部变量时成立**；否则**第二与第四个例子会打印局部变量 `PATH` 的值**。
- 实际上，**`env` 命名空间代表脚本内可用的环境**，它对任何需要在脚本内运行的东西都可用。

> [!note] 最佳实践
> **除调用 `withEnv` step 外，使用环境变量的操作一律加 `env` 前缀。**

- Scripted Pipeline 里可**直接赋值**设置环境变量（下例把 `USER` 设为 `jenkins2`，并把一个 home 目录追加到 `PATH`）：

```groovy
env.USER = 'jenkins2' 
env.PATH = env.PATH + ':/home/diyuser2'
```

- Declarative Pipeline 里用 **`environment`** directive 设置环境变量：

```groovy
environment { 
   USER = 'jenkins2' 
   PATH = "/home/diyuser2:$PATH"
}
```

> [!note] Doing More with Environment Variables in Declarative Pipelines
> - 可以在 `environment` 块里把全局变量**赋值为一个 Jenkins 凭据的值**（第 7 章讨论）。
> - 可以用 **`when`** 子句在环境变量取特定值时**条件执行某个 stage**（第 3 章讨论）。

##### 11.2.1 The withEnv Step（p469）

Jenkins 包含 **`withEnv`**，一个专门处理环境变量的 step。它其实是 **block step**：调用时设置一些上下文，该上下文对放进其块内的任何代码有效。

```groovy
 withEnv(["PATH+GRADLE=${tool 'gradle3'}/bin", 'USER=Jenkins2']) {
    sh 'echo PATH = $PATH'
 }
```

| 要点 | 说明 |
|---|---|
| `PATH+` 语法 | `withEnv` step 允许的**特殊语法，用于把东西前插到 path 前面**。此处利用 `tool` pipeline step 加入与 Global Tool Configuration 中 "gradle3" 关联的路径 |
| `USER=Jenkins2` | 同时设置 `USER` 环境变量 |
| 外层用**双引号** | `"PATH+GRADLE=${tool 'gradle3'}/bin"` 需要 **Groovy 插值**解析 `${tool 'gradle3'}` |
| 块体内 `sh` 用**单引号** | 即便用了 `$PATH` 也用单引号，因为**我们希望 `$PATH` 由 shell 自己解释，而不是 Groovy**；单引号使 Groovy 不解释它，按预期传给 shell 调用 |

输出（假设 `gradle3` 解析为 `/usr/share/gradle`）：

```
PATH = /usr/share/gradle/bin:/usr/local/sbin:/usr/local/bin:
/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:
```

> [!note] 前插的意义
> 可见我们设置的项被**前插**到 path（加在开头）。这让你能确保期望的项**被首先看到**。

> [!tip] Unsetting Environment Variables
> 需要取消设置环境变量时，语法就是**赋值而右侧为空**——即 `env.<NAME> = `

> [!warning] 为什么用 withEnv 而不是简单赋值？——**作用域**
> 若在 `withEnv` step **之外**做赋值，该环境变量会**在你的脚本内任何使用处都被更新**。所以若你只想临时使用该值，就必须记得把它重置——这意味着你还得记住先前的值（若打算再次使用）。
> 用 `withEnv` step 时，**step 首行做的更新只在该 step 的块（body）内有效**；在该块之外、pipeline 脚本其余部分，环境变量保持其先前的值。

> [!note] Local Environment Variables for Stages in Declarative Pipelines
> 若使用 Declarative Pipeline，你也可以在 **stage 内声明一个 `environment` 块**；此时该块中更新的任何环境变量**只作用于该 stage**。若你需要比整个 stage **更细的粒度**，可以用 `withEnv` step 达成。

> [!warning] EnvInject 与 pipeline 不兼容
> **EnvInject** 是与 Freestyle job 配合使用的一个流行插件，允许把一大组值作为环境变量注入 Freestyle 项目使用。**但截至本书写作时，该插件与 pipeline 不兼容。**

#### 11.3 Working with Workspaces（p470）

大多数时候我们甚至不会想到 workspace——Jenkins 替我们管理。处理出问题时我们可能去找到 workspace 查看以理解问题，否则就乐于让 Jenkins 管理。但**你可能会遇到需要或想要对所用 workspace 有更多控制的时候**。为此 Jenkins 提供了几个有用的 pipeline step。

##### 11.3.1 Creating a Custom Workspace（p470）

- 使用 `node` 或 `agent` directive 会**自动**给你一个 workspace。但如果你需要或想要一个自定义 workspace，可以用 pipeline 的 **`ws`** step。
- 该 step 接受**单个参数**——你想用作 workspace 的目录——并**尝试对其加锁以实现独占使用**。
- 作为参数的路径**可以相对于节点区域，也可以是绝对路径**。**目录不存在时会被创建。**

```groovy
ws ('home/diyuser2/myws') { 
    // block of code to execute in workspace 
}
```

- 注意这实际上是一个 **block step**：定义一个闭包，你可以把想在该自定义 workspace 中执行的代码放进去。

> [!note] @# and @tmp Workspaces
> 若你常看 Jenkins 默认产生的 workspace，很可能见过形如 **`project@2`** 或 **`project@tmp`** 的形式：
>
> | 形式 | 成因 |
> |---|---|
> | `project@2` | **多个进程尝试分配同一个 workspace** 时，Jenkins 通过在目录名末尾**加 `@` 符号和一个数字**生成新的 workspace 名（如文中示例的 `home/diyuser2/myws@2`） |
> | `project@tmp` | 需要**临时创建脚本或其他中间动作**时，Jenkins 创建的 `@tmp` workspace 目录 |

示例程序（用 `ws` 创建新 workspace，在其中再次请求同一个 workspace；每个 workspace 区域内用 `pwd` step 打印当前工作目录）：

```groovy
node {
    print pwd()
    ws ('myWorkspace') {
        print pwd()
        ws ('myWorkspace') {
           print pwd()
        }
    }
}
```

输出：

```
Started by user Jenkins 2 user
[Pipeline] node
Running on worker_node3 in 
/home/jenkins2/worker_node3/workspace/ws-test
[Pipeline] {
[Pipeline] pwd
[Pipeline] echo
/home/jenkins2/worker_node3/workspace/ws-test
[Pipeline] ws
Running in /home/jenkins2/worker_node3/myWorkspace
[Pipeline] {
[Pipeline] pwd
[Pipeline] echo
/home/jenkins2/worker_node3/myWorkspace
[Pipeline] ws
Running in /home/jenkins2/worker_node3/myWorkspace@2
[Pipeline] {
[Pipeline] pwd
[Pipeline] echo
/home/jenkins2/worker_node3/myWorkspace@2
[Pipeline] }
[Pipeline] // ws
[Pipeline] }
[Pipeline] // ws
[Pipeline] }
[Pipeline] // node
[Pipeline] End of Pipeline
Finished: SUCCESS
```

> [!warning] 同名 ws 不会拿到同一个目录
> 可见：**第一次请求时 Jenkins 切换到所请求的 workspace；第二次请求时它给 workspace 名追加了 `@2`**。多数情况下这无关紧要，但若有关（你需要精确的命名），你可以**检查 `pwd()` 调用的输出，然后按需退出或等待**。

> [!tip] ws Versus dir
> 若你**不关心加锁**这一层面，可以直接用 **`dir`** step 切换执行所在目录。

##### 11.3.2 Cleaning a Workspace（p472）

- **Jenkins 中的 workspace 不会被自动清理**。但如其他章节所述，pipeline 提供 **`cleanWs`** step 来清理 workspace。
- 默认行为：**删除 workspace 中所有文件**，**不论构建结果如何**，且**若清理失败则使构建失败**。但有若干选项可定制行为。

###### File patterns to be deleted（p472）

- 默认删除 workspace 中所有文件；可以**添加要包含或排除删除的文件模式**。用 **`patterns`** 参数与一组 **pattern 与 type 对**指定（pattern = 文件模式，type = `INCLUDE` 或 `EXCLUDE`）。
- 例如只删除 `*.bak` 与 `*.tmp`：

```groovy
cleanWs patterns: [[pattern: '*.bak', type: 'INCLUDE'],
 [pattern: '*.tmp', type: 'INCLUDE']]
```

> [!warning] Pattern Syntax（Ant 语法）
> 这里的 pattern 语法是 **Ant 语法**，所以上例**只删除顶层目录中**的这些文件。若要删除**所有子目录中**的这些文件，需要用类似 **`'**/*.tmp'`** 的语法。

- 可以同时使用 `INCLUDE` 与 `EXCLUDE` 两种 type。为什么？一个理由是**在更大的包含范围内添加特定排除**——即当某类型的其他东西被移除时，保留特定项。
- 下面删除所有 `*.tmp` 文件，但**保留**名为 `keep.tmp` 的那个：

```groovy
cleanWs(patterns: [[pattern: '*.tmp', type: 'INCLUDE'],
   [pattern: 'keep.tmp', type: 'EXCLUDE']])
```

###### Using other delete programs（p473）

- `cleanWs` 还提供**使用不同删除程序**的能力，通过 **`externalDelete`** 参数实现。该参数的值是对替代删除应用的调用，形式为：

```
<delete-program> [<delete-program-arguments>] %s
```

- **`%s` 会被替换为待删除的项**，其解释方式取决于 `cleanWs` 命令的其余选项。环境变量可通过 `${}` 语法纳入该字符串。
- 注意：若 `<delete-program>` 使用了环境变量，而**该环境变量被设为空字符串**，则会使用**该节点上的默认删除程序**。
- 在 Linux 系统上用 **`shred`** 调用 `externalDelete`：

```groovy
cleanWs externalDelete: 'shred -uf %s'
```

###### Other arguments（p473）

其余参数都是 Boolean，控制各个方面。记住 **step 的默认形式就是 `cleanWs`**，所以这些参数只在**不想要默认行为**时才需要指定：

| 参数 | 默认 | 说明 |
|---|---|---|
| `cleanWhenAborted` | true | 设为 false → 构建状态为 **aborted** 时不清理 |
| `cleanWhenFailure` | true | 设为 false → 构建状态为 **failed** 时不清理 |
| `cleanWhenNotBuilt` | true | 设为 false → 项目 **not built** 时不清理 |
| `cleanWhenSuccess` | true | 设为 false → 构建状态为 **success** 时不清理 |
| `cleanWhenUnstable` | true | 设为 false → 构建状态为 **unstable** 时不清理 |
| `deleteDirs` | false | 设为 true → **也删除目录**。注意**若提供了 patterns，只会删除名称也匹配那些模式的目录** |
| `notFailBuild` | true | 设为 false → **若清理 step 失败，则使整个构建失败** |

> [!warning] 原文存在内部矛盾（notFailBuild）
> p472 说 cleanWs "**若清理失败则使构建失败**"，而 p473 的选项表说 `notFailBuild` **默认为 true**、设为 false 才会使整体构建失败——两者对"默认行为"的描述不一致。笔记两处均按原文保留，未作统一；实际使用请以插件文档为准。

#### 11.4 File and Directory Steps（p474）

本章最后讨论 Jenkins pipeline 提供的用于操作文件与目录的 step。

##### 11.4.1 Working with Files（p474）

文件是另一种向 Jenkins 传入/传出信息的方式。Pipeline DSL 包含用于**最常见文件操作**的简单 step：**读取、写入、检查存在性**。

###### Reading files（p475）

把文件读进 pipeline 的 step 是 **`readFile`**：读入文件内容并**作为字符串返回**。

| 参数 | 必填 | 说明 |
|---|---|---|
| `file` | **是** | 从当前目录到目标文件的**相对路径**；多数情况下相对于 **workspace 目录**（脚本运行处，因此是默认当前目录）。**路径组件用正斜杠 `/` 分隔** |
| `encoding` | 否 | 文件编码，如 UTF-8 |

```groovy
readFile 'dir1/dir2/filename'
readFile encoding: 'UTF-8', file: 'dir1/dir2/filename'
```

###### Writing files（p475）

- 写文件的 step 是 **`writeFile`**：必填参数为要写入的文件路径，名为 **`file`**（相对当前目录——通常就是当前 workspace；路径组件同样用斜杠分隔）。
- 另一个必填参数 **`text`**：要写到文件里的文本字符串。
- 可选的 **`encoding`** 参数。

```groovy
writeFile encoding: 'UTF-8', file: 'dir1/dir2/file.out', 
   text: 'Output from build'
```

###### Checking for file existence（p475）

最后一个文件操作是检查文件是否存在，step 名不出所料是 **`fileExists`**。它**只接受一个参数**：含待检查文件名的路径。与其他文件操作一样，该路径应为**相对于当前目录**（job 运行时通常是 workspace 目录），**组件用斜杠分隔**。

```groovy
fileExists 'build/reports/index.html'
```

##### 11.4.2 Working with Directories（p476）

pipeline DSL 提供了几个有用的目录相关 step。多数从名字就能看出功能，但有些在 pipeline 语境里有专门用法。

###### dir（p476）

顾名思义，**`dir`** step 允许你**切换当前工作目录**。这是一个 **block step**：你提供一个目录，该目录成为块内任何其他 step 的当前目录。

```groovy
dir('/home/user') { 
   // some steps
}
```

> [!note] dir 的三个注意点
> - 传给该 step 的路径**可以是绝对的，也可以是相对的**。
> - 若目录不存在，Jenkins 会**尝试创建它**——但**必须有相应权限**才能创建。
> - 若块内某个 step 使用相对路径，它将**相对于该 step 设置的目录**。

> [!warning] dir 与 ws 的关键区别
> **"`ws` 命令提供加锁功能，使得多个 job 不能同时把同一目录用作 workspace；`dir` 没有。"**

###### pwd（p476）

与同名 OS 命令一样，调用 pipeline step **`pwd`** 只把当前目录**作为字符串返回**。该 step 可接受一个可选参数 **`tmp`**：若 `tmp` 设为 `true`，则**通过在当前目录后追加 `@tmp`** 返回与之关联的临时目录。

例如若当前目录是 `/home/jenkins`，则下面代码中 `tmpDir` 的值为 `/home/jenkins@tmp`：

```groovy
 def tmpDir = pwd tmp:true
```

> [!note] @tmp in Workspaces
> Workspace 有时会关联 `@tmp` 目录。这是因为 workspace 经常需要放置**不属于源码检出/构建区**的文件的地方，例如临时脚本、库等。

###### deleteDir（p477）

该 step 用于**递归删除一个目录**。默认作用于**当前目录**。若要重定向到另一个目录，可把它包在 `dir` 块里：

```groovy
dir('tmpDir') { deleteDir() }
```

##### 11.4.3 Doing More with Files and Directories（p477）

如同 Jenkins 中几乎任何内置功能，已有插件扩展了文件与目录操作集合。其中之一是 **File Operations plugin**。

安装后，该插件新增一个 **`fileOperations`** step，带若干子操作协助文件与目录操作（多数功能从名字就能看出，详见插件文档）：

```groovy
 fileCreateOperation(String fileName, String fileContent)
 fileCopyOperation(String includes, String excludes, 
   String targetLocation, boolean flattenFiles)
 fileDeleteOperation(String includes, String excludes)
 fileDownloadOperation(String url, String userName, 
   String password, String targetLocation, String targetFileName)
 fileJoinOperation(String sourceFile, String targetFile)
 filePropertiesToJsonOperation(String sourceFile, 
    String targetFile)
 fileTransformOperation(String includes, String excludes)
 fileUnTarOperation(String filePath, String targetLocation,
    boolean isGZIP)
 fileUnZipOperation(String filePath, String targetLocation)
 folderCopyOperation(String sourceFolderPath, 
    String destinationFolderPath)
 folderCreateOperation(String folderPath)
 folderDeleteOperation(String folderPath)
 fileRenameOperation(String source, String destination)
    folderRenameOperation(String source, String destination)
```

- `fileOperations` step 接受一个**文件操作数组**作为元素，各自带参数。下面示例用该 step 创建一个文件、把该文件复制成新名字、然后删除原文件：

```groovy
    fileOperations([
       fileCreateOperation(fileContent: 'This is a text file.',
          fileName: 'file1.txt'),
       fileCopyOperation(excludes: '', includes: 'file1.txt', 
          targetLocation: 'file2.txt'),
       fileDeleteOperation(includes: 'file1.txt')
    ])
```

- 该 step 的输出会提供执行过程的摘要：

```
[Pipeline] fileOperations
File Create Operation:
Creating file: /var/lib/jenkins/workspace/file-test1/file1.txt
File Copy Operation:
/var/lib/jenkins/workspace/file-test1/file1.txt
File Delete Operation:
/var/lib/jenkins/workspace/file-test1/file1.txt deleting....
Success.
[Pipeline] }
```

> [!note] fileOperations 的主要优势
> 相比调用 OS shell，使用这个 step 的主要优势是：**这些操作是 OS 无关的**，可用于 *nix 或 Windows。

##### Summary（p478）

- 本章覆盖了一组让 pipeline 与底层操作系统交互的 pipeline step。
- **`sh` step（Windows 上为 `bat`）** 是无处不在的 step：允许执行任何 shell 命令，并**可选地把输出或返回码返回给你的 pipeline 做处理**。在**成熟的 pipeline** 里，它的用途是完成那些**可能没有专用 step** 的任务；但在 pipeline 开发的**早期阶段**，它也可用于**原型开发**——执行此前由其他脚本完成的命令，之后再转成专用 step。
- **环境变量**：pipeline 之外的环境变量**可被查询（读取其值）**；pipeline 内部，环境变量可在**整个脚本作用域**设置，或用 **`withEnv` block step** 在**一个闭包作用域内临时修改**。
- **Workspace**：需要时可用 **`ws`** step 把 workspace 目录改到自定义目录；并提供一个可定制的 step（**`cleanWs`**）用于**有选择地清理 workspace 的部分内容**。但若你**不担心多个 pipeline 实例尝试使用同一个自定义 workspace**，可用 **`dir`** step 作为切换目录的替代。
- `dir` 只是目录相关 step 之一；其他还包括**删除目录**与**确定当前目录**的 step。`pwd` step 的一个选项允许你创建关联的**临时目录**。
- **文件**：内置 step 围绕**读取、写入、检查存在性**；而 **File Operations plugin** 极大扩展了可通过 pipeline 完成的 **OS 无关**文件操作集合。
- 下一章看与"能分析源码度量与质量的工具"的集成。

---

### 第 12 章 Integrating Analysis Tools（p481）

> [!abstract] 本章主线
> 大多数 pipeline 都有某种 "**analysis**" stage 版本，用于采集代码度量、判定复杂度、识别坏编码实践与可能的破坏点、以及计算潜在资源成本（如技术债）。这些分析识别潜在问题（严重程度不一），修补这些"洞"能增强代码的关键特性——**可读性、可靠性、可维护性**。
>
> 本章两件事：① 把 **SonarQube** 集成进 Jenkins pipeline；② 集成独立工具 **JaCoCo** 做代码覆盖率分析。

- 代码覆盖率分析**常被集成进 SonarQube 这类工具**，但**理解如何把它单独拆出来是值得的**——因为代码覆盖率在分析代码时往往扮演重要角色。
- 对 SonarQube：先简要讨论该工具与它如何被集成进传统 pipeline，然后看这如何**翻译到 pipeline-as-code 环境**。沿途会覆盖**使用这类工具最重要的一个方面：作为基于应用内设定的阈值让 pipeline stage 通过或失败的方式**。
- 虽然这里仍用 **Gradle** 作为支撑技术，**一旦理解基础，这些方法应可适配多数其他技术**；对 JaCoCo 同理。

#### 12.1 SonarQube Survey（p482）

按其网站说法，**SonarQube**（前称就叫 "Sonar"）是一个用于管理代码质量的**开放平台**，涵盖几个关键软件领域：

- Architecture and design
- Comments
- Coding rules
- Potential bugs
- Duplications
- Unit tests
- Complexity

- 可见核心功能**覆盖面很广**，并提供许多有益的度量。在 SonarQube 应用内部，可通过 **dashboard** 快速总览被分析项目的表现（图 12-1）。
- 除核心集外，"**open**" 指的是两件事：① **能用插件扩展工具功能以采集额外度量**；② **能进一步定义与调优管辖核心功能的规则**。

> [!info] 建议复习原书图表：第 482 页 - 图 12-1
> SonarQube dashboard。核心结论：dashboard 是被分析项目**各项质量度量的快速总览入口**，也是 quality gate 结果在 SonarQube 侧的呈现位置。

（这点在你开始建立"你的 pipeline 代码需要满足的判据"时会很有帮助。）

##### 12.1.1 Working with Individual Rules（p483）

- SonarQube 基于一组指定的 "**rules**" 管理它检查的条件。当它分析源码并检测到**违反这些规则的代码**时，会**标记出有问题的代码并报告规则违规**。图 12-2 是一组被发现的违规的简单示例。
- 由此可**下钻到单个违规**获取更多信息（图 12-3）。

> [!note] 说明会给出正反两种示例
> 注意：**如果看得足够深，说明不仅会显示违规源码的位置，还会给出解决方案示例——不合规（noncompliant）的与合规（compliant）的两类**。
> 若你认同该分析，可以回去改源码修正问题，然后把代码再送过一次 pipeline（也就是 SonarQube）运行。

> [!info] Other Ways to Respond to Rule Violations in SonarQube
> 若你有适当权限，可以选择**用"自己修"以外的方式**响应规则违规。例如当该违规在特定上下文中应当（或将会）被不同方式处理时，这样做是合适的。选项包括：
>
> | 响应方式 | 图 |
> |---|---|
> | 把 **issue type** 设为更轻（或更重）的性质 | 图 12-4 |
> | **Resolve the issue**——例如你不打算修它 | 图 12-5 |
> | 把 issue **指派给某个特定的人** | 图 12-6 |
> | 对 issue **提供评论** | 图 12-7 |
> | 改变该违规关联的 **category** | 图 12-8 |

###### 从"忽略 issue"到"建立阈值"（p486）

- 这类分析产生的信息量**可能很大**，取决于被分析代码的规模与范围。分析工具几乎总有办法通过**忽略某些类型的项**来"**调低**"被标记的 issue 数量。
- 但归根结底，**在持续交付环境中，我们要为质量分析建立阈值**。目标是：**候选发布只有在① 达到或超过"期望特性的最小阈值"、且② 低于"问题性 issue 的最大阈值"时才能通过**（继续往 pipeline 下游走）。
- 示例判据：**我们的代码必须有最低百分比被单元测试覆盖**；**只能有某个最大数量的被标记为 critical code alerts 的 issue**。
- 在 SonarQube 内，可以为各种度量与分析**这样设置阈值**。**被选中的阈值可以组合成单一的一组判据**，用于对被评估代码做出 pass/fail 判定。在 SonarQube 中这些 pass/fail 阈值称为 **Quality Gates**；而**把特定 Quality Gates 应用到不同项目或技术**是通过 **Quality Profiles** 完成的。

##### 12.1.2 Quality Gates and Profiles（p487）

**Quality Gate 由若干 condition 组成**，而 condition 又由：

| 组成部分 | 说明 |
|---|---|
| 要度量的东西 | 如 critical issue 的数量、代码覆盖率的量 |
| 度量的时间周期 | **当前的**，或**某个已定义的周期** |
| 阈值 | threshold value |
| 比较操作 | 如 "is less than"、"is greater than" 等 |
| error / warning 值 | 视需要 |

- 示例 condition：Quality Gate 里一条"**我们最多只能有 2 个 alert issues**"；另一条"**要求单元测试覆盖率最低 80%**"。图 12-9 是 SonarQube 自带默认 **"SonarQube way" Quality Gate** 中的部分 conditions。

> [!abstract] Quality Gate 的本质
> 简言之：**我们是在不同类别的质量分析上，针对阈值定义"测试"**。其含义是：**我们在为"愿意容忍多少违规"设定基线**，以判定代码质量良好、适合投产。**作为 Quality Gate 协同工作的这组 conditions，让我们把阈值翻译成单一的 pass/fail 状态。**

- Quality Gates 随后可通过 **Quality Profiles** 为不同项目或技术配置。例如你可以有一个 Java 项目的 Quality Profile、一个 JavaScript 的、一个 Python 的。若规则普遍适用，它们**可以各自使用同一个 Quality Gate(s)**，也可以**为每种语言使用专门的 Quality Gates**。图 12-10 是一个 SonarQube 实例的默认 Quality Profiles 设置。
- 对 SonarQube、Quality Profiles、Quality Gates 的完整探索超出本书范围。但如前面提到的，**我们可以把 Quality Gate/Profile 功能用作 pipeline 中 "analysis" stage 的 pass/fail gate**。在此之前还需理解另一个方面——**SonarQube scanner**。

##### 12.1.3 The Scanner（p489）

- 顾名思义，SonarQube 的 **scanner** 是一个**扫描源码、检查问题的程序**。
- scanner **区别于**存储结果、生成报告等的 **SonarQube server / instance**；但**两个要素（某种形式的扫描 + server）都是构成一个完整分析机制所必需的**。
- 历史上，scanner（有时被称为 "**runner**"）是**独立的、单独的可执行文件**。与之配合还需要的另一件东西是**某种配置文件**，用于标识关键的 SonarQube 属性，例如**待分析源码的位置（含子项目）**、**server** 等。

> [!note] Scanning Functionality in Other Tools（p490）
> 扫描功能与配置在最近版本的其他一些工具中被**更紧密地集成**了。例如**与 Gradle 的新集成**：允许**直接在 Gradle build 文件里指定配置属性**，并通过插件提供的 **Gradle task** 调用扫描。
> **但这些也可能有问题**，本章后面（"Working with SonarQube Integration Directly in Gradle"）会看到。

#### 12.2 Using SonarQube with Jenkins（p490）

如同任何其他外部应用，SonarQube 与 Jenkins 的集成需要落实几件事：① 应用已启动并运行；② 插件已安装；③ server 的全局配置与（可选）scanner 的全局配置；④ 然后在 job 中调用它。

##### 12.2.1 Global Configuration（p490）

- 图 12-11 是一个 SonarQube server 全局配置的示例（在 **Configure System** 页面完成）。
- 注意选项 "**Enable injection of SonarQube server configuration as build environment variables**"：在像 **Maven** 这类**把环境变量纳入其扫描命令**的工具场景下可能需要。**在 job 定义里有对应的 "prepare the environment" 选项。**
- 还需要安装并配置 **SonarQube scanner**（图 12-12，在 **Global Tool Configuration** 屏上配置）。
- 一旦应用装好并运行、Jenkins 插件装好、全局 system 与 tool 配置完成，就可以在 pipeline 中使用 SonarQube 做分析了。**与全书迁移/转换主题一致，先看它在 Freestyle 项目里会怎么用。**

##### 12.2.2 Using SonarQube in a Freestyle Project（p491）

- 在传统 Freestyle job 环境里，我们可能有一个独立的 "**analysis**" job，**首先把 scanner 作为 build step 调用**。插件会提供一些**正式的 build step**，可用于运行**标准 SonarQube scanner** 或 **MSBuild scanner**。其他应用则依赖围绕其特定语法的调用。
- （原书不展开所有选项，因为那不是主要目标；Maven、Gradle 等各类工具的扫描示例可在 SonarQube 网站找到。）
- 一个简单的兜底做法是**执行一个 shell step，直接调用 scanner 可执行文件**。
- **任何 scanner 调用都需要定义一些基本配置值**，让它知道**要处理什么**、以及**如何在 SonarQube 中引用它**。这些值**可以存放在一个文本文件里，并在 Jenkins job 中指向该文件位置**；或者**在某些正式 build step 中，可直接输入到 web job 的字段里**。
- 一个简单的项目配置文件示例：

```
$ cat sonar-project.properties
# Required metadata
sonar.projectKey=workshop-com.demo.pipeline
sonar.projectName=ROAR :: (Workshop) Pipeline Demo
sonar.projectVersion=1.0
# Comma-separated paths to directories with sources (required)
sonar.sources=api/src,dataaccess/src,util/src,web/src
# Language
sonar.language=java
# Encoding of the source files
sonar.sourceEncoding=UTF-8
```

##### 12.2.3 Using SonarQube in a Pipeline Project（p492）

- 若传统 pipeline 里有（或曾有）一个 analysis job，可以把这个想法带过来，在 Jenkins 2 pipeline 中创建一个 **analysis stage**。只需要：**选择 server → 传递适当的环境细节 → 调用 scanner**。
- 好在：**SonarQube 5.2 或更高版本 + SonarQube Scanner 2.8 或更高版本 + 最近版本的 SonarQube plugin** 时，Jenkins pipeline DSL 会简化这个过程：它提供 **`withSonarQubeEnv`** 块——
  - 允许**选择一个全局配置好的 SonarQube server**；
  - 并**把与该 server 全局配置关联的连接细节提供给该块内的操作**。
  - 这简化了**为 scanner 调用准备环境**。

在简单 analysis stage 中使用该块的示例：

```groovy
stage('Analysis') {    
    def scannerLoc = tool 'sq-scanner';
    withSonarQubeEnv('Local SonarQube') {
      sh "${scannerLoc}/bin/sonar-scanner"
    }
  }
```

> [!warning] Using withSonarQubeEnv in Declarative Pipelines（原文疑似漏 `$`）
> 注意上例为 scanner 位置**定义了一个单独的变量**。你可能记得本书其他章节说过：**在 Declarative Pipeline 里不能这样写**。不过可以**缩短语法，把 tool DSL 方法并入 sh 调用**，原书给出：
>
> ```groovy
> sh "{tool 'sq-scanner'}/bin/sonar-scanner"
> ```
>
> 但本书其他地方（及本例 Scripted 版）一致使用 **`${tool ...}`** 形式作 Groovy 插值。此处 `{tool ...}` **疑似漏了 `$`**。笔记按原文保留，**实际使用请以 `${tool 'sq-scanner'}` 为准**。

- 有了 `withSonarQubeEnv` 块，我们可以运行分析并在 SonarQube 应用中拿到结果。但这不是我们在 pipeline 里想做的全部——**我们还希望有办法利用分析结果告诉 pipeline：我们正在分析的代码质量是否好到可以进入下一 stage**。

##### 12.2.4 Leveraging the Outcome of the SonarQube Analysis（p493）

- 历史上，把 SonarQube 分析作为 pipeline 过程一部分的一个挑战是：**获取并利用分析的总体结果**——即用分析结果作为**是否允许代码进入 pipeline 下一部分**的 pass/fail 指示器。
- 多年来实现并使用过若干方案。例如：一个**在 Jenkins job 中运行的 Groovy 脚本**，通过 **REST API 调用**访问 SonarQube server。该自定义脚本：① 从 SonarQube 取得期望的结果值；② 拿它们**与作为 Jenkins job 参数输入的阈值**做比较，判断是否有任何越界；③ 若任何结果超出参数设定的阈值，**让 Jenkins 进程中止后续处理**。
- 现在有**更好的选项**：对 Jenkins–SonarQube 集成，我们可以**在 SonarQube 中设一个 webhook，然后让 Jenkins 等待来自该 webhook 的通知再继续**。

###### Setting up the SonarQube webhook（p493）

1. 用**管理员凭据**登录 SonarQube 应用。
2. 点击 **Administration** 菜单，选择 **Configuration → General Settings**。
3. 向下滚到该列正下方的 **Webhooks** 区段，点击它并填写字段：

| 字段 | 值 |
|---|---|
| **Name** | `jenkins_sonar` |
| **URL** | `<jenkins-url>/sonarqube-webhook/`（**别忘了 URL 末尾的斜杠！**） |

4. 填完后点 **Save** 按钮使 webhook 生效（图 12-13）。

###### Processing the SonarQube webhook in the Jenkins DSL（p494）

- SonarQube plugin 提供了一个 Jenkins DSL 方法用于等待 SonarQube webhook 处理，名为 **`waitForQualityGate`**。
- 该方法**暂停 pipeline 执行**，并**等待先前提交的 SonarQube 分析完成**（依据来自 SonarQube 的 webhook 通知）。
- 该方法**返回在 SonarQube 中应用于该项目的 Quality Gate 的状态**。你可以**检查返回状态**以知道分析是 pass 还是 fail、是否可以继续 pipeline。

Scripted Pipeline 中的实现：

```groovy
def qg = waitForQualityGate();
if (qg.status != 'OK') {
    error "Pipeline aborted due to quality gate failure: ${qg.status}"
}
```

> [!warning] 会暂停 pipeline 的方法必须包 timeout
> **任何时候使用会暂停 pipeline 的方法（如此方法），你都应考虑"该方法永远拿不到输入、或触发它继续的事件永不发生"的后果。** 例如：若你的 SonarQube server 在该方法等待期间挂掉或不可访问怎么办？**你大概不会希望整个 pipeline 被一直挂起，直到问题被发现并修复。**
>
> 解决办法：用 DSL **`timeout`** 块（第 3 章讨论）把代码包起来。语法直接，下面是把 timeout 设为 **5 分钟**的示例：

```groovy
 timeout(time:5, unit:'MINUTES') {
    def qg = waitForQualityGate()
    if (qg.status != 'OK') {
        error "Pipeline aborted due to quality gate failure: ${qg.status}"
    }
 }
```

> [!tip] 放在同一 stage 还是单独 stage？
> 这段代码**可以并入前面调用 scanner 所用的同一个 analysis stage**，也**可以放进它自己独立的 stage**。
> **为等待 Quality Gate 单独设一个 stage，能让你在 Jenkins Stage View 这类界面中轻松判断"到底是哪一块失败"**——是 Quality Gate 失败，还是运行 scanner 失败（图 12-14）。
> 若这对你不重要，那就**纯粹取决于你想把 pipeline stage 做得多细**。

###### Working with SonarQube Integration Directly in Gradle（p496）

- 如本章前面提到，最近 SonarQube 开始**与 Gradle 这类应用提供更直接的集成**。这实际上**消除了运行独立 scanner 应用的需要**——扫描功能被**集成进应用**，成为与之兼容的新操作。
- 示例：用较新版本的 SonarQube 与 Gradle，你只需**引入 SonarQube 插件**，然后在 Gradle build 文件里的 **SonarQube 闭包**中定义项目属性：

```groovy
plugins {
  id "org.sonarqube" version "2.4"
}
description = 'Example of SonarQube Scanner for Gradle Usage'
version = '1.0'
sonarqube {
    properties {
        property 'sonar.projectName', 'ROAR :: (Workshop) Pipeline Demo'
        property 'sonar.projectKey', 'workshop-com.demo.pipeline'
        property 'sonar.projectVersion', '1.0'
        property 'sonar.sources', 'api/src,dataaccess/src,util/src,web/src'
        property 'sonar.language', 'java'
        property 'sonar.sourceEncoding', 'UTF-8'
    }
}
```

- 引入插件还提供了一个新的 **`sonarqube` task**，可**替代 scanner 调用**。因此它可以被加进 pipeline 的 `withSonarQubeEnv` 调用中：

```groovy
stage('Analysis') {
        withSonarQubeEnv('Local SonarQube') {
        sh "/usr/share/gradle/bin/gradle sonarqube"
       }
}
```

> [!warning] 直接 Gradle 集成无法配合等待 Quality Gate
> 虽然这样能跑分析，但**截至本书写作时，它不能配合"等待 Quality Gate"工作**。若你尝试把它与 webhook 及 `waitForQualityGate` 调用结合，会得到类似图 12-15 的错误。
> 网上有一些关于如何绕过的建议，但**似乎还没有能完全解决的**（未来可能改变）。

##### 12.2.5 SonarQube Integration Output with Jenkins（p497）

SonarQube 提供**多种方式**从 Jenkins 输出内部链接到某 Jenkins 项目的分析。最明显的是在 pipeline 或 job 的 **Stage View** 中（图 12-16）：

| 入口位置 | 说明 |
|---|---|
| 左侧菜单中的 **SonarQube** 条目 | 一个链接；旁边有一个**三条曲线的图标/符号** |
| **Build History** 区 #1 运行那一行末尾 | **同一个符号/badge**；点击该 badge 会跳到 SonarQube 应用中同一项目分析页 |
| 项目名下方 **SonarQube Quality Gate** 标签下的 **OK** 按钮 | 到同一位置的另一个链接 |

点击任一链接都会跳到该项目的 SonarQube 分析页（如图 12-17）。

#### 12.3 Code Coverage: Integration with JaCoCo（p498）

> [!tip] 为什么单独讲 JaCoCo
> 通常代码覆盖率分析是**包含在 SonarQube 这类工具里**的。但由于它**本身就可能是一个重要因素**，这里看如何**单独**在 pipeline 中使用一个代码覆盖率应用 **JaCoCo**。即便你不打算用 JaCoCo，这里的集成示例在你纳入其他工具时也可能有用。

##### 12.3.1 About JaCoCo（p498）

- JaCoCo 是 **Java Code Coverage** 的缩写。如其名，该工具的预期用途是**为 Java 源文件提供代码覆盖率信息**——本质上是**你的测试用例在多大程度上 exercise 了你的代码**。它通过**instrumenting（插桩）Java class 文件**来做到这一点。

JaCoCo 可提供若干覆盖率方面的信息：

| 方面 | 说明 |
|---|---|
| **Instruction coverage** | 关于**多少代码被执行过**的基本信息 |
| **Branch coverage** | 对 `if` 与 `switch` 语句，**考察所有可能的分支**，算出**已执行与遗漏的分支数** |
| **Cyclomatic complexity** | 定义为**能够生成通过一个方法的所有可能路径所需的最小路径数**；基本上，这可以提示**完整覆盖一段代码所需的单元测试数量** |

> [!info] 建议复习原书图表：第 499 页 - 图 12-18 / 12-19
> 图 12-18 是某个 class 中**遗漏的 instructions 与 branches 的摘要**；图 12-19 是下钻到源码后的更详细摘要。核心结论：**完全覆盖的行显示为绿色，部分覆盖的行为黄色，尚未被执行的行为红色**；**菱形表示决策点**——绿色=所有分支都执行过，黄色=部分分支执行过，红色=没有任何分支执行过。

##### 12.3.2 Integrating JaCoCo with the Pipeline（p499）

- 要使用 JaCoCo：应用必须可用，且 Jenkins 必须安装 **JaCoCo plugin**（这假设你是**独立于 SonarQube 这类代码分析应用**使用 JaCoCo）。
- 与其他应用不同，**JaCoCo 在 Jenkins 中不需要任何全局配置**。相反，在**传统 Jenkins 模型**中它是作为一个 **post-build action** 提供的（图 12-20）。

该区段的字段允许配置代码覆盖率分析的各个方面：

| 字段组 | 说明 |
|---|---|
| 路径 | 定义 JaCoCo 需要访问的各种类型文件的位置，**相对于 Jenkins workspace** |
| **Inclusions / Exclusions** | 允许**把某些 class 文件排除在插桩之外**（回想 JaCoCo 是通过插桩 class 文件工作的） |
| 底部数字字段 | 允许**设置覆盖率阈值**；**若底部 checkbox 被勾选，这告诉 Jenkins 根据阈值是否被满足来更新构建状态** |

- 转成 pipeline 代码**最容易的方式是用 Snippet Generator**。事实上，如图 12-21 所示，**"jacoco" step 在 Snippet Generator 里的表单与传统 Jenkins job 里的表单惊人地相似**。
- 按传统 Jenkins job 的 JaCoCo 配置填好表单并按下生成 Groovy 脚本代码的按钮，得到如下 pipeline 代码：

```groovy
jacoco classPattern: '**/classes/main/com/demo/util,
 **/classes/main/com/demo/dao', exclusionPattern: '**/*Test*.class',
 sourcePattern: '**/src/main/java/com/demo/util,
 **/src/main/java/com/demo/dao'
```

> [!warning] 原书折行
> 上面 `classPattern` 与 `sourcePattern` 的值在原书中因版面被折断到下一行；实际每个 pattern 是一个连续的字符串（两条路径以逗号分隔）。

- 随后可把它放进 pipeline 的一个 stage 块里。**最常见的是直接加到做分析功能的那个 stage 中。**

##### 12.3.3 JaCoCo Output Integration with Jenkins（p501）

一旦你成功跑完一次 JaCoCo 分析，**Jenkins 会往该 job 的输出页（Stage View）添加两样东西**：

1. 一个**显示代码覆盖率随时间趋势的大图**；
2. 左侧菜单中多出一个 **Coverage Trend** 菜单项，点击它会弹出类似的覆盖率趋势图（图 12-22）。

- 点击任一图都可进一步下钻到代码覆盖率细节：**按 packages → 最终到 files 与 methods**。图 12-23、12-24、12-25 是进一步下钻的示例。

##### Summary（p502）

- 本章覆盖了两个代码分析工具 **SonarQube** 与 **JaCoCo** 集成进 Jenkins pipeline 的内容。**在你的 pipeline 中拥有一个 analysis stage，对确保良好代码质量、以及衡量代码是否适合继续走向生产，是至关重要的。**
- 先看 SonarQube：如何通过**扫描源码**为我们生成**多种多样的度量**；也看到如何用 **Quality Gates** 设置代码通过分析所必须满足的阈值。
- 然后看 JaCoCo 的能力，以及如何利用它得到"我们的测试用例对代码覆盖得有多好"的分析。**JaCoCo 与 Jenkins 输出有显著的集成**，允许我们**下钻穿过 modules 与 methods 的各层**以拿到所需细节。
- 当然还有其他工具你可能想用来**替代**或**补充** SonarQube 与 JaCoCo。除选择工具外，**同样重要的是花时间去调优每个工具**——检查对你的团队重要的特定条件，并为"你愿意（或不愿意）接受什么"设定阈值。这将确保 pipeline 的 analysis stage 能真正做到你想让它做的事。
- 下一章看另一个在 pipeline 中用途广泛的工具——**通过 Artifactory 做制品管理**。

---

### 第 13 章 Integrating Artifact Management（p505）

> [!abstract] 本章主线
> 许多 pipeline 的多个 stage 都依赖与制品仓库打交道：既**发布 pipeline 中创建的制品版本**，也**取回特定版本供 pipeline 使用**。本章考察如何使用最流行的制品管理器之一 **JFrog Artifactory**：
>
> 1. 如何把既有 Freestyle 项目的功能**迁移到 pipeline-as-code**；
> 2. 如何做一些**需要额外设置的常见任务**；
> 3. 在 **Declarative Pipeline** 中使用 Artifactory 集成时会遇到的**挑战**；
> 4. 最后快速看**归档制品与记录 fingerprint**（跟踪哪些制品与哪些构建关联）的 pipeline step。

#### 13.1 Publishing and Retrieving Artifacts（p505）

- 到目前为止示例 pipeline 中大多数技术的理由都很明显，但**使用制品仓库的理由似乎不总是那么明显**。因此在深入集成之前，值得先说明**值得投入去在 pipeline 中使用它的收益**。
- 正如一个结构良好的 pipeline 应该有**管理源码**的设施，**也应该有管理二进制制品与其他生成交付物的设施**。这类制品管理**并不总是 pipeline 的标配**；但在最初未包含的情况下，**当 pipeline 的范围扩大时，它的用途与对它的需求必然会很快显现出来**。

使用制品版本化与管理工具的关键技术与业务驱动因素：

| # | 驱动因素 |
|---|---|
| 1 | **避免每次需要制品时都从可能不稳定或正在变化的源码重建** |
| 2 | **提供制品的一个带版本的副本**（且已通过一定程度的测试），**让每个人都知道自己拿到的是什么** |
| 3 | **存储并版本化多个版本**，允许不同消费者使用不同版本（如 current、last release 等） |
| 4 | **与 CI server（如 Jenkins）集成**，从而**若构建干净，制品可自动发布进仓库**（**可选地带关于生成它的构建的元数据**） |
| 5 | **允许 virtual repositories** 聚合多个知名或内部仓库，**简化制品的搜索与订购** |

- 虽然有多种制品仓库管理工具可用，这里聚焦 **Artifactory**，因为它是最常用的之一。Artifactory 提供 **Community Edition** 与 **Pro Edition**。延续第 10 章示例 pipeline 的模型——我们面向的是**最基础的开源 pipeline**——因此这里聚焦**免费的 Community Edition**。Pro Edition 可能有额外功能使某些任务更容易完成，但**这里做的大部分应可轻松迁移**。

#### 13.2 Setup and Global Configuration（p506）

- 如同任何其他应用，需要：① 一个**已启动运行、且 Jenkins 可访问**的应用实例；② 安装**最近版本的 Artifactory plugin**——**任何相当现代的版本都内置了 pipeline 支持**。

> [!tip] 如何确认插件有 pipeline 支持
> 可以在 GitHub 上的 **Plugin Compatibility with Pipeline** 页面搜索 Artifactory，看到**自插件版本 2.5.0 起就有了 step 兼容性**。因此**只要安装了至少该版本的插件，就应该能用所需的基础功能**。

- 接下来确保在 Jenkins 里完成 Artifactory server 的全局配置，在 **Configure System** 页面完成。

> [!note] 记不住去哪个页面？
> **把 "system" 想成类似 "server"**；所以配置 Artifactory **server** 是在 **Configure System** 区域。（图 13-1 是配置示例。）

- Artifactory 在 Jenkins 中安装并配置好后，就可以在单个 Jenkins job 或 pipeline 中使用。**pipeline 中的 Artifactory 集成在 Scripted Pipeline 中最容易做。**

#### 13.3 Using Artifactory in a Scripted Pipeline（p507）

- 在使用 Artifactory 的**传统 Jenkins web 模型**里，有多个区域要配置（因此有多个表单要填）。通常我们会先定义：
  - **deployment server**：在 Artifactory 中的何处**发布**我们产出的制品；
  - **resolution server**：在 Artifactory 中的何处**解析（查找）依赖**。
- 在传统 web 界面里，通过**在 Build Environment 区段选择 Artifactory 集成的某个选项**来配置这些元素。可选的有 **Ivy、Maven、Gradle** 等。这里聚焦 **Gradle 示例**（示例 pipeline 用的就是它），但这应能较容易地翻译到其他可用集成类型。
- 图 13-2 展示了选中 **Gradle-Artifactory Integration** 选项；这进而会调出 **Artifactory Configuration** 区段，含 deployment server 与 resolution server 的相关表单。

**翻译到 pipeline 环境的思路**：

1. **定义一些值**指向我们想要的 server 与 repositories；
2. 另外，**根据集成类型不同，我们有代表 "Artifactory + 构建应用" 组合功能的特定对象**。这些"**compound**"对象让我们**能通过直接调用，用构建应用来调用 Artifactory 功能**。

具体步骤：

```groovy
   def server = Artifactory.server "<name>"
```

- 意图是**引用我们在配置中为 server 提供的全局名字**，类似于我们为其他应用所用的 `tool` DSL step。匹配示例 pipeline 中 Freestyle job 里配置为 "Local Artifactory" 的 server：

```groovy
 def server = Artifactory.server "Local Artifactory"
```

- 接着创建**代表 Artifactory 与构建应用预定义集成的对象实例**，同时可把它指向该应用已安装的版本：

```groovy
def artifactoryGradle = Artifactory.newGradleBuild()
artifactoryGradle.tool = "<Gradle tool name in Jenkins>"
```

从传统 pipeline 示例改造得到：

```groovy
def artifactoryGradle = Artifactory.newGradleBuild()
artifactoryGradle.tool = "gradle3"
```

- 此时可以实例化（选择）我们的 **deployment repository** 和/或 **resolver repository**：

```groovy
artifactoryGradle.deployer repo:'libs-snapshot-local', server:server
artifactoryGradle.resolver repo:'libs-release', server:server
```

> [!note] `server:server` 是什么？
> 这里的 `server:server` 实际上是**一个参数与一个值**：**参数名是 `server:`**，传入的值是前面 `def server...` 定义的 **server 实例对象**。

> [!info] Accessing Artifactory Instances Outside of Jenkins（p509）
> 也可以访问**未在 Jenkins 中定义**的 Artifactory 实例：通过为 Artifactory 对象的 **`newServer`** 属性指定 URL 与访问方法。
>
> ```groovy
> def server = Artifactory.newServer url: 
> <url to external server>, username: <username>, 
> password <password>
> ```
>
> 另外，若你在 Jenkins 里已有能访问该外部 Artifactory 实例的凭据，可以在这个调用里使用它们作为 username 与 password：
>
> ```groovy
> def server = Artifactory.newServer url: 
> <url to external server>, 
> credentialsId:<id of credentials to use>
> ```
>
> **原文疑似笔误**：第一个示例写作 `password <password>`（**缺少冒号**），笔记按原文保留，实际应为 `password: <password>`。

###### More Details 选项 → pipeline 代码（p509）

除 server 与 repositories 的基础配置外，传统 Jenkins 界面还包含**大量** Artifactory 集成选项（图 13-3 是 job 的 More Details 区段中这些选项的第一部分）。若你用 Artifactory，多数选项应该已经很熟悉，因此原书不逐条展开，只列若干示例及在 pipeline 脚本中设置它们的代码。在 More Details 区段中，我们可以：

- **告诉 Jenkins Gradle 是否已经包含 Artifactory 插件**：

```groovy
artifactoryGradle.usesPlugin = true | false
```

- **设置选项以捕获构建信息**：① 定义一个实例变量持有 Artifactory **buildInfo** 对象；② 把 **buildInfo 的环境捕获开关设为 true**：

```groovy
def buildInfo = Artifactory.newBuildInfo(),
buildInfo.env.capture = true | false
```

- **设置 deploy/publish 选项**：① 设置一个标志指示是否部署 Maven descriptors；② 定义任何要从部署到 Artifactory 中排除的 pattern：

```groovy
artifactoryGradle.deployer.deployMavenDescriptors = true | false
artifactoryGradle.deployer.artifactDeploymentPatterns.addExclude(
  "<file pattern>")
```

- 设好适当选项后，就可以调用该对象**真正干活**，例如运行 Gradle build 并发布结果。先像对 Gradle 那样调用 `artifactoryGradle` 对象：

```groovy
artifactoryGradle.run rootDir: "/", buildFile: 'build.gradle', 
tasks: ...
```

然后发布 build info：

```groovy
server.publishBuildInfo buildInfo
```

- 对其他构建工具（如 Maven）与 Artifactory 可采取类似做法：例如不是通过 `newGradleBuild()` 创建的 `artifactoryGradle` 对象，而是这样定义 `artifactoryMaven` 对象：

```groovy
def artifactoryMaven = Artifactory.newMavenBuild()
```

然后基于刚创建的对象设置 Artifactory/Maven 集成的选项。例如**添加一个同时 include 某些文件并 exclude 其他文件的配置项**：

```groovy
artifactoryMaven.deployer.artifactDeploymentPatterns.addInclude(
  "<paths to include>").addExclude("<paths to exclude>")
```

这与我们在 Freestyle 项目中定义 pattern 的方式类似（图 13-4）。也可以这样关闭部署：

```groovy
artifactoryMaven.deployArtifacts = false
```

#### 13.4 Performing Other Tasks（p512）

一旦 pipeline 里搭好了 Artifactory 基础集成，很可能还有其他你需要或想做的操作，如**上传/下载特定文件、晋级构建**等。

##### 13.4.1 Downloading Specific Files to Specific Locations（p512）

- 要下载特定文件，你**在一个外部文件中创建一个 specification**。例如一个 **JSON 文件**，列出要下载哪些文件以及下载后放到哪里：

```groovy
def downloadInfo = """ {
      "files": [
                   {
                     "pattern": 
"<artifactory repo name>/<file-structure-to-download-within-repo>",
                     "target": "<location to download into>"
                   }
    ]
}"""
```

- 然后通过在 server 对象上调用 **download 方法**触发下载：

```groovy
server.download(<file>)
```

##### 13.4.2 Uploading Specific Files to Specific Locations（p513）

上传与下载几乎相同：在一个外部文件中创建 specification，然后用该文件在 server 上调用一个 **upload 方法**。示例文件内容：

```groovy
def uploadInfo = """ {
       "files": [
                   {
                      "pattern": "<file-structure-to-upload>",
                      "target": 
"<artifactory repo name>/<location-in-repository-to-upload-into>"
                    }
    ]
}"""
```

##### 13.4.3 Setting Build Retention Policies（p513）

设置构建保留策略是通过与 **buildInfo** 对象相关的属性完成的。首先必须如前所述定义一个 buildInfo 对象：

```groovy
def buildInfo = Artifactory.newBuildInfo()
```

然后可以设置适当属性，既可作为独立语句，也可像下面这样合并形式：

```groovy
buildInfo.retention maxBuilds: 3, maxDays, 5
```

> [!warning] 原文疑似笔误
> 上例写作 **`maxDays, 5`**（**缺少冒号**），笔记按原文保留；实际应为 **`maxDays: 5`**。

##### 13.4.4 Build Promotion（p513）

在 Artifactory 中**在仓库之间晋级构建**需要定义一个 **promotionConfig** 对象，然后晋级该对象。示例：

```groovy
def promotionConfig = [
          // Required
        'buildName' : buildInfo.<name>,
        'buildNumber' : buildInfo.<number>,
        'targetRepo' : '<target repository>'
    
          // Optional
        'comment'    :  '<message>'
        'sourceRepo'  :  '<source repository>'
        'status'  : '<status label>',
        'includeDependencies' :  <true | false>,
        'copy' : <true | false>,
        'failFast'  : <true | false>
]
```

- **`failFast`** 指**操作是否在遇到第一个错误时停止**，**默认为 true**。
- 定义好之后，晋级只需在 server 对象上调用 **promote 方法**：

```groovy
server.promote  promotionConfig
```

#### 13.5 Integration with a Declarative Pipeline（p514）

> [!warning] 核心冲突
> 如前所述，**pipeline 中的 Artifactory 集成目前依赖于"定义对象实例"的能力**（指向 server、集成对象等）。而**在用声明式语法创建的 pipeline 中，这类声明是不允许的**，直接在 pipeline 中使用会导致错误。

那么如何在 Declarative Pipeline 中使用 Artifactory 集成？有几种选项：

| 选项 |
|---|
| 把代码放进 Declarative Pipeline 的 **`script` 块** |
| 把代码放在更大的 **pipeline 块之外** |
| 创建一个**共享库**来处理 Artifactory 交互 |

- 前两个选项详见第 7 章。**虽然可行，但这些都有取舍——尤其如果你打算通过 Blue Ocean 界面管理 pipeline。** 支持最后一个选项的共享库开发细节见第 6 章。

> [!tip] 关注插件演进
> **未来某个时点 JFrog 或其他人可能会开发插件，为 Artifactory 与 Declarative Pipeline 的集成提供更直接的支持。** 若当前状况对你构成挑战，可以**定期检查插件的更新版本**是否提供了更好的直接支持。

#### 13.6 Artifactory Integration with Jenkins Output（p514）

- Artifactory 在 Jenkins **Stage View** 页面上通过一个 **"badge"（图标）提供到其应用的快捷方式**。在 **Build History** 区，**使用过 Artifactory 的那次运行所在行的末尾**，你会看到一个小 badge——**看起来像一个圆下面有一横**（图 13-5）。这是对**该构建**的 Artifactory 直链。
- 点进去会到达 Artifactory 中**所选构建的特定信息页**（图 13-6）。
- 注意：**若你也开启了 build promotion，还会有第二个 badge**。

#### 13.7 Archiving Artifacts and Fingerprinting（p515）

作为制品管理讨论的最后一部分，看 Jenkins 为**归档制品**与"**fingerprinting**"（**一种跟踪哪些制品与哪些构建关联的方式**）提供的支持，以及如何在 pipeline 代码中完成。

- Jenkins 中**大多数构建都会产出制品**——构建过程中各操作产生的最终对象（通常是二进制的）。在多次构建过程中会产出**许多不同版本的制品**。
- 正如 Jenkins 记录过去构建的**输入、环境、输出与其他特征**，它**也能存储与每次构建关联的制品**。这就是我们所说的**归档一次构建的制品**。
- 随着构建产出越来越多制品，**回看 job 与构建以确定哪个版本的制品与哪个 job、以及那些 job 的哪次运行相关联，会变得很困难**。幸运的是 Jenkins 提供了另一种跟踪该信息的机制：**fingerprinting**。

> [!note] fingerprinting 的本质
> 你可以把 fingerprinting 理解为**在制品版本与 job/运行之间提供一种交叉引用**。若开启 fingerprinting，**Jenkins 会为一次构建运行产出的每个制品计算 MD5 checksum，并记录该 checksum 与构建数据**。数据存储后，你之后**可以查到该制品并立即找出它与哪些 job 和构建相关联**。

> [!info] 与之对应的：测试结果聚合
> **制品存储与 fingerprinting 功能的一个对应物是收集与存储测试结果。** 即便有 Stage View 与 Blue Ocean 这样的创新，**翻日志找测试结果仍可能很乏味**。多数构建应用或 test runner 都能在自己的目录里产出某种格式的测试结果输出，但你仍需去取。
> Jenkins 提供了一种**为一次运行聚合测试结果**的方法：**对 Java，有围绕 JUnit 的捆绑功能**来收集这些；**对其他工具，若 test runner 能输出 JUnit 风格的 XML 报告，很可能有插件可做同类聚合**。

示例：在一个简单 Declarative Pipeline 中使用这些功能（用 **Gradle** 作为构建工具与 test runner，并在脚本的 **`post`** 区段处理制品记录、测试结果与 fingerprinting）：

```groovy
pipeline {
    agent any
    stages {
      stage ('Source') {
        steps {
          git branch: 'test', url:
            'git@diyvb2:/home/git/repositories/gradle-greetings.git'
        }
      }
      stage('Build and Test') {
        steps {
          sh "${tool 'gradle4'}/bin/gradle build"
        }
      }
    }
    post {
        always {
            archiveArtifacts artifacts: 'build/libs/**/*.jar',
              fingerprint: true
            junit 'build/test-results/**/*.xml'
        }
    }
}
```

几点提醒：

- **不需要显式告诉 Gradle 执行 test task**，因为我们在 Gradle build 文件里用了 **Java plugin**；它明白：既然我们在标准测试目录结构里有文件，就应该把它们作为 build 的一部分执行。
- **Declarative Pipeline 的 `post` 区段在每次构建末尾执行，无论构建是否成功。**
- `post` 区段里的 **`always`** 子句被称为**条件（conditional）**。顾名思义，该条件确保**闭包内的代码总会被执行，无论构建的最终状态如何**。（其他条件允许只在构建 **changed**、**success** 等情况下执行闭包内的代码。）

| step | 说明 |
|---|---|
| **`archiveArtifacts`** | **以你想归档的制品路径作为默认参数**。若这不是唯一参数，则需要**指定 `artifacts` 作为参数名**。与 Jenkins 中其他路径一样，**可用 `**` Ant 风格语法包含给定路径下的子树**。可选地把 **`fingerprint` 参数设为 `true`** 以启用 fingerprinting |
| **`junit`** | 归档 **JUnit 格式**的测试结果。**`testResults`**（默认参数）是生成的报告的路径。本例中 Gradle 的测试结果存放在 Gradle 项目空间的 **`build/test-results`** 子树下 |

> [!info] 建议复习原书图表：第 518-519 页 - 图 13-7 / 13-8 / 13-9
> 运行带这些 step 的 pipeline 后的 Stage View 输出。核心结论：除最新制品信息外，还会多出 ① 主运行框里一个**小圆形图标**表示已归档制品；② **悬停弹出的描述框**（**点击框里制品名可真正下载**）；③ 一个 **Latest Test Result 链接**可下钻到每个测试的详情。

- 若进入某次运行的输出页，还能看到 archive 与 Test Result 元素（图 13-9）。
- 图 13-9 中还有一点相关：**左侧菜单里有一个 "See Fingerprints" 菜单项**。点击它会带你到关于该制品的一些基本信息，**包括它源自哪次构建、以及它的"年龄"**（图 13-10）。

> [!tip] Artifact Names
> 虽然这里看的是一个非常简单的示例，但**更有用的制品命名模型可能在归档名里包含语义化版本号**（如果你希望版本从名字就能看出）。

- 点击 "more details" 链接会到另一个屏幕（图 13-11），含**该制品在何处被使用过**的更多信息。

> [!note] Fingerprints and MD5
> - 你可能注意到图 13-11 右侧有一个叫 **"MD5"** 的字段。这是 Jenkins 用来**唯一指代该制品的 checksum**（即"fingerprint"），用于跟踪其信息。**fingerprint 让 Jenkins 能存储关于该制品的信息，而不必再保存一份制品副本。**
> - **Fingerprint 存储在 Jenkins home 目录下的一个 `fingerprints` 目录里。** 在该目录中，**MD5 值按实际 checksum 的前几个字符组成的目录层级存放**（图 13-12）。那些目录中的文件包含**关于源构建、哪些其他构建使用了该制品等**信息。
> - 对文件 fingerprint 的访问**也可从 Jenkins 的其他区域获得，例如 dashboard**（图 13-13）。选择该菜单项会弹出另一个屏幕，你可以**浏览到文件系统可访问的任一制品副本，然后选 Check 来检查它的 fingerprint**（图 13-14）。
> - 妙处在于：**由于 Jenkins 存储了它为所有制品计算的 MD5 checksum，它可以简单地为你指向的任何文件计算 MD5 checksum；若它与 Jenkins 正在跟踪的任一制品的 fingerprint 匹配，就提供该制品的信息**（形式类似图 13-11）。

##### Summary（p521）

- 本章看了如何通过当今最常用的制品管理应用之一 **Artifactory** 把制品管理集成进 pipeline。这只是 Jenkins pipeline 可用的多种制品管理方案之一。**目前 Artifactory 只能在 pipeline-as-code 的脚本式形式中直接使用。**

一般地，Artifactory 与 Jenkins 2 pipeline 集成的步骤可总结为：

1. 确保有一个 Artifactory 实例可用且工作正常。
2. 确保 Jenkins 安装了 Artifactory plugin，并且（**通过 Configure System**）全局配置了 Artifactory 实例。**同时建立任何需要的凭据。**
3. 创建适当的 pipeline 脚本。
4. 在脚本中**定义一个 server 实例**，指向你在全局配置中给该 Artifactory 实例起的名字。
5. **定义一个代表"构建应用与 Artifactory 集成"的对象实例**（前面章节中是 `artifactoryGradle` 与 `artifactoryMaven` 对象）。
6. **设置该集成对象的基础属性**，如你所用工具在 Jenkins 中的名字（来自全局配置）、以及 **deployment 与 resolver repositories**。
7. **在该集成对象上设置任何额外选项作为属性**——从简单的 Boolean 设置到要 include/exclude 的文件 pattern 都有可能。
8. **通过在集成对象或 server 对象上调用方法来运行 Artifactory 操作。**
9. 为任何其他操作（如上传/下载文件或构建晋级）定义 pipeline 代码。

- Artifactory 还有大量其他功能可用，但这里的目标只是探索**让它在 pipeline 环境中工作起来的基础**。其含义是：**这些操作将在 pipeline 的适当 stage 中完成。**
- 此外，我们看了如何用 Jenkins **记录构建期间产出的制品、聚合测试结果、以及创建文件 "fingerprints"**。Fingerprinting 是一种**通过计算 checksum 并存储它，来记录制品源自何处、以及什么在使用它**的方式。之后，**可以对任何地方的任何制品运行该 checksum 过程，若它与 Jenkins 中存储的某个 checksum fingerprint 匹配，Jenkins 就能提供关于它的相关信息。**
- 希望本章提供了足够的示例与信息让你上手 Artifactory、制品与 pipeline。**这些信息具有代表性，但并不完整。** 关于所有选项以及如何让集成工作的完整细节，请查阅 **JFrog Artifactory 网站**——那里有专门针对"如何用 Jenkins pipeline 做这些（以及更多）"的信息（**在当前系统能力范围内**）。
- 下一章继续集成讨论，特别是**如何通过与 Docker 集成在 Jenkins 2 中使用容器**。

---

### 第 14 章 Integrating Containers（p525）

> [!abstract] 本章主线
> **Docker 如今构成许多 pipeline 的关键组成部分。** 容器提供的**易用性、灵活性与隔离性**，让我们能**以精确的可重复性创建定制、特定的处理环境**。本章看 Docker 与 Jenkins 2 配合使用的不同方式。

> [!tip] Prerequisite Knowledge
> 本章**假设你熟悉独立于 Jenkins 之外的 Docker 基本概念与使用**。若不是，继续之前查阅广泛可得的 Docker 在线培训材料与文档会有帮助。

对 Jenkins 2，把 Docker 纳入 pipeline 本质上有**四种选项**：

| # | 选项 |
|---|---|
| 1 | 配置为 "**cloud**"，作为独立的 Jenkins agent |
| 2 | 作为**为 Declarative Pipeline 动态创建**的 agent |
| 3 | 通过**特殊的 DSL `docker` 全局变量及其关联方法** |
| 4 | **直接在脚本中通过 DSL shell 调用（`sh`）** |

#### 14.1 Configured as a Cloud（p525）

> [!abstract] 思路
> **定义一个或多个 Jenkins 可用作 agent 的 Docker 镜像。** 这是用来启动 agent 的 "cloud" 环境。**pipeline 运行时，可以引用该 cloud 设置并启动这些镜像的实例作为 agent。这些 agent 随后可用于运行各个 stage 与 step。pipeline 结束后，Jenkins 会停止并移除运行那些镜像的容器，从而移除这些 agent。**

该选项可用的前提：

- **必须安装 Docker plugin**（注意：这**不同于**本章后面会讲的 **Docker Pipeline plugin**）。
- **你在此提供的任何 Docker 镜像都必须能作为 "standalone agent" 运作**——即**它像 node 一样被设置好**（稍后详谈其要求）。
- 首先，如同 Jenkins 中一切主要功能，有一些**全局配置**要做。

##### 14.1.1 Global Configuration（p526）

- 安装 **Docker plugin**（或其他 cloud 插件，如 **Amazon EC2**）后，**Configure System** 屏幕会新增一个 **Cloud** 区段。点击 "**Add a new cloud**" 按钮后可选择 **Docker**，然后会呈现一个新的配置区段（图 14-1 是填了部分字段的示例）。

| 字段 | 说明 |
|---|---|
| **Name** | 只是用来指代该 cloud 的一个名字 |
| **Docker URL** | 指一种访问 **Docker Remote API** 的方式。**默认情况下它大概未启用，你需要启用它以便 Jenkins 访问** |
| **Docker API Version** | **只在想要非默认版本时才需要提供值** |
| **Credentials** | 如需则提供一组凭据 |
| read / connection timeouts | 可选提供 |
| **Container Cap** | 若你想**限制该 Docker 系统可运行的容器数量**。注意：**这也包括并非由 Jenkins 启动的容器**。**默认 100** |

启用 Docker Remote API 的步骤（原书给出的"希望对多数读者有效"的简单做法）：

1. 看你会为 Docker 的 **`-H` 选项**（"host list" 选项）提供的参数。最常见的形式是 **`tcp://<ip-addr>:<docker-port>`** 与 **`unix:///var/run/docker.sock`**。
2. 把这些参数加进你的 **Docker 启动文件**。若在 Linux 系统上，你第一反应可能是加到 `/etc/init/docker.conf`——但当你**在该文件中查找启动选项**时，通常会看到一行形如 `# modify these in /etc/default/$UPSTART_JOB (/etc/default/docker)`。
3. 假设上句成立，在 **`/etc/default/docker`** 里加一行（这里为简单起见，我们在本地系统上运行 Docker，因此可以使用 `0.0.0.0` IP 地址；若不是这种情况，就用你托管 Docker 的远程系统的 IP 地址）：

```
DOCKER_OPTS='-H tcp://0.0.0.0:4243 -H unix:///var/run/docker.sock'
```

4. 更新文件后，需要**重启 Docker 服务**，并**视你的系统情况可能还要 reload daemon**。

- Remote API 启用后，就可以在 Jenkins 全局 Docker cloud 配置里配置到它的连接：把 **Docker URL** 字段填为**你提供给 Docker 的同一个 `tcp...` 值**，即 **`tcp://#.#.#.#:4243`**。可选地，你也可以用 **`unix:///var/run/docker.sock`** 设置。
- API 连接设好后，**建议点击 "Test Connection" 按钮测试连接**。若一切正常，你应该看到**内联显示 Docker 版本与 API 版本的文本**（类似图 14-2）。
- 基础 Docker 配置工作后，就可以**指定该 cloud 可用来作为 agent 运行的镜像**：点击 "**Add Docker Template**" 按钮并选择 **Docker Template**（下一节讨论更多设置细节）。

###### Docker Overview Section（p528）

- 有了 Docker plugin 集成，**Manage Jenkins** 下会新增一个 **Docker** 条目（图 14-3）。
- 点击它可看到**为这个实例供应的 Docker "servers" 列表**（图 14-4）。
- 下钻到某个特定 server 可看到**该 server 上当前正在运行的容器**，以及**这些容器源自哪个镜像**等信息（图 14-5）。

##### 14.1.2 Using Docker Images as Agents（p529）

- 一个 Docker 镜像能被用作 agent 的**基本要求是：它必须能像 standalone agent 一样运行**。通常这意味着它上面**安装了基础应用，如 Java 与 SSH**。
- 如 Docker plugin 页面所讨论，**根据 agent 被启动的方式不同，可能有不同的基础镜像是合适的**。
- Jenkins wiki 按所选启动方式概述了 Docker 镜像的先决条件如下：

Jenkins wiki 按所选启动方式概述的先决条件：

| 启动方式 | 先决条件 / 说明 |
|---|---|
| **Launch via SSH** | 必须有 **sshd server** 与 **JDK** 已安装。可用 **`jenkins/ssh-slave`** 作为定制镜像的基础。**基于 Jenkins master 实例唯一身份的 SSH key 可在容器启动时注入**，所以**只要你使用标准的 openssl sshd，就不需要设置凭据**。为向后兼容、或若你的 Docker 镜像里打包了非标准 sshd，你也有**提供手工配置的 SSH 凭据**的选项 |
| **Launch via JNLP** | 必须有 **JDK** 已安装。可用 **`jenkins/jnlp-slave`** 作为定制镜像的基础。**Jenkins master URL 必须能从该容器访问。** 容器会**自动用 agent 的名字与 secret 配置好**，因此**无需为它做特殊配置** |
| **Launch attached** | 必须有 **JDK** 已安装。可用 **`jenkins/slave`** 作为定制镜像的基础。（**截至本书写作时，该模式是实验性的**） |

- 可见有若干 **starter image** 可用于创建你自己的定制镜像。要创建定制镜像，可以先创建一个 **Dockerfile**，用 **`FROM`** 语句指向主 Docker Hub 上期望的 starter image，然后用 **`RUN`** 或 **`COPY`** 命令添加其他部分。例如，下面清单是基于 `ssh-slave` 镜像、但加入了 Gradle 的 Dockerfile 内容：

```dockerfile
FROM jenkinsci/ssh-slave
RUN apt-get -y update && apt-get -y install gradle
RUN echo 2 | update-alternatives --config java
```

- 该文件大部分自解释：从基础镜像开始，然后 update 并安装 Gradle。（**注意这是 Gradle 的默认版本，可能比当前版本旧很多。**）

> [!warning] 最后一行为什么要 `update-alternatives`
> 对这类 **SSH 启动的节点**，到 Docker 容器的连接依赖 **SSH Slaves plugin**。该插件做的事情之一是**连接到容器并检查其上的 Java 版本**，以确认它与需要使用的 Jenkins JAR 兼容。**若找不到兼容版本，它会尝试安装一个。**
>
> 基础镜像里安装了若干 Java 版本。不幸的是，**默认值对多数 Jenkins 版本而言是一个旧的 level（截至写作时）**。所以当 Jenkins 检查时，它**检测到那个较旧的版本，并尝试从 Oracle 安装一个新版本**。而不幸的是，**Oracle 的安装需要用户名和密码（这些都不可用），所以启动失败**。
>
> **基础镜像包含一个兼容的较新 JDK。我们文件的最后一行就是选择那个版本。** 诚然这不甚优雅，也有其他处理方式，但对我们的示例目的够用了。

> [!note] 镜像的存放与下一步
> 这里的思路是：我们**创建供 cloud 实例化为 agent 来跑 job 的镜像**。若你用的是修改过的镜像（带自己的 Dockerfile），那么你会**构建该镜像并把它 push 到你有权访问的一个 Docker registry**。本例假设我们的镜像在**公共 Docker registry** 里。
> 该过程的下一步是**定义 "template"，以便 cloud 能使用我们的配置**。

> [!info] No Entrypoint?（p531）
> 你可能注意到上面的 Dockerfile 清单**没有指定 `ENTRYPOINT`**。**默认情况下，通过 SSH 启动时，Jenkins 会发送 `/usr/sbin/sshd -D` 命令**，所以我们**不必指定单独的 entrypoint**。（**该具体命令可在 Container Settings 区段中被覆盖**，如果需要。）

###### Setting up a Docker cloud template—basic options（p531）

Jenkins 与 Docker 已配置为通过 Docker 的 **REST API** 互通、且 cloud 的镜像已就绪后，接下来需要**定义 cloud 全局配置中的那个区段**：告诉它**用哪个镜像**，并提供**任何需要的选项与访问方法**。这份配置通过**添加一个 template** 完成。

在 Configure System 屏幕的 Cloud 区段，点 **Add Docker Template** 按钮，然后点 "Docker Template" 弹窗。随后会呈现一组待填的 template 选项。

| 字段 | 说明 |
|---|---|
| **Docker Image** | 第一个要填的字段。应该是你希望被拉起为 agent 的镜像。若你创建了定制 Docker 镜像并 push 到 Docker Hub，就填该镜像的名字 |
| **Labels** | **对 pipeline 用法，你必须在此填一些文本。** 这段文本就是你在 pipeline 的 **agent 定义**里包含的内容，使你的 pipeline 能**基于该 template 区段定义的镜像选择容器**。例如若你在 Labels 字段填 `docker-cloud-gradle`，就可以用该 label 选择由该镜像创建的 Docker agent（假设声明式语法）： |

```groovy
pipeline {
    agent { 
       label 'docker-cloud-gradle'
    }
    stages {
```

- 接下来要确保**启动方式被设置**（**截至写作时只有 SSH 选项是 production-ready 的**），并且**选择了适当的凭据并已就位**。凭据应为 "**SSH Username with private key**"（见下面说明）。
- 此处可见的**附加设置**，除你有特定需要改动外，**直接取默认值即可**。
- 对于 **SSH 启动方式**，你还需要**通过 "Container settings..." 区段里的 Environment 选项传入公钥**。

> [!note] Credentials for SSH Docker Agent Images（p532）
> 为 SSH Docker Agent 选择凭据时，具体用哪些项可能有点令人困惑。几条准则：
>
> - 使用 "**SSH Username with private key**" 凭据。
> - **多数基于基础镜像的 SSH 镜像会在 agent 上创建一个 `jenkins` 用户，并期望那是连接的用户**，所以用 **`jenkins`** 作为名字。
> - 若对**将包含哪个私钥**有疑问，你可以**把确切的 key 作为文件指定在凭据里**。
> - 确保你**有权查看与你所选私钥对应的公钥**。

> [!tip] Advanced Options for Launching Nodes
> 还有一组与启动节点相关的高级选项，可通过 "Launch method" 区段里的 **Advanced** 按钮获得。

###### Container settings（p532）

template 区段顶部附近有 "**Container settings...**" 按钮，点击会展开容器专属选项的更多字段。常见几项：

| 设置 | 说明 |
|---|---|
| **Docker Command** | 让 Jenkins 在镜像上运行的命令。通常**直接保留启动 SSH daemon 的默认值（`/usr/sbin/sshd -D`）** |
| **Volumes** | 卷挂载列表，形如 **`/host/path:/container/path:mode`**。**若列出多个条目，应以换行分隔。** 思路是：这会把 **host 上的路径挂载到容器内的一个路径**，并带指定的 mode——**`ro` 只读或 `rw` 读写**。**mode 是可选的，默认为 read-write** |
| **Environment** | 要传入容器的环境变量值 |
| **Port Bindings** | 形如 **`<host-port>:<container-port>`** 的规格，用于在 host 与容器之间绑定端口。**这与 Docker 命令行上的 `-p` 选项相同** |
| **Instance Capacity** | **该镜像可运行的最大实例数**。注意：**若未设置，默认为 unlimited。** **把它设成一个较低的值是重要的**（除非你有充分理由不这么做），**以防止在出现问题时运行起大量实例** |

> [!info] Passing a Public SSH Key to an SSH-Based Node Image（p533）
> 对基于 SSH 的节点镜像，你选择的凭据指定的是要用的**私钥**。要使用 SSH 协议，你需要**把对应的公钥放到容器上**。**`jenkins/ssh-slave` 与 `jenkinsci/ssh-slave` 基础镜像的做法是：让一个名为 `JENKINS_SLAVE_SSH_PUBKEY` 的环境变量随公钥字符串传入 Docker 配置。等号后面是公钥文件的全文，不带引号：**
>
> ```
> JENKINS_SLAVE_SSH_PUBKEY=ssh-rsa AAAAB3NzaC1yc2EA...
> ```

- cloud 配置好、template 定义好后，就可以在 pipeline 中使用这些镜像了。

##### 14.1.3 Using Cloud Images in a Pipeline（p533）

下面是一个用声明式语法的简单 pipeline 脚本，使用了我们目前定义的 cloud：

```groovy
pipeline {
    agent { label 'docker-cloud-gradle'
    }
    stages {
        stage('Source') {
             steps {
                git url: 'http://github.com/brentlaster/greetings',
                 branch: 'demo'
             }
        }
        stage('Build') {
            steps {
                sh 'gradle build'
            }
        }
    }
}
```

- 再次注意**用我们在 template 区域设置的 label 来选择与该 template 关联的镜像与选项**。本例中**两个 stage 都跑在 Docker 节点上**，但如果愿意，你也可以在**各个 stage 内使用 agent directives**。
- 一旦启动 pipeline 构建，如果你看该 job 的 console output，**你可能会看到一条消息，要么指示该节点离线，要么指示与你提供的 label 对应的所有节点都离线**：

```
Started by user anonymous
[Pipeline] node
Still waiting to schedule task
All nodes of label 'docker-cloud' are offline
Running on docker-cloud-579057d81f2d in 
/home/jenkins/workspace/docker-node-demo3
[Pipeline] {
[Pipeline] stage
...
```

> [!note] 这是预期行为
> **这在最初是预期的**，因为 Jenkins 要**拉取镜像、拉起容器、并验证它能与该容器 agent 通信**。不过**短暂延迟之后，若一切顺利，你应该会看到一条 "Running on..." 消息**。
> 你也应该能在 **Build Executor Status** 区看到该临时 agent 被列为一个节点（图 14-6）。
> 若你的 Docker 容器已按 pipeline 各 stage 所需设置好环境与工具，pipeline 应该能跑完。**到那时，Jenkins 会移除该 agent/node 及其对应的运行中的 Docker 容器。**

###### Troubleshooting（p535）

- 若你在 console output 里**没有**得到 "Running on..." 消息，和/或在 Build Executor Status 区看到**该节点仍离线**的指示，**Jenkins 可能在启动 Docker agent 或与之通信时遇到麻烦**。
- 这种情况下，你可以**点击该节点并进入对应的节点详情页面**获取更多信息（图 14-7）。（也可以通过 **Manage Jenkins → Manage Nodes** 菜单项到达。）
- 从那里，你可以点击左侧菜单里的 **Log** 项下钻更多细节（图 14-8）。
- 本例中失败原因是 **SSH key 不匹配**。**即便初始连接是好的，SSH Slaves plugin 在尝试验证某些东西（如兼容的 Java 版本）时也可能有问题。**
- 多数这类情况下，一个好策略是：**在 Jenkins 之外拉取镜像，做一次 `docker run` 启动一个基于该镜像的容器，然后用 shell exec 进去**：

```bash
docker exec -it <container id> bash
```

- 这会让你进入容器文件系统上的一个 **bash shell**，可以验证关于"有什么、没什么"的假设。**记住：Jenkins 会尝试使用用户 ID `jenkins`，而你最初可能以 root 登录。所以你可能需要做一次 `su jenkins` 或类似操作，以确保你处于期望的环境与上下文中。**
- 通常，**通过查看日志细节和/或 exec 进容器的一个实例，你就能很好地把握问题所在。**

> [!warning] Disappearing Agents
> 记住：对这些 Docker cloud，有 **timeout、capacity 设置等**在起作用。所以**在成功之后，或在启动失败经过一定时间之后，该 agent 的容器会被移除**。届时**你将无法查看那个特定节点的详情或日志**。
>
> 某些情况下，**若一个容器无法作为 agent 启动，Jenkins 会停掉它，但如果 job 仍在运行，Jenkins 随后会启动一个或多个完全独立的容器，以尝试匹配 capacity 设置（始终有 X 个容器）**。**在相对短的时间内，这可能导致你的系统上留下大量 stopped 容器。**
>
> **最佳实践：如果你识别出某个容器无法作为 agent 启动，最好 kill 掉正在试图启动它的那个 build job，以防止大量 stopped 容器堆积。**

###### Defining Persistent Docker Nodes Without the Cloud（p536）

注意：**手工为 Jenkins 定义 Docker 节点也是可行的（虽然不那么方便）**。大致过程：

1. **拉取期望镜像，并在目标系统上启动一个容器运行。** 注意关于如何启动该镜像的文档。例如对我们一直在用的（`jenkinsci/ssh-slave`），我们需要**通过环境变量传入一个 SSH 公钥**：

```bash
docker run -e "JENKINS_SLAVE_SSH_PUBKEY=ssh-rsa AAAAB3
NzaC1yc2...BuBSO74siOcjhbNNVKnBw== jenkins@81cd367124a5"
 jenkinsci/ssh-slave
```

2. 容器跑起来后，你需要它的 **IP 地址**。可通过 `docker inspect` 用类似下面的命令找到：

```bash
docker inspect <container id> | grep IPAddress 
```

3. 现在你可以定义一个新节点（通过 **Manage Jenkins → Manage Nodes**），在 **Host** 字段填入该容器的 IP 地址（图 14-9）。

> [!note] 这本质上就是 cloud 在做的事
> 当然，你可以把这些环节自动化，但那**本质上就是 Docker plugin 的 cloud 功能已经在替你做的事**。

#### 14.2 Agent Created on the Fly for a Declarative Pipeline（p537）

> [!abstract] 做法
> Declarative Pipeline 语法**包含用于"在需要时动态创建 agent"的特殊功能**。做法是**把 agent directive 指向一个 Dockerfile**，据此它可以运行一个使用 Docker 镜像、并被设置为能充当 agent 的容器。**这些大多只是声明 agent 的语法变体。**

| 语法 | 说明 |
|---|---|
| `agent { docker '<image>' }` | **短语法**。告诉 Jenkins **从 Docker Hub 拉取给定镜像**，并在一个**动态供应的节点**上，在基于该镜像的容器中运行 pipeline 或 stage |
| `agent docker { <elements> }` | **长语法**，允许定义关于该 Docker agent 的更多细节。可在声明中（`{}` 块内）包含**三个附加元素** |

`docker` 长语法的三个附加元素：

| 元素 | 说明 |
|---|---|
| `image '<image>'` | 告诉 Jenkins 拉取给定镜像并用它运行 pipeline 代码 |
| `label '<label>'` | 告诉 Jenkins **实例化该容器，并把它"托管"在匹配 `<label>` 的节点上**（**可选**） |
| `args '<string>'` | 告诉 Jenkins **把这些参数传给 Docker 容器**；使用与你通常所用**相同的 Docker 语法**（**可选**） |

```groovy
agent {
    docker {
       image "image-name"
       label "worker-node"
       args "-v /dir:dir"
    }
}
```

| 语法 | 说明 |
|---|---|
| `agent { dockerfile true }` | **短语法**，用于在你取回的源码仓库**根目录有 Dockerfile** 的情况（**注意这里的 `dockerfile` 是字面量**）。它告诉 Jenkins **用该 Dockerfile 构建一个 Docker 镜像、实例化一个容器，然后在该容器中运行 pipeline 或该 stage 的代码** |
| `agent dockerfile { <elements> }` | **长语法**，允许为你试图用 Dockerfile 创建的 Docker agent 定义更多细节。可在声明中（`{}` 块内）添加**三个附加元素** |

`dockerfile` 长语法的三个元素：

| 元素 | 说明 |
|---|---|
| `filename '<path to dockerfile>'` | 允许你**指定到一个 Dockerfile 的替代路径，包括不同的文件名**。Jenkins 会尝试从该 Dockerfile 构建镜像、实例化容器，并用它运行 pipeline 代码 |
| `label '<label>'` | 告诉 Jenkins 实例化该容器并把它"托管"在匹配 `<label>` 的节点上（**可选**） |
| `args '<string>'` | 告诉 Jenkins 把这些参数传给 Docker 容器；语法应与通常用于 Docker 的相同（**可选**） |

```groovy
agent {
    docker {
       filename "<subdir/dockerfile-name>"
       label "<agent label>"
       args "-v /dir:dir"
    }
}
```

> [!warning] 原书示例疑似笔误
> 上面这个示例的块内写的是 **`docker { ... }`**，但其中的 **`filename` 是 `dockerfile` 长语法的元素**。按本节前面的定义，`filename` 应出现在 **`agent dockerfile { ... }`** 中。笔记按原文保留，实际使用时请按语法定义选择 `docker` 或 `dockerfile`。

###### reuseNode（p539）

- 这告诉 Jenkins **复用为原始 pipeline agent 定义的同一个节点与 workspace** 来"托管"生成的 Docker 容器。
- 为什么需要它？记住：**即便在这些情况下我们为 agent 运行的是一个 Docker 容器，我们仍然必须有一个实际托管并运行 Docker 的系统。** 这就是这些调用里 **label 参数所指定的东西：哪个系统在托管 Docker。**
- 如果我们启动 pipeline 跑在某个特定节点上，那么它可能做一些**把代码或其他输入留在该节点上**的操作（例如从源码控制克隆源码）。若我们之后想用一个 Docker 容器在 pipeline 里做某事（例如构建源码），那么**如果我们能在同一个底层节点上运行/托管该 Docker 容器，事情会更简单**——因为**代码已经在那里了，而且 Docker 命令可以把 workspace 挂载为它们内部的路径**。
- **这就是 `reuseNode` 选项的用途——让后续即将用到的 Docker 容器跑在我们开始时所用的同一个节点上。**

```groovy
pipeline {
   agent label 'linux'
    ... 
   stage('abc') { 
     agent { 
       docker { 
         image 'ubuntu:16.6' 
         reuseNode true 
           ...
```

###### Pipeline Model Definition（p540）

- 既然在谈"哪些节点可以托管 Docker 实例"，这里正好提一下 Jenkins 中围绕 Docker 的一个配置项——**Pipeline Model Definition 区段**（图 14-10）。
- **默认情况下，Jenkins pipeline 假设所有 agent 都能运行 Docker pipeline。** 但在某些情况下——**你无法直接运行 Docker daemon**（如 Windows）——这个假设可能不成立。在这些情况下，**如果你没有在 pipeline 里显式指定一个能跑 Docker 的 agent，而你又拿到了一个不能跑的 agent，你的 pipeline 就跑不起来。**
- 假设你在**一个或多个 agent 上有一个 label 唯一标识它们有能力运行 Docker**，你可以在此处指定该 label。这会告诉 Jenkins：**对于那些需要 Docker、但没有直接指定能跑它的 agent 的 folder item，使用这些 agent 之一。**
- 同样地，你可以在此处指定一个**只作用于该 folder 内 item 的 Docker registry**。

#### 14.3 Docker Pipeline Global Variable（p540）

通过 pipeline 使用 Docker 的**第三种**方式：使用与 Jenkins **`docker` 全局变量**关联的方法。要让这个可用，你需要安装 **Docker Pipeline plugin**。

##### 14.3.1 Global Variables（p540）

- 如果 "global variables" 这个词听着耳熟，你可能是在**共享 pipeline 库**的语境里见过它（第 6 章讨论）。那里我们讲过一种特定的目录结构，包括一个 **`vars` 区域**，可在其中定义类、方法等来实现全局变量。

> [!note] 全局变量 ≠ pipeline step
> **这些不是执行功能的 pipeline step，而更像是某些类型的、围绕它们构建了支撑方法的对象。** 许多情况下，**它们甚至比 pipeline step 更灵活**——但与 step 不同，**它们在 Jenkins 中没有完整支持**。例如，**它们在 Snippet Generator 中不可访问、也没有被定义。**

- 事实上，这个区别在 Snippet Generator 屏幕上被明确指出（虽然不明显）。（提醒：可通过任一 pipeline job 页面左侧菜单的 **Pipeline Syntax** 链接进入 Snippet Generator。）**如果你滚到 Snippet Generator 页面的底部，会看到图 14-11 中的说明文字。**
- 点击 **Global Variables Reference** 链接会打开**所有可用全局变量的参考页**（包括你已定义并提供文本的任何变量，如第 6 章所讨论）。图 14-12 是该页面的截图。
- 页面顶部是**与 `docker` 全局变量关联的方法列表**。这些方法**按三类对象分类：Docker application、images、containers**。

##### 14.3.2 Docker Application Global Variable Methods（p542）

这一类的方法围绕**为使用 Docker 提供环境**。插件提供的文本概述了基本功能（原样保留）：

```
withRegistry(url[, credentialsId]) {...}
    Specifies a registry URL such as https://docker.mycorp.com/, 
    plus an optional credentials ID to connect to it.
withServer(uri[, credentialsId]) {...}
    Specifies a server URI such as tcp://swarm.mycorp.com:2376, 
    plus an optional credentials ID to connect to it.
withTool(toolName) {...}
    Specifies the name of a Docker installation to use, if any are 
    defined in Jenkins global configuration. If unspecified, 
    docker is assumed to be in the $PATH of the Jenkins agent.
```

> [!note] 全是 block method
> **所有这些都是 "block methods"**——意味着它们旨在**包裹一段代码（pipeline 命令）**，在由该 step 定义的环境中，并且**都在同一个节点上**。

###### withServer（p542）

`withServer` 方法允许你**指定一个 Docker host daemon 正在运行的系统**。这样做是为了**为你 pipeline 中与 Docker 相关的方法提供 Docker 访问**。例如，若你想从 Docker Hub 拉取一个镜像，但你的系统上没装 Docker daemon，可以这样做：

```groovy
node ('<node-name>') {
    docker.withServer('tcp://<host ip>:2375') {
         image = docker.image('bclaster/jenkins-node:1.0').pull()
    }
}
```

- 这假设 daemon 运行在端口 **2375** 且不需要凭据。若我们还要提供凭据，形式为：

```groovy
docker.withServer('tcp://<host ip>:2375','<jenkins-cred-id>')
```

> [!note] Alternative to TCP
> 若**你在使用 `withServer` 方法的系统上对该 Docker 安装有文件系统访问**，你也可以**用 `docker.sock` 路径代替 TCP 地址与端口**：
>
> ```groovy
>   docker.withServer("unix:///var/run/docker.sock"){
>             myImage = docker.image
>              ("bclaster/jenkins-node:1.0")
>             myImage.pull()
>         }
> ```

> [!warning] 全局变量方法 vs pipeline step：参数写法不同
> 注意**这些例子在有多个参数要传入时没有使用命名参数**。原因是：**这是对全局变量的方法调用，不是 pipeline step**。因此，**调用中的位置在这里很重要**。
> 不过有一个相关的（**已弃用的**）pipeline step：

> [!info] The withDockerServer Pipeline Step（已弃用）
> **虽然全局变量方法在 pipeline 中是首选（推荐）使用的，但也有一个对应的（已弃用的）pipeline step。** `withDockerServer` step 接受一个 **Docker host URI** 与（可选）**凭据**。用法示例：
>
> ```groovy
> node ('<node-name>') {
>    withDockerServer([credentialsId: '<jenkins-cred-id>',
>       uri: 'tcp://<host ip>:2375']) 
>     {
>         image = 
>          docker.image(
>            "bclaster/jenkins-node:1.0").pull()
>     }
> }
> ```
>
> 注意：**由于这是一个 pipeline step，当我们指定多个参数时，我们使用命名参数语法。**

###### withRegistry（p543）

- 该方法让你**指定一个替代的 registry**（替代 `hub.docker.com`）用于拉取与推送镜像。例如若你的公司有自己的定制 Docker registry，你可以在这里加入 URL，以及**一个具有访问权限的、已定义的 Jenkins 凭据的 ID**。
- 基于前面 `withServer` 的例子，我们可以用 `withRegistry` 方法从**托管在本地系统、默认端口 5000 的本地（insecure）registry** 拉取镜像：

```groovy
node ('<node-name>') {
    docker.withServer("tcp://<host ip>:2375") {
       docker.withRegistry("http://<local uri>:5000") {
          image = docker.image("my-image:latest").pull()
       }
    }
}
```

> [!info] The withDockerRegistry Pipeline Step（已弃用）
> 与 `withServer` 方法一样，`withRegistry` 方法也有一个对应的（**已弃用的**）pipeline step。`withDockerRegistry` step 接受一个 **Docker registry URL** 与（可选）**凭据**。用法示例：
>
> ```groovy
> node ('master') {
>     withDockerServer([credentialsId: '<jenkins-cred-id>',
>        uri: 'tcp://<host ip>:2375']) {
>        withDockerRegistry([credentialsId: 
>            '<jenkins-registry-creds>',
>             url: 'http://<local uri>']) {
>           image = 
>         docker.image("my-image:latest").pull()
>        }
>     }
> }
> ```

###### withTool（p544）

> [!abstract] 解决什么问题
> **即便你能访问 Docker daemon，若 Docker 没有安装在你 path 里的标准位置，你仍无法运行 Docker 命令行操作。** `withTool` 方法解决这一点：它**把你的节点指向可以拾取 Docker 命令行的地方**，做法是**指定一个在 Global Tool Configuration 中配置的 Docker 工具的名字**。

- 举例说明（取我们前面的一个例子，并**加入一次对 Docker 的直接调用以列出可用镜像**）：

```groovy
node('worker_node1') {
    stage ('build-image') {
        docker.withServer(<docker daemon connection>){
            sh 'docker images'
            myImage = docker.image("bclaster/jenkins-node:1.0")
            myImage.pull()
        }
    }
}
```

- 若 Docker 不能直接访问或未安装，运行时会得到类似下面的错误：

```
Running on worker_node1 in /home/jenkins2/worker_node1...
[Pipeline] {
[Pipeline] stage
[Pipeline] { (build-image)
[Pipeline] withDockerServer
[Pipeline] {
[Pipeline] sh
[docker-withTool] Running shell script
+ docker images
/home/jenkins2/worker_node1/workspace/docker-withTool@tmp/
durable-45ae13e0/script.sh: 2: /home/jenkins2/worker_node1/
workspace/docker-withTool@tmp/durable-45ae13e0/script.sh:
 docker: not found
```

- 绕过办法有二：**要么把系统指向一个已安装的版本（若我们有文件系统访问），要么直接安装 Docker**。**`withTool` 方法在这两种情况下都能帮上忙。**

**情形 A：Docker 装在非标准位置。** 假设我们把 Docker 安装在 **`/usr/docker`**。与其他工具配置一样，在 **Global Tool Configuration** 区段的 **Docker Installations** 下，我们可以配置一个名为 "**local**" 的安装指向该位置（图 14-13）。然后在脚本里加入 `withTool` 方法指向该安装：

```groovy
node('worker_node1') {
    stage ('build-image') {
      docker.withTool('local') {
        docker.withServer(<docker daemon connection>){
            sh 'docker images'
            myImage = docker.image("bclaster/jenkins-node:1.0")
            myImage.pull()
        }
      }
    }
}
```

Jenkins 随后就能找到 Docker 安装并按预期执行：

```
Running on worker_node1 in /home/jenkins2/worker_node1/workspace...
[Pipeline] {
[Pipeline] stage
[Pipeline] { (build-image)
[Pipeline] tool
[Pipeline] withEnv
[Pipeline] {
[Pipeline] withDockerServer
[Pipeline] {
[Pipeline] sh
[docker-withTool] Running shell script
+ docker images
REPOSITORY                     TAG                 IMAGE ID            
bclaster/jenkins-maven-node    latest              07b718ad2d29
bclaster/jenkins-gradle-node   latest              d293f3cef560
bclaster/jenkins-node          1.0                 d0fd7993d746
jenkinsci/ssh-slave            latest              e4900408a7c1
[Pipeline] sh
[docker-withTool] Running shell script
+ docker pull bclaster/jenkins-node:1.0
1.0: Pulling from bclaster/jenkins-node
```

**情形 B：没有对该 Docker 安装的访问权。** 这种情况下，可以利用 Jenkins Global Tool Configuration 中工具实例的 **Install Automatically** 选项（例如图 14-14 中设置为全局自动安装的安装）。然后改脚本指向这个用于安装该工具的选择：

```groovy
node('worker_node1') {
    stage ('build-image') {
      docker.withTool('latest') {
       ...
```

这样做时，**最新的 Docker 版本会被自动安装到该节点的 workspace**：

```
Running on worker_node1 in /home/jenkins2/worker_node1/workspace...
[Pipeline] {
[Pipeline] stage
[Pipeline] { (build-image)
[Pipeline] tool
Downloading Docker client latest
...
Unpacking https://get.docker.com/builds/Linux/x86_64/
docker-latest.tgz to /home/jenkins2/worker_node2/tools/
org.jenkinsci.plugins.docker.commons.tools.DockerTool/latest
on worker_node1
[Pipeline] withEnv
[Pipeline] {
[Pipeline] withDockerServer
[Pipeline] {
[Pipeline] sh
[docker-withTool] Running shell script
+ docker images
REPOSITORY                     TAG                 IMAGE ID     
bclaster/jenkins-maven-node    latest              07b718ad2d29 
bclaster/jenkins-gradle-node   latest              d293f3cef560
...
[Pipeline] sh
[docker-withTool] Running shell script
+ docker pull bclaster/jenkins-node:1.0
1.0: Pulling from bclaster/jenkins-node
...
```

##### 14.3.3 Docker Image Global Variable Methods（p547）

在聚焦于使用 Docker 应用本身的方法之后，是用于**处理 Docker 镜像**的方法。多数相当简单，有些自解释。下面是信息页上关于这组方法的当前文本（原样保留）：

```
image(id)
    Creates an Image object with a specified name or ID. See below.
build(image[, args])
    Runs docker build to create and tag the specified image from a
    Dockerfile in the current directory. Additional args may be added,
    such as '-f Dockerfile.other --pull --build-arg
    http_proxy=http://192.168.1.1:3128 .'. Like docker build, 
    args must end with the build context. Returns the resulting Image  
    object. Records a FROM fingerprint in the build.
Image.id
    The image name with optional tag (mycorp/myapp, 
     mycorp/myapp:latest) or ID (hexadecimal hash).
Image.run([args, command])
    Uses docker run to run the image, and returns a Container which 
    you could stop later. Additional args may be added, such as
     '-p 8080:8080 --memory-swap=-1'. Optional command is equivalent
     to Docker command specified after the image. Records a run 
     fingerprint in the build.
Image.withRun[(args[, command])] {…}
    Like run but stops the container as soon as its body exits,
    so you do not need a try-finally block.
Image.inside[(args)] {…}
    Like withRun this starts a container for the duration of the body,
    but all external commands (sh) launched by the body run inside
    the container rather than on the host. These commands run in 
    the same working directory (normally a Jenkins agent workspace),
    which means that the Docker server must be on localhost.
Image.tag([tagname])
    Runs docker tag to record a tag of this image (defaulting to the
    tag it already has). Will rewrite an existing tag if one exists.
Image.push([tagname])
    Pushes an image to the registry after tagging it as with the tag
    method. For example, you can use image.push 'latest' to publish
    it as the latest version in its repository.
Image.pull()
    Runs docker pull. Not necessary before run, withRun, or inside.
Image.imageName()
    The id prefixed as needed with registry information, such as
    docker.mycorp.com/mycorp/myapp. May be used if running your own
    Docker commands using sh.
```

> [!note] `Image`（大写 I）vs 两个特例
> **"`Image`（大写 'I'）意味着对一个已实例化镜像的引用"。** 有两个方法**不期望传入它**——**`image(id)`** 与 **`build`**。这是因为**这两个方法从 `docker` 全局变量被调用，并返回一个 image**。

```groovy
    myImage = docker.image("bclaster/jenkins-node:1.0")
    myImage.pull()
```

本例中我们实例化一个变量指向返回的 image，然后用该变量调用指定镜像的 `pull()`。也可以跳过变量，在调用中实例化一个实例：

```groovy
docker.image("bclaster/jenkins-node:1.0").pull()
```

- 对 **`build`** 方法，**你至少需要提供一个镜像名**。默认它会**使用当前目录中的 Dockerfile**。若你需要传额外参数，可以在 **args 区**传入。**你可以在这里传与你在命令行直接调用 Docker build 时所用相同的字符串。** 就像实际 build 命令的参数一样，**你必须以 build context 结尾**（**通常一个 "." 就够了**，除非你有一个需要包含文件的特定目录）：

```groovy
def myImage=docker.build("<registry/image:tag>","--build-arg
   ARG=value ./tmp-context-area")                
```

- 下面是带 `docker.build` 方法的脚本（图 14-15 展示了从 Dockerfile 构建 Docker 镜像的 console output）：

```groovy
 node() {
     def myImg
     stage ("Build image") {
         // download the dockerfile to build from
         git 'git@diyvb:repos/dockerResources.git'
         // build our docker image
          myImg = docker.build 'my-image:snapshot'
     }
     stage ("Get Source") {
```

- **其他与镜像相关的方法从一个 image 的实例上被调用**（因此有 `Image` 指示符）。其中许多自解释，因为它们**镜像了 Docker 中已有的基本镜像命令**——包括 **tag、push、pull、run**。其他的是轻微变体，例如 **`withRun`**——它**在 body 退出后替你停掉容器**（而不必用某种显式的 "post-build" teardown）。
- 但其中一个方法**做的远不止这些**：`inside`。

###### The inside method（p551）

用 `inside` 方法，你**选择想用的镜像，并用该方法在 Docker 镜像中执行构建步骤**。

执行时，`inside` 方法会：

1. **获取一个 agent 与一个 workspace**（**不需要 node**，因为该 Docker 容器实际上就在充当 node）。
2. **若镜像尚未存在，把它拉下来。**
3. **用该镜像启动容器。**
4. **从 Jenkins 挂载 workspace。** 三点注意：
   - 这会**在容器内表现为一个 volume**；
   - 这会**表现为相同的文件路径**；
   - **这必须在同一个 filesystem 上。**
5. **执行构建步骤。** 注意：**任何 `sh`（pipeline shell）命令都会被 `docker exec` 包裹，以允许它们在容器中运行。**
6. **一旦完成，停止容器并清理掉存储。**
7. **创建一条记录，说明该镜像被用于本次构建。** 这便利了**镜像可追溯性、更新等**。

- 另外，**可以指定传给 Docker 的选项**。例如你可以调用 `<image name>.inside('-v ...')`。

示例（图 14-16 展示了被处理的各条 Docker 命令在 console output 中的样子）：

```groovy
stage ("Get Source") {
    // run a command to get the source code down
    myImg.inside('-v /home/git/repos:/home/git/repos') {
         sh "rm -rf gradle-greetings"
         sh "git clone --branch test /home/git/repos/gradle-greetings.git"
    }
}
stage ("Run Build") {
    myImg.inside() {
        sh "cd gradle-greetings && gradle -g /tmp clean build -x test"
     }
}
```

##### 14.3.4 Docker Container Global Variable Methods（p552）

最后是**用于处理容器**的全局变量方法。同样，这些都相当自解释，原书不进一步展开。在线帮助中的文本如下：

```
Container.id
    Hexadecimal ID of a running container.
Container.stop
    Runs docker stop and docker rm to shut down a container and
    remove its storage.
Container.port(port)
    Runs docker port on the container to reveal how the port is
    mapped on the host.
```

#### 14.4 Running Docker via the Shell（p552）

另一种在 pipeline 脚本中运行 Docker 的方式：**直接通过 shell（`sh`）调用 Docker 命令**。

| 优点 | 代价 |
|---|---|
| **给你精确的控制** | **做一组操作需要更多开销**（例如 `inside` 命令替你做的那些） |
| **在你只需要做少量 Docker 操作、或专门的操作时是合适的** | — |

- 机制很直接：**把适当的 Docker 命令行作为 shell step 的参数提供即可**。你可以**用 shell step 的高级特性捕获输出或返回码**（第 11 章详述 shell 调用及其各种选项）。
- 当然，**在脚本里同时使用全局变量方法与 shell 调用也是可以的**（若合适）。例如：你可能**用 shell 调用来构建你的镜像**，然后**用 `docker.image` 方法获取一个已构建镜像的实例**以便进一步处理。
- **你可以为容器中使用的值传入 Jenkins 环境变量。** 下面的代码示例展示了一个使用 Jenkins **WORKSPACE** 变量的脚本（图 14-17 展示了 console output）：

```groovy
try {
    stage ("Run Tests") {
        sh "docker run --privileged --rm -v '${env.WORKSPACE}:${env.WORKSPACE}'
          --name '${env.BUILD_TAG}' ${myImg.id} /bin/sh -c 'cd
          ${env.WORKSPACE}/gradle-greetings && gradle test'"
 
}
} finally {
      sh "docker rmi -f ${myImg.id} ||:"
}
```

##### Summary（p554）

- 本章覆盖了**以 Docker 为例，在 Jenkins 中使用容器的基本方式**。**容器集成让我们既能把预定义镜像用作 agent，也能把 pipeline 的部分封装进容器。**
- **docker plugin**（以及其他如 **Amazon EC2 plugin**）在 Jenkins 中启用 "**cloud**" 功能——即**把 node/agent 作为容器运行**。这类功能让我们**可以使用现成的容器镜像，或只做一些基础设置就创建自己的**。
- **`docker` 全局变量由 Docker Pipeline plugin 提供。** 记住：**全局变量的实现与支持方式与 pipeline DSL step 不同**（详见第 6 章）。
- **Docker 实例是"用一个全局变量能做多少事"的绝佳范例。** 有**大量**方法用于处理 **Docker application、images 与 containers**。这里特别值得注意的是 **`inside` 方法**——它**处理容器的启动与拆除**，并且**允许 `inside` 块内的任何 `sh`（shell）step 自动在容器内执行**。它还**会自动把 workspace 挂载为容器中的一个卷**（假设有文件系统访问）。
- 最后，我们简要看了**直接从 shell 调用 Docker 命令**。可以说，这是**把 Docker 命令从命令行直接迁移到脚本中最容易的方法**；但**在适当的地方使用全局变量方法以获得封装与易用性，是更可取的**。
- 既然已理解如何把多种不同技术与 Jenkins 集成，下一章回过头来看 **Jenkins 应用本身的其他接口**。

---

### 第 15 章 Other Interfaces（p555）

> [!abstract] 本章主线
> 虽然 **pipeline 脚本**与**传统 web 界面**是多数人与 Jenkins 打交道时使用的主要接口，Jenkins 也自带**命令行接口（CLI）**与 **REST-ful API 接口**。它们**在能做的事情上是有限的**，但可以服务于基础操作，如**获取 job 信息与发起构建**。本章描述 CLI 与 REST 接口并给出使用示例。
>
> 此外还会讨论 **script console**——Jenkins 中另一个允许你**试跑 Groovy 代码**的接口。这对**跑快速脚本**或**获取/设置系统信息**很有用。

> [!info] Eclipse Jenkins Interface（p555）
> 虽然这里聚焦 Jenkins 内建的不同接口，值得注意的是也有一个面向 **Eclipse IDE** 的外部接口（图 15-1）。这是一个**用于编辑 Jenkins build 脚本的插件**。按其网站说法，它提供若干特性：
>
> - **语法高亮、可定制颜色、为 Dark Theme 预定义默认值**
> - **Groovy 语法校验**
> - **通过右键菜单直接用 Jenkins Linter 从编辑器校验**
> - **括号切换（Ctrl-p）**
> - **Outline + Quick outline（Ctrl-o），支持 Declarative Pipelines**
> - **块注释（Ctrl-7）**
>
> 若你熟悉 Eclipse 并偏好在它里面作为 IDE 开发构建脚本，这可能值得研究。

#### 15.1 Using the Command-Line Interface（p556）

Jenkins 自带一个命令行接口，可通过两种主要方法访问：**直接经 SSH**（用于一部分命令），或**经一个下载的 JAR**。**client JAR 允许通过若干不同协议访问**，包括 **SSH、HTTP**，以及**遗留的（现已弃用的）"Remoting" 协议**。

##### 15.1.1 Using the Direct SSH Interface（p556）

- 思路：**让 Jenkins 充当 SSH server。** 默认情况下，**Jenkins SSH server 在新安装上是禁用的**。要启用该 server，管理员需要在 **Manage Jenkins → Configure Global Security** 页面的 **SSH Server** 区段中配置它（图 15-2 展示要配置的区段，注意 **Disable 选项被选中**）。管理员可通过**指定一个固定端口**或**允许 Jenkins 选一个随机端口**来激活该 server。
- 若选择了 **Random** 选项，我们仍需要办法找出那个随机端口号。一种做法是**对 login 屏做一次简单的 curl 并 grep 出 SSH 端口**：

```bash
curl -v http://localhost:8080/login 2>&1 | grep SSH-Endpoint | 
cut -d':' -f3
```

- Jenkins 系统已设置为可充当 SSH server 后，直接使用 CLI 所需的**唯一另一件东西是一个已认证的用户**。要添加认证：进入 **People** → 选择该用户 → 进入该用户的 **Configure** 页（或直接在浏览器地址栏输入 `http://<jenkins-url>/users/<username>/configure`）。在该用户的配置页上，**在 SSH Public Keys 区段复制粘贴进一个 SSH 公钥**（图 15-3）。
- 假设你的随机端口是 **32881**，那么你现在就可以这样通过 SSH 访问 Jenkins CLI：

```bash
ssh -l <username if needed> -p 32881 localhost help
```

- **`help` 命令会提供通过 SSH 命令行接口可用的命令列表。** 若你想获得某个具体命令的帮助，只需在 `help` 后加上命令名。下面这个例子返回 `build` 命令的帮助：

```bash
ssh -l diyuser2 -p 32881 localhost help build
```

输出：

```
 JOB                 : Name of the job to build
 -c                  : Check for SCM changes before starting the build, and if
                       there's no change, exit without doing a build
 -f                  : Follow the build progress. Like -s only interrupts are
                       not passed through to the build.
 -p                  : Specify the build parameters in the key=value format.
 -s                  : Wait until the completion/abortion of the command.
                       Interrupts are passed through to the build.
 -v                  : Prints out the console output of the build. Use with -s
 -w                  : Wait until the start of the command
 --username VAL      : User name to authenticate yourself to Jenkins
 --password VAL      : Password for authentication. Note that passing a
                       password in arguments is insecure.
 --password-file VAL : File that contains the password
```

- 例如，要为 `job-1` 运行构建、传入一个 string 参数、并在运行时显示 console output，可用：

```bash
ssh -l diyuser2 -p 32881 localhost build job-1 -p id=myID -s -v
```

###### console 命令（p558）

除 `build` 外，另一个有用的命令是 **`console`**。`console` 命令可用于**获取某个 job、甚至该 job 某次运行的 console output**。选项包括：

| 选项 | 说明 |
|---|---|
| `JOB` | job 的名字 |
| `BUILD` | 构建号或指向该构建的 permalink。**默认为最后一次构建** |
| `-f` | 若构建正在进行，**留在那里并随输出到来追加** console output，类似 `tail -f` |
| `-n N` | 显示最后 N 行 |

```bash
ssh -l diyuser2 -p 32881 localhost console daily-job-1
```

> [!warning] The CLI and Permissions
> **CLI 访问受 Jenkins 中与 web 界面相同的权限模型管辖。** 但**某些行为可能不像"访问问题"那样容易被识别出来**。
>
> 例如：若你使用 **role-based permissions**，且**没有权限查看名为 `daily-*` 的 job**，那么当你试图构建这样的 job 时，你只会看到一条消息：
>
> ```
>  ssh -l diyuser2 -p 32881 localhost build daily-job-1
> ERROR: No such job 'daily-job-1'
> ```
>
> 你可以通过 CLI 的 **`who-am-i`** 命令获取关于当前用户的一些基本信息。

##### 15.1.2 Using the CLI Client（p559）

另一种使用命令行接口的方式（代替 SSH）是**随 Jenkins 一起提供的 CLI client JAR**。可从 Jenkins master 的以下 URL 下载：

```
http://<jenkins-url>/jnlpJars/jenkins-cli.jar
```

- 使用它的语法**比原生 SSH 方式复杂一些**。具体来说：**你需要用 Java 调用它**，并且它**有不同的认证方式**。还可以传入**全局选项**。调用格式为：

```
java -jar jenkins-cli.jar 
 [-s JENKINS_URL] [<global options>] 
  <command> [<command options>] [<arguments>]
```

- **不带任何命令运行它会产生 help 输出。**
- 本质上，**在提供命令、命令选项与参数时，这些部分的语法与直接 SSH 调用相同。**

> [!note] JENKINS_URL
> **若没有通过 `-s` 选项指定，Jenkins 会默认使用 `JENKINS_URL` 环境变量中指定的值**（若存在）。

使用 client 的主要差异在于：**我们有多种连接模式**，并且**每种模式的认证方式不同（且都是必需的）**。

###### HTTP mode（p560）

- **这是默认模式**，但也可以用 **`-http`** 全局选项显式指定。
- 认证通过 **`-auth`** 选项完成，它期望一个如下形式的参数：

```
<username>:<secret>
```

- **`<secret>` 可以是密码（不推荐）或一个 Jenkins authentication token。** **认证 token 可在用户的配置屏上生成**：从 dashboard 进入 **People** → 选择用户 → 点 **Configure**。在 **API Token** 区段，点 **Show API Token** 按钮，你就可以复制生成的 token（图 15-4）。
- 综合起来，用 client JAR 与 HTTP 认证构建同一个 job 的命令可能是：

```bash
java -jar jenkins-cli.jar -s http://localhost:8080 
 -auth jenkins2:a3c7816cdf3874fca6eb9544b7b26546
  build daily-job-1 -p id=myID -s -v
```

> [!tip] Using Credentials from a File
> `-auth` 选项也允许**从文件读取凭据**。做法是把 **`@<name of file>`** 作为 `-auth` 的参数。
>
> 例如，若你有一个名为 `.jenkins-access` 的文件，内容如下：
>
> ```
> jenkins2:a3c7816cdf3874fca6eb9544b7b26546
> ```
>
> 那么你可以在命令调用中使用该文件名：
>
> ```bash
> java -jar jenkins-cli.jar -s http://localhost:8080
>  -auth @.jenkins-access
>  build daily-job-1 -p id=myID -s -v
> ```

###### SSH mode（p561）

- CLI client JAR 也可以用 **`-ssh`** 全局选项**模拟一个 SSH client**。认证通过**标准密钥对**完成。这假设 Jenkins 系统已按 p528 "Using the Direct SSH Interface" 所述配置为可 SSH 访问，且**私钥在一个预期位置可用**。
- 对 SSH 模式，我们的 build 命令看起来像这样：

```bash
java -jar Downloads/jenkins-cli.jar -s http://localhost:8080
 -ssh -user diyuser2 build daily-job-1 
 -p id=myID -s -v
```

> [!warning] `-user` 必需 + 反向代理场景
> **使用该模式时 `-user` 选项是必需的。**
> 文档还指出：**若你在反向代理后访问 Jenkins host 有困难，可以通过设置 Java 系统属性 `-Dorg.jenkinsci.main.modules.sshd.SSHD.hostName` 把 Jenkins 指向一个特定 host。**

###### Remoting mode（p561）

- **Remoting 模式是一个遗留模式，在 2.54 版本之前是 Jenkins CLI 用法的默认模式。** 它**存在性能与安全方面的顾虑**，因此**现已弃用，取而代之的是 SSH 或 HTTP 模式**。
- 在**仍可能因遗留选项而需要使用**它的情况下，**必须先在 Jenkins master 的 Configure Global Security 屏幕上专门启用它**（图 15-5）。
- 启用该选项后，Remoting 模式可通过提供 **`-remoting`** 选项来使用：

```bash
 java -jar Downloads/jenkins-cli.jar
  -s http://localhost:8080
  -remoting 
   build daily-job-1 -p id=myID -s -v
```

#### 15.2 Using the Jenkins REST API（p562）

- 除命令行接口外，Jenkins 也可通过 **REST API** 访问。**REST API 文档的链接位于每个屏幕的右下角**——当你正在处理 Jenkins 中的一个主要 "**entity**" 时（即**你正在查看与某个 job 或 build 关联的页面，而非一个参考页**）。
- **REST API 通常通过当前 item URL 之后的 `/api` 路径访问**，在线文档反映了这一点。例如 **`http://<jenkins-url>/job/api`** 的文档**不同于** **`http://<jenkins-url>/job/<build-number>/api`** 的文档。
- **用 REST API 调用检索数据有三种格式：XML、JSON 与 Python。** 把其中一个限定符加到 URL 末尾即可以该格式提供数据：

| 格式 | URL 示例 |
|---|---|
| XML | `http://<jenkins-url>/job/job1/api/xml` |
| JSON | `http://<jenkins-url>/job/counter1/api/json?pretty=true` |
| Python | `http://<jenkins-url>/job/counter1/api/python?pretty=true` |

> [!tip] 为什么 JSON/Python 要加 `?pretty=true`
> 原书说法：对 JSON **你大概希望格式好看些**，所以用 `pretty=true`；Python 同理。

##### 15.2.1 Filtering Results（p562）

API 包含**两种方式**来控制你拿回多少信息、以及什么类型的信息。

- 第一种是 **depth 参数**。通过指定一个 depth 值，你可以**控制该调用返回多少层信息**。**取决于信息层级与调用范围，返回数据量的差异可能相当大。** 一个从顶层调用 API 并返回 depth 为 2 的数据的例子：

```
http://<jenkins-url>/api/xml?depth=2
```

- 不加过滤时，一次 JSON 查询通常返回**该实体上所有字段**，类似下面这样（节选）：

```json
{
  "_class" : "hudson.model.Hudson",
  "assignedLabels" : [
    {
      
    }
  ],
  "mode" : "EXCLUSIVE",
  "nodeDescription" : "the master Jenkins node",
  "nodeName" : "",
  "numExecutors" : 2,
  "description" : null,
  "jobs" : [
    {
      "_class" : "org.jenkinsci.plugins.workflow.job.WorkflowJob",
      "name" : "counter1",
      "url" : "http://localhost:8080/job/counter1/",
      "color" : "blue"
    },
    {
      "_class" : "org.jenkinsci.plugins.workflow.job.WorkflowJob",
      "name" : "counter2",
      "url" : "http://localhost:8080/job/counter2/",
      "color" : "red"
    },
    {
      "_class" : "org.jenkinsci.plugins.workflow.job.WorkflowJob",
      "name" : "daily-job-1",
      "url" : "http://localhost:8080/job/daily-job-1/",
      "color" : "blue"
    },
```

> [!note] 颜色字段的含义
> `color` 是 Jenkins 传统的状态色：`blue` = 成功、`red` = 失败、`yellow` = 不稳定、`aborted`/`disabled` 等。它是**顶层 job 列表**里最廉价的“健康度”信号。

- 第二种方式是 **tree 参数**，用于**指定输出中包含哪些子键/字段**。语法：

```
tree=<keyname>[<field1>,<field2>,<subkeyname>[<subfield1>]]
```

- 使用示例（原书此处因版面折行，实际应为**一行 URL**）：

```
http://<jenkins-url>/api/json?pretty=true&tree=jobs[name,lastBuild[number,duration,timestamp,result,changeSet[items[msg,author[fullName]]]]]
```

> [!warning] 原书折行
> 上面这条 URL 在原书中被排成三行（`tree=jobs[name,lastBuild[` / `number,duration,timestamp,result,changeSet[` / `items[msg,author[fullName]]]]]`）。实际使用时必须**拼成一行**，且 `&` 在 shell 中需要用引号包裹整个 URL，否则会被解释为后台运行符。

- 该调用产生如下输出（注意字段与 tree 中指定的完全对应）：

```json
{
  "_class" : "hudson.model.Hudson",
  "jobs" : [
    {
      "_class" : "org.jenkinsci.plugins.workflow.job.WorkflowJob",
      "name" : "counter1",
      "lastBuild" : {
        "_class" : "org.jenkinsci.plugins.workflow.job.WorkflowRun",
        "duration" : 2022,
        "number" : 6,
        "result" : "SUCCESS",
        "timestamp" : 1513967990317
      }
    },
    {
      "_class" : "org.jenkinsci.plugins.workflow.job.WorkflowJob",
      "name" : "counter2",
      "lastBuild" : {
        "_class" : "org.jenkinsci.plugins.workflow.job.WorkflowRun",
        "duration" : 165,
        "number" : 5,
        "result" : "FAILURE",
        "timestamp" : 1513867039252
      }
    },
    {
      "_class" : "org.jenkinsci.plugins.workflow.job.WorkflowJob",
      "name" : "daily-job-1",
      "lastBuild" : {
        "_class" : "org.jenkinsci.plugins.workflow.job.WorkflowRun",
        "duration" : 302,
        "number" : 23,
        "result" : "SUCCESS",
        "timestamp" : 1513888607909
      }
    },
```

> [!tip] depth 与 tree 的最佳实践
> 原书明确建议：**使用 REST API 时同时带上 depth 与 tree**，一是确保返回的是你期望的数据，二是**限制大型查询的返回数据量**。这两点在把 Jenkins API 接进监控/看板脚本时尤其关键——不带 tree 的顶层查询在 job 数量上千时会产生巨大的响应体。

| 参数 | 控制什么 | 语法 | 典型取值 |
|---|---|---|---|
| `depth` | 返回多少**层**嵌套信息 | `?depth=<n>` | `depth=1`（浅）/ `depth=2`（含 lastBuild） |
| `tree` | 返回哪些**字段** | `?tree=<key>[<f1>,<f2>,...]` | `tree=jobs[name,lastBuild[number,result]]` |

##### 15.2.2 Initiating Builds（p564）

REST API 的功能**有一定局限**：除了检索 job 与 build 的数据外，它还能**创建 job 和触发构建**，但你必须**在已设置的安全模型范围内**工作。

> [!warning] 前置条件：CSRF 保护
> 如果在第 5 章所述的配置中启用了 **Cross-Site Request Forgery（CSRF）保护**，那么你必须先从 Jenkins 获取一个 **crumb** 并在请求中携带它。没有 crumb，你会得到 `Forbidden` 或 `No valid crumb` 之类的错误。

###### Obtaining crumbs

- 用 `wget` 生成 crumb（原书折行，实际为一条命令）：

```bash
$ wget -q --auth-no-challenge --user <userid> --password <password or user token> --output-document - 'http://<jenkins url>/crumbIssuer/api/xml?xpath=concat(//crumbRequestField,":",//crumb)'
```

- 或者把 crumb 存入环境变量（原书折行，实际为一条命令）：

```bash
JENKINS_CRUMB=`curl --user username:password "<jenkins-url>/crumbIssuer/api/xml?xpath=concat(//crumbRequestField,\":\",//crumb)"`
```

- 也可以直接访问这个 URL 查看：

```
http://<jenkins url>/crumbIssuer/api/xml
```

- Jenkins 返回的 crumb 形如（**请求字段名 : crumb 值**）：

```
Jenkins-Crumb:e894bf4d15e8165726b50b0aacb579f0diyuser2
```

> [!note] xpath 技巧
> `xpath=concat(//crumbRequestField,":",//crumb)` 的妙处在于**一次性把“该用哪个 header 名”和“值是什么”拼成 `名:值`**，正好可以直接塞给 `curl -H`。

- 拿到 crumb 后，用如下形式的 REST URL 触发构建（通过 `curl` 的 `-H` 选项传入 crumb，原书折行，实际为一条命令）：

```bash
curl -I -X POST http://<userid>:<user pw or token>@<jenkins url>/job/<jobname>/build -H "<crumb value>"
```

- 实际调用示例（原书折行，实际为一条命令）：

```bash
curl -I -X POST http://jenkins2:a3c7816cdf3874fca6eb9544b7b26546@localhost:8080/job/counter1/build -H "Jenkins-Crumb:e894bf4d15e8165726b50b0aacb579f0"
```

> [!tip] `-I` 与 `-X POST`
> `-I` 只取响应头，用来确认 **HTTP 201/200** 即表示构建已被接受排队，不必等待构建结果。

- **需要传参数时**，参数必须做适当编码。通过 JSON 传一个参数的示例语法（原书折行，实际为一条命令）：

```bash
curl -X POST http://<userid>:<user pw or token>@<jenkins url>/job/<jobname>/build --data-urlencode json='{"parameter": [{"name":"<name>", "value":"<value>"}]}' -H "Jenkins-Crumb:e894bf4d15e8165726b50b0aacb579f0"
```

- 实际调用示例（原书折行，实际为一条命令）：

```bash
curl -X POST http://jenkins2:a3c7816cdf3874fca6eb9544b7b26546@localhost:8080/job/counter1/build --data-urlencode json='{"parameter": [{"name":"param1", "value":"ABC"}]}' -H "Jenkins-Crumb:e894bf4d15e8165726b50b0aacb579f0"
```

- **另一种方式：通过 build token 触发**。诀窍是必须先在 Jenkins job 里配置好一个 token 再传给 API 调用。该 token 配置在 job 的 **Build Triggers** 区段的 **“Trigger builds remotely”** 选项中。

> [!info] 建议复习原书图表：第 566 页 - 图 15-6 Specifying a token to use in kicking off a build remotely
> 核心结论：远程触发不是“只要知道 URL 就能触发”，而是**必须在 job 配置里显式设置一个认证 token**；图 15-6 展示的就是 Build Triggers 区段的 “Trigger builds remotely → Authentication Token” 输入框位置。

- 若 job `counter1` 配置的 token 为 `myToken`，则可通过如下 REST 调用触发（原书折行，实际为一条命令）：

```bash
curl http://<userid>:<pw or user token>@<jenkins url>/job/<job name>/build?token=myToken -H "Jenkins-Crumb:e894bf4d15e8165726b50b0aacb579f0"
```

- 带 token 且需要传参数时，编码格式与非 token 调用类似（原书折行，实际为一条命令）：

```bash
curl http://<userid>:<pw or user token>@<jenkins url>/job/<job name>/build?token=myToken --data-urlencode json='{"parameter": [{"name":"param1", "value":"ABC"}]}' -H "Jenkins-Crumb:e894bf4d15e8165726b50b0aacb579f0"
```

> [!question] token 方式与用户名/密码方式怎么选？
> - **用户名 + API token（或密码）**：走 Jenkins 自身的认证与授权，能精确控制该用户能触发哪些 job；适合内部系统集成。
> - **build token（Trigger builds remotely）**：只需 token 即可触发，通常需要再配合 crumb；适合外部系统（如 Git 服务端 webhook）回调。注意 token 泄漏等于任何人都能触发该 job。

##### 15.2.3 Using the Script Console（p566）

除了 REST API，**另一种既能给 Jenkins 写代码、又能获取系统信息的途径是 Script Console（脚本控制台）**。

- Script Console 允许你**输入任意 Groovy 脚本并在服务器上运行**。有时这是试验系统功能或属性的便捷方式。
- 入口：Manage Jenkins 页面上有一个打开 Script Console 的链接（图 15-7），也可以直接用 URL 访问：

```
http://<jenkins-home>/script
```

> [!info] 建议复习原书图表：第 567 页 - 图 15-7 Script Console item on the Manage Jenkins page
> 核心结论：Script Console 属于 **Manage Jenkins** 页面中的一项，是“管理员级”工具；任何能打开它的人等同于拥有在 Jenkins 主节点上执行任意 Groovy 的权限。

- 控制台本身很简单：一个**文本输入区**用来输入代码，底部一个 **Run 按钮**；点击 Run 后，**运行结果显示在文本输入区下方**。

> [!info] 建议复习原书图表：第 567 页 - 图 15-8 Listing out the installed plugins
> 核心结论：脚本控制台页面自带的示例（列出系统已安装插件）一行 Groovy 即可完成，典型写法是遍历 `Jenkins.instance.pluginManager.plugins` 并打印 `getShortName()` / `getVersion()`。

- 使用控制台时要注意：**它隐式地拥有所有插件中的类的访问权限**，因此通常**不需要 import 任何东西**（除非是特殊类，例如后续示例中用到的那些）。

> [!info] 建议复习原书图表：第 568 页 - 图 15-9 Using the Script Console to get the default timeout
> 核心结论：通过脚本控制台可以读取**当前会话的默认超时（session timeout）**；图 15-9 展示的是取回该值的脚本与其输出。

- 也可以通过控制台**为当前会话修改值**。例如想把默认超时临时改成一小时，可在控制台执行：

```groovy
import org.kohsuke.stapler.Stapler;
Stapler.getCurrentRequest().getSession().setMaxInactiveInterval(3600)
```

> [!note] Stapler 是什么？
> 原书专门解释了 `Stapler`（它在 Jenkins 中多处可见）。官网描述：**“Stapler 是一个把你的应用对象‘装订（staples）’到 URL 上的库，使编写 web 应用更容易。Stapler 的核心思想是为你的对象自动分配 URL，从而创建直观的 URL 层级。”**

> [!warning] 脚本控制台的双刃剑
> - 它能做的远超“读一个值”：可以创建/删除 job、修改全局配置、甚至执行系统命令。
> - 它**只能影响当前会话**（如 `setMaxInactiveInterval`），重启即失效。
> - 不要把它当常规运维入口；生产环境应对 `/script` 做严格权限收敛。

###### Changing the Default Timeout

- 如上所述，可以通过 Script Console **修改当前会话**的默认超时。
- 若想在**启动时**就改变默认超时，有两个选项：

| 方式 | 做法 |
|---|---|
| 通过运行 WAR 文件的命令启动 | 在调用中加入 `--sessionTimeout=<minutes>` 参数 |
| 其他启动方式 | 修改 Jenkins `war/WEB-INF/web.xml` 中的 `session-config` 段，加入 `session-timeout` 值 |

```xml
  <session-config>
    <session-timeout>1440</session-timeout>
  </session-config>
```

#### Summary（p569）

本章覆盖了**除 web 界面之外的、与 Jenkins 交互的若干替代方式**：

| 接口 | 关键点 | 适用场景 |
|---|---|---|
| 直接 SSH 接口 | 需在 Jenkins 中启用 SSH Server；只支持**命令子集** | 服务器本机快速操作 |
| CLI client JAR（`jenkins-cli.jar`） | 需下载 JAR；HTTP / SSH /（已弃用的）Remoting 模式 | 简单脚本化、命令行批处理 |
| REST API | XML / JSON / Python 三种格式；`depth` + `tree` 过滤；crumb + token 触发构建 | 与外部系统集成、取数/触发 |
| Script Console | 任意 Groovy 在服务端运行；隐式可访问所有插件类 | 试探系统属性、临时修改会话值 |

> [!abstract] 本章定位
> 原书提醒：这些接口**都需要一定的前期设置**，但对于“快速的命令行需求或简单脚本”是能提供价值的。REST API 更像是**一个受限的 REST 接口**，而不是能访问所有对象的完整 API——但在确实需要这类接口的场合很有用。

> [!tip] 下一章预告
> 最后一章将讨论**如何排查 Jenkins 2 中执行 pipeline 时可能遇到的问题**。

### 第 16 章 Troubleshooting（p571）

> [!abstract] 本章主旨
> 迁移到 Jenkins 2 可能伴随陡峭的学习曲线。本章试图解释一些**常见的或较复杂的问题**，或把你指向书中其他已解释这些问题的章节。原书明确说明：本章**更像是技巧与流程的杂集，而非连贯的信息流**——这是有意设计的，因为排查问题的最佳方法随场景差异很大。

#### Diving into Pipeline Steps（p571）

- **Stage View** 提供了对 pipeline 各片段的一定程度的分离与细节，但有时需要**在更低的层级（step）上检视处理过程**来排障。**Pipeline Steps 视图**就提供了这个能力。

**进入 Pipeline Steps 视图的步骤：**

1. 先进入某一次构建的输出页面。可以用如下形式的 URL：
   ```
   http://<jenkins-location>/job/<job-name>/<build-number>
   ```
   或者直接在 Stage View 页面的 **Build History** 区点击构建号，进入该构建的输出页。
2. 在该页面**左侧菜单**中，会有一个 **Pipeline Steps** 条目。

> [!info] 建议复习原书图表：第 572 页 - 图 16-1 The menu item to get to the Pipeline Steps screen
> 核心结论：Pipeline Steps 不在顶部导航，而在**单次构建输出页的左侧菜单**里——很多人找不到它就是因为只在 job 主页找。

3. 点击后进入按 step 拆解 pipeline 的屏幕。**每一行代表一个 step**（图 16-2）。

| 行内字段 | 含义 |
|---|---|
| 第一个字段 | step 名称 + 执行耗时；这段文字**同时是一个链接**，指向关于该 step 的一个更通用但内容很稀疏的说明页 |
| 右侧：arguments | 该 step **收到的参数** |
| 右侧：屏幕图标 | 链接到**控制台输出**（仅当该 step 有意义时才有） |
| 右侧：状态指示 | 该 step **成功还是失败** |

> [!info] 建议复习原书图表：第 572 页 - 图 16-2 The Pipeline Steps screen
> 核心结论：Pipeline Steps 把一次构建**从“stage 粒度”细化到“step 粒度”**，每行都带**耗时**，因此能一眼看出时间花在哪个 step 上。

- 借助这些数据点，你可以：
  - **验证 step 是否拿到了预期的参数**；
  - **看出哪些 step 耗时最多/最少**；
  - **只查看与某个特定 step 相关的那部分控制台输出**。

> [!info] 建议复习原书图表：第 573 页 - 图 16-3 Console output limited to the selected step
> 核心结论：点击某个（失败的）step 的控制台输出图标，控制台日志会被**裁剪到仅该 step 的输出**——这是排查长日志时最省力的入口。

> [!tip] 从 web 界面进入 Workspace 的唯一路径（Jenkins 2 的变化）
> 这是一个**易踩的坑**：Jenkins 2 之前，构建输出页上有 **Workspace** 链接；**该链接在此页面上不再展示**。现在必须**通过 Pipeline Steps 区域深入**才能找到它。步骤：
> 1. 由于 workspace 与**节点**关联，先点击与**分配节点（allocate node）**相关的 pipeline step 的控制台输出图标（图 16-4）。
> 2. 进入该 step 的主屏幕后，**左侧菜单**中可见 workspace 链接（图 16-5）。
> 3. 点击该链接进入 workspace 顶层（图 16-6/16-7），可用链接逐层下钻，也可在**文本框中输入相对路径**，点击文本框末端的箭头直接跳转。

> [!info] 建议复习原书图表：第 573-574 页 - 图 16-4 / 16-5 / 16-6 / 16-7
> 核心结论：**“allocate node” step → 其 step 主屏 → 左侧 Workspace 链接 → workspace 顶层 → 输入相对路径直达**。这四张图连起来就是 Jenkins 2 中从 Web 浏览 workspace 的完整路径。

- 以这种方式浏览 workspace，是**发现“哪些地方与你的预期不符”、进而帮助揭示问题根因**的另一种途径。

> [!question] 什么时候该用 Pipeline Steps 而不是看日志？
> - 想确认 **step 实际收到的参数**（尤其是变量插值后的真实值）→ Pipeline Steps。
> - 想对比 **各 step 耗时**定位慢点 → Pipeline Steps。
> - 想看完整执行流与报错上下文 → 控制台日志。
> - 想确认 **磁盘上产物/源码的真实状态** → Workspace（经上述路径进入）。

- 有些问题*不是*由 step 在 pipeline 中的组织或使用方式引起的，而是因为**试图使用不可序列化（not serializable，即无法保存其状态）的 step、方法或库**——这违反了 Jenkins 2 的一项要求。处理序列化相关的错误与问题就是下一节的主题。

#### Dealing with Serialization Errors（p575）

- Jenkins pipeline 的特性之一是**能从重启中恢复**。其实现方式是：在 pipeline 执行时**转换控制流的方式**，并**定期把 pipeline 的状态写入磁盘**，从而在需要时有可用于重启的数据。
- 为了让这个机制有效工作，pipeline **必须使用本身可序列化的对象和方法**；但并非所有方法和对象都是可序列化的。因此你可能会遇到 pipeline 因某个东西不可序列化而无法执行的情况。

> [!warning] 根因一句话
> **“能重启恢复” 与 “任意 Java/Groovy 对象都能用” 是不可兼得的。** Jenkins 选择了前者，代价就是你写的 pipeline 代码必须整体可序列化。

##### Continuous Passing Style（p575）

- **Continuous Passing Style（CPS，连续传递风格）** 是一种（函数式）编程风格：程序的控制状态（即“continuation，续延”）在**每一次“操作”之后被传递给另一个函数**。
- 这意味着**调用函数必须定义一个处理返回值的过程（函数）**，以便控制权可以传递给它。
- 在 Jenkins pipeline 中，**Groovy 代码与 DSL step 在程序编译时被转换成这种风格**。
- 这类执行方式的好处是：**程序状态更容易在函数之间被跟踪**。
- 为了支持这种能力，**pipeline 中的所有语言特性都必须是可序列化的**。

```mermaid
flowchart LR
  A[Groovy / DSL 源码] --> B[CPS 变换<br/>groovy-cps]
  B --> C[每一步后写状态到磁盘]
  C --> D[Jenkins 重启]
  D --> E[从磁盘恢复 continuation 继续执行]
  B --> F[要求: 所有对象可序列化]
  F --> G[否则 NotSerializableException]
```

##### Serializing Pipelines（p575）

- 在 Jenkins pipeline 中，**每执行完一个 step 之后**（某些情况下，在**会进行外部调用的 step 执行过程中**），Jenkins 会把**运行中的 pipeline 的状态写入磁盘**。这份数据随后可用于**从该点恢复**。
- 从编程视角看：

| 类别 | 是否可序列化 | 例子 |
|---|---|---|
| 简单“静态”类型 | ✅ 可序列化 | 数字、字符串 |
| “瞬态（Transient）”类型 | ❌ 不可序列化 | 到构建节点的连接、网络连接、构建日志的句柄 |

- **局部变量的值、循环中的位置等**都会作为状态的一部分被写出。
- 粗略地说：**指向可能在外部发生变化的条目的局部变量是不可序列化的**，因此在 pipeline 中使用需要特殊处理；**返回值不可序列化的方法**同样如此。

> [!note] 为什么要连“循环位置”都写？
> 因为 CPS 把循环也变成了 continuation。恢复时不仅要恢复变量值，还要恢复**“执行到循环的第几次”**这个控制点——这就是 CPS 变换的必然结果，也是为什么 `each {}` 这类闭包会遇到麻烦（见后文 Unsupported Operations）。

##### NotSerializableException（p576）

- 除了那些基本类型本身不可序列化之外，**Java/Groovy 方法也可能返回不可序列化的类型**。事实上，**方法返回的类型是否可序列化，甚至会在版本之间发生变化**。
- 一个常被引用（oft-quoted）的例子是用于解析 JSON 数据的 **`JsonSlurper`** 类。在 Groovy 的一个较新版本中，该方法**从返回 `HashMap` 改为返回 `LazyMap`**——后者**不被认为是线程安全的，且不可序列化**。

- 下面这段 pipeline 试图使用该方法：

```groovy
import groovy.json.JsonSlurper
node ('worker_node1') {
   def data = new JsonSlurper().parseText(readFile
          ("/home/diyuser2/output.json")
   )
}
```

- 执行该 pipeline 时，Jenkins 会报 **NotSerializableException**：

```
Started by user Jenkins 2 user
[Pipeline] node
Running on worker_node1 in /home/jenkins2/worker_node3/workspace
/jsonslurper
[Pipeline] {
[Pipeline] readFile
[Pipeline] }
[Pipeline] // node
[Pipeline] End of Pipeline
an exception which occurred:
    in field com.cloudbees.groovy.cps.impl.FunctionCallBlock
$ContinuationImpl.lhs
    in object com.cloudbees.groovy.cps.impl.FunctionCallBlock
$ContinuationImpl@75d2062
    in field com.cloudbees.groovy.cps.impl.ContinuationPtr
$ContinuationImpl.target
    in object com.cloudbees.groovy.cps.impl.ContinuationPtr
$ContinuationImpl@185bb0e8
    in field com.cloudbees.groovy.cps.impl.CallEnv.returnAddress
    in object com.cloudbees.groovy.cps.impl.FunctionCallEnv@5fa2cf60
    in field com.cloudbees.groovy.cps.Continuable.e
    in object com.cloudbees.groovy.cps.Continuable@65c6f676
    in field org.jenkinsci.plugins.workflow.cps.CpsThread.program
    in object org.jenkinsci.plugins.workflow.cps.CpsThread@24364d40
    in field org.jenkinsci.plugins.workflow.cps.CpsThreadGroup.threads
    in object org.jenkinsci.plugins.workflow.cps.CpsThreadGroup@609b17a6
    in object org.jenkinsci.plugins.workflow.cps.CpsThreadGroup@609b17a6
Caused: java.io.NotSerializableException: groovy.json.JsonSlurper
```

> [!tip] 怎么读这段堆栈
> - 决定性的一行永远是最后一行：**`Caused: java.io.NotSerializableException: <类名>`**——`<类名>` 就是罪魁祸首。
> - 上面那一长串 `in field ... in object ...` 是 **CPS continuation 链**，看起来吓人但**几乎不含排障信息**；原书也提醒注意堆栈里这些 **Continuous Passing Style 的引用**。
> - 看到 `com.cloudbees.groovy.cps.*` / `org.jenkinsci.plugins.workflow.cps.*` 基本就可以确定是 **CPS/序列化**问题，而不是业务逻辑问题。

##### Handling Nonserializable Errors（p577）

面对这类错误，有**几种不同的处理思路**（按优先级排序）：

1. **如果可行，换一种不涉及该不可序列化条目的方式或类**。
   - 例如：Groovy 语言提供了 **`JsonSlurperClassic`** 方法，支持**旧有（legacy）行为**（返回可序列化的类型）。
2. **考虑某个 pipeline DSL step 能否提供所需功能**。
   - 例如：安装 **Pipeline Utility Steps** 插件后，就有 **`readJSON`** step 可用。
3. **如果前两种都不可行，把该局部变量的使用移到 pipeline/node 块之外的独立方法中，并用特殊注解 `@NonCPS` 标注它**。

> [!abstract] `@NonCPS` 的语义
> 当一个方法被标注 `@NonCPS` 时，这告诉 Jenkins：**该方法是“原生（native）”方法**——即由**通常的 Groovy 运行时**执行，而**不作为 pipeline DSL 被处理**。
> - 因此，**局部变量的值不会被写入磁盘**，于是**任何类型的局部变量都可以使用**。
> - 但有个警告：**由于该方法不会作为 pipeline 的一部分被处理，你不能保证能在其中安全地调用 pipeline DSL**。

- 把原始示例中的不可序列化代码移出去后，可能变成这样：

```groovy
import groovy.json.JsonSlurper
@NonCPS
def getJSON(def sourceFile) {
     new JsonSlurper().parseText(sourceFile)
}
node ('worker_node1') {
    def data = getJSON(readFile("/home/diyuser2/output.json"))
}
```

> [!tip] 为什么这样就好了？
> 关键不在于 `@NonCPS` 让 `JsonSlurper` 变可序列化，而在于 **`JsonSlurper` 实例的生命周期被限制在一次原生方法调用内**：方法返回时它已被丢弃，其状态**不需要**被写入磁盘。方法返回的 `data`（`LazyMap`）在原书示例中仍被赋给局部变量——实际生产中建议**在 `@NonCPS` 方法内就把结果转成可序列化的基本类型/字符串**再返回。

- 即使用 `@NonCPS` 标注的函数中，也要**小心从不可序列化类声明的条目的作用域**。例如，假设我们在 `getJSON` 例程中使用了 Java **`Matcher`** 类（一个不可序列化类型）的局部变量：

```groovy
import groovy.json.JsonSlurper
@NonCPS
def getJSON(def sourceFile) {
      def MY_REGEX = /.*.json/
      match = (sourceFile =~ MY_REGEX)
      // handle matching filename decision logic
      //  ...
      new JsonSlurper().parseText(sourceFile)
}
node ('worker_node1') {
    def data = getJSON(readFile("/home/diyuser2/output.json"))
}
```

- 我们会得到错误，因为 **`Matcher` 被实例化了且不可序列化**：

```
an exception which occurred:
    in field groovy.lang.Closure.delegate
    in object org.jenkinsci.plugins.workflow.cps.CpsClosure2@520a8955
    in field org.jenkinsci.plugins.workflow.cps.CpsThreadGroup.closures
    in object org.jenkinsci.plugins.workflow.cps.CpsThreadGroup@7a0701d5
    in object org.jenkinsci.plugins.workflow.cps.CpsThreadGroup@7a0701d5
Caused: java.io.NotSerializableException: java.util.regex.Matcher
```

> [!warning] 为什么 `@NonCPS` 里还会炸？
> 因为 `match` 是**没有用 `def` 声明**的变量，Groovy 会把它放进 **`Binding`（脚本全局作用域）**，而 `CpsThreadGroup.closures` 会持有它——它**逃出了方法作用域**，于是仍然被序列化。这解释了为什么堆栈里出现的是 `groovy.lang.Closure.delegate` 而不是方法内的局部变量。
> 修复办法（原书给出的思路）：**在离开函数前把该变量“去实例化（uninstantiating）”**，即加一行 `match = null`：

```groovy
import groovy.json.JsonSlurper
@NonCPS
def getJSON(def sourceFile) {
      def MY_REGEX = /.*.json/
      match = (sourceFile =~ MY_REGEX)
      // handle matching logic
      // ...
      new JsonSlurper().parseText(sourceFile)
      match = null
}
node ('worker_node1') {
    def data = getJSON(readFile("/home/diyuser2/output.json"))
}
```

> [!tip] 更稳妥的写法
> 与其靠 `match = null`，不如**始终用 `def` 声明局部变量**（`def match = ...`），让变量留在方法栈帧内。原书此处展示的是“事后补救”，日常写 **共享库** 时应优先避免变量逃逸到 Binding。

- 如果你的代码**适合更通用的使用或需要被抽象出去**，可以**把它放进共享库**（参见第 6 章关于如何创建、配置和使用共享库的细节）。

- 例如，可以把该函数放到共享库结构中 **`vars` 全局变量区**：

```groovy
import groovy.json.JsonSlurper
def call(sourceFile) {
   new JsonSlurper().parseText(sourceFile)
}
```

- 把这段共享库代码推送到一个仓库，再在 Jenkins 中把它配置为**全局共享库 `Utilities`**，然后 pipeline 就可以加载该库并**安全地调用该方法**：

```groovy
@Library('Utilities')_
node ('worker_node1') {
    def data = getJSON(readFile("/home/diyuser2/output.json"))
}
```

> [!note] 共享库为什么天然安全？
> `vars/` 下的全局函数**默认就是原生方法（不需要也不应写 `@NonCPS`）**，它们以普通 Groovy 执行。因此把 `JsonSlurper` 之类的用法收进共享库，是**兼容性最好、也不会污染 Jenkinsfile**的做法。

#### Identifying the Line in Your Script that Caused an Error（p579）

- 有时执行 pipeline 时，**很难精确定位真正导致错误的那一行**。考虑下面这段 pipeline 代码（左侧为行号）：

```groovy
1. pipeline {
2.    agent any
3.   
4.    stages {
5.        stage('loop') {
6.            steps {
7.                script {
8.
9.                    def x = ['a', 'b', c, d]
10.                    println x
11.                    x.each { println it }
12.                }
13.            }
14.        }
15.    }
16. }
```

- 尝试运行它，会得到类似下面的输出：

```
[Pipeline] End of Pipeline
groovy.lang.MissingPropertyException: No such property: c for class: 
groovy.lang.Binding
    at groovy.lang.Binding.getVariable(Binding.java:63)
    at org.jenkinsci.plugins.scriptsecurity.sandbox.groovy.SandboxIntercept...
    at org.kohsuke.groovy.sandbox.impl.Checker$6.call(Checker.java:284)
    at org.kohsuke.groovy.sandbox.impl.Checker.checkedGetProperty(Checker.j...
    at org.kohsuke.groovy.sandbox.impl.Checker.checkedGetProperty(Checker.j...
    at org.kohsuke.groovy.sandbox.impl.Checker.checkedGetProperty(Checker.j...
    at org.kohsuke.groovy.sandbox.impl.Checker.checkedGetProperty(Checker.j...
    at com.cloudbees.groovy.cps.sandbox.SandboxInvoker.getProperty(SandboxI...
    at com.cloudbees.groovy.cps.impl.PropertyAccessBlock.rawGet(PropertyAcc...
    at WorkflowScript.run(WorkflowScript:9)
    at ___cps.transform___(Native Method)
    at com.cloudbees.groovy.cps.impl.PropertyishBlock$ContinuationImpl.get(...
    at com.cloudbees.groovy.cps.LValueBlock$GetAdapter.receive(LValueBlock....
    at com.cloudbees.groovy.cps.impl.PropertyishBlock$ContinuationImpl.fixN...
    at sun.reflect.GeneratedMethodAccessor676.invoke(Unknown Source)
    at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAcce...
    at java.lang.reflect.Method.invoke(Method.java:498)
```

> [!tip] ★ 排障关键技巧：找 `WorkflowScript`
> 面对这种输出，快速定位出问题的行很有挑战。**关键在于找到包含 `WorkflowScript` 的那一行**：
> ```
> at WorkflowScript.run(WorkflowScript:9)
> ```
> 该行会给出脚本失败处的**确切行号**（本例中是**第 9 行**）。
> 其他 `com.cloudbees.groovy.cps.*`、`groovy.sandbox.*` 的帧都是 CPS/沙箱基础设施，**对定位业务代码没有帮助**。

> [!note] 本例的真实原因
> 第 9 行 `def x = ['a', 'b', c, d]` 中的 `c`、`d` **没有加引号**，Groovy 把它们当作**变量**去 `Binding` 中查找，于是抛出 `MissingPropertyException: No such property: c`。正确写法应为 `['a', 'b', 'c', 'd']`。

- 知道行号是调试的第一步（比如找出异常是在哪里被抛出的）。但**异常有时是预期的、且是有用的**。

#### Handling Exceptions in a Pipeline（p580）

- 为确保 Scripted Pipeline 代码中抛出的异常被处理，可以使用**标准的 `try-catch-finally`** 处理——这与任何 Java 或 Groovy 代码相同。

```groovy
node {
    try {
        sh 'might-fail.sh'
    } catch (err) {
        echo "Caught: ${err}"
    } finally {
        echo 'always runs'
    }
}
```

- 不过，Jenkins pipeline 语法还提供了一种**更高级的异常处理方式：`catchError`**。
  - `catchError` 块提供了一种**检测到异常并改变整体构建状态、但仍然继续处理**的方式。
  - 使用 `catchError` 构造时：**如果某段代码抛出异常，构建被标记为失败，但 pipeline 中的代码会从 `catchError` 块之后的语句继续执行**。

```groovy
node {
    catchError {
        sh 'might-fail.sh'
    }
    echo 'this still runs'   // 即使上面失败，仍会执行；但构建最终标记为 FAILURE
}
```

> [!tip] `catchError` vs `try-catch`
> - `try-catch`：你**自己吞掉**异常 → 构建结果**不受影响**（默认仍是 SUCCESS）。
> - `catchError`：Jenkins **记录**异常并**把构建标记为 FAILURE**，但**不中断后续步骤**。
> - 想要“**失败但不阻断、最后统一汇总**”（例如测试/静态检查阶段），用 `catchError`；想要“**失败就重试或降级**”，用 `try-catch`。
> - 详见第 100 页 “Post-Processing” 中的更多细节与示例。

> [!question] 那 Declarative Pipeline 呢？
> 上述方式在 Scripted Pipeline 中可以自由使用 Groovy 及类 Groovy 构造，因此工作良好。但**在 Declarative Pipeline 中如何使用 Groovy 代码和构造？** 有多种方式，取决于场景的最佳契合——这正是下一节的内容。

#### Using Nondeclarative Code Within a Declarative Pipeline（p581）

- 顾名思义，**Declarative Pipeline** 的格式依赖于**结构良好的区段与声明（sections and declarations）**。但有时你需要包含**不符合声明式模型的代码**——例如**声明一个变量并对它赋值**。

- 一个更具体的例子：当前 **Artifactory 插件页面**推荐在 pipeline 中使用这类语法来操作 Artifactory 实例：

```groovy
def server = Artifactory.server 'my-server-id'
```

- 然后你就可以在 pipeline 其他需要集成的地方使用这个 `server` 实例。然而，**以这种方式定义变量不是声明式语法，在 Declarative Pipeline 中不合法**。

- 假设你的 Declarative Pipeline 中有如下代码：

```groovy
stage ('Artifactory') {
     steps {
         def server = Artifactory.server 'my-server-id
```

- Jenkins 会报类似下面的错误：

```
org.codehaus.groovy.control.MultipleCompilationErrorsException: startup failed:
WorkflowScript: 6: Expected a step @ line 6, column 17.
 def server = Artifactory.server 'my-server-id'
 ^
```

> [!warning] 原书疑似笔误
> 上例中 `Artifactory.server 'my-server-id` 的**右单引号缺失**（应为 `'my-server-id'`）。原书此处排版如此，实际代码必须成对的引号才能通过编译。

- 对于“无法在 Declarative Pipeline 中定义条目”这一限制，有**多种绕过方式**：

| # | 方案 | 说明 | 代价 / 注意 |
|---|---|---|---|
| 1 | 检查插件是否有**更新版本**更好支持声明式语法 | 去插件网页确认 | 成本最低，优先尝试 |
| 2 | **改用 Scripted Pipeline** | 可以做任何你需要的定义 | 需要修改 pipeline 的**整个结构**，代价高 |
| 3 | 把这类代码放进**外部函数**，在 pipeline 块之外调用 | 见下方代码 | 结构清晰，但函数仍在 Jenkinsfile 中 |
| 4 | 把代码放在 **pipeline 块开始之前** | 见下方代码 | 原书提醒：**不保证在未来版本中仍然合法** |
| 5 | 使用 **`script` 块** | 声明式语法支持的构造 | **最直接干净**；但块内实例**无法在块外访问** |
| 6 | 使用**共享库** | 把非声明式代码封装成函数 | **首选方案**：pipeline 脚本中不含任何非声明式代码 |

**方案 3：外部函数（在 pipeline 块之外定义）**

```groovy
stage ('Artifactory') {
    steps {
       handleArtifacts()
   }
}  // end of pipeline block
def handleArtifacts() {
    def server = Artifactory.server 'my-server-id'
    // do processing
}
```

**方案 4：放在 pipeline 块之前**

```groovy
def server = Artifactory.server 'LocalArtifactory'
server.username = "my-username"
pipeline {
    agent any
    stages {
        stage ('Artifactory') {
            steps {
              echo "${server.username}"
             ...         
```

> [!warning] 但不能在 pipeline 块内做赋值
> 下面这样是**不允许**的：

```groovy
def server = Artifactory.server 'my-server-id'
pipeline {
    agent any
    stages {
        stage ('Artifactory') {
            steps {
                server.username = "my-username"
```

> 声明式语法检查不允许这样做，会给出如下错误：
> ```
> org.codehaus.groovy.control.MultipleCompilationErrorsException: startup failed:
> WorkflowScript: 8: Method calls on objects not allowed outside "script" blocks. @ line 8, column 17.
>  server.username = "my-username"
>  ^
> ```

**方案 5：使用 `script` 块**

```groovy
pipeline {
    agent any
    stages {
        stage ('Artifactory') {
            steps {
                script {
                  def server = Artifactory.server 'my-server-id'
                  server.username = "my-username"
                  <script commands processing>
                }
```

> [!abstract] `script` 块的价值
> 声明式语法支持 **`script` 块**构造，它允许你在 Declarative Pipeline 中使用**任何合法的 pipeline 代码**。这是**把非声明式代码直接放进 Declarative Pipeline 的最干净方式**。

- 注意：**在 `script` 块中实例化的条目，无法在该块之外访问**。例如：

```groovy
pipeline {
    agent any
    stages {
        stage ('Artifactory') {
            steps {
                script {
                  def server = Artifactory.server 'my-server-id'
                  server.username = "my-username"
                }
                echo "${server.username}"
```

- 这会导致如下错误：

```
groovy.lang.MissingPropertyException: No such property: server for 
class: WorkflowScript
```

> [!tip] ★ 绕过 script 块作用域限制（Working Around the Script Scope Limitation）
> 如果你**必须在 `script` 块之外访问块内设置的某个值**，一个选项是：**在该块内把值设置到一个环境变量上**。这样你就可以**在脚本的任何地方访问该环境变量**。（当然，如果该值不应被到处访问，则不适合这样做。）

```groovy
pipeline {
    agent any
    stages {
        stage ('Artifactory') {
            steps {
                script {
                  def server = Artifactory.server 'my-server-id'
                  server.username = "my-username"
                  env.SERVER_USERNAME = server.username
                }
                echo "${SERVER_USERNAME}"
```

**方案 6：共享库（首选）**

- 你可以把非声明式代码**封装进共享库中的一个函数**，然后加载该库并在 Declarative Pipeline 中调用该函数。**这是首选方案，因为它不涉及把任何非声明式代码放进你的 pipeline 脚本**。创建与使用共享库的细节见第 6 章。

> [!warning] ★ 非声明式代码与 Blue Ocean 编辑器
> 除了共享库选项之外，**上述所有方案都涉及把非声明式代码包含进你的 Declarative Pipeline**。你应当意识到：根据你采用的方式不同，**你的代码可能无法在 Blue Ocean pipeline 编辑器中完全可用**。
> - Blue Ocean **与 Declarative Pipeline 及声明式结构强绑定**。
> - 大多数情况下，你**仍然可以看到** pipeline 运行的**可视化呈现**以及**日志等信息**；
> - 但如果其中包含非声明式语法，你可能**无法查看 pipeline 源码，或对其使用实际的编辑功能**。

> [!question] 实践建议排序
> 1. 优先找**支持声明式的插件版本**；
> 2. 其次是**共享库**（既不污染 Jenkinsfile，又完全兼容 Blue Ocean）；
> 3. 临时/局部逻辑用 **`script` 块**（跨块传值走 `env.*`）；
> 4. 仅在确实需要大量 Groovy 时才考虑**退回 Scripted Pipeline**。

#### Unapproved Code (Script and Method Approval)（p584）

- 由于 pipeline 把**运行任意脚本的能力**作为 Jenkins 的关键部分，因此设有**保障措施（safeguards）**确保**只有经过批准的脚本和方法**被使用。

| 访问级别 | 审批方式 |
|---|---|
| **最高访问级别（管理员）** | 可以**创建并运行任何脚本** |
| **非管理员** | 两种方式：**① 管理员手动批准**；**② 在一定情况下由 Groovy Sandbox 环境自动放行** |

- **Groovy Sandbox** 包含一个**白名单（whitelist）**，其中列出了**批准非管理员在脚本中使用的方法**。
  - 如果脚本**在 Sandbox 环境中运行**，那么只要它使用的方法都在白名单上，就**无需手动批准即可继续执行**。
  - 如果脚本**由非管理员运行且不在 Sandbox 环境中运行**，那么它在执行前**需要管理员手动批准**。
  - **即使在 Sandbox 环境中运行**，如果脚本调用了**当前不在白名单上的方法**，这些调用也**需要管理员手动批准**后才能执行。

> [!info] 审批流程图
> ```mermaid
> flowchart TD
>   A[运行脚本] --> B{是否管理员?}
>   B -- 是 --> C[直接执行]
>   B -- 否 --> D{是否在 Groovy Sandbox 中运行?}
>   D -- 否 --> E[需管理员手动批准后才可执行]
>   D -- 是 --> F{调用的方法是否都在白名单?}
>   F -- 是 --> G[自动放行]
>   F -- 否 --> H[这些调用需管理员手动批准]
> ```

- 下面是一个因**尝试使用未批准的 `jsonSlurper` 方法**而产生的错误消息示例：

```
org.jenkinsci.plugins.scriptsecurity.sandbox.RejectedAccessException: unclassi-
fied method groovy.json.JsonSlurper parseText java.io.File
 at org.jenkinsci.plugins.scriptsecurity.sandbox.groovy.SandboxInterceptor.onMe-
thodCall(SandboxInterceptor.java:113)
```

- 另一个错误示例：

```
org.jenkinsci.plugins.scriptsecurity.sandbox.RejectedAccessException: Scripts 
not permitted to use new java.io.File java.lang.String
```

> [!note] 关键类名记忆点
> 看到 **`org.jenkinsci.plugins.scriptsecurity.sandbox.RejectedAccessException`**，第一反应就应是**脚本安全/方法审批**，而不是代码语法错误。

- Jenkins 随后会通过 **In-process Script Approval** 功能**自动发布一个批准请求**。该功能允许**具备相应权限的人**批准调用该函数。
- 第 170 页的 “Controlling Script Security” 包含更多细节，并描述了审批流程是如何实现的。

> [!tip] 与本章前文的呼应
> 本节出现的 `groovy.json.JsonSlurper parseText java.io.File` 正是前面 `NotSerializableException` 示例里同一个类。也就是说 **`JsonSlurper` 有两道坎**：
> 1. **沙箱审批**（本节）→ 去 Manage Jenkins → In-process Script Approval 批准；
> 2. **序列化**（前文）→ 用 `@NonCPS`、`readJSON` step 或 `JsonSlurperClassic`。
> 更省事的做法是直接用 **Pipeline Utility Steps** 插件的 `readJSON`——它两个问题都不会碰上。

#### Unsupported Operations（p585）

- 偶尔你仍会遇到一些**看起来应该在 pipeline 代码中工作、但实际不工作**的操作。在本书写作时，下面这段代码就是这样一个场景的例子：

```groovy
node {
    stage ('iterate') {
        (1..4).each {
          println "Iteration ${it}"
       }
    }
}
```

- Jenkins 对此报告如下错误（原书折行，实际为一条长消息）：

```
java.lang.UnsupportedOperationException: Calling public static java.util.List
  org.codehaus.groovy.runtime.DefaultGroovyMethods.each(java.util.List,
  groovy.lang.Closure) on a CPS-transformed closure is not yet supported (
  JENKINS-26481); encapsulate in a @NonCPS method, or use Java-style loop
```

> [!abstract] 这条报错信息的信息量很高
> 它自带**三个关键信息**：
> 1. **原因**：`each(...)` 被施加在 **CPS-transformed closure** 上；
> 2. **跟踪号**：**`JENKINS-26481`**（可直接去 Jenkins JIRA 查进展）；
> 3. **两个解法**：**把它封装进 `@NonCPS` 方法**，或**改用 Java 风格的循环**。

- 解法示例（Java 风格循环）：

```groovy
node {
    stage ('iterate') {
        for (int i = 1; i <= 4; i++) {
            println "Iteration ${i}"
        }
    }
}
```

> [!tip] 为什么 `for` 可以而 `each {}` 不行？
> `for` 循环在 CPS 变换后可以被拆成可序列化的 continuation；而 `DefaultGroovyMethods.each(List, Closure)` 是一个**在 List 上调用的静态方法**，其闭包在 CPS 变换后的调用形式当时**尚未支持**（JENKINS-26481）。这也是为什么原书反复建议：**pipeline 里优先用 Java 风格循环**。

#### System Logs（p586）

- 如果排障时**其他手段都失败了，系统日志会非常有用**。系统日志在磁盘上可用，也可以通过 **Manage Jenkins 页面上的 System Log 条目**访问。

> [!info] 建议复习原书图表：第 586 页 - 图 16-8 System Log entrypoint
> 核心结论：System Log 是 **Manage Jenkins** 页面上的一个独立入口，**不必登服务器**就能配置与查看 Jenkins 内部日志。

**创建自定义 log recorder 的操作步骤：**

1. 点击 System Log 后，你会看到当前 Jenkins 实例中已设置的 **“log recorders”** 列表——即当前可用的日志（图 16-9）。
2. 你可以打开主日志，或**创建一个新的 log recorder**（选择 **“Add new log recorder”** 按钮）。
3. 在出现的界面中**输入新 log recorder 的名称**（图 16-10）。例如，如果要监控 SSH 密钥认证，可以叫它 **`MyKeyAuthLog`**。
4. 之后，**输入你想记录的条目的全部或部分名称**，然后从列表中选择它（图 16-11）。
5. **选择期望的日志级别**，并保存你的选择。
6. 之后你的新日志就可用了（图 16-12），并且**也会被列在 log recorders 集合中**。

> [!info] 建议复习原书图表：第 586-587 页 - 图 16-9 / 16-10 / 16-11 / 16-12
> 核心结论：**Add new log recorder → 命名 → 按名称片段搜索要记录的 logger → 选级别 → 保存**。用“按名字片段搜索 + 选级别”的方式把噪音日志关掉，是定位 SSH 认证、插件异常这类问题的标准手法。

> [!tip] 常见可开日志的场景
> | 场景 | 建议 logger |
> |---|---|
> | SSH key 认证失败 | `MyKeyAuthLog`（原书示例名），相关 SSH/认证类 |
> | 插件行为异常 | 该插件包名的 logger，级别调 `FINE`/`ALL` |
> | 构建队列/节点分配 | 节点与队列相关 logger |

#### Timestamps（p587）

- 第 7 章曾简要提到 **Timestamper 插件**。它的工作非常简单——**为 job 的控制台输出添加时间戳**。
- 这样做能帮助你弄清楚：**你的 pipeline 在哪里卡住、在哪里消耗大量系统资源、或者在哪里跳过（skipping）了本应处理的事件**。

| Pipeline 类型 | 启用方式 | 代码 |
|---|---|---|
| **Scripted Pipeline** | 用 `timestamps` 块包裹要计时的一段代码 | 见下 |
| **Declarative Pipeline** | 在 `options` 区段中加入 `timestamps()` | `options { timestamps() }` |

```groovy
// Scripted
timestamps {
     <code/steps to time>
}
```

```groovy
// Declarative
options { timestamps() }
```

- **系统时钟与已用时间（elapsed time）的格式**可在 **Configure System** 屏幕的 **Timestamper** 区段中配置。
- 控制台日志中显示哪类时间信息，可以**动态切换**：当你在控制台日志页面时，通过**顶部附近的控件勾选相应选项**即可（图 16-13）。

> [!info] 建议复习原书图表：第 588 页 - 图 16-13 Timestamper options in console output
> 核心结论：时间戳格式**不需要重跑构建**就能切换——控制台日志页顶部控件可在“系统时钟 / 已用时间 / 两者都不要”之间实时切换。

> [!tip] 时间戳的排障价值
> 没有时间戳的控制台日志只能告诉你“**发生了什么**”；有了时间戳才能告诉你“**哪里慢**”。配合 Pipeline Steps 的每步耗时，就能把“慢”精确定位到某个 `sh` 命令或某次网络拉取。

#### Pipeline Durability Settings（p588）

- 正如本书多次讨论的，Jenkins 2 的一个新特性是**对象必须可序列化（能把其状态写入磁盘）**这一能力/要求。这使得节点在发生导致重启的事情时，可以**从中断的地方继续**。
- 虽然这个想法很好也有用，但**实践中如果条目频繁向磁盘写数据，执行有时可能成为瓶颈**。这可以通过诸如**使用 SSD** 之类的策略缓解，但**调优这一行为的需求**已经到了 Jenkins **为其增加额外控制项**的程度。

> [!info] 建议复习原书图表：第 589 页 - 图 16-14 Pipeline durability settings
> 核心结论：从 **Jenkins LTS 2.73（或 weekly 2.62）** 起，**Configure System** 屏幕上新增了用于调优持久化的设置项。如果遇到性能问题，可以调整该设置并尝试其他选项看是否有帮助。

###### Display of Durability Setting

- 在较新的 Jenkins 版本中，你会看到**持久性设置信息显示在控制台输出顶部附近**，如：

```
Started by user Jenkins Admin
Running in Durability level: MAX_SURVIVABILITY
```

- 除 `None`（使用默认值）之外，该设置的可选**级别**如下：

| 级别 | 行为 | 优点 | 缺点 / 适用场景 |
|---|---|---|---|
| **Maximum durability**（最大持久性） | **最频繁地**把**最多的状态信息**写入磁盘 | 磁盘上拥有**最新、最全面**的数据，**最有机会干净地重启/恢复** | **消耗资源最多、最慢**。当你**更看重数据与设置的可恢复性而非性能**时使用。**这是默认策略** |
| **Performance-optimized**（性能优先） | 大幅**削减**用于恢复目的的自动写盘 | **可以加快 pipeline 速度** | 为确保状态已落盘，**必须走一次干净关闭（clean shutdown）**。可类比 Freestyle job 在重启时的行为。适用于**非关键 job**，或**重跑一次即可恢复**的 job |
| **Less durability**（较低持久性） | 以**不保证数据在继续前总是写入磁盘**为代价换取速度 | 因为**写盘次数少**而获得速度——**写入不是原子的**（可理解为把状态数据缓冲起来、周期性成块写出） | 失去少量可靠性：系统**有可能**在数据块写入磁盘前宕机（但实际概率很小） |

> [!warning] 两点重要限制
> 1. 该设置**只适用于 Pipeline 项目**（因为它们是会序列化数据的项目）。**在最坏情况下，你在数据持久化方面也不会比 Freestyle 项目更糟。**
> 2. 在某些情况下**可以覆盖全局设置**。例如，想为某个特定 pipeline 改变它，可以在该 pipeline job 的 **General settings** 中修改。

> [!info] 建议复习原书图表：第 590 页 - 图 16-15 Overriding global durability settings
> 核心结论：持久化级别是**可分级覆盖**的——全局在 Configure System，单个 job 在其 General settings。排查“pipeline 莫名很慢”时，把非关键 job 调成 `PERFORMANCE_OPTIMIZED` 往往立竿见影。

> [!tip] 选型速查
> - 生产关键发布流水线 → **MAX_SURVIVABILITY**（默认）
> - 日常 CI / 可重跑的校验任务 → **PERFORMANCE_OPTIMIZED**
> - 极短、频繁触发的任务 → **LESS_DURABILITY**（但要接受极小概率的状态丢失）
> - 想了解更详细的建议与最佳实践，参见 **scaling pipelines** 文档。

#### Summary（p590）

本章覆盖了排查 Jenkins pipeline 问题时**多种多样的手段**，包括：

| 类别 | 手段 |
|---|---|
| **深入定位** | Pipeline Steps 视图（逐 step 参数、耗时、裁剪后的控制台输出）、Workspace 浏览（经 allocate node step 进入） |
| **定位代码行** | 在堆栈中找 **`WorkflowScript:<行号>`** |
| **序列化问题** | 换类（`JsonSlurperClassic`）、换 step（`readJSON`）、`@NonCPS`、共享库 |
| **异常处理** | `try-catch-finally`、`catchError`（标记失败但继续） |
| **声明式中的非声明式代码** | 升级插件 / 外部函数 / pipeline 块前代码 / `script` 块 + `env.*` / 共享库（首选） |
| **审批与安全** | Groovy Sandbox 白名单、In-process Script Approval |
| **不支持的操作** | 改 Java 风格循环或 `@NonCPS`（JENKINS-26481） |
| **日志与时间** | System Log（自定义 log recorder）、Timestamper（`timestamps {}` / `options { timestamps() }`） |
| **性能** | Pipeline Durability Settings（全局 + 单 job 覆盖） |

> [!abstract] 原书给出的“简单但有效”的排障习惯
> 当然，也有一些**取决于界面的简单做法**可以帮助排障，例如：
> - 如果你需要**更长时间地查看弹出项**，可以**关闭 Auto Refresh**；
> - 或者**临时把 Jenkinsfile 代码迁回 Jenkins 应用中**以便更容易调试。
>
> **还有，别忘了 Replay 功能**——它允许你**快速尝试简单的修改**，看看能否修复问题，或看看某个改动会产生什么效果。
> **记住 Replay 对 Jenkins 中 job 所引用的 Jenkinsfile 同样有效**，因此它能让你**不必为了排障而把 Jenkinsfile 导入进来**。
>
> 总体而言，**经验、知识分享，以及无处不在的 Google 搜索**，会在帮你解决问题与理解细节上发挥很大作用。

> [!note] 全书结语
> 本章把全书带到了终点。原书作者希望本书能为你提供关于 Jenkins 2 的诸多答案，以及可供你自己项目借鉴的示例。

### 附录：原书索引（未展开）（p591）

> [!info] 关于本附录
> 语料第 17617-18855 行是原书的 **Index（索引）**，占 p591-p603（PDF 页）/ 印刷页 563-575。索引为**纯词条 + 页码对照表**（如 `@NonCPS annotation, 549, 557`、`@tmp annotation, 443, 449`、`custom workspaces, 223, 257, 442`），**不含新的知识点**，因此此处**不逐条展开**，仅作记录，便于日后按原书页码反查。

- **索引结构**：先 `Symbols`（`@#`、`@Grab`、`@Library`、`@NonCPS`、`@tmp`、`{}`），再按 A-Z 字母序排列词条。
- **实用价值**：当你在笔记中看到某个主题想回原书定位时，索引给出的页码是**印刷页码**，本笔记标题中的页码为**PDF 页码 = 印刷页码 + 28**，换算后即可在本笔记中定位。

> [!tip] 页码换算速查
> | 类型 | 示例 |
> |---|---|
> | 索引中的页码（印刷页） | `@NonCPS annotation, 549, 557` |
> | 换算到本笔记 | `549 + 28 = p577`、`557 + 28 = p585` |
> | 对应本笔记小节 | `#### Handling Nonserializable Errors（p577）`、`#### Unsupported Operations（p585）` |

#### 关于作者与版本信息（p604）

- **About the Author**：**Brent Laster**，开源技术方向的全球培训师、作者与演讲者，同时是一家顶尖科技公司的资深研发经理；在软件行业从业超过 25 年。
  - 其他著作：**《Professional Git》（Wiley）**、**《Continuous Integration vs. Continuous Delivery vs. Continuous Deployment》（O'Reilly）**。
  - 联系：LinkedIn 或 Twitter **@BrentCLaster**。
- **Colophon（版权页）**：封面动物是**金豺（golden jackal，Canis aureus）**，分布自意大利北部至泰国西部；杂食性食腐与觅食者，在食物充足处可形成最多五只成年个体的群体，社会结构通常围绕**单一配偶对的领地**。印度民间传说中金豺常被描绘为**骗子（trickster）**角色。

> [!note] 全书到此结束
> 本笔记已覆盖原书 **Preface → 第 16 章 Summary → Index → Colophon** 的全部正文结构。

## 复习检查清单

> [!abstract] 使用建议
> 以下 40 题按主题分组。建议**先默答再回笔记对照**；答不出的题目标记后重点回看对应页码小节。

### 一、Jenkins 2 与 Pipeline 基础（第 1-3 章）

1. Jenkins 2 相比 Jenkins 1 最核心的转变是什么？为什么“Pipeline as Code”是这个转变的载体？
2. **Jenkinsfile** 有哪两种语法风格？各自的结构骨架（`node{}` / `pipeline{}`）与适用场景是什么？
3. 说出 **Declarative Pipeline** 的顶层区段：`agent`、`stages`、`stage`、`steps`、`post`、`environment`、`options`、`parameters`、`triggers`、`tools`、`libraries` 各自的作用。
4. `post` 区段支持哪些条件块（`always` / `success` / `failure` / `unstable` / `changed` / `aborted` / `cleanup`）？执行顺序如何？
5. 什么是 **Snippet Generator**？它在从 Freestyle 迁移时的具体用法是什么？
6. **Replay** 功能解决什么问题？它对“job 中引用的 Jenkinsfile”是否也有效？
7. Declarative Pipeline 的**语法校验**有哪几种方式（CLI `declarative-linter`、SSH、`validateDeclarativePipeline`、Web 端）？

### 二、语法与结构（第 4-7 章）

8. Groovy 在 Pipeline 中有哪些**被限制/不推荐**的用法？为什么 pipeline 里更推荐 Java 风格 `for` 循环而不是 `each {}`？
9. `stage`、`steps`、`parallel`、`script` 块之间的嵌套规则是什么？
10. 并行执行有哪几种写法？`parallel` 与 `failFast` 如何配合？
11. **共享库** 的目录结构（`src/`、`vars/`、`resources/`）分别放什么？`vars/` 下的全局函数为何不需要 `@NonCPS`？
12. `@Library('Utilities')_` 中下划线 `_` 的含义是什么？如何指定库版本与“不隐式加载”？
13. 全局变量（Global Variables）与全局函数（Global Functions）在调用形式上有何区别？

### 三、项目类型（第 8 章）

14. Jenkins 2 的主要项目类型有哪些？Freestyle / Maven / Pipeline / External Job / Multiconfiguration / Ivy / Folder / Multibranch Pipeline / GitHub Organization / Bitbucket Team 各自解决什么问题？
15. **Multiconfiguration（矩阵）项目**中的 axis 有哪些类型（Slaves / Label expression / User-defined）？`Combination filter` 怎么写？
16. **External Job** 的适用场景与已知 Java 相关问题是什么？
17. **Folder** 的作用：创建、在其中创建条目、移动已有条目、权限管理分别怎么做？
18. **Multibranch Pipeline** 的 branch indexing 与 “Build Now” 有何区别？
19. **GitHub Organization** 项目需要配置什么 webhook？**Bitbucket Team/Project** 与之差异在哪？

### 四、Blue Ocean（第 9 章）

20. Blue Ocean 的 Dashboard / 项目页 / Run 页各自展示什么？Favorites 如何工作？
21. Run 页的 **Pipeline / Step logs / Combined Steps / Changes / Tests / Artifacts** 六个视图分别提供什么信息？
22. Blue Ocean Editor 创建 pipeline 的流程是什么？保存时会发生什么（提交 Jenkinsfile）？
23. 在 Blue Ocean Editor 中遇到**引号 bug** 与 **Bad substitution** 时应如何处理？
24. 为什么含有非声明式代码的 pipeline 在 Blue Ocean 中“能看运行、不能编辑源码”？

### 五、迁移与转换（第 10 章）

25. 迁移前要做哪些**通用准备**（逻辑与准确性、项目类型、系统、访问、全局配置、插件、共享库）？
26. Freestyle → Scripted Pipeline 的映射思路是什么？`gradle` step 的陷阱是什么？`tool` step 如何使用？
27. 单元测试阶段如何用 `parallel` + `stash`/`unstash` + `cleanWs` + Parallel Test Executor 组织？
28. 集成测试中用 `withCredentials` 传递 MySQL 凭据时需要注意什么（原书示例的命名矛盾）？
29. Scripted → Declarative 的转换步骤有哪些？`libraries` 指令、stages/steps、post-build 分别如何落地？

### 六、操作系统集成（第 11 章）

30. `sh` step 的 `script` / `encoding` / `returnStdout` / `returnStatus` 参数怎么用？`set -e` / `set +e` / `set -x` 如何影响行为？
31. `bat` 与 `powershell` step 的适用场景与参数差异？
32. `isUnix()` 在跨平台 Jenkinsfile 中的典型用法？
33. 环境变量有哪几种设置方式（`env.VAR`、Declarative `environment{}`、`withEnv`）？**EnvInject 插件为什么不兼容**？
34. 工作空间相关：`ws`、`@#`、`@tmp`、`pwd`、`dir`、`deleteDir`、`cleanWs` 分别做什么？`cleanWs` 的 `patterns` 用哪种语法？
35. `readFile` / `writeFile` / `fileExists` 与 **File Operations 插件**的 `fileOperations` 各自适用什么场景？

### 七、分析与制品（第 12-13 章）

36. **SonarQube** 的 rules / Quality Profiles / Quality Gates 三层概念如何区分？
37. `withSonarQubeEnv` + `waitForQualityGate` 的组合用法？webhook 为什么必须配（URL 与名称是什么）？
38. **JaCoCo** 如何在 Pipeline 中集成（`jacoco` step）？覆盖率结果如何回传展示？
39. **Artifactory** 在 Scripted Pipeline 中的核心 API：`Artifactory.server`、`newGradleBuild`、`newMavenBuild`、`deployer`/`resolver`、`buildInfo`、retention、promotion 分别怎么用？
40. `archiveArtifacts` 与 **fingerprint** 的关系是什么？fingerprint 基于什么算法、存在哪里？

### 八、容器与其他接口（第 14-15 章）

41. Docker 作为 **cloud** 与作为 **agent** 两种集成方式的配置差异？`Container Cap` 默认值是多少？如何启用 Docker Remote API（`DOCKER_OPTS`）？
42. Declarative 中 `agent { docker { ... } }` 与 `agent { dockerfile { ... } }` 的**长短语法**区别？`reuseNode` 的作用？
43. Docker Pipeline 全局变量的三类方法：**Application**（`withServer` / `withRegistry` / `withTool`）、**Image**（`inside` / `withRun` 等）、**Container** 各自有哪些？哪些 step 已弃用？
44. CLI 的三种模式（**HTTP / SSH / Remoting**）如何选用？`-auth` 参数支持哪些形式（含 `@file`）？Remoting 模式为何被弃用？
45. REST API 的三种返回格式是什么？`depth` 与 `tree` 参数分别控制什么？为什么建议同时使用？
46. 用 REST API 触发构建的两道门槛是什么（**crumb** 与 **build token**）？带参数的调用如何编码？

### 九、排障（第 16 章）

47. 如何在 Pipeline Steps 视图中确认“step 收到的真实参数”和“各 step 耗时”？
48. Jenkins 2 中**从 web 界面进入 Workspace** 的完整路径是什么？为什么它不像 Jenkins 1 那样直接可见？
49. **CPS（Continuous Passing Style）** 是什么？为什么它要求“所有语言特性可序列化”？
50. 哪些类型可序列化、哪些不可序列化？请各举三例。
51. 遇到 `NotSerializableException` 时的**三种处理思路**（按优先级）是什么？`@NonCPS` 的语义与代价是什么？
52. 为什么即使加了 `@NonCPS`，未用 `def` 声明的变量（如 `match`）仍会抛异常？如何修复？
53. 如何在冗长的 CPS 堆栈中**快速定位出错行号**（关键字是什么）？
54. `try-catch-finally` 与 `catchError` 在“构建最终状态”上的关键差异是什么？
55. 在 Declarative Pipeline 中使用非声明式代码有哪 6 种方案？哪种是首选、哪种代价最高？
56. 为什么 `script` 块内实例化的变量在块外访问会报 `MissingPropertyException`？官方给出的绕过办法是什么？
57. 脚本审批的两条路径是什么（**Groovy Sandbox 白名单** vs **管理员手动批准**）？看到 `RejectedAccessException` 第一反应该是什么？
58. `UnsupportedOperationException ... JENKINS-26481` 描述的是什么问题？报错信息里自带的两个解法是什么？
59. 如何新建一个 **log recorder** 来专门记录 SSH 认证相关日志？
60. Timestamper 在 Scripted 与 Declarative 中分别如何启用？
61. **Pipeline Durability** 有哪三个级别？各自的写盘行为、优缺点与适用场景是什么？该设置的作用范围与覆盖方式？

## 相关笔记

- [[Jenkins2]]
- [[Jenkins 2简介]]
- [[DevOps]]
- [[DevOps实践指南]]
- [[SRE]]
- [[监控]]
- **Jenkinsfile**
- **Declarative Pipeline**
- **Scripted Pipeline**
- **共享库**
- **Blue Ocean**
- **Pipeline Steps**
- **CPS**
- [[Groovy]]
- **Multibranch Pipeline**
- **凭据管理**
- **SonarQube**
- **JaCoCo**
- **Artifactory**
- [[Docker]]

> [!tip] 延伸复习路径
> 本书偏“Jenkins 2 实操”，若要补齐 DevOps 全流程视角，建议配合 [[DevOps实践指南]]（流动 / 反馈 / 持续学习三步法）与 [[SRE]]（可靠性工程）一起复习；监控与可观测性侧可接 [[监控]]。

