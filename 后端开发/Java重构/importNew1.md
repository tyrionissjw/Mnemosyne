---
title: "ImportNew Java 技术文集（三）"
source: "7c41fd195503d084.txt"
author: ""
tags:
  - 后端开发
  - Java
  - JDBC
  - 并发
  - 复习笔记
date: 2026-09-24
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 42627
---

# ImportNew Java 技术文集（三）

> [!abstract] 主线
> 本文集是 ImportNew 站点的 17 篇 Java 实战短文合集，五条主线：
> ① **[[JDBC]]**——超时三层模型（Transaction / Statement / Socket）、`PreparedStatement`、批量 SELECT 的四种方案、六条性能贴士；
> ② **类加载器**——委托 / 可见性 / 单一性三机制；
> ③ **并发与异步**——`BlockingQueue` 生产者消费者、`TimeUnit.sleep()`、`CompletableFuture` 异步超时；
> ④ **设计习惯**——枚举单例、避免 NPE 的 9 条技巧、不可变类 6 步、Builder 创建不可变类、Observer 相互递归泛型绑定；
> ⑤ **I/O 与内存**——`BufferedInputStream`/`GZIPInputStream` 缓冲参数实测、`MappedByteBuffer` 40GB 虚拟内存。
> 复习目标：**所有数字必须能背**（8192 / 512 / 65536 / 1100ms / 60000ms / 128 线程 / 40GB / 1,1,4,11,51）。

> [!tip] 优先级
> JDBC 超时（三）→ 类加载器（六）→ 不可变类（十一、十二）→ NPE 技巧（十）→ BufferedInputStream 调优（十六）→ CompletableFuture（十七）。

## 目录

| 编号 | 主题 | 核心考点 |
|---|---|---|
| 01 | 用 BitSet 替代 HashSet | 存待删下标，省掉 `extractIndices` 与类型转换 |
| 02 | Java Web Services 面试问题集锦 | 4 种集成方式、SOAP vs REST 五维对比、选型 7 问 |
| 03 | 深入理解 JDBC 的超时设置 | Transaction/Statement/Socket 三层依赖与配置 |
| 04 | 为什么用 PreparedStatement | 预编译、参数化、防注入、IN 子句局限、索引从 1 |
| 05 | JDBC 批处理 Select 语句 | 四种方案 + 素数批量大小 1/4/11/51 |
| 06 | 类加载器的工作原理 | 三种默认加载器、委托/可见性/单一性 |
| 07 | JDBC 性能小贴 | 6 条，含提速 20~50% 与 100% |
| 08 | 阻塞队列实现生产者消费者 | `LinkedBlockingQueue` + `put/take` |
| 09 | 单例模式中为什么用枚举更好 | 线程安全 + 序列化保证 |
| 10 | 避免 NPE 的技巧和最佳实践 | 9 条 |
| 11 | 如何写一个不可变类 | 6 步 + 深拷贝构造器 |
| 12 | 建造者模式创建不可变类 | Builder + clone 返回 |
| 13 | 优先使用 TimeUnit 中的 sleep() | 可读性与 `toMillis` |
| 14 | 相互递归绑定让 Observer 更安全 | 泛型 S/O 双向绑定，编译期捕获 |
| 15 | Java 高速、多线程虚拟内存 | `MappedByteBuffer` 映射 40GB |
| 16 | BufferedInputStream 与 GZIPInputStream | 缓冲大小实测 |
| 17 | 用 CompletableFuture 处理异步超时 | `failAfter` + `acceptEither` 思路 |

---

## 一、用 BitSet 来替代 HashSet

### 1.1 原代码（HashSet）

```java
HashSet<Integer> toRemove = new HashSet<Integer>();
for (Map.Entry<Character, MutableInt> e : occurrences.entrySet()) {
    Character v = e.getKey();
    int found = 0;
    for (int i = 0, ct = e.getValue().intValue(); i < ct; i++) {
        found = indexOf(array, v.charValue(), found);
        if (found < 0) {
            break;
        }
        toRemove.add(found++);
    }
}
return (char[]) removeAll((Object)array, extractIndices(toRemove));
```

- 第 1 行创建的 `HashSet` 用来保存**要删除的元素的下标**。
- 第 13 行调用 `removeAll` 方法，并把要删除元素的下标传给这个方法。

### 1.2 修改后的代码（BitSet）

```java
BitSet toRemove = new BitSet();
for (Map.Entry<Character, MutableInt> e : occurrences.entrySet()) {
    Character v = e.getKey();
    int found = 0;
    for (int i = 0, ct = e.getValue().intValue(); i < ct; i++) {
        found = indexOf(array, v.charValue(), found);
        if (found < 0) {
            break;
        }
        toRemove.set(found++);
    }
}
return (char[]) removeAll(array, toRemove);
```

### 1.3 三处改动

| 位置 | 改动 |
|---|---|
| 第 1 行 | 用 **`BitSet`** 替代 `HashSet` |
| 第 10 行 | 原来在 HashSet 里**添加一个新元素**表示要删除；现在改成**只设置 BitSet 里的某一位**（把指定位置的元素设为 `true`） |
| 第 13 行 | ① `removeAll` 方法被改变，**不再需要进行强制类型转换**；② **不需要对 HashSet 里的元素进行转换**，因为对应索引的位置已经在 BitSet 里被设置为 `true`；③ 因此 **`extractIndices` 方法也可以去掉** |

> [!note] 为什么更快
> `HashSet<Integer>` 要为每个下标装箱成 `Integer` 对象并维护哈希表；`BitSet` 只是**按位设置**，无装箱、无哈希冲突，且天然可用于"某下标是否需删除"的判定。

> [!warning] 原文笔误标注
> 原文"现在改成只用设置设置BitSet"（重复"设置"）与"被设置为 ture"（应为 `true`），均属原文笔误。

---

## 二、Java Web Services 面试问题集锦

### 2.1 应用集成方式有哪些？

| # | 方式 |
|---|---|
| ① | **共享数据库** |
| ② | **批量文件传输**：使用 Scheduled batch job 去抽取多个 app 的数据，并将数据 load 到另一个 app |
| ③ | **远程过程调用（RPC）**：**RMI、Restful WS、SOAP** |
| ④ | **通过消息中间件来交换异步信息（MOM）**：App1 将信息发布到 MOM 的 **queue 或 topic**，app2 从 MOM 获取信息 |

> [!warning] 原文笔误标注
> "Schduled" 应为 "Scheduled"。

### 2.2 应用集成可以采用的 Web 服务方式

**SOAP WS** 和 **RESTful Web Service**。

### 2.3 SOAP WS 与 RESTful Web Service 的不同

| 维度 | SOAP WS | REST |
|---|---|---|
| **集成方式** | 既支持**远程过程调用（RPC）**又支持**消息中间件（MOM）** | **仅支持 RPC 集成方式** |
| **传输协议** | **传输协议无关**：支持 HTTP(S)、Messaging、TCP、UDP、SMTP 等 | **协议相关，只支持 HTTP 或 HTTPS** |
| **数据格式** | **仅允许使用 XML**；定义的操作通过 **POST** 请求发送 | 允许多种：**XML、JSON、文本、HTML** 等；采用标准 **GET、PUT、POST、DELETE** 方法，**所有浏览器都可支持** |
| **关注点** | 重点是通过**操作名**来获取服务，将**应用逻辑**封装为服务 | 重点是通过**资源名**来获取服务，将**数据**封装为服务 |
| **浏览器/AJAX** | — | **AJAX 支持 REST**，可使用 `XMLHttpRequest` 对象；**无状态 CRUD 操作更适合** |
| **缓存** | **无法缓存** SOAP 读取的内容 | **可以缓存**，性能和可扩展性更好 |
| **安全** | 支持 **SSL 和 WS-security**，可按需提升安全指数、通过第三方保证身份认证、除点到点 SSL 外**针对消息不同部分提供不同保密算法** | **只支持点到点 SSL**，且无论是否敏感消息，**SSL 都会加密整条消息** |
| **事务** | 对**基于 ACID 的短寿命事务**与**基于补偿事务的长寿命事务**有深入支持；支持分布式事务的**两阶段提交（two-phase commit）** | 基于 HTTP，**既不兼容 ACID 也不提供两阶段提交** |
| **可靠性** | 通过**内置的重试逻辑**提供**端到端可靠性**（即便经由第三方程序） | **没有标准的消息系统**，寄希望于客户**通过重连**解决通信失败 |

> [!warning] 原文笔误与编号标注
> ① "PSOT" 应为 "POST"；
> ② 原文出现**两个「④」**（安全段与事务段都标为 ④），实际应为 ③④⑤，此处按语义顺序重排为独立行。

### 2.4 如何选择：SOAP WS 还是 REST？

> [!note] 一句话结论
> **基于 REST 的 Web service 优势在于简单、性能不错、可扩展性好，并支持多种数据格式。**
> **SOAP 则适用于安全性和事务处理可靠性方面要求比较高的服务。**

更多考虑依据是设计者对**功能性**和**非功能性需求**的要求。回答下列问题帮助选择：

| 问题 | 倾向 |
|---|---|
| 所提供的服务会暴露**数据**还是**业务逻辑**？ | 暴露数据 → **REST**；暴露业务逻辑 → **SOAP WS** |
| 客户或服务商需要一个**正式的契约（contract）**吗？ | 需要 → **SOAP**（可通过 **WSDL** 提供正式契约） |
| 需要支持多种数据格式吗？ | 需要 → REST |
| a. 需要进行 **AJAX** 调用吗？ | 需要 → **REST**（用 `XMLHttpRequest`） |
| b. 同步调用还是异步调用？ | — |
| c. 有状态还是无状态调用？ | **REST 适合无状态 CRUD** |
| d. 对于**安全性**的要求？ | 高 → **SOAP WS** |
| e. 对于**事务处理**的要求？ | 高 → **SOAP WS** |
| f. 有**带宽限制**吗？ | 有 → REST（**SOAP 消息比较冗长**） |
| g. 哪种更适合开发者？ | **REST 更好实现，也更好测试和维护** |

> [!warning] 原文笔误标注
> "哪种方式更适合开发者呢呢？" 重复"呢"；"WSDL(Web Service Description Language)" 缩写正确。

---

## 三、深入理解 JDBC 的超时设置

### 3.1 引子：一个真实故障

> [!question] 现象
> **为什么我们明明将 query timeout 设置成了 3 秒，系统却持续了 30 分钟的 WAITING 状态？为什么 30 分钟后系统又恢复正常了？**
> 理解了 JDBC 的超时设置后就能找到答案（见 3.3.2）。
>
> **恰当的 JDBC 超时设置能够有效地减少服务失效的时间。**

### 3.2 什么是 JDBC？

Sun 公司一共定义了 **4 种类型**的 JDBC，我们主要使用的是**第 4 种**——该类型的 Driver **完全由 Java 代码实现，通过使用 socket 与数据库进行通信**。

> [!note] 第 4 种 JDBC 的风险
> 它通过 socket 对**字节流**进行处理，因此也有基本网络操作，类似于 `HttpClient` 这种网络操作代码库。
> 当网络操作遇到问题时，会**消耗大量 CPU 资源并失去响应超时**。
> 若没有合理设置 **socket timeout**，会有相同错误——**连接被阻塞**。

### 3.3 应用与数据库间的 timeout 层级

#### 3.3.1 从高到低的依赖

```
Transaction Timeout  →  Statement Timeout  →  JDBC Driver Socket Timeout
```

> [!note] 依赖原则
> **高级别的 timeout 依赖于低级别的 timeout**，只有当低级别的 timeout 无误时，高级别的 timeout 才能确保正常。
> 例如：**当 socket timeout 出现问题时，高级别的 statement timeout 和 transaction timeout 都将失效。**

#### 3.3.2 为什么设置了 statement timeout，网络出错时应用仍无法恢复？

> [!warning] 关键结论（回答 3.1 的故障）
> **statement timeout 无法处理网络连接失败时的超时**，它能做的仅仅是**限制 statement 的操作时间**。
> **网络连接失败时的 timeout 必须交由 JDBC（socket timeout）来处理。**
> JDBC 的 socket timeout **会受到操作系统 socket timeout 设置的影响**——
> 这就解释了为什么案例中 **JDBC 连接会在网络出错后阻塞 30 分钟，然后又奇迹般恢复，即使我们并没有对 JDBC 的 socket timeout 进行设置**。

#### 3.3.3 timeout 层级与 DBCP 的关系

> [!note] 相互独立
> **timeout 层级与 DBCP 是相互独立的。** DBCP 负责的是**数据库连接的创建和管理**，并不干涉 timeout 的处理。
> 当连接在 DBCP 中创建，或 DBCP 发送校验 query 检查连接有效性时，**socket timeout 将会影响这些过程**，但**并不直接对应用造成影响**。
> 在应用中调用 **DBCP 的 `getConnection()`** 时可设置获取数据库连接的超时时间，**但这和 JDBC 的 timeout 毫不相关**。

### 3.4 什么是 Transaction Timeout？

#### 3.4.1 定义与公式

> [!note] 定义
> transaction timeout 一般存在于**框架（Spring, EJB）或应用级**。
> 简单地说：**transaction timeout = "statement Timeout × N（需要执行的 statement 数量） + @（垃圾回收等其他时间）"**。
> **transaction timeout 用来限制执行 statement 的总时长。**

$$\text{Transaction Timeout} = \text{Statement Timeout} \times N + \Delta_{\text{GC 等其他时间}}$$

#### 3.4.2 为什么需要它

> [!info] 量化例子
> 假设执行一个 statement 需要 **0.1 秒**：执行少量 statement 没问题，但若要执行 **100,000 个 statement 则需要 10,000 秒（约 7 个小时）**。这时 transaction timeout 就派上用场了。

#### 3.4.3 Spring 中的配置

```xml
<tx:attributes>
        <tx:method name=“…” timeout=“3″/>
</tx:attributes>
```

或在源码中使用 **`@Transactional`** 注解进行设置。

> [!note] Spring 的实现机制
> Spring 提供的 transaction timeout 配置非常简单：它会**记录每个事务的开始时间和消耗时间**，当**特定的事件发生时**就会对消耗时间做校验，**当超出 timeout 值时将抛出异常**。
> Spring 中**数据库连接被保存在 `ThreadLocal` 里**，这被称为**事务同步（Transaction Synchronization）**；与此同时，**事务的开始时间和消耗时间也被保存下来**。**当使用这种代理连接创建 statement 时，就会校验事务的消耗时间**。

#### 3.4.4 计算示例

> [!question] 例题
> 假设某个事务中包含 **5 个 statement**，每个 statement 的执行时间是 **200ms**，其他业务逻辑的执行时间是 **100ms**，那么 transaction timeout 至少应该设置为多少？
>
> **答案：1,100ms（200 × 5 + 100）。**

### 3.5 什么是 Statement Timeout？

**statement timeout 用来限制 statement 的执行时长**，timeout 的值通过调用 JDBC 的 **`java.sql.Statement.setQueryTimeout(int timeout)`** API 进行设置。

### 3.6 JDBC 的 statement timeout 处理过程

> [!note] 差异性
> 不同的关系型数据库、不同的 JDBC 驱动，其 statement timeout 处理过程会有所不同。
> **Oracle 和 MS SQLServer 的处理相类似，MySQL 和 CUBRID 类似。**

**Oracle JDBC Statement 的 QueryTimeout 处理过程（7 步）：**

| 步骤 | 动作 |
|---|---|
| <1> | 通过调用 `Connection` 的 **`createStatement()`** 方法创建 statement |
| <2> | 调用 `Statement` 的 **`executeQuery()`** 方法 |
| <3> | Statement 通过自身 connection 将 query 发送给 Oracle 数据库 |
| <4> | statement 在 **`OracleTimeoutPollingThread`（每个 classloader 一个）** 上进行注册 |
| <5> | 达到超时时间 |
| <6> | `OracleTimeoutPollingThread` 调用 **`OracleStatement` 的 `cancel()`** 方法 |
| <7> | 通过 connection 向正在执行的 query 发送 **cancel 消息** |

### 3.7 什么是 JDBC 的 socket timeout？

#### 3.7.1 为什么必需

- **第 4 种类型的 JDBC 使用 socket 与数据库连接，数据库并不对应用与数据库间的连接超时进行处理。**
- JDBC 的 socket timeout 在**数据库被突然停掉**或是**发生网络错误（设备故障等原因）**时十分重要。
- **由于 TCP/IP 的结构原因，socket 没有办法探测到网络错误，因此应用也无法主动发现数据库连接断开。**
- 如果没有设置 socket timeout，应用在数据库返回结果前会**无期限地等下去**，这种连接被称为 **dead connection**。

> [!warning] 结论
> **为了避免 dead connections，socket 必须要有超时配置。** socket timeout 可以通过 JDBC 设置，能够**避免应用在发生网络错误时产生无休止等待**，**缩短服务失效的时间**。

#### 3.7.2 与 statement timeout 的大小关系

> [!warning] 必须满足
> **不推荐使用 socket timeout 来限制 statement 的执行时长**，因此 **socket timeout 的值必须要高于 statement timeout**。
> 否则 **socket timeout 将会先生效，这样 statement timeout 就变得毫无意义，也无法生效**。

#### 3.7.3 配置方式

**MS SQL（MySQL URL 形式）：**

```
jdbc:mysql://xxx.xx.xxx.xxx:3306/database?connectTimeout=60000&socketTimeout=60000
```

**Oracle：**

**不支持通过 url 配置**，只能通过 **`OracleDatasource.setConnectionProperties()`** API 设置；
使用 DBCP 时可以调用 **`BasicDatasource.setConnectionProperties()`** 或 **`BasicDatasource.addConnectionProperties()`** 进行设置。

> [!warning] 原文笔误标注
> 原文两个配置小节**都编号为「③」**（应为 ②③）；且第一小节标题写"MS SQL"但 URL 是 `jdbc:mysql://...`（MySQL），**标题与示例不一致**，此处如实保留原文并标注。

### 3.8 Q&A

| 问题 | 答案 |
|---|---|
| **Q1.** 已用 `Statement.setQueryTimeout()` 设置了查询超时，但网络出错时没产生作用 | **查询超时仅在 socket timeout 生效的前提下才有效**，它**不能用来解决外部的网络错误**；必须设置 **JDBC 的 socket timeout** |
| **Q2.** transaction / statement / socket timeout 与 DBCP 配置的关系 | 当通过 DBCP 获取数据库连接时，**除了 DBCP 获取连接时的 waitTimeout 配置以外，其他配置对 JDBC 没有什么影响** |
| **Q3.** 设置了 JDBC socket timeout 后，DBCP 池中 **IDLE 状态**的连接是否也会在超时后被关闭 | **不会。** socket 的设置**只会在产生数据读写时生效**，不会对 DBCP 中的 IDLE 连接产生影响。当 DBCP 中**发生新连接创建、老的 IDLE 连接被移除、或连接有效性校验**时，socket 设置会对其产生一定影响，但**除非发生网络问题，否则影响很小** |
| **Q4.** socket timeout 应该设置为多少 | **必须高于 statement timeout**，但**并没有什么推荐值**。发生网络错误时 socket timeout 生效；**再小心的配置也无法避免网络错误的发生，只是在网络错误发生后缩短服务失效的时间** |

---

## 四、JDBC 为什么要使用 PreparedStatement 而不是 Statement

### 4.1 预编译

> [!note] 机制
> **数据库系统会对 sql 语句进行预编译处理（如果 JDBC 驱动支持的话）**，预处理语句将被预先编译好，
> **这条预编译的 sql 查询语句能在将来的查询中重用**，这样一来，它比 `Statement` 对象生成的查询速度更快。

### 4.2 预处理语句的优势

1. **企业级应用开发中强烈推荐使用 `PreparedStatement` 来做 SQL 查询。**
2. **`PreparedStatement` 可以写动态参数化的查询**——通过使用**相同的 sql 语句和不同的参数值**来做查询，比创建一个不同的查询语句要好。
3. **`PreparedStatement` 比 `Statement` 更快**——为了获得性能优势，应该使用**参数化 sql 查询**而不是**字符串追加**的方式。

```java
// 查询一：没有任何性能优势（字符串拼接）
String loanType = getLoanType();
PreparedStatement prestmt = conn.prepareStatement("select banks from loan where loan_type=" + loanType);

// 查询二：参数化（正确）
PreparedStatement prestmt = conn.prepareStatement("select banks from loan where loan_type=?");
prestmt.setString(1,loanType);
```

4. **`PreparedStatement` 可以防止 SQL 注入式攻击。**

### 4.3 局限性：IN 子句

> [!warning] 一个占位符不能有多个值
> **为了防止 SQL 注入攻击，`PreparedStatement` 不允许一个占位符（?）有多个值**，在执行有 **`IN`** 子句查询的时候这个问题变得棘手起来：

```java
SELECT * FROM loan WHERE loan_type IN (?)
preparedSatement.setString(1, "'personal loan', 'home loan', 'gold loan'");
```

**这个 SQL 查询使用 `PreparedStatement` 就不会返回任何结果。**

> [!warning] 原文笔误标注
> `preparedSatement` 应为 `preparedStatement`（大小写错误）。

### 4.4 驱动不支持预编译时的行为

**不支持预编译 SQL 查询的 JDBC 驱动**，在调用 **`connection.prepareStatement(sql)`** 的时候，**不会**把 SQL 查询语句发送给数据库做预处理，而是**等到执行查询动作的时候（调用 `executeQuery()` 方法时）才把查询语句发送给数据库**——这种情况和使用 `Statement` **是一样的**。

### 4.5 占位符索引

> [!note] 硬知识点
> **占位符的索引位置从 1 开始而不是 0。**

---

## 五、JDBC 批处理 Select 语句

### 5.1 批处理对写操作有效，对查询无效

> [!note] 背景
> **在网络上开销最昂贵的资源就是客户端与服务器往返的请求与响应**，JDBC 中类似的情况就是对数据库的调用。
> 如果你在做**数据插入、更新、删除**操作，可以使用 **`executeBatch()`** 方法减少数据库调用次数：

```java
Statement pstmt = conn.createStatement();
pstmt.addBatch("insert into settings values(3,'liu')");
pstmt.addBatch("insert into settings values(4,'zhi')");
pstmt.addBatch("insert into settings values(5,'jun')");
pstmt.executeBatch();
```

> [!warning] 批量查询没有内建支持
> 不幸的是**对于批量查询，JDBC 并没有内建（built-in）的方法**，而且 **JDBC 执行批处理的时候也不能有 `SELECT` 语句**：

```java
Statement pstmt = conn.createStatement();
pstmt.addBatch("select * from settings");
pstmt.executeBatch();
```

**会抛出异常**（原文未给出具体异常类型，如实标注缺失）。

### 5.2 想当然的错误写法

假设你想从一系列指定的 id 列表中获取名字，逻辑上看起来应该是：

```java
PreparedStatement stmt = conn.prepareStatement(
    "select id, name from users where id in (?)");
stmt.setString("1,2,3");
```

> [!note] 为什么不行
> **JDBC 只允许你用单个的字面值来替换"?"**。JDBC 之所以这么做是有必要的：
> ① **如果 SQL 自身可以改变的话，JDBC 驱动就没法预编译 SQL 语句了**；
> ② 另一方面**它还能防止 SQL 注入攻击**。

> [!warning] 原文代码标注
> `stmt.setString("1,2,3")` 缺第一个参数（应为 `stmt.setString(1, "1,2,3")`），属原文代码不完整。

### 5.3 四种可替代的实现方法

| 方案 | 做法 |
|---|---|
| a | **分别对每个 id 做查询** |
| b | **一个查询做完所有事** |
| c | **使用存储过程** |
| d | **分批处理** |

### 5.4 方法一：分别对每个 id 做查询

```java
PreparedStatement stmt = conn.prepareStatement(
    "select id, name from users where id = ?");
for ( int i=0; i < 100; i++ ) {
  stmt.setInt(i);  // or whatever values you are trying to query by
  // execute statement and get result
}
```

> [!warning] 缺点
> 假设有 **100 个 id，那么就有 100 次数据库调用**。**性能非常慢，数据库往返要处理 100 次。**

### 5.5 方法二：一个查询完成所有事

在运行时用循环构建如下 SQL：

```java
PreparedStatement stmt = conn.prepareStatement(
    "select id, name from users where id in (?, ?, ?)");
stmt.setInt(1);
stmt.setInt(2);
stmt.setInt(3);
```

| 优点 | 缺点 |
|---|---|
| 从代码上相比第一种方法**算是第二简单**；**解决了来回多次请求数据库的问题** | 如果**每次请求参数的个数不一样**时预处理语句**就必须重新编译** |

> [!warning] 参数个数不定的代价（重要）
> 由于每次 **SQL 字面值不匹配**，如果分别用 **10 个 id、3 个 id、100 个**，这样**会在缓存中产生三个预处理语句**。
> 除了重新编译预处理语句之外，**先前缓存池中的预处理语句将被移除（受限于缓存池大小）**，进而导致**重新编译已编译过的语句**。
> 最后，**这种查询方式在内存溢出或磁盘分页操作时查询会占用很长时间**。

**更差的变体——硬编码：**

```java
PreparedStatement stmt = conn.prepareStatement(
    "select id, name from users where id in (1, 2, 3)");
```

> [!warning] 为什么更差
> **这样方式甚至更差，而且没有任何机会对 SQL 语句重用**——至少用"?"还可以对**使用相同数量参数的 SQL 语句**进行重用。

### 5.6 方法三：使用存储过程

> [!note] 权衡
> **它对数据库的依赖比较强，不能随意地切换数据库系统**，否则需要重写存储过程，而且需要你**分离应用服务器与数据库服务器之间的逻辑**。
> **如果应用架构已经使用了存储过程，无疑这是最佳方案。**

### 5.7 方法四：分批处理（推荐）

> [!note] 定位
> **批量查询是方案一和方案二的折衷选择**：预先确定**一批查询参数的常量**，然后用这些参数构建**一批查询**。
> ① 因为**只涉及有限个查询**，所以**有预处理语句的优势（预编译不会与缓存中的预处理发生碰撞）**；
> ② **批处理多个值在相同的查询**保留了**服务器来回请求最小化**的优势；
> ③ 最后**可以通过控制批处理的上限来避免大查询的内存问题**。

```java
public static final int SINGLE_BATCH = 1;
public static final int SMALL_BATCH = 4;
public static final int MEDIUM_BATCH = 11;
public static final int LARGE_BATCH = 51;
```

> [!note] 选批量大小的规则
> 1. 第一件要做的事是**衡量有多少批处理以及每个批处理的大小**（可在运行时试验并改变）。
> 2. **不管真正的批处理大小是多大，你总需要一个大小为 1 的批处理（`SINGLE_BATCH`）**——这样如果有人请求的**就是一个值**，或者在**一个很大的查询中最后遗留下来单个值**，都能派上用场。
> 3. **对于批处理的大小，使用素数会更好些**——换句话说，**大小不应该可以相互整除或者被相同的数整除**。请求数的最大值将有最少的服务器往返。
> 4. **大的批处理大小不应该太大，否则你将遇到内存麻烦**；同时**最小批处理的大小应该很小**，你可能会用它做很多次查询。

**选择批次的循环：**

```java
while ( totalNumberOfValuesLeftToBatch > 0 ) {
int batchSize = SINGLE_BATCH;
if ( totalNumberOfValuesLeftToBatch >= LARGE_BATCH ) {
  batchSize = LARGE_BATCH;
} else if ( totalNumberOfValuesLeftToBatch >= MEDIUM_BATCH ) {
  batchSize = MEDIUM_BATCH;
} else if ( totalNumberOfValuesLeftToBatch >= SMALL_BATCH ) {
  batchSize = SMALL_BATCH;
}
totalNumberOfValuesLeftToBatch -= batchSize;
```

> [!info] 算例：75 个参数
> ① 先选 **51** 个（`LARGE_BATCH`），剩 24 个；
> ② 再用 **11** 个（`MEDIUM_BATCH`），剩 13 个；
> ③ 13 仍 > 11，再做一个 **11** 个的查询，剩 2 个；
> ④ 2 < 最小批量 4（`SMALL_BATCH`），所以做**两次单查询**。
> **总共 5 次往返，用了 3 次预处理在缓存中。这是一个很重要的改进——比单独做 75 次单查询。**

**构建 IN 子句：**

```java
StringBuilder inClause = new StringBuilder();
boolean firstValue = true;
for (int i=0; i < batchSize; i++) {
  inClause.append('?');
  if ( firstValue ) {
    firstValue = false;
  } else {
    inClause.append(',');
  }
}
PreparedStatement stmt = conn.prepareStatement(
    "select id, name from users where id in (" + inClause.toString() + ')');
```

> [!note] 为什么这样能命中缓存
> **现在已经构建了一个真实的预处理语句，由于一直用相同的方式构建的查询，驱动注意到 SQL 是相同的。**

**填参与执行：**

```java
for (int i=0; i < batchSize; i++) {
  stmt.setInt(i);  // or whatever values you are trying to query by
}
```

> [!note] 两个补充
> ① **返回 id 很重要**，这样有利于查找哪个名字对应哪个 id。
> ② 设置合适的值数量去查询，包括其他搜索条件查询——**仅仅只要把这些参数放在之举参数之后**（原文表述），在这种情况下你可以最终当前的索引。
> ③ 从这点来看，你仅仅只是执行查询返回了结果；在第一次尝试时你应关注性能提升，**根据具体情况调整优化批处理的大小（batch size）**。

> [!warning] 原文笔误标注
> ① `SINGLE_BATTCH` 应为 `SINGLE_BATCH`（多一个 T）；
> ② "把这些参数在之举参数之后"语义不明（应为"在占位参数之后"），属原文表述问题；
> ③ 原文方案编号出现"方法②"（应为"方法二"），编号体例不统一。

---

## 六、类加载器的工作原理

### 6.1 三大机制

> [!note] 作用
> **Java 类加载器的作用就是在运行时加载类。** Java 类加载器基于三个机制：**委托、可见性和单一性**。

| 机制 | 内容 |
|---|---|
| **委托** | 将加载一个类的请求**交给父类加载器**，如果这个父类加载器**不能够找到或者加载这个类**，那么再加载它 |
| **可见性** | **子类的加载器可以看见所有的父类加载器加载的类，而父类加载器看不到子类加载器加载的类** |
| **单一性** | **仅加载一个类一次**，这是由**委托机制**确保子类加载器不会再次加载父类加载器加载过的类 |

> [!tip] 实用价值
> **正确理解类加载器能够帮你解决 `NoClassDefFoundError` 和 `java.lang.ClassNotFoundException`**，因为它们和类的加载相关。

### 6.2 三种默认类加载器

| 加载器 | 职责 | 实现 |
|---|---|---|
| **Bootstrap** | 负责加载 **`rt.jar` 中的 JDK 类文件**，是**所有类加载器的父加载器**；**没有任何父类加载器** | 大部分由 **C** 写成；被称为**初始类加载器** |
| **Extension** | 委托给父（Bootstrap），失败后从 **`jre/lib/ext` 目录**或 **`java.ext.dirs` 系统属性**定义的目录加载 | **`sun.misc.Launcher$ExtClassLoader`** |
| **System / Application** | **默认的加载器**，负责从 **classpath 环境变量**加载应用相关类；classpath 通常由 **`-classpath` / `-cp`** 命令行选项定义，或是 **JAR 中 Manifest 的 classpath 属性** | **`sun.misc.Launcher$AppClassLoader`** |

> [!note] 关系与细节
> - **Application 类加载器是 Extension 类加载器的子加载器。**
> - **除了 Bootstrap 类加载器大部分由 C 来写，其他的类加载器都是通过 `java.lang.ClassLoader` 来实现的。**
> - **如果你调用 `String.class.getClassLoader()`，会返回 `null`**（因为 Bootstrap 由 C 实现）。

### 6.3 工作原理

#### 6.3.1 委托机制

> [!info] 完整链路示例（类 `Abc.class`）
> `Application` 类加载器 → 委托给 `Extension` → 再委托给 `Bootstrap`。
> ① `Bootstrap` 先看 `rt.jar` 有没有 → **没有**，请求回到 `Extension`；
> ② `Extension` 查看 `jre/lib/ext` 有没有 → **若找到，则被加载，而 `Application` 类加载器不会加载这个类**；
> ③ **若没找到，再由 `Application` 类加载器从 classpath 中寻找**。
>
> 前提：**类仅在有需要加载的时候被加载。**

#### 6.3.2 可见性机制

**子类加载器可以看到父类加载器加载的类，反之则不行。**
所以：当 `Abc.class` **已经被 Application 类加载器加载过了**，然后**想要使用 Extension 类加载器加载这个类，将会抛出 `java.lang.ClassNotFoundException`**。

```java
package test;

    import java.util.logging.Level;
    import java.util.logging.Logger;

    /**
     * Java program to demonstrate How ClassLoader works in Java,
     * in particular about visibility principle of ClassLoader.
     *
     * @author Javin Paul
     */

    public class ClassLoaderTest {

        public static void main(String args[]) {
            try {
                //printing ClassLoader of this class
                System.out.println("ClassLoaderTest.getClass().getClassLoader() : "
                                     + ClassLoaderTest.class.getClassLoader());

                //trying to explicitly load this class again using Extension class loader
                Class.forName("test.ClassLoaderTest", true
                                ,  ClassLoaderTest.class.getClassLoader().getParent());
            } catch (ClassNotFoundException ex) {
                Logger.getLogger(ClassLoaderTest.class.getName()).log(Level.SEVERE, null, ex);
            }
        }

    }
```

输出：

```
ClassLoaderTest.getClass().getClassLoader() : sun.misc.Launcher$AppClassLoader@601bb1
16/08/2012 2:43:48 AM test.ClassLoaderTest main
SEVERE: null
java.lang.ClassNotFoundException: test.ClassLoaderTest
        at java.net.URLClassLoader$1.run(URLClassLoader.java:202)
        at java.security.AccessController.doPrivileged(Native Method)
        at java.net.URLClassLoader.findClass(URLClassLoader.java:190)
        at sun.misc.Launcher$ExtClassLoader.findClass(Launcher.java:229)
        at java.lang.ClassLoader.loadClass(ClassLoader.java:306)
        at java.lang.ClassLoader.loadClass(ClassLoader.java:247)
        at java.lang.Class.forName0(Native Method)
        at java.lang.Class.forName(Class.java:247)
        at test.ClassLoaderTest.main(ClassLoaderTest.java:29)
```

#### 6.3.3 单一性机制

**父加载器加载过的类不能被子加载器加载第二次。**

> [!warning] 建议
> 虽然**重写违反委托和单一性机制的类加载器是可能的，但这样做并不可取**。
> **你写自己的类加载器的时候应该严格遵守这三条机制。**

### 6.4 如何显式加载类

Java 提供显式加载类的 API：

```java
Class.forName(classname)
Class.forName(classname, initialized, classloader)
```

可以**指定类加载器的名称以及要加载的类的名称**。

> [!note] 内部流程
> 类的加载通过调用 **`java.lang.ClassLoader` 的 `loadClass()`** 方法，而 **`loadClass()` 方法则调用 `findClass()`** 方法来定位相应类的字节码。
> 例子中 Extension 类加载器使用了 **`java.net.URLClassLoader`**，它从 **JAR 和目录**中查找类文件，**所有以 `/` 结尾的查找路径被认为是目录**。
> - **`findClass()` 没找到** → 抛出 **`java.lang.ClassNotFoundException`**；
> - **找到** → 调用 **`defineClass()`** 将字节码转化成类实例，然后返回。

---

## 七、JDBC 性能小贴

### 7.1 贴士一：使用缓存

查出应用中有**多少数据库调用**，然后把它们**减到最少**。

> [!note] 理由与收益
> **不管你信不信，性能问题大多数情况下罪魁祸首是访问数据库的那些代码**——因为连接到数据库需要**准备好连接（connections）**、**往返的网络传输**和**数据库系统后端的处理**。
> 如果你可以把数据缓存下来，这是**减少数据库调用最好的方式**——**即使你的应用有完全动态的数据，短暂的缓存可以节省很大的数据往返传输**。
> **加速 Java 应用后至少能减少 20-50% 的数据库调用。**

### 7.2 贴士二：使用数据库索引

检查数据库**列（columns）**上是否有索引。如果你正做查询发现所花时间比预想的要长，**首先想到的是检查在列上（正在查询的 where 子句中的那列）是否做了索引**。

> [!warning] 常见错误
> **程序员中常犯这个错误**——**有索引和没有索引在做查询时有巨大的差异**。
> **这条贴士在性能上至少能提速 100%。**

### 7.3 贴士三：使用 PreparedStatement

（详见第四节）

### 7.4 贴士四：使用数据库连接池

### 7.5 贴士五：使用 JDBC 批量更新

### 7.6 贴士六：取消自动提交

> [!note] 做法
> 查询时设置 **`setAutoCommit(false)`**。
> **默认 JDBC 连接自动提交模式是打开的**，意味着**每个独立的 SQL 语句都将在自己的事务中执行**。
> 然而你可以**把 SQL 语句按组归到一个逻辑事务中去**，这样通过调用 **`commit()`** 或 **`rollback()`** 要么提交要么回滚。

---

## 八、阻塞队列实现生产者消费者模式

### 8.1 生产者消费者模式的好处

| # | 好处 |
|---|---|
| ① | **简化开发**——你可以独立地或并发地编写消费者和生产者，它仅仅只需知道**共享对象是谁** |
| ② | **解耦**——生产者不需要知道谁是消费者或者有多少消费者，对消费者来说也是一样 |
| ③ | **速度解耦**——生产者和消费者**可以以不同的速度执行** |
| ⑤ | **分离的消费者和生产者在功能上能写出更简洁、可读、易维护的代码** |

> [!warning] 原文编号标注
> 原文编号跳过了 **④**（为 ①②③⑤），此处如实保留原编号并标注缺失。

### 8.2 完整示例

```java
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.LinkedBlockingQueue;
import java.util.logging.Level;
import java.util.logging.Logger;

public class ProducerConsumerPattern {

    public static void main(String args[]){

     //Creating shared object
     BlockingQueue sharedQueue = new LinkedBlockingQueue();

     //Creating Producer and Consumer Thread
     Thread prodThread = new Thread(new Producer(sharedQueue));
     Thread consThread = new Thread(new Consumer(sharedQueue));

     //Starting producer and Consumer thread
     prodThread.start();
     consThread.start();
    }

}

//Producer Class in java
class Producer implements Runnable {

    private final BlockingQueue sharedQueue;

    public Producer(BlockingQueue sharedQueue) {
        this.sharedQueue = sharedQueue;
    }

    @Override
    public void run() {
        for(int i=0; i<10; i++){
            try {
                System.out.println("Produced: " + i);
                sharedQueue.put(i);
            } catch (InterruptedException ex) {
                Logger.getLogger(Producer.class.getName()).log(Level.SEVERE, null, ex);
            }
        }
    }

}

//Consumer Class in Java
class Consumer implements Runnable{

    private final BlockingQueue sharedQueue;

    public Consumer (BlockingQueue sharedQueue) {
        this.sharedQueue = sharedQueue;
    }

    @Override
    public void run() {
        while(true){
            try {
                System.out.println("Consumed: "+ sharedQueue.take());
            } catch (InterruptedException ex) {
                Logger.getLogger(Consumer.class.getName()).log(Level.SEVERE, null, ex);
            }
        }
    }

}
```

输出：

```
Produced: 0
Produced: 1
Consumed: 0
Produced: 2
Consumed: 1
Produced: 3
Consumed: 2
Produced: 4
Consumed: 3
Produced: 5
Consumed: 4
Produced: 6
Consumed: 5
Produced: 7
Consumed: 6
Produced: 8
Consumed: 7
Produced: 9
Consumed: 8
Consumed: 9
```

> [!note] 结论
> 可以看到**生产者线程生产数和消费者线程消费它以 FIFO 的顺序**。

> [!note] 关键 API
> `LinkedBlockingQueue`；生产者用 **`put(i)`**（队列满则阻塞），消费者用 **`take()`**（队列空则阻塞）。生产者循环 **10 次**（`i<10`），消费者是 **`while(true)`** 无限循环。

---

## 九、单例模式中为什么用枚举更好

### 9.1 枚举实现

```java
public enum EasySingleton{
    INSTANCE;
}
```

- 下面这段代码就是声明枚举实例的通常做法，它**可能还包含实例变量和实例方法**（为简单起见未使用）。
- **仅仅需要小心的是：如果你正在使用实例方法，那么你需要确保线程安全**（如果它影响到其他对象的状态的话）。

> [!note] 线程安全边界
> **默认枚举实例的创建是线程安全的**，但是**枚举中的其他任何方法由程序员自己负责**（线程安全）。
> **你可以通过 `EasySingleton.INSTANCE` 来访问，这比调用 `getInstance()` 方法简单多了。**
> **枚举创建的单例在 JVM 层面上也能保证实例是 thread-safe 的。**

### 9.2 序列化问题

> [!warning] 传统单例的序列化陷阱
> 传统单例存在的另外一个问题是：**一旦你实现了序列化接口，那么它们不再保持单例了**——因为 **`readObject()` 方法一直返回一个新的对象**，就像 java 的构造方法一样。
> 你可以通过使用 **`readResolve()`** 方法来避免此事发生：

```java
private Object readResolve(){
        return INSTANCE;
}
```

> [!note] 枚举的优势
> **但是枚举单例，JVM 对序列化有保证。**

---

## 十、避免 Java 应用中 NullPointerException 的技巧和最佳实践

### 10.1 从已知的 String 对象调用 equals / equalsIgnoreCase，而非未知对象

```java
Object unknownObject = null;

//错误方式 – 可能导致 NullPointerException
if(unknownObject.equals("knownObject")){
   System.err.println("This may result in NullPointerException if unknownObject is null");
}

//正确方式 - 即便 unknownObject是null也能避免NullPointerException
if("knownObject".equals(unknownObject)){
    System.err.println("better coding avoided NullPointerException");
}
```

> [!note] 价值
> 这是**避免空指针异常最简单的 Java 技巧**，但**能够导致巨大的改进，因为 `equals()` 是一个常见方法**。

### 10.2 当 valueOf() 和 toString() 返回相同结果时，宁愿使用前者

> [!note] 理由
> 因为**调用 null 对象的 `toString()` 会抛出空指针异常**；如果我们能够使用 `valueOf()` 获得相同的值，那宁愿使用 `valueOf()`——
> **传递一个 null 给 `valueOf()` 将会返回"null"**，尤其是在那些包装类，像 **`Integer`、`Float`、`Double` 和 `BigDecimal`**。

```java
BigDecimal bd = getPrice();
System.out.println(String.valueOf(bd)); //不会抛出空指针异常
System.out.println(bd.toString()); //抛出 "Exception in thread "main" java.lang.NullPointerException"
```

### 10.3 使用 null 安全的方法和库

**Apache commons 中的 `StringUtils`。**
你可以使用 **`StringUtils.isBlank()`、`isNumeric()`、`isWhiteSpace()`** 以及其他的工具方法而不用担心空指针异常。

### 10.4 避免从方法中返回空指针，而是返回空 collection 或者空数组

> [!note] 理由
> 通过**返回一个空 collection 或者空数组**，你可以确保在调用如 **`size()`、`length()`** 的时候**不会因为空指针异常崩溃**。
> `Collections` 类提供了方便的空 List、Set 和 Map：**`Collections.EMPTY_LIST`、`Collections.EMPTY_SET`、`Collections.EMPTY_MAP`**。

```java
public List getOrders(Customer customer){
    List result = Collections.EMPTY_LIST;
    return result;
}
```

### 10.5 使用 annotation `@NotNull` 和 `@Nullable`

### 10.6 避免不必要的自动包装和自动解包

> [!warning] 风险
> 不管其他如**创建临时对象**的缺点，**如果 wrapper 类对象是 null，自动包装同样容易导致空指针异常**。
> 例如如果 person 对象没有电话号码的话会返回 null，如下代码会因为空指针异常崩溃：

```java
Person ram = new Person("ram");
int phone = ram.getPhone();
```

### 10.7 遵从 Contract 并定义合理的默认值

> [!info] 例子
> 例如一个 `Employee` 对象**不能在创建的时候没有 id 和 name**，但是**是否有电话号码是可选的**。
> 现在如果 `Employee` 没有电话号码，你可以**返回一个默认值（例如 0）来代替返回 null**。
> 但**必须谨慎选择**——有时候检查空指针比调用无效号码要方便。
> 同样的，**通过定义什么可以是 null、什么不能为 null，调用者可以作出明智的决定**。
> **failing fast 或接受 null 同样是一个你需要进行选择并贯彻的、重要的设计决策。**

### 10.8 定义数据库中的字段是否可为空

> [!note] 收益
> 在数据库中维护 **null 约束**同样可以帮助你**减少 Java 代码中的空指针检查**。

### 10.9 使用空对象模式（Null Object Pattern）

```
                AbstractObject
                        ↑
                        ↑
        ↑-----------↑--------------------↑
        ↑                                ↑
    RealObject                      NullObject
    +request()                      +request()-----Do nothing
```

```java
public class NullBook implements Book {
    public boolean isNull() {
        return true;
    }

    public void show() {

    }
}

public Book getBook(int ID) {
    Book book;//将原来的ConcreteBook改为Book
    switch (ID) {
    case 1:
        book = new ConcreteBook(ID, "设计模式", "GoF");
        break;
    case 2:
        book = new ConcreteBook(ID, "被遗忘的设计模式", "Null Object Pattern");
        break;
    default:
        book = new NullBook();//创建一个NullBook对象
        break;
    }

    return book;
}
```

> [!note] 要点
> ① 声明类型从 `ConcreteBook` 改为**接口/抽象类 `Book`**；
> ② `NullBook` 实现 `Book`，**`request()` 什么都不做（Do nothing）**，并提供 `isNull()` 返回 `true`；
> ③ `default` 分支返回 `NullBook` 而不是 `null`。

> [!warning] 原文笔误标注
> ① "过返回一个空collection" 应为"通过返回一个空collection"；
> ② "在数据空中维护null约束" 应为"在数据库中"；
> ③ "哟有时候检查空指针" 应为"有时候"；
> ④ "会返回null，如下代码会因为空指针异常崩溃" 处 `int phone = ram.getPhone();` 隐含 `getPhone()` 返回 `Integer`，此处按原文保留。

---

## 十一、如何写一个不可变类？

### 11.1 不可变对象的两个好处

1. **不可变对象对于缓存是非常好的选择**，因为**你不需要担心它的值会被更改**。
2. **不可变类自身是线程安全的**，你不需要考虑多线程环境下的线程安全问题。

### 11.2 创建不可变类的 6 个步骤

| 步骤 | 内容 |
|---|---|
| 1 | **将类声明为 `final`，所以它不能被继承** |
| 2 | **将所有的成员声明为私有的**，这样就不允许直接访问这些成员 |
| 3 | **对变量不要提供 setter 方法** |
| 4 | **将所有可变的成员声明为 `final`，这样只能对它们赋值一次** |
| 5 | **通过构造器初始化所有成员，进行深拷贝（deep copy）** |
| 6 | **在 getter 方法中，不要直接返回对象本身，而是克隆对象，并返回对象的拷贝** |

### 11.3 示例

```java
package com.journaldev.java;

import java.util.HashMap;
import java.util.Iterator;

public final class FinalClassExample {

    private final int id;

    private final String name;

    private final HashMap testMap;

    public int getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    /**
     * 可变对象的访问方法
     */
    public HashMap getTestMap() {
        //return testMap;
        return (HashMap) testMap.clone();
    }

    /**
     * 实现深拷贝(deep copy)的构造器
     * @param i
     * @param n
     * @param hm
     */

    public FinalClassExample(int i, String n, HashMap hm){
        System.out.println("Performing Deep Copy for Object initialization");
        this.id=i;
        this.name=n;
        HashMap tempMap=new HashMap();
        String key;
        Iterator it = hm.keySet().iterator();
        while(it.hasNext()){
            key=it.next();
            tempMap.put(key, hm.get(key));
        }
        this.testMap=tempMap;
    }
}
```

> [!note] 两个关键点
> ① **`getTestMap()` 返回 `(HashMap) testMap.clone()`，而不是 `testMap`**（注释掉的 `//return testMap;` 是错误做法）；
> ② **构造器对传入的 `HashMap` 做逐 key 深拷贝**到 `tempMap`，再赋给 `this.testMap`。

> [!warning] 深拷贝的局限
> 此处的"深拷贝"只是**浅层复制了一层**（`tempMap.put(key, hm.get(key))` 复制的是 value 引用）。若 value 本身是可变对象，仍可被外部修改。原文称其为 deep copy，此处如实保留原文命名。

---

## 十二、如何使用建造者模式（Builder Pattern）创建不可变类

> [!note] 适用时机
> **当可选的成员变量很多的时候，使用建造者模式创建不可变类是不错的方法。**

### 12.1 实现

```java
public class ImmutableClass {

    //required fields
    private int id;
    private String name;

    //optional fields
    private HashMap properties;
    private String company;

    public int getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public HashMap getProperties() {
        //return cloned object to avoid changing it by the client application
        return (HashMap) properties.clone();
    }

    public String getCompany() {
        return company;
    }

    private ImmutableClass(ImmutableClassBuilder builder) {
        this.id = builder.id;
        this.name = builder.name;
        this.properties = builder.properties;
        this.company = builder.company;
    }

        //Builder class
    public static class ImmutableClassBuilder{
        //required fields
        private int id;
        private String name;

        //optional fields
        private HashMap properties;
        private String company;

        public ImmutableClassBuilder(int i, String nm){
            this.id=i;
            this.name=nm;
        }

        public ImmutableClassBuilder setProperties(HashMap hm){
            this.properties = (HashMap) hm.clone();
            return this;
        }

        public ImmutableClassBuilder setCompany(String comp){
            this.company = comp;
            return this;
        }

        public ImmutableClass build(){
            return new ImmutableClass(this);
        }
    }
}
```

### 12.2 测试

```java
public class ImmutableBuilderTest {

    public static void main(String[] args) {

        // Getting immutable class only with required parameters
        ImmutableClass immutableClass = new ImmutableClass.ImmutableClassBuilder(1, "Pankaj").build();

        HashMap hm = new HashMap();
        hm.put("Name", "Pankaj");
        hm.put("City", "San Jose");
        // Getting immutable class with optional parameters
        ImmutableClass immutableClass1 = new ImmutableClass.ImmutableClassBuilder(1, "Pankaj")
                                                     .setCompany("Apple").setProperties(hm).build();

        //Testing immutability
        HashMap hm1 = immutableClass1.getProperties();

        //lets modify the Object passed as argument or get from the Object
        hm1.put("test", "test");

        //check that immutable class properties are not changed
        System.out.println(immutableClass1.getProperties());
    }

}
```

> [!note] 设计要点
> ① **构造器私有**，只接受 Builder：`private ImmutableClass(ImmutableClassBuilder builder)`；
> ② **Builder 的构造参数只放必填字段**（`id`, `name`）；
> ③ **可选字段的 setter 返回 `this`，支持链式调用**；
> ④ **`setProperties(HashMap hm)` 内部先 `hm.clone()`**，切断与外部 Map 的引用；
> ⑤ **getter 返回 `properties.clone()`**；
> ⑥ `build()` 返回 `new ImmutableClass(this)`。
>
> 测试验证：`hm1.put("test","test")` 修改返回的对象后，**`immutableClass1.getProperties()` 不受影响**。

---

## 十三、优先使用 TimeUnit 类中的 sleep()

### 13.1 Thread.sleep() 的可读性问题

- `TimeUnit` 是 **`java.util.concurrent`** 包下面的一个类，提供了**可读性更好的线程暂停操作**，通常用来替换 `Thread.sleep()`。
- `Thread.sleep()` 是**静态方法**，暂停线程时**不会释放锁**，会抛出 **`InterruptedException`**（如果有线程中断了当前线程）。
- 它是**重载方法**，可以接收**长整型毫秒**和**长整型纳秒**参数——这造成的问题是**很难知道当前线程到底睡眠了多少秒、分、小时或者天**。

```java
Thread.sleep(2400000)
```

> [!question] 粗略一看，你能计算出当前线程是等待多长时间吗？
> 可能有些人可以，但对于大多数程序员来说这种写法的可读性还是很差的——**你需要把毫秒转换成秒和分**。

稍微好一点的例子：

```java
Thread.sleep(4*60*1000);
```

> [!warning] 原文数值不一致标注
> `Thread.sleep(2400000)` = 2,400,000 ms = **40 分钟**；而同段对比的 `Thread.sleep(4*60*1000)` = 240,000 ms = **4 分钟**。
> **两者相差 10 倍，原文在举例上不一致**，此处如实标注、不作调和。

### 13.2 TimeUnit 的解决方式

`TimeUnit` 通过指定 **DAYS、HOURS、MINUTES、SECONDS、MILLISECONDS 和 NANOSECONDS** 解决该问题。

```java
TimeUnit.MINUTES.sleep(4);   // 线程睡眠4分钟
```

> [!note] 枚举应用典范
> **`java.util.concurrent.TimeUnit` 是 Java 枚举应用场景中最好的例子之一——所有 TimeUnit 都是枚举实例。**

```java
public class TimeUnitTest {

    public static void main(String args[]) throws InterruptedException {

        System.out.println("Sleeping for 4 minutes using Thread.sleep()");
        Thread.sleep(4 * 60 * 1000);
        System.out.println("Sleeping for 4 minutes using TimeUnit sleep()");

        TimeUnit.SECONDS.sleep(4);
        TimeUnit.MINUTES.sleep(4);
        TimeUnit.HOURS.sleep(1);
        TimeUnit.DAYS.sleep(1);
    }
}
```

> [!warning] 异常不变
> **`TimeUnit.sleep()` 内部调用的 `Thread.sleep()` 也会抛出 `InterruptedException`**（原文写作 `InterruptException`，系笔误）。

### 13.3 单位换算

除了 sleep 功能外，`TimeUnit` 还提供了**便捷方法用于把时间转换成不同单位**。例如把秒转换成毫秒：

```java
TimeUnit.SECONDS.toMillis(44)
```

---

## 十四、相互递归绑定让 Observer 更安全

### 14.1 场景与问题

假设家里有四个成员：妈妈、爸爸、一个婴儿和一条狗。

**婴儿哭了 → 妈妈换尿布（`Baby` 是被观察对象，`Mother` 是观察者）：**

```java
public class Baby extends Observable {
   private String name;
   public Baby(String name) {
    this.name = name;
   }
   public void babyIsCrying() {
    setChanged();
    notifyObservers(name);
   }
}
public class Mother implements Observer {
   @Override
   public void update(Observable subject, Object param) {
    String babyName = (String) param;
    System.out.println("Let's change that diaper on " + babyName + "!");
  }
}
```

**狗叫 → 爸爸带它出去走走（`Dog` 是被观察者，`Father` 是观察者）：**

```java
public class Dog extends Observable {
   private String name;
   public Dog(String name) {
    this.name = name;
   }
   public void barks() {
    setChanged();
    notifyObservers(name);
   }
}
public class Father implements Observer {
   @Override
   public void update(Observable o, Object arg) {
    String dogName = (String) arg;
    System.out.println(dogName + ", let's go to a walk!");
   }
}
```

> [!warning] 致命缺陷
> 但是，**如果有人理解错了关系，把 `Mother` 作为了 `Dog` 的观察者——编译器不会报错，运行的时候会默默地为小狗换尿布，并且甚至不会警告我们犯了这么一个严重的错误。**

验证代码：

```java
public class TestingLegacy {
   public static void main(String[] args) {
   Baby david = new Baby("David");
    Mother mom = new Mother();

    Dog rover = new Dog("Rover");
    Father john = new Father();

    // test mother-baby relationship
    david.addObserver(mom);
    david.babyIsCrying();
    // test father-dog relationship
    rover.addObserver(john);
    rover.barks();

    // delete observers to test wrong relatinships
    david.deleteObservers();
    rover.deleteObservers();

    System.out.println("Add a wrong relationship and test.");

    // add the father as the baby's observer
    david.addObserver(john);
    // add the mother as the dog's observer
    rover.addObserver(mom);

    david.babyIsCrying();
    rover.barks();
   }
}
```

### 14.2 第一步：用泛型增加绑定

> [!note] 思路
> 为了确保一个 **Subject-Observer 关系被很好地建立**，应该用 **Java 5 的泛型**——通过泛型**让更多的 bug 在编译时就可以被检测出来**，增加代码稳定性。
>
> **但这里有一个小问题**：因为 **`Observable` 和 `Observer` 是 Java docs 中的一部分，我们不能也不应该改变它们**。
> 所以**可以去增加绑定，使用泛型签名来创建它们的子类而不是它们本身**——**通过泛型签名来编译泛型对象，但运行的代码是子类文件**。
> 当代码还没有发布或由别人来维护代码的时候，这个技术很合适。

用类型参数 **S（Subject）** 和 **O（Observer）** 来替换 `Observable` 和 `Observer`：

```java
public class Observable<O extends Observer<?, A>, A> {..}
public interface Observer<S extends Observable<?, A>, A> {...}
```

> [!note] 收益
> ① 这样在 Observer 的更新方法里，**可以调用 Subject 所支持的所有方法而不需要预先进行类型转换**；
> ② 同样的，**在 Object 的方法签名中我们也常常有机会用到泛型**——所以应该**增加一个类型参数、一个使它和参数类型一致的参数**。

**结果**：创建 `Mother-Baby` 关系可正常运行；但若是 `Mother-Dog`——**编译是正常的，但是这次在运行的时候抛出了 `ClassCastException`（类型转换异常）**：

```java
class WrongBoundedBaby extends Observable<WrongBoundedMother, String>
class WrongBoundedMother implements Observer<Dog, String>
```

```
Exception in thread "main" java.lang.ClassCastException: bounds.WrongBoundedBaby cannot be cast to bounds.Dog
  at bounds.WrongBoundedMother.update(WrongBoundedMother.java:1)
  at java.util.Observable.notifyObservers(Observable.java:142)
  at bounds.WrongBoundedBaby.babyIsCrying(WrongBoundedBaby.java:28)
  at bounds.TestingLegacy.main(TestingLegacy.java:38)
```

### 14.3 第二步：相互递归绑定（最终方案）

> [!warning] 第一步还不够好
> **这显然还不够好——直到运行的时候才检测到了这个 Bug。**
> 我们需要 **S 在 Observable 范围内，那样它就可以作为一个参数传递给 Observer**；
> 并且**要求 O 在 Observer 的范围内，这样就可以作为一个参数传递给 Observable**。

```java
class Observable<S extends Observable<S, O, A>, O extends Observer<S, O, A>, A>
interface Observer<S extends Observable<S, O, A>, O extends Observer<S, O, A>, A>
```

**修改后的版本：**

```java
class Baby extends Observable<Baby, Mother, String>
class Mother implements Observer<Baby, Mother, String>
class Dog extends Observable<Dog, Father, String>
class Father implements Observer<Dog, Father, String>
```

> [!note] 最终效果
> **这样，如果创建 Mother-Dog 关系，编译报错。**（错误从运行期提前到编译期）

> [!warning] 原文笔误标注
> ① `relatinships` 应为 `relationships`；
> ② `Obervable` 应为 `Observable`；
> ③ `ClassCastExeption` 应为 `ClassCastException`。

---

## 十五、Java 高速、多线程虚拟内存

### 15.1 核心思想

> [!question] 两个问题
> 你想在**标准硬件**上运行 **TB 级甚至 PB 级内存**的 JVM 吗？
> 你想**与内存交互一样读写文件**，且**无需关心文件的打开、关闭、读、写**吗？

> [!note] 关键转变
> **JVM 的 64 位地址空间使这些成为可能。**
> 首先，**不要在观念上将内存和磁盘进行区分，而是统一处理为内存映射文件**。
> - 在 **32 位地址空间**时，内存映射文件**只是为了高速访问磁盘**（受限于虚拟机有限地址空间，不支持大规模虚拟内存或大文件）。
> - 如今 JVM 已发展为 **64 位**，且可在 64 位操作系统上运行。**在一个进程的地址空间中，内存映射文件大小就可以达到 TB 甚至 PB。**
> - **进程无需关心内存是在 RAM 或是磁盘上——操作系统会负责处理，而且处理得非常高效。**

### 15.2 使用 `MappedByteBuffer` 映射大内存

> [!note] 关键点
> 使用 Java 的 **`MappedByteBuffer`** 类访问内存映射文件。该类的实例对象与普通的 `ByteBuffer` 一样，**但包含的内存是虚拟的——可能是在磁盘上，也可能是在 RAM 中**，无论哪种都由操作系统负责处理。
> **因为 `ByteBuffer` 的大小上限是 `Integer.MAX_VALUE`，我们需要若干个 `ByteBuffer` 来映射大量内存。**
> **在这个示例中，我映射了 40GB。**

```java
public MapperCore(String prefix, long size) throws IOException {
	coreFile = new File(prefix + getUniqueId() + ".mem");
	// This is a for testing - to avoid the disk filling up
	coreFile.deleteOnExit();
	// Now create the actual file
	coreFileAccessor = new RandomAccessFile(coreFile, "rw");
	FileChannel channelMapper = coreFileAccessor.getChannel();
	long nChunks = size / TWOGIG;
	if (nChunks > Integer.MAX_VALUE)
		throw new ArithmeticException("Requested File Size Too Large");
	length = size;
	long countDown = size;
	long from = 0;
	while (countDown > 0) {
		long len = Math.min(TWOGIG, countDown);
		ByteBuffer chunk = channelMapper.map(MapMode.READ_WRITE, from, len);
		chunks.add(chunk);
		from += len;
		countDown -= len;
	}
}
```

> [!note] 分块逻辑
> ① 每块最大 **`TWOGIG`**（2GB）；
> ② `nChunks = size / TWOGIG`，**若超过 `Integer.MAX_VALUE` 抛 `ArithmeticException("Requested File Size Too Large")`**；
> ③ 循环 `map(MapMode.READ_WRITE, from, len)`，`from += len`、`countDown -= len`，把每块加入 `chunks`；
> ④ `coreFile.deleteOnExit()` 防止测试时磁盘被填满。

> [!warning] 原文笔误标注
> 原文 "Intger.MAX_VALUE" 应为 **`Integer.MAX_VALUE`**。

### 15.3 线程

> [!note] 为什么内存映射文件适合多线程
> 一个极其强大且简单易用的方法就是**线程**。但是**普通的 Java IO 简直就是线程的噩梦**——**两个线程无法在不引起冲突的情况下同时访问相同的数据流或 `RandomAccessFile`**。
> 虽然可以使用**非阻塞 IO**，但**会增加代码的复杂性并对原有的代码造成侵入**。
> **与其他的内存线程一样，内存映射文件也是由操作系统来处理——可以根据读写需要，在同一时刻尽可能多地使用线程。**

> [!info] 实测数据
> **我的测试代码有 128 个线程，而且工作得很好（虽然机器发热比较大）。**
> **唯一重要的技巧是复用 `MappedByteBuffer` 对象，避免自身位置状态引发问题。**

```java
@Test
	public void readWriteCycleThreaded() throws IOException {
		final MapperCore mapper = new MapperCore("/tmp/MemoryMap", BIG_SIZE);
		final AtomicInteger fails = new AtomicInteger();
		final AtomicInteger done = new AtomicInteger();
		Runnable r = new Runnable() {
			public void run() {
				try {
					// Set to 0 for sequential test
					long off = (long) ((BIG_SIZE - 1024) * Math.random());
					System.out.println("Running new thread");
					byte[] bOut = new byte[1024];
					double counts = 10000000;
					for (long i = 0; i < counts; ++i) {
						ByteBuffer buf = ByteBuffer.wrap(bOut);
						long pos = (long) (((BIG_SIZE - 1024) * (i / counts)) + off) % (BIG_SIZE - 1024);
						// Align with 8 byte boundary
						pos = pos / 8;
						pos = pos * 8;
						for (int j = 0; j < 128; ++j) {
							buf.putLong(pos + j * 8);
						}
						mapper.put(pos, bOut);
						byte[] bIn = mapper.get(pos, 1024);
						buf = ByteBuffer.wrap(bIn);
						for (int j = 0; j < 128; ++j) {
							long val = buf.getLong();
							if (val != pos + j * 8) {
								throw new RuntimeException("Error at " + (pos + j * 8) + " was " + val);
							}
						}
					}
					System.out.println("Thread Complete");
				} catch (Throwable e) {
					e.printStackTrace();
					fails.incrementAndGet();
				} finally {
					done.incrementAndGet();
				}
			}
		};
		int nThreads = 128;
		for (int i = 0; i < nThreads; ++i) {
			new Thread(r).start();
		}
		while (done.intValue() != nThreads) {
			try {
				Thread.sleep(1000);
			} catch (InterruptedException e) {
				// ignore
			}
		}
		if (fails.intValue() != 0) {
			throw new RuntimeException("It failed " + fails.intValue());
		}
	}
```

> [!info] 运行结果解读
> 代码运行时会启动 **128 个线程**，**超出 CPU 的最大负载（800%）**，**直到操作系统检测到该进程的内存不足**。
> 在这个时候，**系统开始对内存映射文件的读写进行分页**。为实现这一目标，**内核会占用一定的 CPU，Java 进程的性能会下降到 650～750%**。
> **Java 无需关心读取、写入、同步或类似的东西——操作系统会负责处理。**

### 15.4 随机 vs 连续访问性能

> [!note] 量化结论
> **如果读取和写入点不是连续而是随机的，性能下降有所区别（带有交换时会达到 750%，否则会达到 250%）。**
> 作者判断：**这种方式可能更适合处理少量的大数据对象，而不适用于大量的小数据对象。**
> 对于后者，可能的处理办法是**预先将大量小数据对象加载到缓存中，再将其映射到虚拟内存**。

### 15.5 应用场景

> [!note] 替代文档服务中的 RAM 缓存
> 另一个同样有效的应用场景是**替代文档服务中过度设计的 RAM 缓存解决方案**。
> 想想看，我们有一个**几 TB 的中等规模的文档库**，可能包含**图片、短片和 PDF 文件**。
> 有一种常见的快速访问磁盘的方法：**使用文件的 RAM 缓存弱引用或软引用**——但是，**这会对 JVM 垃圾收集器产生重大影响，并且增加操作难度**。
> **如果将整个文档映射到虚拟内存，可以更加简单地完成同样的工作：**
> ① **操作系统会根据需要将数据读入内存**；
> ② 更重要的是，**操作系统将尽量保持 RAM 中最近被访问的内存页**——这意味着**内存映射文件就像 RAM 缓存一样，不会对 Java 或 JVM 垃圾收集器产生任何影响**。

---

## 十六、Java 性能调优指南：BufferedInputStream 和 GZIPInputStream

### 16.1 何时不需要缓冲

> [!note] 缓冲的本质
> **缓冲是用来减少来自输入设备的单独读取操作数的数量。** 许多开发者往往忽视这一点，并经常将 `InputStream` 包含进 `BufferedInputStream` 中，如：

```java
final InputStream is = new BufferedInputStream( new FileInputStream( file ) );
```

> [!note] 简化规则
> **当你的数据块足够大的时候（100K+），你不需要使用缓冲**——你可以**处理任何长度的块**（不需要保证在缓冲前缓冲区中至少有 N bytes 可用字节）。
> **在所有其他情况下，你都需要缓冲输入数据。**
> **最简单的不需要缓冲的例子就是手动复制文件的过程。**

```java
public static void copyFile( final File from, final File to ) throws IOException {
    final InputStream is = new FileInputStream( from );
    try
    {
        final OutputStream os = new FileOutputStream( to );
        try
        {
            final byte[] buf = new byte[ 8192 ];
            int read = 0;
            while ( ( read = is.read( buf ) ) != -1 )
            {
                os.write( buf, 0, read );
            }
        }
        finally {
            os.close();
        }
    }
    finally {
        is.close();
    }
}
```

> [!warning] 衡量困难
> **衡量文件复制的性能是非常困难的，因为这很大程度上受到操作系统写入缓存的影响。**

### 16.2 用 Java NIO 复制文件

文件复制经常通过 Java NIO 实现，使用 **`FileChannel.transferTo` 或 `transferFrom`** 方法。

> [!note] 为什么更快
> 使用这些方法**不需要再在内核和用户态之间频繁转换**（在用户的 java 程序中将读入数据转换为字节缓存，再通过内核调用将它复制回输出文件中）。
> 相反，**它们在内核模式中传输尽可能多的数据，尽可能做到不返回用户的代码中**。
> 因此，**Java NIO 会使用较少的 CPU 周期，并腾出留给其他程序**。
> **然而，只有高负荷的环境下才能看到这当中的差异**（在我的机器中，**NIO 模式的 CPU 总占用率为 4%，而旧的流模式 CPU 总占用率则为 8-9%**）。

```java
private static void copyFileNio( final File from, final File to ) throws IOException {
    final RandomAccessFile inFile = new RandomAccessFile( from, "r" );
    try
    {
        final RandomAccessFile outFile = new RandomAccessFile( to, "rw" );
        try
        {
            final FileChannel inChannel = inFile.getChannel();
            final FileChannel outChannel = outFile.getChannel();
            long pos = 0;
            long toCopy = inFile.length();
            while ( toCopy > 0 )
            {
                final long bytes = inChannel.transferTo( pos, toCopy, outChannel );
                pos += bytes;
                toCopy -= bytes;
            }
        }
        finally {
            outFile.close();
        }
    }
    finally {
        inFile.close();
    }
}
```

### 16.3 缓冲大小

| 类 | 默认缓冲大小 | 建议 |
|---|---|---|
| **`BufferedInputStream`** | **8192 字节** | 提高至 **64K（65536）**；若有非常大的输入文件（**512K ~ 2M**），可进一步减少磁盘读入数量 |
| **`GZIPInputStream`** | **512 字节** | 设置成更高的数值 |

> [!note] 为什么是 8192 与如何调
> 缓冲大小实际上是**从输入设备中准备读取的块的平均大小**。这就是为什么它经常值得精确地提高至 **64K（65536）**。
> 许多专家也建议**将此值设置为 4096 的整数倍——一个普通磁盘扇区的大小**。
> **所以，不要将缓冲区的大小设置为像 125000 这样的大小，取而代之的应该是像 131072（128K）这样的大小。**

```java
final InputStream is = new GZIPInputStream( new BufferedInputStream( new FileInputStream( file ) ) );
```

> [!warning] 上面这种写法是错的（BufferedInputStream 多余）
> **不过 `BufferedInputStream` 在此处是多余的，因为 `GZIPInputStream` 已经拥有了自己的内建缓冲区**，它里面有一个字节缓冲区，默认 **512 字节**，所以**它必须被设置成一个更高的数值**。
> **一个更理想地使用 `GZIPInputStream` 的方式如下：**

```java
final InputStream is = new GZIPInputStream( new FileInputStream( file ), 65536 );
```

### 16.4 重载 `BufferedInputStream.available()` 提速

> [!warning] 问题场景
> 如果你有一个 `new BufferedInputStream( new FileInputStream( file ) )` 对象，并且**需要频繁地调用它的 `available` 方法**（例如，每输入一次信息都需要调用一次或者两次），**考虑重载 `BufferedInputStream.available` 方法，它将极大地提高文件读取的速度**。
>
> **标准实现的问题**：`BufferedInputStream.available` 的标准实现将返回 **`BufferedInputStream` 自身的内部缓冲区可用字节数** 与 **底层输入流调用 `available()` 结果** 的**总和**——因此**每次调用它都会调用底层输入流的 `available()` 方法**。
> 假设只希望知道**缓冲区中是否还有空间可用**，可以重载 `available` 方法。

```java
public class FasterBufferedInputStream extends BufferedInputStream
{
    public FasterBufferedInputStream(InputStream in, int size) {
        super(in, size);
    }
    //如果有东西可用，该方法将返回一个正数，否则它会返回0。
    public int available() throws IOException {
        if (in == null)
            throw new IOException( "Stream closed" );
        final int n = count - pos;
        return n > 0 ? n : in.available();
    }
}
```

> [!info] 实测方法与数据
> 为了测试这个实现，尝试使用标准版和改进版的 `BufferedInputStream` 去读取 **4.5G 的文件**，它们都有 **64K 的缓冲区大小**，并且**每读取 512 或者 1024 字节的时候就调用一次 `available()` 方法**。
> **干净的测试需要操作系统在每一次测试之后重启以清除磁盘缓存**，于是作者决定**在热身阶段读取文件，当文件已经在磁盘缓存时就用两种方法测试性能**。

| 版本 | standard, 每 512 字节一次 | improved, 每 512 字节一次 | standard, 每 1024 字节一次 | improved, 每 1024 字节一次 |
|---|---|---|---|---|
| **Java 6** | 17.062 sec | **2.11 sec** | 9.592 sec | **2.047 sec** |
| **Java 7** | 17.337 sec | **2.125 sec** | 9.748 sec | **2.044 sec** |

> [!note] 结论
> **标准类的运行时间与 `available()` 调用的数量呈线性关系；而改进的方法运行时间看起来与调用的次数无关。**
> 每 512 字节调用一次时，改进版快约 **8 倍**（17.06 → 2.11）；每 1024 字节调用一次时，快约 **4.7 倍**（9.59 → 2.05）。

**测试代码：**

```java
private static void testRead( final InputStream is ) throws IOException {
    final long start = System.currentTimeMillis();
    final byte[] buf = new byte[ 512 ];   //or 1024 bytes
    while ( true )
    {
        if ( is.available() == 0 ) break;
        is.read( buf );
    }
    final long time = System.currentTimeMillis() - start;
    System.out.println( "Impl: " + is.getClass().getCanonicalName() + " time = " + time / 1000.0 + " sec");
}
```

使用以下声明变量调用以上方法：

```java
final InputStream is1 = new BufferedInputStream( new FileInputStream( file ), 65536 );
// and
final InputStream is2 = new FasterBufferedInputStream( new FileInputStream( file ), 65536 );
```

### 16.5 总结

1. **`BufferedInputStream` 和 `GZIPInputStream` 都有内建的缓冲区。前者默认的缓冲大小是 8192 字节，后者则为 512 字节。**
2. **一般而言，它值得增加任何它们的整数倍大小到至少 65536。**
3. **不要使用 `BufferedInputStream` 作为 `GZIPInputStream` 的输入**，相反，**显式地在构造器中设置 `GZIPInputStream` 的缓存大小**。

> [!warning] 原文编号标注
> 原文出现**两个「4、」**（"如果你有一个new BufferedInputStream…" 与 "4、总结" 都标为 4），实际应为 4 与 5，此处按语义顺序编排。

---

## 十七、用 CompletableFuture 处理异步超时

### 17.1 问题起点

```java
public void serve() throws InterruptedException, ExecutionException, TimeoutException {
  final Future<Response> responseFuture = asyncCode();
  final Response response = responseFuture.get(1, SECONDS);
  send(response);
}
private void send(Response response) {
  //...
}
```

> [!warning] 症状
> **该代码使用了一个包含 1000 个线程的线程池，所有的线程都阻塞在这个 `get()` 中。系统的处理速度跟不上并发请求的数量。**
> **重构以后，我们干掉了所有的这些线程仅保留了一个，极大地减少了内存的占用。**

### 17.2 第一步：用 `CompletableFuture` 替换简单的 `Future`

**① 通过控制任务提交到 `ExecutorService` 的方式**：只需用 **`CompletableFuture.supplyAsync(…, executorService)`** 来代替 **`executorService.submit(…)`** 即可。

**② 处理基于回调函数的 API**：使用 **promises**。

> [!warning] 否则的后果
> **否则（如果你已经使用了阻塞式的 API 或 `Future<T>`）会导致很多线程被阻塞。这就是为什么现在这么多异步的 API 都让人很烦了。**

重写后：

```java
public void serve() throws InterruptedException, ExecutionException, TimeoutException {
    final CompletableFuture<Response> responseFuture = asyncCode();
    final Response response = responseFuture.get(1, SECONDS);
    send(response);
}
```

### 17.3 第二步：用新风格编程

```java
public void serve() {
    final CompletableFuture<Response> responseFuture = asyncCode();
    responseFuture.thenAccept(this::send);
}
```

> [!note] 收益与注意点
> **功能上是等同的，但是 `serve()` 只会运行一小段时间（不会阻塞或等待）。**
> **只需要记住：`this::send` 将会在完成 `responseFuture` 的同一个线程内执行。**
> 如果你不想花费太大的代价来重载已经存在的线程池或 `send()` 方法，**可以考虑通过 `thenAcceptAsync(this::send, sendPool)`**。

> [!warning] 但丢失了两个重要属性：**异常传播** 与 **超时**
> **异常传播很难实现，因为我们改变了 API。当 `serve()` 存在的时候，异步操作可能还没有完成。**
> 如果你关心异常，可以考虑返回 `responseFuture` 或者其他可选的机制。**至少，应该有异常的日志，否则该异常就会被吞噬了。**

```java
final CompletableFuture<Response> responseFuture = asyncCode();
responseFuture.exceptionally(throwable -> {
    log.error("Unrecoverable error", throwable);
    return null;
});
```

> [!warning] 链式调用的顺序陷阱
> **`exceptionally()` 试图从失败中恢复过来，返回一个可选的结果。**
> 这个地方虽可以正常工作，**但是如果对 `exceptionally()` 和 `thenAccept()` 使用链式调用，即使失败了也还是会调用 `send()` 方法**，返回一个 `null` 参数，或者任何其它从 `exceptionally()` 方法中返回的值。

```java
responseFuture.exceptionally(throwable -> {
	log.error("Unrecoverable error", throwable);
	return null;
}).thenAccept(this::send);  //probably not what you think
```

### 17.4 第三步：构造必定会失败的 Future（恢复超时）

> [!note] 需求
> 我们原始的代码在 `Future` 完成之前**最多等待（阻塞）1 秒**，否则就会抛出 **`TimeoutException`**。我们丢失了这个功能。
> **为了维持超时机制，而又不破坏事件驱动的原则，我们需要建立一个额外的模块：一个在给定时间后必定会失败的 Future。**

```java
public static <T> CompletableFuture<T> failAfter(Duration duration) {
    final CompletableFuture<T> promise = new CompletableFuture<>();
    scheduler.schedule(() -> {
        final TimeoutException ex = new TimeoutException("Timeout after " + duration);
        return promise.completeExceptionally(ex);
    }, duration.toMillis(), MILLISECONDS);
    return promise;
}

private static final ScheduledExecutorService scheduler =
        Executors.newScheduledThreadPool(
                1,
                new ThreadFactoryBuilder()
                        .setDaemon(true)
                        .setNameFormat("failAfter-%d")
                        .build());
```

> [!note] 机制
> 我们创建一个 **promise（没有后台任务或线程池的 Future）**，然后在给定的 **`java.time.Duration`** 之后会抛出 `TimeoutException` 异常。
> **如果在某个地方调用 `get()` 获取这个 Future，阻塞的时间到达这个指定的时间后会抛出 `TimeoutException`。**
> 调度器是**单线程、daemon、线程名格式 `failAfter-%d`** 的 `ScheduledExecutorService`。

### 17.5 最终解决方案

```java
final CompletableFuture<Response> responseFuture = within(
        asyncCode(), Duration.ofSeconds(1));
responseFuture
        .thenAccept(this::send)
        .exceptionally(throwable -> {
            log.error("Unrecoverable error", throwable);
            return null;
        });
```

> [!info] 语料缺失说明
> 原文在此处**只给出了 `within(...)` 的调用，未提供 `within()` 方法的实现**（按其语义应为 `acceptEither(asyncCode(), failAfter(duration))` 之类的组合）。**原文缺失，此处如实标注，不作编造。**
> 注意最终版把 **`exceptionally` 放在 `thenAccept` 之后**——与 17.3 中被批评的"顺序陷阱"（先 `exceptionally` 后 `thenAccept`）相反。

> [!warning] 原文笔误标注
> ① `responseFutureor` 应为 `responseFuture`；
> ② `withthenAccept()` 应为 `thenAccept()`；
> ③ `inal CompletableFuture<Response> responseFuture` 应为 `final`；
> ④ 17.3 中示例代码段以 `inal` 开头，同属 `final` 拼写缺失。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. 用 BitSet 替代 HashSet 存"待删下标"，有哪三处改动？为什么能去掉 `extractIndices`？
> 2. 应用集成的四种方式？RPC 包含哪三种具体技术？MOM 中 App 之间靠什么交换？
> 3. SOAP 与 REST 在**集成方式 / 传输协议 / 数据格式 / 缓存 / 安全 / 事务 / 可靠性**七个维度上的差异？
> 4. 为什么 SOAP 支持两阶段提交而 REST 不支持？REST 只支持哪种 SSL？
> 5. 选型七问：暴露数据 vs 业务逻辑分别选谁？需要正式契约选谁？有带宽限制选谁？
> 6. JDBC 第 4 种类型的特点？为什么它必须配 socket timeout？
> 7. timeout 三层依赖顺序？socket timeout 出问题时哪两层失效？
> 8. **为什么 query timeout 设 3 秒，却 WAITING 了 30 分钟又自己恢复？**
> 9. transaction timeout 的公式？5 个 statement × 200ms + 100ms 至少设多少？100,000 × 0.1s 是多少秒/小时？
> 10. Spring 的 transaction timeout 靠什么保存？数据库连接存在哪里（ThreadLocal / 事务同步）？什么时候校验耗时？
> 11. statement timeout 用哪个 API 设置？Oracle 的 QueryTimeout 处理 7 步？`OracleTimeoutPollingThread` 每什么一个？
> 12. 什么是 dead connection？socket timeout 与 statement timeout 的大小关系？
> 13. MySQL URL 上两个超时参数叫什么、示例值多少？Oracle 为什么不能通过 URL 配置、改用哪些 API？
> 14. Q3：socket timeout 会让 DBCP 的 IDLE 连接超时关闭吗？为什么？
> 15. PreparedStatement 的 4 条优势？为什么 `IN (?)` + `setString(1,"'a','b'")` 查不出结果？占位符索引从几开始？
> 16. 驱动不支持预编译时，`prepareStatement(sql)` 什么时候才把 SQL 发给数据库？
> 17. 批量 SELECT 的四种方案？方案二的致命缺点（参数个数不定会怎样）？
> 18. 分批处理推荐的四个批量大小常量是多少？为什么用素数？75 个参数的完整分批过程与总往返次数？
> 19. 类加载器三机制的定义？三种默认加载器各自加载什么、由什么类实现？`String.class.getClassLoader()` 返回什么？
> 20. 委托机制加载 `Abc.class` 的完整链路？可见性反向加载会抛什么异常？
> 21. `loadClass()` → `findClass()` → `defineClass()` 各自职责？`forName` 的两个重载？
> 22. JDBC 性能六贴士中，缓存能减少多少百分比调用？索引能提速多少百分比？默认自动提交是开还是关？
> 23. 生产者消费者模式的 4 条好处？示例用什么队列、生产/消费各调用什么方法、生产者循环几次？
> 24. 枚举单例相比传统单例的两个优势？传统单例序列化后为何不再是单例、怎么补救？
> 25. 避免 NPE 的 9 条技巧？`String.valueOf(null)` 返回什么？`Collections` 提供哪三个空集合常量？
> 26. 不可变类的 6 个步骤？为什么 getter 要返回 clone？
> 27. Builder 创建不可变类的 6 个设计要点？为什么 `setProperties` 里要先 `clone`？
> 28. `TimeUnit` 提供哪 6 个时间单位枚举？`TimeUnit.SECONDS.toMillis(44)` 是多少？`TimeUnit.sleep()` 抛什么异常？
> 29. Observer 泛型绑定的两步演进？只做第一步时会抛什么异常？相互递归绑定的签名长什么样？
> 30. `MappedByteBuffer` 为什么要分块？单块上限是多少？示例映射多大、每块多大？测试用多少线程、CPU 占用从多少降到多少？
> 31. `BufferedInputStream` 默认缓冲多大、`GZIPInputStream` 默认多大？建议调到多少？为什么不要 125000 而要 131072？
> 32. 为什么不该用 `BufferedInputStream` 包 `GZIPInputStream`？正确写法？
> 33. 标准 `BufferedInputStream.available()` 的实现有什么性能问题？改进版怎么写？Java 6/7 下每 512 字节调用一次的两个耗时分别是多少？
> 34. NIO `transferTo` 相比流复制的 CPU 占用对比（4% vs 8-9%）？为什么？
> 35. `CompletableFuture` 重构的三步？`failAfter` 的实现与调度器配置？`exceptionally` 与 `thenAccept` 的**顺序**陷阱是什么？

## 相关笔记

- [[JDBC]]
- **JDBC超时**
- **PreparedStatement**
- **数据库连接池**
- **类加载器**
- **双亲委派**
- **BlockingQueue**
- **生产者消费者**
- [[单例模式]]
- **不可变类**
- **Builder模式**
- **NullPointerException**
- **空对象模式**
- **TimeUnit**
- **CompletableFuture**
- [[观察者模式]]
- **泛型**
- **MappedByteBuffer**
- **BufferedInputStream**
- **GZIPInputStream**
- **BitSet**
- [[importNew]]
- [[importNew2]]
- [[Java QA]]
