---
title: "Java架构转型"
source: "cabdea0a975563d8.txt"
author: ""
tags:
  - 架构
  - Java后端
  - 分布式架构
  - 复习笔记
date: 2026-09-22
type: review-note
status: 精读完成
rating: 核心必复习
source_chars: 163240
---

# Java架构转型

> [!abstract] 全局主线
> 本文档是一条完整的 **Java 单体架构 → 分布式/微服务架构 → 云原生** 转型路线：
> 1. **地基（01）**：用 Maven 聚合 + Spring Boot 搭标准化工程，打通数据源、ORM、事务、文档、日志、文件上传等基础设施。
> 2. **流量入口与高可用（02）**：用 Nginx / Keepalive / LVS 做反向代理、负载均衡与高可用，引入 Redis 做缓存与会话共享。
> 3. **分布式能力（03）**：会话、单点登录（CAS）、分布式文件（FastDFS）、消息队列（RabbitMQ/Kafka）、超卖锁、分库分表、分布式 ID/事务/限流。
> 4. **微服务治理（04）**：Spring Cloud 全家桶（注册中心→负载均衡→调用→容错→配置→网关→链路→限流）。
> 5. **容器化与云原生（05/07）**：Docker、Cloud Foundry，最终落地 Kubernetes（Pod/Deployment/Service/StatefulSet/PV 等）。
> **注意**：语料编号从 `05` 直接跳到 `07`，**第 06 章在原文语料中缺失**（见文末核对）。

## 目录概览

- **01 Spring Boot 基础工程**
  - Maven 聚合工程 / PDMan 数据库建模 / Spring Boot 聚合工程 / 整合 HiKariCP
  - MyBatis 逆向生成工具（MyBatis Generator）/ 事务的传播 / Swagger2
  - 外置 Tomcat 部署静态页 / 跨域配置 / Spring Boot 日志配置 / MyBatis 分页
  - Spring Boot 定时任务 / 数据验证 / 文件上传 / 自定义异常处理类
  - Spring Boot 多环境部署 / Spring Boot 打包
- **02 反向代理、负载均衡与缓存**
  - Nginx（场景/优点/组成/发行版/语法/http 块/nginx.conf/命令行/热部署/日志切割）
  - Keepalive / LVS / KeepAlive + LVS 高可用 / Redis
- **03 分布式基础组件**
  - 会话管理 / CAS 单点登录 / FastDFS / RabbitMQ / Kafka
  - 使用锁解决超卖问题 / 分库分表 / 分布式全局 ID 和分布式事务 / 分布式事务 / 分布式限流
- **04 Spring Cloud 微服务**
  - Spring Cloud 历史 / Eureka / Ribbon / Feign / Hystrix
  - Config / Bus / Gateway / Sleuth / Stream / Sentinel 流量防控
- **05 服务容器化**
  - Docker / Cloud Foundry
- **07 Kubernetes**
  - K8S 整体架构 / 基础集群搭建 / 快速入门 / 调度原理与 Pod 生命周期
  - 控制器管理 / 排错 / 服务发现与负载均衡 / 系统分层架构 / 存储原理
  - 认证授权 / 集群安全可用完整 / 集群监控 / 走近云原生
  - 自动化运维管理 / YAML / Pod / Job·CronJob / ConfigMap·Secret
  - Deployment / DaemonSet / Service / StatefulSet / PersistentVolume

> [!warning] 原文编号缺失
> 语料目录为 `01 → 02 → 03 → 04 → 05 → 07`，**缺少第 06 章**。笔记严格按原文出现的章节号记录，不补造第 06 章内容。

---

## 01 Spring Boot 基础工程

> [!abstract] 本章主线
> 单体架构转型的**地基阶段**：用 Maven 多模块聚合统一管理依赖，PDMan 做数据库建模，Spring Boot 内置 Tomcat 快速起服务，再补齐数据源（HiKariCP）、ORM（MyBatis + 逆向生成）、事务、API 文档（Swagger2）、日志、分页、校验、文件上传、异常处理、多环境、打包等**工程化基础设施**。本章偏"工程脚手架"，几乎全是配置型知识点。

### Maven 聚合工程

> [!note] 核心要点
> - 子模块 `dev-common` 作为 **jar 包**存在于顶级工程中（被其他模块依赖复用）。
> - 父 pom 在加入子模块后会**自动增加 `<modules>`** 节点。
> - 模块间依赖关系的构建使用 **`install`**（先 install 父/公共模块到本地仓库，子模块才能引用）。
> - 最终项目依赖由父 pom 统一收敛。

### PDMan 数据库建模工具

> [!tip] 定位
> PDMan 是可视化的**数据库建模 + 版本管理**工具，可反向/正向生成 SQL，避免手写 DDL 出错。官网：<www.pdman.cn>

工作流（原文步骤）：
1. 下载：<www.pdman.cn>
2. 点击"设置"→ 定义新建表**默认带有的字段**（如 id/创建时间等公共列）。
3. 创建数据表。
4. 表结构代码**区分数据库**（不同库方言不同），可手动拷贝 SQL 去数据库客户端建表（原文标注"不推荐"）。
5. 双击关系图，将用户表拖入右侧版面（可视化表关系）。
6. 增加数据库连接。
7. 通过数据模型**自动在数据库中生成表**：使用"模型版本" tab → 点击"初始化基线"，数据库中会多一张**记录模型版本信息**的表；点击"未同步"图标 → 弹窗 → 点击"同步"，用 SQL 在库中建表。
8. 修改某张表模型 → 提示"保存新版本"；**红色表示已保存但没同步到数据库**。

> [!warning] 易错点
> PDMan 改表模型后状态为红色 = 仅本地保存、**未同步到库**。忘记点"同步"会导致代码与库结构不一致。

### Spring Boot 聚合工程

> [!note] 核心要点
> - 在父 pom 中加入 Spring Boot 相关父依赖 / 依赖管理。
> - 编写 `Application` 启动类。
> - **后端工程部署在内置 tomcat 中**（默认嵌入式容器，无需外置）。

### 整合 HiKariCP（数据源）

> [!note] 核心要点
> - 在 `application.yml` 中配置数据源（HiKariCP 是 Spring Boot 2.x 默认连接池）。
> - 创建 MyBatis 相关文件夹：`mapper` 下的 **java 接口与 xml 一一对应**。
> - `Pojo` 中的实体类每个**对应一张数据库表**。
> - 在 `application.yml` 中加入 MyBatis 扫描配置。
> - 启用内置 tomcat（默认即开启）。

### MyBatis 数据库逆向生成工具

> [!abstract] 本节主线
> 用 MyBatis Generator（MBG）+ Tk.mybatis 插件，根据数据库表**自动生成** pojo / Mapper 接口 / Mapper XML，减少手写样板代码。

#### MyBatis Generator

> [!note] 核心要点
> 1. MyBatis Generator 简称 **MBG**，是 MyBatis / iBatis 专用的**代码生成器**，可根据数据表快速生成 pojo 类、Mapper 接口、Mapper 文件，甚至生成 **QBC 风格**的查询对象。
> 2. MBG 是独立工具，可下载 jar 运行，也可在 Ant / Maven 中运行；作为独立 Java 工程导入，以下配置针对导入的新工程。
> 3. `MyMapper` 是**通用 mapper**（Tk.mybatis 提供的通用基类）。
> 4. 在 pom 根节点下添加 MBG 插件配置；编写 `mybatis-generator-config.xml`；**Tk.mybatis 是 MyBatis Generator 的一个插件**。
> 5. 配置生成目标包：**生成 pojo 的包 / 生成 mapper xml 的包 / xml 对应的 java 接口**。
> 6. 双击运行即可生成代码。
> 7. 生成的代码拷贝到项目对应包结构中（Mapper 接口、Mapper XML、实体层）；`Application` 中加注解扫描 mapper 类。

> [!warning] 易错点（原文明确标注）
> - 生成的 **xml 是"追加"的**：多次生成会在 xml 中写入**多个重复配置**，需手动清理。
> - 拷贝生成代码到项目后首次报错是因为缺 maven 依赖，需在父 pom 加入对应依赖。
> - **第一次该 `mappers` 配置会报错**，需将 MyBatis Generator 生成的同名类拷贝到工程中（通用 mapper 冲突）。

### 事务的传播

> [!note] 核心要点
> 1. `@Transactional` 注解可配置的属性（传播行为、隔离级别、超时、只读等）。
> 2. 在 Spring Boot 中开启事务管理使用 **`@EnableTransactionManagement`**。
> 3. **`@SpringBootApplication` 里已经默认开启**事务管理，一般无需手动加 `@EnableTransactionManagement`。

> [!tip] 复习建议
> 重点记"事务传播行为 7 种"（REQUIRED/REQUIRES_NEW/NESTED 等）与"隔离级别"——原文此处只给了开启方式，传播行为的具体枚举需结合 **事务传播行为** 补充。

### Swagger2

> [!note] 核心要点
> 1. 父 pom 引入 Swagger2 依赖。
> 2. 在 api module 下创建 config package，创建 `Swagger2` 配置类。
> 3. 测试访问 Swagger 文档。
> 4. 针对 Controller 做 Swagger 配置：
>    - 在 Swagger 文档中**忽略某 controller**（`@ApiIgnore`）。
>    - 重启后显示 controller 的**中文接口描述**。
>    - 为每个方法定义**中文描述**（`@ApiOperation`）。
>    - 为请求/响应参数加入**中文描述**，`Example` 表示测试数据（`@ApiParam` / `@ApiModelProperty`）。

### 外置 Tomcat 部署静态页面（html/js 等）

> [!note] 核心要点
> 1. 下载 tomcat。
> 2. 部署前端工程：将前端工程移动到 `webapps` 目录。
> 3. 启动 tomcat。
> 4. 访问；此时 F12 有错（因为还没和后端联调，接口 404/跨域）。

### 设置跨域配置实现前后端联调

> [!note] 核心要点
> - **问题根因**：前端（端口 **8080**）访问后端 API（端口 **8088**），端口不同产生**跨域**报错。
> - **解决方案**：在后端创建**跨域配置类**（实现 `WebMvcConfigurer` 或 `@CrossOrigin` / 注册 `CorsFilter`）。

> [!warning] 易错点
> 前后端分离联调第一坑就是**端口不同导致的跨域**，必须后端显式放开 CORS，否则浏览器拦截响应。

### Spring Boot 日志配置

> [!note] 核心要点
> 1. Spring Boot 可用 **Logback / Log4j2 / java util logging** 作为日志工具，**默认 Logback**。默认输出到控制台，也可输出到文件；引入任意 Spring Boot starter 都会默认带 `spring-boot-starter-logging`（Logback），无需单独引入。
> 2. Logback JAR 在类路径一直可用 → Spring Boot 一直选 Logback。想换 Log4j2 需**移除 Logback JAR 并加入 Log4j2 依赖**。通过 `logging.level` 改级别；`logging.file` / `logging.path` 输出到文件；**文件到达 10M 时新建一个文件**（滚动切分）。
> 3. 引入 Log4j 替代默认 Logback：启动时若报"没有 log4j 配置文件"，需加入 Log4j 配置文件，代码中正常使用。

#### MyBatis 打印日志

> [!note] 核心要点
> - 在 `application.yml` 中配置日志打印（设置 `logging.level` 指向 mapper 包以打印 SQL）。

### MyBatis 分页

> [!note] 核心要点
> 1. 父 pom 引入分页插件依赖（PageHelper）。
> 2. `application.yml` 配置分页插件。
> 3. 代码中引入分页插件，**该方法必须在查询前调用**（先 `PageHelper.startPage(...)` 再查）。
> 4. 使用分页时：`PagedGridResult` 是**自定义 bean**，`PageInfo` 是 **pageHelper 自带**的封装对象。
> 5. PageHelper 实现原理 —— **interceptor（拦截器）**：
>    ① MyBatis 有插件机制支持外部扩展，启动时将 interceptor 加入 MyBatis 上下文，查询时触发实例化；借助 Spring Boot 自动配置获取 `sqlSessionFactoryList`，依次将 pageHelper 接入。
>    ② interceptor 初始化：加入上下文后，每次查询被拦截时触发初始化。
>    ③ interceptor 调用过程：executor 被代理后继续执行查询，被 interceptor 拦截，改写 SQL 注入分页（limit/offset）。

> [!warning] 易错点
> 分页必须在**查询方法之前**调用 `startPage`，否则分页失效、变成全表查询。

### Spring Boot 定时任务

> [!note] 核心要点
> 1. 在 config 中创建类，加入定时任务相关配置（`@EnableScheduling` + `@Scheduled`）。
> 2. 在 `Application.java` 中开启定时任务。
> 3. **cron 表达式**可参考在线生成器 <Cron.qqe2.com> 动态生成。
> 4. **定时任务弊端**：原文单列"定时任务弊端"一节——单机定时在集群多实例下会**重复执行**，需结合分布式锁/调度中心（如 **XXL-JOB**）解决。

### 数据验证

> [!note] 核心要点
> 1. 使用 JSR-303 验证注解；引入 spring-boot-web starter 时该 jar **自动引入**。
> 2. 在 model 中引入校验注解（`@NotNull` / `@NotBlank` 等）。
> 3. 在 controller 中加 `@Valid` 启用验证；报错信息存入 map 并返回。

### 文件上传

> [!note] 核心要点
> 1. 当 `content-type` 是 `multipart/form-data` 时走文件上传，用对应属性接收文件（`MultipartFile`）。
> 2. 保存的文件可通过代码存储到**服务端磁盘**。
> 3. 上传路径写在代码中 future 改需改代码 → 改用 **properties 配置文件** + 创建属性类（`@ConfigurationProperties`）。
> 4. 文件上传到 server 目录，上传后其**路径也会保存到数据库**。

#### 需要暴露一个服务让浏览器端可以访问上传后的图片

> [!note] 核心要点
> 1. 定制 `WebMvcConfig`：创建类实现 `WebMvcConfigurer` 接口，配置资源映射。
> 2. 重启后浏览器访问：映射到了本地磁盘根目录 `images`，URL 访问路径需加 `images` 后的路径。
> 3. **副作用**：访问其他已存在的静态资源（如 Swagger2 的 `localhost:8088/doc.html`）会报 **404**——因为定制了静态资源映射，需**重新定制 Swagger2 的映射**。

> [!warning] 易错点
> 自定义 `WebMvcConfigurer` 会**覆盖默认静态资源映射**，导致 Swagger UI、原静态资源 404，必须手动把 Swagger 等资源路径再加回来。

### 自定义异常处理类

> [!note] 核心要点
> 1. 对上传图片大小限制，超出则抛异常：在 `application.yml` 配置（`spring.servlet.multipart.max-file-size` 等）。前端上传后"没有任何报错"而是后端报错。
> 2. 若要让前端也报错，需把抛出的异常信息**返回给前端**：创建自定义异常助手类（统一异常处理器 `@RestControllerAdvice` + `@ExceptionHandler`）。
> 3. 前端上传超出 **500KB** 的文件后会报错。

### Spring Boot 多环境部署

> [!note] 核心要点
> - 使用多 profile（`application-dev.yml` / `application-prod.yml`）。
> - **Dev/prod 中的配置项会覆盖 `application.yml` 中的同名项**。

### Spring Boot 打包

> [!note] 核心要点
> 1. 打包方式包括 **jar 和 war**。
> 2. 改动 pom：直接修改 `packaging` 到 `war` 此时**还不生效**；需修改父 pom——打包为 war 依赖外部 web 容器，因此需**移除内置 tomcat**（在 `spring-boot-starter-web` 中排除）；最后需加入 **servlet api** jar。
> 3. 增加 **war 启动类**（之前的 `Application.java` 用于 jar 启动）；新启动类的 `builder.sources(...)` 参数需**指向之前创建的 `Application.java` 类**。
> 4. `install` 后会在 `target` 中找到 war 包。

> [!tip] 复习小结
> 本章是"工程基建"，考试/面试常问：Maven 聚合 vs 继承、MBG 重复生成问题、`@Transactional` 默认已开启、PageHelper 必须在查询前调用、自定义 `WebMvcConfigurer` 覆盖静态资源、war 包需移除内置 tomcat 并加 servlet-api。

---

## 02 反向代理、负载均衡与缓存

> [!abstract] 本章主线
> 单体应用要承载高并发，第一步是把**入口流量**专业化：用 Nginx 做反向代理 + 七层负载均衡，用 Keepalived + LVS 补"四层负载 + 高可用"，用 Redis 做缓存与**会话共享**，把压力从应用/数据库卸下来。本章是"流量与缓存层"。

### Nginx

> [!note] 定位
> Nginx 将**单体应用改造为集群**的入口：反向代理把动态请求转发到下游应用集群；也可直接访问数据库提供 API 服务。

#### Nginx 适用于哪些场景

- 反向代理：将动态请求转发到下面的应用服务（集群）。
- Nginx 直接访问数据库提供 API 服务。

#### 为什么用 Nginx：它的 5 个主要优点

> [!note] 核心要点
> - 高并发、高性能（事件驱动 + epoll）。
> - 高可用（多进程，单 worker 挂不影响整体）。
> - 低资源占用。
> - 热部署、平滑升级。
> - 可扩展性：通常通过**插件（模块）**实现功能扩展。

#### Nginx 的四个主要组成部分

- Nginx 二进制可执行文件 = 官方模块 + 自定义模块。

#### 选择哪一个 Nginx 发行版本？

> [!warning] 版本选择
> - **单数版本是 mainline 版本**，其中的功能可能还**不稳定**。
> - **OpenResty** 是比较好的选择（整合 Lua 等扩展）。

#### Nginx 配置文件的通用语法介绍

配置文件是 **ascii 文本文件**：`{}` 内是指令块，每条指令以 `;` 结尾，指令后与参数（可多个，如 `limit_req_zone`）以空格分隔；指令块可有名字（如 `upstream` 名为 `thwp`）或没名字（`server`）；`include` 可组合其他配置文件。

##### 配置语法

- 指令块 `{}` 中间是指令；每条指令在其中以 `;` 结尾。
- 指令后与参数（可为多个）以空格分隔。
- 指令块可由名字（如 `upstream` 名字为 `thwp`），也可没名字（`server`）。
- `include` 可以组合其他配置文件。

##### http 指令块

- `http {}` 内的指令都由 http 模块解析执行。
- `upstream` 表示上游服务，当 http 需要和 Apache 等交互时可使用。

##### Nginx.conf

> [!note] 核心配置项（按原文列点）
> - Worker 进程的启动用户，默认为 **`nobody`**。
> - Worker 进程数（`worker_processes`）。
> - 日志级别。
> - 日志配置（路径、参数；级别不配置默认 `info`）。
> - Nginx master pid 文件路径（不配置用 Makefile 时的配置，启动时写入 pid）。
> - 每个 worker 进程允许连接的**最大连接数**（`worker_connections`）。
> - `include` 导入外部文件（如同级目录 `mime.types`）。
> - 可接收的 MIME；`default_type` 默认 MIME 类型。
> - `access_log` 配置；`log_format` 是日志格式（`main` 为格式名），其中 `$` 引入 Nginx 自带变量：
>   | 变量 | 含义 |
>   |---|---|
>   | `$remote_addr` | 客户端 ip |
>   | `$remote_user` | 远程客户端用户名，一般为 `-` |
>   | `$time_local` | 时间和时区 |
>   | `$request` | 请求的 url 以及 method |
>   | `$status` | 响应状态码 |
>   | `$body_bytes_send` | 响应客户端内容字节数 |
>   | `$http_referer` | 用户从哪个链接跳转过来 |
>   | `$http_user_agent` | 用户所用代理（一般是浏览器） |
>   | `$http_x_forwarded_for` | 通过代理服务器记录客户端 ip |
> - `sendfile`：高效文件传输，提升性能；启用后才能用 `tcp_nopush`（数据累积一定大小才发送，提效）。
> - `keepalive_timeout`：限制 keepAlive 超时，保证多次请求不重复建连，节约资源。
> - `gzip`：开启压缩。

> [!note] Nginx location 匹配 & alias
> - Nginx location 匹配规则按前缀/正则等优先级。
> - 可用 `alias` 防止浏览器知道静态资源实际服务器路径名（如用 `host/static/...` 访问而不是 `host/imooc/...`）。

#### Nginx 命令行及演示：重载、热部署、日志切割

- `-s reload`：重载配置文件。

##### 热部署

> [!note] 热部署流程
> 用新版本直接替换旧版本 Nginx：
> 1. 备份现有 Nginx 目录与二进制进程文件。
> 2. 将新版本 nginx 复制并替换老版本。
> 3. 向正在运行的 nginx master 发送信号告知热部署 → 启动新 nginx master，同时老 master 仍存在，平滑过渡已有请求；新请求直接进入新 master。
> 4. 向老 master 发送信号让其优雅关闭所有 worker（老 worker 消失 = 请求已全部切到新 master），但**老 master 仍不自动退出**——以便新版本出错时直接回退到老 master，用 `-s reload` 重新加载配置启动 worker。

##### 日志切割

> [!note] 步骤
> 1. 需要切割已存在的日志文件 → 备份。
> 2. 执行命令，日志文件重新开始写入。
> 3. 方法二（自动）：上面是手动切割，可加入**定时任务自动切割**。

#### 用 Nginx 搭建一个可用的静态资源 Web 服务器

##### 基本配置

- 在 nginx 目录下放带静态 html 的文件夹 `dlib`。
- 在 `conf/nginx.conf` 启动一个 HTTP 服务：`listen` 监听端口；`location /` 所有 url 请求都访问该 location 配置；`alias` 表示 url 后缀与文件目录后缀一致；重载配置后可访问。

##### 打开 gzip 压缩文本文件

- `gzip on` 打开；`min_length` 小于多少字节不压缩；`comp_level` 压缩级别。

##### 共享文件

- `autoindex`：访问 html 时不显示具体 URL 而是显示文件列表。

##### 限制访问速度

- 例：`limit_rate` 每秒传输 1K 字节到客户端 → 访问页面明显变慢。

##### 记录访问日志

- 定义日志格式 `main`，按 main 格式将 log 记录到指定位置；每行即 main 中定义的格式内容。

#### 用 Nginx 搭建一个具备缓存功能的反向代理服务

- Nginx 作为负载均衡把请求转发到上游服务器。

##### 将上个实例中的静态 web 服务器变更为上游服务器

- 修改 `nginx.conf`，把 `listen` 端口前加 `127.0.0.1`（仅本机进程可访问，通常对公网不提供访问）；停止并重开 nginx → 原地址无法再被外部访问。

##### 搭建反向代理

- 配置上游服务（`local` 为命名）；定义反向代理域名并用 `proxy_pass` 转发到 `local`。
- `proxy_set_header X-Real-IP`：新增 header 值为客户端 ip 并转发给上游。
- `proxy_set_header Host`：新增 header 值为客户端访问的域名并转发给上游。

##### 配置缓存

- `proxy_cache`：使用上面 `keys_zone` 定义的缓存配置。
- `proxy_cache_key`：同一用户访问相同 url 且参数相同则使用缓存。
- `proxy_cache_valid`：指定对应 http 状态的缓存时间（下例 `1d`）。

#### Nginx 的请求处理流程

> [!info] 建议复习原书图表：Nginx 请求处理阶段图
> 核心结论：**请求在 Nginx 内经过"建立连接 → 读取 → 解析 → 处理 → 响应"各阶段，全部抽象为读写 Socket 事件**，由事件驱动循环统一调度。

#### Nginx 的进程结构

> [!note] 核心要点
> - 用**多进程而非多线程**：多线程下某线程错误可能拖垮整个进程，多进程更利于高可用。
> - Master 模块不允许加入第三方模块。
> - `Cache Loader` 和 `Cache Manager` 是 Nginx 作为反向代理时管理缓存的。
> - 进程间通信使用**共享内存**。
> - 事件驱动下希望 worker 数与 CPU 核数一致，并将 worker 绑定到每个 CPU 以更好利用缓存。

#### Nginx 的进程结构实例演示

- worker 和 cache manager 都是 master 进程（例 pid 9170）的子进程。
- `-s reload` 会让老 worker / cache manager 子进程退出，生成新子进程。
- 杀死一个子进程后，master 会重新拉起新子进程。

#### 使用信号管理 Nginx 的父子进程

> [!note] 信号对照
> - 1. master 监控子进程 `CHLD` 信号（子进程终止时 OS 发 CHLD，父进程重新拉起）。
>   | 信号 | 行为 |
>   |---|---|
>   | `TERM`, `INT` | 立刻停止进程 |
>   | `QUIT` | 优雅停止（直到请求处理完） |
>   | `HUP` | 重新加载配置 |
>   | `USR1` | 重新打开日志文件 |
> - 2. worker 也能收上述信号，但一般向 master 发，由 master 转发给 worker。
> - 3. 启动后 master pid 记录在 `logs/nginx.pid`，后续命令都从该文件取 pid 执行。

#### reload 重载配置文件的真相

- **无需在 reload 前用 `-t` 校验语法**，因为 reload 本身就会执行校验。
- 启动新的 worker（黄色）时会启动一个**定时器监控老的子进程**，一旦超时强制退出。

#### 热升级的完整流程

- 新 master 是老 master 的子进程（黄色向蓝色过渡）；老 master 保留以便回滚。

#### 优雅地关闭 worker 进程

- `nginx -s quit`：优雅关闭；`nginx -s stop`：立即关闭。
- 优雅关闭针对 HTTP 请求；对 TCP / WebSocket，Nginx 无法识别客户端是否还有后续报文（TCP 不知道有多少报文），因此不好优雅处理。

#### 网络收发与 Nginx 事件间的对应关系

- 传输层 TCP，每收到一个 TCP 报文就是一个网络事件。

#### Nginx 的事件驱动模型

> [!note] 五步循环
> 1. `wait for events on connections`：nginx 打开 80/443 端口等待事件，对应 `epoll_wait`，此时处于 sleep。
> 2. OS 收到 TCP 握手完成，通知 `epoll_wait` 唤醒 nginx，把事件放进事件队列。
> 3. 进入事件处理。
> 4. 处理时可能产生新事件，重新加入队列。
> 5. 所有事件处理完，回到 `wait for events`。

#### epoll 的优劣及原理

> [!note] 核心要点
> - 假设 100w 并发连接：每次等待期间能处理的活跃请求有限（几百个），总连接虽大但活跃少。
> - `select` / `poll` 会扫描全部 100w 连接让 OS 判断哪些有事件 → 很慢。
> - **epoll 把"活跃连接"和"总并发连接"分开**，活跃连接放在链表中，只处理活跃的。

#### Nginx 的请求切换

> [!note] 核心要点
> - 传统"一线程一连接"：请求不满足时切换线程，每次切换约 **5 微秒**，并发增大后切换开销指数上涨。
> - Nginx 单线程处理多连接：用户态直接切到下一个请求，**无切换消耗**；尽量把每个请求的时间片用满再切。
> - 每个 worker 用 epoll 可处理 **6–8w 个请求**；worker 通过**抢占锁**处理请求。

#### Nginx 为什么快到根本停不下来？

##### Nginx 的进程模型

- ① 多进程：一个 Master + 多个 Worker。
- ② Master：管理 Worker（接收外部信号、对内转发信号、监控 Worker 状态，异常终止自动重启）。
- ③ Worker：彼此平等，实际处理网络请求；数量一般设为 **CPU 核数**（避免过多竞争 CPU、减少上下文切换）。

##### Nginx 高性能、高并发

- 采用**多进程 + 异步非阻塞（IO 多路复用 epoll）**。

##### Nginx 的事件处理模型

> [!info] 建议复习原书图表：事件处理模型图
> 核心结论：**同步非阻塞 + epoll 把"等待 IO"的时间让给其他请求**，单 worker 即可扛数万并发。

##### Nginx vs Apache

| 维度 | Nginx | Apache |
|---|---|---|
| IO 模型 | 多路复用 epoll（freebsd 上 kqueue） | 阻塞 + 多进程/多线程 |
| 特点 | 高性能、高并发、占用资源少 | 更稳定、Bug 少、模块更丰富 |

##### Nginx 最大连接数

> [!note] 计算公式
> - 单 worker 连接数上限 = `worker_connections`（受 `nofile` / `ulimit -n` 限制）。
> - **作为通用服务器**：最大连接数 = `worker_processes × worker_connections`。
> - **作为反向代理**：最大连接数 = `(worker_processes × worker_connections) / 2`（因为要同时建"客户端连"和"后端连"两条连接）。

#### Nginx 跨域支持

- Nginx 可在入口层统一配置 CORS 解决跨域（呼应 01 章后端跨域配置）。

#### Nginx 防盗链

- 保证其他站点无法引用本站静态资源；若请求域名与 `*.imooc.com` 不匹配，返回 404。

#### Nginx 的模块化体系

- Core 模块分离出两个主体模块：`http` 和 `mail`，以及其他模块。

#### Nginx 的集群负载均衡解析

- Nginx 做负载均衡时，后台服务器称为 **`upstream`**。

##### 四层负载均衡

- 基于 `IP + port`（TCP/IP），只转发不处理；**Nginx 在 1.9 后支持四层负载均衡**。

##### 七层负载均衡

- 根据 HTTP 协议负载均衡，适用于 web 服务器（tomcat）；不仅转发也**处理请求**（如处理静态文件访问）。

##### DNS 地域负载均衡

- DNS 根据地域分配 ip 去连接。

##### Nginx 集群配置

- `upstream` 定义上游服务器；定义新 `server` 监听 80、域名 `www.tomcats.com`；`proxy_pass` 指向上游集群。
- 上述方式默认是**轮询**负载均衡。

###### 带权重的负载均衡配置

- 在 `server` 后加 `weight` 设置权重（权重越大分配越多）。

###### 负载均衡 ip_hash

> [!warning] ip_hash 注意点
> - `ip_hash` 保证用户请求落到**固定**上游服务器（前提是用户 ip 未变）。
> - **不能把后台服务器直接移除，只能标记 `down`**；若直接删除，当前 ip 的 hash 值会变，导致重定向到其他 server。
> - 原文实测观察：若把 `server_name` 配成 nginx 机器 ip，3 台虚拟机通过 `192.168.56.111:80` 访问都只定位到同一台下游——因为 **Nginx 的 ip_hash 按 ip 前 3 段 hash**，虚拟机前 3 段相同，故路由到同机（原文标注"似乎和根据客户端 ip 的 hash 定位到不同下游服务器的策略冲突"）。

###### 负载均衡 URL_HASH

- 根据每次请求的 url 地址 hash 后访问固定节点；用 `hash $request_uri` 配置。

###### 负载均衡 Least_conn

- 根据**最少连接数**选择上游服务器。

#### Upstream 指令参数

##### Max_conns

- 限制每台 server 的连接数，保护避免过载，可起**限流**作用；使用共享内存时每个 worker 都对该参数生效。

##### slow_start

- 一段时间内让该服务器权重**逐渐**达到配置（平滑加入集群）；**必须和有权重的负载均衡 + 多于一台服务器**同时使用。

##### down、backup

- `down`：标记节点不可用。
- `backup`：备用机，仅其他服务器都宕机后才加入集群被访问。
- **`backup` 参数不能用在 `hash` 和 `random` 负载均衡中**。

##### max_fails、fail_timeout

- `max_fails`：失败几次则标记 server 宕机、剔出上游。
- `fail_timeout`：失败的重试时间。

##### Keepalived 提高吞吐量

- `keepalived`：设置长连接处理数量，减少连接数。
- `proxy_http_version`：设长连接 http 版本为 **1.1**。
- `proxy_set_header`：清除 `connection` header 信息。

#### 缓存

- 用户访问：利用浏览器缓存静态资源。
- 内网访问：上游含静态资源，可缓存到 nginx 端避免每次回源。

##### 控制浏览器缓存

- `expires` 设缓存时间后，响应头出现 `cache-control` 和 `expires`（相对/绝对时间）。

##### Nginx 的反向代理缓存

- 启用后访问返回 **304**，配置缓存目录出现缓存数据；`inactive` 过期后缓存目录自动清空。

#### 动静分离的方式

##### CDN

- 静态资源部署在第三方，访问时按地域选最近 CDN。

##### Nginx

- 按域名经 nginx 反向代理找上游静态服务器集群获取静态资源。

##### 动态分离的问题

> [!note] 原文单列"动态分离的问题"小节，但语料此处缺失具体论述，仅保留小节标题。

#### Nginx 高可用

- 单机 Nginx 高可用只有一台机器可用，使用 **Keepalived** 实现高可用。

### Keepalive

> [!abstract] 本节主线
> Keepalived 是 Linux 下轻量级高可用方案，基于 **VRRP** 协议让多台 Nginx 组成"虚拟路由组"，用**虚拟 IP（VIP）** 漂移实现主备/双主，消除 Nginx 单点。

#### 概念

- Keepalived = Linux 下轻量级高可用解决方案。

#### VRRP

> [!note] 协议要点
> 1. 多个 Nginx 通过虚拟 ip 组成路由器组，含 master 和 backup。
> 2. 虚拟路由示意：
>    ① VRRP 把局域网一组路由器划为备份组，用 VRID 标识；虚拟路由器有**虚拟 IP + 虚拟 MAC**，外在同物理路由；主机把虚拟 IP 设为默认网关与之通信。
>    ② 虚拟路由器工作在实际物理路由之上，含一个 Master + 多个 Backup；Master 正常时主机经它对外通信；Master 故障 Backup 选举新 Master 接替转发。
> 3. 工作流程：(1) 按优先级选举 Master，发免费 ARP 通告虚拟 MAC；(2) Master 周期发 VRRP 报文公布配置/状态；(3) Master 故障 Backup 按优先级重选；(4) 状态切换时新 Master 发携带虚拟 MAC/IP 的 ARP 更新主机；(5) Backup 优先级高于 Master 时，由**抢占/非抢占**方式决定是否重选。
> - **VRRP 优先级取值范围 0–255，数值越大优先级越高**。

#### Keepalive 双机主备原理

- 初始虚拟 ip 绑定主 nginx；主挂后绑定到备份 nginx；**两个主备节点配置必须一致**。

#### 安装

```bash
./configure --prefix=/usr/local/keepalived --sysconf=/etc
make && make install
```

- 查找安装路径。

#### 配置文件

- 路径：`/etc/keepalived/keepalived.conf`。
- 启动后 `ip addr` 可见网卡多出一个 ip（与原 ip 同网段，即 `192.168.56.xxx`）。
- 作为系统服务：
  ```bash
  cp init.d/keepalived /etc/init.d/
  cp sysconfig/keepalived /etc/sysconfig/
  systemctl daemon-reload
  systemctl start keepalived
  ```

#### 实现双机主备

- 两台机器 A(master) / B(backup)，nginx 配置相同且都已启动，分别装 keepalived 并配置（差异仅在 state/priority）。
- 用 keepalived 的 `virtual_ipaddress` 访问 nginx 主页 → 显示 master 的 nginx。
- 停掉 master 的 keepalived，再访问同一虚拟 ip → 显示 backup 的 nginx。

#### Nginx 重启，实现 7*24 不间断服务

> [!warning] 易错点
> 若 master 节点 nginx down，但 master 的 keepalived 仍会把流量导到 master 的 nginx → 出现**宕机**。需**写脚本**检测 nginx 存活，nginx 挂时自动停掉本机 keepalived 让 VIP 漂走。

#### keepalived 双主热备原理

- 双机主备导致备机在主机可用时一直闲置（资源浪费）；双主热备让两个 nginx 各对应**两个不同虚拟 ip**，通过 DNS 轮询这两个虚拟 ip。

##### 实现

- A、B 的 `keepalived.conf` 各加配置：A 是 `VI_1` 的 master、同时是 `VI_2` 的 backup；B 反之。
- 测试：两个虚拟 ip（222 和 223）访问；停掉 master 上的 keepalived → 访问 master 的虚拟 ip 会落到 backup（backup 的 `ip addr` 多出 222 这个 ip 绑定）。

### LVS

> [!abstract] 本节主线
> LVS 是**四层（IP + port）**负载均衡，性能高于 Nginx 七层；后端真实服务器响应**直接返回客户端**（DR/TUN 模式），不经 LVS 中转，效率更高。常与 Nginx 搭配（LVS 四层在前，Nginx 七层在后）。

- 官网：<www.linux-vs.org/index.html>
- 是四层负载均衡（ip + port）。

#### 为什么使用 LVS + Nginx

> [!note] 核心要点
> 1. Nginx 七层效率没有 LVS 四层高。
> 2. LVS 可直接将真实服务器响应给请求端，无需像 Nginx 那样处理响应 → 效率进一步提升。
> 3. 用 `ipvs` 虚拟出虚拟 ip，用户经虚拟 ip 到达 LVS 再做负载均衡。

#### LVS 原理

> [!note] 数据走向
> 1. LVS 由**用户空间 `ipvsadm`** 和**内核空间 `IPVS`** 组成：ipvsadm 定义规则，IPVS 按规则工作。
> 2. ① 客户端请求到达负载均衡器内核空间 → 先到 `PREROUTING` 链。
>    ② 内核发现目的地址是本机 → 送往 `INPUT` 链。
>    ③ IPVS 工作在 `INPUT` 链：若目的地址/端口**不在规则里** → 经 INPUT 送用户空间进程；**在规则里** → 修改目的地址为预定义后端服务器，送往 `POSTROUTING` 链。
>    ④ 最终经 `POSTROUTING` 发往后端服务器。

##### LVS 模式之 NAT

- 类似 Nginx：LVS 在公网，real server 在企业内网。

##### LVS 模式之 TUN

- real server 必须有网卡用于建立隧道；响应**不经过 LVS**（压力大降），下行流量大；缺点 real server 须暴露公网。

##### LVS 模式之 DR

- real server 不在公网，通过 router 返回公网；router 也是用虚拟 ip 构建。

#### 搭建 LVS

- `DIP` / `RIP`（D=路由，R=真实服务器）都是内网 IP；`VIP` 是虚拟 IP（用户访问用）。
- 构建三台绑定 VIP 的虚拟机。

##### 手动修改添加虚拟 ip

1. 三台节点关闭网络配置管理器（避免与网络接口冲突）。
2. 进入网卡配置目录。
3. copy 网卡配置 `ifcfg-ens33` 保存为新文件，创建网卡子接口。
4. `vim` 修改子接口：名称一致、ip 改为虚拟 ip、删无用项。
5. `ip addr` 查看（未生效）。
6. 重启 network 服务生效 → 多出配置的虚拟 ip。
7. 同理给另两台 nginx 虚拟机加虚拟 ip。

##### ARP 响应用户请求

1. ARP 两种配置，需求只用其中一种（只访问虚拟 ip 的才处理）。
2. 进行 ARP 配置（拷贝内容进配置文件，保存刷新）；另两台同配。
3. 两台 nginx 虚拟机配置：加 host 路由接收数据报文交 `lo:1` 处理。
4. 命令重启失效 → 追加到开机启动配置。

#### Ipvsadm 集群管理工具

```bash
# 1. 安装 ipvsadm；2. 查看版本
# 3. 创建虚拟 IP 为 192.168.1.150 的集群
# 4. 为集群添加 nginx 真实 IP（-g 表示 DR 模式）
# 5. 修改 host 执行虚拟 ip → 访问到其中一个真实 Nginx
```

> [!warning] 易错点
> 反复刷新总连到同一台（171）机器：因 LVS **持久化连接 timeout 默认无限**，需改 timeout（如 5 秒）；改后仍连 171 是因 **tcp 超时时间**也影响，需一并调整。

### KeepAlive + LVS 高可用

> [!note] 完整流程
> 1. 用 LVS 做负载均衡/高可用分发流量。
> 2. 但 LVS 有**单点故障** → 加一台 LVS 备份机，用 Keepalived 管理。
> 3. 主 LVS 配置 `/etc/keepalived/keepalived.conf`：`virtual_ipaddress` 改为主 LVS 虚拟 IP；配置集群地址；设置 Nginx 真实服务器；设置健康检测（两个不同 real server）。
> 4. 用 `-C` 清除已有 LVS 规则，`-Ln` 检查已清除。
> 5. 重启 keepalived 让新 LVS 规则生效 → 持久化过期后轮询。
> 6. 备机拷贝 master 配置修改：`id` 改另一个值；`state` 由 `MASTER` 改 `BACKUP`；`priority` 由 100 改 **50**。
> 7. 清空当前 LVS 规则 → 重启 keepalive 导入新规则。
> 8. 测试：停 master 的 keepalive → 虚拟 ip `192.168.1.150` 在 `ens33` 上消失，在备机出现 → 页面访问正常。

### Redis

> [!abstract] 本节主线
> 用 Redis 做**缓存**削减数据库压力，并支持**主从复制（读写分离）/ Sentinel（高可用哨兵）/ Cluster（分片集群）**三种形态；同时通过缓存空值解决缓存穿透，用 pipeline/mget 做批量。

#### 主从复制高可用 Redis 集群

- 需要缓存来减少数据库压力。

#### 安装 Redis

- 官网 <http://redis.io>；下载解压，用 `make` 安装（前需装 `gcc-c++`）。
- 进入 `utils`，拷贝 redis init script 到 `etc/init.d`；拷贝 `redis.conf` 到自建目录。
- 修改 `redis.conf`：后台运行、配置工作目录、允许外部访问、设置密码、默认端口（可改）、pidfile。
- 修改 `/etc/init.d/redis_init_script` 把 conf 目录配进去；给脚本加权限；启动；设开机启动。

#### Redis 命令行客户端基本使用

1. 未授权 → 命令失败。
2. 密码在 `redis.conf` 中，用 `auth` 授权。
3. 外部直接调用无需进入 `redis-cli` 内部。
4. 关闭 redis 需认证：在 `redis_init_script` 脚本把密码加入再执行。

#### Spring Boot 整合 Redis

1. 父 pom 增加依赖 → 全局 `install`。
2. 修改 `application.yml`（配置在 `spring` 节点下）。
3. 操作 redis：`opsForValue()` 操作 string。
4. 可视化工具 **Redis Desktop Manager**。
5. `RedisTemplate` 默认用 **JDK 序列化**，查看时乱码 → 替换方案（如 `StringRedisTemplate` / JSON 序列化）。

#### 搭建 Redis 主从复制（读写分离）

> [!note] 步骤
> 1. 当前三台节点都是 master。
> 2. 修改后两台的 `redis.conf` 作为 slave：`replicaof` 配主节点 ip/端口；配 master 密码；设从节点只读。
> 3. 删除本身的 aof / rdb 文件 → 重启后从主节点重新同步。
> 4. 查询数据从主节点同步来；`info` 显示当前角色是 slave，master 信息多出一个 slave。
> 5. 另两台同样操作。
> 6. 测试关 master → 剩余两 slave 仍是 slave；恢复 master → 仍可连成集群。

#### Redis Sentinel

> [!note] 配置与机制
> 1. 拷贝哨兵文件，配置 `sentinel.conf`：
>    - 保护模式改 `no`（否则只能内网）。
>    - 默认 `port`；`daemonize yes` 后台运行；定制 `logfile` / `dir`。
>    - 定制 master 昵称（如 `imooc-master`）+ 内网 ip/端口 + **`quorum`**（判断客观下线的哨兵数量）。
>    - 配 master 已设密码（用刚才昵称）。
>    - `down-after-milliseconds` 默认 **30000**（毫秒）判主观下线。
>    - **`parallel-syncs`**：failover 时最多多少 slave 同时对新 master 同步；值越小 failover 越久，但越大意味着越多 slave 因 replication 不可用；**设为 1 保证每次只有一个 slave 不可用**。
> 2. 把哨兵文件拷贝到另两个 redis 节点；分别启动 sentinel。
> 3. failover：停 master → 观察 sentinel 日志；恢复原 master → 日志显示它变成 **slave** 而非 master。

#### Spring Boot 集成 Redis 哨兵

- `application.yml` 中配置哨兵：注释掉单机配置，`master` 是 redis 主节点昵称，`node` 是三个哨兵所在节点 ip 和 port。

#### Redis 集群

> [!note] 步骤
> 1. **三主三从**集群，客户端连任意 master 即可读写。
> 2. `redis.conf` 启用 `cluster`；节点信息由 redis 自动维护（只需启用）；设主备切换时间；`aof` 开 `yes`。
> 3. 删除 working dir 中文件（否则构建集群报错）。
> 4. 启动配置的节点；另 5 台重复。
> 5. `redis-cli --cluster create` 后参数为 6 台 redis ip 和端口，`--cluster-replicas 1` 表示 1 主 1 从（N 个从则配 N）。
> 6. 检查集群中任意节点。

#### Spring Boot 整合 Redis 集群

- 集群配置下**无需加 database 配置**。
- 经 redis controller 设值；key 如 `email` 落在某节点（如 203），`get email` 因**集群分片**客户端自动连接正确节点（如 201）。

#### 缓存穿透以及 Redis 解决方案

> [!warning] 场景与解法
> - 场景：外部用**非法数据**请求，DB 中不存在 → list 为空 → 不写缓存 → 下次同样非法数据仍命中 DB = **缓存穿透**。
> - 解决：对不存在的 key 也 `set` **空值缓存**（带 timeout），让非法请求也走缓存。

#### Redis multiGet / 批量查询

1. 命令行 `mget`。
2. Java 代码 `multiGet`。
3. 除 `mget`，还可用 **Redis 管道（pipeline）**：一次连接完成大多数 key 操作，免去重复建连；比 `mget` 优势是支持的 key 不止 string（可为 object 等）。

## 03 会话管理、单点登录与消息中间件

> [!abstract] 本节主线
> 从「单机会话」走向「分布式会话」：用 [[Redis]] 存 token 实现用户会话；用 **CAS单点登录** 解决跨顶级域名的 SSO；用 **FastDFS** 做分布式文件存储；再进入消息中间件 [[RabbitMQ]] / [[Kafka]] 与 **分布式锁**、**幂等性** 等并发控制。

### 会话管理

#### 实现 Redis 用户会话

> [!note] 注册流程（核心步骤）
> 1. 前端注册的用户数据先存入数据库。
> 2. 用 `UUID` 生成 Redis 用户会话 token；用 `BeanUtils.copyProperties` 把注册实体拷贝到 `UserVO`，并把 token `set` 进去。
> 3. 将 `userVO` 转为 JSON，通过 **Cookie** 返回给浏览器。
> 4. Redis 中按 userId 存一份 token 映射，登录 / Cookie 读取时比对。

> [!tip] 会话三态
> - 注册前：无会话
> - 注册后：DB + Redis 各一份
> - Redis 中：以 userId 为 key 存 userToken

> [!warning] 易错点
> 1. 登录 controller 需实现与注册**相同**的 token 写入逻辑，否则登录态取不到。
> 2. logout 必须**清除 Redis 中的会话信息**，否则 token 仍有效（安全隐患）。

#### Spring Session 用户会话

> [!note] 步骤
> 1. 父 pom 增加 Spring Session 依赖 → `mvn install`。
> 2. 启动若报 `ClassNotFound`：需额外导入 `spring-security`。
> 3. `application.yml` 在 `spring` 节点下配置 `spring.session.store-type=redis`，表示 session 存于 [[Redis]]。
> 4. 启用 Spring Session（加对应 `@Enable...` 注解）。
> 5. 使用方式与 `HttpSession` 类似。
> 6. 启动后 Redis 会默认生成若干键值；访问 `setSession` 接口时 Spring Security 强制要求登录，默认用户名 `user`、密码在控制台日志。
> 7. 登录成功后 Redis 多出一对键值（如 `userInfo`，对应 `session.setAttribute("userInfo","new user")`）。
> 8. 移除默认登录：在 `@SpringBootApplication` 中 `exclude` 掉 Spring Security 自动配置，再次访问 `setSession` 不再弹登录框。

> [!warning] 局限性
> **Spring Session 只支持 Java 技术栈**；其他语言访问 Redis 中其生成的数据结构非常复杂，跨语言项目慎用。

#### 分布式会话拦截器

> [!note] Interceptor 三个方法
> - `preHandle`：访问 controller **之前**拦截。
> - `postHandle`：访问 controller **之后**、渲染视图**之前**拦截。
> - `afterCompletion`：访问 controller 之后、渲染视图**之后**拦截（原文两处写 `postHandle` 为笔误，第二个应为 `afterCompletion`）。
> - 返回 `false`：请求被驳回（校验失败）；返回 `true`：校验通过放行。

> [!tip] 注册与配置
> 1. 创建 `interceptor` 包与拦截器类。
> 2. 实现 `WebMvcConfigurer`，覆盖 `addInterceptors` 方法，将 `UserTokenInterceptor` 注册为 bean 并配置拦截路径。

> [!note] 会话拦截逻辑（preHandle 内）
> `userId` 与 `userToken` 由前端通过 **header** 传入；用 `userId` 取 Redis 中的 `userToken`，与前端传入的 `userToken` 比对——不一致说明账号可能正被异地登录，直接 `return false`。

### CAS 单点登录

> [!abstract] 适用场景
> - 顶级域名**相同**：直接用 Cookie + [[Redis]] 即可实现 SSO。
> - 顶级域名**不同**：必须借助 **CAS**（Central Authentication Service）。

> [!info] 流程图核心步骤（建议复习原书流程图）
> 第 8 步创建用户会话存于 Redis；第 9 步创建 token 与用户会话关联；第 15 步将用户会话写入 Cookie。用户再访问另一系统（如 Music）时走同一套票据校验。

#### 构建工程

> [!note] 步骤
> 1. 将前端工程部署在 **Tomcat** 中；首次访问 mtv 系统。
> 2. 前端逻辑：未登录显示登录页，已登录显示「欢迎登录」；未登录且带临时 ticket → 携带 ticket 访问 SSO 校验；未登录且无 ticket → 跳转 SSO 统一认证。
> 3. 构建后端：新建 Maven 工程，pom 依赖 service 工程，创建 `Application`、`Controller`、配置文件。

#### 跳转到登录

> [!note] 步骤
> 1. 构建登录页面。
> 2. sso 工程加入依赖。
> 3. 创建 Thymeleaf 模板目录与 `login.html`。
> 4. `application.yaml` 在 `spring` 节点下配置 Thymeleaf。
> 5. 编写登录页面代码。
> 6. 修改 `SSOController` 加入验证逻辑：MTV/Music 访问该 controller 时，前端把 CAS 回调 URL 拼到请求上；访问 MTV 首页刷新后，经 controller 跳转 SSO 的 Thymeleaf 页面并带上 MTV js 中的回调 url。

#### 用户登录与验证

> [!note] 步骤
> 在 `SSOController` 实现登录（对应流程图第 7、8 步）。
> - 不输入用户名密码直接提交 → 报错。
> - 输入正确用户名密码提交 → 仍转向该页（原文此处异常，需结合后面「创建用户会话 / 票据」逻辑才能正常跳转）。
> - 正常流程下 Redis 中已有用户会话。

#### 创建用户会话、全局门票、临时票据

> [!note] 步骤
> 1. 在 controller 方法基础上增加新逻辑：`returnUrl` 来自请求参数（前端代码传入）。
> 2. 重新登录后，可看到**全局票据**已存为 Cookie，表示在 CAS 端已登录。

#### 验证与销毁临时票据

> [!note] 步骤
> 1. 点击提交登录验证临时票据。
> 2. 跳转到目标页；前端同时发 ajax 到 `verifyTmpTicket`。
> 3. Redis 中存在 temp ticket；代码走到 `del` **销毁临时票据**。

#### 换取用户会话

> [!note] 步骤
> 1. 拿到临时票据后换取用户会话：在上方代码后继续加入逻辑，获取 Cookie value。
> 2. 验证成功返回 OK 并携带用户会话；前端进入高亮代码输出用户信息。
> 3. 再次输入登录页仍不显示用户名 → 前端有**跨域**错，需在已有 `CorsFilter` 中加入对应配置。
> 4. 修复后再次访问，Cookie 中变为**用户会话信息**（而非全局会话），代表已换回用户会话。

#### 二次登录验证全局门票

> [!note] 步骤
> 1. 仅第 4、5 部分有区别：登录时校验是否已在 CAS 登录——已登录则发临时票据并跳转，从未登录则跳 CAS 统一登录页。
> 2. 登录另一个系统 Music 后刷新页面直接进入、无需登录，Cookie 中也有用户会话。

#### 实现注销

> [!note] 步骤
> 1. 清除 Cookie，删除 CAS 全局会话与 `userTicket` 会话对应的 Redis 数据。
> 2. 在 MTV 点击退出后，`user_ticket` 少一个、`user_token` 被删。

> [!warning] 跨域注销失效
> 到 MUSIC 系统刷新仍是登录态——因为删除 Cookie 是在 `mvt.com` 域名做的，与 `music.com` **不是同一域名**，Cookie 未被清。
> **解决方案**：不去删 Cookie，改用**拦截器**——若 Redis 中会话不存在则转向登录页。

### FastDFS

> [!abstract] 定位
> **FastDFS** 是轻量级分布式文件系统，适合存图片 / 小文件。核心角色：**Tracker**（调度，相当于目录服务）与 **Storage**（实际存储，按 group/卷 组织）。

#### 架构

> [!note] 核心要点
> 1. **Tracker** 可获取数据所在的 Group 和 Node 并返回给用户，用户再去访问；Tracker 与 Storage 之间存在**心跳**。
> 2. 扩容：通过加入 Group C 中的节点进行横向扩展。
> 3. 上传过程：client → Tracker（获取可用 Storage）→ Storage（写入）→ 返回 file_id。

> [!warning] 原文缺失
> 语料中「架构」小节的具体图示与「FastDFS 上传过程」的步骤细节缺失，仅保留上述要点。

#### 安装

> [!note] 步骤
> 1. 下载地址（原文未给出具体 URL，标注缺失）。
> 2. 提前下载第三方依赖包（在该 git 仓库下，可下载最新版本）。
> 3. 使用**两台虚拟机**（Tracker 与 Storage 分离）。
> 4. 安装：解压 → 进入解压目录 → `./make.sh`（install）→ 新文件放到指定目录。
> 5. 将 `conf` 下所有配置文件拷贝到指定目录。
> 6. 在 **storage 和 tracker 两台机器**都重复上述步骤，通过修改配置文件决定本机是 tracker 还是 storage。

#### 配置 tracker 服务

> [!note] 步骤
> 1. 修改 `tracker.conf`：前两项可默认。
> 2. 修改默认的 fastdfs 工作目录，并创建工作目录。
> 3. 启动服务：`/usr/bin/fdfs_trackerd /etc/fdfs/tracker.conf start`。

#### 配置 storage 服务

> [!note] 步骤
> 1. 到另一台 storage 机器，修改 `storage.conf`：修改组名 / 卷名、工作目录（并创建）、storage path。
> 2. 配置 **tracker ip 和端口**。
> 3. 启动 storage 服务：**tracker 须比 storage 提前启动**。
> 4. 命令行测试上传：配置 client（修改工作目录并创建、改为实际 track server），使用命令上传。
> 5. 上传后返回：组名 + 远程文件名 + 访问地址（但该地址此时还访问不了，需 nginx 模块支持，额外配置）。

> [!tip] 路径对应关系
> 文件保存在 `/usr/local/fastdfs/storage/data`（存储根目录）；子目录与 `remote_file` 中的 `/00/00` 路径一致。

#### 配置 nginx fastdfs 实现文件服务器

> [!note] 步骤
> 1. 安装 **Nginx**，需与 storage **安装在同一节点**。
> 2. 解压 `fastdfs-nginx-module`。
> 3. 进入解压目录配置 `config` 文件，将其修改为实际路径；拷贝该配置文件。
> 4. 解压 nginx，`./configure` 时把 `fastdfs-nginx-module` 作为模块加入（`--add-module=...`）；`make` 后 `make install`。
> 5. 修改 `mod_fastdfs.conf`：日志文件路径（并创建）、group 名；`url_have_group_name` 默认 `false` 改为 **`true`**。
> 6. 修改 Nginx config：端口需与 storage 配置相同；`location` 配置 `/{groupname}/{虚拟路径}`，对应文件服务器虚拟主机；启动 nginx 后可访问。

#### fastdfs 整合 spring boot

> [!note] 步骤
> 1. 新建一个子工程。
> 2. 更新该工程 pom。
> 3. 配置 `application.yml`。
> 4. 创建上传文件的 service 接口。
> 5. 构建 service 实现类；新建 controller 调用 service，拿到上传文件后存入 fastdfs。
> 6. 前端上传 → 查看后端日志上传成功 → 将返回路径拼在 nginx fastdfs 地址上。
> 7. 创建 `file.properties`（图片服务地址）；写配置类通过配置类拼为完整 path（`finalUserFaceUrl`）并存入数据库，用 Cookie 写回。
> 8. 浏览器重新上传后数据库中可见记录。

### Rabbit MQ

#### RabbitMQ 简介

> [!info] 原文此处缺失
> 语料中「RabbitMQ 简介」「Rabbit 高性能原因」两小节无正文，仅留标题。结论性要点见下方 AMQP 与集群架构部分。

#### Rabbit 高性能原因

> [!info] 原文此处缺失
> 同上为标题占位，无正文。可结合「AMQP 模型」「镜像队列」理解其基于 Erlang VM 与异步 I/O 的并发模型。

#### AMQP

> [!note] 定义
> AMQP（Advanced Message Queuing Protocol，高级消息队列协议）是一个网络协议，支持符合要求的客户端应用与消息中间件代理（broker）之间通信。

##### 模型简介

> [!note] 工作过程（AMQP 0-9-1）
> 1. 消息（message）由**发布者（publisher）**发给**交换机（exchange）**。
> 2. 交换机按路由规则将消息分发给绑定的**队列（queue）**。
> 3. 代理将消息投递给订阅了该队列的**消费者（consumer）**，或消费者自行获取。
> - ① 发布者可指定消息属性（message meta-data），部分属性对 broker 透明、仅供应用使用。
> - ② **消息确认（acknowledgements）**：消息投递给消费者后，消费者通知 broker（自动或手动）；启用确认后，broker 在收到 ack 前不会从队列删除消息。
> - ③ 队列、交换机、绑定统称为 **AMQP 实体（AMQP entities）**。

##### 交换机（Exchange）和交换机类型

> [!note] 核心要点
> - 交换机用何种路由算法由**类型**和**绑定（bindings）**规则决定；可路由给一个或零个队列。
> - 两种状态：**持久（durable）** / **暂存（transient）**；持久化交换机在 broker 重启后依旧存在。
> - Exchange 与队列是**多对多**关系；生产环境推荐一个 Exchange 对应多个队列，尽量不用多 exchange 对应一个队列。
> - 不推荐在代码中声明 exchange/queue/绑定，最好在控制台声明、代码直接使用；若非要在代码声明，必须**生产端和消费端都声明**，否则启动报错。

> [!note] Exchange 属性
> - `Type`：direct / topic / fanout / headers
> - `Durability`：是否持久化，默认 `true`
> - `Auto Delete`：最后一个绑定队列删除后自动删除该 Exchange
> - `Internal`：是否仅供 RabbitMQ 内部使用，默认 `false`
> - `Arguments`：扩展参数；`Name`：交换机名称

##### 默认 Exchange

> [!note] 特点
> 默认交换机是消息代理预声明、无名（空字符串）的 **direct exchange**；每个新建队列会自动绑定到它，路由键 = 队列名。
> direct 模式的 `routingKey` **不允许通配符**，必须完全匹配。

##### 直连 Exchange

> [!note] 要点
> 1. 队列绑定到交换机时赋予一个路由键 R；携带路由键 R 的消息被路由到绑定值同为 R 的队列（单播路由）。
> 2. 常用来循环分发任务给多个 worker；**负载均衡发生在消费者之间，而非队列之间**。
> 3. 先启动消费者（创建 Exchange/队列/绑定），再启动生产者；否则生产者因找不到 Exchange/队列报错。实际项目中两端都写好创建代码。

##### 扇型 Exchange

> [!note] 要点
> 1. 将消息路由给绑定到它的**所有队列**，忽略路由键（广播路由）。
> 2. 不处理路由键，只需把队列绑定到 Exchange。
> 3. 转发速度：**fanout 最快 > direct 次之 > topic 最慢**。

##### 主题 Exchange

> [!note] 要点
> 1. 通过消息路由键与队列绑定模式的匹配，将消息路由到一个或多个队列（多播路由）。
> 2. 模糊匹配通配符：`#` 匹配**一个或多**个词；`*` 匹配**一个**词。
>    - `log.#` 能匹配 `log.info.abc` 和 `log.warn`
>    - `log.*` 只能匹配 `log.warn`，不能匹配 `log.info.abc`
> 3. 消费者 2 执行前需在控制台先对 exchange/queue 解绑，否则受消费者 1 绑定关系影响。

##### 头 Exchange

> [!note] 要点
> 1. 当路由涉及多个属性时，用消息头比路由键更易表达；通过判断消息头值是否与绑定匹配确立路由规则。
> 2. 绑定队列到头交换机，使用多个用于匹配的头（header）。
> 3. `x-match=all`：消费者参数需**全部满足**才收下消息；`x-match=any`：**任意匹配一个**参数即可。

#### RabbitMQ 架构

> [!note] 要点
> - 发消息需带上 **routing key**，exchange 据此把消息发到对应队列。
> - 选型：见下「四种集群架构」。

#### Rabbit MQ 四种集群架构

##### 主备模式

> [!note] 要点
> 1. 使用 **HaProxy** 做路由。
> 2. 主节点 down 掉，备份节点自动升级为主节点。
> 3. 需配置 HAProxy。

##### 远程模式

> [!note] 要点
> 1. 使用较少（配置复杂）。
> 2. 适用场景：如 `Gaoleta warehouse` 负载过高，将订单转发给 `Carpinteria warehouse` 处理——先进入 exchange，负载正常则分发正常队列；过高则分发 backup 队列，backup 队列通过 **shovel** 与另一数据中心的 exchange 建立联系进行数据复制，在远端消费。

##### 镜像模式

> [!note] 要点
> 使用 **keepalived** 对 HAProxy 做双活。
> 缺点：横向扩展支持不好——每增加一个 RabbitMQ 就多一份数据要同步，**吞吐量下降**。

##### 多活模式

> [!note] 要点
> 与远程模式类似，优势是**无需手动改配置文件，有控制台**。

#### 搭建 Rabbit MQ 镜像队列模式

> [!note] 端口与组件
> - `4369` (epmd) / `25672` (Erlang distribution)：Epmd = Erlang Port Mapper Daemon，相当于 Erlang 集群的 DNS，绑定 4369。
> - `5672` / `5671`：AMQP 0-9-1（无 / 有 TLS）。
> - `15672`：management 插件 Web 界面（默认账号密码均为 `guest`；RabbitMQ 3.0 前默认端口 55672）。

##### cluster

> [!note] 步骤
> 1. 设置 hostname（**RabbitMQ 启动后严禁随意改主机名**，否则服务异常）。
> 2. 防火墙配置。
> 3. selinux 配置。
> 4. 安装：将一台主机的 `.erlang.cookie` 拷贝到其他两台——该 cookie 相当于密钥令牌，集群节点需交换令牌相互认证，故**所有节点 cookie 必须相同**，否则 `Authentication Fail`。
> 5. 配置镜像队列；集群关闭与重启；退出集群。

##### haproxy 安装和配置

> [!note] 步骤
> 1. 安装 HAProxy。
> 2. 配置 HAProxy（做 RabbitMQ 集群的负载路由）。

#### Hello, World

> [!note] 步骤
> 1. 创建 pom 工程，引入 Java 客户端依赖。
> 2. 创建生产者 `Send.java`。
> 3. 创建消费者 `Rec.java`。

#### Rabbit MQ 整合 Spring Boot 2.x

##### 创建生产端模块

> [!note] 步骤
> 1. pom 依赖：除 Spring Boot web 外，引入 Rabbit MQ 依赖。
> 2. 加入 `application.properties` 及 Spring / Jackson 相关依赖。

##### 创建发送者

> [!note] 要点
> - 发送成功后的回调：`ConfirmCallback`。
> - 发送方法：构建 `ConfirmCallback` 对象，通过 `setConfirmCallback` 加入。
> - `CorrelationData` 表示消息唯一 ID。

##### 创建消费端模块

> [!note] 要点
> 1. 拷贝生产模块，改 `application.properties`，删除 producer 部分配置，加入 consumer 配置；端口改为与 producer 不同。
> 2. 用 `@QueueBinding`、`@Queue`、`@Exchange` 配置需监听的队列、exchange 及路由 key；在 `onMessage` 中消费。
> 3. 因 `application.properties` 配置**手动签收**，代码中需 `ack`。

> [!warning] ACK 实验现象
> - 只发消息、未启动 consumer → 队列里有 1 条消息。
> - 启动 consumer 但把 ACK 代码注释掉 → 消息变 `unacked`。
> - 打开 ack 再启动 consumer → `unacked` 消息被消费掉。

#### RabbitMQ 基础组件封装

##### 功能

> [!info] 原文此处缺失
> 「功能」小节仅留标题，无正文。

##### 创建工程

> [!note] 步骤
> 1. 创建父工程，按 `properties` 加入依赖写 pom。
> 2. 创建子工程（含定时任务，均挂在 Parent 下）。

##### Rabbit-api 工程实现

> [!note] 步骤
> 1. 构建消息对象：加 `@Data` 及 Rabbit MQ 消息相关属性，加构造方法。
> 2. 构建消息类型对象。
> 3. 构建异常类（runtime 异常）。
> 4. 创建 Message builder：建 `build` 方法；若 `topic` 为 null 抛运行时异常。
> 5. 构建发送者：`Callback` 类、`Listener` 类。

##### Rabit-core-producer 工程

> [!note] 步骤
> 1. 更新 pom；因依赖 common 工程，同步更新 common 工程 pom。
> 2. 构建自动装配：Spring 加载该工程即自动读取 `spring.factories` 完成类自动装配。
> 3. 构建发送消息的接口与实现类（核心方法 `private`）。
> 4. 考虑异步发送：加入异步队列与线程池，构造 `ThreadPoolExecutor` 其余参数；加 `public` 方法。
> 5. `message producer` 实现类。
> 6. **优化：池化 RabbitTemplate**——为不同 topic 提供不同 RabbitTemplate 实例：每个 topic 对应一个，提高发送效率，可按需定制（如各自 RoutingKey 规则）；用 `ConcurrentHashMap`（key=topic，value=RabbitTemplate）实现；`Splitter` 用于分解 `correlationData` 中的 messageId；取不到则新建。
> 7. 优化：实际发送类注入 `RabbitTemplateContainer` 替代直接注入 `@RabbitTemplate`，在 `sendKernel` 中使用。

##### Rabbit-common 工程

> [!note] 步骤
> 1. 创建 `SerializerFactory` 接口。
> 2. 创建 `Serializer` 接口。
> 3. 实现 `Serializer` 接口（用 Jackson），初始化 Jackson 属性，传入 JavaType，实现接口方法。
> 4. 实现 `SerializerFactory` 接口，用 `Serializer.createParametricType` 传入 Message 对象。
> 5. 创建 `GenericMessageConverter`，实现 Spring AMQP 的 message converter，传入 Serializer 对象，实现 `fromMessage` / `toMessage`，完成自定义 Message 与 Spring AMQP Message 互转。
> 6. 新增 `MessageConverter` 代理 `GenericMessageConverter`，进一步封装消息属性；在 `RabbitTemplateContainer` 池中引用上述 `SerializerFactory`。

##### 优化 Rabbit-api 工程

> [!note] 步骤
> 1. 实现确认消息逻辑。
> 2. 该逻辑在 `sendKernel` 中通过 `RabbitTemplateContainer` 获取 RabbitTemplate，组装时根据 `messageType` 设置 `confirmCallback`。

##### 可靠性投递实战

###### 消息落库，对消息进行打标

> [!note] 步骤（两步落库法）
> - 第 1 步：消息落库。**BIZ DB** 存当前业务消息，**MSG DB** 存需通知下游的消息（大型系统一般不用分布式事务，靠补偿）。
> - 第 4 步：监听是否收到 broker 响应，收到则更新 MSG DB 状态。
> - 第 5 步：未收到响应，过一段时间（保证有足够时间获取响应）由定时任务重新发送。
> - 第 7 步：重试限制，更新状态为失败，交补偿系统补偿。

###### 消息的延迟投递，做二次检查，回调检查

> [!note] 改进（解决两步落库高并发插库两次性能差）
> - Step1：业务数据落库成功后发送消息 M1（必须等 DB 落库后发）。
> - Step2：延迟一段时间（按业务定）发送延迟消息 M2 用于追溯 M1（可与 M1 同时发往延迟队列）。
> - Step3：下游接收 M1，完成下游业务逻辑。
> - Step4：发送消息 M3 至 MQ Broker（新队列）。
> - Step5：CallBack 端监听 M3，落入消息库。
> - Step6：CallBack 监听延迟到达的 M2，与 MSG DB 中的 M3 比对；若 M3 不存在则补偿（重发 M1）。

> [!warning] 幂等要求
> 下游可能因 M3 发送失败而消费**重复消息**，因此必须保证**幂等性**（见下「幂等性」）。

###### 实现 – 数据库相关

> [!note] 步骤
> 1. 更新 common 工程 pom，加入数据库依赖。
> 2. 创建消息日志表。
> 3. core-producer 中创建数据库相关包。
> 4. 创建 `BrokerMessage`（与表结构同的 Java bean）。
> 5. 定义 mapper。
> 6. 编写 `mapping.xml`。
> 7. 加入 database config 及相关类；以 `rabbit.producer.druid.jdbc` 为前缀的属性直接注入 DataSource；`BrokerMessageConfiguration` 据 DataSource 初始化 sql 脚本建表；MyBatis 配置 `@AutoConfigureAfter` 保证 DataSource 加载完再加载；配置 mapper.xml 路径构造 `SqlSessionFactory`；另一类加载 `sqlSessionFactory` 及 mapper package。
> 8. 加入 autoConfiguration，使该工程被其他 Spring 工程依赖时按其 Application 加载本工程所有类。

###### 实现 – RabbitMQ 相关

> [!note] 要点
> 1. 消息发送状态：`status=2` 与 `3` 都表示失败，`3` 表示**可重试**失败，`2` 表示**不可重试**失败。
> 2. 常量类。
> 3. 加入数据库操作的 service。
> 4. 实现可靠性发送：注入 `messageStoreService`，在 `confirm` 方法中更新状态。

#### 定时任务（es-job）

> [!note] 定位
> 分布式定时任务：假设 DB 有 100 条记录、10 个 application，每个 app 只处理 10 条；依赖 **ZK** 做分布式锁。
> ES-Job 提供三种 job 类型：**Simple job** / **Data flow job** / **Script job**。
> 与 Rabbit MQ 可靠性重试结合：定时扫描 DB，发现发送失败消息重发。

##### pom

> [!info] 原文此处缺失
> 「pom」小节仅留标题，无正文（需引入 elastic-job / zookeeper 相关依赖）。

##### Config 类

> [!note] 要点
> - ZK 配置：`RegistryCenterConfig`（ZK 注册类），用 `@ConditionalOnExpression` 检查 `application.properties` 是否配置了 `address`，配置了才加载该类；读取配置初始化 `ZookeeperRegistryCenter`，`@Bean(initMethod="init")` 表示初始化时调用 init。
> - 数据源配置在 `application.properties`。
> - 创建 `JobEventConfiguration`，用于 DB 记录 esJob 执行日志、状态等。

##### SimpleJob

> [!note] 要点
> - `SimpleJob` 类即具体业务逻辑，需引入 ZK 配置 bean 与 `JobEventConfiguration`。
> - 封装 SimpleJob 为 Spring esJob，第一参数 `SimpleJob` 来自上面的 bean；配置项来自 `application.properties`（`SimpleJob` 为前缀自定义）。
> - 关键参数：`cron`（定时表达式）；`shardingTotalCount`（任务分片数量）；`shardingItemParameters`（分片参数，基于什么分片）；`jobParameter`（自定义参数）；`failover`（分片失败转移到其他分片）；`maxTimeDiffSeconds`（ZK 与本地机器允许最大时间差，`-1` 忽略）。
> - 用 `SpringJobScheduler` 封装 simpleJob、ZK register 与参数；`SimpleJobListener` 继承接口。
> - `getLiteJobConfiguration`：`SimpleJobConfiguration` 需 `JobCoreConfiguration` 实例化，`LiteJobConfiguration` 需 `SimpleJobConfiguration` 实例化；`overwrite=true` 表示用本地 `application.properties` 覆盖 ZK 上的 job 配置（`false` 则从 ZK 读取）。

> [!warning] 分片误区
> `SimpleJob` 里只打印 1 次，但分片数是 5，启动后会**连续打印 5 次**（每分片各执行一次）；DB 日志表也自动创建并写入。

#### Es-job 基础组件封装

##### 创建 springboot 工程

> [!note] 步骤
> pom 加入 spring boot 及 esjob 相关依赖。

##### 构建自动装配

> [!note] 步骤
> 1. 加入 `META-INF/spring.factories` 与 configuration 类，自动装配配置；其他工程引入后自动加载。
> 2. 优化 configuration：`@ConditionalOnProperty(prefix="elastic.job.zk", name={"namespace","serverLists"})`——只有 `application.properties` 配置了以 `elastic.job.zk` 为前缀且含 `namespace` / `serverLists` 时才加载（二者是 ES-JOB 启动必要属性）。
> 3. 创建配置类加载配置项（参考官方文档 elasicjob.io 的 ZK 配置项，默认值参考文档）。
> 4. `@Configuration` 中加注解让配置类自动加载；`@ConditionalOnProperty` 通过则 `@EnableConfigurationProperties` 生效。
> 5. 增加返回 ZK 配置类 `ZookeeperRegistryCenter` 的方法，`@Bean(initMethod="init")` 注册为 bean 并初始化，参数 `JobZookeeperProperties` 已加载。

##### 使用 @EnableElasticJob 进行模块装配

> [!note] 要点
> 只有加 `@EnableElasticJob` 才会启用 `JobConfiguration` 类进行自动装配。

##### 使用 @ElasticJobConfig 动态生成 MySimpleJob 代码

> [!note] 步骤
> 1. 据官网 simplejob 配置项加入配置。
> 2. 解析注解：注册 `JobParseAutoConfiguration` 中的解析类为 spring bean；加 job type 枚举类。
> 3. 更新 `ElasticJobConfParser` 继承 `ApplicationListener<ApplicationReadyEvent>`——所有 bean 初始化结束后回调，解析 `@ElasticJobConfig` 注解；据 `LiteJobConfiguration` 创建 `SpringJobScheduler` bean（`BeanDefinitionBuilder.addConstructorArgValue` 按序加入构造参数）；注入 Spring 容器；用 `DefaultListableBeanFactory` 注入，`beanName` 有固定规则；从 `applicationContext` 取 `SpringJobScheduler` 调 `init`。

##### 测试基础组件

> [!note] 步骤
> 1. 将 rabbit-task 引入 es-job pom。
> 2. 加入注解。
> 3. 将原 package 中 `@Configuration` 全部注释，使旧 job 配置失效。
> 4. 修改 `application.properties`，引入 es-task 中 `JobParseAutoConfiguration` 的 `@ConditionalOnProperty` 定义的属性，使 auto configuration 生效。
> 5. 新增 Demo job，加 `@ElasticJobConfig` 自定义 job 注解；新增 test job。

#### Rabbit MQ 集成 es-job

> [!note] 步骤
> 1. 在 rabbit-task 引入 `rabbit-core-producer`。
> 2. 修改 `rabbit-core-producer` 的 autoConfiguration（因也会被其他工程自动装配引入），`@EnableElasticJob` 可加在该类或最外部工程。
> 3. 定义 es-job，与 Rabbit MQ 可靠性重试结合：定时扫描 DB 发现失败消息重发。`FetchData` 返回值传给 `processData`；`FlowJob` 加 `MessageStoreService`（更新 DB）+ `RabbitBroker`（重发）成员变量；查需重发 message 集合；`processData` 中重发，每条 message 的 retry 次数 > `MAX_RETRY_COUNT` 则失败。

#### 幂等性

##### 唯一 ID + 指纹码机制，利用数据库主键去冲

> [!note] 实现
> 1. 指纹码可由业务规则拼接，保证操作唯一。
> 2. `select` 查询 → 不存在则插入，存在则视为重复，拒绝。

##### 利用 Redis 原子性实现

> [!info] 原文此处缺失
> 语料中「利用 Redis 原子性实现」小节仅留标题，无正文。要点应为：用 `SETNX` / `SET key value NX EX` 等原子命令抢占锁或去重标记，失败即重复请求。

### Kafka

#### Kafka 高性能原因

> [!note] 三个核心机制
> 1. **顺序写**：避免随机写，磁盘顺序访问快。
> 2. **Page Cache**：OS 实现的磁盘缓存；程序对文件顺序读写速度近乎内存访问。OS 用 PageCache 优化读写，将部分内存作 PageCache；读取未命中（cache miss）时 OS 从磁盘读文件，并**顺序预读**相邻块，下次命中即近似内存访问。Page Cache 针对文件系统，将磁盘文件缓到内存减少 I/O。
> 3. **Kafka 零拷贝**：
>    - producer 用 `pwrite()`（Java NIO 即 `FileChannel.write()`）按偏移量写入，先写 page cache。
>    - consumer 用 `sendfile()`（Java 即 `FileChannel.transferTo()`）零拷贝将数据从 page cache 传到 broker 的 Socket buffer，再网络传输。
>    - leader 与 follower 同步同理（follower 在 ISR 内时也能零拷贝从 leader page cache 取数据）。
>    - 若消息不在 page cache 才读磁盘并预读相邻块；生产/消费速率接近时几乎只靠 page cache 完成「读写空中接力」。
>    - 持久化到 partition 文件只追加顺序写，充分利用磁盘顺序访问快的特性。

#### Kafka 整合 Spring Boot 2.x

> [!info] 原文此处缺失
> 「Kafka 整合 Spring Boot 2.x」小节仅留标题，无正文；具体见下方生产者 / 消费者。

#### 生产者

> [!note] 步骤
> 1. pom：引入 Spring Boot 常规依赖与 `spring-kafka`。
> 2. `application.properties` 配置（即使 `acks=-1` 也只是保证 Broker 本身被写入，仍可能因网络抖动 ack 丢失需可靠性投递）。
> 3. 生产者代码。

#### 消费者

> [!note] 步骤
> 1. pom 与生产者一致。
> 2. `application.properties` 配置。
> 3. consumer 代码。
> 4. 测试：创建 `topic02` → 查看 group 消费进度；consumer 未启动时执行会报错（group02 未注册进 ZK），需先执行 consumer 代码注册 group；停掉 consumer 再执行命令仍有数据输出（红色部分表示无消费者）；发送 10 条消息后再次执行可见共 10 条数据。

### 使用锁解决超卖问题

> [!abstract] 主线
> 超卖源于并发下单减库存的竞态；用 **分布式锁**（Redis / ZK / Redisson）串行化关键操作；同时解决 [[Spring Boot]] 定时任务在集群部署下重复执行的问题。

#### Redis 分布式锁

> [!note] 加锁 / 释放锁与实现
> 1. pom。
> 2. 配置 Redis。
> 3. 测试方法：请求分布式锁 → 获取分布式锁。
> 4. 若 `lock` 为 true 进入分布式锁逻辑；`finally` 中用 **LUA 脚本**释放锁（保证原子性，避免误删他人锁）。

#### Redis 分布式锁解决 Spring task 集群部署任务重复执行

> [!note] 步骤
> 1. 解决方案：分布式锁。
> 2. 封装 Redis 分布式锁。
> 3. 将加锁步骤抽象为组件。
> 4. 改造调用端口。
> 5. 对 Spring task 加锁，保证集群中只有一个节点执行定时任务。

#### ZK 分布式锁

> [!note] 实现原理与步骤
> 1. 通过客户端创建锁。
> 2. ZK 观察器（Watcher）。
> 3. 分布式锁实现原理（临时顺序节点 + 监听前一节点）。
> 4. 实现：
>    - pom。
>    - 锁类：创建业务根节点用**持久节点**（`CreateMode.PERSISTENT`），`OPEN_ACL_UNSAFE` 表示无需认证即可连接。
>    - 使用 `CreateMode.EPHEMERAL_SEQUENTIAL`（临时顺序节点）。
>    - 监听创建出的 znode 的**上一个节点**。
>    - 执行完等待线程结束；实现 `Watcher` 接口 `process` 方法——若发现节点被 delete（监听的父节点被删），则唤醒线程（退出 `wait()`）。
>    - 实现 `AutoClose` 接口 `close` 方法。

#### ZK Curator 客户端

> [!note] 步骤
> 1. pom。
> 2. 生成 Curator 客户端 Bean：使用时直接注入。
> 3. 生成锁对象：`acquire` 获取锁，`release` 释放锁。

#### Redisson 分布式锁

> [!note] 步骤
> 1. Redisson 将 Java 的 `concurrent` 包重新实现以支持分布式，并重写了集合类（List / Map 等）使其可跨 JVM 使用。
> 2. 以 Java API 引入：pom → `Config.useSingleServer()`（使用单例 Redis）→ `Redisson.create(config)` 创建客户端 → 获取锁、加锁、释放锁。
> 3. 使用 Spring Boot 整合 Redisson：pom → 修改 `application.properties`（最小化配置，默认端口 6379）→ 将上面代码生成的 `RedissonClient` 改为自动注入。

#### 分布式锁选择

> [!note] 要点
> 1. **Redis 锁不支持阻塞**：获取不到锁会直接返回（无阻塞等待）。
> 2. 数据库实现需考虑将**锁相关数据库与业务数据库独立**。

### 分库分表

> [!note] 分表方法
> 1. **先垂直，后水平**。垂直切分（按业务拆库表）；水平切分（按分片键拆数据）。
> 2. **二次扩展**：分片字段和逻辑改变会导致数据迁移、维护难度大。

#### MyCat 分片 / 读写分离

##### 安装

> [!note] 步骤
> 1. 配置 `conf/server.xml`：连接 MySQL 的用户信息、可连接的 schema。
> 2. 配置 `conf/schema.xml`：dataHost 名称、写库（MySQL 的 url/user/password）、另一 dataHost、dataNode（引用 dataHost，database 名必须真实存在）、分片表（关联 dataNode，分片规则 `auto-sharding-long`）。
> 3. 分片规则在 `conf/rule.xml`：`auto-sharding-long` 用 id 列分片，算法 `rang-long`（`function` 标签定义）；`conf/autopartition-long.txt` 按 id 范围分片。默认配 3 节点，若只有 2 个库会报错，需注释最后一条分片规则。
> 4. 两个库分别建同名表；启动 MyCat。
> 5. 客户端像连数据库一样连 MyCat：自动创建同名 user 表；插入一条数据落到 131 库（132 暂无）；插入 id > `500M` 的数据自动分片到 132 库。

##### server.xml 配置

> [!note] 要点
> - `Schemas` 需与 `schema.xml` 对应；`readOnly` 表示只读。
> - MySQL CLI 连 MyCat 报错，但 **Navicat** 能连：原因是 MySQL server 与 MyCat server 加密方式不同，MySQL8 CLI 用新加密方式，连 MyCat 报错；改用老加密方式即可连。

##### Schema.xml 配置

> [!note] 要点
> 1. `dataHost -> balance`：`1` 和 `2` 表示读可落到 writeHost 也可落到 readHost。
> 2. `dataHost -> writeHost`：一个 writeHost 可含多个 readHost 做读写分离，仅当 balance 开启 1/2/3 才真正用读库；多主多从可配多个 writeHost，写请求按 `writeType` 分配（`0`=全部发到第一个写库，挂了才发第二个）。
> 3. `dataNode`：`dataHost` + 真实 `database`。
> 4. `schema` 定义分片表：`sqlMaxLimit` 表示默认检索条数（如配置 100，则 `select` 自动加 `limit 100`）；`Schema->table` 中 `dataNode` 表示分片节点、`rule` 是分片规则。
> 5. **配置不分片**：经 MyCat 插入 province 表，两个库 dn131、dn123 都插入。
> 6. **子表（如订单 / 订单详情）**：若各自 id 取模可能分到不同库；用 `childTable` 标签定义，子表用 `parentKey` 而非自身 id 分片。

##### rule.xml 配置

> [!note] 要点
> 1. `tableRule` 的 `name` 与 `schema.xml` 中 `rule` 名称匹配；`columns` 表示分片列。
> 2. `function` 标签表示 algorithm（分片逻辑）；`autopartition-long.txt` 表示分片范围。
> 3. 枚举分片：用列的固定值分片。
> 4. 取模分片。
> 5. 后台启动 MyCat；管理端：连接端口 **8066**、管理端口 **9066**，可重新加载配置文件。

#### MyCat HA

> [!note] 方案
> 用 **HAProxy**（而非 Nginx）做负载均衡——因 Nginx 只支持 HTTP 协议，而 HAProxy 支持其他协议。客户端连虚拟 IP，后端 keepalive 抢占 IP；某 HAProxy 挂了，虚拟 IP 指向另一台。

#### Sharding-JDBC 分片 / 读写分离

> [!note] 定位与区别
> 1. 开源分布式关系型数据库中间件，**客户端代理模式**，以 jar 包提供服务，可理解为增强版 JDBC 驱动。
> 2. 与 MyCat 区别：运维团队（如 DBA）强 → 用 MyCat；否则用 Sharding-JDBC。

##### 分片实例

> [!note] 环境
> 在 131、132 各建一个库，每库两张相同 order 表；按 `user_id` 取模分片到不同库，每库内再用 `id` 分片（先 user_id 切库，再 order_id 切表）。

###### Spring xml 方式

> [!note] 要点
> - Spring bean xml：配置数据源 → 配置 sharding datasource，`$->{…}` 是 Sharding-JDBC 的占位符（`->` 用于和 Spring xml 自身 `${}` 区分）。
> - `data-source-names` 引用真实 datasource；`table-rule` 的 `actual_data_nodes` 是真实表名，拼接后如 `ds0.t_order_0`（数字为占位符动态获取）。
> - 前者是库间分片，后者是表内分片；`algorithm-expression` 如 `user_id%2` 结果为 0/1，与 ds 拼成 ds0/ds1（偶数 ds0、奇数 ds1），表分片同理。
> - 配置 MyBatis，统一用 sharding 中的逻辑数据源与逻辑表（xml 中表名换为 `logic-table`）。
> - Spring Boot 启动类引入 spring xml 并配置 `MapperScan`。
> - 测试：userid 奇数 → ds1；order id 奇数 → `t_order_2`。

###### Spring Boot 方式

> [!note] 步骤
> 1. 配置 `application.properties`：数据源、Sharding table、全局表、MyBatis。
> 2. 先插入再查询；全局表测试：131、132 均可见。

##### 读写分离

> [!note] 步骤
> 1. 环境：主从 131 与 130。
> 2. 配置：加入 slave0 从库数据源；`master-slave: load-balance-algorithm` 是读写分离策略（`RANDOM` 表示所有读查询落从库）。
> 3. 在 sharding 数据源加入 `sharding:master-slave-rules`：ds0 主库、slave0 从库。
> 4. 更新 `sharding:table-rule` 的 `actual-data-nodes` 用 `ms` 开头数据源（ms0 从库、ms1 主库）。

### 分布式全局 ID 和分布式事务

#### UUID

> [!note] 步骤
> 1. 修改表主键定义为 UUID；MyBatis Bean 类型、Mapper 文件同步修改。
> 2. 修改 sharding-jdbc 配置：分片规则从 order_id 改为 user_id（因 UUID 无法取模）；先按 user_id 分库（偶数→ms0，奇数→ms1），再在库内按 user_id 分表；新增 order id 主键生成策略。
> 3. UUID 主键参与分片需**自定义分片规则**：`availableTargetName` 是两张分片表名的集合，`shardingValue` 即 UUID；表分片规则改为 `standard`，配置分片列与自定义分片规则类。

#### 统一 ID 序列表

> [!note] 步骤
> 从 ID 序列库获取 ID；修改 ID 序列库的 MyCat 配置：`Server.xml` 默认 2 改为 **0**（本地文件方式）；`Sequence_conf.properties` 中前半部分为 ID 表名（`HISIDS` 不用配），`MINID` 最小、`MAXID` 最大、`CURID` 当前。

#### 雪花算法

> [!note] 要点
> 1. **41 位时间戳**（当前时间 - 开始时间，开始时间可设），支持毫秒级；**12 位**机器位，最大并发 ID 生成 2^12=4096。
> 2. 时间回调（开始时间重设）可能导致 ID 重复。
> 3. 修改 `server.xml`，测试发现找不到数据节点（分片失败）。
> 4. 19 位雪花算法 id 明显大于配置的一千万范围 → 改用 `mod-long` 算法对 2 取余；修改 `schema.xml` 分片规则后重测。
> 5. 机房和机器：`datacenterId` 不同（< 32，即 2^5）。
> 6. Sharding-JDBC 支持：修改 orderid 为 long、Mapper 文件、`sharding-jdbc.xml`、Spring Boot 配置。

### 分布式事务

#### 使用 Atomikos 做 XA 分布式事务

> [!note] 步骤
> 1. Atomikos 充当**事务管理器（Transaction Manager）**。
> 2. 创建数据库。
> 3. pom。
> 4. 用 configuration 配置类做数据源配置（多数据源无法在 `application.properties` 配置）；配置 MyBatis `SqlSessionFactoryBean` 用上面数据源；加 `@MapperScan` 路径与对应 `SqlSessionFactoryBean`（不同 config 用不同 bean）。
> 5. 在该类配置 `JTATransactionManager`（事务管理器）。
> 6. 用插件生成 MyBatis 代码；测试。

### 分布式限流

#### 分布式限流的几种维度

> [!abstract] 两个维度
> - **时间**：基于时间窗口（每分钟 / 每秒）。
> - **资源**：基于可用资源（最大访问次数 / 最高连接数）。
> 限流 = 在某时间窗口对资源访问做限制（如每秒最多 100 请求）；真实场景会设置**多个限流规则共同作用**。

##### QPS 和连接数控制

> [!note] 要点
> 可设 IP 维度限流，也可设单服务器限流。例如：同一 IP 每秒访问 <10、连接数 <5；每台机器 QPS 最高 1000、连接数最大 200；进一步把某服务器组 / 整个机房当整体设更高层规则。

##### 传输速率

> [!note] 要点
> 如资源下载速度：普通用户 100k/s，会员 10M/s——基于用户组 / 用户标签的限流。

##### 黑白名单

> [!note] 要点
> 大型企业常见限流 / 放行手段，且名单往往**动态变化**。

##### 分布式环境

> [!note] 要点
> 区别于单机：把整个分布式环境所有服务器当整体。如限制 1 个 IP 每秒最多 10 访问，无论请求落到哪台机器都受制约。
> 必须将限流信息保存在**中心化组件**，主流两类：
> - **网关层限流**：所有流量入口处应用规则。
> - **中间件限流**：限流信息存于中间件（如 [[Redis]]），各组件从中心获取当前流量统计决定放行 / 拒绝。

#### 常见的分布式限流方案

> [!note] 五种
> 1. **Guava**：单机 JVM 内限流（RateLimiter）。
> 2. **网关层限流**：软件代表 **Nginx**，Spring Cloud 中 **Gateway** / Zuul，硬件+软件如 F5。
> 3. **Nginx 限流**：基于 IP / 服务器请求限流、并发量（连接数）限流、下行带宽速率限制。
> 4. **中间件限流**：[[Redis]] 天生适合——利用过期时间设置限流时间跨度，且支持**脚本编程（Lua）**将限流逻辑植入，完全从服务层剥离；其高并发与高可用集群架构支持庞大集群限流。
> 5. 真实大型项目往往多种手段搭配，限流策略有层次感（漏斗模型：上宽下紧），关注各组件高可用。

#### Guava

> [!note] 步骤
> 1. 创建项目。
> 2. 创建 main。
> 3. 创建配置文件。
> 4. 创建带 Guava 限流的 controller：`2.0` 表示每秒发放 2 个令牌（每秒 2 个请求可消费）；`@ThreadSafe` 表示线程安全。

##### 非阻塞限流

> [!note] 现象
> - 每次请求 1 个令牌：前 1 秒因**预热模型**持续发放多次（超过 2 限制），之后正常，每次 success 相差 0.5s（每秒 2 令牌匀速）。
> - 改每次 2 个令牌：两次 success 相差 1 秒。
> - 改每次 4 个令牌：1 秒只能 2 令牌，需 2 秒才能获取 4 令牌，成功日志间隔 2 秒；但第一次调用会在 1 秒内返回 4 个令牌（预热）。

##### 限定时间的非阻塞限流

> [!note] 现象
> 在 timeout 内获取指定令牌数。令牌数 10、timeout 5 秒：每秒 2 令牌，5 秒可产 10，点击后阻塞几秒成功；改令牌数 100、timeout 5 秒：不可能产 100，请求**立即失败（fast fail）不阻塞**。

##### 同步阻塞的限流

> [!note] 现象
> 一次请求 4 个令牌会阻塞 2 秒（1 秒 2 令牌）。

##### Guava 预热模型

> [!note] 原理
> 1. 场景：接口限流 100 req/s，用令牌桶。若当前窗口无请求，桶装满 100 令牌；下一秒突涌 100 请求迅速消耗，瞬时冲击大。需"热身"缓冲，按桶内令牌数动态控制发放速率，平滑忙闲流量。
> 2. 横坐标=令牌桶当前容量：①闲时（流量小/无）→ 向右移，令牌增多；②忙时（流量增）→ 向左移，令牌减少。关键节点：`令牌桶最大容量` 与 `Half 容量`（影响发放速率）。
> 3. 纵坐标=令牌发放速率，标线：稳定间隔、2 倍间隔、3 倍间隔（间隔=隔多久发一个令牌）。如 10r/s → 稳定间隔=0.1s，3 倍间隔=0.3s。
> 4. 运作（以 10r/s 为例）：闲时桶满，突涌 10 请求开始消耗；初始放行慢，第一令牌消耗后需 3x 间隔 0.3s 才放第二令牌；令牌降到 Half 后速率提升，以稳定间隔 0.1s 发放。忙转闲同理（由快到慢）。RateLimiter 由此控制间隔使流量平滑。
> 5. 示例：`RateLimiter.create(2, 3, TimeUnit.MINUTES)`——平均速率 2、预热期 3 分钟；令牌桶一开始不 0.5s 发一个，而是 3 秒内线性平滑升至设定频率后固定输出。

#### 基于 Nginx 的分布式限流

##### 基于 IP 限流

> [!note] 步骤
> 1. controller 加方法。
> 2. 修改 host 文件。
> 3. 配置 nginx.conf 加反向代理；启动 nginx 访问测试。
> 4. 按 IP 限制速度：定义 `limit_req_zone`；应用到 `location` 的 `access_limit`；Postman 快速调用得 **503** 错误。

##### 基于 server 限流

> [!note] 步骤
> 1. nginx.conf 配置。

##### 基于连接数限流

> [!note] 步骤
> 1. 第一行基于 IP，第二行基于 server；将限流配置应用到 `location access_limit`。三种限流可同时生效，哪个条件触发哪个起作用。

##### 限制下载速度

> [!note] 步骤
> 1. `after` 表示前 100M 不限速，之后限速 **256K/s**。

#### 基于 Redis 的限流

##### Redis 执行 Lua

> [!note] 要点
> 1. Redis 可对 Lua **预编译**（第一次编译后无需再编译）。
> 2. Lua 及 IDEA 插件。
> 3. LUA 的 hello world。
> 4. 简单 Lua 限流脚本。
> 5. Redis 预加载 Lua：`redis-cli` 连接 → `eval` 执行。
> 6. 参数传递：LUA 用 `KEYS` 引用传入的 key（K1,K2），`ARGV` 引用对应 value（V1,V2）；数字表示参数个数（如 2）。
> 7. 预编译导入（不带参数）：`script load` 导入 → `evalsha` 执行。
> 8. 预编译导入（带参数）：`..` 连接 `KEYS[1]` 作参数。
> 9. 验证脚本：`1` 存在、`0` 不存在。
> 10. 删除：`Flush` 删除脚本。

##### 限流组件封装

> [!note] 步骤
> 用注解封装限流组件（支持 Spring AOP 即可用）。
> 1. 创建组件注解项目。
> 2. 加入 `StringRedisTemplate` 与 `RedisScript`（执行 LUA）。
> 3. 创建 `StringRedisTemplate` 与 `RedisScript` 配置类（`RedisScript.setLocation` 配 Lua 脚本位置）。
> 4. 修改 `AccessLimiter`：通过 `StringRedisTemplate` 调 redis，传入 `RedisScript`；第二个参数是 Lua 中 key 列表，最后参数是 value 列表，`limit` 表示每秒可通过请求数。
> 5. 限流 Lua 脚本。
> 6. 创建 test 工程：pom 依赖 `ratelimiter-annotation` → 加 main → 测试类（传入 1 表示每秒 1 请求）→ 配 `application.properties` → 启动测试。
> 7. 基于 AspectJ 创建自定义注解 `@AccessLimit`，创建注解。
> 8. 配置限流切面：`@Before` 为调用前逻辑，调 redis（key 和 limit 由 step1 获取）。
> 9. 目标方法加 `@AccessLimit`：因配置 1 秒 1 请求，快速请求报错。

##### 为什么要匀速发放令牌

> [!note] 要点
> 1. 令牌桶每秒产 10 令牌，Guava RateLimiter **匀速**生成（每 0.1s 一个）。
> 2. 若"一把梭"在每秒初一次性发放：令牌桶装不下会丢弃（如前 1 秒剩 9 令牌，本秒再发 10 → 丢 9）；若本秒涌 15 请求，最多处理 10，剩 5 延后；匀速则可 1 秒始处理 10，余下每 0.1s 取一令牌，15 请求 1 秒内处理完。
> 3. 若限流组件自身不可用 → 放弃限流，直接放行服务。
> 4. **确定限流上界**：按业务规模预估访问量级 × 系数（如 1.2）留余量 → 压测找瓶颈巩固 → 向上打流量多次测试，汇总 QPS / 连接数指标，将上界设在「平均值」或「中位数」附近。

## 04 Spring Cloud 微服务全家桶

> [!abstract] 本节主线
> 微服务四大件：注册中心 **Eureka**、负载均衡 **Ribbon**、声明式调用 **Feign**、容错 **Hystrix**；再加配置中心 **Config** + 消息总线 **Bus** + 网关 **Gateway**，构成完整的 Spring Cloud 微服务治理体系。

### Spring Cloud 历史

> [!note] 版本要点
> 1. 版本：**D 版**开始广泛使用，**F 版**应用最广泛，G 版是当前 demo 用的版本。
> 2. 小版本一般用 **SR（Service Release）版**而非 release 版。
> 3. 维护策略与升级权衡。
> 4. 电商项目微服务改造：先确定改造方式。

### 服务治理 - Eureka

> [!note] 服务治理四问
> - **Who are you**（服务注册）：服务提供方自报家门。
> - **Where are you from**（服务发现）：消费者拉取注册数据。
> - **How are you doing**（心跳检测 / 续约 / 剔除）：去伪存真过程。
> - **When you die**（服务下线）：提供方主动下线。

#### 创建服务注册中心

> [!note] 步骤
> 1. 创建顶层项目与 pom。
> 2. 加入 `dependencyManagement`（管理依赖 version，通常不直接依赖开源项目，而是放这里更灵活）；`scope=import` 表示用指定 POM 的 `<dependencyManagement>` 有效列表替换；加 lombok。
> 3. 创建子项目依赖顶层 pom，更新 pom。
> 4. 创建启动类，加 `@EnableEurekaServer`；创建 `application.properties`：
>    - `fetch-registry`：检索服务选项，默认 `true`，注册中心不负责检索 → 设 `false`。
>    - `register-with-eureka`：是否注册自己，默认 `true`，注册中心无需注册 → 设 `false`。
> 5. 启动 main，访问。

#### 注册中心 UI 界面

> [!note] 关键指标
> 1. `uptime`：注册中心启动至今时间；`Lease expiration enabled`：服务剔除是否启动（`false`=未启动）；`Renews threshold`：每分钟最少续约数；`Renews(last min)`：上一分钟续约数。
> 2. 红色字体表示 **Eureka 服务保护机制（默认开启）**——可能误判 instance 仍运行（不过期处理）。手动关闭：`eureka.server.enable-self-preservation=false`，关闭也会提示网络分区。
> 3. 自保自动触发：检查过去 15 分钟内成功续约节点占已注册节点比例，低于限定值（如 85%）则开启自保。
> 4. 注册到 Eureka 的应用：`Application` 名称（未配置显示 `unknown`）；`Status`：`up` 表示可用，`up(8)` 表示 8 台可用，另 2 台 `down(2)`。

#### 创建服务提供者

> [!note] 步骤
> 1-4. 创建项目、更新 pom、main 类、测试 controller。
> 5. `application.properties`：`defaultZone` 是 Eureka server 地址。
> 6. 先启动注册中心，再启动提供者 → 注册成功；UI 显示一行。

#### 创建服务消费者

> [!note] 步骤
> 1-3. 创建项目、更新 pom、启动类（加 `@EnableDiscoveryClient` 及注册 `RestTemplate` bean 调提供者）。
> 4. 测试 controller，引入简易 `LoadBalancerClient` 获取提供者 ip/port 再调用。
> 5. `application.properties`：`defaultZone` 指向 Eureka server。
> 6. 三个服务都启动后，UI 上有两个应用（提供者 + 消费者）。

#### 心跳检测和服务剔除

> [!note] 心跳检测
> 1. 客户端访问 `http://localhost:20000/eureka/apps/${app_name}/${instance_id}` 做状态同步。
> 2. 节点状态：`UP` / `DOWN` / `STARTING` / `OUT_OF_SERVICE` / `UNKNOWN`。
> 3. 两个核心指标：
>    - `eureka.instance.lease-renewal-interval-in-seconds=10`：每隔多久发一次心跳（服务续约）。
>    - `eureka.instance.lease-expiration-duration-in-seconds=20`：x 秒内心跳则判定挂掉。
> 4. `lastDirtyTimestamp`：节点最后一次与中心失去同步的时间；`isInstanceInfoDirty=true` 表示自该时间起未同步。

> [!note] 服务剔除流程
> 1. 注册中心启动后台定时任务，默认每 **60 秒**触发剔除（`eureka.server.eviction-interval-timer-in-ms=30000` 改为 30 秒；建议不要过短）。
> 2. 调用 `evict`；**自保开启则中断剔除**。
> 3. 遍历过期服务：满足任一点即为过期（`evictionTimestamp > 0`）：最后一次心跳时间 + 服务端心跳间隔 < 当前时间。
> 4. 可剔除数量 ≤ 已注册总数 × **0.85**（如 100 服务 99 断气，最多剔 85 个）。
> 5. 乱序剔除。

#### 服务续约

> [!note] 续约 = 两步
> 1. 节点状态同步到注册中心（借助客户端心跳主动发）。
> 2. 心跳到达后中心判别是否合理，修改同步时间。剔除不直接与心跳/续约打交道，而是查验中心记录的同步时间。

> [!note] 发送 Renew 请求
> 1. 客户端 `DiscoverClient` 类的 `renew` 方法是入口。
> 2. 参数同心跳：状态（UP）与 `lastDirtyTimestamp`；续约成功返回 200。
> 3. 不成功返回 **404**（不是找不到地址，而是中心认为该节点不存在）。
> 4. 重注册前：①更新 `lastDirtyTimestamp`；②标记自己为脏节点。
> 5. 注册成功清除脏标记，但 `lastDirtyTimestamp` 不清除（后续续约仍作为参数）。

> [!note] 注册中心续约校验
> 1. `InstanceResource.renewLease` 接收请求。
> 2. 若状态是 `Unknown` → 返回 404，重新注册。
> 3. **脏数据校验**：客户端 `lastDirtyTimestamp` 晚于中心保存的 → 数据不同步 → 返回 404，重注册。

#### 服务自保

> [!note] 两个开关
> ① **自动开关**：过去 15 分钟成功续约节点占比低于限定值（如 85%）→ 开启自保（所有节点不过期）。
> ② **手动开关**：`eureka.server.enable-self-preservation=false` 强制关闭，即便自动触发也不能开启。

#### 开启心跳和健康检查

> [!note] 步骤
> 1. 修改 `application.properties`（即便过期也可能不剔除，因自保）。
> 2. 修改注册中心配置。
> 3. 进入 UI，自保关闭后会有不同警告。
> 4. 测试剔除：客户端配 60 秒发一次心跳、5 秒无续约判过期 → 5 秒后必判过期（60 秒才发一条）→ UI 刷新应用消失；注册中心 log 证明是其剔除。

#### 高可用改造

> [!note] 步骤
> 1. 集群 + 备份。
> 2. 修改 host。
> 3. 创建另一注册中心工程（pom 同），拷贝启动类。
> 4. 配置：hostname 用自身 hostname，`defaultZone` 指向另一注册中心（peer2）。
> 5. 同时创建 peer 工程作为另一注册中心，`defaultZone` 指向 peer1。
> 6. peer1 UI 有 peer2，peer2 UI 有 peer1。
> 7. 启动提供者，连任一 peer，检查两 peer UI 都能看到（互相同步）。
> 8. 另一法：同时配置两个注册中心，逗号分隔。

### 负载均衡 - Ribbon

#### 客户端服务端组件

> [!note] 对比
> - 左边客户端：机器列表在客户端且动态变化，一般依赖注册中心获取。
> - 右边服务端：一般不依赖注册中心（特例：Spring Cloud 网关做负载均衡也需获取机器列表）。

#### Ribbon 体系架构

> [!note] 核心组件
> - **IPing**：healthcheck 机制，默认静默返回 `true`（与 Eureka 集成时检查节点 UP 状态）。
> - **IRule**：负载均衡策略库，所有请求先经 IRule 选目标机器再转发。
> - IRule 扩展：继承 `AbstractLoadBalancerRule` 只需实现 `choose()`（返回 `Server` 对象，含寻址信息；入参 `ILoadBalancer` 获取所有已注册服务器）。

> [!note] 内置 IPing 策略
> ① `DummyPing` / `NoOpPing`：`isAlive()` 默认返回 true（永远可用）。
> ② `PingUrl`：调用前先发请求判 200，显著增加压力，高并发不建议。
> ③ `NIWSDiscoveryPing`：不额外发起 IPing，通过 Server 状态（UP）判断，资源耗费少。

> [!note] Demo
> 1-7. 创建项目、依赖、主类、controller（`@LoadBalanced` 引入 Ribbon，调用 RestTemplate 无需手动取 ip/port）；配两个 eureka-client 提供者 + ribbon-consumer；Postman 调用轮询响应。

#### Ribbon 加载机制

> [!note] 懒加载 vs 饥饿加载
> 1. 默认**懒加载**：第一次方法调用才初始化 LoadBalancer，首次 http 调用含创建耗时，方法本身耗时 + 超时短易失败。
> 2. 改饥饿加载：
>    ```
>    ribbon.eager-load.enabled=true
>    ribbon.eager-load.clients=ribbon-consumer
>    ```

#### 负载均衡策略 - 七种策略

> [!note] 七种
> ① `RandomRule`：随机。
> ② `RoundRobinRule`：顺序轮询，**Ribbon 默认**，简单高效。
> ③ `RetryRule`：包装其他策略 + 重试，失败后换一台（由依附策略选）。
> ④ `BestAvailableRule`：最低并发，跳过熔断（断路）机器。
> ⑤ `AvailabilityFilteringRule`：过滤持续失败/断路/连接数过高机器。
> ⑥ `ResponseTimeWeightedRule`：按响应时间权重，响应慢权重低。
> ⑦ `ZoneAvoidanceRule`：区域权重，排除不可用分区后用轮询。

> [!note] 配置
> 1. **全局**：声明新全局策略类改为（如 `RandomRule`）。
> 2. **针对某服务**（优先级更高）：
>    - `application.properties`：`<服务名>.ribbon.NFLoadBalancerRuleClassName=...`
>    - 注解：`@RibbonClient(name=服务名, configuration=策略类)`。
>    - 注解与 properties 同时配，注解优先。

#### 自定义 IRule

> [!note] 一致性 hash 实现
> 1. 继承 `AbstractLoadBalancerRule` + 实现 `IRule`。
> 2. 通过 `RequestContextHolder` 取 `HttpServletRequest`，拼 uri（servletPath + 参数）传入 `route()`，同时传 `getLoadBalancer().getAllServers()`。
> 3. 将每个 server id 虚拟化到一致性 hash 环存入 `TreeMap`（key=hash 值，value=server）；对请求地址 hash，用 `tailMap` 取大于该 hash 的节点，`SortedMap` 第一个即目标。
> 4. hash 用 MD5 摘要生成。
> 5. 改服务默认策略为自定义。
> 6. 测试：URL + 参数不变 → 永远同一台 server。

### 服务间通信与调用 - Feign

> [!abstract] 定位
> OpenFeign 简化微服务调用：只需定义接口 + Feign 注解，动态代理将接口参数解析为 HTTP 请求。引入 Feign 会同时引入 **Ribbon** 和 **Hystrix**。

> [!note] 内部流程
> - 通过 JDK Proxy 动态代理（InvokeHandler）实现远程调用。
> - **Contract 解析在项目启动时完成**（非调用发起时）：解析 `@RequestMapping` 等注解为元数据，生成 `MethodHandler` 发起真实调用、接收响应。
> - 请求前 Encoder 编码，响应后 Decoder 解码。
> - 通过拦截器（如 `RequestInterceptor`）装饰 Request/Response（构造请求头）。
> - 重试借助 Ribbon 配置重试器；降级：Feign 接口声明时指定 Hystrix 降级类。
> - 请求/响应压缩：配置允许的 mime-types，设最小请求长度阈值。

#### Feign 与 Ribbon 的超时与重试配置

> [!note] 全局超时（Ribbon）
> - `ConnectTimeout`：建立连接超时（ms）。
> - `ReadTimeout`：处理请求超时（ms）。
> - `OkToRetryOnAllOperations`：是否对所有 HTTP 操作重试，默认 `false`（只重试 get）。
> - `MaxAutoRetriesNextServer`：换机器重试数，默认 0（仅 `MaxAutoRetries>1` 时生效）；N=2 表示超时后最多换 2 台。
> - `MaxAutoRetries`：同机重试次数，默认 1（不含首次）。
> - 极端全超时最大重试次数 = `MaxAutoRetries × (MaxAutoRetriesNextServer+1)`；算上首次 = `(MaxAutoRetries+1) × (MaxAutoRetriesNextServer+1)`。

> [!note] 局部超时
> 将全局参数复制到指定服务名下；局部优先于全局生效。

> [!note] Feign 自身超时
> Feign 也有 `default`（全局）节点与 `<服务名>`（局部）节点；响应超阈值抛异常。

#### Feign 的日志配置

> [!note] 步骤
> 1. `logging.level.<服务名>=debug`。
> 2. 还需配置 Feign 日志内容级别为 `FULL`。
> 3. 四种级别：`NONE`（默认，无）、`BASIC`（路径+状态码）、`HEADERS`（基本信息+头）、`FULL`（请求/响应头+Response 内容）。

#### 配置请求和响应的压缩参数

> [!note] 要点（feign 节点下 compression）
> - `enabled`：是否开 gzip。
> - `mime-types`：支持压缩格式（逗号分隔）。
> - `min-request-size`：最小容量，超阈值才压缩。

#### Fegin 消费者实例

> [!note] 步骤
> 1-2. 创建工程、更新 pom、启动类。
> 3. 增加接口 + `@FeignClient`（如 `Eureka-client` 是远程服务名），`/sayhi` 方法调用其 syahi。
> 4. controller 注入接口调用。
> 5. `application.properties`。

#### 创建公共接口层

> [!note] 步骤
> 1. 创建最小依赖项目作为上游接口层。
> 2. 创建接口；若下游不用 Spring Cloud，`@FeignClient` 不必引入下游，一般上游再打包一个不含 `@FeignClient` 的接口。
> 3. 服务提供者：无需引入 feign 依赖，直接引入接口层（间接引入），实现 `IService`。
> 4. 消费者：feign 依赖来自公共接口层；若版本不一致需 exclude 后重引；main 扫描同包下 `@FeignClient` 接口，否则 `@EnableFeignClients(basePackages=...)` 指定。
> 5. controller 调用。

### 服务容错 - Hystrix

> [!abstract] 三大能力
> 1. **降级**：调用失败（超时 / 异常 / 500 / 400）时执行预先设置的降级逻辑。
> 2. **熔断**：统计失败次数，触红线后一段时间内不再真实调用，直接降级（像电源跳闸）。
> 3. **线程隔离**：为指定服务配独立线程池，压力增大只耗该池资源，不耗尽容器线程。

#### 服务降级

> [!note] 四种降级方案
> ① 静默降级：返回空值（类似 try-catch 返回空）。
> ② 默认值：返回默认值。
> ③ 兜底方案：如 DB 异常时从缓存取（仅限一致性要求不高场景）。
> ④ 多级降级：降级中又异常，再执行一段降级（用注解指定另一降级方法）。

#### 服务熔断

> [!note] 机制
> 1. 连续多次异常降级 → 触发断路器开启；开启期间访问直接降级。
> 2. Hystrix 开关切换：开启一段时间后放行一个真实调用：成功 → 关闭断路器放行后续；失败 → 保持开启继续降级。
> 3. 配置 hystrix 开启。
> 4. 新增降级类：用 `@Component` 修饰（依赖注入需要），且**继承 Feign 接口**保持方法签名一致。
> 5. 在 `@FeignClient` 指定降级类。
> 6. 为特定方法指定降级：`@HystrixCommand(fallbackMethod="requestCouponFallback")`；降级方法签名要一致；降级方法上可再加 `@HystrixCommand` 实现多级降级。

#### 设置全局熔断参数

> [!note] 三类参数
> ① 熔断参数；② 统计窗口参数；③ 执行参数（超时 / 并发）。

> [!note] 三个重要熔断配置
> - `requestVolumeThreshold`：时间窗口内至少调用多少次才使熔断器生效。
> - `errorThresholdPercentage`：错误百分比达此值则打开。
> - `sleepWindowInMilliseconds`：多少秒后进入半开状态。

> [!note] 时间窗口配置
> - `rollingStats.timeInMilliseconds`：滑动窗口长度（ms）。
> - `rollingStats.numBuckets`：窗口均分 Bucket 数（不宜过大，影响性能）。
> - `rollingPercentile` 系列：响应时间百分位统计（1%/10%/50%/90%/99%）。

> [!warning] 超时配置木桶理论
> Hystrix 超时与 Feign/Ribbon 超时**共同生效**，最先触碰的规则判超时。建议把 Hystrix 超时设**较大值**，避免阻断 Ribbon 重试；否则没等重试就进 fallback。

#### 为指定方法设置超时时间

> [!note] 优先级与方式
> 1. 注解配置优先级高于 YML 全局。
> 2. 配置文件：将 `hystrix.command.default` 的 `default` 替换为 `@HystrixCommand` 的 `commandKey`；配置文件局部配置优先于 Java 代码局部配置。
> 3. 基于方法签名：`hystrix.command.ClassName#methodName(Integer).execution.isolation.thread.timeoutInMilliseconds=1000`。
> 4. 基于 commandKey：`@HystrixCommand(commandKey="myKey", fallbackMethod="fallback")` + `hystrix.command.myKey.execution...=1000`。
> 5. **Ribbon 最大超时 =（连接超时 + 接口超时）×（当前节点重试+1）×（换节点重试+1）**；Hystrix 熔断时间应略长于 Ribbon 最长超时，让重试充分发挥。

#### 隔离机制的配置项

> [!note] 两类隔离
> - **线程池隔离**：为指定资源建独立线程池处理请求。
> - **信号量隔离**：请求到达后判信号量是否 < 阈值，是则 +1 执行，否则放弃。

> [!note] 线程池参数
> - `coreSize`：核心线程数。
> - `maximumSize`：最大并发线程数。
> - `maxQueueSize`：队列长度，默认 -1（用 `SynchronousQueue`，不存储）；>0 用 `LinkedBlockingQueue`。
> - `queueSizeRejectionThreshold`：达此值即便未超 `maxQueueSize` 也拒绝。
> - `keepAliveTimeMinutes`：空闲线程存活（min）。
> - `metrics.rollingStats.timeInMilliseconds` / `numBuckets`：滑动窗口。

#### 使用 @CacheResult 缓存注解

> [!note] 要点
> 同一 Hystrix 上下文中多次相同参数调用，仅第一次真实发起，其余从 Hystrix 缓存取；`@CacheKey` 指定入参 id 为缓存 key。

#### Fallback 降级

> [!note] 步骤
> 1. 拷贝 Feign 项目依赖 + 加 hystrix 依赖。
> 2. 构造报错的服务提供者。
> 3. 主类启用 Feign client + Hystrix。
> 4. 创建调用接口继承 Feign 公共接口，加 `fallback` 属性；创建 fallback 逻辑。
> 5-7. 测试 controller、配置、访问 fallback 端点；从 feign / hystrix 日志可见 fallback 发生。

#### Hystrix 实现 timeout 降级

> [!note] 步骤
> 1. 测试类调用 Feign 提供者的 retry 请求（按指定时间睡眠）。
> 2. fallback 类加入逻辑。
> 3. 全局配置。
> 4. 测试：Hystrix 超时范围内正常返回；超范围显示超时逻辑。
> 5. 针对服务配置（覆盖全局）。

#### Request cache

> [!note] 要点
> 1. 不是降级，是减压手段。
> 2. `@CacheResult` 将返回值作缓存，`@CacheKey` 是 key；`commandKey` 用 `@CacheKey` 作查询。
> 3. Controller 用 `HystrixRequestContext`，`@Cleanup`（lombok）清理 close；**请求级上下文**：同一用户请求内相同依赖服务返回一致，重复调用只真实调一次。
> 4. 配置。

#### 多级降级

> [!note] 要点
> 1. fallback1 继续异常 → fallback2。
> 2. 方法超时配置会导入被调用方法，覆盖其超时配置。

#### 集成 Hystrix 熔断器

> [!note] 示例
> 20 秒内请求达 5 个开始统计熔断；该窗口内失败请求达 50% → 熔断开启。

#### 线程隔离

> [!note] 两种隔离对比
> 1. 切换信号量：`execution.isolation.strategy=ExecutionIsolationStrategy.SEMAPHORE`。
> 2. 线程池：用 Hystrix 内建线程池执行（非 Tomcat 容器线程）；信号量：直接用 Tomcat 容器线程，信号量只当开关/计数器。
> 3. 性能：线程池涉及线程创建销毁调度 + CPU 切换，比信号量慢；信号量无额外资源消耗。
> 4. 超时判定：线程池可对"执行阶段"直接判超时；信号量只能等网络被动超时。
> 5. 使用场景：请求极密集导致线程隔离开销高时，用信号量降低负荷（官方仅建议用于**超高并发非外部接口调用**），其他场景尽量用线程池。

#### Turbine 聚合 Hystrix 信息

> [!note] 要点
> 1. Turbine 监听 Hystrix 开放的 Actuator 端点，汇总健康度（速率、成功/失败数、断路器开关），由 **Hystrix Dashboard** 展示。聚合由 Turbine **主动**从服务节点 `/actuator` 下的 Hystrix 监控接口获取（节点不知自己是否在监控名单）。
> 2. Hystrix Dashboard 仅将信息展示到 Web 界面。
> 3. 复杂部署可启多个 Turbine，每集群一个。
> 4-8. 创建项目/pom、启动类、配置（`cluster-name-expression=default`、`trubine.instanceUrlSuffix.default=actuator/hystrix.stream`）；目标服务开启 actuator；访问 `/actuator` 列出 endpoint（长连接不停获取信息）；熔断时访问 `turbine.stream` 返回熔断信息。

### 分布式配置中心 - Config

> [!abstract] 定位
> 配置中心提供集中配置管理、运行期推送、版本控制、加解密、灰度发布；借助 Bus + 消息队列广播实现批量动态推送。

> [!note] 核心能力
> - 环境隔离：通过启动 Java 命令传入的环境参数加载对应文件。
> - 运行期推送：无需重新部署即可获取新配置。
> - 数据源：GitHub（最常用）、Native（系统路径/classpath，不能与其他组合）、JDBC（建表 + SQL 查询），也支持 Redis / Vault / CredHub。

> [!note] Config Server 原理
> ① `@EnableConfigServer` → `ConfigServerAutoConfiguration` 自动装配。
> ② `EnvironmentRepositoryConfiguration` 负责环境仓库（默认 GitHub，可多类型组合）。
> ③ `EnvironmentController` 提供 REST 接口（GET），不同 URL 路径取对应配置。
> ④ 属性转换：URL 加 `.json` / `.properties` 扩展名，自动转格式。

> [!note] Config Client 原理
> ① Spring 上下文初始化早期即从 Config Server 取配置，优先于本地配置。
> ② `bootstrap.yml` 在所有文件前加载，Config 配置放此；`application.properties` 加载优先级高于 `application.yml`。

> [!note] 工作模式
> ① 本地：`spring.profiles.active=native`。
> ② GitHub：`spring.cloud.config.server.git.uri=...`；多项目共用 repo 用 `search-paths=/{appName}` 指定独立目录。

> [!warning] 直连式方案利弊
> 优点：部署简单、依赖少。缺点：Config 节点宕机影响大；客户端启动需指定 Config 地址，即便用域名，域名变仍需重配。

> [!note] 动态刷新
> 选定节点 POST `/actuator/refresh` → 节点发刷新请求到 Config → Config 访问 GitHub 拉最新文件下载本地 → 节点拿变更配置到各类；需运行期替换的属性类加 `@RefreshScope`。

#### Git Repo 中的配置

> [!note] 步骤
> 1. 创建 repo。
> 2. 文件命名规则：`Label` 即 branch 名称。
> 3. 创建配置文件名。

#### 搭建配置中心

> [!note] 步骤
> 1-3. 创建项目/依赖、启动类；`Force-pull: true` 强制拉取；`search-path` 是 git 下多文件夹路径。
> 4. 调用：dev 是 profile；日志显示 config 文件拉取到本地存储；不存在的分支报错；访问 properties/json 即便 GitHub 无该类型也被转换返回；branch/label 不存在报错。

#### 搭建 Client 端直连配置中心

> [!note] 步骤
> 1-3. 创建项目/pom、启动类、controller、配置（用 `bootstrap.yml`；`myWords` 是远程 `words` 属性别名，controller 可用别名）。
> 4. 启动报错：因直接拉取 `config-name-prod`（application 名是 config-name），而中心是 `config-consumer-prod`；重新覆盖配置文件名定义。

#### 动态拉取参数

> [!note] 步骤
> 1-2. 客户端更新 pom 加 actuator 依赖、新增 controller。
> 3. 修改配置加 actuator 配置。
> 4-5. 启动后 GitHub 改配置；触发刷新动作返回被修改属性名；client log 可见拿到最新 `words`；server log 可见重新拉取 config 文件到本地。

### 消息总线 - Bus

> [!abstract] 定位
> Bus 多用于"消息广播"（如配合 Config 推送配置）。背后依赖消息中间件，最常用 [[RabbitMQ]] 和 [[Kafka]]。

> [!note] 核心概念
> - 三个维度信息：① `Source`（可序列化 POJO，含要传达信息）；② `Original Service`（来源方机器 ID/AppId）；③ `Destination Service`（目标机器，按服务名/端口过滤）。
> - 事件类：`RefreshRemoteApplicationEvent`（配置刷新）。
> - 两个发布 Endpoint：`bus-env`（发 `EnvironmentChangeRemoteApplicationEvent`，改环境变量）、`bus-refresh`（发 `RefreshRemoteApplicationEvent`，触发 `@RefreshScope` 类刷新）。
> - 两个监听器：`EnvironmentChangeListener`、`RefreshListener`。
> - 切 RabbitMQ→Kafka：替换 pom 依赖 + 改连接配置即可。

#### 总线式架构的配置中心

> [!note] 步骤
> 1-4. 创建项目/pom、加 bus + actuator 依赖（与 bus 无缝集成无需额外配置）、配置文件（加 RabbitMQ 配置 + actuator）。
> 5-6. 启动 Eureka / RabbitMQ / bus server；访问 actuator endpoint 可见 `bus-refresh` 用于刷新，`Destination` 表示需刷新节点。

#### 如何实现自动推送？Git WebHook

> [!note] 步骤
> 1. `/actuator/bus-refresh` 可推送，但需人工触发；用 GitHub Webhook 实现自动。
> 2. Webhook 是 Git 机制，提交代码后触发执行预定义操作（如通知 CI/CD 构建）。
> 3. 配置三步：① `application.yml` 设 `encrypt.key: yourKey`；② 将 key 加到 GitHub 仓库设置；③ 配 Webhook URL（如 `http://190.1.1.1:9000/actuator/bus-refresh`），Secret 填第一步 key。
> 4. 注意：自动推送非万能——改错属性所有服务器团灭；定点推送 URL 写死不便，需谨慎使用 Webhook。

### 服务网关 - Gateway

#### 服务网关的用途

> [!note] 网络层链路
> 请求经：DNS 转发 → VIP 转发（虚拟 IP）→ 多级 **Nginx** 网关路由 → 服务网关。
> - **DNS**：主域名服务器（维护区域信息）、辅助域名服务器（备份）、缓存域名服务器。
> - **LVS 集群**（或类 LVS）：DNS 负载均衡，一域名对应多 IP（虚 IP），由 LVS 转发到网关集群某台。
> - **Nginx 网关**：DNS 与微服务网关间搭多层 LVS+Nginx 集群。
> - **微服务网关**：位于 Nginx 集群与内部服务集群之间（内网），接收 Nginx 转发流量，外部用户不可直接访问；作为"服务"注册到中心，借助服务发现获取服务列表，本地负载均衡转发。内部微服务互调可直接发起，不必绕网关。

#### Spring Cloud 中的网关组件

> [!note] 组件对比
> 1. **Zuul**（Netflix，第一代）vs **Spring Cloud Gateway**（Spring 团队，第二代，功能/稳定/吞吐更优）。
> 2. Zuul 1.0 基于 Servlet 阻塞 I/O + 线程池；Zuul 2.0 与 Gateway 基于 Reactor 非阻塞 + Netty NIO。
> 3. Gateway 三核心：**路由（Route）**、**谓词（Predicate）**、**过滤器（Filter）**。

> [!note] 路由（Route）
> 含：路由 ID（自动生成或手动指定）、目标 URI（匹配后转发地址）、谓词集合（判断请求是否匹配）、过滤器集合（处理请求/响应）。

> [!note] 谓词（Predicate）
> Java 8 特性，返回布尔；可用 `and`/`or`/`negative` 串联；请求先断言匹配，全满足才进 Filter。

> [!note] 过滤器（Filter）
> 拦截修改请求（加 header）、业务处理（如按 Token 鉴权）。

> [!note] 流程
> 请求经 `Gateway Handler Mapping` 谓词判定匹配某路由 → 经过滤器链（全局 + 路由级）；`pre` 过滤器在请求前执行，`post` 在目标服务处理后、返回响应前执行。

> [!note] Netty 应用
> 发起服务调用：`NettyRoutingFilter`（基于 Netty HttpClient）；Response 传输：`NettyResponseFilter`。

#### 路由功能

> [!note] 两种配置方式
> 分别通过配置文件和 Java 代码设置路由。

##### 通过配置文件设置简单路由

> [!note] 示例
> 在 `spring.cloud.gateway.routes` 下加 id 为 `freestyle` 的路由（`routes` 是数组可加多个）；目标地址 `lb://SERVICE-NAME`（`lb`=网关层负载均衡，`SERVICE-NAME`=注册中心服务名）；加 `Path` 谓词，访问路径匹配 `/mypath/**` 时路由到目标；配 `StripPrefix` 过滤器：访问 `/mypath/api` → 经处理后变 `/api`（去掉 `/mypath`）。

##### 通过 Java 代码配置路由

> [!note] 要点
> Java 代码配置可读性更好，推荐尽量用 Java 代码配置路由。

##### 谓词工厂

> [!note] 要点
> Gateway 提供丰富的内置谓词工厂（PredicateFactory）做逻辑判断。

##### Gateway 常用谓词

###### 时间判断谓词

> [!note] 要点
> 将请求时间与指定时间比较，用 `before`/`after`/`between` 判断先后；目标时间是 `ZonedDateTime`（java.time 标准对象），可用 `ZonedDateTime.of()` 定义。

###### Path 断言

> [!note] 要点
> 最常用断言，几乎所有路由都用到。
> Java 配置示例：
> ```java
> .route(r -> r.path("/gateway/**").uri("lb://FEIGN-SERVICE-PROVIDER/"))
> .route(r -> r.path("/baidu").uri("http://baidu.com:80/"))
> ```
> YML 中 `StripPrefix` 移除请求路径第一部分：如 `localhost:9080/yml/test` 经 route 后变 `FEIGN-CLIENT/test`（`yml` 被移除）。访问 `/gateway/test` 匹配第一个路由。

###### 参数判断谓词

> [!note] 要点
> 对 Cookie、Header、Request、Path 参数验证；部分工厂提供两参数法：单参数判断属性是否存在，双参数精准判断值。

###### 方法判断谓词

> [!note] 要点
> 对当前请求 `HttpMethod` 类型判断；接收可变参数列表。

###### Header 断言

> [!note] 要点
> 检查 Header 是否含响应属性，常验证是否携带访问令牌：
> ```java
> .route(r -> r.path("/gateway/**").and().header("Authorization").uri("lb://FEIGN-SERVICE-PROVIDER/"))
> ```
> 指定 Header 必须含 `Authorization` 属性。

###### Cookie 断言

> [!note] 要点
> 验证 Cookie 信息；与 Header 不同，**必须连同属性值一同验证**（不能只验证属性存在）：
> ```java
> .route(r -> r.path("/gateway/**").and().cookie("name", "test").uri("lb://FEIGN-SERVICE-PROVIDER/"))
> ```

###### 自定义谓词工厂

> [!note] 要点
> 实现 `AbstractRoutePredicateFactory` 抽象类并实现关键方法；Java 中用 `route().predicate()` 或 `asyncPredicate()` 指定自定义谓词工厂。

##### 过滤器

> [!note] 实现
> 实现 `GatewayFilter` 接口默认方法即可：
> ```java
> @Override
> public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
>     return chain.filter(exchange);
> }
> ```
> - `ServerWebExchange`：封装 HTTP request-response，可获取/添加 request、response 参数。
> - `GatewayFilterChain`：过滤器调用链，方法结束需将 exchange 传入下一个对象。

> [!note] Pre / Post 阶段
> - **Pre**：下一过滤器前执行（如 `AddResponseHeader`，在 `chain.filter()` 前加 Header）。
> - **Post**：过滤器执行后执行（如 `SetStatus`，用 `.then(Mono.fromRunnable(...))` 回调，在下级链路完成后执行）。

> [!note] 内置过滤器
> 可直接用内置过滤器，或继承 `AbstractGatewayFilterFactory` / 实现 `GatewayFilter` 自定义。

###### Header 过滤器

> [!note] 示例
> `AddRequestHeader` / `AddResponseHeader` 分别向 Request/Response 加 Header；`RemoveRequestHeader` / `RemoveResponseHeader` 移除：
> ```java
> .filters(f -> f.addResponseHeader("who", "gateway-header"))
> ```

###### StripPrefix 过滤器

> [!note] 示例
> 去掉部分 URL 路径：
> ```java
> .route(r -> r.path("/gateway-test/**").filters(f -> f.stripPrefix(1)).uri("lb://FEIGN-SERVICE-PROVIDER/"))
> ```
> 访问 `/gateway-test/sample/update`，去前缀 1 → 转后台 `/sample/update`。

###### PrefixPath 过滤器

> [!note] 示例
> 与 StripPrefix 相反，路径前加前缀：
> ```java
> .filters(f -> f.prefixPath("go"))
> ```
> 访问 `/gateway-test/sample` → 发送到 `/go/gateway-test/sample`。

###### RedirectTo 过滤器

> [!note] 示例
> 将特定状态码请求重定向到指定网址（可做统一异常处理，将 Unauthorized/Forbidden 重定向登录页）：
> ```java
> .filters(f -> f.redirect(302, "https://www.imooc.com/"))
> ```

###### SaveSession 过滤器

> [!note] 要点
> 微服务多无状态不依赖 session；若需分布式 session（如基于 spring-session + spring-security），该过滤器在调用服务前强制保存 session：
> ```java
> .filters(f -> f.saveSession())
> ```

##### 负载均衡

> [!note] 要点
> 基于 Eureka 服务发现时，Gateway 转发可用注册名调用，后台借 **Ribbon** 负载均衡（可指定某服务具体策略）；配置 `lb://FEIGN-SERVICE-PROVIDER/`，`lb` 即 Ribbon 作为 LoadBalancer。

#### Gateway Demo

> [!note] 步骤
> 1. 新增项目/pom，加 redis 插件依赖。
> 2. 启动类。
> 3. 配置文件（开启自动路由规则）。
> 4. 测试：启动 4 应用（1 Eureka + 2 Feign client + 1 gateway）；Eureka 控制台有两个服务；访问 gateway 看自动创建路由规则（Eureka 几个服务就创建几个，每规则含 predicate + filter）；经暴露的 feign client 路由规则直接调用，经 gateway 转发到 feign；服务名大写路由也大写，用小写需改 gateway 配置。
> 5. 动态加路由：POST 新增（id=dynamic），响应体空、http code **201 Created** 成功；通过 routes 查询可见；DELETE 按 id 删除，再访问报错。

#### 自定义过滤器实现接口计时功能

> [!note] 步骤
> 1. 创建计时 filter：继承 `GatewayFilter`；`Mono<Void>` 来自 reactor；`ServerWebExchange` 可取 request/session/cookie 等；`chain.filter(exchange).then()` 在 filter 完成后执行 then 中代码。
> 2. Java 中给某 route 指定该 filter（filters 方法中加入）。
> 3. 全局 filter：将继承类改为 `GlobalFilter`。

#### 基于 JWT 鉴权

> [!abstract] 主线
> 将 **JWT** 鉴权集成在网关层，由独立 Auth 服务签发/校验 token，token 存 [[Redis]]。

##### Auth-service-api

> [!note] 步骤
> 1. 创建工程/pom 依赖。
> 2. 创建 Entity/Error/AuthResponse 类（用可序列化对象，因需存入 Redis）。

##### Auth-service（auth-service-api 实现模块）

> [!note] 步骤
> 1. pom：引入 auth-service-api 模块、eureka、actuator。
> 2. 启动类。
> 3. Token 类：生成 token（`withClaim` 加自定义属性）；校验 token（`verify` 方法校验不通过**直接抛异常**而非返回 false）。

##### Controller

> [!note] 要点
> 注入 jwtService；Redis 中存 token 和 refresh token（key-value）；refresh token 用 UUID；生成新 jwt + refresh token，Redis 删旧 token 存新；校验 token；配置文件。

##### Gateway

> [!note] 步骤
> 1. pom 更新：加 auth-service-api 依赖但**排除 web**（gateway 依赖 webflux，而 auth-service-api 引入 web，需 exclusion）。
> 2. 创建 `AuthFilter`：`response.setComplete()` 结束 response；`buildRequest` 作为新 request 传下游 filter；路由配置。

#### 网关限流

##### 修改配置文件

> [!warning] 易错点
> 配置 Redis 连接信息；若不配，Gateway 尝试默认配置连 Redis；若提供错误 IP/Port，调用方法仍成功但**限流失效**（底层 Netty 连不上 Redis）。Gateway 为保证可用性，限流异常不阻碍正常调用。

##### Key Resolver

> [!note] 要点
> 限流组件需定义 Key Resolver 对每次路由请求生成 Key（限流分组标识，每个 Key 一个令牌桶）。示例用调用方 Host Name 作 Key，每台机器独立计数：
> ```java
> @Bean
> public KeyResolver remoteAddrKeyResolver() {
>     return exchange -> Mono.just(exchange.getRequest().getRemoteAddress().getHostName());
> }
> ```
> 也可按接口 Path、或 Request 中业务字段（如用户 ID）作 Key。

##### 配置过滤器

> [!note] 示例
> ```yaml
> spring:
>   cloud:
>     gateway:
>       routes:
>       - id: feignapi
>         uri: lb://FEIGN-SERVICE-PROVIDER
>         predicates:
>         - Path=/feign-api/**
>         filters:
>         - StripPrefix=1
>         - name: RequestRateLimiter
>           args:
>             key-resolver: '#{@remoteAddrKeyResolver}'
>             redis-rate-limiter.replenishRate: 10
>             redis-rate-limiter.burstCapacity: 20
> ```
> - `key-resolver`：用 SpEL 从 Spring 上下文取 Bean。
> - `replenishRate`：令牌桶每秒平均填充速度。
> - `burstCapacity`：令牌桶总量。

### 服务调用链追踪 - Sleuth

> [!abstract] 定位
> Sleuth 对调用链打标，与 **Zipkin** 和 ELK 集成，实现调用链梳理和日志检索；在同调用请求全链路日志加全局唯一 **Trace ID**。

#### Sleuth

> [!note] 数据结构
> - **Trace**：最顶层标记，一次调用请求全程有且仅有一个全局唯一 Global Trace ID（排查线上问题重要线索）。
> - **Span**：每个被调服务分配独立 Span ID；记录 `Parent Span ID` 指向调用发起方（上游）Span ID，梳理上下游顺序。
> - **Annotation**：Span 下更细阶段划分。

> [!note] 设计理念
> ①无业务侵入；②对性能影响最小，提供采样率配置（如只对 20% 请求采样）。

> [!note] 两个核心问题
> ① **Log 系统集成**：埋点信息如何加入业务 Log（用 MDC + Format Pattern，`"%5p [sleuth-traceA,%X{X-B3-TraceId:-},%X{X-B3-SpanId:-},%X{X-Span-Export:-}]"`；MDC 基于 `InheritableThreadLocal`，子线程保留父线程上下文）。
> ② **埋点信息传递**：Sleuth 通过 Filter 向 Header 加追踪信息（Header Name 与 Trace Data 对应）。

#### 整合 Sleuth 追踪调用链路

> [!note] 步骤
> 1-2. 创建项目/pom、启动类（加远程调用逻辑）。
> 3. 配置：`spring.sleuth.sampler.probability=1` 表示采样率 100%（每条都采样）。
> 4. 增加 logback 配置（删除则 sleuth 不生效）。
> 5. 拷贝 traceA 建 traceB，改端口和 app name。
> 6. 启动应用；直接调用 traceB 打印日志；经 traceA 调 traceB，两者首参数一致 = traceId。

#### Zipkin

> [!note] 要点
> 分布式实时数据追踪系统，关注时间维度监控（各阶段耗时），源于 Google《Dapper》论文。
> - 核心功能：**数据收集**（聚合客户端数据）、**数据查找**（不同维度查调用链）。
> - 分为服务端（收集/查找中心 Portal）和客户端（发结构化 Timing 数据）。
> - 组件：① `Collector`（Zipkin Server 守护进程，验证数据并建立索引）；② `Storage`（支持 ES/MySQL，demo 用默认 Cassandra）；③ `Search Engine`（JSON API 查找）；④ `Dashboard`（大盘）。

#### Zipkin 和 Sleuth 集成

> [!note] 步骤
> 1-4. 创建项目/pom（或直接下载 Zipkin jar 命令行启动）；启动类（用 `zipkin2` 的 `@EnableZipkinServer`）；配置（修复启动报错日志）；启动访问。
> 5-7. sleuth 项目加 `spring-cloud-zipkin` 依赖；改两 sleuth 项目配置；启动 EurekaServer/traceB/traceA/Zipkin server；Postman 调 traceB，日志 `true` 表示被采样（未配 zipkin 即便打印也是 `false`）。
> 8. 打开 dashboard：搜 traceB 有 5 个采样；首行时间 = 调 traceB 总耗时，两 span，traceB 占 78%（因 traceA 调 traceB）；点入可见 get 请求；Annotation 是 span 不同阶段；用 traceId 搜出两行（traceA 调 traceB，展示两维度）；微服务依赖分析。

### 消息中间件 - Stream

> [!abstract] 定位
> Stream 对接 [[RabbitMQ]]（经插件实现延迟消息/死信队列），基于 Spring Boot + Spring Integration，实现发布-订阅、消费组、消息分区。支持 RabbitMQ/Kafka/Kafka Streams/Kinesis/PubSub/RocketMQ 等。

> [!note] 三核心概念
> ① **Destination Binders**：创建生产者/消费者模型并集成外部消息组件。
> ② **Destination Bindings**：桥接外部组件与内部生产者/消费者。
> ③ **Message**：生产者与消费者间通用数据结构。
> 应用通过 `inputs`（读）/ `outputs`（发）信道；Binder 作抽象层桥接。不同中间件有不同 binder（如 `spring-cloud-stream-binder-rabbit`）。`@EnableBinding` 将内部通道绑定到外部组件。

#### Stream 快速入门 - 集成 MQ 消费

> [!note] 步骤
> 1-4. 创建项目/pom（Kafka 则换依赖）；启动类；创建消息体；consumer 用 `@EnableBinding(Sink.class)` 绑定信道，`@StreamListener(Sink.INPUT)` 监听消费（Sink.INPUT 默认声明的信道）；配置文件。
> 5. 测试：启动 RabbitMQ（默认端口 15672）；启动 main 自动创建 Queue；进 queue 发消息，日志打印。

#### 实现消息广播

> [!note] 步骤
> 1. 创建自定义 topic 接口。
> 2. consumer 加方法监听该 topic，加 `MyTopic` 信道绑定声明。
> 3. 定义生产者 output，重定义 INPUT/OUTPUT 保证不同（否则启动报同 bean 错），配置绑定两信道到同一 topic。
> 4. controller 调生产者。
> 5-6. 配置；启动两 consumer，controller 调生产者，两 consumer 都出现日志（广播）。

#### 基于消费组实现轮循单播功能

> [!note] 步骤
> 1-4. 创建新 Topic、controller 调新 topic 生产者、consumer 监听绑定新信道、配置消息分组。
> 5. 测试：启两 consumer，调生产者只有一台消费，重发另一台消费（轮询）；加第三台消费组定义为 group-B，调生产者 group-A 一台 + group-B 一台各消费一次（**一条消息只被组内一台消费**）。
> 6. 配置消费分区：SpEL 配置索引参数为 1 的消费者才能消费该分区；启两 consumer，另一索引实例为 1，无论调多少次消息都只被索引实例 1 消费。

#### Stream 本地重试功能

> [!note] 步骤
> 1-3. 新增 topic、controller 方法发消息、改 consumer（线程安全计数器，判断是否被 3 整除，否则抛异常）。
> 4. 配置至少重试 1 次（2 则无法重试）。
> 5. 测试：首次调进异常逻辑（计数器不可被 3 整除），但 RuntimeException 未打印——又重试且成功，异常被抑制不打印。

#### Stream re-queue

> [!note] 与 Retry 区别
> Retry 仅当前 consumer 内重试，消息不加回 RabbitMQ；re-queue 把消息加回 RabbitMQ，同 consumer 组多 consumer 会再次消费。

> [!note] 步骤
> 1-3. 创建 topic、controller 引入、consumer 绑定信道加消费方法。
> 4. 配置：`max-attempts=1`（失败不 retry），消息重新加回 RabbitMQ；不同消费者加同组 `requeue-group`。
> 5. 测试：启两 consumer，发消息；22 秒收到，3 秒后抛异常；3 秒后又收到（re-queue 加回），再 3 秒抛异常（因另 1 条在另一 consumer 被消费）。

#### 死信队列

> [!note] 步骤
> 0. 开启 RabbitMQ 死信队列插件。
> 1-3. 新增 topic、改 controller、注册信道、加 listener。
> 4. 配置：启动自动创建名为 `topic.dlq` 的死信队列。
> 5-6. 进 RabbitMQ 控制台：含 DLX/DLK features 的队列（黄色，自己 topic）可转发到死信队列（绿色，系统自动创建）。
> 7. 向 producer 发 2 次请求抛异常，死信队列消息数 +1；进 dlq 输自定义 consumer topic+group 点 move message，日志显示消息移到自定义 group 并正确消费。

#### 消息驱动中的降级和接口升版

> [!note] 步骤
> 1. 创建 topic、改 producer controller（不同 version message 发不同 queue，或传 version 经 header 到下游）。
> 2. consumer 据 header 的 version 应用不同逻辑。
> 3. 配置文件。
> 4. consumer 加 fallback/降级逻辑（inputChannel = fallback-topic 的 consumer+fallback-group+errors），处理 version=2.0 抛异常后情况。
> 5. 启动发 version=2.0，fallback 逻辑被触发（最后一行）。

### Sentinel 流量防控

> [!abstract] 定位
> Sentinel 流量防控：限流（直接拒绝 / warm up / 匀速排队）、熔断降级、热点参数限流、黑白名单。同一资源可建多条限流规则，`FlowSlot` 依次遍历直到触发或遍历完。

#### Sentinel 入门

##### 流量控制介绍

> [!note] 要点
> 两种统计类型：`grade` 字段——**0**=并发线程数，**1**=QPS；值由 `StatisticSlot` 实时统计。
> `SphU.entry` 定义资源，其内代码受流量控制；`BlockException` 是父类，子类如 `FlowException`（流控）、`DegradeException`（熔断降级）。定义 `FLOW_GRADE_QPS` 规则并绑定资源初始化。
> 路径下生成日志，`7003` 表示该时刻拒绝的请求数。

##### QPS 流量控制

> [!info] 原文此处缺失
> 语料中「QPS 流量控制」小节仅留标题，无正文（见上文 grade=1 即 QPS 模式）。

##### 并发线程数流量控制

> [!note] 要点
> 保护业务线程数不被耗尽（下游不稳定、延迟增 → 吞吐降、线程占用，极端线程池耗尽）。传统线程池隔离代价大（线程多、上下文切换 overhead 大，影响低延时调用）。**Sentinel 并发线程数限流不创建/管理线程池**，仅统计当前请求上下文线程数，超阈值立即拒绝，效果类似信号量隔离。

##### 热点参数限流

> [!note] 要点
> 统计热点数据访问频次最高的 Top K 并限制（如商品 ID、用户 ID）。Sentinel 用 **LRU** 统计最近最常访问热点参数，结合**令牌桶算法**做参数级流控。
> 通过 `SphU.entry(res, args)` 传参；`exit(count, args)` 也必须带对应参数否则统计错误。`@SentinelResource` 注解方法参数会自动传入。用 `ParamFlowRuleManager.loadRules` 更新热点参数规则。

##### 黑白名单控制

> [!note] 要点
> 根据调用方（origin）限制资源是否通过；白名单仅来源在内才通过，黑名单来源在内不通过。
> `AuthorityRule` 配置项：`resource`（资源名）、`limitApp`（黑/白名单，origin 逗号分隔）、`strategy`（`AUTHORITY_WHITE` 白名单 / `AUTHORITY_BLACK` 黑名单，默认白名单）。

##### 熔断降级介绍

> [!note] 要点
> 与流量控制核心代码类似（见上文 `DegradeException`）。

##### Spring 整合

> [!note] 要点
> 1. 引入 pom；注解属性：`fallback` 抛异常时处理，`blockHandler` 触发流控临界值时处理（1.6.0 前 fallback 只处理降级异常 `DegradeException`，不处理业务异常）。使用 `@SentinelResource` 需加切面配置；若用 `blockHandlerClass`，`handleException` 必须 `static`。
> 2. Demo：创建 service 作流控 service；controller 调其 flow 方法；启动控制台：
>    ```
>    java -Dserver.port=8080 -Dcsp.sentinel.dashboard.server=localhost:8080 -Dproject.name=sentinel-dashboard -jar sentinel-dashboard.jar
>    ```
>    改 demo 客户端 pom 加依赖，加启动参数后启 demo。
> 3. 控制台加流控策略，创建成功。
> 4. 测试：刷新多次访问 demo，执行流控方法。
> 5. 配置降级策略：1 秒触发 10 次异常；降级与流控都配时，第 3/6/… 次（%3==0 抛异常）执行 fallback；多次执行触发降级策略则执行 blockHandler。

## 05 服务容器化 - Docker

> [!abstract] 本节主线
> 用 [[Docker]] 容器解决软硬件兼容、微服务资源占用与快速启停问题；理解容器本质（隔离的进程 + 镜像样板间）、Dockerfile 分层构建、网络模式与端口映射，并能上云部署微服务、对接 **Cloud Foundry**。

### 容器是什么

> [!note] 核心价值
> - 用容器通用性解决软件与硬件的兼容性问题（无需针对不同硬件/虚拟化做大量测试）。
> - 每个微服务放入容器；相比虚拟机（需大内存/计算/独立 OS），容器启停极快，契合微服务需求。
> - 康威定律要求开发懂运维不现实；容器搭在统一平台，研发只需懂发布，平台自实现扩缩容。

### 服务容器化技术演进之路

> [!info] 原文此处缺失
> 语料中该小节仅留标题，无正文。

### 如何选择容器技术

> [!info] 原文此处缺失
> 语料中该小节仅留标题，无正文。

### Docker 实战

> [!note] 镜像都很小。

#### Hello-world 镜像

> [!note] 步骤
> 1. 环境：`docker ps` 无容器运行、`docker images` 无镜像。
> 2. 运行 hello world：下载镜像并打印 `Hello from Docker`。
> 3. 再 `docker ps` 发现容器运行后自动退出；`docker ps -a` 查所有容器（含历史）可见 hello-world 曾运行。

#### Redis 镜像

> [!note] 步骤
> 1. 必须加 `redis-server` 表示启动 redis 进程，否则只下载镜像、容器起来但 redis 进程没起。
> 2. `docker ps` 见容器已运行；`docker exec -it <短名> redis-cli` 交互。

#### Nginx 镜像

> [!note] 步骤
> 1. `-p 80:80` 将本地 80 端口映射到容器内 80 端口。
> 2. `docker ps`。
> 3. 页面访问。

### Docker 整体架构

> [!note] 要点
> - `docker commit` 生成镜像，但一般不用，而用 **Dockerfile 自动化构建**，通过堆叠生成新镜像，每步堆叠底层都用 `docker commit` 生成新镜像。
> - 容器加载静态镜像后，会生成可读写层，用户可随意修改，只要容器不销毁修改就保存。

### Docker 环境搭建

#### 下载 docker 脚本

> [!info] 原文此处缺失
> 该小节仅留标题。

#### 运行脚本下载 docker CMD 和 daemon

> [!info] 原文此处缺失
> 该小节仅留标题。

#### Systemctl daemon-reload

> [!note] 要点
> `reload daemon` 保证配置文件生效，每次修改配置文件都这么做。

#### Systemctl restart docker

> [!note] 要点
> 重启 docker（第一次启动也可用）。

#### Docker version

> [!note] 要点
> 检查 docker 版本。

#### 检查 docker 容器和镜像

> [!info] 原文此处缺失
> 该小节仅留标题。

### Docker 生命周期管理

> [!info] 原文此处缺失
> 该小节仅留标题，无正文。

### Dockerfile 实战

> [!note] 指令含义
> - `FROM`：从基础 image 开始。
> - `MAINTAINER`：dockerfile 运维人员名。
> - `RUN`：在容器根目录执行命令。
> - `COPY`：从当前环境 copy 文件到容器。
> - `ADD`：同 COPY，但压缩文件拷贝后自动解压，且可以互联网 URL 为源拷贝。
> - `EXPOSE`：将容器端口暴露并绑定本地（也可启动时做，故不常用）。
> - `VOLUME`：将容器目录绑定本地目录（也可启动时做，不常用）。
> - `ENTRYPOINT` 与 `CMD`：都表容器启动执行命令。`ENTRYPOINT` 多个只执行最后一条；`CMD` 非必然执行——`docker run/start` 不带参数才执行，且若 Dockerfile 无 `ENTRYPOINT` 则执行 `CMD`，否则 `CMD` 作为参数传给 `ENTRYPOINT`。

> [!note] 步骤
> 1. `build` docker file 打包镜像。
> 2. `docker run <镜像名>`：执行所有 RUN 和最后 ENTRYPOINT 及 CMD（取决于启动时是否传命令）。
> 3. 加 `-c` 启动时传命令，则覆盖 dockerfile 中 CMD。

### Docker 网络通信

> [!note] 要点
> Docker 自带默认网络，也可无需插件自定义网络。

#### 默认 none 网络

> [!note] 要点
> 容器外部只能通过命令访问容器，容器间无法通信，容器与外网无法沟通。

#### 默认 host 网络

> [!note] 要点
> 容器与宿主服务器共享一个 IP，同一宿主多容器争夺端口（启动时端口争夺）；因端口冲突，生产不常用。

#### 默认 Bridge 网络

> [!note] 要点
> 容器通过网桥与外网互联，网桥做端口映射（外部访问网桥不同端口映射到不同容器同一端口，即不同容器可用相同端口）；容器也可经网桥不受限访问外网。

#### 自定义 Bridge

> [!note] 要点
> 相比默认 Bridge，做一部分地址转换：容器 1 ping 容器 3 可直接用 host name；默认 Bridge 需用 IP。

#### 自定义 overlay 网络

> [!note] 要点
> 需搭建配置 consul；两个不同服务器的 docker daemon 指向同一 consul，两服务器容器互联同一网络层、共享同一网段；缺点：与外部访问者无法通信。

#### 自定义 macvlan 网络

> [!note] 要点
> 将 mac 地址互联，一个 macvlan 可互联几个容器；有第二个 macvlan 可绑定其他容器；被绑定容器互通，但与外部访问者无法通信。

#### 第三方 flannel 网络

> [!note] 要点
> 需搭建配置 etcd，docker daemon 与 etcd 通信。

#### 第三方 weave 网络

> [!note] 要点
> 容器启动不仅有 bridge 网络，也加入 weave 网络，配置 weave 两服务器互通；外网经 weave 访问容器，但容器访问外网资源经 docker 网络需 NAT 转换较复杂；对无需访问外网的集群安全性较高。

#### 第三方 calico 网络

> [!info] 原文此处缺失
> 该小节仅留标题。

#### 网络方案比较

> [!note] 要点
> **Overlay**：多主机间形成虚拟网络，网络层上还有一层帧封装。**Underlay**：主机间 mac 互通（非虚拟）。

### 微服务部署

> [!note] 要点
> 1. 用阿里云申请机器。
> 2. 启动 RabbitMQ 容器：`5672:5672` 将容器 5672 映射到服务器 5672，`15672:15672` 是管理界面端口；`rabbitmq:management` 是镜像名（含管理及 GUI），无镜像自动下载。
> 3. Redis 容器启动后需告诉容器跑 `redis-server` 命令，以容器形式启动后台进程；镜像名 `redis`。
> 4. `-e` 参数是 MySQL 密码。
> 5. 云服务器通常封掉公网端口，可配置打开某些端口。

#### Eureka Server

> [!note] 步骤
> 6. 构建微服务 Eureka server，配置 hostname 可 localhost（无需对外访问），用 fat jar 编译。
> 7. 通过 scp 上传云服务器。
> 8. 构建 docker build file（build 时先下载 java 并将 jar 加入镜像）。
> 9. 启动镜像：第一个 myregistry 是容器名，第二个是镜像名，`-d` 后台启动。

#### Config server

> [!note] 步骤
> 10. build config server，ip 改云机器私有 ip（无需对外访问），端口为启动 rabbitmq 容器的 5672；Eureka 注册配置也填私有 ip 并用 `prefer-ip-address: true`（以 ip 注册，否则无法注册、无法被其他服务访问）。构建 docker build file → 生成镜像 → 启动容器（名 myconfig）。
> 11. 访问之前 registry Eureka 服务，提示部分服务未 ready；重启 registry 或等一会儿再访问提示消失。

#### 启动应用

> [!note] 步骤
> 1. 改 auth service 的 `application.yml`：`10006` 是容器内端口需映射到服务器端口；`172.19.46.183/6379` 是容器内 redis 地址/端口；`IpAddress` 表示注册到 Eureka 的该应用地址。
> 2. maven install 生成 jar 上传服务器。
> 3-5. 编写 docker file → 生成 image → 运行 image。
> 6. 类似启动其他应用。

### 被隔离的进程：一起来看看容器的本质

#### 容器到底是什么

> [!note] 要点
> 1. 容器是特殊隔离环境，让进程只看到有限信息、不能影响外界。
> 2. 加 `-it` 进入容器内部，执行 `cat /etc/os-release`、`ps`、`exit` 对比内外：容器内是全新 Alpine 系统，看不到外面 Ubuntu，两系统互相隔离，如同"世外桃源"。

#### 为什么要隔离

> [!note] 要点
> 1. 系统安全：让应用运行在严密防护的"沙盒"（Sandbox）。
> 2. 资源隔离：切分一部分资源，让应用只能用指定配额。

#### 与虚拟机的区别是什么

> [!note] 要点
> 1. 容器不直接运行在 Docker 上，Docker 只辅助建隔离环境，容器基于 Linux 操作系统运行。
> 2. 容器与虚拟机都隔离资源、保安全、提利用率；虚拟机虚拟化硬件再装 OS，内外完全隔离。
> 3. 虚拟机虚拟化硬件 + OS 较重，耗 CPU/内存/硬盘。
> 4. 容器直接利用下层硬件和 OS，少一层，节约资源、轻量高效；但多容器共用内核，隔离度不如虚拟机。
> 5. 同样资源，虚拟机只能跑 3 个应用，容器能跑 6 个。
> 6. 两者不互斥，可结合使用。

#### 隔离是怎么实现的

> [!note] 三个 Linux 内核技术
> - **namespace**：创建独立文件系统、主机名、进程号、网络等资源空间，实现全局资源与进程局部资源隔离（给进程盖"小板房"）。
> - **cgroup**（Linux Control Group）：对进程 CPU、内存等资源做优先级和配额限制（给小板房加"天花板"）。
> - **chroot**：更改进程根目录，限制访问文件系统（给小板房"铺地砖"）。

### 容器化的应用：会了这些你就是 Docker 高手

> [!note] 核心概念
> 容器是系统中被隔离的特殊环境，进程可在其中不受干扰运行 → 简化：**容器就是被隔离的进程**。

#### 什么是容器化的应用

> [!note] 要点
> 1. 运行容器先拉取"镜像"（image）再启动容器；基于标准 Linux 系统调用和只读镜像文件，任何系统/容器技术结果一致。
> 2. 镜像=静态"样板间"：把运行进程所需的文件系统、依赖库、环境变量、启动参数等打包整合；无论放哪，OS 都能据其快速重建容器，应用看到一致环境。
> 3. 镜像与 tar/rpm/deb 都打包应用，但最大不同：镜像含应用运行时的整个系统环境，具跨平台便携性和兼容性（Ubuntu 开发 → CentOS 运行，无需考虑环境依赖）。
> 4. "容器化的应用"= 应用不再直接对接 OS，而是封装成镜像交容器运行；**镜像就是静态的应用容器，容器就是动态的应用镜像**。

#### 常用的镜像操作有哪些

> [!note] 要点
> 1. `docker pull` 拉取镜像，`docker images` 列出本地镜像。
> 2. 完整名字 = 名字 + 标签（`:` 连接）：名字表身份（busybox/Alpine/Nginx/Redis），标签表版本（3.15/jammy/1.21-alpine）；特殊标签 `latest` 是默认（只给名字没标签即用 latest）。
> 3. `REPOSITORY`=名字，`TAG`=标签，`IMAGE ID`=唯一标识（如同身份证；同镜像打不同标签 ID 相同）。
> 4. IMAGE ID 十六进制且唯一，支持"短路"：本地用前三位即可定位。
> 5. `docker rmi` 删除镜像（`remove image`）。

#### 常用的容器操作有哪些

> [!note] 要点
> 1. 基本格式：`docker run 设置参数 镜像名或ID [运行命令]`；`-h srv` 是运行参数，`alpine` 是镜像名，后面 `hostname` 是容器内运行程序。
> 2. `docker run` 最复杂：① `-it` 开交互式 Shell 进容器（= `-i`+`-t`）；② `-d` 后台运行（启 Nginx/Redis 等有用）；③ `--name` 起名（可不带，Docker 分配随机名）。用 `docker ps` 查运行状态，`CONTAINER ID` 唯一标识容器。
> 3. `docker exec` 在运行容器中执行另一程序（不创建新容器），最常用 `-it` 开 Shell 进容器（如进 Redis 容器查状态/日志）。
> 4. `docker stop` 强制停止（可用名字或 CONTAINER ID 前三位）。
> 5. 停止后用 `docker ps` 看不到，但 `docker ps -a` 看所有容器（含停止）；`docker start` 重启，确定不要则 `docker rm` 删除（无 `i`，只删容器不删镜像）。
> 6. `docker run --rm`：运行完自动清除容器，省去手工管理。

### 创建容器镜像：如何编写正确、高效的 Dockerfile

#### 镜像的内部机制是什么

> [!note] 要点
> 1. 镜像=打包文件，含应用及运行依赖环境（文件系统、环境变量、配置参数等）。
> 2. 真正麻烦的是文件系统：为保证一致，镜像需包含应用所在 OS 的 rootfs。
> 3. 镜像不含内核（共享宿主内核），但每镜像重复打包 rootfs 会大量冗余 → 创新点：**分层（Layer）**，相同层在镜像间共享。
> 4. 镜像内部由多个只读 Layer 组成，相同层共享，堆叠后用 **Union FS 联合文件系统**合并成最终文件系统。`docker inspect` 看分层（如 nginx:alpine 有 6 个 Layer）；重复层不重复下载、被共享则不删，节约磁盘/网络。

#### Dockerfile 是什么

> [!note] 要点
> 1. Dockerfile = 纯文本"施工图纸"，记录构建指令（选基础镜像、拷贝文件、运行脚本等），每条指令生成一个 Layer，Docker 顺序执行生成新镜像。
> 2. 第一条 `FROM`（选基础镜像，如 busybox）；第二条 `CMD`（指定 `docker run` 默认命令，如 `echo "hello world"`）。
> 3. `docker build` 创建镜像：`-f` 指定 Dockerfile 文件名，后跟"构建上下文"路径（点号=当前路径）；Docker 逐行执行生成 Layer。

#### 怎样编写正确、高效的 Dockerfile

> [!note] 最佳实践
> 1. 基础镜像选择关键：关注安全/大小选 **Alpine**；关注运行稳定选 Ubuntu/Debian/CentOS。
> 2. `COPY` 源文件必须是"构建上下文"路径内，不能随便指定本机文件（需放专门目录，build 时指定上下文到该目录）。
> 3. `RUN` 执行任意 Shell 命令（更新系统/装应用/下载/建目录/编译），通常最复杂；每行末尾用续行符 `\`，命令间用 `&&` 连接保证逻辑一行。
> 4. 超长 RUN 不美观，可把 Shell 命令集中到脚本，用 COPY 拷入再 RUN 执行。
> 5. 变量用 `ARG` 与 `ENV`：`ARG` 变量仅构建过程可见、运行时不可见；`ENV` 变量构建和运行时均可作为环境变量被应用使用。
> 6. `EXPOSE` 声明容器对外服务端口号（对 Node.js/Tomcat/Nginx/Go 微服务有用）。
> 7. 每条指令生成一个 Layer，尽量少用指令、精简合并，避免镜像臃肿。

#### docker build 是怎么工作的

> [!note] 要点
> 1. `docker` 是客户端，真正构建由服务端 **Docker daemon** 完成，故客户端要把"构建上下文"目录打包上传（`Sending build context to Docker daemon`）。
> 2. 构建上下文与 Dockerfile 无直接关系，指定要打包进镜像的依赖文件；`COPY` 只能用基于构建上下文的相对路径（daemon 看不到本地环境）。
> 3. 避免 `.git`/`readme` 等被打包：建 `.dockerignore`（语法同 `.gitignore`）排除。
> 4. 省略 `-f` 时，docker 在当前目录找名为 `Dockerfile` 的文件。
> 5. 构建镜像加 `-t` 指定标签（tag），自动加名字；不提供标签默认 `latest`。

#### 小结

> [!note] 要点
> 1. 镜像由多个只读 Layer 构成，同 Layer 被不同镜像共享，减少存储/传输成本。
> 2. Dockerfile 编写内容稍多。

### 镜像仓库：该怎样用好 Docker Hub 这个宝藏

#### 什么是镜像仓库（Registry）

> [!note] 要点
> Registry = 镜像的"注册中心"，所有镜像 Repository 在此登记；`docker pull` 流程：docker → Docker daemon → Registry，Registry 有镜像才下载到本地。类比手机应用商店。

#### 什么是 Docker Hub

> [!note] 要点
> 未明确指定仓库时，Docker 用默认仓库 **Docker Hub**（hub.docker.com）；含 Docker 官方打包镜像，对公众免费开放，任何人可上传作品。

#### 如何在 Docker Hub 上挑选镜像

> [!note] 要点
> 1. 镜像分：官方镜像、认证镜像、非官方镜像。
> 2. **官方镜像**：Docker 官方高质量（经漏洞扫描/安全检测，支持 x86_64/arm64，文档清晰），约 100 多个，是构建镜像首选与 Dockerfile 范例。
> 3. **认证镜像**（Verified publisher，如 Bitnami/Rancher/Ubuntu）：大公司发布。
> 4. **非官方**：①"半官方"——公司开账号但未认证（如 OpenResty 官方发布但未正式认证，有被冒名风险，需鉴别）；②"民间"——个人上传，测试不全，质量难保证。
> 5. 还应结合下载量、星数、更新历史（"好评"数）判断。
> 6. 非官方镜像用"用户名/应用名"形式（如 bitnami/nginx），`docker pull` 需带用户名，否则默认官方。

#### Docker Hub 上镜像命名的规则是什么

> [!note] 要点
> 1. 直接用默认 `latest` 在生产环境不负责任（版本不可控）；需理解标签含义。
> 2. 标签格式 = 应用版本号 + 操作系统：版本号主.次.补丁，发布前可能 rc 版（候选版本）。
> 3. OS 命名：Alpine/CentOS 是数字版本（alpine3.15）；Ubuntu/Debian 用代号（Ubuntu 18.04=bionic、20.04=focal；Debian 9=stretch、10=buster、11=bullseye）。
> 4. 标签还可加 `slim`/`fat` 表内容精简或含较多辅助工具（slim 小、效率高；fat 大、适合调试）。

#### 该怎么上传自己的镜像

> [!note] 四步
> 1. Docker Hub 注册用户。
> 2. 本机 `docker login` 用注册账号密码认证。
> 3. `docker tag` 给镜像改带用户名的完整名字（或 `docker build -t` 创建时起名）。
> 4. `docker push` 推送；可登网站验证（自动生成页面模板，可补描述/说明）。

#### 离线环境该怎么办

> [!note] 方案
> 1. 内网离线连不上外网，最佳：自建私有 Registry（如 Docker Registry、CNCF Harbor）。
> 2. "笨"办法（应急）：`docker save` / `docker load` 把镜像导出成压缩包/从压缩包导入（易保管传输，可联机拷贝/FTP/U盘）。默认用标准流，一般用 `-o`/`-i` 参数走文件形式。

#### 小结

> [!note] 要点
> 1. Registry 提供综合镜像服务，最基本上传/下载。
> 2. Docker Hub 最大，选镜像看官方认证、下载量、星数等。
> 3. 镜像多版本，据版本号+OS 确认标签。
> 4. 注册后可 `docker tag` + `docker push` 上传。
> 5. 离线可自建私有仓库，或 `docker save`/`load` 存压缩包恢复。

### 打破次元壁：容器该如何与外界互联互通

> [!abstract] 主线
> Nginx/Redis/MySQL 等后台服务在容器"沙盒"里完全隔离无法对外服务；需开"门窗"让应用与外界交换数据。

#### 如何拷贝容器内的数据

> [!note] 步骤
> 1. `docker cp` 在宿主机与容器间拷贝文件（基本数据交换）。示例用 `-d --rm` 后台运行且结束自动删，容器 ID `062`。
> 2. 用法类似 `cp`/`scp`，指定 src/dest 路径；源是宿主机则拷进容器，源是容器则拷出，需用容器名/ID 指明。
> 3. 例：① 本地 `a.txt` 拷进 Redis 容器 `/tmp`：`docker cp a.txt <id>:/tmp`；进容器可见。② 从容器拷出：`docker cp <id>:/tmp/b.txt ./`。

#### 如何共享主机上的文件

> [!note] 步骤
> 1. `docker cp` 偶尔用可应付，频繁文件互通反复拷很麻烦易错。
> 2. 类似虚拟机"共享目录"：容器提供共享宿主机目录，用 `docker run -v 宿主机路径:容器内路径` 挂载（一边改另一边立刻同步）。
> 3. 例：Redis 用 `-v /tmp:/tmp` 共享宿主机 `/tmp`；容器内改文件宿主机即时同步。
> 4. 开发测试极有用：本机只有 Python 2.7 想用 3，拉 Python 3 镜像（隔离不扰系统）→ 本地写代码 → `-v` 共享目录 → 容器内 Python 3 装包跑脚本（比打包镜像/`docker cp` 灵活）。

#### 如何实现网络互通

> [!note] 三种网络模式
> 1. **null**：最简单无网络，允许其他插件自定义。
> 2. **host**：直接用宿主机网络（去掉网络隔离，其他隔离保留），共享 IP/网卡，效率高但缺隔离、易端口冲突；`docker run --net=host` 启 Nginx，本机与容器内 `ip addr` 输出一致（同网卡 ens160、同 IP 192.168.10.208）。
> 3. **bridge**：类似交换机/路由器由软件虚拟，容器和宿主经虚拟网卡接入网桥（docker0）收发；比 host 多虚拟网桥+网卡，效率略低。默认即 bridge，无需显式指定。例：启 Nginx+Redis 用 bridge，容器里 `ip addr` 见虚拟网卡 eth0、IP 172.17.0.2；`docker inspect` 见两容器 IP 172.17.0.2/172.17.0.3，宿主 172.17.0.1，都在 172.17.0.0/16，可 IP 通信。

#### 如何分配服务端口号

> [!note] 要点
> 1. `EXPOSE` 声明容器对外端口；主机端口有限且多服务不能冲突，打包用默认端口易因占用无法启动。
> 2. 解决：加"中间层"由 Docker 统一分配端口号，做本机端口与容器端口"映射"，避免冲突。
> 3. 端口映射用 bridge 模式 + `docker run -p`（`-p` 形式同 `-v`，`:` 分隔本机端口和容器端口）。例：启两个 Nginx 分别跑 80/8080：`-p 80:80 -p 8080:8080`，映射到两容器 80 端口不冲突；`docker ps` 的 PORTS 栏直观看映射。

#### 小结

> [!note] 要点
> 1. `docker cp` 容器与主机互拷文件，适合简单交换。
> 2. `docker run -v` 共享本地目录，免拷贝提效。
> 3. host 模式共享网络栈，效率高但易端口冲突。
> 4. bridge 模式虚拟网桥，容器与主机同私有网段互通。
> 5. `docker run -p` 主机端口映射容器内部端口，解决端口冲突。

## 容器技术 - Cloud Foundry

> [!abstract] 定位
> **Cloud Foundry**（CF）是另一类 PaaS 容器平台：应用经 `cf push` 推送，由平台（Diego/Cell/Router）管理生命周期、路由与扩缩容，适合 Java 类应用部署。

### Cloud Foundry 快速搭建

> [!note] 步骤
> 1. 下载 CF sample 应用。
> 2. build 工程生成 jar。
> 3. 编写 `manifest.xml`（sample 已存在）。
> 4. CF 已提前搭建，用 `cf target` 查看。
> 5. 在 `manifest.xml` 目录 `cf push`：下载 buildpack（sample 用 java buildpack）→ 发布测试环境测试 → 成功自动删测试环境应用 → 重发生产环境。
> 6. 登录 GUI 查发布应用（默认 admin/admin）；`org/space` 可见，或 `cf apps` 查。

### Cloud Foundry 整体架构

> [!note] 要点
> 1. 差异：Docker container 已含应用，CF platform 不含应用，需 `cf push`。
> 2. 经 **BOSH** 兼容底层云平台；应用以多容器形式分布在虚拟机（CELL），Cell 中多容器不各提供各 URL，经 Router 提供统一 URL。
> 3. 红色 logger 可快速集成 ELK；绿色 Capi 业务管理（GUI）；黄色 routing 路由；蓝色 diego 管理虚拟机（CELL，每 Cell 多容器）；数据库记部署信息。
> 4. CCNG 服务器端，记 App 元数据到 CCDB 及块数据系统 CCNG Blostore；发到准生产 Staging，测试成功删之，报 CCNG，CCNG 发正式生产。CLI 先连 Org → Space → 应用。
> 5. 应用以多容器形式发布；service（数据库/鉴权）与 application 经 space 关联，一 space 可启多 application、多 service。Org 管理 Space 权限（读写/新建）。

### Cloud Foundry 环境搭建

> [!note] 步骤
> 1. 单独搭费时，可下 pivot dev 版在笔记本搭。
> 2. `cf` 命令运行（直接下载安装）。
> 3. 需装 dev 插件才能跑 `cf dev`；默认 admin/admin 登录，选 org（一般用 cfdev-org，system 给 CF 自身）；`target` 查看环境；可进图形界面；org 下建新 space；重登选另一 space。

### 实现容器和应用生命周期管理

> [!note] 步骤（常用 cf 命令）
> 1. `cf app <app-name>` 查应用状态。
> 2. `cf env <app-name>` 查 env（用户可提供参数）。
> 3. `cf set-env <app-name> <key> <value>` 改参数；实时生效则再 `cf env` 可见。
> 4. 另一法改 `manifest.xml`：先删旧 app 再重 push。
> 5. `cf logs <app-name>` 实时查 log（类似 `tail -f`），加 `recent` 看历史；CELL=虚拟机 log，APP=应用 log。
> 6. `cf scale -help`：实例数即核数；增实例数/内存，只增实例数不影响应用，调内存则重启（启停很快，不同于 cf push 先演练再启）。

### Cloud Foundry 网络通信

> [!note] 要点
> 1. 经 gorouter；CF 适合 Java 等应用部署，后台集群服务更适合 Docker。
> 2. 应用隔离经容器隔离实现。
> 3-4. 查默认绑定 URL。
> 5. 改绑定 URL：先查已存在 domain；不同则需 `cf create-domain <org-name> <new-domain>`；用新 domain 绑 URL：`cf map-route <app> <domain-name> -n <host-name>`；GUI 可见；访问该 URL 无法访问（因未 DNS 解析到 CF router），需客户端 hosts 加。
> 6. 删绑定 URL：`cf unmap-route` 解绑应用与 router（router 仍存在）；再彻底删 router；也可删 domain。

### 蓝绿发布

> [!note] 步骤
> 1. 先 blue app 与 CF router 用 `spring-music-blue.dev.cfdev.sh` 发布（对内访问），测试成功再发正式对外 URL。
> 2. 发第二版（green）同样先 `spring-music-green.dev.cfdev.sh` 对内测试；成功发正式对外 URL（与 blue 正式 URL 相同）。此时 green/blue 各 20 实例，50% 概率分到各自 → 实现蓝绿发布；旧版失效则删 blue 正式对外绑定。
> 3. 实例：① 改 manifest.xml 加静态 route；② `cf push`；③ `cf apps` 查或进控制台；④ 绑对外 URL（hostname 用 spring-music 去 blue）；route 中有两 URL；⑤ #2-#4 发 green app；⑥ 测蓝-绿一段时间删 blue 对外绑定。

### 数据服务

> [!info] 原文此处缺失
> 该小节仅留标题，无正文（K8S 章节从 3018 行开始）。

## 07 容器编排 - Kubernetes

> [!abstract] 本节主线
> [[Kubernetes]]（K8S）是生产级容器编排与集群管理系统。从 minikube 本机环境 → 核心架构（Master/Node 组件）→ YAML 声明式 API → Pod/Job/Deployment/DaemonSet/Service/StatefulSet/PV 等核心对象，构建云原生应用的完整生命周期管理。

### K8S 整体架构

> [!info] 原文此处缺失
> 语料中该小节仅留标题，无正文（整体架构见下方「Kubernetes 的基本架构」）。

### K8S 基础集群搭建

> [!note] 步骤
> 1. 一个 master 节点、两个 node。
> 2. 需访问 google 外网，每台机器执行命令。
> 3. master 用 `init` 初始化 kubernetes，网络用 flannel，`-apiserver-advertise-address` 用本地 ip，`pod-network-cidr` 中 ip 为 10.244.0.0（云机器私有地址）；日志末尾会提示后续操作。
> 4. 按提示在主节点执行命令。
> 5. `apply yaml`（yaml 来自提示地址）。
> 6. `kubectl get node` 查 master 节点信息。
> 7. 另两个节点用提示命令加入集群。

### K8S 快速入门

> [!note] 部署 Nginx 容器
> 1. 编写 yaml 文件。
> 2. `kubectl apply -f` 执行 yaml。
> 3. `kubectl describe pod <pod-name>` 查 pod 详情。
> 4. `kubectl get pod -o wide` 查 cluster 概述，发现 nginx 启动在 node（training4）而非执行命令的 master。
> 5. 登录另一 node 执行 docker 命令查 nginx 情况。
> 6. `kubectl exec` 在 master 上查 node 中 docker 信息（如 `ls /`）；也可直接登录 node 的 docker。
> 7. 建 Deployment yaml，执行后 `kubectl get deployment` 查；查 pod 发现启 3 个 POD（与 yaml 一致），分启在 training4/training5。
> 8. 改 deployment 动态配置（`vi` 改 `replicas` 为 4），查 deployment 现 4 节点。
> 9. 另一法直接改 yaml 重新 `apply` 再查。

### K8S 调度原理剖析与 Pod 生命周期管理

#### POD 生命周期

> [!note] 要点
> 1. Volume 被 POD 中不同容器共享，网络也是；service mesh 模式可用一个 POD（一个边车容器 + 一个业务容器）。
> 2. POD 停止一般不直接 stop，而是停其对外的网络；需完全停则用 deployment 停止命令（将 `nginx-deployment` 的 replica 改为 0 → 全部停止）。

#### 资源限制

> [!note] 要点
> 将 POD 部署到选定资源 node：如把某机器（training5）标记 `disktype=ssd`；改 app yaml 的 label 指向 `disktype=ssd`，重新部署会选到该 ssd 机器；删除当前 pod（删除非暂停，暂停用 `kubectl cordon` 之类）。

#### 调度约束

> [!info] 原文此处缺失
> 语料中该小节仅留标题，无正文（即"什么样的应用调度到什么样的 POD 上"）。

#### 健康检查

> [!note] 两类 Probe
> - **LivnessProbe**：查到容器有问题会重启容器。
> - **ReadinessProbe**：查到容器有问题会停止该容器对外服务。
> - `readinessProbe`：蓝色框是检查动作（如 http get 访问 index.html 是否成功，失败则停服务）；绿色框参数 `initialDelaySeconds`（延迟多久开始检查）、`periodSeconds`（间隔多久检查一次）。
> - `livenessProbe`：检查文件 test 是否存在。

### K8S 控制器管理原理剖析与实战

> [!note] 控制器关系
> 1. 不同 POD 有不同副本，合并实现同一功能 → **replicaSet** 概念。
> 2. replicaSet 之上是 **deployment**：通过一套/多套 replicaSet 把应用部署在多 node 多 POD 实现负载均衡，还负责 POD 中应用的迭代升级。
> 3. 短作业运行一次就退出用 **Job**。
> 4. POD 名称不变用 **Stateful**。
> 5. **DaemonSet** 保证单节点 POD 只启一个。
> 6. 每次改 deployment yaml 重新 apply，replicaSet 就会改变，每个 replicaSet 对应启相应数量 POD。
> 7. 滚动升级：改 deployment yaml 镜像版本进行滚动升级；`kubectl rollout history` 查历史版本；重新 apply 新版本后 history 多一版本；查 POD 发现老 POD 正在删；需回滚用 `--to-revision` 指定版本 1。

### 排错

> [!note] 常见问题
> 1. `kubeadm init` 默认从 k8s.gcr.io 拉镜像，国内网络问题报错 → 需打通网络。
> 2. 证书错误：一般 `kubeadm init` 后还需参考日志执行另外 3 条命令（见集群搭建章节）；若没 run，`kubectl apply` 报该问题 → 用相应命令解决。
> 3. 网络错误：需重新用网络配置刷新网络。
> 4. 配置生效错误：`wq` 报错时会校验错误。

### K8S 服务发现与负载均衡原理剖析与实战

> [!note] 四种服务暴露方式
> - **NodePort**：基于 ClusterIP，同时绑定在每个 node 指定端口上。
> - **LoadBalancer**：跨多个节点形成负载均衡，用统一 ip 和端口访问（云供应商 LB）。
> - **Ingress**：对外提供统一 URL 访问。

#### ClusterIP

> [!note] 要点
> 1. Service 默认访问方式是 ClusterIP；Service 是 POD 对外网络访问方式，不仅让 POD 间用虚拟 IP 形成集群，还提供对外地址和端口；默认用内部 IP 和端口，只给 K8S 集群内部使用。
> 2. 外部用户需访问则启动一个 proxy（一般测试环境用）；生产需改配置为自定义对外暴露方式。

#### NodePort

> [!note] 要点
> Service 的 ip 和端口是虚拟的，可绑定到多个物理机端口。

#### LoadBalancer

> [!note] 要点
> 访问 K8S 不需知道某物理机 ip，用云供应商的 LB。

#### Ingress

> [!info] 原文此处缺失
> 该小节仅留标题，无正文。

#### 服务发现

> [!note] 步骤
> - 例：这些 POD 都是内网地址、都部署了 Nginx。
> - 创建新 service 作负载均衡：`spec.selector` 需和上面 Nginx 的 `labels:app` 一样才能选中。
> - 外部通过该 ip 和端口访问后端服务。
> - 模拟容器内通过 `服务名.namespace.端口` 访问后端（内部沟通）；启动一个 POD 并进入，下载 nginx 的 index.html。
> - 外部访问：改 service yaml 加 `type: NodePort`，`nodePort` 为外部访问端口 3000；通过外网 ip+端口访问。

### K8S 系统分层架

> [!note] 要点
> 若 `kube-dns` 的 svc 和 ep 有问题（显示不一致），需重新用 yaml 刷新 svc 和 ep。

### K8S 存储原理和实战

#### EmptyDir

> [!note] 要点
> 系统生成目录映射到 POD，POD 中所有容器共享该目录；重新 apply 不成功（改了卷无法自动扩容），需重新删除 POD 再 apply；mount 结果中 emptyDir 对应本机 `/dev/vda1`（系统自动生成）。

#### hostPath

> [!note] 要点
> emptyDir 当 pod 消亡目录也消亡；HostPath 指定本地目录，与每台服务器物理目录相关，POD 消亡物理目录仍在；但不支持高可用（物理机存储出错数据丢失）。

#### Storage Provider

> [!note] 要点
> 需网络提供商提供存储块设备。

#### PV -> PVC

> [!note] 步骤
> 1. 无需关心底层存储设备。
> 2. 实例：搭建 NFS server；将 `/mnt` 目录映射到同一网段；重启 nfs，`showmount` 见改动生效。
> 3. 另一台机器创建 PV yaml：`storageClassName` 为 NFS 类型，`nfs` 节点提供目录和 server 信息，`capacity`/`accessModes`/`persistentVolumeReclaimPolicy` 提供存储配置；创建成功。
> 4. 创建 PVC yaml：`storageClassName` 需与 PV 一致。
> 5. 改 POD yaml 让 `claimName` 与 PVC 的 `metadata.name` 一致。

### K8S 认证授权原理剖析与实战

> [!note] 要点
> API Server 进行认证和授权。

#### 认证

> [!note] 要点
> 1. **service account** 与用户区别：service account 代表一个系统（如云平台监控器），所有登录该监控器的人用同一 service account，可给更多用户使用；生产尽量多用 service account。
> 2. 尽量使用 Token。

#### 授权

> [!note] 要点
> **cluster role** 可跨 namespace 进行权限管理，比 role 更（广）。

#### 实战

> [!note] 步骤
> 1. 查 apiserver 的 yaml，auth 模式是每个 Node 做 auth 且启用了 RBAC。
> 2. 创建 service account、role、rolebinding：① 用 `---` 分割 yaml（第一部分建 service account，第二建 role，第三绑定）；② role 中 `apiGroups` 为空表示可操作任意 api（v1/v2 等）；③ role 中 `resources` 含 `pods`（可对 pod 操作，对 node/master 无权限），`verbs` 表动作（get/list/watch=读/查询/监控）。apply 后。
> 3. 查 service account。
> 4. secret 中自动生成 token。
> 5. 查 token。

### 如何实现集群访问的安全性、可用性、完整性

> [!note] 安全三特性
> - **机密性（Confidentiality）**：确保数据仅被授权人员访问；措施：加密、访问控制、身份验证。
> - **完整性（Integrity）**：确保传输/存储/处理中不被篡改；措施：数据校验、备份、数字签名。
> - **可用性（Availability）**：确保系统服务需时可用；措施：灾备、冗余部署、容错设计、监控维护。
> - 高级用户可访问低级用户，反之不可。

#### 机密性

> [!note] 要点
> ① 安全级别从"知道什么→拥有什么→是什么"：知道什么（如密码）可能被监听；拥有什么（如密钥）难快速复刻；是什么（虹膜/指纹）更强。② 多因素认证（提供知道什么 + 拥有什么）。③ K8S 用 basic 和 token 认证实现高级身份认证。

#### 完整性

> [!note] 要点
> 1. yaml 文件是全量、最终状态的，避免多次修改后忘记改了什么。

#### 可用性

> [!info] 原文此处缺失
> 语料中该小节仅留标题，无正文。

### K8S 集群监控

> [!note] 三类信号
> - **Metrics**：将数据按不同维度聚集。
> - **Tracing**：对业务流按请求的聚合，知微服务关系及调用情况。
> - **Logging**：记录导致系统失败的原因。

#### Prometheus

> [!note] 要点
> Fluentd 比 Kibana 支持更大吞吐量。

#### Helm

> [!note] 要点
> 通过包管理将底层 K8S 部署隐藏。

### 走近云原生：如何在本机搭建小巧完备的 Kubernetes 环境

#### 什么是容器编排

> [!note] 要点
> 容器之上的管理、调度工作就是"容器编排"（Container Orchestration）。

#### 什么是 Kubernetes

> [!note] 要点
> Kubernetes 就是一个生产级别的容器编排平台和集群管理系统。

#### 什么是 minikube

> [!note] 要点
> 1. K8S 一般跑大规模计算集群，管理严，个人难有实操环境。
> 2. 官网推荐两个本机搭建工具：kind 和 minikube，都能跑完整 K8S。
> 3. **kind**（Kubernetes in Docker）功能少、简单、启动快，但缺 Dashboard/网络插件等标准功能，难定制，适合有经验者快速开发测试，不太适合学习研究。
> 4. **minikube**："迷你"版 K8S，执行文件不到 100MB、镜像不过 1GB，却集成绝大多数功能（核心编排 + Dashboard/GPU/Ingress/Istio/Kong/Registry 等插件），建议专栏选它学习。

#### 如何搭建 minikube 环境

> [!note] 步骤
> 1. minikube 最新 1.25.2，支持 K8S 1.23.3；不在 apt/yum 仓库，需自己下（Go 开发，单二进制无依赖，`curl`/`wget` 即可）。装完 `minikube version` 验证。
> 2. 还需客户端 `kubectl`（与 minikube 独立项目，不含在内）；minikube 提供简化安装：`minikube kubectl`（下载匹配版本存于 `.minikube/cache/...`，用来对 K8S 发号施令）。
> 3. 两个客户端：minikube 管集群环境，kubectl 操作实际功能（比 Docker 复杂些）。

#### 实际验证 minikube 环境

> [!note] 步骤
> 1. `minikube start` 从 Docker Hub 拉镜像启动；可加 `--kubernetes-version` 明确版本。
> 2. `minikube status` / `minikube node list` 查状态：仅一个节点名"minikube"，类型 Control Plane，含 host/kubelet/apiserver 三服务，IP 192.168.49.2。
> 3. `minikube ssh` 登录节点（虚拟但用起来同实机）。
> 4. `kubectl version` 查版本（minikube 自带 kubectl 需加 `minikube kubectl --` 前缀，建议用 `alias` 写 `.bashrc` 并加 `kubectl completion` 自动补全）。
> 5. 运行 Nginx：`kubectl run ... --image=nginx`（自动拉取运行）；涉及核心概念 **Pod**（"穿了马甲"的容器），`kubectl get pod` 类似 `docker ps`。

#### 小结

> [!note] 要点
> "云"现在指 Kubernetes；"云原生"= 应用开发/部署/运维都向 K8S 看齐，用容器/微服务/声明式 API 等技术，保证全生命周期在 K8S 环境实施（"原住民"而非"移民"）。

### 自动化的运维管理：探究 Kubernetes 工作机制的奥秘

#### 云计算时代的操作系统

> [!note] 要点
> 1. K8S 是生产级容器编排平台和集群管理系统，能创建/调度容器、监控/管理服务器，可视为集群级操作系统，主要功能资源管理和作业调度。
> 2. Linux 用户是 Dev/Ops 两类，K8S 里只有一类：**DevOps**；云原生兴起使开发早期就要考虑部署运维，运维也需早期介入开发。

#### Kubernetes 的基本架构

> [!note] 要点
> 1. 架构图（略）。
> 2. 采用"控制面/数据面"（Control Plane/Data Plane）架构；计算机称"节点"（Node，实机或虚机），少量作控制面管理维护，大部分归数据面跑业务。
> 3. 控制面节点叫 **Master Node**（简称 Master），集群大脑/心脏；数据面叫 **Worker Node**（Worker/Node），手和脚。
> 4. Node 数量多构成资源池，K8S 在其中分配资源调度应用；资源"池化"后可在集群任意增删节点。
> 5. `kubectl` 是客户端工具，位于集群外，理论上不属于集群。
> 6. `kubectl get node` 见当前 minikube 仅一个 Master（Node 不见）——因 Master/Node 划分不绝对，小规模低负载时 Master 也可承担 Node 工作（minikube 即既是 Master 又是 Node）。

#### 节点内部的结构

> [!note] 要点
> 节点内部由模块构成，分**组件（Component）**和**插件（Addon）**两类；组件实现核心功能（无则 K8S 无法启动），插件是附加功能（不装不影响运行）。

#### Master 里的组件有哪些

> [!note] 4 个组件
> 1. **apiserver**：Master 同时也是整个 K8S 唯一入口，对外 RESTful API + 验证/授权；其他组件只能与它通信（联络员）。
> 2. **etcd**：配置管理员，只与 apiserver 直接联系（其他组件读写 etcd 须经 apiserver）。
> 3. **scheduler**：负责容器编排，检查节点资源状态把 Pod 调度到最适合节点（部署人员）；须经 apiserver 获 etcd 中的节点/Pod 信息。
> 4. **controller-manager**：维护容器/节点等资源状态，实现故障检测/服务迁移/应用伸缩（监控运维）；须经 apiserver 获 etcd 信息。
> 5. 这 4 个组件也被容器化跑在 Pod 里，用 `kubectl -n kube-system` 查状态。

#### Node 里的组件有哪些

> [!note] 3 个组件
> 1. **kubelet**：Node 代理，管 Node 绝大部分操作，唯一能与 apiserver 通信（状态报告/命令下发/启停容器），"小管家"。
> 2. **kube-proxy**：Node 网络代理，只管容器网络通信（为 Pod 转发 TCP/UDP 数据包），"小邮差"。
> 3. **container-runtime**：容器/镜像实际使用者，在 kubelet 指挥下创建容器、管 Pod 生命周期，"苦力"；K8S 不限定必须是 Docker，可换 containerd/CRI-O 等（此处用 Docker）。
> 4. 仅 kube-proxy 被容器化；kubelet 因要管整个节点，容器化会限制能力，须在 container-runtime 外运行（`docker ps` 找不到，需用 `ps`）。
> 5. 工作流程：① 每 Node kubelet 定期向 apiserver 上报状态→存 etcd；② kube-proxy 实现 TCP/UDP 反向代理让容器对外稳定服务；③ scheduler 经 apiserver 得节点状态调度 Pod→apiserver 下发命令给某 Node kubelet→kubelet 调 container-runtime 启动容器；④ controller-manager 经 apiserver 得实时状态监控异常并调节恢复。

#### 插件（Addons）有哪些

> [!note] 要点
> 1. 跑全组件即功能齐全集群；"好用"需装附加功能（插件）。
> 2. `minikube addons list` 查插件列表。
> 3. 重要两插件：**DNS**（集群内域名解析，微服务/服务网格基础，必备）、**Dashboard**（图形化操作界面，支持中文）。
> 4. `minikube addons enable dashboard` 自动浏览器打开 Dashboard。

#### 小结

> [!info] 原文此处缺失
> 语料中该小节仅留标题，无正文。

### YAML：Kubernetes 世界里的通用语

#### 声明式与命令式是怎么回事

> [!note] 要点
> 1. K8S 用的 YAML 有关键特性"**声明式**（Declarative）"，对应"**命令式**（Imperative）"。
> 2. Docker 命令/Dockerfile、大多编程语言属命令式：交互强、重顺序过程，须逐步教计算机。
> 3. 声明式：不关心具体过程、重结果，只告目标状态，它自己想办法完成，自动化/智能化更高。

#### 什么是 YAML

> [!note] 要点
> YAML 是 JSON 超集，支持整数/浮点/布尔/字符串/数组/对象；比 JSON 语法简单清晰：
> - 空白与缩进表层次（类似 Python），不用花括号方括号。
> - 可用 `#` 注释（比 JSON 强）。
> - 对象 Key 不需双引号；数组用 `-` 开头清单（类似 Markdown）。
> - `:` 和 `-` 后必须空格。
> - `---` 分隔多 YAML 对象。

#### 什么是 API 对象

> [!note] 要点
> 1. YAML 是"语法"，还须有"词汇"表"语义"——即 K8S 抽象出的概念 **API 对象**（源自 apiserver）。
> 2. apiserver 是系统唯一入口，用 HTTP URL 资源理念、RESTful GET/POST/DELETE，故称 API 对象。
> 3. `kubectl api-resources` 查支持的所有对象："NAME"是名字（ConfigMap/Pod/Service），"SHORTNAMES"是简写（Pod=po，Service=svc）。
> 4. `kubectl --v=9` 显示详细执行过程（发出的 HTTP 请求），如向 8443 端口发 GET `/api/v1/namespaces/default/pods`。

#### 如何描述 API 对象

> [!note] 要点
> 1. 声明式用 `kubectl apply -f` 描述创建（YAML 说明目标状态）；命令式用 `kubectl run`（类似 Docker）。
> 2. 借鉴 HTTP 报文，把 API 对象描述分"header"和"body"。
> 3. **header** 三字段：`apiVersion`（操作资源的 API 版本，如 v1/v1alpha1/v1beta1）、`kind`（资源类型，Pod/Node/Job/Service）、`metadata`（标记对象的元信息，如 name、labels）。
> 4. **body** 与对象特定相关，表现为 `spec` 字段（specification，期望状态 desired status）。
> 5. `kubectl apply` / `kubectl delete -f` 用 YAML 创建/删除对象，对象在哪节点、怎么创建完全不操心。

#### 如何编写 YAML

> [!note] 技巧
> 1. 权威答案：官方参考文档（kubernetes.io/docs/reference/kubernetes-api）。
> 2. ① `kubectl api-resources` 显示资源对应 API 版本和类型（如 Pod=v1，Ingress=networking.k8s.io/v1），照写绝对不错。
> 3. ② `kubectl explain` 是自带 API 文档，给字段详细说明（如 `kubectl explain pod`）。
> 4. ③ 让 kubectl "代劳"生成文档样板：`--dry-run=client -o yaml`（空运行 + 生成 YAML），免去打字对齐；可定义成 Shell 变量（如 `$out`）省事。今后多用 YAML 声明式 + `kubectl apply`，少直接用 `kubectl run`。

#### 小结

> [!info] 原文此处缺失
> 语料中该小节仅留标题，无正文。

### Pod：如何理解这个 Kubernetes 里最核心的概念

#### 为什么要有 Pod

> [!note] 要点
> 1. "Pod"原意"豌豆荚"，引申"舱室/太空舱"；多进程协作完成任务时单容器隔离带来麻烦。
> 2. 都放一个容器可运行，但违背容器"独立封装一个进程一个应用"初衷，难管理。
> 3. 解决：容器外建"收纳舱" Pod，多容器既相对独立又小范围共享网络/存储，永远"绑一起"。`spec.containers` 是数组可定义多容器（"小板房"→"齐全生活环境"）。

#### 为什么 Pod 是 Kubernetes 的核心对象

> [!note] 要点
> 1. Pod 对容器"打包"，内部容器整体调度运行，绝不分离；Pod 属 K8S 可不碰下层容器任意定制。
> 2. K8S 让 Pod 编排容器，把 Pod 作应用调度部署最小单位 → K8S 世界"原子"。
> 3. 从 Pod 扩展出 ConfigMap/Job/Deployment 等重要 API 对象；所有资源直接或间依附 Pod，功能都须经 Pod 实现。
> 4. 通常不直接创建 Pod（太脆弱），需 Job/CronJob/Deployment 等增添功能才投产。

#### 如何使用 YAML 描述 Pod

> [!note] 要点
> 1. Pod 也是 API 对象，必有 apiVersion/kind/metadata/spec 四部分。
> 2. `apiVersion`/`kind` 对 Pod 固定 v1/Pod。
> 3. `metadata` 应有 name（K8S 所有资源都必须有名字，这是约定）和 labels（任意 Key-Value 归类，如 env=dev/test/prod、region:north/south、tier=front/middle/back）。
> 4. `spec` 关键信息中介绍最重要 `containers`，其他 hostname/restartPolicy 课后查。
> 5. `containers` 是数组，元素为 container 对象；container 必须有 `name` 和 `image` 字段，否则报数据验证错误。例 busy-pod：镜像 busybox:latest，拉取策略 IfNotPresent，定义 os/debug 环境变量，启动命令 /bin/echo，参数输出环境变量。

#### 如何使用 kubectl 操作 Pod

> [!note] 要点
> 1. `kubectl apply` / `kubectl delete -f` 用 YAML 创建/删除。
> 2. 也可直接 `kubectl delete <name>`（因 YAML 定义了 name）。
> 3. Pod 不在前台运行（默认 `-d`），用 `kubectl logs` 看标准输出流（如 busy-pod 显示两环境变量值）。
> 4. `kubectl get pod` 查 Pod 列表和状态。
> 5. 状态异常（如 CrashLoopBackOff）用 `kubectl describe` 调试，关注末尾 Events；busy-pod 只执行 echo 就退出，K8S 默认重启 → 反复停止-启动循环。
> 6. 删 busy-pod，用 ngx-pod.yml 启 Nginx 服务（多数 Pod 工作方式），`kubectl logs` 也输出 Nginx 日志。
> 7. `kubectl cp` / `kubectl exec` 类似 Docker，但 exec 格式有小差异：Pod 后加 `--` 分隔 kubectl 与 Shell 命令。

#### 小结

> [!note] 要点
> 1. 多进程协作难用单容器描述 → Pod 打包多容器保证整体调度。
> 2. Pod 是 K8S 管理应用最小单位，其他概念都从它衍生。
> 3. Pod 用 YAML 声明式描述，关键字段 `spec.containers`（名字/镜像/端口等）。
> 4. 操作命令多类似 Docker（run/cp/exec），但有的有小差异。

### Job/CronJob：为什么不直接用 Pod 来处理业务？

#### 为什么不直接使用 Pod

> [!note] 要点
> 1. K8S 用 YAML 描述资源，业务简化成对象（内部属性、外部联系、互相协作），由 K8S 自动处理类似面向对象。
> 2. 面向对象两原则恰描述 K8S 设计："单一职责"和"组合优于继承"；Pod 已完善管理容器，不应画蛇添足扩充功能，保持独立，功能由其他对象"组合"进去。

#### 为什么要有 Job/CronJob

> [!note] 要点
> 1. 两类业务：长时间运行"在线业务"（Nginx/Node.js/MySQL/Redis，永远在线）和短时间运行"离线业务"（日志分析/数据建模/视频转码，运行一段时间必退出）。离线业务调度策略不同（超时/状态检查/失败重试/取结果）。
> 2. 这些特性与容器管理无必然联系，由 Pod 实现会违背单一职责，应分离到另一对象控制 Pod。
> 3. 离线业务分"临时任务"（Job）和"定时任务"（CronJob）。

#### 如何使用 YAML 描述 Job

> [!note] 要点
> 1. YAML 头：`apiVersion` 是 `batch/v1`，`kind` 是 Job，`metadata` 有 name/labels。
> 2. 记不住用 `kubectl explain job`；生成样板不能用 `kubectl run`（只能建 Pod），要用 `kubectl create <类型名>`。
> 3. 与 Pod 像但不一样：`spec` 多 `template` 字段又套一个 `spec`（组合模式，template 嵌入 Pod，Pod 受 Job 管理不直接和 apiserver 打交道，无需重复头字段，是"无头"Pod）。因 Job 特殊性，`spec` 多加 `restartPolicy`：OnFailure=失败原地重启容器，Never=不重启让 Job 重调度新 Pod。

#### 如何在 Kubernetes 里操作 Job

> [!note] 要点
> 1. `kubectl apply` 创建 Job 对象。
> 2. `kubectl get job` / `kubectl get pod` 查状态；Pod 被 Job 管理不反复重启报错，显 Completed（任务完成），Job 列成功作业数如 1/1；Pod 自动关联名字（Job 名+随机串）。
> 3. 重要控制字段（在 spec 下、非 template 下，属 Job 级）：completions/parallelism 等。
> 4. 例 sleep-job：随机睡眠模拟长作业，15 秒超时、最多重试 2 次、共运行完 4 个 Pod、同时最多并发 2 个；`kubectl get pod -w` 实时观察排队/创建/运行；4 个 Pod 都 Completed，Job 完成数 4/4。

#### 如何使用 YAML 描述 CronJob

> [!note] 要点
> 1. `kubectl create cj`（简写 cj）加 `--schedule` 创建样板；连续三层 spec 嵌套：第一 CronJob 自身、第二 `jobTemplate` 定义 Job、第三 `template` 定义 Pod。
> 2. 除 `jobTemplate`，新字段 `schedule` 用标准 Cron 语法定义周期运行规则。
> 3. 用法与 Job 几乎一样：`kubectl apply` 创建，`kubectl get cj` / `kubectl get pod` 查状态。

#### 小结

> [!note] 要点
> 1. Pod 是最小调度单元，应保持独立不加多余功能。
> 2. 离线业务用 Job（临时任务）/CronJob（定时任务）。
> 3. Job 关键字段 `spec.template`（内含 Pod 模板），重要字段 completions/parallelism。
> 4. CronJob 关键字段 `spec.jobTemplate` + `spec.schedule`。

### ConfigMap/Secret：怎样配置、定制我的应用

#### ConfigMap/Secret

> [!note] 要点
> 配置分两类：① **明文配置**（不保密，如服务端口/运行参数/文件路径）② **机密配置**（敏感需保密，如密码/密钥/证书）。K8S 定义两个 API 对象：**ConfigMap** 存明文，**Secret** 存秘密，本质都是字符串。

#### 什么是 ConfigMap

> [!note] 要点
> 1. `kubectl create cm` 创建样板（简写 cm）。它没有 `spec` 字段——因存的是静态字符串非容器，无需 spec 说明运行时规格。
> 2. 用 `data` 字段存数据；`kubectl create cm --from-literal=k=v`（Key-Value 结构）。
> 3. `kubectl apply` 创建后，`kubectl get` / `kubectl describe` 可见 Key-Value 已存入 etcd，供其他 API 对象使用。

#### 什么是 Secret

> [!note] 要点
> 1. Secret 结构与 ConfigMap 类似，但细分多类：私有镜像仓库认证、身份凭证、HTTPS 证书私钥、一般机密信息。
> 2. 用 `kubectl create secret generic --from-literal=...` 创建；kind 由 ConfigMap 变 Secret，后同是 `data` 字段 Key-Value。
> 3. name 值是一串"乱码"而非明文（Secret 不同点：Base64 编码，非真正加密；可自己用 `echo -n ... | base64` 编码写入 YAML，注意 `echo -n` 去换行）。
> 4. 创建/查看同 ConfigMap（`kubectl apply` / `get` / `describe`）。

#### 如何使用

> [!abstract] 主线
> ConfigMap/Secret 只是 etcd 里的字符串，须以某种方式"注入"Pod 让应用读取；与 Docker 一样两种途径：**环境变量**和**加载文件（Volume）**。

##### 如何以环境变量的方式使用 ConfigMap/Secret

> [!note] 要点
> 1. `containers` 里的 `env` 定义容器可见环境变量。
> 2. 除简单 `value`，可用 `valueFrom` 从 ConfigMap/Secret 获取值，实现配置与应用解耦。
> 3. `valueFrom` 嵌套深，用 `kubectl explain` 看：可 `configMapKeyRef` 或 `secretKeyRef`，再指定对象 `name` 和里 `key`（注意 name 是 API 对象名非 Key-Value 名）。
> 4. 例：env 中 COUNT/GREETING 用 `configMapKeyRef`（name=info），USERNAME/PASSWORD 用 `secretKeyRef`（name=user）；`kubectl apply` + `kubectl exec` 验证生效。

##### 如何以 Volume 的方式使用 ConfigMap/Secret

> [!note] 要点
> 1. K8S 为 Pod 定义"Volume"（存储卷），类似虚拟机磁盘。
> 2. 可为 Pod 挂载多 Volume 供访问（类似 `docker run -v`，功能更强）。
> 3. 在 `spec` 加 `volumes` 字段定义卷名并引用 ConfigMap/Secret；Volume 属 Pod 不属容器，与 `containers` 同级。
> 4. 用 `volumeMounts` 的 `mountPath`/`name` 把卷挂到容器某路径；好处：以 Volume 统一抽象所有存储（现支持 ConfigMap/Secret，将来支持临时卷/持久卷/动态卷/快照卷），扩展性好。ConfigMap/Secret 变目录，Key-Value 变文件（文件名=Key）。
> 5. 环境变量适合短字符串，Volume 适合大数据量配置文件（Pod 里加载成文件让应用读）。

#### 小结

> [!note] 要点
> 1. ConfigMap 记 Key-Value 字符串，描述字段 `data` 非 `spec`。
> 2. Secret 类似也用 `data`，但数据须 Base64 编码起保密效果。
> 3. Pod `env.valueFrom` 引用 ConfigMap/Secret 变环境变量。
> 4. Pod `spec.volumes` 引用变存储卷，`spec.containers.volumeMounts` 加载成文件。
> 5. 大小无限制，小数据用环境变量，大数据用存储卷。

### Deployment：让应用永不宕机

#### 为什么要有 Deployment

> [!note] 要点
> 1. Job/CronJob 代表离线业务，包装 Pod 加控制字段。
> 2. "在线业务"如何处理？
> 3. 单 Pod 不够：`restartPolicy` 默认 Always 只监容器，Pod 本身出错（误删/kubelet 节点断电）则 Pod 彻底消失。
> 4. 在线业务还有多实例/高可用/版本更新；只 Pod 走回手工管理老路。
> 5. 解：用"单一职责+对象组合"，新建对象管 Pod —— **Deployment**。

#### 如何使用 YAML 描述 Deployment

> [!note] 要点
> 1. `kubectl api-resources`：简称 deploy，apiVersion `apps/v1`，kind Deployment。
> 2. `kubectl create deploy ngx-dep --image=nginx:alpine` 生成样板；spec 多 `replicas`/`selector` 新字段（多实例/高可用关键）。

#### Deployment 的关键字段

> [!note] 要点
> 1. **replicas**：副本数量，明确"期望状态"，Deployment 扮运维监控自动调 Pod 数（刚创建 Pod=0 则逐个创建；意外消失则选新节点建新 Pod 至一致）。
> 2. **selector**：筛选被管的 Pod，`matchLabels` 定义 Pod 应携带 label，须与 `template` 里 Pod 的 labels 完全相同，否则 apiserver 校验错无法创建。
> 3. 为何不像 Job 直接 template 写死 Pod？在线业务 Pod 永远在线，除 Deployment 还可能被 Service 等引用，故 Deployment 与 Pod 是松散组合（"弱引用"），用 label 解绑强绑定（类似关系库查询筛选）。

#### 如何使用 kubectl 操作 Deployment

> [!note] 要点
> 1. `kubectl apply` 创建，`kubectl get` 查状态。
> 2. `kubectl get pod` 看 Pod（被管 Pod 自动带名：Deployment 名+两串随机数=Pod 模板 Hash）。
> 3. `kubectl delete` 删一 Pod 模拟故障，再查 Pod：被删 Pod 消失，但 K8S 在 Deployment 管理下很快建新 Pod，保实例数一致（"永不宕机"）。
> 4. `kubectl scale --replicas=N` 扩缩容（命令式临时）；长期固定数量最好编辑 YAML 改 `replicas` 再 `kubectl apply`（声明式）。
> 5. `kubectl get -l` 用 `==`/`!=`/`in`/`notin` 表达式按 label 筛选对象（类似 Deployment 的 selector）。

#### 小结

> [!note] 要点
> 1. Pod 只能管容器不能管自身 → Deployment 管 Pod。
> 2. 三关键字段，template 同 Job 定义 Pod 模板。
> 3. replicas 定义期望数量，K8S 自动维护。
> 4. selector 基于 labels 筛 Pod，须与 template labels 一致。
> 5. 创建用 `kubectl apply`，扩缩容用 `kubectl scale`。

### Daemonset：忠实可靠的看门狗

> [!note] 要点
> 另一类在线业务 API 对象 DaemonSet，在集群每个节点都跑一个 Pod，似 Linux"守护进程"。

#### 为什么要有 DaemonSet

> [!note] 要点
> 1. Deployment 创任意多 Pod 实例维护运行，但不关心 Pod 跑哪些节点（假设 Pod 运行环境与功能无关）。
> 2. 大多业务（Nginx/WordPress/MySQL）无需知集群/节点细节。
> 3. 特殊业务与主机"绑定"：网络应用（kube-proxy，每节点必跑）、监控（Prometheus，每节点一 Pod 上报）、日志（Fluentd，每节点一 Pod 搜集）、安全应用（每节点审计/入侵检查）。
> 4. 这些用 Deployment 不合适（Pod 数固定且会"漂移"），实际需求每节点都跑 Pod（数与节点同步）。
> 5. 故定义 DaemonSet：每节点运行且仅运行一个 Pod，"看门狗"守护节点。

#### 如何使用 YAML 描述 DaemonSet

> [!note] 要点
> 1. DaemonSet 同属在线业务 `apps` 组，简称 ds，YAML 头 `apiVersion: apps/v1`、`kind: DaemonSet`。
> 2. K8S 不提供自动建 DaemonSet 样板（`kubectl create` 不行）。
> 3. 可去官网拷示例改。
> 4. 与 Deployment 比：kind/metadata 不同，spec 也有 selector 匹配 template labels；**无 replicas 字段**（不在集群建多副本，而是每节点只一实例）。可视为 Deployment 特例。
> 5. 变通：先 `kubectl create` 建 Deployment，改 kind 为 DaemonSet 再删 `spec.replicas`。

#### 如何在 Kubernetes 里使用 DaemonSet

> [!note] 要点
> 1. `kubectl apply` 创建，`kubectl get` 查；实验环境一 Master 一 Worker，Master 默认不跑应用，DaemonSet 只生成一个 Pod 跑在 worker。
> 2. 本意每节点一 Pod，但 Master 被排除——与集群机制冲突。K8S 定义**污点（taint）**和**容忍度（tolerations）**。

#### 什么是污点（taint）和容忍度（toleration）

> [!note] 要点
> 1. 污点是节点属性（给节点"贴标签"），相对是 Pod 的容忍度（能否容忍污点）。
> 2. `kubectl describe node` 看 Master/Worker：Master 默认 taint 名 `node-role.kubernetes.io/master`，效果 `NoSchedule`（拒绝调度）；Worker taint 为空。
> 3. 法一：去掉 Master taint（`kubectl taint node <名> <污点名>:NoSchedule-`）使 Master 变"纯洁"，DaemonSet 立刻在 Master 建 Pod。影响面大。
> 4. 法二（推荐）：保留 Node taint，为 Pod 加 tolerations 只让某些 Pod 跑个别节点（精细调度）。
> 5. tolerations 是数组，列被容忍污点，写清名字/效果，`operator: Exists`（存在该污点即容忍）。如容忍 `node-role.kubernetes.io/master:NoSchedule`；先 `kubectl taint` 加回 Master 污点，再重部署加容忍度的 DaemonSet → 两 Pod 分跑 Master/Worker。
> 6. 容忍度从属 Pod，可在 Job/CronJob/Deployment 的 Pod 加 tolerations 灵活调度。

#### 什么是静态 Pod

> [!note] 要点
> 1. DaemonSet 非常用，K8S 还支持"静态 Pod"（不受 K8S 管控，不与 apiserver/scheduler 发生关系，是"静态"）。
> 2. 静态 Pod 由节点上 kubelet 管理，YAML 默认存 `/etc/kubernetes/manifests`（专用目录）。K8S 4 核心组件 apiserver/etcd/scheduler/controller-manager 原都以静态 Pod 存在（故能先于集群启动）。
> 3. 特殊需求可写 YAML 放该目录，kubelet 定期检查创建/删静态 Pod。

#### 小结

> [!note] 要点
> 1. DaemonSet 为每节点部署唯一 Pod，常用于监控/日志。
> 2. YAML 与 Deployment 接近，无 replicas。
> 3. 污点/容忍度分别从属 Node/Pod，共决调度策略。
> 4. 静态 Pod 同效但不受 K8S 控制，须节点手动部署，慎用。

### Service：微服务架构的应对之道

> [!note] 要点
> K8S 定义新对象 Service：集群内部负载均衡，解决服务发现关键问题。

#### 为什么要有 Service

> [!note] 要点
> 1. K8S 里 Pod 生命周期"短暂"，Deployment/DaemonSet 维持总体数量稳定但 Pod 会销毁重建，IP 常变，客户端难访问（对微服务致命）。
> 2. 业内方案"负载均衡"（LVS/**Nginx**）；K8S 按此思路定义 Service。
> 3. Service 原理同 LVS/**Nginx**：分配静态 IP，自动管动态 Pod 集，按策略转发。用 **iptables**（每节点 kube-proxy 维护规则），也有 userspace（差）/ **ipvs**（好）实现。

#### 如何使用 YAML 描述 Service

> [!note] 要点
> 1. `kubectl api-resources`：简称 svc，apiVersion v1（与 Pod 同属核心对象，不关联业务应用）。
> 2. 自动建样板用 `kubectl expose`（非 `kubectl create`）。
> 3. 需 `--port`/`--target-port` 指定映射端口和容器端口（用法似 Docker `-p`）；Service IP 和后端 Pod IP 自动生成。如为 ngx-dep 生成。
> 4. spec 两关键：`selector`（同 Deployment/DaemonSet 过滤代理 Pod，自动填 ngx-dep 标签）、`ports`（外部端口/内部端口/协议，如内外都 80、TCP）。

#### 如何在 Kubernetes 里使用 Service

> [!note] 步骤
> 1. 对 Deployment 做改造。
> 2. 先建 ConfigMap 定义 Nginx 配置片段（输出服务器地址/主机名/URI）；Deployment 的 `template.volumes` 定义存储卷，用 `volumeMounts` 加载进 Nginx 容器。
> 3. 部署后建 Service：`kubectl apply` 创建，`kubectl get` 查状态；K8S 自动分配 IP（如 10.96.240.115，独立于 Pod 地址段，是"虚地址"只转发流量）。
> 4. `kubectl describe` 看代理哪些后端 Pod（endpoint），对比 `kubectl get pod -o wide` 验证 Service 用静态 IP 代理两个 Pod 动态 IP。

#### 那怎么测试 Service 的负载均衡效果呢？

> [!note] 步骤
> 1. Service/Pod IP 是集群内部网段，需 `kubectl exec` 进 Pod（或 ssh 登录节点）用 curl 访问 Service：输出显示具体哪个 Pod 响应 → Service 完成负载均衡。
> 2. 删一 Pod 看 Service 是否更新后端：Pod 被 Deployment 管会自动重建，Service 经 controller-manager 实时监控 Pod 变化立即更新代理 IP（旧 IP 消失换新）。
> 3. ping Service IP 不通——因 Service IP 是"虚"的只转发流量。

#### 如何以域名的方式使用 Service

> [!note] 要点
> 1. K8S 的 **DNS 插件**为 Service 创易记域名。
> 2. **名字空间（namespace）**：借 Linux namespace 术语但目标类似，用于 API 对象隔离分组；简写 ns。
> 3. `kubectl get ns` 查（默认 default；kube-system 含核心组件 Pod）。
> 4. Service 域名全称"对象.名字空间.svc.cluster.local"，常省略为"对象.名字空间"甚至"对象名"（默认 default）。`kubectl exec` 进 Pod 用 curl 访问 `ngx-svc`/`ngx-svc.default` 即可。
> 5. 每 Pod 也有域名"IP地址.名字空间.pod.cluster.local"（IP 里 `.` 改 `-`，如 10.10.1.87→10-10-1-87.default.pod）。

#### 如何让 Service 对外暴露服务

> [!note] 要点
> 1. Service 关键字段 `type` 表负载均衡类型；默认 ClusterIP（静态 IP 仅集群内访问）。
> 2. 其他三种：ExternalName、LoadBalancer、NodePort（前两种一般云商提供）。**NodePort**：`kubectl expose --type=NodePort` 或 YAML 加 `type: NodePort`，除负载均衡外还在每节点开独立端口对外服务。
> 3. `kubectl get` 见 TYPE=NodePort，PORT 列多一端口（如 30651，K8S 在节点建的专用映射端口）。集群外直接用任意节点 IP 访问（如服务器 192.168.10.208 curl 两节点 192.168.10.210/220 得 Nginx 响应）。
> 4. 缺点：① 端口有限（默认 30000~32767 随机，仅 2000 多非标准）；② 每节点开端口经 kube-proxy 路由，大集群通信成本高；③ 暴露节点 IP 常不可行，为安全常在集群外加反向代理增复杂度。

#### 小结

> [!note] 要点
> 1. Pod 生命周期短需 Service 负载均衡，分配固定 IP 屏蔽后端变化。
> 2. Service 用同 Deployment/DaemonSet 的 selector 选后端 Pod，松耦合。
> 3. 基于 DNS 插件用域名访问比静态 IP 方便。
> 4. 名字空间是隔离对象方式，Service 域名含名字空间限定。
> 5. 默认 ClusterIP 仅集群内，改 NodePort 在节点开随机端口让外界访问。

### StatefulSet：怎么管理有状态的应用？

#### 什么是有状态的应用

> [!note] 要点
> 1. "无状态应用"（如 Nginx）不生产数据无需保存状态；"有状态应用"（如 Redis/MySQL）状态信息重要，重启丢状态不可接受。
> 2. Deployment + PersistentVolume 能管有状态应用，但 K8S 认为"状态"不止数据持久化，还有集群化多实例依赖关系/启动顺序/网络标识，这些 Deployment 力所不及（多实例无关、顺序不固定、名字 IP 域名随机）。
> 3. 故在 Deployment 基础上定义 **StatefulSet** 专管有状态应用。

#### 如何使用 YAML 描述 StatefulSet

> [!note] 要点
> 1. `kubectl api-resources`：简称 sts，apiVersion `apps/v1`、kind StatefulSet。
> 2. 可看 Deployment 改：除 kind 必为 StatefulSet，spec 多 `serviceName` 字段，其余（replicas/selector/template）同 Deployment。

#### 如何在 Kubernetes 里使用 StatefulSet

> [!note] 步骤
> 1. `kubectl apply` 创建，`kubectl get` 查：Pod 不再随机名，有顺序编号（redis-sts-0、redis-sts-1），K8S 按序创建（0 号 AGE 长），解决启动顺序问题。
> 2. 应用知身份定依赖：用 hostname（`$HOSTNAME` 或 `hostname` 命令得 redis-sts-0），0 号作主实例、1 号从实例。
> 3. 网络标识需 Service：不能 `kubectl expose` 直接生成，须手写 YAML（metadata.name 须与 StatefulSet 的 serviceName 一致，selector 标签一致）。Service 无特殊，但奥秘在域名。
> 4. StatefulSet 里 Pod 有稳定域名"Pod名.服务名.名字空间.svc.cluster.local"（简写"Pod名.服务名"），外部用固定编号访问具体实例。
> 5. StatefulSet + Service 解决依赖关系/启动顺序/网络标识三问题。
> 6. Service 原为目的负载均衡，对 StatefulSet 此功能不必要（Pod 有稳定域名），可加 `clusterIP: None` 告诉 K8S 不必分配 IP（安全/省资源）。

#### 如何实现 StatefulSet 的数据持久化

> [!note] 步骤
> 1. 加数据持久化：定义 StorageClass、写 PVC、给 Pod 挂 Volume。
> 2. StatefulSet 专定义字段 `volumeClaimTemplates` 把 PVC 嵌 YAML，保证建 StatefulSet 同时每 Pod 自动建 PVC（可用性更高）。例 redis-pv-sts，PVC 名 redis-100m-pvc 申 100MB NFS；Pod 模板 volumeMounts 引用挂到 /data（Redis 数据目录）。
> 3. `kubectl get pvc`：PVC 命名有规律（PVC 名+StatefulSet 名），Pod 销毁名字不变仍能找 PVC 重绑用旧数据。Redis 客户端加 KV（a=111、b=222）。
> 4. 模拟意外删 Pod：StatefulSet 监控重建同名同网络标识 Pod；因 NFS 挂 /data，Redis 落盘恢复数据。

#### 小结

> [!note] 要点
> 1. StatefulSet YAML 与 Deployment 几乎同，只多 serviceName。
> 2. 须定义 Service（名同 serviceName）生成稳定域名。
> 3. 访问用每 Pod 单独域名"Pod名.服务名"，不用 Service 负载均衡。
> 4. 用 `volumeClaimTemplates` 直接定义 PVC 实现数据持久化。

### PersistentVolume：怎么解决数据持久化的难题？

> [!note] 要点
> volumes/volumeMounts 给 Pod 挂"虚拟盘"注入配置；那时 Volume 仅存少量数据，离真正虚拟盘远。

#### 什么是 PersistentVolume

> [!note] 要点
> 1. K8S Volume 已抽象"存储卷"（类型/容量/存储自由发挥），Pod 不需关心细节只要 volumeMounts 加载。
> 2. 延伸出 **PersistentVolume**（简称 PV）专门表持久存储设备，隐藏底层实现。
> 3. PV 来源：集群里的存储设备（Ceph/GlusterFS/NFS/本地磁盘），一般由系统管理员维护后在 K8S 建对应 PV。
> 4. PV 属集群系统资源，与 Node 平级，Pod 只有使用权无管理权。

#### 什么是 PersistentVolumeClaim/StorageClass

> [!note] 要点
> 1. 不同存储差异大（速度/共享读写/容量），只 PV 管理太勉强不符单一职责，Pod 直接选 PV 不灵活。
> 2. 增两对象 **PVC** 和 **StorageClass**（"中间层"细化分配）。
> 3. **PVC**（PersistentVolumeClaim）：向 K8S 申请存储资源，是 Pod 代理，申请成功 K8S 绑 PV 与 PVC（bind）。
> 4. **StorageClass**：抽象特定类型存储系统（Ceph/NFS），在 PVC/PV 间当协调人，简化挂载过程让 Pod 不见 PV 细节。

#### 如何使用 YAML 描述 PersistentVolume

> [!note] 要点（以 HostPath 为例）
> 1. 易用的本机存储 HostPath（似 Docker `-v`）。
> 2. 每节点建目录（如 /tmp/host-10m-pv 表 10MB）；不能用 `kubectl create` 直接建 PV，须 `kubectl api-resources`/`kubectl explain` 手动写。
> 3. `storageClassName`：手动管理 PV 名字任意（如 host-test）。
> 4. `accessModes` 定义访问模式（限制对象是节点非 Pod）：
>    - **ReadWriteOnce**：可读可写，仅一个节点 Pod 挂载。
>    - **ReadOnlyMany**：只读，任意节点 Pod 多次挂载。
>    - **ReadWriteMany**：可读可写，任意节点 Pod 多次挂载。
>    本地目录只能本机用 → ReadWriteOnce。
> 5. `capacity`：容量，用国际标准 Ki/Mi/Gi（基 1024，勿写 KB/MB 否则不符）。
> 6. `hostPath`：指定本地路径。

#### 如何使用 YAML 描述 PersistentVolumeClaim

> [!note] 要点
> 1. PVC 申请 5MB、ReadWriteOnce 的存储。
> 2. PVC 与 PV 很像但是"申请/声明"，spec 描述期望状态；storageClassName/accessModes 同 PV，但无 capacity，用 `resources.request` 表希望容量。

#### 如何在 Kubernetes 里使用 PersistentVolume

> [!note] 步骤
> 1. `kubectl apply` 建 PV。
> 2. `kubectl get` 查：容量 10MB、RWO、StorageClass host-test、状态 Available。
> 3. 建 PVC 申请：K8S 立即经 StorageClass/resources 查符合 PV 绑定（虽申 5MB 但仅一 10MB PV 可分配，多出的算"福利"）；两对象状态 Bound，PVC 实际容量=PV 10MB。
> 4. 若 PVC 改申 100MB：PVC 一直 Pending（系统无符合 PV 无法绑定，待有满足的 PV）。

#### 如何为 Pod 挂载 PersistentVolume

> [!note] 步骤
> 1. spec.volumes 定义存储卷，containers.volumeMounts 挂进容器。
> 2. 用 PVC 则 volumes 里用 `persistentVolumeClaim` 指定 PVC 名；Pod YAML 把卷挂到 Nginx /tmp 目录。
> 3. 创建 Pod 查状态；`kubectl exec` 进容器验证 PV 挂载成功，Pod 数据经 PV 存磁盘，删 Pod 重建仍用该目录数据不变 → 持久化。
> 4. HostPath 只本节点存储，Pod 重建调度到其他节点则持久化失效；故 HostPath 一般做测试或 DaemonSet 等节点密切应用。

#### 小结

> [!note] 要点
> 1. PersistentVolume（PV）是 K8S 对存储设备抽象，由系统管理员维护，须描述类型/访问模式/容量。
> 2. PersistentVolumeClaim（PVC）代表 Pod 申请存储，声明要求，K8S 查最合适 PV 绑定。
> 3. StorageClass 抽象特定类型存储系统，归类 PV 简化绑定。
> 4. HostPath 最简单 PV，数据存节点本地，快但不能跟随 Pod 迁移。

> [!info] 附：Sleuth 链路追踪 HTTP Header（X-B3 标准）
> | Header | 含义 |
> |---|---|
> | `X-B3-TraceId` | 链路全局唯一 Trace ID |
> | `X-B3-SpanId` | 当前 Span 的 ID |
> | `X-B3-ParentSpanId` | 前一个 Span 的 ID |
> | `X-Span-Export` | 是否可被采样导出 |


## 复习检查清单

> [!question] 自测 1 ｜ 负载均衡三件套
> 请说出 LVS、Nginx、Keepalived 各自的角色与层级：LVS 工作在哪一层的转发？Keepalived 如何与 LVS 配合实现高可用？Nginx 反向代理的 `upstream` 里 `weight` 与 `ip_hash` 分别解决什么问题？

> [!question] 自测 2 ｜ Nginx 核心配置
> 写出 `proxy_pass` 代理后端 Tomcat 的基本 `server` 块；解释为什么反向代理比正向代理更适合服务端；`location` 正则匹配 `~` 与 `=` 的优先级如何？

> [!question] 自测 3 ｜ Redis 数据结构与场景
> 下列场景该用哪种 Redis 结构：排行榜（ZSet）、好友关系（Set）、消息队列（List）、分布式锁（String+Lua）？`ZADD`/`ZREVRANGE` 各做什么？

> [!question] 自测 4 ｜ Redis 持久化与缓存
> RDB 与 AOF 的区别、优缺点、适用场景？缓存穿透、缓存击穿、缓存雪崩分别是什么、各自如何用空值缓存/互斥锁/随机过期时间解决？

> [!question] 自测 5 ｜ Redis 集群
> Redis Cluster 如何做数据分片（16384 槽）？`redis-cli --cluster create --cluster-replicas 1` 的含义？为什么集群配置下无需 `database` 配置？

> [!question] 自测 6 ｜ 分布式会话
> 用 [[Redis]] 存 token 实现用户会话的流程？`UUID` 生成 token、Cookie 返回、Redis 按 userId 存映射这三步的作用？logout 为什么必须清 Redis 会话？

> [!question] 自测 7 ｜ CAS 单点登录
> **CAS单点登录** 的几个核心票据（TGT / ST / cookie：TGC）分别是什么？跨顶级域名（baidu.com 与 taobao.com）时为什么普通 cookie 无法共享？CAS 客户端拦截器 `preHandle`/`postHandle`/`afterCompletion` 各自职责？

> [!question] 自测 8 ｜ FastDFS
> **FastDFS** 的 Tracker 与 Storage 角色分工？文件上传后返回的 `group1/M00/...` 各段含义？如何集成 **Nginx** 做文件下载？

> [!question] 自测 9 ｜ RabbitMQ
> 五种交换机类型（direct/fanout/topic/headers/system）的路由规则？消息确认机制（publisher confirm / consumer ack）如何防止丢消息？死信队列与延迟队列怎么实现？

> [!question] 自测 10 ｜ Kafka
> [[Kafka]] 的 topic / partition / consumer group 关系？分区数如何影响并发消费？ISR、offset、rebalance 各自是什么？

> [!question] 自测 11 ｜ 分布式锁与幂等
> 用 [[Redis]] `SETNX` 或 Redisson 实现 **分布式锁** 的要点（过期时间防死锁、Lua 释放防误删）？**幂等性** 在消息重复消费、支付下单场景如何保证？

> [!question] 自测 12 ｜ 分库分表与分布式 ID
> **MyCat** 与 **Sharding-JDBC** 的架构差异（代理层 vs 客户端）？分片键如何选？**雪花算法**（Snowflake）的 64 位结构（时间戳+机器ID+序列号）与时钟回拨问题？

> [!question] 自测 13 ｜ 分布式事务
> **Atomikos** 基于 XA 两阶段提交的原理与缺点（同步阻塞、单点、数据不一致风险）？与 **RocketMQ**/本地消息表方案相比的取舍？

> [!question] 自测 14 ｜ 分布式限流
> Guava `RateLimiter` 的令牌桶与漏桶算法区别？**Nginx** `limit_req` 如何配置？用 [[Redis]] + Lua 实现分布式限流为什么要用 Lua 保证原子性？

> [!question] 自测 15 ｜ Spring Cloud 全家桶
> 默写 **Eureka** 服务注册发现、**Ribbon** 负载均衡、**Feign** 声明式调用、**Hystrix** 熔断降级、**Config** 配置中心、**Gateway** 网关、**Sleuth**+**Zipkin** 链路追踪各自的职责与调用链路？

> [!question] 自测 16 ｜ Docker
> 镜像与容器的关系？`Dockerfile` 中 `FROM`/`RUN`/`CMD`/`ENTRYPOINT`/`COPY` 各自作用？`docker build`/`run`/`exec`/`ps` 常用命令？数据卷 `-v` 与 `--network` 桥接？

> [!question] 自测 17 ｜ Kubernetes 核心对象
> Pod / ReplicaSet / Deployment / Service / Ingress / PV / PVC / ConfigMap / Secret 各自解决什么问题？`kubectl apply` 与 `kubectl create` 的区别？

> [!question] 自测 18 ｜ K8S 网络与存储
> Service 的 ClusterIP / NodePort / LoadBalancer 三种类型？Ingress 如何实现基于域名的路由？PV 的 `accessModes`（RWO/ROX/RWX）含义与 HostPath 的局限性？

## 相关笔记

> [!abstract] 横向关联
> 下面这些主题与本文强相关，建议点击双链跳转到对应复习笔记互相印证。

- [[Redis]] —— 分布式缓存、会话、分布式锁、限流的核心基础设施
- **Nginx** —— 反向代理、负载均衡、限流、FastDFS 文件下载入口
- **CAS单点登录** —— 跨域 SSO 与其余认证体系对比
- **FastDFS** —— 分布式文件存储的上传/下载/同步机制
- [[RabbitMQ]] —— 消息中间件、消息确认、死信队列
- [[Kafka]] —— 高吞吐消息队列、分区与消费者组
- **分布式锁** —— Redis/Redisson/ZooKeeper 多方案与陷阱
- **幂等性** —— 防重复提交、防重复消费的设计模式
- **MyCat** —— 基于代理层的中间件分库分表
- **Sharding-JDBC** —— 客户端分库分表与读写分离
- **雪花算法** —— 分布式 ID 生成与时钟回拨应对
- **Atomikos** —— XA 分布式事务与两阶段提交
- [[Spring Boot]] —— 微服务各组件的整合基座
- **Eureka** —— 服务注册与发现中心
- **Ribbon** —— 客户端侧负载均衡
- **Feign** —— 声明式 REST 调用
- **Hystrix** —— 熔断、降级、限流、舱壁隔离
- **Config** —— 分布式配置中心与动态刷新
- **Bus** —— 基于消息总线的配置广播
- **Gateway** —— 微服务统一网关与路由/过滤
- **Sleuth** —— 微服务链路追踪（X-B3 Header）
- **Zipkin** —— 链路追踪数据收集与可视化
- [[Docker]] —— 容器镜像与运行时
- [[Kubernetes]] —— 容器编排、调度、服务发现、存储
- **Tomcat** —— 传统 Servlet 容器与 Spring Boot 内嵌对比
- **JWT** —— 无状态 token 鉴权与 CAS 会话方案的对照
- **RocketMQ** —— 另一主流消息中间件与事务消息
- [[ZooKeeper]] —— 分布式协调、注册中心与选主
