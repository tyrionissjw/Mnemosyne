---
title: "chapter3_3 投票系统：TCP/UDP 双协议实现（5 个类）"
source: "bf6e2184ae2fa238.txt; 0e1c46e7995c1de8.txt; 19a8957a5faae1dd.txt; 069248185161cc56.txt; fc1c542b244fa3b5.txt"
author: ""
tags:
  - Java网络
  - Socket
  - TCP
  - UDP
  - 成帧
  - 编解码
  - 复习笔记
date: 2026-09-23
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 4980
---

# chapter3_3 投票系统：TCP/UDP 双协议实现（5 个类）

> [!abstract] 主线
> 一个完整的**投票（Vote）客户端/服务端**示例，用**同一套业务逻辑**（`VoteService` + `VoteMsg`）跑在**两种传输协议**上：
> - **TCP 版**（`VoteClientTCP` + `VoteServerTCP`）：二进制编码 `VoteMsgBinCoder` + **长度成帧器 `LengthFramer`**，因为 TCP 是字节流、没有消息边界；
> - **UDP 版**（`VoteClientUDP` + `VoteServerUDP`）：文本编码 `VoteMsgTextCoder` + **不需要成帧器**，因为 UDP 天然维护消息边界；客户端 `connect()` 以省略地址、过滤来源。
>
> 一句话记忆：**TCP 要成帧（LengthFramer + 二进制），UDP 不成帧（文本 + 定长缓冲）**。

> [!tip] 定位
> 5 个成员、约 5k 字符。复习目标：① 能说清为什么 TCP 要成帧而 UDP 不要；② 能背出 `VoteService.handleRequest` 的四步逻辑；③ 能默出 UDP 收发 `DatagramPacket` 的 `getData()/getLength()` 用法；④ 能指出各成员中的拼写错误与逻辑瑕疵。

---

## 目录

- [0. 依赖关系与语料缺失说明](#0-依赖关系与语料缺失说明)
- [1. VoteService.java（业务逻辑）](#1-voteservicejava业务逻辑)
- [2. VoteClientTCP.java](#2-voteclienttcpjava)
- [3. VoteServerTCP.java](#3-voteservertcpjava)
- [4. VoteClientUDP.java](#4-voteclientudpjava)
- [5. VoteServerUDP.java](#5-voteserverudpjava)
- [6. TCP 版 vs UDP 版总对比](#6-tcp-版-vs-udp-版总对比)
- [7. 易错点与源码问题汇总](#7-易错点与源码问题汇总)

---

## 0. 依赖关系与语料缺失说明

```
chapter3_1 : Framer（接口）、LengthFramer（长度前缀成帧）
chapter3_2 : VoteMsg、VoteMsgCoder（接口）、VoteMsgBinCoder、VoteMsgTextCoder
chapter3_3 : VoteClientTCP / VoteServerTCP / VoteClientUDP / VoteServerUDP / VoteService
```

> [!warning] 语料未包含 `chapter3_1`、`chapter3_2` 的源码
> 本合集只包含 chapter3_3 的 5 个文件。`Framer`、`LengthFramer`、`VoteMsg`、`VoteMsgBinCoder`、`VoteMsgTextCoder` 的实现**不在本次语料内**，以下对它们的描述均**依据 chapter3_3 中的调用方式推断**，标注为「推断」，不编造细节。

| 推断出的契约 | 依据 |
|---|---|
| `Framer.nextMsg()` 返回 `byte[]`，流结束返回 **`null`** | `VoteServerTCP`：`while ((req = framer.nextMsg()) != null)` |
| `Framer.frameMsg(byte[], OutputStream)` | 两个 TCP 端都用它将编码后的字节写出 |
| `LengthFramer(InputStream)` 构造 | 两端都用输入流构造 |
| `VoteMsgCoder.toWire(VoteMsg) → byte[]` / `fromWire(byte[]) → VoteMsg` | 四处调用一致，且抛 `IOException` |
| `VoteMsgTextCoder.MAX_WIRE_LENGTH`（静态常量） | UDP 端用它开接收缓冲「以免数据被截断」 |
| `VoteMsg(boolean isResponse, boolean isInquiry, int candidateID, long voteCount)` | `new VoteMsg(false, true, CANDIDATED, 0)` |
| `setInquiry` / `setResponse` / `setVoutCount` / `isInquiry` / `isResponse` / `getCandidateID` | 见 `VoteService` 与客户端调用 |

---

## 1. VoteService.java（业务逻辑）

### 1.1 这个类是干什么的

> [!note] 原文类注释
> ```
> 投票服务器
> ```
> 无状态之外的唯一状态是「每个候选人的得票数」；它**不碰任何网络 API**，是纯粹的领域逻辑 —— 这正是 TCP 与 UDP 两个版本能共用它的原因。

### 1.2 源码逐行解读

```java
public class VoteService {
    // 记录投票数
    private Map<Integer, Long> results = new HashMap<Integer, Long>();

    public VoteMsg handleRequest(VoteMsg msg) {
        if (msg.isResponse())          // ① 是响应消息，直接返回（防止把响应当请求再处理一遍）
            return msg;

        msg.setResponse(true);         // ② 标记为响应
        int candidate = msg.getCandidateID();
        Long count = results.get(candidate);
        if (count == null)             // ③ 候选人ID不存在时，选票数为null → 视为 0
            count = 0L;
        if (!msg.isInquiry())          // ④ 只有"投票"才累加；"查询"不改数据
            results.put(candidate, ++count);
        msg.setVoutCount(count);       // ⑤ 把（更新后的）票数写回消息
        return msg;
    }
}
```

### 1.3 四步逻辑与语义表

| 入参 | `isInquiry` | `isResponse` | 行为 | 返回 |
|---|---|---|---|---|
| 查询请求 | `true` | `false` | **不累加**，读取当前票数 | `count` = 当前值（不存在则 0），`isResponse=true` |
| 投票请求 | `false` | `false` | **累加** `++count` 并写回 map | `count` = 新值，`isResponse=true` |
| 响应消息 | — | `true` | **原样返回**（不做任何处理） | 同入参 |

> [!note] 「查询」的返回值含义
> 查询请求返回的是**当前累计票数**；若该候选人从未被投票，返回 `0`（而不是 `null`）。

> [!warning] `++count` 的类型细节
> `count` 是 `Long`（包装类型），`++count` 会 **自动拆箱 → +1 → 自动装箱** 后放入 map。语义正确但每次投票都产生一个新 `Long` 对象；高频场景可用 `AtomicLong` 或 `LongAdder`。

> [!warning] 线程安全
> `HashMap` **非线程安全**（原文如此）。当前两个服务端都是**单线程串行**处理，所以暂时不出问题；一旦 `VoteServerTCP` 改成「一连接一线程」或线程池，`handleRequest` 就会成为竞态点 —— 需换成 `ConcurrentHashMap` + `AtomicLong`，或给方法加 `synchronized`。
> 注意 `++count` 是典型的 **read-modify-write**，即使换成 `ConcurrentHashMap` 也**不是**原子的。

> [!warning] 方法名疑似笔误
> `msg.setVoutCount(count)` —— 字段名是 `voteCount`，方法名却是 `setVoutCount`（`Vout` 疑为 `Vote` 的拼写错误）。原文如此，如实标注。

---

## 2. VoteClientTCP.java

### 2.1 常量与连接参数

```java
public static final int CANDIDATED = 888;      // ⚠ 原文拼写（应为 CANDIDATE_ID）
String destAddr = "192.168.1.101";
int destPort = Integer.parseInt("7111");
```

### 2.2 主流程

```java
Socket socket = new Socket(destAddr, destPort);
OutputStream out = socket.getOutputStream();

VoteMsgCoder coder = new VoteMsgBinCoder();               // 二进制编码
Framer framer = new LengthFramer(socket.getInputStream()); // ★ TCP 必须成帧

VoteMsg msg = new VoteMsg(false, true, CANDIDATED, 0);    // isResponse=false, isInquiry=true
byte[] encodedMsg = coder.toWire(msg);

// ① 发送一条查询消息
System.out.println("Sending Inquiry (" + encodedMsg.length + " bytes); ");
System.out.println(msg);
framer.frameMsg(encodedMsg, out);

// ② 发送一条投票消息（复用同一对象，只改 inquiry 标志）
msg.setInquiry(false);
encodedMsg = coder.toWire(msg);
System.out.println("Sending Vote (" + encodedMsg.length + " bytes); ");
framer.frameMsg(encodedMsg, out);

// ③ 获取和解析响应
encodedMsg = framer.nextMsg();
msg = coder.fromWire(encodedMsg);
System.out.println("Recevied Response (" + encodedMsg.length + " bytes); ");
System.out.println(msg);

msg = coder.fromWire(framer.nextMsg());                   // ⚠ 没有重新赋值给 encodedMsg
System.out.println("Recevied Response (" + encodedMsg.length + " bytes); ");  // ⚠ 打印的是上一条的长度
System.out.println(msg);

socket.close();
```

### 2.3 要点

| 步骤 | 说明 |
|---|---|
| **先查询后投票** | 同一条 `VoteMsg` 对象改 `setInquiry(false)` 复用，演示「查询」与「投票」只差一个标志位 |
| **两条一起发，再一起收** | 客户端连续 `frameMsg` 两次，然后连续 `nextMsg` 两次。能成立的前提是**服务端会分别回两条响应** |
| **成帧的作用** | TCP 是字节流，两次 `toWire` 的字节会在流里首尾相连；`LengthFramer` 用**长度前缀**把它们切回两条独立消息 |

> [!warning] 本类的三处瑕疵
> 1. **第二条响应打印的长度是错的**：第 47 行只写了 `msg = coder.fromWire(framer.nextMsg());`，**没有**把 `framer.nextMsg()` 的结果赋给 `encodedMsg`，所以第 48 行打印的仍是**第一条响应的字节数**。
> 2. **`Recevied`** 拼写错误（应为 `Received`）。
> 3. **未设置 `setSoTimeout`**：若服务端不回或只回一条，`nextMsg()` 会**永久阻塞**。
> 4. 常量名 `CANDIDATED` 疑似 `CANDIDATE_ID` 的笔误。

---

## 3. VoteServerTCP.java

### 3.1 源码解读

```java
int port = Integer.parseInt("7111");
ServerSocket servSocket = new ServerSocket(port);
VoteMsgCoder coder = new VoteMsgBinCoder();
VoteService service = new VoteService();          // 业务对象在循环外，被所有连接共享

while (true) {
    Socket clntSocket = servSocket.accept();      // 阻塞等待连接
    System.out.println("Handling client at " + clntSocket.getRemoteSocketAddress());
    Framer framer = new LengthFramer(clntSocket.getInputStream());   // 每连接一个成帧器
    try {
        byte[] req;
        // 反复向成帧器发送获取下一条消息的请求，直至返回null，表示消息结束
        while ((req = framer.nextMsg()) != null) {
            System.out.println("Recevied msessage (" + req.length + " bytes)");
            VoteMsg respMsg = service.handleRequest(coder.fromWire(req));
            framer.frameMsg(coder.toWire(respMsg), clntSocket.getOutputStream());
        }
    } catch (IOException ex) {
        System.err.println("Error handling client: " + ex.getMessage());
    } finally {
        clntSocket.close();                       // ★ 无论异常还是正常结束都关闭连接
    }
}
```

### 3.2 要点

> [!note] 循环终止条件
> `nextMsg()` 返回 **`null`** 表示「消息结束」—— TCP 版的「结束」依赖**客户端关闭连接**（客户端 `socket.close()` 后，服务端读到流末尾）。这与 `chapter4_3` 用 `shutdownOutput()` 半关闭来标志结束是**同一个问题的两种解法**。

> [!warning] 单线程串行是最大局限
> `accept()` → 处理完整个连接 → 才回到 `accept()`。**同一时刻只能服务一个客户端**，第二个客户端会在**内核的 accept 队列**里排队；若第一个客户端不关连接，后续全部饿死。
> 生产写法：`service.execute(new VoteProtocol(clntSocket))`（见 `chapter4_3` 的 `CompressProtocol implements Runnable`）。

> [!warning] 其他
> 1. `service` 是**共享单例** —— 所有连接共用一个票数表（业务上是对的），但如 §1.3 所述它**非线程安全**，改多线程后必须同步。
> 2. 原文 `Recevied msessage` 两处拼写错误（应为 `Received message`）。
> 3. `servSocket` 从不关闭（无限循环，进程退出时释放）。
> 4. `catch (IOException)` 只打印 `getMessage()`，**没有堆栈**，排错信息不足。

---

## 4. VoteClientUDP.java

### 4.1 源码解读

```java
InetAddress destAddr = InetAddress.getByName("192.168.1.101");
int destPort = Integer.parseInt("7111");
int candidate = Integer.parseInt("888");

DatagramSocket socket = new DatagramSocket();      // 不指定端口 → 系统随机分配本地端口
/*
 * 这样设置，可以不必为每个数据报文指定远程地址和端口，
 * 也不必测试接收到的每个数据报文的源地址是否与发送时目的地址相同
 */
socket.connect(destAddr, destPort);                // ★ UDP 的 connect

VoteMsg vote = new VoteMsg(false, false, candidate, 0);   // 直接发"投票"（非查询）
VoteMsgCoder coder = new VoteMsgTextCoder();              // 文本编码（区别于 TCP 的二进制）

byte[] encodedVote = coder.toWire(vote);
System.out.println("Sending Text-Encoded Request( " + encodedVote.length + " bytes); ");
DatagramPacket message = new DatagramPacket(encodedVote, encodedVote.length);
socket.send(message);

// 需要创建最大长度，以免数据被截断
message = new DatagramPacket(
        new byte[VoteMsgTextCoder.MAX_WIRE_LENGTH],
        VoteMsgTextCoder.MAX_WIRE_LENGTH);
socket.receive(message);

/*
 * 对数据报文解析(message.getData())时，只是用报文实际包含的字节(message.getLength())
 * 复制返回的数据报文中数组的子序列，0-message.getLength()
 */
encodedVote = Arrays.copyOfRange(message.getData(), 0, message.getLength());

System.out.println("Received Text-Encoded Response(" + encodedVote.length + " bytes); ");
vote = coder.fromWire(encodedVote);
System.out.println(vote);
```

### 4.2 要点

> [!note] 原文给出的三条关键注释（必背）
> 1. 「**UDP 客户端中不需要成帧器，因为 UDP 协议维护消息的边界信息。**」
> 2. 「对于该例，使用**基于文本的编码方式**。」
> 3. `connect()` 的两个好处：**不必为每个数据报指定远程地址和端口**；**不必测试接收到的数据报源地址是否与发送时目的地址相同**（内核已过滤）。

> [!warning] `getData()` 与 `getLength()` 必须配对使用
> `getData()` 返回的是**整个后备数组**（这里是 `MAX_WIRE_LENGTH` 长度，尾部全是 0），**不是**本次实际收到的字节。
> 必须用 `Arrays.copyOfRange(data, 0, getLength())` 截取 —— 若直接把 `getData()` 交给 `fromWire`，文本解码器会读到一堆尾随 `\0`，结果错误。
> 这正是「UDP 必须按最大长度开缓冲，但必须按实际长度解析」的原因。

> [!warning] 缓冲区太小会截断
> 注释：「需要创建**最大长度**，以免数据被截断」。若 `DatagramPacket` 的缓冲小于数据报，**多余部分被静默丢弃**（与 `DatagramChannel.receive` 行为一致，见 `chapter5_3`）。所以用 `MAX_WIRE_LENGTH` 这个编码器声明的最大线上长度。

> [!warning] UDP 客户端只发一条"投票"，没有"查询"
> 与 TCP 客户端（查询 + 投票两条）不同，UDP 客户端只构造了 `new VoteMsg(false, false, candidate, 0)` —— `isInquiry=false`，即**直接投一票**，也只读一条响应。

---

## 5. VoteServerUDP.java

### 5.1 源码解读

```java
int port = 7111;
DatagramSocket socket = new DatagramSocket(port);          // 绑定固定端口（服务端必须）

byte[] inBuffer = new byte[VoteMsgTextCoder.MAX_WIRE_LENGTH];
VoteMsgCoder coder = new VoteMsgTextCoder();
VoteService service = new VoteService();

while (true) {
    DatagramPacket packet = new DatagramPacket(inBuffer, inBuffer.length);
    // UDP替我们完成成帧的工作
    socket.receive(packet);                                 // 阻塞收包
    byte[] encodedVote = Arrays.copyOfRange(packet.getData(), 0, packet.getLength());
    System.out.println("Received Text-Encoded Response(" + encodedVote.length + " bytes); ");

    try {
        VoteMsg msg = coder.fromWire(encodedVote);
        msg = service.handleRequest(msg);
        packet.setData(coder.toWire(msg));                  // ★ 复用同一个 packet 回发
        System.out.println("Sending Response (" + packet.getLength() + " bytes);");
        socket.send(packet);                                // 地址/端口沿用收包时的来源
    } catch (IOException ex) {
        System.err.println("Parse error in message: " + ex.getMessage());
    }
}
```

### 5.2 要点

> [!note] 「UDP 替我们完成成帧的工作」
> 这是本章最核心的一句：**一次 `receive()` = 一个完整的消息**。不需要 `LengthFramer`，也不需要长度前缀。

> [!note] `packet.setData(...)` 的巧妙与风险
> - **巧**：`DatagramPacket` 内部保存了**来源 `SocketAddress`**，`setData()` 只换负载不动地址 → 直接 `send(packet)` 就能回给发送方，**无需手工构造目标地址**。
> - **险**：`setData()` 会把 packet 的后备数组**整体替换**为响应数组，此后 `packet.getData()` 返回的不再是 `inBuffer`。本例每轮循环都 `new DatagramPacket(inBuffer, ...)` 重新构造，所以没问题；**如果复用 packet 继续收包，就会把响应数组当接收缓冲**，造成数据污染。

> [!warning] 其他
> 1. `inBuffer` 在循环外复用且**从不 `clear()`** —— 因每轮都 `copyOfRange(..., 0, getLength())` 按实际长度截取，残留旧字节不会被读到，**这里是正确的**。
> 2. 日志文案写的是 `"Received Text-Encoded Response"`（服务端收到的是**请求**却打印 Response）—— 从客户端复制后未改，原文如此。
> 3. **单线程**：`receive` → 处理 → `send` 串行；UDP 无连接，处理慢会导致后续数据报在**接收缓冲**排队甚至被丢弃（UDP 不重传）。
> 4. `catch (IOException)` 只捕获解析/发送异常；**`socket.receive` 在循环外**，其异常会直接终止整个服务器。
> 5. 无 `socket.close()`，无退出条件。

---

## 6. TCP 版 vs UDP 版总对比

| 维度 | TCP 版 | UDP 版 |
|---|---|---|
| Socket 类型 | `Socket` / `ServerSocket` | `DatagramSocket` |
| 编码器 | `VoteMsgBinCoder`（**二进制**） | `VoteMsgTextCoder`（**文本**） |
| 成帧 | **必须** `LengthFramer` | **不需要**（UDP 维护消息边界） |
| 消息边界 | 无（字节流），靠长度前缀切分 | 有（一包一消息） |
| 结束标志 | `nextMsg()` 返回 `null`（对端关闭连接） | 每包自带边界，无"流结束"概念 |
| 地址处理 | 连接建立后无需再管地址 | 客户端 `connect()` 省略地址；服务端用 `packet.setData()` 沿用来源地址 |
| 接收缓冲 | 由 `Framer` 内部管理 | 必须开到 `MAX_WIRE_LENGTH`，否则截断 |
| 解析注意 | `frameMsg`/`nextMsg` 已处理分帧 | 必须 `copyOfRange(data, 0, getLength())` |
| 可靠性 | 可靠、有序、有重传 | 可能丢包、乱序、重复 |
| 服务端并发 | 单线程串行（一连接一处理） | 单线程串行（一包一处理） |
| 端口 | 7111（服务端） | 7111（服务端） |

> [!note] 为什么 TCP 用二进制、UDP 用文本
> 语料未说明原因（不臆测）。可确定的事实是：两版共用同一个 `VoteService`，只是 `VoteMsgCoder` 实现不同 —— 这体现了**「业务逻辑与编码/传输解耦」**的设计：`VoteService` 完全不知道消息是二进制还是文本、走 TCP 还是 UDP。

---

## 7. 易错点与源码问题汇总

> [!warning] 逻辑瑕疵
> 1. `VoteClientTCP` 第二条响应打印的字节数是**上一条的**（未重新赋值 `encodedMsg`）。
> 2. `VoteClientTCP` 无 `setSoTimeout`，可能永久阻塞。
> 3. `VoteServerTCP` 单线程串行，第二个客户端必须等第一个断开。
> 4. `VoteServerUDP` 单线程，处理慢会丢包。

> [!warning] 线程安全
> 5. `VoteService.results` 是 `HashMap`，`++count` 是 read-modify-write，多线程下都不安全。

> [!warning] 资源与异常
> 6. TCP 服务端 `finally { clntSocket.close(); }` 写法**正确**；但两个 UDP 端都没有关闭 socket。
> 7. 各处 `catch (IOException)` 只打印 `getMessage()`，无堆栈、无 `cause`。

> [!warning] 拼写错误（原文如此，如实标注）
> 8. `CANDIDATED`（疑 `CANDIDATE_ID`）、`setVoutCount`（疑 `setVoteCount`）、`Recevied`（`Received`）、`msessage`（`message`）、`Text-Encoded Response`（服务端收到的是请求）。

---

## 复习检查清单

> [!question] 自测（合上源码能答出来才算过关）
> 1. 为什么 TCP 版需要 `LengthFramer` 而 UDP 版不需要？原文哪句话给出了答案？
> 2. TCP 版和 UDP 版分别用哪种编码器？
> 3. `VoteService.handleRequest` 对「响应消息」「查询请求」「投票请求」分别怎么处理？
> 4. 查询一个从未被投票的候选人，返回票数是多少？
> 5. `++count` 作用在 `Long` 上会发生什么？为什么换成 `ConcurrentHashMap` 仍不安全？
> 6. `VoteServerTCP` 的 `while ((req = framer.nextMsg()) != null)` 什么时候会返回 null？
> 7. TCP 服务端是单线程，会带来什么后果？怎么改？
> 8. UDP 客户端调用 `socket.connect()` 的两个好处是什么？
> 9. 为什么 UDP 接收必须开 `MAX_WIRE_LENGTH` 大小的缓冲？太小会怎样？
> 10. `DatagramPacket.getData()` 与 `getLength()` 的区别？不截取直接解析会怎样？
> 11. `packet.setData(...)` 为什么能直接 `send` 回原发送方？它的风险是什么？
> 12. `VoteClientTCP` 中「第二条响应长度打印错误」是怎么造成的？
> 13. TCP 客户端发了两条消息，服务端如何分别回两条响应？
> 14. `VoteMsg` 的四个构造参数分别是什么含义？
> 15. 两个版本的服务端端口分别是多少？UDP 客户端的本地端口从哪来？

## 相关笔记

- **Socket**
- **ServerSocket**
- **DatagramSocket**
- **DatagramPacket**
- [[TCP]]
- **UDP**
- **成帧**
- **粘包拆包**
- **编解码**
- **HashMap**
- **Java网络**
- [[chapter4_3]]
- [[UDPEchoServerSelector.java]]
