---
title: Storm
source: "67dfed57c745f477.txt; b85db1c3c7ab94be.txt; f2a41ec705040c35.txt; 28084c09d647f4ca.txt; 0d623605a8cfa31b.txt; 1c9245aad4896df2.txt"
author: ""
tags:
  - 大数据/流式计算
  - Storm/实时计算
  - Storm/Trident
  - 分布式系统
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 85495
---

# Storm

> [!abstract] 全书主线
> 一条主线：**用 **拓扑**（topology）把「无限数据流」切成可并发、可容错的计算图**。
> - 第 1 章回答「**怎么写**」——**Spout** 产 tuple、**Bolt** 算 tuple、**数据流分组** 决定 tuple 去哪、**acker** + **tuple tree** 保证不丢。
> - 第 2 章回答「**跑在哪**」——**Nimbus** / **Supervisor** / [[ZooKeeper]] 三件套，YAML 配置 + supervisord 守护。
> - 第 3-4 章回答「**怎么写得更好**」——**Trident** 用 batch + State 把"恰好一次"封装掉，再落到 [[Kafka]] 日志趋势分析实战。
> - 第 6-7 章是**两个专项实战**：递归式 AI 博弈树（井字棋）与整合 **Druid** 做实时 OLAP。
>
> 全书隐藏主角是 **tuple 的可靠性**：从 `emit(values, msgId)` 到 `ack val` 异或、再到 Trident 的 txid + preValue，**"不重复、不丢失"是 Storm 全部复杂度的来源**。

> [!warning] 合并组说明
> 本笔记由 6 份语料合并而成（第 1、2、3、4、6、7 章）。**第 5 章语料缺失**，见文末「未纳入源文件」。
> 另有两组**编号与本书冲突**的补充内容（一致性事务、DRPC），来自第 1 章语料尾部，已单列「附录」保留原编号，未与本书第 6/7 章混淆。

---

## 目录概览

| 章节 | 主题 | 一句话核心 |
|---|---|---|
| 第 1 章 | 初始 Storm | tuple / Spout / Bolt / 数据流分组 / 可靠性（acker 异或树） |
| 第 2 章 | 配置 Storm 集群 | nimbus + supervisor + ZooKeeper，storm.yaml，supervisord 托管 |
| 第 3 章 | Trident 和传感器数据 | batch 化 + filter/function/aggregator + State 三种事务语义 |
| 第 4 章 | 实时趋势分析 | Logback→Kafka→Trident→**EWMA** 滑动平均→阈值告警 |
| 第 6 章 | 人工智能 | 用两个 Trident 拓扑 + 内存队列实现井字棋极小极大递归 |
| 第 7 章 | 整合 Druid | 用可配置聚合维度 + Druid 列存做实时金融分析 |
| 附录 A | 一致性事务（原文「第6章」） | 强顺序流 → 强顺序 batch → CoordinateBolt → Transactional Topology |
| 附录 B | Storm **DRPC**（原文「第7章」） | DRPC Server + LinearDRPCTopologyBuilder，请求-响应式并行计算 |

## 正文

### 第 1 章 初始 Storm

> [!tip] 本章定位
> 全书的 API 地基章。**必须能徒手写出一个 WordCountTopology**：4 个组件（spout + 3 bolt）、4 个 grouping、以及可靠性三件套（`msgId` / 锚定 / `ack`）。
> 复习优先级：**1.5 数据流分组 > 1.6 可靠性 > 1.4 并发 > 1.3 代码**。

#### 1.1 Storm topology 的组成部分：Stream、spout 和 bolt（1.1）

- Storm 的分布式计算结构称为 **拓扑（topology）**，由三要素组成：**stream（数据流）**、**spout（数据流的生成者）**、**bolt（运算）**。

```
数据源
spout --------->|---------> bolt ----|
                |---------> bolt ----|---> bolt
                           |---------> bolt
```

| 对比 | Hadoop | Storm |
|---|---|---|
| 计算单元 | **Job** | **Topology** |
| 生命周期 | 有明确的**起始和终止** | **一直运行下去**，除非进程被杀死或取消部署（un-deploy） |

> [!note] 核心考点
> "Topology 常驻不停止" 是 Storm 与 MapReduce 最本质的区别，也决定了它**没有"跑完收工"这回事**——所以才有第 2 章的 supervisord 守护、第 1.6 节的超时重发。

##### 1.1.1 stream

- Storm 的**核心数据结构是 tuple**：一个包含**一个或多个键值对**的列表。
- **Stream** = 由**无限制的 tuple** 组成的序列（unbounded sequence）。

##### 1.1.2 spout

- spout 代表 topology 的**主要数据入口**，充当**采集器**角色：连接数据源 → 转换成 tuple → 作为数据流发射。
- **spout 通常不实现业务逻辑**，因此可以在多个 topology 中复用。

##### 1.1.3 bolt

- bolt = 计算程序中的**运算或函数**：一个或多个数据流作为输入 → 运算 → **选择性**输出一个或多个数据流。
- bolt 可以订阅多个由 **spout 或其他 bolt** 发射的数据流 → 由此建立**复杂的数据流转换网络**。
- **bolt 的典型功能**（背下来）：
  1. 过滤 tuple
  2. 连接（join）和聚合操作（agg）
  3. 计算
  4. 数据库读写

#### 1.2 单词计数 topology 的数据流（1.2）

- 单词计数 topology = **1 个 spout + 下游 3 个 bolt**：

```
spout ----> 语句分割(bolt) ----> 单词计数(bolt) ----> 上报(bolt)
```

##### 1.2.1 语句生成 spout

- 向后发射**单值 tuple** 组成的数据流，键名 `sentence`，键值是字符串。

```json
{"sentence": "my dog has fleas"}
```

- spout 会**一直循环**把每句话作为 tuple 发射。

##### 1.2.2 语句分割 bolt

- 订阅 sentence spout 发射的 tuple 流；每收到一个 tuple，取 `sentence` 字段的语句，按空格拆成单词，**每个单词向后发射一个 tuple**：

```json
{"word": "my"}
{"word": "dog"}
{"word": "has"}
{"word": "fleas"}
```

##### 1.2.3 单词计数 bolt

- 订阅语句分割 bolt 的输出，用 `HashMap` 保存每个单词的出现次数；每收到一个 tuple 计数 +1，并**向后发射该单词的当前计数**：

```json
{"word": "dog", "count": 5}
```

##### 1.2.4 上报 bolt

- 职责单一：**打印**单词计数 bolt 的输出（终结 bolt，不发射任何流）。

#### 1.3 实现单词计数 topology（1.3）

##### 1.3.1 Storm 本地模式（1.3 引言）

- **本地模式在一个 JVM 实例中模拟完整 Storm 集群**（`LocalCluster`）。
- 用途：开发调试。提交到本地：`cluster.submitTopology(name, config, builder.createTopology())`；提交到远程：`StormSubmitter.submitTopology(...)`。

> [!warning] 易错点
> 本地模式始终只有 **1 个 JVM**，所以在本地模式里**增加 worker 数量不会提速**（见 1.4.2）。

##### 1.3.2 实现语句生成 spout：SentenceSpout

```java
/**
 * BaseRichSpout 是 ISpout 接口和 IComponent 接口的一个实现，对接口方法提供默认实现。
 */
public class SentenceSpout extends BaseRichSpout {

    private SpoutOutputCollector collector;
    private String[] sentences = {
        "my dog has fleas",
        "i like cold beverages",
        "the dog ate my homework",
        "don't have a cow man",
        "i don't think i like fleas"
    };
    private int index = 0;

    /** IComponent 定义：告诉 Storm 该组件会发射哪些数据流，每个流的 tuple 含哪些字段 */
    public void declareOutputFields(OutputFieldsDeclarer declarer) {
        declarer.declare(new Fields("sentence"));
    }

    /** ISpout 定义：spout 初始化时调用；本例只需保存 collector 引用 */
    public void open(Map config, TopologyContext context,
            SpoutOutputCollector collector) {
        this.collector = collector;
    }

    /** spout 核心方法：向输出 collector 发射 tuple */
    public void nextTuple() {
        this.collector.emit(new Values(sentences[index]));
        index++;
        if (index >= sentences.length) {
            index = 0;
        }
        Utils.waitForMillis(1);
    }
}
```

| 方法 | 来源接口 | 作用 |
|---|---|---|
| `declareOutputFields` | `IComponent` | 声明输出流的字段名 |
| `open` | `ISpout` | 初始化；`Map` 是 Storm 配置，`TopologyContext` 提供组件上下文，`SpoutOutputCollector` 提供发射方法 |
| `nextTuple` | `ISpout` | 主循环，Storm 反复调用它取数据 |

##### 1.3.3 实现语句分割 bolt

```java
public class SplitSentenceBolt extends BaseRichBolt {
    private OutputCollector collector;

    /** IBolt 定义：bolt 初始化时调用，可用来准备数据库连接等资源 */
    public void prepare(Map config, TopologyContext context, OutputCollector collector) {
        this.collector = collector;
    }

    /** IBolt 定义：每收到一个 tuple 调用一次 */
    public void execute(Tuple tuple) {
        String sentence = tuple.getStringByField("sentence");
        String[] words = sentence.split(" ");
        for (String word : words) {
            this.collector.emit(new Values(word));
        }
    }

    public void declareOutputFields(OutputFieldsDeclarer declarer) {
        declarer.declare(new Fields("word"));
    }
}
```

##### 1.3.4 实现单词计数 bolt

```java
public class WordCountBolt extends BaseRichBolt {
    private OutputCollector collector;
    private HashMap<String, Long> counts = null;   // 注意：声明处为 null

    public void prepare(Map config, TopologyContext context, OutputCollector collector) {
        this.collector = collector;
        this.counts = new HashMap<String, Long>(); // 在 prepare() 中实例化
    }

    public void execute(Tuple tuple) {
        String word = tuple.getStringByField("word");
        Long count = this.counts.get(word);
        if (count == null) { count = 0L; }
        count++;
        this.counts.put(word, count);
        this.collector.emit(new Values(word, count));
    }

    public void declareOutputFields(OutputFieldsDeclarer declarer) {
        declarer.declare(new Fields("word", "count"));
    }
}
```

> [!warning] 高频易错点：为什么必须在 `prepare()` 里 new，不能在构造函数里 new
> 发布 topology 时，**所有 bolt/spout 组件会先被序列化，再通过网络发送到集群**。
> 若在**序列化之前**实例化了**不可序列化**的实例变量 → 抛 `NotSerializableException` → **topology 部署失败**。

##### 1.3.5 实现上报 bolt

```java
public class ReportBolt extends BaseRichBolt {
    private HashMap<String, Long> counts = null;

    public void prepare(Map config, TopologyContext context, OutputCollector collector) {
        this.counts = new HashMap<String, Long>();
    }

    public void execute(Tuple tuple) {
        String word = tuple.getStringByField("word");
        Long count = tuple.getLongByField("count");
        this.counts.put(word, count);
    }

    /** 只接收 tuple，不发射任何数据流，因此 declareOutputFields 为空 */
    public void declareOutputFields(OutputFieldsDeclarer declarer) {
        // this bolt does not emit anything
    }

    /** IBolt 定义：Storm 在终止一个 bolt 之前调用，用于释放文件句柄/数据库连接 */
    @Override
    public void cleanup() {
        System.out.println("--- FINAL COUNTS ---");
        List<String> keys = new ArrayList<String>();
        keys.addAll(this.counts.keySet());
        Collections.sort(keys);
        for (String key : keys) {
            System.out.println(key + " : " + this.counts.get(key));
        }
        System.out.println("--------------");
    }
}
```

> [!warning] 反直觉结论
> `cleanup()` **在 Storm 集群上运行时是不可靠的，不能保证会执行**（只有本地模式基本能跑到）。
> 所以**不要**把"必须发生的收尾逻辑"（落库、刷盘）写在 `cleanup()` 里。

##### 1.3.6 实现单词计数 topology

```java
public class WordCountTopology {
    private static final String SENTENCE_SPOUT_ID = "sentence-spout";
    private static final String SPLIT_BOLT_ID     = "split-bolt";
    private static final String COUNT_BOLT_ID     = "count-bolt";
    private static final String REPORT_BOLT_ID    = "report-bolt";
    private static final String TOPOLOGY_NAME     = "word-count-topology";

    public static void main(String[] args) throws Exception {
        SentenceSpout     spout      = new SentenceSpout();
        SplitSentenceBolt splitBolt  = new SplitSentenceBolt();
        WordCountBolt     countBolt  = new WordCountBolt();
        ReportBolt        reportBolt = new ReportBolt();

        TopologyBuilder builder = new TopologyBuilder();

        builder.setSpout(SENTENCE_SPOUT_ID, spout);

        // shuffleGrouping：把 SentenceSpout 发射的 tuple 随机均匀分发给 SplitSentenceBolt 实例
        builder.setBolt(SPLIT_BOLT_ID, splitBolt)
               .shuffleGrouping(SENTENCE_SPOUT_ID);

        // fieldsGrouping：保证 "word" 字段值相同的 tuple 路由到同一个 WordCountBolt
        builder.setBolt(COUNT_BOLT_ID, countBolt)
               .fieldsGrouping(SPLIT_BOLT_ID, new Fields("word"));

        // globalGrouping：所有 tuple 路由到唯一一个 bolt
        builder.setBolt(REPORT_BOLT_ID, reportBolt)
               .globalGrouping(COUNT_BOLT_ID);

        Config config = new Config();
        LocalCluster cluster = new LocalCluster();
        // 提交到远程集群：StormSubmitter.submitTopology(TOPOLOGY_NAME, config, builder.createTopology());

        // 默认配置 + Config 配置合并后，分发给各 spout/bolt 的 open()、prepare()
        cluster.submitTopology(TOPOLOGY_NAME, config, builder.createTopology());
        waitForSeconds(10);
        cluster.killTopology(TOPOLOGY_NAME);
        cluster.shutdown();
    }
}
```

> [!question] 自测
> 为什么 `WordCountBolt` 必须用 `fieldsGrouping("word")` 而不能用 `shuffleGrouping`？
> **答**：shuffle 会把同一个 word 的 tuple 打散到多个 task，每个 task 各自计数 → **计数被割裂、结果偏小**。fieldsGrouping 保证同 word 同 task，计数才完整。

#### 1.4 Storm 的并发机制（1.4）

- Storm 通过**把计算切分成多个独立的 task** 在集群上并发执行来实现**水平扩容**。一个 task = 在集群某点上运行的一个 **spout 或 bolt 实例**。

**运行 topology 的四个层次**（必背，面试高频）：

| 层级 | 是什么 | 关键点 |
|---|---|---|
| ① **Nodes（服务器）** | 配置在 Storm 集群中的服务器 | 一个集群可含**一个或多个**工作 node；每个 node 执行 topology 的**一部分**运算 |
| ② **Workers（JVM 虚拟机）** | 一个 node 上**相互独立的 JVM 进程** | 每个 node 可运行**一个或多个** worker；一个 topology 会被分配到**一个或多个** worker 上执行 |
| ③ **Executor（线程）** | 一个 worker JVM 进程内运行的**线程** | 多个 task 可指派给同一个 executor；**默认每个 executor 执行 1 个 task** |
| ④ **Task** | spout / bolt **实例** | 其 `nextTuple()` / `execute()` 被 executor 线程调用执行 |

##### 1.4.1 WordCountTopology 的并发机制

- 上例使用**默认并发：并发度全部为 1**（不并发）。
- 假设 1 个 node、1 个 worker、每个 executor 执行 1 个 task：

```
                        Node
                     Worker (JVM)
  Executor(Thread)                    Executor(Thread)        ...
  Task(SentenceSpout)                 Task(SplitSentenceBolt)
```

- **唯一的并发机制是线程级别**：每个任务在同一个 JVM 的不同线程执行。

##### 1.4.2 给 topology 增加 worker

- 增加额外 worker 是**提升计算能力最简单的办法**；**spout 和 bolt 代码无需改动**。
- 两种途径：API 或修改配置。API 方式：

```java
Config config = new Config();
config.setNumWorkers(2);   // 增加为两个 worker
```

##### 1.4.3 配置 executor 和 task

- Storm 给 topology 中定义的**每个组件建立一个 task**，默认每个 task 分配一个 executor。
- 设置某个组件的 executor 数量（即并发度）：

```java
// 设置 SentenceSpout 并发为 2 个 task，每个 task 指派给各自的 executor 线程
builder.setSpout(SENTENCE_SPOUT_ID, spout, 2);
```

- 拆开设置「executor 数」与「task 数」：

```java
// SplitSentenceBolt 设 2 个 executor、4 个 task → 每个 executor 线程执行 2 个 task
builder.setBolt(SPLIT_BOLT_ID, splitBolt, 2)
       .setNumTasks(4)
       .shuffleGrouping(SENTENCE_SPOUT_ID);
```

> [!warning] 易错点
> 1. `setBolt(id, bolt, N)` 的 N 是 **executor（线程）数**，不是 task 数；task 数用 `.setNumTasks(M)`。
> 2. **本地模式下增加 worker 不会提速**（本地模式恒定 1 个 JVM）。

#### 1.5 理解数据流分组（1.5）

- **为什么不给 ReportBolt 加并发度？** 因为没意义——原因就在数据流分组。
- **数据流分组**定义了一个数据流中的 tuple **如何分发给下游 bolt 的各个 task**。

**Storm 内置 7 种分组方式**（必背表）：

| # | 分组方式 | 行为 | 注意 |
|---|---|---|---|
| ① | **Shuffle grouping**（随机分组） | 随机分发 tuple 给 bolt 的各 task，**每个 bolt 实例接收数量大致相同** | 默认常用 |
| ② | **Fields grouping**（按字段分组） | 按指定字段值分组；相同字段值的 tuple **路由到同一个 task** | 单词计数必须用它 |
| ③ | **All grouping**（全复制分组） | 把每个 tuple **复制后分发给所有 bolt task** | 广播语义 |
| ④ | **Global grouping**（全局分组） | 所有 tuple 路由到**唯一一个 task**（Storm 按**最小 task ID** 选取） | 见下方 warning |
| ⑤ | **None grouping**（不分组） | 预留 | — |
| ⑥ | **Direct grouping**（指向型分组） | 数据源调用 `emitDirect()` 指定由哪个组件接收 | **只能在声明为指向型的数据流上使用** |
| ⑦ | **Local or shuffle grouping**（本地或随机分组） | 类似随机分组，但**优先发给同一个 worker 内的 bolt task**；否则退化为随机分组 | 可减少网络传输、提升性能 |

> [!warning] 全局分组的两个坑
> 1. 使用 global grouping 时 **设置 bolt 的 task 并发度没有意义**——所有 tuple 都转发到同一个 task 上。
> 2. 因为所有 tuple 都转发到**同一个 JVM 实例**，可能引起集群中**某个 JVM 或服务器出现性能瓶颈**。

**自定义分组**：实现 `CustomStreamGrouping` 接口

```java
public interface CustomStreamGrouping extends Serializable {
    void prepare(WorkerTopologyContext context, GlobalStreamId stream, List<Integer> targetTasks);
    List<Integer> chooseTasks(int taskId, List<Object> values);
}
```

| 成员 | 作用 |
|---|---|
| `prepare()` | 运行时调用，**初始化分组信息**；`WorkerTopologyContext` 提供 topology 上下文，`GlobalStreamId` 提供待分组数据流属性，`targetTasks` 是**所有待选 task 的标识列表**（通常保存为实例变量） |
| `chooseTasks()` | 返回该 tuple 的**目标 task 标识列表**；两个参数分别是**发送 tuple 的组件 id** 与 **tuple 的值** |

> [!warning] 状态存放红线
> **需要避免把信息存储在 bolt 的内存里**——bolt 执行异常或被重新指派时，**数据会丢失**。
> 应**定期把数据落库**，这样 task 重新指派后可以恢复。

#### 1.6 有保障机制的数据处理（1.6）

- Storm 提供一套 API，保证 **spout 发出的每个 tuple 都能执行完整的处理过程**。
- 一个 spout 消息会**触发创建很多新消息**（句子里拆出的每个单词）→ 构成 **tuple tree（消息树）**。

```
                                |---> the
the cow jumped           |---> cow
over the moon (句子) ---|---> jumped
                                |---> over
                                |---> the
                                |---> moon
```

**Storm 判定"完整处理"的两个条件必须同时满足**：

1. **tuple tree 不再生长**
2. **tuple tree 中的任何消息都被标记为"已处理"**

- 若在**指定时间（可配置）**内，一个消息衍生出的 tuple tree 未被完全处理成功 → 判定**未被完整处理**。
- 一个消息**只会**由**发送它的 spout 任务**调用 `ack()`（树完整处理完）或 `fail()`（未完整处理）。

**要用上可靠性，业务代码必须做两件事**：

1. 无论在 tuple tree 中何时创建一个节点，都**明确通知 Storm**（锚定）
2. 处理完一个单独消息时，**告诉 Storm 这棵 tuple tree 的变化状态**（ack / fail）

##### 1.6.1 spout 的可靠性

- 可靠处理机制**从 spout 开始**：可靠的 spout 需要**记录它发射出去的 tuple**，当下游 bolt 处理 tuple 或子 tuple 失败时能**重新发射**。
- **子 tuple** = bolt 处理 spout 发射的原始 tuple 后作为结果发射出去的 tuple。spout 发射的数据流是 **tuple 树的主干**。

```
              |--a.--> bolt <--|-----------> bolt ...
spout --------|
              |--b.--> bolt ----> bolt
```

- 实线 a、b 是**从 spout 发射的原始主干 tuple**，虚线都是**子 tuple**。
- 主干 tuple 上的每个 tuple：若**树上每个 bolt 都确认应答** → spout 调用 `ack()` 标明消息完全处理；若树中**任何一个 bolt 出错或超时** → spout 调用 `fail()`。

**实现要点**：给每个发出的 tuple 带上**唯一 ID**，并把 ID 作为参数传给 `emit()`：

```java
collector.emit(new Values("value1", "value2"), msgId);
```

- 指定 ID 即告诉 Storm：无论成功失败，spout 都要**接收 tuple 树上所有节点返回的通知**。成功 → `ack(msgId)`；失败 → `fail(msgId)`。

##### 1.6.2 bolt 的可靠性

两步走：

1. **发射衍生 tuple 时，锚定读入的 tuple**
2. **处理成功 / 失败时分别 ack / fail**

```java
// ① 锚定：建立读入 tuple 与衍生 tuple 的对应关系
collector.emit(tuple, new Values(word));   // 锚定
collector.emit(new Values(word));          // 非锚定 —— 对可靠性不起作用

// ② 应答 / 报错
this.collector.ack(tuple);
this.collector.fail(tuple);   // → spout 会重新发送原始 tuple
```

> [!warning] 非锚定的后果
> 非锚定的 tuple **不加入 tuple tree**。它**在下游失败时，原始的根 tuple 不会被重新发送**。

**多重锚定**（join 场景很有用）：

```java
List<Tuple> anchors = new ArrayList<Tuple>();
anchors.add(tuple1);
anchors.add(tuple2);
collector.emit(anchors, new Values(1, 2, 3));
```

- 一个被多重锚定的消息处理失败 → **与之关联的多个 spout 消息都会被重发**。
- 多重绑定会**破坏传统树形结构，构成 DAG（有向无环图）**；Storm 可以**像处理树一样处理 DAG**。

```
      |-----> B ---->|
A ----|               |----> D
      |-----> C ---->|
```

##### 1.6.3 高效的实现 tuple tree

- Storm 中有一组叫 **acker** 的特殊任务，负责**跟踪 DAG 中的每个消息**；一旦发现某个 DAG 被完全处理，就**向创建根消息的 spout 任务发信号**。
- **acker 任务的并行度可配置，默认为 1**；消息量大时应适当提高。

**跟踪算法（本书最精彩的机制，必背）**：

| 步骤 | 说明 |
|---|---|
| ① 分配 id | 消息创建时分配一个 **64 位随机值** 作为 id；acker 用它跟踪 |
| ② 传播根 id | 每个消息都知道自己所在 tuple tree 的**根消息 id**；bolt 新生成消息时把根 id 复制过去 |
| ③ 应答上报 | 消息被 ack 时，把 tuple tree 的变化信息发给跟踪这棵树的 acker（"我处理完了，但我派生了这些新消息要跟踪"） |
| ④ 选 acker | 有多个 acker 时用**哈希算法**依据 spout 消息 id 决定由哪个 acker 跟踪（每个消息知道根 id → 知道该和谁通信） |
| ⑤ 建树 | spout 发消息时通知对应 acker"新根消息产生" → acker 创建一棵新 tuple tree |

- **为什么不真的建树**：系统有成千上万消息，每个消息建一棵树会**很快耗尽内存**。Storm 用 **约 20 字节** 就能跟踪一棵树。

**具体实现**：acker 保存 **spout 消息 id → 一对值** 的映射

| 值 | 含义 |
|---|---|
| **第一个值** | **Spout 的任务 id** —— acker 据此知道处理完成时该通知哪个 spout 任务 |
| **第二个值（ack val）** | 一个 **64 位数字**，是**树中所有消息随机 id 的异或结果**，代表整棵树的状态 |

- 消息创建时和应答时都会**把同一个 id 发过来做异或**。
- **当 acker 发现一棵树的 ack val == 0，就知道这棵树已被完全处理**。
- 因为随机 id 是 64 位，**ack val 在树被处理完之前被置为 0 的概率非常小**。

> [!note] 记忆锚点
> **ack val = XOR(所有消息 id)**。创建时 XOR 一次，应答时再 XOR 一次 → 成对抵消 → 全树处理完则为 0。
> 这就是"**20 字节跟踪一棵树**"的全部秘密：**只存一个 64 位整数字**，不存树结构。

- acker 是**轻量级**的，拓扑中不需要太多；可**通过 Storm UI 观察 acker 吞吐量**，不够就加。

**关闭可靠性以换取性能**（允许消息丢失时）：

> 关闭后：① 系统消息**减半**（不需要应答）；② 消息更小（**不需要每个 tuple 记录根 id**）。

三种调整方式：

| 方式 | 做法 | 效果 |
|---|---|---|
| ① 参数设为 0 | 把可靠性参数置 0 | spout 发消息时 **ack() 立刻被调用** |
| ② 不指定 msgId | `emit(values)` 不带 id | 关闭**特定消息**的可靠性 |
| ③ 不锚定子消息 | 子消息 `emit()` 时不指定输入消息 | 子消息不进 tuple tree，**失败不会引起 spout 重发** |

##### 1.6.4 可靠的单词计数

**可靠的 spout**：用 `ConcurrentHashMap<UUID, Values>` 记录"已发未确认"的 tuple

```java
public class SentenceSpout extends BaseRichSpout {
    private ConcurrentHashMap<UUID, Values> pending;
    private SpoutOutputCollector collector;
    private String[] sentences = { /* ... 同上 ... */ };
    private int index = 0;

    public void declareOutputFields(OutputFieldsDeclarer declarer) {
        declarer.declare(new Fields("sentence"));
    }

    public void open(Map config, TopologyContext context, SpoutOutputCollector collector) {
        this.collector = collector;
        this.pending = new ConcurrentHashMap<UUID, Values>();
    }

    public void nextTuple() {
        Values values = new Values(sentences[index]);
        UUID msgId = UUID.randomUUID();     // 为每个 tuple 分配唯一 ID
        this.pending.put(msgId, values);    // 记录所有已发送的 tuple
        this.collector.emit(values, msgId);
        index++;
        if (index >= sentences.length) { index = 0; }
        Utils.waitForMillis(1);
    }

    public void ack(Object msgId) {
        this.pending.remove(msgId);         // 收到确认即从待确认列表删除
    }

    public void fail(Object msgId) {
        this.collector.emit(this.pending.get(msgId), msgId);  // 报错则重新发送
    }
}
```

**可靠的 bolt**：锚定 + 应答

```java
public class SplitSentenceBolt extends BaseRichBolt {
    private OutputCollector collector;

    public void prepare(Map config, TopologyContext context, OutputCollector collector) {
        this.collector = collector;
    }

    public void execute(Tuple tuple) {
        String sentence = tuple.getStringByField("sentence");
        String[] words = sentence.split(" ");
        for (String word : words) {
            this.collector.emit(tuple, new Values(word));  // 输出 tuple 锚定到输入 tuple
        }
        this.collector.ack(tuple);                          // 应答确认输入 tuple
    }

    public void declareOutputFields(OutputFieldsDeclarer declarer) {
        declarer.declare(new Fields("word"));
    }
}
```

> [!note] 可靠版本的三处改动
> ① spout `emit(values, msgId)` 带 id；② spout 维护 `pending` 并在 `fail()` 重发；③ bolt `emit(tuple, values)` 锚定 + `ack(tuple)` 应答。

### 第 2 章 配置 Storm 集群

> [!tip] 本章定位
> 运维章。**记住三件套**（nimbus / supervisor / ZooKeeper）+ **storm.yaml 必填项** + **supervisord 托管配置**。
> 语料从 **2.3.4 安装 Storm** 开始，2.3.1-2.3.3（应为安装前置/依赖准备）**原文缺失**，此处如实标注。

#### 2.1 Storm 集群的框架（2.1）

- Storm 集群遵循 **主/从（master/slave）** 结构，与 Hadoop 等分布式技术类似。
- 主/从结构中，主节点通常**① 配置中静态指定**，或 **② 运行时动态选举**。**Storm 用前一种方式**（静态指定）。
- **主/从结构因引入单点故障（SPOF）风险而被诟病**——但 Storm 的 nimbus 其实是个"温和的"单点（见 2.1.1）。

**集群组成**：

| 角色 | 数量 | 说明 |
|---|---|---|
| **nimbus**（主节点） | 1 个 | 管理、协调、监控 |
| **supervisor**（工作节点） | 1 个或多个 | 拉起 worker 执行任务 |
| **[[ZooKeeper]]** | 1 个或多个实例 | 协调集群状态 |

```
Nimbus <--------------> ZooKeeper
                            |
                            |
                 ↓-----------↓
                 ↓           ↓       Supervisor
        Supervisor      Supervisor
```

- nimbus 和 supervisor 都是 Storm 提供的**后台守护进程**，**可以共存在同一台机器上**。
- 因此可以建立**单节点伪集群**：nimbus、supervisor、ZooKeeper 全部跑在同一台机器上。

##### 2.1.1 理解 nimbus 守护进程

**nimbus 的主要职责**：**管理、协调和监控**集群上运行的 topology，包括 topology 的**发布**、**任务指派**、**事件处理失败时重新指派任务**。

**发布 topology 的完整流程**（1→2→3）：

1. 把 topology **预先打包成 jar**，连同配置信息 **submit 到 nimbus 服务器**。
2. nimbus 收到压缩包后，**把 jar 分发到足够数量的 supervisor 节点上**。
3. supervisor 收到压缩包后，nimbus **指派 task（bolt/spout 实例）到每个 supervisor**，并**发信号指示 supervisor 生成足够的 worker** 来执行指派的 task。

**故障处理**：nimbus 记录所有 supervisor 节点的状态和分配给它们的 task；若发现某个 supervisor **没有上报心跳或不可达** → **把该故障 supervisor 的 task 重新分配到其他 supervisor**。

> [!note] 核心考点：nimbus 到底算不算单点故障？
> **严格意义上 nimbus 不会引起单点故障**，因为**它不参与 topology 的数据处理过程，仅仅是管理 topology**。
> - **nimbus 停了** → 只要 supervisor 和 worker 健康，**topology 一直继续处理数据**。
> - **nimbus 停了 + 某个 supervisor 异常终止** → 没有 nimbus 去重新指派失败 supervisor 上的任务 → **数据处理会失败**。

##### 2.1.2 supervisor 守护进程的工作方式

- supervisor **等待 nimbus 分配任务后生成并监控 worker（JVM 进程）执行任务**。
- supervisor 和 worker **运行在不同的 JVM 进程上**；若被 supervisor 拉起的 worker 异常退出，supervisor **尝试重新生成新的 worker 进程**。

> [!question] 自测：worker 甚至整个 supervisor 节点都故障了，正在处理的 tuple 怎么办？
> **答**：靠 **tuple 的锚定和应答确认机制**——故障节点上的 tuple 不会收到应答确认 → **spout 因超时而重新发射原始 tuple** → 这个过程一直重复，直到 topology 从故障中恢复。

##### 2.1.3 Apache ZooKeeper

- Storm 用 ZooKeeper 协调集群中的**状态信息**（如任务分配情况）。
- **nimbus 和 supervisor 之间的通信**，主要结合 ZooKeeper 的 **状态变更通知** 与 **监控通知服务** 来处理。

##### 2.1.4 Storm 的 DRPC 服务工作机制

- 常见诉求：把 Storm 的**并发性和分布式计算能力**应用到**"请求-响应"范式**中——客户端提交请求并**同步等待响应**。
- 这看起来与典型 topology 的**高异步性、长时间运行**特点恰恰相反；Storm 用**事务处理特性**来实现这种场景。

```
DRPC Server
   ↓ args              ↑ result
   |                   |
   |----["result-id", "args", "return-info"]----> DRPC spout ----> topology
   |                                                                  |
   <-------------["result-id", "result"]-------------------------- DRPC bolt
```

- Storm 把**额外服务（Storm **DRPC**）**以及 spout 和 bolt 整合在一起，提供**可扩展的分布式 RPC 能力**。
- **DRPC 功能是完全可选的**——只有当集群中的应用使用了这个功能时，**DRPC 节点才是必须的**。

#### 2.2 Storm 技术栈（2.2）

| 层面 | 实现 |
|---|---|
| 运行时 | **Java 虚拟机** |
| 主体语言 | 大部分由 **Java 和 Clojure** 开发 |
| 可执行程序 | 使用 **Python** 实现 |
| 多语言支持 | 通过 **Apache Thrift** 接口兼容其他语言 |
| 组件开发语言 | bolt 和 spout **可以用任何语言开发**：**JVM 支持的语言可原生执行**；其他语言需通过 **JNI 和 Storm 的多语言协议** 实现 |
| 启动方式 | 后台程序和管理命令都用**一个单独的可执行 Python 文件**启动（包括 nimbus、supervisor 后台进程，以及所有命令） |

#### 2.3 安装、运行与配置 Storm 集群（2.3）

> [!warning] 原文缺失提示
> 语料**直接从 2.3.4 开始**，2.3.1-2.3.3（推测为安装前置条件 / 依赖 / 单节点伪集群搭建）**在本语料中缺失**，此处不臆造内容。

##### 2.3.4 安装 Storm

- Storm 默认把日志写到 **`$STORM_HOME/logs`**，而**不像其他 Unix 程序写到 `/var/log`**。
- 可修改 **`log4j/storm.log.properties`** 调整。

##### 2.3.5 运行 Storm 守护进程

**设计理念：快速失败（fail-fast）**

- 所有 Storm 守护进程都设计为**快速失败**——一旦遇到任何异常错误，进程将终止。
- 好处：单独的组件可以**安全结束**，并在**不影响系统其他部分的情况下恢复**。
- 代价：无论何时异常终止，**都需要立即重启** → 这个技术称为**"监督下运行进程"**。

**用 supervisord 托管**（注意：**supervisord ≠ supervisor**）

> [!warning] 极易混淆
> **Supervisord**（Linux 自带的进程管理工具，注意末尾的 **d**）**不是** Storm 的 **Supervisor 后台进程服务**。
> - supervisord 主配置：**`/etc/supervisor/supervisord`**
> - supervisord 服务会**自动包含 `/etc/supervisord/conf.d` 目录下所有 `*.conf` 文件** → Storm 的配置就放这里。

**每个被监督的命令需要一个 conf 文件，包含 4 项内容**：

1. 在 supervisord 配置中**唯一的名字**
2. **启动的命令**
3. **启动时的工作目录**
4. 终止时**是否拉起** —— 对于快速失败服务，**这项永远是 `true`**

```ini
# /etc/supervisord/conf.d/storm-nimbus.conf
[program:storm-nimbus]
command=storm nimbus
directory=/home/storm
autorestart=true
user=storm
```

```ini
# /etc/supervisord/conf.d/storm-supervisor.conf
[program:storm-supervisor]
command=storm supervisor
directory=/home/storm
autorestart=true
user=storm
```

```ini
# /etc/supervisord/conf.d/storm-ui.conf
[program:storm-ui]
command=storm ui
directory=/home/storm
autorestart=true
user=storm
```

**控制 supervisord 服务**：

```bash
/etc/init.d/supervisor stop
/etc/init.d/supervisor start
```

- supervisord 会载入配置文件并启动 Storm 守护进程。
- 验证集群是否启动：访问 **`https://localhost:8080`**（Storm UI）。

##### 2.3.6 配置 Storm

- Storm 配置由 **YAML 格式的属性**组成。
- 加载顺序：守护进程启动 → **加载默认属性** → **加载 `$STORM_HOME/conf/storm.yaml`** → **用该文件的值替换默认值**。

**必须填写（MUST be filled in）的配置项**：

```yaml
########### These MUST be filled in for a storm configuration
storm.zookeeper.servers:
     - "<zookeeper host 1>"
     - "<zookeeper host 2>"

nimbus.host: "<nimbus host>"

storm.local.dir: /home/storm

supervisor.slots.ports:
    - 6700
    - 6701
    - 6702
    - 6703
```

**可选填写（may optionally be filled in）**：

```yaml
## List of custom serializations
# topology.kryo.register:
#     - org.mycompany.MyType
#     - org.mycompany.MyType2: org.mycompany.MyType2Serializer
#
## List of custom kryo decorators
# topology.kryo.decorators:
#     - org.mycompany.MyDecorator
#
## Locations of the drpc servers
# drpc.servers:
#     - "server1"
#     - "server2"
```

> [!note] 核心考点
> 1. **`storm.zookeeper.servers`** 是列表；**`nimbus.host`** 是单值（与 2.1 的"主节点静态指定"呼应）。
> 2. **`supervisor.slots.ports` 的端口个数 = 该节点能跑的 worker 数**（每个端口对应一个 worker 槽位）。
> 3. 自定义 Java 对象序列化走 **Kryo**：用 `topology.kryo.register` 注册，否则会退化成 Java 原生序列化（慢且大）。

##### 2.3.7 Storm 可执行程序

- Storm 执行程序是一个**多用途的命令程序**，用来启动所有守护进程、执行 topology 管理：

```bash
storm [command] [arg...]
```

- **Storm 一共有 4 个守护进程**：**Nimbus、Supervisor、UI、DRPC**。

### 第 3 章 Trident 和传感器数据

> [!tip] 本章定位
> **全书最值钱的一章**。**Trident** 是 Storm 之上的高层抽象，把"事务处理 + 状态管理"的细节封装掉，换来 **exactly-once**。
> 四条主线：**Spout 三种语义 → Operation（filter/function/aggregator）→ State 三种事务语义 → 谁配谁**。
> 第 3 章语料尾部还混入了**另一册资料的 8.1 / 8.3 / 8.4**（同为 Trident 主题），已按原编号保留在 3.7，见该处说明。

#### 3.1 Trident 概述（3.1 引言）

| 要点 | 说明 |
|---|---|
| 定位 | Trident 在 Storm 之上提供**高层抽象**，**去掉了事务处理和状态管理的细节** |
| 核心能力 1 | 让**一批 tuple（batch）**进行**离散的事务处理** |
| 核心能力 2 | 提供**抽象操作**，允许 topology 在数据上执行**函数功能、过滤和聚合** |
| 适用场景 | **传感器数据**这种**无穷的数据流** |
| 类比 | 类似 **Cascading**（Hadoop 上的高层抽象） |

> [!note] 为什么需要 batch
> 以 **batch（一组 tuples）**为单位处理，可以使得一些处理**更简单和高效**——因为"幂等 / 恰好一次"都需要一个**可编号、可重放的单元**。

#### 3.2 Trident topology（3.2）

- 标准（原生）topology 的困难：**数据源会发送重复 tuple → 重复计数问题**。

```java
public class OutbreakDetectionTopology {

    public static StormTopology buildTopology() {
        TridentTopology topology = new TridentTopology();
        DiagnosisEventSpout spout = new DiagnosisEventSpout();
        Stream inputStream = topology.newStream("event", spout);

        inputStream.each(new Fields("event"), new DiseaseFilter())
                .each(new Fields("event"), new CityAssignment(), new Fields("city"))
                .each(new Fields("event", "city"), new HourAssignment(), new Fields("hour", "cityDiseaseHour"))
                .groupBy(new Fields("cityDiseaseHour"))
                .persistentAggregate(new OutbreakTrendFactory(), new Count(), new Fields("count")).newValuesStream()
                .each(new Fields("cityDiseaseHour", "count"), new OutbreakDetector(), new Fields("alert"))
                .each(new Fields("alert"), new DispatchAlert(), new Fields());
        return topology.build();
    }

    public static void main(String[] args) throws Exception {
        Config conf = new Config();
        LocalCluster cluster = new LocalCluster();
        cluster.submitTopology("cdc", conf, buildTopology());
        Thread.sleep(200000);
        cluster.shutdown();
    }
}
```

**数据流管道逐步拆解**：

| 步骤 | 组件 | 作用 |
|---|---|---|
| 1 | `DiagnosisEventSpout` | 发射疾病事件 |
| 2 | `DiseaseFilter` | **过滤**掉不关心的事件 |
| 3 | `CityAssignment` | 给事件**赋一个城市名**（新增 `city` 字段） |
| 4 | `HourAssignment` | 赋一个**表示小时的时间戳**，并新增 key 字段 `cityDiseaseHour` |
| 5 | `groupBy(cityDiseaseHour)` + `persistentAggregate(Count)` | 按 key 分组**统计并持久化** |
| 6 | `OutbreakDetector` | 统计量**超过阈值**则发警告 |
| 7 | `DispatchAlert` | 接收警告、记日志、结束流程 |

#### 3.3 Trident Spout（3.3）

- Trident 引入**"数据批次"（batch）**概念：不同于 Storm 的 spout，**Trident spout 必须成批发送 tuple**。
- 每个 batch 分配**唯一的事务标识符**；spout 基于**约定**决定 batch 的组成方式。

**三种 spout 约定对比表（必背）**：

| Spout 类型 | batch 没有重复 | batch 内容不会改变 |
|---|---|---|
| **非事务型**（non-transactional） | NO | NO |
| **非透明型**（opaque） | YES | NO |
| **事务型**（transactional） | YES | YES |

- **非事务型 spout**：对 batch 组成部分**不提供保障**，**可能出现重复**；两个不同 batch 可能含有相同 tuple。
- **事务型 spout**：保障 batch **非重复**，且 **batch 总是包含相同的 tuple**。
- **非透明型 spout**：保证数据**非重复**，但**不保证 batch 内容不变**。

**`ITridentSpout` 接口**：

```java
public interface ITridentSpout<T> extends Serializable {
    BatchCoordinator<T> getCoordinator(String txStateId, Map conf, TopologyContext context);
    Emitter<T> getEmitter(String txStateId, Map conf, TopologyContext context);
    Map getComponentConfiguration();
    Fields getOutputFields();
}
```

> [!note] 与原生 spout 的本质区别
> **Trident 的 spout 并不真的自己发射 tuple**，而是把工作**分解给 `BatchCoordinator` 和 `Emitter`**：
> - **Emitter** 负责发送 tuple
> - **BatchCoordinator** 负责**管理批次和元数据**；Emitter **依靠元数据**来恰当进行**批次的数据重放**
> - `ITridentSpout` 本身只提供**访问这两个组件的方法** + **声明发射的 tuple 含哪些字段**

```java
public class DiagnosisEventSpout implements ITridentSpout<Long> {
    BatchCoordinator<Long> coordinator = new DefaultCoordinator();
    Emitter<Long> emitter = new DiagnosisEventEmitter();

    public BatchCoordinator<Long> getCoordinator(String txStateId, Map conf, TopologyContext context) {
        return coordinator;
    }
    public Emitter<Long> getEmitter(String txStateId, Map conf, TopologyContext context) {
        return emitter;
    }
    public Map getComponentConfiguration() { return null; }
    public Fields getOutputFields() { return new Fields("event"); }
}
```

**`BatchCoordinator` 接口**：

```java
public interface BatchCoordinator<X> {
    X initializeTransaction(long txid, X prevMetadata);
    void success(long txid);
    boolean isReady(long txid);
    void close();
}
```

- 泛型 `X` = **重放一个 batch 所需要的元数据**。
- 本例 spout 发送**随机事件**，因此**元数据可忽略**。实际系统中，元数据可能包含**组成这个 batch 的消息或对象标识符**。
- 靠这份元数据，**非透明型和事务型 spout 才能实现约定**（确保不重复 / 内容不变）。
- `BatchCoordinator` 类作为**一个 Storm Bolt 运行在单线程中**；**Storm 会在 [[ZooKeeper]] 中持久化这个元数据**；事务处理完成时会通知对应的 coordinator。

```java
public class DefaultCoordinator implements BatchCoordinator<Long>, Serializable {
    public boolean isReady(long txid) { return true; }
    public void close() { }
    public Long initializeTransaction(long txid, Long prevMetadata, Long currMetadata) {
        LOG.info("Initializing Transaction [" + txid + "]");
        return null;
    }
    public void success(long txid) { LOG.info("Successful Transaction [" + txid + "]"); }
}
```

> [!warning] 原文矛盾标注
> 接口声明的 `initializeTransaction(long txid, X prevMetadata)` 是 **2 个参数**，而 `DefaultCoordinator` 的实现写成了 **3 个参数**（`txid, prevMetadata, currMetadata`）。**原文此处不自洽，照录不圆场。**

**`Emitter` 接口**：

```java
public interface Emitter<X> {
    void emitBatch(TransactionAttempt tx, X coordinatorMeta, TridentCollector collector);
    void close();
}
```

- 与原生 spout 的**唯一区别**：使用 **`TridentCollector`** 类，发出去的是**一批由 BatchCoordinator 初始化的数据**。
- 参数含义：batch 的**元数据**（由 coordinator 生成）+ **事务信息** + **用于发送 tuple 的 collector**。

```java
public class DiagnosisEvent implements Serializable {
    public double lat;
    public double lng;
    public long time;
    public String diagnosisCode;
    // ...
}

public class DiagnosisEventEmitter implements Emitter<Long>, Serializable {
    AtomicInteger successfulTransactions = new AtomicInteger(0);

    @Override
    public void emitBatch(TransactionAttempt tx, Long coordinatorMeta, TridentCollector collector) {
        for (int i = 0; i < 10000; i++) {          // 每批 10000 条
            List<Object> events = new ArrayList<Object>();
            double lat = new Double(-30 + (int) (Math.random() * 75));
            double lng = new Double(-120 + (int) (Math.random() * 70));
            long time = System.currentTimeMillis();
            String diag = new Integer(320 + (int) (Math.random() * 7)).toString();
            DiagnosisEvent event = new DiagnosisEvent(lat, lng, time, diag);
            events.add(event);
            collector.emit(events);
        }
    }
    @Override public void success(TransactionAttempt tx) { successfulTransactions.incrementAndGet(); }
    @Override public void close() { }
}
```

- **发送动作在 `emitBatch()` 中进行**。

#### 3.4 Trident 运算（3.4）

- Trident 中处理事件的逻辑组件称为**运算（Operation）**。本 topology 用了两种：**filter 和 function**。
- 运算通过 `Stream` 对象的方法调用：

```java
public class Stream implements IAggregatableStream {
    public Stream each(Fields inputFields, Filter filter) { }
    public IAggregatableStream each(Fields inputFields, Function function, Fields functionFields) { }
    // ...
}
```

- **所有 `Stream` 方法的返回形式都是 `Stream` 对象或 `TridentState` 对象**，返回值又可用于创建新的数据流 → 接口是**流式的**。
- 通常应用运算需要声明**一个输入域集合**和**一个输出域集合（function 域）**。
- 例：`.each(new Fields("event"), new CityAssignment(), new Fields("city"))` → 对每个 tuple 在 `event` 字段上运算，并**新增一个 `city` 字段附加在 tuple 中向后发射**。

##### 3.4.1 Trident filter

```java
public interface Filter extends EachOperation {
    boolean isKeep(TridentTuple tuple);
}
```

- 通过继承 **`BaseFilter`** 类实现该接口，**过滤掉不需要的 tuple**；**返回 `true` 的 tuple 被发送到下游**。

```java
public class DiseaseFilter extends BaseFilter {
    @Override
    public boolean isKeep(TridentTuple tuple) {
        DiagnosisEvent diagnosis = (DiagnosisEvent) tuple.getValue(0);
        Integer code = Integer.parseInt(diagnosis.diagnosisCode);
        if (code.intValue() <= 322) {
            LOG.debug("Emitting disease [" + diagnosis.diagnosisCode + "]");
            return true;
        } else {
            LOG.debug("Filtering disease [" + diagnosis.diagnosisCode + "]");
            return false;
        }
    }
}
```

- 应用方式：`inputStream.each(new Fields("event"), new DiseaseFilter())` —— 用 `each(inputFields, filter)` 把过滤器应用到数据流的**每个 tuple**。

##### 3.4.3 Trident Function

> [!warning] 原文缺失提示
> 语料**从 3.4.1 直接跳到 3.4.3**，`3.4.2` 在本语料中缺失，不臆造。

```java
public interface Function extends EachOperation {
    void execute(TridentTuple tuple, TridentCollector collector);
}
```

| 对比 | filter | function |
|---|---|---|
| 能读 tuple | ✅ | ✅ |
| 能发新 tuple | ❌ | ✅（用 `TridentCollector`） |
| 能**改变/删除**已有字段 | ❌ | **❌ 只能添加** |
| 能否兼做过滤 | — | ✅ **不 emit 就等于过滤** |

> [!note] 核心结论
> **Trident function 只能添加数据**：发送数据时把**新字段添加在 tuple 中**，**不会删除或变更已有字段**。

```java
public class CityAssignment extends BaseFunction {
    private static Map<String, double[]> CITIES = new HashMap<String, double[]>();
    {
        CITIES.put("PHL", new double[]{39.875365, -75.249524});
        CITIES.put("NYC", new double[]{40.71448, -74.00598});
        CITIES.put("SF",  new double[]{-31.4250142, -62.0841809});
        CITIES.put("LA",  new double[]{-34.05374, -118.24307});
    }

    @Override
    public void execute(TridentTuple tuple, TridentCollector collector) {
        DiagnosisEvent diagnosis = (DiagnosisEvent) tuple.getValue(0);
        double leastDistance = Double.MAX_VALUE;
        String closestCity = "NONE";
        for (Entry<String, double[]> city : CITIES.entrySet()) {
            double R = 6371; // km（地球半径）
            double x = (city.getValue()[0] - diagnosis.lng) * Math.cos((city.getValue()[0] + diagnosis.lng) / 2);
            double y = (city.getValue()[1] - diagnosis.lat);
            double d = Math.sqrt(x * x + y * y) * R;
            if (d < leastDistance) { leastDistance = d; closestCity = city.getKey(); }
        }
        List<Object> values = new ArrayList<Object>();
        values.add(closestCity);
        collector.emit(values);
    }
}
```

> [!warning] 硬性约束
> **function 声明的字段数量必须和它发射出的值的字段数量保持一致，不一致会报错。**

```java
public class HourAssignment extends BaseFunction {
    @Override
    public void execute(TridentTuple tuple, TridentCollector collector) {
        DiagnosisEvent diagnosis = (DiagnosisEvent) tuple.getValue(0);
        String city = (String) tuple.getValue(1);
        long timestamp = diagnosis.time;
        long hourSinceEpoch = timestamp / 1000 / 60 / 60;
        // 由 城市 + 疾病代码 + 小时 组成的 key，作为聚合计数的唯一标识
        String key = city + ":" + diagnosis.diagnosisCode + ":" + hourSinceEpoch;

        List<Object> values = new ArrayList<Object>();
        values.add(hourSinceEpoch);
        values.add(key);
        collector.emit(values);
    }
}
```

```java
public class OutbreakDetector extends BaseFunction {
    public static final int THRESHOLD = 10000;

    @Override
    public void execute(TridentTuple tuple, TridentCollector collector) {
        String key = (String) tuple.getValue(0);
        Long count = (Long) tuple.getValue(1);
        if (count > THRESHOLD) {
            List<Object> values = new ArrayList<Object>();
            values.add("Outbreak detected for [" + key + "]!");
            collector.emit(values);
        }
    }
}
```

> [!note] 为什么 OutbreakDetector 用 function 而不是 filter？
> 它**实际上扮演过滤器角色**，但因为**需要添加新字段**（`alert`），而 **filter 不能改变 tuple**。
> 结论：**既想添加新字段又想过滤时，必须使用 function**（靠"不 emit"来过滤）。

```java
public class DispatchAlert extends BaseFunction {
    @Override
    public void execute(TridentTuple tuple, TridentCollector collector) {
        String alert = (String) tuple.getValue(0);
        Log.error("ALERT RECEIVED [" + alert + "]");
        Log.error("Dispatch the national guard!");
        System.exit(0);      // 终结：直接退出进程
    }
}
```

#### 3.5 Trident 聚合器（3.5）

- 与 function 类似，**aggregator（聚合器）** 允许 topology 组合 tuple；**不同的是它会替换 tuple 的字段和值**。
- 三种聚合器：**`CombinerAggregator`、`ReducerAggregator`、`Aggregator`**。

##### 3.5.1 CombinerAggregator

```java
public interface CombinerAggregator<T> {
    T init(TridentTuple tuple);
    T combine(T val1, T val2);
    T zero();
}
```

- Storm 对**每个 tuple 调用 `init()`**，然后**重复调用 `combine()`** 直到**一个分片（partition）**的数据处理完成。
- 传给 `combine()` 的两个参数：**局部聚合的结果** + **`init()` 返回的值**。
- **分片** = tuple 组成的数据流**在同一台机器上的子集**。
- 组合完成后，Storm **把组合结果作为一个新字段发送**；**如果分片是空的，Storm 发送 `zero()` 的返回值**。

##### 3.5.2 ReducerAggregator

```java
public interface ReducerAggregator<T> {
    T init();
    T reduce(T cur, TridentTuple tuple);
}
```

- 调用 `init()` 获取**原始值**，然后为分片中的**每个 tuple 调用 `reduce()`**，直到分片处理完成。
- 第一个参数 = **局部聚合结果**；实现需要把第二个参数 tuple **合并到局部聚合结果中并返回**。

##### 3.5.3 Aggregator

```java
public interface Aggregator<T> extends Operation {
    T init(Object batchId, TridentCollector collector);
    void aggregate(T val, TridentTuple tuple, TridentCollector collector);
    void complete(T val, TridentCollector collector);
}
```

- **最通用的聚合操作**。
- `aggregate()` 的参数 `T val` 用于在处理 `TridentTuple tuple` 时**累积值**；`TridentCollector` 用于**发射任意个数的 tuple**。

**三种聚合器对比**：

| 聚合器 | 初始化 | 逐个处理 | 收尾 | 典型用途 |
|---|---|---|---|---|
| CombinerAggregator | `init(tuple)` | `combine(局部, init值)` | 无（分片空则用 `zero()`） | **可结合、可交换**的运算，`Count()`、`Sum()` |
| ReducerAggregator | `init()` | `reduce(局部, tuple)` | 无 | 需要逐个 reduce 的场景 |
| Aggregator | `init(batchId, collector)` | `aggregate(val, tuple, collector)` | `complete(val, collector)` | **最通用**，可发射任意个数 tuple |

- 例子中使用**内置的 `Count` 类**，它是一个 **`CombinerAggregator<Long>`**；结合分组与计数统计"一个城市附近一个小时发生疾病的次数"。

```java
.groupBy(new Fields("cityDiseaseHour"))
.persistentAggregate(new OutbreakTrendFactory(), new Count(), new Fields("count")).newValuesStream()
```

- **`groupBy()` 强制数据重新分片**：把特定字段值相同的 tuple 分组到同一个分片。
- 原文措辞很关键：**Storm 必须把"相似的"（不是"相同的"，因此不同分组可能在同一个机器）tuple 发送到相同的机器上**。
- 分片后，aggregate 函数**在每个分片的每个分组中运行**，再发给下游。

```
   Partition 1 On Host A                     Partition 2 On Host A
SF:321:735823                              NYC:322:37962
SF:321:735112                              NYC:322:37924
SF:321:735533                              Count() = 2
Count() = 3                                PHL:321:378911
                                           PHL:321:378911
                                           Count() = 2
```

#### 3.6 Trident 状态（3.6）

- 计数完成后需要**持久化存储**。Trident 中，持久化操作**从状态管理开始**。
- Trident 对状态有**底层操作原语**，但**不同于 Storm API**：它**不关心哪些数据会作为状态存储、或如何存储这些状态**。

```java
public interface State {
    void beginCommit(Long transactionId);
    void commit(Long transactionId);
}
```

- Trident 把 tuple 分组为**一批批数据**，每批有自己的**事务标识符**；Trident 告诉 `State` 对象**什么时候开始提交、什么时候提交应该结束**。

**两种数据流**：

| 类型 | 来源 |
|---|---|
| `Stream` | 普通数据流 |
| `GroupedStream` | **`groupBy()` 操作的结果** |

**`Stream` 上读写状态的方法**：

```java
public class Stream implements IAggregatableStream {
    public Stream stateQuery(TridentState state, QueryFunction function, Fields functionFields) { }
    // ...
    public TridentState persistentAggregate(StateFactory stateFactory, Fields inputFields,
                                            ReducerAggregator agg, Fields functionFields) { }
}
```

- **`stateQuery()`**：从 state **生成一个输入流**（读）。
- **各签名的 `persistentAggregate()`**：允许 topology 从数据流中的 tuple **更新状态信息**（写）。
- `GroupedStream` 上调用 `persistentAggregate` 可对一批 tuple 聚合并持久化。

```java
public class OutbreakTrendFactory implements StateFactory {
    @Override
    public State makeState(Map conf, IMetricsContext metrics, int partitionIndex, int numPartitions) {
        return new OutbreakTrendState(new OutbreakTrendBackingMap());
    }
}

public class OutbreakTrendState extends NonTransactionalMap<Long> {
    protected OutbreakTrendState(OutbreakTrendBackingMap outbreakBackingMap) {
        super(outbreakBackingMap);
    }
}
```

**Storm 中的三种状态类型**：

| 状态类型 | 语义 |
|---|---|
| **非事务型** | **没有回滚能力**，更新操作是永久的，**commit 操作会被忽略** |
| **重复事务型**（transactional） | 由**同一批 tuple** 提供的结果是**幂等**的 |
| **不透明事务型**（opaque） | 更新**基于先前的值**；一批数据组成不同，持久化的数据也会变 |

##### 3.6.1 重复事务型状态

- **规则**：**最后一批提交的数据标识存在数据中**。当且仅当**一批数据标识符的序号 ≥ 当前标识符**时才更新；**小于则忽略**。

**示例**：按 key 聚合计数（累加）

| 批次 | 本批聚合结果 |
|---|---|
| 1 | `{SF:320:378911 = 4}` |
| 2 | `{SF:320:378911 = 10}` |
| 3 | `{SF:320:378911 = 8}` |
| 3（重放） | `{SF:320:378911 = 8}` |

处理顺序 `1 → 2 → 3 → 3(重放)`，状态变更：

| 处理过的批次 | 状态（批次号） | 状态（值） |
|---|---|---|
| 1 | `{Batch = 1}` | `{SF:320:378911 = 4}` |
| 2 | `{Batch = 2}` | `{SF:320:378911 = 14}`（累加：4+10） |
| 3 | `{Batch = 3}` | `{SF:320:378911 = 22}`（累加：14+8） |
| 3（重放） | `{Batch = 4}` | `{SF:320:378911 = 22}`（**忽略，不重复累加**） |

> [!note] 结论
> 因为记录了"最后合并进状态的批次编号"，**批次 3 重放后对状态不产生影响**。
> 前提：**一批数据在重放时的数据组成不能改变** —— 这正是"重复事务型状态"的适用条件。

##### 3.6.2 不透明状态

- **动机**：重复事务型状态依赖 **"批次内容不变"**；但**系统遇到错误时这个特性可能保证不了**——若发射数据的 spout 发生**局部故障**，原始批次中的**部分 tuple 可能无法重新发送**。
- **不透明状态通过存储「前一个状态」和「当前状态」来允许批次的数据组成发生变化**。

**示例**：批次 3 重放时聚合统计量不一样（包含了不同的 tuple 集合）

| 批次 | 本批聚合结果 |
|---|---|
| 1 | `{SF:320:378911 = 4}` |
| 2 | `{SF:320:378911 = 10}` |
| 3 | `{SF:320:378911 = 8}` |
| 3（重放） | `{SF:320:378911 = 6}` ← **变了** |

使用不透明型状态后的更新：

| 处理过的批次 | 提交过的批次 | 前一个状态 | 当前状态 |
|---|---|---|---|
| 1 | 1 | `{}` | `{SF:320:378911 = 4}` |
| 2 | 2 | `{...= 4}` | `{...= 14}` |
| 3 | 3 | `{...= 14}` | `{...= 22}` |
| 3（重放） | 3 | `{...= 14}` | `{...= 20}`（14 + 6） |

- 因为**存储了上一个状态信息**，第 3 批重放时可以用**新的聚合计数重新赋值**（**覆盖**而非累加）。

**重放的时机**：一般用于**状态已更新但下游处理失败**。

| spout 类型 | 行为 |
|---|---|
| **事务型 spout** | 需要**一直等到数据源恢复可用**（保证重发内容一致） |
| **不透明事务型 spout** | 会**发送当前可用的数据分片**，数据处理正常进行 |

> [!note] 为什么 Trident 按序列处理批次
> Trident **按序列处理数据批次并记录状态**，因此**每个单独的批次都不能延迟**——延迟可能导致**阻塞整个系统**。这正是"不透明 spout 更容错"的原因。

**spout 类型 × 状态类型 的组合可行性表（必背）**：

| spout 类型 \ 状态类型 | 非事务型状态 | 不透明型事务状态 | 重复型事务状态 |
|---|---|---|---|
| **非事务型 spout** | N | N | N |
| **不透明型 spout** | N | **Y** | N |
| **事务型 spout** | N | **Y** | **Y** |

> [!warning] 核心结论（本章最容易考的推论）
> 1. **非事务型 spout 配任何状态都得不到 exactly-once（全 N）**。
> 2. **状态类型的选择必须基于 spout**，才能保证处理行为的**幂等性**，从而**不错误计数**。
> 3. **事务型 spout 是最强约定**，可以配不透明或重复型状态；**不透明型 spout 只能配不透明状态**。

#### 3.7 附：Trident 高级抽象（原文编号 8.1 / 8.3 / 8.4）

> [!warning] 编号说明（照实标注）
> 第 3 章语料尾部混入了一组**编号为 8.1 / 8.3 / 8.4** 的 Trident 内容（主题与本章一致，但编号跳到 8.x，且缺 8.2）。
> 判断为**另一册 Storm 资料的章节**混入。**保留原编号照录，未改写为 3.x**，以免与本书真实编号混淆。

**Trident 是基于 Storm 进行实时流处理的高级抽象**，提供对实时流的**聚集、投影、过滤**等操作，大大简化开发 Storm 任务的工作量，**类似 Cascading**。
另外，Trident 提供了**原语**处理针对数据库或其他持久化存储的**有状态、增量的更新操作**。

##### 8.1 理解 Trident

**对比：同一个词频统计任务**

| 原生 Storm | Trident |
|---|---|
| ① 一个 Spout 收集文本并分段，作为 `sentence` 字段发给下游 Bolt | 见下方代码，一段链式调用 |
| ② 一个 Bolt 分词，以 `word` 字段发给下游 Bolt | |
| ③ 一个 Bolt 统计词频，记录在 `count` 字段并存储 | |

```java
FixedBatchSpout spout = new FixedBatchSpout(new Fields("sentence"), 3,
        new Values("the cow jumped over the moon"),
        new Values("man went to the store and bought some candy"),
        new Values("score and seven years ago"),
        new Values("many apples can you eat"));
spout.setCycle(true);

TridentTopology topology = new TridentTopology();
TridentState wordCounts = topology.newStream("spout1", spout)
        .each(new Fields("sentence"), new Split(), new Fields("word"))
        .groupBy(new Fields("word"))
        .persistentAggregate(new MemoryMapState.Factory(), new Count(), new Fields("count"))
        .parallelismHint(6);
```

- `FixedBatchSpout` 第 2 个参数 **3** = 每批 3 个 tuple；`spout.setCycle(true)` 让 spout **循环输出**列出的句子。
- `TridentTopology.newStream` 从输入源读取并创建新数据流；输入源也可以是 **Kestrel 或 Kafka** 这样的队列服务。
- `parallelismHint(6)` 设置并发度。

**batch 切分示意**：输入的 sentence stream 被拆成若干 batch（每批 3 条，超出后循环）：

```
batch 1                                     batch 2
the cow jumped over the moon                the cow jumped over the moon
man went to the store and bought ...        man went to the store and bought ...
score and seven years ago                   score and seven years ago
many apples can you eat                     ...
```

```java
public class Split extends BaseFunction {
    public void execute(TridentTuple tuple, TridentCollector collector) {
        String sentence = tuple.getString(0);
        for (String word : sentence.split("")) {
            collector.emit(new Values(word));
        }
    }
}
```

> [!warning] 原文疑似 bug
> `Split` 里写的是 `sentence.split("")`（空串正则），而 1.3.3 的 `SplitSentenceBolt` 用的是 `sentence.split(" ")`（空格）。
> **按空格分词才能拆出单词，`split("")` 会拆成单个字符**。**原文此处与上文不一致，照录并标注。**

**Trident 的"恰好一次"如何保证**：

- 实时任务的关键是如何处理**数据更新的幂等问题**：任务可能失败或重启 → 更新操作可能被重复执行 → 发送到 `Count` 的数据可能因节点重启或网络原因**重复发送** → **重复计数**。
- Trident 的做法：
  1. 数据**按批**发送，每批分配一个 **Transaction id**
  2. 每完成一批计数，就把**统计结果连同 Transaction id 放入存储介质**；**下次再有同样的 Transaction id 的数据到达就被忽略**
  3. 每批数据的 Transaction id **严格顺序**：**id=2 没处理完成，id=3 就不会被处理**

##### 8.3 消费和生产 Field

- Trident 的数据模型称作 **`TridentTuple`**：**带名字的 value 列表**。
- 在 topology 中，tuple 是在**顺序的操作集合（Operation）** 中**增量生成**的。
- Operation 通常包含**一组输入字段（input field）** 和**提交的功能字段（function field）**；输入字段通常取 tuple 的一个**子集**作为输入，功能字段则是**命名提交的字段**。

###### 8.3.1 输入 Field 例子

```java
// 声明名为 "students" 的 stream，含名字、性别、分数等；只按 "score" 过滤出 > 60 的学生
students.each(new Fields("score"), new ScoreFilter());
```

```java
public class ScoreFilter extends BaseFilter {
    public boolean isKeep(TridentTuple tuple) {
        return tuple.getInteger(0) > 60;
    }
}
```

> [!note] 自动映射
> `TridentTuple` 输入的参数**只含有 "score" 字段**——当选择输入字段时，**Trident 会自动映射出一个 tuple 的子集**。
> 所以 `tuple.getInteger(0)` 拿到的是子集中的第 0 个（即 score），**不是原始 tuple 的第 0 个**。

###### 8.3.2 功能字段的解释

```java
public class AddAndSubFunction extends BaseFunction {
    public void execute(Trident tuple, TridentCollector collector) {
        int v1 = tuple.getInteger(0);
        int v2 = tuple.getInteger(1);
        int sub = v1 > v2 ? v1 - v2 : v2 - v1;
        collector.emit(new Values(v1 + v2, sub));   // 结果作为新 Field 提交
    }
}
```

```java
Calculate.each(new Fields("value_a", "value_b"), new AddAndSubFunction(), new Fields("Add", "Sub"));
```

- 新增的功能字段**被追加到输入 tuple 中**，每个 tuple 会比原来多出 `Add` 和 `Sub` 两个字段。

**用已有聚合函数实现**：

```java
// 结果只包含 "Sum"
Calculate.aggregate(new Fields("value_a"), new Sum(), new Fields("Sum"))

// 结果包含 "other_value" 和 "Sum"
Calculate.groupBy(new Fields("other_value"))
         .aggregate(new Fields("value_a"), new Sum(), new Fields("Sum"))
```

> [!note] 易错点
> 经过 `aggregate` 聚合后的 Fields **将只包含 "Sum" 字段**——**输入字段会被替换掉**（呼应 3.5："aggregator 会替换 tuple 的字段和值"）。
> 想保留分组字段，必须通过 **`groupBy`** 添加 grouping fields。

##### 8.4 State（状态保存）

- Trident 在读写**有状态的数据源**方面有很好的抽象；状态可以是 **topology 内部的**（如基于 HDFS 的内存式），也可以是**外部存储的**（如 Cassandra）。**它们的 API 一致**。
- Trident **以容错的方式管理状态**，因此遇到重试或错误时**状态的更新是幂等的**，即 **Trident topology 每个消息只会被处理一次**。

**实现"只处理一次"的三条语义**：

1. **tuples 被分成一组组小的集合（batch）来处理**
2. **每一个 batch 被分配一个唯一的 id（事务 id，txid）**；**batch 被重新处理时 txid 不变**
3. **batch 之间的状态更新是严格有序的**：**batch 2 的状态更新完成才能做 batch 3**

###### 8.4.1 Transactional Spouts

- **Transactional Spout 满足的条件**：
  1. **一个 batch 无论重发多少次，只有一个唯一且相同的 id**，同时**所包含的 tuple 完全一致**
  2. **一个 tuple 必须且最多属于一个 batch**

> [!warning] 极端情况下的致命问题
> 假设一批消息在被 bolt 消费时失败了，需要 spout 重发；**此时刚好消息中间件宕机了**。
> spout 为了保证重发时每批包含的 tuple 一致，**只能等待消息中间件恢复** → **整个处理卡住**。
> 这正是"不透明事务型 spout"存在的理由。

- 一般情况下，**自己的逻辑需要存储 transaction id**，用以判断该 batch 是否处理过。

###### 8.4.2 Opaque Transactional Spout

- **Opaque Transactional Spout 并不能确保一个 transaction id 对应的 batch 的一致性**：
  - **tuple 只在一个 batch 中被成功处理**；若 tuple 在一个 batch 中处理失败，**有可能在另一个 batch 中被成功处理**
  - 例：某个 tuple 第一次出现在 **txid=2** 的 batch 中，以后**有可能在 txid=4 的 batch 中再次出现**

- **代价**：**容错性好，但需要额外的"存储空间"** —— 除了 `value` 和 `txid`，还要在数据库中存储**之前的数据（`preValue`）**。

```
{ value = 4, preValue = 1, txid = 2 }
```

**情况 A：下一个 txid = 3，value = 2，与库中的 txid 不同**

→ 把 `value` 放到 `preValue`，新值加到 `value` 上：

```
{ value = 6, preValue = 4, txid = 3 }
```

**情况 B：txid 还是 2，value = 2，与库中的 txid 相同**

→ 库中的 value 是由**同一次 txid 的前一个 batch 更新而来**的，但 **batch 内容可能已经变化**，所以要**忽略它**：
做法是**把 value 更新为 `preValue + 本次 batch 的值`**：

```
{ value = 3, preValue = 1, txid = 2 }
```

> [!note] 记忆锚点（3.6.2 与 8.4.2 是同一机制的两种表述）
> **重复型（transactional）：新值 = 旧 value + 本批**（靠 txid 相等来去重重放）
> **不透明型（opaque）：新值 = preValue + 本批**（靠 preValue 兜底，允许 batch 内容变化）
> **存 `preValue` 就是用空间换容错。**

### 第 4 章 实时趋势分析

> [!tip] 本章定位
> **完整工程实战章**：`Logback → Kafka → Trident Topology → EWMA 滑动平均 → 阈值状态变更 → XMPP 告警`。
> 复习重点：`OpaqueTridentKafkaSpout` 的 offset 语义、**EWMA** 公式与 alpha 常量的来源、`ThresholdFilterFunction` 的"状态变更才通知"设计。

#### 4.1 概述（4.1 引言）

- 目标：**Storm + Trident 实现趋势分析计数**。
- 趋势分析 = **从数据流中识别模式**，比如：**特定事件的发生概率或计数达到了特定阈值**。
- 典型例子：发现社交媒体中话题的趋势。

#### 4.2 体系架构（4.2）

```
应用（使用 Logback 记日志的任意程序）
   ↓ 日志消息
Logback Kafka Appender ------> Kafka 队列
                                    ↑
                            Kafka Spout  ------> XMPP 消息 -----> XMPP 服务器 ----> IM 通知
```

##### 4.2.1 数据源应用程序

- 指**使用了 logback 框架记录 log 信息的任意程序**。

##### 4.2.2 Logback Kafka Appender

- Logback 框架允许定义**额外的输出源（appender）**，最通用的是 `FileAppender`。
- 本例实现一个 **把日志写入 [[Kafka]]** 的 appender。

> [!warning] 原文缺失提示
> 语料**从 4.2.2 直接跳到 4.2.4**，`4.2.3` 在本语料中缺失，不臆造。

##### 4.2.4 Kafka spout

- Kafka spout **从 Kafka 队列读取数据，并发射到 Storm 或 Trident topology 中**。
- 本例 topology 由**一系列内置和自定义的 Trident 组件**（functions, filters, state 等）构成，**监测数据流中的模式**；
- 当监测到特定模式时，topology **发送 tuple 到一个 function，由它发送 XMPP 消息**。

#### 4.4 实例程序（4.4）

> [!warning] 原文缺失提示
> 语料**从 4.2.4 直接跳到 4.4**，`4.3` 在本语料中缺失，不臆造。

- 使用 **SLF4J** 记录日志。程序**模拟日志按不同频率生成**；当发送频率状态更改、特定模式显现时，topology 可以识别这个模式并**通过发送通知来响应**。

```java
public class RogueApplication {
    private static final Logger LOG =
        LoggerFactory.getLogger("com.cjie.storm.trident.trend.RogueApplication");

    public static void main(String[] args) throws Exception {
        int slowCount = 6;
        int fastCount = 15;
        while (true) {
            // slow state：每 5 秒一条
            for (int i = 0; i < slowCount; i++) {
                LOG.warn("This is a warning (slow state).");
                Thread.sleep(5000);
            }
            // enter rapid state：每 1 秒一条
            for (int i = 0; i < fastCount; i++) {
                LOG.warn("This is a warning (rapid state).");
                Thread.sleep(1000);
            }
            // return to slow state
            for (int i = 0; i < slowCount; i++) {
                LOG.warn("This is a warning (slow state).");
                Thread.sleep(5000);
            }
        }
    }
}
```

| 状态 | 条数 | 间隔 | 速率 |
|---|---|---|---|
| slow state | 6 条 | 5000 ms | 0.2 条/秒 = **12 条/分钟** |
| rapid state | 15 条 | 1000 ms | 1 条/秒 = **60 条/分钟** |

> [!note] 与后文的呼应
> 后面阈值设为 **50 条/分钟**：12 < 50（BELOW），60 > 50（ABOVE）→ **状态切换**，触发告警。

**发送消息到 Kafka：自定义 Appender**

- Logback 提供 **`AppenderBase` 抽象类**，实现该类即可自定义 appender。
- 抽象方法：`protected void append(ILoggingEvent event);` —— `event` 表示一个日志事件，包括**事件属性以及事件消息本身**。
- **`start()`** 在 logback 初始化时调用，**`stop()`** 在对象释放时调用 → 本例用这两个方法**建立和断开与 Kafka 的连接**。

```java
public class KafkaAppender extends AppenderBase<ILoggingEvent> {
    private String topic;
    private String zookeeperHost;
    private Producer<String, String> producer;
    private Formatter formatter;

    // java bean 定义：用于从 logback.xml 注入配置值
    public String getTopic() { return topic; }
    public void setTopic(String topic) { this.topic = topic; }
    public String getZookeeperHost() { return zookeeperHost; }
    public void setZookeeperHost(String zookeeperHost) { this.zookeeperHost = zookeeperHost; }
    public Formatter getFormatter() { return formatter; }
    public void setFormatter(Formatter formatter) { this.formatter = formatter; }

    @Override
    public void start() {
        if (this.formatter == null) {
            this.formatter = new MessageFormatter();
        }
        super.start();
        Properties props = new Properties();
        props.put("zk.connect", this.zookeeperHost);
        props.put("serializer.class", "kafka.serializer.StringEncoder");
        ProducerConfig config = new ProducerConfig(props);
        this.producer = new Producer<String, String>(config);
    }

    @Override
    public void stop() {
        super.stop();
        this.producer.close();
    }

    @Override
    protected void append(ILoggingEvent event) {
        String payload = this.formatter.format(event);
        ProducerData<String, String> data = new ProducerData<String, String>(this.topic, payload);
        this.producer.send(data);
    }
}
```

| 配置项 | 值 | 说明 |
|---|---|---|
| `zk.connect` | `this.zookeeperHost` | Kafka 通过 ZooKeeper 发现 broker |
| `serializer.class` | `kafka.serializer.StringEncoder` | 字符串编码 |

#### 4.5 日志分析 topology（4.5）

**topology 执行的 6 步操作**：

1. 接收并且**解析 JSON 格式**的原始数据
2. **提取且发射需要的字段**
3. **更新指数移动平均值**（EWMA）function
4. 判断移动平均值**是否超过特定阈值**
5. **过滤掉除状态变更之外的**所有事件
6. 发送**即时消息通知**（XMPP）

##### 4.5.1 Kafka spout

```java
TridentTopology topology = new TridentTopology();

// Kafka java api 建立一个待连接的 Kafka 主机
StaticHosts kafkaHosts = KafkaConfig.StaticHosts.fromHostString(
        Arrays.asList(new String[]{"localhost"}), 1);

TridentKafkaConfig spoutConf = new TridentKafkaConfig(kafkaHosts, "log-analytics");

// 写给 kafka 队列的数据就是字符串，因此使用 Storm-Kafka 内置的 StringScheme 类；
// StringScheme 从 Kafka 读取数据作为字符串处理，并在 tuple 中输出一个叫 str 的字段
spoutConf.scheme = new StringScheme();

/**
 * 默认 Kafka 部署时会先查找 ZooKeeper 的状态信息，尝试从上次的位置读取数据。
 * 这个特性通过下面的方法覆盖：
 *   -2（最早的位置）：spout 回退从队列开始读取数据
 *   -1（最后位置）：spout 快进并从队列末尾开始读取数据
 *   微秒时间戳：从给定时间点读取
 */
spoutConf.forceStartOffsetTime(-1);

// 建立一个不透明事务型的 Kafka spout
OpaqueTridentKafkaSpout spout = new OpaqueTridentKafkaSpout(spoutConf);
Stream spoutStream = topology.newStream("kafka-stream", spout);
```

| 参数 | 值 | 含义 |
|---|---|---|
| `forceStartOffsetTime` | `-2` | 最早位置（从队列头开始读） |
| | `-1` | **最后位置**（快进到队列末尾，本例用它） |
| | 微秒时间戳 | 从给定时间点读 |
| `scheme` | `StringScheme` | 输出单字段 **`str`** |
| spout 类型 | `OpaqueTridentKafkaSpout` | **不透明事务型**（呼应 3.6.2 / 8.4.2：容错更好，需存 preValue） |

##### 4.5.2 JSON project function

- Kafka spout 发出的数据流只有**一个字段 `str`**，里面是**日志事件的 JSON 数据**。
- 需要一个 Trident function 来**解析读入的数据并输出/发射需要的字段**。

```java
public class JsonProjectFunction extends BaseFunction {
    private Fields fields;

    public JsonProjectFunction(Fields fields) {
        this.fields = fields;
    }

    public void execute(TridentTuple tuple, TridentCollector collector) {
        String json = tuple.getString(0);
        Map<String, Object> map = (Map<String, Object>) JSONValue.parse(json);
        Values values = new Values();
        for (int i = 0; i < this.fields.size(); i++) {
            values.add(map.get(this.fields.get(i)));
        }
        collector.emit(values);
    }
}
```

```java
Fields jsonFields = new Fields("level", "timestamp", "message", "logger");
Stream parsedStream = spoutStream.each(new Fields("str"),
        new JsonProjectFunction(jsonFields), jsonFields);
```

- 构造函数用 `Fields` 对象决定**要从 JSON 中查找哪个字段的数据向外发射**；执行时解析 `str` 字段的 JSON，遍历 `Fields` 提取并发射。

##### 4.5.3 计算移动平均值

- 用一个 function 计算 **指数移动平均值（EWMA, Exponentially Weighted Moving Average）**。
- **移动平均值常用来在事件序列数据中消除短期波动、展示长期趋势**（最常见例子：股票在市场上的波动）。
- **平滑效果通过在计算中考虑历史值实现**；计算一个移动平均值**只需要少量状态**——对于事件序列，**只需记录上次发生的时间和上次算出的移动平均值**。

```
diff = currentTime - lastEventTime
currentAverage = (1.0 - alpha) * diff + alpha * lastAverage
```

> [!note] alpha 的含义
> **alpha 决定了一段时间内的平滑水平**。**alpha 越趋近于 1，历史值对当前平均值的影响越大，平滑度越高**。

##### 4.5.4 添加一个滑动窗口

- **动机**：某些情况下需要**降低历史值对当前移动平均值的影响**（如两次事件间隔较长时，需重置平滑作用）。
- alpha 较小时可能不需要这么做（平滑效果已经很小）；**alpha 较大时需要适当降低平滑效果的影响**。

**具体场景**：一个很少发生的网络错误事件，偶尔出现小峰值通常是没问题的，所以想**平滑掉这些小峰值**，只有**连续峰值出现时**才通知。
但如果平均一周才发生一次（达不到通知阈值），而某一天一小时内出现多个 —— **alpha 较大的平滑效果可能抵消了峰值，导致事件一直无法被触发**。

**解决办法：引入滑动窗口**（已保留上一事件时间戳与当前平均值，实现非常简单）：

```
if (currentTime - lastEventTime) > slideWindowInterval
    currentAverage = 0
end if
```

**EWMA 完整实现**：

```java
public class EWMA implements Serializable {
    public static enum Time {
        MILLISECONDS(1),
        SECONDS(1000),
        MINUTES(SECONDS.getTime() * 60),
        HOURS(MINUTES.getTime() * 60),
        DAYS(HOURS.getTime() * 24),
        WEEKS(DAYS.getTime() * 7);
        private long millis;
        private Time(long millis) { this.millis = millis; }
        public long getTime() { return this.millis; }
    }

    // Unix load average-style alpha constants
    public static final double ONE_MINUTE_ALPHA     = 1 - Math.exp(-5d / 60d / 1d);
    public static final double FIVE_MINUTE_ALPHA    = 1 - Math.exp(-5d / 60d / 5d);
    public static final double FIFTEEN_MINUTE_ALPHA = 1 - Math.exp(-5d / 60d / 15d);

    private long window;
    private long alphaWindow;
    private long last;
    private double average;
    private double alpha = -1D;
    private boolean sliding = false;

    public EWMA sliding(double count, Time time) { return this.sliding((long)(time.getTime() * count)); }
    public EWMA sliding(long window) { this.sliding = true; this.window = window; return this; }

    public EWMA withAlpha(double alpha) {
        if (!(alpha > 0.0D && alpha <= 1.0D)) {
            throw new IllegalArgumentException("Alpha must be between 0.0 and 1.0");
        }
        this.alpha = alpha;
        return this;
    }
    public EWMA withAlphaWindow(long alphaWindow) { this.alpha = -1; this.alphaWindow = alphaWindow; return this; }
    public EWMA withAlphaWindow(double count, Time time) { return this.withAlphaWindow((long)(time.getTime() * count)); }

    public void mark() { mark(System.currentTimeMillis()); }

    public synchronized void mark(long time) {
        if (this.sliding) {
            if (time - this.last > this.window) {
                this.last = 0;                 // reset the sliding window
            }
        }
        if (this.last == 0) {
            this.average = 0;
            this.last = time;
        }
        long diff = time - this.last;
        double alpha = this.alpha != -1.0 ? this.alpha
                : Math.exp(-1.0 * ((double) diff / this.alphaWindow));
        this.average = (1.0 - alpha) * diff + alpha * this.average;
        this.last = time;
    }

    public double getAverage() { return this.average; }
    public double getAverageIn(Time time) {
        return this.average == 0.0 ? this.average : this.average / time.getTime();
    }
    public double getAverageRatePer(Time time) {
        return this.average == 0.0 ? this.average : time.getTime() / this.average;
    }
}
```

| 要点 | 说明 |
|---|---|
| alpha 常量来源 | **模仿 Unix load average**：`1 - Math.exp(-5d / 60d / N)`，N = 1/5/15 分钟 |
| `sliding(window)` | 开启滑动窗口；`mark()` 时若 `time - last > window` 则**把 last 置 0 → average 归零** |
| `withAlpha(alpha)` | 直接给 alpha，**必须在 (0.0, 1.0] 区间**，否则抛 `IllegalArgumentException` |
| `withAlphaWindow(w)` | 不固定 alpha，改用 `alpha = exp(-diff / alphaWindow)` —— **间隔越长，alpha 越小，历史影响越小** |
| `mark()` 无参 | 用**当前时间**计算；因需要**用日志事件发生时的时间戳**计算，故重写为可接受指定时间的版本 |
| `getAverage()` | 返回多次 `mark()` 之间的**平均间隔**（毫秒） |
| `getAverageRatePer(time)` | **速率** = `time.getTime() / average` —— 例如"每分钟多少条" |

##### 4.5.5 实现滑动平均 function

```java
public class MovingAverageFunction extends BaseFunction {
    private static final Logger LOG = LoggerFactory.getLogger(BaseFunction.class);
    private EWMA ewma;
    private EWMA.Time emitRatePer;

    public MovingAverageFunction(EWMA ewma, EWMA.Time emitRatePer) {
        this.ewma = ewma;
        this.emitRatePer = emitRatePer;
    }

    public void execute(TridentTuple tuple, TridentCollector collector) {
        this.ewma.mark(tuple.getLong(0));
        LOG.debug("Rate: {}", this.ewma.getAverageRatePer(this.emitRatePer));
        collector.emit(new Values(this.ewma.getAverageRatePer(this.emitRatePer)));
    }
}
```

- `execute()` 从**读入 tuple 的第一个字段**取 LONG 值，用它调用 `mark()` 更新平均速率，并**发射当前平均值**。
- Trident 的 Function 在 tuple 里**添加了一个字段作为平均速率**。

```java
EWMA ewma = new EWMA().sliding(1.0, Time.MINUTES).withAlpha(EWMA.ONE_MINUTE_ALPHA);
Stream averageStream = parsedStream.each(new Fields("timestamp"),
        new MovingAverageFunction(ewma, Time.MINUTES), new Fields("average"));
```

##### 4.5.6 按照阀值进行过滤

- 使用时定义一个**速率阈值**，**超过时触发事件通知**；当平均速率**跌至阈值以下（意味着恢复正常）也会发送一个通知**。
- 实现 = **一个 function + 一个 Trident filter**：
  - **function**：把当前状态与前一个状态比较，**判断是否发生了状态变化**（阈值上↔下），是则发射 `true`，否则 `false`
  - **filter**：用这个布尔值**过滤掉那些不引起状态变化的事件**

```java
public class ThresholdFilterFunction extends BaseFunction {
    private static enum State { BELOW, ABOVE; }
    private State last = State.BELOW;
    private double threshold;

    public ThresholdFilterFunction(double threshold) { this.threshold = threshold; }

    public void execute(TridentTuple tuple, TridentCollector collector) {
        double val = tuple.getDouble(0);
        State newState = val < this.threshold ? State.BELOW : State.ABOVE;
        boolean stateChange = this.last != newState;
        collector.emit(new Values(stateChange, threshold));
        this.last = newState;
        LOG.debug("State change? -->{}", stateChange);
    }
}
```

```java
public class BooleanFilter extends BaseFilter {
    public boolean isKeep(TridentTuple tuple) {
        return tuple.getBoolean(0);
    }
}
```

```java
ThresholdFilterFunction tff = new ThresholdFilterFunction(50D);
Stream thresholdStream = averageStream.each(new Fields("average"), tff,
        new Fields("change", "threshold"));
Stream filteredStream = thresholdStream.each(new Fields("change"), new BooleanFilter());
```

> [!note] 设计亮点
> 告警不是"超阈值就发"，而是**"状态发生翻转才发"** —— 避免持续超阈值时**刷屏式重复告警**。
> 这是实时告警系统最常见的正确做法。

#### 4.6 最终的 topology（4.6）

```java
public class LogAnalysisTopology {
    public static StormTopology buildTopology() {
        TridentTopology topology = new TridentTopology();

        KafkaConfig.StaticHosts kafkaHosts = KafkaConfig.StaticHosts.fromHostString(
                Arrays.asList(new String[]{"testserver"}), 1);
        TridentKafkaConfig spoutConf = new TridentKafkaConfig(kafkaHosts, "log-analysis");
        spoutConf.scheme = new SchemeAsMultiScheme(new StringScheme());
        spoutConf.forceStartOffsetTime(-1);
        OpaqueTridentKafkaSpout spout = new OpaqueTridentKafkaSpout(spoutConf);
        Stream spoutStream = topology.newStream("kafka-stream", spout);

        Fields jsonFields = new Fields("level", "timestamp", "message", "logger");
        Stream parsedStream = spoutStream.each(new Fields("str"),
                new JsonProjectFunction(jsonFields), jsonFields);
        parsedStream = parsedStream.project(jsonFields);   // 该数据流仅包含需要的数据

        // 建立 1 分钟的滑动窗口 EWMA 实例，配置 MovingAverageFunction 发送当前一分钟的速率
        EWMA ewma = new EWMA().sliding(1.0, EWMA.Time.MINUTES)
                              .withAlpha(EWMA.ONE_MINUTE_ALPHA);
        Stream averageStream = parsedStream.each(new Fields("timestamp"),
                new MovingAverageFunction(ewma, EWMA.Time.MINUTES), new Fields("average"));

        // 阈值为 50：平均速率超过 50/分钟 或跌至 50/分钟以下，都会收到通知
        ThresholdFilterFunction tff = new ThresholdFilterFunction(50D);
        Stream thresholdStream = averageStream.each(new Fields("average"), tff,
                new Fields("change", "threshold"));
        Stream filteredStream = thresholdStream.each(new Fields("change"), new BooleanFilter());

        filteredStream.each(filteredStream.getOutputFields(),
                new XMPPFunction(new NotifyMessageMapper()), new Fields());
        return topology.build();
    }

    public static void main(String[] args) throws Exception {
        Config conf = new Config();
        conf.put(XMPPFunction.XMPP_USER,     "storm@budreau.local");
        conf.put(XMPPFunction.XMPP_PASSWORD, "storm");
        conf.put(XMPPFunction.XMPP_SERVER,   "budreau.local");
        conf.put(XMPPFunction.XMPP_TO,       "tgoetz@budreau.local");
        conf.setMaxSpoutPending(5);

        if (args.length == 0) {
            LocalCluster cluster = new LocalCluster();
            cluster.submitTopology("log-analysis", conf, buildTopology());
        } else {
            conf.setNumWorkers(3);
            StormSubmitter.submitTopology(args[0], conf, buildTopology());
        }
    }
}
```

| 配置 / 代码点 | 说明 |
|---|---|
| `parsedStream.project(jsonFields)` | **投影**：只保留 `level/timestamp/message/logger`，丢掉多余的 `str` |
| `conf.setMaxSpoutPending(5)` | 限制**未完成的 batch 数量**（背压），防止 spout 无限发 |
| `conf.setNumWorkers(3)` | 提交到**远程集群**时才设 3 个 worker；**本地模式不设**（恒 1 个 JVM） |
| `XMPPFunction` | 终结 function，把结果以 **XMPP 即时消息**发出 |
| 4 个 XMPP 配置 | `XMPP_USER` / `XMPP_PASSWORD` / `XMPP_SERVER` / `XMPP_TO` |

> [!info] 建议复习原书图表：第 4 章 体系架构图（4.2）
> 一句话概括：该图展示 **「应用 → Logback Kafka Appender → Kafka 队列 → Kafka Spout → Trident topology → XMPP 服务器 → IM 通知」** 的单向链路；
> 核心结论是**日志采集与流计算通过 Kafka 解耦**，topology 侧只需面向 Kafka 编程，应用侧完全无感知。

### 第 6 章 人工智能

> [!tip] 本章定位
> **"用流计算做递归"的反直觉实战**。核心难点不是算法（**极小极大算法**），而是 **Trident/Storm 的编程模型不支持返回值与字段改写** → 被迫用「两个拓扑 + 两个内存队列」把递归拆开。
> 复习重点：**6.2.2 六个问题 → 6.2.3 六个对策** 这一一对应的表格。

**场景**：写一个 AI 游戏系统（**井字棋**），包括**同步和异步**两个子系统：
- **异步部分**：持续运行，计算游戏中的最优选择
- **同步部分**：提供 **web 接口**，给定游戏状态，返回最佳移动线路

> [!warning] 原文缺失提示
> 语料**从 6.1 直接跳到 6.2.2**，`6.2` 的引言与 `6.2.1` 在本语料中缺失；`6.3.1`（数据模型说明项）也无独立编号段落，只有 6.3 引言 + 6.3.2/6.3.3/6.3.4。不臆造。

#### 6.1 为应用场景进行设计（6.1）

- 井字棋 AI 实现方式：**树形递归查找当前玩家的最优解**。树的**每个节点是一个游戏状态**，一个节点的**子节点**是当前状态下**通过合法步骤可走出的所有步骤**。
- 遍历树查找最佳步骤的方法之一是 **极小极大算法（minimax）**：采取遍历的方法给每个游戏状态算出最佳分数。
- **核心假设**：**一个对手的好分数就是当前玩家的坏分数** → 实际上就是**求每个当前游戏状态的最大值和最小值**（极大层/极小层交替）。

```
// maximizing 表示需要查找最大值还是最小值；depth 用于决定是否终止递归
miniMax(board, depth, maximizing)
    if (depth <= 0)
        return score(board)
    else
        children = move(board)          // 返回当前状态下所有可行步骤的棋盘状态
        if (maximizing) {
            bestValue = -∞
            for (child : children)
                value = miniMax(child, depth-1, false)
                if (value > bestValue) { bestValue = value }
            return bestValue
        } else {
            bestValue = +∞
            for (child : children)
                value = miniMax(child, depth-1, false)
                if (value < bestValue) { bestValue = value }
            return bestValue
        }
```

> [!warning] 原文 BUG（照实标注，不圆场）
> 伪代码的 **minimizing 分支里递归调用写成了 `miniMax(child, depth-1, false)`**，与 maximizing 分支**完全相同**。
> 按极小极大的语义，**极小层递归后应该切换到极大层**（应为 `true`）。**原文此处存在明显笔误。**

**叶子节点打分规则**：每个非叶子节点的分值是它后代的**最小值或最大值**；叶子节点必须把游戏状态解释为一个对应分值（三种可能：**自己赢 / 对手赢 / 平局**）。

**通过计算棋盘状态间的连线来积分 —— 有 8 种考虑的连线：3 条水平 + 3 条垂直 + 2 条对角线**。

| 连线情况 | 分值 |
|---|---|
| 自己三个格子连线 | **+1000** |
| 自己两个格子连线 | **+10** |
| 自己一个格子 | **+1** |
| 对手三个格子连线 | **−1000** |
| 对手两个格子连线 | **−10** |
| 对手一个格子 | **−1** |
| 赢 / 输 / 平 | **+1000 / −1000 / 0** |

> [!warning] 原文矛盾（正文 vs 代码，显式标注）
> **正文 6.1 的打分表**写的是 `三连 = +1000、两连 = +10、单格 = +1`；
> **6.3 的 `Board.scoreLine()` 代码**实际用的是 `三连 = 10000、两连 = 100、单格 = 10`（**整整大一个数量级**）。
> 而 `Board.isEndState()` 的判断条件是 `Math.abs(score("X")) > 1000`。
> **若按正文的 1000 计分，"三连 = 1000" 不满足 `> 1000`，终局判定会失效**——说明**代码（10000）才是可用的版本，正文表格与代码不自洽**。

#### 6.2 递归在 Trident 中的实现（6.2）

##### 6.2.2 实现递归

- **期望**：一个方法允许**数据流将结果数据反馈给它自身**（即递归）。

**设计（第一版，单拓扑）**：

| 组件 | 作用 |
|---|---|
| `BoardSpout` | 在 `currentBoard` 字段发射一个棋盘状态（3×3 数组）；第二个字段 `parents` 存储它**所有的祖先节点** |
| `isLeaf` filter | 判断是否达到**终止状态**（赢 / 输 / 平） |
| `GenerateBoard` function | 若未终止，发射**所有新的棋盘子状态**：用子节点棋盘状态的值**代替** `currentBoard` 值，并把当前 `currentBoard` 添加到 `parent` 字段的节点列表中。可将 tuple 发射回 spout，也可绕过 spout 直接发给 `isLeaf` filter |
| `ScoreFunction` | 若 `isLeaf` 判定为结束状态，给 `currentBoard` 打分，并**用新的分数更新所有的祖先节点**；分值**持久化到 `GameTree` State 中** |
| 更新父节点 | 遍历所有祖先节点，查询当前节点的最大（小）值；若子节点分值是新的最大（小）值，就持久化新值 |

**上述实现遇到的 6 个问题（必背）**：

| # | 问题 | 说明 |
|---|---|---|
| ① | **访问 function 的返回值** | Storm 和 Trident **不提供返回下游 function 结果的机制** → 必须把**调用栈用祖先节点列表的形式**维护 |
| ② | **不变的 tuple 字段** | 在 `GenerateBoard` 中**替换 `currentBoard` 不可能** —— **Trident 中 tuple 字段的值不可改变** |
| ③ | **预先声明字段** | 为避开不变性，只能**总是给 tuple 添加新字段**（每层添加一个），但**所有字段必须在 topology 发布前声明好** |
| ④ | **递归中的 tuple 确认应答** | 最初的 tuple 在**所有子节点都被考虑完、并给状态树给出对应分值之前**不应确认应答 → 但**这可能导致超时** |
| ⑤ | **向多个 stream 输出** | `isLeaf` filter 需要**多个输出路径**，而 **Trident 没有从一个 function 发射多个 stream 的方法** → 只能**把数据流分支，在每个分支上各应用 filter** |
| ⑥ | **写入之前读取（竞态）** | 两个独立线程运行时，**多个子节点可能同时完成**并**同时尝试判断同一个父节点的最大分值** |

##### 6.2.3 解决这些问题

**对策 1：拆成两个 topology**

| Topology | 职责 |
|---|---|
| **Recursion Topology** | 执行实际递归操作 —— **在系统中枚举所有棋盘状态** |
| **Scoring Topology** | 执行计算分值 —— **计算枚举出的所有棋盘状态的分值** |

**对策 2：引入两个队列来引起递归**

| 队列 | 生产者 / 消费者 | 消息格式 |
|---|---|---|
| **Work Queue** | Recursion Topology 通过 **Work Spout** 消费；非叶子节点时把**子节点的棋盘状态**写回该队列 | `(board, parents[])`，`parents` 包含**所有祖先节点的棋盘状态** |
| **Scoring Queue** | 叶子节点时把棋盘状态写入；**Scoring Topology** 用 **Scoring Spout** 读取 | 同上 |

- **Scoring Function** 计算节点分值，然后**发射当前节点的分值以及这个节点的祖先节点**。

**对策 3：状态更新 —— 把查询和写封装到一个单独的 function 中**（解决竞态 ⑥）。

**对策 4：明确对 tuple 的应答**（解决 ④）：

| Topology | 何时 ack |
|---|---|
| 第一个（Recursion） | ① **已枚举并把所有后代节点写入队列**；或 ② **已把节点写入求积分队列** |
| 第二个（Scoring） | **当前棋盘状态和它的祖先都已根据叶子节点的分值完成更新**之后 |

**对策 5：Work Spout 发出的数据流复制为两个**（解决 ⑤：绕开"不能从同一个 function 发射多个数据流"的约束）。

| 原问题 | 对策 |
|---|---|
| ① 无返回值 | 用**祖先节点列表**维护调用栈 |
| ② 字段不可变 | 总是**添加新字段**（对策 3 的延伸）+ 预先声明 |
| ③ 字段需预先声明 | 每层添加一个字段，**topology 发布前声明好** |
| ④ 应答时机与超时 | 拆成两个 topology，各自明确 ack 条件 |
| ⑤ 不能发多个 stream | **数据流分支**（复制 Work Spout 流） |
| ⑥ 读-写竞态 | 把**查询 + 写封装进同一个 function** |

#### 6.3 实现（6.3）

##### 6.3.1 数据模型

**`Board` 类**：把棋盘封装在多维字符串数组 `board` 中

```java
package com.packtpub.storm.model;

import java.io.Serializable;
import java.util.ArrayList;
import java.util.List;

public class Board implements Serializable {
    private static final long serialVersionUID = 1L;
    public static final String EMPTY = " ";
    public String[][] board = {{EMPTY, EMPTY, EMPTY},
                               {EMPTY, EMPTY, EMPTY},
                               {EMPTY, EMPTY, EMPTY}};

    public Board() { }

    public Board(String key) {
        for (int i = 0; i < 3; i++)
            for (int j = 0; j < 3; j++)
                this.board[i][j] = "" + key.charAt(i * 3 + j);
    }

    // 生成子节点棋盘状态：对每个空格尝试落子 player
    public List<Board> nextBoards(String player) {
        List<Board> boards = new ArrayList<Board>();
        for (int i = 0; i < 3; i++)
            for (int j = 0; j < 3; j++)
                if (board[i][j].equals(EMPTY)) {
                    Board newBoard = this.clone();
                    newBoard.board[i][j] = player;
                    boards.add(newBoard);
                }
        return boards;
    }

    // 终局判定：无子可下，或 |score| > 1000
    public boolean isEndState() {
        return (nextBoards("X").size() == 0 || Math.abs(score("X")) > 1000);
    }

    public int score(String player) {
        return scoreLines(player) - scoreLines(Player.next(player));
    }

    // 8 条连线：3 列 + 3 行 + 2 对角线
    public int scoreLines(String player) {
        int score = 0;
        // Columns
        score += scoreLine(board[0][0], board[1][0], board[2][0], player);
        score += scoreLine(board[0][1], board[1][1], board[2][1], player);
        score += scoreLine(board[0][2], board[1][2], board[2][2], player);
        // Rows
        score += scoreLine(board[0][0], board[0][1], board[0][2], player);
        score += scoreLine(board[1][0], board[1][1], board[1][2], player);
        score += scoreLine(board[2][0], board[2][1], board[2][2], player);
        // Diagonals
        score += scoreLine(board[0][0], board[1][1], board[2][2], player);
        score += scoreLine(board[2][0], board[1][1], board[0][2], player);
        return score;
    }

    public int scoreLine(String pos1, String pos2, String pos3, String player) {
        int score = 0;
        if (pos1.equals(player) && pos2.equals(player) && pos3.equals(player)) {
            score = 10000;                       // 三连
        } else if (pos1.equals(player) && pos2.equals(player) && pos3.equals(EMPTY) ||
                pos1.equals(EMPTY) && pos2.equals(player) && pos3.equals(player)) {
            score = 100;                         // 两连 + 一空（注意：只覆盖了 3 种排列中的 2 种）
        } else {
            if (pos1.equals(player) && pos2.equals(EMPTY) && pos3.equals(EMPTY) ||
                    pos1.equals(EMPTY) && pos2.equals(player) && pos3.equals(EMPTY) ||
                    pos1.equals(EMPTY) && pos2.equals(EMPTY) && pos3.equals(player)) {
                score = 10;                      // 单格
            }
        }
        return score;
    }

    public Board clone() {
        Board clone = new Board();
        for (int i = 0; i < 3; i++)
            for (int j = 0; j < 3; j++)
                clone.board[i][j] = this.board[i][j];
        return clone;
    }

    public String toString() { /* 打印 3x3 棋盘 */ }

    // 把 3x3 棋盘压成 9 字符串 key，用于状态存储
    public String toKey() {
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < 3; i++)
            for (int j = 0; j < 3; j++)
                sb.append(board[i][j]);
        return sb.toString();
    }
}
```

| 方法 | 作用 |
|---|---|
| `nextBoards(player)` | 生成**子节点棋盘状态**（枚举所有空格落子） |
| `isEndState()` | 判断游戏是否结束 |
| `scoreLines(player)` | 对当前棋盘状态**计算分值**（8 条连线） |
| `toKey()` | 把棋盘压成 **9 字符字符串**，作为状态存储的 key |

> [!warning] 代码细节（两处需留意）
> 1. `Board(String key)` 用 `key.charAt(i*3 + j)` 还原棋盘 —— **要求 key 长度至少 9**，与 `toKey()` 配套。
> 2. `scoreLine` 判定"两连"时**只写了 2 种排列**（`PP E` 和 `E PP`），**漏了 `P E P`**（中间为空的三连）—— 这是**原文代码的疏漏，照录**。

**`GameState` 类**：封装棋盘状态和当前玩家

```java
public class GameState implements Serializable {
    private static final long serialVersionUID = 1L;
    private Board board;
    private List<Board> history;     // 对应 6.2.2 的 "parents"
    private String player;
    static private Random generator = new Random();

    public GameState(Board board, List<Board> history, String player) { /* ... */ }

    public Board getBoard()     { return board; }
    public List<Board> getHistory() { return history; }
    public String getPlayer()   { return player; }

    // 随机对局直到终局，返回带 history 的 GameState
    public static GameState playAtRandom(Board currentBoard, String player) {
        List<Board> history = new ArrayList<Board>();
        while (!currentBoard.isEndState()) {
            List<Board> boards = currentBoard.nextBoards(player);
            int move = generator.nextInt(boards.size());
            history.add(currentBoard);
            player = Player.next(player);
            currentBoard = boards.get(move);
        }
        return new GameState(currentBoard, history, player);
    }

    public int score() { return this.board.score(this.player); }
}
```

**`Player` 类**：

```java
public class Player {
    public static String next(String current) {
        if (current.equals("X")) return "O";
        else return "X";
    }
}
```

##### 6.3.2 Recursive Topology

```java
public class RecursiveTopology {
    private static final Logger LOG = LoggerFactory.getLogger(RecursiveTopology.class);

    public static StormTopology buildTopology() {
        LOG.info("Building topology.");
        TridentTopology topology = new TridentTopology();

        // 工作内存队列：读入的数据流由单独一个 spout 从 Work Queue 中读取生成
        LocalQueueEmitter<GameState> workSpoutEmitter = new LocalQueueEmitter<GameState>("WorkQueue");
        LocalQueueSpout<GameState> workSpout = new LocalQueueSpout<GameState>(workSpoutEmitter);
        GameState initialState = new GameState(new Board(), new ArrayList<Board>(), "X");
        workSpoutEmitter.enqueue(initialState);      // 注入根节点（空棋盘，X 先手）

        // 计算分值的队列
        LocalQueueEmitter<GameState> scoringSpoutEmitter = new LocalQueueEmitter<GameState>("ScoringQueue");

        Stream inputStream = topology.newStream("gamestate", workSpout);

        // 分支一：过滤只留下游戏结束的棋盘状态 → 写入 Scoring Queue
        inputStream.each(new Fields("gamestate"), new isEndGame())
                .each(new Fields("gamestate"),
                        new LocalQueuerFunction<GameState>(scoringSpoutEmitter),
                        new Fields(""));

        // 分支二：生成新的棋盘状态 → 把所有后代节点写入 Work Queue（递归的"自我调用"）
        inputStream.each(new Fields("gamestate"), new GenerateBoards(), new Fields("children"))
                .each(new Fields("children"),
                        new LocalQueuerFunction<GameState>(workSpoutEmitter),
                        new Fields());

        return topology.build();
    }

    public static void main(String[] args) throws Exception {
        final Config conf = new Config();
        final LocalCluster cluster = new LocalCluster();
        LOG.info("Submitting topology.");
        cluster.submitTopology("recursiveTopology", conf, RecursiveTopology.buildTopology());
        LOG.info("Topology submitted.");
        Thread.sleep(600000);        // 跑 10 分钟
    }
}
```

> [!note] 递归是怎么"转"起来的（本章最关键的机制）
> **Trident 本身没有递归**。这里的递归是**用队列闭环实现的**：
> `Work Spout 出队 → GenerateBoards 生成子节点 → LocalQueuerFunction 把子节点写回 Work Queue → Work Spout 再次出队`……
> 换句话说，**递归调用栈被外化成了一个内存队列**，父子关系靠 `GameState.history`（即 `parents`）显式携带。

##### 6.3.3 队列交互

**`LocalQueueEmitter<T> implements Emitter<Long>`** —— 内存队列实现

```java
public class LocalQueueEmitter<T> implements Emitter<Long>, Serializable {
    private static final long serialVersionUID = 1L;
    public static final int MAX_BATCH_SIZE = 1000;
    public static AtomicInteger successfulTransactions = new AtomicInteger(0);

    // 队列保存在一个 map 中的 BlockingQueue
    private static Map<String, BlockingQueue<Object>> queues = new HashMap<String, BlockingQueue<Object>>();
    private String queueName;

    public LocalQueueEmitter(String queueName) {
        queues.put(queueName, new LinkedBlockingQueue<Object>());
        this.queueName = queueName;
    }

    // 当队列中有数据，且当前处理的数据还没达到一批数据量的上限，就继续从队列中读取
    @Override
    public void emitBatch(TransactionAttempt tx, Long coordinatorMeta, TridentCollector collector) {
        int size = 0;
        LOG.debug("Getting batch for [" + tx.getTransactionId() + "]");
        while (size <= MAX_BATCH_SIZE) {
            List<Object> values = new ArrayList<Object>();
            try {
                values.add(getQueue().take());     // 阻塞取
            } catch (InterruptedException ex) {
                // do something smart
            }
            collector.emit(values);
            size++;
        }
        LOG.info("Emitted [" + size + "] elements in [" + tx.getTransactionId()
                + "], [" + getQueue().size() + "] remain in queue.");
    }

    @Override
    public void success(TransactionAttempt tx) { successfulTransactions.incrementAndGet(); }

    public void enqueue(T work) { this.getQueue().add(work); }

    public BlockingQueue<Object> getQueue() { return LocalQueueEmitter.queues.get(this.queueName); }

    @Override
    public void close() { }
}
```

| 要点 | 说明 |
|---|---|
| `MAX_BATCH_SIZE = 1000` | 每个 batch 最多取 1000 条 |
| 队列存储 | `static Map<String, BlockingQueue<Object>>` —— **按 queueName 隔离**（`"WorkQueue"` / `"ScoringQueue"`） |
| 实现 `Emitter<Long>` | 即 3.3 的 Trident spout 发射器接口；`emitBatch` 就是"从队列取一批发出去" |

> [!warning] 代码细节
> `emitBatch` 的循环条件是 `while (size <= MAX_BATCH_SIZE)`，且用**阻塞的 `take()`** —— 队列空时会**一直阻塞等待**，直到凑够 1000+1 条。
> 这是**演示代码的简化写法**，生产环境需要配合超时/空闲退出，否则 topology 会挂住。

**`LocalQueuerFunction<T> extends BaseFunction`** —— 让 function 直接往 spout 的队列写数据

```java
public class LocalQueuerFunction<T> extends BaseFunction {
    private static final long serialVersionUID = 1L;
    LocalQueueEmitter<T> emitter;

    public LocalQueuerFunction(LocalQueueEmitter<T> emitter) { this.emitter = emitter; }

    @SuppressWarnings("unchecked")
    @Override
    public void execute(TridentTuple tuple, TridentCollector collector) {
        T object = (T) tuple.get(0);
        Log.debug("Queueing [" + object + "]");
        this.emitter.enqueue(object);
    }
}
```

- 关键点：**该类使用 spout 的 emitter 进行实例化** → 允许 **function 直接把数据写进 spout 的队列**。这就是"闭环"能成立的另一半。

##### 6.3.4 function 和 filter

**`isEndGame extends BaseFilter`** —— 判断是否终局

```java
public class isEndGame extends BaseFilter {
    private static final long serialVersionUID = 1L;

    @Override
    public boolean isKeep(TridentTuple tuple) {
        GameState gameState = (GameState) tuple.get(0);
        boolean keep = (gameState.getBoard().isEndState());
        if (keep) { LOG.info("END GAME [" + gameState + "]"); }
        return keep;
    }
}
```

**`GenerateBoards extends BaseFunction`** —— 把当前棋盘状态加入历史，并把子节点 GameState 加入队列

```java
public class GenerateBoards extends BaseFunction {
    private static final long serialVersionUID = 1L;

    @Override
    public void execute(TridentTuple tuple, TridentCollector collector) {
        GameState gameState = (GameState) tuple.get(0);
        Board currentBoard = gameState.getBoard();

        List<Board> history = new ArrayList<Board>();
        history.addAll(gameState.getHistory());
        history.add(currentBoard);                 // 当前棋盘入历史

        if (!currentBoard.isEndState()) {
            String nextPlayer = Player.next(gameState.getPlayer());
            List<Board> boards = gameState.getBoard().nextBoards(nextPlayer);
            for (Board b : boards) {
                GameState newGameState = new GameState(b, history, nextPlayer);
                List<Object> values = new ArrayList<Object>();
                values.add(newGameState);
                collector.emit(values);            // 发射所有子节点
            }
        } else {
            Log.debug("End game found! [" + currentBoard + "]");
        }
    }
}
```

> [!question] 自测
> 为什么 `GenerateBoards` 里 `history.add(currentBoard)` 要**先复制再添加**（`history.addAll(...)` 而不是直接 `getHistory().add(...)`）？
> **答**：Trident 中 **tuple 字段不可变**（6.2.2 问题 ②）。直接改传入的 `GameState.history` 既不生效也会污染上游共享对象；**新建一个 list 再 add**，然后把新 `GameState` 发射出去，才是"添加新值"的正确姿势。

### 第 7 章 整合 Druid

> [!tip] 本章定位
> **收尾实战章，语料极短（508 字符）**，只覆盖 7.1 使用场景与 7.2 集成一个非事务系统的开头。
> 核心结论：**实时聚合结果需要一个"能扛 ad-hoc 查询"的存储 → 选 **Druid**，因为它 = 列式布局 + 无共享架构 + 高级索引**。

**总起**：扩展 **Trident** 应用，建立一个**实时金融分析系统**：
- 用于处理**金融消息**，随时间提供**各个粒度**的股票价格展示
- 系统使用**自定义状态实现**来整合一个**非事务系统**

#### 7.1 使用场景（7.1）

| 要点 | 说明 |
|---|---|
| 数据来源 | 通过 **REST** 获取金融消息，格式为 **FIX** |
| FIX 是什么 | **key-value 对**的数据流；**ASCII 字符 01**（SOH）是 **key-value 分隔符** |
| 传输层 | FIX 建立在 **TCP/IP** 层协议之上；实际系统中这些消息通过 TCP/IP 接收 |
| 与 Storm 集成 | 可使用 **[[Kafka]]** 传输这些消息；**为简便，本例直接从文件读取** |
| 数据清洗 | FIX 中有些是**控制消息**（比如登录）→ **需要过滤掉无用信息**，只把**包含价格的消息**发送给分析引擎 |

#### 7.2 集成一个非事务系统（7.2）

- 需要开发一个**框架**，允许**通过配置定制需要聚合的维度**；然后使用 topology 中维护的**一组内存数据集**来积累聚合结果，之后**将聚合结果存储到数据库**。
- 需要**预估可能执行的不同类型的聚合操作**（例如**求和、均值**等）→ 此时可使用 **Druid** 引擎。

**为什么选 Druid**：

| 特性 | 说明 |
|---|---|
| 定位 | **开源、实时的分析型数据存储机制** |
| 核心能力 | 支持在**大数据集合上快速的临时（ad-hoc）查询** |
| 三大技术组合 | ① **面向列的数据布局** ② **无共享（shared-nothing）架构** ③ **高级索引结构** |
| 收益 | 提高查询速度、可**水平扩展** |

> [!warning] 语料截断提示
> 本章语料在 "2、" 处**中断**（原文件仅 508 字符），**7.2 后续内容（自定义 State 实现、Druid 写入代码、聚合框架配置）在本语料中缺失**，不臆造。

> [!info] 记忆锚点
> 第 7 章与第 3 章 3.6 的关系：**Trident 的 `State` 是抽象接口，本章就是把它接到 Druid 上**。
> 由于 Druid **不是事务型系统**，所以要用**自定义 State 实现**去适配——这正是 3.6 中"**非事务型状态：没有回滚能力，commit 会被忽略**"的真实落地场景。

## 附录

> [!warning] 附录来源说明（重要）
> 第 1 章语料（`67dfed57c745f477.txt`）**除 1.1-1.6 之外，尾部还附有两组内容**，原文分别标为「**第 6 章 一致性事务**」与「**第 7 章 Storm DRPC**」。
> 这与本书正文的「第 6 章 人工智能」「第 7 章 整合 Druid」**编号冲突**，判断为**另一册 Storm 资料**的内容混入同一份语料。
> 为**不丢失内容**且**不与正文编号混淆**，此处单列附录，**保留原文编号**，加前缀「附」以示区别。

### 附 A：一致性事务（原文标为「第 6 章」）

> [!tip] 定位
> 回答一个问题：**Storm 用 ack 保证所有 tuple 都被成功处理、失败了也能重传，但如何保证出错的 tuple 只被处理一次？**
> Storm 提供了 **Transactional Topology** 组件来解决；**该组件已不维护，由 **Trident** 实现事务性 Topology，原理相同**。
> 演化路线：**强顺序流 → 强顺序 batch 流 → CoordinateBolt → Transactional Topology**。

#### 附 A.1 简单设计一：强顺序流（原文 6.1）

- **保证 tuple 只被处理一次的最简单方法**：把 tuple 流变成**强顺序的**，并且**每次只处理一个 tuple**。
- 做法：处理 tuple 时，把**处理成功的 tuple id 和计算结果保存在数据库中**；下一个 tuple 到来时，**与数据库中的 tuple id 比较**：
  - **相同** → 表示处理过了 → **忽略**
  - **不同** → 处理它，并**更新数据库**

> [!warning] 致命缺陷
> 这种机制使**系统一次只能处理一个 tuple**，**无法实现分布式计算**。

#### 附 A.2 简单设计二：强顺序 batch 流（原文 6.2）

| 要点 | 说明 |
|---|---|
| 改进 | 为了实现分布式，**每次处理一批 tuple，称为一个 batch**；**一个 batch 中的 tuple 可以被并行处理** |
| 保证只处理一次 | batch 的**中间计算结果先存在局部变量中**；当一个 batch 中**所有 tuple 都处理完成之后**，判断 batch id：若数据库中的 id 不同，则**把中间计算结果更新到数据库中** |
| 如何判定 batch 处理完 | 利用 Storm 的 **`CoordinateBolt`** |

```
                                                    CoordinateBolt
batch4 ... batch3   tuple ----------> real bolt ----------------| 通知：所有 tuple 处理完毕
                    tuple ----------> real bolt ----------------|----------------------------------> DataBase
                    tuple ----------> real bolt ----------------|
```

> [!warning] 仍有局限
> 强顺序 batch 流**每次只能处理一个 batch**，**batch 之间无法并行**。
> 要想实现**真正的分布式事务处理**，必须使用 Storm 提供的 **Transactional Topology**。

#### 附 A.3 CoordinateBolt 的原理（原文 6.3）

**内部逻辑（5 步）**：

1. **真正执行计算的 Bolt（Real Bolt）外面封装了一个 `CoordinateBolt`**
2. 每个 `CoordinateBolt` **记录两个值**：① **有哪些 task 给我发送了 tuple**（根据 topology 的 grouping 信息）；② **我要给哪些 task 发送信息**（同样根据 grouping 信息）
3. Real Bolt 发出一个 tuple 后，其外层的 `CoordinateBolt` **记录下这个 tuple 发给了哪个 task**
4. 等所有 tuple 发送完，`CoordinateBolt` 通过**另外一个特殊的 Stream** 以及 **`emitDirect`** 的方式，**告诉所有它发送过 tuple 的 task：它发送了多少 tuple 给这个 task**。
   下游 task **将这个数字和自己已接收的 tuple 数做对比**，**相等则说明处理完了所有 tuple**
5. 下游 `CoordinateBolt` **重复上面的步骤，通知其下游**

> [!warning] CoordinateBolt 对业务是有侵入的
> 要使用 `CoordinateBolt` 提供的功能，**必须保证你的每个 Bolt 发送的每个 tuple 的第一个 field 是 `request-id`**。
> 所谓"**我已经处理完我的上游**"的意思是说：当前这个 Bolt **对于当前这个 request-id 所需要做的工作做完了**。

#### 附 A.4 Transactional Topology（原文 6.4）

- **Transactional Topology 把 batch 计算分为 `process` 和 `commit` 两个阶段**：

| 阶段 | 顺序性 | 并发 |
|---|---|---|
| **process** | **不保证顺序性** | **可以同时处理多个 batch** |
| **commit** | **保证 batch 的强顺序性** | **一次只能处理一个 batch**；**第 1 个 batch 成功提交之前，第 2 个 batch 不能提交** |

```java
MemoryTransactionalSpout spout =
        new MemoryTransactionalSpout(DATA, new Fields("word"), PARTITION_TAKE_PER_BATCH);

/**
 * 四个参数：
 * ① Transactional Topology 的 id —— 用来在 ZooKeeper 中保存当前 Topology 的进度
 * ② Spout 在这个 Topology 中的 id
 * ③ Spout 实例
 * ④ Spout 并行度
 */
TransactionalTopologyBuilder builder =
        new TransactionalTopologyBuilder("global-count", "spout", spout, 3);
builder.setBolt("partial-count", new BatchCount(), 5).shuffleGrouping("spout");
builder.setBolt("sum", new UpdateGlobalCount()).globalGrouping("partial-count");
```

**`BatchCount`（普通 BatchBolt，只做局部计数）**：

```java
public static class BatchCount extends BaseBatchBolt {
    Object _id;
    BatchOutputCollector _collector;
    int _count = 0;

    @Override
    public void prepare(Map conf, TopologyContext context,
                BatchOutputCollector collector, Object id) {
        _collector = collector;
        _id = id;
    }

    @Override
    public void execute(Tuple tuple) { _count++; }

    @Override
    public void finishBatch() { _collector.emit(new Values(_id, _count)); }

    @Override
    public void declareOutputFields(OutputFieldsDeclarer declarer) {
        declarer.declare(new Fields("id", "count"));
    }
}
```

| 要点 | 说明 |
|---|---|
| `prepare` 的 `id` 参数 | 是一个 **`TransactionAttempt`** 对象 |
| 硬性约定 | **Transactional Topology 里发送的 tuple 都必须以 `TransactionAttempt` 作为第一个 field**；Storm 根据这个 field 判断 tuple 属于哪个 batch |
| `TransactionAttempt` 的两个值 | ① **`transaction id`** —— 对于每个 batch 中的 tuple **是唯一的**，**无论 batch replay 多少次**；② **`attempt id`** —— **每次 replay 都不一样** |

**`UpdateGlobalCount`（实现 `ICommitter` 的 committer bolt）**：

```java
public static class UpdateGlobalCount
           extends BaseTransactionalBolt
           implements ICommitter {
    TransactionAttempt _attempt;
    BatchOutputCollector _collector;
    int _sum = 0;

    @Override
    public void prepare(Map conf, TopologyContext context,
                        BatchOutputCollector collector, TransactionAttempt attempt) {
        _collector = collector;
        _attempt = attempt;
    }

    @Override
    public void execute(Tuple tuple) { _sum += tuple.getInteger(1); }

    @Override
    public void finishBatch() {
        Value val = DATABASE.get(GLOBAL_COUNT_KEY);
        Value newval;
        if (val == null || !val.txid.equals(_attempt.getTransactionId())) {
            newval = new Value();
            newval.txid = _attempt.getTransactionId();
            if (val == null) {
                newval.count = _sum;
            } else {
                newval.count = _sum + val.count;      // 累加到总结果
            }
            DATABASE.put(GLOBAL_COUNT_KEY, newval);
        } else {
            newval = val;                              // txid 相同 → 忽略（去重）
        }
        _collector.emit(new Values(_attempt, newval.count));
    }

    @Override
    public void declareOutputFields(OutputFieldsDeclarer declarer) {
        declarer.declare(new Fields("id", "sum"));
    }
}
```

> [!note] committer 的两个关键结论
> 1. 实现 **`ICommitter`** 接口，**告诉 Storm 要在这个事务的 commit 阶段调用 `finishBatch`** → 因此**对 `finishBatch` 的调用会保证强顺序性**。
>    **`execute` 方法任何时候都能执行，而 `finishBatch` 会根据 transaction id 的顺序执行**。
> 2. 另一种把 bolt 标为 committer 的方法是：调用 **`TransactionalTopologyBuilder.setCommiterBolt`**。
> 3. `finishBatch` 的去重逻辑：**先从数据库取当前值，把库里的 txid 与当前 txid 比较 —— 一样就忽略，不一样才把结果加到总结果里并更新数据库**。

**Transactional Topology API —— 一个 transactional topology 里最多有三种 bolt**：

| Bolt 类型 | 说明 |
|---|---|
| **`BasicBolt`** | 跟 batch 的 tuple 打交道，**只基于单个 tuple 的输入来发射新的 tuple** |
| **`BatchBolt`** | 处理 batch 在一起的 tuples：**对每个 tuple 调用 `execute()`**，**在整个 batch 处理完成时调用 `finishBatch()`** |
| **被标记成 committer 的 BatchBolt** | 与普通 BatchBolt 的**唯一区别是 `finishBatch` 被调用的时机** —— **一个 batch 的 commit 阶段由 Storm 保证只在前一个 batch 成功提交之后才会执行** |

### 附 B：Storm DRPC（原文标为「第 7 章」）

> [!tip] 定位
> **DRPC = Distributed RPC**：用于对 Storm 上**大量的函数调用**进行**并行计算**。
> 与第 2 章 2.1.4 的 DRPC 服务工作机制是同一主题的两个视角（架构 vs 编程）。

**三个基本认识**：

1. 对于每一次函数调用，**Storm 集群上运行的拓扑接收调用函数的信息作为输入流**，**将计算结果作为输出流发射出去**。
2. **DRPC 本身不算是 Storm 的特性** —— 它是**通过 Storm 的基本元素 Streams、Spouts、Bolt 衍生的一个模式**。
3. Storm 引入 DRPC 主要是**利用 Storm 的实时计算能力来并行化 CPU-intensive 的计算**。
   **DRPC 的 storm topology 以函数的参数流作为输入，把这些函数调用的返回值作为 topology 的输出流**。

#### 附 B.2 总体概述（原文 7.2）

**DRPC Server 的整体工作过程（4 步）**：

1. **接收到一个 RPC 的调用请求**
2. **发送请求到 Storm 上的拓扑**
3. **从 Storm 上接收计算结果**
4. **将计算结果返回给客户端**

```java
// client 通过 DRPC 调用 "reach" 函数
DRPCClient c = new DRPCClient("host", 9002);
String result = c.execute("reach", "http://twitter.com");
```

**上述代码的执行过程（5 步）**：

1. 客户端向 **DRPC Server** 发送**调用执行的函数名以及参数**
2. Storm 上的 Topology 通过 **`DRPCSpout`** 实现这一函数，**从 DRPC Server 接收到函数调用流**
3. **DRPC Server 会为每次函数调用生成唯一的 id**
4. Storm 上运行的 Topology 开始计算结果，最后通过一个 **`ReturnResults` 的 Bolt** 连接到 DRPC Server，**发送指定 id 的计算结果**
5. DRPC Server **通过使用之前为每个函数调用生成的 id，将结果关联到对应的发起调用的 client**

> [!note] 记忆锚点
> 默认端口 **9002**；请求与结果靠 **唯一 id** 关联；拓扑两端分别是 **`DRPCSpout`**（进）和 **`ReturnResults` Bolt**（出）。

#### 附 B.3 LinearDRPCTopologyBuilder（原文 7.3）

- **`LinearDRPCTopologyBuilder`** 是 Storm 提供的一个 Topology builder，**可以自动完成所有 DRPC 步骤**。

```java
// 这个 DRPC 拓扑简单在输入参数后追加 "!" 后返回
public static class ExclaimBolt extends BaseBasicBolt {
    public void execute(Tuple tuple, BasicOutputCollector collector) {
        String input = tuple.getString(1);
        collector.emit(new Values(tuple.getValue(0), input + "!"));
    }
    public void declareOutputFields(OutputFieldsDeclarer declarer) {
        declarer.declare(new Fields("id", "result"));
    }
}

public static void main(String[] args) throws Exception {
    LinearDRPCTopologyBuilder builder = new LinearDRPCTopologyBuilder("exclamation");
    builder.addBolt(new ExclaimBolt(), 3);
    // ...
}
```

| 约定 | 说明 |
|---|---|
| 函数名 | 创建 builder 时要指定 DRPC 函数名称（本例 `"exclamation"`）；**一个 DRPC Server 可协调多个函数，每个函数有不同的函数名称** |
| 第一个 Bolt 的输入 | **两个字段**：第 1 个是**请求 id**，第 2 个是**请求的参数** |
| 输出 Bolt 的输出流 | **两个字段**：第 1 个是**请求 id**，第 2 个是**计算结果** |
| 中间 tuple | **所有中间 tuples 必须包含请求 id 作为第一个字段** |
| builder 负责什么 | **其余协调工作**：与 DRPC Server 建立连接、发送结果给 DRPC Server |

#### 附 B.4 本地模式 DRPC（原文 7.4）

```java
LinearDRPCTopologyBuilder builder = new LinearDRPCTopologyBuilder("exclamation");
builder.addBolt(new ExclaimBolt(), 3);

LocalDRPC drpc = new LocalDRPC();                    // 本地 DRPC 对象，模拟一个 DRPC Server
LocalCluster cluster = new LocalCluster();           // 在本地模式下运行拓扑

// LinearDRPCTopologyBuilder 的 createLocalTopology 用于创建本地模式下拓扑
cluster.submitTopology("drpc-demo", conf, builder.createLocalTopology(drpc));

drpc.execute("exclamation", "hello");                // 加载完拓扑后即可调用 execute() 运行
cluster.shutdown();
drpc.shutdown();
```

| 对象 | 作用 |
|---|---|
| `LocalDRPC` | **模拟一个 DRPC Server** |
| `createLocalTopology(drpc)` | 创建**本地模式**下的拓扑 |

#### 附 B.5 远程模式 DRPC（原文 7.5）

**三步操作**：

1. **启动 DRPC Server(s)**
2. **配置 DRPC Server(s) 地址**
3. **向 Storm 集群提交 DRPC 拓扑**

```bash
# ① 通过 storm 脚本启动 DRPC Server
$ bin/storm drpc
```

```yaml
# ② 在 Storm 集群中配置 DRPC Server(s) 地址（storm.yaml）
#    —— 这就是 DRPCSpout 读取函数调用请求的地方
drpc.server:
    - "xxx.xxx.xx"
    - "xxx.xxx.xx"
```

```java
// ③ 通过 StormSubmitter 启动 DRPC 拓扑（远程模式）
StormSubmitter.submitTopology("drpc-demo", conf, builder.createRemoteTopology());
```

#### 附 B.7 非线性 DRPC 拓扑（原文 7.7）

- 当需要**非线性 DRPC 拓扑**时（例如**带有分支和合并**的拓扑），**`LinearDRPCTopologyBuilder` 就无法使用**，**必须使用 `CoordinatedBolt`**。

> [!warning] 原文缺失提示
> 语料**从 7.5 直接跳到 7.7**，`7.6` 在本语料中缺失，不臆造。
> 另注意：此处写的是 **`CoordinatedBolt`**，而附 A.3 写的是 **`CoordinateBolt`** —— **两处命名不一致，照录不统一**。

#### 附 B.8 LinearDRPCTopologyBuilder 工作过程（原文 7.8）

- **`DRPCSpout` 发射 `[args, return-info]`**，其中 **`return-info` 包含 DRPC Server 的主机编号和端口号，以及 DRPC Server 为该请求生成的唯一 id 号**。

**构造的 Storm 拓扑包含以下 5 个部分**：

| # | 组件 | 作用 |
|---|---|---|
| ① | **`DRPCSpout`** | 接收函数调用流（args + return-info） |
| ② | **`PrepareRequest`** | **生成一个请求 id**；为 **return info 创建一个流**，为 **args 创建一个流** |
| ③ | **`CoordinatedBolt` wrappers 和 direct groupings** | 协调 / 直连分发 |
| ④ | **`Join Result`** | **将结果与 return info 连接** |
| ⑤ | **`Return Result`** | **连接到 DRPC Server，返回结果** |

> [!note] 结论
> **`LinearDRPCTopologyBuilder` 是建立在 Storm 之上的抽象** —— 它只是把上面这 5 个组件按固定套路拼装起来（呼应 7.1"DRPC 不算 Storm 的特性，而是衍生模式"）。

---

## 未纳入源文件

| 缺失章节 | 说明 |
|---|---|
| **第 5 章**（标题未知） | 本合并组的 6 份语料中**没有第 5 章内容**（章节列表直接由第 4 章跳到第 6 章）。原书第 5 章主题未在语料中出现，**不做推测、不伪造**。 |
| 第 3 章尾部混入的 **8.1 / 8.3 / 8.4** | 见 3.7，已按原编号保留 |
| 第 1 章尾部混入的「第 6 章 一致性事务」「第 7 章 Storm DRPC」 | 见附录 A / B，已按原编号保留 |
| 语料内的小节缺失 | `2.3.1-2.3.3`、`3.4.2`、`4.2.3`、`4.3`、`6.2 / 6.2.1`、`6.3.1`（独立编号段）、附 `7.6` —— 均在对应位置以 `> [!warning]` 标注 |

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> 1. Storm topology 与 Hadoop job 的本质区别是什么？topology 什么时候会停止？
> 2. tuple、stream、spout、bolt 四者如何定义？bolt 的 4 类典型功能是什么？
> 3. 单词计数 topology 里，`WordCountBolt` 为什么必须用 `fieldsGrouping("word")`？用 shuffle 会怎样？
> 4. bolt 里的实例变量为什么必须在 `prepare()` 中实例化而不能在构造函数中？会抛什么异常？
> 5. `cleanup()` 在集群模式下可靠吗？为什么？
> 6. 四个并发层次（node / worker / executor / task）分别是什么？`setBolt(id, bolt, 2).setNumTasks(4)` 表示什么？
> 7. 为什么本地模式下增加 worker 不会提速？
> 8. Storm 内置 7 种数据流分组分别是什么？global grouping 选哪个 task？它有哪两个坑？
> 9. Storm 判定一个 spout 消息"被完整处理"的两个条件是什么？
> 10. **acker 的 ack val 是怎么算的？** 为什么 20 字节就能跟踪一棵树？什么时候 ack val == 0？
> 11. 锚定（`emit(tuple, values)`）与非锚定（`emit(values)`）的区别是什么？多重锚定在什么场景下用、后果是什么？
> 12. 关闭可靠性机制的三种方式分别是什么？关闭后为什么消息量会减半？
> 13. nimbus 到底算不算单点故障？它挂了之后，什么情况下数据处理会真的失败？
> 14. supervisor 与 **supervisord** 有什么区别？Storm 的三个 supervisord conf 文件分别托管什么命令？
> 15. `storm.yaml` 中**必须填写**的四个配置项是什么？`supervisor.slots.ports` 的端口个数代表什么？
> 16. Trident 三种 spout 约定（非事务型 / 非透明型 / 事务型）在「batch 无重复」「batch 内容不变」两个维度上分别是 YES 还是 NO？
> 17. Trident 三种状态类型分别是什么？**spout 类型 × 状态类型**的组合表里，哪两格是 Y？非事务型 spout 为什么全 N？
> 18. Trident 的 filter 与 function 有什么区别？为什么"既想加字段又想过滤"时必须用 function？
> 19. `CombinerAggregator` / `ReducerAggregator` / `Aggregator` 三者的接口方法分别是什么？
> 20. 重复事务型状态与不透明状态在"批次重放"时分别怎么处理？**preValue 是干什么用的？**
> 21. 事务型 spout 在消息中间件宕机时会发生什么？不透明事务型 spout 如何避免？
> 22. `aggregate` 之后的 Fields 会变成什么？想保留分组字段该怎么做？
> 23. 第 4 章链路是什么？`forceStartOffsetTime(-1)` 和 `-2` 分别是什么意思？
> 24. **EWMA 的公式是什么？alpha 越大代表什么？** `ONE_MINUTE_ALPHA` 的表达式是什么？
> 25. 为什么要加滑动窗口？滑动窗口触发时做了什么？
> 26. 告警为什么是"状态翻转才发"而不是"超阈值就发"？`ThresholdFilterFunction` 发射哪两个字段？
> 27. 第 6 章递归在 Trident 里是怎么实现的（两个拓扑 + 两个队列）？单拓扑方案遇到的 6 个问题分别是什么、怎么解？
> 28. 第 6 章正文打分表（1000/10/1）与代码（10000/100/10）存在什么矛盾？哪个才是可用的？
> 29. 第 7 章选 Druid 的三大技术理由是什么？FIX 消息的分隔符是什么？
> 30. 附 A：Transactional Topology 的 process 阶段与 commit 阶段在顺序性和并发上有什么区别？如何把一个 bolt 标为 committer？
> 31. 附 B：DRPC 请求与结果靠什么关联？`LinearDRPCTopologyBuilder` 自动拼装了哪 5 个组件？

## 相关笔记

- **拓扑**
- **Trident**
- **Spout**
- **Bolt**
- **数据流分组**
- **tuple tree**
- **acker**
- **Nimbus**
- **Supervisor**
- [[ZooKeeper]]
- [[Kafka]]
- **Druid**
- **DRPC**
- **EWMA**
- **极小极大算法**
- **Java并发**
