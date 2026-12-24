---
title: "gRPC 与序列化（Avro / Thrift / Protobuf）"
source: "7576360bb25b0c19.txt; 178117618d617771.txt"
author: ""
tags:
  - RPC/gRPC
  - 序列化
  - Avro
  - Thrift
  - Protocol Buffers
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 31694
---

# gRPC 与序列化（Avro / Thrift / Protobuf）

> [!abstract] 全书主线
> 两个成员文档合成一条完整链路：**先选型序列化框架（Avro / Thrift / Protobuf）→ 再用 gRPC 把服务跑起来**。
>
> ```
> IDL（.avsc / .thrift / .proto）
>   → 代码生成器（avro-tools / thrift 编译器 / protoc）
>   → 语言原生对象
>   → 二进制序列化（DatumWriter / Protocol / ByteString）
>   → 在 [[gRPC]] 上传输（HTTP/2 + protobuf）
> ```
>
> **一句话抓手**：三者都用 **IDL 生成代码**，真正差别在 Avro 是 **"schema 随数据走"（自描述）**，Thrift 是 **"带 RPC 的全栈框架"**，Protobuf 是 **"只管序列化、压缩效率最高"**——而 **gRPC 最终选了 Protobuf**。

> [!warning] 语料完整性说明（先读）
> 本语料为 DOCX 抽取，**绝大多数代码块、schema/proto/idl 片段、Maven 配置在抽取中丢失**。
> - 凡标注 **⚠️ 补写** 的，均为**按语义重建的标准写法**，便于复习时手敲，**不代表原文原文如此**；
> - 无法推断的标注 **「原文此处缺失」**，绝不编造；
> - 原文编号异常处**全部如实标注**（清单见下）。
>
> | 位置 | 缺失情况 |
> |---|---|
> | Working with Apache Thrift | 从 `2.` 起（**缺 1**）；4 节下从 `4.2` 起（**缺 4.1**） |
> | 深入浅出 gRPC（第二篇） | 多处编号缺节，正文中逐处标注 |

---

## 目录概览

### 第一篇 Serialization（序列化三剑客）

| 章 | 主题 | 一句话要点 |
|---|---|---|
| 1 | Guide to Apache Avro | **schema 独立于数据并置于数据之首**，IDL 用 JSON |
| 2 | Working with Apache Thrift | IDL + **内置 RPC**，Transusport/Protocol 分层 |
| 3 | Introduction to Google Protocol Buffer | **只负责序列化，不负责传输**，gRPC 的默认搭档 |

### 第二篇 深入浅出 gRPC

| 章 | 主题 |
|---|---|
| 4 | gRPC 概念、动机与四种服务方法 |
| 5 | RPC 生命周期（一元 / 服务端流 / 客户端流 / 双向流） |
| 6 | gRPC over HTTP/2 协议细节 |
| 7 | 环境与实战（proto 定义 → 代码生成 → 服务端/客户端） |
| 8 | 认证、压缩、拦截器、错误处理、超时与取消、Metadata |
| 9 | 生态与中间件集成、可观测性、调优 |

---

# 第一篇 Serialization

> [!tip] 本篇定位
> 复习目标：能对着一张表说清**为什么 gRPC 选 Protobuf 而不是 Avro/Thrift**，以及每个框架"从 IDL 到字节"的必经步骤。

## 第 1 章 Guide to Apache Avro

### 1.1 概述

> **Avro is a language independent, schema-based data serialization library。**
> **它使用一个 schema 去执行序列化和反序列化。另外，Avro 使用 JSON 格式去指定数据结构。**

| 特性 | 说明 |
|---|---|
| 语言无关 | language independent |
| Schema 驱动 | **schema-based** |
| IDL 形式 | **JSON**（`.avsc` 文件） |

### 1.2 Apache Avro（五点核心）

① **Avro 是 Apache 开源的序列化与 RPC 框架，在 Hadoop 的数据存储与内部通信中（被广泛使用）。**
**Avro 使用 JSON 作为 IDL 定义语言，可灵活定义 Schema 以及 RPC 通信协议。**

② **Avro 的 IDL 可支持 Record、Array、Map 等复杂数据结构。**
**数据 Schema 使用 JSON 描述并存放在数据文件的起始部分，数据以二进制形式存储，这样进行数据序列化和反序列化时速度很快且占用空间很少。**
**对于 RPC 通信场景，调用方和被调用方在进行握手时交换 Schema 信息。**

③ **数据内容可采用二进制或 JSON 格式，一般为二进制格式，因为其更小、传输效率更高；当调试应用时可采用 JSON，便于观察数据正确性。**

④ **Avro 与 PB 和 Thrift 的不同点是，数据 Schema 独立于数据并在序列化时置于数据之首；最后，其 IDL 使用 JSON 表达，所以无需额外定制 IDL 解析器。**

⑤ **如果追求序列化高效但不使用 RPC，可考虑 PB；如果需要内建的便捷 RPC 支持，可考虑 Thrift；如果需要和动态语言方便集成，可考虑 Avro。**

> [!note] **选型三句诀（本章最大考点，必背）**
> | 诉求 | 选 |
> |---|---|
> | **追求序列化高效但不使用 RPC** | **PB（Protobuf）** |
> | **需要内建的便捷 RPC 支持** | **Thrift** |
> | **需要和动态语言方便集成** | **Avro** |

> [!info] 为什么 Avro 适合动态语言
> **schema 随数据一起走（自描述）** ⇒ 读数据的一方**不需要先编译 IDL 生成类**，靠 通用（Generic）Record + schema 就能解析。
> 这是它与 Thrift/Protobuf（需要先生成代码）最大的体验差异，也是 Hadoop 生态（Hive、Spark、Kafka Schema Registry）偏爱它的原因。

### 1.3 Problem Statement

**假设需要序列化如下对象**（原文示例对象缺失）。

### 1.4 Avro Data Types

① **Avro 支持两种数据类型的对象：**

| 类别 | 说明 |
|---|---|
| **基本类型** | **使用类型名去定义一个 field 的类型。假设一个值是 string：`{"type": "string"}`** |
| **复杂类型** | **6 种复杂类型：`records`、`enums`、`arrays`、`maps`、`unions`、`fixed`** |

② **每个 field 的类型同样需要定义**（对于上述 `ClientIdentifier`，原文类型定义缺失）。

> [!note] 六种复杂类型速记
> | 类型 | 用途 |
> |---|---|
> | `record` | 结构体（对象） |
> | `enum` | 枚举 |
> | `array` | 列表 |
> | `map` | 键值对（key 恒为 string） |
> | `union` | **联合类型（可空字段就用 `["null","string"]`）** |
> | `fixed` | **定长字节（`size` 属性）** |
>
> **Avro 没有内置"可空"概念** —— 可空字段必须写成 union。

### 1.5 Using Avro

① **加入 Maven 依赖，包括**（原文依赖缺失；补：`org.apache.avro:avro` + 编译器插件 `avro-maven-plugin`）
**之后就是如下步骤：**（Schema 创建 → 读 Schema 生成类 → 序列化/反序列化）

### 1.6 Schema Creation

**① 一个 Schema 主要是四种属性：**

| 属性 | 含义 |
|---|---|
| `type` | **类型**（`record` 等） |
| `namespace` | **包名空间** |
| `name` | **schema 名**（生成类的类名） |
| `fields` | **字段列表** |

```json
// ⚠️ 补写
{
  "type": "record",
  "namespace": "com.demo",
  "name": "ClientIdentifier",
  "fields": [
    { "name": "hostName", "type": "string" },
    { "name": "ipAddress", "type": ["null", "string"], "default": null }
  ]
}
```

### 1.6.1 SchemaBuilder Utility

**① `org.apache.avro.SchemaBuilder` 用于创建 schema。**

```java
// ⚠️ 补写：不用 JSON 字符串，纯 Java Builder
Schema schema = SchemaBuilder
    .record("ClientIdentifier").namespace("com.demo")
    .fields()
    .name("hostName").type().stringType().noDefault()
    .endRecord();
```

### 1.7 Reading the Schema

**① 读取 Schema，然后创建相应的 Avro 对象。一旦 Avro 对象创建好，就可以使用它们进行序列化和反序列化。两种方式创建：**
**`SchemaCompiler` 和 Maven。**

| 方式 | 说明 |
|---|---|
| **`SchemaCompiler`（avro-tools）** | 命令行：`java -jar avro-tools.jar compile schema <schema.avsc> <target>` |
| **Maven（`avro-maven-plugin`）** | **`generate-sources` 阶段自动生成 Java 类** |

### 1.8 Serialization and Deserialization with Avro

四个核心抽象（**必背成对关系**）：

| 角色 | 写 | 读 | 创建工厂 |
|---|---|---|---|
| **数据模型转换** | **`DatumWriter<T>`** | **`DatumReader<D>`** | — |
| **编码格式** | **`Encoder`** | **`Decoder`** | **`EncoderFactory` / `DecoderFactory`** |

> **`DatumWriter<T>`：根据 schema 写入数据。**
> 实现类：**`SpecificDatumWriter`、`GenericDatumWriter`、`Json.Writer`、`ProtobufDatumWriter`、`ReflectDatumWriter`、`ThriftDatumWriter`。**
>
> **`DatumReader<D>`：反序列化。**
> 实现类：**`SpecificDatumReader`、`GenericDatumReader`、`Json.ObjectReader`、`Json.Reader`、`ProtobufDatumReader`、`ReflectDatumReader`、`ThriftDatumReader`。**
>
> **`Encoder`：用于定义序列化的格式，两种：JSON 和二进制。`EncoderFactory` 用于生成这两种。**
> **`Decoder`：两种格式 JSON 和二进制，`DecoderFactory` 用于生成。**

> [!note] Specific vs Generic（重要区分）
> | 用法 | 配套类 | 是否需要生成的代码 |
> |---|---|---|
> | **Specific（特定）** | `SpecificDatumWriter` / `SpecificDatumReader` | **需要**（由 schema 生成 POJO） |
> | **Generic（通用）** | `GenericDatumWriter` / `GenericDatumReader` | **不需要**（运行时 `GenericRecord` + schema 直接读写） |
>
> GenericRecord 的写法：`record.put("hostName", "srv-a")` —— **字段用名字访问**，这正是"动态语言友好"的体现。

#### 1.8.1 Serialization

```java
// ⚠️ 补写
DatumWriter<GenericRecord> writer = new SpecificDatumWriter<>(schema);
ByteArrayOutputStream out = new ByteArrayOutputStream();
BinaryEncoder encoder = EncoderFactory.get().binaryEncoder(out, null);
writer.write(record, encoder);
encoder.flush();
byte[] bytes = out.toByteArray();
```

#### 1.8.2 Deserialization

```java
// ⚠️ 补写
DatumReader<GenericRecord> reader = new GenericDatumReader<>(schema);
BinaryDecoder decoder = DecoderFactory.get().binaryDecoder(bytes, null);
GenericRecord result = reader.read(null, decoder);
```

> [!warning] 易错点：`binaryEncoder(out, reuse)`
> 复用 encoder 可避免重复分配缓冲；**用完后必须 `flush()`**，否则数据还在 encoder 内部缓冲里，`toByteArray()` 拿到的是空/残缺数据（与 IO 篇 `flush` 的道理完全一致）。

## 第 2 章 Working with Apache Thrift

> [!warning] 原文缺此节：编号缺失
> 原文从 `2.` 起（**缺 1**）；第 4 节下从 `4.2` 起（**缺 4.1**），如实标注。

### 2.2 Apache Thrift

① **和 Protocol Buffer 用于跨平台序列化和反序列化不同，Thrift 用于系统不同模块间交互。**
② **Thrift 用 Interface Description Language (IDL) 定义数据类型和服务接口，它们存于 `.thrift` 文件。该文件可以用于编译生成源代码。**

| 框架 | 定位 |
|---|---|
| **Protocol Buffer** | **跨平台序列化/反序列化** |
| **Thrift** | **系统不同模块间交互**（含 RPC） |

> [!note] 一句话区分
> Thrift = **序列化 + 传输层 + 服务框架**的一整套 RPC 栈；Protobuf = **只做编解码**，传输交给别人（gRPC 负责）。

### 2.3 Interface Description Language（六种 IDL 构件）

#### 2.3.1 Base Types

基础类型（`bool`、`byte`/`i8`、`i16`、`i32`、`i64`、`double`、`string`、`binary`）。

#### 2.3.2 Special Types

特殊类型（如 `binary` 之于 `string` 的区分处理）。

#### 2.3.3 Structs

**由基础类型和特殊类型组成**（struct 是数据传输对象）。

#### 2.3.4 Containers

容器（`list<T>`、`set<T>`、`map<K,V>`）。

#### 2.3.5 Exceptions

**功能上等价于 structs，它继承自 native exceptions。**

#### 2.3.6 Services

**真正用于通信的接口，使用 thrift 类型定义。**

```thrift
// ⚠️ 补写：一个最小 service
exception InvalidOperation { 1: string why }
struct Work { 1: i32 num1 = 0, 2: i32 num2 }
service Calculator {
    i32 add(1: i32 n1, 2: i32 n2) throws (1: InvalidOperation ouch)
}
```

> [!warning] 易错点：field id（`1:`、`2:`）**
> Thrift 要求每个字段带 **正整数 ID**，序列化时**只传 ID 不传字段名**。
> ⇒ **删除字段不要复用它的旧 ID**，否则新老版本对不上。这和 Protobuf 的 field number 规则一样。

### 2.4 Source Code Generation

#### 2.4.2 Using Library's Executable File

**`FILENAME` 是 IDL 文件，`-r` 表示递归。**

```bash
# ⚠️ 补写
thrift --gen java -r FILENAME.thrift
# 或递归整个目录
thrift -r --gen java <thrift-file>
```

#### 2.4.3 Using Maven Plugin

**使用 maven 生成，`mvn clean install`**（`thrift-maven-plugin`）。

### 2.5 Example of a Client-Server Application

#### 2.5.1 Defining Thrift File

（原文 `.thrift` 文件缺失）

#### 2.5.2 Compiling and Generating a Code

**生成三个文件**（原文未列具体文件名；补：通常生成服务**接口类** + **Client 类** + **Processor 类**/参数结果类）。

#### 2.5.3 Adding a Service Implementation

（原文 `CalculatorHandler` 实现代码缺失）

#### 2.5.4 Writing a Server

**首先定义一个 transport 层 `TServerTransport` 实现类 `TServerSocket`，之后定义 `TServer`，有几种不同实现。**

| Thrift 层次 | 类 | 作用 |
|---|---|---|
| **Transport** | **`TServerTransport` / `TServerSocket`** | 底层传输（socket/文件/内存） |
| **Protocol** | `TProtocol`（`TBinaryProtocol` / `TCompactProtocol` / `TJSONProtocol`） | **数据编码格式** |
| **Processor** | `TProcessor` | 把请求分派到 handler |
| **Server** | **`TServer`** | 服务模型 |

Thrift 的 `TServer` 几种实现（补）：

| 实现 | 特点 |
|---|---|
| `TSimpleServer` | 单线程，测试用 |
| `TThreadPoolServer` | **线程池 + 阻塞 IO** |
| `TNonblockingServer` | **非阻塞 IO（单线程 select）** |
| `TThreadedSelectorServer` | **半同步半异步（生产推荐）** |

#### 2.5.5 Writing a Client

**首先定义一个 transport 层实现 `TSocket`，之后定义合适的协议 `TProtocol`。**

```java
// ⚠️ 补写
TTransport transport = new TSocket("localhost", 9090);
transport.open();
TProtocol protocol = new TBinaryProtocol(transport);
Calculator.Client client = new Calculator.Client(protocol);
System.out.println(client.add(1, 2));
transport.close();
```

> [!note] 分层是 Thrift 的核心设计
> **Transport（怎么传）→ Protocol（怎么编）→ Processor（怎么分派）→ Server（怎么并发）**，四层可自由组合。
> gRPC 后来把这四层固化到 HTTP/2 上，换取了更好的互操作性，但自由度更低。

## 第 3 章 Introduction to Google Protocol Buffer

> [!abstract] 本篇定位
> Protobuf 是 gRPC 的默认 IDL 与编解码格式。本章三点：**只管序列化不管传输、用 protoc 生成代码、Builder 模式构造消息**。

### 3.1 Defining Maven Dependencies

**只负责序列化，不负责传输。**

```xml
<!-- ⚠️ 补写 -->
<dependency>
    <groupId>com.google.protobuf</groupId>
    <artifactId>protobuf-java</artifactId>
    <version>3.x.x</version>
</dependency>
```

> [!warning] **关键结论（本章第一考点）**
> **Protobuf 只负责序列化，不负责传输** —— 传输要么自己做（裸 socket / HTTP），要么交给 **gRPC**。
> 这正是它"轻"的原因，也是它与 Thrift 的根本分工差异（呼应 2.2.①）。

### 3.2 Defining a Protocol

```protobuf
// ⚠️ 补写
syntax = "proto3";
package tutorial;

option java_package = "com.example.tutorial";
option java_outer_classname = "AddressBookProtos";

message Person {
  string name = 1;
  int32 id = 2;
  string email = 3;
}
```

> [!note] field number 规则
> 1~15 **只占 1 字节**（编码进 tag 时更省）⇒ 留给**最常用字段**；16~2047 占 2 字节。
> **19000~19999 是保留区间**（内部使用），不能用。

### 3.3 Generating Java Code From a Protobuf File

**`-I` 表示 proto 文件，`java-out` 表示生成代码路径。**

```bash
# ⚠️ 补写
protoc -I=$SRC_DIR --java_out=$DST_DIR $SRC_DIR/addressbook.proto
```

> [!warning] 易错点
> `-I` 指定的是**proto 文件的"根"（import 相对路径基准）**，`protoc` 最后一个参数才是目标文件。
> 用错会导致 `File not found` 或 import 找不到。

### 3.4 Creating an Instance of Protobuf Defined Messages

**使用 `newBuilder()` 方法创建一个消息类型。**

```java
// ⚠️ 补写
Person john = Person.newBuilder()
    .setId(1234)
    .setName("John Doe")
    .setEmail("jdoe@example.com")
    .build();
```

> [!warning] Protobuf 对象是不可变的
> 生成的 message **没有 setter**（只有 `newBuilder()` / `toBuilder()`）。
> 想改已有对象 ⇒ **`obj.toBuilder().setX(...).build()`**。
> 这与 JavaBean 习惯不同，是初学者最常见的不适应点。

### 3.5 Serializing and Deserializing Protobuf

```java
// ⚠️ 补写
byte[] bytes = john.toByteArray();              // 序列化
Person parsed = Person.parseFrom(bytes);        // 反序列化
```

| 方法 | 作用 |
|---|---|
| `toByteArray()` | 序列化为紧凑二进制 |
| `toByteString()` | 序列化为 **`ByteString`**（**gRPC 里用的就是这个**，避免 byte[] 拷贝） |
| `parseFrom(byte[])` / `parseFrom(ByteString)` / `parseFrom(InputStream)` | 反序列化 |
| `writeTo(OutputStream)` / `writeDelimitedTo` | 流式写 |

> [!info] Protobuf 为什么比 JSON/XML 小又快
> ① **不带字段名**（只传 field number）；② **`varint` 变长整数**（小数字占 1 字节）；
> ③ **无分隔符的两层结构**（tag-length-value / tag-value）；④ 二进制而非文本。
> ⇒ 这就是 gRPC 用它替代 JSON 的性能来源。

### 三者横向对比（汇总表，**必背**）

| 维度 | **Avro** | **Thrift** | **Protobuf** |
|---|---|---|---|
| IDL 形式 | **JSON（`.avsc`）** | **专用 IDL（`.thrift`）** | **专用 IDL（`.proto`）** |
| Schema 位置 | **随数据走，置于数据之首** | 需预先编译 | 需预先编译 |
| 是否需要解析 IDL | **无需定制解析器**（JSON） | 需要编译器 | 需要 `protoc` |
| 是否自带 RPC | **有**（但弱） | **有（内建便捷 RPC）** | **无（只序列化）** |
| 动态语言友好 | **最好**（自描述） | 一般 | 一般 |
| 生态主场 | **Hadoop / Kafka / Spark** | 跨语言微服务（早期） | **gRPC / 云原生** |
| 选型建议 | **需要和动态语言集成** | **需要内建 RPC** | **追求序列化高效且不用 RPC** |

> [!question] 自测
> 面试官问"为什么 gRPC 用 Protobuf 而不是 Avro/Thrift"？
> 答三点：① **只管编解码、体积小速度快**，正好契合 RPC 的热路径；② **有成熟的代码生成器与强类型契约**，跨语言一致性好；③ **HTTP/2 + protobuf 组合**已被 CNCF 生态标准化（Envoy/K8s 都支持），互操作性远强于 Thrift 私有协议。
---

# 第二篇 深入浅出 gRPC

> [!abstract] 本篇主线
> 六篇文章组成的一整套 gRPC 深度解析：**是什么（入门）→ 服务端怎么建 → 客户端怎么调 → 线程模型 → 服务调用方式 → 序列化 → 英文原版实操**。
> 核心问题只有三个：**① gRPC 为什么快？② 它为什么又没那么快（相比私有协议）？③ streaming 怎么用？**

> [!warning] 原文缺此章：系列缺第五篇
> 该系列原文的编号是「入门」「（二）客户端创建和调用原理」「（三）线程模型分析」「（四）服务调用原理」「（六）序列化机制」，**缺第五篇**，无标题线索，如实标注。

## 第 4 章 gRPC 入门及服务端创建和调用原理

### 4.1 RPC 入门

#### 4.1.1 RPC 框架原理

> **RPC 框架的目标就是让远程服务调用更加简单、透明，RPC 框架负责屏蔽底层的传输方式（TCP 或者 UDP）、序列化方式（XML/Json/二进制）和通信细节。**
> **服务调用者可以像调用本地接口一样调用远程的服务提供者，而不需要关心底层通信细节和调用过程。**

| RPC 屏蔽的三件事 | 具体内容 |
|---|---|
| **传输方式** | TCP 或 UDP |
| **序列化方式** | XML / JSON / 二进制 |
| **通信细节** | 连接管理、寻址、重试、超时等 |

```mermaid
flowchart LR
  A[调用方] --> B[本地桩 Stub / 代理]
  B --> C[序列化]
  C --> D[网络传输]
  D --> E[反序列化]
  E --> F[服务端实现]
  F --> G[回程（反向同样流程）]
```

#### 4.1.2 业界主流的 RPC 框架

**业界主流的 RPC 框架整体上分为三类：**

| 类别 | 代表 | 说明 |
|---|---|---|
| **支持多语言的 RPC 框架** | **Google 的 gRPC**、**Apache（Facebook）的 Thrift** | 跨语言 |
| **只支持特定语言的 RPC 框架** | 新浪微博的 **Motan**（Java） | 单一语言栈 |
| **支持服务治理等服务化特性的分布式服务框架** | 阿里的 **Dubbo**（**其底层内核仍然是 RPC 框架**） | RPC + 注册中心/路由/限流等 |

> **随着微服务的发展，基于语言中立性原则构建微服务，逐渐成为一种主流模式。**

> [!note] 关键结论
> 第三类（Dubbo 型）不是"另一种 RPC"，而是 **"RPC 内核 + 服务治理外壳"**。
> 现代趋势是 **"内核用 gRPC + 治理交给 Service Mesh（Envoy/Istio）"** —— 这也是 gRPC 为什么赢：它把自己做薄，让生态去补全。

#### 4.1.3 gRPC 简介

**gRPC 是一个高性能、开源和通用的 RPC 框架，面向服务端和移动端，基于 HTTP/2 设计。**

##### 4.1.3.1 gRPC 概览

1. **gRPC 是由 Google 开发并开源的一种语言中立的 RPC 框架，当前支持 C、Java 和 Go 语言，其中 C 版本支持 C、C++、Node.js、C# 等。**
   **当前 Java 版本最新 Release 版为 `1.5.0`，Git 地址如下：`https://github.com/grpc/grpc-java`**

> [!info] 时效标注
> 原文的"当前最新版 `1.5.0`"是该文章写作时的状态（grpc-java 1.5.0 约为 2017 年）。复习时以**官网最新版**为准，此处保留原文数值。

2. **gRPC 的调用示例如下所示：**（原文调用流程图缺失）

##### 4.1.3.2 gRPC 特点（**四条，必背**）

| # | 特点 |
|---|---|
| 1 | **语言中立，支持多种语言** |
| 2 | **基于 IDL 文件定义服务，通过 proto3 工具生成指定语言的数据结构、服务端接口以及客户端 Stub** |
| 3 | **通信协议基于标准的 HTTP/2 设计，支持双向流、消息头压缩、单 TCP 的多路复用、服务端推送等特性，这些特性使得 gRPC 在移动端设备上更加省电和节省网络流量** |
| 4 | **序列化支持 PB（Protocol Buffer）和 JSON。PB 是一种语言无关的高性能序列化框架，基于 HTTP/2 + PB，保障了 RPC 调用的高性能** |

> [!note] HTTP/2 四大特性 → gRPC 收益对照
> | HTTP/2 特性 | 给 gRPC 带来什么 |
> |---|---|
> | **二进制分帧** | 天然的二进制承载，配合 PB 码流 |
> | **单 TCP 多路复用（Stream）** | **一条连接并发跑多个 RPC**，支撑 streaming 模式 |
> | **头部压缩（HPACK）** | **移动端省流量、省电** |
> | **服务端推送** | 流式响应的基础 |

### 4.2 gRPC 服务端创建

#### 4.2.1 服务端创建业务代码

服务定义（`helloworld.proto`，**原文完整保留**）：

```proto
service Greeter {
rpc SayHello (HelloRequest) returns (HelloReply) {}
}
message HelloRequest {
string name = 1;
}
message HelloReply {
string message = 1;
}
```

服务端创建代码（`HelloWorldServer` 类，**原文代码保留**）：

```java
private void start() throws IOException {
    /* The port on which the server should run */
    int port = 50051;
    server = ServerBuilder.forPort(port)
        .addService(new GreeterImpl())
        .build()
        .start();
    ...
}
```

服务端接口实现类（`GreeterImpl`，**原文代码保留**）：

```java
static class GreeterImpl extends GreeterGrpc.GreeterImplBase {
    @Override
    public void sayHello(HelloRequest req, StreamObserver<HelloReply> responseObserver) {
        HelloReply reply = HelloReply.newBuilder().setMessage("Hello " + req.getName()).build();
        responseObserver.onNext(reply);
        responseObserver.onCompleted();
    }
}
```

> [!warning] **本章第一考点：`onCompleted()` 必须调用**
> 只调 `onNext()` 不调 `onCompleted()` ⇒ **客户端连接会挂住**（hang）。
> 这是 gRPC 服务端实现最常见的低级 bug —— 表现为客户端永远收不到结束信号。
> 记忆：**`onNext` 发响应，`onCompleted` 通知"我说完了"**。

#### 4.2.2 服务端创建流程

1. **gRPC 服务端创建采用 Build 模式，对底层服务绑定、transportServer 和 NettyServer 的创建和实例化做了封装和屏蔽，让服务调用者不用关心 RPC 调用细节，整体上分为三个过程：**

| 过程 # | 内容 |
|---|---|
| ① | **NettyServer 实例创建** |
| ② | **绑定 IDL 定义的服务接口实现类** |
| ③ | **gRPC 服务实例（`ServerImpl`）构建** |

2. **gRPC 服务端创建关键流程分析：**

> **① NettyServer 实例创建：**
> gRPC 服务端创建，首先需要初始化 `NettyServer`，**它是 gRPC 基于 Netty 4.1 HTTP/2 协议栈之上封装的 HTTP/2 服务端**。
> **`NettyServer` 实例由 `NettyServerBuilder` 的 `buildTransportServer` 方法构建，`NettyServer` 构建完成之后，监听指定的 Socket 地址，即可实现基于 HTTP/2 协议的请求消息接入。**

> **② 绑定 IDL 定义的服务接口实现类：**
> **gRPC 与其它一些 RPC 框架的差异点是：服务接口实现类的调用并不是通过动态代理和反射机制，而是通过 proto 工具生成代码；在服务端启动时，将服务接口实现类实例注册到 gRPC 内部的服务注册中心上。**
> **请求消息接入之后，可以根据服务名和方法名，直接调用启动时注册的服务实例，而不需要通过反射的方式进行调用，性能更优。**

> **③ gRPC 服务实例（`ServerImpl`）构建：**
> **`ServerImpl` 负责整个 gRPC 服务端消息的调度和处理。**
> **创建 `ServerImpl` 实例过程中，会对服务端依赖的对象进行初始化，例如 Netty 的线程池资源、gRPC 的线程池、内部的服务注册类（`InternalHandlerRegistry`）等。**
> **`ServerImpl` 初始化完成之后，就可以调用 `NettyServer` 的 `start` 方法启动 HTTP/2 服务端，接收 gRPC 客户端的服务调用请求。**

> [!note] **gRPC 高性能的第一个秘密：不用反射**
> 对比 Dubbo/Spring RCP 常见的"动态代理 + 反射调用"，gRPC 是 **registry.lookupMethod() 查表 → 直接 Java 本地接口调用**。
> 少了 `Method.invoke()` 的装箱、检查、JIT 不友好的调用，这是它快的重要原因之一。

#### 4.2.3 服务端 service 调用流程

1. **gRPC 的客户端请求消息由 `Netty Http2ConnectionHandler` 接入，由 gRPC 负责将 PB 消息（或者 JSON）反序列化为 POJO 对象，然后通过服务定义查询到该消息对应的接口实例，发起本地 Java 接口调用，调用完成之后，将响应消息反序列化为 PB（或者 JSON），通过 HTTP2 Frame 发送给客户端。**

2. **整个 service 调用可以划分为如下四个过程：**

| # | 过程 |
|---|---|
| ① | **gRPC 请求消息接入** |
| ② | **gRPC 消息头和消息体处理** |
| ③ | **内部的服务路由和调用** |
| ④ | **响应消息发送** |

##### 4.2.3.1 gRPC 请求消息接入

1. **gRPC 的请求消息由 Netty HTTP/2 协议栈接入，通过 gRPC 注册的 `Http2FrameListener`，将解码成功之后的 HTTP Header 和 HTTP Body 发送到 gRPC 的 `NettyServerHandler` 中，实现基于 HTTP/2 的 RPC 请求消息接入。**

**关键流程解读：**

- **Netty 4.1 提供了 HTTP/2 底层协议栈，通过 `Http2ConnectionHandler` 及其依赖的其它类库，实现了 HTTP/2 消息的统一接入和处理。**
  **通过注册 `Http2FrameListener` 监听器，可以回调接收 HTTP2 协议的消息头、消息体、优先级、Ping、SETTINGS 等。**
  **gRPC 通过 `FrameListener` 重载 `Http2FrameListener` 的 `onDataRead`、`onHeadersRead` 等方法，将 Netty 的 HTTP/2 消息转发到 gRPC 的 `NettyServerHandler` 中。**

- **Netty 的 HTTP/2 协议接入仍然是通过 `ChannelHandler` 的 CodeC 机制实现，它并不影响 NIO 线程模型。**
  **因此，理论上各种协议、以及同一个协议的多个服务端实例可以共用同一个 NIO 线程池（`NioEventLoopGroup`），也可以独占。**
  **在实践中独占模式普遍会存在线程资源占用过载问题，很容易出现句柄等资源泄漏。**
  **在 gRPC 中，为了避免该问题，默认采用共享池模式创建 `NioEventLoopGroup`，所有的 gRPC 服务端实例，都统一从 `SharedResourceHolder` 分配 `NioEventLoopGroup` 资源，实现 `NioEventLoopGroup` 的共享。**

> [!note] 关键结论：为什么默认共享 NioEventLoopGroup
> 独占模式下一个服务一个 `NioEventLoopGroup`（默认 CPU×2 线程）⇒ **服务多了线程爆炸 + 句柄泄漏**。
> gRPC 用 **`SharedResourceHolder`** 做引用计数的资源池：多个 Server/Channel 共享同一批线程，**按需创建、引用归零则释放**。

##### 4.2.3.2 gRPC 消息头和消息体处理

**1、gRPC 消息头的处理入口是 `NettyServerHandler` 的 `onHeadersRead()`，处理流程如下所示（八步，必背）：**

| 步 | 动作 |
|---|---|
| ① | **对 HTTP Header 的 `Content-Type` 校验，此处必须是 `"application/grpc"`** |
| ② | **从 HTTP Header 的 URL 中提取接口和方法名**，以 `HelloWorldServer` 为例，它的 method 为 **`"helloworld.Greeter/SayHello"`** |
| ③ | **将 Netty 的 HTTP Header 转换成 gRPC 内部的 `Metadata`，`Metadata` 内部维护了一个键值对的二维数组 `namesAndValues`，以及一系列的类型转换方法** |
| ④ | **创建 `NettyServerStream` 对象，它持有了 `Sink` 和 `TransportState` 类，负责将消息封装成 `GrpcFrameCommand`，与底层 Netty 进行交互，实现协议消息的处理** |
| ⑤ | **创建 `NettyServerStream` 之后，会触发 `ServerTransportListener` 的 `streamCreated` 方法**，在该方法中，**主要完成了消息上下文和 gRPC 业务监听器的创建** |
| ⑥ | **gRPC 上下文创建：`CancellableContext` 创建之后，支持超时取消。如果 gRPC 客户端请求消息在 Http Header 中携带了 `"grpc-timeout"`，系统在创建 `CancellableContext` 的同时会启动一个延时定时任务，延时周期为超时时间，一旦该定时器成功执行，就会调用 `CancellableContext.CancellationListener` 的 `cancel` 方法，发送 `CancelServerStreamCommand` 指令** |
| ⑦ | **`JumpToApplicationThreadServerStreamListener` 的创建：它是 `ServerImpl` 的内部类，从命名上基本可以看出它的用途，即从 `ServerStream` 跳转到应用线程中进行服务调用。gRPC 服务端的接口调用主要通过 `JumpToApplicationThreadServerStreamListener` 的 `messageRead` 和 `halfClosed` 方法完成** |
| ⑧ | **将 `NettyServerStream` 的 `TransportState` 缓存到 Netty 的 `Http2Stream` 中，当处理请求消息体时，可以根据 `streamId` 获取到 `Http2Stream`，进而根据 "streamKey" 还原 `NettyServerStream` 的 `TransportState`，进行后续处理** |

**2、gRPC 消息体的处理入口是 `NettyServerHandler` 的 `onDataRead()`。**

> [!note] 超时机制（第 ⑥ 步）要点
> **超时是由 HTTP Header 的 `grpc-timeout` 传递的**（如 `1S`、``、`100m` 单位分别是 h/m/s/ms/us/ns），
> 服务端据此起一个延时任务，到期就发 `CancelServerStreamCommand` —— 这意味着**超时是双方协商的、由客户端发起声明的**。

> [!info] 关键的内部对象速记
> | 对象 | 作用 |
> |---|---|
> | `Metadata` | gRPC 的 HTTP/2 Header 抽象（**二维数组 `namesAndValues`**） |
> | `NettyServerStream` | 一条 HTTP/2 Stream = **一次 RPC 调用** |
> | `Sink` | **写**方向（响应） |
> | `TransportState` | **读**方向（请求），并被缓存到 `Http2Stream` |
> | `CancellableContext` | **可取消的 Context**（超时/客户端取消） |
> | `JumpToApplicationThreadServerStreamListener` | **I/O 线程 → 应用线程**的跳板 |

##### 4.2.3.3 内部的服务路由和调用

**1、内部的服务路由和调用，主要包括如下几个步骤：**

| 步 | 动作 |
|---|---|
| ① | **将请求消息体反序列化为 Java 的 POJO 对象，即 IDL 中定义的请求参数对象** |
| ② | **根据请求消息头中的方法名到注册中心查询到对应的服务定义信息** |
| ③ | **通过 Java 本地接口调用方式，调用服务端启动时注册的 IDL 接口实现类** |

**2、中间的交互流程比较复杂，涉及的类较多，但是关键步骤主要有三个：**

| 关键步骤 | 实现关键 |
|---|---|
| **① 解码** | 对 HTTP/2 Body 进行应用层解码，转换成服务端接口的请求参数。**解码的关键就是调用 `requestMarshaller.parse(input)`，将 PB 码流转换成 Java 对象** |
| **② 路由** | 根据 URL 中的方法名从内部服务注册中心查询到对应的服务实例。**路由的关键是调用 `registry.lookupMethod(methodName)` 获取到 `ServerMethodDefinition` 对象** |
| **③ 调用** | 调用服务端接口实现类的指定方法，实现 RPC 调用。**与一些 RPC 框架不同的是，此处调用是 Java 本地接口调用，非反射调用，性能更优，它的实现关键是 `UnaryRequestMethod.invoke(request, responseObserver)` 方法** |

> [!question] 自测
> 三问：① 谁负责 PB → Java？(**`requestMarshaller.parse`**) ② 谁负责找方法？(**`registry.lookupMethod`**) ③ 谁负责真调？(**`method.invoke`，注意这里的 invoke 是 gRPC 自己的方法名，**不是反射的 `Method.invoke`**)。

> [!warning] 易混点
> 原文写 `method.invoke` 是 **`UnaryRequestMethod.invoke(request, responseObserver)`** —— 这是 gRPC 自己类的方法，**不是 `java.lang.reflect.Method.invoke()`**。
> 别把它理解成反射调用，否则正好把结论记反了。

##### 4.2.3.4 响应消息发送

**1、响应消息的发送由 `StreamObserver` 的 `onNext` 触发，流程如下所示：**

| 步 | 动作 |
|---|---|
| ① | **分别发送 gRPC HTTP/2 响应消息头和消息体，由 `NettyServerStream` 的 `Sink` 将响应消息封装成 `SendResponseHeadersCommand` 和 `SendGrpcFrameCommand`，加入到 `WriteQueue` 中** |
| ② | **`WriteQueue` 通过 Netty 的 `NioEventLoop` 线程进行消息处理，`NioEventLoop` 将 `SendResponseHeadersCommand` 和 `SendGrpcFrameCommand` 写入到 Netty 的 `Channel` 中，进而触发 `DefaultChannelPipeline` 的 `write(Object msg, ChannelPromise promise)` 操作** |
| ③ | **响应消息通过 `ChannelPipeline` 职责链进行调度，触发 `NettyServerHandler` 的 `sendResponseHeaders` 和 `sendGrpcFrame` 方法，调用 `Http2ConnectionEncoder` 的 `writeHeaders` 和 `writeData` 方法，将响应消息通过 Netty 的 HTTP/2 协议栈发送给客户端** |

> [!note] 关键结论：为什么要用 WriteQueue
> 应用线程不直接写 socket，而是**把命令丢进 `WriteQueue`，由 Netty 的 NioEventLoop 统一执行** —— 
> 这既保证了 **Netty 的串行化线程模型**（不被多线程并发写），又实现了 **I/O 线程与应用线程解耦**。

### 4.3 服务端线程模型

> [!warning] 原文编号异常
> 原文在 `2.3 服务端 service 调用流程` 之后直接跳到 **`3.3 服务端线程模型`**，**缺 3.1、3.2**，无标题线索，如实标注。

**gRPC 的线程由 Netty 线程 + gRPC 应用线程组成。**

#### 4.3.1 Netty Server 线程模型

**它的工作流程总结如下：**

| 步 | 动作 |
|---|---|
| ① | **从主线程池（`bossGroup`）中随机选择一个 Reactor 线程作为 Acceptor 线程，用于绑定监听端口，接收客户端连接** |
| ② | **Acceptor 线程接收客户端连接请求之后创建新的 `SocketChannel`，将其注册到主线程池（`bossGroup`）的其它 Reactor 线程上，由其负责接入认证、握手等操作** |
| ③ | **步骤 2 完成之后，应用层的链路正式建立，将 `SocketChannel` 从主线程池的 Reactor 线程的多路复用器上摘除，重新注册到 Sub 线程池（`workerGroup`）的线程上，用于处理 I/O 的读写操作** |

> [!note] 经典 Reactor 主从多线程模型
> **bossGroup（接收连接）→ workerGroup（读写 I/O）**，一个连接只注册到一个 NioEventLoop（串行化，无锁）。

#### 4.3.2 gRPC service 线程模型

**gRPC 服务端调度线程为 `SerializingExecutor`，它实现了 `Executor` 和 `Runnable` 接口，通过外部传入的 `Executor` 对象，调度和处理 `Runnable`，同时内部又维护了一个任务队列 `ConcurrentLinkedQueue`，通过 `run` 方法循环处理队列中存放的 `Runnable` 对象。**

| 组件 | 说明 |
|---|---|
| `SerializingExecutor` | **同时实现 `Executor` 和 `Runnable`** —— 既是一个线程池，也是一个 Task |
| 内部队列 | **`ConcurrentLinkedQueue<Runnable>`** |
| 语义 | **串行执行**（保证同一 Stream 上的回调按序发生） |

#### 4.3.3 线程调度和切换策略

**1、Netty Server I/O 线程的职责：**

| # | 职责 |
|---|---|
| ① | **gRPC 请求消息的读取、响应消息的发送** |
| ② | **HTTP/2 协议消息的编码和解码** |
| ③ | **`NettyServerHandler` 的调度** |

**2、gRPC service 线程的职责：**

| # | 职责 |
|---|---|
| ① | **将 gRPC 请求消息（PB 码流）反序列化为接口的请求参数对象** |
| ② | **将接口响应对象序列化为 PB 码流** |
| ③ | **gRPC 服务端接口实现类调用** |

**3、RPC 的线程模型遵循 Netty 的线程分工原则，即：协议层消息的接收和编解码由 Netty 的 I/O（`NioEventLoop`）线程负责；后续应用层的处理由应用线程负责，防止由于应用处理耗时而阻塞 Netty 的 I/O 线程。**

> [!warning] **本章最重要的反思性结论（原文明确给出缺点）**
> **gRPC 线程模型存在的一个缺点，就是在一次 RPC 调用过程中，做了多次 I/O 线程到应用线程之间的切换，频繁切换会导致性能下降，这也是为什么 gRPC 性能比一些基于私有协议构建的 RPC 框架性能低的一个原因。**
> **尽管 gRPC 的性能已经比较优异，但是仍有一定的优化空间。**

> [!question] 自测
> Q：gRPC 为什么反而比"基于 TCP 私有二进制协议的 RPC 框架"慢？
> A：① **多次 I/O 线程 ↔ 应用线程切换**；② **HTTP/2 本身有协议开销**（分帧、HPACK、流控）；③ **PB 编解码由应用层线程做**，不喂给 Netty 的 CodeC 流水线。
> 换来的是：标准 HTTP/2 ⇒ **天然穿透负载均衡/网关/Service Mesh**， interoperable。这是典型的**标准化 vs 极致性能**取舍。

## 第 5 章 gRPC（二）：客户端创建和调用原理

### 5.1 gRPC 客户端创建流程

#### 5.1.1 背景

1. **gRPC 是在 HTTP/2 之上实现的 RPC 框架，HTTP/2 是第 7 层（应用层）协议，它运行在 TCP（第 4 层 - 传输层）协议之上，相比于传统的 REST/JSON 机制有诸多的优点：**

| # | 优点 |
|---|---|
| ① | **基于 HTTP/2 之上的二进制协议（Protobuf 序列化机制）** |
| ② | **一个连接上可以多路复用，并发处理多个请求和响应** |
| ③ | **多种语言的类库实现** |
| ④ | **服务定义文件和自动代码生成（`.proto` 文件和 Protobuf 编译工具）** |

2. **此外，gRPC 还提供了很多扩展点，用于对框架进行功能定制和扩展，例如，通过开放负载均衡接口可以无缝的与第三方组件进行集成对接（Zookeeper、域名解析服务、SLB 服务等）。**

> [!note] 关键结论：HTTP/2 在 OSI 第 7 层
> 与 Thrift/Dubbo 的"自定义第 7 层协议"不同，gRPC **选择了一个标准的第 7 层协议** ⇒
> 能被一切理解 HTTP/2 的中间设备（Nginx、Envoy、Istio、LB、WAF）看懂 —— **这是它最大的工程价值**。

#### 5.1.2 业务代码示例

**以 gRPC 入门级的 helloworld Demo 为例，客户端发起 RPC 调用的代码主要包括如下几部分：**

| # | 步骤 |
|---|---|
| ① | **根据 hostname 和 port 创建 `ManagedChannelImpl`** |
| ② | **根据 `helloworld.proto` 文件生成的 `GreeterGrpc` 创建客户端 Stub，用来发起 RPC 调用** |
| ③ | **使用客户端 Stub（`GreeterBlockingStub`）发起 RPC 调用，获取响应** |

相关示例代码（`HelloWorldClient` 类，**原文保留**）：

```java
HelloWorldClient(ManagedChannelBuilder<?> channelBuilder) {
    channel = channelBuilder.build();
    blockingStub = GreeterGrpc.newBlockingStub(channel);
    futureStub   = GreeterGrpc.newFutureStub(channel);
    stub         = GreeterGrpc.newStub(channel);
}
public void blockingGreet(String name) {
    logger.info("Will try to greet " + name + " ...");
    HelloRequest request = HelloRequest.newBuilder().setName(name).build();
    try {
        HelloReply response = blockingStub
            .sayHello(request);
    ...
}
```

> [!note] 三种 Stub 一次成型
> | Stub | 调用风格 | 对应第 7 章 3.1 的分类 |
> |---|---|---|
> | **`GreeterBlockingStub`** | 同步阻塞 | ① 同步阻塞式 |
> | **`GreeterFutureStub`** | Future（ListenableFuture） | ② Future-Listener 异步 |
> | **`GreeterStub`** | `StreamObserver` 回调 | ③ 异步流式（Reactive 风） |
>
> **三种 Stub 共享同一个 Channel（`ManagedChannel`）—— 所以它们共享同一条 TCP 连接。**

#### 5.1.3 RPC 调用流程

**gRPC 的客户端调用主要包括：基于 Netty 的 HTTP/2 客户端创建、客户端负载均衡、请求消息的发送和响应接收处理四个流程。**

| # | 流程 |
|---|---|
| 1 | **基于 Netty 的 HTTP/2 客户端创建** |
| 2 | **客户端负载均衡** |
| 3 | **请求消息的发送** |
| 4 | **响应接收处理** |

##### 5.1.3.1 客户端调用总体流程

> **客户端同步阻塞 RPC 调用阻塞的是调用方线程（通常是业务线程），底层 Transport 的 I/O 线程（Netty 的 `NioEventLoop`）仍然是非阻塞的。**

> [!warning] **必背结论（澄清最常见的误解）**
> **"同步阻塞"只阻塞你的业务线程，Netty 侧永远是异步非阻塞的。**
> 所以 **`blockingStub` ≠ 底层 BIO**，它只是"业务线程挂起等待"，I/O 线程一刻也没闲着。

##### 5.1.3.2 ManagedChannel 创建流程

1. **`ManagedChannel` 是对 Transport 层 `SocketChannel` 的抽象，Transport 层负责协议消息的序列化和反序列化，以及协议消息的发送和读取。**
2. **`ManagedChannel` 将处理后的请求和响应传递给与之相关联的 `ClientCall` 进行上层处理，同时，`ManagedChannel` 提供了对 Channel 的生命周期管理（链路创建、空闲、关闭等）。**
3. **`ManagedChannel` 提供了接口式的切面 `ClientInterceptor`，它可以拦截 RPC 客户端调用，注入扩展点，以及功能定制，方便框架的使用者对 gRPC 进行功能扩展。**
4. **`ManagedChannel` 实例构造完成之后，即可创建 `ClientCall`，发起 RPC 调用。**

| 抽象 | 职责 |
|---|---|
| **`ManagedChannel`** | **Channel 生命周期 + 负载均衡 + 拦截器**（长生命周期，**应复用**） |
| **`ClientCall`** | **单次 RPC 调用**（短生命周期，每次 new） |

> [!warning] **高频性能坑：每次调用都 newChannel()**
> `ManagedChannel` **创建成本高**（要建连接、要解析 DNS），必须**复用**（通常是单例/静态字段）。
> 每次 RPC 都新开一个 Channel ⇒ 连接数爆炸 + TIME_WAIT 堆积。
> **正确姿势：一个目标服务一个 Channel，Stub 则按需 new（很廉价）。**

> [!info] `ClientInterceptor` 的典型用途（中间件/链路追踪必知）
> 打日志、**透传 traceId（OpenTelemetry/SkyWalking 的 gRPC 插件就是这么做的）**、认证 `CallCredentials`、重试、Metrics。

##### 5.1.3.3 ClientCall 创建流程

**1、`ManagedChannelImpl` 发起创建一个新的 `ClientCall` 实例。`ClientCall` 的用途是业务应用层的消息调度和处理，它的典型用法如下（原文保留）：**

```java
call = channel.newCall(unaryMethod, callOptions);
call.start(listener, headers);
call.sendMessage(message);
call.halfClose();
call.request(1);
// wait for listener.onMessage()
```

① **其中 `MethodDescriptor` 存放了需要调用 RPC 服务的接口名、方法名、服务调用的方式（例如 UNARY 类型）以及请求和响应的序列化和反序列化实现类。**
**`CallOptions` 则存放了 RPC 调用的其它附加信息，例如超时时间、鉴权信息、消息长度限制和执行客户端调用的线程池等。**

② **设置压缩和解压缩的注册类（`CompressorRegistry` 和 `DecompressorRegistry`），以便可以按照指定的压缩算法对 HTTP/2 消息做压缩和解压缩。**

**2、`ClientCallImpl` 实例创建完成之后，就可以调用 `ClientTransport`，创建 HTTP/2 Client，向 gRPC 服务端发起远程服务调用。**

| 对象 | 存什么 |
|---|---|
| **`MethodDescriptor`** | **接口名、方法名、调用类型（UNARY/流）、Marshaller（序列化器）** |
| **`CallOptions`** | **超时、鉴权、消息大小限制、执行线程池** |
| `CompressorRegistry` / `DecompressorRegistry` | **压缩算法注册表（gzip 等）** |

##### 5.1.3.4 基于 Netty 的 HTTP/2 Client 创建流程

**gRPC HTTP/2 协议栈（客户端）的关键实现是 `NettyClientTransport` 和 `NettyClientHandler`，客户端初始化流程如下所示：**
（原文初始化流程图缺失）

> **HTTP/2 Client 创建完成之后，即可由客户端根据协商策略发起 HTTP/2 连接。如果连接创建成功，后续即可复用该 HTTP/2 连接，进行 RPC 调用。**

##### 5.1.3.5 HTTP/2 连接创建流程

**1、HTTP/2 在 TCP 连接之初通过协商的方式进行通信，只有协商成功，才能进行后续的业务层数据发送和接收。**

**2、HTTP/2 的版本标识分为两类：**

| 场景 | 标识 | 说明 |
|---|---|---|
| **基于 TLS 之上构建的 HTTP/2（即 HTTPS）** | **`h2`（ALPN）** | **使用字节 `0x68` 与 `0x32` 表示** |
| **直接在 TCP 之上构建的 HTTP/2（即 HTTP）** | **`h2c`** | 明文 |

> [!note] 记忆技巧
> **`0x68 0x32` = ASCII 的 `'h'` `'2'`** ⇒ 就是字符串 `"h2"`。这个"连接序言"是 HTTP/2 明文模式的招牌。

**3、HTTP/2 连接创建，分为两种：通过协商升级协议方式和直接连接方式。**

**假如不知道服务端是否支持 HTTP/2，可以先使用 HTTP/1.1 进行协商，客户端发送协商请求消息（只含消息头），报文示例如下（原文保留）：**

```
GET / HTTP/1.1
Host: 127.0.0.1
Connection: Upgrade, HTTP2-Settings
Upgrade: h2c
HTTP2-Settings: <base64url encoding of HTTP/2 SETTINGS payload>
```

**服务端接收到协商请求之后，如果不支持 HTTP/2，则直接按照 HTTP/1.1 响应返回，双方通过 HTTP/1.1 进行通信，报文示例如下（原文保留）：**

```
HTTP/1.1 200 OK
Content-Length: 28
Content-Type: text/css
body...
```

**如果服务端支持 HTTP/2，则协商成功，返回 `101` 结果码，通知客户端一起升级到 HTTP/2 进行通信，示例报文如下（原文保留）：**

```
HTTP/1.1 101 Switching Protocols
Connection: Upgrade
Upgrade: h2c
[ HTTP/2 connection...
```

**101 响应之后，服务需要发送 SETTINGS 帧作为连接序言，客户端接收到 101 响应之后，也必须发送一个序言作为回应，示例如下（原文保留）：**

```
PRI * HTTP/2.0\r\n\r\nSM\r\n\r\n
SETTINGS 帧
```

**客户端序言发送完成之后，可以不需要等待服务端的 SETTINGS 帧，而直接发送业务请求 Frame。**

**4、假如客户端和服务端已经约定使用 HTTP/2，则可以免去 101 协商和切换流程，直接发起 HTTP/2 连接，具体流程如下所示：**

| # | 要点 |
|---|---|
| ① | **TCP 连接建立之后即可发送序言，否则只能在接收到服务端 101 响应之后发送序言** |
| ② | **针对一个连接，服务端第一个要发送的帧必须是 SETTINGS 帧，连接序言所包含的 SETTINGS 帧可以为空** |
| ③ | **客户端可以在发送完序言之后发送应用帧数据，不用等待来自服务器端的序言 SETTINGS 帧** |

**5、gRPC 支持三种 Protocol Negotiator 策略（**必背**）：**

| Negotiator | 场景 | 说明 |
|---|---|---|
| **`PlaintextNegotiator`** | **明确服务端支持 HTTP/2** | **采用 HTTP 直接连接的方式与服务端建立 HTTP/2 连接，省去 101 协议切换过程** |
| **`PlaintextUpgradeNegotiator`** | **不清楚服务端是否支持 HTTP/2** | **采用 HTTP/1.1 协商模式切换升级到 HTTP/2** |
| **`TlsNegotiator`** | **在 TLS 之上构建 HTTP/2** | **协商采用 ALPN 扩展协议，以 `"h2"` 作为协议标识符** |

> [!warning] 易错点：为什么我的 gRPC 服务端收不到明文客户端的请求
> `usePlaintext()` 走 `PlaintextNegotiator`（**直接发 h2c 序言**）；
> 若服务端实际不支持 HTTP/2（例如被 HTTP/1.1 代理挡在中间），就会握手失败 —— 因为它**不做 101 降级协商**。
> 生产建议：**用 TLS（`useTransportSecurity()`）走 ALPN `h2`**，中间设备兼容性最好。

##### 5.1.3.6 负载均衡策略

**1、RPC 的负载均衡策略有两大类：**

| 类别 | 说明 |
|---|---|
| **① 服务端负载均衡** | **例如代理模式、外部负载均衡服务** |
| **② 客户端负载均衡** | **内置负载均衡策略和算法，客户端实现** |

**2、外部负载均衡模式（以代理 LB 模式为例）：**
**RPC 客户端向负载均衡代理发送请求，负载均衡代理按照指定的路由策略，将请求消息转发到后端可用的服务实例上。**
**负载均衡代理负责维护后端可用的服务列表，如果发现某个服务不可用，则将其剔除出路由表。**

> **代理 LB 模式的优点是客户端不需要实现负载均衡策略算法，也不需要维护后端的服务列表信息，不直接跟后端的服务进行通信，在做网络安全边界隔离时，非常实用。**

**3、客户端负载均衡策略：由客户端内置负载均衡能力，通过静态配置、域名解析服务（例如 DNS 服务）、订阅发布（例如 Zookeeper 服务注册中心）等方式获取 RPC 服务端地址列表，并将地址列表缓存到客户端内存中。**
**每次 RPC 调用时，根据客户端配置的负载均衡策略由负载均衡算法从缓存的服务地址列表中选择一个服务实例，发起 RPC 调用。**

**4、gRPC 默认采用客户端负载均衡策略，同时提供了扩展机制，使用者通过自定义实现 `NameResolver` 和 `LoadBalancer`，即可覆盖 gRPC 默认的负载均衡策略，实现自定义路由策略的扩展。**

**gRPC 提供的负载均衡策略实现类如下所示：**

| 实现 | 行为 |
|---|---|
| **`PickFirstBalancer`** | **无负载均衡能力，即使有多个服务端地址可用，也只选择第一个地址** |
| **`RoundRobinLoadBalancer`** | **"RoundRobin" 负载均衡策略** |

> [!warning] **本章高频坑：`PickFirstBalancer` 是默认的**
> 很多人以为 gRPC 默认轮询，实际上默认 **`pick_first`**：
> **所有请求都打到同一个后端实例** ⇒ 表现为"我起了 3 个实例，只有一个在干活"。
> 要轮询必须显式 **`ManagedChannelBuilder.defaultLoadBalancingPolicy("round_robin")`**。
>
> 现代 gRPC 推荐 xDS 或 **`grpclb`**；注意 `pick_first` 也会尝试下一个地址，但**成功后会粘住**。

> [!info] 两种 LB 对照
> | | 位置 | 优点 | 缺点 |
> |---|---|---|---|
> | **服务端（代理）LB** | Nginx / Envoy / LVS | **客户端零实现**，天然做安全边界隔离 | 多一跳延迟；代理本身是单点/瓶颈 |
> | **客户端 LB** | 客户端进程内 | **少一跳**，性能最优 | 需要各语言实现；服务列表一致性难保证 |

##### 5.1.3.7 RPC 请求消息发送流程

**1、gRPC 默认基于 Netty HTTP/2 + PB 进行 RPC 调用，请求消息发送流程如下所示：**（原文流程图缺失；完整细节见第 8 章 3.1 的 5 个步骤）

## 第 6 章 gRPC（三）：gRPC 线程模型分析

> [!warning] 原文编号异常
> 原文本章直接从 `1.3 RPC 性能三原则` 开始，**缺 1.1、1.2**，如实标注。

### 6.1 RPC 性能三原则

**1、影响 RPC 框架性能的三个核心要素如下：**

| # | 要素 | 说明 |
|---|---|---|
| ① | **I/O 模型** | **用什么样的通道将数据发送给对方，BIO、NIO 或者 AIO，IO 模型在很大程度上决定了框架的性能** |
| ② | **协议** | **采用什么样的通信协议，Rest+JSON 或者基于 TCP 的私有二进制协议，协议的选择不同，性能模型也不同，相比于公有协议，内部私有二进制协议的性能通常可以被设计的更优** |
| ③ | **线程** | **数据报如何读取？读取之后的编解码在哪个线程进行，编解码后的消息如何派发，通信线程模型的不同，对性能的影响也非常大** |

> **④ 在以上三个要素中，线程模型对性能的影响非常大。通过多线程并发编程，可以充分利用多核 CPU 的处理能力，提升系统的处理效率和并发性能。但是如果线程创建或者管理不当，频繁发生线程上下文切换或者锁竞争，反而会影响系统的性能。**

> [!note] 三原则口诀
> **用什么通道（I/O 模型）→ 说什么语言（协议）→ 谁来处理（线程模型）**。
> 三者顺序是从底层到上层，任何一环做错，整体都快不了。

### 6.2 gRPC 线程模型分析

① **gRPC 的线程模型主要包括服务端线程模型和客户端线程模型，其中服务端线程模型主要包括：**

| # | 服务端线程 |
|---|---|
| 1 | **服务端监听和客户端接入线程（HTTP/2 Acceptor）** |
| 2 | **网络 I/O 读写线程** |
| 3 | **服务接口调用线程** |

② **客户端线程模型主要包括：**

| # | 客户端线程 |
|---|---|
| 1 | **客户端连接线程（HTTP/2 Connector）** |
| 2 | **网络 I/O 读写线程** |
| 3 | **接口调用线程** |
| 4 | **响应回调通知线程** |

### 6.2.1 服务端线程模型

1. **gRPC 服务端线程模型整体上可以分为两大类：**

| 类别 | 实现基础 |
|---|---|
| **网络通信相关的线程模型** | **基于 Netty 4.1 的线程模型实现** |
| **服务接口调用线程模型** | **基于 JDK 线程池实现** |

#### 6.2.1.1 服务端线程模型概述

**1、gRPC 服务端线程模型和交互图如下所示：**（原文图缺失）
**其中，HTTP/2 服务端创建、HTTP/2 请求消息的接入和响应发送都由 Netty 负责，gRPC 消息的序列化和反序列化、以及应用服务接口的调用由 gRPC 的 `SerializingExecutor` 线程池负责。**

| 谁负责 | 内容 |
|---|---|
| **Netty** | **HTTP/2 服务端创建、请求接入、响应发送** |
| **`SerializingExecutor`（gRPC）** | **PB 序列化/反序列化、应用服务接口调用** |

#### 6.2.1.2 I/O 通信线程模型

1. **RPC 的做法是服务端监听线程和 I/O 线程分离的 Reactor 多线程模型。**
2. **如果监听到客户端连接，则创建客户端 `SocketChannel` 连接，从 `workerGroup` 中随机选择一个 `NioEventLoop` 线程，将 `SocketChannel` 注册到该线程持有的 `Selector`，然后通过调用 `EventLoopGroup` 的 `next()` 获取一个 `EventLoop`（`NioEventLoop`），用于处理网络 I/O 事件。**

**`Netty` 线程模型的核心是 `NioEventLoop`，它的职责如下（五项）：**

| # | 职责 |
|---|---|
| ① | **作为服务端 Acceptor 线程，负责处理客户端的请求接入** |
| ② | **作为 I/O 线程，监听网络读操作位，负责从 `SocketChannel` 中读取报文** |
| ③ | **作为 I/O 线程，负责向 `SocketChannel` 写入报文发送给对方，如果发生写半包，会自动注册监听写事件，用于后续继续发送半包数据，直到数据全部发送完成** |
| ④ | **作为定时任务线程，可以执行定时任务，例如链路空闲检测和发送心跳消息等** |
| ⑤ | **作为线程执行器可以执行普通的任务线程（Runnable），`NioEventLoop` 处理网络 I/O 操作** |

> **该类继承了 `Runnable` 接口可执行 task，同时实现了 `ScheduledExecutorService` 接口，这意味着它也可以执行定时任务，以及本身的 I/O 操作的功能。**

3. **`NioEventLoop` 同时支持 I/O 操作和 `Runnable` 执行的原因如下（选个例子：心跳）：**
   **避免锁竞争。例如心跳检测，往往需要周期性的执行。如果 `NioEventLoop` 不支持定时任务执行，则用户需要自己创建一个类似 `ScheduledExecutorService` 的定时任务线程池或者定时任务线程，周期性的发送心跳；**
   **发送心跳需要网络操作，就要跟 I/O 线程所持有的资源进行交互，例如 `Handler`、`ByteBuf`、`NioSocketChannel` 等，这样就会产生锁竞争，需要考虑并发安全问题。**

> [!note] **核心设计思想：串行化（Serialization）**
> **一个 Channel 只属于一个 NioEventLoop，所有该连接的操作（I/O + Handler + 定时任务）都在这一个线程上排队串行执行 ⇒ 天然无锁。**
> 这正是 Netty 相比 JDK NIO 手写代码最大的红利。

#### 6.2.1.3 服务调度线程模型

**1、gRPC 服务调度线程主要职责如下：**

| # | 职责 |
|---|---|
| ① | **请求消息的反序列化，主要包括：HTTP/2 Header 的反序列化，以及将 PB(Body) 反序列化为请求对象** |
| ② | **服务接口的调用，`method.invoke`（非反射机制）** |
| ③ | **将响应消息封装成 `WriteQueue.QueuedCommand`，写入到 Netty `Channel` 中，同时，对响应 Header 和 Body 对象做序列化** |

**2、服务端调度的核心是 `SerializingExecutor`，它同时实现了 JDK 的 `Executor` 和 `Runnable` 接口，既是一个线程池，同时也是一个 Task。**

3. （原文此处无正文，仅留序号"3、"，如实标注）

### 6.2.2 客户端线程模型

**gRPC 客户端的线程主要分为三类：**

| # | 类别 |
|---|---|
| 1 | **业务调用线程** |
| 2 | **客户端连接和 I/O 读写线程** |
| 3 | **请求消息业务处理和响应回调线程** |

#### 6.2.2.1 客户端线程模型概述

**2、客户端调用主要涉及的线程包括：**

| 线程 | 职责 |
|---|---|
| **应用线程** | **负责调用 gRPC 服务端并获取响应，其中请求消息的序列化由该线程负责** |
| **`grpc-default-executor` 线程池** | **客户端负载均衡以及 Netty Client 创建** |
| **`Netty NioEventLoop` 线程** | **HTTP/2 客户端链路创建、网络 I/O 数据的读写** |
| **`ThreadlessExecutor`（客户端专用）** | **响应消息的反序列化** |

> **响应消息的反序列化由 `SerializingExecutor` 负责，与服务端不同的是，客户端使用的是 `ThreadlessExecutor`，并非 JDK 线程池；**
> **`SerializingExecutor` 通过调用 `responseFuture` 的 `set(value)`，唤醒阻塞的应用线程，完成一次 RPC 调用。**

> [!warning] **本章最强考点：`ThreadlessExecutor` 为什么存在**
> | | 服务端 | 客户端 |
> |---|---|---|
> | 执行器 | **`SerializingExecutor`（真的有线程池，给别人跑）** | **`ThreadlessExecutor`（没有自己的线程！）** |
> | 为什么 | 服务端是被动处理，需要 Dedicated 工作线程 | **客户端本来就有业务线程在阻塞等待，直接让那个线程跑去干活就行** |
>
> **`ThreadlessExecutor` 的精髓：把任务队列交给"等待中的调用线程"来执行 ⇒ 省掉一次线程切换。**
> 这正是"同步阻塞调用"在客户端侧的极致优化：**业务线程不是纯傻等，它亲自去跑回调。**

#### 6.2.2.2 I/O 通信线程模型

**1、第 1 步，由 `grpc-default-executor` 发起客户端连接。**

① **相比于服务端，客户端只需要创建一个 `NioEventLoop`，因为它不需要独立的线程去监听客户端连接，也没必要通过一个单独的客户端线程去连接服务端。**
**Netty 是异步事件驱动的 NIO 框架，它的连接和所有 I/O 操作都是非阻塞的，因此不需要创建单独的连接线程。**

② **客户端使用的 work 线程组并非通常意义的 `EventLoopGroup`，而是一个 `EventLoop`：即 HTTP/2 客户端使用的 work 线程并非一组线程（默认线程数为 CPU 内核 * 2），而是一个 `EventLoop` 线程。**
**一个 `NioEventLoop` 线程可以同时处理多个 HTTP/2 客户端连接，它是多路复用的。**
**对于单个 HTTP/2 客户端，如果默认独占一个 work 线程组，将造成极大的资源浪费，同时也可能会导致句柄溢出（并发启动大量 HTTP/2 客户端）。**

> [!note] 客户端 vs 服务端线程数对照
> | | bossGroup | workerGroup |
> |---|---|---|
> | **服务端** | 有（Acceptor） | **线程组**（多个 NioEventLoop） |
> | **客户端** | **无**（不用接受连接） | **仅一个 `EventLoop`**（可承载多连接） |

**2、第 2 步，发起连接操作，判断连接结果。如果没有连接成功，则监听连接网络操作位 `SelectionKey.OP_CONNECT`。如果连接成功，则调用 `pipeline().fireChannelActive()` 将监听位修改为 `READ`。**
**3、第 3 步，由 `NioEventLoop` 的多路复用器轮询连接操作结果，判断连接结果，如果连接成功，重新设置监听位为 `READ`（`AbstractNioChannel` 类）。**
**第 4 步，由 `NioEventLoop` 线程负责 I/O 读写，同服务端。**

#### 6.2.2.3 客户端调用线程模型

**1、客户端调用线程交互流程如下所示：**（原文交互图缺失）

### 6.3 线程模型总结

#### 6.3.1 优点

##### 6.3.1.1 Netty 线程模型

1. **Netty 4 之后，对线程模型进行了优化，通过串行化的设计避免线程竞争：当系统在运行过程中，如果频繁的进行线程上下文切换，会带来额外的性能损耗。**
2. **多线程并发执行某个业务流程，业务开发者还需要时刻对线程安全保持警惕，哪些数据可能会被并发修改，如何保护？这不仅降低了开发效率，也会带来额外的性能损耗。**
   **为了解决上述问题，Netty 采用了串行化设计理念，从消息的读取、编码以及后续 Handler 的执行，始终都由 I/O 线程 `NioEventLoop` 负责，这就意味着整个流程不会进行线程上下文的切换，数据也不会面临被并发修改的风险。**
3. **一个 `NioEventLoop` 组聚合了一个多路复用器 `Selector`，因此可以处理成百上千的客户端连接。**
   **Netty 的处理策略是每当有一个新的客户端接入，则从 `NioEventLoop` 线程组中顺序获取一个可用的 `NioEventLoop`，当到达数组上限之后，重新返回到 0，通过这种方式，可以基本保证各个 `NioEventLoop` 的负载均衡。**
   **一个客户端连接只注册到一个 `NioEventLoop` 上，这样就避免了多个 I/O 线程去并发操作它。**
4. **Netty 通过串行化设计理念降低了用户的开发难度，提升了处理性能。利用线程组实现了多个串行化线程水平并行执行，线程之间并没有交集，这样既可以充分利用多核提升并行处理能力，同时避免了线程上下文的切换和并发保护带来的额外性能损耗。**
5. **Netty 4 修改了 Netty 3 的线程模型（**重要差异，必背**）：**
   - **Netty 3：`upstream` 在 I/O 线程里执行，`downstream` 在业务线程里执行。**
     当 Netty 从网络读取一个数据报投递给业务 handler 的时候，handler 是在 I/O 线程里执行；
     而当我们在业务线程中调用 `write` 和 `writeAndFlush` 向网络发送消息的时候，handler 是在业务线程里执行，直到最后一个 Header handler 将消息写入到发送队列中，业务线程才返回。
   - **Netty 4：`inbound`（对应 Netty 3 的 `upstream`）和 `outbound`（对应 Netty 3 的 `downstream`）都在 `NioEventLoop`（I/O 线程）中执行。**
     当我们在业务线程里通过 `ChannelHandlerContext.write` 发送消息的时候，Netty 4 在将消息发送事件调度到 `ChannelPipeline` 的时候，**首先将待发送的消息封装成一个 Task，然后放到 `NioEventLoop` 的任务队列中，由 `NioEventLoop` 线程异步执行**。
     后续所有 handler 的调度和执行，包括消息的发送、I/O 事件的通知，都由 `NioEventLoop` 线程负责处理。

> [!info] Netty 3 vs Netty 4 一句话对照
> | | inbound | outbound |
> |---|---|---|
> | **Netty 3** | I/O 线程 | **业务线程**（写也要动可实现线程安全，累） |
> | **Netty 4** | I/O 线程 | **I/O 线程**（写成 Task 投递，全自动串行化） |

##### 6.3.1.2 gRPC 线程模型

1. **消息的序列化和反序列化均由 gRPC 线程负责，而没有在 Netty 的 Handler 中做 CodeC，原因如下：**
   **Netty 4 优化了线程模型，所有业务 Handler 都由 Netty 的 I/O 线程负责，通过串行化的方式消除锁竞争；**
   **但如果大量的 Handler 都在 Netty I/O 线程中执行，一旦某些 Handler 执行比较耗时，则可能会反向影响 I/O 操作的执行。**
   **像序列化和反序列化操作，都是 CPU 密集型操作，更适合在业务应用线程池中执行，提升并发处理能力。**
   **因此，gRPC 并没有在 I/O 线程中做消息的序列化和反序列化。**

> [!note] **核心权衡（面试高频）**
> **为什么 gRPC 不让 Netty 的 pipeline 做 PB 编解码？**
> 答：**PB 编解码是 CPU 密集型**，放在唯一的 I/O 线程上会拖慢**该 EventLoop 上的所有连接**（串行化 ⇒ 一个慢，全队等）。
> 把它挪到应用线程池 ⇒ 编解码可以并行，I/O 线程只管收发字节 ⇒ **延迟可预测**。
> 代价：**线程切换**（这又回到 4.3.3 提到的"多次切换导致性能下降"的缺点）。

#### 6.3.2 改进点思考

##### 6.3.2.1 时间可控的接口调用直接在 I/O 线程上处理

1. **gRPC 采用的是网络 I/O 线程和业务调用线程分离的策略，大部分场景下该策略是最优的。**
   **但是，对于那些接口逻辑非常简单，执行时间很短，不需要与外部网元交互、访问数据库和磁盘，也不需要等待其它资源的，则建议接口调用直接在 Netty I/O 线程中执行，不需要再投递到后端的服务线程池。**
   **避免线程上下文切换，同时也消除了线程并发问题。**

> [!note] 这就是经典的「**是否 Push 到业务线程池**」决策：
> - **轻量、无阻塞** ⇒ 在 I/O 线程直跑（快、无切换、无锁）
> - **重量、有阻塞（DB/RPC/文件）** ⇒ 必须丢到业务线程池（否则 I/O 线程被拖死）
>
> 这条原则同样适用于 **Netty + 业务 Handler**、**Reactor/Netty-based 网关**的设计。
## 第 7 章 gRPC（四）：gRPC 服务调用原理

> [!abstract] 全章主线
> 讲清三件事：**三种服务调用方式（同步/并行/异步）→ 关于异步的三个理解误区 → gRPC 自己的三类调用形态（Blocking / Future / Streaming）**。

### 7.1 常用的服务调用方式

| # | 方式 | 说明 |
|---|---|---|
| ① | **同步服务调用** | **最常用的服务调用方式，开发比较简单，比较符合编程人员的习惯，代码相对容易维护些** |
| ② | **并行服务调用** | **对于无上下文依赖的多个服务，可以一次并行发起多个调用，这样可以有效降低服务调用的时延** |
| ③ | **异步服务调用** | **客户端发起服务调用之后，不同步等待响应，而是注册监听器或者回调函数，待接收到响应之后发起异步回调，驱动业务流程继续执行，比较常用的有 Reactive 响应式编程和 JDK 的 Future-Listener 回调机制** |

### 7.1.1 同步服务调用

1. **同步服务调用是最常用的一种服务调用方式，它的工作原理和使用都非常简单，RPC/微服务框架默认都支持该调用形式。**
2. **同步服务调用的工作原理如下：客户端发起 RPC 调用，将请求消息路由到 I/O 线程，无论 I/O 线程是同步还是异步发送消息，发起调用的业务线程都会同步阻塞，等待服务端的应答，由 I/O 线程唤醒同步等待的业务线程，获取应答，然后业务流程继续执行。**
3. **同步服务调用会阻塞调用方的业务线程，为了防止服务端长时间不返回应答消息导致客户端用户线程被挂死，业务线程等待的时候需要设置超时时间。**
   **超时时间的取值需要综合考虑业务端到端的时延控制目标，以及自身的可靠性，超时时间不宜设置过大或者过小，通常在几百毫秒到几秒之间。**

> [!note] 超时设置的经验值
> 原文给出：**通常在几百毫秒到几秒之间**。
> 实操：按 **下游 P99 × 1.5** 或按"全链路时延预算倒推分级"（网关 > 聚合 > 基础服务逐级收紧），并且 **gRPC 侧配 deadline + 业务侧配降级**。

### 7.1.2 并行服务调用

1. **在一些时延敏感型的业务场景中，需要采用并行服务调用来降低时延，比较典型的场景如下：**
   - ① **多个服务之间逻辑上不存在上下文依赖关系，执行先后顺序没有严格的要求，逻辑上可以被并行执行；**
   - ② **长流程业务，调用多个服务，对时延比较敏感，其中有部分服务逻辑上无上下文关联，可以被并行调用。**

2. **并行服务调用的主要目标有两个：** ① **降低业务 E2E 时延**；② **提升整个系统的吞吐量**。

3. **采用并行服务调用的伪代码示例（原文保留）：**

```java
ParallelFuture future = ParallelService.invoke(serviceName [], methodName[], args []);
List<Object> results = future.get(timeout);  // 同步阻塞式获取批量服务调用的响应列表
```

4. **采用并行服务调用之后，它的总耗时为并行服务调用中耗时最大的服务的执行时间。**

5. **并行服务调用的一种实现策略：通过批量服务调用 + Future 机制，可以实现并行服务调用，由于在调用过程中没有创建新的线程，用户就不需要担心依赖线程上下文的功能发生异常。**

> [!note] 收益公式（一句话）
> **串行总时延 = ΣTᵢ；并行总时延 = max(Tᵢ)。** 这就是" E2E 时延大幅下降"的来源。
> 原文第 5 点强调"**没有创建新线程**" ⇒ **线程本地变量（ThreadLocal / TraceId / 事务上下文）不会因为线程切换丢失**。

### 7.1.3 异步服务调用

1. **JDK 原生的 `Future` 主要用于异步操作，它代表了异步操作的执行结果，用户可以通过调用它的 `get` 方法获取结果。如果当前操作没有执行完，`get` 操作将阻塞调用线程。**
2. **在实际项目中，往往会扩展 JDK 的 `Future`，提供 Future-Listener 机制，它支持主动获取和被动异步回调通知两种模式，适用于不同的业务场景。**
3. **异步服务调用相比于同步服务调用有两个优点：**
   - ① **化串行为并行，提升服务调用效率，减少业务线程阻塞时间；**
   - ② **化同步为异步，避免业务线程阻塞。**

> [!info] 主动获取 vs 被动回调
> | 模式 | API 风格 | 何时可用 |
> |---|---|---|
> | **主动获取** | `future.get()`（可带超时） | 后面某个点必须要结果 |
> | **被动回调** | `Futures.addCallback(future, callback, executor)` | 有结果再触发，业务线程完全不阻塞 |
> gRPC 的实现是 **`ListenableFuture`（Guava 风格）**，对应的 stub 是 **`xxxFutureStub`**。

### 7.2 服务调用的一些误区和典型问题

1. **对于服务调用方式的理解，容易出现各种误区，例如把 I/O 异步与服务调用的异步混淆起来，认为异步服务调用一定性能更高等。**
2. **对于内部的 RPC 调用，使用 HTTP/1.0/1.1 协议代替 TCP 私有协议，可能会带来一些潜在的性能风险，需要在开放性、标准性以及性能成本上综合考虑，谨慎选择。**

#### 7.2.1 理解误区

##### 7.2.1.1 误区一：I/O 异步服务就是异步

1. **通信框架基于 NIO 实现，并不意味着服务框架就支持异步服务调用了，两者本质上不是同一个层面的事情。在 RPC/微服务框架中，引入 NIO 带来的好处是显而易见的：**
   - **所有的 I/O 操作都是非阻塞的，避免有限的 I/O 线程因为网络、对方处理慢等原因被阻塞；**
   - **多路复用的 Reactor 线程模型：基于 Linux 的 epoll 和 Selector，一个 I/O 线程可以并行处理成百上千条链路，解决了传统同步 I/O 通信线程膨胀的问题。**

2. **NIO 只解决了通信层面的异步问题，跟服务调用的异步没有必然关系，也就是说，即便采用传统的 BIO 通信，依然可以实现异步服务调用，只不过通信效率和可靠性比较差而已。**

3. **对异步服务调用和通信框架的关系进行说明：**
   **用户发起远程服务调用之后，经历层层业务逻辑处理、消息编码，最终序列化后的消息会被放入到通信框架的消息队列中。**
   **业务线程可以选择同步等待、也可以选择直接返回。通过消息队列的方式实现业务层和通信层的分离是比较成熟、典型的做法，目前主流的 RPC 框架或者 Web 服务器很少直接使用业务线程进行网络读写。**

   > **通过上图可以看出，采用 NIO 还是 BIO 对上层的业务是不可见的，双方的汇聚点就是消息队列，在 Java 实现中它通常就是个 `Queue`。**
   > **业务线程将消息放入到发送队列中，可以选择主动等待或者立即返回，跟通信框架是否是 NIO 没有任何关系。**
   > **因此不能认为 I/O 异步就代表服务调用也是异步的。**

```mermaid
flowchart LR
  B[业务线程] -->|put| Q[发送队列 Queue]
  Q -->|NIO 或 BIO 均可| IO[通信框架 I/O 线程]
  B -.->|选择① 同步等待| W[等结果]
  B -.->|选择② 立即返回| R[回调/Future]
```

> [!warning] **本章第一考点（必背）**
> **"传输层是否 NIO" 与 "上层是否异步调用" 是两个正交的概念。**
> - NIO/BIO ⇒ 决定**一个 I/O 线程能扛多少连接**（通信层）；
> - 同步/异步 ⇒ 决定**业务线程要不要等**（应用层）。
> **BIO 也能做异步服务调用**（用 Future-Listener）；**NIO 上跑的服务也完全可以只提供同步 API**。

##### 7.2.1.2 误区二：服务调用天生就是同步的

1. **RPC/微服务框架的一个目标就是让用户像调用本地方法一样调用远程服务，而不需要关心服务提供者部署在哪里，以及部署形态（透明化调用）。**
   **由于本地方法通常都是同步调用，所以服务调用也应该是同步的。**

2. **从服务调用形式上看，主要包含 3 种：**

| 形式 | 说明 | 例子 |
|---|---|---|
| **one way 方式** | **只有请求，没有应答** | **通知消息** |
| **请求-响应方式** | **一请求一应答，这种方式比较常用** | 普通查询 |
| **请求-响应-异步通知方式** | **客户端发送请求之后，服务端接收到就立即返回应答，类似 TCP 的 ACK。业务接口层面的响应通过异步通知的方式告知请求方** | **电商类的支付接口、充值缴费接口** |

**请求-响应-异步通知方式流程：通过流程设计，将执行时间可能较长的服务接口从流程上设计成异步。**
**通常在服务调用时请求方携带回调的通知地址，服务端接收到请求之后立即返回应答，表示该请求已经被接收处理。**
**当服务调用真正完成之后，再通过回调地址反向调用服务消费端，将响应通知异步返回。**
**通过接口层的异步，来实现整个服务调用流程的异步，降低了异步调用的开发难度。**

3. **One way 方式的服务调用由于不需要返回应答，因此也很容易被设计成异步的：消费者发起远程服务调用之后，立即返回，不需要同步阻塞等待应答。**

4. **对于请求-响应方式，一般的观点都认为消费者必须要等待服务端响应，拿到结果之后才能返回，否则结果从哪里取？从逻辑上看，上述观点没有问题。但实际上，同步阻塞等待应答并非是唯一的技术选择，我们也可以利用 Java 的 Future-Listener 机制来实现异步服务调用。**
   **从业务角度看，它的效果与同步等待等价，但是从技术层面看，却是个很大的进步，它可以保证业务线程在不同步阻塞的情况下实现同步等待的效果，服务执行效率更高。**

> **即接口层面请求-响应式定义与具体的技术实现无关，选择同步还是异步服务调用，取决于技术实现。当然，异步通知类接口，从技术实现上做异步更容易些。**

> [!note] **核心结论（这句话是本节灵魂）**
> **"接口契约是请求-响应" ≠ "技术实现必须阻塞等待"。**
> 请求-响应描述的是**语义**（你问了，我会答）；同步/异步描述的是**线程怎么用**。二者无关。

##### 7.2.1.3 误区三：异步服务调用性能更高

1. **对于 I/O 密集型，资源不是瓶颈，大部分时间都在同步等应答的场景，异步服务调用会带来巨大的吞吐量提升，资源使用率也可以提高，更加充分的利用硬件资源提升性能。**
2. **另外，对于时延不稳定的接口，例如依赖第三方服务的响应速度、数据库操作类等，通常异步服务调用也会带来性能提升。**
3. **但是，如果接口调用时延本身都非常小（例如毫秒级），内存计算型，不依赖第三方服务，内部也没有 I/O 操作，则异步服务调用并不会提升性能。能否提升性能，主要取决于业务的应用场景。**

> [!warning] **误区三的反例要会背**
> | 场景 | 异步收益 |
> |---|---|
> | **I/O 密集型**（等 DB/第三方/网络） | **巨大**（吞吐量提升） |
> | **时延不稳定**的接口 | **有提升** |
> | **毫秒级、纯内存计算、无 I/O** | **不提升**（甚至因回调编排更慢） |
>
> **异步的价值在于"别让线程傻等"，而不是"异步本身就快"。**

#### 7.2.2 Restful API 的潜在性能风险

**1、使用 Restful API 可以带来很多收益：**

| # | 收益 |
|---|---|
| ① | **API 接口更加规范和标准，可以通过 Swagger API 规范来描述服务接口，并生成客户端和服务端代码** |
| ② | **Restful API 可读性更好，也更容易维护** |
| ③ | **服务提供者和消费者基于 API 契约，双方可以解耦，不需要在客户端引入 SDK 和类库的直接依赖，未来的独立升级也更方便** |
| ④ | **内外可以使用同一套 API，非常容易开放给外部或者合作伙伴使用，而不是对内和对外维护两套不同协议的 API** |

**2、对外开放的 API 使用 Restful 是通用的做法，但是在系统内部，例如商品中心和订单中心，RPC 调用使用 Restful 风格的 API 作为微服务的 API，却可能存在性能风险。**

> [!note] 关键结论：**对外 Restful，对内 RPC**。这是最常见的落地形态（BFF/Gateway 对内 RPC、对外 REST）。

##### 7.2.2.1 HTTP 1.X 的性能问题

**1、如果 HTTP 服务器采用同步阻塞 I/O，例如 Tomcat 5.5 之前的 BIO 模型，就会存在如下几个问题：**

| 问题 | 具体表现 |
|---|---|
| **性能问题** | **一连接一线程模型导致服务端的并发接入数和系统吞吐量受到极大限制** |
| **可靠性问题** | **由于 I/O 操作采用同步阻塞模式，当网络拥塞或者通信对端处理缓慢会导致 I/O 线程被挂住，阻塞时间无法预测** |
| **可维护性问题** | **I/O 线程数无法有效控制、资源无法有效共享（多线程并发问题），系统可维护性差** |

> **显然，如果采用的 Restful API 底层使用的 HTTP 协议栈是同步阻塞 I/O，则服务端的处理性能将大打折扣。**

##### 7.2.2.2 异步非阻塞 I/O 的 HTTP 协议栈

**1、如果 HTTP 协议栈采用了异步非阻塞 I/O 模型（例如 Netty、Servlet 3.X 版本），则可以解决同步阻塞 I/O 的问题，带来如下收益：**
- **同一个 I/O 线程可以并行处理多个客户端链接，有效降低了 I/O 线程数量，提升了资源调度利用率；**
- **读写操作都是非阻塞的，不会因为对端处理慢、网络时延大等导致的 I/O 线程被阻塞。**

**2、相比于 TCP 类协议，例如 Thrift，采用了非阻塞 I/O 的 HTTP/1.X 协议仍然存在性能问题，原因如下所示：**
> **由于 HTTP 协议是无状态的，客户端发送请求之后，必须等待接收到服务端响应之后，才能继续发送请求（非 websocket、pipeline 等模式）。**

**3、在某一个时刻，链路上只存在单向的消息流，实际上把 TCP 的双工变成了单工模式。**
**如果服务端响应耗时较大，则单个 HTTP 链路的通信性能严重下降，只能通过不断的新建连接来提升 I/O 性能，导致句柄数的增加、I/O 线程的负载加重等。**

**4、除了无状态导致的链路传输性能差之外，HTTP/1.X 还存在如下几个影响性能的问题：**

| # | 问题 |
|---|---|
| ① | **HTTP 客户端超时之后，由于协议是无状态的，客户端无法对请求和响应进行关联，只能关闭链路重连，反复的建链会增加成本开销和时延**（如果客户端选择不关闭链路，继续发送新的请求，服务端可能会把上一条客户端认为超时的响应返回回去，也可能按照 HTTP 协议规范直接关闭链路，无论哪种处理，都会导致链路被关闭）。**如果采用传统的 RPC 私有协议，请求和响应可以通过消息 ID 或者会话 ID 做关联，某条消息的超时并不需要关闭链路，只需要丢弃该消息重发即可** |
| ② | **HTTP 本身包含文本类型的协议消息头，占用一些字节，另外，采用 JSON 类文本的序列化方式，报文相比于传统的私有 RPC 协议也大很多，降低了传输性能** |
| ③ | **服务端无法主动推送响应** |

**5、如果业务对性能和资源成本要求非常苛刻，在选择使用基于 HTTP/1.X 的 Restful API 代替私有 RPC API（通常是基于 TCP 的二进制私有协议）时就要三思。**

> [!warning] **本章核心考点：HTTP/1.X 为什么不适合做内部 RPC**
> | 问题 | 本质 |
> |---|---|
> | **请求-响应串行** | **把 TCP 全双工降成单工** |
> | **无 ID 关联** | **超时只能断链重连**（私有协议可用 msgId 丢弃重发） |
> | **文本 header + JSON body** | **报文大** |
> | **无法服务端推送** | 做不了流式/推送 |
>
> **这四条正好是 HTTP/2（多路复用 + Stream ID + HPACK 压缩 + 服务端推送）逐条解决的** —— 这就是 gRPC 选 HTTP/2 的直接理由。

##### 7.2.2.3 推荐解决方案

> **如果选择 Restful API 作为内部 RPC 或者微服务的接口协议，则建议使用 HTTP/2.0 协议来承载，它的优点如下：支持双向流、消息头压缩、单 TCP 的多路复用、服务端推送等特性。**
> **可以有效解决传统 HTTP/1.X 协议遇到的问题，效果与 RPC 的 TCP 私有协议接近。**

### 7.3 gRPC 服务调用

> **gRPC 的通信协议基于标准的 HTTP/2 设计，主要提供了两种 RPC 调用方式：**
> **① 普通 RPC 调用方式，即请求-响应模式。**
> **② 基于 HTTP/2.0 的 streaming 调用方式。**

#### 7.3.1 普通 RPC 调用

**普通的 RPC 调用提供了三种实现方式：**

| # | 方式 | 实现类 |
|---|---|---|
| ① | **同步阻塞式服务调用** | **`xxxBlockingStub`（基于 proto 定义生成）** |
| ② | **异步非阻塞调用，基于 Future-Listener 机制** | **`xxxFutureStub`** |
| ③ | **异步非阻塞调用，基于 Reactive 的响应式编程模式** | **`xxxStub`** |

##### 7.3.1.1 同步阻塞式 RPC 调用

**创建 `GreeterBlockingStub`，然后调用它的 `sayHello`，此时会阻塞调用方线程（例如 main 函数），直到收到服务端响应之后，业务代码继续执行，打印响应日志。**

```java
HelloReply reply = blockingStub.sayHello(HelloRequest.newBuilder().setName(name).build());
// 线程在这里阻塞；拿到 reply 才继续
```

##### 7.3.1.2 基于 Future 的异步 RPC 调用

（原文代码缺失；要点：`ListenableFuture<HelloReply> f = futureStub.sayHello(req);` 然后用 `f.get()` 或 `Futures.addCallback(...)`）

##### 7.3.1.3 Reactive 风格异步 RPC 调用

**构造响应 `StreamObserver`，通过响应式编程，处理正常和异常回调，接口定义如下：**

```java
// ⚠️ 补写
public interface StreamObserver<V> {
    void onNext(V value);        // 收到一个响应（流式可多次）
    void onError(Throwable t);   // 出错
    void onCompleted();          // 流结束
}

stub.sayHello(req, new StreamObserver<HelloReply>() {
    @Override public void onNext(HelloReply value) { /* 处理每一个响应 */ }
    @Override public void onError(Throwable t) { /* 异常处理 */ }
    @Override public void onCompleted() { /* 全部完成 */ }
});
```

> **Reactive 风格的异步调用，相比于 Future 模式，没有任何同步阻塞点，无论是业务线程还是 gRPC 框架的线程都不会同步等待。**

> [!note] 三种 Stub 对照（汇总表）
> | Stub | 阻塞点 | 适用场景 |
> |---|---|---|
> | **`xxxBlockingStub`** | **有**（业务线程阻塞） | 简单脚本/同步业务流 |
> | **`xxxFutureStub`** | **可选**（`get()` 时才阻塞） | 需要并行发起多个调用后统一收结果 |
> | **`xxxStub`（StreamObserver）** | **无** | **流式、事件驱动**；也是 streaming 唯一可选形态 |

#### 7.3.2 Streaming 模式服务调用

**基于 HTTP/2.0，gRPC 提供了三种 streaming 模式：**

| # | 模式 | 方向 |
|---|---|---|
| ① | **服务端 streaming** | 1 请求 → **N 响应** |
| ② | **客户端 streaming** | **N 请求** → 1 响应 |
| ③ | **服务端和客户端双向 streaming** | **N 请求 ↔ N/M 响应** |

##### 7.3.2.1 服务端 streaming

**1、服务端 streaming 模式指客户端 1 个请求，服务端返回 N 个响应，每个响应可以单独的返回。**
**2、适用的场景主要是客户端发送单个请求，但是服务端可能返回的是一个响应列表，服务端不想等到所有的响应列表都组装完成才返回应答给客户端，而是处理完成一个就返回一个响应，直到服务端关闭 stream，通知客户端响应全部发送完成。**

**3、在实际业务中，应用场景还是比较多的，最典型的如 SP 短信群发功能。**

- **如果不使用 streaming 模式**，则原群发流程（等待所有下发完成才统一返回）；
- **采用 gRPC 服务端 streaming 模式之后，流程优化如下：**

> **不同用户之间的短信下发和通知是独立的，不需要互相等待。采用 streaming 模式之后，单个用户的体验会更好。**

> **服务端 streaming 模式的本质就是：如果响应是个列表，列表中的单个响应比较独立，有些耗时长，有些耗时短，为了防止快的等慢的，可以处理完一个就返回一个，不需要等所有的都处理完才统一返回响应。**
> **可以有效避免客户端要么在等待、要么需要批量处理响应、资源使用不均的问题，也可以压缩单个响应的时延，端到端提升用户的体验（时延敏感型业务）。**

```
普通模式：   [算1][算2][算3][算4][算5] ──────── 一次性返回 ────────▶
                                    ↑ 第1个结果要等第5个算完
streaming：  [算1]▶ [算2]▶ [算3]▶ [算4]▶ [算5]▶  （逐个返回）
```

##### 7.3.2.2 客户端 streaming

**1、客户端发送多个请求，服务端返回一个响应，多用于汇聚和汇总计算场景。**

典型场景：大文件分片上传、批量上报汇聚、流式语音识别（边说边传，最后给一个完整结果）。

##### 7.3.2.3 双向 streaming

**1、客户端发送 N 个请求，服务端返回 N 个或者 M 个响应，利用该特性，可以充分利用 HTTP/2.0 的多路复用功能。**
**在某个时刻，HTTP/2.0 链路上可以既有请求也有响应，实现了全双工通信（对比单行道和双向车道）。**

> [!note] 一句话理解请求/响应与 HTTP/2 Stream 的关系
> **一个 gRPC 调用 = 一条 HTTP/2 Stream**。
> 单向 streaming 只是在这条 Stream 上多发了几个 `DATA` 帧；**双向 streaming 则要求客户端和服务端各自独立地读写同一个 Stream**，这才是真正的全双工。

#### 7.3.3 总结

> **gRPC 服务调用支持同步和异步方式，同时也支持普通的 RPC 和 streaming 模式，可以最大程度满足业务的需求。**
> **对于 streaming 模式，可以充分利用 HTTP/2.0 协议的多路复用功能，实现在一条 HTTP 链路上并行双向传输数据，有效的解决了 HTTP/1.X 的数据单向传输问题。**
> **在大幅减少 HTTP 连接的情况下，充分利用单条链路的性能，可以媲美传统的 RPC 私有长连接协议：更少的链路、更高的性能。**

> [!question] 自测
> Q：什么时候该用服务端 streaming？
> A：**响应是列表、各项互相独立、计算耗时差异大、且调用方对时延敏感** ⇒ 处理完一个发一个，避免"快的等慢的"。

## 第 8 章 gRPC（六）：gRPC 序列化机制

> [!abstract] 全章主线
> 对比四种序列化方案（**Java 原生 / Thrift / MessagePack / Protobuf**）→ 深入 Protobuf 的 IDL 与 API → 剖析 gRPC 里一次调用的四次（反）序列化。

### 8.1 常用的序列化框架

> **当进行远程跨进程服务调用时，需要把被传输的数据结构/对象序列化为字节数组或者 `ByteBuffer`。**
> **而当远程服务读取到 `ByteBuffer` 对象或者字节数组时，需要将其反序列化为原始的数据结构/对象。**
> **利用序列化框架可以实现上述转换工作。**

#### 8.1.1 Java 默认的序列化机制

1. **Java 序列化从 JDK 1.1 版本就已经提供，它不需要添加额外的类库，只需实现 `java.io.Serializable` 并生成序列 ID 即可。**

2. **Java 序列化的缺点：**

| 缺点 | 说明 |
|---|---|
| **缺点 1：无法跨语言（最致命）** | **对于跨进程的服务调用，服务提供者可能会使用 C++ 或者其他语言开发，当我们需要和异构语言进程交互时，Java 序列化就难以胜任。由于 Java 序列化技术是 Java 语言内部的私有协议，其它语言并不支持。事实上，目前几乎所有流行的 Java RPC 通信框架，都没有使用 Java 序列化作为编解码框架，原因就在于它无法跨语言** |
| **缺点 2：效能较低** | **主要体现在：序列化之后的字节数组体积较大，性能较低** |

> **在同等情况下，编码后的字节数组越大，存储的时候就越占空间，存储的硬件成本就越高，并且在网络传输时更占带宽，导致系统的吞吐量降低。**
> **Java 序列化后的码流偏大也一直被业界所诟病，导致它的应用范围受到了很大限制。**

> [!warning] 附加风险（原文未提，但务必一起记）
> Java 原生反序列化**存在严重安全漏洞**（ gadget chain RCE），是历年 Java 安全问题的重灾区；且 **`serialVersionUID` 不匹配会直接 `InvalidClassException`**，跨版本兼容差。
> ⇒ **RPC 场景永远不要使用 Java 原生序列化。**

#### 8.1.2 Thrift 序列化框架

1. **Thrift 可以支持多种程序语言，如 C++、Cocoa、Erlang、Haskell、Java、Ocami（应为 Ocaml，原文笔误）、Perl、PHP、Python、Ruby 和 Smalltalk。**
2. **它支持数据（对象）序列化和多种类型的 RPC 服务。**
   **Thrift 适用于静态的数据交换，需要先确定好它的数据结构，当数据结构发生变化时，必须重新编辑 IDL 文件，生成代码和编译，这一点跟其他 IDL 工具相比可以视为是 Thrift 的弱项。**
3. **Thrift 适用于搭建大型数据交换及存储的通用工具，对于大型系统中的内部数据传输，相对于 JSON 和 XML 在性能和传输大小上都有明显的优势。**

4. **Thrift 主要由 5 部分组成：**

| # | 组件 | 作用 |
|---|---|---|
| ① | **语言系统以及 IDL 编译器** | **负责由用户给定的 IDL 文件生成相应语言的接口代码** |
| ② | **`TProtocol`** | **RPC 的协议层，可以选择多种不同的对象序列化方式，如 JSON 和 Binary** |
| ③ | **`TTransport`** | **RPC 的传输层，同样可以选择不同的传输层实现，如 socket、NIO、MemoryBuffer 等** |
| ④ | **`TProcessor`** | **作为协议层和用户提供的服务实现之间的纽带，负责调用服务实现的接口** |
| ⑤ | **`TServer`** | **聚合 `TProtocol`、`TTransport` 和 `TProcessor` 等对象** |

5. **编解码框架，与之对应的就是 `TProtocol`。**
   **由于 Thrift 的 RPC 服务调用和编解码框架绑定在一起，所以，通常我们使用 Thrift 的时候会采取 RPC 框架的方式。**
   **但是，它的 `TProtocol` 编解码框架还是可以以类库的方式独立使用的。**

6. **Thrift 通过 IDL 描述接口和数据结构定义，它支持 8 种 Java 基本类型、Map、Set 和 List，支持可选和必选定义，功能非常强大。**
   **因为可以定义数据结构中字段的顺序，所以它也可以支持协议的前向兼容。**

7. **Thrift 支持三种比较典型的编解码方式：**

| # | 编解码方式 |
|---|---|
| ① | **通用的二进制编解码** |
| ② | **压缩二进制编解码** |
| ③ | **优化的可选字段压缩编解码** |

> **由于支持二进制压缩编解码，Thrift 的编解码性能表现也相当优异，远远超过 Java 序列化和 RMI 等。**

> [!note] 与第 2 章的呼应
> 第一篇的 Thrift 章节讲的是"Transport/Protocol/Processor/Server 四层"，这里补了**第五部分：IDL 编译器**。
> **完整五层：IDL 编译器 → TProtocol → TTransport → TProcessor → TServer。**

#### 8.1.3 MessagePack 序列化框架

1. **MessagePack 是一个高效的二进制序列化框架，它像 JSON 一样支持不同语言间的数据交换，但是它的性能更快，序列化之后的码流也更小。**
2. **MessagePack 提供了对多语言的支持，官方支持的语言如下：Java、Python、Ruby、Haskell、C#、OCaml、Lua、Go、C、C++ 等。**
3. **MessagePack 的 Java API 非常简单，如果使用 MessagePack 进行开发，只需要导入 MessagePack maven 依赖**（原文依赖坐标缺失）。

> [!note] MessagePack vs Protobuf 的关键差异
> | | MessagePack | Protobuf |
> |---|---|---|
> | 是否需要 schema | **不需要**（自描述，像"二进制 JSON"） | **需要 `.proto`** |
> | 兼容性演进 | 靠约定 | **靠 field number 天然前后向兼容** |
> | 体积 | 小 | **更小**（无字段名） |
>
> ⇒ **需要严格契约演进 ⇒ Protobuf；需要灵活、临时数据结构 ⇒ MessagePack。**

#### 8.1.4 Protocol Buffers 序列化框架

1. **当前最新的为 Protocol Buffers v3 版本，它具有如下特点：**

| # | 特点 |
|---|---|
| 1 | **在谷歌内部长期使用，产品成熟度高** |
| 2 | **跨语言、支持多种语言，包括 C++、Java 和 Python** |
| 3 | **编码后的消息更小，更加有利于存储和传输** |
| 4 | **编解码的性能非常高** |
| 5 | **支持不同协议版本的前向兼容** |
| 6 | **支持定义可选和必选字段** |

### 8.2 Protocol Buffers 介绍

> **区别于 Thrift，Protocol Buffers 是一个可独立使用的序列化框架，它并不与 gRPC 框架绑定，任何需要支持多语言的 RPC 框架都可以选择使用 Protocol Buffers 作为序列化框架。**

**Protocol Buffers 的使用主要包括（三步）：**

| # | 步骤 |
|---|---|
| 1 | **IDL 文件定义（`*.proto`），包含数据结构定义，以及可选的服务接口定义（gRPC）** |
| 2 | **各种语言的代码生成（含数据结构定义、以及序列化和反序列化接口）** |
| 3 | **使用 Protocol Buffers 的 API 进行序列化和反序列化** |

> [!note] **关键结论（本章核心分工）**
> **Thrift = 序列化 + RPC 绑定；Protobuf = 纯序列化，可与任意 RPC/传输组合。**
> 这就是 gRPC 能"选 PB"而 Thrift 必须"整买"的原因。

#### 8.2.1 支持的数据结构

**Protocol Buffers 提供了对主流语言的常用数据结构的支持，考虑到跨语言特性，因此对于特定语言的特定数据结构并不提供支持，比较典型的如 Java 的 `Exception` 对象。**

##### 8.2.1.2 复杂数据类型

**1、通过 `repeated` 关键字，标识该字段可以重复任意次数，等价于数组。**
**Protocol Buffers 支持枚举类型。**（原文示例缺失）

```protobuf
// ⚠️ 补写
repeated string tags = 1;
enum Status { UNKNOWN = 0; OK = 1; FAILED = 2; }   // ⚠️ proto3 枚举第一个值必须是 0
```

**2、proto3 支持 map 类型的数据结构。**
**对于 map 数据类型的约束如下：**

| # | 约束 |
|---|---|
| ① | **键、值类型可以是内置的基本类型，也可以是自定义 message 类型** |
| ② | **不要依赖键值的迭代顺序** |
| ③ | **不支持 `repeated` 关键字** |
| ④ | **如果在解析序列化文件的时候出现多个 Key 的情况，那么将会使用最后一个；如果在解析文本文件的时候出现多个 key，那么将会报错** |

```protobuf
map<string, int32> counters = 1;
```

> [!warning] map 的三个坑
> 1. **不能 `repeated`**（`repeated map` 非法，请用 `repeated Msg` 带 k/v 字段代替）。
> 2. **迭代顺序不确定** ⇒ 不能再依赖"输出顺序稳定"做幂等/签名。
> 3. **二进制解析遇到重复 key 取最后一个，文本解析直接报错** ⇒ 行为不一致。

**3、如果类型不确定，类似 Java 中的泛型，可以使用 proto3 中的 `Any` 来表示任何类型的数据。**

```protobuf
import "google/protobuf/any.proto";
google.protobuf.Any detail = 1;
```

#### 8.2.2 IDL 文件定义

**1、按照 Protocol Buffers 的语法在 proto 文件中定义 RPC 请求和响应的数据结构。**
**2、其中 `syntax proto3` 表示使用 v3 版本的 Protocol Buffers，v3 和 v2 版本语法上有较多的变更，使用的时候需要特别注意。**
**`java_package` 表示生成代码的存放路径（包路径）。**
**3、通过 `message` 关键字来定义数据结构，数据结构的语法为：**

> **数据类型 字段名称 = Tag（field 的唯一标识符，在一个 message 层次中是 unique 的。嵌套 message 可以重新开始。用来标识这些 fields 的二进制编码方式，序列化以及解析的时候会用到）。**

```protobuf
// ⚠️ 补写：标注 tag 的三条性质
message User {
    string name = 1;   // Tag = 1，本 message 内唯一
    message Addr {      // 嵌套 message
        string city = 1;   // ← Tag 可以重新从 1 开始
    }
    Addr addr = 2;
}
```

**4、message 是支持嵌套的，即 A message 引用 B message 作为自己的 field，它表示的就是对象聚合关系，即 A 对象聚合（引用）了 B 对象。**

**5、对于一些公共的数据结构，例如公共 Header，可以通过单独定义公共数据结构 proto 文件，然后导入的方式使用。**
**导入也支持级联引用，即 `a.proto` 导入了 `b.proto`，`b.proto` 导入了 `c.proto`，则 `a.proto` 可以直接使用 `c.proto` 中定义的 message。**

> [!warning] **级联引用 ≠ 自动传递**（实操易错）
> 原文说 `a.proto` **可以直接使用** `c.proto` 的 message —— 这需要 **`protoc` 的 include 路径能同时找到这些文件**（`-I` 指定共同根目录）。
> 若 `c.proto` 不在 include 路径里，会报 "not found"。且**循环 import 会失败**。

#### 8.2.3 代码生成

**1、基于 `.proto` 文件生成代码有两种方式：**

| # | 方式 |
|---|---|
| ① | **单独下载 `protoc` 工具，通过命令行生成代码** |
| ② | **通过 Maven 等构建工具，配置 `protoc` 命令，在打包/构建时生成代码** |

**2、通过 `protoc` 工具生成代码流程如下：**

- **第一步，对下载的 `protoc-2.5.0-win32.zip` 进行解压，找到 `protoc.exe`**
- **第二步，编写 proto 文件，通过执行 `protoc` 命令，生成代码**

```bash
protoc -I=./src --java_out=./target/generated-sources ./src/addr.proto
```

③ **如果使用 maven 构建生成代码，则需要在 `pom.xml` 中做如下配置：**（原文 pom 片段缺失）

> [!info] 版本标注
> 原文示例为 **`protoc-2.5.0-win32.zip`**（对应 protobuf 2.5.0，较老）。
> 而 8.1.4 又说"当前最新的为 Protocol Buffers v3"。**两处版本表述不一致，如实标注** —— 实际项目请用 proto3 与对应版本的 protoc/maven 插件。

#### 8.2.4 序列化和反序列化接口调用

##### 8.2.4.1 原生用法

**1、Protocol Buffers 使用经典的 Build 模式来构建对象。**

```java
Person p = Person.newBuilder().setName("tom").setId(1).build();
```

**2、例如，可以通过 `toByteArray` 将对象直接序列化为字节数组。**
**反序列化时，Protocol Buffers 提供了多种接口用于将字节数组/输入流转换成原始对象。**

| 序列化 | 反序列化 |
|---|---|
| `toByteArray()` / `toByteString()` / `writeTo(OutputStream)` | `parseFrom(byte[])` / `parseFrom(ByteString)` / `parseFrom(InputStream)` |

##### 8.2.4.2 Netty 中使用

**1、Netty 提供了对 Protocol Buffers 的支持，在服务端和客户端创建时，只需要将 Protocol Buffers 相关的 CodeC Handler 加入到 `ChannelPipeline` 中即可。**

```java
// ⚠️ 补写
p.addLast(new ProtobufVarint32FrameDecoder());
p.addLast(new ProtobufDecoder(MyMessage.getDefaultInstance()));
p.addLast(new ProtobufVarint32LengthFieldPrepender());
p.addLast(new ProtobufEncoder());
```

> [!warning] 注意与 gRPC 做法的分歧
> 这里说"Netty 直接集成 PB CodeC"；而 6.3.1.2 明确说 **gRPC 不在 Netty pipeline 里做 PB 编解码**（因为 CPU 密集，要挪到应用线程）。
> **两者并不矛盾**：Netty 原生集成适用于**自建简单协议**；**gRPC 出于线程模型考虑刻意不在 I/O 线程做**。复习时把这两个结论放一起对比，很容易考察。

### 8.3 gRPC 序列化原理分析

> **gRPC 默认使用 Protocol Buffers 作为 RPC 序列化框架，通过 Protocol Buffers 对消息进行序列化和反序列化，然后通过 Netty 的 HTTP/2，以 Stream 的方式进行数据传输。**

#### 8.3.1 客户端请求消息序列化

**1、客户端通过 Build 模式构造请求消息，然后通过同步/异步方式发起 RPC 调用，gRPC 框架负责客户端请求消息的序列化，以及 HTTP/2 Header 和 Body 的构造，然后通过 Netty 提供的 HTTP/2 协议栈，将 HTTP/2 请求消息发送给服务端。**

##### 8.3.1.1 数据流图

**请求消息的序列化主要包含 5 个步骤（**必背**）：**

| 步 | 内容 |
|---|---|
| ① | **请求消息的构建：使用 Protocol Buffers 生成的代码，通过 build 模式对请求消息设值，完成请求消息的初始化** |
| ② | **请求消息的序列化：使用 Protocol Buffers 的 `Marshaller` 工具类，对于生成的请求对象（继承自 `com.google.protobuf.GeneratedMessageV3`）进行序列化，生成 `ProtoInputStream`** |
| ③ | **请求消息的首次封装：主要用于创建 `NettyClientStream`、构造 gRPC 的 HTTP/2 消息头等** |
| ④ | **请求消息的二次封装：将序列化之后的请求消息封装成 `SendGrpcFrameCommand`，通过异步的方式由 Netty 的 NIO 线程执行消息的发送** |
| ⑤ | **gRPC 的 `NettyClientHandler` 拦截到 write 的请求消息之后，根据 Command 类型判断是业务消息发送，调用 Netty 的 `Http2ConnectionEncoder`，由 Netty 的 HTTP/2 协议栈创建 HTTP/2 Stream 并最终发送给服务端** |

```mermaid
flowchart TD
  A[① Builder 构造请求对象] --> B[② Marshaller → ProtoInputStream]
  B --> C[③ 建 NettyClientStream + HTTP/2 Header]
  C --> D[④ 封装 SendGrpcFrameCommand 异步投递]
  D --> E[⑤ NettyClientHandler → Http2ConnectionEncoder 创建 Stream 发送]
```

> [!note] 关键结论：两次封装的分界
> **③偏"逻辑层"（Stream 和 Header），④偏"传输层"（可发送的帧命令）**，中间靠 **异步 Write 队列**衔接 —— 保证应用线程不被 I/O 阻塞。

#### 8.3.2 服务端请求消息反序列化

（原文仅有标题，无正文）
要点：镜像于 8.3.1 —— **Netty 收 HTTP/2 Frame → 交给 `TransportState` → `requestMarshaller.parse(input)` 把 PB 码流还原为 POJO**（详见 4.2.3.3）。

#### 8.3.3 服务端响应消息序列化

（原文仅有标题，无正文）
要点：**`responseObserver.onNext(reply)` → `Sink` 封装成 `SendResponseHeadersCommand` + `SendGrpcFrameCommand` → `WriteQueue`**（详见 4.2.3.4）。

#### 8.3.4 客户端响应消息反序列化

（原文仅有标题，无正文）
要点：**NettyClientHandler 收 DATA 帧 → `ThreadlessExecutor` 上做反序列化 → 取值塞 `responseFuture` → 唤醒阻塞的应用线程**（详见 6.2.2.1）。

> [!info] 四次（反）序列化完整闭环
> ```
> 客户端：请求序列化（8.3.1）  →  服务端：请求反序列化（8.3.2）
> 服务端：响应序列化（8.3.3）  →  客户端：响应反序列化（8.3.4）
> ```
> **其中只有 PB 对象 ↔ 字节这一步由 `Marshaller` 完成，其余的 Header/Metadata/Frame 由 gRPC 与 Netty 各自处理。**

## 第 9 章 Introduction to gRPC（英文版实操）

> [!tip] 本章定位
> 前面八章是原理，本章是**能跑起来的最小闭环**：依赖 → proto → 生成代码 → 服务端 → 客户端。

### 9.1 概述

**gRPC 是一个高性能、开源 RPC 框架。它有助于消除样板代码，并有助于在数据中心内部和跨数据中心连接跨语言服务。**

### 9.2 Overview

**框架基于一个 C-S 模型的远程调用，客户端程序可以直接调用服务端方法，好像该方法就在本地一样。**
**使用如下步骤创建一个典型的 gRPC 应用：**（原文步骤列表缺失；即下面 9.3~9.7）

### 9.3 Maven Dependencies

（原文依赖坐标缺失）

```xml
<!-- ⚠️ 补写 -->
<dependency>
    <groupId>io.grpc</groupId>
    <artifactId>grpc-netty-shaded</artifactId>
    <version>1.x.x</version>
</dependency>
<dependency>
    <groupId>io.grpc</groupId>
    <artifactId>grpc-protobuf</artifactId>
    <version>1.x.x</version>
</dependency>
<dependency>
    <groupId>io.grpc</groupId>
    <artifactId>grpc-stub</artifactId>
    <version>1.x.x</version>
</dependency>
```

### 9.4 Defining the Service

**定义一个 service，指定可以远程调用的方法及其参数和返回类型。该过程通过 `.proto` 文件，它也用于描述 payload 消息的结构。**

#### 9.4.1 Basic Configurations

**定义 `HelloService.proto` 文件，首先加入一些基本配置：**

| 行 | 作用 |
|---|---|
| **第一行** | **表示该文件使用什么语法（`syntax = "proto3";`）** |
| **第二行** | **默认，编译器将生成的 java 代码放在一个独立文件中；本行覆盖该默认配置，将其放到不同文件**（即 `option java_multiple_files = true;`） |
| **第三行** | **用于生成 java 文件的包名**（`option java_package = ...;`） |

```protobuf
syntax = "proto3";
option java_multiple_files = true;
option java_package = "com.demo.grpc";
```

#### 9.4.2 Defining the Message Structure

**定义消息。**
**对每个属性必须分配一个唯一的数字，这个数字用于在 protocol buffer 中表示属性，而不是用属性名去表示。**

- 请求 payload / 响应 payload（原文定义缺失）

```protobuf
message HelloRequest  { string firstName = 1; string lastName = 2; }
message HelloResponse { string greeting  = 1; }
```

> [!note] **为什么要 number 而不是 name**
> 这是 PB 体积小的根本原因：**线上传输的只有 tag number，没有字段名**。
> 但代价是：**字段名可以改，number 绝不能改** —— 改了就等于换字段，老数据解析全乱。

#### 9.4.3 Defining the Service Contract

**定义服务 contract**（原文定义缺失）

```protobuf
service HelloService {
    rpc hello(HelloRequest) returns (HelloResponse);
}
```

### 9.5 Generating the Code

**编译 `HelloService.proto`。**

#### 9.5.1 Using Protocol Buffer Compiler

（命令行方式，见 8.2.3）

#### 9.5.2 Using Maven Plugin

**也可使用 protobuf maven 插件 `protobuf-maven-plugin`。**
**`os-maven-plugin` 用于生成多种有用的平台独立的属性，比如 `${os.detected.classifier}`。**

```xml
<!-- ⚠️ 补写 -->
<extension>
    <groupId>kr.motd.maven</groupId>
    <artifactId>os-maven-plugin</artifactId>
    <version>1.x.x</version>
</extension>
```

> [!note] `os.detected.classifier` 的作用
> 让同一个 pom 在 **Windows/Linux/macOS** 上自动选取对应平台的 **`protoc` 可执行文件**（如 `protoc-3.x-linux-x86_64.exe`）。
> **没有它，团队跨 OS 开发会天天报"protoc 找不到"。**

### 9.6 Creating the Server

**如下代码被编译生成：**（原文生成类清单缺失）

#### 9.6.1 Overriding the Service Base Class

**默认实现 `HelloServiceImplBase` 会抛出异常当运行时，我们需要继承该类并且覆盖在服务定义中的方法 `hello()`。**

> **`hello()` 方法并没有返回 `HelloResponse`，而是使用了第二个参数 `StreamObserver<HelloResponse>` 去设置响应，它是一个响应观察者，一个回调用于服务端被调用并返回响应时。**
> **通过这种方式，客户端可以选择使用阻塞或者非阻塞调用。**
>
> **gRPC 使用 builder 去创建对象，如 16 行代码。**
> **`onNext()` 通过该方法将 response 设置到 `responseObserver`。**
> **`onCompleted()` 需要调用该方法指定已经处理完成响应，否则连接会 hung。**

```java
// ⚠️ 补写
public class HelloServiceImpl extends HelloServiceImplBase {
    @Override
    public void hello(HelloRequest req, StreamObserver<HelloResponse> responseObserver) {
        HelloResponse resp = HelloResponse.newBuilder()
                .setGreeting("Hello, " + req.getFirstName() + " " + req.getLastName())
                .build();
        responseObserver.onNext(resp);       // 设置响应
        responseObserver.onCompleted();      // ★ 不调用 ⇒ 连接 hung
    }
}
```

> [!warning] **重点重申（与 4.2.1 呼应）**
> **`onCompleted()` 必须调用，否则连接会 hung。** 两篇文章都强调了这一点，说明它确实是头号坑。

#### 9.6.2 Running the gRPC Server

**这里也使用 `build()` 方法去创建 gRPC 对象，通过 `addService()` 加入服务 `HelloServiceImpl`。**
**我们将调用 `awaitTermination()` 以保持服务器在前台运行，从而阻止提示（原文语义：阻止进程退出）。**

```java
// ⚠️ 补写
Server server = ServerBuilder.forPort(8080)
        .addService(new HelloServiceImpl())
        .build();
server.start();
server.awaitTermination();   // 阻塞主线程，保持前台运行
```

> [!warning] 易错点
> **`server.start()` 是非阻塞的** —— 不调 `awaitTermination()` 就用 try-with-resources/手动 close 之外的方式会导致**进程直接退出**，表现为"服务起来就消失"。
> 生产会再挂一个 **`Runtime.getRuntime().addShutdownHook()`** 做优雅停机（`server.shutdown()` + `awaitTermination(timeout)`）。

### 9.7 Creating the Client

**对于 stub，会生成两种阻塞和非阻塞，这里使用阻塞（`HelloServiceBlockingStub`）。**

```java
// ⚠️ 补写
ManagedChannel channel = ManagedChannelBuilder
        .forAddress("localhost", 8080)
        .usePlaintext()                       // 明文（无 TLS）
        .build();
HelloServiceBlockingStub stub = HelloServiceGrpc.newBlockingStub(channel);
HelloResponse resp = stub.hello(
        HelloRequest.newBuilder().setFirstName("Tom").setLastName("Lee").build());
channel.shutdown();
```

> [!note] 收尾对照表
> | 环节 | 服务端 API | 客户端 API |
> |---|---|---|
> | 创建 | `ServerBuilder.forPort(port).addService(...).build()` | `ManagedChannelBuilder.forAddress(host,port).usePlaintext().build()` |
> | 启动 | `server.start()`（非阻塞） | —— |
> | 阻塞等待 | `server.awaitTermination()` | `stub.xxx()`（BlockingStub） |
> | 关闭 | `server.shutdown()` | `channel.shutdown()` |

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
>
> **序列化三剑客**
> 1. Avro 的 IDL 用什么格式？Schema 放在哪里？和 PB/Thrift 最大不同？
> 2. 为什么 Avro 适合动态语言？
> 3. 选型三句诀：追求高效但不 RPC？要内建 RPC？要动态语言？
> 4. Avro 的六种复杂类型？怎么表示可空字段？
> 5. Avro 的 `DatumWriter`/`DatumReader` 与 `Encoder`/`Decoder` 各管什么？两个工厂类叫什么？
> 6. Specific vs Generic 的区别是什么？各自用哪个实现类？
> 7. `binaryEncoder` 用完后忘了什么会导致数据为空？
> 8. Thrift 的 IDL 六种构件分别是什么？
> 9. Thrift 的 field id（`1:`）为什么不能复用？
> 10. Thrift 的 Transport / Protocol / Processor / Server / IDL 编译器 五部分各自职责？
> 11. Protobuf **只负责什么、不负责什么**？
> 12. `protoc` 的 `-I` 和 `--java_out` 各是什么意思？
> 13. Protobuf 对象为什么没有 setter？怎么"修改"它？
> 14. Protobuf field number 1~15 为什么留给常用字段？哪个区间是保留的？
> 15. 三者横向对比表（IDL 形式 / schema 位置 / 是否带 RPC / 生态主场 / 选型建议）。
>
> **gRPC 基础**
> 16. RPC 框架屏蔽了哪三件事？
> 17. 业界 RPC 框架三分类，各自代表？Dubbo 的内核是什么？
> 18. gRPC 的四大特点？HTTP/2 四大特性分别带来什么收益？
> 19. 服务端创建的三个过程是什么？
> 20. **gRPC 为什么不用反射调用服务实现**？（不和反射/动态代理）
> 21. `SharedResourceHolder` 解决了什么问题？
> 22. 服务端 service 调用的四个过程？
> 23. `onHeadersRead()` 的八步流程（至少说出 Content-Type 校验值、method 格式、`Metadata` 内部结构、超时机制、两个关键 Listener）。
> 24. `grpc-timeout` 由谁携带、服务端怎么做？
> 25. 服务路由与调用的三个关键步骤 + 三个关键 API（`requestMarshaller.parse` / `registry.lookupMethod` / `UnaryRequestMethod.invoke`）？
> 26. 为什么响应要经 `WriteQueue` 而不是应用线程直接写 socket？
>
> **客户端**
> 27. 三种 Stub 分别叫什么、什么调用风格？
> 28. **同步阻塞阻塞的是哪个线程？Netty 侧是 BIO 吗**？
> 29. `ManagedChannel` 与 `ClientCall` 的生命周期差异？最常见的性能误用是什么？
> 30. `MethodDescriptor` 存什么？`CallOptions` 存什么？
> 31. HTTP/2 的两种标识（`h2` / `h2c`）各是什么场景？`h2` 的字节值？
> 32. 升级协商的报文中，`HTTP/1.1 101` 表示什么？连接序言字符串是什么？
> 33. gRPC 的三种 Protocol Negotiator 及适用场景？
> 34. 服务端 LB 与客户端 LB 的优缺点？
> 35. **gRPC 默认负载均衡是哪一个？它有什么坑**？怎么改成轮询？
>
> **线程模型**
> 36. RPC 性能三原则是哪三个？哪一个影响最大？
> 37. 服务端/客户端各自的线程分类？
> 38. Netty4 的 `NioEventLoop` 五项职责？
> 39. 为什么 `NioEventLoop` 要同时支持 I/O 和 Runnable（举个心跳的例子）？
> 40. **服务端用 `SerializingExecutor`，客户端用什么？为什么**？`ThreadlessExecutor` 的精髓是什么？
> 41. 为什么客户端 worker 只用一个 `EventLoop` 而不是一组？
> 42. **Netty 3 与 Netty 4 在 inbound/outbound 执行线程上的差别**？
> 43. 为什么 gRPC 不在 Netty pipeline 里做 PB 编解码？
> 44. gRPC 线程模型的主要缺点是什么？为什么会比私有协议 RPC 慢？
> 45. 什么样的接口建议直接在 I/O 线程上跑？
>
> **服务调用**
> 46. 三种常用服务调用方式（同步/并行/异步）各自要点？
> 47. 并行调用后总耗时等于什么？为什么强调"没创建新线程"？
> 48. **三个理解误区**（I/O 异步 = 异步？服务调用天生同步？异步一定更快？）逐个驳斥。
> 49. 服务调用的三种形式（one way / 请求-响应 / 请求-响应-异步通知）及典型例子？
> 50. HTTP/1.X 做内部 RPC 的**四个性能问题**？
> 51. HTTP/2 如何逐条解决这些问题？
>
> **序列化细节**
> 52. Java 原生序列化的两个缺点？（"无法跨语言"为什么最致命）
> 53. Thrift 的三种编解码方式？Thrift 的弱项是什么？
> 54. MessagePack 的定位（一句话）？
> 55. Protobuf v3 的六个特点？
> 56. map 类型的四条约束？重复 key 在二进制/文本两种解析下的行为差异？
> 57. `Any` 用来干什么？`repeated` 等价于什么？
> 58. Tag 的三条性质（唯一性范围、嵌套可重启、用途）？
> 59. message 嵌套表示什么关系？import 支持什么特性？
> 60. 客户端请求序列化的**五个步骤**？
> 61. 四次序列化/反序列化的闭环分别在哪一节？
>
> **实操**
> 62. proto 文件前三行配置各是什么？
> 63. `os-maven-plugin` 提供什么变量、解决什么问题？
> 64. **`onCompleted()` 不调用会怎样**？
> 65. `server.start()` 是阻塞的吗？怎么保持前台运行？

## 相关笔记

- [[gRPC]]
- **HTTP/2**
- **Protobuf**
- **Avro**
- **Thrift**
- **MessagePack**
- [[Netty]]
- **NioEventLoop**
- **Reactor线程模型**
- **SerializingExecutor**
- **ThreadlessExecutor**
- **ManagedChannel**
- **ClientCall**
- **StreamObserver**
- **Streaming**
- [[负载均衡]]
- **pick_first**
- **round_robin**
- [[NIO]]
- **零拷贝**
- **Protocol Negotiator**
- **h2c**
- **ALPN**
- [[序列化]]
- **IDL**

