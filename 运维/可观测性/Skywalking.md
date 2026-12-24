---
title: "SkyWalking 源码剖析：从剖析 SkyWalking 源码到吃透 APM 核心知识"
source: "极客时间专栏《从剖析 SkyWalking 源码到吃透 APM 核心知识》（徐郡明 / 吴小胖）"
author: "徐郡明（吴小胖）"
tags:
  - 运维/可观测性
  - SkyWalking
  - APM
  - JavaAgent
  - 分布式追踪
  - 复习笔记
date: 2026-09-25
type: review-note
pages: 395
status: 精读完成
rating: 核心必复习
source_chars: 453636
---

# SkyWalking 源码剖析：从剖析 SkyWalking 源码到吃透 APM 核心知识

> [!abstract] 全书主线（一句话版）
> 一门 34 讲 + 4 篇加餐的源码剖析课，目标是**把自己/团队使用的 [[SkyWalking]] 从"会用"提升到"懂顶层架构设计与核心实现原理"**。
> 整门课是一条**自底向上的爬山路线**：
>
> ```
> 【地基工具】 Java Agent(03) → Byte Buddy(04) → OpenTracing 标准(05) → SPI(06) → ES High Level Client(07)
>        ↓
> 【快速上手】 SkyWalking 部署与探针接入(02)
>        ↓
> 【Agent 侧】 源码环境(08) → Agent 启动流程/微内核(09) → 插件原理/无侵入埋点(10) → BootService 地基(11)
>        ↓                    → Trace 落地实现(12,13) → Trace 收集与上报/.grpc&kafka(14)
>        ↓                    → 典型插件：Tomcat(15,16) / Dubbo(17) / toolkit(18)
>        ↓
> 【OAP 侧】   OAP 初始化骨架(19) → Configuration 插件(20) → Cluster 插件(21)
>        ↓                    → register-receiver(22,23) → jvm-receiver(24) → trace-receiver(25,26)
>        ↓                    → query-graphql(27,28,29) → alarm(30) → OAL 语言(31,32)
>        ↓
> 【进阶/工程】 Trace 上报性能优化(33) → Thread Dump 线程级监控(34)
>        ↓
> 【加餐】      DataCarrier(加1) / Server(加2) / 存储体系(加3) / 慢查询处理(加4)
> ```
>
> **一句话看清 SkyWalking 的三段式**：
> **① Agent（Java Agent + Byte Buddy 无侵入增强 + 插件）→ ② OAP（微内核 + receiver-plugin 插件体系 + OAL 流式聚合 + Storage）→ ③ UI（GraphQL 查询）**。
> 而把这三段焊在一起的关键设计贯穿全书：**SPI 微内核 + **BootService** + **ModuleDefine**/**ModuleProvider** + **OAL** + DataCarrier**。

> [!tip] 这门课该怎么读（作者原话）
> - **进中小型企业**：至少学会 SkyWalking **如何使用**；
> - **进有自研 APM 的大中型企业**：必须剖析 SkyWalking **最顶层的架构设计和核心实现原理** —— **"只有深入代码，才能学以致用"**。
> - 作者吐槽网上资料的三个坑：① 只讲概述/简单用法/简单对比，浅尝辄止；② 不展开顶层设计，只介绍部分代码含义，一知半解；③ **对应的 SkyWalking 版本略微陈旧**，直接拿来用会出问题。

> [!warning] 版本时效性标注（必读）
> 本门课剖析的是 **SkyWalking 6.x** 时期的代码（agent 侧 `apm-agent-core` 6.x、OAP 侧 `oap-server` 6.x）。
> 下列内容是**强版本相关**的，复习时务必对照你实际使用的版本验证：
> - `SnifferConfigInitializer` / `SkyWalkingAgent.premain` 的初始化顺序与配置项名；
> - `BootService`（Agent 侧）与后来的 `BootService`(8.x 改名) / `Agent-Plugin` BootService 接口差异；
> - OAP 的 `receiver-plugin` 拆分为 `receiver-*`、`ReceiverModule` 与 `receiver-shared-server` 的方式；
> - **StorageModule / IBatchDAO / H2StorageDAO / StorageEsInstaller** 等类名在 7.x/8.x/9.x 有明显变化；
> - `oal-rt`（OAL runtime）生成代码的包名与产物。
> 凡笔记中出现类名/方法名，均**保留原文原样**，不做版本推断。

---

## 目录概览

| 讲次 | 主题 | 起始页 | 核心问题 |
|---|---|---|---|
| 开篇词 | 为什么必须精通一款 APM | p1 | APM 演进史；为什么选 SkyWalking |
| 第 02 讲 | 链路追踪利器，快速上手 SkyWalking | p5 | 部署 + 探针接入 + UI 三板斧（Trace / 拓扑 / JVM） |
| 第 03 讲 | 掌握 Java Agent | p19 | premain/agentmain、MANIFEST.MF、Instrumentation、Transformer |
| 第 04 讲 | 实战掌握 Byte Buddy | p30 | ElementBuilder / MethodDelegation / Advice / 字节码生成原理 |
| 第 05 讲 | OpenTracing 简介 | p40 | Trace/Span/Reference/SpanContext/Carrier/Inject/Extract |
| 第 06 讲 | SPI 技术 | p48 | JDK SPI vs Dubbo SPI；为什么 SkyWalking 自己实现 SPI |
| 第 07 讲 | Java High Level Client 读写 ES | p55 | RestHighLevelClient、BulkProcessor、Index/Shard、Mapping |
| 第 08 讲 | 搭建 SkyWalking 源码环境 | p67 | 源码拉取、模块结构、编译、IDEA 调试 |
| 第 09 讲 | Agent 启动流程剖析 | p78 | 微内核架构之美：premain → SnifferConfigInitializer → PluginFinder → BootService → bytebuddy → ServiceManager |
| 第 10 讲 | Agent 插件原理 / 无侵入埋点 | p92 | `ClassEnhancePluginDefine` / Witness / InterceptPoint / InstanceMethodsInterceptPoint |
| 第 11 讲 | BootService 核心实现 | p104 | Agent 的地基：BootService SPI、生命周期、默认实现清单 |
| 第 12 讲 | Trace 落地实现（上） | p116 | TraceSegment / AbstractTracingSpan / Entry-Exit-Local |
| 第 13 讲 | Trace 落地实现（下） | p124 | ContextManager / TracingContext / Span 栈 / 异步（Async）API |
| 第 14 讲 | Trace 收集与发送 | p131 | TraceSegmentServiceClient、DataCarrier 缓冲、gRPC/kafka 上报 |
| 第 15 讲 | Tomcat 插件（上） | p136 | DispatcherServlet / TomcatInstrumentation / 入口 span 构造 |
| 第 16 讲 | Tomcat 插件（下） | p142 | 响应埋点、异常捕获、Tomcat 类加载体系对插件的影响 |
| 第 17 讲 | Dubbo 插件 | p151 | ContextCarrier 跨进程传播：inject / extract / 明暗 dubbo 版本适配 |
| 第 18 讲 | toolkit-activation 工具箱 | p159 | `@Trace` / `@Tag` / ActiveSpan / TraceContext 手动埋点 |
| 第 19 讲 | OAP 初始化流程 | p170 | ModuleManager / ModuleDefine / ModuleProvider / BootstrapFlow 六步 |
| 第 20 讲 | Configuration 插件 | p181 | 可插拔接入多种配置中心的实现 |
| 第 21 讲 | Cluster 插件 | p191 | standalone / zookeeper / kubernetes / consul / etcd / nacos |
| 第 22 讲 | register-receiver-plugin（上） | p198 | 服务/实例/Endpoint 注册的模型与流 |
| 第 23 讲 | register-receiver-plugin（下） | p215 | 注册源码实现、心跳、心跳高开销优化 |
| 第 24 讲 | jvm-receiver 插件 | p220 | 除了 Trace 还要有 JVM 监控 |
| 第 25 讲 | trace-receiver 插件（上） | p233 | Trace 段接收、解析、RecordStream |
| 第 26 讲 | trace-receiver 插件（下） | p242 |  SegmentParse / Span 后处理 / 慢查询入口 |
| 第 27 讲 | GraphQL 实战入门 | p260 | REST → GraphQL 的迁移（为 28-29 讲铺路） |
| 第 28 讲 | query-graphql 插件（上） | p272 | UI 背后的英雄：GraphQL Query Provider |
| 第 29 讲 | query-graphql 插件（下） | p286 | TopN 查询、TopologyQuery（nodes/calls）、TraceQuery（queryBasicTraces/queryTrace） |
| 第 30 讲 | alarm 插件 | p298 | 告警规则、滑动窗口、如何避免告警轰炸 |
| 第 31 讲 | OAL 语言（上） | p308 | Antlr4 词法/语法分析、Listener 模式、FreeMarker 模板、OAL metricStatement 语法 |
| 第 32 讲 | OAL 语言（下） | p321 | AnalysisResult 11 步填充、DeepAnalysis、MetricsImplementor.ftl / DispatcherTemplate.ftl、6.3 内置 OAL 引擎 |
| 第 33 讲 | Trace 上报性能优化 | p329 | Kafka 削峰改造：Partition/ISR/HW/LEO、SegmentReportStrategy、KafkaSegmentReporter/Consumer |
| 第 34 讲 | Thread Dump 线程级监控 | p345 | ENABLE_DUMP_FLAG 标记跨进程传播、ThreadMXBean 定时 dump、proto 扩展与查询侧改造 |
| 加餐 1 | DataCarrier 实现详解 | p356 | 轻量级高性能本地缓冲队列（Agent 侧关键基础设施） |
| 加餐 2 | Server 那些事 | p366 | OAP 的 gRPC/HTTP Server 抽象 |
| 加餐 3 | OAP 存储体系剖析 | p376 | StorageModule / DAO / EsDAO / H2DAO / 表结构 |
| 加餐 4 | trace-receiver 番外：慢查询处理 | p390 | DatabaseSlowStatement → TopNDatabaseStatement → TopNWorker（LimitedSizeDataCache 定长 50）→ PersistenceTimer |

---

## 正文

### 开篇词 为什么你必须精通一款 APM（p1）

> [!abstract] 开篇词主线
> 回答三个问题：**① 为什么必须精通一款 APM？② APM 那么多，学哪个？③ 学到什么程度、怎么学？**

#### 开篇词.1 为什么你必须精通一款 APM（p1）

- **APM** = **Application Performance Management（应用性能管理）**，是 **IT 运维管理市场最大的子领域之一**。
- **驱动力**：后端服务架构一次次革新 —— **单层架构 → 多层架构 → 单机服务 → 微服务架构 → 中台架构**。
  **混合、复杂的 IT 环境**使**故障定位、数据统计、性能优化**越来越复杂，运维与开发压力持续增大。

**APM 的三阶段演进（必背时间线）**：

| 阶段 | 监控对象 | 触发因素 |
|---|---|---|
| **最早期的 APM** | **CPU 使用率、I/O、内存资源、网速**等**网络基础设施** | — |
| **中间件时代** | 扩展到**缓存、数据库、MQ** 等各种**基础组件**的性能 | 中间件技术不断发展 |
| **微服务时代** | **监控整个微服务架构下所有服务的性能** | 为快速响应业务变化，系统功能被模块化、部署以**服务集群**为主，**运维管理复杂度爆炸性增长**；需要手段来了解系统行为、分析系统性能，以及时**发现或定位问题、预判系统负载能力** |

> [!note] 结论
> **精通至少一款 APM 系统，已经是运维工程师、开发工程师以及架构师的一项必备技能。**

#### 开篇词.2 APM 那么多，学哪个呢？（p2）

- **答案第一原则**：**企业用哪个就学哪个。**

**国内常见的 APM 选型（原文列举）**：

| 类型 | 代表 |
|---|---|
| **直接用开源产品** | **CAT**（美团开源）、**Zipkin**（Twitter 开源）、**Pinpoint**（韩国开源）、**SkyWalking**（本专栏） |
| 基于开源改造/自研 | 以满足企业需求 |
| 选购商业化 APM 产品 | — |
| **一线大厂多数自研** | **淘宝鹰眼**、**Google Dapper** 等 |

**为什么偏偏选 SkyWalking（作者的六条理由，建议背下来用于选型汇报）**：

| # | 理由 |
|---|---|
| 1 | **基于 OpenTracing 规范**，**专门为微服务架构以及云原生架构而设计**；**2019 年从 Apache 基金会孵化器毕业成为顶级项目** |
| 2 | **大厂广泛使用**：腾讯、阿里云、华为、滴滴、中国电信、中国联通等 |
| 3 | **没有企业束缚，社区活跃，增长势头强劲** |
| 4 | **国人开源，中文文档齐全**（学起来没有语言障碍） |
| 5 | **支持 Java、.Net、Node.js 等多款语言的探针**，并提供 **Dubbo、gRPC、SOFARPC** 等多种开源框架的插件 |
| 6 | **有很多开发者持续向社区提供更多插件**，支持更多组件无缝接入 |

#### 开篇词.3 学到什么程度？怎么学？（p3）

| 目标 | 需要达到的程度 |
|---|---|
| **进中小型企业** | **至少学会 SkyWalking 如何使用** |
| **进有自研 APM 的大中型企业** | **必须剖析 SkyWalking 最顶层的架构设计和核心实现原理** —— **"只有深入代码，才能学以致用"** |

**网上资料常见的三个坑（作者点名）**：

1. **只讲概述**：教你一些简单使用方式，或简单与其他 APM 比较 → **浅尝辄止，不够**；
2. **不展开顶层设计**：只介绍部分代码的实现含义 → **一知半解，无法解决实际问题**；
3. **版本陈旧**：对应版本过旧，**只能作为参考，直接拿来用会出现意想不到的问题**。

**两种常见学习方法及其问题**：

| 方法 | 问题 |
|---|---|
| 找前辈介绍原理与架构 | **学习效果受限于前辈讲解时的状态、以及你当时的学习状态，能吸收多少全看缘分** |
| 直接阅读源码 | 作者给的三条现实的坑：<br>**a.** 遗留系统与开源系统往往**文档不全、需要搭建外部依赖环境**，对新手极不友好 —— **"有 90% 的人在源码环境搭建过程中打了退堂鼓"**；<br>**b.** 自己看源码需要搜集很多资料，而**很多资料是过时或错误的**，干扰学习、浪费时间；<br>**c.** 最要命的：**因为视野有限，自己从头阅读源码时经常会迷失在代码迷宫中**，出现**"不识庐山真面目，只缘身在此山中"** —— 花了大力气阅读与 Debug，**关上 IDEA 之后依然觉得雾里看花** |

#### 开篇词.4 学完能得到什么（p4）

> [!tip] 作者的承诺（四条）
> 除了彻底搞懂 SkyWalking，你还会：
> 1. **获得剖析其他开源项目代码的能力**；
> 2. **获得在实际工作中遇到类似问题沉着应对的能力** —— **"这比学会任何一个知识点都要重要"**；
> 3. **获得面试优势** —— SkyWalking 应用非常广泛，**探讨 SkyWalking 的实现原理可能成为你和面试官的共同话题**；
> 4. **触类旁通** —— SkyWalking 实现了 **[[OpenTracing]] 规范**，理解它的原理之后，使用或理解其他 APM 系统会非常轻松。

---

### 第 02 讲 链路追踪利器，快速上手 SkyWalking（p5）

> [!abstract] 本讲主线
> 一条完整的**环境搭建 → 探针接入 → UI 使用**流水线：
> **ES 6.6.1 + Kibana 6.6.1 + SkyWalking 6.2.0 → 切换到 ES 存储 → 启动 OAP+UI → 开发 demo-provider( Dubbo Provider) 与 demo-webapp(Dubbo Consumer + Web) → 通过 `-javaagent` 接入 → 用 Rocketbot UI 看仪表盘/拓扑图/追踪/告警。**

> [!warning] 原文缺失标注
> 本讲开头写道："**在上一课时中，我们介绍了 SkyWalking 的整体架构以及 Service、Endpoint、ServiceInstance 等核心概念**"。
> **但本语料中并不包含"第 01 讲"这一篇（目录直接从开篇词跳到第 02 讲）。**
> → 因此 **SkyWalking 整体架构图、以及 Service / Endpoint / ServiceInstance 三个概念的定义**在本语料中**缺失**，本笔记不做推测补齐。复习时需另外补第 01 讲或官方文档。

#### 2.1 SkyWalking 环境搭建（p5）

**用到的三个软件包（原文列出的确切版本与下载地址）**：

| 软件包 | 下载地址 |
|---|---|
| `apache-skywalking-apm-6.2.0.tar.gz` | `https://archive.apache.org/dist/skywalking/6.2.0/` |
| `elasticsearch-6.6.1.tar.gz` | `https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-6.6.1.tar.gz` |
| `kibana-6.6.1-darwin-x86_64.tar.gz` | `https://artifacts.elastic.co/downloads/kibana/kibana-6.6.1-darwin-x86_64.tar.gz` |

##### 2.1.1 ElasticSearch 安装（p5）

```bash
tar -zxf elasticsearch-6.6.1.tar.gz      # 解压
cd elasticsearch-6.6.1
./bin/elasticsearch -d                   # 后台启动
tail -f logs/elasticsearch.log           # 查看日志
```

> [!note] 验证方式
> **请求 `localhost:9200`**，能看到返回的那段 JSON 即安装成功。

##### 2.1.2 Kibana 安装（p6）

- **Kibana = 开源的分析和可视化平台**，主要用于和 Elasticsearch 一起工作，**轻松实现 ElasticSearch 的查询和管理**。
- **为什么要装**（作者给的理由很实在）：**这里使用 ElasticSearch 作为 SkyWalking 的后端存储，在后续调试 SkyWalking 源码时，可能会直接查询 ElasticSearch 中的某些索引**，所以一并安装。

```bash
tar -zxf kibana-6.6.1-darwin-x86_64.tar.gz
cd kibana-6.6.1-darwin-x86_64
# 修改 config/kibana.yml：
elasticsearch.hosts: ["http://localhost:9200"]
./bin/kibana      # 启动
```

- 访问 **`http://localhost:5601/`** 进入 Kibana 界面。

##### 2.1.3 SkyWalking 安装与存储切换（p7）

```bash
tar -zxf apache-skywalking-apm-6.2.0.tar.gz
cd apache-skywalking-apm-bin
```

**关键一步：把默认存储从 H2 切换到 ElasticSearch**

> [!warning] 易错点（原文描述得很具体）
> 编辑 **`config/application.yml`**：
> - **把其中 `ElasticSearch` 配置项以及其子项的全部注释去掉**；
> - **把 `h2` 配置项及其子项全部注释掉**。
>
> 这样 SkyWalking 就从默认的存储 **h2** 切换成了 **ElasticSearch**。

```bash
./bin/startup.sh
# 输出：
# SkyWalking OAP started successfully!
# SkyWalking Web Application started successfully!
```

| 日志文件 | 内容 |
|---|---|
| `logs/skywalking-oap-server.log` | SkyWalking OAP 的相关日志 |
| `logs/webapp.log` | UI 项目的相关日志 |

- 访问 **`http://127.0.0.1:8080/`** 即可看到 **SkyWalking 的 Rocketbot UI 界面**。

#### 2.2 SkyWalking Agent 目录结构（p8）

> [!note] Agent 技术本质（一句话）
> **SkyWalking Agent 使用了 **Java Agent** 技术，可以在无需手工埋点的情况下，通过 JVM 接口在运行时将监控代码段插入已有 Java 应用中**，实现对 Java 应用的监控。
> **Agent 会将服务运行过程中获得的监控数据通过 [[gRPC]] 发送给后端的 OAP 集群进行分析和存储。**

**`apache-skywalking-apm-bin/agent` 目录结构（原文原样保留）**：

```text
agent
    ├── activations
    │   ├── apm-toolkit-log4j-1.x-activation-6.2.0.jar
    │   ├── ...
    │   └── apm-toolkit-trace-activation-6.2.0.jar
    ├── config                 # Agent 配置文件
    │   └── agent.config
    ├── logs                   # 日志文件
    ├── optional-plugins       # 可选插件
    │   ├── apm-customize-enhance-plugin-6.2.0.jar
    │   ├── apm-gson-2.x-plugin-6.2.0.jar
    │   └── ... ...
    ├── plugins                # 当前生效插件
    │   ├── apm-activemq-5.x-plugin-6.2.0.jar
    │   ├── tomcat-7.x-8.x-plugin-6.2.0.jar
    │   ├── spring-commons-6.2.0.jar
    │   └── ... ...
    └── skywalking-agent.jar
```

| 目录/文件 | 作用 |
|---|---|
| `config/agent.config` | **SkyWalking Agent 的唯一配置文件** |
| `plugins/` | **存储当前 Agent 生效的插件** |
| `optional-plugins/` | **存储一些可选插件**（**这些插件可能影响整个系统的性能或是有版权问题**）。**如果需要使用这些插件，需将相应 jar 包移动到 `plugins` 目录下** |
| `skywalking-agent.jar` | **Agent 的核心 jar 包**。由它负责：① **读取 `agent.config` 配置文件**；② **加载上述插件 jar 包**；③ **把运行时收集到的 Trace 和 Metrics 数据发送到 OAP 集群** |

> [!warning] 易错点：optional-plugins 不是"自动生效"
> 放在 `optional-plugins` 里的插件**不生效**，必须**手动把 jar 移到 `plugins`** 里。原因原文给了两条：**可能影响性能** 或 **有版权问题**。

#### 2.3 skywalking-demo 示例（p8）

- 搭建 **demo-webapp、demo-provider** 两个 Spring-Boot 项目，并接入 SkyWalking Agent。
- **架构**：**demo-webapp 会通过 Dubbo 远程调用 demo-provider 的接口**，而 **Dubbo 依赖了 Zookeeper**。

##### 2.3.1 Zookeeper 安装（p9）

```bash
tar -zxf zookeeper-3.4.14.tar.gz     # 下载地址 https://archive.apache.org/dist/zookeeper/zookeeper-3.4.14/
cd zookeeper-3.4.14
cp conf/zoo_sample.cfg conf/zoo.cfg  # 拷贝并重命名配置
./bin/zkServer.sh start
```

**启动成功输出**：

```text
ZooKeeper JMX enabled by default
Using config: /Users/xxx/zookeeper-3.4.14/bin/../conf/zoo.cfg   # 配置文件
Starting zookeeper ... STARTED                                  # 启动成功
```

- **项目结构**：在 IDEA 中创建 `skywalking-demo` 项目，其中创建 **demo-api、demo-webapp、demo-provider** 三个 Module。

##### 2.3.2 父 pom 与 demo-api（p10）

**父 `pom.xml`**（指向 `spring-boot-starter-parent`，并把 demo-api 作为公共依赖）：

```xml
<project xmlns=...">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>2.1.1.RELEASE</version>
    </parent>
    <groupId>com.xxx</groupId>
    <artifactId>skywalking-demo</artifactId>
    <packaging>pom</packaging>
    <version>1.0-SNAPSHOT</version>
    <modules>
        <module>demo-api</module>
        <module>demo-webapp</module>
        <module>demo-provider</module>
    </modules>
    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>com.xxx</groupId>
                <artifactId>demo-api</artifactId>
                <version>1.0-SNAPSHOT</version>
            </dependency>
        </dependencies>
    </dependencyManagement>
</project>
```

**demo-api**（Dubbo Provider 与 Consumer 依赖的公共接口）：

```java
public interface HelloService {
    String say(String name) throws Exception;
}
```

##### 2.3.3 demo-provider 模块（p11）

**依赖**：

```xml
<dependencies>
    <!-- 引入公共API接口 -->
    <dependency>
        <groupId>com.xxx</groupId>
        <artifactId>demo-api</artifactId>
        <version>1.0-SNAPSHOT</version>
    </dependency>
    <!-- 引入spring-boot-starter以及dubbo和curator的依赖 -->
    <dependency>
        <groupId>com.alibaba.boot</groupId>
        <artifactId>dubbo-spring-boot-starter</artifactId>
        <version>0.2.0</version>
    </dependency>
    <!-- Spring Boot相关依赖 -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter</artifactId>
    </dependency>
</dependencies>
```

**服务实现（注意故意 sleep 2s 以便观测）**：

```java
@Service
@Component
public class DefaultHelloService implements HelloService {
    public String say(String name) throws Exception{
        Thread.sleep(2000);
        return "hello" + name;
    }
}
```

**`resource/application.yml`**（注册到 Zookeeper 并暴露为 Dubbo Provider）：

```yaml
dubbo:
  application:
    name: demo-provider          # Dubbo Provider 的名字
  registry:
    # 注册中心地址，即前面启动的Zookeeper地址
    address: zookeeper://127.0.0.1:2181
  protocol:
    name: dubbo                  # 指定通信协议
    port: 20880                  # 通信端口，这里指的是与消费者间的通信协议与端口
  provider:
    timeout: 10000               # 配置全局调用服务超时时间，dubbo默认是1s，肯定不够用呀
    retries: 0                   # 不进行重试
    delay: -1
```

**启动类**：

```java
@EnableDubbo // 添加对 Dubbo支持的注解
@SpringBootApplication
public class DemoProviderApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoProviderApplication.class, args);
    }
}
```

##### 2.3.4 Agent 配置的四级覆盖（p12，本讲最重要的考点）

- 把 `apache-skywalking-apm-bin/agent/config` 目录下的 **`agent.config`** 拷贝到 demo-provider 的 `resource` 目录下，并修改：

```properties
# The service name in UI
agent.service_name=${SW_AGENT_NAME:demo-provider}
```

> [!note] `agent.config` 的格式规则
> **agent.config 是一个 KV 结构的配置文件，类似于 properties 文件**。
> **`value` 部分使用 `${}` 包裹，其中使用冒号（`:`）分为两部分**：
> - **前半部分 = 可以覆盖该配置项的系统环境变量名称**；
> - **后半部分 = 默认值**。
>
> 例如上面的 `agent.service_name`：**如果系统环境变量中指定了 `SW_AGENT_NAME` 值（注意，全是大写），则优先使用环境变量中指定的值；如果环境变量未指定，则使用 `demo-provider` 这个默认值。**

**除了系统环境变量，SkyWalking Agent 还支持另外两种覆盖方式**：

| 方式 | 写法 | 说明 |
|---|---|---|
| **① 系统环境变量配置** | `SW_AGENT_NAME=xxx` | 全大写 |
| **② JVM 配置覆盖** | `-Dskywalking.agent.service_name = demo-provider` | **`"skywalking."` 是 SkyWalking 环境变量的默认前缀** |
| **③ 探针（Java Agent）配置覆盖** | `-javaagent:/path/skywalking-agent.jar=agent.service_name=demo-provider` | **默认格式：`-javaagent:agent.jar=[option1]=[value1],[option2]=[value2]`** |

> [!note] 🔥 优先级（必背，从上到下优先级降低）
> ```
> 探针配置  >  JVM配置  >  系统环境变量配置  >  agent.config 文件默认值
> ```

**接入方式**：启动前通过参数告诉 JVM **SkyWalking Agent 配置文件的位置**（IDEA 里配置 VM options）。

**启动后可见的输出（也是排障的第一手依据）**：

```text
# 查找到 agent.config 配置文件
INFO 2020-02-01 12:12:07:574 main SnifferConfigInitializer :  Config file found in ... agent.config.
# 查找到 agent目录
DEBUG 2020-02-01 12:12:07:650 main AgentPackagePath :  The beacon class location is jar:file:/Users/xxx/...
# Dubbo Provider 注册成功
2020-02-01 12:12:16.105  INFO 58600 --- [main] c.a.d.r.zookeeper.ZookeeperRegistry : [DUBBO] Register: dubbo://172.17.32.91:20880/com.xxx.service.HelloService
# demo-provider 启动成功
2020-02-01 12:12:16.269  INFO 58600 --- [main] com.xxx.DemoProviderApplication : Started DemoProviderApplication in 4.635 seconds (JVM running for 9.005)
```

> [!warning] 排障要点
> 启动时**必须先看到 `SnifferConfigInitializer : Config file found in ...` 这一行**，否则说明 `agent.config` 没被找到 → 后面所有配置都走默认值。

##### 2.3.5 demo-webapp 模块（p14）

- 相比 demo-provider，多引入了：
  - **spring-boot 对 Web 开发的依赖**；
  - **SkyWalking 提供的 `apm-toolkit-trace` 依赖，用来获取 TraceId**。

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter</artifactId>
</dependency>
<!-- apm-toolkit-trace 这个依赖主要用来获取 TraceId -->
<dependency>
    <groupId>org.apache.skywalking</groupId>
    <artifactId>apm-toolkit-trace</artifactId>
    <version>6.2.0</version>
</dependency>
```

**两个测试接口**：

| 接口 | 行为 |
|---|---|
| **`/hello/{words}`** | 通过 Dubbo 远程调用 demo-provider 暴露的接口 |
| **`/err`** | **直接抛出 `RuntimeException` 异常**（用于观察 UI 里红色的异常 Trace） |

```java
@RestController
@RequestMapping("/")
public class HelloWorldController {
    @Reference
    private HelloService helloService;

    @GetMapping("/hello/{words}")
    public String hello(@PathVariable("words") String words) throws Exception{
        Thread.sleep(1000);
        // TraceContext 工具类定义在 apm-toolkit-trace 依赖包中
        log.info("traceId:{}", TraceContext.traceId());
        ActiveSpan.tag("hello-trace", words);
        String say = helloService.say(words);
        Thread.sleep(1000);
        return say;
    }

    @GetMapping("/err")
    public String err() {
        String traceId = TraceContext.traceId();
        log.info("traceId:{}", traceId);
        ActiveSpan.tag("error-trace activation", "error");
        throw new RuntimeException("err");
    }
}
```

> [!note] **apm-toolkit-trace** 的三个 API（第 18 讲会展开原理）
> - **`TraceContext.traceId()`** —— 拿到当前 TraceId；
> - **`ActiveSpan.tag(key, value)`** —— 给当前 Span 打 tag。
> 它们定义在 `apm-toolkit-trace` 依赖包中（本讲先会用，原理见第 18 讲）。

**`resources/application.yml`**：

```yaml
server:
  port: 8000
dubbo:
  application:
    name: demo-webapp        # Dubbo Consumer名字
  registry:
    address: zookeeper://127.0.0.1:2181   # 注册中心地址，即 Zookeeper地址
```

- demo-webapp 同样需要在 `resource` 目录下添加 `agent.config`，并修改：

```properties
# The service name in UI
agent.service_name=${SW_AGENT_NAME:demo-webapp}
```

- **验证**：访问 `http://localhost:8000/hello/xxx` 得到正常响应，访问 `http://localhost:8000/err` 得到 **500 响应**，即表示启动成功。
- **这个 demo 的后续用途**：**在后面分析和改造 SkyWalking 源码时，还可以使用 demo-webapp 和 demo-provider 这两个应用来产生 Trace 和 Metrics 数据。**

#### 2.4 SkyWalking Rocketbot 使用（p15）

- 前面执行的 **`./bin/startup.sh` 脚本，除了启动后端 OAP 服务，同时还会启动 SkyWalking Rocketbot**（**位于 `webapp` 目录下的 `skywalking-webapp.jar`**）。

##### 2.4.1 四个主 Tab 与三个维度（p15）

- **顶部有四个主 Tab 页**：**【仪表盘】【拓扑图】【追踪】【告警】**。
- 在【仪表盘】Tab 中，可以选择查询的 **Service（服务）、Endpoint（端点）、ServiceInstance（服务实例）**。
- 维度切换处可选：**Global / Service / Endpoint / Instance**。

**Global 全局视图的五个面板（必背）**：

| 面板 | 作用 |
|---|---|
| **Global Heatmap** | **热力图**，从全局展示了某段时间请求的热度 |
| **Global Percent Response** | 展示全局请求响应时间的 **P99、P95、P75** 等分位数 |
| **Global Brief** | 展示 SkyWalking 能感知到的 **Service、Endpoint 的个数** |
| **Global Top Throughput** | 展示**吞吐量前几名的服务** |
| **Global Top Slow Endpoint** | 展示**耗时前几名的 Endpoint** |

> [!tip] UI 小技巧
> - 点击维度选择处**左边的锁型按钮，可以自定义 Global 面板**；
> - 通过**时间选择框**可以自定义查询时间段。

**Service 维度的六个面板（p16）**：

| 面板 | 内容 |
|---|---|
| Service (Avg) ResponseTime | 指定服务的（平均）耗时 |
| Service (Avg) Throughput | 指定服务的（平均）吞吐量 |
| **Service (Avg) SLA** | 指定服务的（平均）**SLA（Service Level Agreement，服务等级协议）** |
| Service Percent Response | 指定服务响应时间的分位数 |
| Service Slow Endpoint | 指定服务中耗时比较长的 Endpoint 信息 |
| Running ServiceInstance | 指定服务下的实例信息 |

- **Endpoint 面板**：基本功能与 Service 面板类似（原文未展开）。
- **Instance（ServiceInstance）面板（p17）**：展示 **JVM 内存使用情况、GC 次数、GC 耗时、CPU 使用率、ServiceInstance SLA** 等信息。

##### 2.4.2 拓扑图 Tab（p17）

| 交互 | 看到什么 |
|---|---|
| 默认 | **当前整个业务服务的拓扑图** |
| **点击拓扑图中的任意节点** | 该服务的状态信息，包括**响应的平均耗时、SLA** 等 |
| **点击拓扑图中任意一条边** | 该**调用链路**的监控信息，**分别从客户端（上游调用方）和服务端（下游接收方）来观测这条链路**，展示该链路的**耗时、吞吐量、SLA** 等 |

##### 2.4.3 追踪 Tab（p17）

| 区域 | 内容 |
|---|---|
| 查询条件 1、2 | 可指定 **Trace 涉及到的 Service、ServiceInstance、Endpoint 以及 Trace 的状态**（模糊查询）；也可指定 **TraceId 和时间范围**进行精确查询 |
| 结果列表 3 | **Trace 的简略信息** —— 图中 **`/err` 接口这条 Trace 被显示为红色，表示该 Trace 关联的请求出现了异常** |
| 详情 4、5 | **Trace 的具体信息以及所有 Span 信息** |
| 6 | 调整 Span 展示方式的按钮 |
| 点击某个 Span | 展示该 Span 的具体信息 —— 点击 `/err` 相关 Trace 中的 Span，即可看到相应的 **`TRuntimeException` 异常信息** |

##### 2.4.4 告警 Tab（p18）

- 展示 **SkyWalking 发出来的告警信息**，并提供**相应的查询条件和关键字搜索框**。（原理见第 30 讲）

#### 2.5 本讲总结（p18）

- 完成了 **ElasticSearch、Kibana、SkyWalking 等的安装**，搭建了 **skywalking-demo** 项目作为演示示例，上手体验了 **SkyWalking Agent 的接入流程**。
- 介绍了 **Rocketbot UI 的强大功能**：**Service、Endpoint、ServiceInstance 等不同级别的监控**，以及**整个服务的拓扑图、Trace 查询、告警信息查询**。

> [!question] 自测（开篇词 + 第 02 讲）
> 1. APM 的三阶段演进分别监控什么、由什么触发？
> 2. 作者给出的"为什么选 SkyWalking"的六条理由？
> 3. 网上 SkyWalking 资料的三个坑？自己读源码的三个坑（a/b/c）？
> 4. 本讲使用的 SkyWalking / ES / Kibana / Zookeeper 版本各是多少？
> 5. 如何把 SkyWalking 的默认存储从 h2 切换到 ElasticSearch（改哪个文件、怎么改）？
> 6. Agent 目录下 `plugins` 与 `optional-plugins` 的区别？为什么要有后者？
> 7. `skywalking-agent.jar` 的三项职责？
> 8. `agent.config` 的 value 格式 `${ENV:default}` 怎么解读？四种配置方式的优先级顺序？
> 9. 启动时哪一行日志表明 `agent.config` 被正确找到？
> 10. Rocketbot 的四个主 Tab 分别是什么？Global 视图的五个面板？Service 视图的六个面板？
> 11. 拓扑图里点击"节点"与点击"边"分别看到什么？
> 12. `/err` 接口在 UI 的 Trace 列表里是什么颜色、为什么？点击 Span 能看到什么异常？
> 13. `apm-toolkit-trace` 提供了哪两个常用 API？

---

### 第 03 讲 掌握 Java Agent 真的可以为所欲为？（p19）

> [!abstract] 本讲主线
> 回答"为什么 `-javaagent` 一行就能让 SkyWalking 生效、一行 Java 代码都不用改"：
> **Java Agent（JDK 1.5 引入）= `java` 命令的一个参数 `-javaagent`**，它本质是 **"main() 函数之前的一个拦截器"**。
> 本讲四个 Demo 层层递进：**① 最小 premain → ② Instrumentation + ClassFileTransformer 替换类定义 → ③ Java Agent + Byte Buddy 统计方法耗时 → ④ Attach API / agentmain 动态附着**。
>
> **一句话结论**：**premain（启动期）+ Instrumentation（操作类定义）+ Transformer（改字节码）** 三者合起来，就是 SkyWalking **无侵入埋点**的地基。

> [!tip] 与本课程的关系
> 作者在结尾明确：**"在 SkyWalking Agent 中并没有使用到 Attach API"** —— Attach API 只是作为 Java Agent 的扩展让你了解。
> 所以本讲真正要吃透的是 **premain + Instrumentation + Transformer + Byte Buddy**。

#### 3.1 什么是 Java Agent（p19）

- **Java Agent 从 JDK 1.5 开始引入**（作者吐槽"算是一个比较老的技术了"）。
- **Java Agent 本身就是 `java` 命令的一个参数（即 `-javaagent`）**。

**`-javaagent` 指定的 jar 包必须同时满足两个条件**：

| # | 条件 |
|---|---|
| 1 | **在 `META-INF` 目录下的 `MANIFEST.MF` 文件中必须指定 `premain-class` 配置项** |
| 2 | **`premain-class` 配置项指定的类必须提供了 `premain()` 方法** |

- **执行时机**：**在 Java 虚拟机启动时、执行 `main()` 函数之前，虚拟机会先找到 `-javaagent` 命令指定的 jar 包，然后执行 `premain-class` 中的 `premain()` 方法。**

> [!note] 一句话概括功能
> **Java Agent = `main()` 函数之前的一个拦截器。**

**使用 Java Agent 的四步**：

```text
1. 定义一个 MANIFEST.MF 文件，在其中添加 premain-class 配置项
2. 创建 premain-class 指定的类，实现 premain() 方法：
      public static void premain(String agentArgs, Instrumentation inst){ ... }
3. 将 MANIFEST.MF 文件和 premain-class 指定的类一起打包成一个 jar 包
4. 使用 -javaagent 指定该 jar 包路径即可执行其中的 premain() 方法
```

**回顾第 02 讲的接入命令（本讲的起点）**：

```bash
-javaagent:/path/to/skywalking-agent.jar \
-Dskywalking_config=/path/to/agent.config
```

##### 3.1.1 premain() 的两个重载与优先级（p20）

```java
public class TestAgent {
    public static void premain(String agentArgs,
            Instrumentation inst) {
        System.out.println("this is a java agent with two args");
        System.out.println("参数:" + agentArgs + "\n");
    }
    public static void premain(String agentArgs) {
        System.out.println("this is a java agent only one args");
        System.out.println("参数:" + agentArgs + "\n");
    }
}
```

> [!warning] 必背：重载优先级
> ```java
> public static void premain(String agentArgs)                          [1]
> public static void premain(String agentArgs, Instrumentation inst);   [2]
> ```
> **如果两个重载同时存在，【1】将会被忽略，只执行【2】。**

**两个参数的含义**：

| 参数 | 含义 |
|---|---|
| **`agentArgs`** | **`-javaagent` 命令携带的参数。**<br>联系第 02 讲：**`agent.service_name` 这个配置项的默认值有三种覆盖方式，其中"使用探针配置进行覆盖" —— 探针配置的值就是通过该参数传入的** |
| **`inst`** | **`java.lang.instrument.Instrumentation`（原文写作 `java.lang.instrumen.Instrumentation`，此处为原文字面）是 Instrumentation 包中定义的一个接口，它提供了操作类定义的相关方法** |

**优先级逻辑的源码位置（p21）**：**`sun.instrument.InstrumentationImpl.java`**

```java
private void loadClassAndCallPremain(String classname, String optionsString)
            throws Throwable {
    loadClassAndStartAgent( classname, "premain", optionsString );
}

private void loadClassAndStartAgent(String classname,
        String methodname, String optionsString) throws Throwable {
    ... ... // 省略变量定义,下面省略 try/catch 代码块
    // 查找两个参数的 premain()方法
    m = javaAgentClass.getDeclaredMethod( methodname,
            new Class<?>[] {String.class,
                java.lang.instrument.Instrumentation.class});
    twoArgAgent = true;
    if (m == null) { // 查找一个参数的 premain()方法
        m = javaAgentClass.getDeclaredMethod(methodname,
            new Class<?>[] { String.class });
    }
    ... ...// 省略其他查找
    setAccessible(m, true);
    // 调用查找到的 premain()重载
    if (twoArgAgent) {
        m.invoke(null, new Object[] { optionsString, this });
    } else {
        m.invoke(null, new Object[] { optionsString });
    }
    setAccessible(m, false);
}
```

> [!note] 结论
> **先找两参的 `premain(String, Instrumentation)`，找到就用它；找不到才退回一参版本。**

##### 3.1.2 打包：maven-assembly-plugin（p21）

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-assembly-plugin</artifactId>
    <version>2.4</version>
    <configuration>
        <appendAssemblyId>false</appendAssemblyId>
        <!-- 将TestAgent的所有依赖包都打到jar包中-->
        <descriptorRefs>
            <descriptorRef>jar-with-dependencies</descriptorRef>
        </descriptorRefs>
        <archive>
            <!-- 添加MANIFEST.MF中的各项配置-->
            <manifest>
                <!-- 添加 Implementation-*和Specification-*配置项-->
                <addDefaultImplementationEntries>true</addDefaultImplementationEntries>
                <addDefaultSpecificationEntries>true</addDefaultSpecificationEntries>
            </manifest>
            <!-- 将 premain-class 配置项设置为com.xxx.TestAgent-->
            <manifestEntries>
                <Premain-Class>com.xxx.TestAgent</Premain-Class>
            </manifestEntries>
        </archive>
    </configuration>
    <executions>
        <execution>
            <!-- 绑定到package生命周期阶段上 -->
            <phase>package</phase>
            <goals>
                <goal>single</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

```bash
mvn package -Dcheckstyle.skip -DskipTests
```

**打包后 `META-INF/MANIFEST.MF` 的内容（原文原样，注意那一行乱码般的 `Implementation-Versioclearn`）**：

```text
Manifest-Version: 1.0
Implementation-Title: TestAgent
Premain-Class: com.xxx.TestAgent       # 关注这一项
Implementation-Versioclearn: 1.0.0-SNAPSHOT
Archiver-Version: Plexus Archiver
Built-By: xxx
Specification-Title: TestAgent
Implementation-Vendor-Id: com.xxx
Created-By: Apache Maven 3.6.0
Build-Jdk: 1.8.0_191
Specification-Version: 1.0.0-SNAPSHOT
```

> [!warning] 原文异常标注
> MANIFEST 中 `Implementation-Versioclearn: 1.0.0-SNAPSHOT` 这一项**疑为原文 OCR/排版错误**（标准名称应为 `Implementation-Version`）。**此处照原文记录，不做修正推断。**

##### 3.1.3 最小可运行验证（p22-23）

被 attach 的普通项目 `TestMain`：

```java
public class Main {
    public static void main(String[] args) throws Exception {
        Thread.sleep(1000);
        System.out.println("TestMain Main!");
    }
}
```

**启动输出**（注意顺序 —— `premain` 在 `main` 之前）：

```text
this is a java agent.
参数:option1=value2,option2=value2
TestMain Main!
```

> [!note] 这个输出顺序就是"main() 函数之前的拦截器"的直接证据。

#### 3.2 修改类实现：Instrumentation 核心 API（p24）

- **Java Agent 能做的远不止加一行日志。关键在 `premain()` 的第二个参数 `Instrumentation`。**
- **`Instrumentation` 位于 `java.lang.instrument` 包中**，通过它**可以编写一个强大的 Java Agent 程序，用来动态替换或是修改某些类的定义**。

**Instrumentation 的核心 API（必背）**：

| 方法 | 作用 |
|---|---|
| **`addTransformer()` / `removeTransformer()`** | **注册/注销一个 `ClassFileTransformer` 类的实例，该 Transformer 会在类加载的时候被调用，可用于修改类定义** |
| **`redefineClasses()`** | **针对的是已经加载的类**，它会对传入的类进行重新定义 |
| **`getAllLoadedClasses()`** | **返回当前 JVM 已加载的所有类** |
| **`getInitiatedClasses()`** | **返回当前 JVM 已经初始化的类** |
| **`getObjectSize()`** | **获取参数指定的对象的大小** |

##### 3.2.1 类替换 Demo 的完整步骤（p24-25）

**Step 1：被改的类**

```java
public class TestClass {
    public int getNumber() { return 1;  }
}
```

**Step 2：制造两份 class 文件**（这是本 Demo 的巧妙之处）

```text
1. 编译生成 TestClass.class（getNumber() 返回 1）
2. 把 getNumber() 返回值改成 2，再次编译，把得到的 class 文件重命名为 TestClass.class.2
   → 于是得到两个文件：TestClass.class 与 TestClass.class.2
3. 再把 TestClass.getNumber() 改回 1，重新编译
```

**Step 3：测试入口**

```java
public class Main {
    public static void main(String[] args) {
        System.out.println(new TestClass().getNumber());
    }
}
```

**Step 4：premain 注册 Transformer**

```java
public class TestAgent {
    public static void premain(String agentArgs, Instrumentation inst)
              throws Exception {
        // 注册一个 Transformer，该 Transformer在类加载时被调用
        inst.addTransformer(new Transformer(), true);
        inst.retransformClasses(TestClass.class);
        System.out.println("premain done");
    }
}
```

**Step 5：Transformer 实现**

```java
class Transformer implements ClassFileTransformer {
    public byte[] transform(ClassLoader l, String className,
       Class<?> c, ProtectionDomain pd, byte[] b)  {
        if (!c.getSimpleName().equals("TestClass")) {
            return null; // 只修改TestClass的定义
        }
        // 读取 TestClass.class.2这个 class文件，作为 TestClass类的新定义
        return getBytesFromFile("TestClass.class.2");
    }
}
```

> [!warning] 易错点：别忘了 MANIFEST 里加 `Can-Retransform-Classes`
> **使用了 `retransformClasses()`，就必须在 `maven-assembly-plugin` 的 `manifestEntries` 中添加：**
> ```xml
> <manifestEntries>
>     <Premain-Class>com.xxx.TestAgent</Premain-Class>
>     <Can-Retransform-Classes>true</Can-Retransform-Classes>
> </manifestEntries>
> ```

**最终输出**：

```text
premain done
2
# 此输出说明，类TestClass的定义在加载时已经被 Transformer替换成
# 文件 TestClass.class.2 中的定义
```

#### 3.3 统计方法耗时：Java Agent + Byte Buddy（p25）

- 目标：**统计 `com.xxx` 包下所有方法的耗时**。
- **Byte Buddy 依赖**：

```xml
<dependency>
    <groupId>net.bytebuddy</groupId>
    <artifactId>byte-buddy</artifactId>
    <version>1.9.2</version>
</dependency>
<dependency>
    <groupId>net.bytebuddy</groupId>
    <artifactId>byte-buddy-agent</artifactId>
    <version>1.9.2</version>
</dependency>
```

> [!note] Byte Buddy 是什么（本讲的定义，必背）
> **Byte Buddy 是一个开源 Java 库，其主要功能是帮助用户屏蔽字节码操作，以及复杂的 Instrumentation API。**
> **Byte Buddy 提供了一套类型安全的 API 和注解**，可以直接使用它们轻松实现复杂的字节码操作。
> **另外，Byte Buddy 提供了针对 Java Agent 的额外 API**，帮助开发人员在 Java Agent 场景轻松增强已有代码。
> （下一讲会深入介绍 SkyWalking 涉及的 Byte Buddy API，此处只对本 Demo 涉及的 API/注解做简单说明。）

**Agent 侧代码（p26）**：

```java
public class TestAgent {
    public static void premain(String agentArgs,
        Instrumentation inst) {
        // Byte Buddy会根据 Transformer指定的规则进行拦截并增强代码
        AgentBuilder.Transformer transformer =
            new AgentBuilder.Transformer() {
            public DynamicType.Builder<?> transform(
                        DynamicType.Builder<?> builder,
                        TypeDescription typeDescription,
                        ClassLoader classLoader,
                        JavaModule module) {
                // method()指定哪些方法需要被拦截，ElementMatchers.any()
                // 表示拦截所有方法
                return builder.method(
                   ElementMatchers.<MethodDescription>any())
                      // intercept()指明拦截上述方法的拦截器
                     .intercept(MethodDelegation.to(
                      TimeInterceptor.class));
            }
        };
        // Byte Buddy专门有个AgentBuilder来处理Java Agent的场景
        new AgentBuilder
                .Default()
                // 根据包名前缀拦截类
                .type(ElementMatchers.nameStartsWith("com.xxx"))
                // 拦截到的类由transformer处理
                .transform(transformer)
                .installOn(inst); // 安装到 Instrumentation
    }
}
```

**拦截器：类似 AOP 的环绕切面（p27）**：

```java
public class TimeInterceptor {
    @RuntimeType
    public static Object intercept(@Origin Method method,
          @SuperCall Callable<?> callable) throws Exception {
        long start = System.currentTimeMillis();
        try {
            return callable.call(); // 执行原函数
        } finally {
            System.out.println(method.getName() + ":"
                    + (System.currentTimeMillis() - start) + "ms");
        }
    }
}
```

| 注解 | 作用 |
|---|---|
| **`@SuperCall`** | **注入一个 `Callable` 实例，通过它可以调到被拦截的目标方法。**⚠️**注意：通过 `Callable` 调用目标方法时，即使目标方法带参数，这里也不用显式地传递** |
| **`@Origin`** | **注入被拦截方法对应的 `Method` 对象** |
| **`@RuntimeType`** | （Byte Buddy 的类型安全注解，本讲未展开，下一讲详述） |

> [!note] 调用链
> **`AgentBuilder.type(按包名匹配类)` → `transform(Transformer: method(匹配方法).intercept(拦截器))` → `installOn(inst)`**
> 拦截到符合条件的类 → 交给 `AgentBuilder.Transformer` → 拦截到符合条件的方法 → 交给 `TimeInterceptor`。

**重新打包并运行**：

```bash
mvn clean package -Dcheckstyle.skip -DskipTests
```

**输出（注意：TestMain 的代码和配置完全无需修改）**：

```text
TestMain Main!
main:1003ms
```

#### 3.4 Attach API 基础（p27）

- **背景**：**在 Java 5 中，只能通过 `premain()` 在 `main()` 执行之前做操作，这在一定程度上限制了灵活性。**
- **Java 6 的改进**：**提供了 `agentmain()` 方法**，可以在 **`main()` 方法执行以后**执行，实现一些特殊功能。

> [!note] agentmain 的重载与优先级
> ```java
> public static void agentmain (String agentArgs, Instrumentation inst); [1]
> public static void agentmain (String agentArgs);                       [2]
> ```
> **两个重载的参数与 `premain()` 相同，而且【1】的优先级也是高于【2】的。**
> **`agentmain()` 方法主要用在 JVM Attach 工具中。Attach API 是 Java 的扩展 API，可以向目标 JVM"附着"（Attach）一个代理工具程序，而这个代理工具程序的入口就是 `agentmain()` 方法。**

**Attach API 的两个核心类（p28）**：

| 类 | 作用 |
|---|---|
| **`VirtualMachine`** | **对一个 Java 虚拟机的抽象**，在 Attach 工具程序监控目标虚拟机的时候会用到。**提供了 JVM 枚举、Attach、Detach 等基本操作** |
| **`VirtualMachineDescriptor`** | **一个描述虚拟机的容器类** |

**Demo：被 attach 的 main（每 1s 新建一个 TestClass 对象）**：

```java
public static void main(String[] args) throws InterruptedException {
    System.out.println(new TestClass().getNumber());
    while (true) {
        Thread.sleep(1000); // 注意，这里是新建TestClass对象
        System.out.println(new TestClass().getNumber());
    }
}
```

**AttachMain：轮询发现新 JVM 并 attach（p28）**：

```java
public class AttachMain {
    public static void main(String[] args) throws Exception {
        List<VirtualMachineDescriptor> listBefore =
             VirtualMachine.list();
        String jar = ".../test-agent.jar"; // agentmain()方法所在jar包
        VirtualMachine vm = null;
        List<VirtualMachineDescriptor> listAfter = null;
        while (true) {
            listAfter = VirtualMachine.list();
            for (VirtualMachineDescriptor vmd : listAfter) {
                if (!listBefore.contains(vmd)) { // 发现新的JVM
                    vm = VirtualMachine.attach(vmd); // attach到新JVM
                    vm.loadAgent(jar); // 加载agentmain所在的jar包
                    vm.detach(); // detach
                    return;
                }
            }
            Thread.sleep(1000);
        }
    }
}
```

**两处容易踩的坑（p29）**：

| 坑 | 解法 |
|---|---|
| 编译抛异常 | **在 pom.xml 中添加 `tools.jar` 依赖**（否则编译过程中会抛异常）：<br>`<dependency><groupId>com.sun</groupId><artifactId>tools</artifactId><version>1.8</version><scope>system</scope><systemPath>${java.home}/../lib/tools.jar</systemPath></dependency>` |
| MANIFEST 缺项 | **必须在 MANIFEST.MF 中添加 `Agent-Class` 这一项**：<br>`<manifestEntries><Can-Retransform-Classes>true</Can-Retransform-Classes><!-- 指向agentmain()方法所在的类 --><Agent-Class>com.xxx.TestAgent</Agent-Class></manifestEntries>` |

**运行方式与输出**：

```bash
java -cp ./test-agent.jar com.xxx.attach.Main
-------
输出：
1
premain done   # attach成功，Transformer会修改TestClass的定义
2              # 修改后的TestClass.getNumber()方法返回值为 2
2
```

> [!warning] 原文矛盾标注
> 上面这段输出里，**日志内容写的是 `premain done`（即 `TestAgent` 里 print 的字符串没跟着方法改名一起改），而注释却写"attach 成功"**。
> **按原文照录，此处不改。** 实际含义是：**`agentmain()` 被调用、Transformer 生效之后打印的那行**。

> [!note] 与 SkyWalking 的关系（作者明示）
> **"在 SkyWalking Agent 中并没有使用到 Attach API，但是作为 Java Agent 的扩展，还是希望你对其有所了解。"**

#### 3.5 本讲总结（p29）

- 介绍了 **Java Agent 技术的基础知识**；
- 通过 **TestAgent 和 TestMain 两个示例项目**展示了 Java Agent 的使用流程；
- 通过 **Java Agent + Byte Buddy 实现了统计方法耗时**；
- 简单介绍并演示了 **Attach API**。

> [!question] 自测（第 03 讲）
> 1. `-javaagent` 指定的 jar 包必须满足哪两个条件？
> 2. Java Agent 的执行时机？用一句话概括它的功能？
> 3. `premain()` 两个重载的优先级？判定逻辑在哪一个 JDK 类的哪两个方法里？
> 4. `agentArgs` 与 `Instrumentation` 两个参数各是什么？`agentArgs` 与第 02 讲哪个知识点相连？
> 5. Instrumentation 的五个核心 API 分别做什么？`redefineClasses()` 针对的是哪类类？
> 6. 类替换 Demo 里为什么要准备 `TestClass.class.2`？
> 7. 用 `retransformClasses()` 时 MANIFEST 必须加哪一项？
> 8. Byte Buddy 的定位（三句话）？`@SuperCall` 与 `@Origin` 各注入什么？
> 9. 用 `@SuperCall` 调目标方法时，如果目标方法带参数，要不要显式传？
> 10. `AgentBuilder` 的三段链式调用是什么？
> 11. Java 6 相对 Java 5 在 Agent 上做了什么改进？`agentmain` 两个重载的优先级？
> 12. Attach API 的两个核心类分别是什么？`VirtualMachine` 提供哪些基本操作？
> 13. Attach Demo 里 pom 必须加哪个依赖、MANIFEST 必须加哪一项？
> 14. SkyWalking Agent 有没有用到 Attach API？

---

### 第 04 讲 实战掌握 Byte Buddy，体验代码生成的顺畅（p30）

> [!tip] 本讲定位
> 第 03 讲用 Byte Buddy 做了「统计方法耗时」的 Demo，本讲补齐 Byte Buddy 的基础知识。作者明确说：**本讲内容已经覆盖 SkyWalking Agent 用到的全部 Byte Buddy 知识**——这是整本书里唯一一次系统讲 Byte Buddy，后面读 Agent 埋点代码时会反复回看本讲。

#### 4.1 为什么需要运行时代码生成（p30）

Java 是**强类型**语言：所有变量和对象都必须有确定类型，赋值时类型不兼容就抛异常。大多数情况下强类型检查是好事，但在特定场景下会变成巨大障碍。

**典型冲突场景**：对外提供一个通用 jar 包时，这个 jar 被编译的时候，我们还不知道用户应用里定义了什么类型，因此**无法引用用户应用中的任何类型**。

为了调用用户自定义类、访问其属性或方法，Java 类库提供了**反射 API**。但反射有两个明显缺点：

| 缺点 | 说明 |
| --- | --- |
| 性能差 | 在**早期 JDK 版本**中，反射 API 性能很差 |
| 非类型安全 | 反射能绕过类型安全检查，反射 API 自身**并不是类型安全的** |

**运行时代码生成**的做法：在 Java 应用启动之后，再动态生成一些类定义，从而模拟出只有动态语言才有的特性，**同时不丢失 Java 的强类型检查**。

> [!warning] 易错点：代码生成不能滥用
> Java 类型被 JVM 加载之后，**一般不会被垃圾回收**。所以不应该过度使用代码生成——每生成一个类就是一块常驻 Metaspace 的内存，在 Agent 场景里会对被增强的每一个类都生成子类，这一点直接决定了 SkyWalking Agent 的内存开销模型。

#### 4.2 为什么选择 Byte Buddy（p30）

Java 生态里的代码生成库不止 Byte Buddy 一个，作者对四个主流库做了对比：

| 库 | 特点与局限 |
| --- | --- |
| **Java Proxy** | JDK 自带，只能为实现了一组**接口**的类生成代理。限制非常大：目标类没实现任何接口、且又无法修改目标类代码时，就完全无法扩展增强 |
| **CGLIB** | 诞生于 Java 初期，但**没有跟上 Java 平台的发展**；本身相当强大，却也变得越来越复杂，导致许多用户放弃 |
| **Javassist** | 对开发者非常友好：用 **Java 源代码字符串** + Javassist 简单 API 拼凑出 Java 类，自带编译器，运行时编译成字节码加载进 JVM。缺点：自带编译器**性能比不了 javac**，且动态拼字符串实现复杂逻辑时**容易出错** |
| **Byte Buddy** | 提供非常灵活强大的**领域特定语言（DSL）**，写简单 Java 代码即可创建自定义运行时类；开放性定制能力强，能应付不同复杂度的需求 |

> [!info] 建议复习原书图表：第 30–31 页 - 代码生成库性能对比表
> 核心结论：代码生成库必须在「**生成快速的代码**」与「**快速生成代码**」之间做折中。Byte Buddy 的取舍理由是——**类型动态创建不是程序中的常见步骤**，不会对长期运行的应用程序产生重大性能影响；而**方法调用在程序中随处可见**。所以 Byte Buddy 的主要侧重点在于**生成更快速的代码**（而不是更快地生成代码）。

> [!warning] 原文缺失标注
> 语料中在 p30 提到「下表是 Byte Buddy 官网给出的数据，显示了上述代码生成库的基本性能，以纳秒为单位，标准偏差在括号内附加」，但**表格本体在抽取文本中缺失**（p30→p31 分页处直接跳到下一段）。此处不臆造数值，复习时请回看原书该表。

#### 4.3 Byte Buddy 基础入门（p31）

##### 4.3.1 第一个类：ByteBuddy 与三种增强方式（p31）

任何一个由 Byte Buddy 创建/增强的类型，都通过 `ByteBuddy` 类的实例完成：

```java
DynamicType.Unloaded<?> dynamicType = new ByteBuddy()
        .subclass(Object.class) // 生成 Object的子类
        .name("com.xxx.Type")   // 生成类的名称为"com.xxx.Type"
        .make();
```

三种增强方式（**这是必背知识点**）：

| 方式 | API | 语义 | 冲突处理 |
| --- | --- | --- | --- |
| **subclass** | `ByteBuddy.subclass()` | 为目标类生成一个**子类**，在子类方法中插入动态代码 | 不改动原类 |
| **rebasing** | `ByteBuddy.rebasing()` | 保存目标类中**所有方法的实现**：遇到冲突的字段/方法，把原实现复制到**兼容签名的重命名私有方法**中，不抛弃 | **不丢失原实现**，可通过重命名后的名字继续调用 |
| **redefinition** | `ByteBuddy.redefine()` | 对已有类添加属性和方法，或删除已有方法实现 | 用新方法实现替换旧实现时，**原实现就消失了** |

**rebasing 示例**（原方法被保留为 `bar$original()`）：

```java
class Foo { // Foo的原始定义
  String bar() { return "bar"; }
}
class Foo { // 增强后的Foo定义
  String bar() { return "foo" + bar$original(); }
  private String bar$original() { return "bar"; }
}
```

**redefinition 示例**（原实现直接消失）：

```java
class Foo { // 增强后的Foo定义
  String bar() { return "unknow"; }
}
```

> [!note] 考点：rebasing 与 redefinition 的分水岭
> 判断标准只有一条——**原方法实现还在不在**。还在（被改名成 `xxx$original()`）就是 rebasing；被彻底覆盖就是 redefinition。SkyWalking Agent 用的是 subclass/rebasing 思路，因为它必须在增强逻辑里调用原方法，绝不能把业务代码丢掉。

##### 4.3.2 ClassLoadingStrategy：把 Unloaded 变成可用类（p32）

三种方式增强后得到的是 `DynamicType.Unloaded` 对象，表示一个**未加载的类型**，需要用 `ClassLoadingStrategy` 加载。策略定义在 `ClassLoadingStrategy.Default` 中：

| 策略 | 行为 |
| --- | --- |
| **WRAPPER** | 创建一个新的 `ClassLoader` 来加载动态生成的类型（**默认策略**） |
| **CHILD_FIRST** | 创建一个**子类优先**加载的 ClassLoader，即**打破双亲委派模型** |
| **INJECTION** | 使用**反射**将动态生成的类型直接注入到当前 ClassLoader 中 |

```java
Class<?> loaded = new ByteBuddy()
        .subclass(Object.class)
        .name("com.xxx.Type")
        .make()
        // 使用 WRAPPER 策略加载生成的动态类型
        .load(Main2.class.getClassLoader(),
              ClassLoadingStrategy.Default.WRAPPER)
        .getLoaded();
```

> [!warning] 易错点
> `load()` 之后返回的是 `DynamicType.Loaded`，要拿 `Class` 对象必须再调 `.getLoaded()`。另外 `.load()` 只传 ClassLoader 一个参数时用的是 **WRAPPER**，示例代码里凡是写 `INJECTION` 的都是显式传了第二个参数。

##### 4.3.3 增强 toString() 方法（p32）

```java
String str = new ByteBuddy() // 创建ByteBuddy对象
        .subclass(Object.class) // subclass增强方式
        .name("com.xxx.Type") // 新类型的类名
        // 拦截其中的toString()方法
        .method(ElementMatchers.named("toString"))
        // 让toString()方法返回固定值
        .intercept(FixedValue.value("Hello World!"))
        .make()
        // 加载新类型，默认WRAPPER策略
        .load(ByteBuddy.class.getClassLoader())
        .getLoaded()
        .newInstance() // 通过 Java反射创建 com.xxx.Type实例
        .toString(); // 调用 toString()方法
System.out.println(str);
```

两个关键点：
- `method()`：通过传入的 `ElementMatchers` 参数**匹配多个**需要修改的方法；
- `intercept()`：所有被 `method()` 拦截到的方法，由 `intercept()` 指定的 `Implementation` 对象决定如何增强。`FixedValue.value()` 把方法实现改成**固定返回值**。

##### 4.3.4 ElementMatchers 与栈式匹配顺序（p33）

存在多个重载方法时，可以用 `ElementMatchers` 的其他 API 描述方法签名：

```java
ElementMatchers.named("toString") // 指定方法名称
    .and(ElementMatchers.returns(String.class)) // 指定方法的返回值
    .and(ElementMatchers.takesArguments(0)) // 指定方法参数
```

可以设置**多个** `method()` + `intercept()`，Byte Buddy 按**栈**的顺序拦截：

```java
class Foo { // Foo 中定义了三个方法
  public String bar() { return null; }
  public String foo() { return null; }
  public String foo(Object o) { return null; }
}
```

```java
Foo dynamicFoo = new ByteBuddy()
  .subclass(Foo.class)
  .method(isDeclaredBy(Foo.class)) // 匹配 Foo中所有的法
  .intercept(FixedValue.value("One!"))
  .method(named("foo")) // 匹配名为 foo的法
  .intercept(FixedValue.value("Two!"))
  .method(named("foo").and(takesArguments(1))) // 匹配名为foo且只有个
                                               // 参数的法
  .intercept(FixedValue.value("Three!"))
  .make()
  .load(getClass().getClassLoader(), INJECTION)
  .getLoaded()
  .newInstance();
System.out.println(dynamicFoo.bar());
System.out.println(dynamicFoo.foo());
System.out.println(dynamicFoo.foo(null));
```

`method()` 出现三次，每次后面的 `intercept()` 参数都不同。Byte Buddy **按栈的方式**把后定义的 `method()` 放在**栈顶**、先定义的在**栈底**；匹配方法时**从栈顶出栈逐一匹配**。

```
输出：
One!
Two!
Three!
```

> [!info] 建议复习原书图表：第 34 页 - 出栈匹配流程图
> 核心结论：**匹配顺序是「后定义者优先」**。`foo(null)` 先尝试栈顶的 `named("foo").and(takesArguments(1))` → 命中 `Three!`；`foo()` 落到第二层 `named("foo")` → `Two!`；`bar()` 落到栈底 `isDeclaredBy(Foo.class)` → `One!`。写 Agent 匹配规则时，越具体的规则越要写在后面。

##### 4.3.5 MethodDelegation：把方法委托给另一个类（p34）

实际应用中把方法改成返回固定值意义不大，**最常用的是 `MethodDelegation`**——把拦截到的目标方法委托给另一个类处理。

目标类：

```java
class DB {
    public String hello(String name) {
        System.out.println("DB:" + name);
        return null;
    }
}
```

增强逻辑：

```java
String helloWorld = new ByteBuddy()
         .subclass(DB.class)
         .method(named("hello"))
         // 拦截DB.hello()方法，并委托给 Interceptor中的静态方法处理
         .intercept(MethodDelegation.to(Interceptor.class))
         .make()
         .load(ClassLoader.getSystemClassLoader(), INJECTION)
         .getLoaded()
         .newInstance()
         .hello("World");
System.out.println(helloWorld);
```

Interceptor 定义：

```java
class Interceptor {
    public static String intercept(String name) { return "String"; }
    public static String intercept(int i) { return "int"; }
    public static String intercept(Object o) { return "Object";}
}
```

> [!note] 考点：委托方法的选择不是按名字，而是按参数绑定
> 最终委托给 `intercept(String name)`。选择逻辑**与 Java 编译器选重载时的参数绑定类似**，不是按方法名匹配。把 `intercept(String)` 这个重载去掉，Byte Buddy 就会选 `intercept(Object)`——实测输出分别是 `String` 和 `Object`。

##### 4.3.6 Byte Buddy 常用注解（p35）

除了 API 拦截，Byte Buddy 还提供**预定义注解**，用来告诉 Byte Buddy 把哪些数据注入 Interceptor：

```java
class Interceptor {
    @RuntimeType
    public Object intercept(
      @This Object obj, // 目标对象
      @AllArguments Object[] allArguments, // 注入目标法的全部参数
      @SuperCall Callable<?> zuper, // 调用目标法，必不可少哦
      @Origin Method method, // 目标法
      @Super DB db // 目标对象
    ) throws Exception {
        System.out.println(obj);
        System.out.println(db);
        // 从上两行输出可以看出，obj和db是个对象
        try {
          return zuper.call(); // 调用目标法
        } finally {
        }
}
// 输出：
// com.xxx.DB$ByteBuddy$8AV3B7GI@2d127a61
// com.xxx.DB$ByteBuddy$8AV3B7GI@2d127a61
// DB:World
// null
```

| 注解 | 注入内容 |
| --- | --- |
| `@RuntimeType` | 告诉 Byte Buddy **不做严格的参数类型检测**，参数匹配失败时尝试用**运行时类型转换（runtime type casting）**匹配方法 |
| `@This` | 注入**被拦截的目标对象**（上例的 DB 对象） |
| `@AllArguments` | 注入目标方法的**全部参数**（`Object[]`），与 Java 反射 API 思路类似 |
| `@Origin` | 注入目标方法对应的 **`Method` 对象**；如果拦截的是**字段**，该注解要标注到 `Field` 类型参数 |
| `@Super` | 注入目标对象，通过该对象可以调用目标对象的**所有方法** |
| `@SuperCall` | 注入用于**调用目标方法**的 `Callable`，类似 Spring AOP 的 `ProceedingJoinPoint.proceed()`。**注意不能修改调用参数**，参数已包含其中不用单独传递；也可修饰 `Runnable` 类型参数，但那样**拿不到目标方法的返回值** |

> [!warning] 易错点：静态委托 vs 实例委托
> ```java
> MethodDelegation.to(Interceptor.class)   // 委托到 Interceptor的静态方法
> MethodDelegation.to(new Interceptor())    // 委托到 Interceptor的实例方法
> ```
> 传 `.class` 走静态方法，传**实例**走实例方法。上例的 `intercept()` 是实例方法，所以必须 `to(new Interceptor())`。
> 另外生成类的类名形如 `com.xxx.DB$ByteBuddy$8AV3B7GI`——`$ByteBuddy$` 后缀 + 随机串，排查 Agent 问题时在堆栈里看到这种类名就知道是 Byte Buddy 生成的。

##### 4.3.7 @Morph：动态修改调用参数（p36）

`@SuperCall` 注入的 `Callable` **无法动态修改参数**；想改参数就要用 `@Morph` 注解 + 绑定操作：

```java
String hello = new ByteBuddy()
    .subclass(DB.class)
    .method(named("hello"))
    .intercept(MethodDelegation.withDefaultConfiguration()
        .withBinders(
            // 要用@Morph注解之前，需要通过 Morph.Binder 告诉 Byte Buddy
            // 要注入的参数是什么类型
            Morph.Binder.install(OverrideCallable.class)
        )
        .to(new Interceptor()))
    .make()
    .load(Main.class.getClassLoader(), INJECTION)
    .getLoaded()
    .newInstance()
    .hello("World");
```

```java
class Interceptor {
    @RuntimeType
    public Object intercept(@This Object obj,
          @AllArguments Object[] allArguments,// 注入目标法的全部参数
          @Origin Method method,
          @Super DB db,
          @Morph OverrideCallable callable // 通过@Morph注解注入
    ) throws Throwable {
        try {
            System.out.println("before");
            // 通过 OverrideCallable.call()方法调用目标法，此时需要传递参数
            Object result = callable.call(allArguments);
            System.out.println("after");
            return result;
        } catch (Throwable t) {
            throw t;
        } finally {
            System.out.println("finally");
        }
    }
}
```

`OverrideCallable` 是**自定义接口**：

```java
public interface OverrideCallable {
    Object call(Object[] args);
}
```

> [!note] 考点对比：`@SuperCall` vs `@Morph`
> | | `@SuperCall` | `@Morph` |
> | --- | --- | --- |
> | 注入类型 | `Callable<?>`（或 `Runnable`） | 自定义接口（需 `Morph.Binder.install()` 注册） |
> | 调用时传参 | **不传**（参数已绑定，不可改） | **要传** `call(allArguments)`，可改 |
> | 能否改参数 | 不能 | 能 |
> | 返回值 | `Callable` 能拿到；`Runnable` 拿不到 | 能拿到 |

##### 4.3.8 拦截构造方法（p37）

Byte Buddy 除了 static 方法和实例方法，还能拦截**构造方法**。先给 DB 加一个构造方法：

```java
class DB { // 只有个有参数的构造法
    public DB(String name) { System.out.println("DB:" + name); }
}
```

```java
class Interceptor {
    @RuntimeType
    public void intercept(@This Object obj,
                          @AllArguments Object[] allArguments) {
        System.out.println("after constructor!");
    }
}
```

不再用 `method()`，而是用 `constructor()` 拦截，并用 `SuperMethodCall` 调用构造方法再委托给 Interceptor 实例：

```java
Constructor<? extends DB> constructor = new ByteBuddy()
        .subclass(DB.class)
        .constructor(any()) // 通过constructor()法拦截所有构造法
        // 拦截的操作：首先调用目标对象的构造法，根据前自动匹配，
        // 这直接匹配到参数为String.class的构造法
        .intercept(SuperMethodCall.INSTANCE.andThen(
            // 执完原始构造法，再开始执interceptor的代码
           MethodDelegation.withDefaultConfiguration()
              .to(new Interceptor())
        )).make().load(Main.class.getClassLoader(), INJECTION)
        .getLoaded()
        .getConstructor(String.class);
// 下通过反射创建成类型的对象
constructor.newInstance("MySQL");
-----
输出：
DB:MYSQL
after constructor!
```

> [!note] 考点
> `SuperMethodCall` 会在新生成的方法中**先调用目标方法**；未找到目标方法则**抛异常**；如果目标方法是构造方法，则**按方法签名匹配**。链式组合用 `SuperMethodCall.INSTANCE.andThen(...)`——先构造、后增强逻辑，顺序不能反。

##### 4.3.9 defineMethod / defineField / implement（p38）

Byte Buddy 除了修改方法实现，还有三个能力：`defineMethod()` 新增方法、`defineField()` 新增字段、`implement()` 实现接口。

```java
interface DemoInterface{
    String get();
    void set(String name);
}
```

```java
Class<? extends Foo> loaded = new ByteBuddy()
  .subclass(Foo.class)
  .defineMethod("moon",  // 定义法的名称
          String.class,  // 法的返回值
          Modifier.PUBLIC) // public修饰
  .withParameter(String.class, "s") // 新增法的参数参数
  .intercept(FixedValue.value("Zero!")) // 法的具体实现，返回固定值
  // 新增个字段，该字段名称成为"name"，类型是 String，且public修饰
  .defineField("name", String.class, Modifier.PUBLIC)
  .implement(DemoInterface.class) // 实现DemoInterface接
  // 实现 DemoInterface接的式是读写name字段
  .intercept(FieldAccessor.ofField("name"))
  .make().load(Main.class.getClassLoader(),
    ClassLoadingStrategy.Default.INJECTION)
  .getLoaded(); // 获取加载后的Class

Foo dynamicFoo = loaded.newInstance(); // 反射
// 要调新定义的doo()法，只能通过反射式
Method m = loaded.getDeclaredMethod("moon", String.class);
System.out.println(m.invoke(dynamicFoo, new Object[]{""}));
Field field = loaded.getField("name"); // 通过反射式读写新增的name字段
field.set(dynamicFoo, "Zero-Name");
System.out.println(field.get(dynamicFoo));
// 通过反射调DemoInterface接中定义的get()和set()法，读取name字段的值
Method setNameMethod = loaded.getDeclaredMethod("set", String.class);
setNameMethod.invoke(dynamicFoo, new Object[]{"Zero-Name2"});
Method getNameMethod = loaded.getDeclaredMethod("get");
System.out.println(getNameMethod.invoke(dynamicFoo, new Object[]{}))
```

```
输出如下：
Zero! Zero-Name Zero-Name
```

> [!warning] 原文异常标注
> 输出三段的顺序是 `Zero!`（新增方法 `moon` 返回固定值）、`Zero-Name`（直接读 `name` 字段）、`Zero-Name`（走接口 `get()` 读 `name` 字段）。代码里 `get()` 之前已经用 `set()` 写入了 `"Zero-Name2"`，但输出仍是 `Zero-Name`——**原书此处输出与代码逻辑存在出入**，按原文照录，未做修正。

> [!note] 考点
> 新增的方法/字段**在编译期不存在于原类型上**，所以**只能通过反射调用/读写**；接口方法则可以用 `FieldAccessor.ofField("name")` 直接绑定到字段的读写上。
> 想更深入学习 Byte Buddy 可参考官网教程：http://bytebuddy.net/#/tutorial

#### 4.4 本讲总结（p39）

本讲三层结构：
1. 说明**运行时生成代码**技术的必要性（强类型 vs 反射的两大缺点 + 类不会被 GC 的代价）；
2. 对比 Java Proxy / CGLIB / Javassist / Byte Buddy 四个代码生成库的优缺点（Byte Buddy 的折中：**生成更快速的代码**）；
3. 多组示例演示 Byte Buddy 基本用法，详解 API 与常用注解。

> [!question] 自测（第 04 讲）
> 1. 反射 API 的两个缺点是什么？运行时代码生成相比反射保留了什么？
> 2. 为什么说「不应该过度使用代码生成」？
> 3. Java Proxy / CGLIB / Javassist 各自的致命短板？
> 4. Byte Buddy 在「生成快速的代码」与「快速生成代码」之间选了哪一个？理由？
> 5. 三种增强方式 subclass / rebasing / redefinition 的区别？rebasing 把原方法改成了什么名字？
> 6. `ClassLoadingStrategy.Default` 的三种策略分别是什么行为？哪个打破了双亲委派？默认用哪个？
> 7. `method()` 与 `intercept()` 各自负责什么？`FixedValue.value()` 做什么？
> 8. 多个 `method()+intercept()` 的匹配顺序？`foo(null)` / `foo()` / `bar()` 分别输出什么？
> 9. `MethodDelegation` 选择委托方法的依据是什么？去掉 `intercept(String)` 后会委托给谁？
> 10. `@RuntimeType` / `@This` / `@AllArguments` / `@Origin` / `@Super` / `@SuperCall` 各注入什么？
> 11. 委托到静态方法与实例方法，`MethodDelegation.to()` 的参数有什么不同？
> 12. `@SuperCall` 与 `@Morph` 的区别？用 `@Morph` 前必须做什么绑定？
> 13. 拦截构造方法用什么方法？`SuperMethodCall.INSTANCE.andThen()` 的执行顺序？
> 14. `defineMethod()` / `defineField()` / `implement()` 三个 API 的作用？新增方法为什么必须反射调用？

---

### 第 05 讲 OpenTracing 简介，先有标准后有天（p40）

> [!tip] 本讲定位
> **OpenTracing 出现的直接原因**：Google Dapper 论文发布后，各大互联网公司和开源社区的分布式链路追踪产品百花齐放，但这些产品的 **API 互不兼容**，用户在产品之间切换成本非常高。OpenTracing 通过提供**平台无关、厂商无关的 API**，让开发人员能方便地添加（或更换）追踪系统。
> **SkyWalking 是 OpenTracing 的实现之一**——所以本讲的概念（Trace / Span / Tag / Log / SpanContext / Baggage）会直接映射到后面 SkyWalking 的模型里。

#### 5.1 Trace 简介（p40）

一个 **Trace** 代表一个事务、请求或是流程在**分布式系统中的执行过程**。OpenTracing 中一条 Trace 被认为是一个由多个 Span 组成的**有向无环图（DAG 图）**；一个 Span 代表系统中具有**开始时间和执行时长**的逻辑单元，一般有一个名称；一条 Trace 中 Span 是**首尾连接**的。

> [!info] 建议复习原书图表：第 40 页 - 组件组合关系图
> 核心结论：这种「组件组合关系」可视化图对查看各组件的组合关系有用，但**不能很好显示组件的调用时间、先后关系、串行还是并行**；调用关系越复杂，该图就越不可读。这正是需要引入「把一次请求看作一条 Trace、把每次调用看作一个 Span」的时序表达的原因。

#### 5.2 Span 简介（p41）

把一次客户端请求的处理流程看作一条 Trace，其中**每一次调用**——无论是 HTTP 调用、RPC 调用、存储访问，还是我们比较关注的**本地方法调用**——都可以成为一个 Span。

> [!info] 建议复习原书图表：第 41 页 - Trace 与 Span 时序图
> 核心结论：请求进入后端 load balancer 之后，依次调用 **authorization 服务 → billing 服务 → resource 服务**，其中 **container start-up 和 storage allocation 两步操作是并行执行的**。用 Span 时序图能一眼看出「谁先谁后、谁和谁并行」，这是组件关系图做不到的。

**Span 的定义**：系统中具有**开始时间和执行时长**的逻辑单元，Span 之间通过**嵌套或者顺序排列**建立逻辑因果关系。

每个 Span 可以包含的信息（**必背清单**）：

| 信息 | 说明 |
| --- | --- |
| 操作名称 | 例如访问的具体 RPC 服务、访问的 URL 地址等 |
| 起始时间 | Span 开始时间 |
| 结束时间 | Span 结束时间 |
| **Span Tag** | 一组键值对构成的 Span 标签集合，**键必须为字符串**，值可以是字符串、bool 值或数字 |
| **Span Log** | 一组 Span 的日志集合 |
| **SpanContext** | Trace 的**全局上下文信息** |
| **References** | Span 之间的引用关系（见 5.3） |

#### 5.3 References：Span 之间的引用关系（p42）

一条 Trace 中，一个 Span 可以和**一个或多个** Span 存在因果关系。OpenTracing 定义了两种引用关系：**ChildOf** 和 **FollowsFrom**，都代表子节点和父节点间的**直接因果关系**。

##### 5.3.1 ChildOf 关系（p42）

一个 Span 是一个父级 Span 的孩子，即 ChildOf。构成 ChildOf 的典型情况：

- 一次 HTTP 请求中，**被调用的服务端产生的 Span** 与**发起调用的客户端产生的 Span** 构成 ChildOf；
- 一个 **SQL Insert 操作的 Span** 与 **ORM 的 save 方法的 Span** 构成 ChildOf。

**关键性质**：ChildOf 关系中**父级 Span 都要等待子 Span 的返回**，子 Span 的执行时间影响了父级 Span 的执行时间，**父级 Span 依赖子 Span 的执行结果**。

除串行任务外，逻辑中还有很多**并行任务**，它们对应的 Span 也是并行的，此时**一个父级 Span 可以合并所有子 Span 的执行结果并等待所有并行子 Span 结束**。

##### 5.3.2 FollowsFrom 关系（p43）

在分布式系统中，某些上游系统（父节点）**不以任何方式依赖下游系统（子节点）的执行结果**，例如上游系统通过**消息队列**向下游系统发送消息。此时下游子 Span 与上游父 Span 之间是 **FollowsFrom** 关系。

> [!info] 建议复习原书图表：第 43 页 - FollowsFrom 关系与 8 Span 示例 Trace
> 核心结论：示例 Trace 由 **8 个 Span** 组成，其中 **Span A 和 Span C 之间是 ChildOf 关系**，**Span F 和 Span G 之间是 FollowsFrom 关系**。判别口诀：**父等子结果 → ChildOf；父不等子结果（如 MQ 异步）→ FollowsFrom**。

> [!note] 考点对比
> | | ChildOf | FollowsFrom |
> | --- | --- | --- |
> | 语义 | 父 Span **依赖**子 Span 的执行结果 | 父 Span **不依赖**子 Span 的执行结果 |
> | 时间关系 | 子 Span 执行时间**计入**父 Span | 子 Span 可与父 Span 并列 |
> | 典型场景 | HTTP/RPC 同步调用、ORM save → SQL insert | 消息队列异步投递 |
> | 并行 | 一个父 Span 可等待多个并行子 Span 并合并结果 | —— |

#### 5.4 Logs 简介（p44）

每个 Span 可以进行**多次** Logs 操作；每一次 Logs 操作都需要带一个**时间戳**，以及一个**可选的附加信息**。

> [!info] 建议复习原书图表：第 44 页 - Logs 记录的异常堆栈
> 核心结论：请求 `http://localhost:8000/err` 得到的 Trace 中会通过 **Logs 记录异常堆栈信息**，Logs 里不仅包括**异常的堆栈信息**，还包括一些**说明性的键值对信息**。也就是说：**链路里的「事件/异常」走 Log（带时间戳），不走 Tag。**

#### 5.5 Tags 简介（p45）

每个 Span 可以有多个**键值对**形式的 Tags。Tags **没有时间戳**，只是为 Span 添加一些简单解释和补充信息。

> [!info] 建议复习原书图表：第 45 页 - Tags 信息示例
> 核心结论：Tags 是**无时间戳的静态标注**（如 URL、HTTP 方法、状态码），用于对 Span 做过滤和聚合；带时间点发生的事件必须用 Logs。

#### 5.6 SpanContext 和 Baggage（p45）

- **SpanContext** 表示**进程边界**：跨进程调用时需要把 TraceId、当前 SpanId 等全局信息封装到 **Baggage** 中传递到另一个进程（下游系统）。
- **Baggage** 是存储在 SpanContext 中的一个**键值对集合**，会在一条 Trace 中**全局传输**，该 Trace 中的**所有 Span 都可以获取**其中的信息。

> [!warning] 易错点：Baggage 的性能代价
> Baggage 需要跨进程全局传输，涉及**序列化和反序列化**操作。存放过多数据会导致序列化/反序列化耗时变长，使**整个系统的 RPC 延迟增加、吞吐量下降**。

> [!note] 考点：Baggage vs Span Tags（两者都是键值对，最大区别在这里）
> | | Span Tags | Baggage |
> | --- | --- | --- |
> | 载体 | 挂在 Span 上 | 存储在 **SpanContext** 中 |
> | 是否跨进程传输 | **不会**跨进程传输 | **需要全局传输** |
> | 可见范围 | 当前 Span | 一条 Trace 中的**所有 Span** 都能获取 |
> | 成本 | 低 | 高（序列化/反序列化，影响 RPC 延迟与吞吐） |

因此 OpenTracing 要求实现提供 **Inject** 和 **Extract** 两种操作：
- **Inject**：SpanContext 向 Baggage 中**添加**键值对数据（用于发给下游）；
- **Extract**：从 Baggage 中**获取**键值对数据（用于从上游接收）。

#### 5.7 核心接口语义（p46）

OpenTracing 不仅要求各实现平台按上述核心概念建模，还提供了**核心接口的描述**。

##### 5.7.1 Span 接口（p46）

必须实现的功能：

| 功能 | 说明 |
| --- | --- |
| 获取关联的 SpanContext | 通过 Span 获取关联的 SpanContext 对象 |
| **关闭（Finish）Span** | 完成已经开始的 Span |
| 添加 Span Tag | 为 Span 添加 Tag 键值对 |
| 添加 Log | 为 Span 增加一个 Log 事件 |
| 添加 Baggage Item | 向 Baggage 中添加一组键值对 |
| 获取 Baggage Item | 根据 Key 获取 Baggage 中的元素 |

##### 5.7.2 SpanContext 接口（p46）

用户可以通过 **Span 实例**或者 **Tracer 的 Extract 能力**获取 SpanContext 接口实例。必须实现的功能：**遍历 Baggage 中全部的 KV**。

##### 5.7.3 Tracer 接口（p46）

必须实现的功能：

| 功能 | 说明 |
| --- | --- |
| 创建 Span | 创建新的 Span |
| **注入 SpanContext** | 将跨进程调用携带的 Baggage 数据记录到当前 SpanContext 中（对应 **Inject**） |
| **提取 SpanContext** | 将当前 SpanContext 中的全局信息提取出来，封装成 Baggage 用于后续的跨进程调用（对应 **Extract**） |

> [!note] 一句话串起来
> **Tracer 创建 Span → Span 打 Tag/Log → 跨进程时用 Tracer.Inject 把 SpanContext（含 Baggage）写入载体 → 下游 Tracer.Extract 取出 SpanContext → 用 ChildOf / FollowsFrom 建引用 → Span.Finish 关闭。**

#### 5.8 本讲总结（p47）

本讲介绍了 **Trace、Span、Logs、Tags、SpanContext** 等 OpenTracing 规范的核心概念，以及规范定义的**核心接口功能**。SkyWalking 作为 OpenTracing 的实现之一，理解这些概念有助于理解 SkyWalking 的实现。

> [!question] 自测（第 05 讲）
> 1. OpenTracing 是为了解决什么问题而出现的？它提供的是什么级别的 API？
> 2. 一条 Trace 在 OpenTracing 中被建模成什么数据结构？
> 3. Span 的定义？一个 Span 包含哪 7 类信息？
> 4. Span Tag 的键有什么强制要求？值可以是哪些类型？
> 5. ChildOf 与 FollowsFrom 的区别？各举一个原文例子。
> 6. 一个父级 Span 面对多个并行子 Span 时是什么行为？
> 7. Logs 与 Tags 的核心区别是什么？异常堆栈记在哪儿？
> 8. SpanContext 表示什么？Baggage 存放在哪里、作用范围是什么？
> 9. 为什么 Baggage 不能塞太多数据？
> 10. Inject 与 Extract 分别做什么？它们归属于哪个接口？
> 11. Span 接口必须实现的 6 项功能？Tracer 接口的 3 项？
> 12. 获取 SpanContext 实例有哪两种途径？

---

### 第 06 讲 为何各大开源框架专宠 SPI 技术？（p48）

> [!tip] 本讲定位
> 前面几讲铺垫了 Byte Buddy、Java Agent、OpenTracing。本讲讲 **SPI**——**SkyWalking Agent 和 OAP 都会用到**的技术。注意作者埋的一个关键结论：**SkyWalking 用的是 JDK SPI，而不是 Dubbo SPI**（Dubbo SPI 只是作为思路扩展）。

#### 6.1 JDK SPI 机制（p48）

**SPI（Service Provider Interface）**主要是被**框架开发人员**使用的一种技术。

**经典动机**：用 Java 访问数据库时会用到 `java.sql.Driver` 接口，每个数据库厂商使用的协议不同、提供的 `java.sql.Driver` 实现也不同；开发 `java.sql.Driver` 接口时，开发人员**并不清楚用户最终会使用哪个数据库**。这种情况下就可以用 **Java SPI 机制**为 `java.sql.Driver` 接口寻找具体实现。

**工作机制**（三步）：

1. 服务提供者提供了一种接口的实现之后，需要在 Classpath 下的 **`META-INF/services/`** 目录里创建一个**以服务接口命名**的文件；
2. 该文件记录了这个 jar 包提供的服务接口的**具体实现类**（全限定名）；
3. 应用引入该 jar 包并使用该服务时，JDK SPI 查找 jar 包中 `META-INF/services/` 下的配置文件获得具体实现类名，进行**实现类的加载和实例化**，最终使用该实现类完成业务功能。

##### 6.1.1 Log 示例：完整的 JDK SPI 使用方式（p48）

**① 定义接口**（模拟日志打印功能）：

```java
public interface Log {
    void log(String info);
}
```

**② 提供两个实现**（Logback 与 Log4j，代表两个不同日志框架的实现）：

```java
public class Logback implements Log {
    @Override
    public void log(String info) {
        System.out.println("Logback:" + info);
    }
}
public class Log4j implements Log {
    @Override
    public void log(String info) {
        System.out.println("Log4j:" + info);
    }
}
```

**③ 配置文件**：在项目的 `resources/META-INF/services` 目录下添加名为 **`com.xxx.Log`** 的文件（文件名 = 服务接口全限定名）：

```
com.xxx.impl.Log4j
com.xxx.impl.Logback
```

**④ 使用方**：加载上述配置文件，创建全部 Log 接口实现的实例并执行 `log()`：

```java
public class Main {
    public static void main(String[] args) {
        ServiceLoader<Log> serviceLoader =
                ServiceLoader.load(Log.class);
        Iterator<Log> iterator = serviceLoader.iterator();
        while (iterator.hasNext()) {
            Log log = iterator.next();
            log.log("JDK SPI");
        }
    }
}
// 输出如下:
// Log4j:JDK SPI
// Logback:JDK SPI
```

> [!note] 考点
> 输出顺序与配置文件中的**书写顺序一致**（Log4j 在前），说明 JDK SPI 是**按配置文件顺序遍历**的。文件名必须是接口全限定名，内容每行一个实现类全限定名。

#### 6.2 JDK SPI 源码分析（p49）

入口方法是 `ServiceLoader.load()`。

##### 6.2.1 load()：获取 ClassLoader 后调用 reload()（p49）

在 `ServiceLoader.load()` 方法中，首先尝试获取当前使用的 ClassLoader（**获取当前线程绑定的 ClassLoader，查找失败后使用 SystemClassLoader**），然后调用 **`reload()`** 方法。

> [!info] 建议复习原书图表：第 49–50 页 - ServiceLoader.load() 调用关系图
> 核心结论：**`load()` → `reload()`** 两级；ClassLoader 的选择顺序是「**线程上下文 ClassLoader → 失败则 SystemClassLoader**」，这保证了在复杂 ClassLoader 环境（如 Agent、容器）下也能找到 Classpath 里的 SPI 配置。

##### 6.2.2 reload()：清空缓存 + 创建 LazyIterator（p50）

`reload()` 方法首先**清理 providers 缓存**（`LinkedHashMap` 类型的集合），该缓存用来记录 ServiceLoader 创建的实现对象，其中 **Key 为实现类的完整类名，Value 为实现类的对象**；之后创建 **`LazyIterator`** 迭代器，用于读取 SPI 配置文件并实例化实现类对象。

```java
// 缓存，用来缓存 ServiceLoader创建的实现对象
private LinkedHashMap<String,S> providers = new LinkedHashMap<>();
public void reload() {
    providers.clear(); // 清空缓存
    lookupIterator = new LazyIterator(service, loader); // 迭代器
}
```

##### 6.2.3 LazyIterator：hasNextService() 查找并解析配置文件（p50）

示例 `main()` 中使用的迭代器底层就是 `ServiceLoader.LazyIterator`。`Iterator` 接口的两个关键方法对应关系：**`next()` 最终调用 `nextService()`，`hasNext()` 最终调用 `hasNextService()`**。

```java
private static final String PREFIX = "META-INF/services/";
Enumeration<URL> configs = null;
Iterator<String> pending = null;
String nextName = null;
private boolean hasNextService() {
    if (nextName != null) {
        return true;
    }
    if (configs == null) {
        // PREFIX前缀与服务接⼝的名称拼接起来，就是META-INF⽬录下定义的SPI配
        // 置文件(即⽰例中的META-INF/services/com.xxx.Log)
        String fullName = PREFIX + service.getName();
        // 加载配置文件
        if (loader == null)
            configs = ClassLoader.getSystemResources(fullName);
        else
            configs = loader.getResources(fullName);
    }
    // 按⾏SPI遍历配置文件的内容
    while ((pending == null) || !pending.hasNext()) {
        if (!configs.hasMoreElements()) {
            return false;
        }
        // 解析配置文件
        pending = parse(service, configs.nextElement());
    }
    nextName = pending.next(); // 更新 nextName字段
    return true;
}
```

> [!note] 关键实现细节
> - 配置文件的全路径 = **`META-INF/services/` + 接口全限定名**（常量 `PREFIX`）；
> - `loader == null` 时用 `ClassLoader.getSystemResources()`，否则用 `loader.getResources()`——即**同一个接口名在 Classpath 下可以有多个配置文件**（多 jar 包各提供一个），用 `Enumeration<URL>` 遍历；
> - `parse()` 按行解析，`pending` 是待处理的类名迭代器，`nextName` 是下一个待实例化类名。

##### 6.2.4 nextService()：实例化并缓存（p51）

```java
private S nextService() {
    String cn = nextName;
    nextName = null;
    // 加载 nextName字段指定的类
    Class<?> c = Class.forName(cn, false, loader);
    if (!service.isAssignableFrom(c)) { // 检测类型
        fail(service, "Provider " + cn  + " not a subtype");
    }
    S p = service.cast(c.newInstance()); // 创建实现类的对象
    providers.put(cn, p); // 将实现类名称以及相应实例对象添加到缓存
    return p;
}
```

> [!warning] 易错点（面试高频）
> 1. `Class.forName(cn, false, loader)` 第二个参数是 **`false`**——只加载**不做初始化**（不触发 static 块）；
> 2. 实例化用的是 **`c.newInstance()`**，即实现类**必须有无参 public 构造方法**，否则 SPI 加载失败；
> 3. 类型不匹配时报 `"Provider xxx not a subtype"`；
> 4. 实例化的对象会放进 `providers`（LinkedHashMap）缓存，**Key 是全类名**。

##### 6.2.5 ServiceLoader.iterator()：缓存优先（p51）

`main()` 里真正使用的迭代器：

```java
public Iterator<S> iterator() {
    return new Iterator<S>() {
        // knownProviders⽤来迭代 providers缓存
        Iterator<Map.Entry<String,S>> knownProviders
            = providers.entrySet().iterator();
        public boolean hasNext() {
            // 先⾛查询缓存，缓存查询失败，再通过 LazyIterator加载
            if (knownProviders.hasNext())
                return true;
            return lookupIterator.hasNext();
        }
        public S next() {
            // 先⾛查询缓存，缓存查询失败，再通过 LazyIterator加载
            if (knownProviders.hasNext())
                return knownProviders.next().getValue();
            return lookupIterator.next();
        }
        // 省略remove()⽅法
    };
```

> [!note] 考点
> 迭代器的策略是**先查 `providers` 缓存，缓存没有再走 `LazyIterator`**。所以 `ServiceLoader` 是**懒加载 + 缓存**的组合：第一次遍历才实例化，之后再遍历直接命中缓存。注意 `knownProviders` 是在 `iterator()` 调用瞬间对 `providers` 做的**快照迭代器**。

#### 6.3 JDK SPI 在 JDBC 中的应用（p51）

JDK 中只定义了一个 `java.sql.Driver` 接口，具体实现由不同数据库厂商提供。以 MySQL 的 JDBC 实现包为例：

**① 驱动 jar 中的配置文件**：`mysql-connector-java-*.jar` 中 `META-INF/services` 目录下有一个 `java.sql.Driver` 文件，只有一行内容：

```
com.mysql.cj.jdbc.Driver
```

**② 用户代码**：

```java
String url = "jdbc:xxx://xxx:xxx/xxx";
Connection conn = DriverManager.getConnection(url, username, pwd);
```

**③ DriverManager 的静态初始化**：

```java
static {
    loadInitialDrivers();
    println("JDBC DriverManager initialized");
}
```

调用 `getConnection()` 时 `DriverManager` 类被 JVM 加载、解析并**触发 static 代码块**，在 `loadInitialDrivers()` 中通过 JDK SPI 扫描 Classpath 下 `java.sql.Driver` 接口实现类并实例化：

```java
private static void loadInitialDrivers() {
    String drivers = System.getProperty("jdbc.drivers")
    // 使⽤ JDK SPI机制加载所有 java.sql.Driver实现类
    ServiceLoader<Driver> loadedDrivers =
           ServiceLoader.load(Driver.class);
    Iterator<Driver> driversIterator = loadedDrivers.iterator();
    while(driversIterator.hasNext()) {
        driversIterator.next();
    }
    String[] driversList = drivers.split(":");
    for (String aDriver : driversList) { // 初始化Driver实现类
        Class.forName(aDriver, true,
            ClassLoader.getSystemClassLoader());
    }
}
```

**④ 驱动实现类的自我注册**：MySQL 的 `com.mysql.cj.jdbc.Driver` 中同样有一段 static 代码块，创建 Driver 对象并注册到 `DriverManager.registeredDrivers` 集合（`CopyOnWriteArrayList` 类型）：

```java
static {
   java.sql.DriverManager.registerDriver(new Driver());
}
```

**⑤ getConnection() 取用**：

```java
private static Connection getConnection(String url, java.util.Properties info, Cla
ss<?> caller) throws SQLException {
    // 省略 try/catch代码块以及权限处理逻辑
    for(DriverInfo aDriver : registeredDrivers) {
        Connection con = aDriver.driver.connect(url, info);
        return con;
    }
}
```

> [!info] 建议复习原书图表：第 51–53 页 - JDBC SPI 加载链路
> 核心结论：**SPI 只负责「把实现类找出来并实例化」，真正的注册动作由实现类自己的 static 块完成**（`DriverManager.registerDriver(new Driver())`）。这就是 `Class.forName("com.mysql.cj.jdbc.Driver")`（JDBC 4.0 之前的写法）在 **JDBC 4.0 之后可以省略**的原因——SPI 已经替你加载了。

#### 6.4 Dubbo 对 JDK SPI 的改进（p53）

**JDK SPI 的缺陷**：查找具体实现类的过程中需要遍历 SPI 配置文件中定义的**所有实现类**，该过程会将这些实现类**全部实例化**。如果配置文件里定义了多个实现类而我们只需要其中一个，就会**生成不必要的对象**。

> [!warning] 重要结论
> Dubbo 自己设计了一套 SPI 实现（思想与 JDK SPI 类似），但 **SkyWalking 使用的是 JDK SPI 而不是 Dubbo SPI**。本节的 Dubbo SPI 只是**思路扩展**。

**改进点 1：配置文件改成 KV 格式**

```
dubbo=org.apache.dubbo.rpc.protocol.dubbo.DubboProtocol
```

key 是一个简单标记，查找实现类时可以**指定 key 选择具体实现**（指定 `dubbo` 就得到 `DubboProtocol`）。

**改进点 2：ExtensionLoader 按 key 懒加载**

核心实现是 `ExtensionLoader`（位于 `dubbo-common` 模块的 `extension` 包中），功能类似 JDK 的 `java.util.ServiceLoader`：

```java
Protocol protocol = ExtensionLoader.getExtensionLoader(Protocol.class)
      .getExtension("dubbo");
// 很明显，在查找 Protocol这个接⼝的实现类时，还指定了"dubbo"这个key
```

`getExtensionLoader()` 根据接口类型从缓存中查找相应的 `ExtensionLoader`：

```java
private static final ConcurrentMap<Class<?>, ExtensionLoader<?>>
    EXTENSION_LOADERS = new ConcurrentHashMap<>();
public static <T> ExtensionLoader<T> getExtensionLoader(Class<T> type) {
    ExtensionLoader<T> loader =
         (ExtensionLoader<T>) EXTENSION_LOADERS.get(type);
    if (loader == null) {
        EXTENSION_LOADERS.putIfAbsent(type,
               new ExtensionLoader<T>(type));
        loader = (ExtensionLoader<T>) EXTENSION_LOADERS.get(type);
    }
    return loader;
}
```

`getExtension()` 根据传入的 key 查找相应实现类，实例化后返回：

```java
// 缓存，记录了 key到实现类对象Holder之间的映射关系
private final ConcurrentMap<String, Holder<Object>> cachedInstances =
     new ConcurrentHashMap<>();
public T getExtension(String name) {
    Holder<Object> holder = getOrCreateHolder(name);
    Object instance = holder.get();
    if (instance == null) { // double-check防⽌并发问题
        synchronized (holder) {
            instance = holder.get();
            if (instance == null) {
                // createExtension()⽅法中完成了 SPI配置文件的查找以及实现类
                // 的实例化，具体实现与 JDK SPI原理类似，其中还会处理 Dubbo中
                // ⾃定义的⼀些注解，不再展开分析
                instance = createExtension(name);
                holder.set(instance);
            }
        }
    }
    return (T) instance;
}
```

> [!note] 考点对比：JDK SPI vs Dubbo SPI
> | | JDK SPI | Dubbo SPI |
> | --- | --- | --- |
> | 配置文件格式 | 每行一个全限定类名 | **KV 格式** `key=全限定类名` |
> | 选取方式 | 只能全量遍历 | **按 name（key）精确选取** |
> | 实例化时机 | 遍历到就实例化（**可能生成不需要的对象**） | 按需实例化，**只实例化被请求的那一个** |
> | 并发处理 | 无 | `Holder` + **double-check + synchronized** |
> | 缓存 | `LinkedHashMap<String,S> providers` | `ConcurrentMap<String, Holder<Object>> cachedInstances` |
> | 扩展 | 无 | 支持 Dubbo 自定义注解（AOP、自适应扩展等） |
> | SkyWalking 是否使用 | **是** | 否 |

#### 6.5 本讲总结（p54）

本讲四段式：
1. 介绍 **JDK SPI 机制原理**，用 Log 示例演示使用方式；
2. 深入 **`ServiceLoader` 源码**分析 JDK SPI 的实现（`load()` → `reload()` → `LazyIterator` → `hasNextService()` / `nextService()` → `iterator()` 缓存优先）；
3. 介绍 **JDBC 4.0 如何用 JDK SPI 加载数据库驱动类**；
4. 介绍 **Dubbo 对 JDK SPI 的改进**（KV 配置 + 按 key 懒加载）。

> [!question] 自测（第 06 讲）
> 1. SPI 主要面向谁？为什么 `java.sql.Driver` 必须用 SPI？
> 2. SPI 配置文件放在哪个目录、文件名是什么、内容格式是什么？
> 3. `ServiceLoader.load()` 选择 ClassLoader 的顺序？
> 4. `reload()` 做了哪两件事？`providers` 的 K/V 分别是什么？
> 5. 配置文件全路径是怎么拼出来的？多个 jar 都提供同名配置文件时怎么遍历？
> 6. `nextService()` 里 `Class.forName(cn, false, loader)` 的 `false` 意味着什么？实例化要求实现类具备什么？
> 7. `ServiceLoader.iterator()` 的查找顺序是什么？
> 8. JDBC 4.0 中，SPI 负责什么、驱动注册由谁完成？`registeredDrivers` 是什么类型？
> 9. JDK SPI 最大的浪费是什么？Dubbo 怎么解决的？
> 10. `ExtensionLoader.getExtension()` 如何保证并发安全？
> 11. SkyWalking 用的是 JDK SPI 还是 Dubbo SPI？

---

### 第 07 讲 Java High Level Client，读写 ES 利器（p55）

> [!tip] 本讲定位
> SkyWalking OAP 后端可以使用多种存储做持久化（MySQL、TiDB 等），**默认使用 ElasticSearch**，后续源码分析也**以 ES 作为主要存储**。SkyWalking 中的 `ElasticSearchClient` 是对 **High Level REST Client 的封装**——所以本讲是后面读 OAP 存储层的前置课。

#### 7.1 ElasticSearch 基本概念（p55）

**ES 与 Lucene 的关系**：Elasticsearch 是一个基于 **Apache Lucene** 的开源搜索引擎。Lucene 可以认为是迄今最先进、性能最好、功能最全的搜索引擎库，但它**只是一个工具库**、本身使用比较复杂，直接使用要求开发人员具备检索方面的知识。ES 用 Java 对 Lucene 进行了封装，提供简单易用的 **RESTful API**，**隐藏 Lucene 的复杂性**，降低了全文检索的编程门槛。

##### 7.1.1 ES 概念与数据库概念映射（p55）

> [!info] 建议复习原书图表：第 55 页 - ES 概念与数据库概念映射图
> 核心结论：**Index ≈ Table，Document ≈ Row，Field ≈ Column**。用关系库的心智模型可以直接上手 ES。
> **版本演进（必背）**：老版本 ES 中 Index 与 Document 之间还有 **Type** 概念（每个 Index 下可建多个 Type，Document 存储需指定 Index 和 Type）；**ES 6.0 起单个 Index 只能有一个 Type**；**ES 7.0 以后不建议使用 Type**；**ES 8.0 以后完全不支持 Type**。

##### 7.1.2 Document（p55）

**Document 是构建 Index 的基本单元**。例如一条订单数据就是一个 Document，其中可以包含多个 Field（订单创建时间、价格、明细等）。Document 以 **JSON 格式**表示，Field 是这条 JSON 数据中的字段：

```json
{
  "_index": "order_index",
  "_type": "1",
  "_id": "kg72dW8BOCMUWGurIFiy",
  "_version": 1,
  "_score": 1,
  "_source": {
    "create_time": "2020-02-01 17:35:00",
    "creator": "xxxxx",
    "order_status": "NEW",
    "price": 100.00,
  }
}
```

> [!note] 元数据字段
> `_index` / `_type` / `_id` / `_version` / `_score` 是 ES 的元数据，业务数据全部放在 `_source` 里。后面 SkyWalking 存储 Trace 时，`trace_id`、`segment_id`、`service_id` 就是放在 `_source` 里的自定义 Field。

##### 7.1.3 Index（p56）

**Index 是具有某些类似特征的 Document 的集合**，Index 与 Document 的关系就类似于数据库中 **Table 与 Row** 的关系。一个 Index 中可以存储任意数量的 Document。对 Document 的**添加、删除、更新、搜索**等操作，都需要**明确指定 Index 名称**。

##### 7.1.4 Index Template（模板）（p56）

Index Template 一般包含 **settings、mappings、index_patterns、order、aliases** 五部分：

| 部分 | 作用 |
| --- | --- |
| **index_patterns** | 负责匹配 Index 名称，Template **只会应用到名称与之匹配的 Index**；而且 **ES 只在 Index 创建的时候应用匹配的 Template**，后续修改 Template **不会影响已有的 Index**。通过 index_patterns 可以让多个 Index 复用一个 Template |
| **settings** | 设置 Index 相关配置信息，如**分片数、副本数、refresh 间隔** |
| **mappings** | 说明信息，类似于定义该 Index 的 **schema**，例如指定每个 Field 的数据类型 |
| **order** | 多个 Template 同时匹配一个 Index 时，配置不一致**以 order 最大值为准**（默认 0）。另外，**创建 Index 命令中自带 settings 或 mappings 时其优先级最高** |
| **aliases** | 为匹配的 Index 创建别名。可通过 `http://localhost:9200/_alias/*` 获取所有别名与 Index 的对应关系 |

**SkyWalking 使用的 segment 模板**（匹配所有 `segment-*` 索引；`segment-yyyyMMdd` 索引用来存储 **Trace 数据**）：

```json
{
    "segment": {
        "order": 0,
        "index_patterns": [
            "segment-*"
        ],
        "settings": {
            "index": {
                "refresh_interval": "3s",
                "number_of_shards": "2",
                "number_of_replicas": "0"
                // 省略 analysis字段设置
            }
        },
        "mappings": {
            "type": {
                "properties": {
                    "segment_id": {
                        "type": "keyword"
                    },
                    "trace_id": {
                        "type": "keyword"
                    },
                    "service_id": {
                        "type": "integer"
                    },
                    // 省略其他字段的设置
                }
            }
        },
        "aliases": { // 为匹配的Index创建别名
            "segment": {}
        }
    }
}
```

> [!note] 考点：SkyWalking 的 ES 存储参数
> `refresh_interval: 3s`、`number_of_shards: 2`、`number_of_replicas: 0`；`segment_id` 与 `trace_id` 是 **keyword**（不分词，用于精确匹配与聚合），`service_id` 是 **integer**；别名统一叫 `segment`（所以查 Trace 时用别名 `segment` 就能跨日期索引查询）。

#### 7.2 节点角色（p57）

一个 ES 集群由一个或多个节点组成，这些节点共同存储集群中的所有数据，ES 提供**跨节点的联合索引和搜索**功能。**集群名称是 ES 集群的唯一标识**，请求集群时都要用到；同一网络环境中必须保证集群名称不重复，否则节点可能**加入到错误的集群**。

**发现机制**：ES 集群是**去中心化**的，节点相互发现基于 **Pull-Push 版本的 Gossip 算法**实现；**Zen Discovery** 是 ES 默认的发现实现，提供**广播和单播**能力。

| 节点角色 | 说明 |
| --- | --- |
| **Master Eligible Node**（候选主节点） | 可以被选举为 Master 的候选节点 |
| **Master Node**（主节点） | 完成节点发现阶段后才进入主节点选举；为防止网络分区下的**脑裂**问题，一般采用 **quorum 版本的 Bully 算法变体**（原书未展开算法原理）。主节点从候选主节点中选举产生，负责管理集群、通过广播机制与其他节点维持关系、负责集群中的 **DDL 操作**（创建/删除索引）、管理其他节点上的分片 |
| **Data Node**（数据节点） | 存放数据，负责数据的增删改查 |
| **Coordinating Node**（协调节点） | **每个节点都是一个潜在的协调节点**；作用是响应客户端请求，将各个分片的数据汇总后一并返回客户端，因此需要**足够的 CPU 和内存**处理汇总操作 |
| **Ingest Node**（提取节点） | 能执行预处理管道，不负责数据也不负责集群相关事务 |

#### 7.3 分片 & 副本（p57）

**为什么要分片**：一个 Index 可以存储海量 Document，单台机器的磁盘无法存储；检索时单台机器也存在性能瓶颈。

ES 把单个 Index 分割成多个**分片**，创建 Index 时可以按预估值指定任意数量的分片。逻辑上每个分片属于一个 Index，但**单个分片都是一个功能齐全且独立的 Index**，一个分片可以被分配到集群中的任意节点。

**分片带来的两个能力**：
1. **容量水平扩展**——通过添加节点扩充集群容量；
2. **并发检索**——不同分片由不同 ES 节点检索，大大提高检索性能。

**路由公式**（必背）：

```
分片编号 = hash(key) % 主分片数量
```

key 默认是 ES 自动生成的 Id，用户也可以手动指定。**主分片的数量决定了 Document 所在的分片编号，所以创建 Index 之后主分片数量不能改变。**

> [!warning] 易错点
> 搜索时每个分片产生的部分查询结果由 ES 集群负责聚合，**整个过程对 Client 透明**，如同操作一个单节点 ES 实例。但**主分片数一旦确定就不可变**——这是分片设计最硬的约束，也是 SkyWalking 按天建索引（`segment-yyyyMMdd`）的原因之一：换一天就能换一套分片配置。

**副本**：单台服务器会因断电、系统崩溃、磁盘寿命到期等故障失效，此时该节点负责的分片无法对外服务。ES 的副本功能解决这一问题——每个分片分为**主分片**和**副本分片**（图中 p0/p1 是主分片，r0/r1 是相应的副本分片）。

副本的两个好处：
1. 主分片故障时**可通过副本继续提供服务**（所以**分片副本一般不与主分片分配到同一节点**）；
2. 查询操作**可以在副本上执行**，提升整个 ES 查询性能。

#### 7.4 ElasticSearch 写入流程简介（p58）

**分片是 ES 中最小的数据分配单位**（一个分片总是作为一个整体被分配到某个节点）。深入分片结构会发现：**一个分片是由多个 Segment 构成的**。

> [!info] 建议复习原书图表：第 58–59 页 - 分片与 Segment 结构图
> 核心结论：**Segment 是最小的数据存储单元**；ES 每隔一段时间产生一个新 Segment 用于写入最新数据，**旧的 Segment 不可改变**，只能用于查询、无法继续写入。

**「只写最新 Segment、旧 Segment 不变」这种设计的三点好处**（很多分布式系统都有类似设计）：

| 好处 | 原因 |
| --- | --- |
| 读操作不需要加锁 | 旧 Segment 不支持修改，省去锁本身以及竞争锁的开销 |
| 顺序写入 | 只有最新 Segment 支持写入，提升写入性能 |
| 更好利用文件系统 Cache | 只有最新 Segment 支持写入，提高写入和查询性能 |

**写入请求处理流程**：

1. 写入请求首先发往**协调节点**（可能是 Client 连接上的任意一个节点），协调节点**根据 Document Id 找到对应的主分片所在的节点**；
2. 由主分片所在节点处理写入请求：先写入 **Transaction Log**（类似很多分布式系统的 **WAL，Write-ahead Log**，防止数据丢失），而后将数据写入**内存**；
3. 默认**每隔 1 秒**同步到 **FileSystem Cache**（Cache 中的数据在后续查询中已可被查询）；
4. 默认**每隔 30s** 将 FileSystem Cache 中的数据写入**磁盘**（为降低数据丢失概率可缩短该时间，甚至设置成同步形式，相应地**写入性能也会受影响**）；
5. 写入其他副本的方式与写入主分片类似。

**三种副本写入策略**：

| 策略 | 语义 |
| --- | --- |
| **quorum**（默认） | **超过半数**副本写入成功后，写入请求即可返回客户端 |
| **one** | 只要成功写入**一个**副本，即可向客户端返回 |
| **all** | 成功写入**所有**副本之后，才能向客户端返回 |

**删除与更新（逻辑删除 + 版本）**：

- **删除**：ES 的删除操作只是**逻辑删除**。每个 Segment 中都维护一个 **`.del` 文件**，删除操作把相应 Document 在 `.del` 文件中**标记为已删除**；查询时依然能查到，但会在结果中把这些「已删除」的 Document **过滤掉**。
- **更新**：由于旧 Segment 文件无法修改，ES **无法直接修改**，而是引入**版本**概念——把旧版本 Document 在 `.del` 中标记为已删除，将**新版本 Document 索引到最新的 Segment** 中。
- **Segment Merge**：随着数据不断写入会产生很多小 Segment 文件，ES 会定期进行 **Segment Merge**，减少碎片文件、降低文件打开数、提升 I/O 性能。**Merge 过程中才会根据 `.del` 文件将被标记的 Document 真正删除——此时才是真正的物理删除。**

#### 7.5 ElasticSearch 查询流程简介（p60）

读操作分为**两个阶段**：

**① 查询阶段**：协调节点接受到读请求，并将请求分配到相应的分片上（**如果没有特殊指定，请求可能落到主分片，也可能落到副本分片，由协调节点的负载均衡算法确定**）。默认情况下，每个分片会创建一个**固定大小的优先级队列**（其中**只包含 Document Id 以及 Score，并不包含 Document 的具体内容**），并以 **Score 排序**，返回给协调节点。

**② 聚合提取阶段**：协调节点将拿到的全部优先级队列进行**合并排序**，然后再**通过 Document ID 查询对应的 Document**，并将这些 Document 组装到队列里返回给客户端。

> [!note] 考点：为什么要两阶段
> 第一阶段只传 **Id + Score**（不传内容），是为了**最小化网络传输**；只有最终胜出的那批 Id 才在第二阶段回查完整 Document。这就是深分页（`from` 很大）代价高的原因——回查条数随 `from+size` 增长。

#### 7.6 High Level REST Client 入门（p60）

##### 7.6.1 两种 Java Client 对比（p60）

两种 Client **底层都是通过 HTTP 接口与 ES 交互**：

| Client | 特点 |
| --- | --- |
| **Low Level REST Client** | 需要**使用方自己完成请求的序列化以及响应的反序列化** |
| **High Level REST Client** | **基于 Low Level REST Client 实现**；调用方直接使用特定的**请求/响应对象**即可完成数据读写，**完全屏蔽底层协议细节**，无需关心序列化问题。另外其 API 都有**同步**和**异步（`async` 开头）**两个版本——同步方法直接返回 response 对象，异步方法需要添加相应的 **Listener** 监听并处理返回结果 |

> [!note] 关键结论
> **SkyWalking 提供的 `ElasticSearchClient` 是对 High Level REST Client 的封装**。本讲可作为 High Level REST Client 的入门参考。

##### 7.6.2 初始化 RestHighLevelClient（p60）

第一步是初始化 `RestHighLevelClient` 对象，该过程底层会初始化**线程池**以及网络请求所需的资源，**类似于 JDBC 中的 Connection 对象**：

```java
RestHighLevelClient client = new RestHighLevelClient(
   RestClient.builder( // 指定 ElasticSearch 集群各个节点的地址和端⼝号
            new HttpHost("localhost", 9200, "http"),
            new HttpHost("localhost", 9201, "http")));
```

##### 7.6.3 创建 Index（p61）

```java
// 创建 CreateIndexRequest请求，该请求会创建⼀个名为"skywalking"的 Index，
// 注意，Index 的名称必须是⼩写
CreateIndexRequest request = new CreateIndexRequest("skywalking");
// 在 CreateIndexRequest请求中设置 Index的 setting信息
request.settings(Settings.builder()
        .put("index.number_of_shards", 3)   // 设置分片数量
        .put("index.number_of_replicas", 2)  // 设置副本数量
);
// 在 CreateIndexRequest请求中设置 Index的 Mapping信息，新建的 Index⾥有
// 个user和message两个字段，都为text类型，还有⼀个 age字段，为 integer类型
request.mapping("type", "user", "type=text", "age", "type=integer",
   "message", "type=text");
// 设置请求的超时时间
request.timeout(TimeValue.timeValueSeconds(5));
// 发送 CreateIndex请求
CreateIndexResponse response = client.indices().create(request);
// 这⾥关⼼ CreateIndexResponse响应的 isAcknowledged字段值
// 该字段为 true则表⽰ ElasticSearch已处理该请求
boolean acknowledged = response.isAcknowledged();
Assert.assertTrue(acknowledged);
```

> [!warning] 易错点
> **Index 名称必须是小写**。`CreateIndexResponse.isAcknowledged() == true` **只表示 ES 已处理该请求**，不代表分片已全部就绪。

##### 7.6.4 写入 Document（p61）

```java
// 创建 IndexRequest请求，这⾥需要指定 Index名称
IndexRequest request = new IndexRequest("skywalking");
request.type("type");
request.id("1");  // Document Id，不指定的话，ElasticSearch 为其⾃动分配
// Document的具体内容
String jsonString = "{" +
        "\"user\":\"kim\"," +
        "\"postDate\":\"2013-01-30\"," +
        "\"age\":29," +
        "\"message\":\"trying out Elasticsearch\"" +
        "}";
request.source(jsonString, XContentType.JSON);
// 发送 IndexRequest请求，不抛异常，就是创建成了
IndexResponse response = client.index(request);
System.out.println(response);
// 输出如下：
// IndexResponse[index=skywalking,type=type,id=1,version=1,
// result=created,seqNo=0,primaryTerm=1,shards=
// {"total":3,"successful":1,"failed":0}]
// -----------------------
// IndexResponse 中包含写⼊的 Index名称、Document Id，Document 版本，创建的
// result等重要信息
```

##### 7.6.5 GetRequest 按 Id 查询（p62）

```java
try {
    // 创建 GetRequest请求，这⾥指定 Index、type以及 Document Id，
    // 在⾼版本中，type参数已经消失
    GetRequest request = new GetRequest("skywalking", "type", "1");
    // 发送 GetRequest请求
    GetResponse response = client.get(request);
    // 从 GetResponse响应中可以拿到相应的 Document以及相关信息
    String index = response.getIndex(); // 获取 Index名称
    String id = response.getId();// 获取 Document Id
    if (response.isExists()) { // 检查 Document是否存在
        long version = response.getVersion(); // Document版本
        System.out.println("version:" + version);
        // 获取不同格式的 Document内容
        String sourceAsString = response.getSourceAsString();
        System.out.println("sourceAsString:" + sourceAsString);
        Map<String, Object> sourceAsMap = response.getSourceAsMap();
        System.out.println("sourceAsMap:" + sourceAsMap);
        byte[] sourceAsBytes = response.getSourceAsBytes();
        // 按照字段进⾏遍历
        Map<String, DocumentField> fields = response.getFields();
        for (Map.Entry<String, DocumentField> entry :
                 fields.entrySet()) {
            DocumentField documentField = entry.getValue();
            String name = documentField.getName();
            Object value = documentField.getValue();
            System.out.println(name + ":" + value);
        }
    } else {
        System.out.println("Document Not Exist!");
    }
} catch (ElasticsearchParseException e) { // Index不存在的异常
    if (e.status() == RestStatus.NOT_FOUND) {
        System.err.println("Can find index");
    }
}
// 输出如下：
// version:1
// sourceAsString:{"user":"kim","postDate":"2013-01-30",
// "age":29,"message":"trying out Elasticsearch"}
// sourceAsMap:{postDate=2013-01-30, message=trying out Elasticsearch,
// user=kim, age=29}
// _seq_no:0
// _primary_term:1
```

##### 7.6.6 exists：只检测是否存在（p63）

有时只想检测某个 Document 是否存在、不想查询具体内容，可以用 `exists()`——它发送的**还是 GetRequest**，但可以指明此次请求**不查询 Document 的具体内容**，在 Document 较大时可以**节省带宽**：

```java
GetRequest request = new GetRequest("skywalking", "type", "1");
// 不查询 "_source"字段以及其他字段
request.fetchSourceContext(new FetchSourceContext(false));
request.storedFields("_none_");
// 通过exists()⽅法发送 GetRequest
boolean exists = client.exists(request);
Assert.assertTrue(exists);
```

##### 7.6.7 删除 Document（p63）

```java
DeleteRequest request = new DeleteRequest("skywalking", "type", "1");
DeleteResponse response = client.delete(request);
System.out.println(response);
// 输出：
// DeleteResponse[index=skywalking,type=type,id=1,version=5,
// result=deleted,shards=ShardInfo{total=3, successful=1,
// failures=[]}]
```

##### 7.6.8 更新 Document（p63）

```java
XContentBuilder builder = XContentFactory.jsonBuilder();
builder.startObject();
{
    builder.field("age", 30);
    builder.field("message", "update Test");
}
builder.endObject();
// 创建 UpdateReques请求
UpdateRequest request = new UpdateRequest("skywalking",
     "type","1").doc(builder);
// 发送请求
UpdateResponse updateResponse = client.update(request);
System.out.println(updateResponse);
// 输出：
// UpdateResponse[index=skywalking,type=type,id=1,version=2,seqNo=1,
// primaryTerm=1,result=updated,shards=ShardInfo{total=3,
// successful=1, failures=[]}]
// 注意，更新之后 Document version 会增加
```

##### 7.6.9 SearchRequest 检索与 Query DSL（p64）

**简单检索**（按 Id 查）：

```java
// 创建 SearchRequest请求
SearchRequest searchRequest = new SearchRequest("skywalking");
// 通过 SearchSourceBuilder,⽤来构造检索条件
SearchSourceBuilder searchSourceBuilder = new SearchSourceBuilder();
// 通过id进⾏检索，这⾥查询 Id为1和2的两个Document
searchSourceBuilder.query(QueryBuilders.idsQuery().addIds("1", "2"));
searchRequest.source(searchSourceBuilder);
// 发送 SearchRequest 请求
SearchResponse searchResponse = client.search(searchRequest);
// 遍历 SearchHit
SearchHit[] searchHits = searchResponse.getHits().getHits();
for (SearchHit searchHit : searchHits) {
    System.out.println(searchHit.getId() + ":" +
       searchHit.getSourceAsMap());
}
// 输出：
// 1:{postDate=2013-01-30, message=update Test, user=kim, age=31}
// 2:{postDate=2020-01-30, message=Test Message, user=Tom, age=51}
```

**Query DSL 的两类查询条件**：

| 类别 | 说明 | 典型 Query |
| --- | --- | --- |
| **Leaf 子句** | 一般针对**某个字段**的查询 | **Match Query**：最常用的 Full Text Query，既能处理全文字段，又能处理精确字段；**Term Query**：精确匹配字段值的查询；**Range Query**：针对一个字段的范围查询 |
| **Compound 子句** | 由一个或多个 Leaf 子句或 Compound 子句构成 | **Bool Query**：包含多个返回 Boolean 值的子句 |

**复杂查询示例**（Bool Query 组合）：

```java
// 创建 SearchRequest请求，查询的Index为skywalking
SearchRequest searchRequest = new SearchRequest("skywalking");
// 通过 SearchSourceBuilder,⽤来构造检索条件
SearchSourceBuilder sourceBuilder =
       SearchSourceBuilder.searchSource();
// 创建 BoolQueryBuilder
BoolQueryBuilder boolQueryBuilder = QueryBuilders.boolQuery();
// 符合条件的 Document中 age字段的值必须位于[10,40]这个范围
List<QueryBuilder> mustQueryList = boolQueryBuilder.must();
mustQueryList.add(QueryBuilders.rangeQuery("age").gte(10));
mustQueryList.add(QueryBuilders.rangeQuery("age").lte(40));
// 符合条件的 Document中 user字段的值必须为kim
boolQueryBuilder.must().add(
    QueryBuilders.termQuery("user", "kim"));
sourceBuilder.query(boolQueryBuilder);
searchRequest.source(sourceBuilder);
// 发送 SearchRequest 请求
SearchResponse searchResponse = client.search(searchRequest);
SearchHit[] searchHits = searchResponse.getHits().getHits();
for (SearchHit searchHit : searchHits) {
    System.out.println(searchHit.getId() + ":" +
       searchHit.getSourceAsMap());
}
// 输出:
// 1:{postDate=2013-01-30, message=update Test, user=kim, age=31}
```

等价于 SQL：`age >= 10 and age <= 40 and user == "kim"`。

##### 7.6.10 BulkProcessor 批量操作（p65）

`BulkProcessor` 会把多个请求积攒成一个 bulk，然后批量发给 ES 集群处理。**使用 BulkProcessor 可以减少请求发送次数、提高请求消息的有效负载、降低 ES 集群压力。**

**核心参数（必背）**：

| 参数 | 说明 | 默认值 |
| --- | --- | --- |
| `setBulkActions()` | 每个 `BulkRequest` 包含的请求数量 | **1000** |
| `setBulkSize()` | 每个 `BulkRequest` 的大小 | **5MB** |
| `setFlushInterval()` | 两次发送 `BulkRequest` 的时间间隔 | **没有默认值** |
| `setConcurrentRequests()` | 并发请求数（**积攒 BulkRequest 和发送 bulk 是异步的**，该值表示**发送 bulk 的并发线程数**，可以是任意大于 0 的数字；设为 **0 表示二者同步**） | **1** |
| `setBackoffPolicy()` | 最大重试次数和重试周期 | **最大重试 8 次，初始延迟 50 ms** |

**创建 BulkProcessor**：

```java
// 该 Listener可以监听每个 BulkRequest请求相关事件
BulkProcessor.Listener listener = new BulkProcessor.Listener() {...}
// 创建 BulkProcessor
BulkProcessor bulkProcessor = BulkProcessor.builder(client::bulkAsync,
         listener).setBulkActions(bulkActions)
         .setBulkSize(new ByteSizeValue(bulkSize, ByteSizeUnit.MB))
         .setFlushInterval(TimeValue.timeValueSeconds(flushInterval))
         .setConcurrentRequests(concurrentRequests)
         .setBackoffPolicy(BackoffPolicy.exponentialBackoff(
            TimeValue.timeValueMillis(100), 3)).build();
```

**Listener 的三个回调**：

```java
new BulkProcessor.Listener() {
   public void beforeBulk(long executionId, BulkRequest request) {
      ... // 在 BulkRequest请求发送之前，会触发该⽅法
   }
   public void afterBulk(long executionId, BulkRequest request,
      BulkResponse response) {
      ... // 在收到 BulkResponse响应时触发该⽅法，这⾥可以通过
          // response.hasFailures()⽅法判断请求是否失败
   }
   public void afterBulk(long executionId, BulkRequest request,
        Throwable failure) {
        ... // 在 BulkRequest请求抛出异常的时候，会触发该⽅法
   }
}
```

**添加请求与关闭**：

```java
bulkProcessor.add(new IndexRequest(...));
bulkProcessor.add(new DeleteRequest(...));
```

> [!note] 考点 + 实践要点
> 一般情况下**只需要在全局维护一个 `BulkProcessor` 对象**即可；在应用程序关闭之前需要通过 **`awaitClose()`** 等待全部请求发送出去后再关闭 BulkProcessor 对象。
> 这三个触发条件（条数达 1000 / 大小达 5MB / flush 间隔到达）**任意满足一个就发送**；SkyWalking OAP 正是靠 BulkProcessor 把海量 Trace/指标数据批量写入 ES 的。

#### 7.7 本讲总结（p66）

本讲四段式：
1. 介绍 ES 核心概念（并与数据库概念对比）；
2. 介绍 ES 集群中**各个节点的角色**，以及引入**分片和副本**要解决的问题；
3. 概述 ES **读写数据的核心流程**（写入：协调节点 → 主分片 → Translog → 内存 → FS Cache → 磁盘；读取：查询阶段 + 聚合提取阶段）；
4. 通过示例介绍 **High Level REST Client 的基本使用**（建索引 / 写 / 查 / exists / 删 / 改 / 检索 / 批量）。

> [!question] 自测（第 07 讲）
> 1. ES 与 Lucene 的关系？ES 解决了 Lucene 的什么问题？
> 2. Index / Document / Field 分别对应数据库的什么？Type 在 6.0 / 7.0 / 8.0 各是什么状态？
> 3. Index Template 包含哪五部分？`order` 冲突时如何裁决？修改 Template 会不会影响已有 Index？
> 4. SkyWalking 的 segment 模板中 refresh_interval / shards / replicas 各是多少？`trace_id` 是什么类型？
> 5. ES 有哪几种节点角色？主节点选举用什么算法防脑裂？哪个角色「每个节点都是」？
> 6. 分片路由公式？为什么创建 Index 后主分片数不能改？
> 7. 副本的两个好处？副本一般不与什么分配在同一节点？
> 8. 分片内部由什么构成？旧 Segment 不可变带来哪三点好处？
> 9. 写入流程中 Translog / 内存 / FileSystem Cache / 磁盘四步的默认时间参数？
> 10. 三种副本写入策略及其语义？
> 11. ES 的删除和更新分别是怎么实现的？什么时候才是真正的物理删除？
> 12. 查询的两个阶段分别做什么？优先级队列里装的是什么？
> 13. Low Level 与 High Level Client 的区别？High Level 的异步方法有什么特征？
> 14. 创建 Index 时名称有什么限制？`isAcknowledged()` 为 true 表示什么？
> 15. BulkProcessor 五个核心参数及默认值？关闭时要注意什么？

---

### 第 08 讲 搭建 SkyWalking 源码环境，开启征途（p67）

> [!tip] 本讲定位
> 第 02 讲装的是**运行**环境，本讲搭的是**源码**环境，并在 IDEA 中调试 SkyWalking Agent。最后用一整节介绍 **SkyWalking 源码各模块的功能**——这是后面几十讲源码分析的地图。
> **版本锚点**：后续全部源码分析基于 **v6.2.0**。

#### 8.1 搭建 SkyWalking 源码环境（p67）

##### 8.1.1 下载 SkyWalking 源码（p67）

```bash
git clone git@github.com:apache/skywalking.git
```

##### 8.1.2 切换分支（p67）

```bash
git checkout -b 6.2.0 v6.2.0
```

切换到 **v6.2.0 tag** 的源码，**后续源码分析过程都是基于 6.2.0 版本进行的**。

##### 8.1.3 导入 IDEA（p67）

在 IDEA 中点击 “Import Project”，选择 SkyWalking 源码目录导入。SkyWalking 是一个 **Maven** 项目，导入过程中会下载相关依赖 jar 包，**过程可能比较慢**。

##### 8.1.4 更新 submodule（p67）

全部 Maven 依赖下载完成后，在源码根目录执行：

```bash
git submodule init
git submodule update
```

##### 8.1.5 打包（p68）

```bash
mvn clean package -DskipTests -Dcheckstyle.skip
```

##### 8.1.6 标记 Generated Source Code 目录（p68）

打包过程中会自动生成一些代码，**必须将其目录设置为 Generated Source Codes，这样 IDEA 才能识别**。生成代码主要来源于两种方式：

1. SkyWalking Agent 与后端 OAP 之间通信用了 **gRPC**，其中的 **proto 文件**会生成一些 Java 代码；
2. SkyWalking OAP 中定义了 **OAL 语言**，打包过程中会生成一些 Java 代码。

**需要标记的目录（共 5 处）**：

| 目录 | 需标记的子目录 |
| --- | --- |
| `apm-protocol/apm-network/target/generated-sources/protobuf` | `grpc-java` 目录和 `java` 目录 |
| `oap-server/server-core/target/generated-sources/protobuf` | `grpc-java` 目录和 `java` 目录 |
| `oap-server/server-receiver-plugin/receiver-proto/target/generated-sources/protobuf` | `grpc-java` 目录和 `java` 目录 |
| `oap-server/exporter/target/generated-sources/protobuf` | `grpc-java` 目录和 `java` 目录 |
| `oap-server/server-configuration/grpc-configuration-sync/target/generated-sources/protobuf` | `grpc-java` 目录和 `java` 目录 |
| `/Users/xxx/SW/skywalking/oap-server/generated-analysis/target/generated-sources` | `oal` 目录 |

> [!warning] 易错点
> 不标记这些目录的话，IDEA 里 gRPC 生成的 `*Grpc` 类、OAL 生成的指标类会**满屏报红**，后面读源码时会被误导。最后一处的 `oal` 目录尤其容易被漏掉。

##### 8.1.7 安装 ElasticSearch（p69）

前文（第 02 讲）已完成 ES 安装，此处不展开。

##### 8.1.8 启动 OAP（p69）

在 IDEA 中找到 **`oap-server` 模块中的 `OAPServerStartUp` 类**，右键执行 `main()` 方法。启动过程中无异常日志，并看到如下信息即表示 **OAP 启动成功**：

```
... ... // 省略其他日志
Server started, host 0.0.0.0 listening on 11800
```

> [!note] 端口考点
> OAP 默认监听 **11800**（gRPC，Agent 上报用）；另外 UI/Rocketbot 后端用 **12800**（REST）。

##### 8.1.9 启动 SkyWalking Rocketbot（p69）

在 IDEA 中找到 **`apm-webapp` 模块**（Spring Boot Web 项目），执行 **`ApplicationStartUp`** 中的 `main()` 方法。正常启动后访问 **`localhost:8080`**，看到 Rocketbot 的 UI 界面即为启动成功。

##### 8.1.10 启动 demo-webapp 和 demo-provider（p69）

为了验证后端 OAP 以及前面打包生成的 SkyWalking Agent 是否可用，需要启动两个示例 demo：

1. 首先将整个 **skywalking-demo 项目移动到与 SkyWalking 源码项目同一级目录**，并导入 IDEA；
2. 然后修改 `demo-provider` 和 `demo-webapp` 模块的 **VM options** 参数，将其中 `-javaagent:` 指向的 `skywalking-agent.jar` **换成 SkyWalking 源码项目中的** `skywalking-agent.jar`，具体路径：

```
SkyWalking源码⽬录/skywalking-agent/skywalking-agent.jar
```

3. 其他配置无需修改，**依次启动 Zookeeper、demo-provider、demo-webapp**；
4. 启动成功后访问 **`http://localhost:8000/hello/xxx`**；
5. 待请求正常响应后，在 Rocketbot 中可以查询到相应的 **Trace 信息**以及两个项目相关的 **Metrics 监控信息**，即表示**整个源码环境搭建完成**。

#### 8.2 Debug SkyWalking 源码（p70）

1. 在 SkyWalking 源码项目中找到 **`SkyWalkingAgent.java`**（位于 **`apm-sniffer` 模块下的 `apm-agent` 子模块**中）；
2. 该类是 **SkyWalking Agent 的入口**，提供了 **`premain()` 方法**实现——与第 03 讲的 Java Agent 知识直接对接；
3. 在其中打一个断点，然后以 **Debug 模式重启 demo-webapp**，此时 demo-webapp 会停在该断点处。

> [!note] 调试链路小结
> `SkyWalkingAgent.premain()` → 加载插件 → Byte Buddy 增强 → 埋点生效 → 上报 gRPC(11800) → OAP 接收 → 写 ES → Rocketbot(8080) 查询展示。**整条链路在这一讲被一次性打通，后面每一讲都是把这条链路上的某个节点放大。**

#### 8.3 SkyWalking 源码结构（p71）

##### 8.3.1 整体结构（p71）

> [!info] 建议复习原书图表：第 71 页 - SkyWalking 源码整体结构图
> 核心结论：源码分为**三大块**——**Agent 侧（`apm-sniffer`）/ OAP 侧（`oap-server`）/ UI 侧（`apm-webapp` + `skywalking-ui`）**，两侧之间的**通信协议由 `apm-protocol/apm-network` 的 proto 定义**，`apm-commons` 是 Agent 与 OAP **共同依赖**的公共组件。读源码时先定位自己在大图上的哪一格，再看细节。

##### 8.3.2 apm-application-toolkit 模块（p72）

SkyWalking **提供给用户调用的工具箱**：
- 提供了对 **log4j、log4j2、logback** 等常见日志框架的接入接口；
- 提供了 **`@Trace` 注解**等。

> [!note] 易错点：API 与实现分离
> `apm-application-toolkit` 模块**类似于暴露 API 定义**，对应的处理逻辑在 **`apm-sniffer/apm-toolkit-activation`** 模块中实现。这种「用户 API 模块 + Agent 侧激活模块」的分层，与第 06 讲 SPI 的思路一脉相承：用户代码只依赖轻量的 toolkit，真正的埋点逻辑由 Agent 增强进来。

##### 8.3.3 apm-commons 模块（p72）

SkyWalking 的**公共组件和工具类**，包含两个子模块：

| 子模块 | 内容 |
| --- | --- |
| **apm-datacarrier** | 提供了一个**生产者-消费者模式的缓存组件（DataCarrier）**，**无论是在 Agent 端还是 OAP 端都依赖该组件** |
| **apm-util** | 常用工具类，例如字符串处理工具类（`StringUtil`）、占位符处理的工具类（`PropertyPlaceholderHelper`、`PlaceholderConfigurerSupport`）等 |

##### 8.3.4 apache-skywalking-apm 目录（p73）

SkyWalking **打包后使用的命令文件**都在此目录中，例如前文启动 OAP 和 Rocketbot 使用的 **`startup.sh`** 文件。

##### 8.3.5 apm-protocol 模块（p73）

该模块中**只有一个 `apm-network` 模块**，需要关注的是其中定义的 **`.proto` 文件**——定义了 **Agent 与后端 OAP 使用 gRPC 交互时的协议**。

##### 8.3.6 apm-sniffer 模块（p73）

> [!warning] 原文异常标注
> 原文写的是「apm-protocol 模块中有 4 个子模块」，但紧接着列出的 4 个子模块（`apm-agent`、`apm-agent-core`、`apm-sdk-plugin`、`apm-toolkit-activation`）**明显属于 `apm-sniffer`**，此处应为笔误。按语义理解为 **apm-sniffer 模块下的 4 个子模块**。

| 子模块 | 内容 |
| --- | --- |
| **apm-agent** | 包含 `SkyWalkingAgent` 类，是**整个 Agent 的入口** |
| **apm-agent-core** | **SkyWalking Agent 的核心实现都在该模块中**，也是课程第二部分重点分析的模块之一 |
| **apm-sdk-plugin** | SkyWalking Agent 使用了**微内核 + 插件**的架构，该模块下包含了 **SkyWalking Agent 的全部插件** |
| **apm-toolkit-activation** | `apm-application-toolkit` 模块的具体实现 |

##### 8.3.7 apm-webapp 模块（p73）

**SkyWalking Rocketbot 对应的后端**。

##### 8.3.8 oap-server 模块（p74）

SkyWalking OAP 的**全部实现**都在 `oap-server` 模块，其中包含多个子模块：

| 子模块 | 功能 |
| --- | --- |
| **exporter** | 负责**导出数据** |
| **generate-tool / generate-tool-grammar / generated-analysis** | 与 SkyWalking 自定义的 **OAL 语言**有关（后续课时详细介绍 OAL） |
| **server-alarm-plugin** | 负责实现 SkyWalking 的**告警功能** |
| **server-cluster-pulgin** | 负责 **OAP 的集群信息管理**，提供了接入多种第三方组件的相关插件 |
| **server-configuration** | 负责**管理 OAP 的配置信息**，也提供接入多种配置管理组件的相关插件 |
| **server-core** | **SkyWalking OAP 的核心实现都在该模块中** |
| **server-library** | OAP 及 OAP 各个插件依赖的公共模块，其中提供了**双队列 Buffer、请求远端的 Client** 等工具类；这些模块**都是独立于 SkyWalking OAP 体系之外的类库，我们可以直接拿走使用** |
| **server-query-plugin** | SkyWalking Rocketbot 发送的请求**首先由该模块接收处理**，目前该模块**只支持 GraphQL 查询** |
| **server-receiver-plugin** | SkyWalking Agent 发送来的 **Metrics、Trace 以及 Register** 等写入请求**都是首先由该模块接收处理的**；不仅如此，该模块还提供了多种**接收其他格式写入请求**的插件 |
| **server-starter** | **OAP 服务启动的入口** |
| **server-storage-plugin** | OAP 服务底层可以使用**多种存储**保存 Metrics 数据以及 Trace 数据，该模块包含接入相关存储的插件 |

##### 8.3.9 其他目录（p76）

| 目录 | 内容 |
| --- | --- |
| **skywalking-agent** | SkyWalking Agent **编译后生成的 jar 包**都会放到该目录中（即 `-javaagent:` 指向的那个 jar 的来源） |
| **skywalking-ui** | SkyWalking Rocketbot 的**前端** |

#### 8.4 本讲总结（p76）

本讲重点介绍了 **SkyWalking 源码环境的搭建流程**，搭建完成后启动 skywalking-demo 项目做了简单测试；之后深入介绍了 **SkyWalking 源码中各个模块的核心功能**——了解各模块的主要功能可以让后续的源码分析更加游刃有余。

> [!question] 自测（第 08 讲）
> 1. 源码分析基于哪个版本？切分支的命令是什么？
> 2. 打包命令是什么？为什么要跳过 checkstyle？
> 3. 打包后需要标记哪些 Generated Source Code 目录？生成代码的两种来源是什么？
> 4. OAP 启动类叫什么？启动成功的日志是什么？端口是多少？
> 5. Rocketbot 后端在哪个模块、启动类叫什么、访问端口是多少？
> 6. 让 demo 用上自己编译的 Agent，需要改什么参数、指向哪个路径？
> 7. Agent 入口类 `SkyWalkingAgent` 位于哪个模块？它提供的是 `premain()` 还是 `agentmain()`？
> 8. `apm-application-toolkit` 与 `apm-toolkit-activation` 的分工？
> 9. `apm-commons` 下两个子模块分别是什么？DataCarrier 被谁依赖？
> 10. `apm-sniffer` 的 4 个子模块及其作用？Agent 用的是什么架构？
> 11. OAP 侧：核心实现在哪？启动入口在哪？查询请求先到哪？Agent 上报先到哪？
> 12. `server-library` 的定位有什么特别之处？
> 13. Agent 与 OAP 的通信协议定义在哪？

---

### 第 09 讲 SkyWalking Agent 启动流程剖析，领略微内核架构之美（p78）

> [!tip] 本讲定位
> 前 8 讲是基础（Java Agent、Byte Buddy、OpenTracing、SPI、ES Client、源码环境）。**从本讲开始深入研究 SkyWalking Agent 的架构、原理与具体实现**，后面还会深入分析 Tomcat、Dubbo、MySQL 等常用插件。
> **本讲是整个 SkyWalking Agent 的框架性流程介绍**——先把主干走通，后面每一讲再放大某个节点。

#### 9.1 微内核架构（p78）

##### 9.1.1 什么是微内核架构（p78）

SkyWalking Agent 采用了**微内核架构（Microkernel Architecture）**，也被称为**插件化架构（Plug-in Architecture）**，是一种**面向功能进行拆分的可扩展性架构**。

**典型使用方**：基于产品的应用，例如 **IDEA、Eclipse** 这类 IDE 开发工具——内核非常精简，对 Maven、Gradle 等新功能的支持都以**插件**形式增加。

> [!info] 建议复习原书图表：第 78 页 - 微内核架构图（核心系统 + 插件模块）
> 核心结论：**内核功能比较稳定，只负责管理插件的生命周期**，不会因为系统功能扩展而不断修改；**功能上的扩展全部封装到插件之中**。插件模块是独立存在的模块，包含特定功能，能拓展核心系统的功能。通常不同插件互相独立（可以设计成插件依赖插件，但**应尽量让插件之间的相互依赖关系降低到最小，避免繁杂依赖带来扩展性问题**）。

##### 9.1.2 内核系统接入和管理插件的三件事（p78）

| 职责 | 说明 |
| --- | --- |
| **① 知道要加载哪些插件** | 一般通过**配置文件**或是**扫描 ClassPath** 的方式（例如前文介绍的 **SPI 技术**）确定待加载的插件 |
| **② 知道如何使用这些插件** | 微内核架构中需要**定义一套插件的规范**，内核系统会按照**统一的方式初始化、启动**这些插件 |
| **③ 成为插件消息的中转站** | 虽然插件之间完全解耦，但实际开发中总有意想不到的需求导致插件之间产生依赖或某些底层插件被复用，此时内核需要提供**一套规则，识别插件消息并能正确地在插件之间转发消息** |

##### 9.1.3 微内核架构的好处（p78）

| 好处 | 说明 |
| --- | --- |
| **测试成本下降** | 从软件工程角度看，微内核架构**将变化的部分和不变的部分拆分**，降低了测试成本，符合设计模式中的**开放封闭原则** |
| **稳定性** | 每个插件模块相对独立，即使其中一个插件有问题，也可以保证**内核系统以及其他插件的稳定性** |
| **可扩展性** | 增加新功能或接入新业务时**只需新增相应插件模块**；历史功能下线时**只需删除相应插件模块** |

##### 9.1.4 SkyWalking Agent 的落地映射（p79）

| 微内核概念 | SkyWalking 对应 |
| --- | --- |
| **内核系统** | **`apm-agent-core` 模块** |
| **插件模块** | **`apm-sdk-plugin` 模块中的各个子模块** |

#### 9.2 SkyWalking Agent 启动流程概述（p79）

入口是 `apm-agent` 模块中 **`SkyWalkingAgent` 类的 `premain()` 方法**，其中完成了 Agent 启动的全部流程（**七步，必背**）：

1. **初始化配置信息**——加载 `agent.config` 配置文件，其中会检测 Java Agent 参数以及环境变量是否覆盖了相应配置项；
2. **查找并解析 `skywalking-plugin.def` 插件文件**；
3. **`AgentClassLoader` 加载插件**；
4. **`PluginFinder` 对插件进行分类管理**；
5. **使用 Byte Buddy 库创建 `AgentBuilder`**——根据已加载的插件**动态增强目标类，插入埋点逻辑**；
6. **使用 JDK SPI 加载并启动 `BootService` 服务**；
7. **添加一个 JVM 钩子**，在 JVM 退出时关闭所有 BootService 服务。

```java
public static void premain(String agentArgs,
       Instrumentation instrumentation) throws PluginException {
    // 步骤1、初始化配置信息
    SnifferConfigInitializer.initialize(agentArgs);
    // 步骤2~4、查找并解析skywalking-plugin.def插件文件；
    // AgentClassLoader加载插件类并进⾏实例化；PluginFinder提供插件匹配的功能
    final PluginFinder pluginFinder = new PluginFinder(
       new PluginBootstrap().loadPlugins());
    // 步骤5、使⽤ Byte Buddy 库创建 AgentBuilder
    final ByteBuddy byteBuddy = new ByteBuddy()
       .with(TypeValidation.of(Config.Agent.IS_OPEN_DEBUGGING_CLASS));
    new AgentBuilder.Default(byteBuddy)...installOn(instrumentation);
    // 这⾥省略创建 AgentBuilder的具体代码，后⾯展开详细说
    // 步骤6、使⽤ JDK SPI加载的⽅式并启动 BootService 服务。
    ServiceManager.INSTANCE.boot();
    // 步骤7、添加⼀个JVM钩⼦
    Runtime.getRuntime().addShutdownHook(new Thread(new Runnable() {
      public void run() { ServiceManager.INSTANCE.shutdown(); }
    }, "skywalking service shutdown thread"));
}
```

> [!note] 一句话串起启动流程
> **配置 → 找插件 def → 用 AgentClassLoader 加载插件类 → PluginFinder 分类 → Byte Buddy 建 AgentBuilder 增强 → SPI 加载并启动 BootService → 注册 ShutdownHook 收尾。**

#### 9.3 初始化配置（p80）

启动 demo-webapp / demo-provider 时需要在 VM options 中指定 `agent.config` 配置文件（`skywalking_config` 参数）。配置项写法示例：

```properties
# 当前应⽤的服务名称，通过Skywalking Agent上报的Metrics、Trace数据都会
# 携带该信息进⾏标识
agent.service_name=${SW_AGENT_NAME:Your_ApplicationName}
```

> [!note] 与第 02 讲呼应
> 这里正是第 02 讲「Agent 配置四级覆盖、优先级 `探针配置 > JVM配置 > 系统环境变量配置 > agent.config 文件默认值`」在源码层面的实现。

**`SnifferConfigInitializer.initialize()` 把最终配置填充到 `Config` 的静态字段**，三步覆盖：

1. 将 `agent.config` 文件中全部配置信息填充到 `Config` 中相应的静态字段；
2. **解析系统环境变量值**，覆盖 `Config` 中相应的静态字段；
3. **解析 Java Agent 的参数**，覆盖 `Config` 中相应的静态字段。

```java
public static void initialize(String agentOptions) {
    // 步骤1、加载 agent.config配置文件
    InputStreamReader configFileStream = loadConfig();
    Properties properties = new Properties();
    properties.load(configFileStream);
    for (String key : properties.stringPropertyNames()) {
        String value = (String)properties.get(key);
        // 按照${配置项名称:默认值}的格式解析各个配置项
        properties.put(key, PropertyPlaceholderHelper.INSTANCE
            .replacePlaceholders(value, properties));
    }
    // 填充 Config中的静态字段
    ConfigInitializer.initialize(properties, Config.class);
    // 步骤2、解析环境变量，并覆盖 Config中相应的静态字段
    overrideConfigBySystemProp();
    // 步骤3、解析 Java Agent参数，并覆盖 Config中相应的静态字段
    overrideConfigByAgentOptions(agentOptions);
    // 检测SERVICE_NAME和BACKEND_SERVICE两个配置项，若为空则抛异常(略)
    IS_INIT_COMPLETED = true; // 更新初始化标记
}
```

##### 9.3.1 loadConfig()：配置文件从哪里来（p80）

`loadConfig()` 会**优先根据环境变量（`skywalking_config`）指定的 `agent.config` 文件路径加载**；若环境变量未指定 `skywalking_config` 配置，则到 **`skywalking-agent.jar` 同级的 `config` 目录**下查找 `agent.config` 配置文件。

##### 9.3.2 占位符解析（p80）

把配置加载到 `Properties` 之后，会使用 **`PropertyPlaceholderHelper`**（正是第 08 讲 `apm-util` 里提到的工具类）对配置信息进行解析，把 `${配置项名称:默认值}` 格式的配置值替换成其中的默认值。

##### 9.3.3 ConfigInitializer 填充（p81）

通过 `ConfigInitializer` 工具类，将配置信息填充到 `Config` 中的静态字段。

> [!info] 建议复习原书图表：第 81 页 - demo-provider 配置解析结果图
> 核心结论：`${SW_AGENT_NAME:Your_ApplicationName}` 这类占位符在未被环境变量覆盖时，**会被替换成冒号后面的默认值**（如 `Your_ApplicationName`）；最终 `Config` 里存的是**解析后的字符串**，不再带 `${}`。

##### 9.3.4 后两步覆盖（p81）

- **`overrideConfigBySystemProp()`**：遍历环境变量（即 `System.getProperties()` 集合），**如果环境变量是以 `"skywalking."` 开头的，则认为是 SkyWalking 的配置**，同样填充到 `Config` 类中，覆盖 `agent.config` 中的默认值；
- **`overrideConfigByAgentOptions()`**：解析 Java Agent 的参数，填充 `Config` 类的规则与前面两步相同。

> [!note] 考点
> 到此为止，SkyWalking Agent 启动所需的**全部配置都已经填充到 `Config` 中**，后续使用配置信息时**直接访问 `Config` 中的相应静态字段**即可。这就是为什么后面源码里到处是 `Config.Agent.XXX`、`Config.Collector.XXX` 这种静态字段访问，而不是每次传配置对象。

#### 9.4 插件加载原理（p81）

完成 `Config` 类初始化之后，SkyWalking Agent 开始**扫描指定目录下的插件 jar 包并进行加载**。

##### 9.4.1 AgentClassLoader：为什么自定义类加载器（p81）

加载插件时使用自定义 ClassLoader —— **`AgentClassLoader`**。目的：**不在应用的 Classpath 中引入 SkyWalking 的插件 jar 包**，这样就可以让**应用无依赖、无感知**地插件（被增强）。

##### 9.4.2 并行加载优化（p82）

`AgentClassLoader` 的静态代码块中会调用 **`tryRegisterAsParallelCapable()`** 方法，其中通过**反射**方式尝试开启 JDK 的并行加载功能：

```java
private static void tryRegisterAsParallelCapable() {
    Method[] methods = ClassLoader.class.getDeclaredMethods();
    for (int i = 0; i < methods.length; i++) {
        Method method = methods[i];
        String methodName = method.getName();
        // 查找 ClassLoader中的registerAsParallelCapable()静态⽅法
        if ("registerAsParallelCapable".equalsIgnoreCase(methodName))
        {
            method.setAccessible(true);
            method.invoke(null); // 调⽤registerAsParallelCapable()⽅法
            return;
        }
    }
}
```

**类加载锁的演进**（必背）：

- 用 ClassLoader 加载一个类时，JVM 会**加锁同步**（这也是**能利用类加载机制实现单例**的原因）；
- **Java 6** 中 `ClassLoader.loadClass()` 方法用 `synchronized` 加锁同步，**需要全局竞争一把锁**，效率略低；
- **Java 7 之后提供两种加锁模式**：

| 模式 | 锁对象 |
| --- | --- |
| **串行模式** | 锁的对象还是 **ClassLoader 本身**，和 Java 6 行为一样 |
| **并行加载模式**（调用 `registerAsParallelCapable()` 开启） | **按照 classname 去获取锁**，一个 className 对应一把锁 |

```java
protected Class<?> loadClass(String name, boolean resolve)
    throws ClassNotFoundException{
    // getClassLoadingLock() ⽅法会返回加锁的对象
    synchronized (getClassLoadingLock(name)) {
       ... ... // 加载指定类，具体加载细节不展开介绍
    }
}
protected Object getClassLoadingLock(String className) {
    Object lock = this;
    if (parallelLockMap != null) {
       // 检测是否开启了并⾏加载功能
       Object newLock = new Object();
       // 若开启了并⾏加载，则⼀个className对应⼀把锁；否则还是只
       // 对当前ClassLoader进⾏加锁
       lock = parallelLockMap.putIfAbsent(className, newLock);
       if (lock == null) {
           lock = newLock;
       }
    }
    return lock;
}
```

> [!note] 考点
> 用反射调用而不是直接调用，是为了**兼容低版本 JDK**（Java 6 没有这个方法）。并行加载把「一把全局锁」细化成「按类名分锁」，在 Agent 大量加载插件类时直接降低锁竞争。

##### 9.4.3 AgentClassLoader 核心实现（p83）

构造方法中初始化 `classpath` 字段，指向 AgentClassLoader 要扫描的目录——**`skywalking-agent.jar` 包同级别的 `plugins` 目录和 `activations` 目录**：

```java
private List<File> classpath;
public AgentClassLoader(ClassLoader parent) {
    super(parent); // 双亲委派机制
    // 获取 skywalking-agent.jar所在的⽬录
    File agentDictionary = AgentPackagePath.getPath();
    classpath = new LinkedList<File>();
    // 初始化 classpath集合，指向了skywalking-agent.jar包同⽬录的两个⽬录
    classpath.add(new File(agentDictionary, "plugins"));
    classpath.add(new File(agentDictionary, "activations"));
}
```

`findClass()` 实现：

```java
// 在下⾯的getAllJars()⽅法中会扫描全部jar文件，并缓存到
// allJars字段(List<Jar>类型)中，后续再次扫描时会重⽤该缓
private List<Jar> allJars;
protected Class<?> findClass(String name) {
    List<Jar> allJars = getAllJars();  // 扫描过程比较简单，不再展开介绍
    String path = name.replace('.', '/').concat(".class");
    for (Jar jar : allJars) { // 扫描所有jar包，查找类文件
       JarEntry entry = jar.jarFile.getJarEntry(path);
       if (entry != null) {
           URL classFileUrl = new URL("jar:file:" +
               jar.sourceFile.getAbsolutePath() + "!/" + path);
           byte[] data = ...;// 省略读取".class"文件的逻辑
           // 加载类文件内容，创建相应的Class对象
           return defineClass(name, data, 0, data.length);
       }
    }
    // 类查找失败，直接抛出异常
    throw new ClassNotFoundException("Can't find " + name);
}
```

`findResource()` 会遍历 `allJars` 集合缓存的全部 jar 包，从中查找指定的资源文件并返回，遍历逻辑与 `findClass()` 类似。

> [!warning] 易错点
> `AgentClassLoader` 中有一个 `DEFAULT_LOADER` 静态字段记录了默认的 AgentClassLoader，但 **`AgentClassLoader` 并不是单例**，后面会看到其他创建 `AgentClassLoader` 的地方。
> 另外它**仍然遵守双亲委派**（`super(parent)`）——插件类由它自己加载，但 JDK 类仍委派给父加载器。

##### 9.4.4 解析插件定义：skywalking-plugin.def（p83）

**每个 Agent 插件中都会定义一个 `skywalking-plugin.def` 文件**。以 `tomcat-7.x-8.x-plugin` 插件为例，其内容如下，**每一行都是一个插件类的定义**：

```
tomcat-7.x/8.x=org.apache.skywalking.apm.plugin.tomcat78x.define.TomcatInstrumentation
tomcat-7.x/8.x=org.apache.skywalking.apm.plugin.tomcat78x.define.ApplicationDispatcherInstrumentation
```

- **`PluginResourcesResolver`** 是 Agent 插件的资源解析器，会通过 AgentClassLoader 中的 **`findResource()`** 方法**读取所有 Agent 插件中的 `skywalking-plugin.def` 文件**；
- 拿到全部插件的 def 文件之后，**`PluginCfg` 会逐行进行解析，转换成 `PluginDefine` 对象**。

`PluginDefine` 有两个字段：

```java
// 插件名称，以 tomcat-7.x-8.x-plugin 插件第⼀⾏为例，就是tomcat-7.x/8.x
private String name;
// 插件类，对应上例中的 org.apache.skywalking.apm.plugin.tomcat78x.define
// .TomcatInstrumentation
private String defineClass;
```

> [!note] 考点
> `PluginCfg` 是通过**枚举实现的、单例的工具类**，逻辑非常简单。随后遍历全部 `PluginDefine` 对象，通过**反射**把 `defineClass` 字段记录的插件类实例化：

```java
for (PluginDefine pluginDefine : pluginClassList) {
    // 注意，这⾥使⽤类加载器是默认的AgentClassLoader实例
    AbstractClassEnhancePluginDefine plugin =
        (AbstractClassEnhancePluginDefine)
            Class.forName(pluginDefine.getDefineClass(), true,
            AgentClassLoader.getDefault()).newInstance();
    plugins.add(plugin); // 记录AbstractClassEnhancePluginDefine 对象
}
```

##### 9.4.5 AbstractClassEnhancePluginDefine 的四个核心方法（p85）

`AbstractClassEnhancePluginDefine` 抽象类是**所有 Agent 插件类的顶级父类**，其中定义了四个核心方法，**决定了一个插件类应该增强哪些目标类、应该如何增强、具体插入哪些逻辑**：

| 方法 | 作用 |
| --- | --- |
| **`enhanceClass()`** | 返回 `ClassMatch`，用于**匹配当前插件要增强的目标类** |
| **`define()`** | 插件类增强逻辑的**入口**，底层会调用下面的 `enhance()` 方法和 `witnessClass()` 方法 |
| **`enhance()`** | **真正执行增强逻辑**的地方 |
| **`witnessClass()`** | 一个开源组件可能有多个版本，插件会通过该方法**识别组件的不同版本，防止对不兼容的版本进行增强** |

##### 9.4.6 ClassMatch（p85）

`enhanceClass()` 决定一个插件类要增强的目标类，返回值为 **`ClassMatch`** 类型对象。`ClassMatch` 类似于**一个过滤器**，可以通过多种方式匹配到目标类：

| 实现 | 匹配方式 |
| --- | --- |
| **NameMatch** | 根据其 `className` 字段（String 类型）**匹配目标类的名称** |
| **IndirectMatch** | 子接口，其中定义了两个方法（见下） |
| **MultiClassNameMatch** | 指定一个 `matchClassNames` 集合，该集合内的类即为目标类 |
| **ClassAnnotationMatch** | 根据标注在**类**上的注解匹配目标类 |
| **MethodAnnotationMatch** | 根据标注在**方法**上的注解匹配目标类 |
| **HierarchyMatch** | 根据**父类或是接口**匹配目标类 |

```java
// Junction是Byte Buddy中的类，可以通过and、or等操作串联多个ElementMatcher
// 进⾏匹配
ElementMatcher.Junction buildJunction();
// ⽤于检测传入的类型是否匹配该Match
boolean isMatch(TypeDescription typeDescription);
```

**以 `ClassAnnotationMatch` 为例**：其 `annotations` 字段（String[] 类型）指定了需要检查的注解。`buildJunction()` 为每一个注解创建相应的 `Junction` 并**以 and 形式连接**返回：

```java
public ElementMatcher.Junction buildJunction() {
    ElementMatcher.Junction junction = null;
    for (String annotation : annotations) { // 遍历全部注解
        if (junction == null) {
            // 该Junction⽤于检测类是否标注了指定注解
            junction = buildEachAnnotation(annotation);
        } else {// 使⽤ and ⽅式将所有Junction对象连接起来
            junction = junction.and(buildEachAnnotation(annotation));
        }
    }
    junction = junction.and(not(isInterface())); // 排除接⼝
    return junction;
}
```

```java
public boolean isMatch(TypeDescription typeDescription) {
    List<String> annotationList =
        new ArrayList<String>(Arrays.asList(annotations));
    // 获取该类上的注解
    AnnotationList declaredAnnotations =
          typeDescription.getDeclaredAnnotations();
    // 匹配⼀个删除⼀个
    for (AnnotationDescription annotation : declaredAnnotations) {
        annotationList.remove(annotation
              .getAnnotationType().getActualName());
    }
    if (annotationList.isEmpty()) { // 删空了，就匹配成功了
        return true;
    }
    return false;
}
```

> [!note] 考点
> 两个细节：① `buildJunction()` 最后 **`and(not(isInterface()))` 排除接口**；② `isMatch()` 用的是「**匹配一个删一个，删空即匹配成功**」的判定法——即**必须同时包含全部指定注解**才算匹配。其他 `ClassMatch` 实现原理类似。

##### 9.4.7 PluginFinder（p86）

`PluginFinder` 是 `AbstractClassEnhancePluginDefine` 的**查找器**，可以根据给定的类查找用于增强的 `AbstractClassEnhancePluginDefine` 集合。

构造方法中遍历已实例化的 `AbstractClassEnhancePluginDefine`，**根据 `enhanceClass()` 方法返回的 ClassMatcher 类型进行分类**，得到两个集合：

```java
// 如果返回值为NameMatch类型，则相应 AbstractClassEnhancePluginDefine
// 对象会记录到该集合
private Map<String, LinkedList<AbstractClassEnhancePluginDefine>> nameMatchDefine;
// 如果是其他类型返回值，则相应 AbstractClassEnhancePluginDefine
// 对象会记录到该集合
private List<AbstractClassEnhancePluginDefine> signatureMatchDefine;
```

`find()` 方法是对外暴露的查询方法，**先后遍历 `nameMatchDefine` 集合和 `signatureMatchDefine` 集合**，通过 `ClassMatch.isMatch()` 方法确定所有的匹配插件。

> [!note] 为什么分两类
> `NameMatch` 能直接按类名做 **O(1) 的 Map 查找**；其他 Match（注解、继承关系等）只能逐个 `isMatch()` 判断，属于**签名匹配**。这是典型的性能分层设计。

#### 9.5 AgentBuilder（p87）

前面已完成：加载配置信息 → 初始化 `Config` → 查找 `skywalking-plugin.def` → 初始化 `AbstractClassEnhancePluginDefine` 对象。现在介绍 **Byte Buddy 如何使用加载到的插件类增强目标方法**。

**① 创建 ByteBuddy 对象**：

```java
// 步骤5、通过Byte Buddy API创建Agent
final ByteBuddy byteBuddy = new ByteBuddy()
   .with(TypeValidation.of(Config.Agent.IS_OPEN_DEBUGGING_CLASS));
```

`Config.Agent.IS_OPEN_DEBUGGING_CLASS` 在 `agent.config` 中对应的配置项是 **`agent.is_open_debugging_class`**；**配置为 `true` 则会将动态生成的类输出到 `debugging` 目录中**。

**② 创建 AgentBuilder 对象**（Byte Buddy 库专门用来支持 Java Agent 的 API）：

```java
new AgentBuilder.Default(byteBuddy) // 设置使⽤的ByteBuddy对象
.ignore(nameStartsWith("net.bytebuddy.")// 不会拦截下列包中的类
       .or(nameStartsWith("org.slf4j."))
       .or(nameStartsWith("org.apache.logging."))
       .or(nameStartsWith("org.groovy."))
       .or(nameContains("javassist"))
       .or(nameContains(".asm."))
       .or(nameStartsWith("sun.reflect"))
       .or(allSkyWalkingAgentExcludeToolkit()) // 处理 Skywalking 的类
       // synthetic类和⽅法是由编译器⽣成的，这种类也需要忽略
       .or(ElementMatchers.<TypeDescription>isSynthetic()))
.type(pluginFinder.buildMatch())// 拦截
.transform(new Transformer(pluginFinder)) // 设置Transform
.with(new Listener()) // 设置Listener
.installOn(instrumentation)
```

| AgentBuilder 方法 | 作用 |
| --- | --- |
| **`ignore()`** | **忽略指定包中的类**，对这些类不会进行拦截增强 |
| **`type()`** | 在类加载时根据传入的 `ElementMatcher` 进行**拦截**，拦截到的目标类将会被 `transform()` 中指定的 `Transformer` 增强 |
| **`transform()`** | 指定的 `Transformer` 对前面拦截到的类**进行增强** |
| **`with()`** | 添加一个 **`Listener`** 用来监听 AgentBuilder 触发的事件 |

**忽略清单（必背）**：`net.bytebuddy.`、`org.slf4j.`、`org.apache.logging.`、`org.groovy.`、含 `javassist`、含 `.asm.`、`sun.reflect`、SkyWalking 自身的类（`allSkyWalkingAgentExcludeToolkit()`）、以及**编译器生成的 synthetic 类和方法**。

**③ `PluginFinder.buildMatch()`**：返回的 `ElementMatcher` 对象会把**全部插件的匹配规则**（即插件 `enhanceClass()` 返回的 `ClassMatch`）**用 OR 的方式连接起来**，这样所有插件能匹配到的所有类都会交给 `Transformer` 处理。

**④ `SkywalkingAgent.Listener`**：继承了 `AgentBuilder.Listener` 接口。当监听到 **Transformation 事件**时，会根据 `IS_OPEN_DEBUGGING_CLASS` 配置决定是否**将增强之后的类持久化成 class 文件保存到指定的 log 目录中**。

> [!warning] 生产环境注意
> 该持久化操作**是需要加锁的，会影响系统的性能，一般只在测试环境中开启，在生产环境中不会开启**。

**⑤ `Skywalking.Transformer`**：实现了 `AgentBuilder.Transformer` 接口，其 `transform()` 方法是**插件增强目标类的入口**。它会通过 `PluginFinder` 查找目标类匹配的插件，然后交由 `AbstractClassEnhancePluginDefine` 完成增强：

```java
public DynamicType.Builder<?> transform(DynamicType.Builder<?>builder,
    TypeDescription typeDescription, // 被拦截的⽬标类
    ClassLoader classLoader,  // 加载⽬标类的ClassLoader
    JavaModule module) {
    // 从PluginFinder中查找匹配该⽬标类的插件，PluginFinder的查找逻辑不再重复
    List<AbstractClassEnhancePluginDefine> pluginDefines =
           pluginFinder.find(typeDescription);
    if (pluginDefines.size() >0){
        DynamicType.Builder<?>newBuilder = builder;
        EnhanceContext context = new EnhanceContext();
        for (AbstractClassEnhancePluginDefinedefine : pluginDefines) {
            // AbstractClassEnhancePluginDefine.define()⽅法是插件入⼝，
            // 在其中完成了对⽬标类的增强
            DynamicType.Builder<?>possibleNewBuilder =
                 define.define(typeDescription,
                      newBuilder, classLoader,context);
            if (possibleNewBuilder != null) {
                // 注意这⾥，如果匹配了多个插件，会被增强多次
                newBuilder = possibleNewBuilder;
            }
        }
        return newBuilder;
    }
    return builder;
}
```

> [!warning] 易错点
> **如果一个类被多个插件匹配，会被增强多次**；打开 `IS_OPEN_DEBUGGING_CLASS` 配置项时，会看到**对应的多个 class 文件**。这解释了为什么增强后类名后缀里会带上多次增强的痕迹。

#### 9.6 加载 BootService（p89）

SkyWalking Agent 启动的最后一步是**使用 JDK SPI 技术加载 `BootService` 接口的所有实现类**（第 06 讲的 SPI 在这里落地）。

```java
public interface BootService {
    void prepare() throws Throwable;
    void boot() throws Throwable;
    void onComplete() throws Throwable;
    void shutdown() throws Throwable;
}
```

**`ServiceManager`** 是 BootService 实例的管理器，负责管理其**生命周期**。它是个**单例**，底层维护了一个 **`bootedServices` 集合（`Map<Class, BootService>` 类型）**，记录每个 BootService 实现对应的实例。

`boot()` 是核心方法，首先通过 `load()` 方法实例化全部 BootService 接口实现：

```java
void load(List<BootService> allServices) {
    // 很明显使⽤了 JDK SPI 技术加载并实例化 META-INF/services下的全部
    // BootService接⼝实现
    Iterator<BootService> iterator = ServiceLoader.load(
        BootService.class,AgentClassLoader.getDefault()).iterator();
    while (iterator.hasNext()) {
        // 记录到⽅法参数传入的 allServices集合中
        allServices.add(iterator.next());
    }
}
```

> [!note] 考点
> 注意这里的 `ServiceLoader.load()` **传入了第二个参数 `AgentClassLoader.getDefault()`**——用的是**自定义的 AgentClassLoader** 而不是默认 ClassLoader，这样才扫得到 `plugins`/`activations` 目录下的 SPI 配置。

在 `apm-agent-core` 模块的 `resource/META-INF.services/org.apache.skywalking.apm.agent.core.boot.BootService` 文件中，记录了要加载的实现类：

```
org.apache.skywalking.apm.agent.core.remote.TraceSegmentServiceClient
org.apache.skywalking.apm.agent.core.context.ContextManager
org.apache.skywalking.apm.agent.core.sampling.SamplingService
org.apache.skywalking.apm.agent.core.remote.GRPCChannelManager
org.apache.skywalking.apm.agent.core.jvm.JVMService
org.apache.skywalking.apm.agent.core.remote.ServiceAndEndpointRegisterClient
org.apache.skywalking.apm.agent.core.context.ContextManagerExtendService
```

**两个注解与覆盖逻辑**：

| 注解 | 作用 |
| --- | --- |
| **`@DefaultImplementor`** | 用于标识 BootService 接口的**默认实现** |
| **`@OverrideImplementor`** | 用于**覆盖默认 BootService 实现**，通过其 **`value` 字段指定要覆盖的默认实现** |

> [!info] 建议复习原书图表：第 90 页 - BootService 覆盖逻辑图
> 核心结论：先按 `@DefaultImplementor` 确定默认实现，再用 `@OverrideImplementor(value=...)` 精准替换掉指定的那一个——**这是「默认实现可插拔替换」的经典做法**，也是微内核架构「内核定义规范、插件可替换」的体现。

确定完要使用的 BootService 实现之后，`ServiceManager` 统一初始化 `bootServices` 集合中的实现：

```java
public void boot() {
    bootedServices = loadAllServices();
    prepare(); // 调⽤全部BootService对象的prepare()⽅法
    startup(); // 调⽤全部BootService对象的boot()⽅法
    onComplete(); // 调⽤全部BootService对象的onComplete()⽅法
}
```

> [!warning] 原文表述差异标注
> 上面注释写的是「调用 `boot()` 方法」，而 `BootService` 接口里定义的方法名就是 `boot()`；`ServiceManager` 内部包装了一个 `startup()` 步骤去逐个调用它。**不要把 `ServiceManager.boot()` 和 `BootService.boot()` 混为一谈**——前者是总控（prepare → startup → onComplete），后者是每个服务自己的启动动作。

**收尾：JVM 退出钩子**

```java
Runtime.getRuntime().addShutdownHook(new Thread(new Runnable() {
    @Override public void run() {
        ServiceManager.INSTANCE.shutdown();
    }
}, "skywalking service shutdown thread"));
```

#### 9.7 本讲总结（p91）

本讲重点介绍了 **SkyWalking Agent 启动核心流程**的实现，深入分析了：
- 配置信息的初始化（三步覆盖）；
- 插件加载原理（`AgentClassLoader` + `skywalking-plugin.def` + `PluginCfg`）；
- `AgentBuilder` 如何与插件类配合增强目标类；
- `BootService` 的加载流程（JDK SPI + `@DefaultImplementor` / `@OverrideImplementor`）。

后续课时将详细介绍 **`AbstractClassEnhancePluginDefine`** 以及 **`BootService` 接口的实现**。

> [!question] 自测（第 09 讲）
> 1. 微内核架构又叫什么？内核负责什么、插件负责什么？举两个 IDE 例子。
> 2. 内核系统管理插件要做哪三件事？
> 3. 微内核架构的三个好处分别是什么？符合什么设计原则？
> 4. SkyWalking 中哪个模块是内核、哪个模块是插件？
> 5. Agent 启动七步分别是什么？入口方法是什么？
> 6. 配置初始化的三步覆盖顺序？`loadConfig()` 的查找顺序？
> 7. 环境变量覆盖的识别前缀是什么？`${A:B}` 这种占位符由哪个工具类解析、解析成什么？
> 8. 为什么自定义 AgentClassLoader？它扫描哪两个目录？
> 9. `tryRegisterAsParallelCapable()` 做了什么、为什么用反射？Java 6 与 Java 7+ 类加载锁的区别？
> 10. `AgentClassLoader` 是单例吗？它是否遵守双亲委派？
> 11. `skywalking-plugin.def` 的格式？`PluginDefine` 两个字段？解析 def 文件的类叫什么？
> 12. `AbstractClassEnhancePluginDefine` 的四个核心方法及其作用？
> 13. `ClassMatch` 有哪几种实现？`ClassAnnotationMatch.buildJunction()` 最后排除了什么？
> 14. `PluginFinder` 按什么分成哪两个集合？为什么这么分？
> 15. `AgentBuilder` 的 `ignore/type/transform/with` 各做什么？忽略清单包含哪些包？
> 16. `agent.is_open_debugging_class` 开启后会怎样？生产环境为什么不开？
> 17. 一个类被多个插件匹配会怎样？
> 18. `BootService` 接口定义了哪四个方法？`ServiceManager.boot()` 内部三步是什么？
> 19. SPI 加载 BootService 时传入的 ClassLoader 是哪个？为什么？
> 20. `@DefaultImplementor` 与 `@OverrideImplementor` 的作用？
> 21. JVM 退出钩子的线程名是什么？

---

### 第 10 讲 深入剖析 Agent 插件原理，无侵入性埋点（p92）

> [!tip] 本讲定位
> 上一讲讲了插件 def 文件的查找解析、`AbstractClassEnhancePluginDefine` 的核心定义、以及插件与 `AgentBuilder` 配合埋点的主流程。本讲**深入介绍 `AbstractClassEnhancePluginDefine` 抽象类及其子类的运行原理**——这是 Agent 最核心的功能。

#### 10.1 AbstractClassEnhancePluginDefine 核心实现（p92）

##### 10.1.1 目标类匹配与 define() 三步（p92）

`AbstractClassEnhancePluginDefine` 是**所有插件的父类**，`SkywalkingAgent.Transformer` 通过其 **`enhanceClass()` 返回的 `ClassMatch` 对象匹配要增强的目标类**。不同插件实现返回的 ClassMatch 不同，例如：

| 插件 | 拦截的目标类 |
| --- | --- |
| **Dubbo 插件** | `com.alibaba.dubbo.monitor.support.MonitorFilter` |
| **Tomcat 插件** | `org.apache.catalina.core.StandardHostValve` |

完成目标类和插件类的匹配之后进入 **`define()` 方法**，三步：

1. 通过 **`witnessClass()`** 确定当前插件与当前拦截到的目标类的**版本是否匹配**。若不匹配，`define()` **直接结束**，当前插件类不会增强该类；若匹配则继续；
2. 进入 **`enhance()`** 方法执行增强逻辑；
3. **设置插件增强标识**。

##### 10.1.2 witnessClass()：版本见证机制（p92）

**问题背景**：很多开源组件和工具库功能不断增加、架构随之重构，**不同版本的兼容性得不到保证**。例如 MySQL 常用 5.6 / 5.7 / 8.0，连接用的 `mysql-connector-java.jar` 也分 5.x / 6.x / 8.x，对应 JDBC 协议版本各不相同。

**具体冲突**：SkyWalking 的 MySQL 插件本质是增强 `mysql-connector-java.jar` 中的关键方法（如 `ConnectionImpl.getInstance()`），但在 **5.x 和 8.x 中 `ConnectionImpl` 的包名不同**。

> [!note] 为什么要「一个版本一个插件」
> 有的开源组件不同版本中**同名类的功能和结构已经发生了翻天覆地的变化**。要用**一个插件完成对所有版本的增强非常难实现**，即使勉强实现，**该插件也会变得非常臃肿，扩展性也会成问题**。
> **SkyWalking 的解法**：为**每个版本**提供**不同版本的插件**，这些插件的 `witnessClass()` 方法返回值不同——返回的是**对应版本 jar 所特有的一个类**。

> [!warning] 原文缺失标注
> 原书在 p92–93 说「具体返回的是对应版本 mysql-connector-java.jar 所特有的一个类，如下表所示」，但**该表格本体在抽取文本中缺失**（p92→p93 分页处）。此处不臆造各版本对应的 witness 类名。

判定逻辑：

```java
String[] witnessClasses = witnessClasses();
if (witnessClasses != null) {
    for (String witnessClass : witnessClasses) {
        // 判断指定类加载器中是否存在witnessClasses()指定的类
        if (!WitnessClassFinder.INSTANCE.exist(witnessClass,
               classLoader)) {
                return null; // 若不存在则表⽰版本不匹配，直接返回
        }
    }
}
```

> [!note] 考点
> **若当前类加载器无法扫描到插件 `witnessClass()` 指定的类，表示当前插件版本不合适，即使拦截到了目标类，也不能进行增强。**「拦截到」与「能增强」是两件事，中间隔着一个 witness 判定。

#### 10.2 增强 static 静态方法（p93）

##### 10.2.1 ClassEnhancePluginDefine.enhance()（p93）

`ClassEnhancePluginDefine` 继承了 `AbstractClassEnhancePluginDefine`，其 `enhance()` 分别完成对 static 静态方法和实例方法的增强：

```java
protected DynamicType.Builder<?> enhance(...) throws PluginException {
    // 增强static⽅法
    newClassBuilder = this.enhanceClass(typeDescription,
            newClassBuilder, classLoader);
    // 增强构造⽅法和实例⽅法
    newClassBuilder = this.enhanceInstance(typeDescription,
            newClassBuilder, classLoader, context);
    return newClassBuilder;
}
```

##### 10.2.2 StaticMethodsInterceptPoint 接口（p94）

描述「当前插件要拦截目标类的哪些 static 方法，以及委托给哪个类去增强」：

```java
public interface StaticMethodsInterceptPoint {
    // ⽤于匹配⽬标静态⽅法
    ElementMatcher<MethodDescription> getMethodsMatcher();
    // 拦截到的静态⽅法交给哪个Interceptor来增强
    String getMethodsInterceptor();
    // 增强过程中是否需要修改参数
    boolean isOverrideArgs();
}
```

##### 10.2.3 mysql-8.x-plugin 示例（p94）

`ConnectionImplCreateInstrumentation` 的 `enhanceClass()`：

```java
protected ClassMatch enhanceClass() { // 拦截⽬标类为ConnectionImpl
    return byName("com.mysql.cj.jdbc.ConnectionImpl");
}
```

`getStaticMethodsInterceptPoints()` 返回的实现（`StaticMethodsInterceptPoint` 接口的实现**基本都是这种匿名内部类**）：

```java
new StaticMethodsInterceptPoint[] {
    new StaticMethodsInterceptPoint() {
        @Override
        public ElementMatcher<MethodDescription> getMethodsMatcher() {
            return named("getInstance"); // 增强 getInstance()⽅法
        }
        @Override public String getMethodsInterceptor() {
            // 委托给 ConnectionCreateInterceptor进⾏增强
            return "org.apache.skywalking.apm.plugin.jdbc
                       .mysql.v8.ConnectionCreateInterceptor";
        }
        @Override public boolean isOverrideArgs() {
            return false; // 增强过程中⽆需修改⽅法参数
        }
    }
}
```

> [!warning] 原文矛盾标注
> 原文此处总结写的是「拦截的是 `com.mysql.jdbc.ConnectionImpl.getInstance()` 这个静态方法」，而上面 `enhanceClass()` 返回的是 **`com.mysql.cj.jdbc.ConnectionImpl`**（8.x 的包名带 `cj`）。两个包名不一致，按原文照录，未做修正。

##### 10.2.4 enhanceClass() 的两条分支（p95）

```java
private DynamicType.Builder<?> enhanceClass(TypeDescription typeDescription,
    DynamicType.Builder<?> newClassBuilder, ClassLoader classLoader) throws PluginException {
    // 获取当前插件的静态⽅法拦截点，如果该插件不增强静态⽅法，则该数组为空
    StaticMethodsInterceptPoint[] staticMethodsInterceptPoints =
          getStaticMethodsInterceptPoints();
    String enhanceOriginClassName = typeDescription.getTypeName();
    for (StaticMethodsInterceptPoint staticMethodsInterceptPoint :
              staticMethodsInterceptPoints) {
        // 进⾏具体增强的Interceptor名称
        String interceptor = staticMethodsInterceptPoint
              .getMethodsInterceptor();
        // 在增强过程中，是否要修改参数。
        if (staticMethodsInterceptPoint.isOverrideArgs()) {
            // 前⾯介绍了 Byte Buddy ⽤法，这⾥也是⼀样的，通过method()⽅法
            // 指定拦截⽅法的条件
            newClassBuilder = newClassBuilder.method(isStatic()
              .and(staticMethodsInterceptPoint.getMethodsMatcher()))
                .intercept(
                    MethodDelegation.withDefaultConfiguration()
                        .withBinders( // 要⽤Morph注解，需要先绑定
Morph.Binder.install(OverrideCallable.class)
                        // StaticMethodsInterWithOverrideArgs后⾯展开说
                        ).to(new StaticMethodsInterWithOverrideArgs(interceptor))
                );
        } else { // 下⾯是不需要修改参数的增强
            newClassBuilder = newClassBuilder.method(isStatic()
             .and(staticMethodsInterceptPoint.getMethodsMatcher()))
                .intercept(MethodDelegation.withDefaultConfiguration()
                .to(new StaticMethodsInter(interceptor))
            );
        }
    }
    return newClassBuilder;
}
```

> [!note] 与第 04 讲呼应
> 这里就是第 04 讲「`@Morph` + `Morph.Binder.install(OverrideCallable.class)`」的实战场景：**只有在 `isOverrideArgs() == true` 时才绑定 Morph**，代价是额外的绑定开销；不需要改参数时用 `StaticMethodsInter` 这一更轻的路径。

##### 10.2.5 StaticMethodsInterWithOverrideArgs.intercept()（p95）

```java
@RuntimeType
public Object intercept(@Origin Class<?> clazz,
        @AllArguments Object[] allArguments, @Origin Method method,
           @Morph OverrideCallable zuper) throws Throwable {
    // 加载插件指定的StaticMethodsAroundInterceptor
    StaticMethodsAroundInterceptor interceptor =
       InterceptorInstanceLoader
        .load(staticMethodsAroundInterceptorClassName,
              clazz.getClassLoader());
    MethodInterceptResult result = new MethodInterceptResult();
    // 调⽤ interceptor.before()做前置处理
    interceptor.beforeMethod(clazz, method, allArguments,
        method.getParameterTypes(), result);
    Object ret = null;
    try {
        // 根据before()的处理结果判定是否调⽤⽬标⽅法
        if (!result.isContinue()) {
            ret = result._ret();
        } else {
            // 注意：这⾥是需要传参的，这些参数我们是可以在before()⽅法中改动
            // 的，这就是OverrideArgs的意义
            ret = zuper.call(allArguments);
        }
    } catch (Throwable t) {
        // 如果出现异常，会先通知interceptor中的
        // handleMethodException()⽅法进⾏处理
        interceptor.handleMethodException(clazz, method, allArguments,
            method.getParameterTypes(), t);
        throw t;
    } finally { // 通过after()⽅法进⾏后置处理
        ret = interceptor.afterMethod(clazz, method, allArguments,
              method.getParameterTypes(), ret);
    }
    return ret;
}
```

**`StaticMethodsAroundInterceptor` 接口三个方法**：

| 方法 | 调用时机 |
| --- | --- |
| **`before()`** | 在目标方法**之前**调用 |
| **`after()`** | 在目标方法**之后**调用 |
| **`handleMethodException()`** | 目标方法**抛出异常**时调用 |

> [!note] 考点 + 设计模式 TIP
> - `before()` 可以通过 `MethodInterceptResult.isContinue()` **决定是否继续执行目标方法**（不继续就直接用 `result._ret()` 返回）——这是插件实现「短路/缓存命中直接返回」的关键。
> - **Agent 插件对静态方法的增强逻辑与 Spring AOP 中环绕通知的逻辑非常类似**（before → 目标方法 → after → 异常走 handleMethodException）。
> - **`ClassEnhancePluginDefine` 是个典型的模板方法模式使用场景**：`enhanceClass()` 只实现增强静态方法的基本流程，**真正的增强逻辑全部通过 `getStaticMethodsInterceptPoints()` 抽象方法推迟到子类实现**。

#### 10.3 增强实例对象（p97）

入口是 **`enhanceInstance()`** 方法，分三部分：**实现 `EnhancedInstance` 接口 / 增强构造方法 / 增强实例方法**。

##### 10.3.1 实现 EnhancedInstance 接口（p97）

`enhanceInstance()` 首先为目标类**添加一个字段**，同时让目标类**实现 `EnhancedInstance` 接口**：

```java
// EnhanceContext记录了整个增强过程中的上下文信息，⾥⾯就两个boolean值
if (!context.isObjectExtended()) {
    newClassBuilder = newClassBuilder
        // 定义⼀个字段private volatile的字段，该字段为Object类型
        .defineField("_$EnhancedClassField_ws", Object.class,
              ACC_PRIVATE | ACC_VOLATILE)
        // 实现EnhancedInstance接⼝的⽅式是读写新
        // 增的"_$EnhancedClassField_ws"字段
        .implement(EnhancedInstance.class)
        .intercept(FieldAccessor.ofField(CONTEXT_ATTR_NAME));
    context.extendObjectCompleted(); // 标记⼀下上线文信息
}
```

`EnhancedInstance` 接口定义了 **`getSkyWalkingDynamicField()` 和 `setSkyWalkingDynamicField()`** 两个方法，分别读写新增的 `_$EnhancedClassField_ws` 字段。

**增强后的类**（以 demo-webapp 的 `HelloWorldController` 为例，可在 `skywalking-agent/debugging/` 目录下看到）：

```java
// 实现了EnhancedInstance接⼝
public class HelloWorldController implements EnhancedInstance {
    private volatile Object _$EnhancedClassField_ws; // 新增字段
    // 对EnhancedInstance的实现
    public Object getSkyWalkingDynamicField() {
        return this._$EnhancedClassField_ws;
    }
    public void setSkyWalkingDynamicField(Object var1) {
        this._$EnhancedClassField_ws = var1;
    }
    ... ... // 省略其他业务逻辑相关的⽅法
}
```

> [!note] 核心设计（这是 SkyWalking Agent 最重要的技巧之一）
> 用 **Byte Buddy 的 `defineField` + `implement` + `FieldAccessor`**（第 04 讲 4.3.9 的组合）给**任意目标对象偷偷挂一个 `Object` 类型的动态字段**，再通过 `EnhancedInstance` 接口读写它。插件之间靠这个字段**传递上下文**（如 ConnectionInfo、StatementEnhanceInfos），而**不需要修改目标类的任何业务代码**——这就是「无侵入埋点」的落地方式。字段用 `volatile` 保证多线程可见性。

##### 10.3.2 增强构造方法（p98）

```java
ConstructorInterceptPoint[] constructorInterceptPoints =
   getConstructorsInterceptPoints();
for (ConstructorInterceptPoint constructorInterceptPoint :
       constructorInterceptPoints) {
    newClassBuilder = newClassBuilder.constructor(
      constructorInterceptPoint.getConstructorMatcher())
      // 这⾥对 SuperMethodCall的使⽤⽅式和介绍 Byte Buddy基础时说的⼀⽑⼀样
      .intercept(SuperMethodCall.INSTANCE
          .andThen(MethodDelegation.withDefaultConfiguration()
             .to(new ConstructorInter(constructorInterceptPoint
                .getConstructorInterceptor(), classLoader))
        )
    );
}
```

```java
@RuntimeType
public void intercept(@This Object obj,
        @AllArguments Object[] allArguments) {
    // 前⾯已经让该对象实现了EnhancedInstance接⼝，所以这⾥的类型转换是安全的
    EnhancedInstance targetObject = (EnhancedInstance)obj;
    interceptor.onConstruct(targetObject, allArguments);
}
```

```java
public interface InstanceConstructorInterceptor {
    void onConstruct(EnhancedInstance objInst, Object[] allArguments);
}
```

> [!note] 考点
> - `ConstructorInterceptPoint` 与 `StaticMethodsInterceptPoint` 类似；
> - **这里没有修改构造方法参数的 OverrideArgs 版本，因为此时的构造方法已经调用完成了**（先 `SuperMethodCall.INSTANCE` 再 `andThen(...)`，构造已完成，改参数没有意义）。

##### 10.3.3 mysql-8.x-plugin 串联示例（p99）

`mysql-connector-java-8.x.jar` 中：

```java
public static JdbcConnection getInstance(HostInfo hostInfo)
       throws SQLException {
    return new ConnectionImpl(hostInfo);  // 创建 ConnectionImpl实例
}
```

串联关系：

1. `mysql-8.x-plugin` 的 `skywalking-plugin.def` 中定义了 **`ConnectionInstrumentation`**，被 `AgentClassLoader` 加载，其 `enhanceClass()` 拦截 `com.mysql.cj.jdbc.ConnectionImpl`；
2. 虽然 `ConnectionInstrumentation` **不拦截构造方法**（`getConstructorsInterceptPoints()` 返回空数组），但**依然会修改 `ConnectionImpl`，为其添加 `_$EnhancedClassField_ws` 字段并实现 `EnhancedInstance` 接口**；
3. def 文件中还定义了 **`ConnectionImplCreateInstrumentation`**，拦截 `ConnectionImpl.getInstance()`，委托给 **`ConnectionCreateInterceptor`**；
4. `ConnectionCreateInterceptor` 的 `before()` 和 `handleMethodException()` 都是**空实现**，其 `after()` 记录新建 Connection 的信息：

```java
public Object afterMethod(Class clazz, Method method,
      Object[] allArguments, Class<?>[] parameterTypes, Object ret) {
    if (ret instanceof EnhancedInstance) { // ConnectionImpl已经被增强了
        // ConnectionInfo中记录了DB名称、DB类型以及地址等等信息，具体构造过程省
        // 略，它会被记录到前⾯新增的 _$EnhancedClassField_ws 那个字段中
        ConnectionInfo connectionInfo = ...
        ((EnhancedInstance) ret).setSkyWalkingDynamicField(
            connectionInfo);
    }
    return ret;
}
```

**`AbstractMysqlInstrumentation` 抽象类**（p100）：它实现了 `witnessClasses()` 方法以及 `ClassEnhancePluginDefine` 中的三个 `get*InterceptPoints()` 抽象方法（**这三个方法都返回 null**），其中 `witnessClasses()` 返回 **`"com.mysql.cj.interceptors.QueryInterceptor"`** 字符串。

> [!note] 设计意图
> 子类**只需根据需求实现相应的 `get*InterceptPoints()` 方法即可，无需再提供其他剩余 `get*InterceptPoints()` 方法的空实现**。其他版本的 MySQL 插件中也有同名抽象类，功能相同。这是**模板方法 + 空实现下沉**的典型用法。

##### 10.3.4 增强实例方法（p100）

```java
InstanceMethodsInterceptPoint[] instanceMethodsInterceptPoints =
    getInstanceMethodsInterceptPoints();
for (InstanceMethodsInterceptPoint instanceMethodsInterceptPoint :
           instanceMethodsInterceptPoints) {
    String interceptor = instanceMethodsInterceptPoint
         .getMethodsInterceptor();
    // ⽬标⽅法的匹配条件
    ElementMatcher.Junction<MethodDescription> junction =
       not(isStatic()).and(instanceMethodsInterceptPoint
         .getMethodsMatcher());
    if (instanceMethodsInterceptPoint instanceof
            DeclaredInstanceMethodsInterceptPoint) {
        // ⽬标⽅法必须定义在⽬标类中
        junction = junction.and(ElementMatchers.
             <MethodDescription>isDeclaredBy(typeDescription));
    }
    if (instanceMethodsInterceptPoint.isOverrideArgs()){ //修改⽅法参数
        newClassBuilder = newClassBuilder
           .method(junction) // 匹配⽬标⽅法
           .intercept(MethodDelegation.withDefaultConfiguration()
            // 使⽤@Morph注解之前，需要通过Morph.Binder绑定⼀下
            .withBinders(Morph.Binder.install(OverrideCallable.class))
            .to(new InstMethodsInterWithOverrideArgs(interceptor,
                classLoader)));
    } else {
        // ...省略不需要重载参数的部分...
    }
}
```

**关键差异**：实例方法匹配用 **`not(isStatic())`**（静态方法用 `isStatic()`）；若是 `DeclaredInstanceMethodsInterceptPoint`，则**追加 `isDeclaredBy(typeDescription)`——目标方法必须定义在目标类中**（排除继承来的方法）。

> [!warning] 原文缺失标注
> 原书 p101 有一张「增强实例方法用到的类 vs 增强静态方法用到的类」的**对照表**，该表格在抽取文本中缺失，仅保留文字描述：*增强实例方法过程中使用到的类，在增强静态方法中都有对应的类*。

**mysql 插件的实例方法增强**：`ConnectionInstrumentation.getInstanceMethodsInterceptPoints()` 返回 **5 个** `InstanceMethodsInterceptPoint` 对象，第一个负责拦截 `ConnectionImpl.prepareStatement()`，委托给 **`CreatePreparedStatementInterceptor`**（不修改方法参数）。其 `before()` 和 `handleMethodException()` 都是空实现，`after()` 如下：

```java
public Object afterMethod(EnhancedInstance objInst, Method method,
    Object[] allArguments, Class<?>[] argumentsTypes,
    Object ret) throws Throwable {
    if (ret instanceof EnhancedInstance) { // ConnectionImpl已被增强过
        // 更新_$EnhancedClassField_ws字段，StatementEnhanceInfos中不仅封
        // 装了原有的ConnectionInfo，还包含了具体执⾏的SQL语句和SQL参数等信息
        ((EnhancedInstance)ret).setSkyWalkingDynamicField(
          new StatementEnhanceInfos(
             (ConnectionInfo)objInst.getSkyWalkingDynamicField(),
                 (String)allArguments[0], "PreparedStatement"));
    }
    return ret;
}
```

> [!note] 数据如何在插件间流动
> `ConnectionImpl` 的字段存 `ConnectionInfo` → `prepareStatement()` 返回的 `PreparedStatement` 的字段存 `StatementEnhanceInfos`（**内部持有原 `ConnectionInfo` + SQL 语句 + SQL 参数**）。后面真正执行 SQL 的插件只要从 `Statement` 的字段里取出 `StatementEnhanceInfos`，就能拿到完整的 DB 信息 + SQL——**这就是跨插件传递上下文的方式，全程不侵入业务代码**。

#### 10.4 InterceptorInstanceLoader（p102）

前面加载 Interceptor 的 ClassLoader **并没有使用 `AgentClassLoader` 的默认实例或 Application ClassLoader**，而是通过 **`InterceptorInstanceLoader`** 完成加载。里面维护一个 **ClassLoader Cache** 和一个 **Instance Cache**：

```java
// 记录了 instanceKey与实例之间的映射关系，保证单例
static ConcurrentHashMap<String, Object> INSTANCE_CACHE =
    new ConcurrentHashMap<String, Object>();
// 记录了 targetClassLoader以及其⼦ AgentClassLoader的对应关系
static Map<ClassLoader, ClassLoader> EXTEND_PLUGIN_CLASSLOADERS =
     new HashMap<ClassLoader, ClassLoader>();
```

```java
public static <T> T load(String className,
         ClassLoader targetClassLoader){
    if (targetClassLoader == null) {
          targetClassLoader =
               InterceptorInstanceLoader.class.getClassLoader();
    }
    // 通过该 instanceKey保证该 Interceptor在⼀个 ClassLoader中只创建⼀次
    String instanceKey = className + "_OF_" +
        targetClassLoader.getClass().getName() + "@" +
           Integer.toHexString(targetClassLoader.hashCode());
    Object inst = INSTANCE_CACHE.get(instanceKey);
    if (inst == null) {
        // 查找targetClassLoader对应的⼦AgentClassLoader
        ClassLoader pluginLoader =
                EXTEND_PLUGIN_CLASSLOADERS.get(targetClassLoader);
        if (pluginLoader == null) {
            // 为 targetClassLoader创建⼦AgentClassLoader
            pluginLoader = new AgentClassLoader(targetClassLoader);
            EXTEND_PLUGIN_CLASSLOADERS.put(targetClassLoader,
              pluginLoader);
        }
        // 通过⼦AgentClassLoader加载Interceptor类
        inst = Class.forName(className, true,
               pluginLoader).newInstance();
        if (inst != null) { // 记录Interceptor对象
            INSTANCE_CACHE.put(instanceKey, inst);
        }
    }
    return (T) inst;
}
```

> [!info] 建议复习原书图表：第 103 页 - demo-webapp 类加载器结构图
> 核心结论：**每个目标 ClassLoader 都会派生出一个子 `AgentClassLoader`**（记录在 `EXTEND_PLUGIN_CLASSLOADERS`），Interceptor 由这个子加载器加载；配合 `INSTANCE_CACHE`（key = `类名_OF_ClassLoader类名@hashCode`）**保证一个 Interceptor 在一个 ClassLoader 中只创建一次**。这样既让 Interceptor 能看到宿主应用的类，又让插件类独立于应用 Classpath。

#### 10.5 本讲总结（p103）

本讲深入介绍了 **Agent 插件增强目标类的实现**（Agent 最核心功能）：增强**静态方法、构造方法、实例方法**的原理，插件如何让目标实例对象**实现 `EnhancedInstance` 接口**、如何为目标实例对象**添加新字段**；并以 **mysql-8.x-plugin** 为例把上述核心逻辑串联起来。

> [!question] 自测（第 10 讲）
> 1. `define()` 的三步？版本不匹配时发生什么？
> 2. 为什么要按版本拆分成多个插件？`witnessClass()` 判定失败意味着什么？
> 3. `StaticMethodsInterceptPoint` 三个方法各是什么？
> 4. `isOverrideArgs()` 为 true / false 时分别走哪条增强路径？与 Byte Buddy 的哪个知识点对应？
> 5. `StaticMethodsAroundInterceptor` 的三个回调？`before()` 如何短路目标方法？
> 6. `ClassEnhancePluginDefine` 体现了什么设计模式？
> 7. 新增字段名是什么、什么修饰符？`EnhancedInstance` 的两个方法？
> 8. 为什么构造方法增强没有 OverrideArgs 版本？
> 9. `ConnectionInstrumentation` 不拦截构造方法，为什么仍会修改 `ConnectionImpl`？
> 10. `AbstractMysqlInstrumentation` 的 `witnessClasses()` 返回什么？它的存在意义？
> 11. 实例方法匹配与静态方法匹配在 ElementMatcher 上的差异？`DeclaredInstanceMethodsInterceptPoint` 追加了什么条件？
> 12. `StatementEnhanceInfos` 里装了什么？数据怎么在插件间传递？
> 13. `InterceptorInstanceLoader` 的两个 Cache 分别记录什么？instanceKey 怎么拼？

---

### 第 11 讲 BootService 核心实现解析，Agent 的“地基”原来是这样的（p104）

> [!tip] 本讲定位
> 第 09 讲讲了 `ServiceManager` 加载并初始化 `BootService` 的逻辑，本讲**深入分析这些 BootService 实现类的具体逻辑**。它们构成了 Agent 的「地基」——网络连接、注册、心跳、字典同步、JVM 监控采集，全部在业务埋点之前就位。

#### 11.1 网络连接管理（p104）

SkyWalking Agent 会**定期**将收集到的 JVM 监控和 Trace 数据发送到后端 OAP 集群，**`GRPCChannelManager` 负责维护 Agent 与 OAP 集群通信时使用的网络连接**。

##### 11.1.1 gRPC 的两个基础组件（p104）

| 组件 | 说明 |
| --- | --- |
| **ManagedChannel** | gRPC 客户端核心类之一，逻辑上表示一个 Channel，**底层持有一个 TCP 连接并负责维护此连接的活性**。在 RPC 调用的任何时机，如果检测到底层连接处于关闭状态（terminated），将会**尝试重建连接**。通常**不需要在 RPC 调用结束后关闭 Channel**，该 Channel 可以被一直重用，直到整个客户端程序关闭。也可以在客户端内以**连接池**方式使用多个 ManagedChannel，每次 RPC 请求时用**轮询或随机**等算法选一个可用 Channel，提高并发能力 |
| **ManagedChannelBuilder** | 负责创建客户端 Channel，使用了 **provider 机制**，具体创建哪种 Channel 由 provider 决定 |

**常用的三种 ManagedChannelBuilder**：

| Builder | 底层实现 |
| --- | --- |
| **NettyChannelBuilder** | 基于 **Netty** 实现（**SkyWalking Agent 用的就是这个**） |
| **OkHttpChannelBuilder** | 基于 **OkHttp** 库实现 |
| **InProcessChannelBuilder** | 用于创建**进程内通信**使用的 Channel |

**GRPCChannel**：SkyWalking 在 ManagedChannel 基础上封装的自己的 Channel 实现，**可以添加一些装饰器**，目前只有一个**验证权限**的装饰器。

##### 11.1.2 GRPCChannelManager 核心字段（p104）

`GRPCChannelManager` 维护一个 `GRPCChannel` 连接以及注册在其上的 Listener，另外维护**一个后台线程定期检测该 GRPCChannel 的连接状态**，如果发现连接断开则进行重连。

```java
// 封装了上⾯介绍的gRPC Channel
private volatile GRPCChannel managedChannel = null;
// 定时检查 GRPCChannel的连接状态重连gRPC Server的定时任务
private volatile ScheduledFuture<?> connectCheckFuture;
// 是否重连。当 GRPCChannel断开时会标记 reconnect为 true，后台线程会根据该标
// 识决定是否进⾏重连
private volatile boolean reconnect = true;
// 加在 Channel上的监听器，主要是监听 Channel的状态变化
private List<GRPCChannelListener> listeners;
// 可选的 gRPC Server集合，即后端OAP集群中各个OAP实例的地址
private volatile List<String> grpcServers;
```

##### 11.1.3 boot() 与 run()（p105）

`GRPCChannelManager` 的 `prepare()` 和 `onComplete()` **都是空实现**。`boot()` 中首先解析 `agent.config` 指定的后端 OAP 实例地址初始化 `grpcServers`，然后**初始化定时任务：初次立即执行，之后每隔 30s 执行一次**，执行的就是 `GRPCChannelManager.run()`：

```java
public void run() {
    if (reconnect && grpcServers.size() > 0) {
        // 根据配置，连接指定OAP实例的IP和端⼝
        managedChannel = GRPCChannel.newBuilder(ipAndPort[0],
                Integer.parseInt(ipAndPort[1]))
            .addManagedChannelBuilder(new StandardChannelBuilder())
            .addManagedChannelBuilder(new TLSChannelBuilder())
            .addChannelDecorator(new AuthenticationDecorator())
            .build();
        // notify()⽅法会循环调⽤所有注册在当前连接上的GRPCChannelListener实
        // 例(记录在listeners集合中)的statusChanged()⽅法，通知它们连接创建
        // 成功的事件
        notify(GRPCChannelStatus.CONNECTED);
        // 设置 reconnect字段为false，暂时不会再重建连接了
        reconnect = false;
    }
}
```

> [!note] 考点
> - 定时重连周期 **30s**；
> - 连接创建方式是 **Builder 链**：`StandardChannelBuilder` / `TLSChannelBuilder` + `AuthenticationDecorator` 装饰器；
> - `notify(GRPCChannelStatus.CONNECTED)` 会回调所有 `GRPCChannelListener.statusChanged()`。

##### 11.1.4 连接失败上报（p106）

`GRPCChannelManager` 对外提供 **`reportError()`** 方法：在其他依赖该网络连接的 BootService 发送请求失败时，可以通过该方法把 **`reconnect` 置为 true**，由后台线程重新创建 `GRPCChannel`。

> [!note] 设计要点
> **连接状态由两端共同驱动**：后台线程周期性检查（30s）属于**被动兜底**，业务侧主动 `reportError()` 属于**主动触发**。这样网络故障恢复得更快。

#### 11.2 注册协议及实现（p106）

Agent 与后端 OAP 创建连接成功后的**第一件事是进行注册流程**。

##### 11.2.1 Register.proto 的两个 RPC（p107）

```protobuf
service Register {
    rpc doServiceRegister(Services)returns(ServiceRegisterMapping) {}
    rpc doServiceInstanceRegister (ServiceInstances) returns
        (ServiceInstanceRegisterMapping) {}
    # 还有三个⽅法，这⾥省略⼀下，后⾯会介绍
}
```

| 接口 | 作用 | 参数 | 返回 |
| --- | --- | --- | --- |
| **`doServiceRegister()`** | 将**服务（Service）的名称**注册到后端 OAP 集群 | `Services` 携带当前服务名称（还可附加一些 KV 信息） | `ServiceRegisterMapping` 实为多个 KV，**包含 OAP 生成的 ServiceId** |
| **`doServiceInstanceRegister()`** | 将**服务实例（ServiceInstance）的名称**注册到后端 OAP 集群 | `ServiceInstances` 携带服务实例名称、以及 **serviceId、时间戳**等信息 | `ServiceInstanceRegisterMapping` 本质也是一堆 KV，**包含 OAP 生成的 ServiceInstanceId** |

##### 11.2.2 ServiceAndEndpointRegisterClient.prepare()（p107）

```java
public void prepare() throws Throwable {
    // 查找 GRPCChannelManager实例(前⾯介的ServiceManager.bootedServices
    // 集合会按照类型维护BootService实例，查找也是查找该集合)，然后将
    // ServiceAndEndpointRegisterClient注册成Listener
    ServiceManager.INSTANCE.findService(GRPCChannelManager.class)
        .addChannelListener(this);
    // 确定INSTANCE_UUID，优先使⽤gent.config文件中配置的INSTANCE_UUID，
    // 若未配置则随机⽣成
    INSTANCE_UUID = StringUtil.isEmpty(Config.Agent.INSTANCE_UUID) ?
         UUID.randomUUID().toString().replaceAll("-", "") :
         Config.Agent.INSTANCE_UUID;
}
```

##### 11.2.3 statusChanged()：连接建立后创建 stub（p107）

```java
public void statusChanged(GRPCChannelStatus status) {
    if (GRPCChannelStatus.CONNECTED.equals(status)) {
        // ⽹络连接创建成功时，会依赖该连接创建两个stub客户端
        Channel channel = ServiceManager.INSTANCE.findService(
                GRPCChannelManager.class).getChannel();
        registerBlockingStub = RegisterGrpc.newBlockingStub(channel);
        serviceInstancePingStub = ServiceInstancePingGrpc
             .newBlockingStub(channel);
    } else { // ⽹络连接断开时，更新两个stub字段（它们都是volatile修饰）
        registerBlockingStub = null;
        serviceInstancePingStub = null;
    }
    this.status = status; // 更新status字段，记录⽹络状态
}
```

> [!note] 考点
> - `registerBlockingStub` 是 **gRPC 框架生成的客户端辅助类**，负责请求的序列化、数据发送以及响应的反序列化；
> - 两个 stub 字段都是 **`volatile`**，断开时置 null——**发送前必须判空**，这是 Agent 侧容错的关键。

##### 11.2.4 Service 注册（p108）

`ServiceAndEndpointRegisterClient` 同时实现了 `Runnable`，在 `boot()` 中启动定时任务，**默认每 3s 执行一次 `run()`**：

```java
while (GRPCChannelStatus.CONNECTED.equals(status) && shouldTry) {
    shouldTry = false;
    // 检测当前Agent是否已完成了Service注册
    if (RemoteDownstreamConfig.Agent.SERVICE_ID ==
            DictionaryUtil.nullValue()) {
        if (registerBlockingStub != null) { // 第⼆次检查⽹络状态
            // 通过doServiceRegister()接⼝进⾏Service注册
            ServiceRegisterMapping serviceRegisterMapping =
              registerBlockingStub.doServiceRegister(
                Services.newBuilder().addServices(Service.newBuilder()
                 .setServiceName(Config.Agent.SERVICE_NAME)).build());
            for (KeyIntValuePair registered :
               serviceRegisterMapping.getServicesList()) {// 遍历所有KV
                if (Config.Agent.SERVICE_NAME
                          .equals(registered.getKey())) {
                    RemoteDownstreamConfig.Agent.SERVICE_ID =
                           registered.getValue(); // 记录serviceId
                    // 设置shouldTry，紧跟着会执⾏服务实例注册
                    shouldTry = true;
                }
            }
        }
    } else { // 后续会执⾏服务实例注册以及⼼跳操作
        ... ...
    }
}
```

两点结论：
1. **如果在 `agent.config` 中直接配置了 serviceId，是无需进行服务注册的**（`SERVICE_ID != nullValue()` 就直接跳过）；
2. `ServiceAndEndpointRegisterClient` **根据监听到的 GRPCChannel 连接状态，决定是否发送服务注册请求、服务实例注册请求以及心跳请求**。

> [!note] 一个定时任务串三件事
> `shouldTry` 这个局部变量是「一次 tick 内连续推进多个阶段」的开关：注册 Service 成功后把 `shouldTry` 置 true，**同一轮内紧接着执行实例注册**。这是这段代码最容易看漏的地方。

##### 11.2.5 ServiceInstance 注册（p109）

```java
while (GRPCChannelStatus.CONNECTED.equals(status) && shouldTry) {
    if (RemoteDownstreamConfig.Agent.SERVICE_ID ==
            DictionaryUtil.nullValue()) {
        ... // 省略服务注册逻辑
    } else {
        if (RemoteDownstreamConfig.Agent.SERVICE_INSTANCE_ID ==
                   DictionaryUtil.nullValue()) {
            // 调⽤ doServiceInstanceRegister()接⼝，⽤serviceId和
            // INSTANCE_UUID换取SERVICE_INSTANCE_ID
            ServiceInstanceRegisterMapping instanceMapping =
                  registerBlockingStub.doServiceInstanceRegister(
                 ServiceInstances.newBuilder()
                .addInstances(ServiceInstance.newBuilder()
                .setServiceId(RemoteDownstreamConfig.Agent.SERVICE_ID)
                // 除了serviceId，还会传递uuid、时间戳以及系统信息之类的
                .setInstanceUUID(INSTANCE_UUID)
                .setTime(System.currentTimeMillis())
                .addAllProperties(OSUtil.buildOSInfo())).build());
            for (KeyIntValuePair serviceInstance :
                    instanceMapping.getServiceInstancesList()) {
                if (INSTANCE_UUID.equals(serviceInstance.getKey())) {
                    // 记录serviceIntanceId
                    RemoteDownstreamConfig.Agent.SERVICE_INSTANCE_ID =
                        serviceInstance.getValue();
                }
            }
        }else{
            ... // 省略⼼跳的相关逻辑
        }
    }
}
```

> [!note] 三级 ID 的获取顺序（必背）
> `SERVICE_NAME`（配置）→ **ServiceId**（OAP 分配）→ `INSTANCE_UUID`（配置或随机 UUID）→ **ServiceInstanceId**（OAP 分配）。后面所有 Trace / JVM 数据上报都必须带上这两个 ID，所以**注册不完就不能上报**。

#### 11.3 心跳协议及实现（p109）

完成服务注册以及服务实例注册之后，开始**定期发送心跳请求**，通知后端 OAP 当前 Agent 在线。心跳涉及的 gRPC 接口（定义在 `InstancePing.proto`）：

```protobuf
service ServiceInstancePing {
    rpc doPing (ServiceInstancePingPkg) returns (Commands) {}
}
```

```java
while (GRPCChannelStatus.CONNECTED.equals(status) && shouldTry) {
    if (Agent.SERVICE_ID == DictionaryUtil.nullValue()) {
        ... // 省略服务注册逻辑
    } else {
        if (Agent.SERVICE_INSTANCE_ID == DictionaryUtil.nullValue()) {
            ... // 省略服务实例注册逻辑
        }else{ // 并没有对⼼跳请求的响应做处理
            serviceInstancePingStub.doPing(ServiceInstancePingPkg
               .newBuilder().setServiceInstanceId(SERVICE_INSTANCE_ID)
               .setTime(System.currentTimeMillis())
               .setServiceInstanceUUID(INSTANCE_UUID).build());
        }
    }
}
```

心跳请求携带 **serviceInstanceId、时间戳、INSTANCE_UUID** 三个信息。

> [!warning] 易错点
> 原书明确指出：**这里并没有对心跳请求的响应做处理**。注意 `doPing` 的返回类型是 `Commands`（OAP 可以借响应下发命令），但 Agent 侧的这段实现**忽略了返回值**。

#### 11.4 Endpoint、NetworkAddress 同步（p110）

**问题**：Trace 数据中包含请求的 URL 地址、RPC 接口名称、HTTP 服务或 RPC 服务的地址、数据库的 IP 及端口等信息。这些信息在服务上线稳定后**不会经常变动**，而**在海量 Trace 中包含这些重复字符串，会非常浪费网络带宽以及存储资源**。

**解决方案**：**将字符串映射成数字编号并维护一张映射表**，传输、存储时使用映射后的数字编号，展示时根据映射表查询真正的字符串——**类似于编码、解码的思想**。SkyWalking 正是如此处理 Trace 中重复字符串的。

**两个 DictionaryManager**：

| 管理器 | 同步内容 |
| --- | --- |
| **`EndpointNameDictionary`** | 同步 **Endpoint 字符串**的映射关系 |
| **`NetworkAddressDictionary`** | 同步**网络地址**的映射关系 |

`EndpointNameDictionary` 维护两个集合：

- **`endpointDictionary`**：记录已知的 Endpoint 名称映射的数字编号；
- **`unRegisterEndpoints`**：记录未知的 Endpoint 名称。

**两类操作**：

**① 查询操作**（核心在 `find0()`）：先去 `endpointDictionary` 查指定 Endpoint 名称是否已有数字编号，存在则正常返回；不存在则记录到 `unRegisterEndpoints` 集合中。

> [!warning] 考点：容量上限
> 为了防止占用过多内存导致频繁 GC，**`endpointDictionary` 和 `unRegisterEndpoints` 集合大小是有上限的（默认两者之和为 10^7）**。

**② 同步操作**（核心在 `syncRemoteDictionary()`）：`ServiceAndEndpointRegisterClient` 收到心跳响应之后，把 `unRegisterEndpoints` 中未知的 Endpoint 名称发送到 OAP 集群，由 OAP 集群统一分配数字编码：

```java
public void syncRemoteDictionary(RegisterGrpc.RegisterBlockingStub
          serviceNameDiscoveryServiceBlockingStub) {
    // 创建请求，每个Endpoint中都封装了 Endpoint名称以及关联的serviceId
    Endpoints.Builder builder = Endpoints.newBuilder();
    for (OperationNameKey operationNameKey : unRegisterEndpoints) {
        Endpoint endpoint = Endpoint.newBuilder()
            .setServiceId(operationNameKey.getServiceId())
            .setEndpointName(operationNameKey.getEndpointName())
            .setFrom(operationNameKey.getSpanType())
            .build();
        builder.addEndpoints(endpoint);
    }
    // 发送同步请求
    EndpointMapping serviceNameMappingCollection =
       serviceNameDiscoveryServiceBlockingStub
           .doEndpointRegister(builder.build());
    for (EndpointMappingElement element :
         serviceNameMappingCollection.getElementsList()) {
        // 将返回的映射关系，记录到 endpointDictionary集合中，并从
        // unRegisterEndpoints集合中删除Endpoint信息
        OperationNameKey key = new OperationNameKey(
            element.getServiceId(), element.getEndpointName(),
            DetectPoint.server.equals(element.getFrom()),
            DetectPoint.client.equals(element.getFrom()));
        unRegisterEndpoints.remove(key);
        endpointDictionary.put(key, element.getEndpointId());
    }
}
```

> [!note] 考点
> - 同步用的是 **`doEndpointRegister()`** 这个 Register 服务里的方法（即 11.2.1 被省略的三个方法之一）；
> - 同步时机：**收到心跳响应之后**；
> - `NetworkAddressDictionary` 实现类似（原书留给读者自行分析）。

#### 11.5 收集 JVM 监控（p111）

Rocketbot 里看到的**服务实例 CPU、堆内存使用情况以及 GC 信息**都是 **`JVMService`** 收集的（它也实现了 `BootService`）。

**结构**：`JVMService` 启动一个独立的 **`collectMetric` 线程**请求 **MXBean** 收集 JVM 监控数据，保存到 **`queue` 队列（`LinkedBlockingQueue` 类型）**中缓存；之后启动另一个线程读取 queue，通过 gRPC 发送到后端 OAP 集群。

```java
public void prepare() throws Throwable {
    queue = new LinkedBlockingQueue(Config.Jvm.BUFFER_SIZE);
    sender = new Sender();
    ServiceManager.INSTANCE.findService(GRPCChannelManager.class)
         .addChannelListener(sender); // sender会监听底层的连接状态
}
```

> [!warning] 原文表述差异标注
> 原文正文写的是「在 `JVMService.boot()` 方法的实现中会初始化 queue 缓冲队列以及 Sender 对象」，但紧接着给出的代码方法签名是 **`prepare()`**。以代码为准：初始化发生在 **`prepare()`**。

**Sender.run()**（省略全部边界检查逻辑）：

```java
JVMMetricCollection.Builder builder =
           JVMMetricCollection.newBuilder();
LinkedList<JVMMetric> buffer = new LinkedList<JVMMetric>();
// 将 queue队列中缓存的全部监控数据填充到 buffer中
queue.drainTo(buffer);
// 创建 gRPC请求参数
builder.addAllMetrics(buffer);
builder.setServiceInstanceId(Agent.SERVICE_INSTANCE_ID); //
// 通过 gRPC调⽤将JVM监控数据发送到后端 OAP集群
stub.collect(builder.build());
```

```protobuf
service JVMMetricReportService {
    rpc collect (JVMMetricCollection) returns (Commands) {}
}
```

> [!note] 考点
> `Sender.run()` 里会**根据底层 GRPCChannel 连接状态、当前服务以及服务实例的注册情况决定该任务是否执行**——没注册成功就不发。`JVMMetricCollection` 封装了 `ServiceInstanceId` 以及 `JVMMetric` 集合，`JVMMetric` 封装一个时刻抓取到的 CPU、堆内存使用情况以及 GC 等信息。

**采集侧（collectMetric 线程）**：

```java
// 通过JMX获取CPU、Memory、GC的信息，然后组装成JVMMetric
JVMMetric.Builder jvmBuilder = JVMMetric.newBuilder();
jvmBuilder.setTime(currentTimeMillis);
// 通过 MXBean获取 CPU、内存以及GC相关的信息，并填充到 JVMMetric
jvmBuilder.setCpu(CPUProvider.INSTANCE.getCpuMetric());
jvmBuilder.addAllMemory(
     MemoryProvider.INSTANCE.getMemoryMetricList());
jvmBuilder.addAllMemoryPool(
     MemoryPoolProvider.INSTANCE.getMemoryPoolMetricsList());
jvmBuilder.addAllGc(GCProvider.INSTANCE.getGCList());
JVMMetric jvmMetric = jvmBuilder.build();
// 将JVMMetric写⼊到queue缓冲队列中
if (!queue.offer(jvmMetric)) { // queue缓冲队列的⻓度默认为600
    queue.poll(); // 如果queue队列被填满，则抛弃最⽼的监控信息，保留最新的
    queue.offer(jvmMetric);
}
```

> [!warning] 考点：背压策略
> **queue 缓冲队列的长度默认为 600**（`Config.Jvm.BUFFER_SIZE`）；队列填满时 **`poll()` 抛弃最老的监控信息，保留最新的**。这是典型的有界队列降级策略——宁可丢历史点，也不能阻塞采集线程或 OOM。

##### 11.5.1 MXBean 的使用：以 GCProvider 为例（p113）

`GCProvider` 通过**枚举方式实现单例**，构造方法中先获取 MXBean 并封装成相应的 `GCMetricAccessor` 实现：

```java
// 获取GC相关的MXBean
beans = ManagementFactory.getGarbageCollectorMXBeans();
for (GarbageCollectorMXBean bean : beans) {
    String name = bean.getName();
    // 解析MXBean的名称即可得知当前使⽤的是哪种垃圾收集器，我们就可以创建相应
    // 的GCMetricAccessor实现
    GCMetricAccessor accessor = findByBeanName(name);
    if (accessor != null) {
        metricAccessor = accessor;
        break;
    }
}
```

`GCMetricAccessor` 接口提供 **`getGCList()`** 读取 MXBean 获取 GC 信息，抽象类 **`GCModule`** 中实现了核心逻辑：

```java
public List<GC> getGCList() {
    List<GC> gcList = new LinkedList<GC>();
    for (GarbageCollectorMXBean bean : beans) {
        String name = bean.getName();
        GCPhrase phrase;
        long gcCount = 0;
        long gcTime = 0;
        // 下⾯根据 MXBean的名称判断具体的GC信息
        if (name.equals(getNewGCName())) { // Young GC的信息
            phrase = GCPhrase.NEW;
            // 计算GC次数，从MXBean直接拿到的是GC总次数
            long collectionCount = bean.getCollectionCount();
            gcCount = collectionCount - lastYGCCount;
            lastYGCCount = collectionCount; // 更新 lastYGCCount
            // 计算GC时间，从 MXBean直接拿到的是GC总时间
            long time = bean.getCollectionTime();
            gcTime = time - lastYGCCollectionTime;
            lastYGCCollectionTime = time; // 更新lastYGCCollectionTime
        } else if (name.equals(getOldGCName())) { // Old GC的信息
            phrase = GCPhrase.OLD;
            ... ... // Old GC的计算⽅式与Young GC的计算⽅式相同，不再重复
        }
        gcList.add( // 最后将 GC信息封装成List返回
            GC.newBuilder().setPhrase(phrase)
                .setCount(gcCount).setTime(gcTime).build()
        );
    }
    return gcList;
}
```

> [!note] 两个考点
> 1. **MXBean 给的是累计值**（`getCollectionCount()` / `getCollectionTime()`），监控要的是**增量**，所以用「本次 - 上次」的差值，并更新 `lastYGCCount` / `lastYGCCollectionTime`；
> 2. **不同垃圾收集器中 Young GC / Old GC 的名称不同**（G1 叫 `G1 Young Generation` / `G1 Old Generation`，CMS 叫 `ParNew` / `ConcurrentMarkSweep`），所以 `getNewGCName()` / `getOldGCName()` 都是**抽象方法，延迟到 `GCModule` 子类实现**——**典型的模板方法模式**。

#### 11.6 其他 BootService 实现（p114）

`BootService` 接口剩余四个实现与 **Trace 数据的收集和发送**相关（后续课时详细展开）：

| 实现 | 核心功能 |
| --- | --- |
| **`ContextManager`** | 负责管理一个 SkyWalking Agent 中**所有的 Context 对象** |
| **`ContextManagerExtendService`** | 负责**创建 Context 对象** |
| **`TraceSegmentServiceClient`** | 负责将 **Trace 数据序列化并发送到 OAP 集群** |
| **`SamplingService`** | 负责实现 **Trace 的采样** |

#### 11.7 本讲总结（p114）

本讲深入介绍了 BootService 的三个核心实现：
- **`GRPCChannelManager`**：管理 Agent 到 OAP 集群的网络连接，并实时通知注册的 Listener；
- **`ServiceAndEndpointRegisterClient`**：三项核心功能——①**注册**（服务注册 + 服务实例注册两次请求）；②**定期发送心跳请求**（与 OAP 维持定期探活，让 OAP 知道该 Agent 正常在线）；③**定期同步 Endpoint 名称以及网络地址**（维护字符串与数字编号的映射关系，**减少 Trace 数据传输的网络压力，提高请求的有效负载**）；
- **`JVMService`**：定期请求 MXBean 获取 JVM 监控信息并发送到后端 OAP 集群。

> [!question] 自测（第 11 讲）
> 1. `ManagedChannel` 与 `ManagedChannelBuilder` 各自职责？三种 Builder 分别基于什么？SkyWalking 用哪个？
> 2. `GRPCChannelManager` 的五个核心字段？重连周期是多少秒？
> 3. `reconnect` 字段什么时候为 true？除了后台线程，谁还能触发重连？
> 4. `doServiceRegister()` / `doServiceInstanceRegister()` 的参数与返回？
> 5. `INSTANCE_UUID` 从哪来？`SERVICE_ID` / `SERVICE_INSTANCE_ID` 从哪来？
> 6. 三个 ID 的获取顺序？注册定时任务周期是多少秒？
> 7. 如果 agent.config 已配置 serviceId，会怎样？
> 8. 心跳接口的 proto 定义？携带哪三个信息？Agent 有没有处理心跳响应？
> 9. 为什么要做字符串→数字编号的映射？两个 DictionaryManager 分别同步什么？
> 10. `endpointDictionary` 与 `unRegisterEndpoints` 之和的上限是多少？为什么要有上限？
> 11. Endpoint 同步发生在什么时机、调用哪个 RPC？
> 12. `JVMService` 的两个线程分别做什么？queue 是什么类型、默认长度多少？满了怎么办？
> 13. 为什么 GC 次数/时间要用差值计算？
> 14. `GCModule` 体现了什么设计模式？G1 与 CMS 的 Young/Old GC 名称分别是什么？
> 15. 剩余四个 BootService 各自负责什么？

---

### 第 12 讲 剖析 Trace 在 SkyWalking 中的落地实现方案（上）（p116）

> [!tip] 本讲定位
> 前面已了解 Agent 启动流程、插件增强逻辑、核心 BootService。从本讲开始**深入分析 Trace 相关的基础组件**。
> **与第 05 讲 OpenTracing 的关系**：SkyWalking 中 Trace、Span、Tags、Logs 等核心概念与 OpenTracing **基本类似，只是细微实现略有区别**；**最重要的是：SkyWalking 在 Trace 级别和 Span 级别之间加了一个 Segment 概念**，用于表示**一个服务实例内的 Span 集合**。

#### 12.1 Trace ID（p116）

**需求**：Trace ID 作为 Trace 数据的唯一标识，面对海量请求要保证唯一性，同时生成不能带来过多开销——**依赖数据库（自增键或类似 Leaf 的 ID 生成方式）都不适合 Trace 场景**。

##### 12.1.1 snowflake 算法（p116）

Twitter 开源的分布式 ID 生成算法，核心思想是把一个 long 的 **64 bit** 切分：

| 位段 | 含义 |
| --- | --- |
| **41 bit** | 毫秒数 |
| **10 bit** | 机器 ID（**5 bit 数据中心 ID + 5 bit 机器 ID**） |
| **12 bit** | 毫秒内的自增 ID |
| **1 bit** | 永远是 0 |

| | 说明 |
| --- | --- |
| **好处** | ID **可以直接靠算法在内存中产生**，内存内的锁控制并发，**不依赖 MySQL 这样的外部依赖，无维护成本** |
| **缺点** | ① 每个机器节点**每毫秒内只能产生 4096 个 ID**，超出会溢出；② **机器回拨时间会生成重复 ID** |

##### 12.1.2 SkyWalking 的 ID 类（p116）

`ID` 类是 SkyWalking 对全局唯一标识的抽象，**生成策略与 snowflake 类似**。由三个 long 字段构成：**`part1`（ServiceInstanceId）、`part2`（Thread ID）、`part3`（Context 生成序列）**。

```
Context 生成序列格式：${时间戳} * 10000 + 线程自增序列([0, 9999])
序列化格式：${ServiceInstanceId}.${Thread ID}.(${时间戳} * 10000 + 线程自增序列([0, 9999]))
```

> [!note] 考点：与 snowflake 的差异
> SkyWalking 没有用「机器 ID」而是用 **ServiceInstanceId + Thread ID**，因为 Agent 运行在已知实例上，OAP 已经分配过实例 ID；这样天然避免机器 ID 分配问题，代价是 **Trace ID 会暴露实例与线程信息**。

##### 12.1.3 GlobalIdGenerator（p117）

```java
public static ID generate() {
    // THREAD_ID_SEQUENCE是 ThreadLocal<IDContext>类型，即每个线程
    // 维护⼀个 IDContext对象
    IDContext context = THREAD_ID_SEQUENCE.get();
    return new ID(SERVICE_INSTANCE_ID, // service_intance_id
        Thread.currentThread().getId(), // 当前线程的ID
        context.nextSeq() // 线程内⽣成的序列号
    );
}
```

```java
private long nextSeq() {
    return timestamp() * 10000 + nextThreadSeq();
}
```

> [!note] 三个考点
> 1. `THREAD_ID_SEQUENCE` 是 **`ThreadLocal<IDContext>`**——**每个线程维护一个 IDContext**，避免并发竞争；
> 2. **`timestamp()` 会处理时间回拨场景**（回拨时使用 `Random` 随机生成一个时间戳）——这是针对 snowflake 已知缺陷的补丁；
> 3. **`nextThreadSeq()` 返回值在 [0, 9999] 范围内循环**。
> `GlobalIdGenerator` **不仅用于生成 Trace ID**，其他需要唯一 ID 的地方也会通过其 `nextSeq()` 生成。

##### 12.1.4 DistributedTraceId 与两个实现（p117）

`DistributedTraceId` 类抽象 Trace ID，封装一个 `ID` 类型字段，有两个实现类：

| 实现 | 职责 |
| --- | --- |
| **`NewDistirbutedTraceId`** | 负责**生成新 Trace ID**。请求刚刚进入系统时创建，构造方法内部调用 `GlobalIdGenerator.generate()` |
| **`PropagatedTraceId`** | 负责处理 **Trace 传播过程中的 TraceId**。构造方法接收一个 **String 类型参数**（跨进程传播时序列化后的 Trace ID），解析后得到 ID 对象 |

> [!note] 第三个类
> **`DistributedTraceIds`** 表示**多个 Trace ID 的集合**，底层封装 `LinkedList<DistributedTraceId>`，用于记录相关的 Trace ID（见 12.2 的 `relatedGlobalTraces`）。

#### 12.2 TraceSegment（p117）

**TraceSegment 是一个介于 Trace 与 Span 之间的概念**——它是**一条 Trace 的一段**，可以包含多个 Span。

**为什么需要它**：微服务架构中一个请求基本都会涉及**跨进程（以及跨线程）**操作（RPC 调用、MQ 异步执行、HTTP 请求远端资源等），处理一个请求需要涉及**多个服务的多个线程**。**`TraceSegment` 记录了一个请求在一个线程中的执行流程**；把该请求关联的 TraceSegment **串联起来**，就能得到该请求对应的**完整 Trace**。

**核心字段**：

| 字段 | 说明 |
| --- | --- |
| **`traceSegmentId`**（ID 类型） | TraceSegment 的**全局唯一标识**，由 `GlobalIdGenerator` 生成 |
| **`refs`**（`List<TraceSegmentRef>`） | 指向**父 TraceSegment**。常见 RPC/HTTP 跨进程调用中**最多只有一个父**；但 **Consumer 批量消费 MQ 时，同一批消息可能来自不同 Producer，导致该 TraceSegment 有多个父，也就同时属于多个 Trace** |
| **`relatedGlobalTraces`**（`DistributedTraceIds`） | 记录当前 TraceSegment 所属 Trace 的 **Trace ID** |
| **`spans`**（`List<AbstractTracingSpan>`） | 当前 TraceSegment 包含的所有 Span |
| **`ignore`**（boolean） | 当前 TraceSegment 是否被忽略——**主要用于忽略「只包含一个 Span 的 Trace」这种问题 TraceSegment 的采样收集** |
| **`isSizeLimited`**（boolean） | **容错设计**：业务代码出现死循环 Bug 时可能不断追加 Span，**每个 TraceSegment 中 Span 个数有上限（默认 300）**，超过后不再添加 |

> [!info] 建议复习原书图表：第 118 页 - TraceSegment 核心结构图
> 核心结论：**TraceSegment = 一个线程内的一段链路**，通过 `refs`（父 Segment 引用）+ `relatedGlobalTraces`（所属 Trace ID）两层关系，把「线程级片段」拼成「请求级完整 Trace」。**Segment 是 SkyWalking 区别于 OpenTracing 的核心设计。**

#### 12.3 Span（p118）

`AbstractSpan` 抽象类是 SkyWalking 对 Span 概念的抽象。

##### 12.3.1 最终直接使用的 3 类 Span（p119）

| Span 类型 | 语义 | 创建场景 |
| --- | --- | --- |
| **`EntrySpan`** | 请求**进入**服务时创建，**是 TraceSegment 中的第一个 Span** | HTTP 服务、RPC 服务、MQ-Consumer 等入口服务插件接收到请求时 |
| **`LocalSpan`** | **本地方法调用**时可能创建的 Span | 后面介绍 `@Trace` 注解时会再看到 |
| **`ExitSpan`** | 请求**离开当前服务、进入其他服务**时创建 | Http Client、RPC Client 发起远程调用或 MQ-producer 生产消息时 |

##### 12.3.2 AsyncSpan 接口（p119）

定义**异步 Span** 的基本行为，两个方法**成对出现**：

| 方法 | 含义 |
| --- | --- |
| **`prepareForAsync()`** | Span 在当前线程结束了，**但未被彻底关闭，依然是存活的** |
| **`asyncFinish()`** | 当前 Span **真正关闭** |

> [!note] 这两个方法在**异步框架的插件**中会见到。

##### 12.3.3 AbstractSpan 接口的核心方法（p119）

| 方法 | 说明 |
| --- | --- |
| **`getSpanId()`** | Span ID 是 **int 类型**，**在其所属 TraceSegment 中唯一**，创建 Span 时生成，**从 0 开始自增** |
| **`setOperationName()` / `setOperationId()`** | 设置 operation 名称（或 ID），**两者互斥**；在 `AbstractTracingSpan` 中对应 `operationId` / `operationName` 两个字段，**只能有一个有值** |
| **`setComponent()`** | 设置组件类型，两个重载分别设置 `componentId` / `componentName`；SkyWalking 支持的组件类型可在 **`ComponentsDefine`** 中找到 |
| **`setLayer()`** | 设置 **SpanLayer**（当前 Span 所处位置），枚举可选：**DB、RPC_FRAMEWORK、HTTP、MQ、CACHE** |
| **`tag(AbstractTag, String)`** | 添加键值对 Tags。`AbstractTag` 含 String 型 Key、Tag 的 ID、以及 **`canOverwrite` 标识**；`AbstractTracingSpan` 用 `List<TagValuePair>`（字段 `tags`）记录 |
| **`log()`** | 添加 Log，`AbstractTracingSpan` 用 `List<LogDataEntity>`（字段 `logs`）记录；`LogDataEntity` 记录**时间戳 + KV 信息**，以异常日志为例会包含一个 **Key 为 `"stack"`** 的 KV，value 为异常堆栈 |
| **`start()`** | 开启 Span，设置开始时间以及调用层级等信息 |
| **`isEntry()` / `isExit()`** | 判断是否是 EntrySpan / ExitSpan |
| **`ref()`** | 设置关联的 TraceSegment |

> [!note] operationName 的具体例子
> **operationName 即前文介绍的 EndpointName**，可以是任意字符串：Tomcat 插件中就是 **URI 地址**，Dubbo 插件中是 **URL + 接口方法签名**。

##### 12.3.4 AbstractTracingSpan 的公共字段（p120）

```java
protected int spanId; // span的ID
protected int parentSpanId; // 记录⽗Span的ID
protected List<TagValuePair> tags; // 记录Tags的集合
protected long startTime, endTime; // Span的起⽌时间
protected boolean errorOccurred = false; // 标识该Span中是否发⽣异常
protected List<TraceSegmentRef> refs; // 指向所属TraceSegment
// context字段指向TraceContext，TraceContext与当前线程绑定，与TraceSegment
// ⼀⼀对应
protected volatile AbstractTracerContext context;
```

**两个重要方法**：

| 方法 | 行为 |
| --- | --- |
| **`finish(TraceSegment)`** | 关闭当前 Span：用 `endTime` 记录当前时间，并把当前 Span **记录到所属 TraceSegment 的 `spans` 集合中** |
| **`transform()`** | 在 **Agent 上报 TraceSegment 数据之前**调用，把 `AbstractTracingSpan` 转换成 **`SpanObjectV2`** 对象（`SpanObjectV2` 是 proto 中定义的结构体，gRPC 上报时将其序列化） |

##### 12.3.5 StackBasedTracingSpan 与 EntrySpan 的“栈”（p120）

`StackBasedTracingSpan` 在继承 `AbstractTracingSpan` 存储 Span 核心数据的同时**引入了栈的概念**：这种 Span **可以多次调用 `start()` 和 `end()`，但两者调用次数必须配对**，类似出栈和入栈。

**为什么 EntrySpan 要继承它**：Agent 插件只拦截指定类的指定方法并增强，**Tomcat、Spring MVC 等插件的增强逻辑里都包含创建 EntrySpan 的逻辑**。很多 Web 项目会同时使用这两个插件——**难道一个 TraceSegment 要有两个 EntrySpan 吗？显然不行。**

**处理流程**（Tomcat ① → Spring MVC ② → 业务 → Spring MVC 后置 ③ → Tomcat 后置 ④）：

1. **① Tomcat 插件**：创建 EntrySpan 并**第一次**调用 `start()`：
   - **`stackDepth` 加 1**（定义在 `StackBasedTracingSpan`，表示当前所处的插件栈深度）；
   - **更新 `currentMaxDepth`**（定义在 `EntrySpan`，记录该 EntrySpan 到达过的插件栈**最深位置**）；
   - **第一次启动时会更新 `startTime`**，记录请求开始时间。
2. **② Spring MVC 插件**：**不再创建新的 EntrySpan**，而是重新调用同一个 EntrySpan 的 `start()`，继续把 `stackDepth` 和 `currentMaxDepth` 加 1；**再次调用 `start()` 时不会更新 `startTime`**（请求已开始处理）。
3. **③ Spring MVC 后置处理**：第 1 次调用 `finish()`，`stackDepth` 减 1（Spring MVC 插件出栈）。
4. **④ Tomcat 后置处理**：第 2 次调用 `finish()`，`stackDepth` 再减 1 减到 **0**，整个插件栈已空，**调用父类 `AbstractTracingSpan.finish()` 把当前 EntrySpan 添加到关联的 TraceSegment 中**。

> [!warning] 两个极易忽略的点（高频考点）
> 1. **调用 `start()` 时会把之前设置的 component、Tags、Log 等信息全部清理掉**（`startTime` 不清理）——上例中 ② 之前设置的这些信息都会被清理；
> 2. **`stackDepth` 与 `currentMaxDepth` 不相等时（③ 处），无法记录上述字段信息**。
>
> **合起来的结论：EntrySpan 实际上只会记录「最贴近业务侧」的 Span 信息。**
>
> 另外注意：**插件栈是为方便理解虚拟出来的概念**，实际上只有 `stackDepth`、`currentMaxDepth` 两个字段，**并不会用到栈结构，也不会记录请求经过的插件**。

> [!info] 建议复习原书图表：第 121–122 页 - EntrySpan 插件栈状态变化图
> 核心结论：Tomcat(深度1) → Spring MVC(深度2) → 回退到 0 才真正 finish。**`start()` 次数必须等于 `finish()` 次数**，且只有最内层的设置会被保留。

##### 12.3.6 ExitSpan（p122）

`ExitSpan` 表示**出口 Span**。如果在一个调用栈里出现多个插件嵌套，也需要通过「栈」处理，逻辑类似：**只会在第一个插件中创建 ExitSpan**，后续调用 `ExitSpan.start()` **不会更新 `startTime`，只增加栈的深度**；**设置 Tags、Log 等信息时也会判断，只有 `stackDepth` 为 1 时才能正常写入**——即 **ExitSpan 中只会记录最贴近当前服务侧的 Span 信息**。

`StackBasedTracingSpan` 还添加了 **`peer`（以及 `peerId`）字段记录远端地址**，发送远程调用时创建的 ExitSpan 用其记录对端地址。

> [!note] 考点
> **一个 TraceSegment 可以有多个 ExitSpan**：例如 Dubbo A 处理一个请求时先调 Dubbo B，得到响应后又调 Dubbo C——该 TraceSegment 就有了**两个完全独立的 ExitSpan**。

##### 12.3.7 LocalSpan（p123）

`LocalSpan` 表示一个**本地方法调用**，**直接继承 `AbstractTracingSpan`**；由于**未继承 `StackBasedTracingSpan`，所以不能 start 或 end 多次**。后面介绍 `@Trace` 注解实现时还会看到它。

> [!question] 自测（第 12 讲）
> 1. SkyWalking 相比 OpenTracing 多引入了什么概念？它的定位是什么？
> 2. snowflake 的 bit 划分？优缺点？
> 3. SkyWalking 的 ID 由哪三个 long 组成？序列化格式？
> 4. `nextSeq()` 怎么算？`THREAD_ID_SEQUENCE` 是什么类型？时间回拨怎么处理？
> 5. `NewDistirbutedTraceId` 与 `PropagatedTraceId` 的区别？`DistributedTraceIds` 是什么？
> 6. TraceSegment 六个核心字段？Span 个数上限默认多少、为什么要有上限？
> 7. 什么场景下 TraceSegment 会有多个父、属于多个 Trace？
> 8. 三类 Span 的语义与典型创建场景？
> 9. `prepareForAsync()` 与 `asyncFinish()` 的关系？
> 10. Span ID 是什么类型、在什么范围唯一、从几开始？
> 11. `setOperationName()` 与 `setOperationId()` 的关系？Tomcat / Dubbo 插件里的 operationName 分别是什么？
> 12. SpanLayer 枚举有哪五个可选值？
> 13. 异常日志以什么 Key 存在 LogDataEntity 里？
> 14. `finish(TraceSegment)` 与 `transform()` 各做什么？`SpanObjectV2` 是什么？
> 15. 为什么 EntrySpan 要继承 StackBasedTracingSpan？`stackDepth` 与 `currentMaxDepth` 分别在哪个类？
> 16. 再次调用 `start()` 会清理什么、不会清理什么？`stackDepth != currentMaxDepth` 时会怎样？
> 17. ExitSpan 在什么 stackDepth 下才能写入 Tag/Log？一个 TraceSegment 可以有几个 ExitSpan？
> 18. LocalSpan 为什么不能多次 start/end？

---

### 第 13 讲 剖析 Trace 在 SkyWalking 中的落地实现方案（下）（p124）

#### 13.1 TraceSegmentRef（p124）

`TraceSegment` 通过 `refs` 集合记录**父 TraceSegment** 的信息，`TraceSegmentRef` 的核心字段分三类：

| 类别 | 字段 |
| --- | --- |
| **父 Span 信息** | **`traceSegmentId`**（ID）：父 TraceSegment 的 ID；**`spanId`**（int）：父 Span 的 ID，**与 traceSegmentId 结合即可确定父 Span**；**`type`**（`SegmentRefType` 枚举）：可选 **`CROSS_PROCESS`**（跨进程调用）、**`CROSS_THREAD`**（跨线程调用） |
| **父应用（上游调用方）信息** | **`peerId` / `peerHost`**：上游调用方地址；**`parentServiceInstanceId`**（int）：上游应用的 ServiceInstanceId；**`parentEndpointName` / `parentEndpointId`**：上游应用的 Endpoint 信息 |
| **入口信息**（在整条 Trace 中都会传递） | **`entryServiceInstanceId`**：入口应用的 ServiceInstanceId；**`entryEndpointName` / `entryEndpointId`**：入口 Endpoint 信息 |

> [!note] 考点
> 「入口信息」与「父应用信息」是两套：**父应用 = 上一级调用方**，**入口 = 整条 Trace 的第一个服务**。后者**在整条 Trace 中一直传递**，这样 OAP 才能知道任意一段链路属于哪个入口。

#### 13.2 Context（p124）

**SkyWalking 中的每个 TraceSegment 都与一个 Context 上下文对象一对一绑定**。Context 不仅记录了 TraceSegment 的上下文信息，还提供了**管理 TraceSegment 生命周期、创建 Span 以及跨进程（跨线程）传播**的功能。

##### 13.2.1 AbstractTracerContext 定义的基本行为（p124）

| 方法 | 说明 |
| --- | --- |
| **`inject(ContextCarrier)`** | 跨进程调用**之前**，调用方把当前 Context 记录的全部信息**注入** `ContextCarrier`；Agent 后续将其序列化并随远程调用传播 |
| **`extract(ContextCarrier)`** | 跨进程调用的**接收方**反序列化得到 `ContextCarrier`，通过 `extract()` **读取上游传递下来的 Trace 信息**并记录到当前 Context |
| **`ContextSnapshot capture()`** | 跨线程调用**之前**，将当前 Context **做快照**，传给其他线程 |
| **`continued(ContextSnapshot)`** | 跨线程调用的**接收方**从 `ContextSnapshot` 中读取 Trace 信息填充到当前 Context |
| **`getReadableGlobalTraceId()`** | 获取当前 Context 关联的 TraceId |
| **`createEntrySpan()` / `createLocalSpan()` / `createExitSpan()`** | 创建 Span |
| **`activeSpan()`** | 获取当前活跃的 Span。**TraceSegment 中 Span 也是按栈维护的**，因为**先创建的 Span 后结束** |
| **`stopSpan(AbstractSpan)`** | 停止指定 Span |

##### 13.2.2 两个实现类与 TracingContext 核心字段（p125）

`AbstractTraceContext` 有两个实现类：

| 实现 | 说明 |
| --- | --- |
| **`IgnoredTracerContext`** | 表示该 Trace **将会被丢失**，所以**不记录任何信息**，所有方法都是**空实现** |
| **`TracingContext`** | 真正的实现（重点） |

`TracingContext` 核心字段：

| 字段 | 说明 |
| --- | --- |
| **`samplingService`**（`SamplingService`） | 负责完成 **Agent 端的 Trace 采样** |
| **`segment`**（`TraceSegment`） | 与当前 Context 关联的 TraceSegment 对象，**在构造方法中创建** |
| **`activeSpanStack`**（`LinkedList<AbstractSpan>`） | 记录当前 TraceSegment 中**所有活跃的 Span（未关闭的 Span）**。**实际作为栈使用**，提供 `push()` / `pop()` / `peek()` 三个标准栈方法，以及 `first()` 访问栈底元素 |
| **`spanIdGenerator`**（int） | Span ID 自增序列，**初始值为 0**。自增操作都在一个线程中完成，**无需加锁** |

#### 13.3 管理 Span（p126）

##### 13.3.1 createEntrySpan()（p126）

一般情况下，**Agent 插件的前置处理逻辑**中会调用 `createEntrySpan()` 创建 EntrySpan；实现中会**检测 EntrySpan 是否已创建，如果是则不创建新的，只是重新调用其 `start()`**：

```java
public AbstractSpan createEntrySpan(final String operationName) {
    if (isLimitMechanismWorking()) {
       // 前⾯提到过，默认配置下，每个TraceSegment只能放300个Span
        NoopSpan span = new NoopSpan(); // 超过300就放 NoopSpan
        return push(span); // 将Span记录到activeSpanStack这个栈中
    }
    AbstractSpan entrySpan;
    final AbstractSpan parentSpan = peek(); // 读取栈顶Span，即当前Span
    final int parentSpanId = parentSpan == null ? -1 :
            parentSpan.getSpanId();
    if (parentSpan != null && parentSpan.isEntry()) {
        // 更新 operationId(省略operationName的处理逻辑)，省略
        // EndpointNameDictionary 的处理，其核⼼逻辑在前⾯的⼩节已经介绍过了。
        entrySpan = parentSpan.setOperationId(operationId);
        // 重新调⽤ start()⽅法，前⾯提到过，start()⽅法会重置
        // operationId(以及或operationName)之外的其他字段
        return entrySpan.start();
    } else {
        // 新建 EntrySpan对象，spanIdGenerator⽣成Span ID并递增
        entrySpan = new EntrySpan(spanIdGenerator++, parentSpanId,
                        operationId);
        // 调⽤ start()⽅法，第⼀次调⽤start()⽅法时会设置startTime
        entrySpan.start();
        // 将新建的Span添加到activeSpanStack栈的栈顶
        return push(entrySpan);
    }
}
```

**`activeSpanStack` 的工作原理**（以 demo-webapp 为例）：
请求经过 **Tomcat 插件** → 创建 EntrySpan 调用 `start()` 并入栈；经过 **Spring MVC 插件** → **不创建新 EntrySpan**，只重新调用 `start()`；调用 `first()` → 创建 LocalSpan 入栈，`first()` 结束后出栈；`second()` 同理；最后通过 **Dubbo 远程调用** `HelloService.say()` → 创建 ExitSpan 入栈，Dubbo 调用结束后 ExitSpan 出栈；**此时整个 activeSpanStack 栈空，TraceSegment 也就结束了**。

##### 13.3.2 createLocalSpan() 与 createExitSpan()（p127）

- **`createLocalSpan()`**：创建 LocalSpan 并添加到 `activeSpanStack`。**LocalSpan 的 `start()` 中没有栈的概念**，存在多次调用的情况，只在这里调用一次即可；
- **`createExitSpan()`**：

```java
public AbstractSpan createExitSpan(String operationName,
         String remotePeer) {
    AbstractSpan exitSpan;
    // 从activeSpanStack栈顶获取当前Span
    AbstractSpan parentSpan = peek();
    if (parentSpan != null && parentSpan.isExit()) {
        // 当前Span已经是ExitSpan，则不再新建ExitSpan，⽽是调⽤其start()⽅法
        exitSpan = parentSpan;
    } else {
        // 当前Span不是 ExitSpan，就新建⼀个ExitSpan
        final int parentSpanId = parentSpan == null ? -1 :
                parentSpan.getSpanId();
        exitSpan =  new ExitSpan(spanIdGenerator++, parentSpanId,
                operationId, peerId);
        push(exitSpan); // 将新建的ExitSpan入栈
    }
    exitSpan.start();// 调⽤start()⽅法
    return exitSpan;
}
```

##### 13.3.3 stopSpan()（p128）

把当前 `activeSpanStack` **栈顶的 Span 关闭并出栈**；整个栈空了之后，尝试关闭当前 TraceSegment：

```java
public boolean stopSpan(AbstractSpan span) {
    AbstractSpan lastSpan = peek(); // 获取当前栈顶的Span对象
    if (lastSpan == span) { // 只能关闭当前活跃Span对象，否则抛异常
        if (lastSpan instanceof AbstractTracingSpan) {
            if (lastSpan.finish(segment)) { // 尝试关闭Span
                //当Span完全关闭之后，会将其出栈(即从activeSpanStack中删除）
                pop();
            }
        } else {
            pop(); // 针对NoopSpan类型Span的处理
        }
    } else {
        throw new IllegalStateException("Stopping the unexpected...");
    }
    // TraceSegment中全部Span都关闭(且异步状态的Span也关闭了)，则当前
    //  TraceSegment也会关闭，该关闭会触发TraceSegment上传操作，后⾯详述
    if (checkFinishConditions()) {
        finish();
    }
    return activeSpanStack.isEmpty();
}
```

> [!warning] 考点
> 1. **只能关闭栈顶 Span**，否则抛 `IllegalStateException("Stopping the unexpected...")`；
> 2. `finish(segment)` 返回 true 才 `pop()`——**StackBasedTracingSpan 只有栈深归零时才算真正关闭**；
> 3. `NoopSpan` 直接 `pop()`；
> 4. `checkFinishConditions()` 成立则 `finish()`——**TraceSegment 关闭会触发上传**。

#### 13.4 跨进程（跨线程）传播（p128）

##### 13.4.1 ContextCarrier：Context 的搬运工（p128）

`ContextCarrier` 实现了 **`Serializable`** 接口，负责在进程之间搬运 `TracingContext` 的一些基本信息。**跨进程调用涉及 Client 和 Server 两个系统，所以字段的 Client / Server 含义不同**：

| 字段 | Client 视角 / Server 视角 |
| --- | --- |
| **`traceSegmentId`**（ID） | Client 中 TraceSegment ID / Server 看是**父 TraceSegment 的 ID** |
| **`spanId`**（int） | Client 的**当前 ExitSpan ID** / Server 看是**父 Span ID** |
| **`parentServiceInstanceId`**（int） | Client 服务实例的 ID |
| **`peerHost`**（String） | **Server 端的地址**（`peerName` 和 `peerId` **共用了同一个字段**：**以 `#` 开头时记录 peerName，否则记录 peerId**；`inject()` / `extract()` 中会专门判断处理开头的 `#` 字符） |
| **`entryEndpointName`**（String） | **整个 Trace 的入口 EndpointName**，**该值在整个 Trace 中传播** |
| **`parentEndpointName`**（String） | Client 入口 EndpointName（或 EndpointId）。**以 `#` 开头记录 EndpointName，否则记录 EndpointId** |
| **`primaryDistributedTraceId`**（`DistributedTraceId`） | 当前 Trace ID |
| **`entryServiceInstanceId`**（int） | 当前 Trace 的入口服务实例 ID |

##### 13.4.2 跨进程传播完整流程（p129）

1. **Client 端**调用 **`inject(ContextCarrier)`**，把当前 `TracingContext` 中的 Trace 上下文信息填充到 `ContextCarrier`；
2. **Client 端插件**把 `ContextCarrier` **序列化成字符串**，作为**附加信息添加到请求**中，随请求到达 Server 端；
3. **Server 端入口插件**检查请求是否携带 `ContextCarrier` 字符串，有则**反序列化**，然后调用 **`extract()`** 取出上下文信息，填充到当前 `TracingContext`（**以及 `TraceSegmentRef`**）。

> [!info] 建议复习原书图表：第 129 页 - demo-webapp / demo-provider 的 ContextCarrier 传播图
> 核心结论：序列化后的 `ContextCarrier` 字符串被放到 **`RpcContext`** 中随 Dubbo 调用传递——这就是第 05 讲 OpenTracing 的 **Inject / Extract** 在 SkyWalking 中的具体落地。

##### 13.4.3 ContextCarrier 序列化格式（p130）

```java
// 有多个版本的结构，这⾥只关注最新的V2版本
String serialize(HeaderVersion version) {
    return StringUtil.join('-', "1",
        Base64.encode(this.getPrimaryDistributedTraceId().encode()),
        Base64.encode(this.getTraceSegmentId().encode()),
        this.getSpanId() + "",
        this.getParentServiceInstanceId() + "",
        this.getEntryServiceInstanceId() + "",
        Base64.encode(this.getPeerHost()),
        Base64.encode(this.getEntryEndpointName()),
        Base64.encode(this.getParentEndpointName()));
}
```

**序列化后的字符串分为 9 个部分，用 `-`（中划线）连接**：① 版本号 `"1"`；② Trace ID（Base64）；③ TraceSegmentId（Base64）；④ spanId；⑤ parentServiceInstanceId；⑥ entryServiceInstanceId；⑦ peerHost（Base64）；⑧ entryEndpointName（Base64）；⑨ parentEndpointName（Base64）。

`deserialize()` 是上述逻辑的**逆操作**（切分字符串并赋值到对应字段）。

##### 13.4.4 跨线程传播：ContextSnapshot（p130）

跨线程传播时使用 **`ContextSnapshot`** 为 Context 创建快照。**因为是在一个 JVM 中，所以 `ContextSnapshot` 不涉及序列化问题，也无需携带服务实例 ID 以及 peerHost 信息**，其他核心字段与 `ContextCarrier` 类似。

> [!note] 考点对比
> | | ContextCarrier | ContextSnapshot |
> | --- | --- | --- |
> | 场景 | **跨进程** | **跨线程** |
> | 是否序列化 | 是（`Serializable`，9 段 Base64 字符串） | **否**（同 JVM 内对象传递） |
> | 是否携带 serviceInstanceId / peerHost | 是 | **否** |
> | 对应方法 | `inject()` / `extract()` | `capture()` / `continued()` |

#### 13.5 本讲总结（p130）

本讲学习了 SkyWalking 对 Trace 基本概念的实现：
1. **Trace ID 的实现结构**（ID 三段式 + GlobalIdGenerator）；
2. **TraceSegment 如何维护底层 Span 集合以及父子关系**；
3. 深入剖析 **3 种类型的 Span** 以及 **`StackBasedTracingSpan` 引入的栈概念**；
4. 剖析与 TraceSegment 相对应的 **`TracingContext`** 实现——**它管理着 3 类 Span 的生命周期，提供了跨进程/跨线程传播的基本方法**。

后续课时将深入学习与 Trace 相关的 `BootService` 实现，分析 Agent 如何在这些基础组件之上**有条不紊地收集并发送 Trace 数据**。

> [!question] 自测（第 13 讲）
> 1. `TraceSegmentRef` 的三类字段各有哪些？`SegmentRefType` 两个枚举值？
> 2. 「父应用信息」与「入口信息」有什么区别？哪个在整条 Trace 中传递？
> 3. `AbstractTracerContext` 定义了哪些方法？inject/extract 与 capture/continued 分别对应什么场景？
> 4. `IgnoredTracerContext` 有什么特点？
> 5. `TracingContext` 的四个核心字段？`spanIdGenerator` 为什么无需加锁？
> 6. `createEntrySpan()` 在栈顶已是 EntrySpan 时怎么做？超过 300 个 Span 时用什么替代？
> 7. `createExitSpan()` 在栈顶已是 ExitSpan 时怎么做？
> 8. `stopSpan()` 只能关闭哪个 Span？否则抛什么异常？栈空后会发生什么？
> 9. `ContextCarrier` 的 peerHost 字段如何用 `#` 区分 peerName / peerId？
> 10. 跨进程传播的三步？Server 端把信息填到哪两个对象？
> 11. `ContextCarrier.serialize()` 分几段、用什么连接、哪些段做了 Base64？
> 12. `ContextSnapshot` 与 `ContextCarrier` 的两点关键差异？

---

### 第 14 讲 收集、发送 Trace 核心原理，Agent 与 OAP 的大动脉（p131）

#### 14.1 ContextManager（p131）

`ContextManager` 的主要职责是**管理 `TracingContext`**：通过 **`ThreadLocal`** 把 `TracingContext` 对象与当前线程绑定，**实现 TraceSegment、TracingContext 和线程三方之间的关联**。

**三个核心字段**：

| 字段 | 说明 |
| --- | --- |
| **`CONTEXT`**（ThreadLocal） | 将一个 `TracingContext` 对象与一个线程关联 |
| **`RUNTIME_CONTEXT`**（ThreadLocal） | `RuntimeContext` 底层封装一个 **`ConcurrentHashMap`**，可以为当前 TracingContext 记录一些**附加信息** |
| **`EXTEND_SERVICE`**（`ContextManagerExtendService`） | `ContextManagerExtendService` 也实现了 BootService，**主要负责创建 `TracingContext` 对象** |

> [!note] 考点
> 虽然 `ContextManager` 实现了 BootService 接口，但它的 **`prepare()`、`boot()`、`onComplete()` 都为空实现**。`ContextManager` 提供了与 `TracingContext` 对应的几乎所有方法，**基本实现都是委托给当前线程绑定的 `TracingContext` 对象**。

```java
public static AbstractSpan createEntrySpan(String operationName,
         ContextCarrier carrier) {
    SamplingService samplingService = ServiceManager.INSTANCE
            .findService(SamplingService.class);     // 采样相关
    AbstractSpan span;
    AbstractTracerContext context;
    // 检测ContextCarrier是否合法，其实就是检查它的核⼼字段是否已填充好
    if (carrier != null && carrier.isValid()) {
        samplingService.forceSampled();
        // 获取当前线程绑定的TracingContext
        context = getOrCreate(operationName, true);
        // 委托给当前线程绑定的TracingContext来创建EntrySpan
        span = context.createEntrySpan(operationName);
        // 从ContextCarrier提取上游服务传播过来的Trace信息
        context.extract(carrier);
    } else { // 没有上游服务的场景
        context = getOrCreate(operationName, false);
        span = context.createEntrySpan(operationName);
    }
    return span;
}
```

- **`getOrCreate()`**：从 `CONTEXT` 获取当前线程绑定的 `TracingContext`；**如果当前线程没有关联上下文，则通过 `ContextManagerExtendService` 新建并绑定**。
- **`stopSpan()`**：关闭 Span 的同时**检查当前 TraceSegment 是否结束**；结束时把 `CONTEXT` 中的 TracingContext 以及 `RUNTIME_CONTEXT` 中的附加信息**一并清除**——**这是防止内存泄露的重要一步**。

> [!note] 关键分支
> `carrier != null && carrier.isValid()` 时会 **`samplingService.forceSampled()`**——**上游已经采样的链路，下游必须跟着采样**，否则链路会断。这对应第 08 讲 OpenTracing 里「Trace 传播中不能被采样切断」的实践原则。

#### 14.2 Context 生成与采样（p132）

**问题**：如果不做任何限制，每个请求都应该生成一条完整 Trace；面对海量请求时**会给网络和存储带来双倍压力**。几乎所有 Trace 系统都会支持**采样**功能，SkyWalking 由 **`SamplingService`** 实现。

**采样逻辑**：

1. `SamplingService` 的采样依赖 **`samplingFactorHolder` 字段（`AtomicInteger` 类型）的自增**；
2. `ContextManagerExtendService` 创建 `TracingContext` 时调用 **`SamplingService.trySampling()`** **递增** `samplingFactorHolder`（**CAS 操作**）；
3. **增加到阈值（默认值为 3，可通过 `agent.sample_n_per_3_secs` 配置修改）时返回 false，表示采样失败**——此时 `ContextManagerExtendService` 生成 **`IgnoredTracerContext`**（空 Context 实现，**不会记录 Trace 信息**）；
4. `SamplingService` 启动一个定时任务，**每秒将 `samplingFactorHolder` 清零**，这样就实现了**每秒采样指定条数的 Trace 数据**。

> [!warning] 配置项与语义容易记反（高频易错点）
> 配置项名是 **`agent.sample_n_per_3_secs`**（字面像「每 3 秒 N 条」），但原书描述的实现是 **阈值默认 3 + 每秒清零**，即**每秒最多 3 条**。原文此处表述与配置项名称存在出入，按原文照录，**实际语义请以所用版本的官方文档为准**。

#### 14.3 Trace 的收集（p132）

##### 14.3.1 finish() 与 notifyFinish（p132）

当 `TracingContext` 通过 `stopSpan()` 关闭最后一个 Span 时，会调用 `finish()` 关闭相应 TraceSegment，同时调用 **`TracingContext.ListenerManager.notifyFinish()`** 通知所有监听关闭事件的 **`TracingContextListener`**：

```java
private void finish() {
    TraceSegment finishedSegment =
          segment.finish(isLimitMechanismWorking());
    TracingContext.ListenerManager.notifyFinish(finishedSegment);
}
```

##### 14.3.2 TraceSegmentServiceClient 与 DataCarrier（p133）

`TraceSegmentServiceClient` 是 **`TracingContextListener` 接口的唯一实现**，主要功能就是在 **TraceSegment 结束时对其进行收集，并发送到后端 OAP 集群**。

**底层缓冲**：维护一个 **`DataCarrier`** 对象，其底层 `Channels` **默认有 5 个 Buffer，每个 Buffer 长度为 300，使用 `IF_POSSIBLE` 阻塞写入策略**，底层会启动一个 **`ConsumerThread`** 线程。

> [!note] 与第 08 讲呼应
> `DataCarrier` 就是 `apm-commons/apm-datacarrier` 模块提供的「**生产者-消费者模式的缓存组件**」，**Agent 端和 OAP 端都依赖它**。这里的参数是：**5 个 Buffer × 300 长度，IF_POSSIBLE 策略**。

##### 14.3.3 上报用的 gRPC 接口（p133）

```protobuf
service TraceSegmentReportService {
    rpc collect (stream UpstreamSegment) returns (Commands) {
    }
}
```

```protobuf
message UpstreamSegment {
    repeated UniqueId globalTraceIds = 1;
    bytes segment = 2; // TraceSegment信息
}
```

> [!note] 考点
> `collect` 用的是 **`stream UpstreamSegment`**——**流式 RPC**，一批数据在一个流上连续发送。`UpstreamSegment` 包含 **Trace ID 集合**与 **TraceSegment 序列化后的字节数组**。

##### 14.3.4 consume() 实现（p134）

```java
public void consume(List<TraceSegment> data) {
    if (CONNECTED.equals(status)) { // 根据底层⽹络连接的状态决定是否发送
        // 创建GRPCStreamServiceStatus对象
        final GRPCStreamServiceStatus status =
             new GRPCStreamServiceStatus(false);
        StreamObserver<UpstreamSegment> upstreamSegmentStreamObserver
               = serviceStub.collect(new StreamObserver<Commands>() {
            public void onNext(Commands commands) {}
            public void onError(Throwable throwable) {
                // 发⽣异常会调⽤ finished()⽅法，停⽌等待
                status.finished();
                // 通知GRPCChannelManager重新创建⽹络连接
                ServiceManager.INSTANCE.findService(
                   GRPCChannelManager.class).reportError(throwable);
            }
            public void onCompleted() {
                // 发送成功之后，会调⽤finished()⽅法结束等待
                status.finished();
            }
        });
        for (TraceSegment segment : data) {
            // 将TraceSegment转换成UpstreamSegment对象，然后才能进⾏序列化以
            // 及发送操作transform()⽅法实现的转换逻辑并不复杂，填充字段⽽已
            UpstreamSegment upstreamSegment = segment.transform();
            upstreamSegmentStreamObserver.onNext(upstreamSegment);
        }
        upstreamSegmentStreamObserver.onCompleted();
        status.wait4Finish(); // 等待全部TraceSegment数据发送结束
        segmentUplinkedCounter += data.size(); // 统计发送的数据量
    } else { // ⽹络连接断开时，只进⾏简单统计，数据将被直接抛弃
        segmentAbandonedCounter += data.size();
    }
    printUplinkStatus(); // 每隔 30s打印⼀下发送⽇志
}
```

> [!note] 要点
> 1. **`segment.transform()`** 把 TraceSegment 转成 `UpstreamSegment`（填充字段而已）；
> 2. 批量发完后通过 **`GRPCStreamServiceStatus` 自旋等待**，直至该批数据全部发送完毕（`wait4Finish()`）；
> 3. **网络断开时数据直接抛弃**，只累加 `segmentAbandonedCounter`——**Agent 侧不做本地持久化重试**；
> 4. `onError()` 里调用 **`GRPCChannelManager.reportError()`** 触发重连（呼应第 11 讲）；
> 5. **每 30s** 打印一次发送日志。

##### 14.3.5 四个接口的协作（p135）

`TraceSegmentServiceClient` **同时实现了 `BootService`、`IConsumer`、`GRPCChannelListener`、`TracingContextListener` 四个接口**，四个实现相互依赖，共同完成 Trace 数据的收集和发送：

| 接口 | 作用 |
| --- | --- |
| **`BootService`** | 生命周期（`prepare()` 里注册为 `GRPCChannelListener`） |
| **`IConsumer`** | 消费 `DataCarrier` Channels 中的数据（`consume()`） |
| **`GRPCChannelListener`** | 监听底层网络连接变化 |
| **`TracingContextListener`** | 接收 TraceSegment 结束事件，写入 DataCarrier |

#### 14.4 本讲总结（p135）

本讲重点介绍了 Trace 相关的 BootService 实现：
1. **`ContextManager`** 的核心实现——**如何将 `TracingContext` 与当前线程关联**（ThreadLocal）；
2. **`SamplingService`** 实现客户端 Trace 采样的逻辑（`samplingFactorHolder` + CAS + 每秒清零 + `IgnoredTracerContext`）；
3. 上报 Trace 的 **gRPC 接口**与 **`TraceSegmentServiceClient` 收集、上报 Trace 数据的核心逻辑**（DataCarrier 缓冲 → transform → stream 发送 → 自旋等待）。

> [!question] 自测（第 14 讲）
> 1. `ContextManager` 的三个核心字段？它如何实现线程与 TracingContext 的绑定？
> 2. `ContextManager` 的 BootService 三个生命周期方法是什么实现？
> 3. `createEntrySpan()` 中 carrier 合法与不合法两条分支的差异？为什么要 `forceSampled()`？
> 4. `stopSpan()` 除了关 Span 还做什么？为什么？
> 5. 采样计数器字段是什么类型？阈值默认多少、配置项叫什么？
> 6. 采样失败时创建什么 Context？它有什么特点？
> 7. 每秒做了什么操作来实现「每秒采样 N 条」？
> 8. `TracingContext.finish()` 做了哪两件事？
> 9. DataCarrier 的默认参数（Buffer 数、长度、写入策略、消费线程）？
> 10. `TraceSegmentReportService.collect` 是普通 RPC 还是流式？`UpstreamSegment` 两个字段？
> 11. `consume()` 中网络断开时怎么处理数据？发送异常时会触发什么？
> 12. `TraceSegmentServiceClient` 同时实现了哪四个接口？

---

### 第 15 讲 Tomcat 插件原理精析，看 SkyWalking 如何增强这只 Cat（上）（p136）

> [!tip] 本讲定位
> 前面已了解 `apm-agent-core` 的核心实现（Agent 架构与启动流程、插件埋点原理、Trace 组件落地、核心 BootService）。接下来几讲**从 `apm-sdk-plugin` 模块中选取几个有代表性的插件进行剖析**，看插件如何与 `apm-agent-core` 配合工作。
> **看 Tomcat 插件需要对 Tomcat 本身的结构有了解**——本讲先用一半篇幅讲 Tomcat 架构。

#### 15.1 Tomcat 架构基础（p136）

##### 15.1.1 Server / Service / Connector / Container（p136）

最顶层 **`Server`** 代表整个 Tomcat 服务器，**可以包含多个 `Service`**。

每个 Service 包含两部分：

| 组件 | 职责 |
| --- | --- |
| **Connector** | 处理连接相关的事情，提供 **Socket 与 Request/Response 的转换**。一个 Service 可以有多个 Connector（支持多种网络协议，如 HTTP、HTTPS，或在不同端口支持相同协议）。**我们写 Spring MVC Controller 时用到的 `HttpRequest`/`HttpResponse` 就是由 Connector 创建的** |
| **Container** | **封装和管理 Servlet**，以及具体处理 Request 请求的业务 |

> [!note] 关键提示
> **SkyWalking 的 tomcat-7.x-8.x-plugin 插件与 Tomcat Connector 组件没有任何关系**——只要知道 Connector 的功能是 Socket 连接与 Request/Response 之间的转换即可。

##### 15.1.2 四个子容器（p137）

`Container` 是容器的父接口，Tomcat 有四个子容器组件：**Engine、Host、Context、Wrapper**。它们**不是平行关系而是父子关系**：**Engine 包含 Host，Host 包含 Context，Context 包含 Wrapper**。

| 容器 | 功能 |
| --- | --- |
| **Engine** | 用于**管理多个站点**，一个 Service **最多只能有一个 Engine** |
| **Host** | 代表**一个站点**（虚拟主机），通过 `server.xml` 添加；一个 Host 下可以运行多个 Context，但实践中**单 JVM 处理能力有限，一般一个 Tomcat 实例只配置一个 Host、也只配置一个 Context** |
| **Context** | 代表**一个应用程序**（日常开发的一个 Web 应用）。最重要的功能是**管理它里面的 Servlet 实例，并为 Request 匹配正确的 Servlet**；**Servlet 实例在 Context 中是以 Wrapper 出现的** |
| **Wrapper** | **一个 Wrapper 负责管理一个 Servlet**，包括 Servlet 的装载、初始化、执行以及资源回收。**Wrapper 是最底层的容器，没有子容器** |

##### 15.1.3 Pipeline 与 Valve：责任链模式（p138）

**Container 中真正处理请求的是 `Valve`，一组 Valve 组成一个 `Pipeline`——这是典型的责任链模式**（请求处理过程中很多处理器依次处理，每个处理器只负责自己相应的部分，处理完成后交给下一个处理器，直至请求完全处理完成）。

类比：**整个责任链就像汽车的生产线，链上的每个处理器对应每个组装车间，每个车间只组装汽车的一部分**。

**BaseValve**：在每个 Container 的 Pipeline 中可以增加任意多个 Valve，处理请求的 Tomcat 线程会依次执行这些 Valve。每个 Pipeline 都有一个**特定的 Valve**（`StandEngineValve`、`StandHostValve`、`StandContextValve`、`StandWrapperValve`），**这些 Valve 在 Pipeline 中最后一个执行**，叫作 **BaseValve**。

> [!note] 考点
> 可以在 Tomcat 的 `server.xml` 中**自定义 Pipeline 中的 Valve**，但**上述四个 BaseValve 是不可删除的**。这些 **BaseValve 会负责调用子容器的 Pipeline，将请求传给子容器**，以保证处理逻辑能继续向下执行。

#### 15.2 tomcat-7.x-8.x-plugin 插件（p139）

##### 15.2.1 插件要做的四件事（p139）

Tomcat 一般作为**服务入口**接收 HTTP/HTTPS 请求，插件要做的事比较明确：

1. **在请求进入 Web 项目之前进行拦截**；
2. **检测当前请求是否处于一个 Trace 之中**（即是否携带了 `ContextCarrier`）。携带了则在创建 `TracingContext` 时**恢复上下文信息，保持 Trace 跨进程传递**；没携带则**开启一个全新的 TracingContext**；
3. **创建（或 restart）EntrySpan**；
4. **记录一些额外的信息**——请求相关的 Tags（请求的 URL、Method 信息等）、当前组件的类型（即 Tomcat）等。

##### 15.2.2 为什么拦截 StandardHostValve.invoke()（p139）

`Valve` 接口中定义的 **`invoke(Request request, Response response)`** 方法是每个 Valve 的核心逻辑（例如根据请求信息过滤、修改请求特殊字段、打印 access log 等）。**特殊功能的 Valve 实现是可插拔的，而标准 Valve 实现不可删除**。`StandardHostValve` 的 `invoke()` **只负责选择合适的 Context 继续处理请求**：

```java
public final void invoke(Request request, Response response){
    // 根据请求选择Context
    Context context = request.getContext();
    // 获取Context中第⼀个Valve，并调⽤其invoke()⽅法
    context.getPipeline().getFirst().invoke(request, response);
    Throwable t = (Throwable) request
         .getAttribute(RequestDispatcher.ERROR_EXCEPTION);
    if (response.isErrorReportRequired()) {
       if (t != null) { // 出现异常的话，会调⽤throwable()⽅法处理
           throwable(request, response, t);
        }
    }
}
```

> [!note] 结论
> **拦截 `StandardHostValve` 的 `invoke()` 方法即可满足前面 4 个需求**——它处在「已选好 Context、即将进入应用」的位置，是天然的入口切面。

##### 15.2.3 skywalking-plugin.def（p140）

```
tomcat-7.x/8.x=org.apache.skywalking.apm.plugin.tomcat78x.define.TomcatInstrumentation
tomcat-7.x/8.x=org.apache.skywalking.apm.plugin.tomcat78x.define.ApplicationDispatcherInstrumentation
```

这两个类都继承了 **`ClassInstanceMethodsEnhancePluginDefine`** 抽象类，同时**间接继承了 `ClassEnhancePluginDefine` 类**。

#### 15.3 ClassEnhancePluginDefine 的子类体系（p141）

`ClassEnhancePluginDefine` 抽象类**使用了模板方法模式**：只定义增强 static 静态方法、构造方法、实例方法（以及增加字段）的**流程**，具体增强哪些方法由子类实现。子类需要实现三个方法：

| 方法 | 作用 |
| --- | --- |
| **`getStaticMethodsInterceptPoints()`** | 指定增强**哪些类的哪些 static 静态方法** |
| **`getConstructorsInterceptPoints()`** | 指定增强**哪些类的哪些构造方法** |
| **`getInstanceMethodsInterceptPoints()`** | 指定增强**哪些类的哪些实例方法** |

**两种「只增强一半」的抽象子类**（这是实践中最常见的两种收窄方式）：

| 抽象子类 | 实现 | 效果 |
| --- | --- | --- |
| **`ClassInstanceMethodsEnhancePluginDefine`** | 只实现了 `getStaticMethodsInterceptPoints()`，且**为空实现** | 其所有子类**都不会增强 static 静态方法，只会增强构造方法或实例方法**（如即将介绍的 `TomcatInstrumentation`） |
| **`ClassStaticMethodsEnhancePluginDefine`** | 实现了 `getConstructorsInterceptPoints()` 和 `getInstanceMethodsInterceptPoints()`，且**两个方法都是空实现** | 其所有子类**都不会增强构造方法和实例方法，只会增强 static 静态方法**（如后面介绍的 `apm-toolkit-activation` 工具箱中的 `TraceContextActivation`） |

> [!note] 三种设计方式的取舍
> **`AbstractMysqlInstrumentation`**（第 10 讲）**同时实现了上述三个方法（且三个方法都是空实现）**，然后由子类根据具体情况覆盖。实践中可以比较 `AbstractMysqlInstrumentation` 与 `ClassInstanceMethodsEnhancePluginDefine` / `ClassStaticMethodsEnhancePluginDefine` 的设计方式，**根据实际情况折中选择**。

> [!question] 自测（第 15 讲）
> 1. Tomcat 中 Server / Service / Connector / Container 的关系？Connector 负责什么？
> 2. 四个子容器的父子关系与各自职责？哪个是最底层容器？
> 3. Pipeline 与 Valve 是什么关系？体现了什么设计模式？
> 4. 什么是 BaseValve？四个 BaseValve 能否删除？它们的作用？
> 5. tomcat 插件要做的四件事？
> 6. 为什么选择拦截 `StandardHostValve.invoke()`？
> 7. tomcat-7.x-8.x-plugin 的 def 文件里定义了哪两个插件类？它们继承谁？
> 8. `ClassEnhancePluginDefine` 的三个抽象方法？
> 9. `ClassInstanceMethodsEnhancePluginDefine` 与 `ClassStaticMethodsEnhancePluginDefine` 的区别？
> 10. `AbstractMysqlInstrumentation` 采用了哪种方式？三者如何取舍？

---

### 第 16 讲 Tomcat 插件原理精析，看 SkyWalking 如何增强这只 Cat（下）（p142）

#### 16.1 TomcatInstrumentation（p142）

分析 `TomcatInstrumentation` 这个插件类，重点关注四个问题：**拦截哪个类、拦截哪个方法、由谁进行增强、具体增强逻辑**。

```java
protected ClassMatch enhanceClass() { // 拦截Tomcat的StandardHostValve类
    return byName("org.apache.catalina.core.StandardHostValve");
}
```

`getConstructorsInterceptPoints()` **返回 null**（不拦截构造方法）；`getInstanceMethodsInterceptPoints()` 返回**两个**实例方法增强点，其中一个是拦截 `invoke()`：

```java
new InstanceMethodsInterceptPoint() {
    public ElementMatcher<MethodDescription> getMethodsMatcher() {
        return named("invoke"); // 拦截名为invoke的⽅法
    }
public String getMethodsInterceptor() {
    return "org.apache.skywalking.apm.plugin.tomcat78x
         .TomcatInvokeInterceptor"; // 拦截后的增强逻辑
}

public boolean isOverrideArgs() {
    return false; // 不修改invoke()⽅法的参数
}
}
```

`TomcatInvokeInterceptor` 实现了 **`InstanceMethodsAroundInterceptor`** 接口——`InstMethodsInter` 会在目标方法前后调用其 `beforeMethod()`、`handleMethodException()`、`afterMethod()`。

#### 16.2 beforeMethod() 支持的三种场景（p142）

| 场景 | 状态 | beforeMethod 行为 |
| --- | --- | --- |
| **① Tomcat 作为用户请求接入层** | 请求**没有与任何 Trace 关联**，不携带 ContextCarrier 请求头 | 创建**全新的 TracingContext 以及 EntrySpan** |
| **② tomcat 插件被嵌套在其他插件之后** | 请求经过其他插件时**已创建了 TracingContext 及 EntrySpan** | **无需创建 TracingContext**，只需**重新调用 EntrySpan 的 `start()`** |
| **③ Tomcat 作为下游系统被其他系统调用** | 请求已在上游关联 Trace，**跨进程 HTTP 调用携带 ContextCarrier 请求头** | **反序列化 ContextCarrier 并填充到全新的 TracingContext**，新建 EntrySpan 并调用 `start()` |

```java
public void beforeMethod(EnhancedInstance objInst, Method method,
      Object[] allArguments, Class<?>[] argumentsTypes,
           MethodInterceptResult result) throws Throwable {
    // invoke()⽅法的第⼀个参数就是HttpServletRequest对象
    HttpServletRequest request = (HttpServletRequest)allArguments[0];
    // 创建⼀个空的ContextCarrier对象
    ContextCarrier contextCarrier = new ContextCarrier();
    // 从Http请求头中反序列化ContextCarrier
    CarrierItem next = contextCarrier.items();
    while (next.hasNext()) {
        next = next.next();
        next.setHeadValue(request.getHeader(next.getHeadKey()));
    }
    // 获取当前线程绑定的TracingContext，如果未绑定则会创建新TracingContext并
    // 绑定，同时还会创建EntrySpan，如果已存在EntrySpan，则再次调⽤其start()⽅
    // 法 。这⾥的第⼀个参数是operationName(即EndpointName)，Tomcat的场景下
    // 就是请求的 URI。
    AbstractSpan span = ContextManager.createEntrySpan(
        request.getRequestURI(), contextCarrier);
    // 为EntrySpan添加Tags，记录请求的URL以及Method信息
    Tags.URL.set(span, request.getRequestURL().toString());
    Tags.HTTP.METHOD.set(span, request.getMethod());
    span.setComponent(ComponentsDefine.TOMCAT); // 设置component字段
    SpanLayer.asHttp(span); // 设置layer字段
}
```

> [!note] 考点串讲
> 这一段把前面多讲串起来了：`ContextManager.createEntrySpan(URI, carrier)`（第 14 讲）+ `Tags.URL` / `Tags.HTTP.METHOD`（第 12 讲 Tag）+ `ComponentsDefine.TOMCAT`（第 12 讲 setComponent）+ `SpanLayer.asHttp()`（第 12 讲 SpanLayer 枚举）。**operationName 在 Tomcat 场景下就是请求的 URI。**

#### 16.3 再探 ContextCarrier：CarrierItem 与多版本兼容（p145）

**疑问**：`TomcatInvokeInterceptor` 反序列化 ContextCarrier 的逻辑中**没有看到 `deserialize()` 调用**，而是看到了 **`CarrierItem`** 这个类。

**原因**：**SkyWalking 的 3.x 版本和 6.x 版本中 CarrierContext 的序列化格式略有区别（V1 版本和 V2 版本）**，通过 **`CarrierItem` 可以同时兼容两个版本的格式**。

- `ContextCarrier.items()` 会根据 **`ACTIVE_V2_HEADER`** 配置以及 **`ACTIVE_V1_HEADER`** 配置决定当前 Agent 支持哪个版本的格式（**也可以同时支持**）；同时支持 V1、V2 时会创建一个 **CarrierItem 链表**；
- `CarrierItem` 中有 **`headKey`** 和 **`headValue`** 两个核心字段：
  - **`headKey` 由 `agent.namespace` 和版本标记两部分构成**；
  - **`headValue` 是 ContextCarrier 按照相应版本格式序列化后得到的字符串**。

```java
public SW6CarrierItem(ContextCarrier carrier, CarrierItem next) {
super(HEADER_NAME, // headKey
// 按照V2版本序列化得到headValue
carrier.serialize(ContextCarrier.HeaderVersion.v2),
next); // 下⼀个CarrierItem节点
this.carrier = carrier; // 记录关联的ContextCarrier对象
}
```

> [!note] 考点
> **`CarrierItemHead` 只是链表的头节点，不携带任何有效信息。**

**发送侧**：拿到 CarrierItem 链表后，`CarrierItemHead` 把每个 CarrierItem 作为**附件信息添加到跨进程调用的请求中**（例如 HTTP 请求头）：**`headKey` 作为 HttpHeader 的 Key，`headValue` 作为 HttpHeader 的 Value**。

**接收侧**（以 tomcat 插件为例）：根据当前 Agent 支持的版本，从相应 HttpHeader 中按 headKey 取到序列化字符串并反序列化填充 ContextCarrier，所以才有：

```java
// 创建空的ContextCarrier对象
ContextCarrier contextCarrier = new ContextCarrier();
// 创建CarrierItem链表，因为ContextCarrier对象是空的，所以链表也是空的
CarrierItem next = contextCarrier.items();
while (next.hasNext()) {
next = next.next();
// 拿到HttpHeader的Value，即对应版本的ContextCarrier序列化字符串
next.setHeadValue(request.getHeader(next.getHeadKey()));
}
```

**`SW6CarrierItem.setHeaderValue()`** 中会调用 **`ContextCarrier.deserialize()`**，按 **V2 版本**格式解析并填充字段；`SW3CarrierItem.setHeaderValue()` 实现类似（V1）。

#### 16.4 afterMethod() 与 handleMethodException()（p146）

```java
public Object afterMethod(EnhancedInstance objInst, Method method,
Object[] allArguments, Class<?>[] argumentsTypes,
Object ret) throws Throwable {
// invoke()⽅法的第⼆个参数是 HttpServletResponse
HttpServletResponse response =
(HttpServletResponse)allArguments[1];
// 获取当前Span，因为TracingContext是栈的形式管理Span，当前Span即为
// beforeMethod()⽅法中创建的EntrySpan
AbstractSpan span = ContextManager.activeSpan();
if (response.getStatus() >= 400) {
// 如果响应码是4xx或是5xx，则表⽰Http响应异常，标记当前Span的
// errorOccurred字段，并记录⼀个Key为status_code的Tag
span.errorOccurred();
Tags.STATUS_CODE.set(span,
Integer.toString(response.getStatus()));
}
// 关闭当前EntrySpan，如果EntrySpan完全关闭，则整个Span栈为空，
// 所在的TraceSegment也将随之关闭，这些逻辑在前⾯已经详细介绍过了
ContextManager.stopSpan();
// 从RuntimeContext中清理FORWARD_REQUEST_FLAG信息，其含义后⾯再说
ContextManager.getRuntimeContext().remove(
Constants.FORWARD_REQUEST_FLAG);
return ret;
}
```

- **`handleMethodException()`**：`StandardHostValve.invoke()` 抛出异常时，在当前 Span 中**记录 Log 信息**，并通过 Span 的 **`errorOccurred`** 字段标记该请求处理异常。

> [!note] 考点
> **HTTP 4xx / 5xx 会被标记为异常**（`response.getStatus() >= 400`），并记录 **Key 为 `status_code` 的 Tag**。这是 SkyWalking 判定 HTTP 错误的硬规则。

#### 16.5 ApplicationDispatcherInstrumentation：forward / redirect（p147）

Servlet 中有 **forward（直接请求转发）** 和 **redirect（间接请求转发）** 两种跳转方式。

##### 16.5.1 redirect（p147）

- 也叫**重定向**，一般用于避免用户的非正常访问（例如未登录访问后台资源时重定向到登录页）；
- Servlet 中通过 `response.sendRedirect()` 告诉浏览器重定向：

```java
public void doGet(HttpServletRequest request,
HttpServletResponse response){
response.sendRedirect("跳转到的⽬标URL");
}
```

- **redirect 可以跳转到任意 URL，Servlet 1 和 Servlet 2 不一定在一个 Webapp 中**；
- Tomcat 中 `org.apache.catalina.connector.Response.sendRedirect()` 的实现把**响应状态码设置成 302（或 307）**，并设置 **`Location`** Header 指明跳转目标地址：

```java
public void sendRedirect(String location, int status) {
try {
String locationUri = ...; // 获取 redirectUrl
setStatus(status); // 状态码设置为302或是307
setHeader("Location", locationUri);
if (getContext().getSendRedirectBody()) { // 返回ResponseBody
...
}
} catch (IllegalArgumentException e) {
setStatus("404");
}
setSuspended(true); // Cause the response to be finished
}
```

##### 16.5.2 forward（p148）

- **Webapp 内部的跳转**，**对用户无感知**：跳转期间不返回响应，**用户浏览器 URL 地址栏也不会发生变化**；
- **forward 跳转无法跨越多个 Webapp**；

```java
public void doGet(HttpServletRequest request ,
HttpServletResponse response){
// 获取请求转发器对象，该转发器的指向通过getRequestDisPatcher()的参数设置
RequestDispatcher requestDispatcher =
request.getRequestDispatcher("Servler2的地址");
// 调⽤forward()⽅法，转发请求
requestDispatcher.forward(request,response);
}
```

**`RequestDispatcher`** 是 Java Servlet 规范规定的接口，**Tomcat 中由 `ApplicationDispatcher` 实现**。`forward()` 实现中会根据指定目标**创建一个新的 Request 请求并交给 Context 处理**。

##### 16.5.3 插件对 forward 的增强（p148）

`ApplicationDispatcherInstrumentation` 负责拦截 Tomcat 中 **`ApplicationDispatcher` 的全部构造方法以及其 `forward()` 方法**，增强逻辑位于 **`ForwardInterceptor`**。

**① 构造方法增强**：`onConstruct()` 把跳转的目标地址记录到增强字段（`_$EnhancedClassField_ws`）：

```java
public void onConstruct(EnhancedInstance objInst,
Object[] allArguments) {
// ApplicationDispatcher构造⽅法的第⼆个参数为跳转的⽬标地址，下图所⽰
objInst.setSkyWalkingDynamicField(allArguments[1]);
}
```

**② `forward()` 增强**：在 `beforeMethod()` 中把跳转 URL 作为 **Log** 记录到当前 Span，同时在 `RuntimeContext` 中记录 forward 跳转标记：

```java
public void beforeMethod(EnhancedInstance objInst, Method method,
Object[] allArguments, Class<?>[] argumentsTypes,
MethodInterceptResult result) throws Throwable {
AbstractSpan abstractTracingSpan =
ContextManager.activeSpan();
Map<String, String> eventMap = new HashMap<String, String>();
eventMap.put("forward-url",
objInst.getSkyWalkingDynamicField() == null ? "" :
String.valueOf(objInst.getSkyWalkingDynamicField()));
// 通过Log的⽅式记录将跳转URL
abstractTracingSpan.log(System.currentTimeMillis(), eventMap);
ContextManager.getRuntimeContext() // 记录forward标记哦
.put(Constants.FORWARD_REQUEST_FLAG, true);
}
```

> [!note] 为什么用 RuntimeContext 记标记
> `FORWARD_REQUEST_FLAG` 存在 **`RuntimeContext`**（第 14 讲的 `RUNTIME_CONTEXT`，底层 `ConcurrentHashMap`）里，供**同线程后续插件**判断「当前请求经历过 forward」；在 `afterMethod()` 里被 `remove` 清理。**这是插件之间在同一线程内传递状态的手段之一**，与 `EnhancedInstance` 的字段（实例级）互补。

#### 16.6 本讲总结（p149）

**第 1 部分**介绍了 Tomcat 整体架构：Tomcat 接收到用户请求时，**首先由 Connector 将请求转换成 Request 对象，然后调用容器的 Pipeline 处理该 Request**；Pipeline 由**多个自定义 Valve 与标准 Valve** 构成，**先调用自定义 Valve，最后由标准 Valve 调用子容器**——典型的责任链模式。**当请求经过所有 Pipeline-Valve 处理之后，Tomcat 会把返回结果交给 Connector，Connector 通过底层 Socket 连接将响应结果返回给用户。**

**第 2 部分**深入介绍了 tomcat-7.x-8.x-plugin 对 `StandardHostValve.invoke()` 的增强、以及 **`ContextCarrier` 同时支持多个序列化版本的实现原理**（`CarrierItem` 链表 + `ACTIVE_V1_HEADER`/`ACTIVE_V2_HEADER`）；最后介绍了 **forward / redirect 跳转原理**以及插件对 forward 的处理。

> [!question] 自测（第 16 讲）
> 1. `TomcatInstrumentation` 拦截哪个类、哪个方法、委托给哪个 Interceptor？`isOverrideArgs()` 是什么？
> 2. `beforeMethod()` 需要兼容哪三种场景？各自行为？
> 3. Tomcat 场景下 operationName 是什么？设置了哪些 Tag、component、layer？
> 4. 为什么要用 `CarrierItem` 而不是直接 `deserialize()`？V1/V2 由哪两个配置控制？
> 5. `CarrierItem` 的 headKey 由什么构成？`CarrierItemHead` 有什么特殊之处？
> 6. 哪个方法里真正调用了 `ContextCarrier.deserialize()`？
> 7. `afterMethod()` 如何判定 HTTP 异常？记录哪个 Tag？为什么要 remove `FORWARD_REQUEST_FLAG`？
> 8. `handleMethodException()` 做了什么？
> 9. redirect 与 forward 的区别（状态码、是否跨 Webapp、URL 是否变化）？
> 10. `ForwardInterceptor` 对构造方法和 `forward()` 各增强了什么？

---

### 第 17 讲 Dubbo 插件核心剖析，Trace 是这样跨服务传播的（p151）

#### 17.1 Dubbo 架构剖析（p151）

Dubbo 是 Alibaba 开源的分布式服务框架。demo-webapp 就是通过 Dubbo 远程调用 demo-provider 的 `HelloService` 服务的。

**运行流程五步**（结合 demo 示例）：

1. **demo-provider**（Dubbo **Provider**）所在 Container 启动、初始化服务，Dubbo 框架把**暴露的服务地址注册到注册中心**（Registry，即示例中的 **Zookeeper**）；
2. **demo-webapp**（Dubbo **Consumer**）启动后，在注册中心**订阅关注的服务地址**；
3. 注册中心收到订阅后，把 **Provider 地址列表发送给 Consumer**，同时与 Consumer 维持**长连接**；**Provider 地址列表变化时，注册中心会实时推送变更**；
4. Consumer 拿到地址列表后，根据**负载均衡**方式选一个 Provider，建立网络连接并**发起 RPC 请求**；
5. 运行过程中可以把**调用时长、调用次数等监控信息定时发送到监控中心（Monitor）**——**Monitor 在上述架构中不是必须存在的**。

**Dubbo 分层特点**：**Dubbo 最大的特点是按照分层的方式进行架构，这种方式可以使各个层之间的耦合降到最低**。从服务模型角度看，Dubbo 采用的是非常简单的模型：**要么是提供方提供服务，要么是消费者消费服务**，由此抽象出 **Provider** 和 **Consumer** 两个角色。

##### 17.1.1 Dubbo 10 层架构（p152）

| 层 | 核心功能 |
| --- | --- |
| **服务接口层（Service）** | 与实际业务逻辑相关，根据 Provider 和 Consumer 的具体业务设计接口和实现。demo 中接口对应 `HelloService`，实现对应 `DefaultHelloService` |
| **配置层（Config）** | 对外配置接口，以 **`ServiceConfig`** 和 **`ReferenceConfig`** 为中心。demo-webapp 的 `@Reference` 注解依赖 `ReferenceConfig`；demo-provider 通过 application.yml 暴露接口依赖 `ServiceConfig` |
| **服务代理层（Proxy）** | 生成服务的**客户端 Stub 和服务器端 Skeleton**，屏蔽下层网络操作细节，使上层可以像调用本地方法一样远程调用 |
| **服务注册层（Registry）** | 封装服务地址的**注册与发现**，以服务 URL 为中心，扩展接口为 `RegistryFactory`、`Registry`、`RegistryService` |
| **集群层（Cluster）** | 主要用于 **Consumer 侧**：封装多个负载均衡并桥接注册中心，以 `Invoker` 为中心，扩展接口为 `Cluster`、`Directory`、`Router`、`LoadBalance`。**把多个服务提供方组合为一个服务提供方，对 Consumer 透明**（Consumer 感觉自己只与一个 Provider 交互） |
| **监控层（Monitor）** | 统计 RPC 调用次数和调用时间。**Dubbo 收发请求都会经过 Monitor 这一层，所以 Monitor 是 SkyWalking Dubbo 插件要关注的重点** |
| **远程调用层（Protocol）** | 对 RPC 调用的封装，封装底层协议（Dubbo 协议、HTTP、Thrift、RMI 等）。**在 RPC 层面上 Protocol 层是核心层，只要有 Protocol + Invoker + Exporter 就可以完成非透明的 RPC 调用** |
| **信息交换层（Exchange）** | 封装请求-响应模式，完成**同步与异步之间的转换** |
| **网络传输层（Transport）** | 把底层网络库（netty、mina 等）**抽象为统一接口** |
| **数据序列化层（Serialize）** | 可复用的工具，扩展接口为 `Serialization`、`ObjectInput`、`ObjectOutput`、`ThreadPool` |

##### 17.1.2 一次请求串起 10 层（p153）

**Consumer 侧**：请求通过 **Proxy 代理**发出 → 在 **Invoker** 处有 **Cluster、Registry** 两层参与（根据 Provider 地址列表与负载均衡算法选一个 Provider）→ 经过 **Filter**（可做限流、监控，甚至直接创建 Mock 响应返回上层）→ Invoker 选择合适的协议和序列化方式 → 通过 **Client**（封装 Netty 等网络库）把请求发出。

**Provider 侧**：底层 **Server**（同样依赖 Netty 等）完成请求接收（包括**反序列化、分配处理线程**）→ 在 **Exporter** 处选择合适的协议解析 → 经过 **Filter** 过滤 → 交给 **Invoker** → 最终到达业务逻辑实现（Implement）。

#### 17.2 Dubbo Filter（p154）

很多框架和组件都有与 Filter 类似的概念——**Java Servlet 编程中的 Filter、上一讲 Tomcat 中的 Valve 都是类似概念**。Dubbo 官方对 Filter 做了很多原生支持：

| Filter | 功能 |
| --- | --- |
| `AccessLogFilter` | 打印访问日志 |
| `ActiveLimitFilter` / `ExecuteLimitFilter` / `TpsLimitFilter` | 限流 |
| **`MonitorFilter`** | **监控功能** |
| `ExceptionFilter` | 异常处理 |

**Filter 是 Dubbo 用来实现功能扩展的重要机制**——可以通过添加自定义 Filter 增强或改变 Dubbo 的行为。

##### 17.2.1 buildInvokerChain()：把 Filter 串成链（p154）

```java
private static <T> Invoker<T> buildInvokerChain(final Invoker<T>
        invoker, String key, String group) {
    Invoker<T> last = invoker;  // 最开始的last是指向invoker参数
    // 通过SPI⽅式加载Filter
    List<Filter> filters = ExtensionLoader
           .getExtensionLoader(Filter.class)
             .getActivateExtension(invoker.getUrl(), key, group);
    // 遍历filters集合，将Filter封装成Invoker并串联成⼀个Filter链表
    for (int i = filters.size() - 1; i >= 0; i--) {
        final Filter filter = filters.get(i);
        final Invoker<T> next = last;
        last = new Invoker<T>() {
            @Override
            public Result invoke(Invocation invocation) {
                // 执⾏当前Filter的逻辑，在Filter中会调⽤下⼀个
                // Invoker.invoke()⽅法，触发下⼀个 Filter
                return filter.invoke(next, invocation);
            }
            // 其他⽅法的实现都委托给了invoker参数(略)
        };
    }
    return last;
}
```

> [!note] 两点注意
> 1. **加载 Filter 用的是 Dubbo 自己的 SPI（`ExtensionLoader`，第 06 讲介绍过）**，不是 JDK 的 `ServiceLoader`；
> 2. **循环是倒序的**（`i = size-1 → 0`），这样最终 `last` 指向的是**第一个 Filter**，保证执行顺序与配置顺序一致。

**`getActivateExtension()` 中间还做了三件事**：① **根据 Filter 上注解标注的 group 值确定它工作在 Consumer 端还是 Provider 端**；② **根据用户配置开启或关闭某些特定 Filter**；③ **结合 Filter 默认优先级以及用户配置的优先级进行排序**。

##### 17.2.2 MonitorFilter（p155）

`MonitorFilter.invoke()` 记录**并发线程数、请求耗时以及请求结果**：

```java
public Result invoke(Invoker<?> invoker, Invocation invocation) {
    RpcContext context = RpcContext.getContext();
    String remoteHost = context.getRemoteHost();
    long start = System.currentTimeMillis(); // 记录请求的起始时间
    getConcurrent(invoker, invocation).incrementAndGet();//增加当前并发数
    try {
        Result result = invoker.invoke(invocation); // 执⾏后续Filter
        // 收集监控信息
        collect(invoker, invocation, result, remoteHost,
            start, false);
        return result;
    } catch (RpcException e) {
        collect(invoker, invocation, null, remoteHost, start, true);
        throw e;
    } finally { // 减少当前并发数
        getConcurrent(invoker, invocation).decrementAndGet();
    }
}
```

```java
private void collect(Invoker<?> invoker, Invocation invocation,
        Result result, String remoteHost, long start, boolean error) {
    URL monitorUrl = invoker.getUrl()
        .getUrlParameter(Constants.MONITOR_KEY);
    Monitor monitor = monitorFactory.getMonitor(monitorUrl);
    // 将请求的耗时时⻓、当前并发线程数以及请求结果等信息拼接到URL中
    URL statisticsURL = createStatisticsUrl(invoker, invocation,
        result, remoteHost, start, error);
    monitor.collect(statisticsURL); // 在DubboMonitor中缓存该URL
}
```

**`DubboMonitor.collect()`**：从 URL 中提取监控信息，缓存到底层 Map（**`statisticsMap` 字段**）；**缓存前会对相同 URL 的监控数据进行合并**；另外会启动定时任务**定时发送 `statisticsMap` 中缓存的监控数据**（发送时同样整理成 URL 地址）。

#### 17.3 SkyWalking Dubbo 插件（p156）

在 **`apm-dubbo-2.7.x-plugin`** 插件中，`skywalking-plugin.def` 定义的类是 **`DubboInstrumentation`**，它继承了 **`ClassInstanceMethodsEnhancePluginDefine`**，**拦截的是 `MonitorFilter.invoke()` 方法**。

> [!note] 为什么拦截 MonitorFilter
> 正因为 **Dubbo 收发请求都会经过 Monitor 层**（见 17.1.1），`MonitorFilter` 成为 Consumer 与 Provider **双向共用的一个切面**——一个插件即可同时覆盖两端。

**增强逻辑在 `DubboInterceptor` 中，`beforeMethod()` 会判断当前处于 Consumer 端还是 Provider 端**：

- **Consumer 端**：把当前 `TracingContext` 上下文**序列化成 ContextCarrier 字符串并填充到 `RpcContext`**（随后随 Dubbo 请求一起发出），**创建 ExitSpan**；
- **Provider 端**：从请求中**反序列化 ContextCarrier 字符串并填充当前 TracingContext**，**创建 EntrySpan**。

```java
public void beforeMethod(EnhancedInstance objInst, Method method,
       Object[] allArguments, Class<?>[] argumentsTypes,
            MethodInterceptResult result) throws Throwable {
    Invoker invoker = (Invoker)allArguments[0]; // invoke()⽅法的两个参数
    Invocation invocation = (Invocation)allArguments[1];
    // RpcConterxt是Dubbo⽤来记录请求上下⽂信息的对象
    RpcContext rpcContext = RpcContext.getContext();
    // 检测当前服务是Consumer端还是Provider端
    boolean isConsumer = rpcContext.isConsumerSide();
    URL requestURL = invoker.getUrl();
    AbstractSpan span;
    final String host = requestURL.getHost();
    final int port = requestURL.getPort();
    if (isConsumer) { // 检测是否为 Consumer
        final ContextCarrier contextCarrier = new ContextCarrier();
        // 如果当前是Consumer侧，则需要创建ExitSpan对象，其中EndpointName是
        // 由请求URL地址、服务名以及⽅法名拼接⽽成的
        span = ContextManager.createExitSpan(
            generateOperationName(requestURL, invocation),
               contextCarrier, host + ":" + port);
        // 创建CarrierItem链表，其中会根据当前Agent⽀持的版本号对
        // ContextCarrier进⾏序列化，该过程在前文已经详细介绍过了
        CarrierItem next = contextCarrier.items();
        while (next.hasNext()) {
            next = next.next();
            // 将ContextCarrier字符串填充到RpcContext中，后续会随Dubbo请求⼀
            // 起发出
            rpcContext.getAttachments().put(next.getHeadKey(),
                 next.getHeadValue());
        }
    } else { // 如果当前是Provider侧，则尝试从
        ContextCarrier contextCarrier = new ContextCarrier();
        CarrierItem next = contextCarrier.items();// 创建CarrierItem链表
        while (next.hasNext()) {
            next = next.next();
            // 从RpcContext中获取ContextCarrier字符串反序列化，并填充当前上
            // ⾯创建的空⽩ContextCarrier对象
            next.setHeadValue(rpcContext
                  .getAttachment(next.getHeadKey()));
        }
        // 创建 EntrySpan，这个过程在前⾯分析Tomcat插件的时候，详细分析过了
        span = ContextManager.createEntrySpan(generateOperationName(
            requestURL, invocation), contextCarrier);
    }
    // 设置Tags
    Tags.URL.set(span, generateRequestURL(requestURL, invocation));
    span.setComponent(ComponentsDefine.DUBBO);// 设置 component
    SpanLayer.asRPCFramework(span); // 设置 SpanLayer
}
```

**`afterMethod()`**：检查请求结果是否有异常，有异常则**通过 Log 把异常堆栈信息记录到当前 Span**，并设置异常标志（`errorOccurred = true`）；`handleMethodException()` 同样处理异常；最后调用 **`ContextManager.stopSpan()`** 关闭当前 Span（即 `beforeMethod()` 创建的 EntrySpan 或 ExitSpan）。

> [!note] 考点串讲：跨进程传播的完整闭环
> | 环节 | Consumer（Client） | Provider（Server） |
> | --- | --- | --- |
> | Span 类型 | **ExitSpan** | **EntrySpan** |
> | ContextCarrier 操作 | **`items()` → 逐个 `getHeadValue()` 写入 `rpcContext.getAttachments()`**（序列化） | **`items()` → `setHeadValue(rpcContext.getAttachment(headKey))`**（反序列化） |
> | operationName | `generateOperationName(URL, invocation)` = **请求 URL + 服务名 + 方法名** | 同左 |
> | 载体 | **RpcContext 的 attachments** | 同左 |
> | component / layer | `ComponentsDefine.DUBBO` / `SpanLayer.asRPCFramework` | 同左 |

#### 17.4 本讲总结（p158）

本课时结合 demo 示例介绍了 **Dubbo 远程调用的基本运行原理**，进一步介绍了 **Dubbo 的 10 层结构**；之后重点介绍了 **Dubbo 中 Filter 的工作原理以及 `MonitorFilter` 的相关实现**；最后结合上述基础知识分析了 **SkyWalking Dubbo 插件的核心原理及实现**。

> [!question] 自测（第 17 讲）
> 1. Dubbo 运行流程的五个步骤？Monitor 是否必须？
> 2. Dubbo 10 层分别是什么？代理层、集群层、监控层、远程调用层各自职责？
> 3. 只要有哪三个东西就能完成非透明的 RPC 调用？
> 4. Consumer 侧一次请求依次经过哪些层？Provider 侧呢？
> 5. Dubbo 原生提供了哪些 Filter？Filter 的作用？
> 6. `buildInvokerChain()` 用什么加载 Filter？为什么倒序遍历？
> 7. `getActivateExtension()` 除了加载还做了哪三件事？
> 8. `MonitorFilter.invoke()` 记录了什么？`DubboMonitor` 缓存在哪个字段、发送前做什么合并？
> 9. SkyWalking Dubbo 插件拦截哪个类的哪个方法？为什么选它？
> 10. Consumer 端与 Provider 端分别创建什么 Span？ContextCarrier 如何写入/读出 RpcContext？
> 11. Dubbo 插件设置的 component 与 SpanLayer 分别是什么？operationName 由什么拼成？
> 12. `afterMethod()` 如何处理异常、最后调用什么？

---

### 第 18 讲 带你揭开 toolkit-activation 工具箱的秘密（p159）

> [!tip] 本讲定位
> 前两讲讲了 Tomcat、Dubbo 插件——它们解决的是**开源组件**的 Trace 采集。但有些场景还需要**收集关键业务逻辑的 Trace 数据**。用「开发新插件」的方式成本非常高：**业务代码重构时（方法名或类名改变），插件也要随之修改、发布 jar 包，非常麻烦**。本讲讲 SkyWalking 给出的解法：**`@Trace` 注解 + toolkit 工具箱**。

#### 18.1 toolkit-trace 插件（p159）

##### 18.1.1 @Trace 注解的使用（p159）

只要把 **`@Trace`** 注解添加到需要监控的业务方法上，即可收集该方法的 Trace 数据。

**① 定义 Service**（需要引入 `apm-toolkit-trace` 依赖）：

```java
@Service // Spring的@Service注解
public class DemoService {
    // 添加@Trace注解，使⽤该注解需要引入apm-toolkit-trace依赖，
    // 在搭建demo-webapp项⽬时已经介绍过了，pom文件不再展⽰
    @Trace(operationName = "default-trace-method")
    public void traceMethod() throws Exception {
        Thread.sleep(1000);
        ActiveSpan.tag("trace-method",
             String.valueOf(System.currentTimeMillis()));
        ActiveSpan.info("traceMethod info Message");
        System.out.println(TraceContext.traceId()); // 打印Trace ID
    }
}
```

**② 在 Controller 中调用**：在 `HelloWorldController` 中注入 `DemoService`，在 `/hello/{words}` 接口中调用 `traceMethod()`。

访问 `localhost:8000/hello/xxx` 等待片刻，即可在 Rocketbot 中看到相应的 **Span 数据**；点击该 Span 可以看到具体的 **Tag 信息以及 Log 信息**。

#### 18.2 深入工具类原理（p161）

跳转到 **`apm-toolkit-trace`** 模块，其中有所用到的 `@Trace` 注解以及 **`ActiveSpan`、`TraceContext`** 工具类。**打开这两个工具类会发现——全部是空实现**。

> [!note] 关键机制（呼应第 08 讲）
> **`apm-application-toolkit` 模块类似于暴露 API 定义，对应的处理逻辑在 `apm-sniffer/apm-toolkit-activation` 模块中实现。** 用户代码只依赖空壳工具类，真正的逻辑由 Agent 增强进去——**这就是「无侵入」在 API 层的体现**。

**`apm-toolkit-trace-activation` 模块的 `skywalking-plugin.def` 中定义了四个 `ClassEnhancePluginDefine` 实现类**：

| Activation | 作用 |
| --- | --- |
| **`ActiveSpanActivation`** | 拦截 `ActiveSpan` 类中的 static 静态方法 |
| **`TraceAnnotationActivation`** | 拦截**所有被 `@Trace` 注解标记的方法所在的类** |
| **`TraceContextActivation`** | 拦截 `TraceContext.traceId()` 这个 static 静态方法 |
| **`CallableOrRunnableActivation`** | 拦截被 `@TraceCrossThread` 注解标记的类（跨线程传播） |

##### 18.2.1 TraceAnnotationActivation（p162）

```java
static ClassMatch byMethodAnnotationMatch(String[] annotations){
    return new MethodAnnotationMatch(annotations);
}
```

**`MethodAnnotationMatch` 判断一个类是否符合条件时，会遍历类中的全部方法，只要发现一个被 `@Trace` 注解标记的方法，则该类符合拦截条件。**

增强逻辑在 **`TraceAnnotationMethodInterceptor`**：
- **`beforeMethod()`**：调用 **`ContextManager.createLocalSpan()`** 创建 **LocalSpan**（**EndpointName 优先从注解配置中获取**）；
- **`afterMethod()`**：关闭该 LocalSpan；
- **`handleMethodException()`**：把异常堆栈作为 **Log** 记录在该 LocalSpan 中。

> [!note] 与第 12 讲呼应
> `@Trace` 创建的是 **LocalSpan**——它直接继承 `AbstractTracingSpan`，**不能多次 start/end**，正好匹配「一个业务方法一个 Span」的语义。

##### 18.2.2 TraceContextActivation（p162）

拦截 **`TraceContext.traceId()`** 这个 static 静态方法，增强逻辑在 `TraceContextInterceptor`：其 **`afterMethod()`** 调用 **`ContextManager.getGlobalTraceId()`** 获取当前线程绑定的 Trace ID，并**替换 `TraceContext.traceId()` 方法返回的空字符串**。

> [!note] 为什么用 afterMethod 而不是 beforeMethod
> 目标方法本身返回空字符串，**在 `afterMethod()` 里用真实 Trace ID 替换返回值**——这是「空壳 API + Agent 返回值替换」的经典套路。

##### 18.2.3 ActiveSpanActivation（p162）

拦截 `ActiveSpan` 类中的 static 静态方法并交给不同的 Interceptor 增强。

以 **`tag()`** 方法为例：**`ActiveSpanTagInterceptor.beforeMethod()`** 会获取 **`activeSpanStack` 栈顶的 Span 对象**，调用其 `tag()` 方法记录 Tag 信息；**其他 `ActiveSpan*Interceptor` 会通过 `Span.log()` 方法记录 Log**。

#### 18.3 跨线程传播（p163）

前面的课时已详细介绍 **Trace 信息跨进程传播**，这里看**跨线程传播**场景。在 `HelloWorldController` 中启动一个线程池，改造 `DemoService` 的调用方式：

```java
@RestController
@RequestMapping("/")
public class HelloWorldController {
    // 启动⼀个单线程的线程池
    private ExecutorService executorService =
            Executors.newSingleThreadScheduledExecutor();
    @Autowired
    private DemoService demoService;

    @GetMapping("/hello/{words}")
    public String hello(@PathVariable("words") String words){
        ... // 省略其他调⽤
        executorService.submit( // 省略try/catch代码块
            // 使⽤RunnableWrapper对Runnable进⾏包装，实现Trace跨线程传播
            RunnableWrapper.of(() -> demoService.traceMethod())
        );
        ...
    }
}
```

此时再访问 `http://localhost:8000/hello/xxx`，稍等片刻会在 Rocketbot 上看到**分叉的 Trace**，**下面那条 Trace 分支就是通过跨线程传播过去的**。

> [!info] 建议复习原书图表：第 163 页 - 跨线程传播的 Trace 分叉图
> 核心结论：跨线程传播会产生**分叉的 Trace 结构**（主线程一段 + 工作线程一段），而不是把子线程的 Span 直接并进主线程。**除了 `RunnableWrapper`，还可以用 `CallableWrapper` 包装 `Callable`** 实现跨线程传播。

##### 18.3.1 CallableOrRunnableActivation 的实现（p164）

`toolkit-trace-activation` 中的 `CallableOrRunnableActivation` **会拦截被 `@TraceCrossThread` 注解标记的类**（`RunnableWrapper` 和 `CallableWrapper` **都标注了 `@TraceCrossThread` 注解**）。

**① 构造方法增强**（`CallableOrRunnableConstructInterceptor`）：调用 **`capture()`** 把当前 TracingContext 的核心信息填充到 **`ContextSnapshot`**，记录到 **`_$EnhancedClassField_ws`** 字段中：

```java
public void onConstruct(EnhancedInstance objInst,
       Object[] allArguments) {
    if (ContextManager.isActive()) {
        objInst.setSkyWalkingDynamicField(ContextManager.capture());
    }
}
```

> [!note] 此时的 Runnable（或 Callable）对象就携带了当前线程关联的 Trace 信息。

**② `run()` / `callable()` 方法增强**（`CallableOrRunnableInvokeInterceptor`）：`before()` 会创建 LocalSpan（**线程池中的工作线程没有关联 TracingContext 也会新创建**），之后从 `_$EnhancedClassField_ws` 字段取出 `ContextSnapshot`，把上游线程的数据恢复到新建的 TracingContext 中：

```java
public void beforeMethod(EnhancedInstance objInst, Method method,
        Object[] allArguments, Class<?>[] argumentsTypes,
            MethodInterceptResult result) throws Throwable {
    // 该调⽤中会先创建TracingContext，然后创建LocalSpan
    ContextManager.createLocalSpan("Thread/" +
         objInst.getClass().getName() + "/" + method.getName());
    ContextSnapshot cachedObjects =
        (ContextSnapshot)objInst.getSkyWalkingDynamicField();
    if (cachedObjects != null) { // 恢复Trace信息
        ContextManager.continued(cachedObjects);
    }
}
```

**③ `afterMethod()`**：关闭前置增强逻辑中创建的 LocalSpan；**同时为防止内存泄漏，会清空 `_$EnhancedClassField_ws` 字段**。

> [!note] 完整闭环（呼应第 13 讲）
> **主线程 `capture()` → 存进增强字段 → 子线程 `createLocalSpan()` → `continued(snapshot)` 恢复 → 结束 `stopSpan()` + 清空字段。** 这就是第 13 讲 `capture()` / `continued()` 的实战场景，载体是 `_$EnhancedClassField_ws` 这个增强字段（第 10 讲）。

#### 18.4 Trace ID 与日志（p165）

**动机**：定位问题时需要把某个请求的 **Trace 监控与相关日志结合起来分析**——毕竟 **Trace 携带 Log 有限，不会携带请求整个生命周期中全部的日志**。为了方便关联，**一般会在日志开头的固定位置打印 Trace ID**。

`application-toolkit` 工具箱目前支持 **logback、log4j-1.x、log4j-2.x** 三个日志框架。

##### 18.4.1 logback 集成步骤（p165）

**① 引入依赖**：

```xml
<dependency>
    <groupId>org.apache.skywalking</groupId>
    <artifactId>apm-toolkit-logback-1.x</artifactId>
    <version>6.2.0</version>
</dependency>
```

**② 在 resource 目录下添加 `logback.xml`**，指定日志输出格式。两个注意点：
- 使用的 **layout 为 `TraceIdPatternLogbackLayout`**（位于 `apm-toolkit-logback-1.x.jar` 中）；
- **pattern 配置中添加 `[%tid]` 占位符**。

**③ 业务代码打日志**：

```java
private static final Logger LOGGER =
       LoggerFactory.getLogger(HelloWorldController.class);
@GetMapping("/hello/{words}") public String hello(@PathVariable("words") String words) LOGGER.info("this is
an info log,{}", words); ... // 省略其他代码 }
```

重启后访问即可在控制台看到带 TID 的输出。

##### 18.4.2 Logback 核心概念（p166）

**三个模块**：

| 模块 | 说明 |
| --- | --- |
| **logback-core** | 整个 logback 的**核心基础** |
| **logback-classic** | 在 core 上的扩展，**实现了 SLF4J API** |
| **logback-access** | 主要用于与 **Servlet 容器**集成，实现记录 **access-log** 的功能 |

**三个核心类**：**`Logger`、`Appender`、`Layout`**。

**Logger**：
- 主要用来接收要输出的日志内容；**每个 Logger 实例都有名字，Logger 的继承关系与其名称的层级关系保持一致**（例：`com` → `com.xxx` → `com.xxx.Main`）；
- **名为 `"ROOT"` 的 Logger 是顶层 Logger，它是所有其他 Logger 实例的祖先**；
- 每个 Logger 都有 Level，未明确指定则**沿用上层 Logger 的 Level**。常用级别优先级：

```
TRACE < DEBUG < INFO < WARN < ERROR
```

- **只有日志请求的 Level ≥ Logger 实例的 Level 时，该日志请求才有效**（例：Logger 级别 INFO，调 `error()` 可输出，调 `debug()` 不输出）；
- **Level 为 `OFF` 时任何请求都无效；为 `ALL` 时任何请求都有效**。

**获取 Logger 的底层过程**：`LoggerFactory.getLogger(Xxx.class)` 会查找 **`LoggerContext` 维护的缓存 `loggerCache`（`Map<String, Logger>`，Key 是 Logger 名字）**——存在直接返回，否则创建并缓存。**同名 Logger 全局只有一个实例**；新建时**会同时把 loggerCache 中不存在的父 Logger 实例都创建好**。

**Appender**：对**日志输出目的地**的抽象（`ConsoleAppender` 打印到控制台，`FileAppender` / `RollingFileAppender` 输出到文件，甚至可以输出到 MySQL）。**一个 Logger 上可以绑定多个 Appender**，有效日志请求会被发送到所有绑定的 Appender；**Logger 上的 Appender 绑定还可以继承自上层 Logger**。

**Layout 与 Encoder**：
- **老版本 Logback**：Appender 通过 **Layout** 把日志事件转换成字符串，输出到 `java.io.Writer`；
- **新版本 Logback**：Appender 不再直接使用 Layout，而是使用 **Encoder** 实现日志事件到**字节数组**的转换，并输出到 Appender 维护的 Outputstream；
- **最常用的 Encoder 是 `PatternLayoutEncoder`**，它底层仍依赖 Layout：

```java
public byte[] encode(E event) {
    String txt = layout.doLayout(event); // 依赖Layout将⽇志事件转换字符串
    return convertToBytes(txt); // 将字符串转换成字节数组
}
```

**Pattern → Converter**：`PatternLayoutBase` 初始化时解析 pattern 字符串并创建相应 **Converter**，**每个占位符对应一个 Converter**：

```java
public void start() {
    // 解析pattern字符串
    Parser<E> p = new Parser<E>(pattern);
    Node t = p.parse();
    // 根据解析后的pattern创建Converter链表
    this.head = p.compile(t, getEffectiveConverterMap());
    ... ... // 省略其他代码
}
```

```java
static {
    // DateConverter处理pattern字符串中的"%d"或是"%date"占位符
    defaultConverterMap.put("d", DateConverter.class.getName());
    defaultConverterMap.put("date", DateConverter.class.getName());
    // ThreadConverter处理pattern字符串中的"%t"或是"%thread"占位符
    defaultConverterMap.put("t", ThreadConverter.class.getName());
    defaultConverterMap.put("thread",
         ThreadConverter.class.getName());
    // MessageConverter处理"%m"、"%msg"、"message"占位符
    defaultConverterMap.put("m", MessageConverter.class.getName());
    defaultConverterMap.put("msg", MessageConverter.class.getName());
    defaultConverterMap.put("message",
         MessageConverter.class.getName());
    // 省略其他占位符对应的Converter
}
```

```java
public String convert(ILoggingEvent le) {
    long timestamp = le.getTimeStamp(); // 获取⽇志事件
    return cachingDateFormatter.format(timestamp); // 格式化
}
public String convert(ILoggingEvent event) {
    return event.getFormattedMessage();
}
```

##### 18.4.3 toolkit-logback-1.x 的实现（p169）

demo 中使用的 Encoder 是 **`LayoutWrappingEncoder`**，指定的 Layout 是 SkyWalking 提供的自定义 Layout —— **`TraceIdPatternLogbackLayout`**，它**继承了 `PatternLayout` 并向 `defaultConverterMap` 中注册了 `%tid` 占位符对应的 Converter**：

```java
public class TraceIdPatternLogbackLayout extends PatternLayout {
    static {
        defaultConverterMap.put("tid",
             LogbackPatternConverter.class.getName());
    }
}
```

**注意：`LogbackPatternConverter` 中的 `convert()` 方法实现直接返回了 `"TID: N/A"`**（这又是一个空壳 API）。

真正的逻辑在 **`apm-toolkit-logback-1.x-activation`** 模块：def 文件中指定的 **`LogbackPatternConverterActivation`** 拦截 `LogbackPatternConverter` 的 `convert()` 方法，由 **`PrintTraceIdInterceptor`** 增强。其 **`afterMethod()`** 用当前 Trace ID 替换 `"TID: N/A"` 返回值：

```java
public Object afterMethod(EnhancedInstance objInst, Method method,
    Object[] allArguments, Class<?>[] argumentsTypes, Object ret) {
    return "TID:" + ContextManager.getGlobalTraceId(); // 获取 Trace ID
}
```

#### 18.5 本讲总结（p169）

本讲重点介绍了 SkyWalking 中 **application-toolkit 工具箱的核心原理**：
1. **`toolkit-trace` 模块中 `@Trace` 注解、`TraceContext` 以及 `ActiveSpan` 工具类的使用方式与核心实现**；
2. 通过示例介绍了 **SkyWalking 与 Logback 日志框架的集成方式**，深入分析了 **Logback 日志框架的核心概念**；
3. 最后深入介绍了 **`toolkit-trace-activation` 模块的核心原理**。

> [!question] 自测（第 18 讲）
> 1. 为什么业务方法用 `@Trace` 而不是开发新插件？
> 2. `apm-application-toolkit` 与 `apm-toolkit-activation` 的分工？工具类为什么是空实现？
> 3. def 文件里四个 Activation 分别拦截什么？
> 4. `MethodAnnotationMatch` 如何判定一个类是否需要拦截？
> 5. `@Trace` 创建什么类型的 Span？EndpointName 从哪来？异常怎么处理？
> 6. `TraceContext.traceId()` 的真实值在哪个方法里被替换？
> 7. `ActiveSpan.tag()` 的增强里操作的是哪个 Span？
> 8. 跨线程传播要用哪两个包装类？它们标注了什么注解？
> 9. 构造方法增强时把什么存进了增强字段？`run()` 增强时如何恢复？
> 10. `afterMethod()` 为什么要清空 `_$EnhancedClassField_ws`？
> 11. logback 三个模块的作用？三个核心类？
> 12. Logger 的继承关系如何确定？ROOT 是什么？Level 优先级？OFF / ALL 的含义？
> 13. `loggerCache` 是什么结构？同名 Logger 有几个实例？
> 14. 老版本 Layout 与新版本 Encoder 的区别？`PatternLayoutEncoder` 底层依赖什么？
> 15. `%tid` 占位符由谁注册？`LogbackPatternConverter.convert()` 原本返回什么？谁把它替换成真实 TID？

---

### 第 19 讲 OAP 初始化流程精讲，一眼看透 SkyWalking OAP 骨架（p170）

> [!tip] 本讲定位
> 前面全部课程介绍的是 **SkyWalking Agent**。从本讲开始介绍 **SkyWalking OAP 服务**。**OAP 与 Agent 类似，也采用了微内核架构**——Agent 侧是「内核 + 插件（BootService / 插件类）」，OAP 侧是「**ModuleManager + Module + ModuleProvider + Service**」。

#### 19.1 OAP 架构（p170）

| 概念 | 说明 |
| --- | --- |
| **ModuleManager** | 组件管理器，管理多个 **Module（组件）** |
| **Module** | 一个 Module 可以对应**多个 ModuleProvider**；**OAP 服务启动时，一个 Module 只能选择使用一个 ModuleProvider 对外提供服务** |
| **ModuleProvider** | Module 底层**真正的实现**。一个 ModuleProvider 可能支撑一个非常复杂的大功能 |
| **Service** | 一个 ModuleProvider 中可以包含多个 Service，**一个 Service 实现 ModuleProvider 中的一部分功能**，多个 Service 组装集成得到 ModuleProvider 的完整功能 |
| **ApplicationConfiguration** | 应用配置对象，负责管理整个 OAP 的配置信息，包含多个 **ModuleConfiguration** |
| **ModuleConfiguration** | 负责管理一个 Module 的配置信息，**与 Module 一一对应**；包含多个 **ProviderConfiguration** |
| **ProviderConfiguration** | 负责管理一个 ModuleProvider 的配置信息，**两者一一对应** |

##### 19.1.1 OAP 启动入口（p171）

```java
public static void main(String[] args) {
    // mode这个环境变量有两个可选值：init、no-init，其中init值表⽰初始化底层
    // 的存储结构，例如，使⽤ES时会初始化其中的索引，使⽤数据库时会初始化表结构；
    // no-init值表⽰不初始化上述存储结构
    String mode = System.getProperty("mode");
    RunningMode.setMode(mode);
    // 创建ApplicationConfigLoader，加载配置文件
    ApplicationConfigLoader configLoader =
           new ApplicationConfigLoader();
    ApplicationConfiguration applicationConfiguration =
           configLoader.load();
    // 创建ModuleManager，并根据配置初始化全部Module
    ModuleManager manager = new ModuleManager();
    manager.init(applicationConfiguration);
    // 查找指定Module中的指定Service进⾏使⽤，后⾯会展开核⼼Module进⾏分析
    manager.find(TelemetryModule.NAME).provider()
    .getService(MetricsCreator.class).createGauge("uptime",
        "oap server start up time", MetricsTag.EMPTY_KEY,
          MetricsTag.EMPTY_VALUE)
            .setValue(System.currentTimeMillis() / 1000d);
}
```

> [!note] 考点
> - 入口类是 **`OAPServerStartUp.main()`**（第 08 讲已用它启动过 OAP）；
> - **`mode` 环境变量两个可选值：`init`（初始化底层存储结构：ES 索引 / 数据库表）与 `no-init`（不初始化）**，由 `RunningMode.setMode()` 记录；
> - 启动完成后会立刻用 `TelemetryModule` 的 `MetricsCreator` 创建一个名为 **`uptime`** 的 Gauge。

#### 19.2 初始化配置（p171）

OAP 启动时使用 **`ApplicationConfigLoader`** 加载 **`application.yml`**（位于 **`server-starter` 子模块的 resources 目录**），该文件包含整个 OAP 服务中**全部 Module 的配置信息**。

**`load()` 中创建的配置对象结构**：

| 对象 | 维护的字段 |
| --- | --- |
| **`ApplicationConfiguration`** | **`modules`**：`HashMap<String, ModuleConfiguration>`，记录 Module 名称与相应配置对象 |
| **`ModuleConfiguration`** | **`providers`**：`HashMap<String, ProviderConfiguration>`，记录 ModuleProvider 名称与相应配置对象 |
| **`ProviderConfiguration`** | **`properties`**：一个 `Properties` 集合，存储 application.yml 中的 KV 配置信息 |

**覆盖逻辑**：完成 application.yml 读取后，紧接着调用 **`overrideConfigBySystemEnv()`** 读取 **`System.getProperties()`** 集合，并覆盖从 application.yml 读到的相应默认值。

> [!note] 与 Agent 侧对比
> Agent 侧（第 09 讲）是「agent.config → 环境变量（前缀 `skywalking.`）→ Java Agent 参数」三步覆盖；**OAP 侧是「application.yml → System.getProperties()」两步覆盖**。思路一致。

#### 19.3 ModuleManager（p172）

```java
// Key是Module的名称，Value是相应的ModuleDefine，ModuleDefine就是对
// Module的抽象
Map<String, ModuleDefine> loadedModules = new HashMap<>();
```

`init()` 中**首先通过 SPI 方式加载插件配置文件中定义的 Module 实现类和 ModuleProvider 实现类，并调用其 `prepare()` 执行准备操作**，最后创建 **`BootstrapFlow`** 开始启动流程：

```java
public void init(ApplicationConfiguration applicationConfiguration){
    // 根据配置拿到所有Module的名称
    String[] moduleNames = applicationConfiguration.moduleList();
    // 通过SPI⽅式加载ModuleDefine接⼝和 ModuleProvider接⼝的实现
    ServiceLoader<ModuleDefine> moduleServiceLoader =
         ServiceLoader.load(ModuleDefine.class);
    ServiceLoader<ModuleProvider> moduleProviderLoader =
         ServiceLoader.load(ModuleProvider.class);
    LinkedList<String> moduleList =
      new LinkedList<>(Arrays.asList(moduleNames));

    for (ModuleDefine module : moduleServiceLoader) {
        for (String moduleName : moduleNames) {
            if (moduleName.equals(module.name())) {
                // 通过SPI可能加载很多ModuleDefine实现以及ModuleProvider实
                // 现类，但是这⾥只初始化在配置文件中出现过的Module,并调⽤
                // 其prepare()⽅法
                ModuleDefine newInstance =
                   module.getClass().newInstance();
                newInstance.prepare(this, applicationConfiguration
                    .getModuleConfiguration(moduleName),
                          moduleProviderLoader);
                // 记录初始化的ModuleDefine对象
                loadedModules.put(moduleName, newInstance);
                moduleList.remove(moduleName);
            }
        }
    }
    isInPrepareStage = false;
    // 初始化BootstrapFlow，具体的初始化逻辑后⾯展开分析
    BootstrapFlow bootstrapFlow = new
    BootstrapFlow(loadedModules);
    // 启动Module
    bootstrapFlow.start(this);
    // 启动流程结束之后会通知相关组件
    bootstrapFlow.notifyAfterCompleted();
}
```

> [!note] 考点
> **SPI 可能加载到很多 ModuleDefine / ModuleProvider 实现，但这里只初始化在配置文件中出现过的 Module**——这是「插件可插拔」的关键：**装了 jar 不配置就不会启用**。

#### 19.4 ModuleDefine（p173）

由于 Module 与 ModuleProvider 是一对多关系，**`ModuleDefine` 抽象类继承了 `ModuleProviderHolder` 接口**，该接口只定义了一个 **`provider()`** 方法用于获取当前使用的 ModuleProvider。

**两个字段**：

```java
// 当前Module的名称
private final String name;
// 属于该Module的所有ModuleProvider对象
private final LinkedList<ModuleProvider> loadedProviders = new LinkedList<>();
```

**`prepare()` 方法**：查找与当前 Module 配置的 ModuleProvider 实现并记录到 `loadedProviders`，随后调用这些 ModuleProvider 的 `prepare()`：

```java
void prepare(ModuleManager moduleManager,
      ApplicationConfiguration.ModuleConfiguration configuration,
          ServiceLoader<ModuleProvider> moduleProviderLoader)  {
    for (ModuleProvider provider : moduleProviderLoader) {
        // 这⾥只关⼼配置文件中指定的、与当前Module相关的ModuleProvider实现类
        if (!configuration.has(provider.name())) {
            continue;
        }
        if (provider.module().equals(getClass())) {
            // 初始化ModuleProvider对象
            ModuleProvider newProvider =
                  provider.getClass().newInstance();
            newProvider.setManager(moduleManager);
            // 设置ModuleProvider与 Module之间的关联关系
            newProvider.setModuleDefine(this);
            // 将ModuleProvider对象记录到loadedProviders集合
            loadedProviders.add(newProvider);
        }
    }
    // 检查:该Module没有任何关联的ModuleProvider，会在这⾥报错(省略该检查代码)
    for (ModuleProvider moduleProvider : loadedProviders) {
        // 前⾯读取配置信息时，ModuleProvider的配置信息是存储到ProviderConfig
        // 之中的Properties集合之中，此处，每个ModuleProvider都会关联⼀个
        // ModuleConfig对象，并ProviderConfig中的配置信息拷⻉到ModuleConfig
        // 对象中的相应字段，实现Properties到Java Bean的转换
        copyProperties(moduleProvider.createConfigBeanIfAbsent(),
             configuration.getProviderConfiguration(
                 moduleProvider.name()), this.name(),
                       moduleProvider.name());
        // 调⽤ModuleProvider的prepare()⽅法，继续prepare流程
        moduleProvider.prepare();
    }
}
```

**`provider()` 不只返回实例，还做唯一性校验**——这也是「每个 Module 只会选用一个 ModuleProvider」的原因：

```java
public final ModuleProvider provider() throws {
    if (loadedProviders.size() > 1 || loadedProviders.size() == 0) {
        throw new xxxException("..."); // 抛异常
    }
    return loadedProviders.getFirst(); // 返回唯⼀的ModuleProvider实例
}
```

> [!note] 考点
> `copyProperties()` 完成 **Properties → Java Bean 的转换**，目标 Bean 由 `createConfigBeanIfAbsent()` 提供（即 `ModuleConfig`）。

#### 19.5 ModuleProvider 与 Service（p176）

一个 ModuleProvider 下可以关联**多个 Service**（一对多），所以实现了 **`ModuleServiceHolder`** 接口：

```java
public interface ModuleServiceHolder {
    // 注册Service实例，当Service类型与service对象不匹配时，会报错
    void registerServiceImplementation(
          Class<? extends Service> serviceType, Service service);
    // 获取指定类型的Service对象
    <T extends Service> T getService(Class<T> serviceType);
}
```

`ModuleProvider` 维护一个 **`HashMap`（`services` 字段）**记录 Service 类型与实例的映射，对 `ModuleServiceHolder` 的实现就是读写该集合。

**ModuleProvider 的关键抽象方法**：

| 方法 | 说明 |
| --- | --- |
| **`name()`** | 当前 ModuleProvider 的名称，**在同一个 Module 下唯一**。例：`StorageModule`（Module 名 `storage`）下有 `StorageModuleElasticsearchProvider`（名 `elasticsearch`）和 `H2StorageProvider`（名 `h2`） |
| **`createConfigBeanIfAbsent()`** | 返回当前 ModuleProvider 对应的 **`ModuleConfig`** 对象。**`ModuleConfig` 是一个空的抽象类，其实现类都是用于存储配置信息的 Java Bean** |
| **`prepare()`** | 完成准备性操作。例：`StorageModuleElasticsearchProvider` 准备 **High Level Rest Client**（第 07 讲）访问 ES；`H2StorageProvider` 准备 **JDBC Client** 访问 H2 |
| **`requiredModules()`** | 返回当前 ModuleProvider **依赖的 Module 名称**。例如 trace-receiver-plugin 插件模块（接收 Trace 数据）依赖 **CoreModule、ConfigurationModule** 等基础 Module |
| **`requiredCheck()`** | 在 `ModuleDefine.service()` 中会定义该 Module 提供的一系列 Service（如 StorageModule 提供 `StorageDAO`、`IRegisterLockDAO` 等 DAO）。**`requiredCheck()` 在 ModuleProvider 启动之前检查 services 集合中是否已装载这些 Service 的实现**，保证 ModuleProvider 能完整提供 Module 的功能 |
| **`start()`** | 启动当前 ModuleProvider。例：`StorageModuleElasticsearchProvider` **在 ES 中初始化相关索引**；`H2StorageProvider` **在 H2 中初始化表结构** |
| **`notifyAfterCompleted()`** | 全部 Module 完成检查、初始化并启动后，OAP 回调该方法通知所有监听者：**当前 ModuleProvider 开始对外提供服务** |

> [!note] 关于 Service 接口
> **`Service` 接口是个空接口，没有定义任何方法**，有点类似于 `java.io.Serializable`，**只是一个简单的标记接口**。

#### 19.6 BootstrapFlow（p179）

ModuleProvider 的检查方法与 `start()` 是在 **`ModuleManager.init()`** 中通过 **`BootstrapFlow`** 调用的。

**`BootstrapFlow` 构造方法中根据 ModuleProvider 与 Module 之间的依赖关系确定所有 ModuleProvider 的启动顺序**，记录到 **`LinkedList`（`startupSequence` 字段）**。

```java
void start(ModuleManager moduleManager) {
    // 按照startupSequence集合的顺序启动所有ModuleProvider实例
    for (ModuleProvider provider : startupSequence) {
        // 检测当前ModuleProvider依赖的Module对象是否存在
        String[] requiredModules = provider.requiredModules();
        if (requiredModules != null) {
            for (String module : requiredModules) {
                if (!moduleManager.has(module)) { ... ... // 抛异常 }
            }
        }
        // 检查当前ModuleProvider对象是否能提供其所属Module需要的Service
        provider.requiredCheck(provider.getModule().services());
        provider.start(); // 上述两项检查都通过之后，才能启动ModuleProvider
    }
}
```

`start()` 完成后紧接着调用 **`notifyAfterCompleted()`** 通知全部 ModuleProvider：全部 Module 已正常启动，可以对外提供服务了。

> [!info] 建议复习原书图表：第 179–180 页 - startupSequence 生成示例
> 核心结论：`makeSequence()` **根据 ModuleProvider 对 Module 的依赖关系确定启动顺序，保证每个 ModuleProvider 启动时其依赖 Module 的 ModuleProvider 已经启动**（示例：Provider a 依赖 B、C；b 依赖 C；c 依赖 D）。**实现靠四层 for 循环，没有高深算法。**

#### 19.7 本讲总结（p180）

本讲首先介绍了 **SkyWalking OAP 服务的整体框架**（与 Agent 类似，也是**微内核 + 插件**的架构，主要围绕 **Module、ModuleProvider、Service** 等核心概念展开）；然后介绍了 OAP 的**启动流程**，涉及 `ModuleDefine`、`ModuleProvider` 等核心组件的准备流程和初始化流程。

> [!question] 自测（第 19 讲）
> 1. OAP 侧微内核架构的四个核心概念及关系？
> 2. `mode` 环境变量两个值的含义？
> 3. 三层配置对象各自维护什么字段？覆盖顺序？
> 4. `ModuleManager.loadedModules` 的 K/V？SPI 加载的 Module 都会被初始化吗？
> 5. `ModuleDefine.prepare()` 做了哪两件事？`copyProperties()` 完成什么转换？
> 6. `ModuleDefine.provider()` 的校验规则？
> 7. `ModuleServiceHolder` 的两个方法？`services` 字段是什么结构？
> 8. `ModuleProvider` 的七个方法各自作用？举例说明 prepare() 与 start() 的差异。
> 9. StorageModule 的 Module 名与两个 Provider 名分别是什么？
> 10. `Service` 接口有什么特点？`ModuleConfig` 是什么？
> 11. `BootstrapFlow.start()` 启动前做了哪两项检查？`startupSequence` 如何生成？

---

### 第 20 讲 深入剖析 Configuration 插件，实现可插拔接入多种配置中心（p181）

> [!tip] 本讲定位
> OAP 采用了**微内核 + 插件**架构，各个插件模块的开发、接入非常方便：**只需实现 `ModuleDefine` 以及 `ModuleProvider` 即可**，由微内核通过 **SPI** 扫描加载并实例化使用。本讲以 **Configuration 模块**为例看这个机制如何落地，并分析依赖 **ZooKeeper** 的配置中心插件实现。

#### 20.1 configuration-api 模块（p181）

`configuration-api` 模块定义了 Configuration 模块的**核心功能和扩展框架**，位于 **`server-configuration` 模块**中。此外 `server-configuration` 中还有支持各种配置中心的子模块：

| 子模块 | 依赖的配置中心 |
| --- | --- |
| **configuration-zookeeper** | ZooKeeper |
| **configuration-etcd** | etcd |
| … | … |

`configuration-api` 的 resource 目录下有**两个 SPI 配置文件**，分别指定 ModuleDefine 实现类和 ModuleProvider 实现类。

**ModuleDefine 实现类是 `ConfigurationModule`（对应名称 `configuration`）**，通过 `services()` 可以知道它需要关联的所有 ModuleProvider 提供 **`DynamicConfigurationService`** 这个 Service 的实现：

```java
public Class[] services() {
    return new Class[] {DynamicConfigurationService.class};
}
```

```java
public interface DynamicConfigurationService extends Service {
    void registerConfigChangeWatcher(ConfigChangeWatcher watcher);
}
```

> [!note] 考点
> `DynamicConfigurationService` **只定义了一个方法** `registerConfigChangeWatcher()`，用于注册 **`ConfigChangeWatcher`** 监听器。根据底层配置中心不同，它有不同的实现类——**其中一个实现是在 `NoneConfigurationProvider` 中定义的匿名类（该实现为空实现）**。

**`NoneConfigurationProvider`** 是 configuration-api 模块提供的 ModuleProvider 实现类（也是 SPI 文件中指定的那个），其 **`name()` 返回 `"none"`**，**其余方法都是空实现**。

> [!warning] 重要结论
> **按照 application.yml 的默认配置，OAP 使用的就是 `NoneConfigurationProvider`——OAP 服务启动之后，没有任何监听配置修改的能力。** 想要动态配置能力，必须显式配置其他 Provider（如 zookeeper、etcd、nacos）。

#### 20.2 ZooKeeper 基础速读（p183）

Apache ZooKeeper 是一个针对分布式系统的、可靠的、可扩展的**协调服务**，通常作为**统一命名服务、统一配置管理、分布式集群管理（注册中心）、分布式锁服务、Leader 选举服务**等角色出现。

##### 20.2.1 集群角色（p183）

| 角色 | 职责 |
| --- | --- |
| **Client** | 分布式应用中的一个节点，通过 ZkClient 或其他客户端与集群中一个 Server 维持**长连接**并定时发送心跳。可主动查询/操作数据，**也可在某些 ZNode 上添加监听，节点变化时通过长连接通知 Client** |
| **Leader** | 负责整个集群的**写操作**，保证集群内事务处理的顺序性；同时负责所有 Follower 与 Observer 节点的**数据同步** |
| **Follower** | 接收 Client **读请求**并返回结果；**不处理写请求，而是转发到 Leader**；**参与 Leader 选举** |
| **Observer** | **不参与 Leader 选举**，其他功能与 Follower 相同 |

> [!note] 为什么要引入 Observer
> 引入 Observer 的目的**是增加 ZooKeeper 集群读操作的吞吐量**。如果单纯增加 Follower，**写能力会大大降低**——因为 **ZooKeeper 写数据时需要 Leader 将写操作同步给半数以上的 Follower 节点**。Observer 使得集群**在写能力不降低的情况下大幅提升读吞吐**。

##### 20.2.2 ZNode 与节点类型（p184）

ZooKeeper 是**树型存储结构**，节点称为 **ZNode**，每个 ZNode 有名称标识并用 `/` 分隔（与文件系统目录树一样），每个节点可以拥有子节点。

| 类型 | 说明 |
| --- | --- |
| **持久节点** | 创建后一直存在，**不会因创建它的 Client 会话失效而删除** |
| **持久顺序节点** | 基本特性同持久节点，创建时 **ZooKeeper 自动在其名字后追加一个单调递增的数字后缀**作为新节点名 |
| **临时节点** | **创建该节点的 Client 会话失效后自动删除**；另外**临时节点下面不能创建子节点** |
| **临时顺序节点** | 基本特性同临时节点，同样追加单调递增数字后缀 |

每个 ZNode 都维护一个 **stat 结构**记录元数据（**版本号、ACL、时间戳、数据长度**等）。

##### 20.2.3 Watcher 的四个特点（p185）

| 特点 | 说明 |
| --- | --- |
| **主动推送** | Watcher 被触发时由集群**主动推送**更新，**不需要客户端轮询** |
| **一次性** | 数据变化时 **Watcher 只会被触发一次**；想继续获得通知**必须在触发后重新注册** |
| **可见性** | 如果客户端在读请求中附带 Watcher，那么在得到 Watcher 消息之前**肯定不可能看到更新后的数据**——**更新通知先于更新结果** |
| **顺序性** | 多个更新触发多个 Watcher 时，**触发顺序与更新顺序一致** |

##### 20.2.4 写请求流程与选主（p185）

三种角色的节点**都可以处理读请求**（每个节点都保存了相同的数据副本）。**写请求若打到 Follower 或 Observer，会被转发到 Leader**。Leader 处理写请求五步：

1. Leader 为写请求赋予一个**全局唯一的 zxid（64 位自增 id）**，通过 zxid 大小比较实现**写操作的顺序一致性**；
2. Leader 通过**先进先出队列**（给每个 Follower 都创建一个队列，保证发送顺序）把带有 zxid 的消息作为**提案（proposal）**分发给所有 Follower；
3. Follower 收到 proposal 后**先写本地事务日志**，成功后再向 Leader 回 **ACK**；
4. Leader 收到**过半 Follower 的 ACK** 后，向所有 Follower 发 **COMMIT** 命令并在本地执行提交；
5. Follower 收到 COMMIT 后也提交操作，写操作完成。

> [!note] Leader 宕机与新 Leader 的两个要求
> 可能出现两种状态：① Leader 已发 COMMIT 但部分 Follower 未收到就宕机；② Leader 生成 proposal 后就宕机，只有少数 Follower 收到（**此次写操作执行失败**）。
> 因此 ZooKeeper 会快速重新选主，对新 Leader 有两个要求：**① 对于原 Leader 已提交的 proposal，新 Leader 必须能够广播并提交；② 对于原 Leader 还未广播或只部分广播成功的 proposal，新 Leader 能通知原 Leader 和已同步的 Follower 删除，保证集群数据一致性。**

**选主流程示例（ZAB 协议，5 节点）**：sid 1~5，zxid 分别为 10、10、9、9、8，sid=1 是 Leader（假设各节点 epoch 相同）。节点 1 宕机后，2/3/4/5 均处于 Looking 状态，**先投自己**：(2,10)、(3,9)、(4,9)、(5,8)，同时接收其他节点的投票：

- **节点 2**：收到 (3,9)(4,9)(5,8)，发现自己 zxid 最大，**不变票**；
- **节点 3 / 4 / 5**：发现 2 的 zxid 比自己大，**改投 (2,10)** 并发给其他节点；
- 第二轮统计，**过半节点投同一节点则该节点成为新 Leader**（显然节点 2）；
- 新 Leader **将 epoch 加 1** 并分发给各 Follower；Follower 返回 ACK 并带上**各自最大的 zxid 和历史事务日志**；Leader 选出最大 zxid 并更新自身历史事务日志（示例中节点 2 无需更新），然后把最新事务日志同步给所有 Follower，**只有半数 Follower 同步成功，这个准 Leader 才能成为正式 Leader 开始工作**。

> [!note] zxid 与 epoch
> **zxid 包含 epoch 和自增计数器两部分**。**epoch（纪元）标识当前 Leader 周期，每次选举时 epoch 都会递增**——这就防止了网络隔离后原始 Leader 重新连入集群造成不必要的重新选举。

#### 20.3 Apache Curator（p187）

ZooKeeper 官方客户端只支持基本操作（创建会话、创建/读取/更新/删除节点、检查节点是否存在），实际开发远远不够，且原生 API 存在不足：

| 不足 | 说明 |
| --- | --- |
| **Watcher 一次性** | 每次触发后都需要重新注册 |
| **无自动重连** | 会话超时后没有实现自动重连机制 |
| **异常烦琐** | 对新手非常不友好 |
| **只有 byte[] 接口** | 没有提供基本类型以及对象级别的序列化 |
| **创建节点需自行判存在** | 节点已存在会抛异常 |
| **删除无法级联** | 删除节点无法实现级联删除 |

**常见第三方客户端**：**ZkClient** 和 **Apache Curator**。

- **ZkClient**：在原生 API 上包装，解决了很多问题（简洁 API、会话超时自动重连、Watcher 反复注册等），但缺陷明显：**文档不全、重试机制难用、异常全部转换成 RuntimeException、没有足够的参考示例**；
- **Apache Curator**：Apache 基金会提供的 ZooKeeper Client，提供**易用性和可读性更强的 Fluent 风格 API**。官方定位：**"Guava to Java what Curator is to Zk"**。

#### 20.4 基于 ZooKeeper 的配置管理（p188）

虽然 `configuration-api` 的 `NoneConfigurationProvider` 没有监听配置变更的能力，但它定义了 **`ConfigWatcherRegister`** 和 **`AbstractConfigurationProvider`** 两个抽象类，方便依赖其他配置中心的模块扩展。

##### 20.4.1 ConfigWatcherRegister（p188）

`ConfigWatcherRegister` **继承了 `DynamicConfigurationService` 接口**，依赖 ZooKeeper、Nacos 等配置中心的实现都继承了该抽象类。

- **`registerConfigChangeWatcher()`**：把 `ConfigChangeWatcher` 记录到 Register 中。**Register 底层维护一个 Map，Key 为 `ConfigChangeWatcher` 的名称，Value 是监听器本身**；
- **例子**：SkyWalking 统计慢查询时，根据存储类型从 **`DBLatencyThresholdsAndWatcher`** 处获取相应的慢查询阈值——**`DBLatencyThresholdsAndWatcher` 就继承了 `ConfigChangeWatcher`**，配置发生变更时会通知它**更新自身的缓存**；
- **`start()`**：启动一个后台线程**轮询（默认周期 60 秒）**依赖的配置中心拉取最新配置，具体拉取实现在抽象方法 **`readConfig()`**（由子类提供）；
- **比对与通知**：拉取最新配置后遍历全部 `ConfigChangeWatcher`（其中记录了旧配置值），比较新旧两值，**发现变化则调用 `notify()` 通知监听器**——该逻辑位于 **`configSync()`** 方法中。

##### 20.4.2 AbstractConfigurationProvider（p189）

```java
public void prepare(){
    // 初始化ConfigWatcherRegister，这⾥的initConfigReader()是个抽象⽅法，
    // 具体使⽤哪个 ConfigWatcherRegister 实现类由⼦类决定。
    configWatcherRegister = initConfigReader();
    this.registerServiceImplementation(
      DynamicConfigurationService.class, configWatcherRegister);
}
```

其 **`notifyAfterCompleted()`** 实现中会调用 `ConfigWatcherRegister.start()` **启动后台轮询线程**。

**`ZookeeperConfigurationProvider`**（位于 configuration-zookeeper 模块，也是该模块 SPI 文件中定义的 ModuleProvider）：`initConfigReader()` 使用的是 **`ZookeeperConfigWatcherRegister`**。

```java
public ZookeeperConfigWatcherRegister(
       ZookeeperServerSettings settings) throws Exception {
    super(settings.getPeriod()); // 监听周期
    prefix = settings.getNameSpace() + "/"; // ZK节点的前缀
    // 根据配置创建重试策略
    RetryPolicy retryPolicy = new ExponentialBackoffRetry(
          settings.getBaseSleepTimeMs(), settings.getMaxRetries());
    // 根据配置指定的地址，创建CuratorFramework客户端
    CuratorFramework client = CuratorFrameworkFactory.newClient(
        settings.getHostPort(), retryPolicy);
    client.start();
    // 创建PathChildrenCache
    this.childrenCache = new PathChildrenCache(client,
         settings.getNameSpace(), true);
    this.childrenCache.start();
}
```

> [!note] 三个要点
> 1. 重试策略参数、ZK 节点前缀、ZooKeeper 集群地址等配置来自 **`ZookeeperServerSettings`**（一个 `ModuleConfig` 实现类）；
> 2. **`CuratorFramework`** 是 **curator-framework** 包中的核心对象，调用 **`start()`** 即可开启与 ZooKeeper 集群的会话；
> 3. **`PathChildrenCache`** 是 **curator-recipes** 提供的缓存工具类：把指定路径下的全部子节点信息**缓存到本地**，并**监听这些子节点的变化**，变更时更新本地缓存；也可以向它添加 Listener 监听数据变化。
> `readConfig()` 的实现很简单：**直接从 PathChildrenCache 缓存中读取最新数据并整理成 `ConfigTable` 对象返回**；**60s 定时轮询线程执行 `configSync()` 完成新旧配置值比较并通知相应监听器**。

#### 20.5 本讲总结（p190）

本讲重点介绍了 SkyWalking 的 **Configuration 模块**：
1. **`configuration-api` 模块的实现**——**在不需要动态修改配置的时候，可以直接使用该模块**（默认 `NoneConfigurationProvider`，无监听能力）；
2. 简单介绍了 **ZooKeeper 的基本概念和工作原理**；
3. **`configuration-zookeeper` 模块依赖 ZooKeeper 实现动态配置变更的核心实现**。

> [!question] 自测（第 20 讲）
> 1. OAP 插件接入只需实现哪两个类？如何被加载？
> 2. ConfigurationModule 的名称是什么？它要求 Provider 提供哪个 Service？
> 3. `DynamicConfigurationService` 接口定义了什么？
> 4. `NoneConfigurationProvider` 的 name() 是什么？默认配置下 OAP 有什么能力缺陷？
> 5. ZooKeeper 四种角色的职责？为什么 Observer 能提升读吞吐而不降低写能力？
> 6. 四种 ZNode 类型？临时节点有什么限制？
> 7. Watcher 的四个特点？
> 8. Leader 处理写请求的五个步骤？zxid 的作用？
> 9. 新 Leader 必须满足的两个要求？选主示例中谁胜出、为什么？
> 10. zxid 由哪两部分构成？epoch 的作用？
> 11. ZooKeeper 原生 API 的六个不足？Curator 的定位标语？
> 12. `ConfigWatcherRegister` 的轮询周期默认多少？`readConfig()` 与 `configSync()` 各做什么？
> 13. `AbstractConfigurationProvider.prepare()` 做了什么？什么时候启动轮询线程？
> 14. `PathChildrenCache` 属于哪个 Curator 包、有什么作用？

---

### 第 21 讲 Cluster 插件剖析，你想要的集群模式它都有（p191）

> [!tip] 本讲定位
> 上一讲的 `ConfigurationModule` 是非常基础的 Module——后续介绍 CoreModule、TraceModule 时，会看到它们的 `requireModule` 集合**都包含 ConfigurationModule**。本讲的 **Cluster 模块**同样非常基础，被很多其他模块依赖。重点介绍**单机模式 `cluster-standalone-plugin`** 与**依赖 ZooKeeper 的 `cluster-zookeeper-plugin`**。

#### 21.1 ClusterModule（p191）

**`ClusterModule` 位于 `server-core` 模块中**（server-core 的 SPI 文件中指定了多个 ModuleDefine 实现，其中包含 ClusterModule）。`ClusterModule.name()` **固定返回 `"cluster"`** 字符串。

`services()` 返回两个 Service 子接口类型 —— **`ClusterRegister`、`ClusterNodesQuery`**（与 ClusterModule 在同一个包下），所以 ClusterModule 底层的 ModuleProvider 必须提供它们的实现。

```java
public interface ClusterRegister extends Service {
    void registerRemote(RemoteInstance remoteInstance);
}
public interface ClusterNodesQuery extends Service {
    List<RemoteInstance> queryRemoteNodes(); // 查询集群中全部节点
}
```

**`RemoteInstance`** 表示 OAP 集群中的一个节点，有三个关键信息：**host 地址、port 端口、isSelf 标识**（`isSelf` 标识该 RemoteInstance 是否表示**当前 OAP 节点本身**）。

#### 21.2 cluster-standalone-plugin 模块（p193）

`server-cluster-plugin` 下有多个子模块实现 ClusterModule 的功能。`cluster-standalone-plugin` 实现**单机模式**：

| 项 | 值 |
| --- | --- |
| SPI 指定的 ModuleProvider | **`ClusterModuleStandaloneProvider`** |
| `name()` | **固定返回 `"standalone"`** |
| `requireModules()` | **返回空数组**（不依赖其他任何 Module） |
| `prepare()` | 创建 **`StandaloneManager`** 实例 |

**`StandaloneManager` 同时实现了 `ClusterNodesQuery` 和 `ClusterRegister`**，其中**只有一个 `RemoteInstance` 类型字段（`isSelf` 标识始终为 true，表示当前 OAP 服务本身）**，其 `registerRemote()` 和 `queryRemoteNodes()` 都是操作这一个字段——这样就实现了简单的单机模式。

#### 21.3 curator-x-discovery 扩展库（p194）

**命名方式**：为了避免 curator-recipes 包过于膨胀，Curator 把很多其他解决方案拆出来作为单独的包，命名方式是 **`curator-x-*`**（例如 `curator-x-discovery`、`curator-x-rpc`）。

**基本原理**：在 ZooKeeper 中可以用**临时节点（Ephemeral Node）**实现服务注册机制——服务启动后在指定 Path 下创建临时节点，**服务与 ZooKeeper 的会话断开后其临时节点就会被删除**。`curator-x-discovery` 抽象了这种功能并提供一套简单 API。

**四个核心概念**：

| 概念 | 说明 |
| --- | --- |
| **`ServiceInstance`** | 对服务实例的抽象，由 **name、id、address、port 以及一个可选的 payload** 属性构成；**序列化后存储在 ZooKeeper 中** |
| **`ServiceProvider`** | 扩展包的核心，提供多种不同策略的服务发现方式：**轮询调度、随机、黏性（总是选择相同的一个）**。`getInstance()` 按策略获取一个 ServiceInstance；`getAllInstances()` 获取全部 |
| **`ServiceDiscovery`** | **入口类**。开始必须调用 `start()`，使用完成应调用 `close()` 销毁 |
| **`ServiceCache`** | 频繁查询时加的缓存：在内存中缓存 ServiceInstance 列表，并**添加相应 Watcher 同步更新缓存**；查询也是 `getInstances()`；**还可以添加 Listener 监听缓存变化** |

#### 21.4 cluster-zookeeper-plugin 模块（p194）

SPI 文件中指定的实现类是 **`ClusterModuleZookeeperProvider`**，对应的 ModuleConfig 实现类是 **`ClusterModuleZookeeperConfig`**，其字段与 application.yml 一一对应：

```java
private String nameSpace; // 命名空间，即Zk节点的路径，默认值为"/skywalking"
private String hostPort; //  Zookeeper集群地址
private int baseSleepTimeMs; // 两次重试之间的初始间隔时间，后⾯间隔会指数增⻓
private int maxRetries; // 最⼤重试次数
```

`name()` **固定返回 `"zookeeper"`**；`requireModules()` **返回空数组**（不依赖任何其他 Module）。

```java
public void prepare(){
    RetryPolicy retryPolicy = // 重试策略
        new ExponentialBackoffRetry(config.getBaseSleepTimeMs(),
            config.getMaxRetries());
    // 创建Curator客户端
    client = CuratorFrameworkFactory.newClient(config.getHostPort(),
        retryPolicy);
    // 存储ServiceInstance实例的节点路径
    String path = BASE_PATH + (StringUtil.isEmpty(
        config.getNameSpace()) ? "" : "/" + config.getNameSpace());
    // 创建ServiceDiscovery
    serviceDiscovery = ServiceDiscoveryBuilder.builder(
            RemoteInstance.class).client(client) // 依赖Curator客户端
        .basePath(path) // 管理的Zk路径
        .watchInstances(true) // 当ServiceInstance加载
         // 这⾥的SWInstanceSerializer是将RemoteInstance序列化成Json
        .serializer(new SWInstanceSerializer()).build();
    client.start(); // 启动Curator客户端
    client.blockUntilConnected(); // 阻塞当前线程，等待连接成功
    serviceDiscovery.start(); // 启动ServiceDiscovery
    // 创建ZookeeperCoordinator对象
    ZookeeperCoordinator coordinator =
        new ZookeeperCoordinator(config, serviceDiscovery);
    // 注册ClusterRegister、ClusterNodesQuery实现
    this.registerServiceImplementation(ClusterRegister.class,
        coordinator);
    this.registerServiceImplementation(ClusterNodesQuery.class,
        coordinator);
}
```

**`ZookeeperCoordinator` 同时实现了 `ClusterRegister`、`ClusterNodesQuery`**：

```java
synchronized void registerRemote(RemoteInstance remoteInstance){
    String remoteNamePath = "remote";
    // 将RemoteInstance对象转换成ServiceInstance对象
    ServiceInstance<RemoteInstance> thisInstance = ServiceInstance.
         <RemoteInstance>builder().name(remoteNamePath)
        .id(UUID.randomUUID().toString()) // id是随机⽣成的UUID
        .address(remoteInstance.getAddress().getHost())
        .port(remoteInstance.getAddress().getPort())
        .payload(remoteInstance).build();
    // 将ServiceInstance写⼊到Zookeeper中
    serviceDiscovery.registerService(thisInstance);
    // 创建ServiceCache，监Zookeeper相应节点的变化，也⽅便后续的读取
    serviceCache = serviceDiscovery.serviceCacheBuilder()
        .name(remoteNamePath).build();
    serviceCache.start(); // 启动ServiceCache
}
```

**`queryRemoteNodes()`**：查询 `ServiceCache` 获取全部 `ServiceInstance`，然后从每个 ServiceInstance 的 **`payload` 字段**反序列化得到 `RemoteInstance`（**如果其中地址与当前 OAP 服务一致会将其 `isSelf` 字段置为 true**，标识本地 OAP 服务的地址）返回。

> [!note] 考点
> 1. **所有 OAP 实例启动时都通过 `registerRemote()` 把自身地址注册到 ZooKeeper**；需要获取所有实例地址时用 `queryRemoteNodes()`；
> 2. **注册时传入的 `RemoteInstance` 的 `isSelf` 都是 true**——因为**每个 OAP 服务只会暴露自身的地址（也只知道自身的地址）**；
> 3. `ServiceInstance.id` 是**随机生成的 UUID**；序列化用 **`SWInstanceSerializer`（把 RemoteInstance 序列化成 JSON）**；
> 4. `client.blockUntilConnected()` **阻塞当前线程等待连接成功**——保证后续注册一定能成功。

#### 21.5 本讲总结（p197）

本讲重点介绍了 SkyWalking 中提供的 **Cluster 相关模块**：
1. **`ClusterModule`** 的相关内容（`name() = "cluster"`，提供 `ClusterRegister` / `ClusterNodesQuery` 两个 Service）；
2. **`cluster-standalone-plugin` 对单机模式的支持**（`StandaloneManager` 只维护一个 isSelf=true 的 RemoteInstance）；
3. **`cluster-zookeeper-plugin` 如何依赖 Apache Curator 扩展包 `curator-x-discovery` 以及 ZooKeeper 集群实现 OAP 集群功能**。

> [!question] 自测（第 21 讲）
> 1. `ClusterModule` 位于哪个模块？name() 返回什么？提供哪两个 Service？
> 2. `RemoteInstance` 的三个字段？`isSelf` 的含义？
> 3. standalone Provider 的名称？`requireModules()` 返回什么？`StandaloneManager` 如何实现单机模式？
> 4. curator-x-* 的命名由来？为什么用临时节点做服务注册？
> 5. `ServiceInstance` 由哪些属性构成？`ServiceProvider` 的三种策略？
> 6. `ServiceDiscovery` 与 `ServiceCache` 各自作用？
> 7. `ClusterModuleZookeeperConfig` 四个字段及默认值？
> 8. `registerRemote()` 中 ServiceInstance 的 id 怎么生成？payload 装的是什么？序列化器是什么？
> 9. `queryRemoteNodes()` 如何判定 isSelf？
> 10. `client.blockUntilConnected()` 的作用？

---

### 第 22 讲 深入剖析 register-receiver-plugin 插件（上）（p198）

> [!tip] 本讲定位
> 从本讲开始深入 SkyWalking OAP 的 **receiver 模块**，分析各类插件如何**接收 Agent 上报请求、处理数据以及持久化数据**。本讲讲 **`register-receiver-plugin`**——负责接收 Agent 发送的各类**注册请求以及同步请求**，处理的数据都是 **`RegisterSource` 抽象类的子类**。
> **四个实现类**：`ServiceInventory`（服务注册数据）、`ServiceInstanceInventory`（服务实例注册数据）、`EndpointInventory`（EndpointName 同步数据）、`NetworkAddressInventory`（NetworkAddress 同步数据）。

> [!warning] 原文衔接异常标注
> 本讲开头写的是「在上一课时中，重点介绍了 SkyWalking 存储层的框架设计以及核心接口」「上一课时中已经对 `RegisterSource` 抽象类以及其中各个字段的含义进行了详细介绍」，但**本语料中紧邻的上一讲是第 21 讲 Cluster 插件，并未介绍存储层框架与 RegisterSource 字段**。此处为原文/语料顺序上的缺口，**存储层框架与 RegisterSource 字段定义不在本语料中，不做臆造**。

#### 22.1 服务注册流程（p198）

`register-receiver-plugin` 的 SPI 文件中指定的 ModuleDefine 是 **`RegisterModule`**，其 **`services()` 返回空数组**（不提供任何 Service）；ModuleProvider 是 **`RegisterModuleProvider`**，其 **`requiredModules()` 指定依赖 `CoreModule` 以及 `SharingServerModule`**。

> [!note] 为什么依赖这两个模块
> **CoreModule 中初始化了最基础的 GRPCServer 以及存储层相关功能，SharingServerModule 中初始化了 receiver 模块专用的 GRPCServer**——有了这两个模块才能正常处理请求。

`RegisterServerModule` 启动时会注册多个 GRPCHandler 和 JettyHandler，重点关注两个：

| Handler | 职责 |
| --- | --- |
| **`RegisterServiceHandler`** | 接收**服务注册请求、服务实例注册请求以及同步请求** |
| **`ServiceInstancePingServiceHandler`** | 接收**心跳请求** |

**其他 Handler 主要用于处理低版本协议**。`RegisterServiceHandler` 继承了 gRPC 为 Register 接口提供的 Server 端辅助类 **`RegisterGrpc.RegisterImplBase`**（Register 的 proto 定义见第 11 讲）。

##### 22.1.1 doServiceRegister() 与缓存查询（p199）

`doServiceRegister()` 的处理：从服务注册请求（`Register.proto` 中定义的 `message Services`）中拿出 ServiceName → 交给 **`IServiceInventoryRegister`** 生成对应的 ServiceId → 返回给 Agent。

**`ServiceInventoryRegister.getOrCreate()`** 首先通过 **`ServiceInventoryCache`** 确定 ServiceName 是否已有对应 ServiceId，有则直接返回。`ServiceInventoryCache` 中维护多个 **Guava Cache**，其中一个（**`serviceNameCache`** 字段）维护 **ServiceName → ServiceId** 的映射：

```java
public int getServiceId(String serviceName) {
    // 查找serviceNameCache缓存
    Integer serviceId = serviceNameCache.getIfPresent(
          ServiceInventory.buildId(serviceName));
    // 缓存查找失败，则通过ServiceInventoryCacheEsDAO查找底层ES存储
    if (Objects.isNull(serviceId) || serviceId == Const.NONE) {
        serviceId = getCacheDAO().getServiceId(serviceName);
        if (serviceId != Const.NONE) { // 查询成功，写入缓存
          serviceNameCache.put(ServiceInventory.buildId(serviceName),
              serviceId);
        }
    }
    return serviceId;
}
```

> [!note] 考点：Cache Key 的格式
> **这个 Cache 的 Key 并不是直接使用 ServiceName，而是添加了一些后缀**：
> ```
> serviceName + "_" + 0 + "_" + 0;
> ```
> 后续 **NetworkAddress 同步**也使用 `ServiceInventoryRegister`，届时 **NetworkAddress 的 Key 会添加前缀**。

```java
private int get(String id) { //
     // 通过ElasticSearchClient查询根据指定的Document Id进⾏查询sequence
    GetResponse response = getClient().get("service_inventory", id);
    if (response.isExists()) {
        return (int)response.getSource()
          .getOrDefault(RegisterSource.SEQUENCE, 0); // 返回sequence字段
    } else {
        return Const.NONE;
    }
}
```

> [!warning] 关键设计：注册是异步的
> 对于未分配 ServiceId 的服务，`ServiceInventoryRegister` 会把它封装成 `ServiceInventory` 对象交给 **`InventoryStreamProcessor`** 处理（分配 ServiceID 并记录到存储）。**但 `InventoryStreamProcessor` 处理流程是异步的——服务注册请求不会等待它处理结束，而是直接返回 ServiceId 为 0 的响应。**
> **Agent 收到该响应时会进行重试，重新发起服务注册请求，直至从 `ServiceInventoryCache` 中查询到为它分配的 ServiceId。**（呼应第 11 讲 Agent 侧「每 3s 重试、SERVICE_ID 为空就再注册」的逻辑。）

#### 22.2 ServiceInventory 与注解扫描（p201）

`ServiceInventory` 是 `RegisterSource` 的实现之一，表示服务注册数据。**在 `ModelInstaller` 创建 ES 索引时，会根据 `ServiceInventory` 中的 `@Column` 注解字段创建 `service_inventory` 索引**，所以两者字段一一对应。

`ServiceInventory` 还标注了 **`@Stream`** 注解——OAP 初始化时会扫描 `@Stream` 注解并根据其中的信息初始化对应的 **Model** 对象。

**`AnnotationScan`**（`CoreModuleProvider` 中维护的注解扫描工具类）：可以注册多个 **Listener**，**每个 Listener 都关联一个队列**；扫描过程中发现一个类被某个 Listener 关注的注解标记了，就记录到相应队列，最后由每个 Listener 处理自己的队列。

```java
public void scan(Runnable callBack) throws IOException {
    ClassPath classpath = ClassPath.from( // 获取ClassPath
          this.getClass().getClassLoader());
    // 获取org.apache.skywalking包下的所有类
    ImmutableSet<ClassPath.ClassInfo> classes =
      classpath.getTopLevelClassesRecursive("org.apache.skywalking");
    // 遍历这些类，如果是被标记了Listener关注的注解，会被记录到Listener相应
    // 的Class队列中
    for (ClassPath.ClassInfo classInfo : classes) {
        Class<?> aClass = classInfo.load();
        for (AnnotationListenerCache listener : listeners) {
            if (aClass.isAnnotationPresent(listener.annotation())) {
                listener.addMatch(aClass);
            }
        }
    }
    // AnnotationListenerCache.complete()⽅法会调⽤其中封装的
    // AnnotationListener.notify()⽅法循环处理对应的Class集合
    listeners.forEach(AnnotationListenerCache::complete);
    ... // 省略其他代码
}
```

> [!note] 设计评价
> 这种设计方式**非常灵活，可以轻松扩展新的注解和 AnnotationListener 实现类，无须修改已有代码**——本质上是「注解驱动的插件发现」。

##### 22.2.1 @Stream 注解的四个字段（p203）

| 字段 | 含义 |
| --- | --- |
| **`name`** | 对应的索引名称。`ServiceInventory` 指定的是 **`service_inventory`** 索引；**如果是 Metrics 等与时间相关数据，则 name 只是对应 ES 索引的前缀** |
| **`builder`** | 每个 StorageData 实现类都关联一个 **StorageBuilder** 实现类（**多数为 StorageData 实现的内部类**），通过该字段关联。**StorageBuilder 负责 StorageData 对象与 `Map<String,Object>` 之间的转换**。`ServiceInventory` 关联的是其自身的内部类 `ServiceInventory.Builder` |
| **`processor`** | 收到该类型数据时交给 processor 指定的处理器处理。处理器都是 **StreamProcessor** 类型 |
| （第四个字段原文未列明） | —— |

**四个 StreamProcessor 实现**：

| Processor | 处理的数据类型 |
| --- | --- |
| **`InventoryStreamProcessor`** | **RegisterSource 类型**（`ServiceInventory` 关联的就是它） |
| **`MetricsStreamProcessor`** | **Metrics 类型** |
| **`RecordStreamProcessor`** | **Record 类型** |
| **`TopNStreamProcessor`** | **TopN 类型**（TopN 抽象类扩展了 Record 抽象类） |

#### 22.3 InventoryStreamProcessor（p204）

`create()` 方法做三件事。

**① 创建 Model 对象并注册到 StorageModels**：

```java
public void create(...) {
    ... // 检测是有已经处理过该StorageData类型
    // 查找IModelSetter实现，即StorageModels实例
    IModelSetter modelSetter = moduleDefineHolder.find(
        CoreModule.NAME).provider().getService(IModelSetter.class);
    Model model = modelSetter.putIfAbsent(inventoryClass,
        stream.scopeId(), new Storage(stream.name(), false, false,
            Downsampling.None));
    ...
}
```

```java
public Model putIfAbsent(Class aClass, int scopeId, Storage storage) {
    ... // 省略重复Model的检查
    List<ModelColumn> modelColumns = new LinkedList<>();
    // 扫描StorageData中的@Column注解，获取ES索引中的字段名
    retrieval(aClass, storage.getModelName(), modelColumns);
    Model model = new Model(...); // 新建Model对象
    models.add(model); // 添加到models集合中
    return model;
}
```

这样在 **`ModelInstaller`** 中就可以根据 `models` 集合创建 ES 索引了。

**② 为 StreamData 实现类关联全局唯一 ID**（由 **`StreamDataMapping`** 管理，它实现了 `StreamDataMappingGetter`、`StreamDataMappingSetter` 两个接口，底层维护**两个 Map 实现双向映射**）。**StreamData 映射的唯一 ID 在跨 OAP 节点交互时起作用**。

**③ 为每个 StorageData 类型初始化 Worker 处理链**：四个 StreamProcessor **都是单例**，每个都维护一个 **`entryWorkers`** 集合（Key 是 StorageData 实现类型，Value 是相应 Worker 处理链的**入口 Worker**）。

> [!note] Worker 链的设计意图
> 处理数据的逻辑一般比较复杂，**包含多个有清晰边界、相对独立的步骤**；**Worker 链中的每个 Worker 只负责实现一个步骤，依次串联即得完整处理流程**。

`InventoryStreamProcessor` 中 entryWorkers 的 **Key 为 RegisterSource 子类，Value 为 `RegisterDistinctWorker`**：

```java
public void create(...) {
    ... // 省略前⾯介绍的创建Model对象的逻辑
    // 创建多个Worker对象，并且连接成链式结构
    RegisterPersistentWorker persistentWorker =
        new RegisterPersistentWorker(moduleDefineHolder,
            model.getName(), registerDAO, stream.scopeId());
    RegisterRemoteWorker remoteWorker = new
        RegisterRemoteWorker(moduleDefineHolder, persistentWorker);
    RegisterDistinctWorker distinctWorker = new
        RegisterDistinctWorker(moduleDefineHolder, remoteWorker);
    // 将Worker处理链中的第⼀个Worker作为入⼝，记录到entryWorkers集合
    entryWorkers.put(inventoryClass, distinctWorker);
}
```

**链的顺序**：`RegisterDistinctWorker` → `RegisterRemoteWorker` → `RegisterPersistentWorker`。

##### 22.3.1 AbstractWorker 与 Worker ID（p206）

在 **`CoreModuleProvider`** 中会初始化一个 **`WorkerInstancesService`** 服务，**负责为不同的 AbstractWorker 实例对象分配唯一 ID**，并维护一个 Map 记录两者关系——**这一操作在 AbstractWorker 构造方法中完成**。

##### 22.3.2 RegisterDistinctWorker：L1 聚合（p206）

**为什么需要去重**？以 ServiceInventory 为例有两个来源：
1. **服务以集群形式部署**时，集群中多个 ServiceName 相同的服务实例同时通过 Agent 注册，**短时间内会收到多条服务注册请求**；
2. **Agent 服务注册失败会重试**，也会导致短时间内收到多条相同请求。

**结构**：每个 `RegisterDistinctWorker` **独享一个 DataCarrier（默认 channelSize=1，bufferSize=1000）**，但**全局共享同一个名为 `"REGISTER_L1"` 的 `BulkConsumePool`**。其他类型的 Worker 会用到其他全局 BulkConsumePool，**这些 BulkConsumePool 都按名称注册到 `ConsumerPoolFactory` 统一管理**。有新的 Consumer 要消费 DataCarrier 时，**从指定的全局 BulkConsumePool 中分配一条线程来处理**（**可能出现一条线程处理多个 DataCarrier 的情况**）。

```java
RegisterDistinctWorker(ModuleDefineHolder moduleDefineHolder,
        AbstractWorker<RegisterSource> nextWorker) {
    super(moduleDefineHolder); // 调⽤⽗类构造⽅法，分配唯⼀ID
    this.nextWorker = nextWorker; // 指向下⼀个Worker
    // 创建该RegisterDistinctWorker专属的DataCarrier缓冲队列
    this.dataCarrier = new DataCarrier<>(1, 1000);
    String name = "REGISTER_L1"; // 下⾯BulkConsumerPool的名称，全局唯⼀
    BulkConsumePool.Creator creator =
        new BulkConsumePool.Creator(name, size, 200);
    // 只有在该name第⼀次注册时，才会创建BulkConsumePool对象，之后再注册直接
    // 返回false
    ConsumerPoolFactory.INSTANCE.createIfAbsent(name, creator);
    // AggregatorConsumer是消费上述DataCarrier缓冲队列的消费者，消费线程
    // 由BulkConsumerPool提供
    this.dataCarrier.consume(ConsumerPoolFactory.INSTANCE.get(name),
      new AggregatorConsumer(this));
}
```

**`in()`** 直接调用 `DataCarrier.produce()` 把 ServiceInventory 写入缓冲队列；**`AggregatorConsumer`** 通过 `onWorker()` 消费，把相同对象合并后暂存。**判断是否相同用到了其重写的 `equals()`，参与比较的有 `name`、`isAddress`、`addressId` 三个字段**（服务注册只用 `name`，**NetworkAddress 同步时才用到 `isAddress`、`addressId`**）。合并用 **`combine()`**：先调用父类 `RegisterSource.combine()` 更新 **heartbeatTime**，再更新 **nodeType** 和 **prop** 附加信息；**NetworkAddress 同步时还会更新 `mappingServiceId` 和 `mappingLastUpdateTime`**。

```java
private void onWork(RegisterSource source) {
    messageNum++; // 统计消息个数
    if (!sources.containsKey(source)) { // 第⼀次出现直接记入sources集合
        sources.put(source, source);
    } else { // 对重复的RegisterSource对象进⾏合并
        sources.get(source).combine(source);
    }
    if (messageNum >= 1000  // 消费数据量超过1000
     || source.getEndOfBatchContext().isEndOfBatch()) { // 该批次消费完成
        // 将RegisterSource传递给下⼀个Worker处理
        sources.values().forEach(nextWorker::in);
        sources.clear(); // 清空sources集合
        messageNum = 0; // 重置messageNum
    }
}
```

##### 22.3.3 RegisterRemoteWorker 与 OAP 节点角色（p208）

`RegisterRemoteWorker` 底层通过 **`RemoteSenderService`** 与集群中其他节点通信，把 RegisterSource 数据发送到其他 OAP 节点处理。

**为什么要发给其他节点**？先看 `CoreModuleProvider` 启动时的角色选择逻辑：

```java
if (Mixed.name().equalsIgnoreCase(moduleConfig.getRole()) ||
      Aggregator.name().equalsIgnoreCase(moduleConfig.getRole())) {
    RemoteInstance gRPCServerInstance = new RemoteInstance(
        new Address(moduleConfig.getGRPCHost(),
            moduleConfig.getGRPCPort(), true));
    // 只有Mixed、Aggregator两种⾓⾊的OAP节点才会通过Cluster模块进⾏注册
    this.getManager().find(ClusterModule.NAME).provider()
       .getService(ClusterRegister.class)
           .registerRemote(gRPCServerInstance);
}
```

**application.yml 中可以配置三种角色**：

| 角色 | 职责 |
| --- | --- |
| **Receiver** | 负责接收 Agent 请求并进行 **L1 级别聚合**处理，**后续 L2 级别聚合由其他两种类型的节点处理** |
| **Mixed** | 负责接收 Agent 请求**以及其他 OAP 节点的 L1 聚合结果**，进行 **L1 + L2 两级聚合** |
| **Aggregator** | 负责接收**其他 OAP 节点的 L1 聚合结果**，进行 **L2 级别聚合** |

> [!note] L1 聚合的定义
> 回顾 `RegisterDistinctWorker` 使用的全局 BulkConsumerPool —— **其名称为 `"REGISTER_L1"`**，所以 **`RegisterDistinctWorker` 中的合并操作就是 SkyWalking 中所谓的「L1 级别聚合」**。

**`RemoteSenderService` 提供三种发送策略**：

| 策略 | 说明 |
| --- | --- |
| **HashCode** | 根据 Hash 值选择目标 OAP 节点。**`MetricsRemoteWorker` 默认使用该策略** |
| **Rolling** | **轮询**方式选择目标 OAP 节点 |
| **ForeverFirst** | 始终选择**第一个** OAP 节点作为目标节点。**`RegisterRemoteWorker` 默认使用该策略** |

##### 22.3.4 跨节点交互协议（p209）

OAP 集群各节点之间通过 **gRPC** 交互：

```protobuf
service RemoteService {
    rpc call (stream RemoteMessage) returns (Empty) {
    }
}
message RemoteMessage {
    int32 nextWorkerId = 1; // Worker实例的唯⼀ID
    int32 streamDataId = 2; // StreamData实现类的唯⼀ID
    RemoteData remoteData = 3; // 真正数据
}
```

`CoreModuleProvider` 中启动的基础 GRPCServer 会添加 **`RemoteServiceHandler`** 接收其他 OAP 发来的 RemoteMessage，核心逻辑两步：
1. **根据 `streamDataId`** 从 `StreamDataMapping` 查询出对应的 StreamData 类型，并从 remoteData 中反序列化得到 StreamData 对象；
2. **根据 `nextWorkerId`** 从 `WorkerInstancesService` 查询出处理该 StreamData 的下一个 Worker，调用其 `in()` 继续处理。

```java
public void onNext(RemoteMessage message) {
    int streamDataId = message.getStreamDataId();
    int nextWorkerId = message.getNextWorkerId();
    RemoteData remoteData = message.getRemoteData();
    // 根据streamDataId查询对应的StreamData类型
    Class<? extends StreamData> streamDataClass =
        streamDataMappingGetter.findClassById(streamDataId);
    // 创建StreamData实例并填充其中字段
    StreamData streamData = streamDataClass.newInstance();
    streamData.deserialize(remoteData);
    // 根据nextWorkerId查找下⼀个Worker来处理StreamData
    workerInstanceGetter.get(nextWorkerId).in(streamData);
}
```

**`RemoteClientManager`**：维护到其他 OAP 节点的 `GRPCRemoteClient` 集合，`RemoteSenderService` 的发送策略就是在该集合中选择 Client。

> [!info] 建议复习原书图表：第 210–211 页 - 双 Client 集合更新示意图
> 核心结论：`RemoteClientManager` 维护 **`clientsA` 和 `clientsB` 两个 Client 集合**，其中**只有一个是当前正在使用的（即 `usingClients` 指向的）**，另一个处于备用空闲状态。
> **更新逻辑**（示例：集群原有 1/2/3/4，节点 2 下线、节点 5 上线）：通过与当前 `clientsA` 比较可知——**节点 5 是新上线的，对应 Client 5 需初始化；节点 2 要下线，对应 Client 2 需关闭；其余节点对应的 Client 全部复用，拷贝到 `clientsB`**；最后更新 `usingClients` 字段指向 `clientsB` 即可。
> **双集合的价值**：保证在更新 clientsB 的过程中**不影响上层调用方继续使用 clientsA**；更新后通过 **`volatile` 修饰的 `usingClients` 字段切换**，上层立即可用 clientsB。
> 注意：**Client 1 是 `SelfRemoteClient` 类型表示节点自身**，Client 2/3/4 是 `GRPCRemoteClient` 类型。

**两种 RemoteClient**：

| 实现 | push() 行为 |
| --- | --- |
| **`SelfRemoteClient`** | 对应**当前节点自身**，直接根据 `nextWorkerId` 查找下一个 Worker 处理，**不涉及任何网络请求** |
| **`GRPCRemoteClient`** | 对应**远端 OAP 节点**，把 nextWorkerId 等信息封装成 `RemoteMessage` 写入 **DataCarrier** 缓冲区，由**后台独立 Consumer 线程**通过 GRPCClient 发送出去。**这里的 DataCarrier 缓冲区和 Consumer 线程都是 GRPCRemoteClient 独占的** |

##### 22.3.5 RegisterPersistentWorker：L2 聚合（p212）

处理 ServiceInventory 的**最后一个 Worker**，负责**二次聚合以及持久化**，属于 **"L2 级别聚合"**。结构与 `RegisterDistinctWorker` 基本一致：**DataCarrier 是每个 `RegisterPersistentWorker` 对象独占的，BulkConsumerPool 线程池全局共享，注册在 `ConsumerPoolFactory` 中的名称为 `"REGISTER_L2"`**。

```java
private void onWork(RegisterSource registerSource) {
    if (!sources.containsKey(registerSource)) {
        // 该服务第⼀次注册请求，直接放入sources缓存
        sources.put(registerSource, registerSource);
    } else {
        // 合并服务多次重复注册请求，combine()⽅法前⾯已经介绍过，不再重复
        sources.get(registerSource).combine(registerSource);
    }
    // 当sources缓存到达⼀定量或是从DataCarrier消费的这批数据结束，开始统⼀处理
    if (sources.size() > 1000 ||
          registerSource.getEndOfBatchContext().isEndOfBatch()) {
        sources.values().forEach(source -> {
            // 根据id(具体格式在前文介绍过，由服务名称和⼀个固定后缀组成)，
            // 尝试从底层存储中查询ServiceInventory
            RegisterSource dbSource = registerDAO.get(modelName,
                source.id());
            if (Objects.nonNull(dbSource)) {
                if (dbSource.combine(source)) {
                    // 服务已经注册，并更新底层存储的时间信息
                    registerDAO.forceUpdate(modelName, dbSource);
                }
            } else {
                int sequence;
                // IRegisterLockDAO通过底层存储实现了全局锁的功能，
                // 并且会返回⼀个⾃增值，后⾯会展开详细介绍
                if ((sequence = registerLockDAO.getId(scopeId,
                        source)) != Const.NONE) {
                    // 再次check，类似于Java单例中的 double check
                    dbSource = registerDAO.get(modelName,
                          source.id());
                    if (Objects.nonNull(dbSource)) {
                        if (dbSource.combine(source)) {
                            // 有其他并发操作已经注册了该服务，则合并后更新
                            registerDAO.forceUpdate(modelName,
                                dbSource);
                        }
                    } else {
                        // 加锁后依旧⽆法查询到该服务，则该sequence即为
                        // serviceName对应的serviceId
                        source.setSequence(sequence);
                        // 初次写入,使⽤insert
                        registerDAO.forceInsert(modelName, source);
                    }
                }
            }
        });
        sources.clear(); // 清空缓存
    }
}
```

> [!note] 考点：全局自增 ID 与 double-check
> **`IRegisterLockDAO` 通过底层存储实现了「全局锁」的功能，并返回一个自增值（sequence）**。拿锁后再**二次 check**（类似 Java 单例的 double check）：
> - 查到了 → 说明有其他并发操作已注册，合并后 `forceUpdate`；
> - 仍查不到 → **该 sequence 即为 serviceName 对应的 serviceId**，`setSequence(sequence)` 后 `forceInsert` 初次写入。

#### 22.4 本讲总结（p214）

本讲重点介绍了 **SkyWalking OAP 如何处理 Agent 发送的服务注册请求**：
1. 处理服务注册请求的 **`RegisterServiceHandler`**；
2. 相关**缓存实现**（`ServiceInventoryCache` 的 Guava Cache + CacheDAO 回源 ES）；
3. **`ServiceInventory` 对服务注册数据的抽象**、**`@Stream` 注解的工作原理**（AnnotationScan + StreamAnnotationListener）；
4. **`InventoryStreamProcessor` 处理服务注册请求的核心流程**，展开分析每个 Worker：
   - **`RegisterDistinctWorker`** 实现 **"L1 级别聚合"**；
   - **`RegisterRemoteWorker`** 实现**跨节点交互**及底层选择策略与**双队列**实现；
   - **`RegisterPersistentWorker`** 实现 **"L2 级别聚合"**及底层持久化操作。

> [!question] 自测（第 22 讲）
> 1. RegisterSource 的四个实现类分别抽象什么数据？
> 2. `RegisterModule.services()` 返回什么？`RegisterModuleProvider` 依赖哪两个 Module？为什么？
> 3. 两个核心 Handler 各自职责？`RegisterServiceHandler` 继承什么基类？
> 4. `ServiceInventoryCache` 中 ServiceName→ServiceId 缓存的 Key 格式？查不到时怎么回源？
> 5. 服务注册为什么是异步的？Agent 侧如何应对？
> 6. `@Stream` 注解的 name / builder / processor 三个字段的含义？
> 7. 四个 StreamProcessor 各自处理什么类型的数据？
> 8. `InventoryStreamProcessor.create()` 做的三件事？
> 9. Worker 链的顺序？`entryWorkers` 的 K/V？
> 10. `RegisterDistinctWorker` 的 DataCarrier 参数？BulkConsumePool 名称与共享方式？
> 11. `onWork()` 的批量触发条件？`equals()` 比较哪三个字段？
> 12. OAP 三种角色的职责？哪些角色会通过 Cluster 模块注册自己？
> 13. `RemoteSenderService` 三种策略？Register / Metrics 各默认用哪个？
> 14. `RemoteMessage` 三个字段？`RemoteServiceHandler.onNext()` 的两步？
> 15. 双 Client 集合的作用与更新过程？`SelfRemoteClient` 与 `GRPCRemoteClient` 的区别？
> 16. `RegisterPersistentWorker` 的 BulkConsumePool 名称？`IRegisterLockDAO` 的作用？为什么要 double-check？

---

### 第 23 讲 深入剖析 register-receiver-plugin 插件（下）（p215）

#### 23.1 IRegisterLockDAO 原理分析（p215）

当一个服务的注册请求**首次**到达 `RegisterPersistentWorker` 时，会通过 **`IRegisterLockDAO`** 为其生成全局唯一 ID。`IRegisterLockDAO` 接口有两个实现类，重点是 **`RegisterLockDAOImpl`**——**其底层依赖 ElasticSearch 的 version 机制实现的乐观锁**。

**三个关键事实**：

| 事实 | 说明 |
| --- | --- |
| 索引名 | **`register_lock`** |
| Document 划分 | **为每个 RegisterSource 都分配了一个单独的 Document**；**Document ID 就是 `@Stream` 注解中 `scopeId` 的值**（例：**`ServiceInventory` 的 scopeId 是 14，`ServiceInstanceInventory` 的 scopeId 是 15**） |
| 字段 | register_lock 索引中**只有一个 `sequence` 字段**（int，初始值为 0），`RegisterLockDAOImpl` **通过自增该字段来分配唯一 ID** |

```java
public int getId(int scopeId, RegisterSource registerSource) {
    String id = scopeId + ""; // Document Id

    int sequence = Const.NONE;
    // 发送GetRequest请求，获取对应的Document
    GetResponse response = getClient().get("register_lock", id);
    if (response.isExists()) {
        Map<String, Object> source = response.getSource();
        // 获取sequence字段的值
        sequence = ((Number)source.get("sequence")).intValue();
        // 获取ServiceInventory对应 Document的版本号
        long version = response.getVersion();
        sequence++; // 递增sequence，即为该 ServiceInventory分配的唯⼀ID
        lock(id, sequence, version); // 更新sequence字段值
    }
    return sequence; // 更新成功，返回该sequence值
}
```

**`lock()` 的并发控制**：写回 sequence 时会发送一个**带 version 的 `UpdateRequest`**；ES 会比较该 version 是否发生变化：
- **version 发生变化** → 表示有其他线程并发操作、占用了该 sequence 值，**抛出异常**，**后续 Agent 会重新为该服务发起注册请求**；
- **version 未变化** → 无并发操作，即可把该 sequence 值分配给该服务，由 `RegisterPersistentWorker` 持久化映射关系。

> [!note] 高版本 ES 的变化（原书补充）
> **在高版本 ElasticSearch 中，不再推荐使用 version 方式实现乐观锁**，而是使用 **`_seq_no` 和 `_primary_term`** 两个字段：
> - **`_primary_term`**：记录 Document 所在的**主分片**，每当主分片发生重新分配（重启、Primary 选举等）**会递增 1**；
> - **`_seq_no`**：与旧版 `_version` 作用类似，是**严格递增的顺序号**，每个 Document **在分片级别内**对应一个且严格递增，保证后写入的 Document 的 `_seq_no` 大于先写入的。
>
> **加上 `_primary_term` 可以提高并发性能**——因为一个 Document 只会位于某一个特定主分片中，**由所在主分片分配序列号比之前由 ES 集群全局统一管理 `_version` 更高效**。
> 参考：https://github.com/elastic/elasticsearch/issues/19269#issuecomment-488598561 、https://www.elastic.co/guide/en/elasticsearch/reference/7.x/optimistic-concurrency-control.html

> [!question] 原书留给读者的思考题
> **在一些极端情况下，同一个服务会被 OAP 集群分配两个不同的 ServiceId 吗？**（原书未给出答案，此处不做臆断。提示思路：结合 22.3.5 的 double-check 与本节乐观锁失败后的重试路径分析。）

#### 23.2 服务实例注册（p216）

Agent 完成服务注册之后**立即进行服务实例注册**。OAP 处理流程与服务注册基本类似，由 **`RegisterServiceHandler.doServiceInstanceRegister()`** 处理：

1. 根据请求携带的 **ServiceId**，从 `ServiceInventoryCache` 获取 Service 的相关信息，**主要获取服务名称**（它将是构成服务实例名称的一部分）；
2. 处理请求携带的服务实例**附加信息**：**系统名称、HostName、IP、进程 ID** 等；
3. **生成服务实例名称**——**一般由服务名称、进程 ID、HostName 三部分构成**；
4. 把上述信息交给 **`ServiceInstanceInventoryRegister`** 处理；
5. **返回 ServiceInstance UUID 与 ServiceInstanceId 的映射关系**。

**`ServiceInstanceInventoryRegister` 的逻辑与 `ServiceInventoryRegister` 基本一致**：

1. 先查询该 ServiceInstanceName **是否已分配 ServiceInstanceId**（**先查缓存、缓存 miss 再查底层持久化存储**）；
2. 已分配 → **直接返回**；
3. 未分配 → 把相关信息封装成 **`ServiceInstanceInventory`** 对象交给 `InventoryStreamProcessor`；
4. 在 `InventoryStreamProcessor` 中为其分配相应 Worker 链，完成 **L1、L2 聚合以及持久化存储**。

> [!note] 使用的 Worker、Cache、DAO 实现都与 ServiceInventory 一致，原书不再展开。

#### 23.3 NetworkAddress、EndpointName 同步（p218）

**背景**（呼应第 11 讲 Agent 侧）：Agent 把 Trace 数据中用到的 NetworkAddress、EndpointName 等字符串**定时同步到后端 OAP**，由 OAP 集群**统一分配全局唯一 ID**；之后 Agent 上报数据时**用这些全局唯一 ID 替换相应字符串**，从而**提高上报消息的有效负载、提高传输效率**。

> [!note] Agent 侧衔接
> 当 Agent 使用 NetworkAddress 时（例如创建 **ExitSpan** 时记录的 **`remotePeer`**，一般是 **Host + Port 或 URL** 等字符串），该信息会暂存在 **`NetworkAddressDictionary`** 中，并**定期发送 NetworkAddress 同步请求与 OAP 同步**。

**`NetworkAddressInventoryRegister.getOrCreate()` 三步**：

1. 查找指定 NetworkAddress 字符串在 **`network_address_inventory`** 索引中对应的 ID（**addressId**）。**先查 `NetworkAddressInventoryCache` 缓存，再查底层 ES**；查找失败则通过 `InventoryStreamProcessor` 在 network_address_inventory 中生成相应 ID，**此时 `getOrCreate()` 返回 0**；查找成功则继续步骤 2；
2. 根据步骤 1 的 addressId 与 NetworkAddress 字符串，在 **`service_inventory`** 索引中查找 **NetworkAddress 与服务之间的绑定关系**。查找失败则通过 `InventoryStreamProcessor` 创建该绑定；成功则继续步骤 3；
3. 根据步骤 2 的 ServiceId 以及 addressId，在 **`service_instance_inventory`** 索引中查找 **NetworkAddress 与服务实例的绑定关系**。查找失败则由 `InventoryStreamProcessor` 创建；成功则**返回步骤 1 中得到的 addressId**。

> [!note] 结论（考点）
> **一个 NetworkAddress 字符串除了在 `network_address_inventory` 索引中分配唯一对应的 addressId 外，还会在 `service_inventory` 和 `service_instance_inventory` 两个索引中创建与服务、服务实例的绑定。**
> **处理 EndpointName 同步请求的流程与处理服务注册请求的逻辑类似**（原书不展开）。

#### 23.4 心跳请求（p219）

完成服务注册与服务实例注册之后，Agent 会定时调用 **`ServiceInstancePing.doPing()`** gRPC 接口发送心跳，通知 OAP 当前 Agent 在线状态。

`RegisterModuleProvider.start()` 不仅把 `RegisterServiceHandler` 注册到 GRPCServer，**同时还会把处理心跳的 `ServiceInstancePingServiceHandler` 注册上去**。

```java
 public void doPing(ServiceInstancePingPkg request,
         StreamObserver<Commands> responseObserver) {
    // 从⼼跳请求中获取 serviceInstanceId
    int serviceInstanceId = request.getServiceInstanceId();
    // ⼼跳请求的发送时间
    long heartBeatTime = request.getTime();
    // 更新服务实例的⼼跳时间(service_instance_inventory索引中相应Document
    // 的heartbeat_time字段）
    serviceInstanceInventoryRegister.heartbeat(serviceInstanceId,
        heartBeatTime);
    ServiceInstanceInventory serviceInstanceInventory =
        serviceInstanceInventoryCache.get(serviceInstanceId);
    if (Objects.nonNull(serviceInstanceInventory)) {
        // 更新相应服务的⼼跳时间(service_inventory索引中相应Document的
        // heartbeat_time字段）
        serviceInventoryRegister.heartbeat(
          serviceInstanceInventory.getServiceId(), heartBeatTime);
    } else {
        logger.warn("...", serviceInstanceId);
    }
    responseObserver.onNext(Commands.getDefaultInstance());
    responseObserver.onCompleted();
}
```

> [!note] 考点
> 一次心跳会**更新两个索引的 `heartbeat_time` 字段**：① `service_instance_inventory`（服务实例）；② `service_inventory`（服务，通过缓存查到的 `serviceId` 定位）。**若缓存查不到该服务实例，只打 warn 日志，不影响响应**（仍返回默认 `Commands`）。

#### 23.5 本讲总结（p219）

本讲紧接上一讲：首先通过介绍 **`RegisterLockDAOImpl` 的核心原理**（ES version 乐观锁 + register_lock 索引 + sequence 自增）**完成对整个服务注册流程的介绍**；接着介绍了**服务实例注册请求**、**NetworkAddress 同步请求**以及**心跳请求**的处理流程。

> [!question] 自测（第 23 讲）
> 1. `RegisterLockDAOImpl` 依赖 ES 的什么机制？索引名？Document ID 是什么？
> 2. ServiceInventory / ServiceInstanceInventory 的 scopeId 分别是多少？
> 3. `getId()` 的三步？`lock()` 写回时 version 变化的含义与后果？
> 4. 高版本 ES 推荐用哪两个字段做乐观锁？`_primary_term` / `_seq_no` 各是什么？为什么性能更好？
> 5. 服务实例名称由哪三部分构成？`doServiceInstanceRegister()` 的五步？
> 6. `ServiceInstanceInventoryRegister` 的四步逻辑？
> 7. NetworkAddress 同步的三步？一个 addressId 会在哪三个索引中留下记录？
> 8. `getOrCreate()` 在什么情况下返回 0？
> 9. 心跳接口名？一次心跳更新哪两个索引的什么字段？
> 10. 缓存查不到服务实例时心跳怎么处理？

---

### 第 24 讲 jvm-receiver 插件探秘，不仅有 Trace 还可以有监控（p220）

> [!tip] 本讲定位
> 第 11 讲介绍了 Agent 侧 `JVMService`：定期通过 **JMX** 获取 JVM 监控信息，通过 **`JVMMetricReportService`** gRPC 接口上报到 OAP。本讲分析 **OAP 对 JVM 监控数据的处理**——这是理解整个 Metrics 处理链路的最佳样本。

#### 24.1 JVMMetricReportServiceHandler（p220）

`jvm-receiver-plugin` 的 SPI 配置：ModuleDefine 是 **`JVMModule`（名称 `receiver-jvm`）**，ModuleProvider 是 **`JVMModuleProvider`（名称 `default`）**。在 `JVMModuleProvider.start()` 中把 **`JVMMetricReportServiceHandler`** 注册到 GRPCServer。该 Handler 实现了 `JVMMetric.proto` 中定义的 `JVMMetricReportService` gRPC 接口，**其 `collect()` 方法负责处理 JVMMetric 对象**。

**① 时间窗口对齐**：首先通过 **`TimeBucket`** 工具类整理对齐每个 JVMMetric 所在的时间窗口；**`TimeBucket` 会根据指定的 `DownSampling` 精度生成不同格式的时间窗口**。

> [!note] `JVMMetricReportServiceHandler` 中**默认使用的 DownSampling 值为 Minute**。

**② 分类转发**：交给 **`JVMSourceDispatcher`**，按 **CPU、Memory、MemoryPool、GC 四个大类**拆分并转发：

```java
void sendMetric(int serviceInstanceId, long minuteTimeBucket,
      JVMMetric metrics) {
    // 获取 JVMMetric 对应的 ServiceId
    ServiceInstanceInventory serviceInstanceInventory =
          instanceInventoryCache.get(serviceInstanceId);
    int serviceId = serviceInstanceInventory.getServiceId();
    //将 JVMMetric 分类转发
    this.sendToCpuMetricProcess(serviceId, serviceInstanceId,
          minuteTimeBucket, metrics.getCpu());
    this.sendToMemoryMetricProcess(serviceId, serviceInstanceId,
          minuteTimeBucket, metrics.getMemoryList());
    this.sendToMemoryPoolMetricProcess(serviceId, serviceInstanceId,
          minuteTimeBucket, metrics.getMemoryPoolList());
    this.sendToGCMetricProcess(serviceId, serviceInstanceId,
          minuteTimeBucket, metrics.getGcList());
}
```

**Source 转换**：GC 对象 → **`ServiceInstanceJVMGC`**（除了监控数据，还记录了 **serviceId 以及 serviceInstanceId**，明确数据归属）；CPU / Memory / MemoryPool 三类分别填充到 **`ServiceInstanceJVMCPU`** / **`ServiceInstanceJVMMemory`** / **`ServiceInstanceJVMMemoryPool`**。

#### 24.2 Dispatcher & DispatcherManager（p221）

**`DispatchManager`** 维护一个 **`Map<Integer, List>`**，记录各个 Source 类型对应的 Dispatcher 实现：

- **Key 是 Source 类型对应的 scope 值**（不同 Source 子类对应不同 scope 值）：**`ServiceInstanceJVMGC` 的 scope 值为 11，`ServiceInstanceJVMCPU` 的 scope 值为 8**；
- **Value 是处理该 Source 子类的 Dispatcher 集合**，如 `ServiceInstanceJVMGCDispatcher`。

```java
public class ServiceInstanceJVMGCDispatcher
     implements SourceDispatcher<ServiceInstanceJVMGC> {...}
```

> [!note] 扫描时机
> 在 **`CoreModuleProvider` 启动时（即 `start()` 方法）**会扫描 classpath 下全部 `SourceDispatcher` 实现类，**识别其处理的 Source 子类类型并分类，填充 `Map<Integer, List>`**。具体扫描逻辑在 **`DispatcherManager.scan()`** 中。
> **注意：这些 SourceDispatcher 的部分实现是通过 OAL 脚本生成的**（OAL 语言后续展开）。

**`ServiceInstanceJVMGCDispatcher.dispatch()`**：把 ServiceInstanceJVMGC 转换成相应的 Metrics 对象：

```java
public void dispatch(ServiceInstanceJVMGC source) {
    doInstanceJvmYoungGcTime(source);
    doInstanceJvmOldGcTime(source);
    doInstanceJvmYoungGcCount(source);
    doInstanceJvmOldGcCount(source);
}
```

> [!note] 核心转换思想
> **`ServiceInstanceJVMGC` 中包含 GCPhrase、GC 时间、GC 次数三个维度的数据，而转换后的一个 Metrics 子类型只表示一个维度的监控数据。**

#### 24.3 Metrics 体系（p222）

**`Metrics` 抽象类是所有监控指标的顶级抽象**，其中定义了一个 **`TimeBucket` 字段（long）**，用于记录该监控数据所在的**分钟级窗口**。

**`LongAvgMetrics`** 抽象类增加了三个字段：

```java
@Column private long summation; // 总和
@Column private int count; // 次数
@Column private long value; // 平均值
```

- **`combine()`**：把传入对象的 `summation` 和 `count` 累加到当前对象；
- **`calculate()`**：计算 value ——

```java
this.value = this.summation / this.count;
```

**`InstanceJvmOldGcTimeMetrics`** 又添加了 **`serviceId`** 和 **`entityId`**（**用于构造 Document Id，`InstanceJvmOldGcTimeMetrics` 中就是 serviceInstanceId**）两个字段：

```java
@Column(columnName = "entity_id") @IDColumn private String entityId;
@Column(columnName = "service_id")  private int serviceId;
```

**SkyWalking OAP 中其他类型的监控数据**：

| Metrics 类型 | 计算内容 |
| --- | --- |
| **`SumMetrics`** | 时间窗口内的**总和** |
| **`MaxDoubleMetrics` / `MaxLongMetrics`** | 时间窗口内的**最大值** |
| **`PercentMetrics`** | 时间窗口内符合条件数据所占的**百分比**（即 **match / total**） |
| **`PxxMetrics`** | 时间窗口内的**分位数**（`P99Metrics`、`P95Metrics`、`P70Metrics` 等） |
| **`CPMMetrics`** | 应用的**吞吐量**，默认通过分钟级别的调用次数计算 |

```java
private void doInstanceJvmOldGcTime(ServiceInstanceJVMGC source) {
    // 创建 InstanceJvmOldGcTimeMetrics 对象
    InstanceJvmOldGcTimeMetrics metrics =
          new InstanceJvmOldGcTimeMetrics();
    if (!new EqualMatch().setLeft(source.getPhrase())
            .setRight(GCPhrase.OLD).match()) {
        return;     // 只处理 Old GC
    }
    metrics.setTimeBucket(source.getTimeBucket()); // 分钟级别的时间窗⼝
    metrics.setEntityId(source.getEntityId()); // serviceInstanceId
    metrics.setServiceId(source.getServiceId()); // serviceId
    metrics.combine(source.getTime(), 1); // 记录 GC 时间，count 为1
    // 交给 MetricsStreamProcessor 继续后续处理
    MetricsStreamProcessor.getInstance().in(metrics);
}
```

#### 24.4 MetricsStreamProcessor 的 Worker 链（p224）

```java
private Map<Class<? extends Metrics>, MetricsAggregateWorker> entryWorkers = new
HashMap<>();
```

```java
// 创建 minutePersistentWorker
MetricsPersistentWorker minutePersistentWorker =
  minutePersistentWorker(moduleDefineHolder, metricsDAO, model);
// 创建 MetricsTransWorker，后续 worker 指向 minutePersistenceWorker 对象(以及
// hour、day、monthPersistentWorker)
MetricsTransWorker transWorker =
    new MetricsTransWorker(moduleDefineHolder, stream.name(),
        minutePersistentWorker, hourPersistentWorker,
            dayPersistentWorker, monthPersistentWorker);
// 创建 MetricsRemoteWorker，并将 nextWorker 指向上⾯的 MetricsTransWorker对象
MetricsRemoteWorker remoteWorker = new
  MetricsRemoteWorker(moduleDefineHolder, transWorker, stream.name());
// 创建 MetricsAggregateWorker，并将 nextWorker 指向上⾯的
// MetricsRemoteWorker 对象
MetricsAggregateWorker aggregateWorker =
     new MetricsAggregateWorker(moduleDefineHolder, remoteWorker,
         stream.name());
// 将上述 worker 链与指定 Metrics 类型绑定
entryWorkers.put(metricsClass, aggregateWorker);
```

**链的顺序**：`MetricsAggregateWorker` → `MetricsRemoteWorker` → `MetricsTransWorker` → `MetricsPersistentWorker`（minute/hour/day/month）。

> [!note] 考点
> **`minutePersistentWorker` 是一定会存在的**，其他 DownSampling（Hour、Day、Month）对应的 PersistentWorker **则会根据配置创建并添加**。在 `CoreModuleProvider.prepare()` 中有这行代码获取 Downsampling 配置并保存到 **`DownsamplingConfigService`**：
> ```java
> this.registerServiceImplementation(DownsamplingConfigService.class, new
> DownsamplingConfigService(moduleConfig.getDownsampling()));
> ```

#### 24.5 MergeDataCache 缓冲区设计与实现（p225）

**`Window` 抽象类是 MergeDataCache 缓冲区的基类，使用双缓冲队列结构**：

```java
private SWCollection<DATA> pointer; // 指向当前正在写入的缓冲队列
private SWCollection<DATA> windowDataA; // A、B两个缓冲队列
private SWCollection<DATA> windowDataB;
```

> [!note] 术语约定
> **`pointer` 指向的队列称为 "current 队列"**（一般有空闲空间，主要负责缓冲新写入数据）；**另一个队列称为 "last 队列"**（一般填充了一定量数据，会有其他线程从中读取消费）。

**`SWCollection` 接口**定义缓冲队列的基本行为。重点实现 **`MergeDataCollection`**：**底层通过一个 HashMap 实现，一对 KV 中的 Key 和 Value 指向的是同一个 StreamData 对象**；暴露 Map 的基本方法（put/get/containKey）；**还封装了两个 volatile boolean 字段——`reading`、`writing`**：

| 状态 | 含义 |
| --- | --- |
| **`reading = true`** | 处于 reading 状态，表示**可能有线程在从该队列中读取数据** |
| **`writing = true`** | 处于 writing 状态，表示**可能有线程在向该队列中写入数据** |

> [!warning] 并发约定
> 通过暴露的方法完全可以让一个队列**同时处于 reading 和 writing 两个状态**，但这样会出现并发问题。所以后面用到 `MergeDataCollection` 及 `MergeDataCache` 的地方可以看到：**即使一个队列偶尔同时处于两个状态，也会通过循环等待的方式，等待其中一个状态退出。**

**`LimitSizeDateCollection`** 与 MergeDataCollection 大致类似，区别：底层 Map 类型是 **`HashMap<T, LinkedList>`**，**Value 中的 LinkedList 都是有序队列**；`put()` 中**会限制每个 LinkedList 的长度，超过指定长度时只保留最大的 TOP N**。（后续讲 TopNStreamProcessor / 慢查询时会用到 `LimitedSizeDataCache`。）

**Window 的切换控制**：

```java
private AtomicInteger windowSwitch = new AtomicInteger(0);
// 检查 windowSwitch 字段，以及 last 队列是否处于可读状态
public boolean trySwitchPointer() {
    return windowSwitch.incrementAndGet() == 1
              && !getLast().isReading();
    // 如果此时 last 队列处于 reading 状态，切换后，last 队列会变成current队列，
    // 就会出现两个线程(⼀个读线程、⼀个写线程)并发操作该队列的可能，所以需要进⾏
    // reading 状态的检测
}
// 在 trySwitchPointer()⽅法尝试之后，需要在 finally 代码块中恢复windowSwitch
// 字段的值，为下次检查做准备
public void trySwitchPointerFinally() { windowSwitch.addAndGet(-1); }
```

```java
public void switchPointer() {
    if (pointer == windowDataA) { // 根据 pointer 当前的指向，进⾏修改
        pointer = windowDataB;
    } else {
        pointer = windowDataA;
    }
    getLast().reading(); // 修改 last 队列的状态
}
```

**`MergeDataCache` 的两个注意点**：
1. 它**把 A、B 两个队列初始化为 `MergeDataCollection` 队列**；
2. 它维护一个 **`lockedMergeDataCollection`** 字段——**开始写入时先调用 `writing()` 把该字段指向当前 current 队列，直至写入操作完成**；**即使在写入过程中发生了 pointer 切换，该字段的指向也不会变化**；写入完成后调用 **`finishWriting()`** 把它置为 null。

#### 24.6 MetricsAggregateWorker（p226）

Worker 链第一个，功能是**简单聚合**：收到 Metrics 先写到内部 **DataCarrier** 缓存，由 Consumer 线程（属于名为 **`"METRICS_L1_AGGREGATION"`** 的 BulkConsumePool）消费并聚合，聚合结果写入 **MergeDataCache 的 current 队列**暂存。

> [!note] 关键参数
> Consumer **会定期（默认 1 秒，可通过 `METRICS_L1_AGGREGATION_SEND_CYCLE` 配置修改）触发 current 队列与 last 队列的切换**，然后读取 last 队列数据发到下一个 Worker。

```java
private void aggregate(Metrics metrics) {
    // 将 lockedMergeDataCollection 指向 current 队列，并设置其 writing标记
    mergeDataCache.writing();
    if (mergeDataCache.containsKey(metrics)) {
        // 存在重复的监控数据，则进⾏合并，
        // 不同 Metrics⼦类的 combine()⽅法实现有所不同，
        // 这⾥的 InstanceJvmOldGcTimeMetrics 的实现就 summation 的累加、
        // count 加⼀
        mergeDataCache.get(metrics).combine(metrics);
    } else { // 该 Metrics 第⼀次出现，直接写入到
        mergeDataCache.put(metrics);
    }
    // 清理 current 队列的 writing 标记，之后清理 lockedMergeDataCollection
    mergeDataCache.finishWriting();
}
```

```java
private void sendToNext() {
    // ⾸先进⾏队列切换，之后会设置 last 队列的 reading 状态
    mergeDataCache.switchPointer();
    // 此时可能其他的 Consumer 线程还在写入 last队列，需要等待写入完成
    while (mergeDataCache.getLast().isWriting()) {
        Thread.sleep(10);
    }
    // 开始读取 last 队列中的全部 Metrics 数据并发送到下⼀个 worker 处理
    mergeDataCache.getLast().collection().forEach(data -> {
        nextWorker.in(data);
    });
    // 读取完成后，清空 last 队列以及其 reading 状态
    mergeDataCache.finishReadingLast();
}
```

**`MetricsRemoteWorker`**：与 `RegisterRemoteWorker` 类似，底层通过 `RemoteSenderService` 把监控数据发到远端节点。

#### 24.7 MetricsTransWorker（p228）

有四个字段分别指向四个不同 Downsampling 粒度的 PersistenceWorker：

```java
private final MetricsPersistentWorker minutePersistenceWorker;
private final MetricsPersistentWorker hourPersistenceWorker;
private final MetricsPersistentWorker dayPersistenceWorker;
private final MetricsPersistentWorker monthPersistenceWorker;
```

```java
public void in(Metrics metrics) {
    // 检测 Hour、Day、Month 对应的 PersistenceWorker 是否为空，若不为空，
    // 则将 Metrics 数据拷⻉⼀份并调整时间窗⼝粒度，交到相应的
    // PersistenceWorker 处理，这⾥省略了具体逻辑
    // 最后，直接转发给 minutePersistenceWorker 进⾏处理
    if (Objects.nonNull(minutePersistenceWorker)) {
        aggregationMinCounter.inc();
        minutePersistenceWorker.in(metrics);
    }
}
```

#### 24.8 MetricsPersistentWorker（p228）

主要负责 Metrics 数据的持久化：接收数据先暂存到 DataCarrier，由 Consumer 线程调用父类 **`PersistenceWorker.onWork()`** 消费。

```java
void onWork(INPUT input) {
    // 检测 current 队列中缓冲的数据量是否打到阈值
    if (getCache().currentCollectionSize() >= batchSize) {
        try {
            // 检测是否符合切换缓冲队列的条件，在分析 Windows 抽象类时也说过，
            // trySwitchPointer()会检测 windowSwitch 标记以及 last 队列的 reading状态
            if (getCache().trySwitchPointer()) {
                // 切换 current 缓冲队列，同时会设置切换后的 last 队列的 reading标记
                getCache().switchPointer();
                // 创建⼀批请求并批量执⾏
                List<?> collection = buildBatchCollection();
                batchDAO.batchPersistence(collection);
            }
        } finally { // trySwitchPointerFinally()⽅法会重置 windowSwitch标记
            getCache().trySwitchPointerFinally();
        }
    }
    cacheData(input); // 写入缓存
}
```

```java
public void cacheData(Metrics input) {
    // 将 lockedMergeDataCollection 指向 current 队列，并设置其 writing 标记
    mergeDataCache.writing();
    if (mergeDataCache.containsKey(input)) {
        // 存在重复的监控数据，则进⾏合并
        Metrics metrics = mergeDataCache.get(input);
        metrics.combine(input);
        // 重新计算该监控值，不同 Metrics 实现的计算⽅式不同，例如，
        // LongAvgMetrics.calculate()⽅法就是计算平均值
        metrics.calculate();
    } else {
        input.calculate(); // 第⼀次计算该监控值
        mergeDataCache.put(input);
    }
    // 更新 lockedMergeDataCollection 队列的 writing 状态，然后清空
    // lockedMergeDataCollection
    mergeDataCache.finishWriting();
}
```

**`buildBatchCollection()`**：`trySwitchPointer()` 只保证了 last 队列已退出 reading 状态，**并未检查 current 队列是否已退出 writing 状态**，所以切换完成后第一件事是循环等待：

```java
while (getCache().getLast().isWriting()) {
    Thread.sleep(10);   // 循环检测 last 队列的 writing 状态
}
```

然后执行 `prepareBatch()` 遍历 last 队列，为每个 Metrics 生成一条 `IndexRequest` 或 `UpdateRequest`：

```java
// 根据id从底层存储中查询 Metrics
Metrics dbData = metricsDAO.get(model, data);
if (nonNull(dbData)) { // 已存在相应的 Document
    data.combine(dbData); // 已存在则进⾏合并
    data.calculate(); // 重新计算 value 值
    // 产⽣相应的 UpdateRequest 请求，并添加到 batchCollection 集合中
    batchCollection.add(metricsDAO.prepareBatchUpdate(model, data));
} else {
    // 产⽣相应的 IndexRequest 请求，并添加到 batchCollection 集合中
    batchCollection.add(metricsDAO.prepareBatchInsert(model, data));
}
```

> [!note] 批量写入阈值
> MergeDataCache 中**积累的数据量到达阈值（固定值 1000）**之后会进行一次批量写入 ES 操作。

**`BatchProcessEsDAO.batchPersistence()`** —— 底层通过 ES High Level Client 的 **BulkProcessor**（呼应第 07 讲）：

```java
public void batchPersistence(List<?> batchCollection) {
    if (bulkProcessor == null) {
        // 创建 BulkProcessor，创建⽅式与前⾯"ElasticSearch基础入⻔"⼩节中展⽰的⽰例相
        // 同，不再重复
        this.bulkProcessor = getClient().createBulkProcessor(bulkActions,
bulkSize, flushInterval, concurrentRequests);
    }
    batchCollection.forEach(builder -> { // 遍历batchCollection，将 Request添加到
BulkProcessor中
        if (builder instanceof IndexRequest) {
            this.bulkProcessor.add((IndexRequest)builder);
        }
        if (builder instanceof UpdateRequest) {
            this.bulkProcessor.add((UpdateRequest)builder);
        }
    });
    this.bulkProcessor.flush(); // 将上⾯添加的请求发送到 ElasticSearch 集群执⾏
}
```

> [!note] 考点
> **在一个 OAP 实例中只会创建一个 BulkProcessor 对象**，封装到 `BatchProcessEsDAO` 中循环使用。

#### 24.9 本讲总结（p231）

**SkyWalking OAP 处理 Metrics 监控数据的完整流程**：
1. **`JVMMetricReportServiceHandler`** 收到 JVM Metrics 请求 → **`DispatcherManager`** 对 JVMMetric 分类（**CPU、Memory、MemoryPool、GC 四类**）并转换成相应 **Source** 对象 → 根据 Source 类型查找相应 **SourceDispatcher 集合**处理；
2. **SourceDispatcher 中再次拆分**成单一维度的 Metrics（如 `ServiceInstanceJVMGCDispatcher` 把 GC 拆成 **Old GC Time、Old GC Count、New GC Time、New GC Count** 四类），然后传给 **`MetricsStreamProcessor`** 的 worker；
3. **`MetricsAggregateWorker`** 通过 **MergeDataCache** 暂存并简单聚合；
4. **`MetricsRemoteWorker`** 通过 `RemoteSenderService` 把数据送到 OAP 集群其他远端节点；
5. **`MetricsTransWorker`** 把数据复制多份，转发到各个 DownSampling 对应的 **`MetricsPersistentWorker`**；
6. **`MetricsPersistentWorker`** 先把数据缓存在 MergeDataCache 中，达到阈值后**批量写入（或更新）ES**，批量操作通过 High Level Client 的 **BulkProcessor** 实现。

> [!question] 自测（第 24 讲）
> 1. jvm-receiver-plugin 的 Module / Provider 名称分别是什么？Handler 在哪个方法里注册？
> 2. `TimeBucket` 的作用？默认 DownSampling 精度是什么？
> 3. JVMMetric 被拆成哪四大类？各自转换成什么 Source？
> 4. `DispatchManager` 的 Map 的 K/V？GC 与 CPU 的 scope 值分别是多少？
> 5. SourceDispatcher 在哪里被扫描？部分实现由什么生成？
> 6. `ServiceInstanceJVMGCDispatcher.dispatch()` 拆成了哪四个指标？
> 7. `LongAvgMetrics` 的三个字段？`combine()` 与 `calculate()` 各做什么？
> 8. Metrics 抽象类中的 TimeBucket 字段含义？
> 9. 各类 Metrics（Sum / Max / Percent / Pxx / CPM）分别计算什么？
> 10. Metrics Worker 链的顺序？哪个 PersistentWorker 一定存在？Downsampling 配置存在哪个 Service？
> 11. `Window` 的双缓冲结构？current / last 队列的含义？
> 12. `MergeDataCollection` 底层结构？Key 与 Value 的关系？reading / writing 两个状态？
> 13. `trySwitchPointer()` 检查哪两个条件？为什么？
> 14. `lockedMergeDataCollection` 的作用？
> 15. `MetricsAggregateWorker` 的 BulkConsumePool 名称？发送周期默认多少、配置项叫什么？
> 16. `MetricsTransWorker.in()` 的行为？
> 17. `PersistenceWorker.onWork()` 的批量阈值是多少？`buildBatchCollection()` 为什么要循环等待 last 队列退出 writing？
> 18. ES 批量写入用什么组件？一个 OAP 实例创建几个 BulkProcessor？

---

### 第 25 讲 trace-receiver 插件拆解，Trace 蕴含的宝贵信息（上）（p233）

> [!tip] 本讲定位
> 上一讲介绍了 Metrics 监控数据的完整处理流程。本讲开始介绍 **Trace 处理**——重点看 `trace-receiver-plugin` 如何接收 TraceSegment 数据。
> **版本说明**：trace-receiver-plugin **同时支持处理 V1 和 V2 两个版本的 TraceSegment**，本讲重点分析 **V2 版本**（后续不特殊说明的都是 V2）。

#### 25.1 TraceModuleProvider（p233）

SPI 文件中指定的 ModuleProvider 是 **`TraceModuleProvider`**：
- **`prepare()`**：主要初始化 **`SegmentParseV2`** 解析器（负责解析 TraceSegment 数据）；
- **`start()`**：核心是把 **`TraceSegmentReportServiceHandler`** 注册到 **`GRPCHandlerRegister`**。该 Handler 负责接收 Agent 发来的 TraceSegment 数据，并调用 **`SegmentParseV2.parse()`** 解析。

#### 25.2 SegmentParseV2（p233）

**每处理一个 `UpstreamSegment` 都会创建一个相应的 `SegmentParseV2` 解析器对象**，核心字段：

```java
// 在解析过程中产⽣的 Segment 核⼼数据都会记录到 SegmentCoreInfo 中
private final SegmentCoreInfo segmentCoreInfo;
// 在解析 TraceSegment 过程中会碰到不同类型的 Span
// 会通过不同的 SpanListener 执⾏不同的操作
private final List<SpanListener> spanListeners;
```

**`SegmentCoreInfo`** 是一个 POJO，记录解析 TraceSegment 时产生的核心数据，**作用类似于一个 DTO**（后面会看到各个 SpanListener 都会从它这里拷贝 TraceSegment 的数据）：

```java
private String segmentId; // TraceSegment 编号，即 TraceSegment.traceSegmentId
private int serviceId; // Segment 所属的 Service 以及 ServiceInstance
private int serviceInstanceId;
private long startTime; // Segment 的开始时间和结束时间
private long endTime;
// 如果 TraceSegment 范围内的任意⼀个 Span 被标记了 Error，则该字段会被设置为true
private boolean isError;
// TraceSegment 开始时间窗⼝(即第⼀个 Span 开始时间所处的分钟级时间窗⼝)
private long minuteTimeBucket;
private byte[] dataBinary; // 整个 TraceSegment 的字节数据
private boolean isV2; // 是否为 V2 版本的 TraceSegment 数据
```

**`SpanListener` 接口的五个子接口**：**`GlobalTraceIdsListener`、`FirstSpanListener`、`LocalSpanListener`、`EntrySpanListener`、`ExitSpanListener`**——不同类型的子接口监听解析过程中产生的不同数据。

> [!note] 这五个子接口的真正实现类只有 **`SegmentSpanListener`** 三个，默认情况下都会添加到 `spanListeners` 集合中（`parse()` 第一步就是初始化该集合）。

##### 25.2.1 parse() 第二步：读取与反序列化（p234）

```java
UpstreamSegment upstreamSegment = bufferData.getMessageType();
// 获取该 TraceSegment 关联的全部 TraceId
List<UniqueId> traceIds = upstreamSegment.getGlobalTraceIdsList();
// 反序列化 UpstreamSegment.segment，得到 SegmentObject 对象
SegmentObject segmentObject = parseBinarySegment(upstreamSegment));
// 将 SegmentObject 封装成 SegmentDecorator
SegmentDecorator segmentDecorator = new SegmentDecorator(segmentObject);
```

> [!note] 回顾（呼应第 12/13 讲）
> **`UniqueId` 中封装了三个 long，这三个 long 拼接起来就是一个 TraceId**，与前面介绍的 `DistributedTraceId` 一致。
> **`SegmentObject`** 封装了 TraceSegment 的全部信息：**TraceSegmentId、serviceId、serviceInstanceId 以及每个 Span 的数据（封装在 `SpanObjectV2` 中）**。`SpanObjectV2` 封装了一个 Span 的全部信息：**spanId、parentSpanId、startTime、endTime 等**（全部字段参考 `apm-protocol/apm-network/src/main/proto/language-agent-v2/trace.proto`）。

#### 25.3 StandardBuilder 与装饰器（p235）

解析得到的 `SegmentObject` 会立即封装到 **`SegmentDecorator`**（`StandardBuilder` 接口的实现类）中。

以 **`SpanDecorator`** 为例说明：底层封装了 `SpanObjectV2` 对象以及其关联的 Builder：

```java
private SpanObjectV2 spanObjectV2; // 底层封装的 SpanObjectV2 对象
private SpanObjectV2.Builder spanBuilderV2; // SpanObjectV2 关联的 Builder
private boolean isOrigin = true; // Builder 是否已经创建
```

**SpanDecorator 暴露的主要是 getter/setter**：
1. **getter** 底层调用 `SpanObjectV2` 或 Builder 相应的 getter 读取字段；
2. **setter** 底层**只能通过 Builder 的 setter** 修改字段（通过 `isOrigin` 判断 `spanBuilderV2` 是否已初始化，**未初始化则先初始化**）。

```java
public void setComponentId(int value) {
    if (isOrigin) { // 先检查 isOrigin，确定 spanBuilderV2 字段是否已经初始化
        toBuilder(); // 初始化 spanBuilderV2 字段，即创建 SpanObjectV2 关联的
// Builder 对象
    }
   // 通过 Builder 完成更新（这⾥省略 V1 版本的相关代码）
   spanBuilderV2.setComponentId(value);
}
```

> [!note] 设计价值
> **通过 SpanDecorator 装饰器的封装，屏蔽了底层 `SpanObjectV2` 和 `SpanObjectV2.Builder` 切换的实现细节，外层可以像 POJO 那样直接使用 getter/setter 修改字段值。**
> **为什么不用 SegmentDecorator 举例？因为 `SegmentDecorator` 只提供了 getter 方法，没有 setter**，用它举例可能造成误导。

#### 25.4 preBuild：预构建（p236）

完成读取与反序列化之后进入**预构建（preBuild）**，分多步。整个过程会涉及三个 SpanListener 实现类，**TraceSegment 的数据会从 `SegmentCoreInfo` 中拷贝多份，流向不同的处理流程**。这里先以 **`SegmentSpanListener`** 为主线。

##### 25.4.1 notifyGlobalsListener()：TraceId 采样（p236）

把该 TraceSegment 关联的**全部 TraceId** 交给 `GlobalTraceIdsListener`（该接口只定义了 **`parseGlobalTraceId()`** 一个方法；`SegmentSpanListener`、`MultiScopesSpanListener` 都是其实现类）。

**`SegmentSpanListener` 首先会对 TraceId 进行采样**，采样逻辑在 **`TraceSegmentSampler`** 中：**计算 TraceId 中第三部分的 long 值（即线程内递增值）与 10000 取模，小于 `sampleRate` 即被采样**（**`sampleRate` 是在 application.yml 中配置的万分比采样率**）：

```java
long sampleValue = lastLong % 10000;
if (sampleValue < sampleRate) {
    return true;
}
return false;
```

被采样的 TraceId 会记录到 `SegmentSpanListener.segment` 字段（**`Segment` 类型**）中：

```java
segment.setTraceId(traceIdBuilder.toString()); // 记录traceId
```

> [!note] 后续要点
> `SegmentSpanListener` 会把**解析到的所有 TraceSegment 数据都记录到一个 `Segment` 对象中**。**`Segment` 继承了 `Source` 抽象类**——分析完一个 TraceSegment 后，`SegmentSpanListener` 会把 `Segment` 传递给 **`SourceReceiver`** 处理，**其底层封装的 `DispatcherManager` 会根据 Source 类型选择相应的 SourceDispatcher 分发**（呼应第 24 讲）。

##### 25.4.2 exchange：字符串 → id（p236）

**背景**（呼应第 11 讲）：Agent 会定期把 EndpointName、NetworkAddress 等字符串同步到 OAP 生成 id，之后 Agent 生成的 Span 就不再携带字符串而是携带 id。**如果在生成 Span 时 OAP 还未能及时为这些字符串生成 id，Agent 会继续使用字符串填充，后续由 OAP 完成字符串到 id 的转换——这就是 exchange 步骤。**

**`IdExchanger` 接口只定义了一个 `exchange()` 方法**，有两个实现类：

**① `SpanIdExchanger`** 处理 Span 中三种数据的 id 转换：**component、peer、operationName**。核心字段：

```java
private final ServiceInventoryCache serviceInventoryCacheDAO;
private final IServiceInventoryRegister serviceInventoryRegister;
private final IEndpointInventoryRegister endpointInventoryRegister;
private final INetworkAddressInventoryRegister networkAddressInventoryRegister;
private final IComponentLibraryCatalogService componentLibraryCatalogService;
```

以 **peer** 为例：

```java
// 这⾥的 standardBuilder 就是前⾯介绍的 SpanDecorator，⽤于读写SpanObjectV2 中的数据
int peerId = standardBuilder.getPeerId();
// 检测该 SpanObjectV2 的 peer 是否需要进⾏转换
if (peerId == 0 && !Strings.isNullOrEmpty(standardBuilder.getPeer())) {
    // 通过 NetworkAddressInventoryRegister 获取 peer 对应的 id
    peerId =
networkAddressInventoryRegister.getOrCreate(standardBuilder.getPeer(),
            buildServiceProperties(standardBuilder));
    if (peerId == 0) { // 该 peer 字符串没有对应的id
        exchanged = false;
    } else { // 记录 peerId，并清空 peer 字符串
        standardBuilder.toBuilder();
        standardBuilder.setPeerId(peerId);
        standardBuilder.setPeer(Const.EMPTY_STRING);
    }
}
```

> [!note]
> **component 和 endpointName 的 id 转换逻辑类似**。
> **`ReferenceIdExchanger`** 主要处理 **TraceSegmentReference** 中的 **endpointName、parentEndpointName 以及 NetworkAddress** 的 id 转换，逻辑类似。

##### 25.4.3 拷贝到 SegmentCoreInfo 与分派 Span（p237）

exchange 完成后，`SegmentParseV2` 把解析到的 Segment 信息拷贝到 **`segmentCoreInfo`** 暂存。预构建的最后，**根据 TraceSegment 中各个 Span 的类型交给不同的 SpanListener**：

```java
for (int i = 0; i < segmentDecorator.getSpansCount(); i++) {
    SpanDecorator spanDecorator = segmentDecorator.getSpans(i);
    // 针对 TraceSegment 中第⼀个 Span 的处理
    if (spanDecorator.getSpanId() == 0) {
        notifyFirstListener(spanDecorator);
    }
    // 根据 SpanType 处理各个 Span
    if (SpanType.Exit.equals(spanDecorator.getSpanType())) {
        notifyExitListener(spanDecorator);
    } else if (SpanType.Entry.equals(spanDecorator.getSpanType())) {
        notifyEntryListener(spanDecorator);
    } else if (SpanType.Local.equals(spanDecorator.getSpanType())) {
        notifyLocalListener(spanDecorator);
    }
}
```

**`notifyFirstListener()`**：调用所有 `FirstSpanListener.parseFirst()` 处理**第一个 Span**（**只有 `SegmentSpanListener` 实现了该方法**），三步：
1. **检测当前 TraceSegment 是否被成功采样**；
2. **把 `segmentCoreInfo` 中记录的数据拷贝到 `segment` 字段**；
3. **把 `endpointNameId` 记录到 `firstEndpointId` 字段**。

```java
public void parseFirst(SpanDecorator spanDecorator, SegmentCoreInfo
segmentCoreInfo) {
    if (sampleStatus.equals(SAMPLE_STATUS.IGNORE)) {
        return; // 检测是否采样成功
    }
    long timeBucket =
TimeBucket.getSecondTimeBucket(segmentCoreInfo.getStartTime());
    // 将 segmentCoreInfo 中记录的数据全部拷⻉到 Segment 中
    segment.setSegmentId(segmentCoreInfo.getSegmentId());
    segment.setServiceId(segmentCoreInfo.getServiceId());
    segment.setServiceInstanceId(segmentCoreInfo.getServiceInstanceId());
    segment.setLatency((int)(segmentCoreInfo.getEndTime() -
segmentCoreInfo.getStartTime()));
    segment.setStartTime(segmentCoreInfo.getStartTime());
    segment.setEndTime(segmentCoreInfo.getEndTime());
    segment.setIsError(BooleanUtils.booleanToValue(segmentCoreInfo.isError()));
    segment.setTimeBucket(timeBucket);
    segment.setDataBinary(segmentCoreInfo.getDataBinary());
    segment.setVersion(segmentCoreInfo.isV2() ? 2 : 1);
    // 记录 endpointNameId
    firstEndpointId = spanDecorator.getOperationNameId();
}
```

> [!note] endpointNameId 的含义
> 通过前面的分析我们知道：**`endpointNameId` 在 Spring MVC 里对应的是 URL，在 Dubbo 里对应的是 RPC 请求 path 与方法名称的拼接**。

**`notifyEntryListener()`**：调用所有 `EntrySpanListener.parseEntry()`；`SegmentSpanListener.parseEntry()` **只做一件事**——把 endpointNameId 记录到 **`entryEndpointId`** 字段：

```java
entryEndpointId = spanDecorator.getOperationNameId();
```

**`notifyLocalListener()`**：**上述三个 SpanListener 实现类全部都没有实现 `LocalSpanListener` 接口，所以在 trace-receiver-plugin 插件中并不会处理 Local 类型的 Span。**

**`notifyExitListener()`**：**只有 `MultiScopesSpanListener` 实现了 `ExitSpanListener` 接口**（下一讲单独介绍）。

> [!warning] 关键返回值
> **`preBuild()` 方法的返回值是一个 boolean 值，表示 exchange 操作是否已经将全部字符串转换成 id。**

#### 25.5 notifyListenerToBuild（p239）

如果预构建中的 exchange **已经把全部字符串转换成了相应 id**，则通过 `notifyListenerToBuild()` 调用所有 SpanListener 的 **`build()`**。重点看 `SegmentSpanListener`：
1. **检测 TraceSegment 是否已被采样**（只处理被采样的）；
2. **设置 Segment 的 `endpointName` 字段**；
3. **把 Segment 交给 `SourceReceiver` 继续处理**。

#### 25.6 RecordStreamProcessor（p239）

`SourceReceiver` 底层封装的 `DispatcherManager` 会根据 Segment 选择 **`SegmentDispatcher`** 分发。`SegmentDispatcher.dispatch()` 把 Segment 中的数据拷贝到 **`SegmentRecord`** 对象。

**`SegmentRecord` 继承了 `StorageData` 接口**，与 `RegisterSource` 以及 Metrics 的实现类似，**通过注解指明 Trace 数据存储的 index 名称的前缀**（**最终写入的 index 由该前缀以及 TimeBucket 后缀两部分共同构成**）以及各字段对应的 field 名称：

```java
// @Stream 注解的 name 属性指定了 index 的名称(index 前缀)，processor 指定了处理该类型
// 数据的 StreamProcessor 实现
@Stream(name = "segment", processor = RecordStreamProcessor.class...)
public class SegmentRecord extends Record {
    // @Column 注解中指定了该字段在 index 中对应的 field 名称
    @Setter @Getter @Column(columnName = "segment_id") private String segmentId;
    @Setter @Getter @Column(columnName = "trace_id") private String traceId;
    @Setter @Getter @Column(columnName = "service_id") private int serviceId;
    @Setter @Getter @Column(columnName = "service_instance_id") private int
serviceInstanceId;
    @Setter @Getter @Column(columnName = "endpoint_name, matchQuery = true)
private String endpointName;
    @Setter @Getter @Column(columnName = "endpoint_id") private int endpointId;
    @Setter @Getter @Column(columnName = "start_time") private long startTime;
    @Setter @Getter @Column(columnName = "end_time") private long endTime;
    @Setter @Getter @Column(columnName = "latency") private int latency;
    @Setter @Getter @Column(columnName = "is_error") private int isError;
    @Setter @Getter @Column(columnName = "data_binary") private byte[] dataBinary;
    @Setter @Getter @Column(columnName = "version") private int version;
}
```

> [!note] 与第 07 讲呼应
> 这里的 `@Stream(name = "segment")` 就是第 07 讲看到的 **segment 索引前缀 + `segment-yyyyMMdd` 索引**的来源——**最终 Index 由前缀 "segment" + TimeBucket 后缀构成**。父类 **`Record`** 中还定义了一个 **`timeBucket`** 字段（long），对应 field 名称 **`"time_bucket"`**。

**`RecordStreamProcessor`** 的核心功能是为每个 Record 类型创建相应 worker 链（与 `InventoryStreamProcessor`、`MetricsStreamProcessor` 类似）。**在 RecordStreamProcessor 中，每个 Record 类型对应的 worker 链中只有一个 worker 实例 —— `RecordPersistentWorker`**，负责 SegmentRecord 的持久化（**它也继承了 `PersistentWorker`**）。

**`RecordPersistentWorker` 与 `MetricsPersistentWorker` 的两点区别**：

| | MetricsPersistentWorker | RecordPersistentWorker |
| --- | --- | --- |
| 缓存 | `MergeDataCache` | **`NoMergeDataCache`**——**与 MergeDataCache 的唯一区别就是没有提供判断数据是否存在的 `containKey()` 方法**，这样**只提供缓存数据的功能，调用方无法合并重复数据** |
| 批量请求 | 有 `prepareBatchUpdate()` | **Trace 数据没有合并的情况，所以 `RecordDAO` 以及 `IRecordDAO` 接口没有定义 `prepareBatchUpdate()` 方法**，只生成 `IndexRequest` |

```java
public IndexRequest prepareBatchInsert(Model model, Record record) throws
IOException {
    XContentBuilder builder = map2builder(storageBuilder.data2Map(record));
    // ⽣成的是最终 Index 名称，这⾥的 Index 由前缀字符串(即"segment")+TimeBucket 两
// 部分构成
    String modelName = TimeSeriesUtils.timeSeries(model, record.getTimeBucket());
    // 创建 IndexRequest 请求
    return getClient().prepareInsert(modelName, record.id(), builder);
}
```

**与 `MetricsPersistentWorker` 一样，`RecordPersistentWorker` 生成的全部 IndexRequest 会交给全局唯一的 `BatchProcessEsDAO` 实例批量发送到 ES 完成写入。**

> [!question] 自测（第 25 讲）
> 1. trace-receiver-plugin 支持哪两个版本？本讲分析哪个？
> 2. `TraceModuleProvider` 的 prepare() 与 start() 各做什么？
> 3. `SegmentParseV2` 的两个核心字段？`SegmentCoreInfo` 有哪些字段？
> 4. SpanListener 的五个子接口？真正实现类有几个？
> 5. `UniqueId` 与 TraceId 的关系？`SegmentObject` / `SpanObjectV2` 各封装什么？
> 6. `SpanDecorator` 的三个字段？setter 为什么要先 `toBuilder()`？为什么不用 SegmentDecorator 举例？
> 7. 采样逻辑怎么算？sampleRate 是什么量级的配置？
> 8. exchange 步骤解决什么问题？`SpanIdExchanger` 处理哪三种数据？peer 转换失败会怎样？
> 9. `ReferenceIdExchanger` 处理哪些字段？
> 10. Span 按 spanId==0 / Exit / Entry / Local 分别走哪个 notify 方法？
> 11. `parseFirst()` 三步？`parseEntry()` 做什么？Local Span 会被处理吗？
> 12. `preBuild()` 的返回值含义？
> 13. `SegmentRecord` 的 @Stream name 是什么？最终 Index 名怎么构成？
> 14. Record 的 worker 链里有几个 worker？`NoMergeDataCache` 与 `MergeDataCache` 的区别？
> 15. 为什么 IRecordDAO 没有 `prepareBatchUpdate()`？

---

### 第 26 讲 trace-receiver 插件拆解，Trace 蕴含的宝贵信息（下）（p242）

> [!abstract] 本讲主线
> 上一讲留下了 `MultiScopesSpanListener` 这条支线。本讲把它走完：**Entry/Exit Span → `SourceBuilder`（一条调用关系）→ `Source` 对象 → `Dispatcher` → 一堆 Metrics（All / Service / ServiceInstance / Endpoint / Relation）→ `MetricsStreamProcessor`**。**整讲的精髓是：Trace 数据（明细）被"降维"成若干维度的分钟级监控指标**，这才是 Trace 蕴含的最宝贵信息。

#### 26.1 MultiScopesSpanListener 与 SourceBuilder（p242）

`MultiScopesSpanListener` 继承了 **`GlobalTraceIdsListener`、`ExitSpanListener`、`EntrySpanListener` 三个接口**。从 `containsPoint()` 的实现也能看出：它能处理 TraceSegment 中的 **TraceId、Entry 类型 Span、Exit 类型 Span**。

按 `SegmentParseV2` 的解析顺序，依次走 **`parseGlobalTraceId()` → `parseEntry()` → `parseExit()` → `build()`**。

> [!info] 建议复习原书图表：第 242 页 - MultiScopesSpanListener 继承关系图
> **核心结论：一个 Listener 同时实现三个子接口，意味着它一份数据产出多个维度的 Source——这正是"一次解析、多处出指标"的设计。**

**`parseGlobalTraceId()`**：比较简单，把 TraceSegment 中的**第一个 `UniqueId` 拼接成 String 记录到 `traceId` 字段**。

##### 26.1.1 parseEntry()：一条 ref = 一条上游调用关系（p242）

EntrySpan 的 `refs` 字段中记录的一个（或多个）`TraceSegmentReference`，**分别指向上一个（或多个）上游系统的 TraceSegment**，OAP 正是通过它把两个系统的调用关系串联起来。

`parseEntry()` 的核心逻辑：**遍历 EntrySpan.refs 中全部 TraceSegmentReference，为每个生成一个 `SourceBuilder`，记入 `entrySourceBuilders`（List）**，等 `build()` 继续处理。

`SourceBuilder` 记录了**上下游两个系统的基础信息**，核心字段：

```java
// 上游系统的 service 信息、serviceInstance 信息以及 Endpoint 信息
@Getter @Setter private int sourceServiceId;
@Getter @Setter private String sourceServiceName;
@Getter @Setter private int sourceServiceInstanceId;
@Getter @Setter private String sourceServiceInstanceName;
@Getter @Setter private int sourceEndpointId;
@Getter @Setter private String sourceEndpointName;
// 下游系统的 service 信息、serviceInstance 信息以及 Endpoint 信息
@Getter @Setter private int destServiceId;                    // p243
@Getter @Setter private String destServiceName;
@Getter @Setter private int destServiceInstanceId;
@Getter @Setter private String destServiceInstanceName;
@Getter @Setter private int destEndpointId;
@Getter @Setter private int destEndpointId;   // 原文如此，destEndpointName 见下
@Getter @Setter private String destEndpointName;
// 当前系统的组件类型
@Getter @Setter private int componentId;
// 在当前系统中的耗时
@Getter @Setter private int latency;
// 当前系统是否发生 Error
@Getter @Setter private boolean status;
@Getter @Setter private int responseCode;   // 默认为 0
@Getter @Setter private RequestType type;   // 请求类型
// 调用关系中的角色：调用方(Client)、被调用方(Server)还是代理(Proxy)
@Getter @Setter private DetectPoint detectPoint;
// TraceSegment 起始时间所在分钟级时间窗口
@Getter @Setter private long timeBucket;
```

`parseEntry()` 核心代码：

```java
// 记录 TraceSegment 起始的分钟级时间窗口
this.minuteTimeBucket = segmentCoreInfo.getMinuteTimeBucket();
for (int i = 0; i < spanDecorator.getRefsCount(); i++) {
    // 获取 TraceSegmentReference 对应的 ReferenceDecorator
    ReferenceDecorator reference = spanDecorator.getRefs(i);
    SourceBuilder sourceBuilder = new SourceBuilder();
    // 记录上游系统的 serviceId、serviceInstanceId 以及 endpointId
    sourceBuilder.setSourceEndpointId(reference.getParentEndpointId());
    // 这里省略了针对 MQ 组件的特殊处理
    sourceBuilder.setSourceServiceInstanceId(reference.getParentServiceInstanceId());
    sourceBuilder.setSourceServiceId(
        instanceInventoryCache.get(reference.getParentServiceInstanceId()).getServiceId());
    // 记录下游(当前)系统的 serviceId、serviceInstanceId 以及 endpointId
    sourceBuilder.setDestEndpointId(spanDecorator.getOperationNameId());
    sourceBuilder.setDestServiceInstanceId(segmentCoreInfo.getServiceInstanceId());
    sourceBuilder.setDestServiceId(segmentCoreInfo.getServiceId());
    sourceBuilder.setDetectPoint(DetectPoint.SERVER);
    // 记录当前组件的类型
    sourceBuilder.setComponentId(spanDecorator.getComponentId());
    // EntrySpan 和 ExitSpan 都会设置的公共信息封装到 setPublicAttrs 中
    setPublicAttrs(sourceBuilder, spanDecorator);
    entrySourceBuilders.add(sourceBuilder);
}
```

> [!note] 考点：`sourceServiceId` 是怎么来的？
> EntrySpan 只能直接拿到上游的 `parentServiceInstanceId`（来自 `ContextCarrier`），**上游 serviceId 要再通过 `instanceInventoryCache.get(instanceId).getServiceId()` 反查**——这就是"Instance → Service"的二级缓存查找。

##### 26.1.2 parseExit()：一条 ExitSpan = 一条下游调用关系（p244）

`parseExit()` 为每个 ExitSpan 创建 `SourceBuilder`，记录**上游（当前）系统 + 下游系统**的基础信息，填入 `exitSourceBuilders`。与 `parseEntry()` 非常类似：

```java
SourceBuilder sourceBuilder = new SourceBuilder();
// 记录下游系统的 serviceId、serviceInstanceId 以及 endpointId
int peerId = spanDecorator.getPeerId();
int destServiceId = serviceInventoryCache.getServiceId(peerId);
int mappingServiceId = serviceInventoryCache.get(destServiceId).getMappingServiceId();
// 如果存在 mappingServiceId，则更新下游系统的 serviceId（后面 ServiceMapping 小节详述）
sourceBuilder.setDestServiceId(mappingServiceId);
int destInstanceId = instanceInventoryCache.getServiceInstanceId(destServiceId, peerId);
sourceBuilder.setDestEndpointId(spanDecorator.getOperationNameId());
sourceBuilder.setDestServiceInstanceId(destInstanceId);
// 记录当前(上游)系统的 serviceId、serviceInstanceId 以及 endpointId
sourceBuilder.setSourceEndpointId(Const.USER_ENDPOINT_ID);   // 注意：Exit 侧上游 Endpoint 恒为 USER
sourceBuilder.setSourceServiceInstanceId(segmentCoreInfo.getServiceInstanceId());
sourceBuilder.setSourceServiceId(segmentCoreInfo.getServiceId());
sourceBuilder.setDetectPoint(DetectPoint.CLIENT);            // Client 角色
sourceBuilder.setComponentId(spanDecorator.getComponentId());
setPublicAttrs(sourceBuilder, spanDecorator);
exitSourceBuilders.add(sourceBuilder);
// 这里省略了对 DB 慢查询的特殊处理
```

**`parseEntry()` vs `parseExit()` 对照表：**

| 项 | parseEntry（EntrySpan） | parseExit（ExitSpan） |
| --- | --- | --- |
| 数据来源 | `spanDecorator.getRefs(i)`（上游引用） | `spanDecorator.getPeerId()`（下游 peer） |
| `detectPoint` | **`DetectPoint.SERVER`** | **`DetectPoint.CLIENT`** |
| source（上游）Endpoint | `reference.getParentEndpointId()` | **`Const.USER_ENDPOINT_ID`**（固定） |
| dest（下游）serviceId 获取 | 当前 segment 的 `serviceId` | `peerId → serviceInventoryCache.getServiceId() → mappingServiceId` |
| dest instanceId | `segmentCoreInfo.getServiceInstanceId()` | `instanceInventoryCache.getServiceInstanceId(destServiceId, peerId)` |
| 产出集合 | `entrySourceBuilders` | `exitSourceBuilders` |
| 特殊处理（原文省略） | MQ 组件 | DB 慢查询 |

##### 26.1.3 setPublicAttrs()：补名字 + 算 latency（p244）

`SourceBuilder` 里除了 id，还会记录这些 id 对应的**字符串**，都在 `setPublicAttrs()` 中填充（`parseEntry()`/`parseExit()` 都会调用）：

```java
private void setPublicAttrs(SourceBuilder sourceBuilder, SpanDecorator spanDecorator) {
    // 计算 latency，即当前 Span 的时间跨度，后面计算系统延迟的时候会用到
    long latency = spanDecorator.getEndTime() - spanDecorator.getStartTime();
    sourceBuilder.setLatency((int)latency);                       // p245
    // 填充上下游系统中的 serviceName、serviceInstanceName 以及 endpointName
    sourceBuilder.setSourceServiceName(
        serviceInventoryCache.get(sourceBuilder.getSourceServiceId()).getName());
    sourceBuilder.setSourceServiceInstanceName(
        instanceInventoryCache.get(sourceBuilder.getSourceServiceInstanceId()).getName());
    sourceBuilder.setSourceEndpointName(
        endpointInventoryCache.get(sourceBuilder.getSourceEndpointId()).getName());
    sourceBuilder.setDestServiceName(
        serviceInventoryCache.get(sourceBuilder.getDestServiceId()).getName());
    sourceBuilder.setDestServiceInstanceName(
        instanceInventoryCache.get(sourceBuilder.getDestServiceInstanceId()).getName());
    sourceBuilder.setDestEndpointName(
        endpointInventoryCache.get(sourceBuilder.getDestEndpointId()).getName());
}
```

> [!tip] `latency` 是后续所有 Pxx / RespTime 指标的原料
> `latency = endTime - startTime`（毫秒），**它是 P90/P95/P99、Heatmap、RespTime 三类指标唯一的输入**。所以"响应时间"在 SkyWalking 里永远是 **Span 级耗时**，不是 Segment 级。

#### 26.2 build()：SourceBuilder → Source → Metrics（p245）

`MultiScopesSpanListener.build()` 把 `entrySourceBuilders` 和 `exitSourceBuilders` 中的全部 `SourceBuilder` 转换成相应的 **Source 对象**，交给 `SourceReceiver` 走 `MetricsStreamProcessor` 处理。

> [!info] 建议复习原书图表：第 245 页 - 一个 SourceBuilder 生成多个 Source
> **核心结论：`entrySourceBuilders` 中每个 SourceBuilder 会生成多个 Source 对象——一条调用关系同时喂给 All / Service / ServiceInstance / Endpoint / Relation 五类指标。**

> [!info] 建议复习原书图表：第 246 页 - AllDispatcher 转换图
> **核心结论：`AllDispatcher` 把一个 All 对象转换成多个 `AllP*Metrics` 对象（P50/P75/P90/P95/P99）+ 一个 `AllHeatmapMetrics`。**

#### 26.3 All 相关指标：PxxMetrics 的分位数算法（p247）

Metrics 抽象类是所有监控类的父类，只记录**分钟级时间窗口（timeBucket）**。第 24 讲的 JVM 监控涉及 `SumMetrics` 和 `LongAvgMetrics`（分别算 sum 值和平均值）；这里的 **`AllP*Metrics` 继承了 `PxxMetrics`**，`PxxMetrics` 也继承 `Metrics`。

##### 26.3.1 PxxMetrics 核心字段（p248）

```java
// 监控值的精度，默认是 10 毫秒级的监控
@Getter @Setter @Column(columnName = "precision") private int precision;
// 记录当前监控在时间窗口内的全部数据，IntKeyLongValueArray 继承了 ArrayList，
// 其中每个元素都是 IntKeyLongValue 类型
@Getter @Setter @Column(columnName = "detail_group") private IntKeyLongValueArray detailGroup;
// 计算之后的监控结果
@Getter @Setter @Column(columnName = "value", isValue = true, function = Function.Avg)
private int value;
// 分位数，例如 P99Metrics 中该字段值为 99，P90Metrics 中该字段值为 90
private final int percentileRank;
// 用于合并相同监控值，key 为监控值(降精度的)，value 记录了对应的 IntKeyLongValue 对象
private Map<Integer, IntKeyLongValue> detailIndex;
```

`detailIndex` 和 `detailGroup` 中的元素都是 **`IntKeyLongValue`（KV 结构）**：**key 是降精度的监控值，value 是该监控值在当前时间窗口中出现的次数**。

> [!note] 为什么要"降精度"？
> 如果不降精度，1000ms 和 1001ms 就是两个桶，内存与 `detailGroup` 长度都会爆炸。**`index = value / precision`（默认 precision=10，即 10ms 一档）**，把连续耗时离散成有限个桶，从而能用极小的内存存下整个分布——这是 SkyWalking 能算分位数的关键前提。

##### 26.3.2 combine()：合并一个监控点（p248）

```java
public final void combine(@SourceFrom int value, @Arg int precision) {
    this.precision = precision;               // 确定监控精度，默认为 10，即 10 毫秒级别
    if (detailIndex == null) {                // 初始化 detailIndex 这个 Map
        detailIndex = new HashMap<>();
        detailGroup.forEach(element -> detailIndex.put(element.getKey(), element));
    }
    int index = value / precision;            // 降精度
    IntKeyLongValue element = detailIndex.get(index);
    if (element == null) {                    // 创建 IntKeyLongValue 对象
        element = new IntKeyLongValue();
        element.setKey(index);
        element.setValue(1);
        // 记录到 detailGroup 和 detailIndex 集合中         // p249
        detailGroup.add(element);
        detailIndex.put(element.getKey(), element);
    } else {
        element.addValue(1);                  // 递增 value
    }
}
```

> [!info] 建议复习原书图表：第 249 页 - combine() 执行过程示例（两幅图）
> **核心结论：第一次出现某个桶（如 latency=850ms → index=85）时新建 `IntKeyLongValue` 同时写入 `detailIndex`/`detailGroup`；再次出现（如 300ms → index=30）时只 `addValue(1)` 递增计数。**

##### 26.3.3 calculate()：算分位数（p250）

先明确 Pxx 的含义：**以 P90 为例，P90 就是在一个监控序列中找到一个最小的值，大于序列中 90% 的监控值。**

```java
public final void calculate() {
    Collections.sort(detailGroup);            // 排序 detailGroup（按降精度后的 key）
    // 计算该窗口监控点的总个数
    int total = detailGroup.stream().mapToInt(element -> (int)element.getValue()).sum();
    // 查找指定分位数的位置
    int roof = Math.round(total * percentileRank * 1.0f / 100);
    int count = 0;
    for (IntKeyLongValue element : detailGroup) {
        // 累加监控点个数，直至到达(或超过) roof 值，此时的监控值即为指定分位数监控值
        count += element.getValue();
        if (count >= roof) {
            value = element.getKey() * precision;   // 还原精度
            return;
        }
    }
}
```

> [!info] 建议复习原书图表：第 250 页 - P90 计算示例
> **核心结论：排序 → 求 total → `roof = round(total * 90 / 100)`（示例得 9）→ 累加 count 直到 `count >= roof` → `value = key * precision`（图中 100 * 10 = 1000ms）。这是"按计数累加找分位点"的经典实现，不是精确排序取第 N 个。**

> [!warning] 易错：`roof` 用的是 `Math.round` 且 `count >= roof` 就退出
> 这意味着分位数是**近似值**，且当总数很小时（例如 total=1、P99 时 roof=1）会直接取最小桶。**SkyWalking 的分位数是"降精度 + 计数累加"的近似算法，不是精确 percentile。**

##### 26.3.4 AllP*Metrics 的存储（p251）

每个 `AllP*Metrics` 在 ES 中有四个对应的 Index：

```
all_p*-20200115
all_p*_hour-20200115
all_p*_day-20200115
all_p*_month-202001
```

`AllP*Metrics.id()` **直接返回其所在的时间窗口**：

```java
public String id() {
    return String.valueOf(getTimeBucket());
}
```

> [!note] 为什么这里要专门讲 `equals()`/`hashCode()`
> `MetricsAggregateWorker` 和 `MetricsPersistentWorker` 用 `Map.containKey()` 判断是否合并，最终落到 **Metrics 实现的 `hashCode()`/`equals()`**。**多数 Metrics 的 `equals()` 比较的字段就是 `id()` 中用于构成 Document Id 的字段**：
> - `AllP*Metrics.equals()` → 只比 **timeBucket**（同一窗口全部 Service 合并成一个 Document）；
> - `InstanceJvmOldGcTimeMetrics`（第 24 讲）→ 比 **serviceInstanceId + timeBucket**。

`AllP90Metrics` 在 ES 中的 Document 示例：

```json
{
  "_index": "all_p90-20191209",      # Index 名称
  "_type": "type",                   // p252
  "_id": "201912091056",             # Document Id
  "_version": 2,
  "_score": 1,
  "_source": {
    "precision": 10,                 # 精度，10ms 精度
    "time_bucket": 201912091056,     # 时间窗口
    "value": 2010,                   # 计算之后的 value 值，即 P90 值
    "detail_group": "200,1|201,1"    # 该时间窗口内的全部监控数据(10ms 精度)
  }
}
```

> [!tip] `detail_group` 的存储格式
> `"200,1|201,1"` = 若干 `key,value` 用 `|` 分隔：**key=200（降精度后）出现 1 次；key=201 出现 1 次**。真实值 = key × precision。

##### 26.3.5 AllHeatmapMetrics 与 ThermodynamicMetrics（p252）

`AllDispatcher` 除了生成多个 `AllP*Metrics`，还会生成一个 **`AllHeatmapMetrics`**，提供热图（Heatmap）功能。核心逻辑在父类 **`ThermodynamicMetrics`**：**将监控点按 latency 分成多个区间，每个区间跨度 100ms，总共 20 个区间，统计每个区间中监控点的个数。**

```java
@Getter @Setter @Column(columnName = STEP) private int step = 0;        // 每个区间的时间跨度，默认 100ms
@Getter @Setter @Column(columnName = NUM_OF_STEPS) private int numOfSteps = 0; // 区间总数，默认 20
// 记录每个区间中监控点的个数；IntKeyLongValue 中 key 是区间编号，value 是该区间点的个数
@Getter @Setter @Column(columnName = DETAIL_GROUP, isValue = true)
private IntKeyLongValueArray detailGroup = new IntKeyLongValueArray(30);
// key 是区间编号，value 是区间对应的 IntKeyLongValue 对象，用于快速查找区间数据
private Map<Integer, IntKeyLongValue> detailIndex;
```

| | PxxMetrics | ThermodynamicMetrics |
| --- | --- | --- |
| key 含义 | **降精度后的耗时**（`value/precision`） | **区间编号** |
| 分档 | precision（默认 10） | step（默认 100ms）× numOfSteps（默认 20）→ 覆盖 0~2000ms |
| `calculate()` | 有实现（算分位数） | **空实现**（结果已存在 `detailGroup` 中，无需单独计算） |
| `detailGroup` 初值 | 默认 | `new IntKeyLongValueArray(30)` |

> [!warning] 20 × 100ms = 2s
> 默认只有 20 个区间，覆盖 0~2000ms，**超过 2s 的耗时如何归桶本讲未说明**（原文未展开），复习时留意这是 Heatmap 的一个隐含限制。

#### 26.4 Service 相关指标（p253）

`entrySourceBuilders` 中每个 `SourceBuilder` 还会生成一个 **Service 对象**，`ServiceDispatcher` 把一个 Service 对象转换成多个 Metrics 对象。

> [!info] 建议复习原书图表：第 253 页 - ServiceDispatcher 转换图 / ServiceP*Metrics 继承图
> **核心结论：Service 维指标共四类 —— `ServiceP*Metrics`（分位数）、`ServiceCpmMetrics`（吞吐）、`ServiceSlaMetrics`（成功率）、`ServiceRespTimeMetrics`（平均响应）。**

##### 26.4.1 ServiceP*Metrics（p253）

与 `AllP*Metrics` 一样继承 `PxxMetrics`，**不同之处只有两点**：

| | AllP*Metrics | ServiceP*Metrics |
| --- | --- | --- |
| Index 名 | `all_p*-20200115` 等 | `service_p*-20200115` / `service_p*_hour-…` / `service_p*_day-…` / `service_p*_month-20200115` |
| Document Id | `timeBucket` | **`serviceId + timeBucket`** |

**这就是"计算维度"的差别**：`ServiceP90Metrics` 把同一时间窗口内、**同一 Service** 的 P90 合并到一个 Document；`AllP90Metrics` 则把同一时间窗口内**全部 Service** 的 P90 合并到一个 Document。

> [!warning] 原文细节差异
> Service 系列月索引写的是 `service_p*_month-20200115`（带日），而 All 系列写的是 `all_p*_month-202001`（只到月）。**这是原文表述不一致，按原文保留，实际以代码为准。**

##### 26.4.2 ServiceCpmMetrics 与 CPMMetrics（p254）

`ServiceCpmMetrics` 统计**一个 Service 一分钟请求的次数**。SkyWalking 还会统计 **ServiceInstance、Endpoint、Relation 的 cpm**，它们都继承 **`CPMMetrics`**。

`CPMMetrics` 两个核心字段：

| 字段 | 类型 | 含义 | 计算位置 |
| --- | --- | --- | --- |
| `total` | long | 请求总量 | `combine()` 中累加 |
| `value` | long | **total / 分钟数** | `calculate()` 中完成 |

`ServiceCpmMetrics` 对应的 Index：

```
service_cpm-20200115
service_cpm_hour-20200115
service_cpm_day-20200115
service_cpm_month-202001
```

Document Id 同样由 **ServiceId + timeBucket** 构成（后续 `ServiceSlaMetrics`、`ServiceRespTimeMetrics` 皆是如此）。

> [!note] CPM = Call Per Minute
> **所有 CPMMetrics 实现的核心逻辑完全一样，区别只在 Index 名称与 Document Id 的构成。**这是复习时能"一通百通"的点。

##### 26.4.3 ServiceSlaMetrics 与 PercentMetrics（p254）

**Sla（Service Level Agreement，服务等级协议）** 对互联网公司来说就是**服务可用性的保证**，一般用百分比表示：值越大 = 可用时间越长、服务更可靠、停机时间越短。

SkyWalking 不仅算 Service 的 Sla，还算 **ServiceInstance、Endpoint 的 Sla**，它们都继承 **`PercentMetrics`**：

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `total` | long | 请求总量 |
| `match` | long | **正常请求**（`EntrySpan.isError = true`）的总量 |
| `percentage` | — | **`match * 10000 / total`**（即 sla 值，在 `calculate()` 中完成） |

`combine()` 合并两个 PercentMetrics 时，实际就是**累加 total 与 match 两个字段**。

> [!warning] 原文矛盾标注（重要）
> 原文写的是"**match 字段记录了正常请求（`EntrySpan.isError = true`）的总量**"。按语义 `isError = true` 表示**出错**，与"正常请求"矛盾。**此处原文表述存在歧义/笔误，按字面保留，复习时以"match 为分子、total 为分母、percentage = match*10000/total"这一公式为准。**

> [!note] Sla 为什么要 ×10000？
> `percentage = match * 10000 / total`，用整数存**万分比**（如 9999 表示 99.99%），避免浮点，与 ES 中 int 存储一致。

##### 26.4.4 ServiceRespTimeMetrics（p255）

统计 Service 的响应时间，**继承 `LongAvgMetrics`**（与第 24 讲的 `InstanceJvmOldGcTimeMetrics` 基本类似）：

| 字段 | 含义 |
| --- | --- |
| `summation` | 一个 Service 在一个时间窗口内的**总耗时** |
| `count` | 请求个数（即监控点的个数） |
| `value` | **`summation / count`**，即平均响应耗时 |

#### 26.5 ServiceInstance / Endpoint 相关指标（p255）

| 维度 | 指标类 | 衡量角度 |
| --- | --- | --- |
| **ServiceInstance** | `ServiceInstanceSlaMetrics`、`ServiceInstanceRespTimeMetrics`、`ServiceInstanceCpmMetrics` | Sla、响应时间、每分钟请求数 |
| **Endpoint** | `EndpointSlaMetrics`、`EndpointAvgMetrics`、`EndpointCpmMetrics`、`EndpointP*Metrics` | Sla、平均响应时间、cpm、多个分位数 |

计算方式在 Service 小节已详述，不再重复。**关键区别是 Index 名称变化与 Document Id 变化：**

- ServiceInstance 指标：Document Id = **`InstanceId + timebucket`**
- Endpoint 指标：Document 中**除了监控数据本身，还会记录关联的 `serviceId` 和 `serviceInstanceId`**

> [!tip] Endpoint 指标为什么要带 serviceId / serviceInstanceId？
> 因为**同一个 Endpoint 名（如 `/user/list`）可能属于多个 Service**，只靠 endpointName 无法唯一定位，必须带上 service 维度，UI 才能正确下钻。

#### 26.6 Relation 指标：Server 端与 Client 端（p256）

`entrySourceBuilders` 中的 `SourceBuilder` 会生成**三个 Relation 类型的 Source 对象**：

| Relation 类型 | 含义 |
| --- | --- |
| `ServiceRelation` | 某两个 **Service** 之间的调用关系 |
| `ServiceInstanceRelation` | 某两个 **ServiceInstance** 之间的调用关系 |
| `EndpointRelation` | 某两个 **Endpoint** 之间的调用关系 |

以 `ServiceRelation` 为例，指标按**生成位置**分成 **Server 端**和 **Client 端**两类：

- **Server 类型指标**：产生位置 = 被调系统（接收请求者）的 **EntrySpan**
- **Client 类型指标**：产生位置 = 调用系统（发起请求者）的 **ExitSpan**

> [!info] 建议复习原书图表：第 256~257 页 - Relation 指标 Server/Client 分类图
> **核心结论：`entrySourceBuilders`（EntrySpan 的处理结果）只会生成 Server 端 Relation 指标；`exitSourceBuilders`（ExitSpan 的处理结果）只会生成 Client 端 Relation 指标。两类互不交叉。**

以 **`ServiceRelationServerCpmMetrics`** 为例：表示**上游系统（sourceService）每分钟调用下游系统（destService）的次数**，继承 `CPMMetrics`，核心计算方式同上。关键在于 **Document Id 的格式**：

```
timebucket_sourceServiceId_destServiceId
```

> [!tip] 这个 Document Id 的信息量
> 一眼就能读出：**哪个上游系统、在哪个时间段、调用了哪个下游系统、多少次**。Relation 系列指标全部沿用这个三段式结构。

`exitSourceBuilders` 生成的 Client 端 Relation 指标原文未展开（可参考源码自行分析）。

#### 26.7 ServiceMappingSpanListener：peer → Service 的绑定（p257）

**问题背景**：Agent 创建 ExitSpan 时，只知道下游系统的 **peer 信息（remotePeer 或 peerId）**。在 `MultiScopesSpanListener.parseExit()` 中通过下面这段代码把 peerId 转换成下游系统的 ServiceId：

```java
// 获取 peerId 在 service_inventory 中对应的 id
int destServiceId = serviceInventoryCache.getServiceId(peerId);
// 在 ServiceInventory 中有一个 mappingServiceId 字段，记录了 peerId 关联的真正 Service 的 Id
int mappingServiceId = serviceInventoryCache.get(destServiceId).getMappingServiceId();
```

**把 peerId 与对应 Service 的 serviceId 关联起来的逻辑，就在 `ServiceMappingSpanListener` 中。**

> [!info] 建议复习原书图表：第 257 页 - ServiceMappingSpanListener 继承关系图
> **核心结论：这个 Listener 只做一件事——发现"地址(peer) 实际对应哪个真实服务"，并把映射写回 `service_inventory`。**

**原理**：`TraceSegmentRef` 指向上一个 TraceSegment，而上一个 TraceSegment 的基本信息被封装成 **`ContextCarrier`** 随请求一起传递过来。**上游系统的 Agent 在 ExitSpan 中创建 ContextCarrier 时，会把下游系统的 peerId（或 peer 字符串）一起带上**。因此从 `SegmentReference` 中拿到的 peerId **即为当前服务暴露的地址对应的 peerId**，把它与当前服务的 ServiceId 绑定即可。

`parseEntry()` 实现：

```java
if (spanDecorator.getRefsCount() > 0) {
    for (int i = 0; i < spanDecorator.getRefsCount(); i++) {
        // 获取 peerId (即 addressId) 对应的 serviceId
        int serviceId = serviceInventoryCache.getServiceId(     // p258
            spanDecorator.getRefs(i).getNetworkAddressId());
        // 获取 addressId 关联的 serviceId，发现不一致则创建 ServiceMapping 记录下来，等待更新该关联关系
        int mappingServiceId = serviceInventoryCache.get(serviceId).getMappingServiceId();
        if (mappingServiceId != segmentCoreInfo.getServiceId()) {
            ServiceMapping serviceMapping = new ServiceMapping();
            serviceMapping.setServiceId(serviceId);
            // 将 peerId (即 addressId) 与当前 serviceId 进行关联
            serviceMapping.setMappingServiceId(segmentCoreInfo.getServiceId());  // p259
            serviceMappings.add(serviceMapping);
        }
    }
}
```

`build()` 实现比较简单：**根据 `serviceMappings` 集合的记录更新 `service_inventory` 索引中的映射关系**（原文未展开）。

> [!note] 为什么需要 ServiceMapping？
> 比如请求走 **Nginx/网关** 时，Agent 看到的 peer 是网关地址，但真实后端服务是另一个。**没有 mapping，拓扑图上就会出现一个"假服务"节点**。有了 ServiceMapping，才能把"地址节点"折叠到"真实服务节点"上。

> [!question] 自测（第 26 讲）
> 1. `MultiScopesSpanListener` 继承了哪三个接口？`containsPoint()` 说明它能处理什么？
> 2. `parseGlobalTraceId()` 做什么？
> 3. `SourceBuilder` 记录了哪些信息？`detectPoint` 有哪几种取值？
> 4. `parseEntry()` 中上游 serviceId 是怎么得到的？为什么不能直取？
> 5. `parseExit()` 中 `sourceEndpointId` 为什么是 `Const.USER_ENDPOINT_ID`？
> 6. `setPublicAttrs()` 干什么？`latency` 怎么算？
> 7. `PxxMetrics` 的五个核心字段？`IntKeyLongValue` 的 key/value 各是什么？
> 8. `combine()` 的三步？为什么要 `value / precision`？
> 9. `calculate()` 的四步？`roof` 怎么算？最终 `value` 怎么还原？
> 10. `AllP*Metrics.id()` 返回什么？`equals()` 比较什么？为什么这两个要一致？
> 11. `detail_group` 字符串 `"200,1|201,1"` 怎么读？
> 12. `ThermodynamicMetrics` 的 step / numOfSteps 默认值？`calculate()` 为什么是空的？
> 13. `CPMMetrics` 的 total 与 value 分别在哪个方法里算？
> 14. `PercentMetrics` 的 total / match / percentage 关系？Sla 用万分比的意义？
> 15. `ServiceRespTimeMetrics` 继承谁？value 怎么算？
> 16. ServiceInstance / Endpoint 指标的 Document Id 各由什么构成？Endpoint 的 Document 还多记了什么？
> 17. Server 端 Relation 与 Client 端 Relation 分别由哪个集合生成？对应哪种 Span？
> 18. `ServiceRelationServerCpmMetrics` 的 Document Id 格式？
> 19. `ServiceMappingSpanListener` 解决什么问题？peerId 从 `SegmentReference` 的哪个字段拿？

---

### 第 27 讲 实战入门 GraphQL，如何将 REST API 换成 GraphQL（p260）

> [!abstract] 本讲主线
> 从本讲开始进入 **query-graphql-plugin**。Rocketbot UI 查询 Trace 数据和 JVM 监控数据的请求，**最终都会路由到 query-graphql-plugin 处理**。本讲先把 GraphQL 与 GraphQL Java（以及 GraphQL Java Tools）这套**前置工具**讲透：类型系统 → Schema → DataFetcher → Java Tools 的 Resolver 映射。

#### 27.1 GraphQL 简介（p260）

GraphQL 是**一个用于 API 的查询语言**，是一个**使用基于类型系统来执行查询的服务端运行时**。**它没有和任何特定数据库或存储引擎绑定**，对服务端 API 中的数据提供了一套易于理解的完整描述，使客户端能**准确获得它需要的数据且没有任何冗余**，也让 API 更容易随时间演进。

| 好处 | 含义 |
| --- | --- |
| **可描述** | 你获取的都是你想要的数据，**不多也不会少** |
| **分级** | 天然遵循对象间的关系，**一个请求即可获取一个对象及其相关对象** |
| **强类型** | 用 GraphQL 类型系统清晰、准确描述数据，确保服务器返回的数据与查询一致 |
| **跨语言** | 不绑定于某一特定语言 |
| **兼容性** | 不限于某一特定存储平台，可方便接入已有存储、代码，甚至连接第三方 API |

> [!note] 为什么 SkyWalking 选 GraphQL 而不是 REST？
> UI 一屏要同时拿"服务列表 + 各服务 CPM/Sla/P99 + 拓扑关系"，**REST 要么多请求、要么过度返回**；GraphQL 一次请求按需取字段，天然契合"指标维度极多、每屏只取一部分"的可观测性场景。

#### 27.2 GraphQL 类型系统（p260）

> [!warning] 本讲定位
> 原文明确：**本课时不是一篇完整的 GraphQL Java 教程**，只重点介绍 query-graphql-plugin 涉及的 GraphQL 知识点。

GraphQL 的类型系统与 Java 的类型系统非常相似，主要有 **6 种类型**：

| # | GraphQL 类型 | 类比 | GraphQL Java 中的对应类型 |
| --- | --- | --- | --- |
| 1 | **Scalar** | Java 中的基本变量 | — |
| 2 | **Object** | Java 中的对象 | `GraphQLObjectType` |
| 3 | **Interface** | Java 中的接口 | `GraphQLInterfaceType` |
| 4 | **Union** | C++ 中的 Union（Java 无对应） | `GraphQLUnionType` |
| 5 | **InputObject** | 封装方法参数 | `GraphQLInputObjectType` |
| 6 | **Enum** | Java 中的枚举 | — |

**Object 示例（Book）**（p261）：

```graphql
type Book {
    id: ID          # 编号
    name: String    # 书名
    pageCount: Int  # 页数
    author: Author  # 作者
}
```

**Interface 示例**：

```graphql
interface ComicCharacter {
    name: String;
}
```

**Union 示例**（p262）：

```graphql
type Cat {
    name: String;
    lives: Int;
}
type Dog {
    name: String;
    bonesOwned: int;
}
union Pet = Cat | Dog
```

> [!tip] Interface / Union 怎么拿到真实类型？
> 使用 Interface 或 Union 时，**如果需要获取对象真实类型，可以通过 `TypeResolver` 进行判断**。

**InputObject**：主要用于**封装方法参数**，Schema 定义与 Object 类似，**主要区别是将 `type` 关键字换成 `input` 关键字**。

#### 27.3 GraphQL Java 基础入门（p262）

SkyWalking OAP 的 query-graphql-plugin 也用 GraphQL 开发其 API。

##### 27.3.1 定义 GraphQL Schema（p262）

**类比：使用数据库存储数据之前需要先建表**，GraphQL Java 服务端要响应用户请求，也需要定义一个描述数据的结构，即 **GraphQL Schema**。一般把 Schema 单独放到 `resources` 目录下。以图书信息管理为例，`resources/book.graphql`：

```graphql
type Book {
    id: ID          # 编号
    name: String    # 书名
    pageCount: Int  # 页数
    author: Author  # 作者
}
type Author {
  id: ID            # 作者编号
  firstName: String # 作者姓名
  lastName: String
}
type QueryBook {
    # getById() 类似于 Java 方法，根据 Id 查询书籍信息     // p263
    # id 是方法参数，ID 是类型，"!" 表示非空
    # Book 是返回值类型，这里返回的是一个 Book 对象
    getById(id: ID!): Book
    # 查询 Book 列表
    list: [Book]
}
```

> [!note] 三个类型的角色分工
> `Book` / `Author` **类似于普通的 JavaBean**；`Query` **类似于 Java 中的接口定义**（查询入口）。
> 语法要点：`ID!` 的 `!` 表示**非空**；`[Book]` 表示**列表**。

##### 27.3.2 加载 GraphQL Schema 文件（p263）

```java
@Component
public class GraphQLProvider {
    private GraphQL graphQL;
    @Bean
    public GraphQL graphQL() {
        return graphQL;
    }
    @PostConstruct
    public void init() throws IOException {
        // 读取 GraphQL Schema 文件并创建 GraphQL 实例，
        // 该 GraphQL 实例会通过上面的 graphQL() 方法暴露给 Spring，
        // 默认情况下，请求到 "/graphql" 这个 path 上的请求都会由该 GraphQL 实例处理
        URL url = Resources.getResource("book.graphqls");
        String sdl = Resources.toString(url, Charsets.UTF_8);
        GraphQLSchema graphQLSchema = buildSchema(sdl);
        this.graphQL = GraphQL.newGraphQL(graphQLSchema).build();
    }
    private GraphQLSchema buildSchema(String sdl) {
        // GraphQL Schema 文件被解析之后，就是这里的 TypeDefinitionRegistry 对象
        TypeDefinitionRegistry typeRegistry = new SchemaParser().parse(sdl);
        // 注册 DataFetcher，DataFetcher 的介绍以及 buildWiring() 方法实现在后面马上会进行介绍
        RuntimeWiring runtimeWiring = buildWiring();
        SchemaGenerator schemaGenerator = new SchemaGenerator();
        // 将 GraphQL Schema 中定义的与 DataFetcher 关联起来
        return schemaGenerator.makeExecutableSchema(typeRegistry, runtimeWiring);
    }
    // 这里是省略 buildWiring() 方法
}
```

**四个新类型速记：**

| 类型 | 作用 |
| --- | --- |
| **`GraphQL`** | 默认处理 **`/graphql`** 这个 path 上的全部请求 |
| **`TypeDefinitionRegistry`** | GraphQL Schema 文件的**解析结果** |
| **`SchemaGenerator`** | 关联 `TypeDefinitionRegistry` 与后面介绍的 `DataFetcher`，生成 `GraphQLSchema` 对象 |
| **`RuntimeWiring`** | DataFetcher 注册到这里，具体注册方式在 `buildWiring()` 方法中 |

> [!warning] 原文笔误保留
> 示例注释里写的是 `Resources.getResource("book.graphqls")`，而前文说文件名是 `book.graphql`；`buildWiring()` 的注释原文写作"这哪是省略 buildWiring() 方法"。**按原文保留，实际使用时两者需一致。**

##### 27.3.3 关联 DataFetcher（p264）

**`DataFetcher` 是 GraphQL Java 服务端中比较重要的概念之一**，核心功能是：**获取查询字段的相应数据**。

```java
public interface DataFetcher<T> {
    // DataFetchingEnvironment 中记录了很多信息，例如：
    // 该 DataFetcher 对应的字段以及类型、查询的外层对象以及根对象、当前上下文信息等等一系列信息
    T get(DataFetchingEnvironment dataFetchingEnvironment) throws Exception;
}
```

在 `GraphQLProvider.buildWiring()` 中，为 `Query.getById` 方法与 `Book.author` 字段绑定自定义 DataFetcher：

```java
@Autowired
GraphQLDataFetchers graphQLDataFetchers;
private RuntimeWiring buildWiring() {
    return RuntimeWiring.newRuntimeWiring()
            // 将 Query.getById 与 getBookByIdDataFetcher() 方法返回的 DataFetcher 实现关联
            .type(newTypeWiring("Query").dataFetcher("getById",
                            graphQLDataFetchers.getBookByIdDataFetcher())
                            .dataFetcher("list", graphQLDataFetchers.listDataFetcher()))
            // 将 Book.author 字段与 getBookByIdDataFetcher() 方法返回的 DataFetcher 实现关联
            .type(newTypeWiring("Book").dataFetcher("author",
                            graphQLDataFetchers.getAuthorDataFetcher()))
            .build();
}
```

`GraphQLDataFetchers` 用 `books` 和 `authors` 两个集合模拟数据源：

```java
@Component
public class GraphQLDataFetchers {
    private static List<ImmutableMap<String, String>> books = Arrays.asList(
            ImmutableMap.of("id", "book-1","name", "Harry Potter and the
Philosopher's Stone","pageCount", "223","authorId", "author-1"),
    );
    private static List<ImmutableMap<String, String>> authors = Arrays.asList(   // p265
            ImmutableMap.of("id", "author-1","firstName", "Joanne","lastName", "Rowling"),
    );
    public DataFetcher getBookByIdDataFetcher() {
        return dataFetchingEnvironment -> {
            // 获取 id 参数，然后根据 id 查找 books 集合并返回相应的 Book 信息
            String bookId = dataFetchingEnvironment.getArgument("id");
            return books.stream().filter(book -> book.get("id").equals(bookId))
                    .findFirst().orElse(null);
        };
    }
    public DataFetcher getAuthorDataFetcher() {
        return dataFetchingEnvironment -> {
            // DataFetcher 会按照 GraphQL Schema 定义从外层向内层调用
            // 这里可以直接通过 DataFetchingEnvironment 获取外层 DataFetcher 查找到的数据(即关联的 Book)
            Map<String, String> book = dataFetchingEnvironment.getSource();
            String authorId = book.get("authorId");   // 根据 authorId 查找作者信息
            return authors.stream().filter(author -> author.get("id").equals(authorId))
                    .findFirst().orElse(null);
        };
    }
    public DataFetcher listDataFetcher() {
       return dataFetchingEnvironment -> books;
    }
}
```

> [!tip] DataFetcher 的调用顺序（考点）
> **DataFetcher 会按照 GraphQL Schema 定义从外层向内层调用**。内层通过 `dataFetchingEnvironment.getSource()` 拿到外层的查询结果（这里是 `Book`），再用 `book.get("authorId")` 去查 `Author`。**这就是 GraphQL "分级"特性的运行时实现——一次请求，逐层 Fetcher。**

##### 27.3.4 PropertyDataFetcher（p265）

**GraphQL Schema 中的每个字段都会关联一个 DataFetcher**。如果未通过 RuntimeWiring 明确关联自定义 DataFetcher，**会默认关联 `PropertyDataFetcher`**。`PropertyDataFetcher` 有多种方式从外层结果中为关联字段查找正确的值：

1. 如果外层查找结果为 **null**，则直接返回 null，否则执行步骤 2；
2. 通过 **function** 从外层查询结果中提取对应字段值，该 function 是在 `PropertyDataFetcher` **初始化时指定**，若未指定 function 则执行步骤 3；
3. 如果外层查询结果为 **Map**，则从该 Map 中直接获取字段值；
4. 如果外层查询结果是 **Java 对象**，则调用相应的 **getter** 方法获取字段值。

> [!info] 建议复习原书图表：第 265 页 - Demo 项目核心逻辑图
> **核心结论：Schema(.graphqls) → `SchemaParser` → `TypeDefinitionRegistry`；DataFetcher → `RuntimeWiring`；两者经 `SchemaGenerator.makeExecutableSchema()` 合成 `GraphQLSchema` → `GraphQL` 实例 → 挂载到 `/graphql`。**

##### 27.3.5 启动与验证（p266）

启动该 Spring 项目后，可以用 **GraphQL Playground** 工具访问 `/graphql`，传入查询 Book 的请求。

> [!info] 建议复习原书图表：第 266~267 页 - GraphQL Playground 查询截图
> **核心结论：GraphQL 请求就是一个 HTTP POST + JSON body，body 里只有一个 `query` 字段（字符串形式的查询 DSL）；字段层级就是返回 JSON 的层级。**

点击 **COPY CURL** 按钮可获得相应 curl 命令：

```bash
curl 'http://localhost:8080/graphql' -H 'Content-Type: application/json' --data-binary '{"query":"\n{\n      getById(id:\"book-1\") {\n        id\n        name\n        pageCount\n        author{\n        \tfirstName\n        \tlastName\n        }\n    }\n}"}' --compressed
```

#### 27.4 GraphQL Java Tools 入门（p267）

**痛点**：用 GraphQL Java 开发服务端 API 时，**需要手写前面介绍的 DataFetcher 实现、GraphQLSchema 解析逻辑以及 GraphQL 对象的实例化过程**。

**GraphQL Java Tools** 能屏蔽底层 GraphQL Java 中的复杂概念和重复代码：

- 能从 GraphQL Schema 定义（即 `.graphqls` 文件）中**构建出相应的 Java POJO 类型对象**；
- 会**读取 classpath 下所有以 `.graphqls` 为后缀名的文件**，然后创建 GraphQL Schema 对象；
- **GraphQL Java Tools 也是依赖于 GraphQL Java 实现的**。

##### 27.4.1 扩展 Query 与定义 Mutation（p268）

沿用图书管理 demo，`Book`、`Author`、`Query` 三种类型保持不变。**Query 接口是 GraphQL 查询的入口**，可以通过 `extend` 的方式扩展 Query：

```graphql
extend type Query{                    # 扩展 Query
    getAuthorById(id: ID!): Author    # 根据 id 查询作者信息
}
```

Schema 中还可以定义 **Mutation 类型作为修改数据的入口**：

```graphql
type Mutation {
    createBook(input : BookInput!) : Book!
    createAuthor(firstName:String!, lastName:String!) : ID!
}
input BookInput {   # input 表示入参
    name : String!
    pageCount : String!
    authorId: String!
}
```

> [!note] 为什么必须有 `input` 类型？
> **GraphQL 中返回类型和输入类型（input）是不能共用的**，所以这里引入 `BookInput` 并加 `input` 后缀加以区分（`Book` 用于返回，`BookInput` 用于入参）。

##### 27.4.2 POJO 映射与 Resolver（p268）

GraphQL Java Tools 可以将 GraphQL 对象的方法和字段映射到 Java 对象：**一般情况下可以通过 POJO 的字段或相应的 getter 方法完成字段读取；对于复杂字段，则需要定义相应的 Resolver 实现。**

```java
public class Book {
    private String id;
    private String name;
    private int pageCount;
    private String authorId;
    // 省略 getter/setter 方法
}
public class Author {
    private String id;
    private String firstName;
    private String lastName;
}
public class BookInput {        // p269
    private String name;
    private int pageCount;
    private String authorId;
}
```

`Book.java` 的 `authorId` 字段与 Schema 中 `Book.author` 字段**无法直接完成映射**，需要一个 `GraphQLResolver` 完成转换：

```java
@Component
class BookResolver implements GraphQLResolver<Book> {
    @Autowired
    private AuthorService authorService;
    public Author author(Book book) {
        return authorService.getAuthorById(book.getAuthorId());
    }
}
```

> [!note] 映射优先级（考点）
> GraphQL Java Tools 把 Java 对象映射成 GraphQL 对象时，**首先尝试使用相应 `GraphQLResolver` 的相应方法**（示例中的 `author()` 方法），**只有在 GraphQLResolver 中没有对应方法时，才会使用相应的 getter 方法或直接访问字段**。
> 另外：**被映射的 Java 对象需要作为参数传入**（`author(Book book)`）。

##### 27.4.3 Query / Mutation 的 Resolver 接口（p269）

Schema 中定义的 `Query` 和 `Mutation` 是 GraphQL 查询和修改数据的入口，它们对应的 Resolver 实现需要实现 **`GraphQLQueryResolver`** 或 **`GraphQLMutationResolver`**：

```java
public interface BookService extends GraphQLQueryResolver, GraphQLMutationResolver {
    Book getBookById(String id);
    List<Book> list();
    Book createBook(BookInput input);
}
public interface AuthorService extends GraphQLQueryResolver, GraphQLMutationResolver {
    String createAuthor(String firstName, String lastName);
    Author getAuthorById(String id);
}
```

**GraphQL Java Tools 会根据方法名**将上述 Resolver 与 Schema 中的 Query 和 Mutation 进行映射。

具体实现（内存 List 模拟存储）：

```java
@Service
public class BookServiceImpl implements BookService {
    // 使用递增方式生成 id 后缀
    private AtomicLong idGenerator = new AtomicLong(0L);            // p270
    // 这里并没有使用持久化存储，而是使用该 List 将图书信息保存在内存中
    private static List<Book> books = Lists.newCopyOnWriteArrayList();
    @Override
    public Book getBookById(String id) {
        return books.stream().filter(b -> b.getId().equals(id)).findFirst().orElse(null);
    }
    @Override
    public List<Book> list() { return books; }
    @Override
    public Book createBook(BookInput input) {
        String id = "book-" + idGenerator.getAndIncrement();
        Book book = new Book();
        book.setId(id);
        book.setName(input.getName());
        book.setPageCount(input.getPageCount());
        book.setAuthorId(input.getAuthorId());
        books.add(book);
        return book;
    }
}
@Component
public class AuthorServiceImpl implements AuthorService {
    private AtomicLong idGenerator = new AtomicLong(0L);
    private static List<Author> authors = Lists.newCopyOnWriteArrayList();
    @Override
    public String createAuthor(String firstName, String lastName) {
        String id = "author-" + idGenerator.getAndIncrement();
        Author author = new Author();
        author.setId(id);
        author.setFirstName(firstName);
        author.setLastName(lastName);
        authors.add(author);
        return id;
    }
    @Override
    public Author getAuthorById(String id) {
        return authors.stream().filter(a -> a.getId().equals(id)).findFirst().orElse(null);
    }
}
```

> [!info] 建议复习原书图表：第 271 页 - Query / Mutation 请求 Playground 截图
> **核心结论：同一个 `/graphql` 端点既能执行 Query 也能执行 Mutation，区别只在请求体里的 `query` 字符串以 `query` 还是 `mutation` 开头。**

> [!question] 自测（第 27 讲）
> 1. GraphQL 的五个好处（可描述/分级/强类型/跨语言/兼容性）分别指什么？
> 2. GraphQL 类型系统有哪 6 种？各自的 GraphQL Java 对应类型？
> 3. Interface / Union 要获取真实类型靠什么？
> 4. `InputObject` 与 `Object` 的写法区别？为什么不能共用？
> 5. Schema 加载四件套（`GraphQL` / `TypeDefinitionRegistry` / `SchemaGenerator` / `RuntimeWiring`）各干什么？
> 6. 默认处理哪个 path？
> 7. `DataFetcher` 接口签名？`DataFetchingEnvironment` 里有什么？
> 8. 内层 DataFetcher 如何拿到外层结果？调用顺序是怎样的？
> 9. `PropertyDataFetcher` 的 4 个查找步骤？
> 10. GraphQL Java Tools 相比 GraphQL Java 屏蔽了什么？它读 classpath 下什么后缀的文件？
> 11. `extend type Query` 的作用？`Mutation` 的作用？
> 12. `GraphQLResolver` 与 getter 的优先级？被映射对象如何传入？
> 13. Query / Mutation 的 Resolver 要实现哪两个接口？按什么做映射？

---

### 第 28 讲 深入 query-graphql 插件，SW Rocketbot 背后的英雄（上）（p272）

> [!abstract] 本讲主线
> **SkyWalking OAP 目前只提供了 query-graphql-plugin 这一款查询插件**。本讲拆三块：① **启动逻辑**——GraphQL 如何挂到 OAP 的 JettyServer Handler 体系；② **MetadataQuery**——元数据（Service/Instance/Endpoint/Database/ClusterBrief）怎么查；③ **MetricQuery**——单值、时序、热力图三种指标查询的 ES 语句怎么构造。

#### 28.1 启动逻辑：GraphQLQueryProvider（p272）

集成逻辑在 **`GraphQLQueryProvider`** 中实现，它是 query-graphql-plugin 插件 **SPI 文件中唯一指定的 ModuleProvider 实现**，主要完成三件事：

1. 通过 **GraphQL Java Tools** 实现 GraphQL Schema 与 POJO 之间的映射，创建相应的 **`GraphQLSchema`** 对象；
2. 通过 **GraphQL Java API** 创建 **`GraphQL`** 对象，它将处理 **`/graphql`** 路径上的全部请求；
3. 创建 **`GraphQLQueryHandler`** 实例并**注册到 JettyServer**——它把收到的 Http 请求做一次转换，再交给 `GraphQL` 对象处理。

```java
public class GraphQLQueryProvider extends ModuleProvider {
    private final GraphQLQueryConfig config = new GraphQLQueryConfig();
    private GraphQL graphQL;

    @Override public void prepare() throws ServiceNotProvidedException, ModuleStartException {
        GraphQLSchema schema = SchemaParser.newParser()
            .file("query-protocol/common.graphqls")
            .resolvers(new Query(), new Mutation())
            ... ...   // 这里会添加所有 GraphQL Schema 以及关联的 Resolver 实现，后面会挑选几个展开详述
            .build().makeExecutableSchema();
        // 创建 GraphQL 对象，GraphQL Java 提供的 API
        this.graphQL = GraphQL.newGraphQL(schema).build();
    }
    @Override public void start() throws ServiceNotProvidedException, ModuleStartException {
        // 创建 GraphQLQueryHandler 实例并注册到 JettyServer 中
        JettyHandlerRegister service = getManager().find(CoreModule.NAME)
            .provider().getService(JettyHandlerRegister.class);
        // 这里的 path 在 application.yml 中的 query 部分有相应配置项，默认是 "/graphql"
        service.addHandler(new GraphQLQueryHandler(config.getPath(), graphQL));
    }
}
```

> [!note] 呼应第 19 讲的 ModuleProvider 生命周期
> `prepare()` 里造对象（Schema + GraphQL），`start()` 里拿别人的服务（`JettyHandlerRegister`）注册 Handler。**这是 SkyWalking 所有 ModuleProvider 的标准套路。**

#### 28.2 GraphQLQueryHandler 与 JettyJsonHandler（p273）

前文提到 **server-core 模块会启动两个 Server**：

| Server | 用途 | 典型 Handler |
| --- | --- | --- |
| **GRPCServer** | 接收 Agent 发来的 **gRPC** 请求 | `RegisterServiceHandler`、`JVMMetricReportServiceHandler`、`TraceSegmentReportServiceHandler` |
| **JettyServer** | 接收 **Http** 请求 | **`GraphQLQueryHandler`**（本讲） |

`GraphQLQueryHandler` **继承 `JettyJsonHandler`**。`JettyJsonHandler` 使用**模板方法模式**把真正的请求处理逻辑延迟到子类实现，在其 `doGet()` / `doPost()` 中只完成三项通用逻辑：

1. 设置 **HttpResponse 响应头**；
2. 将请求处理结果（**JSON 数据**）写入返回给客户端；
3. 如果处理过程中出现异常，则在响应的 JSON 中携带 **`error-message`** 字段记录简单的异常信息。

> [!warning] 只支持 POST
> **`GraphQLQueryHandler` 只支持 POST 请求，不支持 GET 请求。**

`doPost()` 实现：

```java
protected JsonElement doPost(HttpServletRequest req) throws IOException {   // p274
    BufferedReader reader = new BufferedReader(new InputStreamReader(req.getInputStream()));
    StringBuilder request = new StringBuilder();
    // 省略读取 reader 的过程
    JsonObject requestJson = gson.fromJson(request.toString(), JsonObject.class);
    ExecutionInput executionInput = ExecutionInput.newExecutionInput()
        .query(requestJson.get(QUERY).getAsString())
        .variables(gson.fromJson(requestJson.get(VARIABLES), mapOfStringObjectType))
        .build();
    // 在前文的示例中，Spring Boot 帮我们屏蔽了 execute() 方法的调用，这里需要自己通过 GraphQL Java API 进行调用
    ExecutionResult executionResult = graphQL.execute(executionInput);
    Object data = executionResult.getData();              // 正常查询结果
    List<GraphQLError> errors = executionResult.getErrors(); // 异常信息
    JsonObject jsonObject = new JsonObject();
    // 将正常查询结果记录到 "data" 字段，将异常信息记录到 "error"(略)
    return jsonObject;
}
```

**关键 API：**

| API | 说明 |
| --- | --- |
| `ExecutionInput` | `graphQL.execute()` 的**唯一参数**，封装 `query` 与 `variables` |
| `ExecutionResult.getData()` | 正常查询结果 |
| `ExecutionResult.getErrors()` | `List<GraphQLError>` 异常信息 |

> [!info] 建议复习原书图表：第 274 页 - query-graphql-plugin 处理查询请求核心流程图
> **核心结论：HTTP POST(JSON:{query,variables}) → `JettyJsonHandler.doPost()` 模板 → `GraphQLQueryHandler` 转成 `ExecutionInput` → `graphQL.execute()` → `ExecutionResult` → 拆成 `data` + `error` 两个 JSON 字段返回。**

#### 28.3 GraphQL Schema 鸟瞰（p275）

**`resources/query-protocol`** 目录中包含了 query-graphql-plugin 插件的**全部 GraphQL Schema 文件**。

> [!info] 建议复习原书图表：第 276 页 - GraphQL Voyager 生成的 Schema 结构图
> **核心结论：整个 OAP 查询 API 是由多个 `.graphqls` 文件拼成的（本讲涉及的就有 `common.graphqls`、`metadata.graphqls`、`metric.graphqls`、`aggregation.graphqls`、`top-n-records.graphqls`），Voyager 图能把"类型—字段—Resolver"的全貌可视化，是读源码前最好的地图。**
> 该结构图是通过 **GraphQL Voyager** 工具生成的。原文说明：Schema 基本语法不再一一展开，**重点放在关联的 Resolver 以及具体的查询实现上**。

#### 28.4 MetadataQuery：元数据查询（p277）

query-graphql-plugin 提供了**三个查询 Service 的方法**。**GraphQL Java Tools 会将这三个方法映射到 `MetadataQuery` 中的同名方法**；`MetadataQuery` 把请求委托给 **`MetadataQueryService`** 的同名方法，而 `MetadataQueryService` 中也**没有其他逻辑，直接委托给 `MetadataQueryEsDAO` 的同名方法**。

```
GraphQL Schema  →  MetadataQuery  →  MetadataQueryService  →  MetadataQueryEsDAO  →  ES
   (graphqls)       (Resolver)         (Service, 透传)          (High Level REST Client)
```

> [!tip] 三层透传的意义
> `MetadataQueryEsDAO` 是**存储实现相关的**，如果将来把 ES 换成其他存储，只需替换 DAO 层，**Resolver 与 Service 层不动**——这与第 19 讲 ModuleProvider/Service 的分层思想一脉相承。

**`Duration` 入参**：这三个方法都有一个 **`Duration`** 入参，在 `metadata.graphqls` 中定义了 `Duration` 这个 **input 类型**，用于**指定查询的起止时间以及时间单位**。

##### 28.4.1 searchServices()（p277）

```java
public List<Service> searchServices(long startTimestamp, long endTimestamp,
    String keyword) throws IOException {
    SearchSourceBuilder sourceBuilder = SearchSourceBuilder.searchSource();
    BoolQueryBuilder boolQueryBuilder = QueryBuilders.boolQuery();
    // 查询的时间范围                                       // p278
    boolQueryBuilder.must().add(timeRangeQueryBuild(startTimestamp, endTimestamp));
    // 不查询 NetworkAddress 在 service_inventory 索引中的数据
    boolQueryBuilder.must().add(QueryBuilders.termQuery(ServiceInventory.IS_ADDRESS,
        BooleanUtils.FALSE));
    if (!Strings.isNullOrEmpty(keyword)) {
        // serviceName 匹配用户指定的关键字(keyword)
        String matchCName = MatchCNameBuilder.INSTANCE.build(ServiceInventory.NAME);
        boolQueryBuilder.must().add(QueryBuilders.matchQuery(matchCName, keyword));
    }
    sourceBuilder.query(boolQueryBuilder);
    sourceBuilder.size(queryMaxSize);   // 查询返回 Document 的个数上限，默认上限 5000 个
    // 通过 RestHighLevelClient 执行 SearchRequest 查询
    SearchResponse response = getClient().search(ServiceInventory.INDEX_NAME, sourceBuilder);
    // 从 SearchResponse 响应中获取相应的 Service 信息并返回
    return buildServices(response);
}
```

**三个查询条件：**

| 条件 | 作用 |
| --- | --- |
| `timeRangeQueryBuild(start, end)` | 时间范围过滤 |
| `termQuery(ServiceInventory.IS_ADDRESS, FALSE)` | **排除 NetworkAddress 类型的"假服务"**（呼应第 26 讲 ServiceMapping） |
| `matchQuery(matchCName, keyword)` | serviceName 关键字匹配（keyword 非空时） |

> [!info] 建议复习原书图表：第 278 页 - timeRangeQueryBuild() 构造的查询时间范围图
> **核心结论：时间范围最终被翻译成对 `time_bucket` 字段的 range 查询；`startTB`/`endTB` 会被格式化成与 Index 中一致的时间格式（如 `202001051910`）。**

> [!note] `queryMaxSize` 默认 5000
> 一次查询最多返回 **5000 个 Document**，这是 OAP 查询侧的硬上限，复习时记住这个数字。

##### 28.4.2 其他元数据查询（p279）

| 查询目标 | 方法 | 查询条件 |
| --- | --- | --- |
| Service（另外两个） | `getAllServices()` | **只根据时间范围**查询 |
| | `searchService()` | **只根据 serviceName 关键字**匹配 |
| **ServiceInstance** | `getServiceInstances()` | 按**时间范围 + serviceId** 查询关联的 ServiceInstance 集合 |
| **Endpoint** | `searchEndpoint()` | 按 **serviceId + 关键字**查询 Endpoint 集合 |
| | `getEndpointInfo()` | 按指定 **endpointId** 查询 Endpoint 信息 |
| **Databases** | `getAllDatabases()` | 其实也是查 Service，**只不过指定 `node_type` 字段取值为 Database** |
| **ClusterBrief** | `getGlobalBrief()` | 按时间范围查询整个 OAP 集群能感知到的各类组件个数，封装成 `ClusterBrief` 返回 |

**`ClusterBrief`** 中包含：**Service 数量、Endpoint 数量、Database 数量、Cache 数量、MQ 数量**。

> [!tip] Database 其实是 Service 的一种
> `getAllDatabases()` 只是给 Service 查询加了一个 `node_type = Database` 的过滤条件——**SkyWalking 把数据库/CDN 等"非服务节点"也统一建模成 Service，用 node_type 区分**，这正是拓扑图能画出 DB 节点的原因。

#### 28.5 MetricQuery：指标查询（p279）

前面 jvm-receiver / trace-receiver 讲了指标**怎么算、怎么存**；query-graphql-plugin 关注**怎么查**。`metric.graphqls` 中定义了**三个查询监控指标的方法**：

| 方法 | 返回值 | 用途 |
| --- | --- | --- |
| **`getValues()`** | 一个**聚合后的单值** | 例如一个 Service 在一段时间内 **SLA 的平均值** |
| **`getLinearIntValues()`** | 一条**时序数据**（每个时间单位一个点） | 这些连续的点可以组成一张**二维监控图** |
| **`getThermodynamic()`** | **heatmap（热力图）** | 对应第 26 讲的 `ThermodynamicMetrics` |

##### 28.5.1 查询单个聚合值：getValues()（p280）

请求位置：**Rocketbot 拓扑图**。图中的 **"每分钟请求量""SLA""延迟"** 三个值都是分别请求 `getValues()` 获得的，**三个值都是查询时间段内相应指标的平均值**。

**两个入参：**

| 入参 | 类型 | 内容 |
| --- | --- | --- |
| 时间范围 | `Duration` | 指定查询时间范围 |
| 查询条件 | **`BatchMetricConditions`** | 指定查询的 **index alias** 以及 **entity_id 字段集合** |

以 SLA 为例：`BatchMetricConditions.name = "service_sla"`，`entity_id` 集合为 **[2, 3]**（demo-webapp、demo-provider 的 ServiceId 分别为 2 和 3）。

`MetricQuery` 最终把 `getValues()` 委托给 **`MetricsQueryEsDAO`** 的同名方法。以查询 demo-provider 与 demo-webapp 两个 Service 在 **2020-01-05 19:10~19:40** 的 SLA 为例，**五步流程**：

**① 指定 `time_bucket` 时间范围**（值必须在 startTB 和 endTB 之间）：

```java
RangeQueryBuilder rangeQueryBuilder =
    QueryBuilders.rangeQuery(Metrics.TIME_BUCKET).gte(startTB).lte(endTB);
BoolQueryBuilder boolQuery = QueryBuilders.boolQuery();
boolQuery.must().add(rangeQueryBuilder);
// startTB / endTB 已格式化，与查询 Index 中的时间格式对齐
// 示例：202001051910 和 202001051940
```

**② 精确匹配 `entity_id`**（示例中为 2 和 3）：

```java
where.getKeyValues().forEach(keyValues -> {                 // p281
    if (keyValues.getValues().size() > 1) {
        boolQuery.must().add(QueryBuilders.termsQuery(keyValues.getKey(), keyValues.getValues()));
    } else {
        boolQuery.must().add(QueryBuilders.termQuery(keyValues.getKey(), keyValues.getValues().get(0)));
    }
});
```

> [!note] `termsQuery` vs `termQuery`
> 多值用 **`termsQuery`**，单值用 **`termQuery`**——这是 ES High Level Client 的基本区分（呼应第 07 讲）。

**③ 按 `entity_id` 分组聚合 SLA 值**（即 Document 中的 **`percentage`** 字段），聚合方式是**平均值**：

```java
TermsAggregationBuilder entityIdAggregation = AggregationBuilders.terms(Metrics.ENTITY_ID)
    .field(Metrics.ENTITY_ID).size(1000);
parentAggBuilder.subAggregation(AggregationBuilders.avg(valueCName).field(valueCName));
```

**④ 构造 SearchRequest 发往 ES**：

```java
SearchSourceBuilder sourceBuilder = SearchSourceBuilder.searchSource();
sourceBuilder.query(boolQuery);
sourceBuilder.size(0);                          // 只要聚合结果，不要原始 Document
sourceBuilder.aggregation(entityIdAggregation);
SearchResponse response = getClient().search(indexName, sourceBuilder);
```

> [!warning] 注意 `indexName` 是 Index 别名（alias）
> 查询的 **indexName 是 Index 别名**，不是具体索引名——呼应第 07 讲介绍的 **Index Template + alias** 的作用（用 `service_sla` 别名一次查到所有按天分裂的 `service_sla-yyyyMMdd` 索引）。

**⑤ 解析 SearchResponse**：

```java
IntValues intValues = new IntValues();
Terms idTerms = response.getAggregations().get(Metrics.ENTITY_ID);
for (Terms.Bucket idBucket : idTerms.getBuckets()) {
    KVInt kvInt = new KVInt();
    kvInt.setId(idBucket.getKeyAsString());              // key 为 entity_id，即示例中的 serviceId
    kvInt.setValue(idBucket.getAggregations().get(valueCName).getValue()); // value 为该 entity_id 对应的 SLA 平均值
    intValues.getValues().add(kvInt);                    // 记录上述查询解析结果
}
return intValues;
```

> [!warning] 原文范围说明
> 上述执行过程**只展示了针对 Avg 计算的相关代码**，其他监控指标可能用到其他聚合函数（例如 **Sum、Max** 等），会走其他代码分支，**但核心逻辑类似**。

##### 28.5.2 查询时序：getLinearIntValues()（p282）

以 **demo-provider（serviceId = 3）响应时间监控图**为例。

> [!info] 建议复习原书图表：第 282 页 - demo-provider 响应时间监控图
> **核心结论：时序图上每一个点，本质上就是一个 `service_resp_time` 索引里某一分钟的 Document。查询时序 = 按时间粒度算出一批 Document Id，然后批量取回。**

**① 根据起止时间 + entity_id 确定要查询的 Document Id**：

```java
// 按照 DownSampling 单位以及查询时间范围，确定有多少个 Document 需要查询
List<DurationPoint> durationPoints =
    DurationUtils.INSTANCE.getDurationPoints(downsampling, startTB, endTB);
List<String> ids = new ArrayList<>();
// 构造每个 DurationPoint 对应的 Document Id
durationPoints.forEach(durationPoint -> ids.add(durationPoint.getPoint() + Const.ID_SPLIT + id));
```

示例中 **DownSampling = Minute**，时间范围 **20:44~20:59**，生成 `DurationPoint` 与 Document Id（`point + ID_SPLIT + id`）。

> [!note] Document Id 的拼法
> `durationPoint.getPoint() + Const.ID_SPLIT + id` —— **时间桶 + 分隔符 + 实体 Id**，正是第 26 讲讲的"Document Id = timeBucket + entityId"结构。**查询侧靠"拼 Id 直接 GET"而不是 range 查询**，这是时序查询性能的关键。

**② 创建 SearchRequest 查询**：

```java
SearchRequest searchRequest = new SearchRequest(indexName);      // p283
searchRequest.types(TYPE);
// 指定查询的 Document Id
searchRequest.source().query(QueryBuilders.idsQuery().addIds(ids)).size(ids.length);
SearchResponse response = client.search(searchRequest);
// 将返回的 SearchResponse 转换成 Map 后返回，
// 第一层 Key 是 Document Id，第二层 Key 是 Field 名称，第二层 Value 是字段对应的 Value 值
Map<String, Map<String, Object>> result = new HashMap<>();
SearchHit[] hits = response.getHits().getHits();
for (SearchHit hit : hits) {
    result.put(hit.getId(), hit.getSourceAsMap());
}
return result;
```

**③ 把结果整理成 `IntValues`**（底层是 **`KVInt` 列表**），每个 `KVInt` 的 **Key 为 Document Id，Value 为相应的 `summation` 值**。

> [!info] 建议复习原书图表：第 283~284 页 - Document Id 查找示意 / KVInt 整理结果
> **核心结论：先用 `idsQuery` 精确命中 N 个分钟级 Document，再把每个 Document 的目标字段（如 `summation`）抽成 KVInt，前端即可连线成图。缺失的时间点就是图上的断线。**

前端拿到上述 `KVInt` 列表之后，即可绘制出 Service Response Time 监控图。

##### 28.5.3 查询 heatmap：getThermodynamic()（p285）

`MetricQuery` 中最后一个查询方法，用于查询热力图，**具体查询方式与 `getLinearIntValues()` 方法类似**（原文未展开）。

> [!question] 自测（第 28 讲）
> 1. OAP 目前有几款查询插件？`GraphQLQueryProvider` 在 prepare()/start() 各做什么？
> 2. GraphQL 与 JettyServer 集成的三件事是什么？默认 path 是什么、在哪里配？
> 3. OAP 启动的两个 Server 各是什么？分别注册了哪些 Handler？
> 4. `JettyJsonHandler` 用什么设计模式？它完成了哪三项通用逻辑？
> 5. `GraphQLQueryHandler` 支持 GET 吗？`ExecutionInput` 封装哪两个东西？
> 6. `ExecutionResult` 的 `getData()` 与 `getErrors()` 分别对应返回 JSON 的哪个字段？
> 7. MetadataQuery 的三层调用链是什么？`Duration` 是什么类型、做什么用？
> 8. `searchServices()` 的三个查询条件？`queryMaxSize` 默认多少？
> 9. `getAllServices()` 与 `searchService()` 的查询条件差异？
> 10. `getAllDatabases()` 为什么也能查到 Service？`ClusterBrief` 包含哪五个数量？
> 11. `getValues()` / `getLinearIntValues()` / `getThermodynamic()` 各返回什么？
> 12. `getValues()` 的五步流程？聚合用的是什么？`sourceBuilder.size()` 为什么是 0？
> 13. 为什么查询用的是 index alias 而不是具体 index？
> 14. `getLinearIntValues()` 的 Document Id 怎么拼？为什么用 `idsQuery` 而不是 range 查询？
> 15. `KVInt` 的 key / value 各是什么？

---

### 第 29 讲 深入 query-graphql 插件，SW Rocketbot 背后的英雄（下）（p286）

> [!abstract] 本讲主线
> 承接上一讲，把 query-graphql-plugin 剩下三块讲完：**TopN 查询**（DB 慢查询 + 聚合 TopN）、**TopologyQuery**（拓扑图：Server 端关系 + Client 端关系 → nodes + calls）、**TraceQuery**（`queryBasicTraces()` 多条件检索 + `queryTrace()` 全链路还原与 Span 排序）。

#### 29.1 TopN 查询（p286）

**`aggregation.graphqls` 和 `top-n-records.graphqls`** 两个 Schema 文件定义了所有关于 TopN 数据的查询。

> [!info] 建议复习原书图表：第 286 页 - TopN 相关 Schema 定义
> **核心结论：TopN 分两类——`top-n-records`（明细类，如 DB 慢语句原文）和 `aggregation`（聚合类，如 Service/Instance/Endpoint 的 CPM 排序）。**

##### 29.1.1 getTopNRecords()：DB 慢查询（p286）

回顾：**分析 `MultiScopesSpanListener` 时了解到，OAP 可以从存储请求的相关 Trace 中解析得到慢查询信息，并转换成 `TopNDatabaseStatement` 存储到 ES 中**。这里的 `getTopNRecords()` 就是用来查此类 TopN 数据的。

入参被封装成 **`TopNRecordsCondition`** 对象：

```java
private int serviceId;      // 查询哪个 DB 的慢查询
private String metricName;  // 查询的 Index 别名，即 top_n_database_statement
private int topN;           // 返回 N 个耗时最大的慢查询，默认 20
private Order order;        // 排序方式，查询 DB 慢查询自然是 DES
private Duration duration;  // 查询的时间范围
```

调用链：**`TopNRecordsQuery` → `TopNRecordsQueryService` → `TopNRecordsQueryEsDAO`** → 形成 SearchRequest 发往 ES。在 `TopNRecordsQueryEsDAO` 中设置查询条件以及排序方式：

```java
SearchSourceBuilder sourceBuilder = SearchSourceBuilder.searchSource();
BoolQueryBuilder boolQueryBuilder = QueryBuilders.boolQuery();
// 指定查询的时间范围
boolQueryBuilder.must().add(QueryBuilders.rangeQuery(TopN.TIME_BUCKET)
    .gte(startSecondTB).lte(endSecondTB));
// 指定查询的 DB 对应的 serviceId                    // p287
boolQueryBuilder.must().add(QueryBuilders.termQuery(TopN.SERVICE_ID, serviceId));
sourceBuilder.query(boolQueryBuilder);
// 按照 latency 进行排序，指定返回 topN 条记录
sourceBuilder.size(topN).sort(TopN.LATENCY, order.equals(Order.DES) ? SortOrder.DESC : SortOrder.ASC);
SearchResponse response = getClient().search(metricName, sourceBuilder);
```

之后会把查询到的每个 Document 中的 **`statement`、`traceId`、`latency`** 三个字段值封装成 **`TopNRecord`** 对象返回。

##### 29.1.2 AggregationQuery 的其他 TopN（p287）

| 方法 | 功能 |
| --- | --- |
| `getServiceeTopN()` / `getAllServiceInstanceTopN()` / `getAllEndpointTopN()`（原文方法名如此） | 按 **name 参数指定的监控维度**对**所有** Service / ServiceInstance / Endpoint 排序并取 TopN |
| `getServiceInstance()` / `getEndpointTopN()` | 在 **serviceId 指定的 Service 内**，按 name 指定的维度对 ServiceInstance / Endpoint 排序并取 TopN |

> [!info] 建议复习原书图表：第 287 页 - Global Top Throughout 监控图
> **核心结论：Rocketbot 的 "Global Top Throughout" 就是 `getServiceTopN()` —— 统计指定时间段内所有 Service 的 CPM 平均值并取 Top10。**

调用链：**`AggregationQuery` → `AggregationQueryService` → `AggregationQueryEsDAO`**（其中会格式化查询起止时间、根据 DownSampling 生成相应的 Index 别名等通用操作）。

##### 29.1.3 getServiceTopN() 核心实现（p288）

```java
SearchSourceBuilder sourceBuilder = SearchSourceBuilder.searchSource();
// 指定查询的起止时间，示例中起止时间分别是 201901072044~201901072059
sourceBuilder.query(QueryBuilders.rangeQuery(Metrics.TIME_BUCKET).lte(endTB).gte(startTB));
boolean asc = false;   // 确定排序方式，示例中查询服务的吞吐量是从高到低排序的
if (order.equals(Order.ASC)) { asc = true; }
TermsAggregationBuilder aggregationBuilder = AggregationBuilders
    .terms(Metrics.ENTITY_ID)     // 按照 entity_id 进行聚合；在以 service_cpm 为别名的 Index 中
                                  // entity_id 字段记录的是 serviceId
    .field(Metrics.ENTITY_ID)
    .order(BucketOrder.aggregation(valueCName, asc))  // 按照指定字段排序；以 service_cpm 为别名的
                                                      // Index 会按照 value 字段进行排序
    .size(topN)                   // 返回记录的数量，Rocketbot 传递的 topN 参数为 10
    .subAggregation(              // 根据 entity_id 分组后计算 valueCName 字段的平均值，
                                  // 生成的新字段名称也为 valueCName
        AggregationBuilders.avg(valueCName).field(valueCName)
    );
sourceBuilder.aggregation(aggregationBuilder);
// 发送 SearchRequest 请求
SearchResponse response = getClient().search(indexName, sourceBuilder);
```

解析结果：

```java
List<TopNEntity> topNEntities = new ArrayList<>();
Terms idTerms = response.getAggregations().get(Metrics.ENTITY_ID);
for (Terms.Bucket termsBucket : idTerms.getBuckets()) {
    TopNEntity topNEntity = new TopNEntity();
    topNEntity.setId(termsBucket.getKeyAsString());      // 获取 ServiceId
    Avg value = termsBucket.getAggregations().get(valueCName); // 获取 cpm 平均值
    topNEntity.setValue((long)value.getValue());
    topNEntities.add(topNEntity);
}
return topNEntities;
```

**返回给前端之前**，还会在 **`AggregationService`** 中查询 **`ServiceInventoryCache`** 获取对应的 **serviceName**，记录到 `TopNEntity.name` 字段中。

> [!note] 为什么要回查 Cache 补名字？
> ES 里存的只有 `serviceId`（数字），**前端要显示服务名**。所以聚合完成后必须再走一次 `ServiceInventoryCache` 做 id→name 的反查——这与第 26 讲"exchange 把字符串转成 id"是**完全对称的逆过程**。

> [!warning] 原文方法名异常
> 原文写作 `getServiceeTopN()`（多了一个 e）与 `getServiceInstance()`（无 TopN 后缀）。**按原文保留，阅读源码时以实际方法名为准。**

#### 29.2 TopologyQuery：拓扑图（p289）

**回顾**：分析 `MultiScopesSpanListener` 时看到，OAP 会根据 Trace 的调用关系创建相应的 **Relation 指标**记录调用链上的监控信息，例如 **`ServiceRelationServerCpmMetrics`** 记录了一个服务调用另一个服务的 cpm 值。

> [!info] 建议复习原书图表：第 289 页 - Rocketbot 拓扑图 + 三个 get*Topology() 方法
> **核心结论：拓扑图的"边"来自两类纯关系索引——`service_relation_server_side` 与 `service_relation_client_side`，这两类 Index 只记录调用关系本身，不记录指标值；指标值另由 `getLinearIntValues()` 按边查询。**

展示完整拓扑图时**只需请求 `getGlobalTopology()` 方法**，`TopologyQueryService.getGlobalTopology()` 中通过下面两个方法完成查询：

| 方法 | 查询的 Index 别名 | 内容 |
| --- | --- | --- |
| **`loadServerSideServiceRelations()`** | **`service_relation_server_side`** | 只记录**服务端视角**的调用关系，**不记录其他指标信息** |
| **`loadClientSideServiceRelations()`** | **`service_relation_client_side`** | 只记录**客户端视角**的调用关系，**不记录其他指标信息** |

> [!info] 建议复习原书图表：第 289~290 页 - 两个查询结果示例
> **核心结论：Server side 关系由被调方的 EntrySpan 生成，Client side 关系由主调方的 ExitSpan 生成（呼应第 26 讲）；两个集合合并后才是完整拓扑。**

`TopologyQueryService` 将上述两个查询结果集合**合并和整理**，最终得到一个 **`Topology`** 对象，其中包含两个集合：

| 集合 | 含义 | 示例结果 |
| --- | --- | --- |
| **`nodes`** | 拓扑图中**所有节点** | 共 3 个节点：**User、demo-webapp、demo-provider** |
| **`calls`** | 拓扑图中**所有的边（调用关系）** | 共 2 条边：**User → demo-webapp（1_2）**、**demo-webapp → demo-provider（2_3）** |

> [!tip] User 节点是怎么来的？
> 回顾第 26 讲：`parseExit()` 里 `sourceEndpointId` 恒为 **`Const.USER_ENDPOINT_ID`**。所以拓扑图最左侧那个"**User**"节点，本质上是 **ExitSpan 的上游被固定成一个虚拟用户**，而不是一个真实注册的服务。

**侦察端面板**中展示的监控图都是通过 **`getLinearIntValues()`** 查询相应 Index 实现的。例如"平均响应时间"监控图，查询的是**别名为 `service_relation_server_resp_time`** 的这组 Index，其中指定 **entity_id 为 `"2_3"`**（即 demo-webapp 调用 demo-provider 这条链路的平均响应时间）。

> [!note] Relation 的 entity_id 是复合的
> 注意这里 entity_id 是 **`"2_3"`** 这样的 `源_目标` 形式（呼应第 26 讲 `timebucket_sourceServiceId_destServiceId` 的 Document Id 结构），不是单个数字。

除完整拓扑图外，还可以**以一个 Service 或 Endpoint 为中心**进行拓扑查询，分别对应 **`getServiceTopology()`** 和 **`getEndpointTopology()`**。这两个方法的查询逻辑与 `getGlobalTopology()` 基本类似，**主要区别在于添加了 serviceId（或 endpointId）的查询条件**（原文未展开）。

#### 29.3 TraceQuery：追踪面板（p292）

> [!info] 建议复习原书图表：第 292 页 - "追踪"面板三区域
> **核心结论：追踪面板分三区——① 下拉筛选（走 MetadataQuery）；② TraceSegment 简略列表（走 `queryBasicTraces()`）；③ 完整 Trace 详情（走 `queryTrace()`）。**

##### 29.3.1 TraceQueryCondition（p293）

`TraceQuery.queryBasicTraces()` 的入参封装成 **`TraceQueryCondition`**：

| 字段 | 含义 |
| --- | --- |
| `serviceId` / `serviceInstanceId` / `endpointId` | TraceSegment 关联的 Service / ServiceInstance / Endpoint |
| `traceId` | 指定 TraceSegment 的 traceId |
| `queryDuration` | 指定查询的**时间跨度** |
| `minTraceDuration` / `maxTraceDuration` | 指定 TraceSegment **耗时范围**（只查耗时在两者之间的 Trace） |
| `traceState` | Trace 状态，枚举：**ALL、SUCC、ERROR** |
| `queryOrder` | 排序方式，枚举：**BY_DURATION、BY_START_TIME** |
| `paging` | **分页信息**，类似于 SQL 中的 limit，指定起始位置与结果条数 |

##### 29.3.2 TraceQueryEsDAO 的查询构造（p294）

```java
SearchSourceBuilder sourceBuilder = SearchSourceBuilder.searchSource();
BoolQueryBuilder boolQueryBuilder = QueryBuilders.boolQuery();
sourceBuilder.query(boolQueryBuilder);
List<QueryBuilder> mustQueryList = boolQueryBuilder.must();
if (startSecondTB != 0 && endSecondTB != 0) {   // 查询时间范围，即过滤 time_bucket 字段
    mustQueryList.add(QueryBuilders.rangeQuery(SegmentRecord.TIME_BUCKET)
        .gte(startSecondTB).lte(endSecondTB));
}
if (minDuration != 0 || maxDuration != 0) {     // 查询 TraceSegment 的耗时范围，即过滤 latency 字段
    RangeQueryBuilder rangeQueryBuilder = QueryBuilders.rangeQuery(SegmentRecord.LATENCY);
    if (minDuration != 0) { rangeQueryBuilder.gte(minDuration); }
    if (maxDuration != 0) { rangeQueryBuilder.lte(maxDuration); }
    boolQueryBuilder.must().add(rangeQueryBuilder);
}
if (!Strings.isNullOrEmpty(endpointName)) {     // 过滤 endpoint_name 字段
    String matchCName = MatchCNameBuilder.INSTANCE.build(SegmentRecord.ENDPOINT_NAME);
    mustQueryList.add(QueryBuilders.matchPhraseQuery(matchCName, endpointName));
}
if (serviceId != 0) {                           // 过滤 service_id 字段
    boolQueryBuilder.must().add(QueryBuilders.termQuery(SegmentRecord.SERVICE_ID, serviceId));
}
if (serviceInstanceId != 0) {                   // 过滤 service_instance_id 字段
    boolQueryBuilder.must().add(QueryBuilders.termQuery(
        SegmentRecord.SERVICE_INSTANCE_ID, serviceInstanceId));
}
if (endpointId != 0) {                          // 过滤 endpoint_id 字段
    boolQueryBuilder.must().add(QueryBuilders.termQuery(SegmentRecord.ENDPOINT_ID, endpointId));
}
if (!Strings.isNullOrEmpty(traceId)) {          // 过滤 trace_id 字段
    boolQueryBuilder.must().add(QueryBuilders.termQuery(SegmentRecord.TRACE_ID, traceId));
}
switch (traceState) {                           // 过滤 is_error 字段      // p295
    case ERROR:
        mustQueryList.add(QueryBuilders.matchQuery(SegmentRecord.IS_ERROR, BooleanUtils.TRUE));
        break;
    case SUCCESS:
        mustQueryList.add(QueryBuilders.matchQuery(SegmentRecord.IS_ERROR, BooleanUtils.FALSE));
        break;
}
switch (queryOrder) {                           // 排序：start_time 或 latency 逆序
    case BY_START_TIME:
        sourceBuilder.sort(SegmentRecord.START_TIME, SortOrder.DESC);
        break;
    case BY_DURATION:
        sourceBuilder.sort(SegmentRecord.LATENCY, SortOrder.DESC);
        break;
}
sourceBuilder.size(limit);   // 指定此次查询返回的 Document 个数
sourceBuilder.from(from);    // 指定查询的起始位置
// 执行上述 SearchRequest 请求，查询的是别名为 segment 的 Index
SearchResponse response = getClient().search(SegmentRecord.INDEX_NAME, sourceBuilder);
```

**条件 → ES 字段对照表：**

| 条件 | ES 字段 | Query 类型 |
| --- | --- | --- |
| 时间范围 | `time_bucket` | `rangeQuery` |
| 耗时范围 | `latency` | `rangeQuery` |
| endpointName | `endpoint_name` | **`matchPhraseQuery`** |
| serviceId | `service_id` | `termQuery` |
| serviceInstanceId | `service_instance_id` | `termQuery` |
| endpointId | `endpoint_id` | `termQuery` |
| traceId | `trace_id` | `termQuery` |
| traceState | `is_error` | `matchQuery`（TRUE / FALSE） |
| queryOrder | `start_time` / `latency` | `sort(DESC)` |

> [!warning] 注意 `traceState` 的枚举名不一致
> 条件定义里写的是 **`ALL、SUCC、ERROR`**，而 switch 分支里写的是 **`ERROR` / `SUCCESS`**。**原文前后不一致，按原文保留。**

查询完成后，会把所有 TraceSegment 的 **`segmentId`、`traceId`、耗时（`latency`）、起始时间（`startTime`）以及 `isError` 状态**封装成 **`BasicTrace`** 集合返回给前端展示。

##### 29.3.3 queryTrace()：还原整条 Trace（p295）

点击任意一个 TraceSegment，通过 **`queryTrace()`** 查询其所在 Trace 的全部 TraceSegment。该请求直接委托给 **`TraceQueryEsDAO.queryByTraceId()`**：

```java
SearchSourceBuilder sourceBuilder = SearchSourceBuilder.searchSource();
// 精确匹配 trace_id 字段
sourceBuilder.query(QueryBuilders.termQuery(SegmentRecord.TRACE_ID, traceId));
// 一条 Trace 中 TraceSegment 的个数上限默认是 200，application.yml 文件中有相应配置项可调整
sourceBuilder.size(segmentQueryMaxSize);
// 执行 SearchRequest 请求，查询的依旧是别名为 segment 的 Index
SearchResponse response = getClient().search(SegmentRecord.INDEX_NAME, sourceBuilder);
```

> [!note] 一条 Trace 最多 200 个 Segment
> `segmentQueryMaxSize` **默认 200**，可在 `application.yml` 中调整。超过上限的 Trace 会被截断展示。

查询完成后会为每个 Document 创建相应的 **`SegmentRecord`** 对象（**前面 trace-receiver-plugin 写入 ES 时用的也是该对象**）并填充字段。接着创建一个 **`Trace`** 对象作为返回值，分两个操作：

**① 创建 Trace 返回值，收集全部 Span 对象**

`TraceQueryService` 逐个**反序列化 `SegmentRecord` 中的 `dataBinary` 字段**，拿到该 TraceSegment 中的所有 Span，把这些 Span 统统记录到 `Trace` 对象的 **`spans`** 集合中。

> [!note] id → 字符串的逆转换（呼应第 25 讲 Exchange）
> 写入时是"**字符串 → 唯一 id**"（Exchange），这里填充 `Trace.spans` 时完成**逆转换**：
> `serviceId` → `serviceName`、`endpointId` → `endpointName`、`componentId` → `componentName` 等等。
> 这些都会伴随**一些前面介绍过的 Cache 以及 ES 查询**。另外还会反序列化每个 Span 携带的**额外信息，例如 Log 信息和 Tag 信息**。

> [!tip] DTO 与 Domain 的分层（重要）
> **`Trace` 类以及 `Span` 类**对应的是 GraphQL Schema 中的 `Trace` 以及 `Span` 定义，是 **Java 与前端代码交互的 DTO**；
> **`SegmentRecord`** 则是 **OAP 内部以及 OAP 与 ElasticSearch 交互的 Domain**。
> 虽然都表示 TraceSegment、字段类似、携带的信息差不多，但**使用的位置不同，是常见的一种解耦方式**。

**② 排序 Span**

`TraceQueryService` 会按照 **`parentSpanId`** 排序 `Trace.spans` 集合中的 Span 对象（**父 Span 在前，子 Span 在后**）：

```java
List<Span> sortedSpans = new LinkedList<>();
// 查找该 Trace 中最顶层的 rootSpan，即第一个 Span
List<Span> rootSpans = findRoot(trace.getSpans());
rootSpans.forEach(span -> {
    List<Span> childrenSpan = new ArrayList<>();
    childrenSpan.add(span);
    // 这里会递归查找当前 span 的子 Span，并添加到 sortedSpans 这个 List 中
    findChildren(trace.getSpans(), span, childrenSpan);
    sortedSpans.addAll(childrenSpan);
});
// 重新设置 Trace.spans 字段
trace.getSpans().clear();
trace.getSpans().addAll(sortedSpans);
return trace;
```

> [!info] 建议复习原书图表：第 296 页 - 递归排序 Span 执行逻辑示例
> **核心结论：先 `findRoot()` 找根 Span，再 `findChildren()` 递归深度优先地把子孙 Span 追加到父之后——最终 spans 列表就是前端树形 Timeline 的"前序遍历"结果。**

> [!question] 自测（第 29 讲）
> 1. TopN 查询定义在哪个两个 graphqls 文件里？
> 2. `TopNRecordsCondition` 的五个字段？topN 默认多少？排序默认是什么？
> 3. DB 慢查询 TopN 的调用链？ES 查询的两个条件、排序字段、返回的三个字段？
> 4. `getServiceTopN()` 的聚合怎么写？`BucketOrder.aggregation(valueCName, asc)` 什么含义？topN 传的是多少？
> 5. 为什么 `TopNEntity` 还要回查 `ServiceInventoryCache`？
> 6. `getGlobalTopology()` 依赖哪两个方法？分别查哪个 Index 别名？这两个 Index 记录指标吗？
> 7. `Topology` 对象的两个集合各是什么？示例里有几个节点、几条边？User 节点从哪来？
> 8. 侦察端"平均响应时间"查的是哪个 Index 别名？entity_id 是什么形式？
> 9. `getServiceTopology()` / `getEndpointTopology()` 与 `getGlobalTopology()` 的区别？
> 10. `TraceQueryCondition` 有哪些字段？`traceState` / `queryOrder` 的枚举值？
> 11. `queryBasicTraces()` 中 `endpointName` 用的是哪种 query（与 serviceId 有何不同）？
> 12. `BasicTrace` 包含哪五个字段？
> 13. `queryByTraceId()` 的查询条件？`segmentQueryMaxSize` 默认多少、在哪配？
> 14. 为什么 `Trace`/`Span` DTO 与 `SegmentRecord` Domain 要分开？
> 15. Span 排序的两个操作？`findRoot()` / `findChildren()` 的作用？

---

### 第 30 讲 server-alarm 插件核心剖析，如何避免收到告警信息（p298）

> [!warning] 原文标题笔误
> 原文标题写作 "**erver-alarm** 插件核心剖析"，缺少开头的 s。**正文标题按 `server-alarm-plugin` 纠正，此处按原文标注。**

> [!abstract] 本讲主线
> SkyWalking OAP 的告警功能在 **server-alarm-plugin** 中实现。一个告警系统要完成四件事：**① 指定告警规则（Rule）→ ② 接收监控数据 → ③ 告警检查（阈值比较）→ ④ 触发后通过指定途径发送告警信息**（之后运维/开发介入处理）。本讲按 `AlarmCore`（定时检查线程）→ `RunningRule`/`Window`（窗口与阈值判定）→ `NotifyHandler`（监控数据入口）→ `AlarmCallback`（发送）这条链展开。

#### 30.1 告警规则配置：alarm-settings.yml（p298）

**`AlarmModuleProvider`** 是 server-alarm-plugin 插件的入口（在 SPI 文件中定义），`prepare()` 中**首先读取 `alarm-settings.yml` 配置文件**。示例规则：

```yaml
rules:
  service_resp_time_rule:      # 告警规则的名称，必须以 "_rule" 结尾
    # 指标名称，该指标必须是 long、double 或是 int 类型，这里是服务响应时间
    metrics-name: service_resp_time
    include-names:             # 该规则适用的 serviceName，默认匹配全部服务
      - demo-webapp
      - demo-provider
    # 告警阈值，即服务响应时长超过 1s 则匹配成功
    threshold: 1000
    op: ">"                    # 比较方式
    # 告警检查的时间窗口
    period: 5
    # 两层含义，在下面说明该告警规则的完整含义时由相应体现
    count: 3
    # 当告警触发之后，后续连续 2 次告警检查即使成功，也不会再发送告警消息，也就是进入了沉默期，
    # 默认与 period 的配置值相同
    silence-period: 2
    message: {name} response time is longger than 1s   # 告警消息
```

**各配置项含义：**

| 配置项 | 含义 |
| --- | --- |
| `metrics-name` | 监控指标名，**必须是 long、double 或 int 类型** |
| `include-names` | 规则适用的实体名（如 serviceName），默认匹配全部 |
| `threshold` | 告警阈值 |
| `op` | 比较方式（如 `>`） |
| `period` | **告警检查的时间窗口**（分钟），也是 `Window.values` 的长度 |
| `count` | 两层含义（见下） |
| `silence-period` | 沉默期窗口数，**默认与 period 配置值相同** |
| `message` | 告警消息模板（`{name}` 为占位符） |
| 规则名 | **必须以 `_rule` 结尾** |

**这条规则的完整含义（三层嵌套，务必理清）**：

1. 检查 **demo-webapp 和 demo-provider**（`include-names`）的 **`service_resp_time`** 指标（`metrics-name`）；
2. **以 5 分钟（`period`）为一个时间窗口**，在一个时间窗口内，demo-webapp 响应时长有 **3 次（`count`）** 超过（`op`）了 **1s（`threshold`）** 即为**符合告警条件**；
3. **连续 3 个（`count`）时间窗口符合告警条件**，才真正触发告警、发送告警信息（`message`）；
4. 为防止连续告警骚扰，触发告警之后的 **2 个时间窗口（`silence-period`）** 内，**无论是否再次触发告警，不再发送任何告警消息**。

> [!warning] `count` 的两层含义（最容易记错）
> `count` 同时表示：① **单窗口内超过阈值的监控点次数**；② **需要连续符合条件的窗口个数**。示例里都是 3。**这两层是"与"的关系，必须同时满足。**

`alarm-settings.yml` 中每条告警配置都会被解析成一个 **`AlarmRule`** 对象，核心字段与告警配置一一对应。

#### 30.2 AlarmCore：定时检查线程（p299）

```java
Rules rules = ...                                   // 读取并解析 alarm-settings.yml 配置文件
// 创建 NotifyHandler 对象并初始化
NotifyHandler notifyHandler = new NotifyHandler(rules);
notifyHandler.init(new AlarmStandardPersistence());
```

**`NotifyHandler` 是监控数据进入告警流程的入口**，其中会初始化 **`AlarmCore`** 组件（核心组件之一）。

`AlarmCore` 构造方法中，会把解析得到的 `AlarmRule` 集合**按照指标名（即 `metricsName` 字段）进行分类**，分类结果记录到 **`runningContext`** 字段（`Map<String, List<RunningRule>>` 类型）。**`RunningRule` 不仅包含 `AlarmRule` 中的全部告警规则信息，还添加了用于告警检查的相关字段**。

`AlarmCore` 还会**启动一个后台 check 线程，每 10s 启动一次任务**，尝试触发一次告警检查：

```java
private LocalDateTime lastExecuteTime;
public void start(List<AlarmCallback> allCallbacks) {
    lastExecuteTime = LocalDateTime.now();
    Executors.newSingleThreadScheduledExecutor().scheduleAtFixedRate(() -> {
        List<AlarmMessage> alarmMessageList = new ArrayList<>(30);      // p300
        LocalDateTime checkTime = LocalDateTime.now();
        // 计算当前时间与上次告警检查时间的差值
        int minutes = Minutes.minutesBetween(lastExecuteTime, checkTime).getMinutes();
        boolean[] hasExecute = new boolean[] {false};
        runningContext.values().forEach(ruleList -> ruleList.forEach(runningRule -> {
            if (minutes > 0) {                     // 差值一分钟以上，才会进行告警检查
                runningRule.moveTo(checkTime);     // 这里的告警检查操作都是在 RunningRule 中完成的
                if (checkTime.getSecondOfMinute() > 15) {
                    hasExecute[0] = true;
                    alarmMessageList.addAll(runningRule.check());
                }
            }
        }));
        if (hasExecute[0]) {   // 更新最近一次检查时间，这里会保证 lastExecuteTime 始终为整分钟，
                               // 例如：17:30:00、17:31:00
            lastExecuteTime = checkTime.minusSeconds(checkTime.getSecondOfMinute());
        }
        if (alarmMessageList.size() > 0) {   // 将告警信息通过 AlarmCallback 指定的方式发送出去
            allCallbacks.forEach(callback -> callback.doAlarm(alarmMessageList));
        }
    }, 10, 10, TimeUnit.SECONDS);
}
```

**三个关键细节：**

| 细节 | 说明 |
| --- | --- |
| 调度频率 | **`scheduleAtFixedRate(..., 10, 10, TimeUnit.SECONDS)`** —— 每 10 秒跑一次 |
| 真正检查的条件 | ① 距上次检查 **≥ 1 分钟**（`minutes > 0`）；② **当前秒 > 15**（`getSecondOfMinute() > 15`，等数据落库） |
| `lastExecuteTime` 对齐 | **始终把秒归零**（`minusSeconds(getSecondOfMinute())`），保证是整分钟，避免漂移 |

> [!tip] 为什么是"每 10s 调度 + 每分钟才检查 + 秒 > 15"？
> 这是典型的**"高频轮询、低频执行、留足数据落库时间"**设计：10s 轮询保证不会错过分钟边界；`>15s` 是为了等 `MetricsPersistentWorker` 把上一分钟的指标刷进缓存/ES，避免读到不完整数据。

后台线程指明了后续要分析的两个核心：**① `RunningRule` 如何实现告警检查；② `AlarmCallback` 如何发送告警信息。**

#### 30.3 RunningRule 与 Window（p300）

`RunningRule` 包含告警规则的基本信息（与 `alarm-settings.yml` 配置一致），另外提供了 **`Windows`** 字段（`Map<MetaInAlarm, Window>` 类型）用于告警检查。

##### 30.3.1 MetaInAlarm：指标的元数据（p300）

**`MetaInAlarm` 是一个抽象类**，记录监控指标的一些元数据信息。**接收到一个 Metrics 对象时，插件会将其按照所属实体进行分类，并转换成相应类型的 `MetaInAlarm` 实现**。**OAP 默认提供了三个实现类**（Service / ServiceInstance / Endpoint）。

以 `service_resp_time_rule` 为例：`ServiceRespTimeMetrics` 属于 **Service 级**监控指标，对应 **`ServiceMetaInAlarm`**，其中记录 **`serviceId`（id 字段）、`serviceName`（name 字段）以及指标名（metricsName 字段）**。

> [!info] 建议复习原书图表：第 300 页 - MetaInAlarm 三个实现类
> **核心结论：MetaInAlarm 就是"这条指标属于谁"的抽象——Service / ServiceInstance / Endpoint 三种归属。**

`MetaInAlarm.equals()` 会比较实现类的 **`getId0()`** 与 **`getId1()`** 返回值：

- **`getId0()`** 返回 **id 字段**（如 `ServiceMetaInAlarm` 比较的是 serviceId）；
- **`getId1()`** 是**预留方法**，在 id 无法作为唯一标识时使用，例如 `ServiceRelationServerCpmMetrics` 这种 **Relation 类型**指标需要两个 serviceId 才能唯一标识；
- **目前 OAP 没有提供 Relation 监控对应的 MetaInAlarm 实现，已有的三个实现类 `getId1()` 都会返回 0**。

> [!warning] 能力边界
> 因为缺少 Relation 类型的 `MetaInAlarm` 实现，**当前告警只能针对 Service / ServiceInstance / Endpoint 三个维度，无法直接对"服务间调用关系"配置告警**。

##### 30.3.2 Window 核心字段与三个方法（p300）

```java
private int period;                     // 告警检查的时间窗口
// 长度固定为 period 的 List，其中每个元素对应一分钟的监控值
private LinkedList<Metrics> values;     // p301
private LocalDateTime endTime;          // 最后一次进行告警检查的时间
private int counter;                    // 当前达到告警阈值的次数
private int silenceCountdown;           // 当前剩余的沉默周期数
```

| 方法 | 作用 |
| --- | --- |
| **`moveTo(LocalDateTime)`** | 根据传入时间与 `endTime` 的差值**更新 `values` 集合** |
| **`add(Metrics)`** | 将指定监控数据更新到 `values` 集合中**相应的位置** |
| **`checkAlarm()`** | 根据 `values` 集合中记录的监控数据进行告警检查，并返回相应的告警消息 |

##### 30.3.3 Window 的滑动过程（p301~305）

以 `service_resp_time_rule`（period=5、count=3、threshold=1000ms、silence-period=2）为例，跟踪 **demo-webapp** 对应的 Window：

| 时刻 | 动作 | 结果 |
| --- | --- | --- |
| **18:30** | `moveTo()` 把 `values` **全部填充为 null**，更新 `endTime = 18:30`；随后收到 18:30 的监控点，通过 **`Window.add()`** 记入 `values` | 窗口就位 |
| **18:31** | check 线程发现已过 1 分钟，**先 `moveTo()` 更新 `endTime` 并更新 `values`（抛弃最老的监控数据）**；随后立即调用 **`checkAlarm()`** | 只有 1 个监控点且未达阈值，**不告警**；之后仍在 18:31 分钟内收到新监控点 → `add()` |
| **18:32** | 同样更新 `endTime` + `values` + `checkAlarm()` | 只有 18:31 这 1 个点超阈值，**当前窗口仍不符合触发条件** |
| **18:33~18:34** | demo-webapp 耗时都为 2s，持续 `add()` | 窗口内超阈值点数累积 |
| **18:34** | `checkAlarm()` | **首次满足告警条件**（当前窗口内有 3 个点超过 2s） |
| **18:35、18:36** | 耗时分别为 1s 和 2s | **18:34~18:36 连续 3 次检查都符合告警条件 → 此时才真正发送告警信息** |
| **18:37、18:38** | 两次检查都符合告警条件 | **处于 2 分钟沉默期内，不会发送告警消息** |
| **18:39** | 此时已连续累积 4 个窗口符合条件 | **无论本次是否符合条件，都会发送告警消息**，并再次进入 2 分钟沉默期 |

> [!info] 建议复习原书图表：第 301~305 页 - Window 变化系列图（图【1】~后续）
> **核心结论：Window 是一个长度为 `period` 的滑动数组，每分钟一个槽；`moveTo()` 负责滑动（丢弃最老槽），`add()` 负责写入当前分钟槽，`checkAlarm()` 统计槽内超阈值点数是否 ≥ `count`。**

> [!warning] 沉默期的精确语义（易错）
> 沉默期是"**触发后固定的 N 个窗口不发送**"，**不是"直到告警解除"**。所以示例中 18:39 即便不符合条件也会发——因为沉默期已结束且连续计数仍在。**这是"定期提醒"而非"状态变化才提醒"。**

#### 30.4 NotifyHandler：监控数据的入口（p305）

回顾第 24 讲：**`MetricsStreamProcessor` 会根据配置创建 Minute、Hour、Day、Month 四种不同 DownSampling 粒度的 `MetricsPersistentWorker`**（`minutePersistentWorker`、`hourPersistentWorker`、`dayPersistentWorker`、`monthPersistentWorker`）。

> [!note] minutePersistentWorker 的特殊之处
> **`minutePersistentWorker` 与其他三个相比，除了 DownSampling 粒度不同之外，还多封装了两个 Worker —— `AlarmNotifyWorker` 和 `ExportWorker`。**
> **OAP 收到的监控点就是通过 `AlarmNotifyWorker` 进入告警流程的。**

收到一个监控点（Metrics 对象）时的流转：**`AlarmNotifyWorker` → `AlarmEnhance` → `NotifyHandler.notify()`**。

- **`AlarmNotifyWorker`、`AlarmEnhance` 只是简单地转发了 Metrics 对象，并没有做什么特殊处理**；
- **`NotifyHandler.notfiy()` 方法是根据 Metrics 分类创建相应 `MetaInAlarm` 对象的地方**（原文方法名拼写为 `notfiy()`，保留）。

##### 30.4.1 AnnotationScan 与 DefaultScopeDefine.Listener（p306）

回顾 Service 注册章节：**`AnnotationScan` 是 OAP 中的注解扫描器**，上面可以注册多个 `AnnotationListener` 监听器；扫描 classpath 时根据类上的注解找到匹配的 Listener 处理。

| AnnotationListener | 处理的注解 | 作用 |
| --- | --- | --- |
| **`StreamAnnotationListener`** | **`@Stream`** | 按 `@Stream` 的 processor 属性指定的 StreamProcessor（如 `InventoryStreamProcessor`、`MetricsStreamProcessor`）为该类**创建相应的 Worker 链** |
| **`DefaultScopeDefine.Listener`** | **`@ScopeDeclaration`** | 按 `@ScopeDeclaration` 的 **catalog 属性**将 Metrics 实现分为 **Service、ServiceInstance、Endpoint 三类**，对应 `MetaInAlarm` 的三个具体实现 |

完成 `MetaInAlarm` 创建之后，`NotifyHandler.notify()` 会根据 **metricsName** 从 `AlarmCore` 中查询相应的 `RunningRule`，并把监控数据传入其中：

```java
public void notify(Metrics metrics) {
    ... ...   // 省略 Metrics 分类检查以及 MetaInAlarm 的创建过程
    // 根据 metricsName 查找相应的告警规则
    List<RunningRule> runningRules = core.findRunningRule(meta.getMetricsName());
    if (runningRules == null) {
        return;
    }
    // 由 RunningRule 处理后续告警流程
    runningRules.forEach(rule -> rule.in(metaInAlarm, metrics));
}
```

#### 30.5 发送告警消息：AlarmCallback（p306）

`AlarmCore` 后台 check 线程完成所有告警检查后，由 **`AlarmCallback`** 处理所有告警消息。**目前 server-alarm-plugin 提供了两个 `AlarmCallback` 实现**：

| 实现 | 作用 |
| --- | --- |
| **`WebhookCallback`** | 通过 **Webhook** 方式把告警消息发送到 SkyWalking Rocketbot（第三方应用） |
| **`AlarmStandardPersistence`** | 把告警消息**持久化到 ElasticSearch**，后续可通过 query-graphql-plugin 提供的接口查询 |

##### 30.5.1 WebhookCallback（p307）

**Webhook 是常见的事件监听方式之一，允许第三方应用监听系统的某些特定事件**。告警被触发后，`WebhookCallback` 通过 **HTTP POST** 把告警消息发送到第三方应用指定的 URL，第三方应用监听该地址获取告警消息并展示给用户。（类比：**Gitlab 的 Webhook 可监听代码 Push 事件，触发 Jenkins 自动打包部署**。）

`alarm-settings.yml` 中除了告警规则，还可配置 WebhookCallback 请求的 URL：

```yaml
rules:
  # 前文介绍的告警配置(略)
webhooks:            # 可以配置多个 URL
  - http://127.0.0.1/notify/
  - http://127.0.0.1/go-wechat/
```

在 `NotifyHandler` 初始化过程中会创建 `WebhookCallback` 对象。**底层通过 HttpClient 发送 Post 请求**，核心实现在 `doAlarm()`（省略了 try/catch 等异常处理代码）：

```java
// 创建 HttpClient
CloseableHttpClient httpClient = HttpClients.custom().build();
// remoteEndpoints 集合就是 alarm-settings.yml 文件中配置的 URL
remoteEndpoints.forEach(url -> {
    HttpPost post = new HttpPost(url);                 // 创建 HttpPost 请求
    // 配置请求的超时信息，ConnectionTimeOut、RequestTimeOut 以及 SocketTimeOut 都是 1s
    post.setConfig(requestConfig);
    post.setHeader("Accept", "application/json");
    post.setHeader("Content-type", "application/json");
    // 生成 JSON 格式的告警信息
    StringEntity entity = new StringEntity(gson.toJson(alarmMessage));
    post.setEntity(entity);
    // 发送请求
    CloseableHttpResponse httpResponse = httpClient.execute(post);
    // 检查 Http 响应码
    StatusLine statusLine = httpResponse.getStatusLine();
    if (statusLine != null && statusLine.getStatusCode() != 200) {
        logger.error("send alarm to " + url + " failure. Response code: " + statusLine.getStatusCode());
    }
});
```

> [!note] 三个超时都是 1s
> `ConnectionTimeOut`、`RequestTimeOut`、`SocketTimeOut` **均为 1 秒**。告警发送在 AlarmCore 的检查线程里同步执行，**webhook 地址慢会拖慢检查线程**——生产上要注意接收端性能或考虑异步化。

##### 30.5.2 AlarmStandardPersistence（p307）

告警消息除通过 WebhookCallback 发送外，还会通过 `AlarmStandardPersistence` **持久化**。收到 `AlarmMessage` 之后，会**将其转换成 `AlarmRecord`，并交给 `RecordStreamProcessor` 进行持久化**。`AlarmRecord` 的核心字段与 `AlarmMessage` 的字段基本一致，`RecordStreamProcessor` 的处理过程前面（第 25 讲）已详细分析过。

> [!warning] 原文笔误保留
> 原文此处写作 "`RecordStreamProcessror`"（多了一个 r）。按原文标注，正确名为 `RecordStreamProcessor`。

> [!question] 自测（第 30 讲）
> 1. 一个告警系统的四件事是什么？server-alarm-plugin 在哪个模块实现？
> 2. `alarm-settings.yml` 有哪些配置项？规则名必须以什么结尾？
> 3. `count` 的两层含义？`silence-period` 默认值怎么定？
> 4. 完整描述示例告警规则的三层判定逻辑。
> 5. `AlarmCore.start()` 的调度周期？真正执行检查的两个条件？`lastExecuteTime` 为什么要归零秒？
> 6. `runningContext` 的类型与分组依据？`RunningRule` 比 `AlarmRule` 多了什么？
> 7. `MetaInAlarm` 有哪三个实现？`getId0()` / `getId1()` 的作用？Relation 类型目前支持吗？
> 8. `Window` 的五个字段？三个核心方法各做什么？
> 9. 示例中 18:34 / 18:36 / 18:37 / 18:39 各发生了什么？沉默期的精确语义是什么？
> 10. `minutePersistentWorker` 比其他三个多了哪两个 Worker？告警入口是哪个？
> 11. `AlarmNotifyWorker`、`AlarmEnhance` 做了什么特殊处理吗？
> 12. `DefaultScopeDefine.Listener` 处理什么注解？按什么属性分类？分哪三类？
> 13. 两个 `AlarmCallback` 实现各做什么？
> 14. Webhook 的三个超时各是多少？告警消息以什么格式发送？
> 15. `AlarmStandardPersistence` 把 `AlarmMessage` 转成什么、交给谁持久化？

---

### 第 31 讲 OAL 语言，原来定义创造一门新语言如此轻松（上）（p308）

> [!abstract] 本讲主线
> 前面介绍的 Metrics 实现与对应的 Dispatcher 实现中，**有一部分实现类位于 `generated-analysis` 模块的 `target/generated-sources` 目录**，这些类的开头都有一行注释表明它们是 **OAL（Observability Analysis Language）生成的**。**OAL 是 SkyWalking 后端自定义的一种脚本**，在 **SkyWalking 编译阶段通过 Antlr4 解析 OAL 脚本，并与 freemarker 配合使用**，生成上述 Metrics 实现类以及对应的 Dispatcher 实现类。
> 本讲讲两块基础：**Antlr4**（词法/语法分析 + Listener 模式）与 **FreeMarker**（模板引擎），最后**"深入 OAL"**看语法定义。涉及的三个模块：**`generate-tool`、`generate-tool-grammar`、`generated-analysis`**。

#### 31.1 为什么要有 OAL（p308）

> [!info] 建议复习原书图表：第 308 页 - 生成类的头部注释 + 生成结果
> **核心结论：SkyWalking 的几十个 Metrics 类与 Dispatcher 类不是手写的，而是由 `official_analysis.oal` 脚本在编译期生成的。这解释了为什么第 24/26 讲看到的 `InstanceJvmOldGcTimeMetrics`、`AllP90Metrics` 等类"源码里搜不到"。**

**生成链路**：`.oal 脚本` →（Antlr4 解析出 AST）→（Listener 遍历提取元数据）→（FreeMarker 模板渲染）→ `target/generated-sources` 下的 Java 类。

#### 31.2 Antlr4 基础入门（p308）

**Antlr4（Another Tool for Language Recognition）是一款强大的语法生成器工具**，可以根据输入的字节流自动生成语法树，是开源语法分析器，可用于读取、处理、执行和翻译结构化的文本或二进制文件。**基本上是当前 Java 语言中使用最为广泛的语法生成器工具**。

**典型使用场景：**

| 场景 | 说明 |
| --- | --- |
| 大数据系统 | **Hadoop 生态中的 Hive、Spark** 数据仓库和分析系统所使用的语言都用到 Antlr4 |
| ORM 框架 | **Hibernate** 使用 Antlr 处理 **HQL** 语言 |
| Oracle | 在 **SQL 开发者 IDE 和迁移工具**中使用 Antlr4 |
| IDE | **NetBeans** 使用 Antlr4 解析 **C++** |

##### 31.2.1 Lexer 与 Parser（p309）

| 概念 | 全称 | 工作 |
| --- | --- | --- |
| **词法分析器** | **Lexer** | 读取、解析代码文件（基本都是文本文件），通过读取字节流，将其翻译成**一个一个连续的、编程语言预先定义好的 Token**。一个 Token 可以是**关键字、标识符、符号（symbols）和操作符**等。后面的语法分析器将通过这些 Token 构造**抽象语法树（AST）** |
| **语法分析器** | **Parser** | 把收到的所有 Token 组织起来，转换成**目标语言语法定义所允许的序列** |

- **Lexer 不关心单个 Token 的语法意义及其与上下文之间的关系**；
- **无论是 Lexer 还是 Parser 都是一种识别器：Lexer 是字符序列识别器，Parser 是 Token 序列识别器**。本质类似，只是分工不同。

> [!info] 建议复习原书图表：第 309 页 - `sp = 100;` 在 Lexer / Parser 中的处理流程
> **核心结论：源码字符流 → Lexer → Token 序列（`sp` / `=` / `100` / `;`）→ Parser → AST。这就是所有编译前端的标准两段式。**

**Antlr4 允许我们定义识别字符流的词法规则以及用于解释 Token 流的语法分析规则**，会根据用户提供的语法（grammar）文件**自动生成相应的词法/语法分析器**。

##### 31.2.2 grammar 文件（.g4）与 Antlr4 元语言（p311）

以"计算器"示例的 `Calculator.g4` 为例：

```antlr
grammar Calculator;
expr : '(' expr ')'      | expr ('*'|'/') expr      | expr ('+'|'-') expr      | FLOAT ;
line : expr EOF ;
WS : [ \t\n\r]+ -> skip;
FLOAT : DIGIT+ '.' DIGIT* EXPONENT? | '.' DIGIT+ EXPONENT? | DIGIT+ EXPONENT? ;
fragment DIGIT : '0'..'9' ;
fragment EXPONENT : ('e'|'E') ('+'|'-')? DIGIT+ ;
```

| 行 | 说明 |
| --- | --- |
| 第 1 行 | 定义 grammar 的名字，**必须与文件名相同** |
| 第 3~8 行 | `expr`、`line` 是定义的"Calculator"语言的**语法规则** |
| 第 9~13 行 | 词法定义（`WS`、`FLOAT`） |
| 第 15~16 行 | `fragment` 定义词法中使用的公共部分 |

**命名约定（考点）：**

- **词法规则名字以大写字母开头**（如 `FLOAT`）；
- **语法规则名字以小写字母开头**（如 `expr`、`line`）；
- 规则定义**以分号（`;`）结束**；
- Antlr4 的语法**基于 C**，也有很多像正则表达式的地方。

**`expr` 的 4 个备选分支（由 `|` 分割）：**

1. `expr` 可以由**另一个 expr 加上左右两个括号**构成；
2. `expr` 可以是 **`expr * expr` 或 `expr / expr`** 格式；
3. `expr` 可以是 **`expr + expr` 或 `expr - expr`** 格式；
4. `expr` 可以是 **`FLOAT`**。

> [!info] 建议复习原书图表：第 311 页 - `1 + 2 * 3` 生成的语法树
> **核心结论：备选分支的前后顺序决定了歧义消除与优先级——因为 `expr * expr` 分支在前，所以 `1 + 2 * 3` 会被解析成 `1 + (2 * 3)`，满足"括号 > 乘除 > 加减"的四则运算优先级。**

**其他要点：**

- `line` 规则比较简单：匹配**一个 expr 语句与结束符**；
- 第 9 行的 **`WS`** 定义空白字符，后面的 **`skip` 是一个特殊的标记，表示空白字符会被忽略**；
- 第 10~13 行的 `FLOAT` 定义浮点数，其中使用的 **`+`、`*` 等符号是正则表达式中的含义，而不是四则运算中的加号和乘号**；
- **`fragment` 类似于一种内联函数（或别名）**，只为简化词法规则的定义与可读性，**并不会被识别为 Token**（示例中 `DIGIT` 表示整数，`EXPONENT` 表示科学计数法）。

> [!warning] 原文 `.g4` 示例存在字符缺失/笔误
> 原文 `expr` 分支写作 `expr (''|'/') expr`（**乘号 `*` 缺失**），`FLOAT` 规则中写作 `EXPONET?`（少一个 N）而 `fragment` 定义处写作 `EXPONENT`。**上表已按语义补全为 `*`，此处按原文如实标注。**

##### 31.2.3 Maven 集成（p313）

把 `.g4` 文件放到 maven 项目的 **`src/main/antlr4`** 目录下，然后在 `pom.xml` 中添加依赖与插件（**与 SkyWalking 6.2 版本使用的 antlr4.jar 版本相同**）：

```xml
<dependencies>
    <dependency>
        <groupId>org.antlr</groupId>
        <artifactId>antlr4</artifactId>
        <version>4.7.1</version>
    </dependency>
</dependencies>
<build> <plugins> <plugin> <groupId>org.antlr</groupId> <artifactId>antlr4-maven-plugin</artifactId>
<version>4.7.1</version> <!-- 与 jar 包版本相同 --> <executions> <execution> <id>antlr</id> <goals>
<goal>antlr4</goal> </goals> </execution> </executions> </plugin> </plugins> </build>
```

执行 **`mvn package`** 即可在 **`target/generated-sources`** 目录下看到生成的 Lexer、Parser 类。**为了让 IDEA 能够发现这些生成的 Java 类，需要将 `target/generated-sources/antlr4` 目录标记为 Generated Source Root**。

##### 31.2.4 Visitor 与 Listener 模式（p314）

Antlr4 提供了 **Visitor** 和 **Listener** 两种模式。**Antlr4 默认会生成 Listener 模式的相关代码**（如需 Visitor 模式需调整 maven 插件配置）。**这里与 SkyWalking 保持一致，使用 Listener 模式。**

Listener 模式：**预先定义一系列的事件，开发人员编写这些事件的 Listener；程序运行过程中若某些事件被触发，则根据事件类型调用相应的 Listener 处理。**

生成的类结构：

| 类 | 说明 |
| --- | --- |
| `ParseTreeListener` | Antlr4 定义的 Listener 接口（要实现的接口） |
| **`CalculatorListener`** | 继承 `ParseTreeListener` 并对其进行扩展 |
| **`CalculatorBaseListener`** | `CalculatorListener` 接口的**空实现**（我们用它做基类） |

自定义实现 `PrintListener`（继承 `CalculatorBaseListener` 并覆盖全部方法，只输出当前涉及的节点信息）：

```java
public class PrintListener extends com.xxx.CalculatorBaseListener {
    @Override
    public void enterLine(com.xxx.CalculatorParser.LineContext ctx) {
        System.out.println("enterLine:" + ctx.getText());
    }
    ... ...   // 省略其他方法的实现
}
```

`main()` 方法（Antlr4 API 基本使用方式）：

```java
public class Main {
    public static void main(String[] args) throws Exception {
        // 这里处理的是 "1+2" 这一行计算器语言，读取得到字节流
        ANTLRInputStream input = new ANTLRInputStream("1+2");
        // 创建 CalculatorLexer，词法分析器(Lexer)识别字节流得到 Token 流
        CalculatorLexer lexer = new CalculatorLexer(input);
        CommonTokenStream tokens = new CommonTokenStream(lexer);
        // 创建 CalculatorParser，语法分析器(Parser)识别 Token 流得到 AST
        CalculatorParser parser = new CalculatorParser(tokens);
        ParseTree tree = parser.line();
        // 遍历 AST 中各个节点回调 PrintListener 中相应的方法
        ParseTreeWalker walker = new ParseTreeWalker();
        walker.walk(new PrintListener(), tree);
        // 将整个 AST 转换成字符串输出
        System.out.println(tree.toStringTree(parser));
    }
}
```

**输出内容（回调时机一目了然）**：

```
enterEveryRule:1+2<EOF>
enterLine:1+2<EOF>   # 开始遍历 line: 1+2
enterEveryRule:1+2
enterExpr:1+2   # 开始遍历 expr: 1+2
enterEveryRule:1
enterExpr:1  # 开始遍历 expr: 1
visitTerminal:1
exitExpr:1   # 结束遍历 expr: 1
exitEveryRule:1
visitTerminal:+
enterEveryRule:2
enterExpr:2   # 开始遍历 expr: 2
visitTerminal:2
exitExpr:2    # 结束遍历 expr: 2
exitEveryRule:2
exitExpr:1+2  # 结束遍历 expr: 1+2
exitEveryRule:1+2
visitTerminal:<EOF>
exitEveryRule:1+2<EOF>
(line (expr (expr 1) + (expr 2)) <EOF>)
```

> [!tip] Listener 的回调规律
> **每个规则节点都有 `enterXxx` / `exitXxx` 一对回调，叶子节点走 `visitTerminal`，另有贯穿的 `enterEveryRule` / `exitEveryRule`。** 遍历是**深度优先**：`enterExpr(1+2)` → `enterExpr(1)` → `exitExpr(1)` → `+` → `enterExpr(2)` → `exitExpr(2)` → `exitExpr(1+2)`。

> [!info] 建议复习原书图表：第 316 页 - IDEA Antlr4 插件展示的 AST
> **核心结论：`tree.toStringTree(parser)` 输出的 `(line (expr (expr 1) + (expr 2)) <EOF>)` 就是 AST 的括号化表示——后续分析 OAL 时会再次用 Antlr4 Listener 模式处理同类结构。**

#### 31.3 FreeMarker 基础入门（p316）

SkyWalking OAL 语言生成 Java 代码时**除使用 Antlr4 外，还会使用 FreeMarker 模板引擎**——**一种基于模板和要改变的数据、用来生成文本的通用工具**。

FreeMarker 使用专门的模板语言 **FreeMarker Template Language** 编写模板文件（后缀为 **`.ftl`**）。**在模板文件中只需要专注于如何展现数据，而在模板之外的逻辑则专注于要展示哪些数据**——这种模式也被称为 **MVC 模式**。

> [!info] 建议复习原书图表：第 316 页 - FreeMarker MVC 模式图
> **核心结论：模板（View，.ftl）+ 数据模型（Model，Java 对象）= 输出文本（Java 源码）。SkyWalking 正是用不同的 .ftl 模板 + OAL 解析出的数据模型，生成 Metrics / Dispatcher 各类源码。**

##### 31.3.1 模板文件语法（p317）

以"宠物店"示例为例，先定义 `Animal` 抽象类及多个实现类，再准备 `test.ftl` 模板。**FreeMarker Template Language 的语法与 JSP 中的 EL 表达式非常类似**：

```html
<html>
<body>
<h1>
    <!-- 使用 ${...} 展示一个变量 -->
    Welcome, ${user}
    <!-- 使用 <#if><#else> 标签实现条件分支 -->
    <#if user == "freemarker-user">
    our leader<#else>
    out user</#if>!
</h1>
<p>We have these animals:
<table border=1>
    <tr>
        <td>Animal Name</td>
        <td>Price</td>
        <td>Size</td>
    </tr>
  <!-- 使用 <#list ... as> 标签实现对 List 集合的遍历 -->
  <#list animals as animal>            <!-- p318 -->
  <tr>
      <td>${animal.name}</td>
      <td>${animal.price}</td>
      <td>${animal.size}</td>
  </tr>
  </#list>
</table>
</body>
</html>
```

**三个核心语法：**

| 语法 | 作用 |
| --- | --- |
| **`${...}`** | 展示一个变量 |
| **`<#if> <#else> </#if>`** | 条件分支 |
| **`<#list ... as> </#list>`** | 遍历 List 集合 |

##### 31.3.2 Java 侧：八步走（p318）

```java
public static void main(String[] args) throws Exception {
    // 1. 初始化并配置 Configuration 对象
    Configuration configuration = new Configuration(Configuration.getVersion());
    // 2. 设置模板文件所在的目录
    configuration.setClassForTemplateLoading(Main.class, "/template");
    // 3. 设置字符集
    configuration.setDefaultEncoding("utf-8");
    // 4. 加载模板文件
    Template template = configuration.getTemplate("test.ftl");
    // 5. 创建数据模型
    Map<String, Object> result = createData();
    // 6. 创建 Writer 对象
    FileWriter writer = new FileWriter(new File("/Users/xxx/Documents/log/test.html"));
    // 7. 输出数据模型到文件中
    template.process(result, writer);
    // 8. 关闭 Writer 对象
    writer.close();
}
```

#### 31.4 深入 OAL（p319）

##### 31.4.1 OAL 语法定义的位置

在 **`generate-tool-grammar`** 模块中，OAL 语法的定义分为两个文件：

| 文件 | 内容 |
| --- | --- |
| **`OALLexer.g4`** | 定义 OAL 的**词法规则** |
| **`OALParser.g4`** | 定义 OAL 的**语法规则** |

在 **`generated-analysis`** 模块中，**`official_analysis.oal`** 是 SkyWalking 默认提供的 OAL 文件，其中就是用上面定义的 OAL 语法编写而成的。

##### 31.4.2 四条典型 OAL 语句（p319）

```java
instance_jvm_old_gc_time =
   from(ServiceInstanceJVMGC.time)
      .filter(phrase == GCPhrase.OLD).longAvg();
service_cpm = from(Service.*).cpm();
service_p99 = from(Service.latency).p99(10);
service_relation_server_cpm =
    from(ServiceRelation.*)
       .filter(detectPoint == DetectPoint.SERVER).cpm();
```

> [!note] 与前面章节的一一对应（重要）
> | OAL 语句 | 对应前文的类 |
> | --- | --- |
> | `instance_jvm_old_gc_time` | 第 24 讲 `InstanceJvmOldGcTimeMetrics`（继承 `LongAvgMetrics`） |
> | `service_cpm` | 第 26 讲 `ServiceCpmMetrics`（继承 `CPMMetrics`） |
> | `service_p99` | 第 26 讲 `ServiceP99Metrics`（继承 `PxxMetrics`，`p99(10)` 的参数 10 就是 precision） |
> | `service_relation_server_cpm` | 第 26 讲 `ServiceRelationServerCpmMetrics` |
>
> **`p99(10)` 的入参 10 正是 `PxxMetrics.combine(value, precision)` 里的 precision（10ms 精度）——OAL 脚本与 Java 指标类在这里完全对上了。**

##### 31.4.3 OAL 语法规则分析（p319）

以 `instance_jvm_old_gc_time` 这条语句为线索，从 **root 规则**开始逐步分析：

> [!info] 建议复习原书图表：第 319~320 页 - OAL 语句的 AST 与规则匹配
> **核心结论：整个语句匹配 `aggregationStatement` 规则——等号左边的变量名匹配 `variable` 规则，等号右边的全部内容（除结尾分号）匹配 `metricStatement` 规则。**

**`metricStatement` 规则**由三部分组成：

| 部分 | 说明 |
| --- | --- |
| **`from` 关键字 + `source` + `sourceAttribute`** | 比较简单，可直接在 `OALParser.g4` 中找到相应定义（如 `from(ServiceInstanceJVMGC.time)`） |
| **`filterStatement` 表达式** | 以 **`filter` 关键字**开头，紧接着的括号中是**一个 `==`、`>`、`<`、`>=` 或 `<=` 表达式**（如 `.filter(phrase == GCPhrase.OLD)`） |
| **聚合函数** | 其他编程语言中常见的**函数调用格式（可以包含参数）**，例如这里的 **`longAvg()`** 以及前文看到的 **`p99(10)`** |

原文说明：`filterStatement` 以及 `aggregateFunction` 两个语法规则**不再展开分析**，读者可独立分析 OAL 语言剩余的语法规则。

> [!question] 自测（第 31 讲）
> 1. 为什么有些 Metrics/Dispatcher 类在源码里搜不到？它们在哪生成？
> 2. OAL 全称是什么？用哪两个工具完成代码生成？涉及哪三个模块？
> 3. Antlr4 全称？举出 4 个使用它的知名项目/产品？
> 4. Lexer 与 Parser 的分工？Token 可以是什么？
> 5. `.g4` 文件中词法规则与语法规则的命名约定？规则以什么结束？
> 6. `expr` 的 4 个备选分支？分支顺序为什么能决定优先级？
> 7. `WS ... -> skip` 什么含义？`fragment` 是什么、会不会被识别为 Token？
> 8. `.g4` 文件放哪个目录？用什么 Maven 插件？版本多少？生成到哪个目录？IDEA 要怎么配置？
> 9. Antlr4 的两种遍历模式？SkyWalking 用哪种？默认生成哪种？
> 10. `CalculatorBaseListener` 是什么？`ParseTreeWalker.walk()` 的作用？
> 11. Listener 的回调顺序规律？`tree.toStringTree()` 输出什么？
> 12. FreeMarker 是什么？模板后缀？三种核心语法？
> 13. FreeMarker Java 侧八步？
> 14. OAL 语法定义在哪两个 .g4 文件？默认 OAL 文件叫什么、在哪个模块？
> 15. 写出四条典型 OAL 语句并说明各对应哪个 Metrics 类。`p99(10)` 的参数 10 是什么含义？
> 16. `metricStatement` 由哪三部分组成？

---

### 第 32 讲 OAL 语言，原来定义创造一门新语言如此轻松（下）（p321）

> [!abstract] 本讲主线
> 上一讲讲了 Antlr4 + FreeMarker 基础，本讲走完整条链路：**`official_analysis.oal` →（Antlr4 Listener 遍历 AST）→ `OALScripts` / `AnalysisResult` →（DeepAnalysis 补全）→（FreeMarker 两个模板）→ Metrics 类 + Dispatcher 类**。最后介绍 **6.3 版本起内置 OAL 引擎**的变化。

#### 32.1 解析 official_analysis.oal（p321）

在 **`generate-tool-grammar`** 模块中使用 **`antlr4-maven-plugin`** 插件处理 `OALParser.g4` 与 `OALLexer.g4`，得到相应的辅助类（与前文 Antlr4 示例相同）。

**`generate-tool`** 模块使用上述辅助类识别 `official_analysis.oal` 文件并最终转换成 **`OALScripts`** 对象：

```java
// 构造 official_analysis.oal 文件的完整路径
String scriptFilePath = StringUtil.join(File.separatorChar,
    modulePath, "src", "main", "resources", "official_analysis.oal");
// 创建 ScriptParser 实例
ScriptParser scriptParser = ScriptParser.createFromFile(scriptFilePath);
// 调用 parse() 方法识别 official_analysis.oal 文件
OALScripts oalScripts = scriptParser.parse();
```

`ScriptParser.parse()` 与前文示例一样，**也是使用 Listener 模式遍历生成的 AST**。最后生成的 **`OALScripts` 对象底层封装了一个 `List<AnalysisResult>`，每个 `AnalysisResult` 对应一条 OAL 语句**。

#### 32.2 OALListener 的回调流程（p322）

以 `instance_jvm_old_gc_time` 这条 OAL 语句生成的 AST 为例（原文给出简化版 AST，红色箭头标记 `ParseTreeWalker` 遍历路径，并按序标记了对应节点上触发的 `OALListener` 方法）：

> [!info] 建议复习原书图表：第 322 页 - OAL 语句简化版 AST 与遍历路径
> **核心结论：`ParseTreeWalker` 深度优先遍历 AST，每进入/退出一个规则节点就回调一次 Listener 方法；Analyzer 借这 11 个回调逐步把一条 OAL 语句"拆解填充"成一个 `AnalysisResult` 对象。**

**11 个回调方法的功能：**

| # | 回调方法 | 功能 |
| --- | --- | --- |
| (1) | `enterAggregationStatement()` | **创建**该语句对应的 **`AnalysisResult`** 对象 |
| (2) | `exitVariable()` | 填充 `AnalysisResult` 的 **`varName`、`metricsName`、`tableName`** 三个字段，**会对大小写以及下划线进行处理** |
| (3) | `enterSource()` | 填充 **`sourceName`、`sourceScopeId`** 两个字段 |
| (4) | `enterSourceAttribute()` | 填充 **`sourceAttribute`** 字段 |
| (5) | `enterFilterStatement()` | **创建 `ConditionExpression`** 对象 |
| (6)~(8) | （三个方法） | 分别填充 `ConditionExpression` 对象中的**三个字段** |
| (9) | `exitFilterStatement()` | 把 `ConditionExpression` 添加到 `AnalysisResult` 中的 **`filterExpressionsParserResult`** 集合 |
| (10) | `enterFunctionName()` | 填充 `AnalysisResult` 的 **`aggregationFunctionName`** 字段 |
| (11) | `exitAggregationStatement()` | 使用 **`DeepAnalysis`** 分析前 10 步获取到的信息，**完整填充整个 `AnalysisResult` 对象** |

> [!info] 建议复习原书图表：第 322 页 - 前 10 步填充完成后的 AnalysisResult 字段
> **核心结论：前 10 步只做了"照抄 OAL 字面量"（变量名、source、attribute、filter、函数名）；真正的语义分析（指标类型、入口方法、字段列表）全部压在第 11 步 `DeepAnalysis`。**

#### 32.3 DeepAnalysis：把字面量翻译成类型信息（p323）

##### 32.3.1 确定 Metrics 父类（metricsClassName）

`DeepAnalysis` 首先**根据 `aggregationFunctionName` 确定当前指标的类型并填充 `metricsClassName` 字段**。示例中的 **`longAvg` 会查找到 `LongAvgMetrics` 类**。

> [!info] 建议复习原书图表：第 323 页 - aggregationFunctionName → Metrics 类的映射
> **核心结论：OAL 的聚合函数名（如 `longAvg`、`cpm`、`p99`）是一张"函数 → Java 父类"的映射表入口——`longAvg → LongAvgMetrics`、`cpm → CPMMetrics`、`p99 → PxxMetrics`。这与第 26 讲的继承体系完全吻合。**

##### 32.3.2 查找 @Entrance 入口方法（EntryMethod）

接下来**查找 `LongAvgMetrics` 类中 `@Entrance` 注解标注的入口方法**，即 **`combine()`** 方法，创建相应的 **`EntryMethod`** 对象填充到 `entryMethod` 字段中。**这里生成的 `EntryMethod` 对象不仅包含入口方法的名称，还会根据入口方法参数上的注解生成相应的参数表达式。**

```java
@Entrance
public void combine(@SourceFrom long summation, @ConstOne int count) {   // p324
    this.summation += summation;
    this.count += count;
}
```

> [!note] 两个注解的语义（呼应第 24 讲）
> 之前只关心方法内的逻辑，没关注方法以及参数上的注解：
> - **`@Entrance`**：标识该方法为**入口方法**；
> - **`@SourceFrom`**：标识该参数**来自 OAL 语句前面指定的 `source.sourceAttribute`**，即 `ServiceInstanceJVMGC.time`；
> - **`@ConstOne`**：标识该参数**固定为 1**。

**查找 `@Entrance` 标注方法的逻辑比较简单：就是遍历 `LongAvgMetrics` 以及父类的所有方法即可。** 处理 `@SourceFrom` 以及 `@ConstOne` 注解的相关代码：

```java
EntryMethod entryMethod = new EntryMethod();
result.setEntryMethod(entryMethod);
// @Entrance 注解标注的入口方法名
entryMethod.setMethodName(entranceMethod.getName());

// 根据入口方法的参数设置参数代码
for (Parameter parameter : entranceMethod.getParameters()) {
    Annotation[] parameterAnnotations = parameter.getAnnotations();
    Annotation annotation = parameterAnnotations[0];
    if (annotation instanceof SourceFrom) {
        entryMethod.addArg("source." + ClassMethodUtil
             .toGetMethod(result.getSourceAttribute()) + "()");
    } else if (annotation instanceof ConstOne) {
        entryMethod.addArg("1");
    }
    // 还有针对其他注解的处理，例如 @Expression、@ExpressionArg0 等，不再展开
}
```

> [!tip] 参数表达式的生成规则
> - `@SourceFrom` → **`"source." + toGetMethod(sourceAttribute) + "()"`**，示例中即 **`source.getTime()`**；
> - `@ConstOne` → **字面量 `"1"`**；
> - 还有其他注解（`@Expression`、`@ExpressionArg0` 等）未展开。
>
> 于是 `combine(source.getTime(), 1)` 这行代码就是**从注解推导出来的**，不是手写的。

##### 32.3.3 两个字段集合（p324）

| 集合 | 来源 |
| --- | --- |
| **`persistentFields`** | 扫描 `LongAvgMetrics` 中的**全部字段**，将所有 **`@Column` 注解**标注的字段封装成 **`DataColumn`** 对象记录进来 |
| **`fieldsFromSource`** | 根据 `sourceName` 字段的值从 **`generator-scope-meta.yml`** 文件中查找该 source 默认新增的字段。示例中 **`InstanceJvmOldGcTimeMetrics` 需要新增 `entityId`、`serviceId` 两个字段**（与之前分析相同） |

> [!note] `generator-scope-meta.yml` 的作用
> 它是一张"**source → 该 source 需要额外注入哪些字段**"的配置表。**正是因为 ServiceInstance 这一档 source 会注入 `entityId` + `serviceId`，生成的 `InstanceJvmOldGcTimeMetrics` 的 `id()` 才会是 `serviceInstanceId + timeBucket` 结构**（呼应第 26 讲）。

到此，该 `AnalysisResult` 对象填充完毕。**在第 11 步 `exitAggregationStatement()` 方法的最后，会将该 `AnalysisResult` 对象记录到 `OALScripts.metricsStmts` 集合中，作为后续 FreeMarker 填充模板的数据。**

#### 32.4 MetricsImplementor.ftl 模板（p325）

完成全部 OAL 语句处理之后，会把 `OALScripts` 对象传入 **`FileGenerator`** 完成 Java 代码生成。`FileGenerator` 的构造方法中会初始化 **`Configuration`** 对象（与前面 FreeMarker 示例相同）。

`FileGenerator.generate()` 会**遍历全部 `AnalysisResult` 对象，为每个 `AnalysisResult` 生成相应的 Metrics 类以及 Dispatcher 类**。创建 Metrics 类时使用 **`MetricsImplementor.ftl`** 模板：

```java
void generateMetricsImplementor(AnalysisResult result, Writer output) {
   configuration.getTemplate("MetricsImplementor.ftl")
        .process(result, output);
}
```

**模板核心片段（字段生成逻辑 + `id()` 方法逻辑）：**

```ftl
<!-- 直接获取 AnalysisResult 中相应的字段值，生成的 @Stream 注解 -->
@Stream(name = "${tableName}",
        scopeId = ${sourceScopeId},
        builder = ${metricsName}Metrics.Builder.class,
        processor = MetricsStreamProcessor.class)
<!-- 填充类名以及父类名称 -->
public class ${metricsName}Metrics extends ${metricsClassName}      // p326
    implements WithMetadata {
<!-- 遍历 AnalysisResult 中的 fieldsFromSource 集合，生成相应的字段 -->
<#list fieldsFromSource as sourceField>
    <!-- 设置 @Column 注解的名称 -->
    @Setter @Getter @Column(columnName = "${sourceField.columnName}")
    <!-- 根据配置是否添加 @IDColumn 注解 -->
    <#if sourceField.isID()>@IDColumn</#if>
    private ${sourceField.typeName} ${sourceField.fieldName};
</#list>
@Override public String id() {
    String splitJointId = String.valueOf(getTimeBucket());
<#list fieldsFromSource as sourceField> <#if sourceField.isID()>
    <!-- 根据 ID 配置决定是否参与构造 Document Id -->
    <#if sourceField.getTypeName() == "java.lang.String">
        splitJointId += Const.ID_SPLIT + ${sourceField.fieldName};
    <#else>
        splitJointId += Const.ID_SPLIT + String.valueOf(${sourceField.fieldName});
    </#if> </#if> </#list>
    return splitJointId;
}
<!-- 省略后续其他方法 -->
}
```

> [!tip] `id()` 的生成规则（对应第 26 讲的结论）
> **`id()` 永远是 `String.valueOf(getTimeBucket())` 起头，然后把所有带 `@IDColumn` 的字段用 `Const.ID_SPLIT` 依次拼上去**（String 直接拼，其他类型 `String.valueOf()`）。
> 这正好解释了：
> - `AllP*Metrics` 无额外 ID 字段 → `id()` = 时间桶；
> - `ServiceP*Metrics` 有 serviceId 被标 `@IDColumn` → `id()` = `timeBucket_serviceId`。

Metrics 类其他方法的生成方式与 `id()` 方法类似，只是使用的 `AnalysisResult` 字段不同。**可以将 `MetricsImplementor.ftl` 模板与 `InstanceJvmOldGcTimeMetrics.java` 进行比较，便于理解。**

#### 32.5 DispatcherTemplate.ftl 模板（p326）

回顾：不同 Dispatcher 实现会对关联的 Source 进行分析并转换成 Metrics 传入 `MetricsStreamProcessor` 进行后续流处理。**例如 `ServiceInstanceJVMGCDispatcher` 会将一个 `ServiceInstanceJVMGC` 对象转换成四个 Metrics 对象。**

生成 Dispatcher 实现类之前，`FileGenerator` 会把**由同一个 Source 衍生出来的 Metrics 封装到一个 `DispatcherContext` 对象**，其核心字段：

```java
private String source;                              // Source 名称
private String packageName;                         // Dispatcher 所在包名
// 该 Source 所有衍生 Metrics 对应的 AnalysisResult 对象集合
private List<AnalysisResult> metrics = new ArrayList<>();     // p327
```

生成 Dispatcher 实现类使用 **`DispatcherTemplate.ftl`** 模板，填充数据来自 `DispatcherContext`，入口是 `FileGenerator.generateDispatcher()`：

```java
void generateDispatcher(AnalysisResult result, Writer output) {
    String scopeName = result.getSourceName();
    // 根据 Source 名称查找相应的 DispatcherContext
    DispatcherContext context = allDispatcherContext.getAllContext().get(scopeName);
    // 生成 Dispatcher 实现类的代码并写入到指定文件中
    configuration.getTemplate("DispatcherTemplate.ftl")
           .process(context, output);
}
```

**`DispatcherTemplate.ftl` 会遍历 `DispatcherContext.metrics` 集合为每个 Metrics 生成相应的 `do*()` 方法：**

```ftl
<#list metrics as metrics>   <!-- 遍历 DispatcherContext.metrics 集合 -->
    <!-- 填充 do*() 方法签名 -->
    <!-- 示例中对应 doInstanceJvmOldGcTime(ServiceInstanceJVMGC) 方法 -->
    private void do${metrics.metricsName}(${source} source) {
        <!-- 创建相应的 Metrics 实例 -->
        ${metrics.metricsName}Metrics metrics = new ${metrics.metricsName}Metrics();
    <#if metrics.filterExpressions??>
        <!-- 根据 OAL 语句中 filter 表达式生成对 source 过滤的代码(略) -->
    </#if>
        <!-- 下面开始填充 Metrics 对象 -->
        metrics.setTimeBucket(source.getTimeBucket());
    <#list metrics.fieldsFromSource as field>
        metrics.${field.fieldSetter}(source.${field.fieldGetter}());
    </#list>
        <!-- 根据 AnalysisResult.entryMethod 生成调用入口方法的代码 -->
        <!-- doInstanceJvmOldGcTime() 方法中调用的是 combine() 方法 -->
        metrics.${metrics.entryMethod.methodName}(
          <!-- 生成入口方法的参数 -->
           <#list metrics.entryMethod.argsExpressions as arg>
             ${arg}<#if arg_has_next>, </#if></#list>
         );
        MetricsStreamProcessor.getInstance().in(metrics);
    }
</#list>
```

**生成的 `do*()` 方法的四步骨架：**

1. `new XxxMetrics()`；
2. （可选）按 OAL 的 `filter` 表达式生成过滤代码；
3. `setTimeBucket()` + 逐个 `fieldsFromSource` 字段 setter（值来自 `source.getXxx()`）；
4. 调用**入口方法**（参数由 `entryMethod.argsExpressions` 生成）→ **`MetricsStreamProcessor.getInstance().in(metrics)`**。

> [!info] 建议复习原书图表：第 327 页 - ServiceInstanceJVMGCDispatcher 转换出的四个 Metrics
> **核心结论：一个 Source 对应一个 Dispatcher 类，类中每个 `do*()` 方法对应一条 OAL 语句——"同一个 Source 能出几个指标"完全由 `official_analysis.oal` 里写了几条 `from(该Source…)` 决定。**

可以把 `DispatcherTemplate.ftl` 生成 `do*()` 方法的逻辑与生成后的 `ServiceInstanceJVMGCDispatcher.doInstanceJvmOldGcTime()` 方法进行比较。

#### 32.6 内置 OAL 引擎（6.3 版本起）（p328）

**从 6.3 版本开始，SkyWalking 将 OAL 引擎内置到 OAP Server 中，在 OAP Server 启动时会动态生成 Metrics 类实现以及相应 Dispatcher 实现。** 可以在 `CoreModuleProvider.prepare()` 中看到下面这段代码（6.3 版本之后的代码）：

```java
oalEngine = OALEngineLoader.get();
oalEngine.setStreamListener(streamAnnotationListener);
oalEngine.setDispatcherListener(receiver.getDispatcherManager());
oalEngine.start(getClass().getClassLoader());
```

在 **`oalEngine.start()`** 方法中会**解析 `official_analysis.oal` 文件得到 `OALScripts` 对象，然后使用 Javassist 和 FreeMarker 生成 Metrics 和 Dispatcher 实现类，最后直接通过传入的 ClassLoader 加载到 JVM**。

> [!warning] 版本差异（重要考点）
> **6.3 版本中生成代码的核心实现与 6.2 版本中生成代码的核心实现基本类似，只有以下微小区别：**

| # | 6.3 之后 | 6.2 |
| --- | --- | --- |
| 1 | OAL 语法**略有改动**，但改动很小，不影响理解 | 原语法 |
| 2 | **运行时生成代码** | **编译期生成** |
| 3 | 生成代码使用 **Javassist + FreeMarker** | **只使用 FreeMarker** |
| 4 | 生成的代码**默认不会保存到磁盘** | 落盘到 `target/generated-sources` |

> [!tip] 怎么看到 6.3 运行时生成的源码？
> **在环境变量中设置 `SW_OAL_ENGINE_DEBUG=Y` 参数**，即可保存运行时生成的 Java 文件。可以对比 6.2 和 6.3 生成的 Java 代码，会发现两者区别不大。

> [!note] `setStreamListener` / `setDispatcherListener` 的意义
> 运行时生成完类之后，还要把它"接回" OAP 的两套体系：**`@Stream` 注解交给 `streamAnnotationListener` 建 Worker 链（呼应第 30 讲），Dispatcher 注册到 `DispatcherManager`（呼应第 24 讲）**——这正是 `oalEngine` 两个 listener setter 的作用。

> [!question] 自测（第 32 讲）
> 1. `OALScripts` 底层封装什么？一个 `AnalysisResult` 对应什么？
> 2. `ScriptParser` 用什么模式遍历 AST？
> 3. 11 个回调方法各自的职责？哪一步做语义分析？
> 4. `exitVariable()` 填充哪三个字段？会做什么处理？
> 5. `DeepAnalysis` 做的三件大事是什么？
> 6. `@Entrance` / `@SourceFrom` / `@ConstOne` 各标识什么？`combine(source.getTime(), 1)` 是怎么推导出来的？
> 7. `persistentFields` 与 `fieldsFromSource` 分别来自哪里？`generator-scope-meta.yml` 是干什么的？
> 8. `MetricsImplementor.ftl` 生成的 `@Stream` 注解有哪四个属性？
> 9. `id()` 方法的生成规则？`@IDColumn` 起什么作用？String 与非 String 拼接有何差异？
> 10. `DispatcherContext` 的三个字段？`generateDispatcher()` 怎么找到 context？
> 11. `DispatcherTemplate.ftl` 生成的 `do*()` 方法四步骨架？
> 12. 一个 Source 对应几个 Dispatcher 类？一个 `do*()` 对应什么？
> 13. 6.3 与 6.2 在 OAL 引擎上的四点区别？
> 14. 怎么把运行时生成的代码保存到磁盘？

---

### 第 33 讲 优化 Trace 上报性能，让你的 OAP 集群轻松抗住百万流量（p329）

> [!abstract] 本讲主线
> Agent 侧 `TraceSegmentServiceClient` 原来用 **gRPC 客户端流式**上报。面对尖峰流量、实例扩容、网络中断三类风险，本讲把它改造成 **可配置的上报方式（gRPC / Kafka）**：Agent 侧抽象出 `SegmentReportStrategy`，OAP 侧新增 `TraceSegmentReportServiceConsumer` 消费 Kafka。前半讲是 **Kafka 核心概念速读**，后半讲是**改造实操**。

#### 33.1 背景：gRPC 上报的三类挑战（p329）

**现状**：Agent 中的 `TraceSegmentServiceClient` 上报 TraceSegment 数据的方式是 **gRPC（客户端流式发送）**。使用客户端流式 gRPC **可以向服务端发送批量数据；服务端接收时不必等所有消息全收齐之后再发送响应，而是在接收到第一条消息的时候就及时响应**——这显然比 HTTP 1.1 的交互方式更快地提供了响应。

**但这种上报方式在微服务架构中依然面临挑战：**

| 挑战 | 描述 |
| --- | --- |
| **尖峰流量** | 某段时间用户请求量突增 → 整个后端产生的 Trace 上报请求增多 → 若 OAP 集群无法处理这个尖峰流量，**可能导致整个 OAP 被拖垮** |
| **连接数耗尽** | 某些服务扩容 → 每个后端服务实例上报 Trace 都要创建连接 → **可能将整个 OAP 集群的对外连接数耗尽** |
| **数据残缺** | 通过 gRPC 上报过程中网络连接意外断开或某台 OAP 服务突然宕机 → 该条 Trace 数据只接收了部分 → **只能展示出一条断掉的 Trace 链** |

**改为 Kafka 上报的三点好处：**

| 好处 | 说明 |
| --- | --- |
| **削峰** | Trace 数据先写入 Kafka，再由 OAP 消费。**出现尖峰流量时会先缓存到 Kafka 集群**，OAP 不会被突增流量打垮；尖峰过去后 OAP 会把缓存数据全部消费掉 |
| **扩展性** | 当 Trace 数据或 JVM 监控数据增大到 OAP 集群处理上限后，**只需增加新的 OAP 服务即可** |
| **多副本** | Kafka 中的消息会有多个副本，**即使 Kafka 集群的一台机器或 OAP 集群的一个实例宕机，也不会导致数据丢失** |

#### 33.2 Kafka 基础入门（p329）

> [!info] 建议复习原书图表：第 329 页 - Kafka 整体架构与核心概念
> **核心结论：Kafka 的横向扩展能力全部建立在 Partition 上——一个 Topic 拆成多个 Partition 分布到不同 Broker，Partition 既是并行单位也是顺序保证的最小单位。**

##### 33.2.1 核心概念

| 概念 | 说明 |
| --- | --- |
| **消息（Message）** | Kafka 中最基本的**数据单元**，是一串主要由 **key 和 value** 构成的字符串，key 和 value 也都是 **byte 数组**。**key 的主要作用是根据一定的策略将此消息路由到指定的 Partition**，从而保证**包含同一 key 的消息全部写入同一分区**。**消息的真正有效负载是 value**。为提高网络和存储利用率，**Producer 会批量发送消息并在发送之前对消息进行压缩** |
| **Producer** | 负责将消息发送到 Kafka 集群，即按一定规则推送到 Topic 的 Partition。**分区规则可以有很多种**：根据消息 key 的 Hash 值选择 Partition，或按序轮询该 Topic 全部 Partition |
| **Broker** | Kafka 集群中一个单独的 Kafka Server 就是一个 Broker。主要工作：**接收 Producer 发来的消息、为其分配 offset 并将消息保存到磁盘**；同时接收 Consumer 以及其他 Broker 的请求并处理返回 |
| **Topic** | 存储消息的**逻辑概念**，可看作一个消息集合。每条消息都存储到一个 Topic 中。**每个 Topic 可以有多个生产者 push 消息，也可以有任意多个消费者消费** |
| **Partition** | 每个 Topic 可划分成一个或多个 Partition，**同一 Topic 下不同分区包含的消息是不同的**。每个消息添加到 Partition 时会被分配一个 **offset**（消息在此分区中的唯一编号） |

> [!warning] 顺序性的边界（高频考点）
> **Kafka 通过 offset 保证消息在分区内的顺序；offset 的顺序性不跨分区——Kafka 只保证同一个分区内的消息有序，同一 Topic 的多个分区之间的消息不保证顺序。**

**Partition 与 Log / Segment 的关系：**

- 同一 Topic 的不同 Partition 会**分配在不同的 Broker** 上。**Partition 是 Kafka 水平扩展性的基础**——通过增加服务器并在其上分配 Partition，可增加 Kafka 的并行处理能力；
- **Partition 在逻辑上对应着一个 Log**，Producer 写入 Partition 实际是写入 Partition 对应的 Log；
- **Log 是一个逻辑概念，可以对应到磁盘上的一个文件夹**。**Log 由多个 Segment 组成，每个 Segment 对应一个日志文件和索引文件**；
- 面对海量数据时为避免超大文件，**每个日志文件的大小是有限制的，超出限制后则创建新的 Segment** 继续提供服务；
- **因为 Kafka 采用顺序 IO，所以只向最新的 Segment 追加数据**；
- 为权衡文件大小、索引速度、占用内存等多方面因素，**索引文件采用稀疏索引的方式**，文件大小不会很大，**运行时会将其内容映射到内存，提高索引速度**。

##### 33.2.2 保留策略 & 日志压缩（p330）

**保留策略（Retention Policy）**：无论消费者是否已消费，Kafka 都会一直保存消息，但**不会像数据库那样长期保存**。为避免磁盘被占满，Kafka 配置保留策略**周期性删除陈旧消息**。两种策略：

| 策略 | 触发条件 |
| --- | --- |
| 按时间 | 消息在 Kafka 中保存的时间**超过指定时间**即可被删除 |
| 按大小 | Topic 所占日志文件大小**大于一个阈值**，则开始删除最旧的消息 |

**Kafka 会启动一个后台线程定期检查是否存在可以删除的消息**。保留策略配置非常灵活，**可以有全局配置，也可以针对 Topic 配置覆盖全局配置**。

**日志压缩（Log Compaction）**：在很多场景中，key 与 value 的对应关系不断变化（像数据库中的数据不断被修改），**消费者只关心 key 对应的最新 value 值**。此时可开启日志压缩：**Kafka 在后台启动一个线程，定期将相同 key 的消息进行合并，只保留最新的 value 值**。

> [!info] 建议复习原书图表：第 330 页 - 日志压缩工作原理（简化版）
> **核心结论：日志压缩是"按 key 去重留新"的后台合并过程，与"按时间/大小整段删除"的保留策略是两套完全不同的机制——前者保留每个 key 的最新值，后者直接删旧数据。**

##### 33.2.3 Replica / ISR / HW / LEO（p331）

**Replica**：Kafka 对消息进行冗余备份，**每个 Partition 可以有多个 Replica（副本）**，每个 Replica 中包含的消息是一样的。**每个 Partition 的 Replica 集合中会选举出一个 Leader Replica**（Kafka 在不同场景下采用不同的选举策略）。**所有读写请求都由 Leader Replica 处理**，其他都是 **Follower Replica**，**仅仅从 Leader Replica 处把数据拉取到本地之后同步更新到自己的 Log 中**。

- **每个 Partition 至少有一个 Replica**；当只有一个 Replica 时，就只有 Leader、没有 Follower；
- **一般情况下同一 Partition 的多个 Replica 会被分配到不同的 Broker**，这样 Leader 所在 Broker 宕机后可重新选举新 Leader 继续服务。

**ISR 集合（In-Sync Replica）**：表示目前"**可用（alive）**且**消息量与 Leader 相差不多**"的副本集合，是整个副本集合的一个**子集**。实际含义是 ISR 中的副本必须满足两个条件：

1. **副本所在节点必须维持着与 ZooKeeper 的连接**；
2. **副本最后一条消息的 offset 与 Leader 副本最后一条消息的 offset 之间的差值不能超出指定的阈值**。

**每个分区中的 Leader Replica 都会维护此分区的 ISR 集合**。写请求先由 Leader 处理，Follower 再从 Leader 拉取，这个过程有一定延迟，**只要未超出阈值都可以容忍**。若 Follower 出现异常（宕机、长时间 GC 导致 Kafka 僵死、网络断开导致长时间未拉取同步），**就会违反上面两个条件，从而被 Leader Replica 踢出 ISR 集合**。Follower 恢复后继续同步，**当"追上" Leader（即最后一条消息的 offset 差值小于指定阈值）时，会被重新加入 ISR 集合**。

**HW & LEO**（p332）：

| 概念 | 全称 | 含义 |
| --- | --- | --- |
| **HW** | **HighWatermark** | 标记了一个特殊的 offset。**消费者只能拉取到 HW 之前的消息，HW 之后的消息对消费者不可见**。**HW 由 Leader Replica 管理**：当 ISR 集合中全部 Follower 都拉取了 HW 指定消息进行同步后，Leader 递增 HW。Kafka 官网把 HW 之前的消息状态称为"**commit**"——这些消息在多个 Replica 中同时存在，**即使 Leader 损坏也不会出现数据丢失** |
| **LEO** | **Log End Offset** | **所有 Replica 都会有**的一个 offset 标记，**指向追加到当前 Replica 的最后一个消息的 offset**。Producer 向 Leader 追加消息时 Leader 的 LEO 递增；Follower 成功拉取并更新到本地时 Follower 的 LEO 增加 |

**一条消息（offset=11）从写入到可见的五步：**

1. ① Producer 向此 Partition 推送消息；
2. ② **Leader Replica 将消息追加到 Log 中，并递增其 LEO**；
3. ③ **Follower Replica 从 Leader Replica 拉取消息进行同步**；
4. ④ **Follower Replica 将拉取到的消息更新到本地 Log 中，并递增其 LEO**；
5. ⑤ **当 ISR 集合中所有 Replica 都完成了对 offset=11 的消息的同步，Leader Replica 会递增 HW**。

**①~⑤ 步完成之后，offset=11 的消息就对 Consumer 可见了。**

> [!tip] ISR 是对"同步复制 vs 异步复制"的折中（核心考点）
> | 方案 | 缺陷 |
> | --- | --- |
> | **同步复制** | 要求所有能工作的 Follower 都复制完才算提交成功。**一旦有一个 Follower 故障，HW 无法递增、消息无法提交、消费者获取不到消息**——故障 Follower 会拖慢整个系统甚至导致不可用 |
> | **异步复制** | Leader 收到消息即认为提交成功。**若所有 Follower 同步都很慢、远远落后于 Leader，此时 Leader 所在 Broker 宕机，重新选举出的新 Leader 中没有原 Leader 的消息，就出现了消息丢失** |
>
> **Kafka 的方案**：① 当 Follower 延迟过高时**将其踢出 ISR 集合**，消息依然可以快速提交、Producer 快速得到响应，**避免高延时 Follower 影响整个集群性能**；② Leader 宕机时**优先从 ISR 集合中选举新 Leader**，新 Leader 包含 HW 之前的全部消息，**避免消息丢失**。
> 另外：**Follower 可以批量地从 Leader 复制消息（加快网络 I/O），更新消息时批量写磁盘（加速磁盘 I/O），极大减少了 Follower 与 Leader 的差距**。

##### 33.2.4 Cluster & Controller / Consumer / Consumer Group（p333）

**Cluster & Controller**：多个 Broker 组成一个 Cluster 对外提供服务，**每个 Cluster 中选举出一个 Broker 担任 Controller**——**Controller 是 Kafka 集群的指挥中心**，其他 Broker 听从其指挥实现相应功能。**Controller 负责管理分区的状态、管理每个分区的 Replica 状态、监听 ZooKeeper 中数据的变化等工作**。**Controller 也是一主多从的实现**，所有 Broker 都会监听 Controller Leader 的状态，出现故障时重新选举。

**Consumer**：从 Topic 中拉取消息并消费。**某个消费者消费到 Partition 的哪个位置（offset）的相关信息，是 Consumer 自己维护的**（示例中三个消费者同时消费同一 Partition，各自管理自己的消费位置）。

> [!tip] 为什么 offset 由 Consumer 自己维护？
> 三个理由：① **避免 Kafka Server 端维护消费位置的开销**，尤其在消费数量较多时；② 若由 Server 端管理，**一旦出现延时或消费状态丢失，将影响大量 Consumer**；③ **提高 Consumer 灵活性**——Consumer 可以修改消费位置，实现针对某些特殊 key 的消息反复消费或跳过某些消息。

**Consumer Group**：多个 Consumer 可以组成一个 Consumer Group，**一个 Consumer 只能属于一个 Consumer Group**。**Consumer Group 保证其订阅的 Topic 的每个 Partition 只被分配给此 Consumer Group 中的一个消费者处理**。若不同 Consumer Group 订阅同一 Topic，**彼此之间不会干扰**。

| 想要的效果 | 做法 |
| --- | --- |
| **"广播"**（一条消息被多个 Consumer 同时消费） | 把**每个 Consumer 放入单独的一个 Consumer Group** |
| **"独占"**（一条消息只被一个 Consumer 消费） | 把**所有 Consumer 放入一个 Consumer Group** |

Kafka 官网将 Consumer Group 称为"**逻辑上的订阅者**（logical subscriber）"。

**Consumer Group 的两大能力：**

- **水平扩展**：Consumer 处理能力不足时，**向 Consumer Group 中添加消费者，触发 Rebalance 重新分配 Partition 与 Consumer 的对应关系**（示例中 Consumer3 原本消费 Partition2/3，加入 Consumer4 后 Consumer3 只消费 Partition3）；
- **故障转移**：Consumer 宕机时，**Consumer Group 自动重新分配 Partition**（示例中 Consumer4 宕机后由 Consumer3 接管其 Partition）。

> [!warning] Consumer 不是越多越好
> **当消费者数量超过 Partition 的数量时，会导致有 Consumer 分配不到 Partition，从而造成 Consumer 的浪费。**

> [!info] 建议复习原书图表：第 335~336 页 - Kafka 集群完整架构总结图
> **核心结论：Producer 按路由规则把消息发到指定分区 Leader 所在 Broker → Leader 追加 Log → Follower 同步 → ISR 全部同步完则 HW 增加并返回响应；Consumer 加入 Group 触发 Rebalance 分配 Partition → 自行确定消费位置 → 向 Leader 拉取（Leader 校验 offset 后批量返回）。**

#### 33.3 Kafka 环境搭建（p336）

##### 33.3.1 ZooKeeper（p336）

Kafka 集群**有一些元数据和选举操作会依赖 ZooKeeper**，需先启动 ZooKeeper 集群。前文搭建 demo-webapp / demo-provider 示例时已搭建好 ZooKeeper 环境，直接启动即可（呼应第 20/21 讲）。

##### 33.3.2 Scala 环境（p336）

**Kafka 是使用 Scala 语言编写的**，Scala 是一种现代多范式编程语言，**集成了面向对象和函数式编程的特性**，需要运行在 Java 虚拟机之上。这里使用 **Scala 2.13** 版本（需先安装 JDK8）：

```bash
tar -zxf scala-2.13.1.tgz
```

编辑 `.bash_profile` 添加 `$SCALA_HOME`：

```bash
export SCALA_HOME=/Users/xxx/scala-2.13.1
export PATH=$PATH:$JAVA_HOME:$SCALA_HOME/bin
```

```bash
source .bash_profile
scala -version
# Scala code runner version 2.13.1 -- Copyright 2002-2019, LAMP/EPFL and Lightbend, Inc.
```

> [!warning] 原文笔误
> 原文写的是"添加 `$SCALA_HONME`"（HOME 拼成了 HONME），环境变量本身写作 `SCALA_HOME`。**按原文标注，实际以 `SCALA_HOME` 为准。**

##### 33.3.3 安装与启动 Kafka（p337）

从 Kafka 官网（http://kafka.apache.org/downloads.html）下载二进制安装包，**目前最新版本是 2.4.0**，选择**在 Scala 2.13 上打包出的二进制包**。

```bash
tar -zxf kafka_2.13-2.4.0.tgz
# 进入解压后的目录，创建一个空目录 logs 作为存储 Log 文件的目录
vim ./config/server.properties
# A comma separated list of directories under which to store log files
log.dirs=/Users/xxx/kafka_2.13-2.4.0/logs
# 启动 Kafka（关注日志，不报错即可）
./bin/kafka-server-start.sh ./config/server.properties
```

##### 33.3.4 验证（p339）

用 Kafka 自带的命令行 Producer / Consumer 验证。先创建 Topic "test"：

```bash
./bin/kafka-topics.sh --create --zookeeper localhost:2181 \
   --replication-factor 1 --partitions 1 --topic test
# 输出下面的一行，即为创建成功
Created topic test.
```

启动命令行 Producer 并输入一条消息：

```bash
./bin/kafka-console-producer.sh --broker-list localhost:9092 --topic test
>This is a test Message
```

启动命令行 Consumer 接收消息：

```bash
./bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test --from-beginning
>This is a test Message
```

#### 33.4 Agent 侧改造（p339）

**现状**：SkyWalking Agent 在 TraceSegment 结束的时候，会通过 `TraceSegmentServiceClient` 将 TraceSegment 序列化并发送给后端 OAP。

**改造目标**：把单一的 gRPC 上报方式修改成**可配置的上报方式**（gRPC 调用 或 Kafka 方式）。

> [!info] 建议复习原书图表：第 339 页 - 改造后的结构图
> **核心结论：抽象出 `SegmentReportStrategy` 接口 + `AbstractSegmentReportStrategy` 抽象类（模板方法）+ `GrpcSegmentReporter` / `KafkaSegmentReporter` 两个实现，`TraceSegmentServiceClient` 只依赖抽象。**

##### 33.4.1 SegmentReportStrategy 与抽象基类（p340）

```java
public interface SegmentReportStrategy extends GRPCChannelListener{
    void report(List<TraceSegment> data);
}
```

在 **`AbstractSegmentReportStrategy`** 抽象类的 `report()` 方法中会**根据当前发送请求打印日志信息（与 `TraceSegmentServiceClient.printUplinkStatus()` 方法类似），然后将请求委托给抽象方法 `doReport()`**，该方法由子类 **`KafkaSegmentReporter`** 和 **`GrpcSegmentReporter`** 具体实现。

> [!note] 典型模板方法模式
> `report()` 做通用逻辑（打日志）→ `doReport()` 交给子类做实际发送。与第 28 讲 `JettyJsonHandler` 的 `doGet()/doPost()` 是同一套路。

**`GrpcSegmentReporter`** 使用 gRPC 方式上报，**具体逻辑与 `TraceSegmentServiceClient` 原有的 gRPC 上报方式相同**（不再展开）。

> [!warning] 原文命名不一致
> 原文先后出现 **`GrpcSegmentReportor`**（p340）与 **`GrpcSegmentReporter`**（p341），**按原文保留，实际类名以 `GrpcSegmentReporter` 为准。**

##### 33.4.2 KafkaSegmentReporter（p340）

先引入 Kafka Client 依赖：

```xml
<dependency>
    <groupId>org.apache.kafka</groupId>
    <artifactId>kafka-clients</artifactId>
    <version>2.4.0</version>
</dependency>
```

**大致逻辑：将序列化后的 `UpstreamSegment` 数据封装成一条消息，然后通过 Kafka Client 发送到指定的 Topic 中。** 构造函数中初始化 `KafkaProducer`：

```java
public KafkaSegmentReporter(String topic) {
    if (!StringUtil.isEmpty(topic)) {
        this.topic = topic;          // 默认 topic 为 "sw_segment_topic"
    }
    Properties props = new Properties();
    // Kafka 服务端的主机名和端口号，关于 Kafka 集群的配置可以写到 agent.config
    // 配置文件中，然后通过 Config 读取，这里为了演示简单，直接硬编码了
    props.put("bootstrap.servers", "localhost:9092");
    // UpstreamSegmentSerializer 用来将 UpstreamSegment 对象序列化成字节数组
    props.put("value.serializer", "org.apache.skywalking.apm.agent
          .core.remote.UpstreamSegmentSerializer");
    producer = new KafkaProducer<>(props);   // 生产者的核心类
}
```

> [!note] `KafkaProducer` 是线程安全的
> 原文明确指出：**KafkaProducer 是 Kafka Producer 的核心对象，它是线程安全的。**

`doReport()` 实现（**发送之前会使用上面指定的 `UpstreamSegmentSerializer` 将 `UpstreamSegment` 序列化成字节数组**）：

```java
public void doReport(List<TraceSegment> data) {                    // p341
    for (TraceSegment segment : data) {
        // 将 TraceSegment 封装成 UpstreamSegment 对象
        UpstreamSegment upstreamSegment = segment.transform();
        // 只添加了消息 value，并未指定消息的 key
        ProducerRecord<Object, UpstreamSegment> record =
                new ProducerRecord<>(topic, upstreamSegment);
        // 发送消息
        producer.send(record, (recordMetadata, e) -> {
            if (e != null) {   // 该回调用来监听发送过程中出现的异常
                segmentUplinkedCounter += data.size();
                segmentAbandonedCounter += data.size();
            }
        });
    }
}
```

> [!warning] 注意：没有指定消息的 key
> `new ProducerRecord<>(topic, upstreamSegment)` **只给了 value，没有 key**。这意味着消息会按默认分区规则（轮询）散到各 Partition，**同一条 Trace 的不同 Segment 可能落到不同分区**，也就**失去了按 key 保序的能力**。若希望同一 Trace 的 Segment 有序，需要给 key 赋值（如 traceId）。**原文未展开此点，属改造的一个可优化项。**

##### 33.4.3 修改 TraceSegmentServiceClient（p341）

在 `prepare()` 中根据配置选择上报方式：

```java
public void prepare() throws Throwable {
    ServiceManager.INSTANCE.findService(GRPCChannelManager.class)
        .addChannelListener(this);
    if (Config.Report.strategy == Strategy.GRPC) {
        segmentReportStrategy = new GrpcSegmentReporter();
    } else {
        segmentReportStrategy = new
             KafkaSegmentReporter(Config.Report.topic);
    }
}
```

从 DataCarrier 中消费 TraceSegment 时，**只需委托给当前 `SegmentReportStrategy` 对象**：

```java
public void consume(List<TraceSegment> data) {
    segmentReportStrategy.report(data);
}
```

最后在 demo-webapp、demo-provider 使用的 **`agent.config`** 配置文件末尾添加如下配置，切换为 Kafka 上报：

```
report.strategy = ${SW_LOGGING_LEVEL:KAFKA}
```

> [!warning] 原文占位符疑似笔误
> 配置项写的是 `${SW_LOGGING_LEVEL:KAFKA}`——**前缀却是 LOGGING_LEVEL**。按原文保留，实际应为类似 `${SW_REPORT_STRATEGY:KAFKA}` 的形式。

相应地在 `Config` 中添加 `Report` 内部类来读取该配置：

```java
public static class Report{
    public static Strategy strategy = Strategy.GRPC;
}
```

#### 33.5 trace-receiver-plugin 侧改造（p342）

trace-receiver-plugin 插件本身使用 **`TraceSegmentReportServiceHandler`** 处理 gRPC 方式上报的 `UpstreamSegment` 数据，**相关逻辑无须做任何修改**。

为处理 Kafka 上报方式，先引入同样的 Kafka Client 依赖（`kafka-clients` 2.4.0），然后添加 **`TraceSegmentReportServiceConsumer`** 类，构造函数中初始化 Kafka Consumer：

```java
public TraceSegmentReportServiceConsumer(SegmentParseV2.Producer segmentProducer, String topic) {
    Properties props = new Properties();
    props.put("bootstrap.servers", "localhost:9092");   // Broker 的地址
    props.put("group.id", "sw_trace");                  // 所属 Consumer Group 的 Id
    props.put("enable.auto.commit", "true");            // 自动提交 offset
    props.put("auto.commit.interval.ms", "1000");       // 自动提交 offset 的时间间隔
    props.put("session.timeout.ms", "30000");
    // value 使用的反序列化器
    props.put("value.deserializer","org.apache.skywalking.oap.server
.receiver.trace.provider.handler.kafka.UpstreamSegmentDeserializer");
    this.consumer = new KafkaConsumer<>(props);
    this.segmentProducer = segmentProducer;
    this.topic = topic;
    // 负责消费的线程
    this.consumerExecutor = Executors.newSingleThreadScheduledExecutor();
}
```

**Consumer 参数速记：**

| 参数 | 值 | 含义 |
| --- | --- | --- |
| `bootstrap.servers` | `localhost:9092` | Broker 地址 |
| `group.id` | `sw_trace` | 所属 Consumer Group |
| `enable.auto.commit` | `true` | 自动提交 offset |
| `auto.commit.interval.ms` | `1000` | 自动提交间隔 |
| `session.timeout.ms` | `30000` | 会话超时 |
| `value.deserializer` | `...UpstreamSegmentDeserializer` | value 反序列化器 |

**`start()` 方法启动任务，调用 `consume()` 消费指定的 Kafka Topic（默认 `sw_segment_topic`）**：

```java
private void consume() {                                   // p343
    consumer.subscribe(Arrays.asList(topic));              // 订阅 Topic
    while (true) {
        // 从 Kafka 集群拉取消息，每次 poll() 可以拉取多个消息
        ConsumerRecords<String, UpstreamSegment> records = consumer.poll(100);
        // 消费消息
        for (ConsumerRecord<String, UpstreamSegment> record : records) {
            segmentProducer.send(record.value(), SegmentSource.Agent);
        }
    }
}
```

> [!warning] 原文笔误
> 原文写作"调用 **`cosume()`** 方法"（少一个 n），方法定义为 `consume()`。**按原文标注。**

为在插件启动时一并启动 Consumer，需要在 **`TraceModuleProvider.start()`** 中添加：

```java
String reportStrategy = moduleConfig.getReportStrategy();
if(!StringUtil.isEmpty(reportStrategy) && "kafka".equals(reportStrategy.toLowerCase())){
    segmentReportServiceConsumer = new
        TraceSegmentReportServiceConsumer(segmentProducerV2, moduleConfig.getKafkaTopic());
    segmentReportServiceConsumer.start();
}
```

最后在 `application.yml` 以及 **`TraceServiceModuleConfig`** 中添加配置项：

```java
public class TraceServiceModuleConfig extends ModuleConfig {
    ... ...   // 省略其他已有字段
    @Setter @Getter private String reportStrategy = "kafka";
    @Setter @Getter private String kafkaTopic = "sw_segment_topic";
}
```

```yaml
receiver-trace:
  default:
    # 省略已有的配置信息
    reportStrategy: ${SW_REPORT_STRATEGY:kafka}
    kafkaTopic: ${SW_KAFKA_TOPIC:sw_segment_topic}
```

> [!note] 消费侧复用既有解析链路
> `consumer.poll()` 拿到的 `UpstreamSegment` **直接交给 `segmentProducer.send(record.value(), SegmentSource.Agent)`**——也就是第 25 讲的 `SegmentParseV2`。**说明 gRPC 与 Kafka 两种上报方式在 OAP 侧最终汇入同一条解析流水线，只是入口不同。**

#### 33.6 验证与一个"自监控"的坑（p343）

验证步骤：
1. 把改造后的 Agent 切换成 **Kafka 上报模式**；
2. 打开 trace-receiver-plugin 插件**接收 Kafka 上报 Trace** 的功能；
3. 同时开启一个命令行 Kafka Consumer 观察。

> [!warning] 必须临时删除 apm-kafka-v1-plugin（关键坑）
> **要从 `apm-sdk-plugin` 模块中暂时删除 `apm-kafka-v1-plugin-6.2.0` 模块**——**该插件会拦截 Kafka Client 来生成 Trace**，前文没有对该模块进行修改，**会导致死循环生成 TraceSegment 的问题**。
> 原文把这个定位为"**如何让 SkyWalking 自己监控自己**"的问题，留给读者思考如何解决。

完成上述操作后，请求 `http://localhost:8000/hello/xxx`，**此时 demo-provider 和 demo-provider 都会分别生成两条 TraceSegment 并通过 Kafka 方式上报**（原文如此，应为 demo-webapp 与 demo-provider），在 Kafka 命令行 Consumer 中可以看到相应输出。

> [!warning] 原文表述异常
> 原文写作"**demo-provider 和 demo-provider**"，两个名字相同，疑为 demo-webapp 与 demo-provider 之误。**按原文标注。**

> [!info] 建议复习原书图表：第 344 页 - Rocketbot UI 中查到的完整 Trace
> **核心结论：改造成果的验收标准就是——在 UI 上仍能查到与 gRPC 模式完全一样的完整 Trace 链，说明 Kafka 通道替换对上层查询透明。**

> [!question] 自测（第 33 讲）
> 1. 原来 gRPC 客户端流式上报有什么优势？面临哪三类挑战？
> 2. 改 Kafka 的三点好处？
> 3. Kafka 消息的 key 有什么作用？有效负载在哪？Producer 为什么批量+压缩？
> 4. Partition 的顺序性边界？offset 的作用？
> 5. Log / Segment / 稀疏索引的关系？为什么只向最新 Segment 追加？
> 6. 两种保留策略？日志压缩做什么、与保留策略的区别？
> 7. Leader/Follower Replica 的分工？ISR 的两个准入条件？被踢出后怎么回来？
> 8. HW 与 LEO 的定义？一条消息从写入到消费者可见的五步？
> 9. 同步复制与异步复制各自的缺陷？Kafka 如何用 ISR 折中？
> 10. Controller 的职责？为什么 offset 由 Consumer 自己维护？
> 11. Consumer Group 如何实现"广播"与"独占"？Rebalance 的两种触发场景？消费者数量超过 Partition 会怎样？
> 12. 搭建 Kafka 需要哪三个环境？启动/创建 Topic/收发消息的命令？
> 13. Agent 侧改造的三个类？`AbstractSegmentReportStrategy.report()` 与 `doReport()` 的分工？
> 14. `KafkaSegmentReporter` 的两个 props？`KafkaProducer` 线程安全吗？
> 15. `doReport()` 里为什么没有 key？会带来什么后果？
> 16. `TraceSegmentServiceClient` 改了哪两个方法？
> 17. OAP 侧新增的类叫什么？Consumer 的六个参数？
> 18. `consume()` 的主循环做了什么？消费到的数据交给谁？
> 19. 为什么要临时删除 `apm-kafka-v1-plugin`？
> 20. `TraceServiceModuleConfig` 新增了哪两个配置项、默认值是什么？

---

### 第 34 讲 实现线程级别监控，轻松搞定 Thread Dump（p345）

> [!abstract] 本讲主线
> SkyWalking 已有 Metrics / Trace / Log 三个维度，但**无法回答"为什么这个 Span 慢"**。本讲为 SkyWalking 手工新增 **Thread Dump 功能**：入口 Http Header 带 `ENABLE_DUMP_FLAG:true` → 记录到 `RuntimeContext` → 后台线程按 `ThreadMXBean` 定时 dump → 随 TraceSegment 上报 → OAP **存储侧零改动**（塞进 `data_binary`）→ **查询侧改造**（`trace.graphqls` 新增 `ThreadDump` 类型）。

#### 34.1 背景：Trace 能定位"哪里慢"，不能定位"为什么慢"（p345）

**SkyWalking 已有能力：**

| 维度 | 能回答的问题 | 例 |
| --- | --- | --- |
| Metrics | 一个服务的整体吞吐量 | `ServiceRespTimeMetrics`、`ServiceP99Metrics`、`ServiceCpmMetrics` |
| Trace | 某个请求经过的核心组件和服务，以及在各组件/服务上的耗时 | Span 耗时 |
| Log | 相应的异常信息 | Trace 上携带的 Log |
| Relation | 服务间调用关系、拓扑图每条边的响应时间/SLA | 拓扑图 |

**但并没有覆盖到所有运维场景。** 假设发现请求在某个服务中耗时特别长、远超预期——例如开篇示例中的 **demo-webapp**，在 `HelloWorldController` 开始调用 Dubbo 服务的前后，会有耗时超过 1s 以上的情况：

> [!info] 建议复习原书图表：第 345 页 - demo-webapp 耗时段截图
> **核心结论：Trace 只能提示 `HelloWorldController.hello()` 方法中有一些耗时的逻辑，但耗时的具体原因无法准确说明。**

**高耗时的可能原因（可能但不限于）：**

1. **多个线程并发竞争同一把锁**；
2. **读写文件，线程等待 I/O 操作**；
3. **代码逻辑本身的性能有问题，时间复杂度太高**。

**传统手段**：使用 **`jstack`** 工具将线程的栈信息 dump 下来，分析线程在哪一个调用中耗时较长。**现实中一次 dump 的信息往往不足以确认问题**，为反映线程状态的动态变化，**需要连续多次做 Thread Dump，每次间隔根据具体场景决定，建议至少产生三次以上的 Thread Dump 信息——如果每次 Thread Dump 都指向同一个问题，一般就能够确定具体的问题。**

##### 34.1.1 微服务场景下手动 Thread Dump 的三个困难（p346）

| 困难 | 描述 |
| --- | --- |
| **多服务** | 如果多个服务都有耗时高的情况，就需要去**多个服务的机器上进行 Thread Dump**，比较麻烦，而且**很难确定不同服务的 Thread Dump 信息是否存在关联** |
| **定位不到实例** | 请求一般经过多个服务端处理，每个服务又是单独的一个集群。**如果是某些特殊参数的请求触发了高耗时，很难手动捕捉到该请求走到了服务的那个实例上**，去这台机器上 Thread Dump 就比较困难 |
| **时机错过** | 如果要求某些服务的响应时延非常低，虽然延迟高了但相对人的时间非常短，**而手动 Thread Dump 的速度和次数都是有限的，可能错过问题所在的逻辑，导致问题定位错误** |

#### 34.2 Thread Dump 需求设计（p346）

**典型请求路径**：外网入口请求 → **接入层（例如机房的 Nginx 集群）** → 负载均衡 → **后端 API 服务集群（例如 Tomcat 集群）** → 按业务需求调用**后端 RPC 服务（例如 Dubbo、gRPC 等）** → RPC 服务中调用 **Service 层、DAO 层**完成存储读写或再次调用其他 RPC 服务。

> [!info] 建议复习原书图表：第 346 页 - 单个请求的路径图
> **核心结论：Thread Dump 的难点在于"标记要能跟着请求跨进程、跨线程传播"——否则只能在入口服务 dump，下游服务无从知晓。**

**自动 Thread Dump 的设计要点：**

1. 在**入口处为 Http 请求追加一个 Http Header**（**Key 为 `ENABLE_DUMP_FLAG`，Value 为 "true"**），作为是否进行 Thread Dump 的标识；
2. 请求带有该标识时，**线程在处理该请求时每隔一段时间（例如 300ms）会被 dump 一次**；
3. 这些 dump 下来的信息**会记录到请求的 Trace 中，一并发送给 OAP 进行持久化存储**；
4. 后续通过 query-graphql-plugin 查询某条 Trace 时，可以把这些 dump 信息一起查出来；在 Rocketbot UI 展示时，**可以根据 Thread Dump 的时间将其显示在相应的 Span 处**；
5. 当然，**也可以在 OAP 接收到 Trace 数据时对其中的 Thread Dump 信息进行分析并完成与 Span 的关联**。

##### 34.2.1 用 ThreadMXBean 做 Thread Dump（p346）

**在 Java 代码中使用 `ThreadMXBean` 即可完成全部线程的 Thread Dump**：

```java
ThreadMXBean bean = ManagementFactory.getThreadMXBean();
ThreadInfo[] threadInfos = bean.dumpAllThreads(true, true);
for (ThreadInfo threadInfo : threadInfos) {
    System.out.println(threadInfo);
}
```

部分输出（可以看到**每个线程的状态信息以及具体的调用栈**）：

```
"Reference Handler" Id=2 WAITING on java.lang.ref.Reference$Lock@1517365b
at java.lang.Object.wait(Native Method)                                    // p347
-  waiting on java.lang.ref.Reference$Lock@1517365b
at java.lang.Object.wait(Object.java:502)
at java.lang.ref.Reference.tryHandlePending(Reference.java:191)
at java.lang.ref.Reference$ReferenceHandler.run(Reference.java:153)
"main" Id=1 RUNNABLE at sun.management.ThreadImpl.dumpThreads0(Native Method) at
sun.management.ThreadImpl.dumpAllThreads(ThreadImpl.java:454) at com.xxx.sw.Main.main(Main.java:14)
```

#### 34.3 Thread Dump 功能实现（p347）

从 demo-webapp 处理 `/hello/xxx` 请求的 Trace 中可以看到：**请求首先到达 Spring Boot 内嵌的 Tomcat 容器，然后走到 Spring Container 中调用 `HelloWorldController.hello()` 方法，最后调用 demo-provider 这个 Dubbo 服务**。

> [!info] 建议复习原书图表：第 347 页 - 请求全过程、涉及插件及插件所做的事情
> **核心结论：改造点落在三个插件/模块上——tomcat 插件（入口取标记）、apm-agent-core（`ThreadDumpManager` + proto 扩展）、apm-dubbo-plugin（跨进程传播标记）。**

##### 34.3.1 入口：Tomcat 插件提取 Header（p347）

请求的**第一站是 Tomcat**，可以在 **tomcat-7.x-8.x-plugin 插件创建 `TracingContext` 之前**将请求 Header 中携带的 `ENABLE_DUMP_FLAG` 标记提取出来，**记录到 Trace 的 `RuntimeContext` 上下文中**，这样就能让标记随 Trace 在当前线程继续传播：

```java
// ENABLE_DUMP_FLAG 标记在 Http Header 和 RuntimeContext 中使用相应的 Key
// 可以将 "ENABLE_DUMP_FLAG" 字符串抽到 Constants 作为常量，后续可以重复使用
ContextManager.getRuntimeContext().put("ENABLE_DUMP_FLAG",
   request.getHeader("ENABLE_DUMP_FLAG")
);
// 对 ContextCarrier 的处理后面会介绍
```

##### 34.3.2 新增 TracingContextPostConstructListener（p347）

回顾：介绍 Agent 时提到，**在 `TracingContext` 关闭的时候会回调全部 `TracingContextListener` 监听器**，其中就包括 `TraceSegmentServiceClient`，它会把该 Trace 发送到后端 OAP 服务——**典型的观察者模式应用**。

**参考这种实现，定义一个 `TracingContextPostConstructListener` 接口来处理 `TracingContext` 创建的事件**：

```java
public interface TracingContextPostConstructListener {              // p348
    void postConstruct(TracingContext tracingContext);
}
```

在 `TracingContext` 中新增 `postConstruct()` 方法回调全部实现，并**在 `TracingContext` 构造方法最后调用**：

```java
private void postConstruct() {
    TracingContext.ListenerManager.notifyPostConstruct(this);
}
```

在 `TracingContext.ListenerManager` 中**新增 `POST_CONSTRUCT_LISTENERS` 字段**（`List<TracingContextPostConstructListener>` 类型）记录当前全部实现对象，**并提供相应 `add()`、`addFirst()`、`remove()` 等方法**；`notifyPostConstruct()` 会回调全部对象，通知它们该 `TracingContext` 对象构造完毕。**这与 `ListenerManager` 处理 `TracingContextListener` 的方式一模一样。**

##### 34.3.3 ThreadDumpManager：同时实现三个接口（p348）

**`ThreadDumpManager` 同时实现了 `BootService`、`TracingContextListener`、`TracingContextPostConstructListener` 三个接口。**

**① 作为 `BootService`：`onComplete()` 启动后台定时任务**，该定时任务主要做两件事：

- **定时通过 `ThreadMXBean` 获取线程的 dump 信息**；
- **查找到处理 `ENABLE_DUMP_FLAG` 标记请求的线程，并将该线程的 dump 信息与 Trace 关联起来**。

```java
// 其中 Key 是处理标记请求的线程 ID，Value 是线程的 dump 信息；
// 该线程在处理标记请求的过程中可能会被 dump 多次，所以 Value 是 List<ThreadDump> 集合
private Map<Long, List<ThreadDump>> dumpStore = Maps.newConcurrentMap();
private ScheduledExecutorService scheduledExecutorService;

@Override public void onComplete() throws Throwable {   // 创建并启动后台线程
    scheduledExecutorService = Executors.newSingleThreadScheduledExecutor();   // p349
    scheduledExecutorService.scheduleAtFixedRate(
            new RunnableWithExceptionProtection(this::doThreadDump,
                    t -> logger.error("thread dump error.", t)),
            dumpPeriod, dumpPeriod, TimeUnit.MILLISECONDS);
    // 将 ThreadDumpManager 作为 TracingContextListener 接口实现进行注册
    TracingContext.ListenerManager.addFirst((TracingContextListener) this);
    // 将 ThreadDumpManager 作为 TracingContextPostConstructListener 接口实现进行注册
    TracingContext.ListenerManager.addFirst((TracingContextPostConstructListener) this);
}
```

**`doThreadDump()` 是后台线程的核心**，会请求 `ThreadMXBean` 获取线程的 dump 信息并记录到 `dumpStore` 集合：

```java
public void doThreadDump() {
    long dumpTimestamp = System.currentTimeMillis();
    ThreadMXBean bean = ManagementFactory.getThreadMXBean();
    // 获取全部线程的 dump 信息
    ThreadInfo[] threadInfos = bean.dumpAllThreads(true, true);
    for (ThreadInfo threadInfo : threadInfos) {
        long threadId = threadInfo.getThreadId();
        // 根据监控的线程 ID，将相应的 dump 信息记录到 dumpStore 集合中
        List<ThreadDump> threadDumps = this.dumpStore.get(threadId);
        if (threadDumps != null) {
            // 创建 ThreadDump 来记录线程 dump 信息
            ThreadDump threadDump = ThreadDump.newBuilder()
                    .setDumpTime(dumpTimestamp)
                    .setThreadInfo(threadInfo.toString()).build();
            threadDumps.add(threadDump);
        }
    }
}
```

> [!tip] `dumpStore` 的精妙之处
> 后台线程**每次 dump 全部线程**（`dumpAllThreads`），但**只保留 `dumpStore` 中已登记线程 ID 的信息**（`threadDumps != null` 才记录）。**用"登记"代替"过滤"，避免对每个请求线程做判断，开销极小。**

##### 34.3.4 扩展 proto：ThreadDump（p349）

新增类型 **`ThreadDump`**，定义添加到 **`trace.proto`** 文件，并在 **`SegmentObject`** 中添加一个 **`threadDumps`** 字段：

```protobuf
message SegmentObject {
    UniqueId traceSegmentId = 1;
    repeated SpanObjectV2 spans = 2;
    ... ...                              // 省略 3~5 的字段
    repeated ThreadDump threadDumps = 6;
}
message ThreadDump { int64 dumpTime = 1; string threadInfo = 2; }
```

**`ThreadDump` 主要用于记录一条 Thread Dump 数据以及 dump 操作的时间戳**，后续会在 `ThreadDumpManager` 中将其添加到关联的 `SegmentObject` 对象中。

##### 34.3.5 作为 TracingContextPostConstructListener：登记线程（p349）

`postConstruct()` 中从 `TracingContext` 关联的 `RuntimeContext` 中获取 `ENABLE_DUMP_FLAG` 标记，**如果标记为 true，则将当前线程 ID 添加到 `dumpStore` 集合中存储**：

```java
@Override
public void postConstruct(TracingContext tracingContext) {                 // p350
    RuntimeContext runtimeContext = ContextManager.getRuntimeContext();
    Object enableDumpFlag = runtimeContext.get(Constants.ENABLE_DUMP_FLAG);
    if (Constants.ENABLE_DUMP_VAULES.equals(enableDumpFlag.toString().toLowerCase())) {
       // 将当前线程的 ID 添加到 dumpStore 集合中
       dumpStore.put(Thread.currentThread().getId(), Lists.newLinkedList());
       // 在 TracingContext 中也添加了相应的标记
       tracingContext.setEnableDumpFlag(Constants.ENABLE_DUMP_VAULES);
    }
}
```

> [!warning] 原文笔误
> 常量名写作 **`ENABLE_DUMP_VAULES`**（VALUES 拼成 VAULES），注释中"在 TracingContext 中也添加了显影的"疑为"相应的"之误。**按原文保留。**

##### 34.3.6 作为 TracingContextListener：关联并上报（p350）

`afterFinished()` 会在 `TracingContext` 关闭之后**立即关联相应的 Thread Dump 信息**：

```java
public void afterFinished(TraceSegment traceSegment) {
    long threadId = Thread.currentThread().getId();
    List<ThreadDump> threadDumps = dumpStore.get(threadId);
    traceSegment.setThreadDumps(threadDumps);
    removeThread(threadId);
}
```

> [!warning] 注册顺序是硬要求
> **`ThreadDumpManager` 作为 `TracingContextListener` 需要先于 `TraceSegmentServiceClient` 这个监听执行**，否则是在 Trace 数据发送出去之后再进行关联，**后端 OAP 感知不到 ThreadDump 信息**。
> 这正解释了 `onComplete()` 里为什么用 **`addFirst()`** 而不是 `add()`——把自己插到监听器链的最前面。

#### 34.4 跨进程 / 跨线程传播（p350）

上一小节处理了入口 Http 服务携带的 `ENABLE_DUMP_FLAG` 标记。**在微服务架构中，如果入口的 Http 请求带了该标记，后续跨进程的 RPC 调用也需要传递该标记。** 这里将改造 **`ContextCarrier`** 以及 **`TracingContext`** 的相关方法。

##### 34.4.1 ContextCarrier 增加第 10 段（p350）

**SkyWalking 原始的 `ContextCarrier` 持久化后的字符串包括下面 9 个部分，且相互之间通过字符串 `-` 连接起来：**

| # | 内容 |
| --- | --- |
| 1 | 固定字符串 "1" |
| 2 | **TraceId** |
| 3 | **TraceSegmentId** |
| 4 | **SpanId** |
| 5 | **ParentServiceInstanceId** |
| 6 | **EntryServiceInstanceId** |
| 7 | **PeerHost** |
| 8 | **EntryEndpointName** |
| 9 | **ParentEndpointName** |

> [!note] 呼应第 13 讲
> 这正是第 13 讲讲的"**`ContextCarrier` 9 段式**"。本讲**新增第 10 段**用于记录当前线程的 `ENABLE_DUMP_FLAG` 标记——**这是向后兼容的扩展（多一段而已）**。

`serialize()` 中针对 **V2** 版本的修改：

```java
String serialize(HeaderVersion version) {                                  // p351
    return StringUtil.join('-', "1",
        Base64.encode(this.getPrimaryDistributedTraceId().encode()),
        Base64.encode(this.getTraceSegmentId().encode()),
        this.getSpanId() + "",
        this.getParentServiceInstanceId() + "",
        this.getEntryServiceInstanceId() + "",
        Base64.encode(this.getPeerHost()),
        Base64.encode(this.getEntryEndpointName()),
        Base64.encode(this.getParentEndpointName()),
        this.enableDumpFlag);     // 新增 enableDumpFlag 部分
}
```

`deserialize()` **兼容了原始 9 段字符串以及改造后的 10 段字符串**：

```java
ContextCarrier deserialize(String text, HeaderVersion version) {
    String[] parts = text.split("\\-", 10);          // 注意 limit=10
    if (parts.length == 9 || parts.length == 10) {
        // parts[0] is sample flag, always trace if header exists.
        this.primaryDistributedTraceId = new PropagatedTraceId(Base64.decode2UTFString(parts[1]));
        this.traceSegmentId = new ID(Base64.decode2UTFString(parts[2]));
        this.spanId = Integer.parseInt(parts[3]);
        this.parentServiceInstanceId = Integer.parseInt(parts[4]);
        this.entryServiceInstanceId = Integer.parseInt(parts[5]);
        this.peerHost = Base64.decode2UTFString(parts[6]);
        this.entryEndpointName = Base64.decode2UTFString(parts[7]);
        this.parentEndpointName = Base64.decode2UTFString(parts[8]);
        if (parts.length == 10) {
            this.enableDumpFlag = parts[9];          // 仅 10 段时才有
        }
    }
    return this;
}
```

> [!warning] `split("\\-", 10)` 的坑（易错）
> 用 `limit=10` 而不是默认 limit。**若用默认（limit=0），末尾的空字符串会被丢弃**，那么 `enableDumpFlag` 为空时就变成 9 段，与老版本无法区分——**这里把 limit 设为 10 就是为了让"第 10 段存在但为空"这种情况也能被正确识别。**

##### 34.4.2 TracingContext.inject() 填充标记（p352）

```java
public void inject(ContextCarrier carrier) {
    ... ...   // 省略前面的原始代码
    Object enableDumpFlag = ContextManager.getRuntimeContext()
          .get(Constants.ENABLE_DUMP_FLAG);
    carrier.setEnableDumpFlag(enableDumpFlag == null ? "" : enableDumpFlag.toString());
}
```

**两种把标记写回 RuntimeContext 的实现方式：**

| 方式 | 做法 | 评价 |
| --- | --- | --- |
| 方式一 | 在 **`TracingContext.extract()`** 中检测 `ContextCarrier` 携带的标记值，之后通过 `ThreadDumpManager` 记录线程 ID 并由后台线程 dump | **会与前文添加的 `TracingContextPostConstructListener` 接口的目的冲突**（extract 时 TracingContext 尚未创建，无法触发 postConstruct） |
| **方式二（推荐）** | **在各个 agent-plugin 的入口（创建 `TracingContext` 之前）处理 `ContextCarrier` 携带的标记，并设置到 `RuntimeContext` 中** | 与 `postConstruct()` 的时序天然契合 |

以 **apm-dubbo-plugin 插件中的 `DubboInterceptor`** 为例（方式二）：

```java
public void beforeMethod(...) {
    if (isConsumer) {
        ... ...   // 省略 Consumer 创建 ExitSpan 以及 ContextCarrier 的逻辑
    } else {
        ... ...   // 从 RpcContext 中获取 ContextCarrier 字符串并反序列化(略)
        // 将 ENABLE_DUMP_FLAG 标记记录到 RuntimeContext 中
        ContextManager.getRuntimeContext().put(Constants
            .ENABLE_DUMP_FLAG, contextCarrier.getEnableDumpFlag());
        // 创建 TracingContext，其中会触发
        // TracingContextPostConstructListener，从而记录需要 dump 的线程
        span = ContextManager.createEntrySpan(generateOperationName(
            requestURL, invocation), contextCarrier);
    }
    // 省略后续设置 Tag、Component 以及 SpanLayer 的相关代码
}
```

##### 34.4.3 跨线程传播（留给读者）（p352）

跨线程调用时，`TracingContext` 信息会通过其 **`capture()`** 方法生成的 **`ContextSnapshot`** 对象传递，在接收调用的线程中会通过 **`TracingContext.continued()`** 方法从 `ContextSnapshot` 中还原数据。**这里需要在 `ContextSnapshot` 中添加相应字段并改造 `capture()` 方法以及 `continued()` 方法，具体逻辑与跨进程调用类似**（原文不再重复，留作动手实践）。

#### 34.5 OAP 侧改造（p352）

**存储侧：不需要改动**（p353）。通过前文对 trace-receiver-plugin 的介绍我们知道，`SegmentParseV2` 会解析收到的 `UpstreamSegment` 得到相应的 `TraceSegment`，然后交给 `RecordStreamProcessor` 处理；**如果存储选择 ElasticSearch，则 TraceSegment 的全部数据最终会按照序列化的格式存储到 `segment-yyyyMMdd` 索引的 `data_binary` 字段中，当然也包括前面新增的 Thread Dump 信息**。**因此整个 trace-receiver-plugin 插件以及 OAP 中存储相关的逻辑无须进行改动。**

> [!tip] 这是个重要的设计启示
> **把扩展信息塞进已有的 `data_binary`（序列化整体）而不是新增字段/索引，就能做到存储与接收侧零改动**——代价是查询时必须反序列化整个 Segment（这正是第 29 讲 `TraceQueryService` 干的事）。

**查询侧：需要改动 query-graphql-plugin。**

**① `trace.graphqls` 新增 `ThreadDump` 类型**：

```graphql
type ThreadDump{
    dumpTimestamp: Long!
    threadInfo: String!
}
type Trace {
    spans: [Span!]!
    threadDumps: [ThreadDump!]!   // 在 Trace 中添加 threadDumps 集合
}
```

**② server-core 模块 `org.apache.skywalking.oap.server.core.query.entity` 包新增 Java 对象**：

```java
@Getter
@Setter
public class ThreadDump {
    private long dumpTimestamp;
    private String threadInfo;
}
```

**③ `Trace` 类添加 `threadDumps` 字段**：

```java
@Getter
public class Trace {
    private final List<Span> spans;
    private final List<ThreadDump> threadDumps;
}
```

**④ 填充集合：`TraceQuery.queryTrace()` 是查询 Trace 详细信息的入口**。完成所有 `SegmentRecord` 的查询之后，把每个 Segment 携带的 ThreadDump 取出来填充集合：

```java
public Trace queryTrace(final String traceId) throws IOException {
    Trace trace = new Trace();
    // 根据 traceId 查询所有关联的 SegmentObject
    List<SegmentRecord> segmentRecords = getTraceQueryDAO().queryByTraceId(traceId);
    for (SegmentRecord segment : segmentRecords) {                          // p354
        // 反序列化 SegmentObject
        SegmentObject segmentObject = SegmentObject.parseFrom(segment.getDataBinary());
        // 解析 SegmentObject 中的 Span，填充到 Trace 中
        trace.getSpans().addAll(buildSpanV2List(traceId,
              segment.getSegmentId(), segment.getServiceId(),
                 segmentObject.getSpansList()));
        // 填充 ThreadDump 集合
        trace.getThreadDumps().addAll(
          buildThreadDumpList(segmentObject.getThreadDumpsList()));
    }
    ... ...   // 省略整理 Trace 中 Span 的顺序等操作
    return trace;
}
```

#### 34.6 编译、验证与结果（p354）

在 SkyWalking 源码目录下执行 maven 命令重新编译打包：

```bash
mvn clean
mvn package -Dcheckstyle.skip -DskipTests
```

执行完成后，**首先启动 ElasticSearch 和 ZooKeeper 两个服务，然后依次启动 OAP、demo-provider、demo-webapp 以及 apm-webapp**。请求 `http://localhost:8000/hello/xxx` 可以正常响应，且能在 Rocketbot UI 中看到相应 Trace 信息，**表明修改未破坏对原始 Trace 的兼容**。

还可以**使用 PostMan 在 Http 请求中携带 `ENABLE_DUMP_FLAG:true` 的 Header**，然后通过 **GraphQL Playground** 查询，得到类似如下结果：

```json
{
  "data": {
    "trace": {
      "spans": [
        ... ...   // 省略该 Trace 中的 Span 信息
      ],
      "threadDumps": [            // 该 Trace 携带的 ThreadDump 信息
        {
          "dumpTimestamp": 1580029989057,
          "threadInfo": "\"DubboServerHandler-172.17.32.91:20880-thread-36\" Id=106 TIMED_WAITING\n\tat java.lang.Thread.sleep(Native Method)\n\tat com.xxx.service.DefaultHelloService.say$original$MUzxmS45(DefaultHelloService.java:15)\n\t ... ..."
        }
      ]
    }
  }
}
```

> [!note] 从 threadInfo 能读出什么？
> 示例里 `DubboServerHandler-...-thread-36` 处于 **`TIMED_WAITING`**，栈顶是 **`java.lang.Thread.sleep(Native Method)`**，下一帧是 `DefaultHelloService.say$original$...`——**直接定位到"业务代码在 sleep"**，这正是 Trace 无法给出、而 Thread Dump 能给出的答案。
> 注意 `$original$` 后缀是 **Byte Buddy 增强后原方法被重命名**的痕迹（呼应第 4/10 讲）。

#### 34.7 总结：全链路回顾（p355）

> [!info] 建议复习原书图表：第 355 页 - Thread Dump 功能关键点总结图
> **核心结论：标记（ENABLE_DUMP_FLAG）沿"Http Header → RuntimeContext → ContextCarrier → 下游 RuntimeContext"传播；dump 数据沿"后台线程 dumpStore → TraceSegment → gRPC → SegmentParseV2 → data_binary → queryTrace()"回流。两条路径在 `ThreadDumpManager` 交汇。**

**完整流程：**

1. Http 请求进入 **demo-webapp** 后，**tomcat-7.x-8.x-plugin 插件从其 Header 中查找 `ENABLE_DUMP_FLAG` 标记并记录到 `RuntimeContext`**；
2. 之后通过 `ContextManager` 创建此次请求对应的 **`TracingContext`** 对象以及 **EntrySpan**，**在完成 `TracingContext` 初始化之后会触发 `TracingContextPostConstructListener`（即 `ThreadDumpManager`），记录需要进行 dump 的线程 ID**；
3. 后续请求执行过程中会调用 `create*Span()` 方法创建 Span（图中 (3)）；同时 **`ThreadDumpManager` 中的后台线程也会定时 dump 线程信息**（图中 (4)）；
4. demo-webapp 通过 **Dubbo** 调用 demo-provider 时，会把生成的 **`ContextCarrier` 对象（包含 `ENABLE_DUMP_FLAG` 标记）序列化成字符串添加到 `RpcContext`** 中，随 Dubbo 请求发送到下游的 demo-provider；**demo-provider 的 dubbo-plugin 插件中会处理 `ContextCarrier`，当然也会处理 `ENABLE_DUMP_FLAG` 标记**；
5. 回到图中 (5) 处：demo-webapp 处理完请求后**关闭 `TracingContext`，同时触发所有 `TracingContextListener` 监听器**——其中 **`ThreadDumpManager` 根据记录的线程 ID 关联 ThreadDump 与 TraceSegment**，**`TraceSegmentServiceClient` 则负责通过 gRPC 将序列化后的 TraceSegment 数据发送到后端 OAP 集群**；
6. OAP 中的 **trace-receiver-plugin** 负责接收 Agent 发送的 TraceSegment 数据，**解析之后由 `RecordStreamProcessor` 存储到 ElasticSearch**；
7. OAP 中的 **query-graphql-plugin** 负责处理查询 Trace 的请求，**从 `SegmentObject` 中获取全部 ThreadDump 填充到 `Trace` 中返回给用户**。

> [!note] 专栏正文到此结束
> 原文提示："**好了，本专栏的全部内容就讲完了，最后的彩蛋我将带你回顾 SkyWalking 架构并展望未来。**"（后续为加餐内容。）

> [!question] 自测（第 34 讲）
> 1. SkyWalking 原有四个维度各能回答什么问题？为什么还需要 Thread Dump？
> 2. 高耗时的三类可能原因？jstack 为什么要连续 dump 三次以上？
> 3. 微服务场景下手动 Thread Dump 的三个困难？
> 4. 自动 Thread Dump 的 Header Key/Value 是什么？多久 dump 一次？
> 5. 用 `ThreadMXBean` 做 Thread Dump 的三行代码？
> 6. `TracingContextPostConstructListener` 接口的方法？在哪个时机被回调？
> 7. `ListenerManager` 新增了哪个字段、哪些方法？
> 8. `ThreadDumpManager` 实现了哪三个接口？`onComplete()` 做了什么？为什么用 `addFirst()`？
> 9. `dumpStore` 的 Key/Value 各是什么？`doThreadDump()` 为什么只记录部分线程？
> 10. `ThreadDump` 的 proto 定义？`SegmentObject` 新增字段的编号是多少？
> 11. `postConstruct()` 做什么？`afterFinished()` 做什么？为什么顺序必须早于 `TraceSegmentServiceClient`？
> 12. `ContextCarrier` 原来有哪 9 段？新增第 10 段是什么？
> 13. `deserialize()` 中 `split("\\-", 10)` 的 limit 为什么是 10？
> 14. `inject()` 怎么处理空标记？
> 15. 为什么推荐在插件入口（而非 `extract()`）处理标记？
> 16. 跨线程传播要改哪两个方法、哪个类？
> 17. 为什么 OAP 存储侧无需改动？Thread Dump 存在 ES 的哪个字段？
> 18. `trace.graphqls` 新增了什么？`Trace` 类新增了什么字段？
> 19. `queryTrace()` 中 ThreadDump 是怎么取出来的？
> 20. 编译打包命令是什么？验证步骤的启动顺序是什么？

---

### 加餐 1 DataCarrier 实现详解（p356）

> [!abstract] 本篇主线
> **DataCarrier 是一个轻量级的生产者-消费者模式的实现库**。SkyWalking Agent 收集到 Trace 数据之后，**会先写入 DataCarrier 中的缓存，然后由后台线程定时发送到后端 OAP**。
> **在多数涉及网络传输的场景中都会使用这种设计：先在本地缓存数据，然后聚合，最后定时批量发送。**
> DataCarrier 之前是一个单独的项目，**现在并入 SkyWalking 之中作为一个独立的子模块存在（apm-datacarrier）**。
> 本篇自底向上：**Buffer（定长数组 + 环形指针 + 三种写入策略）→ Channels（多 Buffer + 分区器）→ IConsumer / 两种消费模型 → IDriver → DataCarrier 门面**。

#### 加餐1.1 Buffer 核心原理（p356）

DataCarrier 底层**使用多个定长数组作为存储缓冲区**，即 apm-datacarrier 模块中的 **`Buffer`** 类，其底层的 **`buffer` 字段（`Object[]` 类型）是真正存储数据的地方**。

**每个 Buffer 内部维护了一个环形指针（`AtomicRangeInteger` 类型）**：可以指定其中的 `value` 字段（`AtomicInteger` 类型）**从 start 值开始递增，当 value 递增到 end 值（int 类型）时，value 字段会被重置为 start 值**，实现环形指针的效果——**这样 Buffer 就可以实现循环覆盖写入的模式**。

> [!note] 基于乐观锁
> **`AtomicRangeInteger` 环形指针底层是基于乐观锁实现的**，这样就能够解决并发问题。

```java
public final int getAndIncrement() {   // 典型的基于乐观锁的环形指针实现
    int next;
    do {
        next = this.value.incrementAndGet();
        if (next > endValue &&
              this.value.compareAndSet(next, startValue)) {   // CAS 操作        // p357
            return endValue;
        }
    } while (next > endValue);
    return next - 1;
}
```

##### 加餐1.1.1 三种写入策略（p357）

> [!warning] 只在写满时才生效
> **这些策略只在 Buffer 写满的情况下才生效。**

| 策略 | 行为 |
| --- | --- |
| **`BLOCKING`（默认）** | **写入线程阻塞等待，直到 Buffer 有空闲空间为止**。如果选择了 BLOCKING 策略，**可以向 Buffer 中注册 Callback 回调，当发生阻塞时 Callback 会收到相应的事件** |
| **`OVERRIDE`** | **覆盖旧数据，会导致缓存在 Buffer 中的旧数据丢失** |
| **`IF_POSSIBLE`** | **如果无法写入则直接返回 false，由上层应用判断如何处理** |

##### 加餐1.1.2 save() 与 obtain()（p357）

```java
boolean save(T data) {
    // AtomicRangeInteger 已经处理了并发问题，这里 i 对应的位置只有当前线程操作
    int i = index.getAndIncrement();
    // 如果当前位置空闲，可以直接填充即可，否则需要按照策略进行处理
    if (buffer[i] != null) {
        switch (strategy) {
            case BLOCKING:                 // BLOCKING 策略
                boolean isFirstTimeBlocking = true;
                while (buffer[i] != null) {          // 自旋等待下标为 i 的位置被释放
                    if (isFirstTimeBlocking) {
                        // 阻塞当前线程，并通知所有 Callback
                        isFirstTimeBlocking = false;
                        for (QueueBlockingCallback<T> callback : callbacks) {
                            callback.notify(data);
                        }
                    }
                    Thread.sleep(1L);      // sleep
                }
                break;
            case IF_POSSIBLE:              // IF_POSSIBLE 策略直接返回 false
                return false;
            case OVERRIDE:                 // OVERRIDE 策略直接走下面的赋值逻辑，覆盖旧数据
            default:
        }
    }
    buffer[i] = data;                      // 向下标为 i 的位置填充数据
    return true;
}
```

```java
public LinkedList<T> obtain(int start, int end) {                 // p358
    LinkedList<T> result = new LinkedList<T>();
    // 将 start~end 之间的元素返回，消费者消费这个 result 集合就行了
    for (int i = start; i < end; i++) {
        if (buffer[i] != null) {
            result.add((T)buffer[i]);
            buffer[i] = null;
        }
    }
    return result;
}
```

> [!tip] BLOCKING 是"自旋 + sleep(1ms)"，不是 Object.wait()
> 注意实现细节：**首次进入阻塞时才通知 Callback（`isFirstTimeBlocking`），之后 `Thread.sleep(1L)` 自旋等待**。这是用最朴素的方式实现"让出 CPU 等待消费者腾位置"。

> [!question] 原文思考题（务必自己推一遍）
> **假设在 Buffer 写满的情况下，两个线程同时调用 `save()` 方法写入同一个位置时，会出现什么问题？我们应该如何解决呢？**
> （提示：`AtomicRangeInteger.getAndIncrement()` 保证的是"**取到不同的下标**"，但如果环形绕回后两个线程**先后**拿到同一个下标 i，且第一个线程还在 BLOCKING 自旋等待 `buffer[i]` 被释放，第二个线程到来时 `buffer[i] == null` 的判断与赋值之间没有加锁——**存在覆盖写入/丢失数据的竞态**。解决方向：对"下标 i 的占用状态"做 CAS 占位，或对整段 `save()` 加锁。）

#### 加餐1.2 Channels：多 Buffer + 分区器（p358）

**`Channels` 底层管理了多个 `Buffer` 对象**，提供了 **`IDataPartitioner`** 选择器用于确定一个数据元素写入到底层的哪个 Buffer 对象中。

> [!tip] 与 Kafka 类比
> **Kafka Producer 在发送数据时也会有相应的分区策略，`IDataPartitioner` 与之类似。**
> **当数据并行写入的时候，由 `IDataPartitioner` 选择器根据一定的均衡策略将数据分散到不同的 Buffer 中写入，这样可以有效减少并发导致的自旋锁等待时间，降低整个 Channels 的写入压力，提高写入效率。**

**两个实现：**

| 实现 | 策略 | 特点 |
| --- | --- | --- |
| **`ProducerThreadPartitioner`** | **根据写入的 Thread ID 进行分发** | **可以保证相同线程写入的数据都在一个 Buffer 中** |
| **`SimpleRollingPartitioner`** | **简单循环自增选择器，使用无锁整型（volatile 修饰）的自增并取模**，选择要写入的 Buffer | **高负载时会产生批量连续写入一个 Buffer 的情况，但在中低负载情况下可以很好地避免不同线程写入数据量不均衡的问题，从而提供较好性能** |

**初始化 Channels 的两个特殊参数：**

| 参数 | 含义 |
| --- | --- |
| **`channelSize`** | 指定 Channels 底层 **Buffer 的数量**。**合理的 Buffer 数量搭配合理的分区选择器，可以让整个 Channels 写入无竞争或很少出现竞争** |
| **`bufferSize`** | 指定**每个 Buffer 的大小**。**合理的 Buffer 大小可以在满足缓冲能力的同时占用合理的内存大小** |

> [!info] 建议复习原书图表：第 358~359 页 - bufferSize / channelSize 与 Channels 的关系图
> **核心结论：Channels = channelSize 个 Buffer，每个 Buffer 容量为 bufferSize；总缓冲能力 = channelSize × bufferSize，而并发竞争程度由 channelSize 决定。**

> [!note] 呼应第 14 讲
> 第 14 讲提到 `TraceSegmentServiceClient` 用的是 **DataCarrier 5×300、IF_POSSIBLE**——即 `channelSize=5`、`bufferSize=300`、**策略 IF_POSSIBLE（写不进就丢弃，绝不阻塞业务线程）**。这正是"监控不能拖垮业务"的典型取舍。

#### 加餐1.3 DataCarrier 消费者（p359）

**DataCarrier 没有为生产者定义特殊的接口**，上层应用直接调用其 `save()` 方法即可完成写入。**消费者的具体行为都定义在 `IConsumer` 接口之中：**

```java
public interface IConsumer<T> {
    void init();                            // 初始化消费者
    void consume(List<T> data);             // 批量消费消息
    void onError(List<T> data, Throwable t);// 处理消费过程中发生的异常
    void onExit();                          // 消费结束时通过该方法关闭消费者，释放资源
}
```

##### 加餐1.3.1 ConsumerThread：可分区域消费（p359）

**`ConsumerThread` 是专门与 `IConsumer` 对象配合使用的消费线程，它继承 `Thread`，并封装了一个 `IConsumer` 对象**。**每个 `ConsumerThread` 线程可以消费多个 `DataSource`**——**这里的 `DataSource` 是 Buffer 的一部分或是完整的 Buffer（`DataSource` 通过 `start`、`end` 字段标记当前 `ConsumerThread` 消费的 Buffer 区域）**。

> [!info] 建议复习原书图表：第 359~360 页 - ConsumerThread 结构图
> **核心结论：示例中 ConsumerThread 1 同时消费三个 Buffer——Buffer 1 和 Buffer 2 的 1~3 区域、Buffer 3 的 2~5 区域；ConsumerThread 2 只消费 Buffer 3 的 0~1 区域。一个 ConsumerThread 消费的 Buffer 都来自同一个 Channels。**

**`run()` 方法中，ConsumerThread 线程会定时循环遍历其负责的所有 Buffer 区域，一旦发现可消费的数据，就会调用 `consume()` 方法进行处理：**

```java
private boolean consume() {
    boolean hasData = false;
    LinkedList<T> consumeList = new LinkedList<T>();
    for (DataSource dataSource : dataSources) {
        // DataSource.obtain() 方法是对 Buffer.obtain() 方法的封装
        LinkedList<T> data = dataSource.obtain();
        if (data.size() == 0) { continue; }
        consumeList.addAll(data);        // 将待消费的数据转存到 consumeList 集合
        hasData = true;                  // 标记此次消费是否有数据
    }
    if (consumeList.size() > 0) {
        try {    // 执行 IConsumer.consume() 方法中封装的消费逻辑处理消息        // p361
            consumer.consume(consumeList);
        } catch (Throwable t) {          // 消费过程中出现异常的时候
            consumer.onError(consumeList, t);
        }
    }
    return hasData;
}
```

**使用 `ConsumerThread` 我们可以实现一个或多个消费线程处理同一个 Channels 的消费模式。**

##### 加餐1.3.2 MultipleChannelsConsumer：按 Group 整体消费（p361）

**`MultipleChannelsConsumer` 提供了另一种消费模式**，与 `ConsumerThread` 的区别在于：**MultipleChannelsConsumer 线程可以处理多组 Group，每个 Group 都是一个 `IConsumer` + 一个 `Channels` 的组合。**

> [!info] 建议复习原书图表：第 362 页 - MultipleChannelsConsumer 消费模型
> **核心结论：MultipleChannelsConsumer 可同时消费多个 Group；一旦 Channels 被添加到 MultipleChannelsConsumer 中，将会被一个 MultipleChannelsConsumer 完全消费，不会像 ConsumerThread 那样分区域部分消费。**

`run()` 方法中会**定时循环遍历其消费的全部 Group，一旦发现可消费的数据，就会循环调用 `consume()` 方法处理每个 Group**：

```java
private boolean consume(Group target) {                              // p363
    boolean hasData;
    LinkedList consumeList = new LinkedList();
    for (int i = 0; i < target.channels.getChannelSize(); i++) {
        Buffer buffer = target.channels.getBuffer(i);
        // 将该 Group 中 Channels 全部可消费的数据都导出到 consumeList 列表
        consumeList.addAll(buffer.obtain());
    }
    if (hasData = consumeList.size() > 0) {
        try {    // 通过该 Group 中相应的 IConsumer 消费数据
            target.consumer.consume(consumeList);
        } catch (Throwable t) {    // 消费过程的异常处理
            target.consumer.onError(consumeList, t);
        }
    }
    return hasData;
}
```

**线程安全：Copy-on-Write**

`MultipleChannelsConsumer` 底层通过 **一个 ArrayList 维护 Group 集合（`consumeTargets` 字段）**，**通过 Copy-on-Write 的方式保证线程安全**：调用 **`addNewTarget()`** 向 `consumeTargets` 添加 Group 时，**会创建一个新的 ArrayList 集合并拷贝原集合内容，然后向新集合中添加数据，待新集合添加完成之后，直接替换原有集合**。

> [!note] 为什么用 Copy-on-Write？
> **因为在添加的过程中，MultipleChannelsConsumer 线程可能正在循环处理 `consumeTargets` 集合**——直接修改会导致并发修改异常或漏消费。**这也是 `consumeTargets` 用 `volatile` 修饰的原因**（保证替换后对其他线程立即可见）。

#### 加餐1.4 IDriver 实现剖析（p363）

**`IDriver` 接口会将前文介绍的 `IConsumer` 消费者以及 `ConsumerThread` 线程或 `MultipleChannelsConsumer` 线程按照一定的消费模式集成到一起，提供更加简单易用的 API。**

| IDriver 实现 | 依赖的消费线程 |
| --- | --- |
| **`ConsumerDriver`** | **`ConsumerThread`** |
| **`BulkConsumerPool`** | **`MultipleChannelsConsumer`** |

```java
public interface IDriver {
    void begin(Channels channels);            // 启动消费线程
    boolean isRunning(Channels channels);     // 检测当前 IDriver 是否正在运行
    void close(Channels channels);            // 关闭消费线程
}
```

##### 加餐1.4.1 ConsumerDriver：三种分配关系（p364）

`ConsumerDriver` 实现中**维护了固定数量的 `ConsumerThread` 线程（`consumerThreads` 字段，`ConsumerThread[]` 类型），它们共同消费一个 `Channels` 中的数据（`channels` 字段，`Channels` 类型）**。

**核心逻辑在 `begin()` 方法中，它会根据 Channels 中的 Buffer 数量以及 ConsumerThread 线程数进行分配：**

| 情况 | 分配结果 |
| --- | --- |
| **Buffer 个数较多** | **一个 ConsumerThread 线程需要处理多个 Buffer** |
| **ConsumerThread 线程数较多** | **一个 Buffer 会被划分为多个区域，由不同的 ConsumerThread 线程进行消费**（每个 ConsumerThread 负责消费一个 Buffer 的一个区域） |
| **两者数量正好相同** | **一对一的消费关系** |

> [!warning] 绑定关系不可变
> **消费的 Channels、ConsumerThread 线程数以及两者的绑定关系一旦确定，在整个 `ConsumerDriver` 的生命周期中不会再变更。**

##### 加餐1.4.2 BulkConsumePool：选最闲的线程（p364）

**`BulkConsumePool`** 是 `IDriver` 接口的另一个实现，**在其 `allConsumers` 字段（List 类型）中维护了当前启动的 `MultipleChannelsConsumer` 线程**。

**核心实现在其 `add()` 方法**：通过该方****法向 `BulkConsumePool` 添加新 Channels 以及对应 `IConsumer` 时，**会通过 `getLowestPayload()` 方法选择负载最低的 `MultipleChannelsConsumer` 线程进行处理（即当前处理 Group 最少的线程）**。

> [!warning] 原文排版异常
> 原文"通过该方****法向"处有明显排版断字。**按原文标注，语义为"通过该方法向"。**

#### 加餐1.5 DataCarrier 门面类（p365）

**`DataCarrier` 是整个 DataCarrier 模块最顶层的门面类，其中整合 `Channels`、`IDriver` 并给 Producer 提供了一个统一的入口。**

- 构造方法中**接收 `channelSize`、`bufferSize` 两个参数初始化 `Channels`**；
- **默认使用 `SimpleRollingPartitioner` 分区选择器以及 `BLOCKING` 策略**（同时，DataCarrier 提供了修改这两项配置的方法）；
- **为生产者提供了 `produce()` 方法（底层调用 `Channels.save()` 方法），统一写入数据的入口**；
- **最核心的是提供了多个 `consume()` 方法的重载**：

| 重载类别 | 底层行为 |
| --- | --- |
| 四个 `consume()` 重载（指定线程数 + 轮询时间） | **根据参数指定的线程数以及轮训时间来新建 `ConsumerDriver` 实现消费能力** |
| 另一个 `consume()` 重载（传入 `BulkConsumePool`） | **依赖传入的 `BulkConsumePool` 实现数据消费能力（注意，这里不会新建 `BulkConsumePool`）** |

**`ConsumerPoolFactory`**：**这里传入的 `BulkConsumePool` 对象一般统一维护在 `ConsumerPoolFactory` 中**。**`ConsumerPoolFactory` 是通过枚举方式实现的单例类**，其底层维护了一个 **`Map<String, ConsumerPool>` 集合**，其中 **Key 就是 `BulkConsumePool` 的名称**——**后面会看到大量通过名称在 `ConsumerPoolFactory` 中查找 `BulkConsumePool` 对象的场景**。

> [!note] 枚举单例
> `ConsumerPoolFactory` 用**枚举方式实现单例**（Effective Java 推荐做法），内部按名称管理多个消费池——OAP 侧多个模块（register / jvm / trace）各自注册自己的 BulkConsumePool。

#### 加餐1.6 总结（p365）

> [!abstract] 本篇知识结构
> 1. **最底层数据存储组件**：`Buffer`（定长 `Object[]` + `AtomicRangeInteger` 环形指针 + 三种写入策略）与 `Channels`（多 Buffer + `IDataPartitioner`）；
> 2. **消费者接口与两种消费模型**：`IConsumer` + `ConsumerThread`（可分区域） / `MultipleChannelsConsumer`（按 Group 整体）；
> 3. **IDriver 接口与 DataCarrier 门面类 API**：`ConsumerDriver` / `BulkConsumePool` + `produce()` / `consume()`。

> [!question] 自测（加餐 1）
> 1. DataCarrier 是什么？Agent 收集到 Trace 后怎么走？为什么多数网络传输场景都用这种设计？
> 2. Buffer 底层用什么存？环形指针怎么实现？为什么是乐观锁？
> 3. `getAndIncrement()` 的 CAS 逻辑？返回值什么时候是 endValue？
> 4. 三种写入策略各是什么行为？默认哪个？BLOCKING 时可以注册什么？
> 5. `save()` 中 BLOCKING 分支的自旋细节？`sleep` 多久？Callback 什么时候通知？
> 6. `obtain(start, end)` 做了什么？为什么读完要置 null？
> 7. 两个 IDataPartitioner 实现的区别？各自的优劣？
> 8. `channelSize` 与 `bufferSize` 各决定什么？
> 9. `IConsumer` 的四个方法？
> 10. ConsumerThread 与 DataSource 的关系？`consume()` 的循环逻辑？
> 11. MultipleChannelsConsumer 与 ConsumerThread 的核心区别？
> 12. `consumeTargets` 为什么用 Copy-on-Write？为什么用 volatile？
> 13. `IDriver` 的三个方法？两个实现各依赖什么线程？
> 14. ConsumerDriver 的三种分配情况？绑定关系能否变更？
> 15. `BulkConsumePool.add()` 怎么选线程？
> 16. DataCarrier 默认分区器与默认策略？`produce()` 底层调什么？
> 17. 两类 `consume()` 重载的区别？`ConsumerPoolFactory` 是什么单例、按什么做 Key？

---

### 加餐 2 请求接待员 —— Server 那些事（p366）

> [!abstract] 本篇主线
> 用户可在 **`agent.config` 的 `collector.backend_service`** 配置项指定多个 OAP 服务地址（逗号分隔），**Agent 会切分该配置项得到 OAP 服务列表，然后从中随机选择一个 OAP 服务创建长连接**，实现后续数据上报。
> 本篇讲 OAP 侧接收请求的 **Server 组件**：**`Server` / `ServerHandler` 两个核心接口 → `GRPCServer` / `JettyServer` 两个实现 → server-core 如何把它们包装成 Service 引入 OAP 体系 → 启动流程 → sharing-server-plugin 的第二组 Server → 相关配置**。

#### 加餐2.1 Server 核心实现（p366）

**`Server` 接口以及实现类位于 `server-library` 模块下的 `library-server` 子模块中。**

| 接口 | 实现类 |
| --- | --- |
| **`Server`** | **`GRPCServer`**、**`JettyServer`** |
| **`ServerHandler`** | `GRPCHandler`、`JettyHandler` 等 |

| Server | 用途 |
| --- | --- |
| **`GRPCServer`** | 用于接收 SkyWalking Agent 发送的 **gRPC 请求**。**SkyWalking 6.x 中的 Trace 上报、JVM 监控上报、服务以及服务实例注册请求、心跳请求都是通过 gRPC 请求实现的** |
| **`JettyServer`** | 用于接收 SkyWalking Agent 以及用户的 **Http 请求**。**在 SkyWalking 5.x 版本中，上述交互还可以通过 Http 请求完成**；另外，**用户从 Rocketbot 界面发起的请求也是由 JettyServer 处理的** |

##### 加餐2.1.1 GRPCServer（p367）

首先**根据配置初始化 `NettyServerBuilder` 对象**（其中会**指定服务监听的地址和端口，以及每个连接上的并发请求数等参数**），然后**创建并启动 `io.grpc.Server` 接收 gRPC 请求**。

> [!note] gRPC Java 底层是 Netty
> **gRPC 的 Java 实现底层是依靠 Netty 实现的。Netty 是一个高性能的开源网络库**——**由于 Java 本身的 NIO API 使用起来比较麻烦，而 Netty 底层封装了 Java NIO 并对外提供了简单易用的 API，所以很多开源软件的网络模块都是使用 Netty 实现的。**

```java
public void initialize() {
    // 创建 NettyServerBuilder，设置最大请求并发数、每个请求的最大长度等参数
    InetSocketAddress address = new InetSocketAddress(host, port);
    nettyServerBuilder = NettyServerBuilder.forAddress(address);
    nettyServerBuilder = nettyServerBuilder
     .maxConcurrentCallsPerConnection(maxConcurrentCallsPerConnection)
      .maxMessageSize(maxMessageSize);
}
public void start() throws ServerException {
    server = nettyServerBuilder.build();   // 创建并启动 io.grpc.Server
    server.start();
}
```

##### 加餐2.1.2 JettyServer（p367）

**底层依赖 Jetty 实现对 Http 请求的处理。Jetty 是一个 Servlet 容器，它以 jar 包的方式发布，常被用作嵌入式的 Web 容器。** 下面也是 **Java 代码中直接启动 Jetty 实例的基本流程**：

```java
public void initialize() {
    // 创建 org.eclipse.jetty.server.Server 对象
    server = new org.eclipse.jetty.server.Server(new InetSocketAddress(host, port));
    // 创建 ServletContextHandler 对象，contextPath 是其处理的路径
    servletContextHandler = new ServletContextHandler(NO_SESSIONS);
    servletContextHandler.setContextPath(contextPath);
    server.setHandler(servletContextHandler);
}
public void start() throws ServerException { server.start(); }
```

##### 加餐2.1.3 ServerHandler：真正的处理逻辑（p367）

**无论是 GRPCServer 处理 gRPC 请求的逻辑，还是 JettyServer 处理 Http 请求的逻辑，都是封装在 `ServerHandler` 实现之中的。可以通过两者的 `addHandler()` 方法，为指定请求添加相应的 `ServerHandler` 实现。**

> [!note] 标记型接口
> **这里的 `ServerHandler` 接口和 `GRPCHandler` 接口中没有定义任何方法，只是一个标识而已。**

**gRPC 侧**：Agent 上报 Trace 的 gRPC 请求由 **`TraceSegmentReportServiceHandler`** 这个 `GRPCHandler` 处理，**它继承了 PB 生成的服务端辅助类，也同时实现了 `GRPCHandler` 接口**。

> [!info] 建议复习原书图表：第 368 页 - Agent 各类 gRPC 请求与 GRPCHandler 对应关系
> **核心结论：SkyWalking Agent 发出的每种 gRPC 请求都有一个对应的 `GRPCHandler` 实现，这些实现同时也继承了 PB 生成的服务端辅助类、实现了 `BindableService` 接口。上层模块启动时把自己的 GRPCHandler（也是 BindableService 实现）添加到 GRPCServer——这些 GRPCHandler 即为相应上层模块的入口。**

**Http 侧**：前端（Rocketbot）的请求通过 **GraphQL QueryHandler** 处理，**它本身是个 `HttpServlet` 实现，同时实现了 `ServerHandler` 接口**（呼应第 28 讲的 `GraphQLQueryHandler`）。

**低版本中**，Agent 与 OAP 的交互还可以通过 Http 请求完成，**每种类型的请求都对应一个 `JettyHandler` 实现**。**如果 OAP 中的一个模块需要处理 Http 请求，就需要提供一个 `JettyHandler` 实现并注册到 `JettyServer` 中。**

#### 加餐2.2 相关 Service 实现（p369）

> [!note] library-server 是独立可复用的模块
> **library-server 是一个相对独立的模块，没有绑定任何 SkyWalking 中的概念，所以它是可以单独打成 jar 包给其他应用使用的**（前面介绍的 **DataCarrier 模块**也是如此）。

**OAP 其他模块在使用 library-server 模块提供的 Server 组件时，需要对其进行一层封装**：

- server-core 模块中定义了 **`GRPCHandlerRegister`** 接口，**其实现中封装了一个 `GRPCServer`，并继承了 `Service` 接口**，这样就将 library-server 模块引入到 OAP 的体系中；
- server-core 模块同样也为 **`JettyHandlerRegister`** 进行了相应的封装。

> [!tip] 只暴露 addHandler()
> **这里的 `GRPCHandlerRegister`、`JettyHandlerRegister` 接口只会对外暴露底层 Server 的 `addHandler()` 方法，并没有暴露其他任何方法。**
> 这是一次很彻底的**最小接口暴露**——上层模块只能"注册 Handler"，不能触碰 Server 的启停与配置。

#### 加餐2.3 Server 启动流程（p370）

**server-core 模块是 SkyWalking OAP 中的核心模块**，其中会初始化很多核心 Module、ModuleProvider 以及 Service。**在 server-core 模块中的 ModuleDefine SPI 配置文件中指定了多个 ModuleDefine 实现：**

```
org.apache.skywalking.oap.server.core.storage.StorageModule
org.apache.skywalking.oap.server.core.cluster.ClusterModule
org.apache.skywalking.oap.server.core.CoreModule
org.apache.skywalking.oap.server.core.query.QueryModule
org.apache.skywalking.oap.server.core.alarm.AlarmModule
org.apache.skywalking.oap.server.core.exporter.ExporterModule
```

> [!note] 从名字推测职责
> - **StorageModule**：负责实现 OAP **底层存储**相关的功能；
> - **QueryModule**：负责实现**查询**相关的功能；
> - **AlarmModule**：负责实现**告警**功能（呼应第 30 讲）；
> - **ClusterModule**：前文分析过，是在 server-core 模块初始化时被加载的（呼应第 21 讲）。

**重点看 `CoreModule`**：**在其 `services()` 方法返回的 Service 数组中，包含了 `GRPCHandlerRegister`、`JettyHandlerRegister` 两个 Service 接口**：

```java
public Class[] services() {
    List<Class> classes = new ArrayList<>();
    addServerInterface(classes);
    // 省略向 classes 集合中添加其他 Service 接口的代码
    return classes.toArray(new Class[] {});
}
private void addServerInterface(List<Class> classes) {
    classes.add(GRPCHandlerRegister.class);
    classes.add(JettyHandlerRegister.class);
}
```

**也就是说其 ModuleProvider 必须提供这两个 Service 的相关实现。**

在 server-core 模块的 ModuleProvider SPI 文件中配置了 **`CoreModuleProvider`** 这个实现类，**在其 `prepare()` 方法中会创建 `GRPCServer` 以及 `JettyServer` 实例并完成底层的初始化操作**：

```java
public void prepare()  {
    grpcServer = new GRPCServer(...);        // 创建并初始化 GRPCServer
    ...                                      // 省略设置 GRPServer 的代码
    grpcServer.initialize();
    // 创建并初始化 JettyServer
    jettyServer = new JettyServer(...);      // 省略相关配置
    jettyServer.initialize();
    // GRPCServer 封装到 GRPCHandlerRegisterImpl 之中，然后注册成
    // GRPCHandlerRegister 这个 Service 的实现
    this.registerServiceImplementation(GRPCHandlerRegister.class,
          new GRPCHandlerRegisterImpl(grpcServer));
    // JettyServer 封装到 JettyHandlerRegisterImpl 之中，然后注册成
    // JettyHandlerRegister 这个 Service 的实现
    this.registerServiceImplementation(JettyHandlerRegister.class,
          new JettyHandlerRegisterImpl(jettyServer));
}
```

**`start()` 阶段**（呼应第 19 讲 BootstrapFlow：prepare() 完成后调用 start()），**CoreModuleProvider 会为 GRPCServer 添加两个基础的 GRPCHandler 实现**：

```java
public void start() throws ModuleStartException {                  // p372
    grpcServer.addHandler(new RemoteServiceHandler(getManager()));
    grpcServer.addHandler(new HealthCheckServiceHandler());
}
```

| GRPCHandler | 功能 |
| --- | --- |
| **`HealthCheckServiceHandler`** | Cluster 模块提供了支持多种第三方服务发现组件的实现。前文介绍的 **cluster-zookeeper-plugin 使用的 curator-x-discovery 底层依赖 ZooKeeper 的 Watcher 来监听一个 OAP 服务实例是否可用**；但**有的第三方服务发现组件（例如 Consul）会依靠定期健康检查（Health Check）来检查一个 OAP 服务实例是否可用，此时 OAP 就需要保留一个接口来处理健康检查请求**——这就是它的核心功能 |
| **`RemoteServiceHandler`** | **OAP 集群中各个 OAP 实例节点之间通信的接口** |

> [!info] 延伸阅读（原文给出的两个链接）
> - Consul Check：https://www.consul.io/docs/agent/checks.html
> - gRPC Health Checking：https://github.com/grpc/grpc/blob/master/doc/health-checking.md

> [!note] JettyServer 在 CoreModuleProvider 中没有加 Handler
> **`CoreModuleProvider` 中并没有为 JettyServer 添加任何 `JettyHandler` 实现**，在后续分析其他 ModuleProvider 的 `start()` 方法时，会看到向 JettyServer 添加 JettyHandler 的行为（呼应第 28 讲 `GraphQLQueryProvider.start()` 注册 `GraphQLQueryHandler`）。

**最后**：**在全部 ModuleProvider 初始化结束之后，`BootstrapFlow` 会通过 `notifyAfterCompleted()` 方法通知所有 ModuleProvider 开始对外提供服务**。**在 `CoreModuleProvider` 的实现中，其 `notifyAfterCompleted()` 方法会调用 GRPCServer 和 JettyServer 的 `start()` 方法，启动这两个 Server。** 至此 OAP 服务中的 GRPCServer 和 JettyServer 实例启动完毕。

**三阶段生命周期回顾：**

| 阶段 | 动作 |
| --- | --- |
| `prepare()` | `new GRPCServer/JettyServer` + `initialize()` + 注册成 `GRPCHandlerRegister` / `JettyHandlerRegister` Service |
| `start()` | `grpcServer.addHandler(...)` 添加基础 Handler |
| `notifyAfterCompleted()` | `server.start()` 真正监听端口 |

#### 加餐2.4 sharing-server-plugin 中的 Server 实例（p372）

**SkyWalking OAP 需要接收外部请求的地方还是挺多的**：Agent 上报的监控数据、Rocketbot 的查询请求、OAP 集群节点之间的相互通信等等。

**除了 `CoreModuleProvider` 中会启动 Server 组件之外，`sharing-server-plugin` 模块中也可以启动单独的一套 Server 实例，并监听独立的端口**——**这套 Server 实例主要用来接收 Agent 的注册请求、上报的 JVM 监控数据以及 Trace 数据**。

| 模块 | Module 实现类 | ModuleProvider 实现类 |
| --- | --- | --- |
| sharing-server-plugin | **`SharingServerModule`** | **`SharingServerModuleProvider`** |

**与 CoreModule 相同，`SharingServerModule` 的 `services()` 方法指明了 `SharingServerModuleProvider` 必须提供 `GRPCHandlerRegister` 和 `JettyHandlerRegister` 两个接口的实例。**

在其 `prepare()` 方法中，**会根据配置信息决定是否启动新的 Server 组件**：

```java
public void prepare() {
    if (config.getGRPCPort() != 0){       // 配置了独立端口，则启动独立 GRPCServer
        grpcServer = new GRPCServer(...);
        grpcServer.initialize();
        // GRPCServer 封装到 GRPCHandlerRegisterImpl 之中，然后注册成
        // GRPCHandlerRegister 这个 Service 的实现，与 CoreModuleProvider 相同    // p373
        this.registerServiceImplementation(GRPCHandlerRegister.class,
           new GRPCHandlerRegisterImpl(grpcServer));
    } else {
        // 未指定独立 GRPCServer 的端口，则与 CoreModule 共用一个 GRPCServer 实例
        this.receiverGRPCHandlerRegister = new ReceiverGRPCHandlerRegister();
        this.registerServiceImplementation(GRPCHandlerRegister.class,
          receiverGRPCHandlerRegister);
    }
    // 对 JettyServer 的处理相同，不再展开
}
```

| 情况 | 行为 |
| --- | --- |
| **配置了独立端口** | 启动**独立的** GRPCServer / JettyServer 实例（与 CoreModuleProvider 相同的封装方式） |
| **未配置（端口为 0）** | **不启动新 Server**，与 server-core 模块**共用一套 Server 实例**；这里的 **`ReceiverGRPCHandlerRegister`** 就是对 `GRPCHandlerRegister` 的封装，**添加的 GRPCHandler 也都会添加到同一个 GRPCServer 实例上** |

**如果使用了独立的 Server 实例，则与 `CoreModuleProvider` 相同，会在 `SharingServerModuleProvider` 的 `notifyAfterCompleted()` 方法中启动。**

#### 加餐2.5 Server 的相关配置（p373）

**CoreModuleProvider 中启动的 Server 实例的配置以及 `CoreModuleConfig` 中的对应字段：**

| 配置项 | 含义 |
| --- | --- |
| **`restHost` / `restPort` / `restContextPath`** | **JettyServer** 监听的 host 地址、端口号以及处理的 URL Path |
| **`gRPCHost` / `gRPCPort`** | **GRPCServer** 监听的 host 地址和端口号 |
| **`maxConcurrentCallsPerConnection`** | GRPCServer 中**单个连接的最大请求数** |
| **`maxMessageSize`** | GRPCServer 中**单个消息的最大长度** |

**`SharingServerModuleProvider` 中启动的 Server 实例的配置以及 `SharingServerConfig` 中的对应字段，具体含义与 server-core 模块相同**（不再重复）。

> [!info] 建议复习原书图表：第 373~374 页 - application.yml 配置项与 Config 字段对照图
> **核心结论：OAP 的两组 Server 各自有自己的 host/port 配置；只要给 sharing-server 配了独立端口，接收 Agent 数据的 gRPC 流量就与集群内部通信端口物理隔离，便于运维与限流。**

#### 加餐2.6 总结（p375）

> [!abstract] 本篇知识结构
> 1. **OAP 中接收 gRPC 请求的 `GRPCServer` 组件以及接收 Http 请求的 `JettyServer` 组件**；
> 2. **server-core 模块如何对 library-server 模块的 Server 进行封装并引入到 OAP 体系**（`GRPCHandlerRegister` / `JettyHandlerRegister`）；
> 3. **OAP 初始化流程中启动 Server 组件的核心流程**（包括 server-core 与 sharing-server-plugin 模块中的**两组 Server**）；
> 4. **这两组 Server 实例对应的配置信息**。

> [!question] 自测（加餐 2）
> 1. Agent 如何从 `collector.backend_service` 选 OAP？
> 2. `Server` 接口的两个实现各处理什么请求？5.x 与 6.x 的差异？
> 3. gRPC Java 底层用什么？为什么很多开源软件网络模块都用 Netty？
> 4. `GRPCServer.initialize()` 设置了哪两个关键参数？
> 5. JettyServer 启动的四步？Jetty 是什么？
> 6. `ServerHandler` / `GRPCHandler` 接口里有没有方法？为什么这样设计？
> 7. GRPCHandler 除了实现 `GRPCHandler` 还继承/实现了什么？
> 8. `library-server` 为什么能单独打成 jar 给别的应用用？
> 9. `GRPCHandlerRegister` / `JettyHandlerRegister` 暴露了哪些方法？
> 10. server-core 的 ModuleDefine SPI 文件里有哪些 Module？各负责什么？
> 11. `CoreModule.services()` 里两个 Server 相关 Service 是什么？
> 12. `CoreModuleProvider` 的 prepare/start/notifyAfterCompleted 三阶段各做什么？
> 13. `HealthCheckServiceHandler` 与 `RemoteServiceHandler` 各做什么？为什么需要健康检查接口？
> 14. 为什么 `CoreModuleProvider` 没给 JettyServer 加 Handler？
> 15. sharing-server-plugin 的 Server 主要接收什么？
> 16. 配了独立端口与没配，行为有什么不同？`ReceiverGRPCHandlerRegister` 是什么？
> 17. `maxConcurrentCallsPerConnection` / `maxMessageSize` 各限制什么？

---

### 加餐 3 SkyWalking OAP 存储体系剖析（p376）

> [!abstract] 本篇主线
> **SkyWalking OAP 底层支持 ElasticSearch、H2、MySQL 等多种持久化存储，同时也支持读取其他分布式链路追踪系统的数据（例如 jaeger —— Uber 开源、zipkin —— Twitter 开源）。**
> **server-core 模块中对整个 OAP 的持久化有一个整体的抽象**，上述这些插件都是在此基础上扩展实现的。
> 本篇按"**数据分类 → Model 与索引映射 → 索引初始化 → 数据抽象 → DAO 层架构 → TTL**"六段展开，**重在顶层设计，不在具体实现**。

#### 加餐3.1 两类数据：时间相关 vs 非时间相关（p377）

> [!note] 与"时序"专有名词区分一下
> 原文特别说明：这里的"时间相关/非时间相关"是 SkyWalking 自己的分类，与"时序"这个专有名词区分。

| 类型 | 例子 | 特点 | 存储方式 |
| --- | --- | --- | --- |
| **非时间相关** | 注册到 OAP 集群的 **Service、ServiceInstance**，以及同步的 **EndpointName、NetworkAddress** | **一个稳定的服务产生的这些数据是有限的** | **可以用几个固定的 ES 索引（或数据库表）来存储** |
| **时间相关** | **JVM 监控**等 | **数据量会随时间流逝而线性增加** | 若存到几个固定索引，索引会非常大，**显然不能落地** → 需要**切分** |

**切分方式：一般按照时间窗口以及 DownSampling 进行切分。**

##### 加餐3.1.1 DownSampling（向下采样 / 降采样）（p377）

**DownSampling 是降低数据采样率或分辨率的过程。**

> [!info] 建议复习原书图表：第 377~378 页 - DownSampling 示意图（两小时各聚合成一点）
> **核心结论：把"一个时间范围内的多个监控数据点聚合成单个点"——示例中以小时为窗口、取 60 个分钟点的平均值，一周数据从 10080 个点降到 168 个点。**

**示例推演：**

| 场景 | 点数 |
| --- | --- |
| Agent 每分钟采样一次 JVM Old GC 时间，**一小时** | **60 个点**（Timestamp + Value 构成一个点） |
| 查询该 JVM 实例**一周**（每分钟粒度） | **10080 个点**，图上点与点之间距离非常密 |
| 按**小时**做 DownSampling（一小时 60 点取平均） | 一周只有 **168 个点** |

> [!note] Trace 是特殊的第三类
> **Trace 也是时间相关的数据，其数据量会随时间不断增加，但不具备可聚合的特性。**
> 所以它只能**按时间切分索引**（`segment-yyyyMMdd`），**没有 hour/day/month 的降采样版本**（呼应第 25 讲：`SegmentRecord` 只有一套索引）。

#### 加餐3.2 Model 与 ES 索引（p378）

**常见的 ORM 框架会将数据中的表结构映射成 Java 类，表中的一行数据会映射成一个 Java Bean 对象——在 OAP 的存储抽象中也有类似的操作。**

**SkyWalking 会将 [Metric + DownSampling] 对应的一系列 ES 索引与一个 `Model` 对象进行映射。**

> [!info] 建议复习原书图表：第 378 页 - instance_jvm_old_gc_time 涉及的全部 ES 索引及对应 Model
> **核心结论：一个 Model 对应"某个指标在某个 DownSampling 维度下"的一组索引——`instance_jvm_old_gc_time`（分钟）、`instance_jvm_old_gc_time_hour`、`_day`、`_month` 各是一个 Model。**

**`Model` 对象记录了对应 ES 索引的核心信息：**

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| **`name`** | String | **Metric 名称**，在 OAP 创建 ES 索引时会使用 |
| **`columns`** | List | **ES 索引中的 Field 集合**，一个 `ModelColumn` 对象记录了一个 Field 的**名称、类型**等信息 |
| **`capableOfTimeSeries`** | boolean | 对应 ES 索引中存储的数据**是否为时间相关的数据** |
| **`downsampling`** | `Downsampling` | 如果是时间相关的数据，则需要指定其 Downsampling 单位，**可选值有 `Second`、`Minute`、`Hour`、`Day`、`Month`**；**对于非时间相关的数据，该字段值为 `Downsampling.NONE`** |
| **`deleteHistory`** | boolean | **是否删除历史数据** |
| **`scopeId`** | int | 对应指标的**全局唯一 ID** |

> [!tip] 索引名与别名的构成（高频考点）
> **ES 索引的名称由三部分构成：`Metric 名称` + `DownSampling` + `时间窗口`（后两部分只有时序数据才会有）；**
> **ES 索引的别名由 `Metric 名称` + `DownSampling` 构成。**
> 例：`instance_jvm_old_gc_time_hour-20200115` 的别名是 `instance_jvm_old_gc_time_hour`。

> [!info] 建议复习原书图表：第 379 页 - Model.columns 与 ES 索引 Field 的映射关系
> **核心结论：ModelColumn 与 ES Field 一一对应，除了名称映射外还记录了每个 Field 的类型（对应第 25 讲 `@Column(columnName = ...)` 注解）。**

**Model 的管理：**

- **在 `CoreModuleProvider` 启动过程中，会扫描 `@Stream` 注解，创建相应的 `Model` 对象，并由 `StorageModels` 统一管理（底层维护了 List 集合）**。`@Stream` 扫描过程后面介绍，**这里只需知道 `@Stream` 中会包含 Model 需要的信息即可**（呼应第 30 讲 `StreamAnnotationListener`）；
- **`StorageModels` 同时实现了 `IModelSetter`、`IModelGetter`、`IModelOverride` 三个 Service 接口**。

| 接口 | 作用 |
| --- | --- |
| **`IModelGetter` / `IModelSetter`** | 定义了**读取**和**新增** Model 实例的方法 |
| **`IModelOverride`** | 提供的 **`overrideColumnName()`** 方法**一般用在以 DB 为存储的插件模块中，当列名与数据库关键字冲突时，会通过该方法修改列名** |

**在 `CoreModuleProvider` 的 `prepare()` 方法中会将 `StorageModels` 作为上述三个 Service 接口的实现注册到 services 集合中。**

#### 加餐3.3 初始化存储结构：ModelInstaller（p380）

**很多 ORM 框架（例如 Hibernate）提供了在应用启动时根据 Java Bean 初始化表结构的功能。SkyWalking OAP 也提供了类似的功能，主要在 `ModelInstaller` 中完成**，核心在 `install()` 方法：

```java
public final void install(Client client) throws StorageException {
    // 获取全部 Model 对象
    IModelGetter modelGetter = moduleManager.find(CoreModule.NAME)
      .provider().getService(IModelGetter.class);
    List<Model> models = modelGetter.getModels();
    // 根据 mode 这个环境变量决定是否创建底层存储结构
    if (RunningMode.isNoInitMode()) {
        ...   // mode 环境变量为 no-init，则只会输出日志，不会初始化 ES 索引
    } else {  // mode 环境变量为非 non-init 值，走这个分支
        for (Model model : models) {
            // 检查 Model 对应的底层存储结构是否存在，如果不存在则通过 createTable() 方法进行创建
            if (!isExists(client, model)) {
                createTable(client, model);
            }
        }
    }
}
```

> [!tip] `mode` 环境变量的作用
> **`mode=no-init` 时只打日志、不建索引**——集群里多个 OAP 节点同时启动时，可以让从节点不参与初始化，避免并发建索引。

**`ModelInstaller` 是一个抽象类**，其中的 **`createTable()` 是个抽象方法**，针对具体存储的具体创建流程由对应的子类完成（如 `StorageEsInstaller`）。

**`StorageEsInstaller`** 是针对 ElasticSearch 的实现，位于 **storage-elasticsearch-plugin** 模块中，该模块的 ModuleProvider 实现是 **`StorageModuleElasticsearchProvider`（依赖于 CoreModule）**，在其 `start()` 方法中会调用 `StorageEsInstaller.install()` 完成 ES 索引的初始化：

```java
public void start() throws ModuleStartException {
    elasticSearchClient.connect();
    StorageEsInstaller installer = new StorageEsInstaller(...);
    installer.install(elasticSearchClient);
}
```

> [!note] `ElasticSearchClient` 是什么
> **这里使用的 `ElasticSearchClient` 是 SkyWalking 在 `RestHighLevelClient` 之上的封装**，帮上层使用方**屏蔽了一些通用的 Request 请求构造以及 Response 处理逻辑**。

##### 加餐3.3.1 createTable()：时序走 Template，非时序直接建索引（p381）

> [!note] 为什么要先建模板
> **在存储 Metric、Trace 等数据时会随时间推移新创建多个索引，一般会先创建统一的模板，指定公共参数、字段类型等，之后再创建索引；而存储服务注册等信息的索引都只有一个，直接创建索引即可。**

```java
protected void createTable(Client client, Model model) {
    ElasticSearchClient esClient = (ElasticSearchClient)client;
    // 创建 settings，其中指定了索引的分片数量、副本数量以及 refresh 时间间隔
    JsonObject settings = createSetting();
    // 创建 mapping，其中指定了各个 Field 的类型等配置
    JsonObject mapping = createMapping(model);
    if (model.isCapableOfTimeSeries()) {
        // 对于时间相关的索引，先创建 Template，其中除了指定 settings 和 mapping
        // 之外，还会指定该 Template 匹配的索引名称(index_patterns)以及别名(aliases)
        if (!esClient.isExistsTemplate(model.getName())) {                   // p382
            boolean isAcknowledged = esClient.createTemplate(
                model.getName(), settings, mapping);
        }
        if (!esClient.isExistsIndex(model.getName())) {
            // ElasticSearch 中真正的索引名称会添加时间戳后缀
            String timeSeriesIndexName = TimeSeriesUtils.timeSeries(model);
            boolean isAcknowledged = esClient.createIndex(timeSeriesIndexName);
        }
    } else {
        // 与时间无关的索引只会创建一个索引，直接使用 Model.name 作为索引名称创建
        // (没有时间戳后缀)，另外，同样会设置 settings 和 mapping
        boolean isAcknowledged = esClient.createIndex(model.getName(), settings, mapping);
    }
}
```

| | 时序数据 | 非时序数据 |
| --- | --- | --- |
| 是否建 Template | **是**（含 `index_patterns` 与 `aliases`） | 否 |
| 索引名 | **`Model.name` + 时间戳后缀** | **`Model.name`（无后缀）** |
| settings / mapping | 通过 Template 下发 | 直接随 `createIndex` 传入 |

**两个关键关注点：**

**① 模板与别名**：以 `instance_jvm_old_gc_time` 这个指标为例，**每个 DownSampling 维度对应一个模板**，每个模板中的 `index_patterns`、`aliases` 配置以及匹配的索引名称各不相同。

> [!tip] 别名 = Model.name（呼应第 28 讲）
> **可以看到模板中指定的别名与 `Model.name` 是相同的。在后续查询操作中，我们可以直接通过别名查询该模板匹配的全部索引，但是写入时还是要明确指定具体索引名称的。**
> 这正解释了第 28 讲 `MetricsQueryEsDAO` 里 `getClient().search(indexName, ...)` 传的是别名。

**② 索引名称的时间后缀**：**在 `TimeBucket` 工具类中会根据指定的 DownSampling 将毫秒级时间进行整理，得到相应的时间窗口**；拿到时间戳所在的窗口之后，**`TimeSeriesUtils` 工具类会将其转换成对应索引的时间戳后缀**：

```java
public static String timeSeries(String modelName, long timeBucket, Downsampling downsampling) {
    switch (downsampling) {
        case None:
            return modelName;
        case Hour:      // 一天内的 Hour 级别数据存储到同一个索引之中
            return modelName + Const.LINE + timeBucket / 100;
        case Minute:    // 一天内的分钟级数据存储到一个索引之中
            return modelName + Const.LINE + timeBucket / 10000;
        case Second:    // 一天内的秒级数据存储到一个索引之中
            return modelName + Const.LINE + timeBucket / 1000000;
        default:        // 对于 Day、Month 以及 Year 不做处理，直接用时间窗口作为后缀
            return modelName + Const.LINE + timeBucket;
    }
}
```

> [!note] 除法的含义（呼应第 24 讲 TimeBucket 格式）
> TimeBucket 形如 `yyyyMMddHHmmss`（数字）。除以 `100` 丢掉秒 → **Hour 级一天一个索引**；除以 `10000` 丢掉时分… 等等，按原文注释：**Hour 级 = `timeBucket/100`（去掉秒），Minute 级 = `timeBucket/10000`（去掉秒和分，即到小时？）**。
> **原文注释为"一天内的分钟级数据存储到一个索引之中"，即 Minute 维度的 Model 其索引后缀精确到天。** 这与第 24 讲看到的 `instance_jvm_old_gc_time-20200115`（到天）吻合。**此处按原文保留，具体位数以 `TimeBucket` 工具类实际实现为准。**

#### 加餐3.4 数据抽象：StorageData 三大家族（p384）

**SkyWalking 与 ORM 类似，会将索引中的一个 Document（或是数据库表中的一条数据）映射为一个 `StorageData` 对象。`StorageData` 接口中定义了一个 `id()` 方法，负责返回该条数据的唯一标识。**

**实现 `StorageData` 接口的有三类数据，分别对应三个抽象类：**

| 抽象类 | 含义 | 公共字段 / 方法 |
| --- | --- | --- |
| **`Metrics`** | **所有监控指标的顶级抽象** | 定义了 **`timeBucket` 字段（long 类型）**，表示**该监控点所处的时间窗口**；被 `@Column` 注解标记，OAP 启动时会扫描转换成 `ModelColumn`，初始化 ES 索引时创建相应 Field |
| **`Record`** | 抽象了所有**记录类型**的数据 | 公共字段同样是 **`timeBucket`**（也被 `@Column` 标记）。**`Record` 抽象类中没有定义其他的公共方法** |
| **`RegisterSource`** | 抽象了**服务注册、服务实例注册、EndpointName（以及 NetworkAddress）同步**三个过程中产生的数据 | 三个公共字段，都被 `@Column` 标注（见下） |

##### 加餐3.4.1 Metrics 的两个公共方法（p384）

| 方法 | 作用 | 举例 |
| --- | --- | --- |
| **`calculate()`** | **大部分 Metrics 都会有一个 `value` 字段来记录该监控点的值**。`calculate()` 就是用来**计算该 value 值** | `CountMetrics` 的 value 记录**时间窗口内事件的次数**；`MaxLongMetrics` 的 value 记录**时间窗口内的最大值** |
| **`combine()`** | **合并两个监控点**。**对于不同含义的监控数据，合并方式也有所不同** | `CountMetrics.combine()` 是**求和**；`MaxLongMetrics.combine()` 是**取最大值** |

> [!tip] 这两个方法就是第 26 讲的"万能钥匙"
> 第 26 讲所有 `PxxMetrics`、`CPMMetrics`、`PercentMetrics`、`LongAvgMetrics` 的差异，**全部体现在 `combine()` 与 `calculate()` 这两个方法的实现上**，其余（index 名、Document Id）只是配置差异。

##### 加餐3.4.2 Record 的子类（p384）

**`SegmentRecord` → TraceSegment 数据；`AlarmRecord` → 一条告警；`TopNDatabaseStatement` → 一条慢查询记录。这些数据都是一条条的记录。**

##### 加餐3.4.3 RegisterSource 的三个公共字段（p385）

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| **`sequence`** | int | **上述三个过程中的数据都会产生一个全局唯一的 ID，该全局 ID 就保存在该字段中** |
| **`registerTime`** | long | **第一次注册（或同步）时的时间戳** |
| **`heartbeatTime`** | long | **心跳时间戳** |

> [!note] 呼应第 22/23 讲
> `sequence` 正是第 22 讲 `register_lock` 乐观锁保护的"全局唯一 ID"；`heartbeatTime` 对应第 23 讲的心跳请求。

**在这三个抽象类下还有很多具体的实现类**，这些实现类会根据对应的具体数据扩展新的字段和方法。

##### 加餐3.4.4 StorageBuilder（p385）

**`StorageBuilder` 接口与 `StorageData` 接口的关系非常紧密——在 `StorageData` 的全部实现类中，都有一个内部 Builder 类实现了 `StorageBuilder` 接口。**

**`StorageBuilder` 接口中定义了 `map2Data()` 和 `data2Map()` 两个方法，实现了 `StorageData` 对象与 Map 之间的相互转换。**

> [!note] 呼应第 32 讲
> 第 32 讲 `MetricsImplementor.ftl` 生成的 `@Stream` 注解里 **`builder = ${metricsName}Metrics.Builder.class`** —— 这个 `Builder` 正是这里的 `StorageBuilder` 实现。

#### 加餐3.5 DAO 层架构（p385）

##### 加餐3.5.1 library-client 模块（p385）

**在创建 ES 索引时使用到的 `ElasticSearchClient`，是对 `RestHighLevelClient` 进行了一层封装，位于 `library-client` 模块**，其中还提供了 JDBC 以及 gRPC 的 Client：

| Client | 说明 |
| --- | --- |
| **`ElasticSearchClient`** | 封装 `RestHighLevelClient` |
| **`GRPCClient`** | **底层会与指定地址创建 gRPC `ManagedChannel` 连接**；**OAP 节点之间的通信就是依赖 `GRPCClient` 实现的** |
| **`JDBCHikariCPClient`** | **底层封装了 HikariCP 连接池**，对外提供了 `execute()`、`executeQuery()` 等执行 SQL 语句的方法 |

> [!tip] 可复用
> **library-client 模块相对独立，如果在实际开发中需要封装 ElasticSearch 客户端或是 JDBC 客户端，都可以直接拿来使用。**

##### 加餐3.5.2 为什么还要 DAO 层（p385）

**虽然 `ElasticSearchClient` 对 `RestHighLevelClient` 的通用操作进行了封装，但如果上层逻辑直接使用，还是必须了解 `RestHighLevelClient` 的相关概念，所以在实践中会针对业务封装出一套 DAO 层。在 DAO 层会完成业务概念与存储概念的转换。**

**SkyWalking OAP 的 DAO 层抽象大致分为三类：Receiver DAO、Cache DAO、Query DAO。**

**① Receiver DAO 接口**（在各个 receiver 模块接收到 Agent 上报的 Metrics 数据、Trace 数据以及注册请求的时候，会通过 Receiver DAO 将数据持久化到底层存储）：

| 接口 | 职责 |
| --- | --- |
| **`IRegisterDAO`** | 负责增删改查 **RegisterSource** 数据 |
| **`IMetricsDAO`** | 负责增删改查 **Metrics** 数据 |
| **`IRecordDAO`** | 负责增删改查 **Record** 数据 |
| **`IBatchDAO`** | 上述接口都是**单条数据**的操作接口，**`IBatchDAO` 提供了批量写入的功能** |
| **`IRegisterLockDAO`** | **在处理 RegisterSource 数据的时候，需要维护一把全局的锁，这样才能保证写入生成的 ID 全局唯一**。`IRegisterLockDAO` 的实现就提供了**全局锁**的功能（呼应第 23 讲 `register_lock`） |

**② Cache DAO 接口**（p388）：

> [!note] 为什么需要 Cache DAO
> **在稳定集群中，RegisterSource 类型数据基本不会变化**，这里的 Cache DAO 接口**主要提供 RegisterSource 数据的查询**，**相较于 `IRegisterDAO`，Cache DAO 的接口提供了更多维度的查询方式**。

**每一种 RegisterSource 数据都对应一个 Cache，通过 Cache 的方式提高查询性能，每个 Cache 底层都关联了一个 Cache DAO 接口实现。**

**另外，在 `CoreModule` 中还会启动 `CacheUpdateTimer`，其中会启动一个后台线程，定期更新 `ServiceInventoryCache` 缓存。**

**③ Query DAO 接口**：**负责支撑 query 模块处理 Rocketbot 发来的查询请求，接口参数更加贴近用户请求参数**（呼应第 28/29 讲的 `MetadataQueryEsDAO`、`MetricsQueryEsDAO`、`TraceQueryEsDAO` 等）。

#### 加餐3.6 数据 TTL（p388）

**前文提到，Metrics、Trace 等（时间相关的数据）对应的 ES 索引都是按照时间进行切分的，随着时间的推移，ES 索引会越来越多。为了解决这个问题，SkyWalking 只会在 ES 中存储一段时间内的数据，`CoreModuleProvider` 会启动 `DataTTLKeeperTimer` 定时清理过期数据。**

**`DataTTLKeeperTimer` 中会启动一个后台线程，每 5 分钟执行一次清理操作**，具体执行步骤：

1. **通过 `ClusterNodesQuery` 查询到当前 OAP 集群中全部节点列表，如果当前节点为列表中第一个节点，才能继续执行后续的清理操作。这就保证不会出现多个 OAP 节点并发执行清理任务。**
2. **从 `IModelGetter` 中拿到全部 Model 对象，根据 Model 数据的 DownSampling 计算每个 Model 保留 ES 索引的范围。这里使用到了 `StorageTTL` 接口，其中会根据每个 Model 不同的 DownSampling 返回相应的 `TTLCalculator`。**

> [!info] 建议复习原书图表：第 388 页 - StorageTTL / TTLCalculator 体系
> **核心结论：不同 DownSampling 的 Model 保留期限不同（分钟级保留短、小时/天级保留长），所以要用不同的 TTLCalculator 分别计算。**

**对于一个 Model，通过 `TTLCalculator` 计算之后会得到一个时间，在该时间之前的 ES 索引将被删除。**

**删除 ES 索引的过程中的一些细节：**

1. **首先根据模板别名（也就是 `Model.name`）拿到该 Model 对应的全部 ES 索引；**
2. **根据 ES 索引的时间后缀，以及 `TTLCalculator` 计算得到的时间，确定哪些索引会被删除；**
3. **如果该 Model 对应的全部索引都要被删除，则会创建一个新索引，为后面写入数据做准备；**
4. **循环调用 `ElasticSearchClient.delete()` 方法删除索引。**

> [!warning] 细节③很关键
> **全删之后必须立刻新建一个索引**，否则该 Model 在下一个写入周期会因索引不存在而失败（虽然 ES 通常能自动创建，但那样会丢失 Template 下发的 mapping/别名）。

#### 加餐3.7 总结（p389）

> [!abstract] 本篇知识结构
> 1. **Model 与底层 ES 索引之间的映射关系**；
> 2. **`ModelInstaller` 如何在 OAP 启动时初始化 ES 索引**；
> 3. **OAP 对不同持久化数据的抽象**（`StorageData` → Metrics / Record / RegisterSource）；
> 4. **对应的 DAO 层设计**（Receiver DAO / Cache DAO / Query DAO）；
> 5. **定期删除过期数据的核心原理**（`DataTTLKeeperTimer`）。

> [!warning] 本篇定位
> 原文特别说明：**本课时重在顶层设计，不在具体实现**，后面深入分析各个模块的具体实现时会深入上述接口的实现细节。

> [!question] 自测（加餐 3）
> 1. OAP 支持哪些存储？能读取哪些外部追踪系统的数据？
> 2. 两类数据的划分依据？各用什么方式存储？Trace 属于哪类、有什么特殊性？
> 3. DownSampling 是什么？示例中一周的点数从多少降到多少？
> 4. `Model` 的六个字段各是什么？`downsampling` 的五个可选值？非时间相关数据该字段是什么？
> 5. ES 索引名由哪三部分构成？别名由哪两部分构成？
> 6. `StorageModels` 实现了哪三个接口？`IModelOverride` 用在什么场景？
> 7. `ModelInstaller.install()` 的流程？`mode=no-init` 会怎样？
> 8. `createTable()` 对时序与非时序数据的处理差异？
> 9. `TimeSeriesUtils.timeSeries()` 四种分支的除数各是多少？
> 10. `StorageData` 的 `id()` 作用？三个抽象类各是什么？
> 11. `Metrics` 的两个公共方法各做什么？举例说明不同实现的差异？
> 12. `Record` 的三个典型子类？`RegisterSource` 的三个公共字段？
> 13. `StorageBuilder` 的两个方法？与 `@Stream` 的 builder 属性什么关系？
> 14. library-client 提供哪三种 Client？各是什么？
> 15. 为什么有了 `ElasticSearchClient` 还要 DAO 层？DAO 分哪三类？
> 16. Receiver DAO 有哪五个接口？`IRegisterLockDAO` 解决什么问题？
> 17. Cache DAO 与 `IRegisterDAO` 的区别？`CacheUpdateTimer` 做什么？
> 18. `DataTTLKeeperTimer` 多久跑一次？如何避免多节点并发清理？删除的四步？

---

### 加餐 4 trace-receiver 插件番外篇——慢查询的处理（p390）

> [!abstract] 本篇主线
> 本篇补上第 26 讲 `MultiScopesSpanListener.parseExit()` 里"**对 DB 慢查询的特殊处理**"这块被省略的内容：**Database 类型 ExitSpan → 与阈值比较 → `DatabaseSlowStatement` → `DatabaseStatementDispatcher` → `TopNDatabaseStatement` → `TopNStreamProcessor` / `TopNWorker`（`LimitedSizeDataCache` 定长 TopN）→ `PersistenceTimer` 定期落盘**。

#### 加餐4.1 慢查询的判定：parseExit()（p390）

**先回顾**：在 **mysql-8.x-plugin** 插件中会**拦截 `preparedStatement.execute()` 方法创建 Database 类型的 ExitSpan，并在 `execute()` 方法调用完成之后结束 ExitSpan**。

**除了对 ExitSpan 的基本处理之外，`multiScopesSpanListener.parseExit()` 方法还会针对 Database 类型的 ExitSpan 进行特殊处理，该处理主要用于统计慢查询。这里的慢查询统计不仅是 DB 的慢查询，还包括其他常见的存储，例如 Redis、MongoDB 等等。**

**核心逻辑**：将请求存储的时间与 **`application.yml` 配置文件中指定的慢查询阈值（`slowDBAccessThreshold` 配置项）**进行比较，**超过阈值的请求会创建相应的 `DatabaseSlowStatement` 对象并记录到 `slowDatabaseAccesses` 集合中**。

```java
DatabaseSlowStatement statement = new DatabaseSlowStatement();
// 记录发生此次慢查询的 traceId
statement.setTraceId(traceId);
// 由 TraceSegment.id 以及 Span.id 构成的唯一标识
statement.setId(segmentCoreInfo.getSegmentId() + "-" + spanDecorator.getSpanId());
// 记录存储对应的 ServiceId
statement.setDatabaseServiceId(sourceBuilder.getDestServiceId());
// 此次慢查询的实际耗时
statement.setLatency(sourceBuilder.getLatency());
// 秒级时间窗口
statement.setTimeBucket(TimeBucket.getSecondTimeBucket(segmentCoreInfo.getStartTime()));
for (KeyStringValuePair tag : spanDecorator.getAllTags()) {   // 遍历 ExitSpan 携带的 Tag 信息
    if (SpanTags.DB_STATEMENT.equals(tag.getKey())) {
        // 具体执行的操作，例如，访问 DB 的话，就是 SQL 语句
        statement.setStatement(tag.getValue());
    } else if (SpanTags.DB_TYPE.equals(tag.getKey())) {
        // 在 application.yml 配置文件中配置了不同存储的慢查询阈值上限，
        // 这里会根据 dbType（其值可以为 sql、Redis、MongoDB 等）查找其阈值
        String dbType = tag.getValue();
        DBLatencyThresholdsAndWatcher thresholds = config.getDbLatencyThresholdsAndWatcher();
        int threshold = thresholds.getThreshold(dbType);
        if (sourceBuilder.getLatency() > threshold) {
            isSlowDBAccess = true;      // 判断此次请求存储的操作是否为慢查询
        }
    }
}
if (isSlowDBAccess) {                   // 将慢查询记录到 slowDatabaseAccesses 集合中
    slowDatabaseAccesses.add(statement);
}
```

**`DatabaseSlowStatement` 记录的五个核心字段：**

| 字段 | 来源 |
| --- | --- |
| `traceId` | 当前 Trace 的 TraceId |
| `id` | **`TraceSegmentId + "-" + SpanId`** |
| `databaseServiceId` | `sourceBuilder.getDestServiceId()`（存储对应的 ServiceId） |
| `latency` | `sourceBuilder.getLatency()` |
| `timeBucket` | **`TimeBucket.getSecondTimeBucket(startTime)`（秒级时间窗口）** |

> [!note] 阈值是按存储类型分别配的
> **`dbType` 的值可以为 `sql`、`Redis`、`MongoDB` 等**，通过 `DBLatencyThresholdsAndWatcher.getThreshold(dbType)` 取各自阈值——**不是一把尺子量所有存储**。

> [!note] Tag 从哪来
> `SpanTags.DB_STATEMENT`（SQL 语句原文）与 `SpanTags.DB_TYPE`（存储类型）**是 Agent 插件在 ExitSpan 上打的 Tag**，随 TraceSegment 一起上报。这也是为什么 OAP 能"看到"完整 SQL 原文。

#### 加餐4.2 TopNDatabaseStatement：只留最慢的 N 条（p391）

**在 `multiScopesSpanListener.build()` 方法中会将 `slowDatabaseAccesses` 集合中记录的全部 `DatabaseSlowStatement` 对象交给 `SourceReceiver` 处理**，这里对应的 **`SourceDispatcher` 实现是 `DatabaseStatementDispatcher`**。**`DatabaseStatementDispatcher` 会将 `DatabaseSlowStatement` 转换成 `TopNDatabaseStatement`，并交给 `TopNStreamProcessor` 进行处理。**

**继承关系**：`TopNDatabaseStatement` → 抽象类 **`TopN`** → 抽象类 **`Record`**（`Record` 的 `timeBucket` 字段对应 Document 中的 `time_bucket` 字段，呼应加餐 3）。

**抽象类 `TopN` 的四个核心字段**（**正好对应 `DatabaseSlowStatement` 中记录的慢查询核心信息**）：

```java
@Getter @Setter @Column(columnName = "statement", content = true) private String statement;
@Getter @Setter @Column(columnName = "latency") private long latency;
@Getter @Setter @Column(columnName = "trace_id") private String traceId;
@Getter @Setter @Column(columnName = "service_id") private int serviceId;
```

> [!tip] 为什么叫 TopN
> **有些场景中，超越慢查询阈值的操作可能会比较多，全部记录下来的意义不大，一般针对每个存储服务只会记录耗时最大的前几个慢查询**——正如 `TopN` 这个抽象类的名字所示。**SkyWalking 只会记录耗时最大的 N 个慢查询，`topN.compareTo()` 方法会比较 `latency` 字段，从而实现按照耗时的排序。**

**`TopNDatabaseStatement` 是 `TopN` 的唯一实现类**，其中需要注意的是 **`equals()` 方法比较的是 `serviceId`**。

**存储映射：**

| 项 | 值 |
| --- | --- |
| Index 名称前缀 | **`top_n_database_statement`**（呼应第 29 讲 `getTopNRecords()` 查的 Index 别名） |
| Document Id | **`DatabaseSlowStatement` 的 Id，即 `TraceSegmentId + SpanId` 构成** |

#### 加餐4.3 TopNWorker 与 LimitedSizeDataCache（p392）

**`TopNStreamProcessor` 为每个 TopN 类型（其实只有 `TopNDatabaseStatement`）提供的 Worker 链中只有一个 Worker —— `TopNWorker`。**

**与前文介绍的 `MetricsPersistentWorker` 以及 `RecordPersistentWorker` 类似，`TopNWorker` 也继承了 `PersistenceWorker` 抽象类**，其结构：**也是先将 `TopNDatabaseStatement` 暂存到 `DataCarrier`，然后由后台 Consumer 线程定期读取并调用 `onWork()` 方法进行处理**。

**在 `TopNWorker.onWork()` 方法中会将 `TopNDatabaseStatement` 暂存到 `LimitedSizeDataCache` 中进行排序。**

> [!warning] 原文方法名不一致
> 原文先后出现 **`onWorker()`**（p392）与 **`onWork()`**（p393），代码定义为 `onWork(TopN data)`。**按原文标注，实际以 `onWork()` 为准。**

**`LimitedSizeDataCache` 的结构：**

- **使用双队列模式，继承了 `Windows` 抽象类**——**与前文介绍的 `MergeDataCache` 类似**（呼应第 24 讲）；
- 底层的队列实现是 **`LimitedSizeDataCollection`**，其 **`data` 字段（Map 类型）中维护了每个存储服务的慢查询（即 `TopNDatabaseStatement`）列表**；
- **每个列表都是定长的（由 `limitedSize` 字段指定，默认 50）**；
- **调用 `limitedSizeDataCollection.put()` 方法写入的时候会按照 latency 从大到小排列，并只保留最多 50 个元素。**

> [!info] 建议复习原书图表：第 392 页 - LimitedSizeDataCollection 定长 TopN 列表
> **核心结论：在 `LimitedSizeDataCache` 中缓存的慢查询是"按存储服务维度"分类、排序并计算 TopN 的——每个存储服务一个定长 50 的有序列表，写入即排序、超长即淘汰。**

**`TopNWorker` 覆盖了 `PersistenceWorker` 的 `onWork()` 方法：**

```java
void onWork(TopN data) {
    limitedSizeDataCache.writing();
    try {
        limitedSizeDataCache.add(data);
    } finally {
        limitedSizeDataCache.finishWriting();
    }
}
```

#### 加餐4.4 PersistenceTimer：兜底定期刷盘（p393）

**问题背景：**

1. **在 `PersistenceWorker` 的三个实现类中，`MetricsPersistentWorker` 和 `RecordPersistentWorker` 启动的 Consumer 直接使用了继承自 `PersistenceWorker` 的 `onWork()` 方法**——**该实现只会在 DataCache 缓存的数据到达一定阈值时，才会触发 ElasticSearch 的写入。如果缓存量长时间达不到阈值，就会导致监控数据和 Trace 数据写入延迟**；
2. **而 `TopNWorker.onWork()` 实现只有写入 `LimitedSizeDataCache` 的逻辑，没有读取的逻辑。**

**解决方案**：**在各个模块初始化完成之后，会在 `coreModuleProvider.notifyAfterCompleted()` 方法中启动 `PersistenceTimer`**（**前面介绍的 GRPCServer 也是在此处启动的**，呼应加餐 2）。

**`PersistenceTimer` 中会启动一个后台线程定期（初始延迟为 1s，后续间隔为 3s）将三个 `PersistenceWorker` 实现中缓存的数据持久化到 ElasticSearch**：

```java
private void extractDataAndSave(IBatchDAO batchDAO) {
    // 三个 PersistenceWorker 实现构成的列表
    List<PersistenceWorker> persistenceWorkers = new ArrayList<>();
    persistenceWorkers.addAll(MetricsStreamProcessor.getInstance().getPersistentWorkers());
    persistenceWorkers.addAll(RecordStreamProcessor.getInstance().getPersistentWorkers());
    persistenceWorkers.addAll(TopNStreamProcessor.getInstance().getPersistentWorkers());
    persistenceWorkers.forEach(worker -> {
        // 逐个 PersistenceWorker 实现的 flushAndSwitch() 方法，
        // 其中主要是对 DataCache 队列的切换
        if (worker.flushAndSwitch()) {
            // 调用 PersistenceWorker.buildBatchCollection() 为 DataCache 中每个元素
            // 创建相应的 IndexRequest 以及 UpdateRequest 请求
            List<?> batchCollection = worker.buildBatchCollection();
            batchAllCollection.addAll(batchCollection);
        }
    });
    // 执行三个 PersistenceWorker 生成的全部 ElasticSearch 请求
    batchDAO.batchPersistence(batchAllCollection);
}
```

**`PersistenceTimer` 的调度参数：**

| 参数 | 值 |
| --- | --- |
| 初始延迟 | **1s** |
| 后续间隔 | **3s** |
| 作用对象 | `MetricsStreamProcessor` + `RecordStreamProcessor` + `TopNStreamProcessor` 三个的全部 `PersistenceWorker` |
| 最终写入 | `IBatchDAO.batchPersistence(...)`（对应 `BatchProcessEsDAO`，呼应第 24/25 讲） |

**`flushAndSwitch()` 的差异（重要）：**

| 实现 | 行为 |
| --- | --- |
| **`MetricsPersistentWorker` / `RecordPersistentWorker`** | **都继承自 `PersistenceWorker`，主要功能是切换底层 DataCache 的 current 队列**，与 `persistenceWorker.onWork()` 方法中的核心逻辑类似 |
| **`TopNWorker`（覆盖）** | **添加了执行频率的控制** |

```java
public boolean flushAndSwitch() {
    long now = System.currentTimeMillis();
    if (now - lastReportTimestamp <= reportCycle) {
        return false;                  // 默认 10min 执行一次
    }
    lastReportTimestamp = now;         // 重置 lastReportTimestamp
    return super.flushAndSwitch();     // 调用 PersistenceWorker 实现
}
```

> [!note] `TopNWorker` 为什么限频 10 分钟
> 慢查询 TopN 是**"当前最慢的若干条"这类状态型数据**，不是增量流水——**高频写入没有意义且浪费 ES**，所以即使 `PersistenceTimer` 每 3s 调一次，`TopNWorker` 也只在距上次超过 `reportCycle`（默认 10min）时才真正 flush。

**到此为止，trace-receiver-plugin 插件核心的工作原理及实现就介绍完了。**

> [!question] 自测（加餐 4）
> 1. 慢查询的 ExitSpan 由哪个插件创建？拦截的什么方法？
> 2. 慢查询统计只针对 DB 吗？还支持哪些存储？
> 3. `parseExit()` 中阈值配置项叫什么？在哪个文件？
> 4. `DatabaseSlowStatement` 记录哪五个字段？`id` 怎么构成？`timeBucket` 是什么粒度？
> 5. `DB_STATEMENT` 与 `DB_TYPE` 两个 Tag 各是什么？阈值怎么按类型取？
> 6. `DatabaseStatementDispatcher` 把什么转换成了什么？交给谁处理？
> 7. `TopN` 抽象类的四个字段？为什么叫 TopN？排序比较什么字段？
> 8. `TopNDatabaseStatement.equals()` 比较什么？Index 前缀是什么？Document Id 是什么？
> 9. `TopNWorker` 的 Worker 链里有几个 Worker？它继承谁？
> 10. `LimitedSizeDataCache` 用几个队列？`limitedSize` 默认多少？按什么排序？按什么维度分类？
> 11. `TopNWorker.onWork()` 做了什么？为什么没有读取逻辑？
> 12. 为什么需要 `PersistenceTimer`？它在哪启动？调度参数是多少？
> 13. `extractDataAndSave()` 收集哪三个 StreamProcessor 的 Worker？最终怎么写入 ES？
> 14. `TopNWorker.flushAndSwitch()` 与父类的区别？默认多久执行一次？

---

## 复习检查清单

> [!tip] 用法
> 每讲末尾已有一组"自测"小题；这里是**跨讲的综合检查清单**，用来检验是否真正把 Agent → OAP → UI 三段串成一条线。**能不看笔记答出 80% 即算掌握。**

### 一、基础工具层（第 03~07 讲）

1. Java Agent 的两种加载方式（`premain` / `agentmain`）区别？`MANIFEST.MF` 需要哪些属性？
2. `Instrumentation` 的核心 API 有哪些？`ClassFileTransformer` 的作用？
3. Attach API 怎么用 `VirtualMachine` 动态 attach？
4. Byte Buddy 的三种字节码生成方式（subclass / rebasing / redefinition）区别？
5. `ClassLoadingStrategy.Default` 的 WRAPPER / CHILD_FIRST / INJECTION 分别适用什么场景？
6. `ElementMatchers` 常用匹配器？`MethodDelegation` 的作用？
7. `@This` / `@AllArguments` / `@Origin` / `@SuperCall` / `@Morph` 各注入什么？
8. OpenTracing 的 Trace / Span / SpanContext / Baggage 分别是什么？`ChildOf` 与 `FollowsFrom` 区别？
9. JDK SPI 三要素？`ServiceLoader` 的 `LazyIterator` 惰性体现在哪？
10. Dubbo `ExtensionLoader` 相比 JDK SPI 改进了什么？
11. ES 的 Index / Document / Index Template / shard / replica / Segment / Translog 各是什么？
12. `BulkProcessor` 解决什么问题？

### 二、Agent 启动与插件（第 09~11 讲）

13. 微内核架构的核心思想？SkyWalking Agent 如何落地微内核？
14. Agent 启动流程的五个阶段（初始化配置 → 插件加载 → AgentBuilder → BootService → 完成）？
15. `AgentClassLoader` 为什么要设计成 parallel-capable？
16. `skywalking-plugin.def` 文件的作用？
17. `AbstractClassEnhancePluginDefine` 的四个核心方法（`enhanceClass` / `define` / `enhance` / `witnessClass`）？
18. `ClassMatch` 的几种匹配方式？`PluginFinder` 怎么组织插件？
19. `EnhancedInstance` 与 `_$EnhancedClassField_ws` 字段的作用？
20. `InterceptorInstanceLoader` 解决什么问题？
21. BootService 覆盖哪几类能力（网络 / 注册 / 心跳 / 字典同步 / JVM）？

### 三、Trace 模型（第 12~14 讲）

22. Trace ID 的三段式结构与 `GlobalIdGenerator`？
23. `TraceSegment` 与 Span 的关系？为什么用 Segment 而不是全局 Span 树？
24. EntrySpan / LocalSpan / ExitSpan 的语义与使用场景？
25. `StackBasedTracingSpan` 的 `stackDepth` / `currentMaxDepth` 解决什么问题（方法栈重复调用）？
26. `TracingContext` 的 `activeSpanStack` 怎么管理 Span 栈？
27. `ContextCarrier` 的 9 段结构（第 34 讲扩展为 10 段）？`ContextSnapshot` 用于什么场景？
28. `SamplingService` 的采样策略与配置？为什么"3 秒 N 条"的实现与文档描述有出入？
29. `TraceSegmentServiceClient` 与 `DataCarrier`（5×300、IF_POSSIBLE）的关系？

### 四、插件实战（第 15~18 讲）

30. Tomcat 插件如何定位增强点？`TomcatInstrumentation` 增强哪个方法？
31. `beforeMethod()` 支持的三种场景？
32. `CarrierItem` 如何实现多版本兼容？
33. `ApplicationDispatcherInstrumentation` 处理 forward / redirect 的要点？
34. Dubbo 的 10 层架构？Filter 机制？`MonitorFilter` 的作用？
35. Dubbo 插件如何在 Consumer 侧注入 `ContextCarrier`、在 Provider 侧 extract？
36. `@Trace` 注解怎么用？`apm-toolkit-trace` 提供了哪些能力？
37. 跨线程传播有哪些方式（`RunnableWrapper` 等）？
38. Logback 的 `%tid` 怎么把 TraceId 打进日志？

### 五、OAP 骨架与集群（第 19~21 讲）

39. OAP 微内核的五个角色（ModuleManager / ModuleDefine / ModuleProvider / Service / ModuleConfig）？
40. `BootstrapFlow` 的阶段顺序（prepare → start → notifyAfterCompleted）？
41. Configuration 模块如何做到"可插拔接入多种配置中心"？
42. Curator 与 `curator-x-discovery` 各解决什么问题？
43. Cluster 的 standalone 与 zookeeper 两种实现差异？

### 六、Receiver 三大件（第 22~26 讲）

44. register-receiver：服务注册的两级缓存 + `register_lock` 乐观锁如何保证 ID 全局唯一？
45. `InventoryStreamProcessor` 的 L1/L2 聚合与跨节点同步（RemoteMessage）？
46. jvm-receiver：`Source → Dispatcher → Metrics → MergeDataCache → MetricsStreamProcessor → BulkProcessor` 全链路？
47. `MergeDataCache` 的双队列设计？`MetricsAggregateWorker` / `MetricsTransWorker` / `MetricsPersistentWorker` 分工？
48. trace-receiver：`SegmentParseV2` 的 preBuild / exchange / notifyListenerToBuild 三步？
49. `SpanListener` 的五个子接口？`SegmentRecord` 存在哪个索引？
50. `RecordPersistentWorker` 与 `MetricsPersistentWorker` 的两点区别？
51. `MultiScopesSpanListener` 如何把一条调用关系变成 All / Service / Instance / Endpoint / Relation 五类指标？
52. `PxxMetrics` 的 `combine()`（降精度）与 `calculate()`（`roof` + 计数累加）算法？
53. `CPMMetrics` / `PercentMetrics` / `LongAvgMetrics` / `ThermodynamicMetrics` 的计算公式？
54. Server 端 Relation 与 Client 端 Relation 分别由哪个集合生成？
55. `ServiceMappingSpanListener` 解决什么问题？

### 七、查询与告警（第 27~30 讲）

56. GraphQL 类型系统的 6 种类型？`DataFetcher` 的调用顺序？
57. GraphQL Java Tools 相比 GraphQL Java 屏蔽了什么？Resolver 与 getter 的优先级？
58. `GraphQLQueryProvider` 三件事？`GraphQLQueryHandler` 只支持什么方法？
59. MetadataQuery / MetricQuery / TopN / Topology / Trace 五类查询各自的 ES 语句要点？
60. `getValues()`（聚合单值）与 `getLinearIntValues()`（时序，拼 Document Id + `idsQuery`）的区别？
61. 拓扑图的 nodes / calls 怎么来的？User 节点从哪来？
62. `queryBasicTraces()` 的过滤条件与字段映射？`queryTrace()` 的 Span 前序排序？
63. 告警规则 `period` / `count` / `silence-period` 的三层语义？`Window` 的滑动过程？
64. `MetaInAlarm` 三个实现？为什么 Relation 类型暂不支持告警？
65. `minutePersistentWorker` 比其他三个多哪两个 Worker？

### 八、OAL 与扩展（第 31~34 讲、加餐）

66. OAL 是什么？生成链路（Antlr4 → AnalysisResult → FreeMarker）？
67. Antlr4 的 Lexer / Parser 分工？g4 命名约定？
68. `AnalysisResult` 的 11 步填充？`DeepAnalysis` 做什么？
69. `@Entrance` / `@SourceFrom` / `@ConstOne` 如何推导出口方法调用？
70. `MetricsImplementor.ftl` 的 `id()` 生成规则？`DispatcherTemplate.ftl` 的 `do*()` 四步骨架？
71. 6.3 与 6.2 在 OAL 引擎上的四点差异？怎么看运行时生成的代码？
72. Kafka 改造上报的动机（削峰 / 扩展 / 多副本）？ISR + HW 如何折中同步与异步复制？
73. `SegmentReportStrategy` 的两个实现？为什么 `doReport()` 不指定 key 会有隐患？
74. Thread Dump 功能：标记怎么传播（Header → RuntimeContext → ContextCarrier）？为什么存储侧零改动？
75. DataCarrier 的 Buffer 三策略？`channelSize` / `bufferSize` 各决定什么？
76. Server 组件：GRPCServer / JettyServer 各处理什么？两组 Server（core + sharing-server）如何共存？
77. 存储体系：Model 与索引的映射？时序走 Template、非时序直接建索引？
78. `StorageData` 三大家族（Metrics / Record / RegisterSource）？DAO 三类（Receiver / Cache / Query）？
79. `DataTTLKeeperTimer` 的清理步骤？为什么全删后要立即新建索引？
80. 慢查询：`DatabaseSlowStatement → TopNDatabaseStatement → TopNWorker(LimitedSizeDataCache, 定长50) → PersistenceTimer(1s/3s)`？为什么 `TopNWorker.flushAndSwitch()` 限频 10min？

---

## 相关笔记

> [!note] 同主题笔记
> - [[Learning OpenTelemetry Setting Up and Operating a Modern Observability System]] —— 可观测性另一大体系，对比 OTel 的"三支柱"与 SkyWalking 的"Trace 派生指标"
> - [[OpenTracing]] —— 第 05 讲的直接前置，Trace/Span/SpanContext/Baggage 的标准定义
> - [[SkyWalking]] —— 本笔记主索引

> [!note] Agent 与字节码
> - **Java Agent** —— `premain`/`agentmain`、`Instrumentation`、`ClassFileTransformer`
> - **Byte Buddy** —— 运行时代码生成、`ElementMatchers`、`MethodDelegation`
> - **SPI** —— JDK `ServiceLoader` 与 Dubbo `ExtensionLoader`
> - **apm-toolkit-trace** —— `@Trace`、跨线程传播、日志 `%tid`

> [!note] OAP 与架构
> - **BootService** —— Agent 侧微内核的可插拔服务
> - **ModuleDefine** —— OAP 微内核的模块定义
> - **ModuleProvider** —— OAP 微内核的模块实现与生命周期（prepare/start/notifyAfterCompleted）
> - **OAL** —— Observability Analysis Language，Antlr4 + FreeMarker 生成指标类
> - **DataCarrier** —— 轻量级生产者-消费者缓冲库

> [!note] 存储与传输
> - **ElasticSearch** —— Index/Document/Index Template/分片副本/写入查询流程
> - [[gRPC]] —— Agent 上报与 OAP 节点间通信
> - [[Kafka]] —— 削峰改造：Partition/Replica/ISR/HW/LEO/Consumer Group
> - [[GraphQL]] —— query-graphql-plugin 的查询语言与 Schema/DataFetcher
> - **Antlr4** —— OAL 语法解析：Lexer/Parser/Listener
> - **FreeMarker** —— OAL 代码生成的模板引擎

> [!note] 被埋点的框架
> - **Tomcat** —— tomcat-7.x-8.x-plugin 的增强点与 forward/redirect
> - [[Dubbo]] —— 10 层架构、Filter、跨进程传播
> - [[ZooKeeper]] —— Configuration 与 Cluster 的注册中心







