---
title: "Hadoop Common And HDFS"
source: "4ab5a10fc516b20f.txt; 09b5e6d1198745e6.txt; 79d2cedb20f9b328.txt; d9e11d8ba18e0040.txt; e42cf3ec6d4aac4b.txt; 513399eaf8b1d5ac.txt; 04795aecc973155a.txt"
author: ""
tags:
  - 大数据与云原生
  - Hadoop
  - HDFS
  - 分布式系统
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 123653
---

# Hadoop Common And HDFS

> [!abstract] 全书主线
> 本笔记沿着“运行环境与配置基础 → [[序列化]]、压缩与 **Hadoop RPC** → **FileSystem** 抽象 → **HDFS** 架构 → **DataNode** 实现”展开。复习重点不是记名词，而是能解释 `Configuration` 如何装载参数、`Writable` 如何完成网络传输、`NameNode`/`FSNamesystem` 如何维护命名空间与**块**、客户端和数据节点如何完成读写流水线。

> [!note] 阅读地图
> `Hadoop Common` 提供配置、I/O、RPC 与文件系统抽象；`HDFS` 在其上用 **NameNode**、**DataNode**、**BlockInfo** 等结构实现分布式存储。建议先掌握第 2～5 章的公共机制，再用第 6～7 章串联 HDFS 控制面与数据面。

## 目录概览

| 章节 | 主题 | 核心复习对象 |
|---|---|---|
| 第1章 | 环境准备 | 开发环境、源码与运行前提 |
| 第2章 | Hadoop 配置信息处理 | `Configuration`、资源加载、变量展开 |
| 第3章 | 序列化与压缩 | `Writable`、比较器、压缩编解码器 |
| 第4章 | Hadoop 远程过程调用 | `RPC`、代理、服务端与协议 |
| 第5章 | Hadoop 文件系统 | `FileSystem`、Path、流式读写与命令 |
| 第6章 | HDFS 概述 | NameNode、FSNamesystem、块与元数据 |
| 第7章 | 数据节点实现 | DataNode、数据块存储、读写管线与心跳 |

### 第1章 环境准备

> [!abstract] 本章主线
> 本章现有语料只保留了 **1.3 Hadoop 源码组织**，重点是 Hadoop 1.0 的模块布局与 `src` 下各目录职责。1.1、1.2 在所给语料中缺失，不能据此补写。

#### 1.3 Hadoop 源码组织

Hadoop 1.0 将 **Common、HDFS、MapReduce** 一起打包，三个模块的实现分别位于：

| 模块 | Hadoop 1.0 源码子目录 | 职责 |
|---|---|---|
| Hadoop Common | `core` | 通用基础设施 |
| **HDFS** | `hdfs` | 分布式文件系统 |
| MapReduce | `mapred` | 分布式计算框架 |

`src` 下的关键目录：

| 目录 | 内容 | 代表工具 / 模块 |
|---|---|---|
| `tools` | Hadoop 实用工具 | 归档文件 `har`、分布式复制 `distcp`、MapReduce 执行分析工具 `rumen` |
| `benchmarks` | Hadoop 性能测试 | `gridmix`、`gridmix2` |
| `c++` | C/C++ 相关接口 | 通过 Java 的 C 语言库接口提供访问 HDFS 的 C 接口 |
| `example` | 示例程序 | Hadoop API 与作业示例 |
| `contrib` | 社区贡献的辅助模块 | `contrib/ec2` 保存向 Amazon EC2 部署、运行 Hadoop 所需脚本 |
| `test` | 单元测试 | 各模块测试用例 |

> [!warning] 原文缺失与疑似笔误
> - 本章语料从 `1.3` 开始，未提供 `1.1`、`1.2`，因此笔记只按现有内容展开。
> - 原文写作 `libhfs` 和“访问 `HDSF` 的 C 接口”；结合 Hadoop 项目命名，疑似分别应为 `libhdfs` 与 `HDFS`。此处保留问题标记，不把推测当作原文事实。

> [!question] 本章自测
> Hadoop 1.0 的 Common、HDFS、MapReduce 分别位于哪个源码子目录？`distcp`、`rumen`、`gridmix`、EC2 部署脚本分别应到哪里查找？

### 第2章 Hadoop 配置信息处理

> [!abstract] 本章主线
> Hadoop 把关键属性持久化到 XML，使重启后的进程及不同进程可复用同一套配置。核心对象 `org.apache.hadoop.conf.Configuration` 负责**资源登记、延迟加载、按顺序合并、`final` 防覆盖、`${key}` 展开与类型化访问**；`Configurable` 和 `ReflectionUtils.newInstance()` 则把配置注入对象。

#### 2.1 配置文件简介

配置文件的共同目标是把运行参数从程序中分离出来，但格式、层次和覆盖规则并无统一标准。Hadoop 没有直接沿用操作系统配置格式，而是选择自己的 XML 约定。

> [!tip] 复习抓手
> 把配置系统拆成四问：**配置长什么样、从哪里加载、冲突时谁覆盖谁、对象如何拿到配置**。对应 `property`、`addResource()`、`final`/加载顺序、`Configurable`。

##### 2.1.1 Windows 操作系统的配置文件

Windows 传统上广泛使用 `.ini` ASCII 文件。数据按方括号中的节（section）归类，每节由 `key=value` 组成；值可为数字或字符串，`;` 到行尾是注释。

```ini
[owner]
name=johe
organization=hah

[database]
server=10.2.7.231 ; 使用 IP
port=1432
```

| 特性 | INI 表现 |
|---|---|
| 分类 | `[owner]`、`[database]` 等 section |
| 参数 | `name=johe` 等键值对 |
| 值类型 | 数字、字符串 |
| 注释 | `;` 起始，直到行尾 |
| 来源 | 应用可有自己的配置，也可读取 Windows 基本系统配置 `win.ini` |

> [!warning] 对比 Hadoop XML
> INI 用 section 分组；Hadoop XML 的 `<configuration>` 下通常直接排列 `<property>`，**不支持配置项分级或分层**。不要把 XML 标签嵌套误认为 Hadoop 配置命名空间。

#### 2.2 Hadoop Configuration 详解

Hadoop 没有使用 `java.util.Properties` 或 Apache Commons Configuration 直接管理配置，而是实现 `org.apache.hadoop.conf.Configuration`。它不仅保存键值，还定义资源覆盖、默认资源、变量替换和对象配置注入规则。

##### 2.2.1 Hadoop 配置文件的格式

典型配置项由 `<name>`、`<value>`、`<description>` 组成，还可用 `<final>true</final>` 阻止后续资源覆盖：

```xml
<configuration>
  <property>
    <name>mapred.capacity-scheduler.maximum-system-jobs</name>
    <value>3000</value>
    <description>
      Maximum number of jobs in the system which can be initialized,
      concurrently, by the CapacityScheduler.
    </description>
  </property>

  <property>
    <name>mapred.capacity-scheduler.queue.default.capacity</name>
    <value>100</value>
    <description>
      Percentage of the number of slots in the cluster that are
      to be available for jobs in this queue.
    </description>
  </property>
</configuration>
```

| 元素 | 作用 | 关键约束 |
|---|---|---|
| `<configuration>` | 根元素 | 通常只含多个 `<property>` |
| `<property>` | 一个配置项 | 配置文件本身不支持层级化组织 |
| `<name>` | 配置键 | 在合并资源时用于判断同名项 |
| `<value>` | 配置值 | `Configuration` 内部按 `String` 保存，可通过类型化 API 转成 Java 基本类型、`File`、字符串数组等 |
| `<description>` | 人类可读说明 | 不参与覆盖判断 |
| `<final>` | 固定配置项 | 类似 Java `final`；前序资源标记后，后序同名配置不能覆盖 |

配置资源按添加顺序合并，后加载资源覆盖前加载资源，除非前者将该项声明为 `final`：

```java
Configuration conf = new Configuration();
conf.addResource("core-default.xml");
conf.addResource("core-site.xml");
```

| 情况 | 合并结果 |
|---|---|
| `core-default.xml` 中同名项非 `final` | `core-site.xml` 的值覆盖默认值 |
| `core-default.xml` 中同名项为 `final` | 后续覆盖被拒绝，加载时给出警告 |
| 应用调用 `set*()` | 值记录到 `overlay`，表示应用设置而非资源解析结果 |

**HDFS** 会把 `hdfs-default.xml` 与 `hdfs-site.xml` 注册为默认资源；MapReduce 对应 `mapred-default.xml` 与 `mapred-site.xml`。部署时通常通过 `core-site.xml` 覆盖 Common 默认项，通过 `hdfs-site.xml` 覆盖 HDFS 默认项。

属性支持 `${key}` 展开，例如：

```xml
<property>
  <name>dfs.name.dir</name>
  <value>${hadoop.temp.dir}/dfs/name</value>
</property>
```

`Configuration` 会用配置项 `hadoop.temp.dir` 的值替换占位符；也能读取 Java 系统属性，例如 `${user.home}`。

> [!note] `Configuration` 的标准使用路径
> 1. `new Configuration()` 构造对象；
> 2. 用 `addResource()` 按优先级登记 `core-default.xml`、`core-site.xml`、`hdfs-site.xml` 等资源；
> 3. 第一次调用 `get*()` 时才真正加载；
> 4. 用 `get*()` 读取、用 `set*()` 写入 overlay。

> [!warning] 易错点：添加资源不等于立即解析
> `addResource()` 只登记资源并使缓存失效；真正的 XML 读取发生在首次需要 `properties` 时。调试配置问题时，应同时检查**资源顺序、`final`、overlay 和延迟加载时机**。

##### 2.2.2 Configuration 的成员变量

类定义同时支持遍历和 Hadoop 序列化：

```java
public class Configuration
    implements Iterable<Map.Entry<String, String>>, Writable
```

实现 `Iterable<Map.Entry<String,String>>` 后可用于增强 `for`；其核心契约是返回迭代器：

```java
public abstract interface Iterable<T> {
    public abstract java.util.Iterator<T> iterator();
}
```

语料列出的 7 个非静态成员及相关静态结构：

| 成员 | 类型 | 作用 |
|---|---|---|
| `quietmode` | `boolean` | `true` 表示加载资源时不输出日志 |
| `resources` | `ArrayList<Object>` | 保存 `addResource()` 登记的全部资源 |
| `loadDefaults` | `boolean` | 是否自动加载 `defaultResources` 中的默认资源 |
| `properties` | `Properties` | 保存资源解析后的键值对；为 `null` 表示待加载/待重载 |
| `overlay` | `Properties` | 保存应用通过 `set*()` 修改的配置项 |
| `finalParameters` | `Set<String>` | 保存声明为 `final` 的键，阻止后续资源覆盖 |
| `classLoader` | `ClassLoader` | 解析 classpath 资源及与类加载有关的资源 |

`addResource()` 的四种输入形态：

```java
public void addResource(String name);   // classpath 资源
public void addResource(InputStream is);
public void addResource(Path file);
public void addResource(URL url);
```

字符串资源由 `classLoader` 转为 URL：

```java
public URL getResource(String name) {
    return classLoader.getResource(name);
}
```

默认资源保存在静态的 `CopyOnWriteArrayList<String> defaultResources` 中，并由静态 `addDefaultResource(String name)` 添加。系统中的 `Configuration` 实例还登记在 `WeakHashMap<Configuration,Object> REGISTRY` 中。

> [!note] 三份配置状态不要混淆
> `properties` 是“资源合并后的结果”，`overlay` 是“应用通过 `set*()` 明确改过的值”，`finalParameters` 是“不可被后续资源覆盖的键集合”。三者共同决定 `get*()` 最终看到什么。

##### 2.2.3 资源加载

`addResource()` 或 `addDefaultResource()` 不直接解析资源，而是触发配置失效：

```java
public synchronized void reloadConfiguration() {
    properties = null;       // trigger reload
    finalParameters.clear(); // clear site-limits
}
```

静态默认资源变化时，Hadoop 通过 `REGISTRY` 找到所有实例，并只让 `loadDefaults=true` 的对象失效：

```java
public static synchronized void addDefaultResource(String name) {
    if (!defaultResources.contains(name)) {
        defaultResources.add(name);
        for (Configuration conf : REGISTRY.keySet()) {
            if (conf.loadDefaults) {
                conf.reloadConfiguration();
            }
        }
    }
}
```

真正加载由 `getProps()` 延迟触发：

```java
private synchronized Properties getProps() {
    if (properties == null) {
        properties = new Properties();
        loadResources(properties, resources, quietmode);
        // ...
    }
    // ...
}
```

资源加载链可记为：

```text
addResource()/addDefaultResource()
    → reloadConfiguration()
    → properties = null，清空 finalParameters
    → 首次 get*()
    → getProps()
    → loadResources(...)
    → 用 DOM 解析 XML
    → 按顺序合并并执行 final 约束
```

> [!warning] 全局默认资源的影响范围
> `addDefaultResource()` 是静态方法，却会遍历 `REGISTRY` 并使所有启用默认资源的 `Configuration` 实例失效。它改变的不是“下一个对象”，而是**系统中受登记的现有对象及后续默认资源集合**。

##### 2.2.4 使用 get* 和 set*

所有类型化 `get*()` 最终建立在字符串读取上：

```java
public String get(String name, String defaultValue) {
    return substituteVars(getProps().getProperty(name, defaultValue));
}
```

调用次序是：`get()` → `getProps()` 触发必要的延迟加载 → `Properties.getProperty()` 取值或默认值 → `substituteVars()` 展开 `${key}`。变量来源既可以是 `Configuration` 键值，也可以是 Java 系统属性。

```java
String home = conf.get("work.dir", "${user.home}/work");
conf.set("fs.default.name", "hdfs://namenode:9000");
```

> [!warning] 原文版本语境
> 语料使用 `dfs.name.dir`、`fs.default.name`、`mapred.*` 等较早期 Hadoop 配置名。复习源码机制时可保留这些名称；实际部署必须按所用 Hadoop 版本核对 `core-default.xml`、`hdfs-default.xml` 中的现行键，不能机械照搬旧键名。

#### 2.3 Configurable 接口

`Configurable` 定义对象接收与返回配置的最小契约：

```java
package org.apache.hadoop.conf;

public interface Configurable {
    void setConf(Configuration conf);
    Configuration getConf();
}
```

实现该接口表示对象可以被 `Configuration` 初始化。常见过程不是“构造器传参”，而是先构造，再调用 `setConf()` 完成二次初始化。`org.apache.hadoop.util.ReflectionUtils` 封装了该模式：

```java
static <T> T newInstance(Class<T> theClass, Configuration conf)
```

执行顺序：

1. 反射创建 `theClass` 实例。
2. 判断对象是否实现 `Configurable`。
3. 若实现，则调用实例的 `setConf(conf)`。
4. 返回已经注入配置的对象。

> [!warning] 原文表述笔误
> 语料称“通过该类的静态方法 `setConf()` 配置对象”，但 `Configurable.setConf()` 是**实例方法**；静态的是 `ReflectionUtils.newInstance(...)`。另有 `stataic`、“存方”、“正真”等明显文字错误，不影响上述机制判断。

> [!question] 本章自测
> `core-default.xml` 与 `core-site.xml` 同名配置谁覆盖谁？`finalParameters`、`overlay`、`properties` 各保存什么？为什么 `addResource()` 后要到第一次 `get*()` 才能观察到 XML 被解析？

### 第3章 序列化与压缩

> [!abstract] 本章主线
> Hadoop 面向 PB/TB 级数据在 `org.apache.hadoop.io` 中重做了高频 I/O 基础设施：用 **Writable** 获得紧凑、快速、可复用对象的[[序列化]]，用 `RawComparator` 直接比较字节，用 `Serialization` 接入其他协议；再用 `CompressionCodec`、`Compressor` 和流装饰器统一不同**压缩**算法。核心权衡始终是**网络/磁盘体积、CPU 速度与 MapReduce 可切分性**。

#### 3.1 序列化

序列化有三种典型用途：

1. **持久化格式**：把对象状态写入文件。
2. **通信数据格式**：把结果经网络传到另一个 VM。
3. **克隆机制**：通过“写出再读入”得到状态副本。

> [!warning] 语料结构缺失
> 所给语料从 `3.1` 直接进入 `3.1.2`，没有 `3.1.1` 的标题或正文；为避免伪造，本笔记不补写该小节。

##### 3.1.2 Hadoop 序列化机制

Java 原生序列化在 `ObjectOutputStream` 上调用 `writeObject()`，Hadoop 则让对象自己实现 `write(DataOutput)` 与 `readFields(DataInput)`。

| 维度 | Java Object Serialization | Hadoop Writable |
|---|---|---|
| 写出入口 | `ObjectOutputStream.writeObject()` | 对象的 `write(DataOutput)` |
| 读入方式 | 通常反序列化并创建新对象 | 在已有对象上调用 `readFields(DataInput)` |
| 对象复用 | 反序列化时持续创建对象 | 同一实例可反复读入不同记录 |
| 输出体积 | 会写类元数据和引用，通常更大 | 由类型显式写字段，通常紧凑 |
| 大数据影响 | 对象分配/回收和流状态开销高 | 减少 GC 与网络 I/O 开销 |

例如对同一个 `Block` 实例反复调用 `readFields()`，每次都覆盖其字段，而不是为每条记录创建新 `Block`。这对 MapReduce 的高吞吐对象循环很关键。

> [!note] 关键结论
> **Writable** 的性能优势不只来自“二进制”，更来自**不携带通用对象图元数据 + 调用方可复用反序列化目标对象**。

##### 3.1.3 Hadoop 序列化机制的特征

| 特征 | Hadoop 场景下的原因 |
|---|---|
| 紧凑（compact） | 集群带宽稀缺，记录越小，磁盘和网络吞吐越高 |
| 快速（fast） | 进程间通信和 MapReduce 数据交换频繁，必须压低序列化/反序列化成本 |
| 可扩展（extensible） | 通信协议与类定义会演进，序列化格式需适应版本升级 |
| 互操作（interoperable） | 文件格式或 IPC 需要支持不同开发语言之间交换数据 |

Java 原生序列化在 Hadoop 场景中的不足：

1. 每个对象流需要记录类名等元数据，序列化结果可能比原对象更大。
2. 同类对象会通过引用共享一份元数据，导致流处理依赖前文状态；若数百 GB 文件中的记录依赖文件前部元数据，就难以从任意切分点开始反序列化，也就不利于 MapReduce 分片。
3. 反序列化不断分配新对象，给大量短生命周期对象与 GC 带来额外开销。

> [!warning] 可切分不只是压缩问题
> MapReduce 想并行处理大文件，记录格式也要允许从分片边界恢复解析。带跨记录引用状态的序列化流，即使没压缩，也可能无法安全切分。

##### 3.1.4 Hadoop Writable 机制

所有可按 Hadoop 原生机制序列化的类型实现：

```java
public interface Writable {
    void write(java.io.DataOutput out) throws IOException;
    void readFields(java.io.DataInput in) throws IOException;
}
```

`Block` 示例严格按相同字段顺序读写：

```java
public class Block implements Writable, Comparable<Block> {
    private long blockId;
    private long numBytes;
    private long generationStamp;

    public void write(DataOutput out) throws IOException {
        out.writeLong(blockId);
        out.writeLong(numBytes);
        out.writeLong(generationStamp);
    }

    public void readFields(DataInput in) throws IOException {
        this.blockId = in.readLong();
        this.numBytes = in.readLong();
        this.generationStamp = in.readLong();
        if (numBytes < 0) {
            throw new IOException("Unexpected block size: " + numBytes);
        }
    }
}
```

> [!warning] 字段顺序就是协议
> `write()` 写入 `blockId → numBytes → generationStamp`，`readFields()` 必须按同样顺序和类型读取；遗漏、换序或类型宽度不同都会让后续字节错位。`numBytes < 0` 的校验在读入边界阻止非法块长度进入系统。

比较体系：

| 类型 | 继承/实现关系 | 用途 |
|---|---|---|
| `WritableComparable<T>` | `Writable` + `Comparable<T>` | 既能序列化，也能按对象比较 |
| `RawComparator<T>` | `Comparator<T>` | 可比较对象，也可直接比较两个字节数组片段 |
| `WritableComparator` | 实现 `RawComparator` | 提供通用对象比较、原始字节比较基类及比较器工厂 |

`RawComparator` 的原始字节入口：

```java
public interface RawComparator<T> extends Comparator<T> {
    int compare(byte[] b1, int s1, int l1,
                byte[] b2, int s2, int l2);
}
```

其中 `s1`、`s2` 是两个记录在数组中的起始偏移，`l1`、`l2` 是长度。`IntWritable.Comparator` 无须创建 `IntWritable` 对象，直接读取整数：

```java
public static class Comparator extends WritableComparator {
    public Comparator() {
        super(IntWritable.class);
    }

    public int compare(byte[] b1, int s1, int l1,
                       byte[] b2, int s2, int l2) {
        int thisValue = readInt(b1, s1);
        int thatValue = readInt(b2, s2);
        return thisValue < thatValue ? -1 : (thisValue == thatValue ? 0 : 1);
    }
}
```

`WritableComparator` 的两项职责：

1. 提供通用 `compare()`：从字节流反序列化两个 `WritableComparable`，再调用对象的 `compareTo()`。
2. 充当 `RawComparator` 工厂：

```java
RawComparator<IntWritable> comparator =
    WritableComparator.get(IntWritable.class);
```

> [!info] 建议复习原书图表：页码与图号在语料中缺失 - Writable 比较接口类图
> 核心关系是 `WritableComparable` 同时继承 `Writable` 与 `Comparable`，而 `RawComparator` 扩展 `Comparator`；`WritableComparator` 把两条路径接起来，并允许排序阶段绕过对象构造直接比较字节。

> [!warning] 原文拼写问题
> 类图和代码中出现 `WritableComaprable`、`IntWriable`、`comaprator`，均为疑似拼写错误；本笔记按 API 名称写为 `WritableComparable`、`IntWritable`、`comparator`。

##### 3.1.5 典型的 Writable 类详解

###### Java 基本类型的 Writable 封装

`org.apache.hadoop.io` 中的基本类型封装通常实现 `WritableComparable`，并用 `get()`/`set()` 读取和更新值。

| Java 值 | 固定长度封装 | 可变长度封装 | 取舍 |
|---|---|---|---|
| `int` | `IntWritable` | `VIntWritable` | 小数值用 VInt 往往更省空间；固定长度更容易按固定偏移读取 |
| `long` | `LongWritable` | `VLongWritable` | 同上 |

`VIntWritable` 把编解码委托给 `WritableUtils`：

```java
public class VIntWritable implements WritableComparable {
    private int value;

    public void set(int value) { this.value = value; }
    public int get() { return value; }

    public void readFields(DataInput in) throws IOException {
        value = WritableUtils.readVInt(in);
    }

    public void write(DataOutput out) throws IOException {
        WritableUtils.writeVInt(out, value);
    }
}
```

可变长整数的基本思想：较小数值只占 1 字节；较大数值先写一个包含**符号与后续字节数**的首字节，再写有效载荷。`VIntWritable` 与 `VLongWritable` 使用兼容编码，因此 VInt 输出可由 VLong 读入。

> [!warning] 原文数值疑点
> 语料写“输入整数大于等于 `-122` 且小于 `127` 时占 1 字节”。该阈值疑似抽取或原文笔误，且边界表述不完整；复习具体编码边界时应以当前 Hadoop 版本 `WritableUtils.writeVInt()` 源码为准，不在此擅自改写数值。

###### ObjectWritable 类的实现

`ObjectWritable` 为 Java 基本类型、字符串、枚举、`Writable`、空值及其子类提供统一封装，适合“字段运行时可能是多种类型”的场景。

```java
private Object instance;
private Class declaredClass;
private Configuration conf;
```

| 字段 | 含义 |
|---|---|
| `instance` | 被封装的实际对象 |
| `declaredClass` | 声明类型对应的 `Class` |
| `conf` | 对象读写所用 `Configuration` |

写入由静态 `ObjectWritable.writeObject()` 完成：先记录类型信息，再按实际类型分支写出。由于声明类型与实际类型可能不同，结果可能包含**声明类名、实际类名、对象序列化数据**三部分；`readFields()` 则调用 `ObjectWritable.readObject()` 恢复。

> [!warning] 通用性的代价
> `ObjectWritable` 几乎能包任意受支持类型，但每个值都要携带类型名，空间和解析成本明显高于专用 `Writable`。字段类型固定时，不应为“通用”而使用它。

##### 3.1.6 Hadoop 序列化框架

MapReduce 常用 `Writable` 键值，但 API 并未强制只能使用 Writable。其他可接入机制包括：

| 框架 | 重点能力 | 与 Hadoop 的关系 |
|---|---|---|
| **Avro** | 二进制序列化、快速处理大数据、动态语言友好 | 可作为 MapReduce 数据交换格式 |
| **Thrift** | 可伸缩、跨语言服务开发 | 可封装 Hadoop 文件系统 API，让不同语言访问 HDFS |
| Protocol Buffers | 轻量、高效的结构化数据存储格式 | 可承担跨进程/跨语言结构化数据交换 |

`org.apache.hadoop.io.serializer.Serialization<T>` 是抽象工厂：

```java
public interface Serialization<T> {
    boolean accept(Class<?> c);
    Serializer<T> getSerializer(Class<T> c);
    Deserializer<T> getDeserializer(Class<T> c);
}
```

- `accept()`：判断实现是否支持某个类。
- `getSerializer()`：取得对象 → 字节流的实现。
- `getDeserializer()`：取得字节流 → 对象的实现。
- Serializer 与 Deserializer 互相配套，所以由同一个 `Serialization` 工厂产生。

```java
public interface Serializer<T> {
    void open(OutputStream out) throws IOException;
    void serialize(T t) throws IOException;
    void close() throws IOException;
}
```

典型生命周期：`open(底层流) → serialize(对象，可多次) → close()`。语料所述 Hadoop 支持两种实现：`WritableSerialization` 与 `JavaSerialization`。后者便于在 MapReduce 中使用标准 Java 类型，但 Java Object Serialization 的体积和对象开销更高。

> [!question] 序列化自测
> 为什么 `RawComparator` 能减少 Shuffle 排序阶段的对象分配？`ObjectWritable` 为什么通用却昂贵？`Serialization` 为什么要同时生产 Serializer 和 Deserializer？

#### 3.2 压缩

压缩利用数据冗余及相邻数据相关性，以不同于原始表示的编码减小体积；解压再恢复原始数据。对海量数据，压缩同时减少**存储空间**与**网络传输量**，但会消耗 CPU，并可能破坏输入可切分性。

##### 3.2.1 Hadoop 压缩简介

Hadoop 选择压缩格式时重点考察：

1. **压缩/解压速度**：是否会成为作业 CPU 瓶颈。
2. **可分割性（splittable）**：MapReduce 能否从文件中间的分片边界独立解压。

示例：1 GB 文本在块大小为 64 MB 的 HDFS 上占 16 个块，未压缩时可形成 16 个输入分片并由 16 个 Map 并行处理。若仍是 1 GB 的 gzip 流，因为不能从任意中点开始解压，就不能简单切成 16 个独立分片；bzip2 流带 48 位同步标记，可从块边界恢复。

$$\text{Map 并行度上限} \not\equiv \text{HDFS 块数}$$

压缩流不可切分时，即使文件跨多个 HDFS 块，也可能只能由较少 Map 顺序解压。

| 格式 | 扩展名 | 支持多文件 | 可分割 | 算法 |
|---|---|---:|---:|---|
| DEFLATE | `.deflate` | 否 | 否 | DEFLATE |
| gzip | `.gz` | 否 | 否 | DEFLATE |
| zip | `.zip` | 是 | 是 | DEFLATE |
| bzip2 | `.bz2` | 否 | 是 | bzip2 |
| LZO | `.lzo` | 否 | 否 | LZO |

> [!warning] 版本与原文拼写
> 表中能力按所给旧版语料整理，实际可切分性还会受 Hadoop 版本、输入格式与索引方式影响。原文的 `gizp`、`bizp` 分别疑似 `gzip`、`bzip2` 拼写错误。

##### 3.2.2 Hadoop 压缩 API 应用实例

压缩步骤：按类名加载 `CompressionCodec` → 通过 `ReflectionUtils.newInstance()` 注入 `Configuration` → 取默认扩展名 → 创建压缩输出流 → 复制字节。

```java
public static void compress(String method) throws Exception {
    File fileIn = new File("ReadMe.txt");
    InputStream in = new FileInputStream(fileIn);

    Class<?> codecClass = Class.forName(method);
    Configuration conf = new Configuration();
    CompressionCodec codec = (CompressionCodec)
        ReflectionUtils.newInstance(codecClass, conf);

    File fileOut = new File("ReadMe.txt" + codec.getDefaultExtension());
    fileOut.delete();
    OutputStream out = new FileOutputStream(fileOut);
    CompressionOutputStream compressedOut = codec.createOutputStream(out);

    IOUtils.copyBytes(in, compressedOut, 4096, false);
    compressedOut.close();
    in.close();
}
```

解压步骤：`CompressionCodecFactory` 根据文件扩展名选择 codec，再用 codec 包装输入流。

```java
public static void decompress(File file) throws IOException {
    Configuration conf = new Configuration();
    CompressionCodecFactory factory = new CompressionCodecFactory(conf);
    CompressionCodec codec = factory.getCodec(new Path(file.getName()));

    if (codec == null) {
        System.out.println("无法找到文件对应的压缩编码器");
        return;
    }

    File fileOut = new File(file.getName() + ".txt");
    InputStream in = codec.createInputStream(new FileInputStream(file));
    // 把 in 复制到 fileOut 对应的输出流
}
```

> [!warning] 原示例代码问题
> 语料中有 `codeceClass`、`CompressCodecFactory` 等疑似拼写错误，并把压缩流命名为 `count`；同时只关闭底层 `out`，没有明确关闭/`finish()` 压缩流，可能导致尾部数据未完整写出。本笔记在示例中显式改为 `codecClass`、`CompressionCodecFactory`、`compressedOut.close()`，但未补写语料省略的解压复制代码。

##### 3.2.3 Hadoop 压缩框架

###### 编码/解码器

`CompressionCodec` 是抽象工厂，为同一种算法创建成套组件：

| 方法 | 产物/作用 | 对称方法 |
|---|---|---|
| `createOutputStream(OutputStream)` | 创建压缩输出流 | `createInputStream(InputStream)` |
| `createOutputStream(OutputStream, Compressor)` | 用指定压缩器创建流 | 对应可传 `Decompressor` 的输入流重载 |
| `createCompressor()` | 创建底层压缩器 | `createDecompressor()` |
| `getDefaultExtension()` | 返回默认扩展名，如 `BZip2Codec` 返回 `.bz2` | — |

`CompressionCodecFactory` 保存扩展名到 codec 的映射：

```java
private SortedMap<String, CompressionCodec> codecs;
```

其查找思路不是逐个做普通后缀比较，而是：

1. 输入 `Path("README.txt.bz2")`，取文件名。
2. 逆转为 `2zb.txt.EMDAER`。
3. 映射键也使用逆转扩展名，如 `.bz2` → `2zb.`，并存于 `SortedMap`。
4. 用 `headMap()` 缩小到最接近的有序区间，取最后一个候选。
5. 若候选键确为逆转文件名的前缀，则命中 codec；否则返回 `null`。

这种逆转让“最长后缀匹配”转化为“有序映射的前缀查找”。

> [!note] 抽象工厂与工厂方法
> `CompressionCodec` 作为抽象工厂，产生同一算法相关的压缩流、解压流、`Compressor`、`Decompressor`；`CompressionCodecFactory` 则按文件扩展名选择具体 codec。

###### 压缩器和解压器

实际压缩通常由 Java native 实现完成。`Compressor` 插入 `CompressorOutputStream`，`Decompressor` 插入 `CompressionInputStream`。

`Compressor` 的状态机：

1. `setInput()` 把一段数据交给内部缓冲区；可以多次调用。
2. `needsInput()==false` 表示缓冲区已不能继续接收输入，应调用 `compress()` 取走压缩结果并释放空间。
3. 所有输入提交后调用 `finish()`，通知“不再有新输入”。
4. 当 `finished()==false` 时，继续调用 `compress()` 取完剩余压缩数据。
5. `end()` 释放压缩器并放弃未处理输入；`reset()` 重置以处理新数据集；`reinit(Configuration)` 在重置同时重新应用 Hadoop 配置。

```java
while (inputPos < dataLength) {
    compressor.setInput(inbuf, inputPos, len);
    while (!compressor.needsInput()) {
        int n = compressor.compress(outbuf, 0, outbuf.length);
        // 消费 n 字节压缩结果
    }
    inputPos += len;
}

compressor.finish();
while (!compressor.finished()) {
    int n = compressor.compress(outbuf, 0, outbuf.length);
    // 消费剩余 n 字节
}

long sourceBytes = compressor.getBytesRead();
long compressedBytes = compressor.getBytesWritten();
compressor.end();
```

> [!info] 建议复习原书图表：页码与图号在语料中缺失 - Compressor 典型调用流程图
> 核心是两个循环：输入阶段由 `needsInput()` 决定何时抽取输出，收尾阶段在 `finish()` 后持续 `compress()` 直到 `finished()`。把 `finish()` 与 `finished()` 当成同一动作会丢失缓冲区尾部数据。

> [!warning] API 语义
> `finish()` 是“输入结束通知”，`finished()` 是“输出是否已经取尽”的查询；`end()` 则是资源释放。三者不能互换。

###### 压缩流和解压缩流

`CompressorOutputStream` 与 `CompressionInputStream` 用**装饰器模式**在底层流之外增加压缩/解压能力。`CompressorOutputStream` 继承 `OutputStream`，实现 `close()`、`flush()`，但由具体算法实现 `write()`、`finish()` 和 `resetState()`。

> [!note] 分层理解
> 业务代码面对压缩流；压缩流管理缓冲和流生命周期；`Compressor`/`Decompressor` 执行算法；native 库承担高 CPU 成本的底层计算。

##### 3.2.4 Java 本地方法

数据压缩是计算密集型任务，Hadoop 的 DEFLATE、gzip、Snappy 可使用本地实现以提升性能。Java 用 `native` 声明由本地库实现的方法；仅声明时能通过编译，但运行到调用点会因找不到实现而失败。

建立 JNI 本地实现的三个步骤：

1. 为 Java native 方法生成连接 Java 调用与 C 函数的 C 头文件/存根。
2. 实现 C 函数，建立并导出共享库。
3. 调用 `System.loadLibrary()` 让 JVM 加载共享库。

语料使用旧版 JDK 工具 `javah`：

```bash
javah org.apache.hadoop.io.compress.snappy.SnappyCompressor
```

该命令生成 `org_apache_hadoop_io_compress_snappy_SnappyCompressor.h`，随后可在 `SnappyCompressor.c` 中实现声明，并加载动态库：

```java
public class LoadSnappy {
    static {
        try {
            System.loadLibrary("snappy");
        } catch (Throwable e) {
            // 原语料未给出具体处理逻辑
        }
    }
}
```

> [!warning] 版本提醒
> `javah` 属于旧版 JDK 工具链；这里记录的是原文机制与命令。实际构建 JNI 时应按当前 JDK 的头文件生成方式和 Hadoop native 构建文档执行。

##### 3.2.5 支持 Snappy 压缩

- Snappy 前身是 Google 内部使用的 Zippy，目标是高性能压缩/解压。
- `org.apache.hadoop.io.compress.snappy` 包含 `SnappyCompressor` 与 `SnappyDecompressor`。
- `SnappyCompressor` 实现 `Compressor`，仍遵循 `setInput()`、`compress()`、`finish()`/`finished()` 的状态机，而不是暴露一套独立调用模型。

> [!question] 本章自测
> 为什么 gzip 文件跨 16 个 HDFS 块也未必能由 16 个 Map 并行处理？`CompressionCodecFactory` 为什么逆转文件名和扩展名？`needsInput()`、`finish()`、`finished()`、`end()` 分别控制哪个阶段？

### 第4章 Hadoop 远程过程调用

> [!abstract] 本章主线
> Hadoop 没有采用 Java RMI，而是把 TCP 连接、**Writable** 序列化、动态代理和 Reactor 服务器组合成自己的 **Hadoop RPC**。完整路径是：协议接口继承 `VersionedProtocol` → `RPC.getProxy()` 返回代理 → `RPC.Invocation` 封装方法 → `Client.Call` 经复用连接发送 → `Server.Call` 入 `callQueue` → `Handler` 执行业务 → `Responder` 异步补发响应。

> [!warning] 语料结构缺失
> 本章语料从 `4.4` 开始，未提供 `4.1`～`4.3`；`4.6` 后直接出现 `4.6.2`，缺少 `4.6.1`。以下只保留实际出现的编号，不补造标题。

#### 4.4 Hadoop 中的远程过程调用

Hadoop 自研 IPC 的原因与自研 Writable 相同：大规模集群要求精确控制**连接、超时、缓存、协议版本、对象复用和序列化体积**，Java RMI 难以满足这些细节。Hadoop IPC 直接在输入/输出数据流上使用 Writable。

| 层次 | 关键抽象 | 责任 |
|---|---|---|
| 服务接口 | `VersionedProtocol` 子接口 | 声明可远程调用的方法并协商协议版本 |
| 门面 | `org.apache.hadoop.ipc.RPC` | 创建服务端、客户端动态代理，停止代理 |
| 传输 | `Client` / `Server` | 管理 TCP 连接、请求、响应与线程 |
| 编码 | `Writable` | 序列化参数、返回值、连接头 |

##### 4.4.1 利用 Hadoop IPC 构建简单的分布式系统

示例由四个角色组成：

| 角色 | 职责 |
|---|---|
| `IPCQueryStatus` | 服务协议，声明 `getFileStatus(String)` |
| `IPCFileStatus` | 跨网络返回的状态对象，必须实现 `Writable` |
| `IPCQueryStatusImpl` | 协议实现，真正执行业务 |
| `IPCQueryServer` / `IPCQueryClient` | 启动 RPC 服务 / 获取代理并调用 |

Hadoop IPC 协议必须继承：

```java
public interface VersionedProtocol {
    long getProtocolVersion(String protocol, long clientVersion)
        throws IOException;
}
```

`VersionedProtocol` 不像 `java.rmi.Remote` 那样只是声明性接口；`getProtocolVersion()` 会在建立代理时核对客户端和服务端是否使用兼容协议版本。

```java
public interface IPCQueryStatus extends VersionedProtocol {
    IPCFileStatus getFileStatus(String filename);
}

public class IPCQueryStatusImpl implements IPCQueryStatus {
    @Override
    public IPCFileStatus getFileStatus(String fileName) {
        IPCFileStatus status = new IPCFileStatus(fileName);
        // 填充文件状态
        return status;
    }

    @Override
    public long getProtocolVersion(String protocol, long clientVersion)
            throws IOException {
        return IPCQueryServer.IPC_VER;
    }
}
```

服务端用 `RPC.getServer()` 绑定实现对象：

```java
public class IPCQueryServer {
    public static final int IPC_PORT = 32121;
    public static final long IPC_VER = 5473L;

    public static void main(String[] args) {
        try {
            IPCQueryStatusImpl queryService = new IPCQueryStatusImpl();
            org.apache.hadoop.ipc.Server server =
                org.apache.hadoop.ipc.RPC.getServer(
                    queryService, "0.0.0.0", IPC_PORT,
                    new Configuration());
            server.start();
            // ...
            server.stop();
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

`RPC.getServer()` 的四个参数：

1. 实现一个或多个 IPC 协议的服务对象。
2. 监听地址；`0.0.0.0` 表示监听所有本地网络接口。
3. TCP 端口，此处为 `32121`。
4. `Configuration`，用于服务器通信配置。

客户端通过 `RPC.getProxy()` 获得接口代理：

```java
InetSocketAddress addr =
    new InetSocketAddress("localhost", IPCQueryServer.IPC_PORT);

IPCQueryStatus query = (IPCQueryStatus) RPC.getProxy(
    IPCQueryStatus.class,
    IPCQueryServer.IPC_VER,
    addr,
    new Configuration());

IPCFileStatus status = query.getFileStatus("/tmp/testIPC");
System.out.println(status);
RPC.stopProxy(query);
```

`RPC.getProxy()` 四个参数分别是协议接口 `Class`、客户端期望的协议版本、服务端 `InetSocketAddress`、客户端 `Configuration`。返回前，代理调用服务端 `getProtocolVersion()`；版本不匹配就抛异常，业务调用不会开始。

> [!info] 建议复习原书图表：页码与图号在语料中缺失 - IPCQueryStatus 示例类图
> 核心关系是客户端依赖协议接口，服务实现类实现协议接口，传输对象实现 Writable；客户端并不直接依赖实现类，服务器通过 `RPC.getServer()` 暴露实现。

> [!warning] 示例代码笔误
> 语料同时出现 `IPC_VAR` 与 `IPC_VER`、`add` 与 `addr`、`printStatckTrace()` 与 `printStackTrace()`，并把 `RPC.getProxy()` 写成 `PRC.getProxy()`。本笔记统一为语义一致的 `IPC_VER`、`addr`、`printStackTrace()`、`RPC`，这些属于显式勘误。

##### 4.4.2 Hadoop IPC 的代码结构

`org.apache.hadoop.ipc` 中的基础类型包括：

| 类型 | 作用 |
|---|---|
| `RemoteException` | 客户端看到的远程调用错误 |
| `Status` | 响应状态：`SUCCESS`、`ERROR`、`FATAL` |
| `VersionedProtocol` | 所有旧版 IPC 远程接口的父接口 |
| `ConnectionHeader` | TCP 建连后发送的连接消息头 |
| `Client` | 客户端连接和调用抽象 |
| `Server` | 服务端连接、排队、执行和应答抽象 |
| `RPC` | 在 `Client`/`Server` 上提供代理与服务创建 API |

`Client` 的内部类分两组：

- 连接：`Client.Connection`、`Client.ConnectionId`、相关连接处理线程。
- 调用：`Client.Call`、`Client.ParallelCall`、`Client.ParallelResults`。

`Server` 对应拥有 `Server.Connection`、`Server.Call`，并由 `Listener`、`Reader`、`Handler`、`Responder` 多类线程协作。

###### Connection

IPC 连接建立在 TCP 上。客户端和服务端视角不同，分别用 `Client.Connection` 与 `Server.Connection` 表示。

客户端通过 `ConnectionId` 决定连接是否可复用。其相等性由三部分共同决定：

| 字段 | 类型 | 意义 |
|---|---|---|
| `address` | `InetSocketAddress` | 远端主机与监听端口 |
| `ticket` | `UserGroupInformation` | 用户及用户组身份 |
| `protocol` | `Class<?>` | IPC 协议接口类型 |

只有三者都相等，多个 IPC 客户端才共享同一 TCP/IPC 连接。复用可减少两端连接资源，也省去重复握手时间。

`ConnectionHeader` 是 TCP 建立后双方交换的第一条 IPC 层消息，携带用户信息与协议接口信息；服务器据此检查“是否实现该协议”和“当前用户是否有权调用”。

> [!warning] 连接复用边界
> “同一服务器”不足以保证复用：用户身份或协议接口不同，`ConnectionId` 就不同，必须建立独立连接。

###### Call

远程方法调用在两端分别表示为 `Client.Call` 和 `Server.Call`。客户端把调用经连接送出，服务端收到后构造对应的 `Server.Call`，执行业务并回传结果。

`Client.ParallelCall` 是 `Client.Call` 子类，用于并行调用多个 IPC 服务器上的同一方法，并等待全部响应或超时；结果由 `Client.ParallelResults` 聚合。

###### Server 处理器

服务端采用 **Reactor模式**：用事件分派分离 I/O，通过少量事件线程配合处理线程池提高并发，避免为每条连接堆叠复杂同步控制。

| 角色 | 数量/事件 | 责任 |
|---|---|---|
| `Listener` | 全局 1 个；`OP_ACCEPT` | 接受新连接，以轮询方式分给 Reader |
| `Reader` | 多个；`OP_READ` | 读取分配给自己的连接，把请求封装为 `Call` 放入 `callQueue` |
| `Handler` | 多个 | 从 `callQueue` 取调用，执行业务并尝试返回结果 |
| `Responder` | 全局 1 个；`OP_WRITE` | Handler 无法一次写完大响应或慢连接响应时，异步续写 |

```text
OP_ACCEPT → Listener → 轮询分配 Connection
                       ↓
OP_READ   → Reader → Server.Call → callQueue
                                      ↓
                                Handler 执行业务
                                      ↓
                    一次写完 ────────┴──────── 写不完
                       返回                    Responder(OP_WRITE)
```

> [!info] 建议复习原书图表：页码与图号在语料中缺失 - Client 内部类关系图与 Server 处理流程
> 客户端以 Connection 复用承载多个 Call；服务端把接入、读取、执行、回写拆开。慢客户端不会长期占住 Handler，因为未写完的数据可交给 Responder。

#### 4.5 Hadoop IPC 连接相关过程

IPC 连接生命周期分为四段：**建立 → 数据读写 → 心跳维护 → 关闭清理**。连接与方法调用是两套相互关联但可分别分析的流程。

##### 4.5.1 IPC 连接成员变量

###### Client.Connection 的成员变量

```java
private InetSocketAddress server;
private ConnectionHeader header;
private final ConnectionId remoteId;
private Socket socket = null;
private DataInputStream in;
private DataOutputStream out;
private Hashtable<Integer, Call> calls = new Hashtable<Integer, Call>();
private AtomicLong lastActivity = new AtomicLong();
private AtomicBoolean shouldCloseConnection = new AtomicBoolean();
private IOException closeException;
```

| 类别 | 字段 | 作用 |
|---|---|---|
| TCP | `server`、`socket`、`in`、`out` | 远端地址、套接字和双向流 |
| IPC 身份 | `header`、`remoteId` | 连接创建时确定，后续保持不变 |
| 生命周期 | `lastActivity`、`shouldCloseConnection`、`closeException` | 记录最近 I/O、关闭意图、异常关闭原因 |
| 调用 | `calls` | `callId → Client.Call`，保存该复用连接上的未完成调用 |

`Client.Connection` 本身继承 `Thread`。置位 `shouldCloseConnection` 会让连接线程停止工作；只有执行 `close()` 并从映射中移除后，后续调用才会为同一 `ConnectionId` 新建连接。

###### Server.Connection 的成员变量

```java
private boolean rpcHeaderRead = false;
private boolean headerRead = false;
private SocketChannel channel;
private ByteBuffer data;
private ByteBuffer dataLengthBuffer;
private LinkedList<Call> responseQueue;
private volatile int rpcCount = 0;
private long lastContact;
private int dataLength;
private Socket socket;
private String hostAddress;
private int remotePort;
private InetAddress addr;
ConnectionHeader header = new ConnectionHeader();
private final int AUTHROIZATION_FAILED_CALLID = -1;
private final Call authFailedCall =
    new Call(AUTHROIZATION_FAILED_CALLID, null, this);
private ByteArrayOutputStream authFailedResponse =
    new ByteArrayOutputStream();
```

服务端先完成两级检查：

1. `rpcHeaderRead=true`：已读取并通过 Hadoop IPC 实现版本检查。
2. `headerRead=true`：已读取 `ConnectionHeader`，确认协议存在及调用权限。

两者均通过后才进入正常 RPC 请求处理。`responseQueue` 保存待发送响应，`rpcCount` 记录连接上正在处理的调用数，`lastContact` 用于清理长时间无数据的客户端。

> [!warning] 两种“版本”不要混淆
> `rpcHeaderRead` 检查的是 **IPC 实现协议版本**；`VersionedProtocol.getProtocolVersion()` 检查的是**具体业务接口版本**。前者决定连接格式能否理解，后者决定接口方法是否兼容。

> [!warning] 原文标识符
> `AUTHROIZATION_FAILED_CALLID` 在语料中少了 `I`，可能是旧源码中的命名或转录错误；其语义明确：调用 ID `-1` 的伪调用用于返回鉴权/授权失败。

##### 4.5.2 建立 IPC 连接

客户端连接缓存本质为：

```java
Hashtable<ConnectionId, Connection> connections;
```

连接按需建立：只有发生 `Client.Call` 时才调用 `getConnection(remoteId, call)`。

```java
private Connection getConnection(ConnectionId remoteId, Call call) {
    Connection connection;
    do {
        synchronized (connections) {
            connection = connections.get(remoteId);
            if (connection == null) {
                connection = new Connection(remoteId);
                connections.put(remoteId, connection);
            }
        }
    } while (!connection.addCall(call));

    connection.setupIOstreams();
    return connection;
}
```

`addCall()` 若发现 `shouldCloseConnection=true` 就返回 `false`。`do...while` 会重新查表；待旧连接 `close()` 删除映射后创建新连接，保证调用不会塞进正在关闭的连接。

`setupIOstreams()` 的步骤：

1. 创建基础 `Socket` 并连接服务器。
2. 失败时按 `ipc.client.connect.max.retries` 指定次数重试。
3. 根据 `ipc.client.tcpnodelay` 设置 `TcpNoDelay`，关闭 Nagle 延迟以尽快发送小包。
4. `writeHeader()` 依次发送 IPC 魔数、IPC 协议版本（语料为 **4**）、`ConnectionHeader`。
5. 调用 `touch()` 记录最近 I/O 时间。
6. 启动 `Client.Connection` 线程，在 socket 上接收响应。

> [!note] 配置参数
> - `ipc.client.connect.max.retries`：Socket 建连失败的最大重试次数。
> - `ipc.client.tcpnodelay`：是否启用 `TCP_NODELAY`。
> - `ipc.ping.interval`：心跳/读超时间隔，语料默认 **1 分钟**。

##### 4.5.3 数据分帧和读写

TCP 是无消息边界的字节流，接收者必须知道一条消息在哪里结束：

| 分帧方式 | 做法 | 适用性 |
|---|---|---|
| 定长消息 | 双方预先知道固定长度 | 字段结构固定时简单 |
| 边界符 | 发送唯一终止标记 | 内容必须转义边界符 |
| 显式长度 | 固定宽度长度头 + 消息体 | 适合变长请求 |

客户端 → 服务器请求采用**显式长度**，长度字段是 `int`；服务端在 `Connection.readAndProcess()` 中先读长度，再读完整消息。`ConnectionHeader` 也先写长度，因为服务器把它作为特殊请求接收。

服务器 → 客户端响应依赖 Writable 的确定性读取协议：客户端按预期字段读完服务端写出的内容。语料将其称为“定长消息的变种”，并未给出单独边界符。

> [!warning] 原文术语笔误
> 语料多处写“显示长度”，结合上下文应为“**显式长度**（explicit length）”。它表示报文前显式携带长度，不是把长度显示给用户。

##### 4.5.4 维护 IPC 连接

客户端以 `lastActivity` 记录最近一次 I/O，发送与接收都会调用 `touch()`。若读取长期无数据，`PingInputStream` 捕获 socket 超时并决定是否发心跳：

```java
private synchronized void sendPing() throws IOException {
    long curTime = System.currentTimeMillis();
    if (curTime - lastActivity.get() >= pingInterval) {
        lastActivity.set(curTime);
        synchronized (out) {
            out.writeInt(PING_CALL_ID);
            out.flush();
        }
    }
}
```

`PING_CALL_ID=-1`。输出流加锁是为了避免心跳整数与正常请求字节交错，破坏分帧。

```java
private class PingInputStream extends FilterInputStream {
    protected PingInputStream(InputStream in) {
        super(in);
    }

    private void handleTimeout(SocketTimeoutException e)
            throws IOException {
        if (shouldCloseConnection.get() || !running.get() || rpcTimeout > 0) {
            throw e;
        } else {
            sendPing();
        }
    }

    public int read() throws IOException {
        do {
            try {
                return super.read();
            } catch (SocketTimeoutException e) {
                handleTimeout(e);
            }
        } while (true);
    }
}
```

心跳并没有专门线程：`PingInputStream` 装饰 socket 输入流；正常有响应时继续读，读超时时由 `handleTimeout()` 发 ping。若连接准备关闭、客户端已停止或设置了明确 `rpcTimeout>0`，则向上抛超时而不是无限心跳。

服务端收到 `PING_CALL_ID` 后不进入普通调用队列，只清空 `dataLengthBuffer`，准备读取下一条正常消息；每次收到客户端数据还会更新 `lastContact`。

> [!warning] 条件文字与代码矛盾
> 原文称 `shouldCloseConnection.get() || !running.get() || rpcTimeout > 0` 表示“客户端处于正常工作状态”，但代码在该条件为真时直接抛异常；真正允许 `sendPing()` 的是其反面：连接未关闭、客户端仍运行、未设置正的 RPC 超时。

##### 4.5.5 关闭 IPC 连接

触发关闭的主要条件：

- 用户调用 `Client.stop()`。
- 连接发生 I/O 或协议错误，调用 `markClosed()`。
- 连接长时间没有未完成的 RPC，空闲超时。
- 服务端负载过高出现 `OutOfMemoryError`，或长时间收不到客户端数据/心跳。

`Client.stop()` 顺序：`running=false` → `interrupt()` 唤醒各 `Connection` 线程 → 等待所有连接清理结束。

`waitForWork()` 的等待前提：

```java
calls.isEmpty()
    && !shouldCloseConnection.get()
    && running.get()
```

等待可因新调用、`markClosed()`、空闲超时或 `Client.stop()` 结束。仅当连接仍正常、客户端仍运行且已有调用待响应时返回 `true`，随后 `receiveResponse()`；其他情况返回 `false`，让 `run()` 退出并调用 `close()`。

关闭时必须终结所有悬空调用：

```java
private void cleanupCalls() {
    Iterator<Entry<Integer, Call>> itor = calls.entrySet().iterator();
    while (itor.hasNext()) {
        Call c = itor.next().getValue();
        c.setException(closeException);
        itor.remove();
    }
}
```

> [!note] 为什么不能只关 Socket
> 若不对 `calls` 中每个未完成请求设置异常，阻塞在 `call.wait()` 的业务线程可能永远等不到 `notify()` 或错误结果。连接清理必须同时完成**传输资源释放**与**调用状态收敛**。

#### 4.6 Hadoop IPC 方法调用相关过程

IPC 对调用者表现为同步 Java 方法，但底层网络读写异步：客户端用动态代理捕获调用并以 `wait()/notify()` 桥接；服务端用 Listener/Reader、Handler、Responder 完成读、算、写。

> [!warning] 语料结构缺失
> 原文未提供 `4.6.1`，现有内容从 `4.6.2` 开始。

##### 4.6.2 IPC 方法调用成员变量

调用跨三种表示逐层补充传输上下文：

| 阶段 | 类型 | 保存内容 |
|---|---|---|
| Java 方法语义 | `RPC.Invocation` | 方法名、形参类型、实参；实现 `Writable` |
| 客户端等待 | `Client.Call` | `id`、`param`、正常值、异常、完成标志 |
| 服务端执行 | `Server.Call` | `id`、`param`、来源连接、时间戳、序列化响应 |

###### RPC.Invocation

动态代理捕获接口方法后构造 `RPC.Invocation`。它不重复保存接口名，因为同一连接的 `ConnectionHeader` 已携带协议接口；Invocation 只携带方法级上下文，并通过 Writable 发往服务器。

> [!warning] 原文拼写
> 语料中的 `RPC.Inovacation` 为 `RPC.Invocation` 的疑似拼写错误。

###### Client.Call

```java
private class Call {
    int id;
    Writable param;
    Writable value;
    IOException error;
    boolean done;
}
```

- `id`：复用连接上区分并发请求的唯一整数。
- `param`：通常是 `RPC.Invocation`。
- `value` / `error`：正常与异常两种互斥结果；远程异常包装为 `RemoteException`。
- `done`：调用是否完成。完成时 `value` 与 `error` 至少一个非空；`void` 方法也用 `NullWritable` 表示正常空返回。

###### Server.Call

```java
private static class Call {
    private int id;
    private Writable param;
    private Connection connection;
    private long timestamp;
    private ByteBuffer response;
}
```

`id`、`param` 与客户端一致；`connection` 指明响应回哪条连接；正常结果和异常都序列化到 `response`，为 `null` 表示尚未完成。`timestamp` 在收到请求和调用完成时更新，用于清理长期未处理或未发送的响应。

##### 4.6.3 客户端方法调用过程

用户代码看似直接调用接口：

```java
IPCQueryStatus query = (IPCQueryStatus) RPC.getProxy(
    IPCQueryStatus.class, IPCQueryServer.IPC_VER,
    addr, new Configuration());
IPCFileStatus status = query.getFileStatus("/tmp/testIPC");
```

实际调用链：

```text
query.getFileStatus(...)
  → 动态代理 RPC.Invoker.invoke(method, args)
  → new RPC.Invocation(method, args)
  → Client.call(invocation, remoteId)
  → new Client.Call(param)
  → getConnection(remoteId, call)
  → connection.sendParam(call)
  → 调用线程在 call 上 wait()
  → 网络线程收到响应并 callComplete()
  → done=true + notify()
  → 返回 value，或抛出 error
```

`RPC.Invoker` 实现 `InvocationHandler`，持有 `Client`；返回值由 `ObjectWritable` 包装，因此可表达 `null`、Java 基本类型或其他 Writable。异常在 `Client.call()` 内抛出，Invoker 不再二次处理。

```java
public Writable call(Writable param, ConnectionId remoteId)
        throws InterruptedException, IOException {
    Call call = new Call(param);
    Connection connection = getConnection(remoteId, call);
    connection.sendParam(call);

    boolean interrupted = false;
    synchronized (call) {
        while (!call.done) {
            try {
                call.wait();
            } catch (InterruptedException ie) {
                interrupted = true;
            }
        }

        if (interrupted) {
            Thread.currentThread().interrupt();
        }

        if (call.error != null) {
            if (call.error instanceof RemoteException) {
                call.error.fillInStackTrace();
                throw call.error;
            }
            throw wrapException(connection.getRemoteAddress(), call.error);
        }
        return call.value;
    }
}
```

关键同步点：

- 发送请求后，业务线程循环检查 `call.done` 并 `wait()`，防止伪唤醒。
- 接收线程把结果写入 `value`/`error`，`Call.callComplete()` 设置 `done=true` 并 `notify()`。
- 等待期间若线程被中断，代码记录状态，等 RPC 完成后再恢复中断标志。
- 远程异常保留为 `RemoteException`；本地连接异常经 `wrapException()` 加入远端地址上下文。

> [!note] 同步 API、异步网络
> 调用者必须等到 RPC 完成才继续，所以 API 是同步的；但发送、接收由连接线程异步推进。`Client.Call` 是两者之间的共享状态，`wait()/notify()` 完成阻塞与唤醒。

> [!question] 本章自测
> `RPC.Invocation`、`Client.Call`、`Server.Call` 各比前一步多保存什么？为什么同一 Connection 上必须有 Call ID？大响应为什么交给 `Responder`？连接关闭时为什么要遍历 `cleanupCalls()`？

### 第5章 Hadoop 文件系统

> [!abstract] 本章主线
> Hadoop 用 `org.apache.hadoop.fs.FileSystem` 把本地文件、**HDFS**、内存文件系统和 HAR 归档统一到 `Path`、`FileStatus`、`FSDataInputStream`、`FSDataOutputStream` API 下；再通过 URI scheme、`Configuration` 和工厂/缓存选择具体实现。`FilterFileSystem`、`RawLocalFileSystem`、`ChecksumFileSystem` 展示了装饰器、适配器与完整性校验如何组合。

> [!warning] 语料结构缺失
> 本章语料从 `5.4` 开始，未提供 `5.1`～`5.3`。以下不补造缺失内容。

#### 5.4 Java 文件系统

##### 5.4.1 Java 文件系统 API

```java
File f = new File("a.txt");
```

相对路径 `a.txt` 以 JVM 启动时的当前工作目录为基准。`java.io.File` 的底层由包级私有抽象类 `java.io.FileSystem` 实现；例如 `File.renameTo()` 会委托其 `rename()`。`File` 内部持有静态文件系统实例：

```java
private static FileSystem fs = FileSystem.getFileSystem();
```

> [!warning] 同名类陷阱
> `java.io.FileSystem` 是 JDK 内部包级抽象，不是 Hadoop 的 `org.apache.hadoop.fs.FileSystem`。前者不能被外部继承来增加 HDFS 支持，后者才是 Hadoop 的公共抽象文件系统 API。

##### 5.4.2 URI 和 URL

`File.toURI()` 把文件对象转成 `file` URI。绝对 URI 的一般形式：

```text
[scheme]:scheme-specific-part[#fragment]
```

层次式 URI 的 scheme-specific part 通常为：

```text
[//authority]path[?query]
authority = [user-info@]host[:port]
```

| scheme | 资源/协议 |
|---|---|
| `file` | 本地磁盘文件 |
| `http` | HTTP 服务器资源 |
| `ftp` | FTP 服务器资源 |
| `mailto` | 电子邮件地址 |
| `telnet` | Telnet 服务连接 |
| `hdfs` | Hadoop 分布式文件系统 |
| `har` | Hadoop Archive |
| `s3` | 对象存储资源 |
| `kfs` | Hadoop 支持的自定义文件系统之一 |

URI 按标识方式可分为：

- URL（Uniform Resource Locator）：强调资源在网络中的位置以及访问方式。
- URN（Uniform Resource Name）：强调资源自身名称，不依赖当前位置。

> [!warning] 原文 API 拼写与转换表述
> 语料的 `toUIR()` 应为 `toURI()`。从 `file:` URL 到 `File` 时，不能只把整条 URL 字符串交给 `URLDecoder.decode()` 就视为完成；原文只给出概括，实际还需正确处理 URI 路径、平台编码与转义。

#### 5.5 Hadoop 抽象文件系统

Hadoop 借鉴 Linux VFS 思路：上层使用统一接口，下层按 URI scheme 接入不同存储。HDFS 只是 `FileSystem` 的一种实现。

##### 5.5.1 Hadoop 文件系统 API

`org.apache.hadoop.fs.FileSystem` 的方法分两类：文件/目录元数据操作，以及文件内容流式读写。`org.apache.hadoop.fs.Path` 在 `java.net.URI` 上抽象路径，可表示：

```text
file:///dir1/dir2/file1
hdfs://example:port/dir1/dir2
ramfs://demo/file1
```

`getFileStatus(Path)` 一次返回完整 `FileStatus`，减少为每个属性分别发起远程请求：

| `FileStatus` 属性 | 含义 |
|---|---|
| `Path` | 文件或目录路径 |
| `length` | 文件长度 |
| `dir` | 是否为目录 |
| `block_replication` | 副本数 |
| `blocksize` | 块大小 |
| `modification_time` | 最后修改时间 |
| `access_time` | 最后访问时间 |
| `permission` | 权限 |
| `owner` / `group` | 所有者与组 |

`FileStatus` 实现 `Writable`，因此可从服务端序列化到客户端。`getContentSummary()` 提供类似 `du`/`df` 的汇总：文件大小、文件数、目录数、文件配额、已使用空间与已使用文件配额。它不是必须由每个实现重写的抽象方法，可基于 `getFileStatus()` 等基础操作计算。

具体文件系统至少实现的核心接口：

```java
public abstract URI getUri();
public abstract FSDataInputStream open(Path f, int bufferSize)
    throws IOException;
public abstract FSDataOutputStream create(/* ... */)
    throws IOException;
public abstract FSDataOutputStream append(
    Path f, int bufferSize, Progressable progress) throws IOException;
public abstract boolean rename(Path src, Path dst) throws IOException;
public abstract boolean delete(Path f, boolean recursive) throws IOException;
public abstract FileStatus[] listStatus(Path f) throws IOException;
public abstract void setWorkingDirectory(Path newDir);
public abstract Path getWorkingDirectory();
```

| Java `File` | Hadoop `FileSystem` | 分布式语义差异 |
|---|---|---|
| `delete()` | `delete(Path, boolean recursive)` | 删除目录需显式决定是否递归 |
| `renameTo()` | `rename(Path, Path)` | 具体语义由后端文件系统实现 |
| 当前目录隐式参与 | `setWorkingDirectory()` / `getWorkingDirectory()` | 相对 `Path` 由文件系统工作目录解析 |
| 普通流 | `FSDataInputStream` / `FSDataOutputStream` | 增加定位读、切换副本、同步等能力 |

> [!warning] 原文签名笔误
> 语料出现 `FSDataOuputStream`、`abtract`，并把 `getWorkingDirectory()` 写成 `void`。根据上下文，本笔记统一为 `FSDataOutputStream`、`abstract` 与返回 `Path` 的 `getWorkingDirectory()`。

##### 5.5.2 Hadoop 输入/输出流

###### FSDataInputStream

`FileSystem.open()` 返回 `FSDataInputStream`。它继承 `DataInputStream`，并实现 `Seekable`、`PositionedReadable`、`Closeable`。

```java
public interface Seekable {
    void seek(long pos) throws IOException;
    long getPos() throws IOException;
    boolean seekToNewSource(long targetPos) throws IOException;
}
```

- `seek(pos)`：移动当前流位置。
- `getPos()`：返回当前流位置。
- `seekToNewSource(targetPos)`：同一数据存在多个副本时，尝试切换数据源后定位；这对 HDFS 副本读取有意义。

```java
public interface PositionedReadable {
    int read(long position, byte[] buffer, int offset, int length)
        throws IOException;
    void readFully(long position, byte[] buffer, int offset, int length)
        throws IOException;
    void readFully(long position, byte[] buffer) throws IOException;
}
```

| API | 是否改变共享流位置 | 读取保证 |
|---|---:|---|
| `Seekable.seek()` 后普通 `read()` | 是 | 按普通流语义，可能短读 |
| `PositionedReadable.read(position,...)` | 否 | 尝试读取，返回实际字节数 |
| `PositionedReadable.readFully(position,...)` | 否 | 读满指定范围或因流结束/错误失败 |

定位读方法是线程安全的，不改变当前流位置，适合同一流上并发读取不同偏移。

###### FSInputStream

`FSDataInputStream` 包装 `FSInputStream` 获得文件系统能力。`FSInputStream` 继承 `InputStream` 并实现 `Seekable`、`PositionedReadable`。其通用定位读可通过以下步骤实现：

1. `getPos()` 保存当前位置。
2. `seek(position)` 移到目标偏移。
3. 调用普通 `read()`。
4. `seek(oldPos)` 恢复原位置。
5. 整个过程用 `synchronized(this)` 保证线程安全。

> [!warning] 定位读与 seek 的差异
> 定位读不改变调用者观察到的流位置，但底层通用实现可能临时 seek 后再恢复。因此线程安全来自同步，不代表底层从未移动游标。

###### FSDataOutputStream

Hadoop 没有与 `FSInputStream` 对称的 `FSOutputStream`。`FSDataOutputStream` 继承 `DataOutputStream`、实现 `Syncable`，但不实现 `Seekable`：文件系统支持随机读，却不支持随机写。

- `getPos()` 可查看当前写入位置。
- 内部 `PositionCache extends FilterOutputStream` 重写 `write()`，累计字节数。
- `Syncable.sync()` 把流中已保存的数据同步到设备。
- `FSDataInputStream` 与 `FSDataOutputStream` 都是对底层流的增强，构造时依赖实际 `InputStream`/`OutputStream`。

> [!note] 读写能力不对称
> 随机读可通过块定位和副本选择实现；随机写会破坏分布式副本与块流水线的一致性，因此这里只提供顺序创建/追加和当前位置，不提供 `seek()` 写。

##### 5.5.3 Hadoop 文件系统的权限

HDFS 采用类似 Linux 的权限模型：每个文件有 `owner`、`group` 与所有者/同组/其他用户三组 `rwx` 权限。

| 类型 | 保存内容 |
|---|---|
| `FsAction` | `---`、`--x`、`-w-`、`-wx`、`r--`、`r-x`、`rw-`、`rwx` |
| `FsPermission` | 三组 POSIX 风格权限，可用八进制表示 |
| `PermissionStatus` | 在 `FsPermission` 外再加 owner 与 group |
| `FileStatus` | 文件元数据中保存 owner、group、permission |

Hadoop 文件系统在这层只保存身份字符串和权限，不负责创建操作系统用户、组或凭证。新建文件/目录的 owner 来自客户端进程用户，group 继承父目录的组。

```java
public enum FsAction {
    NONE("---"),
    EXECUTE("--x"),
    WRITE("-w-"),
    WRITE_EXECUTE("-wx"),
    READ("r--"),
    READ_EXECUTE("r-x"),
    READ_WRITE("rw-"),
    ALL("rwx");

    public boolean implies(FsAction that) {
        return that != null
            && (ordinal() & that.ordinal()) == that.ordinal();
    }
}
```

`WRITE_EXECUTE("-wx")` 隐含 `WRITE` 与 `EXECUTE`，但不隐含 `READ_EXECUTE`。`implies()` 借助枚举 ordinal 的位组合判断权限包含关系。

> [!warning] 原文拼写
> `FsPremission` 应为 `FsPermission`，`WRTIE` 应为 `WRITE`。此外，“Hadoop 不创建用户”不等于“无身份认证”；这里只说明文件系统权限对象不承担用户生命周期管理。

##### 5.5.4 抽象文件系统中的静态方法

`FileSystem.get()` 是具体文件系统实例的工厂入口：

```java
URI uri = URI.create("ramfs://demo");
Configuration conf = new Configuration();
InMemoryFileSystem inMemFs =
    (InMemoryFileSystem) FileSystem.get(uri, conf);
```

`getLocal(conf)` 等价于按本地 `file:///` URI 获取 `LocalFileSystem`：

```java
public static LocalFileSystem getLocal(Configuration conf)
        throws IOException {
    return (LocalFileSystem) get(LocalFileSystem.NAME, conf);
}
```

核心选择逻辑：

```java
public static FileSystem get(URI uri, Configuration conf)
        throws IOException {
    String scheme = uri.getScheme();
    String authority = uri.getAuthority();
    if (scheme == null) {
        return get(conf);
    }
    if (authority == null) {
        URI defaultUri = getDefaultUri(conf);
        if (scheme.equals(defaultUri.getScheme())
                && defaultUri.getAuthority() != null) {
            return get(defaultUri, conf);
        }
    }
    String disableCacheName =
        String.format("fs.%s.impl.disable.cache", scheme);
    if (conf.getBoolean(disableCacheName, false)) {
        return createFileSystem(uri, conf);
    }
    return CACHE.get(uri, conf);
}
```

决策表：

| 条件 | 结果 |
|---|---|
| URI 无 scheme | 使用默认文件系统 |
| scheme 与默认 URI 相同、当前 URI 无 authority | 补用默认 URI 的 authority |
| `fs.<scheme>.impl.disable.cache=true` | 每次 `createFileSystem()` 新建实例 |
| 默认（该项为 `false`） | 从 `FileSystem.CACHE` 获取/复用实例 |

语料使用 `${fs.default.name}` 配置默认 URI，默认值 `file:///`。创建实现时按 scheme 读取类：

```java
private static FileSystem createFileSystem(
        URI uri, Configuration conf) throws IOException {
    Class<?> clazz =
        conf.getClass("fs." + uri.getScheme() + ".impl", null);
    if (clazz == null) {
        throw new IOException(
            "No FileSystem for scheme: " + uri.getScheme());
    }
    FileSystem fs =
        (FileSystem) ReflectionUtils.newInstance(clazz, conf);
    fs.initialize(uri, conf);
    return fs;
}
```

HDFS 的 scheme 是 `hdfs`，因此读取 `fs.hdfs.impl`，语料给出的实现类为 `org.apache.hadoop.hdfs.DistributedFileSystem`。

缓存键由三元组决定：

```java
static class Key {
    final String scheme;
    final String authority;
    final UserGroupInformation ugi;
}
```

scheme、authority、用户身份全部相等才共享 `FileSystem` 实例。

> [!warning] 共享实例的生命周期陷阱
> FileSystem 初始化成本高，所以默认缓存；但某个调用方若关闭共享实例，会影响其他调用方。只有确实需要独立生命周期时才设置 `fs.<scheme>.impl.disable.cache=true`。

> [!warning] 原文版本与拼写
> 语料使用旧配置名 `fs.default.name`，并出现 `getSchema()`、`schema`、`FileSytem`、`file///`；代码语义分别应为 `getScheme()`、`scheme`、`FileSystem`、`file:///`。实际环境应以所用 Hadoop 版本配置文档为准。

##### 5.5.5 Hadoop 文件系统中的协议处理器

Java `URL.openStream()` 可借助 Hadoop 协议处理器访问 HDFS：

```java
InputStream in = null;
try {
    FsUrlStreamHandlerFactory factory =
        new org.apache.hadoop.fs.FsUrlStreamHandlerFactory();
    URL.setURLStreamHandlerFactory(factory);
    in = new URL("hdfs://example:port/path/file").openStream();
} finally {
    IOUtils.closeStream(in);
}
```

Java 协议处理链：

| Java 抽象 | Hadoop 实现 | 责任 |
|---|---|---|
| `URLStreamHandlerFactory` | `FsUrlStreamHandlerFactory` | 根据 scheme 选择处理器 |
| `URLStreamHandler` | `FsUrlStreamHandler` | 解析 URL，创建连接 |
| `URLConnection` | `FsUrlConnection` | 通过 FileSystem 打开输入流 |
| `URL` | Java 具体类 | 保存 URL 与选定的 handler |

调用流程：

```text
URL("hdfs://...")
  → 已注册的 FsUrlStreamHandlerFactory.createURLStreamHandler("hdfs")
  → 检查 Configuration 中 fs.hdfs.impl
  → 返回通用 FsUrlStreamHandler
  → openConnection()
  → new FsUrlConnection(conf, url)
  → getInputStream()
  → FileSystem.get(url.toURI(), conf)
  → fs.open(new Path(url.getPath()))
```

工厂缓存“某 scheme 是否受 Hadoop 支持”的判断：

```java
public URLStreamHandler createURLStreamHandler(String protocol) {
    if (!protocols.containsKey(protocol)) {
        boolean known =
            conf.getClass("fs." + protocol + ".impl", null) != null;
        protocols.put(protocol, known);
    }
    if (protocols.get(protocol)) {
        return handler;
    }
    return null; // 交回 JVM 处理，如 http
}
```

`FsUrlConnection` 最终仍落到 FileSystem API：

```java
class FsUrlConnection extends URLConnection {
    private Configuration conf;
    private InputStream is;

    public void connect() throws IOException {
        try {
            FileSystem fs = FileSystem.get(url.toURI(), conf);
            is = fs.open(new Path(url.getPath()));
        } catch (URISyntaxException e) {
            throw new IOException(e.toString());
        }
    }

    public InputStream getInputStream() throws IOException {
        if (is == null) {
            connect();
        }
        return is;
    }
}
```

> [!warning] JVM 全局限制
> 每个应用最多安装一个 `URLStreamHandlerFactory`；`URL.setURLStreamHandlerFactory()` 成功后，再安装另一个会报错。它是 JVM 级全局决策，不应在普通业务路径反复执行。

> [!info] 建议复习原书图表：页码与图号在语料中缺失 - URL 协议处理器调用链
> 一个通用 `FsUrlStreamHandler` 无须为 `hdfs`、`har`、`ramfs` 各写一套 handler；它把 scheme 重新交给 `FileSystem.get()`，由配置决定具体实现。

#### 5.6 Hadoop 具体文件系统

##### 5.6.1 FileSystem 层次结构

`FileSystem` 是根抽象，`FilterFileSystem` 用**装饰器模式**在已有文件系统上叠加能力：

```java
public class FilterFileSystem extends FileSystem {
    protected FileSystem fs;

    public FilterFileSystem() {}

    public FilterFileSystem(FileSystem fs) {
        this.fs = fs;
        this.statistics = fs.statistics;
    }
}
```

| 子类 | 增强能力 |
|---|---|
| `ChecksumFileSystem` | 写时生成校验信息、读时校验，发现存储或传输损坏 |
| `HarFileSystem` | 把大量小文件归档为大文件并用索引记录目录、偏移、长度 |

HAR 解决的是 HDFS **小文件问题**：大量小文件会占用 NameNode 大量内存，并放大元数据操作。归档把目录信息与每个文件的数据起始位置、长度写入索引，实际内容合并存于底层文件系统，同时继续通过 `FileSystem` API 供 MapReduce 读取。

> [!info] 建议复习原书图表：页码与图号在语料中缺失 - FileSystem 类层次结构
> 重点不是背全部类名，而是区分“原始实现”和“装饰实现”：`RawLocalFileSystem` 适配本地文件，`ChecksumFileSystem` 包装底层系统加校验，`HarFileSystem` 在底层系统上提供归档视图。

##### 5.6.2 RawLocalFileSystem 的实现

`RawLocalFileSystem` 用**适配器模式**把 Java 本地文件 API 适配到 Hadoop FileSystem：

| Hadoop 抽象 | Java 实现手段 |
|---|---|
| `Path` / 文件目录操作 | 转为 `java.io.File` |
| `FSDataInputStream` | 包装 `LocalFSFileInputStream`，底层 `FileInputStream` |
| `FSDataOutputStream` | 包装 `LocalFSFileOutputStream` |

`mkdirs()` 的递归与短路逻辑：

```java
public File pathToFile(Path path) {
    checkPath(path);
    if (!path.isAbsolute()) {
        path = new Path(getWorkingDirectory(), path);
    }
    return new File(path.toUri().getPath());
}

public boolean mkdirs(Path f) throws IOException {
    Path parent = f.getParent();
    File p2f = pathToFile(f);
    return (parent == null || mkdirs(parent))
        && (p2f.mkdir() || p2f.isDirectory());
}
```

执行要点：

1. `checkPath()` 拒绝不属于当前文件系统的 scheme/authority，例如不能让本地文件系统创建 `hdfs://...`。
2. 相对 Path 先基于工作目录转成绝对路径。
3. `parent == null || mkdirs(parent)`：有父目录时递归创建，失败则短路，不创建当前目录。
4. `p2f.mkdir() || p2f.isDirectory()`：新建成功返回 true；若新建失败但目录已存在也视为成功；若同名普通文件存在则返回 false。

> [!note] 适配器的边界
> `RawLocalFileSystem` 不重写磁盘文件语义，只把 Hadoop 的 `Path`、流和方法签名转换为 Java `File`/`FileInputStream` 能处理的形式。

##### 5.6.3 ChecksumFileSystem 的实现

###### 数据完整性和 CRC

降低数据差错有两条路：提高磁盘/网络设备可靠性，或增加冗余编码做差错控制。检错码只能发现错误，纠错码还能恢复错误。冗余本身也可能损坏，但因冗余量远小于原数据，整体仍能显著增强检测能力。

Hadoop 使用 CRC-32 做错误检测，语料给出的纯 Java 实现为 `org.apache.hadoop.util.PureJavaCrc32`。CRC 把位串视作多项式，通过固定生成多项式的运算得到冗余校验值。

###### Checksum 接口

`java.util.zip.Checksum` 的核心方法：

```java
void update(int b);
void update(byte[] b, int off, int len);
long getValue();
void reset();
```

- `update()` 多次喂入数据。
- `getValue()` 返回校验结果；CRC-32 有效值为 32 位，接口统一返回 `long`。
- `reset()` 清空状态以计算下一批数据。
- JDK `CRC32` 使用本地方法；语料称 Hadoop 用纯 Java 的 `PureJavaCrc32` 改进效率。

> [!warning] 原示例不完整
> 语料中的 `crcDemo()` 使用未定义的 `crc_block_len`，并缺少分号，无法直接编译；它只用于说明 `update()` 可分段调用、最后由 `getValue()` 取结果，不应原样当生产代码使用。

###### ChecksumFileSystem 的实现

`ChecksumFileSystem extends FilterFileSystem`，必须依赖一个底层具体文件系统。对数据文件 `ex.txt`，校验信息保存在隐藏文件：

```text
.ex.txt.crc
```

文件事务必须同时维护数据与 `.crc` 伙伴文件。例如 `rename(src,dst)`：

1. 若 `src` 是目录，直接委托底层 `fs.rename()`，因为目录没有对应校验文件。
2. 先重命名数据文件；失败立即返回。
3. 计算 `getChecksumFile(src)`，不存在则结束。
4. 若 `dst` 是目录，把校验文件一起移入该目录；否则改成新文件对应的隐藏校验名。

写入时，默认每 `io.bytes.per.checksum=512` 字节数据生成一个 4 字节 CRC-32：

$$\text{校验存储开销}\approx\frac{4}{512}=0.78125\%<1\%$$

`ChecksumFSOutputStream` 同时驱动底层数据输出流与校验文件输出流。

> [!warning] 成对维护
> 只移动/删除数据文件而遗漏 `.crc` 文件会破坏校验关系。`ChecksumFileSystem` 的元数据操作之所以不能完全直通底层，就是要维护这两个文件的一致性。

##### 5.6.4 RawInMemoryFileSystem 的实现

`RawInMemoryFileSystem` 不依赖已有文件系统，适合作为 Hadoop API 单元测试桩。它是 `InMemoryFileSystem` 的内部类，而 `InMemoryFileSystem` 继承 `ChecksumFileSystem`，因此内存数据也可叠加完整性校验。

局限与数据结构：

- 不支持目录，全部文件处于根层级。
- 写入前必须知道文件大小并预留空间。
- 所有文件长度之和不能超过文件系统预留空间 `fsSize`。
- `totalUsed` 记录已使用空间。
- `tempFileAttributes` 保存正在生成/已预留但未正常关闭的文件。
- 文件正常关闭后，从临时映射移入 `pathToFileAttribs`。

```java
private static class FileAttributes {
    private byte[] data;
    private int size;

    public FileAttributes(int size) {
        this.size = size;
        this.data = new byte[size];
    }
}
```

`rename()` 只是同步修改映射键，但不覆盖已有目标：

```java
public boolean rename(Path src, Path dst) throws IOException {
    synchronized (this) {
        if (exists(dst)) {
            throw new IOException("Path " + dst + " already exists");
        }
        FileAttributes fAttr =
            pathToFileAttribs.remove(getPath(src));
        if (fAttr == null) return false;
        pathToFileAttribs.put(getPath(dst), fAttr);
        return true;
    }
}
```

> [!warning] 与普通文件系统的差异
> 目标存在时不是覆盖，而是抛异常；源不存在返回 `false`。调用者不能假设不同 `FileSystem` 实现的 rename 覆盖语义完全一致。

> [!warning] 原文尾部缺失
> 语料称 “`InMemoryFileSystem` 已经被注解” 但句子未说明注解类型；小节最后只有编号“8、”而无正文。两处均无法从现有语料恢复，故不推断其含义。

> [!question] 本章自测
> `FileSystem.get()` 如何由 URI 找到 `fs.<scheme>.impl`？缓存键为什么包含 `UserGroupInformation`？`FSDataInputStream` 的定位读为何不改变流位置？每 512 字节一个 CRC-32 的额外空间比例是多少？

### 第6章 HDFS 概述

> [!abstract] 本章主线
> **HDFS** 以高吞吐、超大文件和廉价硬件容错为目标：**NameNode** 管理命名空间与块索引，**DataNode** 保存块和校验数据，客户端先向 NameNode 取元数据，再绕过 NameNode 与 DataNode 流式传输。控制面主要走 **Hadoop RPC**，大数据与检查点文件走 TCP/HTTP 流；写入通过多副本管道和逆向 ACK 完成。

#### 6.1 初识 HDFS

HDFS 是不追求 POSIX 完整兼容的分布式文件系统。语料指出它不直接支持标准 `ls`、`cp`，而提供 Hadoop 自己的命令行入口；设计优先级是**高吞吐与故障恢复**，而非单次操作的低延迟。

##### 6.1.1 HDFS 主要特点

| 特点 | 具体含义 |
|---|---|
| 超大文件 | 面向数百 MB、数百 GB 及 TB（1024 GB）、PB（1024 TB）级数据 |
| 硬件故障常态化 | 数百至上千台数据服务器意味着故障必然发生，系统必须自动检测并恢复 |
| 流式访问 | 批量顺序读取大量数据，优化吞吐量而不是毫秒级响应 |
| 简化一致性 | 典型模型是一次写入、多次读取；创建后通常不做任意位置修改 |
| 副本容错 | 块跨节点复制，读失败可透明切换，副本不足后自动补齐 |

不适用场景：

1. **低延迟交互**：HDFS 为吞吐牺牲访问延迟，毫秒级请求可考虑 HBase 等系统。
2. **大量小文件**：每个文件和块都消耗 NameNode 内存，文件越小，单位有效数据的元数据成本越高。
3. **多写者与随机修改**：同一文件只允许一个写入者，写入发生在末尾，不支持多人同时写或任意位置改写。
4. **依赖透明压缩的场景**：语料明确把“缺少透明压缩技术”列为限制。

> [!warning] 设计目标错配
> HDFS 能存小文件不等于适合小文件，能服务读取不等于适合低延迟查询。选型时先判断“吞吐优先还是延迟优先”“大文件还是海量小文件”。

##### 6.1.2 HDFS 体系架构

HDFS 是 Master/Slave 架构，三个核心角色：

| 角色 | 核心职责 | 是否承载文件数据流 |
|---|---|---:|
| **NameNode** | 管理命名空间、文件/块映射、集群配置、副本调度 | 否 |
| **DataNode** | 把块与校验信息保存为本地文件，执行读写、复制、删除 | 是 |
| Client | 通过命令行/API 操作元数据，并直连 DataNode 读写 | 是 |

语料描述的典型旧版集群有 1 个 NameNode、1 个 SecondaryNameNode、几十到几百个 DataNode，客户端通常比 DataNode 更多。

> [!info] 建议复习原书图表：页码与图号在语料中缺失 - HDFS 总体架构图
> 控制流集中到 NameNode，数据流分散到 DataNode。NameNode 不转发文件内容，因此客户端数量增加时，数据吞吐可由多个 DataNode 分担。

###### 数据块

普通文件系统的块是底层读写单位，语料以 Ext3 默认 **4096 字节**为例；旧版 HDFS 默认块为 **64 MB**。HDFS 大块带来三项收益：

1. 文件块可分布在不同机器/磁盘，所以单文件可大于任一节点的单块磁盘容量。
2. 把“管理文件元数据”与“存储块”分离，简化 DataNode 存储子系统。
3. 便于复制容错；典型副本系数为 **3**，某副本损坏或节点失联时可读其他副本，并从健康副本补复制。

大块还减少 `文件 → 块` 映射数量，降低 NameNode 内存开销；顺序读取时也减少建立网络连接与切换块的次数。

> [!note] 透明性
> 客户端看到连续文件，底层块可位于任意节点；副本故障后换源读取体现**位置透明**与**故障透明**。

###### 名字节点和第二名字节点

NameNode 维护两类关系：

| 关系 | 内容 | 是否持久化到 NameNode 本地 |
|---|---|---:|
| 第一关系 | 目录树、文件/目录元数据、文件到块列表 | 是：`fsimage` + `edits` |
| 第二关系 | 每个块当前位于哪些 DataNode | 否：每次启动由 DataNode 上报重建 |

`fsimage` 是某一时刻的命名空间镜像；之后的变化追加到编辑日志 `edits`。两者合起来才能恢复完整命名空间状态。

SecondaryNameNode（SNN）周期性获取 `fsimage` 与 `edits`，合并生成新镜像并形成 checkpoint，避免 edits 无限增长拖慢 NameNode 启动。

> [!warning] SecondaryNameNode 不是热备 NameNode
> SNN 不接收实时命名空间变更，也不会在 NameNode 故障后自动接管。它只能通过检查点降低恢复成本和元数据丢失风险；该架构下 NameNode 仍是单点故障，需要人工恢复。

###### 数据节点

每个从节点运行 DataNode 守护进程：

- 把 HDFS 块及校验信息写成本地文件，或从本地读出。
- 客户端先向 NameNode 查询块位置，再直接连接 DataNode。
- DataNode 之间复制块，维持副本数。
- 启动时上报全部块；运行中持续心跳、上报变化并接收 NameNode 指令。

若 `b1` 有 3 个副本并分布于 DataNode1/2/3，任一节点宕机或网络不可达时，客户端可从其他节点读取；NameNode 后续安排补副本。

###### 客户端

客户端形态包括命令行、Java API、Thrift、C 库和用户空间文件系统。常用命令：

```bash
# 创建 HDFS 目录
hadoop fs -mkdir /user/demo/testDIR
# 新命令入口也常写为
hdfs dfs -mkdir /user/demo/testDIR

# 上传本地文件；-put 与 -copyFromLocal 在此用途下等价
hadoop fs -copyFromLocal trs.txt /user/aa/hello.txt
hdfs dfs -put trs.txt /user/aa/hello.txt

# 检查路径下块、副本与健康状态
hdfs fsck /user/aa/hello.txt
```

Java API 示例：

```java
Path inPath = new Path("hdfs://<ip>:<port>/user/hello.txt");
FileSystem hdfs = FileSystem.get(inPath.toUri(), conf);
FSDataOutputStream fout = hdfs.create(inPath);
byte[] data = "testing".getBytes();
for (int i = 0; i < 256; i++) {
    fout.write(data);
}
fout.close();
FileStatus stat = hdfs.getFileStatus(inPath);
hdfs.delete(inPath, false);
```

`DistributedFileSystem` 继承 `FileSystem`，把元数据操作转给 NameNode；其输入/输出行为由 `DFSInputStream`、`DFSOutputStream` 支撑，再包装为公共的 `FSDataInputStream`、`FSDataOutputStream`。

> [!warning] 原文代码问题
> 语料写作 `DistributeFileSystem`，应为 `DistributedFileSystem`；路径 `hellow.txt` 疑似拼写错误；`hdfs.delete(inPath)` 缺少分号且是旧式重载。笔记示例显式给出 `delete(inPath, false)`。

##### 6.1.3 HDFS 源码结构

`org.apache.hadoop.hdfs` 下源码可分四组：

| 类别 | 包/工具 | 作用 |
|---|---|---|
| 基础包 | `hdfs.util` | HDFS 辅助数据结构 |
| 安全包 | `hdfs.security.token.block`、`hdfs.security.token.delegation` | 结合 Hadoop 安全框架保护块和委托访问 |
| 实体实现 | `hdfs.server.common` | NameNode/DataNode 共用升级、存储信息等 |
| 实体实现 | `hdfs.protocol` | HDFS 实体间 IPC 协议与共用数据结构 |
| 实体实现 | `hdfs.server.namenode` | NameNode 与命名空间实现，包括后文重点 `FSNamesystem` |
| 实体实现 | `hdfs.server.datanode` | DataNode 实现 |
| 实体实现 | `hdfs.client` | 客户端实现 |
| 度量 | `hdfs.server.namenode.metrics`、`hdfs.server.datanode.metrics` | 统计写入字节数、复制块数等事件 |
| 应用 | `hdfs.tools` | `dfsadmin`、`fsck` 等运维工具 |
| 应用 | `hdfs.server.balancer` | 块分布均衡器，可由 `start-balancer.sh` 启动 |
| WebHDFS | `hdfs.web.resources` 等 4 个包 | 通过 HTTP 读写 HDFS |

语料将 WebHDFS 记为 HDFS 1.0 新能力：相比只读的 hftp，WebHDFS 可经 HTTP 读写，并支撑 C 客户端和 FUSE。

> [!note] 源码定位
> 查协议先看 `hdfs.protocol` / `hdfs.server.protocol`；查元数据控制面看 `hdfs.server.namenode`；查块落盘与传输看 `hdfs.server.datanode`；查用户调用链看 `hdfs.client`。

#### 6.2 基于远程过程调用的接口

HDFS 通信分两类：短控制请求使用 Hadoop RPC；大量文件内容或镜像使用 TCP/HTTP 流。RPC 接口又分客户端协议、服务器间协议与安全相关协议。

| 调用方 → 服务方 | 协议 | 主要用途 |
|---|---|---|
| Client → NameNode | `ClientProtocol` | 元数据操作、读写前块定位、集群状态 |
| Client → DataNode | `ClientDatanodeProtocol` | 块恢复、本地读等少量控制操作 |
| DataNode → NameNode | `DatanodeProtocol` | 握手、注册、块报告、心跳、收命令 |
| DataNode → DataNode | `InterDatanodeProtocol` | 块恢复与副本一致性 |
| SecondaryNameNode/Balancer → NameNode | `NamenodeProtocol` | checkpoint 与块均衡 |

##### 6.2.1 与客户端相关的接口

###### 数据块相关

`org.apache.hadoop.hdfs.protocol.Block` 是块的基础抽象：

```text
blockId          唯一块标识（long）
numBytes         当前块数据长度（long）
generationStamp  块版本/时间戳（long）
```

每次修改块都要更新 generation stamp。同一 `blockId` 若出现不同版本，至少有一个副本无效，需要恢复或删除。块文件名由 ID 派生为 `blk_<id>`；相关方法包括 `getBlockName()`、`isBlockFilename()`。`Block` 实现 `Writable` 与 `Comparable<Block>`。

`LocatedBlock` 不是 `Block` 子类，而是“块 + 位置 + 安全上下文”：

```java
public class LocatedBlock implements Writable {
    private Block b;
    private long offset;
    private DatanodeInfo[] locs;
    private boolean corrupt;
    private Token<BlockTokenIdentifier> blockToken;
}
```

`locs` 只列可用副本位置，不包含已知损坏副本。`LocatedBlocks` 聚合多个 LocatedBlock，并保存 `fileLength` 与 `underConstruction`；文件仍在写时长度可能继续变化。

`BlockLocalPathInfo` 用于同机短路读：客户端与块在同一主机时，通过 `ClientDatanodeProtocol.getBlockLocalPathInfo()` 取得块文件和校验文件本地路径，跳过 DataNode 网络数据流。

> [!warning] Block 与 LocatedBlock
> `Block` 描述“哪个块、长度和版本”；`LocatedBlock` 组合它并增加“在文件中的偏移、哪些节点有副本、是否损坏、访问令牌”。不要误认为继承关系。

###### DatanodeID 和 DatanodeInfo

`DatanodeInfo` 继承 `DatanodeID` 并增加运行状态：

| 类型 | 字段/信息 |
|---|---|
| `DatanodeID` | `name`（流接口主机:端口）、`storageID`、`infoPort`、`ipcPort` |
| `DatanodeInfo` | 容量、已用容量、剩余容量、最近状态更新时间等 |

`storageID` 让 NameNode 识别“某台机器是否换用了不同存储”；`infoPort` 对应 HTTP/HTTPS 管理服务，`ipcPort` 对应 `ClientDatanodeProtocol`，而 `name` 中端口用于数据流。

###### ClientProtocol

`ClientProtocol` 方法分两组：文件系统操作，以及供 `dfsadmin` 查询/设置 HDFS 状态的方法。元数据 API 与 `FileSystem` 大体对应，例如：

```java
// FileSystem 层
boolean rename(Path src, Path dst);
// RPC 协议层
boolean rename(String src, String dst);
```

读文件时 NameNode 参与较少：`getBlockLocations()` 返回位置，`reportBadBlocks()` 上报校验失败。写文件状态机更复杂：

| 方法 | 作用 |
|---|---|
| `create()` | 在命名空间创建新文件，记录权限、副本数、块大小、客户端名 |
| `append()` | 打开已有文件末尾，返回 `LocatedBlock` |
| `addBlock()` | 为新文件或写满的文件申请下一个块 |
| `abandonBlock()` | 放弃无法写入的已分配块 |
| `fsync()` | 持久化 NameNode 端文件相关元数据；不保证 DataNode 数据已持久化 |
| `complete()` | 写完后请求 NameNode 关闭文件 |
| `renewLease()` | 客户端续租，表明写者仍存活 |
| `recoverLease()` | 客户端恢复后推动遗留文件关闭/恢复写入 |

```java
void create(String src, FsPermission masked,
            String clientName, boolean overwrite,
            boolean createParent, short replication,
            long blockSize) throws IOException;
```

`src` 必须是绝对路径；`masked`、`replication`、`blockSize` 都会进入命名空间元数据；`overwrite` 控制覆盖，`createParent` 控制递归建父目录，`clientName` 用于维护写客户端状态。

```java
LocatedBlock addBlock(
    String src,
    String clientName,
    DatanodeInfo[] excludedNodes) throws IOException;
```

IPC 不保存隐式会话，所以每次调用都重带文件与客户端上下文。某候选 DataNode 在真正写入前失效时，客户端 `abandonBlock()`，把故障节点放进 `excludedNodes`，再 `addBlock()`。

租约恢复：客户端定期 `renewLease(clientName)`；NameNode 长时间收不到续租则认为客户端崩溃并尝试关闭文件。恢复后的客户端调用 `recoverLease(path, clientName)`；返回 `true` 表示文件已关闭，可再 `append()`。NameNode 崩溃后可从 edits 中恢复打开文件相关租约状态。

运维方法：

- `setQuota(path, namespaceQuota, spaceQuota)`：目录项配额与空间配额。
- `FSConstants.QUOTA_DONT_SET = Long.MAX_VALUE`：维持原值。
- `FSConstants.QUOTA_RESET = -1`：取消配额。
- `setSafeMode(action)`：进入、离开或查询安全模式。
- `saveNamespace`：安全模式下把内存命名空间保存成新 fsimage 并重置日志。
- `metaSave(filename)`：把主要内存结构写到 Hadoop 日志目录，无须安全模式。
- `refreshNodes()`：重读 include/exclude 主机列表，纳入或退役 DataNode。
- `distributedUpgradeProgress()`、`finalizeUpgrade()`：查询/完成升级。

> [!warning] 安全模式枚举原文写反
> 语料把 `SAFEMODE_LEAVE` 标为“进入”、`SAFEMODE_ENTER` 标为“退出”，与枚举名称相反。按名称语义应为 `ENTER` 进入、`LEAVE` 退出，另一个查询值原文写作 `SAVEMODE_GET`，疑似应为 `SAFEMODE_GET`；使用时必须以目标版本源码为准。

###### ClientDatanodeProtocol

```java
public interface ClientDatanodeProtocol extends VersionedProtocol {
    long versionID = 4L;

    LocatedBlock recoverBlock(
        Block block, boolean keepLength, DatanodeInfo[] targets)
        throws IOException;
    Block getBlockInfo(Block block) throws IOException;
    BlockLocalPathInfo getBlockLocalPathInfo(
        Block block, Token<BlockTokenIdentifier> token)
        throws IOException;
}
```

- `recoverBlock()`：写管道某副本失败后，从健康 DataNode 找共同恢复点，继续输出。
- `getBlockInfo()`：`DFSInputStream.updateBlockInfo()` 读取“仍在写”的文件时，刷新块长度/版本，适应 HDFS 非 POSIX 的可见性。
- `getBlockLocalPathInfo()`：同机读取时返回块文件与校验文件路径。

> [!note] 接口使用频率
> 客户端与 DataNode 的文件内容交换主要走数据流协议；`ClientDatanodeProtocol` 只处理恢复、块信息刷新和本地读等控制请求。

##### 6.2.2 HDFS 各服务器间的接口

###### DatanodeProtocol

在 `DatanodeProtocol` 中 DataNode 是 RPC 客户端，NameNode 是服务端。NameNode 依靠 DataNode 启动与运行期上报重建“块 → 节点”映射。

`DatanodeRegistration extends DatanodeID`，增加 `exportedKeys` 与 `StorageInfo`。`StorageInfo` 含：

| 字段 | 含义 |
|---|---|
| `layoutVersion` | HDFS 存储结构版本，语料称为负整数 |
| `namespaceID` | 存储系统唯一标识 |
| `cTime` | 存储系统创建时间 |

注册时双方核对这些字段，阻止其他集群的数据盘误注册。`NamespaceInfo extends StorageInfo`，另含 `buildVersion` 与 `distributedUpgradeVersion`，描述整个集群而非单节点。

DataNode 启动控制流：

1. `versionRequest()` 握手，取得 `NamespaceInfo` 并核对 build version；升级启动可能到此为止。
2. 正常启动调用 `register(DatanodeRegistration)`，核对身份与存储信息。
3. `blockReport(registration, long[])` 上报全部块，让 NameNode 建立块位置；返回 `DatanodeCommand`。
4. 周期性 `sendHeartbeat()` 上报容量、已用、剩余等状态，并取得命令数组。
5. 收到完整新块后调用 `blockReceived(registration, blocks, delHints)`。

NameNode 命令包括重新注册、立即心跳、删除/复制/恢复块、调整 Balancer 带宽与升级操作。`BlockCommand` 可要求复制、删除多余副本，或选择主 DataNode 协调写失败后的块恢复；禁止 DataNode 服务则通过 `DisallowedDatanodeException`，不靠普通命令对象。

块校验出错的三个检查点：DataNode 接收后落盘前、客户端从 DataNode 读取时、`DataBlockScanner` 周期扫描时。发现坏块后调用 `reportBadBlocks()`；运行/磁盘异常还可用 `errorReport()` 上报，升级状态由 `processUpgradeCommand()` 报告。

> [!warning] 原文拼写
> 语料多次写 `sendHeartBreak()`，应为 `sendHeartbeat()`；“接收数据后、存储数据前”描述的是一个连续校验时点，不应误数成两个独立方法。

###### InterDatanodeProtocol

```java
public interface InterDatanodeProtocol extends VersionedProtocol {
    long versionID = 3L;

    BlockMetaDataInfo getBlockMetaDataInfo(Block block)
        throws IOException;
    BlockRecoveryInfo startBlockRecovery(Block block)
        throws IOException;
    void updateBlock(Block oldblock, Block newblock,
                     boolean finalize) throws IOException;
}
```

正常写管道直接使用流，不为每份数据建立昂贵 RPC；只有故障恢复时选一个 DataNode 作为协调者：

1. 对参与节点调用 `startBlockRecovery()`，收集 `BlockRecoveryInfo(block, wasRecoveredOnStartup)`。
2. 协调者计算各副本可共同恢复的新长度，并与 NameNode 交换信息。
3. 调用 `updateBlock(oldBlock,newBlock,finalize)`，让其他 DataNode 统一块长度与版本。

`getBlockMetaDataInfo()` 在语料所述源码中不被常规 HDFS 流程使用，主要面向维护工具。

###### NamenodeProtocol

```java
public interface NamenodeProtocol extends VersionedProtocol {
    long versionID = 3L;

    BlocksWithLocations getBlocks(DatanodeInfo datanode, long size)
        throws IOException;
    ExportedBlockKeys getBlockKeys() throws IOException;
    long getEditLogSize() throws IOException;
    CheckpointSignature rollEditLog() throws IOException;
    void rollFsImage() throws IOException;
}
```

调用者主要是 SecondaryNameNode 与 Balancer：

- Balancer 用 `getBlocks()` 获取指定 DataNode 的一批块及位置，用 `getBlockKeys()` 取得安全信息，再选择迁移目标。
- SNN 用 `getEditLogSize()` 判断是否值得做 checkpoint。
- `rollEditLog()` 让 NameNode 切换到新 edits，并返回 `CheckpointSignature` 标识本次检查点。
- SNN 经 HTTP 下载旧 fsimage/edits、合并后，配合 `rollFsImage()` 让 NameNode 使用新镜像。

> [!info] 建议复习原书图表：页码与图号在语料中缺失 - HDFS RPC 协议关系图
> `ClientProtocol` 管用户元数据，`DatanodeProtocol` 维持主从关系，`InterDatanodeProtocol` 处理故障恢复，`NamenodeProtocol` 服务检查点与均衡；接口边界对应角色边界。

#### 6.3 非远程过程调用接口

HDFS 借鉴 NFS 的控制面思路，但没有用 RPC 传输大文件内容。RPC 适合短小请求；块数据走 TCP 流，fsimage/edits 走 HTTP 流，避免把长时间、大体积传输占用 RPC 处理线程。

##### 6.3.1 数据节点上的非 IPC 接口

`DataTransferProtocol` 定义 DataNode 的流式协议版本、操作码和状态码：

```java
int DATA_TRANSFER_VERSION = 17;
byte OP_WRITE_BLOCK     = (byte) 80;
byte OP_READ_BLOCK      = (byte) 81;
byte OP_READ_METADATA   = (byte) 82; // Deprecated
byte OP_REPLACE_BLOCK   = (byte) 83;
byte OP_COPY_BLOCK      = (byte) 84;
byte OP_BLOCK_CHECKSUM  = (byte) 85;

int OP_STATUS_SUCCESS            = 0;
int OP_STATUS_ERROR              = 1;
int OP_STATUS_ERROR_CHECKSUM     = 2;
int OP_STATUS_ERROR_INVALID      = 3;
int OP_STATUS_ERROR_EXISTS       = 4;
int OP_STATUS_ERROR_ACCESS_TOKEN = 5;
int OP_STATUS_CHECKSUM_OK        = 6;
```

每条请求都以 `DATA_TRANSFER_VERSION + opcode` 开头，每条响应先给状态码；例如访问令牌无效返回 `OP_STATUS_ERROR_ACCESS_TOKEN`。

###### 6.3.1.1 读数据

读块操作码为 **81**。请求帧：

```text
DATA_TRANSFER_VERSION | OP_READ_BLOCK(81)
| blockId | generationStamp
| offset | length
| clientName | accessToken
```

`blockId + generationStamp` 唯一确定目标块版本，`offset + length` 确定范围，clientName 主要用于日志，token 用于安全检查。

响应由一个头和一个或多个数据包构成：

```text
响应头：status | checksumType | bytesPerChecksum | actualStartOffset?
数据包：packetLength | offsetInBlock | seqno | lastPacketFlag
       | dataLength | checksums... | data...
```

若 `checksumType=CRC32(编码 1)` 且 `bytesPerChecksum=512`，服务端可能把起始位置向前对齐到校验块边界。例如请求从块内偏移 60 开始读 100 字节，为验证这段数据所属的首个 512 字节校验块，响应实际起始偏移可能是 0，并多发前 60 字节。客户端根据 `dataLength` 与 `bytesPerChecksum` 推导校验数据长度。

> [!warning] 读取范围与传输范围不总相等
> 请求的逻辑偏移是 60，不代表线上第一个字节也从 60 开始。校验对齐会让 DataNode 多发送前缀，客户端校验后再丢弃不需要的部分。

###### 6.3.1.2 写数据

写块操作码为 **80**，只允许向块尾追加，不携带随机写 offset。请求头：

```text
DATA_TRANSFER_VERSION | OP_WRITE_BLOCK(80)
| blockId | generationStamp
| pipelineSize | isRecovery | clientName
| hasSrcDataNode | srcDataNode?
| numTargets | targets...
| accessToken | DataChecksum(9 bytes)
```

`hasSrcDataNode=true` 表示源是 DataNode（复制/恢复），会携带 `srcDataNode`；普通客户端写入则为 false。DataChecksum 在语料中为 9 字节，包含校验类型与每校验块字节数。

三副本管道不是客户端同时发送三份：

```text
Client → DN1 → DN2 → DN3
Client ← ACK ← ACK ← ACK
```

建管道时：客户端发给 DN1 的 `targets` 含 DN2、DN3，`numTargets=2`；DN1 发给 DN2 时只余 DN3，值为 1；DN3 为末端，值为 0。各节点建立下一跳后，写请求响应由末端逆流返回；客户端收到成功响应后才开始发送数据包。

数据包格式与读响应包一致。每个 DataNode 接收并写盘后等待下游 ACK，再向上游传递 `DataTransferProtocol.PipelineAck`。ACK 最终到客户端后，`DFSOutputStream` 才能从待确认队列清除此包。

> [!info] 建议复习原书图表：页码与图号在语料中缺失 - 三副本写管道图
> 正向数据把带宽分摊到各节点链路，逆向 ACK 保证每一级都确认本地与下游状态。客户端只承担一份数据发送，而不是对每个副本重复上传。

> [!warning] `tail`/末包标志
> 语料把字段拼为 `tial`，其语义是“是否最后一个包”。它表示本轮数据流结束，不是链路中的“尾节点编号”。

###### 6.3.1.3 其他接口

| 操作 | opcode | 用途 |
|---|---:|---|
| 替换块 | 83 | Balancer 要求目标节点从源节点复制，成功后移除源副本 |
| 拷贝块 | 84 | 读取并传输整个块，不删除源副本 |
| 块校验和 | 85 | 读取块 checksum 信息 |
| 读元数据 | 82 | 已标为 Deprecated |

替换请求包含版本、块 ID、源 storageID、源 `DatanodeInfo` 与 token。目标节点调用块拷贝接口从源节点取得整块；复制成功后借 storageID 通知 NameNode 更新映射并进一步删除源块。

> [!warning] 原文拼写
> 替换帧中的 `TRANSFER_VESION` 应为 `TRANSFER_VERSION`。块替换是“复制成功后删除源”的移动语义，块拷贝本身不删除源。

##### 6.3.2 名字节点和第二名字节点上的非 IPC 接口

NameNode/SNN 虽不保存用户文件内容，却要传输较大的 `fsimage` 与 `edits`。旧版机制使用各节点内嵌的 Jetty HTTP 服务：

```text
SNN 下载 fsimage：
http://<NameNode>:<port>/getimage?getimage=1

SNN 下载 edits：
http://<NameNode>:<port>/getimage?getedit=1

NameNode 从 SNN 下载新 fsimage：
http://<SecondaryNameNode>:<port>/getimage?getimage=1
```

SNN 合并完成后发一个小通知：

```text
http://<NameNode>:<port>/getimage?putimage=1
  &port=<SecondaryNameNode HTTP端口>
  &machine=<SecondaryNameNode地址>
  &token=<CheckpointSignature>
```

通知本身不携带大镜像，只告诉 NameNode 去哪里取、用哪个 checkpoint token 校验。

> [!note] 为什么不用 RPC
> checkpoint 合并和镜像传输耗时长、数据大；RPC 更适合短请求。控制动作可小消息通知，真正文件由 HTTP 流完成。

#### 6.4 HDFS 主要流程

五条典型流程：客户端元数据操作、客户端读、客户端写、DataNode 启动与心跳、SecondaryNameNode 合并元数据。前四条在本节展开，第五条已在 6.2.2 与 6.3.2 给出协议细节。

##### 6.4.1 客户端到名字节点的元数据操作

创建目录：

```text
Client → DistributedFileSystem.mkdirs()
       → ClientProtocol.mkdirs() RPC
       → NameNode 修改目录树并写 edits
```

无文件内容，不需 DataNode 参与。删除则不同：NameNode 先从命名空间移除/标记相关块，暂不主动调用 DataNode；DataNode 下次 `sendHeartbeat()` 时，从响应中的 `DatanodeCommand` 得到删除命令，再删除本地块。

> [!note] NameNode 不反向 RPC DataNode
> 主从关系保持简单：DataNode 主动心跳，NameNode 把复制、删除等命令夹在返回值中。删除 API 返回时，磁盘块可能尚未物理删除，存在短暂延迟。

> [!warning] 原图标注错误
> 语料的“删除文件”流程图仍标作 `mkdir`，明显与正文不符；应理解为客户端发起 delete、NameNode 更新元数据、DataNode 后续在心跳响应中执行块删除。

##### 6.4.2 客户端读文件

```text
Client.open(path)
  → DistributedFileSystem
  → ClientProtocol.getBlockLocations()
  → DFSInputStream 得到一组 LocatedBlock
  → 选择最近 DataNode，走 OP_READ_BLOCK 流读取
  → 块末关闭当前连接
  → 必要时再次 getBlockLocations() 取下一组块
  → 故障则切换同块下一副本
  → 校验失败则 reportBadBlocks()
```

`FSDataInputStream` 是公共包装，具体读取由 `DFSInputStream` 完成。NameNode 不一次返回整个大文件全部块位置，客户端接近当前窗口末尾时再查询下一组；上层仍看到连续字节流。

> [!info] 建议复习原书图表：页码与图号在语料中缺失 - 客户端读文件时序图
> NameNode 只做块定位和坏块记录，实际字节由客户端直接从最近 DataNode 获取。这个旁路设计避免 NameNode 成为所有读取流量的瓶颈。

##### 6.4.3 客户端写文件

正常创建写入：

1. `DistributedFileSystem.create()` RPC 调 NameNode 同名方法，在命名空间建立 under-construction 文件。
2. 客户端得到包装 `DFSOutputStream` 的 `FSDataOutputStream`。
3. 第一次写或当前块写满时，`ClientProtocol.addBlock()` 返回含块 ID、generation stamp 和 `locs` 的 `LocatedBlock`。
4. `DFSOutputStream` 按 `locs` 建立 DataNode 写管道；用户字节先分成 chunk，再组成 packet 放入内部队列。
5. packet 沿管道正向写入，`PipelineAck` 逆向返回；收到 ACK 后从待确认队列移除。
6. 块写完后各 DataNode 调 `DatanodeProtocol.blockReceived()` 报告 NameNode；还有数据则再次 `addBlock()`。
7. `close()` 等待全部 packet 收到 ACK，再调用 `ClientProtocol.complete()` 关闭文件。

DataNode 故障恢复：

1. 关闭旧管道，把已发送但未确认的 packet 重新放回发送队列。
2. 健康副本使用新的 generation stamp，并通知 NameNode。
3. 从管道中删除故障节点，按剩余节点重建管道并重发未确认数据。
4. 故障节点恢复后，其部分写入的旧 generation stamp 块会因版本不匹配被删除。
5. 关闭文件后，NameNode 发现副本不足，再调度新节点复制补齐。

只要存活管道节点数不少于 `dfs.replication.min`（语料默认 **1**），本次写入仍可判成功；目标副本数稍后恢复。

```xml
<!-- hdfs-site.xml：本书旧版语境中的最小写副本阈值 -->
<property>
  <name>dfs.replication.min</name>
  <value>1</value>
</property>
```

> [!warning] “写成功”不等于“副本已齐”
> `dfs.replication.min` 是当前写入可接受的最低副本数，不是文件期望副本数。低于目标但不低于最小值时可先完成，之后由 NameNode 补复制。

> [!info] 建议复习原书图表：页码与图号在语料中缺失 - 客户端写文件与故障重建流程
> 两个关键队列状态是“待发送”和“已发送待确认”；故障时重排未确认 packet 而不是相信部分成功，从而避免丢数据。

##### 6.4.4 数据节点的启动和心跳

DataNode 与 NameNode 的顺序全部经 `DatanodeProtocol`：

```text
versionRequest()
  → register()
  → blockReport()
  → sendHeartbeat() 周期循环
  → 从心跳返回的 DatanodeCommand[] 执行复制/删除等
```

- 普通启动和升级启动都先核对 build version。
- 普通启动继续注册，并校验 namespace/storage 信息，防止把其他集群 DataNode 混入。
- 注册后全量 block report 重建块位置。
- 周期心跳维持存活并上报容量；长时间无心跳则判失效。
- DataNode 不判断某块为何要删，只执行 NameNode 返回的块命令。

> [!question] 本章自测
> 1. 为什么 NameNode 不保存块位置到 fsimage/edits，而在启动时重建？
> 2. SecondaryNameNode 为什么不是 NameNode 热备？
> 3. `Block`、`LocatedBlock`、`LocatedBlocks`、`BlockLocalPathInfo` 各增加什么信息？
> 4. 读请求为何可能返回早于请求 offset 的数据？
> 5. 三副本写管道中数据与 ACK 分别沿什么方向流动？
> 6. `dfs.replication.min=1` 时，少于目标副本数为何仍可能写成功？

### 第7章 数据节点实现

> [!abstract] 本章主线
> **DataNode** 的实现分两层：`DataStorage` 管存储目录生命周期、版本与锁，`FSDataset` 管块文件/校验文件及其状态；其上 `DataXceiverServer` 接受 TCP 连接，`DataXceiver`、`BlockSender`、`BlockReceiver`、`PacketResponder` 分别完成协议分派、读、写和逆向确认。故障恢复由客户端与 NameNode 协调，DataNode 保持相对简单。

#### 7.1 数据块存储

##### 7.1.1 数据节点的磁盘目录文件结构

首次启动集群前，NameNode 必须格式化以创建元数据目录：

```bash
bin/hadoop namenode -format
```

DataNode 可运行时动态加入，不预先格式化；第一次启动时创建存储结构。一个 DataNode 可管理多个目录，由 `dfs.data.dir` 指定，例如：

```xml
<!-- hdfs-site.xml：本书旧版配置名 -->
<property>
  <name>dfs.data.dir</name>
  <value>/data/datanode,/data2/datanode</value>
</property>
```

每个 `dfs.data.dir` 根下一般有 4 个目录与 2 个文件：

| 名称 | 类型 | 内容/状态 |
|---|---|---|
| `blocksBeingWritten/` | 目录 | 客户端发起、尚未提交的块 |
| `tmp/` | 目录 | DataNode 复制而来、尚未提交的块 |
| `current/` | 目录 | 已完整写入并提交的块、校验文件和 `VERSION` |
| `detach/` | 目录 | 升级期间做块分离时的临时副本 |
| `storage` | 二进制文件 | 阻止 Hadoop 0.13 以前版本误用新目录布局 |
| `in_use.lock` | 锁文件 | 保证同一目录只由一个 DataNode 实例占用 |

块状态迁移：

```text
客户端新写 → blocksBeingWritten ─┐
                                  ├→ finalize → current
节点间复制 → tmp ────────────────┘
current → append/recovery → blocksBeingWritten
任一状态 → delete → 最终移除
```

`storage` 文件开头含二进制整数，不是普通文本；其提示字符串故意声明文件“损坏”，让不兼容的 0.13 以前版本启动失败，防止破坏新布局。

`current/` 中主要有两类文件：`blk_<id>` 数据文件，以及带 `.meta` 后缀的校验信息文件。为避免单目录文件数过多，语料指出 `dfs.datanode.numblocks=64` 时目录达到 64 个块即创建子目录，同一父目录最多 64 个子目录；默认一个目录最多放 64 个块，即 128 个数据/校验文件，再加最多 64 个子目录。

> [!warning] `blocksBeingWritten` 与 `tmp`
> 二者都表示“正在写”，差别在来源：客户端写入进入前者，DataNode 间复制进入后者。恢复、提交和重启清理逻辑依赖这个来源差异。

> [!info] 建议复习原书图表：页码与图号在语料中缺失 - DataNode 磁盘目录与块状态图
> 核心不是目录名本身，而是块生命周期：创建来源决定临时目录，成功提交统一进入 `current`，追加则把已提交块重新转为进行中状态。

##### 7.1.2 数据节点存储的实现

DataNode 磁盘管理分成：

- `DataStorage`：目录格式、版本、锁、升级与整体生命周期。
- `FSDataset`：具体块文件、校验文件、卷选择与打开/提交/删除。

存储类层次：

```text
StorageInfo
├─ NamespaceInfo
├─ CheckpointSignature
└─ Storage
   ├─ DataStorage
   └─ FSImage
      └─ CheckpointStorage
```

`StorageInfo` 的三个核心字段会保存在每个数据目录的 `current/VERSION` Java properties 文件中：

| 字段 | 含义 |
|---|---|
| `layoutVersion` | HDFS 磁盘数据结构版本 |
| `namespaceID` | 所属 HDFS 命名空间唯一标识 |
| `cTime` | 存储系统创建时间 |
| `storageID` | DataNode 存储标识（在 VERSION 示例中出现） |

```properties
namespaceID=19724253
storageID=DS-1732453-10.131.7.89-50010-1334564
cTime=0
```

`Storage` 管多个内部类 `StorageDirectory`。每个目录保存 `root`、`StorageDirType dirType`、`FileLock lock`。`StorageDirectory.tryLock()` 必须同时**创建并真正锁定** `in_use.lock`：只创建文件而不持有 OS 文件锁，用户删除/移动该文件后另一个 DataNode 仍可能误用目录。成功后调用 `deleteOnExit()`，JVM 正常退出时删除锁文件。

DataNode 第一次使用目录时，`DataStorage.format(StorageDirectory, NamespaceInfo)`：

1. `clearDirectory()` 删除原目录内容并重建。
2. 从 NameNode 返回的 `NamespaceInfo` 取得 namespaceID 等信息。
3. 建立 `current/`。
4. 写出 `current/VERSION`。
5. 多个 `dfs.data.dir` 分别执行一次。

> [!warning] 格式化是破坏性动作
> `DataStorage.format()` 会清空目录。DataNode 日常启动只是自动识别/初始化目录，不能把 NameNode 的 `-format` 命令习惯性套到已有 DataNode 数据目录。

> [!warning] 原文拼写
> 示例中的 `StorgeID`、`VESION` 分别疑似 `storageID`、`VERSION`。原文“数据(节点)存储 DataStorage 是抽象类 Storage 的子类”应理解为 **Storage 是抽象父类，DataStorage 是其子类**，不能据此断言 DataStorage 自身为抽象类。

> [!warning] 语料结构缺失
> 原文从 `7.1.2` 直接跳到 `7.1.4`，没有 `7.1.3` 的标题或正文。

##### 7.1.4 文件系统数据集的工作机制

`DataStorage` 管“目录能否安全使用”，`FSDataset` 管“块如何在这些目录中创建、写入、提交和删除”。

`FSDataset` 实现 `FSDatasetInterface`，后者与 `FSDatasetMBean` 相连。MBean 暴露 `getDfsUsed()` 等容量指标供 JMX 监控；接口抽象也便于测试替换实现。

`FSDatasetInterface` 方法分三类：

1. 块：创建块、打开块数据流、提交 `finalizeBlock()`。
2. 校验文件：维护块与 `.meta` 文件、打开校验输入流。
3. 生命周期：健康检查与 `shutdown()`。

###### FSDir、FSVolume 与 FSVolumeSet

FSDataset 借鉴 LVM 的“汇集多个物理空间”思想，但并不直接使用 LVM：多个 `dfs.data.dir` 通常落在不同设备上，新块轮流分配以提高磁盘并行吞吐。

| 内部类 | 对应范围 | 关键关系 |
|---|---|---|
| `FSDir` | `current` 下一个目录节点 | `children` 组成块目录树 |
| `FSVolume` | 一项 `dfs.data.dir` | 拥有多个 FSDir |
| `FSVolumeSet` | DataNode 全部数据目录 | 管理一个或多个 FSVolume |

```text
FSDataset.volumes : FSVolumeSet
FSVolumeSet 1 ── * FSVolume 1 ── * FSDir
```

两个关键映射：

```java
HashMap<Block, ActiveFile> ongoingCreates;
HashMap<Block, DatanodeBlockInfo> volumeMap;
```

- `ongoingCreates`：正在写的块 → `ActiveFile(file, threads, visibleLength,...)`。
- `volumeMap`：块 → `DatanodeBlockInfo(volume,file,...)`，定位块属于哪个卷及文件。

> [!note] 与 NameNode 元数据区分
> 本节语料展开的是 DataNode 侧 `DatanodeBlockInfo` 和磁盘文件映射；NameNode 控制面由 `FSNamesystem` 管理命名空间，其块关联常以 `BlockInfo` 一类结构表达。两侧都以 `Block` 为身份基础，但管理目标不同：前者找本地文件，后者维护文件与副本拓扑。

###### 打开数据块和提交数据块

`writeToBlock()` 为块数据文件和校验文件打开一对输出流：

```java
BlockWriteStreams writeToBlock(
    Block b, boolean isRecovery,
    boolean replicationRequest) throws IOException
```

它同时处理**新建、追加、恢复、复制**四种场景，主流程：

1. **检查有效块**：`isValidBlock(b)` 要求数据文件存在且已提交。有效块若不是恢复请求，抛 `BlockAlreadyExistsException`；恢复/追加前调用 `detachBlock()`。
2. **检查正在创建**：从 `ongoingCreates` 取 `ActiveFile`。非恢复请求再次创建则报错；恢复请求先中断旧写线程，移除旧记录，之后 `join()` 等其退出，避免两个线程写同一文件。
3. **选择或复用卷**：新块由 `volumes.getNextVolume(blockSize)` 轮流选卷；恢复进行中的块复用现有临时文件；重新打开已提交块则把数据和 `.meta` 从 `current` 移回临时区。
4. **选择临时目录**：复制请求进 `tmp/`，客户端写/追加进 `blocksBeingWritten/`。
5. **登记状态**：更新 `volumeMap` 与 `ongoingCreates`。
6. **打开双流**：`createBlockWriteStreams(blockFile, metaFile)` 返回数据流和校验流。

有效块恢复前要 `detachBlock()`，原因是升级未提交/可回滚期间，`previous` 与 `current` 可能通过 Linux 硬链接指向同一块。若直接改 current，也会污染 previous；因此先复制到 `detach/` 去除硬链接，再替换目标。

`finalizeBlock()` 类似关闭文件：从两个映射取状态 → `FSVolume.addBlock()` → `FSDir.addBlock()` 把数据与校验文件移到 `current` 的合适子目录 → 更新 `volumeMap` → 删除 `ongoingCreates`。

> [!warning] 提交前后语义
> 临时块存在不代表块有效；只有数据与校验流写完、收到必要确认并执行 `finalizeBlock()` 后，才从“正在创建”变成已提交块。

###### 删除与异步磁盘服务

- `unfinalizeBlock()`：删除复制未成功、尚未提交的块。
- `invalidate()`：删除一个或一批已提交块。
- 批量磁盘删除耗时，`FSDatasetAsyncDiskService` 使用 `ThreadPoolExecutor` 在其他线程执行不要求即时完成的删除，缩短调用线程响应时间。

> [!question] 存储层自测
> `ongoingCreates` 与 `volumeMap` 各保存什么？为什么升级期间修改硬链接块前必须 detach？`finalizeBlock()` 需要同步迁移哪两个文件？

#### 7.2 流式接口的实现

DataNode 先由 `DataStorage`/`FSDataset` 抽象物理存储，再由 TCP 流式接口向客户端、其他 DataNode 和 Balancer 提供块服务。

##### 7.2.1 DataXceiverServer 和 DataXceiver

`DataNode.startDataNode()` 创建 `ServerSocket` 并启动 `DataXceiverServer`：

| 配置/参数 | 语料值 | 作用 |
|---|---:|---|
| `dfs.datanode.address` | 地址 | 流式接口监听地址 |
| `dfs.datanode.port` | 端口 | 流式接口监听端口 |
| socket receive buffer | 设置为 128 KB；原默认 8 KB | 提高大块传输吞吐 |
| `dfs.datanode.max.xcievers`（原文拼法） | 默认 256 | 最大同时数据传输连接数 |

`DataXceiverServer.run()` 阻塞在 `accept()`；每接收一个连接就创建独立 `DataXceiver` 线程，一个请求/连接一线程，适合长时间批量传输。`childSockets` 跟踪所有已打开数据 socket，`maxXceiverCount` 限制并发。

关闭时仅令 `datanode.shouldRun=false` 不能立即唤醒阻塞的 `accept()`；`kill()` 关闭监听 socket，触发 `AsynchronousCloseException`，再遍历关闭 `childSockets`，快速终止整个数据传输服务。

`DataXceiver.run()`：创建输入流 → 检查数据传输协议版本 → 检查并发是否超限 → 读 opcode → 分派到 `readBlock()`、`writeBlock()` 等方法 → finally 关闭输入流与 socket。

> [!warning] 参数拼写与版本
> 语料在文字中给出 `${dfs.datanode.max.xceiver}`，Hadoop 历史版本的实际配置拼写可能与此不同；本笔记保留来源语义并显式提醒，应以目标版本 `hdfs-default.xml` 为准。源码中还出现 `DataXcevierServer`、`accpet()` 等转录错误，均按 `DataXceiverServer`、`accept()` 理解。

##### 7.2.2 读数据

###### 准备和清理

操作码 81 的请求包含 `blockId`、`generationStamp`、`startOffset`、`length`、`clientName` 与访问令牌。`DataXceiver.readBlock()` 先解析请求，再构造 `BlockSender`：构造失败先返回 `OP_STATUS_ERROR`；成功则返回 `OP_STATUS_SUCCESS` 并调用 `sendBlock()`。

```java
BlockSender blockSender = null;
try {
    try {
        blockSender = new BlockSender(
            block, startOffset, length,
            true, true, false,
            datanode, clientTraceFmt);
    } catch (IOException e) {
        out.writeShort(DataTransferProtocol.OP_STATUS_ERROR);
        throw e;
    }

    out.writeShort(DataTransferProtocol.OP_STATUS_SUCCESS);
    long read = blockSender.sendBlock(out, baseStream, null);

    if (blockSender.isBlockReadFully()) {
        try {
            if (in.readShort() == DataTransferProtocol.OP_STATUS_CHECKSUM_OK
                    && datanode.blockScanner != null) {
                datanode.blockScanner.verifiedByClient(block);
            }
        } catch (IOException ignored) {}
    }

    datanode.myMetrics.incrBytesRead((int) read);
    datanode.myMetrics.incrBlocksRead();
} finally {
    IOUtils.closeStream(out);
    IOUtils.closeStream(blockSender);
}
```

若客户端完整读取并验证成功，可追加返回 `OP_STATUS_CHECKSUM_OK`。DataNode 据此让 `blockScanner.verifiedByClient(block)` 记录最近已验证，避免短期内再扫描整块。若客户端发现校验错误，不能自行让 DataNode 标记成功，而应通过 NameNode 的 `reportBadBlocks()` 上报，由控制面决定隔离与补副本。

`BlockSender` 构造时读取 `.meta` 头部的校验类型、`bytesPerChecksum`，并把范围对齐到 chunk：

```java
offset = startOffset - (startOffset % bytesPerChecksum);
long tmpLen = startOffset + length;
if (tmpLen % bytesPerChecksum != 0) {
    tmpLen += bytesPerChecksum - tmpLen % bytesPerChecksum;
}
endOffset = Math.min(blockLength, tmpLen);

long checksumSkip =
    (offset / bytesPerChecksum) * checksumSize;
IOUtils.skipFully(checksumIn, checksumSkip);
blockIn = datanode.data.getBlockInputStream(block, offset);
```

因此实际读取区间是：

$$
\text{offset}=\left\lfloor\frac{\text{startOffset}}{\text{bytesPerChecksum}}\right\rfloor\times\text{bytesPerChecksum}
$$

$$
\text{endOffset}=\min(\text{blockLength},\operatorname{ceilChunk}(\text{startOffset}+\text{length}))
$$

> [!warning] 原文“数据块”歧义
> 此处“为了校验返回整个数据块”实际结合代码应理解为返回覆盖请求区间的完整**校验块/chunk**，并非总是发送整个 HDFS block。

###### “零拷贝”数据传输

普通 Java 流路径大致为：磁盘 → 内核页缓存 → JVM 用户缓冲区 → socket 内核缓冲区 → 网卡。`FileChannel.transferTo(position,count,target)` 可减少 JVM 用户态中转与上下文切换：

```java
public abstract long transferTo(
    long position, long count,
    WritableByteChannel target) throws IOException;
```

语料描述两种内核实现：普通 `transferTo()` 仍可能发生页缓存到 socket 缓冲再到网卡的复制；支持 scatter/gather 或描述符传递时，可让网络栈直接引用文件页，进一步减少内核复制。

> [!warning] 零拷贝与校验的冲突
> 数据若绕过 DataNode 用户态，就不能在这条路径中由 DataNode 逐字节校验。可改用会校验的发送路径，或让客户端校验并以 `OP_STATUS_CHECKSUM_OK` 回报；块扫描器也可独立校验。

> [!info] 建议复习原书图表：页码与图号在语料中缺失 - 普通复制与 transferTo 数据路径图
> 核心结论是零拷贝减少用户态中转和上下文切换，但数据完整性校验位置随之改变，性能优化不能取消端到端校验。

###### 读写数据的速度控制

`BlockTransferThrottler` 用周期配额限制块扫描、Balancer 迁移等后台 I/O，避免挤占前台服务。

$$
\text{bytesPerSecond}=\frac{1000\times\text{bytesPerPeriod}}{\text{period(ms)}}
$$

`throttle(numOfBytes)` 从 `curReserve` 扣减；额度小于等于 0 就等待当前周期结束，再增加 `bytesPerPeriod`，直到可满足本次请求。所有方法同步，保证多个线程共享同一配额。

> [!warning] 这是平均限速，不是匀速整形
> 算法只保证一段时间内平均字节数不超过阈值；等待结束后调用方可能突发大量 I/O。`BlockBalancerThrottler` 还把 Balancer 并发任务限制为 **5** 个（发送与接收合计）。

##### 7.2.3 写数据

###### 准备和清理

`DataXceiver.writeBlock()` 解析 `blockId`、`generationStamp`、`pipelineSize`、恢复标志、客户端、下游目标和校验配置，然后构造 `BlockReceiver`。其构造器调用 `FSDataset.writeToBlock()`，取得块文件与校验文件的输出流；若抛 `IOException`，还会检查是否为磁盘故障。

当前 DataNode 的两侧流：

```text
上游 Socket s：       in 接收数据，replyOut 回 ACK
下游 mirrorSocket：   mirrorOut 转发数据，mirrorIn 收 ACK
```

非末端节点取 `targets` 第一项建立下一跳，把缩短后的目标列表继续写入下游请求。管道建设是逐跳同步的：当前节点发出写请求后等待下游“准备完成”响应，再向上游响应。失败响应附带第一个无法连接的 DataNode 地址。

###### PacketResponder 线程

`BlockReceiver` 从上游接收、校验、落盘并向下游转发；`PacketResponder` 独立读取下游 ACK 并向上游回 ACK。拆成两线程可避免任一 socket 阻塞拖住另一方向。

ACK 向上游发送必须同时满足：

1. 当前 DataNode 已处理完该 packet。
2. 非末端节点已收到下游对同一 packet 的确认。

本地处理结果进入生产者—消费者队列：

```java
class PacketResponder implements Runnable {
    private LinkedList<Packet> ackQueue = new LinkedList<Packet>();

    synchronized void enqueue(
            long seqno, boolean lastPacketInBlock) {
        if (running) {
            ackQueue.addLast(
                new Packet(seqno, lastPacketInBlock));
            notifyAll();
        }
    }
}
```

`BlockReceiver.receivePacket()` 是生产者；Responder 的 `run()` 用 `wait()` 等待队列，取队首 packet 后，从 `mirrorIn` 读取下游 `PipelineAck`，核对序列号，再构造自己的 ACK 经 `replyOut` 发上游。

最后一个 packet 的 ACK 触发收尾：

```java
receiver.close();
block.setNumBytes(receiver.offsetInBlock);
datanode.data.finalizeBlock(block);
datanode.myMetrics.incrBlocksWritten();
datanode.notifyNamenodeReceivedBlock(
    block, DataNode.EMPTY_DEL_HINT);
```

> [!warning] ACK 不是“已收到”就能立即回
> 中间 DataNode 必须等待本地写成功和下游成功两个条件；否则上游可能在副本链尚未落稳时误删待确认 packet。

> [!warning] 原文拼写
> 代码出现 `PipelineAck.UNKOWN_SEQNO`、`PiplineAck`、`mirroIn`、`replySocket` 等疑似转录错误，应结合源码理解为 `UNKNOWN_SEQNO`、`PipelineAck`、`mirrorIn`、`replyOut`。

###### 数据接收

客户端发起的写请求会启动 `PacketResponder`，随后循环接收 packet，直到 `receivePacket()` 返回非正长度：

```java
if (clientName.length() > 0) {
    responder = new Daemon(
        datanode.threadGroup,
        new PacketResponder(
            this, block, mirrorIn, replyOut,
            numTargets, Thread.currentThread()));
    responder.start();
}

while (receivePacket() > 0) {}
```

`receivePacket()` 的步骤：

1. `readNextPacket()` 至少读完整 packet 到 `ByteBuffer buf`。
2. 解析 packet length、offset、seqno、末包标志和数据长度。
3. `setBlockPosition()` 设置块文件与 `.meta` 文件写位置；若追加点落在校验 chunk 中间，先重建该不完整 chunk 的校验状态。
4. 把数据与校验写本地文件。
5. 若有健康下游，`mirrorOut.write(...)` 原样转发并 `flush()`。
6. 本地完成后 `PacketResponder.enqueue(seqno,lastPacket)`。

长度为 0 的 packet 是写管道心跳：客户端长时间无业务数据时仍发送，用于维持各段 TCP 连接。

###### 处理结果上报名字节点

成功路径中，最后 packet 经 ACK、块 finalize 后调用 `notifyNamenodeReceivedBlock()`；失败校验发生在 `BlockReceiver.verifyChunks()` 时，经 `DatanodeProtocol.reportBadBlocks()` 通知 NameNode。

为减少高频 RPC，成功块先批量入队：

```java
private LinkedList<Block> receivedBlockList;
private LinkedList<String> delHints;
```

- `receivedBlockList`：已接收并提交的块。
- `delHints`：对应删除提示；普通写使用空提示，Balancer 替换块时记录源 DataNode。
- `offerService()` 在同步块中把两队列转成等长数组，调用 `namenode.blockReceived(dnRegistration, blockArray, delHintArray)`，成功后删除已上报项。

> [!warning] 两队列必须保持索引一致
> 第 `i` 个 block 对应第 `i` 个 delHint，因此入队、快照和删除都要在嵌套同步保护下成对完成；否则 NameNode 会把删除提示关联到错误块。

###### 数据块恢复

DataXceiver/BlockReceiver 遇到下游异常时主要关闭上游连接并传播错误，把恢复决策交给客户端和 NameNode。客户端从参与节点中选主恢复 DataNode，调用：

```java
LocatedBlock recoverBlock(
    Block block,
    boolean keepLength,
    DatanodeInfo[] targets) throws IOException;
```

| 参数 | 语义 |
|---|---|
| `block` | 待恢复块身份、长度与 generation stamp |
| `keepLength=true` | 只保留与传入块长度相同的副本 |
| `keepLength=false` | 查询各副本长度，取最小值并把参与副本截断到该一致长度 |
| `targets` | 参与恢复的 DataNode 列表 |

主恢复节点用 `InterDatanodeProtocol.startBlockRecovery()` 收集副本信息，再用 `updateBlock(oldBlock,newBlock,finalize)` 统一长度与版本。返回新的 `LocatedBlock` 后，客户端重建写管道并继续发送未确认 packet。

> [!info] 建议复习原书图表：页码与图号在语料中缺失 - PacketResponder 与块恢复流程
> 正常路径靠“本地完成 + 下游 ACK”逐级确认；异常路径不在 DataXceiver 内做复杂重试，而是断链，让客户端选择恢复主节点并重建一致副本集。

###### 数据块替换、数据块拷贝和读数据校验信息

> [!warning] 原文此处缺失
> 语料只留下该小节标题与编号“1、”，没有任何正文。相关操作码与协议作用已在 `6.3.1.3` 按现有语料整理，这里不伪造 DataNode 端实现细节。

> [!question] 本章自测
> 1. `blocksBeingWritten`、`tmp`、`current`、`detach` 分别保存什么状态的块？
> 2. `DataStorage` 与 `FSDataset` 的职责边界是什么？
> 3. `FSVolumeSet → FSVolume → FSDir` 如何映射多个磁盘目录？
> 4. `writeToBlock()` 为什么要中断并等待旧写线程？
> 5. `BlockSender` 为什么把读取起止位置对齐到 checksum chunk？
> 6. PacketResponder 回 ACK 前必须满足哪两个条件？
> 7. `receivedBlockList` 与 `delHints` 为什么必须成对同步？
> 8. `keepLength=false` 的块恢复为何取各副本最小长度？

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. `Configuration` 加载 `core-default.xml` 与 `core-site.xml` 时，同名属性谁覆盖谁？`finalParameters`、`overlay`、`properties` 三个集合分别保存什么？
> 2. 为什么 `addResource()` 只是登记资源，要到第一次 `get*()` 才真正解析 XML？`substituteVars()` 里 `${key}` 的取值顺序是什么（资源 → 系统属性）？
> 3. 配置属性被声明为 `<final>true</final>` 后会发生什么？`Configuration` 自身为何要实现 `Writable`？
> 4. Hadoop 的 `Writable` 相比 Java 原生序列化，在「对象复用」和「流切分（同步点）」上的优势是什么？`Block.readFields()` 校验 `numBytes < 0` 是为了防御什么？
> 5. `RawComparator.compare(byte[] b1, int s1, int l1, byte[] b2, int s2, int l2)` 为什么能避免 Shuffle 排序时创建对象？`WritableComparator` 与 `WritableComparable` 的分工是什么？
> 6. `VIntWritable` 与 `VLongWritable` 为何能兼容（变长编码的取值范围与字节数）？`ObjectWritable` 为什么要写出类名？
> 7. `Serialization` 抽象工厂解决了 `Writable` 的什么短板？Avro / Thrift / Protocol Buffers 各自通过哪个实现类接入？
> 8. `CompressionCodecFactory` 是如何「由文件名反推编码器」的（逆转文件名 + `SortedMap.headMap()` 后缀匹配）？为什么倒着扫文件名？
> 9. `Compressor` 的状态机有哪几个关键方法（`setInput`/`needsInput`/`compress`/`finish`/`finished`/`end`/`reset`/`reinit`）？为什么压缩流必须 `finish()` 而不能只 `close()`？
> 10. 每 `io.bytes.per.checksum=512` 字节配一个 4 字节 CRC-32，额外空间占比是多少？`.crc` 隐藏校验文件由谁创建？
> 11. 常见压缩格式（gzip / bzip2 / LZO / Snappy）在「压缩比、压缩解压速度、是否可切分」上如何取舍？可切分性对 MapReduce 输入分片有什么影响？
> 12. Hadoop 为什么不用 Java RMI 而自造 IPC？`VersionedProtocol.getProtocolVersion()` 在 `RPC.getProxy()` 返回前起什么作用？
> 13. `RPC.Invoker` 动态代理把一次方法调用打包成了什么对象？`ConnectionId` 由哪三个字段决定？为什么同一条 Connection 上必须有 Call ID？
> 14. `Reactor` 的 Listener / Reader / Handler / Responder 各自负责什么？`callQueue` 与 `handlerCount` 的关系是什么？
> 15. IPC 心跳用的 `PING_CALL_ID` 是多少？`PingInputStream` 在 `ipc.ping.interval` 超时后做了什么？`ipc.client.connect.max.retries`、`ipc.client.tcpnodelay` 各自管什么？
> 16. 客户端请求帧与服务端响应帧在「长度字段」上的差异是什么？`Client.call()` 为什么用 `wait()`/`notify()` 而不是回调？
> 17. `FileSystem.get(URI, conf)` 是如何由 URI 的 scheme 找到 `fs.<scheme>.impl` 实现类的？缓存键为什么包含 `UserGroupInformation`？`fs.<scheme>.impl.disable.cache` 用来解决什么问题？
> 18. `FSDataInputStream` 同时实现了 `Seekable` 与 `PositionedReadable`，`read(position, buffer, offset, length)` 为什么不改变流位置、因而可以并发读？`FSDataOutputStream` 为何不支持随机写、`Syncable` 又保证什么？
> 19. `FsPermission`/`FsAction` 如何用位运算表达 rwx？`FsAction.implies()` 判断什么？`PermissionStatus` 包含哪三元组？
> 20. `FsUrlStreamHandlerFactory` 让 `URL` 能直接读 HDFS 的路径，底层最终落到哪两个调用？为什么一个 JVM 只能注册一次？
> 21. `ChecksumFileSystem` 是装饰器模式的典型例子，它把校验和写在哪种文件里？`RawLocalFileSystem` 与它的关系是什么？`HarFileSystem` 解决什么问题？
> 22. HDFS 一个文件的默认块大小与默认副本系数是多少？为什么块不能太小（元数据膨胀）也不能太大（并行度、失败重算代价）？
> 23. `fsimage` 与 `edits` 分别保存什么？为什么**NameNode**不在 `fsimage` 中持久化块到**DataNode**的映射？
> 24. `ClientProtocol` 中 `create`、`addBlock`、`complete`、`abandonBlock`、`recoverLease` 分别在写流程的哪一步被调用？租约（lease）的作用是什么？
> 25. `DatanodeProtocol` 的 `register`、`sendHeartbeat`、`blockReport`、`blockReceived` 各解决什么问题？`NamenodeProtocol` 的 `rollEditLog`/`rollFsImage` 由谁发起？
> 26. `DataTransferProtocol` 的 `DATA_TRANSFER_VERSION` 与几个 opcode（80 写 / 81 读 / 83 替换 / 84 拷贝 / 85 读校验信息）分别对应什么操作？
> 27. 三副本写管道中：数据正向流动、`PipelineAck` 逆向流动，请画出 A→B→C 的箭头方向。`numTargets` 递减如何建立管道？`dfs.replication.min` 与「写成功」判定有什么关系？
> 28. DataNode 存储目录下 `blocksBeingWritten`、`tmp`、`current`、`detach` 分别保存什么状态的块？`in_use.lock` 与 `VERSION`（`storageID`/`layoutVersion`/`namespaceID`/`cTime`）各起什么作用？
> 29. `FSDataset.writeToBlock(b, isRecovery, replicationRequest)` 为什么要先中断并等待旧的写线程？`finalizeBlock()` 迁移哪两个文件、从哪个目录到哪个目录？
> 30. `BlockSender` 为何要把读取起止位置对齐到 checksum chunk（`offset = startOffset - startOffset % bytesPerChecksum`）？零拷贝 `transferTo()` 对校验有什么影响？
> 31. `BlockReceiver` 与 `PacketResponder` 如何通过 `ackQueue` 形成生产者-消费者？向上游回 ACK 必须同时满足哪两个条件？
> 32. `notifyNamenodeReceivedBlock()` 为什么要攒够一批（`receivedBlockList` / `delHints`）再上报？`namenode.blockReceived(dnRegistration, blockArray, delHintArray)` 的三个参数各是什么？
> 33. `BlockTransferThrottler.throttle(numOfBytes)` 的限流公式是什么（`period`、`bytesPerPeriod`、sleep 时长如何推导）？`dfs.datanode.max.xcievers` 限制什么？
> 34. 块恢复时 `keepLength=true` 与 `keepLength=false` 分别取什么长度？为什么 `false` 时取各副本最小长度？

> [!tip] 复习节奏建议
> 第 2、3、4 章是 Hadoop Common 的「地基」，第 5 章是抽象层，第 6、7 章是 HDFS 的血肉。
> 建议顺序：先背 `Configuration` → `Writable` → `RPC` 三条主线，再用「客户端写文件」这一条流程把 `ClientProtocol` + `DataTransferProtocol` + `BlockReceiver` + `PacketResponder` 串起来，最后回头看 DataNode 磁盘目录状态机。

## 相关笔记

- **HDFS**
- **NameNode**
- **DataNode**
- **SecondaryNameNode**
- **Hadoop RPC**
- **Writable**
- [[序列化]]
- **压缩**
- **块**
- **FileSystem**
- **FSNamesystem**
- **BlockInfo**
- **Configuration**
- **Avro**
- **Thrift**
- **Reactor模式**
- **装饰器模式**
- **适配器模式**
- **小文件问题**