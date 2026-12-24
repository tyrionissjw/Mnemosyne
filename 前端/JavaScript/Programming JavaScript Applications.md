---
title: "Programming JavaScript Applications"
source: "9faadf0bcf676a3d.txt"
author: "Eric Elliott"
tags:
  - 前端/JavaScript
  - JavaScript/函数
  - JavaScript/对象与原型
  - JavaScript/模块化
  - JavaScript/架构
  - Node.js
  - 复习笔记
date: 2026-09-25
type: review-note
pages: 253
status: 已完成精读
rating: 核心必复习
source_chars: 440100
---

# Programming JavaScript Applications

> [!abstract] 全书主线（O'Reilly 2014，Eric Elliott）
> 这本书**不教 JavaScript 语法**，教的是「**如何把 JavaScript 应用搭起来并能长期维护**」。
> 全书的骨架是一条从语言特性走向工程架构的上坡路：
> **[[JavaScript]] 为什么赢了（第 1 章）→ 函数（第 2 章）→ 对象与原型（第 3 章）→ **模块化**（第 4 章）→ 关注点分离 / [[MVC]]（第 5 章）→ 访问控制（第 6 章）→ 日志（第 7 章）→ RESTful API（第 8 章）→ 特性开关（第 9 章）→ 国际化（第 10 章）**。
> 三条贯穿始终的暗线：**① 一切用测试驱动**（全书代码都是 `test()/ok()/equal()` 断言）；**② 拒绝经典继承、拥抱 **原型继承** + **闭包** + 组合**；**③ 模块要小而专、接口要显式**。
> 一句话复习锚点：**「写少的、纯的、可测的、可组合的函数；用原型而非类；用模块隔离关注点。」**

> [!tip] 页码约定
> 笔记中的 `（pNN）` 取自语料里的 `<<<PAGE n>>>` 标记（PDF 页码）。
> 换算公式：**书页 ≈ PDF 页 − 14**（例如 PDF p23 = 书 p9，即第 2 章起始页）。查纸质书时请用书页。

---

## 目录概览（TOC 复盘）

| 章 | 标题 | 书页 | 核心交付物 |
|---|---|---|---|
| — | Preface | vii | 定位：给有 1-2 年 JS 经验的人；全书贯穿 TDD |
| 1 | The JavaScript Revolution | 1 | JS 的六大优势 + 现代 JS 应用的 Anatomy（基础设施分层） |
| 2 | Functions | 9 | **闭包**、lambda、IIFE、`this`/`call`/`apply`/`bind`、**函数式编程**、**Promise** |
| 3 | Objects | 47 | 经典继承已过时；**原型继承**、委托原型、clone、flyweight、工厂、stamp |
| 4 | Modules | 71 | **模块化** 原则、接口、模块模式、AMD、插件、Node 模块、npm、ES6 modules、Browserify |
| 5 | Separation of Concerns | 99 | **事件驱动**、模块管理、[[MVC]]/MV*、DOM 呈现、Node + Express |
| 6 | Access Control | 137 | 密码、凭证、多因子、联邦认证、授权、[[OAuth]] 2.0 |
| 7 | Logging | 151 | 调试/运维/安全/审计/业务分析、日志清单、告警、埋点 |
| 8 | Building RESTful APIs | 171 | 可用、聚焦、一致、自描述（HATEOAS / affordances）、响应式 API、性能优化 |
| 9 | Feature Toggle | 193 | 特性的组织、生命周期、灰度发布 |
| 10 | Internationalization | 203 | i18n（TOC 中**未列任何子节**，仅 Conclusion） |
| A | JavaScript Style Guide | 207 | 风格与单元测试参考 |
| — | Index | 229 | — |

> [!note] TOC 观察（原文事实，非推断）
> - 第 10 章在目录里**只有 Conclusion 一个条目**，是全书中唯一没有子节的正文章 —— 复习时别指望它能撑起大篇幅。
> - 第 2 章是全书**子节最多**的一章（13 个二级子节），是真正的语言功底章。
> - 附录 A「JavaScript Style Guide」被正文两次引用（第 2 章"Code Quality on page 209"、前言"For a reference on unit tests and code style, see Appendix A"）。

---

## Preface 前言（p9）

> [!abstract] 前言主线
> 这本书**不是语法书**，是「**抗熵**」书：应用变大后代码会变得 rigid（僵化）与 fragile（脆弱），一个小改动就要漫长重构；本书的模式让代码**保持 flexible 与 resilient**，**改动一处不会负面影响另一处**。

| 定位 | 原文要点 |
|---|---|
| 写作动机 | 讲 web 技术的书很多，但**能推荐给「想从零构建完整 JavaScript 应用」的人的 JS 书极少**；而几乎每个新创公司都需要懂 JS 应用开发的员工 |
| 读者前提 | **至少 1-2 年高频 JS 经验**；想学 **闭包** closures、**函数式编程** functional programming、**原型继承** prototypal inheritance；想学 **[[TDD]]** |
| 覆盖重心 | **以客户端架构为主**，兼及服务端（基础 RESTful API、**Node.js**） |
| 架构趋势 | 大量应用逻辑被推到客户端 —— **模板渲染**、**与厂商服务通信**这两件过去由服务端做的活，现在常在浏览器里做 |
| 服务端残余角色（4 项） | ① 服务静态内容与**动态加载的模块** ② 数据持久化 ③ **行为日志** action logging ④ 对接第三方 API |

**全书覆盖清单（原文 7 条，复习时当作 checklist）**:

1. JavaScript features and best practices for application developers
2. Code organization, modularity, and reuse
3. Separation of concerns on the client side ([[MVC]], etc.)
4. Communicating with servers and APIs
5. Designing and programming RESTful APIs with Node.js
6. Building, testing, collaboration, deployment, and scaling
7. Expanding reach via internationalization

> [!tip] 不适合谁 / 补救书单（原文明确列出）
> 本书**不是为初学者写的**。需要澄清时查：
> - *JavaScript: The Good Parts* — Douglas Crockford（O'Reilly, 2008）
> - *JavaScript: The Definitive Guide* — David Flannagan（O'Reilly, 2011）
> - *Design Patterns: Elements of Reusable Object-Oriented Software*（**GoF 四人组**）— Gamma / Helm / Johnson / Vlissides（Addison-Wesley, 1994）
> - **Wikipedia 是相当好的设计模式参考**（原文原话）
>
> 若这是你**第一次接触 JS**：先读 *Eloquent JavaScript* — Marijn Haverbeke（No Starch Press, 2011），**再接上 The Good Parts**。

> [!warning] 一处极易读错的指代词（标注）
> 原文："Be sure to follow that up with JavaScript: The Good Parts, and pay special attention to **Appendix A** so that you can learn from the mistakes made by more experienced JavaScript developers."
> 这里的 **Appendix A 指的是《The Good Parts》的附录 A**（即著名的 "Awful Parts"），**不是本书的附录 A**（本书附录 A 是 JavaScript Style Guide）。别复习错了。

### Unit Testing（p11）

> [!note] 核心态度（原文：难以言其重要）
> - "It's difficult to overstate the importance of unit testing." —— 全书代码**通篇使用单元测试**。
> - **先写测试**的三重收益：① 更好理解**问题域** problem domain ② 被迫想清楚**解决方案的设计**与**你为它创建的接口** ③ **为单元测试而设计会强制代码保持解耦**。
> - 写**可测、解耦**代码的纪律，"will serve you well your entire career"。
> - 单元测试与代码风格的参考见 **Appendix A（p207）**。

### Conventions Used in This Book（p11）

| 排版 | 含义 |
|---|---|
| *Italic* | 新术语、URL、email 地址、文件名、文件扩展名 |
| `Constant width` | 程序清单；以及段落中的程序元素（变量/函数名、数据库、数据类型、环境变量、语句、关键字） |
| **`Constant width bold`** | 应由用户**逐字输入**的命令或其他文本 |
| *`Constant width italic`* | 应由**用户提供的值**或**由上下文确定的值**替换 |

- 另有两类图标：**tip 图标**（提示/建议/一般性说明）与 **warning 图标**（警告/告诫）。
- > [!info] 语料限制（如实标注）
  > 语料为纯文本抽取，**这两个图标本身未保留**，仅保留了 "This icon signifies a tip..." / "This icon indicates a warning or caution." 的说明文字。因此书中所有的 tip/warning 旁注在语料中**退化为普通段落**，本笔记里我用 `> [!tip]` / `> [!warning]` callout 显式还原。

### Safari Books Online / How to Contact Us（p12）

| 项 | 值 |
|---|---|
| Safari Books Online | 按需数字图书馆，可搜索 **7 500+** 技术/创意参考书与视频 |
| 本书勘误与示例页 | `http://bit.ly/programming-jsa` |
| 技术问题邮箱 | `bookquestions@oreilly.com` |
| 出版社地址 | O'Reilly Media, Inc., 1005 Gravenstein Highway North, Sebastopol, CA 95472 |

### Thanks（p13）

- 致谢 **@JS_Cheerleader**；致谢 **Brendan Eich**（"for his tireless work to drive JavaScript and the web forward"）。
- O'Reilly 团队：**Simon St. Laurent**（第一时间认可本书价值）、**Brian McDonald**（反馈让本书好得多）、**Meghan Blanchette**（保持势头）。
- 技术审校（7 人）：**César Andreu、James Halliday (Substack)、Hugh Jackson、Ramsey Lawson、Shelley Powers、Kyle Simpson、Kevin Western**。

> [!info] 推断（非原文，标注）
> 审校名单里的 **James Halliday（Substack）** 是 **Browserify** 的作者 —— 这大概解释了第 4 章为何把 **Browserify** 作为客户端构建方案来讲。此为**我的推断**，原书未明说。

---

## 第 1 章 The JavaScript Revolution（p15）

> [!abstract] 本章主线
> 回答两件事：**JS 凭什么赢**（六大优势）与**一个现代 JS 应用长什么样**（七层基础设施栈 + JSON + NoSQL + REST）。
> 复习锚点：**Atwood's Law** —— "Any application that can be written in JavaScript, will eventually be written in JavaScript."

**开篇论点（原文原话，建议默写）**:

- "JavaScript is arguably the **most important programming language on earth**."
- 曾被当作 toy → 现在是**史上部署最广泛的编程语言**；**只需要一个浏览器和一个文本编辑器**就能跑。

**扩散路径（四条）**:

| 方向 | 事实 |
|---|---|
| 操作系统呈现层 | **Windows 8、Firefox OS、Gnome、Chrome OS** 都采用开放 web 标准作为**原生应用**的 presentation layer |
| 移动端 | iPhone / Android 支持 **web views**，可在原生应用中嵌入 JS 与 HTML5 |
| 硬件 | **Arduino、Tessel、Espruino、NodeBots** → JS 可能成为**嵌入式系统与机器人**的通用语言 |
| 入门门槛 | C 系语法（C++/Java/C#/PHP）熟悉度带来流行；**"No other language can boast a barrier to entry as low as JavaScript's."** |

**关键历史断点（必背时间线）**:

| 时间 | 事件 | 意义 |
|---|---|---|
| 很长一段时间 | **JS 无法保存数据**，持久化必须**提交表单到 web 服务器并等页面刷新** | 阻碍响应式动态 web 应用 |
| **2000** | Microsoft 开始在 **Internet Explorer** 中搭载 **Ajax** 技术；不久其他浏览器加入 `XMLHttpRequest` | 转折点 |
| **2004** | Google 发布 **Gmail** | 表面卖点是"近乎无限的邮箱存储"，真正的革命是**没有页面刷新** —— 底层用 Ajax 做出**单页、快速、响应式**的应用，**永久改变了 web 应用的设计方式** |

- 此后涌现：完整云端办公套件（**Zoho.com**）、社交 API（**Facebook JavaScript SDK**）、图形密集型视频游戏。
- **Atwood's Law**："Any application that can be written in JavaScript, will eventually be written in JavaScript."

### Advantages of JavaScript（p16）

> [!tip] 本节定位
> 六个小节 = 六条"JS 为什么适合统治客户端"的论据。**Performance / Objects / Syntax / First-Class Functions / Events / Reusability**，最后用 **The Net Result** 收尾。

#### Performance（p16）

| 要点 | 说明 |
|---|---|
| **JIT 编译** | 现代浏览器中大多数 JS 被**编译、高度优化、像原生代码一样执行** → 运行时性能**接近 C/C++ 写的软件** |
| 残余开销 | **垃圾回收（garbage collection）** 与 **动态绑定（dynamic binding）** |
| 何时该在意 | "the difference is generally **not worth sweating over until you've optimized everything else**" —— 先把别的都优化完再纠结 |
| **Node.js** | 高性能、**事件驱动**的服务器端 JS 环境，构建在 Google 高度优化的 **V8** 引擎之上；JS 应用**事件驱动 + 非阻塞**，通常**足以弥补**与更静态语言在执行速度上的差距 |

#### Objects（p16）

- JSON（JavaScript Object Notation）在几乎所有现代 web 应用中同时用于**通信与数据持久化**，而它是**JS 优秀的对象字面量表示法的子集**。
- JS 使用**原型继承 模型**：**没有类，只有对象原型**；新对象通过**原型链**自动继承父对象的方法与属性。
- **可以随时修改一个对象的 prototype** → 非常灵活、动态的语言。

> [!note] 关键论断（原文，反直觉）
> "Prototypal OO is so much more flexible than classical inheritance that it's possible to **mimic Java's class-based OO and inheritance models in JavaScript virtually feature for feature, and in most cases, with less code**. **The reverse is not true.**"
> → 原型 OO **可以逐特性地**模拟类式 OO，**而且多数情况下代码更少**；反过来做不到。
>
> **反共识澄清**：与普遍看法相反，JS **支持** **封装、多态、多重继承、组合**（详见第 3 章，p47）。

#### Syntax（p17）

- C 系语法带来熟悉度 —— "though it's important to understand that JavaScript **behaves very differently from all of these under the hood**"（底层行为完全不同）。
- 对象字面量语法**简单、灵活、简洁** → 被改造为客户端/服务器通信的主导标准 **JSON**，**比它取代的 XML 更紧凑、更灵活**。

#### First-Class Functions（p17）

- JS 中对象**不是事后附加的**；**几乎所有东西都是对象，包括函数**。
- 因此函数**可以用在任何能用变量的地方，包括函数调用的实参**。
- 两个典型用途：① 为**异步**操作定义**匿名回调函数** ② 创建**高阶函数**（接受函数作参数、返回函数、或两者兼具）。
- 高阶函数在函数式风格中用于**抽象掉重复出现的编码模式**（迭代循环、仅消费的变量/数据不同的指令集）。
- 好的函数式例子：`.map()`、`.reduce()`、`.forEach()`。
- **Underscore.js** 包含许多有用的函数式工具 —— "For simplicity, we'll be making use of Underscore.js in this book."

#### Events（p17）

- 浏览器内**一切都运行在事件循环（event loop）中**。
- JS 程序员很快学会**用事件处理器思考** → 有经验的 JS 开发者写出的代码**组织良好且高效**。
- **在其他语言中会阻塞处理的操作，在 JS 中并发发生**。
- "If you click something, you want something to happen instantly." —— 这种"急切"推动了 UI 设计的进步，例如 **Google Instant** 与 **The Wilderness Downtown**（Chris Milk 的交互式短片，配 Arcade Fire 的歌曲 "We Used To Wait"，**完全用最新的开放 web 技术构建**）。
- 这类功能由 [[Ajax]] 调用驱动 —— **在后台干活，不拖慢 UI**。

#### Reusability（p18）

- JS 代码因**无处不在**（ubiquity）而成为**最可移植、最可复用**的代码。
- "What other language lets you write the same code that runs natively on **both the client and the server**?"（参见 p125 "Getting Started with Node and Express"）
- JS **可模块化、可封装**；**六个从未沟通过的团队写的脚本在同一页面上和谐共存**是常见现象。

#### The Net Result（p18）

- JS 开发者处于可能是**计算史上最大一场革命的中心：实时 web（realtime web）的黎明**。
- 消息在网络上来回传递，**有时每次击键、每次鼠标移动**都在传。
- 我们在写**让桌面应用 UI 相形见绌**的应用。
- "Modern JavaScript applications are the most responsive, most socially engaging applications ever written—and if you don't know JavaScript yet, **you're missing the boat**."

### Anatomy of a Typical Modern JavaScript App（p18）

> [!tip] 本节定位
> 所有应用各不相同，但**共享一些共同的关注点**：hosting infrastructure、resource management、presentation、UI behaviors。本节讲这些元素**通常住在哪里**、以及它们**用什么机制互相通信**。

#### Infrastructure（p18）

**七层栈（由后往前 back to front，原文顺序）**:

1. A **data store**
2. A **VPN or firewall**（保护 data store 免受未授权访问）
3. A **black box JSON RESTful Web Service Layer**
4. Various **third-party APIs**
5. An **app server / CMS**（路由请求、向客户端交付页面）
6. A **static CDN**（缓存文件：images、JavaScript、CSS、**客户端模板**）
7. The **client (browser)**

> [!info] 建议复习原书图表：第 19 页 - 图 1-1 Infrastructure
> 这张图的核心结论：**分层是"后→前"的单向依赖栈**，且中间那层被**明确画成 black box（黑盒）** —— 客户端只依赖**接口契约**，不依赖实现。
> 这个"黑盒"定位是全书后半部分（第 5 章关注点分离、第 8 章 RESTful API）的物理基础：**只要契约不变，三层以后怎么换都不影响前端**。

#### JSON: Data Storage and Communication（p19）

- **JSON** 是 **Douglas Crockford** 制定的开放标准，规定**原生 JS 对象字面量语法的一个子集**，用于**数据表示、通信、存储**。
- 在 JSON 规范之前，多数客户端-服务器通信用**冗长得多（much more verbose）**的 XML 片段传递。

**示例：一组书的集合（原样保留）**:

```json
[
    {
        "title" : "JavaScript: The Good Parts",
        "author" : "Douglas Crockford",
        "ISBN" : "0596517742"
    },
    {
        "title" : "JavaScript Patterns",
        "author" : "Stoyan Stefanov",
        "ISBN" : "0596806752"
    }
]
```

**与 JS 对象字面量语法的三个重要差异（必背）**:

| # | 差异 |
|---|---|
| 1 | **所有属性名与字符串值必须用双引号包围**；其他值可以字面形式出现 |
| 2 | **JSON 记录不能包含循环引用**（circular references） |
| 3 | **JSON 不能包含函数** |

#### NoSQL Data Stores（p20）

| 对比维度 | RDBMS | NoSQL |
|---|---|---|
| 存储单位 | **离散数据点存在表中** | **整条记录存在文档或文档片段中** |
| 输出方式 | 用 **表查找（table lookups）**响应 SQL 查询来分组数据 | 不借助基于表的结构化存储 |
| 常见格式 | — | **面向文档**的数据存 **XML**；**面向对象**的数据存 **JSON** |
| 适配性 | — | **JSON 型特别适合 web 应用开发**，因为 JSON 就是你在 JS 里原生通信用的格式 |

- 流行的 JSON 型 NoSQL 数据存储：**MongoDB、CouchDB**。
- > [!warning] 别被趋势带偏（原文态度）
  > "Despite the recent popularity of NoSQL, **it is still common to find modern JavaScript applications backed by MySQL and similar RDBMSs**."
  > 且原文预测未来**很多应用会同时使用两者**。

#### RESTful JSON Web Services（p20）

**REST = Representational State Transfer**，是一种**客户端-服务器通信架构**，其本质是在**数据资源**与**用户界面**（或其他数据消费方，如数据分析工具与聚合器）之间**创建关注点分离**。

| 职责方 | 做什么 | 不做什么 |
|---|---|---|
| **Server** | 管理**数据资源**（如用户记录） | **不实现用户界面（look and feel）** |
| **Client** | 自由实现 UI（或干脆不实现），方式语言不限 | — |
| **REST 架构本身** | **只处理客户端与服务器之间的应用状态维护** | **不涉及 UI 如何实现** |

**HTTP 动词 → 动作映射（必背）**:

| 动作 | HTTP 动词 |
|---|---|
| Create a new entry in the resource collection | **POST** |
| Retrieve a resource representation | **GET** |
| Update (**replace**) the resource | **PUT** |
| Delete a resource | **DELETE** |

> 与 **CRUD**（create, retrieve, update, delete）对应 —— 但记住：**在 REST 映射里，update 真的是 replace（整体替换）**。

**REST 状态转移六步（原文编号，p21-22）**:

1. 客户端向**资源 URI** 发 HTTP GET 请求数据；服务器上**每个资源有唯一 URI**。
2. 服务器取数据（通常从数据库或缓存），**打包成便于客户端使用的表示（representation）**。
3. 数据以**文档**形式返回。通常是**含 JSON 编码对象的文本字符串**；但 **REST 对如何打包数据持不可知态度（agnostic）** —— XML 型 REST 服务同样常见。**多数新服务默认 JSON，很多同时支持 XML 和 JSON**。
4. 客户端**操作该数据表示**。
5. 客户端用 **PUT** 调用**同一个 endpoint URI**，回送被操作过的数据。
6. 服务器上的资源数据**被 PUT 请求中的数据替换**。

> [!info] 建议复习原书图表：第 21 页 - 图 1-2 REST sequence
> 核心结论：REST 是一次 **「取表示 → 客户端改副本 → PUT 整体替换」** 的状态往返，**服务端不持有客户端的 UI 会话状态**，状态由客户端持有并回传 —— 这正是它叫 Representational **State** Transfer 的原因。

**PUT vs POST 判定规则（高频易错）**:

| 条件 | 用什么 | 说明 |
|---|---|---|
| 客户端**能自己生成安全的 ID** | **PUT** | — |
| 否则 | **POST** | 总是在**集合（collection）**上发 POST 来创建新资源；**服务器生成 ID 并返回给客户端** |

```text
POST /users/          → 服务器生成唯一 ID
                      → 之后可用 /users/userid 访问该新资源
                      → 服务器返回「带自有唯一 URI 的」新用户表示
PUT  /users/userid    → 改 displayName（PUT 更新后的完整用户记录）
```

> [!warning] 三条易错红线
> 1. **不要用 POST 修改已存在的资源** —— POST 只能**给它添加子资源（children）**。
> 2. **PUT 是完整替换**："this will **completely replace** the user record, so make sure that the representation you PUT contains **everything you want it to contain**."
> 3. 本书出版于 2014 年，**通篇未提 PATCH** —— 局部更新语义在当时不在本书讨论范围，复习时不要拿今天的 PATCH 习惯去套。

---

## 第 2 章 Functions（p23）

> [!abstract] 本章主线
> "Functions are the building blocks of applications." 本章是全书**子节最多**的一章（13 个二级子节）：
> **副作用 → 函数定义 → 命名函数表达式 → lambda → IIFE → 方法上下文 → 函数作用域 → 提升 → 闭包 → 方法设计 → 命名参数 → 函数多态 → 泛型与集合多态 → 方法链与流式 API → 函数式编程 → 纯函数 → 偏应用与柯里化 → 异步操作（回调 / **Promise**）**。
> 一句话锚点：**本章的所有技巧最终都服务于第 3 章的对象与第 4 章的 **模块化** —— 因为模块就是"用 IIFE + 闭包 + 原型组织起来的一组函数"。**

**四条函数编写准则（开篇，必背）**:

| 缩写 | 全称 | 原文要点 |
|---|---|---|
| **DRY** | Don't Repeat Yourself | 一旦某个模式在代码中重复出现，就写成 function / object / module 封装它。三重收益：① 便于复用 ② **把该功能隔离到代码库的单一位置**，日后发现问题**只改一处** ③ 强迫你**把模式从问题中隔离出来**，相关功能被归组 |
| **DOT** | Do One Thing | 每个函数**只做一件事，并把这一件事做到最好** → 更可复用、更易读、更易调试 |
| **KISS** | Keep It Simple Stupid | 程序员常被诱惑写出 clever 方案；但有时**太聪明** → 方案 cryptic。**"当一行代码被用于完成多于一个原子目标时"** 就容易出问题 |
| **Less Is More** | — | 函数应**尽可能短**：只够做它被造出来要做的那件事，不多一点。多数情况下**只要几行（a handful of lines）**；长了就考虑把**子任务和数据**拆到独立的函数与对象里 |

### Minimize Side Effects（p24）

**两类极其常见且容易避免的 bug**:

1. **语法错误**（syntax errors）—— 见 p209 "Code Quality"
2. **非预期副作用**（unintentional side effects）

- 定义：副作用发生在**多个函数依赖并操纵同一批变量或对象属性**时。
- 后果：**重构难度大增**，因为你的函数**对程序状态假设过多**。
- 原文一句话定性：**"Unintentional side effects are the bane of code reuse."**（是代码复用的祸根）

**反面教材：购物车（原样保留）**:

```javascript
test('Order WITH unintentional side effect.', function () {
  var cartProto = {
      items: [],
      addItem: function addItem(item) {
        this.items.push(item);
      }
    },
    createCart = function (items) {
      var cart = Object.create(cartProto);
      cart.items = items;
      return cart;
    },
    // Load cart with stored items.
    savedCart = createCart(["apple", "pear", "orange"]),
    session = {
      get: function get() {
        return this.cart;
      },
      // Grab the saved cart.
      cart: createCart(savedCart.items)
    };
  // addItem gets triggered by an event handler somewhere:
  session.cart.addItem('grapefruit');
  ok(session.cart.items.indexOf('grapefruit')
    !== -1, 'Passes: Session cart has grapefruit.');
  ok(savedCart.items.indexOf('grapefruit') === -1,
    'Fails: The stored cart is unchanged.');
});
```

| 项 | 内容 |
|---|---|
| **症状** | 用户在**本次会话**购物车里增删商品，却**毁掉了他想在以后使用的已保存购物车**设置 |
| **病灶** | `cart.items = items;` —— 此时 `cart.items` **是指向 prototype 的 `items` 属性的引用** |
| **修复（一行）** | `cart.items = Object.create(items);` → 新 cart 拥有自己的数据副本，改动不再破坏 `savedCart` |

**规避原则（原文结论）**:

1. 减少副作用最好的办法是**在函数里避免它们**；若函数操作外部变量，**返回副本而不是原对象**。
2. **纯函数（pure function）= 无副作用**：不以任何方式改变已有变量或程序状态，且**相同输入永远返回相同值**。
3. **REST 就是这个思路**：拿到数据资源的**副本（表示 representation）** → 操纵它 → 把副本发回服务器。
4. 有时性能考量让这条建议不切实际，"but it's helpful to consider the possibility of using pure functions"。

> [!note] 两个具体收益（值得背）
> - **收益 A（降低后期改造成本）**：几个月后要加数据校验 —— 若**只有一个函数负责写数据**，加校验轻而易举；若**数百个函数直接访问数据**，则极其困难。
> - **收益 B（简化状态管理）**：操纵数据的函数**不必操心程序状态、也不必为其他函数的副作用做账** → 它们的代码量少得多，**只需要知道怎么完成被设计要做的那一件事**。
> - **DOM 专属规则**：**只有专门用于 DOM 操作的方法才应该操作 DOM**，例如 **view 的 `.render()` 方法**或 **DOM plug-in**。

### Function Definition（p26）

> [!tip] 本节结构
> 三种定义方式逐个讲：**函数声明 → 函数表达式 → 方法字面量**，每种都列优缺点；最后一条红线：**禁用 `Function()` 构造函数**。

#### ① 函数声明（function declaration）（p26）

```javascript
function foo() {
  /* Warning: arguments.callee is deprecated.
     Use with caution. Used here strictly for
     illustration. */
  return arguments.callee;
}
foo(); //=> [Function: foo]
```

- **不能条件式声明函数**（详见 p22 "Hoisting"）：

```javascript
var score = 6;
if (score > 5) {
  function grade() {
    return 'pass';
  }
} else {
  function grade() {
    return 'fail';
  }
}
module('Pass or Fail');
test('Conditional function declaration.', function () {
  // Firefox: Pass
  // Chrome, Safari, IE, Opera: Fail
  equal(grade(), 'pass',
    'Grade should pass.');
});
```

> [!warning] 双重风险（必背）
> 1. **跨浏览器不一致**：Firefox 通过，**Chrome / Safari / IE / Opera 失败**。原文结论：**"It's best to avoid conditional function declarations entirely."**
> 2. **组织性缺陷**：函数声明容易让模块里长出**一大堆松散相关的函数**（"large piles of loosely related functions"），**没有任何提示**告诉你：什么放哪儿、公有还是私有、函数之间如何协作。

#### ② 函数表达式（function expression）（p27）

```javascript
var bar = function () {
    return arguments.callee;
};
bar(); //=> [Function] (Note: It's anonymous.)
```

| 维度 | 内容 |
|---|---|
| 机制 | 把一个函数体**赋给变量** `bar` |
| **优点** | 可以像给变量赋值一样赋函数；**可以可靠地按应用逻辑执行** —— 想做条件赋值，它会按预期工作 |
| **缺点** | **创建匿名函数**（除非显式提供名字） |

**匿名函数的真实代价 —— 12 层调用栈（原文直接贴出来了）**:

```text
(Anonymous function)
(Anonymous function)
(Anonymous function)
(Anonymous function)
(Anonymous function)
(Anonymous function)
(Anonymous function)
(Anonymous function)
(Anonymous function)
(Anonymous function)
(Anonymous function)
(Anonymous function)
```

> 原文定性："Obviously, this is not very helpful." —— 这是**为什么后面要讲命名函数表达式**的直接动机。

#### ③ 方法字面量（method literal）（p27）

```javascript
var baz = {
    f: function () {
        return arguments.callee;
    }
  };
baz.f(); // => [Function] (Note: Also anonymous.)
```

- 定义：**赋给对象字面量中某个属性的函数表达式**，有时被称为 method literal。**方法（method）就是挂在对象上的函数**。
- 它**同样是匿名函数**。
- **优点 1**：用对象字面量把相关函数分组非常容易 —— 例如一組控制灯泡状态的函数：

```javascript
var lightBulbAPI = {
    toggle: function () {},
    getState: function () {},
    off: function () {},
    on: function () {},
    blink: function () {}
  };
```

- **优点 2（易被忽略）**：**模块变大时更容易重新组织代码**。若智能家居模块因灯泡/TV/音乐/车库门的 API 而臃肿，只要它们是这样分组的，**拆成独立文件的独立模块就容易得多**。
- 原文理由："Code in context is easier to understand and maintain."

> [!warning] 红线（原文加框警示）
> **不要用 `Function()` 构造函数声明函数**。给它传字符串**等同于把字符串传给 `eval()`**，带来与 `eval()` 相同的缺陷与安全影响。
>
> > [!info] 原文笔误标注
> > 原文说这些缺陷 "discussed in **Chapter 2**"，但**该警示本身就位于第 2 章**（p28）。疑为编辑笔误（可能原指其他章节或其他小节）。**如实标注，不替它圆过去。**

### Named Function Expressions（p28）

```javascript
var lightbulbAPI = {
    toggle: function toggle() {},
    getState: function getState() {},
    off: function off() {},
    on: function on() {},
    blink: function blink() {}
  };
```

| 特性 | 说明 |
|---|---|
| 与匿名函数表达式的关系 | **在各方面都一样**，只多两点 |
| **多出来的第 1 点** | 有一个**可在函数内部使用的名字**（用于**递归**） |
| **多出来的第 2 点** | 该名字**会方便地出现在函数调用栈（call stack）里** → 直接解决上面 12 层 `(Anonymous function)` 的问题 |
| 可用位置 | **任何能用变量的地方**，不限于方法字面量 |
| **≠ 函数声明** | 不像函数声明，**你赋的名字只在函数内部可用**（详见 p22 "Function Scope"）。从外部必须通过**赋给它的那个变量**或**传入它的那个参数**访问 |

```javascript
test('Named function expressions.', function () {
  var a = function x () {
    ok(x, 'x() is usable inside the function.');
  };
  a();
  try {
    x(); // Error
  } catch (e) {
    ok(true, 'x() is undefined outside the function.');
  }
});
```

> [!warning] IE8 及更早版本的坑（原文明确）
> **IE8 及更早版本把「命名函数表达式」当作「函数声明」处理** → 必须小心**你选的名字不要与同一作用域内其他函数或变量重名**。
> - **IE9 已修复**；其他主流浏览器行为正确。
> - **规避办法**：**让函数表达式的名字与赋给它的变量名相同**，并且**把所有变量声明放在函数顶部** —— 这样就 rarely a problem。

**IE8 覆盖行为测试（原样保留，含注释）**:

```javascript
test('Function Scope', function () {
  var testDeclaration = false,
    foo;
  // This function gets erroneously overridden in IE8.
  function bar(arg1, bleed) {
    if (bleed) {
      ok(false, 
       'Declaration bar() should NOT be callable from'
       + ' inside the expression.');
    } else {
      ok(true, 
        'Declaration bar() should be called outside the'
        + ' expression.');
    }
    testDeclaration = true;
  }
  foo = function bar(declaration, recurse) {
    if (recurse) {
      ok(true,
        'Expression bar() should support scope safe'
        + ' recursion');
    } else if (declaration === true) {
      ok(true,
        'Expression bar() should be callable via foo()');
        bar(false, true);
    } else {
      // Fails in IE8 and older
      ok(false, 
      'Expression bar() should NOT be callable outside'
      + ' the expression');
    }
  };
  bar();
  foo(true);
    
  // Fails in IE8 and older
  ok(testDeclaration, 
    'The bar() declaration should NOT get overridden by'
    + ' the expression bar()');
});
```

> [!question] 自测
> 上例中，`bar()` 被调用时走的是**声明**；`foo(true)` 走的是**表达式**；表达式内部再调 `bar(false, true)` 是**作用域安全的递归**。在 IE8 里，声明会被表达式**错误覆盖** —— 这会导致哪两条 `ok()` 失败？
> （答：表达式内 `else` 分支那条 `ok(false, ...)` 与最后那条 `ok(testDeclaration, ...)`。）

### Lambdas（p30）

- **定义**：**lambda 就是一个被当作数据使用的函数**。可以像任何其他表达式一样使用：作为另一个函数的参数、函数的返回值、或任何你可能用字面量值的地方。

```javascript
var sum = function sum() {
  var result = 0;
  [5, 5, 5].forEach(function addTo(number) { result += number; });
  return result;
};
test('Lambdas.', function () {
  equal(sum(), 15,
    'result should be 15.');
});
```

- 传给 `.forEach()` 的 `.addTo()` **就是 lambda**；`.forEach()` 对数组中每个数字调用 `.addTo()`。
- `.addTo()` 能访问外层函数作用域的 **闭包** 中的 `result` 变量（详见 p25 "Closures"）。
- `.forEach()` 是 **ECMAScript 5** 规范加入 JS 的**若干函数式枚举器（functional enumerators）之一**（详见 p36 "Functional Programming"）。

**JS 中 lambda 的六种常见用途（原文编号清单）**:

| # | 用途 |
|---|---|
| 1 | 对传入的其他参数执行操作（如上例） |
| 2 | **为 **DOM** 交互附加事件处理器** |
| 3 | 传入**回调函数**，在当前函数完成时执行 |
| 4 | **用额外功能包装已有函数**（常用于实现**横切关注点 cross-cutting concerns**，如 **日志**）→ 这种给另一个函数增加功能的函数叫 **function decorator（函数装饰器）** |
| 5 | 接受一个需要多参数的函数，**返回一个需要更少参数的函数**（把一个或多个参数固定为特定值）→ 见 p40 "Partial Application and Currying" |
| 6 | **从函数中返回函数**（如：接受一个参数，返回一个已把该参数应用进预定计算的**柯里化函数**） |

**五个易混概念的辨析表（本章最高频考点）**:

| 概念 | 定义（原文） | 边界 |
|---|---|---|
| **lambda** | **被当作值使用的函数**（赋给变量、或在函数之间传递） | 判定口诀：**"If a function is used as an argument or return value, it's a lambda."** |
| **匿名函数** | 没有名字的函数 | 只是 lambda 的**语法糖**（syntactical sugar），为的是少写字、好用。**有无名字不影响它是不是 lambda** —— 别被某些语言用 `lambda` 关键字或特殊字符表示 lambda 所误导 |
| **闭包 closure** | **当一个函数引用了包含在函数作用域之外的数据时**产生 | **"Not all lambdas are closures, and not all closures are lambdas."** 有些语言支持 lambda 但**不支持**闭包 |
| **一等函数 first-class** | 可以用在任何能用值的地方的函数 | JS 中**所有函数都是一等的** → 可能创建一个**是一等函数但不是 lambda** 的函数（能当数据传，但没真的利用这个能力） |
| **高阶函数 higher-order function** | **消费或返回函数作为数据**的函数 | lambda 被传给 / 返回自高阶函数；一个函数**可能同时是 lambda 和高阶函数**，但**并非所有高阶函数都是 lambda** |

> [!note] 记忆锚点（三者正交，别混用）
> - **lambda** = **当作值用**（看得见的行为）
> - **closure** = **引用了外部作用域的数据**（看不见的绑定）
> - **高阶函数** = **吃函数或吐函数**
>
> 另外原文特别提醒：**"It is common to confuse the words 'closure' and 'lambda' as synonyms. That is not accurate."**

### Immediately Invoked Function Expressions（p32）

- 机制：可以在**定义函数的同时立刻调用**它。
- 命名考据（有意思，值得记）：流行叫法 **"self-invoked anonymous function"** **不准确** —— 它**错误地暗示该函数是递归的**。**Ben Alman** 在博客上提出更好的名字：**Immediately Invoked Function Expression（IIFE，读作 "iffy"）**。原文："The name is a lot more fun to say in the abbreviated form, and clearly describes what it is."
- **典型用途**：**创建新作用域以封装模块**。**jQuery 用 IIFE 把自己的变量与全局作用域隔离**。

**IIFE 之前：逐个给 prototype 赋值（大量重复）**:

```javascript
var Lightbulb = function () {
    this.isOn = false;
  },
  lightbulb = new Lightbulb();
Lightbulb.prototype.toggle = function () {
  this.isOn = !this.isOn;
  return this.isOn;
};
Lightbulb.prototype.getState = function getState() {
  // Implementation...
};
Lightbulb.prototype.off = function off() {
  // Implementation...
};
Lightbulb.prototype.on = function on() {
  // Implementation...
};
Lightbulb.prototype.blink = function blink() {
  // Implementation...
};
test('Prototypes without IIFE.', function () {
  equal(lightbulb.toggle(), true, 'Lightbulb turns on.');
  equal(lightbulb.toggle(), false, 'Lightbulb turns off.');
});
```

- 缺点：**每定义一个属性都要显式写一次 `lightbulb.prototype`** → 大量重复。

**IIFE 版：封装作用域，可赋给普通变量，还能把状态藏进函数 闭包**:

```javascript
(function () {
  var isOn = false,
    toggle = function toggle() {
      isOn = !isOn;
      return isOn;
    },
    getState = function getState() {
      // Implementation...
    },
    off = function off() {
      // Implementation...
    },
    on = function on() {
      // Implementation...
    },
    blink = function blink() {
      // Implementation...
    },
    lightbulb = {
      toggle: toggle,
      getState: getState,
      off: off,
      on: on,
      blink: blink
    };
  test('Prototypes with IIFE.', function () {
    equal(lightbulb.toggle(), true,
      'Lightbulb turns on.');
    equal(lightbulb.toggle(), false,
      'Lightbulb turns off.');
  });
}());
```

> [!note] 对比结论
> | | prototype 逐个赋值 | IIFE |
> |---|---|---|
> | 前缀重复 | 每处都要写 `Lightbulb.prototype.` | 无 |
> | 状态存放 | 挂在 `this` 上（外露） | **藏在闭包里的局部变量**（`isOn` 外部不可见） |
> | 出口 | 实例本身 | **显式返回一个对象字面量作为公开 API** |
>
> 这正是第 4 章「模块模式」的雏形：**IIFE + 闭包私有状态 + 返回公开接口**。

### Method Context（p34）

- 调用方式：在**函数引用末尾追加圆括号**。
- 本节示例用了一个"略微改造过的" `highPass()`：

```javascript
function highPass(number, cutoff) {
    cutoff = cutoff || this.cutoff;
    return (number >= cutoff);
}
var filter1 = {
    highPass: highPass,
    cutoff: 5
  },
  filter2 = {
    // No highPass here!
    cutoff: 3
  };
```

| 参数 | 性质 | 行为 |
|---|---|---|
| `number` | 必填 | 待测试的数字 |
| `cutoff` | 可选 | 若**未提供**，函数**假定自己正被当作某个有效 filter 对象的方法调用**，转而使用该对象的 `cutoff` 属性（`cutoff = cutoff \|\| this.cutoff;`） |

**普通调用**:

```javascript
test('Invoking a function.', function () {
  var result = highPass(6, 5);
  equal(result, true,
    '6 > 5 should be true.');
});
```

> [!warning] 易错点：裸调用时 `this` 指向全局
> **除非使用方法调用（点号或方括号记法），`this` 通常指向全局对象**；对 `this` 的属性赋值会**污染全局命名空间**。
> 对策：若你预期函数**可能被单独调用**，**先确保有合法对象再在函数里使用 `this`**。

**方法调用**：`object.methodName()`（点号记法）或 `object['methodName']()`（方括号记法）：

```javascript
test('Invoking a method.', function () {
  var result1 = filter1.highPass(3),
    result2 = highPass.call(filter2, 3),
    result3 = filter1.highPass(6);
  equal(result1, false,
    '3 >= filter1.cutoff should be false.');
  equal(result2, true,
    '3 >= filter2.cutoff should be true.');
  equal(result3, true,
    '6 >= filter1.cutoff should be true.');
});
```

| 调用 | 上下文 `this` | 结果 | 原因 |
|---|---|---|---|
| `filter1.highPass(3)` | `filter1` | `false` | `3 < filter1.cutoff(5)` |
| `highPass.call(filter2, 3)` | `filter2` | `true` | `3 >= filter2.cutoff(3)`；**`filter2` 里根本没有 `highPass` 方法**，靠 `.call()` 委托 |
| `filter1.highPass(6)` | `filter1` | `true` | `6 >= 5` |

**`.call()` / `.apply()`**（继承自 `Function.prototype`）：

```javascript
someMethod.call(context, argument1, argument2, ...);
someMethod.apply(context, someArray);
```

- `.call()` 让你**在任何对象上调用任何方法或函数** —— 即**把方法内部的 `this` 设为你选择的对象**。
- `context` = 你希望 `this` 指向的对象。
- **若要传参数数组，用 `.apply()`**。

#### Function.prototype.bind()（p35）

| 项 | 内容 |
|---|---|
| **要解决的问题** | `.call()` / `.apply()` **非永久性地**绑定上下文 → ① 每次调用都得记得用 ② **上下文对象必须在作用域内可访问** —— "particularly in event handlers"（事件处理器里尤其难） |
| **机制** | **永久**把目标函数内部 `this` 的值设为传入的上下文对象 |
| **历史** | 最早由 **Prototype** 库推广 → 被许多库采用 → **在 ECMAScript 5 中被标准化** |
| **兼容性** | 老浏览器需 **shim**，或用众多库实现之一 |

**典型用例 —— 事件处理器（原样保留，含原文瑕疵）**:

```javascript
var lightbulb = {
    toggle: function toggle() {
      this.isOn = !this.isOn;
      return this.isOn;
    },
    isOn: false
  },
  toggle = lightbulb.toggle,
  lightswitch = document.getElementById('lightswitch');
lightswitch = document.getElementById('lightswitch');
lightswitch.addEventListener('click',
  lightbulb.toggle, false);
```

> [!warning] 原文疑误（显式标注，不替它圆过去）
> 1. `lightswitch = document.getElementById('lightswitch');` **连续写了两遍**（重复赋值同一表达式），属明显编辑疏漏。
> 2. 变量 `toggle = lightbulb.toggle` 声明后**在此片段中未被使用**。
> 3. 本小节标题是 `.bind()`，但**语料在本段（p36）截断处尚未出现 `.bind()` 的实际调用** —— 上面的 `addEventListener('click', lightbulb.toggle, false)` 恰恰是**未绑定**的写法（`this` 会指向 `#lightswitch` 元素而非 `lightbulb`）。**`.bind()` 的正确用法在其后（p37 起），见本笔记后续段落**。

**接上文（p37）：为什么事件处理器必须用 `.bind()`**:

| 现象 | 原因 |
|---|---|
| 代码看起来没问题 | 用 `.addEventListener()` 给 lightswitch DOM 挂了监听器 |
| **实际会失败** | **事件监听器内部的上下文并不是「设计时该方法被赋给的那个对象」**，而是**指向被点击的那个元素**的引用 |
| 症状 | "Even after you click the switch element, `lightbulb.isOn` will be `false`."（点到的是 `<button>`，`this.isOn` 改的是 DOM 元素上的属性） |

**修复只需改一处赋值**:

```javascript
toggle = lightbulb.toggle.bind(lightbulb);
```

→ 现在用户点击 lightswitch，灯泡会按预期开关。

> [!note] 记忆锚点（this 四态）
> | 调用形式 | `this` |
> |---|---|
> | 裸调用 `f()` | **全局对象**（严格模式下 `undefined`）→ 污染全局 |
> | 方法调用 `obj.f()` | `obj` |
> | `.call(ctx, ...)` / `.apply(ctx, arr)` | 指定的 `ctx`（**一次性**） |
> | **`.bind(ctx)`** | 指定的 `ctx`（**永久**，且可顺便做偏应用） |
> | **事件监听器回调** | **触发事件的元素**（所以必须 `.bind()`） |

### Function Scope（p36）

- **变量作用域** = 「标识符指向你所期望的值」的那段代码区域。在变量作用域之外，该变量**要么 undefined，要么被同名变量取代**。
- **多数 C 系语言是块级作用域（block scope）** —— 可以随意创建块来容纳变量。
- > [!warning] **JS 的 `var` 不是块级作用域** —— 这是「熟悉其他语言、刚学 JS」的人最常见的困惑来源。
  > `var` 用的是 **函数作用域（function scope）**。
  > **块级作用域将在 ES6 通过 `let` 关键字提供**；写作本书时已在**若干浏览器**实现，但**若需要广泛的跨浏览器支持，可能还要等一段时间**才能安全使用。

> [!tip] 一条很有价值的"嗅觉"规则（原文 tip）
> **"想用块级作用域"这个欲望本身是个好的 code smell** —— 它提示你**也许该把这个函数拆成更小的几块**，以促进可读性、组织性与代码复用。**保持函数短小是好主意。**

### Hoisting（p36）

- **Hoisting（提升）** 这个词描述的是这样一种**错觉**：所有变量声明都被"提升"到所在函数的顶部。**技术上讲并不真是这么发生的，但效果相同。**
- > [!note] 核心机制（必背）：**JS 用两个阶段构建执行环境**
  > | 阶段 | 做什么 |
  > |---|---|
  > | **① declaration pass（声明遍）** | 搭建运行时环境，**扫描所有变量与函数声明并创建标识符** |
  > | **② execution pass（执行遍）** | 真正执行代码 |
  >
  > **第一遍结束后：所有被声明的函数都可用，但变量仍然是 `undefined`。**

**变量提升示例**:

```javascript
var x = 1;
(function () {
  console.log(x);
  var x = 2;
}());
```

- 如果你以为 `console.log(x)` 输出 `1` —— "you're not alone"（这是 JS 中常见的 bug 来源）。
- 解释：第一遍里函数声明发生，且 **x 在内层与外层作用域都是 `undefined`**；执行遍走到 `console.log()` 时，**内层作用域的 x 已声明但仍是 `undefined`**，因为还没执行到下一句的初始化。
- **等效写法（这就是 JS 实际的理解方式）**:

```javascript
var x = 1;
(function () {
  var x; // Declaration is hoisted and x is undefined.
  console.log(x);
  x = 2; // Initialization is still down here.
}());
```

**函数声明提升 —— 表现不同（identifier 与函数体都被提升）**:

```javascript
test('Function declaration hoisting', function () {
  function number() {
    return 1;
  }
  (function () {
    equal(number(), 2, 'Inner scope wins.');
    function number() {
      return 2;
    }
  }());
  equal(number(), 1, 'Outer scope still works.');
});
```

- 原文对比："Both the identifier `number` **and the function body** are hoisted, whereas **the value 2 was not hoisted along with `x`**."
- 等效写法就是把内层 `function number(){return 2;}` 挪到 IIFE 顶部。

**函数表达式不共享这个行为 —— 因为它没有"声明函数"，只是"声明了一个变量"**:

```javascript
test('Function expression hoisting', function () {
  function number() {
    return 1;
  }
  (function () {
    try {
      number();
    } catch (e) {
      ok(true, 'number() is undefined.');
    }
    var number = function number() {
      return 2;
    }
    equal(number(), 2, 'number() is defined now.');
  }());
  equal(number(), 1, 'Outer scope still works.');
});
```

| | 函数**声明** | 函数**表达式** |
|---|---|---|
| 提升的东西 | **标识符 + 函数体** | **只有变量声明**（值为 `undefined`） |
| 提升后立即可调用？ | ✅ 可以 | ❌ 抛错（要等执行到赋值语句） |
| 等效代码 | 函数体移到作用域顶部 | `var number; // Declaration initialized to undefined.` |

> [!warning] 易错点：内部的 `number()` 抛错而不是返回 1
> 内层 `var number` 被提升后**遮蔽（shadow）了外层的 `number` 函数**，此时它是 `undefined` → `number()` 抛 TypeError → 落入 `catch`。外层的 `number` 仍然返回 1（最后一条断言仍成立）。

> [!tip] 终极规避法（原文 tip）
> **把所有变量声明放在函数顶部，并且在你使用函数之前就定义好它们** —— 这样"you'll never need to worry about any of this"，且能**大幅减少与作用域相关的 bug**。

### Closures（p39）

> [!abstract] 本节定位
> **"Closures are critical to successful application development."** —— 闭包是本章乃至全书最重要的概念之一。

- **一句话定义**：**闭包会保存函数状态，即使在该函数已经返回之后**。
- **如何创建闭包**：在另一个函数内部定义一个函数，并**把它暴露出去**（`return` 它，或把它传给另一个函数）。**内层函数将能访问外层函数中声明的变量。**
- **典型用途：给对象提供数据私有性（data privacy）。**
  - 因为外层函数中的闭包变量**只在包含它的那个函数内处于作用域中**，所以**除了通过特权方法（privileged methods），你拿不到这份数据**。
  - 在其他语言里，特权方法 = 能访问私有数据的、被暴露出来的方法。**在 JS 中，任何定义在闭包作用域内的、被暴露出来的方法都是特权方法。**

```javascript
var o = function o () {
  var data = 1,
    get;
  get = function get() {
    return data;
  };
  return {
    get: get
  };
};
test('Closure for object privacy.', function () {
  var obj = o(); // Get an object with the .get() method.
  try {
    ok(data, 'This throws an error.');
  } catch (e) {
    ok(true,'The data var is only available'
      + ' to privileged methods.');
  }
  equal(
    obj.get(), 1,
    '.get() should have access to the closure.'
  );
});
```

- `o` 是一个**对象工厂（object factory）**：定义了私有变量 `data` 与能访问它的特权方法 `.get()`，并在**返回的对象字面量**里暴露 `.get()`。
- 测试里，在 try 块中访问私有变量 `data` **会抛错**，因为它在闭包作用域之外未声明。

**闭包的第二个价值 —— 支撑一等函数**:

- 除了数据私有性，闭包在**支持一等函数的语言里是必不可少的一种配料**，因为它**让你能在 lambda 内部访问外层作用域的变量**。
- 闭包常用于**给事件处理器或回调喂数据** —— 这些回调可能在**包含它的函数早已执行完毕之后**才被触发。

```javascript
(function () {
  var arr = [],
    count = 1,
    delay = 20,
    timer,
    complete;
  timer = function timer() {
    setTimeout(function inner() {
      arr.push(count);
      if (count < 3) {
        count += 1;
        timer();
      } else {
        complete();
      }
    }, delay);
  };
  asyncTest('Closure with setTimeout.', function () {
    complete = function complete() {
      equal(
        arr.join(','), '1,2,3',
        'arr should be [1,2,3]'
      );
      start();
    };
    timer();
    equal(
      arr.length, 0,
      'array should be empty until the first timout.'
    );
  });
}());
```

| 要点 | 说明 |
|---|---|
| `inner()` 能访问什么 | 外层函数的 `arr`、`complete()`、`count` |
| `inner()` 的职责 | 每次被调用时把当前 `count` 推进数组；若数组还没满，就调 `timer()` 重新设定一个 timeout，好在 delay 到期后再次被触发 |
| 模式名 | **异步递归（asynchronous recursion）** |
| 现实用途 | **Ajax 请求失败时重试**。通常会有 **retry limit（重试上限）与 delay**，以免服务器被数百万用户的无休止重试打垮 |

**QUnit 异步测试的机制（原文说明）**:

- **`asyncTest()` 由 **QUnit** 提供**，是运行异步测试的快捷方式。
- 正常情况下你需要在测试**顶部调用 `stop()`** 告诉 QUnit 你期望断言异步触发；**`stop()` 会挂起测试的完成，直到 `start()` 被调用**。

> [!warning] 执行顺序反直觉（易错点）
> 代码清单里**最后那条 `equal()` 断言，实际上是第一条被执行的** —— 因为 JS 引擎走到那一行时，**第一个 timeout 还没到期**。此时任何读取 `arr` 或 `count` 的尝试**都会返回初始值**；值要等到第一个 timeout 到期、`inner()` 有机会运行后才会被修改。

> [!info] 语料原文笔误标注
> 上述断言字符串中的 `'array should be empty until the first timout.'` —— **`timout` 缺了 `e`**，为原文拼写错误。此处**原样保留**，仅作标注。

### Method Design（p41）

- JS 中设计方法 API 的技术有若干种，JS 支持：**命名参数列表、函数多态、方法链、lambda 表达式**。你应该全部熟悉，以便**为工作选择合适的工具**。
- 设计方法时要记住的原则（原文："This bears repeating"）：**KISS / DOT / DRY**。

#### Named Parameters（p42）

- **arity（元数）** = 你传入函数的变量个数。
- 一般而言 arity 应保持**小**，但有时你需要一大堆参数（例如**初始化一个模块的配置**或**创建一个新的对象实例**）。
- **大 arity 的麻烦**：**每个参数都必须按正确顺序传入，即使其中几个根本不需要**。很难记住顺序；而且**要求一个并非函数完成本职所必需的参数，本身就不合理**。

**反面示例：创建用户账号（原样保留）**:

```javascript
var userProto = {
    name: '',
    email: '',
    alias: '',
    showInSearch: true,
    colorScheme: 'light'
  };
function createUser(name, email, alias, showInSearch, 
  colorScheme) {
  return {
    name: name || userProto.name,
    name: email || userProto.email,
    alias: alias || userProto.alias,
    showInSearch: showInSearch,
    colorScheme: colorScheme || userProto.colorScheme
  };
}
test('User account creation', function () {
  var newUser = createUser('Tonya', '', '', '', 'dark');
    
  equal(newUser.colorScheme, 'dark',
    'colorScheme stored correctly.');
});
```

- `userProto` 对象是一个**原型（prototype）** —— 原文特意提醒 **"not to be confused with the `prototype` property"**（别和 `prototype` 属性搞混）。

> [!warning] 原文代码笔误（显式标注，不替它圆过去）
> 返回对象里 **`name` 出现了两次**：
> ```javascript
> name: name || userProto.name,
> name: email || userProto.email,   // ← 意图显然是 email: ...
> ```
> 结果 **`email` 属性从未被真正赋值**（被第二个 `name` 覆盖掉了）。按意图第二行应为 `email: email || userProto.email`。

**大 arity 的三个具体痛点（原文列在调用点旁）**:

```javascript
var newUser = createUser('Tonya', '', '', '', 'dark');
```

1. **看不出第 2、3、4 个参数是什么** —— 不看 `createUser()` 实现无从得知。
2. **无法只设置最后一个参数** —— 必须为前面所有参数都传值。
3. **以后要加参数或改变参数顺序会很困难**（若该函数被频繁使用）。

**更好的替代 —— options 对象**:

```javascript
var newUser = createUser({
  name: 'Mike',
  showInSearch: false
});
```

**用 `extend` 一行实现（jQuery / Underscore 都有）**:

```javascript
function createUser(options) {
  return $.extend({}, userProto, options);
}
```

| `$.extend()` 要点 | 说明 |
|---|---|
| 参数都是对象 | **第一个是"要被扩展的对象"** |
| 为什么第一个传 `{}` | 我们想**返回一个新对象，以免改动 `userProto` 或 `options`** |
| 后续参数 | 数量不限，持有你希望扩展到第一个对象上的属性与方法 |
| 原文评价 | "This is a simple, elegant way to reuse code." |

#### Function Polymorphism（p43）

- **多态（polymorphism）** = 某事物**根据上下文表现出不同行为**，就像同一个词因用法不同而有不同含义。原文举的三个 `sharp`：
  - "Watch out for that **sharp** turn in the road!"（急转弯）
  - "That knife is **sharp**!"（锋利）
  - "**John Resig is sharp!** Making the jQuery function polymorphic was a stroke of genius."（聪明）
- **多态函数根据你传入的参数表现出不同行为。**
- 在 JS 中，参数存放在**类数组的 `arguments` 对象**里 —— 但它**缺少有用的数组方法**。
- **`Array.prototype.slice()` 是浅拷贝数组（或类数组对象）的一部分或全部的简单办法。**
- 用**方法委托（method delegation）**从 Array 原型"借" `.slice()`：

```javascript
var args = Array.prototype.slice.call(arguments, 0);
```

- Slice 从 index 0 开始，返回从该索引起的全部内容作为新数组。
- 但这个语法有点啰嗦，**更简便也更快**的写法：

```javascript
var args = [].slice.call(arguments, 0);
```

| | 写法 | 评价 |
|---|---|---|
| 啰嗦版 | `[].slice` → `Array.prototype.slice.call(arguments, 0)` | 正确但长 |
| 推荐版 | **`[].slice.call(arguments, 0)`** | 方括号记法**创建一个新空数组**来委托 slice 调用 |

- > [!note] 性能实测（作者原话，值得记）
  > "That sounds like it might be slow, but **creating an empty array is actually a very fast operation**. I ran an **A/B performance test with millions of operations** and **didn't see a blip in the memory use or any statistically significant difference in operation speed**."

**用例 1：参数排序**:

```javascript
function sort() {
  var args = [].slice.call(arguments, 0);
  return args.sort();
}
test('Sort', function () {
  var result = sort('b', 'a', 'c');   
  ok(result, ['a', 'b', 'c'], 'Sort works!');
});
```

- 因为 `arguments` 不是真数组，**它没有 `.sort()` 方法**；但 `.slice()` 返回的是真数组，于是 `args` 上所有数组方法都可用。`.sort()` 返回排好序的数组。

**用例 2：检查第一个参数并分支（多态分支）**:

```javascript
var first = args.shift();   // args 已是真数组，可用 .shift()
```

```javascript
function morph(options) {
  var args = [].slice.call(arguments, 0),
    animals = 'turtles'; // Set a default
  if (typeof options === 'string') {
    animals = options;
    args.shift();
  }
  return('The pet store has ' + args + ' ' + animals
    + '.');
}
test('Polymorphic branching.', function () {
  var test1 = morph('cats', 3),
    test2 = morph('dogs', 4),
    test3 = morph(2);
  equal(test1, 'The pet store has 3 cats.', '3 Cats.');
  equal(test2, 'The pet store has 4 dogs.', '4 Dogs.');
  equal(test3, 'The pet store has 2 turtles.',
    'The pet store has 2 turtles.');
});
```

##### Method dispatch（p44）

- **方法派发（method dispatch）** = 当一个对象收到一条消息时，**决定做什么的机制**。
- **JS 的查找链**：检查方法是否存在于**该对象**上 → 若不存在，检查**原型对象** → 若还不在，检查**原型的原型** → 依此类推。找到匹配的方法就调用它并传入参数。
- > [!note] 术语
  > 这在 **JS 这类基于委托的原型语言中，也被称为 behavior delegation（行为委托）**。
  > **动态派发（dynamic dispatch）**通过**在运行时根据传入参数**选择要运行的方法来**实现多态**。有些语言有专门语法支持；**在 JS 中你可以在被调用的方法内部检查参数，然后据此调用另一个方法。**

```javascript
var methods = {
    init: function (args) {
      return 'initializing...';
    },
    hello: function (args) {
      return 'Hello, ' + args;
    },
    goodbye: function (args) {
      return 'Goodbye, cruel ' + args;
    }
  },
  greet = function greet(options) {
    var args = [].slice.call(arguments, 0),
      initialized = false,
      action = 'init'; // init will run by default
    if (typeof options === 'string' &&
        typeof methods[options] === 'function') {
      action = options;
      args.shift();
    }
    return methods[action](args);
  };
test('Dynamic dispatch', function () {
  var test1 = greet(),
    test2 = greet('hello', 'world!'),
    test3 = greet('goodbye', 'world!');
  
  equal(test2, 'Hello, world!',
    'Dispatched to hello method.');
  equal(test3, 'Goodbye, cruel world!',
    'Dispatched to goodbye method.');
});
```

> [!tip] 这个模式的真实用途 —— **jQuery 插件的标准写法**
> 这种**手工动态派发**是 jQuery 插件里的常见技术，目的是**让开发者给插件加很多方法，而不必把它们全加到 jQuery 原型（`jQuery.fn`）上**。
> **你只要在 jQuery 原型上占一个名字，然后往里加任意多个方法**；用户这样选择要调用的方法：
> ```javascript
> $(selection).yourPlugin('methodName', params);
> ```
> 收益：**避免污染 `jQuery.fn` 命名空间 + 单一入口 + 方法可扩展**。

> [!info] 原文小瑕疵标注
> `greet()` 里声明了 `initialized = false` 但**在代码中从未被使用**；另外 `test1 = greet()` 被赋值后**未被断言**。如实标注，不替它圆过去。

#### Generics and Collection Polymorphism（p46）

**泛型编程（generic programming）的定义与术语**:

| 概念 | 定义 |
|---|---|
| **泛型编程** | 一种试图以**类型无关（type agnostic）**的方式表达算法与数据结构的风格。多数算法可跨多种类型使用 |
| 通常路径 | 先有**一个或多个类型特定的实现**，然后被 **lifted（抽象提升）**成一个能用于更多类型的泛型版本 |
| **关键区别** | 泛型**不需要条件逻辑分支**来按数据类型实现不同算法。相反，**传入的数据类型必须支持算法所需的那些特性** |
| **requirements（需求）** | 算法所需的那些特性 |
| **concepts（概念）** | requirements 被收集成的集合 |
| **参数化多态（parametric polymorphism）** | **泛型所采用的**：**单一逻辑分支**应用于泛型类型参数 |
| **临时多态（ad-hoc polymorphism）** | 依赖**条件分支**来处理不同参数类型（或由语言内置特性如动态派发提供，或在程序设计时引入） |

- 泛型编程与 **函数式编程** 特别相关：**FP 在"一个简单函数词汇表能表达广泛功能（不论类型）"时工作得最好**。
- 在多数语言里，泛型编程关心的是**让算法对不同类型的 list 都能工作**。在 JS 里，**任何集合（array 或 object）都能容纳任何类型（或混合类型）**，多数程序员靠 **duck typing（鸭子类型）**达成类似目标。
  > "If it walks like a duck and quacks like a duck, treat it like a duck." —— **如果一个对象具备你需要的特性，就假定它是正确类型的对象并使用它。**
- **许多内置对象方法本身就是泛型**，即能操作多种类型的对象。

**JS 的两种集合对比**:

| | Object | Array |
|---|---|---|
| 键 | **名字（names）** | **顺序的数字** |
| 顺序保证 | **不保证任何特定顺序** | **保证顺序** |
| 其他 | 除此之外两者**行为基本相同** | |

- 因此**实现「不管传入哪种集合都能工作」的函数常常是合理的**。

**`toArray()` —— 用 ad-hoc 多态把对象转成数组**:

```javascript
var toArray = function toArray(obj) {
  var arr = [],
    prop;
  for (prop in obj) {
    if (obj.hasOwnProperty(prop)) {
      arr.push(prop);
    }
  }
  return arr;
};
```

**`randomItem()` —— 对两种集合都能工作**:

```javascript
var randomItem = function randomItem(collection) {
  var arr = ({}.toString.call(collection) !== 
    '[object Array]')
      ? toArray(collection)
      : collection;
  return arr[Math.floor(arr.length * Math.random())];
};
test('randomItem()', function () {
  var obj = {
      a: 'a',
      b: 'b',
      c: 'c'
    },
    arr = ['a', 'b', 'c'];
  ok(obj.hasOwnProperty(randomItem(obj)),
    'randomItem works on Objects.');
  ok(obj.hasOwnProperty(randomItem(arr)),
    'randomItem works on Arrays.');
});
```

- 这两个测试检查**返回值是否存在于测试对象中**。
- **类型判断技巧**：`{}.toString.call(collection) !== '[object Array]'` —— 用 `Object.prototype.toString` 精确判别数组。
- > [!warning] 这不是"真泛型"（原文自己承认）
  > **Unlike true generics, this code relies on conditional branching internally** to handle objects as a special case.
  > 但：**因为数组在 JS 里本来就是对象**，很多你能对对象做的事**对数组同样成立，无需任何转换** → 很多为 JS 对象设计的函数是**真正泛型的**（在数组具备全部所需特性的前提下，无需专门逻辑）。

- **集合多态是代码复用与 API 一致性的非常有用的工具** —— **jQuery 和 **Underscore.js** 里的许多库方法都同时支持对象与数组。**

**JavaScript 1.6 引入的内置 array / string 泛型**:

```javascript
var validString = 'abc',
  invalidString = 'abcd',
  validArray = ['a', 'b', 'c'],
  invalidArray = ['a', 'b', 'c', 'd'],
  isValid = function isValid(char) {
    return validString.indexOf(char) >= 0;
  };
test('Array String generics', function () {
  ok(![].every.call(invalidString, isValid),
    'invalidString is rejected.');
  ok([].every.call(validString, isValid),
    'validString passes.');
  ok(![].every.call(invalidArray, isValid),
    'invalidArray is rejected.');
  ok([].every.call(validArray, isValid),
    'validArray passes.');
});
```

**字符串方法也能用在数字上**:

```javascript
var num = 303;
test('String number generics', function () {
  var i = ''.indexOf.call(num, 0);
  ok(i === 1,
    'String methods work on numbers.');
});
```

#### Method Chaining and Fluent APIs（p49）

- **方法链（method chaining）** = 用**一个方法调用的输出**作为**下一个方法调用的上下文**。

```javascript
$('.friend').hide().filter('.active').show();
```

Perhaps better（原文建议的换行写法）:

```javascript
$('.friend')
  .hide()
  .filter('.active')
  .show();
```

- 翻译成人话：**"找出所有带 friend class 的元素并隐藏它们，然后找出其中带 active class 的 friend 并显示它们。"**

```text
页面加载时:                  执行上面代码后:
* Mick                        * Hunz (active)
* Hunz (active)
* Yannis
```

- 方法链的**首要好处**：可以用来支持 **fluent API**。
- **fluent API = 读起来像自然语言的 API**。不一定要像英语，但 fluent API **常常用真正的动词作为方法名**（如 `hide`、`show`）。
- **jQuery 是最好的例子**："jQuery's fluency makes it one of the easiest libraries to learn and use."
  > **关键论断（值得背）**：jQuery 首次发布时，它做的**几乎所有事情在其他库里都已经有了**。**让 jQuery 脱颖而出的是它易学的词汇表。** 几乎每条 jQuery 语句都读成："**找出匹配选择器的所有元素，然后做 x，然后 y，然后 z。Selection, verb, verb...**"

**方法链的三个缺点（原文）**:

1. 会**诱使你在单行代码里做太多事**
2. 会**诱使你写过多的过程式代码**
3. **难以调试** —— "It's tough to set a breakpoint in the middle of a chain."

> [!tip] 链式调试技巧
> 卡住时记住：**你可以在链的任意一步用变量赋值捕获输出，然后在该变量上调用下一个方法来恢复链。**
> 而且 —— **"you don't have to chain at all to use a fluent API."**（用 fluent API 完全不必非要链式。）

- **fluent 不止于 chaining**：要点是 **fluent 方法被设计成"能协同工作"**，就像语言中的词协同表达想法一样 → **它们输出的对象，其方法对结果数据而言是有意义可调用的**。
- **构建一个 fluent API 很像构建一个微型 DSL（domain-specific language）**。 → 详细做法在**第 3 章**。

> [!warning] fluent API 的两条滥用警告（原文 tip）
> 1. **别用 fluent API 来配置新对象**：在其他语言里 fluent API 常用于配置新对象，**但既然 JS 支持对象字面量表示法，这在 JS 里几乎肯定是 fluent 的糟糕用法**。
> 2. **fluency 也会导致不必要的冗长**：例如 **Should.js** 的 API 鼓励你写**用点号串起来的长句子**。"Keep it simple."

### Functional Programming（p50）

- **函数式编程** = 一种用**高阶函数**（而非对象与数据）来促进代码组织与复用的编程风格。
- 高阶函数把函数当作数据：**接受函数作参数，或返回函数作结果**。是非常强大的代码复用工具。

**用途 ①：把算法从数据类型中抽象出来**

- 收益：减少你为支持各种数据类型而需要的代码量。否则你可能要为一种类型的集合写一个专用函数，再为另一种写一个相似但略有不同的函数。
- > [!warning] 严重 code smell（原文原话）
  > "A series of functions that do essentially the same thing and **differ only in the type of data they operate on** is a **serious code smell**. You're violating the **DRY** principle, one of the most valuable guidelines available to you in software design."
- 例子：要按价格排序两个列表 —— 演唱会的字段叫 `ticketPrice`，书的字段叫 `price`。
  - 方案 A（不推荐）：硬挤成一个更通用的类型 + 用 duck typing 写泛型函数 → **可能需要一次说不过去的重构（unjustifiable refactor）**。
  - **方案 B（推荐）：传入一个函数来处理排序的比较逻辑。**

```javascript
var shows = [
    {
      artist: 'Kreap',
      city: 'Melbourne',
      ticketPrice: '40'
    },
    {
      artist: 'DJ EQ',
      city: 'Paris',
      ticketPrice: '38'
    },
    {
      artist: 'Treasure Fingers',
      city: 'London',
      ticketPrice: '60'
    }
  ],
  books = [
    {
      title: 'How to DJ Proper',
      price: '18'
    },
    {
      title: 'Music Marketing for Dummies',
      price: '26'
    },
    {
      title: 'Turntablism for Beginners',
      price: '15'
    }
  ];
test('Datatype abstraction', function () {
  var sortedShows = shows.sort(function (a, b) {
      return a.ticketPrice < b.ticketPrice;
    }),
    sortedBooks = books.sort(function (a, b) {
      return a.price < b.price;
    });
  ok(sortedShows[0].ticketPrice >
    sortedShows[2].ticketPrice,
    'Shows sorted correctly.');
  ok(sortedBooks[0].price >
    sortedBooks[1].price,
    'Books sorted correctly.');
});
```

**用途 ②：把"列表迭代样板代码"从算法实现中抽象出来**

- 内置的 `Array.prototype.sort()` **在内部处理迭代细节**，你连 for 循环都不用想。

```javascript
test('Traditional for loop', function () {
  var i,
    length = books.length;
  for (i = 0; i < length; i++) {
    books[i].category = 'music';
  }
  ok(books[0].category === 'music',
    'Books have categories.');
});
```

```javascript
test('Iterator abstraction', function () {
  books.forEach(function (book) {
    book.category = 'music';
  });
  ok(books[0].category === 'music',
    'Books have categories.');
});
```

- **最基本的数组迭代器是 `.forEach()`** —— 你不必写循环、不必跟踪迭代索引，**只写那个用来处理列表的函数**。

**用途 ③**：支持**偏应用与柯里化**（见 p40 "Partial Application and Currying"）。

### Stateless Functions (aka Pure Functions)（p52）

**定义（三条，必背）**:

1. 纯函数是**无状态的**：**不使用也不修改在函数外部定义的变量、对象或数组**。
2. **给定相同输入，永远返回相同输出。**
3. **在不同时刻调用也不会出问题**（"Stateless functions won't break if you call them at different times."）。

**不纯的版本（会改外部数据）**:

```javascript
var rotate = function rotate(arr) {
  arr.push(arr.shift());
  return arr;
}
test('Rotate', function () {
  var original = [1, 2, 3];
  deepEqual(rotate(original), [2,3,1],
    'rotate() should rotate array elements.');
  // Fails! Original array gets mutated.
  deepEqual(original, [1,2,3],
    'Should not mutate external data.');
});
```

**纯的版本（先 `slice(0)` 浅拷贝）**:

```javascript
var safeRotate = function safeRotate(arr) {
  var newArray = arr.slice(0);
  newArray.push(newArray.shift());
  return newArray;
}
test('safeRotate', function () {
  var original = [1, 2, 3];
  deepEqual(safeRotate(original), [2,3,1],
    'safeRotate() should rotate array elements.');
  // Passes.
  deepEqual(original, [1,2,3],
    'Should not mutate external data.');
});
```

> [!note] 为什么纯函数在 JS 应用里特别有用（四条，原文）
> 1. **时间是代码组织的主要因素** —— JS 应用常要管理大量**异步**事件。
> 2. **可并行**：不必担心破坏共享数据 → 无状态函数常常**可以并行运行** → **更容易在大量 worker 节点上水平扩展计算**。→ "stateless functions are great for **high-concurrency** applications."
> 3. **可串联做流处理**：`enumerator → processor → [processor] → [processor] → ... → collector`。
> 4. **可作为 context-agnostic 模块被抽象和共享。**

> [!tip] 复用最大化准则
> "To maximize code reuse, try to make as many functions as possible **both stateless and generic (or polymorphic)**. Many jQuery methods satisfy both requirements. Such functions tend to be very useful library methods."

### Partial Application and Currying（p54）

**偏应用（partial application）**：包装一个接受多个参数的函数，**返回一个接受更少参数的函数**。它**用**闭包**固定一个或多个参数**，这样你只需要提供那些未知的参数。

```javascript
var multiply = function multiply(x, y) {
    return x * y;
  },
  partial = function partial(fn) {
    // Drop the function from the arguments list and
    // fix arguments in the closure.
    var args = [].slice.call(arguments, 1);
    // Return a new function with fixed arguments.
    return function() {
      // Combine fixed arguments with new arguments
      // and call fn with them.
      var combinedArgs = args.concat(
        [].slice.call(arguments));
      return fn.apply(this, combinedArgs);
    };
  },
  double = partial(multiply, 2);
test('Partial application', function () {
  equal(double(4), 8,
    'partial() works.');
});
```

| 实现要点 | 说明 |
|---|---|
| `[].slice.call(arguments, 1)` | 把**函数本身从参数列表里去掉**，其余参数在闭包中被固定 |
| 返回的新函数 | 把**固定参数**与**新传入参数** `concat` 起来，再 `fn.apply(this, combinedArgs)` |
| 为什么用 `apply` 而非 `call` | 参数是数组，需要展开 |

**用 `Function.prototype.bind()` 做偏应用（ES5 起）**:

```javascript
var boundDouble = multiply.bind(null, 2); // null context
test('Partial application with bind', function () {
  equal(boundDouble(4), 8,
      '.bind() should allow partial application.');
});
```

> [!warning] `.bind()` 做偏应用的唯一缺点
> **你将无法再用 `.call()` 或 `.apply()` 覆盖 `this` 的值。**
> → **如果你的函数用到 `this`，就不要用 `.bind()`。**

**偏应用 vs **柯里化** currying（常见混淆点）**:

| | Partial Application | Currying |
|---|---|---|
| 定义 | 包装多参数函数 → **返回一个参数更少的函数** | 把一个多参数函数**转换成一串函数链，每个函数最多接受一个参数** |
| 形态 | `multiply(x, y)` → `double(y)` | `add(1, 2, 3)` → **`add(1)(2)(3)`** |
| 调用链 | 一步 | **第一次调用返回一个函数，该函数又返回一个函数，如此继续** |
| 出处 | — | 在 **lambda calculus** 中很重要（lisp 家族的灵感来源，而 JS 大量借鉴 lisp） |
| 在 JS 中的实际地位 | 常用 | **由于 JS 支持多参数，真正的柯里化在 JS 应用中并不常见** |

### Asynchronous Operations（p55）

- **异步操作** = 发生在**程序执行的线性流程之外**的操作。正常情况下 JS 引擎**逐行、自上而下**执行代码，遵循正常流程（函数调用、条件逻辑等）。
- 异步操作被拆成**两个阶段：call 和 response**。
- **按定义，当异步响应到达时，你无法预知自己处在程序流程的哪一点。** 管理这种不确定性有几种流行方式。

#### Callbacks（p55）

- **回调** = 你**作为参数传入**、在**被调用者完成其工作后被调用**的函数。常用于**事件处理器、Ajax 请求、定时器**。

```javascript
var $button = $('<button class="select">Click</button>')
  .appendTo('body');
asyncTest('Async callback event listener.', function () {
  $button.on('click', function clicked() {
    ok(true, 'Button clicked.');
    start();
  });
  setTimeout(function timedOut() {
    $button.click();
    $button.remove();
  }, 20);
});
```

| 步骤 | 说明 |
|---|---|
| ① | `clicked()` 回调被传入 **jQuery** 的 `.on()` |
| ② | `$button` 收到 click 事件 → 调用 `clicked()` → 跑 `ok()` 断言 → 再跑 `start()`，**告诉 **QUnit** 它不再等待异步操作，可以继续跑测试** |
| ③ | `timedOut()` 回调被传入 `setTimeout()`，**触发 `$button` 的 click 事件并从 **DOM** 移除该按钮** |

> [!note] 回调的适用边界（原文）
> **"Callbacks work great when you're only waiting for one operation at a time, or when you only have one job to do when the response comes back."**
> 但如果需要管理**多个异步依赖**，或者**有多个互不相关的任务在等同一份数据**（例如 **provider authorization**）—— **那就该用 **Promise** 了。**

#### Promises and Deferreds（p56）

- **Promise 是让你往「成功或失败队列」上添加回调函数的对象。**
- 与回调的关键差别：**不是在异步（或同步）操作完成时调用一个回调函数，而是返回一个 promise**，它允许你**注册任意数量的回调**。
- promise 提供**对操作状态的访问**：是**等待中还是已完成**，某些实现里还包括**进度**。
- **你可以随时往 promise 上添加回调**，它们会在操作完成、promise 被 resolve 后触发。
- > [!warning] 关键语义
  > **如果 promise 已经被 resolve，回调会被立即调用。**（这是 promise 优于普通回调的核心之一 —— 与"时机"解耦。）

- **历史**：Promise 在 JS 中由 **jQuery** 推广，灵感来自 **CommonJS Promises/A** 设计。jQuery 内部用它们管理 Ajax 等异步操作。**从 jQuery 1.5 起，所有 jQuery Ajax 方法都返回一个 promise。**

```javascript
var whenDataFetched = $.getJSON(
  'https://graph.facebook.com/jsapplications'
);
asyncTest('Ajax promise API', function () {
  whenDataFetched
    .done(function (response) {
      ok(response,
        'The server returned data.');
      start();
    })
    .fail(function () {
      ok(true,
        'There was an error.');
      start();
    });
});
```

> [!note] Promise vs Callback 的本质差别（原文，必背）
> **promise 是一个从被调用者返回的对象；callback 是一个被传入被调用者、由被调用者调用的函数。**
> 用 promise 时：① **需要时更容易追加回调** ② **更容易把这些回调彼此隔离**，使回调代码**可以独立于发起调用来组织**。

**Deferred**:

- **deferred 是「控制 promise 的那个对象」，多出几个方法。**
- **jQuery 的 `.Deferred()`** 返回一个新对象，能做 promise 能做的一切，**并且额外提供 `.resolve()` 与 `.reject()` 方法来触发相应的回调。**

```javascript
var timer = function timer(delay) {
  var whenTimedOut = $.Deferred(),
    promise = whenTimedOut.promise();
  promise.cancel = function (payload) {
    whenTimedOut.reject(payload);
  };
  setTimeout(function () {
    whenTimedOut.resolve();
  }, delay);
  return promise;
};
asyncTest('Deferred', function () {
  var startTime = new Date(),
    delay = 30,
    afterTimeout = 50,
    cancelTime = 100,
    myTimer = timer(delay),
    cancelTimer = timer(cancelTime);
  expect(4);
  myTimer.done(function () {
    ok(true,
      'First callback fired.');
  });
  myTimer.done(function () {
    var now = new Date();
    ok((now - startTime) > delay,
      'Delay works.'
      );
  });
  setTimeout(function () {
    ok(true,
      'Fires after timeout expires.');
  }, afterTimeout);
  setTimeout(function () {
    start();
  }, afterTimeout + 20);
  cancelTimer
    .done(function () {
      ok(false,
        'A canceled timer should NOT run .done().');
    })
    .fail(function () {
      ok(true,
        'A canceled timer calls .fail().');
    })
    .cancel();
});
```

| 设计点 | 说明 |
|---|---|
| `$.Deferred()` | 创建**受控端** |
| `whenTimedOut.promise()` | 取出**只读的 promise** 交出去 |
| `promise.cancel` | **自己加的**扩展方法 —— 内部调 `whenTimedOut.reject(payload)` |
| `setTimeout(...resolve())` | 到期后 resolve → 触发所有 `.done()` |
| `expect(4)` | **QUnit** 声明**期望 4 条断言** |
| 测试断言 | ① 第一个 `.done()` 触发 ② 延迟确实生效（`(now - startTime) > delay`）③ `afterTimeout` 后触发 ④ **被 cancel 的 timer 走 `.fail()` 而不是 `.done()`** |

**Promise 的真正强项 —— 编排复杂事件序列**:

- 有时需要在**从另一个数据源取数据之前，先从多个数据源收集数据**。
- **用回调会很复杂；用 promise 很容易等任意多个 promise resolve 后再进入下一步。**

```javascript
var a = timer(60),
  b = timer(70),
  c = timer(40),
  tasks = [a, b, c];
asyncTest('Multiple dependencies.', function () {
  $.when(a, b, c).done(function () {
    ok(true, 'Runs when all promises resolve');
    start();
  });
});
```

> [!note] 记忆锚点
> **`$.when(a, b, c).done(...)`** = 等所有 promise resolve 才继续 —— 这是 **Promise.all** 的 jQuery 1.5 时代等价物。

### Conclusion（第 2 章，p58）

- "I hope by now you're starting to see functions in a whole new light."
- 延伸阅读：**"JavaScript Allongé: A Strong Cup of Functions, Objects, Combinators, and Decorators," by Reginald Braithwaite.**
- > [!note] 核心论断
  > **"Functions in JavaScript are so powerful, in fact, that they can completely replace the need for objects. A closure can actually act like an object, and a full-fledged object system can be built using closures."**
  > → 有了 JS 内置的全部函数式能力，**它根本不需要对象也能是一门伟大的语言** —— 但它还是有对象。

**Anton van Straaten 的禅宗故事（MIT Lightweight Languages 讨论组，原文完整复述）**:

| 回合 | 对话 |
|---|---|
| 第 1 次 | 学生 Anton 问："Master, I have heard that objects are a very good thing—is this true?"<br>大师 Qc Na 怜悯地看着学生说：**"Foolish pupil—objects are merely a poor man's closures."** |
| 中间 | Anton 退下，读完整个 **"Lambda: The Ultimate..."** 系列论文及其同类，**用基于闭包的对象系统实现了一个小型 Scheme 解释器** |
| 第 2 次 | Anton 说："Master, I have diligently studied the matter, and now understand that objects are truly a poor man's closures."<br>Qc Na **用棍子打了 Anton**，说：**"When will you learn? Closures are a poor man's object."** |
| 结局 | **"At that moment, Anton became enlightened."** |

---

## 第 3 章 Objects（p61）

> [!abstract] 本章主线
> 三种能力组合起来让 JS 拥有**流行语言中最灵活、最具表现力的对象系统之一**：**原型继承（prototypal inheritance）+ 动态对象扩展（dynamic object extension）+ **闭包**（closures）**。
> 章内路线：**经典继承已过时（论证）→ Fluent-Style JavaScript → Prototypes（委托原型 / 原型克隆 / 享元模式 / 对象创建）→ 工厂 → 用 stamp 做原型继承**。
> 核心立场：**"Stop asking 'How do I do classical inheritance in JavaScript?' and start asking 'What cool new things does JavaScript enable me to do?'"**

**开篇三个事实（必背）**:

1. 在 JS 中，**所有类型的函数、数组、键/值对，以及一般意义上的数据结构，其实都是对象**。
2. **连原始类型（primitive types）在你用属性访问记法引用它们时也会得到"对象待遇"** —— 它们会被**自动包装成一个对象**，好让你能调用它们的原型方法：

```javascript
'tonya@example.com'.split('@')[1]; // => example.com
```

> [!warning] 原始类型的包装是"用完即弃"的
> 原始类型用属性访问记法时**表现得像对象，但你不能给它们赋新属性**。原始值被**临时**包装成一个对象，**然后那个对象立即被丢弃**。
> 任何给属性赋值的尝试**看起来会成功**，但**随后访问该新属性的尝试会失败**。

3. JS 的对象系统强大到 **"most of the complexity in common OO patterns melts away"** —— 普通 OO 模式的大部分复杂性在你用 JS 重现时都消融了。
   - 例：因为 JS **是无类的（classless）**，且**可以在需要的精确时刻按需创建对象（lazy instantiation）**，所以 **singleton（单例）被简化成了一个对象字面量**：

```javascript
var highlander = {
    name: 'McLeod',
    catchphrase: 'There can be only one.'
  };
```

   - 继续读下去会发现：**GoF 其他若干设计模式的开销也会消融**。

### Classical Inheritance Is Obsolete（p62）

> 题词：**"Those who are unaware they are walking in darkness will never seek the light. —Bruce Lee"**

**GoF《Design Patterns》开篇的两条 OO 设计基本原则（必背）**:

1. **Program to an interface, not an implementation.**（针对接口编程，而非针对实现）
2. **Favor object composition over class inheritance.**（优先使用对象组合，而非类继承）

- 第二条在某种意义上**可以从第一条推出**：**继承把父类暴露给所有子类**，子类**都在针对一个实现编程，而不是针对一个接口**。
- → **经典继承破坏了封装原则，并把子类与其祖先紧密耦合。**

**两个类比（复习时最好用的记忆钩子）**:

| | 类比 | 含义 |
|---|---|---|
| **经典继承** | **Ikea 家具** | 一堆零件被设计成**以非常特定的方式**拼在一起。一切按计划 → 大概率得到可用的家具；**但只要有一点点出错或偏离预设规格 → 几乎没有调整余地或灵活性**。而类比失效之处正在于：**设计处于持续变化之中**。 |
| **组合** | **Lego 积木** | 各个零件**不是被设计成与某个特定零件配合**，而是**被设计成能与任何其他零件配合**（少数例外） |

- 为经典继承设计时：你设计一个子类去继承**一个特定的父类**，**该父类的名字通常硬编码在子类里，没有任何机制可以覆盖它** → **"Right from the start, you're boxing yourself in."**
- 为组合设计时：**"the sky is the limit"** —— **只要你能成功避免与来自其他源对象的属性冲突**，对象几乎可以按你想要的任何方式组合与复用。

#### 继承的五大问题（GoF 为什么反继承 —— 必背清单）

| 问题 | 原文说明 |
|---|---|
| **Tight coupling（紧耦合）** | **Inheritance is the tightest coupling available in OO design.** 后代类对其祖先类有**亲密的了解** |
| **Inflexible hierarchies（层级不灵活）** | **单父类层级很少能描述所有可能的用例**。最终所有层级对新用途来说都是"错的" —— 这个问题**必然导致代码重复** |
| **Multiple inheritance is complicated（多继承复杂）** | 从多个父类继承常常是**合乎期望的**。但该过程**异常复杂**，且其实现**与单继承的过程不一致** → 更难读、更难懂 |
| **Brittle architecture（架构脆弱）** | 由于紧耦合，**重构一个"设计错了"的类往往很困难**，因为大量现有功能依赖于现有设计 |
| **The gorilla/banana problem（大猩猩/香蕉问题）** | 父类中常有**你不想继承的部分**。子类化**允许你覆盖父类的属性，但不允许你选择想继承哪些属性** |

**Joe Armstrong 名言**（引自 Peter Siebel 的 *Coders at Work*）:

> "The problem with object-oriented languages is they've got all this implicit environment that they carry around with them. **You wanted a banana but what you got was a gorilla holding the banana and the entire jungle.**"

**继承的时间曲线（原文，值得背）**:

- **"Inheritance works beautifully for a short time, but eventually the app architecture becomes arthritic（僵化/患关节炎）。"**
- 当你把整个应用建立在经典继承之上时，**对祖先的依赖深到** —— 即便复用或改动**微不足道的一点代码**都可能演变成一场**巨型重构**。
- **深继承树是 brittle、inflexible、difficult to extend 的。**
- 成熟经典 OO 应用的结局：你得到**一系列可供继承的祖先**，配置**略有不同但往往相似** → 你很快拥有**一堆"相似对象却意外地属性发散"的杂乱集合** → 这时候人们开始把 **"rewrite"** 这个词挂在嘴边，**仿佛它比重构当前这团乱麻更容易**。

> [!note] 关于 GoF 的元洞见（原文，很有价值）
> **"In many ways, the [GoF] book itself can be read as a critique of the shortcomings of most classical OO languages, along with the accompanying lengthy workarounds. In short, patterns point out deficiencies in the language."**
> → **设计模式是指出语言缺陷的信号**。你可以在 JS 里重现**全部** GoF 模式，但在把它们当作 JS 代码蓝图之前，先好好掌握 JS 的原型与函数式能力。

**转盘电话类比（原文幽默但尖锐）**:

- **来到 JS 面前问"怎么做经典继承"，就像拿起一台触屏手机问"拨号盘在哪"**。接下来你说"**If it doesn't have a rotary dial, it's not a telephone!**"，人们当然会觉得好笑。
- JS **能做到你在其他语言里习惯的大多数 OO 事情**（继承、数据私有、多态），但 JS 有许多**原生能力让部分经典 OO 特性与模式变得过时**。

> [!warning] 现实妥协（原文警示，很重要）
> 你**仍会在 JS 里被迫面对经典继承**：因为经典继承在 JS 里容易模仿，且很多人来自类式编程背景，**有多个流行库 prominently 使用经典继承，包括 Backbone.js**（很快就会在第 5 章碰到）。
> 被迫 subclass 时的三条建议：
> 1. **继承层级应尽可能小**
> 2. **避免 subclassing subclasses（不要继承"继承来的类"）**
> 3. **记住你可以 mix and match 不同的代码复用风格**

### Fluent-Style JavaScript（p65）

> 题词（Bruce Lee，*The Tao of Jeet Kune Do*）：
> "I have not invented a 'new style,' composite, modified, or otherwise that is set within distinct form as apart from 'this' method or 'that' method. **On the contrary, I hope to free my followers from clinging to styles, patterns, or molds.** ...The extraordinary part of it lies in its simplicity."
> （注：这是本章**第二次**引用李小龙 —— 上节用"不觉身处黑暗者永不寻光"开场。两条题词合起来的意思：**别执着于任何既有风格/模式/模具**。）

**核心隐喻：移民与口音**

- 有其他语言背景的程序员**就像 JS 的移民**。他们**常常用"口音"写代码** —— 带着关于如何解决问题的**先入之见**。
- 典型症状：经典 OO 背景的程序员**很难放手构造函数**。
  > **"Using constructor functions is a clear and strong accent, because they are completely unnecessary in JavaScript. They are a waste of time and energy."**
- 不幸的是，**大多数 JS 学习材料会教你用构造函数构建对象**。

**构造函数的问题（三层递进，必背）**:

| 层次 | 问题 |
|---|---|
| **表层** | **必须总是用 `new` 调用构造函数**。忘了 `new` → **会把全局对象作为 `this` 传进去** → 你的属性和方法会 **clobber 全局命名空间**；若实例化多于一个对象，**它们将不是 instance safe 的** |
| **严格模式下** | 忘了 `new` 时情况略有不同：**`this` 是 `undefined`（原文 "this is useless"），试图给它赋属性会抛错** |
| **变通法** | 在每个构造函数里加**样板检查**。但**因为 JS 中任何函数都能返回一个对象**，结果是你**有时用 `new`，有时不用** |
| **约定** | **构造函数首字母大写** —— 若调用的函数首字母大写，就用 `new` |
| **约定为何也不灵** | **很多库开发者把库的命名空间首字母大写，不管它是不是构造函数** → "so even that solution is less than ideal" |
| **★ 真正的问题** | **"The real problem is that using constructors will almost always get you stuck thinking in classical OO mode."** 构造函数**变成了类的类比物** → 你会开始想 *"I want to subclass x..."* → **麻烦就在这里**。你在**忽略 JS 最好的两个特性**：**动态对象扩展**（实例化之后仍可给任意对象加属性）与 **原型继承**。**这两者结合起来，是一种比经典继承更强大、更灵活的代码复用方式** |

- > [!note] 一个有价值的观察
  > **把 JS 作为第一门语言学的人，远不太可能执着于经典 OO 与继承**，因为**在 JS 里实现它比用更简单的原生替代方案更难**。
  > → **"You can learn a lot about JavaScript by reading the code of experienced JavaScript natives who have not been influenced by classical inheritance."**

**从武术到 MMA 的类比**:

- 几乎所有学科都会分化成不同学派：武术有 **kickboxing、jui jitsu（柔术）、boxing、karate、kung fu** 等，各自强调不同的哲学、力学与核心技术。
- Bruce Lee 的建议：**发展你自己的风格** —— 研究并吸收不同风格的好处，挑你喜欢的，丢弃其余，创造出你自己的独特风格。
- 这条建议**位于混合武术（mixed martial arts）的核心** —— 一门**结合若干格斗风格最佳特性的学科**。
- **编程语言同理：JS 本身就是 Scheme（lambda）、Self（原型继承）、Java（语法）最佳思想的融合。**

**fluent style 的六要素（本章最重要的一张表）**:

| 要素 | 原文要点 |
|---|---|
| **Lambdas and closures** | **"These are a language unto themselves."** Lambda 表达式**简单、优雅、强大**。**任何能被表达为可计算算法的东西，都能通过 lambda 表达**。Lambda 是**函数式编程**的**必不可少的配料** |
| **Object-literal notation** | **从零开始得到可用对象实例的**最快路径**。也要利用它的兄弟 —— **数组字面量表示法** |
| **Dynamic object extension** | 让你轻松使用 **mixins、composition、aggregation** 做代码复用，**即使在对象实例化之后**。而 **subclassing 需要大量额外敲字，却一无所获**，还**让你的代码 brittle 与 inflexible** |
| **Prototypes** | 让你**克隆已有对象的实例来创建新对象**，并在**一个 delegate 对象上共享通用方法** |
| **Factories** | **比构造函数更灵活、更简洁的替代方案**。**你不需要构造函数来创建新对象** —— **JS 中任何函数都能返回新对象，且代码比构造函数需要的更少**。与构造函数不同，**工厂对调用者隐藏实例化细节**，调用工厂**不需要那个笨拙而多余的 `new` 关键字**。工厂让你**很容易组合上述任何技术**，甚至**在运行时改变实现，而不改变「从工厂外部实例化对象」的方式** |
| **Fluent APIs（别与 fluent-style JavaScript 混淆）** | fluent API = **读起来有点像自然语言的接口**。通常**可链式，但不链式也可以很 fluent**。**决定性特征：每个方法都返回一个「带有更多方法、且这些方法作为下一步是有意义的」对象**。这样方法就能串成短句，每个作用于上一个的返回值。**jQuery 与 **Jasmine** 是 JS 中流行 fluent API 的例子** |

**作者对该风格的态度（值得体会）**:

- fluent-style JS 中的一些技术**由 Prototype 与 jQuery 库推广**，但 **fluent style 不是某个人发明的** —— "There isn't anything new or unique about it that hasn't been said a thousand times before."
- 它**只是这门语言（核心有这样一种特性混合）的自然演化**。
- > **"It is not a style in itself so much as the shedding of unnecessary styles and techniques that are often habits left over from other languages."**
  > （与其说它是一种风格，不如说是**剥掉**那些不必要的风格与技术 —— 它们往往是**从其他语言带来的习惯**。）
- 甚至给它起名都有点傻：之所以必要，**只是为了把它与大多数 JS 书籍和教程里教的那些笨重风格区分开**。
- **"fluent style isn't really a particular formal style—it's just what fluent JavaScripters do."**
- 随时间推移，fluent style **会、也应该**演化得超越这个定义。

### Prototypes（p67）

- **原型（prototype）= 一个「用来建模其他对象」的对象。**
- 它**类似于类**，因为你可以用它构造**任意数量的对象实例**；但**不同在于它本身就是一个对象**。
- **两种用法**：
  1. **把访问委托给一个共享的原型对象（称为 delegate）**
  2. **克隆原型（make clones of the prototype）**

#### Delegate Prototypes（p67）

- JS 中对象**有一个指向 delegate prototype 的内部引用**。
- 查询属性或方法时，JS 引擎**先检查对象本身**；若 key 不在该对象上，**检查 delegate prototype**，**如此沿原型链向上**。
- **原型链通常在 Object prototype 处结束。**
- **创建对象字面量时，它自动挂载 Object prototype。**
- 或者，你可以在创建对象时用 **`Object.create()`** 指定原型。**`Object.create()` 是 ES5 加入的**，可能需要 polyfill。

**MDN 的 `Object.create()` polyfill（原样保留）**:

```javascript
if (!Object.create) {
  Object.create = function (o) {
    if (arguments.length > 1) {
      throw new Error('Object.create implementation'
      + ' only accepts the first parameter.');
    }
    function F() {}
    F.prototype = o;
    return new F();
  };
}
```

- 机制：当你**用 `new` 调用构造函数**时，**构造函数的 `prototype` 属性所引用的对象**被设为新创建对象的 delegate。
- 所以这个 polyfill **只是个快捷方式**：创建新构造函数 → 把传入对象设为该构造函数的 `prototype` 属性 → 返回带该原型的新对象。

```javascript
var switchProto = {
    isOn: function isOn() {
      return this.state;
    },
    toggle: function toggle() {
      this.state = !this.state;
      return this;
    },
    state: false
  },
  switch1 = Object.create(switchProto),
  switch2 = Object.create(switchProto);
test('Object.create', function () {
  ok(switch1.toggle().isOn(),
    '.toggle() works.'
  );
  ok(!switch2.isOn(),
    'instance safe.'
  );
});
```

> [!note] 委托原型的核心语义（必背）
> **`state` 在原型上，但在 `switch1` 上改 `state` 并没有改变 `switch2` 的 `state`。**
> → **原型上的属性表现得就像默认值（defaults）。当你在实例上设置它们时，实例值只覆盖该实例的值。**

**共享陷阱（原样保留 + 表格化）**:

```javascript
var switchProto = {
    isOn: function isOn() {
      return this.state;
    },
    toggle: function toggle() {
      this.state = !this.state;
      return this;
    },
    meta: {
      name: 'Light switch'
    },
    state: false
  },
  switch1 = Object.create(switchProto),
  switch2 = Object.create(switchProto);
test('Prototype mutations.', function () {
  switch2.meta.name = 'Breaker switch';
  equal(switch1.meta.name, 'Breaker switch',
    'Object and array mutations are shared.'
  );
  switch2.meta = { name: 'Power switch' };
  equal(switch1.meta.name, 'Breaker switch',
    'Property replacement is instance-specific.'
  );
});
```

| 操作 | 效果 |
|---|---|
| **改（mutate）原型上对象/数组属性的子属性**（`switch2.meta.name = ...`） | **该修改在原型上被共享** —— `switch1.meta.name` 也变了 |
| **替换（replace）整个属性**（`switch2.meta = {...}`） | **只影响该实例** —— `switch1.meta.name` 保持旧值 |

> [!warning] 社区共识（原文 tip）
> **在原型属性上共享状态（非方法数据）通常被视为 JS 社区中的一种 anti-pattern**，因为**共享属性的意外修改是常见的 bug 来源**。

#### Prototype Cloning（p70）

- 有时你**不想共享原型属性上的数据**，而希望**每个实例都有自己的一份原型属性副本**。
- 流行 JS 库多年来一直附带合适的克隆方法，通常叫 **`.extend()`**。你传入**一个要被扩展的对象**，后面跟**任意数量的「扩展来源」对象**。
- **`extend()` 尚未被纳入 JS 规范**（写作本书时）；**`Object.assign()` 行为非常相似，且已在 ES6 中**。
- `extend()` 在 **jQuery 与 Underscore.js** 中都有。**Underscore 源码（原样保留）**:

```javascript
_.extend = function(obj) {
  each(slice.call(arguments, 1), function(source) {
    for (var prop in source) {
      obj[prop] = source[prop];
    }
  });
  return obj;
};
```

- 机制：**第一个参数作为 target（obj）**；遍历剩下的 source 参数，把每个 source 的**所有公开属性**拷到 target；**属性冲突时最后传入的对象优先（last in wins）**。

```javascript
var switchProto = {
      isOn: function isOn() {
        return this.state;
      },
      toggle: function toggle() {
        this.state = !this.state;
        return this;
      },
      meta: {
        name: 'Light switch'
      },
      state: false
    },
    switch1 = extend({}, switchProto),
    switch2 = extend({}, switchProto);
  test('Prototype clones.', function () {
    switch1.isOn.isShared = true;
    ok(!switch2.isShared, 
      'Methods are copied for each instance, not shared.'
    );
    ok(switch1.toggle().isOn(),
      '.toggle() works.'
    );
    ok(!switch2.isOn(),
      'instance safe.'
    );
    switch2.meta.name = 'Breaker switch';
    equal(switch1.meta.name, 'Breaker switch',
      'Object and array mutations are shared.'
    );
    switch2.meta = { name: 'Power switch' };
    equal(switch1.meta.name, 'Breaker switch',
      'Property replacement is instance-specific.'
    );
  });
```

> [!warning] 推断标注（原文未明说，但从代码可推出）
> `extend()` 是**浅拷贝**。上例中方法确实**为每个实例各复制一份**（`switch1.isOn` 与 `switch2.isOn` 不是同一函数对象，所以 `switch2.isShared` 为 falsy）；
> 但 **`meta` 这个嵌套对象仍然是同一个引用** —— 所以 `switch2.meta.name = 'Breaker switch'` **依然会共享**，这条断言与"委托版"完全一致。**克隆并没有消除嵌套对象的共享问题**，要消除必须在工厂里创建子对象的新副本。

**克隆 vs 委托（必背对比）**:

| | Cloning（克隆） | Delegation（委托） |
|---|---|---|
| 属性存放 | **为每个对象实例复制每个属性的值** | **只存一份默认属性设置**，直到你需要在实例层面覆盖 |
| 内存效率 | 低 | **更高（more memory efficient）** |

- **实践建议（原文）**：常常**混合使用两种技术**是好主意 ——
  - **用 delegate prototype 在对象之间共享公开方法**
  - **用克隆处理那些不能在实例间安全共享的数据**

#### The Flyweight Pattern（p71）

- **享元模式（flyweight pattern）**通过**把所有可复用的属性与方法存放在一个 delegate 对象上**（而不是在每个实例上存副本）来**节省系统资源**。
- **若同类型对象很多，这可以省下大量内存并显著提升系统性能。**
- 在其他语言里，你得**费一番周折（jump through some hoops）**来设置 delegate 对象并把所有方法调用与访问都委派过去。
- > [!note] **在 JS 里，delegate prototype 就是一个内置的享元 delegate —— 你不用担心自己接线（wiring it up）。**

**电子游戏敌人示例（原样保留）**:

```javascript
var enemyPrototype = {
    name: 'Wolf',
    position: { // Override this with setPosition
      x: 0,
      y: 0
    },
    setPosition: function setPosition (x, y) {
      this.position = {
        x: x,
        y: y
      };
      return this;
    },
    health: 20, // Overrides automatically on change
    bite: function bite() {
    },
    evade: function evade() {
    }
  },
  spawnEnemy = function () {
    return Object.create(enemyPrototype);
  };
test('Flyweight pattern.', function () {
  var wolf1 = spawnEnemy(),
    wolf2 = spawnEnemy();
  wolf1.health = 5;
  ok(wolf2.health = 20,
    'Primitives override automatically.');
  ok(wolf1.setPosition(10, 10)
      .position.x === 10, 'Object override works.');
  equal(wolf2.position.x, 0,
      'The prototype should remain unchanged.');
});
```

| 数据 | 放哪里 | 理由 |
|---|---|---|
| **base stats**（strength、speed）+ **所有攻击/防御方法** | **原型** | 游戏世界里该敌人有**几十甚至上百个副本**，这些数据每个副本都一样 |
| **position（位置）、current health（当前血量）** | **实例** | 每个副本都不同 |

- **因为在 JS 里把数据挪到原型 delegate 上太容易了，所以几乎所有对象方法都会采用享元模式。** 你看到这种代码时，就是在做这件事：

```javascript
MyConstructor.prototype.myMethod = function () {
  // A method to be shared...
};
```

- **用原型存成员数据则不那么常见，但把常被复用的默认值存在那里是完全合理的。**
- > [!warning]
  > 只是要记住：**如果你想让改动 instance safe，就必须替换（replace）成员对象和数组，而不是原地修改（mutate）它们。**

> [!info] 原文代码瑕疵标注
> `ok(wolf2.health = 20, 'Primitives override automatically.');` —— 用的是**赋值号 `=` 而非比较 `===`**：`wolf2.health` 被**赋成 20**，同时 `ok()` 收到 truthy 的 `20`，**断言必然通过**，失去检验力。按意图应为 `wolf2.health === 20`。如实标注。

#### Object Creation（p73）

**① 构造函数版**:

```javascript
function Car(color, direction, mph) {
  this.color = color || 'pink';
  this.direction = direction || 0; // 0 = Straight ahead
  this.mph = mph || 0;
  this.gas = function gas(amount) {
    amount = amount || 10;
    this.mph += amount;
    return this;
  };
  this.brake = function brake(amount) {
    amount = amount || 10;
    this.mph = ((this.mph - amount) < 0)? 0
      : this.mph - amount;
    return this;
  };
}
var myCar = new Car();
test('Constructor', function () {
  ok(myCar.color, 'Has a color');
  equal(myCar.gas().mph, 10,
    '.accelerate() should add 10mph.'
  );
  equal(myCar.brake(5).mph, 5,
    '.brake(5) should subtract 5mph.'
  );      
});
```

**② 用私有变量获得数据封装**:

```javascript
function Car(color, direction, mph) {
  var isParkingBrakeOn = false;
  this.color = color || 'pink';
  this.direction = direction || 0; // 0 = Straight ahead
  this.mph = mph || 0;
  this.gas = function gas(amount) {
    amount = amount || 10;
    this.mph += amount;
    return this;
  };
  this.brake = function brake(amount) {
    amount = amount || 10;
    this.mph = ((this.mph - amount) < 0)? 0
      : this.mph - amount;
    return this;
  };
  this.toggleParkingBrake = function toggleParkingBrake() {
    isParkingBrakeOn = !isParkingBreakOn;
    return this;
  };
  this.isParked = function isParked() {
    return isParkingBrakeOn;
  }
}
var myCar = new Car();
test('Constructor with private property.', function () {
  ok(myCar.color, 'Has a color');
  equal(myCar.gas().mph, 10,
    '.accelerate() should add 10mph.'
  );
  equal(myCar.brake(5).mph, 5,
    '.brake(5) should subtract 5mph.'
  );
  ok(myCar.toggleParkingBrake().isParked(),
    '.toggleParkingBrake works.'
  );
});
```

> [!warning] 原文笔误（显式标注，不替它圆过去）
> `isParkingBrakeOn = !isParkingBreakOn;` —— **`isParkingBreakOn` 少了一个 `a`**，应为 `isParkingBrakeOn`。
> 后果：引用了一个**未声明的变量** → **严格模式下 ReferenceError**；非严格模式下会在全局创建一个未定义变量，`!undefined === true`，于是 `isParkingBrakeOn` 恒被设为 `true`（**只能"开"，永远关不掉**）。
> **对照组**：后面工厂版的同一行写作正确的 `isParkingBrakeOn = !isParkingBrakeOn;` —— 两处明显不一致。

**③ 对象字面量版（省掉一些语法）**:

```javascript
var myCar = {
  color: 'pink',
  direction: 0,
  mph: 0,
  gas: function gas(amount) {
    amount = amount || 10;
    this.mph += amount;
    return this;
  },
  brake: function brake(amount) {
    amount = amount || 10;
    this.mph = ((this.mph - amount) < 0)? 0
      : this.mph - amount;
    return this;
  }
};
test('Object literal notation.', function () {
  ok(myCar.color, 'Has a color');
  equal(myCar.gas().mph, 10,
    '.accelerate() should add 10mph.'
  );
  equal(myCar.brake(5).mph, 5,
    '.brake(5) should subtract 5mph.'
  );
});
```

> **"Notice that because the object-literal form doesn't use a function, the encapsulation is gone."** —— 没有函数就没有闭包，没有闭包就没有私有数据。

### Factories（p75）

- 对象字面量有巨大优势，但**无法提供数据私有性**。
- **封装之所以有用：它对客户端隐藏实现细节。** 回想 GoF 第一原则：**"Program to an interface, not an implementation."** 封装让你**能在代码中强制这条原则**，对用户隐藏实现细节。
- 但构造函数有最好避免的缺点 → **更好的方案是工厂方法。**
- **工厂 = 用来创建其他对象的方法。** 目的：**把「对象创建的细节」从「对象的使用」中抽象出来**。在 OO 设计中，工厂常用于**简单类不够用**的场合。

**单例工厂（原样保留）**:

```javascript
function factory() {
  var highlander = {
      name: 'MacLeod'
    };
    
  return {
    get: function get() {
      return highlander;
    }
  };
}
test('Singleton', function () {
  var singleton = factory();
    hero = singleton.get(),
    hero2 = singleton.get();
  
  hero.sword = 'Katana';
  // Since hero2.sword exists, you know it's the same
  // object.
  ok(hero2.sword, 'There can be only one.');
});
```

- 思路：有时**把单例引用抽象在一个方法调用后面**是有用的 —— 把单例实例做成**私有变量**，**从闭包里返回该引用**。

> [!info] 单例名的细节
> 第 3 章开篇的对象字面量版单例里 `name: 'McLeod'`；这里的工厂版写作 `name: 'MacLeod'`。**拼写不一致**，如实标注（不影响语义）。

**用同样的闭包技术给 car 加手刹**:

```javascript
var car = function car(color, direction, mph) {
  var isParkingBrakeOn = false;
  return {
    color: color || 'pink',
    direction: direction || 0,
    mph: mph || 0,
    gas: function gas(amount) {
      amount = amount || 10;
      this.mph += amount;
      return this;
    },
    brake: function brake(amount) {
      amount = amount || 10;
      this.mph = ((this.mph - amount) < 0) ? 0
        : this.mph - amount;
      return this;
    },
    toggleParkingBrake: function toggleParkingBrake() {
      isParkingBrakeOn = !isParkingBrakeOn;
      return this;
    },
    isParked: function isParked() {
      return isParkingBrakeOn;
    }
  };
},
myCar = car('orange', 0, 5);
test('Factory with private variable.', function () {
  ok(myCar.color, 'Has a color');
  equal(myCar.gas().mph, 15,
    '.accelerate() should add 10mph.'
  );
  equal(myCar.brake(5).mph, 10,
    '.brake(5) should subtract 5mph.'
  );
  ok(myCar.toggleParkingBrake().isParked(),
    '.toggleParkingBrake() toggles on.');
  ok(!myCar.toggleParkingBrake().isParked(),
    '.toggleParkingBrake() toggles off.');
});
```

**工厂 vs 构造函数（必背对比表）**:

| 维度 | 构造函数 | 工厂 |
|---|---|---|
| 数据私有 | 闭包里的私有变量 | **同样**靠闭包里的私有变量（原文："As with the constructor function"） |
| 特权方法 | 有 | 有 —— **`.toggleParkingBrake()` 是操纵手刹状态的唯一途径** |
| 调用 | **必须用 `new`** | **不需要 `new`** |
| 忘记 `new` 的风险 | 污染全局 / 严格模式抛错 | **无** —— "you don't have to invoke a factory with the new keyword (or worry about forgetting new, or guarding against clobbering the global object inside the function)" |

**用原型让工厂更高效 —— 享元工厂 + 克隆**:

```javascript
var carPrototype = {
    gas: function gas(amount) {
      amount = amount || 10;
      this.mph += amount;
      return this;
    },
    brake: function brake(amount) {
      amount = amount || 10;
      this.mph = ((this.mph - amount) < 0)? 0
        : this.mph - amount;
      return this;
    },
    color: 'pink',
    direction: 0,
    mph: 0
  },
  car = function car(options) {
    return extend(Object.create(carPrototype), options);
  },
  myCar = car({
    color: 'red'
  });
test('Flyweight factory with cloning', function () {
  ok(Object.getPrototypeOf(myCar).gas,
    'Prototype methods are shared.'
  );
});
```

- **工厂方法本身被压缩成一行。**
- **参数列表被一个 options hash 取代**，让你**精确指定要覆盖哪些值**。
- **若利用原型特性，你可以在运行时替换任意多或任意少的原型内容**:

```javascript
test('Flyweight factory with cloning', function () {
  // Swap out some prototype defaults:
  extend(carPrototype, {
    name: 'Porsche',
    color: 'black',
    mph: 220
  });
  equal(myCar.name, 'Porsche',
    'Instance inherits the new name.'
  );
  equal(myCar.color, 'red',
    'No instance properties will be impacted.'
  );
});
```

> [!note] 关键结论
> **运行时改原型** → 未被实例属性覆盖的部分（`name`）会**立刻反映到所有实例**（`myCar.name === 'Porsche'`）；
> 而**已被实例属性覆盖的部分**（`color: 'red'`）**不受影响**。
> 这正是"原型属性 = 默认值"语义的直接应用。

> [!warning] 原文 tip
> **如果原型上的对象和数组需要 instance safe，就应该避免在原型上共享它们**，而应该**在工厂里创建子对象/数组的新副本**。

### Prototypal Inheritance with Stamps（p78）

- 动机：`Object.create()` 不是创建**功能完整的对象**的最简单方式 —— **要创建一组支持数据私有的享元对象，仍有不少 hoops 要跳**；**若想组合来自多个源对象的特性，就更复杂**。
- 现状：**许多库提供模仿经典继承的机制，但简化原型对象创建的、广泛使用的库很少，而且没有一个能称得上 gold standard。**
- 立场：**"There is sugar for faking classes coming to JavaScript (I strongly discourage using it)."**（作者**强烈不鼓励**用伪造 class 的语法糖。）
- 提问：**如果我们为原型 OO 造一个支持 JS 全部最佳特性的语法糖，它会长什么样？**

**JS 中对象的重要特性（三条，必背）**:

1. **Delegate prototype**
2. **Instance state**
3. **Encapsulation**

- **stamp = 一个工厂函数，它带有一些公开属性，用来指定：delegate prototype、默认实例状态、以及一个为对象实例建立封装的函数。**
- **Stamp 利用三种不同类型的继承来创建新对象**:

| 目标特性 | 使用的继承类型 |
|---|---|
| **Delegate prototype** | **delegation / differential inheritance**（委托 / 差分继承） |
| **Instance state** | **cloning / concatenative inheritance / mixins**（克隆 / 连接式继承 / 混入） |
| **Encapsulation** | **functional inheritance**（函数式继承） |

- **Stampit** 是为本书写的库，用来演示如何用语法糖简化原型 OO。**它只导出一个函数。** 签名:

```javascript
stampit(methods, state, enclose);
```

**完整示例（原样保留）**:

```javascript
var testObj = stampit(
// methods
{
  delegateMethod: function delegateMethod() {
    return 'shared property';
  }
},
// state
{
  instanceProp: 'instance property'
},
// enclose
function () {
  var privateProp = 'private property';
  this.getPrivate = function getPrivate() {
    return privateProp;
  }
}).create();
test('Stampit with params', function () {
  equal(testObj.delegateMethod(), 'shared property',
    'delegate methods should be reachable');
  ok(Object.getPrototypeOf(testObj).delegateMethod,
    'delegate methods should be stored on the ' +
    'delegate prototype');
  equal(testObj.instanceProp, 'instance property',
    'state should be reachable.');
  ok(testObj.hasOwnProperty('instanceProp'),
    'state should be instance safe.');
  equal(testObj.hasOwnProperty('privateProp'), false,
    'should hide private properties');
  equal(testObj.getPrivate(), 'private property',
    'should support privileged methods');
});
```

| 断言 | 验证了什么 |
|---|---|
| `testObj.delegateMethod()` 可达 | methods 通过委托原型可达 |
| `Object.getPrototypeOf(testObj).delegateMethod` | methods **存放在 delegate prototype 上**（不是实例上） |
| `testObj.instanceProp` 可达 + `hasOwnProperty` | state **在实例上**（instance safe） |
| `hasOwnProperty('privateProp') === false` | 私有属性**被隐藏** |
| `testObj.getPrivate()` | **支持特权方法** |

- **`.create()` 只是从 stamp 返回一个新的对象实例。**
- 原文总结：所有让 JS 对象系统特别出众的特性都可用了，**而无须自己跳那些"写工厂函数、琢磨把原型存哪儿"的 hoops**。

**链式等价写法**:

```javascript
var testObj = stampit().methods({
    delegateMethod: function delegateMethod() {
      return 'shared property';
    }
  })
  .state({
    instanceProp: 'instance property'
  })
  .enclose(function () {
    var privateProp = 'private property';
    this.getPrivate = function getPrivate() {
      return privateProp;
    }
  })
  .create();
```

**委托方法的行为（运行时可改）**:

```javascript
var stamp = stampit().methods({
    delegateMethod: function delegateMethod() {
      return 'shared property';
    }
  }),
  obj1 = stamp(),
  obj2 = stamp();
Object.getPrototypeOf(obj1).delegateMethod = 
  function () {
    return 'altered';
  };
test('Prototype mutation', function () {
  equal(obj2.delegateMethod(), 'altered',
    'Instances share the delegate prototype.');
});
```

- **新对象用 `Object.create()` 创建，methods 作为 delegate prototype。**
- **Delegate 方法在所有对象实例之间共享 → 节省内存资源。**
- **若在运行时改一个原型属性，该值变化会反映在该对象的每一个实例上。**

**`.state()` —— concatenative inheritance**:

- 从 state 原型**把每个属性复制一份到新对象** → **可以安全地存放实例状态**。
- **所有 stamp 都接受一个 options hash，它会被混入实例属性**，所以初始化新对象是 trivial 的:

```javascript
var person = stampit().state({name: ''}),
  jimi = person({name: 'Jimi Hendrix'});
test('Initialization', function () {
  equal(jimi.name, 'Jimi Hendrix',
    'Object should be initialized.');
});
```

**`.enclose()` —— functional inheritance**:

- **对你传入的函数，以新创建的对象为 `this` 来调用它们。**
- **可以传任意数量的 `.enclose()` 函数。**
- **私有数据不会冲突** —— 因为**每个函数都会创建一个唯一的闭包**。
- **特权方法会覆盖同名方法 —— last in wins。**

**解耦"实例化"与"初始化"（用 setter）**:

- 有时用**与对象属性不是 1:1 对应的参数**来初始化对象很有用。作者偏好的做法：**把对象实例化与对象初始化解耦** —— 在对象上创建 setter:

```javascript
var person = stampit().enclose(function () {
  var firstName = '',
    lastName = '';
  this.getName = function getName() {
    return firstName + ' ' + lastName;
  };
  this.setName = function setName(options) {
    firstName = options.firstName || '';
    lastName = options.lastName || '';
    return this;
  };
}),
jimi = person().setName({
  firstName: 'Jimi',
  lastName: 'Hendrix'
});
test('Init method', function () {
equal(jimi.getName(), 'Jimi Hendrix',
  'Object should be initialized.');
});
```

**Stampit 的杀手锏 —— `.compose()` 多重继承（含私有数据）**:

```javascript
var a = stampit().enclose(function () {
  var a = 'a';
  this.getA = function () {
    return a;
  };
});
a().getA(); // 'a'
```

```javascript
var b = stampit().enclose(function () {
  var a = 'b';
  this.getB = function () {
    return a;
  };
});
b().getB(); // 'b'
```

- > [!note] 原文特意说明：**"Those a's are not a typo."**
  > 两个闭包里的私有变量**都叫 `a`**，目的正是**演示 a 与 b 的私有变量不会冲突**。

```javascript
var c = stampit.compose(a, b),
  foo = c();
foo.getA(); // 'a'
foo.getB(); // 'b'
```

- **Stampit 的 `.compose()` 允许你从任意数量的 stamp 继承全部三种类型的原型。**
- **上面的例子演示了从多个祖先继承，包括私有数据** —— **"Classical OO as we know it today has got nothing on this."**
- 原文前置强调：**这不是任何现存的流行 JS 类库能做到的，ES6 的 `class` 关键字也做不到。**
- 私有数据的实现原理：**用函数作用域封装私有数据。注意 getter 必须定义在函数内部才能访问闭包变量** —— **JS 中所有特权函数都必须定义在其所需私有变量所在的同一作用域内。**

**`.compose()` 的内部机制**:

- **每个 stamp 有一个特殊属性 `fixed`，存放 methods、state 与 enclose 原型。**
- 当 stamp 被调用时：
  1. **state 原型被复制** → instance safe
  2. **methods 属性被用作 delegate prototype**
  3. **每个 enclose 函数按它们被创建的顺序被调用**，以建立数据私有（**名字冲突时 last in wins**）
- **`.compose()` 的工作方式有点像 `$.extend()`** —— 但**不是用其他对象的属性来扩展对象，而是用你传入的那些工厂的 `fixed` 原型来扩展新对象**，然后**调用 Stampit 并把它们传进一个新 stamp**。
- **和 `$.extend()`、`_.extend()` 一样，名字冲突时 last in wins** → **覆盖 stamp 特性变得 trivial**。

### Conclusion（第 3 章，p83）

| 事实 | 数值 / 说明 |
|---|---|
| 生产验证 | **Stampit 已在使用量达数千万用户（tens of millions of users）的 web 应用中投入生产使用** |
| 体积 | 完整源码含若干为老浏览器提供的 ES5 shim；**minified 且 gzipped 后约 4 k** |
| 核心代码量 | **约 90 行**（不含 shim 与注释） |

- "As you can see, JavaScript's object system is flexible and powerful enough to do some really amazing things with very little effort."
- **`Object.create()` 是个好的开始，但我们还可以做更多。** "By now you should have a whole new respect for prototypes and JavaScript's object system."

> [!note] 收尾论断（承上启下到第 4 章，必背）
> **"Interest in inheritance seems to be waning as **Node.js** gains popularity. Part of the reason for that is modules."**
> **模块与继承间接竞争，但确实提供了一种替代继承的代码复用机制。**
> **Stampit 用 Node 风格模块从一个模块化工具库里复用特性。库是模块化的，意味着 Stampit 只获得它需要的功能，不多不少。**
> **与经典继承不同，模块让你挑挑拣拣地选择你需要的特性。**

---

## 第 4 章 Modules（p85）

> [!abstract] 本章主线
> **模块 = 构成应用构建块的可复用软件组件。模块化满足一些非常重要的设计目标，其中最重要的或许是 simplicity。**
> 章内路线：**模块化原则 → 接口 → 模块模式 → AMD → 插件 → Node 风格模块 → npm → ES6 模块 → 用 CommonJS + npm + Grunt + Browserify 构建客户端代码（定义 App / 特性实现 / 打包部署）**。
> 三种主流定义方式：**模块模式（module pattern）、CommonJS 模块（Node 模块的灵感来源）、AMD（Asynchronous Module Definition）**。

**开篇论证（四个为什么）**:

| 目标 | 原文论证 |
|---|---|
| **简单性** | 若应用各部分之间**有大量相互依赖**，就**更难完全理解你的改动对整个系统的影响** |
| **安全改动** | 若**针对一个模块化接口契约**来设计各部分，就可以**安全改动而无须深入理解所有相关模块** |
| **跨应用复用** | 构建在相似框架上的、设计良好的模块**应该很容易移植到新应用中，只需很少（如果有）改动** |
| **可扩展 / 易重组** | **为应用扩展定义一个标准接口，然后在该接口之上构建功能** → 你会**在「易于扩展与维护、易于在未来重组成不同形态」的应用之路上走得很远** |

- **JS 模块是封装的（encapsulated）** —— **保持实现细节私有，暴露一个公开 API**。
  - 收益①：**你可以改变模块在底层的行为方式，而无须改动依赖它的代码**。
  - 收益②：**封装提供 protection** —— **防止外部代码干扰模块的功能**。

### Principles of Modularity（p86）

- **把模块想成小的、独立的应用** —— 它们**凭自身就是完全可用、完全可测的**。
- **保持它们尽可能小而简单，只要能完成它们被设计要做的工作。**

**模块应当具备的五条特性（必背）**:

| 特性 | 原文要点 |
|---|---|
| **Specialized（专一）** | 每个模块应有**非常特定的功能**。模块的各个部分**应当是为解决「该模块存在的意义」那一个单一问题所不可或缺的**。**公开 API 应当简单而干净** |
| **Independent（独立）** | 模块**应当尽可能少地了解其他模块**。**不应直接调用其他模块，而应通过中介（mediators）通信**，例如**中央事件处理系统**或 **command object** |
| **Decomposable（可分解）** | **测试与使用模块时，把它们与其他模块隔离应当是相当简单的事**。常见类比：**娱乐/音响系统的组件** —— disc player、radio receiver、TV、amplifier、speakers，**全都能独立运行**；**若移除 disc player，其余组件继续工作** |
| **Recomposable（可重组）** | 应当**可以以不同方式把各种模块拼在一起**，来构建同一软件的**不同版本**，或**一个完全不同的应用** |
| **Substitutable（可替换）** | 应当**可以用一个模块完全替换另一个，只要它提供相同的接口**；应用的其余部分**不应受该改动的不利影响**。**替换模块不必执行相同的功能** —— 例：把「以 REST endpoints 为数据源的数据模块」替换为「使用 local storage 数据库的模块」 |

> [!note] 开放封闭原则（Open Closed Principle，原文旁注）
> **模块接口应当 open to extension but closed to modification（对扩展开放、对修改封闭）。**
> **改动一个很多软件都依赖的接口可能是一项令人生畏的任务** → 最好**一旦接口确立就避免改动**。
> 但**软件应当演化**，而演化时**用新功能扩展现有接口应当是容易的**。

### Interfaces（p87）

> 题词：**"Program to an interface, not an implementation. —The Gang of Four, Design Patterns"**

- **接口是模块化软件设计的主要工具之一。接口定义一个「实现模块将予以履行」的契约。**

**动机案例（一个真实的降级链）**:

| 环节 | 内容 |
|---|---|
| 常见问题 | JS 应用在**互联网连接丢失时就停止工作** |
| 解法 | **用 local storage，并周期性地与服务器同步改动** |
| 麻烦 | **有些浏览器不支持 local storage** → 可能要**回退到 cookies，甚至 Flash**（取决于要存多少数据） |
| 场景 | 允许用户发帖的软件：**localStorage 可用时用它存帖子，不可用时回退到 cookie 存储** |
| 难点 | **若你的业务逻辑直接依赖 localStorage 特性，这会很困难**（图 4-1 Direct dependency） |
| 更好方案 | **创建一个标准接口为 post 模块提供数据访问** → 模块**可以用同一个接口保存数据，而不管数据存在哪里**（图 4-2 Interface） |

> [!info] 建议复习原书图表：第 87 页 - 图 4-1 Direct dependency / 图 4-2 Interface
> 核心结论：**直接依赖把「业务模块」与「具体存储实现」焊死**，换存储就要改业务代码；**引入 interface 层后，两者都只依赖契约**，存储实现可任意替换 —— 这正是 **Substitutable** 原则的图形化表达，也是后面第 5 章 **事件驱动** / mediator 思路的雏形。

**JS 里为什么还要手写接口？**

- **其他语言有原生接口支持**来强制接口要求 —— 你可能知道它们的名字：**abstract base classes（抽象基类）**或 **pure virtual functions（纯虚函数）**。
- **在 JS 中，class、interface、object instance 之间没有区别 —— 只有对象实例，而这种简化是件好事。**
- 既然没有原生支持，为什么还要写？
  > **当你需要同一接口的多种实现时，在代码里有一个 canonical reference，明确写清那个接口到底是什么，是件好事。**
  > **写自文档化的代码（self-documenting）很重要。**
- 例如 storage 接口可能有一个必需的 `.save()` 方法：**你可以把默认实现写成「如果你忘了实现它就抛错」**。由于它**是个可用的原型**，**你甚至可以写一个不抛错的、合理的默认实现**。本例中**若 `.save()` 未实现，工厂会抛错**。

**完整示例（原样保留，p88-89）**:

```javascript
(function (exports) {
  'use strict';
  // Make sure local storage is supported.
  var ns = 'post',
    supportsLocalStorage =
      (typeof localStorage !== 'undefined')
        && localStorage !== null,
    storage,
    storageInterface = stampit().methods({
      save: function saveStorage() {
        throw new Error('.save() method not implemented.');
      }
    }),
    localStorageProvider = stampit
      .compose(storageInterface)
      .methods({
        save: function saveLocal() {
          localStorage.storage = JSON.stringify(storage);
        }
      }),
    cookieProvider = stampit
      .compose(storageInterface)
      .methods({
        save: function saveCookie() {
          $.cookie('storage', JSON.stringify(storage));
        }
      }),
    post = stampit().methods({
        save: function save() {
          storage[this.id] = this.data;
          storage.save();
          return this;
        },
        set: function set(name, value) {
          this.data[name] = value;
          return this;
        }
      })
      .state({
        data: {
          message: '',
          published: false
        },
        id: undefined
      })
      .enclose(function init() {
        this.id = generateUUID();
        return this;
      }),
    api = post;
  storage = (supportsLocalStorage)
    ? localStorageProvider()
    : cookieProvider();
  exports[ns] = api;
}((typeof exports === 'undefined')
    ? window
    : exports
  ));
$(function () {
  'use strict';
  var myPost = post().set('message', 'Hello, world!');
  test('Interface example', function () {
    var storedMessage,
      storage;
    myPost.save();
    storage = JSON.parse(localStorage.storage);
    storedMessage = storage[myPost.id].message;
    equal(storedMessage, 'Hello, world!',
      '.save() method should save post.');
  });
});
```

**三步法（原文拆解）**:

1. **创建工厂来定义接口** —— 本例只有一个方法 `.save()`，默认实现**抛错**：

```javascript
storageInterface = stampit().methods({
  save: function saveStorage() {
    throw new Error('.save() method not implemented.');
  }
}),
```

2. **创建继承自该接口的具体实现** —— 用 `stampit.compose(storageInterface).methods({...})`：

```javascript
localStorageProvider = stampit
  .compose(storageInterface)
  .methods({
    save: function saveLocal() {
      localStorage.storage = JSON.stringify(storage);
    }
  }),
cookieProvider = stampit
  .compose(storageInterface)
  .methods({
    save: function saveCookie() {
      $.cookie('storage', JSON.stringify(storage));
    }
  }),
```

   - **若接口特别大，你可能想把每个实现放在单独文件里**；本例不需要。
   - > [!tip] 与第 2 章呼应
     > **注意具体实现使用的是命名函数表达式**（`saveLocal` / `saveCookie`）。**调试时你可以通过调用栈里的函数名看出你正在用哪个具体实现** —— 这正是 p28 "Named Function Expressions" 那条建议的实战兑现。

3. **决定使用哪个实现** —— 三元表达式检查 localStorage 是否被支持：

```javascript
storage = (supportsLocalStorage)
  ? localStorageProvider()
  : cookieProvider();
```

**其他定义接口的方式及取舍**:

| 方式 | 缺点 |
|---|---|
| **简单定义对象字面量 + 用 `jQuery.extend()` 拼出具体实现** | **你将无法利用原型委托或数据私有** |
| **把具体实现定义成原型对象，最后一步把合适的原型传给 Stampit 或 `Object.create()`** | 可用；但作者**更偏好 stamps**，因为**它们给你很多可组合性（composability）** |

- **延伸阅读**：**Erich Gamma**（GoF 作者之一）在 Bill Venners 的访谈中谈接口 —— **"Leading-Edge Java Design Principles from Design Patterns: A Conversation with Erich Gamma, Part III"**。

### The Module Pattern（p91）

- **浏览器中的模块用一个包装函数把私有数据封装进闭包**（例如用 IIFE，见 p18 "Immediately Invoked Function Expressions"）。
- **没有 IIFE 提供的封装函数作用域，其他脚本可能会尝试使用相同的变量与函数名** → 可能导致一些意外行为。
- **大多数库，如 jQuery 和 Underscore，都被封装在模块里。**
- **模块模式把模块内容封装在一个 IIFE 中，并通过赋值暴露一个公开接口。**
- 命名与推广：**Douglas Crockford 给它起了名**；**Eric Miraglia 在 YUI Blog 上一篇著名博文中推广了它**。

**① 原始模块模式 —— 把 IIFE 结果赋给一个预定义的命名空间变量**:

```javascript
var myModule = (function () {
  return {
    hello: function hello() {
      return 'Hello, world!';
    }
  };
}());
test('Module pattern', function () {
  equal(myModule.hello(),
    'Hello, world!',
    'Module works.');
});
```

> [!warning] 它的硬伤
> **你别无选择，只能为每个模块暴露至少一个全局变量。** 若你在构建一个有很多模块的应用，**那不是个好选项**。

**② 改进版 —— 传入一个已存在的变量来扩展**:

```javascript
(function (exports) {
  var api = {
      moduleExists: function test() {
        return true;
      }
    };
  $.extend(exports, api);
}((typeof exports === 'undefined') ?
    window : exports));
test('Pass in exports.', function () {
  ok(moduleExists(),
    'The module exists.');
});
```

- 这里那个变量叫 **`exports`，为了与 CommonJS 兼容**（见 p82 "Node-Style Modules"）。**若 `exports` 不存在，可以回退到 `window`。**

> [!warning] 常见错误（原文明确点名）
> **在你的模块源文件里传入一个特定的应用命名空间（而不是使用全局定义的 exports）。**
> 通常这不会造成危害 —— **但如果你想在另一个应用中复用该模块，你就得修改模块源码才能把它挂到正确的命名空间上。**
> 正确做法：**把你的应用对象作为 exports 传进去。**

**③ 生产版 —— 构建步骤把所有模块包进一个外层函数，把 app 当 exports 传入**:

- **客户端代码里常见做法：有一个构建步骤，把你所有的模块包在一个单一的外层函数里。** 若你**把应用对象当作名为 `exports` 的参数传进那个包装函数**，就成了：

```javascript
var app = {};
(function (exports) {
  (function (exports) {
    var api = {
        moduleExists: function test() {
          return true;
        }
      };
    $.extend(exports, api);
  }((typeof exports === 'undefined') ?
      window : exports));
}(app));
test('Pass app as exports.', function () {
  ok(app.moduleExists(),
    'The module exists.');
});
```

> [!note] 版本结论（必背，考试级）
> **这个版本的模块模式的好处：你用它写的代码可以轻易地在 **Node.js** 中运行和测试。**
> **"From this point on, when the module pattern gets mentioned, this is the version that should spring to mind. Its ancestor is obsolete."**
> → 从今往后提到"模块模式"，就该想到**"传入 exports"**这一版；**原始版（赋值给预定义命名空间变量）已过时**。

### Asynchronous Module Definition（p93）

- **在客户端，常常需要在运行时异步加载模块**，以**避免客户端每次加载应用时都要下载整个代码库**。

**动机案例（Twitter 类比，数字要记）**:

| 项 | 内容 |
|---|---|
| 应用核心 | **messaging 功能** |
| 附加模块 | **很大的 profile 编辑模块**，让用户自定义 profile 页面外观 |
| 使用频率 | 用户一般**一年只改几次** profile 外观 |
| 浪费 | **整个 profile 编辑模块（全部 50,000 行）在 99% 的时间里完全没被用到** |
| 需求 | **把 profile editor 的加载推迟到用户真正进入 edit mode** |
| 反方案 | 做成单独页面 → 用户要**忍受一次页面刷新**，而她可能**只是想换一张头像** |
| 正解 | **全部保持在一个页面上，没有新的页面加载** |

**为什么现有方案都不行**:

| 方案 | 为什么不行 |
|---|---|
| **模块模式** | **解决不了这个问题** |
| **CommonJS 模块（如 Node 使用的）** | **不是异步的** |
| **未来的原生模块系统**（见 p86 "ES6 Modules"） | **是非常年轻的技术，在可预见的未来可能不会在所有主流浏览器中被广泛实现** |
| **AMD** | **是这个问题的一个过渡方案（interim solution）** |

**AMD 的机制**:

- **把模块包在一个叫 `define()` 的函数里。** 调用签名:

```javascript
define([moduleId,] dependencies, definitionFunction);
```

| 参数 | 说明 |
|---|---|
| `moduleId` | **一个用来标识该模块的字符串** |
| `dependencies` | 依赖列表 |
| `definitionFunction` | 定义函数 |

- > [!note] **`moduleId` 已经失宠（fallen out of favor）**
  > 两个理由：**① 应用或模块结构的变化可能 necessite 一次重构 ② 而且根本就不需要 ID**。
  > 所以签名里它被写成**可选参数**（方括号）。

**匿名模块（推荐写法）**:

```javascript
define(['ch04/amd1', 'ch04/amd2'],
  function myModule(amd1, amd2) {
    var testResults = {
        test1: amd1.test(),
        test2: amd2.test()
      },
      // Define a public API for your module:
      api = {
        testResults: function () {
          return testResults;
        }
      };
    return api;
  });
```

- **"Use anonymous modules wherever possible in order to avoid refactors."**（尽量用匿名模块以避免重构。）

**用 `require()` 启动**:

```javascript
require(['ch04-amd'], function (amd) {
  var results = amd.testResults();
  test('AMD with Require.js', function () {
    equal(results.test1, true,
      'First dependency loaded correctly.');
    equal(results.test2, true,
      'Second dependency loaded correctly.');
  });
});
```

> [!warning] AMD 的绑定问题
> **如果你用这种方式定义模块，它只能与 AMD loader 一起使用**，例如 **RequireJS 或 **Curl.js**（两个流行的 AMD loader）。**

**两全其美：模块模式 + 可选 AMD 支持**

- 做法：**用模块模式创建模块，然后在包装函数末尾加上这段**:

```javascript
if (typeof define === 'function') {
  define([], function () {
    return api;
  });
}
```

- 收益：**你想异步加载时它能异步加载；但它用简单的 script 标签加载、或与其他模块一起编译时，仍然能正常工作。**
- > [!note] **这正是 **jQuery** 用来添加 AMD loader 支持所用的模式。**
- 唯一麻烦：**依赖时序会稍微复杂一些** —— 你**必须确保依赖已加载，然后才能使用它们**。
- **UMD（Universal Module Definition）是另一种选择。** 作者最喜欢的方式：**用 **Browserify** 以 standalone 模式打包模块**（见 p87）。

### Plug-Ins（p95）

- **loader plug-ins 是一种 AMD 机制，允许你加载非 JS 资源**，例如**模板与 CSS**。
- **RequireJS 提供一个 `text!` plug-in**，可用于加载 HTML 模板。
- **用法：在文件路径前加上 plug-in 名作为前缀。**

```javascript
'use strict';
require(['ch04/mymodule.js', 'text!ch04/mymodule.html'],
    function (myModule, view) {
  var container = document.body,
    css = 'ch04/mymodule.css';
  myModule.render(container, view, css);
  test('AMD Plugins', function () {
    equal($('#mymodule').text(), 'Hello, world!',
      'Plugin loading works.');
  });
});
```

**mymodule.js**:

```javascript
define(function () {
  'use strict';
  var api = {
    render: function render(container, view, css) {
      loadCss('ch04/mymodule.css');
      $(view).text('Hello, world!')
        .appendTo(container);
    }
  };
  return api;
});
```

**mymodule.html 模板**:

```html
<div id="mymodule"></div>
```

**样式表**:

```css
#mymodule {
  font-size:2em;
  color: green;
}
```

- **注意：CSS 并不是作为 plug-in 加载的。** 而是**把 URL 赋给一个变量，传进 `.render()` 方法手动加载**：

```javascript
function loadCss(url) {
  $('<link>', {
    type: 'text/css',
    rel: 'stylesheet',
    href: url,
  }).appendTo('head');
}
```

> [!info] 原文坦白（如实记录）
> **"This obviously isn't an ideal solution, but as of this writing, there is no standard recommended `css!` plug-in for Require.js."**
> 替代：**Curl.js 有 `css!` plug-in**；你也可以试试 **Xstyle**。它们的使用方式与定义 HTML 模板时相同。

### AMD 的两个严重缺点 & 作者的建议（p96）

| # | 缺点 |
|---|---|
| 1 | **它要求你为每个模块包含一个样板包装函数（boilerplate wrapper function）** |
| 2 | **它迫使你二选一：要么在一个编译步骤里编译整个应用，要么在客户端异步加载每一个模块** —— 后者**尽管宣传相反，实际上可能因为「并发下载限制（simultaneous download limits）」与「连接延迟（connection latency）」而拖慢脚本的加载与执行** |

> [!tip] 作者的明确建议
> **推荐 precompile 方案胜过异步加载方案；既然反正要做编译，你还不如直接用更简单的 CommonJS 语法和一个像 **Browserify** 这样的工具。**

### Node-Style Modules（p96）

- **CommonJS 是一套面向 JavaScript 环境的标准，试图让 JS 引擎实现更加兼容。**
- **CommonJS modules 规定一个「模块用来声明依赖」的 API。CommonJS 模块实现负责读取模块并解析那些依赖。**

**服务端 JS 简史（为什么会有 CommonJS）**:

| 阶段 | 事实 |
|---|---|
| Node.js 之前 | 已有若干在服务端跑 JS 的尝试，**最早可追溯到 1990 年代后期**。**Netscape 与 Microsoft 都在其服务器环境中允许 JS 兼容的脚本**，但**很少有人用** |
| 第一个真正获得 traction 的 | **Rhino** —— 但**太慢、太笨重**，无法在其上构建 web 规模的应用 |
| Node.js 出现时 | **存在若干不同的服务端环境，各自用不同的约定处理模块加载等问题** |
| **CommonJS 的诞生** | **就是为解决这个问题** |

- > [!note] **Node 风格模块本质上就是 CommonJS 模块规范的一个实现。**

**CommonJS 的三条核心简化（必背）**:

| 特性 | 说明 |
|---|---|
| **语法更简单** | "The CommonJS module system has a **much simpler syntax** than either the module pattern or AMD." |
| **文件即模块** | **"In CommonJS, the file is the module."** —— **不需要用函数包装来容纳作用域，因为每个文件都被赋予了自己的作用域** |
| **同步 `require()`** | 模块用**一个同步的 `require()` 函数**声明依赖 → **在所需模块被解析期间执行被阻塞**，所以 **require 之后立即开始使用该模块是安全的** |

**导出公开 API**:

```javascript
'use strict';
var foo = function foo () {
  return true;
};
exports.foo = foo;
```

**导入（两种寻址方式）**:

| 方式 | 例子 |
|---|---|
| **按名字**（从已安装的 Node 模块列表中） | `require('flatiron')` |
| **按相对路径** | `require('./ch04-modules.js')` |

**按名字（Flatiron.js 文档示例）**:

```javascript
var flatiron = require('flatiron'),
  app = flatiron.app;
app.use(flatiron.plugins.http, {
  // HTTP options
});
//
// app.router is now available. app[HTTP-VERB] is also available
// as a shortcut for creating routes
//
app.router.get('/version', function () {
  this.res.writeHead(200, { 'Content-Type': 'text/plain' })
  this.res.end('flatiron ' + flatiron.version);
});
app.start(8080);
```

**按相对路径**:

```javascript
'use strict';
var mod = require('./ch04-modules.js'),
  result = (mod.foo() === true) ? 'Pass:' : 'Fail:';
console.log(result, '.foo() should return true.');
```

- 这里用 `console.log()` **模拟单元测试框架**；**Node 有若干更好的选择，包括 `tape` 与 `nodeunit`。**

### npm（p98）

- **npm（Node package manager）是与 Node 捆绑发布的包管理器。**
- > [!warning] 冷知识（原文明确纠正）
  > **"Contrary to popular belief, npm is not an acronym, according to the npm FAQ, so it's technically incorrect to capitalize the letters."**
  > （npm **不是缩写**，所以大写字母 technically 是错的。）
- 它**提供一种简便方式为你的应用安装模块，包括所有必需的依赖**。
- **Node 依赖 `package.json` 规范做包配置。**
- **常用 npm 拉取服务端全部依赖；但也有一个正在形成的 movement，用 npm 拉取客户端依赖。**

**`package.json` 常用指令（本书范围内需要知道的）**:

| 字段 | 含义 |
|---|---|
| **name** | The name of the package |
| **version** | Package version number（**npm modules must use semantic versioning**） |
| **author** | Some information about the author |
| **description** | A short description of the package |
| **keywords** | Search terms to help users find the package |
| **main** | The path of the main package file |
| **scripts** | 暴露给 npm 的脚本列表；**多数项目应定义一个 "test" 脚本，用 `npm test` 命令运行**，可用于执行单元测试 |
| **repository** | The location of the package repository |
| **dependencies, bundledDependencies** | 你的包会 `require()` 的依赖 |
| **devDependencies** | 开发者为贡献代码所需要的依赖列表 |
| **engines** | Specifies which version of Node to use |

**查版本 + 一个完整 `package.json`（Example 4-1）**:

```
$ npm info express
3.0.0rc5
```

```json
{
  "name": "simple-express-static-server",
  "version": "0.1.0",
  "author": "Sandro Padin",
  "description": "A very simple static file server. For development use only.",
  "keywords": ["http", "web server", "static server"],
  "main": "./server.js",
  "scripts": {
    "start": "node ./server.js"
  },
  "repository": {
    "type": "git",
    "url": "https://github.com/spadin/simple-express-static-server.git"
  },
  "dependencies": {
    "express": "3.0.x"
  },
  "engines": {
    "node": ">=0.6"
  }
}
```

**语义化版本（Semantic Versioning，必背）**:

- 读作 **Major.Minor.Patch**。倒着推：
  | 变更类型 | 递增哪一位 |
  |---|---|
  | **bug fixes** | **patch** |
  | **nonbreaking API changes** | **minor** |
  | **backward-breaking changes** | **major** |
- **major 版本为 0 表示初始开发（initial development）。公开 API 不应被视为稳定，且版本字符串中不对向后破坏性变更作任何指示。**
- **`3.0.x` 中的 `x` 像通配符**：**它会安装最新的 3.0 版本，无论 patch 号是多少**。→ 换句话说：**"give me bug fixes, but no API changes."**

```
$ npm install
express@3.0.0rc5 node_modules/express
├── methods@0.0.1
├── fresh@0.1.0
├── range-parser@0.0.4
├── cookie@0.0.4
├── crc@0.2.0
├── commander@0.6.1
├── debug@0.7.0
├── mkdirp@0.3.3
├── send@0.1.0 (mime@1.2.6)
└── connect@2.5.0 (pause@0.0.1, bytes@0.1.0, send@0.0.4, formidable@1.0.11, 
    qs@0.5.1)
```

- **运行 `npm install` 时，它会读 package.json 并为你安装全部依赖，包括 express 包自己声明的那些依赖。**

### ES6 Modules（p100）

- > [!note] 关键事实
  > **到目前为止讨论的所有模块系统，没有一个被包含在官方 ECMAScript 规范中。** 未来**一个模块系统会被内建到所有 ECMA 兼容的 JS 引擎中**。
- **ES6 模块规范尚未广泛可用**；但等它可用时，**应该可以写模块并用构建工具编译，在需要时回退到模块模式、AMD 和 CommonJS**。
- **ES6 模块构建工具已开始出现，但在你开始把它们用于生产应用之前，也许该再等一段时间。**
- **ES6 模块与 Node 模块相似，但有微妙差别。**

| | Node / CommonJS | ES6 |
|---|---|---|
| 导出 | `module.exports` | **`export` 关键字** |
| 导入 | `require()` | **`import` 关键字** |

```javascript
var foo = function foo () {
  return true;
};
export { foo };
```

```javascript
import { foo } from 'es6-foo';
let test = foo() === true ? 'Pass' : 'Fail';
console.log(test, 'foo() should import and return true.');
```

- **两种情况下你都可以在 import/export 括号里包含多个变量，但作者建议：尽量让每个模块只导出一个东西。Keep it simple.**
- **可以用 `as` 关键字重命名导入的变量**:

```javascript
import { foo as bar } from 'es6-foo';
```

- **当你只导出一个东西时，应该把它做成 default export**:

```javascript
var foo = function foo () {
  return true;
};
export default foo; // No braces required
```

- 于是可以用简化 import:

```javascript
import foo from 'es6-foo'; // No braces required
```

- **今天想试验 ES6 模块**：可以用 **Browserify 的 transform —— `es6ify`**。

### Building Client-Side Code with CommonJS, npm, Grunt, and Browserify（p101）

- 各种模块管理标准在竞争，**但由于 Node 的流行，迄今最成熟的是 npm + CommonJS**。
- 客户端也有过创建类似组合的努力，包括 **AMD、**Yeoman**、Bower**，但**没有一个能在「简单性」与「包的可用性」上与 npm + CommonJS 模块竞争**。
- 演示：构建一个极简的客户端 **guest-list 应用**（"just in case you need a bouncer at your birthday party"）。

#### Defining the App（p101）

- 多数新软件项目用 **agile 开发方法**做快速的软件创建与增强迭代。**在敏捷软件中，发布间隔以天或周计，而不是月或年。** 延伸阅读：*The Art of Agile Development* by James Shore（O'Reilly, 2007）。
- **典型流程：user stories → acceptance criteria → functional unit tests。**

**user story 的定义与写法（必背）**:

- **user story = 对你的用户可能想执行的某个动作的简短、简单的描述。**
- 例子：**"As an event organizer, I want to check arriving guests against the guest list."**
- **user story 应始终包含一个角色（role）。回答两个问题：① "Who is performing the action?" ② "What is the user trying to accomplish?"**

**Example 4-2. guestlist/test/test.js**:

```javascript
var $list = $('#guestlist-view'),
  checkedinClass = 'icon-check',
  guestSelector = '.guest';
test('Guestlist', function () {
  ok($list.length,
    'List element should have guests.');
});
test('Guests', function () {
  // Grab the first guest from the list
  var $guest = $($list.find(guestSelector)[0]),
    guestExists = !!$guest[0];
  // Simulate click
  $guest.click();
  ok($guest.hasClass(checkedinClass),
      'Should be checked on click');
  $guest.click();
  // To avoid a false positive, make sure
  // you have a guest element to test against.
  ok(guestExists && !$guest.hasClass(checkedinClass),
      'Should toggle off when clicked again');
});
```

**Example 4-3. guestlist/test/index.html**:

```html
<!DOCTYPE html>
  <html>
    <head>
    </head>
    <body>
      <section>
        <h1 id="qunit-header">QUnit Test Suite</h1>  
        <h2 id="qunit-banner"></h2>  
        <div id="qunit-testrunner-toolbar"></div>  
        <h2 id="qunit-userAgent"></h2>  
        <ol id="qunit-tests"></ol>
      </section>
      <section id="container"></section>
      <script src="jquery.js"></script>
      <script src="qunit.js"></script>
      <script src="../public/app.js"></script>
      <script src="test.js"></script>
      <link href="qunit.css" rel="stylesheet"></style>
    </body>
  </html>
```

> [!info] 语料/原文瑕疵标注
> 上面 HTML 末行 `<link href="qunit.css" rel="stylesheet"></style>` —— **开始标签是 `<link>`，结束标签却是 `</style>`**，明显编辑疏漏（应为自闭合 `<link ... />`）。如实标注。

**[[TDD]] 的四条论证（必背）**:

1. **"These tests will obviously fail at first. That's a good thing."**
2. **先看到测试失败再让它们通过 → 你排除了测试结果向你显示假阳性（false positives）的可能性。**
3. **因为你先写测试时是站在「API 使用者」的视角**，所以 **TDD 迫使你写出更模块化、更可测的代码**。
4. **你的 API 会更好用，因为写测试时你不操心实现细节 —— 你不会意外地把实现细节泄漏进 API。**

**作者的真实经历（本书最有说服力的一段，值得复述）**:

- 写这个例子时，他**先写了上面的测试，然后才决定实现特性**。
- 他**本想直接拿 Twitter Bootstrap 控件来实现样式** —— 但那样**会迫使他在 API 中暴露不必要的标记细节**，因为 **Bootstrap 对你用来实现控件的标签有假设**。
- 结果：**他改造了样式表以通过测试，API 因此变得更好。**
- 反事实：**若不是先写失败的测试，他可能会接受那些多余的标记、把例子搞复杂，然后写出「针对较劣实现」通过的测试。**

> [!info] Bootstrap 旁注（原文）
> Twitter Bootstrap 是流行的 CSS 框架，有时**有助于快速原型**。建议：**玩一玩看它对你是否有用。但记住它是被设计成可以 tweak 和 customize 的 —— 若默认标记与 class 不适合你的用例，别觉得你必须迁就它们。**
> 有个关于"很多网站长得一样"的笑话。相关博文：**"Customize Twitter Bootstrap To Not Look Bootstrap-y" by Antonin Januska**。

> [!info] 建议复习原书图表：第 104 页 - 图 4-3 Failing QUnit screenshot
> 核心结论：**「先看到红」是 TDD 的必要一步** —— 它排除假阳性，并迫使你从 API 使用者视角反向设计接口，而不是从实现出发泄漏细节。

#### Feature Implementation（p104）

- **失败的测试会以红色列出。** 要让它们变绿，就得实现功能。
- **通常明智的做法是把代码拆成不同的关注点**（更多内容在第 5 章）。本例中：**把呈现关注点与数据管理分开。**
- 数据来自一个**打桩的 model 模块 `guestlistmodel.js`** —— 现在只返回一些硬编码的名字，加载与保存以后再实现。

**Example 4-4. guestlist/src/guestlistmodel.js**:

```javascript
var api = {
    load: function load() {
      return [
        'Jimi Hendrix',
        'Billie Holiday',
        'Nina Simone',
        'Jim Morrison',
        'Duke Ellington',
        'John Bonham'
      ];
    }
  };
module.exports = api;
```

- 它只是定义一个 `api` 对象，**并把它设到 `module.exports` 上，按照 CommonJS 规范暴露给其他模块**。

**Example 4-5. guestlist/src/guestlistview.js**:

```javascript
var $ = require('jquery-browserify'),
  checkedinClass = 'icon-check',
  listClass = 'dropdown-menu',
  guestClass = 'guest',
  toggleCheckedIn = function toggleCheckedIn(e) {
    $(this).toggleClass(checkedinClass);
  },
  $listView = $('<ol>', {
    id: 'guestlist-view',
    'class': listClass
  }).on('click', '.' + guestClass, toggleCheckedIn),
  render = function render(guestlist) {
    $listView.empty();
    guestlist.forEach(function (guest) {
      $guest = $('<li class="' + guestClass + '">' + 
        '<span class="name">' + guest + 
        '</span></li>');
      $guest.appendTo($listView);
    });
    return $listView;
  },
  api = {
    render: render
  };
module.exports = api;
```

| 要点 | 说明 |
|---|---|
| "This is the file doing all the work." | 干活的是这个文件 |
| 依赖 | 用 `.require()` 取得 jQuery 的引用，并设置几个**自文档化（self-documenting）的变量名** |
| `toggleCheckedIn()` | click 事件的**事件处理器** |
| 列表元素 | 注意它用 **jQuery 的 `.on()` 方法来委托（delegate）click 事件** |
| **`.on()` 的地位** | **"`.on()` is the recently recommended way to hook up event handlers in jQuery. It replaces the deprecated `.bind()`, `.live()`, and `.delegate()` methods with a simplified syntax and more consistent signature."** |

> [!tip] 事件委托的收益（原文 tip，实操价值极高）
> **通过委托到父级有序列表元素，你可以替换、移除、添加列表的子元素，而不必担心移除与重建事件监听器。**
> **① 不会有内存泄漏 ② 你不必等到整个列表渲染完才挂监听器。**
> **"If you're hooking up listeners to DOM elements, most of the time, delegating to an ancestor is the right approach."**

- **`.render()` 接受一个客人名字数组，遍历每个，向 `$listView` 元素添加对应的列表项，然后把渲染好的元素返回给调用函数。**
- 其余代码只是定义公开 API 并通过 CommonJS 暴露它。

> [!tip] `module.exports` 放哪儿
> **有些开发者会把 `module.exports` 赋值散布在整个模块里。作者发现「文件底部只有一个 `module.exports`」能更清晰地记录模块的公开 API。**

**Example 4-6. guestlist/src/app.js**:

```javascript
var $ = require('jquery-browserify'),
  guestlistModel = require('./guestlistmodel'),
  guestlistView = require('./guestlistview'),
  $container = $('#container');
$(function init() {
  var guestlistData = guestlistModel.load();
    $guestlist = guestlistView.render(guestlistData);
  $container.empty().append($guestlist);
});
```

- 流程：`require()` 引入 model 与 view → 加载 guestlist → 把数据传进 `guestlistView.render()` → 加到 container 元素。

> [!tip] 为什么先 `.empty()` 再 `.append()`（原文 tip）
> `init()` 末尾那一行**先调用了 jQuery 的 `.empty()`**，有两个重要原因：
> ① 若那个位置已有内容，它应该被替换
> ② **它还会释放对事件监听器的引用**，以便内存可以被垃圾回收
> **这是比单纯调用 `.html()` 更好的策略。** 后者**远比前者流行，但在你开始开发大型、客户端密集的 JS 应用时，它可能成为 bug 与困惑的主要来源。**

> [!info] 原文代码瑕疵标注
> - `app.js` 里 `$guestlist` **未用 `var` 声明**（隐式全局）。
> - `guestlistview.js` 的 `render()` 里 `$guest` **未用 `var` 声明**（隐式全局）。
> 这两处都会污染全局命名空间，与全书"避免全局污染"的主张相冲突。如实标注。

#### Bundling and Deployment（p107）

- **现在这些都还不能跑，因为所有模块需要按依赖顺序被编译到一起。** 为此你需要 **Browserify**。
- **Browserify 是一个 Node 模块，通过一个服务端构建步骤让 CommonJS 模块在浏览器中工作。**

```
$ browserify src/app.js -o public/app.js
```

- **"That's a bit too manual, though."** → 你会想用 **Grunt** 来自动化构建。**这样你可以一步完成 lint、构建与运行单元测试。**

**Example 4-7. guestlist/package.json**:

```json
{
  "name": "guestlist",
  "version": "0.1.0",
  "author": "Eric Elliott",
  "description": "A handy tool for bouncers.",
  "keywords": ["party", "guestlist"],
  "main": "dist/app.js",
  "scripts": {
    "test": "grunt test"
  },
  "dependencies": {
    "jquery-browserify": "*"
  },
  "devDependencies": {
    "traverse": "*",
    "grunt": "*",
    "grunt-browserify": "*",
    "browserify": "*"    
  },
  "engines": {
    "node": ">=0.6"
  }
}
```

> [!warning] 部署观点（反直觉但重要，必背）
> **既然你要部署这个应用，你就应该把它用到的所有代码 —— 包括它的依赖 —— 都视为应用的一部分。你不希望那些依赖的版本在你的部署步骤中在你脚下漂移。**
> **"The less uncertainty and moving parts you have in a deploy step the better."**
> → 为此，**你会想要把 `node_modules` 目录签入版本库（**不要**把它加进 `.gitignore`）**。
>
> 因为所有依赖都会被签入仓库，**你不需要指定要安装的版本** —— **`"*"` 表示你想用最新版本**。
> **这种做法的三个前提**：
> ① **你一直在虔诚地做单元测试**
> ② **你的部署不需要自己跑 npm install（作者强烈反对这样做）**
> ③ **集成测试失败时你阻断部署**
>
> 换言之：**`*` 让你跟上最新版本，但若打算用它，你必须有流程保障，以免某个东西变化时搞挂生产部署。**

**Gruntfile 命名**:

- **较老版本的 Grunt 默认找 `grunt.js`；0.4.0 之后的版本则期望 `gruntfile.js`。**

**Example 4-8. guestlist/grunt.js（原样保留）**:

```javascript
/*global module*/
module.exports = function(grunt) {
  'use strict';
  grunt.initConfig({
    // Read package.json into an object for later
    // reference (for example, in meta, below).
    pkg: '<json:package.json>',
    meta: {
      // A template to add to the top of the bundled
      // output.
      banner: '\n/*! <%= pkg.title || pkg.name %> ' +
        '- v<%= pkg.version %> - ' +
        '<%= grunt.template.today("yyyy-mm-dd") %>\n ' +
        '<%= pkg.homepage ? "* " + pkg.homepage + "\n' +
        ' *\n " : "" %>' +
        '* Copyright (c) ' +
        '<%= grunt.template.today("yyyy") %> ' +
        '<%= pkg.author.name %>;\n' +
        ' * Licensed under the <%= ' +
        '_.pluck(pkg.licenses, "type").join(", ") %>' +
        ' license */'
    },
    // Specify which files to send through JSHint.
    lint: {
      all: ['./grunt.js', './src/**/*.js',
        './test-src/test.js']
    },
    // JSHint configuration options.
    jshint: {
      browser: false,
      node: true,
      strict: false,
      curly: true,
      eqeqeq: true,
      immed: true,
      latedef: true,
      newcap: true,
      nonew: true,
      noarg: true,
      sub: true,
      undef: true,
      unused: true,
      eqnull: true,
      boss: false
    },
    // Specify test locations for QUnit.
    qunit: {
      browser: ['test/index.html']
    },
    // Configuration for browserify.
    browserify: {
      "public/app.js": {
        requires: ['traverse'],
        entries: ['src/**/*.js'],
        prepend: ['<banner:meta.banner>'],
        append: [],
        hook: function () {
          // bundle is passed in as first param
        }
      }
    }
  });
  // Load browserify tasks. Needed for bundling.
  grunt.loadNpmTasks('grunt-browserify');
  // Setup command line argument tasks. For e.g.:
  // $ grunt # executes lint, browserify, qunit
  // $ grunt test # runs qunit task, only.
  grunt.registerTask('default', 'lint browserify qunit');
  grunt.registerTask('install', 'browserify');
  grunt.registerTask('test', 'qunit');
};
```

| Grunt 配置块 | 作用 |
|---|---|
| `pkg: '<json:package.json>'` | 把 package.json 读成对象供后面引用（如 `meta`） |
| `meta.banner` | **加到打包输出顶部的模板**（含名称、版本、日期、版权、许可） |
| `lint.all` | 指定送进 **JSHint** 的文件：`./grunt.js`、`./src/**/*.js`、`./test-src/test.js` |
| `jshint` | JSHint 选项（见下） |
| `qunit.browser` | 指定 **QUnit** 测试位置：`test/index.html` |
| `browserify` | 打包配置：`requires` / `entries` / `prepend` / `append` / `hook` |

**JSHint 选项速查（原样保留）**:

```
browser: false,  node: true,     strict: false,
curly: true,     eqeqeq: true,   immed: true,
latedef: true,   newcap: true,   nonew: true,
noarg: true,     sub: true,      undef: true,
unused: true,    eqnull: true,   boss: false
```

- 三个注册任务：

| 命令 | 执行的任务 |
|---|---|
| `$ grunt` | **default → `lint browserify qunit`** |
| `$ grunt install` | `browserify` |
| `$ grunt test` | `qunit` |

```
$ grunt
Running "lint:all" (lint) task
Lint free.
Running "browserify:public/app.js" (browserify) task
Running "qunit:browser" (qunit) task
Testing index.html..OK
>> 3 assertions passed (32ms)
Done, without errors.
```

- **"Notice the QUnit task output. The tests are green, and in this form, you can run them on an automated continuous integration system."**

> [!info] 建议复习原书图表：第 110 页 - 图 4-4 Passing QUnit screenshot
> 核心结论：**把 **QUnit** 变成 Grunt 任务后，测试从"人工看浏览器"升级为可挂到 CI 上的自动化步骤** —— 这是"先写测试"能真正落地的工程前提（`lint → browserify → qunit` 一条命令跑完）。

**CSS 旁注（p111）**:

- CSS 略超出本书范围。推荐：**"Scalable and Modular Architecture for CSS"（SMACSS）by Jonathan Snook**。
- Guestlist 代码用了一个**自定义图标字体（custom icon font）**做复选框。
- **相比 png 图标等传统方法，字体的主要优势**：
  1. **可无限缩放（infinitely scaleable）**
  2. **你可以应用任何通常用于文本的 CSS**
  3. **你可以创建单个自定义字体，便于客户端下载**
- 字体用 **IcoMoon**（一个免费的自定义字体应用）创建。

**Example 4-9. Icon font CSS**:

```css
@font-face {
  font-family: 'guestlist';
  src:url('fonts/guestlist.eot');
  src:url('fonts/guestlist.eot?#iefix')
      format('embedded-opentype'),
    url('fonts/guestlist.svg#guestlist')
      format('svg'),
    url('fonts/guestlist.woff') format('woff'),
    url('fonts/guestlist.ttf') format('truetype');
  font-weight: normal;
  font-style: normal;
}
[class^="icon-check"]:before,
[class*=" icon-check"]:before {
  font-family: 'guestlist';
  font-style: normal;
  font-size: .75em;
  speak: none;
  font-weight: normal;
  -webkit-font-smoothing: antialiased;
}
.icon-check:before {
  content: "\e000";
}
.dropdown-menu .icon-check .name {
  padding-left: 1em;
}
```

### Conclusion（第 4 章，p112）

- 到现在你应该熟悉**模块化的概念**，并且能接受**用构建工具打包你的应用以部署**的想法。
- 你已经看到一个用 **Browserify** 做到这点的例子。**如果你偏好 AMD，你应该能自己搞明白怎么用 AMD 达成同样的事。**
- **你在这一章看到了一些关注点分离的暗示 —— 把 model 从 view 中拆出来等等。在下一章，你会看到关于这到底意味着什么的更深入的解释。**

---

## 第 5 章 Separation of Concerns（p113）

> [!abstract] 本章主线
> **关注点分离 = 应用中每个模块或层只应负责一件事，不应包含处理其他事情的代码。分离关注点通过把一个大型应用拆成许多更小的、功能被封装的单元来降低代码复杂度。**
> 章内路线：**Client-Side Concerns（模块管理 → 事件 → [[MVC]]/MV* → 呈现与 DOM 操作）→ Server-Side Concerns（Node 与 Express 入门）**。
> 一句话锚点：**模块化是"分文件"，关注点分离是"分层 + 分职责"** —— 后者**还意味着在整个应用层面（而非单个模块层面）对功能进行分层**。

**核心辨析（易混，必背）**:

| 概念 | 说明 |
|---|---|
| **关注点分离 ≠ 用模块构建应用** | **"It's easy to confuse separation of concerns with employing modules... but separation of concerns also implies the layering of functionality in your application."** |
| **n-tier 架构 / [[MVC]] 架构** | 是**在整个应用层面、而非单个模块层面**分离关注点的结果 |
| **[[MVC]] 及相关模式的目标** | **分离数据管理与呈现（separate data management from presentation）** |

**关注点的载体（8 种）**：**functions、modules、controls、widgets、layers、tiers、services 等**。不同应用使用的组合不同。Functions 与 modules 前面已讨论。

| 载体 | 定义 | 例子 |
|---|---|---|
| **control** | **一种可复用的 GUI 输入，使用户能与你的应用交互** | **combo boxes、calendar inputs、sliders、buttons、switches、knobs** |
| **widget** | **一个打算嵌入到其他应用里的小应用** | **WordPress** 通过插件生态让开发者向博客主提供可嵌入的功能单元 —— 有管理**日历、评论、地图**以及各类第三方服务的小部件 |
| **layer** | **功能的逻辑分组** | **数据层**封装与数据和状态相关的功能；**呈现层**处理显示关注点，如**渲染到 DOM** 和**绑定 UI 行为** |
| **tier** | **层所部署到的运行时环境** | 一个运行时环境通常**至少包含：一台物理计算机、一个操作系统、运行时引擎（如 Node、Java 或 Ruby）、以及表达应用应如何与环境交互所需的任何配置** |

> [!note] 术语约定（原文明确，避免混淆）
> **"The word widget is historically used to mean the same thing as controls. To avoid confusion, this book will always refer to interactive form inputs as controls (or inputs), and widgets will always refer to embeddable mini applications."**

**tiers 的两条工程要求**:

1. **可以在同一个 tier 上运行多个 layer，但 tiers 应保持足够独立，以便能轻松部署到不同的机器甚至不同的数据中心。**
2. **对大规模应用，通常还要求 tiers 能水平扩展（scale horizontally）** —— 需求增加时，**你可以往一个 tier 里加机器**来提升其满足需求的能力。

### Client-Side Concerns（p114）

**几乎每个成熟的 JS 应用在某个时候都可能处理的 10 项客户端关注点（必背清单）**:

1. **Module management**
2. **Events**
3. **Presentation and DOM manipulation**
4. **Internationalization**
5. **Data management and IO (including [[Ajax]])**
6. **Routing**（translating URLs to script actions）
7. **Logging**
8. **Analytics tracking**
9. **Authentication**
10. **Feature toggling**（**decouple code deployment and feature release**）

**库的两大分类**:

| 类别 | 说明 | 例子 |
|---|---|---|
| **Minimal（极简）** | 一般提供**少量对象与方法**，让构建组织良好的应用更容易 | **Backbone.js** —— 提供 **views、models、collections、routers、events** |
| **Monolithic（单体）** | 像"**库的库**" | **Dojo** —— 组件阵列令人印象深刻：从**用其他语言的想法扩展 JS**（如 **aspects / 面向切面编程**）到 **DOM widgets**（如日历）。**Dojo 的有趣之处：它起初更单体，现在实际上是一个极小的模块加载器 + 一个大型组件库，你可按需取用，而无须加载整个 Dojo 框架** |

- **更大的框架往往对你的应用架构应该如何运作更 heavy-handed（opinionated）。**
- **JS 社区有一个日益增长的趋势，朝 microlibraries（微库）与 microlibrary frameworks 发展。Microjs.com 有一份有趣的微库列表。**

**作者关于 jQuery vs 微库的平衡观点（四条，值得背）**:

| # | 观点 |
|---|---|
| 1 | **使用像 jQuery 这样经过充分测试的库有一定的安全性**，因为**它被成千上万其他聪明的开发者使用和改进**。**通常可以安全假定 jQuery 大体上会按预期工作（当然总有例外）。** |
| 2 | **尽管微库作者如此宣称，多数微库并未经历与 jQuery 同等程度的审视；而且小库不等于无 bug 的库。Everybody makes mistakes.** → **准备好调试它们；如果你找到并修复了一个 bug，请把修复回馈给作者。** |
| 3 | **你很可能在你构建的每个应用里都会用到 jQuery 核心特性集的大部分。我看不出每次开新项目都从微库里重新拼装这套特性集的理由。** |
| 4 | **许多微库可能需要为常见模式一遍又一遍地重复造轮子**（如把属性从一个对象拷到另一个对象 —— jQuery 或 Underscore 的 `.extend()`）。**少用代码看起来是好主意，但除非你采用一个组织良好、组件被设计成可协同使用的微库框架，否则你最终可能反而用了更多。** |

- **选型工具**：**TodoMVC 项目** —— 通过展示用每个库写同一个简单 Todo 应用的样子，比较 **Backbone.js、[[AngularJS]]、Dojo、YUI** 等常用库。

#### Module Management（p115）

- **模块管理关注提供一种标准架构，让你的模块能轻松契合在一起、并能彼此通信而不紧耦合。**
- **模块管理器规定两件事**：
  1. **一个所有其他模块都能实现的标准模块 API**
  2. **一个「任何模块都能安全使用」的通用库功能沙箱（sandbox）** —— 以便应用模块**保持轻量，并专注在它们提供的服务上**

**模块管理通常向你的应用提供（5 项，必背）**:

1. **Namespacing**
2. **Sandbox**（一个其他模块可安全使用的基础功能层）
3. **Access to environment variables and bootstrapped data**
4. **Module lifecycle hooks**（帮助 setup 与 teardown）
5. **An event system for inter-module communication**

- **延伸资源**：**Nicholas Zakas** 的演讲 **Scalable JavaScript Application Architecture**；**Addy Osmani（Aura 的作者）** 的文章 **Patterns For Large-Scale JavaScript Application Architecture**。
- 常见现状：模块管理实现往往是**与专有代码库紧耦合的单体应用库的一部分**（或两者皆是）。
- **Aura** 是一个**开源实现**的好例子，**关注点相当窄，就是模块管理** —— **但有一个明显区别：Aura 强烈关注 UI components**，即**有需要渲染到屏幕的 UI 元素的模块**。
  - **generic module 可以执行任何类型的服务，可能有也可能没有专门的渲染空间；而 component 存在的主要目的就是提供 UI 输出或 UI 交互。**

**Tinyapp（作者为本章写的极简模块管理方案，开源）**:

```
$ git clone git://github.com/dilvie/tinyapp.git
```

##### Getting started（p116）

```javascript
var app = require('tinyapp');
app.init({
  environment: environment,
  pageData: pageData,
  beforeRender: [promise1, promise2...]
});
```

| 参数 | 说明 |
|---|---|
| **environment**（可选） | **把应用环境配置传进 JS 应用的主要手段**。用于传递**通常必须来自服务端配置**的数据：**环境域名（environment domain names）、第三方服务的应用 ID、CDN URL 等** |
| **pageData** | 用于**在页面加载时**向应用注册 **bootstrapped data（引导数据）** |
| **beforeRender** | **一列 promise，必须全部完成后渲染阶段才开始** |

- **environment 的两种服务端来源方式**：**① 用 Ajax 加载 ② 用内联 script 包含在 HTML 里**。
- **beforeRender 的典型用例**：许多应用需要 **i18n 翻译先加载完，才允许任何模块渲染**。把 i18n promise 加进应用的 beforeRender 队列 → 推迟 render 直到翻译加载完。
- **收益**：**使用 beforeRender 可以预防棘手的竞态条件（race condition）bug**，并在你需要**一种有保证的方式在模块渲染前处理任务**时提供利落的方案。

> [!warning] beforeRender 的放大风险（原文 tip）
> **小心全局的 beforeRender 队列。你往里加的每一项都会累加「队列中某个东西会失败」的可能性**，这可能**显著延迟甚至阻塞**你的应用渲染。
> **如果你要等的东西只影响单个模块，就把等待逻辑隔离在那个模块里。**

**构建一个典型 Tinyapp 模块的三步**:

```javascript
// 1. Require Tinyapp:
var app = require('tinyapp');

// 2. Provide an API / 3. Export your module:
var app = require('tinyapp'),
  hello = function hello() {
    return 'hello, world';
  },
  api = {
    hello: hello
  };
module.exports = api;
```

> [!tip] 简化建议（原文，含一条通用原则）
> 这个刻意的例子其实还能再简化：
> - **既然它并不真的用到 tinyapp，就不需要 require 它**
> - **既然它只导出一个函数（对很多模块来说这其实是个相当好的主意），它可以直接写成 `module.exports = function hello() { ...`**
>
> **任何标准的 node 风格模块都能当 Tinyapp 模块使用** —— 但 Tinyapp 提供了一些你会经常用到的工具与好处。

##### Registration, loading, and rendering（p117）

- 若你需要在渲染前异步取数据，**Tinyapp 通过尽早发起你的异步调用来加速**。
- **模块初始化被拆成两个阶段：`load` 与 `render`。**
- 场景：**你想在页面还在加载时就异步取数据，以便尽早开始渲染** → **这能加快感知的页面加载时间（perceived page-load times）**。
- 解法：**在 load 时发起异步取数，让它尽可能早地开始下载** —— **在 DOM ready 之前、在页面处理完所有 HTML/CSS/JS 之前**。
- 因为加载是异步的，**它只会在 load 阶段引入几毫秒的延迟**，但**它会在后台完成大部分工作，而浏览器继续并行处理页面其余部分**。

> [!note] 何时**不该**用 early load hook（原文建议）
> 若你有**对页面主要目的而言是次要的**数据，并且**等到 DOM ready 之后再取也行**，那就**让页面正常加载，并在 render 步骤取数据**，而不是用 early load hook。
> 收益：**减少页面加载时必须处理的请求数（消除延迟开销）**，并有望**改善应用的感知性能**。

```javascript
app.register({
  load: load,
  render: render
});
```

**`render()` 被调用的三个前提（必背）**:

1. **`load()` 返回的任何 promise 都已 resolve。** 例：若你从 `load()` 返回一个 jQuery Ajax promise，它会等到 Ajax 取数完成。**所有 jQuery Ajax 调用都返回兼容的 promise。**
2. **所有 `beforeRender` 回调都已触发**（见 p102 "Getting started"）
3. **DOM 已可被操作（The DOM is ready to be manipulated）**

- **Registration 是可选的。若你不需要它提供的任何特性，就不必用它。**

```javascript
var
  app = require('tinyapp'),
  view = require('./view'),
  data,
  load = function load() {
    var url = 'http://api.bandsintown.com/artists/' +
      'Skrillex.json?api_version=2.0&amp;app_id=YOUR_APP_ID';
    whenLoaded = app.get(url);
    whenLoaded.done(function (response) {
      data = response;
    });
    return whenLoaded.promise();
  },
  render = function render() {
    view.render(data);
  };
app.register({
  load: load,
  render: render,
});
module.exports = api;
```

> [!warning] `load()` 的两条禁令（原文 tip）
> 1. **尽量不要在 `load()` 里做任何阻塞的事。** 例：你可能想取完成页面渲染所需的数据 —— **但如果你要加载一个很大的集合，并需要遍历它做数据处理，把数据处理步骤留到 `render()` 时**，那时你不会阻塞页面渲染流程。
> 2. **"It's not safe to manipulate the DOM at all in your `load()` function."**

> [!info] 原文代码瑕疵标注
> - `whenLoaded` **未用 `var` 声明**（隐式全局）
> - URL 里出现 **`&amp;`**（HTML 实体），在 JS 字符串中应写作 `&`
> - 末行 `module.exports = api;` 中的 **`api` 在此代码段中从未定义**
> 如实标注，不替它圆过去。

#### Events（p120）

- **事件 = 在不同应用模块或组件之间通信的一种方法**，用于实现**松耦合、异步通信、进程间通信**，或以上任意组合。
- 例：**浏览器环境是事件驱动的** —— 它向用户呈现 DOM 元素（按钮、表单输入），然后**通过触发事件来响应用户输入**，供应用监听和处理。
- 本节覆盖**定义与使用你自己的自定义事件，独立于 DOM**（若需要复习响应浏览器 DOM 事件，查 **Mozilla DOM Reference**）。

> [!tip] 事件的心智模型（原文 tip，本章最有价值的一条）
> **为了让模块彼此解耦，把事件想成「已经发生了什么的报告（reports of what has happened）」，而不是「接下来应该做什么的命令（commands）」，会有帮助。**
> **其他模块可以监听它们关心的事件，并自行决定下一步做什么。**

##### Event emitters（p120）

- 常常需要提供一个能处理一系列异步通信的方法 API。好方案：**返回一个会 emit 事件的对象**。
- **DOM 元素就是事件发射器**，所以它们能通知你用户输入或其他状态变化。例：**多数元素在用户点击时 emit 一个 click 事件**；**HTML5 video API emit 加载进度、播放位置变化等各种非即时可知信息的事件**。
- **可以创建你自己的事件发射器 API，混入（mix into）任何 JS 对象。一个最小实现可能只有三个方法：`.on()`、`.trigger()`、`.off()`。**
- **Backbone.js 是一个客户端 MV* 库，为 models、views、routers、collections 提供事件发射器。** 若你用 Backbone（它依赖 Underscore），可以这样把任何对象变成事件发射器：

```javascript
_.extend(myObject, Backbone.Events);
myObject.on('my_event', function handle(data) {
  console.log(data);
});
object.trigger('my_event', 'hi'); // logs 'hi'
```

**事件发射器的两个问题（原文）**:

| # | 问题 |
|---|---|
| 1 | **只在事件所属对象上触发事件，缺点是每个监听者都必须被给予该对象的引用。** 在潜在监听者很多的情况下，这种策略**需要太多样板代码，难以维护** |
| 2 | **监听者必须与发射器紧耦合**，这**部分地违背了使用事件的初衷** |

- 绕过办法：**通过事件中介（event mediator）或连接器（connector）把发射器与接收器接起来**。
- **嵌套视图向上通信到顶层时的痛点**：**每一层父子都必须互相注册以中继消息** → **产生大量代码开销，且调试事件传递 bug 会非常痛苦**。

> [!tip] 何时用事件发射器（原文 tip）
> **如果你有一个对象需要通知你的应用关于异步事件（如 incoming push notifications：聊天通知、集合新增条目等），事件发射器可能是正确的方案。**

##### Event aggregators（p121）

- **与事件发射器相对，事件聚合器是一个「从多个来源收集事件并把它们投递给已注册订阅者」的中央对象。这本质上是一种 publish/subscribe 模式。**
- **聚合器消除了「为保持发射器与监听者解耦而需要专门中介」的必要。**

```javascript
// Set up an aggregator on your app object.
var app = {
  bus: _.extend({}, Backbone.Events)
};
// In your logger module, log all invites in the app.
app.bus.on('invite', function handle(inviteData) {
  console.log(inviteData);
});
// Trigger an event when a user invites a friend.
app.bus.trigger('invite', {
  user: 'userId',
  friend: 'friend.email@example.com'
});
```

- **事件聚合器可能极其有用。因为发射器与订阅者都不需要知道对方，聚合器使模块之间实现非常松散的耦合。每一方都只需要一个指向聚合器的引用。**
- 本例中：**发射器与监听者只需要知道 `app.bus` 和 `invite` 事件，就能通信。**

##### Queues and stacks（p121）

- **publish/subscribe 模式的一个缺点：消息一旦广播出去，并不能保证会被处理。**
- **消息队列（message queue）是一种事件中介，它把听到的每条消息记录进一个队列（或栈），留待后续处理。**
- **那份消息日志可以在需要时被永久记录；队列是被主动管理的，因此有可能强制保证「某个监听者确实收到了消息」。**

**摄影师应用例子（理解队列价值）**:

```text
上传照片 → 加入处理队列
        → 一个「照片处理 worker 池」独立地从消息队列拉取作业
        → 处理完发消息回来
        → 其他 worker 接手「分发到各社交网络」步骤
```

- **收益：处理 worker 可以独立于分发 worker 进行扩展（scale independently）。**
- **现成方案**：**Kestrel**、**Amazon Simple Queue Service (**SQS**)**。

##### Choosing the right event model（p122）

- **"In reality, no single event model provides a complete solution to event management."** —— **考察一堆不同的事件模型然后只为你的应用选一个，是没有意义的。多数 web 应用最终需要多于一种。**

| 用例 | 推荐模型 |
|---|---|
| **处理异步行为的可复用库** | **event emitter** |
| **models、views、日志系统、分析系统等之间的通信**（把耦合降到最低有利） | **event aggregator** |
| **独立可伸缩、可部署的应用 tier 之间的可靠通信** | **message queue** |

- 延伸阅读：**Martin Fowler** 关于 **Event Aggregator、Observer Synchronization、Event Sourcing** 的写作。
- 原文自评：这个指南**只触及了可能的消息传递模式的表面**，有意只聚焦在**几乎每个超过几千行代码的应用都会用得上**的最常见模式。

##### Events by example（p122）

- 为了更好理解最常见的消息传递模式如何配合，重访第 4 章引入的 **guest-list 应用**。
- **核心思路：把呈现关注点与数据管理/领域逻辑关注点分开。**Backbone.js** 可以帮你一把** —— 把常见数据管理任务封装进 **models 与 collections**，把显示与 UI 关注点封装进 **views**。
- **所有 `Backbone.Model` 实例都是事件发射器。当一个 model 属性变化时，它 emit 一个 `change:<attribute>` 事件**，其中 `<attribute>` 是变化的属性名。
- **由于你想把变化通知给 view，而又不想把 model 与 view 紧耦合（反之亦然），你会想让 model 监听自己的 change 事件，并在 app 级别重新广播（rebroadcast）它。**
- **view 可以监听 app 级别的 changed 事件，并通过更新变化的那个列表项来响应。**
- （Example 5-1 从此处开始 —— 见本笔记后续段落。）

**Example 5-1. guestmodel.js（原样保留）**:

```javascript
var Model = require('backbone-browserify').Model,
  app = require('./tinyapp'),
  // Set the checkedIn attribute on the model.
  toggleCheckedIn = function toggleCheckedIn() {
    this.set('checkedIn', !this.get('checkedIn'));
  },
  delegate = function delegate() {
    var sourceId = this.get('id');
    // Listen for toggled event, sent from the view.
    // sourceId is used to filter the event. The model
    // does not need to know where the event comes from,
    // only which item was clicked.
    app.on('toggled-checkedin', sourceId,
      toggleCheckedIn.bind(this));
    // Relay the change event so the view can listen for it
    // without knowing anything about the model.
    this.on('change:checkedIn', function (item) {
      // Send a shallow copy of the list item as the
      // message payload. Make sure the new checkedIn
      // state is easy to access.
      var event = app.extend({}, item, {
        sourceId: this.id,
        checkedIn: item.get('checkedIn')
      });
      // Broadcast the message on the aggregator.
      app.trigger('changed.checkedIn', event);
    }.bind(this));  
  },
  // The collection expects a Backbone.Model constructor.
  api = Model.extend({
    initialize: delegate,
    toggleCheckedIn: toggleCheckedIn
  });
module.exports = api;
```

**`sourceId` 机制（Tinyapp 的原创概念，值得记）**:

```javascript
app.on('toggled-checkedin', sourceId,
  toggleCheckedIn.bind(this));
```

- **Tinyapp 给事件监听加上了 `sourceId` 的概念。**
- 思路：**你用「你所谈论的那个对象的 ID」来增补（augment）你触发的事件对象。当你监听该事件时，你可以传入该对象的 ID，以过滤掉任何在该事件对象上不带该 `sourceId` 的事件。**
- **这可以在应用框架层或事件库层处理。** Tinyapp 里对 `events.on` 的包装大致是这样（原样保留）:

```javascript
function on() {
  var args = [].slice.call(arguments),
    type = args[0],
    sourceId = args[1],
    callback = args[2];
  // If there's no sourceId, just pass this through
  // to the event emitter.
  if (args.length <= 2) {
    events.on.apply(events, arguments);
  } else {
    // Otherwise, filter out any events that don't match
    // the expected sourceId.
    events.on.call(events, type, function (event) {
      if (event.sourceId === sourceId) {
        callback(event);
      }
    });
  }
}
```

- **类似策略**：**给事件加命名空间（namespacing events）**，以及**为不同关注点创建独立的 channel（aggregator）**。

> [!warning] 作者自陈踩过的坑（原文 tip）
> **无论你偏好哪种事件通信机制，小心不要直接引用其他模块（包括通过 channel 和 namespace）。如果模块知道如何彼此直接通信，那就违背了松耦合的初衷，你还不如直接给它们一个彼此的句柄。**
> **我自己掉进去过的一个常见陷阱：用模块的命名空间作为事件的命名空间。这样做让每个需要监听的模块都按名字知道了发出事件的模块。**

**Example 5-2. guestlistcollection.js**:

```javascript
var app = require('./tinyapp'),
  Model = require('./guestmodel'),
  Collection = require('backbone-browserify')
    .Collection.extend({
      model: Model
    }),
  create = function create(models) {
    models = models || app.pageData.guestList;
    return new Collection(models);
  },
  api = {
    create: create
  };
module.exports = api;
```

- collection 现在没做太多事（以后用来增删客人）。**它只拿到一个 model 构造函数的句柄，用来实例化新的列表项。`create` 方法只是 collection 实例化的一层薄包装。**

**Example 5-3. guestlistview.js（原样保留）**:

```javascript
var app = require('./tinyapp'),
  // Assign Backbone.View to the View var.
  View = require('backbone-browserify').View,
  $ = app.$,
  checkedinClass = 'icon-check',
  listClass = 'dropdown-menu',
  guestClass = 'guest',
  // Rebroadcast DOM click events on the app event
  // aggregator.
  relayClick = function relayClick(e) {
    // Get the ID from the element and use it to
    // namespace the event.
    var sourceId = $(this).attr('id'),
      event = app.extend(e, {
        sourceId: $(this).attr('id')
      });
    app.trigger('toggled-checkedin', event);
  },
  delegate = function delegate() {
    // Delegate all click events to the parent element.
    this.$el.on('click', '.' + guestClass, relayClick);
    // Listen for changed events from the model
    // and make sure the element reflects the current
    // state.
    app.on('changed.checkedIn', function changeHandler(event) {
      var id = event.id;
      // Select the right list item by ID.
      this.$el.find('#' + id)
        .toggleClass(checkedinClass, event.checkedIn);
    }.bind(this));
  },
  render = function render(guestlist) {
    var $el = this.$el;
    $el.empty();
    // Loop over the passed-in guest models and render
    // them as li elements.
    guestlist.forEach(function (guestModel) {
      var $guest;
      guest = guestModel.toJSON();
      $guest = $('<li class="' + guestClass + '" ' +
        'id="' + guest.id +'">' +
        '<span class="name">' + guest.name +
        '</span></li>');
      $guest.appendTo($el);
    });
    return this;
  },
  // Define the backbone view.
  GuestlistView = View.extend({
    tagName: 'ol',
    id: 'guestlist-view',
    className: listClass,
    initialize: delegate,
    render: render
  }),
  // Expose a factory function.
  create = function create() {
    return new GuestlistView();
  },
  api = {
    create: create
  };
module.exports = api;
```

- **类似于 model 中继自己的事件，view 监听 DOM 事件并在 app 事件聚合器上中继它们**，以便其他模块（如 models 或 click loggers）能监听。**特别注意 `delegate()` 与 `relayClick()` 两个函数。**

> [!note] guest-list 的完整消息流（复习时默写这条链）
> ```text
> ① view: DOM click  → app.trigger('toggled-checkedin', {sourceId})
> ② model: app.on('toggled-checkedin', sourceId, toggleCheckedIn.bind(this))
>          → this.set('checkedIn', !get('checkedIn'))
> ③ model: this.on('change:checkedIn') → app.trigger('changed.checkedIn', event)
> ④ view: app.on('changed.checkedIn') → $el.find('#'+id).toggleClass(checkedinClass, ...)
> ```
> **model 不需要知道事件来自哪里，只需要知道哪个条目被点了；view 不需要知道 model 的任何事。**

> [!info] 原文代码瑕疵标注
> `render()` 里 `guest = guestModel.toJSON();` —— **`guest` 未用 `var` 声明**（隐式全局）。另：第 ② 步里 `toggleCheckedIn.bind(this)` 中的 `this` 在 `delegate()` 内指向 model 实例，依赖 `.bind()` 才能在回调中保持（呼应第 2 章 p37 的事件处理器 `.bind()` 用例）。

#### Model View Controller/MV*（p128）

- **MVC (Model View Controller) 是一种用于管理「呈现逻辑」与「业务领域逻辑」分离的架构。**

| 角色 | 定义（原文） |
|---|---|
| **Model** | **应用状态，以及操纵与检索状态的方法。通常有一种机制在 model 状态变化时通知观察中的 views。可以有多个 view 监听同一个 model。** |
| **View** | **被绘制到屏幕上的 UI。它通常监听 model 以便在状态变化时更新 UI，有时也监听 controller 以便处理不影响业务领域的呈现变化（如滚动、显示/隐藏 UI）。** |
| **Controller** | **用户交互逻辑。它响应用户请求更新 model。在某些 MVC 解释中，它负责实例化 model 与 view，并在它们之间接上事件监听器。多数服务端 web 框架的 controller 把进入的请求路由到 action，由 action 操纵 model 并把更新后的 view 提供给用户。** |

> [!info] 建议复习原书图表：第 128 页 - 图 5-1 MVC
> 核心结论：**Model 管状态与领域逻辑、View 管呈现、Controller 管用户交互并把请求翻译成对 model 的更新**；**model 变化时通知 view**，依赖方向是单向的。这是本章所有 MV* 变体的参照基准。

**为什么浏览器里会偏离 MVC**:

- **在浏览器中，DOM 里的每个元素恰好也是一个事件发射器，且大部分自身逻辑内建** → **在 view 里直接处理多一点输入似乎很自然**（而不是像 MVC 常见那样交给 controller）。
- **于是冒出若干略微偏离 MVC 架构的替代方案，常被统称为 MV*。**
- **通常会有 model 与 view（或类似物）的概念，而 controller 的许多职责被挪到其他组件。**
  - **UI 逻辑通常主要移进 view**
  - **领域逻辑大部分移给 models**
  - **现代 web 应用中的 controller 常常被削减成简单的 router**

**三个 MV* 库的具体对比（必背）**:

| 库 | 模式 | 关键特点 |
|---|---|---|
| **[[AngularJS]]** | 类似 MVC | **view 承担了大量原本可能由传统 controller 处理的 UI 交互任务（称为 directives）**；**controller 处理领域逻辑与跟 models 的交互**，models 通过 **scopes**（简单数据结构）绑定到 views。**若你信奉 "fat models, skinny controllers"，Angular 的 controller 会让你想起其他 MVC 实现里的 models。它们通常提供或消费一组相关服务。** |
| **Riot.js** | **MVP（Model View Presenter）**，**与 Angular 截然相反** | **model 只包含业务领域逻辑：状态与操纵状态的服务。view 严格是 HTML 与 CSS。模板零逻辑。HTML 无任何自定义扩展。presenter 同时监听 model 与 view 并响应事件。** → 这是 MVP 的一个分支，称为 **passive view（被动视图）**。**极其简单，并反映在体积与性能上** —— **minified 且 gzipped 后不到 2 k**；**模板引擎显著优于流行竞品**；**API 表面积小到你可以一次坐着就掌握它** |
| **Backbone.js** | MV*（**最流行**） | **和 Angular 一样，Backbone 把你在 controller 中会找到的大部分东西委托给 view 与 router。它定义 View、Model、Collection、Router 构造函数**，而不是 models/views/controllers 加上一种自以为是的缝合方式。**你被期望用每个构造函数上都有的 `.extend()` 方法来子类化它们。** |

> [!warning] Backbone `.extend()` 的坑（原文警示，直接呼应第 3 章）
> **Backbone 的 `.extend()` 方法创建的是经典风格的继承层级，附带所有随之而来的陷阱。我见过几个项目因过度依赖 Backbone 的 `.extend()` 继承而陷入麻烦。**
> **小心从子类再子类化。相反，试着把典范原型（exemplar prototypes）与 mixins 传给 `.extend()`，以促进代码复用。**
> （见 p48 "Classical Inheritance Is Obsolete" 与 p53 "Prototypes"。）

- **Backbone 对如何缝合各个部件并不十分 opinionated**，但你在外面看到的多数示例**把大量责任给了 view** —— view 通常**实例化并持有 collections、models 或两者的引用**。典型布局见图 5-2。

> [!info] 建议复习原书图表：第 129 页 - 图 5-2 Backbone
> 核心结论：**默认的 Backbone 缝合方式让 view 直接持有 model/collection 的引用**（实线直接引用），耦合较高 —— 这正是下一张图要改进的起点。

**Backbone 四件套职责**:

| 组件 | 职责 |
|---|---|
| **Backbone.Router** | 让你**在用户选择不同 view 时更新地址栏**，或**创建在用户导航到某 URL 时触发的 action**。**这是服务端 controller 的主要职责，因为 URL 通常是用户与服务端应用通信的唯一方式 —— 但在客户端应用中并非如此。** |
| **Backbone.View** | **封装 view 逻辑**，例如如何与何时显示信息。**Views 通常监听 DOM 事件，把它们翻译成某种预期动作，然后 emit 出 model 可以订阅的事件。** |
| **Backbone.Model** | **封装状态与业务逻辑。状态变化时 emit 出 views 可以订阅的事件。** |
| **Backbone.Collection** | **一个极其有用的抽象，提供一种受管理的方式处理 model 集合**，并**带有 **Underscore.js** 的许多函数式方法**，可用于**查询、过滤、排序**你的集合。 |

> [!warning] 常见滑坡（原文 tip，第 5 章最重要的实践警告之一）
> **经常见到 views 直接更新 models、collections 和 routers，但一旦这么做，就是个滑坡（slippery slope）。**
> **开发者常常开始困惑，把过多业务逻辑放进 view** → **破坏关注点分离** → **导致代码重复，以及跨多个需要共享相同业务规则的 view 的难找 bug**。
> 正解：**views 应该只管理呈现关注点，并触发其他模块可以监听的事件。**

**用事件聚合器缝合（图 5-3，推荐做法）**：

- 如事件示例中所见，**有替代的方式来缝合 Backbone 的工具**。例：**你可以把大部分通信通过事件聚合器路由，以把耦合降到最低**。

> [!info] 建议复习原书图表：第 130 页 - 图 5-3 Backbone with event aggregator
> **实线 = 直接引用；虚线 = 事件监听器。**
> 核心结论：**用聚合器后你不需要很多直接引用，模块耦合大大降低**。四方分工：
> - **Views**：监听状态变化与 view 选择事件，**emit 用户动作事件**
> - **Router**：监听用户的路由选择，**emit route-change 事件**
> - **Collections**：监听 add / remove 事件，**并中继来自 model 的 change 事件**
> - **Model**：监听 UI 输入变化，**emit change 事件**

- 这是示例里你会看到发展的模式，**但肯定不是在浏览器中处理关注点分离的唯一方式**。
- **还有许多其他 MV* 替代方案，包括 **MVVM** 和 RVP** —— 作者把它们的差异留给你和 Google。
- > [!note] 万变不离其宗
  > **"The important thing to understand is that all of them exist to allow the separation of presentation logic and business-domain logic. In short, your business logic should not be mixed in with your presentation logic and vice versa."**
  > 可在 **TodoMVC.com** 探索各种库与框架。

#### Presentation and DOM Manipulation（p131）

- **Backbone 中 view 的主要目的是把应用界面呈现给用户并对用户输入作出反应。因此每个 Backbone view 都应该与某个 **DOM** 关联。Backbone 用 `.el` 与 `.$el` 属性处理这种关联。**
  - **`.el` = 对 view 根元素的直接引用**
  - **` .$el` = 该 view 元素的一个缓存的 jQuery 或 Zepto 对象**

**Example 5-4. Creating a Backbone view**:

```javascript
// Define the backbone view.
GuestlistView = View.extend({
  tagName: 'ol',
  id: 'guestlist-view',
  className: listClass,
  initialize: delegate,
  render: render
}),
```

| 构造规则 | 说明 |
|---|---|
| 指定了 tagName / className / id / attributes | **Backbone.View 会用这些参数构造 `this.el`** |
| 未指定 `tagName` | **它会创建一个 `div`** |
| 想挂到已存在的元素 | **给 `.el` 传值** |

##### View events

- **Backbone 让你传入一个 events hash 来声明式地指定事件处理器。hash 的形式：`{ 'eventName selector': 'callback' }`。**
- **若 `'callback'` 是字符串，它会映射到 view 对象上同名的方法。你也可以传内联函数或函数引用。**
- **Backbone 使用 jQuery 的 `.on()` 方法，并默认把事件委托到 view 的根元素（`this.el`）。若省略 selector，根元素就是目标元素。**

> [!warning] code smell
> **"Leaving off the selector is probably a code smell. Could you be delegating events to a parent element instead?"**

##### Event delegation（p132）

- **事件委托 = 把来自多个来源的事件聚合到单一的事件处理机制的过程。**
- 常见场景：**遇到共享相同事件处理器的大型集合，却为集合中每一项分别挂不同的监听器。**

**反面示例（item 级 view + 每次重渲染）**:

```javascript
render = function render(data) {
  var $el = this.$el;
  // Prevent memory leaks in rerender cases.
  $el.off('click.' + this.className);
  $el.empty();
  processTemplate($el, data);
  // Reattach listener.
  $el.on('click.' + this.className, handleClick);
  return this;
};
```

- 这**本质上等价于**在一个假想的 guests `View.extend()` 里传这样的 events hash：
```javascript
events: {
  'click': handleClick
}
```
- **注意：Backbone 会自动用 jQuery 的 `.on()` 委托。但把这样的 hash 传进 item 级 view 会抵消这个能力** —— **相反它会为每个列表项各接一个 click 处理器。**

**这种方案在两方面拖慢应用**:

| # | 影响 |
|---|---|
| 1 | **初始化更慢** —— 因为**必须为每个事件处理器、每个条目执行额外的接线** |
| 2 | **消耗更多内存** —— **尤其若你选择用内联方式指定事件处理器；那样每个条目实际上都会有该事件处理器函数的一份独立副本** |

> [!warning] 内存泄漏（原文）
> **你应该知道，如果你把事件处理器绑定到动态集合中的每一项，可能会泄漏内存。**
> 例：**若你有一个使用 infinite scroll（无限滚动）技术的集合，你需要把滚出视口的元素从 DOM 中移除，以防浏览器性能问题或崩溃。你必须记得在把条目从 DOM 移除时移除事件监听器。**
> **Backbone views 有一个 `.remove()` 方法，它会同时移除 **DOM** 监听器并停止该 view 监听来自其他对象的事件。**

**改法：把事件委托交给 Backbone 的 events hash**:

```javascript
// From the delegate() function:
// Delegate all click events to the parent element.
this.$el.on('click', '.' + guestClass, relayClick);
```

→ 从 `delegate()` 里抽出来，让 Backbone 处理：

```javascript
// Define the backbone view.
GuestlistView = View.extend({
  tagName: 'ol',
  id: 'guestlist-view',
  className: listClass,
  initialize: delegate,
  render: render,
  // Add the handler to the view object:
  relayClick: relayClick,
  // Let Backbone handle the event delegation:
  events: {
    'click .guest': 'relayClick'
  }
}),
```

| 收益 | 说明 |
|---|---|
| **监听器数量** | **每种行为只需挂一个监听器**，而不是「每种行为 × 每个列表项」各挂一个 |
| **重渲染** | **不必担心在需要重新渲染某个列表项时移除再重挂监听器** |
| **总评** | **"In short, less code to write, and less risk of memory leaks."** |
| **Bonus（可测性）** | **当你把事件处理器暴露在 view 对象上时，它们更容易被单元测试** —— **你不必想出如何模拟事件才能调用这些处理器** |

> [!note] **"Keep in mind that events are a part of the API surface area, and event handlers should be tested, just like public methods."** —— 事件是 API 表面积的一部分，事件处理器要像公开方法一样被测试。

> [!warning] 子视图情形（原文 tip）
> **如果你把列表项实现成 subviews，你仍然需要记得在该项滚走时调用它的 `.remove()` 方法，因为你仍需停止该 view 监听 Backbone 事件。**
> **如果你接了任何其他类型的事件监听器（如 app 级事件聚合器），你也应该记得移除那些监听器。**

##### Templates（p134）

- **模板帮助把「显示结构」关注点与「逻辑」分离。模板定义 UI 的结构，并指示数据应被注入到哪里。**
- **模板可以用许多不同的数据复用。模板处理器把数据与模板结合，产出将被渲染到屏幕的 DOM 输出。**

> [!warning] 模板里别写逻辑（原文 tip，措辞很重）
> **模板语言常常支持有限的逻辑，如 if/else 语句。我建议你抵制使用它们的诱惑，因为它们违背了「把 DOM 结构与逻辑关注点分离」的目的 —— 你的逻辑只是搬到了别处。**
> **"Even worse, your logic lives in two places, and it's even harder to find the source of bugs."**

**常见模板引擎选项**：**Jade、Mustache、Haml、EJS、Plates、Pure**。

| 引擎 | 特点 |
|---|---|
| **Plates**（一个 Flatiron 库）与 **Pure** | **提供用纯 HTML 写模板的能力，完全不混入专门的 DSL**。**数据在 JS view 层通过 CSS 风格的选择器关联** |
| **Underscore（Backbone 依赖它）** | **恰好包含一个简单的模板引擎**。为简单与熟悉起见，示例里用它 |

**Before → After（把 HTML 从 JS 字符串里拿出来）**:

```javascript
// Before:
'<li class="' + guestClass +
  '" ' +  'id="' + guest.id +'">' +
  '<span class="name">' + guest.name +
  '</span></li>'
```

```html
<!-- After: -->
<li class="<%= guestClass %>" id="<%= id %>">
  <span class="name"><%= name %></span>
</li>
```

- **更好的是：既然它不再用 JS 字符串表达，很明显它根本不属于 JS view 层。对于这么小的模板，直接把它嵌进页面的 HTML 里也没坏处**，可以用 `<script>` 标签：

```html
<script id="guest" type="text/template">
  <li class="<%= guestClass %>" id="<%= id %>">
    <span class="name"><%= name %></span>
  </li>
</script>
```

> [!tip] 模板放哪（原文）
> **除非很小（几行），多数模板应放在专门的文件里。你可能想把它们与对应的 view 在目录层级中分组。**
> **你可以用一个构建步骤把模板拉进你的 HTML；或者对于很少用到的模板，按需通过 [[Ajax]] 取。**

**接入 Underscore 模板工具（Browserify 场景）**:

```javascript
// Assign Backbone.View to the View var.
View = require('backbone-browserify').View,
// Grab the template utility from Underscore.
template = require('underscore').template,
```

```json
"underscore": "*",
```

```
$ npm install
```

- **如果你用的模块系统不污染全局命名空间，你需要显式 require Underscore 才能访问模板工具。若你只是单独引入 Backbone，用 Underscore 的方法不需要做什么特别的事 —— 直接用 `_.template()` 即可。本例中 Browserify 不会把依赖泄漏进全局命名空间，所以你需要 require 它。**
- **Underscore 让你把 HTML 模板编译成一个可执行函数，以加速模板处理。你可以在 `render()` 函数靠顶部做这件事，这样就不必为每个被渲染的客人都调用一次。**

**Example 5-5. render() with template（原样保留）**:

```javascript
render = function render(guestlist) {
  var $el = this.$el,
    // Compile the guest template.
    guestTemplate = template($('#guestTemplate').html());
  $el.empty();
  // Loop over the passed-in guest models and render
  // them as li elements.
  guestlist.forEach(function (guestModel) {
    var guest;
    // Build the data object to pass into the template.
    guest = guestModel.toJSON();
    // Add the guestClass to the data object.
    guest.guestClass = guestClass;
    // Process the template data and append the output to the
    // list element.
    $el.append(guestTemplate(guest));
  });
  return this;
}
```

- **记得跑 grunt 重新构建项目文件，或设置一个 grunt watch 任务在文件保存时构建。测试应该会再次通过。**
- > **"Having the lint and unit test tasks set up makes it easy to refactor like this with confidence, because you'll catch any mistakes early."**
  > —— 这是第 4 章那套 `lint → browserify → qunit` 流水线的回报时刻。

##### Web Components（p136）

- **Web Components 是一种用 JS、HTML、CSS 创建可复用组件与 widget 的新标准方式。这些新标准目前缺乏广泛的浏览器支持，但可能很快改变我们为 JS 应用编写可复用组件的方式。**

> [!note] 一句话公式
> **Shadow DOM + custom elements = Web Components.**

**Shadow DOM**:

| 特性 | 说明 |
|---|---|
| 封装 | **允许你隐藏一个全新的文档上下文，包括 HTML、CSS、JavaScript** |
| 隔离 | **与主文档完全封装**；**有自己的文档根（称为 shadow root）**，**并且未来可能还有自己的 JS 执行上下文** |
| CSS | **几乎不受父页面 CSS 的影响（minimally affected）** |
| 类比 | **DOM 封装特性对任何用过 iframe 做封装的人应该都很熟悉** |
| 调试 | **你的 shadow DOM 可以由许多其他 HTML 元素组成，但除非你在调试器（如 Chrome Developer Tools）里专门启用 shadow DOM 查看，否则它们在 DOM 树中不可见** |

**Custom tags（自定义标签）**:

- **自定义标签是 Web Components 的一个重要方面，让你简化 DOM 并写出更语义化的 HTML。**
- 例：**若你需要一个旋钮 widget，你可以创建一个叫 `<x-knob>` 的组件，它比 `<div class="knob">` 好读得多。**
- **自定义标签可以使用**原型继承**来继承其他标签的属性。你可以通过共享 `<input>` 的原型并设置一些默认属性（例如选择 `type="range"`）来简化 `<x-knob>` 的创建。**
- **用新的 **DOM** 方法 `document.register()` 来定义元素。**

**Example 5-6. document.register()（Mozilla Web Components 的 polyfill，原样保留）**:

```javascript
document.register('x-knob', {
  'prototype': Object.create( (window.HTMLInputElement ||
    window.HTMLSpanElement || window.HTMLElement).prototype ),
  'lifecycle': {
    created: function(proto) {
      this.type='range';
      console.log('x-knob created', this);
    },
    inserted: function() {
      console.log('x-knob inserted', this);
    },
    removed: function() {
      console.log('x-knob removed', this);
    },
    attributeChanged: function(attr, value) {
      console.log('x-knob attributeChanged', this, attr, value);
    }
  }
});
```

**实例化**:

```javascript
var knob = document.createElement('x-knob');
```

**Example 5-7. Custom tag tests（原样保留）**:

```javascript
$(function () {
  test('document.register()', function () {
    equal(typeof document.register, 'function',
      'Should exist.');
  });
  test('document.createElement("x-knob")', function () {
    var knob = document.createElement('x-knob');
    ok(knob.getAttribute,
      'should produce a custom element.');
  });
  test('x-knob inheritance', function () {
    var knob = document.createElement('x-knob');
    ok(knob.checkValidity,
      'should inherit from input element.');
  });
  test('x-knob input type', function () {
    var knob = document.createElement('x-knob');
    equal(knob.type, 'range',
      'should have type="range".');
  });
});
```

**社区争议（Ian Hickson 的反方意见）**:

- "As exciting as all this is, it's still bleeding edge."
- **社区对此机制存在分歧，争论说如果走这条路，我们会失去社区一直努力推动的很多语义含义（semantic meaning）。**
- **Ian Hickson 的论证**：
  > **"Wouldn't it be better to add a new attribute so that we can preserve the semantics of existing elements? For example: `<input is="knob" type="range">`."**
- **两个明显的反驳**：
  1. **流行的标签会成为语义 vernacular（通用语）的一部分，agent 会开始识别它们**，就像它们识别许多元数据格式的语义、以及许多构建在原生 HTML 之上的语义扩展一样。
  2. **许多自定义元素并不会有「其语义值得借鉴」的有意义的基础元素。**
- **现状（写作时）：若你想要可靠的跨浏览器支持，这些特性都还不能用于生产。Mozilla 创建了一个 custom tag polyfill 可供今天做非生产用途的实验。**

**Polymer（Google）**:

- **最近 Google 一直在努力做 Polymer，它看起来维护更活跃、更时新、更完整。**

| 层 | 内容 |
|---|---|
| **Polymer Platform** | 提供 polyfills：**custom elements、shadow DOM、HTML imports、pointer events（鼠标/笔/触屏的硬件无关指针输入）、web animations** |
| **Polymer Core** | 在 Polymer Platform polyfills 之上构建 API，**提供语法糖让 web components 更好用** |
| **Polymer Elements** | 构建在 Polymer Platform 与 Polymer Core 基础层之上的**可复用自定义元素库** |

- **写作时 Polymer 仍处于 alpha（实验状态，可能引入 breaking changes）。但它是非常有前途的开端，可能很快达到生产可用。**

### Server-Side Concerns（p139）

- **曾经服务端做很多工作，但在 JS 应用的世界里那个时代已经过去。许多当前 JS 应用把大部分渲染与业务逻辑推迟到客户端。**
- **对多数应用，服务端看起来大概是这样（3 项）**:
  1. **RESTful 或 REST-like API**
  2. **静态文件服务器**
  3. **一个为初始页面加载预注入数据的单页 index 路由**（**如果你把页面数据推迟到后续的 [[Ajax]] 请求，这一项可以用静态文件服务器替代**）

#### Getting Started with Node and Express（p139）

**Node 的 8 个吸引人的特性（必背）**:

| # | 特性 |
|---|---|
| 1 | **A fast JavaScript engine (built on V8)** |
| 2 | **Asynchronous by default philosophy (nothing should block)** |
| 3 | **Event-loop design (much like the browser environment)** |
| 4 | **Networking as a first-class citizen**（**用几行代码就能创建可用于生产的服务器**） |
| 5 | **A highly usable streams API** |
| 6 | **A large, rapidly growing developer community** |
| 7 | **A simple, CommonJS-based module solution that guarantees module encapsulation**（**你的 `var` 声明被限制在模块作用域内**）（见 p82 "Node-Style Modules"） |
| 8 | **A developer-friendly package management system with thousands of open-source packages to choose from** |

- **如果你习惯了允许阻塞 IO 与每连接单线程（便于状态管理）的服务端环境，其中一些特性可能需要适应。但你会发现非阻塞请求/响应循环带来的惊人性能提升完全值得学习成本。**
- > [!note] **"Don't underestimate the value of the asynchronous-by-default philosophy. That is the key to Node's incredible performance in production environments."**
- **其他环境让用户排队等待文件加载或网络操作完成；Node 则发出请求后继续接受新连接、执行其他代码路径，而异步事件在后台干活。**
- **进程可能花大量时间等待文件读取与网络请求，尤其遇到错误时。Node 只是一路巡航。这就像从每个路口都有红绿灯的拥堵城市街道，开上了畅通的高速公路。**
- **Node 快并不只是因为 V8 引擎的性能（虽然那也有帮助）—— 它快是因为它不浪费时间等待事情发生。**
- **其他平台也有类似 JS 的性能特征：Twisted Python 与 Tornado。它们快的原因相同。但尽管它们更成熟，也无法与 JS 开发者社区的活跃程度竞争。**
- **Node 自带一个叫 npm 的模块管理方案**：**让你访问一个储备了数千开源包的 registry**，**让你很容易贡献自己的包，或为专有工作使用私有 git 仓库**。**在单个应用里混用开源与专有包很容易。**

##### Installing Node and Express（p140）

```bash
$ curl https://raw.github.com/creationix/nvm/master/install.sh | sh
```

- 作者喜欢用 **nvm** 以便在不同 Node 版本间切换。

```bash
$ mkdir my-first-project
$ cd my-first project
$ npm init
$ npm install --save express
```

- **Express 目前是 Node 最流行的应用框架。易学易用，开发者社区活跃。若你要在 Node 里构建应用，你迟早会用上 Express。**

> [!info] 原文笔误标注
> `mkdir my-first-project` 之后是 `$ cd my-first project` —— **目录名不一致**（下划线 vs 空格）。如实标注。

- **推荐资源**：**Node Bootstrap** 用 Twitter Bootstrap 向新用户展示 Node/Express 社区的一些常见实践。其中包括用 **cluster 模块**管理服务器的多个实例（**利用所有可用 CPU 核心**）的示例。

##### Organizing files in Node（p141）

| 内容 | 位置 |
|---|---|
| 主入口 | `./index.js`、`./server.js`，或根目录的 `./yourentryfile.js` |
| 支撑文件 | `./lib/` |
| 静态 HTTP 文件 | `./public/` |
| Views / templates | `./views/` |
| 命令行可执行文件 | `./bin/` |
| 测试 | `./test/`（或 `./spec/`，"if you're a Jasmine cool-aid drinker"） |
| npm scripts | `./scripts/` |
| 配置 | `./config/` |
| 文档 | `./doc/` |
| 示例 | `./examples/` |
| 性能分析 | `./benchmarks/` |
| 原生 C/C++ 源码 | `./source/` |

- **"It's a good idea to follow the emerging file organization trends in existing, popular Node repositories. That way, anybody familiar with Node should be able to find their way around your repository."** —— **npm repository 本身就是一个好例子。**

##### Node libraries（p142）

| 库 | 用途（原文） |
|---|---|
| **Mout** | Like Underscore/Lo-Dash, stuff that should probably be included in JavaScript |
| **Express** | Web-application framework |
| **Q** | **Promise**s |
| **Qconf** | Application config |
| **Credential** | Safe password hashing |
| **Hogan** | Mustache for Express |
| **Superagent** | Communicate with APIs |
| **Socket.io** | Realtime communications (WebSocket) |
| **Async** | Asynchronous functional utilities |
| **Bunyan** | **日志** |
| **Tape** | Testing |
| **Cuid** | Better than GUID/UUID for web applications |

##### Configuration（p142）

- **不要把配置数据放进你的应用仓库（包括 secrets、文件路径位置、服务器主机名等）。**
- **相反，设置带示例的环境文件，给出合理的默认值（sane defaults）。签入示例，但不要签入实际配置。**
- **"Following this rule of thumb will make deployment/ops support for the app a lot easier."**

```text
# s3.env.example —— 签入这个
S3_KEY=mykey
S3_SECRET=mysecret
```

```bash
$ cp s3.env.example s3.env
```

- **用一个像 qconf 这样的包让环境变量在你的应用中可用。**
- **确保真实的环境文件被加进 .gitignore，以免你意外把它们签入仓库。**

> [!warning] 从浏览器转到 Node 的第一个绊脚石（原文 tip，非常重要）
> **你不能指望你的闭包状态被保留给单个用户。你有应用的单个实例、单个内存池，以及潜在无上限的进入连接数。**
> **状态应该存在数据库里，或作为参数通过函数调用传递。**
> - 例：**Express 应用中每个请求都会有一个对应的 request 对象 —— 那可能是为单个请求/响应周期存放内存状态的好地方。**
> - **单例是存放「为所有请求共享的状态」（如应用配置）的好方式；但除此之外，它们在 Node 应用中通常是 antipattern。**

##### Express（p143）

- **Node 有许多可用的应用框架。其中一个我觉得特别有用的流行框架是 Express。它基本上是一个构建在 Node 的 HTTP 模块与中间件之上的 HTTP 服务器。**

**Create your app**:

```javascript
var express = require('express'),
  // Create app instance.
  app = express();
```

**Routing**:

- **Express 有一个内建的 app router，使用相当简单。首先，请求方法名对应于你用来设置路由的方法** —— **GET 是 `.get()`、POST 是 `.post()`，依此类推**。**要创建能处理任何请求类型的路由，用 `.all()`。第一个参数传路由，第二个参数传函数。**

```javascript
app.get('/', function (req, res) {
  res.setHeader('Content-Type', 'text/plain');
  res.end('Hello, world!');
});
```

```javascript
// 参数匹配
app.get('/:name', function(req, res){
  var name = req.params.name;
  res.send('Hello, ' + name);
});
```

```javascript
// 路由可以是正则表达式
app.get(/(Hugh|Kevin)/, function (req, res, next) {
  var name = req.params[0], // Whitelisted user
    output;
  // Write something to output...
  res.send('Hello, ' + name);
});
```

**Middleware**:

- **中间件 = 接收一个进入的请求、处理它、并把它传给链中下一个中间件的软件。**

```javascript
// Add some data to the request object that your other
// middleware and routes can use.
app.use(function (req, res, next) {
  req.foo = 'bar';
  next();
});
```

```javascript
'use strict';
var express = require('express'),
  // Create app instance.
  app = express(),
  // Use the `PORT` environment variable, or port 44444
  port = process.env.PORT || 44444;
// The new middleware adds the property `foo` to the request
// object and sets it to 'bar'.
app.use(function (req, res, next) {
  req.foo = 'bar';
  next();
});
app.get('/', function (req, res) {
  res.setHeader('Content-Type', 'text/plain');
  // Send the value passed from the middleware, above.
  res.end(req.foo);
});
app.listen(port, function () {
  console.log('Listening on port ' + port);
});
```

```bash
$ curl http://localhost:44444/
bar
```

**错误处理（4 参数中间件，原样保留）**:

```javascript
'use strict';
var express = require('express'),
  // Create app instance.
  app = express(),
  // Use the `PORT` environment variable, or port 44444
  port = process.env.PORT || 44444;
// Some middleware that produces an error:
app.use(function (request, response, next) {
  var bar;
  try {
    // This will throw because `foo` is undefined.
    request.foo = foo.get('bar');
  } catch (error) {
    // Pass the error to the next error handler in the
    // middleware chain. If you forget `return` here,
    // it will continue to process the rest of the
    // function, and probably throw an unhandled exception.
    return next(error);
  }
  // Do something with bar.
});
// Tell express to process routes before it gets to the error handler.
app.use(app.router);
// Error handlers take four parameters. The first is the error.
// Generally, you'll want to add your error handler to the bottom of
// your app.use() stack.
app.use(function (error, request, response, next) {
  // Log the error.
  console.log(error);
  // Send the user a friendly message:
  response.send(500, 'Your request was not handled successfully. ' +
    'Our smartest fix-it guy has already been alerted. ' +
    'Contact us if you need help.');
  // Use setTimeout to give the app time to log and clean up,
  // but shut down ASAP to avoid unintended behavior.
  // Could also use setImmediate() in recent versions of Node.
  setTimeout(function () {
    process.exit(1);
  }, 0);
});
app.get('/', function (req, res) {
  res.setHeader('Content-Type', 'text/plain');
  // Sadly, nobody will ever see this friendly greeting.
  res.end('Hello, world!');
});
app.listen(port, function () {
  console.log('Listening on port ' + port);
});
```

**错误处理的 5 条要点**:

| 要点 | 说明 |
|---|---|
| 签名 | **错误处理器有四个参数，第一个是 error** |
| 位置 | **一般应加在 `app.use()` 栈的底部** |
| 顺序 | **告诉 express 在处理到错误处理器之前先处理路由**：`app.use(app.router);` |
| **`return next(error)`** | **如果这里忘了 `return`，它会继续处理函数剩余部分，并很可能抛出未处理的异常** |
| 收尾 | **用 `setTimeout(...process.exit(1), 0)` 给应用时间记录日志与清理，但要尽快关闭**；**在较新版本 Node 中也可以用 `setImmediate()`** |

**"Let it crash"（必背理念）**:

- **你可以从很多错误中恢复。事实上，有时错误是一种预期中的可能性** —— 例：**远程服务有时不可用，你可以恢复并稍后重试。**
- **但有时你就是得不到想要的答案，且无法恢复。你不想让你的服务器带着未定义状态（undefined state）继续运行。在那些你不容易恢复的错误情形下，尽快关闭进程很重要。**
- > **"Processes crash. Like all things, your server's runtime will expire. Don't sweat it. Log the error, shut down the server, and launch a new instance."**
- **工具**：**Node 的 `cluster` 模块**、**`forever`（npm 上的一个 Node 模块）**，或**各种各样的服务器监控工具**，用来检测崩溃并修复服务。

**Templates（Express）**:

- **Express 自带一些模板处理，但必须配置。你必须告诉 Express 用哪个 view engine 来处理模板，以及去哪里找 views。**
- **首先 require 你的模板引擎。对 Mustache 模板，你可以用 Hogan：`var hulk = require('hulk-hogan');`**
- **多数 Express 设置用 `app.set()` 指定。有四个你应该知道的选项**:

```javascript
// Tell express where to find your templates.
app.set('views', __dirname + '/views');
// By default, Express will use a generic HTML wrapper (a layout)
// to render all your pages. If you don't need that, turn it off.
app.set('view options', {layout: false});
// Tell express which engine to use.
app.set('view engine', 'hulk-hogan');
// Specify the extension you'll use for your views.
app.engine('.html', hulk.__express);
```

```javascript
app.all('/', function (req, res) {
  res.render('index', req.data, function callback(err, html) {
    // Handle error.
  });
});
```

- **你可以省略 callback 参数，那样任何错误都会通过 `next(err)` 在内部传给你的通用错误处理器。如果你传了 callback，那种自动错误处理就不会发生，你应该显式处理错误。**

**静态文件服务器（完整示例，原样保留）**:

```javascript
var express = require('express'),
    app = express(), // Create the express app.
    // Try pulling the port from the environment. Or
    // default to 5555 if no environment variable is set.
    port = +process.env.PORT || 5555;
// .bodyParser() parses the request body and creates the
// req.body object.
app.use( express.bodyParser() );
// .methodOverride() lets you simulate DELETE and PUT
// methods with POST methods. Common boilerplate.
app.use( express.methodOverride() );
// .static() creates a static file server, which looks for
// assets in the /public directory, in this case.
app.use( express.static(__dirname + '/public') );
// app.router handles path routing for express apps.
app.use( app.router );
// Express comes with a default error handler that is
// intended for development use. You'll want to implement
// your own for production systems.
app.use( express.errorHandler() );
app.listen(port, function () {
  console.log('Server listening on port ' + port);
});
```

| 中间件 | 作用 |
|---|---|
| `express.bodyParser()` | **解析请求体并创建 `req.body` 对象** |
| `express.methodOverride()` | **让你用 POST 方法模拟 DELETE 与 PUT 方法。常见样板。** |
| `express.static(dir)` | **创建静态文件服务器** |
| `app.router` | **处理 express 应用的路径路由** |
| `express.errorHandler()` | **Express 自带的默认错误处理器，面向开发用途。生产系统你要自己实现。** |

- 延伸：**Express guide 与 API reference**；**Node manual**（Node API 文档）。

### Conclusion（第 5 章，p148）

**6 条 key takeaways（必背）**:

1. **Think of your application in terms of layers of responsibility.**
2. **Let layer separations inform your decisions about what should be included in each application tier.**
3. **Think about the relationships between modules, layers, and tiers in your application. How will you organize them?**
4. **Be aware when you're passing information between different layers. Which messaging patterns will be most effective for communication?**
5. **Minimize intermodule and interlayer coupling. Use patterns like event emitters and facades to reduce the impact to dependent layers when you change something in another layer.**
6. **Maintain separation between your domain layer (data/business logic) and your presentation layer.**

- 承上启下：**接下来的几章会覆盖几乎每个应用在某个时候都需要处理的一些关注点。对每一个，都试着记住：所描述的功能要如何在「不把用户界面逻辑与业务领域混在一起」的前提下实现。**

---

## 第 6 章 Access Control（p151）

> [!abstract] 本章主线
> **访问控制模型负责授予或限制对资源的访问。它们依赖两件事：① 用户识别（由一个或多个认证方案验证）② 特性授权。**
> 章内路线：**Authentication（Passwords → Credential → 多因子认证 → 联邦与委托认证）→ Authorization（授权应用 → [[OAuth]] 2.0）**。
> 一句话锚点：**在授予访问之前，你需要知道「用户确实是她所声称的那个人」+「该用户是否应该有权访问给定资源」。**

### Authentication（p151）

- **认证 = 确认试图访问系统的用户身份的机制。**
- **流程**：一般通过**在每个请求中传递一个 key（通常称为 access token）**来处理。**服务器验证该 access token 是真实的，并且该用户确实拥有访问所请求资源所需的权限。只有到那时请求才被批准。**
- **授予用户 access token 的方式很多。最常见的是 password challenge（密码质询）。**

### Passwords（p151）

- **密码应该用单向加密哈希（one-way encryption hash）存储**，这样**即使恶意入侵者获得了对用户数据库的访问，他仍然拿不到用户密码**。
- **哈希应该足够长，以阻止来自单台机器的攻击，也阻止来自大型机器集群的攻击。我推荐 512 bits（64 bytes）。**

**威胁背景（原文，数字要记）**:

- **针对 WordPress、Drupal 等流行网站平台易受攻击版本的蠕虫已经很常见。**
- 有一种蠕虫的运作方式：**一旦控制了一个网站并安装其 payload，就把该站点的所有流量招募进一个 JavaScript 僵尸网络，并且（在其他事情之中）利用访客的 CPU 算力去破解那些没有实施此处所述安全预防措施的被盗密码数据库。**
- **今天存在超过 90,000 个节点的僵尸网络。这样的僵尸网络能以每秒 90 亿（nine billion per second）的速度破解 MD5 密码哈希。**

**密码面临的四种常见攻击（必背清单）**:

1. **Rainbow tables**
2. **Brute force**
3. **Variable time equality**
4. **Passwords stolen from third parties**

#### Rainbow tables（p152）

- **彩虹表 = 用被窃取的哈希来查密码的预计算表（precomputed tables）。**
- **一旦坏人拿到用户密码，他们会尝试攻击电子邮件和银行账户等热门服务 —— 这对你的服务意味着非常糟糕的 PR。**
- **今天存在的彩虹表几乎可以发现所有 14 个字符以内的密码。为防止彩虹表盗取密码，用户应选择至少 14 个字符的密码。**
- > [!warning] **"Sadly, such passwords are definitely not convenient, particularly on mobile devices. In other words, don't trust users to select appropriate passwords."**
- **彩虹表可以显著减少找到密码所需的时间，代价是内存；但在 TB 级硬盘与 GB 级内存面前，这个取舍很容易做。话虽如此，保护你的服务免受彩虹表攻击是可能的。**

#### Password salts（p152）

- **salt = 一串在哈希过程中与密码配对的随机字符（a sequence of random characters）。**
- **salt 应该是密码学安全的随机值，长度等于哈希大小（a length equal to the hash size）。**
- **salt 不是秘密（not secrets），可以与用户的其他凭证一起以明文安全存储。**

**加盐的两层保护（必背）**:

| 层 | 说明 |
|---|---|
| **① 对抗现有彩虹表** | **唯一生成的 salt 可以保护你的密码数据库免受现有彩虹表的攻击。使用随机 salt 让你的站点免疫这些攻击。但如果你对每个密码用同一个 salt，就可以生成一张新的彩虹表来攻击该密码数据库。** |
| **② 防止撞库/同密码连坐** | **若两个不同用户使用相同密码，那个被泄露的密码将同时授予对两个账户的访问。为防止这种情况，你必须为每个密码使用一个唯一的 salt。这样做使彩虹表攻击不切实际（impractical）。** |

**Node 的实现（`crypto.randomBytes()`）**:

```javascript
/**
 * createSalt(keylength, callback) callback(err, salt)
 *
 * Generates a cryptographically secure random string for
 * use as a password salt using Node's built-in
 * crypto.randomBytes().
 *
 * @param  {Number} keyLength
 * @param  {Function} callback 
 * @return {undefined}
 */
var createSalt = function createSalt(keyLength, callback) {
  crypto.randomBytes(keyLength, function (err, buff) {
    if (err) {
      return callback(err);
    }
    callback(null, buff.toString('base64'));
  });
};
```

- **该操作是异步的，因为密码学安全的随机数生成器需要时间收集足够的熵（entropy）来完成操作。**

#### Brute force（p153）

- **彩虹表吸引了博客圈的注意，但摩尔定律依然有效，暴力破解已成为非常现实的威胁。**
- **攻击者的装备**：**GPU**、**成本不到 $2,000 的超级计算集群**、**由数万个访问受感染网站的浏览器组成的 JavaScript 僵尸网络**。
- **暴力破解 = 试图通过用每一种可能的字符组合寻求匹配来破解密码。一个简单的单次迭代哈希在现代系统上能以每秒数百万次的速度被测试。**
- **一种遏制方式：在几次登录失败后以编程方式锁定用户账户。但该策略在攻击者获得密码数据库访问权限时并不能保护密码。**
- **Key stretching（密钥拉伸）**可以通过**增加哈希密码所需的时间**来使暴力破解不切实际。做法：**在循环中应用哈希函数**。**这个延迟对尝试登录的用户来说相对不易察觉，但会显著阻碍攻击者通过暴力破解发现密码。**

> [!warning] 别自己造（原文明确警告）
> **"Don't pick any random hash function and apply it in a loop. You could unwittingly open up attack vectors. Instead, use an established standard for iterative hashing, such as bcrypt or PBKDF2."**

**作者的实测数据（必背）**:

| 算法 | 100 个哈希的耗时 |
|---|---|
| **简单的 MD5 算法** | **不到 1 ms（less than 1 ms）** |
| **Node 内置的 `crypto.pbkdf2()`（HMAC-SHA1），80,000 次迭代** | **15.48 秒** |

- **对每次响应只做一次登录尝试的用户来说，这个变慢几乎察觉不到，但它把暴力破解拖成了爬行（slows brute force to a crawl）。**

```javascript
crypto.pbkdf2(password, salt,
  iterations, keyLength, function (err, hash) {
    if (err) {
      return callback(err);
    }
    callback(null, new Buffer(hash).toString('base64'));
  });
```

- **"Usage is deceptively simple"** —— 但有重要的考量不应被忽视：**① 生成合适的、唯一的、密码学安全的、长度正确的随机 salt ② 计算迭代次数以在用户体验与安全之间取得平衡。**

#### Variable time equality（p154）

- **攻击原理**：**如果你的服务对"稍微错的密码"说「不」需要比对"大部分错的密码"说「不」更长的时间，攻击者可以利用这些数据来猜密码** —— **类似于你玩 hangman（猜词游戏）猜单词的方式**。
- **你可能以为随机时间延迟与网络时序抖动足以掩盖这些时序差异** —— **但事实证明攻击者只需要采集更多时序样本就能滤掉噪声并获得统计上相关的时序数据。**
- **引文（Crosby et al. "Opportunities And Limits Of Remote Timing Attacks"，原文引用）**:
  > "We have shown that, even though the Internet induces significant timing jitter, we can reliably distinguish remote timing differences as low as **20 µs**. A LAN environment has lower timing jitter, allowing us to reliably distinguish remote timing differences as small as **100 ns** (possibly even smaller). These precise timing differences can be distinguished with only **hundreds or possibly thousands of measurements**."
- **防御**：**打败这些攻击的最好方法是使用恒定时间的哈希相等性检查（constant time hash equality check），而不是优化过的检查。**
- **做法**：**无论答案多早已知，都遍历完整哈希后再返回答案（iterating through the full hash before returning the answer）。**
- 延伸阅读：**Coda Hale 的 "A Lesson in Timing Attacks"。**

**JS 中的恒定时间字符串相等算法（原样保留）**:

```javascript
/**
 * constantEquals(x, y)
 *
 * Compare two strings, x and y with a constant time
 * algorithm to prevent attacks based on timing statistics.
 */
constantEquals = function constantEquals(x, y) {
  var result = true,
    length = (x.length > y.length) ? x.length : y.length,
    i;
  for (i=0; i<length; i++) {
    if (x.charCodeAt(i) !== y.charCodeAt(i)) {
      result = false;
    }
  }
  return result;
};
```

> [!note] 关键设计点
> **循环长度取 `x.length` 与 `y.length` 中的较大值**，且**发现不相等时只把 `result` 置为 `false`，不提前 return** —— 这正是"恒定时间"的要害。

#### Stolen passwords（p155）

- **到目前为止对密码安全最大的威胁是：这些手段已经在其他网站上奏效过，而用户有跨站复用密码的倾向。**
- **由于你没有权限访问用户的其他账户来做验证，你在自己的网站上强制唯一密码几乎无能为力。**
- **"As you have seen, passwords alone are an ineffective authentication system, but they can still be useful in combination with other authentication factors."**

### Credential（p155）

- 作者在 npm 上搜索合适的开源密码认证模块，**找不到一个满足「你在应用中实现密码认证时应考虑的全部准则」的模块**。
- > [!warning] 原文警示（安全领域最重要的忠告）
  > **Credential 在发布前经过一小队安全与 JavaScript 专家的评审。**
  > **"Unless you're a security expert with access to a whole lot of other security experts, it's generally a really bad idea to roll your own security library. It's a much better idea to use something that's already well established and well tested."**

```bash
$ npm install --save credential
```

**`.hash()`**:

```javascript
var pw = require('credential'),
  newPassword = 'I have a really great password.';
pw.hash(newPassword, function (err, hash) {
  if (err) { throw err; }
  console.log('Store the password hash.', hash);
});
```

**`.verify()`**:

```javascript
var pw = require('credential'),
  storedHash = '{"hash":...', // truncated to fit on page
  userInput = 'I have a really great password.';
pw.verify(storedHash, userInput, function (err, isValid) {
  var msg;
  if (err) { throw err; }
  msg = isValid ? 'Passwords match!' : 'Wrong password.';
  console.log(msg);
});
```

**包装成 `verify(username, password, verified)`**:

```javascript
var users = require('./users.js');
var verify = function verify(username, password, verified) {
  var user = users.findOne(username);
  if (!user) {
    // No unexpected error, no user, reason for failure
    return verified(null, false, {
      message: 'User not found'
    });
  }
  pw.verify(user.hash, password, function (isValid) {
    if (!isValid) {
      // No unexpected error, no user, reason for failure
      return verified(null, false, {
        message: 'Incorrect password.'
      });
    }
    return verified(null, user);
  });
};
```

**接入 passport-local**:

```javascript
var express = require('express'),
  passport = require('passport'),
  LocalStrategy = require('passport-local'),
  verify = require('./lib/password-auth.js'),
  app = express();
passport.use( new LocalStrategy(verify) );
app.post('/login', 
  passport.authenticate('local', { failureRedirect: '/login' }),
  function(req, res) {
    res.redirect('/');
  });
app.listen(3000);
```

> [!info] 原文瑕疵标注
> 上面这段里 `pw.verify(user.hash, password, function (isValid) {...})` 的回调**只接受一个参数 `isValid`**，而前面 `.verify()` 的用法示例是 `function (err, isValid)` —— **两处签名不一致**。另：这段片段里 `pw` 未 require。如实标注。

### Multifactor Authentication（p157）

- **由于被盗密码的威胁，任何只依赖密码保护的策略都是不安全的。为了保护你的系统免受入侵者侵害，需要另一道防线。**
- **多因子认证 = 要求用户出示来自两个或更多认证因子的认证证明的策略**：

| 因子 | 含义 | 例子 |
|---|---|---|
| **knowledge factor** | something the user **knows** | 密码 |
| **possession factor** | something the user **has** | 手机 |
| **inherence factor** | something the user **is** | 指纹 |

#### Knowledge factor（p157）

- **几年前在金融业被广泛实施的一种常见二级安全机制是"安全问题"（security questions）。**
- > [!warning] **把密码与安全问答配对并不算多因子认证** —— 因为**你需要用户通过来自两个或更多认证因子的质询。使用多个 knowledge factor 质询并不能阻止一个坚定的窥探者（determined snoop）闯入。**
- **多因子认证意味着攻击者必须既是窥探者又是小偷（"an attacker would have to be both a snoop and a thief"）。**

#### Possession factor（p157）

- **对企业和政府内网，通常要求某种物理令牌或密钥来授予系统访问权。机制包括 USB dongles 与 flash card keys。**
- **OTP（one-time passwords）= 短生命周期、只对单次使用有效的密码。**
- **为什么它们满足 possession factor**：**它们通常由专用硬件或用户手机上的 app 生成。该设备以一种不易被冒充者伪造（cannot be easily spoofed）的方式与「被认证的服务」配对。**
- **Google 发布了 Google Authenticator，为移动设备生成一次性密码。有一个叫 `speakeasy` 的 node 模块让你能利用它。**

```bash
$ npm install --save speakeasy
```

```javascript
var speakeasy = require('speakeasy');
// Returns a key object with ascii, hex, base32, and
// QR code representations (the QR code value is a
// Google image URL):
var key = speakeasy.generate_key({
  length: 20,
  google_auth_qr: true
});
// This should match the number on your phone:
speakeasy.time({key: key.base32, encoding: 'base32'});
```

- **Authy** 是类似 Google Authenticator 的产品，**最近宣布支持蓝牙配对**：**若你的手机在你电脑附近，Authy 桌面代理会通过蓝牙检测到你手机的密钥**，这样你就不必手动输入令牌。

#### Inherence factor（p158）

- **inherence factor = 用户自身的某种东西** —— 即**披露用户某种物理属性的信息**。常见例子：**fingerprint 与 retina scanners**。
- **虽然有技术可以扫描指纹、视网膜、掌纹等，但如果攻击者能让扫描仪相信一张打印图像就是用户的指纹，就有可能攻破指纹扫描仪之类的安全设备。打印图像已被用于攻破手机设备上的面部识别与指纹扫描仪。**
- > [!warning] 反直觉结论（安全专家的说法，必背）
  > **由于被攻破的风险，以及用户无法更换自己的指纹，安全专家喜欢说：inherence factor 等价于用户名，而不是密码。**
  > **"In other words, inherence can be used to make user recognition more convenient but should not be used to prove the user's identity."**

**geofencing（地理围栏）**:

- **"The closest I have seen to a security-enhancing inherence factor is a process known as geofencing."**
- **Geofencing 让你用位置 API 判断当前用户在世界的哪个部分。**
- **由于用户会旅行，geofencing 应该被用作一种警告机制** —— 例：**可被用来触发使用另一个因子的额外认证**。
- **"It's also worth mentioning that geofencing can be defeated by a simple web-proxy mechanism. It may discourage a casual or unsophisticated attacker, but a determined attacker may eventually defeat it."**

```javascript
var getLocation = function getLocation(cb) {
  if (!navigator.geolocation) {
    return cb(new Error('Geolocation is not supported by this browser.'));
  }
  navigator.geolocation.getCurrentPosition(function (position) {
    cb(null, position);
  });
};

getLocation(function (err, position) {
  if (err) {
    return console.log(err);
  }
  console.log(position);
});
```

- **要用这些数据做 geofencing：把用户的首选位置与他们的 profile 一起保存，并要求他们授权任何他们从中登录的新位置。**
- **geofence 的半径大小应取决于你的具体安全需求** —— 例：**银行可能选择 5 英里半径，而一个讨论论坛可能选择 50 英里半径。**

> [!info] 原文笔误标注
> "You can use the new HTML Geolocation API to **establish compliance the location** of the user, provided that the user grants permission." —— 该短语明显不通，疑为编辑漏字。如实标注（不影响语义：即"确定用户位置"）。

### Federated and Delegated Authentication（p159）

- **联邦认证（federated authentication）是一种允许用户通过单点登录（SSO）方案在多个服务之间共享其身份的机制。**
- **OpenID 是联邦 SSO 方案的好例子，但由于可用性（usability）问题未被用户广泛采用。这可能很快会随 OpenID Connect 改变** —— 一个**构建在 OAuth 2.0 之上**的身份方案（类似 Facebook Connect）。

#### Mozilla Persona（p159）

- **Mozilla 的 Persona 是一个开源联邦身份系统，使用电子邮件地址与短生命周期令牌做识别。**
- **Persona 让你给网站加登录与登出按钮，并 `watch()` 登录与登出动作。**
- **Persona 有面向 Yahoo! 与 Gmail 的身份提供者桥接（identity provider bridge）支持。**
- **"Sadly, Persona has failed to catch fire, and Mozilla announced in March 2014 that it would no longer actively develop the service."**

#### WebID（p159）

- **WebID 是一个 W3C 支持的联邦身份系统，工作在构建于既有 web 标准之上的所有当前浏览器中。**
- **不幸的是，它目前依赖浏览器内建的证书选择 UI** —— **浏览器用户界面中长期被忽视、对用户而言相当丑陋且笨重的部分。在第一份 WebID 规范发布数年后，这些 UI 并没有改善多少。**
- **主要优点**：**① 它通过 TLS 工作 ② 它不依赖电子邮件来证明身份**。
- > [!warning] 作者立场
  > **"no website can afford to rely on an authentication mechanism that is unfriendly to its user community."**
  > → **因此我今天不能推荐 WebID 用于生产，W3C 也不能。写作时它尚未演变成一个官方工作组，且可能还要数年才能达到官方推荐状态（如果真会发生的话）。**

#### Delegated authentication（p160）

- **委托认证允许你把认证委托给一个特定的第三方提供者（如 Facebook 或 Twitter）。**
- **与联邦认证不同，委托认证系统不是分布式的** —— **有一个单一的、中心化的身份提供者**。
- **当然你的站点可以实现多个委托提供者**（例：让用户选择用 Twitter 或 Facebook 登录）。
- **但从最终用户的视角，他们被呈现为一个提供者选择，并且他们被迫记住自己用哪一个登录你的站点**（**除非你检测到这些账户属于同一用户并把账户关联起来**）。
- > [!note] 用户体验对比
  > **"A single federated login mechanism tends to present a better user experience than offering users a choice of mechanisms because the user doesn't have to remember which mechanism they chose."**
  > 例：**若你的站点实现 Persona，用户只需记住他的电子邮件地址。**
- **Facebook login 是写作时最成功的委托认证系统**，**凭借的是其用户群的规模**。它有**巨大的市场饱和度**，多数用户会熟悉其品牌与 Facebook 的登录和授权流程。

**启用 Facebook 登录的三步**:

1. **创建一个新的 Facebook app**（访问 Facebook Apps 页面）
2. **取回 app ID 与 app secret**
3. **用 Facebook 提供的 JavaScript SDK 接入**：

```html
<div id="fb-root"></div>
<script>
  window.fbAsyncInit = function() {
    FB.init({
      appId      : 'YOUR_APP_ID', // App ID
      // Channel File
      channelUrl : '//WWW.YOUR_DOMAIN.COM/channel.html', 
      status     : true, // check login status
      // enable cookies to allow the server to access 
      // the session
      cookie     : true, 
      xfbml      : true  // parse XFBML
    });
    // Additional init code here
  };
  // Load the SDK asynchronously
  (function(d){
     var js,
       id = 'facebook-jssdk',
       ref = d.getElementsByTagName('script')[0];
     if (d.getElementById(id)) {return;}
     js = d.createElement('script');
     js.id = id;
     js.async = true;
     js.src = "//connect.facebook.net/en_US/all.js";
     ref.parentNode.insertBefore(js, ref);
   }(document));
</script>
```

- **channel file 是一个解决某些浏览器中跨域（cross-domain）问题的单行文件。它只需要一行**：

```html
<script src="//connect.facebook.net/en_US/all.js"></script>
```

- > [!warning] **"The Facebook API is notorious for changing."** —— 访问 Facebook 的 "Getting Started With Facebook Login" 网页获取最新细节。

### Authorization（p161）

- **授权确保 agent（用户或应用）只能访问「根据 agent 的某些属性、资源策略（如 ACL）、或两者（如 MAC 模型）」它们被允许访问的资源。**

| 模型 | 定义（原文） |
|---|---|
| **ACL（access control lists）** | **本质上是一张列出「对特定资源有访问权限的每个用户」的表。ACL 可以存在系统级**（列出每个用户及她在系统内能做什么或看什么），**也可以存在资源级** |
| **MAC（mandatory access control）** | **每个资源有一个关联的最低信任级别，每个用户有一个关联的信任级别。若用户不够受信任，对该资源的访问被拒绝** |
| **RBAC（role-based access controls）** | **允许你用特定角色给用户授权。一个用户可以有任意数量的角色，用户基于其角色被授予特权。** |

**RBAC 例子（博客）**:

| 角色 | 权限 | 规模 |
|---|---|---|
| administrators | 能改任何东西 | 少量 |
| editors | 能编辑和发布文章 | 较大一组 |
| contributors | 能投稿 | 更大量 |
| open membership | 任何人可注册发帖评论 | 开放 |

- **可以用基于角色的访问控制实现 MAC，也可以把 RBAC 与 ACL 结合使用。**

**在 Express 中保护资源**:

```javascript
app.put('/posts/:id', authorize(), putPost);
```

- **`authorize()` 返回一个中间件函数，它可以在路由处理器有机会运行之前检查用户是否有权访问所请求的资源。**

```javascript
var authorize = function authorize(options) {
  return function auth(req, res, next) {
    if (options.requiresAuth &&
        !(req.session && req.session.user)) {
      return res.send(403);
    }
    next();
  };
};
```

### Authorizing Applications（p162）

- **应用可以作为用户代理，以便从第三方系统访问用户的数据，甚至代表用户执行动作**（如分享到社交网络或发布内容）。
- **为了让一个应用被授予这样的访问，它必须首先证明用户已授权它。通常通过随请求发送一个 token 来实现。**
- **应用通过 application authorization grant 获得 token。流程**：**用户被引导到目标应用并看到一个授权请求 → 若用户授予了所请求的权限 → 一个 token 被设置并交付给请求方应用。**
- **Facebook 的授权与其认证系统（Facebook Login）绑定。当用户首次尝试用 Facebook 登录你的应用时，他会看到一个授权屏，显示你的应用所请求的权限（称为 scope）。**

> [!tip] 权限请求策略（原文，数字必记）
> - **Facebook 建议你前期尽量少请求权限。**
> - **请求超过 4 个权限会严重阻碍（severely impedes）授权授予的成功率。**
> - **为你的应用正常运行请求尽可能少的权限，然后按需（on an as-needed basis）在之后请求额外权限。**
>
> 例：**最初只请求 email 与 likes。之后，让用户动作触发权限请求** —— **这样用户就有上下文、知道你为什么需要那个特定权限**。
> 具体场景：**用户想把你应用里的一张照片分享到她自己的时间线** → **检查你是否已被授予该权限；若还没有，就响应她的请求去请求 `publish_actions` 权限**。
>
> **"The user is much more likely to grant permission if you need it to complete an action that she directly requested."**
> **无论你面对的是 Facebook 还是任何其他第三方授权，这条原则都成立。**

### OAuth 2.0（p163）

- **OAuth 2.0 是一个用于应用授权的开放标准，允许客户端代表资源所有者访问资源。**
- **本质上，它让你授予应用对你的第三方服务账户的有限访问。**
- 例：**Facebook、Google Docs、Dropbox 都允许你通过它们基于 OAuth 2.0 的公开 API 代表其用户访问资源。**

**OpenID vs OAuth 2.0（必背对比）**:

| | OpenID | OAuth 2.0 |
|---|---|---|
| 作用 | **提供一种向联邦 ID 提供者（如 Google）请求用户身份的方式。该身份包括用户的姓名与电子邮件地址等细节。Google 向应用返回「用户确实是他所声称的那个人（即该身份的所有者）」的证明。** | **返回一个授予应用对一组特定 API 资源访问权限的 token** |
| 类比 | **使用像 OpenID 这样的认证系统，类似于出示你的驾照或护照** | **使用 OAuth 2.0 就像给应用一把临时钥匙，它可以用它访问你在另一个站点上的资源（但只有那些你明确授权过的资源）** |

- **OAuth 2.0 是一个暴露若干授权授予流程（authorization grant flows）的框架。有针对桌面应用、web 应用、原生移动应用和其他设备的专门流程。**

**基本 OAuth 2.0 流程（6 步，必背）**:

1. **Client 向用户请求权限**
2. **用户被引导到提供那些权限的第三方服务** —— 在那里**用户被认证，请求被授予或拒绝**
3. **grant 被回传给请求方 client**
4. **client 用 grant 换取 access token**
5. **在后续调用中，client 提供 access token，以证明她有权访问所请求的资源**
6. **可选：服务可以实现 token exchange —— client 可以用一个即将过期的 token 换一个新 token**

| 需求 | 工具 |
|---|---|
| 想让你的应用成为 **OAuth 2.0 provider** | **`oauth2orize`** |
| 要**验证已签发的 bearer token** | **`passport-http-bearer`**（你需要一个认证 bearer token 的策略） |

- **安全批评**：**OAuth 2.0 一直是大量安全批评的对象。安全专家列举「攻击面大」与「正确实现困难」作为避免使用「照原样的规范（as-is）」的理由。**
- **然而，Facebook 与其他提供者为能发现其实现中安全漏洞的用户提供赏金（bounties），这些赏金已导致漏洞被发现与修补。**
- **"Despite security concerns, OAuth 2.0 is currently the dominant form of third-party API authorization. It has the best tooling and community support."**

### Conclusion（第 6 章，p164）

**5 条 keys（必背）**:

1. **Use a good authentication library, such as Credential.**
2. **Passwords alone are never secure. Allow multifactor authentication for your app.**
3. **HTTP uses plain-text communication. In order to protect user passwords and data, enable HTTPS site-wide.**
4. **As a general rule, it's a good idea to use an `authorize()` middleware for all of your routes.**
5. **Enable OAuth 2.0 support to discourage third-party application vendors from requesting your user's login credentials.**

---

## 第 7 章 Logging（p165）

> [!abstract] 本章主线
> **日志是应用基础设施的关键一环，尤其在现代 JS 应用中。** 一个典型的 JS 应用会涉及**浏览器中的事件、服务器上的事件、与第三方 API 通信相关的事件**，以及对**应用性能特征的深度剖析与分析**的真实需求。
> 章内路线：**调试 → 服务器运维 → 安全 → 审计 → 业务分析 → 病毒因子 → 日志清单 → 记录请求 → 记录错误 → 样例日志输出 → 服务告警 → 目标 → 剖析与插桩 → 客户端事件 → 数据解读**。

**日志服务于应用业务的 6 个方面**:

- **Debugging**
- **Server operations**
- **Security / intrusion detection**
- **Auditing**
- **Business analytics**
- **Marketing**

### Debugging（p165）

- **对调试而言，记录所有应用错误与警告是关键。为其他功能服务的日志消息在调试时也会派上用场** —— 因为它们**能在出问题时提供上下文**。
- **开发期间，记录 debug 消息来调查特定问题通常很有用。在这些场景下，记录以下内容是有用的**（5 项）:

| 记录什么 |
|---|
| The value of a related variable |
| If a particular function was called |
| The return value for a function call |
| API responses |
| The sequence of particular events |

**`console.trace()`**:

```javascript
var foo = function foo() {
    console.trace();
  },
  bar = function bar() {
    foo();
  };
bar();
/*
Trace
    at foo (repl:2:9)
    at bar (repl:5:1)
    at repl:1:1
    at REPLServer.self.eval (repl.js:110:21)
    at repl.js:249:20
    at REPLServer.self.eval (repl.js:122:7)
    at Interface.<anonymous> (repl.js:239:12)
    at Interface.EventEmitter.emit (events.js:95:17)
    at Interface._onLine (readline.js:202:10)
    at Interface._line (readline.js:531:8)
*/
```

**`console.time()` / `console.timeEnd()`**:

```javascript
console.time('timer label');
var foo = [];
// Warning: Avoid large set iterations blocking 
// the event loop like this one does.
for (var i = 0, end = 1000000; i < end; i++) {
  foo[foo.length] = i;
}
console.timeEnd('timer label');
// timer label: 87ms
```

- **知道完成某个操作所需的时间也很有用，尤其当你想避免阻塞事件循环时。**
- **这对调试目的与「为发现代码中瓶颈的应用性能剖析」都有用。**
- **timer label 给你的定时器命名**，以便你在调用 `console.timeEnd()` 时回头引用它。

### Server Operations（p167）

- **日志对服务器运维有用。发生故障时，通常可以通过检查日志判断：哪些服务受影响、哪些服务器可能是问题来源。**
- **把所有日志收集到一个数据聚合服务里通常是个好主意** —— 这样**很容易检查系统基础设施的每个关键部分并确保它按预期运行**。
- 例：**你可能注意到你的数据库服务返回的错误数高于预期，那会给你一个寻找问题来源的绝佳起点。**

### Security（p167）

- **安全漏洞（Security breaches）可以通过检查日志来追踪入侵**，**包括发起攻击的用户账户与 IP 地址**。
- **安全专家可以用日志建立一条面包屑线索（a trail of breadcrumbs）**，可用来**回溯入侵来源、揭示攻击向量、发现可能被注入的后门与恶意软件**。

**Security forensics 的 6 个问题（必背）**:

1. **Who was involved**
2. **What was compromised**
3. **When it was compromised**
4. **How it was compromised**
5. **Which systems were involved**
6. **Attack vectors (intruder path and sequence of events)**

> [!warning] 取证第一原则（原文，比喻极好）
> **因为一个已被攻破的系统不再可信，在检测到入侵后、尝试执行任何诊断操作之前，尽快取得该系统的离线快照（offline snapshot）很重要。**
> **"Taking the system offline is similar to a police investigation taping off a crime scene."** —— 思路是**尽可能保存证据**。
> - 若系统仍在活动 → **入侵者可能仍在上面活动，销毁证据**
> - 即使入侵者早已离开 → **调查者的行动也可能销毁证据**，**"like police officers covering a perpetrator's footprints with their own"**

**虚拟机带来的新能力（很有意思）**:

- **有了虚拟机，可以对一台正在运行的机器拍快照。**
- **你可以拍一个离线快照，并把运行中的实例与其他网络组件隔离，以引诱入侵者回到犯罪现场。一旦那个被隔离的系统再次被访问，你就当场抓住了作案者（"caught your perpetrator red-handed"）。**
- **调查者可以在一个安全的沙箱环境中实时观察入侵者的行为。甚至可以模拟带假数据的完整机器集群。**
- **这样的沙箱集群（honeypot 思路）有时在任何已知入侵之前就作为预防措施而建立。它们唯一的用途就是引诱入侵者** —— **所以你知道任何访问该系统的 IP 地址都是可疑的**。**把这些 IP 与你其他机器的访问日志交叉比对，可以揭示否则可能被忽略的入侵向量。**

### Auditing（p168）

- **某些组织需要对系统的每个用户做深入的审计追踪，以验证策略合规性（policy compliance）。**
- **在这些情况下，任何时候用户被认证或授权，该事件都应被记录以用于审计。**
- **"Every authentication or authorization attempt should be logged, regardless of the outcome."**
- **与为安全目的和一般分析收集的详细日志相结合，你应该能拼凑出每一次系统交互的非常详细的记录。**

### Business Analytics（p168）

- **对业务分析，你应该记录任何能推动你的业务 KPI（Key Performance Indicators）的事情。**
- **对一个 SaaS（Software as a Service）业务，有一小部分 KPI 你必须能衡量。确保你记录了足够的数据来计算它们全部**：

| KPI | 定义（原文） |
|---|---|
| **Viral factor (K-factor)** | 见下节 |
| **Churn rate** | **Percentage of users who stop using the product from one month to the next** |
| **Monthly Recurring Revenue (MRR)** | **The amount of revenue earned per customer per month** |
| **Customer acquisition cost** | **为了计算这个值，重要的是尽可能把转化（conversions）关联回营销活动支出（campaign spending）。确保营销活动标识符（marketing campaign identifiers）与你的交易一起被记录。** |
| **Customer Lifetime Value (CLTV)** | **How much does each customer spend during the lifetime of his activity, on average?** |

### Viral Factor（p169）

- **"Word of mouth will make or break your app. If people aren't sharing it, you won't achieve organic growth and your app will fail."**
- **病毒因子的标准度量取自生物学的 K-factor**，它被设计用来**衡量病毒的感染潜力（infection potential）**。

| 变量 | 含义 |
|---|---|
| **i = distribution** | **Number of invites sent by existing customers before they go inactive** |
| **c = infection** | **Invite conversion rate** |

$$k = i \times c$$

| k 值 | 含义 |
|---|---|
| **k = 1** | **你的应用受众将保持不变。不会增长也不会萎缩。** |
| **k > 1** | **你的应用处于指数增长（exponential growth）—— 这是你想要的** |
| **k < 1** | **你的应用处于指数衰减（exponential decline）—— 这是最坏情况** |

- **如果你的应用缺少邀请机制与记录邀请的方式，你就无法直接跟踪或记录 distribution。**
- **如果你不跟踪转化（新用户注册），你就无法计算你的应用的病毒性。**
- > **"That's like flying an airplane without knowing how high above the ground you are. ... Would you board an airplane with no windshield and no altitude measurement? Always track your viral factor."**

### Logging Checklist（p169）

| 类别 | 应记录项 |
|---|---|
| **基础** | Requests from clients (GET, POST, etc.) |
| | Errors |
| | Failure alerts |
| | Conversion goals (sales, social-media shares, etc.) |
| | Authorizations (user requesting a protected resource) |
| | Feature activations (moving between pages and views, etc.) |
| **性能** | Performance metrics |
| | Server response time |
| | Time to page-ready event |
| | Time to page-rendered event |

### Logging Requests（p170）

- **"This probably goes without saying, but for most applications, you should log all your server requests, regardless of the outcome."**

**每个请求应记录的字段**:

| Request 侧（10 项） | Response 侧（4 项） |
|---|---|
| Timestamp | Response |
| **Hostname of the server**（诊断集群服务器） | Status |
| **Request ID**（把相关日志消息联系起来） | Headers |
| Requester IP address | **Response time** |
| Request method | **Request ID** |
| Request URL | |
| Request headers | |
| Request protocol（通常 HTTP 或 HTTPS） | |
| Referrer | |
| User-Agent HTTP request header | |

> [!warning] What NOT to log（红线清单，必背）
> - **Passwords**
> - **Secret tokens**
> - **Credit card numbers**
> - **Information that would hurt user privacy**
> - **Classified information**
>
> **"Make sure your request serializer is set up to redact information that could compromise your users' privacy or your system security."**

- **你的 request logger 应该是你中间件栈中**最靠前的项之一**（among the first items）。**
- **像 **Bunyan** 这样的东西可能会派上用场。Bunyan 是一个轻量级 logger，支持可扩展的流（extensible streams）与对不同类型日志消息的自定义序列化。**
- **Bunyan serializer 的作用：转换你传入的对象，以记录你想要记录的属性、忽略你不想记录的属性。**
- **你可以加任意多个 serializer。它开箱带有 `req`、`res`、`err` 的 serializer**，但你可能会想根据应用需求自定义它们。

**自定义 serializer（原样保留）**:

```javascript
var serializers = {
    req: function reqSerializer(req) {
      if (!req || !req.connection) {
        return req;
      }
      return {
        url: req.url,
        method: req.method,
        protocol: req.protocol,
        requestId: req.requestId,
        // In case there's a proxy server:
        ip: req.headers['x-forwarded-for'] ||
          req.connection.remoteAddress,
        headers: req.headers
      };
    },
    res: function resSerializer(res) {
      if (!res) {
        return res;
      }
      return {
        statusCode: res.statusCode,
        headers: res._header,
        requestId: res.requestId,
        responseTime: res.responseTime
      };
    },
    err: function errSerializer(err) {
      if (!err || !err.stack) {
        return err;      
      }
      return {
          message: err.message,
          name: err.name,
          stack: getFullStack(err),
          code: err.code,
          signal: err.signal,
          requestId: err.requestId
      };    
    }
  };
```

> [!note] 这套 serializer 解决的两个实际问题
> 1. **给标准 serializer 加上 `requestId` 与 `responseTime`**
> 2. **确保即使服务器在反向代理（reverse proxy，一种非常常见的生产配置）之后，也能记录到正确的 IP** —— 优先取 `req.headers['x-forwarded-for']`。

**如何触发 serializer**:

- **你需要把一个「键名与 serializer 同名」的对象传进 log 调用。** 不是 `log.info(req);`，而是：

```javascript
log.info({req: req});
```

**两个中间件（原样保留）**:

```javascript
log.requestLogger = function
    createRequestLogger() {
  return function requestLogger(req, res,
      next) {
    // Used to calculate response times:
    var startTime = Date.now();
    // Add a unique identifier to the request.
    req.requestId = cuid();
    // Log the request
    log.info({req: req});
    // Make sure responses get logged, too:
    req.on('end', function () {
      res.responseTime = Date.now() - startTime;
      res.requestId = req.requestId;
      log.info({res: res});
    });
    next();
  };
};
log.errorLogger = function
    createErrorLogger() {
  return function errorLogger(err, req, res,
      next) {
    // Add the requestId so we can link the
    // error back to the originating request.
    err.requestId = req.requestId;
    log.error({err: err});
    next(err);
  };
};
```

**`/log.gif` 端点 —— 客户端埋点**:

- **多数应用还需要一种记录客户端事件的方式。为此你可以用一个 `/log.gif` 端点。**

> [!note] 反直觉结论（必背）
> **"Counterintuitively, a GET endpoint has significant advantages over a POST endpoint for this purpose."**
> **与 POST 请求不同，它可以轻松跟踪：① 邮件打开（email opens）② 第三方电商与联盟页面上的目标页面浏览 ③ 第三方站点上的其他事件与展示（impressions）。**
> **"For fast and flexible client-side logging, a tracking pixel is still the way to go."**

```javascript
// Tracking pixel / web bug
// 
// Using a 1x1 transparent gif allows you to
// use the logger in emails or embed the 
// tracking pixel on third party sites without
// requiring JavaScript.
log.route = function route() {
  return function pixel(req, res) {
    var data;
    if (settings.logParams && req.params) {
      data = mixIn({}, req.params, {
        requestId: req.requestId
      });
      log.info(req.params);
    }
    res.header('content-type', 'image/gif');
    // GIF images can be so small, it's
    // easy to just inline it instead of
    // loading from a file:
    res.send(
      'GIF89a\u0001\u0000\u0001\u0000' +
      '\u00A1\u0001\u0000\u0000\u0000\u0000' +
      '\u00FF\u00FF\u00FF\u00FF\u00FF\u00FF' +
      '\u00FF\u00FF\u00FF\u0021\u00F9\u0004' +
      '\u0001\u000A\u0000\u0001\u0000\u002C' +
      '\u0000\u0000\u0000\u0000\u0001\u0000' +
      '\u0001\u0000\u0000\u0002\u0002\u004C' +
      '\u0001\u0000;');
  };
};
```

- **作者已把这一切发布到 npm 上，名为 `bunyan-request-logger`：**

```bash
$ npm install --save bunyan-request-logger
```

**最小示例（`./examples/log-only.js`，原样保留）**:

```javascript
'use strict';
var express = require('express'),
  logger = require('../request-logger.js'),
  noCache = require('connect-cache-control'),
  log = logger(),
  app = express(),
  port = 3000;
app.use( log.requestLogger() );
// Route to handle client side log messages.
//
// This route prepends the cache-control
// middleware so that the browser always logs
// to the server instead of fetching a useless
// OK message from its cache.
app.get( '/log.gif', noCache, log.route() );
app.listen(port, function () {
  log.info('Listening on port ' + port);
});
```

### Logging Errors（p174）

- **在一条错误日志消息中，有三个关键信息**:
  1. **Timestamp**
  2. **Error message**
  3. **Stack trace**
- **其中也许最有用的是 stack trace。它告诉你错误是在哪里被抛出的，精确到行号。**
- **在某些情况下，仅凭这条信息就足以确定错误的根本原因。在其他情况下你需要更多挖掘，但至少你知道从哪里开始找。**

```javascript
// Log request errors:
app.use(log.errorLogger);
```

- **该中间件记录错误并把错误传给中间件栈中的下一个错误处理器。**
- > [!tip] 为什么要"先记录"
  > **"It's easier to log first than it is to remember to add logging calls to every possible path in the error handler."**
  > **记住：不管错误处理的结果如何，你反正都要记录客户端响应 —— 那已经由 request logger 处理了，所以你不必操心。**

**完整示例（bunyan-request-logger/examples/app.js，原样保留）**:

```javascript
'use strict';
var express = require('express'),
  logger = require('../request-logger.js'),
  noCache = require('connect-cache-control'),
  errorHandler = require('express-error-handler'),
  log = logger(),
  app = express(),
  env = process.env,
  port = env.myapp_port || 3000,
  http = require('http'),
  server;
app.use( log.requestLogger() );
// Route to handle client-side log messages.
//
// This route prepends the cache-control
// middleware so that the browser always logs
// to the server instead of fetching a useless
// OK message from its cache.
app.get( '/log.gif', noCache, log.route() );
// Route that triggers a sample error:
app.get('/error', function createError(req,
    res, next) {
  var err = new Error('Sample error');
  err.status = 500;
  next(err);
});
// Log request errors:
app.use( log.errorLogger() );
// Create the server object that we can pass
// in to the error handler:
server = http.createServer(app);
// Respond to errors and conditionally shut
// down the server. Pass in the server object
// so the error handler can shut it down
// gracefully:
app.use( errorHandler({server: server}) );
server.listen(port, function () {
  log.info('Listening on port ' + port);
});
```

```bash
$ npm install --save express-error-handler
```

### Sample Log Output（p176）

```bash
$ cd ./node_modules/bunyan-request-logger
$ node ./examples/app.js
```

**① 默认 Bunyan 日志消息**:

```json
{
   "name":"unnamed app",
   "hostname":"unnamed-host",
   "pid":62136,
   "level":30,
   "msg":"Listening on port 3000",
   "time":"2013-10-07T07:52:59.236Z",
   "v":0
}
```

- **app name 与 host name 让你即使在该日志消息被聚合到另一台服务器之后，也能轻松识别其特定来源。**
- **你传给 `log.info()` 调用的任何东西都会作为消息出现；时间戳告诉你该事件何时被记录。**

**② 成功的 GET 请求 + 响应**:

```bash
$ curl localhost:3000/log?somedata=yay
```

```json
{
   "name":"unnamed app",
   "hostname":"unnamed-host",
   "pid":62136,
   "level":30,
   "req":{
      "url":"/log?somedata=yay",
      "method":"GET",
      "protocol":"http",
      "requestId":"chmhekaby0000y0ixelvt7y7u",
      "ip":"127.0.0.1",
      "headers":{
         "user-agent":"curl/7.24.0 (x86_64-apple-darwin12.0) libcurl/7.24.0 OpenSSL/0.9.8x zlib/1.2.5",
         "host":"localhost:3000",
         "accept":"*/*"
      }
   },
   "msg":"",
   "time":"2013-10-07T07:53:07.150Z",
   "v":0
}
```

```json
{
   "name":"unnamed app",
   "hostname":"unnamed-host",
   "pid":62136,
   "level":30,
   "res":{
      "statusCode":200,
      "headers":"HTTP/1.1 200 OK / X-Powered-By: Express / Expires: 0 / Cache-Control: no-store, no-cache, must-revalidate, max-age=0 / Pragma: no-cache / Content-Type: text/plain / Content-Length: 2 / Date: Mon, 07 Oct 2013 07:53:07 GMT / Connection: keep-alive",
      "requestId":"chmhekaby0000y0ixelvt7y7u",
      "responseTime":3
   },
   "msg":"",
   "time":"2013-10-07T07:53:07.154Z",
   "v":0
}
```

- **"critically, the status code"** —— **状态码能让你知道各种各样的问题**，如**授权问题、坏链、500 错误**等等。
- > [!tip] 可操作方法
  > **"Each endpoint might have a list of expected status codes, and any log items that deviate from that list should be investigated."**
  > **Again, the request ID helps you link this particular log entry to the specific request that triggered it.**

**③ 出错时会产生 3 条日志**:

```bash
$ curl localhost:3000/error
```

1. **request 照常记录**（此刻**看不出任何异常**）
2. **error 对象（含 stack trace）**，`level: 50`：

```json
{
   "name":"unnamed app",
   "hostname":"unnamed-host",
   "pid":62136,
   "level":50,
   "err":{
      "message":"Sample error",
      "name":"Error",
      "requestId":"chmhekbuq0001y0ix6k6brxq6",
      "stack":"Error: Sample error at createError (/Users/user/Dropbox/dev/pja-source/bunyan-request-logger/examples/app.js:39:13) at ..."
   },
   "msg":"",
   "time":"2013-10-07T07:53:09.124Z",
   "v":0
}
```

3. **发给用户的 error response**，`statusCode: 500`：

```json
{
   "name":"unnamed app",
   "hostname":"unnamed-host",
   "pid":62136,
   "level":30,
   "res":{
      "statusCode":500,
      "headers":"HTTP/1.1 500 Internal Server Error / X-Powered-By: Express / Content-Type: text/plain / Content-Length: 21 / Date: Mon, 07 Oct 2013 07:53:09 GMT / Connection: keep-alive",
      "requestId":"chmhekbuq0001y0ix6k6brxq6",
      "responseTime":3
   },
   "msg":"",
   "time":"2013-10-07T07:53:09.125Z",
   "v":0
}
```

> [!note] Bunyan 日志速读（从样例反推）
> | 字段 | 含义 |
> |---|---|
> | `level: 30` | **info** |
> | `level: 50` | **error** |
> | `v: 0` | 日志格式版本 |
> | **`requestId`** | **贯穿 req / res / err 三条日志的关联键** —— 整套方案最核心的设计：**一次请求产生的所有日志都能靠它串起来** |

### Logging Service Alerts（p179）

- **你所依赖的所有服务都应被持续监控可用性，并配置告警（alerts）。**
- **当告警被触发时，告警除了被派发给负责修复该服务的技术人员之外，也应被记录（logged）。**
- **"Be sure that you're also logging all your service start-ups so that you can also log when the service becomes available again."** —— 也要记录服务恢复。

### Logging Goals（p180）

- **转化目标（Conversion goals）可以用 Google Analytics 之类的工具衡量，而无须把日志调用显式构建进源代码。**
- **你还应该（至少）记录**：

| 类别 | 项 |
|---|---|
| 用户 | New visitors、New signups |
| 交易 | Customer transactions |
| 传播 | Application invites |

**对 transactions，应记录（10 项）**:

| # | 字段 |
|---|---|
| 1 | Timestamp |
| 2 | User's IP address |
| 3 | User |
| 4 | **A flag indicating whether the user is a new or repeat customer** |
| 5 | Purchased items |
| 6 | Total transaction amount |
| 7 | Entry page |
| 8 | Keyword used to find the entry page, if any |
| 9 | Marketing campaign, if known |
| 10 | Referring user, if known |

- **"Most of this data will come from the user session and shopping cart."**

### Profiling and Instrumentation（p180）

- **可以在不必把日志写满整个代码库的情况下剖析性能并捕获错误。你可以用 **New Relic** 和 **AppDynamics** 之类的工具对代码做 instrumentation（插桩），作为你自己的日志消息的有力补充。**
- **两个供应商都能对你的应用的关键性能指标提供深入洞察。**
- **New Relic 与 AppDynamics 都提供 PaaS 服务与 freemium 模式**，这样**你可以在扩大规模、付全价之前部署并评估该方案是否能满足你的需求**。
- **New Relic 最近开发了一个 Node.js agent；AppDynamics 收购了 Nodetime 以便为 Node.js 应用提供 instrumentation。**
- **"You should strongly consider instrumentation tools like these before you deploy your production application."**

**New Relic 接入步骤**:

```bash
$ npm install --save newrelic
# assuming ./ is app root
$ cp node_modules/newrelic/newrelic.js ./
```

- **编辑 `newrelic.js`，把 `license_key` 的值替换成你账户的 license key。**
- **你可能想把它替换成一个环境变量**，这样**你可以提交该文件而不把你的 key 提交进应用仓库**（呼应第 5 章 Configuration 那一节）。
- **把下面这行加进你应用主模块的**第一行**：**

```javascript
require('newrelic');
```

- **下次你启动应用时，它就会开始报告剖析数据。**

**AppDynamics Nodetime**:

```bash
$ npm install nodetime
```

```javascript
require('nodetime').profile({
  accountKey: your_account_key
});
```

- **这两个服务都能给你看 round-trip times；Google Analytics 也能提供时序信息（在 Content → Site Speed 下）。**

### Logging Client-Side Events（p181）

- **有时客户端会发生你想要跟踪的动作。对这些事件，建立一个「只记录所有进入消息」的日志端点会很有帮助。**
- **做法你已经见过：记录所有进入的请求，然后创建一个专门的 `/log.gif` 端点，它不缓存并返回一个 1 × 1 透明信标（beacon）。**

```javascript
var express = express = require('express'),
  logger = require('../request-logger.js'),
  noCache = require('connect-cache-control'),
  log = logger(),
  app = express(),
  port = 3000;
app.use( log.requestLogger() );
// Route to handle client-side log messages.
//
// Counter to intuition, client-side logging
// works best with GET requests.
// 
// AJAX POST sends headers and body in two steps,
// which slows it down.
// 
// This route prepends the cache-control
// middleware so that the browser always logs
// to the server instead of fetching a useless
// No Content message from its cache.
app.get( '/log.gif', noCache, log.route() );
app.listen(port, function () {
  log.info('Listening on port ' + port);
});
```

> [!note] 为什么客户端埋点用 GET（原文给出的机制解释）
> **"AJAX POST sends headers and body in two steps, which slows it down."**

> [!info] 原文瑕疵标注
> - 本段首行 `var express = express = require('express'),` —— **`express = ` 重复了一次**。
> - 本段注释说浏览器会缓存 "No Content message"，而前面 `log-only.js` 示例的注释说缓存的是 "OK message" —— **两处措辞不一致**。如实标注。

### Deciphering Data（p182）

- **"Logs don't do you any good if you have to sift through mountains of data to find the information you're really looking for."** —— **投资合适的工具帮你快速找到所需数据很重要。**
- **Google Analytics 开箱即提供大量数据记录、解析与可视化**，以及**记录自定义事件、设置要跟踪的自定义目标、性能剖析**等能力。**只要把 Google Analytics 加进你的技术组合，你就会得到大量可操作的数据。**
- **另一个获得应用洞察的好方法是把你的日志机制连接到数据挖掘工具，如 Splunk、Mixpanel 或 KISSmetrics。**

| 工具 | 特点（原文） |
|---|---|
| **Splunk** | **把堆积如山的日志变成可操作的运维情报（actionable operational intelligence）。它能从几乎任何机器数据源聚合数据，包括服务器日志、网络活动，甚至客户支持工单与电话日志。它有一种不可思议的能力去理解这一切，并让搜索数据与创建详细报告变得容易，报告能让你高亮出「对使用该数据的个人而言重要的故事」。**<br>例：**安全团队可以创建跨越多个系统追踪入侵者路径的自定义报告，而与此同时市场部的人正在看一张促销前后转化率变化的图。** |
| **Mixpanel** | 与 KISSmetrics 一样**更专注于理解 web 应用的重要指标**；**标榜创建与使用自定义 dashboard 来跟踪 KPI 的便利性** |
| **KISSmetrics** | **以其给你关于客户的详细洞察的能力为傲** |

### Conclusion（第 7 章，p169）

- **"There is a reason that airplanes have lots of dials on their dashboards."** —— 作为 ASP（应用服务提供商），**你的日志就是给那些仪表盘供数据的神经系统（nervous system）**。
- **如果你没有在投递「可执行的数据（actionable data）」，你就是在盲飞（flying blind）。**

> [!abstract] 第 7 章一句话收束
> 日志的 6 个目的（调试 / 运维 / 安全 / 审计 / 业务分析 / 病毒系数）不是可选项，而是**应用的中枢神经**；**Bunyan** 负责结构化输出，`/log.gif` 补上客户端，Splunk 类工具负责把数据山变成洞察。

---

## 第 8 章 Building RESTful APIs（p171）

> [!abstract] 本章主线
> 从「为什么要做 API」出发 → **漂亮 API 的四个目标**（Usable / Self-describing / Efficient / Responsive）→ 落到两条可用性原则（**Focus 聚焦** 与 **Consistency 一致**）→ 用 **资源化路由（resourceful routing）** 把 CRUD 映射到 HTTP 动词 → 再补上最关键的一步 **自描述：超媒体（H-Factors / **HATEOAS** / Siren / Jade / Jiron）** → 最后是 **响应式参数** 与 **速度优化清单**。

### What is an API?（p171）

- **在 [[REST]]ful API 的语境下，API 特指：允许用户与应用「通过 HTTP、使用 REST 架构（REpresentational State Transfer）」与你的应用交互的接口。**
- REST 的极简概述见第 1 章 "RESTful JSON Web Services"（p6），本章会深入。

### Why should you build an API?（p171）

| 理由 | 说明 |
|---|---|
| **① 连接前端与后端** | 你总得有一种方式把 UI 连到后端资源：**数据库、日志服务、以及通往第三方 API 的网关** |
| **② 把 API 的一部分公开** | Facebook、Twitter、Google Maps、Amazon 的共同点是**都提供公开 API**，让开发者为平台增值 |
| **③ 从 app 升级为 platform** | **有了公开 API，你的应用就不只是一个 app，而是一个平台**：别的开发者会蜂拥而来集成，把你的 app 曝光给新用户，并让它对老用户更有吸引力（因为能和他们已有的工具协同） |

> [!quote] Brandon Satrom 在 Fluent 2013 上说
> **"API design is developer UX"。** 对开发者友好很重要 —— **包括对你自己友好**。

- **你的 API 必须：易学（easy to learn）、易用（easy to use）、易探索（easy to explore）、快（fast）。**
- **这一切从设计开始。设计应该是被规划过的** —— 不是说你要能预测未来，而是**要把 API 建成「能随着时间优雅地变化」而不是「丑陋地变化」**。

#### Beautiful APIs（p171–p172）

- **Usable 可用**：提供有用的服务，且不把用户搞糊涂
- **Self-describing 自描述**：**别让 API 用户去读手册，把手册嵌进 API 里**
- **Efficient 高效**：**带宽是贵的**，别发超出用户需要的数据
- **Responsive 灵敏**：让 API 尽快响应

> [!tip] 四个目标 ↔ 四条特性的映射（必背）
> - **Easy to learn = usable + self-describing**
> - **Easy to use = usable + self-describing + efficient**
> - **Easy to explore = self-describing + usable + responsive**
> - **Fast = efficient + responsive**

---

### Usable（p172）

- **两条能提升可用性、缩短新开发者上手时间的基础原则：**

| 原则 | 含义 |
|---|---|
| **Focus 聚焦** | **你的 API 整体、以及每个 endpoint 的用途，光靠与 API 交互就应该能看明白** |
| **Consistency 一致** | **同一个 API 内的每个资源都应该共享相同的约定** |

#### Focus（p173）

- **只呈现用户需要的信息，消除杂波。** 如果你的应用是给音乐爱好者的，**就别提供菜谱或抽象艺术的链接**。
- **听起来简单，实际深得多，而且「缺乏聚焦」困扰着大量 API。**
- **典型反例：嵌套对象（nested objects）** —— 把关联数据直接内嵌进响应里。方便，但也**容易让人困惑**；**别在用户只想找一小撮特定子集时，用巨大的记录把他们淹没**。

> [!warning] 反面教材：音乐专辑 API 的嵌套地狱（原文示例，原样保留）
```json
{
  "id": "chmzq50np0002gfixtr1qp64o",
  "name": "Settle",
  "artist": {
    "id": "chmzq4l480001gfixe8a3nzhm",
    "name": "Disclosure",
    "tourDates": [
      {
        "id": "chmzq45yn0000gfixa0wj6z9j",
        "date": "Sat Oct 19 2013",
        "name": "Treasure Island Music Festival",
        "location": "San Francisco, CA, US",
        "attending": [
          {
            "id": "chmzq7tyj0003gfix0rcylkls",
            "name": "Guy Lawrence"
          },
          {
            "id": "chmzqougy0004gfixuk66lhv4",
            "name": "Howard Lawrence"
          }
        ]
      }
    ]
  },
  "...": "..."
}
```

- **如果用户只是想要「专辑名 + 艺人名」的列表，上面就是过载（overload）。**

> [!tip] 聚焦后的版本（推荐形态）
```json
{
  "id": "chmzq50np0002gfixtr1qp64o",
  "name": "Settle",
  "artist": "Disclosure",
  "artistId": "chmzq4l480001gfixe8a3nzhm",
  "coverImage": "/covers/medium/zrms5gxr.jpg",
  "year": "2013",
  "genres": [
    "electronic", "house", "garage", "UK garage",
    "future garage"
  ]
}
```

- **要点：你得到的是艺人名字（几乎任何专辑列表都要显示它）+ 一个可用来进一步查询的 ID。** 默认要合理，想要更多也能轻松拿到。
- **"Focus may be the most important principle of good UX, whether you're designing the UI for a shopping cart or the shopping cart's API."**

#### Consistency（p174）

- **一致性 = 让用户在学习使用你的服务时能建立在已有知识之上。** 学会完成一个任务后，就能把这份学习迁移到下一个任务。
- **两条做法：**
  1. **使用标准 [[REST]] 约定**
  2. **为 endpoint 选定一种风格，并对每个 endpoint（包括错误）坚持同一种风格**

#### Use common conventions（p174）

- **REST 内置了大量一致性。遵守 REST 约定，能让你的 API 在内部、以及和用户可能熟悉的其他 API 之间都更一致。**

> [!note] REST 的定义性特征：不是 RPC
> - **REST 不处理远程过程调用（RPC），它只关心状态的转移（transfer of state）。**
> - **差别是「动词 vs 名词」**：调用一个过程 = 你让 API **做** 某事；转移状态 = 你**分享**关于某物的数据。
> - **RPC 是面向控制的（control oriented），REST 是面向数据的（data oriented）。**
> - **面向数据的好处：能映射到任何领域，而不必把该领域的知识嵌进客户端。**

- **成功与一个 RESTful API 交互所需的全部信息，都应该包含在三处：**
  1. **协议**（HTTP URIs、GET、POST 等）
  2. **媒体类型**（解释消息的规则）
  3. **来自服务器的消息**（超链接、模板等）
- **REST 的目标是避免客户端应用与服务器应用耦合。** 成功的 REST 客户端应该能浏览**完全无关的** RESTful API。
  - **最明显的例子是浏览器**：它在你访问之前对网站一无所知，全靠浏览文档里的超链接来探索。
  - **通用 JSON 超媒体浏览客户端的例子：Jsonary。**
- **一致性不只利于可用性，也极利于可维护性**：它把客户端与服务器解耦，**API 的变更可以在不破坏既有客户端的情况下发布**。

##### 尊重 HTTP 方法 & Method override（p175）

- **REST 的一个要求是尊重协议定义的方法。** 除极少数例外（如 p156 "Logging Requests" 里讲的 `/log.gif` 跟踪像素 hack），**不要在该用 POST/PUT 时用 GET**。
- **例外应该是对规范或实现漏洞的「实用变通」，并且要抱着「它终将过时」的预期去做。**

| 变通动机 | 场景 |
|---|---|
| **HTML 表单只支持 GET 和 POST** | 想让用户不用 JavaScript 也能用 API 的其他功能，就得做实用让步 |
| **IE 8 的 PATCH** | IE 8 支持 PATCH，**但只能通过专有的 ActiveXObject for XMLHTTP** |

- **方法覆盖（method override）**：通过 **`X-HTTP-Method-Override` 头**（常见约定），**或请求中一个可选的 `_method` 键** 来指定想模拟的方法。

```javascript
// You need to parse the body to get the method param:
app.use( express.json() );
app.use( express.urlencoded() );
// Now methodOverride() will work:
app.use( express.methodOverride() );
```

- **真正要做对的是：对支持这些方法的客户端，你尊重正确的方法。** 这样现代客户端能一致地按正确方式做事，而 `methodOverride()` 只是给遗留客户端的 fallback。

> [!info] 原文笔误标注
> 原文写的是 "simply POST the form with `_methdod` parameter set to PUT" —— **`_methdod` 拼写错误（多了一个 d）**，正确应为 `_method`。如实标注，未擅自改写。

##### 405 vs 404 & 完整服务骨架（p176–p177）

- **如果你的服务器对某资源支持某些方法，那么对其他所有方法应返回 `405 Method Not Allowed`，而不是 `404 Not Found`。** 文档说 endpoint 在那儿，用户却拿到 404，这很困惑。

```javascript
app.get( '/albums', albumHandler() );
app.all('/albums', function (req, res, next) {
  var err = new Error();
  err.route = '/albums';
  err.status = 405;
  next(err);
});
```

- **如果你用了能捕获所有路由错误并投递合适错误信息的错误处理中间件（见 p174 "Logging Errors"），这样就够了。否则（不推荐）可以这样：**

```javascript
app.get( '/albums', albumHandler() );
app.all('/albums', function (req, res, next) {
  res.send(405);
});
```

> [!warning] 为什么后一种「不推荐」
> - **缺点是：以后想为错误加自定义 JSON 响应（附上有用链接指向可用方法）时，你得把所有自己处理错误的路由 endpoint 一个个找出来改。**
> - **两个例子还有一个共同严重问题：它们返回 `Content-Type: text/plain`。** 你在建的是工作在 `application/json` 媒体类型上的 API，这种不一致会让用户困惑。

- **用错误处理那一节讨论的 `express-error-handler` 模块，要记的东西少得多：**

```javascript
app.get( '/albums', albumHandler() );
app.all( '/albums', errorHandler.httpError(405) );
```

> 这一句会**以 `application/json` 投递 405 消息**。

> [!tip] 完整骨架（原书 p176–177，原样保留 —— 可直接当 Express API 模板背）
```javascript
'use strict';
var express = require('express'),
  http = require('http'),
  logger = require('bunyan-request-logger'),
  errorHandler = require('express-error-handler'),
  app = express(),
  log = logger(),
  server,
  port = 3000;

app.use( express.json() );
app.use( express.urlencoded() );
app.use( express.methodOverride() );
app.use( log.requestLogger() );

// Respond to get requests on /albums
app.get('/albums', function (req, res) {
  res.send({
    chmzq50np0002gfixtr1qp64o: {
      "id": "chmzq50np0002gfixtr1qp64o",
      "name": "Settle",
      "artist": "Disclosure",
      "artistId": "chmzq4l480001gfixe8a3nzhm",
      "coverImage": "/covers/medium/zrms5gxr.jpg",
      "year": "2013",
      "genres": [
        "electronic", "house", "garage", "UK garage",
        "future garage"
      ]
    }
  });
});

// Deliver 405 errors if the request method isn't
// defined.
app.all( '/albums', errorHandler.httpError(405) );

// Deliver 404 errors for any unhandled routes.
// Express has a 404 handler built-in, but it
// won't deliver errors consistent with your API.
app.all( '*', errorHandler.httpError(404) );

// Log errors.
app.use( log.errorLogger() );

// Create the server
server = http.createServer(app);

// Handle errors. Remember to pass the server
// object into the error handler, so it can be
// shut down gracefully in the event of an
// unhandled error.
app.use( errorHandler({
  server: server
}) );

server.listen(port, function () {
  console.log('Listening on port ' + port);
});
```

> [!note] 骨架里的三个关键点
> 1. **`app.use( express.json() )` 与 `express.urlencoded()` 必须放在 `methodOverride()` 之前** —— 因为要先解析 body 才能拿到 `_method` 参数。
> 2. **`app.all('*', errorHandler.httpError(404))`** —— Express 自带 404 handler，但**它投递的错误不会与你的 API 保持一致**。
> 3. **把 `server` 对象传进 `errorHandler()`** —— 这样遇到未处理错误时能**优雅关机**。

> [!info] 原文瑕疵标注
> 原文 "If you use the express-error-handler module in discussed the section on error handling" —— **介词结构错乱（应为 "discussed in the section..."）**，属原文编辑瑕疵，如实标注。

#### Resourceful routing（p178）

- **场景**：给专辑集合加封面图。UI 暴露一个通过 HTTP 选择专辑封面的入口；服务器去取图、编码，并把缩放/编码后的图像加进专辑记录。
- **不要暴露 `/encode-image` 这种 endpoint，而是直接 `PUT /albums/123`：**

```http
PUT /albums/123:
{
  "coverSourceURL":
    "http://cdn2.pitchfork.com/news/50535/f40d167d.jpg",
  "id": "chmzq50np0002gfixtr1qp64o",
  "name": "Settle",
  "artist": "Disclosure",
  "artistId": "chmzq4l480001gfixe8a3nzhm",
  "year": "2013",
  "genres": [
    "electronic", "house", "garage", "UK garage",
    "future garage"
  ]
}
```

- **路由检查 `coverSourceURL` 是否存在 → 抓取 → 处理图像 → 把这个键替换成：**
  `"coverImage": "/covers/medium/zrms5gxr.jpg"`

> [!abstract] 资源化路由的核心心智模型
> **资源描述你的数据，用名词表示；HTTP 提供操作名词的动词。**

- **第 1 章就出现过的基本操作集：**
  - **创建一个新条目 → HTTP POST**
  - **取回一个资源表示 → HTTP GET**
  - **更新（替换）资源 → HTTP PUT**
  - **删除资源 → HTTP DELETE**

- **上面漏了 PATCH** —— 自 IE 7 起主流浏览器大多支持，但你仍需要前面提到的 `methodOverride()` hack。

##### CRUD 之外：PUT 用于创建（p179）

- **CRUD 长期以来是处理记录的便捷方式，但作为默认的状态操作方式，它可能已经过了有用期。**
- **它是对 REST 架构过于简化的看法，也许不是最好的方式。比如 PUT 经常被用于资源创建。**

> [!tip] PUT 的两大优势（必背）
> 1. **幂等（idempotent）**：**同样的资源 PUT 两次，不会有任何变化。**
>    - **经典例子是购物车下单**：如果你 POST 一次订单再 POST 一次，**会触发两次不同的结账**，这大概不是用户想要的。**这就是为什么你 POST 了东西再点后退键时会看到警告 —— 浏览器会警告数据将被再次提交。**
>    - **如果你是服务端实现者，强制 PUT 操作的幂等性是你的责任。**
> 2. **支撑离线可用**：要离线可用，就必须能**在客户端创建一条完整记录，而不必先连服务器去取新记录的 ID**。
>    - **用 PUT 做资源创建还能影响应用的感知性能** —— 用户不必每次创建东西都等一个 spinner，体验会顺滑得多。
>    - **当然，你仍然要校验客户端最终发来的所有数据。尽早校验，并在应用察觉到错误时处理它们。**
>    - **随着实时协作功能进入越来越多的应用，优雅地解决数据冲突正成为应用设计的必要组成部分。**

##### 路由映射（p179）

- **资源就是一组相关数据，比如前面提到的 `/albums` endpoint。路由可以这样映射（关于正确的映射，意见有分歧）：**

| 方法 + 路径 | 动作 |
|---|---|
| `GET /albums` | index |
| `POST /albums` | create, return URI |
| `GET /albums/:id` | show |
| `PUT /albums/:id` | create or update |
| `DELETE /albums/:id` | destroy |

**① 让 index 路由更像一个 index：**

```javascript
// GET     /albums    ->  index
app.get('/albums', function (req, res) {
  var index = map(albums, function (album) {
    return {
      href: '/albums/' + album.id,
      properties: {
        name: album.name,
        artist: album.artist
      }
    };
  });
  res.send(index);
});
```

```json
{
  "chmzq50np0002gfixtr1qp64o": {
    "href": "/albums/chmzq50np0002gfixtr1qp64o",
    "properties": {
      "name": "Settle",
      "artist": "Disclosure"
    }
  }
}
```

**② 支持 POST（创建并返回 URI）：**

```javascript
// POST    /albums    ->  create, return URI
app.post('/albums', function (req, res) {
  var id = cuid(),
    album = mixIn({}, req.body, {
      id: id
    });
  albums[id] = album;
  res.send(201, {
    href: '/albums/' + id
  });
});
```

**③ 给 `/albums` index 投递有用的消息：**

```javascript
// Send available options on OPTIONS requests
app.options( '/albums', function (req, res) {
  res.send(['GET', 'POST', 'OPTIONS']);
});
// Deliver 405 errors if the request method isn't
// defined.
app.all( '/albums', errorHandler.httpError(405) );
```

**④ 让用户拿到某张专辑的更多细节：**

```javascript
// GET     /albums/:id    ->  show
app.get('/albums/:id', function (req, res, next) {
  var id = req.params.id,
    body = albums[id],
    err;
  if (!body) {
    err = new Error('Album not found');
    err.status = 404;
    return next(err);
  }
  res.send(200, body);
});
```

**⑤ 允许用户用客户端生成的 ID PUT 完整专辑：**

```javascript
// PUT     /albums/:id    ->  create or update
app.put('/albums/:id', function (req, res) {
  var album = mixIn({}, req.body),
    id = req.params.id,
    exists = albums[id];
  album.id = id;
  albums[id] = album;
  if (exists) {
    return res.send(204);
  }
  res.send(201, {
    href: '/albums/' + album.id
  });
});
```

**⑥ 用户需要删除专辑的方法：**

```javascript
// DELETE  /albums/:id    ->  destroy
app.delete('/albums/:id',
    function (req, res, next) {
  var id = req.params.id,
    body = albums[id],
    err;
  if (!body) {
    err = new Error('Album not found');
    err.status = 404;
    return next(err);
  }
  delete albums[id];
  res.send(204);
});
```

**⑦ `/albums/:id` endpoint 也需要自己的有用错误：**

```javascript
// Send available options on OPTIONS requests
app.options( '/albums', function (req, res) {
  res.send(['GET', 'PUT', 'DELETE', 'OPTIONS']);
});
// 405 Method Not Allowed
app.all( '/albums/:id', errorHandler.httpError(405) );
```

> [!warning] 到这里只是 RESTish，不是 REST
> **"A lot of people think that if they've got this far, they've created a RESTful API. It's RESTish, but…"** —— 别忘了那四个目标：**易学 / 易用 / 易探索 / 快**。它是 RESTish 且 resourceful 的，但**还差最关键的一步：自描述**。

> [!info] 原文瑕疵标注
> - 本组示例中的 `map()`、`mixIn()`、`cuid()` **均未给出 require/定义**，原文默认读者自行引入（作者自己的库）。如实标注。
> - 第 ⑦ 段 `app.options('/albums', ...)` 返回的却是 `['GET','PUT','DELETE','OPTIONS']`，而按上下文应为 `/albums/:id` 的 options —— **疑似原文 endpoint 未同步修改**。如实标注。

---

### Self-Describing: Hypermedia（p182）

- **Hypertext 超文本**：带内嵌引用、指向其他文本资源的文本资源。
- **Hypermedia 超媒体**：把这个概念应用到富媒体资源（图像、视频、音频）。
- **Web 起步于建立在超文本资源上的系统，此后演化成建立在超媒体资源上的系统。**

#### Affordances（p182）

> [!quote] Roy T. Fielding
> **"When I say Hypertext, I mean the simultaneous presentation of information and controls such that the information becomes the affordance through which the user obtains choices and selects actions."**

- **Affordance（可供性）= 你能在某个资源上执行的所有可能动作。** 在超媒体语境下，一个 affordance 可能是一个可点击的链接，或一个用来操作资源的表单。**你键盘上的按钮「可供按下」，鼠标「可供移动光标」。**
- **Roy Fielding 设想了一种架构风格：API 的所有 affordance 都通过超媒体投递。**
- **Mike Amundsen 更进一步，规定了九种不同的 affordance**（详见他的 *Building Hypermedia APIs with HTML5 and Node*, O'Reilly, 2011），他称之为 **H-Factors**，分两类：

**① Link support（链接支持）**

| 因子 | 含义 |
|---|---|
| **[LE] Embedding links** | 抓取一个被链接的资源并**内嵌**进当前资源 |
| **[LO] Outbound links** | 创建导致**导航到另一个资源**的链接 |
| **[LT] Templated queries** | 告诉客户端**如何查询**一个资源 |
| **[LN] Non-idempotent updates** | 重复执行会改变状态的更新（**unsafe updates**，例如 POST） |
| **[LI] Idempotent updates** | 重复执行**不会**改变状态的更新（**safe updates**，例如 PUT） |

**② Control data support（控制数据支持）**

| 因子 | 含义 |
|---|---|
| **[CR] Modify control data for read requests** | 例如 HTTP `Accept-*` 头 |
| **[CU] Modify control data for update requests** | 例如 HTTP `Content-*` 头 |
| **[CM] Modify control data for interface methods** | 例如 在 POST 与 PUT 之间选择 |
| **[CL] Modify control data for links** | 给链接增加语义（relations）；例如 `rel` 属性 |

- **HTML 还有两个值得一提、但不属于上述「面向转移」的 H-Factors 的 affordance：**
  - **Specify presentation rules 指定呈现规则** —— 例如 **CSS**
  - **Specify behavior 指定行为** —— **Code on demand 按需代码**（见 Roy Fielding 著名的 REST 论文 *Architectural Styles and the Design of Network-based Software Architectures*）；例如 **JavaScript**
- **一种媒体类型提供的 affordance 越多，你就越接近 **HATEOAS**。**

#### HATEOAS（p183）

- **HATEOAS = Hypermedia As The Engine Of Application State。** 一项重要但常被忽视的 API 改进手段。
- **本质：服务器把客户端与你的 API 交互所需的信息交给客户端，这样客户端就不必记住「带外信息（out-of-band information）」，比如 endpoint URL、数据格式、可用特性等等。**

> [!quote] Roy T. Fielding，《REST APIs must be Hypertext Driven》
> **"All application state transitions must be driven by client selection of server-provided choices that are present in the received representations or implied by the user's manipulation of those representations [...] Failure here implies that out-of-band information is driving interaction instead of hypertext."**

- **思想是把客户端与服务器解耦，使它们字面上是两个完全独立的应用。**

> [!tip] HATEOAS 的五大优势（必背）
> 1. **API 更可浏览、更自文档化。**
> 2. **你可以随时升级或修改 API 而不破坏客户端，所有客户端会自动收到变更。**
> 3. **降低长期维护成本** —— 客户端对你的 API 假设得越多，你为支持变更要写的逻辑就越多。
> 4. **客户端对临时变更更适应** —— 例如某个 host 不可达时，你可以在超链接里更新 URI。
> 5. **可以用「链接的有无」替代传统的**功能开关**系统** —— 换句话说，**所有客户端特性之所以存在，是因为 REST 服务告诉客户端这些特性存在。**

> [!abstract] 达到这个 affordance 水平的经验法则
> **在 API 设计的同时并行写一个客户端测试实现，看你的客户端能否在遵守一条简单规则的前提下完成所有需要做的事：**
> ### Code to the media type, not to the message.
> **意思是：客户端应该知道「解释消息的规则」，但不应该知道「消息本身的内容」。**
> 如果你能在这个限制下成功构建应用，你就能达到高度的**松耦合**，客户端会对 API 变化非常灵敏。

- **两个主要缺点：**
  1. **开发者教育与合规** —— 一旦你把链接投递给客户端，就很难阻止他们把这些链接硬编码进自己的应用。
  2. **效率** —— 如果为了拿到一个链接要先发一次请求再发一次，**你付的是两次服务器往返而不是一次**。

| 缺点 | 缓解手段 |
|---|---|
| 开发者教育/合规 | **为资源消费者写好 SDK**。SDK 包装你的 API 并遵守最佳实践；消费者有动力用 SDK（因为它让使用你的 API 更简单） |
| 效率 | **在 API 里提供能让客户端高效发现资源的 affordance，并在客户端缓存 URL**，使其不必每次都去查。好的 SDK 也能帮忙 |

- **真正 HATEOAS 化的一大优势：同一个 SDK 可以驱动一个组织内任意多个不同的 API 服务。** 甚至有可能做出一个**对任何依赖同一种超媒体类型的系统都可用的客户端 SDK**，前提是目标 API 提供了足够的 affordance。

#### HTML as an API Media Type（p185）

- **最近更大胆的 API 设计者在试验用 HTML 代替基于 JSON 的媒体类型与 API 通信。**
  - 理由是：**HTML 撑起了 REST 架构风格最大的成功案例**，而且已经支持许多其他超媒体类型缺失的特性，**包括能内嵌 JavaScript、以及能给输出加样式以便人类查看**。
  - 一个有趣的视角是：**网站和 API 字面上可以是同一个东西**，只要你在 HTML 里嵌入足够多的 affordance 来满足开发者的需求。
- **作者观点：这不是个糟主意，但 HTML 对此略显冗长（verbose）。而且 HTML 还缺几个关键 affordance（马上会看到）。有一个可能的替代方案。**

#### Jade（p185）

- **Jade 被设计为一种极简的模板标记，用来生成 HTML。它提供更轻量、更方便的语法，同时保留 HTML 的表达力。**

> [!tip] 用 Jade 表示 `/albums` 集合（原文示例，节选）
```jade
head
  title Order
body.order
  h1 Order
  ul.properties
    li.property
      label Order Number
        span.orderNumber 42
    li.property
      label Item Count
        span.itemCount 3
    li.property
      label Status
        span.status pending
  ul.entities
    li.entity.items.collection
      a(rel='http://x.io/rels/order-items',
        href='http://api.x.io/orders/42/items')
        | Items
    li.entity.info.customer
      a(rel='http://x.io/rels/customer'
        href='http://api.x.io/customers/pj123'),
      ul.properties
        li.property
          label Customer ID
            span.customerId pj123
        li.property
          label Name
            span.name Peter Joseph
  ul.actions
    li.action
      // Action is one of:
      // index, create, show, put, delete, patch
      // The method in html is determined by the
      // mapping between actions and HTML methods.
      form(action='create',
        href='http://api.x.io/orders/42/items',
        type='application/x-www-form-urlencoded')
        fieldset
          legend Add Item
          label Order Number
            input(name='orderNumber', hidden='hidden', value='42')
          label Product Code
            input(name='productCode', type='text')
          label Quantity
            input(name='quantity', type='number')
  ul.links
    a(rel='self', href='http://api.x.io/orders/42',
      style='display: none;')
    a(rel='previous', href='http://api.x.io/orders/41') Previous
    a(rel='next', href='http://api.x.io/orders/43') Next
```

- **等价的 HTML（原书 p186–187，原样保留）：**

```html
<head profile="http://ericelliott.me/profiles/resource">
    <title>Albums</title>
</head>
<body class="albums">
    <h1 class="title">Albums</h1>
    <ul class="properties">
        <li class="property">
            <p class="description">A list of albums you should listen to.</p>
        </li>
        <li class="property"><!-- A count of the total number of entities-->
        <!-- available. Useful for paging info.-->
        <label for="entityCount">Total count:</label> <span class="entityCount"
        id="entityCount">3</span></li>
    </ul>
    <ul class="entities">
        <li class="entity album">
            <a href="/albums/a65x0qxr" rel="item">
            <ul class="properties">
                <li class="property name">Dark Side of the Moon</li>
                <li class="property artist">Pink Floyd</li>
            </ul></a>
        </li>
        <li class="entity album">
            <a href="/albums/a7ff1qxw" rel="item">
            <ul class="properties">
                <li class="property name">Random Access Memories</li>
                <li class="property artist">Daft Punk</li>
            </ul></a>
        </li>
    </ul>
    <ul class="links">
        <li class="link">
            <a href="/albums?offset=2&amp;limit=1" rel="next">Next</a>
        </li>
        <li class="link">
            <link href="http://albums.com/albums" rel="self, canonical">
        </li>
    </ul>
</body>
```

#### Jiron（p187）

- **Jiron 是一种受 Siren 启发的超媒体类型，用 HTML 的语义对其做了扩展。**
- **纯 Jade 版本缺了几个重要 affordance：**
  - **幂等更新 [LI]**
  - **读取的控制数据 [CR]**
- **Jiron 能同时修好这两个问题。** 先看幂等更新，设想这样的语法：

```jade
form(method='put', href="/names/123")
  label(for='name')
  input#name
```

```html
<form method="PUT" href="/names/123">
  <label for="name"></label>
  <input id="name"/>
</form>
```

> （上面这段 HTML 是**坏掉的** —— 原生 HTML 不支持 PUT。）

- **你需要一种媒体类型，它包含能让你的客户端处理这类请求的信息。** 设想你的客户端所有请求都走 [[Ajax]]：**它拦截所有请求，抓取 method 参数，不检查就透传给服务器（信任服务器去做校验）。**
- **这样一来，服务器支持的任何方法都会自动被媒体类型和客户端同时支持。**
- **接下来需要一种方式让客户端在链接里向服务器索取这种新媒体类型：**

```jade
a(headers='Accept:application/vnd.jiron+jade') Some Jiron resource
```

```html
<a headers="Accept:application/vnd.jiron+jade">Some Jiron resource</a>
```

> **这允许你在点击链接时传递任意头。客户端会拦截所有链接激活并通过 Ajax 提供这些链接。**

- **回头再看那个 `/albums` 例子 —— 那不是普通的 HTML。它包含明显带有语义的 `class` 和 `rel` 属性。因为它实际上基于 Siren+JSON，是把 Siren 实体语义映射到 HTML 文档和 `ul` 元素上。**

| **Jiron 能做而 JSON 不能做的** | **Jiron 能做而 HTML 不能做的** |
|---|---|
| **用 JavaScript 链接投递「按需代码」**（包括你为特定 API 定制 Jiron 浏览器所需的任何客户端 SDK） | **支持任意方法类型。PUT、PATCH、DELETE？没问题。** |
| **投递默认模板，让直接在浏览器里浏览 API 变得愉快** | **在链接中支持头变更（header changes）** |
| **在用户直接浏览 API 时投递可点击的链接和可用的表单** | |
| **用 **CSS** 给默认视图加样式** | |
| **把人类可读的文本和媒体与超文本控件、affordance 交织在一起** —— 像 HTML，但专门为 API 结构化 | |

- **由于 Jiron 基于既有的 Jade HTML 模板语法，文档很容易用现有 Jade 工具和浏览器工具解释。** **Browserify** 用户可以用 `https://github.com/substack/node-jadeify`。**你也可以用 Browserify 导出一个 AMD 模块或独立模块给浏览器**，如果你不想在客户端用 Browserify 做模块管理。
- **在浏览器里用起来很简单：**

```javascript
jade.render('a.album(href="/albums/123") Pretty Hate Machine');
```

```html
<a href="/albums/123" class="album">Pretty Hate Machine</a>
```

- **现在你可以把它加到 documentFragment 里，用 CSS 选择器查询它。更好的是，直接糊点 CSS 上去原样渲染。拿 JSON 试试看。**
- **即使你用 Jiron，你仍然会用 URL 参数和 JSON body 给服务器发数据。这些格式被 web 服务器普遍理解，能省去你在服务端解析 Jiron 文档的麻烦。**
- **如果想支持 `application/vnd.jiron+html` 类型，或 Jiron over `text/html`，只要在把 Jade 模板发给客户端之前在服务端处理它即可。**

---

### Responsive APIs（p189）

- **不同的 API 消费者有不同的需求。让 API 对这些常常互相冲突的需求保持「响应性」，是提升 API 价值的一种方式。**
- **做法：查看请求参数，并根据用户的请求改变输出。以下是常被支持的请求选项：**

| 选项 | 说明 | 示例 |
|---|---|---|
| **Accept** | 允许用户请求替代的内容类型。至少要做到**以后能加** | — |
| **Embed** | **取回关联实体并就地内嵌** | `# Get all albums, embed artist representations`<br>`# in the response.`<br>`GET /albums?embed=artist` |
| **Sideline** | 另一种包含关联实体的方式。与 embed 类似，**只是原资源里只留下资源链接**；对被 sidelined 的资源，它作为**顶层元素**包含在返回的集合里，可按键查找 | `# Fetch the artist represented by the`<br>`# \`artist\` rel in the album \`links\``<br>`# collection.`<br>`GET /albums?sideline=artist` |
| **Sort** | 不同应用对排序复杂度要求不同，但**大多数应支持基础排序** | `GET /albums?sort=year+asc`<br>`GET /albums?sort=artist+asc`<br>`GET /albums?sort=year+desc,name+asc` |
| **Paging** | **记得返回相关链接，如 previous / next / first / last** | `GET /albums?offset=10&limit=10`<br>`# Or...`<br>`GET /albums?page=2&limit=10` |
| **Fields** | **只发送指定字段。默认响应其实只是给 fields 参数设了默认值** | `GET /albums?fields=name,year,artist` |
| **Filter** | **只显示匹配给定过滤条件的结果** | `GET /albums?artist="Disclosure"`<br>`GET /albums?year=1969,1977,1983,1994,1998,2013`<br>`GET /albums?year=1969,1977,1983,1994,1998,2013;keyword=EP`<br>`GET /albums?genre=!country` |

> [!note] Node 生态在这一块的工具链当时还很薄弱
> 值得关注的早期项目：**Fortune、Percolator、siren-resource**。
> **本章大部分示例是用 `siren-resource` 生成的** —— 它本来就为此而写，但它支持一些另外两个没有的有趣特性，**而且作者直言这些要点基本是照着 siren-resource 的 roadmap 抄的。**

---

### Optimizing for Speed（p191）

- **"You can have the best API design in the world, but if it's too slow, nobody will want to use it."** 以下是保持快速的快速建议：

| # | 建议 |
|---|---|
| 1 | **把所有常看的资源和查询放进内存缓存。考虑 [[Redis]] 或 Memcached** |
| 2 | **确保所有可缓存资源的 cache headers 和 ETags 都设置正确** |
| 3 | **确保你压缩了资源 endpoint。参见 `express.compress()` 或等价中间件** |
| 4 | **使用分页。让它在每个资源上自动生效，并确保强制一个最大页大小** |
| 5 | **流式输出大响应**，让用户代理能尽早开始处理 |
| 6 | **为所有常用于过滤与搜索的键建索引** |
| 7 | **限制对「需要处理时间」的查询的访问** |
| 8 | **避免不必要的网络调用。如果能把后端服务和 side-band 资源放在同一台服务器上，能砍掉大量延迟** |
| 9 | **避免不必要的 IPC 调用。如果能在一个库里完成你原本放在独立进程里做的事，就那么做 —— 除非那会拖慢事件循环** |
| 10 | **避免阻塞。在请求/响应周期内始终使用 Node 函数的异步版本。只有应用启动和命令行工具才考虑同步版本** |
| 11 | **查询处理始终使用非阻塞算法。不要用同步迭代器函数处理大集合。考虑 time slicing 或 workers** |
| 12 | **利用负载均衡把负载分摊到多个 CPU 核心。`cluster` 模块或 HAProxy 都能搞定。截至写作时 HAProxy 处理得更好，但 cluster 模块正在重写以提升性能** |
| 13 | **把所有静态资源卸载到 CDN** |
| 14 | **剖析你的应用性能。用 New Relic 这类应用监控工具发现潜在问题** |
| 15 | **做负载测试。在压力下仔细监控延迟与内存使用特征** |

> [!info] 原文瑕疵标注
> 建议 3 原文写作 `express.com press()` —— **是 `express.compress()` 因排版断行被拆开**，此处按原意合并，如实标注。

### Conclusion（第 8 章，p192）

- **这一章本身就可以写一整本书。在本书篇幅内不可能讲完为大规模生产做准备所需的全部 API 知识，但希望你已经接触到大部分关键概念，至少知道该 Google 哪些关键词。**

> [!abstract] 最佳实践清单（必背）
> - **使用一致的路由（consistent routing）。**
> - **把超媒体当作应用状态的引擎（**HATEOAS**）。**
> - **面向媒体类型编程，而不是面向 API 数据编程。**
> - **使用一种为你的应用提供了「正确数量、正确类型」的 affordance（H-Factors）的媒体类型。**
> - **考虑使用基于 HTML 的媒体类型的好处。**

> [!quote] 全书第 8 章最后一句
> **"The UX is the soul of an application; the API is the heart. Take the time to make sure your application has a good one. Your users will love you for it."**

---

## 第 9 章 Feature Toggle（p193）

> [!abstract] 本章主线
> **功能开关**（feature toggle）是**持续部署 / [[持续集成]]** 的基石：让未完成、未测试的代码也能进生产而不影响用户体验。本章讲三件事 —— **如何组织 feature（粒度与分组）**、**一个 feature 的生命周期（命名 → 开发 → staging → 生产测试 → 灰度 → 默认激活 → 完全集成）**、**客户端实现（CSS class + URL 参数）**。

- **Continuous deployment 持续部署**：以快速周期测试、集成并部署软件，以便尽快把 bug 修复和新特性交付给客户。**它作为**极限编程**与敏捷开发的基石获得广泛接受，在 SaaS 提供商中非常流行。**
- **Feature toggle 系统允许你在 feature 完成并可发布之前就把它集成进代码库。开发期间这些 feature 默认关闭；要打开必须手动启用。用这种方法，你可以把未完成或未测试的变更部署到生产系统，而不干扰用户体验。**
- **Feature toggle 能让软件集成周期以周、天甚至小时计，而不是月或年。它们是更广泛的持续集成系统中的必要组件。**
- **它们在创业圈很流行，也已在企业界获得广泛接受，包括 Facebook、Google、Yahoo、Adobe 等大公司。**

### Organizing Features（p193）

- **如何组织 feature，始于先决定「什么才算一个 feature」。想清楚之后，还要决定如何对 feature 进行分类或分组。**

#### Scale of a Feature（p193）

- **"Feature" 几乎可以指任何东西，从一个新页面/路由，到一个 select 元素上的附加选项。**
- **如何划分 feature 的范围由项目经理决定，但 feature 很容易做过头。作者的建议是：尽可能在页面/路由级别做 toggle。**

> [!warning] 核心原则：在尽可能大的尺度上开关
> - **Feature 应该在尽可能大的尺度上被开关。**
> - **例如你在做一个新页面，不应该对构建该页面用到的每一个操作都去检查 feature 是否开启，而应该在路由级别 toggle。**
> - **如果 feature 是页面上的一个新元素，就为那个元素创建一个新 view，并且只在 feature 被开启时才渲染那个 view。**
> - **API 也应该使用 feature toggle 系统，并且 API 同样应该能够在路由级别 toggle。**

> [!tip] 与超媒体 API 的联动（呼应第 8 章）
> **如果你用的是超媒体 API 和能感知超媒体的客户端，你可以仅仅通过在 API 中增删资源，就在客户端里开关 feature。**
> **例如，想禁用一个路由，只要把它从你的超媒体链接里移除，客户端就无法发现并使用该路由。**

#### Feature Groups（p194）

- **有时把 feature 分组很方便。对于被设计成互相交互的 feature，你绝对应该这么做。**

> [!example] user ratings 例子（贯穿本章）
> 你可能有 **user ratings** feature，允许用户给列表中的条目加星星和评论。**星星和评论都是 user-ratings 父 feature 的子 feature。如果 ratings 被关掉，用户既不能评论也不能加星。**
> **可以构建一张 feature-dependency graph（特性依赖图）来跟踪哪些 feature 互相依赖才能正确工作，然后同时开关它们。**

- **分组对市场营销也有用**：有时把几个激动人心的新 feature 打包成一个有新闻价值的发布是很有用的。**对依赖宣传周期来刺激增长的产品，工程必须提供制造有价值新闻事件的技术能力。**

> [!warning] 产品团队必须以现实的方式让市场团队参与进来
> **高管和市场部门不应该在 feature 进入测试阶段并接近完成之前就开始吹嘘发布日期。**
> **Feature 不需要在完成那一刻就发布。你可以把已完成的 feature 留到既定的市场活动，并在市场承诺交付的精确时刻拨动开关。由于这些 feature 已经部署进生产，它们会立即上线可用。**

- **Feature 通常也为每个环境分组为默认集合。一个默认集合通常包含将在下一个部署周期被打开的所有 feature。**

### Lifespan of a Feature（p195）

- **一个 feature 的创建始于命名与文档。在你写一行代码之前，先命名并描述这个 feature，连同它获得生产激活资格所需的任何标准。"User ratings" 可能就是个不错的 feature 名。**

| 阶段 | 要点 |
|---|---|
| **Development 开发** | **先写几个[[单元测试]]。这个 feature 做什么？你怎么用代码验证那个行为？** 例：「用户应该能够给条目打星评级」「用户应该能够评论条目」。**完成后再开始实现。你可以用 **CSS** 隐藏 feature，或把触发 feature 的代码行包在一个只在 feature 启用时才执行的条件块里。** |
| **Staging 预发** | **feature 可以被开关。通常，下一批生产部署默认值会在 staging 中默认开启。开发者和 QA 团队可以单独打开某些 feature 来验证它们工作正常、并与其他 feature 交互良好。**<br>用 user-ratings 举例：测试者可以只开评论、只开星级，或两者都开，**确保在任何 feature 配置下一切正常。之所以要给 feature toggle 设定生命周期，一个重要原因是各种 feature 组合会迅速激增，测试这些组合会变得不可管理。** |
| **Production Testing 生产测试** | **用 feature toggle，可以在不影响普通用户体验的情况下在生产中测试新 feature。把 feature 部署到生产后再跑一轮测试很重要；如果一个 feature 在 rollout 前被关闭了很久，那么在 rollout 之前应再次重复冒烟测试（smoke screen tests）。** |
| **Feature Rollout 灰度** | **在 staging 和生产环境中充分测试后，可以逐步 rollout 给总用户群的一个百分比。你可以从 10% 开始，然后逐渐增加。** **一定要在 rollout 期间跟踪关键指标，并准备好回滚对关键指标有负面影响的 feature toggle。** |
| **Default Activation 默认激活** | **意味着该 feature 在整个系统中默认激活，而不是按用户逐个激活。一个 feature 可以保持这个状态直到不再需要或逐步淘汰，也可以推进到完全集成状态。** |
| **Full Integration 完全集成** | **到了这一步就该从源码中移除 feature toggle，并从 feature 数据库中移除 feature 名。清理 feature 分支会降低代码复杂度，让后续维护更容易。** |

> [!tip] 灰度分层的价值（原文例子）
> **有可能简单的星级评分能改善指标，但评论会增加杂乱和干扰。渐进式 rollout 让你能在不出大损失的前提下评估对整体用户体验的影响。**

- **具体落到 user-ratings：看到百分比 rollout 的结果后，你可能想让星级成为默认，同时继续打磨评论的用户体验。到完全集成阶段，你会移除 user ratings 顶层 feature 和星级评级的条件代码；评论的 toggle 代码会保留，直到你找到一种不伤害用户体验的集成方式。**

> [!info] 关于 toggle console
> **有些应用有 feature toggle console，staging 和生产中的授权用户可以访问。这是支持手动测试的好策略。也常见让客户端通过 query parameter 开关 feature，以便自动化测试。**

### Implementation（p196）

- **在客户端，你可以基于 **CSS** class 的存在与否来显示和隐藏 feature。**

> [!tip] HTML 部分（原书 p196–197，原样保留）
```html
<!DOCTYPE html>
<html>
  <head>
    <title>Feature Toggle Demo</title>
    <style>
      li {
        display: inline-block;
        margin-left: 1em;
      }
      .new-feature {
        display: none;
      }
      .ft-new-feature .new-feature {
        display: inline-block;
      }
    </style>
  </head>
  <body>
    <p>Add <code>?ft=new-feature</code> to the end
      of the url to see the new feature.</p>
    <div class="menu">
      <ul>
        <li class="old-feature">Boring old feature</li>
        <li class="new-feature">New feature!</li>
      </ul>
    </div>
    <script src="../dist/feature-toggle-client.js">
    </script>
    <script>
      // Activate the feature toggle system.
      var ft = featureToggle();
    </script>
  </body>
</html>
```

- **通过在 body 标签上设置 `.ft-new-feature` class，你就能让这个 feature 出现在菜单里。**

> [!tip] 客户端脚本（原书 p197–198，原样保留；用到了 **Stampit** 与 **EventEmitter**）
```javascript
'use strict';
var union = require('mout/array/union'),
  contains = require('mout/array/contains'),
  EventEmitter = require('events').EventEmitter,
  stampit = require('stampit'),
  /**
   * Grab the url parameters and build a map of
   * parameter names and values.
   * @return {Object} params object
   */
  getParams = function getParams() {
    var params = {};
    if (location.search) {
      var parts = location.search.slice(1).split('&');
      parts.forEach(function (part) {
        var pair = part.split('=');
        pair[0] = decodeURIComponent(pair[0]);
        pair[1] = decodeURIComponent(pair[1]);
        params[pair[0]] = (pair[1] !== 'undefined') ?
          pair[1] : true;
      });
    }
    return params;
  },
  /**
   * Get a list of feature names from the url
   * parameters.
   * @return {Array} Features list
   */
  getParamFeatures = function getParamFeatures() {
    var features = getParams().ft;
    return features ? features.split(',') : undefined;
  },
  /**
   * Combine the list of base features with
   * the features passed in via URL parameters.
   * @type {Array} active features
   */
  getActiveFeatures =
      function getActiveFeatures(baseFeatures,
        paramFeatures) {
    return union(baseFeatures, paramFeatures);
  },
  /**
   * Takes an array of features and creates a class for
   * each of them on the body tag.
   * New features should be hidden in CSS by default
   * and revealed only when the feature toggle is set:
   *
   * .new-feature { display: none; }
   * .ft-new-feature .new-feature { display: block; }
   * 
   * @param {Array} features An array of active features.
   */
  setFlags = function setFlags(features) {
    var featureClasses = features.map(function (feature) {
        return 'ft-' + feature;
      }).join(' '),
      classNames = document.getElementsByTagName('body')[0]
        .className.split(' ').filter(function (className) {
          return !className.match(/^ft/);
        });
    document.getElementsByTagName('body')[0].className = 
      classNames.join(' ') + ' ' + featureClasses;
  },
```

> [!note] 客户端实现的三条机制（读完前四个函数可归纳）
> 1. **`getParams()`** —— 解析 `location.search`，用 `decodeURIComponent` 还原键值；**注意 `(pair[1] !== 'undefined')` 是与字符串 `'undefined'` 比较，不是 `typeof` 判断** —— 这里语义略微妙，如实标注。
> 2. **`getParamFeatures()`** —— 取 URL 参数 `ft`，**用逗号分隔支持同时开多个 feature**；没有时返回 `undefined`。
> 3. **`setFlags()`** —— 先把 body 上已有的 `ft*` class 全部过滤掉，再把 `ft-<feature>` 拼回去，**保证切换时不会残留旧开关**。

> [!warning] 语料截断说明
> 本轮分段读到 p198 末尾（`setFlags` 结束、`setFeatures` 刚开始处）即到段边界。**`setFeatures()` 的完整定义、`featureToggle()` 的 **Stampit** 组合，以及服务端部分将在下一段继续补充**，此处不臆造。

> [!tip] 承接上文：`setFeatures()` 的剩余部分（`active()` / `activate()` / `deactivate()` + **Stampit** 组合，原书 p198–200，原样保留）
```javascript
      activeFeatures = getActiveFeatures(baseFeatures,
        paramFeatures),
      methods = {
        /**
         * Check to see if a feature is active.
         * @param  {String} feature 
         * @return {Boolean}
         */
        active: function active(feature) {
          var testFeature = feature && feature.trim &&
            feature.trim();
          return contains(activeFeatures, testFeature);
        },
        /**
         * Activate a list of features.
         * @emits activated
         * @param  {Array} features 
         * @return {Object} this (for chaining)
         */
        /**
         * activated event.
         *
         * @event activated
         * @type {Array} activated features
         */
        activate: function activate(features) {
          activeFeatures = union(activeFeatures, features);
          setFlags(activeFeatures);
          this.emit('activated', features);
          return this;
        },
        /**
         * Deactivate a list of features.
         * @emits deactivated
         * @param  {Array} features 
         * @return {Object} this (for chaining)
         */
        /**
         * deactivated event.
         *
         * @event deactivated
         * @type {Array} deactivated features
         */        
        deactivate: function deactivate(features) {
          activeFeatures = 
            activeFeatures.filter(function (feature) {
              return !contains(features, feature);
            });
          setFlags(activeFeatures);
          this.emit('deactivated', features);
          return this;
        }
      },
      // Creates the feature toggle object by
      // composing these methods with an
      // event emitter using the Stampit
      // prototypal inheritance library.
      ft = stampit.compose(
        stampit.convertConstructor(EventEmitter),
        stampit(methods)
      ).create();
    // Kick things off by setting feature classes
    // for the current active features.
    setFlags(activeFeatures);
    return ft;
  };
module.exports = setFeatures;
```

> [!abstract] API 设计要点（这一小段是全书 **模块化** 与 **事件驱动** 思想的集中体现）
> - **`active(feature)`** —— 先 `feature.trim()` 再去 `contains()` 里查，容忍首尾空白。
> - **`activate(features)` / `deactivate(features)`** —— **都 `return this`，因此支持链式调用**（呼应第 2 章 Method Chaining）。
> - **两者都 `emit` 事件**（`activated` / `deactivated`），**因此 UI 可以订阅开关变化后重渲染**。
> - **`deactivate()` 用 `filter` + `!contains` 做差集**，而不是直接改数组。
> - **用 `stampit.compose( stampit.convertConstructor(EventEmitter), stampit(methods) ).create()` 组合** —— 把 Node 的构造函数式 `EventEmitter` **转成 stamp** 再与 methods stamp 组合，是 **Stampit** 处理「第三方构造函数」的标准手法。

##### 服务端：计算当前用户激活了哪些 feature（p200）

- **在服务端，你要检查 URL 参数和一个 features cookie（一份已保存的 feature 覆盖列表），从 feature 数据库取出当前激活的 feature 列表，然后把这些数据组合起来，计算出当前用户的当前激活 feature。**
- **服务端发出的 feature 列表常常受许多不同标准影响。**

> [!tip] 百分比灰度的小技巧（原书代码，原样保留）
```javascript
userPercentage = function userPercentage(userId, percent) {
  var id = parseInt(userId, 36);
  return (id % 100 < percent);
};
```

- **常见场景：你想把一个 feature rollout 给 20% 的用户。可以用一个巧妙的技巧，基于用户 ID 来计算用户百分位。**
- **当然这不会产生完全均匀的分布，但对于数以千计的用户社区，通常已经足够接近。**
- **其他常见标准包括：白名单用户、白名单用户组、用户注册日期、付费 vs 未付费用户、以及账户类型。**

> [!info] 原文瑕疵标注
> 原文列举标准时写作 "paid versus unpaid users, andtype of account" —— **`andtype` 缺一个空格**，应为 "and type of account"。如实标注。

### Conclusion（第 9 章，p200–p201）

- **Feature toggle 在集成过程中带来巨大收益，让公司能够发布更新，而不必经历「跨多个 feature 和多个团队协调一次发布」的噩梦。**
- **它们还让你能在真实的生产环境中测试新 feature，而不干扰用户体验。**
- **渐进式 feature rollout 让你能衡量一次变更的影响，并以对用户体验和生产力影响最小的方式回滚变更。**
- **"As you've seen, it's not hard to integrate feature toggles into your code, and it offers a great deal of value. It's no wonder that feature toggles have been adopted by so many industry-leading software teams."**

---

## 第 10 章 Internationalization（p203）

> [!abstract] 本章主线（很短，只有 3 页，但结论极硬）
> **国际化（i18n / l10n）= 把文本字符串、数字、日期、货币转换成本地化语言与表示的过程。** 最大的障碍是翻译，但**在走上那条路之前，你得先有让翻译成为可能的机制**。

- **当你构建的 web 应用在某个国家或文化里增长到（或接近）饱和点，扩展用户群最容易的方式就是扩展到其他文化。**
- **"So when is the right time to get started? Right now."**

> [!warning] 为什么必须一开始就规划（本章唯一的核心告诫）
> **翻译的最大障碍是：你必须提前规划，否则就得预算多得多的时间和精力，去费劲地通读整个应用、找出所有需要翻译的字符串，然后再事后补上支持。**
> **到目前为止，支持国际化最容易的方式是从一开始就规划好 —— 从你开始写模板的那一刻起。任何会显示给用户的字符串，都应该先经过一个翻译函数。**

> [!tip] 不要自己造轮子 —— 推荐库
> | 库 | 用途 |
> |---|---|
> | **Moment.js** | **日期** |
> | **i18next** | **字符串** |
> | **Globalize** | **字符串、数字、货币、百分比、日期**（微软出品，非常全面） |

- **Globalize 曾被慷慨捐赠给 jQuery 项目，但此后已独立出来，并改为支持 AMD 和 node 风格模块。你不需要用 jQuery 也能用 Globalize。**
- **Globalize 的一大优势是它使用了一个相当全面的区域信息数据库，这在 JavaScript 里很难匹敌 —— 它用的是 Unicode Common Locale Data Repository（CLDR）。**
- **CLDR 被许多顶级软件公司使用，包括 Apple、Google、IBM、Adobe。任何人都可以贡献。你可以把它看作全球化数据界的维基百科。**

> [!info] 原文瑕疵标注
> 原文 "You could think of it is the Wikipedia of globalization data." —— **`it is` 应为 `it as`**（"think of it as..."），属原文语法瑕疵。如实标注。

### 把翻译数据送到它该去的地方（p204）

- **选定方案后，下一个挑战是把你的翻译数据送到它需要去的地方。如果用户只需要一个 locale 集，把整份翻译目录都发给客户端是没有意义的。**
- **如果你所有模板都在客户端渲染，你可以：在页面加载时把一份默认翻译注进 page data，或异步调用去取翻译，或两者都做。**

> [!warning] 易错点：先确定 locale 再做首次渲染
> **有些应用会出现「页面先渲染，然后另一份翻译加载进来，页面再重渲染」的情况。那种情况会带来尴尬的用户体验，所以请务必在你调用首次页面渲染之前解析出首选 locale。**

- **一旦确定用户的 locale 偏好与默认值不同，重要的是把该信息存下来**，以便后续每次页面加载都能呈现他偏好的 locale 体验。
  - **设置一个包含该信息的 cookie 是个好主意。**
  - **把它存在服务端 session 里大概不是个好主意** —— **因为如果用户未登录，或 session 已过期，用户可能很难登录并找回他偏好的 locale 体验。**
- **不幸的是，在客户端不去询问就无法轻松获得用户真正的 locale 偏好。不过浏览器的请求头可以告诉你用户的偏好。有一个 express 的 locale 模块让最佳匹配变得容易获取：**

```javascript
var locale = require('locale'),
  // ... other requires ...
  // Tell locale which locales you support.
  supportedLocales = ['en', 'en_US', 'ja'];

// locale() returns a middleware function that pulls the
// req.headers["accept-language"] attribute and runs the value
// through locales.best(supported) to determine the closest
// matching locale.
app.use( locale(supportedLocales) );
```

- **拿到用户偏好后，把所需的 locale 数据与同一个响应负载打包在一起大概是个好主意**，这样你就不会承受额外一次请求的延迟损失。
- **大多数库都允许你从嵌在页面里的 JSON 数据对象加载翻译。例如 Globalize 提供了 `.loadTranslation()` 方法：**

```javascript
Globalize.loadTranslation('pt_BR', {
  greetings: {
    hello: "Olá",
    bye: "Tchau"
  }
});
```

```javascript
// Set the locale
Globalize.locale('pt_BR');
// Select the text you want to translate.
// Organized by path:
Globalize.translate('greetings/bye');
```

### Conclusion（第 10 章，p205）

- **"Remember, it's really hard to add translation capabilities to your app after the fact."** —— **养成习惯：从写下第一行代码的那一刻起，就把所有文本都过一遍 translate 函数。**
- **当你的应用冲破文化壁垒时，你会为那一点点额外的努力获得丰厚回报。**

> [!tip] 成本并不高（原文给出的真实价格）
> **如果你是小型开发者、觉得翻译可能超出你的能力范围，你可能会惊讶：One Hour Translation 和 Tethras 这类服务每词收费不到 $0.20，且没有最低消费。按这个价格，你花几百美元就能翻译一个相当复杂的应用。**

---

## Appendix A JavaScript Style Guide（p207）

> [!abstract] 附录主线
> 你不需要了解 JavaScript 的晦涩内部机制也能做很多有用的事，**但如果你打算写一个上万行代码的应用，你就需要再深挖一点**。本附录覆盖一些能帮你构建「仍然可维护的大型应用」的基础。**强烈推荐 Douglas Crockford 的《JavaScript: The Good Parts》。**

### Example Tests（p207）

- **现实世界中的应用是脆弱的。当你改动它们时，东西经常会坏，你需要一种简单的方法来检测那些坏掉的东西，以便在你的用户受影响之前修好它们。**
- **手工 QA 是一个昂贵、耗时且乏味的过程，而且代码库越大，这份工作就越重。一个被普遍接受的解决方案是：写测试，确保你的代码做你期望的事。**
- **测试也能辅助调试。当大量组件交互（常常是间接交互）时，很难说清 bug 藏在哪个组件里。如果你有一套测试，某个组件坏了，你会立刻被提醒哪个组件的行为与设计不符。**

> [!note] 本书的测试约定
> - **全书示例中使用 **QUnit** 测试。** QUnit 是一个 JavaScript [[单元测试]]框架，**会在你引入它的任何页面上生成清晰可读的测试输出。它是 jQuery 使用的测试套件。**
> - **除非你看到另有说明的注释，否则可以安全地假定所有测试都通过。**

```javascript
var highPass = function highPass(number, cutoff) {
    if (number >= cutoff) {
      return true;
    } else {
      return false;
    }
  },
  lowPass = function lowPass(number, cutoff) {
    if (number >= cutoff) {
      return true;
    } else {
      return false;
    }
  };

module('Filter Examples');
test('highPass', function () {
  ok(!highPass(2, 5), 'Lower values should not pass.');
  ok(highPass(8, 5), 'Higher values should pass.');
});
test('lowPass', function () {
  ok(lowPass(2, 5), 'Lower values should pass.'); // Fails
  ok(!lowPass(8, 5),
    'Higher values should not pass.'); // Fails
});
```

- **第一个测试按写下的样子通过。第二组测试失败，因为 `lowPass()` 里的逻辑需要反转：**
  `if (number >= cutoff) {` → `if (number <= cutoff) {`

### QUnit Primer（p208）

- **本书演示了几个 QUnit 函数：`module()`、`test()`、`ok()`、`equal()`。**

| 函数 | 用法 | 说明 |
|---|---|---|
| **`module()`** | `module('Name');` | **让你在测试输出里把相关功能分组。name 参数可以是任意字符串。** |
| **`test()`** | `test('Name', function () { /* Your assertions here... */ });` | **让你命名并定义单个模块测试。所有断言都放在 test 里面。** |
| **`ok()`** | `ok(true, 'Description');` | **测试一个表达式的真值性（truthiness）。第一个参数可以是任何你想求值的表达式；若为 truthy 则断言通过。** |
| **`equal()`** | `equal(a, true, 'a should be true.');` | **比较两个值的相等性。** |

> [!tip] 断言描述怎么写（作者的个人风格）
> **描述怎么写都行，但我喜欢写成 "Subject should verb"，例如 "User should exist"、"Valid input should pass"。**
> **如果你发现自己要写 "Subject should be..."，考虑改用 `equal()`。**

### Code Quality（p209）

- **当你为了应用开发而使用 JavaScript 时，风格变得比在一次性脚本的语境下更重要。如果代码风格和约定被一致地使用，代码更易读。**
- **这并不是说你的风格不应该随着技艺磨练而演进 —— 而是说它应该收敛到一套其他开发者可以学习和使用的标准。**
- **有些风格选择是任意的，但 JavaScript 社区中已经涌现出许多最佳实践。本节覆盖几个你应该知道的较重要的风格考量。**

> [!tip] 收敛到代码质量标准最容易的方式
> **开始用 JSLint 之类的工具 lint 你的代码。Linters 扫描你的源代码找语法错误（JSLint 还会找一些风格错误）。**

- **使用 lint 工具最明显的理由是：它可以是极有价值的调试资产。大多数 bug 都是语法错误的结果。如果一个工具能帮你快速消除代码中所有与语法相关的 bug，你会看到生产力的巨大提升。**
- **JSLint 强制的某些风格选择在 JavaScript 社区引发了争议，但即使你不同意作者 Douglas Crockford 关于 JavaScript 风格的每一点，重要的是要透彻理解那些选择为什么被做出。**
- **更重要的是，用 JSLint 这样的自动化工具是在整个代码库中强制执行最低代码质量与风格水平的最佳方式。以我的经验，让所有开发者在同一页上，值得在风格上做一点牺牲。**
- **如果你做得到这些取舍，你在生产力上的收获是非凡的。**
- **然而，如果你做不到 JSLint 规定的一两个取舍，也有一个适合你的工具：JSHint。在 JSHint 里，规则更灵活。**

> [!warning] 作者提醒
> **在决定忽略 JSLint 的建议之前要仔细思考。虽然其中一些乍看之下可能显得任意，但它们的存在都是有原因的。**

### Best Practices Quick Reference（p210）

> [!note] 作者的自白（关于风格规范的立场）
> **"Any time somebody starts dictating style, there is an inevitable backlash."** Crockford 对 JSLint 强制的风格规定 famously 毫不道歉，并坚定认为每个人都应该按他偏好的配置使用它。**我很尊重他投入的工作，但我对风格的看法更灵活一些。**
> **本节不该被当作福音，而是为了让你开始思考、帮你理解可以如何提高所写代码的整体质量。如果你的风格从不偏离我在本书中推荐的风格，我认为那是不幸的。我不想看到 JavaScript 风格停滞；我想看到它随着我们作为一个社区学到新东西而改进。**

#### Indentation: Be Consistent（p210）

- **Tab 还是空格？** 人们常有非常强烈的感受，但两者各有优点：

| Tab 派 | Space 派 |
|---|---|
| **省按键** | **大多数编辑器会自动用空格替代 tab**，并支持具有类似显示特性的「软 tab」 |
| **永远不会有隐藏的空白字符** | **可以用更细粒度的空白控制把代码对齐得更好** |
| **允许用户设置自己的缩进显示偏好** | |

- **"All good points. Too close to call a clear winner."**
- **重要的是：你选一个并坚持下去。如果你是团队协作，团队所有成员都应该使用同一标准。**

#### Use Semicolons（p211）

- **JavaScript 圈子里最近有一个日益增长的运动，主张使用一种省略可选分号的风格。当 JavaScript 运行时遇到「应该有个分号才能理解代码但找不到」的情况时，它会自动插入一个分号。这个行为叫 automatic semicolon insertion（ASI）。**
- **这种新风格依赖 ASI 来为引擎生成可执行的合法 JavaScript 代码。**
- **作者观点："In my opinion, this style should be avoided in the short term but maybe embraced in the long term."**

> [!warning] 问题不在风格本身，而在工具链
> **只要你遵守几条简单规则，它是可读且可行的。Less syntax is sometimes more.**
> **问题在于：目前据我所知没有任何自动化 lint 工具能在「分号不需要时忽略你的缺失」的同时，高亮出「省略分号会导致 ASI 无法解决的歧义」的错误情况。**
> **Lint 工具极有价值，而缺失分号是最常见的 bug 来源之一。我不能推荐一种会要求你放弃有用 lint 规则的风格。**

- **无论你怎么做，不要干脆把全部分号都去掉。有时分号是必须的。以下测试全部因缺失分号而失败：**

```javascript
test('Missing semicolon before +', function () {
  var a = 1 + 1
    +'3';
  equal(a, 2,
    'a should be 2.'
  ); // Fails. a = 23
});
test('Missing semicolon before [', function () {
  var b = 1 + 1
  [1, 1].forEach(function (num) {
    b += num;
  });
  // Error: Cannot call method forEach of undefined.
  equal(b, 4,
    'b should be 4.'); 
});
test('Missing semicolon before (', function () {
  var x = 1,
    f = function f () {
      ok(false, 'This test should not run.'); // Fails.
    }
  (function () {
    /* Do something interesting. */
  }());
});
```

> [!abstract] ASI 三大坑（必背）：**下一行以 `+`、`[`、`(` 开头时，缺分号就会与上一行粘连。**

#### Bracket Placement: Right Side（p212）

- **由于自动分号插入，括号应始终放在右侧 —— 放在开始语句的那一行上。**

```javascript
// Wrong:
var getLocation = function getLocation()
{
  return  
  {
    x: 20,
    y: 20
  };
};
```

```javascript
// Right:
var getLocation = function getLocation() {
  return {
    x: 20,
    y: 20
  };
};
```

#### Avoid Name Collisions（p212）

- **JavaScript 中变量的默认作用域是全局的。页面上的其他每个脚本都得共享那个命名空间。**
- **为了防止命名冲突，你的应用应该使用尽可能少的全局名。通常那应该是应用的一个名字，外加可能少数几个支撑库的名字，比如 jQuery 和 **Underscore.js**。**

```javascript
// Wrong: x is global:
var x;
// Do stuff with x...
```

```javascript
// Right: x is local to the wrapping function:
(function myScript() {
  var x;
  // Do stuff with x...
}());
```

- **这种函数包装器叫 Immediately Invoked Function Expression（IIFE，读作 "iffy"）。** 详见第 2 章 "Immediately Invoked Function Expressions"（p18）。
- **模块是 JavaScript 中避免命名冲突的最佳方式。参见第 4 章。上面的代码是模块章节描述的模块模式的一个例子，但还有几种其他类型的模块，包括 AMD 和 Node 风格模块。**

#### Always Use var（p213）

- **如果你忘了用 var 关键字，你的变量赋值会污染全局作用域。**

```javascript
// Wrong: x is global:
var add = function add(number) {
  x = 2;
  return number + x;
  };
test('Without var.', function () {
  equal(add(2), 4,
    'add() should add 2 to whatever you pass in.');
  // Fails
  ok(!x, 'x should not pollute the global scope.');
});
```

```javascript
// Right: function scope:
var add = function add(number) {
  var x = 2;
  return number + x;
};
test('With var.', function () {
  equal(add(2), 4,
    'add() should add 2 to whatever you pass in.');
  ok(!x, 'x should not pollute the global scope.');
});
```

#### Use One var Statement per Function（p213）

- **由于 hoisting 的特性（见第 2 章 "Hoisting"，p22），你应该每个函数只用一个 var 语句，放在函数顶部。**
- **有些风格指南在这一点上不同意我的看法，但在实践中，每次我看到团队里把多个 var 语句当作一种风格来用，变量声明往往会滑落到远离函数顶部的地方，这就为 hoisting bug 打开了大门。**

```javascript
// Wrong: multiple var statements:
(function myScript() {
  var x = true;
  var y = true;
  /* do some stuff with x and y */
  var z = true;
  /* do some stuff with z */
}());
```

```javascript
// Right: one var per function:
(function myScript() {
  var x = true,
  y = true,
  z = true;
  /* do some stuff with x, y, and z */
}());
```

#### Avoid Constant Abuse（p214）

- **常量是一类允许你为永不改变的值指定名字的类型。** 它们被用来表达数学常量（如 pi）、固定比率（一分钟的秒数）等等。**如果一个常量能够改变，它很可能会破坏依赖它的代码。正因如此，在大多数语言中常量是不可变的。**
- **JavaScript 中并非如此。** JavaScript 会有一个 `const` 关键字，**但可能还要几年你才能安全地把它用于跨浏览器代码。但这并没有阻止人们在 JavaScript 里伪造常量。**

> [!warning] 为什么不要伪造常量
> - **通用约定是用全大写命名常量。这个约定比 JavaScript 古老得多，其被充分理解的含义是：「你可以指望这个值永不改变，也永不需要改变」。**
> - **因为你不能指望假常量真的是常量，或许最好不要去伪造。如果你真的需要这个值安全，把它存进一个**闭包**并用 getter 函数访问它（见第 2 章 "Closures"，p25）。**
> - **在实践中我更常见到的是：假常量被滥用于那些一开始就不该被视为常量的东西。把常量和配置搞混非常常见。**
> - **使用常量而非配置的代码，随着增长往往变得更僵硬、更脆弱。如果你不能配置一个模块，同样的代码往往会被重写一遍，除了变量名和几处常量声明外差别很小。使用配置而非常量，让你能复用代码，而不是写新代码。**

```javascript
// Wrong: abusing constants:
var createUserBox = function createUserBox() {
  var WIDTH = '80px',
    HEIGHT = '80px';
    return {
      width: WIDTH,
      height: HEIGHT
    };
  },
  createMenuBox = function createMenuBox() {
    var WIDTH = '200px',
    HEIGHT = '400px';
    return {
      width: WIDTH,
      height: HEIGHT
    };
  };
test('Avoid Constants', function () {
  var userBox = createUserBox(),
    menuBox = createMenuBox();

  equal(userBox.width, '80px',
    'userBox should be 80px wide.');
  equal(menuBox.width, '200px', 
    'menuBox should be 200px wide.');
});
```

```javascript
// Right: favor configuration:
var createBox = function createBox(options) {
  var defaults = {
    width: '80px',
    height: '80px'
  };
  return $.extend({}, defaults, options);
};
test('Avoid Constants', function () {
  var userBox = createBox({
    width: '80px',
    height: '80px'
  }),
  menuBox = createBox({
    width: '200px',
    height: '400px'
  });
  equal(userBox.width, '80px', 
    'userBox should be 80px wide.');
  equal(menuBox.width, '200px', 
    'menuBox should be 200px wide.');
});
```

> [!tip] 这正是第 2 章 "Named Parameters" 与第 3 章 `extend()` 的再次应用：**options 对象 + `$.extend({}, defaults, options)`。**

#### Use Functional Iterators When Possible（p216）

- **JavaScript 提供了以函数式风格编程的能力**：你可以把函数作为参数传给其他函数，并把传入的函数应用到数据资源（数组或对象）中的每个元素。
- **这个技巧很方便，因为它能让你的代码更易读、把循环机制抽象掉、并把循环控制变量与你的主函数隔离开。**
- **话虽如此，循环能给你更细粒度的控制，而且在遍历非常大的数据集时可能有性能考量。**

```javascript
// Good:
var getCount = function getCount() {
  var i,
    count = [1, 2, 3],
    length = count.length,
    text = '';
  for (i = 0; i < length; i += 1) {
    text += count[i] + ' ';
  }
  return text;
};
test('Looping over an array:', function () {
  var text = getCount();
  equal(text, '1 2 3 ', 
    'getCount() should count to three.');
});
```

```javascript
// Better for most situations:
var getCount = function getCount() {
  var count = [1, 2, 3],
  text = '';
  count.forEach(function (number) {
    text += number + ' ';
  });
  return text;
};
test('Functional iterator:', function () {
  var text = getCount();
  equal(text, '1 2 3 ', 
    'getCount() should count to three.'
  );
});
```

- **注意在这个版本里你不需要操心 `i` 或 `length` 变量。**

```javascript
// Even better: use the right utility for the job, and you can eliminate even more variables
// and avoid mutating variables outside the lambda:
var getCount = function getCount() {
  var count = [1, 2, 3];
  return count.reduce(function (previous, number) {
    return previous + number + ' ';
  }, '');
};
```

- **函数式迭代器是在 ECMAScript 5 中加入的，这意味着你需要 shim 它们，以防止在旧浏览器中抛错。以下是 MDN 的 `.forEach()` shim：**

```javascript
// Shim .forEach()
if ( !Array.prototype.forEach ) {
  Array.prototype.forEach = function(fn, scope) {
    for (var i = 0, len = this.length; i < len; ++i) {
      fn.call(scope || this, this[i], i, this);
    }
  };
}
```

> [!note] shim vs polyfill（原书给出的定义）
> - **shim**：**任何包装一个标准 API 调用以将其抽象化的代码。Shim 可用于规范化跨浏览器行为。**
> - **polyfill**：**一种 shim，它用既有能力实现来自 JavaScript、HTML5 及相关技术的新标准特性，以便把这些新功能投递给旧浏览器。**
> - 想了解更多 JavaScript polyfill 用法，**在 Mozilla Developer Network (MDN) 上搜索任何新特性的方法描述。大多数新特性在描述里都包含完整或部分的 polyfill。想图省事就试试 ES5-shim 项目。**
> - **MDN 文档大概是最全面、最权威的在线 JavaScript 参考。当你在 Google 上搜索 JavaScript 特性时加上关键词 "MDN"，应该会拉出 MDN 文档，而不是网上其他远不可靠、远不完整的参考。**

#### Be Careful with if Statements（p218）

- **JavaScript 中类型强制（type coercion）的结果很难预测，即使你知道规则。这里你会看到比较中的细微差别如何导致结果的显著变化。**
- **依赖 truthiness 做逻辑时要小心。尽可能使用比较运算符来澄清你的意图。**

> [!abstract] Falsy 值清单（必背）
> `0`、`undefined`、`null`、empty strings、`false`

> [!warning] `new Boolean(false)` 是 truthy！
> **用 `new Boolean(false)` 实例化的 Boolean 对象是 truthy 的，因为它们是对象，而对象是 truthy 的。要针对它们测试，你需要用 `.valueOf()` 方法。用 `true` 和 `false` 更好。**
> **空对象和空数组都是 truthy 的，包括用 `new Boolean(false)` 创建的对象。**

```javascript
// Wrong: don't use new Boolean():
var myBool = new Boolean(false);
test('Boolean object', function () {
  ok(!myBool, 'Should be falsy'); // Fails
  ok(!myBool.valueOf(), 
  'Should be falsy.'); // Passes
});
```

```javascript
// Right: use true or false in your boolean declarations:
var myBool = false;
test('Boolean object', function () {
  ok(!myBool, '!myBool should be false.');
});
```

**truthy 基线测试（原书 p219，原样保留）：**

```javascript
function truthy(x) {
  if (x) {
    return true;
  } else {
    return false;
  }
}
test('Truthy', function () {
  // Falsy
  equal(truthy(0), true, 'truthy(0)'); // Fail
  equal(truthy(''), true, "truthy('')");  // Fail
  equal(truthy(null), true, 'truthy(null)'); // Fail
  equal(truthy(undefined), true, 
  'truthy(undefined)'); // Fail
  equal(truthy(false), true, 'truthy(false)'); // Fail
  // Truthy
  equal(truthy('0'), true, "truthy('0')"); // Pass
  equal(truthy(new Boolean(false)), true, 
  'truthy(new Boolean(false))'); // Pass
  equal(truthy({}), true, 'truthy({})'); // Pass
  equal(truthy([]), true, 'truthy([])'); // Pass
  equal(truthy([0]), true, 'truthy([0])'); // Pass
  equal(truthy([1]), true, 'truthy([1])'); // Pass
  equal(truthy(['0']), true, "truthy(['0'])"); // Pass
  equal(truthy(['1']), true, "truthy(['1'])"); // Pass
});
```

> [!warning] `if (x)` 的经典误用
> **开发者经常在真正想判断「这个值到底有没有被设置」时用 `if (x)`。当 `0`、空字符串或 `false` 是合法值时，这尤其成问题。**
> **一个好的经验法则：只用 `if (x)` 去求值布尔值，或判断对象/数组是否存在。**

```javascript
function exists(x) {
  if (x !== undefined && x !== null) {
    return true;
  } else {
    return false;
  }
}
test('exists', function () {
  // Falsy
  equal(exists(0), true, 'exists(0)'); // Pass
  equal(exists(''), true, "exists('')"); // Pass
  equal(exists(null), true, 'exists(null)');
  equal(exists(undefined), true, 'exists(undefined)');
  equal(exists(false), true, 'exists(false)'); // Pass
  // Truthy
  equal(exists('0'), true, "exists('0')"); // Pass
  equal(exists(new Boolean(false)), true, 
  'exists(new Boolean(false))'); // Pass
  equal(exists({}), true, 'exists({})'); // Pass
  equal(exists([]), true, 'exists([])'); // Pass
  equal(exists([0]), true, 'exists([0])'); // Pass
  equal(exists([1]), true, 'exists([1])'); // Pass
  equal(exists(['0']), true, "exists(['0'])"); // Pass
  equal(exists(['1']), true, "exists(['1'])"); // Pass
});
```

- **当然，一个更短的版本会返回同样的结果：**

```javascript
function exists(x) {
  return (x !== undefined && x !== null);
}
```

> [!danger] `==` 的坑（原文给出的真实例子）
> **假设你在检查一个数组以确保它包含有效价格，而有些商品卖 $0.00。你的代码可能失败，因为 `['0.00'] == false`。用 `===` 代替。**

```javascript
var isFalse = function isFalse(x) {
  return (x == false);
};
test('isFalse using ==', function () {
  // Falsy
  equal(isFalse(0), true, 'isFalse(0)'); // Pass
  equal(isFalse(''), true, "isFalse('')"); // Pass
  equal(isFalse(null), true, 'isFalse(null)'); // Fail
  equal(isFalse(undefined), true, 'isFalse(undefined)'); // Fail
  equal(isFalse(false), true, 'isFalse(false)'); // Pass
  // Truthy
  equal(isFalse('0'), true, "isFalse('0')"); // Pass
  equal(isFalse(new Boolean(false)), true, 
  'isFalse(new Boolean(false))'); // Pass
  equal(isFalse({}), true, 'isFalse({})'); // Fail
  equal(isFalse([]), true, 'isFalse([])'); // Pass
  equal(isFalse([0]), true, 'isFalse([0])'); // Pass
  equal(isFalse([1]), true, 'isFalse([1])'); // Fail
  equal(isFalse(['0']), true, "isFalse(['0'])"); // Pass
  equal(isFalse(['1']), true, "isFalse(['1'])"); // Fail
});
```

```javascript
// The following code will only return true if x is actually set to false:
var isFalse = function isFalse(x) {
  return (x === false);
};
```

> [!warning] 注意 `x == true` 是危险的
> **`var isTrue = function isTrue(x) { return (x == true); };` —— 会对 `1`、`[1]`、`['1']` 都返回 true。用 `===` 消除误报的可能。**

- **记住：当 x 是对象时 `if (x)` 总是返回 true —— 即使对象是空的。检查对象时常用 ducktyping。（如果它走路像鸭子、叫起来像鸭子，就当它是鸭子。）**
- **这个想法类似于在浏览器中用特性检测而不是去检查浏览器字符串。Ducktyping 就是对象的特性检测：**

```javascript
if (typeof foo.bar === 'function') {
  foo.bar();
}
```

#### Avoid Side Effects（p221）

- **为了避免非预期的副作用，只给你函数内部声明的变量、或作为形参声明的变量赋值。**（见第 2 章 "Minimize Side Effects"，p10。）

```javascript
// Wrong: has side effects:
var x = 0;
function increment() {
  x += 1;
  return x;
}
test('increment() with side effects.', function () {
  var val = increment();
  equal(val, 1,
    'increment() should add one.'
  );
  equal(x, 0,
    'x should be unchanged outside the function.'
  ); // Fails
});
```

```javascript
// Right: no side effects:
var x = 0;
function increment(x) {
  x += 1;
  return x;
}
test('increment() without side effects.', function () {
  var val = increment(x);
  equal(val, 1,
    'increment() adds one.');
  equal(x, 0,
    'x is unchanged.');
});
```

- **只要可能，你应该避免修改在你函数外部声明的对象。这并不总是实际可行，但在可行的地方，你的代码会更可复用、更不脆弱（不太会因为无关代码的改动而坏掉）。**

```javascript
// Use with caution: object-mutation side effects:
var obj = {
    value: 2
  };
function setValue(obj, value) {
  obj.value = value;
  return obj;
}
test('setValue() with side effects', function () {
  var myObj = setValue(obj, 3);
  equal(myObj.value, 3, 
    'setValue() returns new value.');
  equal(obj.value, 2,
    'The original should be unchanged.'
  ); // Fails
});
```

```javascript
// Better: return a new object:
var obj = {
    value: 2
  };
function setValue(obj, value) {
  // Note: extend() is jQuery.extend(),
  // Underscore .extend(), or similar...
  var instance = extend({}, obj);
  return instance;
}
test('setValue() without side effects', function () {
  var myObj = setValue(obj, 3);
  equal(myObj.value, 3,
    'setValue() should return new value.');
  equal(obj.value, 2,
    'The original is should be unchanged!'); // Passes
});
```

> [!danger] 原文这一段有明确 bug，必须标注（不要照抄进生产代码）
> 1. **`setValue(obj, value)` 里的形参 `value` 完全没被使用** —— `extend({}, obj)` 只是复制了原对象，**新对象的 `value` 仍是 2**，因此断言 `equal(myObj.value, 3, ...)` 按代码逻辑应当**失败**，但注释却写 `// Passes`。
> 2. 注释文字 **"The original is should be unchanged!"** 语法错乱（多了 `is`）。
> 3. 正确的无副作用写法应类似 `var instance = extend({}, obj, { value: value });`。
> **以上三点均为原文瑕疵，如实标注，未擅自改写原代码。**

#### Don't Use switch（p223）

- **JavaScript 有相当正常的、用花括号界定块的控制流语句。有一个例外：`switch ... case` 语句。**
- **奇怪之处在于：你必须在每个 case 末尾包含 `break` 关键字，以防止控制流落到下一个 case。Fall through 是一个让你能执行多个 case 的技巧。除非你用 `break` 明确阻止，控制会自动落到下一个 case。**
- **然而，就像可选的分号和花括号一样，你可能会在本该用 `break` 的时候忘了它。当那发生时，bug 很难找，因为代码看起来是对的。**
- **因此，即使是有意为之，`break` 语句也绝不应该从 case 中省略。**

> [!tip] 替代方案：方法查找（method lookup / action object / command object）
> **JavaScript 有优雅的对象字面量语法和一等函数，这让创建键控方法查找变得简单。你为方法查找创建的那个对象叫 action object 或 command object，被用于许多软件设计模式。**

```javascript
// switch ... case 形式：
function doAction(action) {
  switch (action) {
    case 'hack':
      return 'hack';
    break;
    case 'slash':
      return 'slash';
    break;
    case 'run':
      return 'run';
    break;
    default:
      throw new Error('Invalid action.');
    break;
  }
}
```

```javascript
// The method lookup version looks like this:
function doAction(action) {
  var actions = {
    'hack': function () {
      return 'hack';
    },
    'slash': function () {
      return 'slash';
    },
    'run': function () {
      return 'run';
    }
  };
  if (typeof actions[action] !== 'function') {
    throw new Error('Invalid action.');
  }
  return actions[action]();
}
```

**输入分组（fall-through 的常见用例）：假设你在写一个编程语言解析器，遇到打开对象或数组的 token 时执行一个动作，遇到关闭它们的 token 时执行另一个。**

```javascript
function handleOpen(token) {
  return 'Open object / array.';
}
function handleClose(token) {
  return 'Close object / array';
}

// The switch ... case form is:
function processToken (token) {
  switch (token) {
    case '{':
    case '[':
      handleOpen(token);
    break;
    case ']':
    case '}':
      handleClose(token);
    break;
    default:
      throw new Error('Invalid token.');
    break;
  }
}
```

```javascript
// The method lookup version looks like this:
var tokenActions = {
    '{': handleOpen,
    '[': handleOpen,
    ']': handleClose,
    '}': handleClose
  };
function processToken(token) {
  if (typeof tokenActions[token] !== 'function') {
    throw new Error('Invalid token.');
  }
  return tokenActions[token](token);
}
```

> [!abstract] 方法查找的五大优势（对比 switch）
> 1. **它使用 JavaScript 其他地方到处都在用的标准花括号块。**
> 2. **你永远不必操心记住 `break`。**
> 3. **方法查找灵活得多。用 action object 让你能在运行时动态改变 case**，例如让动态加载的模块扩展 case，甚至为了模态上下文切换而换掉部分或全部 case。
> 4. **方法查找按定义就是面向对象的。用 `switch ... case`，你的代码更过程化。**
> 5. （隐含）**`switch` 是 `goto` 的近亲** —— 计算机科学家花了 20 年争论才把它从现代编程语言中根除。**`switch ... case` 倾向于鼓励**意大利面式代码**，而方法查找倾向于鼓励组织良好的面向对象代码。** 太常见的情况是：`switch ... case` 的实现违反了**高内聚**与**关注点分离**的原则。

> [!question] 写 switch 之前先问自己这 5 个问题（作者原话）
> - **你会需要添加更多 case 吗？**（queue、stack、plug-in 架构）
> - **在运行时修改 case 列表会有用吗？** 例如根据上下文改变启用选项的列表？（mode switching）
> - **记录被执行的 case 会有用吗？** 例如创建 undo/redo 栈，或把用户动作记录到你的服务器用于分析？（command manager）
> - **你是用递增数字引用 case 的吗？** 例如 `case 1:`、`case: 2` 等？（iterator target）
> - **你是想用 fall through 特性把相关输入分组在一起以便共享代码吗？**
>
> **如果对其中任何一个问题回答了"是"，几乎肯定存在一个不使用 switch、也不使用其滑溜的 fall-through 特性的更好实现。**

> [!note] 作者的自述
> **"我曾经是 `switch ... case` 的粉丝，把它当作 `if ... else` 的更好替代，但在更熟悉 JavaScript 之后，我自然转而使用方法查找。我已经好几年没在我的代码里用过 `switch ... case` 了。我一点也不想念它。"**

#### Don't Use eval()（p226）

- **想用 `eval()` 的念头应该被当作一种 code smell（代码异味）。** 这是一个很好的迹象，说明**大概有更好的方式来完成你想要做的事**。

> [!info] 什么是 code smell（原文解释）
> **你会经常听到程序员说 "this smells" 或 "something smells funny here"。他们不是在说你午餐吃的大蒜汉堡；他们是在表达代码里有地方感觉不对。**
> **也许是函数太长，或者它做得太多。也许有更好、更聪明、更快或更简单的方式达成同样的目标。庞大的继承树和深度嵌套的逻辑会给有经验的程序员亮起红旗。那些就是 code smells。**

- **JavaScript 是一门非常灵活、富有表现力、动态的语言，对 `eval()` 的需求比大多数其他语言少得多。**
- **`eval()` 能为你做的大部分事情，都可以用更快、更易读的代码完成。**
- **使用 `eval()` 会强制 JavaScript 引擎延迟编译 `eval()` 的代码，绕过通常的代码编译流程并阻碍编译器优化。**
- **`eval()` 也能在你的安全上戳出洞，并允许跨站脚本（XSS）攻击。**
- **`eval()` 和它的"分身"（dopplegangers）的一些好替代包括：方括号表示法（square bracket notation）和运行时对象修改（runtime object mutation）。**
- **`eval()` 函数只应在极其谨慎的情况下使用，且仅当它绝对是达成目标的唯一方式时。**
- **在许多关注应用安全的地方 `eval()` 是被禁止的。例如，除非被沙箱化，Chrome 扩展中不允许使用 `eval()`。**

> [!danger] `eval()` 的分身（同样要避免）
> - **给 `Function()` 构造函数传字符串**
> - **给 `setTimeout()` 或 `setInterval()` 传字符串值**（而不是传函数引用或 lambda 表达式）

---

## Index（p229）

> [!note] 索引部分的处理说明
> 原书 Index 从 p229 到 p253，是**按字母排序的关键词 → 页码对照表**，不是论述内容。本笔记把它整理成**「关键词 / 主题 → 原书页码」速查表**，保留原书页码（PDF 页码 − 14），便于回原书定位。**条目逐条保留，未做合并删减。**

### Symbols（p229）

| 关键词 | 原书页码 |
|---|---|
| `()` (parentheses) | 20 |

### A（p229–p231）

| 关键词 | 原书页码 |
|---|---|
| **acceptance criteria** | 87 |
| **access control** — about | 137 |
| **access control** — authentication | 137–147 |
| **access control** — authorization | 147–150 |
| **access control** — recommendations | 150 |
| **access control lists (ACLs)** | 147 |
| **ACLs (access control lists)** | 147 |
| **ad-hoc polymorphism** | 32 |
| **`.addEventListener()` method** | 22 |
| **`.addTo()` function** | 17 |
| **affordances (hypermedia)** | 182 |
| **agile development methods** | 87 |
| **[[Ajax]] technology** | 1, 42 |
| **alerts, logging** | 165 |
| **Alman, Ben** | 18 |
| **Amazon Simple Queue Service (SQS)** | 108 |
| **AMD (asynchronous module definition)** — about | 79–80 |
| **AMD** — exporting | 188 |
| **AMD** — loader plug-ins | 81–82 |
| **Amundsen, Mike** | 182 |
| **Angular library** | 114 |
| **anonymous functions** — about | 13–15 |
| **anonymous functions** — self-invoked | 18 |
| **AppDynamics tool** | 166 |
| **application development** — bundling and deployment | 93–97 |
| **application development** — code quality | 209 |
| **application development** — defining the app | 87–90 |
| **application development** — feature implementation | 90–92 |
| **args array** | 30 |
| **arguments object** | 29 |
| **arity (functions)** | 28 |
| **Armstrong, Joe** | 49 |
| **array literal notation** | 52 |
| **`Array.prototype.shift()` method** | 30 |
| **`Array.prototype.slice()` method** | 30 |
| **`Array.sort()` method** | 37 |
| **arrays** — as collections | 33 |
| **arrays** — as objects | 47 |
| ***The Art of Agile Development* (Shore)** | 87 |
| **ASI (automatic semicolon insertion)** | 211 |
| **aspect-oriented programming** | 101 |
| **asynchronous module definition (AMD)** — about | 79–80 |
| **asynchronous module definition (AMD)** — exporting | 188 |
| **asynchronous module definition (AMD)** — loader plug-ins | 81–82 |
| **asynchronous operations** — about | 41 |
| **asynchronous operations** — AMD support | 79–82 |
| **asynchronous operations** — callback functions | 41 |
| **asynchronous operations** — promises and deferreds | 42–44 |
| **asynchronous operations** — stateless functions and | 39 |
| **`asyncTest()` function** | 27 |
| **Atwood's Law** | 2 |
| **audit trails, logging** | 154 |
| **Aura module management** | 102 |
| **authentication** — about | 137 |
| **authentication** — Credential library | 141–142 |
| **authentication** — delegated | 146–147 |
| **authentication** — federated | 145–146 |
| **authentication** — multifactor | 143–145 |
| **authentication** — passwords and | 137–141 |
| **authorization** — about | 147 |
| **authorization** — applications and | 148 |
| **authorization** — [[OAuth]] 2.0 standard | 149 |
| **Authy (authentication product)** | 144 |
| **automatic semicolon insertion (ASI)** | 211 |

### B（p231）

| 关键词 | 原书页码 |
|---|---|
| **Backbone.js library** — about | 100, 115 |
| **Backbone.js** — application presentation | 117 |
| **Backbone.js** — Collection constructor | 116 |
| **Backbone.js** — event aggregators and | 107, 116 |
| **Backbone.js** — event emitters and | 106, 109 |
| **Backbone.js** — `.extend()` method | 115 |
| **Backbone.js** — Model constructor | 109, 116 |
| **Backbone.js** — Router constructor | 116 |
| **Backbone.js** — template support | 120–121 |
| **Backbone.js** — View constructor | 116, 117 |
| **behavior delegation** | 31 |
| **best practices reference** — about | 210 |
| **best practices** — bracket placement | 212 |
| **best practices** — constants | 214–216 |
| **best practices** — `eval()` function | 226 |
| **best practices** — functions | 213, 216–217 |
| **best practices** — if statement | 218–221 |
| **best practices** — indentation | 210 |
| **best practices** — name collisions | 212 |
| **best practices** — semicolons | 211 |
| **best practices** — side effects | 221–223 |
| **best practices** — switch statement | 223–226 |

### B（续）+ 索引排序异常（p231）

| 关键词 | 原书页码 |
|---|---|
| **`var` keyword** | 213 |
| **block scope** | 22 |
| **Bootstrap framework** | 89 |
| **botnets** | 138, 139 |
| **bracket placement (best practice)** | 212 |
| **Braithwaite, Reginald** | 44 |
| **Browserify module** — about | 93, 96 |
| **Browserify** — AMD and | 82, 188 |
| **Browserify** — template support | 121 |
| **browsers** — event emitters and | 114 |
| **browsers** — federated authentication | 145 |
| **browsers** — named function expressions | 15 |
| **browsers** — RESTful APIs and | 175 |
| **browsers** — Web Components and | 122–125 |
| **brute force attacks** | 139–140 |
| ***Building Hypermedia APIs with HTML5 and Node* (Amundsen)** | 182 |
| **Bunyan logger** | 157 |
| **business analytics** | 154–155 |

> [!info] 原文索引排序异常标注
> `var keyword, 213` 这条**被排在了 B 段末尾、`block scope` 之前**（正常应归入 V 段，且 V 段确实另有 `var keyword, 22, 213`）。**这是原书索引的排版/排序瑕疵，此处按原书顺序如实保留。**

### C（p230–p231）

| 关键词 | 原书页码 |
|---|---|
| **callback functions** — about | 41 |
| **callback functions** — lambdas and | 17 |
| **callback functions** — promises and | 42 |
| **CDN (Content Deliver Network)** | 5 |
| **churn rate KPI** | 154 |
| **circular references** | 6 |
| **`class` keyword** | 68 |
| **CLDR (Common Locale Data Repository)** | 203 |
| **client-side operations** — AMD support | 79–82 |
| **client-side operations** — application presentation | 117–125 |
| **client-side operations** — building code | 87–97 |
| **client-side operations** — DOM manipulation | 117–125 |
| **client-side operations** — handling events | 106–112 |
| **client-side operations** — logging events | 159, 167 |
| **client-side operations** — module management | 101–105 |
| **client-side operations** — MVC architecture | 114–117 |
| **client-side operations** — separation of concerns | 100–125 |
| **client/server communication** — code reusability in | 4 |
| **client/server communication** — JSON and | 3, 5 |
| **client/server communication** — RESTful web services and | 6–8 |
| **client/server communication** — separation of concerns | 99–135 |
| **cloning prototypes** | 56–57 |
| **closures (function scope)** — about | 25–27, 52 |
| **closures** — lambdas and | 17 |
| **closures** — partial application and | 40 |
| **CLTV (Customer Lifetime Value)** | 154 |
| **CMS (Content Management System)** | 5 |
| ***Coders at Work* (Siebel)** | 49 |
| **collection polymorphism** | 32 |
| **Common Locale Data Repository (CLDR)** | 203 |
| **CommonJS project** — about | 78 |
| **CommonJS** — asynchronous modules and | 79 |
| **CommonJS** — module implementations | 82 |
| **CommonJS** — Promises/A design | 42 |
| **consistency (design principle)** — about | 172, 174 |
| **consistency** — common conventions | 174–178 |
| **consistency** — resourceful routing | 178–182 |
| **`console` object** — `log()` method | 23 |
| **`console` object** — `timeEnd()` method | 152 |
| **`console` object** — `trace()` method | 152 |
| **constant time hash equality check** | 140 |
| **constants (best practice)** | 214–216 |
| **constructor functions** | 51, 59–61 |
| **Content Deliver Network (CDN)** | 5 |
| **Content Management System (CMS)** | 5 |
| **continuous deployment** | 193 |
| **controller (MVC)** | 114 |
| **controls, defined** | 99 |
| **conversion goals, logging** | 166 |
| **CouchDB data stores** | 6 |
| **Credential library** | 141–142 |
| **Crockford, Douglas** | viii, 5, 77, 207, 210 |
| **CRUD acronym** | 7, 178 |
| **`crypto` module** — `pbkdf2()` function | 140 |
| **`crypto` module** — `randomBytes()` function | 139 |
| **CSS (Cascading Style Sheets)** — Bootstrap framework and | 89 |
| **CSS** — shadow DOM and | 122 |
| **CSS** — template support | 120 |
| **CSS** — usage tips | 97 |
| **`css!` plug-in** | 82 |
| **Curl.js** | 82 |
| **currying process** | 40 |
| **customer acquisition cost KPI** | 154 |
| **Customer Lifetime Value (CLTV)** | 154 |

### D（p231）

| 关键词 | 原书页码 |
|---|---|
| **data storage** | 5–6 |
| **data structures, as objects** | 47 |
| **debug messages, logging** | 151–152 |
| **deciphering data** | 168 |
| **default activation phase (feature-toggle)** | 196 |
| **`.Deferred()` method** | 43 |
| **deferreds (objects)** | 43 |
| **delegate prototypes** | 53–55, 66 |
| **delegated authentication** | 146–147 |
| **DELETE verb (HTTP)** | 7, 178 |
| ***Design Patterns* (Gamma et al.)** | viii |
| ***Design Patterns* (Gang of Four)** | 48–50, 73 |
| **design principles** — development guidelines | 9 |
| **design principles** — methods | 27 |
| **design principles** — modules | 72 |
| **design principles** — object-oriented design | 48 |
| **design principles** — RESTful APIs | 171–192 |
| **development phase (feature-toggle)** | 195 |
| **Do One Thing (DOT)** | 9 |
| **Dojo framework** | 100 |
| **DOM (Document Object Model)** — client-side manipulation | 117–125 |
| **DOM** — event delegation | 118–119 |
| **DOM** — event emitters | 106, 114 |
| **DOM** — shadow DOM | 122–125 |
| **DOM** — template support | 120–122 |
| **domain-specific language (DSL)** | 36 |
| **Don't Repeat Yourself (DRY)** | 9 |
| **DOT (Do One Thing)** | 9 |
| **dot notation** | 20–21 |
| **DRY (Don't Repeat Yourself)** | 9 |
| **DSL (domain-specific language)** | 36 |
| **ducktyping** | 221 |
| **dynamic dispatch** | 31 |
| ***Dynamic HTML* (Goodman)** | 106 |
| **dynamic object extension** | 51–52 |

### E（p231–p232）

| 关键词 | 原书页码 |
|---|---|
| **ECMAScript specifications** — ES6 modules and | 86 |
| **ECMAScript specifications** — functional enumerators | 17 |
| **encapsulation** — modules and | 71 |
| **encapsulation** — private data and | 59, 61–64, 68 |
| **environment variables** | 129 |
| **`equal()` function** | 27, 209 |
| **error handling** — **Express** framework | 131–132, 161 |
| **error handling** — logging errors | 160–162 |
| **error handling** — RESTful APIs | 176 |
| **`eval()` function** | 14, 226 |
| **events** — about | 106 |
| **events** — `.bind()` method and | 21 |
| **events** — callback functions and | 41 |
| **events** — choosing event models | 108 |
| **events** — event aggregators | 107, 116, 118 |
| **events** — event delegation | 118–119 |
| **events** — event emitters | 106, 109 |
| **events** — by example | 109–112 |
| **events** — JavaScript advantages | 3 |
| **events** — logging | 159, 167 |
| **events** — message queues | 108 |
| **events** — specifying event handlers | 117 |
| **`.every()` method** | 34 |
| **`export` keyword** | 86 |
| **Express framework** — about | 127, 129 |
| **Express** — creating app instance | 129 |
| **Express** — error handling | 131, 161 |
| **Express** — installing | 126 |
| **Express** — middleware support | 130–132 |
| **Express** — routing considerations | 129 |
| **Express** — templates support | 132 |
| **`express-error-handler` module** | 176 |
| **`.extend()` method** — **Backbone.js** support | 115 |
| **`.extend()` method** — jQuery support | 29, 56, 76 |
| **`.extend()` method** — **Underscore.js** support | 29, 56 |
| **Extensible Markup Language (XML)** | 6 |

### F（p232）

| 关键词 | 原书页码 |
|---|---|
| **Facebook** — authentication and | 146 |
| **Facebook** — authorization and | 148 |
| **Facebook** — OAuth 2.0 support | 149 |
| **facial recognition** | 144 |
| **factories** — about | 52, 61–64 |
| **factories** — defining | 74 |
| **false positives in testing** | 89 |
| **feature toggle systems** | 193 |
| **features** — grouping together | 194 |
| **features** — implementing | 90–92, 196–200 |
| **features** — lifespan of | 195–196 |
| **features** — organizing | 193–194 |
| **features** — scale of | 193 |
| **federated authentication** | 145–146 |
| **Fielding, Roy T.** | 182–183 |
| **fingerprint scanners** | 144 |
| **first-class functions** | 3, 18 |
| **Flannagan, David** | viii |
| **Flatiron HTTP Module** | 83 |
| **fluent APIs** | 35–36, 53 |
| **fluent style JavaScript** | 51–53 |
| **flyweight pattern** | 57–59 |
| **focus (design principle)** | 172–174 |
| **`.forEach()` function** | 17, 38 |
| **Fowler, Martin** | 109 |
| **full integration phase (feature-toggle)** | 196 |
| **function declarations** — about | 12–13 |
| **function declarations** — hoisting and | 23 |
| **function declarations** — named function expressions and | 15 |
| **function decorators** | 17 |
| **function definition** — about | 12–14 |
| **function definition** — function expressions | 14–16, 18–20 |
| **function definition** — lambdas | 16–18 |
| **function definition** — method context | 20–22 |
| **function expressions** — about | 13 |
| **function expressions** — hoisting and | 24 |
| **function expressions** — IIFE | 18–20 |
| **function expressions** — named | 14–16 |
| **function scope** — about | 22 |
| **function scope** — closures | 17, 25–27, 40, 52 |
| **function scope** — encapsulating private data | 68 |
| **function scope** — hoisting | 22–25 |
| **`Function.prototype.bind()` method** | 21, 40 |
| **`Function.prototype.call()` method** | 21 |
| **functional enumerators** | 17 |
| **functional programming** — about | 3, 36–38, 44 |
| **functional programming** — currying process | 40 |
| **functional programming** — generic programming and | 32 |
| **functional programming** — partial application | 40 |
| **functional programming** — stateless functions | 11, 38–39 |
| **functional tests** | 87 |
| **functions** — asynchronous operations | 41–44 |
| **functions** — best practices | 213, 216–217 |
| **functions** — constructor | 51, 59–61 |
| **functions** — development guidelines | 9 |
| **functions** — function definition | 12–22 |
| **functions** — function scope | 22–27 |
| **functions** — invoking | 20 |
| **functions** — JavaScript advantages | 3 |
| **functions** — JSON and | 6 |
| **functions** — lambdas | 16–18, 52 |
| **functions** — method design | 27–36 |
| **functions** — minimizing side effects | 10–12 |
| **functions** — as objects | 47 |
| **functions** — polymorphic | 29–32 |
| **functions** — sorting parameters | 30 |

### G（p233）

| 关键词 | 原书页码 |
|---|---|
| **Gamma, Erich** | viii, 77 |
| **Gang of Four** | viii, 48–50, 73 |
| **`gconf` package** | 129 |
| **generic programming** | 32–34 |
| **geofencing** | 144 |
| **Geolocation API (HTML)** | 144 |
| **GET verb (HTTP)** | 7, 159, 163, 175, 178 |
| **Globalize plug-in (Microsoft)** | 203 |
| **Goodman, Danny** | 106 |
| **Google Analytics** | 166–168 |
| **Google Authenticator** | 143 |
| **Google Instant** | 3 |
| **gorilla/banana problem** | 49 |
| **Grunt task runner** | 93–96, 122 |

### H（p233）

| 关键词 | 原书页码 |
|---|---|
| **H-Factors** | 182 |
| **HAProxy module** | 191 |
| **HATEOAS acronym** | 183–184 |
| **Helm, Richard** | viii |
| **Hickson, Ian** | 124 |
| **higher order functions** | 3, 18 |
| **hoisting (function scope)** | 22–25 |
| **HTML** — as API media type | 185 |
| **HTML** — Geolocation API | 144 |
| **HTTP verbs** — logging requests | 159 |
| **HTTP verbs** — RESTful APIs and | 7–8, 175, 178 |
| **hypermedia** — about | 182 |
| **hypermedia** — affordances and | 182 |
| **hypermedia** — HATEOAS acronym and | 183–184 |
| **hypermedia** — HTML and | 185 |
| **hypermedia** — Jade template engine | 185–187 |
| **hypermedia** — Jiron type | 187–189 |

### I（p233）

| 关键词 | 原书页码 |
|---|---|
| **i18next library** | 203 |
| **IcoMoon app** | 97 |
| **if statement** | 218–221 |
| **IIFE (immediately invoked function expression)** | 18–20, 77 |
| **immediately invoked function expression (IIFE)** | 18–20, 77 |
| **`import` keyword** | 86 |
| **indentation (best practice)** | 210 |
| **infrastructure diagram** | 4–5 |
| **inherence factor (authentication)** | 144 |
| **inheritance** — classical | 3, 48–50 |
| **inheritance** — problems caused by | 49 |
| **inheritance** — prototypal | 2, 51, 64–69, 123 |
| **interfaces in modular design** | 73–77 |
| **internalization process** | 203–205 |

> [!info] 原文笔误标注
> 索引 I 段写的是 **"internalization process, 203–205"**，而第 10 章标题是 **Internationalization**。**"internalization" 是 "internationalization" 的拼写错误**（V 段也再次出现 "internalization"）。如实标注。

### J（p233）

| 关键词 | 原书页码 |
|---|---|
| **Jade template engine** | 185–187 |
| **Januska, Antonin** | 89 |
| **[[JavaScript]]** — about | 1 |
| **JavaScript** — advantages of | 2–4 |
| **JavaScript** — anatomy of modern apps | 4–8 |
| **JavaScript** — best practices reference | 210–227 |
| **JavaScript** — code quality | 209 |
| **JavaScript** — example tests | 207 |
| **JavaScript** — fluent style | 51–53 |
| **JavaScript Object Notation (JSON)** — about | 2 |
| **JSON** — data storage and communication | 5–6 |
| **JSON** — Jiron comparison | 188 |
| **JSON** — RESTful web services and | 6–8 |
| ***JavaScript: The Definitive Guide* (Flannagan)** | viii |
| ***JavaScript: The Good Parts* (Crockford)** | viii, 207 |
| **Jiron hypermedia type** | 187–189 |
| **Johnson, Ralph** | viii |
| **jQuery** — `.on()` method | 41 |
| **jQuery** — AMD support | 80 |
| **jQuery** — collection polymorphism and | 34 |
| **jQuery** — dynamic dispatch and | 32 |
| **jQuery** — `.extend()` method | 29, 56, 76 |
| **jQuery** — fluent APIs | 35–36 |
| **jQuery** — fluent style JavaScript and | 53 |
| **jQuery** — Globalize plug-in | 203 |
| **jQuery** — IIFE | 18 |
| **jQuery** — microlibraries and | 101 |
| **jQuery** — `.on()` method | 91, 117, 118 |
| **jQuery** — promises | 42–44 |
| **JSLint** | 210 |
| **JSON (JavaScript Object Notation)** — about | 2 |
| **JSON** — data storage and communication | 5–6 |
| **JSON** — Jiron comparison | 188 |
| **JSON** — RESTful web services and | 6–8 |
| **Jsonary client** | 175 |

> [!info] 原文重复条目标注
> **`JavaScript Object Notation (JSON)` 与 `JSON (JavaScript Object Notation)` 在 J 段各出现一次，条目内容完全相同；`jQuery` 的 `.on() method` 也列出了两次（41 与 91,117,118）。** 原书索引如此，如实保留。

### K（p233）

| 关键词 | 原书页码 |
|---|---|
| **K-factor (viral factor)** | 155 |
| **Keep it Simple Stupid (KISS)** | 9 |
| **Kestrel message queue** | 108 |
| **Key Performance Indicators (KPIs)** | 154 |
| **key stretching** | 139 |
| **key/value pairs, as objects** | 47 |
| **KISS (Keep it Simple Stupid)** | 9 |
| **KISSmetrics tool** | 168 |
| **knowledge factor (authentication)** | 143 |
| **KPIs (Key Performance Indicators)** | 154 |

### L（p233–p234）

| 关键词 | 原书页码 |
|---|---|
| **lambdas** | 16–18, 52 |
| **layers, defined** | 100 |
| **Lee, Bruce** | 48, 51 |
| **Less is More guideline** | 10 |
| **`let` keyword** | 22 |
| **lifespan of features** — about | 195 |
| **lifespan of features** — default activation phase | 196 |
| **lifespan of features** — development phase | 195 |
| **lifespan of features** — full integration phase | 196 |
| **lifespan of features** — production testing phase | 195 |
| **lifespan of features** — rollout phase | 195 |
| **lifespan of features** — staging phase | 195 |
| **loader plug-ins** | 81–82 |
| **localization process** | 203 |
| **localStorage** | 73, 76 |
| **logging** — about | 151 |
| **logging** — audit trails | 154 |
| **logging** — for business analytics | 154–155 |
| **logging** — checklist considerations | 155 |
| **logging** — client-side events | 159, 167 |
| **logging** — conversion goals | 166 |
| **logging** — debug messages | 151–152 |
| **logging** — deciphering data | 168 |
| **logging** — errors | 160–162 |
| **logging** — instrumenting code | 166 |
| **logging** — profiling performance | 166 |
| **logging** — sample output | 162–165 |
| **logging** — security breaches | 153 |
| **logging** — server operations | 153 |
| **logging** — server requests | 156–160 |
| **logging** — service alerts | 165 |

### M（p234–p235）

| 关键词 | 原书页码 |
|---|---|
| **MAC (mandatory access control)** | 147 |
| **mandatory access control (MAC)** | 147 |
| **`Math.random()` method** | 33 |
| **MDN (Mozilla Developer Network)** | 217 |
| **message queues** | 108 |
| **method chaining** | 35 |
| **method delegation** | 30 |
| **method dispatch** | 31–32 |
| **method literals** | 14 |
| **methods** — collection polymorphism | 32–34 |
| **methods** — designing | 27 |
| **methods** — factory | 52, 61–64, 74 |
| **methods** — fluent APIs | 35–36 |
| **methods** — function polymorphism | 29–32 |
| **methods** — generic programming | 32–34 |
| **methods** — invoking | 20–22 |
| **methods** — named parameters | 28 |
| **methods** — privileged | 25 |
| **Microjs.com website** | 101 |
| **microlibraries** | 101 |
| **Microsoft Globalize plug-in** | 203 |
| **middleware** | 130–132 |
| **Milk, Chris** | 3 |
| **Miraglia, Eric** | 77 |
| **Mixpanel tool** | 168 |
| **mobile devices, authentication and** | 143 |
| **model (MVC)** | 114 |
| **Model View Controller ([[MVC]])** | 114–117 |
| **Model View Presenter (MVP)** | 115 |
| **module pattern** | 77–79 |
| **`module()` function** | 208 |
| **modules** — about | 71 |
| **modules** — AMD support | 79–82 |
| **modules** — building client-side code | 87–97 |
| **modules** — design principles | 72 |
| **modules** — ES6 | 86 |
| **modules** — interfaces and | 73–77 |
| **modules** — managing | 101–105 |
| **modules** — module pattern | 77–79 |
| **modules** — node style | 82–83 |
| **modules** — npm support | 84–86 |
| **modules** — separation of concerns | 99 |
| **Moment.js library** | 203 |
| **MongoDB data stores** | 6 |
| **Monthly Recurring Revenue (MRR)** | 154 |
| **Mozilla Developer Network (MDN)** | 217 |
| **Mozilla Persona** | 145 |
| **MRR (Monthly Recurring Revenue)** | 154 |
| **multifactor authentication** — about | 143 |
| **multifactor authentication** — inherence factor | 144 |
| **multifactor authentication** — knowledge factor | 143 |
| **multifactor authentication** — possession factor | 143 |
| **MVC (Model View Controller)** | 114–117 |
| **MVP (Model View Presenter)** | 115 |

### N（p235）

| 关键词 | 原书页码 |
|---|---|
| **name collisions (best practice)** | 212 |
| **named function expressions** | 14–16 |
| **named parameters (methods)** | 28 |
| **namespaces** — best practices | 212 |
| **namespaces** — common mistakes | 78 |
| **namespaces** — `this` keyword and | 20, 51 |
| **`new` keyword** | 51, 54 |
| **New Relic tool** | 166, 191 |
| **Node environment** — about | 125–126, 133 |
| **Node** — configuration considerations | 128 |
| **Node** — installing | 126 |
| **Node** — libraries supported | 127 |
| **Node** — organizing files in | 127 |
| **node package manager (npm)** | 84–86 |
| **Node Version Manager (nvm)** | 126 |
| **Node.js** — performance advantages | 2 |
| **Node.js** — random generators | 139 |
| **Node.js** — **Stampit** and | 69 |
| **Nodetime tool** | 167 |
| **NoSQL data stores** | 5, 6 |
| **npm (node package manager)** | 84–86 |
| **nvm (Node Version Manager)** | 126 |

### O（p235）

| 关键词 | 原书页码 |
|---|---|
| **[[OAuth]] 2.0 standard** | 149 |
| **`Object` constructor** — `assign()` method | 56 |
| **`Object` constructor** — `create()` method | 53–55, 64, 66, 77 |
| **`Object` constructor** — `prototype` property | 53–55 |
| **object literal notation** — about | 52 |
| **object literal notation** — JSON and | 2, 3, 5 |
| **object literal notation** — object creation example | 60 |
| **object-oriented design** — foundational principles | 48 |
| **object-oriented design** — gorilla/banana problem | 49 |
| **object-oriented design** — on inheritance | 49–50 |
| **objects** — about | 47 |
| **objects** — as collections | 33 |
| **objects** — creating | 59–61, 65–69 |
| **objects** — factory methods | 52, 61–64 |
| **objects** — fluent APIs and | 36 |
| **objects** — fluent style JavaScript and | 51–53 |
| **objects** — JavaScript advantages | 2 |
| **objects** — promises and deferreds | 42–44 |
| **objects** — prototypal inheritance | 3, 51, 64–69 |
| **objects** — prototypes | 52–59 |
| **`ok()` function** | 209 |
| **One Hour Translation service** | 205 |
| **one-time passwords (OTPs)** | 143 |
| **Open Closed Principle** | 72 |
| **OpenID** | 145, 149 |
| **optimizing for speed (design principle)** | 191 |
| **Osmani, Addy** | 102 |
| **OTPs (one-time passwords)** | 143 |

### P（p235–p236）

| 关键词 | 原书页码 |
|---|---|
| **parameters** — named | 28 |
| **parameters** — sorting | 30 |
| **parametric polymorphism** | 32 |
| **parentheses ()** | 20 |
| **partial application** | 40 |
| **password salts** | 138 |
| **passwords** — about | 137 |
| **passwords** — brute force attacks | 139–140 |
| **passwords** — password salts | 138 |
| **passwords** — rainbow tables | 138 |
| **passwords** — stolen | 141 |
| **passwords** — variable time equality | 140 |
| **passwords** — vulnerability of | 138 |
| **performance** — JavaScript advantages | 2 |
| **performance** — profiling | 166 |
| **Persona (Mozilla)** | 145 |
| **plug-ins (loader)** | 81–82 |
| **Polymer website** | 125 |
| **polymorphism** — ad-hoc | 32 |
| **polymorphism** — collection | 32–34 |
| **polymorphism** — function | 29–32 |
| **polymorphism** — parametric | 32 |
| **possession factor (authentication)** | 143 |
| **POST verb (HTTP)** | 7–8, 159, 175, 178 |
| **primitive types** | 47 |
| **private data, encapsulation and** | 59, 61–64, 68 |
| **privileged methods** | 25 |
| **production testing phase (feature-toggle)** | 195 |
| **promises (objects)** | 42–44 |
| **prototypal inheritance** — about | 2, 51 |
| **prototypal inheritance** — custom tags and | 123 |
| **prototypal inheritance** — with stamps | 64–69 |
| **prototype chain** | 2, 53 |
| **Prototype library** | 53 |
| **prototypes** — about | 52–53 |
| **prototypes** — cloning | 56–57 |
| **prototypes** — delegate | 53–55, 66 |
| **prototypes** — flyweight pattern | 57–59 |
| **`publish_actions` permission** | 148 |
| **pure functions** | 11, 38–39 |
| **PUT verb (HTTP)** | 7–8, 175, 178 |

### Q（p236）

| 关键词 | 原书页码 |
|---|---|
| **QUnit framework** — about | 207 |
| **QUnit** — `asyncTest()` function | 27 |
| **QUnit** — client-side code and | 88–89 |
| **QUnit** — `equal()` function | 27, 209 |
| **QUnit** — `module()` function | 208 |
| **QUnit** — `ok()` function | 209 |
| **QUnit** — `start()` function | 27 |
| **QUnit** — `stop()` function | 27 |
| **QUnit** — task output example | 96 |
| **QUnit** — `test()` function | 209 |

### R（p236）

| 关键词 | 原书页码 |
|---|---|
| **rainbow tables** | 138 |
| **random generators** | 139 |
| **RBACs (role-based access controls)** | 147 |
| **RDBMS (Relational Database Management System)** | 5, 6 |
| **`.reject()` method** | 43 |
| **Relational Database Management System (RDBMS)** | 5, 6 |
| **remote procedure calls (RPCs)** | 174 |
| **Representational State Transfer (REST)** | 6–8 |
| **representations** | 11 |
| **request serializers** | 157–158 |
| **`require()` function** | 82 |
| **Require.js** | 81 |
| **`.resolve()` method** | 43 |
| **resources, defined** | 179 |
| **responsive (design principle)** | 189–190 |
| **REST (Representational State Transfer)** | 6–8 |
| **RESTful APIs** — building | 171–172 |
| **RESTful APIs** — HTTP verbs and | 7, 175, 178 |
| **RESTful APIs** — optimizing for speed | 191 |
| **RESTful APIs** — responsive | 189–190 |
| **RESTful APIs** — self-describing | 182–189 |
| **RESTful APIs** — usable | 172–182 |
| **retina scanners** | 144 |
| **reusability in code development** | 4 |
| **Riot.js library** | 115 |
| **role-based access controls (RBACs)** | 147 |
| **rollout phase (feature-toggle)** | 195 |
| **routing** — Express framework support | 129 |
| **routing** — resourceful | 178–182 |
| **RPCs (remote procedure calls)** | 174 |

### S（p236–p237）

| 关键词 | 原书页码 |
|---|---|
| **SaaS (Software as a Service)** | 154 |
| **salting passwords** | 138 |
| **Satrom, Brandon** | 171 |
| **scope (function)** | 22 (see function scope) |
| **security** — authentication | 137–147 |
| **security** — authorization | 147–150 |
| **security** — logging breaches | 153 |
| **security** — recommendations | 150 |
| **self-describing (design principle)** — about | 182 |
| **self-describing** — affordances and | 182 |
| **self-describing** — HATEOAS acronym and | 183–184 |
| **self-describing** — HTML and | 185 |
| **self-describing** — Jade template engine | 185–187 |
| **self-describing** — Jiron type | 187–189 |
| **self-invoked anonymous functions** | 18 |
| **semantic versioning** | 85 |
| **semicolons (best practice)** | 211 |
| **separation of concerns** — about | 99 |
| **separation of concerns** — application presentation | 117–125 |
| **separation of concerns** — best practices | 226 |
| **separation of concerns** — client-side concerns | 100–125 |
| **separation of concerns** — DOM manipulation | 117–125 |
| **separation of concerns** — events | 106–112 |
| **separation of concerns** — module management | 101–105 |
| **separation of concerns** — MVC architecture | 114–117 |
| **separation of concerns** — server-side concerns | 125–134 |
| **serializers, request** | 157–158 |
| **server-side operations** — logging server operations | 153 |
| **server-side operations** — logging server requests | 156–160 |
| **server-side operations** — node style modules | 82–83 |
| **server-side operations** — separation of concerns | 125 |
| **service alerts, logging** | 165 |
| **shadow DOM** | 122–125 |
| **shims, defined** | 217 |
| **Shore, James** | 87 |
| **side effects** — best practices | 221–223 |
| **side effects** — minimizing | 10–12 |
| **Siebel, Peter** | 49 |
| **Simple Queue Service (SQS)** | 108 |
| **single sign on (SSO)** | 145 |
| **snapshots of virtual machines** | 153 |
| **Snook, Jonathan** | 97 |
| **Software as a Service (SaaS)** | 154 |
| **sorting parameters** | 30 |
| **`speakeasy` module** | 143 |
| **Splunk tool** | 168 |
| **SQL (Structured Query Language)** | 5 |
| **SQS (Simple Queue Service)** | 108 |
| **square bracket notation** | 20, 30 |
| **SSO (single sign on)** | 145 |
| **stack trace** | 160 |
| **staging phase (feature-toggle)** | 195 |
| **Stampit library** — about | 65–69 |
| **Stampit** — `.compose()` method | 69, 76 |
| **Stampit** — `.enclose()` method | 76 |
| **Stampit** — `.state()` method | 76 |
| **Stampit** — defining factory | 74 |
| **Stampit** — `.enclose()` method | 67 |
| **Stampit** — `.methods()` method | 66, 76 |
| **Stampit** — `.state()` method | 67 |
| **stamps** | 64–69 |
| **`start()` function** | 27 |
| **stateless functions** | 11, 38–39 |
| **stolen passwords** | 141 |
| **`stop()` function** | 27 |
| **storage, data** | 5–6 |
| **Structured Query Language (SQL)** | 5 |
| **subclassing** | 49, 52, 115 |
| **switch statement** | 223–226 |
| **syntax (JavaScript)** | 3 |

### T（p237）

| 关键词 | 原书页码 |
|---|---|
| ***The Tao of Jeet Kun Do* (Lee)** | 52 |
| **[[TDD]] (test-driven development)** | 89 |
| **templates** — about | 120–122 |
| **templates** — Express framework support | 132 |
| **templates** — Jade template engine | 185–187 |
| **`test()` function** | 209 |
| **test-driven development (TDD)** | 89 |
| **testing** — eliminating false positives | 89 |
| **testing** — features | 195 |
| **testing** — functional tests | 87 |
| **testing** — JavaScript example tests | 207 |
| **Tethras service** | 205 |
| **`text!` plug-in** | 81 |
| **`this` keyword** | 21, 51 |
| **tiers, defined** | 100 |
| **timing attacks** | 140 |
| **Tinyapp module management** | 102–105, 110–112 |
| **TodoMVC project** | 101, 117 |
| **Twitter** — authentication and | 146 |
| **Twitter** — Bootstrap framework | 89 |

### U（p237）

| 关键词 | 原书页码 |
|---|---|
| **UMD (universal module definition)** | 80 |
| **Underscore.js library** — about | 3 |
| **Underscore** — collection polymorphism and | 34 |
| **Underscore** — event aggregators and | 107 |
| **Underscore** — `.extend()` method | 29, 56 |
| **Underscore** — template support | 120–121 |
| **Unicode CLDR** | 203 |
| **Uniform Resource Indicator (URI)** | 7 |
| **universal module definition (UMD)** | 80 |
| **URI (Uniform Resource Indicator)** | 7 |
| **usability (design principle)** — consistency | 172, 174–182 |
| **usability** — focus | 172–174 |
| **user stories** | 87 |

### V（p237–p238）

| 关键词 | 原书页码 |
|---|---|
| **van Straaten, Anton** | 45 |
| **`var` keyword** | 22, 213 |
| **Venners, Bill** | 77 |
| **view (MVC)** | 114, 117 |
| **viral factor (K-factor)** | 155 |
| **virtual machines, snapshots of** | 153 |
| **Virtual Private Networks (VPNs)** | 4 |
| **Vlissides. John** | viii |
| **VPNs (Virtual Private Networks)** | 4 |

> [!info] 原文笔误标注
> **"Vlissides. John, viii"** —— **姓与名之间用了句号而非逗号**（GoF 四位作者之一，正确写法为 "Vlissides, John"）。如实标注。

### W / X / Y / Z（p238）

| 关键词 | 原书页码 |
|---|---|
| **Web Components** | 122–125 |
| **WebID** | 145 |
| **widgets, defined** | 99 |
| ***The Wilderness Downtown* (film)** | 3 |
| **`X-HTTP-Method-Override` header** | 175 |
| **XML (Extensible Markup Language)** | 6 |
| **`XMLHttpRequest` object** | 1 |
| **Xstyle framework** | 82 |
| **YUI blog** | 77 |
| **Zakas, Nicholas** | 102 |

### About the Author（p239）

- **Eric Elliott 是 JavaScript 应用开发的老兵。** 他曾任：
  - **Adobe Creative Cloud 团队的 computer scientist**
  - **Tout（社交视频）的 JavaScript lead**
  - **Zumba Fitness（全球领先健身品牌）的客户端架构负责人**
  - **作者、公共演讲者、UX 顾问、病毒式应用顾问**
- **他与世界上最美丽的女人住在旧金山湾区。**

### Colophon（p239）

- **封面动物是 argali（盘羊，*Ovis ammon*）** —— 一种漫游于中亚高地的野生绵羊。**通常栖息在海拔约 3,000 到 5,000 米的高海拔地区**，栖息地随地理位置而变（包括山地、草原山谷、岩石露头与开阔沙漠）。
- **盘羊与家养绵羊近亲。长度大致与家羊相同，但更高更重。** 体色每只都不同，从浅黄到红棕再到深灰棕。
- **高度群居，成大型单性群，数量可达 100 只。** 交配季这些群会合在一起，雄性为接近雌性而竞争 —— **竞争常常很暴力，撞角声会在山间回响。**
- **雌雄都有角，但雄性的角更大更壮观，可达雄性体重的 13%。螺旋状的角向前盘绕，重量可观。**
- **盘羊在其整个分布区内被视为濒危或受威胁物种**，主要原因是**家羊过度放牧导致的栖息地丧失与狩猎**。作为世界上最大的绵羊，**收集一只战利品标本的诱惑很强**。它们因肉和角（用于传统中药）而被猎杀，**偷猎仍是一个主要问题。**
- **封面图片来自 Johnson's Natural History。封面字体是 URW Typewriter 和 Guardian Sans。正文字体是 Adobe Minion Pro；标题字体是 Adobe Myriad Condensed；代码字体是 Dalton Maag 的 Ubuntu Mono。**

---

## 复习检查清单

> [!question] 第 1 章 The JavaScript Revolution
> - [ ] 说出 JavaScript 的 6 大优势：Performance / Objects / Syntax / First-Class Functions / Events / Reusability。
> - [ ] 画出典型现代 JS 应用的 **7 层 Infrastructure**，说明每层职责。
> - [ ] 解释为什么 NoSQL + JSON 是天生一对；**循环引用（circular references）**为什么是 JSON 的痛点。
> - [ ] 说清 **PUT vs POST**（创建 vs 更新、幂等性）。

> [!question] 第 2 章 Functions
> - [ ] 三种函数定义方式：**声明 / 表达式 / 方法字面量**，各自 hoisting 行为差异。
> - [ ] **命名函数表达式（NFE）** 的价值与 **IE8 的 bug**。
> - [ ] **lambda / closure / first-class function / higher-order function** 四者的区别。
> - [ ] `this` 的四种绑定；`.call()` / `.apply()` / `.bind()` 的用法与区别。
> - [ ] **Hoisting**：declaration pass vs execution pass；为什么「一个函数一个 var、放顶部」。
> - [ ] **闭包**如何实现数据私有（privileged methods）。
> - [ ] **具名参数**（options 对象 + `$.extend()`）、**函数多态**（`[].slice.call(arguments, 0)`）、**集合多态**（`{}.toString.call(x)`）、**方法链 / fluent API**。
> - [ ] **纯函数 / 无状态函数**；**偏应用 vs 柯里化**。
> - [ ] **回调 → Promise/Deferred（`.when()`）** 的演进。
> - [ ] 背下 **Anton van Straaten 的 koan**。

> [!question] 第 3 章 Objects
> - [ ] GoF 两条原则：**面向接口编程 / 优先组合**。
> - [ ] **类式继承的 5 大问题**；**gorilla/banana problem**。
> - [ ] **Fluent-Style JavaScript 的 6 个要素**；构造函数 + `new` 的问题。
> - [ ] **委托原型**（`Object.create()` + polyfill）vs **原型克隆**（`extend()`）。
> - [ ] **Flyweight 模式**如何省内存。
> - [ ] **三种对象创建方式**：构造函数 / 字面量 / 工厂。
> - [ ] **Stampit**：`methods()` / `state()` / `enclose()` / `.compose()`。

> [!question] 第 4 章 Modules
> - [ ] **模块化的 5 条原则**：specialized / independent / decomposable / recomposable / substitutable。
> - [ ] **接口**的设计要点（以 storage 为例）。
> - [ ] **模块模式**的 3 个版本（无导出 / 导出对象 / 可选 AMD）。
> - [ ] **AMD** `define()` / `require()` / `text!` 插件 / 两个严重缺点。
> - [ ] **CommonJS / Node 模块**；npm `package.json` 关键字段；**语义化版本**。
> - [ ] **ES6 模块**：`export` / `import` / `export default`。
> - [ ] **npm + Grunt + Browserify + JSHint + QUnit** 的完整构建/部署流水线。

> [!question] 第 5 章 Separation of Concerns
> - [ ] 客户端 **10 大关注点**；minimal lib vs monolithic lib。
> - [ ] **Tinyapp 模块管理**：environment / pageData / beforeRender / load / render。
> - [ ] **事件三种模型**：emitter / aggregator / queue，如何选择。
> - [ ] **MVC / MV\* / MVP / Passive View** 的区别；Backbone 的 Router/View/Model/Collection。
> - [ ] **事件委托**；模板（Underscore）；**Web Components**（Shadow DOM + 自定义元素 + `document.register()` + Polymer）。
> - [ ] **Node + Express**：nvm 安装、文件组织、配置、路由、中间件、错误处理、模板、静态文件；**"Let it crash"**。

> [!question] 第 6 章 Access Control
> - [ ] **彩虹表 / 盐 / 暴力破解 / 密钥拉伸（PBKDF2）**。
> - [ ] **变长时间相等（variable time equality）**与 `constantEquals()`。
> - [ ] **Credential**（install / hash / verify / passport-local）。
> - [ ] **多因素**：knowledge / possession / inherence + geofencing。
> - [ ] **联邦式（Persona / WebID）vs 委托式（Facebook SDK）**。
> - [ ] **ACL / MAC / RBAC**；`authorize()` 中间件。
> - [ ] **[[OAuth]] 2.0**：与 OpenID 的区别、6 步流程、`oauth2orize` / `passport-http-bearer`。

> [!question] 第 7 章 Logging
> - [ ] 日志的 **6 个目的**：debugging / ops / security / auditing / analytics / viral factor。
> - [ ] `console.trace()` / `console.time()` / `console.timeEnd()`。
> - [ ] **KPI**（CLTV / MRR / 获客成本 / 流失率）与 **K-factor `k = i × c`**。
> - [ ] **日志检查清单**；**Bunyan serializer**；`log.requestLogger()` / `log.errorLogger()`。
> - [ ] **`/log.gif` 跟踪像素**为什么用 GET 而不是 POST。
> - [ ] 告警、目标、性能剖析（New Relic / AppDynamics）、数据挖掘（Splunk / Mixpanel / KISSmetrics）。

> [!question] 第 8 章 Building RESTful APIs
> - [ ] **漂亮 API 的 4 个特性** ↔ **4 个目标** 的映射表。
> - [ ] **Focus**（反例：嵌套地狱 JSON）与 **Consistency**。
> - [ ] **REST vs RPC**：动词 vs 名词、面向控制 vs 面向数据。
> - [ ] **method override**（`X-HTTP-Method-Override` / `_method`）的两个动机。
> - [ ] **405 vs 404**；完整 Express 骨架（含 `errorHandler({server: server})`）。
> - [ ] **资源化路由 5 条映射**；**PUT 创建的两大优势**（幂等 + 离线）。
> - [ ] **H-Factors 九种 affordance**；**HATEOAS** 的 5 大优势与 2 大缺点；**"Code to the media type, not to the message"**。
> - [ ] **HTML / Jade / Jiron** 作为 API 媒体类型的取舍。
> - [ ] **响应式 API 的 7 种请求参数**（Accept/Embed/Sideline/Sort/Paging/Fields/Filter）。
> - [ ] **速度优化 15 条清单**。

> [!question] 第 9 章 Feature Toggle
> - [ ] **为什么要在路由级别 toggle**（而不是每个操作都检查）。
> - [ ] **超媒体 API + 超媒体客户端 = 用链接的有无当开关**。
> - [ ] **Feature 生命周期 7 阶段**：命名 → 开发 → staging → 生产测试 → 灰度 → 默认激活 → 完全集成。
> - [ ] 客户端实现：`.ft-<feature>` class + `?ft=` URL 参数 + **Stampit 组合 EventEmitter**。
> - [ ] 服务端百分比灰度：`parseInt(userId, 36) % 100 < percent`。

> [!question] 第 10 章 Internationalization
> - [ ] **"So when is the right time to get started? Right now."** —— 为什么事后补 i18n 极难。
> - [ ] **Moment.js / i18next / Globalize + CLDR**。
> - [ ] **先解析 locale 再首次渲染**；用 cookie 而非服务端 session 存偏好。
> - [ ] `locale(supportedLocales)` 中间件；`Globalize.loadTranslation()` / `.locale()` / `.translate()`。
> - [ ] 真实成本：**< $0.20/词，无最低消费**。

> [!question] Appendix A JavaScript Style Guide
> - [ ] **QUnit** 四件套：`module()` / `test()` / `ok()` / `equal()`。
> - [ ] **ASI 三大坑**：下一行以 `+` / `[` / `(` 开头。
> - [ ] **括号放右侧**；**IIFE 避免命名冲突**；**永远用 var**；**一个函数一个 var**。
> - [ ] **别滥用常量** → 用配置（`$.extend({}, defaults, options)`）。
> - [ ] **函数式迭代器**；**shim vs polyfill**；ES5-shim / MDN。
> - [ ] **falsy 5 值**；`new Boolean(false)` 是 truthy；`if (x)` vs `exists(x)`；`==` vs `===`。
> - [ ] **避免副作用**：返回新对象（`extend({}, obj)`）。
> - [ ] **别用 switch** → 用 **method lookup / action object**；写 switch 前先问 5 个问题。
> - [ ] **别用 eval()** 及其分身（`Function()` 字符串、`setTimeout()` 字符串）。

---

## 相关笔记

- [[JavaScript]] —— 语言本体：语法、类型、作用域、**闭包**
- **模块化** —— 模块模式 / AMD / CommonJS / ES6 Modules / **Browserify**
- **原型继承** —— 委托原型、`Object.create()`、**Stampit**、Flyweight
- **函数式编程** —— 纯函数、**高阶函数**、**柯里化**、偏应用
- **异步** / **Promise** —— 回调 → Deferred/Promise 的演进
- **事件驱动** —— emitter / aggregator / queue、事件委托
- [[MVC]] / **MVVM** —— MV\* 家族与 Backbone / Angular 对比
- **构建工具** —— npm、**Grunt**、JSHint、语义化版本
- [[单元测试]] / [[TDD]] / **QUnit** —— 测试金字塔与断言风格
- **Node.js** / **Express** —— 服务端关注点、中间件、错误处理
- [[REST]] / **HATEOAS** —— H-Factors、超媒体、资源化路由
- [[OAuth]] —— 认证与授权、多因素、ACL/MAC/RBAC
- **日志** / **Bunyan** —— 结构化日志、serializer、K-factor
- **DOM** / **jQuery** / **Underscore.js** / **Backbone.js** / [[AngularJS]] —— 前端呈现层
- [[Ajax]] —— 客户端与服务器的通信基础

> [!tip] 全书一句话总纲
> **"The UX is the soul of an application; the API is the heart."** —— 而支撑这两者的，是**模块化 + 原型继承 + 闭包 + 事件驱动**这四根 JavaScript 架构支柱。






