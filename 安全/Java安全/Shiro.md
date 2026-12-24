---
title: Shiro
source: "798b0e9ec735e134.txt"
author: ""
tags:
  - 安全
  - Java安全
  - Apache Shiro
  - 身份认证
  - 访问控制
  - 复习笔记
date: 2026-09-25
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 14687
---

# Shiro

> [!abstract] 全文主线
> **Apache Shiro** 把应用安全归纳为四条主线：`Subject` 提交身份与操作请求，`SecurityManager` 统一调度，`Realm` 提供账户、角色和权限数据，认证器与授权器完成判断；外围再由 **SessionManager**、**CacheManager** 与密码模块承担会话、缓存和密码学能力。
> 复习顺序应是：**架构 → 身份认证 → RBAC 与通配符权限 → INI 装配 → 编码/散列/加密 → 自定义 Realm 及认证对象**。

> [!warning] 语料完整性
> 抽取文本保留了完整标题层级与主要结论，但多个“配置”“测试用例”“调用”小节只有标题，没有原始代码块或配置正文。以下均明确标成“原文未提供”，不补写未经语料验证的代码。

## 第一部分 核心架构与身份认证

### 第一章 Shiro 简介

> [!tip] 本章定位
> 先记住三角关系：应用只面向 `Subject`；`Subject` 把请求交给 `SecurityManager`；`SecurityManager` 再向一个或多个 `Realm` 取安全数据。

#### 1.1 基本功能点

| 能力 | 具体职责 |
|---|---|
| **Authentication** | 身份认证/登录，验证当前主体是否拥有其声称的身份 |
| **Authorization** | 授权/权限验证，判断已认证主体能否执行操作、是否拥有角色或资源权限 |
| Session Manager | 管理登录后的会话；既支持 Java SE，也支持 Web 等环境 |
| Cryptography | 加密与散列，避免密码以明文形式存入数据库 |
| Web Support | 简化与 Web 环境的集成 |
| Caching | 缓存用户、角色与权限，避免每次授权都查询数据源 |
| Concurrency | 在多线程应用中传播当前线程的身份与权限上下文 |
| Testing | 提供安全相关测试支持 |
| Run As | 在获得许可时，以另一用户身份访问 |
| Remember Me | 记住用户，使其再次访问时不必重新登录 |

> [!note] 责任边界
> Shiro **不维护用户和权限数据**。应用必须自行设计存储，并通过 `Realm` 接口把数据注入 Shiro；框架只编排认证、授权、会话和密码处理。

> [!warning] 易混概念
> `Remember Me` 表示记住身份，不等同于一次新的、完整的身份认证；语料只列出功能，没有给出其安全边界与配置细节。

#### 1.2 Shiro 完成工作

| 组件 | 定位 | 调用关系 |
|---|---|---|
| `Subject` | 当前“用户”的抽象；人、爬虫、机器人等任何与应用交互的实体都可以是 Subject | 是门面，所有操作委托给 `SecurityManager` |
| `SecurityManager` | Shiro 核心，管理全部 Subject 与安全操作 | 调度认证、授权、会话、缓存等组件，类似 Spring MVC 的 `DispatcherServlet` |
| `Realm` | 安全实体数据源，可理解为安全领域的 `DataSource` | 向 SecurityManager 提供用户、角色和权限，用于比对身份与判断访问权 |

> [!note] 一句话记忆
> `Subject` 是调用入口，`SecurityManager` 是实际执行者，`Realm` 是数据入口。

#### 1.3 最简单的一个 Shiro 应用

1. 应用通过 `Subject` 发起认证和授权。
2. `Subject` 把操作委托给 `SecurityManager`。
3. 应用向 `SecurityManager` 注入 `Realm`。
4. `SecurityManager` 从 `Realm` 获取合法用户及其权限后完成判断。

> [!warning] 易错点
> 不要期待 Shiro 自动生成用户表、角色表或维护“用户—角色—权限”关系；这些都由应用负责，Shiro 只消费 `Realm` 返回的数据。

#### 1.4 Shiro 的架构

| 组件 | 关键机制 | 可扩展点/实现方向 |
|---|---|---|
| `Subject` | 表示任何与应用交互的主体 | 统一由 SecurityManager 管理 |
| `SecurityManager` | 安全前端控制器；控制认证、授权、会话和缓存 | 整个应用通常只需一个实例 |
| `Authenticator` | 真正执行主体认证 | 可替换实现，并通过 `AuthenticationStrategy` 决定多 Realm 何时算成功 |
| `Authorizer` | 访问控制器，判断主体可执行哪些操作 | 多 Realm 时由 `ModularRealmAuthorizer` 协调 |
| `Realm` | 获取安全实体；可有 1 个或多个 | 可接 JDBC、LDAP、内存或自定义数据源 |
| `SessionManager` | 管理 Shiro Session 生命周期 | 可跨 Java SE、Web、EJB；可自定义分布式会话 |
| `SessionDAO` | 对 Session 执行 CRUD | 可写入数据库或 Memcached，也可结合 Cache 提速 |
| `CacheManager` | 管理用户、角色、权限等低频变更数据的缓存 | 减少安全数据源访问 |
| Cryptography | 提供常见加密/解密与散列组件 | 用于密码和敏感数据保护 |

> [!note] 分布式会话思路
> 当 Web 服务器与 EJB 服务器需要共享会话时，可实现自定义 `SessionDAO`，把 Session 存入 Memcached 等集中式存储。抽象的价值是业务代码不再依赖 Servlet Session。

> [!warning] 原文用词
> 语料中出现 `Authrizer`，结合上下文应指 Shiro 的 `Authorizer`；笔记统一使用 API 正式拼写，保留此提示避免检索时误判。

### 第二章 身份验证

> [!abstract] 本章主线
> 主体提交 `principals`（身份）与 `credentials`（凭证）形成 Token；`Subject.login(token)` 经 SecurityManager、Authenticator、AuthenticationStrategy 依次调度 Realm，最终返回 `AuthenticationInfo` 或抛出 `AuthenticationException`。

| 概念 | 定义 | 示例/约束 |
|---|---|---|
| `principals` | 主体的标识属性 | 用户名、邮箱、手机号等；一个主体可有多个，但只有一个 Primary Principal |
| `credentials` | 只有主体掌握的安全证明 | 密码、数字证书等 |
| 常见组合 | 用户名 + 密码 | 身份用于定位账户，凭证用于证明控制权 |

#### 2.1 环境准备

> [!info] 原文缺失
> 本小节在抽取语料中只有标题，没有依赖、目录结构或配置内容，无法据此还原环境准备步骤。

#### 2.2 登录/退出

认证测试的关键步骤：

1. 获取 `SecurityManager`，通过 `SecurityUtils.setSecurityManager(...)` 进行一次全局绑定。
2. 通过 `SecurityUtils.getSubject()` 获取自动绑定到当前线程的 Subject。
3. 构造包含身份与凭证的 Token，并调用登录。
4. Web 请求结束时解除线程绑定，避免线程复用导致安全上下文泄漏。
5. 登录失败时捕获 `AuthenticationException` 或更具体的子类。

| 异常 | 含义 |
|---|---|
| `DisabledAccountException` | 账号被禁用 |
| `LockedAccountException` | 账号被锁定 |
| `UnknownAccountException` | 账号不存在/错误 |
| `ExcessiveAttemptsException` | 登录失败次数过多 |
| `IncorrectCredentialsException` | 凭证错误 |
| `ExpiredCredentialsException` | 凭证已过期 |

> [!warning] 易错点
> `SecurityManager` 必须先绑定，之后才能经 `SecurityUtils` 获取 Subject；在线程池/Web 环境中还必须正确解绑当前线程。

#### 2.3 身份认证流程

```text
Subject.login(token)
  → SecurityManager
    → Authenticator
      → AuthenticationStrategy（多 Realm 时）
        → Realm.getAuthenticationInfo(token)
          → 返回认证信息，或以异常表示失败
```

1. 调用 `Subject.login(token)`；调用前必须完成 `SecurityUtils.setSecurityManager(...)`。
2. SecurityManager 委托 `Authenticator` 执行认证逻辑。
3. Authenticator 是 Shiro API 的核心认证入口，可替换为自定义实现。
4. 多 Realm 场景下，默认 `ModularRealmAuthenticator` 调用 `AuthenticationStrategy` 汇总各 Realm 的结果。
5. Authenticator 把 Token 交给 Realm；Realm 不返回认证信息或抛出异常即表示认证失败。

> [!question] 自测
> `Subject.login()` 为什么不是认证逻辑的真正实现点？多 Realm 的“成功”由哪个策略对象定义？

#### 2.4 Realm

`Realm` 同时承担两类数据供给：

- **认证**：按身份查找账户与凭证，判断主体身份是否合法。
- **授权**：按身份查找角色与权限，判断主体是否能执行操作。

##### 2.4.1 单 Realm 配置

- INI 文件中声明自定义 Realm（原文文件名：`shiro-realm.ini`）。
- 通过 `$name` 引用已声明的 Realm 对象。

> [!info] 原文缺失
> 抽取文本没有保留 `shiro-realm.ini` 的具体键值，不能还原原配置。

##### 2.4.2 多 Realm 配置

- 原文配置文件名：`shiro-multi-realm.ini`。
- 显式设置 `securityManager.realms=$myRealm1,$myRealm2` 时，按列出的顺序认证。
- 不设置 `securityManager.realms` 时，SecurityManager 按 Realm 的声明顺序自动发现并使用。
- 一旦显式列出 Realm，未列出的 Realm 会被忽略；例如仅指定 `$myRealm1`，`myRealm2` 不会自动加入。

> [!warning] 易错点
> “声明了 Realm”不等于“显式配置后仍会自动加入”。设置 `securityManager.realms` 后，清单就是白名单。

##### 2.4.3 Shiro 默认提供的 Realm

| Realm | 数据表达 |
|---|---|
| `IniRealm` | `[users]` 指定用户名、密码、角色；`[roles]` 指定角色与权限 |
| `PropertiesRealm` | `user.username=password,role1,role2`；`role.role1=permission1,permission2` |
| `JdbcRealm` | 通过 SQL 查询账户、角色和权限 |
| `AuthorizingRealm` | 自定义 Realm 常用父类，同时支持认证和授权 |

#### 2.5 Authenticator 及 AuthenticationStrategy

- `Authenticator` 验证用户账号：成功返回含身份与凭证的 `AuthenticationInfo`，失败抛出 `AuthenticationException`。
- `SecurityManager` 接口继承 `Authenticator`。
- `ModularRealmAuthenticator` 把认证委托给多个 Realm，并用 `AuthenticationStrategy` 汇总结果。

| 策略 | 成功条件 | 返回内容 |
|---|---|---|
| `FirstSuccessfulStrategy` | 任一 Realm 成功 | 只返回第一个成功 Realm 的认证信息，忽略其余结果 |
| `AtLeastOneSuccessfulStrategy` | 至少一个 Realm 成功 | 返回所有成功 Realm 的认证信息 |
| `AllSuccessfulStrategy` | 所有 Realm 都成功 | 合并所有成功信息；任一失败则整体失败 |

默认策略是 `AtLeastOneSuccessfulStrategy`。

> [!note] 自定义策略
> `AuthenticationStrategy` 实例无状态，每轮所需认证信息都通过接口参数传递。自定义实现通常继承 `org.apache.shiro.authc.pam.AbstractAuthenticationStrategy`，可实现结果合并或“只取第一个成功结果”等规则。

> [!info] 原文缺失
> “AllSuccessfulStrategy 示例”和策略 API 的代码未出现在抽取文本中，只能保留其行为结论。

## 第二部分 授权与权限表达

### 第三章 授权

> [!abstract] 本章主线
> Shiro 支持基于 **RBAC** 的角色判断，也支持资源级权限字符串。推荐把访问控制从“代码里硬编码角色”下沉为 `资源:操作:实例` 权限，再由 Realm 返回角色和权限集合。

#### 3.1 授权方式

##### 3.1.1 编程式：通过写 if/else 授权代码块完成

- 代码主动调用 `hasRole*`、`isPermitted*` 或对应 `check*` 方法。
- 优点是路径直接；缺点是授权规则散落在业务 `if/else` 中，角色变化时需修改多处代码。

> [!info] 原文缺失
> 本标题下没有保留具体 Java 代码。

##### 3.1.2 注解式：通过在执行的 Java 方法上放置相应的注解完成

- 在方法入口声明所需角色/权限，由 Shiro 拦截并判断。
- 抽取语料未保留注解名称、参数与示例，不能补写具体声明。

##### 3.1.3 JSP/GSP 标签：在 JSP/GSP 页面通过相应的标签完成

- 页面按 Subject 的角色或权限决定内容是否渲染。
- 这属于视图层显示控制；抽取语料未给出标签代码。

> [!warning] 安全边界
> 页面不显示按钮不代表服务端已授权。语料未展开该点，但从授权流程可知，真正的访问控制仍应在服务端调用 Authorizer 完成。

#### 3.2 授权

##### 3.2.1 基于角色的访问控制（隐式角色）

1. 在 `shiro-role.ini` 中配置用户拥有的角色。
2. Realm 必须返回用户角色；Shiro 不维护用户—角色关系。
3. `hasRole` / `hasAllRoles` 返回布尔值。
4. Shiro 没有提供 `hasAnyRole` 这种“命中任一角色”的接口。
5. `checkRole` / `checkRoles` 与 `hasRole` / `hasAllRoles` 的差别：判断失败时抛出 `UnauthorizedException`，而不是返回 `false`。

> [!warning] 隐式角色的维护成本
> 业务代码若到处判断具体角色，角色调整时必须逐处删除或修改判断。这是粗粒度、强耦合访问控制的典型问题。

##### 3.2.2 基于资源的访问控制（显示角色）

1. 在 `shiro-permission.ini` 配置用户角色和“角色—权限”关系。
2. 查询链：`用户名 → 角色 → 权限`；角色本质是权限集合。
3. Shiro 仍不维护这些关系，Realm 必须返回角色与权限。
4. `isPermitted` 判断一个权限，`isPermittedAll` 判断是否拥有全部权限；没有 `isPermittedAny`。
5. 常用权限粒度是 `资源标识符:操作`。

| 方式 | 代码依赖 | 粒度 | 变更影响 |
|---|---|---|---|
| 隐式角色 | 业务代码依赖角色名 | 粗 | 角色变化可能改动多模块 |
| 显式权限 | 业务代码依赖资源操作 | 细 | 通常只调整某资源的角色—权限映射 |

> [!note] 建模关系
> 需要维护两条多对多关系：`用户 ↔ 角色`、`角色 ↔ 权限（资源:操作）`。

#### 3.3 Permission

##### 3.3.1 字符串通配符权限

规则：`资源标识符:操作:对象实例 ID`。

| 符号 | 含义 |
|---|---|
| `:` | 分隔资源、操作、实例 |
| `,` | 在同一段列出多个操作 |
| `*` | 匹配任意资源、操作或实例 |

###### 3.3.1.1 单个资源单个权限

权限应表达为单一“资源 + 操作”。抽取语料仅保留标题，未保留原始权限字符串示例。

###### 3.3.1.2 单个资源多个权限

在操作段用 `,` 分隔多个操作。抽取语料未保留具体示例。

###### 3.3.1.3 单个资源全部权限

在操作段使用 `*` 表示该资源上的任意操作。抽取语料未保留具体示例。

###### 3.3.1.4 所有资源全部权限

各段使用通配符表达全资源、全操作。抽取语料未保留具体示例。

##### 3.3.2 实例级别的权限

实例级权限把第三段作为对象实例 ID，使授权从资源类型下沉到单条对象。

###### 3.3.2.1 单个实例单个权限

表达某资源的某个实例上的一个操作；原始示例缺失。

###### 3.3.2.2 单个实例多个权限

对同一实例的操作段使用 `,`；原始示例缺失。

###### 3.3.2.3 单个实例所有权限

对指定实例把操作段设为 `*`；原始示例缺失。

###### 3.3.2.4 所有实例单个权限

指定一个操作，把实例段设为 `*`；原始示例缺失。

###### 3.3.2.5 所有实例所有权限

操作段和实例段都使用 `*`；原始示例缺失。

##### 3.3.3 Shiro 对权限字符串缺失部分的处理

| 简写/权限 | 等价或可匹配关系 |
|---|---|
| `user:view` | 等价于 `user:view:*` |
| `organization` | 等价于 `organization:*` 或 `organization:*:*` |
| `user:*` | 可匹配 `user:delete` |
| `user:delete` | 可匹配 `user:delete:1` |
| `user:*:1` | 可匹配 `user:view:1` |
| `user` | 可匹配 `user:view` 或 `user:view:1` |
| `*:view` | **不能**匹配 `system:user:view` |
| `*:*:view` | 才能覆盖三段式后缀 `view` |

> [!warning] 前缀匹配不等于任意后缀匹配
> 缺失段会形成前缀式扩展，但 `*:view` 只有两段，不能跨越三段结构去匹配 `system:user:view`；冒号层数必须对应，必要时补足多个 `*`。

##### 3.3.4 WildcardPermission

- 字符串权限与构造 `WildcardPermission` 对象的方式等价。
- 没有特殊需要时，直接使用字符串更方便。

> [!info] 原文缺失
> “两种等价方式”的具体代码未保留，无法原样写入。

#### 3.4 授权流程

```text
Subject.isPermitted* / hasRole*
  → SecurityManager
    → Authorizer
      → PermissionResolver（字符串 → Permission）
      → Realm（读取角色/权限）
      → Permission.implies(...) 逐个匹配
```

1. Subject 把 `isPermitted*` / `hasRole*` 委托给 SecurityManager，再由 SecurityManager 委托给 Authorizer。
2. 对 `isPermitted("user:view")`，Authorizer 先用 `PermissionResolver` 把字符串转为 `Permission`。
3. Authorizer 调用 Realm 获取 Subject 的角色与权限。
4. 多 Realm 时，`ModularRealmAuthorizer` 循环判断；任一 Realm 匹配便返回 `true`，全部不匹配返回 `false`。
5. `ModularRealmAuthorizer` 只调用实现了 `Authorizer` 的 Realm。

`AuthorizingRealm` 内部授权步骤：

1. `hasRole*`：取 `AuthorizationInfo.getRoles()` 与传入角色比较。
2. `isPermitted(...)`：默认由 `WildcardPermissionResolver` 把字符串转成 `WildcardPermission`。
3. 汇总 `AuthorizationInfo.getObjectPermissions()` 返回的对象权限。
4. 汇总 `AuthorizationInfo.getStringPermissions()`，并经 PermissionResolver 转成权限对象。
5. 可用 `RolePermissionResolver` 把角色解析成权限集合；Shiro 默认未提供该映射实现。
6. 对候选权限逐个调用 `Permission.implies(Permission p)`；任一匹配返回 `true`。

#### 3.5 Authorizer、PermissionResolver 及RolePermissionResolver

| 组件 | 职责 |
|---|---|
| `Authorizer` | 授权核心入口，提供角色/权限判断接口 |
| `ModularRealmAuthorizer` | 多 Realm 时循环执行授权匹配 |
| `PermissionResolver` | 把权限字符串解析成 `Permission` 实例 |
| `RolePermissionResolver` | 把角色解析成权限集合；默认没有具体实现 |

配置顺序约束：

1. 可在 INI 中更换 Authorizer 实现。
2. 给 `ModularRealmAuthorizer` 设置 `permissionResolver`，会自动传播到实现 `PermissionResolverAware` 的 Realm。
3. 设置 `rolePermissionResolver` 也会自动传播给相应 Realm。
4. **`securityManager.realms` 必须最后设置**：调用 `SecurityManager.setRealms` 时，Realm 会被交给 Authorizer，并同时注入两个 Resolver。
5. 不要使用 `IniSecurityManagerFactory` 创建的 `IniRealm` 参与这种后置装配；原文指出其初始化顺序可能影响后续 Permission 初始化。

> [!warning] 易错点
> 这里的关键不是键名本身，而是 **INI 对象装配有顺序**。过早调用 `setRealms`，Resolver 可能尚未装配完成。

## 第三部分 配置与密码学

### 第四章 INI 配置

> [!abstract] 本章主线
> Shiro INI 可视为以 `securityManager` 为根对象的小型 **IoC**/[[依赖注入]] 容器：创建有公共无参构造器的对象，再通过 setter 注入常量、引用、集合和嵌套属性。

#### 4.1 根对象 SecurityManager

- 所有身份认证和授权都从 `SecurityManager` 开始。
- 它线程安全，整个应用通常只需一个。
- `SecurityUtils` 用于把它绑定为全局对象，便于后续获取。
- INI 支持：公共无参构造器创建对象、setter 依赖注入。

##### 4.1.1 纯 Java 代码写法

> [!info] 原文缺失
> 本小节只保留标题，Java 装配代码未被抽取。

##### 4.1.2 等价的 INI 配置（shiro-config.ini）

> [!info] 原文缺失
> `shiro-config.ini` 的具体配置未被抽取，无法与纯 Java 写法逐行对照。

##### 4.1.3 调用

> [!info] 原文缺失
> 本小节没有调用代码。可确定的前置条件只有：先把唯一 SecurityManager 绑定到 `SecurityUtils`。

#### 4.2 INI 配置

INI 基础格式类似 Java Properties 的 `key=value`，但增加了分区：key 只需在**各自分区内唯一**，不要求在整个文件内唯一。

##### 4.2.1 [main]部分

`[main]` 用于配置根对象 `securityManager` 及其依赖对象。

###### 4.2.1.1 创建对象

要求目标类型可通过 public 无参构造器创建。原始声明语法缺失。

###### 4.2.1.2 常量值 setter 注入

把 INI 常量赋给对象属性，底层依赖 setter。原始示例缺失。

###### 4.2.1.3 对象引用 setter 注入

使用 `$name` 引用已定义对象，再经 setter 注入。原始示例缺失。

###### 4.2.1.4 嵌套属性 setter 注入

可向对象的嵌套属性赋值；原始键路径示例缺失。

###### 4.2.1.5 byte 数组 setter 注入

支持向 byte 数组属性注入；原始编码形式缺失。

###### 4.2.1.6 Array/Set/List setter 注入

支持集合型属性注入；抽取语料未保留分隔符和声明示例。

###### 4.2.1.7 Map setter 注入

支持 Map 属性注入；抽取语料未保留键值写法。

###### 4.2.1.8 实例化/注入顺序

对象必须先实例化再被 `$name` 引用；`securityManager.realms` 应最后设置，以确保 Resolver 等依赖已完成注入。

> [!warning] 复习重点
> INI 不是无序配置表，而是会触发对象实例化与 setter 调用的装配脚本；顺序错误会改变最终对象图。

##### 4.2.2 [users]部分

用于声明静态用户及其密码、角色；具体格式可由 `IniRealm` 读取。原始配置行缺失。

##### 4.2.3 [roles]部分

用于声明角色与权限集合。角色只是权限的分组，不替代资源权限本身。原始配置行缺失。

##### 4.2.4 [urls]部分

用于 Web URL 访问控制配置；抽取文本未保留过滤器链语法及顺序规则。

### 第五章 编码/加密

> [!abstract] 本章主线
> 先区分三件事：编码可逆且只改变表示；散列用于不可逆摘要；AES/Blowfish 属于可逆对称加密。密码存储应走带盐、多轮散列，并保证生成端与 `CredentialsMatcher` 的算法、盐和迭代次数完全一致。

#### 5.1 编码/解码

- Shiro 提供 Base64 和十六进制字符串的编码/解码 API。
- Shiro 内部部分数据也使用 Base64 或十六进制表示。
- `CodecSupport` 提供字符与字节互转：`toBytes(str, "utf-8")`、`toString(bytes, "utf-8")`。

> [!warning] 易错点
> **Base64** 和十六进制是编码，不是加密，也不能保护密码机密性。

#### 5.2 散列算法

- **散列** 生成不可逆摘要，适合存储密码；常见算法有 MD5、SHA-1、SHA-256、SHA-512。
- 单独对 `admin` 做 MD5 会得到 `21232f297a57a5a743894a0e4a801fc3`，可被现成字典轻易反查。
- 加盐思路：把密码与只有系统/用户上下文知道的干扰数据组合，例如“密码 + 用户名 + ID”。
- 可指定迭代次数；两轮可理解为 `md5(md5(str))`，语料给出的调用形式是 `new Md5Hash(str, salt, 2).toString()`。
- `SimpleHash` 可在构造时选择算法，内部基于 Java `MessageDigest`。

`HashService` 的默认实现 `DefaultHashService`：

1. 默认算法为 **SHA-512**。
2. `hashAlgorithmName` 可修改算法。
3. `privateSalt` 设置私盐，散列时与用户传入的公盐混合。
4. `generatePublicSalt` 控制用户未提供公盐时是否自动生成。
5. `randomNumberGenerator` 负责生成公盐。
6. `hashIterations` 修改默认迭代次数。
7. 调用时构建 `HashRequest`，传入算法、数据、公盐和迭代次数。
8. `SecureRandomNumberGenerator` 用于生成随机数。

> [!note] 核心考点
> 验证端必须复现生成端的四元组：**算法 + 待散列数据 + 盐 + 迭代次数**。任一不一致都会导致凭证不匹配。

> [!warning] 语料时代性
> 原文用 MD5 演示并称 MD5/SHA 为常见算法，但未讨论现代密码哈希。这里仅记录原文机制，不把示例算法扩展成生产安全建议。

#### 5.3 加密/解密

- Shiro 支持 AES、Blowfish 等**对称式**加密/解密。
- 原文写作时尚未提供非对称加密/解密支持，并称未来版本可能提供。

> [!warning] 时效性
> “未来版本可能提供”是原文当时状态，语料没有版本号，也没有后续验证信息；不能当作当前 Shiro 能力结论。

#### 5.4 PasswordService/CredentialsMatcher

- `PasswordService`：生成/处理加密密码。
- `CredentialsMatcher`：验证提交凭证与保存凭证是否匹配。
- 默认实现包括 `DefaultPasswordService`、`PasswordMatcher`、`HashedCredentialsMatcher`。

##### 5.4.1 DefaultPasswordService 配合 PasswordMatcher 实现简单的密码加密与验证服务

- 原文 Realm 类：`com.github.zhangkaitao.shiro.chapter5.hash.realm.MyRealm`。
- Realm 可注入 `passwordService` 演示密码加密。
- 实际应用应在 Service 层调用 `passwordService`，把结果存入数据库，而不是在 Realm 内生成。
- 局限：salt 保存在散列值中；示例没有实现密码重试次数限制。

> [!info] 原文缺失
> Realm 与 PasswordService 的具体代码未保留。

##### 5.4.2 HashedCredentialsMatcher 实现密码验证服务

- `HashedCredentialsMatcher` 只负责密码验证。
- 与 `PasswordMatcher` 不同，它允许调用方提供自己的盐，而不是只依赖随机生成盐。
- 因为盐由应用控制，密码散列值的生成逻辑也要由应用实现。

###### 5.4.2.1 生成密码散列值

原文采用：**MD5 + “密码 + 盐（用户名 + 随机数）”**。

> [!warning] 一致性要求
> Service/`PasswordHelper` 生成密文时的算法、盐组合、迭代次数，必须与 Realm 上配置的 `HashedCredentialsMatcher` 相同。

> [!info] 原文缺失
> 本小节只有算法描述，生成代码未被抽取。

## 第四部分 Realm 实现与认证对象

### 第六章 Realm 及相关对象

> [!abstract] 本章主线
> 自定义 `AuthorizingRealm` 把查询职责拆成 `doGetAuthenticationInfo` 与 `doGetAuthorizationInfo`；Token 收集用户输入，AuthenticationInfo 供凭证匹配与创建 Subject，PrincipalCollection 聚合多 Realm 身份。

#### 6.1 Realm

##### 6.1.1 定义实体及关系

- 用户与角色是多对多关系。
- 角色与权限也是多对多关系。

```text
User * ↔ * Role * ↔ * Permission
```

##### 6.1.2 环境准备

> [!info] 原文缺失
> 本小节没有保留数据库、依赖或配置内容。

##### 6.1.3 定义 Service 及 Dao

1. Permission Service/DAO 实现权限的基本创建与删除。
2. 角色服务还要提供“关联/移除角色—权限”功能。
3. `findByUsername`、`findRoles`、`findPermissions` 分别查询账户、角色和权限，供 Realm 调用。
4. 创建账户和修改密码时，把密码生成委托给 `PasswordHelper`。
5. `user.getCredentialsSalt()` 返回 `username + salt`。
6. Realm 的 `CredentialsMatcher` 必须与 `PasswordHelper` 使用完全相同的散列算法和参数。

##### 6.1.4 定义 Realm

`UserRealm` 继承 `AuthorizingRealm`，把工作拆成两条路径：

| 方法 | 输入/查询 | 输出/异常 |
|---|---|---|
| `doGetAuthenticationInfo` | 按用户名查 User | 返回 `AuthenticationInfo`；无账号抛 `UnknownAccountException`，锁定抛 `LockedAccountException` |
| `doGetAuthorizationInfo` | 从 PrincipalCollection 取用户名，再查角色与权限 | 返回授权信息 |

认证细节：

1. 用 Token 中的用户名查询 `User`。
2. 用户不存在：抛 `UnknownAccountException`。
3. 用户锁定：抛 `LockedAccountException`。
4. 组装 `SimpleAuthenticationInfo`：身份=用户名、凭据=密文密码、盐=`username + salt`。
5. 间接父类 `AuthenticatingRealm` 调用 `CredentialsMatcher`，对提交的明文密码加盐散列并与密文比对。
6. 不匹配抛 `IncorrectCredentialsException`；重试过多抛 `ExcessiveAttemptsException`。

授权细节：

1. 当前只有一个 Realm 时，通过 `PrincipalCollection.getPrimaryPrincipal()` 取之前写入的用户名。
2. 调用 `UserService` 查询角色和权限。
3. 将角色、权限装入授权信息并返回。

> [!warning] 职责边界
> Realm 负责取数据和组装信息；密码是否匹配由 `CredentialsMatcher` 判断。不要在 `doGetAuthenticationInfo` 中重复实现另一套算法。

#### 6.2 AuthenticationToken

`AuthenticationToken` 收集用户提交的身份与凭据。

| 扩展接口 | 方法 | 作用 |
|---|---|---|
| `RememberMeAuthenticationToken` | `boolean isRememberMe()` | 表达“记住我”选择 |
| `HostAuthenticationToken` | `String getHost()` | 获取用户主机信息 |

#### 6.3 AuthenticationInfo

`AuthenticationInfo` 有两个用途：

1. Realm 继承 `AuthenticatingRealm` 时，交给内部 `CredentialsMatcher` 做凭证验证；若不继承，则 Realm 需自行完成验证。
2. 交给 SecurityManager 创建 Subject，提供身份信息。

多 Realm 合并：

- `MergableAuthenticationInfo` 提供合并能力，主要合并 Principal。
- `credentialsSalt` 等其他字段可能由后一个认证信息覆盖前一个。
- `Account` 类似领域中的 User；`SimpleAccount` 是实现之一。
- `IniRealm`、`PropertiesRealm` 等静态账户场景继承 `SimpleAccountRealm`，可通过其 API 动态维护 `SimpleAccount`、角色和权限。
- 账户量不大时可采用该方式；一般自定义 Realm 返回 `SimpleAuthenticationInfo` 即可。

> [!warning] 多 Realm 覆盖风险
> Principal 会聚合，但 `credentialsSalt` 等字段不是简单并集，后面的信息可能覆盖前面的值；策略顺序会影响最终认证信息。

#### 6.4 PrincipalCollection

- 多 Realm 会产生多个身份，`PrincipalCollection` 用于聚合它们。
- `getPrimaryPrincipal()`：只有一个 Principal 时直接返回；有多个时返回第一个。原文指出内部使用 Map，可把该结果视为可能不稳定的“任意一个”，不应依赖未明确的顺序。
- `oneByType` / `byType`：按 Principal 类型查询。
- `fromRealm`：按 Realm 名称查询该 Realm 关联的 Principal。
- `MutablePrincipalCollection` 提供可变操作。
- Shiro 当前提供的实现是 `SimplePrincipalCollection`。
- 多 Realm 策略通常在 `AbstractAuthenticationStrategy.afterAttempt` 中把实现了 `MergableAuthenticationInfo` 的结果合并；例如 `SimpleAuthenticationInfo` 会把多个 Principal 合并为一个 PrincipalCollection。

> [!note] 选择身份的原则
> 若业务明确依赖某种身份类型或某个 Realm，优先用 `oneByType` / `byType` / `fromRealm`，不要盲目依赖 `getPrimaryPrincipal()`。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. `Subject`、`SecurityManager`、`Realm` 三者分别承担什么职责？
> 2. Shiro 为什么不负责维护用户、角色和权限？应用应从哪个扩展点供给数据？
> 3. `principals` 与 `credentials` 有什么区别？Primary Principal 是什么？
> 4. `Subject.login(token)` 到 Realm 的完整委托链是什么？
> 5. 三种 `AuthenticationStrategy` 的成功条件与返回结果有何差异？默认是哪一种？
> 6. 显式配置 `securityManager.realms` 后，未列出的 Realm 会怎样？
> 7. `hasRole` 与 `checkRole`、`isPermitted` 与 `isPermittedAll` 的行为差异是什么？
> 8. 隐式角色为何比 `资源:操作` 权限更难维护？
> 9. `user:view`、`organization` 的缺失段怎样补全？为什么 `*:view` 不能匹配 `system:user:view`？
> 10. AuthorizingRealm 如何汇总对象权限、字符串权限和角色权限？最终用哪个方法比较？
> 11. 为什么 `securityManager.realms` 要在 INI 装配的最后设置？
> 12. Base64、散列、对称加密在可逆性和用途上有何区别？
> 13. `DefaultHashService` 默认算法是什么？公盐、私盐、迭代次数分别由哪些属性控制？
> 14. `PasswordHelper` 与 `HashedCredentialsMatcher` 哪些参数必须一致？
> 15. `doGetAuthenticationInfo` 和 `doGetAuthorizationInfo` 分别返回什么？常见异常在哪一步抛出？
> 16. `AuthenticationInfo` 的两个用途是什么？多 Realm 合并时哪些内容会合并、哪些可能覆盖？
> 17. 为什么多 Realm 业务不应无条件依赖 `getPrimaryPrincipal()`？有哪些精确查询方法？

## 相关笔记

- **Apache Shiro**
- **Authentication**
- **Authorization**
- **RBAC**
- **Realm**
- **SecurityManager**
- **Subject**
- **WildcardPermission**
- **密码散列**
- **盐值**
- [[依赖注入]]
- **SessionManager**
- **CacheManager**
- **Base64**
- **AES**
