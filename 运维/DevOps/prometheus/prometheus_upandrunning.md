---
title: "Prometheus: Up & Running — Infrastructure and Application Performance Monitoring"
source: "3271b5a7c44716f8.txt"
author: "Brian Brazil"
tags:
  - 运维/监控
  - DevOps/Prometheus
  - Prometheus/PromQL
  - Prometheus/Exporter
  - Prometheus/Alertmanager
  - Kubernetes/监控
  - 复习笔记
date: 2026-09-25
type: review-note
pages: 369
status: 精读完成
rating: 核心必复习
source_chars: 686810
---

# Prometheus: Up & Running —— 基础设施与应用性能监控

> [!abstract] 全书主线
> 一本书讲清**一个基于指标的监控系统**的全部：
> **① 什么是监控、Prometheus 的架构定位**（第 1-2 章）→ **② 怎么把指标造出来**（第 3-6 章：**插桩**、Exposition、**标签**、Grafana）→ **③ 怎么监控基础设施**（第 7-12 章：Node Exporter、**服务发现**、容器与 Kubernetes、常见 Exporter、自己写 Exporter）→ **④ 怎么查询与预计算**（第 13-17 章：**PromQL**、聚合、二元运算、函数、记录规则）→ **⑤ 怎么告警**（第 18-19 章：告警规则 + **Alertmanager**）→ **⑥ 怎么落地部署**（第 20 章：容量、联邦、分片、性能治理）。
>
> 全书真正的"隐藏主角"是 **cardinality（**基数**）**：指标类型的选择、标签的设计、记录规则的取舍、容量规划、性能问题定位，几乎每一个"坑"最后都归结到基数爆炸。抓住这一条，全书就串起来了。

> [!note] 关于页码
> 本笔记的页码取自语料中的 `<<<PAGE n>>>` 标记（PDF 页码）。它比纸书印刷页码**多 17**（即印刷 p3 = PDF p19，印刷 p17 = PDF p33）。按语料标记引用，便于回查原文。

---

## 目录概览

| 部分 | 章 | 主题 | 核心产出 |
|---|---|---|---|
| **Part I 导论** | 1 | What Is Prometheus? | 监控四件事、四类监控、**pull 架构**总览 |
| | 2 | Getting Started | 跑起来 Prometheus + Node Exporter + 告警 |
| **Part II 应用监控** | 3 | Instrumentation | **Counter** / **Gauge** / **Summary** / **Histogram** |
| | 4 | Exposition | Python/Go/Java 暴露、**Pushgateway**、文本格式 |
| | 5 | Labels | 标签模式、enum/info、何时用标签、基数 |
| | 6 | Grafana | Graph / Singlestat / Table / 模板变量 |
| **Part III 基础设施** | 7 | Node Exporter | 各 collector 指标含义与算法 |
| | 8 | Service Discovery | static/file/consul/ec2 + **relabel_configs** |
| | 9 | Containers & Kubernetes | cAdvisor、k8s SD、kube-state-metrics |
| | 10 | Common Exporters | Consul / HAProxy / Grok / Blackbox |
| | 11 | Other Systems | InfluxDB、StatsD、Graphite 对比 |
| | 12 | Writing Exporters | 自定义 collector、指标命名规范 |
| **Part IV PromQL** | 13 | Introduction | 选择器、瞬时/区间向量、offset、HTTP API |
| | 14 | Aggregation Operators | by/without、sum/topk/quantile… |
| | 15 | Binary Operators | 标量、算术、比较、向量匹配、group_left |
| | 16 | Functions | rate/irate/increase/histogram_quantile… |
| | 17 | Recording Rules | 何时用、降基数、命名 |
| **Part V 告警** | 18 | Alerting | 规则、for、标签、注解、什么是好告警 |
| | 19 | Alertmanager | 路由树、receiver、抑制、静默 |
| **Part VI 部署** | 20 | Putting It All Together | 容量、联邦、长期存储、分片、性能治理 |

## Part I 导论（Introduction）

> [!tip] 本部分定位
> 回答"监控到底是什么、Prometheus 在这个坐标系里的位置"。第 1 章全是**概念与判断力**（面试/方案评审用），第 2 章是**动手跑通最小闭环**（排障用）。复习时：第 1 章抓"四类监控的取舍表"和"Prometheus 不适合什么"，第 2 章抓 `prometheus.yml` 的四个顶层块。

---

### 第 1 章 What Is Prometheus?（p19）

> [!abstract] 本章主线
> Prometheus = **开源的、基于指标的（metrics-based）监控系统**。它"只做一件事并把它做好"：简单而强大的**数据模型** + **PromQL 查询语言**，不越界去解决指标之外的问题。
> 本章四问：**监控是什么（p20）→ 监控简史（p21）→ 监控的四个类别（p23）→ Prometheus 架构（p26）/ 它不是什么（p32）**。

**关键事实速查**：

| 项 | 值 |
|---|---|
| 起源 | 2012 年，SoundCloud 几个开发者 |
| 语言 / 许可 | 主要 **Go** 编写，**Apache 2.0** |
| 治理 | 2016 年成为 **CNCF 第二个成员**（Kubernetes 是第一个）；不由任何一家公司控制 |
| 采用度（作者 2018 年估计） | 数万个组织在生产使用 |
| 官方 client library | **Go、Python、Java/JVM、Ruby** |
| 第三方 client library | C#/.Net、Node.js、Haskell、Erlang、Rust |
| 已内置 Prometheus 插桩的软件 | **Kubernetes、Docker** |
| 性能 | 单台 Prometheus 可**每秒摄入数百万 sample** |
| 部署形态 | **单个静态链接二进制 + 一个配置文件**；全部组件可跑在容器里 |
| 压缩 | 真实数据上可达 **1.3 bytes/sample** |
| 存储建议 | 推荐 **SSD**，但不是硬性要求 |

> [!note] 核心考点：Prometheus 的三个设计支点
> 1. **数据模型**：每个时间序列不只靠名字标识，还靠**一组无序的键值对 = 标签**；PromQL 可跨任意标签聚合 → 既能按进程分析，也能按数据中心、按服务分析。
> 2. **告警与画图同一种语言**：告警规则用的就是画图用的 PromQL —— "**If you can graph it, you can alert on it**"。标签让**一条告警覆盖所有标签取值**，而不必像 Nagios 那样每台机器/每个应用各配一条。
> 3. **服务发现**：从 Kubernetes、Consul、EC2、Azure、GCE、OpenStack 自动确定"该抓谁"。

> [!tip] 生态系统态度（原文明确立场）
> 不要因为是 "unofficial / third-party" 集成就回避它。生态里有数百个应用，**Prometheus 团队不可能有时间与专业知识维护全部**，因此绝大多数集成都是第三方的，官方只提供**编写指南**来保持一致性。

#### 1.1 What Is Monitoring?（p20）

作者把"计算机系统运维监控"收敛为**四件事**（必背）：

| 目标 | 含义 | 时间尺度 |
|---|---|---|
| **Alerting** | 知道什么时候出问题，**叫人来** | 立即 |
| **Debugging** | 人来了之后**定位根因并最终解决** | 分钟~小时 |
| **Trending** | 看系统**如何被使用、如何随时间变化**；喂给设计决策与容量规划 | 天~月 |
| **Plumbing** | "拿着锤子看什么都是钉子"：监控系统本质是**数据处理管道**，顺手拿它干别的事 | — |

> [!note] 为什么会有"监控到底指什么"的争论
> 不同背景的人只认可其中一部分，导致讨论原地打转。**先说清楚你说的是四件里的哪几件**，争论就消解了。

> [!warning] 边界澄清
> Prometheus **不是**为这些场景造的：工厂温度监控、员工行为监控（谁上班刷 Facebook）、网络入侵检测。
> （脚注 2 补了一句：机器/机房温度监控其实并不少见，甚至有用户拿 Prometheus 追踪天气玩。）

#### 1.2 A Brief and Incomplete History of Monitoring（p21）

**主导格局**：仍然是 **Nagios + Graphite** 或其变体的组合。

**Nagios 系**（泛指 Icinga、Zmon、Sensu）：
- 工作方式：定期执行 **checks 脚本**，脚本返回**非零退出码**就产生告警。
- 年表：1996 年 Ethan Galstad 起步，最初是 **MS-DOS 上的 ping 程序** → 1999 年作为 **NetSaint** 首次发布 → 2002 年改名 **Nagios**。

**Graphite 系**（时间线必背）：

| 年份 | 事件 |
|---|---|
| 1994 | Tobias Oetiker 写了个 Perl 脚本 |
| 1995 | 成为 **MRTG 1.0**（Multi Router Traffic Grapher），主要靠 **SNMP** 做网络监控；也能执行脚本取指标 |
| 1997 | 部分代码改用 **C**，并创造 **RRD（Round Robin Database）** → 性能大幅提升；RRD 后来成为 Smokeping、Graphite 的基础 |
| 2005 | **collectd** 诞生 |
| 2006 | **Graphite** 起步，用 **Whisper** 存储（设计与 RRD 类似）；**Graphite 自己不采集数据**，靠 collectd/Statsd 送进来 |
| 2010 | **StatsD** 诞生 |

> [!note] 这一历史阶段的两个"遗留问题"
> 1. **画图与告警完全分离**，是不同工具干的。你当然可以写个 check 脚本去查 Graphite 再告警，但**绝大多数 check 查的是"非预期状态"，比如进程没在跑**。
> 2. **手工管理机器的思维**：服务部署在一台台机器上，由系统管理员当"宠物"精心照料。云与云原生（EC2/Docker/Kubernetes）之后，必须**当"牛群"整体管理与监控**。正如管理从手工 → Chef/Ansible → Kubernetes，监控也要从"**单机单进程的 check**"过渡到"**服务整体健康度的监控**"。

> [!info] 关于日志
> 历史上日志靠 `tail`/`grep`/`awk` 手工处理，或用 AWStats 之类每小时/每天出报表。近年日志也成为监控的重要组成（**ELK：Elasticsearch + Logstash + Kibana**）。

#### 1.3 Categories of Monitoring（p23）

**统一视角**：绝大多数监控讲的都是同一件事 —— **事件（event）**。事件的例子：收到 HTTP 请求、发出 HTTP 400 响应、进入函数、走到 if 的 else、离开函数、用户登录、写盘、从网络读数据、向内核申请更多内存。

**事件都有上下文（context）**：HTTP 请求有源/目的 IP、URL、cookie、发起用户；HTTP 响应有耗时、状态码、响应体长度；函数类事件有调用栈。

> [!note] 核心命题
> **拥有全部事件的全部上下文**对调试最理想，但这个数据量**不现实**。于是有**四种把数据量削减到可处理水平的方法**：**profiling、tracing、logging、metrics**。这张对比表是全书最重要的一张表，务必默写。

##### 1.3.1 Profiling（p23）

- 思路：不可能一直拥有全部事件的全部上下文，但**可以在有限时间窗口内拥有部分上下文**。
- 例子：**tcpdump**（按过滤器录制网络流量，必备调试工具，但不能一直开着，会撑爆磁盘）、**带 profiling 的 debug 构建**（记录每个函数调用的耗时，性能开销太大，生产中不能长期开）。
- Linux 内核：**eBPF（enhanced Berkeley Packet Filters）**，可对内核事件（文件系统操作到网络异常）做细粒度 profiling；推荐读 **Brendan Gregg** 的著作。
- 定位：**tactical debugging（战术性调试）**。若要长期用，必须先把数据量削减到"落入其他三个类别"。

##### 1.3.2 Tracing（p24）

- 思路：**不看全部事件，只取一部分**（如百分之一）经过关注函数的事件。记录调用栈中的函数，通常还记录每个函数耗时 → 看出程序时间花在哪、哪些代码路径贡献了延迟。
- 进阶形态：不做栈快照，而是**追踪并记录关注函数之下每一次函数调用的耗时**。例：每 100 个用户 HTTP 请求采样 1 个，可看到它与数据库、缓存等后端通信各花了多少时间 → 能看出 **cache hit vs cache miss** 的耗时差异。
- **分布式追踪（distributed tracing）**：给请求挂**唯一 ID**，跨进程在 RPC 中传递，同时带上"这个请求是否要被追踪"的标记；之后按 request ID 把不同进程/机器的 trace 拼回去。**调试分布式微服务架构的必备工具**。技术代表：**OpenZipkin、Jaeger**。
- 关键：**靠采样（sampling）**把数据量与插桩性能开销压住。

##### 1.3.3 Logging（p24）

- 思路：**看有限的一组事件，为其中每个事件记录部分上下文**。例：所有入站 HTTP 请求、所有出站数据库调用。
- 经验上限：**每条日志约 100 个字段**，再往上带宽与存储就成问题。
- 原文算的账（必背）：一台 **1000 req/s** 的服务器，一条日志 **100 个字段 × 每字段 10 字节** → **1 MB/s**；这对 **100 Mbit 网卡**是个不小的比例，且**一天 84 GB**。

**日志的四大类（重叠但用途/持久性/保留要求不同）**：

| 类别 | 内容 | 可靠性/保留要求 |
|---|---|---|
| **Transaction logs** | 关键业务记录（碰钱的东西、关键用户功能） | **不惜一切代价保全，可能要永久保留** |
| **Request logs** | 每个 HTTP 请求 / 每次数据库调用 | 一般不想丢，但丢一些也不是世界末日 |
| **Application logs** | 进程自身的日志：启动消息、后台维护任务 | 常被人直接读 → **正常运行时每分钟别超过几条** |
| **Debug logs** | 非常详细、生成与存储都很贵 | 只在很窄的调试场景用；**可靠性与保留要求低，甚至可能不出本机** |

> [!warning] 易错点：日志混装的"最坏世界"
> 如果把所有类型的日志一视同仁地处理，你会落到**最坏的组合**：**debug 日志的数据量 + transaction 日志的极端可靠性要求**。系统长大时必须把 debug 日志**拆分出来单独处理**。
> 代表系统：**ELK stack、Graylog**。

##### 1.3.4 Metrics（p25）

- 思路：**大体忽略上下文**，转而跟踪不同类型事件**随时间的聚合**。为把资源占用控制在合理范围，被跟踪的不同数字的数量必须有上限 —— **每进程 1 万个是合理的上界**（记住这个数）。
- 例子：收到 HTTP 请求的次数、处理请求花了多少时间、当前有多少请求在处理中。
- 上下文**不是完全不能用**：你可以为每个 URL path 建一个指标，但**每个不同 path 都算一个指标**，要顶着"一万"这个上限来算。用**用户邮箱地址**当上下文是不明智的 —— **基数无界（unbounded cardinality）**（脚注 4：邮箱还属于 PII，涉及合规与隐私问题，监控里最好避开）。

> [!note] 日志 vs 指标 —— 全书最核心的 tradeoff（必背）
> - **Metrics**：可以从进程各处收集**所有事件**的信息，但**上下文一般只有 1~2 个字段，且基数有界**。
> - **Logs**：可以收集**某一类事件**的全部信息，能跟踪**上百个字段、基数无界**，但**只能针对有限种类的事件**。
>
> 这就是 **cardinality** 对指标的限制，后面章节会反复回来讲它。

> [!abstract] Prometheus 的一句话定位
> 作为基于指标的监控系统，Prometheus 设计目标是跟踪**整体系统健康、行为与性能**，**而不是单个事件**。
> 换句话说：Prometheus 关心的是"**最近一分钟有 15 个请求，处理花了 4 秒，引发 40 次数据库调用、17 次缓存命中、2 次客户购买**"。而**单个调用的成本与代码路径**，那是 profiling 或 logging 的事。

#### 1.4 Prometheus Architecture（p26）

> [!info] 建议复习原书图表：第 27 页 - 图 1-1 Prometheus 架构
> 一句话概括：**服务发现 → 抓取（自有插桩应用 / 第三方 exporter）→ 本地存储 → 一边用 PromQL 出 dashboard，一边把告警送给 Alertmanager → Alertmanager 转成 page / email / 其他通知**。
> 核心结论：**Prometheus 是"以自己为中心"主动拉的**，Alertmanager 是**独立进程**（告警只从这里出），二者职责边界清晰。

##### 1.4.1 Client Libraries（p27）

| 要点 | 说明 |
|---|---|
| 定位 | 指标不会凭空出现，得有人加插桩。**直接插桩（direct instrumentation）**：通常**两三行代码**就能定义指标并内联埋点 |
| 官方库 | **Go、Python、Java/JVM、Ruby** |
| 第三方库 | C#/.Net、Node.js、Haskell、Erlang、Rust |
| 库替你做的事 | **线程安全、簿记、响应 HTTP 请求产出 Prometheus 文本暴露格式** |
| **内存模型（重要）** | 基于指标的监控**不跟踪单个事件**，所以**客户端库的内存占用不随事件数增长，只与指标数相关** |
| 依赖传递 | 如果你的某个库依赖自带 Prometheus 插桩，会**自动被带上来**。所以给关键库（如 RPC client）插桩，就能让所有应用都受益 |
| 开箱指标 | 视库与运行时而定，通常有 **CPU 使用率、GC 统计** |
| **开放性** | 客户端库**不限于**输出 Prometheus 文本格式；同一套 API 可产出别的格式或喂给别的插桩系统；反之也能把别的系统的指标接进 Prometheus 客户端库 |

##### 1.4.2 Exporters（p28）

- 动因：不是所有代码你都能控制或接触（例如**操作系统内核短期内不会自己输出 Prometheus 格式指标**）。
- 这类软件通常有某种可获取指标的接口：可能是**需要自定义解析的 ad hoc 格式**（很多 Linux 指标如此），也可能是**成熟标准如 SNMP**。
- **定义**：exporter 是**部署在被监控应用旁边**的软件，接收 Prometheus 请求 → 从应用取数 → 转成正确格式 → 返回给 Prometheus。**可视为一个小型一对一代理（one-to-one proxy）**，在应用的指标接口与 Prometheus 暴露格式之间做转换。
- 与直接插桩的区别：exporter 用的是另一种插桩风格 —— **custom collectors（自定义收集器）/ ConstMetric**。
  （脚注 5：`ConstMetric` 是个口语化的叫法，来自 Go 客户端库的 `MustNewConstMetric` 函数。）
- 好消息：社区够大，你要的 exporter **大概率已经存在**；缺指标可以提 PR。

##### 1.4.3 Service Discovery（p29）

- 问题：动态环境下，**一次性提供应用/exporter 列表会过期**。
- 你其实已经有机器/应用的"数据库"了：Chef 的数据库、Ansible inventory 文件、EC2 实例的 tag、Kubernetes 的 label/annotation，甚至只是 wiki 文档。
- Prometheus 集成了常见机制：**Kubernetes、EC2、Consul**；还有通用集成（**file_sd**，见 p130）给"不太走寻常路"的部署。
- **仍存在的问题**：光有机器与服务列表，**并不知道它们在你的架构里是什么角色**。例如你用 EC2 **Name tag** 表示机器上跑什么应用，而别人用 `app` tag。
- 解法：**relabelling（重打标签）** —— 配置服务发现元数据如何映射到监控 target 及其标签。

##### 1.4.4 Scraping（p29）

- 服务发现 + relabelling 给出 target 列表 → Prometheus 发 **HTTP 请求 = scrape** → 响应被解析并摄入存储。
- Prometheus **还会额外注入若干有用的指标**，例如**抓取是否成功、耗时多久**（即 `up`、`scrape_duration_seconds` 等）。
- 频率：**通常每个 target 每 10~60 秒**抓一次。

> [!note] Pull Versus Push（p30，必考）
> - Prometheus 是 **pull-based**：由它自己根据配置决定**什么时候抓、抓什么**。
> - Push-based 系统：由被监控目标自己决定是否被监控、多久上报一次。
> - 网上关于两者的激烈争论，"**类似 Vim vs EMACS**"。各有优劣，**总体上没那么重要**。
> - 但作为 Prometheus 用户要明白：**pull 已经刻进 Prometheus 的内核**，试图让它改成 push "**往好里说也是不明智的**"。

##### 1.4.5 Storage（p30）

- **本地**存储，自研数据库。
- **不做任何形式的集群** —— 分布式系统很难做可靠，不集群也让 Prometheus 更好跑。
- 存储经历过多次重构，**Prometheus 2.0 的存储是第三代**。
- 能力：每秒摄入数百万 sample → **单台 Prometheus 可监控数千台机器**；压缩算法在真实数据上 **1.3 bytes/sample**；**推荐 SSD，非必需**。

##### 1.4.6 Dashboards（p30）

- Prometheus 提供若干 HTTP API：既能取原始数据，也能执行 PromQL。
- 自带 **expression browser**（表达式浏览器）：适合 **ad hoc 查询与数据探索**，**不是通用 dashboard 系统**。
- **推荐用 Grafana** 做 dashboard：功能丰富、官方支持 Prometheus 数据源、**支持同时对接多个 Prometheus 服务器，甚至单个面板里就能跨多个 Prometheus**。

> [!info] 建议复习原书图表：第 31 页 - 图 1-2 一个 Grafana dashboard
> 核心结论：Grafana 的价值不在"画图"本身，而在**把一组相关图组织成一个 dashboard**，并且能**跨 Prometheus 实例聚合**（这是单靠 expression browser 做不到的）。

##### 1.4.7 Recording Rules and Alerts（p31）

| 机制 | 作用 |
|---|---|
| **Recording rules** | 虽然 PromQL 与存储引擎强大高效，但**每次渲染图都实时聚合数千台机器的指标会比较卡**。记录规则让 PromQL 表达式**被定期求值、结果回灌进存储引擎** |
| **Alerting rules** | **另一种记录规则**：同样定期求值 PromQL，表达式的**任何结果都变成告警**，送给 Alertmanager |

##### 1.4.8 Alert Management（p31）

- Alertmanager 接收 Prometheus 发来的告警，转成**通知**：email、Slack 等聊天应用、**PagerDuty** 这类服务。
- 它**不只**是"一对一盲目转发"：
  - **相关告警可聚合成一条通知**；
  - **节流（throttled）以减少 pager storm**；
  - **不同团队可配不同的路由与通知出口**；
  - 告警可**静默（silence）** —— 例如你已提前知道要维护。
- 脚注 7 术语：**page** = 通知 oncall 工程师、期望他立即处理；**pager storm** = 短时间内连续收到一串 page。

> [!warning] 易错点：职责边界（p32 原文加粗）
> - **Alertmanager 的职责到"发出通知"为止**；要管理人对接事故的响应流程，请用 **PagerDuty / 工单系统**。
> - **告警及其阈值在 Prometheus 里配置，不在 Alertmanager 里。**

##### 1.4.9 Long-Term Storage（p32）

- 数据只存本机 → 受本机磁盘容量限制（脚注 8：但现代机器本地能装很多数据，你可能并不需要独立的集群存储）。
- 通常只关心最近一天左右，但**长期容量规划需要更长的保留期**。
- Prometheus **不提供跨机器的集群存储**，但有 **remote read / remote write API** 让其他系统接手这个角色 —— 这些 API 允许 PromQL 查询**透明地同时跑在本地与远程数据上**。

#### 1.5 What Prometheus Is Not（p32）

> [!warning] 三条"不适合"清单（必背）
> 1. 作为**基于指标**的系统，**不适合存事件日志或单个事件**。
> 2. **不是高基数数据的好选择**（如**邮箱地址、用户名**）。
> 3. 为**运维监控**而设计，**内核调度、抓取失败**等因素带来的**小误差与竞态是常态**。Prometheus 做取舍时**宁愿给你 99.9% 正确的数据，也不愿为了完美数据而让监控挂掉**。因此：**涉及金钱或计费的应用，用 Prometheus 要谨慎。**

> [!question] 第 1 章自测
> 1. 监控的"四件事"是什么？各自的时间尺度？
> 2. profiling / tracing / logging / metrics 四者在**事件覆盖度**与**上下文字段数 + 基数**两个维度上分别是怎样的取舍？
> 3. 每进程指标的合理上限是多少？logging 每条的字段上限是多少？
> 4. MRTG → RRD → Graphite/Whisper → collectd/StatsD 的年份线？
> 5. Prometheus 为什么不做存储集群？存储第几代？压缩率多少？
> 6. pull vs push，作者对"把 Prometheus 改成 push"的态度？
> 7. 告警阈值配在 Prometheus 还是 Alertmanager？

---

### 第 2 章 Getting Started with Prometheus（p33）

> [!abstract] 本章主线
> 单机上跑通**最小完整闭环**：**Prometheus（9090）+ Node Exporter（9100）+ Alertmanager（9093）**，抓机器指标、跑 PromQL、发一封告警邮件。
> 本章的可迁移产出：**`prometheus.yml` 的四个顶层块（`global` / `rule_files` / `alerting` / `scrape_configs`）** 和 **一条 alerting rule 的最小写法**。

**环境要求**：任意较新的 Linux（裸机或 VM 均可）、命令行、浏览器；为简单起见全部假设运行在 `localhost`。
公开 demo：`http://demo.robustperception.io/`。

#### 2.1 Running Prometheus（p33）

**步骤**：

1. 从 `https://prometheus.io/download/` 下载 **Linux / arch amd64** 的最新版（书中用 **2.2.1**，文件名 `prometheus-2.2.1.linux-amd64.tar.gz`）。
2. 解压并进入目录：

```bash
hostname $ tar -xzf prometheus-*.linux-amd64.tar.gz
hostname $ cd prometheus-*.linux-amd64/
```

> 脚注 1：`*` 是 glob，为的是你用的版本可能和我不同。

> [!tip] 稳定性保证（原文方框）
> Prometheus 的**次要版本之间**的升级被设计为安全的，例如 2.0.0 → 2.0.1、2.1.0、2.3.1。但和所有软件一样，**读 changelog 是明智的**。本章任何 **2.x.x** 版本都够用。

3. 把 `prometheus.yml` 改成：

```yaml
global:
  scrape_interval: 10s
scrape_configs:
 - job_name: prometheus
   static_configs:
    - targets:
       - localhost:9090
```

> [!note] YAML（原文方框，p35）
> Prometheus 生态用 **YAML**（Yet Another Markup Language）做配置文件，因为它**对人友好、也能被工具处理**。
> **但对空白敏感** —— 例子要精确照抄，**用空格而不是 Tab**。
> 脚注 2：为什么不用 JSON？JSON 自己也有问题（对逗号挑剔），而且**不像 YAML 那样支持注释**。由于 **JSON 是 YAML 的子集**，你真想用 JSON 也行。

4. 启动（默认 TCP 端口 **9090**）：

```bash
hostname $ ./prometheus
level=info ... msg="Starting Prometheus" version="(version=2.2.1, branch=HEAD,
    revision=bc6058c81272a8d938c05e75607371284236aadc)"
level=info ... build_context="(go=go1.10, user=root@149e5b3f0829,
    date=20180314-14:15:45)"
level=info ... host_details="(Linux 4.4.0-98-generic #121-Ubuntu..."
level=info ... fd_limits="(soft=1024, hard=1048576)"
level=info ... msg="Start listening for connections" address=0.0.0.0:9090
level=info ... msg="Starting TSDB ..."
level=info ... msg="TSDB started"
level=info ... msg="Loading configuration file" filename=prometheus.yml
level=info ... msg="Server is ready to receive web requests."
```

5. 浏览器打开 `http://localhost:9090/` = **expression browser**（图 2-2）。
   - **Status → Targets** 页（图 2-3）：显示每个 target 的状态，**UP 表示最后一次抓取成功**；若失败会在 **Error** 字段显示信息。
   - `http://localhost:9090/metrics`（图 2-4）：**Prometheus 自身就是用 Prometheus 指标插桩的**；除了 Prometheus 自身指标，还有 **Go 运行时与进程**的指标。

#### 2.2 Using the Expression Browser（p37）

**用途**：跑 ad hoc 查询、开发 PromQL 表达式、调试 PromQL 与 Prometheus 内的数据。

**五个递进练习（这是理解指标类型的关键链条）**：

| # | 表达式 | 结果 / 教学点 |
|---|---|---|
| 1 | `up` | `up{instance="localhost:9090",job="prometheus"} = 1`。**`up` 是 Prometheus 抓取时自动添加的特殊指标**，`1` = 抓取成功。`instance` 标签指示被抓的 target |
| 2 | `process_resident_memory_bytes` | 约 **44 MB**。这是 **Gauge**：**当前绝对值**才是你关心的 |
| 3 | 点 Graph 看 `process_resident_memory_bytes` 随时间变化 | — |
| 4 | `prometheus_tsdb_head_samples_appended_total` | 这是 **Counter**，图是"一直向上向右"。**计数器的裸值没什么用**，你真正想知道的是**它增长多快** |
| 5 | `rate(prometheus_tsdb_head_samples_appended_total[1m])` | 得"**每秒摄入多少 sample，一分钟平均**"，约 **68/s**。 **`rate` 自动处理进程重启导致的计数器重置，以及 sample 未精确对齐的问题** |

> [!note] `job` 标签从哪来（易混点）
> `job` 标签的值来自 `prometheus.yml` 里的 `job_name`。**Prometheus 并不会魔法般地知道它抓的是个 Prometheus** 从而自动打上 `job="prometheus"` —— 这需要用户配置，是个**约定（convention）**。`job` 标签表示**应用的类型**。

> [!warning] 单位约定（p38，必背）
> 为什么用 **bytes** 而不是 MB/GB？因为"**哪个更易读**"高度依赖上下文，同一个二进制在不同环境里数值可能差好几个数量级：内部 RPC 可能几微秒，轮询一个长跑进程可能几小时甚至几天。
> **Prometheus 的约定：使用基本单位（base units），如 bytes 和 seconds，把美化（pretty printing）留给 Grafana 这类前端工具。**
> 脚注 3：这和"日期时间最好统一存 UTC、只在展示给人看时才做时区转换"是同一个道理。

> 脚注 4：这会导致**整数计数器上的 rate 返回非整数结果**，但**结果在平均意义上是正确的**（详见 p268 `rate`）。

#### 2.3 Running the Node Exporter（p42）

- 作用：在 Unix 系统上暴露**内核级与机器级**指标：CPU、内存、磁盘空间、磁盘 I/O、网络带宽，以及内核暴露的大量附加指标（从 load average 到主板温度）。
- **不做什么**：**不暴露单个进程的指标**，也**不代理其他 exporter/应用的指标**。在 Prometheus 架构里，你**直接监控应用与服务**，而不是把它们缠进机器指标里。
- Windows 用户请用 **wmi_exporter**（脚注 5）。

```bash
hostname $ tar -xzf node_exporter-*.linux-amd64.tar.gz
hostname $ cd node_exporter-*.linux-amd64/
hostname $ ./node_exporter
INFO[0000] Starting node_exporter (version=0.16.0, branch=HEAD,
    revision=d42bd70f4363dced6b77d8fc311ea57b63387e4f)
    source="node_exporter.go:82"
INFO[0000] Build context (go=go1.9.6, user=root@a67a9bc13a69,
    date=20180515-15:52:42)
    source="node_exporter.go:83"
INFO[0000] Enabled collectors:                    source="node_exporter.go:90"
INFO[0000]  - arp                                 source="node_exporter.go:97"
INFO[0000]  - bacahe                              source="node_exporter.go:97"
...
INFO[0000] Listening on :9100                      source="node_exporter.go:111"
```

浏览器访问 `http://localhost:9100/` 看 `/metrics`。

**更新 `prometheus.yml` 增加第二个 job**：

```yaml
global:
  scrape_interval: 10s
scrape_configs:
 - job_name: prometheus
   static_configs:
    - targets:
       - localhost:9090
 - job_name: node
   static_configs:
    - targets:
       - localhost:9100
```

> 脚注 6：**可以不重启**让 Prometheus 重读配置 —— 发 **SIGHUP** 信号即可。

- 重启后 Targets 页有**两个 target，都是 UP**；`up` 在 Console 里返回**两条**。

> [!note] 为什么要用 label matcher 过滤（p44）
> 随着 job 增多，**你很少会想同时看不同 job 的同一个指标**（Prometheus 和 Node Exporter 的内存占用完全不是一回事），**多余数据会让调试与排查更难**。
> 所以：`process_resident_memory_bytes{job="node"}`。其中 `job="node"` 就是 **label matcher**，用来限制返回的指标。
> 另外注意：`process_resident_memory_bytes` 里的 `process` 前缀已经暗示了它是 **Node Exporter 进程自己**的内存，**不是整台机器的**。

**最后一个例子**：

```promql
rate(node_network_receive_bytes_total[1m])
```

`node_network_receive_bytes_total` 是网卡接收字节数的 **counter**。Node Exporter **自动发现了我所有的网卡**，它们可以在 PromQL 里**作为一个组**来处理 —— **这对告警很有用，因为标签让你不必穷举每一个要告警的东西**。

#### 2.4 Alerting（p46）

**两部分**：**① 在 Prometheus 里加 alerting rules**（定义什么算告警的逻辑）→ **② Alertmanager 把 firing 告警转成通知**（email、page、聊天消息）。

> [!warning] 常见抓取错误（脚注 7）
> `connection refused` = 目标 TCP 端口没人监听，HTTP 请求被拒。
> 另一个常见错误是 **`context deadline exceeded`** = **超时**，通常是对端太慢或网络丢包。

**关键行为**：
- **Prometheus 不把失败的抓取写进应用日志** —— 抓取失败是预期内的事件，不代表 Prometheus 自身有问题。除了 Targets 页，抓取错误也能在 debug 日志里看到（用 `--log.level debug` 打开）。
- Node Exporter 停掉后，`up` 对它的值变成 **0**。
- 告警规则需要一个**只返回你想告警的结果**的 PromQL 表达式 → 用 `==` **过滤**掉值不匹配的序列：`up == 0`。
  （脚注 8：`==` 还有个 **bool 模式**不做过滤，见 p244 "bool modifier"。）

**Example 2-1 `prometheus.yml`（抓两个 target + 加载规则文件 + 对接 Alertmanager）**：

```yaml
global:
  scrape_interval: 10s
  evaluation_interval: 10s
rule_files:
 - rules.yml
alerting:
  alertmanagers:
  - static_configs:
    - targets:
       - localhost:9093
scrape_configs:
 - job_name: prometheus
   static_configs:
    - targets:
       - localhost:9090
 - job_name: node
   static_configs:
    - targets:
       - localhost:9100
```

**Example 2-2 `rules.yml`（一条告警规则）**：

```yaml
groups:
 - name: example
   rules:
   - alert: InstanceDown
     expr: up == 0
     for: 1m
```

> [!note] `for` + pending 状态机（必背）
> - `InstanceDown` 会按 **`evaluation_interval`（10s）** 被求值。
> - 若某序列**持续返回至少 1 分钟**（`for`），告警才被认为 **firing**。
> - **在满 1 分钟之前，告警处于 pending 状态。**
> - 脚注 9：**实际通常推荐 `for` 至少 5 分钟**，以降低噪音、缓解监控固有的各种竞态；这里用 1 分钟只是为了让你别等太久。
> - Alerts 页可点开告警看详情，包括它的**标签**（图 2-17）。

**Example 2-3 `alertmanager.yml`（全部告警发邮件）**：

```yaml
global:
  smtp_smarthost: 'localhost:25'
  smtp_from: 'youraddress@example.org'
route:
  receiver: example-email
receivers:
 - name: example-email
   email_configs:
    - to: 'youraddress@example.org'
```

启动（默认端口 **9093**，集群 gossip 端口 **9094**）：

```bash
hostname $ tar -xzf alertmanager-*.linux-amd64.tar.gz
hostname $ cd alertmanager-*.linux-amd64/
hostname $ ./alertmanager
level=info ... caller=main.go:174 msg="Starting Alertmanager"
    version="(version=0.15.0, branch=HEAD,
    revision=462c969d85cf1a473587754d55e4a3c4a2abc63c)"
level=info ... caller=main.go:175 build_context="(go=go1.10.3,
    user=root@bec9939eb862, date=20180622-11:58:41)"
level=info ... caller=cluster.go:155 component=cluster msg="setting advertise
    address explicitly" addr=192.168.1.13 port=9094
level=info ... caller=cluster.go:561 component=cluster msg="Waiting for
    gossip to settle..." interval=2s
level=info ... caller=main.go:311 msg="Loading configuration file"
    file=alertmanager.yml
level=info ... caller=main.go:387 msg=Listening address=:9093
level=info ... caller=cluster.go:586 component=cluster msg="gossip not settled"
    polls=0 before=0 now=1 elapsed=2.00011639s
level=info ... caller=cluster.go:578 component=cluster msg="gossip settled;
    proceeding" elapsed=10.000782554s
```

访问 `http://localhost:9093/` 看到 firing 的告警（图 2-18）；一两分钟后邮箱收到通知（图 2-19）。

> [!question] 第 2 章自测
> 1. `prometheus.yml` 的四个顶层块分别是什么？`evaluation_interval` 控制什么？
> 2. 不重启 Prometheus 让它重读配置的方法？
> 3. `up == 0` 里的 `==` 是过滤还是布尔？bool 模式在多少页讲？
> 4. `for` 与 pending 状态的关系？生产建议值？
> 5. 为什么指标要用 bytes/seconds 而不是 MB/分钟？
> 6. `rate()` 帮你处理了哪两件事？
> 7. Prometheus 默认 9090、Node Exporter 9100、Alertmanager 9093/9094 —— 分别是哪些端口？

## Part II 应用监控（Application Monitoring）

> [!tip] 本部分定位
> 只有当你能轻松拿到**自己加到应用里的指标**，Prometheus 的收益才最大化。四章分别解决：**怎么造指标（Ch3）→ 怎么把指标给出去（Ch4）→ 标签怎么用（Ch5）→ 怎么展示（Ch6）**。
> 复习优先级：**Ch3 四种指标类型 + Ch5 基数** 是全部 Prometheus 实践的地基。

---

### 第 3 章 Instrumentation（p55）

> [!abstract] 本章主线
> 用 **client library 做直接插桩（direct instrumentation）**，这是 Prometheus 收益最大的地方。官方库：**Go、Python、Java、Ruby**；本章以 **Python 3** 为例（`pip install prometheus_client`）。
> 四种核心指标类型：**Counter（p57）→ **Gauge**（p61）→ **Summary**（p64）→ **Histogram**（p66）**，然后讲**单元测试（p70）**、**插桩方法论（p71）**、**命名规范（p74）**。

#### 3.1 A Simple Program（p55）

**Example 3-1：一个同时暴露 Prometheus 指标的 Hello World**

```python
import http.server
from prometheus_client import start_http_server
class MyHandler(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.end_headers()
        self.wfile.write(b"Hello World")
if __name__ == "__main__":
    start_http_server(8000)
    server = http.server.HTTPServer(('localhost', 8001), MyHandler)
    server.serve_forever()
```

- `start_http_server(8000)` 在 **8000 端口**起一个后台线程 HTTP server，**只服务 Prometheus 指标**；应用在 **8001**。
- 浏览器访问 `http://localhost:8000/` 看指标（图 3-1）。**开箱有哪些指标因平台而异，Linux 平台通常最多**。

**Example 3-2：抓它的 `prometheus.yml`**

```yaml
global:
  scrape_interval: 10s
scrape_configs:
 - job_name: example
   static_configs:
    - targets:
      - localhost:8000
```

- 在表达式浏览器里查 `python_info`（图 3-2）能看到一条结果 —— 这是 Python 客户端库自带的**运行时信息**指标。

#### 3.2 The Counter（p57）

> [!note] 定位
> Counter 是你在插桩中**最常用**的指标类型。它跟踪**事件的数量或大小**，主要用于跟踪**某个代码路径被执行了多频繁**。

**Example 3-3：REQUESTS 统计返回了多少次 Hello World**

```python
from prometheus_client import Counter
REQUESTS = Counter('hello_worlds_total',
        'Hello Worlds requested.')
class MyHandler(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        REQUESTS.inc()
        self.send_response(200)
        self.end_headers()
        self.wfile.write(b"Hello World")
```

##### 3.2.1 Import（p58）

Python 需要先从模块 import 才能用，所以文件顶部要 `from prometheus_client import Counter`。

##### 3.2.2 Definition（p58）

| 要点 | 说明 |
|---|---|
| 必须先定义后使用 | `Counter('hello_worlds_total', 'Hello Worlds requested.')`，第二个参数是 **help string**，会出现在 `/metrics` 上帮你理解指标含义 |
| 自动注册 | 指标自动注册到客户端库的 **default registry**（脚注 1：并非所有库都能自动 —— **Java 需要额外一次函数调用**，Go 视用法可能也要显式注册） |
| **插桩与暴露解耦** | **不需要把指标对象一路传回 `start_http_server`**；只要你有个**传递依赖**自带 Prometheus 插桩，它的指标会**自动出现在你的 `/metrics` 上** |
| **名字必须唯一** | 重复注册同名指标，客户端库应报错。**避免办法：在文件级别（file level）定义指标，不要在 class / function / method 级别定义** |

##### 3.2.3 Instrumentation（p58）

`REQUESTS.inc()` 把计数器加一。**簿记（bookkeeping）与线程安全都由客户端库负责**，就这么多。

运行时指标从 0 开始，每访问一次主 URL 就 +1（脚注 2：**可能会加 2，因为浏览器还会去打 `/favicon.ico`**）。用 `rate(hello_worlds_total[1m])` 看每秒多少次请求（图 3-3）。

> [!tip] 两行代码的价值
> 这些 counter 不仅用于跟踪**错误与意外情况发生的次数**（你可能不想每次出错都告警，但知道**错误的趋势**对调试很有用），还能告诉你**哪些功能/代码路径最受欢迎**，从而优化开发投入的分配。

##### 3.2.4 Counting Exceptions（p59）

客户端库还提供常用工具方法。Python 里可以用 **`count_exceptions`**（既能作 context manager 也能作 decorator），**不必自己写 `try...except`**。

**Example 3-4：用 context manager 统计异常**

```python
import random
from prometheus_client import Counter
REQUESTS = Counter('hello_worlds_total',
        'Hello Worlds requested.')
EXCEPTIONS = Counter('hello_world_exceptions_total',
        'Exceptions serving Hello World.')
class MyHandler(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        REQUESTS.inc()
        with EXCEPTIONS.count_exceptions():
          if random.random() < 0.2:
            raise Exception
        self.send_response(200)
        self.end_headers()
        self.wfile.write(b"Hello World")
```

- `count_exceptions` **会负责把异常继续往上抛**，因此**不干扰应用逻辑**。
- 作为 decorator 用：

```python
EXCEPTIONS = Counter('hello_world_exceptions_total',
        'Exceptions serving Hello World.')
class MyHandler(http.server.BaseHTTPRequestHandler):
    @EXCEPTIONS.count_exceptions()
    def do_GET(self):
      ...
```

**异常率（通用模式，必背）**：

```promql
  rate(hello_world_exceptions_total[1m])
/
  rate(hello_worlds_total[1m])
```

> [!note] 通用手法
> **暴露两个 counter，然后在 PromQL 里 rate 并相除** —— 这是暴露**比值（ratio）**的通用方式。

> [!warning] 易错点：除以零得到 NaN
> 你会注意到**在没有任何请求的时间段里，异常率图上有空洞**。这是因为**你在除以零，浮点运算里结果是 NaN（Not a Number）**。
> **返回 0 是不正确的** —— 因为此时异常率不是 0，而是**未定义（undefined）**。

##### 3.2.5 Counting Size（p61）

- Prometheus 的值用 **64 位浮点数**，所以**不限于加 1**，可以加**任意非负数** → 可以跟踪处理的记录数、服务的字节数、以欧元计的销售额。

**Example 3-5：SALES 跟踪欧元销售额**

```python
import random
from prometheus_client import Counter
REQUESTS = Counter('hello_worlds_total',
        'Hello Worlds requested.')
SALES = Counter('hello_world_sales_euro_total',
        'Euros made serving Hello World.')
class MyHandler(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        REQUESTS.inc()
        euros = random.random()
        SALES.inc(euros)
        self.send_response(200)
        self.end_headers()
        self.wfile.write("Hello World for {} euros.".format(euros).encode())
```

查询：`rate(hello_world_sales_euro_total[1m])`，和整数计数器一样。

> [!warning] 易错点：counter 不能减（原文方框，必背）
> **试图用负数增加 counter 被视为你的编程错误，会抛出异常。**
> 原因：**PromQL 要求 counter 只增**，这样 `rate` 等函数才不会把"减少"误判成"应用重启导致计数器归零"。
> 推论（非常重要）：**不需要跨应用运行持久化 counter 状态，也不需要每次抓取后重置 counter** —— 这让**多台 Prometheus 可以同时抓同一个应用而互不影响**。

#### 3.3 The Gauge（p61）

> [!note] 定位
> Gauge 是**某个当前状态的快照**。Counter 关心"增长多快"，**Gauge 关心的是它当前的实际值**，因此**值可以上升也可以下降**。

典型例子：
- 队列中的条目数
- 缓存的内存占用
- 活跃线程数
- **最后一条记录被处理的时间**
- **最近一分钟的平均每秒请求数**³

> 脚注 3：虽然"最近一分钟平均请求数"是个 gauge，但**最好用 counter 暴露**，然后用 `rate` 在 PromQL 里把它转成 gauge 形态。

##### 3.3.1 Using Gauges（p62）

**三个主要方法**：`inc`、`dec`、`set`。`inc` / `dec` 默认改变 1，也可以传参数改变别的量（脚注 4：**与 counter 不同，gauge 可以下降，所以给 `inc` 传负数是没问题的**）。

**Example 3-6：INPROGRESS 与 LAST**

```python
import time
from prometheus_client import Gauge
INPROGRESS = Gauge('hello_worlds_inprogress',
        'Number of Hello Worlds in progress.')
LAST = Gauge('hello_world_last_time_seconds',
        'The last time a Hello World was served.')
class MyHandler(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        INPROGRESS.inc()
        self.send_response(200)
        self.end_headers()
        self.wfile.write(b"Hello World")
        LAST.set(time.time())
        INPROGRESS.dec()
```

- Gauge **可以直接用，不需要额外的函数**。
- `hello_world_last_time_seconds` 的主要用途是**检测"距上次处理请求是否过去太久"**：

```promql
time() - hello_world_last_time_seconds
```

→ 告诉你距上次请求过了多少秒。（脚注 5：**秒是时间的基本单位**，Prometheus 偏好它胜过分钟/小时/天/毫秒/微秒/纳秒。）

**Example 3-7：用工具方法写（更短，且自动处理异常）**

```python
from prometheus_client import Gauge
INPROGRESS = Gauge('hello_worlds_inprogress',
        'Number of Hello Worlds in progress.')
LAST = Gauge('hello_world_last_time_seconds',
        'The last time a Hello World was served.')
class MyHandler(http.server.BaseHTTPRequestHandler):
    @INPROGRESS.track_inprogress()
    def do_GET(self):
        self.send_response(200)
        self.end_headers()
        self.wfile.write(b"Hello World")
        LAST.set_to_current_time()
```

- `track_inprogress` 的优势：**更短，并且替你正确处理异常**。
- `set_to_current_time` 在 Python 里意义不大（因为 `time.time()` 直接返回 Unix 秒），但在别的语言客户端库里更简洁清晰。

##### 3.3.2 Metric Suffixes（p63）

> [!note] 后缀约定（必背）
> - 示例中所有 **counter 都以 `_total` 结尾**，而 **gauge 没有这个后缀** —— 这是 Prometheus 内部的约定，便于识别指标类型。
> - 除了 `_total`，**`_count`、`_sum`、`_bucket`** 也各有含义，**不应把它们用作你自己指标名的后缀**，以免混淆。
> - **强烈建议在指标名末尾带上单位**。例如处理字节数的 counter：`myapp_requests_processed_bytes_total`。

##### 3.3.3 Callbacks（p64）

- 场景：跟踪缓存的**大小或条目数**，常规做法是在每个增删元素的函数里加 `inc`/`dec`。逻辑复杂时**容易写错、难维护**。
- 客户端库提供捷径：Python 里 gauge 有 **`set_function`**，可以指定一个**在暴露时（exposition time）被调用**的函数，它必须返回一个浮点值。

**Example 3-8：用 `set_function` 让指标返回当前时间**⁶

```python
import time
from prometheus_client import Gauge
TIME = Gauge('time_seconds',
        'The current time.')
TIME.set_function(lambda: time.time())
```

> [!warning] 易错点：`set_function` 已经偏离"直接插桩"
> 它**稍微越出了直接插桩的范畴**，所以你需要**自己考虑线程安全，可能需要用互斥锁（mutex）**。
> 脚注 6：实践中其实不太需要这种指标 —— PromQL 的 `timestamp` 函数返回样本时间戳，`time` 函数返回查询求值时间。

#### 3.4 The Summary（p64）

> [!note] 定位与动机
> 想知道**应用响应请求花了多久、后端延迟是多少**，这对理解系统性能至关重要。别的插桩系统提供某种 **Timer** 指标，**Prometheus 的看法更通用**：既然 counter 可以按非 1 的值递增，你可能想跟踪的**不只是延迟，还有事件的其它属性**（例如后端延迟之外，还想跟踪响应体的大小）。

- 主要方法是 **`observe`**，传入**事件的大小**，**必须是非负值**。

**Example 3-9：LATENCY 跟踪 handler 耗时**

```python
import time
from prometheus_client import Summary
LATENCY = Summary('hello_world_latency_seconds',
        'Time for a request Hello World.')
class MyHandler(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        start = time.time()
        self.send_response(200)
        self.end_headers()
        self.wfile.write(b"Hello World")
        LATENCY.observe(time.time() - start)
```

**产出两条时间序列**：

| 序列 | 含义 | 用法 |
|---|---|---|
| `hello_world_latency_seconds_count` | **`observe` 被调用的次数** | `rate(hello_world_latency_seconds_count[1m])` = 每秒 Hello World 请求数 |
| `hello_world_latency_seconds_sum` | **传给 `observe` 的所有值之和** | `rate(hello_world_latency_seconds_sum[1m])` = 每秒花在响应请求上的时间 |

**平均延迟（过去一分钟）**：

```promql
  rate(hello_world_latency_seconds_sum[1m])
/
  rate(hello_world_latency_seconds_count[1m])
```

> [!tip] 为什么不用除以 60（原文手算示例）
> 假设过去一分钟有 3 个请求，耗时 2、4、9 秒 → count = 3，sum = 15 秒 → 平均延迟 5 秒。
> `rate` 是**每秒**而不是每分钟，所以原则上两边都要除以 60，但**它在除法里被约掉了**。

> [!warning] 易错点：单位是 seconds ≠ 精度只有秒
> 虽然按 Prometheus 约定用了 seconds 作单位，**这不意味着它只有秒级精度**。Prometheus 用 **64 位浮点值**，能处理从**天到纳秒**量级的指标。前面这个示例在作者机器上大约耗时**四分之一毫秒**。

**Example 3-10：用 `time()` decorator（更简单，且处理异常与时间倒流）**⁷

```python
from prometheus_client import Summary
LATENCY = Summary('hello_world_latency_seconds',
        'Time for a request Hello World.')
class MyHandler(http.server.BaseHTTPRequestHandler):
    @LATENCY.time()
    def do_GET(self):
        self.send_response(200)
        self.end_headers()
        self.wfile.write(b"Hello World")
```

> 脚注 7：**系统时间是可能倒流的** —— 手动在内核里设置日期，或某个守护进程在用 NTP 同步。

> [!warning] 客户端分位数（client-side quantiles）：一般不推荐
> Summary **也可以包含 quantiles**，但 **Python 客户端当前不支持客户端分位数**。一般应当避免，理由：
> 1. **不能对分位数做数学运算**（如求平均），导致**无法跨服务实例聚合**客户端分位数。
> 2. **客户端分位数在 CPU 上很贵** —— 比其他插桩**慢一百倍并不罕见**。插桩的收益通常远大于资源成本，**但分位数未必**。

#### 3.5 The Histogram（p66）

> [!note] 定位
> Summary 只给你**平均延迟**，但如果你想要**分位数**呢？分位数告诉你"**一定比例的事件，其大小低于某个值**"。例：**0.95 分位数 = 300 ms 意味着 95% 的请求耗时少于 300 ms**。
> **为什么关心分位数**：它贴合**真实终端用户体验**。若用户的浏览器向你的应用并发发 20 个请求，**决定用户可感知延迟的是其中最慢的那个** —— 这时候 95 分位正好捕捉到那个延迟。

> [!note] Quantiles and Percentiles（原文方框）
> **95 百分位 = 0.95 分位数**。由于 Prometheus 偏好基本单位，**它一律使用 quantiles**，正如**偏好 ratio 而不是 percentage**。

**Example 3-11：Histogram 与 Summary 的插桩写法完全一样**

```python
from prometheus_client import Histogram
LATENCY = Histogram('hello_world_latency_seconds',
        'Time for a request Hello World.')
class MyHandler(http.server.BaseHTTPRequestHandler):
    @LATENCY.time()
    def do_GET(self):
        self.send_response(200)
        self.end_headers()
        self.wfile.write(b"Hello World")
```

- 产出一组名为 **`hello_world_latency_seconds_bucket`** 的时间序列，它们是**一组 counter**。
- 用 `histogram_quantile` 从 buckets 算分位数：

```promql
histogram_quantile(0.95, rate(hello_world_latency_seconds_bucket[1m]))
```

> **必须套 `rate`**，因为 **bucket 的时间序列是 counter**。

##### 3.5.1 Buckets（p67）

- **默认 buckets 覆盖 1 ms 到 10 s**，意在捕捉典型 web 应用的延迟范围。
- 可以覆盖为自定义 buckets（默认值不合适，或**想为你 SLA 里提到的延迟分位数加一个显式 bucket**）。
- **为了帮你发现拼写错误，传入的 buckets 必须是有序的**：

```python
LATENCY = Histogram('hello_world_latency_seconds',
        'Time for a request Hello World.',
        buckets=[0.0001, 0.0002, 0.0005, 0.001, 0.01, 0.1])
```

线性 / 指数 buckets 可用列表推导式（没有列表推导式的语言，客户端库可能提供工具函数）：

```python
buckets=[0.1 * x for x in range(1, 10)]    # Linear
buckets=[0.1 * 2**x for x in range(1, 10)] # Exponential
```

##### 3.5.2 Cumulative Histograms（p68）

> [!note] 累积直方图（必背）
> bucket 里**不只是"落入该 bucket 的事件数"，它还包含所有更小 bucket 里的事件数**，一直累积到 **`+Inf` bucket = 事件总数**。
> 这就是 **cumulative histogram**，也是 **bucket 的标签叫 `le`（less than or equal to，小于等于）** 的原因。
> 加上"bucket 本身是 counter"这一点，**Prometheus 的直方图在两种不同意义上是累积的**。

- **为什么要累积**：如果 bucket 数量变成性能问题，可以用 Prometheus 的 **`metric_relabel_configs`**（见 p148）**丢掉一些多余的 bucket**，**同时仍然能算分位数**（示例见 Example 8-24）。
- 脚注 8：**`+Inf` bucket 是必需的，永远不要丢掉**。脚注 9：**尤其当 histogram 带标签时**（每个标签组合都会乘一遍 bucket 数）。

> [!note] 该用多少个 bucket？
> 作者推荐**大约 10 个左右**。看起来少，但 **bucket 不是免费的 —— 每个都是一条额外要存储的时间序列**。
> 根本性的认知：**像 Prometheus 这样的基于指标的系统，不会给你 100% 精确的分位数**；要那个得从**基于日志的系统**算。但 Prometheus 提供的精度**对绝大多数实际告警与调试用途足够**。

> [!abstract] 如何正确看待 buckets 与指标（p68，作者的哲学，值得背）
> **最好的心态是：它们也许不完美，但通常给你足够的信息来决定调试的下一步。**
> 例：Prometheus 显示 0.95 分位数从 300 ms 跳到 350 ms，而实际是从 305 ms 到 355 ms —— **这没那么重要**。你仍然知道**发生了一次大跳变**，而且**你调查的下一步是一样的**。

##### 3.5.3 SLAs and Quantiles（p69）

> [!warning] 一个非显而易见的陷阱（重点）
> 延迟 SLA 常表述为"**95 分位延迟最多 500 ms**"。但**你可能盯着错误数字**：
> - **精确计算 95 分位数很棘手**，要做到完美可能需要可观的算力。
> - 而**计算"耗时超过 500 ms 的请求占比"很容易 —— 只需要两个 counter**：一个是全部请求，一个是耗时 ≤ 500 ms 的请求。
>
> 所以：**在你的 histogram 里放一个 500 ms 的 bucket**，就能精确计算超 500 ms 的比例，用来判定是否满足 SLA：

```promql
  my_latency_seconds_bucket{le="0.5"}
/ ignoring(le)
  my_latency_seconds_bucket{le="+Inf"}
```

> 其余 bucket 仍然能给你 95 分位延迟的**良好估计**。

> [!warning] 分位数的数学限制（非常重要，反直觉）
> **分位数一旦算出来，就不能再对其做任何数学运算** —— 加、减、求平均在统计上都不正确。
> 这不仅影响你在 PromQL 里想做什么，也影响**你调试时如何推理一个系统**：
> **一个前端报告 0.95 分位延迟上升，而导致它的后端可能完全没上升（甚至下降了！）**
>
> 这在半夜被叫起来调试时**非常反直觉**。
> **而平均值没有这个问题，它们可以加减**（脚注 10：但**对一组平均值再求平均是不对的** —— 3 个事件均值 5、4 个事件均值 6，总体均值不是 (5+6)/2 = 5.5，而是 $(3 \times 5 + 4 \times 6)/(3+4) = 5.57$）。
>
> 例：如果前端延迟增加 20 ms 是某个后端导致的，你会在后端看到**大约 20 ms 的对应增加**；**分位数则没有这种保证**。

> [!tip] 作者的明确建议
> **调试延迟问题主要用平均值，而不是分位数。** 平均值按照你直觉的方式工作；**等你用平均值把"该怪哪个子系统"缩小范围之后，再切回分位数（如果合适）**。
> 为此 **histogram 也包含 `_sum` 和 `_count`**，和 summary 一样可以算平均延迟：

```promql
  rate(hello_world_latency_seconds_sum[1m])
/
  rate(hello_world_latency_seconds_count[1m])
```

#### 3.6 Unit Testing Instrumentation（p70）

> [!note] 核心判断
> **像对待日志的单测一样对待插桩的单测**：就像你大概不会去测一条 debug 级日志语句，你也不该去测撒在代码库里的**大多数**指标。
> 通常你只会给 **transaction 日志、有时是 request 日志**写单测（脚注 11）。同理，**只有当指标是你应用或库的关键组成部分时才值得单测** —— 例如你在写 RPC 库，那么至少要对**请求数、延迟、错误**这几个关键指标做基本测试。

**为什么不给所有指标写单测（作者经验，值得记）**：
- 没有测试的话，你用于调试的非关键指标**大约有 5% 可能是不工作的**。
- 但**要求所有指标都单测会给插桩增加摩擦** —— 结果可能不是"20 个指标里 19 个可用"，而是"只有 5 个被测过的指标"，**加一个指标也不再是加两行代码的事了**。
- **在做调试与深度性能分析时，更广的指标覆盖面总是有用的。**

**Example 3-12：Python 里单测一个 counter**

```python
import unittest
from prometheus_client import Counter, REGISTRY
FOOS = Counter('foos_total', 'The number of foo calls.')
def foo():
    FOOS.inc()
class TestFoo(unittest.TestCase):
    def test_counter_inc(self):
        before = REGISTRY.get_sample_value('foos_total')
        foo()
        after = REGISTRY.get_sample_value('foos_total')
        self.assertEqual(1, after - before)
```

- Python 客户端提供 **`get_sample_value`**：相当于**抓取一次 registry 并查找某个时间序列**。
- **你关心的是 counter 的增量，所以应比较前后值之差，而不是绝对值** —— 这样即使别的测试也导致该 counter 递增，测试仍然成立。

#### 3.7 Approaching Instrumentation（p71）

##### 3.7.1 What Should I Instrument?（p71）

插桩对象通常要么是 **service**，要么是 **library**。

**三种服务类型与各自的关键指标（必背表格）**：

| 服务类型 | 定义 / 例子 | 关键指标 | 方法论 |
|---|---|---|---|
| **Online-serving** | 有人或另一个服务**在等响应**。如 web server、数据库 | **请求速率、延迟、错误率** | **RED 方法**（Requests, Errors, Duration） |
| **Offline-serving** | **没人在等**。通常把工作批量化，管道有多个阶段、阶段间有队列。如日志处理系统 | 每个阶段：**排队的工作量、进行中的工作量、处理速度、发生的错误** | **USE 方法**（Utilisation, Saturation, Errors） |
| **Batch jobs** | 与 offline 类似，但**按固定 schedule 跑**，不是持续运行 | **运行总耗时、各阶段耗时、上次成功的时间** | 见下 |

> [!note] RED 的补充
> RED 这些指标**不只从服务端有用，从客户端也有用**：**如果客户端看到的延迟比服务端高，你可能有网络问题或客户端过载**。

> [!warning] 易错点：测延迟时不要排除失败
> **不要图省事把失败排除掉。如果只统计成功请求，你可能注意不到"大量缓慢但失败的请求"造成的高延迟。**

**USE 的三个词**（offline-serving）：
- **Utilisation**：你的服务有多满；
- **Saturation**：排队的工作量；
- **Errors**：不言自明。
- 如果用批处理，**同时对"批次"和"单个条目"都有指标会很有用**。

**Batch jobs 的特殊性**：
- 由于**不是一直在跑，抓取它们效果不好** → 用 **Pushgateway**（见 p71 的 Ch4 同名节）这类技术。
- 在作业结束时记录：**跑了多久、每个阶段多久、上次成功是什么时候**。
- **可以对"最近是否成功"加告警，从而容忍单次运行的失败**。

> [!tip] Batch Job 的幂等性（原文方框）
> **幂等性** = 做多次的效果和做一次一样。对 batch job 很有用：**处理失败作业的方式就是重试**，不必太担心单次失败。
> 实现方法：**不要传入"该处理哪些工作项"（例如"前一天的数据"），而应让 job 自己推断并从上一次中断处继续。**
> 额外好处：**可以让 job 自己重试**。例如一个每日任务可以改成一天跑几次，这样即使有瞬时失败，下一次运行也会补上 —— **告警阈值可以相应放宽，因为你需要人工介入的次数变少了**。

**Library 插桩**：
- 服务是高层的；**每个服务内部的库可以看作"mini service"**。
- 大多数是 **online-serving 子系统**（即同步函数调用），受益于**同样的 requests / latency / errors**。
- 对缓存：你既想要**缓存整体**的这些指标，也想要**缓存未命中后需要计算或向后端请求**的那些指标。

> [!note] Total and Failures，而不是 Success and Failures（原文方框，p73）
> 有了 **failures 和 total**，用除法就能轻松算出失败率。而有了 **success 和 failures** 则更麻烦（脚注 12：**不要试图用 failures 除以 successes**），因为你得**先算出 total**。
> 缓存同理：最好用 **hits + total requests**，或 **failures + total requests**。**total + hits + misses 三者都有也可以**。

其它要点：
- **任何发生错误的地方、任何你有日志的地方，都值得加指标**。你可能因为 debug 日志量大只保留几天，**但有了指标，你仍能长期了解那行日志的出现频率**。
- **线程池/工作池**应按 offline-serving 的方式插桩：**队列大小、活跃线程数、线程数上限、遇到的错误**。
- **后台维护任务**（每小时不超过几次）**本质上就是 batch job**，应有类似的指标。

##### 3.7.2 How Much Should I Instrument?（p73）

> [!note] 什么时候不用操心（作者的算术）
> 假设你的 Prometheus 能处理 **一千万个指标**（脚注 13：这**大致是 Prometheus 1.x 的性能上限**），你有 **1000 个应用实例**。
> 在每个实例上加**一个新指标**只占用 **0.01%** 的资源 —— **实际上是免费的**。所以你可以**随手手工添加单个指标**。

> [!warning] 什么时候要小心：**"工业化"的插桩**
> - **如果你自动为每个函数的耗时加指标**，那会累积得很快（**这本来就是经典的 profiling**）。
> - **如果指标按请求类型、HTTP URL 拆分**（脚注 14：Ch5 的标签让这成为可能），**所有潜在组合很容易吃掉你资源的显著一块**。
> - **Histogram 的 bucket 又会把这个再放大一轮**。
> - **一个在每个实例上基数为 100 的指标会占用 Prometheus 服务器 1% 的资源** —— 这就不那么明显划算了，**肯定不是免费的**。

> [!tip] 优化资源投入的经验法则（p74）
> 1. **常见情况：Prometheus 里最大的 10 个指标占了它一半以上的资源占用。** 想管资源，**盯住最大的 10 个指标回报最高**。
> 2. 经验值：**一个简单的服务（如缓存）总共约 100 个指标；一个复杂且插桩良好的服务约 1000 个**。

##### 3.7.3 What Should I Name My Metrics?（p74）

> [!note] 总体结构
> 指标名的整体结构一般是 **`library_name_unit_suffix`**。

**a) 字符**：
- 应以**字母**开头，后面可跟任意数量的**字母、数字、下划线**。
- 合法名正则：`[a-zA-Z_:][a-zA-Z0-9_:]*`，但有些合法值应避免：
  - **不要在插桩里用冒号（`:`）** —— 冒号**保留给用户在记录规则里使用**（见 p284 "Naming of Recording Rules"）。
  - **指标名开头的下划线保留给 Prometheus 内部使用**。

**b) snake_case**：约定用 snake case，即**每个组成部分小写、用下划线分隔**。

**c) 后缀**：`_total`、`_count`、`_sum`、`_bucket` 被 counter / summary / histogram 使用。**除了 counter 一律要有 `_total`，你应该避免把这些后缀放到自己指标名末尾**，以免混淆。

**d) 单位**：
- **优先使用无前缀的基本单位**：seconds、bytes、ratios（脚注 15：通常 **ratio 取值 0…1，percentage 取值 0…100**）。
- 原因：Prometheus 在 `time` 等函数里用秒，且这避免了 **"kilomicroseconds"（千微秒）** 这类丑东西。
- 脚注 16：**Prometheus 自己曾经同时用秒、毫秒、微秒、纳秒**。只用一种单位可以**避免"这个指标到底是秒还是毫秒"的困惑** → **务必在名字里带上单位**，例如 `mymetric_seconds_total`。
- **不是所有指标都有明显单位**，没有也不必纠结。
- **避免用 `count` 作单位**：除了会和 summary/histogram 冲突，**大多数指标本来就是某种 count，说了等于没说**。`total` 同理。

**e) 名字本体**：
- 名字应让**完全不了解该子系统的人也能大致明白含义**。递进示例：`requests` → `http_requests` → `http_requests_authenticated`。
- **相关指标尽量用相同前缀**，便于理解关系：`queue_size` / `queue_limit` 优于 `size_queue` / `limit_queue`；你甚至可以有 `items` 和 `items_limit`。
- **名字一般从左到右"由粗到细"（less → more specific）**。
- **不要把本该是标签的东西放进指标名**。做直接插桩时，**永远不要程序化地生成指标或指标名**。

> [!warning] 易错点：不要把标签名写进指标名
> **应当避免把某个指标拥有的标签的名字放进指标名里** —— 因为**当那个标签被 PromQL 聚合掉之后，这个名字就是错的**。

**f) Library 前缀**：
- 指标名实际上是**全局命名空间**，所以既要**避免库之间冲突**，也要**指示指标来自哪里**。指标名最终指向**特定库中特定文件的特定代码行**。库可以是依赖库、应用内的子系统，甚至应用的 main 函数。
- 平衡之道：提供足够的区分度，但**不必把完整的组织名和源码控制路径塞进去**。
  - 例：**Cassandra** 是成熟应用，用 `cassandra` 作 library 部分就合适。
  - 反例：作者公司内部数据库连接池库用 `db` 就不明智（数据库库和数据库连接池库都很常见，同一应用里甚至可能有好几个）→ **`robustperception_db_pool` 或 `rp_db_pool` 更好**。
- **已被占用的前缀**：`process` 库暴露进程级指标（CPU、内存），**跨客户端库标准化**，因此**不应再用这个前缀暴露额外指标**。客户端库还暴露运行时指标：**Python → `python`，JVM → `jvm`，Go → `go`**。
- 组合示例：`go_memstats_heap_inuse_bytes` —— 来自 `go_memstats` 库；`heap_inuse` 表示与正在使用的堆内存量有关；`bytes` 表示单位是字节。仅从名字你就能判断**这是 Go 当前在用多少堆内存**（脚注 17：heap 是进程动态分配的内存，`malloc` 这类函数用它做内存分配）。

> [!warning] 易错点：不要给应用的所有指标都加应用名前缀
> **不要用应用名给来自某应用的所有指标加前缀。** `process_cpu_seconds_total` **不管是哪个应用暴露的，它就是 `process_cpu_seconds_total`**。
> **区分不同应用的指标靠 target labels，不是靠指标名**（见 p139 "Target Labels"）。

> [!question] 第 3 章自测
> 1. 四种指标类型各自解决什么问题？Counter 的 `_total`、Gauge 无后缀、Summary/Histogram 的 `_count`/`_sum`/`_bucket` 分别是啥？
> 2. 为什么 counter 不能减少？这带来哪两个好处？
> 3. 为什么"异常率"在没有请求时是 NaN 而不是 0？
> 4. 算平均延迟的通用表达式是什么？为什么不用除以 60？
> 5. Prometheus histogram 在"哪两种意义上"是累积的？`le` 是什么意思？
> 6. 为什么调试延迟问题应该用平均值而不是分位数？
> 7. SLA "95 分位 ≤ 500 ms" 应该用什么方式精确判定？
> 8. RED 与 USE 分别对应哪类服务、各是哪三个词？
> 9. 单测 counter 时为什么比较前后差值而不是绝对值？
> 10. 指标名结构 `library_name_unit_suffix` 的六个组成部分各有什么规则？冒号和下划线开头为什么禁用？

### 第 4 章 Exposition（p77）

> [!abstract] 本章主线
> 插桩造出来的指标必须**送到监控系统里**，这个过程叫 **exposition（暴露）**。
> 方式：**HTTP**，通常在 **`/metrics` 路径**，由**客户端库**处理请求；Prometheus 用**人类可读的文本格式**，所以你也可以手工产出（推荐用库，它会把转义这类细节做对）。
> 暴露通常在 **main 函数或另一个顶层函数**里做，**每个应用只需配置一次**。

> [!note] 插桩与暴露的解耦设计（p77-78，重要）
> - 指标定义时通常注册到 **default registry**。若你的某个依赖库自带 Prometheus 插桩，指标就在 default registry 里，**你无需做任何事就能获得额外插桩**。
> - 有人偏好从 main 函数一路显式传 registry 下去 —— 那要求**从 main 到插桩之间的每个库都意识到插桩的存在**，等于假定**依赖链上每个库都关心插桩并且认同你选的插桩库**。
> - 这个设计允许**只插桩、完全不暴露**：此时除了付出（很小的）插桩资源成本，**对你的应用没有任何影响**。
> - 因此**写库的人可以为自己的用户加 Prometheus 插桩，而不需要那些不做监控的用户付出额外努力**。为支持这一点，**客户端库的插桩部分会尽量最小化自己的依赖**。

#### 4.1 Python（p78）

`start_http_server(8000)` 起一个**后台线程**的 HTTP server，**只服务 Prometheus 指标**。方便快速起步，但你很可能已经有现成的 HTTP server 想复用。

##### 4.1.1 WSGI（p78）

**WSGI（Web Server Gateway Interface）** 是 Python 的 web 应用标准。Python 客户端提供 WSGI app。Example 4-1 中，`my_app` 在 `/metrics` 被请求时**委托给 `metrics_app`**，否则走自己的逻辑。**通过串联 WSGI 应用，你可以加入认证之类的中间件 —— 客户端库开箱不提供这些**。

**Example 4-1：用 WSGI 暴露**

```python
from prometheus_client import make_wsgi_app
from wsgiref.simple_server import make_server
metrics_app = make_wsgi_app()
def my_app(environ, start_fn):
    if environ['PATH_INFO'] == '/metrics':
        return metrics_app(environ, start_fn)
    start_fn('200 OK', [])
    return [b'Hello World']
if __name__ == '__main__':
    httpd = make_server('', 8000, my_app)
    httpd.serve_forever()
```

> [!tip] "必须是 `/metrics` 吗？"（p79 原文方框）
> `/metrics` 只是**约定**，你可以放到别的地方（比如 `/metrics` 已被占用，或你想把管理端点都放到 `/admin/` 前缀下）。**即使在别的路径上，习惯上仍称之为你的 `/metrics`。**

##### 4.1.2 Twisted（p79）

Twisted 是 Python 的**事件驱动网络引擎**，支持 WSGI，因此可以插 `make_wsgi_app`。

**Example 4-2：用 Twisted 暴露**

```python
from prometheus_client import make_wsgi_app
from twisted.web.server import Site
from twisted.web.wsgi import WSGIResource
from twisted.web.resource import Resource
from twisted.internet import reactor
metrics_resource = WSGIResource(
        reactor, reactor.getThreadPool(), make_wsgi_app())
class HelloWorld(Resource):
      isLeaf = False
      def render_GET(self, request):
          return b"Hello World"
root = HelloWorld()
root.putChild(b'metrics', metrics_resource)
reactor.listenTCP(8000, Site(root))
reactor.run()
```

##### 4.1.3 Multiprocess with Gunicorn（p80）

> [!warning] 问题背景（必背）
> **Prometheus 假定被监控的应用是长生命周期、多线程的。** 但对 **CPython**¹ 这类运行时会失效 —— **GIL（Global Interpreter Lock）使 CPython 实际上被限制在一个处理器核上**。为绕过这点，**有些人用 Gunicorn 把负载摊到多个进程**。
>
> 若按通常方式用 Python 客户端库，**每个 worker 会各跟踪各的指标**。Prometheus 每次抓取会**随机只拿到某一个 worker 的指标** —— 这**只是一部分信息，而且会出现"counter 看起来在倒退"之类的问题**。worker 也可能**相对短命**。
>
> 脚注 1：**CPython 是标准 Python 实现的正式名称**，别和 Cython（用来写 Python 的 C 扩展）搞混。

**方案**：**每个 worker 各跟踪各的指标，在暴露时把所有 worker 的指标合并**，提供**多线程应用应有的语义**。
**限制**：**`process_` 指标与 custom collectors 不会被暴露，且 Pushgateway 不能用**（脚注 2：Pushgateway 本来就不适合这个场景，所以实践中不算问题）。

**Example 4-3：Gunicorn `config.py` 处理 worker 退出**³

```python
from prometheus_client import multiprocess
def child_exit(server, worker):
    multiprocess.mark_process_dead(worker.pid)
```

> 脚注 3：`child_exit` 是 **Gunicorn 19.7（2017 年 3 月发布）** 加入的。

**Example 4-4：Gunicorn 应用 `app.py`**

```python
from prometheus_client import multiprocess, make_wsgi_app, CollectorRegistry
from prometheus_client import Counter, Gauge
REQUESTS = Counter("http_requests_total", "HTTP requests")
IN_PROGRESS = Gauge("http_requests_inprogress", "Inprogress HTTP requests",
        multiprocess_mode='livesum')
@IN_PROGRESS.track_inprogress()
def app(environ, start_fn):
    REQUESTS.inc()
    if environ['PATH_INFO'] == '/metrics':
        registry = CollectorRegistry()
        multiprocess.MultiProcessCollector(registry)
        metrics_app = make_wsgi_app(registry)
        return metrics_app(environ, start_fn)
    start_fn('200 OK', [])
    return [b'Hello World']
```

- **必须创建一个只含 `MultiProcessCollector` 的自定义 registry**，否则会**同时包含多进程指标和本地 default registry 的指标**。
- **Counter / Summary / Histogram 正常工作**。**Gauge 需要额外的 `multiprocess_mode` 配置**：

| `multiprocess_mode` | 行为 | 适用场景 |
|---|---|---|
| **`all`**（默认） | 返回**每个进程**的时间序列，**不论生死**。序列靠 **`pid` 标签**区分，你可以在 PromQL 里随意聚合 | 想自己聚合 |
| **`liveall`** | 返回**每个存活进程**的时间序列 | — |
| **`livesum`** | 返回**单个时间序列 = 各存活进程值之和**。用于**进行中的请求数、跨进程的资源占用**等。**进程可能以非零值中止，所以排除死进程** | in-progress、资源占用 |
| **`max`** | 返回**单个时间序列 = 各（存活或已死）进程的最大值**。用于跟踪**"某事最后一次发生的时间"**（如请求被处理的时间），**因为那可能发生在现在已死的进程里** | 最后发生时间 |
| **`min`** | 返回**单个时间序列 = 各（存活或已死）进程的最小值** | — |

**Example 4-5：启动前准备环境**

```bash
hostname $ export prometheus_multiproc_dir=$PWD/multiproc
hostname $ rm -rf $prometheus_multiproc_dir
hostname $ mkdir -p $prometheus_multiproc_dir
hostname $ gunicorn -w 2 -c config.py app:app
[2018-01-07 19:05:30 +0000] [9634] [INFO] Starting gunicorn 19.7.1
[2018-01-07 19:05:30 +0000] [9634] [INFO] Listening at: http://127.0.0.1:8000 (9634)
[2018-01-07 19:05:30 +0000] [9634] [INFO] Using worker: sync
[2018-01-07 19:05:30 +0000] [9639] [INFO] Booting worker with pid: 9639
[2018-01-07 19:05:30 +0000] [9640] [INFO] Booting worker with pid: 9640
```

- 必须设置环境变量 **`prometheus_multiproc_dir`**，指向一个**空目录**供客户端库跟踪指标。
- **启动应用前应先清空该目录**，以处理插桩可能发生变化的情况。
- 查看 `/metrics` 时你会看到**定义的两个指标**，但 **`python_info` 和 `process_` 指标不会出现**。

> [!note] Multiprocess Mode 底层原理（p82，值得理解）
> - 客户端库性能至关重要 → **排除了"工作进程发 UDP 包或任何用网络"的设计**（系统调用开销太大）。
> - 目标是**大约和正常插桩一样快** → 需要**像本地进程内存那么快、又能被别的进程访问**的东西。
> - 采用的方案是 **mmap**：**每个进程有自己的一组 mmap 文件来跟踪自己的指标**；**暴露时读取所有文件并合并**。
> - **插桩写文件与暴露读文件之间不加锁**；为保证隔离，**指标值在内存中对齐**，**新增时间序列时用两阶段写入**。
> - **Counter（含 summary 与 histogram）不能倒退，所以 worker 退出后 counter 相关文件会被保留**。Gauge 是否保留取决于怎么用 → **可以逐个 gauge 配置**（见上表）。

> [!warning] 多进程模式的性能陷阱（p83 原文方框）
> - **每个进程会创建若干文件，暴露时必须全部读取**。若你的 worker **频繁启停，几千个文件时暴露会变慢**。
> - **删除单个文件是不安全的** —— 那可能导致 counter 错误地倒退。
> - 解决方向：**减少 churn**（例如**提高或取消 worker 处理多少请求后退出的限制**⁴，Gunicorn 的 `--max-requests` 就是一例），**或定期重启应用并清空文件**。
>
> 脚注 4：Gunicorn 的 `--max-requests` 就是这种限制的一个例子。
>
> 这些步骤针对 Gunicorn，**同样适用于其他 Python 多进程方案**（如 `multiprocessing` 模块）。

#### 4.2 Go（p83）

Go 里 `http.Handler` 是提供 HTTP handler 的标准接口，**`promhttp.Handler`** 为 Go 客户端库提供了该接口。

**Example 4-6：Go 的插桩 + 暴露**

```go
package main
import (
  "log"
  "net/http"
  "github.com/prometheus/client_golang/prometheus"
  "github.com/prometheus/client_golang/prometheus/promauto"
  "github.com/prometheus/client_golang/prometheus/promhttp"
)
var (
  requests = promauto.NewCounter(
    prometheus.CounterOpts{
      Name: "hello_worlds_total",
      Help: "Hello Worlds requested.",
    })
)
func handler(w http.ResponseWriter, r *http.Request) {
  requests.Inc()
  w.Write([]byte("Hello World"))
}
func main() {
  http.HandleFunc("/", handler)
  http.Handle("/metrics", promhttp.Handler())
  log.Fatal(http.ListenAndServe(":8000", nil))
}
```

```bash
hostname $ go get -d -u github.com/prometheus/client_golang/prometheus
hostname $ go run example.go
```

- **`promauto`** 会自动把指标注册到 **default registry**。
- 若不想自动注册，可用 `prometheus.NewCounter`，然后在 `init` 函数里 `MustRegister`：

```go
func init() {
  prometheus.MustRegister(requests)
}
```

> [!warning] 为什么推荐 promauto
> 手动注册"**比较脆弱**" —— **很容易创建并使用了一个指标，却忘了调用 `MustRegister`**。

#### 4.3 Java（p84）

> [!note] Java 客户端库也叫 **simpleclient**。它取代了最初的客户端（后者是在当前"如何写客户端库"的大量实践与指南确立之前开发的）。**任何运行在 JVM 上的语言的插桩都应使用 Java 客户端。**

##### 4.3.1 HTTPServer（p84）

**Example 4-7：Java 的插桩 + 暴露**

```java
import io.prometheus.client.Counter;
import io.prometheus.client.hotspot.DefaultExports;
import io.prometheus.client.exporter.HTTPServer;
public class Example {
  private static final Counter myCounter = Counter.build()
      .name("my_counter_total")
      .help("An example counter.").register();
  public static void main(String[] args) throws Exception {
    DefaultExports.initialize();
    HTTPServer server = new HTTPServer(8000);
    while (true) {
      myCounter.inc();
      Thread.sleep(1000);
    }
  }
}
```

- **Java 指标一般应作为类的 static 字段**，这样**只被注册一次**。
- **`DefaultExports.initialize()`** 是**让各种 `process` 与 `jvm` 指标工作所必需的**；一般应在所有 Java 应用里调用一次（比如在 main 函数里）。**它是幂等且线程安全的，所以多次调用无害。**

**Example 4-8：Maven 依赖**

```xml
  <dependencies>
    <dependency>
      <groupId>io.prometheus</groupId>
      <artifactId>simpleclient</artifactId>
      <version>0.3.0</version>
    </dependency>
    <dependency>
      <groupId>io.prometheus</groupId>
      <artifactId>simpleclient_hotspot</artifactId>
      <version>0.3.0</version>
    </dependency>
    <dependency>
      <groupId>io.prometheus</groupId>
      <artifactId>simpleclient_httpserver</artifactId>
      <version>0.3.0</version>
    </dependency>
  </dependencies>
```

##### 4.3.2 Servlet（p85）

许多 Java/JVM 框架支持在其 HTTP server 与中间件里使用 `HttpServlet` 的子类。**Jetty** 就是这样一个 server。

**Example 4-9：用 `MetricsServlet` + Jetty 暴露**

```java
import io.prometheus.client.Counter;
import io.prometheus.client.exporter.MetricsServlet;
import io.prometheus.client.hotspot.DefaultExports;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.servlet.ServletException;
import org.eclipse.jetty.server.Server;
import org.eclipse.jetty.servlet.ServletContextHandler;
import org.eclipse.jetty.servlet.ServletHolder;
import java.io.IOException;
public class Example {
  static class ExampleServlet extends HttpServlet {
    private static final Counter requests = Counter.build()
        .name("hello_worlds_total")
        .help("Hello Worlds requested.").register();
    @Override
    protected void doGet(final HttpServletRequest req,
        final HttpServletResponse resp)
        throws ServletException, IOException {
      requests.inc();
      resp.getWriter().println("Hello World");
    }
  }
  public static void main(String[] args) throws Exception {
      DefaultExports.initialize();
      Server server = new Server(8000);
      ServletContextHandler context = new ServletContextHandler();
      context.setContextPath("/");
      server.setHandler(context);
      context.addServlet(new ServletHolder(new ExampleServlet()), "/");
      context.addServlet(new ServletHolder(new MetricsServlet()), "/metrics");
      server.start();
      server.join();
  }
}
```

**Example 4-10：Maven 依赖**

```xml
  <dependencies>
    <dependency>
      <groupId>io.prometheus</groupId>
      <artifactId>simpleclient</artifactId>
      <version>0.3.0</version>
    </dependency>
    <dependency>
      <groupId>io.prometheus</groupId>
      <artifactId>simpleclient_hotspot</artifactId>
      <version>0.3.0</version>
    </dependency>
    <dependency>
      <groupId>io.prometheus</groupId>
      <artifactId>simpleclient_servlet</artifactId>
      <version>0.3.0</version>
    </dependency>
    <dependency>
      <groupId>org.eclipse.jetty</groupId>
      <artifactId>jetty-servlet</artifactId>
      <version>8.2.0.v20160908</version>
    </dependency>
  </dependencies>
```

#### 4.4 Pushgateway（p87）

> [!abstract] 定位
> **Batch job 通常按小时/天定时运行：启动、干活、退出。由于不是持续运行，Prometheus 没法抓它们**⁵。
> **Pushgateway 是服务级（service-level）batch job 的指标缓存**：它**只记住每个 batch job 最后一次 push**。用法：**batch job 在退出前把指标 push 进去**；**Prometheus 从 Pushgateway 抓取**这些指标，然后你就能告警和画图。**通常把 Pushgateway 跑在 Prometheus 旁边。**
>
> 脚注 5：**运行超过几分钟的 batch job，其实也可以考虑用普通 HTTP 抓取**，这有助于调试性能问题。
> 脚注 6：非正式场合你可能看到它被记作 **pgw**。

> [!info] 建议复习原书图表：第 87 页 - 图 4-1 Pushgateway 架构
> 核心结论：**batch job → push → Pushgateway（缓存最后一次 push）→ Prometheus 抓取**。它是"**指标缓存**"而不是"时间序列数据库"，**中间没有历史**。

**什么算"服务级 batch job"**（判断标准，必背）：
- **没有合适的 instance 标签可以套在它身上** —— 它作用于**你的某个服务的整体**，而不是天生绑定在某台机器或某个进程实例上⁷。
- 判断问句：**"如果你并不特别关心这个 batch job 在哪跑，只关心它有没有发生（哪怕它现在恰好是通过 cron 跑在某台机器上），那它就是服务级 batch job。"**
- 例子：**每个数据中心跑一次的"检查坏机器"任务**，或**跨整个服务做垃圾回收的任务**。
- 脚注 7：**像数据库备份这种与机器生命周期绑定的 batch job，用 node exporter 的 textfile collector 更合适**（见 p122 "Textfile Collector"）。

> [!warning] 三大滥用警告（p87-88，必背）
> 1. **Pushgateway 不是把 Prometheus 从 pull 改成 push 的手段。** 例如**在一次 Prometheus 抓取与下一次之间发生了多次 push，Pushgateway 只会返回该 batch job 最后一次 push**（详见 p342 "Networks and Authentication"）。
> 2. **必须设置 `honor_labels: true`**（见 Example 4-11）。因为你 push 给 Pushgateway 的指标**不应该有 instance 标签**，你**不希望 Pushgateway 自己的 instance target 标签最终跑到这些指标上**。
>    脚注 8：**Pushgateway 会显式地为没有 instance 标签的指标导出空的 instance 标签**；配合 `honor_labels: true`，结果是 **Prometheus 不会给这些指标加 instance 标签**。**通常"空标签"与"缺失标签"在 Prometheus 里是同一回事，但这是那个例外。**
> 3. **push 上去的 group 会永远留在 Pushgateway 里**（见下文 grouping key）。

**Example 4-11：抓本地 Pushgateway 的 `prometheus.yml`**

```yaml
scrape_configs:
 - job_name: pushgateway
   honor_labels: true
   static_configs:
    - targets:
      - localhost:9091
```

- Pushgateway 是个 exporter，**默认跑在 9091 端口**。`honor_labels` 详见 p151 "Label Clashes and honor_labels"。

**三种写入方式**（Python 里是 `push_to_gateway` / `pushadd_to_gateway` / `delete_from_gateway`）：

| 方式 | 语义 | 底层 HTTP 方法 |
|---|---|---|
| **push** | **该 job 的所有已有指标被移除，再加入被 push 的指标** | **PUT** |
| **pushadd** | 被 push 的指标**覆盖同名的已有指标**；**之前存在的、名字不同的指标保持不变** | **POST** |
| **delete** | 该 job 的指标被移除 | **DELETE** |

**Example 4-12：给 batch job 插桩并 push 到 Pushgateway**⁹

```python
from prometheus_client import CollectorRegistry, Gauge, pushadd_to_gateway
registry = CollectorRegistry()
duration = Gauge('my_job_duration_seconds',
        'Duration of my batch job in seconds', registry=registry)
try:
    with duration.time():
        # Your code here.
        pass
    # This only runs if there wasn't an exception.
    g = Gauge('my_job_last_success_seconds',
            'Last time my batch job successfully finished', registry=registry)
    g.set_to_current_time()
finally:
    pushadd_to_gateway('localhost:9091', job='batch', registry=registry)
```

- 创建一个**自定义 registry**，这样**只有你挑的特定指标被 push**。
- **batch job 的耗时总是被 push**；**只有在 job 成功时，才 push 它结束的时间**。
- 由于用的是 `pushadd_to_gateway`：**`my_job_duration_seconds` 的值总会被替换**；而 **`my_job_last_success_seconds` 只有在没有异常时才会被替换**（它是先加入 registry 再 push 的）。
- 脚注 9：**就像 summary 和 histogram 一样，gauge 也有 `time()` decorator 和 context manager**，它**只用于 batch job**。

> [!info] 建议复习原书图表：第 90 页 - 图 4-2 Pushgateway 状态页
> 核心结论：状态页上你会看到一个额外指标 **`push_time_seconds`** —— 因为 **Prometheus 总是用它抓取的时刻作为 Pushgateway 指标的时间戳**，所以 **`push_time_seconds` 是让你知道"数据到底最后一次是什么时候被 push 的"的唯一途径**。

**Grouping key（p90）**：
- 你会注意到 push 被称为一个 **group**。除了 `job` 标签，你 push 时还可以提供别的标签，**所有这些标签合称 grouping key**（Python 里用 `grouping_key` 关键字参数）。
- 用途：**当 batch job 被分片/拆分时**。例：**30 个数据库分片各有一个 batch job**，你可以用 **`shard` 标签**区分它们。

> [!warning] grouping key 的坑（p90 原文方框）
> **一旦 push 上去，group 会永远留在 Pushgateway 里。**
> - **避免使用"每次 batch job 运行都变化"的 grouping key** —— 这会让指标难以使用并导致性能问题。
> - **下线一个 batch job 时，别忘了从 Pushgateway 里删掉它的指标。**

#### 4.5 Bridges（p90）

- 客户端库**不限于输出 Prometheus 格式** —— **插桩与暴露之间是关注点分离的**，所以你可以任意处理这些指标。
- **Go、Python、Java 客户端各带一个 Graphite bridge**：bridge 把客户端库 registry 输出的指标**输出到别的系统**；Graphite bridge 会把指标转成 Graphite 能理解的形式¹⁰ 并写出去。

**Example 4-13：Python GraphiteBridge 每 10 秒推给 Graphite**

```python
import time
from prometheus_client.bridge.graphite import GraphiteBridge
gb = GraphiteBridge(['graphite.your.org', 2003])
gb.start(10)
while True:
    time.sleep(1)
```

- 脚注 10：**标签被扁平化进指标名**。Graphite 的 tag（即 label）支持是 **1.1.0 才刚加的**。

**原理**：registry 有一个方法能让你**拿到当前所有指标的快照**：

| 语言 | 方法 |
|---|---|
| Python | `CollectorRegistry.collect` |
| Java | `CollectorRegistry.metricFamilySamples` |
| Go | `Registry.Gather` |

**这正是 HTTP 暴露所使用的那个方法，你也可以直接用它** —— 例如可以**把数据喂给另一个非 Prometheus 的插桩库**¹¹。

> [!tip] 想 hook 直接插桩时该怎么做（p91 原文方框）
> **应当使用 registry 输出的指标，而不是别的。** "想知道每次 counter 被递增的时刻"在一个基于指标的监控系统里**没有意义**；不过**递增的次数已经由 `CollectorRegistry.collect` 提供给你了，而且对 custom collectors 也有效**。
> 脚注 11：**反过来也成立** —— 别的插桩库如果有等价特性，其指标也能喂进 Prometheus 客户端库（见 p201 "Custom Collectors"）。

#### 4.6 Parsers（p91）

除了 registry 能让你拿到指标输出，**Go¹² 与 Python 客户端还提供 Prometheus 暴露格式的解析器**。Example 4-14 只是打印样本，但你可以把 Prometheus 指标**喂进别的监控系统或你的本地工具**。

**Example 4-14：用 Python 客户端解析文本格式**

```python
from prometheus_client.parser import text_string_to_metric_families
for family in text_string_to_metric_families(u"counter_total 1.0\n"):
  for sample in family.samples:
    print("Name: {0} Labels: {1} Value: {2}".format(*sample))
```

- 脚注 12：**Go 客户端的 parser 是参考实现（reference implementation）。**
- 已有能解析该文本格式组件的监控系统包括：**DataDog、InfluxDB、Sensu、Metricbeat**¹³（脚注 13：Metricbeat 是 Elasticsearch 栈的一部分）。
- **用这些系统之一，你可以在从不运行 Prometheus server 的情况下享受 Prometheus 生态**。作者个人认为这是好事，因为当前各监控系统之间有大量重复劳动 —— 每个都得写相似的代码去支持常用软件的各种自定义指标输出。
- **OpenMetrics** 项目旨在**基于 Prometheus 暴露格式并将其标准化**；包括作者在内的多个监控系统的开发者都参与其中。

#### 4.7 Exposition Format（p92）

- **Prometheus 文本暴露格式**相对容易产出与解析。虽然**几乎总是应该让客户端库来处理**，但有些场景（如 **node exporter 的 textfile collector**，见 p122）你可能得自己产出。
- 书中展示的是 **0.0.4 版**文本格式，其 content type 头为：

```
Content-Type: text/plain; version=0.0.4; charset=utf-8
```

- 最简单的情形：**指标名 + 一个 64 位浮点数**，**每行以换行符（`\n`）结尾**：

```
my_counter_total 14
a_small_gauge 8.3e-96
```

> [!note] 关于 protocol buffer 格式（p92 原文方框）
> **Prometheus 1.0 也曾支持 protocol buffer 格式，因为它稍微（2-3%）更高效。** 但**只有寥寥几个 exporter 曾经只暴露 protocol buffer 格式**。
> **Prometheus 2.0 的存储与摄入性能改进是与文本格式绑定的，所以文本格式现在是唯一格式。**

##### 4.7.1 Metric Types（p93）

更完整的输出会包含 **HELP** 与 **TYPE**（Example 4-15）：
- **HELP**：描述这个指标是什么，**一般不应在抓取之间变化**。
- **TYPE**：取值为 **`counter`、`gauge`、`summary`、`histogram`、`untyped`** 之一。**`untyped`** 用于你不知道指标类型的情况，**也是未指定类型时的默认值**。
- **Prometheus 当前会丢弃 HELP 和 TYPE**，但**未来会把它们提供给 Grafana 这类工具以帮助编写查询**。
- **出现重复的指标是无效的** —— 确保**属于一个指标的所有时间序列被分组放在一起**。

**Example 4-15：gauge / counter / summary / histogram 的暴露格式**

```
# HELP example_gauge An example gauge
# TYPE example_gauge gauge
example_gauge -0.7
# HELP my_counter_total An example counter
# TYPE my_counter_total counter
my_counter_total 14
# HELP my_summary An example summary
# TYPE my_summary summary
my_summary_sum 0.6
my_summary_count 19
# HELP my_histogram An example histogram
# TYPE my_histogram histogram
latency_seconds_bucket{le="0.1"} 7
latency_seconds_bucket{le="0.2"} 18
latency_seconds_bucket{le="0.4"} 24
latency_seconds_bucket{le="0.8"} 28
latency_seconds_bucket{le="+Inf"} 29
latency_seconds_sum 0.6
latency_seconds_count 29
```

> [!warning] histogram 的格式硬约束（必背）
> 1. **`_count` 必须与 `+Inf` bucket 相等**；
> 2. **`+Inf` bucket 必须始终存在**；
> 3. **bucket 不应在抓取之间变化** —— 这会给 PromQL 的 `histogram_quantile` 造成问题；
> 4. **`le` 标签是浮点值，且必须有序**；
> 5. 注意 bucket 是**累积的**，因为 `le` = less than or equal to。

> [!note] 原文观察点（值得注意的不一致）
> Example 4-15 中 `# TYPE my_histogram histogram` 之下出现的时间序列名是 **`latency_seconds_*`**（不是 `my_histogram_*`），而 summary 段名则是一致的 `my_summary_*`。**这是原书示例的命名不一致**，阅读时留意，不要误以为格式允许 TYPE 名与序列名不同。

##### 4.7.2 Labels（p93）

- 上例的 histogram 也展示了标签如何表示：**多个标签用逗号分隔**，**右花括号前允许有尾随逗号**。
- **标签的顺序不重要**，但**最好在抓取之间保持一致** —— 这会让**单测更好写**，且**一致的顺序能保证 Prometheus 的最佳摄入性能**。

```
# HELP my_summary An example summary
# TYPE my_summary summary
my_summary_sum{foo="bar",baz="quu"} 1.8
my_summary_count{foo="bar",baz="quu"} 453
my_summary_sum{foo="blaa",baz=""} 0
my_summary_count{foo="blaa",baz="quu"} 0
```

- **一个指标可以没有任何时间序列**（如果没有 child 被初始化），详见 p85 "Child"：

```
# HELP a_counter_total An example counter
# TYPE a_counter_total counter
```

##### 4.7.3 Escaping（p94）

- 格式用 **UTF-8** 编码，**HELP 与标签值中都允许完整的 UTF-8**¹⁴。
- 因此需要用**反斜杠**转义会造成问题的字符：**HELP 里是换行符与反斜杠**；**标签值里是换行符、反斜杠和双引号**¹⁵。**多余的空白会被忽略。**

```
# HELP escaping A newline \\n and backslash \\ escaped
# TYPE escaping gauge
escaping{foo="newline \n backslash \\ double quote \" "} 1
```

> 脚注 14：**空字节（null byte）是合法的 UTF-8 字符。**
> 脚注 15：**是的，这个格式里有两套不同的转义规则。**

##### 4.7.4 Timestamps（p94）

- 可以给时间序列指定时间戳：**Unix epoch 以来的毫秒整数**¹⁶，**放在值的后面**。
- **一般应避免在暴露格式里用时间戳** —— 它们**只适用于某些有限场景（如联邦）**，并且**附带限制**。抓取的时间戳通常由 Prometheus 自动打上。
- **若你给出多行"名字与标签相同但时间戳不同"的数据，行为是未定义的。**

```
# HELP foo I'm trapped in a client library
# TYPE foo gauge
foo 1 15100992000000
```

> 脚注 16：**1970 年 1 月 1 日 UTC 零点。**
> ⚠️ **原文数值存疑**：示例写的是 `15100992000000`，而 1970 年后的毫秒数通常写作 `1510099200000`（13 位）。此处**照抄原文，标注疑点，未做修正**。

##### 4.7.5 check metrics（p95）

- **Prometheus 2.0 使用自定义解析器以提升效率**，所以"**能被抓走并不代表指标符合格式**"。
- **`promtool`** 是 Prometheus 自带的工具，能**校验指标输出是否合法**并做 lint 检查：

```bash
curl http://localhost:8000/metrics | promtool check-metrics
```

**常见错误**：
1. **最后一行忘了换行符**；
2. **用了回车+换行（`\r\n`）而不是只有换行（`\n`）**¹⁷；
3. **非法的指标名或标签名**。

> 脚注 17：`\r\n` 是 Windows 的行尾，Unix 用 `\n`。**Prometheus 有 Unix 血统，所以用 `\n`。**
> 简要提醒：**指标名与标签名不能包含连字符（hyphen），也不能以数字开头。**

> [!question] 第 4 章自测
> 1. 为什么 CPython + 多进程会让"每个 worker 各跟踪各的指标"出问题？合并方案底层用什么机制？
> 2. `multiprocess_mode` 的 5 个取值各是什么语义？`livesum` 和 `max` 分别适合什么指标？
> 3. Pushgateway 的 push / pushadd / delete 分别对应什么 HTTP 方法和语义？
> 4. 为什么抓 Pushgateway 必须配 `honor_labels: true`？
> 5. `push_time_seconds` 为什么存在？
> 6. 文本暴露格式里 histogram 有哪 5 条硬约束？
> 7. 时间戳的单位是什么？为什么一般不该用？
> 8. `promtool check-metrics` 能查出的三类常见错误是什么？

### 第 5 章 Labels（p97）

> [!abstract] 本章主线
> **标签是 Prometheus 的关键组成部分，也是它强大的原因之一。**
> 本章回答三件事：**标签是什么（p97）→ 标签从哪来、怎么用（p98-103）→ 标签的两个典型模式与两个陷阱（p104-110）**。

#### 5.1 What Are Labels?（p97）

> [!note] 定义
> **标签是与时间序列关联的键值对，它们与指标名一起，唯一地标识时间序列。**

**反例（Graphite 风格，必须避免的反模式）**¹：把 path 塞进指标名：

```
http_requests_login_total
http_requests_logout_total
http_requests_adduser_total
http_requests_comment_total
http_requests_view_total
```

问题：**在 PromQL 里很难用** —— 要算总请求数，你**要么得知道每一个可能的 HTTP path，要么得对所有指标名做某种可能很昂贵的匹配**。

**正解**：用一个 `path` 标签：

```
http_requests_total{path="/login"}
http_requests_total{path="/logout"}
http_requests_total{path="/adduser"}
http_requests_total{path="/comment"}
http_requests_total{path="/view"}
```

这样你可以把 `http_requests_total` 连同它所有的 path 标签**当作一个整体**来用：可以求**总请求速率**，可以求**某一个 path 的速率**，也可以求**每个请求占整体的比例**。

> 脚注 1：**Graphite 用的是点号（periods）而不是下划线。**
> 另外：**一个指标可以有多个标签**；**标签之间没有顺序**，所以你可以**按任意一个标签聚合并忽略其它**，甚至**同时按几个标签聚合**。

#### 5.2 Instrumentation and Target Labels（p98）

> [!note] 标签的两个来源（必背）
> **在 PromQL 里使用时二者没有区别，但为了从标签中获得最大收益，必须区分它们。**

| | **Instrumentation labels（插桩标签）** | **Target labels（目标标签）** |
|---|---|---|
| 来源 | **你的插桩** | **Prometheus 在抓取过程中附加** |
| 描述什么 | **应用或库内部才知道的事**：收到的 HTTP 请求类型、它访问哪些数据库、其他内部细节 | **某个具体的监控目标**，更偏你的架构：是哪个应用、在哪个数据中心、dev 还是 prod、哪个团队拥有、具体是哪个实例 |
| 谁来决定 | 应用开发者 | Prometheus 的**服务发现与 relabelling**³ |
| 例子 | `path`、`method`、`cache`、`resource_state` | `job`、`instance`、`env`、`cluster`、`service`、`team`、`zone`、`region` |

> [!warning] 关键约束（p98-99）
> **不同团队运行的不同 Prometheus 服务器，对"team"、"region"、"service"是什么可能有不同的看法**，所以**一个被插桩的应用不应该试图自己暴露这类标签**。
> 因此：**客户端库里不会有任何"给一个 target 的所有指标加标签"的特性**²。
>
> 脚注 2：更准确说是"**给指标名加前缀**"这类做法（原文脚注 2 字面为 "Or prefixes to metric names"，指不要用指标名前缀来模拟 target 标签）。
> 脚注 3：**使用 Pushgateway 时，target 标签可能来自应用本身**（因为每个 Pushgateway group 在某种意义上就是一个监控目标）。**这到底是特性还是 push 模式监控的局限，取决于你问谁。**

##### 5.2.1 Instrumentation（p99）

**Example 5-1：给 counter 加一个标签**

```python
import http.server
from prometheus_client import start_http_server, Counter
REQUESTS = Counter('hello_worlds_total',
        'Hello Worlds requested.',
        labelnames=['path'])
class MyHandler(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        REQUESTS.labels(self.path).inc()
        self.send_response(200)
        self.end_headers()
        self.wfile.write(b"Hello World")
if __name__ == "__main__":
    start_http_server(8000)
    server = http.server.HTTPServer(('localhost', 8001), MyHandler)
    server.serve_forever()
```

访问 `http://localhost:8001/` 和 `http://localhost:8001/foo` 后，`/metrics` 上会看到：

```
# HELP hello_worlds_total Hello Worlds requested.
# TYPE hello_worlds_total counter
hello_worlds_total{path="/favicon.ico"} 6.0
hello_worlds_total{path="/"} 4.0
hello_worlds_total{path="/foo"} 1.0
```

> 脚注 4（Python 巨坑）：**千万别写成 `labelnames='path'`** —— 那等价于 `labelnames=['p', 'a', 't', 'h']`。**这是 Python 里最常见的坑之一。**
> 脚注 5：**Java 里对应的方法也叫 `labels`，Go 里是 `WithLabelValues`。**

**标签命名规则**：

| 项 | 规则 |
|---|---|
| 标签名字符 | 应**以字母（a-z 或 A-Z）开头**，后面跟**字母、数字、下划线**。**与指标名规则相同，只是没有冒号** |
| 命名空间 | **与指标名不同，标签名一般不 namespace**。但定义插桩标签时要小心，**避开那些很可能被用作 target 标签的名字**：**`env`、`cluster`、`service`、`team`、`zone`、`region`**。作者还建议**避免用 `type`**，因为它太泛了 |
| 惯例 | **snake case** |
| 标签值 | 可以是**任意 UTF-8 字符**；**也可以是空值**，但这**在 Prometheus server 里有点令人困惑**，因为**第一眼看上去它和"没有这个标签"是一样的** |

**Reserved Labels and `__name__`**：
- 标签**可以以下划线开头，但你应避免这种标签**。**以双下划线 `__` 开头的标签名是保留的。**
- **在 Prometheus 内部，指标名只是另一个叫 `__name__` 的标签**⁶。表达式 `up` 是 `{__name__="up"}` 的**语法糖**；并且在 PromQL 运算符中有特殊语义（见 p245 "Vector Matching"）。
- 脚注 6：这个 `__name__` **与 Python 代码示例里的 `__name__` 不是一回事**。

##### 5.2.2 Metric（p100）

> [!note] "metric" 这个词是有歧义的（三个层次，必背）

以这段输出为例：

```
# HELP latency_seconds Latency in seconds.
# TYPE latency_seconds summary
latency_seconds_sum{path="/foo"} 1.0
latency_seconds_count{path="/foo"} 2.0
latency_seconds_sum{path="/bar"} 3.0
latency_seconds_count{path="/bar"} 4.0
```

| 概念 | 例子 | 定义 |
|---|---|---|
| **time series（时间序列）** | `latency_seconds_sum{path="/bar"}` | **由名字 + 标签唯一区分的一条序列**。**这是 PromQL 操作的对象** |
| **child** | `latency_seconds{path="/bar"}` | **Python 客户端 `labels()` 的返回值所代表的东西**。对 summary 来说，它**包含带那些标签的 `_sum` 与 `_count` 两条时间序列** |
| **metric family（指标族）** | `latency_seconds` | **只是指标名 + 关联的类型**。这是**用客户端库定义指标时的那个东西** |

> **对于一个没有标签的 gauge，metric family、child、time series 三者是同一个。**

##### 5.2.3 Multiple Labels（p101）

**Example 5-2：两个标签**

```python
REQUESTS = Counter('hello_worlds_total',
        'Hello Worlds requested.',
        labelnames=['path', 'method'])
class MyHandler(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        REQUESTS.labels(self.path, self.command).inc()
        self.send_response(200)
        self.end_headers()
        self.wfile.write(b"Hello World")
```

- 定义时指定任意数量的标签，然后**在 `labels` 调用里按相同顺序**给出值。
- **Python 和 Go 还允许传一个同时含标签名与值的 map**（标签名仍需与定义匹配）。这能减少搞混参数顺序的风险 —— **但如果这真的是个风险，那你可能标签太多了。

> [!warning] 标签名不能变
> **一个指标的标签名不可能是变化的，客户端库会阻止你这么做。**
> 处理指标时**你必须清楚自己有哪些标签在起作用**，所以直接插桩时**必须提前知道标签名**。
> **如果你不知道自己的标签是什么，那个具体场景你大概需要的是基于日志的监控工具。**

##### 5.2.4 Child（p101）

- Python 里 `labels` 方法返回给你的值叫 **child**。**你可以把它存起来复用**，从而**避免每次插桩事件都去查找** —— 这对**每秒被调用数十万次的性能关键代码**省时间。
- **作者的 benchmark（Java 客户端，无竞争情况下）**：**child 查找耗时 30 ns，而真正的递增耗时 12 ns**⁷。

> 脚注 7（实践建议）：**因此你也应抵制"写一个把指标名当参数的 facade / wrapper 包住 Prometheus 客户端库"的诱惑** —— 那会同样带来这个查找开销。
> **更便宜、更简单、语义上也更好的做法是：用一个文件级变量持有指标对象的地址，而不是每次都去查。**

**Example 5-3：把 child 存在对象里（常见模式）**

```python
from prometheus_client import Counter
FETCHES = Counter('cache_fetches_total',
        'Fetches from the cache.',
        labelnames=['cache'])
class MyCache(object):
    def __init__(self, name):
        self._fetches = FETCHES.labels(name)
        self._cache = {}
    def fetch(self, item):
        self._fetches.inc()
        return self._cache.get(item)
    def store(self, item, value):
        self._cache[item] = value
```

**另一个会遇到 child 的地方是初始化**：

**Example 5-4：启动时初始化 children**

```python
from prometheus_client import Counter
REQUESTS = Counter('http_requests_total',
        'HTTP requests.',
        labelnames=['path'])
REQUESTS.labels('/foo')
REQUESTS.labels('/bar')
```

> [!warning] 为什么要预先初始化 child（p102）
> **child 只有在你调用 `labels` 之后才会出现在 `/metrics` 上**⁸。
> 这会在 PromQL 里造成问题 —— **出现又消失的时间序列非常难处理**。因此**应尽可能在启动时初始化 children**（不过如果你遵循 Example 5-3 的模式，**这个好处是白送的**）。
> 脚注 8：**没有标签的指标会自动发生这件事。**

**Example 5-5：decorator 与 labels 配合**

```python
from prometheus_client import Summary
LATENCY = Summary('http_requests_latency_seconds',
        'HTTP request latency.',
        labelnames=['path'])
foo = LATENCY.labels('/foo')
@foo.time()
def foo_handler(params):
    pass
```

> [!warning] 不要用"移除 child"的方法（p103 原文方框）
> 客户端库通常提供**从指标中移除 child** 的方法。**你只应在单元测试里考虑使用它们。**
> 从 PromQL 语义的角度说，**一个 child 一旦存在就应该持续存在直到进程死亡**，否则 **`rate` 这类函数可能返回不理想的结果**。这些方法**还会使之前从 `labels` 返回的值失效**。

##### 5.2.5 Aggregating（p103）

**Table 5-1：`rate(hello_worlds_total[5m])` 的输出**（两个应用实例、不同 path 与 method）

| 序列 | 值 |
|---|---|
| `{job="myjob",instance="localhost:1234",path="/foo",method="GET"}` | 1 |
| `{job="myjob",instance="localhost:1234",path="/foo",method="POST"}` | 2 |
| `{job="myjob",instance="localhost:1234",path="/bar",method="GET"}` | 4 |
| `{job="myjob",instance="localhost:5678",path="/foo",method="GET"}` | 8 |
| `{job="myjob",instance="localhost:5678",path="/foo",method="POST"}` | 16 |
| `{job="myjob",instance="localhost:5678",path="/bar",method="GET"}` | 32 |

**Table 5-2：`sum without(path)(rate(hello_worlds_total[5m]))`**

| 序列 | 值 |
|---|---|
| `{job="myjob",instance="localhost:1234",method="GET"}` | 5 |
| `{job="myjob",instance="localhost:1234",method="POST"}` | 2 |
| `{job="myjob",instance="localhost:5678",method="GET"}` | 40 |
| `{job="myjob",instance="localhost:5678",method="POST"}` | 16 |

- **counter 必须先 `rate`**；聚合时用 `sum`（你想把样本相加）；**`without` 子句指出你想移除哪个标签**。

> [!tip] 什么时候该把 instance 也聚合掉（p104）
> 你**有几十上百个实例并不罕见**。**按作者经验，在 dashboard 上看单个实例，大约在 3~5 个时就崩溃了。**
> 把 `without` 扩展为包含 `instance` 得到 Table 5-3：`GET` 每秒 45（= 1+4+8+32），`POST` 每秒 18（= 2+16）。

**Table 5-3：`sum without(path, instance)(...)`** → `{job="myjob",method="GET"}` = 45；`{job="myjob",method="POST"}` = 18
**Table 5-4：`sum without(method, instance)(...)`** → `{job="myjob",path="/foo"}` = 27；`{job="myjob",path="/bar"}` = 36

> [!note] `without` 优于 `by`（p104 原文方框）
> 还有一个 **`by` 子句，只保留你指定的标签**。
> **推荐用 `without`**，因为**如果一个 job 整体上有 `env` 或 `region` 这类附加标签，它们不会被丢掉**。**这在你要把自己的规则分享给别人时很有帮助。**

#### 5.3 Label Patterns（p104）

> [!note] 前提
> **Prometheus 只支持 64 位浮点数作为时间序列的值，不支持字符串等其他数据类型。但标签值是字符串**，所以在某些**有限的**用例里可以（适度地）滥用它们，而不至于滑向基于日志的监控。

##### 5.3.1 Enum（p104）

**场景**：一个资源**恰好处于** `STARTING` / `RUNNING` / `STOPPING` / `TERMINATED` 之一。

**做法 A（不好）**：用 gauge，`STARTING=0, RUNNING=1, STOPPING=2, TERMINATED=3`⁹。
问题：**0-3 这几个数字有点不透明**，而且**你写不出一个表达式来告诉你"资源有多少比例的时间处于 STARTING"**。

**做法 B（推荐）**：**给 gauge 加一个表示状态的标签，每个可能的状态成为一个 child**。
> **在 Prometheus 里暴露布尔值时，用 1 表示 true，0 表示 false。** 于是其中一个 child 值为 1，其余全为 0。

**Example 5-6：enum 示例（blaa 资源处于 RUNNING 状态）**

```
# HELP gauge The current state of resources.
# TYPE gauge resource_state
resource_state{resource_state="STARTING",resource="blaa"} 0
resource_state{resource_state="RUNNING",resource="blaa"} 1
resource_state{resource_state="STOPPING",resource="blaa"} 0
resource_state{resource_state="TERMINATED",resource="blaa"} 0
```

- 由于 **0 始终存在**，`avg_over_time(resource_state[1h])` 能给你**在每个状态上花费的时间比例**。
- 也可以用 `sum without(resource)(resource_state)` 按 `resource_state` 聚合，看**每个状态下有多少资源**。

> [!warning] enum 的竞态问题（必须理解）
> 如果你用 gauge 的 `set` 来产出这些指标，**会带来竞态**：**一次抓取可能看到 0 个或 2 个状态上是 1**，取决于它发生的确切时机。**你需要某种隔离，使 gauge 不会在更新到一半时被暴露。**
> 解法：**使用 custom collector**（详见 p201 "Custom Collectors"）。

**Example 5-7：用作 enum 的 gauge 的 custom collector**

```python
from threading import Lock
from prometheus_client.core import GaugeMetricFamily, REGISTRY
class StateMetric(object):
    def __init__(self):
        self._resource_states = {}
        self._STATES = ["STARTING", "RUNNING", "STOPPING", "TERMINATED",]
        self._mutex = Lock()
    def set_state(self, resource, state):
        with self._mutex:
            self._resource_states[resource] = state
    def collect(self):
        family = GaugeMetricFamily("resource_state",
                "The current state of resources.",
                labels=["resource_state", "resource"])
        with self._mutex:
            for resource, state in self._resource_states.items():
                for s in self._STATES:
                    family.add_metric([s, resource], 1 if s == state else 0)
        yield family
sm = StateMetric()
REGISTRY.register(sm)
# Use the StateMetric.
sm.set_state("blaa", "RUNNING")
```

> 脚注 9：这正是 C 这类语言里 enum 的工作方式。
> 脚注 10：**未来版本的客户端库很可能会提供工具让 enum 更好用**。例如 **OpenMetrics 目前计划有一个 state set 类型，enum 是它的一个特例**。

- **Enum gauge 就是普通 gauge，遵循所有通常的 gauge 语义，所以不需要特殊的指标后缀。**
- **限制**：**如果状态数与其它标签的数量相乘后太高，会因样本与时间序列的量产生性能问题**。可以尝试合并相似状态；**最坏情况下你可能需要退回"用 0-3 的 gauge 表示 enum"并承受它给 PromQL 带来的复杂性**（详见 p93 "Cardinality"）。

##### 5.3.2 Info（p106）

> [!note] 定义
> 第二种常见的字符串用例是 **info metrics**（**由于历史原因你可能也看到它被称为 machine roles 方法**¹¹）。
> 用途：**版本号、构建信息等注解** —— 你希望能对其查询，但**又不适合做成 target 标签**（target 标签会作用于来自该 target 的**每一个**指标，见 p139 "Target Labels"）。
>
> 脚注 11：作者的这篇文章是最早记录该技巧的地方：https://www.robustperception.io/how-to-have-labels-for-machine-roles/

**惯例**：**用一个值为 1 的 gauge，把所有想注解该 target 的字符串作为标签。该 gauge 的后缀应为 `_info`。**
（图 3-2 里的 `python_info` 就是一例。）

**Example 5-8：Python 客户端默认暴露的 `python_info`**

```
# HELP python_info Python platform information
# TYPE python_info gauge
python_info{implementation="CPython",major="3",minor="5",patchlevel="2",
        version="3.5.2"} 1.0
```

**Example 5-9：用直接插桩产出 info 指标**（顺带展示 Python 客户端的关键字参数传标签）

```python
from prometheus_client import Gauge
version_info = {
    "implementation": "CPython",
    "major": "3",
    "minor": "5",
    "patchlevel": "2",
    "version": "3.5.2",
}
INFO = Gauge("my_python_info", "Python platform information",
        labelnames=version_info.keys())
INFO.labels(**version_info).set(1)
```

**如何把 info 指标 join 到别的指标上**：用**乘法运算符 + `group_left` 修饰符**。
> 任意运算符都能用来 join，但**由于 info 指标的值是 1，乘法不会改变另一个指标的值**¹²（脚注 12：**更形式化地说，1 是乘法的单位元**）。

**把 `python_info` 的 version 标签加到所有 `up` 指标上**：

```promql
  up
* on (instance, job) group_left(version)
  python_info
```

- `group_left(version)` 表示**这是一个 many-to-one 匹配**¹³，且 **`version` 标签应从 `python_info` 复制到所有具有相同 `job` 和 `instance` 标签的 `up` 指标上**（`group_left` 详见 p248）。
- 脚注 13：本例中因为每个 `python_info` 只有一条 `up` 序列，实际是 one-to-one；**但同样的表达式可用于每个 target 有多条时间序列的指标**。
- 从这个表达式你可以直接看出：**输出将带有 `up` 指标的标签，外加一个 `version` 标签**。

> [!warning] 为什么不能"把所有标签都复制过来"（p108）
> **把 `python_info` 的全部标签都加进来是不可能的**，因为**表达式两边都可能有未知的标签**¹⁴，**这在语义上是行不通的**。**始终清楚自己有哪些标签在起作用，这一点很重要。**
> 脚注 14：指 `up` 的 target 标签，以及未来可能加到 `python_info` 上的插桩标签。

**Breaking Changes and Labels（p108，必背）**：

| 变更 | 后果 |
|---|---|
| **移除**一个插桩标签 | **总是破坏性变更** —— 它移除了某个用户可能一直在依赖的区分维度 |
| **添加**一个插桩标签 | **也是破坏性变更** —— 它会**破坏使用 `without` 子句的聚合** |
| **给 info 指标添加标签** | **唯一的例外：安全。** 因为针对 info 指标的 PromQL 表达式被构造成"额外标签不成问题"的形式 |

> [!note] 为什么 info 指标的值要取 1
> 因为**这样用 `sum` 就能轻松算出"每个标签值各有多少条时间序列"**。例如"**运行各版本 Python 的应用实例数**" = `sum by (version)(python_version)`。
> 如果值是 0 之类的别的值，你的聚合层级里就得**混用 `sum` 和 `count`** —— **既更复杂又更容易出错**。

##### 5.3.3 When to Use Labels（p108）

> [!note] 判断准则（经验法则）
> **一个指标要有用，你必须能以某种方式聚合它。经验法则是：跨该指标求和或求平均，应当产生有意义的结果。**
> - ✅ 一个按 path 和 method 拆分的 HTTP 请求 counter：**求和 = 总请求数**。
> - ❌ 把一个队列的"条目数"和"大小上限"合进一个指标：**求和与求平均都产生不了有用的东西**。

**两个"该用指标名而不是标签"的信号**：

> [!tip] 信号 1
> **如果一个插桩标签让你每次使用该指标时都不得不在 PromQL 里指定它，那它大概应该被移到指标名里。**

> [!warning] 信号 2：不要做"总计"序列（p109）
> 避免让某条时间序列成为该指标其余部分的总计，例如：

```
some_metric{label="foo"} 7
some_metric{label="bar"} 13
some_metric{label="total"} 20
```

或

```
some_metric{label="foo"} 7
some_metric{label="bar"} 13
some_metric{} 20
```

> **这两种写法都会破坏 PromQL 里的 `sum` 聚合，因为你在重复计数。PromQL 本身已经提供了计算这种聚合的能力。**

**Table Exception（表格例外，p109）**：
- 敏锐的读者会注意到：**summary 的分位数破坏了"求和或求平均有意义"这条规则**，因为你不能对分位数做数学运算。
- 这就是作者所说的 **table exception**：**即使你不能跨某指标做数学运算，用标签（哪怕算是滥用）也比"对指标名做正则"要好**。
- **对指标名做正则是一种非常糟糕的味道（very bad smell），在图或告警里绝不该使用。**
- **这个例外只会在你写 exporter 时出现，直接插桩时永远不会。** 例：你可能从硬件传感器拿到**未知的、混杂的电压、风扇转速与温度** —— 由于你缺乏把它们拆成不同指标所需的信息，**唯一能做的就是把它们全塞进一个指标，让消费该指标的人自己去解读**。

> [!warning] 标签名不应在进程生命周期内变化（p109 原文方框）
> **一个指标使用的标签名不应在应用进程的生命期内改变。如果你觉得有这个必要，那个用例你大概需要的是基于日志的监控方案。**

##### 5.3.4 Cardinality（p109）

> [!abstract] 核心认知（全书反复回响的主题）
> **别用过头。监控是达成目的的手段，所以更多的序列、更多的监控并不总是更好。**
> 无论你是自建还是用云厂商托管，**每一条时间序列、每一个样本都有资源成本，也有人力成本**（为了让监控系统持续运行而付出的日常运维）。
>
> **在 Prometheus 语境下，cardinality（基数）= 你拥有的时间序列数量。**

**作者的算术（必背，p110）**：假设你的 Prometheus 被配置为能处理**一千万条时间序列**¹⁵，且**某个应用有 1000 个实例**¹⁶：

| 情形 | 序列数 | 占容量 | 判断 |
|---|---|---|---|
| 给一个冷门子系统加**一个简单的 counter** | 1000 | **0.01%** | **基本免费**，某天可能帮你调试怪问题。整个应用+库有一百个这样的冷门指标 = 1%，也很便宜 |
| 一个**带 10 个取值的标签**的指标，且**是个 histogram**（默认 **12 条时间序列**¹⁷） | **120** | **1.2%** | **是否划算就不那么清楚了**。可以有少数几个，但**也可以考虑改用不带分位数的 summary**¹⁸ |
| 标签基数从 10 涨到 15、200 涨到 300，且**不止一个这样的标签** | 组合爆炸 | — | **麻烦开始的地方** |

> 脚注 15：**这大致是 Prometheus 1.x 的实践性能上限。**
> 脚注 16：可以有更多，但这是个相当保守的上界。
> 脚注 17：**10 个 bucket，加上 `_sum` 和 `_count`。**
> 脚注 18：**只有 `_sum` 和 `_count` 两条序列的无分位数 summary，是了解延迟的一种非常便宜的方式。**

> [!warning] 基数为什么会"悄悄逼近"（sneak up on you，p110）
> - **基数只会随时间增长**：今天 10 的基数，明年可能 15；200 可能变 300。**用户流量增长通常意味着更多应用实例。**
> - **如果一个指标上有不止一个这样的扩张性标签，影响会复合，导致时间序列的组合爆炸。**
> - **而这还只是 Prometheus 正在监控的、不断长大的众多应用之一。**
> - **邮箱地址、客户、IP 地址是不好的标签值，这一点通常很明显。但"HTTP path 会成为问题"就没那么明显了。** 由于 HTTP 请求指标经常被使用，**从中移除标签、从 histogram 换掉、甚至减少 bucket 数量，在政治上都可能很棘手。**

**作者的经验法则（p111，必背）**：

> 1. **一个任意指标在单个应用实例上的基数应保持在 10 以下。**
> 2. **可以有少数几个基数在 100 左右的指标**，但**随着该基数增长，你应准备好降低指标基数并转而依赖日志。**
> 3. （限定条件）"**少数几个 100 基数的指标**"这个说法**假定了一千个实例**。**如果你 100% 确定达不到这个规模**（例如你只会运行一个实例的应用），**可以相应调整这条经验法则**。

> [!tip] 组织推广 Prometheus 时的常见模式（p111，很有见地）
> 常见轨迹：**① 无论你怎么劝，用户都看不出 Prometheus 有什么意义 → ② 某个时刻他们"开窍"了，开始领会标签的力量 → ③ 很快，你的 Prometheus 就因为标签基数出现性能问题。**
> 建议：**尽早和你的用户谈论基数的限制**，并**考虑使用 `sample_limit` 作为紧急安全阀**（见 p350 "Reducing Load"）。

> [!warning] 一个常见误解（p111）
> **Prometheus 里最大的十个指标常常占了它一半以上的资源占用，而这几乎总是由于标签基数。**
> 有人会困惑："既然问题是标签值的数量，那把标签值挪进指标名不就解决了吗？"
> **不对 —— 底层的资源约束实际上是时间序列基数（它恰好因标签值而显现），把标签值挪到指标名并不会改变基数，只会让指标更难用**¹⁹。
> 脚注 19：而且**这还会让你更难定位到底是哪几个指标占用了你的资源**。

> [!question] 第 5 章自测
> 1. 插桩标签 vs target 标签：来源、内容、谁决定？为什么应用不该自己暴露 `env`/`team` 这类标签？
> 2. metric family / child / time series 三者分别是什么？举 `latency_seconds` 的例子说明。
> 3. Python 里 `labelnames='path'` 会怎样？正确写法是什么？
> 4. 为什么要缓存 child？Java 客户端的 benchmark 数字是多少？
> 5. 为什么 child 应该在启动时初始化？
> 6. `without` 为什么优于 `by`？
> 7. enum 模式为什么要配 custom collector？直接用 `set` 有什么竞态？
> 8. info 指标的惯例是什么？如何把它 join 到 `up` 上？为什么值必须是 1？
> 9. 增删标签为什么都是破坏性变更？唯一例外是什么？
> 10. "不要做总计序列"为什么？
> 11. 基数的两条经验法则是什么？"把标签值挪进指标名"为什么不能解决基数问题？

### 第 6 章 Dashboarding with Grafana（p113）

> [!abstract] 本章主线
> 当你收到告警或想检查系统当前性能时，**dashboard 是第一站**。**expression browser** 适合 ad hoc 画图和调试 PromQL，**但它不是为当 dashboard 而设计的**。
> 什么叫 dashboard？**一组图、表和其它可视化**。例：一个全局流量 dashboard（哪些服务拿到多少流量、延迟如何）；每个服务一个 dashboard（延迟、错误、请求速率、实例数、CPU、内存、服务特有指标）；再往下钻，可以有子系统 dashboard，或一个**可用于任何 Java 应用的 GC dashboard**。
> **Grafana 是用 Prometheus 时推荐的建 dashboard 的工具**，并且**持续改进其 Prometheus 支持**。本章基于第 2 章搭好的 Prometheus + Node Exporter。

**Promdash and Console Templates（p114）**：

| 工具 | 说明 |
|---|---|
| **Promdash** | Prometheus 项目最初的**自有 dashboard 工具**。虽然当时它对 Prometheus 用例支持更好，**Prometheus 开发者决定团结在 Grafana 周围**，而不是继续维护自己的 dashboard 方案。**如今 Prometheus 是 Grafana 的一等插件，也是最受欢迎的之一** |
| **console templates** | Prometheus **自带**的功能，可做 dashboard。与 Promdash/Grafana 把 dashboard 存在关系数据库不同，**它内建于 Prometheus、从文件系统配置**。允许你用 **Go 的模板语言**² 渲染网页，并**轻松把 dashboard 放进源码控制**。它是个"非常原始（very raw）"的特性，你可以在其上构建 dashboard 系统，**因此只推荐给小众用例和高级用户** |

> 脚注 1：Grafana 默认上报匿名使用统计，可用配置文件里的 `reporting_enabled` 关闭。
> 脚注 2：**这与告警模板用的是同一套模板语言**，只是可用功能略有差异。

#### 6.1 Installation（p114）

```bash
docker run -d --name=grafana --net=host grafana/grafana:5.0.0
```

- 注意：**这条命令没有用 volume mount**³，所以**所有状态都存在容器内部**。
- 脚注 3：volume mount 是一种**让文件系统跨容器、随时间共享**的方式（Docker 容器存储默认只属于该容器），可用 `docker run` 的 `-v` 标志指定。
- 书中用 **Grafana 5.0.0**；可以用更新的版本，但**你看到的界面可能略有不同**。
- 访问 `http://localhost:3000/`，看到登录页（图 6-1）。**默认用户名 `admin`，默认密码也是 `admin`**。
- 登录后是 Home Dashboard（图 6-2）。作者在 Org Settings 里切到了 **Light 主题**，以便截图更清楚。

#### 6.2 Data Source（p115）

- Grafana 用 **data source** 获取画图用的信息。开箱支持多种类型，包括 **OpenTSDB、PostgreSQL，当然还有 Prometheus**。
- **同一类型可以有多个 data source**，通常**每个运行中的 Prometheus 配一个**。
- **一个 Grafana dashboard 的图可以来自多种数据源，你甚至可以在一个 graph panel 里混用数据源。**

**添加步骤**：点 **Add data source**，填入：

| 字段 | 值 |
|---|---|
| Name | `Prometheus` |
| Type | `Prometheus` |
| URL | `http://localhost:9090`（或你第 2 章那个 Prometheus 的其它 URL） |

其它设置保持默认，最后点 **Save&Test**。成功会提示 data source is working；**失败则检查 Prometheus 是否真的在运行、以及从 Grafana 能否访问到它**⁴。

> 脚注 4：**Access 设为 `proxy` 时，由 Grafana 发请求给你的 Prometheus**；相对的 **`direct` 设置是由你的浏览器发请求**。

#### 6.3 Dashboards and Panels（p117）

- 访问 `http://localhost:3000/`，点 **New dashboard**（图 6-4）。
- **Panel** = 包含图、表或其它可视信息的**矩形区域**。除第一个外，用 **Add panel** 按钮（顶栏那个**橙色加号**）添加。
- **从 Grafana 5.0.0 起，panel 在网格系统中组织**，可用**拖放**重排（脚注 5：**之前 Grafana 的 panel 是包含在 row 里的**）。

> [!warning] 必须显式保存（p117 原文方框）
> **对 dashboard 或 panel 做任何修改后，如果想让它们被记住，必须显式保存。** 可用页面顶部的保存按钮，或 **Ctrl-S** 快捷键。
> 另外：**`New dashboard` 是 Grafana 的一个特殊 dashboard 名字，你应该换成更容易记住的名字。**

- 用**顶部的齿轮图标**可进入 dashboard 设置（如名称）。设置菜单里还可以用 **Save As** 复制 dashboard，想试验时很方便。

#### 6.4 Avoiding the Wall of Graphs（p118）

> [!warning] 反模式（本节是本章最有价值的一节）
> **一个 dashboard 不应该服务多个团队或多个目的 —— 给他们每人一个。**
> **dashboard 越高层，行和 panel 就应该越少**：
>
> | dashboard 类型 | 规模建议 |
> |---|---|
> | **全局总览** | 应**一屏放下**，且**隔着一段距离也能看懂** |
> | **oncall 常用** | 可以比上面**多一两行** |
> | **专家做深度性能调优** | 可以**跑好几屏** |
>
> **为什么限制图的数量？** 因为**dashboard 上的每一个图、每一条线、每一个数字，都让它更难理解**。这在**你 oncall 处理告警时尤其重要** —— 当你有压力、需要快速行动、可能还半睡半醒时，**要记住 dashboard 上每个图的微妙含义，无论对响应时间还是对采取恰当行动都没有帮助**。
>
> 极端例子：作者做过的一个服务，有**一个（单数）dashboard 上有 600 多张图**⁶，因为展示了海量数据而被赞为"极佳的监控"。**但数据量之大使他从来没能搞懂那个 dashboard，而且加载要花相当长时间。** 作者把这种风格称为 **Wall of Graphs 反模式**。
>
> **不要把"有很多图"和"有好监控"混为一谈。监控最终是关于结果的**（更快的故障恢复、更好的工程决策），**不是漂亮的图。**
>
> 脚注 6：作者听说过的最坏情况是**超过 1000 张图**。

#### 6.5 Graph Panel（p118）

**配置过程**：点 **Graph** 按钮添加 → 得到一张空图 → 点 **Panel Title** → **Edit**（图 6-5）。

> 脚注 7：**把鼠标悬停在 panel 上时，可以用 `e` 快捷键打开编辑器**；按 `?` 可查看完整的快捷键列表。

编辑器打开在 **Metrics** 标签页。在 **A** 旁边的文本框里输入表达式 `process_resident_memory_bytes`⁸，然后点文本框外面（图 6-6）。

> 脚注 8：**`A` 表示这是第一个查询。**

**作者推荐的"几乎所有图都要配的三项"**：

| 位置 | 设置 | 值 |
|---|---|---|
| Legend Format 文本框 | 图例 | `{{job}}`（显示比完整时间序列名更有用的东西） |
| **Axes** 标签 | **Left Y Unit** | `data/bytes` |
| **General** 标签 | **Title** | `Memory Usage` |

配好后图会像图 6-7：**更有用的图例、恰当的轴单位、以及一个标题**。
此外你还能配置**颜色、绘制样式、tooltip、堆叠、填充，甚至包含来自多个数据源的指标**。

#### 6.6 Time Controls（p120）

- Grafana 的时间控件在**页面右上角**，默认显示 **"Last 6 hours."**。点开后（图 6-8）可以选择**时间范围**和**刷新频率**。
- **时间控件一次作用于整个 dashboard**，不过你**也可以在单个 panel 上配置一些覆盖**。

##### 6.6.1 Aliasing（p121）

> [!warning] 混叠（aliasing）—— 基于指标的监控的根本局限（必背）
> **随着图刷新，你可能会注意到形状在变，尽管底层数据并没有变。** 这是一种叫 **aliasing（混叠）** 的信号处理效应。
> 你可能已经在**第一人称射击游戏的图形**里熟悉了混叠 —— **远处物体的渲染伪影会变化、并在你走近时似乎在闪烁**。
>
> **这里发生的是同一件事**：**每一次数据的渲染都发生在略微不同的时间点**，所以 **`rate` 这类函数会算出略微不同的结果。** **这些结果没有一个是错的，它们只是对"正在发生什么"的不同近似。**
>
> **这是基于指标的监控、以及任何采样式系统的根本局限，与奈奎斯特-香农采样定理（Nyquist-Shannon sampling theorem）有关。**
> **你可以通过提高抓取与求值的频率来缓解混叠**，但**要 100% 准确地看到正在发生什么，最终你需要日志 —— 因为日志对每一个单个事件都有精确记录。**

#### 6.7 Singlestat Panel（p121）

**用途**：**显示单个时间序列的值**。**较新版本的 Grafana 还能显示一个 Prometheus 标签值。**

**例 1：数值**。先点 **Back to dashboard**（右上角返回箭头）回到 dashboard 视图 → **Add panel** → **Singlestat** → **Panel Title → Edit**。
- Metrics 标签页表达式用 **`prometheus_tsdb_head_series`**（大致是 Prometheus 正在摄入的不同时间序列的数量）。
- **默认 Singlestat 会计算该时间序列在 dashboard 时间范围内的平均值 —— 这通常不是你想要的**，所以到 **Options** 标签页把 **Stat** 改成 **`Current`**。
- 默认文字有点小 → 把 **Font Size** 改成 **200%**。
- **General** 标签页把 **Title** 改成 `Prometheus Time Series`。
- Back to dashboard 后应看到图 6-9。

**例 2：文本（显示标签值）**。这对**在你的图上显示软件版本**很方便。
- 再加一个 Singlestat，表达式用 **`node_uname_info`**（**包含与 `uname -a` 命令相同的信息**）。
- 把 **Format as** 设为 **`Table`**，在 **Options** 标签页把 **Column** 设为 **`release`**。
- **Font size 保持原样**（因为内核版本可能相当长）。
- **General** 标签页 Title 设为 `Kernel version`。
- Back to dashboard 并用拖放重排后，应看到图 6-10。

**其他特性**：**根据时间序列的值显示不同颜色**，以及**在数值后面显示 sparkline（迷你走势线）**。

#### 6.8 Table Panel（p123）

**与 Singlestat 的区别**：**Singlestat 一次只能显示一条时间序列，Table panel 可以显示多条。**
**Table panel 往往比其它 panel 需要更多配置，而且所有文字在你的 dashboard 上可能显得杂乱。**

**配置步骤**（`rate(node_network_receive_bytes_total[1m])` 的例子）：

1. 添加 Table panel → Panel Title → Edit。
2. **Metrics** 标签页：表达式 `rate(node_network_receive_bytes_total[1m])`，**勾选 Instant 复选框**。
3. **Column styles** 标签页：
   - 把已有的 **Time** 规则 **Type** 改为 **Hidden**；
   - `+Add` 新增规则，**Apply to columns named** = `job`，**Type** = **Hidden**；
   - 再 `+Add` 新增一条规则隐藏 **`instance`**；
   - 为设置单位，`+Add` 一条针对 **Value** 列的规则，把 **Unit** 设为 **`bytes/sec`（在 data rate 下）**。
4. **General** 标签页：标题设为 `Network Traffic Received`。
5. Back to dashboard 并重排 → 图 6-11。

#### 6.9 Template Variables（p124）

**动机**：前面所有例子都只针对**单个 Prometheus 和单个 Node exporter**。演示基础可以，但当你有**几十上百台机器**要监控时就不行了。好消息是**你不必为每台机器各建一个 dashboard** —— 可以用 **Grafana 的 templating 特性**¹⁰。

**例：按网络设备做模板变量**（因为你至少应该有两个设备⁹ —— loopback 加上有线和/或 WiFi）。

**创建步骤**：

1. 点 dashboard 名字，然后点屏幕底部的 **+New dashboard** 新建（图 6-12）。
2. 点顶部**齿轮图标 → Variables**¹⁰ → 点 **+Add variable**。

| 字段 | 值 |
|---|---|
| **Name** | `Device` |
| **Data source** | `Prometheus` |
| **Refresh** | `On Time Range Change` |
| **Query** | `node_network_receive_bytes_total` |
| **Regex** | `.*device="(.*?)".*`（用于抽出 `device` 标签的值） |

3. 点 **Add** 添加变量。Back to dashboard 后，**dashboard 上会出现该变量的下拉框**（图 6-14）。
4. **使用它**：关掉 Templating 区（点 X）→ 点三个点 → 添加 Graph panel → Panel Title → Edit。
   表达式设为 `rate(node_network_receive_bytes_total{device="$Device"}[1m])`，**`$Device` 会被替换成模板变量的值**¹¹。
   **Legend Format** = `{{device}}`，**Title** = `Bytes Received`，**Unit** = `bytes/sec`（data rate 下）。
5. Back to dashboard → 点 panel 标题 → **More → Duplicate**，复制一份；把新面板的表达式改为 `rate(node_network_transmit_bytes_total{device=~"$Device"})[1m]`，Title 改为 `Bytes Transmitted`。
   → 得到图 6-15 所示的双向流量面板，**通过在下拉框里选择可以看每个网络设备**。

> 脚注 9：loopback 以及你的有线和/或 WiFi 设备。
> 脚注 10：**在之前的 Grafana 版本里这叫 templating。**
> 脚注 11：**如果使用 Multi-value 选项，你应该写 `device=~"$Device"`**，因为那种情况下变量会是一个正则表达式。

> [!tip] 真实世界的用法
> 现实中你大概会**基于 `instance` 标签做模板**，并**一次显示一台机器的所有网络相关指标**。你甚至可以在一个 dashboard 里用多个变量 —— 例如一个**通用 Java GC dashboard**：一个变量选 job，一个选 instance，**还有一个用来选择使用哪个 Prometheus data source**。

> [!note] URL 参数与快照（p127）
> **当你改变变量的值时，URL 参数会变；使用时间控件时也是如此。** 这让你可以：
> - **分享 dashboard 链接**；
> - **让你的告警链接到"带恰当变量值"的 dashboard**（见 p317 "Notification templates"）。
> 页面顶部有个 **Share dashboard** 图标，可用来创建这些 URL 并**对 dashboard 里的数据做快照**。**快照非常适合 postmortem 与故障报告** —— 你想保留 dashboard 当时的样子。

> [!question] 第 6 章自测
> 1. 为什么 Prometheus 团队放弃 Promdash 转向 Grafana？console templates 的定位是什么？
> 2. Grafana 的 Access 设为 proxy 与 direct 有什么区别？
> 3. Wall of Graphs 反模式是什么？高层/oncall/专家三类 dashboard 的规模建议？
> 4. Aliasing 是什么？为什么它是指标监控的根本局限？怎么缓解？
> 5. Singlestat 默认的 Stat 是什么？为什么通常要改成 Current？
> 6. 模板变量的 Regex `.*device="(.*?)".*` 起什么作用？Multi-value 时写法有什么不同？
> 7. 变量值与时间控件都会体现在什么上？这对告警有什么用？

## Part III 基础设施监控（Infrastructure Monitoring）

> [!tip] 本部分定位
> 整个世界还没（尚未）围绕 Prometheus 转，也不提供开箱的 Prometheus 指标。**Exporter 就是把其它系统的指标翻译成 Prometheus 格式的工具。**
> Ch7 Node Exporter → Ch8 Prometheus 怎么知道去哪拉 → Ch9 容器与 Kubernetes → Ch10 典型 exporter → Ch11 与其它监控系统共存 → Ch12 自己写 exporter。

---

### 第 7 章 Node Exporter（p131）

> [!abstract] 本章主线
> Node exporter 是你最早会用到的 exporter 之一。**它暴露机器级指标，主要来自操作系统内核**：CPU、内存、磁盘空间、磁盘 I/O、网络带宽、主板温度。**用于 Unix 系统；Windows 用户请用 wmi_exporter。**
> 本书讲的是 **Node exporter 0.16.0 + Linux 4.4.0 内核**下的关键指标，**不是全部指标**；**你应当自己去翻 `/metrics` 看看有什么**。
>
> 脚注 1：**Node exporter 与 Node.js 毫无关系**，这里的 node 是"计算节点（compute node）"的意思。

> [!note] Node exporter 的边界（必背）
> **它只用来监控机器本身，不监控机器上的单个进程或服务。**
> 其它监控系统常有作者称为 **uberagent** 的东西 —— **一个监控机器上一切的单一进程**。
> 在 Prometheus 架构里，**你的每个服务都自己暴露自己的指标**（需要的话用 exporter），**然后被 Prometheus 直接抓取**。这**避免 uberagent 成为运维或性能瓶颈**，并让你**更能按"动态服务"而不是"机器"来思考**。

**为什么 exporter 的指标命名没有直接插桩那么"黑白分明"**：
直接插桩的命名准则（见 p58 "What Should I Name My Metrics?"）相对明确；**但 exporter 的定义就是"数据来自一个并非按 Prometheus 准则设计的源"**，所以**取决于指标的量与质量，exporter 开发者必须在工程投入与"得到完美指标"之间做取舍**。
Linux 上有**数千个**指标：有些（如 CPU 使用率）**文档齐全、理解充分**；有些（如内存使用）**随内核版本变化而变化**；**你甚至会发现完全无文档的指标，要搞懂它们得读内核源码**。

**运行方式**：**设计为非 root 用户运行**，应**直接跑在机器上**，就像跑 `sshd`、`cron` 这类系统守护进程一样。

> [!warning] Docker and the Node Exporter（p132 原文方框）
> **虽然 Prometheus 的所有组件都能跑在容器里，但不推荐在 Docker 里跑 Node exporter。**
> 因为 **Docker 试图把容器与机器的内部运作隔离开**，而 **Node exporter 恰恰要去接触那些内部运作**。

**Collector 开关**：与其它多数 exporter 不同，由于操作系统可提供的指标种类极多，**Node exporter 允许你配置抓取哪几类指标**，用命令行标志：
- `--collector.wifi` → 启用 WiFi collector
- `--no-collector.wifi` → 禁用它

**有合理的默认值，起步时不用担心。**
另外：**不同内核暴露不同指标**（Linux 与 FreeBSD 做法不同）；**随着 Node exporter 重构，指标可能在 collector 之间移动**；用别的 Unix 系统，你会发现可用指标与 collector 不同。

> [!warning] Changes in 0.16.0（p132 原文方框，实践必知）
> 为改进指标，**0.16.0（本章所用版本）改动了许多常用指标的名字**，例如 **`node_cpu` → `node_cpu_seconds_total`**。
> **如果你遇到这个改动之前的 dashboard 和教程，需要相应调整。**

#### 7.1 CPU Collector（p132）

**主指标**：`node_cpu_seconds_total` —— 一个 **counter**，表示**每个 CPU 在每种模式下花了多少时间**。标签是 **`cpu`** 和 **`mode`**。

```
# HELP node_cpu_seconds_total Seconds the cpus spent in each mode.
# TYPE node_cpu_seconds_total counter
node_cpu_seconds_total{cpu="0",mode="idle"} 48649.88
node_cpu_seconds_total{cpu="0",mode="iowait"} 169.99
node_cpu_seconds_total{cpu="0",mode="irq"} 0
node_cpu_seconds_total{cpu="0",mode="nice"} 57.5
node_cpu_seconds_total{cpu="0",mode="softirq"} 8.05
node_cpu_seconds_total{cpu="0",mode="steal"} 0
node_cpu_seconds_total{cpu="0",mode="system"} 1058.32
node_cpu_seconds_total{cpu="0",mode="user"} 4234.94
node_cpu_seconds_total{cpu="1",mode="idle"} 9413.55
node_cpu_seconds_total{cpu="1",mode="iowait"} 57.41
node_cpu_seconds_total{cpu="1",mode="irq"} 0
node_cpu_seconds_total{cpu="1",mode="nice"} 46.55
node_cpu_seconds_total{cpu="1",mode="softirq"} 7.58
node_cpu_seconds_total{cpu="1",mode="steal"} 0
node_cpu_seconds_total{cpu="1",mode="system"} 1034.82
node_cpu_seconds_total{cpu="1",mode="user"} 4285.06
```

> [!note] 关键性质
> **对每个 CPU，所有 mode 加起来每秒增加一秒。**

**跨所有 CPU 的空闲时间比例**：

```promql
avg without(cpu, mode)(rate(node_cpu_seconds_total{mode="idle"}[1m]))
```

原理：它先算出**每个 CPU 每秒的空闲时间**，再**对机器里所有 CPU 求平均**。

**推广：算一台机器在每种 mode 上花费的时间比例**：

```promql
avg without(cpu)(rate(node_cpu_seconds_total[1m]))
```

> **guest（即在该内核下运行的虚拟机）占用的 CPU 已经包含在 `user` 和 `nice` mode 里。** 你可以在 **`node_cpu_guest_seconds_total`** 里单独看到 guest 时间。

#### 7.2 Filesystem Collector（p133）

- 收集**已挂载文件系统**的指标，**就像 `df` 命令给你的那样**。
- 限制哪些文件系统被包含：`--collector.filesystem.ignored-mount-points` 与 `--collector.filesystem.ignored-fs-types`（**默认值已排除各种伪文件系统**）。
- **由于 Node exporter 不以 root 运行，你需要确保文件权限允许它对感兴趣的挂载点使用 `statfs` 系统调用。**
- 所有指标以 **`node_filesystem_`** 为前缀，带 **`device`、`fstype`、`mountpoint`** 标签。

```
# HELP node_filesystem_size_bytes Filesystem size in bytes.
# TYPE node_filesystem_size_bytes gauge
node_filesystem_size_bytes{device="/dev/sda5",fstype="ext4",mountpoint="/"} 9e+10
```

> [!warning] 易错点：`avail` vs `free`（p134，必考）
> **在 Unix 文件系统上，有一部分空间是保留给 root 用户的**，这样当用户把可用空间填满时 root 仍能做事。
> - **`node_filesystem_avail_bytes`** = **用户可用的空间**；
> - **`node_filesystem_free_bytes`** = 空闲空间（不含保留给 root 的部分）。
>
> **因此计算"已用磁盘空间比例"时应该用：**

```promql
  node_filesystem_avail_bytes
/
  node_filesystem_size_bytes
```

- **`node_filesystem_files`** 与 **`node_filesystem_files_free`**：**inode 数量与空闲 inode 数**，大致相当于"你的文件系统能有多少文件"。也可以用 `df -i` 看到。

#### 7.3 Diskstats Collector（p134）

- 从 **`/proc/diskstats`** 暴露磁盘 I/O 指标。
- 默认 `--collector.diskstats.ignored-devices` 会**尝试排除不是真磁盘的东西，比如分区和 loopback 设备**。

```
# HELP node_disk_io_now The number of I/Os currently in progress.
# TYPE node_disk_io_now gauge
node_disk_io_now{device="sda"} 0
```

**所有指标都有 `device` 标签，且几乎全是 counter**：

| 指标 | 含义 |
|---|---|
| `node_disk_io_now` | 进行中的 I/O 数量（**这是 gauge**） |
| `node_disk_io_time_seconds_total` | I/O 进行中时递增 |
| `node_disk_read_bytes_total` | I/O 读取的字节数 |
| `node_disk_read_time_seconds_total` | 读 I/O 花费的时间 |
| `node_disk_reads_completed_total` | 完成的 I/O 数量 |
| `node_disk_written_bytes_total` | I/O 写入的字节数 |
| `node_disk_write_time_seconds_total` | 写 I/O 花费的时间 |
| `node_disk_writes_completed_total` | 完成的写 I/O 数量 |

> 脚注 2：**在 `/proc/diskstats` 里，一个 sector 永远是 512 字节** —— 你不必担心自己的磁盘是否用了更大的扇区。**这是个只有读 Linux 源码才能明白的例子。**

**磁盘 I/O 利用率（相当于 `iostat -x` 显示的那个）**：

```promql
rate(node_disk_io_time_seconds_total[1m])
```

**一次读 I/O 的平均耗时**：

```promql
  rate(node_disk_read_time_seconds_total[1m])
/
  rate(node_disk_reads_completed_total[1m])
```

#### 7.4 Netdev Collector（p135）

- 前缀 **`node_network_`**，带 **`device`** 标签。

```
# HELP node_network_receive_bytes_total Network device statistic receive_bytes.
# TYPE node_network_receive_bytes_total counter
node_network_receive_bytes_total{device="lo"} 8.3213967e+07
node_network_receive_bytes_total{device="wlan0"} 7.0854462e+07
```

- **你主要关心的两个指标是 `node_network_receive_bytes_total` 与 `node_network_transmit_bytes_total`** —— 可用它们算进/出网络带宽：

```promql
rate(node_network_receive_bytes_total[1m])
```

- 另外你可能对 **`node_network_receive_packets_total`** 与 **`node_network_transmit_packets_total`** 感兴趣，分别跟踪进出的数据包数。

#### 7.5 Meminfo Collector（p135）

- 所有标准内存相关指标，前缀 **`node_memory_`**，全部来自 **`/proc/meminfo`**。
- **这是第一个"语义开始变浑浊"的 collector**：collector 会把**千字节换算成推荐的字节**，但**除此之外，你得自己从文档与 Linux 内部经验中了解这些指标的含义**。

```
# HELP node_memory_MemTotal_bytes Memory information field MemTotal.
# TYPE node_memory_MemTotal_bytes gauge
node_memory_MemTotal_bytes 8.269582336e+09
```

> [!warning] Linux 内存指标的最大陷阱（p136）
> - **`node_memory_MemTotal_bytes`** = 机器的**物理内存总量**³（基本如此）—— 清楚明白。
> - **但注意：没有"已用内存"指标**，所以你必须从其它指标算出已用/未用多少。
> - **`node_memory_MemFree_bytes`** = **完全没被任何东西使用的内存量** —— **但这不等于你有多少内存可以腾出来**。
> - 理论上你的 **page cache（`node_memory_Cached_bytes`）** 可以被回收，**写缓冲（`node_memory_Buffers_bytes`）** 也可以，**但那可能对某些应用的性能产生不利影响**⁴。
> - 此外还有**各种其它内核结构在占用内存，比如 slab 和页表**。
> - **`node_memory_MemAvailable`** 是**内核给出的"真正可用内存"的启发式估计**，但**只在 Linux 3.14 才加入**。**如果你的内核够新，这个指标可以用来检测内存耗尽。**
>
> 脚注 3："**基本如此**（Almost）"。
> 脚注 4：**例如 Prometheus 2.0 就依赖 page cache。**

#### 7.6 Hwmon Collector（p136）

- **在裸机上**时，hwmon collector 提供**温度、风扇转速**等指标，前缀 **`node_hwmon_`**。**这与 `sensors` 命令能拿到的信息相同。**

```
# HELP node_hwmon_sensor_label Label for given chip and sensor
# TYPE node_hwmon_sensor_label gauge
node_hwmon_sensor_label{chip="platform_coretemp_0",
    label="core_0",sensor="temp2"} 1
node_hwmon_sensor_label{chip="platform_coretemp_0",
    label="core_1",sensor="temp3"} 1
# HELP node_hwmon_temp_celsius Hardware monitor for temperature (input)
# TYPE node_hwmon_temp_celsius gauge
node_hwmon_temp_celsius{chip="platform_coretemp_0",sensor="temp1"} 42
node_hwmon_temp_celsius{chip="platform_coretemp_0",sensor="temp2"} 42
node_hwmon_temp_celsius{chip="platform_coretemp_0",sensor="temp3"} 41
```

- **`node_hwmon_temp_celsius`** 是各部件的温度，它们**也可能有 sensor label**⁵ 暴露在 `node_hwmon_sensor_label` 里。
- **并非所有硬件都是如此**，但对某些硬件⁶ **你需要 sensor label 才能明白这个传感器是什么** —— 上例中 **`temp3` 代表 CPU 核心 1**。

**用 `group_left` 把 `label` 标签 join 过去**（详见 p248）：

```promql
  node_hwmon_temp_celsius
* ignoring(label) group_left(label)
  node_hwmon_sensor_label
```

> 脚注 5：**这里的 "labels" 不是 Prometheus 标签**，它们是**传感器标签**，来自诸如 `/sys/devices/platform/coretemp.0/hwmon/hwmon1/temp3_label` 这样的文件。
> 脚注 6：比如作者的笔记本 —— 上面这段指标输出就来自它。

#### 7.7 Stat Collector（p137）

一个"大杂烩"，提供来自 **`/proc/stat`** 的指标⁷。

| 指标 | 含义 | 用法 |
|---|---|---|
| `node_boot_time_seconds` | 内核启动的时刻 | `time() - node_boot_time_seconds` = 内核已运行多久 |
| `node_intr_total` | 硬件中断次数。**注意不叫 `node_interrupts_total`** —— 那个名字被 **interrupts collector** 占用了，而该 collector **因基数过高默认禁用** | — |
| `node_forks_total` | fork 系统调用次数的 counter | — |
| `node_context_switches_total` | 上下文切换次数 | — |
| `node_procs_blocked` | 被阻塞的进程数 | — |
| `node_procs_running` | 运行中的进程数 | — |

> 脚注 7：**它过去也提供 CPU 指标，那些现在已被重构进 cpu collector。**

#### 7.8 Uname Collector（p137）

暴露**单个指标 `node_uname_info`**（你在 p105 "Singlestat Panel" 已经见过）：

```
# HELP node_uname_info Labeled system information as provided by the uname
    system call.
# TYPE node_uname_info gauge
node_uname_info{domainname="(none)",machine="x86_64",nodename="kozo",
    release="4.4.0-101-generic",sysname="Linux",
    version="#124-Ubuntu SMP Fri Nov 10 18:29:59 UTC 2017"} 1
```

- **`nodename` 标签是机器的 hostname**，它**可能不同于 instance target 标签**（见 p139 "Target Labels"）**或你在 DNS 里给它起的其它名字**。

**统计运行各内核版本的机器数量**：

```promql
count by(release)(node_uname_info)
```

#### 7.9 Loadavg Collector（p138）

- 提供 **1 / 5 / 15 分钟负载均值**，分别是 **`node_load1`、`node_load5`、`node_load15`**。

> [!warning] 负载均值的坑（p138）
> **这个指标的含义因平台而异，可能不是你以为的那个意思。** 例如**在 Linux 上它不只是运行队列里等待的进程数，还包括不可中断的进程（如等待 I/O 的进程）**。
> 负载均值**对"机器最近是不是变忙了（某种意义上的忙）"给个又快又糙的印象是有用的**，但**不是告警的好选择**。
> 想深入了解，作者推荐 **"Linux Load Averages: Solving the Mystery"**。
>
> 原书引用了 Linux `loadavg.c` 里的一句注释（很有名）：
> > **"Its a silly number but people think its important."**（这是个愚蠢的数字，但人们觉得它重要。）

#### 7.10 Textfile Collector（p138）

> [!note] 定位
> **它与前面几个 collector 有点不同：它不从内核取指标，而是从你产出的文件里取。**
>
> **为什么需要它**：
> 1. **Node exporter 不是为以 root 运行而设计的**，所以像 **SMART**⁸ 这类指标**需要 root 权限才能运行 `smartctl` 命令**。
> 2. 有些信息**只能通过运行 `iptables` 之类的命令获得**；**为了可靠性，Node exporter 不会启动进程**。
>
> **用法**：建一个 **cronjob** 定期跑 `smartctl` / `iptables` 这类命令，**把输出转成 Prometheus 文本暴露格式**，然后**原子地写入特定目录下的文件**。**每次抓取时，Node exporter 会读取该目录下的文件并把其中的指标并入自己的输出。**

**适合的用途**：
- 通过 cronjob 加入你自己的指标；
- 或更静态的信息 —— 由**机器配置管理系统**写出的文件提供 **info 指标**（见 p90 "Info"），例如该机器有哪些 **Chef roles**。

> [!note] 什么是"适合 textfile collector 的指标"（判断标准）
> **textfile collector 是为"关于一台机器"的指标而设计的。** 例如：
> - 某个 Node exporter 尚未暴露的内核指标，或需要 root 才能访问的指标；
> - 更偏操作系统层的指标，如**是否有待安装的包更新**、**是否需要重启**；
> - 虽然技术上属于服务而非操作系统指标，但**记录"这台机器上运行的 Cassandra⁹ 节点的备份何时完成"也是好用法** —— 因为**你对"那台机器上的备份是否正常"的兴趣，会随着那台机器的消失而消失**，即 **Cassandra 节点与机器有相同的生命周期**¹⁰。

> [!warning] 三个"不要"（p139 原文方框，必背）
> 1. **不要用 textfile collector 试图把 Prometheus 改成 push。**
> 2. **不要用 textfile collector 把机器上其它 exporter 和应用的指标都收进来、统一暴露在 Node exporter 的 `/metrics` 上** —— 而是**让 Prometheus 分别抓取每个 exporter 和应用**。
> 3. （补充）脚注 10：**如果一个 batch job 指标的生命周期与机器不同，它很可能是服务级 batch job，你应当用 Pushgateway**（见 p71）。
>
> 脚注 8：**SMART = Self-Monitoring, Analysis, and Reporting Technology**，来自硬盘的指标，可用于预测和检测故障。
> 脚注 9：Cassandra 是一个分布式数据库。

##### 7.10.1 Using the Textfile Collector（p139）

- **textfile collector 默认启用，但你必须给 Node exporter 传 `--collector.textfile.directory` 命令行标志它才会工作。** 该目录**应专用于此目的，以免混淆**。
- **textfile collector 只看 `.prom` 扩展名的文件。**

**Example 7-1：最简单的试用**

```bash
hostname $ mkdir textfile
hostname $ echo example_metric 1 > textfile/example.prom
hostname $ ./node_exporter --collector.textfile.directory=$PWD/textfile
```

Node exporter 的 `/metrics` 上会看到：

```
# HELP example_metric Metric read from /some/path/textfile/example.prom
# TYPE example_metric untyped
example_metric 1
```

> [!warning] HELP 的坑（p140 原文方框）
> **如果你没提供 HELP，textfile collector 会替你生成一个。**
> **如果你把同一个指标放进多个文件（当然带不同的标签），你必须为每个文件提供相同的 HELP** —— 否则**不匹配的 HELP 会导致错误**。

> [!warning] 必须原子写（p140）
> **由于抓取可能在任何时刻发生，Node exporter 绝不能看到只写了一部分的文件。**
> 为此：**先写同一目录下的临时文件，然后把完整的文件移动到最终文件名。**¹¹
> 脚注 11：**`rename` 系统调用是原子的，但只能在同一个文件系统内使用。**

**Example 7-2：用 cronjob 把 `/etc/shadow` 的行数暴露为 `shadow_entries`**¹²

```
TEXTFILE=/path/to/textfile/directory
# This must all be on one line
*/5 * * * * root (echo -n 'shadow_entries '; grep -c . /etc/shadow)
    > $TEXTFILE/shadow.prom.$$
    && mv $TEXTFILE/shadow.prom.$$ $TEXTFILE/shadow.prom
```

- 脚注 12：**shell 里的 `$$` 展开为当前进程 id（pid）。**
- node exporter 的 Github 仓库里有若干配合 textfile collector 使用的**示例脚本**。

##### 7.10.2 Timestamps（p141）

> [!note] textfile collector 不支持时间戳
> **虽然暴露格式支持时间戳，但你不能在 textfile collector 里使用它们** —— 因为**这在语义上讲不通**：**你的指标就不会和同一次抓取的其它指标具有相同的时间戳。**
>
> 替代方案：**文件的 mtime**¹³ 通过 **`node_textfile_mtime_seconds`** 指标提供给你。**你可以用它来告警你的 cronjob 是否失灵** —— 如果这个值来自太久以前，就可能表示有问题：

```
# HELP node_textfile_mtime_seconds Unixtime mtime of textfiles successfully read.
# TYPE node_textfile_mtime_seconds gauge
node_textfile_mtime_seconds{file="example.prom"} 1.516205651e+09
```

> 脚注 13：**mtime = 文件最后一次被修改的时间。**

> [!question] 第 7 章自测
> 1. 为什么 Node exporter 不该跑在 Docker 里？0.16.0 的指标改名对你有什么影响？
> 2. `node_cpu_seconds_total` 的"每个 CPU 每秒总共增加 1 秒"这个性质如何用来算空闲率？
> 3. `node_filesystem_avail_bytes` 与 `node_filesystem_free_bytes` 差在哪？算已用比例该用哪个？
> 4. Linux 上为什么"没有已用内存指标"？`MemFree` 为什么不等于"可腾出的内存"？`MemAvailable` 从哪个内核版本才有？
> 5. `node_disk_io_time_seconds_total` 对应哪个命令的哪个字段？
> 6. 负载均值为什么不适合告警？Linux 上它包含什么进程？
> 7. textfile collector 的三个"不要"是什么？为什么必须原子写？怎么检测 cronjob 失灵？

### 第 8 章 Service Discovery（p143）

> [!abstract] 本章主线
> 到目前为止你都是用 `static_configs` 静态配置让 Prometheus 找到该抓什么。**简单用例可以**，但随着机器增删，**手工维护 `prometheus.yml` 会很烦**，尤其在一个**每分钟都可能起新实例**的动态环境里。
> 核心思想：**你已经知道你所有的机器和服务在哪、怎么组织的。**服务发现**（SD）让你把这些信息从你存它的那个数据库提供给 Prometheus。**
> 本章两大部分：**SD 机制（p144）** 与 **Relabelling（p151）**。

> [!note] 为什么 target 标签要配在 Prometheus 里（p143-144，很重要）
> **给 target 分配 target 标签，让它们可以按对你有意义的方式分组与组织**（标签是 Prometheus 的关键部分，见 Ch5）。
> 由于 **target 标签是在 Prometheus 里配置，而不是在应用和 exporter 自身里**，**你的不同团队可以有各自说得通的标签层级**：
> - **基础设施团队**：可能只关心机器在哪个机架、哪个 **PDU**² 上；
> - **数据库团队**：关心它是生产环境的 PostgreSQL master；
> - **内核开发者**：排查一个罕见问题时，可能只关心用的是哪个内核版本。
>
> **服务发现与 pull 模型让所有这些"世界观"共存，因为每个团队都可以跑自己的 Prometheus，配上对自己有意义的 target 标签。**
>
> 脚注 2：**PDU = Power Distribution Unit（配电单元）**，数据中心电力系统的一部分。PDU 通常给一组机柜供电，**知道每台机器的 CPU 负载有助于确保每个 PDU 能提供所需电力**。
> 脚注 1：作者家里的 Prometheus 就用硬编码的静态配置，因为他只有几台机器。

#### 8.1 Service Discovery Mechanisms（p144）

**Prometheus 2.2.1 开箱支持的 SD**（除了你已经见过的 static）：
**Azure、Consul、DNS、EC2、OpenStack、File、Kubernetes、Marathon、Nerve、Serverset、Triton**。

> [!note] 服务发现不只是"给 Prometheus 一份机器列表"（p144）
> **它是一个更普遍的关注点，你会跨系统看到它**：应用需要找到依赖才能通信；硬件技师需要知道哪些机器可以安全关机维修。因此**你不应该只有一份原始的机器/服务列表，还应该有关于它们如何组织、生命周期如何的约定**。
> **一个好的服务发现机制会提供元数据**：服务名、描述、哪个团队拥有它、关于它的结构化 tag，或任何你觉得有用的东西。**元数据就是你要转成 target 标签的东西，通常元数据越多越好。**
> 如果你还没正式化你的配置管理与服务数据库，**Consul 通常是个不错的起点**。

##### 8.1.1 Top-down Versus Bottom-up（p145）

| 类别 | 机制 | 例子 | 特点 |
|---|---|---|---|
| **Bottom-up（自底向上）** | **服务实例向服务发现注册自己** | **Consul** | **需要一个独立的对账（reconciliation）流程来确保同步**，以便捕捉"某个应用实例在注册之前就卡住了"这类情况 |
| **Top-down（自顶向下）** | **服务发现知道"应该有什么"** | **EC2** | **容易检测到"本应运行但没有运行"的东西** |

两种方式都很常见。

##### 8.1.2 Static（p145）

已在第 2 章见过：**target 直接写在 `prometheus.yml` 里**。适合**小而简单、很少变动**的环境 —— 例如你的家庭网络、一个只为本地 Pushgateway 准备的 scrape config，甚至 **Prometheus 抓自己**（Example 8-1）。

**Example 8-1：用 static SD 让 Prometheus 抓自己**

```yaml
scrape_configs:
 - job_name: prometheus
   static_configs:
    - targets:
      - localhost:9090
```

**Example 8-2：用 Ansible 的模板系统为所有机器的 Node exporter 生成 targets**

```yaml
scrape_configs:
 - job_name: node
   static_configs:
    - targets:
{% for host in groups["all"] %}
      - {{ host }}:9100
{% endfor %}
```

- **static config 还可以通过 `labels` 字段给这些 target 提供标签**。但**如果你发现自己需要这个，file SD（见 p130）通常是更好的方案**。
- **`static_configs` 的复数表示它是个列表**，一个 scrape config 里可以指定**多个** static config（Example 8-3）。对 static 本身意义不大，但**对其它 SD 机制，如果你想对接多个数据源就有用**。你甚至**可以在一个 scrape config 里混用不同的 SD 机制**，尽管那样配置不太可能易读。

**Example 8-3：两个监控 target，各在自己的 static config 里**

```yaml
scrape_configs:
 - job_name: node
   static_configs:
    - targets:
       - host1:9100
    - targets:
       - host2:9100
```

- `scrape_configs` 同理是个列表，你想放几个就放几个。**唯一的限制是 `job_name` 必须唯一。**

##### 8.1.3 File（p146）

> [!note] 定位
> **file SD 不使用网络** —— 它**从你放在本地文件系统的文件里读取监控 target**。这让你可以：
> - 集成 Prometheus 开箱不支持的服务发现系统；
> - 或者在"用现有元数据 Prometheus 做不到你想要的事"时使用。

- 文件格式可以是 **JSON 或 YAML**。**扩展名必须是 `.json`（JSON）或 `.yml`/`.yaml`（YAML）**。

**Example 8-4：`filesd.json`，三个 target**

```json
[
  {
    "targets": [ "host1:9100", "host2:9100" ],
    "labels": {
      "team": "infra",
      "job": "node"
    }
  },
  {
    "targets": [ "host1:9090" ],
    "labels": {
      "team": "monitoring",
      "job": "prometheus"
    }
  }
]
```

> [!tip] JSON 的坑（p147 原文方框）
> **JSON 格式并不完美。你很可能遇到的一个问题是：列表或哈希的最后一项不能有尾随逗号。**
> **建议用 JSON 库来生成 JSON 文件，而不是手写。**

**Example 8-5：使用 file SD 的 `prometheus.yml`**

```yaml
scrape_configs:
 - job_name: file
   file_sd_configs:
    - files:
       - '*.json'
```

- **每个 file SD config 接受一个文件路径列表，文件名里可以用 glob**³。**路径相对于 Prometheus 的工作目录**，即你启动 Prometheus 时所在的目录。
- 脚注 3：**但你不能在目录部分用 glob** —— `a/b/*.json` 可以，`a/*/file.json` 不行。
- **通常你不该用 file SD 提供"待 relabel 的元数据"，而应直接提供你最终想要的 target 标签。**
- 访问 `http://localhost:9090/service-discovery`⁴ 并点 **show more**，会看到图 8-1：**来自 `filesd.json` 的 `job` 和 `team` 标签都在**⁵（由于这些 target 是编造的，抓取会失败）。

> 脚注 4：这个端点是 **Prometheus 2.1.0** 加入的。老版本上你可以把鼠标悬停在 Targets 页的 Labels 上看元数据。
> 脚注 5：**`job_name` 只是一个默认值**（详见 p148 "Duplicate Jobs"）。**其它 `__` 标签是特殊的**，将在 p146 "How to Scrape" 讲到。

- **用文件提供 target 意味着这些文件可以来自**：配置管理系统的模板、定期写出的守护进程、甚至**通过 cronjob 用 `wget` 从 web 服务拉**。
- **变更通过 inotify 自动感知**，所以**明智的做法是用 `rename` 原子地做文件变更**，与你在 p122 "Textfile Collector" 做的类似。

##### 8.1.4 Consul（p148）

- **Consul SD 是使用网络的服务发现机制**（几乎所有机制都是）。**如果你的组织内还没有服务发现系统，Consul 是比较容易起步的一个。**
- 架构：**每台机器上跑一个 agent，agent 之间 gossip。应用只与本机上的本地 agent 通信。其中若干 agent 也是 server，提供持久化与一致性。**

**Example 8-6：以开发模式启动 Consul agent**

```bash
hostname $ wget https://releases.hashicorp.com/consul/1.0.2/
    consul_1.0.2_linux_amd64.zip
hostname $ unzip consul_1.0.2_linux_amd64.zip
hostname $ ./consul agent -dev
```

Consul UI 在 `http://localhost:8500/`。开发模式下有**单个服务，即 Consul 自己**。

**Example 8-7：使用 Consul SD 的 `prometheus.yml`**

```yaml
scrape_configs:
 - job_name: consul
   consul_sd_configs:
    - server: 'localhost:8500'
```

访问 `http://localhost:9090/service-discovery` 会看到图 8-2：发现了一个 target，**带一些元数据**，变成了**带 `instance` 与 `job` 标签的 target**。

- **Consul 不暴露 `/metrics`，所以抓取会失败。但它仍然足以找出你所有跑着 Consul agent 的机器**，进而找到应该跑着的 Node exporter 去抓取 —— 做法见 p135 "Relabelling"。
- **如果你想监控 Consul 本身，有 Consul exporter。**

##### 8.1.5 EC2（p150）

- **EC2 是 Prometheus 开箱可用于服务发现的几家云厂商之一。**
- 需要提供 EC2 API 凭据：一种做法是**建一个带 `AmazonEC2ReadOnlyAccess` 策略的 IAM 用户**⁶，并在配置文件里提供 access key 与 secret key。

**Example 8-8：使用 EC2 SD 的 `prometheus.yml`**

```yaml
scrape_configs:
 - job_name: ec2
   ec2_sd_configs:
    - region: <region>
      access_key: <access key>
      secret_key: <secret key>
```

- 访问 `http://localhost:9090/service-discovery` 可以看到发现的 target 与从 EC2 抽取的元数据。例如 **`__meta_ec2_tag_Name="My Display Name"`** 就是该实例上的 **Name tag**，也就是你在 EC2 控制台里看到的那个名字（图 8-3）。
- **你会注意到 `instance` 标签用的是私有 IP。** 这是个**合理的默认值，因为假定 Prometheus 会跑在它所监控的东西旁边**。而且**并非所有 EC2 实例都有公网 IP，且与 EC2 实例的公网 IP 通信会产生网络费用。**

> 脚注 6：**只需要 `EC2:DescribeInstances` 权限**，但策略通常对起步来说更容易配置。
> 其它云厂商的服务发现大体类似，但**所需配置与返回的元数据各不相同**。

#### 8.2 Relabelling（p151）

> [!note] 动因
> 从上面的 SD 例子可以看到，**target 及其元数据可能有点"生"（raw）**。你当然可以用 file SD 直接给 Prometheus 想要的确切 target 与标签，但**大多数情况下你不需要** —— 你可以**通过 relabelling 告诉 Prometheus 如何从元数据映射到 target**。

> [!warning] 元数据标签名的字符净化（p151 原文方框）
> **许多字符（如点号和星号）在 Prometheus 标签名里不合法，因此在服务发现元数据中会被净化（sanitised）成下划线。**

> [!tip] 理想与现实（p151-152）
> 理想世界里，你会把服务发现与 relabelling 配好，让**新机器与应用被自动发现并监控**。
> 现实世界里，**随着你的部署成熟，配置很可能变得足够复杂，以至于你得定期更新 Prometheus 配置文件** —— 但到那时你大概也有了相应的基础设施，那只是个小障碍。

##### 8.2.1 Choosing What to Scrape（p152）

**第一个要配的是：你到底想抓哪些 target。** 如果你是一个团队在跑一个服务，**你不希望你的 Prometheus 抓同一个 EC2 region 里的所有 target**。

**`keep` action**（Example 8-9）：
- **regex 应用于 `source_labels` 列出的那些标签的值（用分号连接）**；**若匹配，target 被保留**。

**Example 8-9：只监控 `team="infra"` 的 target**

```yaml
scrape_configs:
 - job_name: file
   file_sd_configs:
    - files:
       - '*.json'
   relabel_configs:
    - source_labels: [team]
      regex: infra
      action: keep
```

> [!warning] 正则在 relabelling 中是**完全锚定（fully anchored）**的（p152 原文方框）
> **意味着模式 `infra` 不会匹配 `fooinfra` 或 `infrabar`。**

- **一个 `relabel_configs` 里可以有多个 relabel action，它们会按顺序全部处理**，**除非某个 `keep` 或 `drop` 把 target 丢掉了**。
- Example 8-10 会**丢掉所有 target**，因为一个标签不可能同时是 `infra` 和 `monitoring`：

**Example 8-10：两个要求 `team` 标签取矛盾值的 relabel action**

```yaml
scrape_configs:
 - job_name: file
   file_sd_configs:
    - files:
       - '*.json'
   relabel_configs:
    - source_labels: [team]
      regex: infra
      action: keep
    - source_labels: [team]
      regex: monitoring
      action: keep
```

**Example 8-11：用 `|`（管道符号，即"或"运算符）允许多个值**

```yaml
   relabel_configs:
    - source_labels: [team]
      regex: infra|monitoring
      action: keep
```

**Example 8-12：多个 source labels（值用分号连接）**⁷

```yaml
scrape_configs:
 - job_name: file
   file_sd_configs:
    - files:
       - '*.json'
   relabel_configs:
    - source_labels: [job, team]
      regex: prometheus;monitoring
      action: drop
```

（意为：丢掉"monitoring 团队的 prometheus job"。）

> 脚注 7：**你可以用 `separator` 字段覆盖用于连接的字符。**

> [!warning] 两条实践忠告（p154 原文方框）
> 1. **不要用服务发现里的健康检查来丢弃不健康的实例** —— **即使一个实例报告为不健康，它仍可能在产出有用的指标，尤其是在启动和关闭期间。**
> 2. **Prometheus 需要为你的每个应用实例各有一个 target。通过负载均衡器抓取是行不通的** —— **你每次抓取可能命中不同的实例，这可能（例如）让 counter 看起来在倒退。**
>
> 另外：**你应该定义一些约定**（例如 EC2 实例应有一个 `team` tag 写上拥有它的团队名，或所有生产服务在 Consul 里都有 `production` tag）。**没有约定，每个新服务都要为监控做特殊处理，这大概不是你时间的最佳用法。**

###### 8.2.1.1 Regular Expressions（p154）

> [!note] Prometheus 的正则引擎
> **Prometheus 使用 Go 自带的 RE2 引擎。RE2 被设计为线性时间（linear-time），但不支持反向引用（back references）、前视断言（lookahead assertions）和其它一些高级特性。**

| 模式 | 匹配 |
|---|---|
| `a` | 字符 a |
| `.` | 任意单个字符 |
| `\.` | 一个句点 |
| `.*` | 任意数量的字符 |
| `.+` | 至少一个字符 |
| `a+` | 一个或多个 a 字符 |
| `[0-9]` | 任意单个数字 0-9 |
| `\d` | 任意单个数字 0-9 |
| `\d*` | 任意数量的数字 |
| `[^0-9]` | 一个非数字字符 |
| `ab` | 字符 a 后跟字符 b |
| `a(b|c*)` | 一个 a，后跟单个 b，或任意数量的 c 字符 |

- **此外，圆括号创建捕获组（capture group）。** 例如模式 `(.)(\d+)` 对文本 `a123`：第一个捕获组含 `a`，第二个含 `123`。**捕获组用于抽取字符串的一部分供后续使用。**

##### 8.2.2 Target Labels（p155）

> [!note] 定义与性质（必背）
> **Target 标签是被加到"一次抓取返回的每个时间序列的标签上"的标签。它们是你 target 的身份（identity）**⁸，**因此它们一般不应随时间变化**（版本号、机器拥有者就属于会变的）。
> **每当你的 target 标签改变了被抓时间序列的标签，它们的身份也随之改变。** 这会造成**图上的不连续（discontinuities）**，并可能**给规则和告警带来问题**。

**什么算是好的 target 标签？**

| 类别 | 例子 |
|---|---|
| 你已经见过的、所有 target 都有的 | `job`、`instance` |
| 应用更广范围的作用域 | **开发还是生产（`env`）**、`region`、datacenter、**哪个团队管理** |
| 应用内部结构 | 例如是否有**分片（sharding）** |

**target 标签最终让你能在 PromQL 里选择、分组、聚合 target**：例如让 dev 的告警与 prod 不同、知道哪个分片负载最高、哪个团队用了最多 CPU 时间。

> [!warning] target 标签的代价（p155）
> **多一个标签在资源上很便宜，真正的代价出现在你写 PromQL 的时候** —— **每多一个标签，就是你写每一条 PromQL 表达式时都要多记着的一个东西。**
> 例如：**如果你加一个"每个 target 唯一"的 `host` 标签，那就违背了"只有 `instance` 是每 target 唯一"的预期**，这可能**破坏你所有使用 `without(instance)` 的聚合**（详见 Ch14）。

> [!tip] target 标签应该是一个层级（hierarchy，p155）
> **经验法则：你的 target 标签应当构成一个层级，每一层都增加额外的区分度。**
> 例如：**region → datacenter → environment → service → job → instance**。
> **这不是铁律** —— 你可以稍微提前规划，比如**即使今天只有一个数据中心也保留一个 `datacenter` 标签**⁹。
>
> 脚注 8：**两个 target 有可能拥有相同的 target 标签（其它设置不同），但这应当避免，因为 `up` 这类指标会冲突。**
> 脚注 9：**另一方面，别试图规划得太远。** 随着架构多年演变，你的 target 标签层级很可能要跟着变，**准确预测它怎么变通常是不可能的**（例如从传统数据中心迁到有可用区的 EC2）。
>
> **对于"应用知道但不适合作为 target 标签"的标签（如版本号），你可以用 info 指标暴露它们**（见 p90 "Info"）。
> **如果你发现你想让一个 Prometheus 里的每个 target 共享某些标签（如 `region`），应改用 `external_labels`**（见 p303 "External Labels"）。

###### 8.2.2.1 Replace（p156）

**`replace` action** 允许你**复制标签，同时应用正则表达式**。

**Example 8-13：把 `team="monitoring"` 替换成 `team="monitor"`**

```yaml
scrape_configs:
 - job_name: file
   file_sd_configs:
    - files:
       - '*.json'
   relabel_configs:
      source_labels: [team]
      regex: monitoring
      replacement: monitor
      target_label: team
      action: replace
```

**Example 8-14：去掉 team 名末尾的 "ing"**（用捕获组）

```yaml
   relabel_configs:
    - source_labels: [team]
      regex: '(.*)ing'
      replacement: '${1}'
      target_label: team
      action: replace
```

- 正则 `(.*)ing` 匹配**所有以 ing 结尾的字符串**，并把**字符串的开头部分放进第一个捕获组**；replacement 就是那个捕获组，被放進 `team` 标签。
- **如果某个 target 的标签值不匹配（如 `team="infra"`），replace action 对它没有效果**（图 8-4）。

**Example 8-15：用 replace 删除 `team` 标签**（因为**空值的标签等同于没有该标签**）

```yaml
   relabel_configs:
    - source_labels: []
      regex: '(.*)'
      replacement: '${1}'
      target_label: team
      action: replace
```

> [!note] 默认值（p158）
> **"对整个字符串做正则、捕获它、然后把它用作 replacement"这整套太常见，所以它们都是默认值** —— 因此你可以省略它们¹⁰，Example 8-16 与 8-15 效果相同：

**Example 8-16：用默认值简洁地删除 `team` 标签**

```yaml
   relabel_configs:
    - source_labels: []
      target_label: team
```

> 脚注 10：**你也可以连 `source_labels: []` 一起省略**，这里保留是为了更清楚地表明该标签正在被移除。
> 另外：**所有以 `__` 开头的标签在 target relabelling 结束时会被丢弃**，所以你不必自己清理。

**更实际的例子**：Example 8-7 产出的 target 端口是 80，但你希望改成 Node exporter 的 9100（Example 8-17）：

**Example 8-17：用 Consul 的 IP + 9100 端口**

```yaml
scrape_configs:
 - job_name: node
   consul_sd_configs:
    - server: 'localhost:8500'
   relabel_configs:
    - source_labels: [__meta_consul_address]
      regex: '(.*)'
      replacement: '${1}:9100'
      target_label: __address__
```

> [!warning] 去重（p159 原文方框）
> **如果 relabelling 从你的某个 scrape config 产出了两个完全相同的 target，它们会被自动去重。** 所以如果你每台机器上跑了很多 Consul 服务，Example 8-17 的结果会是**每台机器只有一个 target**。

###### 8.2.2.2 job, instance, and `__address__`（p159）

> [!note] `instance` 从哪来？（必背）
> 前面的例子里你注意到有 `instance` target 标签，**但元数据里并没有对应的 instance 标签**。它从哪来？
> **答案是：如果你的 target 没有 `instance` 标签，它会被默认为 `__address__` 标签的值。**

| 标签 | 含义 |
|---|---|
| **`job`** | **默认来自 `job_name` 配置项**。**`job` 标签表示一组服务于同一目的的 instance，通常都跑着相同的二进制与配置**¹¹ |
| **`instance`** | **在一个 job 内标识一个 instance**（默认 = `__address__`） |
| **`__address__`** | **你的 Prometheus 抓取时要连接的主机和端口**。虽然它为 `instance` 提供默认值，**但它是独立的，所以你可以让二者不同** |

> [!tip] 让 instance 更好看的正确做法（Example 8-18）
> 例如**你可能希望在 `instance` 标签里用 Consul 的节点名，而让 address 仍指向 IP 地址**：

```yaml
scrape_configs:
 - job_name: consul
   consul_sd_configs:
    - server: 'localhost:8500'
   relabel_configs:
    - source_labels: [__meta_consul_address]
      regex: '(.*)'
      replacement: '${1}:9100'
      target_label: __address__
    - source_labels: [__meta_consul_node]
      regex: '(.*)'
      replacement: '${1}:9100'
      target_label: instance
```

> **这比"再加一个 `host`/`node`/`alias` 标签放一个更好看的名字"要好**，因为**它避免了添加第二个"每 target 唯一"的标签**，那会给你的 PromQL 带来麻烦。
> 另外：**Prometheus 会对 `__address__` 做 DNS 解析**，所以**提供 `host:port` 而不是 `ip:port` 也是一种让 instance 标签更易读的方法**。
>
> 脚注 11：**一个 job 可能还可以用另一个标签进一步分成 shards。** — 意为：job 这个层级之内可能还有 shard 标签。]

###### 8.2.2.3 Labelmap（p160）

> [!note] 与其它 action 的区别
> **`labelmap` 作用于标签名（label names），而不是标签值。**
> 用得上的场景：**你的服务发现已经有某种形式的 key-value 标签，你想把其中一些用作 target 标签** —— 这可以**允许配置任意 target 标签，而不必每次有新标签就改 Prometheus 配置**。

**例子（EC2 tags）**：EC2 的 tag 是键值对。你可能已有约定：**服务名放在 `service` tag 里，其语义与 Prometheus 的 `job` 标签一致**；并且**声明任何以 `monitor_` 前缀开头的 tag 都会变成 target 标签** —— 例如 EC2 tag `monitor_foo=bar` 会变成 Prometheus target 标签 `foo="bar"`。

**Example 8-19：把 EC2 `service` tag 用作 job 标签，所有 `monitor_` 前缀的 tag 作为附加 target 标签**

```yaml
scrape_configs:
 - job_name: ec2
   ec2_sd_configs:
    - region: <region>
      access_key: <access key>
      secret_key: <secret key>
   relabel_configs:
    - source_labels: [__meta_ec2_tag_service]
      target_label: job
    - regex: __meta_ec2_public_tag_monitor_(.*)
      replacement: '${1}'
      action: labelmap
```

> [!warning] 不要盲拷所有标签（p161）
> **Prometheus 不太可能是这类元数据在你整体架构中的唯一消费者。** 例如：**可能因内部计费原因给你所有 EC2 实例加了一个新的 `cost center` tag**。如果那个 tag 因 labelmap 自动变成了 target 标签，**那会改变你所有的 target 标签，并且很可能破坏画图与告警。**
> 因此，**使用众所周知的名字（如这里的 `service` tag）或明确带命名空间的名字（如 `monitor_`）是明智的。**

###### 8.2.2.4 Lists（p161）

- **并非所有 SD 机制都有 key-value 标签/tag；有些只有 tag 列表**，典型例子是 **Consul 的 tags**。此外还有各种地方需要把列表转成 key-value 元数据，例如 **EC2 subnet ID**¹²。
- **做法：把列表项用逗号连接，把这个连接后的串作为标签值。逗号也会放在值的开头和结尾，以便更容易写出正确的正则。**

例：一个 Consul 服务有 `dublin` 和 `prod` 两个 tag → **`__meta_consul_tags` 的值可能是 `,dublin,prod,` 或 `,prod,dublin,`**（因为 tag 无序）。

**Example 8-20：只保留带 `prod` tag 的 Consul 服务**

```yaml
scrape_configs:
 - job_name: node
   consul_sd_configs:
    - server: 'localhost:8500'
   relabel_configs:
    - source_labels: [__meta_consul_tag]
      regex:  '.*,prod,.*'
      action: keep
```

**Example 8-21：用 `prod`、`staging`、`dev` tag 填充 `env` 标签**

```yaml
   relabel_configs:
    - source_labels: [__meta_consul_tag]
      regex:  '.*,(prod|staging|dev),.*'
      target_label: env
```

> [!tip] 临时标签
> **用较复杂的 relabelling 规则时，你可能需要一个临时标签来放中间值。 `__tmp` 前缀是为此保留的。**
>
> 脚注 12：**一个 EC2 实例可以有多个网络接口，每个可能在不同的子网里。**
> 另外：**有时你会遇到"只是某个 key-value 对的 value"的 tag。你可以把这些值转成标签，但你需要知道可能的取值。**

##### 8.2.3 How to Scrape（p162）

现在你有了带 target 标签的 target 和要连接的 `__address__`。还有一些你可能想配的东西，比如**非 `/metrics` 的路径**或**客户端认证**。

**Example 8-22：一个展示多个可用选项的 scrape config**

```yaml
scrape_configs:
 - job_name: example
   consul_sd_configs:
    - server: 'localhost:8500'
   scrape_timeout: 5s
   metrics_path: /admin/metrics
   params:
     foo: [bar]
   scheme: https
   tls_config:
     insecure_skip_verify: true
   basic_auth:
     username: brian
     password: hunter2
```

| 设置 | 说明 |
|---|---|
| `metrics_path` | **只是 URL 的 path 部分**。如果你写成 `/metrics?foo=bar`，**它会被转义成 `/metrics%3Ffoo=bar`**。任何 URL 参数应放在 `params` 里 —— **通常只有联邦以及 SNMP/Blackbox 这类 exporter 需要它** |
| `params` | URL 参数。**如果有多个同名的 URL 参数，只有第一个可用** |
| `scheme` | `http` 或 `https`。用 https 时可以提供额外选项，包括 **`key_file` 和 `cert_file`（用于 TLS 客户端认证）** |
| `tls_config.insecure_skip_verify` | **允许你禁用对抓取目标 TLS 证书的校验 —— 从安全角度不建议** |
| `basic_auth` | HTTP Basic 认证 |
| `bearer_token` / `bearer_token_file` | HTTP Bearer Token 认证；**token 也可以从文件读而不是写在配置里** |
| `scrape_timeout` / `scrape_interval` | 可在 scrape config 里覆盖全局值。**但一般你应该在一个 Prometheus 里只用一个 scrape interval，为了心智健全** |

> [!warning] 不能加任意 header（p163）
> **无法添加任意 header，因为那会让调试更困难。** 如果你需要超出上述能力的灵活性，**可以用 `proxy_url` 配一个代理服务器来微调你的抓取请求**。

> [!note] 可被 relabelling 覆盖的抓取设置
> **其中 `scheme`、`path` 和 URL 参数可以被你通过 relabelling 覆盖**，对应的标签名是 **`__scheme__`、`__metrics_path__`、`__param_<name>`**。**其它设置出于"从心智健全到安全"的各种原因不能被 relabel。**

> [!warning] 安全（p164 原文方框）
> **服务发现元数据不被视为安全敏感信息**¹³，**任何能访问 Prometheus UI 的人都能看到它**。
> **由于凭据只能在每个 scrape config 级别指定，建议你在各服务间使用标准化的凭据。**
> 另外：**bearer token 与 basic auth 密码被假定含机密，它们会在 Prometheus 的状态页上被掩码（masked）**，这样你不会意外泄露它们。
>
> 脚注 13：**服务发现系统通常也不是为保存机密而设计的。**

###### 8.2.3.1 Duplicate Jobs（p164）

**虽然 `job_name` 必须唯一，但由于它只是个默认值，你并不被阻止让不同的 scrape config 产出带有相同 `job` 标签的 target。**

场景：某些 job 需要不同的 secret（由某个 Consul tag 指示）→ 用 `keep`/`drop` 把它们分开，再用 `replace` 设置 `job` 标签：

```yaml
 - job_name: my_job
   consul_sd_configs:
    - server: 'localhost:8500'
   relabel
    - source_labels: [__meta_consul_tag]
      regex:  '.*,specialsecret,.*'
      action: drop
   basic_auth:
     username: brian
     password: normalSecret
 - job_name: my_job_special_secret
   consul_sd_configs:
    - server: 'localhost:8500'
   relabel
    - source_labels: [__meta_consul_tag]
      regex:  '.*,specialsecret,.*'
      action: keep
    - replacement: my_job
      target_label: job
   basic_auth:
     username: brian
     password: specialSecret
```

> ⚠️ **原文笔误标注**：以上两段配置中写的是 **`relabel`**，而 Prometheus 的正确字段名是 **`relabel_configs`**。此处**照抄原文，标注为原书笔误**。

##### 8.2.4 metric_relabel_configs（p164）

> [!note] 定位
> 除了用于"把 SD 元数据映射到 target 标签"这个原始目的，**relabelling 也被应用到了 Prometheus 的其它领域。其中之一就是 metric relabelling：应用于从 target 抓取来的时间序列的 relabelling。**
> 你已见过的 **`keep`、`drop`、`replace`、`labelmap` 都可以用在 `metric_relabel_configs` 里** —— **对哪些 relabel action 能用在哪些地方没有限制**¹⁴。
>
> **帮你记住哪个是哪个**：**`relabel_configs` 发生在"确定要抓什么"时；`metric_relabel_configs` 发生在抓取之后。**
>
> 脚注 14：**这并不是说所有 relabel action 在所有 relabel 上下文里都说得通。**

**两个使用场景**：**① 丢弃昂贵的指标；② 修复糟糕的指标。**（**最好在源头修，但在修复进行中时，知道你有战术选项总是好的。**）

> [!note] 作用时机
> **metric relabelling 让你在时间序列被抓取之后、被写入存储之前访问它。** `keep` 和 `drop` 可以作用于 **`__name__` 标签**（见 p84 "Reserved Labels and `__name__`"）来选择你真正想摄入哪些时间序列。

**Example 8-23：用 `metric_relabel_configs` 丢弃一个昂贵的指标**

```yaml
scrape_configs:
 - job_name: prometheus
   static_configs:
    - targets:
       - localhost:9090
   metric_relabel_configs:
    - source_labels: [__name__]
      regex: http_request_size_bytes
      action: drop
```

> **它仍然会被通过网络传输并被解析**，但这个方法**仍能给你一些喘息空间**。
> 脚注 15：**在 Prometheus 2.3.0 中，这个指标被改成 histogram 并更名为 `prometheus_http_response_size_bytes`。**

**Example 8-24：丢弃 histogram 的某些 bucket 以降低基数**（见 p52 "Cumulative Histograms"；**注意不能丢 `+Inf`**，丢掉后仍可算分位数）

```yaml
scrape_configs:
 - job_name: prometheus
   static_configs:
    - targets:
       - localhost:9090
   metric_relabel_configs:
    - source_labels: [__name__, le]
      regex: 'prometheus_tsdb_compaction_duration_seconds_bucket;(4|32|256)'
      action: drop
```

> [!warning] 适用范围（p166 原文方框）
> **`metric_relabel_configs` 只适用于你从该 target 抓取的指标。它不适用于 `up` 这类"关于抓取本身"的指标** —— 那些只有 target 标签。
> 你也可以用它**重命名指标、重命名标签，甚至从指标名中抽取标签**。

###### 8.2.4.1 labeldrop and labelkeep（p166）

- 这两个 relabel action **在 target relabelling 里基本用不上，但在 metric relabelling 里会碰到**。
- 场景：**有时 exporter 在它应用的标签上过于热情，或者把插桩标签与 target 标签搞混、在一次抓取里返回它认为应该是 target 标签的东西。** 而 **`replace` 只能处理你事先知道名字的标签名** —— 有时恰恰不是这样。

**与 `labelmap` 类似，它们作用于标签名而不是标签值。它们不是复制标签，而是移除标签。**

**Example 8-25：用 `labeldrop` 丢弃所有以 `node_` 开头的被抓标签**

```yaml
scrape_configs:
 - job_name: misbehaving
   static_configs:
    - targets:
       - localhost:1234
   metric_relabel_configs:
    - regex: 'node_.*'
      action: labeldrop
```

> [!tip] 优先用 `labeldrop`（p167）
> **当你不得不用这两个 action 时，实际可行的情况下优先用 `labeldrop`。** 因为**用 `labelkeep` 你需要列出每一个想保留的标签，包括 `__name__`、`le` 和 `quantile`。**

##### 8.2.5 Label Clashes and honor_labels（p167）

**背景**：虽然 `labeldrop` 可用于"exporter 错误地假定它知道你要什么标签"的情况，但**有一小部分 exporter 确实知道你要什么标签**。例如 **Pushgateway 里的指标不应该有 `instance` 标签**（见 p71 "Pushgateway"），所以你需要某种办法让 Pushgateway 的 `instance` target 标签不生效。

**默认行为：target 标签赢**（p167）：
> 为了避免行为不良的应用干扰你的 target 标签设置，**当 target 标签与一次抓取里的插桩标签同名时，胜出的是 target 标签**。
> **如果你在 `job` 标签上发生冲突，插桩标签会被重命名为 `exported_job`。**

**反过来：让插桩标签赢** → 在 scrape config 里设置 **`honor_labels: true`**。

> [!warning] 唯一一处"空标签 ≠ 缺失标签"（p167，必考）
> **这是 Prometheus 里唯一一个"空标签"与"缺失标签"不是同一回事的地方。** **如果一个被抓取的指标显式地有 `instance=""` 标签，并且配置了 `honor_labels: true`，那么结果时间序列将没有 `instance` 标签。** **Pushgateway 用的正是这个技巧。**

**其它会用到 `honor_labels` 的地方**：**从其它监控系统摄入指标时，如果你没有遵循第 11 章"每个应用实例跑一个 exporter"的建议**。

> [!note] 顺序（p167 原文方框）
> **如果你想要更细粒度地控制 target 与插桩标签冲突的处理，可以用 `metric_relabel_configs` 在指标被加入存储之前调整标签。**
> **标签冲突与 `honor_labels` 的处理发生在 `metric_relabel_configs` 之前。**

> [!question] 第 8 章自测
> 1. bottom-up 与 top-down 服务发现的区别？各自例子与代价？
> 2. file SD 的文件格式与扩展名要求？为什么要用 rename 原子更新？
> 3. `keep` / `drop` / `replace` / `labelmap` / `labeldrop` / `labelkeep` 各自作用于标签名还是标签值？
> 4. relabelling 的正则为什么是完全锚定的？多 source_labels 用什么连接？如何覆盖？
> 5. 为什么 target 标签不应随时间变化？为什么加一个 `host` 标签会破坏聚合？
> 6. `instance` 默认值来自哪里？为什么"用 Consul 节点名做 instance"优于"加一个 host 标签"？
> 7. Consul 的 tag 列表是怎么编码成标签值的？举 `,dublin,prod,` 的例子。
> 8. `relabel_configs` 与 `metric_relabel_configs` 的时机差别？后者不适用于哪类指标？
> 9. 标签冲突时默认谁赢？`honor_labels: true` 时呢？唯一一处"空标签≠缺失标签"在哪？
> 10. `metrics_path` 里写 query string 会怎样？参数应该放哪？哪些设置可以被 relabel 覆盖？

### 第 9 章 Containers and Kubernetes（p169）

> [!abstract] 本章主线
> 容器部署越来越常见（Docker、Kubernetes）。本章讲**可用于容器的 exporter** 与**如何把 Prometheus 用在 Kubernetes 上**。
> **所有 Prometheus 组件都能愉快地跑在容器里，唯一的例外是第 7 章提到的 Node exporter。**

#### 9.1 cAdvisor（p169）

> [!note] 定位
> **就像 Node exporter 提供关于"机器"的指标，cAdvisor 是提供关于 cgroups 指标的 exporter。**
> **Cgroups 是 Linux 内核的隔离特性，通常用来在 Linux 上实现容器**，也被 **systemd** 这类运行时环境使用。

**运行 cAdvisor**：

```bash
docker run \
  --volume=/:/rootfs:ro \
  --volume=/var/run:/var/run:rw \
  --volume=/sys:/sys:ro \
  --volume=/var/lib/docker/:/var/lib/docker:ro \
  --volume=/dev/disk/:/dev/disk:ro \
  --publish=8080:8080 \
  --detach=true \
  --name=cadvisor \
  google/cadvisor:v0.28.3
```

> [!warning] 版本要求（p170 原文方框）
> **由于不正确使用 Prometheus Go 客户端库的问题，你应避免使用 0.28.3 之前的 cAdvisor 版本。**

- 访问 `http://localhost:8080/metrics` 会看到很长的指标列表（图 9-1）。
- **容器指标以 `container_` 为前缀**，都带 **`id` 标签**。
  - **`id` 以 `/docker/` 开头** → 来自 Docker 及其容器；
  - **`/user.slice/` 和 `/system.slice/`** → 来自你机器上运行的 systemd；
  - 其它使用 cgroups 的软件，其 cgroups 也会被列出。

**抓取配置**：

```yaml
scrape_configs:
 - job_name: cadvisor
   static_configs:
    - targets:
      - localhost:8080
```

##### 9.1.1 CPU（p171）

**三个 CPU 指标**：

| 指标 | 说明 |
|---|---|
| `container_cpu_usage_seconds_total` | **按 CPU 拆分，但不按 mode 拆分** |
| `container_cpu_system_seconds_total` | system 模式（类似 Node exporter 的 CPU Collector，见 p116） |
| `container_cpu_user_seconds_total` | user 模式 |

**三者都是 counter，都可以用 `rate` 函数。**

> [!warning] 基数警告（p171 原文方框）
> **一台机器上有很多容器和 CPU 时，你可能会发现 cAdvisor 指标的聚合基数成为性能问题。** 可以用 **drop relabel action**（见 p148 "metric_relabel_configs"）**在抓取时丢弃价值较低的指标**。

##### 9.1.2 Memory（p171）

> [!note] 与 Node exporter 类似，内存使用指标"不甚清晰"，需要翻代码和文档才能理解。

| 指标 | 含义 |
|---|---|
| `container_memory_cache` | 容器使用的 **page cache**，字节 |
| `container_memory_rss` | **RSS（resident set size）**，字节。**这与进程意义上的 RSS / 物理内存占用不是一回事**，因为**它排除了映射文件的大小**¹ |
| `container_memory_usage_bytes` | **RSS + page cache**。**当 `container_spec_memory_limit_bytes` 非零时，被限制的正是它** |
| `container_memory_working_set_bytes` | 由 `container_memory_usage_bytes` **减去非活跃的文件后端内存**（内核的 `total_inactive_file`）算出 |

**实践建议**：
- **`container_memory_working_set_bytes` 是暴露出来的最接近 RSS 的指标**；
- **你可能也想盯着 `container_memory_usage_bytes`，因为它包含 page cache。**

> [!tip] 作者的推荐（p171）
> **一般来说，我建议依赖来自进程自身的指标（如 `process_resident_memory_bytes`），而不是来自 cgroups 的指标。**
> **如果你的应用不暴露 Prometheus 指标，那 cAdvisor 是个不错的权宜之计（stopgap）**，而且 **cAdvisor 指标对调试和 profiling 仍然重要。**
>
> 脚注 1：**映射文件既包括 mmap，也包括进程使用的任何库。内核把它暴露为 `file_mapped`，但 cAdvisor 不使用它，因此标准的 RSS 无法从 cAdvisor 获得。**

##### 9.1.3 Labels（p172）

> [!warning] cgroups 是层级结构 —— 这是 "Table Exception" 的实例（p172）
> **Cgroups 以层级方式组织，`/` cgroup 在层级根部。每个 cgroup 的指标都包含其下 cgroup 的使用量。**
> **这违背了"一个指标内求和或求平均应有意义"的通常规则，因此是 p93 "Table Exception" 的一个例子。**

- 除 `id` 标签外，**cAdvisor 还会加上关于容器的更多标签**（如果它有）：
  - 对 Docker 容器，**总会有 `image` 和 `name` 标签**，分别是所运行的 Docker 镜像与 Docker 给该容器起的名字。
  - **Docker 对容器的任何元数据标签也会被包含，前缀为 `container_label_`**。

> [!warning] 任意标签会破坏监控（p172）
> **像这些来自一次抓取的任意标签可能破坏你的监控**，所以你可能希望用 **`labeldrop`** 移除它们（Example 9-1，另见 p150 "labeldrop and labelkeep"）。
> **脚注 2：cAdvisor 的行为正是 `labeldrop` 和 `labelkeep` 这两个 relabel action 被添加的主要原因。**

**Example 9-1：用 `labeldrop` 丢弃 cAdvisor 的 `container_label_` 标签**

```yaml
scrape_configs:
 - job_name: cadvisor
   static_configs:
    - targets:
       - localhost:9090
   metric_relabel_configs:
    - regex: 'container_label_.*'
      action: labeldrop
```

> ⚠️ **原文不一致标注**：Example 9-1 的 `static_configs.targets` 写的是 **`localhost:9090`**，而 9.1 节前一个示例里 cAdvisor 用的是 `localhost:8080`。**此处照抄原文，标注为原书示例端口不一致。**

#### 9.2 Kubernetes（p172）

> [!note] 定位
> Kubernetes 是流行的容器编排平台。**与 Prometheus 一样，Kubernetes 项目也是 CNCF 的一部分。** 本章覆盖**在 Kubernetes 上运行 Prometheus** 与**使用其服务发现**。
> **由于 Kubernetes 是个庞大且快速演进的目标，这里不做穷尽覆盖。** 想要更深入，作者建议读 **Kubernetes: Up and Running**（Joe Beda、Brendan Burns、Kelsey Hightower，O'Reilly）。

##### 9.2.1 Running in Kubernetes（p172）

用 **Minikube**（在虚拟机里跑单节点 Kubernetes 集群的工具）演示。作者环境：**Linux amd64 + 已装 VirtualBox**，**Minikube 0.24.1 + Kubernetes 1.8.0**。

**Example 9-2：下载并运行 Minikube**

```bash
hostname $ wget \
    https://storage.googleapis.com/minikube/releases/v0.24.1/minikube-linux-amd64
hostname $ mv minikube-linux-amd64 minikube
hostname $ chmod +x minikube
hostname $ ./minikube start
Starting local Kubernetes v1.8.0 cluster...
Starting VM...
Getting VM IP address...
Moving files into cluster...
Setting up certs...
Connecting to cluster...
Setting up kubeconfig...
Starting cluster components...
Kubectl is now configured to use the cluster.
Loading cached images from config file.
```

> `minikube dashboard --url` 会给你一个 Kubernetes Dashboard 的 URL，可用来检视集群。

**Example 9-3：下载并测试 kubectl**

```bash
hostname $ wget \
    https://storage.googleapis.com/kubernetes-release/release/v1.9.2/bin/linux/amd64
    /kubectl
hostname $ chmod +x kubectl
hostname $ ./kubectl get services
NAME         TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
kubernetes   ClusterIP   10.96.0.1    >none<        443/TCP   44s
```

**Example 9-4：在 Minikube 上跑一个示例 Prometheus**

```bash
hostname $./kubectl apply -f prometheus-deployment.yml
hostname $./minikube service prometheus --url
http://192.168.99.100:30114
```

- `prometheus-deployment.yml` 里包含：**权限**（让你的 Prometheus 能访问集群里的 pods、nodes 等资源）、**一个 configMap**（存放 Prometheus 配置文件）、**一个 deployment**（跑 Prometheus）、**一个 service**（方便你访问 Prometheus UI）。
- 最后一条 `./minikube service` 命令给你一个可访问 Prometheus UI 的 URL（图 9-2）。

> [!warning] 定位声明（p174）
> **这是一个用于演示 Kubernetes 监控核心思想的 basic setup，不应直接用于生产** —— 例如，**Prometheus 每次重启，所有数据都会丢失。**

##### 9.2.2 Service Discovery（p175）

**当前有五种不同的 Kubernetes 服务发现类型可用于 Prometheus**：**`node`、`endpoints`、`service`、`pod`、`ingress`**。**Prometheus 使用 Kubernetes API 来发现 target。**

###### 9.2.2.1 Node（p175）

**用途**：发现**组成 Kubernetes 集群的节点**，用于**监控 Kubernetes 周边的基础设施**。
**Kubelet** 是运行在每个节点上的 agent 的名字，**你应该抓取它，作为监控 Kubernetes 集群健康的一部分**（Example 9-5）。

**Example 9-5：抓取 Kubelet 的 `prometheus.yml` 片段**

```yaml
scrape_configs:
- job_name: 'kubelet'
  kubernetes_sd_configs:
   - role: node
  scheme: https
  tls_config:
    ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
    insecure_skip_verify: true
```

**逐项拆解**：

| 片段 | 说明 |
|---|---|
| `job_name: 'kubelet'` | 提供一个默认 job 标签；**由于没有 relabel_configs，`kubelet` 就会是 job 标签**³ |
| `kubernetes_sd_configs: - role: node` | 一个使用 node role 的 Kubernetes SD。**node role 为你的每个 Kubelet 发现一个 target。** 由于 Prometheus 跑在集群内部，**Kubernetes SD 的默认值已经设置好，可以与 Kubernetes API 认证** |
| `scheme: https` + `tls_config` | **Kubelet 通过 HTTPS 提供 `/metrics`**，所以必须指定 scheme。**Kubernetes 集群通常有自己的证书颁发机构来签发 TLS 证书，`ca_file` 就是为抓取提供它。不幸的是 Minikube 这块做得不太对，所以需要 `insecure_skip_verify` 来绕过安全检查** |

- **返回的 target 指向 Kubelet；在这个 Minikube 设置里认证/授权是关闭的，所以不需要进一步配置。**
- 脚注 3：**作者不用 `node` 作 job 标签，因为那通常留给 Node exporter 用。**

> [!note] 两个 `tls_config`（p176 原文方框）
> **scrape config 里的 `tls_config` 包含抓取用的 TLS 设置。`kubernetes_sd_configs` 也有一个 `tls_config`，它包含服务发现与 Kubernetes API 通信时的 TLS 设置。**

- **可用元数据包括节点的 annotation 和 label**（图 9-3）。**你可以用这些元数据配合 `relabel_configs` 加标签来区分有意思的节点子集**，例如硬件不同的节点。

> [!note] Kubelet 的 `/metrics` 与内嵌 cAdvisor（p176）
> **Kubelet 自己的 `/metrics` 只包含关于 Kubelet 自身的指标，不包含容器级信息。**
> **Kubelet 在 `/metrics/cadvisor` 端点上有一个内嵌的 cAdvisor。** 抓取内嵌 cAdvisor **只需在 Kubelet 的 scrape config 上加一个 `metrics_path`**（Example 9-6）。**内嵌 cAdvisor 会带 Kubernetes namespace 与 pod_name 的标签。**

**Example 9-6：抓取 Kubelet 内嵌 cAdvisor**

```yaml
scrape_configs:
- job_name: 'cadvisor'
  kubernetes_sd_configs:
   - role: node
  scheme: https
  tls_config:
    ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
    insecure_skip_verify: true
  metrics_path: /metrics/cadvisor
```

- **node SD 可用于任何你想监控的、跑在 Kubernetes 集群每台机器上的东西。** 例如若 Node exporter 跑在你的 Minikube 节点上，你可以通过 relabel 端口来抓取它。

###### 9.2.2.2 Service（p177）

> [!note] 定位
> **node SD 对监控 Kubernetes 的及底层的基础设施有用，但对监控跑在 Kubernetes 上的应用没什么用。**
> 在 Kubernetes 上组织应用有若干种方式，**目前还没有单一明确的标准出现**。但你很可能在用 **services**（Kubernetes 上的应用互相发现的方式）。

> [!warning] 为什么通常不该用 service role
> **虽然有 service role，但它通常不是你想要的。service role 为你的每个 service 的每个端口返回一个 target**⁴。
> **Service 基本上就是负载均衡器，而通过负载均衡器抓取 target 是不明智的 —— Prometheus 每次可能抓到不同的应用实例。**
> **不过 service role 对 blackbox 监控有用**（用来检查服务到底有没有响应）。
>
> 脚注 4：**一个 service 可以有多个端口。**

###### 9.2.2.3 Endpoints（p177）

> [!note] 定位（推荐做法）
> **Prometheus 应被配置成"每个应用实例一个 target"，而 endpoints role 正是提供这个。**
> **Service 背后是 pods。Pod 是一组紧密耦合、共享网络与存储的容器。对于每个 Kubernetes service 端口，endpoints SD role 为支撑该 service 的每个 pod 返回一个 target。此外，pods 的其它任何端口也会作为 target 返回。**

**Example 9-7：发现并抓取 Kubernetes API servers**

```yaml
scrape_configs:
- job_name: 'k8apiserver'
  kubernetes_sd_configs:
   - role: endpoints
  scheme: https
  tls_config:
    ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
    insecure_skip_verify: true
  bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token
  relabel_configs:
   - source_labels:
      - __meta_kubernetes_namespace
      - __meta_kubernetes_service_name
      - __meta_kubernetes_endpoint_port_name
     action: keep
     regex: default;kubernetes;https
```

**拆解**：
- `job_name: 'k8apiserver'` → 由于没有改它的 target relabelling，job 标签就是 `k8apiserver`。
- `- role: endpoints` → **会为支撑每个 service 的每个 pod 的每个端口返回一个 target**。
- `scheme: https` / `tls_config` → 与 Kubelet 一样，API server 走 HTTPS。
- **`bearer_token_file`** → **此外还需要认证**（与 Kubelet 不同）。
- relabel → **只返回位于 `default` namespace、属于名为 `kubernetes` 的 service、端口名为 `https` 的 target**（图 9-4）。API server 比较特殊，所以元数据不多；其它所有潜在 target 都被丢弃了。

**Example 9-8：自动抓取所有 service 背后的 pods（API server 除外）**

```yaml
scrape_configs:
 - job_name: 'k8services'
   kubernetes_sd_configs:
    - role: endpoints
   relabel_configs:
    - source_labels:
       - __meta_kubernetes_namespace
       - __meta_kubernetes_service_name
      regex: default;kubernetes
      action: drop
    - source_labels:
       - __meta_kubernetes_namespace
      regex: default
      action: keep
    - source_labels: [__meta_kubernetes_service_name]
      target_label: job
```

**拆解**：
- **没有 HTTPS 设置**，因为作者知道这些 target 全是 plain HTTP。
- **没有 `bearer_token_file`**，因为不需要认证，而且**把 bearer token 发给你所有的服务可能让它们冒充你**⁵。
- 第一个 relabel **排除 API server**（已有另一个 scrape config 处理它）；第二个**只看 `default` namespace**（作者在那儿启动应用）⁶。
- 第三个 relabel **取 Kubernetes service 名并用作 job 标签**。**你为 scrape config 提供的 `job_name` 只是默认值，此时不适用。**

> **这样你就能让 Prometheus 自动发现新服务并以有用的 job 标签开始抓取它们**（本例中就是 Prometheus 自己，图 9-5）。
> 脚注 5：**basic auth 也有这个问题，但对 TLS 客户端证书认证这种 challenge-response 机制则不然。**
> 脚注 6：也是为了不和 Example 9-10 混淆，因为 kube-dns 在 `kube-system` namespace。

**Example 9-9：用 Kubernetes service annotation 可选地配置 scheme / path / port**（查找 `prometheus.io/scheme`、`prometheus.io/path`、`prometheus.io/port`）⁷

```yaml
relabel_configs:
 - source_labels: [__meta_kubernetes_service_annotation_prometheus_io_scheme]
   regex: (.+)
   target_label: __scheme__
 - source_labels: [__meta_kubernetes_service_annotation_prometheus_io_path]
   regex: (.+)
   target_label: __metrics_path__
 - source_labels:
    - __address__
    - __meta_kubernetes_service_annotation_prometheus_io_port
   regex: ([^:]+)(:\d+)?;(\d+)
   replacement: ${1}:${3}
   target_label: __address__
```

- 脚注 7：**正斜杠在标签名里不合法，所以被净化成下划线。**
- **这仅限于每个 service 监控一个端口。** 你可以再用一个 scrape config 用 `prometheus.io/port2` annotation，以此类推。

###### 9.2.2.4 Pod（p182）

> [!note] 动机
> **发现 endpoints 对监控支撑你服务的主进程很好，但它不会发现不属于任何 service 的 pods。**
> **pod role 发现 pods，它为你的每个 pod 的每个端口返回一个 target。** 由于它基于 pods 工作，**service 元数据（如 label 和 annotation）不可用 —— 因为 pods 不知道自己属于哪些 service。但你可以访问全部 pod 元数据。**

**约定之争（作者的原话）**：怎么用这归结为"你想用什么样的约定"。**Kubernetes 生态快速演进，目前还没有一个标准。** 可能的约定：
1. **所有 pod 必须是某个 service 的一部分** → 用 endpoint role；
2. **所有 pod 都有一个标签指出它属于（单个）哪个 Kubernetes service** → 用 pod role；
3. **由于所有端口都有名字，你可以基于端口名做约定**：以 `prom-http` 为前缀命名的端口用 HTTP 抓取，`prom-https` 用 HTTPS。

**Example 9-10：发现所有名为 `metrics` 的 pod 端口，并用容器名作 job 标签**（Minikube 自带的 **kube-dns** 就是一例，它的 pod 有多个端口，其中一个名为 `metrics` 的端口提供 Prometheus 指标）

```yaml
scrape_configs:
- job_name: 'k8pods'
  kubernetes_sd_configs:
   - role: pod
  relabel_configs:
   - source_labels: [__meta_kubernetes_pod_container_port_name]
     regex: metrics
     action: keep
   - source_labels: [__meta_kubernetes_pod_container_name]
     target_label: job
```

> [!info] 另一种管理"监控什么"的思路（p183 原文方框）
> **Prometheus Operator**，它使用 Kubernetes 的 **custom resource definition** 特性。**Operator 还替你管理 Prometheus 与 Alertmanager 的运行。**

###### 9.2.2.5 Ingress（p183）

> **ingress 是让一个 Kubernetes service 暴露到集群外的方式。由于它是叠在 service 之上的一层，与 service role 类似，ingress role 也基本上是个负载均衡器。** 如果多个 pod 支撑着该 service 及 ingress，**用 Prometheus 抓取时就会出问题**。
> **因此，你应该只用这个 role 做 blackbox 监控。**

##### 9.2.3 kube-state-metrics（p184）

> [!note] 为什么需要它
> 用 Kubernetes 服务发现，你可以让 Prometheus 抓取你的应用和 Kubernetes 基础设施，**但这不包括"Kubernetes 对你的 service、pod、deployment 和其它资源知道些什么"的指标。**
> 原因是**像 Kubelet 和 Kubernetes API server 这类应用应该暴露关于自身性能的信息，而不是把它们内部的数据结构倾倒出来**⁸。
>
> 脚注 8：**换句话说，一个数据库 exporter 不会把数据库的内容作为指标倾倒出来。**
> 脚注 9：做法是**从另一个端点获取这类指标**⁹（例如 Kubelet 在另一个端点暴露 cAdvisor 的指标），**如果那个端点不存在，就用一个 exporter 抽取相关信息。对 Kubernetes 而言，kube-state-metrics 就是那个 exporter。**

**Example 9-11：运行 kube-state-metrics**

```bash
hostname $./kubectl apply -f kube-state-metrics.yml
hostname $./minikube service kube-state-metrics --url
http://192.168.99.100:31774
```

**几个有用的指标**：

| 指标 | 含义 |
|---|---|
| `kube_deployment_spec_replicas` | 一个 deployment **预期的副本数** |
| `kube_node_status_condition` | 节点问题 |
| `kube_pod_container_status_restarts_total` | pod 重启次数 |

- **这个 kube-state-metrics 会被 Prometheus 自动抓取**（因为 Example 9-8 的 scrape config）。
- **kube-state-metrics 里有若干 p88 "Enum" 与 p90 "Info" 指标的例子**，分别是 **`kube_node_status_condition`** 与 **`kube_pod_info`**。

> [!question] 第 9 章自测
> 1. cAdvisor 提供什么层级的指标？为什么不该用 0.28.3 之前的版本？
> 2. `container_memory_rss` / `_usage_bytes` / `_working_set_bytes` 三者的关系？实践中优先用哪个？作者更推荐什么？
> 3. 为什么 cgroups 层级是 "Table Exception"？`container_label_` 标签该怎么处理？
> 4. Kubernetes 有哪五种 SD role？各返回一个 target 给什么？
> 5. 为什么通常不用 `service` / `ingress` role 抓取，而用 `endpoints`？
> 6. Kubelet 的 `/metrics` 与 `/metrics/cadvisor` 有什么区别？
> 7. Example 9-8 的三个 relabel 分别在做什么？为什么不放 `bearer_token_file`？
> 8. kube-state-metrics 解决什么问题？举三个指标。

### 第 10 章 Common Exporters（p185）

> [!abstract] 本章主线
> Node exporter 多半是你会用的第一个 exporter，但**还有数百个其它 exporter**。本章不穷举，而是**展示你在使用 exporter 时会遇到的各类情况**，为你自己的环境做准备。
> **复杂度光谱**：
> - **最简单**：exporter **Just Work**，你无需配置（如 Node exporter）；
> - **通常**：需要**极少配置** —— 告诉 exporter 抓哪个应用实例；
> - **最复杂**：有些 exporter 需要**大量配置**，因为它们处理的数据非常通用。

> [!note] 部署原则（必背，p185）
> **一般来说，每个需要 exporter 的应用实例各配一个 exporter。**
> 原因：**Prometheus 的预期用法是"每个应用都直接插桩，由 Prometheus 发现并直接抓取"。当这点做不到时才用 exporter，而你要尽可能保持那个架构。**
> 好处：**让 exporter 紧挨着它取数的应用实例，随着你规模变大更易管理，并让你的故障域对齐（keeps your failure domains aligned）。**
> **你会发现有些 exporter 违背了这条准则，提供了抓取多个实例的能力** —— 但你**仍可以按预期方式部署它们**，并用 p148 "metric_relabel_configs" 的技术**移除多余的标签**。

#### 10.1 Consul（p185）

**Example 10-1：下载并运行 Consul exporter**（Consul 通常跑在 8500 端口，而 **Consul exporter 默认就用那个端口**，所以无需额外配置）

```bash
hostname $ wget https://github.com/prometheus/consul_exporter/releases/
    download/v0.3.0/consul_exporter-0.3.0.linux-amd64.tar.gz
hostname $ tar -xzf consul_exporter-0.3.0.linux-amd64.tar.gz
hostname $ cd consul_exporter-0.3.0.linux-amd64/
hostname $ ./consul_exporter
INFO[0000] Starting consul_exporter (version=0.3.0, branch=master,
    revision=5f439584f4c4369186fec234d18eb071ec76fdde)
    source="consul_exporter.go:319"
INFO[0000] Build context (go=go1.7.5, user=root@4100b077eec6,
    date=20170302-02:05:48)  source="consul_exporter.go:320"
INFO[0000] Listening on :9107                   source="consul_exporter.go:339"
```

打开 `http://localhost:9107/metrics` 看指标。

> [!warning] `xxx_up` 模式（必背，p186）
> **你应该注意的第一个指标是 `consul_up`。**
> **有些 exporter 在取数失败时会向 Prometheus 返回 HTTP 错误，这导致 Prometheus 里 `up` 被设为 0。但许多 exporter 在这种场景下仍会被成功抓取，而是用一个 `consul_up` 这样的指标来指示是否有问题。**
> **因此，对"Consul 挂了"做告警时，你应该同时检查 `up` 和 `consul_up`。**（p294 "for" 有一个这样的例子。）
> 停掉 Consul 再查 `/metrics`，你会看到值变成 0，重启 Consul 后又变回 1。

| 指标 | 含义 |
|---|---|
| `consul_catalog_service_node_healthy` | 告诉你 Consul 节点中各服务的健康状态。**类似于 kube-state-metrics（见 p168）告诉你节点与容器的健康状况，但覆盖整个 Kubernetes 集群** |
| `consul_serf_lan_members` | 集群中 Consul agent 的数量 |
| `consul_exporter_build_info` | Consul exporter 的构建信息 |
| 各种 `process_` 和 `go_` 指标 | 关于进程与 Go 运行时 —— **对调试 Consul exporter 自身的问题有用** |

> [!note] 为什么要在每个集群成员上暴露 `consul_serf_lan_members`（p186）
> 你可能会想"这不能只从 Consul 集群的 leader 拿吗？"**但请记住：如果发生网络分区之类的问题，每个 agent 对集群有多少成员可能有不同的看法。**
> **一般来说，你应该从集群的每个成员暴露这类指标，然后用 PromQL 的聚合合成你想要的值。**

> [!tip] Exporter 即代理（p187 原文方框）
> **Exporter 可被视为一种代理（proxy）**：它们接收来自 Prometheus 的抓取请求 → 从一个进程取指标 → 把它们处理成 Prometheus 能理解的格式 → 响应给 Prometheus。

**Example 10-2：抓取本地 Consul exporter**

```yaml
global:
  scrape_interval: 10s
scrape_configs:
 - job_name: consul
   static_configs:
    - targets:
      - localhost:9107
```

> **即使抓取是通过 exporter 进行的，作者仍然用了 `consul` 作为 job 标签，因为他真正抓的是 Consul。**

#### 10.2 HAProxy（p187）

**Example 10-3：`haproxy.cfg`（把 Node exporter 代理到 1234 端口，1235 作为状态端口）**

```
defaults
  mode http
  timeout server 5s
  timeout connect 5s
  timeout client 5s
frontend frontend
  bind *:1234
  use_backend backend
backend backend
  server node_exporter 127.0.0.1:9100
frontend monitoring
  bind *:1235
  no log
  stats uri /
  stats enable
```

```bash
docker run -v $PWD:/usr/local/etc/haproxy:ro haproxy:1.7
```

关键部分（`frontend monitoring` 段）**在 `http://localhost:1235` 上开了一个带统计报告的 HAProxy frontend**，特别是 **`http://localhost:1235/;csv` 上的 CSV 输出**，HAProxy exporter 会用它。

**Example 10-4：下载并运行 HAProxy exporter**

```bash
hostname $ wget https://github.com/prometheus/haproxy_exporter/releases/download/
    v0.9.0/haproxy_exporter-0.9.0.linux-amd64.tar.gz
hostname $ tar -xzf haproxy_exporter-0.9.0.linux-amd64.tar.gz
hostname $ cd haproxy_exporter-0.9.0.linux-amd64/
hostname $ ./haproxy_exporter --haproxy.scrape-uri 'http://localhost:1235/;csv'
INFO[0000] Starting haproxy_exporter (version=0.9.0, branch=HEAD,
    revision=865ad4922f9ab35372b8a6d02ab6ef96805560fe)
    source=haproxy_exporter.go:495
INFO[0000] Build context (go=go1.9.2, user=root@4b9b5f43f4a2,
    date=20180123-18:27:27)  source=haproxy_exporter.go:496
INFO[0000] Listening on :9101                     source=haproxy_exporter.go:521
```

- 与 Consul exporter 的 `consul_up` 类似，有 **`haproxy_up`** 指示与 HAProxy 通信是否成功。
- **HAProxy 有 frontend、backend 和 server。它们各有前缀 `haproxy_frontend_`、`haproxy_backend_`、`haproxy_server_` 的指标。** 例：**`haproxy_server_bytes_out_total`** 是**每个 server 返回了多少字节的 counter**¹。
  - 脚注 1：**在这个版本的 HAProxy exporter 里，TYPE 被错误地标成了 gauge。这类类型不匹配在 exporter 里并不少见；它应该用 counter 或 untyped。**

> [!warning] 基数与两种相反的调优策略（p188-189，必背）
> **由于一个 backend 可以有多个 server，你可能会发现 `haproxy_server_` 指标的基数造成问题。`--haproxy.server-metric-fields` 命令行标志允许你限制返回哪些指标。**
> **这是"指标可能基数很高、而 exporter 给你一个可选的调低手段"的例子。而其它 exporter（如 MySQLd exporter）采取相反的做法 —— 大多数指标默认禁用。**

> [!note] Exporter 默认端口（p189 原文方框）
> 你可能注意到 Prometheus、Node exporter、Alertmanager 以及本章其它 exporter 的端口号很接近。
> **早期只有寥寥几个 exporter 时，许多都有相同的默认端口**（例如 Node 和 HAProxy exporter 默认都用 8080）。这在试用或部署 Prometheus 时很烦，于是有人在 `https://github.com/prometheus/prometheus/wiki/Default-port-allocations` 开了个 wiki 页，**让官方 exporter 各占不同端口**。
> **它后来有机地长成了一份全面的 exporter 列表**，除了有些用户跳过了一些号码之外，**它现在服务于超出最初目的的作用**。

**其它要点**：
- **HAProxy 1.8.0 之前只能用一个 CPU 核**，所以要在老版本上用多核，**你必须跑多个 HAProxy 进程；相应地，你必须为每个 HAProxy 进程各跑一个 HAProxy exporter。**
- **pid file 特性（其它 exporter 少有）**：Unix 下守护进程常有 pid 文件供 init 系统控制进程。**如果你有这样一个文件并通过 `--haproxy.pid-file` 传入，HAProxy exporter 会包含关于 HAProxy 进程的 `haproxy_process_` 指标 —— 即使抓取 HAProxy 本身失败。** **这些指标与 `process_` 指标相同，只不过它们指的是 HAProxy 而不是 HAProxy exporter。**

**Example 10-5：抓取本地 HAProxy exporter**

```yaml
global:
  scrape_interval: 10s
scrape_configs:
 - job_name: haproxy
   static_configs:
    - targets:
      - localhost:9101
```

#### 10.3 Grok Exporter（p190）

> [!note] 动机
> **并非所有应用都产出"能被 exporter 转成 Prometheus 能理解的形式"的指标。但这类应用可能会产出日志，而 Grok exporter 可以把日志转成指标。**²
> **Grok 是一种解析非结构化日志的方式，常与 Logstash 一起使用**³。**Grok exporter 复用同样的模式语言**，让你能复用已有的模式。
>
> 脚注 2：这个领域还有 `https://github.com/google/mtail`。
> 脚注 3：**就是 ELK 栈里的那个 L。**

**示例日志 `example.log`**：

```
GET /foo 1.23
GET /bar 3.2
POST /foo 4.6
```

**Example 10-6：`grok.yml`**

```yaml
global:
  config_version: 2
input:
  type: file
  path: example.log
  readall: true  # Use false in production
grok:
  additional_patterns:
   - 'METHOD [A-Z]+'
   - 'PATH [^ ]+'
   - 'NUMBER [0-9.]+'
metrics:
 - type: counter
   name: log_http_requests_total
   help: HTTP requests
   match: '%{METHOD} %{PATH:path} %{NUMBER:latency}'
   labels:
     path: '{{.path}}'
 - type: histogram
   name: log_http_request_latency_seconds_total
   help: HTTP request latency
   match: '%{METHOD} %{PATH:path} %{NUMBER:latency}'
   value: '{{.latency}}'
server:
   port: 9144
```

```bash
./grok_exporter -config grok.yml
```

**拆解**：

| 段 | 说明 |
|---|---|
| `global.config_version: 2` | 样板（boilerplate） |
| `input` | 定义要读的文件。**这里用 `readall: true` 以便你看到与本例相同的结果；生产环境中应留默认值 `false`，这样文件被 tail** |
| `grok.additional_patterns` | 基于正则的模式。**这里全部手工定义以便你理解；你也可以复用已有的** |
| `metrics[0]` | **counter** `log_http_requests_total`，带一个 `path` 标签 |
| `metrics[1]` | **histogram** `log_http_request_latency_seconds_total`，**观测 latency 值，无标签** |
| `server.port: 9144` | 暴露指标的端口 |

**访问 `http://localhost:9144` 时输出中的相关指标**：

```
# HELP log_http_request_latency_seconds_total HTTP request latency
# TYPE log_http_request_latency_seconds_total histogram
log_http_request_latency_seconds_total_bucket{le="0.005"} 0
log_http_request_latency_seconds_total_bucket{le="0.01"} 0
log_http_request_latency_seconds_total_bucket{le="0.025"} 0
log_http_request_latency_seconds_total_bucket{le="0.05"} 0
log_http_request_latency_seconds_total_bucket{le="0.1"} 1
log_http_request_latency_seconds_total_bucket{le="0.25"} 2
log_http_request_latency_seconds_total_bucket{le="0.5"} 3
log_http_request_latency_seconds_total_bucket{le="1"} 3
log_http_request_latency_seconds_total_bucket{le="2.5"} 3
log_http_request_latency_seconds_total_bucket{le="5"} 3
log_http_request_latency_seconds_total_bucket{le="10"} 3
log_http_request_latency_seconds_total_bucket{le="+Inf"} 3
log_http_request_latency_seconds_total_sum 0.57
log_http_request_latency_seconds_total_count 3
# HELP log_http_requests_total HTTP requests
# TYPE log_http_requests_total counter
log_http_requests_total{path="/bar"} 1
log_http_requests_total{path="/foo"} 2
```

> [!note] 定位（p192）
> **如你所见，Grok exporter 配置起来比典型 exporter 更费事；在投入上它更接近直接插桩，因为你必须逐个定义要暴露的每个指标。**
> **你一般会给每个需要监控的应用实例各跑一个**，并如 Example 10-7 那样用通常方式让 Prometheus 抓取。

**Example 10-7：抓取本地 Grok exporter**

```yaml
global:
  scrape_interval: 10s
scrape_configs:
 - job_name: grok
   static_configs:
    - targets:
       - localhost:9144
```

#### 10.4 Blackbox（p193）

> [!abstract] 定位与架构差异
> 推荐部署 exporter 的方式是**在每个应用实例旁边跑一个**，但**有些情况下由于技术原因做不到**⁴。
> **这通常就是 blackbox 监控的情形 —— 从外部监控系统，不对内部有任何特殊了解。** 作者喜欢把 **blackbox 监控类比于单元测试里的 smoketest**：**它们的目的主要是快速告诉你"事情已经错得离谱了"**。
>
> 例：如果你要从一个用户的角度监控一个 web 服务是否可用，**你通常希望通过与用户相同的负载均衡器和 VIP（虚拟 IP）地址来监控**。**你没法在一个 VIP 上跑 exporter —— 因为它是"虚拟"的。因此需要一种不同的架构。**
>
> 脚注 4：**区别于"由于政治原因不可能"的情况。**
> 脚注 5：**SNMP = Simple Network Management Protocol**，一个（除其它外）在网络设备上暴露指标的标准，**有时也能在其它硬件上找到**。

> [!note] Blackbox-style / SNMP-style exporter 的定义（p193，必背）
> Prometheus 里有一类 exporter 通常被称为 **Blackbox 风格**或 **SNMP 风格**，名字来自两个"无法跑在应用实例旁边"的主要例子：
> - **Blackbox exporter 必须跑在网络上的别处**，而且**没有应用实例可供它跑在上面**；
> - 对 **SNMP exporter**，你很少能在网络设备上跑自己的代码 —— **而且如果你能，你会改用 Node exporter**。
>
> **它们有什么不同？** **不是你把它们配置成只与一个 target 通信，而是它们把 target 作为 URL 参数接收进来。任何其它配置仍照常在 exporter 侧由你提供。**
> **这让"服务发现与抓取调度"的职责保留在 Prometheus，而"把指标翻译成 Prometheus 可理解形式"的职责留给 exporter。**

**Blackbox exporter 允许你做 ICMP、TCP、HTTP 和 DNS 探测。**

**Example 10-8：下载并运行 Blackbox exporter**

```bash
hostname $ wget https://github.com/prometheus/blackbox_exporter/releases/download/
    v0.12.0/blackbox_exporter-0.12.0.linux-amd64.tar.gz
hostname $ tar -xzf blackbox_exporter-0.12.0.linux-amd64.tar.gz
hostname $ cd blackbox_exporter-0.12.0.linux-amd64/
hostname $ sudo ./blackbox_exporter
level=info ... msg="Starting blackbox_exporter" version="(version=0.12.0,
    branch=HEAD, revision=4a22506cf0cf139d9b2f9cde099f0012d9fcabde)"
level=info ... msg="Loaded config file"
level=info ... msg="Listening on address" address=:9115
```

访问 `http://localhost:9115/` 看状态页（图 10-1）。

##### 10.4.1 ICMP（p194）

**ICMP（Internet Control Message Protocol）是 IP 的一部分。在 Blackbox exporter 语境下，你感兴趣的是 echo reply 与 echo request 消息，也就是更常被称为 ping 的东西**⁶。

> [!warning] ICMP 需要更高权限（p194 原文方框）
> **ICMP 使用 raw socket，所以它需要比典型 exporter 更高的权限 —— 这就是 Example 10-8 用 `sudo` 的原因。在 Linux 上你也可以给 Blackbox exporter 授予 `CAP_NET_RAW` capability。**
> 脚注 6：**有些 ping 也可以通过 UDP 或 TCP 工作，但那些相对少见。**

**ping localhost**：访问 `http://localhost:9115/probe?module=icmp&target=localhost`：

```
# HELP probe_dns_lookup_time_seconds Returns the time taken for probe dns lookup
    in seconds
# TYPE probe_dns_lookup_time_seconds gauge
probe_dns_lookup_time_seconds 0.000164439
# HELP probe_duration_seconds Returns how long the probe took to complete
    in seconds
# TYPE probe_duration_seconds gauge
probe_duration_seconds 0.000670403
# HELP probe_ip_protocol Specifies whether probe ip protocol is IP4 or IP6
# TYPE probe_ip_protocol gauge
probe_ip_protocol 4
# HELP probe_success Displays whether or not the probe was a success
# TYPE probe_success gauge
probe_success 1
```

> [!note] 关键指标（必背）
> **`probe_success`：探测成功为 1，否则为 0。这与 `consul_up` 类似，告警时你应检查 `up` 与 `probe_success` 都不为 0**（p294 "for" 有例子）。
> **其它所有类型探测都会产出的有用指标**：
> - **`probe_ip_protocol`**：使用的 IP 协议（本例为 IPv4）；
> - **`probe_duration_seconds`**：整个探测花了多久，**包括 DNS 解析**。

> [!warning] `/metrics` vs `/probe`（p195 原文方框）
> **Blackbox exporter 的 `/metrics` 提供的是关于 Blackbox exporter 自身的指标**（如它用了多少 CPU）。**要执行 blackbox 探测，你用的是 `/probe`。**

> [!warning] 名称解析机制不同（p195 原文方框，很实际的坑）
> **Prometheus 与 Blackbox exporter 使用的名称解析是 DNS 解析，而不是 `gethostbyname` 系统调用。**
> **其它潜在的名称解析来源，如 `/etc/hosts` 和 `nsswitch.conf`，Blackbox exporter 不予考虑。**
> **这可能导致 `ping` 命令能通，而 Blackbox exporter 因无法通过 DNS 解析其 target 而失败。**

`blackbox.yml` 里的 icmp module：

```yaml
  icmp:
    prober: icmp
```

> 这表示**有一个叫 `icmp` 的 module**（你在 URL 里用 `?module=icmp` 请求它），**它使用 icmp prober，没有指定额外选项**。**ICMP 相当简单，所以只有小众用例才需要指定 `dont_fragment` 或 `payload_size`。**

**你也可以试其它 target**，例如 `http://localhost:9115/probe?module=icmp&target=www.google.com`。**对 icmp 探测，target URL 参数是一个 IP 地址或主机名。**

**失败案例（IPv6）**：你可能发现探测失败，`probe_success 0`，且 **`probe_ip_protocol` 是 6（IPv6）**。
> **原因：解析 target 时，如果有返回的 IPv6 地址，Blackbox exporter 会优先使用它；否则才用 IPv4。`google.com` 两者都有，于是选了 IPv6，而在作者的机器上失败了。**

**用 `&debug=true` 看细节**（`http://localhost:9115/probe?module=icmp&target=www.google.com&debug=true`）：

```
Logs for the probe:
... module=icmp target=www.google.com level=info
        msg="Beginning probe" probe=icmp timeout_seconds=9.5
... module=icmp target=www.google.com level=info
        msg="Resolving target address" preferred_ip_protocol=ip6
... module=icmp target=www.google.com level=info
        msg="Resolved target address" ip=2a00:1450:400b:c03::63
... module=icmp target=www.google.com level=info
        msg="Creating socket"
... module=icmp target=www.google.com level=info
        msg="Creating ICMP packet" seq=10 id=3483
... module=icmp target=www.google.com level=info
        msg="Writing out packet"
... module=icmp target=www.google.com level=warn
        msg="Error writing to socket" err="write ip6 ::->2a00:1450:400b:c03::63:
        sendto: cannot assign requested address"
... module=icmp target=www.google.com level=error
        msg="Probe failed" duration_seconds=0.008982345
Metrics that would have been returned:
...（略）
Module configuration:
prober: icmp
```

**修复：加一个偏好 IPv4 的 module**：

```yaml
  icmp_ipv4:
    prober: icmp
    icmp:
      preferred_ip_protocol: ip4
```

> 重启 Blackbox exporter⁷ 后用 `?module=icmp_ipv4` 就会走 IPv4 并成功。
> 脚注 7：**和 Prometheus 一样，你也可以发 SIGHUP 让 Blackbox exporter 重载配置。**

##### 10.4.2 TCP（p197）

**TCP 是 TCP/IP 里的 TCP。许多标准协议用它**：网站（HTTP）、邮件（SMTP）、远程登录（Telnet 与 SSH）、聊天（IRC）。
**Blackbox exporter 的 tcp 探测让你检查 TCP 服务，并对那些使用基于行的文本协议的服务执行简单对话。**

**检查本地 SSH server 是否在 22 端口监听**：`http://localhost:9115/probe?module=tcp_connect&target=localhost:22`

```
# HELP probe_dns_lookup_time_seconds Returns the time taken for probe dns lookup
    in seconds
# TYPE probe_dns_lookup_time_seconds gauge
probe_dns_lookup_time_seconds 0.000202381
# HELP probe_duration_seconds Returns how long the probe took to complete in
    seconds
# TYPE probe_duration_seconds gauge
probe_duration_seconds 0.000881654
# HELP probe_failed_due_to_regex Indicates if probe failed due to regex
# TYPE probe_failed_due_to_regex gauge
probe_failed_due_to_regex 0
# HELP probe_ip_protocol Specifies whether probe ip protocol is IP4 or IP6
# TYPE probe_ip_protocol gauge
probe_ip_protocol 4
# HELP probe_success Displays whether or not the probe was a success
# TYPE probe_success gauge
probe_success 1
```

`blackbox.yml` 里的定义：

```yaml
  tcp_connect:
    prober: tcp
```

> **它会尝试连接你的 target，一旦连上就立即关闭连接。**

**更进一步：`ssh_banner` module 检查远端的特定响应**：

```yaml
  ssh_banner:
    prober: tcp
    tcp:
      query_response:
      - expect: "^SSH-2.0-"
```

> **由于 SSH 会话的最开始是明文，你可以用 tcp 探测检查协议的这一部分。这比 `tcp_connect` 更好 —— 你不只是在检查 TCP 端口开着，而是在检查另一端的服务正在回应一个 SSH banner。**

- **如果你的 server 返回了别的东西，expect 正则不匹配，`probe_success` 会是 0；此外 `probe_failed_due_to_regex` 会是 1。**
- **由于 Prometheus 是基于指标的系统，完整的 debug 输出无法保存 —— 那将是事件日志**⁸（脚注 8：**不过最近若干次探测的 debug 信息可以从 Blackbox exporter 的状态页获得**）。**但 Blackbox exporter 可以提供少量指标，帮你事后拼出哪里出了问题。**

> [!tip] 模块泛滥怎么办（p198 原文方框）
> **如果你发现每个服务都需要一个不同的 module，考虑把你的健康检查在各服务间标准化。**
> **如果一个服务暴露了 `/metrics`，那就没什么必要用 Blackbox exporter 做基本连通性检查 —— Prometheus 的抓取本身已经提供了。**

**TLS 版本**：

```yaml
  tcp_connect_tls:
    prober: tcp
    tcp:
      tls: true
```

> 重启后用 `?module=tcp_connect_tls&target=www.robustperception.io:443` 检查 HTTPS 是否可达⁹。
> **对 tcp prober，target URL 参数是一个 IP 地址或主机名，后跟冒号，再跟端口号。**

**你会注意到输出里有**：

```
# HELP probe_ssl_earliest_cert_expiry Returns earliest SSL cert expiry date
# TYPE probe_ssl_earliest_cert_expiry gauge
probe_ssl_earliest_cert_expiry 1.522039491e+09
```

> **`probe_ssl_earliest_cert_expiry`¹⁰ 是探测的副产品，指示你的 TLS/SSL 证书¹¹ 何时过期。你可以用它来在证书过期变成故障之前抓住它们。**
>
> 脚注 9：**443 是 HTTPS 的标准端口。**
> 脚注 10：**这个指标将来很可能会被重命名，因为它应该带一个秒的单位。**
> 脚注 11：**更确切地说，是你的证书链中最先过期的那个证书。**
> 脚注 12：**至少对 2.0 之前的 HTTP 版本是这样。**

##### 10.4.3 HTTP（p199）

> **虽然 HTTP 是一个面向行的文本协议**¹²，**你本可以用 tcp 探测**，但**有一个更适合此用途的 http 探测**。

**http prober 的 target URL 参数接受一个 URL**¹³。访问 `http://localhost:9115/probe?module=http_2xx&target=https://www.robustperception.io`：

```
# HELP probe_dns_lookup_time_seconds Returns the time taken for probe dns lookup
    in seconds
# TYPE probe_dns_lookup_time_seconds gauge
probe_dns_lookup_time_seconds 0.00169128
# HELP probe_duration_seconds Returns how long the probe took to complete in
    seconds
# TYPE probe_duration_seconds gauge
probe_duration_seconds 0.191706498
# HELP probe_failed_due_to_regex Indicates if probe failed due to regex
# TYPE probe_failed_due_to_regex gauge
probe_failed_due_to_regex 0
# HELP probe_http_content_length Length of http content response
# TYPE probe_http_content_length gauge
probe_http_content_length -1
# HELP probe_http_duration_seconds Duration of http request by phase, summed over
    all redirects
# TYPE probe_http_duration_seconds gauge
probe_http_duration_seconds{phase="connect"} 0.018464759
probe_http_duration_seconds{phase="processing"} 0.132312499
probe_http_duration_seconds{phase="resolve"} 0.00169128
probe_http_duration_seconds{phase="tls"} 0.057145526
probe_http_duration_seconds{phase="transfer"} 6.0805e-05
# HELP probe_http_redirects The number of redirects
# TYPE probe_http_redirects gauge
probe_http_redirects 0
# HELP probe_http_ssl Indicates if SSL was used for the final redirect
# TYPE probe_http_ssl gauge
probe_http_ssl 1
# HELP probe_http_status_code Response HTTP status code
# TYPE probe_http_status_code gauge
probe_http_status_code 200
# HELP probe_http_version Returns the version of HTTP of the probe response
# TYPE probe_http_version gauge
probe_http_version 1.1
# HELP probe_ip_protocol Specifies whether probe ip protocol is IP4 or IP6
# TYPE probe_ip_protocol gauge
probe_ip_protocol 4
# HELP probe_ssl_earliest_cert_expiry Returns earliest SSL cert expiry in
    unixtime
# TYPE probe_ssl_earliest_cert_expiry gauge
probe_ssl_earliest_cert_expiry 1.522039491e+09
# HELP probe_success Displays whether or not the probe was a success
# TYPE probe_success gauge
probe_success 1
```

- 除了 `probe_success`，还有**一批对调试有用的指标**：**状态码、HTTP 版本、以及请求各阶段的耗时**（`resolve` / `connect` / `tls` / `processing` / `transfer`）。
- **http 探测有很多选项**，既能影响请求如何发出，也能影响响应是否被视为成功：**你可以指定 HTTP 认证、header、POST body，然后在响应里检查状态码、HTTP 版本和 body 是否可接受。**

**自定义 module 例子**：测试 `http://www.robustperception.io` 的用户最终被重定向到 HTTPS、状态码 200、且 body 里有 "Prometheus"：

```yaml
  http_200_ssl_prometheus:
    prober: http
    http:
      valid_status_codes: [200]
      fail_if_not_ssl: true
      fail_if_not_matches_regexp:
        - Prometheus
```

> [!warning] 不能通过 URL 参数覆盖 module（p201）
> **不可能通过 URL 参数覆盖 module，因为那会导致 Blackbox exporter 变成一个开放代理（open proxy）**¹⁷，**并且会混淆 Prometheus 与 exporter 之间的职责划分。**
>
> 脚注 15：**假定你有可用的 IPv6；没有的话加 `preferred_ip_protocol: ip4`。**
> 脚注 16：**除非配置了 `no_follow_redirects`。**（Blackbox exporter 会跟随 HTTP 重定向，但**并非所有特性在重定向中都完美工作**。）
> 脚注 17：**从安全角度看那是不明智的。**
> 脚注 14：**`http_2xx` module 顺带说一下：如果你不提供 module 作为 URL 参数，它就是默认的 module 名。**
> 脚注 13：**你甚至可以包含 URL 参数，只要它们被适当编码。**

- **http 探测是 Blackbox exporter 里最可配置的探测**（文档列出了所有选项）。**虽然灵活，但 Blackbox exporter 无法处理所有可能的用例 —— 它归根结底是一个相对简单的 HTTP 探测。如果需要更复杂的东西，你可能需要自己写 exporter，或利用已有的 exporter，如 WebDriver exporter（它模拟浏览器访问 URL）。**

##### 10.4.4 DNS（p202）

> **dns 探测主要用于测试 DNS 服务器。例如检查你所有的 DNS 副本都在返回结果。**

**测试 DNS 服务器是否通过 TCP 响应**¹⁸：

```yaml
  dns_tcp:
    prober: dns
    dns:
      transport_protocol: "tcp"
      query_name: "www.prometheus.io"
```

> 重启后访问 `http://localhost:9115/probe?module=dns_tcp&target=8.8.8.8` 检查 **Google 的公共 DNS 服务**¹⁹ 是否通过 TCP 工作。
> **注意：target URL 参数是被与之通信的那个 DNS server，而 `query_name` 是发送给该 DNS server 的 DNS 请求。这与运行 `dig -tcp @8.8.8.8 www.prometheus.io` 是一样的。**
> **对 dns prober，target URL 参数是一个 IP 地址或主机名，后跟冒号，再跟端口号。你也可以只给 IP 地址或主机名，此时使用标准 DNS 端口 53。**

**检查 MX 记录是否还在**²⁰：

```yaml
  dns_mx_present_rp_io:
    prober: dns
    dns:
      query_name: "robustperception.io"
      query_type: "MX"
      validate_answer_rrs:
        fail_if_not_matches_regexp:
          - ".+"
```

> **注意：由于 `query_name` 是按 module 指定的，你需要为每一个想检查的域名各建一个 module。**
> 作者这里用 8.8.8.8 是因为 Google 公共 DNS 是个公共 DNS 解析器，**但你也可以用本地解析器。**
>
> 脚注 18：**虽然 DNS 通常用 UDP，但在大响应等情况下它也可以用 TCP。不幸的是许多站点运营者没意识到这点，把 53 端口（DNS 端口）上的 TCP 给封了。**
> 脚注 19：**它的 IP 是 8.8.8.8、8.8.4.4、2001:4860:4860::8888、2001:4860:4860::8844。**
> 脚注 20：**MX = Mail eXchanger，用于邮件。**
> 脚注 21：作者是从这两个 RFC 学的 DNS；它们有点过时，但仍能让你对 DNS 如何运作有个好感觉 → **推荐 RFC 1034 与 1035**，或 **DNS and BIND**（Paul Albitz、Cricket Liu，O'Reilly）。

> [!tip] dns 探测 vs 其它探测（p202）
> **除了测试 DNS 服务器，你也可以用 dns 探测确认 DNS 解析返回了特定结果。但通常你想更进一步，与返回的服务通过 HTTP、TCP 或 ICMP 通信 —— 那种情况下，用那几种探测之一更合适，因为 DNS 检查是白送的。**

##### 10.4.5 Prometheus Configuration（p203）

**问题**：Blackbox exporter 在 `/probe` 端点上接受 module 与 target URL 参数。你可以用 p146 "How to Scrape" 讲过的 `params` 和 `metrics_path` 在 scrape config 里提供它们，**但那意味着每个 target 一个 scrape config —— 这会很笨重，因为你无法利用 Prometheus 的服务发现能力。**

> [!note] 好消息：可以复用服务发现（p203）
> 1. **`__param_<name>` 标签可用来在 relabelling 中提供 URL 参数**；
> 2. **`instance` 与 `__address__` 标签是分离的**（见 p143 "job, instance, and `__address__`"），**所以你可以让 Prometheus 与 Blackbox exporter 通信，同时让 `instance` 标签是你真正的 target。**

**Example 10-9：检查几个网站是否可用**

```yaml
scrape_configs:
 - job_name: blackbox
   metrics_path: /probe
   params:
     module: [http_2xx]
   static_configs:
    - targets:
       - http://www.prometheus.io
       - http://www.robustperception.io
       - http://demo.robustperception.io
   relabel_configs:
    - source_labels: [__address__]
      target_label: __param_target
    - source_labels: [__param_target]
      target_label: instance
    - target_label: __address__
      replacement: 127.0.0.1:9115
```

**拆解**：

| 部分 | 说明 |
|---|---|
| `job_name` / `metrics_path` / `params` | 一个默认 job 标签、自定义路径、一个 URL 参数 |
| `static_configs` | 三个将被探测的网站 |
| **relabel 1** | **`__address__` 标签变成 target URL 参数** |
| **relabel 2** | **同时变成 `instance` 标签**。此时 `instance` 与 target URL 参数都有你想要的值，但 `__address__` 仍是个 URL 而不是 Blackbox exporter |
| **relabel 3** | **把 `__address__` 设为本地 Blackbox exporter 的 host 和 port** |

- 跑起来后，Target 状态页（图 10-2）会显示：endpoint 带有所需的 URL 参数，而 instance 标签是那个 URL。

> [!warning] State 为 UP ≠ 探测成功（p205 原文方框，必考）
> **Blackbox exporter 的 State 是 UP，并不意味着探测成功了 —— 它只表示 Blackbox exporter 被成功抓取了。**²² **你需要检查 `probe_success` 是否为 1。**
> 脚注 22：**事实上，图 10-2 中对 `http://www.prometheus.io` 的探测就是失败的**，因为作者的机器 IPv6 配置有问题。

**这个方式不限于 `static_configs`** —— 你可以用任何其它服务发现机制（见 Ch8）。例如基于 Example 8-17（抓取 Consul 里注册的所有节点的 Node exporter），**Example 10-10 检查 Consul 里注册的所有节点的 SSH 是否在响应**：

**Example 10-10：检查 Consul 中所有节点的 SSH**

```yaml
scrape_configs:
 - job_name: node
   metrics_path: /probe
   params:
     module: [ssh_banner]
   consul_sd_configs:
    - server: 'localhost:8500'
   relabel_configs:
    - source_labels: [__meta_consul_address]
      regex: '(.*)'
      replacement: '${1}:22'
      target_label: __param_target
    - source_labels: [__param_target]
      target_label: instance
    - target_label: __address__
      replacement: 127.0.0.1:9115
```

> **这种方式的威力在于：你可以复用服务发现，不只是抓取 `/metrics`，还能对你的应用做 blackbox 监控。**

##### 10.4.6 Blackbox Timeouts（p206）

> [!note] 超时是自动的（p206）
> **你可能会想知道如何为探测配置超时。好消息是：Blackbox prober 会根据 Prometheus 里的 `scrape_timeout` 自动确定超时。**
> **Prometheus 每次抓取都会发送一个名为 `X-Prometheus-Scrape-Timeout-Seconds` 的 HTTP header。Blackbox exporter 用它作为超时，再减去一个 buffer**²³。
> **最终效果是：当 target 变慢时，Blackbox exporter 通常会返回一些对调试有用的指标，而不是整个抓取失败。**
> **你可以用 `blackbox.yml` 里的 `timeout` 字段进一步缩短超时。**
>
> 脚注 23：**该 buffer 由 `--timeout-offset` 命令行标志指定。**

> [!question] 第 10 章自测
> 1. 为什么"每个应用实例一个 exporter"？故障域对齐是什么意思？
> 2. 为什么告警 Consul 挂了要同时检查 `up` 和 `consul_up`？
> 3. 为什么集群成员数这类指标要从每个成员暴露而不是只从 leader？
> 4. HAProxy exporter 与 MySQLd exporter 在"指标默认开关"上采取了哪两种相反策略？
> 5. Blackbox-style / SNMP-style exporter 与通常 exporter 的根本区别是什么？职责怎么划分？
> 6. ICMP 探测为什么需要 sudo？为什么 ping 能通但 Blackbox exporter 会失败？
> 7. 为什么给 google.com 做 icmp 探测会走 IPv6 并失败？怎么修？debug 怎么看？
> 8. `ssh_banner` 为什么优于 `tcp_connect`？`probe_failed_due_to_regex` 是什么？
> 9. Blackbox exporter 的 Prometheus 配置三步 relabel 分别在做什么？为什么 State=UP 不代表探测成功？
> 10. Blackbox 探测的超时怎么确定？用了哪个 HTTP header？

### 第 11 章 Working with Other Monitoring Systems（p207）

> [!abstract] 本章主线
> 理想世界里你所有应用都直接暴露 Prometheus 指标，但这大概不是你所在的世界。**你可能已经有别的监控系统在用，而某天一次性大切换到 Prometheus 并不现实。**
> 好消息：**在 Prometheus 的数百个 exporter 中，有几个能把其它监控系统的数据转换成 Prometheus 格式。** 虽然你的理想终点是完全迁到 Prometheus，**这些 exporter 在你仍在过渡期时非常有用**。

#### 11.1 Other Monitoring Systems（p207）

**兼容性光谱**（从"几乎零成本"到"相当费劲"）：

| 系统 | 兼容程度 | 说明 |
|---|---|---|
| **InfluxDB** | **数据模型与 Prometheus 相当相似** → 几乎零成本 | 你的应用可以**把 InfluxDB line protocol 推给 InfluxDB exporter**，然后被 Prometheus 抓取 |
| **collectd** | **没有标签，但可以自动转换** | 用 **collectd exporter** 无需额外配置就能把它的指标转成"还行"的 Prometheus 指标。**从 5.7 版本起，collectd 甚至通过 Write Prometheus 插件原生支持** |
| **Graphite** | **传统上不支持 key-value 标签**¹ → 需配置 | 用 **Graphite exporter** 从它使用的点分字符串中抽取标签 |
| **StatsD** | **数据模型基本与 Graphite 相同** | **StatsD 用的是事件（events）而不是指标**，所以 **StatsD exporter 把事件聚合成指标，也能抽取标签** |
| **JMX（Java/JVM）** | **标准，但用法因应用而异** | **JMX exporter 有还行的默认值，但鉴于 mBean 结构缺乏标准化，唯一理智的配置方式是用正则表达式。** 好消息：提供了各种示例配置，且 **JMX exporter 打算作为 Java agent 运行，所以你不必管理一个独立的 exporter 进程** |
| **SNMP** | **数据模型其实相当接近 Prometheus，用 MIB² 可以自动生成指标** | **坏消息有两条**：① **厂商的 MIB 往往不是免费可得的**，你得自己弄到 MIB，并用 SNMP exporter 自带的 generator 把 MIB 转成它能理解的形式；② **许多厂商遵循 SNMP 规范的字面而非精神**，所以**有时需要额外配置和/或用 PromQL 做处理** |
| **SaaS 监控系统**（CloudWatch / NewRelic / Pingdom exporter） | 可抽取指标 | **要注意：它们访问的 API 可能有速率限制和财务成本** |
| **NRPE**（Nagios Remote Program Execution） | **SNMP/Blackbox 风格** exporter | **NRPE 是在远程机器上运行 Nagios check 的方式。** 虽然 Nagios 式监控里的许多 check 可以被 Node exporter 和其它 exporter 的指标取代，你可能有些**自定义 check 比较难迁移** → **NRPE exporter 给你一个过渡选项**，之后可以把这些 check 转成别的方案（如 p122 的 textfile collector） |

> 脚注 1：**不过 1.1.0 版本最近加入了 tags，也就是 key-value 标签。**
> 脚注 2：**MIB = Management Information Base**，基本上是 SNMP 对象的 schema。

> [!warning] SNMP 的两个实践要点（p208-209 原文方框）
> **SNMP 是一个非常"话多"的网络协议。建议把 SNMP exporter 尽量放得离它所监控的网络设备近一些，以缓解这一点。**
> 此外，**许多 SNMP 设备能说 SNMP 协议，但无法在合理的时间范围内返回指标** —— **你需要在"请求哪些指标"上有所节制，并在 `scrape_interval` 上慷慨一些。**
>
> 另外：**SNMP exporter 是 Blackbox/SNMP 风格的 exporter（见 p177 "Blackbox"），所以与几乎所有其它 exporter 不同，你通常是"每个 Prometheus 一个"，而不是"每个应用实例一个"。**

> [!note] 集成不限于独立 exporter（p209）
> 还有与流行插桩系统的集成，如 **Dropwizard metrics**³（脚注 3：**以前叫 Yammer metrics**）。
> **Java 客户端有一个集成，可以通过 Dropwizard metrics 的 reporting 特性从中拉取指标，然后它们会与你已有的直接插桩一起出现在 `/metrics` 上。**
> **Dropwizard 也能通过 JMX 暴露指标。如果可能（即你能控制代码库），你应该优先用 Java 客户端的 Dropwizard 集成而不是 JMX —— 因为走 JMX 开销更高且需要更多配置。**

#### 11.2 InfluxDB（p209）

- **InfluxDB exporter 接受 InfluxDB 0.9.0 版本中加入的 InfluxDB line protocol。该协议工作在 HTTP 之上，所以同一个 TCP 端口既能接受写入，也能提供 `/metrics`。**

**Example 11-1：下载并运行 InfluxDB exporter**

```bash
hostname $ wget https://github.com/prometheus/influxdb_exporter/releases/download/
    v0.1.0/influxdb_exporter-0.1.0.linux-amd64.tar.gz
hostname $ tar -xzf influxdb_exporter-0.1.0.linux-amd64.tar.gz
hostname $ cd influxdb_exporter-0.1.0.linux-amd64/
hostname $ ./influxdb_exporter
INFO[0000] Starting influxdb_exporter (version=0.1.0, branch=HEAD,
    revision=4d30f926a4d82f9db52604b0e4d10396a2994360)  source="main.go:258"
INFO[0000] Build context (go=go1.8.3, user=root@906a0f6cc645,
    date=20170726-15:10:21)  source="main.go:259"
INFO[0000] Listening on :9122                            source="main.go:297"
```

**手工发一个带标签的指标**：

```bash
curl -XPOST 'http://localhost:9122/write' --data-binary \
    'example_metric,foo=bar value=43 1517339868000000000'
```

访问 `http://localhost:9122/metrics`，输出中会有：

```
# HELP example_metric InfluxDB Metric
# TYPE example_metric untyped
example_metric{foo="bar"} 43
```

> [!warning] push → pull 转换的核心挑战：时间戳（p210，必背）
> **你会注意到你发送给 exporter 的时间戳没有被暴露出来。**
> **`/metrics` 暴露时间戳的有效用例非常少，因为抓取本意是"同步地收集代表抓取时刻应用状态的指标"。** 而与其它监控系统打交道时往往不是这样，用时间戳本来是合理的。
> - **在写作时，只有 Java 客户端库支持 custom collectors 的时间戳。**
> - **当指标不带时间戳被导出时，Prometheus 会使用抓取发生的时刻。**
> - **InfluxDB exporter 会在几分钟后把这个数据点垃圾回收掉并停止暴露它。**
> **这些就是你从 push 转换到 pull 时面临的挑战。另一方面，从 pull 转换到 push 则相当简单**（如 Example 4-13 所示）。

**Example 11-2：抓取本地 InfluxDB exporter**

```yaml
global:
  scrape_interval: 10s
scrape_configs:
 - job_name: application_name
   static_configs:
    - targets:
      - localhost:9122
```

#### 11.3 StatsD（p210）

> [!note] 定位
> **StatsD 接收事件并随时间把它们聚合成指标。**
> **你可以把"向 StatsD 发送一个事件"想成"对一个 counter 调用 `inc`，或对一个 summary 调用 `observe`"。**
> **StatsD exporter 正是做这件事 —— 把你的 StatsD 事件转换成 Prometheus 客户端库的指标与插桩调用。**

**Example 11-3：下载并运行 StatsD exporter**

```bash
hostname $ wget https://github.com/prometheus/statsd_exporter/releases/download/
    v0.6.0/statsd_exporter-0.6.0.linux-amd64.tar.gz
hostname $ tar -xzf statsd_exporter-0.6.0.linux-amd64.tar.gz
hostname $ cd statsd_exporter-0.6.0.linux-amd64/
hostname $ ./statsd_exporter
INFO[0000] Starting StatsD -> Prometheus Exporter (version=0.6.0, branch=HEAD,
    revision=3fd85c92fc0d91b3c77bcb1a8b2c7aa2e2a99d04)  source="main.go:149"
INFO[0000] Build context (go=go1.9.2, user=root@29b80e16fc07,
    date=20180117-17:45:48)  source="main.go:150"
INFO[0000] Accepting StatsD Traffic: UDP :9125, TCP :9125  source="main.go:151"
INFO[0000] Accepting Prometheus Requests on :9102        source="main.go:152"
```

- **由于 StatsD 使用自定义 TCP 与 UDP 协议，发送事件的端口与抓取 `/metrics` 的端口不同**（9125 vs 9102）。

**手工发送**⁴：

```bash
echo 'example_gauge:123|g' | nc localhost 9125
```

→ `http://localhost:9102/metrics` 上：

```
# HELP example_gauge Metric autogenerated by statsd_exporter.
# TYPE example_gauge gauge
example_gauge 123
```

也可以发 counter 递增与 summary/histogram 观测：

```bash
echo 'example_counter_total:1|c' | nc localhost 9125
echo 'example_latency_total:20|ms' | nc localhost 9125
```

> [!warning] 单位陷阱（p211）
> **StatsD 协议没有被完整规定；许多实现只支持整数值。虽然 StatsD exporter 没有这个限制，但要注意许多指标不会是你习惯的 Prometheus 基本单位。**
> 脚注 4：**`nc` 是个好用的网络工具，全名 netcat**，没有的话可能需要安装。

**抽取标签**：StatsD 常与 **Graphite 点分字符串**表示法一起使用，**位置表示含义**。例如 `app.http.requests.eu-west-1./foo` 在 Prometheus 里相当于 `app_http_requests_total{region="eu-west-1",path="/foo"}`。为此你需要提供一个 **mapping 文件 `mapping.yml`**：

```yaml
mappings:
- match: app.http.requests.*.*
  name: app_http_requests_total
  labels:
    region: "${1}"
    path: "${2}"
```

然后：

```bash
./statsd_exporter -statsd.mapping-config mapping.yml
```

```bash
echo 'app.http.requests.eu-west-1./foo:1|c' | nc localhost 9125
echo 'app.http.requests.eu-west-1./bar:1|c' | nc localhost 9125
```

→ `/metrics` 上：

```
# HELP app_http_requests_total Metric autogenerated by statsd_exporter.
# TYPE app_http_requests_total counter
app_http_requests_total{path="/bar",region="eu-west-1"} 1
app_http_requests_total{path="/foo",region="eu-west-1"} 1
```

> **Graphite exporter 有类似的机制把点分字符串转成标签。**

> [!tip] 什么时候你会一直留着 StatsD exporter（p211）
> **即使你完成了向 Prometheus 的迁移，如果你用 PHP、Perl 这类语言写 web 应用，你可能仍会继续跑 StatsD exporter。**
> 正如 p64 "Multiprocess with Gunicorn" 提到的，**Prometheus 假定"多线程 + 长生命周期进程"模型**。而 **PHP 这类语言你通常是多进程使用，而且进程往往只活一个 HTTP 请求**。
> **虽然 Python 客户端用于多进程部署的那种方案对典型的 PHP 部署理论上也可行，但你可能会发现 StatsD exporter 更实用。** 这个领域还有 **prom-aggregation-gateway**。

> [!note] 作者的推荐（p212，必背）
> **对于 InfluxDB、Graphite、StatsD、collectd 这些"把 push 转成 pull"的 exporter，我建议你每个应用实例配一个，并且与应用具有相同的生命周期。**
> **你应该在启动、停止、重启应用实例的同时启动、停止、重启该 exporter。**
> 好处：**更易管理、避免标签变化带来的问题、并防止 exporter 成为瓶颈**⁵。
>
> 脚注 5：**Prometheus 存在的原因之一，就是 SoundCloud 曾遇到的"极多应用向一个 StatsD 发送"的扩展性问题。**

### 第 12 章 Writing Exporters（p213）

> [!abstract] 本章主线
> 有时你既无法给应用加直接插桩，也找不到现成 exporter → **你得自己写一个。**
> **好消息：exporter 写起来相对容易。难的是搞清楚应用暴露的那些指标到底是什么意思。** —— **单位常常未知，文档就算存在也可能含糊。**

#### 12.1 Consul Telemetry（p213）

**任务**：写一个小的 Consul exporter 来演示这个过程。（p169 看到的 Consul exporter 0.6.0 缺少**新加入的 telemetry API** 的指标¹。）

> 脚注 1：**这些指标很可能会出现在 0.7.0 版本的 Consul exporter 里。**
> **你可以用任何语言写 exporter，但大多数是 Go 写的**，本章就用 Go。**你会发现少量 Python 写的，以及更少的 Java 写的。**

- 访问 `http://localhost:8500/v1/agent/metrics` 可看到要处理的 JSON 输出（类似 Example 12-1）。**方便的是，Consul 提供了 Go 库，你不必自己解析 JSON。**

**Example 12-1：Consul agent 指标输出的（精简）示例**

```json
{
  "Timestamp": "2018-01-31 14:42:10 +0000 UTC",
  "Gauges": [
    {
        "Name": "consul.autopilot.failure_tolerance",
        "Value": 0,
        "Labels": {}
    }
  ],
  "Points": [],
  "Counters": [
    {
        "Name": "consul.raft.apply",
        "Count": 1,
        "Sum": 1, "Min": 1, "Max": 1, "Mean": 1, "Stddev": 0,
        "Labels": {}
    }
  ],
  "Samples": [
    {
        "Name": "consul.fsm.coordinate.batch-update",
        "Count": 1,
        "Sum": 0.13156799972057343,
        "Min": 0.13156799972057343, "Max": 0.13156799972057343,
        "Mean": 0.13156799972057343, "Stddev": 0,
        "Labels": {}
    }
  ]
}
```

**分析过程（这是写 exporter 的真正难点，值得学）**：

| 步骤 | 结论 |
|---|---|
| 1 | **你很走运：Consul 已经替你把 counter 和 gauge 分开了**² |
| 2 | **Samples 看起来可以用 `Count` 和 `Sum` 放进一个 summary 指标** |
| 3 | **再看一遍所有 Samples，作者怀疑它们在跟踪延迟。翻文档确认它们是 timers** → 对应 Prometheus 的 **Summary**（见 p48 "The Summary"） |
| 4 | **timers 全是毫秒单位 → 可以转换成秒**³ |
| 5 | **JSON 有 labels 字段但没有使用 → 可以忽略** |
| 6 | **除此之外唯一要做的：确保指标名中的任何非法字符被净化（sanitised）** |

> 脚注 2：**仅仅因为某个东西叫 counter，不代表它就是 counter。例如 Dropwizard 的 counter 可以下降**，所以**取决于该 counter 在实践中怎么用，它在 Prometheus 术语里可能是 counter、gauge 或 untyped**。
> 脚注 3：**如果只有一部分 Samples 是 timer，你就得在"照原样暴露"与"维护一个哪些指标是延迟、哪些不是的清单"之间做选择。**

**Example 12-2：`consul_metrics.go`（Go 写的 Consul exporter）**

```go
package main
import (
  "log"
  "net/http"
  "regexp"
  "github.com/hashicorp/consul/api"
  "github.com/prometheus/client_golang/prometheus"
  "github.com/prometheus/client_golang/prometheus/promhttp"
)
var (
  up = prometheus.NewDesc(
    "consul_up",
    "Was talking to Consul successful.",
    nil, nil,
  )
  invalidChars = regexp.MustCompile("[^a-zA-Z0-9:_]")
)
type ConsulCollector struct {
}
// Implements prometheus.Collector.
func (c ConsulCollector) Describe(ch chan<- *prometheus.Desc) {
  ch <- up
}
// Implements prometheus.Collector.
func (c ConsulCollector) Collect(ch chan<- prometheus.Metric) {
  consul, err := api.NewClient(api.DefaultConfig())
  if err != nil {
    ch <- prometheus.MustNewConstMetric(up, prometheus.GaugeValue, 0)
    return
  }
  metrics, err := consul.Agent().Metrics()
  if err != nil {
    ch <- prometheus.MustNewConstMetric(up, prometheus.GaugeValue, 0)
    return
  }
  ch <- prometheus.MustNewConstMetric(up, prometheus.GaugeValue, 1)
  for _, g := range metrics.Gauges {
    name := invalidChars.ReplaceAllLiteralString(g.Name, "_")
    desc := prometheus.NewDesc(name, "Consul metric "+g.Name, nil, nil)
    ch <- prometheus.MustNewConstMetric(
        desc, prometheus.GaugeValue, float64(g.Value))
  }
  for _, c := range metrics.Counters {
    name := invalidChars.ReplaceAllLiteralString(c.Name, "_")
    desc := prometheus.NewDesc(name+"_total", "Consul metric "+c.Name, nil, nil)
    ch <- prometheus.MustNewConstMetric(
        desc, prometheus.CounterValue, float64(c.Count))
  }
  for _, s := range metrics.Samples {
    // All samples are times in milliseconds, we convert them to seconds below.
    name := invalidChars.ReplaceAllLiteralString(s.Name, "_") + "_seconds"
    countDesc := prometheus.NewDesc(
        name+"_count", "Consul metric "+s.Name, nil, nil)
    ch <- prometheus.MustNewConstMetric(
        countDesc, prometheus.CounterValue, float64(s.Count))
    sumDesc := prometheus.NewDesc(
        name+"_sum", "Consul metric "+s.Name, nil, nil)
    ch <- prometheus.MustNewConstMetric(
        sumDesc, prometheus.CounterValue, s.Sum/1000)
  }
}
func main() {
  c := ConsulCollector{}
  prometheus.MustRegister(c)
  http.Handle("/metrics", promhttp.Handler())
  log.Fatal(http.ListenAndServe(":8000", nil))
}
```

运行：

```bash
go get -d -u github.com/hashicorp/consul/api
go get -d -u github.com/prometheus/client_golang/prometheus
go run consul_metrics.go
```

`http://localhost:8000/metrics` 上会看到：

```
# HELP consul_autopilot_failure_tolerance Consul metric
    consul.autopilot.failure_tolerance
# TYPE consul_autopilot_failure_tolerance gauge
consul_autopilot_failure_tolerance 0
# HELP consul_raft_apply_total Consul metric consul.raft.apply
# TYPE consul_raft_apply_total counter
consul_raft_apply_total 1
# HELP consul_fsm_coordinate_batch_update_seconds_count Consul metric
    consul.fsm.coordinate.batch-update
# TYPE consul_fsm_coordinate_batch_update_seconds_count counter
consul_fsm_coordinate_batch_update_seconds_count 1
# HELP consul_fsm_coordinate_batch_update_seconds_sum Consul metric
    consul.fsm.coordinate.batch-update
# TYPE consul_fsm_coordinate_batch_update_seconds_sum counter
consul_fsm_coordinate_batch_update_seconds_sum 1.3156799972057343e-01
```

#### 12.2 Custom Collectors（p217）

> [!note] 直接插桩 vs custom collector
> **直接插桩时，客户端库接收插桩事件并随时间跟踪指标的值。** 客户端库为此提供 **counter、gauge、summary、histogram** 四种指标，**它们都是 collector 的例子**。**在抓取时刻，registry 里的每个 collector 被 collect（即被请求它的指标）**，这些指标随后由 `/metrics` 的抓取返回。**Counter 与其它三个标准指标类型永远只返回一个 metric family。**
>
> **如果你不想用直接插桩，而是想从别的来源提供指标，你就用 custom collector —— 即任何不是那标准四种之一的 collector。**
> - **Custom collector 可以返回任意数量的 metric family。**
> - **Collection 发生在 `/metrics` 的每一次抓取上，其中每次 collection 都是来自一个 collector 的指标的一致快照（consistent snapshot）。**

**Go 里的要求**：**你的 collector 必须实现 `prometheus.Collector` 接口** —— 即必须是**带有特定签名的 `Describe` 与 `Collect` 方法的对象**。

**`Describe` 方法**（p217）：
- **返回它将产出的指标的描述**，特别是**指标名、标签名与 help 字符串**。
- **`Describe` 在注册时被调用，用于避免重复的指标注册。**
- **一个 exporter 的指标有两类**：**① 事先知道名字与标签的；② 只在抓取时刻才能确定的。**
  本例中 **`consul_up` 是事先知道的**，所以你可以**用 `NewDesc` 一次性创建它的 Desc 并通过 `Describe` 提供**；**所有其它指标是抓取时动态生成的，所以无法包含进来**。

> [!warning] Go 客户端的硬性要求（p218 原文方框）
> **Go 客户端要求 `Describe` 至少提供一个 Desc。如果你所有指标都是动态的，你可以提供一个 dummy Desc 来绕过这一点。**

**`Collect` 方法是核心**（p218）：**在这个方法里你从你正在打交道的应用实例取所有需要的数据，按需处理，然后把指标发回客户端库。**
- 本例中你需要**连接 Consul 然后取它的指标**。**如果出错，`consul_up` 返回 0**；**否则，一旦我们知道这次 collection 会成功，它就返回 1。**
- **"有时才返回某个指标"在 PromQL 里很难处理**⁴（脚注 4：见 p251 "or operator"）；**有 `consul_up` 让你能对"与 Consul 通信有问题"告警，这样你就知道事情不对劲了。**

**`MustNewConstMetric` 的三种值类型**（p218）：

| 类型 | 用途 |
|---|---|
| `GaugeValue` | gauge |
| `CounterValue` | counter |
| `UntypedValue` | **用于你不确定某个指标是 counter 还是 gauge 的情况。这在直接插桩中不可能出现，但来自其它监控/插桩系统的指标类型不清晰、且难以确定，这并不罕见** |

**处理 gauges**：**指标名中的非法字符（如点和连字符）被转成下划线。一个 Desc 被即时创建，并立即用于一个 `MustNewConstMetric`。**
**处理 counters 类似，只是给指标名加上 `_total` 后缀。**

**处理 `metrics.Samples`**（p219）：
> **虽然 samples 是一个 Prometheus summary，但 Go 客户端目前不支持在 `MustNewConstMetric` 里用 summary。替代做法是：用两个 counter 来模拟它。**
> 给指标名追加 `_seconds`，并把 **sum 除以 1000 以从毫秒转成秒**。

> [!warning] 整数除法的精度陷阱（p219 原文方框，很实用）
> 这里 `s.Sum` 是个 `float64`，**但你在对整数做除法时必须小心，以免不必要地损失精度**：
> - ✅ **`float64(sum)/1000`** —— **先转成浮点再除**，这是你想要的；
> - ❌ **`float64(sum/1000)`** —— **先把整数值除以 1000，丢掉三位精度**。

**注册与暴露**（p219-220）：
- **custom collector 对象被实例化并注册到 default registry，方式与直接插桩的指标完全一样**：`prometheus.MustRegister(c)`。
- **暴露用通常的方式**（见 p67 "Go"）：`http.Handle("/metrics", promhttp.Handler())`。

> [!note] 简化说明与丢弃的字段（p220）
> **这当然是个简化的例子。现实中你会有某种方式配置要与之通信的 Consul server（如命令行标志），而不是依赖客户端的默认值。你还会跨抓取复用客户端，并允许指定客户端的各种认证选项。**
> **`min`、`max`、`mean`、`stddev` 被丢弃了，因为它们不太有用。** —— **你可以用 sum 和 count 算出 mean；而 `min`、`max`、`stddev` 不可聚合，而且你不知道它们是在什么时间段上测的。**

> [!tip] default registry 的额外好处（p220）
> **由于使用了 default registry，结果里会包含 `go_` 和 `process_` 指标。它们提供关于 exporter 自身性能的信息，可用于检测诸如文件描述符泄漏（用 `process_open_fds`）之类的问题。这让你不必为了这些指标再单独抓取该 exporter。**
> **唯一你不会用 default registry 的情况是写 Blackbox/SNMP 风格的 exporter**（需要对 URL 参数做某种解释，而 collector 无法访问一次抓取的 URL 参数）。**那种情况下你也要抓取该 exporter 的 `/metrics` 来监控它自身**⁷。

**Example 12-3：等价的 Python 3 版本**（差别：**Python 有 `SummaryMetricFamily` 可以直接表示 summary，而不必用两个独立 counter 模拟**。另外 **Python 客户端没有 Go 客户端那么多的健全性检查，所以你要更小心一点**）

```python
import json
import re
import time
from urllib.request import urlopen
from prometheus_client.core import GaugeMetricFamily, CounterMetricFamily
from prometheus_client.core import SummaryMetricFamily, REGISTRY
from prometheus_client import start_http_server
def sanitise_name(s):
    return re.sub(r"[^a-zA-Z0-9:_]", "_", s)
class ConsulCollector(object):
  def collect(self):
    out = urlopen("http://localhost:8500/v1/agent/metrics").read()
    metrics = json.loads(out.decode("utf-8"))
    for g in metrics["Gauges"]:
      yield GaugeMetricFamily(sanitise_name(g["Name"]),
          "Consul metric " + g["Name"], g["Value"])
    for c in metrics["Counters"]:
      yield CounterMetricFamily(sanitise_name(c["Name"]) + "_total",
          "Consul metric " + c["Name"], c["Count"])
    for s in metrics["Samples"]:
      yield SummaryMetricFamily(sanitise_name(s["Name"]) + "_seconds",
          "Consul metric " + s["Name"],
          count_value=c["Count"], sum_value=s["Sum"] / 1000)
if __name__ == '__main__':
  REGISTRY.register(ConsulCollector())
  start_http_server(8000)
  while True:
    time.sleep(1)
```

> ⚠️ **原文 bug 标注**：Example 12-3 的 `SummaryMetricFamily` 用了 **`count_value=c["Count"]`**，但此处循环变量是 `s`（应为 `s["Count"]`），`c` 是上一个循环的残留变量。**这是原书代码的笔误，照抄原文并在此标注。**

#### 12.3 Labels（p221）

要提供标签：**在 `Desc` 里指定标签名，然后在 `MustNewConstMetric` 里指定标签值。**

**要暴露 `example_gauge{foo="bar", baz="small"}` 与 `example_gauge{foo="quu", baz="far"}`**：

```go
func (c MyCollector) Collect(ch chan<- prometheus.Metric) {
  desc := prometheus.NewDesc(
    "example_gauge",
    "A help string.",
    []string{"foo", "baz"}, nil,
  )
  ch <- prometheus.MustNewConstMetric(
    desc, prometheus.GaugeValue, 1, "bar", "small")
  ch <- prometheus.MustNewConstMetric(
    desc, prometheus.GaugeValue, 2, "quu", "far")
}
```

- **你可以逐条提供每条时间序列。registry 会负责把属于同一 metric family 的所有时间序列在 `/metrics` 输出里组合到一起。**

> [!warning] help 字符串必须一致（p222 原文方框）
> **所有同名指标的 help 字符串必须完全相同。提供不同的 Desc 会导致抓取失败。**

**Python 客户端的做法稍有不同 —— 你先组装好 metric family，然后返回它**（虽然听起来更费事，实践中通常投入相当）：

```python
class MyCollector(object):
  def collect(self):
    mf = GaugeMetricFamily("example_gauge", "A help string.",
        labels=["foo", "baz"])
    mf.add_metric(["bar", "small"], 1)
    mf.add_metric(["quu", "far"], 2)
    yield mf
```

#### 12.4 Guidelines（p222）

> [!note] 定位
> **直接插桩往往相当黑白分明，写 exporter 则往往模糊并涉及工程取舍。** 你是想**付出大量持续投入来产出完美指标**，还是做**足够好且无需维护**的东西？**写 exporter 更像是一门艺术而非科学。**

**准则清单（必背）**：

| # | 准则 |
|---|---|
| 1 | **尽量遵循指标命名实践** —— 特别是**避免使用 `_count`、`_sum`、`_total`、`_bucket`、`_info` 后缀**，除非该时间序列本就属于"应当包含此类时间序列"的指标 |
| 2 | **常常不可能或不切实际地确定一批指标是 gauge 还是 counter，或者是混合的。若是混合的，应标记为 `untyped`，而不是用 gauge 或 counter（那样是错的）。** 如果某指标是 counter，**别忘加 `_total` 后缀** |
| 3 | **在可行的情况下尽量为指标提供单位，至少确保单位出现在指标名里。** 像 Example 12-1 那样还要从指标里推断单位是什么，对任何人都不好玩，你应尽量把这个负担从 exporter 用户身上移除。**秒和字节永远是首选** |
| 4 | **标签的坑**：与直接插桩一样，**基数也是 exporter 的关注点**（原因见 p93 "Cardinality"）。**应避免使用标签高 churn（频繁变化）的指标** |
| 5 | **标签应当在一个指标上形成划分（partition），跨该指标求和或求平均应当有意义**（见 p92 "When to Use Labels"）。**特别要留意"只是该指标其它所有值的总计"的那类时间序列，并把它们移除。** **如果你不确定某个标签在写 exporter 时是否有意义，最安全的做法是不用它** —— 但记住 p93 的 "Table Exception" |
| 6 | **与直接插桩一样，你不应该给你 exporter 出来的所有指标都加上 `env="prod"` 这样的标签 —— 那是 target 标签的职责**（见 p139 "Target Labels"） |
| 7 | **最好向 Prometheus 暴露原始指标，而不是在应用侧做计算。** 例如：有 counter 就没必要暴露 5 分钟速率（你可以用 `rate` 算任意周期）；比值同理，**应丢掉比值、改为暴露分子和分母**。**如果你有一个百分比而没有它的分子与分母，至少把它转成 ratio**⁵ |
| 8 | **除了为统一单位而做的乘除之外，应避免在 exporter 里做数学运算 —— 在 PromQL 里处理原始数据更可取。** 原因：**指标插桩事件之间的竞态会产生伪影（artifacts），尤其是当你用一个指标减另一个时。** **为了降低基数而做的指标相加是可以的，但如果它们是 counter，要确保不会因为其中一些消失而产生虚假的 reset** |
| 9 | **有些指标在 Prometheus 的预期用法下并不那么有用。许多应用暴露机器 RAM、CPU、磁盘这类指标 —— 你不该在你的 exporter 里暴露机器级指标，那是 Node exporter 的职责**⁶。**最小值、最大值、标准差无法被合理地聚合，也应丢弃** |
| 10 | **计划"每个应用实例一个 exporter"**⁷，**并为每次抓取同步取数、不做任何缓存。这让服务发现与抓取调度的职责留在 Prometheus。** **注意：并发抓取是可能发生的** |
| 11 | **就像 Prometheus 抓取时会加一个 `scrape_duration_seconds` 指标，你也可以加一个 `myexporter_scrape_duration_seconds` 指标**，表示你的 exporter 从应用拉数据花了多久。**这对性能调试有帮助 —— 你能看出是应用变慢了还是你的 exporter 变慢了。** 像"处理了多少个指标"这类的附加指标也有帮助 |
| 12 | **给 exporter 加直接插桩是有意义的**（在提供核心功能的 custom collector 之外）。例如 **CloudWatch exporter 有一个 `cloudwatch_requests_total` counter 跟踪它发起了多少次 API 调用，因为每次 API 调用都要花钱**。**但这通常只在 Blackbox/SNMP 风格的 exporter 上才会看到** |

> 脚注 5：**并且要确认它确实是个 ratio/percentage —— 指标把这两者搞混的情况并非没有。**
> 脚注 6：**Windows 用户则是 WMI exporter。**
> 脚注 7：**除非在写 Blackbox/SNMP 风格的 exporter，那种情况很罕见。**

> [!question] 第 11-12 章自测
> 1. 为什么 SNMP exporter 是"每个 Prometheus 一个"而不是"每个应用实例一个"？
> 2. push → pull 转换时，时间戳为什么丢失？这带来什么后果？
> 3. 为什么 push→pull 类 exporter 应与被监控应用同生命周期？
> 4. 写 exporter 时"难的部分"是什么？Consul Samples 是怎么被判定为 Summary 的？
> 5. Go 客户端的 `Describe` 何时被调用、作用是什么？全动态指标怎么办？
> 6. `MustNewConstMetric` 有哪三种值类型？`UntypedValue` 什么时候用？
> 7. `float64(sum/1000)` 与 `float64(sum)/1000` 有什么差别？
> 8. 为什么 `min`/`max`/`stddev` 应该被丢弃，而 `mean` 可以算出来？
> 9. exporter 里为什么要暴露 `myexporter_scrape_duration_seconds`？
> 10. exporter 准则第 7 条：为什么不该在应用侧暴露 5 分钟速率或比值？

## Part IV PromQL

> [!abstract] Part IV 主线（第 13–17 章）
> PromQL 是 Prometheus 的查询语言，**不是 SQL**：SQL 在做时间序列计算时表达力不足。PromQL 的关键在于**标签**——既能做任意聚合，也能把不同指标按标签**连接（join）**起来做算术运算。
> 本部分路线：
> 1. **第 13 章** 基础：聚合套路（Gauge / Counter / Summary / Histogram 各自该怎么算）→ 选择器与匹配器 → 瞬时/区间向量 → 时间单位 → offset → HTTP API（query / query_range）。
> 2. **第 14 章** 11 个聚合操作符 + `without` / `by` 两个分组子句。
> 3. **第 15 章** 二元运算符（算术 / 比较 / 逻辑）与**向量匹配**（one-to-one、many-to-one、one-to-many、group_left / group_right）。
> 4. **第 16 章** 函数大全。
> 5. **第 17 章** 记录规则（recording rules），把昂贵表达式预计算。
> 一句话记忆：**先聚合 sum/count，最后一步才做除法或求分位数**。

### 第 13 章 Introduction to PromQL（p227）

> [!tip] 本章定位
> 虽然 PromQL 表达力极强（作者甚至证明过它是图灵完备的¹），但你**大部分需求其实相当简单**，掌握本章的聚合套路就能覆盖 80% 场景。
> ¹ 原书脚注：作者已用两种不同方式证明 PromQL 是图灵完备的，**别在生产环境这么干**。

#### 13.1 Aggregation Basics（p228）

四类指标的聚合方式完全不同，先记住这张总表：

| 指标类型 | 是否先要 rate | 常用聚合 | 能否聚合分位数 | 典型陷阱 |
|---|---|---|---|---|
| Gauge | 否，直接聚合 | `sum` / `avg` / `min` / `max` | 无分位数 | 聚合后 `__name__` 会被去掉 |
| Counter | **必须**先 `rate` / `increase` / `irate` | `sum without(...)` | 无 | 直接 `sum` 计数器毫无意义（各实例启动时间不同） |
| Summary | `_sum` / `_count` 都要先 rate | 先聚合 sum 和 count，**最后**相除 | **不能**聚合 `quantile` 序列 | 不能「平均平均值」 |
| Histogram | `_bucket` 要先 rate | 先 `sum` 聚合桶，**最后** `histogram_quantile` | 只能对聚合后的桶求 | 分位数不能做算术、不能聚合 |

##### 13.1.1 Gauge（p228）

Gauge 是**状态快照**，聚合时通常取 sum / average / minimum / maximum。

以 Node exporter 的 `node_filesystem_size_bytes`（标签：`device`、`fstype`、`mountpoint`）为例，算每台机器的文件系统总大小：

```promql
sum without(device, fstype, mountpoint)(node_filesystem_size_bytes)
```

`without` 告诉 `sum` 聚合器：**忽略这三个标签**，把其余标签相同的序列加在一起。若原始序列为：

```
node_filesystem_free_bytes{device="/dev/sda1",fstype="vfat",
    instance="localhost:9100",job="node",mountpoint="/boot/efi"} 70300672
node_filesystem_free_bytes{device="/dev/sda5",fstype="ext4",
    instance="localhost:9100",job="node",mountpoint="/"} 30791843840
node_filesystem_free_bytes{device="tmpfs",fstype="tmpfs",
    instance="localhost:9100",job="node",mountpoint="/run"} 817094656
node_filesystem_free_bytes{device="tmpfs",fstype="tmpfs",
    instance="localhost:9100",job="node",mountpoint="/run/lock"} 5238784
node_filesystem_free_bytes{device="tmpfs",fstype="tmpfs",
    instance="localhost:9100",job="node",mountpoint="/run/user/1000"} 826912768
```

结果：

```
{instance="localhost:9100",job="node"} 32511390720
```

> [!note] 考点：为什么结果里没有 metric name？
> `device` / `fstype` / `mountpoint` 三个标签没了，**指标名也没了**——因为对它做过数学运算，它已经不是 `node_filesystem_free_bytes` 了。
> 规则：**只要 PromQL 的操作符或函数可能改变一个时间序列的值或含义，指标名就会被移除。**

再进一步，把 `instance` 也去掉：

```promql
sum without(device, fstype, mountpoint, instance)(node_filesystem_size_bytes)
```

```
{job="node"} 32511390720
```

（原书说明：因为只有一个 Node exporter，去掉 instance 后值不变；若抓了多台，这里就会真的合并。）

换成别的聚合也一样，`max` 给出每台机器上**最大的那个挂载点**的大小：

```promql
max without(device, fstype, mountpoint)(node_filesystem_size_bytes)
```
```
{instance="localhost:9100",job="node"} 30792601600
```

> [!warning] 易错点：输出标签集合的可预测性非常重要
> `max` 和 `sum` 返回的标签**完全一样**（只是值不同）。这个「输出标签可预测」的性质，是第 15 章**向量匹配（vector matching）**能工作的前提。

聚合不限于单个 job。算所有 job 平均打开的文件描述符数：

```promql
avg without(instance, job)(process_open_fds)
```

##### 13.1.2 Counter（p229）

计数器暴露的是**自启动以来的累计总量**，单独看没意义，你真正想知道的是**它增长得有多快**——通常用 `rate`，也可用 `increase` / `irate`。

算每秒收到的网络流量：

```promql
rate(node_network_receive_bytes_total[5m])
```
```
{device="lo",instance="localhost:9100",job="node"}  1859.389655172414
{device="wlan0",instance="localhost:9100",job="node"} 1314.5034482758622
```

> [!note] 考点：为什么 rate 的结果不是整数？
> `[5m]` 表示喂给 `rate` 5 分钟的数据，返回值是这 5 分钟的**平均值**。5 分钟窗口与 Prometheus 实际采样点并不完美对齐，因此需要用**插值估计**来填补数据点与窗口边界之间的空隙，结果自然不是整数。

`rate` 的输出是 **gauge**，所以 gauge 那套聚合照搬即可。`node_network_receive_bytes_total` 有 `device` 标签，聚合掉它就得到每台机器每秒总接收字节：

```promql
sum without(device)(rate(node_network_receive_bytes_total[5m]))
```
```
{instance="localhost:9100",job="node"} 3173.8931034482762
```

也可以**先用选择器过滤，再聚合**。只看 `eth0`，然后去掉 `instance` 跨机器聚合：

```promql
sum without(instance)(rate(node_network_receive_bytes_total{device="eth0"}[5m]))
```
```
{device="eth0",job="node"} 3173.8931034482762
```

> [!tip] 标签之间没有顺序或层级
> `instance` 被去掉了，但 `device` 保留——因为你没要求去掉它。**标签之间没有顺序或层级关系**，想按几个标签聚合就按几个聚合。

##### 13.1.3 Summary（p230）

Summary 通常包含 `_sum` 和 `_count`，有时还有带 `quantile` 标签的序列。**`_sum` 和 `_count` 都是计数器。**

Prometheus 自身暴露 `http_response_size_bytes` summary（记录 HTTP API 返回的数据量；原书脚注：在 Prometheus 2.3.0 中该指标已改名为 `prometheus_http_response_size_bytes_count`）。

`http_response_size_bytes_count` 记录请求数，是计数器，所以**必须先 rate 再聚合掉 `handler` 标签**：

```promql
sum without(handler)(rate(http_response_size_bytes_count[5m]))
```
```
{instance="localhost:9090",job="prometheus"} 0.26868836781609196
{instance="localhost:9100",job="node"} 0.1
```

同理 `_sum`：

```promql
sum without(handler)(rate(http_response_size_bytes_sum[5m]))
```
```
{instance="localhost:9090",job="prometheus"} 796.0015958275862
{instance="localhost:9100",job="node"} 1581.6103448275862
```

**Summary 的威力：算出事件的平均大小**。若三个响应大小为 1、4、7，平均值 $= (1+4+7)/3 = 12/3 = 4$；summary 同理——把 `_sum` 除以 `_count`（各自先 rate）：

```promql
  sum without(handler)(rate(http_response_size_bytes_sum[5m]))
/
  sum without(handler)(rate(http_response_size_bytes_count[5m]))
```
```
{instance="localhost:9090",job="prometheus"} 2962.54580091246150133317
{instance="localhost:9100",job="node"} 15816.10344827586200000000
```

> [!warning] 高频易错：**先聚合 sum 和 count，最后一步才做除法**
> 求整个 job 跨实例的平均响应大小，正确写法（先各自聚合，最后除）：
> ```promql
>   sum without(instance)(
>     sum without(handler)(rate(http_response_size_bytes_sum[5m]))
>   )
> /
>   sum without(instance)(
>     sum without(handler)(rate(http_response_size_bytes_count[5m]))
>   )
> ```
> 错误写法（先除再 avg）：
> ```promql
> avg without(instance)(
>     sum without(handler)(rate(http_response_size_bytes_sum[5m]))
>   /
>     sum without(handler)(rate(http_response_size_bytes_count[5m]))
> )
> ```
> 原因是**除法已经在求平均了，再 `avg` 一次就是「平均平均值」，在统计上不成立**。
> 原书脚注补注：上面那个正确写法其实可以更简单写成 `sum without(instance, handler)(…)`，但配合第 17 章的**记录规则**时，这种表达式可能被拆成多个子表达式，所以这里刻意写成两层。

> [!warning] Summary 的 quantile 不能聚合
> 从统计学角度，**带 `quantile` 标签的那些时间序列是无法聚合的**。想跨实例看延迟分布，请用 Histogram。

##### 13.1.4 Histogram（p232）

Histogram 记录事件大小的**分布**，从而可以计算分位数，例如 **0.9 分位数（即 90th percentile）延迟**。

Prometheus 2.2.1 暴露 `prometheus_tsdb_compaction_duration_seconds` 直方图，其桶序列为 `prometheus_tsdb_compaction_duration_seconds_bucket`，每个桶带 `le` 标签，是「大小 $\le$ 桶边界的事件数」的**计数器**。这是实现细节，`histogram_quantile` 函数会替你处理。

0.90 分位数：

```promql
histogram_quantile(
    0.90,
    rate(prometheus_tsdb_compaction_duration_seconds_bucket[1d]))
```
```
{instance="localhost:9090",job="prometheus"} 7.720000000000001
```

> [!note] 为什么这里用 `[1d]` 这么长的区间？
> `_bucket` 是计数器，必须先 rate；而 compaction 通常**每两小时才发生一次**，所以用一天的范围才能在表达式浏览器里看到结果。原书特别说明：这里用一天范围只是因为 Prometheus 和 Node exporter 能拿来举例的直方图太少，实际你会用 5 或 10 分钟 rate。

**分位数的数据量要求**：一天通常只有 12 次 compaction，0.9 分位数意味着 10%（也就是一到两次）的 compaction 比它慢。

> [!warning] 易错点：分位数需要足够数据点
> 想算 **0.999 分位数，你应该有几千个数据点**才能得到 reasonably accurate 的答案。数据点太少时，单个离群值会严重影响结果——这时应该**降低分位数**，避免对自己的系统下数据不足以支撑的结论。

> [!warning] 性能陷阱：长区间 + 桶序列 = 很贵
> 所有 bucket 序列 × 任意标签 × 很长的 rate 区间 = 需要处理的样本数暴涨。**对使用小时级、天级区间的 PromQL 表达式要非常警惕**，它们计算代价可能很高。

与求平均值一样，**`histogram_quantile` 应该是查询表达式的最后一步**：分位数从统计上不能被聚合、也不能参与算术。想对聚合后的数据求直方图分位数，**先用 `sum` 聚合，再 `histogram_quantile`**：

```promql
histogram_quantile(
  0.90,
  sum without(instance)(rate(prometheus_tsdb_compaction_duration_bucket[1d])))
```
```
{job="prometheus"} 7.720000000000001
```

> [!note] 原书不一致（照抄并标注）
> 上例中指标名写作 `prometheus_tsdb_compaction_duration_bucket`，而前文用的一直是 `prometheus_tsdb_compaction_duration_seconds_bucket`。按命名规范（`_bucket` 后缀加在完整指标名后），此处疑似漏了 `_seconds`。原文照抄，使用时请以 `prometheus_tsdb_compaction_duration_seconds_bucket` 为准。

Histogram 也带 `_sum` 和 `_count`，用法与 summary 完全一致。平均 compaction 耗时：

```promql
  sum without(instance)(rate(prometheus_tsdb_compaction_duration_sum[1d]))
/
  sum without(instance)(rate(prometheus_tsdb_compaction_duration_count[1d]))
```
```
{job="prometheus"} 3.1766430400714287
```

#### 13.2 Selectors（p233）

指标往往有海量标签组合，甚至同一指标名来自多种类型的服务器（脚注举例：`process_cpu_seconds_total` 几乎每个 exporter 和 client library 都会暴露）。所以你几乎总是要**收窄范围**：**几乎一定要按 `job` 限制**，视情况再按 `instance` 或 `handler` 限制。

```promql
process_resident_memory_bytes{job="node"}
```

- 这叫 **instant vector selector（瞬时向量选择器）**：返回给定时间序列在给定时刻的值。
- **vector** 基本就是「一维列表」：一个选择器可以返回 0 个或多个时间序列，每个序列带一个样本。
- `job="node"` 叫 **matcher（匹配器）**；一个选择器里可以有多个 matcher，之间是 **AND** 关系。

##### 13.2.1 Matchers（p233）

四种匹配器：

| 匹配器 | 名称 | 示例 | 语义 |
|---|---|---|---|
| `=` | 相等 | `job="node"` | 标签值**恰好等于**给定值。由于空标签值等同于「没有该标签」，`foo=""` 表示**要求 foo 标签不存在** |
| `!=` | 不等 | `job!="node"` | 标签值**不等于**给定值 |
| `=~` | 正则 | `job=~"n.*"` | 标签值被该正则匹配。**正则是完全锚定的**：`a` 只匹配字符串 `a`，不匹配 `xa` 或 `ax`；不想锚定就自己加 `.*`。使用 **RE2** 引擎（见第 138 页「Regular Expressions」） |
| `!~` | 正则否定 | `mountpoint!~"/run/user/.*"` | 排除匹配该正则的标签值。RE2 不支持**负向前瞻（negative lookahead）**，所以用 `!~` 作为替代 |

> [!tip] 考点：为什么正则要完全锚定？
> 为了避免**意外过度匹配（overmatching）**。这样当你的正则「匹配不足」时会立刻得到反馈；而非锚定表达式可能埋下后续才暴露的微妙问题。

同一个标签名可以在一个选择器里出现**多个 matcher**，这本身就是负向前瞻的替代方案。找出挂在 `/run` 下但不是 `/run/user` 的文件系统大小：

```promql
node_filesystem_size_bytes{job="node",mountpoint=~"/run/.*",
    mountpoint!~"/run/user/.*"}
```

（原书脚注：如果根本不想让这些文件系统被导出，可以用 Node exporter 的 `--collector.filesystem.ignored-mount-points` 参数。）

> [!note] `__name__` 就是指标名
> 指标名内部存放在名为 `__name__` 的标签里（见第 84 页），所以 `process_resident_memory_bytes{job="node"}` 是 `{__name__="process_resident_memory_bytes",job="node"}` 的**语法糖**。你甚至可以对指标名用正则，但**除了调试 Prometheus 性能之外都不明智**。

> [!warning] 安全设计：`{}` 会报错
> 空选择器 `{}` 会返回错误，这是安全措施，避免不小心返回整个 Prometheus 的全部时间序列（代价极高）。
> 更精确的规则：**选择器中至少有一个 matcher 不能匹配空字符串**。因此
> - `{foo=""}`、`{foo!=""}`、`{foo=~".*"}` → **报错**
> - `{foo="",bar="x"}`、`{foo=~".+"}` → 允许
> 若真想返回所有序列，可用 `{__name__=~".+"}`，但要留意代价。

> [!warning] 正则 matcher 是一种「坏味道（smell）」
> 如果你发现自己在某个标签上频繁使用正则 matcher，应该考虑**把这些值合并成一个**。例如 HTTP 状态码，与其写 `code=~"4.."` 去抓 401/404/405，不如合并成一个标签值 `4xx`，然后用 `code="4xx"`。

##### 13.2.2 Instant Vector（p235）

瞬时向量选择器返回**查询求值时间之前最近的样本**，即 0 个或多个时间序列的列表。每个序列一个样本，样本包含**值 + 时间戳**。

- 由**瞬时向量选择器**返回的向量，保留原始样本的时间戳（可用 `timestamp` 函数取出）。
- 由**其他操作或函数**返回的瞬时向量，所有值的时间戳都是**查询求值时间**。

**Staleness（陈旧性）**：查当前内存用量时，你肯定不希望几天前就下线的实例样本被算进来。

| 版本 | 做法 | 缺点 |
|---|---|---|
| Prometheus 1.x | 只返回查询求值时间前 **5 分钟**内有样本的时间序列 | 若实例在这 5 分钟窗口内以新的 instance 标签重启，会**重复计数** |
| Prometheus 2.x | **stale marker（陈旧标记）** 机制 | 更精细，见下 |

Prometheus 2.x 的流程：

1. 若某个时间序列**从一次抓取到下一次抓取消失了**，或某个 target 不再被服务发现返回，就往该序列追加一个特殊样本——**stale marker**（脚注：内部是一个特殊类型的 NaN；你无法直接通过任何 PromQL 查询 API 访问它，但直接读 Prometheus 存储如 remote read 端点时能看到）。
2. 求值瞬时向量选择器时，先找出满足所有 matcher 的所有序列，仍取查询求值时间前 5 分钟内的最近样本。
3. 若该样本是普通样本 → 放进瞬时向量；若是 stale marker → **该序列不进入**瞬时向量。

结论：**用瞬时向量选择器时，已 stale 的序列不会被返回**。

> [!warning] 暴露时间戳会绕过 stale 机制
> 如果你的 exporter 自己暴露时间戳（见第 78 页「Timestamps」），那么 stale marker 和 2.x 的陈旧逻辑**都不适用**，受影响序列会退回旧的「回看 5 分钟」逻辑。

##### 13.2.3 Range Vector（p236）

第二类选择器是 **range vector selector（区间向量选择器）**：每个时间序列可以返回**多个样本**（脚注：有些地方把它叫 matrix，因为它是二维数据结构）。区间向量几乎总是配合 `rate` 使用：

```promql
rate(process_cpu_seconds_total[1m])
```

`[1m]` 把瞬时向量选择器变成区间向量选择器，让 PromQL 返回所有匹配序列在**求值时间之前那一分钟**内的所有样本。直接在表达式浏览器的 Console 页执行 `process_cpu_seconds_total[1m]` 会看到图 13-1。

> [!info] 建议复习原书图表：第 237 页 - 图 13-1 A range vector in the Console tab of the expression browser
> **核心结论**：区间向量**保留样本的真实时间戳**，且不同 target 的抓取被**有意打散以均衡负载**——图中两个序列的样本各自完美相隔 10 秒（等于抓取间隔），但彼此时间戳**不对齐**（一个是 `1517925155.087`，另一个是 `1517925156.245`）。你可以控制抓取和规则求值的**频率**，但**无法控制它们的相位/对齐**。

> [!note] 考点：这会带来什么后果？
> 一般来说无所谓，但会产生「artifacts」——像 Prometheus 这类基于指标的监控系统产出的是（相当不错的）**估计值**，而不是精确答案。

- 你**极少**直接查看区间向量，只在调试时看原始样本。
- 几乎总是把区间向量传给 `rate`、`avg_over_time` 这类以区间向量为参数的函数。
- **staleness / stale marker 对区间向量没有影响**：你会拿到区间内所有正常样本，区间内的 stale marker 不会被返回。

##### 13.2.4 Durations（p238）

PromQL 和配置文件中使用的时间单位：

| 后缀 | 含义 |
|---|---|
| `ms` | 毫秒 |
| `s` | 秒（1,000 毫秒） |
| `m` | 分（60 秒） |
| `h` | 时（60 分） |
| `d` | 天（24 小时） |
| `w` | 周（7 天） |
| `y` | 年（365 天） |

> [!warning] 易错点：只能用一个单位 + 整数
> `90m` 合法，但 `1h30m` 和 `1.5h` **都不合法**。
> **闰年和闰秒被忽略**，`1y` 永远等于 $60 \times 60 \times 24 \times 365$ 秒。

##### 13.2.5 Offset（p238）

`offset` 修饰符对**两种**向量选择器都可用：把该选择器的求值时间**往回推**。

```promql
process_resident_memory_bytes{job="node"} offset 1h
```

单独这么用意义不大（不如直接改整个查询的求值时间）。真正有用的场景是**只调整表达式中某一个选择器**：

```promql
  process_resident_memory_bytes{job="node"}
-
  process_resident_memory_bytes{job="node"} offset 1h
```

得到 Node exporter 过去一小时的**内存用量变化**（原书脚注：只用两个数据点，对离群值敏感，第 272 页的 `deriv` 函数更稳健）。

区间向量同理：

```promql
  rate(process_cpu_seconds_total{job="node"}[5m])
-
  rate(process_cpu_seconds_total{job="node"}[5m] offset 1h)
```

> [!note] 考点：offset 为什么只能是正数（往过去偏移）？
> 因为**让「历史」图随着新数据进来而变化是违反直觉的**。如果你需要「负 offset」，正确做法是**把查询求值时间往前移**，然后给表达式里所有其他选择器加上正的 offset。

> [!tip] Grafana 的 time shift
> Grafana 支持把某个 panel 时间平移到与 dashboard 其余部分不同的范围。Grafana 5.0.0 里位于面板编辑器的 **Time range** 标签页。

#### 13.3 HTTP API（p239）

Prometheus 提供若干 HTTP API，你打交道最多的是 **`query`** 和 **`query_range`**（给仪表盘工具或自定义报表脚本用）。

- 所有相关端点都在 `/api/v1/` 下。
- 除了执行 PromQL，还能查时间序列元数据、执行快照 / 删除序列等管理操作——这些主要面向 Grafana 这类工具和 Prometheus 管理员，**与 PromQL 执行本身无关**。

##### 13.3.1 query（p239）

`/api/v1/query` 在给定时刻执行 PromQL 表达式并返回结果。

`http://localhost:9090/api/v1/query?query=process_resident_memory_bytes` 返回（JSON 已 pretty print）：

```json
{
  "status": "success",
  "data": {
    "resultType": "vector",
    "result": [
      {
        "metric": {
          "__name__": "process_resident_memory_bytes",
          "instance": "localhost:9090",
          "job": "prometheus"
        },
        "value": [1517929228.782, "91656192"]
      },
      {
        "metric": {
          "__name__": "process_resident_memory_bytes",
          "instance": "localhost:9100",
          "job": "node"
        },
        "value": [1517929228.782, "15507456"]
      }
    ]
  }
}
```

要点：

| 字段 | 说明 |
|---|---|
| `status` | `success` 表示成功；失败为 `error`，并有一个 `error` 字段给出详情 |
| `resultType` | 这里是 `vector`（瞬时向量） |
| `metric` | 标签放在这个 map 里 |
| `value` | 长度为 2 的列表：**第 1 个是样本时间戳（秒），第 2 个是样本值** |
| 值为何是字符串 | 因为 JSON 无法表示 NaN、+Inf 这类非实数 |

- **所有样本的时间都是查询求值时间**，哪怕表达式只由一个瞬时向量选择器构成（这与「选择器保留原始时间戳」不矛盾：API 输出统一用求值时间）。
- 默认求值时间是当前时间，可用 `time` URL 参数指定，支持 **UNIX 秒**或 **RFC 3339**。例如 `http://localhost:9090/api/v1/query?query=process_resident_memory_bytes&time=1514764800` 会在 2018 年 1 月 1 日零点求值（脚注：除非你的 Prometheus 从那时起一直跑着，否则结果为空）。

区间向量也能用于 query 端点，例如 `http://localhost:9090/api/v1/query?query=prometheus_tsdb_head_samples_appended_total[1m]`：

```json
{
  "status": "success",
  "data": {
    "resultType": "matrix",
    "result": [
      {
        "metric": {
          "__name__": "process_resident_memory_bytes",
          "instance": "localhost:9090",
          "job": "prometheus"
        },
        "values": [
          [1518008453.662, "87318528"],
          [1518008463.662, "87318528"],
          [1518008473.662, "87318528"]
        ]
      },
      {
        "metric": {
          "__name__": "process_resident_memory_bytes",
          "instance": "localhost:9100",
          "job": "node"
        },
        "values": [
          [1518008444.819, "17043456"],
          [1518008454.819, "17043456"],
          [1518008464.819, "17043456"]
        ]
      }
    ]
  }
}
```

> [!note] 原书不一致（照抄并标注）
> 该例的查询用的是 `prometheus_tsdb_head_samples_appended_total[1m]`，但返回的 `metric` 里 `__name__` 却是 `process_resident_memory_bytes`，且时间戳（1518008xxx）与前一个例子（1517929xxx）不同。这可能是原书编辑时混入了上一个示例的输出。核心结论不受影响：**区间向量 → `resultType` 为 `matrix`，每个序列用 `values` 返回多个样本**。

- `resultType` 变为 `matrix`，每个时间序列有多个值。
- 与区间向量一起使用时，query 端点返回**原始样本**（不含 stale marker），但**小心一次请求过多数据**，任一端都可能 OOM。

第三种结果类型是 **scalar（标量）**：没有标签，就是一个数字（脚注：这与 `{}`（一个没有任何标签的时间序列的标识）不同）。`http://localhost:9090/api/v1/query?query=42`：

```json
{
  "status": "success",
  "data": {
    "resultType": "scalar",
    "result": [1518008879.023, "42"]
  }
}
```

三种 resultType 速查：

| resultType | 含义 | 来源 |
|---|---|---|
| `vector` | 瞬时向量 | 瞬时向量选择器 / 聚合 / 二元运算 |
| `matrix` | 区间向量（matrix） | 区间向量选择器 / query_range |
| `scalar` | 无标签的单个数字 | `42`、`scalar()` 等 |

##### 13.3.2 query_range（p241）

`/api/v1/query_range` 是你**最常用**的端点，因为**画图就靠它**。本质上 `query_range` 是「多次调用 query 端点」的**语法糖**（外加一些性能优化）。

除 `query` 参数外，还要提供 **`start`（起始时间）、`end`（结束时间）、`step`（步长）**：

1. 先在 start 时刻执行一次；
2. 然后在 start + step 执行一次；
3. 再在 start + 2×step 执行一次……直到求值时间会超过 end 为止；
4. 把所有**瞬时向量结果**合并成一个区间向量返回（脚注：scalar 结果会被转成「一个无标签序列、值相同」的瞬时向量，就像用了 `vector` 函数；**区间向量结果不被支持**）。

例：查 Prometheus 在 2018 年头 15 分钟摄入的样本数——

`http://localhost:9090/api/v1/query_range?query=rate(prometheus_tsdb_head_samples_appended_total[5m])&start=1514764800&end=1514765700&step=60`

```json
{
  "status": "success",
  "data": {
    "resultType": "matrix",
    "result": [
      {
        "metric": {
          "instance": "localhost:9090",
          "job": "prometheus"
        },
        "values": [
          [1514764800, "85.07241379310345"],
          [1514764860, "102.6793103448276"],
          [1514764920, "120.30344827586208"],
          [1514764980, "137.93103448275863"],
          [1514765040, "146.7586206896552"],
          [1514765100, "146.7793103448276"],
          [1514765160, "146.8"],
          [1514765220, "146.8"],
          [1514765280, "146.8"],
          [1514765340, "146.8"],
          [1514765400, "146.8"],
          [1514765460, "146.8"],
          [1514765520, "146.8"],
          [1514765580, "146.8"],
          [1514765640, "146.8"],
          [1514765700, "146.8"],
        ]
      }
    ]
  }
}
```

> [!note] 五个必须记住的细节（高频考点）
> 1. **样本时间戳与 start 和 step 对齐**——每个结果来自一次独立的瞬时查询求值，而瞬时查询结果总是用求值时间作为时间戳。
> 2. **区间是闭区间**：最后一个样本落在 end 时刻（前提是它正好与 step 对齐）。
> 3. **rate 的区间（5m）大于 step（60s）**。因为 query_range 是重复的瞬时求值，**各次求值之间不传递状态**。若区间小于 step，就会**跳过数据**——例如 1 分钟区间配 5 分钟 step 会忽略 80% 的样本。
> 4. **结果里的数字不「整」是正常的**：不同 target 抓取时间不同、抓取可能被延迟，且浮点运算本身会产生「接近整但不整」的数。
> 5. 若某个 step 下某序列没有结果，该样本在最终结果中**直接缺失**。

> [!warning] 铁律：range 要 ≥ step（且最好比 step 大一到两个抓取间隔）
> > When using range vectors with query_range, you should usually use a range that is longer than your step in order to not skip data.

> [!warning] 11,000 步上限
> 若一次 query_range 的步数会超过 **11,000**，Prometheus 会**拒绝该查询**。这是为了防止误发超大查询（例如 1 秒步长查一周）。
> - 由于水平分辨率超过 11,000 像素的显示器很罕见，**画图时基本不会撞上**。
> - 写报表脚本时可以**把请求拆开**。这个上限允许「一周按分钟」或「一年按小时」的分辨率，所以多数情况下不影响。

##### 13.3.3 Aligned data（p244）

用 Grafana 这类工具时，`query_range` 的对齐基准常常是**当前时间**，所以结果不会与整分/整时/整天完美对齐。看仪表盘无所谓，但**写报表脚本时几乎都不想要这样**。

`query_range` **没有**指定对齐方式的选项——你需要自己算好 `start`。例如想在 Python 里让样本落在每个整点：

```python
(time.time() // 3600) * 3600
```

（脚注：`//` 在 Python 中是整除。）得到当前小时起点后，按 3,600 递增得到若干点，用作 `start` / `end` URL 参数，并用 `step=3600`。

> [!question] 第 13 章自测
> 1. `sum without(device, fstype, mountpoint)(node_filesystem_size_bytes)` 的输出为什么**没有指标名**？
> 2. 为什么对 Counter 一定要先 `rate` 再聚合，直接 `sum` 会怎样？
> 3. 「先聚合 sum / count，最后一步才做除法」——为什么反过来（`avg` 一个平均值）是错的？
> 4. Summary 的 `quantile` 序列能否跨实例聚合？Histogram 呢？
> 5. 想算 0.999 分位数，数据点至少要多少个？为什么？
> 6. 四种 matcher 分别是什么？正则为什么是**完全锚定**的？`{foo=""}` 为什么合法而 `{}` 报错？
> 7. Prometheus 1.x 与 2.x 处理 staleness 的区别？stale marker 是什么？区间向量受影响吗？
> 8. `1h30m`、`1.5h`、`90m` 哪个合法？`1y` 等于多少秒？
> 9. 为什么 offset 不允许负值？想要「负 offset」该怎么做？
> 10. `query` 与 `query_range` 的三种 resultType 分别是什么？query_range 的 11,000 限制是什么？
> 11. 区间向量 + query_range 时，range 与 step 应该满足什么关系？违反会怎样？
> 12. 写报表脚本想让结果按整点对齐，应该控制哪个参数？怎么算？

### 第 14 章 Aggregation Operators（p245）

> [!abstract] 本章主线
> 「Aggregation Basics」（第 211 页）只是尝鲜。聚合之所以重要：面对成千上万（哪怕只有几十个）实例，逐个看指标不现实。聚合让你**不仅在应用内部、还能跨应用**汇总指标。
> 一共 **11 个聚合操作符**，外加 **2 个可选子句 `without` 和 `by`**。

#### 14.1 Grouping（p245）

在讲操作符之前先讲**分组**。

> [!note] 前提：聚合操作符只作用于**瞬时向量**，并且**输出也是瞬时向量**。

示例时间序列：

```
node_filesystem_size_bytes{device="/dev/sda1",fstype="vfat",
    instance="localhost:9100",job="node",mountpoint="/boot/efi"} 100663296
node_filesystem_size_bytes{device="/dev/sda5",fstype="ext4",
    instance="localhost:9100",job="node",mountpoint="/"} 90131324928
node_filesystem_size_bytes{device="tmpfs",fstype="tmpfs",
    instance="localhost:9100",job="node",mountpoint="/run"} 826961920
node_filesystem_size_bytes{device="tmpfs",fstype="tmpfs",
    instance="localhost:9100",job="node",mountpoint="/run/lock"} 5242880
node_filesystem_size_bytes{device="tmpfs",fstype="tmpfs",
    instance="localhost:9100",job="node",mountpoint="/run/user/1000"} 826961920
node_filesystem_size_bytes{device="tmpfs",fstype="tmpfs",
    instance="localhost:9100",job="node",mountpoint="/run/user/119"} 826961920
```

- 三个**插桩标签（instrumentation labels）**：`device`、`fstype`、`mountpoint`
- 两个**目标标签（target labels）**：`job`、`instance`

> [!warning] 重要认知：PromQL 不区分标签来源
> 「instrumentation / target」只是**你我脑子里的概念，PromQL 一无所知**。对 PromQL 而言**所有标签一律平等**，无论来自何处。

##### 14.1.1 without（p246）

**一般原则：聚合时应尽量保留 target 标签，所以用 `without` 明确指定「要去掉哪些」。**

原因：你写的表达式可能被别人用在来自不同抓取配置或不同 Prometheus 服务器的指标上，那里可能还有 `env`、`cluster` 等 target 标签；**你自己将来也可能加这些标签**——总不想因此去改所有表达式吧。

```promql
sum without(fstype, mountpoint)(node_filesystem_size_bytes)
```

忽略 `fstype` 和 `mountpoint`，分成三组：

```
# Group {device="/dev/sda1",instance="localhost:9100",job="node"}
node_filesystem_size_bytes{device="/dev/sda1",fstype="vfat",
    instance="localhost:9100",job="node",mountpoint="/boot/efi"} 100663296
# Group {device="/dev/sda5",instance="localhost:9100",job="node"}
node_filesystem_size_bytes{device="/dev/sda5",fstype="ext4",
    instance="localhost:9100",job="node",mountpoint="/"} 90131324928
# Group {device="tmpfs",instance="localhost:9100",job="node"}
node_filesystem_size_bytes{device="tmpfs",fstype="tmpfs",
    instance="localhost:9100",job="node",mountpoint="/run"} 826961920
node_filesystem_size_bytes{device="tmpfs",fstype="tmpfs",
    instance="localhost:9100",job="node",mountpoint="/run/lock"} 5242880
node_filesystem_size_bytes{device="tmpfs",fstype="tmpfs",
    instance="localhost:9100",job="node",mountpoint="/run/user/1000"} 826961920
node_filesystem_size_bytes{device="tmpfs",fstype="tmpfs",
    instance="localhost:9100",job="node",mountpoint="/run/user/119"} 826961920
```

每组内求和，每组返回一个样本：

```
{device="/dev/sda1",instance="localhost:9100",job="node"} 100663296
{device="/dev/sda5",instance="localhost:9100",job="node"} 90131324928
{device="tmpfs",instance="localhost:9100",job="node"} 2486128640
```

> [!tip] 为什么保留 instance / job 很重要
> `instance` 和 `job` 被保留，其他任何已存在的标签也一样。这样**告警里就带有 `env`、`cluster` 等上下文，使告警更有用**（画图时同样有用）。

- 指标名同样被移除，因为这是聚合结果而非原指标。规则重申：**当 PromQL 操作符或函数可能改变序列的值或含义时，指标名被移除。**
- `without()` 里**不写任何标签也是合法的**：

```promql
sum without()(node_filesystem_size_bytes)
```
结果与直接写 `node_filesystem_size_bytes` **相同**，唯一差别是指标名被去掉了。

##### 14.1.2 by（p247）

`by` 与 `without` 相反：`without` 指定**要去掉**的标签，`by` 指定**要保留**的标签。

> [!warning] 易错点：用 `by` 要小心误删 target 标签
> 用 `by` 时必须小心，别把你希望传播到告警或仪表盘的 target 标签删掉。**`by` 和 `without` 不能同时使用。**

```promql
sum by(job, instance, device)(node_filesystem_size_bytes)
```
结果与上一节 `sum without(fstype, mountpoint)(...)` 完全相同：

```
{device="/dev/sda1",instance="localhost:9100",job="node"} 100663296
{device="/dev/sda5",instance="localhost:9100",job="node"} 90131324928
{device="tmpfs",instance="localhost:9100",job="node"} 2486128640
```

但如果没写 `instance` 或 `job`，它们就不会参与定义分组，也就**不会出现在输出里**。

> [!tip] 结论：**一般情况下应优先使用 `without` 而不是 `by`**。

只有两种情况 `by` 更好用：

**情况 1：`by` 不会自动丢弃 `__name__`**（而 `without` 会）。于是可以写出这样的表达式，调查有多少时间序列具有相同的指标名：

```promql
sort_desc(count by(__name__)({__name__=~".+"}))
```

> [!warning] 这个查询可能很昂贵
> 原书脚注：这个查询会触及**每一个活跃时间序列**，请谨慎使用。

**情况 2：你确实想去掉所有你不认识的标签**。例如 **info 指标**（见第 90 页「Info」）预期会**随时间增加更多标签**。要统计运行各内核版本的机器数：

```promql
count by(release)(node_uname_info)
```
```
{release="4.4.0-101-generic"} 1
```

其他细节：

```promql
sum by()(node_filesystem_size_bytes)
```
与
```promql
sum(node_filesystem_size_bytes)
```
**完全等价**，结果是一个**没有任何标签**的单个时间序列：

```
{} 92718116864
```

> [!warning] 空输入的语义（易错）
> 若聚合操作符的输入是**空瞬时向量**，输出也是**空瞬时向量**。
> - `sum(non_existent_metric)` → 空（表达式浏览器 Console 页显示 **"no data"**）
> - `count by(foo)(non_existent_metric)` → **空，而不是 0**（因为没有标签可用于分组）
> - `count(non_existent_metric)` → 同样返回**空瞬时向量**

#### 14.2 Operators（p248）

**全部 11 个聚合操作符使用相同的分组逻辑**（用 `without` 或 `by` 之一控制），差别只在于**对分组后的数据做什么**。

| 操作符 | 作用 | 参数 | 是否保留 `__name__` |
|---|---|---|---|
| `sum` | 组内求和 | 无 | 否（`without`） |
| `count` | 统计组内序列个数 | 无 | 否 |
| `avg` | 组内算术平均 | 无 | 否 |
| `stddev` | 组内**总体**标准差 | 无 | 否 |
| `stdvar` | 组内**总体**方差 | 无 | 否 |
| `min` | 组内最小值 | 无 | 否 |
| `max` | 组内最大值 | 无 | 否 |
| `topk` | 组内最大的 k 个序列 | k | **是**（返回输入序列全部标签） |
| `bottomk` | 组内最小的 k 个序列 | k | **是** |
| `quantile` | 组内分位数 | φ | 否 |
| `count_values` | 组内值的频数直方图 | 输出标签名 | 否（新增指定标签） |

##### 14.2.1 sum（p248）

最常用的聚合器，把组内所有值相加作为该组的值：

```promql
sum without(fstype, mountpoint, device)(node_filesystem_size_bytes)
```
返回每台机器文件系统的总大小。

> [!warning] 处理 Counter 时的铁律：先 rate，再 sum
> ```promql
> sum without(device)(rate(node_disk_read_bytes_total[5m]))
> ```
> 如果**直接对计数器求和，结果毫无意义**——因为不同计数器可能在不同时刻被初始化（取决于 exporter 何时启动/重启，或某个 children 首次被使用的时间）。
> 脚注：这条适用于所有计数器，**包括 histogram 和 summary 的 `_sum`、`_count`、`_bucket`**。

##### 14.2.2 count（p249）

统计**组内时间序列的个数**，并以该数量作为组的值：

```promql
count without(device)(node_disk_read_bytes_total)
```
返回一台机器有多少个磁盘设备。作者的机器只有一个盘：

```
{instance="localhost:9100",job="node"} 1
```

> [!tip] 这里不用 rate 是对的
> 因为你关心的是**时间序列是否存在**，而不是它的值。

**Unique label values（统计标签的唯一值个数）**

`count` 还能用来数某个标签有多少个不同取值。例如数每台机器有几个 CPU：

```promql
count without(cpu)(count without (mode)(node_cpu_seconds_total))
```

- 内层 `count` 去掉另一个插桩标签 `mode`，返回「每 CPU 每实例」一个序列（脚注：内层不一定要用 `count`，任何返回相同序列集合的聚合如 `sum` 都行，因为外层 `count` 忽略这些值）：

```
{cpu="0",instance="localhost:9100",job="node"} 8
{cpu="1",instance="localhost:9100",job="node"} 8
{cpu="2",instance="localhost:9100",job="node"} 8
{cpu="3",instance="localhost:9100",job="node"} 8
```

- 外层 `count` 返回每个实例有多少个 CPU：

```
{instance="localhost:9100",job="node"} 4
```

如果不想按机器拆分（例如你在调查某些标签是否有高基数），可用 `by` 只看一个标签：

```promql
count(count by(cpu)(node_cpu_seconds_total))
```
```
{} 4
```

##### 14.2.3 avg（p250）

返回组内时间序列**值的算术平均**（脚注：严格说是 arithmetic mean；万一你需要几何平均，可以用 `ln` 和 `exp` 函数配合 `avg` 实现）：

```promql
avg without(cpu)(rate(node_cpu_seconds_total[5m]))
```
给出每个 Node exporter 实例上**每种 CPU 模式的平均使用率**：

```
{instance="localhost:9100",job="node",mode="idle"} 0.9095948275861836
{instance="localhost:9100",job="node",mode="iowait"} 0.005543103448275879
{instance="localhost:9100",job="node",mode="irq"} 0
{instance="localhost:9100",job="node",mode="nice"} 0.0013620689655172522
{instance="localhost:9100",job="node",mode="softirq"} 0.0001465517241379329
{instance="localhost:9100",job="node",mode="steal"} 0
{instance="localhost:9100",job="node",mode="system"} 0.015836206896552414
{instance="localhost:9100",job="node",mode="user"} 0.06054310344827549
```

这与下面完全等价，但用 `avg` **更简洁也更高效**：

```promql
  sum without(cpu)(rate(node_cpu_seconds_total[5m]))
/
  count without(cpu)(rate(node_cpu_seconds_total[5m]))
```

> [!warning] avg 出现 NaN 时不要想着「过滤 NaN」
> 用 `avg` 时有时会发现**输入里一个 NaN 导致整个结果变成 NaN**——因为任何涉及 NaN 的浮点运算结果都是 NaN。
> 你可能会问「怎么把输入里的 NaN 过滤掉」，但**这是问错了问题**。通常根因是**你在对一个平均值再求平均，而第一层平均的分母是 0**（脚注：$1/0 = \text{NaN}$）。
> 正确做法：改用 `sum` 聚合，**最后**再做除法（见第 214 页「Summary」）。

##### 14.2.4 stddev and stdvar（p251）

标准差衡量一组数字的**离散程度**。例如 `[2,4,6]` 的标准差是 1.633；`[3,4,5]` 平均值同为 4，但标准差只有 0.816。

**在监控中的主要用途：检测离群值。** 正态分布下约 68% 的样本落在均值 ±1σ 内，95% 落在 ±2σ 内（脚注：对非正态分布数据，切比雪夫不等式给出一个更弱的界）。若某个 job 里有一个实例的指标偏离均值好几个标准差，那它很可能出问题了。

找出所有**比均值高出至少两个标准差**的实例：

```promql
  some_gauge
> ignoring (instance) group_left()
  (
      avg without(instance)(some_gauge)
    +
      2 * stddev without(instance)(some_gauge)
  )
```

> [!note] 这里用了 one-to-many 向量匹配（见第 248 页「Many-to-One and group_left」）。
> 注意：如果所有值都挤在一起，这个查询可能返回一些「虽然偏离两个标准差以上、但其实运行正常且接近均值」的序列。可以**再加一个过滤条件**，例如要求值至少比均值高 20%。
> 另外，这是一个**罕见的「可以对平均值再求平均」的合法场景**——比如把它用在平均延迟上。

- 脚注：Prometheus 使用**总体标准差（population standard deviation）**而非样本标准差，因为你通常看的是你关心的**全部**值，而不是一个随机子集。
- **方差（stdvar）就是标准差的平方**。脚注：如果当年加入 `stdvar`/`stddev` 时已有幂运算操作符，`stdvar` 大概就不会被加进来了。

##### 14.2.5 min and max（p252）

分别返回组内最小 / 最大值作为组的值。分组规则与别处相同，因此**输出序列带的是组的标签**（脚注：如果你想拿回输入序列，请用 `topk` / `bottomk`）。

```promql
max without(device, fstype, mountpoint)(node_filesystem_size_bytes)
```
返回每个实例上最大文件系统的大小：

```
{instance="localhost:9100",job="node"} 90131324928
```

> [!note] 考点：`min` / `max` 只有在**组内所有值都是 NaN** 时才返回 NaN。
> 脚注：浮点运算中任何与 NaN 的比较都返回 false；除了造成 `NaN != NaN` 为 false 这种怪事，一个朴素实现的 `min`/`max` 一旦遇到第一个值是 NaN 就会卡住（Prometheus 曾经就是这样）。

##### 14.2.6 topk and bottomk（p252）

`topk` / `bottomk` 与其他聚合器有**三点不同**：

1. 返回的**序列标签不是组的标签**，而是输入序列的标签；
2. **每组可以返回多个时间序列**；
3. 需要**一个额外参数**（k）。

```promql
topk without(device, fstype, mountpoint)(2, node_filesystem_size_bytes)
```
每组最多返回 2 个序列（脚注：此例 k=2）：

```
node_filesystem_size_bytes{device="/dev/sda5",fstype="ext4",
    instance="localhost:9100",job="node",mountpoint="/"} 90131324928
node_filesystem_size_bytes{device="tmpfs",fstype="tmpfs",
    instance="localhost:9100",job="node",mountpoint="/run"} 826961920
```

- `topk` 返回**输入时间序列及其全部标签**，**包括 `__name__`**（所以指标名还在）。
- 结果是**已排序的**。
- `bottomk` 同理，只是返回最小的 k 个。
- 两者都会**尽可能避免返回 NaN 值的序列**。

> [!warning] topk + query_range 的陷阱（重要考点）
> 如第 225 页「query_range」所述，**每个 step 的求值是相互独立的**。若使用 `topk`，top 的序列可能**每个 step 都在变**——最坏情况下，对 1,000 个 step 做 `topk(5, some_gauge)` 可能返回 **5,000 条不同的时间序列**。
> **解决办法：两步法**
> 1. 先用 **query** 端点（不是 query_range）在整个时间范围上确定你关心的序列：
>    ```promql
>    topk(5, avg_over_time(some_gauge[1h]))
>    ```
>    （假设图的时间范围是一小时，这会算出过去一小时平均来看最大的序列）
> 2. 再把返回序列的标签值写进 query_range 表达式的 matcher 里：
>    ```promql
>    some_gauge{instance=~"a|b|c|d|e"}
>    ```
> Grafana 目前对此支持不完整，但可以用 Grafana 的 **templating** 功能配合一个**固定 range** 的 PromQL 查询来选出想要的序列。

##### 14.2.7 quantile（p253）

`quantile` 聚合器返回**组内值的指定分位数**作为该组的返回值。与 `topk` 一样需要**一个参数**。

例：想知道每台机器各个 CPU 中，**system 模式 CPU 使用率的 90 分位数**：

```promql
quantile without(cpu)(0.9, rate(node_cpu_seconds_total{mode="system"}[5m]))
```
```
{instance="localhost:9100",job="node",mode="system"} 0.024558620689654007
```

含义：**90% 的 CPU 每秒至少有 0.02 秒花在 system 模式**。（作者的机器只有 4 个 CPU，若有几十个会更有用。）

除均值外，还可以用 `quantile` 在图上画出**中位数、25 分位、75 分位**（脚注：即第 1、第 3 四分位数）。以进程 CPU 使用率为例：

```promql
# average, arithmetic mean
avg without(instance)(0.5, rate(process_cpu_seconds_total[5m]))
# 0.25 quantile, 25th percentile, 1st or lower quartile
quantile without(instance)(0.25, rate(process_cpu_seconds_total[5m]))
# 0.5 quantile, 50th percentile, 2nd quartile, median
quantile without(instance)(0.5, rate(process_cpu_seconds_total[5m]))
# 0.75 quantile, 75th percentile, 3rd or upper quartile
quantile without(instance)(0.75, rate(process_cpu_seconds_total[5m]))
```

好处：不用逐个实例画图，也能感知 job 内各实例的行为分布，**让仪表盘在实例数量增长时依然可读**。作者经验：**按实例画图在大约 3–5 个实例时就崩了**。

> [!note] 原书不一致（照抄并标注）
> 上例中「average, arithmetic mean」一行写的是 `avg without(instance)(0.5, rate(...))`。但 **`avg` 不接受参数**（它只需分组子句）；`0.5` 是多出来的。推测是复制 `quantile` 时漏改。求均值应写作 `avg without(instance)(rate(process_cpu_seconds_total[5m]))`。

**三个 quantile 的辨析（高频考点）**

| 名字 | 类型 | 作用范围 |
|---|---|---|
| `quantile` | 聚合操作符 | 对一个**瞬时向量中某个聚合分组**内（跨序列）求分位数 |
| `quantile_over_time` | 函数 | 对**区间向量中的单个时间序列**（跨时间）求分位数 |
| `histogram_quantile` | 函数 | 对**一个直方图指标的若干 bucket**（瞬时向量）求分位数 |

##### 14.2.8 count_values（p254）

最后一个聚合操作符。像 `topk` 一样**需要一个参数**，且**每组可返回多个序列**。它做的是：为组内时间序列的值建立**频数直方图（frequency histogram）**——输出序列的**值是该值出现的次数**，**原始值则成为一个新的标签**。

示例，假设有 `software_version`：

```
software_version{instance="a",job="j"} 7
software_version{instance="b",job="j"} 4
software_version{instance="c",job="j"} 8
software_version{instance="d",job="j"} 4
software_version{instance="e",job="j"} 7
software_version{instance="f",job="j"} 4
```

执行：

```promql
count_values without(instance)("version", software_version)
```
结果：

```
{job="j",version="7"} 2
{job="j",version="8"} 1
{job="j",version="4"} 3
```

解释：组内有 **2** 个值为 7 的序列，因此返回一个带 `version="7"`（外加组的标签）、值为 **2** 的序列。其余同理。

> [!warning] 适用范围
> 建立频数直方图时**没有任何分桶（bucketing）**，用的是时间序列的**精确值**。因此它**只对整数值、且唯一值不会太多**的场景真正有用。

最有用的两个场景：

1. **版本号**（脚注：无法用浮点表示的版本号，可以用第 90 页讨论的 info 指标）。
2. **应用各实例看到的某类对象的数量**。若同时部署了太多版本，或不同应用持续看到不同数量的对象，说明**某处可能卡住了**。

`count_values` 可与 `count` 组合，计算某聚合分组内**唯一值的个数**。例如统计部署了多少个软件版本：

```promql
count without(version)(
  count_values without(instance)("version", software_version)
)
```
```
{job="j"} 3
```

也可以反向组合——看看你的机器里「有多少台机器各有几个磁盘设备」：

```promql
count_values without(instance)(
  "devices",
  count without(device) (node_disk_io_now)
)
```
作者的机器有 1 台、5 个磁盘设备：

```
{devices="5",job="node"} 1
```

> [!question] 第 14 章自测
> 1. `without` 和 `by` 的语义差别？为什么**一般应优先用 `without`**？
> 2. `sum without()(x)` 与直接写 `x` 的唯一差别是什么？
> 3. 为什么 `by` 不会自动丢掉 `__name__`？这带来了什么用法？
> 4. `sum(non_existent_metric)` 和 `count(non_existent_metric)` 分别返回什么？是 0 吗？
> 5. 对 Counter 直接 `sum`（不 rate）为什么毫无意义？
> 6. 如何用 `count` 数出「每台机器有几个 CPU」「job 内某标签有多少唯一值」？
> 7. `avg` 结果出现 NaN 的根因通常是什么？正确修法是什么？
> 8. `stddev` 在监控中的主要用途？Prometheus 用的是总体还是样本标准差？
> 9. `min` / `max` 什么时候会返回 NaN？
> 10. `topk` 与其他聚合器的三点不同？配合 query_range 有什么坑，怎么解决？
> 11. `quantile`、`quantile_over_time`、`histogram_quantile` 三者作用范围有何区别？
> 12. `count_values` 输出序列的「值」和「新标签」分别是什么？为什么不适用于连续值？

### 第 15 章 Binary Operators（p257）

> [!abstract] 本章主线
> 光能聚合还不够。PromQL 的二元运算符不仅能对瞬时向量做简单算术，还能**按标签分组把两个瞬时向量配对起来运算**——这才是 PromQL 真正的威力所在，能做到其他指标系统很少提供的分析类型。
> 三组二元运算符：**算术运算符、比较运算符、逻辑（集合）运算符**。

#### 15.1 Working with Scalars（p257）

除了瞬时向量和区间向量，还有第三种值类型：**scalar（标量）**——没有维度的单个数字。

> [!note] 考点：`0` 与 `{} 0` 完全不同
> - `0` 是**值为零的标量**
> - `{} 0`（脚注中也写作 `{}: 0`）是**一个包含一个无标签样本、值为 0 的瞬时向量**
> 脚注补充：PromQL 内部还有一种 string 类型，但只用作 `count_values`、`label_replace`、`label_join` 的参数。

##### 15.1.1 Arithmetic Operators（p258）

标量可以与瞬时向量做算术，改变向量里的值：

```promql
process_resident_memory_bytes / 1024
```
```
{instance="localhost:9090",job="prometheus"} 21376
{instance="localhost:9100",job="node"} 13316
```

即把进程内存换成 KB。（原书提示：如果你用 Grafana 这类仪表盘工具，一般**最好让工具来处理**已经是基础单位（如 bytes）的指标的人类可读单位换算。）

- 除法被应用到选择器返回的**每一个**时间序列上；
- 指标名被移除，因为它已经不再是 `process_resident_memory_bytes`。

> [!warning] 即使值没变，指标名也会被移除
> 为了保持一致性，**即使你用的算术运算不改变值**，指标名依然会被移除。例如 `some_gauge + 0` 的结果**没有指标名**。

六个算术运算符，语义与其他编程语言一致：

| 运算符 | 含义 |
|---|---|
| `+` | 加 |
| `-` | 减 |
| `*` | 乘 |
| `/` | 除 |
| `%` | 取模 |
| `^` | 幂 |

> [!note] `%` 是浮点取模
> 输入非整数时结果也可能是非整数：
> ```promql
> 5 % 1.5
> ```
> 返回 `0.5`。

其他要点：

- **两个操作数都是标量**时也可用算术运算符，结果是标量。这主要为了**可读性**：写 `(1024 * 1024 * 1024)` 比写 `1073741824` 意图清楚得多。
- **标量可以放在左边**，瞬时向量放右边：
  ```promql
  1e9 - process_resident_memory_bytes
  ```
  即用十亿减去进程内存。
- 两边都是瞬时向量的情况见「Vector Matching」。

##### 15.1.2 Comparison Operators（p259）

| 运算符 | 含义 |
|---|---|
| `==` | 等于 |
| `!=` | 不等于 |
| `>` | 大于 |
| `<` | 小于 |
| `>=` | 大于等于 |
| `<=` | 小于等于 |

> [!warning] 关键差异：PromQL 的比较运算符是**过滤（filtering）**语义
> 给定样本：
> ```
> process_open_fds{instance="localhost:9090",job="prometheus"} 14
> process_open_fds{instance="localhost:9100",job="node"} 7
> ```
> 表达式：
> ```promql
> process_open_fds > 10
> ```
> 结果：
> ```
> process_open_fds{instance="localhost:9090",job="prometheus"}  14
> ```
> 只有满足条件的样本被返回。**由于值不可能被改变，指标名被保留下来了。**
> 比较标量与时，标量在哪一侧都无所谓，**返回的永远是瞬时向量中的元素**。

> [!warning] 浮点相等比较的陷阱（高频考点）
> PromQL 处理的是浮点数，用 `==` / `!=` 要小心：浮点计算会因为具体数值和运算顺序不同而产生**极其微小**的差别。
> 若要对非整数值做相等判断，更好的办法是**检查差值是否小于某个很小的数（epsilon）**：
> ```promql
> (some_gauge - 1) < 1e-6 > -1e-6
> ```
> 含义：允许百万分之一的误差，判断 gauge 是否等于 1。

> [!note] 为什么两个标量之间不能做过滤比较？
> 为了与「两个标量做算术」保持一致，它只能返回标量；而**不存在「空标量」**（瞬时向量却有空向量），所以无法表达过滤语义。

##### 15.1.3 bool modifier（p260）

过滤式比较**主要用于告警规则**（第 18 章），**其他场合一般要避免**（脚注：配合 `or` 运算符小心使用也可以做到正确过滤，但更复杂、更易出错）。

看一个经典陷阱。想知道每个 job 有多少进程打开了超过 10 个文件描述符，直觉写法：

```promql
count without(instance)(process_open_fds > 10)
```
```
{job="prometheus"}  1
```

它正确指出有 1 个 Prometheus 进程超过 10 个 fd——**但它不会报告 Node exporter 有 0 个这样的进程**。

> [!warning] 这是个微妙的坑（subtle gotcha）
> 只要还有至少一个时间序列没被过滤掉，一切看起来都「正常」；被过滤光的那个 job **直接从结果里消失了，而不是显示 0**。

`bool` 修饰符解决它：把比较变成**返回 0（false）或 1（true）**而不做过滤：

```promql
process_open_fds > bool 10
```
```
{instance="localhost:9090",job="prometheus"} 1
{instance="localhost:9100",job="node"} 0
```

输入向量里每个样本都对应一个输出样本。然后再求和就得到你想要的结果：

```promql
sum without(instance)(process_open_fds > bool 10)
```
```
{job="prometheus"} 1
{job="node"} 0
```

同理，求「磁盘设备超过 4 个的机器所占比例」：

```promql
avg without(instance)(
  count without(device)(node_disk_io_now) > bool 4
)
```

> [!tip] 这个技巧的原理
> 先用 `count` 聚合算出每个 Node exporter 报告的磁盘数，再看有多少超过 4，最后跨机器求平均得到比例。
> 关键：bool 返回的值只可能是 0 和 1，于是
> - `count` = 机器总数
> - `sum` = 满足条件的机器数
> - `avg` = count 除以 sum，即**比例**

`bool` 也是**唯一能比较两个标量**的方式：

```promql
42 <= bool 13
```
```
0
```
`0` 表示 false。

#### 15.2 Vector Matching（p261）

标量与瞬时向量之间的运算能覆盖很多需求，但**两个瞬时向量之间的运算才是 PromQL 真正发光的地方**。

问题：一边是标量一边是向量时，显然标量要应用到每个样本上；**两边都是瞬时向量时，哪些样本该和哪些样本配对？** 这个配对过程就叫 **vector matching**。

##### 15.2.1 One-to-One（p262）

最简单的情况是一对一映射。给定：

```
process_open_fds{instance="localhost:9090",job="prometheus"} 14
process_open_fds{instance="localhost:9100",job="prometheus"} 7
process_max_fds{instance="localhost:9090",job="prometheus"} 1024
process_max_fds{instance="localhost:9100",job="node"} 1024
```

> [!note] 原书不一致（照抄并标注）
> 原文第二个 `process_open_fds` 的 `job` 写的是 `node`，而两个 `process_max_fds` 分别是 `prometheus` 和 `node`。按「一对一完美匹配」的论述，左右两侧标签应完全一致（除 `__name__` 外），因此此处 `job` 标签疑似笔误。核心结论不受影响。

求值：

```promql
  process_open_fds
/
  process_max_fds
```
结果：
```
{instance="localhost:9090",job="prometheus"} 0.013671875
{instance="localhost:9100",job="node"} 0.0068359375
```

**配对规则：除 `__name__` 外标签完全相同的样本被配到一起。** 若某一侧的样本在另一侧没有匹配，它**不会出现在结果里**（二元运算需要两个操作数）。

> [!warning] 排错第一法则
> 如果一个二元运算符返回了**空瞬时向量**而你期望有结果，**大概率是操作数样本的标签没配上**。常见原因是**某个标签只存在于一侧**。

**ignoring 子句**：像聚合的 `without` 一样，指定匹配时忽略某些标签。例如想知道每个实例花在 idle 模式上的时间占比：

```promql
  sum without(cpu)(rate(node_cpu_seconds_total{mode="idle"}[5m]))
/ ignoring(mode)
  sum without(mode, cpu)(rate(node_cpu_seconds_total[5m]))
```
```
{instance="localhost:9100",job="node"} 0.8423353718871361
```

- 第一个 sum 产出的向量**带 `mode="idle"`**，第二个 sum 产出的向量**没有 `mode`**。
- 正常情况下向量匹配会失败，`ignoring(mode)` 让 `mode` 在分组时被丢弃，匹配成功。
- 由于 `mode` 不在匹配组里，它**也不会出现在输出中**（脚注：`cpu` 被两侧 sum 都聚合掉了，所以也不在输出里）。

> [!tip] 用「标签流（label flow）」检查表达式
> 上面这个表达式**光看标签就能判断向量匹配是对的，不需要了解底层时间序列**：`cpu` 的移除在两侧是平衡的，`ignoring(mode)` 处理了「一侧有 mode 一侧没有」。
> 当涉及更多不同标签的时间序列时会更棘手，但**从标签如何流动的角度审视表达式，是发现错误的便捷方法**。

**on 子句**：像聚合的 `by` 一样，只考虑你列出的标签：

```promql
  sum by(instance, job)(rate(node_cpu_seconds_total{mode="idle"}[5m]))
/ on(instance, job)
  sum by(instance, job)(rate(node_cpu_seconds_total[5m]))
```

结果相同（脚注：这里其实可以省掉 `on(instance, job)`，因为左右两侧都只有 `instance` 和 `job` 两个标签）。但和 `by` 一样，`on` 的缺点是**你必须知道当前所有标签，以及将来在其他上下文中可能出现的标签**。

| 子句 | 类比 | 语义 |
|---|---|---|
| `ignoring(...)` | 聚合的 `without` | 匹配时**忽略**指定标签 |
| `on(...)` | 聚合的 `by` | 匹配时**只考虑**指定标签 |

**比较运算符两边都是瞬时向量时返回什么值？** → **返回左侧的值**。

```promql
  process_open_fds
>
  (process_max_fds * .5)
```
返回所有「打开的 fd 超过最大值一半」的实例的 `process_open_fds` 值（脚注：fd 耗尽会以各种有趣的方式搞坏应用，通常应确保应用始终有足够 fd）。

如果反过来写：

```promql
  (process_max_fds * .5)
<
  process_open_fds
```
你会得到「最大 fd 的一半」作为返回值。虽然**标签一样**，但这个值在**告警**（脚注：告警模板可以直接访问 PromQL 表达式的值，见第 298 页「Annotations and Templates」）或仪表盘里**没那么有用**。

> [!tip] 原则
> **一般情况下，当前值比限制值更有信息量**，所以请尽量把「最有趣的那个数」放在比较运算符的**左侧**。

##### 15.2.2 Many-to-One and group_left（p264）

把上一节表达式中的 `mode` matcher 去掉，求值：

```promql
  sum without(cpu)(rate(node_cpu_seconds_total[5m]))
/ ignoring(mode)
  sum without(mode, cpu)(rate(node_cpu_seconds_total[5m]))
```

会报错：

```
multiple matches for labels:
  many-to-one matching must be explicit (group_left/group_right)
```

原因：不再是一对一——**左侧每个样本对应着右侧一个样本，但左侧同组内有多个不同 `mode` 的样本**。

> [!warning] 这是一个隐蔽的失败模式
> 一个**后来才出现**的时间序列就可能破坏你的表达式。从标签流来看，`mode` 标签在左侧并没有被限制为只有一个取值（脚注：因为聚合掉 mode 而产生的「缺失的 mode 标签」，会被当作**空字符串**这一个标签值），所以你**可以预见到**这是个潜在问题。

这类错误通常源于表达式写错，因此 PromQL **默认不做任何「聪明」的猜测**，你必须**显式**用 `group_left` 修饰符声明要做多对一匹配。

`group_left` 表示**左侧操作数的分组里可以有多个匹配样本**（脚注：右侧每组仍只能有一个样本——`group_left` 只启用 many-to-one，**不启用 many-to-many**）：

```promql
  sum without(cpu)(rate(node_cpu_seconds_total[5m]))
/ ignoring(mode) group_left
  sum without(mode, cpu)(rate(node_cpu_seconds_total[5m]))
```

左侧组内每种 `mode` 各产出一个样本：

```
{instance="localhost:9100",job="node",mode="irq"} 0
{instance="localhost:9100",job="node",mode="nice"} 0
{instance="localhost:9100",job="node",mode="softirq"} 0.00005226389784152013
{instance="localhost:9100",job="node",mode="steal"} 0
{instance="localhost:9100",job="node",mode="system"} 0.01720353303949279
{instance="localhost:9100",job="node",mode="user"} 0.10345203045243238
{instance="localhost:9100",job="node",mode="idle"} 0.8608691486211044
{instance="localhost:9100",job="node",mode="iowait"} 0.01842302398912871
```

> [!note] `group_left` 的标签始终取自左侧（脚注原因）
> `group_left` 总是**从左侧操作数的样本取全部标签**。这确保「导致必须 many-to-one 的那些左侧额外标签」被保留下来。
> 脚注：若改用右侧的标签，左侧组内每个样本会得到**相同的标签**，从而产生冲突（clash）。

好处：比「为每种 mode 写一个 matcher 的一对一表达式」简单得多，一个表达式搞定。用途：

1. 计算某个指标内**每种标签值占整体的比例**（如上例）；
2. 把集群 **leader** 的某个指标与 **replica** 的做比较。

**group_left 的第二个用途：把 info 指标的标签加到其他指标上**

info 指标的作用（见第 90 页「Info」）：提供那些「对 target 或 metric 有用、但作为普通标签会把指标搞乱」的标签。

例如 `prometheus_build_info`：

```
prometheus_build_info{branch="HEAD",goversion="go1.10",
    instance="localhost:9090",job="prometheus",
    revision="bc6058c81272a8d938c05e75607371284236aadc",version="2.2.1"}
```

与 `up` 做 join：

```promql
  up
* on(instance) group_left(version)
  prometheus_build_info
```
```
{instance="localhost:9090",job="prometheus",version="2.2.1"} 1
```

- 你可以指定任意多个标签给 `group_left`，但通常只有一两个（脚注：没有办法要求「把所有标签都拷过来」，因为那样你就不知道输出指标到底有哪些标签了）。
- 这个做法**不关心左侧有多少插桩标签**，因为向量匹配是 many-to-one。
- 上例用了 `on(instance)`，前提是**每个 instance 标签在你的 Prometheus 里只用于一个 target**。情况不总如此，所以**可能还需要把 `job` 也加进 `on` 子句**。

**适用于「子对象（children）」的 info 指标**

`prometheus_build_info` 作用于整个 target；而 `node_hwmon_sensor_label`（见第 120 页「Hwmon Collector」）这类 info 风格指标作用于**另一个指标的 children**（脚注：只有一个 info 风格标签的指标是否要带 `_info` 后缀，业界约定尚未完全统一）：

```
node_hwmon_sensor_label{chip="platform_coretemp_0",instance="localhost:9100",
    job="node",label="core_0",sensor="temp2"} 1
node_hwmon_sensor_label{chip="platform_coretemp_0",instance="localhost:9100",
    job="node",label="core_1",sensor="temp3"} 1
node_hwmon_temp_celsius{chip="platform_coretemp_0",instance="localhost:9100",
    job="node",sensor="temp1"} 42
node_hwmon_temp_celsius{chip="platform_coretemp_0",instance="localhost:9100",
    job="node",sensor="temp2"} 42
node_hwmon_temp_celsius{chip="platform_coretemp_0",instance="localhost:9100",
    job="node",sensor="temp3"} 41
```

`node_hwmon_sensor_label` 的 children 只与 `node_hwmon_temp_celsius` 中**部分**序列匹配。因为知道只多出一个标签 `label`，可以用 `ignoring` + `group_left` 把它加进去：

```promql
  node_hwmon_temp_celsius
* ignoring(label) group_left(label)
  node_hwmon_sensor_label
```
```
{chip="platform_coretemp_0",instance="localhost:9100",
    job="node",label="core_0",sensor="temp2"} 42
{chip="platform_coretemp_0",instance="localhost:9100",
    job="node",label="core_1",sensor="temp3"} 41
```

> [!note] `sensor="temp1"` 消失了
> 因为 `node_hwmon_sensor_label` 里没有对应样本（如何匹配稀疏瞬时向量见第 251 页「or operator」）。

**group_right**：与 `group_left` 工作方式相同，只是「一」与「多」两侧互换——**多的一侧变成右侧操作数**；你在 `group_right` 中指定的标签会**从左侧拷到右侧**。

> [!tip] 为了一致性，**应优先使用 `group_left`**。

##### 15.2.3 Many-to-Many and Logical Operators（p267）

三个逻辑 / 集合运算符：

| 运算符 | 含义 |
|---|---|
| `or` | 并集（union） |
| `and` | 交集（intersection） |
| `unless` | 差集（set subtraction） |

> [!note] 没有 `not` 运算符
> 但第 266 页讨论的 `absent` 函数扮演了类似角色。

**逻辑运算符全部以 many-to-many 方式工作，而且是唯一支持 many-to-many 的运算符。** 它们与算术、比较运算符的不同之处：**不做任何数学运算，只关心某个组里是否有样本。**

**or operator（p267）**

上一节 `node_hwmon_sensor_label` 并没有为每个 `node_hwmon_temp_celsius` 都提供样本，所以只返回了**两侧都存在的**样本。**children 不一致、或 children 不是总存在的指标很难处理，但可以用 `or` 解决。**

`or` 的工作方式：**对每个分组，如果左侧组有样本，就返回左侧的；否则返回右侧组的样本。** 如果你熟悉 SQL，它的用法类似 SQL 的 `COALESCE` 函数，只不过还带标签。

接上例，用 `or` 补上缺失的 `node_hwmon_sensor_label` 序列。你需要的只是**另一个带有你所需标签的时间序列**，这里正好就是 `node_hwmon_temp_celsius`。它没有 `label` 标签，但其他标签都对得上，可以用 `ignoring` 忽略：

```promql
  node_hwmon_sensor_label
or ignoring(label)
  (node_hwmon_temp_celsius * 0 + 1)
```

产生了三个组：

- 前两组左侧（`node_hwmon_sensor_label`）有样本 → 返回左侧的，**包括指标名**（因为没有东西改变它）；
- 第三组（含 `sensor="temp1"`）左侧没有样本 → 使用右侧组的值。**因为对值做了算术运算，指标名被移除。**

> [!tip] `x * 0 + 1` 惯用法
> 把 `x` 这个瞬时向量的**所有值都变成 1**（脚注：NaN 仍然是 NaN，但实践中通常会有另一个同标签且无 NaN 的序列可用）。
> 这在你想用 `group_left` **拷贝标签**时也很有用——因为 **1 是乘法的单位元**，不会改变被乘的值。

现在可以把这个表达式替换掉原来的 `node_hwmon_sensor_label`：

```promql
  node_hwmon_temp_celsius
* ignoring(label) group_left(label)
  (
      node_hwmon_sensor_label
    or ignoring(label)
      (node_hwmon_temp_celsius * 0 + 1)
  )
```
```
{chip="platform_coretemp_0",instance="localhost:9100",
    job="node",sensor="temp1"} 42
{chip="platform_coretemp_0",instance="localhost:9100",
    job="node",label="core_0",sensor="temp2"} 42
{chip="platform_coretemp_0",instance="localhost:9100",
    job="node",label="core_1",sensor="temp3"} 41
```

`sensor="temp1"` 的样本现在出现了。它**没有 `label` 标签**——等价于说 `label` 标签的值是**空字符串**。

**更简单的场景**：指标没有任何插桩标签时。例如你用 textfile collector（见第 122 页）期望它暴露 `node_custom_metric`，若该指标不存在则希望返回 0。这时可以用与每个 target 关联的 `up` 指标：

```promql
  node_custom_metric
or
  up * 0
```

> [!warning] 这个写法有两个小问题
> 1. 即使**抓取失败**它也会返回值，而抓取来的指标不是这样工作的（脚注：`up` 不是抓取来的指标，Prometheus 在**每次抓取后**无论成功失败都会加上它）；
> 2. 它还会为**其他 job** 返回结果。
>
> 用 matcher 加过滤即可修正：
> ```promql
>   node_custom_metric
> or
>   (up{job="node"} == 1) * 0
> ```

**or 的另一个用法：取两个序列中较大的那个**

```promql
(a >= b) or b
```

- 若 `a` 更大 → 比较返回 `a`，然后 `or` 因为左侧组非空而返回左侧；
- 若 `b` 更大 → 比较返回空，`or` 因左侧组为空而返回 `b`。

**unless operator（p269）**

`unless` 的向量匹配方式与 `or` 相同，都基于左右操作数各分组是空还是有样本。

**语义：返回左侧组，除非右侧组有成员；若右侧组有成员，则该组返回空（无样本）。**

用途 1：按某个表达式**限制**返回哪些时间序列。例如想知道进程平均 CPU 使用率，但**排除**常驻内存小于 100 MB 的：

```promql
  rate(process_cpu_seconds_total[5m])
unless
  process_resident_memory_bytes < 100 * 1024 * 1024
```

用途 2：发现某个 target 上**缺失了某指标**：

```promql
  up{job="node"} == 1
unless
  node_custom_metric
```
会为**每一个缺失 `node_custom_metric` 的实例**返回一个样本，可用于告警。

- 与其他二元运算符一样，`unless` 默认分组时看**所有标签**。
- 若 `node_custom_metric` 有插桩标签，可以用 `on` 或 `ignoring` 只检查「是否至少存在一个相关序列」，而无需知道其他标签的值：
  ```promql
    up == 1
  unless on (job, instance)
    node_custom_metric
  ```
- 即使右侧组里有多个样本也没关系，因为 `unless` 用的是 **many-to-many** 匹配。

**and operator（p270）**

`and` 是 `unless` 的反面：**只有当匹配的右侧组有样本时，才返回左侧组；否则该匹配组返回空。** 你可以把它想成 **`if` 运算符**（脚注：Prometheus 2.x 之前 PromQL 有一个用于告警的 `IF` 关键字，所以虽然作者曾想把 `and` 改名为 `if`，但已不可能）。

最常见用途：**在告警中指定多个条件**。例如希望「延迟高 **且** 用户请求不止一点点」时才返回。对 Prometheus 中平均耗时超过 1 秒、且每秒至少 1 个请求的 handler（脚注：这是 Prometheus server 里最后一个没用秒的延迟指标，2.3.0 起被 `prometheus_http_request_duration_seconds` 取代）：

```promql
  (
      rate(http_request_duration_microseconds_sum{job="prometheus"}[5m])
    /
      rate(http_request_duration_microseconds_count{job="prometheus"}[5m])
  ) > 1000000
and
  rate(http_request_duration_microseconds_count{job="prometheus"}[5m]) > 1
```

> [!note] 这会为每个 prometheus job 的每个单独 handler 返回一个样本，即使有「每秒 1 个请求」的限制也可能有点刷屏。**告警时通常要先跨 job 聚合。**

`and` 也支持 `on` 和 `ignoring`。特别地，**`on()` 可用于让两个操作数之间完全没有共同标签的条件**——例如限制表达式只在一天中的某段时间返回结果：

```promql
  (
      rate(http_request_duration_microseconds_sum{job="prometheus"}[5m])
    /
      rate(http_request_duration_microseconds_count{job="prometheus"}[5m])
  ) > 1000000
and
  rate(http_request_duration_microseconds_count{job="prometheus"}[5m]) > 1
and on()
  hour() > 9 < 17
```

`hour` 函数（见第 263 页）返回一个**只有一个无标签样本**的瞬时向量，值是查询求值时间的 **UTC 小时数**。

#### 15.3 Operator Precedence（p271）

含多个二元运算符的表达式**不是简单地从左到右求值**，而是有一套与其他语言基本相同的优先级（从高到低）：

| 优先级 | 运算符 |
|---|---|
| 1 | `^` |
| 2 | `*` `/` `%` |
| 3 | `+` `-` |
| 4 | `==` `!=` `>` `<` `>=` `<=` |
| 5 | `unless` `and` |
| 6 | `or` |

例如 `a or b * c + d` 等价于 `a or ((b * c) + d)`。

> [!note] 结合性
> **除 `^` 外所有运算符都是左结合的**：
> - `a / b * c` 等价于 `(a / b) * c`
> - 但 `a ^ b ^ c` 等价于 `a ^ (b ^ c)`

可以用括号改变求值顺序。

> [!tip] 作者建议
> 在求值顺序**不是一眼就能看清**的地方**主动加括号**——毕竟不是每个人都背过运算符优先级。

> [!question] 第 15 章自测
> 1. 标量 `0` 与瞬时向量 `{} 0` 的区别？
> 2. 六个算术运算符？`some_gauge + 0` 的结果还有指标名吗？为什么？
> 3. PromQL 的比较运算符与其他语言最大的不同是什么？为什么过滤式比较要慎用？
> 4. 浮点数做 `==` 比较的正确姿势是什么？
> 5. `count without(instance)(process_open_fds > 10)` 有什么坑？如何用 `bool` 修正？
> 6. `bool` 还有什么别的用途（关于标量比较）？
> 7. 一对一向量匹配的配对规则是什么？`ignoring` 与 `on` 分别类比聚合的什么？为什么一般更推荐 `ignoring`？
> 8. 两个瞬时向量做比较运算时，返回值取哪一侧？为什么要这样安排？
> 9. 什么情况下会报 `multiple matches for labels: many-to-one matching must be explicit`？怎么修？
> 10. `group_left` 的标签取自哪一侧？为什么？`group_right` 与它的差别？为了一致性应优先用哪个？
> 11. 用 `group_left(version)` 把 info 指标标签 join 到 `up` 上的写法是什么？为什么 `on(instance)` 有时不够？
> 12. 三个逻辑运算符的语义？为什么说它们是唯一支持 many-to-many 的？
> 13. `x * 0 + 1` 惯用法有什么用？为什么用 `* 1` 而不是别的数？
> 14. `(a >= b) or b` 实现了什么？
> 15. `unless` 的一个典型告警用法是什么？`and on() hour() > 9 < 17` 实现了什么？
> 16. 写出 PromQL 运算符优先级表；`^` 的结合性与其他运算符有何不同？

### 第 16 章 Functions（p273）

> [!abstract] 本章主线
> Prometheus 2.2.1 一共有 **46 个函数**。
> - **几乎所有 PromQL 函数都返回瞬时向量**；只有两个例外（`time` 和 `scalar`）返回标量。
> - **没有函数返回区间向量**；但 `rate`、`avg_over_time` 等多个函数**以区间向量为输入**。
> - 换句话说：函数要么**跨单个时间序列的多个样本**（区间向量输入）工作，要么**跨瞬时向量的多个序列**工作。**没有任何单个函数能一次处理整个区间向量。**
> - **PromQL 是静态类型的**，函数不会根据输入类型改变返回类型，输入类型也是固定的。若一个函数需要处理两种不同类型，就用**两个不同的名字**——例如在瞬时向量上用 `avg` 聚合器，在区间向量上用 `avg_over_time` 函数。
> - 函数没有官方分类，作者按相关性分组（本章沿用）。

#### 16.1 Changing Type（p273）

##### 16.1.1 vector（p274）

`vector` 接受一个标量，转换成**含一个无标签样本**的瞬时向量：

```promql
vector(1)
```
```
{} 1
```

用途：当你需要**确保表达式一定返回结果**，但又不能依赖任何特定时间序列存在时。例如：

```promql
sum(some_gauge) or vector(0)
```
即使 `some_gauge` 没有样本，也**总是返回一个样本**。

> [!tip] 视场景而定，第 244 页的 `bool` 修饰符可能比 `or` 运算符更合适。

##### 16.1.2 scalar（p274）

`scalar` 接受**只含一个样本**的瞬时向量，转成标量。若样本数**不是恰好一个**，返回 **NaN**。

主要用于处理标量常量，但又想用那些只作用于瞬时向量的数学函数。例如想要「2 的自然对数」这个标量，与其硬写 `0.6931471805599453`（还得指望读者认出这个数），不如：

```promql
scalar(ln(vector(2)))
```

也能让某些表达式更好写。例如想看哪些服务器是今年启动的，可以写：

```promql
  year(process_start_time_seconds)
==
  scalar(year())
```
而不是：
```promql
  year(process_start_time_seconds)
== on() group_left
  year()
```
因为**标量比较比带 `group_left` 的向量匹配更容易理解**，而且这里你明确知道 `year` 只会返回一个样本。

> [!warning] `scalar` 要慎用：它会丢掉所有标签
> 用 `scalar` 会**丢失全部标签，也就失去了做向量匹配的能力**。例如：
> ```promql
>   sum(rate(node_cpu_seconds_total{mode!="idle",instance="localhost:9090"}[5m]))
> /
>   scalar(count(node_cpu_seconds_total{mode="idle",instance="localhost:9090"))
> ```
> 这能算出一**台**机器 CPU 非空闲的时间占比，但你**必须为每个实例改写并重新求值**这个表达式。
> 而充分发挥 PromQL 威力可以一次算出所有机器：
> ```promql
>   sum without (cpu, mode)(
>      rate(node_cpu_seconds_total{mode!="idle"}[5m])
>   )
> /
>   count without(cpu, mode)(node_cpu_seconds_total{mode="idle"})
> ```

#### 16.2 Math（p275）

数学函数对瞬时向量做标准数学运算（取绝对值、取对数等）。

> [!note] 通性：**每个样本独立处理，返回值中指标名被移除。**

##### 16.2.1 abs（p275）

取绝对值（负数变正数）：

```promql
abs(process_open_fds - 15)
```
返回每个进程打开的 fd 数距离 15 有多远——5 和 25 都返回 10。

##### 16.2.2 ln, log2, and log10（p275）

分别以 $e$、2、10 为底取对数。`ln` 即自然对数。

用途：感知数值的**数量级差异**。例如算某个 API 端点过去一小时成功率有几个 9（脚注：99% 成功率就是两个 9）：

```promql
log10(
  1 - (
      sum without(instance)(rate(requests_failed_total[1h]))
    /
      sum without(instance)(rate(requests_total[1h]))
  )
) * -1
```

> [!tip] 换底公式
> 想要其他底的对数，用换底公式。例如对瞬时向量 `x` 取以 3 为底的对数：
> ```promql
> ln(x) / ln(3)
> ```

也可用于绘图：当值域跨度很大、普通线性图无法恰当表达时使用。不过**通常最好依赖 Grafana 等工具内置的 log 绘图选项**，而不是用这些函数，因为工具能优雅处理边界情况（如负数取对数返回 NaN）。

##### 16.2.3 exp（p276）

自然指数，是 `ln` 的逆运算：

```promql
exp(vector(1))
```
```
{} 2.718281828459045
```
即欧拉数 $e$。

##### 16.2.4 sqrt（p276）

平方根：

```promql
sqrt(vector(9))
```
```
{} 3
```

`sqrt` 早于幂运算符 `^` 出现，所以等价于：

```promql
vector(9) ^ 0.5
```

> [!tip] 其他次方根同理
> 例如立方根（三次方根）：
> ```promql
> vector(9) ^ (1/3)
> ```

##### 16.2.5 ceil and floor（p277）

`ceil` 向上取整，`floor` 向下取整：

```promql
ceil(vector(0.1))
```
```
{} 1
```

##### 16.2.6 round（p277）

四舍五入到最近的整数。**恰好处于两个整数中间时向上取整**：

```promql
round(vector(5.5))
```
```
{} 6
```

`round` 还支持**可选的第二个参数**（标量），表示取整到该数的**最近倍数**：

```promql
round(vector(2446), 1000)
```
```
{} 2000
```

等价于 `round(vector(2446) / 1000) * 1000`，但更好用、更好懂。

##### 16.2.7 clamp_max and clamp_min（p278）

有时指标会返回远超正常范围的**虚假值**（例如本应为正的 gauge 偶尔变成极大负数）。`clamp_max` / `clamp_min` 分别给瞬时向量的值加**上界 / 下界**。

例如你不相信进程打开的 fd 会少于 10：

```promql
clamp_min(process_open_fds, 10)
```
```
{instance="localhost:9090",job="prometheus"} 46
{instance="localhost:9100",job="node"} 10
```

#### 16.3 Time and Date（p278）

Prometheus 提供若干时间函数，大多是省去你自己写日期逻辑的**便利函数**。

> [!note] **Prometheus 完全使用 UTC，没有时区概念。**

##### 16.3.1 time（p278）

最基本的函数，返回**查询求值时间**距 Unix 纪元（脚注：1970-01-01 00:00:00 UTC）的**秒数**，类型是**标量**：

```promql
time()
```
```
1518618359.529
```

若配合 `query_range` 使用，**每一步结果都不同**（每步求值时间不同）。

> [!tip] Prometheus 最佳实践
> 应暴露「某件你关心的事**发生的 Unix 秒时间戳**」，而不是「距此事发生已过多久」。前者更可靠——不会因指标没被更新而失真。然后可以用 `time` 函数把它换算成时长。
> 例如看进程已运行多久：
> ```promql
> time() - process_start_time_seconds
> ```
> ```
> {instance="localhost:9090",job="prometheus"} 313.5699999332428
> {instance="localhost:9100",job="node"} 322.25999999046326
> ```
> 类似地，若有批处理任务把「上次成功时间」推到 Pushgateway（见第 71 页），可找出过去一小时都没成功的任务：
> ```promql
> time() - my_job_last_success_seconds > 3600
> ```

##### 16.3.2 minute, hour, day_of_week, day_of_month, days_in_month, month, and year（p279）

`time` 覆盖大部分场景，但有时需要基于**时钟 / 日历**的逻辑。从 `time` 换算成分钟、小时不难（脚注：分钟数 = `floor(vector(time() / 60 % 60))`），但再往后就得考虑闰日之类的问题了。

这些函数**都返回「查询求值时间」的对应值**，形式是**只含一个无标签样本的瞬时向量**。作者写书时是 2018 年 2 月 14 日（周三）13:39 UTC：

| 表达式 | 结果 |
|---|---|
| `minute()` | `{} 39` |
| `hour()` | `{} 13` |
| `day_of_week()` | `{} 3` |
| `day_of_month()` | `{} 14` |
| `days_in_month()` | `{} 28` |
| `month()` | `{} 2` |
| `year()` | `{} 2018` |

- `day_of_week` **以 0 表示周日**，所以这里的 3 是周三。
- 想检查今天是不是当月最后一天，可以比较 `day_of_month` 与 `days_in_month`。

> [!note] 为什么这些函数不返回标量？
> 因为它们**都接受一个可选参数**（脚注：默认值是 `vector(time())`），以便你传入瞬时向量。例如看进程是哪一年启动的：
> ```promql
> year(process_start_time_seconds)
> ```
> ```
> {instance="localhost:9090",job="prometheus"} 2018
> {instance="localhost:9100",job="node"} 2018
> ```
> 还可以数出本月启动了多少进程：
> ```promql
> sum(
>     (year(process_start_time_seconds) == bool scalar(year()))
>   *
>     (month(process_start_time_seconds) == bool scalar(month()))
> )
> ```
> 这里利用了「**乘法运算符作用在取值 1/0 的布尔上时，等价于 `and`**」这一点。

##### 16.3.3 timestamp（p280）

`timestamp` 与其他时间函数不同：它看的是**样本的时间戳**而不是值。

回顾（第 219 页「Instant Vector」、第 223 页「query」）：来自**所有运算符、函数、query_range HTTP API、以及返回瞬时向量的 query HTTP API** 的样本时间戳，都是**查询求值时间**；而**来自瞬时向量选择器的瞬时向量**，其样本时间戳是**真实时间戳**（脚注：若给 query HTTP API 传区间向量选择器，返回的也是原始时间戳）。`timestamp` 让你能拿到这些真实时间戳。

例如查看每个 target 上一次抓取是何时开始的：

```promql
timestamp(up)
```
因为**一次抓取产生的数据，默认时间戳就是抓取开始的时间**。同样，记录规则（第 17 章）产生样本的时间戳是**规则组的执行时间**。

其他用途（想看原始调试数据最好还是用 query HTTP API + 区间向量选择器）：

```promql
node_time_seconds - timestamp(node_time_seconds)
```
返回「Prometheus 启动抓取 Node exporter 的时刻」与「Node exporter 认为的当前时刻」之差。虽然不是 100% 精确（会随机器的负载而变），但**无需 1 秒抓取间隔**就能知道时间是否差了几秒。

#### 16.4 Labels（p281）

理想世界里，系统不同部分用的标签名/值是一致的，不会一处叫 `customer` 另一处叫 `cust`。最佳实践是**在源码里解决**，退而求其次用 `metric_relabel_configs`（见第 148 页），但不总是可行——于是有了两个标签函数。

##### 16.4.1 label_replace（p281）

对标签值做**正则替换**。例如需要把 `node_disk_read_bytes_total` 的 `device` 标签变成 `dev` 才能做向量匹配（脚注：实际上因为它是计数器，你会先 rate 再 label_replace）：

```promql
label_replace(node_disk_read_bytes_total, "dev", "${1}", "device", "(.*)")
```
```
node_disk_read_bytes_total{dev="sda",device="sda",instance="localhost:9100",
    job="node"} 4766305792
```

> [!note] 与众不同的点：`label_replace` **不移除指标名**
> 因为作者假定「你到了要用 `label_replace` 的地步，肯定是在做某种不寻常的事」，移除指标名只会让事情更难。

参数顺序：**输入的瞬时向量、输出标签名、replacement、源标签名、正则表达式**。

- 与 relabelling 的 `replace` 动作类似，但**只能用一个标签作为源标签**。
- 若某样本的正则**不匹配**，该样本**原样返回**。

##### 16.4.2 label_join（p281）

把多个标签值**拼接**起来，类似 relabelling 中的 `source_labels`。例如把 `job` 和 `instance` 拼成一个新标签：

```promql
label_join(node_disk_read_bytes_total, "combined", "-", "instance", "job")
```
```
node_disk_read_bytes_total{combined="localhost:9100-node",device="sda",
    instance="localhost:9100",job="node"} 4766359040
```

- 与 `label_replace` 一样**不移除指标名**。
- 参数：**输入瞬时向量、输出标签名、分隔符、以及零个或多个标签名**。

> [!warning] 别滥用
> 你可以把 `label_join` 与 `label_replace` 组合出 `replace` relabel 动作的完整功能，**但到那一步你就该认真考虑改用 `metric_relabel_configs`，或者直接修源指标了**。

#### 16.5 Missing Series and absent（p282）

如第 251 页「Many-to-Many and Logical Operators」所述，`absent` 扮演 **`not` 运算符**的角色：

- 传入**非空**瞬时向量 → 返回**空**瞬时向量；
- 传入**空**瞬时向量 → 返回一个**只含一个样本、值为 1** 的瞬时向量。

你也许以为这个样本没有任何标签（因为确实没有标签可用），但 `absent` 更聪明一点：**如果参数是瞬时向量选择器，它会使用其中所有相等匹配器（equality matchers）的标签**。

| 表达式 | 结果 |
|---|---|
| `absent(up)` | 空瞬时向量 |
| `absent(up{job="prometheus"})` | 空瞬时向量 |
| `absent(up{job="missing"})` | `{job="missing"} 1` |
| `absent(up{job=~"missing"})` | `{} 1` |
| `absent(non_existent)` | `{} 1` |
| `absent(non_existent{job="foo”,env="dev"})` | `{job="foo”,env="dev"} 1` |
| `absent(non_existent{job="foo”,env="dev"} * 0)` | `{} 1` |

> [!note] 注意最后一行的差别
> 一旦对选择器做了算术运算（`* 0`），它就不再是「瞬时向量选择器」，`absent` 也就**无法提取匹配器的标签**，于是返回 `{} 1`。

**`absent` 的典型用途：检测整个 job 是否从服务发现中消失了。**

> [!warning] 为什么 `up == 0` 告警不够
> 当**根本没有 target** 来产生 `up` 指标时，`up == 0` 根本不会触发！**即使你用的是 `static_configs`，也值得配一条这样的告警**，以防 `prometheus.yml` 的生成过程出问题。
> 若你想告警「某个 target 上**缺少某个具体指标**」，请用 `unless`（见第 253 页）。

#### 16.6 Sorting with sort and sort_desc（p283）

PromQL **一般不规定瞬时向量内元素的顺序**，所以顺序可能每次求值都变。但如果把 `sort` / `sort_desc` 放在表达式的**最后一步**求值，瞬时向量就会**按值排序**：

```promql
sort(node_filesystem_size_bytes)
```
```
node_filesystem_free_bytes{device="tmpfs",fstype="tmpfs",
    instance="localhost:9100",job="node",mountpoint="/run/lock"} 5238784
node_filesystem_free_bytes{device="/dev/sda1",fstype="vfat",
    instance="localhost:9100",job="node",mountpoint="/boot/efi"} 70300672
node_filesystem_free_bytes{device="tmpfs",fstype="tmpfs",
    instance="localhost:9100",job="node",mountpoint="/run"} 817094656
node_filesystem_free_bytes{device="tmpfs",fstype="tmpfs",
    instance="localhost:9100",job="node",mountpoint="/run/user/1000"} 826912768
node_filesystem_free_bytes{device="/dev/sda5",fstype="ext4",
    instance="localhost:9100",job="node",mountpoint="/"} 30791843840
```

- 这些函数的效果**只是装饰性的**，但在报表脚本里能省点事。
- **NaN 总是被排到最后**，所以 `sort` 和 `sort_desc` **并不完全是互为逆序**。

> [!note] `topk` / `bottomk` 聚合器返回的瞬时向量，**在聚合组内已经是排好序的**。

> [!note] 原书笔误（照抄并标注）
> 上例的表达式写的是 `sort(node_filesystem_size_bytes)`（size），但输出样本的指标名却是 `node_filesystem_free_bytes`（free），且数值（如 `/run/lock` = 5238784）与第 13 章 `node_filesystem_free_bytes` 的示例一致。原文照抄，理解结论即可。

#### 16.7 Histograms with histogram_quantile（p283）

第 215 页「Histogram」已初步介绍。`histogram_quantile` **内部有点像一个聚合器**：它把样本按类似 `without(le)` 的方式分组，然后从它们的值计算分位数。

```promql
histogram_quantile(
    0.90,
    rate(prometheus_tsdb_compaction_duration_seconds_bucket[1d]))
```
计算过去一天 Prometheus compaction 延迟的 0.9 分位数（90th percentile）。

> [!warning] 两条硬性前提
> 1. 分位数取值**必须在 0 到 1 之间**，超出范围没有意义，会产生 **infinity**。
> 2. 桶的值**必须是累积的（cumulative）**，且**必须有 `+Inf` 桶**（见第 52 页「Cumulative Histograms」）。

> [!note] 为什么必须先 rate
> 对 Prometheus histogram 类型暴露的桶，**必须先 rate**，因为 `histogram_quantile` 需要 **gauge** 才能工作。
> 但有极少数 exporter 暴露的「类直方图」序列，其桶本身就是 gauge 而非计数器——遇到这种可以**直接**用 `histogram_quantile`。

#### 16.8 Counters（p284）

> [!abstract] Counter 类函数的共性
> 「Counters」不仅包括 counter 指标，还包括 summary / histogram 的 `_sum`、`_count`、`_bucket` 序列。
> - 计数器**只能上升**。应用启动或重启时计数器**归零**，counter 类函数会**自动**考虑这一点。
> - 计数器的原始值本身没多大用，你几乎总是要用某个 counter 函数把它转成 gauge。
> - **所有 counter 函数都以区间向量为参数、返回瞬时向量**；区间向量里**每个时间序列独立处理**，每个最多返回一个样本。
> - **若某个时间序列在你给的区间里只有一个样本，用这些函数将得不到任何输出。**

##### 16.8.1 rate（p284）

`rate` 是你用得最多的 counter 函数，很可能也是你用得最多的 PromQL 函数。它返回**区间向量里每个时间序列每秒增长多快**：

```promql
rate(process_cpu_seconds_total[1m])
```
```
{instance="localhost:9090",job="prometheus"} 0.0018000000000000683
{instance="localhost:9100",job="node"} 0.005
```

> [!note] 考点：rate 如何处理计数器重置
> `rate` **自动处理 counter reset**——**任何下降都被视为一次重置**。例如时间序列值为 `[5,10,4,6]`，会被当作 `[5,10,14,16]` 处理。
> 前提：`rate` 假定**被监控的 target 相对抓取间隔而言是长生命周期的**，因为它无法在很短时间内检测到多次重置。若你的 target 预期**存活时间少于几个抓取间隔**，也许该考虑基于日志的监控方案。

**rate 如何处理序列的出现与消失**：例如某个实例启动后又崩溃了。若计数器以约 10/秒增长但只跑了半小时，那么 `rate(x_total[1h])` 会返回约 **5/秒**。

> [!warning] rate 的值很少是精确的
> 原因：不同 target 的抓取发生在不同时刻（存在 jitter）；query_range 的 step 很少与抓取完美对齐；抓取偶尔会失败。面对这些挑战，`rate` 被设计成**稳健的**，其结果的正确性应当**在时间上平均来看**。
> `rate` **并不打算捕捉每一次增量**（实例在两次抓取之间死掉，增量就是会丢）。对**变化极慢**的计数器（一小时才增几次）这可能造成 artifacts。
> `rate` 也**只能处理计数器的「变化」**：如果一个 counter 序列带着值 100 出现，`rate` 无法判断这些增量是刚刚发生的，还是这个 target 已经跑了几年、只是刚刚才被服务发现返回从而被抓取。

> [!tip] 区间选择经验值（重要）
> **建议区间向量的 range 至少是抓取间隔的 4 倍**（four times your scrape interval）。这样即使抓取慢、摄入慢、并且发生过**一次**抓取失败，你也总是至少有两个样本可用。
> 例如 1 分钟抓取间隔可以用 4 分钟 rate，但**通常向上取整到 5 分钟 rate**（脚注：「5 分钟 rate」是口语说法，指 `rate(x_total[5m])` 这种 range 为 5 分钟的 rate）。
> 另外，**为了保持理智，建议同一个 Prometheus 里所有 rate 都用相同的 range**——不同 range 的 rate 输出**不可比较**，而且很难追踪。

> [!note] 作者对 rate 的评价
> 你可能想问：有这么多实现细节和注意事项，`rate` 能不能改简单点？有多种解法，但**每一种都有优点也有缺点**——修掉一个表面问题，就会冒出另一个问题。`rate` 是在所有这些关切之间取得的**良好平衡**，提供了适合运维监控的稳健方案。
> 如果你遇到任何 rate 类函数都不能满足需求的情况，作者建议**改用日志数据继续调试**——日志没有这些顾虑，能给出精确答案。

##### 16.8.2 increase（p286）

`increase` 只是 `rate` 之上的**语法糖**：

$$
\text{increase}(x\_total[5m]) \equiv \text{rate}(x\_total[5m]) \times 300
$$

即 rate 的结果乘以区间向量的 range（秒数）。逻辑上其余完全相同。

> [!warning] 使用建议
> **秒是 Prometheus 的基础单位**，所以 `increase` **只应在向人展示数值时使用**。在你的**记录规则和告警里，最好坚持用 `rate`** 以保持一致。

> [!note] 考点：为什么 `increase` 会返回非整数（ extrapolation 外推）
> `rate` / `increase` 的稳健性带来的一个后果：**输入是整数时也可能返回非整数**。
> 假设某时间序列的数据点为 `21@2`、`22@7`、`24@12`，在查询时间 15 秒时计算 `increase(x_total[15s])`：
> - 实际增量是 3，发生在 10 秒内，你可能期望结果是 3；
> - 但 rate 是在 **15 秒**的区间上取的，为了**不低估**正确答案，这 10 秒的数据被**外推（extrapolate）**到 15 秒，于是 `increase` 结果是 **4.5**。
>
> **外推规则**：若首/末样本落在「数据平均间隔的 110%」之内，`rate` 与 `increase` 就假定该时间序列延续到区间边界之外；否则假定该序列在样本之外存在**半个间隔**的时间，但**值不会低于零**。

##### 16.8.3 irate（p286）

`irate` 与 `rate` 一样返回计数器每秒增长率，但**算法简单得多：只看区间向量里最后两个样本**。

| 对比 | `rate` | `irate` |
|---|---|---|
| 使用的样本 | 区间内全部 | **只最后两个** |
| 响应速度 | 较慢（有平均） | **快得多** |
| 对 range 与抓取间隔的关系 | 需要 ≥4 倍抓取间隔 | **不太需要关心** |
| 适用场景 | 通用，**告警应用它** | **只能用于完全放大（fully zoomed in）的图** |
| 缺点 | 迟钝 | 没有平均 → 图更**易变（volatile）**、更难读；对短暂尖峰/凹陷敏感 |

> [!warning] **不要用 `irate` 做告警**——它对短暂的尖峰和凹陷很敏感，请用 `rate`。
> 脚注 8：如果 query_range 的 step 大于抓取间隔，用 `irate` 会**跳过数据**。
> 脚注 9：`irate` 是 *instant rate* 的缩写。

> [!info] 建议复习原书图表：第 287 页 - 图 16-1 CPU usage of a Node exporter viewed with rate and irate
> **核心结论**：同一份 CPU 使用数据，5 分钟 `rate` 的曲线**平滑**，`irate` 的曲线**剧烈波动、毛刺多**。这正是「irate 只用最后两个样本、不做平均」的直观体现——**所以 irate 只适合完全放大的图，不适合告警**。

##### 16.8.4 resets（p287）

有时你怀疑某个计数器重置得过于频繁。`resets` 返回区间向量中每个时间序列**重置了多少次**：

```promql
resets(process_cpu_seconds_total[1h])
```
指示进程 CPU 时间在过去一小时重置了多少次。这应当等于**进程重启的次数**（脚注：其实 `changes(process_start_time_seconds[1h])` 是更好的数重启次数的方法），但如果你有个 bug 让计数器倒退，这个值会更高。

- `resets` 定位为**计数器的调试工具**：计数器重置过于频繁、或非单调的计数器会造成图上出现**大的尖峰**这类 artifacts。
- 不过有些用户也会用它来知道「某个 gauge 被观测到下降了多少次」。

#### 16.9 Changing Gauges（p288）

与计数器不同，**gauge 的值本身就有用**，可以直接用二元运算符和聚合器。但有时你想**分析 gauge 的历史**，为此有一组函数。

> [!note] 与 counter 函数一样：这些函数**以区间向量为输入**，返回一个瞬时向量，输入中**每个时间序列最多一个样本**。

##### 16.9.1 changes（p288）

有些 gauge 预期极少变化，例如**进程启动时间**在进程生命周期内不变（脚注：虽然也有过例外，如某云厂商的内核提供了错误指标——见 prometheus/client_golang issue 289）。`changes` 让你数出 gauge 变化了几次：

```promql
changes(process_start_time_seconds[1h])
```
告诉你进程在过去一小时重启了多少次。**跨整个应用聚合**就能发现应用是否处于「缓慢崩溃循环（slow crash loop）」中。

> [!note] 由于指标采样的本质，Prometheus 未必抓得足够频繁以看到每一次变化。但如果一个进程重启得那么频繁，你仍然能通过这个方法、或通过 `up` 为 0 检测到它。
> `changes` 也可用于 `process_start_time_seconds` 之外「gauge 发生变化」这件事本身让你感兴趣的其他场景。

##### 16.9.2 deriv（p288）

通常你会想知道 gauge 变化得**有多快**——例如一个积压（backlog）是否正在增长、增长得多快。这让你不仅能告警「积压高于期望值」，还能告警「它**还没有开始下降**」。

你可以写 `x - x offset 1h`，但它**只用了两个样本**，缺乏稳健性，容易受单个离群值影响。`deriv` 使用**最小二乘回归**（脚注：也称简单线性回归，simple linear regression）估计区间向量中每个时间序列的**斜率**：

```promql
deriv(process_resident_memory_bytes[1h])
```
基于过去一小时的样本，计算常驻内存**每秒变化多快**。

##### 16.9.3 predict_linear（p289）

`predict_linear` 比 `deriv` 更进一步：**基于给定区间的数据，预测 gauge 未来的值**。

```promql
predict_linear(node_filesystem_free_bytes{job="node"}[1h], 4 * 3600)
```
基于过去一小时的样本，预测**每个文件系统四小时后**还剩多少空闲空间。

大致等价于：

```promql
  deriv(node_filesystem_free_bytes{job="node"}[1h]) * 4 * 3600
+
  node_filesystem_free_bytes{job="node"}[1h]
```
但 `predict_linear` **略微更准确**，因为它使用了回归的**截距（intercept）**。

> [!tip] 为什么资源类告警应该用 predict_linear
> **静态阈值**（如「剩余 1 GB」）或**百分比阈值**（如「剩余 10%」）在不同大小的磁盘上都会有**误报和漏报**：1 GB 阈值对 1 TB 文件系统**告警太晚**，对 2 GB 文件系统又**告警太早**。`predict_linear` **在所有尺寸上都表现更好**。

> [!warning] 调参提示
> 需要花些功夫调「range 取多长」和「往前预测多久」。如果数据存在**规律的锯齿（sawtooth）模式**，你要确保 range **足够长**，才不会把周期中上升的那一段无限外推出去。

##### 16.9.4 delta（p289）

`delta` 与 `increase` 类似，但**没有计数器重置处理**。

> [!warning] **应当避免使用 `delta`**——它会过度受单个离群值影响。请用 `deriv`；如果你真的只想与「某个时刻之前的值」比较，用 `x - x offset 1h`。

##### 16.9.5 idelta（p289）

取区间内**最后两个样本**并返回它们的差值。`idelta` 面向**高级用例**：例如有些人不喜欢 `rate` / `irate` 的工作方式，于是用 `idelta` + **记录规则**自己实现想要的行为，而不必往 PromQL 里塞进各种 rate 的微妙变体。

##### 16.9.6 holt_winters（p290）

实现 **Holt-Winters 双重指数平滑**（脚注：作者怀疑这个函数**命名有误**，见 prometheus/prometheus issue 2458）。

Gauge 有时非常**尖刺（spiky）**、难以阅读，做点平滑通常有好处。最简单的办法是 `avg_over_time`，但你也可能想要更精细的东西。

- 该函数遍历时间序列的样本，**跟踪目前的平滑值**，并提供**数据趋势的估计**。
- 每个新样本根据两个因素被纳入：**平滑因子（smoothing factor）**——旧数据相对新数据有多重要；**趋势因子（trend factor）**——趋势有多重要。

```promql
holt_winters(process_resident_memory_bytes[1h], 0.1, 0.5)
```
以平滑因子 0.1、趋势因子 0.5 平滑内存使用量。**两个因子都必须在 0 到 1 之间。**

#### 16.10 Aggregation Over Time（p290）

`avg` 这类聚合器作用于**瞬时向量里的样本**。还有一组 `xxx_over_time` 函数施加**相同逻辑，但作用于区间向量里某个时间序列的多个值**：

| 函数 | 含义 |
|---|---|
| `sum_over_time` | 区间内求和 |
| `count_over_time` | 区间内样本计数 |
| `avg_over_time` | 区间内平均 |
| `stddev_over_time` | 区间内标准差 |
| `stdvar_over_time` | 区间内方差 |
| `min_over_time` | 区间内最小 |
| `max_over_time` | 区间内最大 |
| `quantile_over_time` | 区间内分位数 |

例如查看 Prometheus 观测到的某进程**峰值内存**：

```promql
max_over_time(process_resident_memory_bytes[1h])
```
再进一步，跨整个应用计算：

```promql
max without(instance)(max_over_time(process_resident_memory_bytes[1h]))
```

> [!warning] 两个重要限制
> 1. **这些函数只使用样本的值**，**没有基于样本间隔时长的加权**，也没有任何其他与时间戳相关的逻辑。因此**如果你改了抓取间隔**，`avg_over_time`、`quantile_over_time` 这类函数就会**偏向抓取更频繁的那段时间**；同理，若某段时间抓取失败，那段时间在结果中的代表性就更低。
> 2. 这些函数**用于 gauge**（脚注：`count_over_time` 因为忽略值，对任何类型的指标调试都有用）。**不能对一个 rate 再取 `avg_over_time`**，因为 `rate` 返回的是**瞬时**向量而非区间向量：
>    ```promql
>    avg_over_time(rate(x_total[5m])[1h])
>    ```
>    会产生 **parse error**。
>    但 `rate` 本身已经是在算一段时间上的平均，所以**直接加大 rate 的 range** 即可：
>    ```promql
>    rate(x_total[1h])
>    ```
>    如何把函数的瞬时向量输出作为「需要区间向量的函数」的输入，见下一章**记录规则**。

> [!question] 第 16 章自测
> 1. PromQL 函数的返回类型通性是什么？哪两个函数返回标量？有返回区间向量的函数吗？
> 2. 为什么说 PromQL 是静态类型的？`avg` 与 `avg_over_time` 的命名差别说明了什么？
> 3. `vector(1)` 返回什么？`sum(some_gauge) or vector(0)` 解决什么问题？
> 4. `scalar()` 在什么情况下返回 NaN？为什么作者说要**限制** `scalar` 的使用？
> 5. 用 `log10` 算「成功率有几个 9」的表达式怎么写？换底公式怎么用？
> 6. `round` 的第二个可选参数是什么语义？`round(vector(2446), 1000)` 等于多少？
> 7. `clamp_min` / `clamp_max` 解决什么问题？
> 8. Prometheus 的时间基准是什么？为什么建议暴露「事件发生的 Unix 时间戳」而不是「距今多久」？
> 9. `day_of_week()` 的 0 代表星期几？这些日历函数为什么会返回瞬时向量而不是标量？
> 10. `timestamp(up)` 为什么能告诉你「上次抓取何时开始」？
> 11. `label_replace` 的参数顺序？它与众不同的一点是什么？`label_join` 呢？
> 12. `absent(up{job="missing"})` 与 `absent(up{job=~"missing"})` 的结果有何差别？为什么？`absent(x * 0)` 呢？
> 13. 为什么「整个 job 从服务发现消失」不能用 `up == 0` 告警？
> 14. `sort` 与 `sort_desc` 是严格互逆的吗？为什么？
> 15. `histogram_quantile` 的两条硬性前提是什么？
> 16. `rate` 如何处理 counter reset？为什么区间要 ≥4 倍抓取间隔？为什么同一 Prometheus 里建议统一 rate 的 range？
> 17. `increase` 与 `rate` 的关系（用公式表示）？为什么 `increase` 会返回非整数？外推规则是什么？
> 18. `irate` 与 `rate` 的对比（样本数、响应速度、适用场景）？为什么告警不能用 `irate`？
> 19. `resets` 的用途？数重启次数更好的方法是什么？
> 20. `deriv` 用什么算法？`predict_linear` 相对「deriv × 时长 + 当前值」为什么更准确？
> 21. 为什么 `delta` 要避免用？`idelta` 的用途？
> 22. `holt_winters` 的两个因子含义与取值范围？
> 23. 8 个 `xxx_over_time` 函数？为什么 `avg_over_time(rate(...)[1h])` 会 parse error？应该怎么写？

### 第 17 章 Recording Rules（p293）

> [!abstract] 本章主线
> HTTP API 不是访问 PromQL 的唯一方式。**记录规则（recording rules）**让 Prometheus **定期求值 PromQL 表达式并把结果摄入（ingest）**到自身。用途：
> 1. 加速仪表盘；
> 2. 为别处提供聚合结果；
> 3. **组合（compose）区间向量函数**（PromQL 没有子查询，记录规则就是替代方案）。
> 其他监控系统把等价功能叫 **standing queries** 或 **continuous queries**。
> **告警规则（第 18 章）也是记录规则的一种变体。**

#### 17.1 Using Recording Rules（p293）

##### 17.1.1 规则文件的位置与加载（p293）

记录规则放在**独立于 `prometheus.yml` 的文件**里，称为 **rule files**，同样用 YAML 格式。用 `prometheus.yml` 的顶层字段 `rule_files` 指定位置。

**Example 17-1. prometheus.yml scraping two targets and loading a rule file**

```yaml
global:
  scrape_interval: 10s
  evaluation_interval: 10s
rule_files:
 - rules.yml
scrape_configs:
 - job_name: prometheus
   static_configs:
    - targets:
      - localhost:9090
 - job_name: node
   static_configs:
    - targets:
      - localhost:9100
```

与 `file_sd_configs` 的 `files` 字段类似（见第 130 页「File」），`rule_files` 接受**路径列表**，且文件名中**可以使用 glob**。

> [!warning] 与 file_sd 的关键差别
> `rule_files` **不使用 inotify**，也**不会自动感知规则文件的改动**。你必须**重启 Prometheus** 或**重新加载配置**。

重新加载配置的两种方式：

| 方式 | 命令 / 端点 | 前提 |
|---|---|---|
| 发送 `SIGHUP` 信号 | `kill -HUP <pid>`（pid 为 Prometheus 进程 ID） | 无 |
| HTTP POST | `/-/reload` 端点 | **必须**指定 `--web.enable-lifecycle` 标志（出于安全考虑） |

> [!note] 如何发现配置/规则有问题
> - 若 reload 失败，Prometheus 会**记录日志**，并且你会看到 `prometheus_config_last_reload_successful` 指标变为 **0**。
> - 提前检查：`promtool check config` 检查 `prometheus.yml`，**同时会检查它引用的所有规则文件**。可以把它做成 pre-submit 检查或单元测试，在配置文件上线前执行。
> - 只检查单个规则文件的语法：`promtool check rules`。

##### 17.1.2 规则组（p294）

规则文件本身由**零个或多个规则组（groups）**组成。

**Example 17-2. rules.yml with one group containing two rules**

```yaml
groups:
 - name: example
   rules:
    - record: job:process_cpu_seconds:rate5m
      expr: sum without(instance)(rate(process_cpu_seconds_total[5m]))
    - record: job:process_open_fds:max
      expr: max without(instance)(process_open_fds)
```

| 字段 | 说明 |
|---|---|
| `name` | 组名，**在规则文件内必须唯一**，用于 Prometheus UI 和指标 |
| `rules` | 规则列表 |
| `record` | 输出到的**指标名** |
| `expr` | 被求值的 **PromQL 表达式** |
| `evaluation_interval`（可选，组级） | 与 `scrape_interval` 一样，**一个 Prometheus 里应只用一个 interval，以保持理智** |
| `labels`（可选） | 加到输出上的一组标签；**对记录规则几乎从不需要**（脚注：`labels` 在几乎所有**告警规则**里都会用） |

> [!tip] 组内规则的执行顺序（重要）
> 组内的规则**依次求值，第一条规则的输出会在第二条规则运行前被摄入时序数据库**。
> 但**不同组会在不同时刻运行**（就像不同 target 在不同时刻被抓取一样），这是为了**分散 Prometheus 的负载**。

##### 17.1.3 在 UI 上查看规则（p295）

规则加载运行后，可在 **Rules 状态页**查看：`http://localhost:9090/rules`。

> [!info] 建议复习原书图表：第 295 页 - 图 17-1 Rules status page of Prometheus
> **核心结论**：Rules 页面不只列出规则，还会显示**每个组整体上次的求值耗时**以及**每条规则的执行耗时**。你可以用它找出**需要调整或重新考虑的昂贵规则**（作者的示例里规则耗时不到 1 毫秒，远小于求值间隔，无需担心）。

相关指标：

| 指标 | 用途 |
|---|---|
| `prometheus_rule_group_last_duration_seconds` | 每个组上次求值耗时，可用于判断规则开销是否最近发生了变化 |
| （无）单个规则耗时指标 | **没有**——因为那会引起**基数（cardinality）问题** |

> [!note] 没有上传或修改规则的 API
> 与 Prometheus 的配置理念一致：**文件是基础设施**，你可以在其上自行构建这样的系统。

#### 17.2 When to Use Recording Rules（p296）

记录规则**主要用于降低基数（reduce cardinality），从而使查询更高效**。常见于：仪表盘、联邦（federation）、存入长期存储之前。也可用于**组合区间向量函数**，以及偶尔给其他团队提供**指标 API**。

##### 17.2.1 Reducing Cardinality（p296）

若仪表盘里有这样一个表达式：

```promql
sum without(instance)(rate(process_cpu_seconds_total{job="node"}[5m]))
```

target 少时响应很快；**当 target 增长到几百上千时，`query_range` 的响应时间就不那么爽快了**。

与其让 PromQL 为仪表盘上**每张图的整个时间范围**去访问和处理数千条时间序列，不如用规则组**预计算**这个值：

```yaml
groups:
 - name: node
   rules:
    - record: job:process_cpu_seconds:rate5m
      expr: >
        sum without(instance)(
          rate(process_cpu_seconds_total{job="node"}[5m])
        )
```

（脚注：这里的 `>` 是 YAML 中表示多行字符串的方式之一。）

现在渲染仪表盘时**只需要取这一条时间序列**。即使还有插桩标签在，也一样成立——你把需要处理的序列数**按实例数量成倍地降低了**。

> [!note] 本质：**用持续的资源开销，换取查询方低得多的延迟和资源开销**。
> 由于这个权衡，**一般不建议在规则里使用很长的向量区间**——这类查询往往很昂贵，定期运行会造成性能问题。

**三条实践要点**

1. **同一 job 的所有规则应放进同一个组**。这样它们会有**相同的时间戳**，避免你后续对它们做数学运算时出现 artifacts。**一个组内的所有记录规则在同一次执行中有相同的查询求值时间，所有输出样本也都带该时间戳。**
2. **聚合规则的用途不止于加速仪表盘**：
   - **联邦**（第 334 页「Going Global with Federation」）时你**总是应该拉聚合后的指标**，否则就是在拉大片实例级指标；而且从性能角度看，那时**还不如让做联邦的 Prometheus 自己去直接抓这些 target**（脚注：性能上「许多错开的小抓取」优于「把这些抓取的样本合并成一次巨大的抓取」）。
   - **长期保存**同理：做跨越数月数年的容量规划时，**单个实例的细节并不相关**；主要保存聚合指标可以省下大量资源而几乎不损失有用信息。
3. **规则可以复用另一条规则的输出**以提高效率（脚注：Prometheus 2.0 之前这不实用——当时没有规则组的概念，无法保证一条规则只在另一条完成之后才运行）：

```yaml
groups:
 - name: node
   rules:
    - record: job_device:node_disk_read_bytes:rate5m
      expr: >
        sum without(instance)(
          rate(node_disk_read_bytes_total{job="node"}[5m])
        )
    - record: job:node_disk_read_bytes:rate5m
      expr: >
        sum without(device)(
          job_device:node_disk_read_bytes:rate5m{job="node"}
        )
```

> [!warning] 前提
> 为使这正常工作，**同一层次结构中的规则必须按顺序放在同一个规则组内**。
> 另外，**最好在 selector 里显式指定规则适用的 job**，以免不同组互相踩脚。

##### 17.2.2 Composing Range Vector Functions（p298）

如第 274 页「Aggregation Over Time」所述，**不能对产生瞬时向量的函数输出再使用区间向量函数**：

```promql
max_over_time(sum without(instance)(rate(x_total[5m]))[1h])
```
会产生 **parse error**。

> [!note] **PromQL 不支持任何形式的子查询（subquery）**，但可以用记录规则达到同样效果：

```yaml
groups:
 - name: j_job_rules
   rules:
    - record: job:x:rate5m
      expr: >
        sum without(instance)(
          rate(x_total{job="j"}[5m])
        )
    - record: job:x:max_over_time1h_rate5m
      expr: max_over_time(job:x:rate5m{job="j"}[1h])
```

这个方法可用于**任何区间向量函数**，不仅 `_over_time` 系列，也包括 `predict_linear`、`deriv`、`holt_winters`。

> [!warning] 铁律：**Always rate and then sum, never sum and then rate.**
> **不要**把此技巧用于 `rate`、`irate`、`increase`。因为形如 `rate(sum(x_total)[5m])` 的表达式，**每当其组成计数器之一重置或消失时都会产生巨大的尖峰**。

> [!tip] 外层函数不一定也要放进记录规则
> 对上例而言，`max_over_time` 也许**在你需要时才执行**更合理：该例的主要用途是**容量规划**（你要按**峰值**而非平均来规划），而容量规划通常**一个月或一个季度做一次**——那就没必要让它**至少每分钟求值一次**。
> 另外，**跨较长时间范围的函数由于要处理大量数据，也可能变得昂贵**。**对超过一小时的区间、尤其是还涉及很多时间序列时要小心。**

##### 17.2.3 Rules for APIs（p298）

通常你的 Prometheus 只给你和你的团队用。但可能遇到**其他团队想从你的 Prometheus 取指标**的情况：

| 场景 | 是否可接受直接给他们查 |
|---|---|
| 只是信息性用途，或依赖的指标不太可能变化 | **一般没问题**——你弄坏了也不是世界末日 |
| 指标被**你控制之外的自动化系统或流程**使用 | 建议**专门创建指标**作为**公共 API** 供其消费 |

这样，当你需要改动自己 Prometheus 内部的标签或规则时可以放手改，同时**保证其他团队依赖的指标语义不变**。

- 这类指标的命名**通常不遵循常规命名约定**，你一般会把**消费团队的名字**放在指标名或某个标签里。
- **这类规则用途相当罕见**。若另一个团队对你 Prometheus 的使用已经**给你带来不小的维护负担**，你可以请他们**为自己的指标跑自己的 Prometheus**。

##### 17.2.4 How Not to Use Rules（p299）

作者观察到的几个常见**反模式（antipatterns）**：

**反模式 1：把标签值搬进指标名（抵消了标签的好处）**

```yaml
    - record: job_device:node_disk_read_bytes_sda:rate5m
      expr: >
        sum without(instance)(
          rate(node_disk_read_bytes_total{job="node",device="sda"}[5m])
        )
    - record: job_device:node_disk_read_bytes_sdb:rate5m
      expr: >
        sum without(instance)(
          rate(node_disk_read_bytes_total{job="node",device="sdb"}[5m])
        )
```

问题：你需要为**每一个可能的 device 标签值**写一条规则，而且**无法轻易跨这些指标聚合**。这**基本抵消了标签的全部意义**——而标签是 Prometheus 最强大的特性之一。

> [!warning] 规则
> **不要把标签值搬进指标名。** 想按标签值限制返回哪些序列，**请在查询时用 matcher**。同理，**不要把 `job` 标签搬进指标名**。

**反模式 2：把应用暴露的每个指标都预聚合**

虽然聚合确实能降低基数、提升性能，但**做过头适得其反**。在基于指标的监控系统里，**超过 90% 的指标从未被使用过**是很常见的（脚注：作者从多个监控系统都听说过这个数量级的数字）。

- 默认聚合一切 = **浪费资源**，而且随着指标增删还要**不必要的维护**。
- 正确做法：**按需添加聚合**。剩下那 90% 的指标仍然可用于将来调试系统深处某个诡异问题；不聚合它们的**唯一代价只是查询稍慢一点**。

**反模式 3：输出仍带 instance 标签的记录规则**

记录规则的主要目的是**降低基数**，所以输出里**还留着 instance 标签**通常没什么意义——**查询 10 条序列并不比查询 1 条贵多少**。

- 例外：若某个 target 内部有**高基数**指标，带 instance 标签的记录规则**可以**有意义——但此时也该考虑**那些插桩标签是否本身就该因基数原因被移除**。

**反模式 4：为了省资源把 `evaluation_interval` 改成一小时**

对于：

```yaml
    - record: job:x:max_over_time1h_rate5m
      expr: max_over_time(job:x:rate5m{job="j"}[1h])
```

你也许想把它改成一小时求值一次以省资源。**这不是好主意，有三个原因**：

1. 输入指标来自**已经降低过基数**的记录规则，所以在全局来看**省下的资源很可能微不足道**；
2. Prometheus **只保证规则每小时执行一次**，但**不保证在小时内的哪个时刻执行**。你通常想要的是**接近整点**的结果，这**结合 staleness 处理机制是不会work out 的**；
3. **为了你的理智**，一个 Prometheus 内部应**只用一个 interval**。

**反模式 5：用记录规则来修糟糕的指标名和标签**

这个做法会**丢失数据的原始时间戳**，并且让「这个指标从哪来、是什么意思」更难搞清楚。

> [!tip] 正确顺序
> 1. 首先**尝试在源头改进指标**；
> 2. 若因技术或政治原因做不到，再考虑用第 148 页的 **`metric_relabel_configs`** 改进它们——但要权衡「与所有人都期望的命名不一致」带来的坏处。
>
> 不幸的是，总会有一些系统暴露的指标**与 Prometheus 的做法相差太远**，你别无选择，只能尽力修补。

#### 17.3 Naming of Recording Rules（p300）

> [!tip] 为什么要有命名约定
> 用一套好的约定，你不仅能**一眼看出某个记录规则指标名是什么意思**，而且因为**共享词汇表**，也更容易把规则分享给别人。

如第 58 页「What Should I Name My Metrics?」所述：**冒号在指标名中是合法字符，但应避免在插桩（instrumentation）中使用**——原因正是**留给你在记录规则里添加自己的结构**。

**约定：三段式，用冒号分隔**

```
level:metric:operations
```

> [!note] 结果：**一个记录规则指标名里，冒号要么 0 个，要么 2 个。**

例如 `job_device:node_disk_read_bytes:rate5m`，一眼可知：

| 段 | 值 | 含义 |
|---|---|---|
| level | `job_device` | 有 `job` 和 `device` 标签 |
| metric | `node_disk_read_bytes` | 基于该指标（计数器去掉了 `_total` 后缀） |
| operations | `rate5m` | 对它做了 `rate(node_disk_read_bytes_total[5m])` |

##### 17.3.1 level（p301）

**level 用「还存在的标签」表示指标的聚合层级**。它总是包含：

- **插桩标签**（如果还没被聚合掉）；
- **应当存在的 `job` 标签**；
- **任何其他相关的 target 标签**。

哪些 target 标签要包含**取决于上下文**：

- 若你有跨所有 target 的 `env` 标签、**但不影响你的规则**，就没有必要把它塞进指标名；
- 但**如果一个 job 被 `shard` 标签拆分了**，你就可能应该包含它。

##### 17.3.2 metric（p301）

就是**指标（时间序列）名**本身。

- 通常会**去掉计数器的 `_total`** 让名字更简洁，但**除此之外应当是确切的指标名**。
- **保留指标名的好处**：便于在代码库里搜索该指标名；反之，看代码时也能找到该指标是否已被聚合。
- 对于比率（ratio），用 `foo_per_bar`；处理 `_sum` / `_count` 比率时有**特殊规则**（见下）。

##### 17.3.3 operations（p301）

**operations 是施加到该指标上的函数和聚合器列表，最近的排在前面。**

- 若有两次 `sum` 或 `max`，**只需列一次**（sum 的 sum 仍是 sum）。
- 由于 **sum 是默认聚合，一般不必列出**；但如果你没有其他操作可用、或还没施加任何操作，**sum 是个好的默认值**。
- 根据你计划在其他 level 上施加什么操作，**`min` 和 `max` 也可作为基础指标名的合理选择**。
- **除法**用的操作名是 **`ratio`**。

**示例演进**：假设有带 `bar` 插桩标签的 `foo_total` 计数器。

第 1 步，聚合掉 `instance`：

```yaml
- record: job_bar:foo:rate5m
  expr: sum without(instance)(rate(foo_total{job="j"}[5m]))
```

第 2 步，再聚合掉 `bar`：

```yaml
- record: job:foo:rate5m
  expr: sum without(bar)(job_bar:foo:rate5m{job="j"})
```

> [!tip] 命名约定的价值：一眼看出标签处理是否正确
> 输入序列的 level 是 `job_bar`，用 `without` 子句去掉了 `bar`，输出的 level 是 `job`——**从命名上就能确认标签处理符合预期**。在更复杂的规则和层次结构里，这有助于发现错误。

**用命名发现错误**的例子：

```yaml
- record: job:foo_per_bar:ratio_rate5m
  expr: >
    (
        job:foo:rate5m{job="j"}
      /
        job:bar:rate10m{job="j"}
    )
```
看似遵循了比率的命名方案，但**`rate5m` 与 `rate10m` 不匹配**——你应当注意到这一点，并意识到**这个表达式及其产出的记录规则是不合理的**。

正确的比率示例：

```yaml
- record: job_mountpoint:node_filesystem_avail_bytes_per_
              node_filesystem_size_bytes:ratio
  expr: >
    (
        job_mountpoint:node_filesystem_avail_bytes:sum{job="node"}
      /
        job_mountpoint:node_filesystem_size_bytes:sum{job="node"}
    )
```
（脚注：这里其实可以去掉 `_bytes`，因为它会约掉，但那可能让源码里更难找到原始指标。）

分子与分母有**相同的 level 和 operations**，这些被传播到输出指标名。这里 `sum` 被**去掉了**，因为它不提供任何信息——**若输入指标里有 `rate5m` 操作，情况就不同了**。

**平均事件大小的命名**

用前述记法会有点啰嗦，所以**保留指标名，用 `mean5m` 作为输出 operation**（因为它基于 `rate5m`，因此是 5 分钟上的均值）：

```yaml
- record: job_instance:go_gc_duration_seconds:mean5m
  expr: >
    (
        job_instance:go_gc_duration_seconds_sum:rate5m{job="prometheus"}
      /
        job_instance:go_gc_duration_seconds_count:rate5m{job="prometheus"}
    )
```

于是当你看到下面这条规则时，**立刻就能发现它在试图对平均值再求平均，这不合逻辑**：

```yaml
- record: job:go_gc_duration_seconds:mean5m
  expr:
    avg without(instance)(
      job_instance:go_gc_duration_seconds:mean5m{job="prometheus"}
    )
```

**正确的聚合**应该是：

```yaml
- record: job:go_gc_duration_seconds:mean5m
  expr:
    (
        sum without(instance)(
          job_instance:go_gc_duration_seconds_sum:rate5m{job="prometheus"})
        )
      /
        sum without(instance)(
          job_instance:go_gc_duration_seconds_count:rate5m{job="prometheus"})
        )
    )
```

> [!warning] 再次强调（与第 13 章呼应）
> **You should sum to aggregate, and only perform division for averaging at the last step of your calculation.**
> （聚合时用 sum，**只在计算的最后一步**才做除法来求平均。）

> [!note] 命名的艺术性
> 前面这些情况是直白的，但和一般指标命名一样，**一旦偏离常规路径，记录规则命名就更像一门艺术而非科学**。你应努力让你的记录规则名**清楚表达其语义和标签**，同时**容易回溯到产出原始指标的代码**。

> [!warning] 不要用指标名来存储「策略注解」
> 除极少数例外（见第 282 页「Rules for APIs」），**指标名应表明一个指标的「身份」**，让你知道它是什么。**指标名不应用来存放策略性注解。**
> 例如，**不要**给指标名加 `:federate`、`:longterm` 之类来表示「我希望这个指标被传送到另一个系统」——这会**让指标名臃肿**，并且**当你的策略改变时会出问题**。
> 正确做法：**在抽取数据时通过 matcher 定义并实现你的策略**，例如拉取所有匹配 `job:.*` 的指标名，而不是去微观优化究竟取哪些指标。一个指标**经过记录规则之后，通常已经被充分聚合、基数可以忽略**，因此**不值得你花时间担心下游的资源成本**。

> [!question] 第 17 章自测
> 1. 记录规则的三大用途是什么？其他监控系统怎么称呼它？
> 2. `rule_files` 与 `file_sd_configs` 的 `files` 有什么相同点和**关键差别**？
> 3. 重新加载 Prometheus 配置有哪两种方式？`/-/reload` 需要什么前提？怎么判断 reload 失败了？
> 4. `promtool check config` 与 `promtool check rules` 的差别？
> 5. 组内规则的执行顺序与时间戳语义？为什么同一 job 的规则应放在同一组？
> 6. Rules 状态页能看到什么？为什么**没有**单条规则的耗时指标？
> 7. 为什么联邦时应该拉聚合指标？
> 8. 为什么 PromQL 写不出 `max_over_time(sum(...)[1h])`？记录规则怎么解决？
> 9. 铁律「Always rate and then sum, never sum and then rate」的原因是什么？
> 10. 五个记录规则反模式分别是什么？为什么不建议把 `evaluation_interval` 改成一小时（三个理由）？
> 11. 记录规则命名约定 `level:metric:operations` 三段分别是什么？冒号数量为什么是 0 或 2？
> 12. 除法用的 operation 名是什么？平均事件大小用什么？为什么 `avg without(instance)(...:mean5m)` 一眼就能看出是错的？

## Part V Alerting

> [!abstract] Part V 主线（第 18–19 章）
> 原书调侃：如果你想在凌晨 3 点被监控系统叫醒，这几章就是为你准备的。（脚注：但愿那是真的紧急情况。）
> - **第 18 章 Alerting**：在 Prometheus 里定义**告警规则**（alerting rules），它远不止「简单阈值」。
> - **第 19 章 Alertmanager**：告警在 Prometheus 里 firing 之后，由 Alertmanager 转成**通知**，同时对通知做**分组（group）和节流（throttle）**，以提升每条通知的价值。
> 权责划分：**Prometheus 定义「什是/不是告警」的逻辑；Alertmanager 负责发邮件、聊天消息、寻呼（page）。**

### 第 18 章 Alerting（p307）

Prometheus 允许你把条件定义为 **PromQL 表达式**并**持续求值**，**任何产生的时间序列都会变成告警**。

> [!note] 职责边界（重要）
> Prometheus **不负责**发送邮件、聊天消息或寻呼——那是 **Alertmanager** 的角色。
> Prometheus 是**你定义「什么算告警」逻辑的地方**。一旦告警在 Prometheus 中 firing，就被发给 **Alertmanager**（它可以接收来自**多个 Prometheus 服务器**的告警），由它**把告警分组**并发给你**经过节流的通知**。

> [!info] 建议复习原书图表：第 307 页 - 图 18-1 Prometheus and Alertmanager architecture
> **核心结论**：多个 Prometheus → 一个（或一组）Alertmanager → 通知。这个架构既带来灵活性，也让你**能基于来自多个不同 Prometheus 的告警产生单条通知**。
> 原书举例：如果你在向所有数据中心分发 serving 数据时出了问题，可以配置告警分组，让你**只收到一条通知**，而不是每个数据中心各来一条把你刷屏。

#### 18.1 Alerting Rules（p308）

告警规则与第 17 章的记录规则**非常相似**：放在**同样的规则组（rule groups）**里，可以**随意混搭**。通常把某个 job 的所有规则和告警放在一个组里（脚注：若一个组大到无法在一个 interval 内算完，而精简又不可行，你就得把它拆开）：

```yaml
groups:
 - name: node_rules
   rules:
    - record: job:up:avg
      expr: avg without(instance)(up{job="node"})
    - alert: ManyInstancesDown
      expr: job:up:avg{job="node"} < 0.5
```

- 这定义了一个名为 `ManyInstancesDown` 的告警：若**超过一半的 Node exporter 挂了**就会 firing。
- 判断它是告警规则的依据：它用的是 **`alert` 字段**而不是 `record` 字段。

> [!tip] 这里为什么用 `without` 而不是 `by`
> 作者特意用 `without`，以便**时间序列上的其他任何标签都被保留并传给 Alertmanager**。当你最终收到通知时，知道告警的 **job、environment、cluster** 等细节是相当有用的。

> [!note] 记录规则 vs 告警规则：对「过滤」的态度相反
> - **记录规则**：应**避免**在表达式里过滤，因为时间序列的**出现和消失**很难处理。
> - **告警规则**：过滤是**必不可少**的。若求值结果是**空瞬时向量**，则**不会有告警 firing**；但**只要返回了任何样本，每个样本都会变成一条告警**。

因此，一条简单的告警规则：

```yaml
- alert: InstanceDown
  expr: up{job="node"} == 0
```
会自动适用于服务发现返回的 **node job 中的每一个实例**——如果你有一百个实例挂了，你就会得到**一百条 firing 告警**。若在下一个求值周期其中一些实例恢复了，那些告警就被视为 **resolved**。

> [!note] 告警的身份（identity）如何确定
> 告警**跨求值周期由它的标签标识**——**不包括 `__name__` 标签**，但**包括一个 `alertname` 标签**（值为告警名）。

**ALERTS 指标**

除了把告警发给 Alertmanager，告警规则还会填充一个名为 **`ALERTS`** 的指标：

- 除告警的所有标签外，还会加一个 **`alertstate`** 标签；
- `alertstate` 取值：`firing`（见第 294 页「for」讨论的 pending/firing）；

| alertstate | 含义 |
|---|---|
| `firing` | 已触发 |
| `pending` | 待触发（尚未满足 `for`） |

- **已 resolved 的告警不会向 `ALERTS` 添加样本。**

> [!warning] 两个注意事项
> 1. 虽然你可以像用其他指标一样在告警规则里使用 `ALERTS`，但作者**建议谨慎**——这可能说明你把设置搞得过于复杂了。
> 2. `ALERTS` 中对已 resolved 告警的**正确 staleness 处理**，依赖于「告警**始终**来自同一个告警规则」这一前提。若一个规则组里有**多个同名告警**，且某条告警可能来自其中**多于一个**告警规则，你可能就会看到 `ALERTS` 的**怪异行为**（脚注：这也适用于记录规则，但同组内出现多个同指标名的记录规则相当罕见）。

**只想在一天中的特定时段收到通知？**

Alertmanager **不支持基于时间路由**。但你可以用第 263 页的时间函数：

```yaml
- alert: ManyInstancesDown
  expr: >
    (
        avg without(instance)(up{job="node"}) < 0.5
      and on()
        hour() > 9 < 17
    )
```
这条告警**只在 UTC 9:00–17:00 之间 firing**。

- 用第 254 页的 **`and` 运算符**把多个告警条件组合在一起是很常见的做法。
- 这里用了 **`on()`**，因为 `and` 两侧**没有共享标签**（这种情况并不常见）。

**批处理作业的告警**：对「作业最近没有成功」告警：

```yaml
- alert: BatchJobNoRecentSuccess
  expr: >
    time() - my_batch_job_last_success_time_seconds{job="batch"} > 86400*2
```

（如第 56 页「Idempotency for Batch Jobs」所述，若批处理作业是**幂等**的，你就不必关心、也不必被告知单次失败。）

#### 18.2 for（p310）

> [!abstract] 为什么需要 `for`
> 基于指标的监控充满**竞态条件**：一次抓取可能因丢包超时；一次规则求值可能因进程调度稍有延迟；被监控的系统可能有**短暂抖动（brief blip）**。
> 你**不想**因为系统里每一个 artifact 或异常就在半夜被叫醒——你想把精力留给**真正影响用户的问题**。因此，**基于单次规则求值的结果来 firing 告警几乎从来不是好主意。**

```yaml
groups:
- name: node_rules
  rules:
  - record: job:up:avg
    expr: avg without(instance)(up{job="node"})
  - alert: ManyInstancesDown
    expr: avg without(instance)(up{job="node"}) < 0.5
    for: 5m
```

- `for` 表示：一条告警**必须至少持续返回这么久**才会开始 **firing**。
- 在满足 `for` 条件之前，告警处于 **pending** 状态。
- **处于 pending 但尚未 firing 的告警不会被发给 Alertmanager。**
- 可以在 `http://localhost:9090/alerts` 查看当前的 pending 与 firing 告警。

> [!info] 建议复习原书图表：第 310 页 - 图 18-2 The Alert status page displays firing and pending alerts
> **核心结论**：Alerts 状态页（点击某条告警名后）会展示 **firing 与 pending 两类告警**，并带有 `alertstate` 标签。这是排查「告警为什么还没发出来」的第一站。

> [!note] Prometheus **没有** hysteresis（迟滞）或 flapping 检测的概念。
> 你应当这样选择阈值：**问题要足够糟糕，才值得叫来一个人**，哪怕问题随后自行缓解。

> [!tip] 作者的 `for` 建议（重要）
> **一般建议所有告警的 `for` 至少 5 分钟**，这能消除绝大多数 artifact 造成的误报，包括短暂的 flap。
> 你可能担心这会让你无法立刻响应问题，但请记住：**光是醒过来、开笔记本、登录、连公司网络、开始调试，大概就要 5 分钟**。即使你正坐在电脑前一切就绪，作者的的经验是：一旦你的系统发展成熟，**你要处理的告警都不会是 trivial 的，光是搞清楚发生了什么就至少要 20–30 分钟**。
> **如果某条告警要求人在 5 分钟内采取行动，那你应该努力把该动作自动化**——因为「能在 5 分钟内可靠响应」本身就要付出很高的人力代价。而**高告警率会耗尽你和团队的精力，大幅降低效率**。

- 对于**不那么关键、或稍微更吵**的告警，可以用**更长**的 `for`。
- 与其他 duration / interval 一样，**尽量保持简单**：全公司告警用 `5m`、`10m`、`30m`、`1h` 四档大概就足够了，再叠加 `12m`、`20m` 之类的微观优化没什么意义。

> [!warning] `for` 的状态不会跨重启持久化
> `for` 的状态目前**不会在 Prometheus 重启后保留**，所以作者建议**避免使用超过一小时的 `for`**。若你需要更长的时间窗，**必须通过表达式本身来实现**。

> [!warning] `for` 状态会被「一次缺失的求值」重置（重要陷阱）
> 因为 `for` 要求告警规则**在一段时间内持续返回同一条时间序列**，所以**只要某次规则求值不包含该序列，`for` 状态就会被重置**。
> 例如，用一个**直接来自 target 的 gauge**，若某次抓取失败，下面这条告警规则的 `for` 状态就会被重置：
> ```yaml
> - alert: FDsNearLimit
>   expr: >
>     process_open_fds > process_max_fds * .8
>   for: 5m
> ```
> **防护办法**：使用第 274 页讨论的 `_over_time` 函数，通常用 `avg_over_time` 或 `max_over_time`：
> ```yaml
> - alert: FDsNearLimit
>   expr:
>     (
>         max_over_time(process_open_fds[5m])
>       >
>         max_over_time(process_max_fds[5m]) * 0.9
>     )
>   for: 5m
> ```
> **`up` 指标是特殊的**——**即使抓取失败它也始终存在**，所以不需要用 `_over_time` 函数。例如运行 Blackbox exporter（见第 177 页）时，想同时捕获**抓取失败**或**探测失败**（脚注：Blackbox exporter 本应在超时前返回响应，但网络慢或 exporter 挂了等情况总会发生）：
> ```yaml
> - alert: ProbeFailing
>   expr: up{job="blackbox"} == 0 or probe_success{job="blackbox"} == 0
>   for: 5m
> ```

#### 18.3 Alert Labels（p312）

告警规则也可以像记录规则一样指定 `labels`。**记录规则用 `labels` 相当罕见，但告警规则用 `labels` 是标准实践。**

> [!tip] 为什么必须用标签
> 在第 307 页「Routing Tree」的 Alertmanager 路由告警时，你**不会想**在 Alertmanager 配置文件里**逐个列出每一条告警的名字**。相反，应**利用标签来表达「意图」**。

通常有一个 **`severity` 标签**，表示这条告警是要**寻呼某人（甚至把他叫醒）**，还是**可以不太紧急地处理的工单**。

```yaml
- alert: InstanceDown
  expr: up{job="node"} == 0
  for: 1h
  labels:
    severity: ticket
- alert: ManyInstancesDown
  expr: job:up:avg{job="node"} < 0.5
  for: 5m
  labels:
    severity: page
```

- 单台机器挂掉**不该**是紧急事件，但**一半机器挂掉**就需要紧急排查。
- **`severity` 标签没有任何特殊语义**——它只是加到告警上的一个标签，供你配置 Alertmanager 时使用。
- 目标应当是：随着你在 Prometheus 里**新增告警**，你**只需加上 `severity` 标签**就能让它被正确路由，**很少需要改 Alertmanager 配置**。

**其他常见标签**

| 标签 | 何时使用 |
|---|---|
| `team` / `service` | 一个 Prometheus 需要向**不同团队**发告警时 |
| `env` / `region` | **不需要**在告警规则里写——它们要么作为 target 标签**已经出现在告警表达式的输出里**，要么会由 **`external_labels`** 后续添加 |

> [!warning] 告警标签绝不能逐周期变化
> 因为**告警的所有标签**（来自表达式的和来自 `labels` 的）**共同定义了告警的身份**，所以它们**绝对不能在不同求值周期之间变化**。
> 除了这类告警**永远无法满足 `for` 字段**之外，它们还会**刷屏** Prometheus 的时序数据库、Alertmanager，以及**你自己**。

**多阈值怎么做？**

Prometheus **不允许一条告警有多个阈值**，但你可以**定义多条使用不同阈值和标签的告警**：

```yaml
- alert: FDsNearLimit
  expr: >
    process_open_fds > process_max_fds * .95
  for: 5m
  labels:
    severity: page
- alert: FDsNearLimit
  expr: >
    process_open_fds > process_max_fds * .8
  for: 5m
  labels:
    severity: ticket
```

> [!note] 若你超过了 fd 上限的 95%，**两条告警都会 firing**。
> 试图让**只有一条** firing 是**危险的**——因为如果数值在 95% 附近振荡，**两条都不会** firing。
> 此外，**一条告警 firing 应当意味着「你已经决定这件事值得要求一个人来看一眼」**。如果你觉得这样太吵，你应该去**调整告警本身**、并考虑这些告警是否值得存在，而不是在告警已经 firing 之后试图「把精灵塞回瓶子里」。

#### 18.4 Alerts Need Owners（p314）

> [!abstract] 为什么作者的示例里没有 `severity: email` 或 `severity: chat`
> 作者讲了一个故事：
> 他曾在一个团队，每隔几个月就得新建一个团队邮件列表。先是有一个专门收告警邮件的列表，但那里的告警**并不总能得到期望的关注**——因为**太多了，而且责任分散**（说白了**没有人的职责是处理它们**）。有些告警被认为是重要的，但又没重要到要寻呼 oncall，于是被发到**主团队邮件列表**，指望有人会看一眼。快进一下，**主团队邮件列表也发生了完全相同的事情**。最后糟糕到又建了一个新列表，故事重复上演——**这个团队最终有三个告警邮件列表**。

基于此以及他人的经验，作者**强烈反对**：

1. **邮件告警**；
2. **发给「团队」的告警**（脚注：作者也强烈反对任何非人手写的自动邮件发到团队邮件列表，包括来自告警、PR、bug 跟踪器的）。

作者主张：

| 主张 | 说明 |
|---|---|
| **通知进工单系统** | 告警通知应进入某种**工单系统**，在那里被**指派给一个具体的人**，**处理它是这个人的职责** |
| 或**每日邮件**给 oncall，列出当前所有 firing 告警 | 作者见过这种работает 得不错 |

> [!warning] 核心观点：**必须有 ownership，而不能把邮件当日志用。**
> 事故之后「大家都没看邮件告警」是**每个人的错**，但**仍然不是任何人的责任**。（脚注：在成千上万条所有人都忽略的垃圾告警里，** invariably 有那么一条预示了这次故障**。事后诸葛亮是 20/20，但要发现那封邮件，你得同时排查掉成千上万条不相关的通知。）

**聊天消息同理**（IRC、Slack、Hipchat 等）：

- 把 **page 复制一份到聊天系统是方便的**，而且 page 很稀少；
- 把**非 page 的告警也复制过去**，就有与邮件告警**相同的问题，而且更糟**——因为它**更分散注意力**，而且**你没法像邮件那样把聊天消息过滤到「你忽略的文件夹」里**。

#### 18.5 Annotations and Templates（p314）

> [!note] 为什么需要 annotations
> **告警标签定义了告警的身份**，所以你不能用标签提供「关于告警的附加信息」（例如它的当前值）——因为那会**逐求值周期变化**。
> 于是有了 **alert annotations**：与标签类似、可用于通知，**但不属于告警身份的一部分**，因此**不能用于 Alertmanager 里的分组和路由**。

- `annotations` 字段让你提供**关于告警的附加信息**，例如「出了什么问题」的简短描述。
- **`annotations` 的值会用 Go 的模板系统（templating）进行渲染**。这让你可以**把查询值格式化得更好读**，甚至**执行额外的 PromQL 查询**来给告警补充上下文。

> [!note] 关键事实：**Prometheus 不会把告警的值发给 Alertmanager。**
> 因为 Prometheus 允许你在告警规则中使用 **PromQL 的全部威力**，所以**无法保证告警的值有任何用处、甚至有任何意义**。**标签定义一条告警，而不是一个值**；告警可以远不止「对单个时间序列做个简单阈值」。

**示例 1：把实例在线比例做成百分比展示**

```yaml
groups:
 - name: node_rules
   rules:
    - alert: ManyInstancesDown
      for: 5m
      expr: avg without(instance)(up{job="node"}) * 100 < 50
      labels:
        severity: page
      annotations:
        summary: 'Only {{printf "%.2f" $value}}% of instances are up.'
```

- 在 Go 模板系统里做数学运算不容易，所以**在告警表达式里先把值准备好**（脚注：更高级的情况可以用 `and` 运算符，左侧放供模板使用的值，右侧放告警表达式）。
- `$value` 是**告警的值**，被传给 `printf` 函数以格式化得好看（脚注：尽管名字叫 printf，它实际上是 **sprintf**——它**返回**输出而不是写出，这让你可以把结果拼进 `query` 函数的参数里）。
- 花括号表示模板表达式。
- 除 `$value` 外还有 **`$labels`**（告警的标签），例如 `$labels.job` 返回 job 标签的值。

**示例 2：在注解模板里执行查询**

```yaml
- alert: ManyInstancesDown
  for: 5m
  expr: avg without(instance)(up{job="node"}) < 0.5
  labels:
    severity: page
  annotations:
    summary: 'More than half of instances are down.'
    description: >
      Down instances: {{ range query "up{job=\"node\"} == 0" }}
        {{ .Labels.instance }}
      {{ end }}
```

- 用 **`query` 函数**在注解模板里求值查询，通常还要 **`range`** 遍历结果（即一个 for 循环）。
- 元素的值在 **`.`**（一个句点）里：

| 模板变量 | 含义 |
|---|---|
| `.` | 当前元素（来自瞬时向量的一个样本） |
| `.Labels` | 该样本的标签 |
| `.Labels.instance` | 该样本的 instance 标签 |
| `.Value` | range 循环内该样本的值 |

> [!warning] 性能
> **一条告警规则产生的每条告警，其模板在每个求值周期都会被独立求值。** 若某条规则会产生几百条告警、而模板又很昂贵，可能造成**性能问题**。

**示例 3：静态注解（链接到仪表盘/文档）**

```yaml
- alert: InstanceDown
  for: 5m
  expr: up{job="prometheus"} == 0
  labels:
    severity: page
  annotations:
    summary: 'Instance {{$labels.instance}} of {{$labels.job}} is down.'
    dashboard: http://some.grafana:3000/dashboard/db/prometheus
```

> [!tip] 成熟系统中的定位
> 在成熟系统里，试图在一条告警中提供**所有**可能的调试信息，不仅**慢**、会让 oncall **困惑**，而且除了最简单的问题之外**用处极小**。
> 应当把告警注解和通知**主要看作「路标」**——为你指出初始排查的正确方向。**在仪表盘里你能获得远比通知那几行更详细、更实时的信息。**

**Alertmanager 的通知模板 vs Prometheus 的告警模板**

第 317 页「Notification templates」会讲 Alertmanager 里的**另一层模板**。怎么分配？

> [!tip] 类比
> 把**通知模板**想象成**一封有几个空要填的邮件**；**Prometheus 的告警模板**就是**为这些空提供值**。
>
> 例如你可能希望每条告警的通知里链到对应的 playbook（处置手册），并且 wiki 页面按告警名命名。你可以给每条告警加一个 `wiki` 注解——但**任何时候你发现自己在给每条告警规则加同一个注解，你就该改用 Alertmanager 的通知模板**：Alertmanager **已经知道告警名**，因此可以默认指向 `wiki.mycompany/Alertname`，省得你在告警规则里重复自己。
> 与配置管理和监控中的许多事情一样，**团队和公司范围内保持一致的约定会让生活更轻松**。

> [!note] 告警规则的 `labels` **也可以**像 annotations 一样被模板化，但这**只在高级用例中有用**——你几乎总是应该给 labels 用简单的静态值。
> **如果你确实对 labels 用了模板，务必确保标签值不会逐求值周期变化。**

#### 18.6 What Are Good Alerts?（p317）

> [!abstract] 从 Nagios 式监控转向**症状告警**
> 在 **Nagios 式**监控里，典型做法是对**潜在问题**告警：高 load average、高 CPU 使用率、进程没在跑。这些都是**问题的潜在原因**，但**未必**意味着出现了「需要寻呼 oncall 那种紧急人工干预」的问题。
> 随着系统越来越复杂和动态，**对每一件可能出错的事情都告警是不可行的**。就算你做得到，**误报量会高到你和团队被耗竭**，最终**在噪声中漏掉真正的问题**。

**更好的做法是：对症状（symptoms）告警。**

> [!quote] 你的用户不关心你的 load average 高不高；他们关心他们的猫视频加载得够不够快。

通过对**用户实际体验到的延迟和失败**这类指标告警，你会发现**真正重要的问题**，而不是那些「也许可能大概」暗示有问题的东西。

| 例子 | 说明 |
|---|---|
| 夜间 cron 任务导致 CPU 飙升 | 那个时段用户很少，你大概不会有服务问题 → **不该告警** |
| 间歇性丢包 | 直接告警很棘手，但会被**延迟指标**相当清晰地暴露出来 |

- 如果你与用户有 **SLA**，那么它们**既是好的告警指标，也是阈值的良好起点**。
- 你还应该有：
  - **资源使用类告警**（配额、磁盘空间即将耗尽）；
  - **确保监控本身在正常工作的告警**。

**理想目标**

> [!tip] **每一次对 oncall 的寻呼、每一张告警工单，都应当需要「智能的人类行动」。**
> - 如果一条告警**不需要智能**就能解决，它就是**自动化的首选候选**。
> - 由于一次非 trivial 的 oncall 事故可能要几小时才能解决，你应当以 **每天少于两次事故**为目标。
> - 对于进入工单系统的非紧急告警不必如此严格，但也不该比 page 多太多。

> [!warning] 「它自己就好了」是危险信号
> 如果你发现自己回复 page 时说的是 **"it went away"**，这说明**这条告警本来就不该 firing**。你应该考虑**调高阈值**让它不那么敏感，或者**干脆删掉这条告警**。

> [!note] 延伸阅读（原书推荐）
> Rob Ewaschuk 的 **"My Philosophy on Alerting"**；以及他撰写的《Site Reliability Engineering》（O'Reilly）**第 6 章**，其中有更通用的系统管理建议。

#### 18.7 Configuring Alertmanagers（p318）

用与第 8 章**相同的服务发现配置**，告诉 Prometheus 要跟哪些 Alertmanager 通信。例如配置一个本地 Alertmanager：

```yaml
global:
  scrape_interval: 10s
  evaluation_interval: 10s
alerting:
  alertmanagers:
   - static_configs:
      - targets: ['localhost:9093']
rule_files:
 - rules.yml
scrape_configs:
 - job_name: node
   static_configs:
    - targets:
      - localhost:9100
 - job_name: prometheus
   static_configs:
    - targets:
      - localhost:9090
```

- `alertmanagers` 字段的工作方式**类似 scrape config**，但**没有 `job_name`**；而且**relabelling 输出的标签没有影响**——因为在发现「要把告警发给哪些 Alertmanager」时**没有 target 标签的概念**。因此，**任何 relabelling 通常只会涉及 `drop` 和 `keep` 动作**。
- 你可以配置**多个** Alertmanager（详见第 346 页「Alertmanager Clustering」）。**Prometheus 会把所有告警发给所有已配置的 alertmanagers。**

**`alert_relabel_configs`**

`alerting` 字段还有 **`alert_relabel_configs`**——就是第 135 页「Relabelling」讲的 relabelling，但**作用在告警标签上**。你可以**调整告警标签，甚至丢弃告警**。例如，希望有些「信息性」告警**永不离开你的 Prometheus**：

```yaml
alerting:
  alertmanagers:
   - static_configs:
      - targets: ['localhost:9093']
  alert_relabel_configs:
   - source_labels: [severity]
     regex: info
     action: drop
```

> [!note] 你也可以用它给所有告警加 `env`、`region` 标签以省去别处的麻烦，但**用 `external_labels` 是更好的方式**（见下）。

#### 18.8 External Labels（p319）

**External labels（外部标签）**是当你的 Prometheus 与**其他系统**通信时作为**默认值**应用的标签，适用于：

- **Alertmanager**
- **联邦（federation）**
- **remote read**
- **remote write**

（脚注：分别见第 334 页「Going Global with Federation」和第 337 页「Long-Term Storage」。）
**但不包括 HTTP query APIs。**

> [!warning] 铁律
> **External labels 就是 Prometheus 的身份。** 你组织里的**每一个 Prometheus 都应该有唯一的 external labels。**

`external_labels` 属于 `prometheus.yml` 的 **`global`** 段：

```yaml
global:
  scrape_interval: 10s
  evaluation_interval: 10s
  external_labels:
    region: eu-west-1
    env: prod
    team: frontend
alerting:
  alertmanagers:
   - static_configs:
      - targets: ['localhost:9093']
```

> [!tip] 为什么把 `region` 这类标签放进 external_labels 最省事
> 你不必：把它应用到**每一个被抓取的 target**、写 PromQL 时**时刻记着它**、或在 Prometheus 里的**每一条告警规则**上都加它。
> 这节省时间精力，也让**记录规则和告警规则更容易在不同 Prometheus 之间共享**——因为它们**不与某个环境、甚至某个组织绑定**。
> **若某个潜在的 external label 在一个 Prometheus 内部会变化，那它大概应该是一个 target label。**

> [!note] 两个时序细节
> 1. 由于 external labels **在告警规则求值之后才被应用**（脚注：`alert_relabel_configs` 发生在 `external_labels` 之后），所以它们**在告警模板中不可用**。这没问题——**告警不该关心自己在哪个 Prometheus 里被求值**。Alertmanager 在其通知模板里**可以像访问其他标签一样访问 external labels**，那才是处理它们的合适位置。
> 2. **External labels 只是默认值**：如果你的某个时间序列**已经有同名标签**，那么该 external label **不会生效**。因此作者建议**不要让 target 的标签名与你的 external labels 重叠**。

> [!question] 第 18 章自测
> 1. Prometheus 与 Alertmanager 的职责如何划分？告警规则用哪个字段标识（与记录规则的区别）？
> 2. 为什么告警规则的表达式**必须**用过滤，而记录规则**不应**用过滤？
> 3. 告警的身份由什么决定？`ALERTS` 指标的 `alertstate` 有哪两种取值？已 resolved 的告警会出现在 `ALERTS` 里吗？
> 4. 想让告警只在 9:00–17:00（UTC）生效，怎么写？为什么用 `on()`？
> 5. `for` 的作用？pending 与 firing 的区别？pending 的告警会发给 Alertmanager 吗？
> 6. 为什么作者建议 `for` 至少 5 分钟？为什么不建议超过一小时？
> 7. 什么情况下 `for` 状态会被重置？怎么防护？为什么 `up` 不需要防护？
> 8. `severity: page` / `severity: ticket` 是 Prometheus 的内置语义吗？告警标签为什么不能逐周期变化？
> 9. 一条告警能有多个阈值吗？正确做法是什么？为什么不能只让其中一条 firing？
> 10. 为什么作者强烈反对邮件告警和「发给团队」的告警？他主张什么？
> 11. annotations 与 labels 的根本区别是什么？为什么 annotations 不能用于分组路由？
> 12. 模板里 `$value`、`$labels`、`query`、`range`、`.`、`.Labels`、`.Value` 分别是什么？
> 13. Prometheus 告警模板与 Alertmanager 通知模板如何分工？用「填空的邮件」怎么类比？
> 14. 什么是「对症状告警」？Nagios 式告警的问题是什么？理想的一次 page 应该满足什么条件？
> 15. `alertmanagers` 配置与 scrape config 的差别？`alert_relabel_configs` 能做什么？
> 16. external_labels 适用于哪些通信场景、不适用于哪些？为什么说它是「Prometheus 的身份」？它与已有同名标签冲突时谁生效？

### 第 19 章 Alertmanager（p321）

Alertmanager 的职责：**接收来自你所有 Prometheus 服务器的全部告警，并把它们转换成通知**（邮件、聊天消息、寻呼）。第 2 章做过简短介绍，本章讲如何配置并使用它的全部能力。

#### 19.1 Notification Pipeline（p321）

> [!abstract] 核心理念
> Alertmanager **不只是**把告警一对一地盲目转成通知。理想世界里，**每个生产事件你只收到一条通知**。虽然这有点奢望，但 Alertmanager 通过提供一个**可控的处理流水线**来尽力接近这个目标。
> 正如标签是 Prometheus 的核心，**标签同样是 Alertmanager 的关键**。

流水线的五个阶段：

| 阶段 | 作用 |
|---|---|
| **Inhibition（抑制）** | 当另一条**更严重**的告警正在 firing 时，**阻止**某些告警的通知。例如某服务所在的数据中心故障但已不再接收流量，就没必要为该服务的告警发通知 |
| **Silencing（静默）** | 你已经知道某个问题、或正在停机维护时，没必要再为它寻呼 oncall。静默让你**在一段时间内忽略某些告警**，通过 **Alertmanager 的 Web 界面**添加 |
| **Routing（路由）** | 虽然建议**每个组织只跑一个 Alertmanager**，但通知显然不该全发到一处：不同团队要发到不同地方；同一团队内，生产与开发环境的告警也想区别处理。用**路由树（routing tree）**配置 |
| **Grouping（分组）** | 一个机柜¹的机器都挂了，逐台发通知太吵。可以按**机柜**、按**数据中心**、甚至**全局**只发一条「机器不可达」的通知 |
| **Throttling and repetition（节流与重复）** | 组内已有告警并已发过通知后，同组又来一条新告警——若每次都发新通知就**违背了分组的意义**，所以要**节流**。另一方面，oncall 或其他系统可能漏掉问题，所以 Alertmanager **会重复通知**，以免问题丢失太久 |
| **Notification（通知）** | 经过抑制、静默、路由、分组、节流之后，最终通过 **receiver** 发出通知。通知是**可模板化**的，可定制内容、突出你关心的细节 |

> [!note] 脚注 1：在数据中心里，机器通常组织在**垂直机柜（rack）**中，每个机柜通常有自己的供电和网络交换机。因此**整个机柜因供电或交换机问题一起消失**并不罕见——这正是需要分组的原因。

#### 19.2 Configuration File（p322）

与其他配置一样，Alertmanager 通过 YAML 文件（通常叫 `alertmanager.yml`）配置。

- 与 Prometheus 一样，可以通过**发送 `SIGHUP`** 或 **HTTP POST 到 `/-/reload` 端点**在运行时重载配置。
- 提前发现坏配置：**`amtool check-config`** 命令（脚注：`amtool` 也可用于查询告警、管理 silences）。

最小配置示例（用本地 SMTP 服务器把所有告警发到一个邮箱）：

```yaml
global:
  smtp_smarthost: 'localhost:25'
  smtp_from: 'youraddress@example.org'
route:
  receiver: example-email
receivers:
 - name: example-email
   email_configs:
    - to: 'youraddress@example.org'
```

> [!note] **必须至少有一个 route 和一个 receiver。** 还有各种 global 设置，它们几乎都是各类 receiver 的默认值。（本章示例的完整 `alertmanager.yml` 可在 GitHub 上找到。）

#### 19.3 Routing Tree（p323）

`route` 字段指定**顶层 / fallback / 默认路由**。路由**构成一棵树**，所以通常其下会有多个子路由：

```yaml
route:
  receiver: fallback-pager
  routes:
   - match:
       severity: page
     receiver: team-pager
   - match:
       severity: ticket
     receiver: team-ticket
```

**匹配算法（重点）**：

1. 告警到达时从**默认路由**开始，尝试匹配它的**第一个子路由**（定义在可能为空的 `routes` 字段中）；
2. 若告警有**恰好** `severity="page"` 的标签，就匹配该路由，且**匹配停止**（因为该路由没有子路由要考虑）；
3. 若不匹配，则检查默认路由的**下一个**子路由（这里是 `severity="ticket"`）；若匹配，同样停止；
4. 否则，由于**所有子路由都匹配失败**，匹配**回到树上，匹配默认路由**。

> [!note] 这叫 **后序遍历（post-order tree traversal）**：**子路由先于父路由被检查，且第一个匹配者胜出。**

**`match_re` 字段**：要求给定标签匹配给定正则。与其他几乎所有地方一样，**正则是完全锚定的**（脚注：告警与通知模板里的 `reReplaceAll` 函数**不**锚定，否则就失去意义了）。正则复习见第 138 页。

适用于标签值存在变体的情况——例如有些团队用 `ticket`，有些用 `issue`，还有些尚未被说服「邮件也许不是发通知的最佳去处」：

```yaml
route:
  receiver: fallback-pager
  routes:
   - match:
       severity: page
     receiver: team-pager
   - match_re:
       severity: (ticket|issue|email)
     receiver: team-ticket
```

- **`match` 和 `match_re` 可以用在同一个路由里**，此时告警**必须满足全部**匹配条件。

> [!warning] 顶层路由的特殊性
> **所有告警都必须匹配某个路由**，而**顶层路由是最后被检查的**，因此它充当**所有告警都必须匹配的 fallback**。
> 因此，**在默认路由上使用 `match` 或 `match_re` 是一个错误。**

**多团队场景**

很少会只有一个团队用 Alertmanager，而不同团队希望告警路由方式不同。你应当有一个**组织范围内统一的标准标签**，如 `team` 或 `service`，用于区分「谁拥有哪些告警」。这个标签**通常（但不总是）**来自 `external_labels`（见第 303 页）。

```yaml
route:
  receiver: fallback-pager
  routes:
   # Frontend team.
   - match:
       team: frontend
     receiver: frontend-pager
     routes:
      - match:
          severity: page
        receiver: frontend-pager
      - match:
          severity: ticket
        receiver: frontend-ticket
   # Backend team.
   - match:
       team: backend
     receiver: backend-pager
     routes:
      - match:
          severity: page
          env: dev
        receiver: backend-ticket
      - match:
          severity: page
        receiver: backend-pager
      - match:
          severity: ticket
        receiver: backend-ticket
```

- **Frontend 团队**：简单配置——page 去寻呼，ticket 去工单系统；**任何带意外 severity 标签的 page 也去寻呼**。
- **Backend 团队**：稍作定制——**来自 dev 环境的任何 page 会被发到 `backend-ticket`**，也就是**降级为 ticket 而非 page**（脚注：receiver 命名只是约定，但若你的配置并没有让 `backend-ticket` 这个 receiver 真的创建工单，那这个名字就相当误导了）。
  这样你可以在 Alertmanager 里**对不同环境的告警做不同路由**，而不必为每个环境定制告警规则——**大多数情况下你只需要改 `external_labels`**。

> [!tip] 可视化工具
> 理解一个既有的路由树可能有点挑战，尤其是它不遵循标准结构时。**Prometheus 网站上有一个可视化的路由树编辑器**，可以展示树结构以及告警会走哪条路径。
>
> 另外，随着团队增多配置会变长，你可能想写个工具把**较小的文件里的路由树片段合并起来**。YAML 是标准格式，有现成的 unmarshaller / marshaller，这并不难。

**`continue` 设置**

通常**第一个匹配的路由胜出**；但如果指定了 **`continue: true`**，匹配就**不会停止**寻找匹配路由的过程——匹配的 continue 路由会被匹配上，然后**继续**寻找其他匹配路由。这样**一条告警可以属于多个路由**。

`continue` 主要用于**把所有告警记录到另一个系统**：

```yaml
route:
  receiver: fallback-pager
  routes:
   # Log all alerts.
   - receiver: log-alerts
     continue: true
   # Frontend team.
   - match:
       team: frontend
     receiver: frontend-pager
```

> [!note] 继承规则
> 一旦告警有了路由，该路由的**分组、节流、重复和 receiver** 就会应用于该告警以及**匹配该路由的所有其他告警**。**子路由的所有设置都从父路由继承作为默认值，`continue` 除外。**

#### 19.4 Grouping（p326）

告警到达路由后，**默认情况下 Alertmanager 会把该路由的所有告警放进一个组**，也就是你会收到**一条巨大的通知**。某些场合可以接受，但通常你希望通知**更「一口能吃下」**一些。

**`group_by`** 允许你指定**用于分组的标签列表**，工作方式与聚合操作符的 `by` 子句相同（见第 231 页）。通常你会按 `alertname`、`environment`、`location` 中的一个或多个来拆分。

> [!note] 为什么要分组
> 生产环境的问题**不太可能**与开发环境的问题相关；不同数据中心的问题也类似（取决于具体告警）。
> 当按第 301 页「What Are Good Alerts?」所鼓励的那样**对症状而非原因告警**时，**不同告警很可能指示不同的事件**（脚注：另一方面，如果你遵循 RED 方法，高失败率和高延迟可能同时发生。实践中通常一个比另一个早发生不少，留给你充足时间去缓解问题或加一条 silence）。

```yaml
route:
  receiver: fallback-pager
  group_by: [team]
  routes:
   # Frontend team.
   - match:
       team: frontend
     group_by: [region, env]
     receiver: frontend-pager
     routes:
      - match:
          severity: page
        receiver: frontend-pager
      - match:
          severity: ticket
        group_by: [region, env, alertname]
        receiver: frontend-ticket
```

- 默认路由按 `team` 标签分组，这样**任何缺少路由的团队都能被单独处理**。
- Frontend 团队选择按 `region` 和 `env` 分组。这个 `group_by` **会被其子路由继承**，因此他们所有的 ticket 和 page 也都按 region 和 env 分组。

> [!warning] 一般不要按 `instance` 分组
> 因为当某个问题影响整个应用时，那会**非常吵**。
> 不过，如果你告警「机器宕机」是为了**创建工单让人去物理检查**，那么**按实例分组**可能是合理的，取决于检查工作流。

> [!warning] 无法禁用分组
> 除了把**所有可能的标签**都列进 `group_by`，**没有办法在 Alertmanager 里禁用分组**。
> **分组是好事**：它减少通知刷屏，让你能**更聚焦地做事件响应**。在几条 page 中发现「新事件的通知」远比在一百条 page 中容易（脚注：一百条 page 就已经是一场不小的 pagerstorm 了）。
> 如果你想禁用分组，是因为你的组织**已经有东西在扮演 Alertmanager 的角色**——那你**不如干脆不用 Alertmanager**，直接基于 Prometheus 发出的告警来工作。

#### 19.5 Throttling and repetition（p328）

发送组的通知时：

- 你**不想**每次 firing 告警集合变化就发一条新通知——太吵；
- 但你也**不想**在几小时之后才知道「又有新告警开始 firing 了」。

有两个设置控制 Alertmanager 如何为一个组节流通知：**`group_wait`** 和 **`group_interval`**。

**`group_wait`（默认 30 秒）**

当一个原本没有告警的组突然有一批新告警开始 firing，这些新告警**不太可能全部在同一时刻开始**。例如抓取被分散在整个抓取间隔内，一个机柜的机器挂了，你通常会**先发现一部分机器宕机，一个间隔后才发现其余的**。最好能**稍稍延迟该组的首次通知**，看看会不会有更多告警进来——这正是 `group_wait` 做的事。

> [!tip] 不要担心这 30 秒耽误事
> 如果 **30 秒**真的重要，那你应该追求的是**自动化响应**，而不是人工响应。

**`group_interval`（默认 5 分钟）**

首条通知发出后，组内可能又有新告警开始 firing。何时再发一条包含这些新告警的通知？由 `group_interval` 控制。**每过一个 group interval**（从首次通知起算），**若有新的 firing 告警**就发一条新通知；**若组内没有新告警，你就不会收到额外通知**。

- 一旦组内**所有告警都停止 firing** 且过了一个间隔，状态被重置，`group_wait` 重新生效。
- **每个组的节流是相互独立的**：若你按 region 分组，那么一个 region 的告警 firing **不会**让另一个 region 的新告警等待一个 `group_interval`，只需等 `group_wait`。

**完整时间线示例（重要考点）**

```
t=  0  Alert firing {x="foo"}
t= 25  Alert firing {x="bar"}
t= 30  Notification for {x="foo"} and {x="bar"}
t=120  Alert firing {x="baz"}
t=330  Notification for {x="foo"}, {x="bar"} and {x="baz"}
t=400  Alert resolved {x="foo"}
t=700  Alert firing {x="quu"}
t=930  Notification for {x="bar"}, {x="baz"}, {x="quu"}
```

逐步解释：

| 时刻 | 发生了什么 |
|---|---|
| t=0 | 第一条告警 → **group_wait 倒计时开始** |
| t=25 | 第二条告警在等待期间进来 |
| t=30 | **30 秒**后发出通知，含 foo 和 bar 两条 |
| t=30 起 | **group_interval 计时器启动**（300 秒） |
| t=120 | 新的 baz 告警进来 |
| t=330 | 首次通知后 **300 秒**（一个 group interval）→ 发出第二条通知，含当前 firing 的全部三条 |
| t=400 | foo 告警 resolved |
| t=630 | 下一个 interval：只有 resolved、**没有新告警** → **不发通知** |
| t=700 | 第四条 quu 告警 firing |
| t=930 | 下一个 interval → 发出第三条通知，含当前 firing 的三条（bar、baz、quu） |

> [!note] flap 的等价处理
> 若一条告警在一个 group interval 内 **firing → resolved → 再 firing**，它被当作**从未停止过 firing**。
> 同理，若一条告警 **resolved → firing → 再 resolved**，则等同于**该 interval 内它从未 firing**。这在实践中无需担心。

**`repeat_interval`（默认 4 小时）**

人和机器都不是完全可靠的：即使 page 送到了 oncall 并且对方确认了，若有更紧急的事件发生，他也可能忘了这条告警；对工单系统，你可能已经把一个 issue 关闭为 resolved，但**如果告警仍在 firing，你会希望它重新打开**。

- 若**距上次为该组发送通知已过一个 repeat interval**，且该组仍有 firing 告警，就**再发一条通知**。
- 也就是说，**因 group_interval 发出的通知会重置 repeat interval 的计时器**。
- **`repeat_interval` 短于 `group_interval` 是没有意义的。**

> [!tip] 调优建议
> 如果你觉得通知**来得太频繁**，你可能该调 **`group_interval`** 而不是 `repeat_interval`——因为问题更可能是**告警在 flap**，而不是撞上了（通常相当长的）repeat interval。
> 这些设置的默认值**大体都是合理的**，可以稍作调整：
> - 即使是复杂的故障，通常 **4 小时内也会得到控制**；若一条告警**过了这么久仍在 firing**，很可能是 oncall 忘了加 silence 或忘了这件事，此时重复通知**不太可能是刷屏**。
> - 对工单系统，**一天一次**通常就足以创建和提醒工单，所以可以把 `group_interval` 和 `repeat_interval` 都设为一天。
> - **Alertmanager 会对失败的通知尝试重试几次**，所以**不必仅仅为了重试而缩短 repeat_interval**。
> - 根据你的设置，也可以**增大 `group_wait` 和 `group_interval`** 来减少收到的 page 数量。

所有这些设置都可以**按路由**提供，并**被子路由继承为默认值**：

```yaml
route:
  receiver: fallback-pager
  group_by: [team]
  routes:
   # Frontend team.
   - match:
       team: frontend
     group_by: [region, env]
     group_interval: 10m
     receiver: frontend-pager
     routes:
      - match:
          severity: page
        receiver: frontend-pager
        group_wait: 1m
      - match:
          severity: ticket
        receiver: frontend-ticket
        group_by: [region, env, alertname]
        group_interval: 1d
        repeat_interval: 1d
```

三个参数速查：

| 参数 | 默认值 | 含义 |
|---|---|---|
| `group_wait` | 30s | 组内**首条**通知前的等待，用于聚合同时发生的告警 |
| `group_interval` | 5m | 首条通知之后，每隔多久检查「是否有**新**的 firing 告警」并再次通知 |
| `repeat_interval` | 4h | 只要组内仍有 firing 告警，每隔多久**无条件重复**通知一次 |

#### 19.6 Receivers（p330）

**Receiver 把你分组后的告警变成通知**。一个 receiver 包含 **notifier**（执行实际通知的组件）。

> [!note] Alertmanager 0.15.0 支持的 notifier
> **email、HipChat、PagerDuty、Pushover、Slack、OpsGenie、VictorOps、WeChat、以及 webhook**。
> 正如 file SD 是服务发现的通用机制，**webhook 是通用 notifier**，让你接入开箱不支持的系统。

Receiver 的布局类似于 scrape config 里的服务发现：**所有 receiver 必须有唯一名字**，然后可包含任意数量的 notifier。

最简单的情况，一个 receiver 里只有一个 notifier：

```yaml
receivers:
 - name: fallback-pager
   pagerduty_configs:
    - service_key: XXXXXXXX
```

- PagerDuty 是最容易上手的 notifier 之一，**只需要一个 service key**。
- 所有 notifier 都需要被告知**发到哪里**——聊天频道名、邮箱地址、或那个系统使用的其他标识符。
- 多数 notifier 面向**商业 SaaS**，你需要用它们的 UI 和文档获取各种专属于你的 key、identifier、URL、token。（作者不打算给出完整说明，因为 notifier 和 SaaS UI 在不断变化。）

**一个 receiver 多个 notifier**（例如同时发 PagerDuty 和 Slack）：

```yaml
receivers:
 - name: frontend-pager
   pagerduty_configs:
    - service_key: XXXXXXXX
   slack_configs:
    - api_url: https://hooks.slack.com/services/XXXXXXXX
      channel: '#pages'
```

（脚注：PagerDuty 也有 Slack 集成，允许直接从 Slack 确认告警。这类集成相当方便，而且还能覆盖来自 Alertmanager 之外、进入 PagerDuty 的 page。）

**用 `global` 段避免重复**（如 VictorOps API key 在所有使用中都一样）：

```yaml
global:
  victorops_api_key: XXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX
receivers:
 - name: backend-pager
   victorops_configs:
    - routing_key: a_route_name
```

**同一类型发多处**：由于 `victorops_configs` 这类字段**都是列表**，你可以一次发给多个同类型目标（脚注：这比用 `continue` 更好，因为它更不脆弱，你也不必让多个路由保持同步）：

```yaml
global:
  opsgenie_api_key: XXXXXXXX
  hipchat_auth_token: XXXXXXXX
receivers:
 - name: backend-pager
   opsgenie_configs:
    - teams: backendTeam   # This is a comma separated list.
   hipchat_configs:
    - room_id: XXX
    - room_id: YYY
```

**空 receiver（null）**：也可以完全不指定 notifier，那就**不会产生任何通知**：

```yaml
receivers:
 - name: null
```

> [!tip] 更好的做法
> **尽可能一开始就别把告警发给 Alertmanager**，而不是让 Alertmanager 花资源处理完再丢弃。

**Webhook notifier（特殊）**

它**不直接**通知你已有的寻呼或消息系统，而是**把 Alertmanager 关于一组告警的全部信息作为 JSON HTTP 消息发出**，让你随意处理。可用于：记录告警日志、执行某种自动化动作、或通过 Alertmanager 不直接支持的系统发通知。**接受 webhook 通知的 HTTP POST 端点称为 webhook receiver。**

```yaml
route:
  receiver: fallback-pager
  routes:
   - receiver: log-alerts
     continue: true
   # Rest of routing config goes here.
receivers:
 - name: log-alerts
   webhook_configs:
    - url: http://localhost:1234/log
```

**Example 19-1. A simple webhook receiver written in Python 3**

```python
import json
from http.server import BaseHTTPRequestHandler
from http.server import HTTPServer
class LogHandler(BaseHTTPRequestHandler):
    def do_POST(self):
        self.send_response(200)
        self.end_headers()
        length = int(self.headers['Content-Length'])
        data = json.loads(self.rfile.read(length).decode('utf-8'))
        for alert in data["alerts"]:
            print(alert)
if __name__ == '__main__':
   httpd = HTTPServer(('', 1234), LogHandler)
   httpd.serve_forever()
```

> [!warning] 别滥用 webhook 执行代码
> 明智的做法是**让你的控制回路尽可能小**。例如，与其走「exporter → Prometheus → Alertmanager → webhook receiver → 重启卡住的进程」这条长链，**不如把这一切放在一台机器上用 Supervisor 之类的进程管理器（Supervisord、Monit）来做**——响应更快，且由于活动部件更少而通常更健壮。

> [!note] 所有基于 HTTP 的 receiver 都有一个 **`http_config`** 字段，类似于第 146 页「How to Scrape」里 scrape config 的设置，可配置 `proxy_url`、HTTP Basic 认证、TLS 设置等 HTTP 相关配置。

#### 19.7 Notification templates（p333）

各种 notifier 的默认消息布局在开始使用时够用，但随着设置成熟你可能想定制。**除 webhook 外的所有 notifier 都支持模板**（用的是与第 298 页告警规则相同的 Go 模板系统）。但你可访问的数据和函数**略有不同**，因为你要处理的是**一组告警**而不是单条告警。

（脚注：webhook 例外——它预期 webhook receiver 是专门针对所发 JSON 消息设计的，所以**不需要**对 webhook 消息做模板化。事实上，那个 JSON 消息**就是通知模板在底层使用的完全相同的数据结构**。）

```yaml
receivers:
 - name: frontend-pager
   slack_configs:
    - api_url: https://hooks.slack.com/services/XXXXXXXX
      channel: '#pages'
      title: 'Alerts in {{ .GroupLabels.region }} {{ .GroupLabels.env }}!'
```

> [!info] 建议复习原书图表：第 334 页 - 图 19-1 A message in Slack with the region and environment
> **核心结论**：通知模板可以直接引用 `.GroupLabels` 中的分组标签，让每条通知自动带上它所属的 region / env 上下文——**无需**在每个告警规则里重复写这些标签。

**通知模板的顶层字段**

| 字段 | 含义 |
|---|---|
| `GroupLabels` | 该通知的**分组标签**，即产生这个组的路由的 `group_by` 中列出的**所有**标签 |
| `CommonLabels` | 通知中**所有告警共有的**全部标签。**总是包含** `GroupLabels` 的全部标签，外加碰巧也相同的其他标签。用于机会主义地列出告警间的相似性。例如按 region 分组、某机柜机器挂了时，所有宕机实例的告警可能都有一个共同的 `rack` 标签——但若另一机柜的单台机器也挂了，`rack` 就不再在 CommonLabels 里了 |
| `CommonAnnotations` | 与 `CommonLabels` 类似，但针对 annotations。**用途非常有限**——因为你的 annotations 往往是模板化的，不太可能有共同值；不过若某个 annotation 是简单字符串，它可能出现在里 |
| `ExternalURL` | 该 Alertmanager 的 external URL，便于你跳转过去创建 silence；也可用于在集群部署中判断**是哪个 Alertmanager 发的通知**（详见第 342 页「Networks and Authentication」） |
| `Status` | 若通知中**至少一条**告警 firing 则为 `firing`；若**全部** resolved 则为 `resolved`（见第 323 页「Resolved notifications」） |
| `Receiver` | receiver 的名字（上例中是 `frontend-pager`） |
| `GroupKey` | 该组的**唯一标识符**（不透明字符串）。对人类无用，但**帮助工单/寻呼系统把通知与之前的通知关联起来**——例如可用于「同组已有工单时不再开新工单」 |
| `Alerts` | 通知的**实质内容**：通知中所有告警的列表（脚注：对其他系统，它应当是指向「产生该告警的东西」的链接） |

**`Alerts` 列表中每条告警的字段**

| 字段 | 含义 |
|---|---|
| `Labels` | 告警的标签 |
| `Annotations` | 告警的注解 |
| `Status` | `firing` 或 `resolved` |
| `StartsAt` | 告警开始 firing 的时间（Go `time.Time` 对象）。由于 Prometheus 与告警协议的工作方式，**这未必是告警条件首次被满足的时刻**——实践中用处不大 |
| `EndsAt` | 告警**将**停止或**已**停止 firing 的时间。对 firing 告警无用，但会告诉你一条 resolved 告警是何时 resolved 的 |
| `GeneratorURL` | 对来自 Prometheus 的告警，这是**指向 Prometheus Web 界面上该告警规则的链接**，方便调试。（脚注：对其他系统，它应指向产生告警的东西。）作者认为这个字段存在的真正理由，是为了将来 Alertmanager 的某个特性——**允许你丢弃来自特定来源的告警**，例如有个坏掉的 Prometheus 你关不掉、还在往 Alertmanager 发坏告警 |

**完整示例（Slack）**

```yaml
receivers:
 - name: frontend-pager
   slack_configs:
    - api_url: https://hooks.slack.com/services/XXXXXXXX
      channel: '#pages'
      title: 'Alerts in {{ .GroupLabels.region }} {{ .GroupLabels.env }}!'
      text: >
        {{ .Alerts | len }} alerts:
        {{ range .Alerts }}
        {{ range .Labels.SortedPairs }}{{ .Name }}={{ .Value }} {{ end }}
        {{ if eq .Annotations.wiki "" -}}
        Wiki: http://wiki.mycompany/{{ .Labels.alertname }}
        {{- else -}}
        Wiki: http://wiki.mycompany/{{ .Annotations.wiki }}
        {{- end }}
        {{ if ne .Annotations.dashboard "" -}}
        Dashboard: {{ .Annotations.dashboard }}&region={{ .Labels.region }}
        {{- end }}
        {{ end }}
```

逐段拆解：

| 片段 | 说明 |
|---|---|
| `{{ .Alerts \| len }} alerts:` | `.Alerts` 是列表，Go 模板内置的 `len` 函数数出有多少条告警。**这大概是 Go 模板里能做的最多的数学了**——**没有数学运算符**，所以要算数字并漂亮地渲染，请用第 298 页讲的**告警模板**在 Prometheus 侧完成 |
| `{{ range .Alerts }}` → `{{ range .Labels.SortedPairs }}` | 遍历告警，然后遍历每条告警的**已排序**标签。注意：**Go 模板的 `range` 会复用 `.` 作为迭代器**，所以在迭代内部**原始的 `.` 被遮蔽（shadowed）**了（脚注：变通办法是先设一个变量 `{{ $dot := . }}`，之后访问 `$dot`）。另外，按通常的 Go 方式遍历标签键值对**顺序不一致**，所以用各 label/annotation 字段的 **`SortedPairs`** 方法——它会**排序标签名**并给出可迭代的列表 |
| `{{ if eq .Annotations.wiki "" -}} ... {{- else -}} ... {{- end }}` | **空标签等同于没有标签**，所以这是在检查 `wiki` 注解是否存在。存在就用作 wiki 页名；否则用**告警名**。这样你既有**合理的默认值**（不必给每条告警规则都加 wiki 注解），又**允许对一两条告警覆盖**。`{{-` 和 `-}}` 告诉 Go 模板**忽略花括号前后的空白**，让你能把模板跨多行书写以提高可读性，而不会在输出中引入多余空白 |
| `{{ if ne .Annotations.dashboard "" -}} ... {{- end }}` | 若存在 `dashboard` 注解，就加入通知，并**额外把 region 作为 URL 参数拼上**。若你在 Grafana 里有一个同名模板变量，它就会被设为正确的值。由于第 303 页「External Labels」讲过**告警规则访问不到通常含 region 的 external labels**，这正是**在不让告警规则感知应用部署方式的前提下，把架构细节加进通知**的办法 |

> [!info] 建议复习原书图表：第 337 页 - 图 19-2 A customised Slack message
> **核心结论**：定制后的 Slack 通知包含告警条数、每条告警的排序标签、Wiki 链接、Dashboard 链接。使用聊天类 notifier 和寻呼系统时，**明智的做法是保持通知简短**——降低手机/电脑屏幕被长篇告警细节淹没、导致难以快速了解概况的风险。**通知应当通过指向有用的仪表盘和 playbook 让你开始排查，而不是试图把一切可能有用的信息都倾倒在通知里。**

**模板化通知目的地**

除了文本字段，**通知的目的地也可以模板化**。通常每个团队有自己的路由树分支和 receiver；若另一个团队想给你团队发告警，他们会设置相应标签来走你团队的路由树。但对于**对外提供服务**、尤其面向**外部客户**的场景，**为每个潜在目的地都定义一个 receiver 会有点繁琐**（脚注：Alertmanager 配置预期变化相对较少，因为你的标签结构不该经常变；而告警规则则往往有持续的churn 和调整）。

综合 PromQL、标签与通知模板的威力，你可以**在指标里定义「按客户」的阈值和通知目的地**，并让 Alertmanager 投递过去。

第 1 步：让告警把目的地作为标签带上：

```yaml
groups:
 - name: example
   rules:
    - record: latency_too_high_threshold
      expr: 0.5
      labels:
        email_to: foo@example.com
        owner: foo
    - record: latency_too_high_threshold
      expr: 0.7
      labels:
        email_to: bar@example.com
        owner: bar
    - alert: LatencyTooHigh
      expr: |
        # Alert based on per-owner thresholds.
          owner:latency:mean5m
        > on (owner) group_left(email_to)
          latency_too_high_threshold
```

不同 owner 有来自指标的**不同阈值**，该指标同时提供 `email_to` 标签。这对**内部客户**没问题（他们可以自己往你的规则文件里加 `latency_too_high_threshold`）；对**外部客户**，你可以有一个 exporter 从数据库暴露这些阈值和目的地。

第 2 步：在 Alertmanager 里按该 `email_to` 标签设置通知目的地：

```yaml
global:
  smtp_smarthost: 'localhost:25'
  smtp_from: 'youraddress@example.org'
route:
  group_by: [email_to, alertname]
  receiver: customer_email
receivers:
- name: customer_email
  email_configs:
   - to: '{{ .GroupLabels.email_to }}'
     headers:
      subject: 'Alert: {{ .GroupLabels.alertname }}'
```

> [!warning] 两个注意点
> 1. **`group_by` 必须包含**你用来指定目的地的 `email_to` 标签——**因为每个目的地都需要自己的告警组**。（同样的方法可用于其他 notifier。）
> 2. **任何能访问 Prometheus 或 Alertmanager 的人都能看到这些目的地**，因为标签对所有人可见。若某些目的地字段**可能敏感**，这是个顾虑。

#### 19.8 Resolved notifications（p339）

所有 notifier 都有 **`send_resolved`** 字段（各 notifier 默认值不同）。若为 `true`，那么除了告警 firing 的通知外，你的通知**还会包含那些已不再 firing、现已 resolved 的告警**。实际效果是：当 Prometheus 告知 Alertmanager 某告警已 resolved 时（脚注：resolved 告警会带有**该告警最后一次 firing 求值**时的 annotations），启用了 `send_resolved` 的 notifier 会把它包含进下一条通知；**即使没有其他告警 firing，也会发出一条只含 resolved 告警的通知**。

> [!warning] 作者强烈建议对此特性保持谨慎
> **「告警不再 firing」并不等于「原始问题已被处理」。**
> 第 301 页「What Are Good Alerts?」提到，回复告警时说 "it went away" 是「这条告警本来就不该 firing」的信号。**收到 resolved 通知可能只是说明情况在好转，但你作为 oncall 仍需深挖问题、确认它真的修好了、且不太可能复发。因为告警停止 firing 就中止对事件的处理，本质上就是在说「它自己就好了」。**
> **因为 Alertmanager 处理的是告警（alerts）而非事件（incidents），仅因告警停止 firing 就认为事件已解决是不恰当的。**
>
> 举例：**「机器宕机」告警全部 resolved，可能只是因为跑 Prometheus 的那台机器也挂了**——你的故障正在恶化，而你却**不再收到告警了**（脚注：检测这一点的告警方法见第 347 页「Meta- and Cross-Monitoring」，要点是：你应当处在「一旦告警开始 firing 就会被调查」的位置）。

**另一个问题：resolved 通知有点吵。** 若对 email 或 Slack 这类 notifier 启用，消息量**可能翻倍**，于是**信噪比减半**。如第 298 页「Alerts Need Owners」所述，用邮件做通知本来就问题多多，更多噪声无济于事。

> [!tip] 模板中的处理
> 若某 notifier 启用了 `send_resolved`，通知模板里的 **`.Alerts` 可能混合 firing 和 resolved 告警**。
> 你可以用每条告警的 `Status` 字段自己过滤，但更简单的是：**`.Alert.Firing`** 给出**只含 firing 告警**的列表，**`.Alert.Resolved`** 给出 resolved 告警的列表。

#### 19.9 Inhibitions（p340）

**Inhibition（抑制）** 让你在**其他告警正在 firing 时，把某些告警当作没有 firing**。例如：整个数据中心出问题、但用户流量已被切走，那么为该数据中心发告警就没多大意义了。

Inhibition 目前（脚注：未来可能改为 per-route；作为全局设置会增加「一条 inhibition 意外抑制过多告警」的风险）位于 `alertmanager.yml` 的**顶层**。你必须指定：要找哪些告警、它们将抑制哪些告警、以及两者之间**哪些标签必须相同**：

```yaml
inhibit_rules:
 - source_match:
     severity: 'page-regionfail'
   target_match:
     severity: 'page'
   equal: ['region']
```

含义：若有一条 `severity` 为 `page-regionfail` 的告警正在 firing，它将**抑制所有具有相同 `region` 标签、`severity` 为 `page` 的告警**。

> [!warning] 两条建议
> 1. **应避免 `source_match` 与 `target_match` 之间重叠**，否则难以理解和维护。使用**不同的 severity 标签**是避免重叠的一种方式。**若存在重叠，任何匹配 `source_match` 的告警都不会被抑制。**
> 2. **建议节制使用此特性。** 采用第 301 页的症状式告警后，你的告警之间**应该很少有依赖链**的需求。**把 inhibition 规则留给大规模问题（如数据中心故障）。**
>
> 脚注 16：在路由中使用 `match_re` 让你更容易拥有这类更具体的 severity 标签，同时**仍能在一个路由里处理所有 page**。若 source 告警本不该产生通知，那正是使用第 314 页「Receivers」中 **null receiver** 的好场景。

#### 19.10 Alertmanager Web Interface（p341）

如第 30 页「Alerting」所见，Alertmanager 允许你**查看当前 firing 的告警**，并对它们**分组和过滤**。

> [!info] 建议复习原书图表：第 341 页 - 图 19-3 Several alerts showing on the Alertmanager status page
> **核心结论**：状态页展示按 `alertname` 分组的多条告警，你也能看到告警的所有其他标签——这是确认「告警到底带了哪些标签、会被路由到哪」的最直接方式。

**创建 silence 的流程**

从状态页可以：

1. 点 **New Silence** 从头创建；或点某条告警的 **Silence** 链接，用该告警的标签**预填**静默表单；
2. 调整你希望 silence 覆盖的标签。**处理既有告警时，通常要移除一些标签，以覆盖不止那一条告警**；
3. 为便于追踪，必须填**你的名字**和**一条 comment**；
4. 最后**预览** silence，确认它**不会过于宽泛**，然后再创建。

> [!info] 建议复习原书图表：第 342 页 - 图 19-4 Previewing a silence before creating it
> **核心结论**：创建 silence 前**一定要预览**——预览会显示这个 silence 将匹配到哪些告警，避免「本想静默一台机器，结果静默了整个 job」这类事故。

**Silences 页面**

访问 Silences 页面可以看到：

- 当前**生效**的所有 silence；
- **尚未生效**（yet to apply）的；
- 已**过期**、不再适用的。
- 从这里你还可以**让不再适用的 silence 提前过期**，以及**重建**已过期的 silence。

> [!info] 建议复习原书图表：第 343 页 - 图 19-5 The Alertmanager Silences page showing the active silences
> **核心结论**：Silences 页面是 silence 的集中管理入口（查看/过期/重建），配合「必须填名字和 comment」的约束，使静默行为**可追踪、可审计**。

> [!note] Silence 的语义
> **Silences 让带指定标签的告警，在通知层面不被视为 alerting。**
> - 可以**提前创建**——例如你知道将要做维护，不想无谓地寻呼 oncall。
> - 作为 oncall，你也会用 silence 来**抑制你已经知道一段时间的告警**，以便排查时不被打扰。
> - **可以把 silence 想象成闹钟的「贪睡（snooze）按钮」。**

> [!warning] 不要用 silence 做「每天固定时段屏蔽告警」
> 若你想在每天的固定时间停止告警，**不应该用 silences**，而应该**在告警里加一个条件**（用 `hour` 函数返回期望值），如第 292 页「Alerting Rules」所示。

> [!question] 第 19 章自测
> 1. Alertmanager 通知流水线的五个阶段分别解决什么问题？
> 2. 重载 Alertmanager 配置的方式？提前检查配置的命令？
> 3. 路由树的匹配算法是什么（后序遍历 / 第一个匹配胜出）？为什么**默认路由上不能用 `match`**？
> 4. `match_re` 的正则是否锚定？`match` 与 `match_re` 共存时是什么关系？
> 5. `continue: true` 的作用与典型用途？子路由继承父路由设置时**唯一不继承**的是什么？
> 6. `group_by` 的工作方式类比 PromQL 的什么？一般**不应**按哪个标签分组？为什么无法禁用分组？
> 7. `group_wait`、`group_interval`、`repeat_interval` 的默认值与语义？t=0/25/30/120/330/400/700/930 这条时间线上每一步发生了什么？
> 8. 通知太频繁时该调哪个参数？为什么？
> 9. Alertmanager 0.15.0 支持哪些 notifier？哪个是「通用 notifier」？null receiver 有什么用？
> 10. webhook notifier 与其他 notifier 的根本区别？为什么作者建议控制回路要短？
> 11. 通知模板的 8 个顶层字段（GroupLabels / CommonLabels / CommonAnnotations / ExternalURL / Status / Receiver / GroupKey / Alerts）分别是什么？
> 12. 单条告警的 6 个字段（Labels / Annotations / Status / StartsAt / EndsAt / GeneratorURL）？`StartsAt` 有什么坑？
> 13. 为什么 Go 模板里要用 `SortedPairs`？`range` 对 `.` 有什么副作用？怎么变通？
> 14. 模板化通知目的地时，`group_by` 为什么必须包含目的地标签？有什么安全隐患？
> 15. 作者对 `send_resolved` 的态度？为什么「告警 resolved」不等于「事件已解决」？模板里如何分别取 firing / resolved 告警？
> 16. inhibition 的三要素（source_match / target_match / equal）？source 与 target 重叠会怎样？作者建议如何使用它？
> 17. silence 的语义与创建流程？为什么不该用 silence 做「每天固定时段屏蔽」？

## Part VI Deployment

> [!abstract] Part VI 主线（第 20 章）
> 在自己机器上玩 Prometheus 是一回事，**把它部署到真实生产系统是另一回事**。第 20 章讲在生产中运行 Prometheus 的实操问题，以及如何推进落地（rollout）。

### 第 20 章 Putting It All Together（p347）

前面各章覆盖了 Prometheus 设置的全部组件：**插桩、仪表盘、服务发现、exporter、PromQL、告警、Alertmanager**。本章把它们串起来：**规划一次 Prometheus 部署并在未来维护它**。

#### 20.1 Planning a Rollout（p347）

> [!tip] 总原则
> 引入新技术时，最好**从一个不需要太多投入、也不会过早承诺做完整推广的小切口开始**。

**推荐的推广顺序（五步）**

| 步骤 | 做什么 | 产出 / 目的 |
|---|---|---|
| **1** | 跑 **Node exporter** + **Prometheus**（第 2 章已做过） | Node exporter 覆盖其他监控系统会用到的**所有机器级指标**，外加第 7 章讲的更多指标。**投入极小、指标极广**。此阶段应熟悉 Prometheus、建一些仪表盘、甚至做点告警 |
| **2** | 盘点你用的**第三方系统**及对应 exporter 并部署它们 | 有网络设备 → SNMP exporter；有 Kafka / Cassandra 这类 JVM 应用 → JMX exporter；要黑盒监控 → Blackbox exporter（第 10 章）。目标：**用尽可能少的努力，覆盖尽可能多的系统部分** |
| **3** | 确定**服务发现**方案（第 8 章） | 前几步你都可以独自完成 |
| **4** | 开始**给组织自有的应用插桩**（第 3 章） | 这一步**需要别人投入时间参与监控**。此时你已经能展示基于 exporter 建好的**监控和仪表盘²**，说服别人会容易得多——一上来就要求全面插桩几乎不可能拿到 buy-in |
| **5** | 随着 Prometheus 覆盖越来越多监控需求，**关掉不再需要的其他监控系统** | 一家公司随着时间**积累 10+ 套不同监控系统**并不罕见，**在可行处做整合总是有益的** |

> [!note] 脚注 2（作者的感慨）
> 我一直惊讶于**一个漂亮仪表盘的诱惑力**——它的说服力甚至超过「仪表盘里的指标到底有没有用」这类因素。**在说服别人用 Prometheus 时，不要低估这一点。**

**插桩时也要从收益最大的指标开始**

寻找应用中**大量流量都要经过的咽喉点（chokepoints）**。例如：如果你有所有应用共用的 HTTP 库，给它加上第 55 页「Service instrumentation」讲的基础 **RED 指标**，那么**仅一次插桩改动**，你就能获得大片在线服务系统的关键性能指标。

- 若你已有来自其他监控系统的插桩，可部署第 11 章讲的 **StatsD 和 Graphite exporter** 来复用现有资产。
- 长期来看，你不仅要**完全过渡到 Prometheus 插桩**（第 3 章），还要**进一步**给应用插桩。

> [!note] 这只是通用指南，应按你的实际情况调整
> 例如：如果你是开发者，也许会**直接跳到给自己的应用插桩**；你甚至可以**先只引入 client library 而不做任何插桩**，以便白拿 CPU 使用率、GC 等开箱即用的指标。
> 脚注 1：如果你用 Windows，请用 **WMI exporter** 代替 Node exporter。

#### 20.2 Growing Prometheus（p349）

**通常起步是每个数据中心（datacenter）一台 Prometheus。**

> [!note] 为什么 Prometheus 应当与被监控对象跑在同一个网络里
> 这**减少**了可能出错的方式、**对齐了故障域**，并为被抓取的 target 提供**低延迟、高带宽**的网络访问。
> 脚注 3：**跨故障域边界**（例如跨数据中心）做监控是可能的但很麻烦，因为会引入一大堆与网络相关的故障模式。如果你有几百个每个只有几台机器的小型数据中心，那么**每个 region/continent 一台 Prometheus** 是可以接受的折中。

单台 Prometheus **相当高效**，所以「一台 Prometheus 覆盖整个数据中心的监控需求」能撑的时间**比你以为的更长**。但最终，**运维开销、性能、或者仅仅是社交（social）因素**会让你开始把 Prometheus 拆分：

- 常见做法：**网络、基础设施、应用监控各用独立的 Prometheus 服务器**。这被称为 **垂直分片（vertical sharding）**，**是扩展 Prometheus 最好的方式**。
- 更长期：**每个团队跑自己的 Prometheus**，让他们自主决定哪些 target 标签和抓取间隔合理（第 8 章）。你也可以为他们以**共享服务**形式运维，但**必须做好准备：团队会对标签过于热情**。

> [!warning] 一个反复上演的模式（重要）
> 起步时，说服团队「应该给自己的代码插桩 / 部署 exporter」是一场**苦战**。
> 但在某个时刻会 **"click"**——他们会理解**标签的威力**。随后**很可能在很短时间内**，你会发现你的 Prometheus 因为**基数远超基于指标的监控系统合理范围**（见第 93 页「Cardinality」）而出现性能问题。
>
> **如果你以共享服务形式运维 Prometheus，而消费这些指标的团队并不是被寻呼的那群人，你很难说服他们削减基数。**
> **但如果他们自己跑 Prometheus、凌晨 3 点被叫醒的是他们自己，他们大概率会对「什么该放进指标系统、什么该放进日志系统」更现实。**

- 若团队系统特别大，一个数据中心里可能有多台 Prometheus：基础设施团队可能**一台管 Node exporter、一台管反向代理、一台管其他**。
- 为便于管理，**通常在每个 Kubernetes 集群内部跑 Prometheus**，而不是从外部监控它们。

> [!note] 脚注 4：**社交因素通常比性能顾虑更早导致 Prometheus 被拆分。**
> 例如：在一个 Prometheus 内**只应有一套 target 标签层级**。若某团队对「什么是 region」的理解与所有人不同，他们**应该跑自己的 Prometheus**。
> 你在这个光谱上从哪开始、到哪结束，取决于你的规模和组织文化。

#### 20.3 Going Global with Federation（p350）

**每个数据中心一台 Prometheus，那么如何做全局聚合？**

> [!abstract] 核心原则：可靠性优先，活动部件越少越好
> 可靠性是**好监控系统**的关键属性，也是 Prometheus 的**核心价值**。在**画图与告警**方面，你要**尽可能少的活动部件**——因为**简单的系统就是可靠的系统**。
> - 想要某个数据中心的应用延迟图 → 让 **Grafana 直接问该数据中心里抓取该应用的 Prometheus**；告警同理。
> - 但这对**全局延迟**行不通——每个数据中心的 Prometheus 只有**一部分数据**。于是有了 **federation（联邦）**。

**Federation** 让你有一台**全局 Prometheus**，从各数据中心的 Prometheus **拉取已聚合的指标**。

> [!info] 建议复习原书图表：第 350 页 - 图 20-1 Global federation architecture
> **核心结论**：数据中心级 Prometheus（都柏林 / 柏林 / 纽约）各自抓取本中心的 target；**全局 Prometheus 通过 `/federate` 端点从它们拉取 `job:` 级别的聚合指标**。注意箭头方向是**全局 → 数据中心**（拉取），且**只拉聚合指标**。

把「聚合到 job 级别」的全部指标拉进来，`prometheus.yml` 可以这样写：

```yaml
scrape_configs:
 - job_name: 'federate'
   honor_labels: true
   metrics_path: '/federate'
   params:
     'match[]':
       - '{__name__=~"job:.*"}'
   static_configs:
     - targets:
       - 'prometheus-dublin:9090'
       - 'prometheus-berlin:9090'
       - 'prometheus-new-york:9090'
```

**`/federate` HTTP 端点**的要点：

| 要点 | 说明 |
|---|---|
| 入参 | `match[]` URL 参数中的**一组选择器**（见第 217 页「Selectors」） |
| 返回 | 所有匹配的时间序列，遵循**瞬时向量选择器**语义，**包括 staleness**（见第 219 页） |
| 多个 `match[]` | 只要匹配**其中任意一个**就返回该样本 |
| 为什么用 `honor_labels` | 避免聚合指标带上 Prometheus target 的 `instance` 标签（见第 151 页「Label Clashes and honor_labels」）。脚注：`/federate` 端点会**自动为缺少 instance 标签的指标补一个空的 instance 标签**，方式与第 71 页提到的 Pushgateway 相同 |
| external labels | 该 Prometheus 的 external labels（见第 303 页）**也会被加到联邦指标上**，所以你能看出每条序列来自哪里 |

> [!warning] Federation 的四条禁令（原书加粗强调）
> - **Federation 不是用来复制整个 Prometheus 服务器内容的。**
> - **Federation 不是让一个 Prometheus 代理另一个 Prometheus 的方式。**
> - **你不应该用 federation 拉取带 `instance` 标签的指标。**

**为什么不按上面用？四个理由（重要考点）**

| # | 问题 | 说明 |
|---|---|---|
| 1 | **可靠性** | 把所有指标跨互联网拉到全局 Prometheus，再从那里画图和告警，意味着**「到另一个数据中心的网络连通性」成了你每个数据中心监控能否工作的硬依赖**。一般而言你要**对齐故障域**，让某数据中心的画图与告警**不依赖**另一个数据中心可用。也就是说，**尽可能让「抓取某组 target 的 Prometheus」同时也是「为这些 target 发告警的那个」**——**在网络中断或分区时这点尤其重要** |
| 2 | **扩展性** | 为可靠性，每个 Prometheus 是独立的、跑在一台机器上，因此**受机器规模限制**。全局 Prometheus **只拉聚合指标**，要处理的数据基数**大幅低于**各数据中心 Prometheus（脚注：假设某应用有 100 个实例、且其全部指标都被聚合上来，那么**用一台数据中心 Prometheus 的资源量，全局 Prometheus 可以联邦 100 个数据中心**；现实中还能更多，因为并非所有指标都会被聚合），从而**避免瓶颈**。反之，若全局 Prometheus 拉全量指标，它就会**成为瓶颈并极大限制你的扩展能力**。换句话说：**federation 要能扩展，你必须用第 280 页「Reducing Cardinality」给仪表盘用的同一套办法** |
| 3 | **抓取模型** | Prometheus 被设计成抓取**成千上万个中小型 target**（脚注：没有确切数字，但作者认为 **10,000 条时间序列**就开始算「大」了）。通过把抓取**分散在整个抓取间隔内**，Prometheus 能以**均匀的负载**跟上数据量。反之，若让它抓**少数几个拥有海量时间序列的 target**（例如巨大的 federation 端点），会造成**负载尖峰**，甚至可能**来不及在下一次抓取开始前处理完一次巨型抓取的数据** |
| 4 | **语义** | 把所有数据**多经过一层 Prometheus**，会**引入额外的竞态条件**：图上的 artifacts 增多，而且你**得不到 staleness 处理带来的语义好处** |

> [!tip] 常见反对意见：「如果所有指标不都进一个 Prometheus，我怎么知道某个指标在哪台 Prometheus 里？」
> 实践上**这不是问题**。因为你的 Prometheus 服务器**倾向于跟随你的总体架构**，通常**显而易见**哪台 Prometheus 监控哪些 target、因而哪个指标在哪。例如：**都柏林的 Node exporter 指标就在都柏林的基础设施 Prometheus 里**。
> 而且 **Grafana 同时支持数据源模板化、以及在一张图上放来自不同数据源的指标**，所以对仪表盘也不是问题。

- 通常你只有**两层联邦层级**：数据中心 Prometheus + 全局 Prometheus。全局 Prometheus 执行**下层 Prometheus 做不到的 PromQL 计算**，例如「你全局收到了多少流量」。
- 也可能多一层：例如**每个 Kubernetes 集群内部跑一台 Prometheus**；若某数据中心有多个 K8s 集群，可以把它们的聚合指标**先联邦到该数据中心的 Prometheus**，再从那里联邦到全局。
- Federation 的另一个用途：**从别的团队的 Prometheus 拉取有限的聚合指标**。礼貌上**先问一下**；如果这变成常见或更正式的安排，第 282 页「Rules for APIs」的考量就适用了。不过**仅为仪表盘不需要这么做**——Grafana 支持在一个 dashboard、甚至一个 panel 里使用多个数据源。

#### 20.4 Long-Term Storage（p353）

第 4 页「What Is Monitoring?」提到监控包括 **alerting、debugging、trending、plumbing**。

- 对大多数**告警、调试、plumbing**：**几天到几周**的数据通常绰绰有余。
- 但**趋势分析（trending）**，例如容量规划，通常需要**数年**的数据。
- （脚注：作者从多个监控系统听说过「约 **90% 的指标数据在最初 24 小时后就不再被使用**」。问题当然是：**你事先不知道是哪 90%**。）

**方案一：把 Prometheus 当传统数据库，定期备份**

容量估算：一个 **每秒摄入 10,000 个样本**的 Prometheus，按保守的 **2 bytes/sample** 算，一年用**略少于 600 GB**磁盘——现代机器完全放得下。

| 操作 | 方式 |
|---|---|
| **备份** | 向 **`/api/v1/admin/tsdb/snapshot`** 端点发 HTTP POST，它会返回在 Prometheus 存储目录下创建的**快照名**。该操作使用**硬链接**，因此快照与 Prometheus 自身数据库之间**数据只存一份**，几乎不额外占磁盘 |
| 善后 | 用完快照**最好删除它**，以免占用不必要的磁盘空间 |
| **恢复** | 用快照**替换** Prometheus 的存储目录 |

> [!note] 只有**极小比例**的指标对长期趋势分析有意义——**通常是聚合后的指标**。把所有东西永久保存**通常不值得**，所以你可以：
> 1. **只长期保存来自全局 Prometheus 的指标**（脚注：全局 Prometheus 只有聚合指标），或
> 2. **在某个时间点之前删除非聚合指标**，从而省下大量存储空间。
>
> **`/api/v1/admin/tsdb/delete`** HTTP 端点在其 `match[]` URL 参数中接受选择器（脚注：工作方式与 federation 的 `match[]` 参数相同），并有 `start` / `end` 参数限定时间范围。**数据会在下一次 compaction 时从磁盘删除**。**每月删一次旧数据**是合理的。

> [!warning] 安全
> **出于安全考虑，snapshot 和 delete 两个 API 都需要给 Prometheus 传 `--web.enable-admin-api` 标志才会启用。**

**方案二：把样本发送到某种集群存储系统（remote write / read）**

| 机制 | 作用 |
|---|---|
| **remote write** | 在样本**被摄入时**把它们发到另一个系统 |
| **remote read** | 让 PromQL **透明地使用**另一个系统的样本，就像它们存在本地一样 |

两者都在 `prometheus.yml` 的**顶层**配置：

```yaml
remote_write:
   - url: http://localhost:1234/write
remote_read:
   - url: http://localhost:1234/read
```

- **remote write 支持 relabelling**，通过 **`write_relabel_configs`**，工作方式类似第 148 页的 `metric_relabel_configs`。**主要用途是限制**哪些指标被发往 remote write 端点——你可能会发现**受成本限制**。
- **从带宽和内存角度**，通过 remote read 从很长时间范围拉入大量时间序列时**要小心**。
- 使用 remote write 时，**每个 Prometheus 必须有唯一的 external labels**，以免来自不同 Prometheus 的指标**冲突**。

> [!tip] 一种用法：把 Prometheus 视为**基本是临时的缓存**，远程存储才是主存储（脚注：通常是**数周**的缓存）。若 Prometheus 以空数据存储重启，你就依赖 remote read 来做历史图。你也应当**把告警设计成在这种重启下依然稳健**——这本来就是好主意。

> [!warning] 选型建议（作者的提醒）
> Prometheus 的长期存储（LTS）是一个**相对较新、快速演进**的领域。已有若干公司和项目能与 Prometheus 的 remote read / write 集成，但**还没有足够的运维经验**让作者在这里给出具体推荐。
>
> 评估选项时请记住：**对单台 Prometheus 而言算「轻」的负载，可能超过一个跨多机运行的其他系统所能承受的**。**始终基于你自己的用例做负载测试**，而不要只看宣传数字——不同系统是为**不同的数据模型和访问模式**而设计的。**更简单的方案可能既更高性能、也更容易运维。「集群化」并不自动等于「更好」。**
>
> 另外：**集群存储系统的成本至少是同等负载下 Prometheus 的 5 倍**——因为多数系统会把数据**复制三份**，还要接收并处理全部数据。因此你应当**审慎决定**哪些指标只留本地、哪些送集群存储。

#### 20.5 Running Prometheus（p355）

实际运行 Prometheus 服务器时，你要考虑**硬件、配置管理、网络设置**。

##### 20.5.1 Hardware（p355）

**存储**

- Prometheus **最好跑在 SSD 上**，不过较小规模下并非严格必需。
- 存储容量是你主要要关心的资源之一。要估算，你得先知道**每秒摄入多少数据**。对已有的 Prometheus（脚注：Prometheus 1.x 请用 `prometheus_local_storage_ingested_samples_total`）：

```promql
rate(prometheus_tsdb_head_samples_appended_total[5m])
```

- 虽然 Prometheus 生产环境能达到 **1.3 bytes/sample** 的压缩率，但估算时作者倾向**保守取 2 bytes/sample**。
- **默认保留期 15 天**，因此 **100,000 samples/s** 在 15 天里约 **240 GB**。
- 可用 **`--storage.tsdb.retention`** 标志增大保留期，用 **`--storage.tsdb.path`** 控制数据存放位置。

| 存储相关要点 | 说明 |
|---|---|
| 文件系统 | **没有特别推荐或要求**的文件系统；许多用户用 **Amazon EBS** 这类网络块设备也成功 |
| **NFS** | 包括 Amazon EFS，**明确不被 Prometheus 支持**——因为 Prometheus **期望 POSIX 文件系统**，而 NFS 实现从来没有真正提供精确 POSIX 语义的好名声 |
| 目录共享 | **每个 Prometheus 需要自己的存储目录**，不能跨网络共享一个存储目录 |

**内存**

- Prometheus 2.x 的存储以 **block** 为单位工作：**每两小时写出一次**，随后被 compact 进更大的时间范围。
- 存储引擎**不做内部缓存**，而是**使用你内核的 page cache**。
- 因此你需要**足以容纳一个 block** 的内存，加上开销，加上查询期间使用的内存。
- **经验起点：12 小时的样本摄入量**——对 100,000 samples/s 大约是 **8 GB**。

**CPU**

- Prometheus **对 CPU 相对轻量**。作者在 i7-3770k 上的快速基准：**摄入 100,000 samples/s 只用 0.25 个 CPU**。
- 但这**只是摄入**——你还需要额外 CPU 用于**查询和记录规则**。
- 由于 **Go GC 会造成 CPU 尖峰**，你应当**总是至少比你认为需要的多留一个核**。

**网络带宽**

- Prometheus 2.x 能处理**每秒数百万**样本摄入，这与许多类似系统的单机上限相当。
- 抓取时通常使用压缩，因此**传输一个样本约用 20 字节网络流量**。
- **100 万 samples/s → 160 Mbps**，这是一张千兆网卡的相当大一块——而那可能是你**整个机柜**仅有的一张。

**文件描述符**

作者本可以给公式和系数，但现在 fd 已不是稀缺资源，所以建议：**把文件 ulimit 设为 100 万，然后别操心它**。

> [!warning] ulimit 不生效的坑
> 文件描述符的 ulimit 修改有个讨厌的习惯：**取决于你究竟如何启动服务，它可能不生效**。
> **Prometheus 启动时会记录文件 ulimit**，你也可以查看 `/metrics` 上 **`process_max_fds`** 的值来确认。

> [!tip] 容量规划建议
> 这些数字**只是起点**，你应当针对自己的环境做基准测试验证。
> 作者一般建议**留出 Prometheus 资源使用量翻倍的空间**——既给你时间随增长采购新硬件，也给你**应对基数突然增加**的缓冲。

##### 20.5.2 Configuration Management（p356）

> [!abstract] Prometheus 的设计哲学
> **Prometheus 做一件事并把它做好——那就是基于指标的监控。**
> 它**不试图**扮演配置管理、密钥管理、或服务数据库的角色。为此，Prometheus 力求**不挡你的路**，让你使用**标准的配置管理方法**，而不是逼你学习并绕开某个 Prometheus 特有的配置管理装置。

- 若你还没有配置管理工具：传统环境作者推荐 **Ansible**；Kubernetes 上 **ksonnet** 看起来很有前途（这个领域有几十种工具）。
- **「支持标准做法」不等于「在你的环境里自动完美工作」。** 保持通用意味着**避免迎合平台特有的细微差别**。好处是：**如果你已有成熟的设置，Prometheus 会相当容易部署**。
- 你可以把 Prometheus 看作**对你配置管理成熟度的一次测试**——因为它就是一个**标准的 Unix 二进制**，行为符合你的预期：**接受 SIGTERM、SIGHUP，日志写到标准错误，配置用纯文本文件**（脚注：Windows 用户可用 HTTP 代替 SIGTERM / SIGHUP，这需要指定 `--web.enable-lifecycle` 标志）。

**为什么规则文件只能来自磁盘？**

例如第 17 章的 Prometheus 规则文件**只能来自磁盘上的文件**。

- 如果你想要一个「提交规则」的 API，**没有任何东西阻止你**自己构建这样一个系统，并让它**输出标准 YAML 格式的规则文件**。
- Prometheus **自己不提供**这样的 API。因为例如：**你要如何确保 Prometheus 在重启后立即就有规则？**
- **只提供磁盘文件**的好处：**调试更简单**，因为你知道 Prometheus 究竟在基于什么输入工作；设置简单的人**不必操心更复杂的配置管理概念**；而想玩花样的人**有一个允许他们随心所欲的接口**。
- 换句话说：**更复杂、非标准设置的成本由拥有这类设置的人承担，而不是由其他所有人承担。**

> [!note] 脚注 14：为避免混淆——**Docker、Docker Compose、Kubernetes 不是配置管理系统**，它们是配置管理系统的潜在**输出**。

**模板化 prometheus.yml**

- 简单设置下可以用一份**静态的 `prometheus.yml`**。但随着扩张，你需要**用配置管理系统对它做模板化**——**至少要为每个 Prometheus 指定不同的 `external_labels`**，因为 **Prometheus 自身对配置文件没有任何模板能力**。
- 若你还没完全演进到有配置管理系统，某些运行环境能为应用提供**环境变量**，你可以用 **`sed` 或 `envsubst`**（脚注：gettext 库的一部分）做**初级的模板化**。
- 最复杂的一端有 **CoreOS 的 Prometheus Operator**（第 9 章简要提过），它会**完整地管理你的配置文件以及运行在 Kubernetes 上的 Prometheus 服务器**。

**exporter 与提供配置数据的守护进程应紧邻 Prometheus**

第 10 章提过：**exporter 应当紧挨着它所导出指标的应用**。对任何**为 Prometheus 提供配置数据的守护进程**（例如使用 File 服务发现，见第 130 页）也应采取同样做法。

> [!tip] 好处
> 让这类守护进程**跑在每个 Prometheus 旁边**，你就**只会受「跑 Prometheus 的那台机器出问题」的影响**，而不会受制于你依赖的、提供关键功能的其他机器。
> 脚注 16：这与「**每个应用实例**跑一个 StatsD exporter，而不是每个数据中心跑一个」的理由相同。

**测试配置变更**

由于 Prometheus 是 **pull 模式**，你的 target **不必知道、也不必关心**谁在监控它们。所以你可以**轻松拉起一台使用新配置的测试 Prometheus**。

> [!warning] 测试时请**移除**配置里的 Alertmanager 和 remote write 端点，以免污染生产。

##### 20.5.3 Networks and Authentication（p358）

Prometheus 被设计为**与被监控 target 在同一网络、能通过 HTTP 直接请求它们的指标**。这就是 **pull-based（拉模式）监控**，它带来的好处包括：

- `up` 能指示**一次抓取是否成功**；
- 可以**跑一台测试 Prometheus** 而不必配置所有 target 向它推送；
- 面对**突发的负载增长**有更多战术选择（见第 348 页「Managing Performance」）。

**如果你的网络里有 NAT 或防火墙挡路**：应**在其后跑一台 Prometheus 服务器**以便直接访问 target。也有其他选项：**PushProx、SSH 隧道**，或让 Prometheus 通过 **`proxy_url`** 配置字段使用代理。

> [!warning] 不要用 Pushgateway 来绕过网络架构（或更一般地，把 Prometheus 改造成推模式）
> 如第 71 页「Pushgateway」所述，**Pushgateway 是给服务级批处理作业在退出前推一次指标用的**。它**不是**为应用实例定期推送而设计的，而且你**绝不应该**把最终带 `instance` 标签的指标推到 Pushgateway。
> 这样滥用会：
> 1. **造成瓶颈**（脚注：理由与「每个应用实例一个 StatsD exporter 而非每个数据中心一个」相同）；
> 2. **样本的时间戳不正确**（会导致图上出现 artifacts）；
> 3. **丢掉 `up` 指标**，因此更难区分一个进程是**主动退出**还是**因故障而死**。
>
> 另外 **Pushgateway 没有任何过期旧数据的逻辑**——因为对服务级批处理作业而言，「某个 cronjob 上次运行是一个月前」并**不改变**该 cronjob 推送的「上次成功时间」指标的有效性。
>
> **Pull 是 Prometheus 最核心的东西；顺着它工作，而不是与它对抗。**

**服务端安全**

> [!warning] Prometheus 各组件目前**不提供任何服务端（service-side）安全支持**——即**所有服务都在纯 HTTP 下进行，没有认证、没有授权、没有 TLS 加密**。
> 原因与配置管理一样：做法太多，所以 Prometheus 选择**提供一个基础做法，让你在其上构建**。服务端安全的通常做法是**使用反向代理（如 nginx 或 Apache）**，它们都提供广泛的安全相关特性。
> 你可能还想让反向代理：
> - **阻断对 admin 和 lifecycle 端点的访问**，以防 **XSRF（跨站请求伪造）**；
> - 使用 **HTTP 头**来防 **XSS（跨站脚本）**。

| 标志 | 用途 |
|---|---|
| **`--web.external-url`** | 告诉 Prometheus 它对外可用的 URL，使 **Prometheus UI** 和**告警里的 generator URL** 正常工作 |
| **`--web.route-prefix`** | 若反向代理在转发前**改变了 HTTP path**，设为新路径的前缀 |

> [!note] Alertmanager **同样**有 `--web.external-url` 和 `--web.route-prefix` 标志。
> 虽然 Prometheus 和 Alertmanager **对外提供服务**时不支持认证，但它们**访问其他系统时支持**认证，包括：alerting、notification、多数服务发现机制、remote read、remote write、以及**抓取**（见第 146 页「How to Scrape」）。

#### 20.6 Planning for Failure（p359）

在分布式系统里，**失败是生活的一部分**。

> [!note] Prometheus 的两个「不做」
> 1. **不采用集群化设计来处理机器故障**——这类设计**很难做对**，而且**比非集群方案更不可靠的情况比你以为的更常见**。
> 2. **抓取失败后也不尝试回填（backfill）数据**——若抓取失败是因过载导致，那么等负载稍降时回填**只会导致过载再次发生**。**监控系统最好有可预测的负载，并且不加剧故障。**

**因此：一次抓取失败，`up` 对那次抓取就是 0，你的时间序列里会有一个空洞。但这不该让你担心。**

> [!tip] Prometheus 的取舍
> 一周之后（甚至更早），你**不会在乎**你采集的绝大多数样本——空洞也包括在内。
> 对监控而言，Prometheus 的立场是：**「监控总体可靠、可用」比「100% 准确」更重要**。对基于指标的监控，**99.9% 的准确度对多数用途已经足够**。
> **知道「延迟增加了 1 毫秒」比知道「这次增加到了 101.2 还是 101.3 ms」更有用。**
> 而且 **`rate` 对偶发的抓取失败是有韧性的**——只要你的 range **至少是抓取间隔的 4 倍**（见第 268 页「rate」）。

**第一个该问的问题：你的监控需要多可靠？**

> [!note] 如果你监控的系统只有 **99.9% 的 SLA**，那么**花时间精力去设计并维护一个 99.9999% 可用的监控系统是没有意义的**。就算你能建出来，**你的用户使用的互联网连接、以及 oncall 人员的响应，也都没有那么可靠**。

举例：在爱尔兰，用 SMS 寻呼很常见（通常快、便宜、可靠）。但**每一年有几个小时它会彻底卡住**——当全国人民互祝新年快乐的时候。这使得它**一年最多 99.95% 可靠**。你当然可以准备应急方案（备用寻呼设备、升级到二线 oncall），但**时间在一点点流逝**。如第 294 页「for」所述：**如果有个问题需要在 5 分钟内解决，你应该把它自动化，而不是指望 oncall 工程师能及时处理好。**

**可靠告警**

- 若某台 Prometheus 因故死掉，你应当让它**自动重启**，除 `for` 状态被重置（见第 294 页）外，**中断应当很小**（脚注：为此作者建议你**把关键告警设计成能在一台全新的 Prometheus 上一小时内（甚至更快）跑起来**）。
- 但若 **Prometheus 所在机器死了且 Prometheus 无法重启**，在换机器之前你**不会有告警**。若你用 **Kubernetes 这类集群调度器**，可以预期这会**很快发生**，也许就足够了（脚注：若使用 EBS 这类网络存储，Prometheus 甚至可能带着上一次运行的数据继续）。若更换是**更手工的流程**，这大概**不可接受**。

**消除单点故障（SPOF）：跑两台相同的 Prometheus**

只要其中**任意一台**在跑，你就有告警；而 **Alertmanager 会自动去重**，因为两条告警的**标签完全相同**。

但第 303 页说过**每个 Prometheus 都应有唯一的 external labels**。为维持该约束，可以用 `alert_relabel_configs`（见第 302 页「Configuring Alertmanagers」）：

```yaml
global:
  external_labels:
    region: dublin1
alerting:
  alertmanagers:
   - static_configs:
      - targets: ['localhost:9093']
  alert_relabel_configs:
    - source_labels: [region]
      regex: (.+)\d+
      target_label: region
```

这会在把告警发给 Alertmanager **之前**把 `dublin1` 里的 `1` 去掉。第二台 Prometheus 的 region external label 则是 `dublin2`。

> [!note] 为什么 external labels 必须全局唯一
> 这样在「多 Prometheus + remote write 或 federation」的设置里，**来自不同 Prometheus 的指标不会冲突**。
> **即使在完美条件下，不同 Prometheus 也会看到略有差异的数据**，这可能被**误判为计数器重置**；在非最优条件下（如**网络分区**），你的各冗余 Prometheus 可能看到**截然不同**的信息。

**仪表盘 / federation / remote write 的可靠性**

> [!warning] 没有通用办法能从不同 Prometheus「自动合成正确的数据」
> 让 Grafana 或 federation **走负载均衡器**会导致 **artifacts**。
> 作者建议**走捷径**：**只从其中一台 Prometheus 做仪表盘 / 联邦 / remote write**；**如果它挂了，就接受这个空洞**。在极少数情况下若该空洞覆盖了你在意的时间段，你**总可以手工去另一台 Prometheus 里看数据**。

**全局 Prometheus 的取舍不同**

由于全局 Prometheus **跨故障域监控**，例如某数据中心发生大规模停电时，**全局服务器可能宕机数小时甚至数天**。这对数据中心级 Prometheus 没问题（因为它们也没在跑，它们本要监控的东西也没在跑）。

> [!tip] **建议：始终至少运行两台位于不同数据中心的全局 Prometheus**，并在仪表盘上让**所有全局服务器的图都可用**；remote write 同理（脚注：全局 Prometheus 位于联邦层级顶端，通常没有东西从它们联邦）。
> **解读来自不同来源的数据，是使用仪表盘的人的责任。**

##### 20.6.1 Alertmanager Clustering（p362）

你会希望为**整个组织运行一套集中式 Alertmanager**，这样：

- 所有人**只有一个地方**查看告警和 silences；
- 你能**最大程度**享受告警分组的好处。

除非规模很小，否则你会用到 Alertmanager 的**集群（clustering）特性**。

> [!info] 建议复习原书图表：第 362 页 - 图 20-2 Clustering architecture for the Alertmanager
> **核心结论**：Alertmanager 集群**不是**共识（consensus）型设计——各节点之间通过 **gossip** 同步「通知已发送」与「silence」信息。只要你的 Prometheus **能连通至少一个**能成功发通知的 Alertmanager，通知就能送达。

| 要点 | 说明 |
|---|---|
| gossip 实现 | 使用 **Hashicorp 的 memberlist**（脚注：0.15.0 之前 Alertmanager 用的是 Weaveworks Mesh 库） |
| 设计类型 | **非共识设计**，因此**不需要奇数个 Alertmanager**。这是一个 **AP（Availability + Partition-tolerant）** 设计 |
| 分区时 | 出现网络分区等罕见问题时**可能收到重复通知**——但**那总比完全收不到通知好** |
| 本地持久化 | 除了 gossip，Alertmanager **还会在本地磁盘上存数据**，所以**即使非集群部署，重启 Alertmanager 也不会丢状态** |

**集群的工作方式**

1. **每个 Prometheus 必须把告警发给每一个 Alertmanager**（否则集群不工作）。
2. Alertmanager 们**给自己排序**：
   - **第一个** Alertmanager 正常发送通知，若成功就 **gossip** 出去「通知已发送」；
   - **第二个** Alertmanager 在发送前有**一小段延迟**；若它**没有收到**第一个已发送的 gossip，它就自己发；
   - **第三个**延迟**稍长一些**，以此类推。
3. 所有 Alertmanager 的 `alertmanager.yml` **应当完全相同**；若不同，**最坏情况也只是发出重复通知**。

在 0.15.0 上，两台机器 `foo` 和 `bar` 的启动方式：

```bash
# On the machine foo
alertmanager --cluster.peer bar:9094
# On the machine bar
alertmanager --cluster.peer foo:9094
```

> [!tip] 怎么验证集群工作
> 最简单的方法：**在一个 Alertmanager 上创建一个 silence，看它是否出现在另一个 Alertmanager 上。**
> 另外，Alertmanager 的 **Status 页面**会列出集群的所有成员。

##### 20.6.2 Meta- and Cross-Monitoring（p363）

至此我们监控了很多不同类型的系统，但**还没监控「你的监控系统」本身**。

- **让每台 Prometheus 抓取自己**是相当标准的做法——但**当那台 Prometheus 出问题时这帮不上忙**。
- **如何监控你的监控**，称为 **meta-monitoring（元监控）**。

**元监控的通用做法**

| 层级 | 做法 |
|---|---|
| 数据中心级 | **每个数据中心有一台 Prometheus 监控该数据中心里的所有其他 Prometheus**。它**不必是专用服务器**（Prometheus 被监控起来相当便宜）；即使每个团队完全自己负责跑自己的 Prometheus，**把元监控作为集中共享服务提供仍然是明智的** |
| 全局级 | 一台**全局 Prometheus** 抓取所有各数据中心的元监控 Prometheus，很可能**既抓 `/metrics`，又联邦关于组织内所有 Prometheus 的聚合指标** |

**那谁来监控全局 Prometheus？**

这就是 **cross-monitoring（交叉监控）**：**Prometheus 服务器互相监控**，而不是通常元监控层级里那种「上层监控下层」。

- 通常你有**两台全局 Prometheus 互相抓取对方的 `/metrics`**，并在对方宕机时告警；
- 你也可以让**数据中心级 Prometheus 对全局 Prometheus 告警**（脚注：这么多告警都准备在全局 Prometheus 宕机时 firing，你应当**确保它们有相同的标签**，以便在 Alertmanager 处**自动去重**。一种做法是显式加一个 `datacenter: global` 告警标签，以**阻止**数据中心 Prometheus 的 `datacenter` external label 生效）。

> [!warning] 最坏情况：一个 bug 同时干掉你所有的 Prometheus
> 即使有以上元监控与交叉监控，你**仍然依赖 Prometheus 来监控 Prometheus**。在绝对最坏情况下，**一个 bug 可能同时干掉你所有的 Prometheus**，所以**明智的做法是部署能捕捉这种情况的告警**。
>
> **一种方案：端到端告警测试。** 一条**永远 firing** 的告警会持续通过你的寻呼服务商发出通知，喂给一个 **dead man's switch（死人开关）**。若该开关**太久没收到通知**，它就来寻呼你（脚注：**最好不要只走你常用的寻呼服务商**，因为那可能正是坏掉的那个）。这会**同时测试你的 Prometheus、Alertmanager 和寻呼服务商**。

> [!tip] 别忘了
> 设计元监控时，**不要忘记抓取其他监控相关组件**，例如 **Alertmanager**、以及 **Blackbox / SNMP 类 exporter 的 `/metrics`**。

##### 20.6.3 Managing Performance（p364）

除非你的设置特别小且不变化，否则**遇到性能问题更多是「何时」而不是「是否」**。

- 如第 93 页「Cardinality」等处所述，**高基数指标很可能是你遇到的性能问题的主要原因**。
- 你也可能遇到**记录规则和仪表盘使用了过于昂贵的查询**，例如第 215 页「Histogram」提到的**使用长时长区间向量**的那些。可以用第 295 页图 17-1 的 **Rules 状态页**找出昂贵的记录规则。

**Detecting a Problem（p364）**

Prometheus 暴露了各种**关于自身性能**的指标，所以你不必只靠「发现仪表盘变慢了」。虽然指标的名字和含义**会随版本变化**，但一个指标**彻底消失**是不常见的。

| 指标 | 含义 / 用途 |
|---|---|
| `prometheus_rule_group_iterations_missed_total` | 表明某些规则组**求值耗时过长** |
| `prometheus_rule_group_last_duration_seconds` vs `prometheus_rule_group_interval_seconds` | 对比两者可以告诉你是**哪个组有问题**，以及**是否是近期行为变化** |
| `prometheus_notifications_dropped_total` | 表明与 Alertmanager 通信有问题 |
| `prometheus_notifications_queue_length` 接近 `prometheus_notifications_queue_capacity` | 你可能**开始丢告警** |
| `prometheus_sd_file_read_errors_total`、`prometheus_sd_ec2_refresh_failures_total` 等 | 每种服务发现机制都有自己的错误指标，**关注你所用 SD 机制的计数器** |
| `prometheus_rule_evaluation_failures_total`、`prometheus_tsdb_compactions_failed_total`、`prometheus_tsdb_wal_corruptions_total` | 表明**存储层**出了问题。最坏情况下你总可以**停掉 Prometheus、删除（或改名）存储目录、再启动** |

**Finding Expensive Metrics and Targets（p365）**

如第 231 页「by」所述，可以用：

```promql
topk(10, count by(__name__)({__name__=~".+"}))
```
找出**基数高的指标**。也可以**按 job 聚合**，找出哪些应用产生了最多时间序列。

> [!warning] 这些查询**可能非常昂贵**（会触及每一条时间序列），因此**应谨慎使用**。

**更便宜的替代：Prometheus 为每个 target 的每次抓取额外加的三个样本**（除 `up` 之外）：

| 指标 | 含义 |
|---|---|
| `scrape_samples_scraped` | 该 `/metrics` 上的**样本数**。**每个 target 只有一条时间序列**，因此比上面的 PromQL 表达式**便宜得多** |
| `scrape_samples_post_metric_relabeling` | 类似，但**排除**被 `metric_relabel_configs` 丢弃的样本 |
| `scrape_duration_seconds` | 该次抓取**耗时**。可用于检查是否发生超时（若它接近 timeout 值），或作为 **target 正在过载**的指示 |

**Hashmod（p365）**

如果你的 Prometheus 被抓取数据压得**连查询都跑不动**，有一种办法**只抓取 target 的一个子集**：另一个 relabel 动作 **`hashmod`**——**计算某个标签的哈希并取模**。配合 `drop` relabel 动作，可以抓取**任意 10%** 的 target：

```yaml
scrape_configs:
 - job_name: my_job
   # Service discovery etc. goes here.
   relabel_configs:
    - source_labels: [__address__]
      modulus:       10
      target_label:  __tmp_hash
      action:        hashmod
    - source_labels: [__tmp_hash]
      regex:         0
      action:        keep
```

- 只抓 10% 的 target，你就能**拉起一台测试 Prometheus** 并找出**是哪个指标**的锅。
- 若只有**部分** target 有问题，可以把 `regex` 改成 `1`、`2`……直到 `9`，来**换一批** 10% 的 target。

**Reducing Load（p366）**

一旦定位到昂贵指标，你有几个选项：

1. **首先**：尝试**在源码里修复**该指标以降低其基数。
2. 等待修复期间，有几种**战术选项**：
   - **在摄入时用 `metric_relabel_configs` 丢弃该指标**：

```yaml
scrape_configs:
 - job_name: some_application
   static_configs:
    - targets:
      - localhost:1234
   metric_relabel_configs:
    - source_labels: [__name__]
      regex: expensive_metric_name
      action: drop
```

> [!note] 这**仍然会**通过网络传输并解析该指标，但**比摄入到存储层便宜**（脚注：Java 和 Python 客户端支持用 URL 参数只取特定时间序列，如 `/metrics?metric[]=process_cpu_seconds_total`。这对自定义 collector 不一定总有效，但若你只想要少量特定指标，能**在抓取双方都省下大量资源**）。

   - 若**某些应用**特别成问题，也可以用 relabelling **丢弃这些 target**。
   - **最后一个选项：增大** Prometheus 的 `scrape_interval` 和 `evaluation_interval`。这能为你争取一些喘息空间，但请记住：**把这些增大到 2 分钟以上并不实际**；而且**改变抓取间隔可能破坏一些依赖其特定值的 PromQL 表达式**。

3. **`sample_limit`**：scrape config 里还有一个选项。若**经过 `metric_relabel_configs` 之后**的样本数（脚注：即 `scrape_samples_post_metric_relabeling` 的值）**高于 `sample_limit`**，则该次抓取**失败**且样本**不被摄入**。

> [!tip] `sample_limit` 的定位
> **默认禁用**，但可作为**紧急泄压阀**：当你的某个 target **基数爆炸**时（例如加了一个把客户标识符当标签的指标）使用。
> **这不是一个需要微观管理的设置，也不要试图在它之上构建某种配额系统**；如果你要用它，**选一个宽松的、很少需要上调的单一值**。
> 作者建议：**在你的 Prometheus 里留足缓冲空间**，以便应对**中等程度的基数和 target 突增**。

**Horizontal Sharding（p367）**

如果你遇到的扩展挑战来自 **instance 基数**（而非插桩标签基数），可以用你在第 349 页「Hashmod」看到的 `hashmod` relabel 动作**水平分片（horizontally shard）** Prometheus。

> [!note] 这通常**只在你有几千个同类型应用的 target 时才需要**——因为**垂直分片是扩展 Prometheus 简单得多的方式**（见第 333 页「Growing Prometheus」）。

做法：**一台 master Prometheus + 若干台 scraping Prometheus**，每台 scraper 抓取 target 的一个子集：

```yaml
global:
  external_labels:
    env: prod
    scraper: 2
scrape_configs:
 - job_name: my_job
   # Service discovery etc. goes here.
   relabel_configs:
    - source_labels: [__address__]
      modulus:       4
      target_label:  __tmp_hash
      action:        hashmod
    - source_labels: [__tmp_hash]
      regex:         2 # This is the 3rd scraper.
      action:        keep
```

- 从 `modulus` 可以看出共有 **4 个 scraper**。**每个 scraper 应有唯一的 external label**，再加上 master Prometheus 的 external labels。
- master Prometheus 可以用 **Prometheus 自身的 remote read 端点**透明地从各 scraper 拉数据：

```yaml
global:
  external_labels:
    env: prod
remote_read:
 - url: http://scraper0:9090/api/v1/read
   read_recent: true
 - url: http://scraper1:9090/api/v1/read
   read_recent: true
 - url: http://scraper2:9090/api/v1/read
   read_recent: true
 - url: http://scraper3:9090/api/v1/read
   read_recent: true
```

> [!note] `read_recent: true` 的作用
> remote read 有一个优化：它会**尽量不去读自己本地应该已有的数据**——这在配合 remote write 使用长期存储时是合理的。**`read_recent: true` 会禁用这个优化。**
> 由于 external labels，**来自每个 scraper 的指标都会带一个 `scraper` 标签**标明来源。

> [!warning] 与 federation 相同的所有注意事项都适用
> 第 334 页「Going Global with Federation」的所有注意事项在这里同样适用。
> **这不是「让一台 Prometheus 透明访问你所有 Prometheus」的方式。事实上，这恰恰是「用一条昂贵查询一次性搞挂你全部监控」的好办法。**
> 使用它时，**最好在 scraper 内部尽量做聚合**（遵循第 280 页「Reducing Cardinality」），以减少 master 需要从 scraper 拉取的数据量。
> 另外：**scraper 数量要给得慷慨些，目标是几年才需要增加一次**；真要增加时，**至少翻倍**，以免很快又要再加。

#### 20.7 Managing Change（p368）

随着时间推移，你会发现**由于系统架构变化，你需要改变 target 标签的结构**：

- 哪些应用承载用于容量规划的指标，会随应用的**自然拆分与合并**而变化；
- 指标会**随版本出现和消失**。

你**可以**选择用 `metric_relabel_configs` **重命名指标**、把新的层级**塞进**你既有的 target 标签里。但**随着时间推移，你会发现这些 tweak 和 hack 不断累积，最终造成的困惑，比你想通过「保持原样」来避免的困惑更多**。

> [!tip] 作者的建议
> **接受这类变化是系统演进的自然组成部分**——就像抓取失败造成的空洞一样，**事后你通常发现自己并不那么在乎旧名字**。
>
> 但**长期流程（如容量规划）确实在乎历史**。所以**至少要记录下指标名随时间的变化**，并且**如果变化频繁到手工管理不过来**，可以考虑在全局 Prometheus 里采用第 282 页「Rules for APIs」的做法。

> [!note] 本章小结
> 本章你学到了：如何规划一次 Prometheus 部署、**以什么顺序**为系统添加 Prometheus 监控、**如何架构和运行** Prometheus，以及**性能问题出现时如何处理**。

#### 20.8 Getting Help（p369）

即使读到这里，你仍可能有本书未覆盖的问题。可以提问的地方：

| 渠道 | 说明 |
|---|---|
| **IRC** | Prometheus 项目的主要沟通方式；`irc.freenode.net` 上的 **#prometheus** 频道是问使用问题的好地方 |
| **prometheus-users 邮件列表** | 同样可用于用户问题 |
| **StackOverflow 上的 Prometheus tag** | 非官方渠道 |
| **PrometheusMonitoring subreddit** | 非官方渠道 |
| **商业支持** | Prometheus Community 页面上列有若干提供商业支持的公司和个人，包括作者的公司 **Robust Perception** |

> [!quote] 作者结语
> 我希望你觉得本章以及前面所有章节有用，并且 **Prometheus 能通过基于指标的监控让你的生活更轻松**。

> [!question] 第 20 章自测
> 1. 作者推荐的 Prometheus 推广五步顺序是什么？为什么**不要**一上来就全面插桩？
> 2. 为什么推荐「每个团队跑自己的 Prometheus」？这与**基数**治理有什么关系？
> 3. 什么是垂直分片？为什么说它是扩展 Prometheus 最好的方式？
> 4. federation 的三条禁令是什么？不该滥用 federation 的四个理由（可靠性 / 扩展性 / 抓取模型 / 语义）分别是什么？
> 5. `/federate` 端点的入参、返回语义、以及为什么要用 `honor_labels`？external labels 在联邦中起什么作用？
> 6. 「所有指标不在一个 Prometheus 里，怎么知道指标在哪」这个问题在实践中为什么不是问题？
> 7. 长期存储两种方案？snapshot / delete API 分别怎么调用，需要什么标志？
> 8. remote write / read 的作用？`write_relabel_configs` 的用途？为什么每个 Prometheus 必须有唯一 external labels？
> 9. 为什么作者说「集群化并不自动等于更好」？集群存储成本大约是 Prometheus 的几倍，为什么？
> 10. 容量估算：2 bytes/sample、默认 15 天保留、100,000 samples/s 约要多少磁盘？内存经验起点是什么？CPU / 网络 / fd 呢？
> 11. 为什么 NFS（含 EFS）明确不被支持？
> 12. 为什么 Prometheus 规则文件只能来自磁盘？`--web.external-url` 与 `--web.route-prefix` 分别解决什么问题？
> 13. 为什么不能用**Pushgateway**绕过网络架构？（三个后果）
> 14. 抓取失败会怎样？为什么作者说不必担心？对基于指标的监控，多少准确度够用？
> 15. 两台相同 Prometheus 如何消除 SPOF？Alertmanager 为什么能自动去重？如何在保持 external labels 唯一的同时让告警去重？
> 16. 仪表盘 / federation / remote write 的可靠性建议是什么？全局 Prometheus 为什么要至少两台、位于不同数据中心？
> 17. Alertmanager 集群是共识设计吗？需要奇数个节点吗？工作方式（排序 + 延迟 + gossip）？怎么验证集群工作？
> 18. 元监控与交叉监控分别是什么？dead man's switch 解决什么问题？
> 19. 排查性能问题要看哪些 Prometheus 自身指标？`scrape_samples_scraped` / `scrape_samples_post_metric_relabeling` / `scrape_duration_seconds` 分别是什么？
> 20. `hashmod` + `keep` 怎么用来抓取 10% target？降载的几种手段？`sample_limit` 的定位？
> 21. 水平分片与垂直分片各自的适用场景？`read_recent: true` 是做什么的？

### 附录：原书索引（未展开）

原书第 371 页起为 **Index**（按 Symbols / A–Z 排列的术语索引），共约 15 页（PDF p371–386），**无新增知识点**，此处不展开。

> [!question] 全书总自测（跨章节综合）
> 1. 一个 Counter 从暴露到最终出现在告警通知里，中间经过了哪些环节？（exporter → 抓取 → relabelling → TSDB → PromQL → 记录/告警规则 → Alertmanager → 通知）
> 2. 说出 5 个你会在生产里立刻用上的 PromQL 惯用法，并解释为什么那样写。
> 3. 全书反复出现的三条铁律是什么？（先 rate 再 sum、最后一步才除法/分位数、range ≥ 4×scrape interval）

## 复习检查清单

> [!tip] 按「能否不看书写出来」自查
> - [ ] 能画出 Prometheus 的整体架构，并说明每一块（client library / exporter / 服务发现 / 抓取 / 存储 / 仪表盘 / 记录规则 / 告警 / Alertmanager / 长期存储）的职责
> - [ ] 能说清**为什么 Prometheus 采用 pull 模型**，以及 Pushgateway 的正确与错误用法
> - [ ] 能说出 4 种指标类型的**适用场景、陷阱、以及各自该怎么聚合**
> - [ ] 能写出 exposition format 的一个完整示例，并知道 `promtool check-metrics` 检查什么
> - [ ] 能解释**基数**（cardinality）为何是 Prometheus 的天敌，以及在哪些环节可以治理它
> - [ ] 能写出 `relabel_configs` 与 `metric_relabel_configs` 的差别，以及 `keep` / `drop` / `replace` / `labelmap` / `labeldrop` / `labelkeep` / `hashmod` 各自的作用
> - [ ] 能独立写出一个 `prometheus.yml`，包含 `global`、`rule_files`、`alerting`、`scrape_configs`、服务发现与 relabelling
> - [ ] 能对 k8s 场景说出 node / service / endpoints / pod / ingress 五种 SD 角色，以及 cAdvisor 与 kube-state-metrics 的分工
> - [ ] 能写出并解释：瞬时向量 vs 区间向量、4 种 matcher、`offset`、stale marker
> - [ ] 能背出 11 个聚合操作符，并说清 `without` vs `by`、`ignoring` vs `on`
> - [ ] 能解释 one-to-one / many-to-one(`group_left`) / many-to-many(逻辑运算符) 三种向量匹配
> - [ ] 能说清 `rate` / `increase` / `irate` 的差别与各自适用场景，以及外推规则
> - [ ] 能写出 `histogram_quantile` 的正确用法与两条硬性前提
> - [ ] 能按 `level:metric:operations` 约定命名一条记录规则，并一眼看出「average of average」的错误
> - [ ] 能写出一条带 `for`、`labels`、`annotations` 模板的告警规则
> - [ ] 能画出 Alertmanager 的路由树匹配流程，并解释 `group_by` / `group_wait` / `group_interval` / `repeat_interval`
> - [ ] 能说清 inhibition 与 silence 的差别、以及 `send_resolved` 的风险
> - [ ] 能给出容量估算的数字链（samples/s → bytes/sample → 磁盘 / 内存 / CPU / 网络）
> - [ ] 能列出排查 Prometheus 性能问题的完整路径（指标 → 昂贵指标 → 降载手段）

## 相关笔记

- **Prometheus** — 本笔记的主实体；与 **PromQL**、**Alertmanager** 一起构成监控体系三件套
- **PromQL** — 第 13–16 章；瞬时/区间向量、聚合、二元运算、函数
- **Alertmanager** — 第 19 章；路由树、分组、节流、抑制、静默、集群
- **Relabelling** — 第 8 章；`relabel_configs` vs `metric_relabel_configs`
- **服务发现** — 第 8–9 章；static / file / Consul / EC2 / Kubernetes
- **基数** — 全书贯穿的性能主线；标签设计、sample_limit、hashmod 都围绕它
- **Counter** / **Gauge** / **Summary** / **Histogram** — 4 种指标类型与各自聚合套路
- **Pushgateway** — 服务级批处理作业专用，绝不用于应用实例
- **标签** — instrumentation label vs target label；PromQL 眼中二者平等
- **pull-based** — Prometheus 的核心；不要用 Pushgateway 绕开它
- **插桩** — 第 3–4 章；RED 指标、SLAs 与分位数
- **Grafana** — 第 6 章；Graph / Singlestat / Table 面板与模板变量
- [[Kubernetes]] — 第 9 章；cAdvisor、kube-state-metrics、Prometheus Operator
- **Node Exporter** — 第 7 章；collector 逐个拆解
- **Blackbox Exporter** — 第 10 章；ICMP / TCP / HTTP / DNS 探测与 `probe_success`
- **联邦** — 第 20 章；`/federate` 只拉聚合指标
- **远程读写** — 第 20 章；remote read / write 与长期存储
- **SLA** — 分位数、错误预算与告警阈值的关系
