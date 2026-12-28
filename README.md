# Mnemosyne

> 个人软件工程知识库 · Obsidian Vault

Mnemosyne（记忆女神）是一个基于 Obsidian 的个人技术知识库，聚焦软件工程与计算机科学。内容来自技术书籍、官方文档、技术专栏与工程文章的深度阅读与二次整理：按主题归档、按章节重组，保留代码示例、图表要点与复习检查清单，并通过 Obsidian 双链与「枢纽」页建立跨主题的知识关联。

## 整体概览

- **规模**：20 个主题目录 + 1 个枢纽目录 + 1 个图片资源目录；共 721 篇内容 Markdown 笔记（不含本 README，约 5,524 万字符）、424 张 PNG 图片（约 52 MB）。统计时间：2026-12-28。
- **内容主线**：Java 后端与 Spring 生态、计算机基础（设计模式 / 数据结构与算法）、编程语言、数据库、测试、分布式与软件架构、大数据与云原生、运维与可观测性、前端，以及 AI / LLM / Agent 工程。
- **组织方式**：
  - 每个主题目录对应一个知识领域，目录内按书籍、技术或课程拆成单篇笔记；
  - `枢纽/` 收录 90 个概念枢纽页（frontmatter `type: hub`），每个概念给出简要定义、相关笔记链接及引用次数，是跨目录检索与复习的入口；
  - `assets/` 统一存放笔记引用的截图与插图，Obsidian 已配置新附件默认保存到该目录，笔记中通过 `![[文件名.png]]` 嵌入；
  - `README.md` 为仓库总览，`LICENSE` 为 MIT 许可；`.obsidian/` 保存 vault 配置与插件设置（`workspace.json` 不纳入版本管理）。

## 目录总览

| 目录 | 笔记数 | 主题 |
| --- | ---: | --- |
| `安全` | 3 | Java 安全、OAuth 2、Shiro |
| `编程语言` | 61 | C / C++ / Go / Kotlin / Python / Rust |
| `测试` | 9 | 测试基础、TDD / BDD、单元测试、契约测试、性能测试 |
| `大数据与云原生` | 55 | Hadoop / Spark / Flink / Kafka / Redis / ELK / Docker / Kubernetes 等 |
| `工具` | 1 | Git 原理与使用 |
| `工作流` | 1 | jBPM 工作流引擎 |
| `构建工具` | 1 | Maven |
| `后端开发` | 101 | Java 核心与常用库、并发、缓存、网络、重构、Spring、持久层、接口等 |
| `计算机基础` | 110 | 设计模式、数据结构与算法 |
| `计算机网络` | 5 | HTTP 协议详解 |
| `架构` | 61 | 软件架构、微服务、DDD、分布式、系统设计、云原生 |
| `教程` | 65 | Java 生态框架与库实战教程 |
| `前端` | 36 | JavaScript 语言、框架、工程与设计模式 |
| `设计` | 1 | UI 组件设计（UX） |
| `枢纽` | 90 | 跨主题概念枢纽页 |
| `数据格式` | 1 | JSON 与 Java 数据格式处理 |
| `数据库` | 4 | MySQL、Oracle |
| `运维` | 19 | DevOps、可观测性（OpenTelemetry 等）、Nginx |
| `综合` | 12 | 面试、Java 编程题、重构、正则、敏捷与项目管理 |
| `AI` | 85 | LLM、RAG、Agent、Harness、MCP、Claude Code、SDD、AI 工程、机器学习系统、推理工程 |
| `assets` | 424 图 | 笔记引用的图片资源 |

## 各目录内容

### 安全（3 篇）

Java 应用安全专题：

- **Java Security**：Java 密码学基础、加密算法、信息摘要、数字证书与安全协议等。
- **OAuth 2**：OAuth 2 授权协议的概念、流程与实现要点。
- **Shiro**：Apache Shiro 认证与授权框架的使用与实践。

### 编程语言（61 篇）

按语言整理的语法、惯用法、并发模型与工程实践：

- **Kotlin（50 篇）**：内容量最大，覆盖 Effective Kotlin、Kotlin Cookbook、Kotlin in Action 以及《深入理解 Kotlin 协程》等专题，涉及空安全、扩展函数、作用域函数、泛型型变、DSL、协程、Flow、Channel、结构化并发等。
- **Python（6 篇）**：Python 核心技术与实战、Python 编程风格、Python 金融数据分析等。
- **C / C++**：C 语言 125 个建议、C++ 基础、编译与链接。
- **Go / Rust**：各 1 篇语言学习笔记。

### 测试（9 篇）

软件测试方法、测试驱动开发与工程实践：

- **测试基础 / Test**：等价类与边界值、测试设计、覆盖率、自动化测试、GUI 自动化、API 测试、性能测试与测试数据。
- **TDD / 单元测试**：Java XP 编程、实战型单元测试、单元测试基础。
- **BDD in Action（第 2 版）**：行为驱动开发的完整指南。
- **契约测试**：Contract Testing in Action（Pact / PactFlow / GitHub Actions）。
- **性能测试**：JMeter。
- **xUnit**：测试模式与自动化测试目标（位于 `综合/xUnit.md`）。

### 大数据与云原生（55 篇）

大数据处理栈、分布式中间件与云原生基础设施：

- **大数据计算与存储**：Hadoop（HDFS / MapReduce / YARN / 硬实战）、Hive、HBase、Spark、Flink、Storm、Flume、Sqoop、Kylin、Data Mining，以及《数据密集型应用系统设计》部分章节。
- **消息队列与分布式协调**：Kafka、RabbitMQ、ZooKeeper、Curator、ETCD、Redis。
- **数据库与搜索**：MongoDB（权威指南第 2 / 3 版、实战）、Redis 实战、Lucene、Elasticsearch、ELK / Elastic Stack。
- **云原生与微服务基础设施**：Docker、Kubernetes（权威指南、深入剖析）、gRPC、GraphQL、RPC、AKKA、Scala、Groovy、ZeroMQ、ZeroC Ice、Mule ESB、序列化等。

### 工具（1 篇）

- **Git 文档**：Git 本地仓库与对象模型（commit / tree / blob）、工作区与暂存区、历史查看、配置、重命名、分支等日常与进阶用法。

### 工作流（1 篇）

- **JBPM**：jBPM 4 工作流引擎与 jPDL 流程定义语言，包含基础、安装配置、Service API、流程控制与完整示例代码。

### 构建工具（1 篇）

- **Maven**：Maven 入门、坐标与依赖、仓库、生命周期、插件体系与复习清单。

### 后端开发（101 篇）

Java 后端知识体系的主干：

- **Java（27 篇）**：Java 基础、异常、JSP，以及 Commons Bean / CLI / Collection / Configuration / HttpClient / IO 等常用库。
- **Java 网络（22 篇）**：HttpClient / HttpCore 教程、URL 与 URLConnection、Socket 编程、NIO 等网络编程主题。
- **Spring（12 篇）**：Spring 揭秘、spring-framework-reference、Spring Boot、Spring Batch、Spring Cloud Sleuth、Cloud Native Java、Spring Cloud 微服务等。
- **Java 重构（10 篇）**：改善代码质量的 101 个方法、代码规范、Java Tips 与重构实践。
- **Java 缓存（9 篇）**：Ehcache 指南、API、配置、Server、Web Cache、集成等。
- **持久层（8 篇）**：JDBC、iBATIS、MyBatis、通用 Mapper、事务等。
- **接口（7 篇）**：JAX-WS、Apache CXF、WebService、Web API、OpenAPI、Mastering API Architecture、Release It!。
- **其它**：Java 并发（线程与并发笔记）、定时任务（Quartz）、服务器（Tomcat & Jetty）、规则引擎（Drools）、模板引擎。

### 计算机基础（110 篇）

- **设计模式（95 篇）**：围绕 25 种设计模式与面向对象设计原则，包含大量 Java 实现与变体：简单工厂、工厂方法、抽象工厂、建造者、适配器、桥接、装饰、享元、门面、代理、观察者、命令、备忘录、访问者、调停者、责任链、模板方法、策略等，并延伸到 Spring、事务、数据库等场景中的模式应用。
- **数据结构与算法（15 篇）**：算法概述、常见算法思想、业务算法、哈希表、堆、图、排序等数据结构与算法实战。

### 计算机网络（5 篇）

- **HTTP 五部分**：Web 基础、HTTP 报文结构、识别 / 认证与安全、实体 / 编码 / 国际化、内容发布与分发，系统梳理 HTTP 协议。

### 架构（61 篇）

软件架构、微服务与系统设计的综合区，内容体量大：

- **架构理论与方法**：软件架构（架构模式、特征及实践指南）、Software Architecture in Practice、Software Architecture: The Hard Parts、架构整洁之道、从 0 开始架构、企业 IT 架构转型、Solutions Architect's Handbook、The Product-Minded Engineer、遗留系统现代化、大数据日知录、Building Multi-Tenant SaaS Architectures、Building Micro-Frontends 等。
- **微服务与 DDD**：Building Microservices（第 2 版）、微服务架构设计模式、微服务设计、Monolith to Microservices、领域驱动设计（DDD）系列、企业集成模式、消息队列、Dubbo、Java 架构师成长相关笔记。
- **分布式与可观测性**：Designing Data-Intensive Applications（DDIA）、分布式架构 / 分布式计算 / 分布式系统案例、Distributed Systems Observability、云原生与 Cloud Native Patterns、Kubernetes、Docker、Serverless、Lambda architecture。
- **系统设计**：System Design Interview 及经典系统设计案例（TinyURL、Pastebin、Event-Driven、Layered、Microkernel、Microservices、Service Mesh 等）、秒杀系统。
- **其它**：Web 漏洞挖掘实战等跨领域内容。

### 教程（65 篇）

以 Java 生态为主的实战教程与技术速查，多数为单主题的独立笔记：

- **Web / REST / 微服务框架**：Spring WebService、RESTEasy、RESTX、Vert.x、Jooby、Blade、VRaptor、Wicket、Vaadin、Micronaut、Helidon、Meecrowave、Bootique、MSF4J 等。
- **依赖注入与并发异步**：CDI、Dagger 2、Guice；RxJava、LMAX Disruptor、Hystrix、RSocket、JGroups、Atomix。
- **数据与序列化**：JSON、XML、JPA、Apache POI、Jsoup、SolrJ、Images（Java 图像处理）、Apache Geode / Pulsar / SolrJ 等。
- **测试与工具库**：JUnit 5、Mockito；Lombok、AutoValue、Immutables、Dozer、Checker Framework；Gradle。
- **安全、集成与其它**：OAuth、Apache Shiro、Drools、Dubbo、gRPC、GraphQL、Feign、Hazelcast Jet、Twilio、Undertow、RMI、ASM、Cache、Log、SPI、Bean Validation（BVal）、Java EE 7、Apache CXF / Velocity 等。

### 前端（36 篇）

全部位于 `前端/JavaScript/`，以 JavaScript 语言与工程实践为主：

- **语言与进阶**：JavaScript 权威指南（第 7 版）、JavaScript The New Toys、Programming JavaScript Applications、Programming TypeScript、深入理解 ES6、高性能 JavaScript、异步和性能、重学前端、现代前端技术解析。
- **设计模式与专题**：JavaScript 设计模式、Ajax、AngularJS（含 8 个可运行示例页面）、React / ReactJS、ExtJS（8 篇）、D3、Node.js、MEAN、JavaScript 实践等。

### 设计（1 篇）

- **How to design better UI Components 3.0**：UX / UI 组件设计电子书笔记，涵盖 Figma 设置、布局与栅格系统、组件设计方法等。

### 枢纽（90 篇）

跨主题的知识索引层。每篇为 `type: hub` 的枢纽页，开头给出概念摘要，随后列出按所属领域分组的「相关笔记」及引用次数（如 `refs: 38`、`docs: 20`），方便沿着概念回溯到原始笔记。覆盖的概念包括：

- **编程语言 / JVM / Kotlin**：Kotlin、协程、挂起函数、结构化并发、有栈协程 / 无栈协程、Flow、Channel、Job、Deferred、Dispatchers、CoroutineScope、CoroutineContext、Continuation、扩展函数、内联函数、可空类型、智能转换、作用域函数、泛型型变、委托属性、data class、DSL、序列、SAM 转换、Kotlin Multiplatform 等。
- **后端与架构**：Spring Boot、依赖注入、缓存、限流、负载均衡、可观测性、序列化、HTTP、TCP、REST、RPC、MVC、JDBC、Kafka、MapReduce、Java、JavaScript 等。
- **设计模式与工程实践**：策略模式、单例模式、工厂模式、观察者模式、开闭原则、TDD、持续集成等。
- **AI / LLM / Agent**：Agent、Agent Harness、Agentic Coding、AI 编程、Claude Code、Codex、CLAUDE.md、Skills、Subagent、Hooks、MCP、A2A、提示工程、上下文工程、上下文窗口、上下文压缩、RAG、GraphRAG、向量数据库、知识图谱、微调、LoRA、QLoRA、PEFT、DPO、RLHF、量化、Transformer、BERT、注意力机制、神经网络、梯度下降、强化学习、对比学习、过拟合、思维链、工具调用、幻觉等。

### 数据格式（1 篇）

- **数据格式**：Java JSON 库（FastJson、Gson）的序列化与反序列化技巧、JSON 与 Map 转换、字段过滤、文件读写等，以及模式、处理 API 与路径相关内容。

### 数据库（4 篇）

- **MySQL**：MySQL 基础与 MySQL 实战。
- **Oracle（1）（2）**：Oracle 数据库知识整理。

### 运维（19 篇）

- **可观测性（4 篇）**：OpenTelemetry（书籍《Learning OpenTelemetry》与官方文档）、OpenTracing、SkyWalking。
- **DevOps（14 篇）**：DevOps Handbook / Accelerate 的五个部分（流动的技术实践、反馈的技术实践、持续学习与实验等）、DevOps、监控、Ansible Up and Running 等。
- **Nginx（1 篇）**：Nginx 核心知识。

### 综合（12 篇）

跨领域的通用编程与软技能：

- **Interview**：覆盖数据库、Java、并发、框架、系统设计等的高频面试知识。
- **Java Coding Problems**：第 1 版 + 第 2 版共 276 道 Java 编程题。
- **Java Tips（1）（2）**：Java 实用技巧合集。
- **重构 / 工程实践**：《重构：改善既有代码的设计（第 2 版）》、《The Pragmatic Programmer（20 周年纪念版）》、正则表达式。
- **敏捷与测试**：Kanban and Scrum、Scrum and XP from the Trenches、xUnit 测试模式。
- 另有两篇短笔记：`2026-09-20.md`、`未命名.md`。

### AI（85 篇）

仓库中增长最快的专题，覆盖从大模型原理到 Agent 工程的完整链路：

- **LLM 与 AI 基础**：《大模型技术 30 讲》、《图解大模型：生成式 AI 原理与实战》、AI Engineering（Chip Huyen）、Designing Machine Learning Systems（Chip Huyen）、Inference Engineering、Build a Large Language Model（From Scratch）、Hands-On Large Language Models、LLM Engineer's Handbook、Designing Large Language Model Applications、Machine Learning Q and AI 等。
- **RAG 与 LLM 应用**：《从零开始构建企业级 RAG 系统》、Hands-On RAG for Production、building-neo4j-powered-applications-with-llms（GraphRAG）、LangChain、Mastering LangChain、Mastering Spring AI、LLM Powered Autonomous Agents 等。
- **Agent 与设计模式**：agentic-design-patterns、AI Agents in Action、Building Agentic AI Systems、An Illustrated Guide to AI Agents、AI Agents: The Definitive Guide、AI Agents and Applications（MEAP V08 与正式版）、agentic_ai_guide 等。
- **Agent 工程 / Harness / 协议**：Anthropic Agent 工程实践合集（7 篇官方文章）、Harness Engineering 系列（Harness Engineering: Leveraging Codex、Harness Engineering Claude Code 设计指南、harness_engineering_guide、Claude Code 和 Codex 的 Harness 设计哲学）、context_engineering_guide、ai_security_guide、MCP 规范（2026-07-28 离线版）与 MCP 开发者指南、AGENTS、Using PLANS.md 等。
- **Spec-Driven 与 AI SDLC**：SDD 工程实战（OpenSpec）、Spec-Driven AI Engineering、Spec-Driven Development（Simon Martinelli）、Spec-Driven Development for Legacy Code、Spec-Driven Development: Engineering with intent（MEAP V03，Hari Krishnan）、The AI-Enabled SDLC、The AI-Native SDLC Playbook、The New SDLC with Vibe Coding、The AI SDLC Transformation Playbook（Atlassian）、Beyond Vibe Coding、AI-Assisted Programming、AI Is Forcing Us To Write Good Code 等。
- **专栏与实战子目录**：`Claude Code 工程化实践`（5 篇）、`Claude Code 企业级老项目改造实战`（3 篇）、`Claude Code 企业级全链路开发实战`（3 篇）、`从 0 开始构建 Agent Harness`（2 篇）、`OpenClaw核心原理实战`（1 篇）、`高性能计算`（CUDA 1 篇）、`机器学习`（5 篇：机器学习实战、TensorFlow、Google ML 等）、`resources`（5 篇：AGENTS、Claude Code 最佳实践、Anthropic《Building Effective AI Agents》、spec-kit SDD 文档等）。

### assets（424 张图片）

- 集中存放所有笔记引用的截图与插图，文件名形如 `Pasted image YYYYMMDDHHMMSS.png`。
- 笔记通过 Obsidian wikilink 嵌入（`![[Pasted image ....png]]`），移动目录后仍按文件名解析。
- Obsidian 的 `attachmentFolderPath` 已设为 `assets`，后续在笔记中粘贴或拖入的图片会自动保存到这里。

## 仓库配置

- `.obsidian/`：Obsidian vault 设置（外观、快捷键、核心插件、关系图谱设置、`obsidian-git` 插件及配置）。`.obsidian/workspace.json` 等本机工作区状态通过 `.gitignore` 排除。
- `README.md`：本文件，整体概览与各目录内容说明。
- `LICENSE`：MIT License。