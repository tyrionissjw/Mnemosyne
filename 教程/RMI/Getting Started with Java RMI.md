---
title: "Getting Started with Java RMI"
source: "6a7179be26204e07.txt"
author: ""
tags:
  - Java/分布式通信
  - RPC
  - 序列化
  - 教程
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 892
---

# Getting Started with Java RMI

> [!abstract] 全文主线
> 一篇 Java RMI 入门文，完整走一遍"写服务端 → 注册服务 → 写客户端"：
> **② `2.` Creating the Server**（`2.1` 定义契约：接口须继承 `java.rmi.Remote`、方法须声明 `RemoteException`、参数须 `Serializable`；`2.2` 实现：**业务实现里移除 `RemoteException` 声明**以免 RMI 入侵业务类，**未在接口中定义的方法对客户端不可见**）→ **③ `3.` Registering the Service**（`3.1` 用 `UnicastRemoteObject.exportObject` 创建 **Stub**；`3.2` 创建 **Registry**；`3.3` 绑定 Stub，**key 必须唯一**）→ **④ `4.` Creating the Client**（先定位 Registry，再按 key 查找服务）。
> 一句话记忆：**Remote 接口定契约 → 实现类不污染业务 → `exportObject` 导出 Stub → `Registry` 按 key 绑定 → 客户端 `lookup(key)` 拿 Stub 调远程方法。**

> [!info] 原文结构说明
> 语料保留了编号 `2 / 2.1 / 2.2 / 3 / 3.1 / 3.2 / 3.3 / 4`（**`1` 缺失**，疑为抽取丢失），要点文字完整，**示例代码在抽取中丢失**。
> 本笔记**如实保留原编号、不擅自补 `1`**；代码按该标题下的标准形态补出并统一用 `> [!note] 补充` 标注；原文已写出的结论原样保留。

**目录**

| 编号 | 主题 | 一句话 |
|---|---|---|
| 2 | Creating the Server | 两步：定义契约接口 + 创建实现 |
| 2.1 | Defining the Contract | 继承 `Remote`；方法声明 `RemoteException`；参数 `Serializable` |
| 2.2 | Implementation | **移除 `RemoteException` 声明**；接口外的方法客户端不可见 |
| 3 | Registering the Service | 绑定到 RMI registry |
| 3.1 | Creating a Stub | `UnicastRemoteObject.exportObject(obj, port)`；port=0 随机 |
| 3.2 | Creating a Registry | 本地/远程创建注册服务 |
| 3.3 | Binding the Stub | **每个绑定必须有唯一的 key** |
| 4 | Creating the Client | 定位 Registry → 按 key 查找服务 |

---

### 2 Creating the Server

> [!note] 原文要点（原样保留）
> **两步：**
> **① 创建一个接口代表客户端/服务端的契约。**
> **② 创建接口实现。**

| 步骤 | 产物 | 说明 |
|---|---|---|
| ① | **契约接口** | **代表客户端/服务端的契约（contract）** —— 双方都认的方法签名 |
| ② | **接口实现** | 服务端真正的业务实现（远程对象） |

> [!note] 核心考点：契约接口的三条硬性规则（2.1 展开）
> RMI 的"契约"不是随便一个接口——必须满足三条约束，否则运行期报错。

#### 2.1 Defining the Contract

> [!note] 原文要点（原样保留，逐条）
> **接口必须继承 `java.rmi.Remote`，并且接口中方法都必须声明抛出 `java.rmi.RemoteException`。**
> **方法参数类型必须实现 `java.io.Serializable` 接口。**
> **对于 Server 端，需要创建上面接口的实现作为远程对象。对于 client 端，RMI 库动态创建一个实现叫做 Stub。**

```java
// 补充：契约接口
import java.rmi.Remote;
import java.rmi.RemoteException;

public interface MessengerService extends Remote {          // ① 必须继承 java.rmi.Remote

    String sendMessage(String message) throws RemoteException;  // ② 方法必须声明 RemoteException
}
```

**三条规则**：

| 规则 | 原文表述 | 违反后果 |
|---|---|---|
| ① 继承 `Remote` | **接口必须继承 `java.rmi.Remote`** | 不是远程接口，无法导出 |
| ② 声明 `RemoteException` | **接口中方法都必须声明抛出 `java.rmi.RemoteException`** | 编译/导出时报错 |
| ③ 参数可序列化 | **方法参数类型必须实现 `java.io.Serializable` 接口** | 运行期 `NotSerializableException` |

```java
// 补充：参数类型必须可序列化
public class Message implements java.io.Serializable {     // ③ 必须实现 Serializable
    private static final long serialVersionUID = 1L;       // 建议显式声明
    private String content;
}
```

> [!note] 核心考点：Stub 是怎么来的
> 原文：**"对于 Server 端，需要创建上面接口的实现作为远程对象。对于 client 端，RMI 库动态创建一个实现叫做 Stub。"**
> | 端 | 谁提供实现 |
> |---|---|
> | **Server** | **我们手写**的实现类 = **远程对象（remote object）** |
> | **Client** | **RMI 库动态创建**的实现，叫做 **Stub（存根）** |
>
> Stub 是**客户端的本地代理**：调用它的方法 → 它把调用**序列化**发给服务端 → 服务端执行 → 结果**反序列化**回传。
> 客户端代码看起来像本地调用，实际走的是网络。

> [!warning] 易错点
> ① 忘记 `extends Remote` → `exportObject` 时抛 `RemoteException: object is not an instance of Remote`。
> ② 忘记 `throws RemoteException` → 该接口**不是合法远程接口**，运行时失败。
> ③ 参数**未实现 `Serializable`** → 运行期才报错（编译期不检查），这是最隐蔽的一条。
> ④ `Serializable` 类的**所有字段**也必须可序列化（或用 `transient` 排除）。

#### 2.2 Implementation

> [!note] 原文要点（原样保留，逐条）
> ① **可以看到从方法定义中移除了 `RemoteException` 声明，因为业务方法几乎不会抛出该异常，它只是用于 RMI 通讯时的异常，这样移除该异常声明也可以保证业务类没有被 RMI 入侵。**
> ② **任何定义在该实现类但是没定义在 `MessengerService` 接口中的方法，都对客户端不可见。**

```java
// 补充：实现类
public class MessengerServiceImpl implements MessengerService {

    @Override
    public String sendMessage(String message) {        // ① 注意：这里没有 throws RemoteException
        return "Server received: " + message;
    }

    // ② 这个方法没定义在 MessengerService 接口中 → 客户端不可见
    public void internalHelper() { ... }
}
```

**要点 ①：为什么实现里可以不写 `RemoteException`？**

| 问题 | 解答 |
|---|---|
| 接口声明了 `throws RemoteException`，实现类可以不声明吗？ | **可以** —— Java 允许**实现类缩小（乃至移除）**接口方法声明的受检异常 |
| 为什么原文建议这么做？ | **业务方法几乎不会抛出 `RemoteException`**；它只是用于 **RMI 通讯时的异常** |
| 好处 | **保证业务类没有被 RMI 入侵**（保持业务类的纯粹性，不依赖 RMI 细节） |

> [!note] 核心考点
> 原文这句话体现了**"隔离技术细节"**的设计思想：**契约（接口）承担 RMI 的约束，实现（业务类）保持干净。**
> 这样业务类可以脱离 RMI 单独单测，将来换成 gRPC/HTTP 也不用改业务代码。

**要点 ②：可见性规则**

> [!warning] 易错点（原文明确）
> **任何定义在该实现类但没有定义在 `MessengerService` 接口中的方法，都对客户端不可见。**
> 原因：客户端拿到的是 **Stub**，而 Stub 实现的是**接口**（`MessengerService`），它**只知道接口里的方法**。
> 后果：实现类里加的 public 方法**客户端调不到**（编译期就报错——因为 Stub 的类型是接口）。
> 对策：**要暴露给客户端的方法，必须先在契约接口里声明。**

---

### 3 Registering the Service

> [!note] 原文要点（原样保留）
> **一旦创建了服务端实现，需要将其绑定到 RMI registry。**

| 步骤 | 说明 |
|---|---|
| 前置 | 已创建服务端实现（远程对象） |
| 动作 | **将其绑定到 RMI registry** |
| 分解 | 3.1 创建 Stub → 3.2 创建 Registry → 3.3 绑定 |

#### 3.1 Creating a Stub

> [!note] 原文要点（原样保留）
> **使用静态方法 `UnicastRemoteObject.exportObject` 去创建 stub 实现，stub 用于和 server 通过 RMI 协议通讯。第一个参数是 remote server 对象，第二个参数是用于暴露远程对象到 registry 的端口，使用 `0` 表示将随机使用端口。**

```java
// 补充：导出远程对象，得到 Stub
MessengerService server = new MessengerServiceImpl();

MessengerService stub = (MessengerService) UnicastRemoteObject.exportObject(
        server,     // ① 第一个参数：remote server 对象
        0           // ② 第二个参数：暴露远程对象到 registry 的端口；0 = 随机端口
);
```

| 要素 | 说明 |
|---|---|
| 方法 | **静态方法 `UnicastRemoteObject.exportObject(...)`** |
| 作用 | **创建 stub 实现** |
| Stub 用途 | **用于和 server 通过 RMI 协议通讯** |
| **参数 1** | **remote server 对象**（你的实现类实例） |
| **参数 2** | **用于暴露远程对象到 registry 的端口** |
| **参数 2 = `0`** | **表示将随机使用端口**（匿名端口，由系统分配） |
| 返回值 | 需要**强转**为契约接口类型 |

> [!note] 核心考点
> `exportObject` 做了什么：把普通对象**变成可被远程访问的远程对象**，并返回一个 **Stub**（可序列化的客户端代理）。
> 端口 `0` 的含义：**不固定监听端口**，由 OS 随机分配一个空闲端口——**客户端不需要知道它**（客户端只连 Registry，Registry 里记录了真实地址）。

> [!warning] 易错点
> ① 端口参数**不是** Registry 的端口（Registry 默认 1099）——它是**远程对象自身**的通信端口，别混淆。
> ② 忘了强转返回值 → 编译错误（`exportObject` 返回 `Remote`）。
> ③ 导出的对象若**没有无参构造 / 不可序列化**会失败。

#### 3.2 Creating a Registry

> [!note] 原文要点（原样保留，逐条）
> **可以在本地创建一个注册服务或者在远程创建注册服务。**
> **下面是本地创建一个注册服务，该服务可以被 stub 绑定以及被客户端发现。**

```java
// 补充：本地创建 Registry（默认端口 1099）
Registry registry = LocateRegistry.createRegistry(1099);

// 补充：也可指定端口
Registry registry = LocateRegistry.createRegistry(2020);
```

| 要点 | 说明 |
|---|---|
| 两种选择 | **在本地创建**注册服务，**或者在远程创建**注册服务 |
| 创建方法 | **`LocateRegistry.createRegistry(port)`** |
| 默认端口 | **1099** |
| 该 Registry 的用途 | **可以被 stub 绑定**，以及**被客户端发现**（原文明确两点） |

> [!note] 核心考点：Registry 是什么
> **RMI Registry = 一个"名字 → 远程对象引用"的目录服务**，类似 DNS 或 JNDI。
> 它解决的核心问题：**客户端怎么找到服务端**——客户端只需知道 **Registry 的主机+端口** 和 **服务的 key**，不必知道远程对象的真实地址与端口。

> [!warning] 易错点
> ① `createRegistry` 是**在本 JVM 内启动**一个 Registry；若 Registry 已在别的进程运行，应改用 **`LocateRegistry.getRegistry(host, port)`**（连已有的），重复 `createRegistry` 会报 **端口占用**。
> ② Registry 与远程对象**可以用不同端口**（对象端口常随机，Registry 固定 1099）。

#### 3.3 Binding the Stub

> [!note] 原文要点（原样保留，逐条）
> **每个绑定必须有唯一的 key。**
> **现在远程服务可以对任何可以连接到注册服务的客户端可用。**

```java
// 补充：绑定 Stub 到 Registry
registry.bind("messengerService", stub);       // key = "messengerService"
// 也有 rebind()（覆盖同名绑定）与 unbind()（解绑）
```

| 要点 | 说明 |
|---|---|
| 绑定 API | `registry.bind(key, stub)` |
| **key 要求** | **每个绑定必须有唯一的 key**（原文明确） |
| 重复绑定后果 | 抛 `AlreadyBoundException` |
| 效果 | **远程服务可以对任何可以连接到注册服务的客户端可用** |
| 变体 | `rebind()`（已存在则覆盖）、`unbind()`（解绑）、`list()`（列出所有 key） |

> [!warning] 易错点
> ① **`bind()` 不覆盖**：重复绑定同名 key 抛 `AlreadyBoundException`。想覆盖用 **`rebind()`**。
> ② key 是**全局唯一**的字符串，命名要有规范（如 `com.example.MessengerService`），避免不同服务撞名。
> ③ 绑定的是 **Stub** 而不是原始对象——直接绑原始对象会失败（不可序列化/未导出）。

---

### 4 Creating the Client

> [!note] 原文要点（原样保留）
> **首先定位 Registry，之后查找需要调用的服务通过 key。由于该例子在本地运行注册服务，因此 `getRegistry()` 无需参数，否则需要不同的机器名和端口。**

```java
// 补充：客户端
import java.rmi.registry.LocateRegistry;
import java.rmi.registry.Registry;

public class Client {
    public static void main(String[] args) throws Exception {
        // ① 首先定位 Registry（本地 → 无需参数）
        Registry registry = LocateRegistry.getRegistry();
        // 远程场景：LocateRegistry.getRegistry("192.168.1.10", 1099);

        // ② 通过 key 查找需要调用的服务
        MessengerService service = (MessengerService) registry.lookup("messengerService");

        // ③ 像本地方法一样调用（实际走网络）
        String result = service.sendMessage("Hello RMI");
        System.out.println(result);
    }
}
```

| 步骤 | 说明 |
|---|---|
| ① **定位 Registry** | `LocateRegistry.getRegistry()` |
| ② **按 key 查找服务** | `registry.lookup("key")` → 返回 Stub，需强转为契约接口 |
| ③ 调用 | 拿到 Stub 后像本地对象一样调方法 |

**`getRegistry()` 的参数规则**（原文明确）：

| 场景 | 调用形式 | 说明 |
|---|---|---|
| **Registry 在本地（同一主机、默认端口）** | **`getRegistry()` —— 无需参数** | 原文示例场景 |
| Registry 在**其他机器**或**非默认端口** | `getRegistry(host)` 或 `getRegistry(host, port)` | **需要不同的机器名和端口** |

```java
// 补充：远程 Registry 的三种重载
LocateRegistry.getRegistry();                       // localhost:1099
LocateRegistry.getRegistry("rmi.example.com");      // 指定主机，端口 1099
LocateRegistry.getRegistry("rmi.example.com", 2020);// 指定主机与端口
```

> [!note] 核心考点
> 客户端**永远只与 Registry 通信一次**（拿 Stub），之后的**方法调用直连远程对象**（走随机端口）。
> 这也是为什么原文强调 Registry 必须"**可以被 stub 绑定以及被客户端发现**"——它是**唯一的发现入口**。

> [!warning] 易错点
> ① `lookup()` 返回类型是 `Remote`，**必须强转**为契约接口。
> ② 客户端 classpath 必须**同时有契约接口**（否则无法编译/反序列化）——服务端与客户端要共享这个接口 jar。
> ③ 客户端调用抛 **`RemoteException`**（网络故障、服务未绑定），**必须捕获处理**。
> ④ 跨机器时若只配了 Registry 端口而**随机端口被防火墙拦截**，会出现"能 lookup 但调用超时"。

> [!question] 自测
> 1. 契约接口的三条硬性规则？
> 2. 为什么实现类可以去掉 `RemoteException` 声明？好处？
> 3. 实现类中未在接口声明的方法，客户端能看到吗？为什么？
> 4. `exportObject` 两个参数的含义？`0` 表示什么？
> 5. Registry 的默认端口？创建方法？
> 6. `createRegistry` 与 `getRegistry` 的区别？
> 7. 绑定的 key 有什么要求？重复绑定会怎样？想覆盖用什么？
> 8. 客户端两步是什么？
> 9. `getRegistry()` 何时可以无参？
> 10. Stub 是谁创建的？作用？

---

### 补充 A 核心 API 速查表

> [!note] 补充
> 语料未给出完整 API，此处为复习用结构化补全。

| API / 类型 | 作用 |
|---|---|
| `java.rmi.Remote` | 远程接口标记（**契约接口必须继承**） |
| `java.rmi.RemoteException` | 远程调用异常（**接口方法必须声明**） |
| `java.io.Serializable` | 参数/返回值必须实现 |
| **`UnicastRemoteObject.exportObject(obj, port)`** | **导出远程对象并返回 Stub**；`port=0` 随机 |
| `UnicastRemoteObject` 的子类写法 | 实现类 `extends UnicastRemoteObject` 也可（构造时自动导出） |
| **`LocateRegistry.createRegistry(port)`** | **在本 JVM 创建 Registry**（默认 1099） |
| **`LocateRegistry.getRegistry()`** | **定位 Registry**（本地无参） |
| `getRegistry(host)` / `getRegistry(host, port)` | 远程 Registry |
| `registry.bind(key, stub)` | 绑定（**key 必须唯一**） |
| `registry.rebind(key, stub)` | 绑定或覆盖 |
| `registry.unbind(key)` | 解绑 |
| `registry.lookup(key)` | **查找服务**（返回 Stub） |
| `registry.list()` | 列出所有 key |
| `Naming.bind("//host:port/key", obj)` | 基于 URL 的绑定（另一种风格） |
| `UnicastRemoteObject.unexportObject(obj, true)` | 取消导出 |

**默认端口速记**：

| 组件 | 默认端口 |
|---|---|
| **RMI Registry** | **1099** |
| 远程对象自身 | 由 `exportObject` 第二参数决定（`0` = 随机） |

---

### 补充 B 调用链路全景

> [!note] 补充
> 把 2/3/4 三节串成完整链路。

```mermaid
sequenceDiagram
    participant S as 服务端 JVM
    participant R as Registry(:1099)
    participant C as 客户端 JVM
    S->>S: new MessengerServiceImpl()
    S->>S: UnicastRemoteObject.exportObject(obj, 0)
    S->>R: bind("messengerService", stub)
    C->>R: getRegistry() 定位
    C->>R: lookup("messengerService")
    R-->>C: 返回 Stub（含真实地址与端口）
    C->>S: stub.sendMessage("Hello")（序列化参数）
    S->>S: 执行真实方法
    S-->>C: 返回结果（序列化）
```

| 阶段 | 涉及组件 | 端口 |
|---|---|---|
| 导出 | `exportObject` | 对象端口（常随机） |
| 注册 | Registry | **1099** |
| 发现 | `lookup` | 1099 |
| **真正调用** | **客户端 ↔ 远程对象** | **对象端口（非 1099！）** |

> [!warning] 易错点（网络排障第一号问题）
> **只开放 1099 端口是不够的**——远程对象的通信端口（尤其 `exportObject(obj, 0)` 时的随机端口）也需可达。
> 现象：`lookup` 成功但**调用超时/连接被拒**。
> 对策：指定固定端口（`exportObject(obj, 4000)`）并放行，或配置 `java.rmi.server.hostname`。

---

### 补充 C 与同类 RPC 技术对比

> [!note] 补充
> 语料未涉及对比，此处为选型复习补全。

| 技术 | 语言 | 协议/序列化 | 服务发现 | 现状 |
|---|---|---|---|---|
| **Java RMI** | **仅 Java** | JRMP / Java 原生序列化 | **RMI Registry** | **遗留技术**，JDK 内置但新项目基本不用 |
| gRPC | 多语言 | HTTP/2 + **Protobuf** | 需外部（etcd/Consul/K8s） | **现代微服务主流** |
| Dubbo | Java 为主 | Dubbo 协议 + 多种序列化 | **注册中心**（Zookeeper/Nacos） | 国内微服务主流 |
| Thrift | 多语言 | 自有协议 + 自有序列化 | 需外部 | Facebook 系 |
| Hessian / Burlap | 多语言 | HTTP + 二进制/XML | 无（直连） | 轻量，老项目可见 |
| Spring HTTP Invoker | 仅 Java | HTTP + Java 序列化 | 无 | 已弃用 |
| WebService（SOAP） | 多语言 | HTTP + **XML/SOAP** | UDDI（少用） | 企业级遗留 |

**RMI 的固有短板**：

| 短板 | 说明 |
|---|---|
| **语言绑定** | 只能 Java ↔ Java，无法跨语言 |
| **序列化脆弱** | Java 原生序列化**对类版本极度敏感**（`serialVersionUID` 不匹配即失败），且**有反序列化安全漏洞** |
| **穿越防火墙困难** | 随机端口 + 非 HTTP 协议 |
| **无内建负载均衡/熔断** | 需自己搭 |
| **性能一般** | 原生序列化体积大、速度慢 |

**选型结论**：

1. **新项目不要用 RMI** —— 选 gRPC（跨语言）或 Dubbo（Java 生态）。
2. RMI 的现实价值：**理解 RPC 原理的教学样本**（Stub/Skeleton、Registry、序列化），以及**维护老系统**。
3. 它的 **Stub 思想**被后来的 Feign、gRPC Stub、Dubbo 代理一脉相承——**学 RMI 主要是学这个模型**。

> [!warning] 安全提醒
> **Java 原生反序列化**存在严重安全漏洞（经典 gadget chain RCE）。
> RMI 默认走原生序列化，**不要将 RMI 端口暴露到公网**；生产环境应加 `ObjectInputFilter`（JDK 9+）白名单。

> [!info] 记忆锚点
> 建议自己画一张"RMI 四要件图"：
> `Remote 接口（契约）→ 实现类（业务，不带 RemoteException）→ exportObject 导出 Stub → Registry 按唯一 key 绑定 → 客户端 getRegistry + lookup(key) → 拿到 Stub 直连调用`。
> 核心结论：**Registry 只负责"找到"（1099），真正的方法调用连的是远程对象自己的端口——这是排障时最容易忽略的一点。**

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. RMI 契约接口的三条硬性规则？
> 2. 为什么业务实现类要移除 `RemoteException` 声明？
> 3. 实现类中未在接口声明的方法，客户端能否调用？为什么？
> 4. `exportObject` 的两个参数分别是什么？第二参数传 `0` 的含义？
> 5. 导出后返回的是什么？需要强转吗？
> 6. Registry 的默认端口？创建与定位分别用什么方法？
> 7. `createRegistry` 与 `getRegistry` 的使用场景差别？
> 8. 绑定的 key 有什么要求？重复绑定抛什么？如何覆盖？
> 9. Registry 在 RMI 中解决什么问题？
> 10. 客户端的两个步骤？`lookup` 返回什么类型？
> 11. `getRegistry()` 什么时候可以无参？
> 12. **为什么只开放 1099 端口仍然可能调用失败？**
> 13. Stub 由谁创建？它与服务端实现的关系？
> 14. `Serializable` 的要求适用于哪些地方？
> 15. 为什么建议显式声明 `serialVersionUID`？
> 16. RMI 相对 gRPC 的主要短板？新项目选谁？
> 17. RMI 的反序列化安全风险？如何防护？

## 相关笔记

- **RMI**
- [[RPC]]
- **远程调用**
- **Stub**
- **Java序列化**
- **服务发现**
- **分布式通信**
- [[gRPC]]
- **Apache Dubbo**
- **代理模式**
- **RemoteException**
- **JNDI**

