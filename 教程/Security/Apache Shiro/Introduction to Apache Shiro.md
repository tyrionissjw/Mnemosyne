---
title: "Introduction to Apache Shiro"
source: "f595d2dbb9677177.txt"
author: ""
tags:
  - Java/安全框架
  - 认证与授权
  - Spring Boot
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 1778
---

# Introduction to Apache Shiro

> [!abstract] 全文主线
> 一篇 **Apache Shiro** 入门教程，主线是**"能力清单 → 起一个最小环境 → 认证 → 授权 → 换真实数据源 → 登出 → 会话 → Spring Boot 集成"**：
> **四大能力（认证 / 授权 / 加密 / 会话管理）→ `shiro.ini` + `SecurityManager` → Authentication → Authorization → Realm 配置（JDBC/自定义）→ Logging Out → Session Management → Shiro for Spring Boot**。
> 一句话定位：Shiro 提供 **认证（authentication）、**授权**（authorization）、**加密**（cryptography）、**会话管理**（session management）** 四件事。

> [!warning] 语料说明
> 语料为纯文本大纲，**所有代码块（`shiro.ini`、`pom.xml`、Java 认证代码、Spring 配置）在抽取中丢失**。
> 凡为便于复习补出的坐标 / 代码 / API，统一置于 `> [!note] 补充` 块中，不与原文混淆。

> [!warning] 原文编号异常（原样保留）
> 第 9.2 节里**连续出现两个编号 ③**（原文有两个 ③，无 ④），此处**原样保留并在正文中指明**，不做重排。

> [!tip] 复习建议
> Shiro 的四个核心概念必须一口清：**`SecurityManager`（总控）→ `SecurityUtils`（全局入口）→ `Subject`（当前"用户"）→ `Realm`（数据 DAO）**。
> 数据流要记住：**应用代码只碰 `Subject`；`Subject` 背后是 `SecurityManager`；真正的用户/角色/权限数据由 `Realm` 提供。**

## 目录概览

| 编号 | 小节 | 关键词 |
|---|---|---|
| 1 | 概述 | 认证、授权、加密、session 管理 |
| 2 | Dependency | 依赖 |
| 3 | Configuring Security Manager | `shiro.ini`、`[users]`、`[roles]`、`IniRealm` |
| 4 | Authentication | `Subject`、`isAuthenticated()`、`login()` |
| 5 | Authorization | 角色校验、权限校验 |
| 6 | Realm Configuration | 继承 `Realm` / `JdbcRealm`、`doGetAuthenticationInfo()`、`doGetAuthorizationInfo()` |
| 7 | Logging Out | `logout()` |
| 8 | Session Management | Web 环境下即 `HttpSession` |
| 9.1 | Dependencies（Spring） | `shiro-spring-boot-web-starter` |
| 9.2 | Configuration（Spring） | `ShiroFilterChainDefinition`、默认 `IniRealm`、yml/properties 覆盖 |
| 9.3 | Authentication and Authorization（Spring） | `ShiroSpringController`、`/index`、`/login`、`/logout`、`/secure` |

---

## 1. 概述

- Shiro **提供四件事**：**认证、授权、加密、session 管理**。

> [!note] 核心考点：四大能力（必背）
> | 能力 | 英文 | 解决的问题 |
> |---|---|---|
> | **认证** | Authentication | **你是谁？**（登录） |
> | **授权** | Authorization | **你能干什么？**（角色/权限校验） |
> | **加密** | Cryptography | 密码散列/加解密，避免明文存储 |
> | **会话管理** | Session Management | 跨请求的会话状态（见第 8 节） |
>
> 与 **Spring Security** 相比，Shiro 的定位是 **"更简单、更独立"**：不依赖 Spring、不依赖 Web 容器，一个 `main()` 里也能跑起来（这正是第 3-7 节能在纯 Java 环境下演示的原因）。

## 2. Dependency

> [!warning] 原文此处缺失
> 只有标题，**坐标丢失**，不做伪造。

> [!note] 补充：核心坐标（复习用）
> ```xml
> <dependency>
>     <groupId>org.apache.shiro</groupId>
>     <artifactId>shiro-core</artifactId>
>     <version>1.13.0</version>
> </dependency>
> ```
> Web/Spring 场景另需第 9.1 节的 **`shiro-spring-boot-web-starter`**（见后文）。

## 3. Configuring Security Manager

原文要点：

1. **需要配置 `shiro.ini`**。
2. **`[users]` 定义了被 `SecurityManager` 识别的 user credential，格式是 `principal (username) = password, role1, role2, …, role`**。
3. **`[roles]` 定义了它们关联的权限**；**`*` 表示该角色有所有权限**；**`Articles:*` 表示所有和 articles 相关的权限**。
4. **`SecurityManager` 用于配置 `SecurityUtils` 类**；**`SecurityUtils` 可获取 `Subject`，`Subject` 代表当前用户**；**当前用户可与系统交互并执行认证和授权的操作**。
5. **`IniRealm` 用于从 `shiro.ini` 加载用户和角色定义**。

> [!note] 核心考点一：`shiro.ini` 两段语法（必背）
> ```ini
> [users]                            # 用户名 = 密码, 角色1, 角色2, ...
> admin = secret, admin
> editor = 12345, editor
>
> [roles]                            # 角色 = 权限1, 权限2, ...
> admin  = *                         # * = 拥有所有权限
> editor = Articles:*                # Articles:* = Articles 相关的全部操作
> ```
> **权限字符串的通配符解读**：`资源:操作`，因此：
> | 写法 | 含义 |
> |---|---|
> | `*` | **所有权限**（超级角色） |
> | `Articles:*` | **`Articles` 资源的全部操作**（增删改查都允许） |
> | `Articles:read` | 只允许读（粒度最细） |
>
> **注意：这里是" resources 级别 + 通配符"，不是 URL 级别过滤。** 这是 Shiro 授权灵活的地方。

> [!note] 核心考点二：四件套的对象关系
> ```
> shiro.ini ──IniRealm(加载)──> SecurityManager ──配置到──> SecurityUtils
>                                                            │
>                                         SecurityUtils.getSubject() ──> Subject（当前用户）
> ```
> - **`IniRealm`**：从 ini 读取用户/角色（**开发期玩具**，第 6 节会换成真实 Realm）；
> - **`SecurityManager`**：Shiro 的**总控/门面**，持有所有 Realm；
> - **`SecurityUtils`**：**全局静态入口**，用它把 `SecurityManager` 挂上去，之后到处都可取 `Subject`；
> - **`Subject`**：**当前与系统交互的实体**，一切认证/授权操作的发起者。

> [!note] 补充：最小可运行配置
> ```java
> IniRealm iniRealm = new IniRealm("classpath:shiro.ini");
> DefaultSecurityManager securityManager = new DefaultSecurityManager(iniRealm);
> SecurityUtils.setSecurityManager(securityManager);
> Subject currentUser = SecurityUtils.getSubject();
> ```

> [!warning] 易错点
> **`Subject` ≠ `User`**：`Subject` 是"当前主体"，可以是人、脚本、第三方服务（见第 4 节①）。在 Web 里它代表当前请求对应的用户，在命令行里就是"当前进程身份"。

## 4. Authentication

原文要点：

① **`Subject` 代表任何与系统交互的 entity（实体）**，它**可能是个用户、脚本或者客户端**。

② **执行认证**：
   - **首先通过 `Subject.isAuthenticated()` 判断（当前用户）没有认证**；
   - 然后进行登录（原代码块丢失）。

> [!note] 核心结论
> ```java
> Subject currentUser = SecurityUtils.getSubject();
> if (!currentUser.isAuthenticated()) {                 // ① 先判断是否已认证
>     UsernamePasswordToken token =
>             new UsernamePasswordToken("admin", "secret");  // ② 收集凭据
>     currentUser.login(token);                         // ③ 执行认证（失败会抛异常）
> }
> ```
> 认证失败的典型异常（复习用）：
> | 异常 | 原因 |
> |---|---|
> | `UnknownAccountException` | 用户名不存在 |
> | `IncorrectCredentialsException` | 密码错误 |
> | `LockedAccountException` | 账号被锁 |
> | `AuthenticationException` | 以上异常的父类，兜底捕获 |

> [!warning] 易错点
> 认证失败是**靠异常表达**，不是返回 `false`；把 `login()` 包在 try-catch 里是必须的，否则未捕获异常直接冒泡。另外**登录成功≠有权限**（那是第 5 节的事）。

## 5. Authorization

原文两个动作：

1. **判断当前 entity 是否分配该角色**。
2. **判断当前用户是否分配该权限**。

> [!note] 核心考点：两类校验 API（必背）
> | 语义 | API | 返回 / 抛异常 |
> |---|---|---|
> | **角色判断**（是否分配该角色） | `subject.hasRole("admin")` / `hasAllRoles(list)` | boolean；抛出版本为 `checkRole(...)`（失败抛 `UnauthorizedException`） |
> | **权限判断**（是否分配该权限） | `subject.isPermitted("Articles:read")` / `isPermittedAll(...)` | boolean；抛出版本为 `checkPermission(...)` |
>
> ```java
> if (currentUser.hasRole("admin")) { ... }
> if (currentUser.isPermitted("Articles:create")) { ... }
> ```
> **选型建议**：日常推荐判定粒度到**权限**（`isPermitted`），**角色只用于粗粒度分组**；把权限硬编码成角色会让系统很难扩展。

> [!note] 补充：`hasRole` 与 `checkRole` 的取舍
> - **`has*` / `isPermitted*`（返回 boolean）**：适合在 UI 层控制"按钮要不要显示"。
> - **`check*`（失败抛异常）**：适合在业务/控制层做拦截，配合全局异常处理返回 403。

## 6. Realm Configuration

原文要点（六步）：

① **在真实环境下，用户 credentials 是存储在数据库**；**`Realm` 是一个 DAO，指定用户 credentials 的存储**。

② **为了创建一个 Realm，可继承 `Realm` 接口或者 `JdbcRealm` 类**。

③ **模拟数据库中数据**（示例数据，代码丢失）。

④ **覆盖重写 `doGetAuthenticationInfo()`**：
   - **将 `AuthenticationToken` 转型为 `UsernamePasswordToken`，然后从中获取 username**；
   - **如果没有 record 发现，抛出异常**；
   - **否则使用 credential 和 username 创建 `SimpleAuthenticationInfo` 并返回**（原文写作 `SimpleAuthenticatioInfo`，疑为笔误）。

⑤ **同样需要覆盖 `doGetAuthorizationInfo()`、`getRoleNamesForUser()`、`getPermissions()`**。

⑥ **将使用的 `DefaultRealm` 替换为该自定义 Realm**。

> [!note] 核心考点：`Realm` = 安全领域的 DAO
> Shiro 把**"去哪查用户/角色/权限"**抽象成 `Realm`，业务代码一概不关心数据来源。换数据源 = 换 Realm，**不动一行登录代码**。
>
> | 实现 | 数据来源 | 适用 |
> |---|---|---|
> | **`IniRealm`** | `shiro.ini` | 演示/测试（第 3 节） |
> | **`JdbcRealm`** | 关系型数据库（有约定的表/查询） | 简单场景、快速落地 |
> | **自定义 Realm** | 任意（DB、LDAP、Redis、远程服务…） | **生产最常见** |

> [!note] 补充：自定义 Realm 骨架
> ```java
> public class MyRealm extends AuthorizingRealm {
>     // ④ 认证：告诉我这个账号的凭据是什么
>     @Override
>     protected AuthenticationInfo doGetAuthenticationInfo(AuthenticationToken token) {
>         UsernamePasswordToken upt = (UsernamePasswordToken) token;  // 转型
>         String username = upt.getUsername();                        // 取 username
>         String password = queryPasswordFromDB(username);            // 查库
>         if (password == null) {
>             throw new UnknownAccountException(username);            // 没记录 → 抛异常
>         }
>         return new SimpleAuthenticationInfo(username, password, getName());
>     }
>     // ⑤ 授权：告诉我这个主体有哪些角色/权限
>     @Override
>     protected AuthorizationInfo doGetAuthorizationInfo(PrincipalCollection principals) {
>         String username = (String) principals.getPrimaryPrincipal();
>         SimpleAuthorizationInfo info = new SimpleAuthorizationInfo();
>         info.setRoles(getRoleNamesForUser(username));               // 角色集合
>         info.setStringPermissions(getPermissions(username));        // 权限集合
>         return info;
>     }
>     private Set<String> getRoleNamesForUser(String username) { ... }
>     private Set<String> getPermissions(String username) { ... }
> }
> ```
> ⑥ 替换默认：`securityManager.setRealm(new MyRealm());`（用它取代原来的 `IniRealm`/`DefaultRealm`）。

> [!warning] 原文笔误标注
> ④ 中原文写作 **`SimpleAuthenticatioInfo`**（缺一个 n），正确类名应为 **`SimpleAuthenticationInfo`**。保留原文写法不改动。

> [!warning] 易错点
> - 忘记在自定义 Realm 里**同时实现认证与授权两个方法**：只实现认证，会导致所有 `hasRole/isPermitted` 恒为 false（**不报错，只是"没权限"**）。
> - `getRoleNamesForUser()` / `getPermissions()` 是**自定义辅助方法**，不是父类方法——它们的名字可自取，关键是最终塞进 `AuthorizationInfo`。

## 7. Logging Out

- **在校验完用户后，需要实现登出功能**（原代码块丢失）。

> [!note] 补充
> ```java
> currentUser.logout();     // 清理会话、清除身份信息
> ```
> 登出后 `isAuthenticated()` 变回 `false`，`getPrincipal()` 为 null。**别只清自己塞进 Session 的字段而忘了调 `logout()`**——那样 Shiro 的 RememberMe/权限缓存仍在。

## 8. Session Management

- **如果在 web 环境中使用，这里的 Session 默认就是 `HttpSession`**。

> [!note] 核心结论
> Shiro 提供**自己的 `Session` 抽象**（`subject.getSession()`），好处是：
> - **非 Web 环境（命令行、定时任务）也能有会话**——这是 Shiro 会话与企业级 Web 容器会话最大区别；
> - 但在 **Web 环境下它会包装/复用底层的 `HttpSession`**（原文所说"默认就是 HttpSession"），因此行为与容器一致。

> [!note] 补充：常用操作
> ```java
> Session session = currentUser.getSession();   // 拿（或创建）会话
> session.setAttribute("key", value);
> session.setTimeout(1800000L);                 // 单位毫秒
> ```

## 9. Shiro for a Web Application with Spring

> [!tip] 本节定位
> 把前面手工搭的 Shiro 搬到 **[[Spring Boot]]** 里：**加 starter → 配 filter 链与 Realm → 写 Controller 串起来认证/授权**。

### 9.1 Dependencies

- 依赖（原代码块丢失），但正文在 9.2 明确了 starter 名：**`shiro-spring-boot-web-starter`**（见下方补充）。

> [!note] 补充：坐标
> ```xml
> <dependency>
>     <groupId>org.apache.shiro</groupId>
>     <artifactId>shiro-spring-boot-web-starter</artifactId>
>     <version>1.13.0</version>
> </dependency>
> ```

### 9.2 Configuration

① **将 `shiro-spring-boot-web-starter` 加入到 pom 中，会默认配置一些 shiro 的功能，如 `SecurityManager`**；**但是仍然需要配置 `Realm` 和 Shiro security 过滤器**。

② **在 Spring Boot Application 的 main 类中加入如下代码**（代码块丢失）：
   - **如果不定义 `ShiroFilterChainDefinition` bean，那么 shiro 会过滤所有的路径，并且将 login URL 设置为 `login.jsp`**；
   - **如果不设置 Realm bean，那么会使用 `IniRealm` 作为默认实现，它会去找 `src/main/resources` 或 `src/main/resources/META-INF` 下的 `shiro.ini` 文件**。

③（**第一个 ③**）**下面的配置是所有 `/secure` 路径会被 `authc` filter 过滤，所有的请求会需要一个认证（`anon`）**（代码块丢失）。

③（**第二个 ③，原文编号重复**）**可以在 `application.properties` 中覆盖一些默认配置**。

> [!note] 核心考点：starter 的自动配置 vs 你必须配的东西
> | 项 | starter 是否已配 | 说明 |
> |---|---|---|
> | `SecurityManager` | ✅ **自动配好** | 加 starter 就有 |
> | **`Realm`** | ❌ **必须自己配** | 不配则退化为 **`IniRealm`**，去 `src/main/resources` 或 `.../META-INF` 找 **`shiro.ini`** |
> | **`ShiroFilterChainDefinition`** | ❌ **必须自己配** | 不配则**过滤所有路径**，且 **login URL 为 `login.jsp`** |
>
> ⇒ **结论**：这两个 bean 缺一不可，缺了要么"走默认 ini"（危险），要么"全部路径都被拦"。

> [!note] 补充：两个 bean 的写法
> ```java
> @Bean
> public Realm myRealm() { return new MyRealm(); }        // ① 配 Realm（否则用 IniRealm）
>
> @Bean
> public ShiroFilterChainDefinition shiroFilterChainDefinition() {
>     DefaultShiroFilterChainDefinition chain = new DefaultShiroFilterChainDefinition();
>     chain.addPathDefinition("/secure/**", "authc");     // 需要认证才能访问
>     chain.addPathDefinition("/login",     "anon");      // 匿名可访问（否则登录页也被拦）
>     chain.addPathDefinition("/logout",    "logout");
>     chain.addPathDefinition("/**",        "anon");
>     return chain;
> }
> ```
> 常用过滤器名（复习用）：
> | 过滤器 | 含义 |
> |---|---|
> | **`anon`** | 匿名可访问（不需要认证） |
> | **`authc`** | 必须**已认证**（未登录会跳登录页） |
> | `logout` | 登出处理 |
> | `roles[...]` / `perms[...]` | 需要指定角色/权限 |
> | `user` | 已认证或 RememberMe 均可 |

> [!warning] 易错点（最高频）
> **把 `/login` 忘记配成 `anon`**：用户访问登录页 → 被 `authc` 拦截 → 跳登录页 → 又被拦截……**无限重定向直到浏览器报"重定向次数过多"**。

> [!note] 补充：`application.properties` 可覆盖的默认项
> ```properties
> shiro.loginUrl = /login            # 覆盖默认的 login.jsp
> shiro.successUrl = /index
> shiro.unauthorizedUrl = /403
> shiro.web.enabled = true
> ```

### 9.3 Authentication and Authorization

原文要点：

1. **创建一个 `ShiroSpringController`**，它有以下路径映射：**`/index`、`/login`、`/logout` 和 `/secure`**。
2. 对于 **`/login` 路径映射**，有 **`login()` 方法，实现用户认证**。
3. 对于 **`/secure` 路径映射**，有 **`secure()` 方法**，**通过 `SecurityUtils.getSubject()` 获取当前用户**；**将当前用户的角色和权限拼接为字符串，传递回 secure 页面**。

> [!note] 核心结论：四个端点的分工
> | 端点 | 职责 | 是否需认证 |
> |---|---|---|
> | **`/index`** | 首页 | 否（`anon`） |
> | **`/login`** | 接收用户名密码，`Subject.login(token)` 认证 | **否**（必须 anon） |
> | **`/logout`** | `Subject.logout()` | — |
> | **`/secure`** | 受保护资源：取当前 Subject，把**角色 + 权限**拼成字符串回显 | **是**（`authc`） |
>
> ```java
> @GetMapping("/secure")
> public String secure(Model model) {
>     Subject subject = SecurityUtils.getSubject();      // 获取当前用户
>     StringBuilder sb = new StringBuilder();
>     // 角色与权限拼成字符串返回给页面
>     model.addAttribute("info", sb.toString());
>     return "secure";
> }
> ```
> 这印证了一个贯穿全文的约定：**业务代码永远通过 `SecurityUtils.getSubject()` 拿到当前用户**，不需要穿透到 request/session。

---

## 复习检查清单

> [!question] 自测（合上文档能答出来才算过关）
> 1. Shiro 提供的四大能力分别是什么？
> 2. `shiro.ini` 里 `[users]` 行的格式是什么？
> 3. `[roles]` 中 `*` 表示什么？`Articles:*` 表示什么？
> 4. `IniRealm` 的作用是什么？
> 5. `SecurityManager` / `SecurityUtils` / `Subject` / `Realm` 四者的关系？
> 6. `Subject` 只能代表人吗？还可以是什么？
> 7. 认证前通常先调用哪个方法判断状态？执行认证用哪个方法？
> 8. 判断角色用什么方法？判断权限用什么方法？
> 9. boolean 版本和 `check*` 版本的区别是什么？
> 10. 为什么说 Realm 是一个 DAO？
> 11. 创建自定义 Realm 可以继承哪两者？
> 12. `doGetAuthenticationInfo()` 里做了什么？查不到记录怎么办？返回什么？
> 13. 授权侧需要覆盖哪些方法？
> 14. 如何把自定义 Realm 用起来？
> 15. 登出调用什么方法？
> 16. Web 环境下 Shiro 的 Session 是什么？非 Web 环境呢？
> 17. 加入 `shiro-spring-boot-web-starter` 后，哪些是自动配好的？哪些必须自己配？
> 18. 不配 `ShiroFilterChainDefinition` 会发生什么？（过滤所有路径 + login URL = `login.jsp`）
> 19. 不配 Realm bean 会退化为哪个实现？它去哪里找配置文件？
> 20. 示例 Controller 有哪四个路径？`/secure` 做了什么？

## 相关笔记

- **Apache Shiro**
- **认证**
- **授权**
- **会话管理**
- [[Spring Boot]]
- **Spring Security**
- **权限模型**
- **过滤器链**
- **Realm**
- **DAO**
- [[Java]]
