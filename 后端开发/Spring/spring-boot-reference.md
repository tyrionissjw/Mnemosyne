---
title: "Spring Boot Reference Documentation (3.0.1)"
source: "spring-boot-reference.pdf"
author: "Phillip Webb, Dave Syer, Josh Long, Stéphane Nicoll, Rob Winch, Andy Wilkinson, Marcel Overdijk, Christian Dupuis, Sébastien Deleuze, Michael Simons, Vedran Pavić, Jay Bryant, Madhura Bhave, Eddú Meléndez, Scott Frederick, Moritz Halbritter"
tags:
  - 后端开发
  - Spring
  - Spring Boot
  - 复习笔记
date: 2026-09-24
type: review-note
pages: 877
status: 精读完成
rating: 核心必复习
source_chars: 1471699
---

# Spring Boot Reference Documentation (3.0.1)

> [!abstract] 全局主线（一张图记住整本书）
> 这份官方文档围绕一条主线展开：**用最少的代码把一个 Spring 应用跑起来，并让它在生产环境里可被观测、可被部署。**
> 主线拆成 6 段：
> 1. **起步**（ch4）：`@SpringBootApplication` + `spring-boot-starter-web` + `mvn spring-boot:run`，得到一个可执行 jar（fat jar / nested jar）。
> 2. **开发模型**（ch6）：**Starter** 做依赖管理 → 包结构约定（主类放根包）→ `@Configuration` + 组件扫描 → **自动配置**（`spring-boot-autoconfigure`，条件注解驱动，可被用户 Bean 覆盖）。
> 3. **核心机制**（ch7）：**SpringApplication** 的启动生命周期与事件、**外部化配置**（17 层属性源 + `@ConfigurationProperties` 松散绑定）、Profile、Logging、JSON、任务调度、测试切片、自定义自动配置与自定义 Starter、Kotlin 支持。
> 4. **能力横切**（ch8-11）：Web（MVC / WebFlux / Security / Session / GraphQL / HATEOAS）、Data（SQL + NoSQL）、Messaging（JMS / AMQP / Kafka / RSocket / Integration / WebSocket）、IO（Cache / Hazelcast / Quartz / Mail / Validation）。
> 5. **生产化**（ch12-15）：**Actuator** 端点与度量追踪、部署到云与 Unix 服务、**GraalVM** Native Image（AOT 引擎）。
> 6. **工具与附录**（ch16-19 + A-F）：CLI、Maven/Gradle/Ant 插件、"How-to" 手册、全部 `spring.*` 配置属性、配置元数据格式、可执行 jar 格式、依赖版本表。
>
> 一句话记忆：**约定 > 配置，自动配置永远让位给用户自己定义的 Bean。**

> [!tip] 复习策略
> - 第 7 章（Core Features）是全书分值最高的章，尤其 7.2 外部化配置的**属性源优先级**和 `@ConfigurationProperties` 绑定规则，几乎逢面必考。
> - 第 13 章 Actuator 记端点 ID 与 `management.endpoint.<id>.enabled` / `exposure.include` 两个开关。
> - 第 18 章 "How-to" 是问题索引，按症状查。
> - 附录 A 只做速查，不逐条背；但要会**用 `spring-boot-configuration-processor` 反查属性全名**。

## 目录概览

| 章 | 主题 | 起始页（PDF 页） |
|---|---|---|
| 1 | Legal | 23 |
| 2 | Getting Help | 24 |
| 3 | Documentation Overview | 25 |
| 4 | Getting Started | 28 |
| 5 | Upgrading Spring Boot | 41 |
| 6 | Developing with Spring Boot | 43 |
| 7 | Core Features | 72 |
| 8 | Web | 251 |
| 9 | Data | 320 |
| 10 | Messaging | 366 |
| 11 | IO | 394 |
| 12 | Container Images | 422 |
| 13 | Production-ready Features（**Actuator**） | 424 |
| 14 | Deploying Spring Boot Applications | 512 |
| 15 | **GraalVM** Native Image Support | 529 |
| 16 | Spring Boot CLI | 548 |
| 17 | Build Tool Plugins | 552 |
| 18 | "How-to" Guides | 558 |
| 19 | Appendices | 666 |

> [!warning] 页码口径说明（重要，避免查书时错位）
> 本笔记标题里的页码取自语料的 `<<<PAGE n>>>` 标记，即 **PDF 物理页**。
> 而官方文档页脚印刷页码 = PDF 页 − 21（例如第 6 章印刷页 22 → PDF 页 43）。
> 因此查 PDF 时用笔记里的页码，查在线文档目录时用「笔记页码 − 21」。

## 1. Legal（p23）

- 版权 `Copyright © 2012-2022`：允许自用与分发，**不得收费**，且每份副本必须保留版权声明。
- 整份文档（含源码）开源，发现问题可直接参与贡献。

## 2. Getting Help（p24）

求助渠道的优先级（由省事到正式）：

| 渠道 | 用途 | 入口 |
|---|---|---|
| How-to 文档 | 最常见问题的现成解法 | 本文第 18 章 |
| spring.io 基础文档 / guides | 补 Spring 本身的基础 | spring.io |
| Stack Overflow | 提问，官方监控 `spring-boot` 标签 | stackoverflow.com |
| GitHub Issues | 报 bug | github.com/spring-projects/spring-boot/issues |

## 3. Documentation Overview（p25）

> [!abstract] 本章定位
> 本章是「文档地图」，本身不含知识点，作用是告诉你**该读哪章**。复习时直接用它做导航。

### 3.1 First Steps（p25）

新人路径：`Overview → Requirements → Installation` → `Tutorial Part 1/2` → `Running your example Part 1/2`。

### 3.2 Upgrading From an Earlier Version（p25）

三条升级路线：`From 1.x`（走 wiki 上的 migration guide）、`To a new feature release`、`Spring Boot CLI`。

### 3.3 Developing With Spring Boot（p25）

- Build systems：Maven / Gradle / Ant / **Starter**
- Best practices：Code Structure / `@Configuration` / `@EnableAutoConfiguration` / Beans and DI
- Running：IDE / Packaged / Maven / Gradle
- Packaging：Production jars

### 3.4 Learning About Spring Boot Features（p25）

4 个核心入口：`SpringApplication`、`External Configuration`、`Profiles`、`Logging`。

### 3.5 Web（p26）

- Servlet：Spring MVC / Jersey / 内嵌 Servlet 容器
- Reactive：Spring WebFlux / 内嵌容器
- 其他：Graceful Shutdown、Spring Security（默认配置 / OAuth2 / SAML）、Spring Session、Spring HATEOAS

### 3.6 Data（p26）

- SQL：配置 SQL 数据源、内嵌数据库、连接池
- NoSQL：Redis、MongoDB、Neo4j 等自动配置

### 3.7 Messaging（p26）

JMS（ActiveMQ / Artemis）、AMQP（RabbitMQ）、Kafka、RSocket、Spring Integration。

### 3.8 IO（p26）

Caching（EhCache / Hazelcast / Infinispan）、Quartz、Mail、Validation（JSR-303）、REST Clients（`RestTemplate` / `WebClient`）、Web Services、JTA 分布式事务（p27）。

> [!note] 3.8 列出的 EhCache 与第 11 章的缓存提供者列表不完全一致
> 第 11.1 节「Supported Cache Providers」给出的是 Generic / JCache / Hazelcast / Infinispan / Couchbase / Redis / Caffeine / Cache2k / Simple / None，
> 而 3.8 的导览里用 EhCache 举例。这是**导览章节与正文的举例不一致**，不是错误，但复习时以第 11 章为准。

### 3.9 Container Images（p27）

高效镜像、Dockerfile、Cloud Native Buildpacks（Maven / Gradle）。

### 3.10 GraalVM Native Images（p27）

`Introduction | Key Differences with the JVM | Ahead-of-Time Processing`、`Buildpacks | Native Build Tools`、`JVM | Native Build Tools` 测试、高级主题。

### 3.11 Advanced Topics（p27）

部署（Cloud / OS Service）、构建插件（Maven / Gradle）、附录（Application Properties / Configuration Metadata / Auto-configuration Classes / Test Auto-configuration Annotations / Executable Jars / Dependency Versions）。

## 4. Getting Started（p28）

> [!abstract] 本章主线
> 目标：**用最少的配置跑起一个可独立运行的 Web 应用**。
> 四个动作：① 引 `spring-boot-starter-parent` ② 加 `spring-boot-starter-web` ③ 写 `@SpringBootApplication` 主类 ④ `mvn spring-boot:run` / `mvn package` + `java -jar`。

### 4.1 Introducing Spring Boot（p28）

Spring Boot 用来创建 **stand-alone、production-grade** 的 Spring 应用。核心目标 4 条：

1. 极其快速的上手体验。
2. **Opinionated out of the box，但需求偏离默认时立刻让路**——这是理解 **自动配置** 的钥匙。
3. 提供大量非功能性特性：内嵌服务器、security、metrics、health checks、**外部化配置**。
4. **绝对没有代码生成，不要求 XML 配置**。

运行形态：`java -jar`、传统 war 部署、`spring` CLI 脚本。

> [!warning] 易错点
> 「无代码生成」指的是**不生成业务代码**；但 **GraalVM** AOT（第 15 章）**会生成 Java 源码与 hint 文件**，
> 二者不矛盾：AOT 生成的是「等价的配置类」，不是给你维护的业务代码。

### 4.2 System Requirements（p28）

| 项 | 要求 |
|---|---|
| Java | **17**（兼容到 19） |
| Spring Framework | **6.0.3 或以上** |
| Maven | 3.5+（4.3.1 处另写「兼容 3.3 或以上」） |
| Gradle | 7.x（**7.5 或更高**） |

> [!warning] 原文自相矛盾：Maven 最低版本
> 4.2 的表格写 **Maven 3.5+**，4.3.1 的 Maven Installation 小节写 **「compatible with Apache Maven 3.3 or above」**。
> 两处不一致，实际以 4.2 表格的 3.5+ 为准（Spring Boot 3.0 官方要求）。此处**显式标注矛盾**。

#### 4.2.1 Servlet Containers（p28）

| 容器 | Servlet 版本 |
|---|---|
| Tomcat 10.0 | 5.0 |
| Jetty 11.0 | 5.1 |
| Undertow 2.2（Jakarta EE 9 variant） | 5.0 |

可部署到任意 **Servlet 5.0+** 兼容容器。注意 Spring Boot 3.0 全量迁移到 **Jakarta EE 9**（`javax.*` → `jakarta.*`）。

#### 4.2.2 GraalVM Native Images（p29）

| 项 | 版本 |
|---|---|
| GraalVM Community | 22.3 |
| Native Build Tools | 0.9.19 |

三种构建方式：native build tools 的 Gradle/Maven 插件、GraalVM 自带的 `native-image` 工具、native-image Paketo buildpack。

### 4.3 Installing Spring Boot（p29）

先验证 JDK：`$ java -version`（需要 v17+）。

#### 4.3.1 Installation Instructions for the Java Developer（p29）

Spring Boot 就是普通 jar，**无需特殊工具集成**；但官方强烈建议用支持依赖管理的构建工具。

##### Maven Installation（p29）

- groupId 固定 `org.springframework.boot`。
- 典型做法：POM 继承 `spring-boot-starter-parent`，再声明若干 Starter。
- 安装：`brew install maven` / `sudo apt-get install maven` / `choco install maven`（管理员权限）。

##### Gradle Installation（p30）

- group 为 `org.springframework.boot`（Gradle 里叫 group 不叫 groupId）。
- 推荐 **Gradle Wrapper**：把小脚本 + 库提交进仓库，构建时自举下载 Gradle。

#### 4.3.2 Installing the Spring Boot CLI（p30）

##### Manual Installation（p30）
下载 `spring-boot-cli-3.0.1-bin.zip` / `.tar.gz`，按 `INSTALL.txt` 安装；`bin/` 下有 `spring`（Windows 为 `spring.bat`），也可直接 `java -jar` 那个 jar。

##### Installation with SDKMAN!（p31）

```bash
$ sdk install springboot
$ spring --version
Spring CLI v3.0.1
```

自己编译 CLI 时用 dev 实例：

```bash
$ sdk install springboot dev /path/to/spring-boot/spring-boot-cli/target/spring-boot-cli-3.0.1-bin/spring-3.0.1/
$ sdk default springboot dev
$ spring --version
Spring CLI v3.0.1
$ sdk ls springboot
> + dev
* 3.0.1
# + - local version ; * - installed ; > - currently in use
```

## OSX Homebrew Installation（p32）

```bash
$ brew tap spring-io/tap
$ brew install spring-boot   # 装到 /usr/local/bin
# 若找不到 formula：先 brew update
```

## MacPorts Installation（p32）
`$ sudo port install spring-boot-cli`

## Command-line Completion（p32）
为 BASH / zsh 提供补全。Debian 系统级脚本目录 `/shell-completion/bash`。SDKMAN 安装时手动加载：

```bash
$ . ~/.sdkman/candidates/springboot/current/shell-completion/bash/spring
$ spring <HIT TAB HERE>
  grab  help  jar  run  test  version
```

Homebrew / MacPorts 安装会**自动注册**补全脚本。

## Windows Scoop Installation（p32）

```bash
> scoop bucket add extras
> scoop install springboot    # 装到 ~/scoop/apps/springboot/current/bin
```

#### Quick-start Spring CLI Example（p33）

用 `app.groovy` 写一段最简 Groovy 脚本即可跑起来：

```groovy
@RestController
class ThisWillActuallyRun {
    @RequestMapping("/")
    String home() {
        "Hello World!"
    }
}
```

```bash
$ spring run app.groovy      # 首次运行慢，要下载依赖
# 打开 localhost:8080 → Hello World!
```

### 4.4 Developing Your First Spring Boot Application（p33）

前置校验（示例环境）：

```bash
$ java -version
openjdk version "17.0.4.1" 2022-08-12 LTS
$ mvn -v
Apache Maven 3.8.5 (3599d3414f046de2324203b78ddcf9b5e4388aa0)
```

#### 4.4.1 Creating the POM（p34）

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>myproject</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.0.1</version>
    </parent>
</project>
```

`mvn package` 此时会报警告 `“jar will be empty - no content was marked for inclusion!”`，可忽略。

#### 4.4.2 Adding Classpath Dependencies（p35）

```bash
$ mvn dependency:tree
[INFO] com.example:myproject:jar:0.0.1-SNAPSHOT
```

`spring-boot-starter-parent` **自身不带来任何依赖**，只提供 Maven 默认值 + `dependency-management`（被「blessed」的依赖可省 `<version>`）。

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
</dependencies>
```

再加一次 `mvn dependency:tree`，会多出 Tomcat 与 Spring Boot 本身。

#### 4.4.3 Writing the Code（p35）

路径 `src/main/java/MyApplication.java`：

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@SpringBootApplication
public class MyApplication {
    @RequestMapping("/")
    String home() {
        return "Hello World!";
    }
    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
    }
}
```

Kotlin 版：

```kotlin
@RestController
@SpringBootApplication
class MyApplication {
    @RequestMapping("/")
    fun home() = "Hello World!"
}
fun main(args: Array<String>) {
    runApplication<MyApplication>(*args)
}
```

##### The @RestController and @RequestMapping Annotations（p36）

- `@RestController` 是 stereotype 注解，提示「这个类是 web `@Controller`」，Spring 处理请求时会考虑它。
- `@RequestMapping("/")` 提供路由；`@RestController` 让返回值**直接渲染给调用方**（不做视图解析）。
- 二者都是 **Spring MVC 注解，不是 Spring Boot 专有**。

##### The @SpringBootApplication Annotation（p37）

元注解，等价于三合一：`@SpringBootConfiguration` + `@EnableAutoConfiguration` + `@ComponentScan`。
其中关键的是 `@EnableAutoConfiguration`：**根据 classpath 上的 jar 依赖「猜」你想怎么配置**。因为 `spring-boot-starter-web` 带进了 Tomcat + Spring MVC，自动配置就按 web 应用来装配。

> [!note] Starter 与自动配置的关系
> 二者**不是强绑定**。Starter 只是一组依赖描述符；你不使用 Starter、自己挑 jar，Spring Boot 依然会尽力自动配置。

##### The “main” Method（p37）

`main` 委托给 `SpringApplication.run(...)`：引导应用 → 启动 Spring → 启动**自动配置出来的 Tomcat**。第一个参数 `MyApplication.class` 指明 primary Spring component；`args` 透传命令行参数。

#### 4.4.4 Running the Example（p37）

```bash
$ mvn spring-boot:run
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::  (v3.0.1)
........ Started MyApplication in 2.222 seconds (process running for 6.514)
```

访问 `localhost:8080` → `Hello World!`；`ctrl-c` 优雅退出。

#### 4.4.5 Creating an Executable Jar（p38）

可执行 jar（"fat jars"）＝ 编译后的 class + 全部依赖 jar。

> [!warning] 为什么 Spring Boot 不用 uber jar
> Java 没有加载嵌套 jar 的标准方式。uber jar 把**所有依赖的 class 摊平进一个归档**，导致：
> ① 看不出用了哪些库；② 不同 jar 中出现同文件名但内容不同时会冲突。
> Spring Boot 的做法是**真正地嵌套 jar**（nested jars），靠自己的 `JarFile` 与 `JarLauncher` 加载（详见附录 E）。

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
        </plugin>
    </plugins>
</build>
```

```bash
$ mvn package
[INFO] --- maven-jar-plugin:2.4:jar (default-jar) @ myproject ---
[INFO] Building jar: .../target/myproject-0.0.1-SNAPSHOT.jar
[INFO] --- spring-boot-maven-plugin:3.0.1:repackage (default) @ myproject ---
[INFO] BUILD SUCCESS
$ jar tvf target/myproject-0.0.1-SNAPSHOT.jar
$ java -jar target/myproject-0.0.1-SNAPSHOT.jar
........ Started MyApplication in 2.536 seconds (process running for 2.864)
```

要点速记：

| 事实 | 数值/说明 |
|---|---|
| jar 大小 | 约 **10 MB** |
| `*.jar.original` | Maven 打包后、**被 repackage 之前**的原始 jar，体积小得多 |
| `repackage` goal | `spring-boot-starter-parent` 已内含 `<executions>` 绑定；**不用 parent 就得自己声明** |

### 4.5 What to Read Next（p40）

任务导向 → spring.io guides / 第 18 章 How-to；系统学习 → 第 6 章 Developing with Spring Boot。

## 5. Upgrading Spring Boot（p41）

> [!tip] 复习要点
> 升级说明**永远写在 release notes 的第一条**；跨多个版本时，中间每个版本的 release notes 都要看。

### 5.1 Upgrading From 1.x（p41）

走项目 wiki 上的 **migration guide**，再看 release notes 的 "new and noteworthy"。

### 5.2 Upgrading to a New Feature Release（p41）

新特性版本可能**重命名或移除属性**。临时方案：加 `spring-boot-properties-migrator`，启动期分析环境、打印诊断，并在运行时临时迁移属性。

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-properties-migrator</artifactId>
    <scope>runtime</scope>
</dependency>
```

> [!warning] 两个坑
> 1. **晚于环境构建才加入的属性**（如 `@PropertySource` 里的）不会被处理。
> 2. 迁移完成后**务必移除该依赖**。

### 5.3 Upgrading the Spring Boot CLI（p41）

用包管理器（`brew upgrade` 等）；手工安装的按标准步骤重装，并**更新 PATH 去掉旧引用**。

### 5.4 What to Read Next（p41）

文档与版本绑定，本版即最新改动。

## 6. Developing with Spring Boot（p43）

> [!abstract] 本章主线
> 讲「怎么用好」而不是「有什么功能」：构建系统与依赖管理 → 代码结构约定 → 配置类 → 自动配置的开关与替换 → Bean/DI → `@SpringBootApplication` → 运行方式 → devtools → 生产打包。

### 6.1 Build Systems（p43）

官方强烈建议选**支持依赖管理、能消费 Maven Central** 的构建系统（Maven / Gradle）。Ant 可以但支持度差。

#### 6.1.1 Dependency Management（p43）

- 每个 Spring Boot 版本提供一份 **curated list**（精选依赖清单），用你**不需要写 `<version>`**；升级 Spring Boot 时这些依赖**一致地**跟着升级。
- 仍然可以显式指定版本覆盖推荐值。
- 清单以标准 **BOM（`spring-boot-dependencies`）** 形式发布，Maven / Gradle 通用。

> [!warning] 不要指定 Spring Framework 的版本
> 每个 Spring Boot 版本绑定一个 Spring Framework 基础版本，官方**强烈建议不要自己指定**。

#### 6.1.2 Maven（p43）

详见 Spring Boot Maven Plugin 的 Reference（HTML/PDF）与 API 文档。

#### 6.1.3 Gradle（p44）

详见 Spring Boot Gradle Plugin 的 Reference 与 API。

#### 6.1.4 Ant（p44）

可用 **Apache Ant + Ivy**；`spring-boot-antlib` 提供 AntLib 模块来生成可执行 jar。

`ivy.xml`：

```xml
<ivy-module version="2.0">
    <info organisation="org.springframework.boot" module="spring-boot-sample-ant" />
    <configurations>
        <conf name="compile" description="everything needed to compile this module" />
        <conf name="runtime" extends="compile" description="everything needed to run this module" />
    </configurations>
    <dependencies>
        <dependency org="org.springframework.boot" name="spring-boot-starter"
            rev="${spring-boot.version}" conf="compile" />
    </dependencies>
</ivy-module>
```

`build.xml` 关键片段：

```xml
<project xmlns:ivy="antlib:org.apache.ivy.ant"
         xmlns:spring-boot="antlib:org.springframework.boot.ant"
         name="myapp" default="build">
    <property name="spring-boot.version" value="3.0.1" />
    <target name="resolve" description="--> retrieve dependencies with ivy">
        <ivy:retrieve pattern="lib/[conf]/[artifact]-[type]-[revision].[ext]" />
    </target>
    <target name="build" depends="compile">
        <spring-boot:exejar destfile="build/myapp.jar" classes="build/classes">
            <spring-boot:lib>
                <fileset dir="lib/runtime" />
            </spring-boot:lib>
        </spring-boot:exejar>
    </target>
</project>
```

#### 6.1.5 Starters（p45）

**Starter** = 一组**便利的依赖描述符**。

> [!note] 命名规则（必考）
> - 官方：`spring-boot-starter-*`
> - 第三方：**不能以 `spring-boot` 开头**（保留给官方），通常是 `<项目名>-spring-boot-starter`，如 `thirdpartyproject-spring-boot-starter`。

**Table 1. Spring Boot application starters（p46-48，摘录）**

| Starter | 说明 |
|---|---|
| `spring-boot-starter` | 核心 starter：自动配置支持、logging、YAML |
| `spring-boot-starter-web` | Spring MVC 构建 web/REST；默认内嵌 **Tomcat** |
| `spring-boot-starter-webflux` | WebFlux 响应式 |
| `spring-boot-starter-jersey` | JAX-RS + Jersey（替代 `spring-boot-starter-web`） |
| `spring-boot-starter-data-jpa` | Spring Data JPA + Hibernate |
| `spring-boot-starter-data-jdbc` | Spring Data JDBC |
| `spring-boot-starter-jdbc` | JDBC + **HikariCP** 连接池 |
| `spring-boot-starter-jooq` | jOOQ（替代 data-jpa / jdbc） |
| `spring-boot-starter-data-r2dbc` | Spring Data R2DBC |
| `spring-boot-starter-data-redis` / `-reactive` | Redis + Lettuce |
| `spring-boot-starter-data-mongodb` / `-reactive` | MongoDB |
| `spring-boot-starter-data-neo4j` | Neo4j |
| `spring-boot-starter-data-elasticsearch` | Elasticsearch |
| `spring-boot-starter-data-cassandra` / `-reactive` | Cassandra |
| `spring-boot-starter-data-couchbase` / `-reactive` | Couchbase |
| `spring-boot-starter-data-ldap` | LDAP |
| `spring-boot-starter-data-rest` | Spring Data REST 暴露仓库 |
| `spring-boot-starter-amqp` | Spring AMQP + RabbitMQ |
| `spring-boot-starter-artemis` | Apache Artemis JMS |
| `spring-boot-starter-batch` | Spring Batch |
| `spring-boot-starter-quartz` | Quartz 调度 |
| `spring-boot-starter-cache` | Spring 缓存抽象 |
| `spring-boot-starter-validation` | Java Bean Validation + Hibernate Validator |
| `spring-boot-starter-mail` | Java Mail |
| `spring-boot-starter-security` | Spring Security |
| `spring-boot-starter-oauth2-client` | OAuth2/OIDC 客户端 |
| `spring-boot-starter-oauth2-resource-server` | OAuth2 资源服务器 |
| `spring-boot-starter-graphql` | Spring GraphQL |
| `spring-boot-starter-rsocket` | RSocket 客户端/服务端 |
| `spring-boot-starter-integration` | Spring Integration |
| `spring-boot-starter-web-services` | Spring Web Services |
| `spring-boot-starter-websocket` | WebSocket |
| `spring-boot-starter-hateoas` | Spring HATEOAS |
| `spring-boot-starter-json` | 读写 JSON |
| `spring-boot-starter-aop` | Spring AOP + AspectJ |
| `spring-boot-starter-freemarker` / `-mustache` / `-thymeleaf` / `-groovy-templates` | 模板引擎 |
| `spring-boot-starter-test` | JUnit Jupiter + Hamcrest + Mockito |

##### Table 2. production starters（p48）
`spring-boot-starter-actuator`（**Actuator**，生产级监控管理）。

**Table 3. technical starters（p48-49）**：用于**替换/排除**某个技术面

| Starter | 作用 |
|---|---|
| `spring-boot-starter-tomcat` | 默认 servlet 容器（被 `spring-boot-starter-web` 使用） |
| `spring-boot-starter-jetty` | 换 Jetty |
| `spring-boot-starter-undertow` | 换 Undertow |
| `spring-boot-starter-reactor-netty` | 内嵌响应式 HTTP 服务器 |
| `spring-boot-starter-logging` | 默认日志（**Logback**） |
| `spring-boot-starter-log4j2` | 换 Log4j2 |

### 6.2 Structuring Your Code（p49）

Spring Boot **不要求**特定代码布局，但有最佳实践。

#### 6.2.1 Using the “default” Package（p49）

> [!warning] 禁止使用默认包（无 package 声明）
> 用了 `@ComponentScan` / `@ConfigurationPropertiesScan` / `@EntityScan` / `@SpringBootApplication` 时，**每个 jar 中的每个类都会被读取**。
> 推荐**反转域名**命名，如 `com.example.project`。

#### 6.2.2 Locating the Main Application Class（p49）

主应用类放在**根包**（其他类之上）。原因：`@SpringBootApplication` 隐式定义了**基础搜索包**——写 JPA 应用时用它所在包去找 `@Entity`；根包还能让组件扫描只覆盖你自己的工程。

推荐布局：

```
com
 +- example
     +- myapplication
         +- MyApplication.java
         |
         +- customer
         |   +- Customer.java
         |   +- CustomerController.java
         |   +- CustomerService.java
         |   +- CustomerRepository.java
         |
         +- order
             +- Order.java
             +- OrderController.java
             +- OrderService.java
             +- OrderRepository.java
```

> [!info] 建议复习原书图表：第 50 页 - 典型包结构图
> 核心结论：**主类必须是所有业务包的兄弟/父级**，一旦把主类放进 `customer` 之类的子包，`order` 包就整体扫不到了。

### 6.3 Configuration Classes（p51）

Spring Boot 偏好 **Java 配置**。虽然 `SpringApplication` 也能用 XML 源，但**主源应当是一个 `@Configuration` 类**（通常就是定义 `main` 方法的类）。

#### 6.3.1 Importing Additional Configuration Classes（p51）

不必把所有 `@Configuration` 塞进一个类：用 `@Import` 导入，或用 `@ComponentScan` 自动拾取（含 `@Configuration` 类）。

#### 6.3.2 Importing XML Configuration（p51）

仍建议以 `@Configuration` 类为起点，再用 `@ImportResource` 加载 XML 文件。

### 6.4 Auto-configuration（p51）

**自动配置** 尝试**根据你加入的 jar 依赖**自动配置 Spring。例：classpath 有 HSQLDB 且你没手工配置任何数据库连接 Bean → 自动配置一个内存数据库。

启用方式：在**某个 `@Configuration` 类**上加 `@EnableAutoConfiguration` 或 `@SpringBootApplication`。

> [!warning] 只能加一个
> `@SpringBootApplication` 与 `@EnableAutoConfiguration` **二选一**，且只加在**主 `@Configuration` 类**上。

#### 6.4.1 Gradually Replacing Auto-configuration（p51）

自动配置是 **non-invasive** 的：任何时候你都可以定义自己的配置来替换其中某部分。例：你定义了自己的 `DataSource` Bean，**默认的内嵌数据库支持就退场**。

排查手段：`--debug` 启动 → 开启一组核心 logger 的 debug 日志，并**把 conditions report 打到控制台**。

#### 6.4.2 Disabling Specific Auto-configuration Classes（p52）

```java
@SpringBootApplication(exclude = { DataSourceAutoConfiguration.class })
public class MyApplication {
}
```

```kotlin
@SpringBootApplication(exclude = [DataSourceAutoConfiguration::class])
class MyApplication
```

三种等价/补充手段：

| 场景 | 手段 |
|---|---|
| 类在 classpath 上 | `exclude = { XxxAutoConfiguration.class }` |
| 类不在 classpath 上 | `excludeName = "com.example.FooAutoConfiguration"`（全限定名） |
| 用属性控制 | `spring.autoconfigure.exclude` |

> [!note] 可以**同时**用注解级排除和属性级排除。
> 自动配置类虽然是 `public`，但**只有「类名」属于公开 API**（用于排除）；类内部的嵌套配置类、bean 方法都是内部实现，不要直接用。

### 6.5 Spring Beans and Dependency Injection（p52）

推荐：**构造器注入** + `@ComponentScan` 找 Bean。主类放顶层包后，`@ComponentScan` 可以不带参数（`@SpringBootApplication` 已隐含）。

`@Component` / `@Service` / `@Repository` / `@Controller` 等自动注册为 Bean。

```java
@Service
public class MyAccountService implements AccountService {
    private final RiskAssessor riskAssessor;
    public MyAccountService(RiskAssessor riskAssessor) {
        this.riskAssessor = riskAssessor;
    }
}
```

> [!warning] 多构造器必须标注
> 有**多于一个**构造器时，必须给想让 Spring 用的那个加 `@Autowired`。
> 构造器注入的另一个好处：字段可以声明为 `final`。

```java
@Service
public class MyAccountService implements AccountService {
    private final RiskAssessor riskAssessor;
    private final PrintStream out;
    @Autowired
    public MyAccountService(RiskAssessor riskAssessor) {
        this.riskAssessor = riskAssessor;
        this.out = System.out;
    }
    public MyAccountService(RiskAssessor riskAssessor, PrintStream out) { ... }
}
```

### 6.6 Using the @SpringBootApplication Annotation（p55）

一个注解开启三个特性：

| 组成 | 作用 |
|---|---|
| `@EnableAutoConfiguration` | 启用 **自动配置** 机制 |
| `@ComponentScan` | 在应用所在包启用 `@Component` 扫描 |
| `@SpringBootConfiguration` | 允许在上下文里注册额外 bean 或导入额外配置类；是标准 `@Configuration` 的替代，**便于集成测试检测配置** |

> [!note] 三者都可被替换
> 例如不想用组件扫描 / 配置属性扫描时：

```java
@SpringBootConfiguration(proxyBeanMethods = false)
@EnableAutoConfiguration
@Import({ SomeConfiguration.class, AnotherConfiguration.class })
public class MyApplication {
    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
    }
}
```

此时 `@Component` 与 `@ConfigurationProperties` 标注的类**不会被自动发现**，用户 Bean 必须显式 `@Import`。

`@SpringBootApplication` 还提供了 `@EnableAutoConfiguration` 与 `@ComponentScan` 属性的**别名**。

### 6.7 Running Your Application（p58）

打成 jar + 内嵌 HTTP 服务器的最大好处：像普通 Java 程序一样运行与调试，**无需 IDE 插件**。

#### 6.7.1 Running From an IDE（p58）

直接当 Java 应用运行（需先导入工程；Eclipse：`File → Import… → Existing Maven Projects`）。

> [!tip] 端口占用
> 不小心跑了两份 web 应用会报 **“Port already in use”**；Spring Tools 用 **Relaunch** 按钮（而非 Run）可确保先关掉已有实例。

#### 6.7.2 Running as a Packaged Application（p58）

```bash
$ java -jar target/myapplication-0.0.1-SNAPSHOT.jar
# 开启远程调试
$ java -Xdebug -Xrunjdwp:server=y,transport=dt_socket,address=8000,suspend=n \
       -jar target/myapplication-0.0.1-SNAPSHOT.jar
```

#### 6.7.3 Using the Maven Plugin（p58）

`mvn spring-boot:run`：以 **exploded（展开）形式**运行，和 IDE 里一样。

```bash
$ export MAVEN_OPTS=-Xmx1024m
```

#### 6.7.4 Using the Gradle Plugin（p59）

应用 `org.springframework.boot` + `java` 插件后得到 `bootRun` task：`$ gradle bootRun`；`$ export JAVA_OPTS=-Xmx1024m`。

#### 6.7.5 Hot Swapping（p59）

JVM hot-swapping 开箱可用，但**能替换的字节码有限**；更完整方案用 **JRebel**。`spring-boot-devtools` 提供快速重启。

### 6.8 Developer Tools（p59）

`spring-boot-devtools` 提供开发期特性。

```xml
<!-- Maven -->
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-devtools</artifactId>
        <optional>true</optional>
    </dependency>
</dependencies>
```

```groovy
// Gradle
dependencies {
    developmentOnly("org.springframework.boot:spring-boot-devtools")
}
```

> [!warning] devtools 的自动关闭与安全
> - 完全打包的应用（`java -jar` 启动，或由特殊 classloader 启动）**自动禁用** devtools，被视为「production application」。
> - 可用系统属性 `spring.devtools.restart.enabled` 控制；`-Dspring.devtools.restart.enabled=true` 强制开启——**生产环境禁止这么做，是安全风险**。
> - repackage 后的归档**默认不含 devtools**；要用远程 devtools 特性，Maven 插件需设 `excludeDevtools=false`，Gradle 需把 `developmentOnly` 配进 task classpath。
> - Maven 的 `<optional>true</optional>` / Gradle 的 `developmentOnly` 可防止 devtools 被**传递**给依赖你工程的其他模块。

#### 6.8.1 Diagnosing Classloading Issues（p60）

重启功能靠**两个 classloader** 实现，多模块工程易出类加载问题。诊断方法：**先关掉 restart**，若问题消失，就**定制 restart classloader 把整个工程都包含进去**。

#### 6.8.2 Property Defaults（p60）

缓存（模板引擎编译缓存、静态资源 HTTP 缓存头等）在生产有益、在开发有害，所以 devtools **默认关闭这些缓存**。

devtools 自动应用的属性默认值（p61 表格全量）：

| 属性 | devtools 下的默认值 |
|---|---|
| `server.error.include-binding-errors` | `always` |
| `server.error.include-message` | `always` |
| `server.error.include-stacktrace` | `always` |
| `server.servlet.jsp.init-parameters.development` | `true` |
| `server.servlet.session.persistent` | `true` |
| `spring.freemarker.cache` | `false` |
| `spring.graphql.graphiql.enabled` | `true` |
| `spring.groovy.template.cache` | `false` |
| `spring.h2.console.enabled` | `true` |
| `spring.mustache.servlet.cache` | `false` |
| `spring.mvc.log-resolved-exception` | `true` |
| `spring.reactor.debug` | `true` |
| `spring.template.provider.cache` | `false` |
| `spring.thymeleaf.cache` | `false` |
| `spring.web.resources.cache.period` | `0` |
| `spring.web.resources.chain.cache` | `false` |

- 关闭全部默认值：`spring.devtools.add-properties=false`
- devtools 建议为 **web logging group** 开 DEBUG（请求、处理 handler、响应结果）。
- 想记录**全部请求细节（可能含敏感信息）**：`spring.mvc.log-request-details` 或 `spring.codec.log-request-details`。

#### 6.8.3 Automatic Restart（p61）

classpath 文件变化时自动重启。**默认只有指向目录的 classpath 条目被监控**；静态资源与视图模板改动**不需要重启**。

##### Triggering a restart（p62）

| 工具 | 触发方式 |
|---|---|
| Eclipse | 保存修改的文件 |
| IntelliJ IDEA | `Build → Build Project` |
| Maven 插件 | `mvn compile` |
| Gradle 插件 | `gradle build` |

> [!warning] 三个前提
> 1. 用构建插件重启时 **forking 必须保持 enabled**，否则 devtools 的隔离应用 classloader 建不起来，重启失效。
> 2. devtools 依赖 **application context 的 shutdown hook** 关闭上下文；若 `SpringApplication.setRegisterShutdownHook(false)` 则不工作。
> 3. devtools 需要定制 `ApplicationContext` 的 `ResourceLoader`（会包装你已有的）；**直接重写 `ApplicationContext.getResource` 不支持**。
> 4. **AspectJ weaving 时不支持自动重启**。

##### Restart vs Reload（p63）

两个 classloader：

| classloader | 装载内容 | 重启时 |
|---|---|---|
| **base classloader** | 不变的类（第三方 jar） | 保留、已填充 |
| **restart classloader** | 你正在开发的类 | **丢弃并重建** |

所以重启比冷启动快得多。更快的方案是 JRebel（重写 class 使其可重载）。

##### Logging Changes in Condition Evaluation（p63）

每次重启默认打印 **condition evaluation delta** 报告（因加/删 Bean、改属性导致的自动配置变化）。关闭：

```properties
spring.devtools.restart.log-condition-evaluation-delta=false
```

```yaml
spring:
  devtools:
    restart:
      log-condition-evaluation-delta: false
```

##### Excluding Resources（p63）

默认**不触发重启（但触发 live reload）**的目录：`/META-INF/maven`、`/META-INF/resources`、`/resources`、`/static`、`/public`、`/templates`。

```properties
spring.devtools.restart.exclude=static/**,public/**
```

```yaml
spring:
  devtools:
    restart:
      exclude: "static/**,public/**"
```

> [!tip] 想保留默认值再追加排除项 → 用 `spring.devtools.restart.additional-exclude`（而不是覆盖 `exclude`）。

##### Watching Additional Paths（p64）

classpath 之外的文件改动也想触发重启/重载 → `spring.devtools.restart.additional-paths`；再用 `spring.devtools.restart.exclude` 控制这些额外路径下的改动是触发**完整重启**还是仅 **live reload**。

##### Disabling Restart（p64）

| 程度 | 做法 | 效果 |
|---|---|---|
| 一般关闭 | `spring.devtools.restart.enabled=false`（写在 `application.properties`） | **restart classloader 仍会初始化**，只是不监听文件变化 |
| 彻底关闭 | 在 `SpringApplication.run(…)` **之前**设置**系统属性** | 完全不启用 restart 支持（某些库冲突时必须这样） |

```java
@SpringBootApplication
public class MyApplication {
    public static void main(String[] args) {
        System.setProperty("spring.devtools.restart.enabled", "false");
        SpringApplication.run(MyApplication.class, args);
    }
}
```

##### Using a Trigger File（p65）

IDE 持续编译时，只在特定时刻触发重启 → 用「trigger file」。

```properties
spring.devtools.restart.trigger-file=.reloadtrigger
```

```yaml
spring:
  devtools:
    restart:
      trigger-file: ".reloadtrigger"
```

- 取值是**文件名（不含路径）**，该文件必须出现在 classpath 某处，例如 `src/main/resources/.reloadtrigger`。
- 文件**任何更新都会触发一次检查**，但只有 devtools 真的发现有活要干时才重启。
- 建议设为**全局设置**（见 6.8.5）。Spring Tools 控制台有 "reload" 按钮（要求文件名就叫 `.reloadtrigger`）；IDEA Ultimate 也有对应支持。

##### Customizing the Restart Classloader（p66）

默认规则：

| classloader | 内容 |
|---|---|
| restart | IDE 中**打开的工程**；`mvn spring-boot:run` / `gradle bootRun` 时是**含 `@SpringBootApplication` 的工程** |
| base | 常规 `.jar` 文件 |

用 `META-INF/spring-devtools.properties` 定制，值是**作用于 classpath 的正则**：

```properties
restart.exclude.companycommonlibs=/mycorp-common-[\\w\\d-\\.]+\\.jar
restart.include.projectcommon=/mycorp-myproj-[\\w\\d-\\.]+\\.jar
```

```yaml
restart:
  exclude:
    companycommonlibs: "/mycorp-common-[\\w\\d-\\.]+\\.jar"
  include:
    projectcommon: "/mycorp-myproj-[\\w\\d-\\.]+\\.jar"
```

- `restart.include.*` = 上提到 restart classloader；`restart.exclude.*` = 下压到 base classloader。
- **所有 key 必须唯一**；只要以 `restart.include.` 或 `restart.exclude.` 开头就会被识别。
- classpath 上**所有** `META-INF/spring-devtools.properties` 都会被加载（可打进工程，也可打进依赖库）。

##### Known Limitations（p67）

用标准 `ObjectInputStream` 反序列化的对象在重启功能下工作不好。需要反序列化时用 Spring 的 `ConfigurableObjectInputStream` + `Thread.currentThread().getContextClassLoader()`。多个第三方库反序列化时**不考虑 context classloader**，遇到只能找作者修。

#### 6.8.4 LiveReload（p67）

devtools 内置 **LiveReload 服务器**，资源变化时触发浏览器刷新（Chrome/Firefox/Safari 扩展从 livereload.com 获取）。

- 关闭：`spring.devtools.livereload.enabled=false`
- **同时只能跑一个 LiveReload 服务器**；IDE 里启动多个应用时**只有第一个**有 LiveReload 支持。
- 触发 LiveReload 的前提：**Automatic Restart 必须开启**。
- 端口：日志里 `LiveReload server is running on port 35729`。

#### 6.8.5 Global Settings（p67）

全局配置目录 **`$HOME/.config/spring-boot`**，文件名三选一（都写则按此顺序）：

1. `spring-boot-devtools.properties`
2. `spring-boot-devtools.yaml`
3. `spring-boot-devtools.yml`

对**本机所有**使用 devtools 的 Spring Boot 应用生效。

- 改 `$HOME` 位置：环境变量 `SPRING_DEVTOOLS_HOME` 或系统属性 `spring.devtools.home`。
- 兼容老版本：若 `$HOME/.config/spring-boot` 下没找到，会回退找 `$HOME/.spring-boot-devtools.properties`。

> [!warning] devtools 全局配置不支持 Profile
> `.spring-boot-devtools.properties` 里激活的 profile **不会影响** profile 专属配置文件的加载；
> `spring-boot-devtools-<profile>.properties` 这种文件名、以及 YAML/Properties 里的 `spring.config.activate.on-profile` 文档**都不支持**。

##### Configuring File System Watcher（p68）

`FileSystemWatcher` 先按间隔轮询 class 变化，再等一个 **quiet period** 确认没有更多变化。IDE 编译/拷贝不到位的场景下可加大：

```properties
spring.devtools.restart.poll-interval=2s
spring.devtools.restart.quiet-period=1s
```

```yaml
spring:
  devtools:
    restart:
      poll-interval: "2s"
      quiet-period: "1s"
```

上例：每 **2s** 轮询一次，并保持 **1s** 静默期。

#### 6.8.6 Remote Applications（p69）

远程支持是 **opt-in**（有安全风险），只在**可信网络**或**用 SSL 保护**时开启，**生产部署绝不能开**。

启用两步：

```xml
<plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
    <configuration>
        <excludeDevtools>false</excludeDevtools>
    </configuration>
</plugin>
```

再设置 `spring.devtools.remote.secret`（必须**唯一且强壮**，不可被猜到/暴力破解）。

- 服务端组件：设置了 `spring.devtools.remote.secret` 就自动启用。
- 客户端组件：**必须手动启动**。
- **不支持 Spring WebFlux 应用**。

##### Running the Remote Client Application（p69）

在 IDE 里运行 `org.springframework.boot.devtools.RemoteSpringApplication`，classpath 与被连接的远程工程一致，唯一必需参数是**远程 URL**。

Eclipse/Spring Tools 操作：Run → Run Configurations… → 新建 Java Application launch configuration → 选 `my-app` 工程 → main class 填 `org.springframework.boot.devtools.RemoteSpringApplication` → Program arguments 填 `https://myapp.cfapps.io`。

```
 :: Spring Boot Remote ::  (v3.0.1)
2022-12-22T21:07:37.674Z  INFO 20922 --- [  main] o.s.b.d.a.OptionalLiveReloadServer : LiveReload server is running on port 35729
```

- 客户端因为用**同一套 classpath**，能直接读到 `application.properties`，从而拿到 secret 做鉴权。
- 建议始终用 `https://`。
- 走代理：配 `spring.devtools.remote.proxy.host` 与 `spring.devtools.remote.proxy.port`。

##### Remote Update（p70）

客户端像本地重启一样监听 classpath 变化，把更新的资源**推送**到远程应用并在需要时触发重启。

> [!warning] 慢环境下的分批问题
> quiet period 不够时，class 变更会被**拆成多批**：服务器在**第一批**上传后就重启了，第二批发不过去。
> 表现为客户端日志警告「部分 class 上传失败」并重试，严重时导致代码不一致、重启失败。
> 解法：加大 `spring.devtools.restart.poll-interval` 与 `spring.devtools.restart.quiet-period`。
> 另注：**只有在远程客户端运行时文件才被监控**，客户端启动前改的文件不会被推送。

### 6.9 Packaging Your Application for Production（p71）

可执行 jar 可直接用于生产部署，因其**自包含**，天然适合云部署。想要 health / auditing / metric REST 或 JMX 端点 → 加 `spring-boot-actuator`（见第 13 章）。

### 6.10 What to Read Next（p71）

下一步：深入各特性，或直接跳到 "production ready" 部分。

## 7. Core Features（p72）

> [!abstract] 本章主线（全书最重要的章）
> 五个必须吃透的机制：
> 1. **SpringApplication** 的启动生命周期（事件序列、可用性状态、启动追踪）
> 2. **外部化配置**——17 层属性源优先级 + `@ConfigurationProperties` 松散绑定
> 3. **Profile**——环境隔离与 profile group
> 4. **Logging**——格式、级别、分组、Logback/Log4j2 扩展
> 5. **Testing**——测试切片（`@SpringBootTest` + 各 `@…Test`）
> 外加 JSON、任务调度、自定义自动配置/Starter、Kotlin 支持。

### 7.1 SpringApplication（p72）

`SpringApplication` 类提供从 `main()` 引导 Spring 应用的便利方式。

启动日志要点（p73）：

- 默认 **INFO** 级别，含启动用户、PID 等相关信息。
- 应用版本取自**主应用类所在包的 implementation version**。
- 关闭启动信息日志：**`spring.main.log-startup-info=false`**（同时也会关闭 active profiles 的日志）。
- 想加额外启动日志：继承 `SpringApplication` 并覆盖 `logStartupInfo(boolean)`。

#### 7.1.1 Startup Failure（p73）

启动失败时，注册的 `FailureAnalyzer` 有机会给出**专属错误信息 + 具体修复动作**：

```
***************************
APPLICATION FAILED TO START
***************************
Description:
Embedded servlet container failed to start. Port 8080 was already in use.
Action:
Identify and stop the process that is listening on port 8080 or configure this
application to listen on another port.
```

- Spring Boot 内置**大量** `FailureAnalyzer`，也可加自己的（见 18.1.1）。
- 没有 analyzer 能处理时，仍然可以显示**完整 conditions report**：开 `debug` 属性，或为 `org.springframework.boot.autoconfigure.logging.ConditionEvaluationReportLoggingListener` 开 DEBUG。

```bash
$ java -jar myproject-0.0.1-SNAPSHOT.jar --debug
```

#### 7.1.2 Lazy Initialization（p74）

开启后 Bean **按需创建**而非启动时创建，可**缩短启动时间**；web 应用中许多 web 相关 Bean 会推迟到收到第一个 HTTP 请求才初始化。

> [!warning] 懒初始化的代价（官方不默认开启）
> 1. **延迟暴露问题**：配置错误的 Bean 不再在启动时失败，而是到被初始化时才炸。
> 2. JVM 必须有**足够内存容纳全部 Bean**（而不只是启动时初始化的那些）。
> 3. 官方建议：先**把 JVM 堆大小调优好**，再考虑开懒初始化。

```properties
spring.main.lazy-initialization=true
```

```yaml
spring:
  main:
    lazy-initialization: true
```

编程式：`SpringApplicationBuilder.lazyInitialization(...)` 或 `SpringApplication.setLazyInitialization(...)`。
对个别 Bean 关闭懒加载：`@Lazy(false)`。

#### 7.1.3 Customizing the Banner（p75）

- 放 `banner.txt` 到 classpath，或用 **`spring.banner.location`** 指定；非 UTF-8 用 **`spring.banner.charset`**。
- 打印的 banner 会注册为名为 **`springBootBanner`** 的单例 Bean。

**Table 4. Banner variables**

| 变量 | 说明 |
|---|---|
| `${application.version}` | `MANIFEST.MF` 里的版本号，如 `Implementation-Version: 1.0` → `1.0` |
| `${application.formatted-version}` | 格式化显示（加括号、前缀 `v`），如 `(v1.0)` |
| `${spring-boot.version}` | Spring Boot 版本，如 `3.0.1` |
| `${spring-boot.formatted-version}` | 格式化显示，如 `(v3.0.1)` |
| `${Ansi.NAME}` / `${AnsiColor.NAME}` / `${AnsiBackground.NAME}` / `${AnsiStyle.NAME}` | ANSI 转义码名，见 `AnsiPropertySource` |
| `${application.title}` | `MANIFEST.MF` 的 `Implementation-Title`，如 `MyApp` |

- `spring.main.banner-mode`：`console`（System.out）/ `log`（走 logger）/ `off`。
- 编程式：`SpringApplication.setBanner(…)`，实现 `org.springframework.boot.Banner` 的 `printBanner()`。

> [!warning] 应用版本变量有前提
> `${application.version}` 与 `${application.formatted-version}` **只有用 Spring Boot launchers 时才可用**；
> 用 `java -cp <classpath> <mainclass>` 启动**解包后的 jar**时解析不出来。
> 所以官方建议**始终**用 `java org.springframework.boot.loader.JarLauncher` 启动解包 jar。

#### 7.1.4 Customizing SpringApplication（p76）

```java
@SpringBootApplication
public class MyApplication {
    public static void main(String[] args) {
        SpringApplication application = new SpringApplication(MyApplication.class);
        application.setBannerMode(Banner.Mode.OFF);
        application.run(args);
    }
}
```

```kotlin
fun main(args: Array<String>) {
    runApplication<MyApplication>(*args) {
        setBannerMode(Banner.Mode.OFF)
    }
}
```

> [!note] 构造器参数是 Spring 的**配置源**
> 多数情况下是 `@Configuration` 类的引用，也可以是 `@Component` 类的直接引用。
> `SpringApplication` 也可以用 `application.properties` 配置（见 **外部化配置**）。完整选项见 `SpringApplication` Javadoc。

#### 7.1.5 Fluent Builder API（p77）

需要构建 `ApplicationContext` **层次结构**（parent/child）或喜欢流式 API → `SpringApplicationBuilder`。

```java
new SpringApplicationBuilder()
        .sources(Parent.class)
        .child(Application.class)
        .bannerMode(Banner.Mode.OFF)
        .run(args);
```

> [!warning] 层次结构的限制
> - **Web 组件必须包含在 child context** 中；
> - **parent 与 child 共用同一个 Environment**。

#### 7.1.6 Application Availability（p78）

部署到平台（如 Kubernetes Probes）时，应用可对外暴露 availability。Spring Boot 开箱支持 **liveness** 与 **readiness** 两种状态；使用 actuator 时它们会作为 **health endpoint groups** 暴露。也可注入 `ApplicationAvailability` 接口自己读取。

##### Liveness State（p78）

含义：内部状态是否允许它正常工作，或在失败时**能否自行恢复**。

- liveness 坏了 ⇒ 应用处于**不可恢复**状态，**基础设施应重启它**。
- **不该基于外部检查**（如 Health checks）：否则一个外部系统（DB / Web API / 外部缓存）挂掉会引发**大规模重启与级联故障**。
- Spring Boot 内部状态主要由 `ApplicationContext` 表示：**上下文 refresh 成功即认为 live**。

##### Readiness State（p78）

含义：应用是否**准备好处理流量**。fail ⇒ 平台不应把流量路由过来。

- 典型场景：启动期间、`CommandLineRunner`/`ApplicationRunner` 正在执行时，或应用自认为太忙时。
- **应用与命令行 runner 被调用后即视为 ready**。

> [!tip] 启动期任务放哪
> 应在 `CommandLineRunner` / `ApplicationRunner` 里执行，**不要用** `@PostConstruct` 之类的组件生命周期回调。

##### Managing the Application Availability State（p78）

读取/监听：注入 `ApplicationAvailability`；监听 `AvailabilityChangeEvent`；改变状态用 `AvailabilityChangeEvent.publish(...)`。

```java
@Component
public class MyReadinessStateExporter {
    @EventListener
    public void onStateChange(AvailabilityChangeEvent<ReadinessState> event) {
        switch (event.getState()) {
            case ACCEPTING_TRAFFIC:
                // create file /tmp/healthy
                break;
            case REFUSING_TRAFFIC:
                // remove file /tmp/healthy
                break;
        }
    }
}
```

```java
@Component
public class MyLocalCacheVerifier {
    private final ApplicationEventPublisher eventPublisher;
    public MyLocalCacheVerifier(ApplicationEventPublisher eventPublisher) { ... }
    public void checkLocalCache() {
        try {
            // ...
        } catch (CacheCompletelyBrokenException ex) {
            AvailabilityChangeEvent.publish(this.eventPublisher, ex, LivenessState.BROKEN);
        }
    }
}
```

> [!info] 建议复习原书图表：第 82 页 - Application 生命周期与 Probe 状态
> 核心结论：**liveness 只看内部状态（用外部检查会导致级联重启），readiness 才反映「能否接客」**；
> 二者通过 `AvailabilityChangeEvent` 与 Actuator health group 联动，是 Kubernetes 探针的正确接法。

#### 7.1.7 Application Events and Listeners（p82）

除 Spring 框架常规事件（如 `ContextRefreshedEvent`），`SpringApplication` 额外发送一批事件。

> [!warning] 早期事件不能用 `@Bean` 注册监听器
> 有些事件在 `ApplicationContext` **创建之前**触发，无法注册为 `@Bean`。
> 必须用 `SpringApplication.addListeners(…)` 或 `SpringApplicationBuilder.listeners(…)`。
> 想「无论应用如何创建都自动注册」→ 加 `META-INF/spring.factories`：
> `org.springframework.context.ApplicationListener=com.example.project.MyListener`

**事件顺序（必背）**

| # | 事件 | 时机 |
|---|---|---|
| 1 | `ApplicationStartingEvent` | run 开始、除注册 listener/initializer 外的任何处理之前 |
| 2 | `ApplicationEnvironmentPreparedEvent` | `Environment` 已知，但**上下文尚未创建** |
| 3 | `ApplicationContextInitializedEvent` | 上下文已准备好、`ApplicationContextInitializer` 已调用，**bean 定义尚未加载** |
| 4 | `ApplicationPreparedEvent` | refresh 即将开始，**bean 定义已加载** |
| 5 | `ApplicationStartedEvent` | 上下文已 refresh，**runner 尚未调用** |
| 6 | `AvailabilityChangeEvent`（`LivenessState.CORRECT`） | 紧随 5，表示 live |
| 7 | `ApplicationReadyEvent` | 所有 runner 调用完毕 |
| 8 | `AvailabilityChangeEvent`（`ReadinessState.ACCEPTING_TRAFFIC`） | 紧随 7，表示 ready |
| 9 | `ApplicationFailedEvent` | 启动异常时 |

另外，在 `ApplicationPreparedEvent` 之后、`ApplicationStartedEvent` 之前还有：

- `WebServerInitializedEvent`（`WebServer` 就绪后）；servlet/reactive 变体分别是 `ServletWebServerInitializedEvent`、`ReactiveWebServerInitializedEvent`
- `ContextRefreshedEvent`（上下文 refresh 时）

> [!warning] 两个陷阱
> 1. 监听器**默认在同一线程**执行，**不要跑耗时任务**——改用 runner。
> 2. 事件会向**祖先上下文**传播：使用 `SpringApplication` 层次结构时，一个监听器可能**收到多个同类型事件**。
>    区分办法：注入自己的 `ApplicationContext`（实现 `ApplicationContextAware` 或 `@Autowired`），与事件的 context 比较。

#### 7.1.8 Web Environment（p83）

`SpringApplication` 自动推断 `WebApplicationType`：

| 条件 | 使用的上下文 |
|---|---|
| Spring MVC 存在 | `AnnotationConfigServletWebServerApplicationContext` |
| MVC 不存在 + WebFlux 存在 | `AnnotationConfigReactiveWebServerApplicationContext` |
| 都不存在 | `AnnotationConfigApplicationContext` |

> [!note] 反直觉点
> 同一应用里**同时有 Spring MVC 与 WebFlux 的 `WebClient`** 时，**默认走 Spring MVC**。
> 覆盖：`setWebApplicationType(WebApplicationType)`；彻底接管：`setApplicationContextClass(…)`。
> JUnit 测试中常设 `setWebApplicationType(WebApplicationType.NONE)`。

#### 7.1.9 Accessing Application Arguments（p83）

注入 `org.springframework.boot.ApplicationArguments`：既能拿原始 `String[]`，也能拿**解析后的 option / non-option 参数**。

```java
@Component
public class MyBean {
    public MyBean(ApplicationArguments args) {
        boolean debug = args.containsOption("debug");
        List<String> files = args.getNonOptionArgs();
        if (debug) {
            System.out.println(files);
        }
        // if run with "--debug logfile.txt" prints ["logfile.txt"]
    }
}
```

> [!tip] Spring Boot 还注册了 `CommandLinePropertySource` 到 `Environment`，所以**单个参数也能用 `@Value` 注入**。

#### 7.1.10 Using the ApplicationRunner or CommandLineRunner（p84）

需要在 `SpringApplication` 启动后跑一段代码 → 实现这两个接口之一，`run` 方法在 `SpringApplication.run(…)` 完成前被调用。

| 接口 | 参数形式 |
|---|---|
| `CommandLineRunner` | `String... args` |
| `ApplicationRunner` | `ApplicationArguments` |

```java
@Component
public class MyCommandLineRunner implements CommandLineRunner {
    @Override
    public void run(String... args) {
        // Do something...
    }
}
```

排序：实现 `org.springframework.core.Ordered` 或用 `@Order`。

> [!note] 语义定位
> 这个契约适合「**应用启动之后、开始接受流量之前**」要执行的任务。

#### 7.1.11 Application Exit（p85）

每个 `SpringApplication` 都会向 JVM 注册 **shutdown hook**，确保 `ApplicationContext` 优雅关闭；`DisposableBean` / `@PreDestroy` 都可用。

Bean 可实现 `org.springframework.boot.ExitCodeGenerator` 返回特定退出码：

```java
@SpringBootApplication
public class MyApplication {
    @Bean
    public ExitCodeGenerator exitCodeGenerator() {
        return () -> 42;
    }
    public static void main(String[] args) {
        System.exit(SpringApplication.exit(SpringApplication.run(MyApplication.class, args)));
    }
}
```

要点：

- **`ExitCodeGenerator` 也可以由异常实现**：捕获到这类异常时，Spring Boot 返回其 `getExitCode()`。
- 有多个 generator 时，**使用第一个生成的非 0 退出码**；顺序用 `Ordered` / `@Order` 控制。

#### 7.1.12 Admin Features（p87）

`spring.application.admin.enabled=true` → 在平台 `MBeanServer` 上暴露 **`SpringApplicationAdminMXBean`**，可远程管理应用，也便于服务包装器实现。

> [!tip] 想知道应用跑在哪个 HTTP 端口 → 取 `local.server.port` 属性。

#### 7.1.13 Application Startup tracking（p87）

用 `ApplicationStartup`（Spring Framework）以 `StartupStep` 对象追踪启动序列，用于 profiling 或理解启动过程。

```java
SpringApplication application = new SpringApplication(MyApplication.class);
application.setApplicationStartup(new BufferingApplicationStartup(2048));
application.run(args);
```

三种实现：

| 实现 | 提供方 | 用途 |
|---|---|---|
| `FlightRecorderApplicationStartup` | Spring Framework | 把 Spring 启动事件写进 **Java Flight Recorder** 会话，可把上下文生命周期与 JVM 事件（分配、GC、类加载）关联 |
| `BufferingApplicationStartup` | Spring Boot | **缓冲**启动步骤，再排给外部度量系统；任意组件可注入该类型 Bean |
| startup endpoint | Spring Boot | 以 JSON 文档暴露启动信息（Actuator） |

```bash
$ java -XX:StartFlightRecording:filename=recording.jfr,duration=10s -jar demo.jar
```

### 7.2 Externalized Configuration（p88）

> [!abstract] 本节是全书最高频考点
> Spring Boot 允许把配置外部化，使**同一份代码在不同环境运行**。三种消费方式：
> ① `@Value` 直接注入；② 通过 `Environment` 抽象访问；③ 用 `@ConfigurationProperties` 绑定到结构化对象。
> 核心是**属性源顺序**：**越靠后优先级越高，后面的覆盖前面的**。

**属性源顺序（14 层，从低到高）**

| # | 属性源 | 备注 |
|---|---|---|
| 1 | Default properties（`SpringApplication.setDefaultProperties`） | 最低 |
| 2 | `@PropertySource`（在 `@Configuration` 类上） | **上下文 refresh 时才加入**，所以对 `logging.*`、`spring.main.*` 这类**refresh 前读取**的属性**太晚了** |
| 3 | Config data（`application.properties` 等） | |
| 4 | `RandomValuePropertySource`（只有 `random.*`） | |
| 5 | OS 环境变量 | |
| 6 | Java System properties（`System.getProperties()`） | |
| 7 | JNDI attributes（`java:comp/env`） | |
| 8 | `ServletContext` init parameters | |
| 9 | `ServletConfig` init parameters | |
| 10 | `SPRING_APPLICATION_JSON`（内联 JSON，来自环境变量或系统属性） | |
| 11 | 命令行参数 | |
| 12 | 测试上的 `properties` 属性（`@SpringBootTest` 及切片测试注解） | |
| 13 | 测试上的 `@TestPropertySource` | |
| 14 | devtools 全局设置（`$HOME/.config/spring-boot`，devtools 激活时） | 最高 |

**Config data 文件顺序（4 层）**

1. jar **内**的 `application.properties` / YAML
2. jar **内**的 profile 专属 `application-{profile}.properties`
3. jar **外**的 `application.properties`
4. jar **外**的 profile 专属 `application-{profile}.properties`

> [!warning] 同位置同时有 `.properties` 与 `.yml` → **`.properties` 优先**。官方建议整个应用**只坚持一种格式**。

```java
@Component
public class MyBean {
    @Value("${name}")
    private String name;
}
```

> [!tip] 排查属性为什么是这个值
> 用 actuator 的 **`env`** 与 **`configprops`** 两个端点。

#### 7.2.1 Accessing Command Line Properties（p90）

默认 `SpringApplication` 把**任何以 `--` 开头的命令行选项参数**（如 `--server.port=9000`）转成属性加入 `Environment`。**命令行属性始终优先于基于文件的属性源**。

关闭：`SpringApplication.setAddCommandLineProperties(false)`。

#### 7.2.2 JSON Application Properties（p91）

环境变量与系统属性常对属性名有限制，Spring Boot 允许把一批属性编码成**单个 JSON 结构**。启动时 `spring.application.json` 或 `SPRING_APPLICATION_JSON` 会被解析并加入 `Environment`。

```bash
$ SPRING_APPLICATION_JSON='{"my":{"name":"test"}}' java -jar myapp.jar
$ java -Dspring.application.json='{"my":{"name":"test"}}' -jar myapp.jar
$ java -jar myapp.jar --spring.application.json='{"my":{"name":"test"}}'
# 经典应用服务器上也可用 JNDI 变量 java:comp/env/spring.application.json
```

三种写法都得到 `my.name=test`。

> [!warning] JSON 里的 `null` 不能用来覆盖
> JSON 中的 `null` 值**会**被加入属性源，但 `PropertySourcesPropertyResolver` **把 null 属性当作缺失值**，
> 所以 **JSON 无法用 null 覆盖低优先级属性源里的值**。

#### 7.2.3 External Application Properties（p91）

启动时自动查找并加载 `application.properties` / `application.yaml`，位置（**后项覆盖前项**）：

1. classpath 根
2. classpath `/config` 包
3. 当前目录
4. 当前目录下的 `config/` 子目录
5. `config/` 子目录的**直接子目录**（即默认含 `config/*/`）

改文件名 → `spring.config.name`：

```bash
$ java -jar myproject.jar --spring.config.name=myproject
```

指定位置 → `spring.config.location`（逗号分隔）：

```bash
$ java -jar myproject.jar --spring.config.location=\
    optional:classpath:/default.properties,\
    optional:classpath:/override.properties
```

> [!warning] 三个「必须早期定义」的属性
> `spring.config.name`、`spring.config.location`、`spring.config.additional-location` 被用于**决定要加载哪些文件**，
> 因此**必须定义为 environment 属性**（OS 环境变量、系统属性或命令行参数），写在 `application.properties` 里无效。

- `spring.config.location` 若是**目录**必须以 `/` 结尾，运行时会拼上 `spring.config.name` 生成的名字；若是**文件**则直接导入。
- 目录和文件位置**都会**扩展去检查 profile 专属文件。
- `spring.config.location` **替换**默认位置；`spring.config.additional-location` **追加**位置（且可覆盖默认位置的值）。
- 环境变量形式用下划线：`SPRING_CONFIG_NAME` 代替 `spring.config.name`。
- servlet 容器/应用服务器中可用 JNDI（`java:comp/env`）或 servlet context 初始化参数替代。

##### Optional Locations（p93）

指定位置不存在时默认抛 `ConfigDataLocationNotFoundException` 且**应用启动失败**。加 `optional:` 前缀即可容忍缺失（也适用于 `spring.config.import`）。

想忽略**全部** `ConfigDataLocationNotFoundException`：设 `spring.config.on-not-found=ignore`（通过 `SpringApplication.setDefaultProperties(…)` 或系统/环境变量设置）。

##### Wildcard Locations（p94）

路径**最后一段**含 `*` 即为 wildcard location，加载时展开为**直接子目录**。Kubernetes 多来源配置场景非常有用。

- 默认已包含 **`config/*/`**（jar 外 `/config` 的所有子目录都会被搜）。
- 约束：只能有**一个** `*`，目录形如 `*/`、文件形如 `*/<filename>`；按**文件名绝对路径字母序**排序。
- **只能用于外部目录，`classpath:` 位置不支持通配符**。

示例：`/config/redis/application.properties` + `/config/mysql/application.properties` → `config/*/` 会同时处理两者。

##### Profile Specific Files（p94）

命名约定 `application-{profile}`；激活 `prod` 时 `application.yml` 与 `application-prod.yml` 都会被考虑，**profile 专属文件总是覆盖非专属的**。多 profile 时**后赢（last-wins）**：`spring.profiles.active=prod,live` ⇒ `application-live.properties` 可覆盖 `application-prod.properties`。

> [!warning] last-wins 作用于「位置组」层级
> `classpath:/cfg/,classpath:/ext/`（逗号＝两个组）与 `classpath:/cfg/;classpath:/ext/`（分号＝同一组）**覆盖规则不同**。
>
> 给定文件：`/cfg/application-live.properties`、`/ext/application-live.properties`、`/ext/application-prod.properties`：
>
> | 配置 | 处理顺序 |
> |---|---|
> | `classpath:/cfg/,classpath:/ext/` | ① `/cfg/application-live` ② `/ext/application-prod` ③ `/ext/application-live` |
> | `classpath:/cfg/;classpath:/ext/` | ① `/ext/application-prod` ② `/cfg/application-live` ③ `/ext/application-live` |
>
> 两条路径下**最终生效的都是 `/ext/application-live`**，但中间覆盖过程不同，涉及其它 key 时结果会分叉。

- `Environment` 有默认 profile 集合（默认 `[default]`）；未显式激活任何 profile 时会考虑 `application-default`。
- **属性文件只会被加载一次**：已直接导入过的 profile 专属文件不会被二次导入。

##### Importing Additional Data（p95）

用 `spring.config.import` 导入其它位置的配置；导入**在发现时立即处理**，并作为「紧贴在声明它的文档**下方**」的附加文档。

```properties
spring.application.name=myapp
spring.config.import=optional:file:./dev.properties
```

```yaml
spring:
  application:
    name: "myapp"
  config:
    import: "optional:file:./dev.properties"
```

- **被导入文件的值优先于触发导入的那个文件**（`dev.properties` 可重定义 `spring.application.name`）。
- 一个 import 无论声明多少次**只导入一次**；**单个文档内部的声明顺序无关紧要**。
- 一个 `spring.config.import` key 下可写多个位置，按定义顺序处理，**后者优先**。
- 也会考虑 profile 变体（`my.properties` 会连同 `my-<profile>.properties` 一起导入）。
- 可插拔：默认支持 Java Properties、YAML、**configuration trees**；第三方 jar 可扩展（Consul / ZooKeeper / Archaius 之类）。自定义看 `org.springframework.boot.context.config` 包的 `ConfigDataLocationResolver` 与 `ConfigDataLoader`。

##### Importing Extensionless Files（p97）

某些云平台无法给 volume 挂载的文件加扩展名 → 用**方括号里的扩展名提示**：

```properties
spring.config.import=file:/etc/config/myconfig[.yaml]
```

```yaml
spring:
  config:
    import: "file:/etc/config/myconfig[.yaml]"
```

##### Using Configuration Trees（p97）

云平台（如 Kubernetes）常把配置映射进挂载数据卷（ConfigMaps / Secrets），比环境变量更适合放**机密值**。两种挂载模式：

| 模式 | 处理 |
|---|---|
| 单文件含完整属性集（通常 YAML） | 直接用 `spring.config.import` 导入 |
| 多文件写入目录树：**文件名 = key，内容 = value** | 用 **`configtree:`** 前缀 |

```
etc/
  config/
    myapp/
      username
      password
```

```properties
spring.config.import=optional:configtree:/etc/config/
```

```yaml
spring:
  config:
    import: "optional:configtree:/etc/config/"
```

于是可以正常访问/注入 `myapp.username` 与 `myapp.password`。

> [!note] 三个细节
> - **目录名构成属性名前缀**：想直接用 `username` / `password`，把 import 设为 `optional:configtree:/etc/config/myapp`。
> - 文件名支持点号：在 `/etc/config` 下放一个名为 `myapp.username` 的文件，同样得到 `myapp.username` 属性。
> - 值可绑定到 `String` 或 `byte[]`。
> - 同一父目录下多个 config tree：`configtree:` 位置以 `/*/` 结尾即可导入全部直接子目录。

##### 多 config tree 通配导入（p99）

```
etc/
  config/
    dbconfig/
      db/
        username
        password
    mqconfig/
      mq/
        username
        password
```

```properties
spring.config.import=optional:configtree:/etc/config/*/
```

```yaml
spring:
  config:
    import: "optional:configtree:/etc/config/*/"
```

得到 `db.username`、`db.password`、`mq.username`、`mq.password`。

> [!note] 通配目录按**字母序**加载；需要别的顺序就**逐个单独 import**。

**Docker secrets** 也适用：名为 `db.password` 的 secret 挂载在 `/run/secrets/` 时：

```properties
spring.config.import=optional:configtree:/run/secrets/
```

##### Property Placeholders（p100）

`application.properties` / `.yml` 里的值在使用时会经过**已存在的 `Environment`** 过滤，因此可引用先前定义的值（含系统属性、环境变量）。语法 `${name}`，默认值用冒号 `${name:default}`。

```properties
app.name=MyApp
app.description=${app.name} is a Spring Boot application written by ${username:Unknown}
```

```yaml
app:
  name: "MyApp"
  description: "${app.name} is a Spring Boot application written by ${username:Unknown}"
```

若 `username` 未设置，结果为 `MyApp is a Spring Boot application written by Unknown`。

> [!warning] placeholder 里必须用 canonical form（小写 kebab-case）
> `${demo.item-price}` 能同时匹配 `demo.item-price`、`demo.itemPrice` 以及环境变量 `DEMO_ITEMPRICE`；
> 写成 `${demo.itemPrice}` 则**匹配不到** `demo.item-price` 与 `DEMO_ITEMPRICE`。
> 原因：Spring Boot 用的是与 @ConfigurationProperties 松散绑定**同一套逻辑**。

##### Working With Multi-Document Files（p100）

单个物理文件可拆成多个**逻辑文档**，每个独立加入；**自上而下**处理，后文档覆盖前文档。

YAML 用标准多文档语法 `---`：

```yaml
spring:
  application:
    name: "MyApp"
---
spring:
  application:
    name: "MyCloudApp"
  config:
    activate:
      on-cloud-platform: "kubernetes"
```

Properties 用特殊注释 `#---` 或 `!---`：

```properties
spring.application.name=MyApp
#---
spring.application.name=MyCloudApp
spring.config.activate.on-cloud-platform=kubernetes
```

> [!warning] 三条硬规则
> 1. 分隔符**不能有前导空白**，且必须**恰好三个**连字符。
> 2. 分隔符**紧邻的上下两行不能使用相同的注释前缀**（所以 `#---` 前后不能都是 `#` 注释行）。
> 3. **多文档 properties 文件不能被 `@PropertySource` 或 `@TestPropertySource` 加载**。

##### Activation Properties（p101）

用 `spring.config.activate.*` 条件激活某个属性文档。

**Table 5. activation properties**

| 属性 | 说明 |
|---|---|
| `on-profile` | 必须匹配的 **profile 表达式** |
| `on-cloud-platform` | 必须检测到的 `CloudPlatform` |

```properties
myprop=always-set
#---
spring.config.activate.on-cloud-platform=kubernetes
spring.config.activate.on-profile=prod | staging
myotherprop=sometimes-set
```

```yaml
myprop:
  "always-set"
---
spring:
  config:
    activate:
      on-cloud-platform: "kubernetes"
      on-profile: "prod | staging"
myotherprop: "sometimes-set"
```

#### 7.2.4 Encrypting Properties（p102）

> [!note] Spring Boot **不提供**任何内建的属性值加密支持
> 但提供了修改 `Environment` 中值的**挂钩点**：`EnvironmentPostProcessor` 接口可在应用启动前操纵 `Environment`（见 18.1.3）。
> 需要安全存储凭据/密码 → 用 **Spring Cloud Vault**（把外部化配置存进 HashiCorp Vault）。

#### 7.2.5 Working With YAML（p102）

YAML 是 JSON 超集，适合表达层级配置。**只要 classpath 上有 SnakeYAML**，`SpringApplication` 就自动支持 YAML 替代 properties。

> [!tip] 用 Starter 时 SnakeYAML 由 `spring-boot-starter` 自动提供。

##### Mapping YAML to Properties（p103）

YAML 会被**扁平化**后才能被 `Environment` 使用：

```yaml
environments:
  dev:
    url: "https://dev.example.com"
    name: "Developer Setup"
  prod:
    url: "https://another.example.com"
    name: "My Cool App"
```

→

```properties
environments.dev.url=https://dev.example.com
environments.dev.name=Developer Setup
environments.prod.url=https://another.example.com
environments.prod.name=My Cool App
```

列表同样扁平化，用 `[index]`：

```yaml
my:
 servers:
 - "dev.example.com"
 - "another.example.com"
```

→ `my.servers[0]=dev.example.com`、`my.servers[1]=another.example.com`

> [!note] `[index]` 形式的属性可用 Spring Boot 的 `Binder` 绑定到 Java `List` / `Set`。
> **YAML 文件无法被 `@PropertySource` 或 `@TestPropertySource` 加载**——必须那样加载值时只能用 properties 文件。

##### Directly Loading YAML（p104）

| 类 | 作用 |
|---|---|
| `YamlPropertiesFactoryBean` | 把 YAML 加载为 `Properties` |
| `YamlMapFactoryBean` | 把 YAML 加载为 `Map` |
| `YamlPropertySourceLoader` | 把 YAML 加载为 Spring `PropertySource` |

#### 7.2.6 Configuring Random Values（p104）

`RandomValuePropertySource` 可注入随机值（密钥、测试用例）：

```properties
my.secret=${random.value}
my.number=${random.int}
my.bignumber=${random.long}
my.uuid=${random.uuid}
my.number-less-than-ten=${random.int(10)}
my.number-in-range=${random.int[1024,65536]}
```

```yaml
my:
  secret: "${random.value}"
  number: "${random.int}"
  bignumber: "${random.long}"
  uuid: "${random.uuid}"
  number-less-than-ten: "${random.int(10)}"
  number-in-range: "${random.int[1024,65536]}"
```

语法：`random.int*` 为 `OPEN value (,max) CLOSE`，`OPEN`/`CLOSE` 可为任意字符，`value`/`max` 为整数；给了 `max` 则 `value` 为最小值、`max` 为最大值（**不含**）。

#### 7.2.7 Configuring System Environment Properties（p104）

Spring Boot 支持给环境属性**设置前缀**（多个 Spring Boot 应用共享系统环境时有用）。前缀直接设在 `SpringApplication` 上。

例如前缀设为 `input`，则 `remote.timeout` 也能从系统环境的 `input.remote.timeout` 解析到。

#### 7.2.8 Type-safe Configuration Properties（p104）

`@Value("${property}")` 在多属性或层级数据场景下很笨重 → 用**强类型 Bean** 来治理并校验配置。

##### JavaBean Properties Binding（p105）

```java
@ConfigurationProperties("my.service")
public class MyProperties {
    private boolean enabled;
    private InetAddress remoteAddress;
    private final Security security = new Security();
    // getters/setters ...
    public static class Security {
        private String username;
        private String password;
        private List<String> roles = new ArrayList<>(Collections.singleton("USER"));
        // getters/setters ...
    }
}
```

该 POJO 定义了这些属性：

| 属性 | 说明 |
|---|---|
| `my.service.enabled` | 默认 `false` |
| `my.service.remote-address` | 类型可从 `String` 强制转换 |
| `my.service.security.username` | 嵌套 `"security"` 对象，**名字由属性名决定**（类型根本不参与，换叫 `SecurityProperties` 也行） |
| `my.service.security.password` | |
| `my.service.security.roles` | `String` 集合，默认 `USER` |

> [!warning] getter/setter 何时可省略
> - **Map**：只要已初始化，**需要 getter，不一定需要 setter**（binder 可直接改其内容）。
> - **Collection / 数组**：可用 index（YAML）或**逗号分隔单值**（properties）。后者**必须有 setter**；官方建议**总是加 setter**。若初始化集合，**确保它不是不可变的**。
> - **嵌套 POJO**：字段已初始化（如上例 `security`）→ **不需要 setter**；想让 binder 用默认构造器**即时创建**实例 → **需要 setter**。
> - 用 Lombok 时注意**不要让它生成任何特定构造器**，容器会自动用构造器实例化。
> - **只考虑标准 Java Bean 属性，不支持绑定 static 属性**。
> - `@ConfigurationProperties` 映射出来的**属性是公开 API**，但类自身的 getter/setter **不该被直接调用**。

##### Constructor Binding（p108）

```java
@ConfigurationProperties("my.service")
public class MyProperties {
    private final boolean enabled;
    private final InetAddress remoteAddress;
    private final Security security;
    public MyProperties(boolean enabled, InetAddress remoteAddress, Security security) { ... }
    // 只有 getters
    public static class Security {
        private final String username;
        private final String password;
        private final List<String> roles;
        public Security(String username, String password, @DefaultValue("USER") List<String> roles) { ... }
    }
}
```

Kotlin：

```kotlin
@ConfigurationProperties("my.service")
class MyProperties(val enabled: Boolean, val remoteAddress: InetAddress,
        val security: Security) {
    class Security(val username: String, val password: String,
            @param:DefaultValue("USER") val roles: List<String>)
}
```

规则要点：

- **存在单个带参构造器即表示使用构造器绑定**。
- 有多个构造器 → 用 `@ConstructorBinding` 指定。
- 想**退出**构造器绑定（类只有单个带参构造器时）→ 给构造器加 `@Autowired`。
- **Java 16+ 可用 records**；除非 record 有多个构造器，否则**不需要** `@ConstructorBinding`。
- 构造器绑定类的**嵌套成员**也通过构造器绑定。
- 默认值：`@DefaultValue` 标注在构造器参数/record 组件上；转换服务会把注解的 `String` 值强制为目标类型。
- security 无属性绑定时为 `null`；想让它**非 null**，用**空的 `@DefaultValue`**：`public MyProperties(boolean enabled, InetAddress remoteAddress, @DefaultValue Security security)`（Kotlin 需把 `username`/`password` 声明为可空）。

> [!warning] 构造器绑定的两个硬约束
> 1. 类**必须**通过 `@EnableConfigurationProperties` 或**配置属性扫描**启用；**不能**用于常规 Spring 机制创建的 Bean（`@Component` bean、`@Bean` 方法创建的 bean、`@Import` 加载的 bean）。
> 2. 在 **native image** 中用构造器绑定，类**必须用 `-parameters` 编译**（用 Spring Boot Gradle 插件或 Maven + `spring-boot-starter-parent` 会自动做）。
>
> 另外：**不推荐**在 `@ConfigurationProperties` 中使用 `java.util.Optional`（它主要为返回类型设计）；真声明了且无值，绑定的是 **`null` 而非空 `Optional`**。

##### Enabling @ConfigurationProperties-annotated Types（p111）

两种启用方式：

| 方式 | 用法 | 适用 |
|---|---|---|
| 逐类启用 | `@EnableConfigurationProperties(SomeProperties.class)` 标在任意 `@Configuration` 类上 | 写自己的自动配置、或要有条件地启用 |
| 扫描 | `@ConfigurationPropertiesScan` 加到应用（通常在 `@SpringBootApplication` 类上，也可加在任意 `@Configuration`） | 常规应用，类似组件扫描 |

```java
@Configuration(proxyBeanMethods = false)
@EnableConfigurationProperties(SomeProperties.class)
public class MyConfiguration {
}
```

```java
@SpringBootApplication
@ConfigurationPropertiesScan({ "com.example.app", "com.example.another" })
public class MyApplication {
}
```

> [!note] Bean 命名约定
> 通过扫描或 `@EnableConfigurationProperties` 注册时，Bean 名为 **`<prefix>-<fqn>`**；
> 注解没给 prefix 时**只用全限定名**。例：prefix `com.example.app` + `com.example.app.SomeProperties`
> → Bean 名 `com.example.app-com.example.app.SomeProperties`。

> [!tip] 设计建议
> `@ConfigurationProperties` **只应处理 environment，不要注入上下文里的其它 Bean**。
> 极端情况用 setter 注入或 `*Aware` 接口（如 `EnvironmentAware`）。
> 若确实要用构造器注入其它 Bean，则该配置属性 Bean 必须标 `@Component` 并**改用 JavaBean 绑定**。

##### Using @ConfigurationProperties-annotated Types（p113）

```yaml
my:
  service:
    remote-address: 192.168.1.1
    security:
      username: "admin"
      roles:
      - "USER"
      - "ADMIN"
```

```java
@Service
public class MyService {
    private final MyProperties properties;
    public MyService(MyProperties properties) { this.properties = properties; }
    public void openConnection() {
        Server server = new Server(this.properties.getRemoteAddress());
        server.start();
    }
}
```

> [!tip] 用 `@ConfigurationProperties` 还能**生成元数据文件**，让 IDE 为你自己的 key 提供自动补全（见附录 B）。

##### Third-party Configuration（p115）

`@ConfigurationProperties` 也可以标在 **public `@Bean` 方法**上，用于把属性绑定到**你无法控制的第三方组件**：

```java
@Configuration(proxyBeanMethods = false)
public class ThirdPartyConfiguration {
    @Bean
    @ConfigurationProperties(prefix = "another")
    public AnotherComponent anotherComponent() {
        return new AnotherComponent();
    }
}
```

任何以 `another` 为前缀的 JavaBean 属性都会映射到该 `AnotherComponent` bean。

##### Relaxed Binding（p115）

松散绑定：`Environment` 属性名与 Bean 属性名**不必精确匹配**。典型例子：`context-path` 绑定到 `contextPath`；`PORT` 绑定到 `port`。

```java
@ConfigurationProperties(prefix = "my.main-project.person")
public class MyPersonProperties {
    private String firstName;
    // getter/setter
}
```

**Table 6. relaxed binding（以上 POJO 可用的 4 种写法）**

| 属性名 | 说明 |
|---|---|
| `my.main-project.person.first-name` | **Kebab case，`.properties` 与 `.yml` 推荐** |
| `my.main-project.person.firstName` | 标准 camel case |
| `my.main-project.person.first_name` | 下划线，`.properties`/`.yml` 的备选格式 |
| `MY_MAINPROJECT_PERSON_FIRSTNAME` | 全大写，**系统环境变量推荐** |

**Table 7. 各属性源的松散绑定规则**

| 属性源 | 简单属性 | List |
|---|---|---|
| Properties 文件 | camel / kebab / underscore | `[ ]` 标准列表语法或逗号分隔 |
| YAML 文件 | camel / kebab / underscore | 标准 YAML 列表或逗号分隔 |
| 环境变量 | 大写 + 下划线分隔 | 数字用下划线包围 |
| 系统属性 | camel / kebab / underscore | `[ ]` 或逗号分隔 |

> [!note] 注解的 `prefix` **必须是 kebab case**（小写、`-` 分隔），如 `my.main-project.person`。
> 官方建议属性统一存成**小写 kebab 格式**，如 `my.person.first-name=Rod`。

##### Binding Maps（p116）

绑定 `Map` 时，若想**保留原始 key**，必须用**方括号**包围：不被 `[]` 包围时，所有**非字母数字、`-`、`.`** 的字符会被删除。

```properties
my.map.[/key1]=value1
my.map.[/key2]=value2
my.map./key3=value3
```

```yaml
my:
  map:
    "[/key1]": "value1"
    "[/key2]": "value2"
    "/key3": "value3"
```

结果 Map 的 key 为 `/key1`、`/key2`、`key3`（`key3` 的斜杠被去掉了）。

> [!warning] YAML 里方括号**必须用引号包围** key 才能正确解析。
> 绑定**标量值**（enum、`java.lang` 下除 `Object` 外的所有类型）时，key 里的 `.` **不需要** `[]`：`a.b=c` 绑到 `Map<String,String>` 得到 `{"a.b"="c"}`。
> 其它类型（如 `Map<String,Object>`）key 含 `.` **必须**用 `[]`：否则 `a.b=c` 会被解析成 `{"a"={"b"="c"}}`。

##### Binding From Environment Variables（p117）

canonical form → 环境变量名的转换规则：

1. `.` → `_`
2. 去掉所有 `-`
3. 转大写

例：`spring.main.log-startup-info` → **`SPRING_MAIN_LOGSTARTUPINFO`**。

绑定到**对象 List** 时，元素序号用下划线包围：`my.service[0].other` → **`MY_SERVICE_0_OTHER`**。

##### Merging Complex Types（p118）

> [!warning] List 在多处配置时是「**整体替换**」，不是合并
> 例：`my.list[0].name=my name` + `my.list[0].description=my description`，dev profile 里只写 `my.list[0].name=my another name`：
> dev 激活时 list **仍然只有 1 个元素**（name = `my another name`，description = **`null`**）。
> **不会**新增第二个元素，也**不会**合并各字段。

- 多个 profile 中都指定了 `List` → **只用优先级最高的那一个**（且只用它）。
- YAML 中**逗号分隔列表**和 **YAML 列表**都能用于**整体覆盖** list 内容。
- **`Map` 属性则相反**：可从多个来源取值合并；同一 key 在多个来源时取**优先级最高**的那个。例：`my.map.key1.*`（默认）+ dev 里的 `my.map.key1.name` 与 `my.map.key2.*` → dev 激活时 map 有 **2 个 entry**，其中 `key1` 的 name 为 dev 值、description **沿用默认的**。
- 以上合并规则适用于**所有属性源**，不只是文件。

##### Properties Conversion（p122）

Spring Boot 绑定时会尝试把外部属性强制转换为正确类型。自定义转换三种方式：

| 方式 | 注册形式 |
|---|---|
| `ConversionService` | 名为 **`conversionService`** 的 Bean |
| 自定义 property editors | `CustomEditorConfigurer` Bean |
| 自定义 `Converter` | Bean 定义上加 **`@ConfigurationPropertiesBinding`** |

> [!warning] `ConversionService` 在应用生命周期**非常早**就被请求
> 务必**限制它的依赖**（所需依赖在创建时可能尚未完全初始化）。
> 若不是为配置 key 转换所必需，建议**改名**并只依赖带 `@ConfigurationPropertiesBinding` 的自定义 converter。

##### Converting Durations（p123）

暴露 `java.time.Duration` 属性时，可用三种格式：

1. 普通 `long`（默认单位**毫秒**，除非用 `@DurationUnit` 指定）
2. `java.time.Duration` 的**标准 ISO-8601** 格式
3. 可读格式，值与单位耦合（`10s` = 10 秒）

```java
@ConfigurationProperties("my")
public class MyProperties {
    @DurationUnit(ChronoUnit.SECONDS)
    private Duration sessionTimeout = Duration.ofSeconds(30);
    private Duration readTimeout = Duration.ofMillis(1000);
}
```

- 30 秒：`30`、`PT30S`、`30s` **三者等价**。
- 500ms：`500`、`PT0.5S`、`500ms`。
- 支持单位：**`ns`（纳秒）、`us`（微秒）、`ms`、`s`、`m`（分）、`h`、`d`**。
- 构造器绑定版：`@DurationUnit(ChronoUnit.SECONDS) @DefaultValue("30s") Duration sessionTimeout`。

> [!tip] 从 `Long` 升级时**务必用 `@DurationUnit` 定义单位**（如果不是毫秒），这样既有透明升级路径，又支持更丰富的格式。

##### Converting Periods（p126）

`java.time.Period` 支持：

1. 普通 `int`（默认单位**天**，除非用 `@PeriodUnit`）
2. 标准 ISO-8601
3. 简写，值与单位耦合（`1y3d` = 1 年 3 天）

单位：**`y`（年）、`m`（月）、`w`（周）、`d`（天）**。

> [!note] `java.time.Period` **从不真正存储周数**，`w` 只是「7 天」的快捷写法。

##### Converting Data Sizes（p127）

Spring Framework 的 `DataSize` 类型表示字节大小：

1. 普通 `long`（默认单位**字节**，除非用 `@DataSizeUnit`）
2. 可读格式（`10MB`）

```java
@ConfigurationProperties("my")
public class MyProperties {
    @DataSizeUnit(DataUnit.MEGABYTES)
    private DataSize bufferSize = DataSize.ofMegabytes(2);
    private DataSize sizeThreshold = DataSize.ofBytes(512);
}
```

- 10 MB：`10` 与 `10MB` 等价；256 字节：`256` 或 `256B`。
- 单位：**`B`、`KB`、`MB`、`GB`、`TB`**。
- 构造器绑定版：`@DataSizeUnit(DataUnit.MEGABYTES) @DefaultValue("2MB") DataSize bufferSize`。

##### @ConfigurationProperties Validation（p129）

只要类上加了 Spring 的 `@Validated`，Spring Boot 就会尝试校验 `@ConfigurationProperties` 类。可直接使用 **JSR-303 `jakarta.validation`** 约束注解（classpath 需有合规实现）。

```java
@ConfigurationProperties("my.service")
@Validated
public class MyProperties {
    @NotNull
    private InetAddress remoteAddress;
    // getter/setter
}
```

- 也可以在**创建配置属性的 `@Bean` 方法**上加 `@Validated` 来触发校验。
- 想让**嵌套属性始终被校验**（即使没找到任何属性）→ 关联字段必须加 **`@Valid`**：

```java
@ConfigurationProperties("my.service")
@Validated
public class MyProperties {
    @NotNull
    private InetAddress remoteAddress;
    @Valid
    private final Security security = new Security();
    public static class Security {
        @NotEmpty
        private String username;
    }
}
```

- 自定义 Spring `Validator`：创建名为 **`configurationPropertiesValidator`** 的 Bean，**`@Bean` 方法应声明为 `static`**（validator 在生命周期很早创建，static 可避免实例化 `@Configuration` 类带来的早实例化问题）。

> [!tip] 用 actuator 的 **`/actuator/configprops`**（或等价 JMX 端点）可查看所有 `@ConfigurationProperties` Bean。

##### @ConfigurationProperties vs. @Value（p132）

| Feature | `@ConfigurationProperties` | `@Value` |
|---|---|---|
| Relaxed binding | **Yes** | Limited（见下） |
| Meta-data support | **Yes** | No |
| SpEL evaluation | **No** | **Yes** |

> [!note] `@Value` 也要用 canonical form
> `@Value("${demo.item-price}")` 能匹配 `demo.item-price`、`demo.itemPrice` 以及环境变量 `DEMO_ITEMPRICE`；
> `@Value("${demo.itemPrice}")` 则匹配不到 `demo.item-price` 与 `DEMO_ITEMPRICE`。
>
> **属性文件里的 SpEL 在解析/填充 environment 时不会被处理**；但可以在 `@Value` 里写 SpEL——
> 若某个属性的值本身是 SpEL 表达式，它在**通过 `@Value` 被消费时**才被求值。

官方建议：给自己的组件定义一组配置 key 时，**用一个 `@ConfigurationProperties` 标注的 POJO 组织起来**，得到可注入的结构化、类型安全对象。

### 7.3 Profiles（p133）

**Profile** 用来把应用配置的某些部分**隔离**出来，只在特定环境可用。任何 `@Component`、`@Configuration`、`@ConfigurationProperties` 都可用 `@Profile` 限制加载时机。

```java
@Configuration(proxyBeanMethods = false)
@Profile("production")
public class ProductionConfiguration {
    // ...
}
```

> [!warning] `@Profile` 加在哪取决于注册方式
> - `@ConfigurationProperties` Bean 通过 **`@EnableConfigurationProperties`** 注册 → `@Profile` 要加在**带 `@EnableConfigurationProperties` 的 `@Configuration` 类**上。
> - 通过**扫描**注册的 → `@Profile` 可**直接加在 `@ConfigurationProperties` 类**上。

激活方式：

```properties
spring.profiles.active=dev,hsqldb
```

```yaml
spring:
  profiles:
    active: "dev,hsqldb"
```

命令行：`--spring.profiles.active=dev,hsqldb`

默认 profile 名为 **`default`**，可用 `spring.profiles.default` 调整（例如设为 **`none`**）：

```properties
spring.profiles.default=none
```

> [!warning] `spring.profiles.active` 与 `spring.profiles.default` **只能用在非 profile 专属文档中**
> 不能出现在 profile 专属文件里，也不能出现在被 `spring.config.activate.on-profile` 激活的文档里。下面第二个文档是**非法**的：
>
> ```properties
> # this document is valid
> spring.profiles.active=prod
> #---
> # this document is invalid
> spring.config.activate.on-profile=prod
> spring.profiles.active=metrics
> ```

#### 7.3.1 Adding Active Profiles（p135）

`spring.profiles.active` 遵循与其它属性相同的优先级规则：**最高优先级 `PropertySource` 胜出**。所以可在 `application.properties` 里指定，再用**命令行开关替换**。

想要**追加**而非替换 → `spring.profiles.include`：

```properties
spring.profiles.include[0]=common
spring.profiles.include[1]=local
```

```yaml
spring:
  profiles:
    include:
      - "common"
      - "local"
```

上例运行时 `common` 与 `local` **始终**被激活，即使使用了 `--spring.profiles.active` 开关。

Java API：`SpringApplication.setAdditionalProfiles(...)`。

> [!warning] `spring.profiles.include` 同样**只能用在非 profile 专属文档**中。

#### 7.3.2 Profile Groups（p136）

profile 太细粒度时可用 profile group 定义**逻辑名**。

```properties
spring.profiles.group.production[0]=proddb
spring.profiles.group.production[1]=prodmq
```

```yaml
spring:
  profiles:
    group:
      production:
      - "proddb"
      - "prodmq"
```

`--spring.profiles.active=production` 一次性激活 `production`、`proddb`、`prodmq` 三个 profile。

#### 7.3.3 Programmatically Setting Profiles（p137）

应用运行前调用 `SpringApplication.setAdditionalProfiles(…)`；也可用 Spring 的 `ConfigurableEnvironment` 接口激活。

#### 7.3.4 Profile-specific Configuration Files（p137）

`application.properties`（或 `.yml`）以及通过 `@ConfigurationProperties` 引用的文件，都会考虑 **profile 专属变体**并加载（见 7.2.3 的 "Profile Specific Files"）。

### 7.4 Logging（p137）

Spring Boot **内部日志用 Commons Logging**，但底层日志实现开放。为 **Java Util Logging、Log4j2、Logback** 都提供了默认配置：logger 预配置为**控制台输出**，可选文件输出。

> [!note] 用 Starter 时默认 **Logback**；并且包含了合适的 Logback 路由，确保依赖库用的 Java Util Logging、Commons Logging、Log4J、SLF4J **都能正确工作**。

> [!warning] 部署到 servlet 容器/应用服务器时
> 用 **Java Util Logging API** 打的日志**不会**路由到你的应用日志里（这是为了防止容器或同容器其它应用的日志混进来）。

#### 7.4.1 Log Format（p137）

```
2022-12-22T21:07:29.917Z  INFO 20695 --- [           main] o.s.b.d.f.s.MyApplication
: Starting MyApplication using Java 17.0.5 with PID 20695 (/opt/apps/myapp.jar started by myuser in /opt/apps/)
2022-12-22T21:07:34.447Z  INFO 20695 --- [           main] o.s.b.d.f.s.MyApplication
: Started MyApplication in 5.805 seconds (process running for 6.671)
```

输出字段依次是：

| 字段 | 说明 |
|---|---|
| Date and Time | 毫秒精度，易排序 |
| Log Level | `ERROR`、`WARN`、`INFO`、`DEBUG`、`TRACE` |
| Process ID | 进程号 |
| `---` | 分隔符，用来区分真正日志消息的开始 |
| Thread name | 方括号内（控制台输出可能被截断） |
| Logger name | 通常是源类名（常被缩写） |
| The log message | 日志正文 |

> [!note] Logback **没有 FATAL 级别**，它被映射到 `ERROR`。

#### 7.4.2 Console Output（p138）

默认回显到控制台，默认记录 **ERROR / WARN / INFO**。

```bash
$ java -jar myapp.jar --debug     # 也可在 application.properties 里写 debug=true
```

> [!warning] `--debug` 不等于「全部 DEBUG」
> debug 模式只把**一组核心 logger**（内嵌容器、Hibernate、Spring Boot）配置为输出更多信息，**不会**把应用所有消息配成 DEBUG。
> `--trace`（或 `trace=true`）则对一组核心 logger（内嵌容器、**Hibernate schema generation**、整个 Spring portfolio）开启 trace。

##### Color-coded Output（p139）

终端支持 ANSI 时自动彩色输出；用 `spring.output.ansi.enabled` 覆盖自动检测。

配色由 `%clr` 转换词配置，最简形式 `%clr(%5p)` 按级别着色：

| Level | Color |
|---|---|
| FATAL | Red |
| ERROR | Red |
| WARN | Yellow |
| INFO | Green |
| DEBUG | Green |
| TRACE | Green |

也可显式指定颜色/样式：`%clr(%d{yyyy-MM-dd'T'HH:mm:ss.SSSXXX}){yellow}`

支持的值：**`blue`、`cyan`、`faint`、`green`、`magenta`、`red`、`yellow`**。

> [!note] 原文小瑕疵：颜色表列了 `FATAL → Red`，但 7.4.1 明确说 Logback 没有 FATAL 级别（映射到 ERROR）。该行对 Logback 实际不可达，属于**文档表格的通用罗列**，不必当真。

#### 7.4.3 File Output（p140）

默认**只写控制台、不写日志文件**。要写文件需设 `logging.file.name` 或 `logging.file.path`。

**Table 8. Logging properties**

| `logging.file.name` | `logging.file.path` | Example | Description |
|---|---|---|---|
| (none) | (none) | | 仅控制台 |
| Specific file | (none) | `my.log` | 写到指定日志文件；可为**精确位置**或**相对当前目录** |
| (none) | Specific directory | `/var/log` | 在指定目录写 **`spring.log`**；可为精确位置或相对当前目录 |

- 日志文件达到 **10 MB** 时轮转。
- 与控制台一样，默认记录 ERROR / WARN / INFO。

> [!note] logging 属性与**实际日志基础设施无关**，因此 `logback.configurationFile` 这类**具体实现**的配置 key **不由 Spring Boot 管理**。

#### 7.4.4 File Rotation（p140）

用 Logback 时可在 `application.properties` / `.yaml` 里微调轮转；其它日志系统需要自己配（如 Log4j2 加 `log4j2.xml` 或 `log4j2-spring.xml`）。

| 属性 | 说明 |
|---|---|
| `logging.logback.rollingpolicy.file-name-pattern` | 创建日志归档用的文件名 pattern |
| `logging.logback.rollingpolicy.clean-history-on-start` | 应用启动时是否清理日志归档 |
| `logging.logback.rollingpolicy.max-file-size` | 归档前日志文件的最大大小 |
| `logging.logback.rollingpolicy.total-size-cap` | 日志归档可占用的最大总量，超出即删除 |
| `logging.logback.rollingpolicy.max-history` | 保留的归档日志文件最大数量（**默认 7**） |

#### 7.4.5 Log Levels（p141）

所有受支持的日志系统都可在 Spring `Environment` 里用 `logging.level.<logger-name>=<level>` 设置级别；`level` 取 `TRACE`、`DEBUG`、`INFO`、`WARN`、`ERROR`、`FATAL`、`OFF`。root logger 用 `logging.level.root`。

```properties
logging.level.root=warn
logging.level.org.springframework.web=debug
logging.level.org.hibernate=error
```

```yaml
logging:
  level:
    root: "warn"
    org.springframework.web: "debug"
    org.hibernate: "error"
```

环境变量形式：`LOGGING_LEVEL_ORG_SPRINGFRAMEWORK_WEB=DEBUG`。

> [!warning] 环境变量只能配到**包级别**
> 松散绑定**总是把环境变量转成小写**，所以无法用这种方式给**单个类**配日志级别。
> 需要给类配时，用 **`SPRING_APPLICATION_JSON`** 变量。

#### 7.4.6 Log Groups（p141）

把相关 logger 分组，一次性配置。

```properties
logging.group.tomcat=org.apache.catalina,org.apache.coyote,org.apache.tomcat
logging.level.tomcat=trace
```

```yaml
logging:
  group:
    tomcat: "org.apache.catalina,org.apache.coyote,org.apache.tomcat"
  level:
    tomcat: "trace"
```

开箱即用的预定义组：

| Name | Loggers |
|---|---|
| `web` | `org.springframework.core.codec`、`org.springframework.http`、`org.springframework.web`、`org.springframework.boot.actuate.endpoint.web`、`org.springframework.boot.web.servlet.ServletContextInitializerBeans` |
| `sql` | `org.springframework.jdbc.core`、`org.hibernate.SQL`、`org.jooq.tools.LoggerListener` |

#### 7.4.7 Using a Log Shutdown Hook（p142）

为了在应用终止时释放日志资源，Spring Boot 提供 shutdown hook 在 JVM 退出时清理日志系统。

- **自动注册**，除非应用以 **war** 形式部署。
- 复杂的上下文层次结构下该 hook 可能不满足需求 → 禁用它并直接用底层日志系统的方案（Logback 提供 **context selectors**，可让每个 Logger 在各自 context 中创建）。

```properties
logging.register-shutdown-hook=false
```

#### 7.4.8 Custom Log Configuration（p143）

把相应库放到 classpath 即可激活各日志系统；再在 **classpath 根**或 `logging.config` 指定的位置放配置文件做进一步定制。

- 强制使用特定日志系统：系统属性 **`org.springframework.boot.logging.LoggingSystem`**（值为 `LoggingSystem` 实现的全限定类名）。
- 完全禁用 Spring Boot 的日志配置：值设为 **`none`**。

> [!warning] 日志初始化早于 `ApplicationContext` 创建
> 因此**无法**通过 `@Configuration` 文件里的 `@PropertySource` 控制日志。
> 改变日志系统或彻底禁用它的**唯一途径是 System properties**。

| Logging System | Customization 文件 |
|---|---|
| Logback | `logback-spring.xml`、`logback-spring.groovy`、`logback.xml`、`logback.groovy` |
| Log4j2 | `log4j2-spring.xml` 或 `log4j2.xml` |
| JDK (Java Util Logging) | `logging.properties` |

> [!note] 推荐用 `-spring` 变体（如 `logback-spring.xml` 而非 `logback.xml`）
> 用标准配置位置时，Spring **无法完全控制日志初始化**。
> **Java Util Logging 在 'executable jar' 下存在已知 classloading 问题** —— 官方建议尽量避免在可执行 jar 中使用它。

**Spring Environment → System Property 转换表（p143-144）**

| Spring Environment | System Property | 说明 |
|---|---|---|
| `logging.exception-conversion-word` | `LOG_EXCEPTION_CONVERSION_WORD` | 记录异常时使用的转换词 |
| `logging.file.name` | `LOG_FILE` | 若定义，用于默认日志配置 |
| `logging.file.path` | `LOG_PATH` | 若定义，用于默认日志配置 |
| `logging.pattern.console` | `CONSOLE_LOG_PATTERN` | 控制台（stdout）日志 pattern |
| `logging.pattern.dateformat` | `LOG_DATEFORMAT_PATTERN` | 日志日期格式的 appender pattern |
| `logging.charset.console` | `CONSOLE_LOG_CHARSET` | 控制台日志字符集 |
| `logging.pattern.file` | `FILE_LOG_PATTERN` | 文件日志 pattern（启用 `LOG_FILE` 时） |
| `logging.charset.file` | `FILE_LOG_CHARSET` | 文件日志字符集（启用 `LOG_FILE` 时） |
| `logging.pattern.level` | `LOG_LEVEL_PATTERN` | 渲染日志级别的格式（**默认 `%5p`**） |
| PID | `PID` | 当前进程 ID（尽可能探测；若已作为 OS 环境变量定义则不再探测） |

Logback 额外转换：`logging.logback.rollingpolicy.file-name-pattern` → `LOGBACK_ROLLINGPOLICY_FILE_NAME_PATTERN`（默认 `${LOG_FILE}.%d{yyyy-MM-dd}.%i.gz`），以及 `clean-history-on-start`、`max-file-size`、`total-size-cap`、`max-history` 对应的 `LOGBACK_ROLLINGPOLICY_*`。

> [!tip] 两个实用技巧
> 1. 在 logging 属性里用占位符时**用 Spring Boot 的语法**（`:` 分隔属性名与默认值），不要用底层框架的 `:-`。
> 2. 只覆盖 `LOG_LEVEL_PATTERN`（或 Logback 的 `logging.pattern.level`）就能往日志行里加 **MDC** 等自定义内容：
>    `logging.pattern.level=user:%X{user} %5p` → `2019-08-30 12:30:04.031 user:someone INFO 22174 --- [ nio-8080-exec-0] demo.Controller ...`

#### 7.4.9 Logback Extensions（p145）

Spring Boot 为 Logback 提供若干扩展，可在 **`logback-spring.xml`** 中使用。

> [!warning] 标准 `logback.xml` 加载太早，**不能**使用扩展 → 必须用 `logback-spring.xml` 或定义 `logging.config` 属性。
> 扩展**不能**与 Logback 的 **configuration scanning** 一起使用，否则改动配置文件会报错：
> `no applicable action for [springProperty]` / `no applicable action for [springProfile]`。

##### Profile-specific Configuration（p145）

`<springProfile>` 根据激活的 **Profile** 包含/排除配置段，可用在 `<configuration>` 元素内的任意位置。`name` 支持 profile 名或 **profile 表达式**（如 `production & (eu-central | eu-west)`）。

```xml
<springProfile name="staging">
    <!-- configuration to be enabled when the "staging" profile is active -->
</springProfile>
<springProfile name="dev | staging">
    <!-- configuration to be enabled when the "dev" or "staging" profiles are active -->
</springProfile>
<springProfile name="!production">
    <!-- configuration to be enabled when the "production" profile is not active -->
</springProfile>
```

##### Environment Properties（p146）

`<springProperty>` 把 Spring `Environment` 中的属性暴露给 Logback 使用（类似标准 `<property>`，但指定的是 `source` 而非直接值）。

```xml
<springProperty scope="context" name="fluentHost" source="myapp.fluentd.host"
        defaultValue="localhost"/>
<appender name="FLUENT" class="ch.qos.logback.more.appenders.DataFluentAppender">
    <remoteHost>${fluentHost}</remoteHost>
    ...
</appender>
```

- `scope` 指定存放位置（不写则 local scope）；`defaultValue` 提供兜底。
- **`source` 必须用 kebab case**（如 `my.property-name`）；但属性本身可以用松散规则加入 Environment。

#### 7.4.10 Log4j2 Extensions（p146）

扩展可在 **`log4j2-spring.xml`** 中使用。标准 `log4j2.xml` 加载太早，不能用扩展。

> [!warning] 这些扩展**取代**了 Log4J 提供的 Spring Boot 支持，务必**不要**再引入 `org.apache.logging.log4j:log4j-spring-boot` 模块。

##### Profile-specific Configuration（p147）

`<SpringProfile>` 用法同 Logback 的 `<springProfile>`（注意大小写不同）。

##### Environment Properties Lookup（p147）

用 `spring:` 前缀的 lookup 引用 Spring Environment 中的属性：

```xml
<Properties>
    <Property name="applicationName">${spring:spring.application.name}</Property>
</Properties>
```

> [!note] lookup key 应使用 **kebab case**（如 `my.property-name`）。

##### Log4j2 System Properties（p147）

Log4j2 支持若干 System Properties 配置各项（例如 `log4j2.skipJansi` 控制 Windows 上 `ConsoleAppender` 是否尝试用 Jansi 输出流）。

- **Log4j2 初始化之后**加载的所有 system property 都能从 Spring Environment 获取：例如在 `application.properties` 里写 `log4j2.skipJansi=false`。
- Spring Environment **只在 system properties 与 OS 环境变量都不含该值时**才被考虑。
- **Log4j2 早期初始化期间**加载的 system property **不能**引用 Spring Environment（例如用于选择默认 Log4j2 实现的那个属性，在 Spring Environment 可用之前就被使用了）。

### 7.5 Internationalization（p148）

Spring Boot 支持本地化消息。默认在 **classpath 根**查找 `messages` resource bundle。

> [!warning] 自动配置的生效条件
> 只有当**所配置 resource bundle 的默认属性文件存在**时才生效（默认即 `messages.properties`）。
> 若你的 bundle **只有**语言专属文件，**必须补一个默认的**；找不到任何匹配 basename 的属性文件时**不会有自动配置的 `MessageSource`**。

```properties
spring.messages.basename=messages,config.i18n.messages
spring.messages.fallback-to-system-locale=false
```

```yaml
spring:
  messages:
    basename: "messages,config.i18n.messages"
    fallback-to-system-locale: false
```

`spring.messages.basename` 支持**逗号分隔**的多个位置，既可以是包限定符，也可以是从 classpath 根解析的资源。更多选项见 `MessageSourceProperties`。

### 7.6 JSON（p148）

Spring Boot 集成三个 JSON 映射库：**Gson、Jackson、JSON-B**。**Jackson 是首选且默认**。

#### 7.6.1 Jackson（p149）

Jackson 的自动配置由 `spring-boot-starter-json` 提供；Jackson 在 classpath 上时**自动配置 `ObjectMapper` Bean**，并提供若干配置属性用于定制。

##### Custom Serializers and Deserializers（p149）

自定义 `JsonSerializer` / `JsonDeserializer` 通常通过 module 注册，但 Spring Boot 提供 **`@JsonComponent`** 注解，可直接注册 Spring Bean。

```java
@JsonComponent
public class MyJsonComponent {
    public static class Serializer extends JsonSerializer<MyObject> {
        @Override
        public void serialize(MyObject value, JsonGenerator jgen, SerializerProvider serializers) throws IOException {
            jgen.writeStartObject();
            jgen.writeStringField("name", value.getName());
            jgen.writeNumberField("age", value.getAge());
            jgen.writeEndObject();
        }
    }
    public static class Deserializer extends JsonDeserializer<MyObject> {
        @Override
        public MyObject deserialize(JsonParser jsonParser, DeserializationContext ctxt) throws IOException {
            ObjectCodec codec = jsonParser.getCodec();
            JsonNode tree = codec.readTree(jsonParser);
            String name = tree.get("name").textValue();
            int age = tree.get("age").intValue();
            return new MyObject(name, age);
        }
    }
}
```

- `@JsonComponent` 可直接用在 `JsonSerializer`、`JsonDeserializer`、`KeyDeserializer` 实现上，也可用于**包含它们作内部类**的类。
- `ApplicationContext` 中**所有** `@JsonComponent` Bean 都会自动注册到 Jackson；因 `@JsonComponent` 被 `@Component` 元注解，常规组件扫描规则适用。
- Spring Boot 还提供 **`JsonObjectSerializer` / `JsonObjectDeserializer`** 基类（提供 `nullSafeValue(...)` 等便利方法）：

```java
@JsonComponent
public class MyJsonComponent {
    public static class Serializer extends JsonObjectSerializer<MyObject> {
        @Override
        protected void serializeObject(MyObject value, JsonGenerator jgen, SerializerProvider provider) throws IOException {
            jgen.writeStringField("name", value.getName());
            jgen.writeNumberField("age", value.getAge());
        }
    }
    public static class Deserializer extends JsonObjectDeserializer<MyObject> {
        @Override
        protected MyObject deserializeObject(JsonParser jsonParser, DeserializationContext context, ObjectCodec codec,
                JsonNode tree) throws IOException {
            String name = nullSafeValue(tree.get("name"), String.class);
            int age = nullSafeValue(tree.get("age"), Integer.class);
            return new MyObject(name, age);
        }
    }
}
```

##### Mixins（p153）

Jackson 的 mixin 可以把额外注解混入目标类。Spring Boot 的 Jackson 自动配置会**扫描应用包下带 `@JsonMixin` 的类**，并注册到自动配置的 `ObjectMapper`，注册由 Spring Boot 的 `JsonMixinModule` 完成。

#### 7.6.2 Gson（p153）

Gson 在 classpath 上时自动配置 `Gson` Bean；`spring.gson.*` 属性可定制。想要更多控制 → 用一个或多个 **`GsonBuilderCustomizer`** Bean。

#### 7.6.3 JSON-B（p154）

JSON-B API **和实现**都在 classpath 上时自动配置 `Jsonb` Bean。首选实现是 **Eclipse Yasson**（已提供依赖管理）。

### 7.7 Task Execution and Scheduling（p154）

上下文中**没有 `Executor` Bean** 时，Spring Boot 自动配置一个 `ThreadPoolTaskExecutor`，其默认设置会自动关联到异步任务执行（`@EnableAsync`）和 Spring MVC 异步请求处理。

> [!warning] 自定义 Executor 时 MVC 不会自动接管
> 定义了自定义 `Executor` → 常规任务执行（`@EnableAsync`）**透明地**用它；但 **Spring MVC 支持不会被配置**，因为它要求 `AsyncTaskExecutor` 实现（名为 **`applicationTaskExecutor`**）。
> 方案：把你的 `Executor` 改成 `ThreadPoolTaskExecutor`，或**同时**定义 `ThreadPoolTaskExecutor` 与一个包装你自定义 Executor 的 `AsyncConfigurer`。
> 自动配置的 **`TaskExecutorBuilder`** 可用于复现默认行为。

线程池默认 **8 个核心线程**，可随负载增减。用 `spring.task.execution` 命名空间微调：

```properties
spring.task.execution.pool.max-size=16
spring.task.execution.pool.queue-capacity=100
spring.task.execution.pool.keep-alive=10s
```

```yaml
spring:
  task:
    execution:
      pool:
        max-size: 16
        queue-capacity: 100
        keep-alive: "10s"
```

效果：改用**有界队列**，队列满（100 个任务）时线程池增至最多 **16** 线程；收缩更激进（空闲 **10s** 回收，默认 **60s**）。

`ThreadPoolTaskScheduler`（配合 `@EnableScheduling`）也可自动配置，默认 **1 个线程**：

```properties
spring.task.scheduling.thread-name-prefix=scheduling-
spring.task.scheduling.pool.size=2
```

```yaml
spring:
  task:
    scheduling:
      thread-name-prefix: "scheduling-"
      pool:
        size: 2
```

上下文中还提供 **`TaskExecutorBuilder`** 与 **`TaskSchedulerBuilder`** Bean 便于自建。

### 7.8 Testing（p155）

测试支持由两个模块提供：`spring-boot-test`（核心）+ `spring-boot-test-autoconfigure`（测试的自动配置）。多数人直接用 `spring-boot-starter-test`，它同时导入这两个模块以及 **JUnit Jupiter、AssertJ、Hamcrest** 等。

> [!tip] JUnit 4 测试
> 用 JUnit 5 的 **vintage engine** 运行；加依赖 `org.junit.vintage:junit-vintage-engine`（test scope），并**排除 `org.hamcrest:hamcrest-core`**（因为 `spring-boot-starter-test` 已带 `org.hamcrest:hamcrest`）。

#### 7.8.1 Test Scope Dependencies（p156）

`spring-boot-starter-test` 提供：**JUnit 5**、**Spring Test & Spring Boot Test**、**AssertJ**、**Hamcrest**、**Mockito**、**JSONassert**、**JsonPath**。

#### 7.8.2 Testing Spring Applications（p156）

依赖注入的好处之一就是易于单元测试：可以直接 `new` 对象、用 mock 替代真实依赖。需要集成测试（带 `ApplicationContext`）时，Spring Framework 提供专门的 test 模块（可直接依赖 `org.springframework:spring-test`，或由 `spring-boot-starter-test` 传递引入）。

#### 7.8.3 Testing Spring Boot Applications（p156）

Spring Boot 应用就是 Spring `ApplicationContext`，测试它没什么特别的。

> [!note] 外部属性、日志等 Spring Boot 特性**只有用 `SpringApplication` 创建上下文时**才会默认装入。

`@SpringBootTest` 可替代标准 spring-test 的 `@ContextConfiguration`；它通过 `SpringApplication` 创建测试用的 `ApplicationContext`。此外还有一批**切片测试**注解。

> [!tip] JUnit 4 需额外加 `@RunWith(SpringRunner.class)`，否则注解被忽略；
> JUnit 5 **不需要**加 `@ExtendWith(SpringExtension.class)`，因为 `@SpringBootTest` 及其它 `@…Test` 已自带。

`@SpringBootTest` **默认不启动服务器**。`webEnvironment` 属性可选：

| 值 | 行为 |
|---|---|
| **`MOCK`（默认）** | 加载 web `ApplicationContext` 并提供 **mock web 环境**；**不启动内嵌服务器**。classpath 上没有 web 环境时**透明回退**为普通非 web `ApplicationContext`。可与 `@AutoConfigureMockMvc` 或 `@AutoConfigureWebTestClient` 配合 |
| `RANDOM_PORT` | 加载 `WebServerApplicationContext`，提供**真实** web 环境；内嵌服务器启动并监听**随机端口** |
| `DEFINED_PORT` | 同上，但监听**定义的端口**（来自 `application.properties`）或默认 **8080** |
| `NONE` | 用 `SpringApplication` 加载 `ApplicationContext`，但**不提供任何 web 环境**（mock 也没有） |

> [!warning] `@Transactional` 测试的回滚范围
> 测试默认在每个测试方法结束时回滚事务。但 `RANDOM_PORT` / `DEFINED_PORT` 隐式提供**真实 servlet 环境**，
> HTTP 客户端与服务器**在不同线程、不同事务**中运行——**服务器端发起的事务不会回滚**。
>
> 另注：`RANDOM_PORT` 下若 management server 使用不同端口，它会在**另一个随机端口**上启动。

##### Detecting Web Application Type（p157）

- Spring MVC 可用 → 配置常规 MVC 应用上下文。
- 只有 Spring WebFlux → 配置 WebFlux 应用上下文。
- **两者都在 → Spring MVC 优先**。要测响应式 web 应用，必须设置 `spring.main.web-application-type`：

```java
@SpringBootTest(properties = "spring.main.web-application-type=reactive")
class MyWebFluxTests { }
```

##### Detecting Test Configuration（p158）

Spring Boot 的 `@*Test` 注解在**你未显式定义配置时**自动搜索主配置：从**测试所在包向上**查找被 `@SpringBootApplication` 或 `@SpringBootConfiguration` 标注的类。

> [!warning] 切片测试与主类的 `@ComponentScan`
> `@SpringBootApplication` 底层的组件扫描定义了 **exclude filters** 以保证 slicing 正常工作。
> 若你在 `@SpringBootApplication` 类上显式使用 `@ComponentScan`，**这些 filter 会被禁用**，切片测试要**自己重新定义**它们。

定制主配置 → 用**嵌套 `@TestConfiguration`** 类：与嵌套 `@Configuration`（会**取代**主配置）不同，`@TestConfiguration` 是**在**主配置**之外追加**。

> [!note] Spring 测试框架会在测试之间**缓存 application context**，因此只要配置相同，耗时的上下文加载只发生一次。

##### Using the Test Configuration Main Method（p159）

默认 `@SpringBootTest` **不会调用你的 main 方法**，而是直接用类本身创建 `ApplicationContext`。若 main 方法里有定制（如改 banner mode、设额外 profile）：

```java
SpringApplication application = new SpringApplication(MyApplication.class);
application.setBannerMode(Banner.Mode.OFF);
application.setAdditionalProfiles("myprofile");
application.run(args);
```

可用 `useMainMethod` 属性改变行为：

| 值 | 行为 |
|---|---|
| `UseMainMethod.ALWAYS` | 总是用 main 方法；**找不到 main 方法则测试失败** |
| `UseMainMethod.WHEN_AVAILABLE` | 有 main 方法就用，否则走标准加载机制 |

```java
@SpringBootTest(useMainMethod = UseMainMethod.ALWAYS)
public class MyApplicationTests { }
```

##### Excluding Test Configuration（p161）

组件扫描会把你只为某个测试写的**顶层配置类**扫到各处。把 `@TestConfiguration` 放在**顶层类**上，表示 `src/test/java` 中的类**不应被扫描拾取**，然后在需要处显式 `@Import`：

```java
@SpringBootTest
@Import(MyTestsConfiguration.class)
class MyTests { }
```

> [!note] 直接使用 `@ComponentScan`（而非通过 `@SpringBootApplication`）时，需要**注册 `TypeExcludeFilter`**。

##### Using Application Arguments（p162）

```java
@SpringBootTest(args = "--app.test=one")
class MyApplicationArgumentTests {
    @Test
    void applicationArgumentsPopulated(@Autowired ApplicationArguments args) {
        assertThat(args.getOptionNames()).containsOnly("app.test");
        assertThat(args.getOptionValues("app.test")).containsOnly("one");
    }
}
```

##### Testing With a Mock Environment（p163）

Spring MVC 下可用 `MockMvc` 或 `WebTestClient`：

```java
@SpringBootTest
@AutoConfigureMockMvc
class MyMockMvcTests {
    @Test
    void testWithMockMvc(@Autowired MockMvc mvc) throws Exception {
        mvc.perform(get("/")).andExpect(status().isOk()).andExpect(content().string("Hello World"));
    }
    // If Spring WebFlux is on the classpath, you can drive MVC tests with a WebTestClient
    @Test
    void testWithWebTestClient(@Autowired WebTestClient webClient) {
        webClient.get().uri("/").exchange().expectStatus().isOk()
                 .expectBody(String.class).isEqualTo("Hello World");
    }
}
```

Spring WebFlux 端点用 `@AutoConfigureWebTestClient` + `WebTestClient`。

> [!warning] mock 环境的边界
> mock 发生在 **Spring MVC 层**，依赖**底层 servlet 容器行为**的代码无法直接用 `MockMvc` 测试。
> 例：Spring Boot 的错误处理基于 servlet 容器的 **"error page"** 支持，所以`MockMvc` 下无法验证具体自定义错误页是否被渲染——需要启动完整服务器。
> 只想测 web 层、不想启动完整 `ApplicationContext` → 用 **`@WebMvcTest`**。

##### Testing With a Running Server（p167）

需要完整服务器时用随机端口 `@SpringBootTest(webEnvironment=WebEnvironment.RANDOM_PORT)`；用 **`@LocalServerPort`** 注入实际端口。

- 可直接 `@Autowired` 一个 **`WebTestClient`**（解析相对链接到运行中的服务器）——**需要 classpath 上有 `spring-webflux`**。
- 不能/不愿加 webflux → 用 **`TestRestTemplate`**：

```java
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
class MyRandomPortTestRestTemplateTests {
    @Test
    void exampleTest(@Autowired TestRestTemplate restTemplate) {
        String body = restTemplate.getForObject("/", String.class);
        assertThat(body).isEqualTo("Hello World");
    }
}
```

##### Customizing WebTestClient（p169）

配置 `WebTestClientBuilderCustomizer` Bean，它会拿到用于创建 `WebTestClient` 的 `WebTestClient.Builder`。

##### Using JMX（p169）

测试上下文框架会缓存 context，因此 **JMX 默认被禁用**（防止相同组件注册到同一 domain）。需要 `MBeanServer` 的测试要开启 JMX 并标 `@DirtiesContext`：

```java
@SpringBootTest(properties = "spring.jmx.enabled=true")
@DirtiesContext
class MyJmxTests { }
```

##### Using Metrics（p171）

使用 `@SpringBootTest` 时，**除 in-memory 之外的 meter registry 都不会被自动配置**。需要把 metrics 导出到不同后端 → 加 **`@AutoConfigureObservability`**。

##### Using Tracing（p171）

使用 `@SpringBootTest` 时 **tracing 不会被自动配置**；需要 tracing → 加 **`@AutoConfigureObservability`**。

##### Mocking and Spying Beans（p171）

`@MockBean` 可为 `ApplicationContext` 中的 Bean 定义 **Mockito mock**：可**新增** Bean，也可**替换**单个已有 Bean 定义。

- 可用在：测试类上、测试的字段上、`@Configuration` 类及其字段上。
- 用在**字段**上时，创建的 mock 实例**也会被注入**。
- **mock 在每个测试方法后自动 reset**。

> [!note] 用了 Spring Boot 测试注解（如 `@SpringBootTest`）时该特性自动启用。其它 arrangement 需显式加监听器：
> `@TestExecutionListeners({ MockitoTestExecutionListener.class, ResetMocksTestExecutionListener.class })`

```java
@SpringBootTest
class MyTests {
    @Autowired
    private Reverser reverser;
    @MockBean
    private RemoteService remoteService;
    @Test
    void exampleTest() {
        given(this.remoteService.getValue()).willReturn("spring");
        String reverse = this.reverser.getReverseValue(); // Calls injected RemoteService
        assertThat(reverse).isEqualTo("gnirps");
    }
}
```

> [!warning] `@MockBean` / `@SpyBean` 的三个坑
> 1. **不能**用来 mock 在 **application context refresh 期间**被使用的 Bean 的行为——测试执行时 refresh 已完成，配置 mock 太晚了；这种情况改用 **`@Bean` 方法**创建并配置 mock。
> 2. **CGLib 代理**（如 scoped bean）把被代理方法声明为 `final`，Mockito 默认**无法** mock/spy final 方法 → 加 `org.mockito:mockito-inline` 启用 **inline mock maker**。
> 3. `@MockBean` / `@SpyBean` **会影响上下文缓存 key**，很可能**增加上下文数量**（拖慢测试）。

`@SpyBean` 可用 Mockito spy 包装任意已有 Bean。

> [!tip] 两个 spy 细节
> - 用 `@SpyBean` spy 带 **`@Cacheable`** 且**按名引用参数**的方法 → 应用必须**用 `-parameters` 编译**（spy 后参数名要对缓存基础设施可见）。
> - spy 一个**被 Spring 代理**的 Bean 时，某些场景（用 `given` / `when` 设置期望）需先剥掉代理：`AopTestUtils.getTargetObject(yourProxiedSpy)`。

##### Auto-configured Tests（p175）

`spring-boot-test-autoconfigure` 提供一批注解来自动配置「切片」：每个都提供一个 `@…Test` 注解（加载 `ApplicationContext`）+ 若干 `@AutoConfigure…` 注解（定制自动配置设置）。

> [!warning] 切片的两条限制
> 1. 每个切片把组件扫描限制到合适的组件，并只加载**非常有限**的一组自动配置类。要排除其中某个，多数 `@…Test` 提供 **`excludeAutoConfiguration`** 属性，或用 `@ImportAutoConfiguration#exclude`。
> 2. **一个测试里用多个 `@…Test` 注解组合切片是不支持的**——选一个 `@…Test`，再手工 `@Import` 其它切片的 `@AutoConfigure…` 注解。
>
> `@AutoConfigure…` 注解也可以配合标准 `@SpringBootTest` 使用（你想用某些自动配置的测试 Bean 但不想 slicing 时）。

##### Auto-configured JSON Tests（p175）

`@JsonTest` 自动配置可用的 JSON mapper：Jackson `ObjectMapper`（含任何 `@JsonComponent` Bean 与 Jackson Modules）/ `Gson` / `Jsonb`。需要定制自动配置元素 → `@AutoConfigureJsonTesters`。

Spring Boot 提供基于 AssertJ 的辅助类，配合 **JSONAssert** 与 **JsonPath**：`JacksonTester`、`GsonTester`、`JsonbTester`、`BasicJsonTester`（分别对应 Jackson / Gson / Jsonb / String）。使用 `@JsonTest` 时辅助字段可 `@Autowired`。

```java
@JsonTest
class MyJsonTests {
    @Autowired
    private JacksonTester<VehicleDetails> json;
    @Test
    void serialize() throws Exception {
        VehicleDetails details = new VehicleDetails("Honda", "Civic");
        // Assert against a `.json` file in the same package as the test
        assertThat(this.json.write(details)).isEqualToJson("expected.json");
        // Or use JSON path based assertions
        assertThat(this.json.write(details)).hasJsonPathStringValue("@.make");
        assertThat(this.json.write(details)).extractingJsonPathStringValue("@.make").isEqualTo("Honda");
    }
    @Test
    void deserialize() throws Exception {
        String content = "{\"make\":\"Ford\",\"model\":\"Focus\"}";
        assertThat(this.json.parse(content)).isEqualTo(new VehicleDetails("Ford", "Focus"));
        assertThat(this.json.parseObject(content).getMake()).isEqualTo("Ford");
    }
}
```

> [!note] JSON helper 类也可**直接在标准单元测试**里用——不用 `@JsonTest` 时在 `@Before` 里调用 helper 的 **`initFields`** 方法。
> 断言某个 JSON path 上的**数值**时，`isEqualTo` 可能因类型不可用 → 用 AssertJ 的 **`satisfies`**：
> `assertThat(this.json.write(value)).extractingJsonPathNumberValue("@.test.numberValue").satisfies((number) -> assertThat(number.floatValue()).isCloseTo(0.15f, within(0.01f)));`

##### Auto-configured Spring MVC Tests（p178）

`@WebMvcTest`：自动配置 Spring MVC 基础设施，扫描范围限于 `@Controller`、`@ControllerAdvice`、`@JsonComponent`、`Converter`、`GenericConverter`、`Filter`、`HandlerInterceptor`、`WebMvcConfigurer`、`WebMvcRegistrations`、`HandlerMethodArgumentResolver`。

- **常规 `@Component` 与 `@ConfigurationProperties` Bean 不被扫描**；要包含后者用 `@EnableConfigurationProperties`。
- 需要注册额外组件（如 Jackson Module）→ 在测试上用 `@Import`。
- 常限定到**单个 controller** 并配合 `@MockBean`。
- **自动配置 `MockMvc`**。非 `@WebMvcTest`（如 `@SpringBootTest`）下加 `@AutoConfigureMockMvc` 也能自动配置。

```java
@WebMvcTest(UserVehicleController.class)
class MyControllerTests {
    @Autowired
    private MockMvc mvc;
    @MockBean
    private UserVehicleService userVehicleService;
    @Test
    void testExample() throws Exception {
        given(this.userVehicleService.getVehicleDetails("sboot"))
            .willReturn(new VehicleDetails("Honda", "Civic"));
        this.mvc.perform(get("/sboot/vehicle").accept(MediaType.TEXT_PLAIN))
            .andExpect(status().isOk())
            .andExpect(content().string("Honda Civic"));
    }
}
```

- 需要定制自动配置元素（例如何时应用 servlet filter）→ 用 `@AutoConfigureMockMvc` 的属性。
- 用 **HtmlUnit / Selenium** 时，自动配置还提供 HtmlUnit `WebClient` Bean 和/或 Selenium `WebDriver` Bean。

> [!warning] WebDriver 的 scope
> Spring Boot 默认把 `WebDriver` Bean 放进一个特殊的 **"scope"**，确保每个测试后 driver 退出、并注入新实例。不想要这行为 → 给 `WebDriver` 的 `@Bean` 定义加 `@Scope("singleton")`。
> Spring Boot 创建的 **webDriver scope 会替换任何同名用户自定义 scope**。

- classpath 上有 Spring Security 时，`@WebMvcTest` 还会扫描 `WebSecurityConfigurer` Bean；不要彻底禁用 security，改用 Spring Security 的测试支持。

##### Auto-configured Spring WebFlux Tests（p182）

`@WebFluxTest`：扫描范围限于 `@Controller`、`@ControllerAdvice`、`@JsonComponent`、`Converter`、`GenericConverter`、`WebFilter`、`WebFluxConfigurer`；自动配置 **`WebTestClient`**。

```java
@WebFluxTest(UserVehicleController.class)
class MyControllerTests {
    @Autowired
    private WebTestClient webClient;
    @MockBean
    private UserVehicleService userVehicleService;
    @Test
    void testExample() {
        given(this.userVehicleService.getVehicleDetails("sboot"))
            .willReturn(new VehicleDetails("Honda", "Civic"));
        this.webClient.get().uri("/sboot/vehicle").accept(MediaType.TEXT_PLAIN).exchange()
            .expectStatus().isOk()
            .expectBody(String.class).isEqualTo("Honda Civic");
    }
}
```

> [!warning] 三个限制
> 1. 该 setup **只支持 WebFlux 应用**——在 mocked web application 中用 `WebTestClient` 目前只对 WebFlux 有效。
> 2. `@WebFluxTest` **检测不到通过函数式 web 框架注册的路由**；测 `RouterFunction` Bean 请用 `@Import` 或 `@SpringBootTest`。
> 3. **检测不到注册为 `SecurityWebFilterChain` 类型 `@Bean` 的自定义安全配置**；需要时请用 `@Import` 导入注册该 Bean 的配置，或用 `@SpringBootTest`。

##### Auto-configured Spring GraphQL Tests（p185）

先加测试模块依赖：

```xml
<dependency>
  <groupId>org.springframework.graphql</groupId>
  <artifactId>spring-graphql-test</artifactId>
  <scope>test</scope>
</dependency>
<!-- Unless already present in the compile scope -->
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-webflux</artifactId>
  <scope>test</scope>
</dependency>
```

```groovy
testImplementation("org.springframework.graphql:spring-graphql-test")
testImplementation("org.springframework.boot:spring-boot-starter-webflux")
```

该模块提供 **`GraphQlTester`**，Spring Boot 按测试类型自动配置不同变体：

| 变体 | 用途 |
|---|---|
| `ExecutionGraphQlServiceTester` | **服务端**测试，无 client、无 transport |
| `HttpGraphQlTester` | 用 client 连接服务器测试，可有/无 live server |

`@GraphQlTest`：自动配置 Spring GraphQL 基础设施，**不涉及任何 transport 与 server**；扫描限于 `@Controller`、`RuntimeWiringConfigurer`、`JsonComponent`、`Converter`、`GenericConverter`、`DataFetcherExceptionResolver`、`Instrumentation`、`GraphQlSourceBuilderCustomizer`。

```java
@GraphQlTest(GreetingController.class)
class GreetingControllerTests {
    @Autowired
    private GraphQlTester graphQlTester;
    @Test
    void shouldGreetWithSpecificName() {
        this.graphQlTester.document("{ greeting(name: \"Alice\") }").execute()
                .path("greeting").entity(String.class).isEqualTo("Hello, Alice!");
    }
}
```

- `@SpringBootTest` 是完整集成测试：随机/定义端口下会配置 **live server** 并自动提供 `HttpGraphQlTester` Bean；**MOCK** 环境下需加 **`@AutoConfigureHttpGraphQlTester`** 才能拿到该 Bean。

```java
@AutoConfigureHttpGraphQlTester
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.MOCK)
class GraphQlIntegrationTests {
    @Test
    void shouldGreetWithSpecificName(@Autowired HttpGraphQlTester graphQlTester) {
        HttpGraphQlTester authenticatedTester = graphQlTester.mutate()
                .webTestClient((client) -> client.defaultHeaders((headers) -> headers.setBasicAuth("admin", "ilovespring")))
                .build();
        authenticatedTester.document("{ greeting(name: \"Alice\") }").execute()
                .path("greeting").entity(String.class).isEqualTo("Hello, Alice!");
    }
}
```

##### Auto-configured Data Cassandra Tests（p190）

`@DataCassandraTest`：配置 `CassandraTemplate`、扫描 `@Table` 类、配置 Spring Data Cassandra repositories。

```java
@DataCassandraTest
class MyDataCassandraTests {
    @Autowired
    private SomeRepository repository;
}
```

##### Auto-configured Data Couchbase Tests（p191）

`@DataCouchbaseTest`：配置 `CouchbaseTemplate` 或 `ReactiveCouchbaseTemplate`、扫描 `@Document` 类、配置 Spring Data Couchbase repositories。

##### Auto-configured Data Elasticsearch Tests（p192）

`@DataElasticsearchTest`：配置 `ElasticsearchRestTemplate`、扫描 `@Document` 类、配置 Spring Data Elasticsearch repositories。

##### Auto-configured Data JPA Tests（p193）

`@DataJpaTest`：扫描 `@Entity` 类、配置 Spring Data JPA repositories；classpath 有内嵌数据库时一并配置。

- **默认通过设置 `spring.jpa.show-sql=true` 记录 SQL**，可用注解的 **`showSql()`** 属性关闭。
- 默认**事务性**、每个测试结束**回滚**；关闭事务管理：

```java
@DataJpaTest
@Transactional(propagation = Propagation.NOT_SUPPORTED)
class MyNonTransactionalTests { }
```

- 可注入 **`TestEntityManager`**（专为测试设计，替代标准 JPA `EntityManager`）。任何 Spring 测试类加 `@AutoConfigureTestEntityManager` 也能自动配置它——**但要确保测试运行在事务中**（在类或方法上加 `@Transactional`）。
- 需要 `JdbcTemplate` 也可用：

```java
@DataJpaTest
class MyRepositoryTests {
    @Autowired
    private TestEntityManager entityManager;
    @Autowired
    private UserRepository repository;
    @Test
    void testExample() {
        this.entityManager.persist(new User("sboot", "1234"));
        User user = this.repository.findByUsername("sboot");
        assertThat(user.getUsername()).isEqualTo("sboot");
        assertThat(user.getEmployeeNumber()).isEqualTo("1234");
    }
}
```

- 想跑**真实数据库**而非内存库 → `@AutoConfigureTestDatabase(replace = Replace.NONE)`。

##### Auto-configured JDBC Tests（p196）

`@JdbcTest`：类似 `@DataJpaTest`，但**只**需要 `DataSource` 且不用 Spring Data JDBC。默认配置**内嵌内存数据库**与 **`JdbcTemplate`**。默认事务性并回滚；关闭方式同上。

##### Auto-configured Data JDBC Tests（p197）

`@DataJdbcTest`：给用 **Spring Data JDBC repositories** 的测试。默认配置内嵌内存数据库、`JdbcTemplate`、Spring Data JDBC repositories。

> [!note] 扫描范围差异：只扫描 **`AbstractJdbcConfiguration` 子类**，常规 `@Component` / `@ConfigurationProperties` 不扫。

##### Auto-configured jOOQ Tests（p197）

`@JooqTest`：用法同 `@JdbcTest`，但用于 jOOQ。因为 jOOQ 严重依赖**与数据库 schema 对应的 Java schema**，所以**使用已有的 `DataSource`**；想换成内存数据库用 `@AutoConfigureTestDatabase`。`@JooqTest` 配置 **`DSLContext`**；默认事务性并回滚。

##### Auto-configured Data MongoDB Tests（p198）

`@DataMongoTest`：配置 `MongoTemplate`、扫描 `@Document` 类、配置 Spring Data MongoDB repositories。

##### Auto-configured Data Neo4j Tests（p199）

`@DataNeo4jTest`：扫描 `@Node` 类、配置 Spring Data Neo4j repositories；默认事务性并回滚，关闭方式同上。

```java
@DataNeo4jTest
@Transactional(propagation = Propagation.NOT_SUPPORTED)
class MyDataNeo4jTests { }
```

> [!warning] **响应式访问不支持事务性测试**，必须按上面方式配置。

##### Auto-configured Data Redis Tests（p201）

`@DataRedisTest`：扫描 `@RedisHash` 类、配置 Spring Data Redis repositories。

##### Auto-configured Data LDAP Tests（p202）

`@DataLdapTest`：默认配置**内嵌内存 LDAP**（若可用）、`LdapTemplate`、扫描 `@Entry` 类、配置 Spring Data LDAP repositories。

想跑真实 LDAP 服务器 → 排除内嵌 LDAP 自动配置：

```java
@DataLdapTest(excludeAutoConfiguration = EmbeddedLdapAutoConfiguration.class)
class MyDataLdapTests { }
```

##### Auto-configured REST Clients（p203）

`@RestClientTest`：自动配置 Jackson / GSON / Jsonb 支持、配置 `RestTemplateBuilder`、并添加 **`MockRestServiceServer`** 支持。要测的具体 Bean 用 `value` 或 `components` 属性指定。

```java
@RestClientTest(RemoteVehicleDetailsService.class)
class MyRestClientTests {
    @Autowired
    private RemoteVehicleDetailsService service;
    @Autowired
    private MockRestServiceServer server;
    @Test
    void getVehicleDetailsWhenResultIsSuccessShouldReturnDetails() {
        this.server.expect(requestTo("/greet/details")).andRespond(withSuccess("hello", MediaType.TEXT_PLAIN));
        String greeting = this.service.callRestService();
        assertThat(greeting).isEqualTo("hello");
    }
}
```

##### Auto-configured Spring REST Docs Tests（p205）

`@AutoConfigureRestDocs` 让你在 **Mock MVC / REST Assured / WebTestClient** 测试中使用 Spring REST Docs，**免去 JUnit extension**。

- 可覆盖默认输出目录：Maven **默认 `target/generated-snippets`**，Gradle **默认 `build/generated-snippets`**。
- 也可配置出现在文档 URI 中的 **host、scheme、port**。

*With Mock MVC（p205）*

```java
@WebMvcTest(UserController.class)
@AutoConfigureRestDocs
class MyUserDocumentationTests {
    @Autowired
    private MockMvc mvc;
    @Test
    void listUsers() throws Exception {
        this.mvc.perform(get("/users").accept(MediaType.TEXT_PLAIN))
            .andExpect(status().isOk())
            .andDo(document("list-users"));
    }
}
```

定制方式：

| 需求 | 做法 |
|---|---|
| 比注解属性更细的控制 | `RestDocsMockMvcConfigurationCustomizer` Bean，例：`configurer.snippets().withTemplateFormat(TemplateFormats.markdown())` |
| 参数化输出目录 | 定义 `RestDocumentationResultHandler` Bean（`MockMvcRestDocumentation.document("{method-name}")`）；自动配置会用 `alwaysDo` 调用它，使每次 `MockMvc` 调用自动生成默认 snippet |

*With WebTestClient（p210）*

```java
@WebFluxTest
@AutoConfigureRestDocs
class MyUsersDocumentationTests {
    @Autowired
    private WebTestClient webTestClient;
    @Test
    void listUsers() {
        this.webTestClient.get().uri("/").exchange().expectStatus().isOk()
            .expectBody().consumeWith(document("list-users"));
    }
}
```

- 更细控制：`RestDocsWebTestClientConfigurationCustomizer`（例：`configurer.snippets().withEncoding("UTF-8")`）。
- 参数化输出目录：`WebTestClientBuilderCustomizer` 配置一个 consumer：
  `return (builder) -> builder.entityExchangeResultConsumer(document("{method-name}"));`

*With REST Assured（p213）*

`@AutoConfigureRestDocs` 提供一个预配置好 Spring REST Docs 的 **`RequestSpecification`** Bean：

```java
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
@AutoConfigureRestDocs
class MyUserDocumentationTests {
    @Test
    void listUsers(@Autowired RequestSpecification documentationSpec, @LocalServerPort int port) {
        given(documentationSpec)
            .filter(document("list-users"))
        .when()
            .port(port)
            .get("/")
        .then().assertThat()
            .statusCode(is(200));
    }
}
```

> [!tip] 测试切片速查表
>
> | 切片注解 | 自动配置的核心 Bean | 扫描目标 |
> |---|---|---|
> | `@JsonTest` | Jackson `ObjectMapper` / `Gson` / `Jsonb` + `JacksonTester` 等 | `@JsonComponent` |
> | `@WebMvcTest` | `MockMvc` | `@Controller`、`@ControllerAdvice`、`Filter`、`WebMvcConfigurer`… |
> | `@WebFluxTest` | `WebTestClient` | `@Controller`、`WebFilter`、`WebFluxConfigurer`… |
> | `@GraphQlTest` | `GraphQlTester`（无 transport） | `@Controller`、`RuntimeWiringConfigurer`… |
> | `@DataJpaTest` | `TestEntityManager`、`JdbcTemplate` | `@Entity` |
> | `@JdbcTest` | 内嵌 DB + `JdbcTemplate` | — |
> | `@DataJdbcTest` | 内嵌 DB + `JdbcTemplate` + repositories | `AbstractJdbcConfiguration` 子类 |
> | `@JooqTest` | `DSLContext` | — |
> | `@DataMongoTest` | `MongoTemplate` | `@Document` |
> | `@DataNeo4jTest` | repositories | `@Node` |
> | `@DataRedisTest` | repositories | `@RedisHash` |
> | `@DataLdapTest` | 内嵌 LDAP + `LdapTemplate` | `@Entry` |
> | `@DataCassandraTest` | `CassandraTemplate` | `@Table` |
> | `@DataCouchbaseTest` | `CouchbaseTemplate` | `@Document` |
> | `@DataElasticsearchTest` | `ElasticsearchRestTemplate` | `@Document` |
> | `@RestClientTest` | `RestTemplateBuilder` + `MockRestServiceServer` | 指定的 Bean |

REST Assured 更细控制 → `RestDocsRestAssuredConfigurationCustomizer` Bean（例：`configurer.snippets().withTemplateFormat(TemplateFormats.markdown())`）。

##### Auto-configured Spring Web Services Tests（p216）

*Auto-configured Spring Web Services Client Tests（p216）*

`@WebServiceClientTest` 测试**调用** web services 的应用：默认配置一个 **mock `WebServiceServer`** Bean，并自动定制你的 `WebServiceTemplateBuilder`。

```java
@WebServiceClientTest(SomeWebService.class)
class MyWebServiceClientTests {
    @Autowired
    private MockWebServiceServer server;
    @Autowired
    private SomeWebService someWebService;
    @Test
    void mockServerCall() {
        this.server
            .expect(payload(new StringSource("<request/>")))
            .andRespond(withPayload(new StringSource("<response><status>200</status></response>")));
        assertThat(this.someWebService.test())
            .extracting(Response::getStatus)
            .isEqualTo(200);
    }
}
```

*Auto-configured Spring Web Services Server Tests（p218）*

`@WebServiceServerTest` 测试**实现** web services 的应用：默认配置 **`MockWebServiceClient`** Bean，用于调用你的 web service 端点。

```java
@WebServiceServerTest(ExampleEndpoint.class)
class MyWebServiceServerTests {
    @Autowired
    private MockWebServiceClient client;
    @Test
    void mockServerCall() {
        this.client
            .sendRequest(RequestCreators.withPayload(new StringSource("<ExampleRequest/>")))
            .andExpect(ResponseMatchers.payload(new StringSource("<ExampleResponse>42</ExampleResponse>")));
    }
}
```

##### Additional Auto-configuration and Slicing（p220）

每个切片提供一个或多个 `@AutoConfigure…` 注解，定义该切片要包含的自动配置。想**追加**自动配置有两种方式：

```java
@JdbcTest
@ImportAutoConfiguration(IntegrationAutoConfiguration.class)
class MyJdbcTests {
}
```

或在 **`META-INF/spring`** 下放文件，让**所有**使用该切片注解的测试都生效：

```
META-INF/spring/org.springframework.boot.test.autoconfigure.jdbc.JdbcTest.imports
com.example.IntegrationAutoConfiguration
```

> [!warning] 不要用常规 `@Import` 导入自动配置
> 自动配置被 Spring Boot **以特定方式处理**，必须用 `@ImportAutoConfiguration`。
> 该文件可用 `#` 写注释；只要切片或 `@AutoConfigure…` 注解被 `@ImportAutoConfiguration` 元注解，就能这样定制。

##### User Configuration and Slicing（p221）

代码结构合理时，`@SpringBootApplication` 类默认被用作测试的配置。因此**不要把某个功能领域的专属配置堆在主类上**。

反例：主类加 `@EnableBatchProcessing` → 因为它是测试的源配置，**任何切片测试都会尝试启动 Spring Batch**。

正解：把该领域配置移到**与应用同级的独立 `@Configuration` 类**：

```java
@Configuration(proxyBeanMethods = false)
@EnableBatchProcessing
public class MyBatchConfiguration {
    // ...
}
```

> [!warning] 两个易混淆点
> 1. **测试切片会把 `@Configuration` 类排除在扫描之外**：例如一个 `@Configuration` 里定义的 `WebMvcConfigurer` Bean **不会**被 `@WebMvcTest` 加载；但如果把它写成 **`@Component` 实现 `WebMvcConfigurer`**，就会被切片加载。
> 2. **classpath 扫描**：在主类上写 `@ComponentScan({ "com.example.app", "com.example.another" })` 会**覆盖默认扫描指令**，副作用是**无论选哪个切片都会扫描这两个包**（`@DataJpaTest` 会突然扫到你的组件与配置）。同样应把自定义指令移到独立类。
>
> 若无法移动：可在测试层次结构某处创建一个 `@SpringBootConfiguration` 让它被优先使用；或为测试**指定 source**（这会禁用「查找默认配置」的行为）。

##### Using Spock to Test Spring Boot Applications（p225）

**Spock 2.2 或更高**可测试 Spring Boot 应用：加 **`-groovy-4.0` 版本**的 `spock-spring` 模块依赖（`spock-spring` 把 Spring 测试框架集成进 Spock）。

#### 7.8.4 Test Utilities（p225）

几个通用测试工具类打包在 `spring-boot` 里。

##### ConfigDataApplicationContextInitializer（p226）

`ApplicationContextInitializer`，让测试加载 Spring Boot 的 `application.properties` 文件（当你不需要 `@SpringBootTest` 全套特性时）。

```java
@ContextConfiguration(classes = Config.class, initializers = ConfigDataApplicationContextInitializer.class)
class MyConfigFileTests {
    // ...
}
```

> [!warning] 单独使用它**不支持 `@Value("${…}")` 注入**
> 它唯一的职责是确保 `application.properties` 被加载进 Spring 的 `Environment`。
> 想要 `@Value` 支持：要么**额外配置一个 `PropertySourcesPlaceholderConfigurer`**，要么用 `@SpringBootTest`（它会自动配置一个）。

##### TestPropertyValues（p226）

快速往 `ConfigurableEnvironment` 或 `ConfigurableApplicationContext` 加属性：

```java
class MyEnvironmentTests {
    @Test
    void testPropertySources() {
        MockEnvironment environment = new MockEnvironment();
        TestPropertyValues.of("org=Spring", "name=Boot").applyTo(environment);
        assertThat(environment.getProperty("name")).isEqualTo("Boot");
    }
}
```

##### OutputCapture（p227）

JUnit Extension，捕获 `System.out` 与 `System.err`。加 `@ExtendWith(OutputCaptureExtension.class)`，并把 `CapturedOutput` 作为测试类构造器或测试方法的参数注入：

```java
@ExtendWith(OutputCaptureExtension.class)
class MyOutputCaptureTests {
    @Test
    void testName(CapturedOutput output) {
        System.out.println("Hello World!");
        assertThat(output).contains("World");
    }
}
```

##### TestRestTemplate（p228）

`TestRestTemplate` 是 `RestTemplate` 的便利替代，适合集成测试。可拿普通模板或带 **Basic HTTP 认证**（用户名+密码）的模板。**无论哪种都具备容错性：4xx/5xx 不抛异常**，而是通过返回的 `ResponseEntity` 及其状态码检测。

> [!tip] Spring Framework 5.0 的 `WebTestClient` 可用于 WebFlux 集成测试，也可用于 WebFlux 与 MVC 的端到端测试，且提供**流式断言 API**（与 `TestRestTemplate` 不同）。

推荐使用（非强制）**Apache HTTP Client 4.3.2 或更高**：在 classpath 上时 `TestRestTemplate` 会相应配置客户端，并启用两个测试友好特性：

- **不跟随重定向**（可断言响应 location）
- **忽略 Cookie**（模板无状态）

```java
class MyTests {
    private final TestRestTemplate template = new TestRestTemplate();
    @Test
    void testRequest() {
        ResponseEntity<String> headers = this.template.getForEntity("https://myhost.example.com/example", String.class);
        assertThat(headers.getHeaders().getLocation()).hasHost("other.example.com");
    }
}
```

配合 `@SpringBootTest(webEnvironment = RANDOM_PORT / DEFINED_PORT)` 时可注入**完全配置好**的 `TestRestTemplate`；**未指定 host 与 port 的 URL 会自动连到内嵌服务器**。额外定制通过 `RestTemplateBuilder` Bean：

```java
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
class MySpringBootTests {
    @Autowired
    private TestRestTemplate template;
    @Test
    void testRequest() {
        HttpHeaders headers = this.template.getForEntity("/example", String.class).getHeaders();
        assertThat(headers.getLocation()).hasHost("other.example.com");
    }
    @TestConfiguration(proxyBeanMethods = false)
    static class RestTemplateBuilderConfiguration {
        @Bean
        RestTemplateBuilder restTemplateBuilder() {
            return new RestTemplateBuilder().setConnectTimeout(Duration.ofSeconds(1))
                    .setReadTimeout(Duration.ofSeconds(1));
        }
    }
}
```

### 7.9 Creating Your Own Auto-configuration（p232）

> [!abstract] 本节目标
> 把自动配置打进**外部 jar**，仍能被 Spring Boot 拾取；并可关联到一个 **Starter**，由 starter 提供自动配置代码 + 常用库。

#### 7.9.1 Understanding Auto-configured Beans（p232）

- 自动配置类用 **`@AutoConfiguration`** 标注，该注解本身被 **`@Configuration`** 元注解，所以自动配置就是标准 `@Configuration` 类。
- 额外的 `@Conditional` 注解用于约束何时生效；通常用 **`@ConditionalOnClass`** 与 **`@ConditionalOnMissingBean`**——确保「相关类存在」且「你没有自己声明 `@Configuration`」时才生效。
- 可浏览 `spring-boot-autoconfigure` 源码看 Spring 提供的 `@AutoConfiguration` 类（见 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` 文件）。

#### 7.9.2 Locating Auto-configuration Candidates（p232）

Spring Boot 检查已发布 jar 中是否存在 **`META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`** 文件，每行一个类名：

```
com.mycorp.libx.autoconfigure.LibXAutoConfiguration
com.mycorp.libx.autoconfigure.LibXWebAutoConfiguration
```

> [!warning] 自动配置的加载方式唯一
> 自动配置**只能**通过被列在 imports 文件中来加载。确保它们定义在**特定包空间**下，**永远不要**成为组件扫描的目标；
> 而且自动配置类**不应开启组件扫描**去找额外组件——应使用具体的 `@Import`。
> 文件里可用 `#` 加注释。

**排序**

| 手段 | 用法 |
|---|---|
| `@AutoConfiguration` 的 `before` / `beforeName` / `after` / `afterName` 属性 | 直接指定 |
| `@AutoConfigureBefore` / `@AutoConfigureAfter` | 专用注解（如 web 配置需在 `WebMvcAutoConfiguration` 之后） |
| `@AutoConfigureOrder` | 给**彼此不应有直接了解**的自动配置排序；语义同 `@Order`，但为自动配置类提供专用顺序 |

> [!note] 顺序只影响 **bean 定义**的顺序，**不影响**这些 bean 后续被创建的顺序（后者由依赖与 `@DependsOn` 决定）。

#### 7.9.3 Condition Annotations（p233）

Spring Boot 内置一批 `@Conditional` 注解，可复用于你自己的 `@Configuration` 类或单个 `@Bean` 方法：**Class / Bean / Property / Resource / Web Application / SpEL Expression** 六类条件。

##### Class Conditions（p234）

`@ConditionalOnClass` 与 `@ConditionalOnMissingClass` 按特定类的存在/缺失决定是否包含配置。

> [!warning] ASM 解析 ≠ JVM 加载
> 注解元数据用 **ASM** 解析，所以可用 `value` 属性引用**真实类**，即使该类实际不在运行 classpath 上；也可用 `name` 属性以 `String` 指定类名。
> **该机制不适用于 `@Bean` 方法**：方法上的条件以**返回类型**为目标，条件生效前 JVM 已加载该类并处理了方法引用，类不存在就会失败。
> 解法：用**独立的 `@Configuration` 类**隔离条件：

```java
@AutoConfiguration
// Some conditions ...
public class MyAutoConfiguration {
    // Auto-configured beans ...
    @Configuration(proxyBeanMethods = false)
    @ConditionalOnClass(SomeService.class)
    public static class SomeServiceConfiguration {
        @Bean
        @ConditionalOnMissingBean
        public SomeService someService() {
            return new SomeService();
        }
    }
}
```

> [!tip] 若把 `@ConditionalOnClass` / `@ConditionalOnMissingClass` 用作**元注解**来组合自己的复合注解，**必须使用 `name`**（这种情况下引用类不被处理）。

##### Bean Conditions（p236）

`@ConditionalOnBean` / `@ConditionalOnMissingBean` 按特定 Bean 的存在/缺失决定。`value` 按类型、`name` 按名指定；`search` 属性可限制搜索的 `ApplicationContext` 层次。

放在 `@Bean` 方法上时，**目标类型默认为该方法的返回类型**：

```java
@AutoConfiguration
public class MyAutoConfiguration {
    @Bean
    @ConditionalOnMissingBean
    public SomeService someService() {
        return new SomeService();
    }
}
```

> [!warning] bean 定义顺序至关重要
> 这些条件基于「**目前为止已处理的内容**」求值。因此官方**建议只在自动配置类上使用** `@ConditionalOnBean` / `@ConditionalOnMissingBean`
> （它们保证在**任何用户定义 bean 定义被添加之后**才加载）。
>
> 另外：`@ConditionalOnBean` / `@ConditionalOnMissingBean` **不会阻止 `@Configuration` 类被创建**。
> 在类级使用与给每个 `@Bean` 方法标注的**唯一区别**是：条件不匹配时，类级用法会**阻止该 `@Configuration` 类被注册为 bean**。
>
> 声明 `@Bean` 方法时**返回类型要尽可能具体**（实现类而非接口），因为 bean 条件的求值**只能依赖方法签名中的类型信息**。

##### Property Conditions（p238）

`@ConditionalOnProperty` 按 Spring `Environment` 属性决定。用 `prefix` 与 `name` 指定要检查的属性；默认**任何存在且不等于 `false`** 的属性都匹配；可用 `havingValue` 与 `matchIfMissing` 做更高级检查。

##### Resource Conditions（p238）

`@ConditionalOnResource` 仅在特定资源存在时包含配置，资源用常规 Spring 约定指定，如 `file:/home/user/test.dat`。

##### Web Application Conditions（p238）

| 注解 | 含义 |
|---|---|
| `@ConditionalOnWebApplication` / `@ConditionalOnNotWebApplication` | 是否为「web application」 |
| `@ConditionalOnWarDeployment` | 是否为部署到容器的**传统 WAR 应用**（**内嵌服务器运行的应用不匹配**） |

判定标准：

- **servlet-based web application**：使用 Spring `WebApplicationContext`、定义了 **session scope**、或有 `ConfigurableWebEnvironment`。
- **reactive web application**：使用 `ReactiveWebApplicationContext`，或有 `ConfigurableReactiveWebEnvironment`。

##### SpEL Expression Conditions（p238）

`@ConditionalOnExpression` 按 SpEL 表达式结果决定。

> [!warning] 表达式里引用 bean 会导致该 bean 在 refresh 处理中**极早**初始化
> 结果：该 bean **无法参与后处理**（如配置属性绑定），状态可能不完整。

#### 7.9.4 Testing your Auto-configuration（p238）

自动配置受很多因素影响（用户配置、条件求值、库是否存在等）。每个测试都应创建一个**定义良好的 `ApplicationContext`** 表示这些定制的某种组合 —— **`ApplicationContextRunner`** 就是干这个的。

通常定义为测试类的字段以收集基础/公共配置：

```java
private final ApplicationContextRunner contextRunner = new ApplicationContextRunner()
        .withConfiguration(AutoConfigurations.of(MyServiceAutoConfiguration.class));
```

> [!tip] 定义多个自动配置时**无需排序**——它们的调用顺序与运行应用时完全一致。

```java
@Test
void defaultServiceBacksOff() {
    this.contextRunner.withUserConfiguration(UserConfiguration.class).run((context) -> {
        assertThat(context).hasSingleBean(MyService.class);
        assertThat(context).getBean("myCustomService").isSameAs(context.getBean(MyService.class));
    });
}
@Configuration(proxyBeanMethods = false)
static class UserConfiguration {
    @Bean
    MyService myCustomService() {
        return new MyService("mine");
    }
}
```

定制 `Environment`：

```java
@Test
void serviceNameCanBeConfigured() {
    this.contextRunner.withPropertyValues("user.name=test123").run((context) -> {
        assertThat(context).hasSingleBean(MyService.class);
        assertThat(context.getBean(MyService.class).getName()).isEqualTo("test123");
    });
}
```

打印 `ConditionEvaluationReport`（INFO 或 DEBUG 级别）：

```java
new ApplicationContextRunner()
    .withInitializer(ConditionEvaluationReportLoggingListener.forLogLevel(LogLevel.INFO))
    .run((context) -> {
            // Test something...
    });
```

##### Simulating a Web Context（p241）

需要在 servlet / reactive web application context 中测试的自动配置 → 分别用 **`WebApplicationContextRunner`** 或 **`ReactiveWebApplicationContextRunner`**。

##### Overriding the Classpath（p242）

测试某个类/包在运行时**不存在**时的行为 → Spring Boot 提供 **`FilteredClassLoader`**：

```java
@Test
void serviceIsIgnoredIfLibraryIsNotPresent() {
    this.contextRunner.withClassLoader(new FilteredClassLoader(MyService.class))
            .run((context) -> assertThat(context).doesNotHaveBean("myService"));
}
```

#### 7.9.5 Creating Your Own Starter（p242）

一个典型 starter 包含：自动配置 + 定制某技术（称 "acme"）基础设施的代码；在**专属命名空间**暴露若干配置 key；最后提供一个 **starter 依赖**让用户上手。

两个模块（非强制拆分）：

| 模块 | 内容 |
|---|---|
| **autoconfigure** | "acme" 的自动配置代码 |
| **starter** | 对 autoconfigure 模块的依赖 + "acme" + 常用附加依赖（**加 starter 就该提供开始使用该库的一切**） |

> [!note] 何时拆：若 "acme" 有多种 flavor / 选项 / 可选特性，**拆开更好**（能清晰表达某些特性是可选的，且你能打造带主张的 starter，别人也能只用 autoconfigure 模块做自己的 starter）。
> 若自动配置很简单、无可选特性，**合并成一个 starter 模块**完全可以。

##### Naming（p243）

- **不要**以 `spring-boot` 开头命名你的模块（即使 Maven groupId 不同）——未来官方可能为你自动配置的这个东西提供官方支持。
- 经验规则：
  - autoconfigure 模块 = **`acme-spring-boot`**
  - starter = **`acme-spring-boot-starter`**
  - 只有一个合并模块 = **`acme-spring-boot-starter`**

##### Configuration keys（p243）

配置 key 必须用**你自己拥有的唯一命名空间**作前缀（如 `acme`），**不要**放进 Spring Boot 使用的命名空间（`server`、`management`、`spring` 等）——否则未来官方修改这些命名空间可能破坏你的模块。

```java
@ConfigurationProperties("acme")
public class AcmeProperties {
    /**
     * Whether to check the location of acme resources.
     */
    private boolean checkLocation = true;
    /**
     * Timeout for establishing a connection to the acme server.
     */
    private Duration loginTimeout = Duration.ofSeconds(3);
    // getters/setters
}
```

文档化规则（官方内部约定）：

- `@ConfigurationProperties` 字段 Javadoc **只用纯文本**（它们在加入 JSON 前不会被处理）。
- 描述**不要**以 "The" 或 "A" 开头。
- boolean 类型以 **"Whether"** 或 **"Enable"** 开头。
- 集合类型以 **"Comma-separated list"** 开头。
- 用 `java.time.Duration` 而非 `long`，默认单位非毫秒时要说明（如 "If a duration suffix is not specified, seconds will be used"）。
- **除非默认值必须在运行时决定**，否则不要在描述里写默认值。
- 务必**触发元数据生成**（`META-INF/spring-configuration-metadata.json`）以便 IDE 辅助。

##### The “autoconfigure” Module（p245）

包含上手该库所需的一切，也可包含配置 key 定义（`@ConfigurationProperties`）与用于进一步定制组件初始化方式的回调接口。

> [!tip] 把对库的依赖标记为 **optional**
> 这样 autoconfigure 模块更容易被引入；库不被提供时 Spring Boot **默认退让**。

Spring Boot 用**注解处理器**把自动配置上的条件收集进元数据文件 **`META-INF/spring-autoconfigure-metadata.properties`**。该文件存在时会被用来**提前过滤掉不匹配的自动配置，从而改善启动时间**。

Maven：

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-autoconfigure-processor</artifactId>
    <optional>true</optional>
</dependency>
```

若**直接在应用里**定义自动配置，需配置 `spring-boot-maven-plugin`，**防止 `repackage` goal 把该依赖打进 fat jar**：

```xml
<plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
    <configuration>
        <excludes>
            <exclude>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-autoconfigure-processor</artifactId>
            </exclude>
        </excludes>
    </configuration>
</plugin>
```

Gradle：

```groovy
dependencies {
    annotationProcessor "org.springframework.boot:spring-boot-autoconfigure-processor"
}
```

##### Starter Module（p246）

**starter 实际上是个空 jar**，唯一目的是提供使用该库所需的依赖——可视为「上手所需之物」的一份**有主张的清单**。

- 不要对被添加进的工程做假设；你自动配置的库若通常需要其它 starter，也要一并声明。
- 可选依赖很多时，**不要包含对典型用法不必要的依赖**（即**不要包含可选依赖**）。

> [!note] 硬性要求：starter **必须直接或间接引用核心 `spring-boot-starter`**（若你的 starter 依赖另一个 starter 则无需再加）。
> 这样即使工程只加了你的自定义 starter，Spring Boot 的**核心特性也会因核心 starter 的存在而生效**。

### 7.10 Kotlin Support（p247）

Spring Boot 通过 Spring Framework、Spring Data、Reactor 的既有支持来提供 Kotlin 支持。最快上手：`start.spring.io` 创建 Kotlin 工程。

#### 7.10.1 Requirements（p247）

- Spring Boot 要求 **Kotlin 1.7.x 及以上**，并通过依赖管理**管理合适的 Kotlin 版本**。
- classpath 上必须有 **`org.jetbrains.kotlin:kotlin-stdlib`** 与 **`org.jetbrains.kotlin:kotlin-reflect`**；也可用变体 `kotlin-stdlib-jdk7` / `kotlin-stdlib-jdk8`。
- **Kotlin 类默认 final** → 通常需要配置 **`kotlin-spring` 插件**，自动 **open** Spring 注解的类以便被代理。
- 序列化/反序列化 JSON 需要 **Jackson 的 Kotlin module**；在 classpath 上时**自动注册**。若 Jackson 与 Kotlin 都在但缺该模块 → **打印警告**。

#### 7.10.2 Null-safety（p247）

Kotlin 的 null-safety 在**编译期**处理 null。虽然 Java 类型系统无法表达 null-safety，但 Spring Framework、Spring Data、Reactor 已通过**工具友好注解**为其 API 提供 null-safety。

- 默认：Kotlin 中使用的 Java API 类型被识别为 **platform types**（null 检查放宽）。
- Kotlin 对 **JSR 305 注解**的支持 + 可空性注解 ⇒ 相关 Spring API 在 Kotlin 中获得 null-safety。
- 用 **`-Xjsr305={strict|warn|ignore}`** 编译器 flag 配置；**默认行为等同于 `-Xjsr305=warn`**。
- 要让 Kotlin 从 Spring API 推断的类型**考虑 null-safety，需要 `strict`**；但要意识到 Spring API 的可空性声明**即使在 minor 版本之间也可能演进**，未来会加更多检查。

> [!warning] 尚未支持
> **泛型类型参数、varargs、数组元素**的可空性还不支持（见 SPR-15942）；且 **Spring Boot 自身 API 尚未加注解**。

#### 7.10.3 Kotlin API（p248）

> [!abstract] 本节给的是"惯用 Kotlin 写法"
> Spring Boot 对 Kotlin 的支持不止"能编译"，而是提供了两个**专属便利**：`runApplication`（替代 `SpringApplication.run`）与一批 **Kotlin extensions**（利用 reified 类型参数简化测试 API）。
> 前置：7.10.1 Requirements（Kotlin 版本受管，见附录 F 的 `kotlin.version`）、7.10.2 Null-safety（`-Xjsr305` 编译器开关）。

##### runApplication（p248）

```kotlin
import org.springframework.boot.autoconfigure.SpringBootApplication
import org.springframework.boot.runApplication

@SpringBootApplication
class MyApplication
fun main(args: Array<String>) {
    runApplication<MyApplication>(*args)
}
```

是 `SpringApplication.run(MyApplication::class.java, *args)` 的 **drop-in 替代**，也支持定制：

```kotlin
runApplication<MyApplication>(*args) {
    setBannerMode(OFF)
}
```

##### Extensions（p248）

Kotlin extensions 用于给既有 API 增加 Kotlin 专属便利。Spring Boot Kotlin API 提供了 **`TestRestTemplate` extensions**（类似 Spring Framework 为 `RestOperations` 提供的那些），其中可利用 Kotlin 的 **reified 类型参数**。

#### 7.10.4 Dependency management（p249）

为避免 classpath 上混用不同版本 Kotlin 依赖，Spring Boot **导入 Kotlin BOM**。

- Maven：通过 **`kotlin.version`** 属性定制版本，并为 `kotlin-maven-plugin` 提供 plugin management。
- Gradle：Spring Boot 插件**自动对齐** `kotlin.version` 与 Kotlin 插件版本。
- Spring Boot 还通过导入 **Kotlin Coroutines BOM** 管理协程依赖版本，可用 **`kotlin-coroutines.version`** 属性定制。

> [!tip] 在 `start.spring.io` 上创建带至少一个响应式依赖的 Kotlin 工程时，默认提供 `org.jetbrains.kotlinx:kotlinx-coroutines-reactor`。

#### 7.10.5 @ConfigurationProperties（p249）

`@ConfigurationProperties` **配合构造器绑定**时支持带**不可变 `val` 属性**的类：

```kotlin
@ConfigurationProperties("example.kotlin")
data class KotlinExampleProperties(
        val name: String,
        val description: String,
        val myService: MyService) {
    data class MyService(
            val apiToken: String,
            val uri: URI
    )
}
```

> [!tip] 用注解处理器生成自己的元数据时，需用 **kapt** 配置 `spring-boot-configuration-processor` 依赖。
> 注意：由于 kapt 提供的模型限制，**某些特性不工作**（如检测默认值或 deprecated 项）。

#### 7.10.6 Testing（p249）

虽然可用 JUnit 4 测 Kotlin，但**默认提供并推荐 JUnit 5**。JUnit 5 让测试类**只实例化一次**并在该类的所有测试中复用，因此可以在**非 static 方法**上使用 `@BeforeAll` / `@AfterAll` —— 非常适合 Kotlin。

Mock Kotlin 类推荐 **MockK**；需要 `@MockBean` / `@SpyBean` 的 MockK 等价物 → 用 **SpringMockK**，提供 `@MockkBean` 与 `@SpykBean`。

#### 7.10.7 Resources（p250）

##### Further reading（p250）
Kotlin language reference、Kotlin Slack（`#spring` 频道）、Stack Overflow（`spring` + `kotlin` 标签）、Try Kotlin in your browser、Kotlin blog、Awesome Kotlin、以及若干教程（building web applications with Spring Boot and Kotlin、Developing Spring Boot applications with Kotlin、A Geospatial Messenger with Kotlin Spring Boot and PostgreSQL、Introducing Kotlin support in Spring Framework 5.0、Spring Framework 5 Kotlin APIs the functional way）。

##### Examples（p250）
`spring-boot-kotlin-demo`（Boot + Spring Data JPA）、`mixit`（Boot 2 + WebFlux + Reactive Spring Data MongoDB）、`spring-kotlin-fullstack`、`spring-petclinic-kotlin`、`spring-kotlin-deepdive`（Boot 1.0+Java → Boot 2.0+Kotlin 迁移）、`spring-boot-coroutines-demo`。

### 7.11 What to Read Next（p250）

想深入本章提到的类 → Spring Boot API 文档或直接看源码；具体问题 → how-to 章节。熟悉核心特性后可继续读 **production-ready features**。

## 8. Web（p251）

> [!abstract] 本章主线
> Spring Boot 非常适合 web 应用开发：可用内嵌 **Tomcat / Jetty / Undertow / Netty** 创建自包含 HTTP 服务器。
> 三条技术路线：**Servlet（Spring MVC / Jersey）**、**Reactive（WebFlux）**、以及横切能力（优雅停机、Spring Security、Spring Session、GraphQL、HATEOAS）。

### 8.1 Servlet Web Applications（p251）

想构建 servlet-based web 应用 → 利用 Spring Boot 对 **Spring MVC** 或 **Jersey** 的自动配置。

#### 8.1.1 The “Spring Web MVC Framework”（p251）

**Spring MVC** 是富 "model view controller" web 框架：创建 `@Controller` / `@RestController` Bean 处理 HTTP 请求，方法用 `@RequestMapping` 映射到 HTTP。

```java
@RestController
@RequestMapping("/users")
public class MyRestController {
    private final UserRepository userRepository;
    private final CustomerRepository customerRepository;
    public MyRestController(UserRepository userRepository, CustomerRepository customerRepository) { ... }

    @GetMapping("/{userId}")
    public User getUser(@PathVariable Long userId) {
        return this.userRepository.findById(userId).get();
    }
    @GetMapping("/{userId}/customers")
    public List<Customer> getUserCustomers(@PathVariable Long userId) {
        return this.userRepository.findById(userId).map(this.customerRepository::findByUser).get();
    }
    @DeleteMapping("/{userId}")
    public void deleteUser(@PathVariable Long userId) {
        this.userRepository.deleteById(userId);
    }
}
```

**“WebMvc.fn”（函数式变体）** 把**路由配置**与**请求处理**分离：

```java
@Configuration(proxyBeanMethods = false)
public class MyRoutingConfiguration {
    private static final RequestPredicate ACCEPT_JSON = accept(MediaType.APPLICATION_JSON);
    @Bean
    public RouterFunction<ServerResponse> routerFunction(MyUserHandler userHandler) {
        return route()
                .GET("/{user}", ACCEPT_JSON, userHandler::getUser)
                .GET("/{user}/customers", ACCEPT_JSON, userHandler::getUserCustomers)
                .DELETE("/{user}", ACCEPT_JSON, userHandler::deleteUser)
                .build();
    }
}
```

```java
@Component
public class MyUserHandler {
    public ServerResponse getUser(ServerRequest request) {
        ...
        return ServerResponse.ok().build();
    }
    public ServerResponse getUserCustomers(ServerRequest request) { ... }
    public ServerResponse deleteUser(ServerRequest request) { ... }
}
```

##### Spring MVC Auto-configuration（p257）

Spring Boot 的 Spring MVC 自动配置在 Spring 默认值之上增加了：

| 增加的特性 |
|---|
| `ContentNegotiatingViewResolver` 与 `BeanNameViewResolver` Bean |
| 静态资源支持，含 **WebJars** |
| 自动注册 `Converter`、`GenericConverter`、`Formatter` Bean |
| `HttpMessageConverters` 支持 |
| 自动注册 `MessageCodesResolver` |
| 静态 `index.html` 支持 |
| 自动使用 `ConfigurableWebBindingInitializer` Bean |

三级定制方式：

| 目标 | 做法 |
|---|---|
| 保留 Boot 定制 + 追加 MVC 定制（interceptors、formatters、view controllers 等） | 加自己的 `@Configuration` 类实现 **`WebMvcConfigurer`**，但**不要**加 `@EnableWebMvc` |
| 提供自定义 `RequestMappingHandlerMapping` / `RequestMappingHandlerAdapter` / `ExceptionHandlerExceptionResolver` 且**仍保留** Boot 定制 | 声明 **`WebMvcRegistrations`** 类型的 Bean |
| 完全接管 Spring MVC | 自己的 `@Configuration` 加 **`@EnableWebMvc`**，或加 `@Configuration` 标注的 `DelegatingWebMvcConfiguration` |

> [!warning] Spring MVC 用的是**另一个 `ConversionService`**
> 与转换 `application.properties` / `.yaml` 值的那个**不是同一个**。
> 因此 **`Period`、`Duration`、`DataSize` 转换器不可用，`@DurationUnit` 与 `@DataSizeUnit` 注解会被忽略**。
> 定制方式：提供一个带 `addFormatters` 方法的 `WebMvcConfigurer` Bean，注册任意 converter，或委托给 `ApplicationConversionService` 的静态方法。

##### HttpMessageConverters（p257）

Spring MVC 用 `HttpMessageConverter` 接口转换 HTTP 请求与响应。开箱默认值：对象自动转 **JSON**（Jackson）或 **XML**（Jackson XML 扩展，若不可用则用 JAXB）；**字符串默认 UTF-8 编码**。

```java
@Configuration(proxyBeanMethods = false)
public class MyHttpMessageConvertersConfiguration {
    @Bean
    public HttpMessageConverters customConverters() {
        HttpMessageConverter<?> additional = new AdditionalHttpMessageConverter();
        HttpMessageConverter<?> another = new AnotherHttpMessageConverter();
        return new HttpMessageConverters(additional, another);
    }
}
```

上下文中**任何** `HttpMessageConverter` Bean 都会被加入转换器列表，也可用同样方式**覆盖默认转换器**。

##### MessageCodesResolver（p259）

Spring MVC 用 `MessageCodesResolver` 从绑定错误生成错误码。把 **`spring.mvc.message-codes-resolver-format`** 设为 `PREFIX_ERROR_CODE` 或 `POSTFIX_ERROR_CODE`，Spring Boot 就会为你创建一个（见 `DefaultMessageCodesResolver.Format` 枚举）。

##### Static Content（p259）

默认从 classpath 下 **`/static`（或 `/public` / `/resources` / `/META-INF/resources`）** 目录，或 `ServletContext` 根目录提供静态内容，使用 Spring MVC 的 **`ResourceHttpRequestHandler`**（可通过自己的 `WebMvcConfigurer` 覆盖 `addResourceHandlers` 修改）。

- 独立 web 应用中容器的 **default servlet 默认不启用**，用 **`server.servlet.register-default-servlet`** 开启；它作为 fallback（Spring 决定不处理时从 `ServletContext` 根提供内容）。
- 默认资源映射在 **`/**`**，用 **`spring.mvc.static-path-pattern`** 调整：

```properties
spring.mvc.static-path-pattern=/resources/**
```

- 用 **`spring.web.resources.static-locations`** 定制静态资源位置（**替换**默认值），**根 servlet context path `/` 会被自动加入**。
- **Webjars**：默认 `/webjars/**` 路径下的资源从 Webjars 格式打包的 jar 中提供，可用 **`spring.mvc.webjars-path-pattern`** 定制。

> [!warning] 打成 jar 时不要用 `src/main/webapp`
> 该目录虽是常见标准，但**只对 war 打包有效**，生成 jar 时**被大多数构建工具静默忽略**。

- **版本无关 URL**：加 `webjars-locator-core` 依赖 → `"/webjars/jquery/jquery.min.js"` 解析为 `"/webjars/jquery/x.y.z/jquery.min.js"`。
  **JBoss 上需改用 `webjars-locator-jboss-vfs`**，否则所有 Webjars 解析为 **404**。
- **Cache busting（内容哈希）**：

```properties
spring.web.resources.chain.strategy.content.enabled=true
spring.web.resources.chain.strategy.content.paths=/**
```

效果：`<link href="/css/spring-2a2d595e6ed9a0b24f027f2b63b134d6.css"/>`

> [!note] 资源链接在**模板运行时**被重写，靠为 **Thymeleaf 与 FreeMarker** 自动配置的 `ResourceUrlEncodingFilter`。
> 使用 **JSP** 时需**手动声明**该 filter；其它模板引擎目前不自动支持（可用自定义模板宏/helper + `ResourceUrlProvider`）。

- **"fixed" 策略**（不改文件名，只在 URL 加静态版本串），可与 content 策略组合：

```properties
spring.web.resources.chain.strategy.content.enabled=true
spring.web.resources.chain.strategy.content.paths=/**
spring.web.resources.chain.strategy.fixed.enabled=true
spring.web.resources.chain.strategy.fixed.paths=/js/lib/
spring.web.resources.chain.strategy.fixed.version=v12
```

结果：`/js/lib/` 下的 JS 模块用固定版本（`/v12/js/lib/mymodule.js`），其它资源仍用 content 哈希。更多选项见 `WebProperties.Resources`。

##### Welcome Page（p261）

Spring Boot 同时支持**静态**与**模板化**欢迎页：先在配置的静态内容位置找 **`index.html`**；找不到再找 **index 模板**；任一找到即自动作为欢迎页。

##### Custom Favicon（p261）

与其它静态资源一样，Spring Boot 会在配置的静态内容位置查找 **`favicon.ico`**，存在即自动作为应用 favicon。

##### Path Matching and Content Negotiation（p261）

Spring Boot **默认关闭后缀模式匹配**：`"GET /projects/spring-boot.json"` **不会**匹配 `@GetMapping("/projects/spring-boot")`。这是 Spring MVC 应用的最佳实践（后缀匹配过去主要服务于不发正确 `Accept` 头的 HTTP 客户端，如今 Content Negotiation 更可靠）。

替代方案——用**查询参数**：

```properties
spring.mvc.contentnegotiation.favor-parameter=true
# 换参数名：
spring.mvc.contentnegotiation.parameter-name=myparam
```

于是 `"GET /projects/spring-boot?format=json"` 可映射到 `@GetMapping("/projects/spring-boot")`。

自定义 media type：

```properties
spring.mvc.contentnegotiation.media-types.markdown=text/markdown
```

**路径匹配策略**（Spring Framework 5.3 起）：除 `AntPathMatcher` 外新增 `PathPatternParser`：

```properties
spring.mvc.pathmatch.matching-strategy=path-pattern-parser
```

> [!warning] `PathPatternParser` 是优化实现，但**限制部分路径模式变体**：
> 与**后缀模式匹配**不兼容，也与**用 servlet 前缀映射 `DispatcherServlet`**（`spring.mvc.servlet.path`）不兼容。

## ConfigurableWebBindingInitializer（p263）

Spring MVC 用 `WebBindingInitializer` 为特定请求初始化 `WebDataBinder`。若你创建自己的 **`ConfigurableWebBindingInitializer`** `@Bean`，Spring Boot 会自动配置 Spring MVC 使用它。

## Template Engines（p263）

除 REST web services，也可用 Spring MVC 提供动态 HTML。Spring Boot 为以下模板引擎提供自动配置：**FreeMarker、Groovy、Thymeleaf、Mustache**（另有 Thymeleaf/FreeMarker/JSP 等多种技术可选）。

- 默认配置下模板从 **`src/main/resources/templates`** 自动拾取。
- **应尽量避免 JSP**——与内嵌 servlet 容器配合时有若干已知限制。

> [!warning] IDE 中 classpath 顺序可能不同
> 从 IDE 的 main 方法运行 与 用 Maven/Gradle 或从打包 jar 运行，**classpath 顺序不同**，可能导致 Spring Boot **找不到预期模板**。
> 解法：在 IDE 里重排 classpath，把**模块的 classes 与 resources 放最前**。

## Error Handling（p264）

默认 Spring Boot 提供 **`/error`** 映射，以合理方式处理所有错误，并在 servlet 容器中注册为 **"global" error page**：

| 客户端 | 响应 |
|---|---|
| machine clients | JSON：错误详情 + HTTP 状态 + 异常消息 |
| browser clients | **"whitelabel"** 错误视图，HTML 渲染同样数据（定制：加一个解析为 `error` 的 `View`） |

- 可用一批 **`server.error.*`** 属性定制默认行为（见附录 "Server Properties"）。
- 完全替换默认行为：实现 **`ErrorController`** 并注册该类型的 Bean 定义；或加一个 **`ErrorAttributes`** 类型的 Bean（沿用既有机制但替换内容）。

> [!tip] `BasicErrorController` 可作为自定义 `ErrorController` 的基类
> 特别适合「为新的 content type 加 handler」（默认专门处理 `text/html`，其它走 fallback）。
> 做法：继承 `BasicErrorController`，加一个带 `@RequestMapping`（含 `produces` 属性）的 public 方法，并创建该新类型的 Bean。

**RFC 7807 Problem Details**（Spring Framework 6.0 起）：设置 **`spring.mvc.problemdetails.enabled=true`** 后，Spring MVC 可产出 `application/problem+json`：

```json
{
  "type": "https://example.org/problems/unknown-project",
  "title": "Unknown project",
  "status": 404,
  "detail": "No project found for id 'spring-unknown'",
  "instance": "/projects/spring-unknown"
}
```

也可用 `@ControllerAdvice` 定制特定 controller 和/或异常类型返回的 JSON 文档：

```java
@ControllerAdvice(basePackageClasses = SomeController.class)
public class MyControllerAdvice extends ResponseEntityExceptionHandler {
    @ResponseBody
    @ExceptionHandler(MyException.class)
    public ResponseEntity<?> handleControllerException(HttpServletRequest request, Throwable ex) {
        HttpStatus status = getStatus(request);
        return new ResponseEntity<>(new MyErrorBody(status.value(), ex.getMessage()), status);
    }
    private HttpStatus getStatus(HttpServletRequest request) {
        Integer code = (Integer) request.getAttribute(RequestDispatcher.ERROR_STATUS_CODE);
        HttpStatus status = HttpStatus.resolve(code);
        return (status != null) ? status : HttpStatus.INTERNAL_SERVER_ERROR;
    }
}
```

> [!warning] 控制器层处理的错误不会计入 metrics
> 解决：把已处理的异常设为 request attribute：

```java
@Controller
public class MyController {
    @ExceptionHandler(CustomException.class)
    String handleCustomException(HttpServletRequest request, CustomException ex) {
        request.setAttribute(ErrorAttributes.ERROR_ATTRIBUTE, ex);
        return "errorView";
    }
}
```

## Custom Error Pages（p267）

为给定状态码显示自定义 HTML 错误页 → 在 **`/error` 目录**加文件。可以是静态 HTML（放在任一静态资源目录下）或用模板构建。**文件名应为精确状态码或系列掩码**。

```
src/
 +- main/
     +- java/
     |   + <source code>
     +- resources/
         +- public/
             +- error/
             |   +- 404.html
             +- <other public assets>
```

```
src/
 +- main/
     +- resources/
         +- templates/
             +- error/
             |   +- 5xx.ftlh
             +- <other templates>
```

更复杂映射 → 加实现 **`ErrorViewResolver`** 接口的 Bean：

```java
public class MyErrorViewResolver implements ErrorViewResolver {
    @Override
    public ModelAndView resolveErrorView(HttpServletRequest request, HttpStatus status, Map<String, Object> model) {
        // Use the request or status to optionally return a ModelAndView
        if (status == HttpStatus.INSUFFICIENT_STORAGE) {
            // We could add custom model values here
            new ModelAndView("myview");
        }
        return null;
    }
}
```

也可使用常规 Spring MVC 特性（`@ExceptionHandler` 方法与 `@ControllerAdvice`），`ErrorController` 会接管任何**未处理**的异常。

## Mapping Error Pages Outside of Spring MVC（p270）

不使用 Spring MVC 的应用可用 **`ErrorPageRegistrar`** 接口直接注册 `ErrorPages`。该抽象**直接与底层内嵌 servlet 容器协作**，即使没有 Spring MVC 的 `DispatcherServlet` 也能工作。

```java
@Configuration(proxyBeanMethods = false)
public class MyErrorPagesConfiguration {
    @Bean
    public ErrorPageRegistrar errorPageRegistrar() {
        return this::registerErrorPages;
    }
    private void registerErrorPages(ErrorPageRegistry registry) {
        registry.addErrorPages(new ErrorPage(HttpStatus.BAD_REQUEST, "/400"));
    }
}
```

> [!warning] 若注册的 `ErrorPage` 路径最终由 **Filter** 处理（Jersey、Wicket 等非 Spring web 框架常见），
> 该 Filter **必须显式注册为 ERROR dispatcher**——注意**默认 `FilterRegistrationBean` 不包含 ERROR dispatcher type**：
> `registration.setDispatcherTypes(EnumSet.allOf(DispatcherType.class));`

## Error Handling in a WAR Deployment（p272）

部署到 servlet 容器时，Spring Boot 用 **error page filter** 把带错误状态的请求转发到合适的错误页（因为**servlet 规范没有提供注册错误页的 API**）。

- 该 filter **只能在响应尚未提交时**转发。
- **WebSphere Application Server 8.0 及以后**默认在 servlet 的 service 方法成功完成后**提交响应** → 需设置 **`com.ibm.ws.webcontainer.invokeFlushAfterService=false`** 禁用该行为。

## CORS Support（p273）

CORS（跨源资源共享）是 W3C 规范，比 IFRAME / JSONP 更安全强大。Spring MVC 自 **4.2** 起支持 CORS。

- **控制器方法级 CORS**（`@CrossOrigin`）在 Spring Boot 应用中**无需任何特定配置**。
- **全局 CORS 配置**：注册一个 `WebMvcConfigurer` Bean 并定制 `addCorsMappings(CorsRegistry)`：

```java
@Configuration(proxyBeanMethods = false)
public class MyCorsConfiguration {
    @Bean
    public WebMvcConfigurer corsConfigurer() {
        return new WebMvcConfigurer() {
            @Override
            public void addCorsMappings(CorsRegistry registry) {
                registry.addMapping("/api/**");
            }
        };
    }
}
```

#### 8.1.2 JAX-RS and Jersey（p274）

偏好 JAX-RS 编程模型时，可用 **Jersey** 或 **Apache CXF** 替代 Spring MVC。

- **CXF**：需把它的 Servlet 或 Filter 注册为上下文中的 `@Bean`。
- **Jersey**：有原生 Spring 支持，Spring Boot 为它提供自动配置 + starter。

上手：加 `spring-boot-starter-jersey`，然后需要一个 **`ResourceConfig`** 类型的 `@Bean` 注册所有端点：

```java
@Component
public class MyJerseyConfig extends ResourceConfig {
    public MyJerseyConfig() {
        register(MyEndpoint.class);
    }
}
```

```java
@Component
@Path("/hello")
public class MyEndpoint {
    @GET
    public String message() {
        return "Hello";
    }
}
```

> [!warning] Jersey 扫描可执行归档的能力非常有限
> 它**无法**在完全可执行 jar 中的包、或可执行 war 的 `WEB-INF/classes` 里扫描端点。
> 规避：**不要用 `packages` 方法**，改用 **`register`** 逐个注册端点（如上例）。
> 更高级定制：注册任意数量实现 **`ResourceConfigCustomizer`** 的 Bean。

因为端点是 Spring `@Component`，其生命周期由 Spring 管理：可用 `@Autowired` 注入依赖、`@Value` 注入外部配置。

Jersey 相关配置：

| 项 | 默认值 / 配置 |
|---|---|
| 默认注册形式 | servlet，Bean 名 **`jerseyServletRegistration`**（类型 `ServletRegistrationBean`） |
| 默认映射 | `/*`；可用 `ResourceConfig` 上的 `@ApplicationPath` 改 |
| servlet 初始化 | **默认懒加载**；用 **`spring.jersey.servlet.load-on-startup`** 定制 |
| 换成 filter | **`spring.jersey.type=filter`**（此时要替换/覆盖的 Bean 是 **`jerseyFilterRegistration`**） |
| filter 顺序 | filter 有 `@Order`，可用 **`spring.jersey.filter.order`** 设置 |
| init 参数 | **`spring.jersey.init.*`**（指定 properties map） |

> [!note] 用 Jersey 作 filter 时，**必须有一个 servlet 处理未被 Jersey 拦截的请求**；若没有，可设 **`server.servlet.register-default-servlet=true`** 启用 default servlet。

#### 8.1.3 Embedded Servlet Container Support（p276）

Servlet 应用支持内嵌 **Tomcat、Jetty、Undertow**。默认内嵌服务器在 **8080** 端口监听 HTTP 请求。

##### Servlets, Filters, and Listeners（p276）

*Registering Servlets, Filters, and Listeners as Spring Beans（p276）*

任何是 Spring Bean 的 `Servlet`、`Filter` 或 servlet `*Listener` 实例都会被注册到内嵌容器（想在配置时引用 `application.properties` 的值时特别方便）。

| 规则 | 说明 |
|---|---|
| 只有**单个** Servlet | 映射到 `/` |
| **多个** servlet Bean | **Bean 名**用作路径前缀 |
| Filter | 映射到 `/*` |
| 约定不够灵活 | 用 `ServletRegistrationBean`、`FilterRegistrationBean`、`ServletListenerRegistrationBean` 完全控制 |

Filter 顺序：

- 通常**无需排序**。需要时给 `Filter` 加 `@Order` 或实现 `Ordered`。
- **不能**通过给 bean 方法加 `@Order` 来配置 Filter 顺序。
- 无法改 Filter 类时 → 定义 `FilterRegistrationBean` 并用 `setOrder(int)` 设置。
- **避免**把读取请求体的 filter 配成 `Ordered.HIGHEST_PRECEDENCE`（可能与应用的字符编码配置冲突）。
- **包装请求**的 servlet filter 顺序应 **≤ `OrderedFilter.REQUEST_WRAPPER_FILTER_MAX_ORDER`**。

> [!tip] 查看所有 Filter 的顺序：把 **web** logging group 设为 debug（`logging.level.web=debug`），启动时会记录已注册 filter 的详情、顺序与 URL pattern。
> 注册 Filter Bean 要小心——它们在应用生命周期**很早**就被初始化。若 Filter 需要与其它 Bean 交互，考虑用 **`DelegatingFilterProxyRegistrationBean`**。

##### Servlet Context Initialization（p276）

内嵌 servlet 容器**不会直接执行** `jakarta.servlet.ServletContainerInitializer` 接口，也**不会执行** Spring 的 `org.springframework.web.WebApplicationInitializer` 接口 —— 这是**有意的设计决定**，目的是降低「为 war 设计的第三方库」破坏 Spring Boot 应用的风险。

内嵌 servlet 容器**不直接执行** `jakarta.servlet.ServletContainerInitializer` 或 Spring 的 `org.springframework.web.WebApplicationInitializer` —— 这是**有意的设计决定**，用来降低「为 war 内部运行设计的第三方库」破坏 Spring Boot 应用的风险。

需要在 Spring Boot 应用中做 servlet context 初始化 → 注册实现 **`org.springframework.boot.web.servlet.ServletContextInitializer`** 的 Bean，其唯一的 `onStartup` 方法提供 `ServletContext` 访问。

*Scanning for Servlets, Filters, and listeners（p277）*

用 **`@ServletComponentScan`** 启用对 `@WebServlet`、`@WebFilter`、`@WebListener` 标注类的自动注册。

> [!note] `@ServletComponentScan` 在**独立容器中无效**——那里用的是容器内置的发现机制。

##### The ServletWebServerApplicationContext（p277）

Spring Boot 为内嵌 servlet 容器使用特殊类型的 `ApplicationContext`：**`ServletWebServerApplicationContext`**，它通过**搜索单个 `ServletWebServerFactory` Bean** 来自举。通常自动配置的是 `TomcatServletWebServerFactory` / `JettyServletWebServerFactory` / `UndertowServletWebServerFactory`。

> [!warning] `ServletContext` 的时序问题
> 内嵌容器下，`ServletContext` 是**服务器启动时**设置的，发生在 **application context 初始化期间**。
> 因此 `ApplicationContext` 中的 Bean **不能可靠地用 `ServletContext` 初始化**。两种绕法：
> ① 注入 `ApplicationContext` 作依赖，只在**需要时**访问 `ServletContext`；
> ② 用服务器启动后的回调——监听 **`ApplicationStartedEvent`**：

```java
public class MyDemoBean implements ApplicationListener<ApplicationStartedEvent> {
    private ServletContext servletContext;
    @Override
    public void onApplicationEvent(ApplicationStartedEvent event) {
        ApplicationContext applicationContext = event.getApplicationContext();
        this.servletContext = ((WebApplicationContext) applicationContext).getServletContext();
    }
}
```

##### Customizing Embedded Servlet Containers（p278）

常见 servlet 容器设置可通过 Spring `Environment` 属性配置（通常在 `application.properties` / `.yaml`）：

| 类别 | 属性示例 |
|---|---|
| 网络 | `server.port`（监听端口）、`server.address`（绑定的接口地址） |
| 会话 | `server.servlet.session.persistent`（是否持久）、`server.servlet.session.timeout`（超时）、`server.servlet.session.store-dir`（会话数据位置）、`server.servlet.session.cookie.*` |
| 错误管理 | `server.error.path`（错误页位置）等 |
| SSL | `server.ssl.*` |
| HTTP 压缩 | `server.compression.*` |

Spring Boot 尽量暴露通用设置，但并非总能做到 → 专用命名空间提供**服务器专属**定制（**`server.tomcat`**、**`server.undertow`**，例如 access log）。完整列表见 `ServerProperties` 类。

*SameSite Cookies（p278）*

`SameSite` cookie 属性控制 cookie 在跨站请求中是否/如何被提交。

- 改**会话 cookie** 的 SameSite：**`server.servlet.session.cookie.same-site`**（自动配置的 Tomcat / Jetty / Undertow 均支持；也用于配置 Spring Session servlet based `SessionRepository` Bean）。

```properties
server.servlet.session.cookie.same-site=none
```

- 改**其它 cookie**：用 **`CookieSameSiteSupplier`**（接收 `Cookie`，返回 `SameSite` 值或 `null`），有便利的工厂与过滤方法：

```java
@Configuration(proxyBeanMethods = false)
public class MySameSiteConfiguration {
    @Bean
    public CookieSameSiteSupplier applicationCookieSameSiteSupplier() {
        return CookieSameSiteSupplier.ofLax().whenHasNameMatching("myapp.*");
    }
}
```

*Programmatic Customization（p280）*

编程式配置 → 注册实现 **`WebServerFactoryCustomizer`** 接口的 Spring Bean，它提供对 `ConfigurableServletWebServerFactory` 的访问：

```java
@Component
public class MyWebServerFactoryCustomizer implements WebServerFactoryCustomizer<ConfigurableServletWebServerFactory> {
    @Override
    public void customize(ConfigurableServletWebServerFactory server) {
        server.setPort(9000);
    }
}
```

专用变体 `TomcatServletWebServerFactory` / `JettyServletWebServerFactory` / `UndertowServletWebServerFactory` 提供各自的额外 setter：

```java
@Component
public class MyTomcatWebServerFactoryCustomizer implements WebServerFactoryCustomizer<TomcatServletWebServerFactory> {
    @Override
    public void customize(TomcatServletWebServerFactory server) {
        server.addConnectorCustomizers((connector) -> connector.setAsyncTimeout(Duration.ofSeconds(20).toMillis()));
    }
}
```

*Customizing ConfigurableServletWebServerFactory Directly（p282）*

需要继承 `ServletWebServerFactory` 的高级用例 → 自己暴露一个该类型的 Bean（提供大量 setter 与若干 protected 方法 "hooks"）。

> [!warning] 自动配置的 customizer **仍然会应用到你的自定义 factory**，慎用。

##### JSP Limitations（p282）

使用内嵌 servlet 容器（且打包为可执行归档）时 JSP 支持有限制：

| 容器 | 限制 |
|---|---|
| Jetty / Tomcat | 用 **war 打包**可以工作（可执行 war 可用 `java -jar` 启动，也可部署到任意标准容器）；**可执行 jar 不支持 JSP** |
| Undertow | **不支持 JSP** |
| 全部 | 自定义 **`error.jsp` 不会覆盖**默认错误视图——应改用自定义错误页 |

### 8.2 Reactive Web Applications（p282）

Spring Boot 通过为 Spring WebFlux 提供自动配置来简化响应式 web 应用开发。

#### 8.2.1 The “Spring WebFlux Framework”（p283）

Spring WebFlux 是 Spring Framework 5.0 引入的响应式 web 框架：**不需要 servlet API**、完全异步非阻塞、通过 **Reactor** 项目实现 **Reactive Streams** 规范。两种风格：函数式与基于注解。

```java
@RestController
@RequestMapping("/users")
public class MyRestController {
    @GetMapping("/{userId}")
    public Mono<User> getUser(@PathVariable Long userId) {
        return this.userRepository.findById(userId);
    }
    @GetMapping("/{userId}/customers")
    public Flux<Customer> getUserCustomers(@PathVariable Long userId) {
        return this.userRepository.findById(userId).flatMapMany(this.customerRepository::findByUser);
    }
    @DeleteMapping("/{userId}")
    public Mono<Void> deleteUser(@PathVariable Long userId) {
        return this.userRepository.deleteById(userId);
    }
}
```

**“WebFlux.fn”**（函数式变体）把路由配置与请求处理分离：

```java
@Configuration(proxyBeanMethods = false)
public class MyRoutingConfiguration {
    private static final RequestPredicate ACCEPT_JSON = accept(MediaType.APPLICATION_JSON);
    @Bean
    public RouterFunction<ServerResponse> monoRouterFunction(MyUserHandler userHandler) {
        return route()
                .GET("/{user}", ACCEPT_JSON, userHandler::getUser)
                .GET("/{user}/customers", ACCEPT_JSON, userHandler::getUserCustomers)
                .DELETE("/{user}", ACCEPT_JSON, userHandler::deleteUser)
                .build();
    }
}
```

> [!tip] 可以定义**任意多个** `RouterFunction` Bean 来模块化路由定义，需要优先级时可给 Bean 排序。

上手：加 **`spring-boot-starter-webflux`** 模块。

> [!warning] 同时加 `spring-boot-starter-web` 与 `spring-boot-starter-webflux`
> Spring Boot 会**自动配置 Spring MVC，而不是 WebFlux**。
> 这个行为是刻意的：许多 Spring 开发者为了用响应式 `WebClient` 而把 webflux 加到 Spring MVC 应用中。
> 强制选择：`SpringApplication.setWebApplicationType(WebApplicationType.REACTIVE)`。

##### Spring WebFlux Auto-configuration（p289）

自动配置在 Spring 默认值之上增加：

- 为 `HttpMessageReader` 与 `HttpMessageWriter` 实例配置 codecs
- 静态资源支持，含 WebJars

定制：

| 目标 | 做法 |
|---|---|
| 保留 Boot WebFlux 特性并追加配置 | 加自己的 `@Configuration` 类实现 **`WebFluxConfigurer`**，但**不要**加 `@EnableWebFlux` |
| 完全接管 | 自己的 `@Configuration` 加 **`@EnableWebFlux`** |

##### HTTP Codecs with HttpMessageReaders and HttpMessageWriters（p289）

Spring WebFlux 用 `HttpMessageReader` / `HttpMessageWriter` 接口转换 HTTP 请求与响应，由 **`CodecConfigurer`** 依据 classpath 上的库配置合理默认值。

- Spring Boot 提供 **`spring.codec.*`** 专用配置属性，并通过 **`CodecCustomizer`** 实例做进一步定制（例如 `spring.jackson.*` 配置 key 会应用到 Jackson codec）。

```java
@Configuration(proxyBeanMethods = false)
public class MyCodecsConfiguration {
    @Bean
    public CodecCustomizer myCodecCustomizer() {
        return (configurer) -> {
            configurer.registerDefaults(false);
            configurer.customCodecs().register(new ServerSentEventHttpMessageReader());
            // ...
        };
    }
}
```

也可复用 Boot 的自定义 JSON serializer / deserializer。

##### Static Content（p290）

默认从 classpath 下 `/static`（或 `/public` / `/resources` / `/META-INF/resources`）提供，使用 Spring WebFlux 的 **`ResourceWebHandler`**（可用自己的 `WebFluxConfigurer` 覆盖 `addResourceHandlers`）。

- 默认映射 `/**` → 用 **`spring.webflux.static-path-pattern`** 调整（如 `/resources/**`）。
- 位置用 **`spring.web.resources.static-locations`** 定制（替换默认值）；**默认欢迎页检测会切换到你的自定义位置**（启动时任一位置有 `index.html` 即为主页）。
- Webjars：`/webjars/**` 默认从 Webjars 格式 jar 提供，路径用 **`spring.webflux.webjars-path-pattern`** 定制。

> [!note] Spring WebFlux 应用**不严格依赖 servlet API**，所以**不能部署为 war 文件**，也**不使用 `src/main/webapp` 目录**。

##### Welcome Page（p291）

同 MVC：先找 `index.html`，再找 index 模板，任一找到即作欢迎页。

##### Template Engines（p291）

Spring WebFlux 支持的模板技术：**Thymeleaf、FreeMarker、Mustache**；Spring Boot 为这三者提供自动配置。默认从 `src/main/resources/templates` 自动拾取。

##### Error Handling（p292）

Spring Boot 提供 **`WebExceptionHandler`** 处理所有错误，其在处理顺序中的位置**紧邻 WebFlux 提供的 handlers 之前**（后者被视为最后）。

| 客户端 | 响应 |
|---|---|
| machine clients | JSON：错误详情 + HTTP 状态 + 异常消息 |
| browser clients | **"whitelabel"** 错误 handler，HTML 渲染同样数据（也可提供自己的 HTML 模板） |

定制路径：

1. 先用 **RFC 7807 Problem Details** 支持（设置 **`spring.webflux.problemdetails.enabled=true`**，产出 `application/problem+json`）。
2. 沿用既有机制替换/扩充错误内容 → 加 **`ErrorAttributes`** 类型的 Bean。
3. 改错误处理行为 → 实现 **`ErrorWebExceptionHandler`** 并注册该类型的 Bean 定义。因其相当底层，Spring Boot 还提供 **`AbstractErrorWebExceptionHandler`** 便于以 WebFlux 函数式方式处理：

```java
@Component
public class MyErrorWebExceptionHandler extends AbstractErrorWebExceptionHandler {
    public MyErrorWebExceptionHandler(ErrorAttributes errorAttributes, Resources resources,
            ApplicationContext applicationContext) {
        super(errorAttributes, resources, applicationContext);
    }
    @Override
    protected RouterFunction<ServerResponse> getRoutingFunction(ErrorAttributes errorAttributes) {
        return RouterFunctions.route(this::acceptsXml, this::handleErrorAsXml);
    }
    private boolean acceptsXml(ServerRequest request) {
        return request.headers().accept().contains(MediaType.APPLICATION_XML);
    }
    public Mono<ServerResponse> handleErrorAsXml(ServerRequest request) {
        BodyBuilder builder = ServerResponse.status(HttpStatus.INTERNAL_SERVER_ERROR);
        // ... additional builder calls
        return builder.build();
    }
}
```

更完整的图景：也可**直接继承 `DefaultErrorWebExceptionHandler`** 并覆盖特定方法。

> [!warning] 控制器/handler function 层处理的错误不计入 metrics
> 解决：把已处理的异常设为 request attribute：

```java
@Controller
public class MyExceptionHandlingController {
    @GetMapping("/profile")
    public Rendering userProfile() {
        throw new IllegalStateException();
    }
    @ExceptionHandler(IllegalStateException.class)
    public Rendering handleIllegalState(ServerWebExchange exchange, IllegalStateException exc) {
        exchange.getAttributes().putIfAbsent(ErrorAttributes.ERROR_ATTRIBUTE, exc);
        return Rendering.view("errorView").modelAttribute("message", exc.getMessage()).build();
    }
}
```

##### Custom Error Pages（p296）

同 MVC：在 `/error` 目录加文件，静态 HTML（放在任一静态资源目录下）或用模板构建，文件名为精确状态码或系列掩码。

```
src/
 +- main/
     +- java/
     |   + <source code>
     +- resources/
         +- public/
             +- error/
             |   +- 404.html
             +- <other public assets>
```

5xx 用 Mustache 模板：

```
src/
 +- main/
     +- resources/
         +- templates/
             +- error/
             |   +- 5xx.mustache
             +- <other templates>
```

##### Web Filters（p297）

Spring WebFlux 提供 `WebFilter` 接口用于过滤 HTTP request-response 交换。**应用上下文中的 `WebFilter` Bean 会自动用于过滤每个 exchange**。顺序重要时可实现 `Ordered` 或用 `@Order`。

Spring Boot 自动配置 web filter 时使用的顺序：

| Web Filter | Order |
|---|---|
| `ServerHttpObservationFilter`（Micrometer Observability） | `Ordered.HIGHEST_PRECEDENCE + 1` |
| `WebFilterChainProxy`（Spring Security） | **-100** |
| `HttpExchangesWebFilter` | `Ordered.LOWEST_PRECEDENCE - 10` |

#### 8.2.2 Embedded Reactive Server Support（p297）

内嵌响应式 web 服务器支持：**Reactor Netty、Tomcat、Jetty、Undertow**。默认在 **8080** 端口监听。

#### 8.2.3 Reactive Server Resources Configuration（p297）

自动配置 Reactor Netty 或 Jetty 服务器时，Spring Boot 会创建专用 Bean 提供 HTTP 资源：**`ReactorResourceFactory`** 或 **`JettyResourceFactory`**。

默认这些资源也会**与 Reactor Netty / Jetty 客户端共享**以获得最佳性能，前提是：

1. **服务器与客户端使用相同技术**
2. 客户端实例是用 **Spring Boot 自动配置的 `WebClient.Builder` Bean** 构建的

提供自定义的 `ReactorResourceFactory` / `JettyResourceFactory` Bean 可覆盖资源配置（**同时作用于客户端与服务器**）。

### 8.3 Graceful Shutdown（p298）

**全部四个内嵌 web 服务器**（Jetty、Reactor Netty、Tomcat、Undertow）以及**响应式与 servlet-based** 应用都支持优雅停机。

机制：作为**关闭 application context** 的一部分执行，发生在**停止 `SmartLifecycle` Bean 的最早阶段**。该停止处理使用一个 **timeout** 提供宽限期——期间**已有请求允许完成，但不允许新请求**。

| 服务器 | 拒绝新请求的方式 |
|---|---|
| Jetty / Reactor Netty / Tomcat | 在**网络层**停止接受请求 |
| Undertow | **接受**请求，但立即以 **503 Service Unavailable** 响应 |

```properties
server.shutdown=graceful
spring.lifecycle.timeout-per-shutdown-phase=20s
```

```yaml
server:
  shutdown: "graceful"
spring:
  lifecycle:
    timeout-per-shutdown-phase: "20s"
```

> [!warning] 两个注意点
> - Tomcat 的优雅停机**要求 Tomcat 9.0.33 或更高**。
> - 在 IDE 中使用优雅停机**可能不正常**（IDE 可能不发送正确的 **SIGTERM** 信号）。

### 8.4 Spring Security（p299）

Spring Security 在 classpath 上时，**web 应用默认被保护**。Spring Boot 依赖 Spring Security 的 **content-negotiation 策略**决定用 `httpBasic` 还是 `formLogin`。方法级安全可加 `@EnableGlobalMethodSecurity`。

默认 `UserDetailsService` 只有**一个用户**：用户名 **`user`**，密码**随机**，启动时以 **WARN** 级别打印：

```
Using generated security password: 78fa095d-3f4c-48b1-ad50-e24c31d5cf35
This generated password is for development use only. Your security configuration must
be updated before running your application in production.
```

> [!warning] 若你微调了日志配置，确保 `org.springframework.boot.autoconfigure.security` 类别被设为 **WARN**，否则默认密码不会打印。
> 修改用户名/密码：`spring.security.user.name` 与 `spring.security.user.password`。

web 应用中默认获得的特性：

| 特性 | 说明 |
|---|---|
| `UserDetailsService`（WebFlux 应用为 `ReactiveUserDetailsService`）Bean | 内存存储、单用户、生成密码（属性见 `SecurityProperties.User`） |
| Form-based login 或 HTTP Basic security | 取决于请求的 `Accept` 头，作用于**整个应用**（actuator 在 classpath 上时**含 actuator 端点**） |
| `DefaultAuthenticationEventPublisher` | 发布认证事件（可提供自己的 `AuthenticationEventPublisher` Bean 替换） |

#### 8.4.1 MVC Security（p299）

默认安全配置由 **`SecurityAutoConfiguration`**（导入 `SpringBootWebSecurityConfiguration` 做 web 安全）与 **`UserDetailsServiceAutoConfiguration`**（配置认证，非 web 应用也相关）实现。

| 目标 | 做法 |
|---|---|
| 彻底关闭默认 web 应用安全配置 / 组合多个 Spring Security 组件（如 OAuth2 Client + Resource Server） | 加 **`SecurityFilterChain`** 类型的 Bean（**不会**关闭 `UserDetailsService` 配置或 Actuator 的安全） |
| 同时关闭 `UserDetailsService` 配置 | 加 `UserDetailsService`、`AuthenticationProvider` 或 `AuthenticationManager` 类型的 Bean |

覆盖访问规则 → 加自定义 `SecurityFilterChain` Bean。Spring Boot 提供便利方法覆盖 **actuator 端点**与**静态资源**的访问规则：

- **`EndpointRequest`**：基于 `management.endpoints.web.base-path` 属性创建 `RequestMatcher`
- **`PathRequest`**：为常用位置的静态资源创建 `RequestMatcher`

#### 8.4.2 WebFlux Security（p300）

加 `spring-boot-starter-security` 依赖即可保护 WebFlux 应用。默认配置由 **`ReactiveSecurityAutoConfiguration`**（导入 `WebFluxSecurityConfiguration`）与 `UserDetailsServiceAutoConfiguration` 实现。

| 目标 | 做法 |
|---|---|
| 彻底关闭默认 web 安全配置 | 加 **`WebFilterChainProxy`** 类型的 Bean（**不会**关闭 `UserDetailsService` 配置或 Actuator 安全） |
| 同时关闭 `UserDetailsService` 配置 | 加 `ReactiveUserDetailsService` 或 `ReactiveAuthenticationManager` 类型的 Bean |
| 配置访问规则与多组件（OAuth2 Client / Resource Server） | 加自定义 **`SecurityWebFilterChain`** Bean |

`EndpointRequest` 用于创建基于 `management.endpoints.web.base-path` 的 `ServerWebExchangeMatcher`；`PathRequest` 用于为常用位置资源创建 matcher。

```java
@Configuration(proxyBeanMethods = false)
public class MyWebFluxSecurityConfiguration {
    @Bean
    public SecurityWebFilterChain springSecurityFilterChain(ServerHttpSecurity http) {
        http.authorizeExchange((exchange) -> {
            exchange.matchers(PathRequest.toStaticResources().atCommonLocations()).permitAll();
            exchange.pathMatchers("/foo", "/bar").authenticated();
        });
        http.formLogin(withDefaults());
        return http.build();
    }
}
```

#### 8.4.3 OAuth2（p302）

##### Client（p302）

classpath 上有 `spring-security-oauth2-client` 时可利用自动配置设置 OAuth2/OpenID Connect 客户端，使用 `OAuth2ClientProperties` 下的属性，**servlet 与 reactive 应用通用**。

可在 `spring.security.oauth2.client` 前缀下注册多个 client 与 provider（示例 key：`registration.my-client-1.client-id`、`client-secret`、`client-name`、`provider`、`scope`、`redirect-uri`、`client-authentication-method=basic`、`authorization-grant-type=authorization_code`；provider 侧：`authorization-uri`、`token-uri`、`user-info-uri`、`user-info-authentication-method=header`、`jwk-set-uri`、`user-name-attribute`）。

支持 **OpenID Connect discovery** 的 provider 可简化为只配 `issuer-uri`：

```properties
spring.security.oauth2.client.provider.oidc-provider.issuer-uri=https://dev-123456.oktapreview.com/oauth2/default/
```

则会对 `https://example.com/.well-known/openid-configuration` 发起 OpenID Provider Configuration Request。

- 默认 Spring Security 的 `OAuth2LoginAuthenticationFilter` **只处理匹配 `/login/oauth2/code/*` 的 URL**；想改 `redirect-uri` 模式需自己配置：

```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    http.authorizeHttpRequests((requests) -> requests.anyRequest().authenticated());
    http.oauth2Login((login) -> login.redirectionEndpoint().baseUri("custom-callback"));
    return http.build();
}
```

> [!tip] Spring Boot 自动配置 **`InMemoryOAuth2AuthorizedClientService`** 用于管理 client registrations。
> 它**能力有限，官方建议只用于开发环境**；生产环境考虑 **`JdbcOAuth2AuthorizedClientService`** 或自己的 `OAuth2AuthorizedClientService` 实现。

##### OAuth2 Client Registration for Common Providers（p307）

为常见 OAuth2 / OpenID provider 提供默认值：**`google`、`github`、`facebook`、`okta`**。

- 不需要定制时把 `provider` 属性设为其中一个即可推断默认值；
- 且**若 client registration 的 key 与默认支持的 provider 匹配，Spring Boot 也会推断**。

下面两种配置都使用 Google provider：

```properties
spring.security.oauth2.client.registration.my-client.client-id=abcd
spring.security.oauth2.client.registration.my-client.client-secret=password
spring.security.oauth2.client.registration.my-client.provider=google

spring.security.oauth2.client.registration.google.client-id=abcd
spring.security.oauth2.client.registration.google.client-secret=password
```

##### Resource Server（p307）

classpath 上有 `spring-security-oauth2-resource-server` 时可搭建 OAuth2 Resource Server。

| 场景 | 配置 |
|---|---|
| JWT + JWK Set URI | `spring.security.oauth2.resourceserver.jwt.jwk-set-uri=https://example.com/oauth2/default/v1/keys` |
| JWT + OIDC Issuer URI | `spring.security.oauth2.resourceserver.jwt.issuer-uri=https://dev-123456.oktapreview.com/oauth2/default/` |
| 授权服务器不支持 JWK Set URI | `spring.security.oauth2.resourceserver.jwt.public-key-location`（指向 **PEM 编码 x509 格式**的公钥文件） |
| opaque token（introspection） | `spring.security.oauth2.resourceserver.opaquetoken.introspection-uri` / `client-id` / `client-secret` |

也可自己定义 **`JwtDecoder`**（servlet）或 **`ReactiveJwtDecoder`**（reactive）Bean；opaque token 对应 `OpaqueTokenIntrospector` / `ReactiveOpaqueTokenIntrospector`。以上属性**对 servlet 与 reactive 都适用**。

##### Authorization Server（p308）

> [!note] 目前 **Spring Security 不提供**实现 OAuth 2.0 Authorization Server 的支持
> 该功能由 **Spring Security OAuth** 项目提供（最终会被 Spring Security 完全取代）。
> 在此之前可用 **`spring-security-oauth2-autoconfigure`** 模块便捷搭建 OAuth 2.0 授权服务器。

#### 8.4.4 SAML 2.0（p308）

##### Relying Party（p309）

classpath 上有 `spring-security-saml2-service-provider` 时可利用自动配置搭建 SAML 2.0 Relying Party，使用 `Saml2RelyingPartyProperties` 下的属性。

一个 relying party registration 表示 **Identity Provider (IDP)** 与 **Service Provider (SP)** 之间的**成对配置**，可在 **`spring.security.saml2.relyingparty`** 前缀下注册多个：

```properties
spring.security.saml2.relyingparty.registration.my-relying-party1.signing.credentials[0].private-key-location=path-to-private-key
spring.security.saml2.relyingparty.registration.my-relying-party1.signing.credentials[0].certificate-location=path-to-certificate
spring.security.saml2.relyingparty.registration.my-relying-party1.decryption.credentials[0].private-key-location=path-to-private-key
spring.security.saml2.relyingparty.registration.my-relying-party1.singlelogout.url=https://myapp/logout/saml2/slo
spring.security.saml2.relyingparty.registration.my-relying-party1.singlelogout.response-url=https://remoteidp2.slo.url
spring.security.saml2.relyingparty.registration.my-relying-party1.singlelogout.binding=POST
spring.security.saml2.relyingparty.registration.my-relying-party1.assertingparty.verification.credentials[0].certificate-location=path-to-verification-cert
spring.security.saml2.relyingparty.registration.my-relying-party1.assertingparty.entity-id=remote-idp-entity-id1
spring.security.saml2.relyingparty.registration.my-relying-party1.assertingparty.sso-url=https://remoteidp1.sso.url
```

- **SAML2 logout 默认只处理匹配 `/logout/saml2/slo` 的 URL**（`Saml2LogoutRequestFilter` / `Saml2LogoutResponseFilter`）。要定制 `url` / `response-url` 模式需自己配置：

```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    http.authorizeHttpRequests().anyRequest().authenticated();
    http.saml2Login();
    http.saml2Logout((saml2) -> saml2.logoutRequest((request) -> request.logoutUrl("/SLOService.saml2"))
            .logoutResponse((response) -> response.logoutUrl("/SLOService.saml2")));
    return http.build();
}
```

### 8.5 Spring Session（p312）

Spring Boot 为多种数据存储提供 Spring Session 自动配置。

| 应用类型 | 可自动配置的 store | 优先级顺序 |
|---|---|---|
| **Servlet** | Redis、JDBC、Hazelcast、MongoDB | 1 Redis → 2 JDBC → 3 Hazelcast → 4 MongoDB → 5 都没有则**不配置 `SessionRepository`** |
| **Reactive** | Redis、MongoDB | 1 Redis → 2 MongoDB → 3 都没有则**不配置 `ReactiveSessionRepository`** |

- servlet 自动配置**取代了 `@Enable*HttpSession` 的需要**；reactive 取代 `@Enable*WebSession`。
- 只有**单个** Spring Session 模块在 classpath 上时会**自动使用**该实现。
- Spring Boot for Apache Geode 额外提供把 **Apache Geode** 作为 session store 的自动配置。
- 各 store 有专属设置，例如 JDBC store 的表名：**`spring.session.jdbc.table-name=SESSIONS`**。
- 会话超时：**`spring.session.timeout`**；servlet web 应用中若未设置，自动配置**回退到 `server.servlet.session.timeout`** 的值。
- 想接管配置：用 `@Enable*HttpSession`（servlet）或 `@Enable*WebSession`（reactive）——**自动配置会让位**，之后用注解属性而非前述配置属性。

### 8.6 Spring for GraphQL（p313）

构建 GraphQL 应用可利用 Spring Boot 对 Spring for GraphQL 的自动配置（基于 **GraphQL Java**）。至少需要 `spring-boot-starter-graphql`；因为 **GraphQL 是 transport-agnostic**，还需额外 starter 才能通过 web 暴露 API：

| Starter | Transport | Implementation |
|---|---|---|
| `spring-boot-starter-web` | HTTP | Spring MVC |
| `spring-boot-starter-websocket` | WebSocket | WebSocket for Servlet apps |
| `spring-boot-starter-webflux` | HTTP, WebSocket | Spring WebFlux |
| `spring-boot-starter-rsocket` | TCP, WebSocket | Spring WebFlux on Reactor Netty |

#### 8.6.1 GraphQL Schema（p314）

Spring GraphQL 应用**启动时需要一个已定义的 schema**。默认可把 `.graphqls` 或 `.gqls` schema 文件写在 **`src/main/resources/graphql/**`**，Spring Boot 自动拾取。

- 位置用 **`spring.graphql.schema.locations`** 定制；扩展名用 **`spring.graphql.schema.file-extensions`** 定制。
- 想让 Spring Boot 检测**所有应用模块与依赖**中该位置的 schema 文件 → 设为 **`classpath*:graphql/**/`**（注意 `classpath*:` 前缀）。

示例 schema（定义了两个 type 与两个 query）：

```graphql
type Query {
    greeting(name: String! = "Spring"): String!
    project(slug: ID!): Project
}
""" A Project in the Spring portfolio """
type Project {
    """ Unique string id used in URLs """
    slug: ID!
    """ Project name """
    name: String!
    """ URL of the git repository """
    repositoryUrl: String!
    """ Current support status """
    status: ProjectStatus!
}
enum ProjectStatus {
    ACTIVE
    COMMUNITY
    INCUBATING
    ATTIC
    EOL
}
```

> [!note] 默认**允许 field introspection**（GraphiQL 等工具需要）。不想暴露 schema 信息 → 设 **`spring.graphql.schema.introspection.enabled=false`**。

#### 8.6.2 GraphQL RuntimeWiring（p315）

GraphQL Java 的 `RuntimeWiring.Builder` 可注册自定义 scalar 类型、指令、type resolver、`DataFetcher` 等。在 Spring config 里声明 **`RuntimeWiringConfigurer`** Bean 即可访问 `RuntimeWiring.Builder`，Spring Boot 会检测并加入 `GraphQlSource` builder。

实际应用中**通常不直接实现 `DataFetcher`**，而是创建**带注解的 controller**：Spring Boot 自动检测带注解 handler 方法的 `@Controller` 类并注册为 `DataFetcher`。

```java
@Controller
public class GreetingController {
    @QueryMapping
    public String greeting(@Argument String name) {
        return "Hello, " + name + "!";
    }
}
```

#### 8.6.3 Querydsl and QueryByExample Repositories Support（p316）

Spring Data 同时支持 Querydsl 与 QueryByExample repositories，Spring GraphQL 可把它们配置为 `DataFetcher`。

被 Spring Boot 检测并作为**匹配顶层 query 的 DataFetcher 候选**的条件：Spring Data repository 标注 **`@GraphQlRepository`** 且继承以下之一：

- `QuerydslPredicateExecutor`
- `ReactiveQuerydslPredicateExecutor`
- `QueryByExampleExecutor`
- `ReactiveQueryByExampleExecutor`

#### 8.6.4 Transports（p317）

##### HTTP and WebSocket（p317）

- GraphQL HTTP 端点默认在 **HTTP POST `/graphql`**，路径用 **`spring.graphql.path`** 定制。
- HTTP 端点（MVC 与 WebFlux 都是）由一个 **`@Order` 为 0 的 `RouterFunction` Bean** 提供；若你自己定义 `RouterFunction` Bean，**需要加恰当的 `@Order`** 保证排序正确。
- **GraphQL WebSocket 端点默认关闭**。启用条件：
  - Servlet 应用：加 **`spring-boot-starter-websocket`**
  - WebFlux 应用：**无需**额外依赖
  - 两者都还需设置 **`spring.graphql.websocket.path`**

Spring GraphQL 提供 **Web Interception 模型**（从 HTTP 请求头取信息放进 GraphQL context，或反向写回响应头）。在 Spring Boot 中声明 **`WebInterceptor`** Bean 即可被注册到 web transport。

CORS 配置在 **`spring.graphql.cors.*`** 命名空间下：

```properties
spring.graphql.cors.allowed-origins=https://example.org
spring.graphql.cors.allowed-methods=GET,POST
spring.graphql.cors.max-age=1800s
```

##### RSocket（p317）

RSocket 也支持作为 transport（基于 WebSocket 或 TCP）。RSocket 服务器配置好后，用 **`spring.graphql.rsocket.mapping`** 把 GraphQL handler 配到某个 route 上（例如配为 `"graphql"`，就可以用 `RSocketGraphQlClient` 以该 route 发请求）。

Spring Boot 自动配置一个 **`RSocketGraphQlClient.Builder<?>`** Bean 可注入：

```java
@Component
public class RSocketGraphQlClientExample {
    private final RSocketGraphQlClient graphQlClient;
    public RSocketGraphQlClientExample(RSocketGraphQlClient.Builder<?> builder) {
        this.graphQlClient = builder.tcp("example.spring.io", 8181).route("graphql").build();
    }
}
// 发请求：
Mono<Book> book = this.graphQlClient.document("{ bookById(id: \"book-1\"){ id name pageCount author } }")
        .retrieve("bookById").toEntity(Book.class);
```

#### 8.6.5 Exception Handling（p319）

Spring GraphQL 允许注册一个或多个 **`DataFetcherExceptionResolver`** 组件，**按顺序调用**。异常必须被解析为 `graphql.GraphQLError` 对象列表。Spring Boot 会**自动检测** `DataFetcherExceptionResolver` Bean 并注册到 `GraphQlSource.Builder`。

#### 8.6.6 GraphiQL and Schema printer（p319）

| 设施 | 默认 | 开关 |
|---|---|---|
| GraphiQL 页面（默认暴露在 **`/graphiql`**） | **默认禁用** | **`spring.graphql.graphiql.enabled`** |
| GraphQL schema 文本格式（暴露在 **`/graphql/schema`**） | 禁用 | **`spring.graphql.schema.printer.enabled`** |

> [!note] 开发期 `spring-boot-devtools` 会**自动暴露**默认的 GraphiQL 页面（很有用）；许多应用上线时会倾向使用自定义构建版本。

### 8.7 Spring HATEOAS（p319）

开发使用 hypermedia 的 RESTful API 时，Spring Boot 为 Spring HATEOAS 提供自动配置：取代 `@EnableHypermediaSupport` 的需要，并注册若干 Bean 便于构建 hypermedia 应用——包括 **`LinkDiscoverers`**（客户端支持）与一个**能把响应正确 marshal 成期望表示形式的 `ObjectMapper`**。

- `ObjectMapper` 通过设置各 **`spring.jackson.*`** 属性来定制，或（若存在）通过 **`Jackson2ObjectMapperBuilder`** Bean 定制。
- 用 `@EnableHypermediaSupport` 可接管配置，但**这会禁用上述 `ObjectMapper` 定制**。

> [!warning] `spring-boot-starter-hateoas` **专用于 Spring MVC，不应与 Spring WebFlux 组合使用**。
> 要在 Spring WebFlux 中用 Spring HATEOAS，应直接依赖 `org.springframework.hateoas:spring-hateoas` + `spring-boot-starter-webflux`。

### 8.8 What to Read Next（p319）

接下来是 Spring Boot 与各种**数据技术、消息系统、其它 IO 能力**的集成，按应用需要选读。

## 9. Data（p320）

> [!abstract] 本章主线
> Spring Boot 集成 SQL 与 NoSQL 两大类数据技术。SQL 侧从 `JdbcTemplate` 到 ORM（Hibernate），再到 Spring Data 的 Repository 抽象；NoSQL 侧覆盖 Redis / MongoDB / Neo4j / Elasticsearch / Cassandra / Couchbase / LDAP / InfluxDB。

### 9.1 SQL Databases（p320）

#### 9.1.1 Configure a DataSource（p320）

Java 的 `javax.sql.DataSource` 接口提供标准的数据库连接使用方式，传统上用 **URL + 凭据**建立连接。

##### Embedded Database Support（p320）

内存内嵌数据库便于开发（不提供持久存储，启动时填充数据、结束时丢弃）。Spring Boot 可自动配置内嵌 **H2、HSQL、Derby**，**无需提供连接 URL**，只需加相应构建依赖。

- 多个内嵌数据库在 classpath 上时 → 用 **`spring.datasource.embedded-database-connection`** 控制用哪个；设为 **`none`** 则禁用内嵌数据库自动配置。

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>org.hsqldb</groupId>
    <artifactId>hsqldb</artifactId>
    <scope>runtime</scope>
</dependency>
```

> [!note] 内嵌数据库要被自动配置，**需要有 `spring-jdbc` 依赖**（上例中由 `spring-boot-starter-data-jpa` 传递引入）。
> 测试里**整个测试套件会复用同一个数据库**（无论用了多少个 application context）；想让每个 context 有独立内嵌库 → **`spring.datasource.generate-unique-name=true`**。
>
> 若你**手动**配了内嵌数据库的连接 URL，务必**禁用数据库的自动关闭**：H2 用 **`DB_CLOSE_ON_EXIT=FALSE`**；HSQLDB 确保**不要**用 `shutdown=true`。这样 Spring Boot 才能控制关闭时机。

##### Connection to a Production Database（p321）

生产数据库连接也可用**池化 `DataSource`** 自动配置。

##### DataSource Configuration（p321）

`DataSource` 配置由 **`spring.datasource.*`** 外部配置属性控制：

```properties
spring.datasource.url=jdbc:mysql://localhost/test
spring.datasource.username=dbuser
spring.datasource.password=dbpass
```

- **至少**要设 `spring.datasource.url`，否则 Spring Boot 会尝试自动配置内嵌数据库。
- 多数数据库的 JDBC driver class 可从 URL **推断**；需显式指定用 **`spring.datasource.driver-class-name`**。
- 要创建池化 `DataSource`，**必须能验证有合法的 Driver 类可用**（设了 `driver-class-name` 则该类必须可加载）。
- 标准选项见 `DataSourceProperties`；实现专属设置用各自前缀：**`spring.datasource.hikari.*`、`spring.datasource.tomcat.*`、`spring.datasource.dbcp2.*`、`spring.datasource.oracleucp.*`**。

```properties
spring.datasource.tomcat.max-wait=10000
spring.datasource.tomcat.max-active=50
spring.datasource.tomcat.test-on-borrow=true
```

上例含义：无可用连接时**等 10000ms** 再抛异常；**最大连接数 50**；**借出前校验连接**。

##### Supported Connection Pools（p322）

选择实现的算法：

1. **HikariCP**（性能与并发最优）—— 可用则**总是选它**
2. 否则 Tomcat pooling `DataSource`
3. 否则 Commons DBCP2
4. 前三者都不可用且 **Oracle UCP** 可用 → 用它

> [!note] 用 `spring-boot-starter-jdbc` 或 `spring-boot-starter-data-jpa` starter 会**自动获得 HikariCP 依赖**。
> 完全绕过该算法：设 **`spring.datasource.type`**。在 **Tomcat 容器中运行**时尤其重要（因为默认提供 `tomcat-jdbc`）。

其它连接池可用 **`DataSourceBuilder`** 手工配置；**定义了自己的 `DataSource` Bean 就不会自动配置**。`DataSourceBuilder` 支持：**HikariCP、Tomcat pooling Datasource、Commons DBCP2、Oracle UCP & OracleDataSource、Spring Framework 的 `SimpleDriverDataSource`、H2 `JdbcDataSource`、PostgreSQL `PGSimpleDataSource`、C3P0**。

##### Connection to a JNDI DataSource（p323）

部署到 Application Server 时可用 **`spring.datasource.jndi-name`** 替代 `url` / `username` / `password`：

```properties
spring.datasource.jndi-name=java:jboss/datasources/customers
```

#### 9.1.2 Using JdbcTemplate（p323）

Spring 的 `JdbcTemplate` 与 `NamedParameterJdbcTemplate` 会被自动配置，可直接 `@Autowire`。

```java
@Component
public class MyBean {
    private final JdbcTemplate jdbcTemplate;
    public MyBean(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }
}
```

用 **`spring.jdbc.template.*`** 定制模板属性，如 `spring.jdbc.template.max-rows=500`。

> [!note] `NamedParameterJdbcTemplate` **复用同一个 `JdbcTemplate` 实例**。
> 若定义了**多于一个** `JdbcTemplate` 且没有 primary 候选者，`NamedParameterJdbcTemplate` **不会被自动配置**。

#### 9.1.3 JPA and Spring Data JPA（p325）

`spring-boot-starter-data-jpa` 提供三个关键依赖：**Hibernate**、**Spring Data JPA**、**Spring ORM**。

##### Entity Classes（p325）

传统 JPA "Entity" 类在 `persistence.xml` 中指定；Spring Boot **不需要该文件**，改用 **"Entity Scanning"**：默认搜索**主配置类**（`@EnableAutoConfiguration` 或 `@SpringBootApplication` 标注的那个）**之下的所有包**，考虑 `@Entity`、`@Embeddable`、`@MappedSuperclass` 标注的类。

```java
@Entity
public class City implements Serializable {
    @Id
    @GeneratedValue
    private Long id;
    @Column(nullable = false)
    private String name;
    @Column(nullable = false)
    private String state;
    protected City() {
        // no-args constructor required by JPA spec
        // this one is protected since it should not be used directly
    }
    public City(String name, String state) { ... }
}
```

> [!tip] 可用 **`@EntityScan`** 注解定制 entity 扫描位置。

##### Spring Data JPA Repositories（p327）

Spring Data JPA repositories 是接口，**JPA 查询由方法名自动创建**（如 `findAllByState(String state)`）；更复杂查询用 Spring Data 的 `@Query` 注解。通常继承 `Repository` 或 `CrudRepository`；自动配置下**从主配置类所在包向下**搜索。

```java
public interface CityRepository extends Repository<City, Long> {
    Page<City> findAll(Pageable pageable);
    City findByNameAndStateAllIgnoringCase(String name, String state);
}
```

三种 bootstrap 模式：**`default`、`deferred`、`lazy`**，用 **`spring.data.jpa.repositories.bootstrap-mode`** 设置。使用 `deferred` / `lazy` 时，自动配置的 `EntityManagerFactoryBuilder` 会用上下文的 `AsyncTaskExecutor`（若有）作为 bootstrap executor；存在多个时用名为 **`applicationTaskExecutor`** 的那个。

> [!warning] 使用 deferred / lazy bootstrap 时
> 必须**推迟**任何对 JPA 基础设施的访问到 **application context bootstrap 阶段之后**。
> 需要 JPA 基础设施的初始化可用 **`SmartInitializingSingleton`**；
> 作为 Spring bean 创建的 JPA 组件（如 converters）用 **`ObjectProvider`** 延迟依赖解析。

##### Spring Data Envers Repositories（p329）

Spring Data Envers 可用时，JPA repositories 被自动配置以支持典型 Envers 查询。使用方式是让 repository 继承 **`RevisionRepository`**：

```java
public interface CountryRepository extends RevisionRepository<Country, Long, Integer>,
        Repository<Country, Long> {
    Page<Country> findAll(Pageable pageable);
}
```

##### Creating and Dropping JPA Databases（p329）

默认**只有使用内嵌数据库**（H2、HSQL、Derby）时 JPA 数据库才会自动创建。可用 `spring.jpa.*` 显式配置：

```properties
spring.jpa.hibernate.ddl-auto=create-drop
```

> [!note] Hibernate 内部属性名是 **`hibernate.hbm2ddl.auto`**；可连同其它 Hibernate 原生属性一起用 **`spring.jpa.properties.*`** 设置（前缀会被剥离后再加入 entity manager）：

```properties
spring.jpa.properties.hibernate[globally_quoted_identifiers]=true
```

- 默认 **DDL 执行（或校验）被推迟到 `ApplicationContext` 启动之后**。
- 也有 `spring.jpa.generate-ddl` flag，但 **Hibernate 自动配置激活时不会被用到**（`ddl-auto` 设置更精细）。

##### Open EntityManager in View（p330）

web 应用中 Spring Boot **默认注册 `OpenEntityManagerInViewInterceptor`** 以应用 "Open EntityManager in View" 模式，允许在 web view 中懒加载。不想要则设 **`spring.jpa.open-in-view=false`**。

#### 9.1.4 Spring Data JDBC（p330）

Spring Data 提供 JDBC repository 支持，会为 `CrudRepository` 上的方法**自动生成 SQL**；更高级查询用 **`@Query`** 注解。

依赖在 classpath 上时 Spring Boot 自动配置（加 `spring-boot-starter-data-jdbc` 即可）。接管配置：加 `@EnableJdbcRepositories` 注解或 `JdbcConfiguration` 子类。

#### 9.1.5 Using H2’s Web Console（p331）

H2 提供基于浏览器的 console，Spring Boot 在以下**三个条件都满足时**自动配置：

1. 你正在开发 **servlet-based web application**
2. **`com.h2database:h2`** 在 classpath 上
3. 你正在使用 **Spring Boot developer tools**

- 不用 devtools 但想用 console → 设 **`spring.h2.console.enabled=true`**。
- 默认路径 **`/h2-console`**，用 **`spring.h2.console.path`** 定制。

> [!warning] H2 console **仅用于开发**，务必确保生产环境 `spring.h2.console.enabled` **不为 `true`**。

##### Changing the H2 Console’s Path（p331）

H2 console 默认位于 **`/h2-console`**；用 **`spring.h2.console.path`** 修改路径。

##### Accessing the H2 Console in a Secured Application（p331）

H2 console 使用 **frames**，且因仅用于开发，**没有实现 CSRF 防护**。使用 Spring Security 时必须配置：

- 对 console 的请求**禁用 CSRF 防护**
- 对 console 的响应设置 **`X-Frame-Options: SAMEORIGIN`**

```java
@Profile("dev")
@Configuration(proxyBeanMethods = false)
public class DevProfileSecurityConfiguration {
    @Bean
    @Order(Ordered.HIGHEST_PRECEDENCE)
    SecurityFilterChain h2ConsoleSecurityFilterChain(HttpSecurity http) throws Exception {
        http.securityMatcher(PathRequest.toH2Console());
        http.authorizeHttpRequests(yourCustomAuthorization());
        http.csrf((csrf) -> csrf.disable());
        http.headers((headers) -> headers.frameOptions().sameOrigin());
        return http.build();
    }
}
```

> [!tip] **`PathRequest.toH2Console()`** 在 console 路径被定制后**仍返回正确的 request matcher**。

#### 9.1.6 Using jOOQ（p333）

jOOQ（Data Geekery 出品）**从数据库生成 Java 代码**，并通过流式 API 构建**类型安全 SQL 查询**。商业版与开源版都可与 Spring Boot 使用。

##### Code Generation（p333）

要用 jOOQ 类型安全查询，需从数据库 schema 生成 Java 类。用 `jooq-codegen-maven` 插件 + `spring-boot-starter-parent` 时**可安全省略插件的 `<version>` 标签**；也可用 Spring Boot 定义的版本变量（如 `h2.version`）声明插件的数据库依赖：

```xml
<plugin>
    <groupId>org.jooq</groupId>
    <artifactId>jooq-codegen-maven</artifactId>
    <executions>...</executions>
    <dependencies>
        <dependency>
            <groupId>com.h2database</groupId>
            <artifactId>h2</artifactId>
            <version>${h2.version}</version>
        </dependency>
    </dependencies>
    <configuration>
        <jdbc>
            <driver>org.h2.Driver</driver>
            <url>jdbc:h2:~/yourdatabase</url>
        </jdbc>
        <generator>...</generator>
    </configuration>
</plugin>
```

##### Using DSLContext（p334）

jOOQ 的流式 API 由 **`org.jooq.DSLContext`** 接口发起；Spring Boot 自动配置一个 `DSLContext` Bean 并连接到应用 `DataSource`，可直接注入（jOOQ 手册习惯把变量命名为 **`create`**）。

```java
@Component
public class MyBean {
    private final DSLContext create;
    public MyBean(DSLContext dslContext) {
        this.create = dslContext;
    }
    public List<GregorianCalendar> authorsBornAfter1980() {
        return this.create.selectFrom(AUTHOR)
                .where(AUTHOR.DATE_OF_BIRTH.greaterThan(new GregorianCalendar(1980, 0, 1)))
                .fetch(AUTHOR.DATE_OF_BIRTH);
    }
}
```

##### jOOQ SQL Dialect（p336）

除非配置了 **`spring.jooq.sql-dialect`** 属性，Spring Boot 会**自行判定** datasource 使用的 SQL dialect；检测不到则用 **`DEFAULT`**。

> [!note] Spring Boot **只能**自动配置**开源版 jOOQ** 支持的 dialect。

##### Customizing jOOQ（p336）

更高级定制 → 定义自己的 **`DefaultConfigurationCustomizer`** Bean，它会在创建 `org.jooq.Configuration` `@Bean` **之前**被调用，**优先于**自动配置所应用的任何设置。想完全接管则自己创建 `org.jooq.Configuration` `@Bean`。

#### 9.1.7 Using R2DBC（p336）

R2DBC 为关系数据库带来响应式编程 API；`io.r2dbc.spi.Connection` 提供非阻塞数据库连接的标准用法，连接由 **`ConnectionFactory`** 提供（类似 JDBC 的 `DataSource`）。

`ConnectionFactory` 配置由 **`spring.r2dbc.*`** 属性控制：

```properties
spring.r2dbc.url=r2dbc:postgresql://localhost/test
spring.r2dbc.username=dbuser
spring.r2dbc.password=dbpass
```

- **不需要**指定 driver class name——Spring Boot 从 **R2DBC 的 Connection Factory discovery** 获取 driver。
- **至少要提供 `url`**；**URL 中指定的信息优先于**单独的 `name`、`username`、`password` 与 pooling 选项。

定制连接（设置不想/不能在中央数据库配置里配的参数）→ **`ConnectionFactoryOptionsBuilderCustomizer`** Bean：

```java
@Bean
public ConnectionFactoryOptionsBuilderCustomizer connectionFactoryPortCustomizer() {
    return (builder) -> builder.option(ConnectionFactoryOptions.PORT, 5432);
}
```

PostgreSQL 连接选项示例：

```java
@Bean
public ConnectionFactoryOptionsBuilderCustomizer postgresCustomizer() {
    Map<String, String> options = new HashMap<>();
    options.put("lock_timeout", "30s");
    options.put("statement_timeout", "60s");
    return (builder) -> builder.option(PostgresqlConnectionFactoryProvider.OPTIONS, options);
}
```

> [!warning] **`ConnectionFactory` Bean 可用时，常规 JDBC `DataSource` 自动配置会让位**。
> 想保留 JDBC `DataSource` 自动配置（并接受在响应式应用里用阻塞 JDBC API 的风险）→ 在 `@Configuration` 类上加 **`@Import(DataSourceAutoConfiguration.class)`**。

##### Embedded Database Support（p338）

类似 JDBC，Spring Boot 可为响应式用法自动配置内嵌数据库，**无需提供连接 URL**，只需加依赖：

```xml
<dependency>
    <groupId>io.r2dbc</groupId>
    <artifactId>r2dbc-h2</artifactId>
    <scope>runtime</scope>
</dependency>
```

测试里想让每个 context 有独立内嵌库 → **`spring.r2dbc.generate-unique-name=true`**。

##### Using DatabaseClient（p340）

`DatabaseClient` Bean 会被自动配置，可直接 `@Autowire`：

```java
@Component
public class MyBean {
    private final DatabaseClient databaseClient;
    public MyBean(DatabaseClient databaseClient) { this.databaseClient = databaseClient; }
    public Flux<Map<String, Object>> someMethod() {
        return this.databaseClient.sql("select * from user").fetch().all();
    }
}
```

##### Spring Data R2DBC Repositories（p340）

查询由**方法名自动创建**（如 `findAllByState(String state)`），复杂查询用 `@Query`。通常继承 `Repository` 或 `CrudRepository`；自动配置下从主配置类所在包向下搜索。

```java
public interface CityRepository extends Repository<City, Long> {
    Mono<City> findByNameAndStateAllIgnoringCase(String name, String state);
}
```

### 9.2 Working with NoSQL Technologies（p341）

Spring Data 提供额外项目用于访问多种 NoSQL 技术：**MongoDB、Neo4J、Elasticsearch、Redis、GemFire/Geode、Cassandra、Couchbase、LDAP**。

Spring Boot 为 **Redis、MongoDB、Neo4j、Elasticsearch、Cassandra、Couchbase、LDAP、InfluxDB** 提供自动配置；Spring Boot for Apache Geode 额外提供 Apache Geode 的自动配置。其它项目需自己配置。

#### 9.2.1 Redis（p342）

Redis 是缓存、消息 broker 与功能丰富的 key-value store。Spring Boot 为 **Lettuce** 与 **Jedis** 客户端库及其上层的 Spring Data Redis 抽象提供基础自动配置。

- **`spring-boot-starter-data-redis`**：默认使用 **Lettuce**，同时支持传统与响应式应用。
- 另有 `spring-boot-starter-data-redis-reactive`。

##### Connecting to Redis（p342）

可注入自动配置的 `RedisConnectionFactory`、`StringRedisTemplate` 或普通 `RedisTemplate` 实例。默认实例尝试连接 **`localhost:6379`**。

```java
@Component
public class MyBean {
    private final StringRedisTemplate template;
    public MyBean(StringRedisTemplate template) { this.template = template; }
    public Boolean someMethod() {
        return this.template.hasKey("spring");
    }
}
```

定制方式：

| 场景 | 手段 |
|---|---|
| Lettuce 高级定制 | 注册任意数量实现 **`LettuceClientConfigurationBuilderCustomizer`** 的 Bean |
| `ClientResources` 定制 | **`ClientResourcesBuilderCustomizer`** |
| 用 Jedis | **`JedisClientConfigurationBuilderCustomizer`** |
| 完全接管 | 注册 `RedisStandaloneConfiguration` / `RedisSentinelConfiguration` / `RedisClusterConfiguration` 类型的 Bean |

> [!note] 若你添加了自己的**任一自动配置类型**的 `@Bean，它会替换默认值**——
> **例外：`RedisTemplate` 的排除基于 Bean 名 `redisTemplate`，而非类型**。
> classpath 上有 `commons-pool2` 时，默认自动配置**池化**连接工厂。

#### 9.2.2 MongoDB（p343）

MongoDB 是使用类 JSON schema 的开源 NoSQL 文档数据库。Spring Boot 提供 `spring-boot-starter-data-mongodb` 与 `spring-boot-starter-data-mongodb-reactive`。

##### Connecting to a MongoDB Database（p343）

- 注入自动配置的 `org.springframework.data.mongodb.MongoDatabaseFactory`；默认连 `mongodb://localhost/test`。
- 若自己定义了 `MongoClient`，会用它来自动配置 `MongoDatabaseFactory`。

```java
@Component
public class MyBean {
    private final MongoDatabaseFactory mongo;
    public MyBean(MongoDatabaseFactory mongo) { this.mongo = mongo; }
    public MongoCollection<Document> someMethod() {
        MongoDatabase db = this.mongo.getMongoDatabase();
        return db.getCollection("users");
    }
}
```

> [!note] 客户端定制链路
> 自动配置的 `MongoClient` 由 `MongoClientSettings` bean 创建。若你自己定义了 `MongoClientSettings`，**原样使用且 `spring.data.mongodb.*` 属性被忽略**；否则自动配置一个并应用属性。两种情况下都可声明若干 `MongoClientSettingsBuilderCustomizer` 顺序回调 `MongoClientSettings.Builder` 做微调。

URI 方式（副本集场景）：

```properties
spring.data.mongodb.uri=mongodb://user:secret@mongoserver1.example.com:27017,mongoserver2.example.com:23456/test
```

离散属性方式（p345）：

```properties
spring.data.mongodb.host=mongoserver1.example.com
spring.data.mongodb.port=27017
spring.data.mongodb.additional-hosts[0]=mongoserver2.example.com:23456
spring.data.mongodb.database=test
spring.data.mongodb.username=user
spring.data.mongodb.password=secret
```

> [!tip] 端口默认值 27017
> 不写 `spring.data.mongodb.port` 即默认 27017；也支持 `host:port` 语法写在 host 里。**改 additional-hosts 条目的端口必须用 `host:port` 形式**。
> 不用 Spring Data MongoDB 时，可直接注入 `MongoClient` bean；完全自建则声明自己的 `MongoDatabaseFactory` / `MongoClient`。
> 使用反应式驱动时 **SSL 需要 Netty**，自动配置会在 Netty 可用且工厂未被定制时自动配好。

##### MongoTemplate（p346）

- 设计上等价于 Spring 的 `JdbcTemplate`，Spring Boot 自动配置 `org.springframework.data.mongodb.core.MongoTemplate` 供注入；`getCollection("users")` 取集合。完整 API 见 `MongoOperations` Javadoc。

##### Spring Data MongoDB Repositories（p347）

- 与 Spring Data JPA 共用同一套基础设施：`City` 换成 MongoDB 数据类（而非 JPA `@Entity`）后，方法名派生查询照旧生效。

```java
public interface CityRepository extends Repository<City, Long> {
    Page<City> findAll(Pageable pageable);
    City findByNameAndStateAllIgnoringCase(String name, String state);
}
```

- 文档扫描位置用 `@EntityScan` 定制。

#### 9.2.3 Neo4j（p348）

- 开源 NoSQL 图数据库，节点 + 一等关系模型；Starter 为 `spring-boot-starter-data-neo4j`。

##### Connecting to a Neo4j Database（p348）

- 注入自动配置的 `org.neo4j.driver.Driver`，默认经 **Bolt 协议**连 `localhost:7687`。

```java
@Component
public class MyBean {
    private final Driver driver;
    public MyBean(Driver driver) { this.driver = driver; }
    public String someMethod(String message) {
        try (Session session = this.driver.session()) {
            return session.executeWrite((transaction) -> transaction
                    .run("CREATE (a:Greeting) SET a.message = $message RETURN a.message + ', from node ' + id(a)",
                            Values.parameters("message", message))
                    .single().get(0).asString());
        }
    }
}
```

```properties
spring.neo4j.uri=bolt://my-server:7687
spring.neo4j.authentication.username=neo4j
spring.neo4j.authentication.password=secret
```

- Driver 由 `ConfigBuilder` 创建；声明 `ConfigBuilderCustomizer` bean 按顺序回调可做细粒度定制。

##### Spring Data Neo4j Repositories（p350）

- 与 JPA 共用基础设施：把 `City` 定义为 `@Node` 而非 `@Entity` 即可；`Neo4jRepository<City, Long>`。
- Starter 启用仓库支持与事务管理；classpath 上有 Project Reactor 时**同时自动配置反应式风格**（`Neo4jTemplate` / `ReactiveNeo4jTemplate`）。
- 定制位置：`@EnableNeo4jRepositories`（仓库）+ `@EntityScan`（实体），标注在 `@Configuration` bean 上。

> [!warning] 反应式场景不会自动配置事务管理器
> 使用反应式风格时 `ReactiveTransactionManager` **不会**自动配置，必须自己定义：

```java
@Configuration(proxyBeanMethods = false)
public class MyNeo4jConfiguration {
    @Bean
    public ReactiveNeo4jTransactionManager reactiveTransactionManager(Driver driver,
            ReactiveDatabaseSelectionProvider databaseNameProvider) {
        return new ReactiveNeo4jTransactionManager(driver, databaseNameProvider);
    }
}
```

#### 9.2.4 Elasticsearch（p353）

- 开源分布式 RESTful 搜索分析引擎；Starter：`spring-boot-starter-data-elasticsearch`。

**支持的客户端（三种）**

| 客户端 | 来源模块 |
| --- | --- |
| 官方 low-level REST client | `org.elasticsearch.client:elasticsearch-rest-client` |
| 官方 Java API client | `co.elastic.clients:elasticsearch-java` |
| ReactiveElasticsearchClient | `org.springframework.data:spring-data-elasticsearch` |

##### Connecting to Elasticsearch Using REST clients（p353）

```properties
spring.elasticsearch.uris=https://search.example.com:9200
spring.elasticsearch.socket-timeout=10s
spring.elasticsearch.username=user
spring.elasticsearch.password=secret
```

默认目标 `localhost:9200`。

###### RestClient（p353）
classpath 有 `elasticsearch-rest-client` 时自动配置并注册 `RestClient` bean；进阶定制注册任意数量 `RestClientBuilderCustomizer`；完全接管则定义 `RestClientBuilder` bean。加了 `elasticsearch-rest-client-sniffer` 时自动配置 `Sniffer` 自动发现集群节点：

```properties
spring.elasticsearch.restclient.sniffer.interval=10m
spring.elasticsearch.restclient.sniffer.delay-after-failure=30s
```

###### ElasticsearchClient（p354）
classpath 有 `co.elastic.clients:elasticsearch-java` 时自动配置 `ElasticsearchClient`；其 transport **依赖上面的 RestClient**，故属性共用；可定义 `TransportOptions` bean 进一步控制。

###### ReactiveElasticsearchClient（p354）
需 Spring Data Elasticsearch + Reactor 在 classpath；同样依赖 RestClient，同样可用 `TransportOptions` 控制。

##### Connecting to Elasticsearch by Using Spring Data（p354）

- 前提：已有 `ElasticsearchClient` bean（自动配置或手工提供），随后可注入 `ElasticsearchTemplate`：`template.exists(id, User.class)`。
- 有 `spring-data-elasticsearch` + Reactor 时还会自动配置 `ReactiveElasticsearchClient` 与 `ReactiveElasticsearchTemplate`。
- 自定义模板 bean 名必须是 `"elasticsearchTemplate"`（反应式为 `"reactiveElasticsearchTemplate"`）。
- 关闭仓库支持：`spring.data.elasticsearch.repositories.enabled=false`。

> [!warning] 原文笔误（p354→p355）
> 正文使用 `org.springframework.data.elasticsearch.client.elc.ElasticsearchTemplate`，但 Kotlin 示例导入的是 `client.erhlc.ElasticsearchRestTemplate`，类名/包路径自相矛盾；且 p356 又改用 `ElasticsearchRestTemplate` 说法。实际 3.0.x 应使用 **`client.elc`** 包（elc = Elasticsearch Java API Client）。

##### Spring Data Elasticsearch Repositories（p355）

- Spring Data 为 Elasticsearch 提供 repository 支持：**与 JPA repository 一样，查询会根据方法名自动构造**。
- 事实上 **Spring Data JPA 与 Spring Data Elasticsearch 共用同一套基础设施**：把前面 JPA 的例子拿过来，只要 `City` 现在是 Elasticsearch 的 `@Document` 类而不是 JPA 的 `@Entity`，工作方式完全一样。

> [!info] 经典与响应式都支持
> Spring Boot 同时支持 classic 与 reactive Elasticsearch repository。

#### 9.2.5 Cassandra（p356）

- 开源分布式数据库；Starter：`spring-boot-starter-data-cassandra`。

##### Connecting to Cassandra（p356）

- 可注入自动配置的 `CassandraTemplate` 或 `CqlSession`。

```properties
spring.cassandra.keyspace-name=mykeyspace
spring.cassandra.contact-points=cassandrahost1:9042,cassandrahost2:9042
spring.cassandra.local-datacenter=datacenter1
```

> [!tip] 端口默认 9042
> 所有 contact point 端口相同时可只写主机名（`cassandrahost1,cassandrahost2`），与上例**完全等价**；要改端口用 `spring.cassandra.port`。

> [!note] 驱动自身配置
> Cassandra 驱动有自己的配置基础设施，会在 classpath 根加载 `application.conf`。**Spring Boot 默认不找该文件**，可通过 `spring.cassandra.config` 加载；`spring.cassandra.*` 与配置文件同时存在时，**`spring.cassandra.*` 优先**。
> 进阶：注册任意数量 `DriverConfigLoaderBuilderCustomizer`；`CqlSession` 用 `CqlSessionBuilderCustomizer` 定制。
> 用 `CqlSessionBuilder` 创建多个 `CqlSession` 时注意 **builder 是可变的**，每个 session 要注入新副本。

```java
@Component
public class MyBean {
    private final CassandraTemplate template;
    public MyBean(CassandraTemplate template) { this.template = template; }
    public long someMethod() { return this.template.count(User.class); }
}
```

- 自定义 `CassandraTemplate` `@Bean` 会替换默认。

##### Spring Data Cassandra Repositories（p358）

- 比 JPA 仓库能力**更有限**，查找方法需要显式标注 `@Query`。

#### 9.2.6 Couchbase（p358）

- 开源分布式多模型文档数据库；Starter：`spring-boot-starter-data-couchbase`、`spring-boot-starter-data-couchbase-reactive`。

##### Connecting to Couchbase（p359）

```properties
spring.couchbase.connection-string=couchbase://192.168.1.123
spring.couchbase.username=user
spring.couchbase.password=secret
```

定制 `ClusterEnvironment`（开启 Bucket 超时 + SSL）：

```properties
spring.couchbase.env.timeouts.connect=3s
spring.couchbase.env.ssl.key-store=/location/of/keystore.jks
spring.couchbase.env.ssl.key-store-password=secret
```

- 更多见 `spring.couchbase.env.*`；更强控制用 `ClusterEnvironmentBuilderCustomizer` bean。

##### Spring Data Couchbase Repositories（p359）

- 注入 `CouchbaseTemplate` 的前提：`Cluster` 可用 **且** 指定了 bucket 名 —— `spring.data.couchbase.bucket-name=my-bucket`（此时 `CouchbaseClientFactory` bean 才存在）。

**可覆盖的自动配置 bean（必须用指定名字）**

| bean 类型 | bean 名 |
| --- | --- |
| `CouchbaseMappingContext` | `couchbaseMappingContext` |
| `CustomConversions` | `couchbaseCustomConversions` |
| `CouchbaseTemplate` | `couchbaseTemplate` |

```java
@Configuration(proxyBeanMethods = false)
public class MyCouchbaseConfiguration {
    @Bean(BeanNames.COUCHBASE_CUSTOM_CONVERSIONS)
    public CouchbaseCustomConversions myCustomConversions() {
        return new CouchbaseCustomConversions(Arrays.asList(new MyConverter()));
    }
}
```

> [!tip] 复用 `BeanNames`
> 为避免在配置里硬编码这些名字，可复用 Spring Data Couchbase 提供的 `org.springframework.data.couchbase.config.BeanNames`。

#### 9.2.7 LDAP（p362）

- 轻量目录访问协议；Spring Boot 为任何合规 LDAP server 提供自动配置，并支持 **UnboundID 内存嵌入式 LDAP 服务器**；Starter：`spring-boot-starter-data-ldap`。

##### Connecting to an LDAP Server（p362）

```properties
spring.ldap.urls=ldap://myserver:1235
spring.ldap.username=admin
spring.ldap.password=secret
```

- 定制连接：`spring.ldap.base` 与 `spring.ldap.base-environment`。
- 基于上述设置自动配置 `LdapContextSource`；存在 `DirContextAuthenticationStrategy` bean 时会关联上去。
- 想换成 `PooledContextSource` 之类的自定义 `ContextSource`：仍可注入自动配置的 `LdapContextSource`，并 **务必把自定义 ContextSource 标为 `@Primary`**，这样自动配置的 `LdapTemplate` 才会用它。

###### Spring Data LDAP Repositories（p363）
可注入自动配置的 `LdapTemplate`，`template.findAll(User.class)`。

##### Embedded In-memory LDAP Server（p364）

- 加依赖 `com.unboundid:unboundid-ldapsdk`，并声明 `spring.ldap.embedded.base-dn=dc=spring,dc=io`。

> [!warning] 多 base-dn 的写法差异
> 可定义多个 base-dn，但 **DN 通常含逗号，必须用正确的下标记号**：
> properties 必须写 `spring.ldap.embedded.base-dn[0]=dc=spring,dc=io`、`base-dn[1]=dc=pivotal,dc=io`；
> yaml 用列表记号 `- "dc=spring,dc=io"`。

- 默认**随机端口**启动，无需指定 `spring.ldap.urls`。
- classpath 上有 `schema.ldif` 即用于初始化；也可 `spring.ldap.embedded.ldif` 指定其他资源。
- 默认用标准 schema 校验 LDIF：`spring.ldap.embedded.validation.enabled=false` 关闭校验；自定义属性类型/对象类用 `spring.ldap.embedded.validation.schema`。

#### 9.2.8 InfluxDB（p365）

- 开源时序数据库（运维监控、应用指标、IoT 传感器、实时分析）。

##### Connecting to InfluxDB（p365）

```properties
spring.influx.url=https://172.0.0.1:8086
```

- 需要认证时设 `spring.influx.user` / `spring.influx.password`。
- InfluxDB 依赖 **OkHttp**：调优底层 http client 注册 `InfluxDbOkHttpClientBuilderProvider` bean；更多控制注册 `InfluxDbCustomizer` bean。

#### 9.3 What to Read Next（p365）

- 数据技术告一段落，下一步是**消息技术**（第 10 章）。

> [!abstract] 第 9 章数据访问主线
> 统一模式：**Starter 拉依赖 → `spring.<技术>.*` 属性配连接 → 自动配置 Client/模板 bean → 注入即用 → 需要时声明 `*BuilderCustomizer` 做微调 → 完全接管则自建 bean（注意 bean 名约定）**。SQL 侧以 **DataSource**/HikariCP 与 JPA 为主，NoSQL 侧每节都遵循同一套路。

---

## 第 10 章 Messaging（p366）

> [!abstract] 本章主线
> 四大消息：**JMS（ActiveMQ Artemis）→ AMQP（RabbitMQ）→ Apache Kafka → RSocket**，外加 **Spring Integration** 与 **WebSockets**。每种都是「`spring.xxx.*` 属性 + 自动配置 Template + `@XxxListener` 接收 + `…Configurer` 定制工厂」。

### 10.1 JMS（p366）

- `javax.jms.ConnectionFactory` 是创建 `javax.jms.Connection` 的标准方式；一般不需要直接用它，而用更高层抽象 `JmsTemplate`。

#### 10.1.1 ActiveMQ Artemis Support（p366）

- classpath 检测到 ActiveMQ Artemis 即自动配置 `ConnectionFactory`；若 broker 在 classpath 中还会**自动启动并配置嵌入式 broker**（除非显式设置 mode）。

| `spring.artemis.mode` | 含义 |
| --- | --- |
| `embedded` | 明确要求嵌入式 broker；classpath 上没有 broker 则**报错** |
| `native` | 用 netty 传输协议连接外部 broker（默认连本机默认设置） |

```properties
spring.artemis.mode=native
spring.artemis.broker-url=tcp://192.168.1.210:9876
spring.artemis.user=admin
spring.artemis.password=secret
```

> [!note] 依赖与模式的关系
> `spring-boot-starter-artemis` 只提供**连接已有 Artemis 实例**的依赖 + JMS 基础设施；要用 embedded 模式需再加 `org.apache.activemq:artemis-jakarta-server`。

- 嵌入 broker 时可开启持久化并列出要创建的 destinations：逗号分隔字符串（默认选项），或定义 `JMSQueueConfiguration` / `TopicConfiguration` 类型的 bean 做高级队列/主题配置。
- 默认用 `CachingConnectionFactory` 包装原生 `ConnectionFactory`，由 `spring.jms.*` 控制：`spring.jms.cache.session-cache-size=5`。
- 想用原生池化：加 `org.messaginghub:pooled-jms`，然后

```properties
spring.artemis.pool.enabled=true
spring.artemis.pool.max-connections=50
```

- **不涉及 JNDI 查找**，destination 按名字解析（Artemis 配置里的 name 属性或配置提供的名字）。

#### 10.1.2 Using a JNDI ConnectionFactory（p368）

- 运行在应用服务器中时，Spring Boot 通过 JNDI 查找 JMS `ConnectionFactory`；默认检查 **`java:/JmsXA`** 与 **`java:/XAConnectionFactory`**；用 `spring.jms.jndi-name=java:/MyConnectionFactory` 指定替代位置。

#### 10.1.3 Sending a Message（p368）

- `JmsTemplate` 自动配置，可直接注入：`jmsTemplate.convertAndSend("hello")`。
- `JmsMessagingTemplate` 同理；若定义了 `DestinationResolver` 或 `MessageConverter` bean，会自动关联到自动配置的 `JmsTemplate`。

#### 10.1.4 Receiving a Message（p369）

- JMS 基础设施存在时，任何 bean 加 `@JmsListener` 即创建监听端点；未定义 `JmsListenerContainerFactory` 时自动配置默认工厂；定义了 `DestinationResolver` / `MessageConverter` / `javax.jms.ExceptionListener` 会自动关联。

```java
@Component
public class MyBean {
    @JmsListener(destination = "someQueue")
    public void processMessage(String content) { /* ... */ }
}
```

> [!warning] 默认工厂是事务性的（语义易错）
> 若存在 `JtaTransactionManager`，默认关联到监听容器；否则启用 `sessionTransacted` 标志。后一种场景下，在监听方法（或其委托）上加 `@Transactional`，可把**本地数据存储事务**与入站消息处理绑定：本地事务完成后消息才被确认，同一 JMS session 上发送的响应消息也包含在内。

- 创建更多/覆盖默认工厂：用 Spring Boot 提供的 `DefaultJmsListenerContainerFactoryConfigurer` 初始化 `DefaultJmsListenerContainerFactory`，复用自动配置的相同设置。

```java
@Bean
public DefaultJmsListenerContainerFactory myFactory(DefaultJmsListenerContainerFactoryConfigurer configurer) {
    DefaultJmsListenerContainerFactory factory = new DefaultJmsListenerContainerFactory();
    configurer.configure(factory, getCustomConnectionFactory());
    factory.setMessageConverter(new MyMessageConverter());
    return factory;
}
```

- 使用处：`@JmsListener(destination = "someQueue", containerFactory = "myFactory")`。

### 10.2 AMQP（p373）

- AMQP 是平台中立、线级的面向消息中间件协议；Spring AMQP 把 Spring 核心概念应用于 AMQP；Starter：`spring-boot-starter-amqp`。

#### 10.2.1 RabbitMQ Support（p373）

```properties
spring.rabbitmq.host=localhost
spring.rabbitmq.port=5672
spring.rabbitmq.username=admin
spring.rabbitmq.password=secret
```

- 也可用 addresses：`spring.rabbitmq.addresses=amqp://admin:secret@localhost`。

> [!warning] addresses 优先级
> 用 addresses 指定时，**host 和 port 属性被忽略**；若地址使用 `amqps` 协议，**SSL 自动启用**。

- 更底层定制：定义 `ConnectionFactoryCustomizer` bean；存在 `ConnectionNameStrategy` bean 时自动用于给自动配置的 `CachingConnectionFactory` 创建的连接命名。

#### 10.2.2 Sending a Message（p374）

- `AmqpTemplate` 与 `AmqpAdmin` 自动配置并可直接注入（`amqpAdmin.getQueueInfo("someQueue")`、`amqpTemplate.convertAndSend("hello")`）。
- `RabbitMessagingTemplate` 同理；定义 `MessageConverter` bean 会自动关联到 `AmqpTemplate`。
- 定义为 bean 的任何 `org.springframework.amqp.core.Queue` 会**自动在 RabbitMQ 实例上声明对应队列**。
- 发送重试（默认关闭）：

```properties
spring.rabbitmq.template.retry.enabled=true
spring.rabbitmq.template.retry.initial-interval=2s
```

- 编程式定制：`RabbitRetryTemplateCustomizer` bean；自建/覆盖 `RabbitTemplate` 用 `RabbitTemplateConfigurer`。

#### 10.2.3 Sending a Message To A Stream（p376）

- `spring.rabbitmq.stream.name=my-stream`；定义 `MessageConverter`、`StreamMessageConverter` 或 `ProducerCustomizer` bean 会自动关联到自动配置的 `RabbitStreamTemplate`；覆盖用 `RabbitStreamTemplateConfigurer`。

#### 10.2.4 Receiving a Message（p377）

- Rabbit 基础设施存在时，任何 bean 加 `@RabbitListener` 即创建端点；未定义 `RabbitListenerContainerFactory` 时自动配置默认 `SimpleRabbitListenerContainerFactory`，可用 **`spring.rabbitmq.listener.type`** 切换到 direct 容器；`MessageConverter` / `MessageRecoverer` bean 自动关联。

```java
@RabbitListener(queues = "someQueue")
public void processMessage(String content) { /* ... */ }
```

- 定制工厂：`SimpleRabbitListenerContainerFactoryConfigurer` 与 `DirectRabbitListenerContainerFactoryConfigurer`。

> [!tip] 容器类型不影响可用的 Configurer
> 选哪种容器类型都无所谓，**这两个 Configurer bean 都会由自动配置暴露出来**。

- 重试：监听器抛异常时默认用 `RejectAndDontRequeueRecoverer`，可自定义 `MessageRecoverer`；重试耗尽后消息被拒绝、丢弃或按 broker 配置路由到死信交换机。默认**重试关闭**；`RabbitRetryTemplateCustomizer` 可编程式定制。

> [!warning] 关闭重试 + 抛异常 = 无限重投递
> 默认情况下（重试关闭）监听器抛异常会**无限次重投递**。两种改法：① 把 `defaultRequeueRejected` 设为 `false`，零重投递；② 抛 `AmqpRejectAndDontRequeueException` 表示拒绝消息。后者正是「开启重试且达到最大投递次数」时使用的机制。

### 10.3 Apache Kafka Support（p380）

- 通过自动配置 `spring-kafka` 项目提供；属性前缀 `spring.kafka.*`。

```properties
spring.kafka.bootstrap-servers=localhost:9092
spring.kafka.consumer.group-id=myGroup
```

> [!tip] 启动时建 topic
> 加一个 `NewTopic` 类型的 bean 即可在启动时创建 topic；**topic 已存在时该 bean 被忽略**。更多见 `KafkaProperties`。

#### 10.3.1 Sending a Message（p381）

```java
@Component
public class MyBean {
    private final KafkaTemplate<String, String> kafkaTemplate;
    public MyBean(KafkaTemplate<String, String> kafkaTemplate) { this.kafkaTemplate = kafkaTemplate; }
    public void someMethod() { this.kafkaTemplate.send("someTopic", "Hello"); }
}
```

- 定义了 `spring.kafka.producer.transaction-id-prefix` 会**自动配置 `KafkaTransactionManager`**；定义 `RecordMessageConverter` bean 会自动关联到自动配置的 `KafkaTemplate`。

#### 10.3.2 Receiving a Message（p382）

- 任何 bean 加 `@KafkaListener` 即创建监听端点；未定义 `KafkaListenerContainerFactory` 时自动配置默认工厂，键取自 `spring.kafka.listener.*`。

```java
@KafkaListener(topics = "someTopic")
public void processMessage(String content) { /* ... */ }
```

**会自动关联到默认工厂的 bean**

| bean | 作用 |
| --- | --- |
| `KafkaTransactionManager` | 关联到容器工厂 |
| `RecordFilterStrategy` | 记录过滤 |
| `CommonErrorHandler` | 错误处理 |
| `AfterRollbackProcessor` | 回滚后处理 |
| `ConsumerAwareRebalanceListener` | 重平衡监听 |
| `RecordMessageConverter` / `BatchMessageConverter` | 按监听器类型转换；batch 监听器只有 `RecordMessageConverter` 时会被包装成 `BatchMessageConverter` |

> [!tip] 自定义 ChainedKafkaTransactionManager 要加 `@Primary`
> 因为它通常引用自动配置的 `KafkaTransactionManager` bean，不加 `@Primary` 会产生歧义。

#### 10.3.3 Kafka Streams（p383）

- 前提：`kafka-streams` 在 classpath **且** 用 `@EnableKafkaStreams` 启用 → 自动配置 `KafkaStreamsConfiguration` bean。
- 必填两项：**application id**（`spring.kafka.streams.application-id`，未设则回退到 `spring.application.name`）与 **bootstrap servers**（可全局设置，也可只为 streams 覆盖）。
- 其他任意 Kafka 属性用 `spring.kafka.streams.properties` 命名空间。
- 用法：把 `StreamsBuilder` 注入 `@Bean`。

```java
@Configuration(proxyBeanMethods = false)
@EnableKafkaStreams
public class MyKafkaStreamsConfiguration {
    @Bean
    public KStream<Integer, String> kStream(StreamsBuilder streamsBuilder) {
        KStream<Integer, String> stream = streamsBuilder.stream("ks1In");
        stream.map(this::uppercaseValue).to("ks1Out", Produced.with(Serdes.Integer(), new JsonSerde<>()));
        return stream;
    }
    private KeyValue<Integer, String> uppercaseValue(Integer key, String value) {
        return new KeyValue<>(key, value.toUpperCase());
    }
}
```

- 默认**自动启动** streams；用 `spring.kafka.streams.auto-startup` 定制。

#### 10.3.4 Additional Kafka Properties（p384）

- 自动配置支持的属性见附录「Integration Properties」；绝大多数 hyphenated / camelCase 属性直接映射到 Apache Kafka 的点分属性。
- Kafka 把属性重要性标为 **HIGH / MEDIUM / LOW**；Spring Boot 自动配置支持**全部 HIGH**、部分 MEDIUM 与 LOW，以及**任何没有默认值的属性**。

```properties
spring.kafka.properties[prop.one]=first
spring.kafka.admin.properties[prop.two]=second
spring.kafka.consumer.properties[prop.three]=third
spring.kafka.producer.properties[prop.four]=fourth
spring.kafka.streams.properties[prop.five]=fifth
```

- `spring.kafka.properties.*` 是**公共**属性（对 producer、consumer、admin 都生效），组件级可覆盖。

##### 配置 JsonDeserializer（p385）

```properties
spring.kafka.consumer.value-deserializer=org.springframework.kafka.support.serializer.JsonDeserializer
spring.kafka.consumer.properties[spring.json.value.default.type]=com.example.Invoice
spring.kafka.consumer.properties[spring.json.trusted.packages]=com.example.main,com.example.another
```

##### 关闭 JsonSerializer 在 header 中发类型信息（p386）

```properties
spring.kafka.producer.value-serializer=org.springframework.kafka.support.serializer.JsonSerializer
spring.kafka.producer.properties[spring.json.add.type.headers]=false
```

> [!warning] 覆盖优先级
> 用这种方式设置的属性**会覆盖 Spring Boot 显式支持的任何配置项**。
> yaml 中带点号的 key 必须加引号：`"[prop.one]": "first"`。

#### 10.3.5 Testing with Embedded Kafka（p386）

- 用 `spring-kafka-test` 模块的 `@EmbeddedKafka` 标注测试类。
- 让自动配置生效需把 `EmbeddedKafkaBroker` 填充的 broker 地址系统属性**重映射**到 `spring.kafka.bootstrap-servers`，三种方式：

| 方式 | 代码 |
| --- | --- |
| 系统属性重映射 | `System.setProperty(EmbeddedKafkaBroker.BROKER_LIST_PROPERTY, "spring.kafka.bootstrap-servers")` |
| 注解属性 | `@EmbeddedKafka(topics = "someTopic", bootstrapServersProperty = "spring.kafka.bootstrap-servers")` |
| 占位符 | `spring.kafka.bootstrap-servers=${spring.embedded.kafka.brokers}` |

### 10.4 RSocket（p388）

- 二进制协议，用于字节流传输，单连接上通过异步消息传递实现**对称**交互模型；`spring-messaging` 提供 requester 与 responder 支持（客户端与服务端均可）。

#### 10.4.1 RSocket Strategies Auto-configuration（p388）

- 自动配置 `RSocketStrategies` bean（编解码 RSocket payload 的全部基础设施），默认按顺序尝试：**① Jackson 的 CBOR codecs ② Jackson 的 JSON codecs**。`spring-boot-starter-rsocket` 提供这两个依赖。
- 定制：实现 `RSocketStrategiesCustomizer` 的 bean，**`@Order` 很重要**，决定 codec 顺序。

#### 10.4.2 RSocket server Auto-configuration（p388）

- `spring-boot-starter-rsocket` 提供依赖。两种形态：

| 形态 | 条件 | 配置 |
| --- | --- | --- |
| 挂进 WebFlux 服务器（over WebSocket） | 应用类型为 `WebApplicationType.REACTIVE`，且 `spring.rsocket.server.mapping-path=/rsocket` + `spring.rsocket.server.transport=websocket` | 见左 |
| **独立**嵌入式 TCP / websocket 服务器 | 只需定义端口 | `spring.rsocket.server.port=9898` |

> [!warning] 只有 Reactor Netty 支持挂载
> 把 RSocket 挂进 web server **仅支持 Reactor Netty**，因为 RSocket 本身就是用该库构建的。

#### 10.4.3 Spring Messaging RSocket support（p390）

- 自动创建 `RSocketMessageHandler` bean 处理 RSocket 请求。

#### 10.4.4 Calling RSocket Services with RSocketRequester（p390）

- 服务端：可在 RSocket `@Controller` 的任意 handler 方法上注入 `RSocketRequester`。客户端：需先建立连接；Spring Boot 自动配置带预期 codecs 的 `RSocketRequester.Builder`，并应用任何 `RSocketConnectorConfigurer` bean。

> [!note] Builder 是 prototype bean
> `RSocketRequester.Builder` 是**原型 bean**——每个注入点都给新实例。这是有意为之，因为该 builder **有状态**，不应复用同一实例创建不同设置的 requester。

```java
@Service
public class MyService {
    private final RSocketRequester rsocketRequester;
    public MyService(RSocketRequester.Builder rsocketRequesterBuilder) {
        this.rsocketRequester = rsocketRequesterBuilder.tcp("example.org", 9898);
    }
    public Mono<User> someRSocketCall(String name) {
        return this.rsocketRequester.route("user").data(name).retrieveMono(User.class);
    }
}
```

### 10.5 Spring Integration（p391）

- Starter：`spring-boot-starter-integration`；提供消息抽象及 HTTP、TCP 等其他传输。classpath 上有 Spring Integration 时通过 `@EnableIntegration` 初始化。
- 轮询逻辑依赖自动配置的 `TaskScheduler`；默认 `PollerMetadata`（**每秒轮询不限条数消息**）可用 `spring.integration.poller.*` 定制。
- 附加模块触发的特性：
  - `spring-integration-jmx` → 通过 JMX 发布消息处理统计；
  - `spring-integration-jdbc` → 启动时可建默认数据库 schema：`spring.integration.jdbc.initialize-schema=always`；
  - `spring-integration-rsocket` → 用 `spring.rsocket.server.*` 配置 RSocket 服务器，用 `IntegrationRSocketEndpoint` / `RSocketOutboundGateway` 处理入站消息；需配置 `spring.integration.rsocket.server.message-mapping-enabled` 才能处理 `@MessageMapping` handler。
- 客户端连接器：

```properties
# 走 TCP
spring.integration.rsocket.client.host=example.org
spring.integration.rsocket.client.port=9898
# 走 WebSocket
spring.integration.rsocket.client.uri=ws://example.org
```

### 10.6 WebSockets（p393）

- 为嵌入式 **Tomcat、Jetty、Undertow** 提供 WebSocket 自动配置；若打成 war 部署到独立容器，**Spring Boot 假定由容器负责**其 WebSocket 配置。
- MVC：`spring-boot-starter-websocket`。
- 反应式：需要 `spring-boot-starter-webflux` **外加** WebSocket API：

```xml
<dependency>
    <groupId>javax.websocket</groupId>
    <artifactId>javax.websocket-api</artifactId>
</dependency>
```

### 10.7 What to Read Next（p393）

- 下一步是 **IO**：缓存、邮件、校验、REST 客户端、调度、分布式事务。

> [!abstract] 第 10 章消息主线
> 五种技术形态一致：**属性前缀 → 自动配置 Template → `@XxxListener` 收消息 → `…Configurer`/`…Customizer` 定制**。Kafka 多了 Streams 与额外属性命名空间，RSocket 多了「挂载 WebFlux vs 独立服务器」的分叉。

---

## 第 11 章 IO（p394）

> [!abstract] 本章主线
> 缓存（9 种 provider 的探测顺序）→ Hazelcast → Quartz 调度 → 邮件 → 校验 → REST 客户端 → WebService → 分布式事务。

### 11.1 Caching（p394）

- Spring 的缓存抽象**作用于方法**，基于缓存中的信息减少执行次数，对调用方透明；需要 **`@EnableCaching`** 才会自动配置缓存基础设施。

```java
@Component
public class MyMathService {
    @Cacheable("piDecimals")
    public int computePiDecimal(int precision) { ... }
}
```

执行流程：调用前先按参数 `i` 在 `piDecimals` 缓存中查找 → 命中则直接返回、**方法不执行**；未命中则执行方法并**在返回前更新缓存**。

> [!warning] 不要混用注解体系
> 也可以透明使用标准 **JSR-107 (JCache)** 注解（如 `@CacheResult`），但**强烈建议不要混用 Spring Cache 与 JCache 注解**。

- **不引入任何缓存库**时，Spring Boot 自动配置一个基于**内存 concurrent map** 的 simple provider，按需创建缓存。**不建议生产使用**，仅适合起步。
- 几乎所有 provider 都要求**显式配置每个用到的缓存**；部分提供定制 `spring.cache.cache-names` 默认缓存的方式。

#### 11.1.1 Supported Cache Providers（p395）

- 缓存抽象本身不提供存储，依赖 `org.springframework.cache.Cache` 与 `CacheManager` 接口。
- 若未定义 `CacheManager` bean、也未定义名为 `cacheResolver` 的 `CacheResolver`，Spring Boot 按以下**顺序探测**：

| # | Provider | 备注 |
| --- | --- | --- |
| 1 | Generic | 上下文定义了至少一个 `Cache` bean 时；`CacheManager` 包装所有该类型 bean |
| 2 | JCache (JSR-107) | EhCache 3、Hazelcast、Infinispan 等 |
| 3 | Hazelcast | |
| 4 | Infinispan | |
| 5 | Couchbase | |
| 6 | Redis | |
| 7 | Caffeine | |
| 8 | Cache2k | |
| 9 | Simple |
|

##### Generic（p396）

当**上下文定义了至少一个 `Cache` bean** 时使用：由 `CacheManager` **包装所有该类型的 bean**。

> [!tip] 记忆点
> Generic 是**探测顺序的第一位** —— 也就是说，只要你自己往上下文里塞了 `Cache` bean，Spring Boot 就**优先**用它们，而不会去找 JCache / Caffeine 等。

##### None（p405）

用 `spring.cache.type=none` 强制使用 **no-op 实现**（有 `@EnableCaching` 但想在某环境彻底禁用缓存时用）。

> [!tip] 强制指定 provider
> 用 **`spring.cache.type`** 强制某个 provider；在特定环境（如测试）用它彻底禁用缓存。
> `spring-boot-starter-cache` 会带入 `spring-context-support`——手工加依赖时必须包含它，否则 **JCache 或 Caffeine 支持不可用**。

**CacheManagerCustomizer**（p396）：在 `CacheManager` 完全初始化前进一步调优。

```java
@Bean
public CacheManagerCustomizer<ConcurrentMapCacheManager> cacheManagerCustomizer() {
    return (cacheManager) -> cacheManager.setAllowNullValues(false);
}
```

> [!warning] customizer 的生效前提是类型匹配
> 上例期望的是**自动配置的 `ConcurrentMapCacheManager`**；若你提供了自己的配置或自动配置了别的 provider，该 customizer **根本不会被调用**。可声明任意多个 customizer，用 `@Order` / `Ordered` 排序。

##### JCache (JSR-107)（p397）

- classpath 上存在 `javax.cache.spi.CachingProvider` 即引导 JCache；`JCacheCacheManager` 由 `spring-boot-starter-cache` 提供。Spring Boot 为 **Ehcache 3、Hazelcast、Infinispan** 提供依赖管理。
- 存在多个 provider 时必须显式指定：

```properties
# 仅当存在多个 provider 时才需要
spring.cache.jcache.provider=com.example.MyCachingProvider
spring.cache.jcache.config=classpath:example.xml
```

> [!note] 优先 JSR-107 支持
> 当某个缓存库同时提供原生实现和 JSR-107 支持时，**Spring Boot 优先选 JSR-107**，这样切换到别的 JSR-107 实现时特性一致。

定制底层 `javax.cache.cacheManager` 的两种方式：

1. `spring.cache.cache-names` 启动时创建缓存；若定义了自定义 `javax.cache.configuration.Configuration` bean，用它定制这些缓存。
2. `org.springframework.boot.autoconfigure.cache.JCacheManagerCustomizer` bean 拿到 `CacheManager` 引用做完全定制。

## Hazelcast（p398）

- 若 `HazelcastInstance` 已自动配置且 `com.hazelcast:hazelcast-spring` 在 classpath，自动包装为 `CacheManager`。
- 单个 `HazelcastInstance` 可用时也会**自动复用于 CacheManager**，除非指定了 `spring.cache.jcache.config`。

> [!warning] Hazelcast 的两种用法（易错）
> `spring.cache.type=hazelcast` → 使用基于 **`CacheManager`** 的实现；想让 Hazelcast 作为 **JCache 兼容缓存**使用，要设 **`spring.cache.type=jcache`**。若同时存在多个 JCache provider 且想强制用 Hazelcast，必须再显式设置 JCache provider。

## Infinispan（p398）

- **没有默认配置文件位置**，必须显式指定：`spring.cache.infinispan.config=infinispan.xml`，否则使用默认引导。
- `spring.cache.cache-names` 启动时建缓存；定义自定义 `ConfigurationBuilder` bean 可定制。

> [!warning] Jakarta EE 9 基线要求
> 为兼容 Spring Boot 的 **Jakarta EE 9** 基线，必须使用 Infinispan 的 **`-jakarta` 模块**：凡有 `-jakarta` 变体的模块都要用变体替代标准模块，例如用 `infinispan-core-jakarta`、`infinispan-commons-jakarta`。

## Couchbase（p399）

- Spring Data Couchbase 可用且 Couchbase 已配置 → 自动配置 `CouchbaseCacheManager`。
- 启动时建缓存 + 默认过期：

```properties
spring.cache.cache-names=cache1,cache2
spring.cache.couchbase.expiration=10m
```

```java
@Bean
public CouchbaseCacheManagerBuilderCustomizer myCouchbaseCacheManagerBuilderCustomizer() {
    return (builder) -> builder
            .withCacheConfiguration("cache1", CouchbaseCacheConfiguration
                    .defaultCacheConfig().entryExpiry(Duration.ofSeconds(10)))
            .withCacheConfiguration("cache2", CouchbaseCacheConfiguration
                    .defaultCacheConfig().entryExpiry(Duration.ofMinutes(1)));
}
```
## Redis（p401）

- Redis 可用且已配置 → 自动配置 `RedisCacheManager`。

```properties
spring.cache.cache-names=cache1,cache2
spring.cache.redis.time-to-live=10m
```

> [!note] key prefix 默认开启
> 默认会加 **key 前缀**，这样两个不同缓存用了相同 key 时 Redis 不会出现重叠 key 而返回错误值。**自建 `RedisCacheManager` 时强烈建议保持该设置**。
> 完全接管默认配置：加自己的 `RedisCacheConfiguration` `@Bean`（定制默认序列化策略时有用）。
> 精细控制：注册 `RedisCacheManagerBuilderCustomizer`，为 `cache1`/`cache2` 分别设 TTL（`entryTtl(Duration.ofSeconds(10))` / `Duration.ofMinutes(1))`。

## Caffeine（p403）

- Guava 缓存的 Java 8 重写版，**取代** Guava 支持；存在即自动配置 `CaffeineCacheManager`（由 `spring-boot-starter-cache` 提供）。
- 定制顺序（**按此优先级**）：① `spring.cache.caffeine.spec` 定义的 cache spec ② `CaffeineSpec` bean ③ `Caffeine` bean。

```properties
spring.cache.cache-names=cache1,cache2
spring.cache.caffeine.spec=maximumSize=500,expireAfterAccess=600s
```

> [!warning] CacheLoader 泛型必须是 `<Object, Object>`
> 定义 `com.github.benmanes.caffeine.cache.CacheLoader` bean 会自动关联到 `CaffeineCacheManager`；由于它会关联到**该 cache manager 管理的所有缓存**，必须定义为 `CacheLoader<Object, Object>`，**自动配置会忽略其他泛型类型**。

## Cache2k（p404）

- 内存缓存；存在 Cache2k spring integration 时自动配置 `SpringCache2kCacheManager`；用 `Cache2kBuilderCustomizer` 定制默认值。

```java
@Bean
public Cache2kBuilderCustomizer myCache2kDefaultsCustomizer() {
    return (builder) -> builder.entryCapacity(200)
            .expireAfterWrite(5, TimeUnit.MINUTES);
}
```

## Simple（p405）

- 其他 provider 都找不到时使用 `ConcurrentHashMap` 作为缓存存储的简单实现——**没有任何缓存库时的默认行为**。
- 默认按需创建缓存；可用 `spring.cache.cache-names=cache1,cache2` 限制可用缓存列表。

> [!warning] 未声明缓存的失败时机
> 一旦限制了 cache-names，应用用到列表外的缓存会**在运行时（需要该缓存时）失败，而不是启动时失败**——这与「真实」provider 使用未声明缓存的行为一致。

## None（p405）

- 有 `@EnableCaching` 时就需要有合适的缓存配置；要在某些环境彻底禁用缓存，强制 `spring.cache.type=none` 以使用 **no-op 实现**。

### 11.2 Hazelcast（p406）

- classpath 有 Hazelcast 且找到合适配置 → 自动配置 `HazelcastInstance` 供注入。
- **先尝试创建 client**，检查顺序：

1. 是否存在 `com.hazelcast.client.config.ClientConfig` bean
2. `spring.hazelcast.config` 定义的配置文件
3. `hazelcast.client.config` 系统属性
4. 工作目录或 classpath 根的 `hazelcast-client.xml`
5. 工作目录或 classpath 根的 `hazelcast-client.yaml` / `hazelcast-client.yml`

- 无法创建 client 时才尝试配置**嵌入式服务器**：若定义了 `com.hazelcast.config.Config` bean 就用它；**如果配置里定义了 instance name，Spring Boot 会尝试定位已有实例而不是新建**。
- 显式指定配置文件：`spring.hazelcast.config=classpath:config/my-hazelcast.xml`；否则从默认位置找 `hazelcast.xml`（工作目录或 classpath 根，或同名 `.yaml` / `.yml`），也检查 `hazelcast.config` 系统属性。

> [!tip] `@SpringAware` 与缓存联动
> 默认支持 Hazelcast 组件上的 `@SpringAware`；可用 `@Order` **大于零**的 `HazelcastConfigCustomizer` bean 覆盖 `ManagementContext`。
> Spring Boot 对 Hazelcast 还有显式缓存支持：启用缓存时 `HazelcastInstance` 自动包装为 `CacheManager` 实现。

### 11.3 Quartz Scheduler（p407）

- Starter：`spring-boot-starter-quartz`；Quartz 可用时自动配置 `Scheduler`（经 `SchedulerFactoryBean` 抽象）。
- 以下类型的 bean 会被自动拾取并关联到 `Scheduler`：`JobDetail`（用 `JobBuilder` API 构建）、`Calendar`、`Trigger`。
- 默认**内存 JobStore**；若存在 `DataSource` bean 且设置了 `spring.quartz.job-store-type=jdbc` 可改用 JDBC store。

```properties
spring.quartz.job-store-type=jdbc
spring.quartz.jdbc.initialize-schema=always
```

> [!warning] JDBC 初始化脚本会删表
> 默认使用 Quartz 库自带的标准脚本**检测并初始化数据库，这些脚本会 DROP 已有表——每次重启都会删除所有 trigger**。可通过 `spring.quartz.jdbc.schema` 提供自定义脚本。

- 让 Quartz 使用**非主 DataSource**：声明 `DataSource` bean 并在 `@Bean` 方法上加 **`@QuartzDataSource`**（同时用于 `SchedulerFactoryBean` 与 schema 初始化）；事务管理器同理用 **`@QuartzTransactionManager`**。
- 默认配置创建的 job **不会覆盖**从持久化 job store 读到的已注册 job；要覆盖设 `spring.quartz.overwrite-existing-jobs`。
- 定制：`spring.quartz` 属性 + `SchedulerFactoryBeanCustomizer` bean（可编程定制）；高级属性用 `spring.quartz.properties.*`。

> [!warning] Executor bean 不会关联到 scheduler
> Quartz 自己通过 `spring.quartz.properties` 提供了配置方式，因此 **`Executor` bean 不会被关联**；要定制 task executor 请实现 `SchedulerFactoryBeanCustomizer`。

- Job 可用 setter 注入 data map 属性，也可注入普通 bean：

```java
public class MySampleJob extends QuartzJobBean {
    private MyService myService;
    private String name;
    public void setMyService(MyService myService) { this.myService = myService; }   // 注入 "MyService" bean
    public void setName(String name) { this.name = name; }                           // 注入 "name" job data 属性
    @Override
    protected void executeInternal(JobExecutionContext context) throws JobExecutionException {
        this.myService.someMethod(context.getFireTime(), this.name);
    }
}
```

### 11.4 Sending Email（p410）

- Spring 提供 `JavaMailSender` 抽象，Spring Boot 提供自动配置与 starter。
- 前提：`spring.mail.host` 与相关库（由 `spring-boot-starter-mail` 定义）可用，且不存在已有的 sender → 创建默认 `JavaMailSender`；用 `spring.mail` 命名空间进一步定制（见 `MailProperties`）。

> [!warning] 默认超时是无限（生产必改）
> 某些默认超时值是**无限**的，为避免线程被无响应邮件服务器阻塞，务必显式设置：

```properties
spring.mail.properties[mail.smtp.connectiontimeout]=5000
spring.mail.properties[mail.smtp.timeout]=3000
spring.mail.properties[mail.smtp.writetimeout]=5000
```

- 也可用 JNDI 中已有的 `Session` 配置：`spring.mail.jndi-name=mail/Session`。

> [!note] jndi-name 优先级最高
> 一旦设置了 `jndi-name`，它**优先于所有其他 Session 相关设置**。

### 11.5 Validation（p411）

- classpath 上存在 JSR-303 实现（如 Hibernate validator）时，**Bean Validation 1.1 的方法校验特性自动启用**：可用 `javax.validation` 约束标注 bean 方法的参数和/或返回值。
- **关键前提**：目标类必须在**类型级别**标注 `@Validated`，其方法才会被搜索内联约束注解。

```java
@Service
@Validated
public class MyBean {
    public Archive findByCodeAndAuthor(@Size(min = 8, max = 10) String code, Author author) { ... }
}
```

- 解析约束消息中的 `{parameters}` 时使用应用的 `MessageSource` → 可用 `messages.properties` 写 Bean Validation 消息；参数解析完成后再用 Bean Validation 默认插值器完成消息插值。
- 定制构建 `ValidatorFactory` 所用的 `Configuration`：定义 `ValidationConfigurationCustomizer` bean；多个时按 `@Order` / `Ordered` 顺序调用。

### 11.6 Calling REST Services（p412）

- 调用远程 REST 服务用 `RestTemplate` 或 `WebClient`。

#### 11.6.1 RestTemplate（p413）

- 由于 `RestTemplate` 实例使用前常需定制，**Spring Boot 不提供任何自动配置的 `RestTemplate` bean**；但会自动配置 `RestTemplateBuilder`，并确保应用了合理的 `HttpMessageConverters`。

```java
@Service
public class MyService {
    private final RestTemplate restTemplate;
    public MyService(RestTemplateBuilder restTemplateBuilder) {
        this.restTemplate = restTemplateBuilder.build();
    }
    public Details someRestCall(String name) {
        return this.restTemplate.getForObject("/{name}/details", Details.class, name);
    }
}
```

- 快捷方法示例（BASIC auth）：`builder.basicAuthentication("user", "password").build()`。

##### RestTemplate Customization（p414）

定制 `RestTemplate` 有**三种主要方式**，取决于你希望定制的作用范围（由窄到宽）：

| 粒度 | 做法 |
| --- | --- |
| 最窄（仅本次） | 注入自动配置的 `RestTemplateBuilder` 并按需调用方法；**每次方法调用返回新的 builder 实例**，定制只影响本次使用 |
| 应用级、叠加式 | 定义 `RestTemplateCustomizer` bean，自动注册到自动配置的 builder，应用到由它构建的所有 template |
| 替换 builder | 定义自己的 `RestTemplateBuilder` bean 替换自动配置；想让 `RestTemplateCustomizer` 继续生效，要用 `RestTemplateBuilderConfigurer` 装配 |

```java
@Bean
public RestTemplateBuilder restTemplateBuilder(RestTemplateBuilderConfigurer configurer) {
    return configurer.configure(new RestTemplateBuilder())
            .setConnectTimeout(Duration.ofSeconds(5))
            .setReadTimeout(Duration.ofSeconds(2));
}
```

> [!warning] 不用 configurer 会丢掉 customizer
> 最极端（且很少用）的做法是完全不用 configurer 自建 `RestTemplateBuilder` bean：这**不仅替换了自动配置的 builder，还会导致任何 `RestTemplateCustomizer` bean 都不再被使用**。

代理定制示例（除 `192.168.0.5` 外所有主机走 `proxy.example.com`）：覆写 `DefaultProxyRoutePlanner.determineProxy`，命中 `192.168.0.5` 返回 `null`。

#### 11.6.2 WebClient（p418）

- classpath 有 Spring WebFlux 时可用；相比 `RestTemplate` 更函数式、完全反应式。
- Spring Boot 创建并预配置 `WebClient.Builder`，**强烈建议注入它**再创建 `WebClient` 实例：该 builder 被配置为**共享 HTTP 资源**、以与服务端相同方式反映 codecs 设置等。

```java
@Service
public class MyService {
    private final WebClient webClient;
    public MyService(WebClient.Builder webClientBuilder) {
        this.webClient = webClientBuilder.baseUrl("https://example.org").build();
    }
    public Mono<Details> someRestCall(String name) {
        return this.webClient.get().uri("/{name}/details", name).retrieve().bodyToMono(Details.class);
    }
}
```

##### WebClient Runtime（p419）

- Spring Boot 根据 classpath 自动探测用哪个 `ClientHttpConnector`：**目前支持 Reactor Netty、Jetty RS client、Apache HttpClient、JDK HttpClient**。
- `spring-boot-starter-webflux` 默认依赖 `io.projectreactor.netty:reactor-netty`（同时含服务端与客户端实现）。
- 选 Jetty 作为反应式服务器时，要另加 `org.eclipse.jetty:jetty-reactive-httpclient`。**服务端与客户端用同一技术的好处是自动共享 HTTP 资源。**
- 覆盖资源配置：提供自定义 `ReactorResourceFactory` 或 `JettyResourceFactory` bean（**同时作用于客户端与服务端**）。
- 覆盖客户端选择：定义自己的 `ClientHttpConnector` bean，完全控制客户端配置。

##### WebClient Customization（p419）

| 粒度 | 做法 |
| --- | --- |
| 最窄 | 注入自动配置的 `WebClient.Builder` 后按需调用方法 |
| 应用级 | 声明 `WebClientCustomizer` bean，在注入点就地修改 builder |
| 完全绕过 | 直接 `WebClient.create()`——**不应用任何自动配置或 `WebClientCustomizer`** |

> [!warning] Builder 是有状态的
> `WebClient.Builder` 实例**有状态**：builder 上的任何改动都会反映到随后用它创建的所有客户端。想用同一 builder 创建多个客户端，用 `WebClient.Builder other = builder.clone();` 克隆。

### 11.7 Web Services（p420）

- Spring Boot 提供 Web Services 自动配置，**你只需定义 Endpoints**；用 `spring-boot-starter-webservices` 模块访问。
- 可为 WSDL 与 XSD 自动创建 `SimpleWsdl11Definition` / `SimpleXsdSchema` bean，只需配置位置：

```properties
spring.webservices.wsdl-locations=classpath:/wsdl
```

#### 11.7.1 Calling Web Services with WebServiceTemplate（p420）

- 同样**不提供**自动配置的 `WebServiceTemplate` bean（实例常需定制），而是自动配置 `WebServiceTemplateBuilder`。

```java
@Service
public class MyService {
    private final WebServiceTemplate webServiceTemplate;
    public MyService(WebServiceTemplateBuilder webServiceTemplateBuilder) {
        this.webServiceTemplate = webServiceTemplateBuilder.build();
    }
    public SomeResponse someWsCall(SomeRequest detailsReq) {
        return (SomeResponse) this.webServiceTemplate.marshalSendAndReceive(detailsReq,
                new SoapActionCallback("https://ws.example.com/action"));
    }
}
```

- 默认 `WebServiceTemplateBuilder` 会根据 classpath 上可用的 HTTP 客户端库探测合适的 `WebServiceMessageSender`；可定制连接/读取超时：

```java
@Bean
public WebServiceTemplate webServiceTemplate(WebServiceTemplateBuilder builder) {
    WebServiceMessageSender sender = new HttpWebServiceMessageSenderBuilder()
            .setConnectTimeout(Duration.ofSeconds(5))
            .setReadTimeout(Duration.ofSeconds(2))
            .build();
    return builder.messageSenders(sender).build();
}
```

### 11.8 Distributed Transactions With JTA（p423）

- Spring Boot 通过**从 JNDI 获取的事务管理器**支持跨多个 XA 资源的分布式 JTA 事务。
- 检测到 JTA 环境时使用 Spring 的 `JtaTransactionManager`；自动配置的 **JMS、DataSource、JPA bean 会升级为支持 XA**；可用 `@Transactional` 参与分布式事务。
- 处于 JTA 环境但想用本地事务：`spring.jta.enabled=false` 禁用 JTA 自动配置。

#### 11.8.1 Using a Jakarta EE Managed Transaction Manager（p423）

- 打成 war/ear 部署到 Jakarta EE 应用服务器时可用服务器内置事务管理器。Spring Boot 通过查找常见 JNDI 位置（`java:comp/UserTransaction`、`java:comp/TransactionManager` 等）自动配置。
- 一般还要确保所有资源由服务器管理并通过 JNDI 暴露：JMS 会找 `java:/JmsXA` 或 `java:/XAConnectionFactory`；DataSource 用 `spring.datasource.jndi-name` 配置。

#### 11.8.2 Mixing XA and Non-XA JMS Connections（p423）

- 使用 JTA 时，**主 JMS `ConnectionFactory` bean 是 XA-aware** 并参与分布式事务，注入时**无需任何 `@Qualifier`**。

| 场景 | bean 名 | 用法 |
| --- | --- | --- |
| XA（默认） | `jmsConnectionFactory`（别名 `xaJmsConnectionFactory`） | 直接注入或 `@Qualifier("xaJmsConnectionFactory")` |
| 非 XA | `nonXaJmsConnectionFactory` | `@Qualifier("nonXaJmsConnectionFactory")` |

> [!tip] 何时用 non-XA
> 某些 JMS 消息处理耗时**超过 XA 超时**时，可以改用 non-XA `ConnectionFactory` 处理。

#### 11.8.3 Supporting an Embedded Transaction Manager（p424）

- `XAConnectionFactoryWrapper` 与 `XADataSourceWrapper` 接口用于支持嵌入式事务管理器：负责包装 `XAConnectionFactory` / `XADataSource` bean，把它们暴露为普通的 `ConnectionFactory` / `DataSource` bean，从而**透明地登记到分布式事务**中。
- 前提：`ApplicationContext` 中注册了 `JtaTransactionManager` bean 与相应的 XA wrapper bean。

### 11.9 What to Read Next（p424）

- 核心特性与自动配置支持的各种技术到此结束；接下来是**容器镜像**与**生产就绪特性**。

---

## 第 12 章 Container Images（p425）

> [!abstract] 本章主线
> 为什么要分层 → 解压可执行 jar → `layers.idx` 四层 → Dockerfile 多阶段构建（`jarmode=layertools`） → Cloud Native Buildpacks。

### 12.1 Efficient Container Images（p425）

- 直接把 fat jar 拷进镜像运行有两类问题：① **不解包运行 fat jar 总有额外开销**，容器环境下更明显；② **把应用代码与所有依赖放在 Docker 镜像同一层是次优的**。
- 你改代码的频率通常远高于升级 Spring Boot 版本 → **把 jar 文件放在应用类之前的层**，Docker 往往只需改动最底层，其余可从缓存取。

#### 12.1.1 Unpacking the Executable JAR（p425）

```bash
$ jar -xf myapp.jar
$ java org.springframework.boot.loader.JarLauncher
```

- 解压后启动**略快**（取决于 jar 大小），运行时无差异。
- 进一步提速：用「自然」main 方法启动：

```bash
$ jar -xf myapp.jar
$ java -cp BOOT-INF/classes:BOOT-INF/lib/* com.example.MyApplication
```

> [!note] JarLauncher 的额外好处
> 相比直接跑应用的 main 方法，`JarLauncher` 有**可预测的 classpath 顺序**——jar 内含 `classpath.idx` 文件，`JarLauncher` 构造 classpath 时会用它。

#### 12.1.2 Layering Docker Images（p425）

- Spring Boot 支持在 jar 中加入 **layer index 文件**（`layers.idx`），列出各层及每层应包含的 jar 内容；**层的顺序即应添加到 Docker/OCI 镜像的顺序**。
- 开箱支持的四层：

| 层 | 内容 |
| --- | --- |
| `dependencies` | 常规发布版依赖 |
| `spring-boot-loader` | `org/springframework/boot/loader` 下的一切 |
| `snapshot-dependencies` | snapshot 依赖 |
| `application` | 应用类与资源 |

```yaml
- "dependencies":
  - BOOT-INF/lib/library1.jar
  - BOOT-INF/lib/library2.jar
- "spring-boot-loader":
  - org/springframework/boot/loader/JarLauncher.class
- "snapshot-dependencies":
  - BOOT-INF/lib/library3-SNAPSHOT.jar
- "application":
  - META-INF/MANIFEST.MF
  - BOOT-INF/classes/a/b/C.class
```

> [!info] 分层设计原则
> 按**构建间变更可能性**分离代码：库代码变更少 → 单独成层以便工具复用缓存；应用代码变更多 → 隔离到单独层。
> war 文件也支持 `layers.idx` 分层。

### 12.2 Dockerfiles（p426）

- 带 layers index 的 jar 会把 `spring-boot-jarmode-layertools` jar 作为依赖加入；该 jar 在 classpath 上时可用特殊模式启动应用，让 bootstrap 代码**跑与你的应用完全不同的东西**（如抽取层）。

> [!warning] layertools 与完全可执行脚本冲突
> **layertools 模式不能用于包含启动脚本的完全可执行 Spring Boot 归档**。构建打算用 layertools 的 jar 时要禁用 launch script 配置。

```bash
$ java -Djarmode=layertools -jar my-app.jar
Usage:
  java -Djarmode=layertools -jar my-app.jar
Available commands:
  list     List layers from the jar that can be extracted
  extract  Extracts layers from the jar for image creation
  help     Help about any command
```

#### 多阶段 Dockerfile 示例（p427）

```dockerfile
FROM eclipse-temurin:11-jre as builder
WORKDIR application
ARG JAR_FILE=target/*.jar
COPY ${JAR_FILE} application.jar
RUN java -Djarmode=layertools -jar application.jar extract
FROM eclipse-temurin:11-jre
WORKDIR application
COPY --from=builder application/dependencies/ ./
COPY --from=builder application/spring-boot-loader/ ./
COPY --from=builder application/snapshot-dependencies/ ./
COPY --from=builder application/application/ ./
ENTRYPOINT ["java", "org.springframework.boot.loader.JarLauncher"]
```

```bash
$ docker build .
$ docker build --build-arg JAR_FILE=path/to/myapp.jar .
```

> [!tip] 不强制用 jarmode
> 也可以不用 jarmode 写 Dockerfile，用 `unzip` + `mv` 组合把东西搬到正确的层，只是 jarmode 简化了这件事。

### 12.3 Cloud Native Buildpacks（p427）

- Dockerfiles 之外，也可直接从 Maven / Gradle 插件用 **buildpacks** 构建镜像。Cloud Foundry、Heroku 等平台用的就是 buildpack——平台中把你的应用转换成平台能实际运行的东西的那部分（如 CF 的 Java buildpack 发现你推的是 `.jar` 就自动加上相应 JRE）。
- Cloud Native Buildpacks 可创建**能在任何地方运行的 Docker 兼容镜像**；Spring Boot 对 Maven 与 Gradle **都内置了 buildpack 支持**，一条命令即可把合理镜像放入本地 Docker daemon。

> [!note] 两个注意点
> ① Paketo Spring Boot buildpack 也已更新以支持 `layers.idx` 文件，所以对它的任何定制都会反映到 buildpack 创建的镜像中。
> ② 为实现**可复现构建与镜像缓存**，Buildpacks 会**操纵应用资源元数据（如文件「最后修改时间」）**——确保应用运行时不依赖这些元数据。Spring Boot 提供静态资源时会用到该信息，可用 **`spring.web.resources.cache.use-last-modified`** 关闭。

### 12.4 What to Read Next（p428）

- 下一步是把应用部署到云平台（如 Kubernetes）。

---

## 第 13 章 Production-ready Features（p429）

> [!abstract] 本章主线
> **Actuator** 三件事：**端点（启用 vs 暴露）→ HTTP/JMX 暴露与安全 → 自定义端点**；再往外是监控（Micrometer、Prometheus）、审计、HTTP 追踪、进程监控、Cloud Foundry 支持。

### 13.1 Enabling Production-ready Features（p429）

- `spring-boot-actuator` 模块提供全部生产就绪特性；推荐加 `spring-boot-starter-actuator` Starter。

> [!info] Actuator 词源
> actuator 是制造术语，指**用于移动或控制某物的机械装置**，能从微小变化产生大量运动。

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

```groovy
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-actuator'
}
```

### 13.2 Endpoints（p429）

- Actuator 端点让你监控应用并与之交互；可**启用/禁用**每个端点，并通过 HTTP 或 JMX **暴露**（使其可远程访问）。
- **端点可用 = 已启用 且 已暴露**；内置端点**仅在可用时才自动配置**。
- 多数应用选择 HTTP 暴露：端点 ID + 前缀 `/actuator` 映射到 URL，如 health 默认映射到 **`/actuator/health`**。

#### 与技术无关的端点（p430）

| ID | 说明 |
| --- | --- |
| `auditevents` | 暴露当前应用的审计事件信息。需要 `AuditEventRepository` bean |
| `beans` | 显示应用中所有 Spring bean 的完整列表 |
| `caches` | 暴露可用缓存 |
| `conditions` | 显示配置类与自动配置类上被评估的条件**及其匹配/不匹配的原因** |
| `configprops` | 显示所有 `@ConfigurationProperties` 的整理列表 |
| `env` | 暴露 Spring `ConfigurableEnvironment` 中的属性 |
| `flyway` | 显示已应用的 Flyway 数据库迁移。需要一个或多个 Flyway bean |
| `health` | 显示应用健康信息 |
| `httpexchanges` | 显示 HTTP exchange 信息（默认最近 **100** 次请求-响应交换）。需要 `HttpExchangeRepository` bean |
| `info` | 显示任意应用信息 |
| `integrationgraph` | 显示 Spring Integration 图。需要 `spring-integration-core` |
| `loggers` | 显示并修改应用中 logger 的配置 |
| `liquibase` | 显示已应用的 Liquibase 数据库迁移。需要一个或多个 Liquibase bean |
| `metrics` | 显示当前应用的「metrics」信息 |
| `mappings` | 显示所有 `@RequestMapping` 路径的整理列表 |
| `quartz` | 显示 Quartz Scheduler job 信息 |
| `scheduledtasks` | 显示应用中的定时任务 |
| `sessions` | 允许从 Spring Session 支持的会话存储中检索和删除用户会话。需要基于 servlet 且使用 Spring Session 的 web 应用 |
| `shutdown` | 优雅关闭应用。**仅在使用 jar 打包时有效。默认禁用** |
| `startup` | 显示 `ApplicationStartup` 收集的启动步骤数据。需要 `SpringApplication` 配置了 `BufferingApplicationStartup` |
| `threaddump` | 执行线程转储 |

#### Web 应用额外的端点（p431）

| ID | 说明 |
| --- | --- |
| `heapdump` | 返回堆转储文件。HotSpot JVM 返回 **HPROF** 格式；OpenJ9 JVM 返回 **PHD** 格式 |
| `logfile` | 返回日志文件内容（需设置 `logging.file.name` 或 `logging.file.path`）。支持 HTTP Range 头取部分内容 |
| `prometheus` | 以可被 Prometheus server 抓取的格式暴露指标。需要 `micrometer-registry-prometheus` 依赖 |

#### 13.2.1 Enabling Endpoints（p431）

- **默认除 `shutdown` 外所有端点都启用**；用 `management.endpoint.<id>.enabled` 配置：

```properties
management.endpoint.shutdown.enabled=true
```

- 想改成 **opt-in**（默认全部关闭，逐个开启）：

```properties
management.endpoints.enabled-by-default=false
management.endpoint.info.enabled=true
```

> [!note] 禁用 ≠ 不暴露
> 被禁用的端点会**从应用上下文中彻底移除**。若只想改变端点通过哪些技术暴露，应改用 `include` / `exclude` 属性。

#### 13.2.2 Exposing Endpoints（p432）

- **默认只有 health 端点通过 HTTP 和 JMX 暴露**（端点可能含敏感信息）。

| 属性 | 默认值 |
| --- | --- |
| `management.endpoints.jmx.exposure.exclude` / `.include` | `health` |
| `management.endpoints.web.exposure.exclude` / `.include` | `health` |

- `exclude` **优先于** `include`；两者都可配置端点 ID 列表。

```properties
management.endpoints.jmx.exposure.include=health,info
```

- `*` 可选所有端点：HTTP 暴露除 `env`、`beans` 外的一切：

```properties
management.endpoints.web.exposure.include=*
management.endpoints.web.exposure.exclude=env,beans
```

> [!warning] YAML 里的 `*`
> `*` 在 YAML 中有特殊含义，**要包含（或排除）所有端点时必须加引号**：`include: "*"`。
> 应用公开暴露时，**强烈建议同时保护你的端点**。
> 想自定义暴露策略：注册 `EndpointFilter` bean。

#### 13.2.3 Security（p433）

- 出于安全考虑，**默认只有 `/health` 通过 HTTP 暴露**；暴露其他端点前要确认它们不含敏感信息、置于防火墙后或用 Spring Security 保护。
- classpath 有 Spring Security **且没有其他 `SecurityFilterChain` bean** 时，**除 `/health` 外的所有 actuator 都由 Spring Boot 自动配置保护**；一旦你定义了自定义 `SecurityFilterChain` bean，自动配置就**退让**，由你完全控制访问规则。

```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    http.securityMatcher(EndpointRequest.toAnyEndpoint());
    http.authorizeHttpRequests((requests) -> requests.anyRequest().hasRole("ENDPOINT_ADMIN"));
    http.httpBasic(withDefaults());
    return http.build();
}
```

- 防火墙后可放开认证：`management.endpoints.web.exposure.include=*` + `requests.anyRequest().permitAll()`。

> [!warning] 自定义 SecurityFilterChain 会覆盖全局
> 上述配置**只作用于 actuator 端点**；由于存在任何 `SecurityFilterChain` bean 时 Spring Boot 安全配置会**完全退让**，你需要**再配置一个** `SecurityFilterChain` bean 来管应用其余部分的规则。

##### Cross Site Request Forgery Protection（p436）

- Spring Boot 依赖 Spring Security 默认配置，**CSRF 保护默认开启** → 需要 POST（`shutdown`、`loggers`）、PUT 或 DELETE 的 actuator 端点在默认安全配置下会返回 **403 (forbidden)**。
- 仅在构建**非浏览器客户端**使用的服务时才建议完全禁用 CSRF 保护。

#### 13.2.4 Configuring Endpoints（p436）

- 端点会**自动缓存**「不带任何参数的读操作」的响应；用 `cache.time-to-live` 配置缓存时长：

```properties
management.endpoint.beans.cache.time-to-live=10s
```

> [!note] `management.endpoint.<name>` 前缀唯一标识被配置的端点。

#### 13.2.5 Hypermedia for Actuator Web Endpoints（p437）

- 添加了带所有端点链接的 **「discovery page」**，默认位于 **`/actuator`**；关闭：`management.endpoints.web.discovery.enabled=false`。
- 配置了自定义 management context path 时，discovery page 会自动从 `/actuator` **移到 management 上下文的根**（如 management 路径为 `/management` 则 discovery page 在 `/management`）。
- management context path 设为 **`/`** 时，discovery page **被禁用**，以防与其他映射冲突。

#### 13.2.6 CORS Support（p437）

- CORS 支持**默认禁用**，只有在设置了 `management.endpoints.web.cors.allowed-origins` 后才启用：

```properties
management.endpoints.web.cors.allowed-origins=https://example.com
management.endpoints.web.cors.allowed-methods=GET,POST
```

#### 13.2.7 Implementing Custom Endpoints（p438）

- 加一个标注 `@Endpoint` 的 `@Bean`，其标注了 `@ReadOperation` / `@WriteOperation` / `@DeleteOperation` 的方法会自动通过 **JMX** 暴露，web 应用中也通过 **HTTP** 暴露。
- HTTP 暴露可用 Jersey、Spring MVC 或 Spring WebFlux；**Jersey 与 Spring MVC 同时可用时用 Spring MVC**。

```java
@ReadOperation
public CustomData getData() {
    return new CustomData("test", 5);
}
```

| 注解 | 用途 |
| --- | --- |
| `@JmxEndpoint` | 仅限 JMX 的技术专用端点 |
| `@WebEndpoint` | 仅通过 HTTP 暴露（不通过 JMX） |
| `@EndpointWebExtension` / `@EndpointJmxExtension` | 为已有端点提供技术专用扩展操作 |
| `@Controller` / `@RestController` | 需要 web 框架特定功能时使用；**代价是无法在 JMX 或用其他 web 框架时可用** |

##### Receiving Input（p439）

- 通过 HTTP 暴露时，参数取自 **URL 查询参数与 JSON 请求体**；通过 JMX 暴露时，参数映射到 **MBean 操作的参数**。
- 参数**默认必填**；用 `@javax.annotation.Nullable` 或 `@org.springframework.lang.Nullable` 标注可变为可选。
- JSON 请求体的每个根属性可映射到端点的一个参数：

```json
{ "name": "test", "counter": 42 }
```

```java
@WriteOperation
public void updateData(String name, int counter) {
    // injects "test" and 42
}
```

> [!warning] 端点签名只能用简单类型
> 因为端点是**技术无关**的，方法签名中只能指定简单类型。**不支持**声明一个 `CustomData` 类型的单参数（即使它有 name 与 counter 属性）。
> 要让输入映射到操作方法参数，Java 实现端点须用 **`-parameters`** 编译，Kotlin 实现须用 **`-java-parameters`** 编译。使用 Spring Boot Gradle 插件、或 Maven + `spring-boot-starter-parent` 时会自动满足。

##### Input Type Conversion（p440）

- 传给端点操作方法的参数会在必要时**自动转换**为所需类型；调用前，通过 JMX 或 HTTP 收到的输入由 `ApplicationConversionService` 实例以及任何带 `@EndpointConverter` 限定的 `Converter` / `GenericConverter` bean 完成转换。

##### Custom Web Endpoints（p440）

自定义 web 端点（以及 web 端点的**请求谓词** request predicates）：

- `@Endpoint`、`@WebEndpoint`、`@EndpointWebExtension` 上的操作自动通过 Jersey / Spring MVC / Spring WebFlux 暴露（Jersey 与 Spring MVC 同时可用时用 **Spring MVC**）。
- **Path**：由端点 ID + web 暴露端点的基础路径决定，**默认基础路径 `/actuator`**（ID 为 `sessions` → `/actuator/sessions`）。用 **`@Selector`** 标注操作方法的一个或多个参数可把该参数作为路径变量加入路径谓词；要捕获所有剩余路径元素，给最后一个参数加 `@Selector(Match=ALL_REMAINING)` 并让其类型可与 `String[]` 转换兼容。

| Operation | HTTP method |
| --- | --- |
| `@ReadOperation` | GET |
| `@WriteOperation` | POST |
| `@DeleteOperation` | DELETE |

- **Consumes**：使用请求体的 `@WriteOperation`（HTTP POST）为 `application/vnd.spring-boot.actuator.v2+json, application/json`；其他操作为空。
- **Produces**：可由注解的 `produces` 属性决定（可选，未用则自动判定）：返回 `void`/`Void` → 空；返回 `org.springframework.core.io.Resource` → `application/octet-stream`；其他 → `application/vnd.spring-boot.actuator.v2+json, application/json`。

##### Web Endpoint Response Status（p441）

| 情形 | 状态码 |
| --- | --- |
| `@ReadOperation` 有返回值 | 200 (OK) |
| `@ReadOperation` 无返回值 | **404 (Not Found)** |
| `@WriteOperation` / `@DeleteOperation` 有返回值 | 200 (OK) |
| `@WriteOperation` / `@DeleteOperation` 无返回值 | 204 (No Content) |
| 缺少必填参数或参数无法转换 | **400 (Bad Request)**，操作方法不会被调用 |
| 返回 `Resource` 的操作 | 自动支持 HTTP range 请求（**Jersey 不支持** range 请求） |

##### Web Endpoint Security（p441）

- web 端点或 web 专用端点扩展上的操作，可接收当前 `java.security.Principal` 或 `org.springframework.boot.actuate.endpoint.SecurityContext` 作为方法参数：前者通常与 `@Nullable` 配合，为已认证/未认证用户提供不同行为；后者用 `isUserInRole(String)` 做授权检查。

###### Servlet Endpoints（p441）
实现标注 `@ServletEndpoint` 且实现 `Supplier<EndpointServlet>` 的类即可把 servlet 暴露为端点；与 servlet 容器集成更深但**牺牲可移植性**，用于把已有 servlet 暴露为端点；新端点应优先用 `@Endpoint` / `@WebEndpoint`。

###### Controller Endpoints（p441）
`@ControllerEndpoint` / `@RestControllerEndpoint` 实现仅由 Spring MVC 或 Spring WebFlux 暴露的端点；用标准注解（`@RequestMapping`、`@GetMapping`）映射方法，**端点 ID 作为路径前缀**；同样牺牲可移植性。

#### 13.2.8 Health Information（p442）

- 健康信息用于检查运行中应用的状态，监控软件常用它在生产系统宕机时告警。
- 暴露的内容取决于 `management.endpoint.health.show-details` 与 `management.endpoint.health.show-components`：

| 值 | 说明 |
| --- | --- |
| `never` | 从不显示详情（**默认值**） |
| `when-authorized` | 仅对授权用户显示；授权角色用 `management.endpoint.health.roles` 配置 |
| `always` | 对所有用户显示 |

- 用户处于端点的一个或多个角色中即为已授权；**端点未配置角色（默认）时，所有已认证用户都被视为已授权**。

> [!warning] 用 `always` 必须放行匿名访问
> 若你给应用加了安全保护又想用 `always`，安全配置必须**同时允许已认证与未认证用户访问 health 端点**。

- 健康信息从 `HealthContributorRegistry` 的内容收集（默认是 `ApplicationContext` 中定义的所有 `HealthContributor` 实例）。

| 概念 | 职责 |
| --- | --- |
| `HealthIndicator` | 提供实际健康信息，含 `Status` |
| `CompositeHealthContributor` | 提供其他 contributor 的组合 |
| `StatusAggregator` | 按有序状态列表排序各 `HealthIndicator` 的状态，**取排序后列表的第一个**作为整体健康状态；若没有 indicator 返回已知状态则用 `UNKNOWN` |

- contributor 共同构成**树形结构**表示整体系统健康；可用 `HealthContributorRegistry` 在运行时注册/注销 health indicator。

##### Auto-configured HealthIndicators（p442）

| Key | 类 | 检查内容 |
| --- | --- | --- |
| `cassandra` | `CassandraDriverHealthIndicator` | Cassandra 数据库是否可用 |
| `couchbase` | `CouchbaseHealthIndicator` | Couchbase 集群是否可用 |
| `db` | `DataSourceHealthIndicator` | 能否获取到 `DataSource` 连接 |
| `diskspace` | `DiskSpaceHealthIndicator` | 磁盘空间是否不足 |
| `elasticsearch` | `ElasticsearchRestHealthIndicator` | Elasticsearch 集群是否可用 |
| `hazelcast` | `HazelcastHealthIndicator` | Hazelcast server 是否可用 |
| `influxdb` | `InfluxDbHealthIndicator` | InfluxDB server 是否可用 |
| `jms` | `JmsHealthIndicator` | JMS broker 是否可用 |
| `ldap` | `LdapHealthIndicator` | LDAP server 是否可用 |
| `mail` | `MailHealthIndicator` | 邮件 server 是否可用 |
| `mongo` | `MongoHealthIndicator` | Mongo 数据库是否可用 |
| `neo4j` | `Neo4jHealthIndicator` | Neo4j 数据库是否可用 |
| `ping` | `PingHealthIndicator` | **始终返回 UP** |
| `rabbit` | `RabbitHealthIndicator` | Rabbit server 是否可用 |
| `redis` | `RedisHealthIndicator` | Redis server 是否可用 |

- 逐个开关：`management.health.<key>.enabled`；全部关闭：`management.health.defaults.enabled`。

**默认不启用的两个 indicator**

| Key | 类 | 说明 |
| --- | --- | --- |
| `livenessstate` | `LivenessStateHealthIndicator` | 暴露「Liveness」应用可用性状态 |
| `readinessstate` | `ReadinessStateHealthIndicator` | 暴露「Readiness」应用可用性状态 |

##### Writing Custom HealthIndicators（p443）

```java
@Component
public class MyHealthIndicator implements HealthIndicator {
    @Override
    public Health health() {
        int errorCode = check();
        if (errorCode != 0) {
            return Health.down().withDetail("Error Code", errorCode).build();
        }
        return Health.up().build();
    }
    private int check() { /* perform some specific health check */ return ...; }
}
```

> [!note] ID 生成规则
> 给定 `HealthIndicator` 的标识符是**去掉 `HealthIndicator` 后缀的 bean 名**（若存在该后缀）。上例中健康信息出现在名为 **`my`** 的条目下。
> 健康指示器通常经 HTTP 调用，必须在连接超时前响应；Spring Boot 会对**响应超过 10 秒**的 indicator 记录警告日志，阈值可用 `management.endpoint.health.logging.slow-indicator-threshold` 配置。

##### 自定义 Status 与状态排序（p445）

- 除预定义 `Status` 类型外，`Health` 可返回代表新系统状态的自定义 `Status`；此时需要提供自定义 `StatusAggregator` 实现，或用 `management.endpoint.health.status.order` 配置默认实现。

```properties
management.endpoint.health.status.order=fatal,down,out-of-service,unknown,up
```

- HTTP 状态码反映整体健康状态：默认 `OUT_OF_SERVICE` 与 `DOWN` 映射到 **503**；未映射的状态（含 `UP`）映射到 200。

> [!warning] 自定义映射会禁用默认映射
> 配置自定义映射会**禁用 `DOWN` 与 `OUT_OF_SERVICE` 的默认映射**。要保留默认映射必须**显式一起配置**：

```properties
management.endpoint.health.status.http-mapping.down=503
management.endpoint.health.status.http-mapping.fatal=503
management.endpoint.health.status.http-mapping.out-of-service=503
```

| Status | Mapping |
| --- | --- |
| `DOWN` | SERVICE_UNAVAILABLE (503) |
| `OUT_OF_SERVICE` | SERVICE_UNAVAILABLE (503) |
| `UP` | 默认无映射 → HTTP 200 |
| `UNKNOWN` | 默认无映射 → HTTP 200 |

- 更强控制：定义自己的 `HttpCodeStatusMapper` bean。

##### Reactive Health Indicators（p446）

- 反应式应用（如 Spring WebFlux）用 `ReactiveHealthContributor` 提供**非阻塞**契约；信息从 `ReactiveHealthContributorRegistry` 收集（默认 `ApplicationContext` 中所有 `HealthContributor` 与 `ReactiveHealthContributor` 实例）。**不检查反应式 API 的常规 `HealthContributor` 会在 elastic scheduler 上执行**。

```java
@Component
public class MyReactiveHealthIndicator implements ReactiveHealthIndicator {
    @Override
    public Mono<Health> health() {
        return doHealthCheck().onErrorResume((exception) ->
            Mono.just(new Health.Builder().down(exception).build()));
    }
    private Mono<Health> doHealthCheck() { /* ... */ return ...; }
}
```

> [!tip] 反应式应用下的注册方式
> 用 `ReactiveHealthContributorRegistry` 在运行时注册/注销；要注册常规 `HealthContributor`，用 `ReactiveHealthContributor#adapt` 包装。想自动处理错误可继承 `AbstractReactiveHealthIndicator`。

###### Auto-configured ReactiveHealthIndicators（p448）
`cassandra`、`couchbase`、`elasticsearch`、`mongo`、`neo4j`、`redis` 六个（对应 `*ReactiveHealthIndicator`）。

> [!note] 反应式指示器会替换常规指示器
> 必要时反应式指示器**替换**常规指示器；任何未被显式处理的 `HealthIndicator` 会被**自动包装**。

##### Health Groups（p448）

- 用 `management.endpoint.health.group.<name>` 指定要 include/exclude 的 health indicator ID 列表创建分组：

```properties
management.endpoint.health.group.custom.include=db
# 或反之：management.endpoint.health.group.custom.exclude=db
```

- 访问 `localhost:8080/actuator/health/custom` 查看结果。
- 默认分组**继承**系统健康的 `StatusAggregator` 与 `HttpCodeStatusMapper` 设置，也可逐组覆盖，还能覆盖 `show-details` 与 `roles`：

```properties
management.endpoint.health.group.custom.show-details=when-authorized
management.endpoint.health.group.custom.roles=admin
management.endpoint.health.group.custom.status.order=fatal,up
management.endpoint.health.group.custom.status.http-mapping.fatal=500
management.endpoint.health.group.custom.status.http-mapping.out-of-service=500
```

- 需要为分组注册自定义 `StatusAggregator` / `HttpCodeStatusMapper` bean 时用 `@Qualifier("groupname")`。
- 分组也可 include/exclude 组合 contributor 的**某个组件**，用全限定名：

```properties
management.endpoint.health.group.custom.include="test/primary"
management.endpoint.health.group.custom.exclude="test/primary/b"
```

（custom 组包含 composite `test` 的组件 `primary`；`primary` 本身也是 composite，其中名为 `b` 的 contributor 被排除。）

- 分组可暴露在**主端口或 management 端口的额外路径**上：

```properties
management.endpoint.health.group.live.additional-path="server:/healthz"
```

> [!warning] 前缀必填 + 路径单段
> 前缀是**强制**的，必须是 `server:`（主服务器端口）或 `management:`（management 端口，若已配置）；路径必须是**单个路径段**。
> 这在 Kubernetes 等云环境很有用：独立 management 端口会让健康检查不可靠——**主应用可能已无法正常工作而健康检查仍成功**。

## DataSource Health（p450）

- DataSource 健康指示器同时显示标准数据源与**路由数据源** bean 的健康；路由数据源的健康包含其每个目标数据源的健康，响应中每个目标以其 **routing key** 命名。
- 不想在输出中包含路由数据源：`management.health.db.ignore-routing-data-sources=true`。

#### 13.2.9 Kubernetes Probes（p450）

- 部署在 Kubernetes 上的应用可用 Container Probes 提供内部状态信息；kubelet 调用这些探针并对结果作出反应。
- Spring Boot 默认管理 **Application Availability State**；在 Kubernetes 环境中，actuator 从 `ApplicationAvailability` 接口收集 “Liveness” 与 “Readiness” 信息，并用于专用指示器 `LivenessStateHealthIndicator` 与 `ReadinessStateHealthIndicator`。
- 它们显示在全局健康端点 `/actuator/health` 上，也通过 health group 作为独立 HTTP Probes 暴露：**`/actuator/health/liveness`** 与 **`/actuator/health/readiness`**。

```yaml
livenessProbe:
  httpGet:
    path: "/actuator/health/liveness"
    port: <actuator-port>
  failureThreshold: ...
  periodSeconds: ...
readinessProbe:
  httpGet:
    path: "/actuator/health/readiness"
    port: <actuator-port>
  failureThreshold: ...
  periodSeconds: ...
```

> [!note] 端口与启用条件
> `<actuator-port>` 应设为 actuator 端点可用的端口，可以是主 web 服务器端口，也可以是设置了 `management.server.port` 时的独立 management 端口。
> 这两个 health group **仅在 Kubernetes 环境中自动启用**；可在任何环境用 `management.endpoint.health.probes.enabled` 启用。

- 启动耗时超过 liveness period 时，Kubernetes 建议用 `startupProbe`；但一般**不一定需要**，因为 `readinessProbe` 在所有启动任务完成前一直失败（应用不会收到流量）。启动很慢时才考虑加 `startupProbe`，防止 Kubernetes 在启动过程中杀掉应用。

> [!warning] 独立 management context 会让探针失真
> actuator 端点部署在**独立 management context** 时，端点不与主应用共享同一套 web 基础设施（端口、连接池、框架组件），**探针可能成功而主应用其实已经不能正常工作**（例如无法接受新连接）。因此建议把 liveness/readiness 组暴露在主服务器端口：
> `management.endpoint.health.probes.add-additional-paths=true` → liveness 在主端口 **`/livez`**、readiness 在 **`/readyz`**。

##### Checking External State With Kubernetes Probes（p451）

- actuator 把 “liveness” 与 “readiness” 探针配置为 Health Group，因此**所有 health group 特性对它们都可用**，可配置额外的 Health Indicator：

```properties
management.endpoint.health.group.readiness.include=readinessState,customCheck
```

> [!warning] liveness 探针绝不能依赖外部系统健康检查
> 若应用的 liveness 状态损坏，Kubernetes 会**重启该应用实例**来「解决」问题。这意味着若外部系统（数据库、Web API、外部缓存）故障，Kubernetes 可能**重启所有实例并造成级联故障**。
> readiness 是否检查外部系统必须由开发者慎重决定——Spring Boot **默认不在这两个组里加入任何额外健康检查**。readiness 为 unready 时 Kubernetes 不向该实例路由流量：不被实例共享的外部系统可以纳入 readiness；应用可有熔断/降级的非关键系统**绝不应**纳入。被所有实例共享的外部系统很常见，你需要权衡：纳入（外部服务宕机时应用整体下线）还是不纳入（在上层用熔断器处理故障）。

> [!note] 全部实例 unready 的后果
> 若应用所有实例都 unready，`type=ClusterIP` 或 `NodePort` 的 Kubernetes Service **不接受任何入站连接**——因为连接都没有，也就**没有 HTTP 错误响应（如 503）**。`type=LoadBalancer` 的 service 是否接受连接取决于 provider；有显式 ingress 的 service 行为取决于实现（ingress 自己决定如何处理下游的 “connection refused”），负载均衡器与 ingress 两种情况下 **HTTP 503 都很可能出现**。应用若用了 Kubernetes autoscaling，它对实例被移出负载均衡器的反应也取决于 autoscaler 配置。

##### Application Lifecycle and Probe States（p453）

- 关键：`AvailabilityState`（**内存中、应用内部状态**）与实际的 probe（**暴露该状态**）**有显著区别**；根据应用生命周期阶段的不同，probe 可能不可用。Spring Boot 在启动与关闭期间发布应用事件，探针监听这些事件并暴露 `AvailabilityState` 信息。

**启动阶段**

| Startup phase | LivenessState | ReadinessState | HTTP server | 说明 |
| --- | --- | --- | --- | --- |
| Starting | BROKEN | REFUSING_TRAFFIC | 未启动 | Kubernetes 检查 liveness 探针，耗时太久就重启应用 |
| Started | CORRECT | REFUSING_TRAFFIC | 拒绝请求 | 应用上下文已刷新；执行启动任务，尚不接收流量 |
| Ready | CORRECT | ACCEPTING_TRAFFIC | 接受请求 | 启动任务完成，应用开始接收流量 |

**关闭阶段**

| Shutdown phase | LivenessState | ReadinessState | HTTP server | 说明 |
| --- | --- | --- | --- | --- |
| Running | CORRECT | ACCEPTING_TRAFFIC | 接受请求 | 已请求关闭 |
| Graceful shutdown | CORRECT | REFUSING_TRAFFIC | 新请求被拒绝 | 若启用优雅关闭，会处理在途请求 |
| Shutdown complete | N/A | N/A | 服务器已关闭 | 应用上下文关闭，应用停止 |

#### 13.2.10 Application Information（p453）

- 应用信息暴露从 `ApplicationContext` 中定义的所有 `InfoContributor` bean 收集的各种信息；Spring Boot 自带若干自动配置的 `InfoContributor`，也可自定义。

##### Auto-configured InfoContributors（p454）

| ID | 类 | 说明 | 前提 |
| --- | --- | --- | --- |
| `build` | `BuildInfoContributor` | 暴露构建信息 | 存在 `META-INF/build-info.properties` 资源 |
| `env` | `EnvironmentInfoContributor` | 暴露 `Environment` 中名称以 `info.` 开头的任意属性 | 无 |
| `git` | `GitInfoContributor` | 暴露 git 信息 | 存在 `git.properties` 资源 |
| `java` | `JavaInfoContributor` | 暴露 Java 运行时信息 | 无 |
| `os` | `OsInfoContributor` | 暴露操作系统信息 | 无 |

- 单个 contributor 由 `management.info.<id>.enabled` 控制，**不同 contributor 默认值不同**（取决于前提与信息性质）：
  - **默认禁用**：`env`、`java`、`os`（无前提表明应启用）→ 置 `true` 启用；
  - **默认启用**：`build`、`git` → 置 `false` 禁用；也可用 `management.info.defaults.enabled=false` 一次性禁用所有默认启用的。

##### Custom Application Information（p454）

- 启用 `env` contributor 后，可用 `info.*` Spring 属性定制：`info` 键下的所有 `Environment` 属性自动暴露。

```properties
info.app.encoding=UTF-8
info.app.java.source=11
info.app.java.target=11
```

> [!tip] 构建期展开而非硬编码
> Maven 下可写成 `info.app.encoding=@project.build.sourceEncoding@`、`info.app.java.source=@java.version@`、`info.app.java.target=@java.version@`。

##### Git Commit Information（p455）

- 存在 `GitProperties` bean（classpath 根有 `git.properties` 时自动配置）即可发布构建时 git 仓库状态。
- 默认暴露 `git.branch`、`git.commit.id`、`git.commit.time`（若存在）；不想暴露需在 `git.properties` 中排除；要显示完整 git 信息用 `management.info.git.mode=full`；彻底关闭用 `management.info.git.enabled=false`。

###### Build Information（p456）
classpath 有 `META-INF/build-info.properties` 时 `BuildProperties` bean 可用，info 端点发布构建信息（Maven/Gradle 插件都可生成该文件）。
###### Java Information（p456）

info 端点发布 **Java 运行时环境**信息（详见 `JavaInfo`）。

###### OS Information（p456）

info 端点发布**操作系统**信息（详见 `OsInfo`）。

##### Writing Custom InfoContributors（p456）

```java
@Component
public class MyInfoContributor implements InfoContributor {
    @Override
    public void contribute(Info.Builder builder) {
        builder.withDetail("example", Collections.singletonMap("key", "value"));
    }
}
```

响应中会多出：`{ "example": { "key": "value" } }`

### 13.3 Monitoring and Management Over HTTP（p457）

- 开发 web 应用时，Actuator 自动配置所有**已启用**端点通过 HTTP 暴露；默认约定是**端点 ID + `/actuator` 前缀**（health → `/actuator/health`）。
- 原生支持 Spring MVC、Spring WebFlux、Jersey；**Jersey 与 Spring MVC 同时可用时用 Spring MVC**。

> [!note] Jackson 是必需依赖
> 要获得 API 文档所述的正确 JSON 响应，**Jackson 是必需依赖**。

#### 13.3.1 Customizing the Management Endpoint Paths（p458）

- `management.endpoints.web.base-path=/manage` → 端点从 `/actuator/{id}` 变为 `/manage/{id}`。

> [!warning] base-path 的相对基准
> 除非 management 端口被配置为用不同 HTTP 端口暴露端点，`management.endpoints.web.base-path` 是**相对**于 `server.servlet.context-path`（servlet web 应用）或 `spring.webflux.base-path`（反应式 web 应用）的；若配置了 `management.server.port`，则相对于 `management.server.base-path`。

- 把单个端点映射到不同路径用 `management.endpoints.web.path-mapping`（把 `/actuator/health` 重映射到 `/healthcheck`）：

```properties
management.endpoints.web.base-path=/
management.endpoints.web.path-mapping.health=healthcheck
```

#### 13.3.2 Customizing the Management Server Port（p459）

- 基于云的部署用默认 HTTP 端口是合理选择；自有数据中心可换端口：`management.server.port=8081`。

> [!note] Cloud Foundry 端口限制
> 在 Cloud Foundry 上，应用默认**只在 8080 端口**接收 HTTP 与 TCP 路由请求；要用自定义 management 端口，必须显式配置应用路由把流量转发到该端口。

#### 13.3.3 Configuring Management-specific SSL（p459）

- 使用自定义端口时可用 `management.server.ssl.*` 给 management server 配独立 SSL → 主应用 HTTPS、management HTTP：

```properties
server.port=8443
server.ssl.enabled=true
server.ssl.key-store=classpath:store.jks
server.ssl.key-password=secret
management.server.port=8080
management.server.ssl.enabled=false
```

- 也可两者都用 SSL 但用不同 key store：`server.ssl.key-store=classpath:main.jks` + `management.server.ssl.key-store=classpath:management.jks`。

#### 13.3.4 Customizing the Management Server Address（p461）

- `management.server.address` 定制 management 端点可用地址（只监听内网/运维网或仅本机）。

> [!warning] 换地址的前提是换端口
> **只有当端口与主服务器端口不同时**，才能监听不同地址。

```properties
management.server.port=8081
management.server.address=127.0.0.1
```

#### 13.3.5 Disabling HTTP Endpoints（p461）

- 设 `management.server.port=-1`，或 `management.endpoints.web.exposure.exclude=*`。

### 13.4 Monitoring and Management over JMX（p462）

- JMX 提供标准监控管理机制；**默认不启用**，设 `spring.jmx.enabled=true` 打开。
- Spring Boot 把最合适的 `MBeanServer` 暴露为 ID 为 **`mbeanServer`** 的 bean；标注了 Spring JMX 注解（`@ManagedResource`、`@ManagedAttribute`、`@ManagedOperation`）的 bean 都会暴露到它上面。
- 平台提供标准 `MBeanServer` 时用它，必要时回退到 VM `MBeanServer`，都不行则新建一个（详见 `JmxAutoConfiguration`）。
- 默认把 management 端点作为 JMX MBean 暴露在 **`org.springframework.boot`** domain 下；完全控制注册可注册自己的 `EndpointObjectNameFactory` 实现。

#### 13.4.1 Customizing MBean Names（p462）

- MBean 名通常由端点 ID 生成：health → `org.springframework.boot:type=Endpoint,name=Health`。
- 多个 `ApplicationContext` 时名字可能冲突 → `spring.jmx.unique-names=true` 保证唯一。
- 定制 JMX domain：`management.endpoints.jmx.domain=com.example.myapp`。

#### 13.4.2 Disabling JMX Endpoints（p463）

- `management.endpoints.jmx.exposure.exclude=*`。

### 13.5 Observability（p463）

- 可观测性 = 从外部观察运行中系统内部状态的能力，由**三根支柱**组成：**logging、metrics、traces**。
- metrics 与 traces 使用 **Micrometer Observation**；创建自己的 observation 需注入 `ObservationRegistry`：

```java
@Component
public class MyCustomObservation {
    private final ObservationRegistry observationRegistry;
    public MyCustomObservation(ObservationRegistry observationRegistry) {
        this.observationRegistry = observationRegistry;
    }
    public void doSomething() {
        Observation.createNotStarted("doSomething", this.observationRegistry)
                .lowCardinalityKeyValue("locale", "en-US")
                .highCardinalityKeyValue("userId", "42")
                .observe(() -> {
                    // Execute business logic here
                });
    }
}
```

> [!note] 低基数 vs 高基数
> **low cardinality** 标签会同时加入 metrics 与 traces；**high cardinality** 标签**只加入 traces**。
> `ObservationPredicate`、`GlobalObservationConvention`、`ObservationHandler` 类型的 bean 会自动注册到 `ObservationRegistry`；还可注册任意数量 `ObservationRegistryCustomizer` bean 做进一步配置。
> JDBC 与 R2DBC 的可观测性由**独立项目**提供：JDBC 用 Datasource Micrometer 项目的 Spring Boot starter（JDBC 操作被调用时自动创建 observation）；R2DBC 用 Spring Boot Auto Configuration for R2DBC Observation。

### 13.6 Loggers（p464）

- Spring Boot Actuator 可在运行时**查看并配置**应用的日志级别：可看整个列表或单个 logger 的配置（= 显式配置的级别 + 日志框架给它的**生效级别**）。
- 级别取值：`TRACE`、`DEBUG`、`INFO`、`WARN`、`ERROR`、`FATAL`、`OFF`、`null`（`null` 表示**没有显式配置**）。

#### 13.6.1 Configure a Logger（p465）

- 向资源 URI **POST** 一个部分实体：

```json
{ "configuredLevel": "DEBUG" }
```

> [!tip] 重置级别
> 传 `configuredLevel: null` 即可「重置」该 logger 的特定级别，改用默认配置。

### 13.7 Metrics（p465）

- Spring Boot Actuator 为 **Micrometer**（应用指标门面）提供依赖管理与自动配置，支持的监控系统：AppOptics、Atlas、Datadog、Dynatrace、Elastic、Ganglia、Graphite、Humio、Influx、JMX、KairosDB、New Relic、OpenTelemetry、Prometheus、SignalFx、Simple (in-memory)、Stackdriver、StatsD、Wavefront。

#### 13.7.1 Getting started（p466）

- Spring Boot 自动配置一个 **composite `MeterRegistry`**，并为 classpath 上找到的每个受支持实现各添加一个 registry。只要运行时 classpath 有 `micrometer-registry-{system}` 依赖就足够。
- 禁用某个 registry（即使实现还在 classpath 上）：`management.datadog.metrics.export.enabled=false`。
- 禁用所有 registry（除被 registry 专属属性显式启用的）：`management.defaults.metrics.export.enabled=false`。
- 默认还会把自动配置的 registry 加入 `Metrics` 类上的全局静态 composite registry；关闭：`management.metrics.use-global-registry=false`。
- 可注册任意数量 `MeterRegistryCustomizer` bean 在任何 meter 注册前进一步配置（如打公共 tag）；**泛型具体化即可只作用于特定 registry 实现**（`MeterRegistryCustomizer<GraphiteMeterRegistry>` 改命名约定）。

```java
@Bean
public MeterRegistryCustomizer<MeterRegistry> metricsCommonTags() {
    return (registry) -> registry.config().commonTags("region", "us-east-1");
}
```

#### 13.7.2 Supported Monitoring Systems（p469）

逐个看各受支持监控系统的**默认行为**与**关键属性**。

##### AppOptics（p469）

默认**周期性推送**到 `api.appoptics.com/v1/measurements`；导出到 SaaS AppOptics **必须提供 API token**。

```properties
management.appoptics.metrics.export.api-token=YOUR_TOKEN
```

##### Atlas（p470）

默认导出到**本机**运行的 Atlas；可指定服务器位置。

```properties
management.atlas.metrics.export.uri=https://atlas.example.com:7101/api/v1/publish
```

##### Datadog（p470）

Datadog registry **周期性推送**到 datadoghq，**必须提供 API key**。

```properties
management.datadog.metrics.export.api-key=YOUR_KEY
```

- 额外提供 **application key**（可选）时会一并导出 meter 描述、类型、base unit 等元数据：
  `management.datadog.metrics.export.application-key=YOUR_APPLICATION_KEY`
- 默认发往**美国站点** `api.datadoghq.com`；其它站点或要走代理 → `management.datadog.metrics.export.uri=https://api.datadoghq.eu`
- 发送间隔：`management.datadog.metrics.export.step=30s`

##### Dynatrace（p471）

Dynatrace 提供**两个 metrics ingest API**，Micrometer 都实现了：

- Micrometer 实现了 Dynatrace 的两个 metrics ingest API；`v1` 命名空间属性只作用于 Timeseries v1 API，`v2` 命名空间只作用于 Metrics v2 API；**同一时间只能导出到 v1 或 v2 之一，优先 v2**。若在 v1 命名空间设置了 `device-id`（v1 必需、v2 不用），则导出到 v1 端点；否则假定 v2。

**v2 API 两种用法**

1. **自动配置**（默认，除依赖 `io.micrometer:micrometer-registry-dynatrace` 外无需特殊设置）：
   - 本地 OneAgent：主机上运行 OneAgent 时自动导出到**本地 OneAgent ingest 端点**，由其转发到 Dynatrace 后端；
   - Dynatrace Kubernetes Operator：装有 Operator 的 Kubernetes 中，registry 自动从 operator 取 endpoint URI 与 API token。
2. **手动配置**：需 Metrics v2 API 端点 + API token（token 必须有 **`metrics.ingest`（“Ingest metrics”）权限**，建议把 token 范围限定为这一种权限）；**确保端点 URI 含路径**。

```properties
management.dynatrace.metrics.export.uri=https://example.live.dynatrace.com/api/v2/metrics/ingest
management.dynatrace.metrics.export.api-token=YOUR_TOKEN
```

- Metrics API v2 ingest 端点 URL 因部署方式而异：SaaS → `https://{your-environment-id}.live.dynatrace.com/api/v2/metrics/ingest`；Managed → `https://{your-domain}/e/{your-environment-id}/api/v2/metrics/ingest`。

##### v2 可选特性（p473）

| 特性 | 属性 |
| --- | --- |
| Metric key 前缀 | `…export.v2.metric-key-prefix` |
| 用 Dynatrace 元数据丰富指标 | `…export.v2.enrich-with-dynatrace-metadata=true`（有 OneAgent/Operator 时附加主机、进程、pod 等元数据） |
| 默认维度 | `…export.v2.default-dimensions.key1=value1`（Micrometer 中相同 key 的 tag 会**覆盖**默认维度） |
| 使用 Dynatrace Summary instruments | `…export.v2.use-dynatrace-summary-instruments=true`（默认 `true`） |

> [!note] Summary instruments 开关的来历
> 某些情况下 Micrometer Dynatrace registry 创建的指标被拒绝，Micrometer **1.9.x** 通过引入 Dynatrace 专用 summary instruments 修复了该问题。把这个开关设为 `false` 会强制回退到 1.9.x 之前的默认行为，**只应在从 Micrometer 1.8.x 迁移到 1.9.x 遇到问题时使用**。

- 也可以不指定 URI 与 API token（此时使用自动配置的端点），只配上面那些 v2 属性。

##### v1 API (Legacy)（p474）

```properties
management.dynatrace.metrics.export.uri=https://{your-environment-id}.live.dynatrace.com
management.dynatrace.metrics.export.api-token=YOUR_TOKEN
management.dynatrace.metrics.export.v1.device-id=YOUR_DEVICE_ID
```

> [!warning] v1 的 URI 不带路径
> 对 v1 API，必须指定**不含路径**的基础环境 URI，v1 端点路径会自动追加。

###### Version-independent Settings（p474）

导出间隔默认 **60s**，用 `management.dynatrace.metrics.export.step=30s` 改为 30 秒。

##### Elastic（p474）

默认导出到**本机** Elastic；用 `host` 指定服务器（**注意是 `host` 不是 `uri`**）。

```properties
management.elastic.metrics.export.host=https://elastic.example.com:8086
```

##### Ganglia（p475）

默认导出到**本机** Ganglia；可指定 host 与 port（默认 `9649`）。

```properties
management.ganglia.metrics.export.host=ganglia.example.com
management.ganglia.metrics.export.port=9649
```

##### Graphite（p475）

默认导出到**本机** Graphite；可指定 host 与 port（默认 `9004`）。

```properties
management.graphite.metrics.export.host=graphite.example.com
management.graphite.metrics.export.port=9004
```

> [!tip] Graphite / JMX 的层级名映射
> Micrometer 为二者都提供了默认 `HierarchicalNameMapper`（把**维度化的 meter ID** 映射为**扁平层级名**）。要接管该行为，自己定义 `GraphiteMeterRegistry` / `JmxMeterRegistry` 并提供自己的 `HierarchicalNameMapper`；除非你自定义，否则会自动提供 `GraphiteConfig`/`JmxConfig` 与 `Clock` bean。

##### Humio（p477）

Humio registry **周期性推送**到 `cloud.humio.com`，需 API token；还**应配置 tags 来标识数据源**。

```properties
management.humio.metrics.export.api-token=YOUR_TOKEN
management.humio.metrics.export.tags.alpha=a
management.humio.metrics.export.tags.bravo=b
```

##### Influx（p478）

默认导出到**本机 Influx v1** 实例；导出到 **InfluxDB v2** 需另外配置 org、bucket 与认证 token。

```properties
management.influx.metrics.export.uri=https://influx.example.com:8086
```

##### JMX（p478）

Micrometer 提供到 JMX 的**层级映射**（ metrics 以 MBean 形式暴露）。默认导出到 **`metrics` JMX domain**：

```properties
management.jmx.metrics.export.domain=com.example.app.metrics
```

##### KairosDB（p480）

默认导出到**本机** KairosDB；可指定 ingest URI。

```properties
management.kairos.metrics.export.uri=https://kairosdb.example.com:8080/api/v1/datapoints
```
##### New Relic（p480）

```properties
management.newrelic.metrics.export.api-key=YOUR_KEY
management.newrelic.metrics.export.account-id=YOUR_ACCOUNT_ID
management.newrelic.metrics.export.step=30s
```

- 默认通过 **REST 调用**发布指标；classpath 上有 Java Agent API 时可改用 `management.newrelic.metrics.export.client-provider-type=insights-agent`；完全控制则定义自己的 `NewRelicClientProvider` bean。

##### OpenTelemetry（p482）
默认导出到本机 OpenTelemetry；`management.otlp.metrics.export.url=https://otlp.example.com:4318/v1/metrics`。

##### Prometheus（p482）

- Prometheus 期望**抓取/轮询**各个应用实例；Spring Boot 在 **`/actuator/prometheus`** 提供端点以合适的格式呈现 scrape。

> [!note] 端点默认不可用
> 该端点**默认不可用，必须暴露**（见 13.2.2 exposing endpoints）。

```yaml
scrape_configs:
  - job_name: "spring"
    metrics_path: "/actuator/prometheus"
    static_configs:
      - targets: ["HOST:PORT"]
```

- 支持 **Prometheus Exemplars**：需要存在 `SpanContextSupplier` bean（用 Micrometer Tracing 时会自动配置）。该特性**必须在 Prometheus 侧显式启用**，且**仅支持 OpenMetrics 格式**。
- 对存活时间不足以被抓取的**临时/批处理任务**，可用 Prometheus Pushgateway：加依赖 `io.prometheus:simpleclient_pushgateway`，并设 `management.prometheus.metrics.export.pushgateway.enabled=true` → 自动配置 `PrometheusPushGatewayManager` bean；用 `management.prometheus.metrics.export.pushgateway.*` 调优，或提供自己的 `PrometheusPushGatewayManager` bean 做高级配置。

###### SignalFx（p483）
`management.signalfx.metrics.export.access-token=YOUR_ACCESS_TOKEN`、`…step=30s`。

###### Simple（p483）
Micrometer 自带的**内存后端**，在未配置任何其他 registry 时**自动作为回退**，让你能在 metrics 端点看到收集到哪些指标；一旦使用任何其他后端，它就**自动禁用**；也可显式禁用 `management.simple.metrics.export.enabled=false`。

###### Stackdriver（p484）
`management.stackdriver.metrics.export.project-id=my-project`、`…step=30s`。

###### StatsD（p484）
**通过 UDP 主动推送**；默认本机 agent。

```properties
management.statsd.metrics.export.host=statsd.example.com
management.statsd.metrics.export.port=9125
management.statsd.metrics.export.protocol=udp
management.statsd.metrics.export.flavor=etsy   # 默认 Datadog
```

###### Wavefront（p485）
直接导出需 `management.wavefront.api-token=YOUR_API_TOKEN`；用 sidecar 或内部代理转发则用 `management.wavefront.uri=proxy://localhost:2878`。

> [!note] 发布到 Wavefront proxy 时 host **必须**是 `proxy://HOST:PORT` 格式；间隔用 `management.wavefront.metrics.export.step=30s`。

#### 13.7.3 Supported Metrics and Meters（p486）

Spring Boot 为大量技术提供自动 meter 注册，大多数情况下默认值即可产出合理指标。

下面按类别逐个列出（保留原表的核心事实）。

##### JVM Metrics（p486）

前缀 **`jvm.`**。内容：各种**内存与缓冲池**详情、**GC** 相关统计、**线程利用率**、**已加载/卸载类的数量**、**JVM 版本信息**、**JIT 编译时间**。

##### System Metrics（p487）

前缀 **`system.`、`process.`、`disk.`**。内容：**CPU 指标**、**文件描述符指标**、**uptime 指标**（应用已运行时长 + 绝对启动时间的 fixed gauge）、**可用磁盘空间**。

##### Application Startup Metrics（p487）

- `application.started.time`：启动耗时。
- `application.ready.time`：到**可服务请求**为止的耗时。
- 二者都**按应用类的全限定名打 tag**。

##### Logger Metrics（p487）

前缀 **`log4j2.events.`、`logback.events.`** —— 暴露 **Logback 与 Log4J2 的事件**指标。

##### Task Execution and Scheduling Metrics（p487）

- 为**所有可用**的 `ThreadPoolTaskExecutor` 与 `ThreadPoolTaskScheduler` bean 自动注册指标（前提：底层 `ThreadPoolExecutor` 可用）。
- **按执行器名打 tag**（执行器名源自 bean 名）。

##### Spring MVC Metrics（p487）

meter 名 **`http.server.requests`**（改名用 `management.observations.http.server.requests.name`）。

##### Spring WebFlux Metrics（p488）

同样是 **`http.server.requests`**；改名用同一个属性 `management.observations.http.server.requests.name`。

##### Jersey Server Metrics（p489）

同样 **`http.server.requests`**；要定制 tag 可提供 **`JerseyTagsProvider`** bean。

##### HTTP Client Metrics（p489）

meter 名 **`http.client.requests`**（改名用 `management.observations.http.client.requests.name`）。

- 覆盖 `RestTemplate`（前提是**用 `RestTemplateBuilder` 创建**）与 `WebClient`（前提是**用 `WebClient.Builder` 创建**）。
- 也可手工应用 **`ObservationRestTemplateCustomizer`** / **`ObservationWebClientCustomizer`**。

##### Tomcat Metrics（p490）

前缀 **`tomcat.`** —— **仅当 MBeanRegistry 启用时**才有；默认禁用，用 `server.tomcat.mbeanregistry.enabled=true` 打开。

##### Cache Metrics（p490）

前缀 **`cache.`** —— 启动时**所有可用 `Cache` 实例**。

- 支持的库：Cache2k、Caffeine、Hazelcast、任何兼容 **JCache (JSR-107)** 的实现、Redis。
- **按缓存名与 CacheManager 名打 tag**（CacheManager 名源自 bean 名）。

##### DataSource Metrics（p491）

前缀 **`jdbc.connections.`**（Hikari 另有 **`hikaricp.`**）。

- gauge：连接池当前 **active / idle / max allowed / min allowed**。
- **按 DataSource 名打 tag**（名字由 bean 名推导）；Hikari 指标**按池名**打 tag（可用 `spring.datasource.name` 控制）。

##### Hibernate Metrics（p492）

前缀 **`hibernate.`** —— 两个前提：① classpath 上有 `org.hibernate.orm:hibernate-micrometer`；② `EntityManagerFactory` **启用了统计**（`spring.jpa.properties[hibernate.generate_statistics]=true`）。

##### Spring Data Repository Metrics（p492）

meter 名 **`spring.data.repository.invocations`**。

- 改名：`management.metrics.data.repository.metric-name`。
- 支持在 Repository 方法上加 `io.micrometer.core.annotation.@Timed`。
- 不想记录**所有**调用：设 `management.metrics.data.repository.autotime.enabled=false`，然后只靠 `@Timed` 精确控制。

##### RabbitMQ Metrics（p493）

meter 名 **`rabbitmq`** —— 覆盖所有可用的 RabbitMQ **connection factory**。

##### Spring Integration Metrics（p493）

前缀 **`spring.integration.`** —— 只要**有 `MeterRegistry` bean 就自动提供**。

##### Kafka Metrics（p493）

为自动配置的 consumer / producer factory 注册 **`MicrometerConsumerListener`** / **`MicrometerProducerListener`**；为 `StreamsBuilderFactoryBean` 注册 **`KafkaStreamsMicrometerListener`**。

##### Jetty Metrics（p496）

提供 **`JettyServerThreadPoolMetrics`** 与 **`JettyConnectionMetrics`**；当 `server.ssl.enabled=true` 时还有 **`JettySslHandshakeMetrics`**。

##### @Timed Annotation Support（p496）

在 Spring Boot 未直接支持的地方（自己的组件方法等）使用 `@Timed`，参考 Micrometer 文档。

##### Redis Metrics（p496）

为自动配置的 `LettuceConnectionFactory` 注册 **`MicrometerCommandLatencyRecorder`**（命令时延）。

**HTTP 请求 tag（MVC / WebFlux / Jersey 通用）**

| Tag | 说明 |
| --- | --- |
| `exception` | 处理请求时抛出的异常的简单类名 |
| `method` | 请求方法（如 GET、POST） |
| `outcome` | 基于响应状态码的结果：1xx=INFORMATIONAL、2xx=SUCCESS、3xx=REDIRECTION、4xx=CLIENT_ERROR、5xx=SERVER_ERROR |
| `status` | 响应的 HTTP 状态码（如 200、500） |
| `uri` | 变量替换前的 URI 模板（如 `/api/person/{id}`） |

- 想**追加**默认 tag：提供继承 `DefaultServerRequestObservationConvention` 的 `@Bean`（MVC 用 `org.springframework.http.server.observation` 包，WebFlux 用 `org.springframework.http.server.reactive.observation` 包）；想**替换**默认 tag：提供实现 `ServerRequestObservationConvention` 的 `@Bean`。

> [!tip] 异常未被记录为 tag 的情形
> 某些情况下 web controller / handler function 中**已处理的异常不会**被记录为请求指标 tag；应用可选择**把已处理异常设为请求属性**来记录它们。
> 默认处理所有请求；要定制过滤器，提供实现 `FilterRegistrationBean<WebMvcMetricsFilter>` 的 `@Bean`。

**HTTP client tag**：`clientName`（URI 的 host 部分）、`method`、`outcome`（1xx–5xx 同上，否则 `UNKNOWN`）、`status`（可用时为状态码，I/O 问题为 `IO_ERROR`，否则 `CLIENT_ERROR`）、`uri`。
定制 tag：`RestTemplate` 用 `org.springframework.http.client.observation` 包的 `ClientRequestObservationConvention`；`WebClient` 用 `org.springframework.web.reactive.function.client` 包的同名接口。

##### Spring GraphQL Metrics（p491）

| meter | 类型 | tag |
| --- | --- | --- |
| `graphql.request` | timer | `outcome`：`SUCCESS` / `ERROR` |
| `graphql.datafetcher` | timer | `path`（如 `Query.project`）、`outcome`（`SUCCESS` / `ERROR`） |
| `graphql.request.datafetch.count` | distribution summary | 统计非 trivial 的 data fetcher 调用次数，用于**发现 “N+1” 数据获取问题**并考虑 batch loading |
| `graphql.error` | counter | `errorType`（如 `DataFetchingException`）、`errorPath`（如 `$.project`） |

> [!warning] 语料在此处有缺字
> 原文关于 `graphql.request.datafetch.count` 的句子在抽取中被截断（"counts the number of non-trivia… ma More options are available for…"），distribution 相关配置项名称已残缺，**此处未做补全**。

##### Cache Metrics 补充（p490）

> [!note] 只有启动时配置的缓存会被绑定
> **只有启动时配置的缓存**才会绑定到 registry；启动后动态创建或以编程方式创建的缓存需要**显式注册**，可用 `CacheMetricsRegistrar` bean 简化该过程。

###### Spring Data Repository tag（p492）
`repository`（源 Repository 的简单类名）、`method`（被调用的 Repository 方法名）、`state`（结果状态：`SUCCESS` / `ERROR` / `CANCELED` / `RUNNING`）、`exception`（抛出的异常的简单类名）。替换默认 tag：提供实现 `RepositoryTagsProvider` 的 `@Bean`。

> [!note] `@Timed(longTask = true)`
> 会为该方法启用 **long task timer**；long task timer 需要**单独的 metric 名**，且可与 short task timer 叠加。

##### MongoDB Metrics（p493）

*Command Metrics*：为自动配置的 `MongoClient` 注册 `MongoMetricsCommandListener`；每个发往底层驱动的命令创建 `mongodb.driver.commands` timer，tag 为 `command`、`cluster.id`、`server.address`、`status`（`SUCCESS` / `FAILED`）。替换 tag：定义 `MongoCommandTagsProvider` bean；禁用：`management.metrics.mongo.command.enabled=false`。

*Connection Pool Metrics*：注册 `MongoMetricsConnectionPoolListener`，创建三个 gauge：

| gauge | 含义 |
| --- | --- |
| `mongodb.driver.pool.size` | 连接池当前大小（含 idle 与 in-use） |
| `mongodb.driver.pool.checkedout` | 当前正在使用的连接数 |
| `mongodb.driver.pool.waitqueuesize` | 等待从池获取连接的等待队列当前大小 |

tag 为 `cluster.id`、`server.address`；替换 tag 定义 `MongoConnectionPoolTagsProvider` bean；禁用：`management.metrics.mongo.connectionpool.enabled=false`。

###### @Timed Annotation Support（p496）
在 Spring Boot 未直接支持的地方使用 `@Timed`，参考 Micrometer 文档。

#### 13.7.4 Registering Custom Metrics（p497）

```java
@Component
public class MyBean {
    private final Dictionary dictionary;
    public MyBean(MeterRegistry registry) {
        this.dictionary = Dictionary.load();
        registry.gauge("dictionary.size", Tags.empty(), this.dictionary.getWords().size());
    }
}
```

- 若指标依赖其他 bean，**推荐使用 `MeterBinder`** 注册：

```java
@Bean
public MeterBinder queueSize(Queue queue) {
    return (registry) -> Gauge.builder("queueSize", queue::size).register(registry);
}
```

> [!tip] 为什么用 MeterBinder
> 使用 `MeterBinder` 能确保**建立正确的依赖关系**，并保证在取指标值时该 bean 可用；当你发现需要在多个组件/应用中反复埋点同一组指标时，它也很有用。
> 默认所有 `MeterBinder` bean 的指标都会自动绑定到 Spring 管理的 `MeterRegistry`。

#### 13.7.5 Customizing Individual Metrics（p498）

- 需要对特定 `Meter` 实例应用定制时用 `io.micrometer.core.instrument.config.MeterFilter`：

```java
@Bean
public MeterFilter renameRegionTagMeterFilter() {
    return MeterFilter.renameTag("com.example", "mytag.region", "mytag.area");
}
```

> [!warning] 必须用 Spring 管理的 registry
> 默认所有 `MeterFilter` bean 自动绑定到 Spring 管理的 `MeterRegistry`。**一定要用 Spring 管理的 `MeterRegistry` 注册指标，不要用 `Metrics` 上的任何静态方法**——后者用的是**非 Spring 管理的全局 registry**。

##### Common Tags（p499）
用于对运行环境做维度下钻（host、instance、region、stack 等），应用于所有 meter：

```properties
management.metrics.tags.region=us-east-1
management.metrics.tags.stack=prod
```

> [!note] Graphite 用户注意
> 若使用 Graphite，**common tag 的顺序很重要**；用这种方式无法保证顺序，建议 Graphite 用户改为定义自定义 `MeterFilter`。

##### Per-meter Properties（p500）
除 `MeterFilter` bean 外，还可用属性对 meter 做有限定制，由 Spring Boot 的 `PropertiesMeterFilter` 应用于**以给定名字开头**的所有 meter ID。

```properties
management.metrics.enable.example.remote=false
```

| 属性 | 说明 |
| --- | --- |
| `management.metrics.enable` | 是否接受具有某些 ID 的 meter；不被接受的 meter 会从 `MeterRegistry` 中被过滤掉 |
| `management.metrics.distribution.percentiles-histogram` | 是否发布适合计算**可聚合（跨维度）**百分位近似的直方图 |
| `management.metrics.distribution.minimum-expected-value` / `maximum-expected-value` | **通过夹紧期望值范围**来发布更少的直方图桶 |
| `management.metrics.distribution.percentiles` | 发布在**应用内**计算出的百分位值 |
| `management.metrics.distribution.expiry` / `buffer-length` | 通过在环形缓冲区中累积样本（可配置过期与缓冲长度）**给近期样本更大权重** |
| `management.metrics.distribution.slo` | 发布由**服务级别目标（SLO）**定义桶的累积直方图 |

#### 13.7.6 Metrics Endpoint（p501）

- metrics 端点用于诊断性检查应用收集到的指标；**默认不可用，必须暴露**。
- 访问 `/actuator/metrics` 显示可用 meter 名列表；把名字作为 selector 下钻，如 `/actuator/metrics/jvm.memory.max`。

> [!tip] selector 用代码里的名字
> 此处使用的名字应**与代码中的名字一致**，而不是被监控系统命名约定规范化后的名字。例如 `jvm.memory.max` 在 Prometheus 中因 snake_case 约定显示为 `jvm_memory_max`，但在 metrics 端点检查时**仍应**用 `jvm.memory.max`。
> 可在 URL 末尾加任意数量 `tag=KEY:VALUE` 查询参数做维度下钻：`/actuator/metrics/jvm.memory.max?tag=area:nonheap`；再叠加 `&tag=id:Metaspace` 只看 Metaspace。报告的测量值是**所有匹配 meter 名与 tag 的 meter 的统计量之和**。

#### 13.7.7 Integration with Micrometer Observation（p502）

- `DefaultMeterObservationHandler` 自动注册到 `ObservationRegistry`，为**每个已完成的 observation** 创建指标。

### 13.8 Tracing（p502）

- Spring Boot Actuator 为 **Micrometer Tracing**（流行 tracer 库的门面）提供依赖管理与自动配置。

#### 13.8.1 Supported Tracers（p502）

Spring Boot 为 **Micrometer Tracing** 提供依赖管理与自动配置，实际落地要按「**tracer 桥接 + 上报器**」两个坐标组合来选依赖：

##### OpenTelemetry With Zipkin（p504）

- `io.micrometer:micrometer-tracing-bridge-otel` —— 把 Micrometer Observation API **桥接到 OpenTelemetry**。
- `io.opentelemetry:opentelemetry-exporter-zipkin` —— 把 trace **上报到 Zipkin**。

##### OpenTelemetry With Wavefront（p504）

- `io.micrometer:micrometer-tracing-bridge-otel` —— 桥接到 OpenTelemetry。
- `io.micrometer:micrometer-tracing-reporter-wavefront` —— 上报到 **Wavefront**。

##### OpenZipkin Brave With Zipkin（p504）

- `io.micrometer:micrometer-tracing-bridge-brave` —— 把 Micrometer Observation API **桥接到 Brave**。
- `io.zipkin.reporter2:zipkin-reporter-brave` —— 上报到 Zipkin。

> [!warning] 非 MVC / WebFlux 项目要再加一个依赖
> 如果你的项目**不使用 Spring MVC 或 Spring WebFlux**，还需要 `io.zipkin.reporter2:zipkin-sender-urlconnection`。

##### OpenZipkin Brave With Wavefront（p505）

- `io.micrometer:micrometer-tracing-bridge-brave` —— 桥接到 Brave。
- `io.micrometer:micrometer-tracing-reporter-wavefront` —— 上报到 Wavefront。

#### 13.8.2 Getting Started（p502）

示例应用（Hello World，含一条 logger 语句）：

```java
@RestController
@SpringBootApplication
public class MyApplication {
    private static final Log logger = LogFactory.getLog(MyApplication.class);
    @RequestMapping("/")
    String home() {
        logger.info("home() has been called");
        return "Hello World!";
    }
    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
    }
}
```

**依赖**：`org.springframework.boot:spring-boot-starter-actuator`、`io.micrometer:micrometer-tracing-bridge-otel`（把 Micrometer Observation API 桥接到 OpenTelemetry）、`io.opentelemetry:opentelemetry-exporter-zipkin`（把 trace 报告给 Zipkin）。

```properties
management.tracing.sampling.probability=1.0
```

> [!note] 默认采样率只有 10%
> 默认 Spring Boot **只采样 10% 的请求**以防止压垮 trace 后端；设为 `1.0` 即 100% 全量上报。

**步骤**：启动 Zipkin（Zipkin Quickstart 有本地启动说明）→ 启动应用 → 访问 `localhost:8080` 看到 `Hello World!` → 幕后为 HTTP 请求创建了 observation，桥接到 OpenTelemetry 并向 Zipkin 报告新 trace → 打开 `localhost:9411` 的 Zipkin UI，点 “Run Query” 列出 trace，点 “Show” 看详情。

> [!tip] 在日志里带上 traceId/spanId
> 把 `logging.pattern.level` 设为 `%5p [${spring.application.name:},%X{traceId:-},%X{spanId:-}]`。

#### 13.8.3 Tracer Implementations（p504）

所有 tracer 实现都需要 `spring-boot-starter-actuator`。

| 组合 | bridge 依赖 | reporter 依赖 |
| --- | --- | --- |
| OpenTelemetry + Zipkin | `io.micrometer:micrometer-tracing-bridge-otel` | `io.opentelemetry:opentelemetry-exporter-zipkin` |
| OpenTelemetry + Wavefront | `micrometer-tracing-bridge-otel` | `io.micrometer:micrometer-tracing-reporter-wavefront` |
| OpenZipkin Brave + Zipkin | `io.micrometer:micrometer-tracing-bridge-brave` | `io.zipkin.reporter2:zipkin-reporter-brave` |
| OpenZipkin Brave + Wavefront | `micrometer-tracing-bridge-brave` | `micrometer-tracing-reporter-wavefront` |

> [!note] 非 Web 项目额外依赖
> 若项目**不使用 Spring MVC 或 Spring WebFlux**，还需要 `io.zipkin.reporter2:zipkin-sender-urlconnection`。

#### 13.8.4 Integration with Micrometer Observation（p505）

- `TracingAwareMeterObservationHandler` 自动注册到 `ObservationRegistry`，为**每个已完成的 observation** 创建 span。

#### 13.8.5 Creating Custom Spans（p505）

```java
@Component
class CustomObservation {
    private final ObservationRegistry observationRegistry;
    CustomObservation(ObservationRegistry observationRegistry) {
        this.observationRegistry = observationRegistry;
    }
    void someOperation() {
        Observation observation = Observation.createNotStarted("some-operation", this.observationRegistry);
        observation.lowCardinalityKeyValue("some-tag", "some-value");
        observation.observe(() -> {
            // Business logic ...
        });
    }
}
```

- 将创建名为 `some-operation`、带 `some-tag=some-value` tag 的 observation。

> [!tip] 只想要 span 不想要 metric
> 若想创建 span 而**不创建 metric**，需要使用 Micrometer 更底层的 **`Tracer` API**。

### 13.9 Auditing（p506）

- 一旦 Spring Security 介入，Spring Boot Actuator 就有灵活的审计框架，发布事件（默认：**“authentication success”、“failure”、“access denied”** 异常）。该特性对报表与**基于认证失败实现锁定策略**非常有用。
- 启用方式：在配置中提供 `AuditEventRepository` 类型的 bean；Spring Boot 提供 `InMemoryAuditEventRepository` 以方便使用。

> [!warning] 内存实现只适合开发环境
> `InMemoryAuditEventRepository` 能力有限，**建议仅用于开发环境**；生产环境应考虑创建自己的 `AuditEventRepository` 实现。

#### 13.9.1 Custom Auditing（p506）

- 定制已发布的安全事件：提供自己的 `AbstractAuthenticationAuditListener` 与 `AbstractAuthorizationAuditListener` 实现。
- 也可把审计服务用于自己的业务事件：把 `AuditEventRepository` bean 注入自己的组件直接使用，或通过 Spring `ApplicationEventPublisher`（实现 `ApplicationEventPublisherAware`）发布 `AuditApplicationEvent`。

### 13.10 Recording HTTP Exchanges（p506）

- 提供 `HttpExchangeRepository` 类型的 bean 即可启用 HTTP exchange 记录；Spring Boot 提供 `InMemoryHttpExchangeRepository`，**默认保存最近 100 次请求-响应交换**。

> [!warning] 同样是开发级实现
> 相比 tracing 方案，`InMemoryHttpExchangeRepository` 能力有限，**建议仅用于开发环境**；生产环境推荐用 Zipkin 或 OpenTelemetry 等生产级 tracing / 可观测性方案，或自建 `HttpExchangeRepository`。
> 可用 `httpexchanges` 端点获取存储在 `HttpExchangeRepository` 中的请求-响应交换信息。

#### 13.10.1 Custom HTTP Exchange Recording（p506）

- 定制每条记录中包含的条目：`management.httpexchanges.recording.include`；彻底关闭记录：`management.httpexchanges.recording.enabled=false`。

### 13.11 Process Monitoring（p507）

`spring-boot` 模块中有两个类可创建对进程监控很有用的文件：

| 类 | 产物 |
| --- | --- |
| `ApplicationPidFileWriter` | 含应用 **PID** 的文件（默认在应用目录，文件名 `application.pid`） |
| `WebServerPortFileWriter` | 含运行中 web server 端口的文件（默认在应用目录，文件名 `application.port`） |

- 默认都**未激活**；两种启用方式：扩展配置、编程式启用。

#### 13.11.1 Extending Configuration（p507）

在 `META-INF/spring.factories` 中激活写 PID 文件的监听器：

```properties
org.springframework.context.ApplicationListener=\
org.springframework.boot.context.ApplicationPidFileWriter,\
org.springframework.boot.web.context.WebServerPortFileWriter
```

#### 13.11.2 Programmatically Enabling Process Monitoring（p507）

- 调用 `SpringApplication.addListeners(…)` 并传入相应的 Writer 对象；该方法还允许**在 Writer 构造函数中定制文件名与路径**。

### 13.12 Cloud Foundry Support（p507）

- 部署到兼容的 Cloud Foundry 实例时，actuator 模块激活额外支持：**`/cloudfoundryapplication`** 路径提供一条通向所有 `@Endpoint` bean 的**受保护的替代路由**。
- 扩展支持让 Cloud Foundry 管理 UI（如查看已部署应用的 web 应用）能用 Spring Boot actuator 信息增强，例如应用状态页可包含完整健康信息而非典型的 “running” / “stopped”。

> [!note] 普通用户不能直接访问
> `/cloudfoundryapplication` 路径**对普通用户不可直接访问**；要使用该端点，请求必须带上**有效的 UAA token**。

#### 13.12.1 Disabling Extended Cloud Foundry Actuator Support（p508）

```properties
management.cloudfoundry.enabled=false
```

#### 13.12.2 Cloud Foundry Self-signed Certificates（p508）

- 默认情况下 `/cloudfoundryapplication` 端点的安全校验会对各种 Cloud Foundry 服务发起 SSL 调用；若 Cloud Foundry UAA 或 Cloud Controller 服务使用**自签名证书**，需设置 `management.cloudfoundry.skip-ssl-validation=true`。
#### 13.12.3 Custom Context Path（p508）

- 若 server 的 context-path 被配置为 `/` 以外的值，Cloud Foundry 端点**不在应用根路径**下可用。例如 `server.servlet.context-path=/app` 时，CF 端点在 `/app/cloudfoundryapplication/*`。
- 若希望无论 context-path 如何，CF 端点**始终**在 `/cloudfoundryapplication/*` 可用，需要在应用中显式配置；**不同 web server 配置方式不同**。Tomcat 的做法：自定义 `TomcatServletWebServerFactory`，覆写 `prepareContext`，新建一个 `StandardContext`：

```java
@Bean
public TomcatServletWebServerFactory servletWebServerFactory() {
    return new TomcatServletWebServerFactory() {
        @Override
        protected void prepareContext(Host host, ServletContextInitializer[] initializers) {
            super.prepareContext(host, initializers);
            StandardContext child = new StandardContext();
            child.addLifecycleListener(new Tomcat.FixContextListener());
            child.setPath("/cloudfoundryapplication");
            ServletContainerInitializer initializer = getServletContextInitializer(getContextPath());
            child.addServletContainerInitializer(initializer, Collections.emptySet());
            child.setCrossContext(true);
            host.addChild(child);
        }
    };
}
```

- 其中 servlet 的 `service` 方法做 `req.getServletContext().getContext(contextPath).getRequestDispatcher("/cloudfoundryapplication").forward(req, res)`，并 `context.addServlet("cloudfoundry", servlet).addMapping("/*")`。

### 13.13 What to Read Next（p511）

- 可去了解 Graphite 之类的绘图工具；或继续读「部署选项」，或直接跳到 build tool plugins 的深入内容。

---

## 第 14 章 Deploying Spring Boot Applications（p512）

> [!abstract] 本章主线
> 云平台（Cloud Foundry / Kubernetes / Heroku / OpenShift / AWS / CloudCaptain / Azure / Google Cloud）→ Unix/Linux 完整可执行安装（init.d / systemd）→ Windows service。核心：**executable jar 自带一切**，云平台只管进程。

### 14.1 Deploying to the Cloud（p512）

- Spring Boot 的可执行 jar 天然适配大多数云 PaaS——这些 provider 通常要求你 “bring your own container”：它们管理的是**应用进程**（而非专门的 Java 应用），需要一个中间层把你的应用适配成云所理解的「运行中进程」。
- Heroku 与 Cloud Foundry 采用 **buildpack** 方式：buildpack 把你的部署代码包进启动应用所需的一切（可能是 JDK + `java` 调用、嵌入式 web server 或完整应用服务器）。buildpack 可插拔，但**理想情况是尽量少定制**——减少不受你控制的功能面，最小化开发与生产环境的差异。

#### 14.1.1 Cloud Foundry（p512）

- CF 提供默认 buildpack（未指定时使用）；CF Java buildpack 对 Spring（含 Spring Boot）支持很好，可部署独立可执行 jar 也可部署传统 `.war`。
- 构建（`mvn clean package`）并安装 `cf` CLI 后：

```bash
$ cf push acloudyspringtime -p target/demo-0.0.1-SNAPSHOT.jar
```

- 同目录存在 `manifest.yml` 时会被考虑。上传输出示例：下载 app package (8.9M) → Java Buildpack `v3.12 (offline)` → 下载 Open Jdk JRE → Memory Calculator 给出 `Memory Settings: -Xss349K -Xmx681574K -XX:MaxMetaspaceSize=104857K -Xms681574K -XX:MetaspaceSize=104857K` → 容器证书 trust store → Spring Auto Reconfiguration → `1 of 1 instances running` → `App started`。
- 用 `cf apps` 验证状态；随后可在给出的 URI 访问（如 `https://acloudyspringtime.cfapps.io/`）。

##### Binding to Services（p514）

- 默认把运行中应用的元数据与服务连接信息作为**环境变量**（如 `$VCAP_SERVICES`）暴露给应用——这源于 CF 的 **polyglot** 特性（任何语言/平台都可作为 buildpack），**进程级环境变量是语言无关的**。
- Spring Boot 自动提取这些环境变量并**扁平化**成可通过 Spring `Environment` 抽象访问的属性：

```java
@Component
public class MyBean implements EnvironmentAware {
    private String instanceId;
    @Override
    public void setEnvironment(Environment environment) {
        this.instanceId = environment.getProperty("vcap.application.instance_id");
    }
}
```

> [!tip] vcap 前缀
> 所有 Cloud Foundry 属性都以 **`vcap.`** 为前缀，可用它访问应用信息（如应用的公开 URL）与服务信息（如数据库凭据）。完整细节见 `CloudFoundryVcapEnvironmentPostProcessor` Javadoc。
> 配置 `DataSource` 这类任务，**Java CFEnv 项目**更合适。

#### 14.1.2 Kubernetes（p515）

- Spring Boot 通过检查环境中的 **`*_SERVICE_HOST`** 与 **`*_SERVICE_PORT`** 变量自动探测 Kubernetes 部署环境；可用 **`spring.main.cloud-platform`** 覆盖该探测结果。
- Spring Boot 帮你管理应用状态并通过 Actuator 用 HTTP Kubernetes Probes 导出（见 13.2.9）。

##### Kubernetes Container Lifecycle（p515）

- Kubernetes 删除应用实例时，关闭过程**并发**涉及多个子系统：shutdown hooks、注销服务、从负载均衡器移除实例……由于并行 + 分布式系统的特性，**存在一个时间窗**，流量可能被路由到已经开始关闭处理的 pod。
- 解决办法：在 **preStop handler** 中配置 sleep，避免请求被路由到已开始关闭的 pod。

```yaml
spec:
  containers:
  - name: "example-container"
    image: "example-image"
    lifecycle:
      preStop:
        exec:
          command: ["sh", "-c", "sleep 10"]
```

- pre-stop hook 完成后，会向容器发送 **SIGTERM** 并开始优雅关闭，让剩余在途请求完成。

> [!warning] terminationGracePeriodSeconds 默认 30 秒
> Kubernetes 发送 SIGTERM 后会等待一个称为 **termination grace period** 的指定时间（**默认 30 秒**）。宽限期后容器仍在运行则被发送 **SIGKILL** 强制移除。若 pod 关闭耗时超过 30 秒（例如你调大了 `spring.lifecycle.timeout-per-shutdown-phase`），**务必**在 Pod YAML 中用 `terminationGracePeriodSeconds` 调大该宽限期。

#### 14.1.3 Heroku（p516）

- 定制 Heroku 构建需提供 **Procfile**（提供部署应用所需的「咒语」）。Heroku 为 Java 应用分配端口并确保到外部 URI 的路由可用；**你必须让应用监听正确的端口**：

```
web: java -Dserver.port=$PORT -jar target/demo-0.0.1-SNAPSHOT.jar
```

- Spring Boot 让 `-D` 参数可作为能从 Spring `Environment` 实例访问的属性；`server.port` 配置属性被喂给嵌入式 Tomcat / Jetty / Undertow，启动时使用该端口；`$PORT` 环境变量由 Heroku PaaS 分配。
- 常见部署流程：`git push heroku main`。

#### 14.1.4 OpenShift（p517）

- OpenShift 有许多描述如何部署 Spring Boot 应用的资源：**Using the S2I builder**、**Architecture guide**、**Running as a traditional web application on Wildfly**、**OpenShift Commons Briefing**。

#### 14.1.5 Amazon Web Services (AWS)（p518）

##### AWS Elastic Beanstalk（p518）

官方 Elastic Beanstalk Java 指南给出两种部署 Java 应用的主要选项。

- 可选：AWS Elastic Beanstalk、AWS Code Deploy、AWS OPS Works、AWS Cloud Formation、AWS Container Registry（各有不同特性与定价模型）。文档描述的是 **Elastic Beanstalk** 方式。
- 官方 Elastic Beanstalk Java 指南有两种主要选项：
  - **Tomcat Platform**：适用于产出 **war** 文件的 Spring Boot 项目，无需特殊配置。
  - **Java SE Platform**：适用于产出 **jar** 并运行嵌入式 web 容器的项目。EB 环境在 **80 端口跑 nginx** 代理实际运行于 **5000 端口**的应用 → 需 `server.port=5000`。

> [!tip] 两条实战建议
> **上传二进制而非源码**：默认 EB 上传源码并在 AWS 编译，最好改为上传二进制，在 `.elasticbeanstalk/config.yml` 中加 `deploy: artifact: target/demo-0.0.1-SNAPSHOT.jar`。
> **降低成本**：默认 EB 环境是负载均衡的，负载均衡器成本显著；把环境类型设为 **“Single instance”** 可避免该成本，CLI 用 `eb create -s`。

##### Summary（p519）

这是**上 AWS 最简单的方式之一**，但还有更多内容可讲：如何把 Elastic Beanstalk 集成进任意 CI/CD 工具、用 **Elastic Beanstalk Maven 插件**替代 CLI 等等（官方有博客文章详述）。

#### 14.1.6 CloudCaptain and Amazon Web Services（p519）

- CloudCaptain 把 Spring Boot 可执行 jar/war 转成**最小 VM 镜像**，可原样部署到 VirtualBox 或 AWS；它与 Spring Boot 深度集成，**利用 Spring Boot 配置文件中的信息自动配置端口与健康检查 URL**，并用于它生成的镜像以及它配置的所有资源（instances、security groups、elastic load balancers 等）。

```bash
$ boxfuse run myapp-1.0.jar -env=prod
```

- 当前目录存在 `boxfuse.conf` 时会被考虑。

> [!tip] boxfuse profile
> 默认 CloudCaptain 启动时会激活名为 **`boxfuse`** 的 Spring **Profile**；若可执行 jar/war 中含 `application-boxfuse.properties`，CloudCaptain 会基于其中的属性配置。

#### 14.1.7 Azure（p520）

- Getting Started 指南会带你把 Spring Boot 应用部署到 **Azure Spring Cloud** 或 **Azure App Service**。

#### 14.1.8 Google Cloud（p520）

- 多种方式可启动 Spring Boot 应用：最容易上手的是 **App Engine**；也可用 **Container Engine** 在容器中运行，或用 **Compute Engine** 在虚拟机上运行。
- App Engine 流程：先在 UI 创建项目（设置唯一标识与 HTTP 路由）→ 添加 Java app 并留空 → 用 Google Cloud SDK 从命令行/CI 推送 Spring Boot app。
- **App Engine Standard 要求 WAR 打包**；**App Engine Flex 需要 `app.yaml`**（通常放 `src/main/appengine`）：

```yaml
service: "default"
runtime: "java"
env: "flex"
runtime_config:
  jdk: "openjdk8"
handlers:
- url: "/.*"
  script: "this field is required, but ignored"
manual_scaling:
  instances: 1
health_check:
  enable_health_check: false
env_variables:
  ENCRYPT_KEY: "your_encryption_key_here"
```

- 用 `appengine-maven-plugin`（`com.google.cloud.tools`，版本 `1.3.0`，配置 `<project>myproject</project>`）部署：`mvn appengine:deploy`（若需先认证而没认证，构建会失败）。

### 14.2 Installing Spring Boot Applications（p521）

- 除 `java -jar` 外，还可为 Unix 系统制作**完整可执行**应用：可像任何其他可执行二进制一样执行，也可注册到 **init.d** 或 **systemd**。

> [!warning] 完整可执行 jar 的两个坑
> ① 完整可执行 jar 通过在文件**前部嵌入额外脚本**实现；目前**有些工具不接受该格式**——例如 `jar -xf` 可能**静默失败**无法解压已做成完整可执行的 jar/war。**建议只在打算直接执行它时使用**，而不是用 `java -jar` 运行或部署到 servlet 容器。
> ② **zip64 格式的 jar 不能被做成完整可执行**，强行做会导致直接执行或 `java -jar` 时报 jar 损坏。标准格式 jar 内含一个或多个 zip64 格式的嵌套 jar 时**可以**做成完整可执行。

**Maven 配置**

```xml
<plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
    <configuration>
        <executable>true</executable>
    </configuration>
</plugin>
```

**Gradle 配置**

```groovy
tasks.named('bootJar') {
    launchScript()
}
```

- 之后 `./my-application.jar` 即可运行；**包含该 jar 的目录被用作应用的工作目录**。

#### 14.2.1 Supported Operating Systems（p522）

- 默认脚本支持大多数 Linux 发行版，并在 **CentOS 与 Ubuntu** 上测试过；**OS X 与 FreeBSD** 等平台需要使用自定义 `embeddedLaunchScript`。

#### 14.2.2 Unix/Linux Services（p522）

##### Installation as an init.d Service (System V)（p522）

- 前提：已配置 Maven/Gradle 插件生成完整可执行 jar，且**未使用自定义 `embeddedLaunchScript`**。做法：把 jar 软链到 `init.d` 以支持标准 `start`、`stop`、`restart`、`status` 命令。

脚本支持的特性：
- 以**拥有该 jar 文件的用户**身份启动服务；
- 用 `/var/run/<appname>/<appname>.pid` 跟踪应用 PID；
- 把控制台日志写到 `/var/log/<appname>.log`。

```bash
$ sudo ln -s /var/myapp/myapp.jar /etc/init.d/myapp
$ service myapp start
$ update-rc.d myapp defaults <priority>
```

> [!tip] 启动失败看日志
> 应用启动失败时检查 `/var/log/<appname>.log`。

##### Securing an init.d Service（p523）

> [!warning] 绝不要以 root 运行 Spring Boot 应用
> 以 root 执行时（root 启动 init.d 服务即是如此），默认可执行脚本会以 **`RUN_AS_USER`** 环境变量指定的用户运行应用；该变量未设置时使用**拥有 jar 文件的用户**。因此 **`RUN_AS_USER` 绝不应是 root，应用的 jar 文件也绝不应由 root 拥有**。应创建专用用户并设 `RUN_AS_USER`，或用 `chown` 让它成为 jar 的所有者：`chown bootapp:bootapp your-app.jar`。

加固步骤：

| 步骤 | 命令 | 目的 |
| --- | --- | --- |
| 禁止登录 shell | 把账号 shell 设为 `/usr/sbin/nologin` | 降低应用账号被攻破的风险 |
| 限制 jar 可写 | `chmod 500 your-app.jar` | 只能被所有者读/执行 |
| 设为不可变 | `sudo chattr +i your-app.jar` | **包括 root 在内的任何用户都不能修改 jar** |
| 保护 `.conf` 文件 | `chmod 400 your-app.conf` + `sudo chown root:root your-app.conf` | 该文件由 root 读取并求值 |

##### Installation as a systemd Service（p524）

```ini
[Unit]
Description=myapp
After=syslog.target
[Service]
User=myapp
ExecStart=/var/myapp/myapp.jar
SuccessExitStatus=143
[Install]
WantedBy=multi-user.target
```

- 记得修改 `Description`、`User`、`ExecStart` 字段。

> [!note] systemd 与 init.d 的差异
> `ExecStart` 字段**未声明脚本动作命令**，意味着默认使用 `run` 命令。与 init.d 服务不同，**运行应用的用户、PID 文件与控制台日志文件都由 systemd 自己管理**，因此必须用 ‘service’ 脚本中的相应字段配置。
> 开机自启：`systemctl enable myapp.service`。

##### Customizing the Startup Script（p524）

- 大多数情况下「默认脚本 + 少量定制」即可；若确实无法定制所需内容，用 `embeddedLaunchScript` 选项**完全自己写文件**。

*写入时定制*（用 Maven 插件的 `embeddedLaunchScriptProperties` 或 Gradle 插件 `launchScript` 的 `properties`）：

| 名称 | 说明 | Gradle 默认 | Maven 默认 |
| --- | --- | --- | --- |
| `mode` | 脚本模式 | `auto` | `auto` |
| `initInfoProvides` | “INIT INFO” 的 Provides 段 | `${task.baseName}` | `${project.artifactId}` |
| `initInfoRequiredStart` | Required-Start 段 | `$remote_fs $syslog $network` | 同左 |
| `initInfoRequiredStop` | Required-Stop 段 | `$remote_fs $syslog $network` | 同左 |
| `initInfoDefaultStart` | Default-Start 段 | `2 3 4 5` | `2 3 4 5` |
| `initInfoDefaultStop` | Default-Stop 段 | `0 1 6` | `0 1 6` |
| `initInfoShortDescription` | Short-Description 段 | `${project.description}` 单行版（回退 `${task.baseName}`） | `${project.name}` |
| `initInfoDescription` | Description 段 | `${project.description}`（回退 `${task.baseName}`） | `${project.description}`（回退 `${project.name}`） |
| `initInfoChkconfig` | chkconfig 段 | `2345 99 01` | `2345 99 01` |
| `confFolder` | `CONF_FOLDER` 默认值 | 含 jar 的文件夹 | 含 jar 的文件夹 |
| `inlinedConfScript` | 应内联到默认启动脚本中的文件脚本引用（可在加载外部配置文件前设置 `JAVA_OPTS` 等环境变量） | — | — |
| `logFolder` / `logFilename` / `pidFolder` / `pidFilename` | 仅对 init.d 服务有效 | — | — |
| `useStartStopDaemon` | 是否用 `start-stop-daemon` 控制进程 | `true` | `true` |
| `stopWaitTime` | `STOP_WAIT_TIME` 默认值（秒），仅 init.d | `60` | `60` |

*运行时定制*（环境变量）：

| 变量 | 说明 |
| --- | --- |
| `MODE` | 操作「模式」。默认取决于 jar 的构建方式，通常是 `auto`（通过检查自己是否是 `init.d` 目录中的软链来猜测）；可显式设为 `service`（使 `stop\|start\|status\|restart` 命令可用）或 `run`（前台运行） |
| `RUN_AS_USER` | 用于运行应用的用户；未设置时用拥有 jar 文件的用户 |
| `USE_START_STOP_DAEMON` | 是否用 `start-stop-daemon` 控制进程，默认 `true` |
| `PID_FOLDER` | pid 文件夹的根名（默认 `/var/run`） |
| `LOG_FOLDER` | 放日志文件的文件夹（默认 `/var/log`） |
| `CONF_FOLDER` | 读取 `.conf` 文件的文件夹（默认与 jar 同目录） |
| `LOG_FILENAME` | `LOG_FOLDER` 中的日志文件名（默认 `<appname>.log`） |
| `APP_NAME` | 应用名（jar 从软链运行时脚本会猜测；非软链或想显式设置时有用） |
| `RUN_ARGS` | 传给程序（Spring Boot app）的参数 |
| `JAVA_HOME` | 默认通过 `PATH` 发现 java 可执行文件；若 `$JAVA_HOME/bin/java` 存在可执行文件可显式设置 |
| `JAVA_OPTS` | 启动 JVM 时传给它的选项 |
| `JARFILE` | jar 文件的显式位置（脚本用于启动一个并未内嵌它的 jar 时） |
| `DEBUG` | 非空则在 shell 进程上设 `-x` 标志，可看到脚本逻辑 |
| `STOP_WAIT_TIME` | 停止应用时强制关闭前的等待秒数（默认 `60`） |

> [!note] `.conf` 文件约定
> 除 **`JARFILE` 与 `APP_NAME`** 外，上表设置都可用 `.conf` 文件配置；该文件应**与 jar 文件相邻且同名**，只是后缀为 `.conf` 而非 `.jar**（`/var/myapp/myapp.jar` → `/var/myapp/myapp.conf`）。
> `PID_FOLDER`、`LOG_FOLDER`、`LOG_FILENAME` **仅对 init.d 服务有效**；systemd 的等价定制在 ‘service’ 脚本中完成。
> 不想把配置文件放在 jar 旁边，可设 `CONF_FOLDER` 环境变量。

#### 14.2.3 Microsoft Windows Services（p528）

- 可用 **winsw** 把 Spring Boot 应用作为 Windows 服务启动（另有一个单独维护的 sample 逐步说明）。

### 14.3 What to Read Next（p528）

- 下一步是 **GraalVM** Native Images，或直接跳到 Spring Boot CLI 或 build tool plugins。

---

## 第 15 章 GraalVM Native Image Support（p529）

> [!abstract] 本章主线
> Native Image = **AOT（提前编译）** 产出的平台专属可执行文件：**更小内存占用 + 更快启动**，代价是 **closed-world 假设**：classpath 固定、bean 定义不可变、不支持 `@Profile` 与 `@ConditionalOnProperty`。Spring 用 **AOT 引擎**把运行时动态性在构建期翻译成源码 + 字节码 + GraalVM hint 文件。

### 15.1 Introducing GraalVM Native Images（p529）

- Native Images 提供部署与运行 Java 应用的新方式：相比 JVM，**内存占用更小、启动时间快得多**；非常适合用容器镜像部署的应用，与 **“Function as a service” (FaaS)** 平台结合时尤其有价值。
- 与传统 JVM 应用不同，GraalVM Native Image 需要**提前处理（ahead-of-time）**才能创建可执行文件——该处理从**主入口点**静态分析应用代码。
- Native Image 是**完整的、平台特定的可执行文件**，运行它**不需要附带 JVM**。

#### 15.1.1 Key Differences with JVM Deployments（p529）

| 差异 | 说明 |
| --- | --- |
| 构建期静态分析 | 从主入口点执行 |
| 可达性剪枝 | 创建 native image 时**无法到达的代码会被移除**，不会出现在可执行文件中 |
| 动态元素需显式告知 | GraalVM **不直接感知**代码的动态元素，必须告知 **reflection、resources、serialization、dynamic proxies** |
| classpath 固定 | 应用 classpath **在构建时固定，不能改变** |
| 无懒加载 | 可执行文件里的一切都会在启动时加载进内存 |
| 部分限制 | Java 应用的某些方面**不被完全支持** |

#### 15.1.2 Understanding Spring Ahead-of-Time Processing（p530）

- 典型 Spring Boot 应用相当动态、配置在运行时完成——**自动配置** 本身就重度依赖**对运行时状态作出反应**。
- 理论上可以把这些动态方面告知 GraalVM，但那样会**抵消静态分析的大部分收益**。因此 Spring Boot 创建 native image 时采用 **closed-world（封闭世界）假设**并限制动态性。

**closed-world 的限制**

1. classpath 在构建时固定且完全定义；
2. 应用中定义的 bean **在运行时不能改变**，即：
   - **不支持** Spring `@Profile` 注解与 profile-specific 配置；
   - **不支持**「会因 bean 是否创建而改变」的属性（例如 `@ConditionalOnProperty` 与 `.enable` 属性）。

有了这些限制，Spring 就能在**构建期**执行 AOT 处理并生成 GraalVM 可用的额外资产。经 Spring AOT 处理的应用通常会生成：

- **Java 源码**
- **字节码**（用于动态代理等）
- **GraalVM JSON hint 文件**：`resource-config.json`（资源）、`reflect-config.json`（反射）、`serialization-config.json`（序列化）、`proxy-config.json`（Java Proxy）、`jni-config.json`（JNI）

##### Source Code Generation（p530）

- Spring 内部用两个概念管理 bean：**bean instances**（实际实例，可注入其他 bean）与 **bean definitions**（定义 bean 的属性及其实例应如何创建）。

```java
@Configuration(proxyBeanMethods = false)
public class MyConfiguration {
    @Bean
    public MyBean myBean() {
        return new MyBean();
    }
}
```

- JVM 上：解析 `@Configuration` 类找到 `@Bean` 方法 → 生成 `BeanDefinition`；**`@Configuration` 类解析在应用启动时发生，`@Bean` 方法通过反射调用**。
- Native image 上：Spring 在**构建期**做这件事——发现 bean definition 后处理并**转换成 GraalVM 编译器可分析的源码**。

```java
public class MyConfiguration__BeanDefinitions {
    public static BeanDefinition getMyConfigurationBeanDefinition() {
        Class<?> beanType = MyConfiguration.class;
        RootBeanDefinition beanDefinition = new RootBeanDefinition(beanType);
        beanDefinition.setInstanceSupplier(MyConfiguration::new);
        return beanDefinition;
    }
    private static BeanInstanceSupplier<MyBean> getMyBeanInstanceSupplier() {
        return BeanInstanceSupplier.<MyBean>forFactoryMethod(MyConfiguration.class, "myBean").withGenerator(
                (registeredBean) -> registeredBean.getBeanFactory().getBean(MyConfiguration.class).myBean());
    }
    public static BeanDefinition getMyBeanBeanDefinition() {
        Class<?> beanType = MyBean.class;
        RootBeanDefinition beanDefinition = new RootBeanDefinition(beanType);
        beanDefinition.setInstanceSupplier(getMyBeanInstanceSupplier());
        return beanDefinition;
    }
}
```

> [!note] AOT 阶段不创建实例
> 生成的具体代码取决于你的 bean definition 性质。AOT 处理期间**应用会被启动到「bean definition 可用」为止**，但 **bean 实例在 AOT 处理阶段不会被创建**。
> 需要 bean 后处理时（例如调用 `@Autowired` 方法）也会生成代码；还会生成一个 `ApplicationContextInitializer`，供 Spring Boot 在真正运行 AOT 处理过的应用时初始化 `ApplicationContext`。
> 生成的源码虽冗长但可读，**调试时很有用**：Maven 在 `target/spring-aot/main/sources`，Gradle 在 `build/generated/aotSources`。

##### Hint File Generation（p532）

- hint 文件含 JSON 数据，描述 GraalVM 应如何处理它**无法通过直接检视代码理解的东西**。例如你在 **private 方法**上用了 Spring 注解——Spring 需要用反射调用私有方法，此时 Spring 会写一条**反射 hint**，让 GraalVM 知道该私有方法虽未被直接调用，仍需在 native image 中可用。
- hint 文件生成在 **`META-INF/native-image`** 下，会被 GraalVM 自动拾取（Maven：`target/spring-aot/main/resources`；Gradle：`build/generated/aotResources`）。

##### Proxy Class Generation（p533）

- Spring 有时需要生成代理类来增强代码，使用 **cglib** 库直接生成字节码。JVM 上代理类在运行时动态生成；native image 上必须**在构建期创建**以便被 GraalVM 包含（Maven：`target/spring-aot/main/classes`；Gradle：`build/generated/aotClasses`，可用 `javap` 检视）。

### 15.2 Developing Your First GraalVM Native Application（p534）

- 两种主要构建方式：① 用 Spring Boot 对 **Cloud Native Buildpacks** 的支持生成含 native executable 的轻量容器；② 用 **GraalVM Native Build Tools** 生成 native executable。

> [!tip] 最快起步
> 到 start.spring.io，添加 **“GraalVM Native Support”** 依赖并生成项目；包含的 `HELP.md` 会给出起步提示。

#### 15.2.1 Sample Application（p534）

- 沿用 Hello World web 应用（`@RestController` + `@SpringBootApplication` + `@RequestMapping("/")`）；它使用 **Spring MVC** 与嵌入式 Tomcat，**两者都已测试验证可与 GraalVM native image 配合工作**。

#### 15.2.2 Building a Native Image Using Buildpacks（p535）

- Maven 与 Gradle 都内置了 native image 的 buildpack 支持，一条命令即可把合理镜像放入本地 Docker daemon；**结果镜像不含 JVM**（native image 是静态编译的），因此镜像更小。

> [!note] builder 镜像
> 使用的 builder 是 **`paketobuildpacks/builder:tiny`**（占用小、攻击面小）；若需要镜像中有更多工具，也可用 `paketobuildpacks/builder:base` 或 `paketobuildpacks/builder:full`。

##### System Requirements（p535）

需安装 Docker（Linux 上配置允许非 root 用户）；可用 `docker run hello-world`（不带 sudo）检查 daemon 可达。

> [!tip] 资源配置建议
> macOS 上建议把分配给 Docker 的内存**至少增加到 8GB**，并可能增加 CPU；Windows 上确保启用 **Docker WSL 2 backend** 以获得更好性能。

##### Using Maven（p535）

`pom.xml` 需使用 `spring-boot-starter-parent`（`3.0.1`）与 `org.graalvm.buildtools:native-maven-plugin`；`spring-boot-starter-parent` 声明了 **`native` profile**，配置创建 native image 所需的 executions（用 `-P` 激活）。

```bash
$ mvn -Pnative spring-boot:build-image
```

##### Using Gradle（p536）

需应用 `org.graalvm.buildtools.native` 插件；应用后 `bootBuildImage` 任务会生成 native image 而非 JVM 镜像。

```bash
$ gradle bootBuildImage
```

##### Running the example（p537）

```bash
$ docker run --rm -p 8080:8080 docker.io/library/myproject:0.0.1-SNAPSHOT
# Started MyApplication in 0.08 seconds (process running for 0.095)
```

> [!tip] 不用 starter-parent 时
> 需自行配置 Spring Boot 插件的 **`process-aot`** goal 与 Native Build Tools 插件的 **`add-reachability-metadata`** goal 的 executions。

#### 15.2.3 Building a Native Image using Native Build Tools（p537）

- 想**不用 Docker** 直接生成 native executable，用 GraalVM 自带的 Native Build Tools 插件（Maven / Gradle 都有）。
##### Prerequisites（p537）

机器上要有 GraalVM 发行版（可从 Liberica Native Image Kit 页面手动下载，或用 **SDKMAN!** 之类的下载管理器）。Linux/macOS：

```bash
$ sdk install java 22.3.r17-nik
$ sdk use java 22.3.r17-nik
$ java -version
openjdk version "17.0.5" 2022-10-18 LTS
OpenJDK Runtime Environment GraalVM 22.3.0 (build 17.0.5+8-LTS)
OpenJDK 64-Bit Server VM GraalVM 22.3.0 (build 17.0.5+8-LTS, mixed mode)
```

> [!warning] Windows 特殊要求
> 在 Windows 上需安装 GraalVM 或 Liberica Native Image Kit **22.3 版**、**Visual Studio Build Tools** 与 **Windows SDK**；由于 Windows 命令行**最大长度限制**，务必使用 **x64 Native Tools Command Prompt** 而非常规 Windows 命令行来运行 Maven 或 Gradle 插件。

##### Using Maven（p538）

```bash
$ mvn -Pnative native:compile   # 可执行产物在 target 目录
```

##### Using Gradle（p539）

应用插件后任务依赖自动配置。

```bash
$ gradle nativeCompile         # 产物在 build/native/nativeCompile
```

##### Running the Example（p539）

```bash
$ target/myproject                        # Maven
$ build/native/nativeCompile/myproject    # Gradle
```

### 15.3 Testing GraalVM Native Images（p539）

- 建议**继续用 JVM 开发绝大多数单元与集成测试**（保持开发构建时间短、可用现有 IDE 集成）；在 JVM 上有广泛测试覆盖后，再把 native 测试聚焦到可能不同的地方。
- native image 测试通常要确保两件事：① **Spring AOT 引擎能处理你的应用**，且它能以 AOT 处理过的模式运行；② **GraalVM 有足够的 hints** 以确保能产出有效的 native image。

#### 15.3.1 Testing Ahead-of-time Processing With the JVM（p539）

- Spring Boot 应用运行时会尝试检测自己是否作为 native image 运行：若是，就用 Spring AOT 引擎在构建期生成的代码初始化应用；**若运行在常规 JVM 上，任何 AOT 生成的代码都被忽略**。
- native-image 编译阶段可能耗时较久，因此**在 JVM 上运行但让它使用 AOT 生成的初始化代码**有时很有用——可快速验证 AOT 生成代码没有错误、没有缺失。

```bash
$ java -Dspring.aot.enabled=true -jar myapplication.jar
```

> [!note] 前提：jar 必须包含 AOT 生成的代码
> Maven 需用 `-Pnative` 激活 native profile 构建；Gradle 需确保构建包含 `org.graalvm.buildtools.native` 插件。
> 应用能在 `spring.aot.enabled=true` 下启动，就更有信心它在转成 native image 后能工作。也可对运行中的应用跑集成测试（如用 Spring `WebClient` 调 REST 端点，或用 Selenium 检查 HTML 响应）。

#### 15.3.2 Testing With Native Build Tools（p540）

- Native Build Tools 支持**在 native image 内部跑测试**，用于深度测试应用内部在 GraalVM native image 中是否工作。生成含测试的 native image 很耗时，多数开发者本地仍偏好 JVM，但**作为 CI 流水线的一部分很有用**（如每天跑一次 native 测试）。
- Spring Framework 包含运行测试的 AOT 支持，**所有常规 Spring 测试特性都可用**：可继续用 `@SpringBootTest`，也可用 Spring Boot test slices 只测试特定部分。

**工作原理**

1. 分析测试以发现任何需要的 `ApplicationContext` 实例；
2. 对每个 application context 应用 AOT 处理并生成资产；
3. 创建 native image，生成的资产由 GraalVM 处理；
4. native image 还包含配置了已发现测试列表的 **JUnit `TestEngine`**；
5. 启动 native image，触发 engine 运行每个测试并报告结果。

##### Using Maven（p540）

`spring-boot-starter-parent` 声明了 **`nativeTest`** profile：

```bash
$ mvn -PnativeTest test
```

（不用 parent 时需自行配置 Spring Boot 插件的 `process-test-aot` goal 与 Native Build Tools 插件的 `test` goal。）

##### Using Gradle（p540）

```bash
$ gradle nativeTest
```

### 15.4 Advanced Native Images Topics（p541）

#### 15.4.1 Nested Configuration Properties（p541）

- Spring AOT 引擎会**自动为配置属性创建反射 hint**；但**非内部类的嵌套配置属性必须用 `@NestedConfigurationProperty` 标注**，否则不会被检测到、也**不可绑定**。

```java
@ConfigurationProperties(prefix = "my.properties")
public class MyProperties {
    private String name;
    @NestedConfigurationProperty
    private final Nested nested = new Nested();
    public String getName() { return this.name; }
    public void setName(String name) { this.name = name; }
    public Nested getNested() { return this.nested; }
}
```
- 上例产生 `my.properties.name` 与 `my.properties.nested.number` 两个配置属性。**若 nested 字段上没有 `@NestedConfigurationProperty`，`my.properties.nested.number` 在 native image 中不可绑定。**

**其他绑定形式的写法**

| 形式 | 注解位置 |
| --- | --- |
| 构造器绑定 | 标注在**字段**上：`@NestedConfigurationProperty private final Nested nested;`（构造器参数 `MyPropertiesCtor(String name, Nested nested)`） |
| record | 标注在**参数**上：`public record MyPropertiesRecord(String name, @NestedConfigurationProperty Nested nested) {}` |
| Kotlin data class | 标注在**参数**上：`data class MyPropertiesKotlin(val name: String, @NestedConfigurationProperty val nested: Nested)` |

> [!warning] 必须用 public getter/setter
> 所有情况下都要用 **public getters 和 setters**，否则属性将不可绑定。

#### 15.4.2 Converting a Spring Boot Executable Jar（p542）

- 只要 jar 包含 AOT 生成的资产，就可把 Spring Boot 可执行 jar 转成 native image。用途：① 保留常规 JVM 流水线，在 CI/CD 平台上再把 JVM 应用转成 native image；② 因为 native-image **不支持交叉编译**，可保留一个 **OS 中立的部署产物**，之后再转成不同 OS 架构。

##### Using Buildpacks（p543）

```bash
$ pack build --builder paketobuildpacks/builder:tiny \
    --path target/myproject-0.0.1-SNAPSHOT.jar \
    --env 'BP_NATIVE_IMAGE=true' \
    my-application:0.0.1-SNAPSHOT
```

> [!note] 无需本地 GraalVM
> 用这种方式生成镜像**不需要本地安装 GraalVM**。需先安装 Docker 与 `pack`（buildpacks.io 安装指南）。之后 `docker run --rm -p 8080:8080 docker.io/library/myproject:0.0.1-SNAPSHOT`。

##### Using GraalVM native-image（p544）

```bash
$ rm -rf target/native
$ mkdir -p target/native
$ cd target/native
$ jar -xvf ../myproject-0.0.1-SNAPSHOT.jar
$ native-image -H:Name=myproject @META-INF/native-image/argfile -cp .:BOOT-INF/classes:`find BOOT-INF/lib | tr '\n' ':'`
$ mv myproject ../
```

> [!warning] `-cp` 不支持通配符
> `native-image` 的 `-cp` 标志**不接受通配符**，必须确保列出所有 jar（上面用 `find` + `tr` 实现）。这些命令在 Linux/macOS 可用，Windows 需要改造。
> `@META-INF/native-image/argfile` **可能没有打包进你的 jar**——它只在需要 reachability metadata overrides 时才包含。

#### 15.4.3 Using the Tracing Agent（p545）

- GraalVM tracing agent 可在 JVM 上拦截 reflection / resources / proxy 的使用以生成相应 hint。**Spring 会自动生成其中大部分**，但 tracing agent 可用来快速识别**缺失的条目**。两种做法：① 直接启动应用并「操练」它（适合识别某个库或模式未被 Spring 识别时的缺失 hint）；② 跑应用测试来「操练」应用（更适合可重复 setup，但**默认生成的 hint 会包含测试基础设施所需的任何东西**，其中一些在应用真正运行时是不必要的 → agent 支持 **access-filter 文件**来排除某些数据）。

使用 tracing agent 生成 hint 有**两条路**：

| 方式 | 适用 | 代价 |
|---|---|---|
| **直接启动应用并操练它** | 某个库或模式**未被 Spring 识别**时，用来定位缺失的 hint | 手工、不可重复 |
| **跑应用测试来操练应用** | 可重复的 setup 更吸引人 | 默认生成的 hint **会包含测试基础设施所需的任何东西**，其中一些在应用真正运行时是不必要的 → 需要 agent 的 **access-filter 文件**排除 |

##### Launch the Application Directly（p545）

用下面的命令把 native image tracing agent 挂上去启动应用：

```bash
$ java -Dspring.aot.enabled=true \
    -agentlib:native-image-agent=config-output-dir=/path/to/config-dir/ \
    -jar target/myproject-0.0.1-SNAPSHOT.jar
```

- 然后**操练**你想生成 hint 的代码路径，操练完用 `ctrl-c` 停止应用。
- 应用关闭时 tracing agent 会把 hint 文件写到给定的 config 输出目录：可**手工检视**，也可**复制进 `src/main/resources/META-INF/native-image/`** 作为输入 —— 下次构建 native image 时 GraalVM 就会考虑这些文件。

> [!info] 更高级的选项
> tracing agent 还支持**按调用方类过滤记录的 hint** 等高级配置，详见 GraalVM 官方文档。

#### 15.4.4 Custom Hints（p545）

- 需要自己提供 reflection / resources / serialization / proxy 等 hint 时用 **`RuntimeHintsRegistrar`** API：

```java
public class MyRuntimeHints implements RuntimeHintsRegistrar {
    @Override
    public void registerHints(RuntimeHints hints, ClassLoader classLoader) {
        Method method = ReflectionUtils.findMethod(MyClass.class, "sayHello", String.class);
        hints.reflection().registerMethod(method, ExecutableMode.INVOKE);   // 反射
        hints.resources().registerPattern("my-resource.txt");               // 资源
        hints.serialization().registerType(MySerializableClass.class);      // 序列化
        hints.proxies().registerJdkProxy(MyInterface.class);                // 代理
    }
}
```

- 在任意 `@Configuration` 类（例如 `@SpringBootApplication` 标注的应用类）上用 **`@ImportRuntimeHints`** 激活这些 hint。
- 若有需要绑定的类（**主要是在序列化/反序列化 JSON 时**），可在任意 bean 上用 **`@RegisterReflectionForBinding`**。多数 hint 会被自动推断（例如 `@RestController` 方法接收或返回数据时），但**直接使用 `WebClient` 或 `RestTemplate` 时**可能需要它。

##### Testing custom hints（p546）
用 `RuntimeHintsPredicates` API 构造 `Predicate` 测试 `RuntimeHints` 实例；配合 AssertJ：

```java
class MyRuntimeHintsTests {
    @Test
    void shouldRegisterHints() {
        RuntimeHints hints = new RuntimeHints();
        new MyRuntimeHints().registerHints(hints, getClass().getClassLoader());
        assertThat(RuntimeHintsPredicates.resource().forResource("my-resource.txt")).accepts(hints);
    }
}
```

#### 15.4.5 Known Limitations（p547）

- GraalVM native image 是**演进中的技术**，并非所有库都提供支持；GraalVM 社区通过为尚未自带 metadata 的项目提供 **reachability metadata** 来帮助解决。**Spring 本身不包含第三方库的 hint**，而是依赖 reachability metadata 项目。
- 遇到问题时查 Spring Boot wiki 的 “Spring Boot with GraalVM” 页；也可向 GitHub 上的 `spring-aot-smoke-tests` 项目提 issue（该项目用于确认常见应用类型是否按预期工作）；发现某个库不与 GraalVM 兼容，向 reachability metadata 项目提 issue。

### 15.5 What to Read Next（p547）

- 想了解构建插件提供的 AOT 处理 → Maven/Gradle 插件文档；想了解执行处理的 API → 浏览 Spring Framework 源码的 `org.springframework.aot.generate` 与 `org.springframework.beans.factory.aot` 包。下一步是 **Spring Boot CLI**。

---

## 第 16 章 Spring Boot CLI（p548）

> [!abstract] 本章要点
> CLI 是一个命令行工具，用于**从 start.spring.io 引导新项目**或**编码密码**；只有 `init`、`encodepassword`、`shell` 三个命令。

### 16.1 Installing the CLI（p548）

- 可用 **SDKMAN!**（SDK Manager）手工安装；OSX 用户可用 **Homebrew** 或 **MacPorts**。

### 16.2 Using the CLI（p548）

```bash
$ spring
usage: spring [--help] [--version]
       <command> [<args>]
Available commands are:
  init [options] [location]
    Initialize a new project using Spring Initializr (start.spring.io)
  encodepassword [options] <password to encode>
    Encode a password for use with Spring Security
  shell
    Start a nested shell
Common options:
  --debug Verbose mode
    Print additional status information for the command you are running
See 'spring help <command>' for more information on a specific command.
```

#### `spring help init` 的选项（p549）

| 选项 | 说明 |
| --- | --- |
| `-a, --artifact-id <String>` | 项目坐标；推断归档名（如 `test`） |
| `-b, --boot-version <String>` | Spring Boot 版本（如 `1.2.0.RELEASE`） |
| `--build <String>` | 构建系统（`maven` 或 `gradle`）（**默认 maven**） |
| `-d, --dependencies <String>` | 逗号分隔的依赖标识符列表 |
| `--description <String>` | 项目描述 |
| `-f, --force` | 强制覆盖已有文件 |
| `--format <String>` | 生成内容的格式（`build`=构建文件，`project`=项目归档）（**默认 project**） |
| `-g, --group-id <String>` | 项目坐标（如 `org.test`） |
| `-j, --java-version <String>` | 语言级别（如 `1.8`） |
| `-l, --language <String>` | 编程语言（如 `java`） |
| `--list` | 列出服务能力，用于发现可用的依赖与类型 |
| `-n, --name <String>` | 项目名；推断应用名 |
| `-p, --packaging <String>` | 打包方式（如 `jar`） |
| `--package-name <String>` | 包名 |
| `-t, --type <String>` | 项目类型（通常用 `--build` / `--format` 即可） |
| `--target <String>` | 服务 URL（**默认 https://start.spring.io**） |
| `-v, --version <String>` | 项目版本（如 `0.0.1-SNAPSHOT`） |
| `-x, --extract` | 解压项目归档（指定不带扩展名的 location 时自动推断） |

```bash
$ spring init --list
$ spring init
$ spring init -d=web my-app.zip
$ spring init -d=web,jpa --build=gradle my-dir
$ spring version
Spring CLI v3.0.1
```

#### 16.2.1 Initialize a New Project（p550）

```bash
$ spring init --dependencies=web,data-jpa my-project
Using service at https://start.spring.io
Project extracted to '/Users/developer/example/my-project'
```

- `spring init --list` 会列出可用依赖（如 `actuator` — Actuator: Production ready features…、`web` — Web: Support for full-stack web development, including Tomcat and spring-webmvc、`websocket`、`ws` — WS: Support for Spring Web Services）与可用项目类型（`gradle-build`、`gradle-project`、`maven-build`、`maven-project`（默认）等）。
- 例：创建使用 Java 17 与 war 打包的 Gradle 项目：

```bash
$ spring init --build=gradle --java-version=17 --dependencies=websocket --packaging=war sample-app.zip
```

#### 16.2.2 Using the Embedded Shell（p551）

- Spring Boot 为 **BASH 与 zsh** 提供命令行补全脚本；若不用这两种 shell（例如 Windows 用户），可用 `shell` 命令启动集成 shell：

```bash
$ spring shell
Spring Boot (v3.0.1)
Hit TAB to complete. Type 'help' and hit RETURN for help, and 'exit' to quit.
$ version
Spring CLI v3.0.1
```

- 内嵌 shell 支持 **ANSI 彩色输出与 tab 补全**；要运行原生命令用 `!` 前缀；按 ctrl-c 退出。

---

## 第 17 章 Build Tool Plugins（p552）

> [!abstract] 本章要点
> Maven 插件（需 Maven 3.2+）、Gradle 插件（需 Gradle 7.x，7.5+）、AntLib 模块、**其他构建系统**要自己写插件（可复用 `spring-boot-loader-tools`）。

### 17.1 Spring Boot Maven Plugin（p552）

- 提供 Maven 中的 Spring Boot 支持：打包可执行 jar/war 归档、以及 **“in-place” 运行应用**；需使用 **Maven 3.2（或更高）**。
- 文档：Reference (HTML and PDF)、API。

### 17.2 Spring Boot Gradle Plugin（p552）

- 提供 Gradle 中的 Spring Boot 支持：打包可执行 jar/war、运行 Spring Boot 应用、使用 `spring-boot-dependencies` 提供的依赖管理；需要 **Gradle 7.x（7.5 或更高）**。

### 17.3 Spring Boot AntLib Module（p552）

- 为 Apache Ant 提供基础 Spring Boot 支持，可用它创建可执行 jar。需在 `build.xml` 中声明额外的 `spring-boot` 命名空间：

```xml
<project xmlns:ivy="antlib:org.apache.ivy.ant"
    xmlns:spring-boot="antlib:org.springframework.boot.ant"
    name="myapp" default="build">
    ...
</project>
```

```bash
$ ant -lib <directory containing spring-boot-antlib-3.0.1.jar>
```

#### 17.3.1 Spring Boot Ant Tasks（p553）

声明 `spring-boot-antlib` 命名空间后可用以下任务：

##### Using the “exejar” Task（p553）

| 属性 | 说明 | 是否必需 |
| --- | --- | --- |
| `destfile` | 要创建的目标 jar 文件 | 是 |
| `classes` | Java class 文件的根目录 | 是 |
| `start-class` | 要运行的 main 应用类 | 否（默认是找到的第一个声明 main 方法的类） |

| 嵌套元素 | 说明 |
| --- | --- |
| `resources` | 一个或多个 Resource Collection，描述应加入所创建 jar 内容的资源集 |
| `lib` | 一个或多个 Resource Collection，应加入构成应用运行时依赖 classpath 的 jar 库集合 |

```xml
<!-- 指定 start-class -->
<spring-boot:exejar destfile="target/my-application.jar"
        classes="target/classes" start-class="com.example.MyApplication">
    <resources>
        <fileset dir="src/main/resources" />
    </resources>
    <lib>
        <fileset dir="lib" />
    </lib>
</spring-boot:exejar>
```

##### Examples（p554）

```xml
<!-- 检测 start-class -->
<exejar destfile="target/my-application.jar" classes="target/classes">
    <lib>
        <fileset dir="lib" />
    </lib>
</exejar>
```

#### 17.3.2 Using the “findmainclass” Task（p554）

- `exejar` 内部用它定位声明了 main 的类；也可直接在构建中使用。

| 属性 | 说明 | 是否必需 |
| --- | --- | --- |
| `classesroot` | Java class 文件的根目录 | 是（除非指定了 `mainclass`） |
| `mainclass` | 可用来短路 main 类搜索 | 否 |
| `property` | 结果应设到哪个 Ant 属性 | 否（未指定则记录到日志） |

##### Examples（p554）

```xml
<findmainclass classesroot="target/classes" />
<findmainclass classesroot="target/classes" property="main-class" />
<findmainclass mainclass="com.example.MainClass" property="main-class" />
```

### 17.4 Supporting Other Build Systems（p554）

- 使用 Maven、Gradle、Ant 之外的构建工具，很可能需要自己开发插件。可执行 jar 需遵循特定格式，且**某些条目必须以未压缩形式写入**（详见附录 “executable jar format”）。
- Spring Boot 的 Maven 与 Gradle 插件都用 **`spring-boot-loader-tools`** 来实际生成 jar；需要时可直接使用该库。

#### 17.4.1 Repackaging Archives（p555）

- 用 `org.springframework.boot.loader.tools.Repackager` 把已有归档重新打包成自包含可执行归档。构造器接受单个参数（指向已有 jar/war 归档）；用两个 `repackage()` 方法之一：替换原文件或写到新目标。运行前还可配置各种设置。

#### 17.4.2 Nested Libraries（p555）

- 重新打包时可用 `org.springframework.boot.loader.tools.Libraries` 接口包含对依赖文件的引用；此处**不提供任何具体实现**（通常是构建系统特定的）。若归档已包含库，用 `Libraries.NONE`。

#### 17.4.3 Finding a Main Class（p555）

- 若不用 `Repackager.setMainClass()` 指定 main 类，repackager 会用 **ASM** 读取 class 文件并尝试找到带有 `public static void main(String[] args)` 方法的合适类；**找到多于一个候选则抛异常**。

#### 17.4.4 Example Repackage Implementation（p555）

```java
public class MyBuildTool {
    public void build() throws IOException {
        File sourceJarFile = ...
        Repackager repackager = new Repackager(sourceJarFile);
        repackager.setBackupSource(false);
        repackager.repackage(this::getLibraries);
    }
    private void getLibraries(LibraryCallback callback) throws IOException {
        for (File nestedJar : getCompileScopeJars()) {
            callback.library(new Library(nestedJar, LibraryScope.COMPILE));
        }
    }
    private List<File> getCompileScopeJars() { return ...; }
}
```

### 17.5 What to Read Next（p557）

- 想了解构建插件如何工作 → GitHub 上的 `spring-boot-tools` 模块；可执行 jar 格式的更多技术细节在附录；具体构建相关问题见 “how-to” 指南。

---

## 第 18 章 “How-to” Guides（p558）

> [!abstract] 本章主线
> 18.1 应用 → 18.2 属性与配置 → 18.3 嵌入式 Web 服务器 → 18.4 之后的各类专题。覆盖不穷尽，但覆盖面相当广；没覆盖到的可去 stackoverflow.com（`spring-boot` 标签）。

### 18.1 Spring Boot Application（p558）

#### 18.1.1 Create Your Own FailureAnalyzer（p558）

- `FailureAnalyzer` 是**在启动时拦截异常并把它转成人类可读消息**（包装在 `FailureAnalysis` 中）的好办法。Spring Boot 已为 application-context 相关异常、JSR-303 校验等提供了此类分析器。
- `AbstractFailureAnalyzer` 是便捷的扩展，它**检查待处理异常中是否存在指定异常类型**，继承它可让你的实现只在该异常确实存在时才得到处理机会；**若因任何原因无法处理该异常，返回 `null`**，让其他实现有机会处理。
- 实现必须在 `META-INF/spring.factories` 中注册：

```properties
org.springframework.boot.diagnostics.FailureAnalyzer=\
com.example.ProjectConstraintViolationFailureAnalyzer
```

> [!note] 需要 BeanFactory / Environment 时
> 让你的 `FailureAnalyzer` 分别实现 `BeanFactoryAware` 或 `EnvironmentAware`。

#### 18.1.2 Troubleshoot Auto-configuration（p558）

- 任何 Spring Boot `ApplicationContext` 中都有一个非常有用的 **`ConditionEvaluationReport`**：启用 DEBUG 日志输出即可看到；用了 `spring-boot-actuator` 时还有 **`conditions` 端点**以 JSON 渲染该报告，用它调试应用、看 Spring Boot 在运行时添加了（以及**没有**添加）哪些特性。

**阅读源码时的经验法则**

| 线索 | 做法 |
| --- | --- |
| `*AutoConfiguration` 类 | 读其源码，特别关注 `@Conditional*` 注解以弄清它们启用什么特性、何时启用。命令行加 `--debug` 或系统属性 `-Ddebug` 可在控制台得到**所有自动配置决策**的日志；启用了 actuator 的运行中应用看 `conditions` 端点（`/actuator/conditions` 或 JMX 等价物） |
| `@ConfigurationProperties` 类（如 `ServerProperties`） | 从这里读可用的外部配置选项。该注解的 `name` 属性作为外部属性的**前缀**——`ServerProperties` 前缀为 `server`，属性即 `server.port`、`server.address` 等；运行中应用看 `configprops` 端点 |
| `Binder` 上的 `bind` 方法调用 | 以 relaxed 方式从 `Environment` 显式拉取配置值，常配合前缀使用 |
| `@Value` 注解 | 直接绑定到 `Environment` |
| `@ConditionalOnExpression` 注解 | 响应 SpEL 表达式开关特性，表达式通常配合从 `Environment` 解析的占位符求值 |

#### 18.1.3 Customize the Environment or ApplicationContext Before It Starts（p559）

- `SpringApplication` 有 `ApplicationListeners` 与 `ApplicationContextInitializers` 用于对 context 或 environment 应用定制。Spring Boot 从 `META-INF/spring.factories` 加载不少此类定制供内部使用。注册额外定制有三种方式：

| 方式 | 做法 |
| --- | --- |
| 编程式，按应用 | 运行前调用 `SpringApplication` 的 `addListeners` 与 `addInitializers` 方法 |
| 声明式，按应用 | 设置 **`context.initializer.classes`** 或 **`context.listener.classes`** 属性 |
| 声明式，对所有应用 | 添加 `META-INF/spring.factories` 并打包一个所有应用都作为库使用的 jar 文件 |

- `SpringApplication` 会向监听器发送一些特殊的 `ApplicationEvents`（**有些甚至在 context 创建之前**），随后也为 `ApplicationContext` 发布的事件注册这些监听器。
- 也可在 application context 刷新前用 **`EnvironmentPostProcessor`** 定制 `Environment`；每个实现都要在 `META-INF/spring.factories` 注册：

```properties
org.springframework.boot.env.EnvironmentPostProcessor=com.example.YourEnvironmentPostProcessor
```

```java
public class MyEnvironmentPostProcessor implements EnvironmentPostProcessor {
    private final YamlPropertySourceLoader loader = new YamlPropertySourceLoader();
    @Override
    public void postProcessEnvironment(ConfigurableEnvironment environment, SpringApplication application) {
        Resource path = new ClassPathResource("com/example/myapp/config.yml");
        PropertySource<?> propertySource = loadYaml(path);
        environment.getPropertySources().addLast(propertySource);
    }
    private PropertySource<?> loadYaml(Resource path) {
        Assert.isTrue(path.exists(), () -> "Resource " + path + " does not exist");
        try {
            return this.loader.load("custom-resource", path).get(0);
        } catch (IOException ex) {
            throw new IllegalStateException("Failed to load yaml configuration from " + path, ex);
        }
    }
}
```

> [!tip] addLast 的用意
> `Environment` 此时已用 Spring Boot 默认加载的所有常规 property source 准备好，因此可从 environment 中取文件位置。上例把 `custom-resource` 加到列表**末尾**，使得**任何常规位置中定义的 key 优先**；自定义实现可另定顺序。

> [!warning] 不要用 `@PropertySource` 加载自定义资源
> 在 `@SpringBootApplication` 上用 `@PropertySource` 看似方便，**但不推荐**：这类 property source 直到 **application context 正在刷新时**才被加入 `Environment`——**对 `logging.*` 和 `spring.main.*` 这类在 refresh 开始前就被读取的属性来说太晚了**。

#### 18.1.4 Build an ApplicationContext Hierarchy (Adding a Parent or Root Context)（p562）

- 可用 `ApplicationBuilder` 类创建 parent/child `ApplicationContext` 层次结构（详见 “Fluent Builder API”）。

#### 18.1.5 Create a Non-web Application（p562）

- 并非所有 Spring 应用都必须是 web 应用。`SpringApplication` 会根据它认为是否需要 web 应用来**改变其 `ApplicationContext` 类**。
- 帮助它判断的第一件事：**把 server 相关依赖（如 servlet API）排除出 classpath**。若做不到（例如同一代码库跑两个应用），则可显式调用 **`setWebApplicationType(WebApplicationType.NONE)`**，或设置 `applicationContextClass` 属性（通过 Java API 或外部属性）。
- 想作为业务逻辑运行的应用代码可实现为 **`CommandLineRunner`** 并作为 `@Bean` 定义放入 context。

### 18.2 Properties and Configuration（p562）

#### 18.2.1 Automatically Expand Properties at Build Time（p562）

##### Automatic Property Expansion Using Maven（p562）
用 resource filtering 自动展开 Maven 项目属性；使用 `spring-boot-starter-parent` 时可用 `@..@` 占位符引用 Maven ‘project properties’：

```properties
app.encoding=@project.build.sourceEncoding@
app.java.version=@java.version@
```

> [!note] 只对生产配置过滤
> **只有生产配置会以这种方式过滤**（即 `src/test/resources` 不应用过滤）。

> [!tip] addResources 会绕过过滤
> 若启用了 **`addResources`** 标志，`spring-boot:run` goal 会把 `src/main/resources` 直接加入 classpath（用于热重载），这会**绕过 resource filtering 与本特性**；可改用 `exec:java` goal 或定制插件配置。

- 不使用 starter parent 时需在 `<build/>` 中加 `<resources>`（`<directory>src/main/resources</directory>` + `<filtering>true</filtering>`），并在 `<plugins/>` 中配置 `maven-resources-plugin`（版本 `2.7`）把 delimiter 设为 `@` 且 **`useDefaultDelimiters=false`**。

> [!warning] `useDefaultDelimiters=false` 很重要
> 若你在配置中使用标准 Spring 占位符（如 `${placeholder}`），**不把该属性设为 false 时它们可能被构建展开**。

##### Automatic Property Expansion Using Gradle（p563）
配置 Java 插件的 `processResources` 任务：

```groovy
tasks.named('processResources') {
    expand(project.properties)
}
```

```properties
app.name=${name}
app.description=${description}
```

> [!warning] Gradle 与 Spring 占位符冲突
> Gradle 的 `expand` 使用 Groovy 的 `SimpleTemplateEngine`，会转换 `${..}` token，与 Spring 自身的属性占位符机制冲突。要同时使用 Spring 属性占位符与自动展开，**把 Spring 占位符转义为 `\${..}`**。

#### 18.2.2 Externalize the Configuration of SpringApplication（p564）

- `SpringApplication` 有 bean property setters，可用其 Java API 修改行为；也可通过 **`spring.main.*`** 属性外部化配置：

```properties
spring.main.web-application-type=none
spring.main.banner-mode=off
```

- 外部配置中定义的属性**会覆盖并替换**用 Java API 指定的值——**显著例外是 primary sources**（提供给 `SpringApplication` 构造器的那些，或 `SpringApplicationBuilder.sources(…)` 方法的那些）。

```java
SpringApplication application = new SpringApplication(MyApplication.class);
application.setBannerMode(Banner.Mode.OFF);
application.run(args);
```

```java
new SpringApplicationBuilder()
        .bannerMode(Banner.Mode.OFF)
        .sources(MyApplication.class)
        .run(args);
```

- 若外部配置为 `spring.main.sources=com.example.MyDatabaseConfig,com.example.MyJmsConfig` + `spring.main.banner-mode=console`，则实际会**显示 banner**（被配置覆盖），且 `ApplicationContext` 有三个源：`MyApplication`（来自代码）、`MyDatabaseConfig`（外部配置）、`MyJmsConfig`（外部配置）。

#### 18.2.3 Change the Location of External Properties of an Application（p567）

- 默认不同来源的属性按定义顺序加入 Spring `Environment`（精确顺序见 “Externalized Configuration”）。可提供以下**系统属性（或环境变量）**改变行为：

| 属性 | 说明 |
| --- | --- |
| `spring.config.name`（`SPRING_CONFIG_NAME`） | 默认 `application` 作为文件名根 |
| `spring.config.location`（`SPRING_CONFIG_LOCATION`） | 要加载的文件（如 classpath 资源或 URL）。会为该文档建立**单独的 Environment property source**，它**可被系统属性、环境变量或命令行覆盖** |

- 无论环境中设置了什么，Spring Boot **始终**按上述方式加载 `application.properties`；默认使用 YAML 时扩展名为 `.yml` 的文件也会加入列表。

> [!tip] 追踪加载了哪些文件
> 把 `org.springframework.boot.context.config` 的日志级别设为 **trace**。

#### 18.2.4 Use ‘Short’ Command Line Arguments（p567）

```properties
server.port=${port:8080}
```

- 之后即可用 `--port=9000` 代替 `--server.port=9000`。

> [!tip] Maven 过滤 token 已改为 `@`
> 若继承 `spring-boot-starter-parent` POM，`maven-resources-plugin` 的默认过滤 token 已从 `${*}` 改为 **`@`**（即 `@maven.token@` 而非 `${maven.token}`），以避免与 Spring 风格占位符冲突。若你直接为 `application.properties` 启用了 Maven 过滤，可能也想把默认过滤 token 改成其他定界符。
> 该写法在 Heroku 或 Cloud Foundry 这类 PaaS 环境下**端口绑定有效**：这两个平台会自动设置 `PORT` 环境变量，而 Spring 能绑定到 `Environment` 属性的**大写同义词**。

#### 18.2.5 Use YAML for External Properties（p568）

```yaml
spring:
  application:
    name: "cruncher"
  datasource:
    driver-class-name: "com.mysql.jdbc.Driver"
    url: "jdbc:mysql://localhost/test"
server:
  port: 9000
```

- 创建 `application.yml` 放在 classpath 根，并把 **snakeyaml**（Maven 坐标 `org.yaml:snakeyaml`，使用 `spring-boot-starter` 时已包含）加入依赖。
- YAML 文件被解析为 Java `Map<String,Object>`（类似 JSON 对象），Spring Boot **把该 map 扁平化成一层深、句点分隔的 key**，与 Java Properties 文件的习惯一致。

#### 18.2.6 Set the Active Spring Profiles（p568）

- 三种方式：System 属性 **`spring.profiles.active`**、OS 环境变量 **`SPRING_PROFILES_ACTIVE`**、或 `-D` 参数（**记得放在 main 类或 jar 归档之前**）：

```bash
$ java -jar -Dspring.profiles.active=production demo-0.0.1-SNAPSHOT.jar
```

- 也可在 `application.properties` 中设 `spring.profiles.active=production`。

> [!note] 覆盖关系的微妙之处
> 这样设置的值**会被 System 属性或环境变量设置替换**，但**不会被 `SpringApplicationBuilder.profiles()` 方法替换**——因此后者这个 Java API 可用于**在不改变默认值的情况下扩充 profiles**。

#### 18.2.7 Set the Default Profile Name（p569）

- 默认 profile 是**没有 profile 激活时启用**的 profile；默认名为 **`default`**，可用 System 属性 `spring.profiles.default` 或 OS 环境变量 `SPRING_PROFILES_DEFAULT` 修改；也可在 `application.properties` 中设 `spring.profiles.default=dev`。

#### 18.2.8 Change Configuration Depending on the Environment（p569）

- Spring Boot 支持 **multi-document** YAML 与 Properties 文件，可根据激活的 profiles 有条件地激活。若文档含 **`spring.config.activate.on-profile`** 键，则 profiles 值（逗号分隔列表或 profile 表达式）被送入 `Spring Environment.acceptsProfiles()` 方法；**表达式匹配则该文档被纳入最终合并，否则不纳入**。

```properties
server.port=9000
#---
spring.config.activate.on-profile=development
server.port=9001
#---
spring.config.activate.on-profile=production
server.port=0
```

- 上例默认端口 9000；`development` 激活时为 9001；`production` 激活时为 0。

> [!note] 合并顺序
> 文档**按遇到的顺序合并**，靠后的值覆盖靠前的值。

#### 18.2.9 Discover Built-in Options for External Properties（p570）

- Spring Boot 在运行时把 `application.properties`（或 `.yml` 及其他位置）中的外部属性绑定进应用。**不存在（且技术上不可能存在）一个单一位置列出所有支持的属性**，因为贡献可能来自 classpath 上的其他 jar。
- 带 Actuator 的运行中应用有 **`configprops` 端点**，显示通过 `@ConfigurationProperties` 可用的所有**已绑定与可绑定**属性。
- 附录包含一个 `application.properties` 示例，列出 Spring Boot 支持的最常见属性；权威列表来自在源码中搜索 `@ConfigurationProperties` 与 `@Value` 注解以及偶尔使用的 `Binder`。

### 18.3 Embedded Web Servers（p571）

#### 18.3.1 Use Another Web Server（p571）

| 栈 | 默认容器 | 可替换 |
| --- | --- | --- |
| servlet（**`spring-boot-starter-web`**） | Tomcat（经 `spring-boot-starter-tomcat`） | `spring-boot-starter-jetty` 或 `spring-boot-starter-undertow` |
| reactive（**`spring-boot-starter-webflux`**） | Reactor Netty（经 `spring-boot-starter-reactor-netty`） | `spring-boot-starter-tomcat`、`spring-boot-starter-jetty` 或 `spring-boot-starter-undertow` |

- 切换到不同 HTTP server 需要**把默认依赖换成你需要的那些**；Spring Boot 为每种受支持的 HTTP server 都提供了单独的 starter。

##### Maven 中排除 Tomcat 换 Jetty（p571）

```xml
<properties>
    <servlet-api.version>3.1.0</servlet-api.version>
</properties>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <exclusions>
        <exclusion>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-tomcat</artifactId>
        </exclusion>
    </exclusions>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-jetty</artifactId>
</dependency>
```

> [!note] servlet API 版本被覆盖的原因
> 与 Tomcat 9 和 Undertow 2 不同，**Jetty 9.4 不支持 servlet 4.0**，所以要覆盖 servlet API 版本。
> 若想用**支持 servlet 4.0 的 Jetty 10**：设 `<jetty.version>10.0.8</jetty.version>`，并在引入 `spring-boot-starter-jetty` 时**排除两个 Jetty9 专属依赖**：`org.eclipse.jetty.websocket:websocket-server` 与 `org.eclipse.jetty.websocket:javax-websocket-server-impl`。

**Gradle 中换 Undertow 替代 Reactor Netty（WebFlux，p572）**

```groovy
dependencies {
    implementation "org.springframework.boot:spring-boot-starter-undertow"
    implementation "org.springframework.boot:spring-boot-starter-webflux"
    modules {
        module("org.springframework.boot:spring-boot-starter-reactor-netty") {
            replacedBy("org.springframework.boot:spring-boot-starter-undertow", "Use Undertow instead of Reactor Netty")
        }
    }
}
```

> [!warning] WebClient 仍需要 Reactor Netty
> 使用 `WebClient` 类**必须**有 `spring-boot-starter-reactor-netty`，因此即使你要换用别的 HTTP server，可能仍需**保留对 Netty 的依赖**。

#### 18.3.2 Disabling the Web Server（p573）

- classpath 含启动 web server 所需的部件时 Spring Boot 会自动启动它；禁用行为配置 `WebApplicationType`：`spring.main.web-application-type=none`。

#### 18.3.3 Change the HTTP Port（p573）

- 独立应用中主 HTTP 端口**默认 8080**，可用 `server.port` 设置（在 `application.properties` 中或作为 System 属性）。得益于 `Environment` 值的 **relaxed binding**，也可用 **`SERVER_PORT`**（如 OS 环境变量）。
- 想**彻底关闭 HTTP 端点但仍创建 `WebApplicationContext`**：`server.port=-1`（测试时有用）。

#### 18.3.4 Use a Random Unassigned HTTP Port（p573）

- `server.port=0` —— 使用 OS 原生方式扫描空闲端口以避免冲突。

#### 18.3.5 Discover the HTTP Port at Runtime（p573）

- 可从日志输出或通过 `WebServerApplicationContext` 的 `WebServer` 访问服务器运行端口。最可靠的方式：添加一个 `ApplicationListener<WebServerInitializedEvent>` 类型的 `@Bean`，在事件发布时从中取出容器。
- 使用 `@SpringBootTest(webEnvironment=WebEnvironment.RANDOM_PORT)` 的测试可用 **`@LocalServerPort`** 把实际端口注入字段：

```java
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
public class MyWebIntegrationTests {
    @LocalServerPort
    int port;
}
```

> [!warning] 不要在普通应用中注入端口
> `@LocalServerPort` 是 `@Value("${local.server.port}")` 的元注解。**不要尝试在常规应用中注入端口**——该值只在容器初始化完成后才被设置；与测试不同，应用代码的回调处理得很早（在该值真正可用之前）。

#### 18.3.6 Enable HTTP Response Compression（p574）

```properties
server.compression.enabled=true
```

- Jetty、Tomcat、Reactor Netty、Undertow 都支持。
- **默认响应至少 2048 字节**才执行压缩，用 `server.compression.min-response-size` 配置。
- 默认只对以下 content type 压缩：`text/html`、`text/xml`、`text/plain`、`text/css`、`text/javascript`、`application/javascript`、`application/json`、`application/xml`；用 `server.compression.mime-types` 配置。

#### 18.3.7 Configure SSL（p575）

**Java KeyStore 方式**

```properties
server.port=8443
server.ssl.key-store=classpath:keystore.jks
server.ssl.key-store-password=secret
server.ssl.key-password=another-secret
```

##### PEM 编码证书与私钥文件方式（p576）

```properties
server.port=8443
server.ssl.certificate=classpath:my-cert.crt
server.ssl.certificate-private-key=classpath:my-cert.key
server.ssl.trust-certificate=classpath:ca-cert.crt
```

> [!warning] 无法同时配置 HTTP 与 HTTPS connector
> 上述配置意味着应用**不再支持 8080 端口的纯 HTTP connector**。Spring Boot **不支持通过 `application.properties` 同时配置 HTTP connector 与 HTTPS connector**。若想两者都有，需**编程式配置其中一个**。推荐用 `application.properties` 配置 HTTPS，因为 **HTTP connector 是两者中更容易编程式配置的**。

#### 18.3.8 Configure HTTP/2（p576）

- 用 **`server.http2.enabled`** 启用 HTTP/2；**`h2`（HTTP/2 over TLS）与 `h2c`（HTTP/2 over TCP) 都支持**。使用 `h2` 必须同时启用 SSL；**未启用 SSL 时使用 `h2c`**（例如应用运行在**执行 TLS 终止的代理服务器**之后时可能想用 `h2c`）。

下面按服务器逐个列出 h2/h2c 的支持条件。

##### HTTP/2 With Tomcat（p576）
Spring Boot 默认自带 **Tomcat 9.0.x**：**开箱支持 `h2c`**；使用 **JDK 9+** 时**开箱支持 `h2`**。

- 在 JDK 8 上想用 `h2`：主机 OS 必须安装 **libtcnative** 库及其依赖，并且**库目录必须对 JVM 库路径可见**（用 JVM 参数 `-Djava.library.path=/usr/local/opt/tomcat-native/lib`）。
- 详见官方 Tomcat 文档。

##### HTTP/2 With Jetty（p577）

需要额外依赖 **`org.eclipse.jetty.http2:http2-server`**。

- 用 **`h2c`**：不需要其他依赖。
- 用 **`h2`**：按部署环境**三选一**：
  - `org.eclipse.jetty:jetty-alpn-java-server` —— **JDK9+**
  - `org.eclipse.jetty:jetty-alpn-openjdk8-server` —— **JDK8u252+**
  - `org.eclipse.jetty:jetty-alpn-conscrypt-server` + **Conscrypt 库** —— **无 JDK 要求**

##### HTTP/2 With Reactor Netty（p577）

`spring-boot-webflux-starter` 默认使用 Reactor Netty 作为服务器。

- **`h2c`**：**JDK 8+** 无需额外依赖即可支持。
- **`h2`**：**JDK 9+** 用 JDK 自带支持即可；**JDK 8 环境**或**追求最佳运行时性能**时需要额外依赖原生库。
- Spring Boot 管理 **`io.netty:netty-tcnative-boringssl-static`** 这个 “uber jar”（含所有平台的原生库）的版本；也可用 classifier 只引入所需平台依赖（见 Netty 官方文档）。

##### HTTP/2 With Undertow（p577）

**Undertow 1.4.0+** 在 **JDK 8** 上**无需任何额外依赖**即可支持 **`h2` 与 `h2c`**。

> [!tip] 横向对比
> | 服务器 | `h2c` | `h2` |
> | --- | --- | --- |
> | Tomcat 9.0.x | 开箱 | JDK9+ 开箱；JDK8 需 libtcnative |
> | Jetty | 需 `http2-server` | 再加 ALPN 三选一 |
> | Reactor Netty | JDK8+ 开箱 | JDK9+ 开箱；JDK8/性能需 netty-tcnative |
> | Undertow 1.4.0+ | 开箱（JDK8） | 开箱（JDK8） |

> [!note] Tomcat 9 + JDK 8 无原生支持时的表现
> 在 JDK 8 上以 HTTP/2 与 SSL 启动 Tomcat 9.0.x 但缺少原生支持时会记录如下错误（**非致命，应用仍以 HTTP/1.1 SSL 支持启动**）：
> `ERROR 8787 --- [main] o.a.coyote.http11.Http11NioProtocol : The upgrade handler [org.apache.coyote.http2.Http2Protocol] for [h2] only supports upgrade via ALPN but has been configured for the ["https-jsse-nio-8443"] connector that does not support ALPN.`

#### 18.3.9 Configure the Web Server（p577）

- 一般应**优先使用众多可用配置键**，在 `application.properties` / `application.yml` 中新增条目定制 web server。`server.*` 命名空间很有用，还包含 `server.tomcat.*`、`server.jetty.*` 等服务器专属命名空间。
- 若你的用例**没有对应的配置键**，则应看 **`WebServerFactoryCustomizer`**：声明这样一个组件即可获得与你选择相关的 server factory——需按**所选 Server（Tomcat / Jetty / Reactor Netty / Undertow）**与**所选 web 栈（servlet / reactive）**选择相应变体。

```java
@Component
public class MyTomcatWebServerCustomizer implements WebServerFactoryCustomizer<TomcatServletWebServerFactory> {
    @Override
    public void customize(TomcatServletWebServerFactory factory) {
        // customize the factory here
    }
}
```

| Server | Servlet 栈 | Reactive 栈 |
| --- | --- | --- |
| Tomcat | `TomcatServletWebServerFactory` | `TomcatReactiveWebServerFactory` |
| Jetty | `JettyServletWebServerFactory` | `JettyReactiveWebServerFactory` |
| Undertow | `UndertowServletWebServerFactory` | `UndertowReactiveWebServerFactory` |
| Reactor Netty | **N/A** | `NettyReactiveWebServerFactory` |

> [!note] customizer 顺序
> Spring Boot 内部也用该基础设施自动配置服务器：自动配置的 `WebServerFactoryCustomizer` bean **order 为 0**，会先于任何用户定义的 customizer 处理，除非显式指定其他 order。
> 拿到 `WebServerFactory` 后可用服务器专属 API 配置连接器、服务器资源或服务器本身。
> **最后手段**：声明自己的 `WebServerFactory` bean 覆盖 Spring Boot 提供的那个——此时**自动配置的 customizer 仍会应用到你的自定义 factory 上**，因此要谨慎使用该选项。

#### 18.3.10 Add a Servlet, Filter, or Listener to an Application（p579）

- servlet 栈应用（用 `spring-boot-starter-web`）中添加 Servlet / Filter / `ServletContextListener` 及 Servlet API 支持的其他监听器有两种方式：**用 Spring Bean 添加**、**用 Classpath 扫描添加**。

##### Add a Servlet, Filter, or Listener by Using a Spring Bean（p579）

- 必须为它提供一个 `@Bean` 定义（想注入配置或依赖时很有用）。但**必须非常小心它们不要导致过多其他 bean 的提前初始化**，因为它们必须在应用生命周期很早的阶段就装进容器（例如让它们依赖你的 `DataSource` 或 JPA 配置就不是好主意）；可通过**在首次使用时惰性初始化**这些 bean 来规避。
- 对 filter 与 servlet，还可通过添加 **`FilterRegistrationBean`** 或 **`ServletRegistrationBean`**（替代底层组件或与之并存）来添加映射与 init 参数。

> [!note] 默认 dispatcherType
> 若 filter 注册未指定 `dispatcherType`，使用 **`REQUEST`** —— 与 servlet 规范的默认 dispatcher 类型一致。

##### 禁用某个 Servlet 或 Filter 的注册（p579）

```java
@Bean
public FilterRegistrationBean<MyFilter> registration(MyFilter filter) {
    FilterRegistrationBean<MyFilter> registration = new FilterRegistrationBean<>(filter);
    registration.setEnabled(false);
    return registration;
}
```

##### Add Servlets, Filters, and Listeners by Using Classpath Scanning（p580）

- `@WebServlet`、`@WebFilter`、`@WebListener` 标注的类可在 `@Configuration` 类上加 **`@ServletComponentScan`** 并指定要注册组件所在的包来自动注册到嵌入式 servlet 容器；默认**从被标注类所在的包开始扫描**。

#### 18.3.11 Configure Access Logging（p580）

**Tomcat**

```properties
server.tomcat.basedir=my-tomcat
server.tomcat.accesslog.enabled=true
server.tomcat.accesslog.pattern=%t %a %r %s (%D ms)
```

> [!note] 日志默认位置
> 日志默认位置是**相对于 Tomcat base 目录的 `logs` 目录**；默认 base 目录是临时目录，因此你可能想**固定 Tomcat 的 base 目录**或对日志使用绝对路径。上例日志位于相对应用工作目录的 `my-tomcat/logs`。

##### Undertow（p581）

```properties
server.undertow.accesslog.enabled=true
server.undertow.accesslog.pattern=%t %a %r %s (%D ms)
server.undertow.options.server.record-request-start-time=true
```

> [!warning] 用 `%D` 必须开启请求开始时间记录
> 除了启用访问日志并配置模式外，还启用了**记录请求开始时间**——**在访问日志模式中包含响应时间（`%D`）时这是必需的**。日志存放在相对于应用工作目录的 `logs` 目录，可用 `server.undertow.accesslog.dir` 定制。

##### Jetty（p582）

```properties
server.jetty.accesslog.enabled=true
server.jetty.accesslog.filename=/var/log/jetty-access.log
```

- 默认日志**重定向到 `System.err`**。

#### 18.3.12 Running Behind a Front-end Proxy Server（p582）

- 应用运行在代理、负载均衡器或云中时，请求信息（host、port、scheme…）可能在中途改变：应用可能跑在 `10.10.10.10:8080`，但 HTTP 客户端只应看到 `example.org`。
- **RFC7239 "Forwarded Headers"** 定义了 `Forwarded` HTTP 头；代理可用它提供原始请求的信息。可配置应用读取这些头，并在创建链接、把它们发给客户端（HTTP 302 响应、JSON 文档或 HTML 页面）时自动使用该信息。也有非标准头：`X-Forwarded-Host`、`X-Forwarded-Port`、`X-Forwarded-Proto`、`X-Forwarded-Ssl`、`X-Forwarded-Prefix`。
- 若代理添加了常用的 `X-Forwarded-For` 与 `X-Forwarded-Proto` 头，把 **`server.forward-headers-strategy`** 设为 **`NATIVE`** 即可支持（此时由 Web 服务器本身原生支持该特性）。
- 若这还不够，Spring Framework 提供 **`ForwardedHeaderFilter`**：把 `server.forward-headers-strategy` 设为 **`FRAMEWORK`** 即可把它注册为 servlet filter。

> [!tip] Tomcat + 在代理处终止 SSL
> 若使用 Tomcat 且**在代理处终止 SSL**，应把 `server.tomcat.redirect-context-root` 设为 **`false`**，这样在执行任何重定向之前会先采纳 `X-Forwarded-Proto` 头。
> **默认值差异**：应用运行在 **Cloud Foundry 或 Heroku** 时 `server.forward-headers-strategy` **默认为 `NATIVE`**；**其他所有环境默认为 `NONE`**。

##### Customize Tomcat’s Proxy Configuration（p582）

```properties
server.tomcat.remoteip.remote-ip-header=x-your-remote-ip-header
server.tomcat.remoteip.protocol-header=x-your-protocol-header
```

- Tomcat 还配置了一个**匹配可信任内部代理的正则表达式**（默认见附录 `server.tomcat.remoteip.internal-proxies` 条目），可定制：`server.tomcat.remoteip.internal-proxies=192\\.168\\.\\d{1,3}\\.\\d{1,3}`。

> [!warning] 不要在生产中信任所有代理
> 把 `internal-proxies` 设为**空**可信任所有代理，但**不要在生产环境这么做**。
> 要完全控制 Tomcat `RemoteIpValve` 的配置：关闭自动配置（`server.forward-headers-strategy=NONE`）并用 `WebServerFactoryCustomizer` bean 添加新的 valve 实例。

#### 18.3.13 Enable Multiple Connectors with Tomcat（p583）

```java
@Bean
public WebServerFactoryCustomizer<TomcatServletWebServerFactory> connectorCustomizer() {
    return (tomcat) -> tomcat.addAdditionalTomcatConnectors(createConnector());
}
private Connector createConnector() {
    Connector connector = new Connector("org.apache.coyote.http11.Http11NioProtocol");
    connector.setPort(8081);
    return connector;
}
```

- 可向 `TomcatServletWebServerFactory` 添加 `org.apache.catalina.connector.Connector`，从而允许多个连接器（**包括 HTTP 与 HTTPS 连接器**）。

#### 18.3.14 Enable Tomcat’s MBean Registry（p585）

- 嵌入式 Tomcat 的 MBean registry **默认禁用**（最小化 Tomcat 内存占用）。若想使用 Tomcat 的 MBeans（例如让 Micrometer 用它们暴露指标），必须设置：

```properties
server.tomcat.mbeanregistry.enabled=true
```

#### 18.3.15 Enable Multiple Listeners with Undertow（p586）

- 向 `UndertowServletWebServerFactory` 添加 `UndertowBuilderCustomizer` 并给 `Builder` 添加监听器：

```java
@Bean
public WebServerFactoryCustomizer<UndertowServletWebServerFactory> undertowListenerCustomizer() {
    return (factory) -> factory.addBuilderCustomizers(this::addHttpListener);
}
private Builder addHttpListener(Builder builder) {
    return builder.addHttpListener(8080, "0.0.0.0");
}
```

#### 18.3.16 Create WebSocket Endpoints Using @ServerEndpoint（p587）

- 在使用嵌入式容器的 Spring Boot 应用中要用 `@ServerEndpoint`，**必须声明单个 `ServerEndpointExporter` `@Bean`**：

```java
@Bean
public ServerEndpointExporter serverEndpointExporter() {
    return new ServerEndpointExporter();
}
```

- 该 bean 把任何 `@ServerEndpoint` 标注的 bean 注册到底层 WebSocket 容器。**部署到独立 servlet 容器时该角色由 servlet container initializer 承担，不需要这个 bean。**

### 18.4 Spring MVC（p588）

#### 18.4.1 Write a JSON REST Service（p588）

- 只要 classpath 上有 Jackson2，Spring Boot 应用中的任何 `@RestController` **默认渲染 JSON 响应**：

```java
@RestController
public class MyController {
    @RequestMapping("/thing")
    public MyThing thing() { return new MyThing(); }
}
```

> [!note] 浏览器里可能看到 XML
> 只要 `MyThing` 能被 Jackson2 序列化（普通 POJO 或 Groovy 对象即可），`localhost:8080/thing` 默认提供其 JSON 表示。**在浏览器中你有时可能看到 XML 响应**，因为浏览器倾向于发送偏好 XML 的 accept 头。

#### 18.4.2 Write an XML REST Service（p589）

- classpath 上有 Jackson XML 扩展（`com.fasterxml.jackson.dataformat:jackson-dataformat-xml`）即可用它渲染 XML 响应（前面的 JSON 例子照样工作）。
- 若没有 Jackson XML 扩展但**有 JAXB**，也可渲染 XML，附加要求是 `MyThing` 标注为 **`@XmlRootElement`**；并确保 JAXB 库在项目中（如 `org.glassfish.jaxb:jaxb-runtime`）。

> [!tip] 要服务器返回 XML 而不是 JSON，可能需发送 `Accept: text/xml` 头（或用浏览器）。

#### 18.4.3 Customize the Jackson ObjectMapper（p590）

- Spring MVC（客户端与服务端）用 `HttpMessageConverters` 协商 HTTP exchange 中的内容转换；classpath 有 Jackson 时你会得到 `Jackson2ObjectMapperBuilder` 提供的默认转换器（其实例已被自动配置）。
- 默认创建的 `ObjectMapper`（Jackson XML 转换器则是 `XmlMapper`）具有以下定制属性：

| 特性 | 状态 |
| --- | --- |
| `MapperFeature.DEFAULT_VIEW_INCLUSION` | **禁用** |
| `DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES` | **禁用** |
| `SerializationFeature.WRITE_DATES_AS_TIMESTAMPS` | **禁用** |

**用 environment 配置（Jackson 的六个枚举映射到 environment 属性）**

| 枚举 | 属性 | 取值 |
| --- | --- | --- |
| `com.fasterxml.jackson.databind.DeserializationFeature` | `spring.jackson.deserialization.<feature_name>` | true, false |
| `com.fasterxml.jackson.core.JsonGenerator.Feature` | `spring.jackson.generator.<feature_name>` | true, false |
| `com.fasterxml.jackson.databind.MapperFeature` | `spring.jackson.mapper.<feature_name>` | true, false |
| `com.fasterxml.jackson.core.JsonParser.Feature` | `spring.jackson.parser.<feature_name>` | true, false |
| `com.fasterxml.jackson.databind.SerializationFeature` | `spring.jackson.serialization.<feature_name>` | true, false |
| `com.fasterxml.jackson.annotation.JsonInclude.Include` | `spring.jackson.default-property-inclusion` | always, non_null, non_absent, non_default, non_empty |

- 例：启用 pretty print → `spring.jackson.serialization.indent_output=true`。得益于 **relaxed binding**，`indent_output` 的大小写不必与枚举常量 `INDENT_OUTPUT` 匹配。
- 该 environment 配置应用于**自动配置的 `Jackson2ObjectMapperBuilder` bean**，并作用于由该 builder 创建的任何 mapper（包括自动配置的 `ObjectMapper` bean）。

**其他定制手段**

| 手段 | 说明 |
| --- | --- |
| `Jackson2ObjectMapperBuilderCustomizer` bean | 可排序（**Boot 自己的 customizer order 为 0**），因此可在 Boot 定制之前或之后追加定制 |
| `com.fasterxml.jackson.databind.Module` 类型的 bean | 自动注册到自动配置的 builder，并应用到它创建的所有 `ObjectMapper`——为贡献自定义模块提供全局机制 |
| 完全替换默认 `ObjectMapper` | 定义该类型的 `@Bean` 并标为 **`@Primary`**，或定义 `Jackson2ObjectMapperBuilder` `@Bean`。**两种做法都会禁用 ObjectMapper 的全部自动配置** |
| 提供 `MappingJackson2HttpMessageConverter` `@Bean` | 替换 MVC 配置中的默认值 |

- 另外提供了一个便捷 bean 类型 `HttpMessageConverters`（使用默认 MVC 配置时**始终可用**），它有访问默认与用户增强的消息转换器的有用方法。

#### 18.4.4 Customize the @ResponseBody Rendering（p592）

- 可通过在 Spring Boot context 中添加适当类型的 bean 来贡献额外转换器；若你添加的 bean 类型**本来就会被默认包含**（如 JSON 转换的 `MappingJackson2HttpMessageConverter`），它**替换默认值**。
- 与普通 MVC 用法一样，你提供的任何 `WebMvcConfigurer` bean 也可通过覆写 `configureMessageConverters` 贡献转换器；但与普通 MVC 不同，你**只能提供你需要的额外转换器**（因为 Spring Boot 用同一机制贡献其默认值）。
- 若通过提供自己的 `@EnableWebMvc` 配置来**退出 Spring Boot 默认 MVC 配置**，则可完全接管，用 `WebMvcConfigurationSupport` 的 `getMessageConverters` 手工完成一切。

#### 18.4.5 Handling Multipart File Uploads（p592）

- Spring Boot 采用 servlet 5 的 `jakarta.servlet.http.Part` API 支持文件上传。
- **默认最大值：单文件 1MB，单个请求中文件数据最多 10MB**。可用 `MultipartProperties` 类暴露的属性覆盖这些值、中间数据存储位置（如 `/tmp` 目录）以及**数据刷写到磁盘的阈值**。
- 想指定文件**无限制**：`spring.servlet.multipart.max-file-size=-1`。
- multipart 支持便于在 Spring MVC controller handler 方法中以 `@RequestParam` 标注的 `MultipartFile` 类型参数接收 multipart 编码的文件数据。

> [!tip] 用容器内置支持
> 建议使用**容器内置的 multipart 上传支持**，而不要引入 Apache Commons File Upload 之类的额外依赖。

#### 18.4.6 Switch Off the Spring MVC DispatcherServlet（p593）

- 默认所有内容从应用根路径（`/`）提供；想映射到其他路径：`spring.mvc.servlet.path=/mypath`。
- 若有额外 servlet，可为每个声明 `Servlet` 或 `ServletRegistrationBean` 类型的 `@Bean`，Spring Boot 会透明地把它们注册到容器；由于这样注册，它们**可被映射到 DispatcherServlet 的子上下文而不调用它**。
- 自己配置 `DispatcherServlet` 很少见，但真要做则**必须同时提供一个 `DispatcherServletPath` 类型的 `@Bean`** 来给出自定义 DispatcherServlet 的路径。

#### 18.4.7 Switch off the Default MVC Configuration（p593）

- 完全接管 MVC 配置的最简单方式：提供自己的 `@Configuration` 并加 **`@EnableWebMvc`**，这样所有 MVC 配置都归你掌控。

#### 18.4.8 Customize ViewResolvers（p593）

- `ViewResolver` 是 **Spring MVC** 的核心组件，把 `@Controller` 中的视图名翻译成实际的 `View` 实现；主要用于 UI 应用而非 REST 风格服务（`View` 不用于渲染 `@ResponseBody`）。
- `DispatcherServlet` 使用它在 application context 中找到的**所有** resolver，**依次尝试**直到得到结果；添加自己的 resolver 时要注意顺序与位置。

**`WebMvcAutoConfiguration` 添加的 ViewResolver**

| bean 名 | 类 | 说明 |
| --- | --- | --- |
| `defaultViewResolver` | `InternalResourceViewResolver` | 定位可用 `DefaultServlet` 渲染的物理资源（含静态资源与 JSP 页面）。对视图名加前缀与后缀后在 servlet context 中查找该路径的物理资源；前缀后缀**默认都为空**，可通过 **`spring.mvc.view.prefix` / `spring.mvc.view.suffix`** 外部配置。可提供同类型的 bean 覆盖它 |
| `beanNameViewResolver` | `BeanNameViewResolver` | 视图 resolver 链中的有用成员，拾取与被解析 `View` **同名的 bean**。通常不需要覆盖或替换 |
| `viewResolver` | `ContentNegotiatingViewResolver` | **仅当确实存在 `View` 类型的 bean 时才添加**。它是组合 resolver，委托给其他所有 resolver 并尝试匹配客户端发送的 `Accept` HTTP 头。可通过定义名为 `viewResolver` 的 bean 关闭它 |
| `thymeleafViewResolver` | `ThymeleafViewResolver` | 用前缀 **`spring.thymeleaf.prefix`**（默认 `classpath:/templates/`）与后缀 **`spring.thymeleaf.suffix`**（默认 `.html`）包围视图名查找资源。可用同名 bean 覆盖 |
| `freeMarkerViewResolver` | `FreeMarkerViewResolver` | 在 loader path（外部化为 `spring.freemarker.templateLoaderPath`，默认 `classpath:/templates/`）中查找；前缀 `spring.freemarker.prefix`（默认空）、后缀 `spring.freemarker.suffix`（默认 **`.ftlh`**）。可用同名 bean 覆盖 |
| `groovyMarkupViewResolver` | `GroovyMarkupViewResolver` | classpath 有 `groovy-templates` 时；前缀 `spring.groovy.template.prefix`（默认 `classpath:/templates/`）、后缀 `spring.groovy.template.suffix`（默认 **`.tpl`**） |
| `mustacheViewResolver` | `MustacheViewResolver` | 前缀 `spring.mustache.prefix`（默认 `classpath:/templates/`）、后缀 `spring.mustache.suffix`（默认 **`.mustache`**） |

### 18.5 Jersey（p594）

#### 18.5.1 Secure Jersey endpoints with Spring Security（p595）

- Spring Security 保护 Jersey web 应用的方式与保护 Spring MVC 应用基本相同。但若想在 Jersey 上使用 Spring Security 的**方法级安全**，必须配置 Jersey 使用 **`setStatus(int)` 而不是 `sendError(int)`**——这可防止 Jersey 在 Spring Security 有机会向客户端报告认证/授权失败之前就提交响应。
- 必须在应用的 `ResourceConfig` bean 上把 **`jersey.config.server.response.setStatusOverSendError`** 设为 `true`：

```java
@Component
public class JerseySetStatusOverSendErrorConfig extends ResourceConfig {
    public JerseySetStatusOverSendErrorConfig() {
        register(Endpoint.class);
        setProperties(Collections.singletonMap("jersey.config.server.response.setStatusOverSendError", true));
    }
}
```

#### 18.5.2 Use Jersey Alongside Another Web Framework（p595）

- 要让 Jersey 与另一个 web 框架（如 Spring MVC）并存，应配置成**让 Jersey 允许其他框架处理它无法处理的请求**。两步：
  1. 把 **`spring.jersey.type`** 设为 **`filter`**（让 Jersey 用 filter 而非 servlet）；
  2. 配置 `ResourceConfig` **转发会导致 404 的请求**：

```java
@Component
public class JerseyConfig extends ResourceConfig {
    public JerseyConfig() {
        register(Endpoint.class);
        property(ServletProperties.FILTER_FORWARD_ON_404, true);
    }
}
```

### 18.6 HTTP Clients（p596）

#### 18.6.1 Configure RestTemplate to Use a Proxy（p596）

- 用 `RestTemplateCustomizer` 配合 `RestTemplateBuilder` 构建定制的 `RestTemplate`——这是创建配置为使用代理的 `RestTemplate` 的**推荐方式**。代理配置的具体细节取决于所使用的底层 client request factory。

#### 18.6.2 Configure the TcpClient used by a Reactor Netty-based WebClient（p596）

- classpath 上有 Reactor Netty 时会自动配置基于 Reactor Netty 的 `WebClient`；要定制客户端对网络连接的处理，**提供一个 `ClientHttpConnector` bean**（下例配置 60 秒连接超时并添加 `ReadTimeoutHandler`）：

```java
@Bean
ClientHttpConnector clientHttpConnector(ReactorResourceFactory resourceFactory) {
    HttpClient httpClient = HttpClient.create(resourceFactory.getConnectionProvider())
            .runOn(resourceFactory.getLoopResources())
            .option(ChannelOption.CONNECT_TIMEOUT_MILLIS, 60000)
            .doOnConnected((connection) -> connection.addHandlerLast(new ReadTimeoutHandler(60)));
    return new ReactorClientHttpConnector(httpClient);
}
```

> [!tip] 用 ReactorResourceFactory 共享资源
> 注意用 `ReactorResourceFactory` 提供 connection provider 与 event loop 资源，**确保接收请求的服务端与发起请求的客户端高效共享资源**。

### 18.7 Logging（p598）

- Spring Boot **没有强制的日志依赖**，除了 Commons Logging API（通常由 Spring Framework 的 `spring-jcl` 模块提供）。要用 Logback，需把 logback 与 `spring-jcl` 加入 classpath —— 推荐途径是 starters，它们都依赖 `spring-boot-starter-logging`。web 应用只需 `spring-boot-starter-web`，因为它传递依赖 logging starter。
- Spring Boot 有 `LoggingSystem` 抽象，尝试**根据 classpath 内容**配置日志；**Logback 可用时是第一选择**。
- 若只需设置各 logger 的级别，可在 `application.properties` 中用 `logging.level` 前缀：

```properties
logging.level.org.springframework.web=debug
logging.level.org.hibernate=error
```

- 也可用 `logging.file.name` 设置（除控制台外）写入日志的文件位置。
- 更细粒度配置需用相应 `LoggingSystem` 支持的**原生配置格式**；默认 Spring Boot 从该系统默认位置取原生配置（Logback 为 `classpath:logback.xml`），可用 `logging.config` 设置配置文件位置。

#### 18.7.1 Configure Logback for Logging（p599）

- 需要超出 `application.properties` 能力的 logback 定制时需添加标准 logback 配置文件：可在 classpath 根加 `logback.xml`；想用 **Spring Boot Logback 扩展**则用 `logback-spring.xml`。
- Spring Boot 在 `org/springframework/boot/logging/logback/` 下提供若干可 include 到你自己配置中的配置：

| 文件 | 作用 |
| --- | --- |
| `defaults.xml` | 提供 conversion rules、pattern properties 与常见 logger 配置 |
| `console-appender.xml` | 用 `CONSOLE_LOG_PATTERN` 添加 `ConsoleAppender` |
| `file-appender.xml` | 用 `FILE_LOG_PATTERN` 与 `ROLLING_FILE_NAME_PATTERN` 及适当设置添加 `RollingFileAppender` |
| `base.xml`（legacy） | 为兼容早期 Spring Boot 版本提供 |

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <include resource="org/springframework/boot/logging/logback/defaults.xml"/>
    <include resource="org/springframework/boot/logging/logback/console-appender.xml"/>
    <root level="INFO">
        <appender-ref ref="CONSOLE" />
    </root>
    <logger name="org.springframework.web" level="DEBUG"/>
</configuration>
```

**可在 logback 配置中使用的 System properties（由 `LoggingSystem` 创建）**

| 属性 | 含义 |
| --- | --- |
| `${PID}` | 当前进程 ID |
| `${LOG_FILE}` | 是否在 Boot 外部配置中设置了 `logging.file.name` |
| `${LOG_PATH}` | 是否设置了 `logging.file.path`（日志文件所在目录） |
| `${LOG_EXCEPTION_CONVERSION_WORD}` | 是否设置了 `logging.exception-conversion-word` |
| `${ROLLING_FILE_NAME_PATTERN}` | 是否设置了 `logging.pattern.rolling-file-name` |

- Spring Boot 还通过自定义 Logback converter 提供漂亮的 **ANSI 彩色终端输出**（但日志文件中没有）；参考 `defaults.xml` 中的 `CONSOLE_LOG_PATTERN`。
- classpath 上有 Groovy 时应也可用 `logback.groovy` 配置 Logback，**若存在则优先使用**。

> [!warning] Groovy 配置不支持 Spring 扩展
> **Groovy 配置不支持 Spring 扩展**，任何 `logback-spring.groovy` 文件**不会被检测到**。

##### Configure Logback for File-only Output（p600）

- 想禁用控制台日志、只写文件，需要一个自定义 `logback-spring.xml`：**导入 `file-appender.xml` 但不导入 `console-appender.xml`**，并定义 `LOG_FILE` 属性：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <include resource="org/springframework/boot/logging/logback/defaults.xml" />
    <property name="LOG_FILE" value="${LOG_FILE:-${LOG_PATH:-${LOG_TEMP:-${java.io.tmpdir:-/tmp}}/}spring.log}"/>
    <include resource="org/springframework/boot/logging/logback/file-appender.xml" />
    <root level="INFO">
        <appender-ref ref="FILE" />
    </root>
</configuration>
```

- 同时需在 `application.properties` 中加 `logging.file.name=myapplication.log`。

#### 18.7.2 Configure Log4j for Logging（p601）

- classpath 上有 Log4j 2 时 Spring Boot 支持用它做日志配置。用 starters 组装依赖时**必须排除 Logback 再引入 Log4j 2**；不用 starters 时除 Log4j 2 外至少还要提供 `spring-jcl`。

```xml
<dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-web</artifactId></dependency>
<dependency>
    <groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter</artifactId>
    <exclusions>
        <exclusion>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-logging</artifactId>
        </exclusion>
    </exclusions>
</dependency>
<dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-log4j2</artifactId></dependency>
```

**Gradle 用 module replacement**

```groovy
dependencies {
    implementation "org.springframework.boot:spring-boot-starter-log4j2"
    modules {
        module("org.springframework.boot:spring-boot-starter-logging") {
            replacedBy("org.springframework.boot:spring-boot-starter-log4j2", "Use Log4j2 instead of Logback")
        }
    }
}
```

> [!note] 两个注意
> ① Log4j starters 收集了常见日志需求的依赖（例如让 Tomcat 用 `java.util.logging` 但用 Log4j 2 配置输出）。
> ② 要确保用 `java.util.logging` 执行的 debug 日志被路由到 Log4j 2，需把系统属性 **`java.util.logging.manager`** 设为 **`org.apache.logging.log4j.jul.LogManager`** 来配置其 JDK logging adapter。

##### Use YAML or JSON to Configure Log4j 2（p602）

| 格式 | 依赖 | 文件名 |
| --- | --- | --- |
| YAML | `com.fasterxml.jackson.core:jackson-databind` + `com.fasterxml.jackson.dataformat:jackson-dataformat-yaml` | `log4j2.yaml`、`log4j2.yml` |
| JSON | `com.fasterxml.jackson.core:jackson-databind` | `log4j2.json`、`log4j2.jsn` |

##### Use Composite Configuration to Configure Log4j 2（p603）
用 **`logging.log4j2.config.override`** 配置一个或多个**次要配置文件**的位置，它们会与主配置合并（主配置来源可以是 Spring Boot 默认值、`log4j.xml` 之类的标准位置，或 `logging.config` 配置的位置）。

### 18.8 Data Access（p603）

#### 18.8.1 Configure a Custom DataSource（p603）

- 配置自己的 `DataSource`：在配置中定义该类型的 `@Bean`。Spring Boot 在**任何需要 DataSource 的地方复用你的 DataSource**，包括数据库初始化。需要外部化设置时可把 `DataSource` 绑定到 environment。

```java
@Bean
@ConfigurationProperties(prefix = "app.datasource")
public SomeDataSource dataSource() {
    return new SomeDataSource();
}
```

```properties
app.datasource.url=jdbc:h2:mem:mydb
app.datasource.username=sa
app.datasource.pool-size=30
```

- 假设 `SomeDataSource` 有 URL、username、pool size 的常规 JavaBean 属性，这些设置会在 DataSource 对其他组件可用之前**自动绑定**。
- Spring Boot 还提供工具类 **`DataSourceBuilder`**，可创建标准数据源之一（若在 classpath 上）：builder 能**基于 classpath 上的可用项检测用哪个**，并**基于 JDBC URL 自动检测 driver**。

```java
@Bean
@ConfigurationProperties("app.datasource")
public DataSource dataSource() {
    return DataSourceBuilder.create().build();
}
```

> [!warning] Hikari 没有 `url` 属性
> 有个坑：因为**连接池的实际类型未暴露**，元数据中不会为你的自定义 `DataSource` 生成 key，**IDE 中也没有补全**（`DataSource` 接口不暴露任何属性）。而且若 classpath 上有 **Hikari**，上面的基本 setup **不起作用**——因为 Hikari **没有 `url` 属性**（但有 **`jdbcUrl`**）。此时必须改成：

```properties
app.datasource.jdbc-url=jdbc:mysql://localhost/test
app.datasource.username=dbuser
app.datasource.password=dbpass
app.datasource.pool-size=30
```

- 解决办法：强制连接池**使用并返回专门的实现**而非 `DataSource`。运行时不能改实现，但选项列表会明确。

```java
@Bean
@ConfigurationProperties("app.datasource")
public HikariDataSource dataSource() {
    return DataSourceBuilder.create().type(HikariDataSource.class).build();
}
```

- 更进一步可利用 `DataSourceProperties` 的能力（**未提供 URL 时提供带合理用户名密码的默认嵌入式数据库**）：

```java
@Bean
@Primary
@ConfigurationProperties("app.datasource")
public DataSourceProperties dataSourceProperties() {
    return new DataSourceProperties();
}
@Bean
@ConfigurationProperties("app.datasource.configuration")
public HikariDataSource dataSource(DataSourceProperties properties) {
    return properties.initializeDataSourceBuilder().type(HikariDataSource.class).build();
}
```

```properties
app.datasource.url=jdbc:mysql://localhost/test
app.datasource.username=dbuser
app.datasource.password=dbpass
app.datasource.configuration.maximum-pool-size=30
```

> [!note] 与默认行为对齐
> 该 setup 与 Spring Boot 默认行为同步，区别只是（在代码中）选定了专用连接池，其设置暴露在 `app.datasource.configuration` 子命名空间下。**`DataSourceProperties` 会帮你做 url/jdbcUrl 转换**，所以仍可写 `app.datasource.url`。
> Spring Boot 会把 Hikari 专属设置暴露到 `spring.datasource.hikari`；此例用更通用的 `configuration` 子命名空间是因为该例不支持多数据源实现。
> 由于自定义配置选择用 Hikari，**`app.datasource.type` 无效**——builder 会用你可能设置的值初始化，然后被 `.type()` 调用覆盖。

#### 18.8.2 Configure Two DataSources（p610）

- 需要多个数据源时可用上一节的技巧，但**必须把其中一个 `DataSource` 实例标为 `@Primary`**，因为后续各种自动配置期望能按类型获取到唯一一个。若你创建了自己的 `DataSource`，自动配置会退让。

```java
@Bean
@Primary
@ConfigurationProperties("app.datasource.first")
public DataSourceProperties firstDataSourceProperties() { return new DataSourceProperties(); }

@Bean
@Primary
@ConfigurationProperties("app.datasource.first.configuration")
public HikariDataSource firstDataSource(DataSourceProperties firstDataSourceProperties) {
    return firstDataSourceProperties.initializeDataSourceBuilder().type(HikariDataSource.class).build();
}

@Bean
@ConfigurationProperties("app.datasource.second")
public BasicDataSource secondDataSource() {
    return DataSourceBuilder.create().type(BasicDataSource.class).build();
}
```

```properties
app.datasource.first.url=jdbc:mysql://localhost/first
app.datasource.first.username=dbuser
app.datasource.first.password=dbpass
app.datasource.first.configuration.maximum-pool-size=30
app.datasource.second.url=jdbc:mysql://localhost/second
app.datasource.second.username=dbuser
app.datasource.second.password=dbpass
app.datasource.second.max-total=30
```

> [!tip] `firstDataSourceProperties` 必须标 `@Primary`
> 这样数据库初始化器特性才会用你的副本（若你使用初始化器）。

- 第二个数据源也可用同样思路（各自 `DataSourceProperties` + `@Qualifier` 注入），每个 `configuration` 子命名空间按所选实现提供高级设置。

#### 18.8.3 Use Spring Data Repositories（p616）

- Spring Data 可为各种 `@Repository` 接口创建实现；只要这些 `@Repository` 位于 `@EnableAutoConfiguration` 类的**同一包（或子包）**中，Spring Boot 就会替你处理一切。
- 多数应用只需把正确的 Spring Data 依赖放到 classpath 上：`spring-boot-starter-data-jpa`（JPA）、`spring-boot-starter-data-mongodb`（MongoDB）等。
- Spring Boot 基于它找到的 `@EnableAutoConfiguration` **猜测** `@Repository` 定义的位置；要更多控制用 `@EnableJpaRepositories`（来自 Spring Data JPA）。

#### 18.8.4 Separate @Entity Definitions from Spring Configuration（p616）

```java
@Configuration(proxyBeanMethods = false)
@EnableAutoConfiguration
@EntityScan(basePackageClasses = City.class)
public class MyApplication { }
```

#### 18.8.5 Configure JPA Properties（p617）

- Spring Data JPA 已提供一些**厂商无关**的配置选项（如 SQL 日志），Spring Boot 把这些选项以及若干 Hibernate 选项暴露为外部配置属性；其中一些会**根据上下文自动检测**，不必设置。
- **`spring.jpa.hibernate.ddl-auto` 是特例**（默认值依运行时条件而不同）：**使用嵌入式数据库且没有 schema manager（如 Liquibase 或 Flyway）处理 `DataSource` 时默认 `create-drop`；其他所有情况默认 `none`**。
- 使用的 dialect 由 JPA provider 检测；想自己设置用 `spring.jpa.database-platform`。

```properties
spring.jpa.hibernate.naming.physical-strategy=com.example.MyPhysicalNamingStrategy
spring.jpa.show-sql=true
```

- 此外，`spring.jpa.properties.*` 下的所有属性在创建 local `EntityManagerFactory` 时**作为普通 JPA 属性传递（前缀被剥离）**。

> [!warning] `spring.jpa.properties.*` 不做 relaxed binding
> 必须确保 `spring.jpa.properties.*` 下定义的名字**与 JPA provider 期望的完全一致**——Spring Boot **不会**对这些条目做任何 relaxed binding。
> 例如要配置 Hibernate batch size 必须用 **`spring.jpa.properties.hibernate.jdbc.batch_size`**；用 `batchSize` 或 `batch-size` 等其他形式 **Hibernate 不会应用该设置**。
> 需要对 Hibernate 属性做高级定制时，考虑注册 **`HibernatePropertiesCustomizer`** bean（在创建 `EntityManagerFactory` 之前调用，**优先于自动配置应用的一切**）。

#### 18.8.6 Configure Hibernate Naming Strategy（p618）

- Hibernate 用两种不同的命名策略把对象模型中的名字映射到数据库名。可用 `spring.jpa.hibernate.naming.physical-strategy` 与 `spring.jpa.hibernate.naming.implicit-strategy` 分别配置 physical 与 implicit 策略实现类的全限定名；**若 application context 中有 `ImplicitNamingStrategy` 或 `PhysicalNamingStrategy` bean，Hibernate 会自动配置为使用它们**。
- **默认 Spring Boot 用 `CamelCaseToUnderscoresNamingStrategy` 配置 physical 命名策略**：所有点替换为下划线，camel case 也替换为下划线；且**默认所有表名生成为小写**（`TelephoneNumber` 实体 → `telephone_number` 表）。

```java
@Bean
public CamelCaseToUnderscoresNamingStrategy caseSensitivePhysicalNamingStrategy() {
    return new CamelCaseToUnderscoresNamingStrategy() {
        @Override
        protected boolean isCaseInsensitive(JdbcEnvironment jdbcEnvironment) {
            return false;      // schema 需要混合大小写标识符时
        }
    };
}
```

- 想用 **Hibernate 5 的默认**行为：`spring.jpa.hibernate.naming.physical-strategy=org.hibernate.boot.model.naming.PhysicalNamingStrategyStandardImpl`（或配置同类型的 bean）。

#### 18.8.7 Configure Hibernate Second-Level Caching（p620）

- Hibernate 二级缓存可为多种 cache provider 配置。**与其让 Hibernate 再次查找 cache provider，不如尽可能提供 context 中已有的那个**。
- 用 JCache：先确保 classpath 上有 `org.hibernate.orm:hibernate-jcache`，然后添加 `HibernatePropertiesCustomizer` bean：

```java
@Bean
public HibernatePropertiesCustomizer hibernateSecondLevelCacheCustomizer(JCacheCacheManager cacheManager) {
    return (properties) -> properties.put(ConfigSettings.CACHE_MANAGER, cacheManager.getCacheManager());
}
```

- 该 customizer 会配置 Hibernate 使用**与应用相同的 `CacheManager`**；也可使用独立的 `CacheManager` 实例。

#### 18.8.8 Use Dependency Injection in Hibernate Components（p621）

- 默认 Spring Boot 注册一个使用 `BeanFactory` 的 `BeanContainer` 实现，使 **converters 与 entity listeners 可以使用常规依赖注入**。可注册 `HibernatePropertiesCustomizer` **移除或修改 `hibernate.resource.beans.container` 属性**来禁用或调整该行为。

#### 18.8.9 Use a Custom EntityManagerFactory（p622）

- 要完全控制 `EntityManagerFactory` 的配置，需添加一个名为 **`entityManagerFactory`** 的 `@Bean`；**存在该类型的 bean 时 Spring Boot 自动配置会关闭它的 entity manager**。

#### 18.8.10 Using Multiple EntityManagerFactories（p622）

- 对多个数据源使用 JPA 时，通常每个数据源需要一个 `EntityManagerFactory`。可用 Spring ORM 的 `LocalContainerEntityManagerFactoryBean` 配置，也可复用 `JpaProperties` 为各 `EntityManagerFactory` 绑定设置：

```java
@Bean
@ConfigurationProperties("app.jpa.first")
public JpaProperties firstJpaProperties() { return new JpaProperties(); }

@Bean
public LocalContainerEntityManagerFactoryBean firstEntityManagerFactory(DataSource firstDataSource,
        JpaProperties firstJpaProperties) {
    EntityManagerFactoryBuilder builder = createEntityManagerFactoryBuilder(firstJpaProperties);
    return builder.dataSource(firstDataSource).packages(Order.class).persistenceUnit("firstDs").build();
}
```

> [!warning] 自建会丢失自动配置的定制
> 当你自己为 `LocalContainerEntityManagerFactoryBean` 创建 bean 时，**创建自动配置的 `LocalContainerEntityManagerFactoryBean` 期间应用的任何定制都会丢失**。例如对 Hibernate，`spring.jpa.hibernate` 前缀下的任何属性**不会自动应用**到你的 bean；若你依赖这些属性配置命名策略或 DDL 模式，必须**显式配置**。

- 还需为**每个** `EntityManagerFactory` 配置 `JpaTransactionManager`（或用一个跨越两者的 JTA transaction manager）。
- 使用 Spring Data 时要相应配置 `@EnableJpaRepositories`：

```java
@Configuration(proxyBeanMethods = false)
@EnableJpaRepositories(basePackageClasses = Order.class, entityManagerFactoryRef = "firstEntityManagerFactory")
public class OrderConfiguration { }
```

#### 18.8.11 Use a Traditional persistence.xml File（p626）

- **Spring Boot 默认不会搜索或使用 `META-INF/persistence.xml`**。想用传统 `persistence.xml`，需定义自己的 `LocalEntityManagerFactoryBean` 类型 `@Bean`（**ID 为 `entityManagerFactory`**）并在其中设置 persistence unit 名。默认设置见 `JpaBaseConfiguration`。

#### 18.8.12 Use Spring Data JPA and Mongo Repositories（p626）

- Spring Data JPA 与 Spring Data Mongo 都能自动为你创建 Repository 实现。两者**同时在 classpath** 时可能需要额外配置告诉 Spring Boot 创建哪些 repository。最显式的方式是用标准 Spring Data 注解 **`@EnableJpaRepositories`** 与 **`@EnableMongoRepositories`** 并给出 Repository 接口的位置。
- 也可用标志 **`spring.data.*.repositories.enabled`** 与 **`spring.data.*.repositories.type`** 在外部配置中开关自动配置的 repository（例如想关闭 Mongo repositories 但仍使用自动配置的 `MongoTemplate`）。
- 其他自动配置的 Spring Data repository 类型（Elasticsearch、Solr 等）存在同样的障碍与同样的特性，改注解名与标志名即可。

#### 18.8.13 Customize Spring Data’s Web Support（p627）

- Spring Data 提供 web 支持以简化在 web 应用中使用 Spring Data repository；Spring Boot 在 **`spring.data.web`** 命名空间提供属性定制其配置。

> [!note] 使用 Spring Data REST 时必须改用 **`spring.data.rest`** 命名空间中的属性。

#### 18.8.14 Expose Spring Data Repositories as REST Endpoint（p627）

- Spring Data REST 可把 Repository 实现暴露为 REST 端点（前提是应用已启用 Spring MVC）。Spring Boot 暴露一组有用属性（来自 `spring.data.rest` 命名空间）来定制 `RepositoryRestConfiguration`；需要额外定制则用 `RepositoryRestConfigurer` bean。

> [!note] `RepositoryRestConfigurer` 的顺序
> 若未指定 order，自定义 `RepositoryRestConfigurer` 会在 Spring Boot 内部使用的那个**之后**运行；若需指定 order，确保它**大于 0**。

#### 18.8.15 Configure a Component that is Used by JPA（p627）

- 想配置 JPA 使用的组件，需确保**该组件在 JPA 之前初始化**。组件是自动配置时 Spring Boot 会处理（例如 Flyway 自动配置时，Hibernate 被配置为依赖 Flyway，使 Flyway 有机会在 Hibernate 尝试使用数据库前初始化它）。
- 自己配置组件时，可用 **`EntityManagerFactoryDependsOnPostProcessor`** 子类便捷地建立必要依赖。例如用 Hibernate Search + Elasticsearch 作为 index manager 时，任何 `EntityManagerFactory` bean 都必须配置为依赖 `elasticsearchClient` bean：

```java
@Component
public class ElasticsearchEntityManagerFactoryDependsOnPostProcessor
        extends EntityManagerFactoryDependsOnPostProcessor {
    public ElasticsearchEntityManagerFactoryDependsOnPostProcessor() {
        super("elasticsearchClient");
    }
}
```

#### 18.8.16 Configure jOOQ with Two DataSources（p627）

- 需要在多个数据源上使用 jOOQ 时，应为每个创建自己的 `DSLContext`（详见 `JooqAutoConfiguration`）。

> [!tip] 可复用的两个类
> `JooqExceptionTranslator` 与 `SpringTransactionProvider` 可复用，以提供与单 `DataSource` 自动配置类似的功能。

### 18.9 Database Initialization（p628）

> [!tip] 建议用单一机制生成 schema
> SQL 数据库可按技术栈不同以不同方式初始化；当然若数据库是独立进程也可手工做。**推荐使用单一机制做 schema 生成**。

#### 18.9.1 Initialize a Database Using JPA（p629）

- JPA 有 DDL 生成特性，可配置为启动时对数据库运行，由两个外部属性控制：

| 属性 | 说明 |
| --- | --- |
| `spring.jpa.generate-ddl`（boolean） | 开关该特性，**厂商无关** |
| `spring.jpa.hibernate.ddl-auto`（enum） | Hibernate 特性，以更细粒度控制行为 |

#### 18.9.2 Initialize a Database Using Hibernate（p629）

- 可显式设置 `spring.jpa.hibernate.ddl-auto`，标准 Hibernate 取值为 **`none`、`validate`、`update`、`create`、`create-drop`**。
- Spring Boot 根据它是否认为你的数据库是嵌入式的来选默认值：**未检测到 schema manager 时默认 `create-drop`，其他所有情况默认 `none`**。嵌入式数据库通过查看 **Connection 类型与 JDBC url** 来检测——**`hsqldb`、`h2`、`derby` 是候选，其他不是**。

> [!warning] 从内存库切到真实库时不要做假设
> 从内存数据库切换到「真实」数据库时要小心，不要对新平台上表和数据的存在性做假设——要么**显式设置 `ddl-auto`**，要么用其他机制初始化数据库。

- 可通过启用 `org.hibernate.SQL` logger 输出 schema 创建（**启用 debug 模式时会自动为你做这件事**）。
- 另外，若 Hibernate **从头创建 schema**（即 `ddl-auto` 为 `create` 或 `create-drop`），classpath 根下名为 **`import.sql`** 的文件会在启动时执行。这对 demo 和测试有用（若谨慎的话），但**生产环境可能不希望它在 classpath 上**——这是 Hibernate 特性，与 Spring 无关。

#### 18.9.3 Initialize a Database Using Basic SQL Scripts（p629）

- Spring Boot 可自动创建 JDBC `DataSource` 或 R2DBC `ConnectionFactory` 的 schema（DDL 脚本）并初始化它（DML 脚本）。它从标准根 classpath 位置加载 SQL：分别是 **`schema.sql`** 与 **`data.sql`**。
- 此外还会处理 **`schema-${platform}.sql`** 与 **`data-${platform}.sql`**（若存在），`platform` 取自 **`spring.sql.init.platform`** —— 可按需切换到数据库专属脚本（如 `hsqldb`、`h2`、`oracle`、`mysql`、`postgresql` 等厂商名）。

| 属性 | 说明 |
| --- | --- |
| `spring.sql.init.mode` | **默认仅在使用嵌入式内存数据库时执行 SQL 初始化**；设 `always` 则无论类型都初始化；设 `never` 则禁用 |
| `spring.sql.init.continue-on-error` | 默认 Spring Boot **启用脚本初始化器的 fail-fast 特性**（脚本导致异常则应用启动失败），可用此属性调整 |

- 基于脚本的 `DataSource` 初始化**默认在创建任何 JPA `EntityManagerFactory` bean 之前执行**：`schema.sql` 可为 JPA 管理的实体建 schema，`data.sql` 可填充数据。
- **不推荐**混用多种数据源初始化技术；若想让脚本初始化**建立在 Hibernate 建好的 schema 之上**，设 **`spring.jpa.defer-datasource-initialization=true`** —— 这会把数据源初始化推迟到任何 `EntityManagerFactory` bean 创建并初始化之后。

> [!warning] 不要与 Flyway / Liquibase 混用
> 若使用更高级的数据库迁移工具（Flyway 或 Liquibase），应**只用它们**来创建和初始化 schema。**不推荐**在 Flyway/Liquibase 之外同时使用基础的 `schema.sql` 与 `data.sql`，**该支持将在未来版本中移除**。

#### 18.9.4 Initialize a Spring Batch Database（p630）

- Spring Batch 自带面向大多数流行数据库平台的 SQL 初始化脚本；Spring Boot 可检测数据库类型并在启动时执行（**使用嵌入式数据库时默认发生**）。对任何数据库类型也可启用：`spring.batch.jdbc.initialize-schema=always`；显式关闭用 `never`。

#### 18.9.5 Use a Higher-level Database Migration Tool（p631）

Spring Boot 支持两个更高级的迁移工具：**Flyway** 与 **Liquibase**。

##### Execute Flyway Database Migrations on Startup（p631）

- 把 `org.flywaydb:flyway-core` 加入 classpath 即自动在启动时运行 Flyway 迁移。
- 迁移通常是形如 **`V<VERSION>__<NAME>.sql`** 的脚本（`<VERSION>` 为下划线分隔的版本，如 `1` 或 `2_1`）；默认位于 **`classpath:db/migration`**，可用 `spring.flyway.locations` 修改（逗号分隔的一个或多个 `classpath:` 或 `filesystem:` 位置）。

```properties
spring.flyway.locations=classpath:db/migration,filesystem:/opt/migration
```

- 还可用特殊占位符 **`{vendor}`** 使用厂商专属脚本：`spring.flyway.locations=classpath:db/migration/{vendor}` → 按数据库类型设置目录（如 MySQL 用 `db/migration/mysql`），支持的数据库列表见 `DatabaseDriver`。
- 迁移也可用 **Java** 编写：任何实现 `JavaMigration` 的 bean 都会被自动配置到 Flyway。
- `FlywayProperties` 提供 Flyway 的大部分设置以及少量附加属性（可禁用迁移或关闭位置检查）；更多控制可注册 `FlywayConfigurationCustomizer` bean。
- Spring Boot 调用 `Flyway.migrate()` 执行迁移；想要更多控制可提供实现 `FlywayMigrationStrategy` 的 `@Bean`。
- **回调**：SQL 回调把脚本放在 `classpath:db/migration`；Java 回调创建实现 `Callback` 的 bean（自动注册，可用 `@Order` 或 `Ordered` 排序）。实现**已废弃的** `FlywayCallback` 接口的 bean 也会被检测到，但**不能与 `Callback` bean 同时使用**。
- **数据源选择**：默认 Flyway 自动装配 context 中的 **`@Primary` `DataSource`** 并用于迁移；想用别的 `DataSource` 可创建一个并把其 `@Bean` 标为 **`@FlywayDataSource`**（若还想有两个数据源，记得再建一个并标 `@Primary`）。
- 也可用 Flyway 原生 `DataSource`：在外部属性中设置 `spring.flyway.[url,user,password]`；**设置 `spring.flyway.url` 或 `spring.flyway.user` 之一即足以让 Flyway 使用自己的 `DataSource`**；三个属性中未设置的将使用对应 `spring.datasource` 属性的值。
- 还可用 Flyway 为特定场景提供数据：把测试专属迁移放在 `src/test/resources`，它们**仅在应用为测试而启动时运行**；也可用 profile 专属配置定制 `spring.flyway.locations`（如在 `application-dev.properties` 中设 `classpath:/db/migration,classpath:/dev/db/migration`，则 `dev/db/migration` 中的迁移只在 dev profile 激活时运行）。

##### Execute Liquibase Database Migrations on Startup（p632）

- 把 `org.liquibase:liquibase-core` 加入 classpath 即自动运行。

> [!warning] 默认同时在主启动与测试前运行
> 加入 `org.liquibase:liquibase-core` 后，**默认在应用启动时和测试运行前都会执行数据库迁移**。可用 `spring.liquibase.enabled` 在主配置与测试配置中设不同值来自定义。**不可能用两种不同的方式初始化数据库**（例如启动时用 Liquibase、测试时用 JPA）。

- 默认主 change log 从 **`db/changelog/db.changelog-master.yaml`** 读取，可用 `spring.liquibase.change-log` 改位置；除 YAML 外还支持 **JSON、XML、SQL** 格式。
- **数据源选择**：默认自动装配 `@Primary` `DataSource`；想换则创建并把 `@Bean` 标为 **`@LiquibaseDataSource`**（两个数据源时记得另一个标 `@Primary`）；也可用原生 `DataSource`：`spring.liquibase.[driver-class-name,url,user,password]`（设 `url` 或 `user` 之一即可；未设置的用对应 `spring.datasource` 值）。可用设置详见 `LiquibaseProperties`（contexts、default schema 等）。

#### 18.9.6 Depend Upon an Initialized Database（p633）

- 数据库初始化在应用启动时作为 application context refresh 的一部分执行。为让已初始化的数据库能在启动期间被访问，**充当数据库初始化器的 bean 与要求数据库已初始化的 bean 会被自动检测**，后者的初始化被配置为依赖前者。若启动期间你的应用尝试访问尚未初始化的数据库，可配置额外的检测。

##### Detect a Database Initializer（p633）

Spring Boot 会自动检测**下列类型**的、会初始化 SQL 数据库的 bean：

- `DataSourceScriptDatabaseInitializer`、`EntityManagerFactory`、`Flyway`、`FlywayMigrationInitializer`、`R2dbcScriptDatabaseInitializer`、`SpringLiquibase`
- 使用第三方 starter 时它可能提供 detector 使其他类型的 bean 也被自动检测；要让其他 bean 被检测，在 `META-INF/spring.factories` 中注册 `DatabaseInitializerDetector` 实现。

##### Detect a Bean That Depends On Database Initialization（p633）

Spring Boot 会自动检测**下列类型**的、依赖数据库初始化的 bean：

- `AbstractEntityManagerFactoryBean`（除非 `spring.jpa.defer-datasource-initialization` 设为 `true`）、`DSLContext`（jOOQ）、`EntityManagerFactory`（除非同上设为 `true`）、`JdbcOperations`、`NamedParameterJdbcOperations`
- 要让其他 bean 被检测，在 `META-INF/spring.factories` 注册 `DependsOnDatabaseInitializationDetector` 实现；**或者**在 bean 的类或其 `@Bean` 方法上标注 **`@DependsOnDatabaseInitialization`**。

### 18.10 Messaging（p633）

#### 18.10.1 Disable Transacted JMS Session（p634）

- 若 JMS broker 不支持事务化 session，必须彻底禁用事务支持。若你创建自己的 `JmsListenerContainerFactory` 则无需做什么（**默认它不能被事务化**）。
- 若想用 `DefaultJmsListenerContainerFactoryConfigurer` 复用 Spring Boot 的默认设置，可这样禁用：

```java
@Bean
public DefaultJmsListenerContainerFactory jmsListenerContainerFactory(ConnectionFactory connectionFactory,
        DefaultJmsListenerContainerFactoryConfigurer configurer) {
    DefaultJmsListenerContainerFactory listenerFactory = new DefaultJmsListenerContainerFactory();
    configurer.configure(listenerFactory, connectionFactory);
    listenerFactory.setTransactionManager(null);
    listenerFactory.setSessionTransacted(false);
    return listenerFactory;
}
```

> [!note] 该例覆盖了默认工厂，若你的应用定义了其他工厂也应同样应用。

### 18.11 Batch Applications（p635）

#### 18.11.1 Specifying a Batch Data Source（p635）

- 默认批处理应用需要一个 `DataSource` 存储 job 细节，且 **Spring Batch 默认期望单一 `DataSource`**。要让它使用应用主 `DataSource` 之外的 `DataSource`，声明一个 `DataSource` bean 并把其 `@Bean` 方法标为 **`@BatchDataSource`**（若想有两个数据源，记得另一个标 `@Primary`）。更强控制可实现 `BatchConfigurer`。

#### 18.11.2 Running Spring Batch Jobs on Startup（p635）

- 在 `@Configuration` 类上加 **`@EnableBatchProcessing`** 启用 Spring Batch 自动配置。
- **context 中找到单个 `Job` 时它会在启动时执行**（详见 `JobLauncherApplicationRunner`）；**找到多个 `Job` 时必须用 `spring.batch.job.name` 指定要执行的 job**。
- 禁止执行 context 中找到的 Job：`spring.batch.job.enabled=false`。

#### 18.11.3 Running From the Command Line（p636）

- Spring Boot 会把任何以 `--` 开头的命令行参数转换为加到 `Environment` 的属性——**这不应用于向 batch job 传参**。要在命令行指定 batch 参数，用**常规格式（即不带 `--`）**：

```bash
$ java -jar myapp.jar someParameter=someValue anotherParameter=anotherValue
```

- 若你在命令行指定了 `Environment` 的属性，它会被 job 忽略：`java -jar myapp.jar --server.port=7070 someParameter=someValue` **只向 batch job 提供了一个参数** `someParameter=someValue`。

#### 18.11.4 Storing the Job Repository（p637）

- Spring Batch 需要数据存储作为 Job repository；使用 Spring Boot 时**必须使用真实的数据库**（可以是内存数据库，见 Configuring a Job Repository）。

### 18.12 Actuator（p637）

#### 18.12.1 Change the HTTP Port or Address of the Actuator Endpoints（p637）

- 独立应用中 Actuator HTTP 端口默认与主 HTTP 端口相同。要让应用监听不同端口，设 `management.server.port`；要监听**完全不同的网络地址**（如内部网用于管理、外部网用于用户应用），可设 `management.server.address` 为服务器能绑定的有效 IP。

#### 18.12.2 Customize the ‘whitelabel’ Error Page（p638）

- Spring Boot 安装了一个 ‘whitelabel’ 错误页，在浏览器客户端遇到服务器错误时你会看到它（消费 JSON 及其他媒体类型的机器客户端应看到带正确错误码的合理响应）。

> [!note] 关闭 whitelabel
> `server.error.whitelabel.enabled=false` 可关闭默认错误页，这会**恢复你所用 servlet 容器的默认行为**。但 Spring Boot **仍会尝试解析 error 视图**，因此你**可能应该添加自己的错误页**而不是彻底禁用。

- 用自己的错误页覆盖取决于模板技术：Thymeleaf 添加 `error.html` 模板；FreeMarker 添加 `error.ftlh`。一般而言，你需要一个**解析名为 `error` 的 `View`**，或一个处理 `/error` 路径的 `@Controller`。除非你替换了某些默认配置，context 中应有 `BeanNameViewResolver`，因此**一个名为 `error` 的 `@Bean`** 就是一种做法（详见 `ErrorMvcAutoConfiguration`）。

#### 18.12.3 Sanitize Sensitive Values（p638）

- `/env`、`/configprops` 与 `/quartz` 端点返回的信息可能有些敏感。**所有值默认被脱敏（替换为 `******`）**。可用该端点的 **`showValues`** 属性按端点配置以未脱敏形式查看原始值：

| 取值 | 含义 |
| --- | --- |
| `ALWAYS` | 所有值以未脱敏形式展示给所有用户 |
| `NEVER` | 所有值始终脱敏（替换为 `******`） |
| `WHEN_AUTHORIZED` | 所有值以未脱敏形式展示给**已授权**用户 |

```properties
management.endpoint.env.show-values=WHEN_AUTHORIZED
management.endpoint.env.roles=admin
```

##### Customizing Sanitization（p638）

脱敏有**两种定制方式**。想获得更强的控制力，定义 **`SanitizingFunction`** bean：

- 调用时传入的 **`SanitizableData`** 暴露 **key、value 以及它们来自的 `PropertySource`** —— 于是你可以例如**只脱敏来自某个特定属性源的所有值**。
- 每个 `SanitizingFunction` **按序调用，直到某个函数改变了该值**为止；**若没有任何函数改变其值，则执行内置的基于 key 的脱敏**。

```java
@Bean
public SanitizingFunction mySanitizingFunction() {
    return (data) -> data.getKey().contains("secret") ? data.withValue("******") : data;
}
```

- 对 HTTP 端点，用户已认证且具有端点 `roles` 属性配置的角色即视为已授权（**默认任何已认证用户都被授权**）；**对 JMX 端点，所有用户始终被授权**。

> [!note] SanitizingFunction 仍然生效
> 当 `show-values` 设为 `ALWAYS` 或 `WHEN_AUTHORIZED` 时，**由 `SanitizingFunction` 应用的任何脱敏仍会被执行**。
> 定制脱敏：定义 `SanitizingFunction` bean。调用时传入的 `SanitizableData` 提供 key、value 以及它们来自的 `PropertySource`，因此你可以例如**脱敏来自某个特定 property source 的每个值**。每个 `SanitizingFunction` **按顺序调用，直到某个函数改变了该数据的值**；若没有函数改变其值，则执行内置的基于 key 的脱敏。

#### 18.12.4 Map Health Indicators to Micrometer Metrics（p638）

- Spring Boot health indicator 返回 `Status` 类型表示整体系统健康。要监控或告警特定应用的健康级别，可把这些状态导出为 Micrometer 指标。默认 Spring Boot 使用的状态码为 **`UP`、`DOWN`、`OUT_OF_SERVICE`、`UNKNOWN`**；导出需把它们转换成一组数字以便与 Micrometer `Gauge` 配合使用。

```java
@Configuration(proxyBeanMethods = false)
public class MyHealthMetricsExportConfiguration {
    public MyHealthMetricsExportConfiguration(MeterRegistry registry, HealthEndpoint healthEndpoint) {
        Gauge.builder("health", healthEndpoint, this::getStatusCode).strongReference(true).register(registry);
    }
    private int getStatusCode(HealthEndpoint health) {
        Status status = health.health().getStatus();
        if (Status.UP.equals(status)) { return 3; }
        if (Status.OUT_OF_SERVICE.equals(status)) { return 2; }
        if (Status.DOWN.equals(status)) { return 1; }
        return 0;
    }
}
```

### 18.13 Security（p640）

#### 18.13.1 Switch off the Spring Boot Security Configuration（p640）

- 若在应用中定义了一个含 `SecurityFilterChain` bean 的 `@Configuration`，它会**关闭 Spring Boot 的默认 webapp 安全设置**。

#### 18.13.2 Change the UserDetailsService and Add User Accounts（p641）

- 若提供了 `AuthenticationManager`、`AuthenticationProvider` 或 `UserDetailsService` 类型的 `@Bean`，则**默认的 `InMemoryUserDetailsManager` `@Bean` 不会被创建** —— 这意味着你可以使用 Spring Security 的全部特性（如各种认证选项）。
- 添加用户账号最简单的方式：提供自己的 `UserDetailsService` bean。

#### 18.13.3 Enable HTTPS When Running behind a Proxy Server（p641）

- 若使用 Tomcat 作为 servlet 容器，Spring Boot 在**检测到某些环境设置时会自动添加 Tomcat 自己的 `RemoteIpValve`**，你应能依赖 `HttpServletRequest` 报告是否安全（即使在处理真实 SSL 终止的代理服务器下游）。标准行为由某些请求头（`x-forwarded-for` 与 `x-forwarded-for` 的 `x-forwarded-proto`）的存在与否决定——这些名字是约定俗成的，因此应适用于大多数前端代理。

```properties
server.tomcat.remoteip.remote-ip-header=x-forwarded-for
server.tomcat.remoteip.protocol-header=x-forwarded-proto
```

> [!note] 任一属性存在即开启 valve；也可用 `WebServerFactoryCustomizer` bean 定制 `TomcatServletWebServerFactory` 来添加 `RemoteIpValve`。

- 要配置 Spring Security 要求所有（或部分）请求使用安全通道，可添加自己的 `SecurityFilterChain` bean：

```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    // Customize the application security ...
    http.requiresChannel((channel) -> channel.anyRequest().requiresSecure());
    return http.build();
}
```

### 18.14 Hot Swapping（p642）

#### 18.14.1 Reload Static Content（p642）

- **推荐方式是使用 `spring-boot-devtools`**，它提供额外开发期特性（快速应用重启、LiveReload 以及合理的开发期配置如模板缓存）。Devtools 通过**监控 classpath 变化**工作，这意味着静态资源改动必须被「构建」才会生效：Eclipse 中保存更改时自动发生，IntelliJ IDEA 中 **Make Project** 命令触发必要构建。**由于默认重启排除项，静态资源的改动不会触发应用重启，但会触发 live reload。**
- 其他选项：在 IDE 中运行（尤其带调试）是很好的开发方式（所有现代 IDE 都允许重新加载静态资源，通常也允许 Java class 更改的热替换）；Maven/Gradle 插件也可配置（见 `addResources` 属性）以支持从命令行运行时**直接从源码重新加载静态文件**。

#### 18.14.2 Reload Templates without Restarting the Container（p643）

- Spring Boot 支持的大多数模板技术都有**禁用缓存**的配置选项；使用 `spring-boot-devtools` 时这些属性在开发期会自动配置好。

##### Thymeleaf Templates（p643）

用 Thymeleaf 时设 **`spring.thymeleaf.cache=false`**；其他定制项见 `ThymeleafAutoConfiguration`。

##### FreeMarker Templates（p643）

用 FreeMarker 时设 **`spring.freemarker.cache=false`**；其他定制项见 `FreeMarkerAutoConfiguration`。

##### Groovy Templates（p643）

用 Groovy templates 时设 **`spring.groovy.template.cache=false`**；其他定制项见 `GroovyTemplateAutoConfiguration`。

#### 18.14.3 Fast Application Restarts（p643）

- `spring-boot-devtools` 模块支持自动应用重启；虽不如 JRebel 之类技术快，但通常**显著快于「冷启动」**。

#### 18.14.4 Reload Java Classes without Restarting the Container（p643）

- 许多现代 IDE（Eclipse、IDEA 等）支持**字节码热替换**；因此若你的改动**不影响类或方法签名**，应能干净地重新加载而无副作用。

### 18.15 Testing（p644）

#### 18.15.1 Testing With Spring Security（p644）

```java
@WebMvcTest(UserController.class)
class MySecurityTests {
    @Autowired
    private MockMvc mvc;
    @Test
    @WithMockUser(roles = "ADMIN")
    void requestProtectedUrlWithUser() throws Exception {
        this.mvc.perform(get("/"));
    }
}
```

- Spring Security 提供与 Spring MVC Test 的全面集成，在使用 `@WebMvcTest` slice 与 `MockMvc` 测试 controller 时也可用。

#### 18.15.2 Use Testcontainers for Integration Testing（p645）

- Testcontainers 库提供管理 Docker 容器中运行的服务的方式，并与 JUnit 集成，允许编写在任何测试运行前启动容器的测试类；对编写与真实后端服务（MySQL、MongoDB、Cassandra 等）通信的集成测试特别有用。

```java
@SpringBootTest
@Testcontainers
class MyIntegrationTests {
    @Container
    static Neo4jContainer<?> neo4j = new Neo4jContainer<>("neo4j:4.2");
    @Test
    void myTest() { /* ... */ }
    @DynamicPropertySource
    static void neo4jProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.neo4j.uri", neo4j::getBoltUrl);
    }
}
```

- 这会在任何测试运行前启动运行 Neo4j 的 docker 容器（前提是本地 Docker 在运行）；多数情况下需要用运行中容器的细节（容器 IP 或端口）配置应用 —— 用**静态 `@DynamicPropertySource` 方法**向 Spring `Environment` 添加动态属性值。

#### 18.15.3 Structure @Configuration classes for inclusion in slice tests（p648）

- Slice test 通过把 Spring Framework 的组件扫描**限制为基于类型的有限组件集**来工作。对**任何不是通过组件扫描创建的 bean**（例如用 `@Bean` 注解创建的），slice test **无法**把它们包含/排除出 application context。

```java
@Configuration(proxyBeanMethods = false)
public class MyConfiguration {
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception { ... }
    @Bean
    @ConfigurationProperties("app.datasource.second")
    public BasicDataSource secondDataSource() { ... }
}
```

- 对含上述 `@Configuration` 类的应用做 `@WebMvcTest` 时，你可能期望 context 中有 `SecurityFilterChain` bean 以便测试 controller 端点是否被正确保护。但 **`MyConfiguration` 不会被 `@WebMvcTest` 的组件扫描过滤器拾取**（它不匹配过滤器指定的任何类型）。
- 可用 `@Import(MyConfiguration.class)` 显式包含该配置，但这会**加载其中所有 bean**（包括测试 web 层时并不需要的 `BasicDataSource`）。**把配置类拆成两个**即可只导入安全配置。

> [!tip] 按领域粒度拆分配置
> 当某领域的 bean 需要被包含在 slice test 中时，单一配置类可能效率低下。把应用的配置结构化为**多个带有特定领域 bean 的细粒度类**，就能只为特定 slice test 导入它们。

### 18.16 Build（p650）

#### 18.16.1 Generate Build Information（p651）

- Maven 与 Gradle 插件都可生成含项目 **coordinates、name、version** 的构建信息，还可配置添加额外属性。**该文件存在时 Spring Boot 自动配置 `BuildProperties` bean**。

```xml
<plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
    <version>3.0.1</version>
    <executions>
        <execution>
            <goals><goal>build-info</goal></goals>
        </execution>
    </executions>
</plugin>
```

```groovy
springBoot {
    buildInfo()
}
```

#### 18.16.2 Generate Git Information（p651）

- Maven 与 Gradle 都可生成含构建时 git 源码仓库状态的 `git.properties`。

```xml
<plugin>
    <groupId>io.github.git-commit-id</groupId>
    <artifactId>git-commit-id-maven-plugin</artifactId>
</plugin>
```

```groovy
plugins {
    id "com.gorylenko.gradle-git-properties" version "2.3.2"
}
```

> [!tip] commit 时间格式
> `git.properties` 中的 commit 时间应匹配格式 **`yyyy-MM-dd'T'HH:mm:ssZ`**（上述两个插件的默认格式）。用该格式可让时间被解析为 `Date`，且序列化为 JSON 时其格式由 Jackson 的日期序列化配置控制。

#### 18.16.3 Customize Dependency Versions（p652）

- `spring-boot-dependencies` POM 管理常见依赖的版本；Spring Boot 的 Maven/Gradle 插件允许用构建属性定制这些受管版本。

> [!warning] 覆盖版本有兼容性风险
> **每个 Spring Boot 版本都是针对这一组特定的第三方依赖设计与测试的。覆盖版本可能导致兼容性问题。**

#### 18.16.4 Create an Executable JAR with Maven（p652）

- `spring-boot-maven-plugin` 可创建可执行 “fat” JAR。使用 `spring-boot-starter-parent` POM 时只需声明插件，jar 就会被 repackage；**不使用 parent POM 时必须额外添加 `<executions>` 段**（`<goal>repackage</goal>`）。

#### 18.16.5 Use a Spring Boot Application as a Dependency（p655）

- 与 war 文件一样，**Spring Boot 应用不应被用作依赖**。若应用含想与其他项目共享的类，**推荐把该代码移到单独的模块**，再由你的应用和其他项目依赖该模块。
- 若无法按上述方式重排代码，则必须配置 Spring Boot 的 Maven/Gradle 插件**产出适合作为依赖的独立构件**。可执行归档**不能**用作依赖，因为可执行 jar 格式把应用类打包在 **`BOOT-INF/classes`** 中，导致其被用作依赖时找不到这些类。
- 要产出两个构件（一个可作依赖、一个可执行），**必须指定 classifier**，它应用于**可执行归档**的名字，保留默认归档用作依赖：`<classifier>exec</classifier>`。

#### 18.16.6 Extract Specific Libraries When an Executable Jar Runs（p656）

- 可执行 jar 中的大多数嵌套库**不需要解包**即可运行，但某些库可能有问题（例如 **JRuby** 自带嵌套 jar 支持，假定 `jruby-complete.jar` 始终作为文件直接可用）。
- 可标记特定嵌套 jar 在可执行 jar 首次运行时自动解包；这些嵌套 jar 被写到 **`java.io.tmpdir`** 系统属性标识的临时目录下。

```xml
<configuration>
    <requiresUnpack>
        <dependency>
            <groupId>org.jruby</groupId>
            <artifactId>jruby-complete</artifactId>
        </dependency>
    </requiresUnpack>
</configuration>
```

> [!warning] 操作系统不要清理临时目录中的 jar
> 应注意确保操作系统配置为**在应用仍在运行时不会删除已解包到临时目录的 jar**。

#### 18.16.7 Create a Non-executable JAR with Exclusions（p657）

- 常有这种情况：可执行 jar 与不可执行 jar 是两个独立构建产物，可执行版本含有库 jar 不需要的额外配置文件（例如 `application.yml` 可能要从不可执行 JAR 中排除）。
- Maven 中**可执行 jar 必须是主构件**，可为库添加一个带 classifier 的 jar（用 `maven-jar-plugin` 加 `<classifier>lib</classifier>` 与 `<excludes><exclude>application.yml</exclude></excludes>`）。

#### 18.16.8 Remote Debug a Spring Boot Application Started with Maven（p657）

- 可用 maven 插件的 **`jvmArguments`** 属性附加远程调试器。

#### 18.16.9 Build an Executable Archive From Ant without Using spring-boot-antlib（p657）

用 Ant 构建可执行归档的五个步骤：

1. 构建 jar：把应用的类和资源打包进嵌套的 **`BOOT-INF/classes`** 目录；构建 war：照常打包进嵌套的 **`WEB-INF/classes`**。
2. 把**运行时依赖**放入嵌套的 **`BOOT-INF/lib`**（jar）或 **`WEB-INF/lib`**（war）目录 —— **记住不要压缩归档中的条目**。
3. 把 **provided（嵌入式容器）依赖**放入嵌套的 **`BOOT-INF/lib`**（jar）或 **`WEB-INF/lib-provided`**（war）目录 —— **同样不要压缩条目**。
4. 把 **`spring-boot-loader` 的类放在归档的根**（这样 `Main-Class` 可用）。
5. 用适当的 launcher（jar 文件用 **`JarLauncher`**）作为 manifest 中的 `Main-Class` 属性，并指定它需要的其他属性为 manifest 条目 —— **主要是设置 `Start-Class` 属性**。

```xml
<target name="build" depends="compile">
    <jar destfile="target/${ant.project.name}-${spring-boot.version}.jar" compress="false">
        <mappedresources>
            <fileset dir="target/classes" />
            <globmapper from="*" to="BOOT-INF/classes/*"/>
        </mappedresources>
        <mappedresources>
            <fileset dir="src/main/resources" erroronmissingdir="false"/>
            <globmapper from="*" to="BOOT-INF/classes/*"/>
        </mappedresources>
        <mappedresources>
            <fileset dir="${lib.dir}/runtime" />
            <globmapper from="*" to="BOOT-INF/lib/*"/>
        </mappedresources>
        <zipfileset src="${lib.dir}/loader/spring-boot-loader-jar-${spring-boot.version}.jar" />
        <manifest>
            <attribute name="Main-Class" value="org.springframework.boot.loader.JarLauncher" />
            <attribute name="Start-Class" value="${start-class}" />
        </manifest>
    </jar>
</target>
```

### 18.17 Traditional Deployment（p657）

#### 18.17.1 Create a Deployable War File（p657）

> [!warning] WebFlux 不支持 war 部署
> 因为 Spring WebFlux **不严格依赖 servlet API**，且应用默认部署在嵌入式 Reactor Netty 服务器上，**WebFlux 应用不支持 war 部署**。

**第一步**：提供 `SpringBootServletInitializer` 子类并覆写其 `configure` 方法（利用 Spring Framework 的 servlet 3.0 支持，让你在应用被 servlet 容器启动时配置它）。通常应更新应用主类去继承它：

```java
@SpringBootApplication
public class MyApplication extends SpringBootServletInitializer {
    @Override
    protected SpringApplicationBuilder configure(SpringApplicationBuilder application) {
        return application.sources(MyApplication.class);
    }
    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
    }
}
```

**第二步**：更新构建配置使项目产出 war 而非 jar：Maven + `spring-boot-starter-parent` 只需改 `pom.xml` 的 `<packaging>war</packaging>`；Gradle 需 `apply plugin: 'war'`。

**第三步**：确保**嵌入式 servlet 容器不会干扰** war 部署到的 servlet 容器 —— 需把嵌入式 servlet 容器依赖标记为 **provided**。

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-tomcat</artifactId>
    <scope>provided</scope>
</dependency>
```

```groovy
providedRuntime 'org.springframework.boot:spring-boot-starter-tomcat'
```

> [!tip] 用 providedRuntime 而非 compileOnly
> `providedRuntime` 优于 Gradle 的 `compileOnly` 配置 —— 除其他限制外，**`compileOnly` 依赖不在测试 classpath 上**，因此任何基于 web 的集成测试会失败。
> 若使用 Spring Boot 构建工具，把嵌入式 servlet 容器依赖标记为 provided 会产出**可执行 war 文件**，provided 依赖被打包进 **`lib-provided` 目录**。这意味着它**除了可部署到 servlet 容器外，还可以用 `java -jar` 在命令行运行**。

#### 18.17.2 Convert an Existing Application to Spring Boot（p660）

- 把现有非 web Spring 应用转换为 Spring Boot 应用：把创建 `ApplicationContext` 的代码替换为对 `SpringApplication` 或 `SpringApplicationBuilder` 的调用。Spring MVC web 应用通常适合**先创建可部署 war 应用，之后再迁移到可执行 war 或 jar**。
- 通过继承 `SpringBootServletInitializer` 并添加 `@SpringBootApplication` 创建可部署 war（示例见原文；若类本身已是 `@Configuration` 类，实际上**不需要覆写 `configure` 方法**）。

> [!note] sources 里放什么都只是 Spring ApplicationContext
> 记住你放进 `sources` 的不过是 Spring `ApplicationContext`。通常任何已经能工作的东西在这里也能工作。之后你可能可以移除一些 bean 让 Spring Boot 为它们提供自己的默认值，但在那之前应该已经能跑起来。
> 静态资源可移到 classpath 根的 **`/public`（或 `/static`、`/resources`、`/META-INF/resources`）**；`messages.properties` 同理（Spring Boot 会自动检测 classpath 根下的它）。
> 普通使用 Spring `DispatcherServlet` 与 Spring Security 应无需进一步改动；若有其他特性（如其他 servlet 或 filter），可能需要替换 `web.xml` 中的那些元素：
> - `Servlet` 或 `ServletRegistrationBean` 类型的 `@Bean` → 相当于 `web.xml` 中的 `<servlet/>` 与 `<servlet-mapping/>`；
> - `Filter` 或 `FilterRegistrationBean` 类型的 `@Bean` → 类似 `<filter/>` 与 `<filter-mapping/>`；
> - XML 文件中的 `ApplicationContext` 可通过 `@ImportResource` 加到 Application 上；注解配置已大量使用的情况可用几行 `@Bean` 定义重建。

- war 文件可用后，给它加 `main` 方法即可变为可执行：`SpringApplication.run(MyApplication.class, args)`。

> [!warning] 同时作为 war 与可执行应用时需共享 builder 定制
> 若打算既作 war 又作可执行应用启动，需要**在一个对 `SpringBootServletInitializer` 回调和 main 方法都可用的方法中共享 builder 的定制**：

```java
@SpringBootApplication
public class MyApplication extends SpringBootServletInitializer {
    @Override
    protected SpringApplicationBuilder configure(SpringApplicationBuilder builder) {
        return customizerBuilder(builder);
    }
    public static void main(String[] args) {
        customizerBuilder(new SpringApplicationBuilder()).run(args);
    }
    private static SpringApplicationBuilder customizerBuilder(SpringApplicationBuilder builder) {
        return builder.sources(MyApplication.class).bannerMode(Banner.Mode.OFF);
    }
}
```

**应用分类与迁移难度**

| 类别 | 迁移要点 |
| --- | --- |
| Servlet 3.0+ 且无 `web.xml` | 若已使用 Spring Servlet 3.0+ initializer 支持类，可能很容易；通常现有 `WebApplicationInitializer` 的所有代码都可移入 `SpringBootServletInitializer` |
| 有 `web.xml` | 可翻译，但技术略有不同 |
| 有 context 层次结构 | 若现有应用有多个 `ApplicationContext`（如使用 `AbstractDispatcherServletInitializer`），可能可把所有 context 源合并到单个 `SpringApplication`；主要复杂点是**合并不可行而需维持 context 层次**（见 building a hierarchy 条目）。**含 web 特定特性的现有父 context 通常需要拆分，使所有 `ServletContextAware` 组件位于子 context 中** |
| 无 context 层次结构 | 直接迁移 |

- 尚不是 Spring 应用的应用也可能转换为 Spring Boot 应用；遇到问题时建议到 Stack Overflow 用 `spring-boot` 标签提问。

#### 18.17.3 Deploying a WAR to WebLogic（p664）

- 要把 Spring Boot 应用部署到 WebLogic，必须确保**你的 servlet initializer 直接实现 `WebApplicationInitializer`**（即使你继承的基类已实现它）：

```java
@SpringBootApplication
public class MyApplication extends SpringBootServletInitializer implements WebApplicationInitializer {
}
```

- 若使用 Logback，还需告诉 WebLogic **优先使用打包进来的版本**而非服务器预装版本：添加 `WEB-INF/weblogic.xml`，其中 `<wls:prefer-application-packages>` 包含 `<wls:package-name>org.slf4j</wls:package-name>`。
## Appendices（p666）

> [!abstract] 附录速览
> A 通用应用属性（全表）｜B 配置元数据｜C 自动配置类清单｜D 测试自动配置注解｜E 可执行 jar 格式｜F 依赖版本。

## 附录 A：Common Application Properties（p666）

> [!abstract] 这一节是什么
> Spring Boot 会自动解析 `application.properties` / `application.yml` 中的所有属性。附录 A 就是把**所有被 Spring Boot 官方 jar 内 `additional-spring-configuration-metadata.json` 声明过的属性**做成的总清单。它的价值不是"背下来"，而是**出问题时能按前缀快速定位可配置项**。

> [!warning] 篇幅与语料说明（务必先看）
> - 附录 A 是**自动生成**的全量属性表，占 PDF p666–p793（印页 645–772），约 **127 页、2300+ 条属性**，结构是 `Name | Description | Default Value` 三列。
> - 因此本节**不做全量抄录**，只给两样东西：① **16 个分组的页码索引**（用来定位）；② 每组**高频属性速查表**（默认值来自原文，标 `—` 表示原文该格为空或抽取时折行丢失，请查原表）。
> - 语料抽取时属性名常按连字符折行（如 `spring.main.allow-bean-definition-` + `overriding`），下表已合并为完整属性名。
> - 完整、权威、可搜索的清单应查在线版 `Common Application Properties`（与版本严格对应，3.0.x 之间也有增删）。

### A.0 分组索引（p666）

| 编号 | 分组主题 | PDF 页 | 印页 | 主要属性前缀 |
|---|---|---|---|---|
| A.1 | Core Properties | 666 | 645 | `debug`、`info.*`、`logging.*`、`spring.application.*`、`spring.banner.*`、`spring.main.*`、`spring.config.*`、`spring.profiles.*` |
| A.2 | Cache Properties | 674 | 653 | `spring.cache.*` |
| A.3 | Mail Properties | 675 | 654 | `spring.mail.*` |
| A.4 | JSON Properties | 676 | 655 | `spring.jackson.*`、`spring.gson.*` |
| A.5 | Data Properties | 678 | 657 | `spring.datasource.*`、`spring.jpa.*`、`spring.jooq.*`、`spring.r2dbc.*`、`spring.jdbc.*`、`spring.h2.console.*`、`spring.data.mongodb.*`、`spring.data.redis.*`、`spring.elasticsearch.*`、`spring.cassandra.*`、`spring.couchbase.*`、`spring.neo4j.*`、`spring.ldap.*`、`spring.influx.*`、`spring.jta.*` |
| A.6 | Transaction Properties | 701 | 680 | `spring.transaction.*` |
| A.7 | Data Migration Properties | 703 | 682 | `spring.sql.init.*`、`spring.flyway.*`、`spring.liquibase.*` |
| A.8 | Integration Properties | 709 | 688 | `spring.artemis.*`、`spring.jms.*`、`spring.rabbitmq.*`、`spring.kafka.*`、`spring.integration.*`、`spring.quartz.*`、`spring.task.*`、`spring.webservices.*`、`spring.batch.*` |
| A.9 | Web Properties | 731 | 710 | `spring.mvc.*`、`spring.web.*`、`spring.webflux.*`、`spring.servlet.multipart.*`、`spring.resources.*`、`spring.error.*`、`spring.hateoas.*`、`spring.jersey.*`、`spring.graphql.*`、`spring.codec.*` |
| A.10 | Templating Properties | 741 | 720 | `spring.freemarker.*`、`spring.groovy.template.*`、`spring.mustache.*`、`spring.thymeleaf.*` |
| A.11 | Server Properties | 747 | 726 | `server.*` |
| A.12 | Security Properties | 760 | 739 | `spring.security.*` |
| A.13 | RSocket Properties | 761 | 740 | `spring.rsocket.*` |
| A.14 | Actuator Properties | 762 | 741 | `management.*` |
| A.15 | Devtools Properties | 791 | 770 | `spring.devtools.*` |
| A.16 | Testing Properties | 792 | 771 | `spring.test.*` |

> [!tip] 速查用法
> 记住"**前缀 = 模块**"：数据访问找 `spring.datasource` / `spring.jpa`；Web 行为找 `spring.mvc` / `spring.web`；内嵌容器找 `server.*`；运维端点找 `management.*`。排错时先按模块定位到分组，再按页翻原表。

### A.1 Core Properties（p666）

| 属性 | 默认值 | 说明 |
|---|---|---|
| `debug` | `false` | 开启 debug 日志（等价于核心 logger 设为 DEBUG） |
| `info.*` | — | 任意属性，会被 `/actuator/info` 端点暴露 |
| `logging.config` | — | 日志配置文件位置，如 `classpath:logback.xml` |
| `logging.exception-conversion-word` | `%wEx` | 记录异常时使用的转换词 |
| `logging.file.name` | — | 日志文件名（如 `myapp.log`），可为绝对路径或相对当前目录 |
| `logging.file.path` | — | 日志文件目录（如 `/var/log`） |
| `logging.level.*` | — | 日志级别映射，如 `logging.level.org.springframework=DEBUG`；根级别常用 `logging.level.root` |
| `logging.group.*` | — | 日志组，一次改多个 logger，如 `logging.group.db=org.hibernate,org.springframework.jdbc` |
| `logging.pattern.console` | `%clr(%d{${LOG_DATEFORMAT_PATTERN:-yyyy-MM-dd'T'HH:mm:ss.SSSXXX}}){faint} %clr(${LOG_LEVEL_PATTERN:-%5p}) %clr(${PID:- }){magenta} %clr(---){faint} %clr([%15.15t]){faint} %clr(%-40.40logger{39}){cyan} %clr(:){faint} %m%n${LOG_EXCEPTION_CONVERSION_WORD:-%wEx}` | 控制台输出 pattern（仅默认 Logback 生效） |
| `logging.pattern.file` | `%d{${LOG_DATEFORMAT_PATTERN:-yyyy-MM-dd'T'HH:mm:ss.SSSXXX}} ${LOG_LEVEL_PATTERN:-%5p} ${PID:- } --- [%t] %-40.40logger{39} : %m%n${LOG_EXCEPTION_CONVERSION_WORD:-%wEx}` | 文件输出 pattern（仅默认 Logback 生效） |
| `logging.pattern.level` | `%5p` | 级别渲染 pattern |
| `logging.pattern.dateformat` | `yyyy-MM-dd'T'HH:mm:ss.SSSXXX` | 日期格式（仅默认 Logback 生效） |
| `logging.charset.console` / `logging.charset.file` | — | 控制台 / 文件输出字符集 |
| `logging.register-shutdown-hook` | `true` | 初始化日志系统时注册 shutdown hook；打成 war 部署时会自动关闭 |
| `logging.logback.rollingpolicy.file-name-pattern` | `${LOG_FILE}.%d{yyyy-MM-dd}.%i.gz` | 滚动日志文件命名 |
| `logging.logback.rollingpolicy.max-file-size` | `10MB` | 单文件最大体积 |
| `logging.logback.rollingpolicy.max-history` | `7` | 保留归档文件个数 |
| `logging.logback.rollingpolicy.total-size-cap` | `0B` | 归档总体积上限 |
| `logging.logback.rollingpolicy.clean-history-on-start` | `false` | 启动时是否清理归档 |
| `spring.application.name` | — | 应用名，同时是服务发现/链路追踪里的默认 service name |
| `spring.application.admin.enabled` | `false` | 是否注册 `SpringApplicationAdminMXBean`（JMX 管理） |
| `spring.application.admin.jmx-name` | `org.springframework.boot:type=Admin,name=SpringApplication` | 上述 MBean 的 JMX 名 |
| `spring.banner.charset` | `UTF-8` | Banner 文件编码 |
| `spring.banner.location` | — | Banner 资源位置 |
| `spring.main.banner-mode` | `console` | 取值 `console` / `log` / `off` |
| `spring.main.lazy-initialization` | `false` | 全局懒初始化 |
| `spring.main.log-startup-info` | `true` | 启动时是否打印启动信息 |
| `spring.main.allow-bean-definition-overriding` | `false` | 是否允许 Bean 定义覆盖 |
| `spring.main.allow-circular-references` | `false` | 是否允许循环引用（Spring Boot 2.6+ 起默认禁止） |
| `spring.main.web-application-type` | — | 强制指定 `none` / `servlet` / `reactive` |
| `spring.main.web-application-type` 之外还有 `spring.main.cloud-platform` | — | 强制云平台类型 |
| `spring.config.location` / `spring.config.additional-location` / `spring.config.import` | — | 配置位置 / 附加位置 / 导入（见 **外部化配置**） |
| `spring.config.activate.on-profile` / `spring.config.activate.on-cloud-platform` | — | 文档块激活条件 |
| `spring.profiles.active` | — | 激活的 **Profile**，逗号分隔 |
| `spring.profiles.default` | `default` | 无激活 profile 时使用的默认 profile |
| `spring.profiles.group.*` | — | profile 分组，如 `spring.profiles.group.prod=proddb,prodmq` |
| `spring.profiles.include` | — | 无条件追加激活的 profile |
| `spring.mandatory-file-encoding` | — | 期望的文件编码，不匹配则启动失败 |
| `spring.output.ansi.enabled` | `detect` | 取值 `detect` / `always` / `never` |
| `spring.pid.file` / `spring.pid.fail-on-write-error` | — | PID 文件写入位置 / 写失败是否报错 |
| `spring.info.git.location` | `classpath:git.properties` | git 信息文件位置（`GitInfoContributor` 数据来源） |
| `spring.info.git.encoding` | `UTF-8` | 上述文件编码 |
| `spring.info.build.location` | `classpath:META-INF/build-info.properties` | 构建信息文件位置 |
| `spring.info.build.encoding` | `UTF-8` | 上述文件编码 |

> [!note] 一句话记忆
> `spring.main.*` 管**启动行为**，`spring.config.*` + `spring.profiles.*` 管**配置装载**，`logging.*` 管**日志**，`spring.info.*` 供 **Actuator** 的 `/actuator/info` 消费。

### A.2 Cache Properties（p674）

| 属性 | 默认值 | 说明 |
|---|---|---|
| `spring.cache.type` | — | 缓存类型，不设则按 classpath 自动探测（见第 11 章 [[缓存]]） |
| `spring.cache.cache-names` | — | 启动时预创建的缓存名 |
| `spring.cache.caffeine.spec` | — | Caffeine 规格字符串，如 `maximumSize=500,expireAfterAccess=600s` |
| `spring.cache.couchbase.expiration` | — | Couchbase 条目过期时间 |
| `spring.cache.jcache.provider` | — | 强制指定 `CachingProvider` 全限定类名 |
| `spring.cache.jcache.config` | — | JCache 配置文件位置 |
| `spring.cache.infinispan.config` | — | Infinispan 配置文件位置 |

> [!warning] `cache-names` 的副作用
> 原文描述里有一句很容易被忽略：设了 `cache-names` 之后，"**通常会失去运行时动态创建新缓存的能力**"（disables the ability to create additional caches on-the-fly）。
> 所以生产环境若依赖按需建缓存，不要用它预创建。

#### A.2.1 Redis 缓存属性（p675）

> [!tip] 原文该组共 12 条，Redis 独占 5 条
> Redis 是唯一在附录 A 里被展开的缓存实现 —— 因为它有两个**默认关闭/开启**的开关会直接改变行为。

| 属性 | 默认值 | 说明 |
|---|---|---|
| `spring.cache.redis.time-to-live` | — | 条目过期时间；**默认永不过期** |
| `spring.cache.redis.cache-null-values` | `true` | 是否允许缓存 null 值 |
| `spring.cache.redis.key-prefix` | — | key 前缀（自动追加在缓存名之前） |
| `spring.cache.redis.use-key-prefix` | `true` | 写入 Redis 时是否使用 key 前缀 |
| `spring.cache.redis.enable-statistics` | `false` | 是否开启缓存统计 |

### A.3 Mail Properties（p675）

| 属性 | 默认值 | 说明 |
|---|---|---|
| `spring.mail.host` | — | SMTP 主机（如 `smtp.example.com`）；不设时不会自动配置 `JavaMailSender` |
| `spring.mail.port` | — | SMTP 端口 |
| `spring.mail.username` / `spring.mail.password` | — | 认证凭据 |
| `spring.mail.protocol` | `smtp` | 邮件协议 |
| `spring.mail.default-encoding` | `UTF-8` | 默认编码 |
| `spring.mail.jndi-name` | — | 从 JNDI 取 `Session`（与 host 二选一） |
| `spring.mail.properties.*` | — | 直接透传给 JavaMail `Session` 的属性 |
| `spring.mail.test-connection` | `false` | 启动时是否测试与服务器的连接 |
| `spring.sendgrid.api-key` | — | SendGrid API key（引 `spring-boot-starter-sendgrid` 时生效） |
| `spring.sendgrid.proxy.host` / `spring.sendgrid.proxy.port` | — | SendGrid 出口代理 |

> [!note] JNDI 优先
> 原文对 `spring.mail.jndi-name` 的描述是 "**When set, takes precedence over other Session settings**" —— 一旦设了 JNDI 名，`host` / `port` / `username` 等全部被忽略。

### A.4 JSON Properties（p676）

| 属性 | 默认值 | 说明 |
|---|---|---|
| `spring.jackson.date-format` | — | 日期格式（如 `yyyy-MM-dd HH:mm:ss`） |
| `spring.jackson.time-zone` | — | 时区（如 `Asia/Shanghai`） |
| `spring.jackson.locale` | — | 本地化 |
| `spring.jackson.default-property-inclusion` | — | 序列化包含策略：`always` / `non_null` / `non_empty` / `non_default` |
| `spring.jackson.deserialization.*` | — | Jackson `DeserializationFeature` 开关集合 |
| `spring.jackson.serialization.*` | — | Jackson `SerializationFeature` 开关集合 |
| `spring.jackson.mapper.*` / `spring.jackson.parser.*` / `spring.jackson.generator.*` | — | 更细粒度的 Jackson 开关 |
| `spring.jackson.visibility.*` | — | 可见性阈值，限定哪些方法/字段会被自动探测 |
| `spring.jackson.constructor-detector` | `default` | 构造器自动探测策略（尤其影响**单参构造器**的处理方式） |
| `spring.jackson.default-leniency` | — | 全局宽松度默认设置 |
| `spring.jackson.property-naming-strategy` | — | 取 `PropertyNamingStrategies` 常量名，或 `PropertyNamingStrategy` 实现类全限定名 |
| `spring.gson.*` | — | Gson 对应开关，见下表 |

#### A.4.1 Gson 全量属性（11 条，p676–677）

> [!info] 本组共 24 条：Jackson 13 + Gson 11
> 下表按原文逐条列出 Gson 的 11 个属性；整组里**只有 Jackson 的 `constructor-detector` 有默认值 `default`**，Gson 全部无默认值。

| 属性（省去 `spring.gson` 前缀） | 默认值 | 说明 |
|---|---|---|
| `.date-format` | — | 序列化 `Date` 时使用的格式 |
| `.disable-html-escaping` | — | 是否关闭 `<` `>` 等 HTML 字符转义 |
| `.disable-inner-class-serialization` | — | 序列化时是否排除内部类 |
| `.enable-complex-map-key-serialization` | — | 是否支持复杂（非基本类型）Map key 序列化 |
| `.exclude-fields-without-expose-annotation` | — | 是否只序列化带 `@Expose` 的字段 |
| `.field-naming-policy` | — | 序列化/反序列化时应用到字段的命名策略 |
| `.generate-non-executable-json` | — | 是否在输出前加特殊前缀，生成**不可执行**的 JSON |
| `.lenient` | — | 是否宽容解析不符合 RFC 4627 的 JSON |
| `.long-serialization-policy` | — | `Long` / `long` 的序列化策略 |
| `.pretty-printing` | — | 是否美化输出 |
| `.serialize-nulls` | — | 是否序列化 null 字段 |

> [!question] `generate-non-executable-json` 是干嘛的？
> 它对应 Gson 的 `GsonBuilder.generateNonExecutableJson()`，会在输出前加上 `)]}'\n` 前缀，防止 JSON 被当作 JavaScript 直接 `<script>` 引入执行 —— 这是**防 JSON 劫持**的老手段。

> [!tip] Jackson vs Gson vs JSON-B
> classpath 上的优先级顺序为 **Jackson > Gson > JSON-B**，`spring.mvc.converters.preferred-json-mapper`（A.9）可强制指定。

### A.5 Data Properties（p678）

> [!info] 这是最大的一组
> PDF p678–700（印页 657–679），覆盖 SQL 与 NoSQL 全部模块。下面只列**最常用的骨架属性**，各库的细粒度连接池/超时配置请按前缀翻原表。

| 属性 | 默认值 | 说明 |
|---|---|---|
| `spring.datasource.url` / `username` / `password` | — | JDBC 连接三件套 |
| `spring.datasource.driver-class-name` | — | 驱动类，一般由 URL 推导 |
| `spring.datasource.generate-unique-name` | `false` | 内嵌库是否生成随机数据源名 |
| `spring.datasource.name` | — | 数据源名（内嵌库场景） |
| `spring.datasource.hikari.*` | — | **HikariCP** 连接池参数（默认池） |
| `spring.datasource.tomcat.*` / `dbcp2.*` / `oracleucp.*` | — | 其他连接池参数 |
| `spring.datasource.xa.*` / `spring.jta.*` | — | XA / 分布式事务（见第 11 章 JTA） |
| `spring.jdbc.template.fetch-size` / `max-rows` / `query-timeout` | — | `JdbcTemplate` 默认行为 |
| `spring.jpa.database` | — | 指定目标数据库（对应 Hibernate `databasePlatform` 推断） |
| `spring.jpa.generate-ddl` | `false` | 是否根据实体生成 DDL |
| `spring.jpa.hibernate.ddl-auto` | — | `none` / `validate` / `update` / `create` / `create-drop`；内嵌库默认 `create-drop`，否则 `none` |
| `spring.jpa.open-in-view` | `true`（并打印警告） | 是否开启 OSIV 反模式，建议显式设为 `false` |
| `spring.jpa.show-sql` | `false` | 是否打印 SQL |
| `spring.jpa.properties.*` | — | 透传给 Hibernate 的原生属性 |
| `spring.jpa.defer-datasource-initialization` | `false` | 延迟数据源初始化，让 `schema.sql`/`data.sql` 先于 Hibernate 执行 |
| `spring.jpa.hibernate.naming.implicit-strategy` / `physical-strategy` | — | 命名策略（见 18.8） |
| `spring.jooq.sql-dialect` | — | jOOQ SQL 方言 |
| `spring.r2dbc.url` / `username` / `password` | — | R2DBC 连接信息 |
| `spring.r2dbc.pool.enabled` | `true` | 是否启用 R2DBC 连接池 |
| `spring.r2dbc.generate-unique-name` | `false` | 同上，R2DBC 版 |
| `spring.h2.console.enabled` | `false` | 是否开启 H2 控制台 |
| `spring.h2.console.path` | `/h2-console` | 控制台路径 |
| `spring.sql.init.mode` | `embedded` | SQL 脚本初始化模式（A.7 详述） |
| `spring.sql.init.schema-locations` / `data-locations` | — | 脚本位置 |
| `spring.sql.init.platform` | — | 平台后缀，拼出 `schema-${platform}.sql` |
| `spring.sql.init.separator` | `;` | 语句分隔符 |
| `spring.sql.init.continue-on-error` | `false` | 出错是否继续 |
| `spring.data.mongodb.*` | — | MongoDB 主机、端口、库名、认证、字段命名策略等 |
| `spring.data.redis.*` | — | Redis 主机、端口、集群节点、连接超时、client-name / client-type |
| `spring.elasticsearch.*` | — | ES URI（默认 `localhost:9200`）、超时、sniff、path-prefix |
| `spring.cassandra.contact-points` | `[127.0.0.1:9042]` | Cassandra 接触点 |
| `spring.couchbase.connection-string` | — | Couchbase 连接串 |
| `spring.neo4j.uri` / `authentication.*` | — | Neo4j 连接与认证 |
| `spring.neo4j.connection-timeout` | `30s` | 连接超时 |
| `spring.ldap.*` / `spring.ldap.embedded.*` | — | LDAP（含内嵌 LDAP 的 base-dn / credential） |
| `spring.influx.url` / `user` / `password` | — | InfluxDB |

### A.6 Transaction Properties（p701）

| 属性 | 默认值 | 说明 |
|---|---|---|
| `spring.transaction.default-timeout` | — | 默认事务超时（秒）。**不写时长后缀则按秒解析** |
| `spring.transaction.rollback-on-commit-failure` | `false` | 提交失败时是否标记回滚 |

> [!info] 只有 2 条？因为 JTA 才是大头
> `spring.transaction.*` 只有上面两条，本组其余 **28 条**全是 `spring.jta.*`（Atomikos 分布式事务管理器）。
> 只有引入 `spring-boot-starter-jta-atomikos` 才会生效；日常单库应用用不到，但**面试与排障常问"Boot 怎么支持 XA"**，所以下面照原文列全。

#### A.6.1 JTA / Atomikos 开关（p701）

| 属性 | 默认值 | 说明 |
|---|---|---|
| `spring.jta.enabled` | `true` | 是否启用 JTA 支持（引入 Atomikos starter 即自动开启） |

#### A.6.2 Atomikos 连接工厂（`spring.jta.atomikos.connectionfactory.*`，p701）

> [!tip] 记忆规律
> Atomikos 的**连接工厂（JMS）**与**数据源（JDBC）**参数几乎一一对应，只是前缀不同。
> 下面两表成对看：同一个参数在两处的默认值也基本一致（连接池大小都是 `1`、最大空闲/维护间隔都是 `60` 秒）。

| 属性（省去 `spring.jta.atomikos.connectionfactory` 前缀） | 默认值 | 说明 |
|---|---|---|
| `.borrow-connection-timeout` | `30` | 从池里借连接的超时（秒） |
| `.ignore-session-transacted-flag` | `true` | 创建 session 时是否忽略 transacted 标记 |
| `.local-transaction-mode` | `false` | 是否希望使用本地事务 |
| `.maintenance-interval` | `60` | 池维护线程的运行间隔（秒） |
| `.max-idle-time` | `60` | 连接空闲多久后被清理出池（秒） |
| `.max-lifetime` | `0` | 连接可被池化的最长时长（秒），`0` 表示不限 |
| `.max-pool-size` | `1` | 池最大连接数 |
| `.min-pool-size` | `1` | 池最小连接数 |
| `.reap-timeout` | `0` | 已借出连接的回收超时（秒），`0` 表示不限 |
| `.unique-resource-name` | `jmsConnectionFactory` | 恢复时用来标识该资源的唯一名字 |
| `.xa-connection-factory-class-name` | — | `XAConnectionFactory` 的厂商实现类 |
| `.xa-properties` | — | 厂商特有的 XA 属性 |

#### A.6.3 Atomikos 数据源（`spring.jta.atomikos.datasource.*`，p701–702）

| 属性（省去 `spring.jta.atomikos.datasource` 前缀） | 默认值 | 说明 |
|---|---|---|
| `.borrow-connection-timeout` | `30` | 借连接超时（秒） |
| `.concurrent-connection-validation` | `true` | 是否启用并发连接校验 |
| `.default-isolation-level` | — | 池提供的连接默认隔离级别 |
| `.login-timeout` | `0` | 建立数据库连接的超时（秒），`0` 表示不限 |
| `.maintenance-interval` | `60` | 池维护线程间隔（秒） |
| `.max-idle-time` | `60` | 空闲清理时长（秒） |
| `.max-lifetime` | `0` | 最长池化时长（秒），`0` 不限 |
| `.max-pool-size` | `1` | 池最大连接数 |
| `.min-pool-size` | `1` | 池最小连接数 |
| `.reap-timeout` | `0` | 借出连接的回收超时（秒），`0` 不限 |
| `.test-query` | — | 归还连接前用于校验的 SQL |
| `.unique-resource-name` | `dataSource` | 恢复时标识该资源的唯一名字 |
| `.xa-data-source-class-name` | — | `XAConnectionFactory`（`XADataSource`）的厂商实现 |
| `.xa-properties` | — | 厂商特有的 XA 属性 |

> [!warning] 默认值 `1` 的坑
> Atomikos 池默认 **max/min pool size 都是 `1`**。接进 XA 后如果还按 HikariCP 的习惯认为"默认有 10 个连接"，很容易在高并发下卡在 `borrow-connection-timeout`。
> 需要显式调大 `spring.jta.atomikos.datasource.max-pool-size`。

### A.7 Data Migration Properties（p703）

| 属性 | 默认值 | 说明 |
|---|---|---|
| `spring.sql.init.mode` | `embedded` | `always` / `embedded` / `never`；仅内嵌库时默认执行脚本 |
| `spring.flyway.enabled` | `true` | 是否启用 Flyway |
| `spring.flyway.locations` | `classpath:db/migration` | 迁移脚本位置 |
| `spring.flyway.baseline-on-migrate` | `false` | 非空库首次迁移是否打基线 |
| `spring.flyway.baseline-version` | `1` | 基线版本号 |
| `spring.flyway.baseline-description` | — | 基线描述 |
| `spring.flyway.cherry-pick` | — | 只迁移指定前缀的脚本 |
| `spring.flyway.user` / `password` / `url` | — | 迁移用数据源（默认复用主数据源） |
| `spring.liquibase.enabled` | `true` | 是否启用 Liquibase |
| `spring.liquibase.change-log` | `classpath:/db/changelog/db.changelog-master.yaml` | 主 changelog |
| `spring.liquibase.contexts` / `default-schema` | — | 上下文 / 默认 schema |
| `spring.liquibase.clear-checksums` | `false` | 是否清校验和 |
| `spring.liquibase.database-change-log-lock-table` | — | 锁表名 |

### A.8 Integration Properties（p709）

| 属性 | 默认值 | 说明 |
|---|---|---|
| `spring.artemis.broker-url` | `tcp://localhost:61616` | Artemis 地址 |
| `spring.artemis.embedded.enabled` | `true`（无 broker-url 时） | 是否启用内嵌 Artemis |
| `spring.artemis.embedded.persistent` | `false` | 内嵌 broker 是否持久化 |
| `spring.jms.cache.enabled` | `true` | 是否缓存 JMS 连接资源 |
| `spring.jms.cache.session-cache-size` | — | 会话缓存大小 |
| `spring.jms.jndi-name` | — | 从 JNDI 取 `ConnectionFactory` |
| `spring.rabbitmq.host` / `port` / `username` / `password` | — | RabbitMQ 连接信息 |
| `spring.rabbitmq.addresses` | — | 地址列表（逗号分隔，配合 `address-shuffle-mode`） |
| `spring.rabbitmq.address-shuffle-mode` | `none` | 是否打乱地址顺序 |
| `spring.rabbitmq.channel-rpc-timeout` | `10m` | RPC 超时 |
| `spring.rabbitmq.listener.simple.*` / `direct.*` | — | 监听器容器配置 |
| `spring.kafka.bootstrap-servers` | — | Kafka 地址 |
| `spring.kafka.consumer.group-id` | — | 消费者组 |
| `spring.kafka.admin.fail-fast` | — | broker 不可用时快速失败 |
| `spring.kafka.streams.*` | — | Kafka Streams 配置 |
| `spring.kafka.producer.*` / `consumer.*` / `listener.*` | — | 生产/消费/监听配置，键直接对应 Kafka 原生配置名 |
| `spring.integration.channel.auto-create` | — | 是否自动创建 channel |
| `spring.integration.endpoint.throw-exception-on-late-reply` | — | 迟到的回复是否抛异常 |
| `spring.quartz.job-store-type` | `memory` | `memory` / `jdbc` |
| `spring.quartz.jdbc.initialize-schema` | `embedded` | JDBC 存储时是否初始化表 |
| `spring.quartz.jdbc.platform` | `@@platform@@` | 平台占位符，构建期替换 |
| `spring.quartz.scheduler-name` / `auto-startup` | — | 调度器名 / 是否自动启动 |
| `spring.task.execution.pool.core-size` / `max-size` / `queue-capacity` | — | `ThreadPoolTaskExecutor` 参数 |
| `spring.task.execution.shutdown.await-termination` | — | 关闭时是否等待任务结束 |
| `spring.task.scheduling.pool.size` / `thread-name-prefix` | — | 调度线程池 |
| `spring.webservices.path` | `/services` | Web Services 端点基础路径 |
| `spring.webservices.wsdl-locations` | — | WSDL 位置 |
| `spring.batch.job.enabled` | `true`（有 job 时） | 启动时是否自动执行 job |
| `spring.batch.jdbc.initialize-schema` | `embedded` | 是否初始化 Batch 元数据表 |

### A.9 Web Properties（p731）

| 属性 | 默认值 | 说明 |
|---|---|---|
| `spring.mvc.servlet.load-on-startup` | `-1` | `DispatcherServlet` 加载优先级 |
| `spring.mvc.static-path-pattern` | `/**` | 静态资源匹配路径 |
| `spring.mvc.view.prefix` / `suffix` | — | 视图前后缀 |
| `spring.mvc.async.request-timeout` | — | 异步请求超时 |
| `spring.mvc.converters.preferred-json-mapper` | — | 强制 JSON 库：`jackson` / `gson` / `jsonb` |
| `spring.mvc.problemdetails.enabled` | `false` | 是否返回 RFC 7807 Problem Details |
| `spring.mvc.contentnegotiation.*` | — | 内容协商策略 |
| `spring.web.locale` / `spring.web.locale-resolver` | `accept-header` | 默认语言 / 解析器（`fixed` 才用 `spring.web.locale`） |
| `spring.web.resources.add-mappings` | `true` | 是否启用静态资源映射 |
| `spring.web.resources.cache.*` | — | 静态资源缓存策略 |
| `spring.webflux.base-path` | — | WebFlux 基础路径 |
| `spring.webflux.problemdetails.enabled` | `false` | WebFlux 版 Problem Details |
| `spring.webflux.format.date` / `date-time` / `time` | — | 绑定日期格式 |
| `spring.servlet.multipart.enabled` | `true` | 是否启用 multipart |
| `spring.servlet.multipart.max-file-size` | `1MB` | 单文件上限 |
| `spring.servlet.multipart.max-request-size` | `10MB` | 单请求上限 |
| `spring.servlet.multipart.file-size-threshold` | `0` | 超过即写磁盘 |
| `spring.error.whitelabel.enabled` | `true` | 是否启用默认 Whitelabel 错误页 |
| `spring.error.path` | `/error` | 错误页路径 |
| `spring.hateoas.use-hal-as-default-json-media-type` | `true` | 是否把 HAL 作为默认 JSON 媒体类型 |
| `spring.jersey.type` | `servlet` | `servlet` / `filter` |
| `spring.jersey.application-path` | — | Jersey 应用路径 |
| `spring.jersey.filter.order` | — | 过滤器顺序 |
| `spring.graphql.path` | `/graphql` | GraphQL 端点路径 |
| `spring.graphql.schema.*` | — | schema 位置、检查、检查报告 |
| `spring.graphql.cors.*` | — | GraphQL 端点的 CORS |
| `spring.codec.max-in-memory-size` | — | WebFlux 编解码内存上限 |
| `spring.codec.log-request-details` | `false` | 是否记录编解码细节（调试用） |

> [!question] `spring.mvc.*` 和 `spring.web.*` 有什么区别？
> `spring.web.*` 是 Web 通用配置（locale、resources），`spring.mvc.*` 只作用于 Spring **Spring MVC**（servlet 栈）；WebFlux 对应的是 `spring.webflux.*`。

### A.10 Templating Properties（p741）

| 属性 | 默认值 | 说明 |
|---|---|---|
| `spring.thymeleaf.enabled` | `true` | 是否启用 Thymeleaf |
| `spring.thymeleaf.prefix` | `classpath:/templates/` | 模板前缀 |
| `spring.thymeleaf.suffix` | `.html` | 模板后缀 |
| `spring.thymeleaf.mode` | `HTML` | 模板模式 |
| `spring.thymeleaf.cache` | `true` | 是否缓存（开发期常设 `false`） |
| `spring.thymeleaf.check-template` | `true` | 渲染前检查模板存在 |
| `spring.thymeleaf.check-template-location` | `true` | 检查模板目录存在 |
| `spring.thymeleaf.enable-spring-el-compiler` | `false` | 是否启用 SpringEL 编译器 |
| `spring.freemarker.charset` | `UTF-8` | 编码 |
| `spring.freemarker.cache` / `check-template-location` / `settings.*` | — | 缓存 / 检查 / 透传 FreeMarker `Configuration` |
| `spring.mustache.charset` | `UTF-8` | 编码 |
| `spring.mustache.prefix` | `classpath:/templates/` | 模板前缀 |
| `spring.mustache.reactive.media-types` | `text/html;charset=UTF-8` | 响应式渲染的媒体类型 |
| `spring.groovy.template.charset` | `UTF-8` | 编码 |

### A.11 Server Properties（p747）

| 属性 | 默认值 | 说明 |
|---|---|---|
| `server.port` | `8080` | 监听端口；`0` 表示随机端口；`-1` 表示关闭 HTTP 端口 |
| `server.address` | — | 绑定网卡地址 |
| `server.servlet.context-path` | `/` | 应用上下文路径 |
| `server.servlet.application-display-name` | — | 应用显示名 |
| `server.servlet.register-default-servlet` | `false` | 是否注册容器默认 Servlet |
| `server.servlet.session.timeout` | `30m` | 会话超时 |
| `server.servlet.session.cookie.*` | — | Cookie 名、域名、路径、http-only、secure、max-age |
| `server.servlet.session.tracking-modes` | — | 会话跟踪方式（COOKIE / URL / SSL） |
| `server.servlet.encoding.charset` | `UTF-8` | 请求/响应编码 |
| `server.servlet.encoding.enabled` | `true` | 是否启用强制编码过滤器 |
| `server.servlet.encoding.force` | `false` | 是否强制覆盖请求编码 |
| `server.servlet.jsp.init.*` | — | JSP Servlet 初始化参数 |
| `server.tomcat.threads.max` / `min-spare` | `200` / `10` | Tomcat 线程池 |
| `server.tomcat.accept-count` | `100` | 等待队列长度 |
| `server.tomcat.connection-timeout` | — | 连接超时 |
| `server.tomcat.uri-encoding` | `UTF-8` | URI 编码 |
| `server.tomcat.basedir` | — | Tomcat 工作目录 |
| `server.tomcat.max-http-form-post-size` | — | 表单 POST 上限 |
| `server.tomcat.accesslog.*` | — | 访问日志开关与格式 |
| `server.jetty.*` / `server.undertow.*` / `server.netty.*` | — | 其他容器的对应配置，见下表 |
| `server.max-http-request-header-size` | `8KB` | 请求头大小上限（注意属性名带 `request`） |
| `server.http2.enabled` | `false` | 是否启用 HTTP/2（仅在容器支持时生效） |
| `server.ssl.*` | — | 证书、密钥库、协议、密码套件 |
| `server.compression.enabled` | `false` | 是否启用响应压缩 |
| `server.compression.mime-types` | `[text/html, text/xml, text/plain, text/css, text/javascript, application/javascript, application/json, application/xml]` | 参与压缩的 MIME 列表 |
| `server.compression.min-response-size` | `2KB` | 触发压缩的最小 `Content-Length` |
| `server.compression.excluded-user-agents` | — | 不压缩的 user agent 列表 |
| `server.error.whitelabel.enabled` | `true` | 是否显示默认 Whitelabel 错误页 |
| `server.servlet.jsp.class-name` | `org.apache.jasper.servlet.JspServlet` | JSP Servlet 类名 |
| `server.servlet.jsp.registered` | `true` | 是否注册 JSP Servlet |
| `server.servlet.session.persistent` | `false` | 重启之间是否持久化会话 |
| `server.servlet.session.store-dir` | — | 会话持久化目录 |
| `server.reactive.session.timeout` | `30m` | WebFlux 会话超时（与 Servlet 侧同名属性**各管各的**） |

> [!warning] 属性名易错：`max-http-request-header-size`
> 原文该条写的是 `server.max-http-request-header-size`（**带 `request`**），归在通用段而非 `server.servlet.*` 下。
> 老版本/很多博客写的 `server.max-http-header-size` 在 3.0 里已不适用，配置不生效时先查名字。

> [!tip] `encoding.force-request` 的隐藏默认值
> 原文："**Defaults to true when `force` has not been specified**"。
> 也就是说只要你没显式设 `server.servlet.encoding.force`，`force-request` 就是 `true` —— 这是 Boot 2.x 以来的行为（默认强制请求编码），排查中文乱码时要记得。

#### A.11.1 SSL 属性（p752–753）

| 属性（省去 `server.ssl` 前缀） | 默认值 | 说明 |
|---|---|---|
| `.enabled` | `true` | 是否启用 SSL |
| `.protocol` | `TLS` | 使用的 SSL 协议 |
| `.certificate` / `.certificate-private-key` | — | PEM 证书 / 私钥文件（**替代 key-store 的现代写法**） |
| `.key-alias` / `.key-password` | — | 密钥库中的别名 / 该密钥的口令 |
| `.key-store` / `.key-store-password` / `.key-store-provider` / `.key-store-type` | — | 密钥库路径、口令、Provider、类型（通常 jks） |
| `.trust-store` / `.trust-store-password` / `.trust-store-provider` / `.trust-store-type` | — | 信任库四件套 |
| `.trust-certificate` / `.trust-certificate-private-key` | — | PEM 编码的 CA 证书 / 其私钥 |
| `.ciphers` | — | 支持的加密套件 |
| `.client-auth` | — | 客户端认证模式（**需要 trust store**） |
| `.enabled-protocols` | — | 启用的 SSL 协议列表 |

#### A.11.2 Jetty 属性（p748–749）

| 属性（省去 `server.jetty` 前缀） | 默认值 | 说明 |
|---|---|---|
| `.accesslog.enabled` | `false` | 是否开启访问日志 |
| `.accesslog.append` | `false` | 是否追加写入（而非覆盖） |
| `.accesslog.format` | `ncsa` | 日志格式；设了 `custom-format` 会**覆盖**它 |
| `.accesslog.custom-format` | — | 自定义格式，见 `CustomRequestLog` |
| `.accesslog.filename` | — | 日志文件名；不指定则输出到 `System.err` |
| `.accesslog.file-date-format` | — | 文件名中的日期格式 |
| `.accesslog.retention-period` | `31` | 轮转日志保留天数 |
| `.accesslog.ignore-paths` | — | 不记录的请求路径 |
| `.connection-idle-timeout` | — | 连接空闲多久后关闭 |
| `.max-http-form-post-size` | `200000B` | 表单 POST 内容上限（Jetty 用**字节数**而非 `2MB` 写法） |
| `.threads.acceptors` | `-1` | acceptor 线程数，`-1` 表示由运行环境推导 |
| `.threads.selectors` | `-1` | selector 线程数，`-1` 同上 |
| `.threads.min` | `8` | 最小线程数 |
| `.threads.max` | `200` | 最大线程数 |
| `.threads.idle-timeout` | `60000ms` | 线程最大空闲时间 |
| `.threads.max-queue-capacity` | — | 线程池队列容量（按线程配置推导默认值） |

#### A.11.3 Netty（Reactor Netty）属性（p749）

| 属性（省去 `server.netty` 前缀） | 默认值 | 说明 |
|---|---|---|
| `.connection-timeout` | — | 连接超时 |
| `.idle-timeout` | — | 空闲超时；不指定表示**永不超时** |
| `.initial-buffer-size` | `128B` | HTTP 请求解码的初始缓冲区大小 |
| `.max-initial-line-length` | `4KB` | 请求行最大长度 |
| `.max-keep-alive-requests` | — | 单连接最大请求数；默认不限 |
| `.h2c-max-content-length` | `0B` | H2C 升级请求的最大内容长度 |
| `.validate-headers` | `true` | 解码请求时是否校验 header |

#### A.11.4 Tomcat 访问日志属性（p753–754）

| 属性（省去 `server.tomcat.accesslog` 前缀） | 默认值 | 说明 |
|---|---|---|
| `.enabled` | `false` | 是否开启访问日志 |
| `.buffered` | `true` | 是否缓冲输出（周期性 flush） |
| `.directory` | `logs` | 日志目录（绝对或相对 Tomcat base） |
| `.pattern` | `common` | 日志格式 |
| `.file-date-format` | `.yyyy-MM-dd` | 文件名日期后缀 |
| `.max-days` | `-1` | 保留天数，`-1` 表示不删除 |
| `.check-exists` | `false` | 是否检查文件存在（外部进程改名后可重建） |
| `.encoding` | — | 日志文件字符集，默认系统字符集 |
| `.locale` | — | 时间戳格式化 locale，默认 JVM locale |
| `.ipv6-canonical` | `false` | 是否用 RFC 5952 的 IPv6 规范格式 |
| `.condition-if` / `.condition-unless` | — | 依据 `ServletRequest` 属性决定是否记录 |
| `server.forward-headers-strategy` | `none` | `native` / `framework` / `none`，决定是否信任 `X-Forwarded-*` |
| `server.shutdown` | `immediate` | `graceful` 时配合 `spring.lifecycle.timeout-per-shutdown-phase` |
| `server.error.path` | `/error` | 错误页路径 |
| `server.error.include-message` / `include-stacktrace` / `include-exception` / `include-binding-errors` | `never` / `never` / `false` / `never` | 错误响应中暴露多少细节（生产环境务必收紧） |
| `server.reactive.session.*` | — | WebFlux 会话配置 |

### A.12 Security Properties（p760）

| 属性 | 默认值 | 说明 |
|---|---|---|
| `spring.security.user.name` | `user` | 默认用户名 |
| `spring.security.user.password` | 随机（启动时打印） | 默认用户密码 |
| `spring.security.user.roles` | — | 默认用户角色 |
| `spring.security.filter.order` | `-100` | Security 过滤器链顺序 |
| `spring.security.filter.dispatcher-types` | `[async, error, forward, include, request]` | 过滤器作用于哪些 dispatcher type |
| `spring.security.oauth2.client.registration.*` | — | OAuth2 客户端注册（client-id / client-secret / scope 等） |
| `spring.security.oauth2.client.provider.*` | — | OAuth2 提供方端点 |
| `spring.security.oauth2.resourceserver.jwt.*` | — | 资源服务器 JWT 校验（issuer-uri / jwk-set-uri / audiences） |
| `spring.security.saml2.relyingparty.registration.*` | — | SAML 2.0 配置 |

#### A.12.1 资源服务器 JWT / 不透明令牌（p760–761）

> [!tip] JWT 与 Opaque Token 二选一
> `issuer-uri` / `jwk-set-uri` / `public-key-location` 属于 **JWT** 路线；`opaquetoken.*` 属于 **不透明令牌**（走 introspection 端点回调授权服务器）路线。
> 配了 `jwt.issuer-uri` 就不需要 `jwk-set-uri` —— Boot 会从 OIDC 发现文档自动推导。

| 属性（省去 `spring.security.oauth2.resourceserver` 前缀） | 默认值 | 说明 |
|---|---|---|
| `.jwt.audiences` | — | JWT 的目标接收方（`aud` 声明） |
| `.jwt.issuer-uri` | — | OIDC 发现端点，或 RFC 8414 定义的 OAuth 2.0 授权服务器元数据端点 |
| `.jwt.jwk-set-uri` | — | 用于校验 JWT 签名的 JSON Web Key URI |
| `.jwt.jws-algorithms` | `RS256` | 校验数字签名所用的 JWA 算法 |
| `.jwt.public-key-location` | — | 存放校验用公钥的文件位置 |
| `.opaquetoken.client-id` | — | 调用 introspection 端点的客户端 id |
| `.opaquetoken.client-secret` | — | 调用 introspection 端点的客户端密钥 |
| `.opaquetoken.introspection-uri` | — | 执行令牌内省（introspection）的 OAuth 2.0 端点 |

> [!warning] 默认用户密码的"随机"
> 不设 `spring.security.user.password` 时，Boot 每次启动会**生成随机密码并打印在控制台**（`Using generated security password: …`）。
> 这个行为常被误认为"配错了"，实际是 `UserDetailsServiceAutoConfiguration` 的兜底逻辑。

### A.13 RSocket Properties（p761）

| 属性 | 默认值 | 说明 |
|---|---|---|
| `spring.rsocket.server.port` | — | RSocket 监听端口（不设则不启动 RSocket 服务器） |
| `spring.rsocket.server.transport` | `tcp` | `tcp` / `websocket` |
| `spring.rsocket.server.mapping-path` | — | WebSocket 传输时的映射路径 |
| `spring.rsocket.server.address` | — | 绑定地址 |
| `spring.rsocket.server.fragment-size` | — | 消息分片大小（MTU），超过该值的帧会被分片 |
| `spring.rsocket.server.ssl.*` | — | RSocket 的 TLS 配置，见下表 |

#### A.13.1 RSocket TLS 全量属性（p761–762）

> [!note] 与 `server.ssl.*` 的关系
> 内嵌 Web 服务器的 TLS 是 `server.ssl.*`（附录 A.11），RSocket 服务器**另有一套** `spring.rsocket.server.ssl.*`，两者**互不影响**。
> 下面 18 条按原文逐条列出（只有 `enabled` 与 `protocol` 有默认值）。

| 属性（省去 `spring.rsocket.server.ssl` 前缀） | 默认值 | 说明 |
|---|---|---|
| `.certificate` | — | PEM 编码的 SSL 证书文件路径 |
| `.certificate-private-key` | — | 该证书对应的 PEM 私钥文件 |
| `.ciphers` | — | 支持的 SSL 加密套件 |
| `.client-auth` | — | 客户端认证模式（**需要配置 trust store**） |
| `.enabled` | `true` | 是否启用 SSL |
| `.enabled-protocols` | — | 启用的 SSL 协议 |
| `.key-alias` | — | 密钥库中标识密钥的别名 |
| `.key-password` | — | 访问该密钥的口令 |
| `.key-store` | — | 存放 SSL 证书的密钥库路径（通常是 jks 文件） |
| `.key-store-password` | — | 密钥库口令 |
| `.key-store-provider` | — | 密钥库的 Provider |
| `.key-store-type` | — | 密钥库类型 |
| `.protocol` | `TLS` | 使用的 SSL 协议 |
| `.trust-certificate` | — | PEM 编码的 CA 证书文件 |
| `.trust-certificate-private-key` | — | CA 证书对应的 PEM 私钥文件 |
| `.trust-store` | — | 存放证书的信任库 |
| `.trust-store-password` | — | 信任库口令 |
| `.trust-store-provider` | — | 信任库的 Provider |
| `.trust-store-type` | — | 信任库类型 |

> [!warning] 注意 `client-auth` 的隐含要求
> 原文在 `client-auth` 描述里明确写了 "**Requires a trust store**" —— 只设 `client-auth` 而不配 `trust-store*` 会在启动/握手时失败。

### A.14 Actuator Properties（p762）

> [!info] 这是仅次于 Data 的第二大组
> PDF p762–790（印页 741–769）。下表只列"**排错必查**"的部分，完整清单见原表或第 13 章 **Actuator**。

| 属性 | 默认值 | 说明 |
|---|---|---|
| `management.endpoints.web.base-path` | `/actuator` | HTTP 端点基础路径 |
| `management.endpoints.web.path-mapping.*` | — | 单个端点的路径重映射 |
| `management.endpoints.web.exposure.include` | `health` | 暴露哪些端点；`*` 表示全部 |
| `management.endpoints.web.exposure.exclude` | — | 排除哪些端点（优先级高于 include） |
| `management.endpoints.jmx.exposure.include` / `exclude` | `*` / — | JMX 侧暴露控制 |
| `management.endpoint.health.show-details` | `never` | `never` / `when-authorized` / `always` |
| `management.endpoint.health.show-components` | — | 细化到组件级别 |
| `management.endpoint.health.probes.enabled` | `false` | 是否暴露 K8s liveness/readiness 探针 |
| `management.endpoint.health.group.*` | — | 健康组定义（include / exclude / show-details / status） |
| `management.health.defaults.enabled` | `true` | 内置健康指示器总开关 |
| `management.endpoint.shutdown.enabled` | `false` | 是否允许 `/actuator/shutdown` |
| `management.endpoint.env.enabled` / `beans.*` / `configprops.*` | — | 敏感端点开关 |
| `management.server.port` | 与 `server.port` 相同 | 管理端口（分离部署监控流量的关键配置） |
| `management.server.address` | — | 管理服务器绑定地址 |
| `management.server.ssl.*` | — | 管理服务器 TLS |
| `management.server.base-path` | — | 管理服务器独立上下文路径 |
| `management.endpoints.access.*` | — | 3.0 新增的端点访问默认策略 |
| `management.info.env.enabled` | `true` | `/actuator/info` 是否暴露 env 贡献者 |
| `management.info.git.mode` | `simple` | git 信息展示模式 |
| `management.metrics.export.*` | — | 各监控系统导出器（Prometheus / Datadog / Dynatrace / New Relic …） |
| `management.metrics.tags.*` | — | 全局公共标签 |
| `management.metrics.use-global-registry` | `true` | 是否复用 Micrometer 全局 registry |
| `management.metrics.distribution.*` | — | 直方图/百分位/SLO 边界 |
| `management.metrics.enable.*` / `management.metrics.web.server.request.*` | — | 单个指标开关 |
| `management.tracing.enabled` | `true` | 是否启用链路追踪 |
| `management.tracing.sampling.probability` | `0.1` | 采样率 |
| `management.zipkin.tracing.endpoint` | — | Zipkin 上报地址 |
| `management.otlp.tracing.endpoint` | — | OTLP 上报地址 |
| `management.wavefront.*` | — | Wavefront 相关 |
| `management.httpexchanges.recording.enabled` | `false` | 是否记录 HTTP exchanges |
| `management.observations.enable.*` | — | 单个观测点开关 |
| `management.cloudfoundry.enabled` | `true` | Cloud Foundry 集成 |
| `management.cloudfoundry.skip-ssl-validation` | `false` | 跳过 SSL 校验 |

#### A.14 导出器 / 上报器默认端点速查（p762–790）

> [!info] 为什么单独列这张表
> 排障时最常问的是"**它默认往哪儿发？**"。下面这些值都取自原书属性表（`management.*` 导出/上报类），可直接对照现网配置核对。

| 属性 | 默认值 | 含义 |
|---|---|---|
| `management.jmx.metrics.export.domain` | `metrics` | JMX 导出的 domain |
| `management.jmx.metrics.export.step` | `1m` | 导出间隔 |
| `management.kairos.metrics.export.uri` | `http://localhost:8080/api/v1/datapoints` | KairosDB ingest 端点 |
| `management.kairos.metrics.export.batch-size` | `10000` | 每批发送量 |
| `management.newrelic.metrics.export.uri` | `https://insights-collector.newrelic.com` | New Relic 上报端点 |
| `management.newrelic.metrics.export.event-type` | `SpringBootSample` | 事件类型 |
| `management.newrelic.metrics.export.batch-size` | `10000` | 每批发送量 |
| `management.otlp.metrics.export.url` | `http://localhost:4318/v1/metrics` | OTLP 指标端点 |
| `management.otlp.metrics.export.batch-size` | `10000` | 每批发送量 |
| `management.signalfx.metrics.export.uri` | `https://ingest.signalfx.com` | SignalFx ingest 端点 |
| `management.signalfx.metrics.export.step` | `10s` | 推送间隔 |
| `management.stackdriver.metrics.export.resource-type` | `global` | Stackdriver 资源类型 |
| `management.stackdriver.metrics.export.batch-size` | `10000` | 每批发送量 |
| `management.statsd.metrics.export.flavor` | `datadog` | StatsD 方言（另可选 `etsy` 等） |
| `management.statsd.metrics.export.protocol` | `udp` | 传输协议 |
| `management.statsd.metrics.export.max-packet-length` | `1400` | 单包最大长度 |
| `management.statsd.metrics.export.polling-frequency` | `10s` | 轮询频率 |
| `management.wavefront.uri` | `https://longboard.wavefront.com` | Wavefront 服务地址 |
| `management.wavefront.sender.batch-size` | `10000` | 每批发送量 |
| `management.wavefront.sender.flush-interval` | `1s` | 刷新间隔 |
| `management.wavefront.sender.max-queue-size` | `50000` | 发送队列上限 |
| `management.prometheus.metrics.export.pushgateway.base-url` | `http://localhost:9091` | Pushgateway 地址 |
| `management.prometheus.metrics.export.pushgateway.enabled` | `false` | 是否启用 Pushgateway |
| `management.prometheus.metrics.export.pushgateway.push-rate` | `1m` | 推送频率 |
| `management.prometheus.metrics.export.pushgateway.shutdown-operation` | `none` | 关闭时动作 |
| `management.zipkin.tracing.endpoint` | `http://localhost:9411/api/v2/spans` | Zipkin 上报端点 |
| `management.zipkin.tracing.connect-timeout` | `1s` | 连接超时 |
| `management.zipkin.tracing.read-timeout` | `10s` | 读超时 |
| `management.tracing.propagation.type` | `W3C` | 传播格式 |
| `management.metrics.system.diskspace.paths` | `[.]` | 磁盘空间指标监控路径 |
| `management.server.ssl.protocol` | `TLS` | 管理服务器 SSL 协议 |

> [!warning] 关于本表的口径
> 以上为原书附录 A 属性表给出的**出厂默认值**；实际值会随 classpath 上依赖与自动配置条件变化，排障时以 `/actuator/configprops` 与 `/actuator/env` 实测为准。

### A.15 Devtools Properties（p791）

| 属性 | 默认值 | 说明 |
|---|---|---|
| `spring.devtools.restart.enabled` | `true` | 是否启用自动重启 |
| `spring.devtools.restart.exclude` | — | 不触发重启的路径（默认含 `META-INF/maven/**`、`static/**`、`templates/**` 等） |
| `spring.devtools.restart.additional-paths` | — | 额外监视路径 |
| `spring.devtools.restart.additional-exclude` | — | 额外排除路径 |
| `spring.devtools.restart.poll-interval` | — | 轮询间隔 |
| `spring.devtools.restart.quiet-period` | — | 静默期（文件稳定多久才重启） |
| `spring.devtools.restart.trigger-file` | — | 触发文件（改它才重启） |
| `spring.devtools.restart.log-condition-evaluation-delta` | `true` | 是否打印条件评估差异（排查 **自动配置** 的神器） |
| `spring.devtools.livereload.enabled` | `true` | 是否启用 LiveReload |
| `spring.devtools.livereload.port` | `35729` | LiveReload 端口 |
| `spring.devtools.remote.secret` | — | 远程更新的密钥 |
| `spring.devtools.remote.context-path` | `/.~~spring-boot!~` | 远程 devtools 端点路径 |
| `spring.devtools.remote.proxy.host` / `port` | — | 远程代理 |
| `spring.devtools.add-properties` | `true` | 是否添加 devtools 默认属性 |

### A.16 Testing Properties（p792）

| 属性 | 默认值 | 说明 |
|---|---|---|
| `spring.test.database.replace` | `any` | `any` / `none`，测试数据源是否替换自动配置的 **DataSource** |
| `spring.test.mockmvc.print` | `default` | MockMvc 打印模式 |

> [!warning] 本组原文**只有 2 条**（已核实）
> 附录 A 的 Testing 组是全表最短的一组，PDF p792 上**仅列出上面两个属性**。
> 不要脑补 `spring.test.webtestclient.*` 之类的条目 —— 原文附录 A 未收录；`WebTestClient` 的超时与响应缓冲请走 `WebTestClient.Builder`（如 `responseTimeout(...)`），而不是配置属性。
> 顺带记住：`spring.test.database.replace=any` 意味着 `@DataJpaTest` / `@DataJdbcTest` 等 SQL 切片会**自动把你的真实 DataSource 换成内嵌库**，这就是为什么切片测试不会写坏生产库。

> [!info] 建议复习原书图表：第 666 页 - 附录 A 表格
> 附录 A 的表格结构本身就是"**属性 = 模块契约**"的可视化：按前缀分组即可反推出 Spring Boot 到底对多少技术做了自动配置。

## 附录 B：Configuration Metadata（p792）

> [!abstract] 一句话定位
> 你在 IDEA 里写 `application.yml` 时**能自动补全、能看注释、能把 `ddl-auto` 的候选值列出来**，靠的就是这一节描述的元数据文件。Spring Boot jar 里带着 `META-INF/spring-configuration-metadata.json`，IDE 读它来提供上下文帮助。
> 绝大多数元数据是**编译期**由 `spring-boot-configuration-processor` 扫描 `@ConfigurationProperties` 自动生成的；边角场景可以手写在 `META-INF/additional-spring-configuration-metadata.json` 里。

### B.1 Metadata Format（p793）

**文件位置**：jar 内 `META-INF/spring-configuration-metadata.json`，JSON 结构分为三大块：`groups` / `properties` / `hints`。

```json
{"groups": [
    {
        "name": "server",
        "type": "org.springframework.boot.autoconfigure.web.ServerProperties",
        "sourceType": "org.springframework.boot.autoconfigure.web.ServerProperties"
    },
    {
        "name": "spring.jpa.hibernate",
        "type": "org.springframework.boot.autoconfigure.orm.jpa.JpaProperties$Hibernate",
        "sourceType": "org.springframework.boot.autoconfigure.orm.jpa.JpaProperties",
        "sourceMethod": "getHibernate()"
    }
],"properties": [
    {
        "name": "server.port",
        "type": "java.lang.Integer",
        "sourceType": "org.springframework.boot.autoconfigure.web.ServerProperties"
    },
    {
        "name": "server.address",
        "type": "java.net.InetAddress",
        "sourceType": "org.springframework.boot.autoconfigure.web.ServerProperties"
    },
    {
        "name": "spring.jpa.hibernate.ddl-auto",
        "type": "java.lang.String",
        "description": "DDL mode. This is actually a shortcut for the \"hibernate.hbm2ddl.auto\" property.",
        "sourceType": "org.springframework.boot.autoconfigure.orm.jpa.JpaProperties$Hibernate"
    }
],"hints": [
    {
        "name": "spring.jpa.hibernate.ddl-auto",
        "values": [
            {"value": "none",        "description": "Disable DDL handling."},
            {"value": "validate",    "description": "Validate the schema, make no changes to the database."},
            {"value": "update",      "description": "Update the schema if necessary."},
            {"value": "create",      "description": "Create the schema and destroy previous data."},
            {"value": "create-drop", "description": "Create and then destroy the schema at the end of the session."}
        ]
    }
]}
```

> [!note] 三类条目的分工
> - **property**：用户真正能赋值的配置项，如 `server.port`。
> - **group**：本身不能被赋值，只提供**上下文分组**，如 `server.port` / `server.address` 都属于 `server` 组。
> - **hint**：附加提示，让工具能给出取值建议（如 `ddl-auto` 的 5 个候选值）。
> - 注意：**并非每个 property 都必须有 group**，有些属性可以独立存在。

#### B.1.1 Group Attributes（p795）

| 属性 | 类型 | 说明 |
|---|---|---|
| `name` | String | 组的全名。**必填** |
| `type` | String | 组的数据类型类名：来自 `@ConfigurationProperties` 类则为其全限定名；来自 `@Bean` 方法则为其返回类型。未知时可省略 |
| `description` | String | 展示给用户的简短描述；建议首行给概要、末行以英文句号结尾 |
| `sourceType` | String | 贡献该组的源类名（例如带 `@ConfigurationProperties` 的 `@Bean` 方法所在的 `@Configuration` 类） |
| `sourceMethod` | String | 贡献该组的方法全名（含括号与参数类型） |

#### B.1.2 Property Attributes（p796）

| 属性 | 类型 | 说明 |
|---|---|---|
| `name` | String | 属性全名，**小写句点分隔**（如 `server.address`）。**必填** |
| `type` | String | 完整类型签名，可以是泛型（如 `java.util.Map<java.lang.String,com.example.MyEnum>`）。基本类型用包装类表示（`boolean` → `java.lang.Boolean`）；该类型可能是由 String 转换而来的复杂类型 |
| `description` | String | 简短描述 |
| `sourceType` | String | 贡献该属性的源类名 |
| `defaultValue` | Object | 未指定属性时使用的默认值；属性是数组时这里也可以给数组；未知时可省略 |
| `deprecation` | Deprecation | 是否已废弃，见下表 |

##### deprecation 对象的属性（p796）

| 属性 | 类型 | 说明 |
|---|---|---|
| `level` | String | `warning`（默认）或 `error`。`warning` 时属性**仍会被绑定**；`error` 时属性**不再被管理、不再绑定** |
| `reason` | String | 废弃原因 |
| `replacement` | String | 替代该属性的新属性全名 |

> [!warning] 原文历史遗留说明
> Spring Boot 1.3 之前用的是单个 `deprecated` 布尔属性，现在**仍以废弃方式支持**，但不应再使用；若既无 reason 也无 replacement，应写一个**空的 deprecation 对象**。

##### 声明式废弃（p797）
也可以在代码里给 getter 加 `@DeprecatedConfigurationProperty`：

```java
@ConfigurationProperties("my.app")
public class MyProperties {
    private String name;
    public String getName() { return this.name; }
    public void setName(String name) { this.name = name; }

    @Deprecated
    @DeprecatedConfigurationProperty(replacement = "my.app.name")
    public String getTarget() { return this.name; }   // 旧属性仍然可用，内部委托给 name

    @Deprecated
    public void setTarget(String target) { this.name = target; }
}
```

> [!tip] 迁移套路
> 旧属性保留 → 加 `@DeprecatedConfigurationProperty` → 元数据自动出现 hint → 等公开 API 可以删掉 `getTarget/setTarget` 时，hint 自动消失。若还想继续提示用户，**手动**加一条 `error` 级别的元数据（有 replacement 时尤其推荐）。代码方式**无法设置 level**，固定按 `warning` 处理。

#### B.1.3 Hint Attributes（p798）

| 属性 | 类型 | 说明 |
|---|---|---|
| `name` | String | 该 hint 指向的属性名，**必填**；若属性是 `Map`，则用 `.keys` / `.values` 后缀分别指向键与值（如 `system.contexts.keys`） |
| `values` | ValueHint[] | 合法取值列表，每项可有 `value`（必填，数组属性时可给数组）与 `description` |
| `providers` | ValueProvider[] | provider 列表，每项有 `name` 与可选的 `parameters`（JSON 对象，随 provider 而定） |

#### B.1.4 Repeated Metadata Items（p799）

**同名（`property` + `group`）的对象可以在一个元数据文件里出现多次**。典型场景：**两个不同的类绑定到同一个前缀**，各自的属性名可能重叠。

- 原文立场：这种重复**不应常见**，但**元数据消费方（IDE、配置工具）必须保证能正确处理**它 —— 不能假设 "一个前缀只对应一个条目"。

> [!warning] 自己写元数据工具时
> 解析 `additional-spring-configuration-metadata.json` 时若用 `Map<name, item>` 做去重，会**丢掉后半段的 hint / deprecation**。应按**列表**累积、同名做合并。

### B.2 Providing Manual Hints（p799）

手动元数据能做的事只有两件：① 列出属性的**候选值**；② 给属性**关联 provider**，让工具能根据项目上下文动态发现候选值。

#### B.2.1 Value Hint（p799）

- `Map` 类型属性**不能给 map 本身加 hint**，只能给 `.keys` 或 `.values` 加。

```java
@ConfigurationProperties("my")
public class MyProperties {
    private Map<String, Integer> contexts;
    // getter/setter
}
```

```json
{"hints": [
    {
        "name": "my.contexts.keys",
        "values": [{"value": "sample1"}, {"value": "sample2"}]
    }
]}
```

> [!tip] 官方建议
> 这种情况**优先改用 `Enum`** 而不是手写 hint —— 只要 IDE 支持，这是最有效的自动补全方案。

#### B.2.2 Value Providers（p800）

| Provider | 作用 |
|---|---|
| `any` | 允许额外提供任意值（仍按属性类型做常规校验） |
| `class-reference` | 自动补全项目中可用的类，通常用 `target` 参数限定基类 |
| `handle-as` | 把属性当作 `target` 指定的更高级类型来处理（`target` 必填） |
| `logger-name` | 自动补全合法的 logger 名与 logger 组（包名、类名、已定义的组） |
| `spring-bean-reference` | 自动补全当前项目中已定义的 bean 名，通常用 `target` 限定类型 |
| `spring-profile-name` | 自动补全项目中定义的 Spring profile 名 |

> [!warning] provider 使用规则（p801）
> - 一个属性**同一时刻只能激活一个** provider，但可以声明多个（IDE 会挑它**能处理的第一个**）。
> - 因此**把最强的 provider 放最前面**。
> - 若所有 provider 都不被 IDE 支持，就不会有任何特殊补全。
> - 原文明确提醒：这是个**较新的特性，各 IDE 的采纳进度不一**。

**`any` 示例（p801）** —— 既推荐 `on`/`off`，也不禁止其它值：

```json
{"hints": [
    {
        "name": "system.state",
        "values": [{"value": "on"}, {"value": "off"}],
        "providers": [{"name": "any"}]
    }
]}
```

**`class-reference`（p802）** —— 参数：`target`（String(Class)，默认 none，用于过滤候选类）、`concrete`（boolean，默认 `true`，是否只接受具体类）：

```json
{"hints": [
    {
        "name": "server.servlet.jsp.class-name",
        "providers": [{"name": "class-reference",
            "parameters": {"target": "jakarta.servlet.http.HttpServlet"}}]
    }
]}
```

**`handle-as`（p803）** —— 典型场景：属性实际语义是 `Resource` / `Charset` / `Locale` / `MimeType`，但为了让配置类不依赖可能不在 classpath 上的类型，字段声明成 `String`。支持的 `target` 类型：

- 任意 `java.lang.Enum`（但官方建议直接把属性声明成 Enum）
- `java.nio.charset.Charset`（如 `UTF-8`）
- `java.util.Locale`（如 `en_US`）
- `org.springframework.util.MimeType`（如 `text/plain`）
- `org.springframework.core.io.Resource`（如 `classpath:/sample.properties`）

```json
{"hints": [
    {
        "name": "spring.liquibase.change-log",
        "providers": [{"name": "handle-as",
            "parameters": {"target": "org.springframework.core.io.Resource"}}]
    }
]}
```

> [!tip] 多值场景
> 若属性可接受多个值，把字段声明成 `Collection` 或数组类型，IDE 才能明白。

**`logger-name`（p804）** —— 参数 `group`（boolean，默认 `true`，是否考虑已知 group）。`logging.level` 的键是 logger 名、值是日志级别，官方为内置日志组补了专用 value hint：

```json
{"hints": [
    {
        "name": "logging.level.keys",
        "values": [
            {"value": "root", "description": "Root logger used to assign the default logging level."},
            {"value": "sql",  "description": "SQL logging group including Hibernate SQL logger."},
            {"value": "web",  "description": "Web logging group including codecs."}
        ],
        "providers": [{"name": "logger-name"}]
    },
    {
        "name": "logging.level.values",
        "values": [{"value": "trace"}, {"value": "debug"}, {"value": "info"}, {"value": "warn"},
                   {"value": "error"}, {"value": "fatal"}, {"value": "off"}],
        "providers": [{"name": "any"}]
    }
]}
```

**`spring-bean-reference`（p805）** —— 参数 `target`（bean 类型全限定名）：

```json
{"hints": [
    {
        "name": "spring.jmx.server",
        "providers": [{"name": "spring-bean-reference",
            "parameters": {"target": "javax.management.MBeanServer"}}]
    }
]}
```

> [!warning] 注意（p806）
> **binder 并不知道元数据的存在**。即使加了 `spring-bean-reference` hint，你仍需在代码里用 `ApplicationContext` 把 bean 名转换成真正的 Bean 引用。
> 另外这里的 `target` 原文写的是 `javax.management.MBeanServer`，而全书其他部分已全面切到 Jakarta 命名空间 —— 属于**原文残留/不一致**，实际按你项目的 Jakarta 版本写。

##### `spring-profile-name`（p806）

```json
{"hints": [
    {
        "name": "spring.profiles.active",
        "providers": [{"name": "spring-profile-name"}]
    }
]}
```

### B.3 Generating Your Own Metadata by Using the Annotation Processor（p807）

#### B.3.1 Configuring the Annotation Processor（p807）

在构建里**引入注解处理器** `spring-boot-configuration-processor`，它会扫描 `@ConfigurationProperties` 类并生成元数据。

```xml
<!-- Maven：应声明为 optional -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-configuration-processor</artifactId>
    <optional>true</optional>
</dependency>
```

```groovy
// Gradle：声明在 annotationProcessor 配置中
dependencies {
    annotationProcessor "org.springframework.boot:spring-boot-configuration-processor"
}
```

若同时使用 `additional-spring-configuration-metadata.json`，Gradle 下需要让 `compileJava` 依赖 `processResources`，保证注解处理器运行时附加元数据已就绪：

```groovy
tasks.named('compileJava') {
    inputs.files(tasks.named('processResources'))
}
```

> [!warning] 两个常见冲突
> - **AspectJ**：必须保证注解处理器只跑一次。可用 `maven-apt-plugin` 显式配置，或让 AspectJ 插件包办所有处理并在 `maven-compiler-plugin` 里写 `<proc>none</proc>`。
> - **Lombok**：必须保证 Lombok 的注解处理器**先于** `spring-boot-configuration-processor` 运行。Maven 下用 compiler 插件的 `annotationProcessors` 属性显式排序；若靠 classpath 自动发现，则 **lombok 依赖要写在 spring-boot-configuration-processor 之前**。

#### B.3.2 Automatic Metadata Generation（p808）

处理器会同时扫描**类**和**方法**上的 `@ConfigurationProperties`。属性发现规则：

| 情形 | 结果 |
|---|---|
| 类有**唯一带参构造器**且未标注 `@Autowired` | 每个构造器参数生成一个属性 |
| 有构造器显式标注 `@ConstructorBinding` | 为该构造器的每个参数生成属性 |
| 其它情况 | 通过标准 getter/setter 发现；集合与 Map 类型**只有 getter 也能识别** |

> [!note] 支持 Lombok
> 处理器支持 `@Data`、`@Value`、`@Getter`、`@Setter` 这四种 Lombok 注解。

```java
@ConfigurationProperties(prefix = "my.server")
public class MyServerProperties {
    /** Name of the server. */
    private String name;
    /** IP address to listen to. */
    private String ip = "127.0.0.1";
    /** Port to listener to. */
    private int port = 9797;
    // getters/setters
}
```

生成结果：`my.server.name`（无默认值）、`my.server.ip`（默认 `"127.0.0.1"`）、`my.server.port`（默认 `9797`）；字段上的 **Javadoc 会成为 description**（如 `my.server.ip` 的描述是 `"IP address to listen to."`）。

> [!warning] 默认值探测的限制（p810）
> - `@ConfigurationProperties` 字段的 Javadoc **只能用纯文本**（不会做任何预处理就塞进 JSON）。
> - 默认值必须**静态提供**：不要引用别的类里定义的常量。
> - 处理器**无法自动识别 `Enum` 与 `Collection` 的默认值**（原文此处拼写为 `Collectionss`，属原文笔误）。
> - 探测不到时，用手动元数据补 `defaultValue`。

```java
@ConfigurationProperties(prefix = "my.messaging")
public class MyMessagingProperties {
    private List<String> addresses = new ArrayList<>(Arrays.asList("a", "b"));
    private ContainerType containerType = ContainerType.SIMPLE;   // SIMPLE / DIRECT
}
```

```json
{"properties": [
    {"name": "my.messaging.addresses",     "defaultValue": ["a", "b"]},
    {"name": "my.messaging.container-type","defaultValue": "simple"}
]}
```

> [!note]
> 补充已有属性的元数据时，**只有 `name` 是必填的**，其余字段按需覆盖。

#### B.3.3 Nested Properties（p812）

处理器会把**内部类**自动视为嵌套属性：

```java
@ConfigurationProperties(prefix = "my.server")
public class MyServerProperties {
    private String name;
    private Host host;                 // 内部类 → 子命名空间
    public static class Host {
        private String ip;
        private int port;
    }
}
```

产出 `my.server.name`、`my.server.host.ip`、`my.server.host.port` 三条属性。

> [!tip]
> 若嵌套的是**普通（非内部）类**，在字段上标 `@NestedConfigurationProperty` 即可获得同样效果。
> 该注解对**集合与 Map 无效** —— 这些类型会被自动识别，且每个只生成**一条**元数据属性。

#### B.3.4 Adding Additional Metadata（p813）

- 注解处理器会自动把 `META-INF/additional-spring-configuration-metadata.json` 的内容**合并**进主元数据文件。
- 若引用的属性已被自动探测到：**description / defaultValue / deprecation 会被覆盖**（仅当你指定了这些字段）。
- 若该属性在本模块中未被识别：作为**新属性**加入。
- 文件格式与 `spring-configuration-metadata.json` **完全一致**；该文件是可选的，没有额外属性就不要加。

> [!info] 建议复习原书图表：第 794 页 - 附录 B 元数据示例
> 一个 JSON 片段就把 `groups / properties / hints` 三层关系讲清楚了：**group 提供上下文、property 提供可配置项、hint 提供取值建议**。
## 附录 C：Auto-configuration Classes（p814）

> [!abstract] 这份清单怎么用
> 附录 C 列出 Spring Boot 提供的**全部自动配置类**。它的实战价值在于：当你怀疑"某个功能到底有没有被自动配置进来"时，先来这里确认**有没有这个类**，再去查它的条件。
> 原文强调：**更直接的办法是看自己应用的 conditions report**（`--debug`、`-Ddebug`，或 Actuator 应用的 `conditions` 端点），那才是"实际生效了哪些"的答案。

### C.1 spring-boot-autoconfigure（p814）

> [!info] 数量
> 本模块共 **142 个**自动配置类，按字母序排在 PDF p814–818（印页 793–797）。下表按**主题重新归类**（类名均为 `org.springframework.boot.autoconfigure.<子包>.XxxAutoConfiguration`）。

| 主题 | 自动配置类（省去 `AutoConfiguration` 后缀） |
|---|---|
| 核心 / 通用 | `Aop`、`ApplicationAvailability`、`ConfigurationProperties`、`Lifecycle`、`MessageSource`、`ProjectInfo`、`PropertyPlaceholder`、`SpringApplicationAdminJmx`、`Jmx`、`Validation`、`TaskExecution`、`TaskScheduling`、`HttpEncoding`、`HttpMessageConverters`、`Codecs`、`ClientHttpConnector`、`Jackson`、`Gson`、`Jsonb`、`HttpHandler`、`Netty` |
| Web（Servlet） | `DispatcherServlet`、`ServletWebServerFactory`、`EmbeddedWebServerFactoryCustomizer`、`WebMvc`、`ErrorMvc`、`Multipart`、`Hypermedia`、`SpringDataWeb`、`WebSessionIdResolver`、`WebSocketServlet`、`WebSocketMessaging`、`Jersey`、`RepositoryRestMvc` |
| Web（Reactive） | `WebFlux`、`ErrorWebFlux`、`ReactiveWebServerFactory`、`ReactiveMultipart`、`WebSocketReactive`、`WebClient`、`RestTemplate` |
| SQL 数据访问 | `DataSource`、`DataSourceTransactionManager`、`XA`、`JndiDataSource`、`JdbcTemplate`、`JdbcRepositories`、`JpaRepositories`、`HibernateJpa`、`Jooq`、`R2dbc`、`R2dbcData`、`R2dbcRepositories`、`R2dbcTransactionManager`、`SqlInitialization`、`Flyway`、`Liquibase`、`Jta`、`PersistenceExceptionTranslation`、`Transaction`、`Batch` |
| NoSQL | `Cassandra`、`CassandraData`、`CassandraReactiveData`、`CassandraRepositories`、`CassandraReactiveRepositories`、`Couchbase`、`CouchbaseData`、`CouchbaseReactiveData`、`CouchbaseRepositories`、`CouchbaseReactiveRepositories`、`ElasticsearchClient`、`ElasticsearchRestClient`、`ElasticsearchData`、`ElasticsearchRepositories`、`ReactiveElasticsearchClient`、`ReactiveElasticsearchRepositories`、`Mongo`、`MongoData`、`MongoReactive`、`MongoReactiveData`、`MongoRepositories`、`MongoReactiveRepositories`、`Neo4j`、`Neo4jData`、`Neo4jReactiveData`、`Neo4jRepositories`、`Neo4jReactiveRepositories`、`Redis`、`RedisReactive`、`RedisRepositories`、`Ldap`、`LdapRepositories`、`EmbeddedLdap`、`InfluxDb`、`Hazelcast`、`HazelcastJpaDependency` |
| 消息 | `Artemis`、`Jms`、`JndiConnectionFactory`、`Kafka`、`Rabbit`、`Integration`、`RSocketMessaging`、`RSocketRequester`、`RSocketStrategies`、`RSocketServer`、`RSocketSecurity`、`RSocketGraphQlClient` |
| 安全 | `Security`、`SecurityFilter`、`UserDetailsService`、`ReactiveSecurity`、`ReactiveUserDetailsService`、`OAuth2Client`、`OAuth2ResourceServer`、`ReactiveOAuth2Client`、`ReactiveOAuth2ResourceServer`、`Saml2RelyingParty` |
| 缓存 | `Cache` |
| 模板 | `FreeMarker`、`GroovyTemplate`、`Mustache`、`Thymeleaf` |
| GraphQL | `GraphQl`、`GraphQlQueryByExample`、`GraphQlQuerydsl`、`GraphQlRSocket`、`GraphQlReactiveQueryByExample`、`GraphQlReactiveQuerydsl`、`GraphQlWebFlux`、`GraphQlWebFluxSecurity`、`GraphQlWebMvc`、`GraphQlWebMvcSecurity` |
| 其它 | `MailSender`、`MailSenderValidator`、`SendGrid`、`Quartz`、`Session`、`WebServices`、`WebServiceTemplate`、`H2Console` |

> [!tip] 命名规律
> 看到 `XxxDataAutoConfiguration` + `XxxRepositoriesAutoConfiguration` 成对出现，基本就是 Spring Data 模块（`Data` 负责客户端/模板，`Repositories` 负责 Repository 扫描）。带 `Reactive` 前缀的即响应式版本。

#### C.1 完整类名字母序清单（142 个，p814–818）

> [!info] 为什么再列一遍全表
> 上面那张表是**按主题归类**（帮你建立"哪类功能有自动配置"的记忆），但排查时更常用的是**确认某个类到底存不存在**。
> 所以这里给出**原文顺序的完整清单**（即字母序），142 个一个不少，可直接 Ctrl+F。

| # | 自动配置类 | # | 自动配置类 |
|---|---|---|---|
| 1 | `AopAutoConfiguration` | 72 | `MailSenderValidatorAutoConfiguration` |
| 2 | `ApplicationAvailabilityAutoConfiguration` | 73 | `MessageSourceAutoConfiguration` |
| 3 | `ArtemisAutoConfiguration` | 74 | `MongoAutoConfiguration` |
| 4 | `BatchAutoConfiguration` | 75 | `MongoDataAutoConfiguration` |
| 5 | `CacheAutoConfiguration` | 76 | `MongoReactiveAutoConfiguration` |
| 6 | `CassandraAutoConfiguration` | 77 | `MongoReactiveDataAutoConfiguration` |
| 7 | `CassandraDataAutoConfiguration` | 78 | `MongoReactiveRepositoriesAutoConfiguration` |
| 8 | `CassandraReactiveDataAutoConfiguration` | 79 | `MongoRepositoriesAutoConfiguration` |
| 9 | `CassandraReactiveRepositoriesAutoConfiguration` | 80 | `MultipartAutoConfiguration` |
| 10 | `CassandraRepositoriesAutoConfiguration` | 81 | `MustacheAutoConfiguration` |
| 11 | `ClientHttpConnectorAutoConfiguration` | 82 | `Neo4jAutoConfiguration` |
| 12 | `CodecsAutoConfiguration` | 83 | `Neo4jDataAutoConfiguration` |
| 13 | `ConfigurationPropertiesAutoConfiguration` | 84 | `Neo4jReactiveDataAutoConfiguration` |
| 14 | `CouchbaseAutoConfiguration` | 85 | `Neo4jReactiveRepositoriesAutoConfiguration` |
| 15 | `CouchbaseDataAutoConfiguration` | 86 | `Neo4jRepositoriesAutoConfiguration` |
| 16 | `CouchbaseReactiveDataAutoConfiguration` | 87 | `NettyAutoConfiguration` |
| 17 | `CouchbaseReactiveRepositoriesAutoConfiguration` | 88 | `OAuth2ClientAutoConfiguration` |
| 18 | `CouchbaseRepositoriesAutoConfiguration` | 89 | `OAuth2ResourceServerAutoConfiguration` |
| 19 | `DataSourceAutoConfiguration` | 90 | `PersistenceExceptionTranslationAutoConfiguration` |
| 20 | `DataSourceTransactionManagerAutoConfiguration` | 91 | `ProjectInfoAutoConfiguration` |
| 21 | `DispatcherServletAutoConfiguration` | 92 | `PropertyPlaceholderAutoConfiguration` |
| 22 | `ElasticsearchClientAutoConfiguration` | 93 | `QuartzAutoConfiguration` |
| 23 | `ElasticsearchDataAutoConfiguration` | 94 | `R2dbcAutoConfiguration` |
| 24 | `ElasticsearchRepositoriesAutoConfiguration` | 95 | `R2dbcDataAutoConfiguration` |
| 25 | `ElasticsearchRestClientAutoConfiguration` | 96 | `R2dbcRepositoriesAutoConfiguration` |
| 26 | `EmbeddedLdapAutoConfiguration` | 97 | `R2dbcTransactionManagerAutoConfiguration` |
| 27 | `EmbeddedWebServerFactoryCustomizerAutoConfiguration` | 98 | `RSocketGraphQlClientAutoConfiguration` |
| 28 | `ErrorMvcAutoConfiguration` | 99 | `RSocketMessagingAutoConfiguration` |
| 29 | `ErrorWebFluxAutoConfiguration` | 100 | `RSocketRequesterAutoConfiguration` |
| 30 | `FlywayAutoConfiguration` | 101 | `RSocketSecurityAutoConfiguration` |
| 31 | `FreeMarkerAutoConfiguration` | 102 | `RSocketServerAutoConfiguration` |
| 32 | `GraphQlAutoConfiguration` | 103 | `RSocketStrategiesAutoConfiguration` |
| 33 | `GraphQlQueryByExampleAutoConfiguration` | 104 | `RabbitAutoConfiguration` |
| 34 | `GraphQlQuerydslAutoConfiguration` | 105 | `ReactiveElasticsearchClientAutoConfiguration` |
| 35 | `GraphQlRSocketAutoConfiguration` | 106 | `ReactiveElasticsearchRepositoriesAutoConfiguration` |
| 36 | `GraphQlReactiveQueryByExampleAutoConfiguration` | 107 | `ReactiveMultipartAutoConfiguration` |
| 37 | `GraphQlReactiveQuerydslAutoConfiguration` | 108 | `ReactiveOAuth2ClientAutoConfiguration` |
| 38 | `GraphQlWebFluxAutoConfiguration` | 109 | `ReactiveOAuth2ResourceServerAutoConfiguration` |
| 39 | `GraphQlWebFluxSecurityAutoConfiguration` | 110 | `ReactiveSecurityAutoConfiguration` |
| 40 | `GraphQlWebMvcAutoConfiguration` | 111 | `ReactiveUserDetailsServiceAutoConfiguration` |
| 41 | `GraphQlWebMvcSecurityAutoConfiguration` | 112 | `ReactiveWebServerFactoryAutoConfiguration` |
| 42 | `GroovyTemplateAutoConfiguration` | 113 | `RedisAutoConfiguration` |
| 43 | `GsonAutoConfiguration` | 114 | `RedisReactiveAutoConfiguration` |
| 44 | `H2ConsoleAutoConfiguration` | 115 | `RedisRepositoriesAutoConfiguration` |
| 45 | `HazelcastAutoConfiguration` | 116 | `RepositoryRestMvcAutoConfiguration` |
| 46 | `HazelcastJpaDependencyAutoConfiguration` | 117 | `RestTemplateAutoConfiguration` |
| 47 | `HibernateJpaAutoConfiguration` | 118 | `Saml2RelyingPartyAutoConfiguration` |
| 48 | `HttpEncodingAutoConfiguration` | 119 | `SecurityAutoConfiguration` |
| 49 | `HttpHandlerAutoConfiguration` | 120 | `SecurityFilterAutoConfiguration` |
| 50 | `HttpMessageConvertersAutoConfiguration` | 121 | `SendGridAutoConfiguration` |
| 51 | `HypermediaAutoConfiguration` | 122 | `ServletWebServerFactoryAutoConfiguration` |
| 52 | `InfluxDbAutoConfiguration` | 123 | `SessionAutoConfiguration` |
| 53 | `IntegrationAutoConfiguration` | 124 | `SpringApplicationAdminJmxAutoConfiguration` |
| 54 | `JacksonAutoConfiguration` | 125 | `SpringDataWebAutoConfiguration` |
| 55 | `JdbcRepositoriesAutoConfiguration` | 126 | `SqlInitializationAutoConfiguration` |
| 56 | `JdbcTemplateAutoConfiguration` | 127 | `TaskExecutionAutoConfiguration` |
| 57 | `JerseyAutoConfiguration` | 128 | `TaskSchedulingAutoConfiguration` |
| 58 | `JmsAutoConfiguration` | 129 | `ThymeleafAutoConfiguration` |
| 59 | `JmxAutoConfiguration` | 130 | `TransactionAutoConfiguration` |
| 60 | `JndiConnectionFactoryAutoConfiguration` | 131 | `UserDetailsServiceAutoConfiguration` |
| 61 | `JndiDataSourceAutoConfiguration` | 132 | `ValidationAutoConfiguration` |
| 62 | `JooqAutoConfiguration` | 133 | `WebClientAutoConfiguration` |
| 63 | `JpaRepositoriesAutoConfiguration` | 134 | `WebFluxAutoConfiguration` |
| 64 | `JsonbAutoConfiguration` | 135 | `WebMvcAutoConfiguration` |
| 65 | `JtaAutoConfiguration` | 136 | `WebServiceTemplateAutoConfiguration` |
| 66 | `KafkaAutoConfiguration` | 137 | `WebServicesAutoConfiguration` |
| 67 | `LdapAutoConfiguration` | 138 | `WebSessionIdResolverAutoConfiguration` |
| 68 | `LdapRepositoriesAutoConfiguration` | 139 | `WebSocketMessagingAutoConfiguration` |
| 69 | `LifecycleAutoConfiguration` | 140 | `WebSocketReactiveAutoConfiguration` |
| 70 | `LiquibaseAutoConfiguration` | 141 | `WebSocketServletAutoConfiguration` |
| 71 | `MailSenderAutoConfiguration` | 142 | `XADataSourceAutoConfiguration` |

> [!tip] 用清单反推功能边界
> 表里**没有**的类，就说明 Spring Boot 官方不为它做自动配置。例如你想自动配置某个 NoSQL 客户端却找不到对应条目，那就要自己写 `@Configuration` 或引第三方 starter。

### C.2 spring-boot-actuator-autoconfigure（p819）

> [!info] 数量
> 本模块共 **111 个**自动配置类（PDF p819–821，印页 798–800）。命名同样有强规律：

| 主题 | 自动配置类（省去 `AutoConfiguration` 后缀） |
|---|---|
| 端点基础设施 | `Endpoint`、`WebEndpoint`、`JmxEndpoint`、`JmxMetricsExport`、`JacksonEndpoint`、`ManagementContext`、`ServletManagementContext`、`ReactiveManagementContext`、`ManagementWebSecurity`、`ReactiveManagementWebSecurity`、`CloudFoundryActuator`、`ReactiveCloudFoundryActuator` |
| 内置端点 | `AuditEventsEndpoint`、`BeansEndpoint`、`CachesEndpoint`、`ConditionsReportEndpoint`、`ConfigurationPropertiesReportEndpoint`、`EnvironmentEndpoint`、`FlywayEndpoint`、`HealthEndpoint`、`HeapDumpWebEndpoint`、`HttpExchangesEndpoint`、`InfoEndpoint`、`IntegrationGraphEndpoint`、`LiquibaseEndpoint`、`LogFileWebEndpoint`、`LoggersEndpoint`、`MappingsEndpoint`、`MetricsEndpoint`、`QuartzEndpoint`、`ScheduledTasksEndpoint`、`SessionsEndpoint`、`ShutdownEndpoint`、`StartupEndpoint`、`ThreadDumpEndpoint` |
| 健康指示器 | `HealthContributor`、`AvailabilityHealthContributor`、`AvailabilityProbes`、`CassandraHealthContributor`、`CassandraReactiveHealthContributor`、`ConnectionFactoryHealthContributor`、`CouchbaseHealthContributor`、`CouchbaseReactiveHealthContributor`、`DataSourceHealthContributor`、`DiskSpaceHealthContributor`、`ElasticsearchRestHealthContributor`、`ElasticsearchReactiveHealthContributor`、`HazelcastHealthContributor`、`InfluxDbHealthContributor`、`JmsHealthContributor`、`LdapHealthContributor`、`MailHealthContributor`、`MongoHealthContributor`、`MongoReactiveHealthContributor`、`Neo4jHealthContributor`、`RabbitHealthContributor`、`RedisHealthContributor`、`RedisReactiveHealthContributor` |
| 监控指标 | `Metrics`、`SystemMetrics`、`JvmMetrics`、`CompositeMeterRegistry`、`CacheMetrics`、`ConnectionPoolMetrics`、`DataSourcePoolMetrics`、`HibernateMetrics`、`HttpClientObservations`、`JerseyServerMetrics`、`JettyMetrics`、`TomcatMetrics`、`LogbackMetrics`、`Log4J2Metrics`、`KafkaMetrics`、`LettuceMetrics`、`MongoMetrics`、`RabbitMetrics`、`RepositoryMetrics`、`TaskExecutorMetrics`、`StartupTimeMetricsListener` |
| 指标导出 | `AppOpticsMetricsExport`、`AtlasMetricsExport`、`DatadogMetricsExport`、`DynatraceMetricsExport`、`ElasticMetricsExport`、`GangliaMetricsExport`、`GraphiteMetricsExport`、`HumioMetricsExport`、`InfluxMetricsExport`、`JmxMetricsExport`、`KairosMetricsExport`、`NewRelicMetricsExport`、`OtlpMetricsExport`、`PrometheusMetricsExport`、`PrometheusExemplars`、`SignalFxMetricsExport`、`SimpleMetricsExport`、`StackdriverMetricsExport`、`StatsdMetricsExport`、`Wavefront`、`WavefrontMetricsExport` |
| 追踪 / 观测 | `MicrometerTracing`、`OpenTelemetry`、`Observation`、`Brave`、`Zipkin`、`WavefrontTracing`、`WebFluxObservation`、`WebMvcObservation`、`GraphQlObservation` |
| 其它 | `Audit`、`InfoContributor`、`HttpExchanges` |

> [!question] 为什么 `Wavefront` 有 3 个类？
> 因为 Wavefront 在 Spring Boot 里同时承担**指标导出**（`WavefrontMetricsExport`）、**追踪**（`WavefrontTracing`）和**统一接入/自动发现**（`Wavefront`）三件事。

#### C.2 完整类名字母序清单（111 个，p819–821）

| # | 自动配置类 | # | 自动配置类 |
|---|---|---|---|
| 1 | `AppOpticsMetricsExportAutoConfiguration` | 57 | `KairosMetricsExportAutoConfiguration` |
| 2 | `AtlasMetricsExportAutoConfiguration` | 58 | `LdapHealthContributorAutoConfiguration` |
| 3 | `AuditAutoConfiguration` | 59 | `LettuceMetricsAutoConfiguration` |
| 4 | `AuditEventsEndpointAutoConfiguration` | 60 | `LiquibaseEndpointAutoConfiguration` |
| 5 | `AvailabilityHealthContributorAutoConfiguration` | 61 | `Log4J2MetricsAutoConfiguration` |
| 6 | `AvailabilityProbesAutoConfiguration` | 62 | `LogFileWebEndpointAutoConfiguration` |
| 7 | `BeansEndpointAutoConfiguration` | 63 | `LogbackMetricsAutoConfiguration` |
| 8 | `BraveAutoConfiguration` | 64 | `LoggersEndpointAutoConfiguration` |
| 9 | `CacheMetricsAutoConfiguration` | 65 | `MailHealthContributorAutoConfiguration` |
| 10 | `CachesEndpointAutoConfiguration` | 66 | `ManagementContextAutoConfiguration` |
| 11 | `CassandraHealthContributorAutoConfiguration` | 67 | `ManagementWebSecurityAutoConfiguration` |
| 12 | `CassandraReactiveHealthContributorAutoConfiguration` | 68 | `MappingsEndpointAutoConfiguration` |
| 13 | `CloudFoundryActuatorAutoConfiguration` | 69 | `MetricsAutoConfiguration` |
| 14 | `CompositeMeterRegistryAutoConfiguration` | 70 | `MetricsEndpointAutoConfiguration` |
| 15 | `ConditionsReportEndpointAutoConfiguration` | 71 | `MicrometerTracingAutoConfiguration` |
| 16 | `ConfigurationPropertiesReportEndpointAutoConfiguration` | 72 | `MongoHealthContributorAutoConfiguration` |
| 17 | `ConnectionFactoryHealthContributorAutoConfiguration` | 73 | `MongoMetricsAutoConfiguration` |
| 18 | `ConnectionPoolMetricsAutoConfiguration` | 74 | `MongoReactiveHealthContributorAutoConfiguration` |
| 19 | `CouchbaseHealthContributorAutoConfiguration` | 75 | `Neo4jHealthContributorAutoConfiguration` |
| 20 | `CouchbaseReactiveHealthContributorAutoConfiguration` | 76 | `NewRelicMetricsExportAutoConfiguration` |
| 21 | `DataSourceHealthContributorAutoConfiguration` | 77 | `ObservationAutoConfiguration` |
| 22 | `DataSourcePoolMetricsAutoConfiguration` | 78 | `OpenTelemetryAutoConfiguration` |
| 23 | `DatadogMetricsExportAutoConfiguration` | 79 | `OtlpMetricsExportAutoConfiguration` |
| 24 | `DiskSpaceHealthContributorAutoConfiguration` | 80 | `PrometheusExemplarsAutoConfiguration` |
| 25 | `DynatraceMetricsExportAutoConfiguration` | 81 | `PrometheusMetricsExportAutoConfiguration` |
| 26 | `ElasticMetricsExportAutoConfiguration` | 82 | `QuartzEndpointAutoConfiguration` |
| 27 | `ElasticsearchReactiveHealthContributorAutoConfiguration` | 83 | `RabbitHealthContributorAutoConfiguration` |
| 28 | `ElasticsearchRestHealthContributorAutoConfiguration` | 84 | `RabbitMetricsAutoConfiguration` |
| 29 | `EndpointAutoConfiguration` | 85 | `ReactiveCloudFoundryActuatorAutoConfiguration` |
| 30 | `EnvironmentEndpointAutoConfiguration` | 86 | `ReactiveManagementContextAutoConfiguration` |
| 31 | `FlywayEndpointAutoConfiguration` | 87 | `ReactiveManagementWebSecurityAutoConfiguration` |
| 32 | `GangliaMetricsExportAutoConfiguration` | 88 | `RedisHealthContributorAutoConfiguration` |
| 33 | `GraphQlObservationAutoConfiguration` | 89 | `RedisReactiveHealthContributorAutoConfiguration` |
| 34 | `GraphiteMetricsExportAutoConfiguration` | 90 | `RepositoryMetricsAutoConfiguration` |
| 35 | `HazelcastHealthContributorAutoConfiguration` | 91 | `ScheduledTasksEndpointAutoConfiguration` |
| 36 | `HealthContributorAutoConfiguration` | 92 | `ServletManagementContextAutoConfiguration` |
| 37 | `HealthEndpointAutoConfiguration` | 93 | `SessionsEndpointAutoConfiguration` |
| 38 | `HeapDumpWebEndpointAutoConfiguration` | 94 | `ShutdownEndpointAutoConfiguration` |
| 39 | `HibernateMetricsAutoConfiguration` | 95 | `SignalFxMetricsExportAutoConfiguration` |
| 40 | `HttpClientObservationsAutoConfiguration` | 96 | `SimpleMetricsExportAutoConfiguration` |
| 41 | `HttpExchangesAutoConfiguration` | 97 | `StackdriverMetricsExportAutoConfiguration` |
| 42 | `HttpExchangesEndpointAutoConfiguration` | 98 | `StartupEndpointAutoConfiguration` |
| 43 | `HumioMetricsExportAutoConfiguration` | 99 | `StartupTimeMetricsListenerAutoConfiguration` |
| 44 | `InfluxDbHealthContributorAutoConfiguration` | 100 | `StatsdMetricsExportAutoConfiguration` |
| 45 | `InfluxMetricsExportAutoConfiguration` | 101 | `SystemMetricsAutoConfiguration` |
| 46 | `InfoContributorAutoConfiguration` | 102 | `TaskExecutorMetricsAutoConfiguration` |
| 47 | `InfoEndpointAutoConfiguration` | 103 | `ThreadDumpEndpointAutoConfiguration` |
| 48 | `IntegrationGraphEndpointAutoConfiguration` | 104 | `TomcatMetricsAutoConfiguration` |
| 49 | `JacksonEndpointAutoConfiguration` | 105 | `WavefrontAutoConfiguration` |
| 50 | `JerseyServerMetricsAutoConfiguration` | 106 | `WavefrontMetricsExportAutoConfiguration` |
| 51 | `JettyMetricsAutoConfiguration` | 107 | `WavefrontTracingAutoConfiguration` |
| 52 | `JmsHealthContributorAutoConfiguration` | 108 | `WebEndpointAutoConfiguration` |
| 53 | `JmxEndpointAutoConfiguration` | 109 | `WebFluxObservationAutoConfiguration` |
| 54 | `JmxMetricsExportAutoConfiguration` | 110 | `WebMvcObservationAutoConfiguration` |
| 55 | `JvmMetricsAutoConfiguration` | 111 | `ZipkinAutoConfiguration` |
| 56 | `KafkaMetricsAutoConfiguration` | | |

> [!tip] 端点名 ↔ 自动配置类的对应
> 绝大多数内置端点都遵循 `XxxEndpointAutoConfiguration` 命名，因此从**Actuator 端点 id** 反推类名非常容易：
> `beans` → `BeansEndpointAutoConfiguration`、`health` → `HealthEndpointAutoConfiguration`、`metrics` → `MetricsEndpointAutoConfiguration`。
> 想关闭某个端点，除了 `management.endpoint.<id>.enabled=false`，也可以直接 `exclude` 它的自动配置类。

## 附录 D：Test Auto-configuration Annotations（p822）

> [!abstract] 测试切片（Test Slice）的本质
> `@…Test` 注解 = **一组预先挑选好的自动配置类 + 关闭组件扫描**。它只加载应用的"一片"，所以比 `@SpringBootTest` 快得多。
> 这张表（PDF p823–830，印页 802–809）回答的是最关键的问题：**某个切片到底给我装了什么**。

### D.1 Test Slices（p823）

> [!note] 缩写约定
> 下表 `…` = `org.springframework.boot.autoconfigure`，`…test` = `org.springframework.boot.test.autoconfigure`。

| 测试切片 | 默认导入的自动配置 |
|---|---|
| `@DataCassandraTest` | `…cache.Cache`、`…cassandra.Cassandra`、`…data.cassandra.CassandraData`、`…data.cassandra.CassandraReactiveData`、`…data.cassandra.CassandraReactiveRepositories`、`…data.cassandra.CassandraRepositories` |
| `@DataCouchbaseTest` | `…cache.Cache`、`…couchbase.Couchbase`、`…data.couchbase.CouchbaseData`、`…data.couchbase.CouchbaseReactiveData`、`…data.couchbase.CouchbaseReactiveRepositories`、`…data.couchbase.CouchbaseRepositories` |
| `@DataElasticsearchTest` | `…cache.Cache`、`…data.elasticsearch.ElasticsearchData`、`…data.elasticsearch.ElasticsearchRepositories`、`…data.elasticsearch.ReactiveElasticsearchRepositories`、`…elasticsearch.ElasticsearchClient`、`…elasticsearch.ElasticsearchRestClient`、`…elasticsearch.ReactiveElasticsearchClient`、`…jackson.Jackson`、`…jsonb.Jsonb` |
| `@DataJdbcTest` | `…cache.Cache`、`…data.jdbc.JdbcRepositories`、`…flyway.Flyway`、`…jdbc.DataSource`、`…jdbc.DataSourceTransactionManager`、`…jdbc.JdbcTemplate`、`…liquibase.Liquibase`、`…sql.init.SqlInitialization`、`…transaction.Transaction`、`…test.jdbc.TestDatabase` |
| `@DataJpaTest` | 上面 `@DataJdbcTest` 的全部，再加 `…data.jpa.JpaRepositories`、`…orm.jpa.HibernateJpa`、`…test.orm.jpa.TestEntityManager` |
| `@DataLdapTest` | `…cache.Cache`、`…data.ldap.LdapRepositories`、`…ldap.Ldap`、`…ldap.embedded.EmbeddedLdap` |
| `@DataMongoTest` | `…cache.Cache`、`…data.mongo.MongoData`、`…data.mongo.MongoReactiveData`、`…data.mongo.MongoReactiveRepositories`、`…data.mongo.MongoRepositories`、`…mongo.Mongo`、`…mongo.MongoReactive`、`…transaction.Transaction` |
| `@DataNeo4jTest` | `…cache.Cache`、`…data.neo4j.Neo4jData`、`…data.neo4j.Neo4jReactiveData`、`…data.neo4j.Neo4jReactiveRepositories`、`…data.neo4j.Neo4jRepositories`、`…neo4j.Neo4j`、`…transaction.Transaction` |
| `@DataR2dbcTest` | `…data.r2dbc.R2dbcData`、`…data.r2dbc.R2dbcRepositories`、`…flyway.Flyway`、`…liquibase.Liquibase`、`…r2dbc.R2dbc`、`…r2dbc.R2dbcTransactionManager`、`…sql.init.SqlInitialization`、`…transaction.Transaction` |
| `@DataRedisTest` | `…cache.Cache`、`…data.redis.Redis`、`…data.redis.RedisReactive`、`…data.redis.RedisRepositories` |
| `@GraphQlTest` | `…cache.Cache`、`…graphql.GraphQl`、`…gson.Gson`、`…http.codec.Codecs`、`…jackson.Jackson`、`…jsonb.Jsonb`、`…validation.Validation`、`…test.graphql.tester.GraphQlTester` |
| `@JdbcTest` | 与 `@DataJdbcTest` 相同但**不含** `…data.jdbc.JdbcRepositories`（只测 JDBC，不测 Spring Data Repository） |
| `@JooqTest` | `…cache.Cache`、`…flyway.Flyway`、`…jdbc.DataSource`、`…jdbc.DataSourceTransactionManager`、`…jooq.Jooq`、`…liquibase.Liquibase`、`…sql.init.SqlInitialization`、`…transaction.Transaction` |
| `@JsonTest` | `…cache.Cache`、`…gson.Gson`、`…jackson.Jackson`、`…jsonb.Jsonb`、`…test.json.JsonTesters` |
| `@RestClientTest` | `…cache.Cache`、`…gson.Gson`、`…http.HttpMessageConverters`、`…http.codec.Codecs`、`…jackson.Jackson`、`…jsonb.Jsonb`、`…web.client.RestTemplate`、`…web.reactive.function.client.WebClient`、`…test.web.client.MockRestServiceServer`、`…test.web.client.WebClientRestTemplate` |
| `@WebFluxTest` | `…cache.Cache`、`…context.MessageSource`、`…freemarker.FreeMarker`、`…gson.Gson`、`…http.codec.Codecs`、`…jackson.Jackson`、`…jsonb.Jsonb`、`…mustache.Mustache`、`…security.oauth2.client.reactive.ReactiveOAuth2Client`、`…security.oauth2.resource.reactive.ReactiveOAuth2ResourceServer`、`…security.reactive.ReactiveSecurity`、`…security.reactive.ReactiveUserDetailsService`、`…thymeleaf.Thymeleaf`、`…validation.Validation`、`…web.reactive.WebFlux`、`…web.reactive.error.ErrorWebFlux`、`…test.web.reactive.WebTestClient` |
| `@WebMvcTest` | `…cache.Cache`、`…context.MessageSource`、`…data.web.SpringDataWeb`、`…freemarker.FreeMarker`、`…groovy.template.GroovyTemplate`、`…gson.Gson`、`…hateoas.Hypermedia`、`…http.HttpMessageConverters`、`…jackson.Jackson`、`…jsonb.Jsonb`、`…mustache.Mustache`、`…security.oauth2.client.servlet.OAuth2Client`、`…security.oauth2.resource.servlet.OAuth2ResourceServer`、`…security.servlet.Security`、`…security.servlet.SecurityFilter`、`…security.servlet.UserDetailsService`、`…task.TaskExecution`、`…thymeleaf.Thymeleaf`、`…validation.Validation`、`…web.servlet.HttpEncoding`、`…web.servlet.WebMvc`、`…web.servlet.error.ErrorMvc`、`…test.web.reactive.WebTestClient`、`…test.web.servlet.MockMvc`、`…test.web.servlet.MockMvcSecurity`、`…test.web.servlet.MockMvcWebClient`、`…test.web.servlet.MockMvcWebDriver` |
| `@WebServiceClientTest` | `…cache.Cache`、`…webservices.client.WebServiceTemplate`、`…test.webservices.client.MockWebServiceServer`、`…test.webservices.client.WebServiceClientTemplate` |
| `@WebServiceServerTest` | `…webservices.WebServices`、`…test.webservices.server.MockWebServiceClient` |

> [!tip] 三条实战结论
> 1. **几乎所有切片都带 `CacheAutoConfiguration`** —— 所以切片测试里缓存也是生效的，容易带来"测试之间互相污染"的坑。
> 2. **SQL 类切片几乎都带 Flyway + Liquibase + SqlInitialization** —— 意味着切片测试默认会跑数据库迁移脚本，需要真实库或内嵌库。
> 3. **`@WebMvcTest` 是导入最多的一个**（31 项），但依然**不扫描** `@Controller` 之外的 `@Component`/`@Service`，所以业务 Bean 需要 `@MockBean` / `@Import` 补齐。

> [!warning] 原文观察
> `@WebMvcTest` 的表项里同时出现了 `…test.web.reactive.WebTestClient`（响应式测试客户端）—— 即**即使是 Servlet 栈的切片也给你准备好了 WebTestClient**，这是 3.0 的一个细节。

## 附录 E：The Executable Jar Format（p831）

> [!abstract] 为什么有这个附录
> `spring-boot-loader` 模块让 Spring Boot 支持可执行 jar / war。用官方 Maven/Gradle 插件时 fat jar 会自动生成，通常不必关心细节；但**用别的构建系统**、或想理解底层机制时，这一节就是说明书。

### E.1 Nested JARs（p831）

**问题**：Java 没有加载"jar 里的 jar"（嵌套 jar）的标准方式。

**常见解法与其代价**：shaded jar（uber jar）把所有类的内容打进一个大包 —— 代价是**看不出应用里到底有哪些库**，且多个 jar 里同名文件（内容不同）会冲突。

**Spring Boot 的解法**：**直接真正嵌套 jar**（nested jars），不做合并。

#### E.1.1 The Executable Jar File Structure（p831）

```
example.jar
 |
 +-META-INF
 |  +-MANIFEST.MF
 +-org
 |  +-springframework
 |     +-boot
 |        +-loader
 |           +-<spring boot loader classes>
 +-BOOT-INF
    +-classes
    |  +-mycompany
    |     +-project
    |        +-YourClasses.class
    +-lib
       +-dependency1.jar
       +-dependency2.jar
```

- 应用类放 **`BOOT-INF/classes`**；依赖放 **`BOOT-INF/lib`**。

#### E.1.2 The Executable War File Structure（p832）

```
example.war
 |
 +-META-INF
 |  +-MANIFEST.MF
 +-org
 |  +-springframework
 |     +-boot
 |        +-loader
 |           +-<spring boot loader classes>
 +-WEB-INF
    +-classes
    |  +-com
    |     +-mycompany
    |        +-project
    |           +-YourClasses.class
    +-lib
    |  +-dependency1.jar
    |  +-dependency2.jar
    +-lib-provided
       +-servlet-api.jar
       +-dependency3.jar
```

- 依赖放 `WEB-INF/lib`；**内嵌运行时需要、但部署到传统容器时不需要**的依赖放 `WEB-INF/lib-provided`。

#### E.1.3 Index Files（p833）

`BOOT-INF/` 下可以放两个索引文件：

| 文件 | 适用 | 作用 |
|---|---|---|
| `BOOT-INF/classpath.idx` | jar 与 war 均可 | 给出 jar **加入 classpath 的顺序** |
| `BOOT-INF/layers.idx` | **仅 jar** | 把 jar 拆成逻辑层，供 Docker/OCI 镜像构建使用 |

> [!warning] 语法陷阱
> 索引文件采用 **YAML 兼容语法**（方便第三方工具解析），但 **Spring Boot 内部并不按 YAML 解析** —— 必须严格按下列格式书写，否则不生效。

##### E.1.3.1 Classpath Index（p833）

每行以 `- `（dash + 空格）开头，名字用双引号包裹：

```
- "BOOT-INF/lib/dependency2.jar"
- "BOOT-INF/lib/dependency1.jar"
```

##### E.1.3.2 Layer Index（p833）

层名：`- "层名":`（引号 + 冒号后缀）；层内容：`  - "路径"`（两空格 + dash + 空格）。目录名以 `/` 结尾，文件名不以 `/` 结尾；使用目录名表示该目录下所有文件都在这一层。层按**写入顺序**加入镜像：

```
- "dependencies":
  - "BOOT-INF/lib/dependency1.jar"
  - "BOOT-INF/lib/dependency2.jar"
- "application":
  - "BOOT-INF/classes/"
  - "META-INF/"
```

### E.2 Spring Boot's "JarFile" Class（p834）

核心类是 `org.springframework.boot.loader.jar.JarFile`。首次加载时，它会把每个 `JarEntry` 的位置映射成**外层 jar 的物理文件偏移**：

```
myapp.jar
+-------------------+-------------------------+
| /BOOT-INF/classes | /BOOT-INF/lib/mylib.jar |
|+-----------------+||+-----------+----------+|
||     A.class      |||  B.class  |  C.class ||
|+-----------------+||+-----------+----------+|
+-------------------+-------------------------+
 ^                    ^           ^
 0063                 3452        3980
```

- `A.class` 在外层 jar 的位置 `0063`；嵌套 jar 里的 `B.class` 在外层 jar 的 `3452`；`C.class` 在 `3980`。
- 有了偏移量，就可以 **seek 到外层 jar 的对应位置**直接加载指定嵌套条目：**既不需要解包，也不需要把全部条目读进内存**。

#### E.2.1 Compatibility With the Standard Java "JarFile"（p834）

Spring Boot Loader 力求与既有代码 / 库保持兼容：`org.springframework.boot.loader.jar.JarFile` **继承自** `java.util.jar.JarFile`，可作为 drop-in 替换。

- `getURL()` 返回的 URL 会打开一个**兼容 `java.net.JarURLConnection`** 的连接 → 可直接配合标准 `URLClassLoader` 使用。
- 因此依赖标准 `JarFile` API 的第三方库（扫描 jar、读 `MANIFEST.MF`）通常**无需改造**就能读 Spring Boot 的 fat jar。

> [!warning] "力求兼容" ≠ 完全等价
> 嵌套 jar（`BOOT-INF/lib/*.jar`）里的条目**不是**标准 `java.util.jar.JarFile` 能直接枚举的；只有走 Spring Boot 自己的 `JarFile` 才能按偏移定位。自己的代码若要用 `java -jar` 之外的方式读取 fat jar，务必使用 `org.springframework.boot.loader.jar.JarFile`。

### E.3 Launching Executable Jars（p834）

`org.springframework.boot.loader.Launcher` 是启动引导类：**它才是 jar 里真正的 `Main-Class`**，负责建立 `URLClassLoader` 并最终调用你的 `main()`。

三个子类：

| Launcher | 查找的嵌套路径 |
|---|---|
| `JarLauncher` | 固定 `BOOT-INF/lib/` |
| `WarLauncher` | 固定 `WEB-INF/lib/` 与 `WEB-INF/lib-provided/` |
| `PropertiesLauncher` | 默认 `BOOT-INF/lib/`，可用 `LOADER_PATH` 环境变量或 `loader.properties` 中的 `loader.path` 追加位置（逗号分隔的目录 / 归档 / 归档内目录） |

#### E.3.1 Launcher Manifest（p835）
`Main-Class` 放 Launcher，`Start-Class` 放你真正的启动类。

```
Main-Class: org.springframework.boot.loader.JarLauncher
Start-Class: com.mycompany.project.MyApplication
```

war 则把 `Main-Class` 换成 `org.springframework.boot.loader.WarLauncher`。

> [!note]
> **不需要在 manifest 里写 `Class-Path`**，classpath 由嵌套 jar 推导出来。

### E.4 PropertiesLauncher Features（p835）

`PropertiesLauncher` 支持用外部属性（System property / 环境变量 / manifest 条目 / `loader.properties`）配置：

| Key | 用途 |
|---|---|
| `loader.path` | 逗号分隔的 classpath，如 `lib,${HOME}/app/lib`。**靠前的条目优先**，行为同 `javac -classpath` |
| `loader.home` | 解析 `loader.path` 中相对路径的基准（如 `loader.path=lib` → `${loader.home}/lib`）；也用于定位 `loader.properties`，默认 `${user.dir}` |
| `loader.args` | `main` 方法的默认参数（空格分隔） |
| `loader.main` | 要启动的主类名（如 `com.app.Application`） |
| `loader.config.name` | 属性文件名（如 `launcher`），默认 `loader` |
| `loader.config.location` | 属性文件路径（如 `classpath:loader.properties`），默认 `loader.properties` |
| `loader.system` | 是否把全部属性加入 System properties，默认 `false` |

#### 作为环境变量 / manifest 条目时的名字（p836）

| Key | Manifest entry | Environment variable |
|---|---|---|
| `loader.path` | `Loader-Path` | `LOADER_PATH` |
| `loader.home` | `Loader-Home` | `LOADER_HOME` |
| `loader.args` | `Loader-Args` | `LOADER_ARGS` |
| `loader.main` | `Start-Class` | `LOADER_MAIN` |
| `loader.config.location` | `Loader-Config-Location` | `LOADER_CONFIG_LOCATION` |
| `loader.system` | `Loader-System` | `LOADER_SYSTEM` |

> [!tip] 构建插件的自动搬运
> 构建 fat jar 时插件会**自动把 `Main-Class` 搬到 `Start-Class`**。所以你只需用 `Main-Class` 指定要启动的类，**不要**再写 `Start-Class`。

**`PropertiesLauncher` 的查找与解析规则（p835–837）**：
1. `loader.properties` 依次在 `loader.home` → classpath 根 → `classpath:/BOOT-INF/classes` 中查找，**第一个存在的位置生效**。
2. 只有在**未指定** `loader.config.location` 时，`loader.home` 才是额外属性文件的位置。
3. `loader.path` 可以是：目录（**递归**扫描 jar/zip）、归档路径、归档内目录（如 `dependencies.jar!/lib`）、通配符（沿用 JVM 默认行为）。归档路径可相对于 `loader.home`，或用 `jar:file:` 前缀指向文件系统任意位置。
4. `loader.path` 为空时默认 `BOOT-INF/lib` —— 所以**不做任何配置时 `PropertiesLauncher` 行为等同 `JarLauncher`**。
5. `loader.path` **不能**用来指定 `loader.properties` 的位置（后者用 JVM classpath 搜索）。
6. 所有值在使用前都会做**占位符替换**（来源：System 变量、环境变量、属性文件自身）。
7. 属性搜索顺序：环境变量 → 系统属性 → `loader.properties` → 解包后的 manifest → 归档内 manifest。

### E.5 Executable Jar Restrictions（p837）

> [!warning] 两条硬限制
> 1. **Zip 条目压缩方式**：嵌套 jar 对应的 `ZipEntry` **必须用 `ZipEntry.STORED` 方法保存**，这样才能直接 seek 到嵌套 jar 内部内容。嵌套 jar 文件**自身的内容**仍可压缩，外层 jar 的其它条目也可压缩。
> 2. **System ClassLoader**：启动后的应用加载类时应使用 `Thread.getContextClassLoader()`（绝大多数库和框架默认如此）。用 `ClassLoader.getSystemClassLoader()` 加载嵌套 jar 里的类会**失败**。特别注意：**`java.util.Logging` 总是使用 system classloader**，因此若踩到这个坑应考虑换日志实现。

### E.6 Alternative Single Jar Solutions（p837）

如果上述限制使你无法使用 Spring Boot Loader，可考虑：

- Maven Shade Plugin
- JarClassLoader
- OneJar
- Gradle Shadow Plugin

## 附录 F：Dependency Versions（p837）

> [!abstract] 这一节是"版本真相"
> Spring Boot 的**依赖管理**（Maven dependency management / Gradle plugin / CLI）维护了一整张版本表。你声明依赖时**不写版本**，用的就是这里的版本。

### F.1 Managed Dependency Coordinates（p837）

> [!info] 规模
> F.1 是 `Group ID | Artifact ID | Version` 三列表，占 PDF p837–871（印页 816–850），共 **1194 条**受管依赖坐标。下表是**高频依赖的实际版本快照**（Spring Boot **3.0.1**）。

| Group | Artifact | 版本 |
|---|---|---|
| `org.springframework` | `spring-core` / `spring-context` / `spring-beans` / `spring-web` / `spring-webmvc` / `spring-webflux` / `spring-jdbc` / `spring-orm` / `spring-tx` / `spring-test` | **6.0.3** |
| `org.springframework.boot` | `spring-boot` / `spring-boot-starter` / `spring-boot-starter-web` / `spring-boot-devtools` / `spring-boot-loader` / `spring-boot-jarmode-layertools` | **3.0.1** |
| `org.springframework.security` | `spring-security-core` | **6.0.1** |
| `org.springframework.batch` | `spring-batch-core` | **5.0.0** |
| `org.springframework.amqp` | `spring-amqp` / `spring-rabbit` | **3.0.0** |
| `org.springframework.kafka` | `spring-kafka` | **3.0.1** |
| `org.springframework.ws` | `spring-ws-core` | **4.0.0** |
| `org.springframework.hateoas` | `spring-hateoas` | **2.0.0** |
| `org.springframework.graphql` | `spring-graphql` | **1.1.1** |
| `org.hibernate.orm` | `hibernate-core` | **6.1.6.Final** |
| `org.hibernate.validator` | `hibernate-validator` | **8.0.0.Final** |
| `jakarta.servlet` | `jakarta.servlet-api` | **6.0.0** |
| `jakarta.persistence` | `jakarta.persistence-api` | **3.1.0** |
| `jakarta.validation` | `jakarta.validation-api` | **3.0.2** |
| `jakarta.annotation` | `jakarta.annotation-api` | **2.1.1** |
| `org.apache.tomcat.embed` | `tomcat-embed-core` / `tomcat-embed-el` / `tomcat-annotations-api` | **10.1.4** |
| `org.eclipse.jetty` | `jetty-server` | **11.0.13** |
| `org.eclipse.jetty` | `jetty-reactive-httpclient` | **3.0.7** |
| `io.undertow` | `undertow-core` | **2.3.2.Final** |
| `io.netty` | `netty-codec-http` / `netty-codec-http2` | **4.1.86.Final** |
| `io.projectreactor` | `reactor-core` | **3.5.1** |
| `io.projectreactor.netty` | `reactor-netty-http` | **1.1.1** |
| `com.fasterxml.jackson.core` | `jackson-databind` | **2.14.1** |
| `org.yaml` | `snakeyaml` | **1.33** |
| `ch.qos.logback` | `logback-classic` | **1.4.5** |
| `org.apache.logging.log4j` | `log4j-api` / `log4j-to-slf4j` | **2.19.0** |
| `org.slf4j` | `slf4j-api` | **2.0.6** |
| `com.zaxxer` | `HikariCP` | **5.0.1** |
| `org.apache.commons` | `commons-dbcp2` | **2.9.0** |
| `org.postgresql` | `postgresql` | **42.5.1** |
| `com.h2database` | `h2` | **2.1.214** |
| `org.hsqldb` | `hsqldb` | **2.7.1** |
| `org.apache.derby` | `derby` | **10.16.1.1** |
| `org.mariadb.jdbc` | `mariadb-java-client` | **3.0.9** |
| `com.microsoft.sqlserver` | `mssql-jdbc` | **11.2.2.jre17** |
| `mysql` | `mysql-connector-java` | **8.0.31** |
| `org.xerial` | `sqlite-jdbc` | **3.39.4.1** |
| `org.flywaydb` | `flyway-core` | **9.5.1** |
| `org.liquibase` | `liquibase-core` | **4.17.2** |
| `org.jooq` | `jooq` | **3.17.6** |
| `org.mongodb` | `mongodb-driver-sync` / `mongodb-driver-reactivestreams` | **4.8.1** |
| `io.lettuce` | `lettuce-core` | **6.2.2.RELEASE** |
| `redis.clients` | `jedis` | **4.3.1** |
| `com.datastax.oss` | `java-driver-core` | **4.15.0** |
| `co.elastic.clients` | `elasticsearch-java` | **8.5.3** |
| `org.influxdb` | `influxdb-java` | **2.23** |
| `com.rabbitmq` | `amqp-client` | **5.16.0** |
| `org.apache.kafka` | `kafka-clients` / `kafka-streams` | **3.3.1** |
| `io.micrometer` | `micrometer-core` / `micrometer-observation` / `micrometer-registry-prometheus` | **1.10.2** |
| `io.micrometer` | `micrometer-tracing` | **1.0.0** |
| `io.zipkin.brave` | `brave` | **5.14.1** |
| `org.thymeleaf` | `thymeleaf` / `thymeleaf-spring6` | **3.1.1.RELEASE** |
| `org.freemarker` | `freemarker` | **2.3.31** |
| `com.github.ben-manes.caffeine` | `caffeine` | **3.1.2** |
| `org.ehcache` | `ehcache` | **3.10.8** |
| `com.hazelcast` | `hazelcast` | **5.1.5** |
| `org.quartz-scheduler` | `quartz` | **2.3.2** |
| `com.graphql-java` | `graphql-java` | **19.2** |
| `org.junit.jupiter` | `junit-jupiter` | **5.9.1** |
| `junit` | `junit` | **4.13.2** |
| `org.mockito` | `mockito-core` | **4.8.1** |
| `org.assertj` | `assertj-core` | **3.23.1** |
| `org.hamcrest` | `hamcrest` | **2.2** |
| `org.awaitility` | `awaitility` | **4.2.0** |
| `net.bytebuddy` | `byte-buddy` | **1.12.20** |
| `org.jetbrains.kotlin` | `kotlin-stdlib` | **1.7.22** |
| `io.rest-assured` | `spring-web-test-client` | **5.2.1** |

> [!note] 版本对齐的意义
> 这张表解释了"为什么 Spring Boot 3.0.1 里 Hibernate 是 6.1.6、Jakarta Servlet 是 6.0.0、Tomcat 是 10.1.4" —— 它们是**经过组合测试的兼容集合**。擅自单独升级其中一个，就等于跳出这张兼容性矩阵。

#### F.1 完整受管坐标清单（1196 条，按原文字母序，p837–871）

> [!abstract] 为什么保留全量表
> 上面那张"高频快照"是**要背的版本**，这张是全量，**用来查**。
> 典型用法：① 引入依赖时不写版本 —— 先来这里确认 Boot 3.0.1 管的是哪个版本；② 排查 `NoSuchMethodError` / 二进制不兼容 —— 对照这里看是不是被别的 BOM 顶掉了；③ 写 `dependencyManagement` 覆盖时确认原始版本。
> 排列顺序与原文一致（按 **Group ID 字母序**，同组内按 Artifact ID），共 **190 个 Group、1196 条坐标**。

| # | Group ID / Artifact ID | Version | # | Group ID / Artifact ID | Version |
|---|---|---|---|---|---|
| 1 | `ch.qos.logback` : `logback-classic` | 1.4.5 | 599 | `org.eclipse.jetty` : `jetty-alpn-java-client` | 11.0.13 |
| 2 | `ch.qos.logback` : `logback-core` | 1.4.5 | 600 | `org.eclipse.jetty` : `jetty-alpn-java-server` | 11.0.13 |
| 3 | `co.elastic.clients` : `elasticsearch-java` | 8.5.3 | 601 | `org.eclipse.jetty` : `jetty-alpn-server` | 11.0.13 |
| 4 | `com.couchbase.client` : `java-client` | 3.4.1 | 602 | `org.eclipse.jetty` : `jetty-annotations` | 11.0.13 |
| 5 | `com.datastax.oss` : `java-driver-core` | 4.15.0 | 603 | `org.eclipse.jetty` : `jetty-ant` | 11.0.13 |
| 6 | `com.datastax.oss` : `java-driver-core-shaded` | 4.15.0 | 604 | `org.eclipse.jetty` : `jetty-cdi` | 11.0.13 |
| 7 | `com.datastax.oss` : `java-driver-mapper-processor` | 4.15.0 | 605 | `org.eclipse.jetty` : `jetty-client` | 11.0.13 |
| 8 | `com.datastax.oss` : `java-driver-mapper-runtime` | 4.15.0 | 606 | `org.eclipse.jetty` : `jetty-deploy` | 11.0.13 |
| 9 | `com.datastax.oss` : `java-driver-metrics-micrometer` | 4.15.0 | 607 | `org.eclipse.jetty` : `jetty-hazelcast` | 11.0.13 |
| 10 | `com.datastax.oss` : `java-driver-metrics-microprofile` | 4.15.0 | 608 | `org.eclipse.jetty` : `jetty-home` | 11.0.13 |
| 11 | `com.datastax.oss` : `java-driver-query-builder` | 4.15.0 | 609 | `org.eclipse.jetty` : `jetty-http` | 11.0.13 |
| 12 | `com.datastax.oss` : `java-driver-shaded-guava` | 25.1-jre-graal-sub-1 | 610 | `org.eclipse.jetty` : `jetty-http-spi` | 11.0.13 |
| 13 | `com.datastax.oss` : `java-driver-test-infra` | 4.15.0 | 611 | `org.eclipse.jetty` : `jetty-io` | 11.0.13 |
| 14 | `com.datastax.oss` : `native-protocol` | 1.5.1 | 612 | `org.eclipse.jetty` : `jetty-jaas` | 11.0.13 |
| 15 | `com.fasterxml` : `classmate` | 1.5.1 | 613 | `org.eclipse.jetty` : `jetty-jaspi` | 11.0.13 |
| 16 | `com.fasterxml.jackson.core` : `jackson-annotations` | 2.14.1 | 614 | `org.eclipse.jetty` : `jetty-jmx` | 11.0.13 |
| 17 | `com.fasterxml.jackson.core` : `jackson-core` | 2.14.1 | 615 | `org.eclipse.jetty` : `jetty-jndi` | 11.0.13 |
| 18 | `com.fasterxml.jackson.core` : `jackson-databind` | 2.14.1 | 616 | `org.eclipse.jetty` : `jetty-keystore` | 11.0.13 |
| 19 | `com.fasterxml.jackson.dataform` : `atjackson-dataformat-avro` | 2.14.1 | 617 | `org.eclipse.jetty` : `jetty-nosql` | 11.0.13 |
| 20 | `com.fasterxml.jackson.dataform` : `atjackson-dataformat-cbor` | 2.14.1 | 618 | `org.eclipse.jetty` : `jetty-openid` | 11.0.13 |
| 21 | `com.fasterxml.jackson.dataform` : `atjackson-dataformat-csv` | 2.14.1 | 619 | `org.eclipse.jetty` : `jetty-plus` | 11.0.13 |
| 22 | `com.fasterxml.jackson.dataform` : `atjackson-dataformat-ion` | 2.14.1 | 620 | `org.eclipse.jetty` : `jetty-proxy` | 11.0.13 |
| 23 | `com.fasterxml.jackson.dataform` : `atjackson-dataformat-properties` | 2.14.1 | 621 | `org.eclipse.jetty` : `jetty-quickstart` | 11.0.13 |
| 24 | `com.fasterxml.jackson.dataform` : `atjackson-dataformat-protobuf` | 2.14.1 | 622 | `org.eclipse.jetty` : `jetty-reactive-httpclient` | 3.0.7 |
| 25 | `com.fasterxml.jackson.dataform` : `atjackson-dataformat-smile` | 2.14.1 | 623 | `org.eclipse.jetty` : `jetty-rewrite` | 11.0.13 |
| 26 | `com.fasterxml.jackson.dataform` : `atjackson-dataformat-toml` | 2.14.1 | 624 | `org.eclipse.jetty` : `jetty-security` | 11.0.13 |
| 27 | `com.fasterxml.jackson.dataform` : `atjackson-dataformat-xml` | 2.14.1 | 625 | `org.eclipse.jetty` : `jetty-server` | 11.0.13 |
| 28 | `com.fasterxml.jackson.dataform` : `atjackson-dataformat-yaml` | 2.14.1 | 626 | `org.eclipse.jetty` : `jetty-servlet` | 11.0.13 |
| 29 | `com.fasterxml.jackson.datatype` : `jackson-datatype-eclipse-collections` | 2.14.1 | 627 | `org.eclipse.jetty` : `jetty-servlets` | 11.0.13 |
| 30 | `com.fasterxml.jackson.datatype` : `jackson-datatype-guava` | 2.14.1 | 628 | `org.eclipse.jetty` : `jetty-slf4j-impl` | 11.0.13 |
| 31 | `com.fasterxml.jackson.datatype` : `jackson-datatype-hibernate4` | 2.14.1 | 629 | `org.eclipse.jetty` : `jetty-unixdomain-server` | 11.0.13 |
| 32 | `com.fasterxml.jackson.datatype` : `jackson-datatype-hibernate5` | 2.14.1 | 630 | `org.eclipse.jetty` : `jetty-unixsocket-client` | 11.0.13 |
| 33 | `com.fasterxml.jackson.datatype` : `jackson-datatype-hibernate5-jakarta` | 2.14.1 | 631 | `org.eclipse.jetty` : `jetty-unixsocket-common` | 11.0.13 |
| 34 | `com.fasterxml.jackson.datatype` : `jackson-datatype-hppc` | 2.14.1 | 632 | `org.eclipse.jetty` : `jetty-unixsocket-server` | 11.0.13 |
| 35 | `com.fasterxml.jackson.datatype` : `jackson-datatype-jakarta-jsonp` | 2.14.1 | 633 | `org.eclipse.jetty` : `jetty-util` | 11.0.13 |
| 36 | `com.fasterxml.jackson.datatype` : `jackson-datatype-jaxrs` | 2.14.1 | 634 | `org.eclipse.jetty` : `jetty-util-ajax` | 11.0.13 |
| 37 | `com.fasterxml.jackson.datatype` : `jackson-datatype-jdk8` | 2.14.1 | 635 | `org.eclipse.jetty` : `jetty-webapp` | 11.0.13 |
| 38 | `com.fasterxml.jackson.datatype` : `jackson-datatype-joda` | 2.14.1 | 636 | `org.eclipse.jetty` : `jetty-xml` | 11.0.13 |
| 39 | `com.fasterxml.jackson.datatype` : `jackson-datatype-joda-money` | 2.14.1 | 637 | `org.eclipse.jetty.fcgi` : `fcgi-client` | 11.0.13 |
| 40 | `com.fasterxml.jackson.datatype` : `jackson-datatype-json-org` | 2.14.1 | 638 | `org.eclipse.jetty.fcgi` : `fcgi-server` | 11.0.13 |
| 41 | `com.fasterxml.jackson.datatype` : `jackson-datatype-jsr310` | 2.14.1 | 639 | `org.eclipse.jetty.gcloud` : `jetty-gcloud-session-manager` | 11.0.13 |
| 42 | `com.fasterxml.jackson.datatype` : `jackson-datatype-jsr353` | 2.14.1 | 640 | `org.eclipse.jetty.http2` : `http2-client` | 11.0.13 |
| 43 | `com.fasterxml.jackson.datatype` : `jackson-datatype-pcollections` | 2.14.1 | 641 | `org.eclipse.jetty.http2` : `http2-common` | 11.0.13 |
| 44 | `com.fasterxml.jackson.jakarta.` : `rsjackson-jakarta-rs-base` | 2.14.1 | 642 | `org.eclipse.jetty.http2` : `http2-hpack` | 11.0.13 |
| 45 | `com.fasterxml.jackson.jakarta.` : `rsjackson-jakarta-rs-cbor-provider` | 2.14.1 | 643 | `org.eclipse.jetty.http2` : `http2-http-client-transport` | 11.0.13 |
| 46 | `com.fasterxml.jackson.jakarta.` : `rsjackson-jakarta-rs-json-provider` | 2.14.1 | 644 | `org.eclipse.jetty.http2` : `http2-server` | 11.0.13 |
| 47 | `com.fasterxml.jackson.jakarta.` : `rsjackson-jakarta-rs-smile-provider` | 2.14.1 | 645 | `org.eclipse.jetty.http3` : `http3-client` | 11.0.13 |
| 48 | `com.fasterxml.jackson.jakarta.` : `rsjackson-jakarta-rs-xml-provider` | 2.14.1 | 646 | `org.eclipse.jetty.http3` : `http3-common` | 11.0.13 |
| 49 | `com.fasterxml.jackson.jakarta.` : `rsjackson-jakarta-rs-yaml-provider` | 2.14.1 | 647 | `org.eclipse.jetty.http3` : `http3-http-client-transport` | 11.0.13 |
| 50 | `com.fasterxml.jackson.jaxrs` : `jackson-jaxrs-base` | 2.14.1 | 648 | `org.eclipse.jetty.http3` : `http3-qpack` | 11.0.13 |
| 51 | `com.fasterxml.jackson.jaxrs` : `jackson-jaxrs-cbor-provider` | 2.14.1 | 649 | `org.eclipse.jetty.http3` : `http3-server` | 11.0.13 |
| 52 | `com.fasterxml.jackson.jaxrs` : `jackson-jaxrs-json-provider` | 2.14.1 | 650 | `org.eclipse.jetty.memcached` : `jetty-memcached-sessions` | 11.0.13 |
| 53 | `com.fasterxml.jackson.jaxrs` : `jackson-jaxrs-smile-provider` | 2.14.1 | 651 | `org.eclipse.jetty.osgi` : `jetty-httpservice` | 11.0.13 |
| 54 | `com.fasterxml.jackson.jaxrs` : `jackson-jaxrs-xml-provider` | 2.14.1 | 652 | `org.eclipse.jetty.osgi` : `jetty-osgi-alpn` | 11.0.13 |
| 55 | `com.fasterxml.jackson.jaxrs` : `jackson-jaxrs-yaml-provider` | 2.14.1 | 653 | `org.eclipse.jetty.osgi` : `jetty-osgi-boot` | 11.0.13 |
| 56 | `com.fasterxml.jackson.jr` : `jackson-jr-all` | 2.14.1 | 654 | `org.eclipse.jetty.osgi` : `jetty-osgi-boot-jsp` | 11.0.13 |
| 57 | `com.fasterxml.jackson.jr` : `jackson-jr-annotation-support` | 2.14.1 | 655 | `org.eclipse.jetty.osgi` : `jetty-osgi-boot-warurl` | 11.0.13 |
| 58 | `com.fasterxml.jackson.jr` : `jackson-jr-objects` | 2.14.1 | 656 | `org.eclipse.jetty.quic` : `quic-client` | 11.0.13 |
| 59 | `com.fasterxml.jackson.jr` : `jackson-jr-retrofit2` | 2.14.1 | 657 | `org.eclipse.jetty.quic` : `quic-common` | 11.0.13 |
| 60 | `com.fasterxml.jackson.jr` : `jackson-jr-stree` | 2.14.1 | 658 | `org.eclipse.jetty.quic` : `quic-quiche-common` | 11.0.13 |
| 61 | `com.fasterxml.jackson.module` : `jackson-module-afterburner` | 2.14.1 | 659 | `org.eclipse.jetty.quic` : `quic-quiche-jna` | 11.0.13 |
| 62 | `com.fasterxml.jackson.module` : `jackson-module-blackbird` | 2.14.1 | 660 | `org.eclipse.jetty.quic` : `quic-server` | 11.0.13 |
| 63 | `com.fasterxml.jackson.module` : `jackson-module-guice` | 2.14.1 | 661 | `org.eclipse.jetty.websocket` : `websocket-core-client` | 11.0.13 |
| 64 | `com.fasterxml.jackson.module` : `jackson-module-jakarta-xmlbind-annotations` | 2.14.1 | 662 | `org.eclipse.jetty.websocket` : `websocket-core-common` | 11.0.13 |
| 65 | `com.fasterxml.jackson.module` : `jackson-module-jaxb-annotations` | 2.14.1 | 663 | `org.eclipse.jetty.websocket` : `websocket-core-server` | 11.0.13 |
| 66 | `com.fasterxml.jackson.module` : `jackson-module-jsonSchema` | 2.14.1 | 664 | `org.eclipse.jetty.websocket` : `websocket-jakarta-client` | 11.0.13 |
| 67 | `com.fasterxml.jackson.module` : `jackson-module-kotlin` | 2.14.1 | 665 | `org.eclipse.jetty.websocket` : `websocket-jakarta-common` | 11.0.13 |
| 68 | `com.fasterxml.jackson.module` : `jackson-module-mrbean` | 2.14.1 | 666 | `org.eclipse.jetty.websocket` : `websocket-jakarta-server` | 11.0.13 |
| 69 | `com.fasterxml.jackson.module` : `jackson-module-no-ctor-deser` | 2.14.1 | 667 | `org.eclipse.jetty.websocket` : `websocket-jetty-api` | 11.0.13 |
| 70 | `com.fasterxml.jackson.module` : `jackson-module-osgi` | 2.14.1 | 668 | `org.eclipse.jetty.websocket` : `websocket-jetty-client` | 11.0.13 |
| 71 | `com.fasterxml.jackson.module` : `jackson-module-parameter-names` | 2.14.1 | 669 | `org.eclipse.jetty.websocket` : `websocket-jetty-common` | 11.0.13 |
| 72 | `com.fasterxml.jackson.module` : `jackson-module-paranamer` | 2.14.1 | 670 | `org.eclipse.jetty.websocket` : `websocket-jetty-server` | 11.0.13 |
| 73 | `com.fasterxml.jackson.module` : `jackson-module-scala_2.11` | 2.14.1 | 671 | `org.eclipse.jetty.websocket` : `websocket-servlet` | 11.0.13 |
| 74 | `com.fasterxml.jackson.module` : `jackson-module-scala_2.12` | 2.14.1 | 672 | `org.ehcache` : `ehcache` | 3.10.8 |
| 75 | `com.fasterxml.jackson.module` : `jackson-module-scala_2.13` | 2.14.1 | 673 | `org.ehcache` : `ehcache-clustered` | 3.10.8 |
| 76 | `com.fasterxml.jackson.module` : `jackson-module-scala_3` | 2.14.1 | 674 | `org.ehcache` : `ehcache-transactions` | 3.10.8 |
| 77 | `com.github.ben-manes.caffeine` : `caffeine` | 3.1.2 | 675 | `org.elasticsearch.client` : `elasticsearch-rest-client` | 8.5.3 |
| 78 | `com.github.ben-manes.caffeine` : `guava` | 3.1.2 | 676 | `org.elasticsearch.client` : `elasticsearch-rest-client-sniffer` | 8.5.3 |
| 79 | `com.github.ben-manes.caffeine` : `jcache` | 3.1.2 | 677 | `org.firebirdsql.jdbc` : `jaybird` | 4.0.8.java11 |
| 80 | `com.github.ben-manes.caffeine` : `simulator` | 3.1.2 | 678 | `org.flywaydb` : `flyway-core` | 9.5.1 |
| 81 | `com.github.mxab.thymeleaf.extr` : `asthymeleaf-extras-data-attribute` | 2.0.1 | 679 | `org.flywaydb` : `flyway-firebird` | 9.5.1 |
| 82 | `com.google.code.gson` : `gson` | 2.9.1 | 680 | `org.flywaydb` : `flyway-mysql` | 9.5.1 |
| 83 | `com.graphql-java` : `graphql-java` | 19.2 | 681 | `org.flywaydb` : `flyway-sqlserver` | 9.5.1 |
| 84 | `com.h2database` : `h2` | 2.1.214 | 682 | `org.freemarker` : `freemarker` | 2.3.31 |
| 85 | `com.hazelcast` : `hazelcast` | 5.1.5 | 683 | `org.glassfish.jaxb` : `codemodel` | 4.0.1 |
| 86 | `com.hazelcast` : `hazelcast-spring` | 5.1.5 | 684 | `org.glassfish.jaxb` : `jaxb-core` | 4.0.1 |
| 87 | `com.ibm.db2` : `jcc` | 11.5.8.0 | 685 | `org.glassfish.jaxb` : `jaxb-jxc` | 4.0.1 |
| 88 | `com.jayway.jsonpath` : `json-path` | 2.7.0 | 686 | `org.glassfish.jaxb` : `jaxb-runtime` | 4.0.1 |
| 89 | `com.jayway.jsonpath` : `json-path-assert` | 2.7.0 | 687 | `org.glassfish.jaxb` : `jaxb-xjc` | 4.0.1 |
| 90 | `com.microsoft.sqlserver` : `mssql-jdbc` | 11.2.2.jre17 | 688 | `org.glassfish.jaxb` : `txw2` | 4.0.1 |
| 91 | `com.mysql` : `mysql-connector-j` | 8.0.31 | 689 | `org.glassfish.jaxb` : `xsom` | 4.0.1 |
| 92 | `com.oracle.database.ha` : `ons` | 21.7.0.0 | 690 | `org.glassfish.jersey.bundles` : `jaxrs-ri` | 3.1.0 |
| 93 | `com.oracle.database.ha` : `simplefan` | 21.7.0.0 | 691 | `org.glassfish.jersey.connector` : `sjersey-apache-connector` | 3.1.0 |
| 94 | `com.oracle.database.jdbc` : `ojdbc11` | 21.7.0.0 | 692 | `org.glassfish.jersey.connector` : `sjersey-apache5-connector` | 3.1.0 |
| 95 | `com.oracle.database.jdbc` : `ojdbc11-production` | 21.7.0.0 | 693 | `org.glassfish.jersey.connector` : `sjersey-grizzly-connector` | 3.1.0 |
| 96 | `com.oracle.database.jdbc` : `ojdbc8` | 21.7.0.0 | 694 | `org.glassfish.jersey.connector` : `sjersey-helidon-connector` | 3.1.0 |
| 97 | `com.oracle.database.jdbc` : `ojdbc8-production` | 21.7.0.0 | 695 | `org.glassfish.jersey.connector` : `sjersey-jdk-connector` | 3.1.0 |
| 98 | `com.oracle.database.jdbc` : `rsi` | 21.7.0.0 | 696 | `org.glassfish.jersey.connector` : `sjersey-jetty-connector` | 3.1.0 |
| 99 | `com.oracle.database.jdbc` : `ucp` | 21.7.0.0 | 697 | `org.glassfish.jersey.connector` : `sjersey-jnh-connector` | 3.1.0 |
| 100 | `com.oracle.database.jdbc` : `ucp11` | 21.7.0.0 | 698 | `org.glassfish.jersey.connector` : `sjersey-netty-connector` | 3.1.0 |
| 101 | `com.oracle.database.jdbc.debug` : `ojdbc11-debug` | 21.7.0.0 | 699 | `org.glassfish.jersey.container` : `sjersey-container-grizzly2-http` | 3.1.0 |
| 102 | `com.oracle.database.jdbc.debug` : `ojdbc11-observability-debug` | 21.7.0.0 | 700 | `org.glassfish.jersey.container` : `sjersey-container-grizzly2-servlet` | 3.1.0 |
| 103 | `com.oracle.database.jdbc.debug` : `ojdbc11_g` | 21.7.0.0 | 701 | `org.glassfish.jersey.container` : `sjersey-container-jdk-http` | 3.1.0 |
| 104 | `com.oracle.database.jdbc.debug` : `ojdbc11dms_g` | 21.7.0.0 | 702 | `org.glassfish.jersey.container` : `sjersey-container-jetty-http` | 3.1.0 |
| 105 | `com.oracle.database.jdbc.debug` : `ojdbc8-debug` | 21.7.0.0 | 703 | `org.glassfish.jersey.container` : `sjersey-container-jetty-servlet` | 3.1.0 |
| 106 | `com.oracle.database.jdbc.debug` : `ojdbc8-observability-debug` | 21.7.0.0 | 704 | `org.glassfish.jersey.container` : `sjersey-container-netty-http` | 3.1.0 |
| 107 | `com.oracle.database.jdbc.debug` : `ojdbc8_g` | 21.7.0.0 | 705 | `org.glassfish.jersey.container` : `sjersey-container-servlet` | 3.1.0 |
| 108 | `com.oracle.database.jdbc.debug` : `ojdbc8dms_g` | 21.7.0.0 | 706 | `org.glassfish.jersey.container` : `sjersey-container-servlet-core` | 3.1.0 |
| 109 | `com.oracle.database.nls` : `orai18n` | 21.7.0.0 | 707 | `org.glassfish.jersey.container` : `sjersey-container-simple-http` | 3.1.0 |
| 110 | `com.oracle.database.observabil` : `itydms` | 21.7.0.0 | 708 | `org.glassfish.jersey.container` : `s.glassfishjersey-gf-ejb` | 3.1.0 |
| 111 | `com.oracle.database.observabil` : `ityojdbc11-observability` | 21.7.0.0 | 709 | `org.glassfish.jersey.core` : `jersey-client` | 3.1.0 |
| 112 | `com.oracle.database.observabil` : `ityojdbc11dms` | 21.7.0.0 | 710 | `org.glassfish.jersey.core` : `jersey-common` | 3.1.0 |
| 113 | `com.oracle.database.observabil` : `ityojdbc8-observability` | 21.7.0.0 | 711 | `org.glassfish.jersey.core` : `jersey-server` | 3.1.0 |
| 114 | `com.oracle.database.observabil` : `ityojdbc8dms` | 21.7.0.0 | 712 | `org.glassfish.jersey.ext` : `jersey-bean-validation` | 3.1.0 |
| 115 | `com.oracle.database.r2dbc` : `oracle-r2dbc` | 1.0.0 | 713 | `org.glassfish.jersey.ext` : `jersey-declarative-linking` | 3.1.0 |
| 116 | `com.oracle.database.security` : `oraclepki` | 21.7.0.0 | 714 | `org.glassfish.jersey.ext` : `jersey-entity-filtering` | 3.1.0 |
| 117 | `com.oracle.database.security` : `osdt_cert` | 21.7.0.0 | 715 | `org.glassfish.jersey.ext` : `jersey-metainf-services` | 3.1.0 |
| 118 | `com.oracle.database.security` : `osdt_core` | 21.7.0.0 | 716 | `org.glassfish.jersey.ext` : `jersey-mvc` | 3.1.0 |
| 119 | `com.oracle.database.xml` : `xdb` | 21.7.0.0 | 717 | `org.glassfish.jersey.ext` : `jersey-mvc-bean-validation` | 3.1.0 |
| 120 | `com.oracle.database.xml` : `xmlparserv2` | 21.7.0.0 | 718 | `org.glassfish.jersey.ext` : `jersey-mvc-freemarker` | 3.1.0 |
| 121 | `com.querydsl` : `querydsl-apt` | 5.0.0 | 719 | `org.glassfish.jersey.ext` : `jersey-mvc-jsp` | 3.1.0 |
| 122 | `com.querydsl` : `querydsl-codegen` | 5.0.0 | 720 | `org.glassfish.jersey.ext` : `jersey-mvc-mustache` | 3.1.0 |
| 123 | `com.querydsl` : `querydsl-codegen-utils` | 5.0.0 | 721 | `org.glassfish.jersey.ext` : `jersey-proxy-client` | 3.1.0 |
| 124 | `com.querydsl` : `querydsl-collections` | 5.0.0 | 722 | `org.glassfish.jersey.ext` : `jersey-spring6` | 3.1.0 |
| 125 | `com.querydsl` : `querydsl-core` | 5.0.0 | 723 | `org.glassfish.jersey.ext` : `jersey-wadl-doclet` | 3.1.0 |
| 126 | `com.querydsl` : `querydsl-guava` | 5.0.0 | 724 | `org.glassfish.jersey.ext.cdi` : `jersey-cdi-rs-inject` | 3.1.0 |
| 127 | `com.querydsl` : `querydsl-hibernate-search` | 5.0.0 | 725 | `org.glassfish.jersey.ext.cdi` : `jersey-cdi1x` | 3.1.0 |
| 128 | `com.querydsl` : `querydsl-jdo` | 5.0.0 | 726 | `org.glassfish.jersey.ext.cdi` : `jersey-cdi1x-ban-custom-hk2-binding` | 3.1.0 |
| 129 | `com.querydsl` : `querydsl-jpa` | 5.0.0 | 727 | `org.glassfish.jersey.ext.cdi` : `jersey-cdi1x-servlet` | 3.1.0 |
| 130 | `com.querydsl` : `querydsl-jpa-codegen` | 5.0.0 | 728 | `org.glassfish.jersey.ext.cdi` : `jersey-cdi1x-transaction` | 3.1.0 |
| 131 | `com.querydsl` : `querydsl-kotlin` | 5.0.0 | 729 | `org.glassfish.jersey.ext.cdi` : `jersey-cdi1x-validation` | 3.1.0 |
| 132 | `com.querydsl` : `querydsl-kotlin-codegen` | 5.0.0 | 730 | `org.glassfish.jersey.ext.cdi` : `jersey-weld2-se` | 3.1.0 |
| 133 | `com.querydsl` : `querydsl-lucene3` | 5.0.0 | 731 | `org.glassfish.jersey.ext.micro` : `profilejersey-mp-config` | 3.1.0 |
| 134 | `com.querydsl` : `querydsl-lucene4` | 5.0.0 | 732 | `org.glassfish.jersey.ext.micro` : `profilejersey-mp-rest-client` | 3.1.0 |
| 135 | `com.querydsl` : `querydsl-lucene5` | 5.0.0 | 733 | `org.glassfish.jersey.ext.rx` : `jersey-rx-client-guava` | 3.1.0 |
| 136 | `com.querydsl` : `querydsl-mongodb` | 5.0.0 | 734 | `org.glassfish.jersey.ext.rx` : `jersey-rx-client-rxjava` | 3.1.0 |
| 137 | `com.querydsl` : `querydsl-scala` | 5.0.0 | 735 | `org.glassfish.jersey.ext.rx` : `jersey-rx-client-rxjava2` | 3.1.0 |
| 138 | `com.querydsl` : `querydsl-spatial` | 5.0.0 | 736 | `org.glassfish.jersey.inject` : `jersey-cdi2-se` | 3.1.0 |
| 139 | `com.querydsl` : `querydsl-sql` | 5.0.0 | 737 | `org.glassfish.jersey.inject` : `jersey-hk2` | 3.1.0 |
| 140 | `com.querydsl` : `querydsl-sql-codegen` | 5.0.0 | 738 | `org.glassfish.jersey.media` : `jersey-media-jaxb` | 3.1.0 |
| 141 | `com.querydsl` : `querydsl-sql-spatial` | 5.0.0 | 739 | `org.glassfish.jersey.media` : `jersey-media-json-binding` | 3.1.0 |
| 142 | `com.querydsl` : `querydsl-sql-spring` | 5.0.0 | 740 | `org.glassfish.jersey.media` : `jersey-media-json-gson` | 3.1.0 |
| 143 | `com.rabbitmq` : `amqp-client` | 5.16.0 | 741 | `org.glassfish.jersey.media` : `jersey-media-json-jackson` | 3.1.0 |
| 144 | `com.rabbitmq` : `stream-client` | 0.8.0 | 742 | `org.glassfish.jersey.media` : `jersey-media-json-jettison` | 3.1.0 |
| 145 | `com.samskivert` : `jmustache` | 1.15 | 743 | `org.glassfish.jersey.media` : `jersey-media-json-processing` | 3.1.0 |
| 146 | `com.sendgrid` : `sendgrid-java` | 4.9.3 | 744 | `org.glassfish.jersey.media` : `jersey-media-kryo` | 3.1.0 |
| 147 | `com.squareup.okhttp3` : `logging-interceptor` | 4.10.0 | 745 | `org.glassfish.jersey.media` : `jersey-media-moxy` | 3.1.0 |
| 148 | `com.squareup.okhttp3` : `mockwebserver` | 4.10.0 | 746 | `org.glassfish.jersey.media` : `jersey-media-multipart` | 3.1.0 |
| 149 | `com.squareup.okhttp3` : `okcurl` | 4.10.0 | 747 | `org.glassfish.jersey.media` : `jersey-media-sse` | 3.1.0 |
| 150 | `com.squareup.okhttp3` : `okhttp` | 4.10.0 | 748 | `org.glassfish.jersey.security` : `oauth1-client` | 3.1.0 |
| 151 | `com.squareup.okhttp3` : `okhttp-brotli` | 4.10.0 | 749 | `org.glassfish.jersey.security` : `oauth1-server` | 3.1.0 |
| 152 | `com.squareup.okhttp3` : `okhttp-dnsoverhttps` | 4.10.0 | 750 | `org.glassfish.jersey.security` : `oauth1-signature` | 3.1.0 |
| 153 | `com.squareup.okhttp3` : `okhttp-sse` | 4.10.0 | 751 | `org.glassfish.jersey.security` : `oauth2-client` | 3.1.0 |
| 154 | `com.squareup.okhttp3` : `okhttp-tls` | 4.10.0 | 752 | `org.glassfish.jersey.test-` : `frameworkjersey-test-framework-core` | 3.1.0 |
| 155 | `com.squareup.okhttp3` : `okhttp-urlconnection` | 4.10.0 | 753 | `org.glassfish.jersey.test-` : `frameworkjersey-test-framework-util` | 3.1.0 |
| 156 | `com.sun.istack` : `istack-commons-runtime` | 4.1.1 | 754 | `org.glassfish.jersey.test-` : `framework.providersjersey-test-framework-provider-bundle` | 3.1.0 |
| 157 | `com.sun.xml.bind` : `jaxb-core` | 4.0.1 | 755 | `org.glassfish.jersey.test-` : `framework.providersjersey-test-framework-provider-external` | 3.1.0 |
| 158 | `com.sun.xml.bind` : `jaxb-impl` | 4.0.1 | 756 | `org.glassfish.jersey.test-` : `framework.providersjersey-test-framework-provider-grizzly2` | 3.1.0 |
| 159 | `com.sun.xml.bind` : `jaxb-jxc` | 4.0.1 | 757 | `org.glassfish.jersey.test-` : `framework.providersjersey-test-framework-provider-inmemory` | 3.1.0 |
| 160 | `com.sun.xml.bind` : `jaxb-osgi` | 4.0.1 | 758 | `org.glassfish.jersey.test-` : `framework.providersjersey-test-framework-provider-jdk-http` | 3.1.0 |
| 161 | `com.sun.xml.bind` : `jaxb-xjc` | 4.0.1 | 759 | `org.glassfish.jersey.test-` : `framework.providersjersey-test-framework-provider-jetty` | 3.1.0 |
| 162 | `com.sun.xml.fastinfoset` : `FastInfoset` | 2.1.0 | 760 | `org.glassfish.jersey.test-` : `framework.providersjersey-test-framework-provider-simple` | 3.1.0 |
| 163 | `com.sun.xml.messaging.saaj` : `saaj-impl` | 3.0.0 | 761 | `org.glassfish.web` : `jakarta.servlet.jsp.jstl` | 3.0.1 |
| 164 | `com.unboundid` : `unboundid-ldapsdk` | 6.0.7 | 762 | `org.hamcrest` : `hamcrest` | 2.2 |
| 165 | `com.zaxxer` : `HikariCP` | 5.0.1 | 763 | `org.hamcrest` : `hamcrest-core` | 2.2 |
| 166 | `commons-codec` : `commons-codec` | 1.15 | 764 | `org.hamcrest` : `hamcrest-library` | 2.2 |
| 167 | `commons-pool` : `commons-pool` | 1.6 | 765 | `org.hibernate.orm` : `hibernate-agroal` | 6.1.6.Final |
| 168 | `io.dropwizard.metrics` : `metrics-annotation` | 4.2.14 | 766 | `org.hibernate.orm` : `hibernate-ant` | 6.1.6.Final |
| 169 | `io.dropwizard.metrics` : `metrics-caffeine` | 4.2.14 | 767 | `org.hibernate.orm` : `hibernate-c3p0` | 6.1.6.Final |
| 170 | `io.dropwizard.metrics` : `metrics-caffeine3` | 4.2.14 | 768 | `org.hibernate.orm` : `hibernate-community-dialects` | 6.1.6.Final |
| 171 | `io.dropwizard.metrics` : `metrics-collectd` | 4.2.14 | 769 | `org.hibernate.orm` : `hibernate-core` | 6.1.6.Final |
| 172 | `io.dropwizard.metrics` : `metrics-core` | 4.2.14 | 770 | `org.hibernate.orm` : `hibernate-envers` | 6.1.6.Final |
| 173 | `io.dropwizard.metrics` : `metrics-ehcache` | 4.2.14 | 771 | `org.hibernate.orm` : `hibernate-graalvm` | 6.1.6.Final |
| 174 | `io.dropwizard.metrics` : `metrics-graphite` | 4.2.14 | 772 | `org.hibernate.orm` : `hibernate-hikaricp` | 6.1.6.Final |
| 175 | `io.dropwizard.metrics` : `metrics-healthchecks` | 4.2.14 | 773 | `org.hibernate.orm` : `hibernate-jcache` | 6.1.6.Final |
| 176 | `io.dropwizard.metrics` : `metrics-httpasyncclient` | 4.2.14 | 774 | `org.hibernate.orm` : `hibernate-jpamodelgen` | 6.1.6.Final |
| 177 | `io.dropwizard.metrics` : `metrics-httpclient` | 4.2.14 | 775 | `org.hibernate.orm` : `hibernate-micrometer` | 6.1.6.Final |
| 178 | `io.dropwizard.metrics` : `metrics-httpclient5` | 4.2.14 | 776 | `org.hibernate.orm` : `hibernate-proxool` | 6.1.6.Final |
| 179 | `io.dropwizard.metrics` : `metrics-jakarta-servlet` | 4.2.14 | 777 | `org.hibernate.orm` : `hibernate-spatial` | 6.1.6.Final |
| 180 | `io.dropwizard.metrics` : `metrics-jakarta-servlets` | 4.2.14 | 778 | `org.hibernate.orm` : `hibernate-testing` | 6.1.6.Final |
| 181 | `io.dropwizard.metrics` : `metrics-jcache` | 4.2.14 | 779 | `org.hibernate.orm` : `hibernate-vibur` | 6.1.6.Final |
| 182 | `io.dropwizard.metrics` : `metrics-jdbi` | 4.2.14 | 780 | `org.hibernate.validator` : `hibernate-validator` | 8.0.0.Final |
| 183 | `io.dropwizard.metrics` : `metrics-jdbi3` | 4.2.14 | 781 | `org.hibernate.validator` : `hibernate-validator-annotation-processor` | 8.0.0.Final |
| 184 | `io.dropwizard.metrics` : `metrics-jersey2` | 4.2.14 | 782 | `org.hsqldb` : `hsqldb` | 2.7.1 |
| 185 | `io.dropwizard.metrics` : `metrics-jersey3` | 4.2.14 | 783 | `org.infinispan` : `infinispan-anchored-keys` | 14.0.4.Final |
| 186 | `io.dropwizard.metrics` : `metrics-jetty10` | 4.2.14 | 784 | `org.infinispan` : `infinispan-api` | 14.0.4.Final |
| 187 | `io.dropwizard.metrics` : `metrics-jetty11` | 4.2.14 | 785 | `org.infinispan` : `infinispan-cachestore-jdbc` | 14.0.4.Final |
| 188 | `io.dropwizard.metrics` : `metrics-jetty9` | 4.2.14 | 786 | `org.infinispan` : `infinispan-cachestore-jdbc-common` | 14.0.4.Final |
| 189 | `io.dropwizard.metrics` : `metrics-jmx` | 4.2.14 | 787 | `org.infinispan` : `infinispan-cachestore-jdbc-common-jakarta` | 14.0.4.Final |
| 190 | `io.dropwizard.metrics` : `metrics-json` | 4.2.14 | 788 | `org.infinispan` : `infinispan-cachestore-jdbc-jakarta` | 14.0.4.Final |
| 191 | `io.dropwizard.metrics` : `metrics-jvm` | 4.2.14 | 789 | `org.infinispan` : `infinispan-cachestore-remote` | 14.0.4.Final |
| 192 | `io.dropwizard.metrics` : `metrics-log4j2` | 4.2.14 | 790 | `org.infinispan` : `infinispan-cachestore-rocksdb` | 14.0.4.Final |
| 193 | `io.dropwizard.metrics` : `metrics-logback` | 4.2.14 | 791 | `org.infinispan` : `infinispan-cachestore-sql` | 14.0.4.Final |
| 194 | `io.dropwizard.metrics` : `metrics-servlet` | 4.2.14 | 792 | `org.infinispan` : `infinispan-cdi-common` | 14.0.4.Final |
| 195 | `io.dropwizard.metrics` : `metrics-servlets` | 4.2.14 | 793 | `org.infinispan` : `infinispan-cdi-common-jakarta` | 14.0.4.Final |
| 196 | `io.lettuce` : `lettuce-core` | 6.2.2.RELEASE | 794 | `org.infinispan` : `infinispan-cdi-embedded` | 14.0.4.Final |
| 197 | `io.micrometer` : `micrometer-commons` | 1.10.2 | 795 | `org.infinispan` : `infinispan-cdi-embedded-jakarta` | 14.0.4.Final |
| 198 | `io.micrometer` : `micrometer-core` | 1.10.2 | 796 | `org.infinispan` : `infinispan-cdi-remote` | 14.0.4.Final |
| 199 | `io.micrometer` : `micrometer-jetty11` | 1.10.2 | 797 | `org.infinispan` : `infinispan-cdi-remote-jakarta` | 14.0.4.Final |
| 200 | `io.micrometer` : `micrometer-observation` | 1.10.2 | 798 | `org.infinispan` : `infinispan-checkstyle` | 14.0.4.Final |
| 201 | `io.micrometer` : `micrometer-observation-test` | 1.10.2 | 799 | `org.infinispan` : `infinispan-cli-client` | 14.0.4.Final |
| 202 | `io.micrometer` : `micrometer-registry-appoptics` | 1.10.2 | 800 | `org.infinispan` : `infinispan-client-hotrod` | 14.0.4.Final |
| 203 | `io.micrometer` : `micrometer-registry-atlas` | 1.10.2 | 801 | `org.infinispan` : `infinispan-client-hotrod-jakarta` | 14.0.4.Final |
| 204 | `io.micrometer` : `micrometer-registry-azure-monitor` | 1.10.2 | 802 | `org.infinispan` : `infinispan-client-rest` | 14.0.4.Final |
| 205 | `io.micrometer` : `micrometer-registry-cloudwatch` | 1.10.2 | 803 | `org.infinispan` : `infinispan-cloudevents-integration` | 14.0.4.Final |
| 206 | `io.micrometer` : `micrometer-registry-cloudwatch2` | 1.10.2 | 804 | `org.infinispan` : `infinispan-clustered-counter` | 14.0.4.Final |
| 207 | `io.micrometer` : `micrometer-registry-datadog` | 1.10.2 | 805 | `org.infinispan` : `infinispan-clustered-lock` | 14.0.4.Final |
| 208 | `io.micrometer` : `micrometer-registry-dynatrace` | 1.10.2 | 806 | `org.infinispan` : `infinispan-commons` | 14.0.4.Final |
| 209 | `io.micrometer` : `micrometer-registry-elastic` | 1.10.2 | 807 | `org.infinispan` : `infinispan-commons-jakarta` | 14.0.4.Final |
| 210 | `io.micrometer` : `micrometer-registry-ganglia` | 1.10.2 | 808 | `org.infinispan` : `infinispan-commons-test` | 14.0.4.Final |
| 211 | `io.micrometer` : `micrometer-registry-graphite` | 1.10.2 | 809 | `org.infinispan` : `infinispan-component-annotations` | 14.0.4.Final |
| 212 | `io.micrometer` : `micrometer-registry-health` | 1.10.2 | 810 | `org.infinispan` : `infinispan-component-processor` | 14.0.4.Final |
| 213 | `io.micrometer` : `micrometer-registry-humio` | 1.10.2 | 811 | `org.infinispan` : `infinispan-console` | 14.0.3.Final |
| 214 | `io.micrometer` : `micrometer-registry-influx` | 1.10.2 | 812 | `org.infinispan` : `infinispan-core` | 14.0.4.Final |
| 215 | `io.micrometer` : `micrometer-registry-jmx` | 1.10.2 | 813 | `org.infinispan` : `infinispan-core-jakarta` | 14.0.4.Final |
| 216 | `io.micrometer` : `micrometer-registry-kairos` | 1.10.2 | 814 | `org.infinispan` : `infinispan-extended-statistics` | 14.0.4.Final |
| 217 | `io.micrometer` : `micrometer-registry-new-relic` | 1.10.2 | 815 | `org.infinispan` : `infinispan-hibernate-cache-commons` | 14.0.4.Final |
| 218 | `io.micrometer` : `micrometer-registry-opentsdb` | 1.10.2 | 816 | `org.infinispan` : `infinispan-hibernate-cache-spi` | 14.0.4.Final |
| 219 | `io.micrometer` : `micrometer-registry-otlp` | 1.10.2 | 817 | `org.infinispan` : `infinispan-hibernate-cache-v60` | 14.0.4.Final |
| 220 | `io.micrometer` : `micrometer-registry-prometheus` | 1.10.2 | 818 | `org.infinispan` : `infinispan-hotrod` | 14.0.4.Final |
| 221 | `io.micrometer` : `micrometer-registry-signalfx` | 1.10.2 | 819 | `org.infinispan` : `infinispan-hotrod-jakarta` | 14.0.4.Final |
| 222 | `io.micrometer` : `micrometer-registry-stackdriver` | 1.10.2 | 820 | `org.infinispan` : `infinispan-jboss-marshalling` | 14.0.4.Final |
| 223 | `io.micrometer` : `micrometer-registry-statsd` | 1.10.2 | 821 | `org.infinispan` : `infinispan-jcache` | 14.0.4.Final |
| 224 | `io.micrometer` : `micrometer-registry-wavefront` | 1.10.2 | 822 | `org.infinispan` : `infinispan-jcache-commons` | 14.0.4.Final |
| 225 | `io.micrometer` : `micrometer-test` | 1.10.2 | 823 | `org.infinispan` : `infinispan-jcache-remote` | 14.0.4.Final |
| 226 | `io.micrometer` : `micrometer-tracing` | 1.0.0 | 824 | `org.infinispan` : `infinispan-key-value-store-client` | 14.0.4.Final |
| 227 | `io.micrometer` : `micrometer-tracing-bridge-brave` | 1.0.0 | 825 | `org.infinispan` : `infinispan-marshaller-kryo` | 14.0.4.Final |
| 228 | `io.micrometer` : `micrometer-tracing-bridge-otel` | 1.0.0 | 826 | `org.infinispan` : `infinispan-marshaller-kryo-bundle` | 14.0.4.Final |
| 229 | `io.micrometer` : `micrometer-tracing-integration-test` | 1.0.0 | 827 | `org.infinispan` : `infinispan-marshaller-protostuff` | 14.0.4.Final |
| 230 | `io.micrometer` : `micrometer-tracing-reporter-wavefront` | 1.0.0 | 828 | `org.infinispan` : `infinispan-marshaller-protostuff-bundle` | 14.0.4.Final |
| 231 | `io.micrometer` : `micrometer-tracing-test` | 1.0.0 | 829 | `org.infinispan` : `infinispan-multimap` | 14.0.4.Final |
| 232 | `io.netty` : `netty-all` | 4.1.86.Final | 830 | `org.infinispan` : `infinispan-objectfilter` | 14.0.4.Final |
| 233 | `io.netty` : `netty-buffer` | 4.1.86.Final | 831 | `org.infinispan` : `infinispan-query` | 14.0.4.Final |
| 234 | `io.netty` : `netty-codec` | 4.1.86.Final | 832 | `org.infinispan` : `infinispan-query-core` | 14.0.4.Final |
| 235 | `io.netty` : `netty-codec-dns` | 4.1.86.Final | 833 | `org.infinispan` : `infinispan-query-dsl` | 14.0.4.Final |
| 236 | `io.netty` : `netty-codec-haproxy` | 4.1.86.Final | 834 | `org.infinispan` : `infinispan-query-jakarta` | 14.0.4.Final |
| 237 | `io.netty` : `netty-codec-http` | 4.1.86.Final | 835 | `org.infinispan` : `infinispan-remote-query-client` | 14.0.4.Final |
| 238 | `io.netty` : `netty-codec-http2` | 4.1.86.Final | 836 | `org.infinispan` : `infinispan-remote-query-server` | 14.0.4.Final |
| 239 | `io.netty` : `netty-codec-memcache` | 4.1.86.Final | 837 | `org.infinispan` : `infinispan-scripting` | 14.0.4.Final |
| 240 | `io.netty` : `netty-codec-mqtt` | 4.1.86.Final | 838 | `org.infinispan` : `infinispan-server-core` | 14.0.4.Final |
| 241 | `io.netty` : `netty-codec-redis` | 4.1.86.Final | 839 | `org.infinispan` : `infinispan-server-hotrod` | 14.0.4.Final |
| 242 | `io.netty` : `netty-codec-smtp` | 4.1.86.Final | 840 | `org.infinispan` : `infinispan-server-hotrod-jakarta` | 14.0.4.Final |
| 243 | `io.netty` : `netty-codec-socks` | 4.1.86.Final | 841 | `org.infinispan` : `infinispan-server-memcached` | 14.0.4.Final |
| 244 | `io.netty` : `netty-codec-stomp` | 4.1.86.Final | 842 | `org.infinispan` : `infinispan-server-resp` | 14.0.4.Final |
| 245 | `io.netty` : `netty-codec-xml` | 4.1.86.Final | 843 | `org.infinispan` : `infinispan-server-rest` | 14.0.4.Final |
| 246 | `io.netty` : `netty-common` | 4.1.86.Final | 844 | `org.infinispan` : `infinispan-server-router` | 14.0.4.Final |
| 247 | `io.netty` : `netty-dev-tools` | 4.1.86.Final | 845 | `org.infinispan` : `infinispan-server-runtime` | 14.0.4.Final |
| 248 | `io.netty` : `netty-example` | 4.1.86.Final | 846 | `org.infinispan` : `infinispan-server-testdriver-core` | 14.0.4.Final |
| 249 | `io.netty` : `netty-handler` | 4.1.86.Final | 847 | `org.infinispan` : `infinispan-server-testdriver-junit4` | 14.0.4.Final |
| 250 | `io.netty` : `netty-handler-proxy` | 4.1.86.Final | 848 | `org.infinispan` : `infinispan-server-testdriver-junit5` | 14.0.4.Final |
| 251 | `io.netty` : `netty-handler-ssl-ocsp` | 4.1.86.Final | 849 | `org.infinispan` : `infinispan-spring-boot-starter-embedded` | 14.0.4.Final |
| 252 | `io.netty` : `netty-resolver` | 4.1.86.Final | 850 | `org.infinispan` : `infinispan-spring-boot-starter-remote` | 14.0.4.Final |
| 253 | `io.netty` : `netty-resolver-dns` | 4.1.86.Final | 851 | `org.infinispan` : `infinispan-spring5-common` | 14.0.4.Final |
| 254 | `io.netty` : `netty-resolver-dns-classes-macos` | 4.1.86.Final | 852 | `org.infinispan` : `infinispan-spring5-embedded` | 14.0.4.Final |
| 255 | `io.netty` : `netty-resolver-dns-native-macos` | 4.1.86.Final | 853 | `org.infinispan` : `infinispan-spring5-remote` | 14.0.4.Final |
| 256 | `io.netty` : `netty-tcnative` | 2.0.54.Final | 854 | `org.infinispan` : `infinispan-tasks` | 14.0.4.Final |
| 257 | `io.netty` : `netty-tcnative-boringssl-static` | 2.0.54.Final | 855 | `org.infinispan` : `infinispan-tasks-api` | 14.0.4.Final |
| 258 | `io.netty` : `netty-tcnative-classes` | 2.0.54.Final | 856 | `org.infinispan` : `infinispan-tools` | 14.0.4.Final |
| 259 | `io.netty` : `netty-transport` | 4.1.86.Final | 857 | `org.infinispan` : `infinispan-tools-jakarta` | 14.0.4.Final |
| 260 | `io.netty` : `netty-transport-classes-epoll` | 4.1.86.Final | 858 | `org.infinispan.protostream` : `protostream` | 4.6.0.Final |
| 261 | `io.netty` : `netty-transport-classes-kqueue` | 4.1.86.Final | 859 | `org.infinispan.protostream` : `protostream-processor` | 4.6.0.Final |
| 262 | `io.netty` : `netty-transport-native-epoll` | 4.1.86.Final | 860 | `org.infinispan.protostream` : `protostream-types` | 4.6.0.Final |
| 263 | `io.netty` : `netty-transport-native-kqueue` | 4.1.86.Final | 861 | `org.influxdb` : `influxdb-java` | 2.23 |
| 264 | `io.netty` : `netty-transport-native-unix-common` | 4.1.86.Final | 862 | `org.jboss.logging` : `jboss-logging` | 3.5.0.Final |
| 265 | `io.netty` : `netty-transport-rxtx` | 4.1.86.Final | 863 | `org.jdom` : `jdom2` | 2.0.6.1 |
| 266 | `io.netty` : `netty-transport-sctp` | 4.1.86.Final | 864 | `org.jetbrains.kotlin` : `kotlin-compiler` | 1.7.22 |
| 267 | `io.netty` : `netty-transport-udt` | 4.1.86.Final | 865 | `org.jetbrains.kotlin` : `kotlin-compiler-embeddable` | 1.7.22 |
| 268 | `io.opentelemetry` : `opentelemetry-api` | 1.19.0 | 866 | `org.jetbrains.kotlin` : `kotlin-daemon-client` | 1.7.22 |
| 269 | `io.opentelemetry` : `opentelemetry-context` | 1.19.0 | 867 | `org.jetbrains.kotlin` : `kotlin-main-kts` | 1.7.22 |
| 270 | `io.opentelemetry` : `opentelemetry-exporter-common` | 1.19.0 | 868 | `org.jetbrains.kotlin` : `kotlin-osgi-bundle` | 1.7.22 |
| 271 | `io.opentelemetry` : `opentelemetry-exporter-jaeger` | 1.19.0 | 869 | `org.jetbrains.kotlin` : `kotlin-reflect` | 1.7.22 |
| 272 | `io.opentelemetry` : `opentelemetry-exporter-jaeger-proto` | 1.17.0 | 870 | `org.jetbrains.kotlin` : `kotlin-script-runtime` | 1.7.22 |
| 273 | `io.opentelemetry` : `opentelemetry-exporter-jaeger-thrift` | 1.19.0 | 871 | `org.jetbrains.kotlin` : `kotlin-script-util` | 1.7.22 |
| 274 | `io.opentelemetry` : `opentelemetry-exporter-logging` | 1.19.0 | 872 | `org.jetbrains.kotlin` : `kotlin-scripting-common` | 1.7.22 |
| 275 | `io.opentelemetry` : `opentelemetry-exporter-logging-otlp` | 1.19.0 | 873 | `org.jetbrains.kotlin` : `kotlin-scripting-ide-services` | 1.7.22 |
| 276 | `io.opentelemetry` : `opentelemetry-exporter-otlp` | 1.19.0 | 874 | `org.jetbrains.kotlin` : `kotlin-scripting-jvm` | 1.7.22 |
| 277 | `io.opentelemetry` : `opentelemetry-exporter-otlp-common` | 1.19.0 | 875 | `org.jetbrains.kotlin` : `kotlin-scripting-jvm-host` | 1.7.22 |
| 278 | `io.opentelemetry` : `opentelemetry-exporter-zipkin` | 1.19.0 | 876 | `org.jetbrains.kotlin` : `kotlin-stdlib` | 1.7.22 |
| 279 | `io.opentelemetry` : `opentelemetry-extension-annotations` | 1.18.0 | 877 | `org.jetbrains.kotlin` : `kotlin-stdlib-common` | 1.7.22 |
| 280 | `io.opentelemetry` : `opentelemetry-extension-aws` | 1.19.0 | 878 | `org.jetbrains.kotlin` : `kotlin-stdlib-jdk7` | 1.7.22 |
| 281 | `io.opentelemetry` : `opentelemetry-extension-kotlin` | 1.19.0 | 879 | `org.jetbrains.kotlin` : `kotlin-stdlib-jdk8` | 1.7.22 |
| 282 | `io.opentelemetry` : `opentelemetry-extension-trace-propagators` | 1.19.0 | 880 | `org.jetbrains.kotlin` : `kotlin-stdlib-js` | 1.7.22 |
| 283 | `io.opentelemetry` : `opentelemetry-sdk` | 1.19.0 | 881 | `org.jetbrains.kotlin` : `kotlin-test` | 1.7.22 |
| 284 | `io.opentelemetry` : `opentelemetry-sdk-common` | 1.19.0 | 882 | `org.jetbrains.kotlin` : `kotlin-test-annotations-common` | 1.7.22 |
| 285 | `io.opentelemetry` : `opentelemetry-sdk-extension-autoconfigure-spi` | 1.19.0 | 883 | `org.jetbrains.kotlin` : `kotlin-test-common` | 1.7.22 |
| 286 | `io.opentelemetry` : `opentelemetry-sdk-extension-aws` | 1.19.0 | 884 | `org.jetbrains.kotlin` : `kotlin-test-js` | 1.7.22 |
| 287 | `io.opentelemetry` : `opentelemetry-sdk-extension-jaeger-remote-sampler` | 1.19.0 | 885 | `org.jetbrains.kotlin` : `kotlin-test-junit` | 1.7.22 |
| 288 | `io.opentelemetry` : `opentelemetry-sdk-extension-resources` | 1.19.0 | 886 | `org.jetbrains.kotlin` : `kotlin-test-junit5` | 1.7.22 |
| 289 | `io.opentelemetry` : `opentelemetry-sdk-metrics` | 1.19.0 | 887 | `org.jetbrains.kotlin` : `kotlin-test-testng` | 1.7.22 |
| 290 | `io.opentelemetry` : `opentelemetry-sdk-testing` | 1.19.0 | 888 | `org.jetbrains.kotlinx` : `kotlinx-coroutines-android` | 1.6.4 |
| 291 | `io.opentelemetry` : `opentelemetry-sdk-trace` | 1.19.0 | 889 | `org.jetbrains.kotlinx` : `kotlinx-coroutines-core` | 1.6.4 |
| 292 | `io.projectreactor` : `reactor-core` | 3.5.1 | 890 | `org.jetbrains.kotlinx` : `kotlinx-coroutines-core-jvm` | 1.6.4 |
| 293 | `io.projectreactor` : `reactor-core-micrometer` | 1.0.1 | 891 | `org.jetbrains.kotlinx` : `kotlinx-coroutines-debug` | 1.6.4 |
| 294 | `io.projectreactor` : `reactor-test` | 3.5.1 | 892 | `org.jetbrains.kotlinx` : `kotlinx-coroutines-guava` | 1.6.4 |
| 295 | `io.projectreactor` : `reactor-tools` | 3.5.1 | 893 | `org.jetbrains.kotlinx` : `kotlinx-coroutines-javafx` | 1.6.4 |
| 296 | `io.projectreactor.addons` : `reactor-adapter` | 3.5.0 | 894 | `org.jetbrains.kotlinx` : `kotlinx-coroutines-jdk8` | 1.6.4 |
| 297 | `io.projectreactor.addons` : `reactor-extra` | 3.5.0 | 895 | `org.jetbrains.kotlinx` : `kotlinx-coroutines-jdk9` | 1.6.4 |
| 298 | `io.projectreactor.addons` : `reactor-pool` | 1.0.0 | 896 | `org.jetbrains.kotlinx` : `kotlinx-coroutines-play-services` | 1.6.4 |
| 299 | `io.projectreactor.addons` : `reactor-pool-micrometer` | 0.1.0 | 897 | `org.jetbrains.kotlinx` : `kotlinx-coroutines-reactive` | 1.6.4 |
| 300 | `io.projectreactor.kafka` : `reactor-kafka` | 1.3.15 | 898 | `org.jetbrains.kotlinx` : `kotlinx-coroutines-reactor` | 1.6.4 |
| 301 | `io.projectreactor.kotlin` : `reactor-kotlin-extensions` | 1.2.1 | 899 | `org.jetbrains.kotlinx` : `kotlinx-coroutines-rx2` | 1.6.4 |
| 302 | `io.projectreactor.netty` : `reactor-netty` | 1.1.1 | 900 | `org.jetbrains.kotlinx` : `kotlinx-coroutines-rx3` | 1.6.4 |
| 303 | `io.projectreactor.netty` : `reactor-netty-core` | 1.1.1 | 901 | `org.jetbrains.kotlinx` : `kotlinx-coroutines-slf4j` | 1.6.4 |
| 304 | `io.projectreactor.netty` : `reactor-netty-http` | 1.1.1 | 902 | `org.jetbrains.kotlinx` : `kotlinx-coroutines-swing` | 1.6.4 |
| 305 | `io.projectreactor.netty` : `reactor-netty-http-brave` | 1.1.1 | 903 | `org.jetbrains.kotlinx` : `kotlinx-coroutines-test` | 1.6.4 |
| 306 | `io.prometheus` : `simpleclient` | 0.16.0 | 904 | `org.jetbrains.kotlinx` : `kotlinx-coroutines-test-jvm` | 1.6.4 |
| 307 | `io.prometheus` : `simpleclient_caffeine` | 0.16.0 | 905 | `org.jooq` : `jooq` | 3.17.6 |
| 308 | `io.prometheus` : `simpleclient_common` | 0.16.0 | 906 | `org.jooq` : `jooq-codegen` | 3.17.6 |
| 309 | `io.prometheus` : `simpleclient_dropwizard` | 0.16.0 | 907 | `org.jooq` : `jooq-kotlin` | 3.17.6 |
| 310 | `io.prometheus` : `simpleclient_graphite_bridge` | 0.16.0 | 908 | `org.jooq` : `jooq-meta` | 3.17.6 |
| 311 | `io.prometheus` : `simpleclient_guava` | 0.16.0 | 909 | `org.junit.jupiter` : `junit-jupiter` | 5.9.1 |
| 312 | `io.prometheus` : `simpleclient_hibernate` | 0.16.0 | 910 | `org.junit.jupiter` : `junit-jupiter-api` | 5.9.1 |
| 313 | `io.prometheus` : `simpleclient_hotspot` | 0.16.0 | 911 | `org.junit.jupiter` : `junit-jupiter-engine` | 5.9.1 |
| 314 | `io.prometheus` : `simpleclient_httpserver` | 0.16.0 | 912 | `org.junit.jupiter` : `junit-jupiter-migrationsupport` | 5.9.1 |
| 315 | `io.prometheus` : `simpleclient_jetty` | 0.16.0 | 913 | `org.junit.jupiter` : `junit-jupiter-params` | 5.9.1 |
| 316 | `io.prometheus` : `simpleclient_jetty_jdk8` | 0.16.0 | 914 | `org.junit.platform` : `junit-platform-commons` | 1.9.1 |
| 317 | `io.prometheus` : `simpleclient_log4j` | 0.16.0 | 915 | `org.junit.platform` : `junit-platform-console` | 1.9.1 |
| 318 | `io.prometheus` : `simpleclient_log4j2` | 0.16.0 | 916 | `org.junit.platform` : `junit-platform-engine` | 1.9.1 |
| 319 | `io.prometheus` : `simpleclient_logback` | 0.16.0 | 917 | `org.junit.platform` : `junit-platform-jfr` | 1.9.1 |
| 320 | `io.prometheus` : `simpleclient_pushgateway` | 0.16.0 | 918 | `org.junit.platform` : `junit-platform-launcher` | 1.9.1 |
| 321 | `io.prometheus` : `simpleclient_servlet` | 0.16.0 | 919 | `org.junit.platform` : `junit-platform-reporting` | 1.9.1 |
| 322 | `io.prometheus` : `simpleclient_servlet_jakarta` | 0.16.0 | 920 | `org.junit.platform` : `junit-platform-runner` | 1.9.1 |
| 323 | `io.prometheus` : `simpleclient_spring_boot` | 0.16.0 | 921 | `org.junit.platform` : `junit-platform-suite` | 1.9.1 |
| 324 | `io.prometheus` : `simpleclient_spring_web` | 0.16.0 | 922 | `org.junit.platform` : `junit-platform-suite-api` | 1.9.1 |
| 325 | `io.prometheus` : `simpleclient_tracer_common` | 0.16.0 | 923 | `org.junit.platform` : `junit-platform-suite-commons` | 1.9.1 |
| 326 | `io.prometheus` : `simpleclient_tracer_otel` | 0.16.0 | 924 | `org.junit.platform` : `junit-platform-suite-engine` | 1.9.1 |
| 327 | `io.prometheus` : `simpleclient_tracer_otel_agent` | 0.16.0 | 925 | `org.junit.platform` : `junit-platform-testkit` | 1.9.1 |
| 328 | `io.prometheus` : `simpleclient_vertx` | 0.16.0 | 926 | `org.junit.vintage` : `junit-vintage-engine` | 5.9.1 |
| 329 | `io.r2dbc` : `r2dbc-h2` | 1.0.0.RELEASE | 927 | `org.jvnet.staxex` : `stax-ex` | 2.1.0 |
| 330 | `io.r2dbc` : `r2dbc-pool` | 1.0.0.RELEASE | 928 | `org.liquibase` : `liquibase-cdi` | 4.17.2 |
| 331 | `io.r2dbc` : `r2dbc-proxy` | 1.0.1.RELEASE | 929 | `org.liquibase` : `liquibase-core` | 4.17.2 |
| 332 | `io.r2dbc` : `r2dbc-spi` | 1.0.0.RELEASE | 930 | `org.mariadb.jdbc` : `mariadb-java-client` | 3.0.9 |
| 333 | `io.reactivex.rxjava3` : `rxjava` | 3.1.5 | 931 | `org.messaginghub` : `pooled-jms` | 3.0.0 |
| 334 | `io.rest-assured` : `json-path` | 5.2.1 | 932 | `org.mockito` : `mockito-android` | 4.8.1 |
| 335 | `io.rest-assured` : `json-schema-validator` | 5.2.1 | 933 | `org.mockito` : `mockito-core` | 4.8.1 |
| 336 | `io.rest-assured` : `kotlin-extensions` | 5.2.1 | 934 | `org.mockito` : `mockito-errorprone` | 4.8.1 |
| 337 | `io.rest-assured` : `rest-assured` | 5.2.1 | 935 | `org.mockito` : `mockito-inline` | 4.8.1 |
| 338 | `io.rest-assured` : `rest-assured-all` | 5.2.1 | 936 | `org.mockito` : `mockito-junit-jupiter` | 4.8.1 |
| 339 | `io.rest-assured` : `rest-assured-common` | 5.2.1 | 937 | `org.mockito` : `mockito-proxy` | 4.8.1 |
| 340 | `io.rest-assured` : `scala-support` | 5.2.1 | 938 | `org.mongodb` : `bson` | 4.8.1 |
| 341 | `io.rest-assured` : `spring-commons` | 5.2.1 | 939 | `org.mongodb` : `mongodb-driver-core` | 4.8.1 |
| 342 | `io.rest-assured` : `spring-mock-mvc` | 5.2.1 | 940 | `org.mongodb` : `mongodb-driver-legacy` | 4.8.1 |
| 343 | `io.rest-assured` : `spring-mock-mvc-kotlin-extensions` | 5.2.1 | 941 | `org.mongodb` : `mongodb-driver-reactivestreams` | 4.8.1 |
| 344 | `io.rest-assured` : `spring-web-test-client` | 5.2.1 | 942 | `org.mongodb` : `mongodb-driver-sync` | 4.8.1 |
| 345 | `io.rest-assured` : `xml-path` | 5.2.1 | 943 | `org.neo4j.driver` : `neo4j-java-driver` | 5.2.0 |
| 346 | `io.rsocket` : `rsocket-core` | 1.1.3 | 944 | `org.postgresql` : `postgresql` | 42.5.1 |
| 347 | `io.rsocket` : `rsocket-load-balancer` | 1.1.3 | 945 | `org.postgresql` : `r2dbc-postgresql` | 1.0.0.RELEASE |
| 348 | `io.rsocket` : `rsocket-micrometer` | 1.1.3 | 946 | `org.projectlombok` : `lombok` | 1.18.24 |
| 349 | `io.rsocket` : `rsocket-test` | 1.1.3 | 947 | `org.quartz-scheduler` : `quartz` | 2.3.2 |
| 350 | `io.rsocket` : `rsocket-transport-local` | 1.1.3 | 948 | `org.quartz-scheduler` : `quartz-jobs` | 2.3.2 |
| 351 | `io.rsocket` : `rsocket-transport-netty` | 1.1.3 | 949 | `org.reactivestreams` : `reactive-streams` | 1.0.4 |
| 352 | `io.spring.gradle` : `dependency-management-plugin` | 1.1.0 | 950 | `org.seleniumhq.selenium` : `htmlunit-driver` | 4.5.2 |
| 353 | `io.undertow` : `undertow-core` | 2.3.2.Final | 951 | `org.seleniumhq.selenium` : `lift` | 4.5.3 |
| 354 | `io.undertow` : `undertow-servlet` | 2.3.2.Final | 952 | `org.seleniumhq.selenium` : `selenium-api` | 4.5.3 |
| 355 | `io.undertow` : `undertow-websockets-jsr` | 2.3.2.Final | 953 | `org.seleniumhq.selenium` : `selenium-chrome-driver` | 4.5.3 |
| 356 | `io.zipkin.brave` : `brave` | 5.14.1 | 954 | `org.seleniumhq.selenium` : `selenium-chromium-driver` | 4.5.3 |
| 357 | `io.zipkin.brave` : `brave-context-jfr` | 5.14.1 | 955 | `org.seleniumhq.selenium` : `selenium-devtools-v104` | 4.5.3 |
| 358 | `io.zipkin.brave` : `brave-context-log4j12` | 5.14.1 | 956 | `org.seleniumhq.selenium` : `selenium-devtools-v105` | 4.5.3 |
| 359 | `io.zipkin.brave` : `brave-context-log4j2` | 5.14.1 | 957 | `org.seleniumhq.selenium` : `selenium-devtools-v106` | 4.5.3 |
| 360 | `io.zipkin.brave` : `brave-context-rxjava2` | 5.14.1 | 958 | `org.seleniumhq.selenium` : `selenium-devtools-v85` | 4.5.3 |
| 361 | `io.zipkin.brave` : `brave-context-slf4j` | 5.14.1 | 959 | `org.seleniumhq.selenium` : `selenium-edge-driver` | 4.5.3 |
| 362 | `io.zipkin.brave` : `brave-instrumentation-dubbo` | 5.14.1 | 960 | `org.seleniumhq.selenium` : `selenium-firefox-driver` | 4.5.3 |
| 363 | `io.zipkin.brave` : `brave-instrumentation-dubbo-rpc` | 5.14.1 | 961 | `org.seleniumhq.selenium` : `selenium-grid` | 4.5.3 |
| 364 | `io.zipkin.brave` : `brave-instrumentation-grpc` | 5.14.1 | 962 | `org.seleniumhq.selenium` : `selenium-http` | 4.5.3 |
| 365 | `io.zipkin.brave` : `brave-instrumentation-http` | 5.14.1 | 963 | `org.seleniumhq.selenium` : `selenium-http-jdk-client` | 4.5.3 |
| 366 | `io.zipkin.brave` : `brave-instrumentation-http-tests` | 5.14.1 | 964 | `org.seleniumhq.selenium` : `selenium-ie-driver` | 4.5.3 |
| 367 | `io.zipkin.brave` : `brave-instrumentation-httpasyncclient` | 5.14.1 | 965 | `org.seleniumhq.selenium` : `selenium-java` | 4.5.3 |
| 368 | `io.zipkin.brave` : `brave-instrumentation-httpclient` | 5.14.1 | 966 | `org.seleniumhq.selenium` : `selenium-json` | 4.5.3 |
| 369 | `io.zipkin.brave` : `brave-instrumentation-jaxrs2` | 5.14.1 | 967 | `org.seleniumhq.selenium` : `selenium-remote-driver` | 4.5.3 |
| 370 | `io.zipkin.brave` : `brave-instrumentation-jersey-server` | 5.14.1 | 968 | `org.seleniumhq.selenium` : `selenium-safari-driver` | 4.5.3 |
| 371 | `io.zipkin.brave` : `brave-instrumentation-jms` | 5.14.1 | 969 | `org.seleniumhq.selenium` : `selenium-session-map-jdbc` | 4.5.3 |
| 372 | `io.zipkin.brave` : `brave-instrumentation-kafka-clients` | 5.14.1 | 970 | `org.seleniumhq.selenium` : `selenium-session-map-redis` | 4.5.3 |
| 373 | `io.zipkin.brave` : `brave-instrumentation-kafka-streams` | 5.14.1 | 971 | `org.seleniumhq.selenium` : `selenium-support` | 4.5.3 |
| 374 | `io.zipkin.brave` : `brave-instrumentation-messaging` | 5.14.1 | 972 | `org.skyscreamer` : `jsonassert` | 1.5.1 |
| 375 | `io.zipkin.brave` : `brave-instrumentation-mongodb` | 5.14.1 | 973 | `org.slf4j` : `jcl-over-slf4j` | 2.0.6 |
| 376 | `io.zipkin.brave` : `brave-instrumentation-mysql` | 5.14.1 | 974 | `org.slf4j` : `jul-to-slf4j` | 2.0.6 |
| 377 | `io.zipkin.brave` : `brave-instrumentation-mysql6` | 5.14.1 | 975 | `org.slf4j` : `log4j-over-slf4j` | 2.0.6 |
| 378 | `io.zipkin.brave` : `brave-instrumentation-mysql8` | 5.14.1 | 976 | `org.slf4j` : `slf4j-api` | 2.0.6 |
| 379 | `io.zipkin.brave` : `brave-instrumentation-netty-codec-http` | 5.14.1 | 977 | `org.slf4j` : `slf4j-ext` | 2.0.6 |
| 380 | `io.zipkin.brave` : `brave-instrumentation-okhttp3` | 5.14.1 | 978 | `org.slf4j` : `slf4j-jdk-platform-logging` | 2.0.6 |
| 381 | `io.zipkin.brave` : `brave-instrumentation-p6spy` | 5.14.1 | 979 | `org.slf4j` : `slf4j-jdk14` | 2.0.6 |
| 382 | `io.zipkin.brave` : `brave-instrumentation-rpc` | 5.14.1 | 980 | `org.slf4j` : `slf4j-log4j12` | 2.0.6 |
| 383 | `io.zipkin.brave` : `brave-instrumentation-servlet` | 5.14.1 | 981 | `org.slf4j` : `slf4j-nop` | 2.0.6 |
| 384 | `io.zipkin.brave` : `brave-instrumentation-sparkjava` | 5.14.1 | 982 | `org.slf4j` : `slf4j-reload4j` | 2.0.6 |
| 385 | `io.zipkin.brave` : `brave-instrumentation-spring-rabbit` | 5.14.1 | 983 | `org.slf4j` : `slf4j-simple` | 2.0.6 |
| 386 | `io.zipkin.brave` : `brave-instrumentation-spring-web` | 5.14.1 | 984 | `org.springframework` : `spring-aop` | 6.0.3 |
| 387 | `io.zipkin.brave` : `brave-instrumentation-spring-webmvc` | 5.14.1 | 985 | `org.springframework` : `spring-aspects` | 6.0.3 |
| 388 | `io.zipkin.brave` : `brave-instrumentation-vertx-web` | 5.14.1 | 986 | `org.springframework` : `spring-beans` | 6.0.3 |
| 389 | `io.zipkin.brave` : `brave-spring-beans` | 5.14.1 | 987 | `org.springframework` : `spring-context` | 6.0.3 |
| 390 | `io.zipkin.brave` : `brave-tests` | 5.14.1 | 988 | `org.springframework` : `spring-context-indexer` | 6.0.3 |
| 391 | `io.zipkin.proto3` : `zipkin-proto3` | 1.0.0 | 989 | `org.springframework` : `spring-context-support` | 6.0.3 |
| 392 | `io.zipkin.reporter2` : `zipkin-reporter` | 2.16.3 | 990 | `org.springframework` : `spring-core` | 6.0.3 |
| 393 | `io.zipkin.reporter2` : `zipkin-reporter-brave` | 2.16.3 | 991 | `org.springframework` : `spring-core-test` | 6.0.3 |
| 394 | `io.zipkin.reporter2` : `zipkin-reporter-metrics-micrometer` | 2.16.3 | 992 | `org.springframework` : `spring-expression` | 6.0.3 |
| 395 | `io.zipkin.reporter2` : `zipkin-reporter-spring-beans` | 2.16.3 | 993 | `org.springframework` : `spring-instrument` | 6.0.3 |
| 396 | `io.zipkin.reporter2` : `zipkin-sender-activemq-client` | 2.16.3 | 994 | `org.springframework` : `spring-jcl` | 6.0.3 |
| 397 | `io.zipkin.reporter2` : `zipkin-sender-amqp-client` | 2.16.3 | 995 | `org.springframework` : `spring-jdbc` | 6.0.3 |
| 398 | `io.zipkin.reporter2` : `zipkin-sender-kafka` | 2.16.3 | 996 | `org.springframework` : `spring-jms` | 6.0.3 |
| 399 | `io.zipkin.reporter2` : `zipkin-sender-kafka08` | 2.16.3 | 997 | `org.springframework` : `spring-messaging` | 6.0.3 |
| 400 | `io.zipkin.reporter2` : `zipkin-sender-libthrift` | 2.16.3 | 998 | `org.springframework` : `spring-orm` | 6.0.3 |
| 401 | `io.zipkin.reporter2` : `zipkin-sender-okhttp3` | 2.16.3 | 999 | `org.springframework` : `spring-oxm` | 6.0.3 |
| 402 | `io.zipkin.reporter2` : `zipkin-sender-urlconnection` | 2.16.3 | 1000 | `org.springframework` : `spring-r2dbc` | 6.0.3 |
| 403 | `io.zipkin.zipkin2` : `zipkin` | 2.23.2 | 1001 | `org.springframework` : `spring-test` | 6.0.3 |
| 404 | `jakarta.activation` : `jakarta.activation-api` | 2.1.0 | 1002 | `org.springframework` : `spring-tx` | 6.0.3 |
| 405 | `jakarta.annotation` : `jakarta.annotation-api` | 2.1.1 | 1003 | `org.springframework` : `spring-web` | 6.0.3 |
| 406 | `jakarta.jms` : `jakarta.jms-api` | 3.1.0 | 1004 | `org.springframework` : `spring-webflux` | 6.0.3 |
| 407 | `jakarta.json` : `jakarta.json-api` | 2.1.1 | 1005 | `org.springframework` : `spring-webmvc` | 6.0.3 |
| 408 | `jakarta.json.bind` : `jakarta.json.bind-api` | 3.0.0 | 1006 | `org.springframework` : `spring-websocket` | 6.0.3 |
| 409 | `jakarta.mail` : `jakarta.mail-api` | 2.1.0 | 1007 | `org.springframework.amqp` : `spring-amqp` | 3.0.0 |
| 410 | `jakarta.management.j2ee` : `jakarta.management.j2ee-api` | 1.1.4 | 1008 | `org.springframework.amqp` : `spring-rabbit` | 3.0.0 |
| 411 | `jakarta.persistence` : `jakarta.persistence-api` | 3.1.0 | 1009 | `org.springframework.amqp` : `spring-rabbit-junit` | 3.0.0 |
| 412 | `jakarta.servlet` : `jakarta.servlet-api` | 6.0.0 | 1010 | `org.springframework.amqp` : `spring-rabbit-stream` | 3.0.0 |
| 413 | `jakarta.servlet.jsp.jstl` : `jakarta.servlet.jsp.jstl-api` | 3.0.0 | 1011 | `org.springframework.amqp` : `spring-rabbit-test` | 3.0.0 |
| 414 | `jakarta.transaction` : `jakarta.transaction-api` | 2.0.1 | 1012 | `org.springframework.batch` : `spring-batch-core` | 5.0.0 |
| 415 | `jakarta.validation` : `jakarta.validation-api` | 3.0.2 | 1013 | `org.springframework.batch` : `spring-batch-infrastructure` | 5.0.0 |
| 416 | `jakarta.websocket` : `jakarta.websocket-api` | 2.1.0 | 1014 | `org.springframework.batch` : `spring-batch-integration` | 5.0.0 |
| 417 | `jakarta.websocket` : `jakarta.websocket-client-api` | 2.1.0 | 1015 | `org.springframework.batch` : `spring-batch-test` | 5.0.0 |
| 418 | `jakarta.ws.rs` : `jakarta.ws.rs-api` | 3.1.0 | 1016 | `org.springframework.boot` : `spring-boot` | 3.0.1 |
| 419 | `jakarta.xml.bind` : `jakarta.xml.bind-api` | 4.0.0 | 1017 | `org.springframework.boot` : `spring-boot-actuator` | 3.0.1 |
| 420 | `jakarta.xml.soap` : `jakarta.xml.soap-api` | 3.0.0 | 1018 | `org.springframework.boot` : `spring-boot-actuator-autoconfigure` | 3.0.1 |
| 421 | `jakarta.xml.ws` : `jakarta.xml.ws-api` | 4.0.0 | 1019 | `org.springframework.boot` : `spring-boot-autoconfigure` | 3.0.1 |
| 422 | `javax.cache` : `cache-api` | 1.1.1 | 1020 | `org.springframework.boot` : `spring-boot-autoconfigure-processor` | 3.0.1 |
| 423 | `javax.money` : `money-api` | 1.1 | 1021 | `org.springframework.boot` : `spring-boot-buildpack-platform` | 3.0.1 |
| 424 | `jaxen` : `jaxen` | 1.2.0 | 1022 | `org.springframework.boot` : `spring-boot-configuration-metadata` | 3.0.1 |
| 425 | `junit` : `junit` | 4.13.2 | 1023 | `org.springframework.boot` : `spring-boot-configuration-processor` | 3.0.1 |
| 426 | `mysql` : `mysql-connector-java` | 8.0.31 | 1024 | `org.springframework.boot` : `spring-boot-devtools` | 3.0.1 |
| 427 | `net.bytebuddy` : `byte-buddy` | 1.12.20 | 1025 | `org.springframework.boot` : `spring-boot-jarmode-layertools` | 3.0.1 |
| 428 | `net.bytebuddy` : `byte-buddy-agent` | 1.12.20 | 1026 | `org.springframework.boot` : `spring-boot-loader` | 3.0.1 |
| 429 | `net.minidev` : `json-smart` | 2.4.8 | 1027 | `org.springframework.boot` : `spring-boot-loader-tools` | 3.0.1 |
| 430 | `net.sourceforge.htmlunit` : `htmlunit` | 2.65.1 | 1028 | `org.springframework.boot` : `spring-boot-properties-migrator` | 3.0.1 |
| 431 | `net.sourceforge.jtds` : `jtds` | 1.3.1 | 1029 | `org.springframework.boot` : `spring-boot-starter` | 3.0.1 |
| 432 | `net.sourceforge.nekohtml` : `nekohtml` | 1.9.22 | 1030 | `org.springframework.boot` : `spring-boot-starter-actuator` | 3.0.1 |
| 433 | `nz.net.ultraq.thymeleaf` : `thymeleaf-layout-dialect` | 3.1.0 | 1031 | `org.springframework.boot` : `spring-boot-starter-amqp` | 3.0.1 |
| 434 | `org.apache.activemq` : `artemis-amqp-protocol` | 2.26.0 | 1032 | `org.springframework.boot` : `spring-boot-starter-aop` | 3.0.1 |
| 435 | `org.apache.activemq` : `artemis-commons` | 2.26.0 | 1033 | `org.springframework.boot` : `spring-boot-starter-artemis` | 3.0.1 |
| 436 | `org.apache.activemq` : `artemis-core-client` | 2.26.0 | 1034 | `org.springframework.boot` : `spring-boot-starter-batch` | 3.0.1 |
| 437 | `org.apache.activemq` : `artemis-jakarta-client` | 2.26.0 | 1035 | `org.springframework.boot` : `spring-boot-starter-cache` | 3.0.1 |
| 438 | `org.apache.activemq` : `artemis-jakarta-server` | 2.26.0 | 1036 | `org.springframework.boot` : `spring-boot-starter-data-cassandra` | 3.0.1 |
| 439 | `org.apache.activemq` : `artemis-jakarta-service-extensions` | 2.26.0 | 1037 | `org.springframework.boot` : `spring-boot-starter-data-cassandra-reactive` | 3.0.1 |
| 440 | `org.apache.activemq` : `artemis-jdbc-store` | 2.26.0 | 1038 | `org.springframework.boot` : `spring-boot-starter-data-couchbase` | 3.0.1 |
| 441 | `org.apache.activemq` : `artemis-journal` | 2.26.0 | 1039 | `org.springframework.boot` : `spring-boot-starter-data-couchbase-reactive` | 3.0.1 |
| 442 | `org.apache.activemq` : `artemis-quorum-api` | 2.26.0 | 1040 | `org.springframework.boot` : `spring-boot-starter-data-elasticsearch` | 3.0.1 |
| 443 | `org.apache.activemq` : `artemis-selector` | 2.26.0 | 1041 | `org.springframework.boot` : `spring-boot-starter-data-jdbc` | 3.0.1 |
| 444 | `org.apache.activemq` : `artemis-server` | 2.26.0 | 1042 | `org.springframework.boot` : `spring-boot-starter-data-jpa` | 3.0.1 |
| 445 | `org.apache.activemq` : `artemis-service-extensions` | 2.26.0 | 1043 | `org.springframework.boot` : `spring-boot-starter-data-ldap` | 3.0.1 |
| 446 | `org.apache.commons` : `commons-dbcp2` | 2.9.0 | 1044 | `org.springframework.boot` : `spring-boot-starter-data-mongodb` | 3.0.1 |
| 447 | `org.apache.commons` : `commons-lang3` | 3.12.0 | 1045 | `org.springframework.boot` : `spring-boot-starter-data-mongodb-reactive` | 3.0.1 |
| 448 | `org.apache.commons` : `commons-pool2` | 2.11.1 | 1046 | `org.springframework.boot` : `spring-boot-starter-data-neo4j` | 3.0.1 |
| 449 | `org.apache.derby` : `derby` | 10.16.1.1 | 1047 | `org.springframework.boot` : `spring-boot-starter-data-r2dbc` | 3.0.1 |
| 450 | `org.apache.derby` : `derbyclient` | 10.16.1.1 | 1048 | `org.springframework.boot` : `spring-boot-starter-data-redis` | 3.0.1 |
| 451 | `org.apache.derby` : `derbynet` | 10.16.1.1 | 1049 | `org.springframework.boot` : `spring-boot-starter-data-redis-reactive` | 3.0.1 |
| 452 | `org.apache.derby` : `derbyoptionaltools` | 10.16.1.1 | 1050 | `org.springframework.boot` : `spring-boot-starter-data-rest` | 3.0.1 |
| 453 | `org.apache.derby` : `derbyshared` | 10.16.1.1 | 1051 | `org.springframework.boot` : `spring-boot-starter-freemarker` | 3.0.1 |
| 454 | `org.apache.derby` : `derbytools` | 10.16.1.1 | 1052 | `org.springframework.boot` : `spring-boot-starter-graphql` | 3.0.1 |
| 455 | `org.apache.groovy` : `groovy` | 4.0.6 | 1053 | `org.springframework.boot` : `spring-boot-starter-groovy-templates` | 3.0.1 |
| 456 | `org.apache.groovy` : `groovy-ant` | 4.0.6 | 1054 | `org.springframework.boot` : `spring-boot-starter-hateoas` | 3.0.1 |
| 457 | `org.apache.groovy` : `groovy-astbuilder` | 4.0.6 | 1055 | `org.springframework.boot` : `spring-boot-starter-integration` | 3.0.1 |
| 458 | `org.apache.groovy` : `groovy-cli-commons` | 4.0.6 | 1056 | `org.springframework.boot` : `spring-boot-starter-jdbc` | 3.0.1 |
| 459 | `org.apache.groovy` : `groovy-cli-picocli` | 4.0.6 | 1057 | `org.springframework.boot` : `spring-boot-starter-jersey` | 3.0.1 |
| 460 | `org.apache.groovy` : `groovy-console` | 4.0.6 | 1058 | `org.springframework.boot` : `spring-boot-starter-jetty` | 3.0.1 |
| 461 | `org.apache.groovy` : `groovy-contracts` | 4.0.6 | 1059 | `org.springframework.boot` : `spring-boot-starter-jooq` | 3.0.1 |
| 462 | `org.apache.groovy` : `groovy-datetime` | 4.0.6 | 1060 | `org.springframework.boot` : `spring-boot-starter-json` | 3.0.1 |
| 463 | `org.apache.groovy` : `groovy-dateutil` | 4.0.6 | 1061 | `org.springframework.boot` : `spring-boot-starter-log4j2` | 3.0.1 |
| 464 | `org.apache.groovy` : `groovy-docgenerator` | 4.0.6 | 1062 | `org.springframework.boot` : `spring-boot-starter-logging` | 3.0.1 |
| 465 | `org.apache.groovy` : `groovy-ginq` | 4.0.6 | 1063 | `org.springframework.boot` : `spring-boot-starter-mail` | 3.0.1 |
| 466 | `org.apache.groovy` : `groovy-groovydoc` | 4.0.6 | 1064 | `org.springframework.boot` : `spring-boot-starter-mustache` | 3.0.1 |
| 467 | `org.apache.groovy` : `groovy-groovysh` | 4.0.6 | 1065 | `org.springframework.boot` : `spring-boot-starter-oauth2-client` | 3.0.1 |
| 468 | `org.apache.groovy` : `groovy-jmx` | 4.0.6 | 1066 | `org.springframework.boot` : `spring-boot-starter-oauth2-resource-server` | 3.0.1 |
| 469 | `org.apache.groovy` : `groovy-json` | 4.0.6 | 1067 | `org.springframework.boot` : `spring-boot-starter-quartz` | 3.0.1 |
| 470 | `org.apache.groovy` : `groovy-jsr223` | 4.0.6 | 1068 | `org.springframework.boot` : `spring-boot-starter-reactor-netty` | 3.0.1 |
| 471 | `org.apache.groovy` : `groovy-macro` | 4.0.6 | 1069 | `org.springframework.boot` : `spring-boot-starter-rsocket` | 3.0.1 |
| 472 | `org.apache.groovy` : `groovy-macro-library` | 4.0.6 | 1070 | `org.springframework.boot` : `spring-boot-starter-security` | 3.0.1 |
| 473 | `org.apache.groovy` : `groovy-nio` | 4.0.6 | 1071 | `org.springframework.boot` : `spring-boot-starter-test` | 3.0.1 |
| 474 | `org.apache.groovy` : `groovy-servlet` | 4.0.6 | 1072 | `org.springframework.boot` : `spring-boot-starter-thymeleaf` | 3.0.1 |
| 475 | `org.apache.groovy` : `groovy-sql` | 4.0.6 | 1073 | `org.springframework.boot` : `spring-boot-starter-tomcat` | 3.0.1 |
| 476 | `org.apache.groovy` : `groovy-swing` | 4.0.6 | 1074 | `org.springframework.boot` : `spring-boot-starter-undertow` | 3.0.1 |
| 477 | `org.apache.groovy` : `groovy-templates` | 4.0.6 | 1075 | `org.springframework.boot` : `spring-boot-starter-validation` | 3.0.1 |
| 478 | `org.apache.groovy` : `groovy-test` | 4.0.6 | 1076 | `org.springframework.boot` : `spring-boot-starter-web` | 3.0.1 |
| 479 | `org.apache.groovy` : `groovy-test-junit5` | 4.0.6 | 1077 | `org.springframework.boot` : `spring-boot-starter-web-services` | 3.0.1 |
| 480 | `org.apache.groovy` : `groovy-testng` | 4.0.6 | 1078 | `org.springframework.boot` : `spring-boot-starter-webflux` | 3.0.1 |
| 481 | `org.apache.groovy` : `groovy-toml` | 4.0.6 | 1079 | `org.springframework.boot` : `spring-boot-starter-websocket` | 3.0.1 |
| 482 | `org.apache.groovy` : `groovy-typecheckers` | 4.0.6 | 1080 | `org.springframework.boot` : `spring-boot-test` | 3.0.1 |
| 483 | `org.apache.groovy` : `groovy-xml` | 4.0.6 | 1081 | `org.springframework.boot` : `spring-boot-test-autoconfigure` | 3.0.1 |
| 484 | `org.apache.groovy` : `groovy-yaml` | 4.0.6 | 1082 | `org.springframework.data` : `spring-data-cassandra` | 4.0.0 |
| 485 | `org.apache.httpcomponents` : `fluent-hc` | 4.5.14 | 1083 | `org.springframework.data` : `spring-data-commons` | 3.0.0 |
| 486 | `org.apache.httpcomponents` : `httpasyncclient` | 4.1.5 | 1084 | `org.springframework.data` : `spring-data-couchbase` | 5.0.0 |
| 487 | `org.apache.httpcomponents` : `httpclient` | 4.5.14 | 1085 | `org.springframework.data` : `spring-data-elasticsearch` | 5.0.0 |
| 488 | `org.apache.httpcomponents` : `httpclient-cache` | 4.5.14 | 1086 | `org.springframework.data` : `spring-data-envers` | 3.0.0 |
| 489 | `org.apache.httpcomponents` : `httpclient-osgi` | 4.5.14 | 1087 | `org.springframework.data` : `spring-data-jdbc` | 3.0.0 |
| 490 | `org.apache.httpcomponents` : `httpclient-win` | 4.5.14 | 1088 | `org.springframework.data` : `spring-data-jpa` | 3.0.0 |
| 491 | `org.apache.httpcomponents` : `httpcore` | 4.4.16 | 1089 | `org.springframework.data` : `spring-data-keyvalue` | 3.0.0 |
| 492 | `org.apache.httpcomponents` : `httpcore-nio` | 4.4.16 | 1090 | `org.springframework.data` : `spring-data-ldap` | 3.0.0 |
| 493 | `org.apache.httpcomponents` : `httpmime` | 4.5.14 | 1091 | `org.springframework.data` : `spring-data-mongodb` | 4.0.0 |
| 494 | `org.apache.httpcomponents.clie` : `nt5httpclient5` | 5.1.4 | 1092 | `org.springframework.data` : `spring-data-neo4j` | 7.0.0 |
| 495 | `org.apache.httpcomponents.clie` : `nt5httpclient5-cache` | 5.1.4 | 1093 | `org.springframework.data` : `spring-data-r2dbc` | 3.0.0 |
| 496 | `org.apache.httpcomponents.clie` : `nt5httpclient5-fluent` | 5.1.4 | 1094 | `org.springframework.data` : `spring-data-redis` | 3.0.0 |
| 497 | `org.apache.httpcomponents.clie` : `nt5httpclient5-win` | 5.1.4 | 1095 | `org.springframework.data` : `spring-data-relational` | 3.0.0 |
| 498 | `org.apache.httpcomponents.core` : `httpcore5` | 5.1.5 | 1096 | `org.springframework.data` : `spring-data-rest-core` | 4.0.0 |
| 499 | `org.apache.httpcomponents.core` : `httpcore5-h2` | 5.1.5 | 1097 | `org.springframework.data` : `spring-data-rest-hal-explorer` | 4.0.0 |
| 500 | `org.apache.httpcomponents.core` : `httpcore5-reactive` | 5.1.5 | 1098 | `org.springframework.data` : `spring-data-rest-webmvc` | 4.0.0 |
| 501 | `org.apache.kafka` : `connect` | 3.3.1 | 1099 | `org.springframework.graphql` : `spring-graphql` | 1.1.1 |
| 502 | `org.apache.kafka` : `connect-api` | 3.3.1 | 1100 | `org.springframework.graphql` : `spring-graphql-test` | 1.1.1 |
| 503 | `org.apache.kafka` : `connect-basic-auth-extension` | 3.3.1 | 1101 | `org.springframework.hateoas` : `spring-hateoas` | 2.0.0 |
| 504 | `org.apache.kafka` : `connect-file` | 3.3.1 | 1102 | `org.springframework.integratio` : `nspring-integration-amqp` | 6.0.1 |
| 505 | `org.apache.kafka` : `connect-json` | 3.3.1 | 1103 | `org.springframework.integratio` : `nspring-integration-camel` | 6.0.1 |
| 506 | `org.apache.kafka` : `connect-mirror` | 3.3.1 | 1104 | `org.springframework.integratio` : `nspring-integration-cassandra` | 6.0.1 |
| 507 | `org.apache.kafka` : `connect-mirror-client` | 3.3.1 | 1105 | `org.springframework.integratio` : `nspring-integration-core` | 6.0.1 |
| 508 | `org.apache.kafka` : `connect-runtime` | 3.3.1 | 1106 | `org.springframework.integratio` : `nspring-integration-event` | 6.0.1 |
| 509 | `org.apache.kafka` : `connect-transforms` | 3.3.1 | 1107 | `org.springframework.integratio` : `nspring-integration-feed` | 6.0.1 |
| 510 | `org.apache.kafka` : `generator` | 3.3.1 | 1108 | `org.springframework.integratio` : `nspring-integration-file` | 6.0.1 |
| 511 | `org.apache.kafka` : `kafka-clients` | 3.3.1 | 1109 | `org.springframework.integratio` : `nspring-integration-ftp` | 6.0.1 |
| 512 | `org.apache.kafka` : `kafka-log4j-appender` | 3.3.1 | 1110 | `org.springframework.integratio` : `nspring-integration-graphql` | 6.0.1 |
| 513 | `org.apache.kafka` : `kafka-metadata` | 3.3.1 | 1111 | `org.springframework.integratio` : `nspring-integration-groovy` | 6.0.1 |
| 514 | `org.apache.kafka` : `kafka-raft` | 3.3.1 | 1112 | `org.springframework.integratio` : `nspring-integration-hazelcast` | 6.0.1 |
| 515 | `org.apache.kafka` : `kafka-server-common` | 3.3.1 | 1113 | `org.springframework.integratio` : `nspring-integration-http` | 6.0.1 |
| 516 | `org.apache.kafka` : `kafka-shell` | 3.3.1 | 1114 | `org.springframework.integratio` : `nspring-integration-ip` | 6.0.1 |
| 517 | `org.apache.kafka` : `kafka-storage` | 3.3.1 | 1115 | `org.springframework.integratio` : `nspring-integration-jdbc` | 6.0.1 |
| 518 | `org.apache.kafka` : `kafka-storage-api` | 3.3.1 | 1116 | `org.springframework.integratio` : `nspring-integration-jms` | 6.0.1 |
| 519 | `org.apache.kafka` : `kafka-streams` | 3.3.1 | 1117 | `org.springframework.integratio` : `nspring-integration-jmx` | 6.0.1 |
| 520 | `org.apache.kafka` : `kafka-streams-scala_2.12` | 3.3.1 | 1118 | `org.springframework.integratio` : `nspring-integration-jpa` | 6.0.1 |
| 521 | `org.apache.kafka` : `kafka-streams-scala_2.13` | 3.3.1 | 1119 | `org.springframework.integratio` : `nspring-integration-kafka` | 6.0.1 |
| 522 | `org.apache.kafka` : `kafka-streams-test-utils` | 3.3.1 | 1120 | `org.springframework.integratio` : `nspring-integration-mail` | 6.0.1 |
| 523 | `org.apache.kafka` : `kafka-tools` | 3.3.1 | 1121 | `org.springframework.integratio` : `nspring-integration-mongodb` | 6.0.1 |
| 524 | `org.apache.kafka` : `kafka_2.12` | 3.3.1 | 1122 | `org.springframework.integratio` : `nspring-integration-mqtt` | 6.0.1 |
| 525 | `org.apache.kafka` : `kafka_2.13` | 3.3.1 | 1123 | `org.springframework.integratio` : `nspring-integration-r2dbc` | 6.0.1 |
| 526 | `org.apache.kafka` : `trogdor` | 3.3.1 | 1124 | `org.springframework.integratio` : `nspring-integration-redis` | 6.0.1 |
| 527 | `org.apache.logging.log4j` : `log4j-1.2-api` | 2.19.0 | 1125 | `org.springframework.integratio` : `nspring-integration-rsocket` | 6.0.1 |
| 528 | `org.apache.logging.log4j` : `log4j-api` | 2.19.0 | 1126 | `org.springframework.integratio` : `nspring-integration-scripting` | 6.0.1 |
| 529 | `org.apache.logging.log4j` : `log4j-appserver` | 2.19.0 | 1127 | `org.springframework.integratio` : `nspring-integration-security` | 6.0.1 |
| 530 | `org.apache.logging.log4j` : `log4j-cassandra` | 2.19.0 | 1128 | `org.springframework.integratio` : `nspring-integration-sftp` | 6.0.1 |
| 531 | `org.apache.logging.log4j` : `log4j-core` | 2.19.0 | 1129 | `org.springframework.integratio` : `nspring-integration-smb` | 6.0.1 |
| 532 | `org.apache.logging.log4j` : `log4j-couchdb` | 2.19.0 | 1130 | `org.springframework.integratio` : `nspring-integration-stomp` | 6.0.1 |
| 533 | `org.apache.logging.log4j` : `log4j-docker` | 2.19.0 | 1131 | `org.springframework.integratio` : `nspring-integration-stream` | 6.0.1 |
| 534 | `org.apache.logging.log4j` : `log4j-flume-ng` | 2.19.0 | 1132 | `org.springframework.integratio` : `nspring-integration-syslog` | 6.0.1 |
| 535 | `org.apache.logging.log4j` : `log4j-iostreams` | 2.19.0 | 1133 | `org.springframework.integratio` : `nspring-integration-test` | 6.0.1 |
| 536 | `org.apache.logging.log4j` : `log4j-jakarta-smtp` | 2.19.0 | 1134 | `org.springframework.integratio` : `nspring-integration-test-support` | 6.0.1 |
| 537 | `org.apache.logging.log4j` : `log4j-jakarta-web` | 2.19.0 | 1135 | `org.springframework.integratio` : `nspring-integration-webflux` | 6.0.1 |
| 538 | `org.apache.logging.log4j` : `log4j-jcl` | 2.19.0 | 1136 | `org.springframework.integratio` : `nspring-integration-websocket` | 6.0.1 |
| 539 | `org.apache.logging.log4j` : `log4j-jmx-gui` | 2.19.0 | 1137 | `org.springframework.integratio` : `nspring-integration-ws` | 6.0.1 |
| 540 | `org.apache.logging.log4j` : `log4j-jpa` | 2.19.0 | 1138 | `org.springframework.integratio` : `nspring-integration-xml` | 6.0.1 |
| 541 | `org.apache.logging.log4j` : `log4j-jpl` | 2.19.0 | 1139 | `org.springframework.integratio` : `nspring-integration-xmpp` | 6.0.1 |
| 542 | `org.apache.logging.log4j` : `log4j-jul` | 2.19.0 | 1140 | `org.springframework.integratio` : `nspring-integration-zeromq` | 6.0.1 |
| 543 | `org.apache.logging.log4j` : `log4j-kubernetes` | 2.19.0 | 1141 | `org.springframework.integratio` : `nspring-integration-zookeeper` | 6.0.1 |
| 544 | `org.apache.logging.log4j` : `log4j-layout-template-json` | 2.19.0 | 1142 | `org.springframework.kafka` : `spring-kafka` | 3.0.1 |
| 545 | `org.apache.logging.log4j` : `log4j-liquibase` | 2.19.0 | 1143 | `org.springframework.kafka` : `spring-kafka-test` | 3.0.1 |
| 546 | `org.apache.logging.log4j` : `log4j-mongodb3` | 2.19.0 | 1144 | `org.springframework.ldap` : `spring-ldap-core` | 3.0.0 |
| 547 | `org.apache.logging.log4j` : `log4j-mongodb4` | 2.19.0 | 1145 | `org.springframework.ldap` : `spring-ldap-core-tiger` | 3.0.0 |
| 548 | `org.apache.logging.log4j` : `log4j-slf4j-impl` | 2.19.0 | 1146 | `org.springframework.ldap` : `spring-ldap-ldif-core` | 3.0.0 |
| 549 | `org.apache.logging.log4j` : `log4j-slf4j2-impl` | 2.19.0 | 1147 | `org.springframework.ldap` : `spring-ldap-odm` | 3.0.0 |
| 550 | `org.apache.logging.log4j` : `log4j-spring-boot` | 2.19.0 | 1148 | `org.springframework.ldap` : `spring-ldap-test` | 3.0.0 |
| 551 | `org.apache.logging.log4j` : `log4j-spring-cloud-config-client` | 2.19.0 | 1149 | `org.springframework.restdocs` : `spring-restdocs-asciidoctor` | 3.0.0 |
| 552 | `org.apache.logging.log4j` : `log4j-taglib` | 2.19.0 | 1150 | `org.springframework.restdocs` : `spring-restdocs-core` | 3.0.0 |
| 553 | `org.apache.logging.log4j` : `log4j-to-jul` | 2.19.0 | 1151 | `org.springframework.restdocs` : `spring-restdocs-mockmvc` | 3.0.0 |
| 554 | `org.apache.logging.log4j` : `log4j-to-slf4j` | 2.19.0 | 1152 | `org.springframework.restdocs` : `spring-restdocs-restassured` | 3.0.0 |
| 555 | `org.apache.logging.log4j` : `log4j-web` | 2.19.0 | 1153 | `org.springframework.restdocs` : `spring-restdocs-webtestclient` | 3.0.0 |
| 556 | `org.apache.tomcat` : `tomcat-annotations-api` | 10.1.4 | 1154 | `org.springframework.retry` : `spring-retry` | 2.0.0 |
| 557 | `org.apache.tomcat` : `tomcat-jdbc` | 10.1.4 | 1155 | `org.springframework.security` : `spring-security-acl` | 6.0.1 |
| 558 | `org.apache.tomcat` : `tomcat-jsp-api` | 10.1.4 | 1156 | `org.springframework.security` : `spring-security-aspects` | 6.0.1 |
| 559 | `org.apache.tomcat.embed` : `tomcat-embed-core` | 10.1.4 | 1157 | `org.springframework.security` : `spring-security-config` | 6.0.1 |
| 560 | `org.apache.tomcat.embed` : `tomcat-embed-el` | 10.1.4 | 1158 | `org.springframework.security` : `spring-security-core` | 6.0.1 |
| 561 | `org.apache.tomcat.embed` : `tomcat-embed-jasper` | 10.1.4 | 1159 | `org.springframework.security` : `spring-security-crypto` | 6.0.1 |
| 562 | `org.apache.tomcat.embed` : `tomcat-embed-websocket` | 10.1.4 | 1160 | `org.springframework.security` : `spring-security-data` | 6.0.1 |
| 563 | `org.aspectj` : `aspectjrt` | 1.9.19 | 1161 | `org.springframework.security` : `spring-security-ldap` | 6.0.1 |
| 564 | `org.aspectj` : `aspectjtools` | 1.9.19 | 1162 | `org.springframework.security` : `spring-security-messaging` | 6.0.1 |
| 565 | `org.aspectj` : `aspectjweaver` | 1.9.19 | 1163 | `org.springframework.security` : `spring-security-oauth2-client` | 6.0.1 |
| 566 | `org.assertj` : `assertj-core` | 3.23.1 | 1164 | `org.springframework.security` : `spring-security-oauth2-core` | 6.0.1 |
| 567 | `org.awaitility` : `awaitility` | 4.2.0 | 1165 | `org.springframework.security` : `spring-security-oauth2-jose` | 6.0.1 |
| 568 | `org.awaitility` : `awaitility-groovy` | 4.2.0 | 1166 | `org.springframework.security` : `spring-security-oauth2-resource-server` | 6.0.1 |
| 569 | `org.awaitility` : `awaitility-kotlin` | 4.2.0 | 1167 | `org.springframework.security` : `spring-security-rsocket` | 6.0.1 |
| 570 | `org.awaitility` : `awaitility-scala` | 4.2.0 | 1168 | `org.springframework.security` : `spring-security-saml2-service-provider` | 6.0.1 |
| 571 | `org.cache2k` : `cache2k-api` | 2.6.1.Final | 1169 | `org.springframework.security` : `spring-security-taglibs` | 6.0.1 |
| 572 | `org.cache2k` : `cache2k-config` | 2.6.1.Final | 1170 | `org.springframework.security` : `spring-security-test` | 6.0.1 |
| 573 | `org.cache2k` : `cache2k-core` | 2.6.1.Final | 1171 | `org.springframework.security` : `spring-security-web` | 6.0.1 |
| 574 | `org.cache2k` : `cache2k-jcache` | 2.6.1.Final | 1172 | `org.springframework.session` : `spring-session-core` | 3.0.0 |
| 575 | `org.cache2k` : `cache2k-micrometer` | 2.6.1.Final | 1173 | `org.springframework.session` : `spring-session-data-mongodb` | 3.0.0 |
| 576 | `org.cache2k` : `cache2k-spring` | 2.6.1.Final | 1174 | `org.springframework.session` : `spring-session-data-redis` | 3.0.0 |
| 577 | `org.codehaus.janino` : `commons-compiler` | 3.1.9 | 1175 | `org.springframework.session` : `spring-session-hazelcast` | 3.0.0 |
| 578 | `org.codehaus.janino` : `commons-compiler-jdk` | 3.1.9 | 1176 | `org.springframework.session` : `spring-session-jdbc` | 3.0.0 |
| 579 | `org.codehaus.janino` : `janino` | 3.1.9 | 1177 | `org.springframework.ws` : `spring-ws-core` | 4.0.0 |
| 580 | `org.eclipse` : `yasson` | 3.0.2 | 1178 | `org.springframework.ws` : `spring-ws-security` | 4.0.0 |
| 581 | `org.eclipse.angus` : `angus-activation` | 1.0.0 | 1179 | `org.springframework.ws` : `spring-ws-support` | 4.0.0 |
| 582 | `org.eclipse.angus` : `angus-core` | 1.0.0 | 1180 | `org.springframework.ws` : `spring-ws-test` | 4.0.0 |
| 583 | `org.eclipse.angus` : `angus-dsn` | 1.0.0 | 1181 | `org.springframework.ws` : `spring-xml` | 4.0.0 |
| 584 | `org.eclipse.angus` : `angus-gimap` | 1.0.0 | 1182 | `org.thymeleaf` : `thymeleaf` | 3.1.1.RELEASE |
| 585 | `org.eclipse.angus` : `angus-imap` | 1.0.0 | 1183 | `org.thymeleaf` : `thymeleaf-spring6` | 3.1.1.RELEASE |
| 586 | `org.eclipse.angus` : `angus-mail` | 1.0.0 | 1184 | `org.thymeleaf.extras` : `thymeleaf-extras-springsecurity6` | 3.1.1.RELEASE |
| 587 | `org.eclipse.angus` : `jakarta.mail` | 1.0.0 | 1185 | `org.webjars` : `webjars-locator-core` | 0.52 |
| 588 | `org.eclipse.angus` : `logging-mailhandler` | 1.0.0 | 1186 | `org.xerial` : `sqlite-jdbc` | 3.39.4.1 |
| 589 | `org.eclipse.angus` : `pop3` | 1.0.0 | 1187 | `org.xmlunit` : `xmlunit-assertj` | 2.9.0 |
| 590 | `org.eclipse.angus` : `smtp` | 1.0.0 | 1188 | `org.xmlunit` : `xmlunit-assertj3` | 2.9.0 |
| 591 | `org.eclipse.jetty` : `apache-jsp` | 11.0.13 | 1189 | `org.xmlunit` : `xmlunit-core` | 2.9.0 |
| 592 | `org.eclipse.jetty` : `glassfish-jstl` | 11.0.13 | 1190 | `org.xmlunit` : `xmlunit-jakarta-jaxb-impl` | 2.9.0 |
| 593 | `org.eclipse.jetty` : `infinispan-common` | 11.0.13 | 1191 | `org.xmlunit` : `xmlunit-legacy` | 2.9.0 |
| 594 | `org.eclipse.jetty` : `infinispan-embedded-query` | 11.0.13 | 1192 | `org.xmlunit` : `xmlunit-matchers` | 2.9.0 |
| 595 | `org.eclipse.jetty` : `infinispan-remote-query` | 11.0.13 | 1193 | `org.xmlunit` : `xmlunit-placeholders` | 2.9.0 |
| 596 | `org.eclipse.jetty` : `jetty-alpn-client` | 11.0.13 | 1194 | `org.yaml` : `snakeyaml` | 1.33 |
| 597 | `org.eclipse.jetty` : `jetty-alpn-conscrypt-client` | 11.0.13 | 1195 | `redis.clients` : `jedis` | 4.3.1 |
| 598 | `org.eclipse.jetty` : `jetty-alpn-conscrypt-server` | 11.0.13 | 1196 | `wsdl4j` : `wsdl4j` | 1.6.3 |

> [!warning] 抽取口径
> 表格由语料（PDF 文本层）解析生成，已剔除分页表头与折行；原文在附录开头写"**1194 条**"，本表实际解析出 **1196 条**（差异来自原文计数口径与折行合并），以本表逐条坐标为准。
> 版本号中的 `Final` / `RELEASE` / `jre17` 等后缀为原文原样，不要随意省略。

### F.2 Version Properties（p872）

> [!abstract] 怎么覆盖受管版本
> `spring-boot-dependencies` 里每个受管依赖都有一个对应的 **`*.version` 属性**。在自己的构建里**覆盖这个属性**即可换版本（做法见第 17 章 Build Tool Plugins）。
> 原文建议：完整列表请直接看 `spring-boot-dependencies` 的 `build.gradle`。

**完整映射表（Library → Version Property，PDF p872–877，印页 851–856）**：

| Library | Version Property | Library | Version Property |
|---|---|---|---|
| Angus Mail | `angus-mail.version` | Artemis | `artemis.version` |
| AspectJ | `aspectj.version` | AssertJ | `assertj.version` |
| Awaitility | `awaitility.version` | Brave | `brave.version` |
| Build Helper Maven Plugin | `build-helper-maven-plugin.version` | Byte Buddy | `byte-buddy.version` |
| cache2k | `cache2k.version` | Caffeine | `caffeine.version` |
| Cassandra Driver | `cassandra-driver.version` | Classmate | `classmate.version` |
| Commons Codec | `commons-codec.version` | Commons DBCP2 | `commons-dbcp2.version` |
| Commons Lang3 | `commons-lang3.version` | Commons Pool | `commons-pool.version` |
| Commons Pool2 | `commons-pool2.version` | Couchbase Client | `couchbase-client.version` |
| DB2 JDBC | `db2-jdbc.version` | Dependency Management Plugin | `dependency-management-plugin.version` |
| Derby | `derby.version` | Dropwizard Metrics | `dropwizard-metrics.version` |
| Ehcache3 | `ehcache3.version` | Elasticsearch Client | `elasticsearch-client.version` |
| Flyway | `flyway.version` | FreeMarker | `freemarker.version` |
| Git Commit ID Plugin | `git-commit-id-plugin.version` | Glassfish JAXB | `glassfish-jaxb.version` |
| Glassfish JSTL | `glassfish-jstl.version` | GraphQL Java | `graphql-java.version` |
| Groovy | `groovy.version` | Gson | `gson.version` |
| H2 | `h2.version` | Hamcrest | `hamcrest.version` |
| Hazelcast | `hazelcast.version` | Hibernate | `hibernate.version` |
| Hibernate Validator | `hibernate-validator.version` | HikariCP | `hikaricp.version` |
| HSQLDB | `hsqldb.version` | HtmlUnit | `htmlunit.version` |
| HttpAsyncClient | `httpasyncclient.version` | HttpClient | `httpclient.version` |
| HttpClient5 | `httpclient5.version` | HttpCore | `httpcore.version` |
| HttpCore5 | `httpcore5.version` | Infinispan | `infinispan.version` |
| InfluxDB Java | `influxdb-java.version` | Jackson Bom | `jackson-bom.version` |
| Jakarta Activation | `jakarta-activation.version` | Jakarta Annotation | `jakarta-annotation.version` |
| Jakarta JMS | `jakarta-jms.version` | Jakarta Json | `jakarta-json.version` |
| Jakarta Json Bind | `jakarta-json-bind.version` | Jakarta Mail | `jakarta-mail.version` |
| Jakarta Management | `jakarta-management.version` | Jakarta Persistence | `jakarta-persistence.version` |
| Jakarta Servlet | `jakarta-servlet.version` | Jakarta Servlet JSP JSTL | `jakarta-servlet-jsp-jstl.version` |
| Jakarta Transaction | `jakarta-transaction.version` | Jakarta Validation | `jakarta-validation.version` |
| Jakarta WebSocket | `jakarta-websocket.version` | Jakarta WS RS | `jakarta-ws-rs.version` |
| Jakarta XML Bind | `jakarta-xml-bind.version` | Jakarta XML SOAP | `jakarta-xml-soap.version` |
| Jakarta XML WS | `jakarta-xml-ws.version` | Janino | `janino.version` |
| Javax Cache | `javax-cache.version` | Javax Money | `javax-money.version` |
| Jaxen | `jaxen.version` | Jaybird | `jaybird.version` |
| JBoss Logging | `jboss-logging.version` | JDOM2 | `jdom2.version` |
| Jedis | `jedis.version` | Jersey | `jersey.version` |
| Jetty | `jetty.version` | Jetty Reactive HTTPClient | `jetty-reactive-httpclient.version` |
| JMustache | `jmustache.version` | jOOQ | `jooq.version` |
| Json Path | `json-path.version` | Json-smart | `json-smart.version` |
| JsonAssert | `jsonassert.version` | JTDS | `jtds.version` |
| JUnit | `junit.version` | JUnit Jupiter | `junit-jupiter.version` |
| Kafka | `kafka.version` | Kotlin | `kotlin.version` |
| Kotlin Coroutines | `kotlin-coroutines.version` | Lettuce | `lettuce.version` |
| Liquibase | `liquibase.version` | Log4j2 | `log4j2.version` |
| Logback | `logback.version` | Lombok | `lombok.version` |
| MariaDB | `mariadb.version` | Maven 系列插件 | `maven-antrun-plugin.version`、`maven-assembly-plugin.version`、`maven-clean-plugin.version`、`maven-compiler-plugin.version`、`maven-dependency-plugin.version`、`maven-deploy-plugin.version`、`maven-enforcer-plugin.version`、`maven-failsafe-plugin.version`、`maven-help-plugin.version`、`maven-install-plugin.version`、`maven-invoker-plugin.version`、`maven-jar-plugin.version`、`maven-javadoc-plugin.version`、`maven-resources-plugin.version`、`maven-shade-plugin.version`、`maven-source-plugin.version`、`maven-surefire-plugin.version`、`maven-war-plugin.version` |
| Micrometer | `micrometer.version` | Micrometer Tracing | `micrometer-tracing.version` |
| Mockito | `mockito.version` | MongoDB | `mongodb.version` |
| MSSQL JDBC | `mssql-jdbc.version` | MySQL | `mysql.version` |
| Native Build Tools Plugin | `native-build-tools-plugin.version` | NekoHTML | `nekohtml.version` |
| Neo4j Java Driver | `neo4j-java-driver.version` | Netty | `netty.version` |
| OkHttp | `okhttp.version` | OpenTelemetry | `opentelemetry.version` |
| Oracle Database | `oracle-database.version` | Oracle R2DBC | `oracle-r2dbc.version` |
| Pooled JMS | `pooled-jms.version` | Postgresql | `postgresql.version` |
| Prometheus Client | `prometheus-client.version` | Quartz | `quartz.version` |
| QueryDSL | `querydsl.version` | R2DBC H2 | `r2dbc-h2.version` |
| R2DBC Pool | `r2dbc-pool.version` | R2DBC Postgresql | `r2dbc-postgresql.version` |
| R2DBC Proxy | `r2dbc-proxy.version` | R2DBC SPI | `r2dbc-spi.version` |
| Rabbit AMQP Client | `rabbit-amqp-client.version` | Rabbit Stream Client | `rabbit-stream-client.version` |
| Reactive Streams | `reactive-streams.version` | Reactor Bom | `reactor-bom.version` |
| REST Assured | `rest-assured.version` | RSocket | `rsocket.version` |
| RxJava3 | `rxjava3.version` | SAAJ Impl | `saaj-impl.version` |
| Selenium | `selenium.version` | Selenium HtmlUnit | `selenium-htmlunit.version` |
| SendGrid | `sendgrid.version` | SLF4J | `slf4j.version` |
| SnakeYAML | `snakeyaml.version` | Spring AMQP | `spring-amqp.version` |
| Spring Batch | `spring-batch.version` | Spring Data Bom | `spring-data-bom.version` |
| Spring Framework | `spring-framework.version` | Spring GraphQL | `spring-graphql.version` |
| Spring HATEOAS | `spring-hateoas.version` | Spring Integration | `spring-integration.version` |
| Spring Kafka | `spring-kafka.version` | Spring LDAP | `spring-ldap.version` |
| Spring RESTDocs | `spring-restdocs.version` | Spring Retry | `spring-retry.version` |
| Spring Security | `spring-security.version` | Spring Session | `spring-session.version` |
| Spring WS | `spring-ws.version` | SQLite JDBC | `sqlite-jdbc.version` |
| Thymeleaf | `thymeleaf.version` | Thymeleaf Extras Data Attribute | `thymeleaf-extras-data-attribute.version` |
| Thymeleaf Extras SpringSecurity | `thymeleaf-extras-springsecurity.version` | Thymeleaf Layout Dialect | `thymeleaf-layout-dialect.version` |
| Tomcat | `tomcat.version` | UnboundID LDAPSDK | `unboundid-ldapsdk.version` |
| Undertow | `undertow.version` | Versions Maven Plugin | `versions-maven-plugin.version` |
| WebJars Locator Core | `webjars-locator-core.version` | WSDL4j | `wsdl4j.version` |
| XML Maven Plugin | `xml-maven-plugin.version` | XmlUnit2 | `xmlunit2.version` |
| Yasson | `yasson.version` | | |

> [!tip] 最常用的三个覆盖
> ```xml
> <properties>
>     <spring-framework.version>6.0.4</spring-framework.version>
>     <hibernate.version>6.1.7.Final</hibernate.version>
>     <jackson-bom.version>2.14.2</jackson-bom.version>
> </properties>
> ```
> 覆盖 `*.version` 属性是**唯一官方推荐**的换版本方式；直接在 `<dependency>` 里写死版本号会绕过依赖管理，容易引出传递依赖版本错配。

> [!info] 建议复习原书图表：第 833 页 - 附录 E.2 嵌套 jar 偏移示意图
> 一张图讲清 Spring Boot fat jar 的核心技巧：把嵌套 jar 的条目映射成**外层 jar 的物理偏移**，靠 seek 直接读取，因此无需解包、无需全量入内存。
## 复习检查清单

> [!question] 自测：能答上来才算真懂（建议遮住右边，只念左边的问题）
> 1. **起步与升级**：Spring Boot 3.0 的基线要求是什么？（Java 17+、Jakarta EE 9+、`javax.*` → `jakarta.*`）升级 2.x 应用时最常撞的三件事是什么？
> 2. **构建**：Maven / Gradle / Ant 三种方式引入 Spring Boot 的最小差异是什么？`<parent>` vs `spring-boot-dependencies` 的 import scope 各自适用什么场景？
> 3. **Starter**：starter 本体到底含不含代码？它的作用是什么？（只做依赖聚合 + 触发 **自动配置**）
> 4. **自动配置**：`@SpringBootApplication` 是哪三个注解的合成？自动配置生效的**四个条件维度**（classpath / bean 缺失 / 属性 / profile）你能各举一例吗？如何查看"到底生效了哪些"？（`--debug`、`conditions` 端点、附录 C）
> 5. **外部化配置**：17 种配置源的**优先级顺序**，你能说出前五名吗？（命令行参数 > `SPRING_APPLICATION_JSON` > Servlet 参数 > JNDI > Java System properties …）
> 6. **配置绑定**：`@ConfigurationProperties` vs `@Value` 各自适用什么场景？relaxed binding 的四种书写形式？`spring-boot-configuration-processor` 是干嘛的？（附录 B）
> 7. **Profile**：`spring.profiles.active` / `include` / `group` 三者的区别？profile-specific 文件与 `spring.config.activate.on-profile` 文档块怎么选？
> 8. **日志**：默认日志级别是什么？`logging.level.*` 与内置日志组（`sql`、`web`）怎么用？`logging.file.name` 与 `logging.file.path` 只设一个时行为有什么不同？
> 9. **Web**：`spring.mvc.*` / `spring.web.*` / `spring.webflux.*` 三组属性的边界在哪？如何换掉内嵌容器、如何开启 HTTP/2、如何做优雅停机？
> 10. **数据访问**：`spring.datasource.url` 不写时内嵌库如何自举？`spring.jpa.hibernate.ddl-auto` 在内嵌/非内嵌库下的默认值分别是什么？`open-in-view` 为什么要显式关掉？
> 11. **数据库初始化**：`spring.sql.init.mode=embedded` 的含义？JPA / Hibernate / `schema.sql` / Flyway / Liquibase 五者的**执行顺序**与推荐组合？
> 12. **NoSQL 与消息**：各模块的自动配置触发条件是什么（classpath 上有 client 即可）？Kafka 的 `spring.kafka.*` 与原生配置名的对应关系？
> 13. **Actuator**：`management.endpoints.web.exposure.include` 默认值是什么？如何把管理端口与业务端口分离？K8s 的三个探针端点分别是什么？（`/actuator/health/liveness`、`/readyz` 或 `readiness`、`startup`）
> 14. **可观测性**：Micrometer + Micrometer Tracing 的分工？`management.tracing.sampling.probability` 默认值？自定义指标与 `MeterFilter` 怎么用？
> 15. **容器镜像**：`layers.idx` 把 fat jar 分成几层？为什么分层能加速镜像构建？`jarmode=layertools` 的 `extract` 做什么？
> 16. **GraalVM Native Image**：closed-world 假设带来哪三类限制？AOT 阶段生成哪三种产物？`RuntimeHints` 与 tracing agent 的分工？
> 17. **可执行 Jar**：`BOOT-INF/classes` + `BOOT-INF/lib` 的结构？`Main-Class` 与 `Start-Class` 分别放什么？为什么嵌套 jar 必须用 `ZipEntry.STORED`？
> 18. **依赖管理**：为什么要通过 `*.version` 属性而不是直接写死版本号来升级依赖？（附录 F.2）
> 19. **监控系统选型**：十几个 Micrometer registry 里，哪些是**周期性推送**、哪些默认发**本机**？Dynatrace v1 / v2 两个 ingest API 的切换条件是什么？（`v1` 命名空间里设了 `device-id` 就走 v1）
> 20. **指标分类**：`jvm.` / `system.` / `http.server.requests` / `http.client.requests` / `cache.` / `jdbc.connections.` 各由谁产出？Tomcat 与 Hibernate 的指标**各需要什么前置开关**？
> 21. **追踪依赖组合**：`micrometer-tracing-bridge-otel` 与 `micrometer-tracing-bridge-brave` 二选一之后，上报 Zipkin / Wavefront 各自还要加哪个坐标？非 MVC / WebFlux 项目额外缺什么？
> 22. **缓存提供者**：九种 provider 的**探测顺序**是什么？为什么自己定义了 `Cache` bean 就轮不到 Caffeine？（Generic 排第一）
> 23. **HTTP/2**：四种内嵌服务器开 `h2` / `h2c` 各需要什么额外依赖？JDK 8 上的 Tomcat 缺 libtcnative 时那条 ERROR 是致命的吗？
> 24. **可执行 jar 索引**：`classpath.idx` 与 `layers.idx` 各自解决什么问题？「YAML 兼容语法但不用 YAML 解析」这个坑意味着什么？
> 25. **附录 C 的用法**：想确认"某个功能到底有没有官方自动配置"，第一步查什么？（附录 C 的两个模块清单：142 + 111 个类）为什么它不如 conditions report 准？
> 26. **附录 F.1**：为什么不写版本号的依赖能用？想升级某个受管依赖，正确姿势是什么？（覆盖 `*.version` 属性，而非在 `dependencyManagement` 里锁死版本）
> 27. **Server 属性**：`server.max-http-request-header-size` 与 `server.servlet.session.timeout` 的默认值？`server.shutdown=graceful` 配谁生效？Jetty 与 Tomcat 的表单 POST 上限写法有什么差别？

> [!tip] 复习顺序建议
> 第一遍只过「起步 → 核心特性 → Web → 数据」；第二遍攻「Actuator → 部署 → Native」；第三遍把附录 A/B/C/D/E/F 当**字典**用，遇到具体问题时再翻。

## 相关笔记

- [[Spring Boot]] —— 本笔记的主线：自动配置、Starter、外部化配置三件套
- **自动配置** —— `@ConditionalOn*` 体系、conditions report、自定义自动配置
- **Starter** —— 官方 starter 清单与自定义 starter 的写法
- **外部化配置** —— 配置源优先级、relaxed binding、类型安全绑定
- **SpringApplication** —— 启动流程、监听器、banner、失败分析器
- **Profile** —— 环境隔离与 profile-specific 配置
- **Actuator** —— 生产级监控端点、健康探针、指标与追踪
- **Spring MVC** —— Servlet 栈 Web 开发，与 `spring.mvc.*` 配置对照
- **DataSource** —— 数据源与连接池（HikariCP）配置
- **HikariCP** —— 默认连接池及其关键参数
- [[缓存]] —— `spring.cache.*` 与九种缓存提供者
- **GraalVM** —— Native Image、AOT 与 closed-world 限制
- **可执行 Jar** —— `spring-boot-loader`、nested jars、`layers.idx`
- **测试切片** —— `@…Test` 注解与它导入的自动配置（附录 D）
- **依赖管理** —— `*.version` 属性覆盖与版本兼容矩阵（附录 F）

---

> [!note] 笔记完整性说明
> 本篇覆盖 Spring Boot Reference Documentation **3.0.1** 的**全部内容**：正文第 1–18 章 + 附录 A–F（PDF 共 877 页）。
> - **目录覆盖率**：原书目录 **795** 条（PDF 文本抽取）已**逐条对应到笔记标题**，无折叠、无跳节；笔记实际标题数更多，多出的是正文内的细化条目。
> - 本轮补写的重点：把原先以「粗体段落 / 表格行」形式折叠的小节**提升为正式标题**，并为真缺的小节按语料原文补齐 —— 15.2.2 / 15.2.3 / 15.3.2 的 Using Maven·Using Gradle、15.4.3 Launch the Application Directly、13.7.2 各监控系统、13.7.3 各类指标、13.8.1 四种追踪依赖组合、11.1.1 Generic / None、18.3.8 四种服务器 HTTP/2、18.3.10 两种 Servlet 注册方式、附录 E 的 Classpath/Layer Index 与 Launcher Manifest 等。
> - 语料中的 `<<<PAGE n>>>` 标记是 PDF 物理页码，**印页 = PDF 页码 − 21**，标题中的页码一律为 PDF 页码。
> - 附录 A 为 127 页的自动生成属性总表（约 2300 条），本笔记做**分组索引 + 高频速查**，并对**短分组做了原文逐条补全**：A.2（含 Redis 5 条）、A.3（含 SendGrid）、A.4（Gson 11 条）、A.6（Atomikos 28 条）、A.11（SSL / Jetty / Netty / Tomcat 访问日志）、A.12（JWT + Opaque Token）、A.13（RSocket TLS 19 条）、A.16（仅 2 条，已核实）。超长分组（A.5 Data 277 条、A.8 Integration 276 条、A.14 Actuator 342 条、A.11 Server 153 条）仍为速查，未逐条抄录。
> - 附录 C 已补齐**两个模块的完整字母序类名清单**（`spring-boot-autoconfigure` 142 个 + `spring-boot-actuator-autoconfigure` 111 个），可与按主题归类的表互为索引。
> - 附录 F.1 已收录**全量受管坐标 1196 条**（190 个 Group，按 Group ID 字母序），另有一张高频版本快照表用于记忆。
> - 已如实标注的原文问题：Elasticsearch `client.elc` / `client.erhlc` 包名不一致、JMS 示例 `javax.jms` / `jakarta.jms` 混用、B.2 示例残留 `javax.management.MBeanServer`、B.3 的 `Collectionss` 拼写、Maven 版本要求 3.5+ 与 3.3+ 的口径差异。