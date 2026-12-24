---
title: "ZeroC Ice"
source: "286ae94cbc6aea75.txt; 43b447094e199589.txt; e5f970507dd670f4.txt; 253608f88807a5bf.txt; 15111f7d8c7a2ff0.txt"
author: ""
tags:
  - 大数据与云原生
  - 分布式/RPC中间件
  - ZeroC Ice
  - Slice
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 42621
---

# ZeroC Ice

> [!abstract] 全书主线
> 一条主线：**[[RPC]] 中间件**。Ice = **Slice 契约语言（编译成各语言骨架代码） + IceGrid 容器（Registry/Node/Admin） + 各语言运行时库**。
> 概念链条：`[[Ice Object]]` ↔ `[[Servant]]`（服务端，靠 **Object Adapter + ASM** 绑定）→ 客户端只看到 `[[Proxy]]`（直接代理 / 间接代理）→ 间接代理靠 **Location Service（IceGrid Registry）** 寻址 → 从而拿到**负载均衡 + 故障恢复 + Replication**。
> 实战链条：`.ice` 文件 → `slice2java` 生成 `_XxxDisp`（服务端骨架）与 `XxxPrxHelper`（客户端代理）→ 写 Servant → 用 `Ice.Util.initialize()` + `createObjectAdapterWithEndpoints()` 起服务 → 部署到 IceGrid（`icegrid.xml`）。

> [!tip] 复习建议
> 优先级：第 2 章（概念与原理 + Slice 语法 + HelloWorld，**必背**）> 第 3 章（Ice 探险，Slice 高级特性与运行时）> 第 4 章（玩转 Ice，IceGrid 部署与调优）> 第 5 章（高级技能）> 第 1 章（概述，仅两段背景）。
> 动手复现一次「`.ice` → `slice2java` → 服务端 → 客户端」的最小闭环，比读十遍概念有用。

## 目录概览

| 章 | 主题 | 核心产出 |
|---|---|---|
| 第 1 章 | 概述 | 分布式中间件的演进背景：**RDMA** 替代 TCP、J2EE 组件被替换 |
| 第 2 章 | 启程 | Ice 定位与平台组成、**Ice Object**/**Proxy**/Location Service、**Slice 语法**、HelloWorld |
| 第 3 章 | Ice 探险之旅 | Slice 高级类型、版本、IceGrid、持久化、异步与批处理 |
| 第 4 章 | 玩转 Ice | 部署、配置、调优、运维 |
| 第 5 章 | Ice 高级技能 | 高级特性与工程实践 |

## 正文

### 第 1 章 概述

> [!abstract] 本章主线
> 第 1 章只有两段背景铺垫，回答一个问题：**为什么需要 Ice 这样的新一代分布式中间件？**
> 答案两条：① 传输层 TCP 成了瓶颈，**RDMA** 来补；② 经典 J2EE 技术栈（**RMI**/JNDI/JMS）被更松耦合、多语言的方案取代。

#### 1.1 网络技术的改进：RDMA 远程内存直接访问

**TCP 的三个硬伤（原文归纳）**：

| 硬伤 | 说明 |
|---|---|
| 数据复制 | TCP 传输需要把数据**复制到内核空间**再通过网卡发出，存在一次额外的复制过程 |
| CPU 参与 | 传输过程中 **CPU 会参与进来**；高速传输会**消耗大量 CPU 和内存**，造成系统瓶颈 |
| 协议复杂 | TCP 协议本身的复杂性带来**额外的延迟和耗损** |

**RDMA 的补救方式（两层）**：

| 层面 | 做法 |
|---|---|
| 软件层面 | 引入**新的传输协议 SDP** 代替 TCP |
| 硬件层面 | 使用**支持 SDP 协议的特殊网卡** |
| 语言支持 | **Java 7 开始正式支持**该协议 |

> [!note] 核心考点
> RDMA 的价值在于**绕过内核数据复制 + 减少 CPU 参与**——这正是后来高性能 RPC（包括 Ice 追求的高性能）在传输层要解决的问题。
> 记法：TCP = 「复制 + CPU 参与 + 协议复杂」；RDMA = 「SDP 协议 + 专用网卡」。

#### 1.2 经典 J2EE 分布式系统的组件更替

| 经典 J2EE 组件 | 被什么取代 | 说明 |
|---|---|---|
| **RMI** 方法 | **[[RPC]]** | 远程方法调用让位于更通用的远程过程调用 |
| **JNDI** | **[[Zookeeper]]** | 命名与目录服务让位于分布式协调/注册中心 |
| **Java 消息队列** | **更先进的分布式消息队列**（如 Kafka/RocketMQ 一类） | 单机/单语言 MQ 被分布式 MQ 取代 |

**两个趋势（本章真正的结论）**：

1. **更强调松耦合和实时设计，异步消息传输机制被广泛使用**。
2. **基础中间件倾向于多语言支持**。

> [!warning] 易错点
> 别把这两条只当成"技术名词替换表"。第 2 条「多语言支持」才是 Ice 的直接立身之本——Ice 的 **Slice** 契约语言、C++/Java/.NET/Python/JS 多语言实现，正是这一趋势的产物。

---

### 第 2 章 启程

> [!abstract] 本章主线
> 从「Ice 是什么」→「Ice 的概念与原理（Object / Proxy / Location Service）」→「搭环境」→「Slice 语言」→「HelloWorld 全代码」。
> 本章是全书的**地基章节**，后面所有内容都建立在 `Ice Object ↔ Servant ↔ Object Adapter ↔ Proxy` 这组关系上。

#### 2.1 Ice 是什么

##### 2.1.1 Ice 的定位：继承 CORBA 血统，去掉 CORBA 的复杂

| 维度 | 说明 |
|---|---|
| 本质 | **面向对象的分布式系统中间件** |
| 血统 | **继承了 **CORBA** 的一些血统**，但**精简了 CORBA 的复杂功能** |
| 达到的目标 | **语言中立、平台中立、高效通信** |
| 避开的坑 | **没有 CORBA 的复杂和各种兼容性问题** |
| 创新特性 | ① **统一的通信协议和底层框架**；② **增加 UDP 传输调用的支持**；③ **同时支持异步调用和 SSL 安全调用** |

> [!note] 记忆锚点
> Ice 相对 CORBA = 「**保留跨语言中立，砍掉复杂度**」+「**加 UDP、加异步、加 SSL**」。这三"加"是高频考点。

##### 2.1.2 Slice：与语言无关的服务契约

- Ice 用 **与具体编程语言无关的中立语言 **Slice**（Specification Language for Ice）** 来描述**服务之间的合约**，用于描述应用所使用的**类型和对象接口**。
- 关键点：**Slice 独立于实现语言**，所以**客户端采用的语言与编写服务所用的语言没有任何关系**。

##### 2.1.3 语言与平台支持

| 类别 | 支持范围 |
|---|---|
| 语言 | **C++、.NET、Java、Python、JavaScript** 等 |
| 平台 | **PC、移动设备、Linux、Windows、iOS、Android** 等 |

##### 2.1.4 核心问题：RPC 的关键特性（六条，必背）

| # | 特性 | 展开 |
|---|---|---|
| ① | **多语言 RPC 通信** | Ice 服务端可以用几种语言开发：**Java、.NET、C++、Object-C、Python** |
| ② | **高性能 RPC 调用** | — |
| ③ | **多种调用形态** | 支持**传统 RPC 调用、异步调用、批量发起请求**；传输支持 **TCP、UDP** |
| ④ | **安全通信** | 支持 **SSL 插件** |
| ⑤ | **多平台** | — |
| ⑥ | **高可用与弹性** | 支持**注册表主从备份**、**无单点故障**、**服务器按需启动**、**随时扩容** |

> [!warning] 易错点：多语言 ≠ 联调容易
> 原文明确点破行业痛点：**开发服务容易，让多种语言一致地调用服务并联调通过不容易**。
> 即使对 **SOAP 和 REST 接口**也一样——除非把一个**编译好的客户端代码发给对方**，否则就会变成「**一次开发，到处联调**」，形成**平台开发噩梦**。
> 这正是 Ice 用 Slice 生成各语言客户端代码要解决的真实问题。

##### 2.1.5 Ice 平台的功能划分（三大部分，必背）

| 部分 | 组成 | 说明 |
|---|---|---|
| ① **Slice 工具** | `slice2java` / `slice2cpp` / `slice2py` … | 把 Slice 语言定义的服务接口**编译成各种语言的实现代码**，属于**开发环境**的一部分 |
| ② **Ice 容器和命令** | **IceGrid、Ice Registry、Ice Node、Ice Admin** 等 | 命令用于**启动、管理 IceGrid**；需要在运行 Ice 服务的机器上**选择性部署其中几个组件**（不是全装） |
| ③ **Ice 运行库** | 一组 API 库 | **不同语言有不同实现**：Java → **JAR 文件**，C → **.so 文件**；这些运行库**必须被 Ice 服务端程序和客户端程序所调用**，以实现 Ice 内部通信 |

> [!note] 三件套记法
> **开发时**用 Slice 工具；**部署时**用 IceGrid 三命令（Registry / Node / Admin）；**运行时**两端都要链接 Ice 运行库（Java 只需一个 `Ice.jar`）。

##### 2.1.6 Ice 平台的开发流程（六步，必背）

1. **分析和设计系统的服务**：采用**面向服务的微服务架构**进行系统分析和设计，确定系统服务单元。
2. **服务接口定义**：采用 **Ice Slice 语言**对服务接口定义，并用工具**编译成需要的开发语言**，得到**服务端和客户端骨架代码**。
3. **服务端业务逻辑实现**：**填充骨架代码**。
4. **编写 IceGrid 的服务描述文档**：类似 J2EE 的 **`web.xml`**。
5. **打包并部署**：打包代码并部署到各个 **Ice Node** 上，启动 IceGrid，借助 Ice 工具**发布服务描述文档 `xxxgrid.xml`**，服务端工具完成。
6. **编写客户端代码**。

> [!tip] 类比记忆
> IceGrid 服务描述文档（`.xml`）≈ J2EE 的 `web.xml`；Ice Node ≈ 应用服务器实例（Tomcat 节点）；Ice Registry ≈ 注册中心（Zookeeper / Eureka）。

#### 2.2 Ice 的概念和原理

> [!abstract] 本节主线
> 四个核心概念：**Ice Object（服务端抽象） → Object Adapter（宿主） → Servant（具体实现） → **Proxy**（客户端代理）**，外加 **Location Service** 提供寻址。

##### 2.2.1 Ice Object

**Ice Object 的三条特性**：

| # | 特性 | 说明 |
|---|---|---|
| ① | **拥有对象标识符 Object Identity** | 用于区别其他对象；Ice 对象模型中要求 **对象标识符全局唯一**，即**没有任何两个对象的标识符相同** |
| ② | **可对客户端进行应答** | 它**可以位于本地进程的地址空间，也可位于远程地址空间**（位置透明） |
| ③ | **由一个或多个接口组成** | 其中**一个接口是主接口**（此对象区别于其他对象的特质），**其余接口称为 Facet** |

**Ice Object → Servant 的具体化**：

- 一个 **Ice Object 在服务端具体化为一个 Servant 实例**——即用编程语言**实现了 Slice 接口并新建的某个对象**就是一个 **Servant**。
- 把 Ice Object 与 Servant 关联起来的东西是 **Object Adapter**，它是 **Ice 运行时框架与用户应用程序代码之间的边界点**。

**Object Adapter 的三大功能**：

| # | 功能 | 说明 |
|---|---|---|
| ① | **提供一个或多个通信端点（Transport Endpoint）** | 客户端通过这些端点中的某一个**连接到一个具体的 Ice Object**；一个 Endpoint 由**服务端所使用的通信协议、IP 地址、端口**等信息组成 |
| ② | **绑定一个或多个 Servant** | 每个 Servant 与一个 Ice Object 映射；把客户端对 Ice Object 的**请求派发到映射的 Servant** 上，并完成请求流程的处理（**包括底层通信**） |
| ③ | **协助生命周期管理** | 消除 Ice Object 与 Servant 在**启动和销毁过程中可能存在的竞争问题** |

> [!note] 核心结论
> **很多时候可以把 Object Adapter 与其上绑定的 Ice Object 等价看待**：Object Adapter 是 Ice Object 的**宿主**，不但提供 Ice Object 的**访问地址（endpoint）**，还**负责请求转发流程**。

##### 2.2.2 Ice Proxy

**Proxy 是 Ice Object 在客户端的代表**：客户端用来访问远程某个 Ice Object 的**本地代理**，**Proxy 存在于客户端进程中**。

**客户端调用远程方法时，Ice 运行期的客户端代码完成的 5 步**：

1. **定位远程对象 Ice Object**
2. 如果 Ice Object 所在的 Servant 处于**关闭状态**，则**自动激活此 Servant**，并激活远程对象
3. 将**方法的入参通过 socket 传输到远程对象**
4. **等待调用完成**
5. 将**方法的出参返回给客户端**；若发生异常则**抛出调用异常**

**Proxy 携带的重要信息（四条）**：

| # | 信息 | 说明 |
|---|---|---|
| ① | **远程 Server 的地址信息** | — |
| ② | **对象标识 object identity** | 用来定位 Ice Object |
| ③ | **可选的 Facet 标识符** | 用来确定引用 Ice Object 的**哪一个接口** |
| ④ | **字符串化描述** | 一个具体 Proxy 可用一个**包含 Endpoint 信息的字符串**描述，如 `SimplePritnter:default -p 10000` |

**Endpoint**：可理解为一个**访问地址**，service 通过这个定义的 endpoint **监听客户端的请求**。Ice 中 Endpoint 有 **UDP 或 TCP** 两种，**一般使用 TCP**。

**Direct Proxy vs Indirect Proxy（高频考点）**：

| 类型 | 定义 | 写法 | 备注 |
|---|---|---|---|
| **Direct Proxy** | **直接绑定某个远端 Object 的访问地址** | `SimplePritnter:default -p 10000` | 地址硬编码在 Proxy 里 |
| **Indirect Proxy（写法一）** | 直接引用**远程对象的标识符** | `SimplePritnter` | 该对象**必须被定义为 Well-Known Object** |
| **Indirect Proxy（写法二）** | 访问**绑定到某个 ObjectAdapter 上的某个对象** | `SimplePritnter@PrintAdapter` | **不需要** Ice Object 为 Well-Known Object |

> [!warning] 易错点
> Indirect Proxy **没有远程对象的具体地址信息**，因此**必须借助寻址服务 Location Service 来获取相应 Ice Object 的通信地址**。没有 Location Service，间接代理就是死字符串。

##### 2.2.3 Location Service

- 它**利用 Ice 的注册表（Registry）实现「Object Identity → Endpoint」的查询服务**；这个查询服务以及相关的 API 组成了 Ice 的 **Location Service 组件**。
- Ice 的**注册表里保存了 Ice Object、Object Proxy、Server 等相关信息**，属于 **IceGrid 体系的重要组成部分**。

> [!note] 架构洞见
> 原文点明：**这种注册表组件也是绝大多数分布式系统的关键组件之一**——与 [[Zookeeper]]、Eureka、Consul、Nacos 在各自体系中的角色同构。

**在 IceGrid 分布式框架下的调用流程（三步，必背）**：

1. 客户端发起对远程 Ice Object 的方法 `InitialOp` 的调用。
2. **客户端寻址**：Indirect Proxy 向 **Location Service** 发出查询命令 → Location Service 从**注册表 Registry** 中获取对应 Object 的地址信息并返回。
3. 客户端 Ice Proxy **直接跟远程对象建立通信连接**，实现调用。

> [!note] 为什么叫"间接"
> 只有**第 2 步走注册中心**，第 3 步的**真实数据流量是客户端与服务端直连的**——注册中心不在数据通路上。这与大多数现代微服务注册中心的模型一致。

**关键收益**：在 IceGrid 这种分布式框架下，**所有 Proxy 都是 Indirect 的**，从而**实现了负载均衡和故障恢复机制**。

##### 2.2.4 总结

**服务端概念归属（一张图）**：

| 概念 | 归属 | 说明 |
|---|---|---|
| **Ice Object** | 服务端 | 抽象对象，位于一个 **Ice Server** 中 |
| **Object Adapter** | 服务端 | Ice Object 的宿主 |
| **Servant** | 服务端 | 具体实现类的实例 |
| **Ice Server** | 服务端容器 | 通常是一个 **IceBox 进程** |
| **ASM（Active Servant Map）** | 服务端 | 一张 **Object Identity → Servant 的查询表（Lookup table）**，即 **Ice Object 到 Servant 的映射表** |

- 当客户端在某个 Endpoint **发起对某个 Ice Object 的请求时，由 ASM 定位具体 Servant**。

> [!note] 记忆锚点：ASM
> **ASM = Active Servant Map = Identity → Servant 的查找表**。它是"请求派发"这一动作的实际执行依据。与客户端侧的 Proxy 是**对偶关系**：Proxy 解决"去哪找"，ASM 解决"找到后交给谁"。

**Replication（复制）**：

- 定义：让 **Object Adapter "拥有" 多个访问地址**。
- 目标：**在多个机器上部署相同的 Server**，实现**服务的负载均衡和容错**。
- 效果：**当其中一台机器宕机，客户端仍可正常访问其他机器**。

```text
# 具备 Replication 功能的 Proxy 字符串写法（含两个 endpoint）
SimplePritnter:tcp -h server1 -p 10001:tcp -h server2 -p 10002
```

> [!warning] 易错点：Replication 与 Indirect Proxy 不是一回事
> - **Replication**：Proxy 里**显式写死多个地址**（上面的字符串），客户端自己挑一个可用的。
> - **Indirect Proxy**：Proxy 里**一个地址都没有**，靠 **Location Service** 动态解析。
> 两者都能容错，但**地址是从哪来的**完全不同。

#### 2.3 搭建 Ice 环境

1. **设置 Ice 的安装目录到 `Path`**，执行 `slice2java -v` **能正常显示版本号**即安装成功。

```bash
slice2java -v      # 校验 Ice 安装与 Slice 编译器是否可用
```

2. **Eclipse 中使用 Ice For Eclipse 插件**：

| 步骤 | 操作 |
|---|---|
| ① 作用 | 负责把 **Slice 文件自动编译成 Java**；在 Eclipse 中**修改 slice 文件并保存，java 文件通过该插件自动生成** |
| ② 下载 | `http://www.zeroc.com/donwload/eclipse` |
| ③ 配置 | 在 **Preference 中设置 `IceHOME` 环境变量** |
| ④ 启用 | 建立一个 Java 工程，**右键单击 → 找到 `Slice2Java` → `Add Slice2Java builder`** |
| ⑤ 依赖 | 项目依赖**只有一个 `Ice.jar`** |

> [!tip] 环境最小集
> 命令行：`slice2java` 可用；IDE：装插件 + 设 `IceHOME` + Add Builder；依赖：`Ice.jar` 一个 JAR 足矣（这就是 2.1.5 说的"运行库"）。

#### 2.4 掌握 Ice（Slice 语言）

> [!abstract] 本节主线
> Slice 的类型系统：**基本类型 → 常量 → 复合结构（enum / struct / sequence / dictionary）→ interface → out 参数 → idempotent → exception → #include**。

##### 2.4.1 Slice 的基本数据类型

| 类型 | 说明 |
|---|---|
| 布尔 | `bool` |
| 字节 | `byte` |
| 短整型 | `short` |
| 整数 | `int` |
| 长整型 | `long` |
| 浮点数 | `float` |
| 实数 | `double` |
| 字符串 | `string` |

> [!warning] 易错点：不要用 string 传文件
> **一般不宜用 `string` 作为文件传输这样的接口，因为可能导致溢出**，应该**分批传递文件内容**。
> 这是一个非常实战的坑：文件是二进制大对象，`string` 既不安全也不高效，应改用 `sequence<byte>` 分片传输。

##### 2.4.2 Slice 常量

```slice
const bool   AppendDefault = true;
const string AppendDefault = "test";
const double PI            = 3.14;
```

> [!note] 原文矛盾标注
> 原文示例中 **`AppendDefault` 这个常量名被使用了两次**（一次 `bool`、一次 `string`）。在真实 Slice 中**同名常量不可重复定义**，此处应理解为"分别演示两种常量写法"的两个独立示例，而非可同时编译的一段代码。

##### 2.4.3 Slice 复合结构（四种）

| 类型 | 类比 | 示例 |
|---|---|---|
| **`enum`** 枚举 | Java `enum` | `enum Fruit {Apple, Pear, Orang}` |
| **`struct`** 结构体 | 类似 **JavaBean** | `struct TimeOfDay { short hour; double second; }` |
| **`sequence`** 集合 | List；支持**集合类型和基本类型的集合** | `sequence<Fruit> FuritP;` |
| **`dictionary`** 映射 | 类似 **Java `HashMap`** | `dictionary<long, Employee> em` |

**enum 的两种写法（可显式赋序号）**：

```slice
enum Fruit {Apple, Pear, Orang}        // 隐式顺序
enum Fruit {Apple=5, Pear=3, Orang=1}  // 显式赋值
```

**enum 的工程价值**：**用来约束参数的范围非常好**——保证客户端**只能传递预先定义好的这些枚举值**，从而**避免服务端再次验证**。

##### 2.4.4 struct 的两条限制

> [!warning] 易错点 1：struct 不能嵌套定义
> Slice 中 **struct 内部不能再定义 struct**。错误写法：
>
> ```slice
> struct TwoPoints {
>     struct Point {   // ❌ 不允许：struct 嵌套定义
>         ...
>     }
>     ...
> }
> ```
>
> 改为**先定义内层、再引用**：
>
> ```slice
> struct TwoPoints {
>     Point coord1;
>     Point coord2;
> }
> struct Point {
>     ...
> }
> ```

> [!note] 补充
> **struct 里面的数据类型可定义默认值**。

##### 2.4.5 dictionary 的 key 限制

- **dictionary 的 key 类型有限，只能是"等价于"整数类型的数据类型**，包括 **`byte`、`short`、`int`、`long`、`bool`、`string`** 等。

> [!warning] 易错点
> 不能用 `struct`、`sequence`、浮点类型（`float`/`double`）作为 `dictionary` 的 key。value 类型无此限制（如 `dictionary<long, Employee>` 里 value 是 struct）。

##### 2.4.6 用 interface 定义接口

```slice
struct TimeOfDay {
    short hour;
    short minute;
    short second;
};

interface Clock {
    TimeOfDay getTime();
    void      setTime(TimeOfDay time);
}
```

- 一个 **Ice Object 可由一个主要接口和多个次要接口**（次要接口即 **Facet**，见 2.2.1）组成。

##### 2.4.7 Out Parameter（出参模式）

- Slice 支持 **Out Parameter 模式**，即**可在方法中修改入参（Map 或 Object）的值**。
- 做法：**参数增加 `out` 修饰符**。

```slice
void test(out TimeOfDay preStart);
```

> [!note] 与 Java 对比
> Java 没有出参语义（对象引用修改虽可行但语义模糊）。Slice 用 `out` 关键字**在契约层面显式声明"这个参数会被写回"**，多语言映射时各语言都能正确表达（Java 侧会映射成 holder 类）。

##### 2.4.8 idempotent 关键字（幂等）

- 在接口的方法中**增加 `idempotent` 关键字**，表示**该接口方法是幂等的，即调用 1 次和 2 次结果一样**（例如**查询**都是幂等的）。
- **收益**：让 Ice 更好地实现「**自动故障恢复**」机制。

**自动故障恢复的逻辑（原文推导，必背）**：

1. 在某个 Ice Object 调用失败的情况下，**无法区分是否已经调用过**。
2. 但**如果是因为网络错误导致没有正确返回结果**，Ice 会**再次调用有 `idempotent` 修饰的方法**，**透明恢复故障**。
3. **在客户端看来调用正常**。

> [!warning] 易错点：幂等标记错了会出大事
> `idempotent` **只能用于真正的幂等操作**（查询、读取、按主键覆盖写）。
> **绝对不能**给"扣款""下单""自增计数"这类非幂等方法加 `idempotent`——否则网络抖动时的自动重试会造成**重复扣款 / 重复下单**。

##### 2.4.9 异常定义

```slice
exception Error();        // 空异常

exception RangeError {    // 带成员的异常
    TimeOfDay preStart;
    ...
};
```

> [!note] 注意
> 原文第二处写作 `excpetion`（拼写有误），正确关键字是 **`exception`**。

##### 2.4.10 #include 与风格取向

- 通过 **`#include`** 可将其他文件的数据对象引入。
- Slice **融入 Java 和 C 的风格**，因为**这两种语言使用人数最多**。

> [!tip] 记忆锚点
> Slice 语法刻意做成 Java/C 混合风格（`module { }` 大括号 + `#include` 预处理 + `const` 常量），目的就是**降低 C++/Java 程序员的学习成本**。

#### 2.5 HelloWorld

> [!abstract] 本节主线
> 完整闭环：**写 `.ice` → 生成代码 → 读生成代码的类图 → 写 Servant → 写服务端启动器 → 写客户端**。

##### 2.5.1 定义 Slice 文件

在 Slice 文件夹里添加 `myservice.ice`：

```slice
module demo {
    interface MyService {
        string hellow();
    };
};
```

- **`module` 表示模块**，即 `MyService` 属于模块 `demo`；**这里的 module 和 Java 的 package 对应**。
- 如果需要把代码生成在 `com.my.demo` 包下，在 module 前加元数据指令：

```slice
[["java:package:com.my.demo"]]
module demo {
    ...
};
```

- Slice 插件会**自动编译**，最后在 **`generated` 目录**下生成代码。

##### 2.5.2 服务端生成代码的类图（读懂它 = 读懂 Facet 内幕）

```text
Ice.Object (interface)
        ↑
        ↑                                  |----> MyServiceOperations
        ↑                                  |
   MyService (interface)-------------------|
        ↑                                  |
        ↑                                  |----> MyServiceOperationsNC
        ↑
   _MyServiceDisp (Class)
```

| 类 / 接口 | 角色 |
|---|---|
| `Ice.Object` | 顶层接口 |
| `MyService` | Slice 里定义的接口生成物 |
| **`MyServiceOperations`** | 声明 Slice 接口中定义的方法（本例 `hellow`）；带 **Ice 特定语义**的操作接口 |
| **`MyServiceOperationsNC`** | **NC = Non-Collocated**；同样声明了 `hellow`，用于非本地调用路径 |
| **`_MyServiceDisp`** | **需要继承的服务端代码骨架 —— servant 对象对应的抽象类** |

> [!note] 核心考点：为什么把方法"分离在接口本身之外"
> 原文明确：**在 Ice 里把接口的方法分离在接口本身之外**（放在 `MyServiceOperations` / `MyServiceOperationsNC`）。
> 好处：**可以很容易地为一个服务增加其他接口作为 Facet**——这就是 **Facet 的实现内幕**。
> 换句话说，2.2.1 中"一个 Ice Object = 主接口 + 多个 Facet"在代码层面就是靠这种"方法外置到 Operations 接口"实现的。

##### 2.5.3 客户端生成代码的类图

```text
MyServiceProxy (interface) ------------> Ice.ObjectProxy (interface)
        ↑
        ↑                                          MyServiceDelM (interface)
        ↑                                                  ↑
MyServiceProxyHelper (Class) ---------> MyServiceDelD (Class)
```

| 类 / 接口 | 角色 |
|---|---|
| `Ice.ObjectProxy` | 通用代理顶层接口 |
| `MyServiceProxy` | 本服务的代理接口 |
| **`MyServiceProxyHelper`** | **最终的 Proxy 类，可直接使用** |
| `MyServiceDelM` / `MyServiceDelD` | **Del = Delegate**，分别对应 **M（Marshaled / 本地直调路径）** 与 **D（远程代理路径）** 的委托实现 |

**关键 API**：

```java
// 将一个 Proxy 引用直接转换为 MyService 服务的 Proxy 对象
public static MyServicePrx checkedCast(Ice.ObjectPrx __obj)
```

##### 2.5.4 服务端实现类（Servant）

`MyServiceImpl` 继承 `_MyServiceDisp`，返回 `"Hello world"` —— **该类不是自动生成的**：

```java
package service;
// ...
public class MyServiceImpl extends _MyServiceDisp {
    @Override
    public String hellow(Current _current) {
        return "hello world";
    }
}
```

##### 2.5.5 服务端启动器（ASM + ObjectAdapter + Endpoint）

> [!note] 标准四步
> ① 新建 `MyServiceImpl` 实例（**即 Servant 对象**）→ ② 用一个**唯一 ID（Ice Object Identity）**将其关联到 Ice Object 上（**ASM 过程**）→ ③ 绑定到**一个 Object Adapter** 上 → ④ 客户端通过该 Object Adapter 提供的 **Endpoint 通信端口**与这个 Servant 远程通信。

```java
public class MyServerStarter {
    public static void main(String[] args) {
        int status = 0;
        Ice.Communicator ic = null;
        try {
            // 初始化 Communicator 对象，args 可传入初始化参数，如连接超时、客户端连接池数量等
            ic = Ice.Util.initialize(args);
            // 创建名为 MyServiceAdapter 的 ObjectAdapter，使用缺省通信协议（TCP/IP 端口 10000 的请求）
            Ice.ObjectAdapter adapter =
                ic.createObjectAdapterWithEndpoints("MyServiceAdpater", "default -p 10000");
            // 实例化一个 MyService 服务对象（servant）
            MyServiceImpl servant = new MyServiceImpl();
            // 将 Servant 增加到 ObjectAdapter 中，并关联到 ID 为 MyService 的 Ice Object
            adapter.add(servant, Ice.Util.stringToIdentity("MyService"));
            // 激活 ObjectAdapter
            adapter.activate();
            // 让服务在退出之前，一直持续对请求的监听
            ic.waitForShutdown();
        } catch (Exception e) {
            // ...
        } finally {
            if (null != ic) {
                ic.destroy();
            }
        }
    }
}
```

| API | 作用 |
|---|---|
| `Ice.Util.initialize(args)` | 初始化 **Communicator**；`args` 可传**连接超时、客户端连接池数量**等初始化参数 |
| `ic.createObjectAdapterWithEndpoints(name, endpoints)` | 创建 ObjectAdapter 并**绑定监听端点**（此处 `default -p 10000`） |
| `Ice.Util.stringToIdentity("MyService")` | 生成 **Ice Object Identity** |
| `adapter.add(servant, identity)` | **ASM 写入**：把 Servant 与 Identity 关联起来 |
| `adapter.activate()` | 激活 Adapter，开始监听 |
| `ic.waitForShutdown()` | 阻塞主线程，持续监听请求 |
| `ic.destroy()` | 释放资源（**必须放在 finally**） |

> [!note] 核心考点：Communicator
> **Ice Communicator 对象负责网络通信、实现 RPC 调用。在 Ice 中，无论客户端还是服务端，都是通过该对象进行底层工作。**
> 它是 Ice 运行时的**主入口 / 资源根**，所有 Adapter、Proxy 都由它创建，最后统一 `destroy()`。

> [!warning] 易错点
> 原文代码里 Adapter 名写成 `"My\tServiceAdpater"`（含制表符且 `Adpater` 少一个 `t`）——这是**排版导致的笔误**，实际应为一个连续字符串，如 `"MyServiceAdapter"`。命名不影响功能，但**字符串中间的空白字符会导致 ObjectAdapter 名字异常**。

##### 2.5.6 客户端实现

```java
public class MyClient {
    int status = 0;
    Ice.Communicator ic = null;
    try {
        // 初始化通信
        ic = Ice.Util.initialize(args);
        // 传入远程服务单元的名称、网络协议、IP 以及端口，构造一个 Proxy 对象
        Ice.ObjectPrx base = ic.stringToProxy("MyService:default -p 10000");
        // 通过 checkedCast 向下转型，获取 MyService 接口的远程引用，
        // 并同时检测根据传入的名称获取的服务单元是否为 MyService 的代理接口
        MyServicePrx prxy = MyServicePrxHelper.checkedCast(base);
        if (prxy == null) {
            throw new /* ... */;
        }
        // 调用服务方法
        String rt = prxy.hellow();
    } catch (Exception ex) {
        // ...
    } finally {
        if (null != ic) {
            ic.destroy();
        }
    }
}
```

**两个关键 API 的语义**：

```java
// 1. 把一个带有 Endpoint 和 Object Identity 的字符串转换成一个 Proxy 对象
Ice.ObjectPrx base = ic.stringToProxy("MyService:default -p 10000");

// 2. 把一个通用 Proxy 对象转换为具体 Proxy 对象；
//    它通过一次【远程调用】来判断目标是否真的是自己所代理的 Object
MyServicePrx prxy = MyServicePrxHelper.checkedCast(base);
```

> [!warning] 易错点：`checkedCast` 是一次远程调用
> `checkedCast` **不是**本地类型强转，它会**向远端发起一次 `ice_isA` 探测**，确认目标对象确实实现了该接口：
> - 目标存在且类型匹配 → 返回具体 Proxy；
> - 目标不存在或类型不匹配 → **返回 `null`**（所以**必须判空**，原文代码里有 `if (prxy == null) throw ...`）。
> 若不想付这次远程调用代价，可用 **uncheckedCast**（不校验，首次真实调用时才报错）。

> [!question] 本章自测
> 1. Ice 相对 CORBA 保留了什么、砍掉了什么、增加了哪三个特性？
> 2. Object Adapter 的三大功能是什么？ASM 是什么表？
> 3. Direct Proxy 与 Indirect Proxy 的两种写法分别是什么？哪种需要 Well-Known Object？
> 4. IceGrid 下 Indirect Proxy 调用的三个步骤是什么？数据流量经过 Registry 吗？
> 5. Slice 的四种复合类型是哪些？`dictionary` 的 key 有哪些限制？
> 6. 为什么 Slice 的 `struct` 不能嵌套定义？应如何改写？
> 7. `idempotent` 的作用与风险分别是什么？
> 8. 为什么 Ice 要把接口方法外置到 `MyServiceOperations`？
> 9. `checkedCast` 与 `stringToProxy` 各自的职责是什么？`checkedCast` 返回 null 说明什么？
> 10. Communicator 在客户端和服务端各扮演什么角色？

---

### 第 3 章 Ice 探险之旅

> [!abstract] 本章主线
> 从「一次 RPC 调用的内部细节」→「用 **IceBox** 托管服务」→「Ice Registry 注册中心」→「**IceGrid** Node」→「IceGrid 实战（XML 部署 + 负载均衡）」。
> 一句话：**第 2 章让你跑起来，第 3 章让你"分布"起来**——把单机服务变成可注册、可发现、可负载均衡、可按需启动的网格。

#### 3.1 Ice RPC 调用详解

##### 3.1.1 示例服务：在线预订图书

以**虚拟的在线预订图书服务**为例，`service.ice` 内容如下：

```slice
[["java:package:com.hp.tel.ice"]]
module book {
    struct Message {
        string name;
        int    type;
        bool   valid;   // 是否由库存
        double price;
        string content;
    };
    interface OnlineBook {
        Message bookTick(Message msg);
    };
};
```

| 要素 | 值 |
|---|---|
| 服务接口名 | **`OnlineBook`** |
| 所属模块 | **`book`**（生成到 `com.hp.tel.ice` 包） |
| 提供方法 | **`bookTick`**，传入 `Message` 结构体作为参数 |

> [!warning] 易错点：有返回值 vs 无返回值
> **类似这种"有返回值"的 RPC 调用能代表 RPC 调用是否成功；没有返回值的调用则无法判断**，因为**消息发出去以后可能在远端服务器端处理失败**。
> 这是 RPC 设计的通用原则：**需要确认处理结果时，务必让方法有返回值（或至少能抛异常）**，不要用 `void` 方法承载关键业务。

##### 3.1.2 生成的两个业务方法接口与 Ice.Current

生成的 Java 类中，**`_OnlineBookOperationsNC` 和 `_OnlineBookOperations`** 这两个接口是 `OnlineBook` 的**具体业务方法定义接口**。

```java
public interface _OnlineBookOperations {
    Message bookTick(Message msg, Ice.Current _current);
}
```

| 项目 | 说明 |
|---|---|
| **`Ice.Current`** | `_OnlineBookOperations` 在方法签名中**增加了 Ice 的内部对象 `Ice.Current`** |
| Current 内容 | **包括当前调用的网络连接等上下文信息** |
| `NC` 后缀 | **Non-Collocated**，不带 `Ice.Current` 的版本（供业务实现直接继承） |

> [!note] 核心考点：为什么设计成"根接口 + 若干业务方法接口"
> 通过**组合继承 `Ice.Object` 根接口与上述业务方法接口**的独特设计，`OnlineBook` **具备多重业务接口的独特能力**——即 Ice 中 **Facet** 的概念：**一个 Ice Object 有一个主接口及多个 Facet**。
> 这与 2.5.2 的结论完全一致：**把方法外置到 `*Operations*` 接口，正是为了让一个 Servant 能同时实现多套接口**。

##### 3.1.3 Dispatch 分发：RPC 服务端的一次完整调用

**`OnlineBookDisp`** 是实现了 `OnlineBook` 接口的抽象类，**完成了基本的 RPC 过程**；**Disp 代表 Dispatch，即调用分发**。

```java
public static Ice.DispatchStatus __bookTick(OnlineBook _obj,
                                            IceInternal.Incoming _inS,
                                            Ice.Current _current) {
    _checkMode(Ice.OperationMode.Normal, _current.mode);
    // IceInternal.Incoming 代表当前 RPC 请求的网络通道，从这里读取 RPC 方法传入的参数
    IceInternal.BasicStream _is = _inS.stratReadParams();
    // 构造具体参数对象
    Message msg = new Message();
    // 执行反序列化：把网络字节流变为具体的 Java 对象属性
    msg._read(_is);
    _inS.endReadParams();
    // 调用用户实现的 OnlineBook 具体业务接口（OnlineBookOperationsNC 的实现方法）
    Message _ret = _obj.bookTickt(msg, _current);
    // 将结果写回到 RPC 请求的网络应答报文中
    IceInternal.BasicStream _os = _inS._startWriteParams(Ice.FormatType.DefaultFormat);
    // 序列化调用结果，写入网络通道，等待发送给客户端
    _ret._write(_os);
    _inS._endWriteParams(true);
    // 完成调用
    return Ice.DispatchStatus.DispatchOK;
}
```

**七步流程（必背）**：

1. `_checkMode(Ice.OperationMode.Normal, _current.mode)` —— 检查操作模式
2. `_inS.stratReadParams()` —— 从 `Incoming` 网络通道**取读参数流**（`BasicStream`）
3. `new Message()` —— **构造空参数对象**
4. `msg._read(_is)` —— **反序列化**：网络字节流 → Java 对象属性
5. `_obj.bookTickt(msg, _current)` —— **调用业务实现**
6. `_ret._write(_os)` —— **序列化**结果写回应答流
7. `return Ice.DispatchStatus.DispatchOK` —— 完成分发

> [!note] 关键类
> - **`IceInternal.Incoming`** = 服务端侧的**请求上下文/网络通道**（读参数、写结果都通过它）。
> - **`IceInternal.BasicStream`** = Ice 的**底层字节流**（编解码载体）。
> - **`Ice.DispatchStatus`** = 分发状态枚举，正常完成返回 `DispatchOK`。

> [!warning] 原文笔误标注
> ① 原文方法名在 `__bookTick` 中调用的是 **`bookTickt`**（多一个 `t`），而 Slice 定义与客户端调用处写作 **`bookTick`** / **`bookTicket`**；统一以 Slice 契约中的 **`bookTick`** 为准。
> ② 原文注释写"`_ret._write(_os);` 反序列化调用结果"，方向写反：**`_write` 是序列化（写），`_read` 才是反序列化（读）**。
> ③ 原文 `stratReadParams` 应为 **`startReadParams`**。

##### 3.1.4 Message 对象的序列化与反序列化

```java
public void _write(IceInternal.BasicStream _os) {
    _os.writeString(name);
    _os.writeInt(type);
    // ...
}

public void _read(IceInternal.BasicStream _is) {
    name = _is.readString();
    type = _is.readInt();
    // ...
}
```

> [!note] 核心考点
> 生成代码为每个 `struct` 自动产出 **`_write` / `_read` 两个方法**，且**字段顺序与 Slice 定义严格一致**。
> 由此推出一条硬规则：**Slice 里 struct 字段的顺序就是线上协议的字段顺序**——**改动字段顺序 = 破坏线上兼容性**；新增字段只能追加在末尾。

##### 3.1.5 字节序：Little endian vs Big endian

| 概念 | 定义 |
|---|---|
| **Little endian（小端）** | **低序字节存储在物理内存起始地址** |
| **Big endian（大端）** | **高序字节存储在物理内存起始地址** |

- **Ice 使用 Little endian**；但 **Java 平台使用 Big endian**。
- 因此：**当在 Big endian 上运行 Ice 程序时，需要花费一定代价做转换**（但**转换代价小**）。

> [!warning] 易错点
> 别记成"Ice 用网络字节序（大端）"。**Ice 选了小端**，所以 Java（大端）侧每次编解码都要做一次字节序翻转——这是 Ice 在 Java 上的一点固有开销。

##### 3.1.6 客户端代理的两种实现：DelD 与 DelM

生成代码中有 `OnlineBook` 服务的客户端代理接口 **`_OnlineBookDel`**：

```java
public interface _OnlineBookDel extends Ice._ObjectDel {
    Message bookTick(Message msg,
                     java.util.Map<String, String> __ctx,
                     Ice.Instrumentation.InvocationObserver _obsv);
}
```

| 实现类 | 说明 |
|---|---|
| **`_OnlineBookDelD`** | **本地优化模式的调用代理，不涉及网络通信**（D = Direct，直调） |
| **`_OnlineBookDelM`** | **远程网络调用代理**（M = Marshaled，走编解码 + 网络） |

> [!note] 与 2.5.3 对照
> 第 2 章的类图里 `MyServiceDelD` / `MyServiceDelM` 与本节的 `_OnlineBookDelD` / `_OnlineBookDelM` 是**同一套机制**，只是服务名不同。**是否走 DelD 由 `IceBox.UseSharedCommunicator` 决定**（见 3.2.5）。

##### 3.1.7 客户端调用链与服务端响应链

```text
# 客户端发起调用
客户端  --->  _OnlineBookPrxHelper  --->  _OnlineBookDelM  --->  Outgoing

# 服务端响应
OnlineBookI  --->  _OnlineBookDisp  --->  Incoming
```

> [!tip] 排障技巧（原文原话，很实用）
> **当面对复杂流程时，搞清楚调用过程最简单的方法是：故意抛出一个异常，得到调用栈。**
> 这条对阅读任何 RPC 框架源码都适用——比读文档快得多。

#### 3.2 使用 IceBox

> [!abstract] 本节主线
> 第 2 章"用 Ice API 开发并启动服务"≈ J2EE 里**手写一个 Servlet**；**IceBox ≈ MVC 框架 / Tomcat**，把样板代码封装掉，让你只写业务。

##### 3.2.1 IceBox 是什么

| 类比 | 对象 | 说明 |
|---|---|---|
| 手写 Servlet | 用 Ice API 直接开发服务并启动 | 第 2 章的做法 |
| **MVC 框架** | **IceBox** | **把 servlet 的调用封装**，让我们**只需要关注业务代码** |
| **Tomcat** | **IceBox** | 只需写 N 个 Ice 服务代码，**用一个配置文件**定义需要加载的**服务列表、启动参数、启动次序**等必要信息，然后启动 IceBox |

- **配置方式**：Ice 使用 **UNIX 上通用的方式——属性配置文件（`.properties`）**进行配置，**而不是 XML**，**省去解析 XML 的时间**。
- **核心对象**：IceBox 会创建一个 **service manager 对象（`Ice.Admin`）**，这个对象**专门负责 loading 和 initializing 那些配置好了的服务**。

##### 3.2.2 让一个服务被 IceBox 托管

需要**引入 `IceBox.jar` 这个库**，并让服务的实现类**继承 IceBox 定义的 `Service` 接口**。该接口定义如下：

```java
// 服务启动方法：服务可在 start 操作中初始化自身
// —— 包括创建对象适配器（ObjectAdapter）和 servant
void start(String name, Ice.Communicator communicator, String[] args);

// 服务停止方法：在 stop 中收回所有被 service 使用的资源
void stop();
```

| 参数 / 方法 | 说明 |
|---|---|
| `name` | 来自服务的配置信息，作为服务名 |
| `args` | 来自服务的配置，**提供服务的配置参数** |
| `communicator` | **服务管理器为供服务使用而创建的 `Ice.Communicator` 对象** |
| `stop()` | 一般会使一个 ObjectAdapter 对象无效；也可对 ObjectAdapter 执行 **`waitForDeactivate`** 确保**所有未完成的请求在资源清理前得到处理** |

> [!warning] 易错点：共享 Communicator 时的资源销毁
> - **默认情况下，`stop()` 会销毁连同的 communicator 对象**。
> - **但当多个 service 使用共享的 communicator 对象时，需要明确指明只销毁 ObjectAdapter**——否则一个服务停止会**连带销毁其他服务共用的 Communicator**，导致同进程内其他服务全部失效。
> - 同理：**共享 Communicator 时，必须确保 ObjectAdapter 这类对象的名字是唯一的**（取决于服务配置，同一个 IceBox 服务器中的其他服务会共享该通信器实例）。

##### 3.2.3 Service 接口的第二重目的：服务"钝化"

- `Service` 接口**实际上是一个标准的服务生命周期管理接口**。
- 生命周期管理接口的**另一个目的是使服务"钝化"**：即**当服务器资源紧张时，运行的服务容器可选择性停止某些服务实例并将其从内存中暂时移除**，来达到**释放资源**的目标。
- **IceGrid 的按需启动（on-demand）功能，依赖 IceBox 的这个服务生命周期管理接口。**

> [!note] 承上启下
> 这是 3.2 与 3.5 的衔接点：**没有生命周期接口，就不会有"访问时才启动"的按需激活能力**。

##### 3.2.4 改造 OnlineBook 为 IceBox 托管服务

实现新的 `OnlineBookI2`，**继承 `IceBox.Service` 接口**：

```java
public class OnlineBookI2 extends _OnlineBookDisp implements Service {
    private ObjectAdapter _adapter;

    @Override
    public Message bookTickt(Message s, Current _current) {
        return s;
    }

    @Override
    public void start(String name, Communicator communicator, String[] args) {
        // 创建 objectAdapter，这里和 service 同名
        _adapter = communicator.createObjectAdapter(name);
        // 创建 servant 并激活
        Ice.Object object = this;
        _adapter.add(object, communicator.stringToIdentity(name));
        _adapter.activate();
    }

    @Override
    public void stop() {
        _adapter.destroy();
    }
}
```

> [!note] 核心变化
> | 对比项 | 第 2 章手写版 | IceBox 托管版 |
> |---|---|---|
> | Communicator | 自己 `Ice.Util.initialize()` | **由 Service Manager 传入** |
> | Adapter 名 | 硬编码 `"MyServiceAdpater"` | **用服务名 `name`**（`createObjectAdapter(name)`） |
> | Endpoint | 硬编码 `"default -p 10000"` | **写在配置文件里**（`Xxx.Endpoints=tcp -p ...`） |
> | Identity | 硬编码 `"MyService"` | **`communicator.stringToIdentity(name)`** |
> | 生命周期 | `waitForShutdown()` 自己阻塞 | **由 `start`/`stop` 托管** |

> [!warning] 原文笔误
> 字段声明写作 `private ObjectAdapter _adpater;`（少一个 `t`），而 `start` 里赋值的是 `_adapter`。**两者必须是同一个标识符**，以 `_adapter` 为准。

##### 3.2.5 IceBox 配置属性（两部分：服务定义 + 共用属性）

**A. 实例与就绪属性**

| 属性 | 示例 | 作用 |
|---|---|---|
| `IceBox.InstanceName` | `IceBox.InstanceName=MyAppIceBox 1` | 每个 IceBox 实例**指定一个可读的名字** |
| `IceBox.PrintServicesReady` | `IceBox.PrintServicesReady=MyAppIceBox 1` | **在所有服务初始化完成后，服务器打印 `"<token> ready"`**；若有脚本监测日志等待服务就绪，此特性有用（上例会输出 `MyAppIceBox1 ready`） |
| `IceBox.LoadOrder` | `IceBox.LoadOrder=serv1, serv2, serv3` | **确定多个 Ice 服务的启动先后顺序** |
| `IceBox.InheritProperties` | `IceBox.InheritProperties=1` | 继承 IceBox 进程的属性到各服务 |

**B. 本地调用优化：`UseSharedCommunicator`**

```properties
IceBox.UseSharedCommunicator.Hello=1       # Hello 是服务名称
IceBox.UseSharedCommunicator.Priter=1
IceBox.useSharedCommunicator.OnlineBook=1
```

- 作用：**当两个服务存在调用关系，又部署在同一个 IceBox 中**，则定义两者**使用同一个 Communicator 对象**，实现**服务本地调用的优化**。
- 效果：被定义为 `UseSharedCommunicator` 的服务之间的相互调用会**走优化调用逻辑**——该 Proxy 会选择 **`_OnlineBookDelD`** 作为代理类，即**直接内部调用**。
- **如果关掉该参数，会使用代理类 `_OnlineBookDelM`**（走网络）。

> [!note] 核心考点：为什么默认不开启？（必背）
> 原文给了两条理由：
> 1. **服务之间的调用通常并不频繁**——优化收益有限；
> 2. **这个优化是有限制的：对于服务方法的异步调用是不支持**——因此**没有默认开启**。
>
> 这是一个典型的"默认关闭是因为有功能退化"的设计权衡，与 3.1.6 的 DelD/DelM 直接对应。

> [!warning] 共享 Communicator 的副作用
> **在多个服务共享一个 Communicator（`IceBox.UseSharedCommunicator`）的情况下，这些服务共享同一个 SharedCommunicator 线程池。**
> → 一个服务把线程池打满，会**拖垮同进程内的其他服务**。这与 3.2.7 的 `ThreadPool.Server.SizeMax` 配置直接相关。

> [!note] 原文不一致
> 属性名在原文示例里出现了 **`UseSharedCommunicator`** 与 **`useSharedCommunicator`** 两种大小写写法。Ice 属性名**大小写敏感**，实际使用应与官方一致（首字母大写）。

**C. 管理服务组件（远程控制）**

```properties
# 配置 IceBox 的管理服务组件，使之能被远程控制；默认管理服务组件【关闭】
IceBox.ServiceManager.Endpoints=tcp -p 9999 -h localhost
```

**D. 每个服务的定义格式**

```properties
IceBox.Service.name=entry_point[--key=value] [args]
```

| 片段 | 含义 |
|---|---|
| `name` | 定义 service 的名字，**作为 `start` 方法的 name 参数，必须唯一** |
| `entry_point` | 该 service 的**完整类名**，**必须在 classpath 中找到** |
| `[--key=value]` | 作为 **property 属性**，用以构造 communicator，用来**更精确地控制每个 Ice 服务的性能调优**；也可用 **`--Ice.Config=xxx.cfg`** 方式**从服务的配置文件中加载参数** |
| `args` | 作为 `start` 方法的 `args` 参数传入，作为**启动参数** |

##### 3.2.6 一份完整的 IceBox 配置文件

```properties
# service properties
IceBox.InstanceName=MyAppIceBox 1
IceBox.InheritProperties=1
# 所有服务初始化完成之后打印 xxx ready
IceBox.PrintServicesReady=MyAppIceBox 1
# IceBox.serviceManager.Endpoints=tcp -p 9999 -h localhost

# performance properties
IceBox.ThreadPool.Server.Size=4
IceBox.ThreadPool.Server.SizeMax=100
IceBox.ThreadPool.Server.SizeWarn=40
IceBox.ThreadPool.Client.Size=4
IceBox.ThreadPool.Client.SizeMax=100
IceBox.ThreadPool.Client.SizeWarn=40

# for system stronger
Ice.ACM.Client=300
Ice.ACM.Server=300

# log and trace
# Ice.LogFile=iceserver.log
Ice.PrintStackTraces=1
Ice.Trace.Retry=2
Ice.Trace.Network=2
Ice.Trace.ThreadPool=1
Ice.Warn.Connections=1
Ice.Warn.Dispatch=1
Ice.Warn.Endpoints=1

# service define begin
IceBox.Service.MyService=service.MyServiceImpl prop1=1 prop2=2 prop3=3
IceBox.Service.SMSService=com.SMSServiceI2
MyService.Endpoints=tcp -p 10001 -h localhost
# OnlineBook.Endpoints=tcp -p 10000 -h localhost
# service end

# service load order（配置多个服务的先后顺序）
IceBox.LoadOrder=MyService
IceBox.UseSharedCommunicator.MyService=1
IceBox.UseSharedCommunicator.SMSService=1
```

**配置分组解读**：

| 分组 | 属性 | 说明 |
|---|---|---|
| 线程池（Server 侧） | `Size=4` / `SizeMax=100` / `SizeWarn=40` | 初始 4 线程，**最大 100**，**超过 40 时打印警告** |
| 线程池（Client 侧） | `Size=4` / `SizeMax=100` / `SizeWarn=40` | 同上，用于**本服务作为客户端去调用他人**的线程池 |
| **ACM（Active Connection Management）** | `Ice.ACM.Client=300`、`Ice.ACM.Server=300` | **活跃连接管理**，300 秒（秒级）无活动则关闭空闲连接 |
| 日志 | `Ice.LogFile=iceserver.log`（注释掉）、`Ice.PrintStackTraces=1` | 打印堆栈 |
| Trace | `Ice.Trace.Retry=2`、`Ice.Trace.Network=2`、`Ice.Trace.ThreadPool=1` | **网络/重试/线程池 的跟踪级别**（数值越大越详细） |
| Warn | `Ice.Warn.Connections=1`、`Ice.Warn.Dispatch=1`、`Ice.Warn.Endpoints=1` | 连接 / 分发 / 端点 的告警开关 |

> [!tip] 调优记忆法
> **`Size` = 初始，`SizeMax` = 上限，`SizeWarn` = 告警线**。三条一组，Server/Client 各一套。
> `SizeWarn=40` 的意义：**线程池扩张到 40 就开始告警**，让你在打满 `SizeMax=100` 之前发现问题。

**启动命令**：

```bash
# 若配置文件在 classpath 里
--Ice.Config=C:\project\TestIce\config.properties

# 否则用绝对路径
java -cp ".;C:\...\lib\*"  IceBox.Server --Ice.Config=config.properties
```

> [!note] 端口号
> 通过该配置文件启动后，会启动两个端口：**`9999` 为管理端口，业务端口见服务定义**（如 `MyService.Endpoints=tcp -p 10001`）。

> [!warning] 原文不一致标注
> 正文说"启动了两个端口，**9999 为管理端口，10000 为业务端口**"，但同节配置文件中 `MyService.Endpoints=tcp -p **10001**`，而 `OnlineBook.Endpoints=tcp -p 10000` 被**注释掉了**，且 `IceBox.ServiceManager.Endpoints` 一行也被注释。
> 即：**按给出的配置文件实际启动，并不会监听 9999 与 10000**。此处原文配置与结论不一致，**以配置文件实际内容为准**。

##### 3.2.7 IceBox 下的客户端代码

```java
public class MyClient {
    public static void main(String[] args) {
        int status = 0;
        Ice.Communicator ic = null;
        try {
            ic = Ice.Util.initialize(args);
            // 获取 OnelineBook 的远程代理
            Ice.ObjectPrx base = ic.stringToProxy("OnelineBook:default -p  10000");
            // 获取 OnelineBook 接口的远程引用，并同时检测根据传入的名称获取的服务单元
            // 是否为 OnelineBook 的代理接口，如果不是则返回 null
            OnlineBookPrx onlineBook = OnelineBookPrxHelper.checkedCast(base);
            if (onlineBook == null)
                throw new Error("Invalid proxy");
            // 调用服务方法
            Message msg = new Message();
            msg.name = "xxx";
            onelineBook.bookTicket(msg).content;
        } catch (Exception ex) {
            status = 1;
        } finally {
            if (null != ic)
                ic.destroy();
        }
    }
}
```

> [!warning] 原文笔误（"Oneline" vs "Online"）
> 原文客户端代码里服务名多处写作 **`OnelineBook`**（`Oneline` 少一个 `n`）：`stringToProxy("OnelineBook:...")`、`OnelineBookPrxHelper`、`onelineBook`。
> 而 Slice 契约里定义的是 **`OnlineBook`**。以 Slice 定义为准——**Proxy 字符串里的对象标识必须与 `adapter.add()` 时用的 Identity 完全一致，否则 `checkedCast` 返回 null**。

##### 3.2.8 多服务托管与 Endpoint 复用

再开发一个服务 `SMSService`，修改 `config.properties` 增加：

```properties
IceBox.Service.SMSService=com.SMSServiceI2
SMSService.Endpoints=tcp -p 10001 -h localhost
```

这样 IceBox 就**托管了两个服务**。

> [!question] 可否将多个不同服务绑定到同一个 Endpoint 上？
> **不建议。**
> **绑定同一个 Endpoint 只适用于：两个服务存在相互协作关系，并且共用同一个 Ice Adapter 实例的情况**——而这种情况**对 IceBox 来说不属于典型应用场景**。
> **通常每个服务会创建自己的 Adapter，并因此得到自己的 Endpoint。**

#### 3.3 Ice Registry

> [!abstract] 本节主线
> Registry = **服务注册表独立进程**（二进制文件持久化 + 主从同步）+ **Service Locator 服务端实现**。它是"客户端不用重启就能感知服务迁移"的根源。

##### 3.3.1 Ice Registry 是什么

| 特性 | 说明 |
|---|---|
| 形态 | **服务注册表组件，一个独立进程** |
| 存储 | **以二进制文件形式存储运行期 Ice 服务注册信息** |
| 高可用 | **支持主从同步**；**从节点可分担查询请求**，**类似 MySQL 读写分离功能**，并**防止单点故障** |
| 附带能力 | 依托 Registry，ZeroC 实现了 **Service Locator 服务组件** |
| Service Locator 本质 | 它是**一个标准的 Ice Object 服务对象**，**可以在 Ice 中调用这个服务**，从而解决**服务地址的查询问题** |
| 与客户端运行时结合 | Service Locator **与 Ice 客户端 Runtime 框架相互结合，实现了自动化的、透明的服务调用负载均衡功能** |
| 终极收益 | **服务部署位置变化可自动被客户端感知，客户端无需重启** |

> [!note] 与主流注册中心横向对比（本书体系 ↔ 通用体系）
> | 能力 | Ice | 通用对应 |
> |---|---|---|
> | 注册/发现 | **IceGrid Registry** | [[Zookeeper]] / Eureka / Nacos / Consul |
> | 地址查询 | **Service Locator**（标准 Ice Object） | Dubbo 的 Registry / k8s Service |
> | 主从同步 + 读分担 | Registry 主从 | ZK 集群 / Eureka Server 集群 |
> | 客户端透明负载均衡 | Locator + 客户端 Runtime | Ribbon / Dubbo LoadBalance |

##### 3.3.2 透明服务调用的实现机制

```text
Host: PC1                                    注册服务
        Registry  <--------------------------  Host: PC2
            Locator Service                          Node A
              ↑                                          Server X
              ↑ 查找服务
              ↑
          Client
```

**关键设计（高频考点）**：

- Registry 同时**实现了 Ice 的服务查询接口 Locator 的服务端逻辑**。
- **与大多数常规实现不同**：它**返回的不是包含服务访问地址的直接代理对象（direct proxy），而是返回一个间接代理（indirect proxy）**。
- 因此：**客户端第一次访问服务时，需要通过 Registry 再次查询此代理具体对应的服务 Endpoint 信息，然后建立其与服务之间的直接 TCP 通道**；**此后的服务访问就在这个直连通道上直接完成**。

> [!note] 核心结论：为什么这样设计
> 这个"**返回间接代理 → 客户端二次解析 → 直连**"的两段式设计，让 **Registry 与 Locator 同时满足了两个特性**：
> ① **位置透明**（服务换机器/换端口，客户端无感，地址每次都从 Registry 拿最新的）；
> ② **数据面不经过注册中心**（解析完就直连，Registry 不成为流量瓶颈）。
> 这与 2.2.3 的三步流程完全吻合。

> [!warning] 原文表述矛盾（显式标注）
> 原文写："它返回的是**不包含服务访问地址**的**直接代理对象(direct proxy)** ，而是返回一个间接代理(indirect proxy)"。
> 前半句按字面读会自相矛盾（"直接代理"却又"不包含地址"）。**结合后半句可知作者本意是：返回的不是 direct proxy，而是 indirect proxy。** 此处按 indirect proxy 理解。

##### 3.3.3 Registry 的配置文件（registry.cfg）

```properties
# registery config for icegrid
# 客户端通过 Endpoint 访问注册表
IceGrid.Registry.Client.Endpoints=tcp -p 4061
IceGrid.Registry.Server.Endpoints=tcp
IceGrid.Registry.Internal.Endpoints=tcp
IceGrid.Registry.AdminPermissionsVerifier=IceGrid/NullPermissionsVerifier
# registry 持久化文件存放目录 需要手工创建目录
IceGrid.Registry.Data=./registry
# 是否允许动态注册  生产关闭
IceGrid.Registry.DynamicRegistration=1
# Registry 进程不依赖其他进程，相反，每个 Node 上的服务、IceGrid 进程及客户端都需要和 Registry 通讯；
# 在配置文件中需要定义 Registry 的 Service Locator 访问地址
Ice.Default.Locator=IceGrid/Locator:tcp -h registryhost -p 4061
```

| 属性 | 说明 |
|---|---|
| `IceGrid.Registry.Client.Endpoints` | **客户端**访问注册表的端点，本例 `tcp -p 4061` |
| `IceGrid.Registry.Server.Endpoints` | **服务端**（Node/Server）访问注册表的端点 |
| `IceGrid.Registry.Internal.Endpoints` | **内部**（主从同步等）端点 |
| `IceGrid.Registry.AdminPermissionsVerifier` | 管理权限校验器；`IceGrid/NullPermissionsVerifier` = **不做权限校验** |
| `IceGrid.Registry.Data` | **注册表持久化文件存放目录**，**需要手工创建目录** |
| `IceGrid.Registry.DynamicRegistration` | **是否允许动态注册**；**生产环境应关闭** |
| `Ice.Default.Locator` | **Service Locator 的访问地址**，格式 `IceGrid/Locator:tcp -h <host> -p <port>` |

**启动命令**（用 Ice 安装后 `bin` 下提供的 `icegridregistry`）：

```bash
icegridregistry --Ice.Config=registry.cfg
```

> [!warning] 易错点
> ① `IceGrid.Registry.Data` 指向的目录**必须手工先创建好**，否则启动报错（3.4.3 的 Node 数据目录同理）。
> ② `Ice.Default.Locator` 这行**也是 Registry 自己的配置**——虽然 Registry 不依赖其他进程，但配置文件里仍需定义 Locator 地址，供 Node / Server / Client 使用。

##### 3.3.4 让 IceBox 与 Registry 联动（服务自动注册）

修改之前的 IceBox 配置文件，**增加**下述内容：

```properties
Ice.Default.Locator=IceGrid/Locator:tcp -h localhost -p 4061
OnlineBook.AdapterId=OnlineBookAdapter
SMService.AdapterId=SMSServiceAdapter
```

> [!note] 核心考点：AdapterId 是关键一步
> **服务的 `AdapterId` 定义是其中关键一步**。通过**明确指定每个服务的 AdapterId 名字**，就可以用 **`service@adapterId`** 这种 **Indirect 的 Endpoint 名字**方式来查询定位服务——**不管其具体绑定在哪个 TCP 端口**。

```java
// 查询 OnlineBook，不关心它绑定在哪个 TCP 端口
Ice.ObjectPrx base = communicator.stringToProxy("OnlineBook@OnlineBookAdapter");
```

**客户端同步改造**：

```java
String[] initParams = new String[] {"--Ice.Default.Locator=IceGrid/Locator:tcp -h localhost -p 4061"};
ic = Ice.Util.initialize(initParams);
Ice.ObjectPrx base = ic.stringToProxy("SMService@SMSServiceAdapter");
SMSServicePrx smsSvrPrx = SMSServicePrxHelper.checkedCast(base);
```

> [!note] 核心结论
> **引入 Registry 后，不管两个服务是否共用一个 Communicator，查找服务的代码都相同**——因为**引入了间接的 Endpoint 来定位**。
> 这正是 2.2.2 中 Indirect Proxy 第二种写法 `SimplePritnter@PrintAdapter` 的真实落地。

#### 3.4 IceGrid Node

> [!abstract] 本节主线
> Node = **跑在每台机器上的代理进程**：装 IceBox、启停服务、采集负载、听 Admin 指挥。

##### 3.4.1 IceGrid Node 的三个目标

| # | 目标 |
|---|---|
| ① | **负责 IceBox 的装载和启停** |
| ② | **采集主要的负载信息** |
| ③ | **执行控制器 IceGrid Admin 的指令** |

##### 3.4.2 IceGrid 整体的工作方式

- **IceGrid 类似一个容器**：启动后**按预先定义的配置文件加载其中的 IceBox**，并根据要求**启动和停止一个或多个 IceBox 进程**。
- 同时**定期采集底层主机的负载信息**，这些信息**用于基于主机负载的负载均衡算法调度**。
- Node **同时把自己的控制端口注册到 Registry 中**，**IceGrid Admin 控制器就可以对所有的 IceGrid Node 进行远程管理**。

| 要点 | 说明 |
|---|---|
| IceGrid 里可部署**多个 IceBox 实例** | 它们**都注册到 IceRegistry 中** |
| 这些实例可以是 | **同一个 IceBox 的多个实例进程**，也可以是**完全不同的一些 IceBox 实例的组合** |
| 信息同步 | **IceGrid Node 连同其上运行的 IceBox 实例的信息同步到了 Registry 中** |

##### 3.4.3 Node 的命名与配置文件（node1.cfg）

**每个 IceGrid Node 都有唯一的名字**，用来在 IceGrid 中标识其身份。**可在同一个服务器上部署多个 IceGrid Node，只要确保其都有唯一的名字即可。**

```properties
# 指定主注册节点的位置
Ice.Default.Locator=IceGrid/Locator:tcp -h localhost -p 4061
# 设置节点1相关数据的存储目录
IceGrid.Node.Data=D:\Java\workspace\workspace-temp\test_iceBox_registry_iceGridNode\node\data
# 指定节点1用于监听客户端连接的端口号
IceGrid.Node.Endpoints=tcp -p 5062
# 指定节点1的名称
IceGrid.Node.Name=node1
Ice.StdErr=D:\Java\workspace\workspace-temp\test_iceBox_registry_iceGridNode\node\node.stderr.log
# 指定错误日志文件
Ice.StdOut=D:\Java\workspace\workspace-temp\test_iceBox_registry_iceGridNode\node\node.stdout.log
```

| 属性 | 说明 |
|---|---|
| `Ice.Default.Locator` | **指定主注册节点的位置** |
| `IceGrid.Node.Data` | **节点相关数据的存储目录** |
| `IceGrid.Node.Endpoints` | **节点用于监听（Admin/控制）连接的端口号**，本例 `5062` |
| `IceGrid.Node.Name` | **节点名称**，IceGrid 内唯一 |
| `Ice.StdErr` / `Ice.StdOut` | 标准错误 / 标准输出日志文件 |

**启动命令**：

```bash
icegridnode --Ice.Config=node1.cfg
```

**启动顺序（必背）**：

1. **先启动 Ice Registry**（`icegridregistry --Ice.Config=registry.cfg`）
2. **再运行上述命令启动一个 Node**
3. 完成后，**就完成了最基本的一个 IceGrid 网格**

> [!warning] 易错点
> **以上配置中的目录必须先创建好，否则启动会报错**。顺序也不能反——Node 启动时要通过 `Ice.Default.Locator` 连上 Registry，Registry 没起来 Node 会失败。

##### 3.4.4 Node 自动生成 Server 配置

- 当我们**通过 IceGrid 的管理工具，将一个符合标准的网格应用进行文件部署以后**，**Node 节点会自动生成**在部署文件中定义的 **IceBox Server 的配置文件**，并**加载这些 Server 实例**。

**每个 Ice Node 的数据目录里**，保存了在该 Node 里运行的 IceBox Server 的相关配置文件——这些配置文件**是 Node 根据 IceGrid 应用部署描述文件自动生成的**，存在于 **`node\data\servers` 目录下，每个 Server 都产生一个目录**。

进入 `HelloServer1\config` 目录后，会发现：

| 文件 | 含义 |
|---|---|
| **`config`** | **Server（IceBox）的配置文件** |
| **`config_xxxx`** | **`xxxx` 服务的配置文件，每个服务对应一个文件** |

> [!tip] 排障价值
> 服务起不来时，**直接去看 `node/data/servers/<ServerName>/config/` 下自动生成的配置文件**——那才是 Node 真正喂给 IceBox 的配置，比看部署 XML 更能定位"参数到底有没有生效"。

#### 3.5 IceGrid 实战

> [!abstract] 本节主线
> IceGrid = **1 个 Registry 进程 + N 个 IceGrid Node 进程** + 一套管理工具。实战 = 写 XML 描述文件 → `icegridadmin` 部署 → 用 Replica Group 做负载均衡与容错。

##### 3.5.1 IceGrid 的组成与工具包

| 组成 | 说明 |
|---|---|
| **Registry 进程** | 1 个（可主从） |
| **IceGrid Node 进程** | N 个 |

**为方便管理和运维，又增加下面几个程序包**：

| 工具 | 说明 |
|---|---|
| **`icegridadmin`** | **用来管理 IceGrid 的命令行工具**：**部署或升级 IceGrid、查看 IceGrid 节点状态、启停 Node 中的 server 实例**等 |
| **`icdGridGUI`** | **一个 Java Swing 应用**，作用**等同于 `icegridadmin`** |
| **`icepatch`** | **一组命令行工具，分 Server 端和 Client 端**；是**替代 rsync 或 FTP 的好工具**，用来**在网格中分发和同步 IceGrid 应用中用户开发的二进制代码** |

> [!note] 部署闭环
> `icepatch` 解决"**代码怎么发到几十台机器**"，`icegridadmin` 解决"**发完之后怎么编排启停**"。二者合起来才是完整的分布式部署方案。

##### 3.5.2 启动 icegridadmin

**先启动 Registry 和 Node**：

```bash
icegridregistry --Ice.Config=registry.cfg
icegridnode    --Ice.Config=node1.cfg
```

因为 Registry 也在本地，Locator 在 localhost 的 4061 端口提供服务（来自 `registry.cfg`），**并且没有开启权限验证**，所以用 **test/test** 用户及密码访问注册表：

```bash
icegridadmin -u test --Ice.Default.Locator="IceGrid/Locator:tcp -h localhost -p 4061"
```

进入管理命令行后可使用的命令包括：

| 命令 | 作用 |
|---|---|
| **`application`** | **查看和管理当前部署的 Grid Application 情况** |
| … | （其他命令原文以 `..` 省略） |

##### 3.5.3 IceGrid Application 的 XML 描述文件

```xml
<icegrid>
<application name="Simple">                    <!-- 分布式系统名称 -->
<server-template id="SimpleServer">            <!-- 服务器模板 -->
    <parameter name="index"/>                  <!-- 自定义参数 index -->
    <server id="SimpleServer-${index}" exe="./server" activation="always">   <!-- 服务器id、程序路径、启动方式 -->
        <adapter name="Hello" endpoints="tcp" replica-group="ReplicatedHelloAdapter"/>  <!-- 对象适配器配置 -->
        <property name="Identity" value="hello"/>   <!-- 服务器中自定义属性 Identity -->
    </server>
</server-template>

<replica-group id="ReplicatedHelloAdapter">
    <load-balancing type="round-robin"/>       <!-- 负载均衡配置，使用轮询调度方式 -->
    <object identity="hello" type="::Demo::Hello"/>  <!-- 该 replica-group 中的对象 -->
</replica-group>

<node name="node1">                            <!-- 节点1，对应服务程序实例 SimpleServer-1 -->
    <server-instance template="SimpleServer" index="1"/>
</node>

<node name="node2">                            <!-- 节点2，对应服务程序实例 SimpleServer-2 -->
    <server-instance template="SimpleServer" index="2"/>
</node>
</application>
</icegrid>
```

**XML 结构解读（四层，必背）**：

| 元素 | 作用 |
|---|---|
| `<application name="Simple">` | **定义一个应用**（分布式系统名称） |
| `<server-template id="...">` | **服务器模板**；在每个 Server 模板里定义一个 **IceBox**，在 IceBox 上承载几个 Ice 服务 service |
| `<parameter name="index"/>` | **自定义参数**，供 `server id` 里用 `${index}` 引用 |
| `<server id="..." exe="..." activation="always">` | **服务器 id、程序路径、启动方式** |
| `<adapter name="..." endpoints="tcp" replica-group="..."/>` | **对象适配器配置**，并**挂载到某个 replica-group** |
| `<property name="Identity" value="hello"/>` | **服务器中自定义属性**（可在服务代码里读取） |
| `<replica-group id="...">` | **负载均衡策略组**，用于在 IceGrid 里实现**服务的负载均衡和故障恢复** |
| `<load-balancing type="..."/>` | 负载均衡算法 |
| `<object identity="..." type="..."/>` | 该 replica-group 中的对象；**客户端根据该对象标识或类型定位请求** |
| `<node name="...">` + `<server-instance template="..." index="..."/>` | **把 server-template 实例化到具体 Node 上** |

> [!note] 核心结论
> **最后，每个 server-template 都实例化到一系列 Node 上进行部署和启动。** 模板 + 实例化 = **用一份描述把几个 Server 铺到几十个节点**。

> [!warning] 原文矛盾标注（显式）
> 原文注释写：`<load-balancing type="round-robin"/>` —— "**使用轮询调度方式(最近最少使用算法)**"。
> **轮询（round-robin）与最近最少使用（LRU）是两种不同的算法**，此处原文并列标注自相矛盾。按 `type` 属性值，**round-robin 即轮询**。

##### 3.5.4 on-demand 与 server-template 的价值

- **IceGrid 服务描述文件支持 `on-demand` 属性**：它代表**对于一个新部署的 server，只有在被访问时才会被 Node 启动加载**。
- **`server-template` 模板概念和实例化的引入**，使得我们**可以将几个 Server 部署到几十个节点上，而不至于让描述文件变得臃肿、不可读**。

> [!note] on-demand 的底层依赖
> 回到 3.2.3：**IceGrid 的按需启动功能依赖 IceBox 的 Service 生命周期管理接口**（`start`/`stop`）。没有它，就没有 on-demand。

##### 3.5.5 Service Replication 与 Replica Group

- 使用 IceGrid 后，就具备**分布式部署 Ice 服务实例**的能力。
- 为了将**多个 Ice 服务实例"汇聚"在一起，对外提供一组服务**，Ice 引入 **Service Replication** 的概念：
  - 将**一组相同接口的服务实例定义在一个 Replication 组中**，并给这个组起**唯一的名字**；
  - **客户端就用这个 Replication 的名字来定位服务**，从而实现**灵活的负载均衡和服务容错机制**。

定义两个名为 `OnlineBookRep` 与 `SMSServiceRep` 的 Replication 组：

```xml
<replica-group id="OnlineBookRep">
    <load-balancing type="adaptive" n-replicas="0"/>
    <object identity="OnlineBook" type="::book::OnlineBook"/>
</replica-group>

<replica-group id="SMServiceRep">
    <load-balancing type="round-robin" n-replicas="0"/>
    <object identity="SMSService" type="::message::SMSService"/>
</replica-group>
```

| 要素 | 说明 |
|---|---|
| `OnlineBookRep` 组 | 里面定义了一个**知名的 Ice Object**，名字 `OnlineBook` |
| 绑定方式 | 服务里的 `OnlineBook` 这个 **Adapter 绑定在 Replication 组上**（`replica-group="OnlineBookRep"`） |
| **Adaptive 算法** | **获取当前系统负载最低的一个机器** |
| 访问方式 | 因此**可以用 `OnlineBook` 这个知名的 Ice Object 来替代 `OnlineBook@ReplicatedAdapter`，并用于客户端访问** |

> [!note] 三种定位方式演进（复习主线）
> | 阶段 | 客户端写法 | 特点 |
> |---|---|---|
> | Direct Proxy | `OnlineBook:default -p 10000` | **写死地址**，迁移即失效 |
> | Indirect Proxy（Adapter） | `OnlineBook@OnlineBookAdapter` | **按 Adapter 定位**，不关心端口 |
> | **Replica Group（Well-Known Object）** | **`OnlineBook`** | **只给对象名**，由 IceGrid 按负载均衡策略选实例 |

**负载均衡算法对比**：

| `type` | 算法 | 适用场景 |
|---|---|---|
| **`round-robin`** | **轮询** | 各实例处理能力相近 |
| **`adaptive`** | **自适应：选取当前系统负载最低的一台机器** | 节点配置不均 / 负载波动大（依赖 Node 采集的负载信息，见 3.4.2） |
| `n-replicas="0"` | 返回值副本数；**0 = 只返回一个地址** | 默认单次只给一个 endpoint |

##### 3.5.6 部署与查看命令

```bash
# 在 icegridadmin 命令行中，部署 simplegrid.xml 到 IceGrid
application add simplegrid.xml

# 查看 HelloServer1 上的服务
service list HellowServer1
```

返回：

```text
OnlineBook
SMSService
```

```bash
# 查看 OnlineBook 的描述
service describe HellowServer1 OnlineBook
```

返回：

```text
service 'OnlineBook'
{
    entry="com.hp.tel.OnlineBookI2"
    ...
}
```

> [!note] 命令速查
> | 命令 | 作用 |
> |---|---|
> | `application add <file>.xml` | **部署应用** |
> | `service list <server>` | **列出某 Server 上的服务** |
> | `service describe <server> <service>` | **查看某服务的描述**（含 `entry` 入口类名） |

##### 3.5.7 改造客户端：用 IceGrid 调用服务

```java
Ice.Communicator ic = null;
String[] initParams = new String[] {"--Ice.Default.Locator=IceGrid/Locator:tcp -h localhost -p 4061"};
ic = Ice.Util.initialize(initParams);
Ice.ObjectPrx base = ic.stringToProxy("SMSService");
```

> [!note] 核心考点
> `stringToProxy` 里**没有 `@xxx`**——因为 `SMSService` 是 **Replica Group 中定义的 Well-Known Object**，直接用对象名即可，由 IceGrid 负责解析与负载均衡。
> 客户端代码相比 3.3.4 又简化了一层：**连 AdapterId 都不用写了**。

> [!question] 第 3 章自测
> 1. 为什么"有返回值的 RPC 调用"能代表调用成功，而 `void` 调用不能？
> 2. `Ice.Current` 携带什么信息？`_XxxOperations` 与 `_XxxOperationsNC` 的区别是什么？
> 3. 服务端 Dispatch 的七步流程是什么？`Incoming` 与 `BasicStream` 各是什么？
> 4. Ice 用大端还是小端？Java 呢？代价是什么？
> 5. `_XxxDelD` 与 `_XxxDelM` 的区别？什么配置会决定走哪一个？为什么不默认开启？
> 6. IceBox 的 `Service` 接口的 `start` 三参数各是什么含义？共享 Communicator 时 `stop()` 要注意什么？
> 7. `IceBox.Service.name=entry_point[--key=value] [args]` 四段各是什么？
> 8. `ThreadPool.Server.Size / SizeMax / SizeWarn` 三者的含义？`Ice.ACM` 是什么？
> 9. 多个服务能否共用同一 Endpoint？为什么？
> 10. Registry 的 Locator 返回的是 direct proxy 还是 indirect proxy？为什么这样设计？
> 11. 让 IceBox 与 Registry 联动要加哪三行配置？其中哪个是关键？
> 12. Node 的三个目标是什么？Node 与 Registry 的启动顺序？Node 自动生成的 Server 配置在哪个目录？
> 13. IceGrid XML 的 `<application>` / `<server-template>` / `<replica-group>` / `<node>` 四层各起什么作用？
> 14. `round-robin` 与 `adaptive` 负载均衡算法的区别？
> 15. 客户端定位服务的三种写法（Direct / @Adapter / Well-Known）分别是什么？

---

### 第 4 章 玩转 Ice

> [!abstract] 本章主线
> 第 3 章让服务"分布"起来，第 4 章解决**工程落地四件事**：**日志**（4.1）、**客户端封装**（4.2）、**与 **Spring** 集成**（4.3）、**服务质量监控**（4.4）。
> 一句话：**把 Ice 从"能跑"打磨成"能上线运维"**。

#### 4.1 从改造 Ice 日志开始

> [!tip] 本节定位
> Ice **出于性能考虑，基本没有引入太多的第三方开源组件**，因此**连日志都是自己做了一套接口定义和实现**。本节的任务是：**把 Ice 自己的日志换成 **Logback** + SLF4J**，并解决多实例日志冲突。

##### 4.1.1 Ice 自带的 Logger 接口

**在 Ice Object 中，可通过 `adapter.getCommunicator().getLogger()` 获取 Logger 对象并输出日志**：

```java
public interface Logger {
    void print(String message);
    void trace(String category, String message);
    void warning(String message);
    void error(String message);
    Logger cloneWithPrefix(String prefix);
}
```

| 方法 | 用途 |
|---|---|
| `print(String)` | 普通输出 |
| `trace(String category, String)` | 带分类的跟踪日志 |
| `warning(String)` | 警告 |
| `error(String)` | 错误 |
| `cloneWithPrefix(String prefix)` | **克隆一个带前缀的 Logger**（用于按模块区分日志来源） |

> [!note] 默认落盘位置
> **这个日志默认会输出到 Node 节点的日志文件 `node.stderr.log` 中**（对应 3.4.3 的 `Ice.StdErr` 配置）。

> [!warning] 为什么要改造
> **Ice 默认的日志无法控制格式**（没有 pattern、没有滚动、没有级别过滤），因此**需要改进使用第三方日志系统记录日志**。

##### 4.1.2 第一步：业务代码改用 SLF4J

**引入相关 jar 包**：

| jar | 版本（原文） |
|---|---|
| `logback-classic` | **1.1.2** |
| `logback-core` | **1.1.2** |
| `slf4j-api` | **1.7.7** |

**在 slf4j 定义 Logger 并用它来输出程序日志**：

```java
import org.slf4j.Logger;
// ...
public class ... {
    logger.debug(...);
    // ...
}
```

##### 4.1.3 第二步：LogBack 配置文件（logback.xml）

**首先确保 LogBack 相关 jar 包能被 IceBox 加载**，创建 `logback.xml` 并**放在类路径下**：

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
    <appender name="stdout" class="ch.qos.logback.core.ConsoleAppender">
        <encoder charset="utf-8">
            <pattern>%d{HH:mm:ss.SSS} ..</pattern>
        </encoder>
    </appender>
    <root level="DEBUG">
        <appender-ref ref="stdout"/>
    </root>
</configuration>
```

> [!note] 验证方式
> 接下来**启动 IceGrid，然后启动客户端调用 OnlineBook，会发现在 `node.stdout.log` 中产生了 LogBack 的日志**。
> （ConsoleAppender 的 stdout 被 Ice 重定向到了 Node 的 `node.stdout.log`，对应 3.4.3 的 `Ice.StdOut` 配置。）

##### 4.1.4 第三步：解决多实例日志文件冲突

> [!warning] 生产环境的真实问题
> **部署到生产环境时，由于一个 IceGrid Node 上启动一个 Server 模板的两个实例，就会有两个 java 进程，都会向 LogBack 指定的文件中写日志，这就产生了冲突。**
> 根因：**同一个 server-template 实例化多次**（3.5.4），进程间抢同一个日志文件。

**解决方案**：**在文件名中使用变量区分不同 java 进程**，采用 **java 系统变量（`-D`）传递 Property 到 `logback.xml`**：

```xml
<appender name="RollingFile" class="...RollingFileAppender">
    ...
    <fileNamePattern>${AppHome:-,}/logs/${AppId}-%d{yyyy-MM-dd}.log</fileNamePattern>
    ...
</appender>
```

| 变量 | 说明 |
|---|---|
| `${AppId}` | **进程标识**，由 JVM 系统属性传入 |
| `${AppHome:-,}` | **应用根目录**，`:-,` 是 LogBack 的**默认值语法**（未定义时取 `,` 后的默认值） |
| `%d{yyyy-MM-dd}` | **按天滚动**的日期占位符 |

**然后在 Grid.xml 中定义该变量**：

```xml
<server-template id="HelloServerTmp">
    <parameter name="id"/>
    <icebox id="HellowServer${id}" exe="java" activation="on-demand">
        <option>-DAppId=HellowServer${id}</option>
        ...
```

**效果**：**`HellowServer1` 的日志就在 `HellowServer1` 的文件里，`HellowServer2` 的日志就在 `HellowServer2` 的文件里**。

> [!note] 核心考点：模板参数贯穿三层
> `${id}`（IceGrid 模板参数）→ `-DAppId=HellowServer${id}`（JVM 系统属性）→ `${AppId}`（LogBack 文件名变量）。
> 这是**分布式多实例部署中日志隔离的标准套路**，同样适用于端口、数据目录等一切需要按实例区分的资源。

##### 4.1.5 第四步：让 Ice 自身的日志也走 LogBack

> [!note] 问题
> 此时**只有业务类使用了 LogBack，Ice 自身输出没有**。
> 解决：**扩展一个 Ice Log 类 `SL4jLogerI`，采用 LogBack 来输出日志，最后强迫 IceBox 加载此 Log 类作为默认 Logger**。

**① 实现 `Ice.Logger` 接口**：

```java
public class SL4jLogerI implements Ice.Logger {
    private final org.slf4j.Logger logger;
    // ...
}
```

**② Wrap 一个 IceBox 启动类 `Sl4jIceBoxServer`**，将 `Sl4jLoggerI` 作为默认 Logger：

```java
public class Sl4jIceBoxServer {
    public static void main(String[] args) {
        Ice.InitializationData initData = new Ice.InitializationData();
        initData.properties = Ice.Util.createProperties();
        initData.properties.setProeprty("Ice.Admin.DelayCreation", "1");
        initData.logger = new SL4jLogerI("system");
        Server server = new Server();
        System.exit(server.main("IceBox.Server", args, initData));
    }
}
```

| 关键行 | 作用 |
|---|---|
| `Ice.InitializationData initData` | **Ice 初始化数据载体**，可在 `initialize` 前预置属性与 Logger |
| `initData.properties = Ice.Util.createProperties()` | 创建空属性集 |
| `setProeprty("Ice.Admin.DelayCreation", "1")` | **延迟创建 Admin 对象**（避免 Admin 在 Logger 就绪前输出日志） |
| **`initData.logger = new SL4jLogerI("system")`** | **把 Ice 自己的日志实现替换为 LogBack** |
| `server.main("IceBox.Server", args, initData)` | **仍然复用 IceBox.Server 的 main**，只是带上 `initData` |

**③ 在 grid.xml 里用 `Sl4jIceBoxServer` 替代 `IceBox.Server` 作为 IceBox 的启动类**：

```xml
<icebox id="HellowServer${id}" exe="java" activation="on-demand">
    <option>-DAppId=HellowServer${id}</option>
    <option>Sl4jIceBoxServer</option>
    ...
```

> [!warning] 原文笔误
> ① 方法名 `setProeprty` 应为 **`setProperty`**。
> ② 类名在正文里出现 `SL4jLogerI` / `Sl4jLoggerI` / `Sl4jIceBoxServer` 等多种大小写写法；**`SL4jLogerI` 是 `Ice.Logger` 实现类，`Sl4jIceBoxServer` 是启动类**，二者不同。
> ③ XML 片段中 `<option>` 标签**未闭合**（缺 `/>`），实际使用需补全。

#### 4.2 封装 Ice 客户端

> [!abstract] 本节主线
> 把"每次都 new 一个 Communicator + 写死 Locator + 手写 checkedCast"的标准写法，封装成**单例 Communicator + 反射建 Proxy + 缓存 + 空闲自动回收**的工具类 `IceClientUtil`。

##### 4.2.1 标准写法的三个问题

```java
Ice.Communicatoer ic = null;
try {
    ic = Ice.Util.initialize(args);
    Ice.ObjectPrx base = ic.stringToProxy("OnlineBook:default -p 10000");
    MyServicePrx prxy = MyServicePrxHelper.checkedCast(base);
    if (prxy == null) {
        throw new Error("Invalid proxy");
    }
} catch (Exception e) {
} finally {
    if (ic != null)
        ic.destroy();
}
```

| # | 问题 | 说明 |
|---|---|---|
| ① | **Locator 地址写死** | 与 3.3.4 / 3.5.7 的 Registry 化改造背道而驰，服务迁移就要改代码 |
| ② | **Communicator 是重量级对象** | **每次创建影响效率，又容易造成泄漏** |
| ③ | **重复信息冗余** | **Ice Object 的标识符与类名大部分是重合的**——**`Identity + Prx` 相当于 Object Proxy 的类名** |

> [!note] 洞见（驱动整个封装设计）
> 第 ③ 条是**反射方案的前提**：既然 `TicketServicePrx` 的类名去掉 `Prx` 就是服务对象名 `TicketService`，那就**可以从 Class 反推出 Identity**，无需手写字符串。

##### 4.2.2 封装方案：工具类要做的四件事

1. **读取配置文件**，获得 **Locator 地址**；
2. 创建**全局静态 Communicator 对象**（延迟加载 + 双重检查锁）；
3. **访问某个 Ice Object Proxy 时，根据类名反推 Ice Object 的标识符，用反射方法生成 Proxy 对象并缓存**；
4. **启动一个线程，在 timeout 后关闭 Communicator 对象，释放资源**。

##### 4.2.3 完整工具类代码（IceClientUtil）

```java
import java.lang.reflect.Method;
import java.util.HashMap;
import java.util.Locale;
import java.util.Map;
import java.util.ResourceBundle;
import Ice.ObjectPrx;

public class IceClientUtil {
    /* 当把变量声明为 volatile 类型，编译器与运行时都会注意这个变量是共享的 */
    private static volatile Ice.Communicator ic = null;
    @SuppressWarnings("rawtypes")
    private static Map<Class, ObjectPrx> cls2PrxMap = new HashMap<Class, ObjectPrx>();
    // 上次访问时间
    private static volatile long lastAccessTimestamp;
    // 检测线程
    private static volatile MonitorThread monitorThread;
    // 空闲时间
    private static long idleTimeOutSeconds = 0;
    private static String iceLocator = null;
    private static final String locatorKey = "--Ice.Default.Locator";

    /** 延迟加载 Communicator */
    public static Ice.Communicator getIceCommunicator() {
        if (ic == null) {
            synchronized (IceClientUtil.class) {
                if (ic == null) {
                    if (iceLocator == null) {
                        ResourceBundle rb = ResourceBundle.getBundle("iceclient", Locale.ENGLISH);
                        iceLocator = rb.getString(locatorKey);
                        idleTimeOutSeconds = Integer.parseInt(rb.getString("idleTimeOutSeconds"));
                        System.out.println("Ice client`s locator is " + iceLocator
                            + " proxy cache time out seconds :" + idleTimeOutSeconds);
                    }
                    String[] initParams = new String[]{locatorKey + "=" + iceLocator};
                    ic = Ice.Util.initialize(initParams);
                    // 创建守护线程
                    createMonitorThread();
                }
            }
        }
        lastAccessTimestamp = System.currentTimeMillis();
        return ic;
    }

    /** 创建守护线程 */
    private static void createMonitorThread() {
        monitorThread = new MonitorThread();
        monitorThread.setDaemon(true);
        monitorThread.start();
    }

    /** 关闭 Ice.Communicator 释放资源 */
    public static void closeCommunicator(boolean removeServiceCache) {
        synchronized (IceClientUtil.class) {
            if (ic != null) {
                safeShutdown();
                monitorThread.interrupt();
                if (removeServiceCache && !cls2PrxMap.isEmpty()) {
                    try {
                        cls2PrxMap.clear();
                    } catch (Exception e) {
                        // ignore
                    }
                }
            }
        }
    }

    private static void safeShutdown() {
        try {
            ic.shutdown();
        } catch (Exception e) {
            e.printStackTrace();
        } finally {
            ic.destroy();
            ic = null;
        }
    }

    /** 用反射方式创建 Object Proxy */
    @SuppressWarnings("rawtypes")
    private static ObjectPrx createIceProxy(Ice.Communicator communicator, Class serviceCls) {
        ObjectPrx proxy = null;
        String clsName = serviceCls.getName();
        String serviceName = serviceCls.getSimpleName();
        int pos = serviceName.lastIndexOf("Prx");
        if (pos <= 0) {
            throw new java.lang.IllegalArgumentException(
                "Invalid ObjectPrx class ,class name must end with Prx");
        }
        String realSvName = serviceName.substring(0, pos);
        try {
            Ice.ObjectPrx base = communicator.stringToProxy(realSvName);
            proxy = (ObjectPrx) Class.forName(clsName + "Helper").newInstance();
            Method m1 = proxy.getClass().getDeclaredMethod("uncheckedCast", ObjectPrx.class);
            proxy = (ObjectPrx) m1.invoke(proxy, base);
            return proxy;
        } catch (Exception e) {
            e.printStackTrace();
            throw new RuntimeException(e);
        }
    }

    /** 用于客户端 API 获取 Ice 服务实例的场景 */
    @SuppressWarnings("rawtypes")
    public static ObjectPrx getServicePrx(Class serviceCls) {
        ObjectPrx proxy = cls2PrxMap.get(serviceCls);
        if (proxy != null) {
            lastAccessTimestamp = System.currentTimeMillis();
            return proxy;
        }
        proxy = createIceProxy(getIceCommunicator(), serviceCls);
        cls2PrxMap.put(serviceCls, proxy);
        lastAccessTimestamp = System.currentTimeMillis();
        return proxy;
    }

    static class MonitorThread extends Thread {
        public void run() {
            while (!Thread.currentThread().isInterrupted()) {
                try {
                    Thread.sleep(5000L);
                    if (lastAccessTimestamp + idleTimeOutSeconds * 1000L
                            < System.currentTimeMillis()) {
                        closeCommunicator(true);
                    }
                } catch (Exception e) {
                    e.printStackTrace();
                }
            }
        }
    }
}
```

**配置文件 `iceclient.properties`**：

```properties
--Ice.Default.Locator = IceGrid/Locator:tcp -h 16.162.210.172 -p 4061
idleTimeOutSeconds=300
```

**调用方式**：

```java
TicketServicePrx ticketService =
    (TicketServicePrx) IceClientUtil.getServicePrx(TicketServicePrx.class);
return ticketService.queryMyOrders(phone[0]);
```

##### 4.2.4 设计要点拆解（高频考点）

| 机制 | 实现 | 目的 |
|---|---|---|
| **双重检查锁 + volatile** | `if (ic == null) { synchronized { if (ic == null) {...} } }`，`ic` 声明为 `volatile` | **延迟加载 + 线程安全的单例 Communicator** |
| **类名反推 Identity** | `serviceName.lastIndexOf("Prx")` → `substring(0, pos)` 得 `realSvName` | **消灭硬编码字符串**；类名必须以 `Prx` 结尾，否则抛 `IllegalArgumentException` |
| **反射生成 Helper** | `Class.forName(clsName + "Helper").newInstance()` | 用 **`XxxPrxHelper`** 反射出代理 |
| **用 `uncheckedCast` 而非 `checkedCast`** | `getDeclaredMethod("uncheckedCast", ObjectPrx.class)` | **不发远程探测调用**（回顾 2.5.6 的警告），因为 Proxy 已缓存复用，没必要每次付一次网络往返 |
| **Proxy 缓存** | `Map<Class, ObjectPrx> cls2PrxMap` | 同一服务的 Proxy 只建一次 |
| **空闲回收** | `MonitorThread` 每 **5000 ms** 检查一次；`lastAccessTimestamp + idleTimeOutSeconds*1000 < now` 则 `closeCommunicator(true)` | **超过 300 秒空闲自动释放 Communicator** |
| **守护线程** | `monitorThread.setDaemon(true)` | 不阻止 JVM 退出 |
| **优雅关闭** | 先 `ic.shutdown()`（catch 异常）→ `finally` 里 `ic.destroy()` 并置 `ic = null` | 保证资源必释放 |

> [!warning] 易错点：`checkedCast` vs `uncheckedCast` 的取舍
> - **`checkedCast`**：发一次远程 `ice_isA` 探测，安全但有网络开销，且**失败返回 null 需判空**（2.5.6、3.2.7 都用了它）。
> - **`uncheckedCast`**：**只做本地类型转换，不校验**，首次真实调用时才会暴露错误。
> - 本工具类选 `uncheckedCast` 是**合理的**：通信器单例 + Proxy 缓存，只在首次创建时付出风险，换来零额外往返。
> - 但**首次使用某服务时若对象名写错，错误会延迟到第一次业务调用才炸**，排障时要想到这一层。

> [!note] 配置读取细节
> 用 `ResourceBundle.getBundle("iceclient", Locale.ENGLISH)` 读取 **`iceclient.properties`**，`locatorKey` 常量为字符串 **`"--Ice.Default.Locator"`**——注意**带了 `--` 前缀**，与 properties 里的 key 完全一致。

#### 4.3 集成 Ice 与 Spring 框架

> [!abstract] 本节主线
> 集成本身很简单（SpringContext 单例 + Shutdown Hook），**真正的难点是一个架构选择题**：**服务之间到底走 Spring Bean 直调，还是走 Ice 远程调用？**

##### 4.3.1 集成 Spring 的两条要求

| # | 要求 |
|---|---|
| ① | **确保 SpringContext 在一个 JVM 中只有一个实例**（单例） |
| ② | **注册 SpringContext 的 Shutdown Hook**，确保 JVM 在关闭时关闭资源 |

因此**写一个 Spring 工具类**即可：**一个方法只获取一个 SpringContext（单例）** + **一个通过该 SpringContext 获取 Spring Bean 的方法**。

> [!note] 为什么强调"一个 JVM 只有一个实例"
> 回到 3.2：`IceBox.UseSharedCommunicator` 让**同一个 IceBox 内多个服务共享一个 Communicator / 一个 JVM**。既然同 JVM，那么**多个 Ice 服务加载多份 SpringContext 会造成重复 Bean、重复定时任务、重复连接池**——所以必须单例。

##### 4.3.2 核心架构选择题（本节最重要的考点）

```text
IceObject A -----------Implement--------> BeanA
       ↓
       ↓ dependency                                   Spring
       ↓
IceObject B -----------Implement--------> BeanB
```

**场景**：假设 A 服务调用 B 服务完成某个业务。引入 Spring 后，**业务逻辑放到 Spring Bean 上实现**（BeanA 实现 IceObject A，BeanB 实现 IceObject B）。

> [!question] 那么：应该在 BeanA 里直接调用 BeanB，还是在 Ice Object A 里通过 Ice 访问 Ice Object B？

##### 4.3.3 两种方案的对比

**方案一：Ice Object A 通过 Ice 调用 Ice Object B（分布式架构推荐）**

| 优点 | 说明 |
|---|---|
| **符合架构要求** | 从分布式架构来说应这样做 |
| **更可靠** | **Ice Object B 是多个实例部署在多个机器上**，因此系统更可靠 |

**但该方法的三个缺陷**：

| # | 缺陷 | 说明 |
|---|---|---|
| ① | **性能下降** | **Ice Object A 与 Ice Object B 很可能是远程方法调用，效率降低不少** |
| ② | **可用性耦合判断** | **如果 Bean A 是 OK 的，那么 Bean B 也一般 OK**，即**基本上不存在 Bean A 调用 Bean B 失败**——**除非 Bean B 所使用的资源与 Bean A 不同**（比如 Bean A 用数据库，Bean B 用消息中间件）；**如果是这样，那么 Bean A 与 Bean B 不可能同时激活，除非 Ice Object A 与 Ice Object B 都部署在一个 Node 上** |
| ③ | **负载未必有问题** | **如果 Ice Object A 与 Ice Object B 部署的实例一样多，那么 BeanA 直接调用 Bean B 也不会引起负载问题** |

> [!note] 结论（原文原话）
> **因此架构的选择要结合实际情况。**
> 不要教条地"凡是跨服务就必须走 RPC"——**当 A、B 实例数相同、依赖资源相同、且同部署时，直调 Bean 反而更优**；只有当 B 需要独立扩容/独立容错时才必须走 Ice。

> [!warning] 易错点：别把"依赖"两层混为一谈
> **需要区分 Spring Bean 之间的依赖 和 Ice Object 服务之间的依赖**（原文第 2 条明确要求）——这是两个层次的依赖：
> - Bean 依赖 = **JVM 内、编译期、无网络**；
> - Ice Object 依赖 = **跨进程、运行期、可负载均衡、可容错**。
> 用 Bean 依赖去实现本该跨服务的调用，会**丢掉 IceGrid 的负载均衡与故障恢复能力**。

#### 4.4 实现 Ice 服务质量监控

> [!abstract] 本节主线
> 监控四要素 → 用 Ice 的 **`DispatchInterceptor`** 做 AOP 式拦截 → 统计响应时间与故障率 → 顺带拿到客户端地址实现**限流**。

##### 4.4.1 服务质量监控的四项内容

| # | 内容 | 说明 |
|---|---|---|
| ① | **服务工作日志** | 记录一些重要信息，**用于分析和维护** |
| ② | **服务的状态及状态变化** | 如**启动、停止和当前状态** |
| ③ | **服务的响应时间** | **一次调用所花费的时间**，是**服务性能指标的重要参数** |
| ④ | **服务的故障率** | **获取服务调用异常的比例**，是**服务质量的重要参数** |

> [!note] 实现方式
> **一般后两个指标（响应时间、故障率）都是通过拦截器拦截每个方法的调用，然后记录响应时间和调用次数。**

##### 4.4.2 Ice 的拦截器机制：DispatchInterceptor

在 Ice 框架中，**可利用它提供的拦截器机制进行简单封装**。用到 Ice 的 **`DispatchInterceptor`**，**拦截 Ice Object 的方法调用**，其接口为：

```java
public abstract DispatchStatus dispatch(Request request);
```

| 元素 | 说明 |
|---|---|
| **`Request`** | 代表**当前请求** |
| **`request.getCurrent()`** | 返回**请求对象的具体信息** |
| **`Current` 类属性** | `public ObjectAdapater adapter;` / `public Connection conn;` / `public Identity id;` … |
| **`DispatchStatus`** | **枚举**，包括 **`DispatchOK`**、**`DispatchUserException`**、**`DispatchAsync`**（方法被异步调用派发） |

```java
public class Current implements java.lang.Cloneable {
    public ObjectAdapater adapter;
    public Connection conn;
    public Identity id;
    // ...
}
```

> [!note] `Current` 三属性速记
> **`adapter`**（哪个对象适配器）、**`id`**（哪个 Ice Object，即 Identity）、**`conn`**（哪条连接，可拿到对端地址）。
> 三个属性**正好覆盖监控所需的"哪个服务 / 哪个实例 / 哪个客户端"三个维度**。

##### 4.4.3 实现一个性能监控拦截器

```java
public class PerfDispatchInterceptor extends DispatchInterceptor {
    private static org.slf4j.Logger logger =
        LoggerFactory.getLogger(PerfDispatchInterceptor.class);
    // 存放需要拦截的 Ice 服务对象，Key 为服务的 ID，Value 为对应的 Servant
    private static final Map<Ice.Identity, Ice.Object> id2ObjectMAP =
        new java.util.concurrent.ConcurrentHashMap<Ice.Identity, Ice.Object>();
    // 单例
    private static final PerfDispatchInterceptor self = new PerfDispatchInterceptor();
    private static final long serialVersionUID = 1L;

    public static PerfDispatchInterceptor getINSTANCE() {
        return self;
    }

    // 添加要拦截的服务 Servant
    public static DispatchInterceptor addICEObject(Ice.Identity id, Ice.Object iceObj) {
        id2ObjectMAP.put(id, iceObj);
        return self;
    }

    /** 此方法可以做任何拦截，类似 AOP */
    @Override
    public DispatchStatus dispatch(Request request) {
        Identity theId = request.getCurrent().id;
        // request.getCurrent().con 会打印出 local address = 16.156.210.172:50907
        // （回车换行）remote address = 16.156.210.172:51147 这样的信息
        // 其中 local address 为被访问的服务的地址端口，Remote Address 为客户端的地址端口
        String inf = "dispach req,method:" + request.getCurrent().operation
            + " service:" + theId.name + " server address:"
            + request.getCurrent().con;

        logger.info(inf + " begin");
        try {
            DispatchStatus reslt = id2ObjectMAP.get(request.getCurrent().id).ice_dispatch(request);
            logger.info(inf + " success");
            return reslt;
        } catch (RuntimeException e) {
            logger.info(inf + " error " + e);
            throw e;
        }
    }

    public static void removeICEObject(Identity id) {
        logger.info("remove ice object " + id);
        id2ObjectMAP.remove(id);
    }
}
```

**设计要点**：

| 要点 | 说明 |
|---|---|
| **单例** | `private static final PerfDispatchInterceptor self` + `getINSTANCE()`；**所有服务共用同一个拦截器实例** |
| **注册表** | `ConcurrentHashMap<Ice.Identity, Ice.Object> id2ObjectMAP` —— **Identity → Servant**，与 2.2.4 的 **ASM** 是同构的表，**只是这张是"拦截层"的** |
| **核心动作** | `id2ObjectMAP.get(id).ice_dispatch(request)` —— **先记录 begin，再委派真实 Servant 执行，最后记录 success/error** |
| **可获取的信息** | `request.getCurrent().operation`（方法名）、`theId.name`（服务名）、`request.getCurrent().con`（连接地址） |

> [!note] 核心考点：连接地址的含义（必背）
> `request.getCurrent().con` 打印出来形如：
> ```text
> local address = 16.156.210.172:50907
> remote address = 16.156.210.172:51147
> ```
> - **`local address` = 被访问的服务的地址端口**（服务端）
> - **`remote address` = 客户端的地址端口**

> [!tip] 进阶用途：限流
> 上面的拦截器**还可获取客户端地址**，这样一来**可实现更高级别的控制**：
> **比如在某个服务当前的压力比较大时，从某些低优先级节点发来的请求暂时被拒绝，进行限流保护。**
> 即：**拿到 `remote address` → 按来源做优先级区分 → 高负载时拒绝低优先级来源**。

> [!warning] 原文笔误
> 代码与注释中 `request.getCurrent().con` 应为 **`request.getCurrent().conn`**（对照 4.4.2 的 `Current` 定义：`public Connection conn;`）。
> 此外 `reslt`、`dispach` 为拼写笔误。

##### 4.4.4 自动注册拦截器的服务抽象类

```java
public abstract class AbstractIceBoxService implements Service {
    protected Ice.ObjectAdapter _adapter;
    protected Identity id;
    protected static org.slf4j.Logger logger =
        LoggerFactory.getLogger(AbstractIceBoxService.class);
    protected static Sl4jLogerI iceLogger = new Sl4jLogerI("communicator");

    /**
     * start 方法：
     * 创建服务的 Adapter，然后创建 Object 对象，通过抽象方法 createMyIceServiceObj 创建。
     * 然后通过 PerfDispatchInterceptor 类的 addICEObject 方法，对 Object 进行封装，
     * 获取一个 DispatchInterceptor 对象，作为 Servant 对象。
     */
    @Override
    public void start(String name, Communicator communicator, String[] args) {
        Ice.Util.setProcessLogger(iceLogger);
        // 创建 objectAdapter，这里和 service 同名
        _adapter = communicator.createObjectAdapter(name);
        // 创建 servant 并激活
        Ice.Object object = this.createMyIceServiceObj(args);
        id = communicator.stringToIdentity(name);
        // _adapter.add(object, communicator.stringToIdentity(name));
        _adapter.add(PerfDispatchInterceptor.addICEObject(id, object), id);
        _adapter.activate();
        logger.info(name + "service started ,with param size " + args.length
            + " detail:" + Arrays.toString(args));
    }

    /** 创建具体的 ICE 服务实例对象；args 为服务的配置参数，来自 icegrid.xml 文件 */
    public abstract Ice.Object createMyIceServiceObj(String[] args);

    @Override
    public void stop() {
        logger.info("stopping service " + id + " ....");
        _adapter.destroy();
        PerfDispatchInterceptor.removeICEObject(id);
        logger.info("stopped service " + id + " stoped");
    }
}
```

**关键变化对比（与 3.2.4 的 `OnlineBookI2` 相比）**：

| 步骤 | 3.2.4 原始版 | 4.4.4 抽象版 |
|---|---|---|
| 设置 Logger | 无 | **`Ice.Util.setProcessLogger(iceLogger)`**（接上 4.1.5） |
| 创建业务对象 | `Ice.Object object = this;` | **`this.createMyIceServiceObj(args)`**（模板方法，子类实现） |
| 注册 Servant | `_adapter.add(object, identity)` | **`_adapter.add(PerfDispatchInterceptor.addICEObject(id, object), id)`** |
| 停止 | `_adapter.destroy()` | **`_adapter.destroy()` + `PerfDispatchInterceptor.removeICEObject(id)`** |

> [!note] 核心考点：拦截器即 Servant
> **注册进去的不再是原始业务对象，而是 `DispatchInterceptor`（它包装了业务对象）。**
> 这与 2.2.1 的"ASM：Identity → Servant"完全兼容——**ASM 里存的 Servant 就是拦截器**，拦截器内部再委派给真实业务对象。
> 这是一个标准的 **装饰器 / AOP** 结构：**`PerfDispatchInterceptor` 是装饰层，`OnlineBookI` 是被装饰者**。

##### 4.4.5 具体服务继承抽象类

```java
public class BoxOnlineBook extends AbstractIceBoxService {
    @Override
    public Object createMyIceServiceObj(String[] args) {
        // 创建 Servant 并返回
        Ice.Object object = new OnlineBookI();
        return object;
    }
}
```

> [!note] 收益
> 业务开发者**只需实现 `createMyIceServiceObj` 返回 Servant**，日志、监控拦截、注册/注销全部由抽象类自动完成——这是把 3.2 的 IceBox 托管又往上抽象了一层。

> [!question] 第 4 章自测
> 1. Ice 自带 `Logger` 接口有哪 5 个方法？默认日志输出到哪个文件？
> 2. 多实例（同模板启动两个 java 进程）日志冲突怎么解决？变量是如何从 IceGrid XML 传到 logback.xml 的？
> 3. 如何让 Ice 自身的日志也走 LogBack？`Ice.InitializationData` 起了什么作用？`Ice.Admin.DelayCreation=1` 为什么？
> 4. 客户端标准写法有哪三个问题？`IceClientUtil` 分别怎么解决的？
> 5. `IceClientUtil` 为什么要双重检查锁 + `volatile`？监控线程多久检查一次？空闲多久回收？
> 6. 反射建 Proxy 时，类名末尾必须是什么？用的是 `checkedCast` 还是 `uncheckedCast`？为什么？
> 7. 集成 Spring 的两条要求是什么？为什么强调"一个 JVM 只有一个 SpringContext"？
> 8. A 服务调 B 服务：走 Bean 直调 vs 走 Ice 远程调用，各自的优劣？什么时候可以直调？
> 9. 服务质量监控的四项内容是什么？哪两项用拦截器实现？
> 10. `Ice.Current` 的 `adapter` / `id` / `conn` 三个属性各是什么？`local address` 与 `remote address` 分别指谁？
> 11. `DispatchStatus` 枚举有哪三个值？
> 12. `PerfDispatchInterceptor` 的 `id2ObjectMAP` 与 ASM 是什么关系？为什么说它是装饰器模式？

---

### 第 5 章 Ice 高级技能

> [!abstract] 本章主线
> 两个深水区主题：**异步调用**（5.1）与**负载均衡机制**（5.2），外加**性能调优**（5.5）。
> 一句话：**异步 = 用 `begin_xxx`/`end_xxx` + `AsyncResult` 消除等待；负载均衡 = replica-group + 客户端连接缓存；调优 = 线程池三参数 + Leader-Follower 模型**。

> [!warning] 章节缺失说明（未纳入源文件）
> 本合并组第 5 章语料中**只含 `5.1`、`5.2`、`5.5` 三节**，**`5.3`、`5.4` 编号在语料中缺失**（原文即跳号，非本笔记折叠）。
> 已确认**未纳入本笔记**的内容：**第 5.3 节、第 5.4 节**（主题未知，语料中无任何对应文本，**不臆造内容**）。

#### 5.1 深入解析 Ice 异步调用

> [!tip] 本节定位
> 异步是 Ice 相对传统 RPC 的一大卖点（2.1.4 第 ③ 条已提到"支持异步调用"）。本节讲清：**模型 → 代价 → API → 轮询模式 → 回调模式 → 与本地优化的冲突**。

##### 5.1.1 异步调用模型

```text
ThreadA ----1:发起调用----> 异步方法 ----2:放入队列----> 队列
                                                          ↓
                                                          ↓ 3:异步执行
                                                          ↓
            回调方法 <----4:回调通知------------- ThreadB
```

**机制（必背）**：

- **异步方法通过拆分一个同步方法为两个方法**（**增加了回调方法**），并且**由两个单独的线程分别执行**，**解决了同步方法的等待问题**。
- **发起调用无需等待直接返回，继续下面的逻辑**；**耗时逻辑由另外线程完成，完成后执行回调方法**，从而完成一个完整的方法调用。

##### 5.1.2 异步框架的代价：队列 + 线程池

- 在异步调用框架中**通常需要维护队列和守护队列的线程池**——因为**并发线程无法及时响应所有发起的请求**，因而**先放入队列，排队处理**。

| 维度 | 说明 |
|---|---|
| **优点** | **增加并发性** |
| **缺点** | ① **复杂的逻辑**；② **方法调用的整个响应时间变长**，因为**多了中间环节、入队列等候的时间** |

> [!warning] 易错点：异步 ≠ 更快
> 单看一次调用，**异步反而更慢**（多了队列与线程切换的环节）。异步的收益是**吞吐和线程利用率**，不是**单次延迟**。这与 5.5 的线程池调优直接相关。

##### 5.1.3 生成代码中的异步方法签名

**当前版本 Ice 会为每个服务的客户端实现类中增加异步调用的方法代码**，方法签名如下：

| 方法 | 说明 |
|---|---|
| **`Result begin_xxx(..)`** | **发起异步调用**。有**两个变体**：① **传入 CallBack 对象**，用**标准回调方式**实现异步调用；② **只用于发起异步调用，以后处理结果**。**两者相同的逻辑是返回一个 Result 对象**，调用者**可以知道调用状态，以及是否调用完成** |
| **`end_xxx(...)`** | **结束调用**。**在调用此方法时，若异步调用还没有返回结果，则当前线程阻塞，直到调用完成**。可以用 `begin` 返回的 Result 对象的 **`isComplete()`** 判断异步方法调用是否完成，然后调用 `end_xxx()` 获取调用结果 |

> [!note] 记忆锚点
> **`begin_xxx` 发起 + 立刻返回 → `AsyncResult` 持有状态 → `isCompleted()` 轮询 → `end_xxx` 取结果（未完成则阻塞）。**
> 这是一套标准的 **Future 模式**，与 Java `Future.get()` 语义一致。

##### 5.1.4 轮询模式示例（以 OnlineBook 为例）

```java
Message msg = new Message();
OnlineBook onlineBook = ...;
// 发起异步调用，异步调用的状态对象 AsyncResult 需要记录，用于获取结果
Ice.AsyncResult result = onlineBook.begin_bookTick(msg);
while (true) {
    if (result.isCompleted()) {
        onlineBook.end_bookTicket(result).content;
        break;
    } else {
        Thread.sleep(100);
    }
}
```

| API | 说明 |
|---|---|
| **`begin_bookTick(msg)`** | **发起调用**。此方法**将请求数据报文直接发出去**（**若当前请求有积压，则先放到队列中**）；**此方法不会阻塞当前的调用线程** |
| **`Ice.AsyncResult`** | **保留了异步调用的状态信息**，可用来查询当前调用的状态（**是否已经发送了请求报文、调用是否完成**）；**也保存了当前调用方法的名称**，**可用于判断是哪个业务方法的异步调用**；**最后，为了获取异步执行的结果，把 Result 对象传入 `end_xxx`** |
| **`end_bookTicket(result)`** | **获取异步调用结果**；**若此异步调用未完成，则会阻塞** |

> [!warning] 原文不一致标注
> 示例中发起用 **`begin_bookTick`**、结束用 **`end_bookTicket`**（`Tick` / `Ticket` 不一致）。Slice 契约定义的方法是 **`bookTick`**（见 3.1.1），因此**正确的配对应为 `begin_bookTick` / `end_bookTick`**。

##### 5.1.5 回调模式

**客户端要继承一个回调类 `Callback_servciceName_methodName`**。上例即 **`Callback_OnlineBook_bookTicket`**，并**实现下面两个抽象方法**：

```java
public abstract void response(retval);   // 正常响应：返回值通过参数传入
public abstract void exception(ex);      // 调用异常：触发此方法
```

| 方法 | 触发时机 | 用途 |
|---|---|---|
| **`response(retval)`** | **异步调用正常响应** | **参数会把返回值传入**，可以**获取结果并执行业务逻辑** |
| **`exception(ex)`** | **调用异常** | **记录异常日志或进行补救措施**等 |

```java
onlineBook.begin_bookTicket(msg, new Callback_OnlineBook_bookTicket() {
    @Override
    public void response(Message _ret) {}
    public abstract void exception(LocalException ex);
});
```

> [!note] 两种模式对比
> | 模式 | API | 特点 |
> |---|---|---|
> | **轮询模式** | `begin_xxx(args)` → 循环 `isCompleted()` → `end_xxx(result)` | 主动检查，代码直观；**需要自己 sleep 轮询** |
> | **回调模式** | `begin_xxx(args, new Callback_Xxx_yyy(){...})` | **被动通知**，无需轮询；**逻辑分散到两个方法里，调试稍难** |

> [!warning] 原文笔误
> 匿名类里写 `public abstract void exception(...)` —— **匿名内部类实现抽象方法时不应再带 `abstract`**，且缺少 `@Override`。正确写法应为 `@Override public void exception(LocalException ex) {}`。

##### 5.1.6 异步调用与本地优化的冲突（高频难点）

> [!warning] 冲突描述（必背）
> **异步调用与 Ice 的本地服务调用优化存在冲突**：
> **当两个服务在同一个 java 进程中（IceBox）时，用 `UseSharedCommunicator` 参数将其设置为共享、开启本地优化，此时异步调用会失败。**
> （回顾 3.2.5：**本地优化会走 `_XxxDelD` 直调路径，而该路径不支持异步**——这就是 3.2.5 中"该优化对异步调用不支持，因此没默认开启"的具体表现。）

**解决方法一：创建一个禁止本地优化的新 proxy**

```java
if (proxy.ice_isCollocationOptimized()) {
    proxy = proxy.ice_collocationOptimized(false);
}
```

| API | 作用 |
|---|---|
| `ice_isCollocationOptimized()` | 判断该 proxy **是否启用了本地（collocation）优化** |
| `ice_collocationOptimized(false)` | **返回**一个**关闭了本地优化**的新 proxy |

**解决方法二：用新的 Communicator 产生此服务的 proxy**

```java
ic = Ice.Util.initialize(initParams);   // 新建 Communicator，而非用 IceObject 自身的 Communicator
```

- 效果：**此时变成"服务 A 用普通的客户端模式访问服务 B"，因此不存在两个服务用同一个 Communicator 的现象**。

> [!note] 两法取舍
> - **方法一**：改动小、代价低（只换 proxy 的一个开关），**保留在同一个 IceBox 内**。
> - **方法二**：彻底绕开共享，**但新建 Communicator 是重量级操作**（见 4.2.1 第 ② 条），且失去本地优化的一切好处。
> **优先选方法一。**

#### 5.2 Ice 负载均衡机制研究

> [!abstract] 本节主线
> 原理一句话：**创建 `replica-group` 并绑定多个相同的 Ice 服务实例，供客户端轮询调用**。
> 本节给出一份**可直接落地的完整 icegrid.xml**，并揭示一个反直觉事实：**客户端会"粘"在第一次选中的实例上**。

##### 5.2.1 完整的 IceGrid XML 示例

```xml
<icegrid>
    <application name="MyPowerIce2">
    <properties id="MultiThreaded">
        <property name="Ice.ThreadPool.Client.Size" value="2"/>
        <property name="Ice.ThreadPool.Client.SizeMax" value="50"/>
        <property name="Ice.ThreadPool.Server.Size" value="10"/>
        <property name="Ice.ThreadPool.Client.SizeMax" value="100"/>
        <property name="IceBox.InheritProperties" value="1"/>
        <property name="IceBox.Override.ConnectTimeout" value="5000"/>
        <property name="IceBox.Trace.ServiceObsever" value="1"/>
    </properties>

    <server-template id="HelloServerTemp">
        <parameter name="id"/>
        <icebox id="HellowServer${id}" exe="java" activation="on-demand">
            <properties>
                <properties refid="MultiThreaded"/>
            </properties>
            <option>-Xmx512M</option>
            <option>IceBox.Server</option>
            <env>CLASSPATH=C:\ZeroC\Ice-3.5.1\lib\*;C:\project\TestIce\target\classes</env>
            <service name="OnlineBook" entry="com.hp.tel.serviceImp.BoxOnlineBook">
                <adapter name="OnlineBook" id="OnlineBook${id}" endpoints="default"
                         replica-group="OnlineBookRep"></adapter>
            </service>
        </icebox>
    </server-template>

    <replica-group id="OnlineBookRep">
        <load-balancing type="round-robin"/>
        <object identity="OnlineBook" type="::book::OnlineBook"/>
    </replica-group>

    <node name="node1">
        <server-instance template="HelloServerTemp" id="1"/>
        <server-instance template="HelloServerTemp" id="2"/>
    </node>
    <node name="node2">
    </node>
    </application>
</icegrid>
```

**XML 要素解读**：

| 元素 / 属性 | 值 / 说明 |
|---|---|
| `<properties id="MultiThreaded">` | **可复用的属性集**，通过 `<properties refid="MultiThreaded"/>` 引用 |
| `Ice.ThreadPool.Client.Size=2` / `SizeMax=50` | 客户端线程池：初始 2、最大 50 |
| `Ice.ThreadPool.Server.Size=10` | 服务端线程池初始 10 |
| `IceBox.InheritProperties=1` | IceBox 属性继承到服务 |
| `IceBox.Override.ConnectTimeout=5000` | **覆盖连接超时为 5000（ms）** |
| `IceBox.Trace.ServiceObsever=1` | 服务观察者跟踪开关 |
| `<option>-Xmx512M</option>` | **JVM 参数：堆上限 512M** |
| `<option>IceBox.Server</option>` | **入口类**（4.1.5 中可替换为 `Sl4jIceBoxServer`） |
| `<env>CLASSPATH=...</env>` | **环境变量**：`C:\ZeroC\Ice-3.5.1\lib\*`（**Ice 版本 3.5.1**）+ 业务 classes |
| `<service name=... entry=...>` | 服务名 + **入口类全限定名**（此处用了 4.4.4 的 `BoxOnlineBook`） |
| `<adapter name="OnlineBook" id="OnlineBook${id}" endpoints="default" replica-group="OnlineBookRep">` | **Adapter id 也用模板参数 `${id}` 区分**，并**挂载到 replica-group** |
| `<node name="node1">` 内两个 `<server-instance>` | **同一个 node1 上起两个实例**（id=1、id=2） |

> [!warning] 原文笔误与矛盾（显式标注）
> ① `Ice.ThreadPool.Client.SizeMax` 定义了**两次**：先 `value="50"`，后 `value="100"` —— **同一属性重复定义且值不同**；按原文顺序，Ice 通常以**后出现者为准（100）**，但**实际应删除重复项并明确取值**。
> ② `Ice.ThreadPool.Server.SizeMax` **未定义**（只定义了 Server 的 `Size`），与 5.5 的"三参数一组"不一致。
> ③ `<load-balancing type="round-robin/>` **引号未闭合**，正确应为 `type="round-robin"`。
> ④ `<service>` 标签在原文片段中**未闭合**（缺 `</service>`）。
> ⑤ `IceBox.Trace.ServiceObsever` 拼写应为 **`ServiceObserver`**。

> [!note] 部署密度
> **`node1` 上部署了 id=1 与 id=2 两个实例，`node2` 为空。** 这印证了 3.4.2 的结论："可在同一个服务器上部署多个 IceGrid Node"、"IceGrid 里可部署多个 IceBox 实例，可以是同一个 IceBox 的多个实例进程"。

##### 5.2.2 负载均衡是怎么生效的

**原理（原文归纳）**：

1. **通过定义 `replica-group` 并将服务的 Endpoint 绑定到此 Group 上**；
2. **多个服务实例 `server-instance` 上的同一个 replica-group 内的服务可实现负载均衡机制**；
3. **最后，再定义一个 Well-Known Object 的对象标识符供客户端引用**；
4. → **客户端无需编写任何代码即可实现透明的负载均衡**。

**客户端调用代码**：

```java
Ice.Communicator ic = Ice.Util.initialize(
    new String[] {"--Ice.Default.Locator=IceGrid/Locator:tcp -h localhost -p 4061"});
Ice.ObjectPrx base = ic.stringToProxy("OnlineBook");
OnlineBookPrx onlineBook = OnlineBookPrxHelper.checkedCast(base);
onlineBook.bookTicket(msg);
```

> [!note] 再次印证 3.5.7
> `stringToProxy("OnlineBook")` **没有 `@adapter`、没有端口**——只用 Well-Known Object 名，负载均衡完全交给 IceGrid。

##### 5.2.3 验证负载均衡（实验方法）

**服务端打印 endpoint 地址** `Current.con.getEndpoint()`，客户端调用后，**服务端发现日志中有信息**：

```text
adapter called at endpoint tcp -p 60678 times 210
```

**登录 icegridadmin 控制台，执行命令**：

```bash
adapter endpoints OnlineBookRep
```

**查看此 endpoint 属于哪个服务实例**，发现 **60678 端口是属于 `OnlineBook2` 这个服务实例的**（一共有两个）。

##### 5.2.4 关键行为：客户端会"粘"在某个实例上（反直觉，必背）

> [!warning] 易错点：轮询不是"每次调用换一个实例"
> **对于客户端，如果第一次 Proxy 调用了 `OnlineBook1` 这个服务，此后会一直调用这个服务，除非服务不可用，才会自动切换到 `OnlineBook2`。**
>
> 也就是说：**`round-robin` 是在"建立连接 / 解析地址"的粒度上做的，而同一个 Proxy 一旦绑定了某条连接，后续调用就一直复用它。**
> 这解释了 5.2.3 的实验现象：**210 次调用全部打在同一个 endpoint（60678）上**。

##### 5.2.5 客户端连接缓存与故障恢复的完整逻辑

**默认情况下，Ice 客户端运行时框架会缓存某个 Ice 服务的 TCP 连接，并优先使用这些缓存连接发起后来的服务访问。**

**当连接失效时的逐级降级流程（四步，必背）**：

1. **如果一个客户端代理所用的连接被关闭了**，下次调用时，**Ice 运行 API 会使用上次发起的 Locator 查询结果中缓冲的服务端 Endpoint 地址**；
2. **如果存在可用的已有连接，就复用该连接**；
3. **否则就针对 Endpoint 中的所有可用地址依次发起连接请求，直到某个连接成功建立**；
4. **若所有 Endpoint 都无法建立连接，则 Ice 会清空这些缓存的 Endpoint 地址，重新向 Locator 发出新的 Endpoint 查询请求**。

> [!note] 核心考点：三级缓存
> | 层级 | 内容 | 失效后行为 |
> |---|---|---|
> | ① **连接缓存** | 已建立的 TCP 连接 | 坏了 → 用缓存的 Endpoint 地址重连 |
> | ② **Endpoint 地址缓存** | 上次 Locator 查询的结果 | 全连不上 → 清空 |
> | ③ **Locator 查询** | 向 Registry 重新问 | 拿到新地址列表 |
>
> 这套"**连接 → 地址 → 重新寻址**"的三级降级，正是 3.3.2"服务部署位置变化可自动被客户端感知，客户端无需重启"的**具体实现**。

#### 5.5 Ice 性能调优

> [!abstract] 本节主线
> 一个参数组（**线程池 Size / SizeMax / SizeWarn**）+ 一个模型（**Leader-Follower**）+ 一个经验值（**CPU 核心数的 4~16 倍**）。

##### 5.5.1 线程池三参数

> [!warning] 默认值（必背）
> **Ice 默认的线程池大小为 1。**（这是很多人压测 Ice 打不上去的第一原因。）

**可进行动态改变，由 3 个参数决定**：

| 参数 | 含义 |
|---|---|
| **`Ice.ThreadPool.Server.Size`** | 线程池**最小线程** |
| **`Ice.ThreadPool.Server.SizeMax`** | 线程池**最大线程** |
| **`Ice.ThreadPool.Server.SizeWarn`** | 线程池**告警线程**，**当超过此阈值时，会生成一条默认警告日志**；**默认为 `SizeMax` 的 80%** |

##### 5.5.2 客户端也有线程池

- **当创建一个 Communicator 对象时，Ice 就会创建一个线程池捆绑到该 Communicator 对象上**。
- 因此，**客户端也存在如下线程池参数**：

```properties
Ice.ThreadPool.Client.Size
Ice.ThreadPool.Client.SizeMax
Ice.ThreadPool.Client.SizeWarn
```

> [!note] 与 3.2.6 对照
> 3.2.6 的 IceBox 配置里用的是 **`IceBox.ThreadPool.Server.*` / `IceBox.ThreadPool.Client.*`**（作用在 IceBox 上）；
> 5.2.1 与 5.5 用的是 **`Ice.ThreadPool.*`**（标准属性）。**两套前缀作用域不同，不要混写。**

##### 5.5.3 Leader-Follower 线程池模型（高频考点）

**动机**：**为了减少线程上下文切换**，Ice 采用 **Leader-Follower 线程池模型**。

**模型的三种身份**：

| 身份 | 说明 |
|---|---|
| **leader** | 负责**等待网络 I/O 事件** |
| **follower** | **等待成为 Leader** |
| **processor** | **干活中的状态** |

**基本原则（五步，必背）**：

1. **永远最多只有一个 leader**，而**所有 follower 都在等待成为 Leader**；
2. **线程池启动时会自动产生一个 Leader**，**负责等待网络 I/O 事件**；
3. **当有一个事件产生时，Leader 线程首先通知一个 Follower 线程将其提拔为新的 Leader**；
4. **然后让自己（原 Leader）处理这个网络事件**；
5. **处理完毕后加入 Follower 线程等待队列**，等待下次成为 Leader。

**收益**：

- **可以增强 CPU 高速缓存的相似性**；
- **消除动态内存分配和线程间的数据交换**。

**设置经验值**：

| 场景 | 建议值 |
|---|---|
| **一般线程池** | **CPU 核心数的 1~4 倍** |
| **Ice（因 Leader-Follower 降低了上下文切换代价）** | **可设置得更大，比如 CPU 的 4~16 倍** |

> [!note] 核心结论
> **因为 Leader-Follower 消除了"事件队列 + 线程间数据交接"这两大开销，Ice 的线程池可以开得比常规建议（1~4 倍核数）大得多——4~16 倍核数。**
> 调优起点：**先改 `Ice.ThreadPool.Server.Size`（默认 1 太小）**，再按 CPU 核数的 4~16 倍设 `SizeMax`。

> [!question] 第 5 章自测
> 1. 异步调用模型的四步是什么？为什么说"异步的响应时间反而变长"？
> 2. 异步框架为什么必须维护队列 + 守护线程池？
> 3. `begin_xxx` 的两个变体分别是什么？共同点是什么？
> 4. `Ice.AsyncResult` 保存哪些信息？`end_xxx` 在未完成时会怎样？
> 5. 回调模式的类名命名规则是什么？`response` / `exception` 各在什么时候触发？
> 6. 异步调用与本地优化（`UseSharedCommunicator`）为什么冲突？两种解决方法分别是什么？优先选哪个？
> 7. 用 `ice_isCollocationOptimized()` / `ice_collocationOptimized(false)` 的语义是什么？
> 8. Ice 负载均衡的三要素（replica-group / Endpoint 绑定 / Well-Known Object）分别起什么作用？
> 9. 客户端第一次选中某实例后，后续调用会怎样？这解释了什么实验现象？
> 10. 连接失效后的三级降级流程是什么？
> 11. Ice 默认线程池大小是多少？`Size` / `SizeMax` / `SizeWarn` 各是什么？`SizeWarn` 默认值怎么算？
> 12. Leader-Follower 模型的三种身份与五步原则是什么？它的两个收益是什么？
> 13. 常规线程池建议是多少倍核数？Ice 呢？为什么 Ice 可以更大？

---

## 未纳入源文件

> [!warning] 语料缺失说明
> 本笔记由 5 个语料文件合并而成，覆盖第 1-5 章。**语料中缺失的内容如实标注如下，未做任何补写：**
>
> | 缺失位置 | 说明 |
> |---|---|
> | **第 5.3 节、第 5.4 节** | 第 5 章语料直接从 `5.2` 跳到 `5.5`，**这两个小节在语料中完全不存在**，主题未知 |
> | **第 3.5.2 节 `icegridadmin` 命令列表** | 原文以 `..` 省略，仅给出 `application` 一条 |
> | **第 4.4.3 节监控指标落库实现** | 原文只给出日志打印（begin/success/error），**未给出响应时间与故障率的统计与上报代码** |
> | **全书页码** | 语料为纯文本抽取，**无 `<<<PAGE n>>>` 页码标记**，故标题未带页码，仅保留章节编号 |

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. TCP 的三个硬伤是什么？RDMA 从软件、硬件两层分别怎么补救？Java 几开始支持？
> 2. 经典 J2EE 的 RMI / JNDI / Java 消息队列分别被什么取代？两个趋势是什么？
> 3. Ice 相对 CORBA 保留/砍掉/增加了什么？
> 4. Ice 平台的三大部分（Slice 工具 / Ice 容器和命令 / Ice 运行库）各包含什么？各自对应什么文件形态？
> 5. Ice 开发流程六步分别是什么？第 4 步的产物类比 J2EE 的什么文件？
> 6. Ice Object 的三条特性？Object Adapter 的三大功能？ASM 是什么表？
> 7. Proxy 调用远程方法的 5 个步骤？Proxy 携带的 4 类信息？
> 8. Direct Proxy 与 Indirect Proxy 的两种写法？哪种需要 Well-Known Object？没有 Location Service 会怎样？
> 9. IceGrid 下 Indirect Proxy 调用的三步？Replication 的写法与它的目标？
> 10. Slice 的 8 种基本类型、4 种复合类型？`dictionary` 的 key 有哪些限制？`struct` 为什么不能嵌套定义？
> 11. 为什么不宜用 `string` 传文件？`out` 参数与 `idempotent` 各解决什么问题？`idempotent` 的风险是什么？
> 12. 服务端生成类图里 `_XxxDisp`、`XxxOperations`、`XxxOperationsNC` 各是什么？为什么要把方法外置？
> 13. 客户端生成类图里 `XxxPrxHelper`、`XxxDelD`、`XxxDelM` 各是什么？
> 14. `stringToProxy` 与 `checkedCast` 的职责？`checkedCast` 返回 null 意味着什么？
> 15. Communicator 在客户端与服务端各扮演什么角色？为什么必须 `destroy()`？
> 16. 服务端 Dispatch 的七步流程？Ice 用小端还是大端？Java 呢？
> 17. IceBox 的 `Service` 接口两个方法？共享 Communicator 时 `stop()` 与 Adapter 命名要注意什么？
> 18. `IceBox.Service.name=entry_point[--key=value] [args]` 四段的含义？
> 19. `IceBox.UseSharedCommunicator` 的作用、效果、为什么不默认开启、共享后的副作用？
> 20. `ThreadPool.Server.Size / SizeMax / SizeWarn` 的含义？`Ice.ACM` 是什么？
> 21. 多个服务能否共用同一 Endpoint？为什么？
> 22. Registry 主从同步的价值？Locator 返回 direct 还是 indirect proxy？为什么？
> 23. IceBox 与 Registry 联动要加哪三行？`AdapterId` 为什么是关键？
> 24. `service@adapterId` 与 `service` 两种定位方式的区别？
> 25. Node 的三个目标？`IceGrid.Node.Name` / `Data` / `Endpoints` 的作用？启动顺序？
> 26. Node 自动生成的 Server 配置在哪个目录？`config` 与 `config_xxxx` 的区别？
> 27. IceGrid 的组成？`icegridadmin` / `icdGridGUI` / `icepatch` 各干什么？
> 28. IceGrid XML 四层结构（application / server-template / replica-group / node）的作用？`on-demand` 是什么？
> 29. `round-robin` 与 `adaptive` 的区别？`n-replicas="0"` 是什么意思？
> 30. `application add` / `service list` / `service describe` 三条命令的作用？
> 31. Ice 自带 `Logger` 的 5 个方法？默认输出到哪个文件？怎么换成 LogBack（业务 + Ice 自身两层）？
> 32. 多实例日志冲突的根因与解法？`${AppId}` 是怎么从 Grid.xml 传到 logback.xml 的？
> 33. `IceClientUtil` 解决了标准写法的哪三个问题？双重检查锁 + volatile 的作用？空闲多久回收、检查间隔多少？
> 34. 反射建 Proxy 的类名约定？用 `uncheckedCast` 还是 `checkedCast`？为什么？
> 35. 集成 Spring 的两条要求？为什么一个 JVM 只能有一个 SpringContext？
> 36. A 调 B：走 Bean 直调 vs 走 Ice 远程，各自的三个缺陷/优点？结论是什么？
> 37. 服务质量监控的四项内容？`Ice.Current` 的 `adapter` / `id` / `conn`？`local address` 与 `remote address` 分别指谁？
> 38. `DispatchStatus` 三个枚举值？`PerfDispatchInterceptor` 的 `id2ObjectMAP` 与 ASM 的关系？
> 39. 异步调用 `begin_xxx` / `AsyncResult` / `end_xxx` 的职责？回调类的命名规则与两个抽象方法？
> 40. 异步与本地优化冲突的原因与两种解法？
> 41. 客户端连接缓存的三级降级流程？为什么客户端会"粘"在第一次选中的实例上？
> 42. Ice 默认线程池大小？Leader-Follower 的三种身份与五步原则？线程池建议设为核数的几倍？

## 相关笔记

- [[RPC]]
- **CORBA**
- **RMI**
- [[Zookeeper]]
- **RDMA**
- **IceGrid**
- **IceBox**
- **Slice**
- **Ice Object**
- **Proxy**
- **Servant**
- **Facet**
- **ACM**
- **Spring**
- **SLF4J**
- **Logback**
- **Leader-Follower**

