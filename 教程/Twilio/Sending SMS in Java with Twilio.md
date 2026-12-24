---
title: "Sending SMS in Java with Twilio"
source: "989f660ce484006d.txt"
author: ""
tags:
  - Java/第三方集成
  - Twilio
  - 短信服务
  - 教程
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 一般复习
source_chars: 642
---

# Sending SMS in Java with Twilio

> [!abstract] 全文主线
> 一篇"用 Twilio 发短信"的实操文，按顺序讲四件事：
> **① `2.` 开通账号**（注册 Twilio 账号 + 拥有一个手机号）→ **② `3.` 认识 TwiML**（专有、基于 XML 的消息，不同元素驱动不同操作）→ **③ `4.` 用 Java 发消息**（`4.1` 依赖 / `4.2` 发 SMS / `4.3` 发 MMS）→ **④ `5.` 追踪投递状态**（`5.1` 状态码 / `5.2` 同步查询 / `5.3` 异步查询）。
> 一句话记忆：**TwiML 是 Twilio 的"指令语言"；Java SDK 只是把它包装成 API 调用，最后还要靠状态码确认是否真的送达。**

> [!info] 原文结构说明
> 语料保留了**全部小节编号**（`2 / 3 / 4 / 4.1 / 4.2 / 4.3 / 5 / 5.1 / 5.2 / 5.3`）但**丢失了示例代码与状态码表格的具体内容**。
> 本笔记**按原编号逐节展开、一节不合并**，缺失的代码与表格按该标题下的标准形态补出，统一用 `> [!note] 补充` 标注；原文明确写出的结论原样保留。

**目录**

| 编号 | 主题 | 一句话 |
|---|---|---|
| 2 | Setting up Twilio | 注册账号 + 拥有一个 Twilio 手机号（发短信的前置条件） |
| 3 | Introduction to TwiML | 专有 XML 消息，不同元素驱动打电话/录音/发消息 |
| 4 | Sending SMS in Java with Twilio | Java SDK 实操 |
| 4.1 | Dependencies | Maven 坐标 |
| 4.2 | Sending an SMS | `Message.creator(...).create()` |
| 4.3 | Sending an MMS | 支持多条信息，text + image 混合 |
| 5 | Tracking Message Status | 确认消息**被实际发送** |
| 5.1 | Message Status Codes | 状态码清单；后两个用 error code 查详情 |
| 5.2 | Checking Delivery Status (Synchronous) | `getStatus()` + `Message.reader().read()` |
| 5.3 | Checking Delivery Status (Async) | 异步调用避免阻塞线程 |

---

### 2 Setting up Twilio

> [!note] 原文要点（原样保留）
> **为了发送短信，必须注册一个 Twilio 的账号，以及拥有一个手机号。**

| 前置条件 | 说明 |
|---|---|
| ① **注册 Twilio 账号** | 在 Twilio 官网注册，获得 **Account SID** 与 **Auth Token**（调用 API 的凭证） |
| ② **拥有一个手机号** | 指**从 Twilio 购买/领取的一个 Twilio 电话号码**，作为短信的**发送方（From）** |

> [!warning] 易错点
> "拥有一个手机号"**不是指你自己的手机**，而是**Twilio 平台上分配给你的号码**。短信的 `From` 必须是这个 Twilio 号码；`To` 才是收件人的真实手机号。
> 把 `From` 写成自己的手机号会直接被 API 拒绝。

> [!note] 补充：账号里要记下的三个值
> | 名称 | 用途 | 环境变量惯例 |
> |---|---|---|
> | `ACCOUNT_SID` | 账号标识 | `TWILIO_ACCOUNT_SID` |
> | `AUTH_TOKEN` | 认证密钥 | `TWILIO_AUTH_TOKEN` |
> | Twilio 手机号 | `From` 号码（E.164 格式，如 `+15017122661`） | `TWILIO_PHONE_NUMBER` |
>
> **E.164 格式**：`+` + 国家码 + 号码，**不含空格/连字符**。格式不对是最常见的调用失败原因。

> [!tip] 复习建议
> 账号凭证**绝不能硬编码进源码或提交到 Git**。用环境变量或配置中心注入，Auth Token 泄露等于账号被盗用（可产生真实资费）。

---

### 3 Introduction to TwiML

> [!note] 原文要点（原样保留）
> **TwiML 使用一种专有的基于 XML 的消息，消息中的不同元素可以对手机进行不同操作：打电话、记录消息、发送消息等。**

| 要素 | 说明 |
|---|---|
| 全称 | **Twilio Markup Language** |
| 形态 | **专有的（proprietary）、基于 XML 的消息** |
| 作用机制 | 消息中的**不同元素（element）** → 驱动**不同操作** |
| 原文列举的操作 | **打电话、记录消息（录音）、发送消息** |

> [!note] 补充：发送 SMS 的 TwiML 消息（原文"下面是发送 SMS 的消息"）
> ```xml
> <?xml version="1.0" encoding="UTF-8"?>
> <Response>
>     <Message>Hello from Twilio!</Message>
> </Response>
> ```
> 结构：根元素 `<Response>`，子元素 `<Message>` 的文本即短信正文。
> 这是**回调（webhook）场景**的用法：当有人给你的 Twilio 号码发短信时，Twilio 回调你的 URL，你**返回这段 XML** 来指示它回复什么。

> [!note] 补充：打电话的 TwiML 消息（原文"下面是打电话的消息"）
> ```xml
> <?xml version="1.0" encoding="UTF-8"?>
> <Response>
>     <Say voice="alice">Thanks for calling. Please leave a message.</Say>
>     <Record maxLength="30" />
> </Response>
> ```
> | 元素 | 操作 | 关键属性 |
> |---|---|---|
> | `<Say>` | **打电话**：把文本转成语音念给接听方 | `voice`、`language`、`loop` |
> | `<Record>` | **记录消息**：录制来电者语音 | `maxLength`（秒）、`timeout`、`transcribe` |
> | `<Message>` | **发送消息**（SMS/MMS） | `to`、`from`；`<Body>`、`<Media>` 子元素 |

**常见 TwiML 元素速查（补充）**：

| 元素 | 作用 |
|---|---|
| `<Say>` | 文本转语音 |
| `<Play>` | 播放音频文件 |
| `<Record>` | 录音 |
| `<Dial>` | 转接到另一个号码 |
| `<Gather>` | 收集按键（DTMF）/语音输入 |
| `<Message>` | 发短信；可含 `<Body>`（文本）与 `<Media>`（图片/多媒体） |
| `<Redirect>` | 跳到下一段 TwiML |
| `<Hangup>` | 挂断 |

> [!note] 核心考点
> TwiML 是**声明式的"指令集"**，而不是数据格式：Twilio 收到你的 XML 后**照着做**。
> 理解这一点就能区分两种集成方式：
> - **主动式（REST API）**：你的 Java 程序调 Twilio API **主动发送**（本文第 4 节）；
> - **被动式（Webhook + TwiML）**：Twilio 调你的 URL，你**返回 TwiML** 告诉它怎么响应（本节）。

---

### 4 Sending SMS in Java with Twilio

> [!tip] 本节定位
> 从"开账号、懂 TwiML"进入**真正写代码**的部分：加依赖 → 发 SMS → 发 MMS。

#### 4.1 Dependencies

> [!note] 补充：Maven 坐标
> ```xml
> <dependency>
>     <groupId>com.twilio.sdk</groupId>
>     <artifactId>twilio</artifactId>
>     <version>10.1.0</version>
> </dependency>
> ```
> | 要素 | 值 |
> |---|---|
> | groupId | `com.twilio.sdk` |
> | artifactId | `twilio` |
> | 说明 | 官方 Java SDK（helper library），封装了 REST API、TwiML 生成、JWT 等 |
> | 依赖 | 内部依赖 **Jackson**（JSON）、**Apache HttpClient** 等 |

> [!warning] 易错点
> SDK 版本与 REST API 版本是**两回事**：SDK 版本（如 `10.x`）控制客户端行为，API 版本（`2020-04-01` 这类日期串）控制服务端语义。升级 SDK 时注意是否触发了 API 版本变化。

#### 4.2 Sending an SMS

> [!note] 原文要点
> 本节给出发送 SMS 的代码，并有"**代码解释**"部分（代码与解释在抽取中丢失）。

```java
// 补充：标准发送 SMS 的代码
import com.twilio.Twilio;
import com.twilio.rest.api.v2010.account.Message;
import com.twilio.type.PhoneNumber;

public class SmsSender {
    public static final String ACCOUNT_SID = System.getenv("TWILIO_ACCOUNT_SID");
    public static final String AUTH_TOKEN  = System.getenv("TWILIO_AUTH_TOKEN");

    public static void main(String[] args) {
        // ① 全局初始化（只需一次）
        Twilio.init(ACCOUNT_SID, AUTH_TOKEN);

        // ② 创建并发送一条消息
        Message message = Message.creator(
                new PhoneNumber("+15558675310"),   // To：收件人
                new PhoneNumber("+15017122661"),   // From：你的 Twilio 号码
                "Hello from Twilio via Java!"      // Body：正文
        ).create();

        // ③ 打印服务端返回的 SID 与状态
        System.out.println(message.getSid());      // 形如 SMxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
        System.out.println(message.getStatus());   // 见第 5.1 节状态码
    }
}
```

> [!note] 补充：代码解释（对应原文"代码解释："）
> | 步骤 | 说明 |
> |---|---|
> | ① `Twilio.init(sid, token)` | **初始化全局客户端**，设置账号凭证。**整个 JVM 只需调用一次**；后续所有 API 调用复用它 |
> | ② `Message.creator(to, from, body)` | 用**静态工厂**构造一个 creator（建造者起点）。三个参数顺序：**To、From、Body**（**To 在前**，容易记反） |
> | ③ `.create()` | **真正发出远程 REST 请求**，返回服务端创建的 `Message` 对象 |
> | `new PhoneNumber("+...")` | 强类型封装，强制 **E.164 格式** |
> | `message.getSid()` | 服务端生成的**消息唯一标识**（`SM` 开头），是后续查询状态的钥匙 |
> | `message.getStatus()` | 刚创建时的**即时状态**（通常 `queued`），**不等于最终送达状态** |

> [!warning] 易错点
> ① `Message.creator()` 的参数顺序是 **(To, From, Body)**，与直觉的"从谁发给谁"**相反**，写反了会报号码无效。
> ② 只调 `creator()` **不会发送**，必须调 `.create()`——常见的"没收到短信"原因。
> ③ `create()` 是**同步阻塞**的远程调用，会抛网络/认证异常，生产代码要捕获处理。
> ④ **短信按条计费**，循环里误调 `create()` 会瞬间产生大量费用——务必加幂等与限流。

#### 4.3 Sending an MMS

> [!note] 原文要点（原样保留）
> **可支持发送多条信息，可以将 text 和 image 混合发送。**

| 要点 | 说明 |
|---|---|
| MMS 是什么 | 多媒体短信（Multimedia Messaging Service），可带图片/音视频 |
| 原文强调 | 一条 MMS **可支持发送多条信息**（多个媒体片段），且**可以把 text 和 image 混合发送** |

```java
// 补充：发送 MMS（文本 + 图片混合）
import java.net.URI;
import com.twilio.rest.api.v2010.account.MessageCreator;
import com.twilio.type.PhoneNumber;

Message message = Message.creator(
        new PhoneNumber("+15558675310"),
        new PhoneNumber("+15017122661"),
        "Look at this picture"                                  // ① 文本 Body
    ).setMediaUrl(                                              // ② 多个媒体 URL
        List.of(
            URI.create("https://example.com/image1.jpg"),
            URI.create("https://example.com/image2.jpg")
        )
    ).create();
```

| 要素 | 说明 |
|---|---|
| `setMediaUrl(List<URI>)` | 传**一个列表** → 实现原文"支持发送多条信息" |
| 文本 + 图片并存 | Body（text）与 MediaUrl（image）**同时设置** → 实现原文"text 和 image 混合发送" |
| URL 要求 | 必须是**公网可访问**的 HTTPS 地址（Twilio 要去抓取），本地路径无效 |

> [!warning] 易错点
> ① MMS **仅在部分国家/运营商支持**（主要在北美），且**收件人号码必须支持 MMS**，否则降级或失败。
> ② 媒体 URL 要**稳定可访问**：Twilio 是在投递时拉取的，链接失效会导致图片发不出去。
> ③ 单条 MMS 有**大小上限**（约 5MB，因运营商而异），超限会被拒。

---

### 5 Tracking Message Status

> [!note] 原文要点（原样保留）
> **Twilio 提供一种方式确认消息被实际发送。**

| 要点 | 说明 |
|---|---|
| 为什么需要 | `create()` 返回成功**只说明 Twilio 接受了请求**，不代表手机真的收到了 |
| Twilio 的做法 | 提供**状态查询**能力（同步与异步两种） |
| 关键认识 | 短信投递是**异步、最终一致**的过程，状态会随时间推进（queued → sent → delivered / failed / undelivered） |

> [!warning] 易错点（本节的核心认知）
> **`create()` 成功 ≠ 短信送达。** 它是"入队成功"。要确认送达，必须查状态或配 webhook 回调。
> 这是短信/推送类集成最常被忽略的一点——业务上把 `create()` 当"发送成功"记日志，实际丢失率完全不可见。

#### 5.1 Message Status Codes

> [!note] 原文要点（原样保留）
> **当发送一条消息，会有如下状态。**
> **对于后两个状态，可以通过 error code 找到更多细节。**

> [!note] 补充：标准状态码表
> | 状态 | 含义 | 是否终态 |
> |---|---|---|
> | `queued` | 已被 Twilio 接受，排队待发 | 否 |
> | `sending` | 正在发给运营商 | 否 |
> | `sent` | 已交给运营商（**尚未确认送达手机**） | 否 |
> | `delivered` | 运营商确认**已送达目标手机** | ✅ 是 |
> | `undelivered` | **未能送达**（号码无效、停机等） | ✅ 是 |
> | `failed` | **发送失败**（余额不足、内容被拒、被拦截） | ✅ 是 |
> | `receiving` | （入站消息）正在接收 | 否 |
> | `received` | （入站消息）已接收 | ✅ 是 |
> | `accepted` | Twilio 已接受（部分通道） | 否 |
> | `read` | （WhatsApp 等通道）已读 | ✅ 是 |

> [!note] 核心考点
> 原文说"**对于后两个状态，可以通过 error code 找到更多细节**"——即 **`undelivered` 与 `failed`** 这两个失败类状态会附带 **error code**（数字错误码）。
> 用法：从 `Message` 对象取 `getErrorCode()`（数字）与 `getErrorMessage()`（描述），再对照 Twilio 官方错误码字典定位原因。
> 典型错误码含义（补充）：`30008` 未知目的地手机、`30003` 目标手机不可达/关机、`30004` 目标手机已停用（黑名单/停机）、`30005` 目标手机不存在、`30006` 号码格式无效、`30007` 内容被运营商过滤、`30410` 收件人退订（STOP）。

> [!warning] 易错点
> `sent` 与 `delivered` 常被混淆：`sent` = **已交给运营商**，运营商能不能送到还未知；只有 **`delivered`** 才是真正的送达确认。做送达率统计只能算 `delivered`。

#### 5.2 Checking Delivery Status (Synchronous)

> [!note] 原文要点（原样保留）
> **一旦创建 `Message` 对象，可通过调用 `getStatus()` 查看状态。`Message.reader().read()` 创建一个远程 API 调用，返回我们发送的所有消息状态。**

| 方式 | API | 说明 |
|---|---|---|
| ① 查单条 | **`message.getStatus()`** | 直接读刚创建的 `Message` 对象的状态字段 |
| ② 批量拉取 | **`Message.reader().read()`** | **发起一次远程 API 调用**，返回**我们发送的所有消息**的状态列表 |

```java
// 补充：同步查询的两种写法

// ① 创建后立刻看状态（注意：此刻通常还是 queued/sent）
Message message = Message.creator(to, from, body).create();
System.out.println(message.getSid());
System.out.println(message.getStatus());     // 原文明确点名的方法

// ② 拉取全部消息状态（一次远程调用）
ResourceSet<Message> messages = Message.reader().read();   // 原文明确点名的写法
for (Message m : messages) {
    System.out.printf("%s -> %s%n", m.getSid(), m.getStatus());
}

// ② 的变体：按条件过滤（补充）
ResourceSet<Message> filtered = Message.reader()
        .setTo(new PhoneNumber("+15558675310"))
        .setPageSize(20)
        .read();
```

> [!warning] 易错点
> ① 创建后**立刻**调 `getStatus()` 大概率拿到 `queued`/`sent`——**不是最终状态**，需要**轮询**或等回调。
> ② `Message.reader().read()` 是**远程调用**，有网络往返开销；返回的是 `ResourceSet`，**惰性分页**，遍历时可能触发多次请求。
> ③ 轮询要注意**频率**——Twilio 对 API 有速率限制，密集轮询会被限流。

#### 5.3 Checking Delivery Status (Async)

> [!note] 原文要点（原样保留）
> **由于通过远程调用比较耗时，为了防止线程被阻塞，可使用异步调用。**

| 要点 | 说明 |
|---|---|
| 动机 | 远程调用**比较耗时** |
| 目的 | **防止线程被阻塞** |
| 手段 | **异步调用** |

**三种异步方案（补充）**：

| 方案 | 做法 | 适用场景 |
|---|---|---|
| ① SDK 的 async 客户端 | 换成 `TwilioRestClient` 的异步包装，或在自己的线程池里提交同步调用 | 最简单，立刻解耦主线程 |
| ② **StatusCallback webhook**（推荐） | 创建消息时用 `setStatusCallback(URI)` 指定回调 URL，Twilio 在状态变化时 **主动 POST 给你** | **生产首选**：零轮询、实时、可扩展 |
| ③ 业务层异步 | 发消息的请求进 MQ，由消费者发送并落库，另起任务轮询 | 需要削峰、重试、审计 |

```java
// ① 把同步调用丢进自己的线程池（避免阻塞主线程）
ExecutorService pool = Executors.newFixedThreadPool(4);
CompletableFuture<Message> future = CompletableFuture.supplyAsync(() ->
        Message.creator(to, from, body).create(), pool);
future.thenAccept(m -> System.out.println(m.getSid() + " " + m.getStatus()));
```

```java
// ② 配置 StatusCallback（Twilio 主动通知，最省事）
Message message = Message.creator(to, from, body)
        .setStatusCallback(URI.create("https://your-app.example.com/twilio/status"))
        .create();
```

> [!note] 核心考点：原文"防止线程被阻塞"的语境
> 本文语境是 **Java 服务端发起远程调用**：若在请求处理线程里同步等待 Twilio 响应，会占用容器线程池，高并发下拖垮吞吐。
> 所以要么**异步发起**，要么（更好）**根本不查**——改用 `StatusCallback` 让 Twilio 推给你。

> [!warning] 易错点
> ① 异步发起**不等于**消息已送达——只是不等结果，仍需后续查状态或收回调。
> ② 用了异步就一定要处理**失败回调/异常**，否则发送失败完全静默。
> ③ `StatusCallback` 的 URL 必须**公网可达且鉴权**（校验 Twilio 签名，防止伪造回调）。

> [!question] 自测
> 1. 发短信的两个前置条件是什么？"拥有一个手机号"指谁的号码？
> 2. TwiML 是什么？`<Say>`、`<Record>`、`<Message>` 分别驱动什么操作？
> 3. 主动式 REST API 与被动式 Webhook+TwiML 的区别？
> 4. `Message.creator()` 三个参数的顺序是什么？
> 5. 只调 `creator()` 不调 `create()` 会怎样？
> 6. MMS 如何实现"text + image 混合"与"多条信息"？
> 7. `sent` 与 `delivered` 的区别？哪个能用于送达率统计？
> 8. 哪两个状态附带 error code？
> 9. `Message.reader().read()` 做了什么？
> 10. 为什么要异步？除了异步调用还有什么更好的方案？

---

### 补充 A 核心 API 速查表

> [!note] 补充
> 语料未给出完整 API 清单，此处为复习用结构化补全。

| API | 作用 |
|---|---|
| `Twilio.init(sid, token)` | 全局初始化客户端（**只需一次**） |
| `Message.creator(to, from, body)` | 构造 SMS 创建器 |
| `.setMediaUrl(List<URI>)` | 附加多媒体 → 变 MMS，支持多个 |
| `.setStatusCallback(URI)` | 状态变化回调 URL |
| `.setSmartEncoded(true)` | 智能编码（自动处理 GSM/Unicode） |
| `.setMaxPrice(...)` / `.setProvideFeedback(true)` | 限价 / 提交送达质量反馈 |
| `.create()` | **发出远程请求**并返回 `Message` |
| `Message.fetcher(sid).fetch()` | 按 SID 拉取单条最新状态 |
| `Message.reader().read()` | 批量拉取（可 `setTo` / `setDateSent` / `setPageSize` 过滤） |
| `Message.updater(sid).setStatus(Message.Status.CANCELED).update()` | 取消尚未发出的消息（`queued` 状态下有效） |
| `message.getSid()` / `getStatus()` / `getErrorCode()` / `getErrorMessage()` / `getPrice()` / `getDateSent()` | 读取字段 |
| `Message.Status` 枚举 | `QUEUED / SENDING / SENT / DELIVERED / UNDELIVERED / FAILED / RECEIVED / ACCEPTED / READ` |

---

### 补充 B 发送流程时序

> [!note] 补充
> 帮助建立整体认知的时序梳理。

```mermaid
sequenceDiagram
    participant App as Java 应用
    participant Twilio as Twilio REST API
    participant Carrier as 运营商
    App->>Twilio: Message.creator(...).create()
    Twilio-->>App: Message(SID, status=queued)
    Twilio->>Carrier: 提交短信
    Twilio-->>App: StatusCallback: sent
    Carrier-->>Twilio: 投递回执
    Twilio-->>App: StatusCallback: delivered<br/>(或 failed + errorCode)
```

| 阶段 | 状态 | 含义 |
|---|---|---|
| 1 | `queued` | Twilio 已收单 |
| 2 | `sent` | 已交运营商 |
| 3 | `delivered` / `undelivered` / `failed` | 运营商回执（**终态**） |

> [!note] 核心结论
> **整个链路是异步的**，`create()` 只是第 1 步。要拿到终态，只能**轮询 `fetch()`** 或**收 `StatusCallback`**。

---

### 补充 C 生产实践要点

> [!note] 补充
> 语料未涉及，为复习用补全。

| 议题 | 建议 |
|---|---|
| 凭证管理 | 用环境变量 / 密钥管理服务；**绝不入库、绝不进 Git** |
| 号码格式 | 统一 **E.164**（`+` + 国家码 + 号码），入库前做规范化 |
| 幂等 | 同一业务发两次短信代价高，用业务单号做去重 |
| 限流 | Twilio 有 QPS 限制；大批量走 **Messaging Service** 而非单号码 |
| 成本 | 短信按条 + 按国家计费；开启 `MaxPrice` 限价、异常报警 |
| 合规 | 必须提供退订方式（STOP 关键字）；部分国家需事先 consent |
| 可观测 | 记录 SID、状态、errorCode；按 `delivered` 算送达率 |
| 回调安全 | 校验 `X-Twilio-Signature` 请求头，防伪造回调 |
| 重试 | 只对**网络/5xx** 重试，`failed`（内容被拒/余额不足）重试无意义 |
| 测试 | 使用 Twilio 测试凭证（`ACCOUNT_SID` 以 `AC`+测试串开头）避免真实计费 |

> [!warning] 常见坑汇总
> 1. `From` 用了自己的手机号 → API 拒绝。
> 2. `creator()` 参数顺序写反 → 报号码无效。
> 3. 把 `sent` 当送达 → 送达率虚高。
> 4. 循环里误发 → 瞬间产生高额资费。
> 5. 回调 URL 未校验签名 → 可被伪造状态。
> 6. 媒体 URL 私有不可达 → MMS 图片发不出。

> [!info] 记忆锚点
> 建议自己画一张"发一条短信要经历哪些状态"的状态机图：`queued → sending → sent → delivered / undelivered / failed`。
> 核心结论：**`create()` 成功只是入队，终态必须靠 `getStatus()` 轮询或 `StatusCallback` 回调确认。**

---

## 复习检查清单

> [!question] 自测（合上笔记能答出来才算过关）
> 1. 发送短信前必须完成哪两件事？
> 2. Twilio 号码与收件人号码分别在 API 里对应哪个参数？
> 3. E.164 格式是什么？举一个例子。
> 4. TwiML 是什么？举出三个元素及其驱动的操作。
> 5. `Message.creator()` 的参数顺序？
> 6. 哪个方法真正触发远程请求？
> 7. MMS 与 SMS 的代码差别是什么？
> 8. 媒体 URL 有什么要求？
> 9. 为什么 `create()` 成功不等于送达？
> 10. 列出至少 5 个状态码，并指出哪些是终态。
> 11. 原文说哪两个状态可以通过 error code 查详情？
> 12. `sent` 与 `delivered` 的区别？
> 13. 同步查询状态的两个 API 分别是什么？
> 14. `Message.reader().read()` 的本质是什么？
> 15. 为什么要异步查询？比异步查询更优的方案是什么？
> 16. 生产环境凭证该如何管理？
> 17. 回调 URL 如何防止被伪造？

## 相关笔记

- **Twilio**
- **短信服务**
- [[REST API]]
- **Webhook**
- [[XML]]
- **异步编程**
- **CompletableFuture**
- [[消息队列]]
- **幂等性**
- **第三方集成**

