---
title: "Tomcat 基本概念"
source: "Tomcat基本概念.txt"
author: ""
tags:
  - 后端开发
  - Java
  - Servlet
  - 复习笔记
date: 2026-09-21
type: review-note
status: 精读完成
rating: 重点复习
source_chars: 3295
---

# Tomcat 基本概念

> [!abstract] 主线
> 本文整理 **Tomcat** 5.5 的「安装配置 → 建开发环境 → 测试 → 非默认 Web 应用 → 快速部署」五步实操。核心考点是几个**配置文件与开关**：`Server.xml` 改端口、`context.xml` 开热重载、`web.xml` 开 invoker 调试器、`CATALINA_HOME` 环境变量、`load-on-startup` 加载时机、以及 `conf/Catalina/localhost/*.xml` 免 WAR 快速部署。一句话记忆：**Tomcat 的开关几乎都在 `conf/` 下，开发便利性与生产性能往往互斥（重载/调试器仅开发用）**。

---

## 正文

### 1. 服务器的安装和配置（Tomcat 5.5）

> [!abstract] 五个安装开关
> | 步骤 | 配置文件 / 变量 | 操作 |
> |---|---|---|
> | ① | `JAVA_HOME` | 让 Tomcat 找到 JRE 位置 |
> | ② | `conf/Server.xml` 的 `<Connector port=...>` | 改 `port` 为 `80`（HTTP 免端口访问） |
> | ③ | `conf/context.xml` 的 `<context>` | 改为 `<context debug="1" reloadable="true">` 开 servlet 热重载 |
> | ④ | `conf/web.xml` 的 `invoker` servlet | 去掉注释启用 servlet 调试器 |
> | ⑤ | `CATALINA_HOME`（Tomcat 4+） | 指向安装目录，可用非 bin 下的 start/shutdown 脚本 |

> [!warning] 易错点：热重载与调试器仅开发期用
> `reloadable="true"` 与 invoker 调试器**只适合开发**——生产环境开着重载会**影响性能**，部署时应禁用 invoker 这类 URL（`http://localhost/servlet/servletName`）。Tomcat 4 之后用 `CATALINA_HOME`（取代早期 `TOMCAT_HOME`）。

### 2. 建立开发环境

> [!note] 核心要点
> - **开发目录与部署目录分开**：部署目录放 jsp/html/class，开发目录放 java 源码；
> - classpath 设：`.;开发目录;tomcat_home/common/lib/servlet.jar`；
> - ROOT 应用部署：root 下放 jsp/html，`WEB-INF/classes` 下放 `.class`。

### 3. 测试开发环境

> [!note] 验证清单
> 1. 访问 jsp/html：`http://localhost/xxx.htm`；
> 2. 访问 servlet：
>    - 无包 servlet：`http://localhost/servlet/xxx`；
>    - 有包（或引用其他包类）servlet：`http://localhost/servlet/包名.xxx`。

### 4. 创建非默认 WEB 应用

> [!abstract] 应用结构与注册
> 标准 Web 应用目录：
> ```
> WEB APP NAME/
>   ├── WEB-INF/
>   │     ├── classes/
>   │     └── web.xml
>   └── .html ; .jsp ...
> ```
> 步骤：① 建上述结构 → ② 把 `classes` 目录加入 classpath（非默认目录 Tomcat 不会自动找类）→ ③ 把应用拖进 `webapps` 注册 → ④ 在 `web.xml` 增 `<servlet>` + `<servlet-mapping>`（可用「工程名/url」或调试器「工程名/servlet/包名.xxx」）→ ⑤ `jar cvf 新应用名.war *` 打包放 `webapps` 下即可访问 → ⑥ **URL 大小写敏感**。

> [!warning] 易错点：load-on-startup 的加载时机
> `<load-on-startup>` 的值：
> - **≥ 0**（含 0）：容器**启动时**加载 Servlet，**数值越小优先级越高**；
> - **< 0**：**首次访问时**才加载。

### 5. 快速部署的方法（免 WAR）

> [!note] 核心要点
> 在 `<TOMCAT_HOME>/conf/Catalina/localhost` 下放一个 `xxx.xml`，写一行 `<Context>` 映射，无需打包 WAR，方便开发测试：

```xml
<Context path="/baobaotao" docBase="D:/masterSpring/chapter19/webapp"/>
```

> 放入 `conf/Catalina/localhost` 并启动 Tomcat 后，即可访问 `http://localhost:8080/baobaotao/service/BbtForumService.wsdl`。

---

## 复习检查清单

> [!question] 自测（合上书能答出来才算过关）
> 1. JAVA_HOME 对 Tomcat 的作用？
> 2. 如何把 HTTP 端口改成免端口访问（80）？改哪个文件哪个元素？
> 3. context.xml 如何开 servlet 热重载？为何生产不用？
> 4. invoker 调试器如何启用？部署时为何禁用？
> 5. Tomcat 4 之后用哪个环境变量指向安装目录？
> 6. 开发目录与部署目录为什么要分开？ROOT 应用 class 放哪？
> 7. 有包 / 无包 servlet 的访问 URL 区别？
> 8. 非默认 Web 应用的标准目录结构？
> 9. load-on-startup 取值 ≥0 与 <0 的加载时机差异？数值大小表示什么？
> 10. 免 WAR 快速部署文件放哪、写什么？
> 11. Tomcat URL 是否大小写敏感？

## 相关笔记

- **Tomcat**
- [[Servlet]]
- [[JSP]]
- **CATALINA_HOME**
- **JAVA_HOME**
- **Server.xml**
- **web.xml**
- **context.xml**
- **Connector**
- **invoker**
- **WEB-INF**
- **load-on-startup**
- **WAR 打包**
- **热重载**
- **Catalina**
