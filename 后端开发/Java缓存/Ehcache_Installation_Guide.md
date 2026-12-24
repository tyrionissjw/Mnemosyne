---
title: Ehcache Installation Guide
source: "Ehcache_Installation_Guide.docx"
author: "Software AG (Terracotta)"
tags:
  - 后端开发
  - Java
  - 缓存
  - Ehcache
  - 部署安装
  - 复习笔记
date: 2026-09-21
type: review-note
pages: 9
status: 精读完成
rating: 一般复习
source_chars: 9324
---

# Ehcache Installation Guide

> [!abstract] 全文主线
> Ehcache 2.10.4（Innovation Release，2017-04）官方**安装指南**。篇幅极短（正文仅 5 页），核心是三件事：**通用安装六步**、**五种集成场景各自的额外步骤**、**依赖与版本矩阵**。
> 一句话记忆：**装 jar → 放 ehcache.xml → 配 SLF4J 日志**，之后就是按集成场景加各自的"第二步"。

> [!warning] 时效提醒（易错点）
> 文档要求 **Java 1.5 / 1.6**，依赖坐标示例还停在 **ehcache 2.3.1**、Subversion 仓库、JUnit 时代的 Maven 命令。这些是 2017 年的状态，**现代项目不要照抄版本号**。真正不变的是安装流程骨架与依赖原则（SLF4J 门面 + 可选实现）。

---

## 1 Installing Ehcache（p5）

> [!tip] 章节定位
> 全章只有 3 个二级小节：通用安装、按技术栈安装、从源码构建。**复习重点是第 2 节**——不同框架的"额外一步"各不相同，最容易混。

### 1.1 Installing Ehcache for General-Purpose Caching（p6）

**通用安装六步**（顺序不能乱，前两步是硬依赖）：

| 步骤 | 动作 | 关键细节 |
|---|---|---|
| 1 | 下载 Ehcache | 来源 `ehcache.org/downloads` |
| 2 | **依赖 SLF4J** | 自 **1.7.1** 起强依赖；SLF4J 是**日志门面**，具体实现可换（Logback / Log4j 等） |
| 3 | Java 版本 | 要求 **1.5 或 1.6** |
| 4 | 放 jar 到 classpath | — |
| 5 | 编写并放置 `ehcache.xml` | 必须在 classpath 根；详细语法见 Configuration Guide |
| 6 | 可选：配置日志级别 | 详见 Operations Guide 的 "Logging" 章 |

> [!note] 核心结论
> **依赖断裂点在 SLF4J**：Ehcache core **1.6 ~ 1.7.0 零依赖**，从 **1.7.1 起**才有依赖。如果你的项目只用 SLF4J API 而没绑定任何实现，日志会全部丢弃（SLF4J 默认 NOP），排查问题时容易误判为"Ehcache 没工作"。

### 1.2 Installing Ehcache for Specific Technologies（p6）

> [!warning] 易错点
> 所有具体技术栈的安装，**第一步都是先完成 1.1 的通用六步**，再叠加各自的专有步骤。漏做通用步骤是最常见的失败原因。

#### 1.2.1 Hibernate（p6）

1. 完成通用安装
2. 在 `ehcache.xml` 中为 Hibernate 创建 cache

详见 Integrations book 的 "Using Ehcache with Hibernate"（二级缓存集成）。

#### 1.2.2 Caching with Java EE Servlet（p6）

1. 完成通用安装
2. 在 `ehcache.xml` 中为页面配 cache，并按需求选 Filter：

| 需求 | 现成方案 | 扩展方式 |
|---|---|---|
| 缓存**整个页面** | `SimplePageCachingFilter` | 继承 `CachingFilter` 写子类 |
| 缓存 `jsp:include` 或任何 `RequestDispatcher` 可调用的片段 | `SimplePageFragmentCachingFilter` | 继承 `PageFragmentCachingFilter` 写子类 |

3. 配 `web.xml`：声明上述 Filter，并建 filter-mapping 关联 URL

> [!note] 为什么整页缓存和片段缓存是两套 Filter
> 整页缓存可以直接短路整个请求；片段缓存必须**嵌入 JSP 渲染流程内部**，只能拦 `RequestDispatcher` 的调用。二者拦截点不同，因此不能共用一个 Filter。

#### 1.2.3 RESTful and SOAP Caching with the Cache Server（p7）

脱离应用进程、走独立服务的方案：

1. 下载 `ehcache-standalone-server`（SourceForge）
2. `cd` 到 `bin` 目录
3. 执行 `startup.sh` 启动（日志在前台）

```bash
cd bin
./startup.sh
```

**默认行为**：监听 **8080** 端口，RESTful 与 SOAP **两种 Web Service 同时启用**，使用 WAR 模块里的示例 Ehcache 配置。

> [!warning] 安全与生产提醒
> 默认配置是**开箱即用的演示配置**——8080 端口、无鉴权、示例 XML。上生产必须改端口、加鉴权、替换 `ehcache.xml`，否则等于把缓存端点裸露出去。
> 该服务的优势是**跨语言**：Java 之外的语言也能通过 REST/SOAP 读写缓存。

#### 1.2.4 JCache Style Caching（p7）

Ehcache 内含 **早期草案版** JCache 实现，位于 `net.sf.ehcache.jcache` 包。

> [!note] 版本判断
> 这是 JSR-107 **定稿前**的草案实现（early draft），API 与后来的 `javax.cache` 标准**不完全一致**。新项目直接用标准 JCache，不要把这段当成正统 API 复习。

#### 1.2.5 Spring / Cocoon / Acegi 等框架（p7）

> [!tip] 认知要点
> 这类框架通常你在"**不知道自己已经在用 Ehcache**"的状态下使用了它（例如 Hibernate 二级缓存默认 provider）。要夺回控制权只需两步：
> 1. **查出**框架内部使用的 cache 名称
> 2. 写自己的 `ehcache.xml`，为这些 cache 配参数，放进 classpath

### 1.3 Building Ehcache from Source（p7）

适用于需要自定义构建或不使用官方打包产物的场景。除 `ehcache-jmsreplication` 外，所有模块通用（该模块需先安装消息队列）。

#### 1.3.1 Building an Ehcache Distribution From Source（p7）

```bash
svn checkout http://svn.terracotta.org/svn/ehcache/   # 1. 拉源码
# 2. 确保 JDK + Maven 可用
cd ehcache/core
mvn -Dmaven.test.skip=true install                    # 3. 跳过测试安装
```

#### 1.3.2 Running Tests for Ehcache（p8）

```bash
cd ehcache/core
mvn test
```

> [!note] 性能测试失败的处理（易错点）
> 部分**性能测试**在普通机器上会因超时失败，这不是代码 bug。加系统属性放慢基准：
> `-Dnet.sf.ehcache.speedAdjustmentFactor=x`，其中 `x` = 你的机器比基准机慢的倍数。**建议先试 5**。
> 原理：测试用该因子换算期望耗时上限，调大即放宽阈值。

---

## 2 Java Requirements（p8）

| Ehcache 版本 / 模块 | Java 要求 |
|---|---|
| 当前版本（2.10.x） | **1.5、1.6** |
| Ehcache 1.5 | 1.4 |
| Terracotta 分布式 Ehcache | **不支持 1.4** |
| `ehcache-monitor` 模块 | 支持 Ehcache **1.2.3+**，但需 **Java 1.5+** |

> [!warning] 分布式与非分布式的版本下限不同
> 同样的 Ehcache 1.5，单机可用 Java 1.4，**一旦上 Terracotta 分布式就必须 ≥1.5**。这是文档中容易看漏的一条。

---

## 3 Mandatory Dependencies（p8）

| Ehcache core 版本 | 依赖情况 |
|---|---|
| **1.6 ~ 1.7.0** | **无任何依赖** |
| **1.7.1 及以后** | 依赖 **SLF4J** |
| 其他 module | 依赖见各自 maven POM |

> [!note] 为什么 SLF4J 是唯一强依赖
> SLF4J 只提供**门面 API**，具体实现由使用方选择。这样 Ehcache 本身不必绑定任何一种日志框架——这是库作者的标准做法，也是它能保持 core 轻量的原因。

---

## 4 Maven Snippet（p8-9）

**基础依赖**：

```xml
<dependency>
  <groupId>net.sf.ehcache</groupId>
  <artifactId>ehcache</artifactId>
  <version>2.3.1</version>
  <type>pom</type>
</dependency>
```

**若使用 Terracotta 分布式 Ehcache**，追加：

```xml
<dependency>
  <groupId>org.terracotta</groupId>
  <artifactId>terracotta-toolkit-1.4-runtime</artifactId>
  <version>4.0.0</version>
</dependency>
<repositories>
  <repository>
    <id>terracotta-repository</id>
    <url>http://www.terracotta.org/download/reflector/releases</url>
    <releases>
      <enabled>true</enabled>
    </releases>
  </repository>
</repositories>
```

> [!warning] 两处必须人工校验
> 1. **版本号要替换**：示例中的 `2.3.1` 是文档写作时的版本，务必换成实际使用的版本。
> 2. **<｜hy_place▁holder▁no▁813｜>校验依赖版本兼容性**：文档给出的保证是"**同一个 kit 里发布的版本彼此兼容**"——跨 kit 混搭不在保证范围内。

---

## 复习检查清单

> [!question] 自测
> 1. 通用安装六步按顺序背出来；哪一步是"可选"的？
> 2. Ehcache core 从哪个版本开始有强依赖？依赖的是什么、为什么选它？1.6~1.7.0 呢？
> 3. 只引了 SLF4J API 没绑实现会怎样？现象是什么、怎么排查？
> 4. 整页缓存 **SimplePageCachingFilter** 与片段缓存 **SimplePageFragmentCachingFilter** 的拦截对象有何不同？为什么不能互换？
> 5. Cache Server 默认端口、默认启用的协议、默认配置文件来源分别是什么？上生产要改哪三样？
> 6. Ehcache 自带的 JCache 实现处在什么状态？新项目该怎么选？
> 7. 你已经"不知不觉"在用 Ehcache 时，要夺回控制权的第一步是什么？
> 8. 从源码构建跳过测试的命令是什么？跑测试的基准因子参数怎么写、取什么值起步？
> 9. Ehcache 1.5 在单机和 Terracotta 分布式下，Java 版本下限各是多少？
> 10. Maven 依赖示例里的版本号文档给了什么提醒？版本兼容性保证的范围是什么？

## 相关笔记

- **Ehcache**
- [[缓存]]
- **SLF4J**
- **Hibernate**
- **二级缓存**
- **JavaEE**
- [[Servlet]]
- [[REST]]
- **SOAP**
- **JCache**
- **Terracotta**
- [[Maven]]
