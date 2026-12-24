---
title: "OAuth 机制原理与 Spring Security 配置实践"
source: "4f5a015c70202d46.txt"
author: ""
tags:
  - 安全/OAuth2
  - Spring Security
  - 认证授权
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 7802
---

# OAuth 机制原理与 Spring Security 配置实践

> [!abstract] 全文主线
> 四篇文档合成的一条**认证授权完整链路**：
> **为什么需要 OAuth（原理）→ OAuth2 的四种授权模式怎么选 → Spring 怎么搭 Authorization Server / Resource Server → 落地到 Spring Security 的表单登录与 Boot 自动配置。**
>
> 一句话抓住本质：[[OAuth 2]] 的全部设计目标就是 —— **让第三方拿到一枚"有限权限、带有效期、可撤销"的令牌，而不是拿到用户的账号密码。**

> [!warning] 语料完整性说明（先读）
> 本语料为 DOCX 抽取，**所有代码块、XML 配置、`schema.sql`、截图均在抽取中丢失**，多处只剩"配置如下："而无内容。
> 凡标注「⚠️ 原文代码块缺失」处，均为**按语义补写的标准写法**（便于手敲复习），无从推断的标注"原文此处缺失"。
> 原文存在**编号错乱**，如实标注，不擅自重排：
> - 第一篇：编号 `1,2,2,3,4,5,6,7,8,9,12,13` —— **缺 10、11**，且**两个序号 2**。
> - 第二篇：从 `2. The Authorization Server` 起 —— **缺 1**；`3. The Resource Server` 后直接 `3.2` —— **缺 3.1**。
> - 第三篇：从 `3. Spring Security Java Configuration` 起 —— **缺 1、2**；出现**两个序号 8**。
> - 第四篇：从 `2. Default Security Setup` 起 —— **缺 1**。

---

## 目录概览

| 篇 | 主题 | 产出 |
|---|---|---|
| 第一篇 | OAuth机制原理（开放授权机制） | 概念、案例、1.0 vs 2.0、四种授权模式、refresh token |
| 第二篇 | Spring REST API + OAuth2 + Angular | 授权服务器 / 资源服务器的搭建与四种模式实操 |
| 第三篇 | Spring Security Form Login | Java Config / XML Config / web.xml / Basic 认证 |
| 第四篇 | Spring Boot Security Auto-Configuration | 默认安全配置、如何禁用自动配置 |

---

## 第一篇 OAuth机制原理（开放授权机制）

> [!tip] 本篇定位
> 概念篇。复习目标是**能把"为什么不能用密码 sharing"讲清楚，并默写四种授权模式的适用边界**。

### 1. 定义

- **OAuth（Open Authorization，开放授权）** 是**为用户资源的授权定义了一个安全、开放及简单的标准**。
- **第三方无需知道用户的账号及密码，就可获取到用户的授权信息，并且这是安全的。**

### 2. 产生动因

- **开放平台的核心问题在于用户验证和授权。**
- 对于**服务提供商**来说，一般不会希望第三方**直接使用用户名和密码来验证用户身份**，**除非双方具有很强的信任关系**。
- **OAuth 协议正是为了解决服务整合时"验证和授权"这一根本问题而产生的。**
- **具有同样认证功能的协议还有 OpenID。**

> [!note] 考点：OAuth vs OpenID 的分工（记忆锚点）
> - **OAuth 解决"授权"（Authorization）**：你能不能访问我的资源。
> - **OpenID 解决"认证"（Authentication）**：你是谁。
> 二者正交，常组合使用（OpenID Connect = OAuth2 + 身份层）。

### 2'. 案例：网盘照片 + 在线打印服务

> [!info] 原文此处编号为第二个 `2`
> 语料原文有两个标号 2，此处保留原样，标为 2'。

场景：

> 一个用户拥有两项服务：一项服务是**图片在线存储服务 A**，另一个是**图片在线打印服务 B**。
> 由于服务 A 与服务 B 是由**两家不同的服务提供商**提供的，所以用户在这两家服务提供商的网站上**各自注册了两个用户**，假设这两个**用户名各不相同，密码也各不相同**。
> 当用户要使用服务 B 打印存储在服务 A 上的图片时，用户该如何处理？

| 方案 | 做法 | 评价 |
|---|---|---|
| **方法一**（手动搬运） | 用户**先将待打印的图片从服务 A 上下载下来并上传到服务 B 上打印** | **安全**但**处理比较繁琐，效率低下** |
| **方法二**（交出密码） | 用户**将在服务 A 上注册的用户名与密码提供给服务 B**，服务 B 使用用户的帐号再去服务 A 处下载待打印的图片 | **效率提高了**，但是**安全性大大降低了** —— 服务 B 可以使用用户的用户名与密码去服务 A 上**查看甚至篡改用户的资源** |

> [!warning] 方法二的三宗罪（面试常答）
> 1. **权限过大**：拿到密码 = 拿到该用户在 A 上的**全部资源**，而非"仅那张照片"。
> 2. **无法收回**：只有改密码才能撤销授权，牵一发动全身。
> 3. **凭据扩散**：密码会在更多系统中留存，**泄漏面变大**。
> OAuth 正是对症下药：用一个**限时、限范围、可回收的令牌**代替密码。

### 3. 概述

- OAuth 是一个**开放标准**，**允许用户让第三方应用访问该用户在某一网站上存储的私密的资源（如照片，视频，联系人列表）**，**而无需将用户名和密码提供给第三方应用**。
- OAuth **允许用户提供一个令牌，而不是用户名和密码**，来访问他们存放在特定服务提供者的数据。
- **每一个令牌授权一个特定的网站**（例如，视频编辑网站）**在特定的时段**（例如，接下来的 **2 小时**内）**访问特定的资源**（例如，**仅仅是某一相册中的视频**）。

> [!note] 令牌三属性（**必背**）
> 一个 [[OAuth 2]] token 约束了三个维度：**① 特定网站（client）② 特定时段（有效期）③ 特定资源（scope）**。
> 少了任何一个，"最小权限原则"就不成立。

### 4. 特点

| 特点 | 原文要点 |
|---|---|
| **简单** | 不管是 OAUTH 服务提供者还是应用开发者，**都很容易于理解与使用** |
| **安全** | **没有涉及到用户密钥等信息**，更安全更灵活 |
| **开放** | **任何服务提供商都可以实现 OAUTH，任何软件开发商都可以使用 OAUTH** |

### 5. 核心工作流程

- OAuth **为客户端提供了一种代表资源拥有者访问受保护资源的方法**。
- 在客户端访问受保护资源之前，它**必须先从资源拥有者获取授权（访问许可）**，然后**用访问许可交换访问令牌（Access Token）**。
- **Access Token 包含许可的作用域、持续时间和其它属性等信息**。
- **客户端通过向资源服务器出示访问令牌来访问受保护资源。**

```mermaid
flowchart LR
  RO[资源拥有者 User] -->|1 授予许可| C[Client 第三方应用]
  C -->|2 用许可换取| AS[授权服务器]
  AS -->|3 发放 Access Token| C
  C -->|4 出示 Token| RS[资源服务器]
  RS -->|5 返回受保护资源| C
```

> [!note] 三个角色 vs 两个服务器（别混）
> 角色：**资源拥有者（Resource Owner）**、**客户端（Client）**、**资源服务器（Resource Server）**、**授权服务器（Authorization Server）**。
> 资源服务器与授权服务器在物理上可合可分——Spring 里常拆成两个独立服务（见第二篇）。

### 6. OAuth 1.0 主要流程（四步骤）

1. **获取未授权的 Request Token**
2. **请求用户授权 Request Token**
3. **使用授权后的 Request Token 换取 Access Token**
4. **使用 Access Token 访问或修改受保护资源。**

### 7. OAuth 1.0 的缺陷

| 缺陷 | 原文表述 |
|---|---|
| 移动端支持差 | oauth1.0 **对手机客户端、移动设备等非 server 第三方的支持不好**。原因是 **oauth1.0 将多种流程合并成了一种**，而事实证明**这种合并的流程体验性非常差** |
| 流程繁琐 | oauth1.0 的**三步认证过程比较繁琐和复杂**，对第三方开发者**增加了极大的开发难度** |
| 加密复杂 | oauth1.0 的**加密需求过于复杂**，第三方开发者使用 oauth 之前**需要花费精力先实现 oauth1.0 的加密算法** |
| token 永久有效 | oauth1.0 生成的 **access_token 要求是永久有效的**，这导致的问题是**网站的安全性和破坏网站的架构** |

> [!warning] 易错点：1.0 的"永久有效"为什么会"破坏网站架构"
> token 永不失效 ⇒ 服务端**必须永久保存全部 token 且无法自然淘汰**，无法做水平扩展式的无状态校验，也无法在下发后收回权限。**这就是 2.0 引入短期 access_token + 长期 refresh_token 的直接动因。**

### 8. OAuth 2.0 针对 1.0 的改进

| 改进 | 原文表述 |
|---|---|
| 多流程 | oauth2.0 **提出了多种流程**，**各个客户端按照实际情况选择不同的流程**来获取 access_token。这样**解决了对移动设备等第三方的支持**，也**解决了拓展性的问题** |
| 去掉加密 | oauth2.0 **删除了繁琐的加密算法**，**利用了 HTTPS 传输对认证的安全性进行了保证** |
| 流程更短 | oauth2.0 的**认证流程一般只有 2 步**，对开发者来说**减轻了负担** |
| 令牌可刷新 | oauth2.0 **提出了 access_token 的更新方案**：**获取 access_token 的同时也获取 refresh_token**；**access_token 有过期时间，refresh_token 的过期时间较长**，这样能**随时使用 refresh_token 对 access_token 进行更新** |

> [!warning] 最大易错点：2.0 **不是** 1.0 的兼容升级
> OAuth 2.0 与 1.0 **互不兼容**（签名机制、术语、流程全换）。
> 且 2.0 **本身不提供签名加密**，安全性**完全依赖 HTTPS**（RFC 6749 明确要求 TLS）。这是它最受争议的一点。

### 9. 客户端的授权模式

- 客户端**必须得到用户的授权（authorization grant）**，才能**获得令牌（access token）**。
- **OAuth 2.0 定义了四种授权方式**：

| 授权模式 | 原文定义 |
|---|---|
| **授权码模式**（authorization code） | **功能最完整、流程最严密的授权模式**。其特点就是**通过客户端的后台服务器，与"服务提供商"的认证服务器进行互动** |
| **简化模式**（implicit） | — |
| **密码模式**（resource owner password credentials） | — |
| **客户端模式**（client credentials） | — |

> [!info] 原文缺此节：编号缺失
> 原文编号从 9 直接跳到 12，**缺 10、11**，无任何标题线索，如实标注。

### 12. 刷新令牌（Refresh Token）

- **OAuth2.0 引入刷新令牌的方式重新获取访问令牌。**
- **访问令牌的生命周期通常比资源拥有者授予的要短一些。**
- **当分发一个访问令牌时，授权服务器可以同时传回一个刷新令牌**，在**当前访问令牌超时后，客户端可以用这个刷新令牌重新获取一个访问令牌**。
- **当请求新的访问令牌时，刷新令牌担当起访问许可的角色。**
- 使用刷新令牌，**不再需要再次与资源拥有者交互，也不需要存储原始的访问许可**来获得访问令牌和刷新令牌。

> [!note] 原注
> **可以使用刷新令牌，也可以直接使用客户端的私有证书。**

> [!question] 自测
> Q：为什么不直接把 access_token 设成长期有效，而要引入 refresh_token？
> A：access_token 会被**频繁携带访问资源服务器**，泄漏面大 ⇒ 必须短期；refresh_token **只在与授权服务器通信时使用一次**、接触面小 ⇒ 可长期。这样在"免用户重复授权"与"泄漏影响可控"之间取得平衡。

### 13. 四种标准模式详解

> OAuth2 标准**为了应对不同的场景，设计了四种不同的标准模式**。

#### 13.1 授权码模式（authorization code）

① **流程**：
**授权码模式是四种模式中**最繁琐**也是**最安全**的一种模式。
`client` 向资源服务器请求资源 → **被重定向到授权服务器（AuthorizationServer）** → **浏览器向资源拥有者索要授权**，之后**将用户授权发送给授权服务器** → **授权服务器将授权码（AuthorizationCode）转经浏览器发送给 client** →
**client 拿着授权码向授权服务器索要访问令牌** → **授权服务器返回 Access Token 和 Refresh Token 给 client**。

② **为什么最安全**：
这种模式一般用于 **client 是 Web 服务器端应用**或**第三方的原生 App 调用资源服务**的时候。
因为在这种模式中 **AccessToken 不会经过浏览器或移动端的 App，而是直接从服务端去交换**，这样就**最大限度的减小了 AccessToken 泄漏的风险**。

③ **请求流程**：

> [!warning] 实操要点（原文明确强调）
> 使用 `client_id` 和 `client_secret` 换取授权码的过程，**使用浏览器请求地址并跳转才能做到（postman 不能跳转重定向）**。

```
http://localhost:7010/uaa/oauth/authorize?response_type=code&client_id=wx_takeout_client_id&redirect_uri=http://localhost:7010/uaa/login
```

| 参数 | 值 | 含义 |
|---|---|---|
| `response_type` | `code` | 表明走**授权码模式** |
| `client_id` | `wx_takeout_client_id` | 客户端标识 |
| `redirect_uri` | `http://localhost:7010/uaa/login` | 授权完成后回调地址 |

> [!note] 关键结论
> 授权码这一步走的是**浏览器前端通道**（所以 authorization code 可能暴露），
> 而**换 token 那一步必须在后端用 `client_secret` 完成** —— 即便 code 被截获，攻击者没有 secret 也换不到 token。这是"双重通道"设计的精髓。

#### 13.2 简化模式（implicit）

① **相对授权码模式省略了什么**：
**省略了"提供授权码，然后通过服务端发送授权码换取 AccessToken"的过程。**

② **流程**：
`client` 请求资源被浏览器转发至授权服务器 → 浏览器向资源拥有者索要授权，之后将用户授权发送给授权服务器 →
**授权服务器将 AccessToken 以 Hash 的形式存放在重定向 uri 的 fragment 中发送给浏览器** →
**浏览器访问重定向 URI**，**资源服务器返回一个脚本，用以解析 Hash 中的 AccessToken** →
**浏览器将 Access Token 解析出来，将解析出的 Access Token 发送给 client**。

③ **适用场景与安全建议**：
- 一般**用于没有服务器端的第三方单页面应用**，**因为没有服务器端就无法使用授权码模式**。
- 这种模式的使用场景是**基于浏览器的应用**。
- **基于安全性考虑，建议把 token 时效设置短一些**。
- **不支持 refresh token**。

④ **请求流程**（同样必须用浏览器，postman 不行）：

```
http://localhost:7010/uaa/oauth/authorize?response_type=token&client_id=wx_takeout_client_id&redirect_uri=http://localhost:7010/uaa/login
```

- 跳转到登录页面（**如果还没有登录情况下**）；
- **登录授权，直接获取 token**。

> [!warning] 三连考点
> 1. `response_type` 从 **`code` 变成 `token`** —— 这是两个模式在 URL 上的唯一区别，必背。
> 2. Token 放在 URL **fragment（`#` 后面）**而不是 query（`?` 后面）：fragment **不会被浏览器发往服务端**，可避免在 referer、access log 里泄漏。
> 3. **不支持 refresh token** ⇒ token 过期就只能让用户**重新走一遍授权**。

#### 13.3 密码模式（resource owner password credentials）

① **用户直接将自己的用户名密码交给 client**，`client` **用用户的用户名密码直接换取 AccessToken**。
② **client 拿着用户的密码向授权服务器请求 Access Token**；**授权服务器将 Access Token 和 Refresh Token 发送给 client**。
③ **这种模式十分简单，但是却意味着直接将用户敏感信息泄漏给了 client**，因此**这种模式只能用于 client 是我们自己开发的情况下**。一般用于**我们自己开发的第一方原生 App 或第一方单页面应用**。

④ **请求流程**：

- 请求地址：

```
http://localhost:7010/uaa/oauth/token?grant_type=password&username=lixx&password=dw123456
```

- **请求类型：POST。必须为 POST 方式**
- 请求参数：
  1. **URL 中携带的参数**，**`grant_type` 必须为密码模式（`password`）**
  2. **URL 中携带的参数**，系统用户名：**`lixx`**，用户密码：**`dw123456`**
  3. **经过 HttpBasic 加密的 `client_id` 和 `client_secret`**，这里就是 **`wx_takeout_client_id`** 和 **`wx_takeout_secret`** 编码后的值

> [!warning] 使用红线
> 密码模式**破坏了 OAuth 的初衷**（"无需把密码告诉第三方"），所以它**只适用于第一方应用**（你自己写的、用户信任的 App/Web）。
> **任何涉及真正第三方的场景都不该用**，否则等于退化回"方法二"。

#### 13.4 客户端模式（client credentials）

① **这种模式直接根据 client 的 id 和密钥即可获取 token，无需用户参与**。
② **这种模式比较合适消费 api 的后端服务**，比如**拉取一组用户信息**等。
③ **不支持 refresh token**，**主要是没有必要**。

| 项目 | 说明 |
|---|---|
| 请求方式 | **POST** |
| 请求头 | 添加上 **`client_id` 和 `client_secret` 的 basic 编码** |
| 请求体 | **`grant_type` 必须设置为 `client_credentials`** |
| 返回结果 | **accesstoken** |

> [!note] 核心考点
> 客户端模式下 token 代表的**不是某个用户，而是应用自身**。适用于**机器到机器（M2M）**的场景：定时任务、后端服务互调、数据同步。
> 不需要 refresh token 是因为**凭据一直在自己手里**，过期了重新请求一次即可。

#### 四种模式横向对比（汇总表）

| 模式 | grant_type / response_type | 是否需要用户登录 | 是否返回 refresh_token | 典型场景 |
|---|---|---|---|---|
| 授权码 | `response_type=code` + `grant_type=authorization_code` | 是 | **是** | 有后端的 Web 应用、第三方原生 App（**最安全**） |
| 简化 | `response_type=token` | 是 | **否** | 无后端 SPA |
| 密码 | `grant_type=password` | 是（用户名密码给 client） | 是 | **第一方**原生 App / SPA |
| 客户端 | `grant_type=client_credentials` | **否** | **否** | 后端服务间调用（M2M） |

---

## 第二篇 Spring REST API + OAuth2 + Angular

> [!tip] 本篇定位
> 落地篇：**用 Spring 把第一部的授权服务器、资源服务器各自搭出来**。

> [!info] 原文缺此节：编号缺失
> 本篇原文从 `2. The Authorization Server` 起，**缺第 1 节**（推测为项目总述/依赖），如实标注。

### 2. The Authorization Server

#### 2.1. Maven Configuration

> [!info] 原文此处缺失
> 原文仅留标题，`pom.xml` 代码块丢失。
> 回忆要点：需要 **spring-security-oauth2**（旧版）/ **spring-authorization-server**（新版）、**spring-security**、数据源相关依赖。

#### 2.2. @EnableAuthorizationServer

① **创建 Authentication Server。**

② **`configure(ClientDetailsServiceConfigurer clients)` 是核心方法**，用来**配置客户端详情服务（ClientDetailsService）**：
- **客户端详情信息在这里进行初始化**；
- 你**能够把客户端详情信息写死在这里，或者是通过数据库来存储调取详情信息**。
- 有几种授权模型：**授权码模式（Authorization Code）**、**授权码简化模式（Implicit）**、**密码模式（Resource Owner Password Credentials）**、**Client 模式（Client Credentials）**。
- 示例**使用了这四种模式**，并且 **`refresh_token` 表示支持令牌刷新**。

```java
// ⚠️ 原文代码块缺失，按语义补写
@Configuration
@EnableAuthorizationServer
public class AuthorizationServerConfig extends AuthorizationServerConfigurerAdapter {

    @Override
    public void configure(ClientDetailsServiceConfigurer clients) throws Exception {
        clients.inMemory()
            .withClient("client")
            .secret(passwordEncoder().encode("secret"))
            .authorizedGrantTypes("authorization_code", "implicit", "password",
                                  "client_credentials", "refresh_token")
            .scopes("read", "write")
            .redirectUris("http://www.baidu.com");
    }
    // ...
}
```

③ **`configure(AuthorizationServerSecurityConfigurer oauthServer)`**：
该方法参数用于**配置令牌端点（Token Endpoint）的安全约束**，即**配置前来验证 token 的 client 需要拥有 `isAuthenticated()` 角色**。

④ **`configure(AuthorizationServerEndpointsConfigurer endpoints)`**：
该方法参数用来**配置授权（authorization）以及令牌（token）的访问端点和令牌服务（token services）**。
示例中**使用 `JdbcTokenStore` 存储 token**。

```java
// ⚠️ 原文代码块缺失，按语义补写
@Override
public void configure(AuthorizationServerEndpointsConfigurer endpoints) throws Exception {
    endpoints.tokenStore(tokenStore())
             .authenticationManager(authenticationManager);
}

@Bean
public TokenStore tokenStore() {
    return new JdbcTokenStore(dataSource);   // 示例使用 JdbcTokenStore
}
```

> [!note] 三方法的职责分工（必背）
> | 方法 | 参数类型 | 管什么 |
> |---|---|---|
> | `configure(ClientDetailsServiceConfigurer)` | 客户端详情 | 谁来申请、**可用哪些 grant_type**、scope、redirect_uri |
> | `configure(AuthorizationServerSecurityConfigurer)` | 端点安全 | **token 端点谁可以访问**（须 `isAuthenticated()`） |
> | `configure(AuthorizationServerEndpointsConfigurer)` | 端点实现 | **token 存在哪**（JdbcTokenStore / JwtTokenStore / Redis） |

> [!warning] ` JdbcTokenStore` 的坑
> 它需要**真实的数据表**才能工作（见 2.3），不像 `InMemoryTokenStore` 开箱即用。忘了初始化 schema 会直接报错。

#### 2.3. Data Source Configuration

- **配置 `JdbcTokenStore` 用到的数据源**，下面这部分代码**也是在上面代码所在的类中**（即同一个 `AuthorizationServerConfig`）。
- **使用 `DataSourceInitializer` 用于初始化数据库**。
- **`schema.sql` 如下**：（原文 `schema.sql` 内容缺失）

```sql
-- ⚠️ 原文缺失：schema.sql 内容被抽取丢弃
-- Spring Security OAuth2 官方 jdbc schema 关键表：
--   oauth_client_details / oauth_client_token /
--   oauth_access_token   / oauth_refresh_token / oauth_code
```

> [!note] 五张表的作用（复习用）
> | 表 | 存什么 |
> |---|---|
> | `oauth_client_details` | 客户端详情（`client_id` / `secret` / `authorized_grant_types` / `scope`） |
> | `oauth_access_token` | 已签发的 access token |
> | `oauth_refresh_token` | refresh token（与 access token 关联） |
> | `oauth_code` | **授权码**（授权码模式的中间产物，用完即删） |
> | `oauth_client_token` | 客户端令牌 |

#### 2.4. Security Configuration

- 在**客户端获取 token 前**，使用如下 **`securityConfig` 配置一个登录页面**。

授权请求示例：

```
localhost:8080/oauth/authorize?client_id=client&response_type=code&redirect_uri=http://www.baidu.com
```

- 授权界面如：（原文截图缺失）
- **点击 Authorize 后，浏览器就会重定向到百度，并带上 code 参数**（原文截图缺失）

用授权码换 token（原文给出了完整 curl，**原样保留**）：

```bash
curl -X POST -H "Content-Type: application/x-www-form-urlencoded" -d 'grant_type=authorization_code&code=Li4NZo&redirect_uri=http://www.baidu.com' http://client:secret@localhost:8080/oauth/token
```

- 返回 token（原文响应体缺失）

> [!note] 关键结论：curl 也能做第二步
> 注意这里与 13.1 的说法呼应：**第一步（authorize）必须浏览器**（要交互 + 重定向），
> **但第二步（拿 code 换 token）是纯后端 HTTP 调用**，curl 完全可行 —— 因为这一步要 **`client:secret` 做 Basic 认证**，绝不暴露给浏览器。
> URL 里 `http://client:secret@...` 就是 **HTTP Basic 凭据写在 URL UserInfo 部分**。

### 3. The Resource Server

> [!warning] 原文缺此节：编号缺失
> 本篇 `3. The Resource Server` 之后直接是 `3.2`，**缺 3.1**，无标题线索，如实标注。

#### 3.2. Token Store Configuration

在 **Resource Server 中，Token 持久化的配置信息**（原文代码块缺失）。

> [!note] 为什么要单独配
> 资源服务器需要能**验证 token 的真伪**，所以要么**与授权服务器共享同一个 TokenStore**（同一数据源 / 同一 Redis），要么走 3.3 的远程校验。

#### 3.3. Remote Token Service

- 使用 **`@EnableResourceServer`** 注解 Resource Server。
- **为了代替 Token Store，使用 `RemoteTokeServices`**（原文拼写，标准类名为 `RemoteTokenServices`）。
- 它**用在 Authorization Server 上的 `CheckTokenEndPoint` 去校验 AccessToken**，并且**从它获取 `Authentication` object**。

```java
// ⚠️ 原文代码块缺失，按语义补写
@Configuration
@EnableResourceServer
public class ResourceServerConfig extends ResourceServerConfigurerAdapter {

    @Bean
    public RemoteTokenServices remoteTokenServices() {
        RemoteTokenServices services = new RemoteTokenServices();
        services.setCheckTokenEndpointUrl("http://localhost:8080/oauth/check_token");
        services.setClientId("client");
        services.setClientSecret("secret");
        return services;
    }
}
```

> [!note] 两种校验策略对比（高频考点）
> | 方案 | 机制 | 优点 | 缺点 |
> |---|---|---|---|
> | **共享 TokenStore** | 资源服务器直连同一个存储查 token | **无网络开销**，快 | 要求资源服务器能连该存储，**耦合** |
> | **`RemoteTokenServices`** | 每次调授权服务器 `/oauth/check_token` | **解耦**，存储细节不外泄 | **每个请求一次远程调用**，需缓存，成为瓶颈 |
> | **JWT**（延伸） | 资源服务器本地用公钥验签 | 既解耦又快 | token 无法即时吊销 |

#### 3.4. A Sample Controller

- **`@PreAuthorize` 适合进入方法之前验证授权。**
- **`@PreAuthorize` 可以兼顾：角色 / 登录用户权限，参数传递给方法等等。**

```java
// ⚠️ 原文代码块缺失，按语义补写
@PreAuthorize("hasRole('ADMIN')")                            // 角色
@PreAuthorize("#id == authentication.principal.userId")      // 参数与方法级权限
@GetMapping("/users/{id}")
public User get(@PathVariable String id) { ... }
```

> [!warning] 易错点
> `@PreAuthorize` **默认不生效**，需要在配置类上加 **`@EnableGlobalMethodSecurity(prePostEnabled = true)`**（新版 Spring Security 为 `@EnableMethodSecurity`）。
> 忘了加 ⇒ 注解被静默忽略，**权限形同虚设**——这是最危险的低级错误。

---

## 第三篇 Spring Security Form Login

> [!tip] 本篇定位
> 从 OAuth 回到**最基础的会话式认证**：表单登录怎么配。同时覆盖 **Java Config / XML Config / web.xml 三种风格**。

> [!warning] 原文缺此节：编号缺失
> 本篇原文从 `3. Spring Security Java Configuration` 起，**缺 1、2**，如实标注。

### 3. Spring Security Java Configuration

- **通过继承 `WebSecurityConfigurerAdapter` 我们可以创建一个 Spring Security 的配置类**；
- **使用 `@EnableWebSecurity` 可以让 Spring Security 和 MVC 集成**。

#### 3.1. authorizeRequests()

- 通过调用 **`authorizeRequests()`** 和 **`anyRequest().authenticated()`** 就会**要求所有进入应用的 HTTP 请求都要进行认证**。
- **`anonymous()` 允许匿名用户访问，`permitAll()` 无条件允许访问。**
- **对于 `anyMatchers()` 的顺序，越具体的规则应该比更加通用的规则出现在更前面。**

```java
// ⚠️ 原文代码块缺失，按语义补写
@Override
protected void configure(HttpSecurity http) throws Exception {
    http.authorizeRequests()
        .antMatchers("/admin/**").hasRole("ADMIN")   // 具体规则在前
        .antMatchers("/login", "/css/**").permitAll()// 放行
        .anyRequest().authenticated();               // 兜底放最后
}
```

> [!warning] 高频踩坑：规则顺序
> ** `/admin/** ` 必须写在 `anyRequest()` 之前**。一旦通用规则先匹配，具体规则**永远不会被执行** —— 而且**不报错**，表现为"权限配置莫名其妙不生效"。

> [!note] `anonymous()` vs `permitAll()`
> | 写法 | 无凭证访问 | 已登录用户访问 |
> |---|---|---|
> | `anonymous()` | 允许 | **拒绝**（只允许"匿名用户"通过） |
> | `permitAll()` | 允许 | 允许 |
> 登录页、静态资源用 `permitAll()`；想实现"仅未登录可见"这种反直觉需求才用 `anonymous()`。

#### 3.2. formLogin()

**有许多方法用于配置 form login 的行为**（原文未展开具体方法列表）。

```java
// ⚠️ 原文代码块缺失，按语义补写常见配置
http.formLogin()
    .loginPage("/login.html")        // 自定义登录页
    .loginProcessingUrl("/login")    // 表单提交地址
    .defaultSuccessUrl("/home")      // 登录成功跳转
    .failureUrl("/login.html?error")
    .permitAll();
```

#### 3.3. Authentication Manager

- **`configure(final AuthenticationManagerBuilder auth)`** 用于**配置一个认证管理器**。
- 示例中**使用内存认证管理器 `InMemoryUserDetailsManager`**。
- **从 Spring 5 开始，需要定义一个 password encoder：`PasswordEncoder passwordEncoder()`**。

```java
// ⚠️ 原文代码块缺失，按语义补写
@Override
protected void configure(final AuthenticationManagerBuilder auth) throws Exception {
    auth.inMemoryAuthentication()
        .withUser("user").password(passwordEncoder().encode("password")).roles("USER");
}

@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
```

> [!warning] Spring 5 之后的硬性变化
> **不定义 `PasswordEncoder` 会直接抛异常**（`There is no PasswordEncoder mapped for the id "null"`）。
> 明码存储密码在 Spring 5 起**被彻底禁止**，必须显式指定编码器（推荐 `BCryptPasswordEncoder`）。

### 4. Add Spring Security to the Web Application

- 为了使用上述定义的 Spring Security Configuration，需要在 **`web.xml`** 或者 **Java 类**中定义。
- **这个 java 配置类用于 Spring，如果是 Spring Boot 就没必要**（Boot 的自动配置已涵盖）。

```java
// ⚠️ 原文代码块缺失，按语义补写
public class SecurityWebApplicationInitializer
        extends AbstractSecurityWebApplicationInitializer {
    // 非 Boot 项目：注册 springSecurityFilterChain
}
```

### 5. The Spring Security XML Configuration

- 假设一个项目**都是由 Java 进行 config**，如果**个别地方需要 XML 进行配置**，需要**通过 `@Configuration` 注解的 Java 类引入**。
- 将上述 `SecSecurityConfig` 类**转换为 xml 配置**（原文 XML 代码块缺失）。

```java
@Configuration
@ImportResource({"classpath:web-security-config.xml"})   // 引入 XML
public class SecSecurityConfig { }
```

```xml
<!-- ⚠️ 原文代码块缺失，按语义补写 -->
<beans:beans xmlns="http://www.springframework.org/schema/security" ...>
    <http auto-config="true">
        <intercept-url pattern="/admin/**" access="hasRole('ADMIN')" />
        <form-login />
    </http>
    <authentication-manager>
        <authentication-provider>
            <user-service>
                <user name="user" password="{noop}password" authorities="ROLE_USER" />
            </user-service>
        </authentication-provider>
    </authentication-manager>
</beans:beans>
```

### 6. The web.xml

- **在 spring 4 之前，需要 `web.xml` 里配置一个 filter**（原文 filter 配置代码块缺失）。

```xml
<!-- ⚠️ 原文代码块缺失，按语义补写 -->
<filter>
    <filter-name>springSecurityFilterChain</filter-name>
    <filter-class>org.springframework.web.filter.DelegatingFilterProxy</filter-class>
</filter>
<filter-mapping>
    <filter-name>springSecurityFilterChain</filter-name>
    <url-pattern>/*</url-pattern>
</filter-mapping>
```

> [!note] 关键结论
> `DelegatingFilterProxy` 的作用是**把 Servlet 容器的 Filter 生命周期桥接到 Spring 容器中的 Bean**（名为 `springSecurityFilterChain`）——典型的"**控制权反转交给 Spring**"套路。
> Spring Boot / Servlet 3.0+ 之后由 `SecurityFilterAutoConfiguration` 自动完成，无需手写。

### 7. The Login Form

访问地址：

```
http://localhost:8080/spring-security-mvc-login/login.html
```

（原文登录表单 HTML 代码块缺失）

### 8. Spring Security Basic Authentication

① **`httpBasic()` 用于定义 HTTP 基本验证。**

```java
// ⚠️ 原文代码块缺失，按语义补写
http.authorizeRequests().anyRequest().authenticated().and().httpBasic();
```

② **上面的代码和如下配置相同 —— `<http-basic/>` 用于启用 HTTP 基本验证。**

```xml
<http-basic/>
```

③ **尝试访问如下 url**（原文 URL 缺失）
**会得到 401。**

④ **之后对于 HTTP 基本验证，浏览器会弹出对话框，输入用户名和密码后就会通过。**
**假设访问 url 带有用户名和密码**（原文 URL 缺失）
**返回 200。**

⑤ **默认，`BasicAuthenticationEntryPoint` 会返回一个 401 html 页面对于验证不通过的情况，但是这个只适用于浏览器，不适用于 REST API，因为它更适合返回 JSON。此时，需要覆盖默认 `BasicAuthenticationEntryPoint`。**

> [!warning] 易错点：REST API 别返回 401 HTML 页
> 浏览器场景下 401 + 登录/错误页是合理的；但 REST 客户端（curl、前端 fetch）期望的是**结构化 JSON**（如 `{"code":401,"msg":"Unauthorized"}`）。
> 做法：**自定义 `BasicAuthenticationEntryPoint` 覆盖 `commence()`**，写回 JSON。

> [!note] HTTP Basic 的本质
> 凭据放在请求头：`Authorization: Basic base64(client_id:client_secret)`。
> **base64 不是加密** —— 所以 Basic 认证**必须走 HTTPS**，与 OAuth2 依赖 HTTPS 的道理一致。

### 8'. MVC View config

> [!info] 原文此处编号为第二个 `8`
> 语料原文出现两个标号 8，此处保留原样，标为 8'。原文**该节无任何正文**。

> [!info] 原文此处缺失
> `8. MVC View config` 下无内容，如实标注。

---

## 第四篇 Spring Boot Security Auto-Configuration

> [!tip] 本篇定位
> Boot 场景下的"**默认给了你什么**"以及"**什么时候必须把它关掉**"。

> [!warning] 原文缺此节：编号缺失
> 本篇原文从 `2. Default Security Setup` 起，**缺第 1 节**，如实标注。

### 2. Default Security Setup

- **Content negotiation（内容协商）用于决定是否是 basic 或者 form login 需要被使用。**
- **`SecurityAutoConfiguration` 需要的配置已经被默认包含。**
- **如果使用如下配置配置 `spring.security.user.password`，那么会有一个默认的密码在 console 中打印。**

> [!note] 关键结论
> Boot 的默认行为：`Accept: text/html` → **表单登录**；非 HTML（如 `application/json`）→ **HTTP Basic**。这就是"内容协商决定认证方式"。
> 默认用户名 **`user`**，密码随机生成并**打印在启动日志**里；显式配置 `spring.security.user.password` 后则用该值。

### 3. Disabling the Auto-Configuration

- 为了**不使用默认配置而是自定义配置**，需要在 **`@SpringBootApplication` 中排除 `SecurityAutoConfiguration` 配置类**。
- 之后在 **`application.properties`** 中**添加自己的配置类**。

```java
// ⚠️ 原文代码块缺失，按语义补写
@SpringBootApplication(exclude = { SecurityAutoConfiguration.class })
public class App { }
```

```properties
# ⚠️ 原文代码块缺失，按语义补写
spring.security.user.name=admin
spring.security.user.password=secret
```

### 3.1. Disabling vs. Surpassing Security Auto-Configuration

**两种情况下需要禁用 security 自动配置**：

1. **集成一个客户自定义的 security provider**
2. **迁移一个老的 Spring 项目带有 spring security 的配置**

> [!note] 核心考点：Disabling vs Surpassing
> - **Surpassing（覆盖）**：**不排除**自动配置，你只需**自己写一个 `SecurityFilterChain` Bean** —— Boot 检测到你的 Bean 就退让。**这是大多数场景的推荐做法。**
> - **Disabling（禁用）**：**排除 `SecurityAutoConfiguration`**，Boot 完全不介入。仅在上面**两种场景**（自定义 provider / 迁移遗留 `WebSecurityConfigurerAdapter` 配置）才有必要。
> 无脑 `exclude` 会带来副作用：**失去 Boot 的默认静态资源放行、CSRF、两端 Content Negotiation 等便利配置**。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. OAuth 全称是什么？它解决的根本问题是什么？
> 2. 具有同样认证功能的兄弟协议叫什么？OAuth 与它在"认证 vs 授权"上的分工？
> 3. 网盘案例中"方法二（交密码）"的三个致命问题？
> 4. 一个 OAuth 令牌约束哪**三个维度**？
> 5. OAuth 的三大特点？
> 6. OAuth 核心工作流的五个步骤？
> 7. OAuth 1.0 的**四步流程**分别是什么？
> 8. OAuth 1.0 的**四个缺陷**分别是什么？
> 9. OAuth 2.0 **不是** 1.0 的兼容升级，安全性依赖什么？
> 10. 为什么 1.0 的"永久有效 token"会破坏网站架构？2.0 怎么解决？
> 11. 四种授权模式的名称与 `grant_type/response_type` 取值分别是什么？
> 12. 哪种模式**不返回 refresh token**？（两种：简化模式、客户端模式）
> 13. 授权码模式为什么最安全？AccessToken 为什么不经浏览器？
> 14. 授权码与简化模式在请求 URL 上的**唯一区别**是什么？
> 15. 简化模式的 token 为什么放在 URL fragment 而不是 query？
> 16. 密码模式的红线是什么？能用在哪？
> 17. 客户端模式代表谁？为什么不需要 refresh token？
> 18. 授权码模式实操中，**哪一步必须浏览器、哪一步可以 curl**？为什么？
> 19. Spring 中 `@EnableAuthorizationServer` 的三个 `configure` 方法各管什么？
> 20. `JdbcTokenStore` 需要哪些表？分别存什么？
> 21. 资源服务器校验 token 有哪几种策略？各自的优缺点？
> 22. `@PreAuthorize` 要生效必须先加什么注解？忘了会怎样？
> 23. `authorizeRequests()` 的规则顺序原则是什么？
> 24. `anonymous()` 与 `permitAll()` 的区别？
> 25. Spring 5 之后不配 `PasswordEncoder` 会怎样？
> 26. 非 Boot 项目怎么把 Spring Security 接进 Servlet 容器？filter 类名叫什么？
> 27. HTTP Basic 默认的 401 返回是什么形式？REST API 该怎么改？
> 28. Boot 如何用内容协商决定是 basic 还是 form login？默认用户名是什么？
> 29. Disabling 与 Surpassing 自动配置的区别？什么时候才需要 exclude？
> 30. 原文编号缺了哪些节？（10、11；第二篇 1 与 3.1；第三篇 1、2；第四篇 1）

## 相关笔记

- [[OAuth 2]]
- **AccessToken**
- **RefreshToken**
- **Spring Security**
- **授权服务器**
- **资源服务器**
- **授权码模式**
- **简化模式**
- **密码模式**
- **客户端模式**
- **JdbcTokenStore**
- **RemoteTokenServices**
- **PreAuthorize**
- **PasswordEncoder**
- **DelegatingFilterProxy**
- **HTTP Basic** 
- **OpenID**
- **HTTPS**
- **安全**

