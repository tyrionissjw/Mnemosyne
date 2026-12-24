---
title: "Serialization"
source: "Serialization.docx"
author: ""
tags:
  - 大数据与云原生/序列化
  - 序列化/Avro
  - 序列化/Thrift
  - 序列化/Protobuf
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 2939
---

# Serialization

> [!abstract] 全文主线
> **三大序列化框架的横向对比与实操**，各成一章：
> **① Apache Avro**（Schema 用 JSON 定义、Schema 置于数据之首、与 Hadoop 深度绑定、适合动态语言）→
> **② Apache Thrift**（IDL 定义数据类型 + 服务接口，面向**系统模块间交互**，自带 RPC 全套栈）→
> **③ Google Protocol Buffer**（**只负责序列化，不负责传输**）。
> 一句话记忆（原文给出的选型判据）：**追求序列化高效且不用 RPC → PB；需要内建便捷 RPC → Thrift；要和动态语言方便集成 → Avro。**

> [!tip] 复习建议
> 本文最有价值的是**第 1 章第 2 节的五条**（Avro 特性 + 三者选型判据）——**建议整段默写**。
> 三章的对比表（见文末）务必自己能画出来。

> [!warning] 原文拼写提示（原样保留，不修正）
> 原文出现 **`TScoket`**（应为 `TSocket`）、**`excpetions`**（应为 exceptions）、**"不同点式"**（应为"不同点是"）。
> 阅读时按术语本义理解，考点以术语本义为准。

---

## 目录概览

| 编号 | 章节 | 有正文的小节 |
|---|---|---|
| 1 | Guide to Apache Avro | 1、2、4、5、6、6.1、7、8.1 |
| 2 | Working with Apache Thrift | 2、3.3、3.5、3.6、4.2、4.3、5.2、5.4、5.5 |
| 3 | Introduction to Google Protocol Buffer | 1、3、4 |

---

## 第一部分 Guide to Apache Avro

> [!tip] 本部分定位
> 从"是什么"到"怎么用"：**概述 → 特性（5 条）→ 待序列化对象 → 数据类型 → 使用步骤 → Schema 创建 → Schema 读取 → 序列化/反序列化**。

### 1.1 概述

> [!note] 核心考点（原文原话）
> **Avro is a language independent, schema-based data serialization library。它使用一个 schema 去执行序列化和反序列化。另外，Avro 使用 JSON 格式去指定数据结构。**

| 特性 | 说明 |
|---|---|
| **language independent** | **语言无关** |
| **schema-based** | **基于 schema** |
| 机制 | **使用一个 schema 去执行序列化和反序列化** |
| IDL 载体 | **使用 JSON 格式去指定数据结构** |

### 1.2 Apache Avro

> [!note] 核心考点：五条（本节是全文最该背诵的一段）

**① 定位**

> [!note] 原文原话
> **Avro 是 Apache 开源的序列化与 RPC 框架，用于 Hadoop 的数据存储与内部通信中。Avro 使用 JSON 作为 IDL 定义语言，可灵活定义 Schema 以及 RPC 通信协议。**

| 要点 | 说明 |
|---|---|
| 性质 | **Apache 开源的序列化与 RPC 框架** |
| 主要战场 | **Hadoop 的数据存储与内部通信** |
| IDL 定义语言 | **JSON** |
| 能定义什么 | **Schema** 以及 **RPC 通信协议**（两者都能定义） |

**② 数据布局（本节最重要的技术细节）**

> [!note] 原文原话
> **Avro 的 IDL 可支持 Record、Array、Map 等复杂数据结构，数据 Schema 使用 JSON 描述并存放在数据文件的起始部分，数据以二进制形式存储，这样进行数据序列化和反序列化时速度很快且占用空间很少。对于 RPC 通信场景，调用方和被调用方在进行握手时交换 Schema 信息。**

| 要点 | 说明 |
|---|---|
| 支持的复杂结构 | **Record、Array、Map** 等 |
| Schema 的存放位置 | **使用 JSON 描述，并存放在数据文件的起始部分** |
| 数据的存储形式 | **二进制** |
| 收益 | 序列化/反序列化**速度很快、占用空间很少** |
| RPC 时怎么办 | **调用方与被调用方在握手时交换 Schema 信息** |

**③ 两种编码格式的取舍**

> [!note] 原文原话
> **数据内容可采用二进制或 JSON 格式，一般为二进制格式，因为其更小、传输效率更高；当调试应用时可采用 JSON，便于观察数据正确性。**

| 格式 | 何时用 | 理由 |
|---|---|---|
| **二进制** | **一般（默认）** | **更小、传输效率更高** |
| **JSON** | **调试应用时** | **便于观察数据正确性** |

**④ 与 PB / Thrift 的关键区别**

> [!note] 原文原话（**必背**）
> **Avro 与 PB 和 Thrift 的不同点是，数据 Schema 独立于数据并在序列化时置于数据之首；最后，其 IDL 使用 JSON 表达，所以无需额外定制 IDL 解析器。**

| 区别点 | Avro | PB / Thrift |
|---|---|---|
| Schema 与数据的关系 | **Schema 独立于数据，并在序列化时置于数据之首** | （隐式对比）Schema 不在数据中 |
| IDL 的表达方式 | **使用 JSON 表达** | 需自己定义 IDL 语法 |
| 连带好处 | **无需额外定制 IDL 解析器**（JSON 解析器到处都是） | 需要专门的 IDL 解析器 |

**⑤ 选型判据（本节的结论句，最重要）**

> [!note] 原文原话（**三者选型一句话，务必默写**）
> **如果追求序列化高效但不使用 RPC，可考虑 PB；如果需要内建的便捷 RPC 支持，可考虑 Thrift；如果需要和动态语言方便集成，可考虑 Avro。**

| 需求 | 选择 |
|---|---|
| **追求序列化高效，但不使用 RPC** | **PB** |
| **需要内建的便捷 RPC 支持** | **Thrift** |
| **需要和动态语言方便集成** | **Avro** |

> [!info] 这三句建议连同第 ④ 条一起记
> 一句话概括：**Avro = Schema 跟着数据走 + JSON 当 IDL**；这带来两个直接后果——**调试友好**（Schema 就在文件头，随时可读）与**动态语言友好**（不用生成代码也能解析）。

### 1.3 Problem Statement

> [!note] 核心考点
> **假设需要序列化如下对象。**

- 本节是**引出待序列化示例对象**的过渡节，**具体对象定义在语料中未给出**（后文 1.4 提到 `ClientIdentifier`）。

### 1.4 Avro Data Types

> [!note] 核心考点（原文原话）
> **① Avro 支持两种数据类型的对象：**

| 类别 | 说明 |
|---|---|
| **基本类型（primitive）** | **使用类型名去定义一个 field 的类型**。假设一个值是 string：**`{"type": "string"}`** |
| **复杂类型（complex）** | **6 种**：**records、enums、arrays、maps、unions、fixed** |

```json
{ "type": "string" }
```

> [!note] 记忆锚点：6 种复杂类型
> **records / enums / arrays / maps / unions / fixed** —— **6 个，建议按顺序背**。

> [!note] 核心考点
> **② 每个 field 的类型同样需要定义，对于上述 `ClientIdentifier`。**

| 要点 | 说明 |
|---|---|
| 规则 | **每个 field 的类型都必须定义**（没有"无类型"字段） |
| 示例对象 | **`ClientIdentifier`** |

### 1.5 Using Avro

> [!note] 核心考点（原文原话）
> **① 加入 Maven 依赖，包括……之后就是如下步骤：**

| 步骤 | 说明 |
|---|---|
| 1 | **加入 Maven 依赖**（原文以"包括"引出，**具体依赖坐标未在语料中给出**） |
| 2 | **之后就是如下步骤**（后续即 1.6 / 1.7 / 1.8） |

> [!warning] 原文在此处不完整
> "**包括**"之后的具体依赖清单、以及"**如下步骤**"所指的步骤列表，**在语料中均未给出**。本笔记不代为补全。

### 1.6 Schema Creation

> [!note] 核心考点（原文原话）
> **① 一个 Schema 主要是四种属性。**

| 要点 | 说明 |
|---|---|
| Schema 的构成 | **主要是四种属性** |
| 具体是哪四种 | **原文未列出** |

> [!warning] 原文未展开
> "四种属性"具体指什么，语料中**没有给出**。结合 Avro 常识通常指 `type` / `name` / `namespace` / `fields` 之类，但**原文档未写明，不列为本文考点**。

### 1.6.1 SchemaBuilder Utility

> [!note] 核心考点（原文原话，含具体类名与文件后缀）
> **`org.apache.avro.SchemaBuilder` 用于创建 schema，之后使用 `toString()` 得到 JSON，schema 后缀文件是 `.avsc`。**

| 要素 | 值 |
|---|---|
| 工具类全限定名 | **`org.apache.avro.SchemaBuilder`** |
| 用途 | **用于创建 schema** |
| 得到 JSON 的方式 | **`toString()`** |
| Schema 文件后缀 | **`.avsc`** |

> [!tip] 记忆锚点
> **`SchemaBuilder` → `toString()` → JSON → 存成 `.avsc` 文件**。
> 这条链路说明：**Avro 的 schema 本质就是一段 JSON 文本**——呼应 1.2④「IDL 使用 JSON 表达」。

### 1.7 Reading the Schema

> [!note] 核心考点（原文原话）
> **读取 Schema，然后创建相应的 Avro 对象。一旦 Avro 对象创建好，就可以使用它们进行序列化和反序列化。两种方式创建：SchemaCompiler 和 Maven。使用 `mvn:build` 生成源代码，`sourceDirectory` 是存储 JSON schema 的位置。**

| 步骤 | 说明 |
|---|---|
| 1 | **读取 Schema** |
| 2 | **创建相应的 Avro 对象** |
| 3 | Avro 对象创建好 → **可用于序列化和反序列化** |

**创建 Avro 对象的两种方式**：

| 方式 | 说明 |
|---|---|
| **SchemaCompiler** | （原文仅列名，未展开） |
| **Maven** | **使用 `mvn:build` 生成源代码**；**`sourceDirectory` 是存储 JSON schema 的位置** |

> [!note] 关键结论
> **`sourceDirectory` 配置项指向的就是存放 `.avsc`（JSON schema）的目录**——Maven 插件从这里读 schema，生成 Java 类。

### 1.8 Serialization and Deserialization with Avro

> [!tip] 本节定位
> Avro 的**读写四件套**：**`DatumWriter` / `Encoder`（写）** 与 **`DatumReader` / `Decoder`（读）**。

#### 1.8.1 Serialization

> [!note] 核心考点（原文原话，**本节类名列表是硬考点**）

**写入侧**

| 组件 | 作用 | 实现类（原文列举） |
|---|---|---|
| **`DatumWriter<T>`** | **根据 schema 写入数据** | **`SpecificDatumWriter`**、**`GenericDatumWriter`**、**`Json.Writer`**、**`ProtobufDatumWriter`**、**`ReflectDatumWriter`**、**`ThriftDatumWriter`** |
| **`Encoder`** | **用于定义序列化的格式** | **两种：JSON 和二进制**；**`EncoderFactory`** 用于生成这两种 |

**读取侧**

| 组件 | 作用 | 实现类（原文列举） |
|---|---|---|
| **`DatumReader<D>`** | **反序列化** | **`SpecificDatumReader`**、**`GenericDatumReader`**、**`Json.ObjectReader`**、**`Json.Reader`**、**`ProtobufDatumReader`**、**`ReflectDatumReader`**、**`ThriftDatumReader`** |
| **`Decoder`** | 定义反序列化格式 | **两种格式：JSON 和二进制**；**`DecoderFactory`** 用于生成 |

> [!note] 关键解析：`Datum` 系列实现类的命名规律
> 前缀决定了**数据从哪来**：
>
> | 前缀 | 含义 | 数据形态 |
> |---|---|---|
> | **`Specific`** | 用**生成的专用类**（编译期已知 schema） | 强类型 Java 类 |
> | **`Generic`** | **通用**方式（运行期才知道 schema） | 泛化对象 |
> | **`Json`** | JSON 编码 | JSON |
> | **`Reflect`** | **反射**（直接用已有 POJO） | 反射读取 |
> | **`Protobuf` / `Thrift`** | **与 PB / Thrift 互通** | 跨框架 |
>
> **核心结论：`Specific` = 有代码、最快最安全；`Generic` = 无代码、靠 schema 动态解析（动态语言友好）。**

> [!warning] 原文存在**小节错位**，如实标注
> 本节标题是 **1.8.1 Serialization（序列化）**，但原文在这一段里**同时**描述了 **`DatumReader`** 与 **`Decoder`**（这两个属于**反序列化**），而专门名为 **1.8.2 Deserialization** 的小节**却是空的**。
> 本笔记**按原文位置原样保留**上述内容（放在 1.8.1 下），并在此标注错位，**不擅自移动**。

#### 1.8.2 Deserialization

（原文档该节无正文，仅保留标题）

> [!warning] 说明
> 按常理反序列化内容应在本节，但**原文把它们写进了 1.8.1**（见上）。本笔记不代为搬运，如实保留原文结构。

---

## 第二部分 Working with Apache Thrift

> [!tip] 本部分定位
> 从定位到实操：**Thrift 是什么 → IDL 六类语法 → 两种代码生成方式 → 一个完整的 C/S 示例（5 步）**。

### 2.1 Apache Thrift

> [!note] 核心考点（原文原话，两条）

**① 与 Protobuf 的定位差异**

> [!note] 原文原话
> **和 Protocol Buffer 用于跨平台序列化和反序列化不同，Thrift 用于系统不同模块间交互。**

| 框架 | 定位 |
|---|---|
| **Protocol Buffer** | **用于跨平台序列化和反序列化** |
| **Thrift** | **用于系统不同模块间交互** |

> [!warning] 易错点：Thrift 的重点是"交互"，不只是"序列化"
> 原文用"**不同**"把两者明确对立起来：**PB 管数据格式，Thrift 管模块间通信**。
> 这与第一部分 1.2⑤ 的选型判据一致：**"需要内建的便捷 RPC 支持 → 考虑 Thrift"**。

**② IDL 与代码生成**

> [!note] 原文原话
> **Thrift 用 Interface Description Language (IDL) 定义数据类型和服务接口，它们存于 `.thrift` 文件。该文件可以用于编译生成源代码。**

| 要素 | 说明 |
|---|---|
| 定义语言 | **Interface Description Language（IDL）** |
| 定义内容 | **数据类型** 和 **服务接口**（两者都能定义） |
| 存放文件 | **`.thrift` 文件** |
| 用途 | **该文件可以用于编译生成源代码** |

### 2.2 Interface Description Language

> [!tip] 本节定位
> IDL 的**六类语法元素**。语料中 3.1 / 3.2 / 3.4 无正文。

#### 2.2.1 Base Types

（原文档该节无正文，仅保留标题）

#### 2.2.2 Special Types

（原文档该节无正文，仅保留标题）

#### 2.2.3 Structs

> [!note] 核心考点（原文原话）
> **Structs —— 由基础类型和特殊类型组成。**

| 要点 | 说明 |
|---|---|
| Struct 的构成 | **由基础类型（Base Types）和特殊类型（Special Types）组成** |

> [!note] 关键解析
> 这一句确定了 IDL 的**层次**：**Base Types + Special Types → 组成 Structs → Structs 再被 Service 使用**。

#### 2.2.4 Containers

（原文档该节无正文，仅保留标题）

#### 2.2.5 Exceptions

> [!note] 核心考点（原文原话）
> **Exceptions —— 功能上等价于 structs，它继承自 native exceptions。**

| 要点 | 说明 |
|---|---|
| 与 struct 的关系 | **功能上等价于 structs** |
| 继承关系 | **继承自 native exceptions**（原生异常） |

> [!warning] 易错点：Thrift 的异常是"能跨网络传输的 struct"
> 它**长得像 struct（所以能序列化）**，但**继承自原生异常（所以能 throw/catch）**。
> **这两个特性缺一不可**：只有 structs 就不能抛，只有异常就不能跨语言传输。
> 注意原文用词是"**功能上等价**于 structs"——**不是"就是" structs**。

#### 2.2.6 Services

> [!note] 核心考点（原文原话）
> **Services —— 真正用于通信的接口，使用 thrift 类型定义。**

| 要点 | 说明 |
|---|---|
| 地位 | **真正用于通信的接口** |
| 定义方式 | **使用 thrift 类型定义** |

> [!note] 关键结论
> 六类元素里，**只有 Service 是"真正用于通信"的**——其余（Base/Special/Structs/Containers/Exceptions）都是**数据类型**。
> 这也印证了 2.1①：**Thrift 的核心是模块间交互，Service 就是那个交互契约。**

### 2.3 Source Code Generation

> [!tip] 本节定位
> 两种生成方式：**用可执行文件** / **用 Maven 插件**。

> [!warning] 原文编号从 `4.2` 开始，缺 `4.1`
> 语料中本节直接出现 **4.2 Using Library's Executable File**，**没有 4.1**。本笔记**沿用原文编号，不重新编号、不补造 4.1**。

#### 2.3.1 Using Library's Executable File

> [!note] 核心考点（原文原话）
> **`FILENAME` 是 IDL 文件，`-r` 表示递归。**

| 要素 | 说明 |
|---|---|
| **`FILENAME`** | **IDL 文件**（即 `.thrift` 文件） |
| **`-r`** | **表示递归** |

```bash
# 原文描述的命令行形式（具体可执行文件原名未给出）
thrift -r --gen java FILENAME
```

> [!warning] 易错点：`-r` 是递归，不是"生成"
> **`-r` = recursive**：当 IDL 文件里 `include` 了其他 `.thrift` 文件时，需要 `-r` **递归处理被引用的文件**。
> 单文件且无 include 时不加也能跑；有 include 不加则**被引用的类型找不到**。

#### 2.3.2 Using Maven Plugin

> [!note] 核心考点（原文原话）
> **使用 maven 生成，`mvn compile`。**

> [!note] 核心考点：版本兼容的坑（原文原话，**本节最有价值的一条**）
> **对于使用 `maven-thrift-plugin` 的插件版本 `0.1.11` 和 `thrift-0.12.0.exe` 配合使用时，需要加入 `<generator>` 这个配置。因为在 `maven-thrift-plugin-0.1.11.jar` 中的 `plugin.xml` 中，有对插件 configuration 的默认配置如下。**

| 要素 | 版本 |
|---|---|
| Maven 插件 | **`maven-thrift-plugin` 0.1.11** |
| Thrift 可执行文件 | **`thrift-0.12.0.exe`** |
| 需要补的配置 | **`<generator>`** |
| 原因 | **`maven-thrift-plugin-0.1.11.jar` 中的 `plugin.xml` 里有对插件 configuration 的默认配置**（默认 generator 与 0.12.0 不匹配） |

> [!warning] 易错点：这是 Thrift + Maven 最经典的坑
> 插件 0.1.11 **内置的默认 generator 版本**与 **thrift 0.12.0** 对不上，**编译会失败或生成不兼容代码**。
> **解法：显式配置 `<generator>`**。
> **注意：原文说"默认配置如下"，但具体的 XML 片段在语料中未给出**，本笔记不代为编写 XML。

### 2.4 Example of a Client-Server Application

> [!tip] 本节定位
> 五步搭一个完整的 Thrift C/S 应用。

#### 2.4.1 Defining Thrift File

（原文档该节无正文，仅保留标题）

#### 2.4.2 Compiling and Generating a Code

> [!note] 核心考点（原文原话）
> **生成三个文件。**

| 要点 | 说明 |
|---|---|
| 产物数量 | **生成三个文件** |
| 具体是哪三个 | **原文未列出** |

#### 2.4.3 Adding a Service Implementation

（原文档该节无正文，仅保留标题）

#### 2.4.4 Writing a Server

> [!note] 核心考点（原文原话）
> **首先定义一个 transport 层 `TServerTransport` 实现类 `TServerSocket`，之后定义 `TServer`，有几种不同实现。**

| 步骤 | 类 | 说明 |
|---|---|---|
| 1 | **`TServerTransport`**（实现类 **`TServerSocket`**） | **先定义 transport 层** |
| 2 | **`TServer`** | **之后定义 server**，**有几种不同实现** |

> [!note] 关键解析：Thrift 的分层
> **Transport（传输）→ Protocol（协议）→ Server/Client**。
> 服务端要在 transport 之上再选一种 `TServer` 实现（不同实现对应不同的并发模型）。**具体有哪几种实现，原文未列出。**

#### 2.4.5 Writing a Client

> [!note] 核心考点（原文原话）
> **首先定义一个 transport 层实现 `TScoket`，之后定义合适的协议 `TProtocol`。**
> **启动 server。**

| 步骤 | 类 | 说明 |
|---|---|---|
| 1 | **`TScoket`** | **先定义 transport 层实现**（原文拼写如此，术语本义为 **`TSocket`**） |
| 2 | **`TProtocol`** | **之后定义合适的协议** |
| 3 | — | **启动 server** |

> [!note] 关键解析：客户端比服务端多了"协议"这一步
> | | Transport | 协议 | 服务 |
> |---|---|---|---|
> | **Server** | **`TServerTransport` / `TServerSocket`** | （原文未提） | **`TServer`**（多种实现） |
> | **Client** | **`TScoket`（TSocket）** | **`TProtocol`** | — |
>
> 客户端必须**显式指定协议**（`TProtocol`），因为**客户端和服务端必须用同一种协议才能对话**——这是序列化格式的关键一环。

---

## 第三部分 Introduction to Google Protocol Buffer

> [!tip] 本部分定位
> PB 的五步实操。**本节最重要的结论是第 1.1 节里那句"只负责序列化，不负责传输"。**

### 3.1 Defining Maven Dependencies

> [!note] 核心考点（原文原话，**本节唯一但极重要的一句**）
> **只负责序列化，不负责传输。**

| 要点 | 说明 |
|---|---|
| Protobuf 的职责 | **只负责序列化** |
| Protobuf 不负责 | **传输** |

> [!warning] 易错点：PB 不是 RPC 框架
> 这是 PB 与 Thrift / Avro 的**根本分界**：
>
> | 框架 | 序列化 | RPC / 传输 |
> |---|---|---|
> | **Protobuf** | ✅ | ❌ **不负责传输** |
> | **Thrift** | ✅ | ✅ **用于系统不同模块间交互** |
> | **Avro** | ✅ | ✅ **序列化与 RPC 框架** |
>
> 这正是 1.2⑤ 选型判据的依据：**"追求序列化高效但不使用 RPC → PB"**。
> 需要 RPC 时要**另配 gRPC 之类的传输层**（原文档未提及 gRPC）。

### 3.2 Defining a Protocol

（原文档该节无正文，仅保留标题）

> [!note] 复习提示
> 即编写 `.proto` 文件。**具体语法原文档未展开**。

### 3.3 Generating Java Code From a Protobuf File

> [!note] 核心考点（原文原话）
> **`-I` 表示 proto 文件，`java-out` 表示生成代码路径。**

| 参数 | 含义 |
|---|---|
| **`-I`** | **表示 proto 文件**（输入） |
| **`java-out`** | **表示生成代码路径**（输出） |

```bash
# 原文描述的形式
protoc -I=<proto 文件所在目录> --java-out=<生成代码路径> <xxx.proto>
```

> [!warning] 易错点：`-I` 是**目录**，不是文件
> 原文说"**`-I` 表示 proto 文件**"，但在 protoc 里 **`-I`（`--proto_path`）指的是 proto 的搜索根目录**，被编译的 .proto 文件是**位置参数**。
> **本笔记保留原文表述**，实际使用时按 `--proto_path` 理解为目录。

### 3.4 Creating an Instance of Protobuf Defined Messages

> [!note] 核心考点（原文原话）
> **使用 `newBuilder()` 方法创建一个消息类型。**

| 要素 | 说明 |
|---|---|
| 创建方式 | **使用 `newBuilder()` 方法** |
| 产物 | **一个消息类型（message）的实例** |

> [!note] 关键解析：Builder 模式
> PB 生成的消息类**不可变**（immutable），所以要通过 **`newBuilder()` → 链式 set → `build()`** 来创建。
> **注意：原文只提到 `newBuilder()`，未提 `build()`**，本笔记不代为补写 API 细节。

### 3.5 Serializing and Deserializing Protobuf

（原文档该节无正文，仅保留标题）

> [!note] 复习提示
> PB 通常用 `toByteArray()` / `parseFrom()` 完成序列化与反序列化——**但原文档未写出**，属外部知识，不列为本文考点。

---

## 未纳入源文件

> [!info] 说明
> 本笔记为**单文件**（非合并组），源文件为 `Serialization.docx` 一个，内含 Avro / Thrift / Protobuf 三章，**三章均已纳入，无遗漏**。
> 同目录 `Big Data&Cloud\Serialization\` 下的其他文件不在本次任务范围内。

> [!info] 三框架横向对比（依据原文信息汇总）

| 维度 | **Avro** | **Thrift** | **Protobuf** |
|---|---|---|---|
| 定位 | **序列化 + RPC 框架** | **系统不同模块间交互** | **只负责序列化，不负责传输** |
| IDL 载体 | **JSON** | **IDL，存于 `.thrift` 文件** | `.proto` 文件（原文未给后缀） |
| Schema 是否随数据 | **是**（**置于数据之首**） | 否 | 否 |
| 需不需要 IDL 解析器 | **不需要**（JSON 即可） | 需要 | 需要 |
| 数据编码 | **二进制 / JSON** | 由 `TProtocol` 决定 | （原文未展开） |
| 代码生成 | `SchemaCompiler` / Maven（`mvn:build`） | 可执行文件（`-r`）/ Maven 插件 | `protoc`（`-I` + `java-out`） |
| 选型判据 | **动态语言集成** | **内建便捷 RPC** | **序列化高效、不用 RPC** |
| 典型战场 | **Hadoop 数据存储与内部通信** | 模块间交互 | 跨平台序列化/反序列化 |

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> 1. Avro 是什么？（**language independent、schema-based 的序列化库**）
> 2. Avro 用什么格式指定数据结构？（**JSON**）
> 3. Avro 的 IDL 能定义什么？（**Schema 以及 RPC 通信协议**）
> 4. Avro 的 Schema 存在哪？数据怎么存？（**JSON 描述，放在数据文件起始部分；数据用二进制**）
> 5. 为什么一般不用 JSON 存数据？（**二进制更小、传输效率更高**；JSON 只在**调试**时用）
> 6. RPC 场景下 Schema 怎么交换？（**调用方与被调用方握手时交换**）
> 7. Avro 与 PB/Thrift 的两个不同点？（**Schema 置于数据之首；IDL 用 JSON 表达，无需定制解析器**）
> 8. 三者的选型判据？（**不用 RPC 求高效 → PB；要内建 RPC → Thrift；要动态语言 → Avro**）
> 9. Avro 有哪两大类型？（**基本类型、复杂类型**）
> 10. 复杂类型有几种？分别是什么？（**6 种：records、enums、arrays、maps、unions、fixed**）
> 11. 基本类型怎么定义？给个 string 的例子？（**用类型名；`{"type": "string"}`**）
> 12. 创建 schema 的工具类全限定名？（**`org.apache.avro.SchemaBuilder`**）
> 13. 怎么从 SchemaBuilder 得到 JSON？（**`toString()`**）
> 14. schema 文件后缀是什么？（**`.avsc`**）
> 15. 一个 Schema 主要有几种属性？（**四种**，原文未列出具体）
> 16. 创建 Avro 对象有哪两种方式？（**SchemaCompiler 和 Maven**）
> 17. Maven 方式用什么命令？`sourceDirectory` 指什么？（**`mvn:build`；存放 JSON schema 的位置**）
> 18. `DatumWriter<T>` 的作用？列 3 个实现类？（**根据 schema 写入数据；`SpecificDatumWriter`、`GenericDatumWriter`、`ReflectDatumWriter` 等**）
> 19. `Encoder` 有哪两种格式？用什么生成？（**JSON 和二进制；`EncoderFactory`**）
> 20. `DatumReader<D>` 的作用？用什么生成 Decoder？（**反序列化；`DecoderFactory`**）
> 21. `Specific` 与 `Generic` 的区别？（**Specific 用生成的专用类；Generic 运行期靠 schema 动态解析**）
> 22. Avro 章节里哪一处小节错位？（**`DatumReader`/`Decoder` 被写进了 1.8.1 Serialization，而 1.8.2 Deserialization 是空的**）
> 23. Thrift 与 PB 的定位差异？（**PB 用于跨平台序列化/反序列化；Thrift 用于系统不同模块间交互**）
> 24. Thrift 的 IDL 存在什么文件？（**`.thrift` 文件**）
> 25. Thrift IDL 能定义什么？（**数据类型和服务接口**）
> 26. Structs 由什么组成？（**基础类型 + 特殊类型**）
> 27. Exceptions 与 structs 的关系？继承什么？（**功能上等价于 structs；继承自 native exceptions**）
> 28. 六类 IDL 元素里哪个"真正用于通信"？（**Services**）
> 29. 命令行生成时 `-r` 表示什么？`FILENAME` 是什么？（**递归；IDL 文件**）
> 30. Maven 插件方式的版本坑是什么？（**maven-thrift-plugin 0.1.11 + thrift-0.12.0.exe 需显式配置 `<generator>`**）
> 31. 为什么需要 `<generator>`？（**插件 0.1.11 的 `plugin.xml` 里默认 configuration 与 0.12.0 不匹配**）
> 32. 编译生成几个文件？（**三个**）
> 33. 写服务端先定义什么？用什么实现类？（**transport 层 `TServerTransport`；实现类 `TServerSocket`**）
> 34. 服务端之后定义什么？有几种？（**`TServer`；有几种不同实现**）
> 35. 写客户端先定义什么？再定义什么？（**transport 层 `TScoket`；再定义协议 `TProtocol`**）
> 36. Protobuf 的职责边界？（**只负责序列化，不负责传输**）
> 37. protoc 的 `-I` 和 `java-out` 各表示什么？（**proto 文件；生成代码路径**）
> 38. 怎么创建 PB 消息实例？（**`newBuilder()`**）

## 相关笔记

- [[序列化]]
- **反序列化**
- **Apache Avro**
- **Apache Thrift**
- **Protocol Buffer**
- **IDL**
- **Schema**
- [[RPC]]
- **Hadoop**
- [[Maven]]
- **SchemaBuilder**
- **DatumWriter**
- **DatumReader**
- **Encoder**
- **Decoder**
- **TServerTransport**
- **TServerSocket**
- **TSocket**
- **TProtocol**
- [[gRPC]]
- [[JSON]]
- **avsc**
