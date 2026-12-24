---
title: "Reliable Messaging with JGroups"
source: "ae59c236e33e03d9.txt"
author: ""
tags:
  - Java/分布式
  - JGroups
  - 组播通信
  - 集群成员管理
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 6578
---

# Reliable Messaging with JGroups

> [!abstract] 全文主线
> 一篇以**可运行 Demo** 串联起来的 **JGroups** 入门教程：配依赖与网络 → 建 `JChannel` → 连集群 → 监听 `View` 感知成员进出 → 广播/点对点收发 `Message` → 用 `getState()/setState()` 做**状态转移（State Transfer）**。
> 一句话记住 JGroups 的边界：**它只负责"可靠的组播消息 + 成员视图管理"，不做序列化协商、不做分布式锁**（那些是上层框架如 Infinispan、**Atomix** 的事）。

> [!warning] 语料完整性说明
> 本语料为 DOCX 抽取文本，存在以下缺失，**如实标注，不推测补写**：
> - 第 1 节"概述"的职责列表正文（"它提供给如下功能："之后无内容）；
> - 2.1 Maven Dependency 的 `pom.xml` 片段；
> - 2.2 的 IPv4 具体配置代码；3.2 / 3.3 / 3.4 / 5.1 / 5.2 / 5.3 / 6 / 7 的示例片段（部分可由文末**完整源码**反推）；
> - 章节编号 **缺 3.1**（`3. JChannels` 之后直接是 `3.2. Connecting a Channel`）。
>
> 文末附录的 **`JGroupsMessenger` 完整源码保存完好**，是本篇最有价值的复习材料，全文保留。

---

## 1. 概述

- **JGroups** 是一个**可靠的消息交换 API（reliable messaging exchange API）**。
- 它提供给如下功能：

> [!info] 原文此处缺失
> 语料在"它提供给如下功能："之后**没有任何正文**（推测原为 feature 列表，抽取时被丢弃）。
> 结合后文可确证的能力至少包括：**可靠消息传输、集群成员管理（View）、消息状态转移（State Transfer）**。

> [!note] 定位补充（区分工程边界）
> JGroups 解决的是"**一组节点之间如何可靠收发消息、如何就"谁在集群里"达成一致**"。
> 至于缓存一致性、选主、分布式锁这类语义，属于**上层库**（如 Infinispan、**Hazelcast** 早期版本）在 JGroups 之上再做的事。

## 2. Setup

### 2.1. Maven Dependency

> [!info] 原文此处缺失
> 原文仅留标题，依赖坐标代码块丢失。回忆要点：**核心坐标 `org.jgroups:jgroups`**；本文示例还用到了 **`commons-cli`**（命令行参数解析）。

### 2.2. Networking

> [!warning] 高频踩坑（本篇最强易错点）
> **JGroups 默认使用 IPv6。** 这**可能导致应用无法启动**。
> 为了避免该错误，**显式配置 IPv4**。

常见做法是给 JVM 加系统属性（具体取值原文代码块缺失，此处给出业界通用写法，标注为补充）：

```
-Djava.net.preferIPv4Stack=true
```

> [!note] 为什么这条很重要
> 现象是"Demo 跑不起来且报错信息指向网络/组播"，很容易误判成防火墙或端口问题。
> 遇到 JGroups 启动即失败，**第一件事就是把 IPv4 栈打开**。

## 3. JChannels

`JChannel` 是 JGroups 的**核心入口**，代表"本节点连入集群的那根管道"。

创建方式：**通过在构造函数的参数中加入一个配置文件名**来创建 `JChannel`；**如果忽略该文件名，则默认在当前目录去寻找 `udp.xml`**。

```java
// 指定配置文件
channel = new JChannel("src/main/resources/udp.xml");

// 忽略文件名 → 默认在当前目录找 udp.xml
channel = new JChannel();
```

> [!note] 关键结论
> 配置文件决定底层**协议栈**（UDP 组播 / TCP、发现协议、故障检测、可靠重传、分片、加密等）。
> `udp.xml` / `tcp.xml` 通常从 jgroups jar 里拷出来改，**不要手写协议栈**。

> [!warning] 原文缺此节
> 原文编号从 `3. JChannels` 直接跳到 `3.2`，**缺 3.1**，未留下任何标题线索，如实标注。

### 3.2. Connecting a Channel

- 在我们创建 channel 后，**需要加入 cluster**。
- 一个 **cluster（集群）** 由**一组交换信息的 node（节点）** 组成。
- 加入 cluster **需要一个 cluster 名称**。
- **第一个节点加入 cluster 时，如果 cluster 不存在，会创建它。**

```java
channel.connect(clusterName);
```

> [!note] 考点：集群是"惰性创建"的
> 没有独立的"创建集群"API。谁先来谁就是创始人，集群的生命周期 = **第一个节点连入到最后一个节点离开**。

### 3.3. Naming a Channel

- 节点**由名称标识**，以便对等方可以**发送消息**并**接收有关谁正在进入和离开集群的通知**。
- JGroups **会自动分配一个名称**给节点，**或者手动设置**。

```java
channel.name(userName);   // 手动设置节点名
```

> [!warning] 易错点
> 不设置名称时，JGroups 给的是**随机生成的地址串**（很长且不可读）。
> 而 Demo 里所有**点对点寻址都靠"名称字符串匹配"**（见 `getAddress()`），所以**手动命名是刚需**，不是可选项。

### 3.4. Closing a Channel

- **如果我们希望对等方及时收到我们退出的通知，那么通道清理非常重要。**

```java
channel.close();   // 优雅关闭，其他节点会立刻收到 View 变更
```

> [!warning] 易错点
> 直接 `kill -9` / `System.exit()` 而不 `close()`，**不会**立即通知集群。
> 其余节点要等**故障检测超时**（SUSPECT/FD 协议）才把该节点剔出 View，期间**消息仍会往这个死节点发**。
> 所以：正常退出务必 `close()`。

## 4. Cluster View Changes

要点三条：

1. **JGroup 维护 cluster 的状态在 `View` 类中**；**每个 channel 有一个单独的网络 `View`**；**当 `View` 改变，它是通过 `viewAccepted()` 回调传递的**。
2. 使用方式：**继承 `ReceiverAdaptor` 类，并且覆盖 `viewAccepted()`** 实现。
3. **每个 `View` 包含一组 `Address` 对象**，它代表 cluster 中**每个成员**。
   通过 **`View.newMembers`** 和 **`View.leftMembers`** 去检测**新加入**或者**离开**的成员。

```java
@Override
public void viewAccepted(View newView) {
    if (lastView == null) {                       // 首次拿到的 View
        System.out.println("Received initial view:");
        newView.forEach(System.out::println);
    } else {
        List<Address> newMembers = View.newMembers(lastView, newView);
        List<Address> exMembers  = View.leftMembers(lastView, newView);
        // ... 打印 newMembers / exMembers
    }
    lastView = newView;                           // 记得更新基准
}
```

> [!note] 核心考点：为什么必须缓存 `lastView`
> `View.newMembers(oldView, newView)` / `View.leftMembers(oldView, newView)` 是**做差集**的静态方法。
> 不留存上一次的 View，就**算不出"谁新来了、谁走了"**，只能知道"现在有谁"。
> 这是 JGroups 成员管理最常见的写法，务必手熟。

> [!question] 自测
> 首次进入回调时（`lastView == null`）为什么不能调 `View.newMembers`？
> 答：没有"旧视图"可作差集，此时**整个 View 就是初始成员列表**，直接遍历打印即可。

## 5. Sending Messages

### 5.1. Broadcast Messages

- **`Message` 通过一个目的地（destination）和字节数组创建**。
- **如果 `Message` 目的地是 `null`，表示将发送给 cluster 所有 node（包括自己）**。

```java
Message message = new Message(null, messageString);   // 目的地为 null ⇒ 广播
channel.send(message);
```

> [!note] 关键结论 + Demo 中的约定
> **"包括自己"** 这四个字是广播语义的核心。Demo 里正是靠 `message.getDest() == null` 来判定"这是一条广播"，并据此**只统计广播消息的数量**：
> ```java
> // Only track the count of broadcast messages
> // Tracking direct message would make for a pointless state
> if (message.getDest() == null) {
>     messageCount++;
> }
> ```

### 5.2. Blocking Our Messages

- **如果不想看到自己发送的消息**，可调用：

```java
channel.setDiscardOwnMessages(true);   // 忽略自己发的消息
```

> [!warning] 易错点：两个"收不到自己的消息"的办法不是一回事
> | 做法 | 作用位置 | 效果 |
> |---|---|---|
> | `new Message(null, payload)` 目的地填自己的 Address | 发送端 | **根本没广播出去**，只有目标（自己）收到 |
> | `channel.setDiscardOwnMessages(true)` | **接收端过滤** | 消息**照常广播给所有人**，只是本地回调**不触发** `receive()` |
>
> 想做"广播但不自嗨"，用 **`setDiscardOwnMessages(true)`**；它对其他成员**完全透明**。

### 5.3. Direct Messages

- **发送直接（点对点）消息需要一个有效的地址**；
- 地址**通过 `View` 获取**。

```java
private Optional<Address> getAddress(String name) {
    View view = channel.view();
    return view.getMembers().stream()
               .filter(address -> name.equals(address.toString()))
               .findFirst();
}
```

> [!note] 实现细节
> 源码里是**拿 `address.toString()` 与用户输入的名字做字符串比较**——这就是为什么 3.3 里必须 `channel.name(userName)` 手动命名。
> 找不到时 `.orElseThrow(() -> new Exception("Destination not found"))`，所以**输入错名字会直接抛异常**。

## 6. Receiving Messages

- 接收消息：**覆盖 `ReceiverAdaptor` 类的 `receive()` 方法**。

```java
@Override
public void receive(Message message) {
    String line = "Message received from: " + message.getSrc()
                + " to: " + message.getDest()
                + " -> " + message.getObject();
    if (message.getDest() == null) {
        messageCount++;
        System.out.println("Message count: " + messageCount);
    }
    System.out.println(line);
}
```

| API | 含义 |
|---|---|
| `message.getSrc()` | **发送者** Address |
| `message.getDest()` | **目的地** Address；**为 `null` 表示广播** |
| `message.getObject()` | 负载反序列化后的对象（本例是 String） |

> [!warning] 易错点：`receive()` 在 JChannel 的线程里被调用
> 回调不在你自己的业务线程上执行，**别在 `receive()` 里做阻塞 I/O 或耗时处理**，否则会拖住整个协议栈的消息处理。生产环境应**丢给自己的线程池**。

## 7. State Exchange（状态转移）

> [!tip] 本节是全文技术含量最高的一节，务必展开复习
> 场景：**当一个节点加入网络，它需要获取关于集群的状态消息。JGroups 提供该机制。**

### 7.1 基本机制

- 当一个 Node 加入 cluster，**它通过调用 `getState()` 可获取状态**。
- **cluster 总是从最老的成员（oldest member）中获取 state 信息**。
- 调用方式为：`getState(null, 0)` —— **null 表示从最老的成员获取 state**（第二个参数 0 是超时）。

```java
// Start state transfer
channel.getState(null, 0);
```

### 7.2 状态的定义与序列化

- Demo 中加入 **`messageCount` 成员变量**用于统计**直接发送（原文如此，但代码实际统计的是广播，见下方矛盾标注）而非广播**的消息；**每个 Node 应该有不同的数值**。
- **JGroups 通过一个字节数组传递状态**：
  - 通过 **`InputStream`** 去**写入**状态（原文表述如此，方向见下方标注）；
  - **`OutputStream`** 让**新的 node 读取**（同上）。
- **如下 code 必须通过某种方法保证是线程安全的**。

> [!warning] 原文矛盾：输入输出流的方向写反了
> 正文写"通过 `InputStream` 去写入状态，`OutputStream` 让新的 node 读取"，与文末完整源码、`setState(InputStream)` / `getState(OutputStream)` 的签名**正好相反**。
> **以源码为准**：
>
> | 方法 | 签名 | 角色 | 方向 |
> |---|---|---|---|
> | `getState` | `public void getState(OutputStream output)` | **老成员**被调用 | **写出**自己的状态到 `OutputStream` |
> | `setState` | `public void setState(InputStream input)` | **新节点**被调用 | 从 `InputStream` **读入**状态并覆盖本地 |
>
> 记忆口诀：**提供方 O（Output），接收方 I（Input）**。

> [!warning] 原文矛盾：`messageCount` 统计的是哪类消息
> 7.2 正文说"统计**直接发送**（而非广播）的消息"，但源码 `receive()` 里的判定是 `if (message.getDest() == null) { messageCount++; }` —— **`getDest() == null` 恰恰代表广播**（见 5.1）。
> 源码注释也明写 "// Only track the count of broadcast messages"。
> **结论：正文笔误，实际统计的是广播消息。** 以源码为准。

### 7.3 覆盖 ReceiverAdapter 的另外两个方法

```java
@Override
public void getState(OutputStream output) throws Exception {
    // Serialize into the stream
    Util.objectToStream(messageCount, new DataOutputStream(output));
}

@Override
public void setState(InputStream input) {
    // NOTE: since we know that incrementing the count and transferring the state
    // is done inside the JChannel's thread, we don't have to worry about synchronizing
    // messageCount. For production code it should be synchronized!
    try {
        // Deserialize
        messageCount = Util.objectFromStream(new DataInputStream(input));
    } catch (Exception e) {
        System.out.println("Error deserialing state!");
    }
    System.out.println(messageCount + " is the current messagecount.");
}
```

> [!note] 核心考点：为什么这里不用同步也能跑
> `messageCount++`（在 `receive()` 里）与 `getState/setState`（由 JChannel 调用）**都发生在 JChannel 的同一个线程上**，天然串行，故 Demo 里不加锁也不会出现竞态。
> **但源码注释明确警告："For production code it should be synchronized!"** —— 一旦你**把 `receive()` 的处理丢到业务线程池**（6 节的推荐做法），这个前提立刻失效，必须加锁或改用 `AtomicInteger`。

> [!warning] 易错点
> `setState()` 里 catch 掉异常后**没有中断流程**，`messageCount` 会保持旧值继续运行。生产代码应**要么Fail Fast，要么设明确默认状态**。

### 7.4 何时触发 `getState()`

在**调用处加入对 `getState()` 的调用**，即 `channel.connect(clusterName)` 之后、业务处理之前：

```java
channel.connect(clusterName);
channel.getState(null, 0);   // null = 从最老成员拉状态
processInput();              // 之后才进入业务
```

> [!question] 自测
> Q：为什么一定要在 `connect()` 之后、`processInput()` 之前调 `getState()`？
> A：`connect()` 之后本节点才进入集群 View、才能定位"最老成员"；而放在 `processInput()` 之前，保证**业务开始处理前本地状态已与集群对齐**（否则新节点的 `messageCount` 会从 0 起算，和老节点对不上）。

---

## 附录：JGroupsMessenger 完整源码

> [!tip] 复习建议
> 这份代码是全文的"可执行总结"，建议**手敲一遍**。七个 `@Override`/关键节点分别对应上文第 3~7 节。

```java
package com.baeldung.jgroups;
import org.apache.commons.cli.*;
import org.jgroups.*;
import org.jgroups.util.Util;
import java.io.*;
import java.util.List;
import java.util.Optional;
public class JGroupsMessenger extends ReceiverAdapter {
private JChannel channel;
private String userName;
private String clusterName;
private View lastView;
private boolean running = true;
// Our shared state
private Integer messageCount = 0;
/**
* Connect to a JGroups cluster using command line options
* @param args command line arguments
* @throws Exception
*/
private void start(String[] args) throws Exception {
processCommandline(args);
// Create the channel
// This file could be moved, or made a command line option.
channel = new JChannel("src/main/resources/udp.xml");
// Set a name
channel.name(userName);
// Register for callbacks
channel.setReceiver(this);
// Ignore our messages
channel.setDiscardOwnMessages(true);
// Connect
channel.connect(clusterName);
// Start state transfer
channel.getState(null, 0);
// Do the things
processInput();
// Clean up
channel.close();
}
/**
* Quick and dirty implementaton of commons cli for command line args
* @param args the command line args
* @throws ParseException
*/
private void processCommandline(String[] args) throws ParseException {
// Options, parser, friendly help
Options options = new Options();
CommandLineParser parser = new DefaultParser();
HelpFormatter formatter = new HelpFormatter();
options.addOption("u", "user", true, "User name")
.addOption("c", "cluster", true, "Cluster name");
CommandLine line = parser.parse(options, args);
if (line.hasOption("user")) {
userName = line.getOptionValue("user");
} else {
formatter.printHelp("JGroupsMessenger: need a user name.\n", options);
System.exit(-1);
}
if (line.hasOption("cluster")) {
clusterName = line.getOptionValue("cluster");
} else {
formatter.printHelp("JGroupsMessenger: need a cluster name.\n", options);
System.exit(-1);
}
}
// Start it up
public static void main(String[] args) throws Exception {
new JGroupsMessenger().start(args);
}
@Override
public void viewAccepted(View newView) {
// Save view if this is the first
if (lastView == null) {
System.out.println("Received initial view:");
newView.forEach(System.out::println);
} else {
// Compare to last view
System.out.println("Received new view.");
List<Address> newMembers = View.newMembers(lastView, newView);
System.out.println("New members: ");
newMembers.forEach(System.out::println);
List<Address> exMembers = View.leftMembers(lastView, newView);
System.out.println("Exited members:");
exMembers.forEach(System.out::println);
}
lastView = newView;
}
/**
* Loop on console input until we see 'x' to exit
*/
private void processInput() throws Exception {
BufferedReader in = new BufferedReader(new InputStreamReader(System.in));
while (running) {
try {
// Get a destination, <enter> means broadcast
Address destination = null;
System.out.print("Enter a destination: ");
System.out.flush();
String destinationName = in.readLine().toLowerCase();
if (destinationName.equals("x")) {
running = false;
continue;
} else if (!destinationName.isEmpty()) {
destination = getAddress(destinationName)
. orElseThrow(() -> new Exception("Destination not found"));
}
// Accept a string to send
System.out.print("Enter a message: ");
System.out.flush();
String line = in.readLine().toLowerCase();
sendMessage(destination, line);
} catch (IOException ioe) {
running = false;
}
}
System.out.println("Exiting.");
}
/**
* Send message from here
* @param destination the destination
* @param messageString the message
*/
private void sendMessage(Address destination, String messageString) {
try {
System.out.println("Sending " + messageString + " to " + destination);
Message message = new Message(destination, messageString);
channel.send(message);
} catch (Exception exception) {
System.err.println("Exception sending message: " + exception.getMessage());
running = false;
}
}
@Override
public void receive(Message message) {
// Print source and dest with message
String line = "Message received from: " + message.getSrc() + " to: " + message.getDest() + " -> " + message.getObject();
// Only track the count of broadcast messages
// Tracking direct message would make for a pointless state
if (message.getDest() == null) {
messageCount++;
System.out.println("Message count: " + messageCount);
}
System.out.println(line);
}
@Override
public void getState(OutputStream output) throws Exception {
// Serialize into the stream
Util.objectToStream(messageCount, new DataOutputStream(output));
}
@Override
public void setState(InputStream input) {
// NOTE: since we know that incrementing the count and transferring the state
// is done inside the JChannel's thread, we don't have to worry about synchronizing
// messageCount. For production code it should be synchronized!
try {
// Deserialize
messageCount = Util.objectFromStream(new DataInputStream(input));
} catch (Exception e) {
System.out.println("Error deserialing state!");
}
System.out.println(messageCount + " is the current messagecount.");
}
private Optional<Address> getAddress(String name) {
View view = channel.view();
return view.getMembers().stream().filter(address -> name.equals(address.toString())).findFirst();
}
}
```

### 源码 → 知识点 对照表

| 源码位置 | 对应章节 | 关键 API / 结论 |
|---|---|---|
| `new JChannel("src/main/resources/udp.xml")` | 3 | 构造时传配置文件名；省略则找当前目录 `udp.xml` |
| `channel.name(userName)` | 3.3 | 手动命名，供点对点寻址 |
| `channel.setReceiver(this)` | 4 / 6 | 注册回调接收器（继承 `ReceiverAdapter`） |
| `channel.setDiscardOwnMessages(true)` | 5.2 | 接收端过滤自己的消息 |
| `channel.connect(clusterName)` | 3.2 | 加入/创建集群 |
| `channel.getState(null, 0)` | 7.1 | 从**最老成员**拉状态 |
| `channel.close()` | 3.4 | 优雅退出，及时通知对等方 |
| `viewAccepted(View)` + `lastView` | 4 | `View.newMembers/leftMembers` 做差集 |
| `receive(Message)` | 6 | `getSrc/getDest/getObject`；`getDest()==null` = 广播 |
| `getState(OutputStream)` / `setState(InputStream)` | 7.3 | `Util.objectToStream` / `Util.objectFromStream` |
| `getAddress(name)` | 5.3 | 从 `View.getMembers()` 里按名字找 `Address` |
| `processInput()` 交互约定 | 5.1/5.3 | **回车=广播**，输入名字=点对点，输入 **`x`** = 退出 |
| `main` 命令行参数 | — | `-u/--user` 用户名、**`-c/--cluster` 集群名**，缺任一则打印 help 并 `System.exit(-1)` |

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. JGroups 一句话定位是什么？（可靠的**消息交换** API）
> 2. 搭建环境时最常见的启动失败原因是什么？怎么规避？
> 3. `new JChannel()` **不传参数**时去哪里找配置文件？
> 4. 集群是何时被创建的？需要显式调用"创建集群"API 吗？
> 5. 节点名称的作用是什么？不设置会怎样？
> 6. 为什么正常退出一定要 `channel.close()`？不 close 会怎样？
> 7. 集群成员信息保存在哪个类里？变更通过哪个回调通知？
> 8. 怎么判断"谁新加入了、谁离开了"？为什么必须缓存上一次 View？
> 9. `Message` 的目的地为 `null` 时代表什么？**包不包括自己**？
> 10. `setDiscardOwnMessages(true)` 作用在哪一端？消息还会广播给别人吗？
> 11. 点对点发送前如何拿到目标 `Address`？
> 12. 接收消息要覆盖哪个类的哪个方法？回调在什么线程上执行？
> 13. 新节点通过哪个方法拉取集群状态？从谁那里拉？
> 14. `getState()` 第一个参数传 `null` 是什么意思？
> 15. `getState(OutputStream)` 和 `setState(InputStream)` 谁是提供方、谁是接收方？
> 16. 文中关于"InputStream 写 / OutputStream 读"的表述与源码矛盾，**正确的方向**是什么？
> 17. `messageCount` 实际统计的是广播还是点对点消息？判定条件是什么？
> 18. Demo 里 `messageCount` 为什么不用同步？生产代码为什么必须同步？
> 19. 序列化/反序列化状态用了 `Util` 的哪两个方法？包装成什么流？
> 20. `getState()` 应该在哪个时机调用才正确？

## 相关笔记

- **JGroups**
- **组播**
- **集群成员管理**
- [[View]]
- **JChannel**
- **ReceiverAdapter**
- **状态转移**
- **IPv4**
- [[commons-cli]]
- **UDP**
- [[TCP]]
- **Optional**
- **Atomix**
