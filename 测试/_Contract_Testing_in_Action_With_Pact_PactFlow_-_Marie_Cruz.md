---
title: "Contract Testing in Action：契约测试实战（Pact / PactFlow / GitHub Actions）"
source: "Contract Testing in Action With Pact, PactFlow - Marie Cruz.pdf"
author: "Marie Cruz, Lewis Prescott"
tags:
  - 测试/契约测试
  - 测试/契约测试
  - 微服务/集成测试
  - DevOps/CI-CD
  - 复习笔记
date: 2026-09-25
type: review-note
pages: 431
status: 精读完成
rating: 核心必复习
source_chars: 494382
---

# Contract Testing in Action：契约测试实战（Pact / PactFlow / GitHub Actions）

> [!abstract] 全书主线
> 一本书回答三件事：**契约测试是什么、为什么需要它**（Part 1，第 1-3 章）→ **怎么用 Pact 落地 **消费者驱动契约测试** CDCT**（Part 2，第 4-10 章，覆盖 Web / Android / Provider / [[GraphQL]] / [[Kafka]] 事件驱动 / Pact Broker / CI-CD）→ **怎么做**提供者驱动契约测试** PDCT 以及把集成测试迁移成契约测试**（Part 3，第 11-12 章）。
> 全书的"隐藏主角"是 **Pact Broker** —— 契约不是一次性断言，而是**被版本化、被托管、被 `can-i-deploy` 门禁消费的制品**。只跑通 consumer/provider 测试不算落地，**把契约接进 Broker 与流水线**才算。
>
> 技术栈分布（决定你该精读哪几章）：
>
> | 场景 | 语言 / 工具 | 章节 |
> |---|---|---|
> | Web 前端消费者 | JavaScript + pact-js | 第 4 章 |
> | Android 消费者 | Kotlin + pact-jvm | 第 5 章 |
> | Provider 端验证 | JavaScript + pact-js verifier | 第 6 章 |
> | GraphQL 消费者 | JavaScript + pact-js（GraphQL plugin） | 第 7 章 |
> | 事件驱动（消息） | JavaScript + pact-js message + Kafka | 第 8 章 |
> | PDCT | Cypress / WireMock / Dredd / Postman + PactFlow | 第 11 章 |

> [!tip] 官方推荐阅读路径（原书 p20，务必记住）
> 1. **第 1-3 章必读**（核心概念）。
> 2. 按你的技术栈挑一章 consumer 章（4 / 5 / 7 / 8 之一），**再读第 6 章**（provider 测试是所有栈共享的）。
> 3. 然后跳到第 9 章搭 **Pact Broker**，第 10 章接 CI/CD。
> 4. **全新项目（greenfield）可跳过第 12 章**——没有遗留集成测试要迁移。

> [!note] 配套资源
> - 示例源码仓库：`https://github.com/mdcruz/pact-js-example`
> - Pact 开源社区 / Slack：`https://pact.io`
> - PactFlow（SaaS）：`https://pactflow.io`
> - 特性支持矩阵：`https://docs.pact.io/roadmap/feature_support`

---

## 目录概览

| 部分 | 章 | 主题 | 页码 |
|---|---|---|---|
| Part 1 | 1 | Introduction to contract testing | p27 |
| | 2 | How contract testing fits into wider testing concepts | p47 |
| | 3 | A technical overview of contract testing | p85 |
| Part 2 | 4 | CDCT for web applications（pact-js） | p118 |
| | 5 | CDCT for mobile clients（Android / Kotlin） | p152 |
| | 6 | CDCT provider contract tests | p175 |
| | 7 | Contract testing for GraphQL | p202 |
| | 8 | Contract testing for event-driven architecture | p235 |
| | 9 | Storing, hosting, and securing the contracts | p263 |
| | 10 | Setting up contract testing in a CI/CD pipeline | p296 |
| Part 3 | 11 | Implementing provider-driven contract testing | p341 |
| | 12 | Moving integration tests to contract tests | p366 |
| 附录 | A / B / C | 工具对比 / 环境搭建 / 习题答案 | p385 / p392 / p405 |

## Part 1 契约测试导论

### 第 1 章 Introduction to contract testing（p27）

> [!abstract] 本章主线
> 从一个"周五下午 4 点改了一个 API 字段、所有流水线全绿、上线后别的团队炸了"的真实事故出发，说明**传统 API 集成测试为什么救不了你**，再给出契约测试的定义、适用/不适用场景，最后用一段 pact-js 消费者测试 + 一段 provider 验证代码把整条链路跑通一遍。

#### 开篇场景：集成测试的四个死穴（p27）

原书设定的事故复盘（这是全书的问题动机，值得记住）：

| 现象 | 根因 |
|---|---|
| 改了 API 的一个响应字段，自己流水线**全绿** | 别人的集成测试在**另一个仓库、另一条流水线**里，你的变更**根本不会触发它** |
| 对方团队在几分钟后才发现生产故障 | 反馈链路跨团队、跨仓库，延迟极大 |
| 那些"能发现问题"的 API 集成测试**又慢又 flaky** | 依赖真实环境、真实部署，团队可能在不同时间部署不同版本 |
| 单体 → 微服务后集成点**指数级增长** | 靠"一个专用集成测试环境把所有微服务凑齐"的方式**无法扩展** |

> [!note] 一句话定位
> 契约测试 = **一种特殊形式的集成测试**，但它表现为"**异步的单元测试**"（原书 p36 原话：*"Contract testing can be seen as a form of integration testing but with some differences, such as an asynchronous unit test."*）。
> 消费者侧跑测试时**根本不需要对方在场**；provider 侧在另一个仓库、另一个时间**重放**这份契约。

#### 1.1 An overview of contract testing（p28）

**最简定义**：契约测试用于验证**两个系统对彼此的期望达成共识**（shared understanding of expectations）。

- 例：Web 应用向 User API 发 `GET`，Web 应用对响应有自己的期望 → 契约测试**把双方的交互（interactions）捕获下来，存进一份契约**，双方都必须遵守。
- 类比现实合同（作者与 Manning 签的出书合同）：双方各有义务与期望；**改合同必须通知双方、双方批准后才生效**。契约测试同理 —— provider 若返回了消费者不期望的数据，**变更会被标记出来、由双方评审后才能上线**。

**与"传统 API 集成测试"的核心差别**：

| 维度 | 传统 API 集成测试 | 契约测试 |
|---|---|---|
| 通信方式 | Web 应用**直连真实** User API | 双方**不直接交互**，通过**共享契约**交互 |
| 断言内容 | 发 GET 到真实 API，断言 `id / username / fullName` | 同样断言，但请求/响应被**记进契约** |
| 触发时机 | 部署到集成环境后 | **单元测试阶段**就能跑 |
| 环境依赖 | 需要真实 provider 在线 | 只需要 **mock provider**（由契约测试工具提供） |

> [!info] 建议复习原书图表：第 29-30 页 - 图 1.1 / 图 1.2
> 图 1.1 是 Web app 直连 User API；图 1.2 是二者改走「共享契约 + 共享 broker」。
> 核心结论：**契约是一个 JSON 文件**，里面写着两个交互系统的名字 + 全部 interactions；Web 应用把"真实请求 + 期望响应"写进契约 → 上传到**共享 broker** → User API 从 broker **拉下契约**、**重放**消费者的期望请求 → 工具比对**实际响应 vs 期望响应**。

#### 1.2 Why contract testing matters（p30）

**场景 A：破坏性变更被提前拦住**（图 1.3，p31）

- User API 把字段 `fullName` 改成 `name` 并上线 → 两边**不兼容**（Web 端还在等 `fullName`）。
- 最坏情况：生产环境一直坏着，直到 User API 团队**回滚**，或 Web 团队**改代码用 `name`**。
- 有契约测试的话：这个 breaking change 在**更早阶段被捕获**，User API 团队会去问 Web 团队"契约能不能改"；对方不同意 → **变更必须回滚**。

**场景 B：让 provider 能"独立且安全地"引入新需求**（图 1.4，p34）

| 要点 | 说明 |
|---|---|
| 前提 | User API 除了 Web 消费者，还有第二个消费者 —— **移动 App** |
| 移动端诉求 | 想多展示 `favorites`（用户收藏）字段 |
| 做法 | 移动端**另建一份独立契约**，与 Web 端的契约**互不依赖** |
| 结果 | 移动 App 调 `/user/1` **能看到新增的 `favorites`**；Web 应用**不受影响**（它的契约里没有这个字段，也不要求它不存在） |
| provider 视角 | User API **同时满足两个消费者的要求**，返回的是同一份响应，只是移动端多用一个字段 |

> [!warning] 易错点：契约只约束"我关心的字段"
> 契约断言的是消费者**声明在意的**字段。provider 多加字段**不算破坏**；provider **删字段 / 改字段名 / 改类型**才算破坏。这正是"宽松匹配（loose matchers）"的价值，见第 4.1.3 节。

**场景 C：共享 broker 带来的组织价值**（p32）

- Web 与 Mobile 的契约**都上传到同一个 broker** → 多个团队**都能看到**所有契约。
- 让 User API 团队**更容易追踪"谁是我的消费者"**。
- 共享 broker 能**可视化团队间的依赖关系** → 契约变更更容易被发现。

**其他价值（原书列举，p34-35）**：

1. **加速开发、快速反馈** —— 契约测试不需要与一个或多个真实系统通信。
2. **团队可独立、安全地部署**。
3. **问题更好定位** —— 契约测试的**作用域小得多**。
4. **开发者可以本地跑、本地改** —— 形成"写测试的**共同责任**"。
5. **提升代码质量** —— 去掉"没人会用的需求"。
6. **破坏性变更必然被传达** —— 契约始终与代码同步（尤其是"从开发代码库自动生成契约"的工具）。

> [!tip] 原书 TIP（p34，重要边界）
> 如果你团队已有大量集成测试，**其中很多可以左移到契约层**。但这**不会完全取代**集成测试或 E2E 测试 —— 因为契约测试**不验证**：
> - 由**配置问题**导致的环境问题
> - 由**系统副作用**导致的意外行为
>
> 详见第 2 章。

- **成本论证**：bug 越晚发现修复成本**指数级上升**（原书引用 Rafaela Azevedo 的博文 `https://mng.bz/Dpa0`）。
- **定位公式**：契约测试 = **API 集成测试的高置信度** + **单元测试的速度、低维护、低成本**。同时能**减少**集成/E2E 测试的数量（后者慢、flaky、易错）。

#### 1.3 When is contract testing appropriate to use?（p35）

**适用**：只要你要测**两个系统之间的集成点**并且想**尽早发现问题**。

| 适用场景 | 说明 |
|---|---|
| Web / 移动 App ↔ API | 最典型 |
| 两个数据服务之间 | 支持不同协议，**HTTP 最常见** |
| **微服务架构（尤其大规模）** | 契约测试"最闪耀"的地方；只靠 API 集成测试或 E2E **难以管理和扩展** |

> [!tip] 原书 Tip（p35）
> 契约测试可用于**两个相连系统**之间；但当 Web 应用要对接**多个微服务**时，**同样的原则依然适用**（对每个 provider 各建一份契约）。

**不适用（原书明确列举，p35-36）**：

| 不适用场景 | 应该改用什么 |
|---|---|
| 测试 provider 的**全部业务逻辑**与某功能的**副作用** | provider 自己的**功能测试** |
| 测试 **UI 组件**（视觉外观、可访问性） | UI / 可访问性测试 |
| 测试**性能、安全**等其他需求 | 性能测试 / 安全测试 |
| **第三方 API**（你无法控制对方流水线的接入方式） | 见下方补充 |
| **公开 API**（你不知道谁在消费你的数据） | 见下方补充 |

> [!note] 第三方 / 公开 API 的出路（p36）
> 第 11 章会用 **bi-directional contract testing（双向契约测试）** 解决这个问题 —— 这是 PactFlow 的商业特性，**开源 Pact Broker 不支持**。

#### 1.4 How contract testing works on a high level（p36）

> [!note] 本节只讲**原始 CDCT 路径**
> consumer 创建契约 → 共享给数据 provider。其他方式（PDCT 等）后续章节展开。
> 前置知识：原书强烈建议先懂 **RESTful API 与 API 测试**，推荐 Mark Winteringham 的 *Testing Web APIs*。

**OpenAPI 为什么不够**（p37-38）

- OpenAPI（前身 Swagger）是描述 API 细节的**标准**，让人可读，团队可用它来**编写**集成测试。
- **但**：OpenAPI **不会自动阻止集成 bug** —— 团队照样可以把一堆变更部署到测试环境。
- 契约测试生成的契约**能阻止集成 bug**，因为它会在变更被检测到时**通知消费者与 provider**，尤其在接入 CI 流水线后，**甚至在部署到测试环境之前**就拦住。
- ** authorship 差别（关键）**：集成测试通常**只由一个团队编写**（维护 API 的团队，或使用 API 的团队）→ 跨服务共享资源与知识困难。而 **CDCT 中，测试由"实际使用 API 服务的团队"编写，同一套测试再由"维护 API 服务的团队"验证**。

原书给出的 OpenAPI 示例（**原样保留**）：

```yaml
openapi: 3.0.3
info:
  title: Contract Testing - OpenAPI 3.0
  version: 1.0.0
tags:
  - name: user
    description: Operations about user
paths:
  /user/{id}:
    get:
      summary: Get an existing user
      operationId: getUser
      parameters:
        - name: id
          in: path
          description: Id of user to return
          required: true
          schema:
            type: integer
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
components:
  schemas:
    User:
      type: object
      properties:
        id:
          type: integer
          format: int64
          example: 10
        firstName:
          type: string
          example: Marie
        lastName:
          type: string
          example: Cruz
```

##### 1.4.1 Contract testing from the consumer side（p38）

> [!info] 建议复习原书图表：第 39 页 - 图 1.5
> 消费者 ↔ **mock 数据 provider**。
> 核心结论：消费者测试**全程不碰真实 provider**，Pact 在本地起一个 mock server 承接请求并校验。

消费者侧三步（p38-40）：

1. **定义 interaction**（与 mock provider 的交互）。一个 interaction = **一个请求 + 一个响应**：请求描述消费者会发什么，响应描述 provider 该返回什么。
2. **在单元测试阶段跑测试**：mock provider 检查消费者的**真实请求**是否已注册为 interaction；是 → 返回期望响应 → 消费者确认能理解该响应。
3. **全部通过 → 自动生成契约**（含该 interaction）→ **上传到共享 broker**，供真实数据 provider 访问。契约的存储方式见第 9 章。

##### 1.4.2 Contract testing from the provider side（p40）

> [!info] 建议复习原书图表：第 42 页 - 图 1.6
> provider ↔ **mock consumer**。
> 核心结论：方向反转 —— provider 从 broker 拉契约、重放请求，工具比对实际响应与契约里的期望响应。

Provider 侧三步（p40）：

1. **从共享 broker 下载**消费者生成的契约。
2. 用契约测试工具**重放期望请求**，provider 返回**实际响应**。
3. 工具**比对实际响应 vs 契约中的期望响应** → 一致则验证成功。

> [!note] 核心考点：为什么能"安全部署"
> - 契约**不是文档**，而是**直接挂在消费者实现里的请求之上**的测试产物 → **消费者改了请求，契约自动跟着更新**。
> - provider 会自动验证新契约**是否与现有实现兼容**；反过来，provider 改实现也会检查**是否仍与所有现有消费者兼容**。
> - 因此工程师**不需要专用测试环境**也能安全部署。

#### 1.5 Contract testing in action（p42）

示例仓库：`https://github.com/mdcruz/pact-js-example`（含 Web / mobile / GraphQL / events 完整契约测试套件，可用 GitHub Actions 跑）。

##### 1.5.1 Example of a consumer contract test（p43）

文件 `consumer-web/consumer-contract.spec.js`，测试用例"获取电影列表"（**原样保留**）：

```js
const provider = new PactV3({    //1
  consumer: 'WebConsumer',      //1
  provider: 'MoviesAPI',        //1
})                              //1

const EXPECTED_BODY = {                       //2
  id: 1,                                     //2
  name: "My movie",                          //2
  year: 1999                                 //2
}                                            //2
...
provider                                     //2
  .uponReceiving('a request to all movies')  //2
  .withRequest({                             //2
    method: 'GET',                           //2
    path: '/movies',                         //2
  })                                         //2
  .willRespondWith({                         //2
    status: 200,                             //2
    body: eachLike(EXPECTED_BODY)            //2
  })                                         //2
})                                            //2

await provider.executeTest(async mockProvider) => {     //3
  const movies = await fetchMovies(mockProvider.url)    //3
  expect(movies[0]).toEqual(EXPECTED_BODY);             //3
})                                                      //3
```

| 注解 | 含义 |
|---|---|
| `#1` | 设置 mock provider（`consumer` / `provider` 两个名字） |
| `#2` | 设置对 provider 的期望（interaction：描述 + 请求 + 响应） |
| `#3` | 对 mock provider 跑消费者测试；mock provider 校验测试，成功则**生成契约** |

> [!warning] 易错点
> 消费者**不与真实 provider 交互**，只与契约测试工具提供的 **mock provider** 交互。

**生成的契约（原样保留，p44）**：

```json
  {
      "description": "a request to all movies",
      "request": {             //1
        "method": "GET",       //1
        "path": "/movies"      //1
      },                       //1
      "response": {                            //2
        "body": [                              //2
          {                                    //2
            "id": 1,                           //2
            "name": "My movie",                //2
            "year": 1999                       //2
          }                                    //2
        ],                                     //2
        "headers": {                           //2
          "Content-Type": "application/json"   //2
        },                                     //2
        "matchingRules": {            //3
          "body": {                   //3
            "$": {                    //3
              "combine": "AND",       //3
              "matchers": [           //3
                {                     //3
                  "match": "type",    //3
                  "min": 1            //3
                }                     //3
              ]                       //3
            }                         //3
          }                           //3
        },                            //3
        "status": 200    //4
      }
  }
```

| 注解 | 含义 |
|---|---|
| `#1` | 消费者的请求 |
| `#2` | 消费者期望 provider 返回的响应 |
| `#3` | **matching rules**：本例规则是"**数据类型需与消费者期望一致**"——`name` 必须是 string，`id` 与 `year` 必须是 integer；**`min: 1`** 表示数组至少 1 个元素 |
| `#4` | 消费者期望的状态码 |

> [!note] 关键结论：`eachLike` → `matchingRules`
> DSL 里的 `eachLike(EXPECTED_BODY)` 落到契约 JSON 上就是 `matchingRules.body.$` 的 `{ "match": "type", "min": 1 }` + `combine: "AND"`。**这就是"宽松匹配"在契约文件里的真实形态**，第 4.1.3 / 5.3.1 节会再展开。

**契约生成之后**：消费者把契约**带版本号**上传到共享 broker。若在 CI 流水线中，消费者会**等 provider 验证完成**再部署生产 —— 靠 `can-i-deploy` 工具实现（第 10 章详述）。

##### 1.5.2 Example of a provider contract test（p44）

文件 `provider/provider-contract.spec.js`（**原样保留**）：

```js
const options = {                              //1
  provider: 'my-provider',                    //1
  providerBaseUrl: 'http://localhost:4000',   //1
  pactBrokerUrl: PACT_BROKER_BASE_URL,        //1
  pactBrokerToken: PACT_BROKER_TOKEN,         //1
  publishVerificationResult: true,            //1
};

const verifier = new Verifier(options);       //1

describe('Pact Verification', () => {
  test('should validate the expectations of movie-consumer', () => {
    return verifier
      .verifyProvider()          //2
      .then(output => {
        console.log('Pact Verification Complete!');
        console.log('Result:', output);
        app.close();
      })
  });
});
```

| 注解 | 含义 |
|---|---|
| `#1` | 配置 provider 自身，以及**去哪里拉取消费者上传的契约**（broker URL + token），并开启 `publishVerificationResult` 回传结果 |
| `#2` | 执行契约验证 |

> [!warning] 易错点：跑 provider 测试前必须先把 provider 跑起来
> provider 必须**在后台运行** —— 因为消费者的期望是**打在真实 provider 上**的（不是 mock）。
> 这一点与消费者侧正好相反：消费者侧打 mock，provider 侧**打真实服务**。

**收尾闭环**：验证结果回传 broker → 契约测试工具**通知消费者**其变更已被验证 → 通过则**双方都可安全部署到生产**。

#### 本章小结（Summary，p46）

- 契约测试是集成测试的一种形式，验证两个相连系统**是否有共同的期望理解**。
- interactions 以**契约（通常是 JSON 文件）**呈现。
- 契约测试 = API 集成测试的**高置信度** + 单元测试的**速度与低成本**。
- 能在**不需要集成环境**的情况下尽早发现缺陷。
- 是传统 API 测试的绝佳替代（后者难管理、难扩展，尤其微服务架构下）。
- **不适合**验证业务逻辑、UI、可访问性、安全、性能。
- CDCT 中测试由**消费方团队**编写，由**维护数据服务方团队**验证同一套测试。
- Pact 这类工具会**自动通知受影响的团队**，帮助沟通契约变更。

### 第 2 章 How contract testing fits into wider testing concepts（p47）

> [!abstract] 本章主线
> 契约测试**必须 consumer 测试 + provider 测试成对存在**才有价值（只写一边 = 自欺欺人）→ 它在**测试金字塔**里的位置（unit 之上、integration 之下）→ 它**不取代**谁 → 三类收益 → 四条推广策略 → 五个挑战 → 一份 5 步落地指南。

#### 开篇反例：只写消费者测试的"假契约测试"（p47）

**原书真实项目案例**：一个 Web 应用 ↔ GraphQL 服务；GraphQL 层再对接多个数据服务（既有遗留的也有全新的）。

| 角色 | 设定 |
|---|---|
| Consumer | GraphQL 层 |
| Provider | 各个数据服务 |
| 实际做法 | **只在 GraphQL 代码库里写了消费者测试**（图 2.1，p48） |
| 后果 | 契约**生成了但没人验证** → provider 可以引入破坏性变更，**一路溜进测试环境乃至生产** |

> [!warning] 核心结论（本章第一考点）
> 消费者测试**可以脱离 provider 测试存在，但那样毫无用处**。契约测试的完整价值必须 **consumer + provider 两套测试在 CI 流水线里成对实现并执行**。
> 只写一边时流水线**照样全绿**（图 2.2，p48-49）→ 这就是"**静默错误被部署到生产**"（silent errors）。

> [!info] 建议复习原书图表：第 49 / 50 页 - 图 2.2 / 图 2.3
> 图 2.2：只有 consumer 测试的流水线 —— 没有额外契约验证步骤，**不会报错**。
> 图 2.3：加上 provider 验证后 —— 一旦有破坏性变更，**流水线不再往下走**。
> 核心结论：**provider 验证是那个"让流水线变红"的开关**，不是可选项。

可被 provider 验证拦住的三类契约错误（p49）：

1. **状态码**不同（status codes）
2. **数据结构**不同（data structure）
3. **数据类型**不同（data types）

> [!note] 为什么 GraphQL schema 也救不了你（p49，原书明确论点）
> 即使有 schema 校验 GraphQL 结构，**schema 无法告诉你消费者到底怎么用它、哪些字段压根没被使用**。契约能做到 —— 因为它记录的是**消费者真实发出的请求**。详见第 3 章。

#### 2.1 Contract testing and other testing types（p50）

> [!info] 建议复习原书图表：第 51 页 - 图 2.4
> Mike Cohn **原始版**测试金字塔：底部 unit tests、中间 integration tests、顶部 E2E tests。
> 核心结论：越往上**越慢、越贵**，但也**越接近真实用户体验**；所以要"大量 unit + 少量 integration + 更少 E2E"。本书只采用 Cohn 原始版本（不讨论其他变体）。

##### 2.1.1 Unit testing（p52）

| 要点 | 说明 |
|---|---|
| 定义 | 对**单个单元**进行测试，确认某个软件组件做了它该做的事 |
| 优点 | **执行快** —— 隔离运行、**不需要集成环境** |
| 局限 | 只关注单个方法/组件 → **不验证任何集成点**；所有依赖都被 mock |
| 覆盖 | 覆盖被局限在特定代码内；**离最终用户体验最远** |

##### 2.1.2 Integration testing（p52）

- 为弥补单元测试的局限而生：评估**一个或两个组件**与其他组件/服务之间的**交互**。
- 通过验证集成点，团队能发现并修复"系统不同部分交互时"出现的潜在问题与不一致。

##### 2.1.3 End-to-end testing（p52）

| 要点 | 说明 |
|---|---|
| 置信度 | **最高** —— 模拟用户交互、复现真实场景，验证整个系统的流程与行为 |
| 驱动方式 | 通常从 **UI** 驱动 |
| 前置条件 | 需要**所有相连服务都部署到专用环境** |
| 代价 | 执行**更慢**；开发**成本更高**（需要一个类生产的专用测试环境）；**维护量更大** |
| 调试难度 | **难** —— 问题可能来自任何一个互联系统 |

##### 2.1.4 The ice cream cone of test automation（p53）

**定义**：当 **E2E/UI 测试很多 → 集成测试更少 → 单元测试最少**，再加上**大量手工测试**时，就形成了"冰淇淋筒"（冰淇淋甜筒反模式）。由 **Alister Scott** 首次提出（`https://alisterscott.github.io/TestingPyramids.xhtml`）。

> [!warning] 易错点：这是"倒过来的金字塔"，不是"好吃的甜筒"
> 冰淇淋筒 = **测试金字塔的倒置** + **大量手工执行**的测试（图 2.5，p54）。

**成因**（原书观察）：常见于"**测试责任只落在测试人员身上**"的组织。

| 成因链条 | 说明 |
|---|---|
| 起点 | 写自动化测试从 **UI 视角**开始，把所有自动化工作都堆在 E2E 层 —— 因为"涉及 UI/浏览器的测试更接近用户行为" |
| 后果 | **很难说服开发者写 E2E 层测试** —— 不是他们不喜欢写，而是 E2E 测试**更脆弱、更难维护** |
| flaky 的定义（原书给出） | 在**没有改动代码或环境**的情况下产生**不一致结果**的测试 |

**破解**：需要把自动化 tests **往靠近代码的地方平衡** —— 契约测试正提供这种平衡，因为它**位于测试金字塔靠底部**。

##### 2.1.5 Contract testing in the test automation pyramid（p55）

> [!info] 建议复习原书图表：第 56 页 - 图 2.6
> 修订版金字塔：**unit → contract → integration → E2E**（契约测试插在 unit 与 integration 之间）。
> 核心结论：**契约测试比单元测试的 API 实现置信度更高**（它验证两个系统之间的期望），**却不需要集成环境**。

两条价值：

1. **更早反馈** —— 在部署到某个环境、跑集成测试**之前**，就发现互联系统之间的误解与差异。
2. **降低集成/E2E 失败率** —— 契约测试提前跑，主动防止 consumer 与 provider 之间的"沟通破裂"，从而**降低在集成或 E2E 测试阶段撞上兼容性问题的概率**。

#### 2.2 Does contract testing replace other types of tests?（p57）

**结论：不取代，只互补。** 原书用一个"登录功能 10 个潜在失败场景"的例子来论证（**这组场景建议背下来，是面试/汇报的好素材**）：

| # | 失败场景 | 由哪一层捕获 |
|---|---|---|
| 1 | username 为 null | **单元测试**（1-5 都在 unit 层） |
| 2 | username 为空 | 单元测试 |
| 3 | password 为 null | 单元测试 |
| 4 | password 为空 | 单元测试 |
| 5 | username 超过 **20 个字母数字字符**限制 | 单元测试 |
| 6 | 未授权用户尝试登录 | **契约测试**（6-8） |
| 7 | 用户用错误密码登录 | 契约测试 |
| 8 | 用户用错误用户名登录 | 契约测试 |
| 9 | 登录服务因请求瓶颈**响应变慢** | **集成测试** |
| 10 | 用户清空浏览器 cookie 但 session 未清除 | **E2E 测试** |

> [!info] 建议复习原书图表：第 59 页 - 图 2.7
> 左右对照：**无契约测试**（左侧）场景 6-9 全落在集成层 → 调试复杂、反馈慢，而且**问题被发现时已经部署到集成环境了**（还可能**阻塞共用同一集成环境的其他团队**）；**有契约测试**（右侧）→ 集成测试只会遇到"契约测试没抓到的问题"，调试被简化、反馈更快。

**契约测试明确不覆盖的 5 类问题（必背，p60）**：

1. 由**配置问题**导致的**环境问题**
2. **网络问题**，如超时（timeouts）或请求被丢弃（dropped requests）
3. 与**数据如何存储**相关的**数据完整性**
4. **最终用户的工作流旅程**，以及对系统其他部分的连带影响
5. **业务需求上的误解**

> [!tip] 迁移集成/E2E 测试的经验法则（p60）
> 只迁移**可被重复的（can be duplicated）**测试。如果某测试**已经在契约层被覆盖**，你就有充分信心**不必在集成层或 E2E 层保留同一条**。具体做法见 **12.3**（集成 → 契约）与 **12.4**（E2E → 契约）。

#### 2.3 Benefits of contract testing（p60）

##### 2.3.1 Cost saving benefits（p61）

| 收益 | 机制 |
|---|---|
| **执行更快** | 契约测试位于 unit 之上、integration 之下 → 比集成/E2E 快 |
| **更早发现 bug → 更省** | 在 SDLC 早期发现 bug，显著减少后续调试与修复的时间与资源 |
| **与应用代码库同址（co-located）** | 契约测试通常与应用程序**放在同一代码库** → 开发者可以在**本地机器上**直接跑、直接验证，**推代码之前**就把问题解决了 |
| **开发者体验更好** | 不需要检出另一个项目仓库、不需要用陌生工具 —— 契约测试工具允许用**你熟悉的编程语言**写测试（与代码库语言一致） |
| **避免涟漪效应** | bug 没扩散到集成环境/生产 → 避免昂贵的连带后果 |

> [!warning] 别忽略成本面（原书诚实提示，p61）
> 契约测试**初期搭建复杂度更高、更花时间** —— 见 **2.5.1**。所以成本曲线是"**前期投入大、后期摊薄**"。

##### 2.3.2 Quality benefits（p62）

- 把测试**左移**（shifted earlier），在互联系统之间**尽早抓到误解** → 主动式、预防式的测试策略。
- **CDCT 的独特质量收益**：从**消费者视角强制需求**。消费者定义清晰契约 = 给数据 provider 设定期望 → provider **只开发并交付与消费者需求对齐的功能** → 减少"开发不必要/冗余功能"的风险。

> [!note] 核心类比：CDCT ≈ TDD（原书 p62，重要）
> TDD 的 **red-green-refactor** 循环（图 2.8，p64）：先写一个**失败的测试** → 写实现让它通过 → 持续重构。
> CDCT 中：**消费者针对一个"尚未开发的数据服务"写契约测试 = 一个失败的测试** → 这个失败信号**驱动**负责该数据服务的团队去写代码让契约测试通过。
> 也就是说：**契约测试把 TDD 的循环扩展到了跨团队、跨仓库**。

- 另外，契约测试提供**快速反馈循环** → 数据服务团队可以**放心重构**自己的代码库，同时确保仍符合契约 → 提升代码质量、可维护性。

##### 2.3.3 Team benefits（p64）

- **强制团队之间沟通** → 改善交付、确保对需求的共同理解、降低误解风险。
- 让团队能**更独立、更自主**地工作。
- 契约以**清晰无歧义**的方式编写，通常用**平实英文 + Given-When-Then（GWT）结构**（即 **Gherkin 语法**，由 **BDD** 推广开来）→ 契约可以充当**整个团队的唯一事实来源（source of truth）与文档**，还能用于**新成员 onboarding**。

#### 2.4 Introducing contract testing to your teams（p64）

四条推广策略（p65）：

1. **Start with "Why"**
2. **Start small and incrementally**
3. **Communicate benefits and progress visibly**
4. **Find allies or champions**

##### 2.4.1 Start with Why（p65）

- 理论来源：Simon Sinek《Start with Why》（Portfolio, 2011，`https://simonsinek.com/books/start-with-why/`）的 **Golden Circle 黄金圈模型**（图 2.9，p66）。
- 核心：成功的组织先解释**为什么做**，而不是只说**提供什么**；人们在理解了背后的动机后更容易被打动。
- **落地到契约测试**：先讲清楚你的动机是什么 ——

| 可能的 Why（原书列举） | |
|---|---|
| 想替换掉 flaky 的集成测试、在开发早期获得信心？ | |
| 想改善与其他团队的沟通与协作？ | |
| 想在问题影响用户之前就发现并解决？ | |
| 想安全地把破坏性变更部署到生产？ | |

> [!tip] 推销技巧
> 讲清 Why **比单纯讲技术细节和工具**更能快速拿到 buy-in。先讲 Why，能对齐团队努力方向、建立共同目标感。

##### 2.4.2 Start small and incrementally（p67）

- 前提：**至少拿到两个团队的 buy-in** 后再开始实施。
- 起步动作：**新增一条测试**，或**把一条已有的集成测试转成契约测试**。
- **选 API 的原则**：若面对众多数据服务，**优先选一个全新 API** 而不是遗留 API（遗留 API 测试挑战更大）。先从简单场景入手，熟悉流程、建立信心，再攻复杂系统。
- **CI 接入要渐进**：第 10 章的全自动搭建会涉及各种配置与集成，**可能耗时**。为避免压垮团队，**初期允许在 consumer 与 provider 两条流水线里手工触发**契约测试任务。

##### 2.4.3 Communicate benefits and progress visibly（p67）

- 向利益相关方与决策者清晰传达收益；强调契约测试**如何补强**现有的质量与测试策略。
- **强烈建议把契约测试之旅的过程与经验文档化** —— 形成知识库，供其他团队学习、避坑。
- 原书实证：把契约测试进展更新纳入**定期团队沟通**（如 show-and-tell、项目更新）非常有效 —— 最初只是一个团队的倡议，后来扩展到**多个团队**，甚至其他业务域的团队也来问，并**吸引了领导层注意**。

##### 2.4.4 Find allies or champions（p68）

- 找**愿意一起踏上契约测试之旅**的人；他们能推动实施并**感召他人**。
- 画像：**思想开放、热衷于改进测试实践、愿意拥抱变化**的人。
- 除了讲收益，还要**营造安全的环境**促进开放对话：**提供机会让大家说出想法、顾虑**，积极倾听。
- **外部社区资源**（原书列出）：
  - Ministry of Testing：`www.ministryoftesting.com/`
  - Pact 文档：`https://docs.pact.io/help`
  - Bas Dijkstra 的契约测试系列文章：`https://mng.bz/86gP`
  - Marie Cruz 的契约测试文章：`http://mng.bz/avzX`
  - Lewis Prescott 的契约测试播客：`www.pactman.co.uk/contract-testing-podcast`

#### 2.5 Challenges with contract testing（p70）

五大挑战（原书原文列举，p70）：

1. Contract testing **takes time**（耗时）
2. Contract testing **requires a mindset shift**（需要思维转变）
3. Requires **a lot of buy-in**（需要大量认同）
4. **More technical** than other testing activities（比其他测试活动更技术化）
5. **Difficult when there are external teams**（涉及外部团队时很困难）

##### 2.5.1 Contract testing takes time（p70）

- 经验之谈：实施契约测试**比集成测试或 E2E 测试耗时更久**。
- 门槛高的原因：**初期搭建复杂度** —— 要建必要的构建流水线、从 consumer 与 provider 两侧各开发契约测试、并集成进开发与测试流程。

> [!info] 建议复习原书图表：第 71 页 - 图 2.10
> **契约测试 vs E2E 测试的"时间/工作量"曲线对比**。
> 核心结论：契约测试**前期投入更大、收益不会立竿见影**，但**一旦就位就更容易维护，长期工作量递减**；E2E 测试**起步容易**，但随着测试数量增长**越来越难维护、工作量随时间递增**（两条曲线交叉）。

##### 2.5.2 Contract testing requires a mindset shift（p71）

- 需要从**各自为战**转向**更协作、更沟通**的方式；对系统兼容性形成**共同责任**。
- **开发者必须参与编写/更新契约测试**。

> [!warning] 反模式：测试人员"追着已实现的功能补契约测试"
> 如果**只有软件测试人员在写契约测试**、并且总是在功能已实现之后**追赶补测**，那**无法随时间扩展**。契约测试必须**与代码开发同时被纳入考虑**。
>
> 另一层思维转变：契约测试与 [[TDD]] 紧密相连 → 团队要**先想消费者需要什么**，而不是"先开发 API 能做什么，再通知消费者"。这促使团队**尽早从用户视角思考**。

##### 2.5.3 Lack of buy-in（p72）

- 契约测试**需要跨团队大量协作**；因为价值显现需要时间，让大家投入会更难。
- 缓解办法：**回应顾虑、提供培训与支持、营造鼓励开放沟通与共同责任的环境**。
- **硬约束**：契约测试**至少需要两个团队**（consumer + provider）。**只有一方投入，就注定失败**。 → 回到 2.4 的建议。

##### 2.5.4 More technical than other testing activities（p72）

- 建立契约测试框架**比写集成/E2E 测试需要更多技术能力**。契约测试**像传统单元测试一样运行**，通常由工程师编写；Pact 这类工具的**学习曲线比其他自动化测试框架更陡**。
- 必须掌握的关键 Pact 概念：**can-i-deploy**、**webhooks**、**versioning（版本化）**。
- 差别本质：集成/E2E 测试主要围绕**与应用界面交互**；契约测试聚焦**定义并校验 consumer 与 provider 组件之间的契约** → 需要额外的契约测试原理知识。

| 高级概念 | 作用（原书解释，p72-73） |
|---|---|
| **can-i-deploy** | 让团队判断对 consumer 或 provider 的变更**是否符合既有契约**，从而做出有信心的部署决策 |
| **webhooks** | 促进 consumer 与 provider 系统之间的**实时通信**，支撑契约测试场景的变更联动 |
| **versioning** | 系统演进时确保**兼容性**与**契约管理** |

> [!warning] 原文矛盾（显式标注）
> 本节（2.5.4，p72 与 p73）**两次**说 "*In chapter 8, we'll guide you through the implementation of these advanced concepts*" / "*Chapter 8 serves as a comprehensive guide*"（第 8 章讲 can-i-deploy、webhooks、versioning）。
> **但第 8 章实际是 "Contract testing for event-driven architecture"（Kafka 消息契约）**；这些高级特性实际在 **第 10 章（CI/CD 流水线、10.2 高级特性、10.4 Webhooks）** 与 **第 9 章（Broker）** 讲述。
> **此处应为原书笔误（疑为 chapter 10 之误）**，笔记按第 10 章理解，不替原文圆过去。

##### 2.5.5 Difficult when there are external teams（p73）

- consumer 与 provider **都在公司内部**时最容易。外部团队/第三方 provider 会带来额外复杂性。
- 外部团队的特点：**独立运作、有自己的既有测试实践**；可能主张"我们已有很扎实的测试策略"；可能因**时间限制、资源不足、优先级问题**不愿把 provider 测试纳入他们的 CI 流水线。
- **解法**：**bi-directional contract testing（双向契约测试）** —— 第 11 章详述。

#### 2.6 A practical guide on introducing contract testing to projects（p74）

五步落地指南（原书原文）：

1. **Research what tools to use**
2. **Identify your consumers and providers**
3. **Define the contract**
4. **Write a basic consumer and provider test**
5. **Add contract testing to your CI/CD pipelines**

##### 2.6.1 Research what tools to use（p74）

> [!note] 选型原则
> 研究"**每个工具能帮你解决什么问题**"，而**不是按流行度和采用率选工具**。本书聚焦 Pact，但仍值得调研其他工具是否更贴合你的场景。

选型自检清单（p74-75，8 个问题）：

| # | 问题 | 关注点 |
|---|---|---|
| 1 | 工具是否**支持你代码库所用的编程语言**？ | 契约测试应与 consumer/provider 代码库**同址**，同语言能提升采用率 |
| 2 | 工具是否能**充分支持 consumer 与 provider 两侧**？ | 双侧能力 |
| 3 | 是否支持**不同的消息/通信类型**（REST、GraphQL、Kafka）？ | 协议覆盖 |
| 4 | 契约能否**从代码生成**，而不是在代码之外生成？ | 自动化程度 |
| 5 | 你要的是 **consumer-driven** 还是 **provider-driven** 工作流？ | 工具倾向性不同 |
| 6 | 契约存**自建基础设施（self-hosted）**还是**全托管云**？ | 部署形态 |
| 7 | 是否需要**自动管理契约版本**？ | 版本化 |
| 8 | 能否**无缝集成进 CI 流水线**？ | CI 集成 |

##### 2.6.2 Identify your consumers and providers（p75）

| 你的团队身份 | 做法 |
|---|---|
| 负责**面向公众的网站** | 你是 **consumer** 候选 → 列出网站所调用的各个 API/数据 provider，**一次只挑一个**开始 |
| 负责**提供数据** | 你是 **provider** 候选 → 找一个 consumer，告诉他们你愿意验证契约测试 |

- **关键前提**：选中的 provider 必须**愿意在自己那边实现 provider 测试**，因为他们要验证你生成的契约。
- consumer 与 provider 两侧**都要各找盟友/champion**。

##### 2.6.3 Define the contract（p76）

- CDCT 中**由 consumer 定义契约**，说明它对 provider 的期望；同时形成"provider 必须满足该期望"的**前向约定**。
- **初期完全可以手工定义契约** —— 存在团队能访问的地方，甚至一个 Word 文档都行。**只写最小必要契约**，自动化生成留到写 consumer 契约测试时再做。

**原书示例契约（原样保留，p76-77）**：

```
ExampleApp and User API contract
Consumer: ExampleApp
Provider: User API
Given there is an "ExampleApp" that uses "User API"
When it sends a request to "/user/marie"
Then the "User API" should respond with a status code of 200
And the "User API" should return the following:
ID (integer)
Full name (string)
Username (string)
```

> [!warning] 契约内容的边界（p77，必背）
> 契约**只包含消费者对 provider 的期望**：检查响应的**格式或结构**、验证双方是否存在误解。
> 契约**不应该**覆盖任何**业务逻辑**，也**不应该**覆盖可能在其他系统上发生的**副作用**。

##### 2.6.4 Write a basic consumer and provider contract test（p77）

- 建议**用 consumer / provider 代码库本身所用的编程语言**写契约测试。第 4-8 章覆盖不同类型 consumer/provider 的写法。

> [!info] 建议复习原书图表：第 78 页 - 图 2.11
> consumer ↔ provider 之间通过**共享契约**验证交互（而非彼此直连）。
> 核心结论：正因为不互相通信，契约测试才能拥有**与单元测试同等级的执行速度**。

##### 2.6.5 Add contract testing to your CI/CD pipelines（p79）

> [!info] 建议复习原书图表：第 80 / 82 页 - 图 2.12 / 图 2.13
> 图 2.12 = **consumer 流水线**（含一个**手工触发** provider 验证的任务）；图 2.13 = **provider 流水线**。
> 核心结论：本阶段先用**手工触发**让流程跑起来，**自动触发**留到第 10 章。

**Consumer 流水线（图 2.12，p80-81）6 步**：

1. 开发者推代码、在 consumer 代码库创建 **pull request**。
2. **consumer 契约测试被触发**，consumer 把契约上传到一个**中心位置 —— broker**（provider 也能访问）。
3. provider 契约测试**从 provider 流水线手工触发**：provider **取回契约 → 重放 interactions → 验证期望响应与实际响应是否匹配**。
4. 验证**成功** → 结果被发布，consumer 开发者收到"变更可安全部署"的反馈。
5. 验证**失败** → 测试失败，consumer 开发者收到"变更**不安全**、不能部署"的反馈。
6. 开发者修问题，重复上述步骤直到成功。

**Provider 流水线（图 2.13，p82）5 步**：

1. 开发者推代码、在 provider 代码库创建 PR。
2. **provider 契约验证测试自动触发**：从 broker 取回契约 → 重放 interactions → 比对。
3. 成功 → 发布结果，provider 开发者得知变更可安全部署。
4. 失败 → 测试失败，**变更不能部署**。
5. 修问题，重复直到成功。

> [!note] 差异对比（两张图对照着记）
> | | Consumer 流水线 | Provider 流水线 |
> |---|---|---|
> | 触发方式 | 自动（push/PR） | 自动（push/PR） |
> | provider 验证时机 | **手工触发**（图 2.12 阶段） | 自动 |
> | 谁收到反馈 | consumer 开发者 | provider 开发者 |
>
> 后续改进方向：**webhooks、版本化、环境（environments）** 逐步引入 —— 第 10 章。

#### 本章小结（Summary，p83-84）

- 契约测试需要**两套测试**（consumer 一套、provider 一套）；**缺任何一边都没有真实收益**。
- 契约测试**结合了单元测试与集成测试的最好品质**。
- 契约测试**不取代**集成或 E2E 测试 —— 它**不验证系统整体行为上的副作用**。
- **TDD 的 red-green-refactor 循环**可以类比契约测试生命周期。
- 契约测试**改善团队间沟通**：强制任何契约变更在部署到生产前被验证。
- 拿 buy-in：**先沟通 Why**。
- 起步要小：**先转一条集成测试成契约测试**，然后持续改进。
- **可见地**传达收益与进展。
- 契约测试是团队工程 → **找盟友/champion**。
- 收益多，但**耗时耗力**，缺乏足够培训会很难落地。
- 高度技术化，需要掌握集成/E2E 测试中通常不存在的**高级概念**。
- 涉及**第三方/外部服务**时较难实施。
- 落地时：**调研合适工具 → 定义双方都要遵守的契约 → 规划第一个测试 → 接入 CI/CD → 持续迭代改进**。

### 第 3 章 A technical overview of contract testing（p85）

> [!abstract] 本章主线
> 术语篇：定义 **consumer / provider / contract / contract broker** 四件套 → 画出 **CDCT 生命周期**（5 步）→ 盘点工具 → 对比 **CDCT vs PDCT** 两种路线 → 说明契约测试支持的**通信类型**（REST / GraphQL / 事件驱动）。
> 一句话心法（作者 Lewis Prescott）：契约测试 = **把集成测试倒过来（flipping integration testing upside down）**，像在反向执行集成测试流程。

#### 开篇：集成测试的四个老大难（p85-86）

传统集成测试流程：服务团队（如 API 服务）在开发过程中**自己实现测试** → 测试通过后把 API 部署到**集成环境** → 其他团队再来验证自己的集成是否 OK。

作者在众多大会/聚会上收集到的**真实痛点**（p86）：

1. **Flaky 依赖**，包括第三方依赖
2. **环境搭建与维护问题**
3. **脏的种子数据**（bad seed data）
4. **环境宕机 / 不可靠**

**两种应对路线（原书对比，p86）**：

| 路线 | 做法 | 优点 | 缺点 |
|---|---|---|---|
| **A：离开集成环境** | 加 component 测试、**mock 掉第三方依赖**、去掉对不可靠环境的依赖；例如用 Docker **按需容器化**集成环境 | 可内部、隔离地测，**缩小集成测试范围** | 保真度不如真实环境 |
| **B：全集成环境** | 对着**完全集成**的环境做集成测试 | **置信度最高**，场景最接近生产 | 维护难、昂贵；但团队认为"真实环境带来的信心**胜过**高维护与停机成本" |

> [!note] 契约测试的定位（p86-87）
> 契约测试**比路线 A 省力**，又能**模拟集成环境、保留路线 B 的置信度**。
> 另一句金句（p87）：契约测试的结果给团队提供了"**系统之间的 stack trace**"（跨系统调用栈）—— 它是**极好的跨团队对话启动器**。

**原书故事（p87）**：Web 应用发现响应里某个字段消失了 → Web 开发查代码、确认 API 版本、确认请求没变 → 只能去问 API 团队 → API 团队也觉得自己没改 → 翻近期 commits，发现一个"小而致命"的改动：**字段命名从 camelCase 改成 snake_case**（为了对齐既有 API 文档）→ API 开发者记得发过全技术栈邮件通知破坏性变更，但 Web 开发者没看到。

> [!note] 原书 NOTE（p87）
> **人总会犯错，尤其在沟通上**。任何能改善沟通的工具与流程，都只会是好事。

##### 关于通信类型的总述（p87）

契约测试常与 API 关联，但**不只适用于 REST API**，还支持 **GraphQL 风格**与**消息（message）架构**。核心概念在各种通信类型间通用 → 理解完本章核心概念后，**可直接跳到你所需的那一章**。

#### 3.1 What is a consumer?（p88）

- 日常类比：consumer = **产品或服务的使用者**（你的冰箱、你的保险）。同一产品不同人用法不同 —— 有人买冰箱是为存红酒 + 一个小冷冻格放冰；有人买冰箱冷冻柜是为存新鲜食材 + 冷冻剩菜。
- 软件中的 consumer：**通常是向后端服务发请求的 Web 或移动 App**，但**也可以是调用另一个后端服务的服务**。

> [!note] 原书 DEFINITION（p88，背下来）
> **consumer = 任何向另一个服务发起请求的东西**，无论它是为了**取数据（retrieve data）、提交更新（post an update），还是消费一个事件（consume an event）**。

**为什么叫"消费者驱动"**：因为是 **consumer 在驱动契约**。

| 例子 | 说明 |
|---|---|
| Web 应用请求用户登录数据 | 前端控制用户体验 → **由 Web 应用决定它需要什么数据** |
| 返回数据的服务能决定什么 | 只能决定数据的**类型与结构** |
| 用户关心什么 | 用户**不关心数据怎么结构化**，只关心能不能通过 Web 应用登录 |

> [!info] 建议复习原书图表：第 89 页 - 图 3.1
> consumer 把"请求 + 期望响应"写进契约，契约在 **mock server** 中被创建。
> 核心结论：**契约的源头是消费者代码，不是 provider 文档**。

**作为 consumer 的挑战（原书经验）**：你是整个契约测试过程的驱动力 → **必须说服其他团队 buy-in**。你能创建契约并发布到 broker，但**往往依赖多个团队**才能获益。

**总结**：consumer 是**从服务请求数据的服务使用者**，是**契约测试的驱动力**。

#### 3.2 What is a provider?（p89）

- 类比：电力供应商（energy supplier）—— 给冰箱供电；它必须**兼容所有不同类型的消费产品**，尽管每个产品的功率甚至**插座**都不同。
- 软件中：provider 是请求的另一端，**负责汇总并返回相关数据**。

> [!info] 建议复习原书图表：第 90 页 - 图 3.2
> provider **重放**契约中的请求，并对着**本地运行的服务**验证响应。
> 核心结论：provider 验证打的是**真实本地服务**（不是 mock），这正是它比消费者 mock 更有说服力的地方。

**CDCT 中的双向 mock**：

- consumer **mock 掉** provider；
- provider **mock 掉**自己的下游依赖。

**provider 的协作义务**：

- 必须在契约测试过程中**添加一个指向 consumer 的测试**；
- 如果指向**最新版本的消费者契约**，就会**自动获得更新**；
- 测试失败时团队要讨论：要么 **consumer 改自己的 interaction**，要么 **provider 改自己的实现**。

**总结**：provider 让服务对需要它的人可用、**重放**针对其服务的请求，并成为**契约测试在整个组织内的布道者（ambassador）**。

#### 3.3 What is a contract?（p90）

- 现实定义："一份法律文件，陈述并解释两个不同人或群体之间的正式协议"。软件中同理（少了"法律"这层），而且**多了一层——涉及的应用与服务**，但仍然由人或团队来编写。
- **契约 vs schema（本节最重要的对比，p90-91）**：

| | Schema | Contract |
|---|---|---|
| 定义 | "一个计划或理论的**轮廓/大纲**" | 双方之间的正式协议 |
| 产物 | 如 **JSON Schema**（`https://json-schema.org/`） | Pact 契约 JSON |
| 产生时点 | **开发开始前的规划阶段**就定义好，双方朝同一份 schema 定义努力 | 从消费者**代码**生成 |
| 能力 | 描述 JSON 结构、规则与约束，**前置校验数据** | 包含请求/响应、状态、匹配规则、版本等 |
| **局限** | **schema 无法告诉你消费者怎么用它、哪些字段没被使用**；且**需要团队自建变更与演进机制** | **天然捕获破坏性变更，确保没有消费者被落下** |

> [!warning] 易错点：别把契约当 schema 用
> 二者"听起来很像"，但**决定性的差别**是：schema 只描述形状，**不知道真实使用情况**；契约记录的是**消费者真实发出的请求**，因此能回答"哪些字段真的被用了"。

**契约包含的内容（p91）**：

1. **consumer 与 provider 的名字**
2. 请求所需的**任何状态或数据要求**（state / data requirements）
3. 用于**动态值**的**任何匹配规则**（matching rules）
4. **唯一的契约版本**（unique contract version）
5. **环境与部署标签**（environment and deployment tags）

**Listing 3.1 Pact contract example（原样保留，p92）**：

```json
    "consumer": {     //1
    "name": "Web"
    },
    "provider": {    //1
        "name": "API"
    },
    "interactions": [     //2
    {
        "description": "GET user token",
        "providerState": "user authentication setup",
        "request": {
          "method": "GET",
          "path": "/token/1234",
          "headers": {
            "Accept": "application/json, text/plain, */*"
          }
         },
        "response": {
          "status": 200,
        "headers": {
             "Content-Type": "application/json"
           },
           "body": {
             "token": "bearer xxx"
           },
        "matchingRules": {     //3
          "$.body.token": {
            "match": "type"
          }
        }
      }
    }
   ],
      "metadata": {
        "pactSpecification": {
          "version": "4.0"
        }
      }
    }
```

| 注解 | 含义 |
|---|---|
| `#1` | **参与方**（participants）：consumer 名 + provider 名 |
| `#2` | **interactions 集合**：包含请求、期望响应、description、provider states（第 6 章）、matching rules（第 4 章） |
| `#3` | **matching rules**，用于更灵活的数据匹配 |

> [!tip] 命名约定（原书建议，p92）
> consumer 与 provider 的名字**贯穿整个流程**，所以**一开始就要定好命名约定**（naming convention）。

- `metadata` 部分是 **Pact 框架专有**的元数据（本例 `pactSpecification.version = "4.0"`，即 **Pact Specification** v4）。

**总结**：契约 = 一个 **JSON 对象**，包含 consumer 与 provider 的 interactions，勾勒**请求细节与期望响应数据**，以及**数据准备细节**与**动态响应数据规则**。

#### 3.4 What is a contract broker?（p93）

**为什么需要 broker**：

- 契约要跨仓库、甚至跨**不同仓库托管平台**共享 → 需要一个**中心存储位置**。
- 没有 broker 时传递契约很麻烦：**代码变更会带来不同版本**；即使契约放在源码管理里，也**必须有一个工作流去通知其他团队更新**，并且要有**一致的存储结构**。

**Pact Broker 的定位**：不是"撮合"，而是 **organize and facilitate 契约生命周期**，促进契约在多个开发团队之间的共享。它构建起**团队之间、以及彼此不同数据需求之间的连接网络**。

- **CDCT 中**：consumer 把**含版本和其他元数据的契约**推上 broker；**元数据让 provider 能拉到自己需要验证的那个版本**。

> [!info] 建议复习原书图表：第 94 页 - 图 3.3
> **英国政府**（UK Government）公开的 Pact Broker 实例（`https://mng.bz/dZlQ`），是 Pact Broker 真实使用的范例。
> 核心结论：broker 持有的不只是契约文件，还有**最近一次契约发布时间、webhook 状态、provider 最近一次验证时间**等关系信息。

**broker 的两个关键能力**：

1. **`can-i-deploy`**（Pact 提供的 **CLI 工具**）—— consumer 与 provider 用它**查询 broker，判断契约的验证状态**，从而确认能否安全部署到生产。broker **实际上在固化（cementing）consumer 与 provider 之间的协议**。
2. **告警系统** —— 出现失败时**触发 consumer 与 provider 之间的对话**。

**真实案例：大型在线时尚零售商的多版本 API（图 3.4，p95-96）**：

| 要素 | 事实 |
|---|---|
| 移动端 App | 消费 customer data API 的 **v2** |
| 遗留桌面应用 | 仍使用 **v1** |
| 遗留桌面团队的发布周期 | **6 个月**；从未优先安排迁移到 v2 |
| provider 的做法 | v1 与 v2 **共用一个核心 C# model**（避免重复代码、减少维护两个版本的开发时间） |
| 触发事件 | 发现客户库里进了脏数据 → 想把某个字段改为**必填** |
| 过程 | 改了代码，API 项目内测试都符合新必填字段；但**遗留桌面应用当时不在测试环境**（集成没跑通），且**发布还有几个月**，没人跟进 |
| 结果 | API 带核心 model 更新上线后，**遗留桌面应用开始报错** —— 它的 **PUT 请求没带这个必填字段**而失败 |
| 代价 | 因为遗留应用 6 个月才发一次，API 团队只能**回滚变更，只改 v2** |

> [!warning] 核心结论（p96）
> 必须**搞清楚你所有的消费者**，尤其是那些**出问题后无法快速修复**的消费者。
> 这正是 broker 的价值：它**集中存储契约**、**按版本保存契约状态**、并**展示 provider 所有的消费者关系**。

#### 3.5 Consumer-driven contract testing life cycle（p97）

> [!info] 建议复习原书图表：第 98 页 - 图 3.5
> **CDCT 生命周期全景**：JavaScript Web 应用 → broker → Java API / 事件服务 → 回到 Web 应用用 `can-i-deploy` 验证 → 部署。
> 核心结论：**契约是跨语言的** —— consumer 用 JS、provider 用 Java 完全没问题，因为中间介质是 JSON 契约。

**完整 5 步（p97-98）**：

| 步 | 动作 | 说明 |
|---|---|---|
| 1 | **consumer 发布契约到 broker** | 契约由 consumer 代码中的**测试代码**生成（图 3.6，p99） |
| 2 | **provider 从 broker 拉下并验证契约** | 把请求**重放到本地服务**（图 3.7，p100）；在 CI 中跑时，若无问题则**验证状态在 broker 中被更新** |
| 3 | **consumer 用 `can-i-deploy` 检查契约验证状态** | 在 JavaScript 应用 CI 流水线的**部署阶段**执行（图 3.8，p101） |
| 4 | **consumer 部署变更** | 工具确认 Java API / 事件服务已确认其 HTTP 请求有效且响应匹配后才部署 |
| — | （原书把"验证状态更新"也列为一个步骤，编号在正文里被拆散） | 见下方说明 |

> [!warning] 原文编号问题（显式标注）
> p97-98 的正文步骤编号在 PDF 抽取中被拆成 "1 / 2" 后接独立的 "3. / 4. / 5."，且"验证状态在 broker 中被更新"这一条被插在 2 与 3 之间。
> **按语义还原：① consumer 发布契约 → ② provider 拉取并验证、更新验证状态 → ③ consumer 用 can-i-deploy 检查 → ④ consumer 部署。**
> 图 3.5 的编号与此一致。

**关键细节**：

- 契约可以由 **Web 应用、移动应用或另一个服务**生成。
- broker 中**可以同时存放多个 consumer 的契约**（图 3.6）。
- provider 在 CI 流水线中跑测试时，**若消费者期望没有问题**，契约被成功验证，且**特定版本的验证状态因部署而更新**。
- `can-i-deploy` 检查的是"**Java API 或事件服务是否已确认该 HTTP 请求有效、且响应与期望匹配**"。

> [!note] 为什么需要工具（p101）
> 生命周期每一步单独看都很简单，**复杂度几乎全部来自沟通与协作**：谁来管理多个团队对契约的访问权限？契约放源码管理里怎么在不同项目仓库间高效组织？
> 这些已被 Pact 解决 —— 作者致谢 **DiUS 团队**（**Ron Holshausen、Brent Snook、Beth Skurrie**），**2013 年**做出 Pact（`https://docs.pact.io/history`）。
>
> 微服务架构天然造成**孤岛式、分布式的团队** —— 障碍包括**物理位置、各自独立的 backlog、各自的代码仓库**。有了契约测试，**契约前置定义后团队就能并行工作**；契约测试还促进了关于**契约版本与向后兼容**的深入对话。

#### 3.6 Contract testing tools（p102）

**先看一个"不用工具"的自研方案**（作者真实项目，图 3.9，p102-103）：架构涉及 **Oracle 数据库进程**集成，难点在于确认多个进程是否成功完成。

1. Web 应用（consumer）触发一条消息，被放到**队列**上。
2. 发布到队列上的**消息内容充当契约**，存到 **GitHub 仓库**与数据库服务团队共享。
3. 数据库团队从 provider 侧把该消息契约**投到他们自己的队列**上，触发数据库进程。
4. 最后**轮询数据库**的 `Status` 列，判断消息是否通过。

> [!note] 结论
> 契约测试流程**可以用一个 GitHub 仓库 + 一些自定义代码就跑起来**。关键收益是**明确了"端到端流程各部分谁负责测"的责任边界**。
> 不用工具也能写契约测试，Pact 作者之一提供了示例：`https://github.com/DiUS/diy-contract-example`。

**市面主流工具（p104）**：

| 工具 | 类型 |
|---|---|
| **Pact**（JVM 系语言、**Go**、**JavaScript**、**Python**、**.NET**、**PHP**、**Rust** 等） | 原生契约测试框架 |
| **Spring Cloud Contract** | 原生契约测试框架 |
| **Postman** | 改造型集成测试工具 |
| **JSON Schema** | **仅 schema 校验**（用于对比 schema 校验与契约测试的差别） |

近期新出现的工具（原书提及，p104）：**SauceLabs contract testing**（`https://mng.bz/n0OK`）、**Testsigma CDCT**（`https://mng.bz/r1RX`）、**ContractCase**（contracts by example，`https://case.contract-testing.io/`）。

> [!warning] 该清单不完整
> 原书明确说这份列表 **incomplete**，只是"最常听到的那些"。

#### 3.6.1 Contract-based tools（p104）

契约测试工具**不只是一个"创建与验证契约的框架"**，它还要提供：

- **存储契约的基础设施**
- **与 broker 通信**的能力，以便**在 CI 系统中运行**

> [!tip] 选工具的考量维度（p104）
> 1. **前端/后端应用所用的语言**
> 2. **想采用哪种契约测试路线**（CDCT vs PDCT）
> 3. **社区支持**（需要帮助时能不能找到人）
> 4. **学习曲线**（培训团队的成本）
> 5. **整个端到端流程**如何嵌入你既有基础设施

- **渐进策略**：如果团队已经熟悉 **Postman** 这类既有工具，可以**先改造它走契约测试流程** —— 用现成工具**向管理层证明价值**，证明之后再迁移到原生契约测试工具会**更顺滑**。

**本书选 Pact 的理由**：**多语言支持 + 高社区支持度**，且作者最熟悉。

**工具的两大类别（p105）**：

1. **原生契约测试工具**：Pact、**Spring Cloud Contract** 等
2. **改造型集成测试工具**：**Postman** 等

（详见附录 A 的 A.1 与 A.2。）

#### 3.7 Contract Testing Approaches（p105）

两条主线：**CDCT**（传统的）与 **PDCT**。

##### 3.7.1 Consumer-driven contract testing（p105）

- 起源：**Ian Robinson 在 2006 年**首次发表关于 **consumer-driven contract pattern** 的文章（`https://mng.bz/V205`）。
- 他描述了 **schema 版本化与破坏性变更**的挑战 —— 也就是说**早在 17 年前**（原书用语 "more than 17 years ago"）就指出了这类测试的必要性。
- 但至今 CDCT **仍未进入每一种测试策略**，对大多数项目来说**甚至不在雷达上**。
- 本节不再重复前面已讲过的 CDCT 内容，重点转向 PDCT。

##### 3.7.2 Provider-driven contract testing（p106）

**为什么会出现 PDCT**：

- 主要是因为 **PactFlow 团队发布了 bi-directional contract testing（双向契约测试）** 功能。
- 本章中 **provider-driven 与 bi-directional 两个术语互换使用**。
- 另一个动因：团队想**复用已有的 OpenAPI 文档**，把它扩展用于契约测试以防止破坏性变更。
- 还有一个现实痛点：契约测试给人的印象是**学习曲线陡、见效前投入大**。PDCT 通过 **Pact 适配器（adaptors）** 接入消费者侧既有的测试与 mock 框架来降低门槛。

**PDCT 的核心机制**：

| 侧 | 契约来源 |
|---|---|
| **Provider** | 直接把**已有的 OpenAPI specification** 当契约 |
| **Consumer** | 把**已有的测试 mock 或 stub** 当消费者契约 |

- 由 mock 生成的契约**同样发布到 broker**（和 CDCT 一样）。
- **契约数量差异（关键对比）**：**CDCT 只生成 1 份契约**；**PDCT 生成 2 份** —— 消费者一份、provider 一份。

**PDCT 生命周期 5 步（图 3.10，p106-107）**：

1. 维护 JavaScript 应用的 **consumer 发布契约到 broker**。
2. **独立地**，维护 Java API 或事件服务的 **provider 也把自己的 OpenAPI 规范发布到 broker**（该规范已由 provider 用 **ReadyAPI、REST Assured、Dredd 或 Postman** 等工具测过）。
3. **broker（如 PactFlow）把消费者契约与 provider 的 OpenAPI 规范进行比对**，并**更新验证状态**。
4. consumer 用 **`can-i-deploy`** 检查 broker 中的验证状态。
5. consumer 部署变更。

> [!info] 建议复习原书图表：第 107-111 页 - 图 3.10 ~ 图 3.14
> - 图 3.11：HTTP 响应已用 **Cypress** 等既有框架被 mock 出来 → 该 mock 响应**直接成为 Pact 契约里的期望响应**。
> - 图 3.12：Java API 服务**独立生成** OpenAPI 规范；覆盖规范中所有 path 的 API 测试**对本地运行的服务跑** → 规范与测试结果一起发布到 broker。
> - 图 3.13：**broker 比对**消费者 mock 契约 与 OpenAPI 规范的测试结果。
> - 图 3.14：Web 应用在自己的 CI 流水线里用 `can-i-deploy` 判断能否安全部署。
>
> 核心结论：**PDCT 把"provider 重放请求"换成了"broker 比对两份契约"** —— 这是它与 CDCT 最本质的区别。

> [!warning] 商业限制（原书明确，p108）
> **PDCT / bi-directional 方式仅在 PactFlow 的 team plan 中受支持**（开源 Pact Broker 不支持）。

**PDCT 的收益（BENEFITS OF PDCT，p111）**：

1. 用**既有的 mock 与 stub** 生成契约 → **额外时间与精力极少**。
2. **降低学习曲线** —— 团队可以把既有心智模型改造一下就纳入契约测试。
3. 能对**所有暴露 OpenAPI 规范的集成系统**采用契约测试。
4. 对**已经在用 schema 断言**的团队，是**自然的演进路径**。
5. **令人兴奋的潜力：把第三方 provider 纳入这类测试** —— 作者访谈中大家常说第三方 provider 是他们的**核心挑战**。

**PDCT 的挑战（CHALLENGES OF PDCT，p111-112）**：

| 挑战 | 说明 |
|---|---|
| **失去宽松匹配** | 用适配器从 mock 生成契约的消费者**失去了 loose matching 功能** —— 而该功能支持更灵活的数据匹配，**消除了静态响应数据（例如日期字段）带来的摩擦** |
| **保障度低得多** | 验证状态**只是 provider 声明"该 OpenAPI 规范 interaction 的测试状态"的一个 flag**，**而不是 CDCT 那样的深度比对** |
| **看不到消费者使用方式** | PDCT **不提供 API 被消费者如何使用的洞察** |
| **效率较低** | 用 Postman 这类 provider 集成工具**需要独立于测试本身启动应用**，不如原生 Pact 那样能本地跑测试高效 |
| **调试更难** | 如果**测试与代码分离存放**，出问题更难定位 |

#### 3.8 Communication types supported by contract testing（p112）

##### 3.8.1 GraphQL（p112）

- GraphQL 的接口与 REST 非常相似，但**多了一层查询语言**，用于请求和更新**特定的数据片段**。
- 这个设计让消费者在"请求什么"上**灵活得多** —— 例如 Web 应用走 REST 时**可能收到它根本不需要的数据**。
- 为了支持真正的消费者驱动方式，**Pact 提供了专门针对 GraphQL interaction 的 wrapper** —— 第 7 章展开。

##### 3.8.2 Event-driven systems（p113）

- 基于消息的通信提供**异步能力**：消息传到**消息队列**，由**已订阅的另一个服务**消费。
- **术语冲突警告**：事件领域也用 "consumer" 这个词 → 解释它与契约测试的关系**可能相当棘手**。

> [!note] 为什么事件是很好的契约测试切入点（p113）
> 事件是**小而简洁**、在应用间传递的对象。
> **唯一前提**：你必须**把消息对象从底层事件技术中抽象出来** —— 要把"处理特定工具协议层的代码"（例如 **AWS lambda handler**、**AWS SNS topic**）与"处理消息体的那段代码"**分开**。

**事件驱动契约测试生命周期 4 步（图 3.15，p113）**：

1. **event consumer 把消息内容作为契约发布到 broker**。
2. **event producer 从契约存储 broker 拉下期望的消息**，并**拿它与自己实际产生的消息体做验证**。
3. event consumer 用 **`can-i-deploy`** 检查 broker 中的验证状态。
4. event consumer 部署变更。

- 原书提及：像 **Protocol Buffers**（`https://protobuf.dev/`）这样的工具可以作为一种**静态共享消息格式**的方式缓解这类问题。
- 第 8 章会用 **ActiveMQ、Kafka、Rabbit** 等事件驱动架构展开。

#### 本章小结（Summary，p114-115）

- **consumer** 是服务的使用者，也是契约测试的拥有者。
- **provider** 让服务可用，并通过验证消费者契约获得对自身实现的信心。
- **contract** 是消费者与 provider 服务交互的一种表示。
- **broker** 是集中存储契约、让 consumer 与 provider 保持一致的中心位置。
- 契约测试生命周期**通过契约存储**（contract store）把 consumer 与 provider 的 **CI 工作流**串起来。
- PDCT 生命周期在团队之间传递契约，稳定、可靠地为集成提供信心。
- 契约工具与 schema 工具都致力于**跨多种语言与通信类型**提供框架与基础设施。
- **Pact 是实现 PDCT 最流行的契约测试框架**；**PactFlow（team plan）支持 PDCT**。
- **GraphQL** 请求通过**包装 GraphQL 层**来支持。
- **事件驱动系统**通过**mock 消息体（独立于消息技术）**来支持。

> [!warning] 原文疑误（显式标注，不替原文圆过去）
> Summary 第一条原文为：*"A consumer is a user of a service and **the owner of the contract tests in PDCT**"*。
> 但本章 3.7.2 明确指出 PDCT 中消费者是用**既有 mock/stub** 生成契约，而"**consumer 拥有契约测试**"是 **CDCT** 的特征（见 3.1、1.4.1、2.6.3）。
> **此处 "PDCT" 应为 "CDCT" 之误。** 同理，Summary 倒数第三条说 *"Pact is the most popular contract testing framework to implement PDCT"*，与 3.7.2 "Pact 支持 CDCT，PDCT 需 PactFlow team plan" 的表述也不完全一致，复习时以正文为准。

---

## Part 2 消费者驱动契约测试（CDCT）

> [!tip] Part 2 导航（原书 p116-117）
> - 第 4 章：Web 应用 consumer ↔ 数据 provider，用 **Pact + JavaScript**；并把契约存进 Pact Broker。
> - 第 5 章：Android 移动 App consumer，**Pact + Java/Kotlin**。
> - 第 6 章：provider 侧测试（CDCT 两侧都要写），引入 **provider states**。
> - 第 7 章：**GraphQL** 层。
> - 第 8 章：**事件驱动架构**。
> - 第 9 章：契约的存储与托管选项（本书用 PactFlow）。
> - 第 10 章：**GitHub Actions** 接入 CI/CD，含 webhooks、`can-i-deploy`、记录 release/deployment、版本化等高级配置。
> - 部分章节带 **chapter exercises**（习题），答案在附录 C。

### 第 4 章 Implementing consumer-driven contract testing for web applications（p118）

> [!abstract] 本章主线
> 五条写消费者契约测试的准则 → 搭 **pact-js** 环境 → 用 **Movies API 示例项目**写出第一个 pact-js 消费者契约测试 → 生成契约 → **发布到 PactFlow** → 提交 GitHub。
> 本章是全书**第一份可运行代码**，务必把 `PactV3` 的 `uponReceiving / withRequest / willRespondWith / executeTest` 四段式 DSL 记牢。

> [!tip] 前置提醒（原书 p118）
> 动手前先确认你已经理解 **Why** 与核心概念；必要时回头重读前 3 章。
> **Pact**（`https://docs.pact.io/`）是一个 **code-first 工具**，用于通过契约测试来测试 **HTTP 与 message 集成**。

#### 4.1 Guidelines in writing consumer contract tests（p119）

> [!warning] 两个基础定义（原书 p119，别混）
> - **flaky（不稳定）**：在**没有改动代码或环境**的情况下产生**不一致结果**的测试 —— 跑几次可能过、可能挂。
> - **brittle（脆弱）**：因**小的代码改动或其他系统的改动**而失败的测试，且**难以维护**。
>
> 契约测试**同样会**变得 flaky 和 brittle。后果：团队对测试失去信心；调试和修复会**吞噬宝贵的开发时间**，拖慢发布周期。
> 契约测试是应用的**关键安全网**，结构不好会产生**假阳性/假阴性**，**掩盖真实问题**。

五条准则：

1. **The focus of a consumer contract test**
2. **The importance of using mocks instead of stubs**
3. **Using loose matchers to avoid high coupling**
4. **The importance of writing isolated contract tests**
5. **Using can-i-deploy to verify that you can safely deploy to production**

##### 4.1.1 The focus of a consumer contract test（p120）

- 唯一焦点：**当消费者向 provider 服务请求数据时，一切都按契约约定进行**。
- 类比：像**大楼门口的保安** —— 确保每个人都遵守工作合同里定下的规则，**抓住消费者"请求数据的方式"与"期望返回什么"上的错误或误解**。
- **不深挖** provider 内部的功能细节；只关注**消费者需要什么**、并检查**是否拿到了**。

> [!note] Pact 官方经验法则（必背，`https://docs.pact.io/consumer`）
> 问自己：**"如果我不包含这个场景，会漏掉消费者里的什么 bug，或对 provider 响应方式的什么误解？"**
> 如果答案是"**没有（none）**"，**就不要包含它**。

##### 4.1.2 The importance of using mocks instead of stubs（p120）

**test doubles**（测试替身，像电影里的特技替身）里的两种技术 —— 在契约测试中**必须分清**：

| | **Mock** | **Stub** |
|---|---|---|
| 定义 | 真实组件（如数据 provider 或对象）的**替代品**，某个函数/方法依赖它 | 组件的**简化版本**，提供**预先决定的响应** |
| 行为 | **模仿**真实组件的行为，但**不具备真实功能** | 没有完整功能，按**预定义脚本或规则集**响应 |
| 期望在哪里设置 | 写测试时**你必须自己设置**对该组件的期望 | **通常已提前创建好**，预编程的响应**位于你的测试之外** |
| **是否校验测试行为** | **会校验（validates）** | **不会校验** |

**为什么契约测试要 mock 而不是 stub（关键结论）**：**mock 会校验你的测试行为，stub 不会**。

> [!info] 建议复习原书图表：第 122 页 - 图 4.1
> 用 Pact 写消费者契约测试的流程：① 初始化 mock provider → ② 设置消费者对 mock provider 的期望 → ③ 让消费者调用 mock provider；mock 校验测试，**成功则生成契约，失败则测试失败且不生成契约**。
> 核心结论：**mock provider 会在你注册的 interaction/期望有任何错误时让测试失败**；而 stub **会绕过这个错误** —— 这**彻底背离了契约测试的目的**。

- 本书选 Pact 的原因之一：**Pact 能轻松提供 mock provider**。

##### 4.1.3 Using loose matchers to avoid high coupling（p123）

**耦合的乐高类比**：

| 场景 | 乐高类比 | 契约测试中的表现 |
|---|---|---|
| **高耦合** | 积木**紧密咬合**，拆掉或改动一块**整个结构就塌** | provider 的一个小改动（**哪怕只是它返回的数据**）就让消费者契约测试**失败** |
| **低耦合** | 每块积木**自包含**，不严重依赖其他块，可轻松组装/拆解 | 只校验"交互的形状"而非实际数据 |

> [!warning] 高耦合是契约测试变 flaky/brittle 的主因
> 不小心的话，契约测试会**重蹈 flaky 集成测试的覆辙**。
> 延伸阅读：Martin Fowler 的 **"Tolerant Reader"**（`https://martinfowler.com/bliki/TolerantReader.xhtml`），原书明确推荐。

**loose matchers（宽松匹配器）**：让消费者**校验交互的形状（shape）而不是实际返回的数据**。形式包括 **type-based matching（基于类型）**、**arrays**、甚至**普通正则表达式**。

```js
const EXPECTED_BODY = {
  id: like(1),
  username: like('marie'),
  fullname: like('marie cruz')
}
```

| 要点 | 说明 |
|---|---|
| 语义 | 该对象代表消费者期望的**数据形状**；消费者只关心 `id` 是整数、`username` / `fullname` 是字符串 |
| 反例 | 如果 provider 侧的 `id` 变成了 **string**，契约**会失败**（类型不匹配） |

> [!warning] 宽松匹配不是"处处都宽松"
> 必须**按字段逐个判断（on a field-to-field basis）**。如果你**确实关心某些字段返回的具体数据**，那就**不要用** loose matchers。
> Pact 推荐的第二个自检问题：**"如果我把它调得更宽松/更严格，我会漏掉/防止什么 bug？"**

##### 4.1.4 The importance of writing isolated contract tests（p124）

- 契约测试位于修订版金字塔的 **unit 之上**，因此**具备类似单元测试的特质**：应**隔离验证**，**不依赖先前交互的上下文或结果**。
- **依赖前序测试结果的契约测试是 brittle 的**，会让你回到 brittle 集成测试的状态。

**但有些交互要求 provider 处于特定状态** —— 例：Web 应用发 `GET` 获取产品列表，前提是**产品已存在**。

> [!info] 建议复习原书图表：第 125 页 - 图 4.2
> **provider states** 的作用：确保 provider 在消费者契约测试所需的**正确状态/前置条件**下。图中设了一个名为 **"create user"** 的 provider state —— 它创建消费者所需的数据，保证消费者发 `GET` 取某个用户时**总有正确数据可用**。
> 核心结论：**provider states 是"让 provider 测试可重复"的手段，是隔离性的保障而非破坏**。第 6 章详述。

##### 4.1.5 Using can-i-deploy to verify that you can safely deploy to production（p126）

- 场景：消费者改了应用代码 → 跑契约测试 → provider 验证了新契约 → **检测到消费者变更不兼容！**
- **安全机制**：消费者用 Pact 提供的 **`can-i-deploy` 命令**（作为契约验证的一部分）来确认自己的契约是否已被验证。

> [!info] 建议复习原书图表：第 126 页 - 图 4.3
> 消费者构建流水线中接入契约验证 + `can-i-deploy`。
> 核心结论：图中**契约验证失败 → 不能把新变更部署到生产**。第 10 章详述用法。

#### 4.2 Contract testing tooling setup for the consumer（p126）

- Pact 是**当前的 de facto（事实标准）契约测试工具**；支持 **Java、JavaScript、Go、Python** 等多种语言（`https://docs.pact.io/roadmap/feature_support`）。
- **关键收益**：若你的消费者与数据 provider 用不同语言（组织中很常见），你**可以用与应用代码相同的语言**写契约测试 → **易于维护、便于与开发者协作**。
- 原书立场：**写自动化测试本身就是一项软件开发活动**。
- 本章聚焦 **pact-js**（JavaScript 版）。在线文档（`https://mng.bz/5OGz`）可能更新，务必常查。

> [!tip] 语言覆盖说明
> 难以覆盖 Pact 支持的所有语言，本书只讲 pact-js；其他语言见 **4.3.5** 与 `https://docs.pact.io/implementation_guides/`。

##### 4.2.1 Requirements（p127）

| 依赖 | 说明 |
|---|---|
| **Node（LTS 版本）** | 必需 |
| **Git + GitHub 账号** | 可选但**推荐**（便于跟踪你的改动） |
| **Visual Studio Code** | 或其他可视化代码编辑器（示例以 VS Code 展示） |

- Node 与 pact-js 的完整安装细节见**附录 B 的 B.1、B.2**。
- 示例项目：`https://github.com/mdcruz/pact-js-example/`（可 fork 或下载；fork/下载指引见 **B.3 / B.4**）。
- 拿到本地副本后，切到一个新分支：

```bash
git checkout setup-contract-tests-consumer
```

#### 4.3 Consumer contract tests between a web application and data provider（p128）

**示例设定**：Web 应用 ↔ **Movies API**。Web 应用是 **consumer**，Movies API 是 **provider**；provider 的职责是返回**不同电影及其上映年份**。

**项目结构（原样保留）**：

```
> consumer-web
> data
> provider
package.json
package-lock.json
README.md
```

> [!warning] 现实 vs 示例
> 现实中 consumer 与 provider **几乎肯定不在同一个项目里**（尤其采用微服务架构后）。本例为了便于理解，**刻意放在同一个 GitHub 项目**中。

##### 4.3.1 Movies API overview（p128）

Movies API 有**四个重要文件**：

| 文件 | 职责 |
|---|---|
| `movies.json` | 包含电影**静态数据**的 JSON 文件 |
| `movies.js` | 一个**类**，代表一部电影以及用户可执行的操作 |
| `provider.js` | 包含搭建示例 API 的**全部逻辑** |
| `provider-service.js` | **主入口**，用于启动 API |

> [!info] 建议复习原书图表：第 129 页 - 图 4.4
> Movies API（provider 项目）四个文件的全览。
> 核心结论：这个示例 API **不连数据库**，数据来自 `data/movies.json` 静态文件 —— 这是为了让 provider 验证可重复而做的简化。

**MOVIES.JSON（原样保留，p130）**：

```json
[
  { "id": 1, "name": "The Shawshank Redemption", "year": 1994 },
  { "id": 2, "name": "The Dark Knight", "year": 2008 },
  { "id": 3, "name": "Amelie", "year": 2001 },
  { "id": 4, "name": "Fight Club", "year": 1994 },
  { "id": 5, "name": "The Lion King", "year": 1994 }
]
```

**MOVIES.JS（原样保留，p130）**：

```js
class Movie {
  constructor() {
    this.movies = [];
  }
  getMovies() {
    return this.movies;
  }
  getMovieById(id) {
    return this.movies.find((movie) => parseInt(id) == movie.id);
  }
  getMovieByName(name) {
    return this.movies.find(movie => movie.name === name)
  }
  insertMovie(movie) {
    this.movies.push(movie);
  }
  getFirstMovie() {
    return this.movies[0];
  }
}
module.exports = Movie;
```

| 方法 | 用途 |
|---|---|
| `getMovies` | 取回所有电影 |
| `getMovieById` | 按给定 ID 查找并返回匹配的电影 |
| `getMovieByName` | 按给定名称查找并返回匹配的电影 |
| `insertMovie` | 插入一部新电影 |
| `getFirstMovie` | 取回第一部电影 |

> [!note] 原书自述
> 这只是示例项目，已尽量简化；**真实项目中这些函数会有错误处理和单元测试**。

**PROVIDER.JS**

两个主要职责（图 4.5，p132）：① 创建从 `movies.json` 导入示例数据集的函数；② 创建 movies API 并**暴露不同的端点**。

导入数据的函数（**原样保留**，p133）：

```js
const importData = () => {                          //1
  const data = require('.././data/movies.json');   //1
  data.reduce((a, v) => {   //1          
    v.id = a + 1;   #1                
    movies.insertMovie(v);   //1
    return a + 1;   //1
  }, 0);   //1
};   //1
```

`#1` = 把默认数据加载进 Movies 类。

用 **Express 框架**（`https://expressjs.com/`）创建 API 并暴露端点（**原样保留**，p133）：

```js
...
const movies = new Movies();
server.get('/movies', (req, res) => {
  res.send(movies.getMovies());
});
server.get('/movie/:id', (req, res) => {
  const movie = movies.getMovieById(req.params.id);
  if (!movie) {
    res.status(404).send('Movie not found');
  } else {
    res.send(movie);
  }
});
...
```

| 路由 | 行为 |
|---|---|
| `GET /movies` | 返回**全部**电影 |
| `GET /movie/:id` | `:id` 是**路由参数**（捕获 URL 该位置的值）；`/movie/1` → "The Shawshank Redemption"；`/movie/1000` → 返回 `Movie not found` 错误 |

**PROVIDER-SERVICE.JS（原样保留，p134）**：

```js
const { server, importData } = require('./provider');
const port = process.env.PORT || 3000;
importData();
server.listen(port, () => console.log(`Listening on port ${port}...`));
```

**启动步骤**：

1. 安装依赖：`npm install`
2. 本地启动 provider 服务：

```bash
npm run start:provider
```

3. 应打印：

```
Listening on port 3001...
```

`start:provider` 是 `package.json` 的自定义脚本（**原样保留**，p134）：

```json
"scripts": {
    "start:provider": "cross-env PORT=3001 node provider/provider-service.js"
  }
```

| 要点 | 说明 |
|---|---|
| `PORT=3001` | 指定环境变量 `PORT` 并设为 **3001** |
| **`cross-env`** | 确保该命令**在任何操作系统下都能工作**，**尤其 Windows 机器** |
| `node` | 执行 `provider-service.js` |

4. 浏览器访问 `localhost:3001/movies` 应看到电影列表（p135）：

```json
// 20231007002601
// http://localhost:3001/movies
[
  { "id": 1, "name": "The Shawshank Redemption", "year": 1994 },
  { "id": 2, "name": "The Dark Knight", "year": 2008 },
  { "id": 3, "name": "Amelie", "year": 2001 },
  { "id": 4, "name": "Fight Club", "year": 1994 },
  { "id": 5, "name": "The Lion King", "year": 1994 }
]
```

- 想加电影就改 JSON 文件；**按 Ctrl-C 停掉服务再重启**才能看到改动。

##### 4.3.2 Web application overview（p135）

- 真实项目会有 UI 展示电影列表；本例简化为**暴露 UI 需要的那些函数**。
- HTTP 客户端用 **axios**（`https://axios-http.com/`）——流行的 **promise-based** HTTP 客户端。
- `consumer-web/consumer.js`（**原样保留**，p136）：

```js
const axios = require('axios');

const fetchMovies = async (url) => {
  const response = await axios
    .get(`${url}/movies`)
    .then((res) => res.data)
    .catch((err) => err.response);
  return response;
};
...
const deleteMovie = async (url, id) => {
  const response = await axios
    .delete(`${url}/movie/${id}`)
    .then((res) => res.data.message)
    .cath((err) => err.response.data.message);
  return response;
};
```

| 函数 | 行为 |
|---|---|
| `fetchMovies` | 对传入 URL 后接 `/movies` 发 **GET**，返回响应；**出错则返回错误信息** |
| `deleteMovie` | 对传入 URL 后接 `/movie/${id}` 发 **DELETE**；找到 → 返回"已删除"消息；不存在 → 返回"未找到"消息 |

> [!warning] 原文代码疑误（显式标注）
> 上面 `deleteMovie` 中的 **`.cath(...)`** 应为 **`.catch(...)`**（同一文件里 `fetchMovies` 用的是正确的 `.catch`）。
> 这是原书代码清单的笔误，按原样保留，实际使用时需改为 `.catch`。

##### 4.3.3 Consumer contract（p136）

按第 2 章所述，**CDCT 中由 consumer 指定契约**。示例中对 Movies API 的 6 个场景（**原样保留**，p136-138）：

```
1. Scenario: Get all movies
Given there is a movies API
When the consumer fetches all movies
Then the movies API should return a status code of 200
And for each movie, it should return the ID, name, and the year it was released.

2. Scenario: Get a single movie
Given there is a movies API
When the consumer fetches a single movie
Then the movies API should return a status code of 200
And the ID, name, and year the movie was released.

3. Scenario: Add a new movie
Given there is a movies API
When the consumer adds a new movie by specifying the movie name and date
Then the movies API should accept the movie
And return a status code of 201.

4. Scenario: Add an existing movie
Given there is a movies API
When the consumer adds an existing movie by specifying the movie name and date
Then the movies API should return a status code of 409
And the movies API should return a suitable error message.

5. Scenario: Delete a nonexistent movie
Given there is a movies API
When the consumer deletes a new movie that doesn't exist
Then the movies API should return a status code of 404
And the movies API should return a suitable error message.

6. Scenario: Delete an existing movie
Given there is a movies API
When the consumer deletes an existing movie
Then the movies API should return a status code of 200.
```

| 场景 | 方法/路径 | 期望状态码 |
|---|---|---|
| 1 Get all movies | `GET /movies` | **200** |
| 2 Get a single movie | `GET /movie/:id` | **200** |
| 3 Add a new movie | `POST`（传 name + date） | **201** |
| 4 Add an existing movie | `POST` | **409** + 合适的错误消息 |
| 5 Delete a nonexistent movie | `DELETE` | **404** + 合适的错误消息 |
| 6 Delete an existing movie | `DELETE` | **200** |

> [!note] 为什么这些是好候选（p138）
> 它们定义的是**消费者对数据 provider 的期望**，**不描述 provider 的功能实现**。
> 例：场景 4、5 只要求 provider 返回**正确的状态码 + 一条合适的错误消息** —— **如果 provider 改了错误消息的文案，契约仍应通过**，因为消费者**不关心错误消息的实际值**。

##### 4.3.4 Writing the first consumer contract test（p138）

代码分成五块：① 导入依赖 → ② 设置 mock provider → ③ 注册消费者对 provider 的期望 → ④ 让消费者调用 mock provider → ⑤ 验证测试并生成契约。

**IMPORTING THE REQUIRED DEPENDENCIES（原样保留，p138）**

在 `consumer-web` 文件夹下新建 `consumer-contract.spec.js`：

```js
const path = require('path');
const { fetchMovies } = require('./consumer');
const { PactV3, MatchersV3 } = require('@pact-foundation/pact');
```

| 依赖 | 用途 |
|---|---|
| `path` | 管理契约文件的**目录命名**（Pact 生成的契约要存起来） |
| `fetchMovies` | 实际的消费者函数（目前只需要这一个） |
| `PactV3` + `MatchersV3` | 来自 `@pact-foundation/pact` |

**SETTING UP THE MOCK PROVIDER（原样保留，p139）**

```js
const provider = new PactV3({
  dir: path.resolve(process.cwd(), 'pacts'),
  consumer: 'WebConsumer',
  provider: 'MoviesAPI',
});
```

| 参数 | 说明 |
|---|---|
| `dir` | 契约存放目录 = 当前工作目录下的 **`pacts` 文件夹**；**不存在会自动创建** |
| `consumer` | `'WebConsumer'` |
| `provider` | `'MoviesAPI'` |

> [!note] 命名贯穿全局
> 这两个名字会在**契约生成的全过程**、以及**上传契约到 Pact Broker** 时被使用。

**REGISTERING THE CONSUMER EXPECTATION**

先用 **Jest**（`https://jestjs.io/`）的 `describe` 搭结构（**原样保留**，p140）：

```js
describe('Movies API', () => {
  describe('When a GET request is made to /movies', () => {
    test('it should return all movies', () => {
 //1
    });
  });
});
```

`#1` = 我们的第一个测试放这儿。

| 层级 | 含义 |
|---|---|
| 顶层 `describe` | 说明测试针对 **movies API** |
| 内层 `describe` | 具体场景（场景 1） |
| `test` 块 | 真正的测试 |

注册 interaction（**原样保留**，p140）：

```js
test('it should return all movies', () => {
   provider
     .uponReceiving('a request to all movies')
     .withRequest({
        method: 'GET',
        path: '/movies',
      })
      .willRespondWith({
        status: 200,
        body: MatchersV3.eachLike(EXPECTED_BODY),
      });
    });
 });
```

| DSL 方法 | 作用 |
|---|---|
| `uponReceiving('...')` | 传入**场景名**（字符串）；建议命名**易懂** |
| `withRequest({...})` | 传入 **HTTP 请求信息**（本例 `GET /movies`） |
| `willRespondWith({...})` | 传入 **HTTP 响应细节**（本例 `status: 200` + body） |

在测试外声明期望体（**原样保留**，p141）：

```js
const EXPECTED_BODY = { id: 1, name: "My movie", year: 1999 };
```

- `EXPECTED_BODY` 的**具体值可以随便改，只要数据类型匹配**。
- 用 **`MatchersV3.eachLike`** 匹配规则保证**所有值的类型都匹配** → provider 返回**不同的值但类型相同**时测试仍通过。
- **如果 movie ID 从 integer 变成 string，匹配规则会失败，契约测试会抛错**。

> [!note] 核心结论（p141）
> 契约测试中消费者**更应关心数据的形状而非数据本身** —— 这就是 **loose matching**。

**CALLING THE CONSUMER AGAINST THE MOCK PROVIDER（原样保留，p141）**

```js
await provider.executeTest(async mockProvider => {
    const movies = await fetchMovies(mockProvider.url);
})
```

- `provider.executeTest` 提供一个**动态 mock provider**，它被传入 `fetchMovies`。
- mock provider 的可用属性之一是 **URL 本身** → 传给 `fetchMovies`；**消费者测试的 URL 变成 mock provider 的 URL**，这**可能需要一些重构让代码更可测**。

**VERIFY THE TEST AND CONTRACT GENERATION（原样保留，p142）**

```js
await provider.executeTest(async mockProvider => {
    const movies = await fetchMovies(mockProvider.url);
    expect(movies[0]).toEqual(EXPECTED_BODY);
});
```

用 Jest 的 `expect(...).toEqual(...)` 比对**消费者实际拿到的数据**与**我们定义的期望数据**。

**完整测试文件（原样保留，p142）**：

```js
const path = require('path');
const { fetchMovies } = require('./consumer');
const { PactV3, MatchersV3 } = require('@pact-foundation/pact');

const provider = new PactV3({
  dir: path.resolve(process.cwd(), 'pacts'),
  consumer: 'WebConsumer',
  provider: 'MoviesAPI',
});

const EXPECTED_BODY = { id: 1, name: "My movie", year: 1999 }

describe('Movies Service', () => {
  describe('When a GET request is made to /movies', () => {
    test('it should return all movies', async () => {
      provider
        .uponReceiving('a request to all movies')
        .withRequest({
          method: 'GET',
          path: '/movies',
        })
        .willRespondWith({
          status: 200,
          body: MatchersV3.eachLike(EXPECTED_BODY),
        });
      await provider.executeTest(async mockProvider => {
        const movies = await fetchMovies(mockProvider.url);
        expect(movies[0]).toEqual(EXPECTED_BODY);
      })
    });
  });
});
```

**加运行脚本（原样保留，p143）**：

```json
"scripts": {
    "start:provider": "cross-env PORT=3001 node provider/provider-service.js",
    "test:web:consumer": "jest consumer-web/consumer-contract.spec.js"
  }
```

**运行**：

```bash
npm run test:web:consumer
```

> [!info] 建议复习原书图表：第 143 页 - 图 4.6
> 消费者契约测试的运行输出（1 个测试通过）。
> 核心结论：**测试跑完的同时 Pact 会生成契约**并存到 `pacts` 目录 —— 契约是测试的**副产物**，不是手写文档。

生成的目录结构：

```
> consumer-web
> data
> pacts
  { } WebConsumer-MoviesAPI.json
> provider
package.json
package-lock.json
README.md
```

**生成的契约（原样保留，p144）**：

```json
{
  "consumer": {
    "name": "WebConsumer"
  },
  "interactions": [
    {
      "description": "a request to all movies",
      "request": {
        "method": "GET",
        "path": "/movies"
      },
      "response": {
        "body": [
          {
            "id": 1,
            "name": "My movie",
            "year": 1999
          }
        ],
        "headers": {
          "Content-Type": "application/json"
        },
        "matchingRules": {
          "body": {
            "$": {
              "combine": "AND",
              "matchers": [
                {
                  "match": "type",
                  "min": 1
                }
              ]
            }
          }
        },
        "status": 200
      }
    }
  ],
  "metadata": {
    "pact-js": {
      "version": "12.1.0"
    },
    "pactRust": {
      "ffi": "0.4.9",
      "models": "1.1.11"
    },
    "pactSpecification": {
      "version": "3.0.0"
    }
  },
  "provider": {
    "name": "MoviesAPI"
  }
}
```

> [!note] 契约内容清单（p143）
> 契约应包含：**consumer 与 provider 名字**、**已注册的 interaction**、**对 provider 期望的请求与响应细节**、**指定的 matching rules**，以及**其他相关 metadata**。
>
> **版本快照（真实数值，值得记住）**：`pact-js 12.1.0`、`pactRust.ffi 0.4.9`、`pactRust.models 1.1.11`、`pactSpecification 3.0.0`。

> [!warning] 注意：与第 3 章 Listing 3.1 的规范版本不同
> 第 3 章示例契约的 `metadata.pactSpecification.version` 是 **4.0**，本章实际生成的是 **3.0.0**（pact-js 12.1.0 生成）。
> **这属于工具版本差异，不是矛盾**，但复习时要知道 **Pact 规范有 v3 / v4 两代**。

##### 4.3.5 Other programming languages（p145）

- 本书只演示 JavaScript，但 Pact 还支持 **Java、C#、Ruby、Python** 等。
- 各语言实现指南：`https://docs.pact.io/implementation_guides/`

#### 4.4 Publishing the contract to Pact Broker（p145）

- 契约生成后需上传到**中心位置 —— Pact Broker**（见 3.4）。可以自建，本例用 **PactFlow**（`https://pactflow.io/`）。
- **PactFlow 是全托管的 Pact Broker**，帮你和团队轻松上手 Pact。
- **免费 starter plan**：**最多管理 2 份契约 + 无限用户**（`https://pactflow.io/try-for-free/`）。与开源 Pact Broker 的差别见第 9 章。

> [!info] 建议复习原书图表：第 146-147 页 - 图 4.7 / 图 4.8
> 图 4.7 = PactFlow 登录后的**落地页**（自带示例契约，展示不同 consumer/provider 之间的契约测试如何工作）。
> 图 4.8 = **Settings 页面**，从这里取 **API Tokens** 与 **PactFlow base URL**。
> 核心结论：上传契约只需要两个值 —— **base URL** 与 **API token**。

**导出环境变量（原样保留，p147）**：

```bash
# Mac
export PACT_BROKER_BASE_URL=<YOUR_BASE_URL>
export PACT_BROKER_TOKEN=<YOUR_TOKEN>

# Windows
set %PACT_BROKER_BASE_URL%=<YOUR_BASE_URL>
set %PACT_BROKER_TOKEN%=<YOUR_TOKEN>
```

**验证是否导出成功（原样保留，p148）**：

```bash
# Mac
echo $PACT_BROKER_BASE_URL
echo $PACT_BROKER_TOKEN

# Windows
echo %PACT_BROKER_BASE_URL%
echo %PACT_BROKER_TOKEN%
```

**新增发布脚本（原样保留，p148）**：

```json
"scripts": {
    "start:provider": "cross-env PORT=3001 node provider/provider-service.js",
    "test:web:consumer": "jest consumer-web/consumer-contract.spec.js",
    "publish:pact": "pact-broker publish ./pacts --consumer-app-version=1.0.0 --tag=main --broker-base-url=$PACT_BROKER_BASE_URL --broker-token=$PACT_BROKER_TOKEN"
  }
```

| 参数 | 说明 |
|---|---|
| `pact-broker publish ./pacts` | 发布 `pacts` 文件夹中的契约（**安装 Pact 库时自带该命令**） |
| `--consumer-app-version=1.0.0` | 消费者应用版本，本章**先硬编码为 1.0.0**；**第 10 章**会讲如何设置更好的版本 |
| `--tag=main` | 打标签 `main` |
| `--broker-base-url` / `--broker-token` | 传入刚才设置的环境变量 |

**发布**：

```bash
npm run publish:pact
```

> [!info] 建议复习原书图表：第 149-150 页 - 图 4.9 / 图 4.10
> 图 4.9 = 终端里的发布输出；图 4.10 = PactFlow 中出现的新契约，**状态为 `Unverified`**。
> 核心结论：`Unverified` 是因为 **provider 还没从它那侧验证这份契约** —— 契约测试到此**只完成了一半**，下一半在第 6 章。

##### 4.4.1 Committing all changes to GitHub（p150）

```bash
git add .
git commit -m "added consumer contract tests"
git push origin setup-contract-tests-consumer
```

> [!note] 本章遗留
> 4.3.3 定义的 6 个场景**本章只实现了场景 1**；其余场景**需要 provider states**（第 6 章）才能写。

#### 本章小结（Summary，p150）

- 契约测试的焦点是**验证消费者需要什么、并检查是否拿到了**（基于契约约定）。
- 写消费者契约测试要用 **mock 而不是 stub** —— **mock 校验测试行为，stub 不校验**。
- 需要时使用 **loose matching**（更灵活的数据匹配），以避免 flaky 与 brittle 的契约测试。
- 契约测试类似单元测试，应**隔离**、**不依赖其他测试**。
- 跟做本书示例需要机器上安装 **Node.js**。
- **Movies API** 是用来演示如何写契约测试的示例 API。
- Pact 提供了一整套能力：搭建消费者交互的 **mock provider**、定义期望的 interactions、以及 **matching rules**，从而构建健壮的测试。
- Pact 还支持 **Java、C#、Ruby、Python** 等其他语言。
- **PactFlow**（用于共享与管理契约的商业平台）是上手 Pact Broker 的好方式。

### 第 5 章 Implementing consumer-driven contract testing for mobile clients（p152）

> [!abstract] 本章主线
> 用 **Kotlin + Gradle + pact-jvm（JUnit 5）** 在 Android 原生应用里落地 CDCT。
> **与第 4 章的关键差异**：第 4 章用 **Pact specification V3**（pact-js），本章用 **V4**（pact-jvm）。
> 不需要移动端的读者**可直接跳到第 6 章**。

> [!tip] 为什么移动端特别需要契约测试（原书 p152）
> 移动 App 是**某个时间点打包发布的（bundled version）**，但**并非所有用户同时更新**。
> → 老版本 App 会长期并存 → 契约覆盖得好不好，直接决定用户体验是否无缝。

#### 开篇场景：移动端与 API 的"日期 vs 年份"错位（图 5.1，p153）

| 元素 | 内容 |
|---|---|
| API 规范 | 定义 `/movies` 端点，示例响应含 **ID、name、release date** |
| 移动 App 实际需要 | 只想显示**上映年份** → 在 mock API 服务的测试里把 date 字段**从 date 类型改成了 string**（因为不需要消费原始 date） |
| API 团队 | 因时间压力**忘了在自己那侧做同样改动** |
| 何时被发现 | **API 部署到测试环境 + 移动 APK 可用之后**才被发现 |
| 契约测试的价值 | 提供**早期反馈**，节省时间、减少返工 |

> [!info] 建议复习原书图表：第 153 页 - 图 5.1
> 移动端期望响应里是 **Year** 字段，movies API 实际响应里是 **Date** 字段。
> 核心结论：**契约会"漂移"（stray）** —— 双方各自演进后，规范文档与真实实现、消费者真实用法三者之间会出现偏差，而契约测试是唯一能自动暴露这种偏差的机制。

**本章要实现的两个场景（原样保留，p153-154）**：

```
1. Scenario: Get all movies
Given a movie exists
When a request is made to GET all movies
Then the movies API should return 200 status code
And the movies API response should return the ID, name, and year.

2. Scenario: Add a new movie
Given the movie doesn't exist
When a POST request is made to add a new movie
And body includes the movie name and release date
Then the movies API should return 201 status code.
```

#### 5.1 Pact consumer setup for Android apps（p154）

- 示例是一个"通过 API 调用搜索电影列表"的移动 App；**聚焦数据层**（与 API 服务通信的那一层）。
- 原书声明：**我们不是移动应用开发专家**，本章代码仅供参考，请结合自己项目应用。
- 技术选型：**pact-jvm**（`https://github.com/pact-foundation/pact-jvm`）+ **Gradle & Kotlin** + **JUnit 5**。
- 代码仓库：`https://github.com/mdcruz/pact-js-example/` 的 `consumer-mobile` 文件夹。

> [!note] 命名一致性警告（原书强调，p160）
> `provider` 名字必须在**不同消费者之间也保持一致** —— 比如本章的 `MoviesAPI` 与第 4 章 Web 消费者的 `MoviesAPI` 是同一个，这样 Broker 才能把它们归到同一个 provider 名下。

##### 5.1.1 Requirements（p154）

| 依赖 | 版本/说明 |
|---|---|
| **Android Studio** | **Giraffe 版本或以上** |
| **Git + GitHub 访问** | 必需 |

**Listing 5.1 build.gradle imports（原样保留，p155）**：

```kotlin
import org.gradle.api.tasks.testing.logging.TestExceptionFormat.FULL
import org.gradle.api.tasks.testing.logging.TestLogEvent.FAILED
import org.gradle.api.tasks.testing.logging.TestLogEvent.PASSED
import org.gradle.api.tasks.testing.logging.TestLogEvent.SKIPPED
```

> 用于后续的**异常格式与事件**的测试日志配置。

**Listing 5.2 build.gradle plugins（原样保留，p155）**：

```kotlin
plugins {
    ...
    id("au.com.dius.pact") version "4.3.15"
}
```

- Pact 插件最新版本查 Gradle 插件门户：`https://plugins.gradle.org/plugin/au.com.dius.pact`
- **Pact JVM 最初由 DiUS 创建**。

**Listing 5.3 build.gradle dependencies（原样保留，p155）**：

```kotlin
dependencies {
    ...
    testImplementation("org.junit.jupiter:junit-jupiter:5.9.0")
    testImplementation("au.com.dius.pact.consumer:junit5:4.3.15")
}
```

| 依赖 | 说明 |
|---|---|
| `org.junit.jupiter:junit-jupiter:5.9.0` | **Jupiter 是用 JUnit 5 写测试的依赖**；最新版见 Maven 仓库（`https://mng.bz/o09M`） |
| `au.com.dius.pact.consumer:junit5:4.3.15` | 从 **Maven Central**（`https://mng.bz/6Yzy`）引入的 Pact JVM consumer 包 |

**Listing 5.4 build.gradle tasks（原样保留，p156）**：

```kotlin
tasks.withType<Test>().configureEach {
    useJUnitPlatform()
    testLogging {
      events(PASSED, SKIPPED, FAILED)
      exceptionFormat = FULL
      showExceptions = true
      showCauses = true
      showStackTraces = true
    }
    systemProperties["pact.writer.overwrite"] = true
}
```

| 配置 | 作用 |
|---|---|
| `useJUnitPlatform()` | 使用 JUnit platform |
| `events(PASSED, SKIPPED, FAILED)` | 记录通过/跳过/失败事件 |
| `exceptionFormat = FULL` + 三个 `show*` | 完整异常、原因、堆栈 |
| **`systemProperties["pact.writer.overwrite"] = true`** | **允许覆盖已存在的 Pact 文件** |

##### 5.1.2 Mobile app implementation（p156）

示例 App 位置：`consumer-mobile`（`https://mng.bz/n0KK`）。本节代码**只提供上下文**，想直接看测试可跳到 5.2。

**Listing 5.5 Movie repository implementation（原样保留，p156）**：

```kotlin
class MovieRepositoryImpl @Inject
constructor(private val api: MovieAPI): IMovieRepository {
    override suspend fun getMovies(): MoviesDto {
        return MoviesDto(api.getMovies())
      }
    }

interface IMovieRepository {
    suspend fun getMovies(): MoviesDto
}
```

- 构造函数接收一个 **`MovieAPI` 类型的对象**；实现里只有一个函数：从 API 取所有电影。

**Listing 5.6 MovieAPI object（原样保留，p157）**：

```kotlin
interface MovieAPI {
    @GET("/movies")
    suspend fun getMovies(): List<Movie>
}

data class MoviesDto(
  val response: List<Movie>
)

data class Movie(
    val id: Int,
    val name: String,
    val year: Int,
)
```

- 接口用 **retrofit2.http** 的请求方法注解 `@GET` 标注。
- `getMovies()` 返回 `MoviesDto`；`MoviesDto` 持有 `Movie` 列表；`Movie` 含 **ID、name、year**。
- 这定义了移动 App **如何反序列化 movies API 的 JSON 响应**，之后传给展示层显示。

**Listing 5.7 Movie client（原样保留，p157）**：

```kotlin
fun MovieClient(url: String = BASE_URL): MovieAPI {     //1
     return Retrofit.Builder()
     .baseUrl(url)
     .addConverterFactory(GsonConverterFactory.create())
     .build()
     .create(MovieAPI::class.java)
}
```

`#1` = `BASE_URL` 是一个环境变量。

> [!note] 为什么要抽象出 MovieClient（p157）
> 它已从 **Dagger provider 方法绑定**（Dagger 基础见 `https://mng.bz/vJVM`）中抽象出来，**URL 可以作为参数传入**。
> 目的：**稍后搭建 Pact mock server 时，能把 URL 替换成 mock server 的地址**。

#### 5.2 Android consumer test implementation（p158）

> [!note] 核心设计（p158）
> 契约测试**直接钩住 API repository 与 client** → **移动 App 内 API 实现的任何改动会自动反映到测试实现里**。
> 测试里用的 client 与 repository **和 App 里用的是同一份**，**唯一差别是 URL 被换成 Pact mock server**。

- 实例：移动 App 想把返回数据**过滤成最近 50 部电影**（改查询参数）→ 只需改 App 里的请求代码，**Pact 测试会自动感知这个改动**（这就解决了"API 文档过时"的问题）。

> [!warning] 契约测试的边界（原书 p158 明确）
> 仍然**建议保留集成测试**去打**真实 URL**，以验证**配置（configuration）与授权（authorization）**是否正确设置。

**Android 目录结构（图 5.2，p158-159）**：

| 目录 | 内容 |
|---|---|
| `java` 下的应用代码 | 应用代码 |
| **`androidTest`** | **展示层（presentation layer）测试** |
| **`test`** | **逻辑层（logic layer）测试** —— **Pact 测试放这里** |

**Listing 5.8 Movie Pact class（原样保留，p159）**：

```kotlin
import au.com.dius.pact.consumer.junit5.PactConsumerTestExt
import org.junit.jupiter.api.TestInstance
import org.junit.jupiter.api.extension.ExtendWith

@ExtendWith(PactConsumerTestExt::class)
@TestInstance(TestInstance.Lifecycle.PER_CLASS)
class MoviesApiPactTest {
```

| 注解 | 作用 |
|---|---|
| `@ExtendWith(PactConsumerTestExt::class)` | 让测试启用 **Pact setup 任务**：**启动 mock server**、检查类是否具备运行测试所需的全部元素 |
| `@TestInstance(TestInstance.Lifecycle.PER_CLASS)` | **在测试方法之间共享测试实例状态** |

> `PactConsumerTestExt` **随 Pact JUnit 5 包一起提供**，配合 JUnit Jupiter API 的 `ExtendWith` 使用。

**Listing 5.9 Create Pact（原样保留，p160）**：

```kotlin
import au.com.dius.pact.consumer.dsl.PactDslWithProvider
import au.com.dius.pact.core.model.annotations.Pact
import au.com.dius.pact.core.model.V4Pact

@Pact(provider = "MoviesAPI", consumer = "MoviesAndroidApp")
fun createPact(builder: PactDslWithProvider): V4Pact {
```

> [!info] 建议复习原书图表：第 159-160 页 - 图 5.3 / 图 5.4
> 图 5.3：消费者把"请求 + 响应"以契约形式设好，契约在 **mock server** 中被创建（与第 3 章图 3.1 同构）。
> 图 5.4：传给 provider 的 **Pact 契约 builder** 包含 **given 数据、HTTP 请求、URL path、HTTP method**。
> 核心结论：**V4Pact 是 Pact 文件格式的第 4 版**（`https://mng.bz/EOYO`），由 Pact-JVM 实现支持。

**V4 文件格式的四个 section（JSON 文本文件，p160-161）**：

| Section | 内容 |
|---|---|
| 1. `consumer` | 参与方之一 |
| 2. `provider` | 参与方之二 |
| 3. `interactions` | **消费者请求与期望响应的全部细节**；**把一个 interaction 想成一个测试场景**。每个场景的请求内容与期望响应各不相同 |
| 4. `metadata` | 使用的 **Pact 文件版本**与**具体实现**（如 pact-jvm） |

- interaction 举例：消费者要展示所有电影 → `GET /movies`；消费者还有个管理端要往列表加电影 → `POST /movies`。

**Builder 链式调用的步骤（p161-162）**：

1. **`.given("...")`** —— 接收字符串参数，声明 **provider 服务跑测试前需要准备的前提条件**。本例中：请求获取电影时，**数据库里必须存在一部电影**；字符串 **"a movie exists"** 会被 provider 服务用来**触发电影数据的创建**。
2. **`.uponReceiving("...")`** —— 关于请求的**描述性语句**，是与 provider 服务具体交互的**开始**。
3. 随后的方法定义 **URL path** 与 **HTTP method**。

**Listing 5.10 Pact Builder, part 1（原样保留，p162）**：

```kotlin
return builder
    .given("a movie exists")
    .uponReceiving("a request for all movies")
    .path("/movies")
    .method("GET")
```

> [!info] 建议复习原书图表：第 162 页 - 图 5.5
> mock server 返回的 Pact 响应：**200 状态码 + content type header + 响应体**。
> 核心结论：mock 响应里包含你期望 provider 提供的一切（状态码、headers、body），且**这些值是用随机值生成的**（见下方 generators）。

**Listing 5.11 Pact Builder, part 2（原样保留，p163）**：

```kotlin
import au.com.dius.pact.consumer.dsl.DslPart
import au.com.dius.pact.consumer.dsl.PactDslJsonBody

    val body: DslPart = PactDslJsonArray.arrayEachLike()
        .integerType("id")      //1
        .stringType("name")     //1
        .integerType("year")    //1
        .closeObject()!!
        ...
        .willRespondWith()
        .status(200)
        .headers(mapOf("Content-type" to "application/json"))
        .body(body)
```

`#1` = **Pact DSL matching 方法**。

| 方法 | 作用 |
|---|---|
| `willRespondWith()` | **开启**消费者 interaction 的**响应段** |
| `.status(200)` | HTTP 状态码，参数是数字 |
| `.headers(mapOf(...))` | 接收**两个字符串元素的 map**；本例把 content type 设为 JSON |
| `.body(...)` | 支持 **JSON 或 Document** 等不同类型的对象参数；本例用 **`DslPart`** |

> [!note] Pact DSL matcher 的机制（p163-164，重要）
> Matchers 让你**把 JSON 的值定义为"值的类型"，而不是精确值本身**。
> 本例电影响应是**随机生成对象的数组**，含 ID、name、year；**每个元素以其类型定义，元素 key 作为方法参数**：`id` 与 `year` 是 **integerType**，`name` 是 **stringType**。
> **如果方法内没有提供示例值，就会生成一个随机值。**
> 更多匹配方法见 Pact 文档（`https://mng.bz/4pYV`）。

**Listing 5.12 Pact Builder, part 3（原样保留，p164）**：

```kotlin
.toPact(V4Pact::class.java)
```

> 最后一个方法**收尾**消费者契约 interaction，接收一个 **Pact class 参数**；本例用 **V4 Pact 文件格式**。

> [!info] 建议复习原书图表：第 164 页 - 图 5.6
> Pact interaction：移动 App 的**真实请求被拦截** → mock server 返回**期望响应** → 最后 interactions **被转换成 Pact 文件**。
> 核心结论：**builder 把请求与响应细节串起来，直接映射代码里请求是怎么发出的** —— 这就是"契约从代码生成"的含义。

**Listing 5.13 createPact 函数完整版（原样保留，p165）**：

```kotlin
import au.com.dius.pact.core.model.annotations.Pact

@Pact(provider = "MoviesAPI", consumer = "MoviesAndroidApp")
fun createPact(builder: PactDslWithProvider): V4Pact {
    val body: DslPart = PactDslJsonArray.arrayEachLike()
        .integerType("id")
        .stringType("name")
        .integerType("year")
        .closeObject()!!
    return builder
        .given("a movie exists")
        .uponReceiving("a request for all movies")
        .path("/movies")
        .method("GET")
        .willRespondWith()
        .status(200)
        .headers(mapOf("Content-type" to "application/json"))
        .body(body)
        .toPact(V4Pact::class.java)
}
```

**Listing 5.14 Pact Test（原样保留，p165）**：

```kotlin
import au.com.dius.pact.consumer.MockServer
import au.com.dius.pact.consumer.junit5.PactTestFor
import au.com.dius.pact.consumer.junit5.ProviderType
import org.junit.jupiter.api.Test

@Test
@PactTestFor(providerName="MoviesAPI", 
pactMethod = "createPact", 
providerType = ProviderType.SYNCH)
fun `should get movies response`(mockServer: MockServer) {
```

`@PactTestFor` 的三个参数：

| 参数 | 值 | 说明 |
|---|---|---|
| `providerName` | `"MoviesAPI"` | 与创建 Pact interaction 时给的 provider 名**一致** |
| `pactMethod` | `"createPact"` | 连接前面创建的函数（Listing 5.9） |
| `providerType` | `ProviderType.SYNCH` | 本例是 **HTTP 请求**，同步类型请求需要 **SYNCH** |

**为什么要写这个 test**：确保 `createPact` 里构建的 interaction **与移动 App 实际发出的请求相匹配**；两者一致 → 契约被创建。

**Listing 5.15 Assertion（原样保留，p166）**：

```kotlin
import com.example.movie.data.di.AppModule.MovieClient
import org.junit.jupiter.api.Assertions.assertTrue

fun `should get movies response`(mockServer: MockServer) {
    var client = MovieClient(mockServer.getUrl())
    val response = runBlocking { 
      client.getMovies()
    }
    assertTrue(response.isNotEmpty())
}
```

| 步骤 | 说明 |
|---|---|
| `MovieClient(mockServer.getUrl())` | 用 **mock server URL** 设置 client（如 Listing 5.7 所示，该函数需要覆盖 base URL 才能让 Pact 工作） |
| `runBlocking { client.getMovies() }` | **阻塞线程**直到 client 调用完成 |
| `assertTrue(response.isNotEmpty())` | 断言返回数据**非空**，确认请求已被正确 mock |

#### 5.3 Android consumer contract generation（p166）

> [!info] 建议复习原书图表：第 166-167 页 - 图 5.7 / 图 5.8
> 图 5.7：Android Studio 中测试类/测试函数左侧的**绿色箭头图标**。
> 图 5.8：跑完测试出现绿色对勾后，Pact 文件被写到 **`app > build > pacts`** 目录下，文件名 **`movie-android-app-movie-api.json`**。
> 核心结论：**契约文件是测试成功运行的产物，落在 build 目录里**（注意与第 4 章 pact-js 的 `pacts/` 目录位置不同）。

**Listing 5.16 Android Movie Pact, part 1（原样保留，p167）**：

```json
"consumer": {
  "name": "MoviesAndroidApp"
},
"provider": {
  "name": "MoviesAPI"
}
```

> 这建立了 **Pact Broker 中该 Pact 文件内 interactions 的链接**。

**Listing 5.17 Android Movie Pact, part 2（原样保留，p169-170）**：

```json
"interactions": [
    {
      "description": "a request for all movies",
      "key": "95905108",
      "pending": false,
      "providerStates": [
        {
          "name": "a movie exists"
        }
      ],
      "request": {
        "method": "GET",
        "path": "/movies"
      },
      "response": {
        "body": {
          "content": [
            {
              "id": 100,
              "name": "string",
              "year": 100
            }
          ],
          "contentType": "application/json",
          "encoded": false
        },
        "generators": {
          "body": {
            "$[*].id": {
              "max": 2147483647,
              "min": 0,
              "type": "RandomInt"
            },
            "$[*].name": {
              "size": 20,
              "type": "RandomString"
            },
            "$[*].year": {
              "max": 2147483647,
              "min": 0,
              "type": "RandomInt"
            }
          }
        },
        "headers": {
          "Content-type": [
            "application/json"
          ]
        },
        "matchingRules": {
          "body": {
            "$": {
              "combine": "AND",
              "matchers": [
                {
                  "match": "type"
                }
              ]
            },
            "$[*].id": {
              "combine": "AND",
              "matchers": [
                {
                  "match": "integer"
                }
              ]
            },
            "$[*].name": {
              "combine": "AND",
              "matchers": [
                {
                  "match": "type"
                }
              ]
            },
            "$[*].year": {
              "combine": "AND",
              "matchers": [
                {
                  "match": "integer"
                }
              ]
            }
          }
        },
        "status": 200
      },
      "type": "Synchronous/HTTP"
    }
  ]
```

**V4 契约关键字段解读**：

| 字段 | 来源 / 含义 |
|---|---|
| `providerStates[].name = "a movie exists"` | 对应 builder 的 **`.given(...)`** 方法，是 provider 在那侧跑测试前**必须处于的状态** |
| `generators` | **随机值生成器**：`id` 与 `year` 是 `RandomInt`（**min 0 / max 2147483647**），`name` 是 `RandomString`（**size 20**）。这就是"未提供示例值时生成随机值"的落地形态 |
| `matchingRules` | 来自同样的 DSL 方法；**returning matchers 会在 provider 测试中用来与 provider 的真实数据类型做匹配** |
| `type: "Synchronous/HTTP"` | **V4 新增的交互类型标识**（第 4 章 V3 契约里没有这个字段） |
| `key: "95905108"` / `pending: false` | V4 格式的 interaction 标识与 pending 标志 |

**Listing 5.18 Android Movie Pact, part 3（原样保留，p169）**：

```json
"metadata": {
  "pact-jvm": {
    "version": "4.3.15"
},
  "pactSpecification": {
    "version": "4.0"
  }
}
```

> [!warning] 原文引用疑误（显式标注）
> p168 正文说"These types are part of the **response body variable from listing 5.8**"。
> 但 Listing 5.8 是 **Movie Pact class**（类声明与注解），**定义 `body` 变量的是 Listing 5.11 / 5.13**。此处页码/编号引用应为笔误，按代码实际位置理解。

##### 5.3.1 Pact matchers（p170）

- Matchers 是 Pact 中创建 mock 对象的关键部分（详见 4.1.3）。DSL 匹配方法**从通用的 string / integer 类型，到特定的 date、IP address 类型**都有。
- 更多 matcher 类型见 Pact JVM 文档（`https://mng.bz/QVzj`）。

**Listing 5.19 Matcher types example（原样保留，p171）**：

```kotlin
PactDslJsonBody body = new PactDslJsonBody()
    .stringType("name", "Lewis")
    .integerType("no.")
    .date("todaysDate", "mm/dd/yyyy", date)
    .ipAddress("localAddress");
```

> [!note] 两个要点（p171）
> 1. 部分类型方法可以接收**可选参数**，该参数会被用作 **Pact 契约文件中的示例值**（如 `.stringType("name", "Lewis")`，`Lewis` 就是示例值）。
> 2. **Matchers 不限于响应体** —— 它们还可以应用于 **URL path、headers、query parameters**。

**匹配 URL path（Listing 5.20，原样保留）**：

```kotlin
builder
  .given("test state")
  .uponReceiving("a movie id")
  .matchPath("/movies/[a-z]+")
```

场景：API 把**电影名作为 URL path 里的 ID**（如 `/movie/jaws`）→ 用 `matchPath` **用正则替换电影名**。本章前面 Listing 5.7 的 `.path("/movies")` 就会被替换成 `matchPath`。

**匹配 header（Listing 5.21，原样保留）**：

```kotlin
.path("/movies")
.method("POST")
.matchHeader("API-Token", "xxx")
```

场景：新增电影的端点需要 **API token header 做授权** → 用 `matchHeader`，让 **provider 跑测试时能把 API token 替换成真实值**。

**匹配 query 参数（Listing 5.22，原样保留，p172）**：

```kotlin
.path("/movies")
.method("GET")
.matchQuery("id", "[a-z]+", "jaws")
```

`matchQuery` 接收**三个参数**：

1. **query 参数的 key 值**（`id`）
2. **值的正则表达式**（`[a-z]+`）
3. **示例值**（`jaws`）

> provider **跑测试时会用自己数据集里的真实值替换这个示例值**。
> 匹配细节详见 Pact 文档（`https://mng.bz/XVE6`）。

##### 5.3.2 Pact POST requests（p172）

- POST 请求**需要带一个 body**；与 Listing 5.13 的响应体一样，**body 方法链式接在 HTTP method 之后**，接收 **JSON body 或 Pact DSL 对象**。

**Listing 5.23 Request body（原样保留，p173）**：

```kotlin
.method("POST")
.body("{\"name\": \"Lion King\", \”date\”: \“2023-12-06\”}")
```

#### 5.4 Chapter exercise（p173）

练习：为 **POST 端点**写消费者测试（场景 2：Add a new movie → 201）。

**Listing 5.24 POST request to add movie（原样保留，p173）**：

```kotlin
@Headers("Content-Type: application/json")     //1
@POST("/movies")
suspend fun addMovie(@Body movie: Add): JSONObject

override suspend fun addMovie(movie: Add): JSONObject {     //2
  api.addMovie(movie)
         return JSONObject()
   }
  data class Add(     //3
    override val name: String,
    override val year: Int
  )
```

| 注解 | 文件位置 |
|---|---|
| `#1` | `data/remote/MovieAPI` |
| `#2` | `data/repository/MovieRepositoryImpl` |
| `#3` | `domain/model/Movie`（`Add` data class） |

- 需要帮助可看 GitHub **main 分支**的 `consumer-mobile` 文件夹（`https://mng.bz/n0KK`）；**答案见附录 C.1**。

#### 本章小结（Summary，p173-174）

- 跑 Pact 消费者测试所需的 Pact 包：**Pact 插件** + **Pact consumer 测试实现依赖**。
- 消费者契约测试**针对 Android 移动 App 内的数据层**，采用**模块化架构**以提升契约测试的可测性。
- **Pact Builder** 构建请求数据与响应期望，形成供 provider 使用的契约测试 interactions。
- 带 **JUnit 5 注解**的 Pact 测试在**测试成功运行后生成契约**，以 Pact 规范表示，随后可发布到 Pact Broker。
- **PactV4 规范包含四个主要部分** —— **consumer、provider、interactions、metadata** —— 从而**改进了对 matching 特性的支持**。
- **Pact JVM matchers** 支持 **URL path、query 参数、headers、body 对象**，让 provider 对所有动态值都有数据灵活性。

### 第 6 章 Implementing consumer-driven provider contract tests（p175）

> [!abstract] 本章主线
> CDCT 的另一半：**provider 契约测试**。三条准则 → 搭 provider 侧环境（pact-js）→ 用 `Verifier` 从 Broker 拉契约并验证 → 深入 **provider states**（消费者 `.given()` ↔ provider `stateHandlers`）→ 移动端契约如何**零额外成本**被同一个 provider 验证。

> [!warning] 别混淆（原书 p175 明确）
> **本章仍然属于 CDCT**（消费者驱动契约测试）—— 只是讲 CDCT 里的 **provider 侧**。
> 不要与第 11 章的 **PDCT（provider-driven contract testing）** 混淆。

**原书经验（p175）**：搭建 provider 契约测试**通常比消费者契约测试需要更少代码**；CDCT 中**大部分工作属于消费者团队**（因为是他们定契约条款）。但 —— **provider 测试的分量并不因此降低**；**没有正确执行的 provider 测试，契约测试生命周期根本无法按预期运行**。

- 买房类比（第 1 章引入）：provider 像**卖家**，任务是**验证消费者生成的契约**，确认自己**完全理解并同意**契约中列出的条款与条件。

#### 6.1 Guidelines in writing provider contract tests（p176）

> [!note] 前置条件（p176）
> 写 provider 测试之前，**provider API 必须已经可用且可被测试** —— 因为我们要**对真实 provider API 跑测试，而不是 mock**。

三条准则：

1. **The focus of a provider contract test**
2. **Using provider states effectively**
3. **Using can-i-deploy to verify that you can safely deploy to production**

##### 6.1.1 The focus of a provider contract test（p176）

- 首要焦点：**验证消费者生成的契约**。Pact 这类工具提供框架，让数据 provider **拉取契约并重放**消费者在契约中注册的 interactions。
- **interactions 是对着真实服务跑的** → **provider 提供但消费者不需要的其他特性/功能，不应在契约测试中测**。

> [!info] 建议复习原书图表：第 177 页 - 图 6.1
> Web 应用向 movies API 发请求及期望的响应。
> 核心结论：**CDCT 强制数据 provider 只开发消费者所需的特性**。若 movies API 引入把 `id` 从 integer 改成 string 的破坏性变更，**provider 契约测试应在部署到生产前对照契约验证这个变更**。

**provider 独立演进的安全边界（p178）**：

- 如果 movies API 为未来特性引入新字段 **`reviewRating`**（Web 消费者不需要，但另一个消费者需要）→ provider 契约测试应能验证 movies API 可以**安全地开发这个特性**（加字段不算破坏）。

> [!warning] 核心考点：provider 契约测试**不应**验证业务逻辑
> 业务逻辑与其他功能应由**另一套测试**覆盖，**理想情况在单元测试层**。

**Table 6.1 示例业务规则该归哪层（p178，重要对比表）**：

| Business Rule | Unit | Contract |
|---|---|---|
| Movie name should have a **minimum of 2 characters**. | **Yes** | No |
| Movie name should have a **maximum of 35 characters**. | **Yes** | No |
| Movie name should **only be alphanumeric**. | **Yes** | No |
| Movie name **shouldn't be empty**. | Yes | **Yes** |

> [!note] 为什么唯独"非空"要进契约（p178-179）
> 这是**最重要的一条规则**，从消费者视角看最有意义，且**双方已就此达成共识**。
> 如果把另外三条也写进契约测试，那么当 provider 把"电影名最长 35 字符"改成 **30 字符**时，**契约测试就会失败**。
> 而**业务规则的小改动本不该破坏与消费者之间的契约** —— 它应该在 **provider 的单元测试**里被捕获。
> 消费者需要知道的只是：**如果我发错了东西，provider 会怎么响应**。其余消费者不关心的功能，由 provider 侧的其他类型测试覆盖。

##### 6.1.2 Using provider states effectively（p179）

- 契约测试应**隔离运行、无依赖**（见 4.1.4）。但若契约测试**需要 provider 上已存在的某些数据**怎么办？
- 例：Web 应用发 `GET /movie/2` 获取某部特定电影 → 为了让契约测试**稳定**，数据 provider 在验证该 interaction 前**必须始终处于"数据已正确设置"的同一状态**。

> [!warning] 为什么这步至关重要（p179）
> 想象 provider 被重置了、且没确保 provider 处于正确状态就跑了契约测试 → **契约测试会失败**，但**失败原因不是消费者与 provider 契约之间真有问题**，而**只是 provider 没处在正确的状态**。这就是典型的 flaky 契约测试。

**provider states 的定义**：允许数据 provider **定义它们需要处于什么状态，才能成功验证消费者契约中的 interaction**。

**写一个带 provider state 的 provider 契约测试，两步**：

1. **Set up the consumer contract test with a provider state**（消费者侧用 `.given()`）
2. **Define the state on the provider**（provider 侧定义同名 state）

**对照代码（原样保留，p180）**：

```js
...
const EXPECTED_BODY = { id: 1, name: "My movie", year: 1999 };
const testId = 100;
EXPECTED_BODY.id = testId;
...
provider
  .given('a movie with specific ID', {     //1
    id: 100,                               //1
  })                                       //1
  .uponReceiving('a request to a specific movie')
  .withRequest({
    method: 'GET',
    path: '/movie/100',
  })
  .willRespondWith({
    status: 200,
    body: {
      id: integer(testId),
      name: string(EXPECTED_BODY.name),
      year: integer(EXPECTED_BODY.year)
    }
  })
})
...
stateHandlers: {                                        //2
    'a movie with specific ID': (parameters) => {       //2
      movies.getFirstMovie().id = parameters.id;       //2
      return Promise.resolve({ description: `Movie with ID 
${parameters.id} added!` });         //2                  
    }                                                  //2
  }                                                    //2
...
```

| 注解 | 含义 |
|---|---|
| `#1` | 消费者侧：**用 provider state 设置消费者契约测试** |
| `#2` | provider 侧：**设置 provider state** |

- state `'a movie with specific ID'` 确保 provider 在验证契约前**已处于正确设置**。
- 本例中：确保消费者在契约里指定的 movie ID **在 provider 侧存在** → provider 重放 interaction 时，就能拿到消费者想测的那个 movie ID。

> [!warning] 原文不一致（显式标注）
> 6.1.2（p180）的示意代码中 provider state 名为 **`'a movie with specific ID'`**，而 6.3.2（p191-196）实际落地代码用的是 **`'Has a movie with specific ID'`**。
> **两者大小写/措辞不同**。由于 **state 名必须消费者与 provider 完全一致才能匹配**，实际实现时必须统一为同一个字符串。笔记按 6.3.2 的实际代码为准。

##### 6.1.3 Using can-i-deploy to verify that you can safely deploy to production（p181）

- 第 4 章讲的是消费者侧集成时需要 `can-i-deploy`；**同样的准则也适用于 provider 契约测试**。
- **provider 做了代码变更想部署到生产时，也应在 provider 侧使用 `can-i-deploy`**，才能自信且安全地部署。

#### 6.2 Contract testing tooling setup for the provider（p181）

- 依然用 **Pact**（`https://pact.io/`）；本章聚焦 **pact-js**（JavaScript 版）。
- **其他语言**：Pact 还支持 **Java、C#、Ruby、Python**；各语言实现见 `https://docs.pact.io/implementation_guides/`。
- pact-js 文档：`https://mng.bz/j0NP`。
- **如果已完成第 4 章 4.2 的搭建**，本章**几乎不用再配置**，只需：保存本地改动 + 切到新分支 **`setup-contract-tests-provider`**。
- 示例项目：`https://github.com/mdcruz/pact-js-example/`（fork/下载见附录 B 的 B.3、B.4）。

#### 6.3 Provider contract tests between a web application and data provider（p182）

回顾第 4 章 Web 消费者生成的契约（**原样保留**，p182）：

```js
... 
const EXPECTED_BODY = { id: 1, name: "My movie", year: 1999 };
describe('Movies Service', () => {
  describe('When a GET request is made to /movies', () => {
    test('it should return all movies', async () => {
      provider
        .uponReceiving('a request to all movies')
        .withRequest({
          method: 'GET',
          path: '/movies',
        })
        .willRespondWith({
          status: 200,
          body: MatchersV3.eachLike(EXPECTED_BODY),
        });
      await provider.executeTest(async mockProvider => {
        const movies = await fetchMovies(mockProvider.url);
        expect(movies[0]).toEqual(EXPECTED_BODY);
      });
    });
  });
});
```

> 目前只有 **1 个 interaction** 要验证；本章稍后会再加一个消费者测试来演示 **provider states**。

##### 6.3.1 Writing the provider test（p182）

> [!info] 建议复习原书图表：第 183 页 - 图 6.2
> 写 provider 契约测试的 5 步：
> **① 导入依赖 → ② 启动 provider 服务 → ③ 配置 provider verifier options → ④ 写 provider 契约测试 → ⑤ 运行 provider 契约测试**。
> 核心结论：与消费者侧"打 mock"不同，provider 侧**必须先把真实服务跑起来**。

**IMPORTING THE REQUIRED DEPENDENCIES**

在 `provider` 文件夹新建 `provider-contract.spec.js`（**原样保留**）：

```js
const { Verifier } = require('@pact-foundation/pact');
const { importData, server } = require('./provider')
```

| 依赖 | 用途 |
|---|---|
| `Verifier` | 来自 Pact 库 |
| `importData` + `server` | 来自 `provider.js` 类 |

**RUNNING THE PROVIDER SERVICE（原样保留，p183）**

```js
importData();
const port = '3001';
const app = server.listen(port, () => console.log(`Listening 
on port ${port}...`));
```

- 这与 `provider-service.js` 里的代码**本质相同**。
- **替代方案**：不想加这段代码的话，可以**另开一个终端窗口**先跑 `npm run start:provider`，**只要确保 movies API 在本地已启动并运行**。

**SETTING UP THE PROVIDER VERIFIER OPTIONS（原样保留，p184）**

```js
const options = {
  provider: 'MoviesAPI',
  providerBaseUrl: `http://localhost:${port}`,
  pactBrokerUrl: process.env.PACT_BROKER_BASE_URL,
  pactBrokerToken: process.env.PACT_BROKER_TOKEN,
  providerVersion: '1.0.0',
  publishVerificationResult: true,
  consumerVersionTags: ['main'],
};
const verifier = new Verifier(options);
```

| 选项 | 说明 |
|---|---|
| `provider: 'MoviesAPI'` | **必须与消费者契约中的 provider 名一致** |
| `providerBaseUrl` | 如何访问我们的 provider |
| `pactBrokerUrl` / `pactBrokerToken` | **下载消费者契约所必需**（第 4 章 4.4 已设置） |
| `providerVersion: '1.0.0'` | 本章**硬编码为 1.0.0**；更好的版本化见第 10 章（见下方矛盾标注） |
| `publishVerificationResult: true` | 把验证结果**发布回** pact broker |
| `consumerVersionTags: ['main']` | **要验证的消费者版本数组**；本配置中消费者版本设为 `main` |

**WRITING THE PROVIDER CONTRACT TEST（原样保留，p185）**

```js
describe('Pact Verification', () => {
  test('should validate the expectations of movie-consumer', () => {
    return verifier
      .verifyProvider()
      .then(output => {
        console.log('Pact Verification Complete!');
        console.log('Result:', output);
        app.close();
      })
  });
});
```

- `verifyProvider()` 会**重放契约中的 interaction**，并**对真实 provider 运行**。

**完整文件（原样保留，p186）**：

```js
const { Verifier } = require('@pact-foundation/pact');
const { importData, server } = require('./provider')
importData();
const port = '3001';
const app = server.listen(port, () => console.log(`Listening 
on port ${port}...`));
const options = {
  provider: 'MoviesAPI',
  providerBaseUrl: `http://localhost:${port}`,
  pactBrokerUrl: process.env.PACT_BROKER_BASE_URL,
  pactBrokerToken: process.env.PACT_BROKER_TOKEN,
  providerVersion: '1.0.0',
  publishVerificationResult: true,
  consumerVersionTags: ['main'],
};
const verifier = new Verifier(options);
describe('Pact Verification', () => {
  test('should validate the expectations of movie-consumer', () => {
    return verifier
      .verifyProvider()
      .then(output => {
        console.log('Pact Verification Complete!');
        console.log('Result:', output);
        app.close();
      })
  });
});
```

**RUNNING THE PROVIDER CONTRACT TEST**

`package.json` 新增脚本（**原样保留**，p186）：

```json
"scripts": {
      "test:provider": "jest provider/provider-contract.spec.js 
--testTimeout=20000"
  }
```

| 要点 | 说明 |
|---|---|
| `--testTimeout=20000` | 确保 movies API 服务在测试运行前**已启动**；**若 20 秒内服务没起来，会抛出 test timeout 错误** |

**环境变量（原样保留，p187）**：

```bash
# Mac
export PACT_BROKER_BASE_URL=<YOUR_BASE_URL>
export PACT_BROKER_TOKEN=<YOUR_TOKEN>
export GITHUB_SHA=$(git rev-parse HEAD)

# Windows
set %PACT_BROKER_BASE_URL%=<YOUR_BASE_URL>
set %PACT_BROKER_TOKEN%=<YOUR_TOKEN>
set %GITHUB_SHA%=$(git rev-parse HEAD)
```

- **provider version 设为 GitHub commit SHA**。
- Windows 用户把 `export` 换成 `set`。
- 也可以把这两个环境变量写进 **`.bash_profile`** 文件，免得每次都要 export。

**运行**：

```bash
npm run test:provider
```

> [!info] 建议复习原书图表：第 188-189 页 - 图 6.3 / 图 6.4
> 图 6.3 = provider 测试运行输出示例；图 6.4 = PactFlow 中 **WebConsumer 的消费者契约已被 MoviesAPI provider 验证**。
> 核心结论：验证完成后 broker 上的状态从 `Unverified` 变为 **已验证** —— 这才是消费者能继续部署的依据。

##### 6.3.2 Introducing provider states（p189）

回顾第 4 章场景 2（**原样保留**，p189）：

```
1. Scenario: Get a single movie
Given there is a movies API
When the consumer fetches a single movie
Then the movies API should return a status code of 200
And the ID, name, and year the movie was released.
```

**问题**：大多数时候 provider 验证会直接通过；但**在某些情况下这个测试会变 flaky** —— 比如**电影被另一个团队成员删除了**，或**测试数据库被清空了**。你**并不希望**在这种情况下契约测试失败。

**设置 provider states 的 6 步（p189-190）**：

1. Writing a new consumer contract test
2. Using a provider state
3. Running the consumer contract test
4. Uploading the new contract
5. Setting up a stateHandler on the provider codebase
6. Running the provider contract test

**① WRITING A NEW CONSUMER CONTRACT TEST（原样保留，p190）**

```js
describe('When a GET request is made to a specific movie ID', () => {
    test('it should return a specific movie', async () => {
    });
  });
```

注册新 interaction（**原样保留**，p190）：

```js
const EXPECTED_BODY = { id: 1, name: "My movie", year: 1999 };
...
const testId = 100;
EXPECTED_BODY.id = testId;
 provider
   .uponReceiving('a request to a specific movie')
   .withRequest({
      method: 'GET',
      path: `/movie/${testId}`,
    })
    .willRespondWith({
      status: 200,
      body: {
       id: integer(testId),
       name: string(EXPECTED_BODY.name),
       year: integer(EXPECTED_BODY.year)
      }
    });
```

- 与第 4 章第一个测试类似，**只是把 path 改成了 `/movie/${testId}`**。

调用消费者函数并断言（**原样保留**，p191）：

```js
const { fetchMovies, fetchSingleMovie } = require('./consumer');
...
await provider.executeTest(async mockProvider => {
  const movies = await fetchSingleMovie(mockProvider.url, testId);
  expect(movies).toEqual(EXPECTED_BODY);
});
```

**② USING A PROVIDER STATE（原样保留，p191）**

```js
provider
  .given('Has a movie with specific ID', { id: testId })
  .uponReceiving('a request to a specific movie')
  .withRequest({
    method: 'GET',
    path: `/movie/${testId}`,
  })
```

- 用 **`.given(...)`** 传入 **provider state 的名字**与**任意要传的参数**。
- **命名非常重要** —— 必须与 provider 侧的名字**完全一致**。
- Pact 注册该 interaction 时，会**同时注册 provider state 的名字以及消费者传入的所有参数**。

**完整的 consumer-contract.spec.js（原样保留，p192-193）**：

```js
const path = require('path');
const { fetchMovies, fetchSingleMovie } = require('./consumer');
const { PactV3, MatchersV3 } = require('@pact-foundation/pact');
const {
  eachLike,
  integer,
  string,
} = MatchersV3;
const provider = new PactV3({
  dir: path.resolve(process.cwd(), 'pacts'),
  consumer: 'WebConsumer',
  provider: 'MoviesAPI',
});
const EXPECTED_BODY = { id: 1, name: "My movie", year: 1999 };
describe('Movies Service', () => {
  describe('When a GET request is made to /movies', () => {
    test('it should return all movies', async () => {
      provider
        .uponReceiving('a request to all movies')
        .withRequest({
          method: 'GET',
          path: '/movies',
        })
        .willRespondWith({
          status: 200,
          body: eachLike(EXPECTED_BODY),
        });
      await provider.executeTest(async mockProvider => {
        const movies = await fetchMovies(mockProvider.url);
        expect(movies[0]).toEqual(EXPECTED_BODY);
      });
    });
  });
  describe('When a GET request is made to a specific movie ID', () => {
    test('it should return a specific movie', async () => {
      const testId = 100;
      EXPECTED_BODY.id = testId;
      provider
        .given('Has a movie with specific ID', { id: testId })
        .uponReceiving('a request to a specific movie')
        .withRequest({
          method: 'GET',
          path: `/movie/${testId}`,
        })
        .willRespondWith({
          status: 200,
          body: {
            id: integer(testId),
            name: string(EXPECTED_BODY.name),
            year: integer(EXPECTED_BODY.year)
          }
        });
      await provider.executeTest(async mockProvider => {
        const movies = await fetchSingleMovie(mockProvider.url, testId);
        expect(movies).toEqual(EXPECTED_BODY);
      });
    });
  });
});
```

**③ RUNNING THE CONSUMER CONTRACT TEST**

```bash
npm run test:web:consumer
```

**④ UPLOADING THE NEW CONTRACT（p193）**

- 现在有 **2 个 interaction** 被注册 → 会生成**含第二个测试期望的新契约**。
- 通常这一步**只在 CI 中运行**，且需要设置 **GitHub commit SHA** 与 **GitHub branch** 环境变量（**原样保留**，p194）：

```bash
# Mac
export GITHUB_SHA=$(git rev-parse HEAD)
export GITHUB_BRANCH=<MAIN_BRANCH>

# Windows
set %GITHUB_SHA%=$(git rev-parse HEAD)
set %GITHUB_BRANCH=<MAIN_BRANCH>

npm run publish:pact
```

> [!warning] 常见坑：版本号重复导致上传失败（图 6.6，p194）
> 你可能看到一条输出说**契约没能成功上传到 PactFlow，原因是版本化问题（versioning problems）**。
> **当契约发生变更时，Pact 推荐一个唯一的版本号**，以避免契约验证出现不可靠的结果。

**临时修法（p194）**：手动更新 `publish:pact` 里的 `--consumer-app-version`（**原样保留**）：

```json
    "publish:pact": "pact-broker publish ./pacts --consumer-app-version=1.0.1 --tag=main --broker-base-url=$PACT_BROKER_BASE_URL --broker-token=$PACT_BROKER_TOKEN"
```

> [!note] 真实做法
> 真实项目里**这通常是版本控制系统里的 commit 号**；后续章节会讲更好的版本化方式（第 10 章）。

**⑤ SETTING UP A STATE HANDLER ON THE PROVIDER CODEBASE（p195）**

在 `provider/provider-contract.spec.js` 的 provider options 里加 **`stateHandlers`**（**原样保留**）：

```js
const options = {
  provider: 'MoviesAPI',
  providerBaseUrl: `http://localhost:${port}`,
  pactBrokerUrl: process.env.PACT_BROKER_BASE_URL,
  pactBrokerToken: process.env.PACT_BROKER_TOKEN,
  providerVersion: '1.0.0',
  publishVerificationResult: true,
  consumerVersionTags: ['main'],
  stateHandlers: {
    'Has a movie with specific ID': (parameters) => {
      
    }
  }
};
```

| 要点 | 说明 |
|---|---|
| 定义时机 | `stateHandlers` **在所有契约验证之前**定义各个 provider state |
| **名字必须匹配** | **stateHandlers 的名字必须与消费者契约测试中定义的 provider state 名字一致** |

填充实现（**原样保留**，p196）：

```js
const { importData, movies, server } = require('./provider')
...
'Has a movie with specific ID': (parameters) => {
   movies.getFirstMovie().id = parameters.id;
   return Promise.resolve({ description: `Movie with ID 
${parameters.id} added!` });
 }
```

- 在这个 state handler 里，**消费者契约测试中使用的那个具体 movie ID 必须在调用 provider 验证之前存在**。
- 实现方式很多；本例**保持简单**：取第一部电影，把它的 ID 改成消费者传来的 ID（`parameters.id`）。

**完整 provider 文件（原样保留，p196）**：

```js
const { Verifier } = require('@pact-foundation/pact');
const { importData, movies, server } = require('./provider')
const port = '3001';
const app = server.listen(port, () => console.log(`Listening 
on port ${port}...`));
importData();
const options = {
  provider: 'MoviesAPI',
  providerBaseUrl: `http://localhost:${port}`,
  pactBrokerUrl: process.env.PACT_BROKER_BASE_URL,
  pactBrokerToken: process.env.PACT_BROKER_TOKEN,
  providerVersion: '1.0.0',     //1
  publishVerificationResult: true,
  consumerVersionTags: ['main'],
  stateHandlers: {
    'Has a movie with specific ID': (parameters) => {
      movies.getFirstMovie().id = parameters.id;
      return Promise.resolve({ description: `Movie with 
ID ${parameters.id} added!` });
    }
  }
};
const verifier = new Verifier(options);
describe('Pact Verification', () => {
  test('should validate the expectations of movie-consumer', () => {
    return verifier
      .verifyProvider()
      .then(output => {
        console.log('Pact Verification Complete!');
        console.log('Result:', output);
        app.close();
      })
  });
});
```

`#1` = **因为 provider 不上传契约，所以版本保持相同**。第 10 章会使用**自动化版本号**。

**⑥ RUNNING THE PROVIDER CONTRACT TEST（p197）**

```bash
npm run test:provider
```

> [!info] 建议复习原书图表：第 197 页 - 图 6.8
> 测试日志显示 **provider state change handler 先运行，然后才跑 provider 验证**。
> 核心结论：**state handler 在验证之前执行** —— 这是顺序保证，也是 `verifyProvider()` 能稳定通过的前提。

- 结果：**两个请求都被 provider 成功验证**。
- 别忘了把本地改动 commit 到你 fork 的 GitHub 项目。

#### 6.4 Provider contract tests between a mobile app and data provider（p197）

第 5 章也创建了移动 App 与 movies API 之间的消费者契约。**由于移动端消费者设置里用的是同一个 provider 名字**，所以**不需要任何额外步骤**就能验证移动端契约（**原样保留**，p198）：

```kotlin
class MoviesApiPactTest {
  @Pact(provider = "MoviesAPI", 
consumer = "movies-android-app")     //1
  ...
}
```

`#1` = **MoviesAPI** 这个 provider 名字，是移动端消费者契约设置的一部分。

provider 验证设置里也用了**同一个 provider 名字**（**原样保留**）：

```js
const options = {
  provider: 'MoviesAPI',     //1
  ...
};
const verifier = new Verifier(options);
```

> [!note] Broker 的核心价值（p198-199）
> 跑 provider 验证时，**与 `MoviesAPI` provider 关联的所有契约都会被从 Pact Broker 拉下来**，并对本地 MoviesAPI 服务运行。
> 这正是使用 Pact Broker 的众多好处之一：**provider 可以从不同团队拉取它需要验证的相关契约**，确保**在 provider 把自己的任何变更推到生产之前，这些契约都已验证**。

> [!warning] 原文不一致（显式标注）
> 6.4（p198）的 Kotlin 注解写的是 `consumer = "movies-android-app"`，而第 5 章 Listing 5.9（p160）与生成的契约（p167）里消费者名是 **`"MoviesAndroidApp"`**。
> 两处大小写/拼写不同。按第 5 章实际生成的 Pact 文件（`MoviesAndroidApp`）理解。

#### 6.5 Chapter exercise（p199）

练习：为以下 4 个场景写 Web 或移动消费者测试，并从 provider 侧验证：

```
1. Scenario: Add a new movie
Given there is a movies API
When the consumer adds a new movie by specifying the movie name and date
Then the movies API should accept the movie
And return a status code of 201.

2. Scenario: Add an existing movie
Given there is a movies API
When the consumer adds an existing movie by specifying the movie name and date
Then the movies API should return a status code of 409
And the movies API should return a suitable error message.

3. Scenario: Delete a new movie
Given there is a movies API
When the consumer deletes a new movie that doesn't exist
Then the movies API should return a status code of 404
And a suitable error message.

4. Scenario: Delete an existing movie
Given there is a movies API
When the consumer deletes an existing movie
Then the movies API should return a status code of 200.
```

**POST 请求的 provider 设置略有不同** —— 需要**提供请求体**（**原样保留**，p200）：

```js
provider
    .uponReceiving('a request to add a new movie')
 .withRequest({
    method: 'POST',
    body: YOUR_BODY_HERE
    path: '/movies',
  })
```

**收尾步骤（原样保留，p200）**：

```bash
npm run test:consumer
npm run publish:contract
```

- 别忘了更新 `publish:contract` 脚本里的 `--consumer-app-version`。
- **排障技巧**：如果想重新生成 `WebConsumer-MoviesAPI.json`，**可以直接删掉这个 json 文件** —— 跑 `npm run test:consumer` 之后契约会重新生成。
- 契约发布到 PactFlow 后，再跑 provider 验证测试。
- 卡住时看 `https://github.com/mdcruz/pact-js-example/tree/main` 的 main 分支，或**附录 C**的答案。

> [!warning] 原文脚本名不一致（显式标注）
> 6.5（p200）用的是 `npm run test:consumer` 与 `npm run publish:contract`，而本章前面（p186、p194）与第 4 章定义的脚本名是 **`test:web:consumer`** 与 **`publish:pact`**。
> 三者名称互不相同，按你 `package.json` 里实际定义的为准。

#### 本章小结（Summary，p200-201）

- provider 契约测试的焦点是**验证消费者生成的契约**。
- 契约测试**不应覆盖 provider 的全部业务规则** —— 契约测试**不同于功能测试**，应由 provider 代码库中的**另一套测试**处理。
- **provider states** 让数据 provider 定义"要成功验证消费者契约中的 interaction，自己需要处于什么状态"。
- Pact 通过 **`Verifier` 接口**提供一整套 provider 验证功能。
- 要有效设置 provider states，**消费者侧的 provider state 名字必须与 provider 侧 state handler 的名字匹配**。
- **契约发生变更时，Pact 推荐使用唯一版本号**，以避免契约验证出现不可靠的结果。

> [!warning] 原文章节引用疑误（显式标注）
> 6.3.1（p184）说 *"providerVersion is hard-coded to 1.0.0 for now. We'll look at how to provide better versions in **chapter 8**"*。
> 但第 8 章是事件驱动架构；**版本化实际在第 10 章（10.2.1 Configuring consumer and provider versions）**。
> 这与第 2 章 2.5.4 出现的同类笔误一致（均应为 chapter 10）。

### 第 7 章 Contract testing for GraphQL（p202）

> [!abstract] 本章主线
> GraphQL 简介 → 搭一个 **Apollo Server 4 + Apollo Client** 的电影 GraphQL 示例 → 用 **`GraphQLInteraction` wrapper** 写消费者契约测试 → 发布 → provider 侧验证。
> **重要技术差异**：GraphQL 契约测试用的是 **`PactV2`**（不是第 4 章的 `PactV3`）。

#### 开篇：GraphQL 与 REST 的关系（p202）

- 前几章的数据 provider 一直是 **REST API**。REST 长期被视为事实标准，但**许多公司正转向 GraphQL**。
- **REST 与 GraphQL 可以共存** —— GraphQL **不是 REST 的竞争者或完全替代**。
- 作者在工作项目中常见的做法：**用 GraphQL 作为消费者与各种后端数据服务之间的中间层**，后端可能是 REST、**gRPC** 或 **SOAP**。

> [!note] 原书声明（p202）
> 我们不是 GraphQL 专家，内容来自与开发团队共事的个人经验。想系统学 GraphQL：`www.howtographql.com/`（免费开源教程）。

#### 7.1 A brief introduction to GraphQL（p203）

- **GraphQL**（`https://graphql.org/`）是一个 **API 标准**，提供比 REST **更高效、更强大、更灵活**的替代方案。**Facebook 最初开发**，现由大型开源社区维护。
- **与 REST 的关键差别**：GraphQL 允许**请求描述期望的响应结构** → **单个 API 端点可用于多种用途**。

> [!info] 建议复习原书图表：第 205 / 207 页 - 图 7.1 / 图 7.2
> **图 7.1（REST）**：Web 消费者为拿到所有数据要**向多个端点发多次 GET** → 导致 **under-fetching（取不够）或 over-fetching（取太多）**。
> **图 7.2（GraphQL）**：消费者**只发一个 query**，自己指定数据结构 → **消除 under/over-fetching，还能提升性能**（不用发多次请求）。
> 核心结论：GraphQL 的价值不在"换了个协议"，而在**把"要哪些字段"的控制权从服务端交给消费者** —— 这与契约测试"消费者驱动"的精神天然契合。

**GraphQL SDL（schema definition language）示例（原样保留，p207）**：

```graphql
type Movie {
  id: Int
  name: String
  year: Int
}
```

| 概念 | 说明 |
|---|---|
| **Schema** | 提供大纲/结构（如第 3 章所述）。这份 schema **可被视为消费者发起查询时必须遵守的契约** |
| `type Movie` | **不暴露任何功能**，只定义电影的结构 |
| **Resolver（解析器）** | GraphQL 中 **API 的行为是单独定义的**，由 resolver 函数负责 —— **resolver 知道该去取哪些数据** |

**resolver 示例（原样保留，p207）**：

```js
const resolvers = {
  Query: {
    movie: (root, { movieId }, { dataSources }) => {
      return dataSources.movieApi.getMovieById(movieId);
    }
  }
}
```

- 有了 schema 与 resolvers：如果消费者在 query 里加了 **`rating`**，但 **GraphQL SDL 里没有 `rating`** → **查询会失败**。

> [!note] 关键问答：既然有 schema，为什么还要契约测试？（p207）
> **要！** 有了契约测试，维护 GraphQL API 的团队才能知道：
> 1. **不同的消费者是如何使用这个 API 的**
> 2. 消费者的**哪些 query 会产生错误输出**
> 3. 消费者的**哪些 query 会产生不同的状态码**，例如 **401 或 403**
>
> 这正是第 3 章"schema 无法告诉你消费者怎么用它"的论点在 GraphQL 语境下的重演。

**延伸资源（p208）**：
- *GraphQL in Action*，Samer Buna（Manning, 2021）：`www.manning.com/books/graphql-in-action`
- *Microservice APIs*，José Haro Peralta（Manning, 2022）：`www.manning.com/books/microservice-apis`
- "Introduction to GraphQL"：`https://graphql.org/learn/`
- GraphQL tutorials：`www.apollographql.com/tutorials/`

#### 7.2 GraphQL application overview（p208）

- 示例项目仍在 `https://github.com/mdcruz/pact-js-example`，切到分支 **`setup-contract-tests-graphql`**（fork/下载见附录 B.3 / B.4）。
- 使用 **Apollo**（`www.apollographql.com/`）：服务端 **Apollo Server**，客户端 **Apollo Client**。

**目录结构（原样保留，p208）**：

```
> consumer-mobile
> consumer-web
> data
> graphql
> pacts
> provider
```

> [!warning] 现实 vs 示例
> 现实中消费者与 provider 很可能在**不同项目**里；本例为了学习方便放一起。

**本章的契约测试方向（p208-209）**：

| 方向 | 设定 |
|---|---|
| **本章采用** | consumer ↔ **GraphQL 层**，此时 **GraphQL 层是 provider** |
| 另一种可行方向 | **GraphQL 层作为 consumer**，各个数据源作为 provider（作者在其他项目中见过，**同样有效**） |

> [!note] 原书 Note（p209）
> **当 GraphQL 充当 consumer 时，本书讨论的契约测试原则依然完全适用。**

##### 7.2.1 GraphQL server overview（p209）

GraphQL 服务端由**两个重要文件**组成：

| 文件 | 职责 |
|---|---|
| `data-source.js` | 代表 GraphQL 服务的数据源，目前是 **movies API**；**可以轻松扩展以支持其他数据源** |
| `graphql-server.js` | **主入口**，用于启动 GraphQL 服务；包含 **GraphQL SDL、resolver** 以及启动服务的所有其他设置 |

> [!info] 建议复习原书图表：第 210 页 - 图 7.3
> GraphQL API 全览及各相关文件。
> 核心结论：**GraphQL server 本身不持有数据**，它通过 `data-source.js` 去调 REST 的 movies API —— 这决定了 provider 验证时**必须把 movies API 也跑起来**。

**AN OVERVIEW OF DATA-SOURCE.JS（原样保留，p210）**：

```js
const { RESTDataSource } = require('@apollo/datasource-rest');
class MovieAPI extends RESTDataSource {
  baseURL = 'http://localhost:3001';
  async getMovies() {
    return this.get('/movies');
  }
  async getMovieById(movieId) {
    return this.get(`/movie/${movieId}`);
  }
};
module.exports = MovieAPI;
```

| 要点 | 说明 |
|---|---|
| `RESTDataSource` | `@apollo/datasource-rest` 导出的类，用于**轻松地从 REST API 取数据** |
| `this.get()` | `RESTDataSource` 提供的**内置方法**，用于执行 HTTP 请求 |
| `baseURL` | `http://localhost:3001`（movies API） |

**AN OVERVIEW OF GRAPHQL-SERVER.JS**

导入部分（**原样保留**，p211）：

```js
const { ApolloServer } = require('apollo-server');
const { startStandaloneServer } = require('@apollo/server/standalone');
const MovieAPI = require('./data-source.js');
const gql = require('graphql-tag');
```

> [!warning] 版本提示（原书 Note，p211）
> 本项目使用 **Apollo Server 4**。如果你熟悉 **Apollo Server 3**，两版之间有**重大变化**（本书不展开）。
> 迁移指南：`www.apollographql.com/docs/apollo-server/migration`。
> 因为用 Apollo Server 4，**必须从 `@apollo/server/standalone` 导出 `startStandaloneServer` 函数**，这是**推荐改动**。
> `graphql-tag` 提供 **`gql` 模板字面量标签**，用于解析 GraphQL 查询、定义 schema。

**GraphQL schema（原样保留，p212）**：

```js
const typeDefs = gql`
  type Movie {     //1
    id: Int
    name: String
    year: Int
  }
  type Query {     //2
    movie(movieId: Int!): Movie
    movies: [Movie]
  }
`;
```

| 注解 | 含义 |
|---|---|
| `#1` | **Movie type**，含三个字段：`id`、`name`、`year` |
| `#2` | **Query type**，定义 GraphQL 服务中**允许的所有查询** |

| Type | 说明 |
|---|---|
| `Movie` | 代表一部电影，含 `id`、`name`、`year` |
| `Query` | `movie` 查询代表**单部电影**，**需要必填的 `movieId`**（`Int!` 的 `!` 表示非空）；`movies` 查询代表**电影列表** |

**Resolvers（原样保留，p212）**：

```js
const resolvers = {
  Query: {
    movies: (root, args, { dataSources }) => {
      return dataSources.movieApi.getMovies();     //1
    },
    movie: (root, { movieId }, { dataSources }) => {
      return dataSources.movieApi.getMovieById(movieId);     //2
    },
  },
}
```

`#1` 调用 `getMovies()` 取所有电影；`#2` 调用 `getMovieById()` 并传入 `movieId` 取特定电影。

**启动服务（原样保留，p213）**：

```js
async function startServer() {
  const server = new ApolloServer({
    typeDefs,      //1
    resolvers,     //2
  });
  const { url } = await startStandaloneServer(server, {
    context: async () => {
      return {
        dataSources: {                 //3
          movieApi: new MovieAPI()     //3
        }                              //3
      } //3
    }
  });
  console.log(` GraphQL server ready at ${url}`);
}
startServer();     //4
```

| 注解 | 含义 |
|---|---|
| `#1` | 通过 `typeDefs` 对象传入 GraphQL schema |
| `#2` | 通过 `resolvers` 对象传入 resolver |
| `#3` | 传入 `movieAPI` 数据源用于取数 |
| `#4` | 启动 GraphQL 服务 |

##### 7.2.2 Running the GraphQL server（p213）

```bash
 npm install     
 npm run start:graphql:server
```

- 第一条命令**安装依赖**（若尚未安装）；第二条启动 GraphQL 服务。
- 输出：

```
   GraphQL server ready at http://localhost:4000/
```

> [!info] 建议复习原书图表：第 214 页 - 图 7.4
> 访问 `http://localhost:4000/` 会看到 **GraphQL Playground** —— 一个**图形化、交互式、浏览器内的 GraphQL IDE**。
> 核心结论：可以先用 Playground 手动跑示例查询熟悉 GraphQL，再写契约测试。

**脚本定义（原样保留，p215）**：

```json
"scripts": {
    "start:provider": "cross-env PORT=3001 
node provider/provider-service.js",
    "start:graphql:server": "npm run start:provider & 
node graphql/provider/graphql-server.js"
  }
```

> **该命令同时启动 movie API provider** —— 因为我们的 GraphQL 服务**依赖它**。

##### 7.2.3 Consumer overview（p215）

- 真实项目里 UI 通常用 **React** 展示电影列表；本例**只暴露 UI 需要的函数**。
- `graphql/consumer/graphql-client.js` 分两部分。

**第一部分：设置 ApolloClient（原样保留，p215）**：

```js
const { ApolloClient, InMemoryCache, gql, HttpLink } 
= require('@apollo/client');
const client = new ApolloClient({             //1
  cache: new InMemoryCache({                  //1
    addTypename: false,                       //1
  }),                                         //1
  link: new HttpLink({                        //1
    fetch: require('node-fetch'),             //1
    uri: 'http://127.0.0.1:4000/graphql',     //1
  }),                                         //1
});                                           //1
```

`#1` = 初始化 ApolloClient，以便从 GraphQL 服务取数据。

**第二部分：定义查询（原样保留，p216）**：

```js
const getMovies = async () => {
  const response = await client
    .query({
      query: gql`
        query MoviesQuery {      //1
          movies {               //1
            id                   //1
            name                 //1
            year                 //1
          }                      //1
        }                        //1
      `, //1
    })
    .then((result) => result.data)
    .catch((err) => err.response);
  return response;
};
const getMovieById = async (movieId) => {
  const response = await client
    .query({
      query: gql`
        query Movie($movieId: Int!) {      //2
          movie(movieId: $movieId) {       //2
            id                             //2
            name                           //2
            year                           //2
          }                                //2
        }                                  //2
      `, //2
variables: {
  movieId,
},
    })
    .then((result) => result.data)
    .catch((err) => err.response);
  return response;
};
module.exports = {
  getMovies,
  getMovieById,
};
```

| 注解 | 含义 |
|---|---|
| `#1` | 取所有电影的查询 |
| `#2` | 取单部电影的查询 |

| 函数 | 行为 |
|---|---|
| `getMovies` | 查询所有电影，返回 `id`、`name`、`year`；**出错则返回错误信息** |
| `getMovieById` | 查询单部电影，需要一个 **`movieId` 变量**；找到则返回 `id/name/year`，否则返回错误信息 |

#### 7.3 Consumer contract tests between a consumer and GraphQL layer（p217）

场景 1（**原样保留**）：

```
1. Scenario: Get all movies
Given there is a movies API
When the consumer fetches all movies
Then the movies API should return a status code of 200
And for each movie, it should return the ID, name, and year it was released.
```

> [!note] 关键洞察（p217）
> 因为 **GraphQL 可以看作 movies API 的一层包装（wrapper）**，写消费者契约测试**遵循与标准消费者契约测试相同的模式**（第 4 章那套）。

五步：① 导入依赖 → ② 设置 mock provider → ③ 注册期望 → ④ 验证并生成契约 → ⑤ 发布到 Pact Broker。

##### 7.3.1 Importing the required dependencies（p217）

在 `consumer` 文件夹新建 `graphql-client-contract.spec.js`（**原样保留**，p218）：

```js
const path = require('path');
const { getMovies } = require('./graphql-client.js')
const { Pact, GraphQLInteraction, Matchers } 
= require('@pact-foundation/pact');
const { eachLike } = Matchers;
```

| 依赖 | 用途 |
|---|---|
| `path` | 管理契约文件的目录命名 |
| `getMovies` | 要测的实际查询 |
| `Pact` + `Matchers` | Pact 库 |
| **`GraphQLInteraction`** | **Pact 提供的轻量 wrapper**，让 GraphQL 契约测试更容易 |

> [!warning] 重要版本差异（原书 p218，必记）
> 与第 4 章的消费者契约测试不同，**GraphQL interaction 使用 `PactV2` 而不是 `PactV3`**。
> - **PactV3 引入了破坏性变更**（见 `https://mng.bz/Bgq8`），但 **PactV2 中写契约测试的总体概念不变**。
> - **截至本书写作时，社区有一个开放请求希望 GraphQL 支持 PactV3**（`https://mng.bz/NBE1`）。

##### 7.3.2 Setting up the mock provider（p218）

（**原样保留**）：

```js
const provider = new Pact({
  port: 4000,
  dir: path.resolve(process.cwd(), 'pacts'),
  consumer: 'GraphQLConsumer',
  provider: 'GraphQLProvider',
});
describe('GraphQL example', () => {
  beforeAll(() => provider.setup());
  ...
});
```

| 参数 | 说明 |
|---|---|
| `port: 4000` | **mock provider 的端口**（注意：PactV2 需要显式指定端口，PactV3 是动态分配） |
| `dir` | 契约存放目录：当前工作目录下的 `pacts` 文件夹 |
| `consumer` | `'GraphQLConsumer'` |
| `provider` | `'GraphQLProvider'` |

- 还加了 Jest 的 `describe` 块与 **`beforeAll(() => provider.setup())`** —— 用于**启动 mock provider**。

##### 7.3.3 Registering the consumer expectation（p219）

（**原样保留，p220**）：

```js
beforeAll(() => provider.setup());
describe('When a query to list all movies on /graphql is made', () => {
  beforeAll(() => {
      
    const graphqlQuery = new GraphQLInteraction()
      .uponReceiving('a movies request')
      .withQuery(
        `
        query MoviesQuery {
          movies {
            id
            name
            year
          }
        }
        `
      )
      .withOperation('MoviesQuery')
      .withVariables({})
      .withRequest({
        method: 'POST',
        path: '/graphql',
      })
      .willRespondWith({
        status: 200,
        headers: {
          'Content-Type': 'application/json; charset=utf-8',
        },
        body: {
          data: {
            movies: eachLike(EXPECTED_BODY),
          },
        },
      });
    return provider.addInteraction(graphqlQuery);
  })
});
```

`GraphQLInteraction` 的 DSL 方法：

| 方法 | 作用 |
|---|---|
| `uponReceiving('...')` | 场景名（本例 `'a movies request'`） |
| **`withQuery(...)`** | 传入 **GraphQL 查询** |
| **`withOperation('MoviesQuery')`** | operation 名（**可选**，因为已提供 `MoviesQuery` 作为 operation name，所以调用它） |
| **`withVariables({})`** | 要传给查询的**任意变量**；本例没有，所以传**空对象** |
| `withRequest({ method: 'POST', path: '/graphql' })` | **GraphQL 查询走 POST**，路径是 `/graphql` |
| `willRespondWith({...})` | 响应细节：`status: 200` + 正确的 header 类型 + body |
| `provider.addInteraction(graphqlQuery)` | 把 interaction 注册到 mock provider |

**期望体（原样保留，p221）**：

```js
const EXPECTED_BODY = { id: 1, name: "My GraphQL movie", year: 1999 };
```

- 具体值可随意改，**只要数据类型匹配**。用 **`eachLike`** 匹配规则保证**类型匹配所有值** → provider 返回不同值但类型相同时测试仍通过。
- 注意 **GraphQL 响应体包在 `data.movies` 下**（与 REST 直接返回数组不同）。

##### 7.3.4 Verifying the consumer test and generating the contract（p221）

```js
test('returns the correct response', async () => {
  const response = await getMovies();
});
```

```js
test('returns the correct response', async () => {
  const response = await getMovies();
  expect(response.movies[0]).toEqual(EXPECTED_BODY);
});
```

**验证并生成契约（原样保留，p222）**：

```js
provider.verify();
provider.finalize();
```

**完整测试（原样保留，p223）**：

```js
const path = require('path');
const { getMovies } = require('./graphql-client.js')
const { Pact, GraphQLInteraction, Matchers } 
= require('@pact-foundation/pact');
const { eachLike } = Matchers;
const provider = new Pact({
  port: 4000,
  dir: path.resolve(process.cwd(), 'pacts'),
  consumer: 'GraphQLConsumer',
  provider: 'GraphQLProvider',
});
const EXPECTED_BODY = { id: 1, name: "My GraphQL movie", year: 1999 };
describe('GraphQL example', () => {
  beforeAll(() => provider.setup())
  describe('When a query to list all movies on /graphql is made', () => {
    beforeAll(() => {
      const graphqlQuery = new GraphQLInteraction()
        .uponReceiving('a movies request')
        .withQuery(
          `
          query MoviesQuery {
            movies {
              id
              name
              year
            }
          }
        `
        )
        .withOperation('MoviesQuery')
        .withVariables({})
        .withRequest({
          method: 'POST',
          path: '/graphql',
        })
        .willRespondWith({
          status: 200,
          headers: {
            'Content-Type': 'application/json; charset=utf-8',
          },
          body: {
            data: {
              movies: eachLike(EXPECTED_BODY),
            },
          },
        });
      return provider.addInteraction(graphqlQuery);
    });
    it('returns the correct response', async () => {
      const response = await getMovies();
      expect(response.movies[0]).toEqual(EXPECTED_BODY);
      provider.verify();
      provider.finalize();
    });
  });
});
```

**运行脚本（原样保留，p224）**：

```json
"scripts": {
   "test:graphql:consumer": "jest 
graphql/consumer/graphql-client-contract.spec.js"
 }
```

```bash
npm run test:graphql:consumer
```

> [!info] 建议复习原书图表：第 225 页 - 图 7.5
> GraphQL 消费者契约测试的运行输出（1 个测试通过）。
> 核心结论：跑完后 Pact 同样生成契约并存到 `pacts` 目录；若你也在第 4 章生成过 Web 消费者契约，目录里会有**两个文件**：

```
> consumer-mobile
> consumer-web
> data
> graphql
> pacts
  { } GraphQLConsumer-GraphQLProvider.json
  { } WebConsumer-MoviesAPI.json
> provider
```

##### 7.3.5 Publishing the contract to Pact Broker（p226）

- 用第 4 章创建的**同一个 `publish:pact` 脚本**；确保已导出 Pact Broker URL 与 token（4.4 节）。

```bash
npm run publish:pact
```

> [!info] 建议复习原书图表：第 226 页 - 图 7.6
> 终端输出显示**两份契约被发布** —— 一份 Web 消费者、一份 GraphQL。
> 核心结论：`publish:pact` 发布的是 `./pacts` 目录下的**所有**契约文件，所以新增消费者不需要改发布脚本。

#### 7.4 Provider contract tests between a consumer and GraphQL layer（p227）

- 与第 6 章（Web consumer ↔ REST API）的 provider 契约测试**设置类似**。
- **唯一要注意**：**我们的 GraphQL 服务依赖 movies API**（图 7.7，p228）。

> [!info] 建议复习原书图表：第 228 页 - 图 7.7
> 消费者向 GraphQL 服务发查询，而 GraphQL 服务**又依赖 Movies API**。
> 核心结论：这形成了一条**两跳链路**，因此"契约测试该建在哪一层"成了必须做的架构选择（见下方三种方案）。

**三种可选的契约测试建法（p227-228）**：

| 方案 | 做法 | 特点 |
|---|---|---|
| **A** | 在 **GraphQL 服务 ↔ movies API** 之间建契约测试（GraphQL 服务是 consumer，movies API 是 provider） | GraphQL 服务**需要与自己的消费者协作**，确保消费者的期望被覆盖 |
| **B** | 在 **consumer ↔ GraphQL 服务（作为 provider）** 之间建契约测试，并**把对 movies API 的调用 stub 掉** | 隔离，不依赖下游 |
| **C** | 在 **consumer ↔ GraphQL 服务（作为 provider）** 之间建契约测试，且**确保 movies API 已启动运行** | **本章采用**（因为示例项目简单） |

> [!tip] 选型原则（p228）
> **选对你和你的团队最有意义的那一种**。本例项目简单，选了方案 C。

**Provider 契约测试（原样保留，p229）**：

新建 `graphql/provider/graphql-server-contract.spec.js`：

```js
const { Verifier } = require('@pact-foundation/pact');
const options = {
  provider: 'GraphQLProvider',
  providerBaseUrl: `http://localhost:4000/graphql`,
  pactBrokerUrl: process.env.PACT_BROKER_BASE_URL,
  pactBrokerToken: process.env.PACT_BROKER_TOKEN,
  providerVersion: '1.0.0',
  publishVerificationResult: true,
  consumerVersionTags: ['main'],
};
const verifier = new Verifier(options);
describe('Pact Verification', () => {
  test('should validate the expectations of GraphQLConsumer', () => {
    return verifier
      .verifyProvider()
      .then(output => {
        console.log('Pact Verification Complete!');
        console.log('Result:', output);
      });
  });
});
```

> 与第 6 章的差别**只有 `provider` 与 `providerBaseUrl` 两个值**。

**脚本（原样保留，p229）**：

```json
 "scripts": {
    "start:provider": "cross-env PORT=3001 
node provider/provider-service.js",
    "start:graphql:server": "npm run start:provider 
& node graphql/provider/graphql-server.js",
    "test:graphql:provider": "npm run start:graphql:server 
& jest graphql/provider/graphql-server-contract.spec.js --testTimeout=20000"
  }
```

- `test:graphql:provider` 会**先跑 `start:graphql:server`**，从而**同时启动 GraphQL 服务与 movies API**。

> [!info] 建议复习原书图表：第 230 / 232 页 - 图 7.8 / 图 7.9
> 图 7.8 = GraphQLConsumer 与 GraphQLProvider 之间 pact 验证的运行输出；图 7.9 = PactFlow 中该契约**已被验证（success 状态）**。
> 核心结论：provider 验证时 **GraphQL 端点被当作普通 HTTP provider**，只是 `providerBaseUrl` 指向 `/graphql`。

#### 7.5 Chapter exercise（p233）

练习场景（**原样保留**）：

```
1. Scenario: Get a single movie
Given there is a movies API
When the consumer fetches a single movie
Then the movies API should return a status code of 200
And the ID, name, and year the movie was released.
```

**命令（原样保留，p233）**：

```bash
  npm run test:graphql:consumer
  npm run publish:contract
  npm run test:graphql:provider
```

- 别忘了**手动更新** `publish:contract` 脚本里的 `--consumer-app-version`。

> [!tip] 用 Jest 生命周期钩子消除重复（原书建议，p233）
> ```js
>   afterAll(() => provider.finalize());
>   afterEach(() => provider.verify());
> ```
> 这样就不必在每个测试里重复调用 `verify()` / `finalize()`。

- 卡住时参考 main 分支的 `graphql/consumer/graphql-client-contract.spec.js`（`https://github.com/mdcruz/pact-js-example/tree/main`）或**附录 C**。

#### 本章小结（Summary，p234）

- **GraphQL** 是一种新的 API 标准，提供比 REST 更高效、更强大、更灵活的替代方案。
- 契约测试对 GraphQL 团队有价值，因为它们能知道**消费者如何使用其数据、哪些 query 产生错误输出、哪些 query 产生不同的状态码**。
- **Apollo** 是一套用于 GraphQL 应用的工具集合。
- 从 REST API 取数据用 **`@apollo/datasource-rest`** 包，便于执行 HTTP 操作供 GraphQL 服务使用。
- **`apollo-server`** 是创建服务端 GraphQL 的开源库。
- **`@apollo/client`** 是创建客户端 GraphQL 的开源库，并提供与 **React** 的内置集成。
- **Pact 通过 `GraphQLInteraction` wrapper 提供对 GraphQL 契约测试的支持**。

### 第 8 章 Contract testing for event-driven architecture（p235）

> [!abstract] 本章主线
> 事件驱动架构下怎么落地 CDCT：**Node.js + Kafka + pact-js message**。
> 关键角色映射：**subscriber（订阅方）= consumer，producer（生产方）= provider**。
> consumer 侧用 **`MessageConsumerPact`** + **`asynchronousBodyHandler`**；producer 侧用 **`MessageProviderPact`** + **`providerWithMetadata`**。

#### 开篇：为什么事件也需要契约测试（p235）

- 前几章讲 API；如果你的系统是**事件驱动架构**，就需要理解**如何用消息实现 CDCT**。
- 在微服务环境中，**事件消息常常异步地提供给众多消费者更新**。确保**消息契约中不出现破坏性变更**，是让消费事件的服务获得无缝体验的关键。

**核心风险（图 8.1，p236）**：

| 阶段 | 说明 |
|---|---|
| 演进 | **事件消息的结构会在整个开发过程中演进** → **事件消息的版本会变化** |
| 向后兼容 | 消息内容**可以是向后兼容的** |
| 破坏性变更 | 但当**需要引入破坏性变更**时，**该事件消息的订阅者必须被通知**，并实现应对该破坏性变更所需的代码 |
| **契约的价值** | 使用契约，**事件 producer 可以确保所有消费者都已采用新的 major 版本，然后才废弃旧版本的事件消息** |

> [!info] 建议复习原书图表：第 236 页 - 图 8.1
> 事件被引入破坏性变更时，**订阅者需要从版本 1 迁移到版本 2**，实现新的消息契约变更。
> 核心结论：**契约给了 producer 一个"确认所有订阅者都迁移完毕"的依据** —— 否则你不知道何时能安全地废弃旧版本消息。

#### 8.1 Introduction to asynchronous API testing（p236）

- 本章的事件基础设施是前面几章 movies 示例的**改编版**。
- 在事件导向系统中：**不是调用 API 端点，而是把消息发布到 topic**，由**已订阅这些 topic 的组件**接收。

> [!warning] 工具局限（原书 p236 明确承认）
> **Pact 框架是围绕 HTTP 请求构建的** —— 这在实现基于消息的通信时**是该工具的一个局限**。
> 因此本章聚焦于"通过名为 **Kafka** 的事件代理更新电影数据"的场景。**Kafka 是一个开源分布式消息系统**。
> **契约测试框架的每一部分会坐落在事件基础设施的不同部分上** → 理解事件实现很重要。

**示例链路（图 8.2，p237-238）**：

1. **Web 客户端**发布一条"新增电影"的消息 → **移动客户端**向 **"movies" Kafka topic** 发送异步消息。
2. 一个**后端服务订阅 "movies" topic**，把新电影数据**加入数据库**。
3. 下次用户搜索电影时，就能在搜索结果里看到这部新电影。

| 角色 | 动作 |
|---|---|
| **producer** | 发布一个事件，**触发**在 Kafka 消息代理上新增电影 |
| **message broker** | 职责是**在数据源之间传递数据**；本例中**把消息挂到特定 topic** |
| **subscriber（订阅者）** | 订阅该 topic 的服务**收到创建电影的消息** → **处理该消息**并执行新增电影所需的步骤 |

**本章的场景（原样保留，p238）**：

```
1. Scenario: Add a new movie
Given that the movie doesn't exist
When a producer publishes a message to add a new movie
And the body includes the movie name and release date
Then the message is published to the "movies" topic.
```

> [!info] 建议复习原书图表：第 238-239 页 - 图 8.3
> **CDCT 术语与事件流的关系（注意是"反转"的）**。
> 核心结论（p238-239，必背）：**就契约测试定义而言，subscriber 对应 consumer，producer 等同于 provider**。
> **event consumer 把带有消息内容期望的 Pact 契约发布到 Pact Broker**；**provider 再拿契约里的消息内容对真实实现重放**，以在 Pact Broker 中验证该 Pact 契约。

#### 8.2 Pact consumer message setup with Kafka（p239）

- 先关注 **producer 构造事件消息** 与 **consumer 处理事件消息** —— 聚焦"消息构造"与"消息 handler"，能回答"**契约测试该嵌在事件代码的哪里**"。
- 原书声明：**我们不是事件架构专家**，代码仅供参考。

三步：

1. 使用 **pact-js**（`https://github.com/pact-foundation/pact-js`）实现
2. 用 **Node.js 与 npm** 安装依赖
3. 用 **Jest** 框架写测试

代码仓库：`https://github.com/mdcruz/pact-js-example/`

##### 8.2.1 Requirements（p240）

| 依赖 | 说明 |
|---|---|
| **Node.js** | 必需 |
| **Git + GitHub 访问** | 必需 |
| **Docker** | **可选**，**只有当你想跑 Kafka 集群时才需要** |

**Listing 8.1 package.json（原样保留，p240）**：

```json
"dependencies": {
    ...
    "kafkajs": "^2.2.4"
},
"devDependencies": {
    "@pact-foundation/pact": "12.1.0",
    "jest": "29.7.0"
}
```

| 包 | 版本 |
|---|---|
| `kafkajs` | `^2.2.4` |
| `@pact-foundation/pact` | `12.1.0` |
| `jest` | `29.7.0` |

#### 8.3 Kafka consumer implementation（p240）

**event handler（Listing 8.2，原样保留，p241）**：

```js
const repository = require("./movie.repository");
const Movie = require('./movie');
const handler = (message) => {     //1
  return Promise.resolve(
  repository.insert(     //2
    new Movie(message.name, message.year)     //3
  )
)
}
module.exports = handler
```

| 注解 | 含义 |
|---|---|
| `#1` | 接收事件消息 |
| `#2` | 把消息转换成 Movie 对象 |
| `#3` | 把数据插入数据库 |

> [!info] 建议复习原书图表：第 241 页 - 图 8.4
> 处理事件的三个步骤：**收到消息 → 转换成 Movie 对象 → 插入数据库**。
> 核心结论：**"转换成 Movie 对象"这一步正是契约测试要守护的点** —— 消息格式不对，这一步就会崩。

- **provider 产生的事件消息只发送 `name` 和 `year`**，因为 **ID 由 consumer 生成**。

**Listing 8.3 Movie object type（原样保留，p242）**：

```js
class Movie {
    constructor(id, name, year) {
        this.id = id;
        this.name = name;
        this.year = year;
    }
}
module.exports = Movie;
```

**Listing 8.4 Movie repository（原样保留，p242）**：

```js
class MovieRepository {
    constructor() {
        this.movies = new Map([]);
    }
    async insert(movie) {
        const id = 100;     //1
        return this.movies.set(id, movie.name, movie.year);
    }
}
module.exports = new MovieRepository();
```

`#1` = 更新数据库 id。

> [!note] 示例简化说明
> Listing 8.4 的 repository **只是设置一个 map 值** —— **真实场景中这里就是数据库代码**。**movie repository 生成 id 值**，并把事件数据传给数据源。

**Listing 8.5 Kafka service（原样保留，p243）**：

```js
const { Kafka } = require('kafkajs');
const clientId = 'movie-event';
const kafka = new Kafka({
  clientId: clientId,
  brokers: ['localhost:9092']
});
const consumer = kafka.consumer({ groupId: clientId });
const consumeMovieStream = async (handler) => {
  await consumer.connect();
  await consumer.subscribe({ topic: 'movies', fromBeginning: false });
  await consumer.run({
    eachMessage: async ({ topic, partition, message }) => {
      try {
        await handler(JSON.parse(message.value.toString()));
      } catch (e) {
        console.error('unable to handle message', e);
      }
    },
  })
}
module.exports = consumeMovieStream;
```

| 要点 | 说明 |
|---|---|
| `clientId` | `'movie-event'`，作为客户端的**唯一标识** |
| `brokers` | `['localhost:9092']` |
| `consumer.subscribe({ topic: 'movies', fromBeginning: false })` | 订阅 **"movies"** topic，`fromBeginning: false` |
| `eachMessage` | 收到事件时，**把消息以 JSON 对象形式传给 handler** |

- `consumeMovieStream` 接收一个参数，即 Listing 8.2 的 **movie handler 函数**。

**Listing 8.6 Server（原样保留，p243）**：

```js
const app = require('express')();
const cors = require('cors');
const consumeMovieStream = require('./src/service/kafka');
const streamHandler = require('./src/movies/movie.handler');
const port = 8080;
const init = () => {
    app.use(cors());
    consumeMovieStream(streamHandler);
    return app.listen(port, () => 
      console.log(`Provider API listening on port ${port}...`));
};
init();
```

> [!info] 建议复习原书图表：第 245 页 - 图 8.5
> 完整的事件 handler 实现：从事件被生产的那一刻，到数据被插入数据库。
> 核心结论：**事件消息必须格式正确，因为它需要被转换成 Movie 对象才能插入数据库** —— 这就是契约的守护点。

**可选：用 Docker 跑真实 Kafka 集群（p243）**

```bash
npm run start:kafka
```

- **需要已安装 Docker**（见 8.2.1）。
- docker-compose 文件包含 **Kafka 实例、Kafka UI、以及用于创建 "movies" topic 的 init 脚本**。

**Listing 8.7 Docker Compose Kafka cluster（原样保留，p243）**：

```yaml
version: '3.8'
services:
  kafka:
    image: confluentinc/cp-kafka:6.0.14
    platform: linux/amd64
    depends_on:
      - zookeeper
    ports:
      - '29092:29092'
      ...
  init-kafka:
    image: confluentinc/cp-kafka:6.0.14
    depends_on:
      - kafka
  ...
  kafka-ui:
    image: provectuslabs/kafka-ui:latest
    ports:
      - 8085:8080
  ...
  zookeeper:
    image: confluentinc/cp-zookeeper:6.0.14
    platform: linux/amd64
    ports:
      - '22181:2181'
  ...
```

| 服务 | 镜像 | 端口 |
|---|---|---|
| `kafka` | `confluentinc/cp-kafka:6.0.14` | `29092:29092` |
| `init-kafka` | `confluentinc/cp-kafka:6.0.14` | —（建 topic） |
| `kafka-ui` | `provectuslabs/kafka-ui:latest` | **`8085:8080`** |
| `zookeeper` | `confluentinc/cp-zookeeper:6.0.14` | `22181:2181` |

> [!info] 建议复习原书图表：第 246 页 - 图 8.6
> **Kafka UI 在端口 8085**，显示本地 Kafka 集群运行中且 **"movies" topic 已就绪**，证明 Kafka 集群启动成功。

消费事件：

```bash
consume:kafka:message
```

> [!warning] 原文端口不一致（显式标注）
> 消费者侧的 Kafka 连接（Listing 8.5，p243）用的是 **`brokers: ['localhost:9092']`**；
> producer 侧（Listing 8.18，p255）用的是 **`brokers = ["localhost:29092"]`**；
> 而 docker-compose 只把 **`29092`** 映射了出来。
> 三处端口不一致。按 docker-compose 实际暴露的 **`29092`** 理解，消费者侧的 `9092` 疑为笔误。

#### 8.4 Event handler consumer test implementation（p247）

> [!note] 核心设计（p247）
> 契约测试直接连接**消息**与 **movie event handler** → **服务内 event handler 实现的任何改动会自动反映到测试实现里**。
> 测试里用的 message 与 handler 实现**和服务里用的是同一份**；**唯一差别是 Kafka 服务被替换成了 Pact mock server**。
> Pact 消费者测试**加在 `movie.handler` 文件旁边**（也可以放在你放 Jest 测试的任何地方），见图 8.7。

**Listing 8.8 Pact handler test imports（原样保留，p247）**：

```js
const {
  MatchersV3,
  MessageConsumerPact,
  asynchronousBodyHandler,
} = require("@pact-foundation/pact");
const movieEventHandler = require('./movie.handler');
const { like } = MatchersV3;
const path = require("path");
```

| 导入 | 用途 |
|---|---|
| `MessageConsumerPact` | 消息消费者 Pact |
| **`asynchronousBodyHandler`** | **异步消息 handler** 适配器 |
| `MatchersV3` + `like` | 匹配器 |
| `movieEventHandler` | 相对路径引用的 movie handler 函数 |

**Listing 8.9 Pact message configuration（原样保留，p248）**：

```js
describe("Kafka handler", () => {
  const messagePact = new MessageConsumerPact({
    consumer: "ConsumerEvent",
    provider: "EventProducer",
    dir: path.resolve(process.cwd(), "pacts"),
    logLevel: "info",
  });
```

| 配置 | 值 |
|---|---|
| `consumer` | `"ConsumerEvent"` |
| `provider` | `"EventProducer"` |
| `dir` | 存放生成 Pact 文件的文件夹 |
| `logLevel` | `"info"`（测试输出的日志级别） |

**构建 Pact 契约的三步（图 8.8，p248-249）**：

1. **Start with a description of the contract interaction**
2. **Add message content**
3. **Add event metadata**

**① Listing 8.10 Expects to receive（原样保留，p249）**：

```js
.expectsToReceive("a movie add event")
```

- 描述具体的 interaction（本例：新增一部电影）。
- 它会**被传给 provider**，provider 可以在测试开始前**设置它需要的任何数据**并**产生 movie add 事件** —— 例如，**如果他们需要让电影名唯一，可以先删除数据库中同名的电影**。

**② Listing 8.11 With content（原样保留，p250）**：

```js
.withContent({
  name: like("The World's End"),
  year: like("2013")
})
```

- 声明期望的消息内容，包含 **JSON 键值对**与**类型匹配器**。
- 本例用 **`like`** 匹配器 —— 只要求**实际值是"类似该类型"的值**。

**③ Listing 8.12 With metadata（原样保留，p250）**：

```js
.withMetadata({
  "contentType": "application/json",
  "kafka_topic": "movies",
})
```

- 设置需要的**任何 header 风格的值**。
- 本 Kafka 示例中：**Kafka topic 与内容类型一起发送**。

**Listing 8.13 Verify event handler（原样保留，p250）**：

```js
.verify(asynchronousBodyHandler(movieEventHandler));
```

- builder 组件定义完事件消息的期望后，**必须验证 event handler**，检查期望**是否与真实的 event handler 代码匹配**。
- 用 Pact 的 **`asynchronousBodyHandler`** 函数，**传入 `movieEventHandler`** 作为参数。

> [!info] 建议复习原书图表：第 250 页 - 图 8.9
> Pact 响应中，**mock 事件成为测试内实际返回的内容 + metadata**。
> 核心结论：`verify()` 会把 mock 消息**真正喂给真实的 handler 函数**，handler 能跑通才算契约通过 —— 这比"只比对 JSON"强得多。

**Listing 8.14 Movie event handler test（原样保留，p251）**：

```js
it("accepts a movie event", () => {
  return messagePact
  .expectsToReceive("a movie add event")
  .withContent({
    name: like("The World's End"),
    year: like("2013")
  })
  .withMetadata({
    "contentType": "application/json",
    "kafka_topic": "movies",
  })
  .verify(asynchronousBodyHandler(movieEventHandler));
});
```

> **验证步骤在成功时会生成 pact 契约**。

#### 8.5 Event consumer contract generation（p251）

```bash
npm run test:event:consumer
```

> [!info] 建议复习原书图表：第 251-252 页 - 图 8.10 / 图 8.11
> 图 8.10 = 控制台输出，测试通过时显示绿色的 **PASS**；图 8.11 = `pacts` 文件夹中出现生成的 **`ConsumerEvent-EventProducer.json`**，准备发布到 Pact Broker。
> 核心结论：与 HTTP 契约一样，**消息契约也是测试成功的副产物**。

**Listing 8.15 Event movie Pact, part 1（原样保留，p252）**：

```json
"consumer": {
  "name": "ConsumerEvent"
},
"provider": {
  "name": "EventProducer"
}
```

**Listing 8.16 Event movie Pact, part 2（原样保留，p253）**：

```json
"messages": [
    {
      "contents": {
        "name": "The World's End",
        "year": "2013"
      },
      "description": "a movie add event",
      "matchingRules": {
        "body": {
          "$.name": {
            "combine": "AND",
            "matchers": [
              {
                "match": "type"
              }
            ]
          },
          "$.year": {
            "combine": "AND",
            "matchers": [
              {
                "match": "type"
              }
            ]
          }
        }
      },
      "metadata": {
        "contentType": "application/json",
        "kafka_topic": "movies"
      }
    }
  ]
```

**消息契约结构对照（关键）**：

| 契约字段 | 来源方法 |
|---|---|
| **`messages` 数组**（替代 HTTP 契约里的 `interactions`） | 消息契约的顶层容器 |
| `contents` | **`withContent()`** |
| `description` | **`expectsToReceive()`** |
| `matchingRules` | `withContent()` 里用到的 matchers，例如 `like("2013")` |
| `metadata` | **`withMetadata()`** |

**Listing 8.17 Event movie Pact, part 3（原样保留，p253）**：

```json
  "metadata": {
    "pact-js": {
      "version": "12.1.0"
    },
    "pactRust": {
      "ffi": "0.4.9",
      "models": "1.1.11"
    },
    "pactSpecification": {
      "version": "3.0.0"
    }
  }
```

> [!info] 建议复习原书图表：第 255 页 - 图 8.12
> Pact Broker 中的消费者事件契约版本，带一个 event producer，**准备好供 provider 验证**。
> 核心结论：契约发布后，**消息的生产方就可以来验证这份消息契约了**。

#### 8.6 Kafka producer implementation（p255）

**Listing 8.18 Movie event producer setup（原样保留，p255）**：

```js
const { Kafka } = require("kafkajs")
const { createMovie } = require("./movie.event")
const clientId = "movie-event"
const brokers = ["localhost:29092"]
const topic = "movies"
const kafka = new Kafka({ clientId, brokers })
const producer = kafka.producer()
```

| 要点 | 说明 |
|---|---|
| `kafkajs` | 用于**创建到 Kafka broker 的连接** |
| Kafka 配置 | 需要 **client ID** 与 **brokers 列表**；**client ID 必须唯一**，用于标识特定的 producer |
| `kafka.producer()` | 配置好连接后调用 producer 函数 |

**Listing 8.19 Movie event producer message（原样保留，p256）**：

```js
const produce = async (name, year) => {
    await producer.connect()
    const message = createMovie(name, year)
    await producer.send({
        topic,
        messages: [
          {
             key: "1",
             value: JSON.stringify(message)
          }
        ],
    })
}
module.exports = produce
```

| 步骤 | 说明 |
|---|---|
| ① | **连接到 Kafka 实例** |
| ② | 用 **`createMovie`** 函数**构造消息内容** |
| ③ | **把消息发送到 Kafka topic** —— 需要 **topic 名** 与 **messages 数组**；**消息对象必须包含 `key` 与 `value`**，`value` 里是电影消息内容 |

**Listing 8.20 Create movie（原样保留，p256）**：

```js
function createMovie(name, year) {
    return {
        name: name,
        year: year,
    }
}
module.exports = {
    createMovie
}
```

> [!warning] 关键设计原则（原书 p256 强调）
> **把消息内容的创建分离出来非常重要**。
> 因为 —— **Pact message 框架独立于任何消息代理**。因此，**为了 Pact 测试，消息内容必须被抽象出来**（即 `createMovie` 不要和 Kafka 耦合）。
> 这与第 3 章 3.8.2 的要求一致：**必须把消息对象从底层事件技术中抽象出来**。

生产事件：

```bash
npm run produce:kafka:message
```

该脚本运行 `index.js`（**原样保留，p257**）：

```js
const produce = require("./src/movie.producer");
produce("test", "2023")
```

> [!info] 建议复习原书图表：第 257 页 - 图 8.13
> movie producer 执行三个动作：**① 连接本地 Kafka 实例 → ② 创建电影事件消息 → ③ 把消息发布到 Kafka topic**。
> 核心结论：**只有第 ② 步（createMovie）是契约测试要验证的**，①③ 属于基础设施，应由集成测试覆盖。

#### 8.7 Event producer test implementation（p258）

- 测试**放在 `movie.event` 代码旁边**（图 8.14）→ **事件消息的任何改动都会被 provider 测试实现自动感知**。

**Listing 8.21 Movie producer test setup（原样保留，p258）**：

```js
const {
    MessageProviderPact,
    providerWithMetadata,
  } = require('@pact-foundation/pact');
  const { createMovie } = require('./movie.event');
```

**Listing 8.22 Message provider constructor（原样保留，p259）**：

```js
    const provider = new MessageProviderPact({
      messageProviders: {
        'a movie add event': providerWithMetadata(() => 
          createMovie("The World's End", "2013"), {
            kafka_topic: 'movies'
        }),
      },
      logLevel: 'info',
      provider: 'EventProducer',
      providerVersion: '1.0.0',
      providerVersionBranch: 'main',
      pactBrokerUrl: process.env.PACT_BROKER_URL,
      pactBrokerToken: process.env.PACT_BROKER_TOKEN,
    });
```

| 元素 | 说明 |
|---|---|
| `messageProviders` | 接收一个对象：**key 是 Pact interaction 的 description**（本例 `"a movie add event"`）；**value 是 provider + metadata 函数** |
| **`providerWithMetadata(fn, metadata)`** | **第一个参数是"构造 body 内容"的函数，第二个参数是事件的 metadata**；本例传入前面定义的 `createMovie` |
| `logLevel` | `'info'` |
| `provider` | `'EventProducer'` |
| `providerVersion` | `'1.0.0'` |
| **`providerVersionBranch`** | `'main'` |
| `pactBrokerUrl` / `pactBrokerToken` | 从环境变量读取（注意此处变量名是 **`PACT_BROKER_URL`**，与第 4/6/7 章用的 `PACT_BROKER_BASE_URL` 不同） |

**Listing 8.23 Movie event provider test（原样保留，p259）**：

```js
it('sends a valid movie', () => {
    return provider.verify();
});
```

- 测试只是**验证在 message provider Pact 构造函数中设置的 message provider**。
- **构造函数里定义了 Pact Broker 详情** → **所有与 provider 名 `'EventProducer'` 关联的契约都会被从 broker 拉下来并验证**（图 8.15，p259-260）。

> [!info] 建议复习原书图表：第 260 / 261 页 - 图 8.15 / 图 8.16
> 图 8.15 = producer/provider **从 Pact Broker 拉下 Pact 契约**，验证**消息的内容与 metadata**。
> 图 8.16 = 运行输出显示 **PASS**，并在**具体被验证的 content 与 metadata 旁显示 OK**。
> 核心结论：**消息契约验证同时校验 body content 与 metadata（含 `kafka_topic`）** —— 这与 HTTP 契约只校验请求/响应不同。

#### 本章小结（Summary，p261-262）

- 在事件驱动场景中，**事件 topic 的订阅者（subscriber）是 consumer，事件的生产者（producer）是 provider** —— 二者构成契约测试关系。
- **Pact 在核心 pact-js 包中就支持事件消息**，可与 JavaScript 测试框架一起使用。
- **Pact builder 构造 contents 数据与 metadata 期望**，为 producer 创建契约测试消息。
- Pact 消息测试**在测试成功运行后生成契约**，在 Pact 规范中以 **`messages` 数组**表示。
- **Pact 消息 provider 测试实现只聚焦于消息 body 方法** —— 这意味着它**独立于任何具体的事件工具**。

### 第 9 章 Storing, hosting, and securing the contracts（p263）

> [!abstract] 本章主线
> 为什么需要 **Pact Broker** → 核心特性（**network diagram / 版本配对 / matrix**）→ 三种托管选项对比 → **PactFlow（SaaS）** 搭建、token、用户管理、stub 与徽章 → **自建（Docker / Kubernetes）** → SaaS vs 自建决策。
> 目标读者（原书 p263）：**做工具选型的人、掌握工具预算的决策者、负责维护自建工具的人**。

**Pact Broker 在契约测试流程中的 4 步（图 9.1，p264-265）**：

1. **consumer 把消费者契约推到 Pact Broker**
2. **provider 从 Pact Broker 拉取契约**
3. **provider 把契约的验证状态发布到 Pact Broker**
4. **consumer 从 Pact Broker 拉取验证状态**，检查自己能否部署应用

> [!note] 定位重申（p263）
> 如 3.4 节所定义：broker 的目的**不是"撮合"，而是组织并促进契约生命周期**（无论契约存放在哪里）。
> Pact Broker **远不止"存契约"** —— 本章还会探索 **network diagram** 与 **stub URL** 等特性。
> 原书常被人问："投资 PactFlow 还是维护开源 Pact Broker，值得吗？" —— 观点基于经验与测试社区用户的交流，**但最终必须和你的团队内部讨论**。

#### 9.1 Why we need Pact Broker（p265）

Pact Broker 支持契约测试流程的四种方式：

1. **Sharing contracts across repositories（跨仓库共享契约）**
2. **Changing contracts between branches and environments（跟踪分支与环境之间的契约变化）**
3. **Coordinating releases across teams（协调跨团队发布）**
4. **Integrating into CI/CD processes and pipelines（集成进 CI/CD 流程与流水线）**

**① 跨仓库共享**：仓库常按**应用、服务或团队**拆分（如前端/后端），但**两个团队都需要契约** → 就得讨论"契约放哪"。契约可以存在 **provider 服务仓库**里，也可以存在**团队共享的独立仓库**里 → 但那样**需要自定义实现**在测试阶段跨仓库共享。**Pact Broker 提供了一种简单的共享方式**。

**② 跟踪分支与环境间的变化**（图 9.2，p266-267）：

| 情节 | 说明 |
|---|---|
| provider 服务某个端点有 bug | 在 **2.1.1** 版本修好，想尽快部署 |
| 约束 | 该 API 变更**必须与所有消费者的 interactions 兼容** |
| 同时发生的事 | 消费者也在**用该 API 端点的额外数据更新 UI**，改变了契约里的 interactions；但**消费者下周才部署** |
| 需求 | provider 服务**既要验证生产中的契约版本，也要验证新契约** |
| Broker 的作用 | 图 9.2 展示了**所有不同的契约版本以及 provider 验证指向哪里**，让上述场景容易测试得多 |

**③ 协调发布**：一种确保变更不破坏应用的做法是**在风险区域跑回归测试**。Pact Broker 中的契约**能促进发布流程**，并提供"特定契约差异不会造成问题"的更多信心。

**④ 集成 CI**：Pact Broker 提供 **CLI**，可**便捷访问 provider 验证状态**与 **webhooks**（用于触发依赖的 CI 流水线）。

##### 9.1.1 Pact Broker core features（p268）

- 单体应用中跟踪版本与依赖变化很容易；**微服务下有太多活动部件和代码变更要对齐**。

**核心特性 1：Network diagram（网络图）**

- 从 provider 视角引入契约测试的一个关键原因：**搞清楚所有与自己的服务交互的消费者** —— 在大规模微服务环境中很难做到。
- 可视化手段可以是分布式追踪与监控；**Pact Broker 提供了极佳的服务连接可视化 —— network diagram**。
- 机制：**消费者发布契约时会在契约里带上 provider 名字** → **consumer 与 provider 的名字就成为 network diagram 上的点**（图 9.3，p269）。
- 价值：**在一处可视化所有消费者**，让 provider 团队能**便捷地把变更传达给消费者团队**。

> [!info] 建议复习原书图表：第 269 页 - 图 9.3
> Pact Broker network diagram，显示多个消费者向 API 服务 provider 发请求。
> 核心结论：**契约的"参与方命名"不只是元数据，它直接决定 Broker 能否画出正确的依赖图** —— 所以命名约定必须一开始就定好（呼应 3.3、5.1）。

**核心特性 2：版本配对与验证状态（图 9.4，p270）**

- API 版本化（若这是项目的策略）**非常具有挑战性**。
- Pact 中：**consumer 与 provider 各自有一个与契约关联的版本**；**具体的 Pact 契约被验证后，Pact Broker 把 consumer 版本与 provider 版本配对，形成验证状态**。
- 图 9.4 显示：**provider 版本 2.0.1 能成功地与该消费者交互，而 3.0.1 不能**。

**Pact 官方文档最佳实践（p270，`https://mng.bz/r14D`）**：

1. **契约变更时，消费者版本就要更新**（The consumer version updates anytime the Pact contract changes）。
2. **应用版本号应该唯一**（App version numbers should be unique）。

> [!note] Pact 的智能之处（p270）
> 面对**多个消费者契约版本**时：**如果契约文件内容没变，Pact Broker 可以推断（infer）验证状态** —— **验证不需要重复执行**。

**核心特性 3：Matrix（矩阵）**

- **matrix = 每个消费者契约 × provider 版本 的表格**（图 9.5，p271-273）。
- 图中含义：**消费者版本 1.0.0 与 1.02 都已被 provider 版本 1.0.0 成功验证**；但**消费者版本 1.0.1 仍需 provider 验证**。
- 结论：**UI 团队可以部署 1.0.0 和 1.0.2，但 1.0.1 当前不安全、不能部署**。

**验证状态的四种可能（p272-273，必背）**：

| 状态 | 含义 |
|---|---|
| 1 | 契约**已被成功验证** |
| 2 | **最近一次验证不兼容** |
| 3 | 契约**尚未被验证** |
| 4 | **自上次收到验证结果后，又发布了新版本的 pact** |

> [!note] Matrix 与 can-i-deploy 的关系（p273）
> Pact Broker CLI 中的 **`can-i-deploy` 命令使用 matrix** 来确保消费者应用**可以无风险部署**。
> **对 matrix 的查询输出决定了这些变更是否向后兼容**。
> matrix 还展示 **branch、tags、environments** 信息 —— **Branch & Tags 列与 Envs 列**对 CI 流水线中的契约测试很重要（第 10 章详述）。

#### 9.2 Pact Broker options（p273）

**三条路线（原书明确编号）**：

| 选项 | 内容 |
|---|---|
| **Option 1** | **自建契约存储方案，不用 Pact Broker**（如云存储、**Amazon S3**） |
| **Option 2** | **购买托管的 Pact Broker —— SmartBear 的 PactFlow** |
| **Option 3** | **自建开源 Pact Broker** |

**Table 9.1 Pros (+) and cons (–) for each form of Pact Broker（p274）**：

| SaaS (PactFlow) | Own Storage Solution | Open Source |
|---|---|---|
| **–** Higher running costs | **+** Low setup costs | **+** Low setup costs |
| **+** Easy setup and free account | **+** No barrier to getting started | **–** Infrastructure needs to be provisioned and configured |
| **+** Secure authentication | **+** Slots into existing secure infrastructure | **–** Only username and password authentication method |
| **+** Additional features including (OpenAPI specification support) | **–** Lack of out-of-the-box contract testing features | **+** Simple UI and core consumer contract testing features |

> [!note] 表格说明
> 原书表格按列排布、条目数不等（SaaS 列 4 条、Own Storage 列 4 条、Open Source 列 4 条）。上表按原文逐条对应，未做配对改写。

**Option 1 详解（p274）**：

- **自己造契约存储方案** —— **消除了上手契约测试的门槛**。
- 用**既有存储方案**（AWS 的 **Amazon S3**、GitHub 的 **Git 仓库**）→ **减少维护更多基础设施的开销**。
- **但**：把契约存在一个存储位置**并不能带来量身定制的契约测试方案的好处**。
- 本章不再展开；第 3 章已提及，图 9.6 是图 3.9 的复刻 —— **消息契约被发布到 GitHub 仓库，然后从仓库下载下来测试契约**。

**Option 2 详解（p276）**：第三方托管 Pact Broker 提供**稳定性保障**，并**卸下维护基础设施的负担**；**但有成本**，取决于**团队规模与集成数量**。见 9.3 节。

**Option 3 详解（p276）**：开源 Pact Broker 提供**灵活性**，**初始免费**（计入维护与托管成本前）。有多种部署选项；**部署在自己的基础设施内**能提供**安全信心与掌控感**。见 9.4 节。

> [!tip] 原书建议（p276）
> 要做有依据的决策，**最好先看到它实际跑起来**。下一节看 Option 2 —— 它是**启动契约测试 POC 的绝佳起点**。
> **Option 1 也适合**：没有 broker 经验的人，或**没时间为 Option 3 搭建基础设施**的人。

#### 9.3 SaaS Pact Broker (PactFlow)（p276）

- PactFlow 是本书选的 SaaS Pact Broker 供应商 —— **它是创造 Pact 的那个团队做的原始工具**。
- **PactFlow MVP 于 2016 年发布**（`https://pactFlow.io/about/`），作者 **Matt Fellows、Beth Skurrie、Ron Holshausen**。
- 多年来演进：加入 **SSO**、**Pact plugins** 等特性。

> [!note] 从 POC 到落地的差距（p276-277）
> 前几章我们只用 PactFlow 网站的免费版就完成了端到端演示 —— **这正是跑 POC 时该做的**。
> 但**真正投入契约测试之旅没那么简单** —— 使用 Pact Broker **很可能需要其他人参与决策，尤其是掌握预算的人**。

> [!info] 建议复习原书图表：第 277 页 - 图 9.7
> Pact Broker 首页展示**契约配对（contract pairings）**与契约详情概览。
> 核心结论：Broker 首页提供**简化 API/事件交互的关键信息**。

##### 9.3.1 Setting up PactFlow（p277）

1. 访问 **`https://pactFlow.io/try-for-free/`**，注册免费计划（图 9.8，p278-279）。
2. 按指引完成**用户验证**。
3. 账户创建后，首页会看到一个示例契约 —— **契约双方是 `MyConsumer` 与 `MyProvider`**。
4. **账户一旦设好，就可以接收来自消费者的契约了**。

##### 9.3.2 PactFlow API token（p279）

发布契约到 Pact Broker 需要两样东西：

1. **Broker URL**
2. **Broker API token**

| 项目 | 获取方式 |
|---|---|
| **Pact Broker base URL** | 浏览器地址栏可见（如 `https://mariecruz.pactFlow.io/`），或**从 API tokens 页面复制** |
| **Pact Broker API token** | 在 settings 页 **`<URL>/settings/api-tokens`**（图 9.9，p280）；**发布或验证契约时复制 Read/Write Token** |

> [!warning] Token 使用分工（原书明确）
> **带写权限的 token 保留给 CI 流水线使用**；
> **Read Only Token 仅供 provider 在本地测试时使用**。

**与 Pact Broker 通信的机制（p279-280）**：

- 通过 **CLI 工具**（它是对 API 的一层 wrapper）完成。
- **发布端点是一个 PUT 方法**，**以 Pact 契约作为 body**。
- **URL 子目录 = provider 名 + consumer 名 + 契约版本**。示例：

```
https://mariecruz.pactFlow.io
/pacts/provider/MyProvider/consumer/MyConsumer/version/latest
```

- **URL 里的 version 部分可以替换成具体版本号**。

**为什么需要指定版本（图 9.10，p280-281）**：

| 情节 | 说明 |
|---|---|
| 并行开发 | Web 应用与 API provider 的变更**同时进行**；Web 团队与 API 团队的 backlog 优先级不同 → **变更不同步** |
| 结果 | **API provider 在生产中可能领先几个版本** |
| 破坏性变更 | API provider 做了破坏性变更 → **需要新的 major 版本** → **这段时间内两个版本的 API 同时被支持** |
| 消费者侧 | 消费者 Web 应用**仍指向旧 API 版本** → 需要**更新 URL 里的版本**，例如 **`/version/1.0.0`** |
| 实例（图 9.10） | 旧版本 V1.0.0 的 `"year"` 字段被改成了 `"date"`；消费者 Web 应用 UI 上仍只显示 Year → **它们会指向 `/pacts/provider/APIProvider/consumer/WebConsumer/1.0.0`** |

##### 9.3.3 PactFlow user management（p282）

- 一旦 Pact Broker 开始接收契约，**更多团队会想加入** → 需要添加新用户（**免费计划包含无限用户**）。
- 许多使用 PactFlow 的工程师**可能不会经常直接与 Pact Broker 交互** —— 他们是通过 CI 流水线里的 **Pact Broker CLI** 使用 Pact。

> [!note] CI 系统账户（图 9.11，p282）
> **应为 CI 流水线设置一个 system account** 来与 Pact Broker 交互。

**SSO 选项**：PactFlow 提供 **SSO**，包括 **GitHub、Google、Microsoft** —— 可为用户提供**按需访问** Pact Broker 的能力。

**邀请用户**：进入 settings → 左侧菜单选 **Users** → **Invite New Users** → 输入姓名与邮箱（图 9.12，p283）。

**三种角色（p283）**：

| 角色 | 权限 |
|---|---|
| **Viewer** | **大多数用户只需要这个** —— 用于**调试契约问题**或**查看不同契约版本** |
| **CI/CD** | 允许**发布与验证契约**等操作 |
| **Administrator** | 负责**用户管理**与 **API token 轮换**等操作 |

##### 9.3.4 Other PactFlow features（p283）

两个原书特别提及的特性：**Stubs** 与 **Provider verification badges**。

**① Stubs（p284）**

- PactFlow 中**所有契约都会自动分配一个托管的 API stub URL**（图 9.13，p284）。
- **开源版也支持**，方式是**在本地起一个 stub server**。

**使用场景（p284-285）**：

| 场景 | 用法 |
|---|---|
| **前后端并行开发** | 使用 **consumer-driven contract stub**：开发前端时先用 stub，**后端服务一就绪就验证契约**（这同时**也验证了 stub**） |
| **前端单元测试** | 在**通常用 mock 响应的地方**改用 stub |
| **E2E 测试套件** | E2E 测试为隔离前端应用而 mock 外部服务时会创建**静态 mock**；**用契约 stub 替代静态 mock 能带来更多信心**（前端变更可无集成问题地部署） |

**Listing 9.1 Cypress test with intercept（原样保留，p285）**：

```js
describe('Web consumer', () => {
    const endpoint = '/movies'
    before(() => {
        cy.task('getStub', endpoint).then((data) => {     //1
            cy.intercept(
            `http://localhost:4000${endpoint}`,     //2
              (req) => {
                req.reply(data)
            }).as('movies')
        })
    })
    it('List movies', () => {
        cy.visit(endpoint)
        cy.wait('@movies')
        cy.get('[data-cy="name"]').should('have.text', 'My movie')
    })
})
```

| 注解 | 含义 |
|---|---|
| `#1` | `getStub` 函数见 Listing 9.2 |
| `#2` | API 服务运行在**端口 4000** |

- 在测试的 `before` 语句中跑一个 task 获取 **stub 响应数据**；**API 请求被拦截**，**响应用 stub 响应替换**。

**Listing 9.2 Cypress plugin task（原样保留，p285）**：

```js
getStub(endpoint) {
      const result = axios.get(     //1
`${PACTFLOW_BROKER_URL}/pacts/provider/MoviesAPI/consumer/WebConsumer/version/latest/stub/${endpoint}`,                               //2
        {
          headers: {
            Authorization: 'Bearer <PACTFLOW_API_TOKEN>',     //2
            Accept: 'application/json'
          }
        }).then(response => { return response.data })
      return result
    }
```

| 注解 | 含义 |
|---|---|
| `#1` | 用 **Axios** HTTP 客户端 |
| `#2` | PactFlow 设置（broker URL + bearer token） |

- `getStub` task **带上 API token header 向 Pact Broker 发请求**，并**把契约的期望响应数据作为 stub 返回**。

> [!tip] 更优做法（原书 p286 诚实提示）
> 如果开发者与测试人员在**同一个项目内**协作写 E2E 测试，那么**消费者契约会生成在前端项目内**，可以**直接从 Pact 的输出文件夹**当作 Cypress 测试里的 mock 使用。
> **Listing 9.1 与 9.2 的 Cypress 示例并不是使用契约 mock 的最优化方式** —— 但**如果你的 E2E 测试目前用的是静态 mock，这是个不错的方案**。

**② Provider verification badges（p286）**

- 一些用户**只通过 CI 流水线里的 CLI** 与 Pact Broker 交互 → 在 CI 流水线中**可视化测试状态的好办法是状态徽章**。
- **PactFlow 为每份服务间的契约提供状态徽章**（图 9.14，p286）→ **把 provider 验证状态徽章显示在 README 里**，让跑 CI 流水线的人能看到需要的信息。

#### 9.4 Self-hosted Pact Broker（p286）

两种搭建方式：**Docker** 与 **Kubernetes**。

- 也可以**从零搭建**（**nginx + PostgreSQL + Ruby**），指引在 Pact foundation 的 GitHub（`https://mng.bz/V240`）。

##### 9.4.1 Pact Broker with Docker（p287）

- Docker 镜像**只需一条命令**就能提供 Pact Broker 的核心功能。
- 前提：服务器已安装 **Docker**（`https://docs.docker.com/get-docker/`）。

**两个镜像可选（p287）**：

| 镜像 | 说明 |
|---|---|
| `pactfoundation/pact-broker` | — |
| **`dius/pact-broker`** | **本书选用** —— **提供一定弹性：若 broker 崩溃会重启进程** |

- **docker 化的 Pact Broker 依赖 PostgreSQL 数据库** → 用 **Docker Compose** 跑。

**Listing 9.3 Pact Broker docker-compose.yml（原样保留，p288）**：

```yaml
version: "3"
services:
  postgres:
    image: postgres
    healthcheck:
      test: psql postgres --command "select 1" -U postgres
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
      POSTGRES_DB: postgres
  pact-broker:
    image: dius/pact-broker
    depends_on:
      - postgres
    environment:
      PACT_BROKER_DATABASE_USERNAME: postgres
      PACT_BROKER_DATABASE_PASSWORD: ${DB_PASSWORD}     #1
      PACT_BROKER_DATABASE_HOST: postgres
      PACT_BROKER_DATABASE_NAME: postgres
      PACT_BROKER_BASIC_AUTH_USERNAME: prescott
      PACT_BROKER_BASIC_AUTH_PASSWORD: ${BROKER_PASSWORD}     #2
      PACT_BROKER_BASIC_AUTH_READ_ONLY_USERNAME: cruz
      PACT_BROKER_BASIC_AUTH_READ_ONLY_PASSWORD:
      ${BROKER_READ_PASSWORD}             #2                   
      PACT_BROKER_LOG_LEVEL: INFO
      PACT_BROKER_DATABASE_CONNECT_MAX_RETRIES: "10"
    ports:
      - "92:80"
```

| 注解 | 含义 |
|---|---|
| `#1` | **数据库的环境变量需要被设置** |
| `#2` | **Pact Broker 凭据的环境变量需要被设置** |

**关键配置一览**：

| 环境变量 | 值 |
|---|---|
| `PACT_BROKER_DATABASE_USERNAME` | `postgres` |
| `PACT_BROKER_DATABASE_PASSWORD` | `${DB_PASSWORD}` |
| `PACT_BROKER_DATABASE_HOST` | `postgres` |
| `PACT_BROKER_DATABASE_NAME` | `postgres` |
| `PACT_BROKER_BASIC_AUTH_USERNAME` | `prescott` |
| `PACT_BROKER_BASIC_AUTH_PASSWORD` | `${BROKER_PASSWORD}` |
| `PACT_BROKER_BASIC_AUTH_READ_ONLY_USERNAME` | `cruz` |
| `PACT_BROKER_BASIC_AUTH_READ_ONLY_PASSWORD` | `${BROKER_READ_PASSWORD}` |
| `PACT_BROKER_LOG_LEVEL` | `INFO` |
| `PACT_BROKER_DATABASE_CONNECT_MAX_RETRIES` | `"10"` |
| `ports` | **`"92:80"`** |

**Listing 9.4 Docker compose command（原样保留，p288）**：

```bash
docker compose up -d
```

**启动顺序与健康检查（p288）**：

1. 从 Docker Hub 拉取镜像。
2. 启动 **PostgreSQL 服务**。
3. **该服务的 health check 成功后**，**Pact Broker 服务才启动**。
4. 两者都启动成功后，**Pact Broker 在 localhost 的端口 92 可用（`http://localhost:92`）**。

> [!info] 建议复习原书图表：第 289 页 - 图 9.15
> Docker 版 Pact Broker 运行在 localhost，准备接收新契约。
> 核心结论：**Docker 版只提供 Pact Broker 的核心功能** —— 与 PactFlow 版相比，**UI 更基础**，**设置与附加特性都很少**；本例还加了**用户名/密码认证**。

**用 Pact CLI 发布契约（Listing 9.5，原样保留，p290）**：

```bash
docker run --rm \
--network=host \     #1
 -w ${PWD} \
 -v ${PWD}:${PWD} \
 -e PACT_BROKER_BASE_URL=http://localhost:92 \
  pactfoundation/pact-cli:latest \
  publish \
  ${PWD}/pacts \
  --consumer-app-version 0.0.0
```

`#1` = **访问 localhost 的网络**。

| 参数 | 说明 |
|---|---|
| `--network=host` | 让容器能访问 **localhost** |
| `-w ${PWD}` + `-v ${PWD}:${PWD}` | 把本地文件夹挂载进 Docker 容器 |
| `-e PACT_BROKER_BASE_URL=http://localhost:92` | 设置 Pact Broker base URL |
| `pactfoundation/pact-cli:latest` | Pact CLI 镜像 |
| `publish ${PWD}/pacts --consumer-app-version 0.0.0` | 发布契约并指定消费者应用版本 |

> [!info] 建议复习原书图表：第 290 页 - 图 9.16
> 终端输出已发布 pacts 的 URL。
> 核心结论：**这次发布是无认证的**（"without any authentication"），因为 CLI 命令里没带 basic auth 凭据 —— 而 broker 本身配了 basic auth，实操时需补上凭据。

##### 9.4.2 Kubernetes Pact Broker（p290）

- 想要**更健壮**的方案，可用 **Kubernetes** 部署容器。
- **自愈（self-healing）特性**在维护上有帮助、能省时间 → **省下的时间可以拿来写更多契约测试**。

**先决条件**：

1. **Kubernetes**
2. **Helm**

**步骤（p290-291）**：

**Listing 9.6 The helm repo add command（原样保留）**：

```bash
 helm repo add kube https://almorgv.github.io/helm-charts/charts
```

- `repo add` 后**第一个参数是给 charts 起的名字**，**第二个是 charts 存放的 URL**。
- 使用 **ArtifactHUB**（`https://mng.bz/ZVMO`）上的现有 Helm chart 来简化 Kubernetes 设置与配置。

**Listing 9.7 The helm install command（原样保留）**：

```bash
helm install pact-broker kube/pact-broker
```

- `install` 后**第一个参数是 Kubernetes 集群的名字**，**第二个是 Pact Broker Helm charts 的位置**。

> [!info] 建议复习原书图表：第 291-292 页 - 图 9.17 / 图 9.18
> 图 9.17 = `helm install` 的终端输出，**显示要运行的 Kubernetes 命令**；图 9.18 = Kubernetes 输出，**显示 Pact Broker URL**。
> 核心结论：**把 helm install 输出里的两条 export 与 kubectl 命令复制粘贴到终端执行**，之后访问 **`http://localhost:8080/`** 即可看到 Pact Broker 首页（同图 9.15）。

#### 9.5 SaaS vs. self-hosted Pact Broker（p292）

**关键考量维度：security（安全）、maintenance（维护）、exclusive features（独占特性）。**

| 维度 | PactFlow（SaaS） | 开源自建 |
|---|---|---|
| **认证** | 用 **API bearer token** 认证；**token 可轻松轮换（rotated）与撤销（revoked）** | **仅支持用户名与密码**作为凭据（见 Listing 9.3）；凭据在**启动 Pact Broker 时设置** |
| **维护** | **付费托管版带来"依赖保持最新"的安心**；**由 PactFlow 团队提供支持** | 用 Kubernetes 部署**有助于稳定**，但**仍需维护**；**需要安全补丁与依赖更新**。**支持由开源社区提供** |
| **独占特性** | UI 增强、**附加契约类型**、**第三方集成** | 核心功能为主 |

**PactFlow 建在核心能力之上的特性（p293-295）**：

1. **UI enhancements** —— 包括 **`can-i-deploy` 功能**（图 9.19，p294），提供**手动检查应用契约依赖验证状态的便捷方式**。
2. **Additional contract types** —— **OpenAPI specification 支持**。**已有 OpenAPI 规范的团队因此可以复用既有工具与框架**（详见第 11 章的 **bi-directional contract testing**，这**是另一个仅 PactFlow 支持的特性**）。
3. **Third-party integrations**

#### 本章小结（Summary，p295）

- **Pact Broker 的目的是共享契约、监控契约变更、帮助协调发布、并集成进 CI/CD 流水线。**
- Pact Broker 核心特性（如 **matrix** 与 **network diagram**）帮助以简单方式**可视化契约变更**。
- **PactFlow 在 Pact Broker 之上提供附加特性**，如 **API tokens 与用户管理**，以提升安全性。
- **PactFlow 的契约 stub 特性**意味着它**可以被用在 E2E 测试框架中**以提升有效性。
- 契约通过 **Pact Broker CLI** 发布到 broker，提供与 CI/CD 方案集成的便捷方式。
- **Pact Broker 可以被 docker 化并用 Kubernetes 部署**，提供自建 broker 的简便途径。
- **SaaS 提供稳定性与能无缝集成开发者工具的特性；而自建 Pact Broker 提供灵活性与核心功能的低成本。**

### 第 10 章 Setting up contract testing in a CI/CD pipeline（p296）

> [!abstract] 本章主线
> 把契约测试接进 **GitHub Actions**：基础流水线 → 5 个高级特性（**版本化 / 分支 / 环境 / 记录部署与发布 / can-i-deploy**）→ **Webhooks** 跨仓库自动触发 provider 验证。
> 本章是全书**落地价值最高**的一章 —— 前 9 章都是本地手工跑，本章才让整条链路自动化。

> [!note] 为什么要上 CI（p296）
> 前几章的例子都在**本地机器**上跑，**契约版本号是手工改的**。
> 要获得契约测试的完整收益，**消费者与 provider 测试必须集成进 CI/CD 流水线**，并在不同团队推送变更时**自动触发**（尤其是涉及契约本身的变更），从而形成**持续反馈循环**。
> 其他 CI/CD 平台（**CircleCI、Jenkins、GitLab**）的**工作流应类似**。

#### 10.1 Basic CI/CD setup for the consumer and provider（p297）

- **GitHub Actions** 是可用于自动化构建、测试、部署流水线的 CI/CD 平台；熟悉其他平台的人上手 GitHub Actions **相当容易且快** —— **你只需要一个 GitHub 仓库**。文档：`https://docs.github.com/en/actions`。
- 示例项目把 consumer 与 provider 代码放在同一个仓库（为简化），所以**只演示一个 workflow**；**现实中至少会有两个 workflow**（consumer 项目一个、provider 项目一个）。**基础工作流无论如何都类似**（图 10.1，p297）。

> [!info] 建议复习原书图表：第 297 页 - 图 10.1
> 通过 GitHub Actions 的契约测试工作流简图：**跑 web 消费者测试 → 发布契约 → 跑 provider 验证测试**。
> 核心结论：**三个动作串在同一条流水线里，这就是最小可行契约测试 CI**。

**触发条件与 job 步骤（p298）**：

| 项 | 说明 |
|---|---|
| 触发时机 | **任何人向任意分支 push 变更，或向 main 分支合并 pull request** 时触发（可按项目需要定制） |
| job | 基础工作流只定义**一个 job**（`contract-test`），可与其他 job 串行或并行 |

`contract-test` job 的 6 步：

1. **Checkout** GitHub 项目，让 workflow 能访问它
2. **Setup the Node action**，以便缓存依赖
3. **安装** `package.json` 里的项目依赖
4. **跑 web 消费者测试**
5. **把契约发布到 PactFlow**
6. **跑 provider 测试**

> 第 3-6 步的 npm 命令前几章已介绍；**第 1、2 步是 GitHub 提供的标准 action**。

##### 10.1.1 Setting up GitHub Actions（p298）

- 做法：在 **`.github/workflows`** 目录创建一个 **YAML 类型的 workflow 文件**。
- 示例项目的 **`basic-ci-setup`** 分支里有 `contract-test-sample.yaml`。

**完整基础 workflow（原样保留，p299）**：

```yaml
name: Run contract tests     #1
on: push     #2
env:                                                      #3
  PACT_BROKER_BASE_URL: 
${{ secrets.PACT_BROKER_BASE_URL }}                      #3
  PACT_BROKER_TOKEN: ${{ secrets.PACT_BROKER_TOKEN }}    #3
jobs:
  contract-test:     #4
    runs-on: ubuntu-latest
    steps:                                       #5
      - uses: actions/checkout@v4                #5
      - uses: actions/setup-node@v4              #5
        with:                                    #5
          node-version: 18                       #5
      - name: Install dependencies               #5
        run: npm i                               #5
      - name: Run web consumer contract tests    #5
        run: npm run test:web:consumer           #5
      - name: Publish contract to PactFlow       #5
        run: npm run publish:pact                #5
      - name: Run provider contract tests        #5
        run: npm run test:provider               #5
```

| 注解 | 含义 |
|---|---|
| `#1` | workflow 的名字 |
| `#2` | 触发 workflow 的事件（`on: push`） |
| `#3` | workflow 需要的环境变量（来自 GitHub Secrets） |
| `#4` | job 的名字 |
| `#5` | 运行 workflow 的一系列步骤 |

> [!warning] 安全要求（p299）
> 集成到 CI/CD 平台时，**确保任何环境变量都以 secret 形式安全存储**。本例需存 **`PACT_BROKER_BASE_URL`** 与 **`PACT_BROKER_TOKEN`**。
> GitHub Actions 的 secrets 文档：`https://mng.bz/RN60`。

> [!info] 建议复习原书图表：第 300 页 - 图 10.2
> 契约测试项目的一次 workflow 运行示例 —— 一个 job 且成功通过。
> 核心结论：**基础流水线跑通即可拿到"契约变更 → 自动验证"的反馈**，但还没有部署门禁。

##### 10.1.2 Example configuration for other CI/CD platforms（p300）

**CircleCI 示例（原样保留，p301）**：

```yaml
version: 2.1
jobs:
  build:
    docker:
      - image: circleci/node:latest     #1
    steps:
      - checkout
      - run:
          name: Setup environment variables                       #2
          command: |                                              #2
            echo "export PACT_BROKER_TOKEN=$PACT_BROKER_TOKEN" 
>> $BASH_ENV                                                #2     
            echo "export PACT_BROKER_BASE_URL=
$PACT_BROKER_BASE_URL" >> $BASH_ENV                         #2   
      - run: 
          name: Install project dependencies     #3
          command: npm install                  #3
      - run:
          name: Run consumer contract tests     #3
          command: npm run test:consumer        #3
      - run:
          name: Publish contract to PactFlow           #4
          command: npm run publish:pact               #4
      - run:
          name: Run provider contract tests           #4
          command: npm run start:and:test:provider    #4
```

| 注解 | 含义 |
|---|---|
| `#1` | 使用最新版 node 的 docker 镜像 |
| `#2` | workflow 需要的环境变量（写入 `$BASH_ENV`） |
| `#3` / `#4` | 运行 workflow 的一系列步骤 |

> [!note] 其他平台
> 最好查阅各自文档；但 **npm 命令应保持不变**，除非你改了命令名。

#### 10.2 Advanced features to improve the CI/CD setup（p301）

- 如第 9 章所述，Pact 有大量特性：
  - **pacticipant**（**参与契约的一方，例如 consumer 和 provider**）**版本**
  - 使用 **branches**
  - **记录 deployments 与 releases**
  - 使用 **can-i-deploy** 工具

> [!note] 术语（p301）
> **pacticipant = 参与契约的一方**，例如一个 consumer 或一个 provider。

##### 10.2.1 Configuring consumer and provider versions（p302）

- 第 4 章我们是**手工更新消费者契约版本**（尤其在契约有变更时）。
- **更自动化的做法**：版本需要配置为**在发布分支或合并到 main 分支时唯一**。一种方式是**使用 GitHub commit ID**，即 **Secure Hash Algorithm (SHA) 或 hash**。
- **用 GitHub SHA 能确保契约变更可以轻松追溯到相关代码变更**。

**动手准备（p302）**：切到新分支 **`setup-advanced-pact-features`**。

**① 在 workflow 里加 `GITHUB_SHA`（原样保留）**：

```yaml
env:
  PACT_BROKER_BASE_URL: ${{ secrets.PACT_BROKER_BASE_URL }}
  PACT_BROKER_TOKEN: ${{ secrets.PACT_BROKER_TOKEN }}
  GITHUB_SHA: ${{ github.sha }}
```

**② 更新 `publish:pact`（原样保留，p303）**：

```json
"scripts": {
     "publish:pact": "pact-broker publish ./pacts 
--consumer-app-version=$GITHUB_SHA --tag=main 
--broker-base-url=$PACT_BROKER_BASE_URL 
--broker-token=$PACT_BROKER_TOKEN"
}
```

> 这确保**契约发布时，版本会指向引入该变更的 commit ID**。

**③ 更新 provider 版本（原样保留，p303）**

在 `provider/provider-contract-spec.js` 的 provider options 中：

```js
const options = {
  …
  pactBrokerUrl: process.env.PACT_BROKER_BASE_URL,
  pactBrokerToken: process.env.PACT_BROKER_TOKEN,
  providerVersion: process.env.GITHUB_SHA,
  …
}
```

> [!info] 建议复习原书图表：第 303 / 304 页 - 图 10.3 / 图 10.4
> 图 10.3：matrix 表中**消费者版本变成了唯一标识**（GitHub SHA），可链接到具体 GitHub commit。
> 图 10.4：**provider 版本也变成 GitHub SHA**。
> 核心结论：**Pact 会自动验证所有兼容的相关版本**；消费者团队看 matrix 就能自信地说 **commits `8be466d` 与 `3f05f3b` 可以部署到生产**，因为这些版本已被成功验证。

##### 10.2.2 Configuring branches（p305）

**要解决的问题（原书真实痛点）**：

| 情节 | 说明 |
|---|---|
| 消费者在开发一个**涉及修改契约的特性** | 早期特性，仍需迭代几轮 |
| 但因为变更被 commit 进流水线 | **契约测试 workflow 已启动** → **消费者流水线如预期般失败**（工作尚在进行中） |
| 同时 provider 侧 | 某开发者也在做一些**小代码改动**，且确信**不会破坏契约**（因为不是破坏性变更） |
| 结果 | 该开发者**惊讶地发现自己的 PR 也失败了** —— 因为 **provider 验证验证了错误的契约** |

**解决方案：Pact 引入 branches**，确保 **provider 验证正确的契约**。

- **Branches 代表你典型的 Git 分支**，通常**包含不同版本**（代表分支上的众多 commit）。
- **Pact 中创建分支的两种情形**：
  1. **当消费者发布契约时**
  2. **当 provider 验证契约时**

**① workflow 里加 `GITHUB_BRANCH`（原样保留，p305-306）**：

```yaml
env:
  PACT_BROKER_BASE_URL: ${{ secrets.PACT_BROKER_BASE_URL }}
  PACT_BROKER_TOKEN: ${{ secrets.PACT_BROKER_TOKEN }}
  GITHUB_SHA: ${{ github.sha }}
  GITHUB_BRANCH: ${{ github.ref_name }}
```

**② 消费者侧：`publish:pact` 用 `--branch` 替换 `--tag`（原样保留，p306）**：

```json
"scripts": {
     "publish:pact": "pact-broker publish ./pacts 
--consumer-app-version=$GITHUB_SHA 
--branch=$GITHUB_BRANCH 
--broker-base-url=$PACT_BROKER_BASE_URL 
--broker-token=$PACT_BROKER_TOKEN"
}
```

> [!info] 建议复习原书图表：第 307 页 - 图 10.5
> 两份来自 WebConsumer 的契约都被成功验证：**一份来自 PR 分支，一份来自 main 分支**（分支名为 `setup-advanced-pact-features`）。
> 核心结论：**branches 让 provider 能验证正确的契约**。
> 本地测试方法：把 `--branch=$GITHUB_BRANCH` 替换成 `--branch=setup-advanced-pact-features`，然后跑 `npm run publish:pact`。

**③ provider 侧配置（p307-308）**

- **移除 `consumerVersionTags`**，**新增两个选项**：**`providerVersionBranch`** 与 **`consumerVersionSelectors`**。

| 选项 | 作用 |
|---|---|
| `providerVersionBranch` | 用 `GITHUB_BRANCH` 环境变量表示**它所属的分支** |
| **`consumerVersionSelectors`** | **Pact 引入的一种机制**，表示 **provider 应该验证哪些契约**，含不同属性 |

**本例要达成的目标**：确保 **provider 在合并自己的变更之前验证消费者 main 分支的契约**，以尽早发现契约问题 → 需要设 **`mainBranch: true`**。
**因为用了 `consumerVersionSelectors`，就不再需要 `consumerVersionTags`。**

> [!tip] 同名分支的最佳实践（p308）
> 如果 **consumer 与 provider 团队在做同一个特性**，推荐做法是 **provider 的分支名与消费者用的分支名一致**（消费者建了 `test-pact-features`，provider 侧也应建同名分支）。
> 要启用**同名分支规则**，需设 **`matchingBranch: true`**。

**完整配置（原样保留，p308）**：

```js
const options = {
  …
  providerVersion: process.env.GITHUB_SHA,
  providerVersionBranch: process.env.GITHUB_BRANCH,
  consumerVersionSelectors: [
    { mainBranch: true },
    { matchingBranch: true },
  ]
  …
}
```

- 其他 `consumerVersionSelectors` 属性见 `https://mng.bz/2gdd`。

> [!info] 建议复习原书图表：第 311 页 - 图 10.6
> 两份来自 WebConsumer 的契约被 MoviesAPI provider 成功验证：**一份来自同名分支 `test-pact-features`，另一份来自 main 分支**。
> 核心结论：provider 侧也配了分支后，**一次验证会同时覆盖"同名特性分支"与"main 分支"两条契约线**。
> 本地测试：把 `providerVersionBranch: process.env.GITHUB_BRANCH` 替换成 `providerVersionBranch: setup-advanced-pact-features`，再跑 `npm run test:provider`。

> [!info] 建议复习原书图表：第 311 页 - 图 10.7
> 配好 versions 与 branches 后的 CI/CD 全貌。
> 核心结论：**消费者与 provider 都基于 GitHub commit 记录版本、并记录了 commit 所在的 GitHub 分支**，这让 provider 能验证正确的契约。

##### 10.2.3 Creating environments（p311）

- 除了记录版本与分支，**记录"某个版本与分支被部署或发布到哪个环境"也是好做法** → **这让 Pact 能检查某个特定版本是否可以安全部署**。
- 例：若你的构建流水线包含**部署到三个不同环境**（如 **test、staging、production**），那么**这三个环境也应该在 Pact 中创建**。

> [!note] 默认环境（p312）
> **Pact 已预置（prerecords）默认环境 `test` 与 `production`**。

**创建新环境有两种方式**：

1. **使用 `pact-broker` 命令**（安装 Pact 后自带）
2. **使用 PactFlow 的 UI**

**CLI 方式（原样保留，p312）**：

```bash
pact-broker create-environment --name staging --display-name staging
```

输出：

```
Created staging environment in PactFlow 
with UUID 88d7bce9-e5b0-49b8-827f-1d16a5621f4b
```

> [!info] 建议复习原书图表：第 313 / 314 页 - 图 10.8 / 图 10.9
> 图 10.8 = PactFlow 的 **Settings → Environments** 标签页，环境列表已包含新建的 `staging`；也可在此编辑或删除环境。
> 图 10.9 = **Create Environment** 弹窗，可填 **Name、Display Name、以及是否为生产环境**。
> 核心结论：**Pact 里的环境要镜像你真实的部署结构**，否则 `can-i-deploy` 无从判断。

##### 10.2.4 Recording deployments and/or releases（p315）

- 当变更被部署到生产或任何其他环境时，**在 Pact 中记录"哪个版本在哪个环境"是很好的做法**，以表明发生了一次部署或发布。

> [!warning] 核心考点：deployment vs release 的语义差异（p315，必背）
>
> | | **Deployed（已部署）** | **Released（已发布）** |
> |---|---|---|
> | 对旧版本的影响 | **之前的版本会被标记为 not deployed** | **之前的版本不受影响，仍被标记为 released** |
> | 同时存在的数量 | **只会有一个版本被记录为 deployed** | 多个版本可同时是 released |
> | 适用场景 | **API 与 Web 应用**（只有一份代码版本能被使用） | **移动 App**（用户可能使用不同版本） |

**RECORDING A DEPLOYMENT**

`package.json` 新增两个脚本（**原样保留，p315**）：

```json
"scripts": {
   …
   "record:web:consumer:deployment": 
"pact-broker record-deployment 
--pacticipant WebConsumer --version $GITHUB_SHA 
--environment production",
   "record:provider:deployment": 
"pact-broker record-deployment --pacticipant MoviesAPI 
--version $GITHUB_SHA --environment production"
   …
}
```

| 脚本 | 作用 |
|---|---|
| `record:web:consumer:deployment` | 把 **WebConsumer 的当前版本**记录为**部署到生产**的版本 |
| `record:provider:deployment` | 记录 **provider 版本**被部署到生产 |

**在 workflow 中加步骤（原样保留，p316）**：

```yaml
jobs:
  contract-test:
    runs-on: ubuntu-latest
    steps:
      ...
      - name: Run provider contract tests
        run: npm run test:provider
      - name: Record web consumer deployment
        if: github.ref == 'refs/heads/main'
        run: npm run record:web:consumer:deployment
      - name: Record provider deployment
        if: github.ref == 'refs/heads/main'
        run: npm run record:provider:deployment
```

| 要点 | 说明 |
|---|---|
| `if: github.ref == 'refs/heads/main'` | **条件语句** —— 只有 **main 分支**才记录部署 |
| 测试注意 | **新步骤会因该条件被跳过**；要验证它是否工作，**需把 PR 合并到 main 分支** |

> [!info] 建议复习原书图表：第 317 页 - 图 10.10
> WebConsumer 与 MoviesAPI 的集成概览中，**部署已被记录到 production 环境**。
> 核心结论：这**表明这两个版本在生产中可用**。
> 本地测试：把 `$GITHUB_SHA` 换成你的版本值，再跑 `npm run record:web:consumer: deployment` 与 `npm run record:web:provider:deployment`。（注：原文此处第二个命令写作 `record:web:provider:deployment`，与前文的 `record:provider:deployment` 名称不一致，按你 `package.json` 实际定义为准。）

**RECORDING A RELEASE（原样保留，p317-318）**

```bash
pact-broker record-release 
--pacticipant MoviesAndroidApp 
--version $GITHUB_SHA 
--environment production
```

- 用 **`record-release`** 选项（而非 `record-deployment`）。
- 示例是给**第 5 章引入的移动消费者**记录发布。

> [!info] 建议复习原书图表：第 318 页 - 图 10.11
> MoviesAndroidApp 与 MoviesAPI 的集成中，**消费者 release 被记录到 production 环境**，显示在名为 **Release Environment** 的不同字段下。
> 核心结论：**release 与 deployment 在 UI 上是两个不同字段**，对应上面两种语义。

**Provider 侧再加一个 selector（原样保留，p320）**

记录完"某版本被部署到某环境"后，另一项推荐设置是：**让 provider 配置去验证当前已部署在某环境中的契约**，确保 provider 的变更**对照已部署的消费者版本**被验证。

```js
const options = {
  …
  consumerVersionSelectors: [
    { mainBranch: true },
    { matchingBranch: true },
    { deployedOrReleased: true }
  ],
  …
};
```

- 加上 **`deployedOrReleased: true`** 后，provider 验证会覆盖三类契约：**main 分支的**、**同名分支的**、**已部署或已发布到某环境的**。

> [!info] 建议复习原书图表：第 319 页 - 图 10.12
> 配好 deployments/releases 后的 CI/CD 全貌。
> 核心结论：**Pact 现在知道"哪个版本在哪个环境"，这是 can-i-deploy 能工作的前提**。

##### 10.2.5 Using the can-i-deploy tool（p320）

**定义**：`can-i-deploy` 是 Pact 引入的特性，让你**查询 matrix 表**，验证**准备部署到某环境的某些版本**，是否**与已部署在同一环境中的版本有成功的验证结果**。

**两种价值**：

1. 团队想要**额外的安全网**，以确信能自信地把变更部署到生产。
2. 也能帮助团队走向 **CD（持续部署）模式** —— **当所有 job 都通过时，代码自动部署到生产**。

**为什么需要它（原书场景，p320-321）**：

- 有些组织中，团队把不同变更部署到 main 分支，但**并不频繁部署到生产**。
- 于是会出现：**部署到生产的代码 与 部署到 main 分支的最新代码不同** → 你仍需验证**你当前的代码是否与部署到生产的变更兼容**。

**工作原理**：`can-i-deploy` **检查 matrix 表中的各条记录**，判断**你即将部署的 consumer 或 provider 版本是否与已部署到某环境的其他版本兼容**（见 Table 10.1）。

**Table 10.1 How can-i-deploy works（p320-321）**：

| Consumer Version | Provider Version | Verification Status |
|---|---|---|
| 12 | 40 | Failed |
| 13 | 41 | Failed |
| **13** | **42 (production)** | **Passed** |
| 14 | 42 (production) | Failed |

> [!note] 读表结论（p321）
> 如果 **provider 版本 42 已部署到生产**，那么我们知道 **消费者版本 13 也可以部署**，但**版本 14 不行** —— 因为它**与生产中正在使用的版本不兼容**。

**① package.json 新增两个脚本（原样保留，p321）**：

```json
"scripts": {
   ...
   "can:i:deploy:consumer": "pact-broker 
can-i-deploy --pacticipant WebConsumer 
--version=$GITHUB_SHA --to-environment production",
   "can:i:deploy:provider": "pact-broker 
can-i-deploy --pacticipant MoviesAPI 
--version=$GITHUB_SHA --to-environment production"
   ...
}
```

| 脚本 | 作用 |
|---|---|
| `can:i:deploy:consumer` | 验证 **WebConsumer 的当前版本**是否可以安全部署到生产 |
| `can:i:deploy:provider` | 验证 **provider 版本**是否可以部署到生产 |

**② workflow 中加步骤（原样保留，p322）**：

```yaml
jobs:
  contract-test:
    runs-on: ubuntu-latest
    steps:
     …
      - name: Run provider contract tests
        run: npm run test:provider
      - name: Can I deploy provider?
        run: npm run can:i:deploy:provider
      - name: Record provider deployment
        run: npm run record:provider:deployment
      - name: Can I deploy web consumer?
        run: npm run can:i:deploy:consumer
      - name: Record web consumer deployment
        run: npm run record:web:consumer:deployment
```

> [!warning] 顺序很重要（原书 p322）
> **现实项目中，这些步骤必须加在"合并变更到 main 分支"或"部署到任何环境"之前。**
> 如果你有 **test 与 production 两个环境**，**推荐为每个环境各准备两个 can-i-deploy 脚本**，以防各环境部署的版本不同。

**本地测试与两种失败（p323）**：

| 情况 | Pact 的反应 |
|---|---|
| **你提供的版本不存在** | Pact 会抱怨 **没有已发布的契约或验证** |
| **你提供的版本未通过 can-i-deploy 检查** | Pact 会抱怨**该版本提供的验证未成功**，**该步骤会失败** |

> [!info] 建议复习原书图表：第 323 页 - 图 10.13 / 第 325 页 - 图 10.14
> 图 10.13 = 运行 `can:i:deploy:consumer` 的输出；图 10.14 = 配好 versions / branches / can-i-deploy 后的 CI/CD 全貌。
> 核心结论：**can-i-deploy 就是把"人工看 matrix"变成"流水线自动判定"的那一步**。

#### 10.3 Chapter exercises（p326）

把第 7 章的 GraphQL 契约测试接进 GitHub workflow（8 个练习，答案见**附录 C.4**）：

| 练习 | 任务 |
|---|---|
| **10.1** | 把 **GraphQL 消费者与 provider 测试**作为**独立步骤**加到 `contract-test-sample.yml` |
| **10.2** | 更新 `graphql/provider/graphql-server-contract.spec.js`，**provider 版本使用 `GITHUB_SHA`** 实现自动化版本化 |
| **10.3** | 更新同一文件：**`providerVersionBranch` 使用 `GITHUB_BRANCH`** 实现自动化分支，并设 **`consumerVersionSelectors` 的 `mainBranch` 与 `matchingBranch` 为 true** |
| **10.4** | 在 `package.json` 新建**两个脚本**，记录 GraphQL 消费者与 provider 的 **production 部署** |
| **10.5** | 把这两个 record deployment 脚本**作为独立步骤**加到 `contract-test-sample.yml` |
| **10.6** | 更新同一文件，`consumerVersionSelectors` 加上 **`deployedOrReleased: true`** |
| **10.7** | 新建**两个脚本**用 **can-i-deploy** 询问 Pact：后续的 GraphQL 消费者与 provider 版本是否可安全部署到生产 |
| **10.8** | 把这两个 can-i-deploy 脚本**作为独立步骤**加到 `contract-test-sample.yml` |

- 卡住时参考 `https://github.com/mdcruz/pact-js-example` 的 main 分支或附录 C。

#### 10.4 Webhooks（p327）

**要解决的问题（p327）**：

- 到目前为止，我们一直在**同一个 GitHub 项目**里同时包含 consumer 与 provider 的 workflow，所以**契约的任何变更都会触发 provider 验证**（因为在同一个 workflow 里跑）。
- **但现实项目中消费者代码与 provider 代码不在一处。**

| 问题链条 | 说明 |
|---|---|
| consumer 与 provider 在**不同的 GitHub 项目与不同 workflow** | 消费者改了契约时，**相关的 provider 验证 job 不会自动触发** |
| 后果 | **消费者 workflow 会在 can-i-deploy job 上失败** —— 因为 **Pact 无法预先验证这份已变更的契约** |
| **临时办法（不理想）** | 让 provider 团队的成员**手工触发** provider 验证 job；通过后**再重跑**消费者流水线上的 can-i-deploy job |

**期望**：**provider 验证 job 在消费者改了契约时自动触发**；**不需要重跑整个 provider 流水线**，只想**跑 provider 验证 job 并把结果发布到 Pact Broker**。

**官方定义（p327，必背，`https://docs.pact.io/pact_broker/webhooks`）**：

> *Webhooks allow you to trigger an HTTP request when a pact is changed, a pact is published, or a verification is published. The most common use case for webhooks is to **trigger a provider build every time a pact changes**, and to **trigger a consumer build every time a verification is published**.*

- 本章只关注一个事件类型：**“contract requiring verification published”**（发布了需要验证的新契约）。
- 其他事件类型：`https://docs.pact.io/pact_broker/webhooks#events`

**演示用的两个仓库（p328-329）**：

| 仓库 | 内容 |
|---|---|
| **`https://github.com/mdcruz/consumer-example`** | **只含 web 消费者代码** |
| `https://github.com/mdcruz/pact-js-example` | provider 代码仍在原项目 |

> [!info] 建议复习原书图表：第 328 页 - 图 10.15
> 消费者与 provider 流水线在**不同的 GitHub 项目**中；**消费者发布了变更的契约 → 应触发 provider 流水线里的 provider 验证 job**。
> 核心结论：**webhook 是"跨仓库流水线联动"的桥梁**，没有它，跨团队的契约测试就只能靠人工喊话。

##### 10.4.1 Creating the Pact webhook（p329）

创建 webhook 的三步：

1. **创建一个 GitHub personal access token**，授予 **`public_repo`** 访问权限
2. **把 GitHub token 添加到 PactFlow**
3. **创建 Pact webhook**

> 原书不展开如何创建 GitHub personal access token，详见 `https://mng.bz/1adV`。

**ADD THE GITHUB TOKEN TO PACTFLOW（p329-330）**

- PactFlow → **Settings** → **Secrets** 标签 → 点 **Create Secret**。
- 填一个名字，例如 **`githubToken`**，然后**粘贴你从 GitHub 创建的 personal access token**。

> [!info] 建议复习原书图表：第 330 页 - 图 10.16
> PactFlow 创建一个 secret 来存储 GitHub token。
> 核心结论：**token 存成 PactFlow secret，之后在 webhook header 里用 `${user.githubToken}` 引用**，避免明文写进配置。

**CREATE THE PACT WEBHOOK VIA THE PACTFLOW UI（p331）**

路径：**Settings → Webhooks → Add Webhook**。需填写的字段：

| 字段 | 值 |
|---|---|
| **Description** | webhook 描述，例如 **`Webhook for MoviesAPI provider`** |
| **Consumer** 下拉 | **触发** webhook 的消费者 —— 设为 **`WebConsumer`** |
| **Provider** 下拉 | **被 webhook 触发**的 provider —— 设为 **`MoviesAPI`** |
| **Events** | 勾选 **`Contract Published That Requires Verification`** |
| **URL** | **`https://api.github.com/repos/<YOUR_GITHUB_ACCOUNT>/<REPO>/dispatches`**，例如 `https://api.github.com/repos/mdcruz/pact-js-example/dispatches`（**若你克隆了项目，务必换成自己的 GitHub 账号**） |
| **Headers** | 见下 |
| **Body** | 见下 |

**Headers（原样保留，p331）**：

```
     Content-Type: application/json
     Accept: application/vnd.github.everest-preview+json
     Authorization: Bearer ${user.githubToken}     #1
```

`#1` = 我们作为 secret 添加到 PactFlow 的 GitHub token。

**Body（原样保留，p332）**：

```json
     {
       "event_type": 
"contract_requiring_verification_published",     #1
       "client_payload": {
         "pact_url": "${pactbroker.pactUrl}",     #2
         "sha": "${pactbroker.providerVersionNumber}",     #3
         "branch": "${pactbroker.providerVersionBranch}"     #4
       }
     }
```

| 注解 | 含义 |
|---|---|
| `#1` | 事件名 |
| `#2` | 一个 **HTTP 形式的 URL，包含新发布的契约** |
| `#3` | **provider 版本号** |
| `#4` | **与该 provider 版本号关联的分支** |

> [!info] 建议复习原书图表：第 332 / 333 页 - 图 10.17 / 图 10.18
> 图 10.17 = PactFlow 的 Edit webhook 界面（填好所有字段）；图 10.18 = 点 **Test** 按钮后的日志，显示 **webhook 请求成功**。
> 核心结论：**PactFlow 提供 Test 按钮，可先验证 webhook 配置是否正确，再去跑真实流水线**。

**CREATE THE PACT WEBHOOK VIA THE PACT-BROKER COMMAND（原样保留，p333）**：

```bash
pact-broker create-webhook \ 
https://api.github.com
[CA] /repos/mdcruz/pact-js-example/dispatches \     #1
    --request=POST \
    --header 'Content-Type: application/json' \ 
'Accept: application/vnd.github.everest-preview+json' \
'Authorization: Bearer ${user.githubToken}' \     #2
      --data '{ "event_type": \ "contract_requiring_verification_published", \ 
"client_payload": { "pact_url": "${pactbroker.pactUrl}", \ 
"sha": "${pactbroker.providerVersionNumber}", \ 
"branch": "${pactbroker.providerVersionBranch}" } }'  \     #3
    --broker-base-url=$PACT_BROKER_BASE_URL \     #4
    --broker-token=$PACT_BROKER_TOKEN \     #5
    --consumer=WebConsumer \     #6
    --provider=MoviesAPI \     #7
    --description 'Webhook for MoviesAPI provider' \     #8
    --contract-requiring-verification-published     #9
```

| 注解 | 含义 |
|---|---|
| `#1` | 包含新发布契约的 URL |
| `#2` | 作为 POST 请求一部分添加的 headers |
| `#3` | 作为 POST 请求一部分添加的请求体 |
| `#4` | Pact Broker 的 URL |
| `#5` | Pact Broker 的 token |
| `#6` | **将触发 webhook 的消费者** |
| `#7` | **将被 webhook 触发的 provider** |
| `#8` | webhook 描述 |
| `#9` | 事件名 |

> [!warning] 原文排版异常（显式标注）
> 上面命令的第 2 行出现 **`/repos`** 前有一个 `[CA]` 标记，且 URL 被断成两行（`https://api.github.com` 与 `/repos/...`）。
> `[CA]` 应为原书排版/转换残留（疑为换行续接符），**实际应为拼接后的完整 URL `https://api.github.com/repos/mdcruz/pact-js-example/dispatches`**。按此理解，不替原文圆过去。

##### 10.4.2 Creating a different GitHub workflow for provider verification（p334）

示例项目 main 分支的 `.github/workflows/webhook-sample.yaml`（**原样保留**）：

```yaml
name: contract_requiring_verification_published     #1
on:                                                   #2
  repository_dispatch:                                #2
    types:                                            #2
      - contract_requiring_verification_published     #2
env:                                                         #3
  PACT_BROKER_TOKEN: ${{ secrets.PACT_BROKER_TOKEN }}       #3
  PACT_PAYLOAD_URL: 
${{ github.event.client_payload.pact_url }}                 #3
  GITHUB_SHA: ${{ github.event.client_payload.sha }}        #3
  GITHUB_BRANCH: ${{ github.event.client_payload.branch }}  #3
jobs:
  contract-verification-via-webhook:     #4
    runs-on: ubuntu-latest
    steps:                                  #5
      - name: checkout specific SHA if        #5
webhook providers pact URL                    #5
        uses: actions/checkout@v4             #5
        if: ${{env.PACT_PAYLOAD_URL}}         #5
        with:                                 #5
          ref: ${{env.GITHUB_SHA}}            #5
      - uses: actions/setup-node@v4           #5
        with:                                 #5
          node-version: 18                    #5
      - name: Install dependencies            #5
        run: npm i                            #5
      - name: Run provider contract tests     #5
        run: npm run test:provider            #5
```

| 注解 | 含义 |
|---|---|
| `#1` | workflow 的名字 |
| `#2` | 触发 workflow 的事件 |
| `#3` | workflow 需要的环境变量 |
| `#4` | job 的名字 |
| `#5` | 运行 workflow 的一系列步骤 |

| 要点 | 说明 |
|---|---|
| **`repository_dispatch`** | GitHub 中的 repository_dispatch **本质上是一个发到你 GitHub 项目的 HTTP 请求**，指示 GitHub 启动任何 action 或 webhook。本例中，**event type 为 `contract_requiring_verification_published` 的 repository_dispatch 会触发该 workflow** |
| **环境变量的变化** | **`PACT_BROKER_BASE_URL` 不见了，被 `PACT_PAYLOAD_URL` 取代** —— 因为我们要验证的是**触发该事件的那份新发布的消费者契约** |
| 三个来自 payload 的变量 | `PACT_PAYLOAD_URL` ← `client_payload.pact_url`；`GITHUB_SHA` ← `client_payload.sha`；`GITHUB_BRANCH` ← `client_payload.branch` |

`contract-verification-via-webhook` 的 4 步：

1. **若 Pact URL 来自 webhook，则 checkout 特定的 GitHub SHA**
2. Setup Node action（缓存依赖）
3. 安装依赖
4. **跑 MoviesAPI provider 测试**

##### 10.4.3 Updating provider options（p335）

`provider/provider-contract.spec.js` 的 provider options（**原样保留，p336**）：

```js
const options = {
  provider: 'MoviesAPI',
  providerBaseUrl: `http://localhost:${port}`,
  pactBrokerToken: process.env.PACT_BROKER_TOKEN,
  providerVersion: process.env.GITHUB_SHA,
  providerVersionBranch: process.env.GITHUB_BRANCH,
  publishVerificationResult: true,
  …
}
if (process.env.PACT_PAYLOAD_URL) {     #1
  console.log(`Pact payload URL specified: ${process.env.PACT_PAYLOAD_URL}`)
  options.pactUrls = [process.env.PACT_PAYLOAD_URL]
} else {     #2
  console.log(
    `Using Pact Broker Base URL: 
    ${process.env.PACT_BROKER_BASE_URL}`
  )
  options.pactBrokerUrl = process.env.PACT_BROKER_BASE_URL,
  ...
};
```

| 注解 | 含义 |
|---|---|
| `#1` | 若 **`PACT_PAYLOAD_URL` 存在**，设置 **`options.pactUrls`** |
| `#2` | 若 **`PACT_BROKER_BASE_URL` 存在**，设置 **`options.pactBrokerUrl`** |

> [!note] 核心结论
> 使用 Pact webhooks 时，**必须设置 `pactUrls` 而不是 `pactBrokerUrl`**，以确保 **provider 验证的是 webhook 请求发来的那份新修订的契约**。

##### 10.4.4 Retries for can-i-deploy（p336）

**问题**：webhook 自动触发 provider 验证后，可能出现 **provider 验证结果未知** 的情况 —— 因为**provider 构建仍在运行**，可能在消费者侧 can-i-deploy job 之前还没跑完 → **can-i-deploy 的结果是 unknown**。

**解法**：给 `can-i-deploy` 命令加 **`--retry-while-unknown=<NUM>`**（**原样保留**）：

```json
"scripts": {
    "can:i:deploy:consumer": "pact-broker can-i-deploy 
--pacticipant WebConsumer --version=$GITHUB_SHA 
--to-environment production --retry-while-unknown=10"
  }
```

`<NUM>` = **在 provider 验证仍在运行、结果仍未知时，重试 can-i-deploy 工具的次数**（本例为 **10**）。

##### 10.4.5 Testing the webhook（p336）

**验证步骤**：

1. fork **`https://github.com/mdcruz/consumer-example`** 并克隆到本地。
2. 切到一个新分支，**修改 `consumer-contract.spec.js` 里任意一个消费者期望**。例如（**原样保留**）：

```js
provider
  .uponReceiving('a request to all movies')
  .withRequest({
    method: 'GET',
    path: '/movies',
   })
   .willRespondWith({
     status: 201,
     body: eachLike(EXPECTED_BODY),
   });
```

> 把期望的状态码从 **200 改成 201**（仅作演示）。

3. commit 并 push 到你 fork 的项目。

**预期结果**：

| 侧 | 结果 |
|---|---|
| 消费者流水线 | **contract-test job 运行，并最终在 can-i-deploy 步骤失败** —— 因为 **WebConsumer 与当前生产中的 MoviesAPI 版本之间的验证失败** |
| **provider 流水线** | **`contract_requiring_verification_published` workflow 被自动触发**（图 10.19，p337）→ **但它失败了**，因为 **provider 返回的是 200 而不是 201** |

> [!info] 建议复习原书图表：第 337 页 - 图 10.19
> provider 侧因**消费者期望不匹配**而失败的 workflow。
> 核心结论：**这正是契约测试闭环的实证** —— 消费者改期望 → webhook 自动触发 provider 验证 → provider 验证失败 → 消费者 can-i-deploy 被挡住。**破坏性变更在上生产前被拦截。**

**延伸资源（p338）**：Pact 团队策划的 CI/CD workshop：`https://docs.pactflow.io/docs/workshops/ci-cd`。

#### 本章小结（Summary，p338-339）

- 要获得契约测试的完整收益，**消费者与 provider 测试必须集成进 CI/CD 流水线**，并在不同团队 push 变更时**自动触发**。
- **使用唯一标识符（如 GitHub commit ID 或 SHA）**确保契约版本能从代码变更中被识别。
- **Pact 提供配置 branches 的方式**，确保 provider 验证正确的契约；branches 通常是提交代码所在的仓库分支。
- **若 consumer 与 provider 团队在做同一个特性，推荐使用同一个分支名。**
- **Pact 建议创建与你部署结构相似的环境**，以确保 Pact 能跟踪哪些版本将被部署到哪些环境。
- 变更部署到某环境后，**建议记录该 deployment 或 release**，让 Pact 知道哪些版本已部署。
- **Pact 中 deployed 与 released 略有不同**：**deployed → 之前的版本被标记为 not deployed**；**released → 之前的版本仍被标记为 released**。
- **`can-i-deploy`** 让你**查询 matrix 表**，验证准备部署到某环境的版本是否**与已部署在同一环境中的版本有成功的验证结果**。
- **必须创建并配置 Pact webhooks，以在消费者有契约变更时自动触发 provider 验证 job。**
- webhook 要被触发，**Pact 需监听特定事件**；**"contract requiring verification published"** 事件在**消费者发布了带有修订的契约**时触发。
- 使用 Pact webhooks 时，**需设置 `pactUrls` 而非 `pactBrokerUrl`**，确保 provider 验证 webhook 请求发来的新修订契约。
- 为让 can-i-deploy 步骤**在 provider 验证仍在运行、结果仍未知时重试**，可加 **`--retry-while-unknown=<NUM>`**。

---

## Part 3 提供者驱动契约测试（PDCT）

> [!tip] Part 3 导航（原书 p340）
> **CDCT 仍是最流行的方式，但可能不适合你团队的工作方式。**
> **PactFlow 引入了 PDCT / bi-directional contract testing** 来解决 CDCT 的局限 —— **你可以复用既有测试并从中生成契约**。
> - **第 11 章**：PDCT 理论、为什么被引入、与 CDCT 的差异；并实现 **Cypress 消费者适配器、WireMock 消费者适配器、Postman provider 适配器、Dredd provider 适配器**。
> - **第 12 章**：把既有的**集成测试或 E2E 测试**改造成契约测试。

### 第 11 章 Implementing provider-driven contract testing（p341）

> [!abstract] 本章主线
> 为什么需要 **PDCT / bi-directional contract testing** → PDCT 的 5 步生命周期 → 它如何化解 CDCT 的 5 个缺点 → PDCT 自身的 3 个缺点 → **消费者适配器**（**Cypress / WireMock**）+ **provider 适配器**（**Postman / Dredd**）实操。

#### 开篇：CDCT 失效的两个场景（p341）

**场景 A：第三方数据 provider（图 11.1，p341-342）**

| 要素 | 说明 |
|---|---|
| 背景 | Web 消费者已与**内部数据 provider 团队**（维护 User API）建立了 CDCT 流程 |
| 新需求 | 消费者想把这个流程扩展到**一个提供随机狗狗图片的第三方数据 provider** |
| 障碍 1 | 消费者团队**看不到第三方 provider 的流水线设置或测试策略** |
| 障碍 2 | **沟通延迟** —— 因为数据 provider 不是内部团队 |
| 结果 | 虽然有消费者在推动契约测试，但**第三方 provider 无法完全对齐** → **采用 CDCT 会变得问题重重** |

**场景 B：公开 API（p342）**

- 从数据 provider 视角：你可能有一个**公开 API，它不知道自己的消费者是谁**。
- 这种场景下，**让公开 API 来驱动需求、强制消费者去同步 API 变更，比反过来更合理**。

> [!note] PDCT 的定位与限制（原书 p343 明确）
> **PDCT（又称 bi-directional）是 PactFlow 独有的**，**开源 Pact 工具中不提供**。
>
> 原书 NOTE（p345）：**PDCT 不是 CDCT 的替代品**，而是**帮助团队更容易地采用契约测试**，尤其是**当他们无法使用 CDCT 时**。
>
> 本书之所以选 Pact：**它是当前契约测试的事实标准框架，尤其是对想采用 CDCT 的团队**。

#### 11.1 Introduction to provider-driven contract testing（p343）

**定义（PactFlow，`https://mng.bz/PNq9`）**：
**Bi-directional contract testing 是一种静态契约测试** —— **两份契约**（一份代表**消费者期望**，另一份代表**provider 的能力**）**被拿来比对，以确保它们兼容**。

- 本章之所以称它为 **provider-driven**：**因为这最可能是"OpenAPI 契约已存在"的场景**。

**PDCT 的 5 步（p343）**：

| 步 | 动作 |
|---|---|
| 1 | **provider 上传自己那份契约**（可以**从既有的 OpenAPI specification 生成**） |
| 2 | **consumer 上传自己那份契约**（**从既有测试生成**） |
| 3 | **两份契约上传到 PactFlow**；**PactFlow 比对这两份契约并检查它们是否兼容** —— 这个过程叫 **cross-contract validation（跨契约校验）**。PactFlow **比对消费者期望响应的形状 与 provider 实际响应的形状** |
| 4 | provider 或 consumer 使用 Pact 的 **`can-i-deploy`** 工具检查是否可以安全部署到生产 |
| 5 | provider 或 consumer 部署变更 |

> [!info] 建议复习原书图表：第 344 页 - 图 11.2
> PDCT 生命周期 —— **Pact broker 把消费者契约与 provider 的 OpenAPI 规范做比对**（此图在第 3 章 3.7.2 已出现过）。
> 核心结论：**CDCT 是"provider 重放请求"，PDCT 是"broker 比对两份契约"** —— 这是本质差异。

**PDCT 的核心吸引力（p343-344）**：
有了 PDCT，**consumer 与 provider 都可以使用自己当前的测试设置**，用 **PactFlow 适配器从既有工具生成契约**，轻松地把它们转换成契约测试方案，**而无需使用另一个测试框架（如 Pact）**。

**CDCT 的缺点回顾（第 2 章 2.5，p345）**：

1. **Takes time**
2. **Requires a mindset shift**
3. **Requires a lot of buy-in**
4. **More technical than other testing activities**
5. **Difficult to do when external teams are involved**

> [!note] 额外缺点（p345）
> **CDCT 方式不适合 API-first design 工作流** —— 在消费者驱动方式下，**provider 必须等消费者先发布契约**。如果你的开发与测试需求不适合这种方式怎么办？

##### 11.1.1 Why was PDCT introduced?（p345）

- 随着微服务普及，CDCT 使用量**大幅增长**。它流行的原因：**让开发者对工作更有信心、让部署更快、减少上线时的问题、节省测试成本**。许多公司正**把老的端到端测试换成 CDCT**。
- 但 **CDCT 不是完美方案**，一些人在**更大规模上让它良好运转时会遇到困难**。PactFlow 团队识别了这些挑战，想解决的问题包括：

| 问题 | 说明 |
|---|---|
| 1 | **需要大量技术知识与投入** |
| 2 | **谁能用它的局限**（**主要是那些直接写代码的人**） |
| 3 | 它与**特定类型的系统与工作流**（例如**专注于设计 API 的那些**）的兼容问题 |

- 这些问题的后果：**某些组织要更久才能看到收益**、**需要考虑不同的测试方法**、或**在扩展到超大团队与系统时面临挑战**。
- PactFlow 团队的应对：**把契约测试能力的广度扩展到流行的 Pact 框架之外**，以启用**新的契约捕获与合规模式**、**更广的用例集**、以及**更简化的开发者体验**。

##### 11.1.2 How PDCT addresses the drawbacks of CDCT（p346）

**核心前提**：**更多团队成员可以参与进来**，**用他们最喜欢的工具**，在 PactFlow 支持下实现强大的契约测试方案。

**① CDCT HAS A STEEP LEARNING CURVE（p346）**

- 学习 CDCT 本身就有挑战（见 2.5）：**CDCT 比其他测试活动更技术化**。**陡峭的学习曲线可能会吓退团队成员**，让他们不敢尝试 Pact 这类工具。

**② CDCT REQUIRES YOU TO LEARN A NEW TESTING FRAMEWORK (PACT)（p347）**

- **PDCT 提供更简化的工作流**，且**与 CDCT 不同，它不需要你和团队学习新的测试框架**。
- **PactFlow 引入了 adapters（适配器）概念**（`https://mng.bz/JNq0`），允许**从既有工具生成契约**。
- 这就是 **BYO（bring your own）tools 概念**：
  - **Provider 视角**：provider 可以用**既有的 API 测试或 OpenAPI 规范**，而**不必往自己的流水线里引入新的契约测试和 Pact 验证任务**。
  - **Consumer 视角**：消费者可以用**已有的测试框架**，并**把这些测试的副产物当作契约生成出来**。

**PactFlow 支持的适配器（p347）**：

| 侧 | 支持的适配器 |
|---|---|
| **Consumer adapters** | **Cypress**、**Mock Service Worker (MSW)**、**mountebank**、**Nock**、**Playwright**、**WireMock** |
| **Provider adapters** | **Postman**、**Dredd**、**REST Assured**、**ReadyAPI**、**SoapUI** |

- 因为适配器很多，**本章只覆盖 Cypress 与 WireMock（消费者侧）、Postman 与 Dredd（provider 侧）**。
- 最新列表见 `https://docs.pactflow.io/docs/examples`；**也可以为你的特定工具创建自定义适配器**（`https://mng.bz/w5aq`）。

**③ CDCT ISN'T SUITED FOR THIRD-PARTY APIS OR PUBLIC APIS（p347）**

- 因为 CDCT **需要消费者与数据 provider 之间大量沟通与协调**，涉及第三方或公开 API 时实施会很困难。
- **PDCT 通过"不需要同等水平的协调"来解决这个缺点**。
- 例：**维护第三方或公开 API 的团队只需把他们的 OpenAPI 规范副本上传到 PactFlow，这份规范就已经充当了他们的契约**。他们只需**使用 Pact 的 `can-i-deploy` 工具**作为安全网（尤其在引入大变更之后）就能安全部署。
- 另外，**如果你遵循更偏 API-first 的设计工作流，数据 provider 可以立即上传自己的契约**，**不必等消费者上传**。

**④ CDCT REQUIRES ACCESS TO THE CODEBASE（p348）**

- 实施 CDCT **需要把测试与代码库同址放置**。虽然这是写自动化测试的推荐实践，但**确实存在"某些测试人员或其他角色没有代码库访问权限"的情况**。
- **PDCT 允许对编程技能不自信的团队成员也能上手契约测试** —— 例如，**如果他们有一份 OpenAPI 规范，只需上传到 PactFlow，PactFlow 会代他们验证**。

##### 11.1.3 Drawbacks with PDCT（p348）

> [!tip] 原书立场（p348）
> 虽然 PDCT 解决了 CDCT 的许多问题，**仍有需要注意的缺点**。
> **建议先花时间理解你的项目需求，先考虑 CDCT 是否适合你**，而不是直接上 PDCT。

**① PACTFLOW EXCLUSIVITY（p348）**

- **PDCT（bi-directional）是 PactFlow 独占特性**。
- PactFlow 有免费起步计划，但**有限**。如果**需要上传更多契约，就需要增强的付费计划**。定价：`https://pactflow.io/pricing/`。

**② PDCT IS STILL A NEW APPROACH（p349）**

- **截至本书写作时，PDCT 仍是相当新的方法，2022 年才向公众推出。**
- 缺点在于：**支持与资源可能不如 CDCT 那样广泛**。不过 **PactFlow 的文档始终是不错的起点**。

**③ RISK OF FALSE CONFIDENCE（p349，最重要的缺点）**

- 在 PDCT 中，**消费者契约不是对 provider 代码测的，而是对 provider 上传的那份契约测的**。
- **PactFlow 依赖这些契约的准确性**来告诉你它们是否兼容。
- **因为 PDCT 依赖两份被上传的契约**，所以在以下情况**存在虚假信心的风险**：
  - **消费者上传的契约只反映了部分期望的消费者 interactions**；或
  - **provider 没有提供最新的 API 规范**。
- 后果：**可能遇到破坏性变更溜进生产的场景**。

> [!warning] 记忆锚点
> PDCT 的信心**上限取决于两份契约的质量**；CDCT 的信心来自**对真实 provider 的重放**。这是二者可信度差距的根源。

#### 11.2 Implementing consumer test adapters（p349）

- 本章选 **Cypress** 与 **WireMock** 演示"**从消费者测试 mock 生成契约**"。
- **适配器包作为测试项目的一部分被安装**，并提供**自定义命令或函数**来**把 mock 转换成 Pact 契约**。
- **使用既有 mock 是上手契约测试的很好方式。**

##### 11.2.1 Cypress consumer adapter（p349）

**做法**：用 Cypress 的 **`intercept`** 命令返回 mock 响应 → 用 Pact 的 **wait** 命令**等待 API 请求被发出** → **从被拦截的 mock 响应生成契约**。

**Listing 11.1 Cypress intercept and wait commands（原样保留，p350）**：

```js
describe('Movies', () => {
    before(() => {
        cy.setupPact('BiWebConsumer', 'MoviesAPI');
        cy.intercept('http://localhost:3001/movie/1', {
            statusCode: 200,
            body: { id: 1, name: "finding nemo", year: 2003 }
        }).as('movies');
    });
    it('Movies list', () => {
        cy.visit('/');
        cy.usePactWait('movies').its('response.statusCode').should('eq', 200);
        cy.contains('finding nemo').should('be.visible');
    });
});
```

| Pact 自定义命令 | 作用 |
|---|---|
| **`cy.setupPact(consumer, provider)`** | 设置 Pact（本例 `BiWebConsumer` / `MoviesAPI`） |
| **`cy.usePactWait(alias)`** | **等待 API 请求被发出，并从被拦截的 mock 响应生成契约** |

**三步配置（p350-351）**：

**① 安装适配器包**：

```bash
npm i -D @pactflow/pact-cypress-adapter
```

**② 在 `cypress.config.js` 的 e2e 配置里给 `setupNodeEvents` 加插件（Listing 11.2，原样保留）**：

```js
const pactCypressPlugin = 
require('@pactflow/pact-cypress-adapter/dist/plugin');
const fs = require('fs');
module.exports = defineConfig({
  e2e: {
    setupNodeEvents(on, config) {
      pactCypressPlugin(on, config, fs)
      return (on, config)
    },
  },
});
```

**③ 在 support 文件夹的 e2e 文件里导入 Cypress Pact adapter 命令（Listing 11.3，原样保留）**：

```js
import '@pactflow/pact-cypress-adapter';
```

**运行（p351）**：

- 需要**开两个终端窗口**。
- 第一个终端 —— **后台运行 web app**：

```bash
npm run start:bi:web
```

- web app 运行在 **`localhost:8000`** 并可用后，启动 Cypress 测试（图 11.3，p351）。

> [!info] 建议复习原书图表：第 351 页 - 图 11.3
> Movies web app 本地运行在**端口 8000**，准备好被测试。
> 核心结论：该页面会调用 movies API 返回电影列表；本例中**本地 API 实例返回的是 "The Shawshank Redemption"**，而**Cypress 测试用的是 mock 响应，会返回 "Finding Nemo"** —— **契约来自 mock，不是真实响应**。

- 第二个终端 —— 运行 Cypress（Listing 11.4）：

```bash
bi:consumer:cy:run
```

**生成的契约（Listing 11.5，原样保留，p353）**：

```json
{
    "consumer": {
        "name": "BiWebConsumer"
    },
    "provider": {
        "name": "MoviesAPI"
    },
    "interactions": [
        {
            "description": "Movies list",
            "providerState": "",
            "request": {
                "method": "GET",
                "path": "/movie/1",     #1
                "headers": {
                    "accept": "*/*"
                },
                "body": "",
                "query": ""
            },
            "response": {
                "status": 200,
                "headers": {
                    "content-type": "application/json",
                    "access-control-allow-origin": "http://localhost:8000"
                },
                "body": {     #2
                    "id": 1,
                    "name": "finding nemo",
                    "year": 2003
                }
            }
        }
    ],
    "metadata": {
        "pactSpecification": {
            "version": "2.0.0"
        },
        "client": {     #3
            "name": "pact-cypress-adapter",
            "version": "1.3.0"
        }
    }
}
```

| 注解 | 含义 |
|---|---|
| `#1` | 被拦截的请求 **URL path** |
| `#2` | **响应体期望** |
| `#3` | **Pact 消费者适配器引用**（`pact-cypress-adapter` / `1.3.0`） |

- 契约生成位置：**`cypress/pacts`**。
- 注意 **`pactSpecification.version` 是 `2.0.0`**（Cypress 适配器生成的是 V2 规范）。

##### 11.2.2 WireMock consumer adapter（p353）

**做法**：用 **WireMock** 从 mock 响应生成契约 → **WireMock server 返回 mock 响应** → **Atlassian 的 WireMock Pact Generator 把 WireMock server 上的请求与响应转换（成 Pact 契约）**。

**① 加依赖（Listing 11.6，原样保留，p354）**

在 `consumer-mobile/app/build.gradle.kts` 中：

```kotlin
    testImplementation("com.marcinziolo:kotlin-wiremock:0.0.0")
    testImplementation("com.atlassian.ta:wiremock-pact-generator:0.0.0")
```

**② 启动 WireMock server（Listing 11.7，原样保留，p354）**：

```kotlin
import com.github.tomakehurst.wiremock.WireMockServer
import com.github.tomakehurst.wiremock.common.ConsoleNotifier
import com.github.tomakehurst.wiremock.core.WireMockConfiguration.options
import java.net.ServerSocket
@TestInstance(TestInstance.Lifecycle.PER_CLASS)
class MoviesApiBiTest {
    private val port = ServerSocket(0)
      .use { socket -> return@use socket.localPort }
    private val url
        get() = "http://localhost:$port"
    private var wireMockServer: WireMockServer? = 
    WireMockServer(options().port(port).notifier(ConsoleNotifier(true)))
    @BeforeEach
    fun setUp() {
        wireMockServer?.start()
    ...
    @AfterEach
    fun afterEach() {
        wireMockServer?.resetAll()
        wireMockServer?.stop()
    }
```

| 要点 | 说明 |
|---|---|
| `port` | 在测试类中**找一个端口**并赋给 WireMock server 的本地 URL |
| `@BeforeEach` | 调用 WireMock server 的 **start** 方法 |
| `@AfterEach` | **测试结束后记得停掉 WireMock server**（`resetAll()` + `stop()`） |

**③ 配置 request listener（Listing 11.8，原样保留，p355）**：

```kotlin
val provider = System.getenv()
            .getOrDefault("PACT_PROVIDER", "BiWiremockMoviesAPI")
        wireMockServer!!.addMockServiceRequestListener(
            WireMockPactGenerator
                .builder("BiMoviesAndroidApp", provider)
                .build()
        )
```

- **Pact generator 以 Pact provider 名字构建**，然后**作为 listener 添加到 WireMock server**。
- provider 名默认 **`BiWiremockMoviesAPI`**（可用环境变量 `PACT_PROVIDER` 覆盖）。

**④ 设置 mock（Listing 11.9，原样保留，p355）**：

```kotlin
wireMockServer?.get {
            url equalTo "/movies"
        }!! returns {
            header = "Content-Type" to "application/json"
            statusCode = 200
            body = """{
            "data": [{ 
              "Id": 100, 
              "Name": "Frozen", 
              "Year": 2013 
            }]
            }
            """
        }
```

- 把 **get 方法链式接到 WireMock server 实例**上，其中包含**要拦截并响应的请求 URL**，以及 **headers、状态码、body**。

**⑤ 请求与断言（Listing 11.10，原样保留，p355）**：

```kotlin
val movies = runBlocking { MovieClient(url).getMovies()};
assertThat(movies.data[0].Id, equalTo(100))
```

**生成的契约（Listing 11.11，原样保留，p356）**：

```json
{
  "consumer": {
    "name": "BiMoviesAndroidApp"
  },
  "provider": {
    "name": "BiWiremockMoviesAPI"
  },
  "interactions": [
    {
      "description": "GET /movies -> 200",
      "request": {
        "method": "GET",
        "path": "/movies",
        "headers": {
          "connection": "keep-alive",
          "accept-encoding": "gzip",
          "user-agent": "okhttp/5.0.0-alpha.2"
        }
      },
      "response": {
        "status": 200,
        "headers": {
          "content-type": "application/json"
        },
        "body": {
          "data": [
            {
              "Id": 100,
              "Name": "Frozen",
              "Year": 2013
            }
          ]
        }
      }
    }
  ]
}
```

- **测试成功运行时会生成 Pact 契约**；文件位置 **`app/build/pacts`**。
- 源码位置：`consumer-mobile/app/src/test/java/com/ example/movie/MoviesApiBiTest.kt`。

##### 11.2.3 Publish consumer contracts（p356）

- **从 mock 创建消费者契约生成的是 Pact 规范格式的契约** → 因此**可以按第 4 章 4.4 节所述发布**。
- 对 Cypress 与 WireMock 示例，**必要时更新 `publish:pact` 脚本里的文件夹位置**（**原样保留**）：

```json
"publish:pact": "pact-broker publish ./pacts --consumer-app-version=1.0.0 --tag=main --broker-base-url=$PACT_BROKER_BASE_URL --broker-token=$PACT_BROKER_TOKEN
```

#### 11.3 Implementing provider tests with API testing tools（p357）

- 本章选 **Postman** 与 **Dredd** 演示 PactFlow 的 **BYO API testing tool** 功能。
- **PactFlow 支持（接收）OpenAPI 规范与测试报告**，用以验证契约 interactions。
- **使用既有集成测试是上手契约测试的很好方式。**

##### 11.3.1 Postman and OpenAPI example（p357）

| 角色 | 工具 |
|---|---|
| 测试端点 | **Newman** npm 包 —— **命令行 collection runner** |
| 产物 | **OpenAPI 规范 + Newman 测试结果**发布到 PactFlow，用于**与消费者契约比对** |

**① 安装 Newman（原样保留）**：

```bash
npm install --save-dev newman
```

**② 下载 OpenAPI specification（Listing 11.13，原样保留，p357）**：

```json
"bi:swagger": 
"curl -X GET 'http://localhost:3001/swagger.json' > 
./output/movies-api.json"
```

> provider 项目会在**发布契约到 broker 之前**通过 package script 把 OpenAPI specification 端点下载下来。

**③ 用 Postman 创建 API 测试**：把请求做成 **collection**，**collection 包含 swagger API 规范中详述的每个请求**；**导出该 collection 以便用 Newman CLI 运行**（图 11.4，p358）。

> [!info] 建议复习原书图表：第 358 页 - 图 11.4
> Postman collections，包含 provider OpenAPI 规范中引用的各个 API 请求。
> 核心结论：**测试要覆盖 OpenAPI 规范里的每个 path**，否则 provider 那份契约的"已验证"就是不完全的（呼应 PDCT 的 false confidence 风险）。

**④ 运行（Listing 11.14，原样保留，p358）**：

```json
"bi:provider:newman": 
"newman run ./provider/postman-tests/chapter-11.postman_collection.json 
-r cli,json --reporter-json-export ./output/newman-report.json"
```

- 把导出的 collection 放到 **`provider/postman-tests/`** 项目文件夹。
- 脚本**引用导出的 Postman collection 文件**，并**定义报告类型与报告输出路径**。

```bash
npm run bi:provider:newman
```

**⑤ 输出报告**：位于 **`./output/postman-report.md`**（原文如此 —— 脚本写的是 `newman-report.json`，正文说的是 `postman-report.md`，见下方标注）。

**Listing 11.15 Postman report output JSON（原样保留，p359）**：

```json
  "run": {
    "stats": {
      "requests": {
        "total": 2,
        "pending": 0,
        "failed": 0
      },
      "tests": {
        "total": 2,
        "pending": 0,
        "failed": 0
      },
    }
```

- 输出包含 **run stats** 与测试结果详情（本例 **requests 2/2、tests 2/2，均 0 失败**）。

> [!warning] 原文不一致（显式标注）
> p359 正文说测试输出报告在 **`./output/postman-report.md`**，但 Listing 11.14 的 `--reporter-json-export` 指向 **`./output/newman-report.json`**，且 Listing 11.15 的标题是 "Postman report output **JSON**"。
> 文件名与格式三者不一致，按你实际脚本配置为准。

##### 11.3.2 Dredd and OpenAPI example（p359）

| 角色 | 工具 |
|---|---|
| 测试端点 | **Dredd** npm 包 —— **使用 OpenAPI 文档中描述的默认值或 example 值**来测试端点 |
| 产物 | **OpenAPI 规范 + Dredd 测试结果**发布到 PactFlow，用于与消费者契约比对 |

**① 安装（原样保留）**：

```bash
npm install --save-dev Dredd
```

**② 从带文档的代码生成 OpenAPI 规范（Listing 11.16，原样保留，p360）**：

```js
/**
 * @openapi
 * /movies:
 *  get:
 *    description: Get all movies
 *    responses:
 *      '200':
 *        description: A list of movie objects
 *        content:
 *          application/json; charset=utf-8:
 *            schema:
 *              type: array
 *              items:
 *                type: object
 *                properties:
 *                  id:
 *                    type: integer
 *                  name:
 *                    type: string
 *                  year:
 *                    type: integer
 *                example:
 *                  id: 1
 *                  name: James Bond
 *                  year: 2021
 */
server.get('/movies', (req, res) => {
  res.send(movies.getMovies());
});
```

- 我们**给 Express server 的函数写文档**（这些函数包含请求 handler）→ 生成 OpenAPI specification JSON 文件。

**③ dredd.yml 配置（Listing 11.17，原样保留，p361）**：

```yaml
color: true
dry-run: null
hookfiles: null
language: nodejs
require: null
server: null
server-wait: null
init: false
custom: {}
names: false
only: []
reporter: [markdown]
output: [./output/report.md]
header: []
sorted: false
user: null
inline-errors: false
details: false
method: []
loglevel: warning
path: []
hooks-worker-timeout: 5000
hooks-worker-connect-timeout: 1500
hooks-worker-connect-retry: 500
hooks-worker-after-connect-wait: 100
hooks-worker-term-timeout: 5000
hooks-worker-term-retry: 500
hooks-worker-handler-host: 127.0.0.1
hooks-worker-handler-port: 61321
config: ./dredd.yml
blueprint: http://localhost:3001/swagger.json
endpoint: 'http://127.0.0.1:3001'
```

| 关键项 | 值 |
|---|---|
| `language` | `nodejs` |
| `reporter` | `[markdown]` |
| `output` | `[./output/report.md]` |
| **`blueprint`** | **`http://localhost:3001/swagger.json`**（生成的 OpenAPI JSON 文件从这个本地服务地址取） |
| **`endpoint`** | **`http://127.0.0.1:3001`**（测试端点） |
| `loglevel` | `warning` |

**④ 运行（Listing 11.18，原样保留，p361）**：

```json
"bi:provider:dredd": "dredd"
```

```bash
npm run bi:provider:dredd
```

> [!info] 建议复习原书图表：第 362 页 - 图 11.5
> Dredd 测试输出结果，说明被测试的各个场景。
> 核心结论：**OpenAPI 规范中详述的每个场景都应在输出报告里有一条测试结果**。

##### 11.3.3 Publish provider API specification and test results（p362）

- **在 PDCT 中，provider 必须把测试结果与 OpenAPI 规范一起发布。**
- PactFlow 提供 **Pact CLI 的 `publish-provider-contract`** provider 发布命令。

**Listing 11.19 Publish provider contract and test results（原样保留，p362）**：

```bash
pactflow publish-provider-contract 
 ./output/movies-api.json     #1
 --provider BiDreddMoviesAPI  
 --provider-app-version $(npx -y absolute-version) 
 --branch $(git rev-parse --abbrev-ref HEAD) 
 --content-type application/json 
 --verification-exit-code=0  
 --verification-results ./output/dredd-report.md 
 --verification-results-content-type text/plain 
 --verifier dredd
```

`#1` = OpenAPI 规范文件位置。

| 参数 | 说明 |
|---|---|
| `--provider` | `BiDreddMoviesAPI` |
| `--provider-app-version` | `$(npx -y absolute-version)` |
| `--branch` | `$(git rev-parse --abbrev-ref HEAD)` |
| `--content-type` | `application/json` |
| **`--verification-exit-code=0`** | 验证退出码 |
| **`--verification-results`** | `./output/dredd-report.md`（测试结果文件） |
| **`--verification-results-content-type`** | `text/plain` |
| **`--verifier`** | **`dredd`**（说明是用哪个工具跑的 API 测试） |

**Listing 11.20 Download OpenAPI specification script（原样保留，p363）**：

```bash
curl -X GET 'http://localhost:3001/swagger.json' > ./output/movies-api.json
```

- 脚本**从本地运行的 API provider 的 `http://localhost:3001/swagger.json` 下载 OpenAPI 文件**，用 **cURL** 把响应内容复制到本地文件，**供 `publish-provider-contract` 命令引用**。

##### 11.3.4 Checking consumer contracts（p363）

- provider 已把自己的 **OpenAPI 规范与测试验证结果发布到 PactFlow**。
- 因为它的 API 已在生产中，所以**已被记录为部署到该环境**（见第 10 章 10.2.3）。
- 然后**消费者可以检查自己是否能安全部署**，依据的是**由自己的 mock 生成的契约**（图 11.6，p363）。

> [!info] 建议复习原书图表：第 363-365 页 - 图 11.6 / 图 11.7 / 图 11.8
> 图 11.6 = **can-i-deploy web app**，显示 Cypress mock 与已被 Postman 测试结果验证的 provider OpenAPI 规范。
> 图 11.7 = can-i-deploy 输出，**显示 SUCCESS 为 True**（表示可安全部署）。
> 图 11.8 = **PactFlow 的 Contract Comparison 标签页**，展示**消费者 interactions 与 OpenAPI 规范之间所执行的兼容性检查的详细输出**。
> 核心结论：**PDCT 的验证结果不是"通过/失败"一句话，而是可以下钻到"逐字段形状比对"的详情** —— 这弥补了一部分"只比对两份契约"的不透明性。

#### 本章小结（Summary，p365）

- **PDCT 是一种静态契约测试**：**两份契约**（一份代表消费者期望、一份代表 provider 能力）**被比对以确保兼容**。
- **PDCT 允许消费者使用他们喜欢的工具**（如 **Cypress** 与 **WireMock**）**来生成契约**。
- **PDCT 允许 provider 使用他们喜欢的工具**（如 **Postman** 与 **Dredd**）**来验证契约**。
- **在 PDCT 中，消费者契约不是对 provider 代码测的，而是对以 OpenAPI 规范形式存在的 provider 契约测的。**

### 第 12 章 Moving integration tests to contract tests（p366）

> [!abstract] 本章主线
> 回顾金字塔位置 → **什么时候该保留集成测试**（而不是迁成契约测试）→ **如何识别**适合迁移的集成测试 → **两个重构实例**（Supertest、Postman）→ **E2E 测试怎么拆成"E2E 用 mock + 契约测 mock"**。

> [!note] 定位（p366）
> 契约测试**位于单元测试之上、集成测试之下**（图 12.1，p367，即第 2 章图 2.6）。
> **把契约测试想成一个异步的集成测试。**
> 尽管集成测试仍然重要，**契约测试能贡献一个更稳定、更可扩展的测试方案**。

**图 12.1 左侧列出的"迁移到契约测试的常见理由"（p367）**：

- **Slow（慢）**
- **High maintenance（高维护）**
- **Expensive（昂贵）**
- **Breaks easily（容易坏）**

> [!note] 作者现场调研的两个问题（p367-368，很有说服力）
> 1. **在你的经验中，你多常在集成环境里发现问题？**
> 2. **你的集成环境多常不稳定？**
>
> 回答统计：对问题 1，**很少有人回答"从没在集成环境发现问题"**，大多数人回答"**有时**会发现"；对问题 2，**很少有人回答"从没遇到稳定性问题"**，大多数人回答"**有时**不稳定"。
> 这两个问题同时凸显了**集成测试有多重要**与**它有多不稳定**。团队还应计入**集成环境的时间与成本**，以及**开发者与测试人员花在调试上的时间**。

#### 12.1 When to use integration tests over contract tests（p368）

- 推销契约测试最难的部分之一：**说服管理层与其他人，契约测试能带来"集成测试覆盖之外"的价值**。
- 许多存在遗留代码的场景里，**集成测试已经存在** → 这就是**考虑哪些集成测试可以迁移到契约测试的机会**。
- **但原书明确：并不是说所有集成测试都该被契约测试取代。**

> [!info] 建议复习原书图表：第 370 页 - 图 12.2
> **契约测试与集成测试的责任边界：集成测试会检查基础设施与数据库问题，以及请求与响应错误；契约测试只测服务/应用的边界。**
> 核心结论：**契约测试只在边界上测，环境问题（配置缺失、变量引用错误、secrets 拉取失败等）只有集成测试能抓到** —— 这是保留集成测试的硬理由。

**为什么集成测试不可替代（p368）**：

| 环节 | 说明 |
|---|---|
| 部署方式 | 通过**构建流水线**与**基础设施即代码（infrastructure as code）**完成 |
| 配置流向 | 配置由**构建流水线**传入，**secrets 从安全 vault 拉取**，然后这些配置值与 secrets 被传给**基础设施代码** |
| 可能出错的地方 | **集成值很容易在某个环境里被漏掉**，或**变量被错误引用** |
| 谁抓得到 | **集成测试能抓到这类部署问题**；**契约测试只在服务或应用的边界上测** |

**OpenAPI 规范的生命周期与契约测试的时机（p370-372）**：

- 软件开发项目开始时**通常会先创建一份 OpenAPI 规范** → 前端与后端开发者（或不同开发团队）**可以基于这份规范开始开发该特性**。
- 规范包含**如何向端点发请求**与**响应的期望**（Listing 12.1）。
- **此时它还只是静态文档**，**由人在特性实现过程中随变更手工更新**。

**Listing 12.1 OpenAPI specification example（原样保留，p371-372）**：

```yaml
---
openapi: 3.1.0
info:
  title: Provider Movies API
paths:
  "/movies":
    get:
      description: Get all movies
      responses:
        '200':
          description: A list of movie objects
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    id:
                      type: integer
                    name:
                      type: string
                    year:
                      type: integer
                  example:
                    id: 1
                    name: James Bond
                    year: 2021
  "/movie/{id}":
    get:
      description: Get a movie by Id
      parameters:
      - in: path
        name: id
        schema:
          type: integer
        required: true
      responses:
        '200':
          description: A movie object
          content:
            application/json:
              schema:
                type: object
                properties:
                  id:
                    type: integer
                  name:
                    type: string
                  year:
                    type: integer
                example:
                  id: 1
                  name: James Bond
                  year: 2021
        '404':
          description: No movie exists
          content:
            text/plain:
              schema:
                type: string
                example: Movie not found
```

| 端点 | 响应 |
|---|---|
| `GET /movies` | **200** → 电影对象数组（`id` integer / `name` string / `year` integer；example: `James Bond` 2021） |
| `GET /movie/{id}` | **200** → 单个电影对象；**404** → `text/plain`，example: `Movie not found` |

> [!note] 关键结论（p372）
> **这些响应期望实际上会变成前端测试里的 mock，以及后端测试场景里用到的数据。**
> **Listing 12.1 中规范的每一部分都可以被一条契约测试覆盖**。把这些场景实现为契约测试，**能捕获任何偏离规范所述实现的情况**。
> 此外，**契约测试在把变更部署到环境之前就提供了更早的反馈** —— 一旦代码被 commit 并部署到环境，**调试更难、修复更慢**。

#### 12.2 Identifying suitable integration tests to migrate（p372）

**单元测试 vs 集成测试 vs 契约测试（p372）**：

| 对比 | 结论 |
|---|---|
| 单元测试 vs 集成测试 | 单元测试**隔离运行，mock 掉任何依赖**；集成测试**验证真实的依赖** |
| 单元测试 vs 契约测试 | **两者都用 mock**；**但契约测试里创建的 mock 是"与 provider 服务共享的"** |

> [!note] 这个区别是本章的题眼
> 单元测试的 mock 是**测试内部的私有物**；**契约测试的 mock 会变成一份被发布、被 provider 重放的契约**。

**契约测试聚焦验证的四类内容（p372-373）**：

1. **Data structure（数据结构）**
2. **HTTP status codes（HTTP 状态码）**
3. **Request and response headers（请求与响应头）**
4. **API versions（API 版本）**

**① 数据结构上的差异（图 12.3，p373）**：

| | 集成测试 | 契约测试 |
|---|---|---|
| 断言对象 | **集成环境依赖一个带有特定请求数据的数据库** → 断言是**针对测试运行前已准备好的具体数据** | 聚焦**数据的结构**，**提供用于校验值类型的匹配** |
| 结论 | **集成测试验证"实际返回的数据"** | **契约测试验证"数据的结构"** —— API 响应**可以返回任意数据**，只要结构对 |

**② HTTP 状态码上的差异（p373-374）**：

- 请求关联的状态码反映了响应可能发生的各种场景。**集成测试与契约测试都需要设置场景来配置 HTTP 错误条件**。
- **差别**：**消费者把自己的错误条件期望与 provider 服务共享**。
- **集成测试通常与 provider 代码放在一起** → **并不完全理解消费者的期望**。
- **契约测试是对本地实例跑的** → **设置错误条件更容易**；而**集成测试跑在已部署的环境中** → **设置错误场景可能更困难**。

> [!warning] 会有重复，但层次不同（p372）
> 两类测试在**状态码与数据结构**上会有一定重复，但**每个领域的细节程度与场景数量会不同（defer）**。

#### 12.3 Refactoring integration tests to contract tests（p374）

##### 示例 1：Supertest → Pact

**Listing 12.2 Supertest get movies（原样保留，p374）**：

```js
    test("/movies", async () => {
        await request(server)
            .get("/movies")
            .expect("Content-Type", /json/)     //1
            .expect(200)     //2
            .expect((res) => {
                expect(res.body).toMatchObject([])     //3
            })
    })
```

| 注解 | 含义 |
|---|---|
| `#1` | Header |
| `#2` | Status code |
| `#3` | Response body |

- 用 **Supertest**（`https://mng.bz/q0vw`）测试 movies Express server。

**三条 expect 与契约元素的对应（p374）**：

| Supertest 的 expect | 契约中的对应 |
|---|---|
| `Content-Type` 期望 JSON 类型 | 契约中的**一个具体值** |
| `200` 状态码 | 电影端点上**一个成功的契约 interaction** |
| `res.body` 匹配对象属性与值（本例是**空数组**） | 契约中的**数组类型** |

> **这三条 expect 全都可以被一个契约元素替代。**

**Listing 12.3 Pact get movies（原样保留，p375）**：

```js
    test('it should return an empty list', async () => {
      provider
        .uponReceiving('get movies when none exist in database')
        .withRequest({
          method: 'GET',
          path: '/movies',
        })
        .willRespondWith({
          headers: { 'Content-Type': 'application/json' },
          status: 200,
          body: like([]),
        });
      await provider.executeTest(async mockProvider => {
        const movies = await fetchMovies(mockProvider.url);
        expect(movies).toEqual([]);
      });
    });
```

| DSL 方法 | 作用 |
|---|---|
| `uponReceiving('get movies when none exist in database')` | 设置**所需数据的状态** —— 本例**不存在任何数据** |
| `withRequest({...})` | 设置请求方法与路径（获取所有电影） |
| `willRespondWith({...})` | 定义期望的 **headers、状态码、响应体** |
| `provider.executeTest(...)` | 期望设置完后，**用 mock provider URL 执行请求** |

**迁移带来的两个稳定性收益（p375）**：

1. **通过 provider state 提升稳定性** —— 集成环境常面临"**测试运行之间保持数据处于正确状态**"的挑战；而**契约测试中的 provider state 可以在测试运行前直接设置数据库**。
2. **不再受环境影响** —— 集成测试不稳定的另一个原因是**环境宕机**，或**测试被触发的同时正在发生部署**；**契约测试可以对 provider 的本地实例运行**。

**Listing 12.4 Pact provider for the movies API（原样保留，p376）**：

```js
const port = '3001';
const app = server.listen(port, () => 
  console.log(`Listening on port ${port}...`));
const options = {
  provider: 'MoviesAPI',
  providerBaseUrl: `http://localhost:${port}`,
  pactBrokerToken: process.env.PACT_BROKER_TOKEN,
  providerVersion: process.env.GITHUB_SHA,
  providerVersionBranch: process.env.GITHUB_BRANCH,
  publishVerificationResult: true,
  stateHandlers: {
    'get movies when none exist in database': () => {
      movies.deleteAll();
      return Promise.resolve({ description: 'Movies deleted' });
    }
  }
}
const verifier = new Verifier(options);
describe('Pact Verification', () => {
  test('should validate the expectations of movie-consumer', () => {
    return verifier
      .verifyProvider()
      .then(output => {
        console.log('Pact Verification Complete!');
           app.close();
      });
    });
});
```

| 要点 | 说明 |
|---|---|
| app 启动 | 如 Listing 12.4 所示，**app 作为测试文件的一部分被启动**（启动 Express server） |
| `provider: 'MoviesAPI'` | Pact verifier options 里引用 provider 名 → **会拉下与该 provider 相关的所有消费者契约** |
| **`stateHandlers`** | **消费者测试里的 `uponReceiving` 语句在 stateHandlers 对象中被引用** |
| state handler 的动作 | **在 provider 测试运行之前执行**，例如**删除数据库中的所有电影** |
| `verifyProvider()` | 验证 **API 的本地实现是否与消费者契约兼容** |

##### 示例 2：Postman → Pact（p376）

- 端点 **`GET /movie/1`** 返回含 **ID、name、year** 的 JSON 响应（图 12.4，p378）。
- **Postman 应用可以从界面内添加测试**，也**提供 JavaScript 测试选项**。图中测试**验证了响应的 headers、status 与 body**。

**Listing 12.5 Pact get movie by ID（原样保留，p378）**：

```js
    test('it should return a movie object', async () => {
      provider
        .uponReceiving('get movie by id 1')
        .withRequest({
          method: 'GET',
          path: '/movie/1',
        })
        .willRespondWith({
          status: 200,
          headers: { 'Content-Type': 'application/json' },
          body: {
            id: integer(1),
            name: string("Barbie"),
            year: integer(2023)
          },
        });
      await provider.executeTest(async mockProvider => {
        const movie = await fetchSingleMovie(mockProvider.url, 1);
        expect(movie).not.toBeNull();
      });
    });
```

| 元素 | 说明 |
|---|---|
| `uponReceiving('get movie by id 1')` | 设置所需数据状态 —— **本例数据库中需要存在 ID 为 1 的电影** |
| `body` 里的匹配器 | **`integer` 与 `string` 类型的匹配，只校验值的类型** |
| `expect(movie).not.toBeNull()` | 断言响应对象**不为 null** |

**Listing 12.6 Pact get movie by ID contract（原样保留，p380-381）**：

```json
{
  "consumer": {
    "name": "WebConsumer"
  },
  "interactions": [
    {
      "description": "get movie by id 1",
      "request": {
        "method": "GET",
        "path": "/movie/1"
      },
      "response": {
        "body": {
          "id": 1,
          "name": "Barbie",
          "year": 2023
        },
        "headers": {
          "Content-Type": "application/json"
        },
        "matchingRules": {
          "body": {
            "$.id": {
              "combine": "AND",
              "matchers": [
                {
                  "match": "integer"
                }
              ]
            },
            "$.name": {
              "combine": "AND",
              "matchers": [
                {
                  "match": "type"
                }
              ]
            },
            "$.year": {
              "combine": "AND",
              "matchers": [
                {
                  "match": "integer"
                }
              ]
            }
          },
          "header": {}
        },
        "status": 200
      }
    }
  ],
  "metadata": {
    "pact-js": {
      "version": "12.1.0"
    },
    "pactRust": {
      "ffi": "0.4.9",
      "models": "1.1.11"
    },
    "pactSpecification": {
      "version": "3.0.0"
    }
  },
  "provider": {
    "name": "MoviesAPI"
  }
}
```

- 契约生成后**可以发布到 Pact Broker 并与 provider 共享**；provider 随后**设置所需数据并对服务的本地实例运行以验证契约**。

**Postman 迁移的两个收益（p378-379）**：

1. **测试可以隔离运行**。
2. **更容易设置数据** —— 通过 provider state **绕过**数据准备（provider state **可以被 middleware 拦截**）。
   - Postman 提供 **pre-request scripts**（可以发一个请求来准备数据），但**不会有原生 provider 代码那样的灵活性**。

#### 12.4 Refactoring end-to-end tests to contract tests（p381）

- **E2E 测试目的不同，覆盖应用的许多不同部分**。
- 第 9 章 Listing 9.1 已触及"在 E2E 测试框架内使用契约测试"的一个用例：**用契约替换 E2E 测试里的 mock**（图 12.5，p382）。

**核心思路（p381-382）**：

| 步骤 | 说明 |
|---|---|
| 问题 | 如果一个 E2E 测试**用真实的集成端点**来检查某个错误场景，**有时该端点会因服务中断而不可用** |
| 理想做法 | 把这个测试**沿测试金字塔下移**，改成一个**使用 mock 响应的更底层测试** |
| 但 | **在 E2E 测试里引入 mock 响应会提升稳定性，却降低有效性（validity）** |
| 补齐 | **再加一条契约测试来检查这个隔离的集成错误场景** → **在不存在 flaky 风险的前提下增强有效性** |

> [!info] 建议复习原书图表：第 382 页 - 图 12.5
> E2E 测试用 mock，而契约测试用**真实的 API provider**，以**保留测试覆盖并提升可靠性**。
> 核心结论：**契约测试支撑 E2E 测试，减少 flakiness 与执行时间** —— 二者不是替代关系，是"E2E 管流程 + 契约管边界"的分工。

**示例：Cypress 测 GitHub 搜索结果（Listing 12.7，原样保留，p383）**：

```js
describe('GitHub website', () => {
    it('search query', () => {
        cy.visit('https://github.com/')
        cy.get('[aria-label="Search or jump to…"]').click()
        cy.get('#query-builder-test').type('pact')
        cy.get('[role="listbox"]').within(() => {
            cy.get('[data-type="url-result"]').children(() => {
                cy.get('a').should('have.attr', 'href', '/pact-foundation/pact_brok
er')
            })
        })
    })
})
```

| 要点 | 说明 |
|---|---|
| 流程 | 访问 GitHub 网站 → 点搜索框 → 输入 `pact` → 在 listbox 内检查 `a` 标签的 **`href` 属性** |
| `href` 从哪来 | **来自 suggestions 的响应** —— 该响应在用户搜索时被发送给 GitHub 用户 |

**改造成契约测试（Listing 12.8，原样保留，p383）**：

```js
test('it should return suggested repositories', async () => {
      provider
        .uponReceiving('search suggested repositories')
        .withRequest({
          method: 'GET',
          path: '/search/suggestions',
        })
        .willRespondWith({
          headers: { 'Content-Type': 'application/json' },
          status: 200,
          body: like([{href: "pact-foundation/pact_broker"}]),
        });
      await provider.executeTest(async mockProvider => {
        const suggestions = await fetchSearchSuggestions(mockProvider.url);
        expect(suggestions).toHaveProperty('href');
      });
    });
```

- **API 响应可以在 Cypress 测试里被 mock 替换**，而 **`href` 属性可以在一条 Pact 契约测试里被验证**。

> [!note] 原书补充（p383）
> Listing 12.7 与 12.8 展示的"**把 E2E 测试覆盖拆分到 E2E 场景与契约测试之间**"的做法，**用第 11 章演示的 PDCT 方式同样可行**。

#### 本章小结（Summary，p384）

- **集成测试仍然重要**，用于测试**构建配置是否被成功部署**。
- **契约测试最早可以在 OpenAPI 文档创建时就开始实施。**
- **当集成测试验证的是 API 响应的结构时，它们就适合迁移。**
- **遗留集成测试可以被重构成契约测试**，以**提升稳定性并降低维护**。
- 契约测试聚焦一系列 API 场景，**包括错误条件**；而集成测试在**数据获取与 happy path 场景**上与之重叠。
- **验证状态码、headers 与数据类型（而不是具体值）的集成测试，是转换为契约测试的好候选。**
- 通过转换为契约测试，**团队节省调试时间，并降低集成环境的成本**。
- **E2E 测试可以被拆成两组**：**E2E 测试用 mock，契约测试验证这些 mock**。

## 附录 A 工具对比（Tool comparisons，p385）

> [!abstract] 附录 A 的定位
> 本附录给出**作者选型 Pact 的决策依据**，覆盖两类工具：**基于契约的工具**（Pact / Pact Broker / PactFlow / Pact CLI / Pact Plugins / Swagger Mock Validator / Spring Cloud Contract / Postman）与**基于 Schema 的工具**（JSON Schema），最后是 **Pact Broker 的三种托管方式对比**。
> 作者强调：**"每个团队在开始落地契约测试之前，都应该自己做一遍这样的工具评审（tool review process）"**。

### A.1 基于契约的工具（Contract-based tools，p385）

#### A.1.1 Pact（p385）

- **时间线证据**：Spring Cloud Contract 于 **2016** 年发布，而 **pact-ruby 于 2014 年 3 月**发布 —— 因此 Pact 是**"最初的契约测试框架"（the original contract testing framework）**。
- **流行度证据**：`pact-ruby`、`pact-js`、`pact-jvm` 三个仓库在 GitHub 上**均有 1000+ star**；支持语言极多 —— 这是本书选择 Pact 的**主要原因**。

**Pact 生态组成**（构成契约测试生命周期的一部分）：

| 组件 | 作用 |
| --- | --- |
| **Ruby 核心库** | 所有语言实现都构建在其之上 |
| **Pact Broker** | 在消费者与提供者之间共享契约 |
| **can-i-deploy CLI** | 查询契约验证状态，做发布门禁 |
| **Docker 镜像** | 便于本地/CI 起 broker |
| **Pact 社区** | 贡献代码与论坛支持 |

> [!tip] Ruby 核心实现的四大基础能力
> 1. 配置**消费者 mock server** 去拦截消费者请求
> 2. 字段的 **type matching（类型匹配）**
> 3. **provider states** 用于数据准备
> 4. **契约生成**
>
> 这四项正好对应第 3 章讲的技术概览四要素。

- **跨语言**：消费者与提供者**可以用不同语言**编写契约测试（这也是 Pact 的核心卖点）。作者补了一句前瞻判断：随着 **serverless 云计算**的发展，"消费者与提供者测试用同一种语言"的情况可能会越来越多。
- **全书实现章节的技术栈聚焦**：**pact-js、pact-jvm、PactFlow（SaaS Broker）、can-i-deploy**。

#### A.1.2 Pact Broker（p385）

- **开源 broker 可自托管**：随书提供 **Terraform** 或 **Docker 容器**两种打包方式，可部署在现有基础设施内。
- **SaaS 版本**：由 **PactFlow** 提供与维护（PactFlow 已被 **SmartBear 收购**）。
- **Broker 是"在消费者与提供者之间共享契约"的第一步。**
- **开源 broker 的核心功能**：**versioning（版本化）、tagging（打标签）、webhooks**。
- 另外提供 **API key 与用户管理**，供**用户**与 **CI** 与 broker 交互时使用。

> [!warning] 原书笔误（p386）
> 原文写"Setting up the **Pact Broker** will be discussed further in **chapter 7**"，但第 7 章是 **GraphQL 契约测试**，真正讲 broker 搭建/托管的是 **第 9 章（Storing, hosting, and securing the contracts）**。这是全书第 3 处"章节号引用错误"（另两处见第 2 章、第 6 章）。

#### A.1.3 PactFlow（p386）

- PactFlow 提供 **Pact Broker 的 SaaS 实现**，按**订阅**收费。
- **附加能力**：**SSO（单点登录）**、**双向契约测试 **提供者驱动契约测试**（PDCT / Bi-directional contract testing）**。
- 全书代码实例都**搭配 PactFlow** 使用，目的是让读者**快速起步**。
- 作者建议：**小团队或试用阶段直接用 PactFlow 起步**。

> [!warning] 免费额度说法前后不一致
> 附录 A（p386）写 PactFlow 提供 **"a free five contracts account"（5 个免费契约）**；而第 4 章/第 9 章提到免费 starter 计划为**最多 2 个契约**。同一本书内两处数字不同，且本附录后文 Table A.1 又写作 **"five free integrations"**。**实际额度请以 PactFlow 官网当时的定价为准**，原书此处不可作为依据。

#### A.1.4 Pact CLI（p386）

- Pact CLI 是生态的**关键一环**：负责**发布契约**，也用于**向 broker 查询契约状态**。
- **CLI 内置 `can-i-deploy` 命令** —— 消费者正是靠它获取"自己的契约被验证到什么程度"的状态更新。
- 这个 **Pact Broker client** 提供了 **CI 中需要的全部命令**：**tagging version、environments、releases**。

#### A.1.5 Pact Plugins（p387）

- Pact 近期建设了 **plugin 基础设施**，与其工具链集成。
- 例如：**gRPC 这类不同协议通过插件支持**。
- 目标：**基于 Pact shared core 扩展支持更多用例**（即不改动核心，靠插件横向扩协议）。

#### A.1.6 Swagger Mock Validator（p387）

- 出自 **Pact 社区**、由 **Atlassian** 创建的 CLI 工具（`swagger-mock-validator`）。
- **工作方式**：与 `can-i-deploy` 类似，但比较的是 **mocks 与 OpenAPI specs**。
- **支持的 mock 格式**：**Pact**、**WireMock**。
- **支持的规范格式**：**Swagger 2**、**OpenAPI 3**。
- **价值**：保证 **mock 始终与 API 规范同步演进**（mocks are always up-to-date with the API specification）。

**BENEFITS OF PACT（Pact 的优点，p387）**

- 支持**大量不同语言**
- **活跃的大型社区**，通过代码贡献与论坛持续支持
- 有测试巨头 **SmartBear 背书**（2022 年收购 PactFlow，有切身商业利益）
- 网上存在**大量博客与教程**（部分由本书作者提供）

**DOWNSIDES OF PACT（Pact 的缺点，p387）**

- **并非原生支持所有协议**，例如 **protocol buffers**
- **并非原生支持所有传输层**，例如 **gRPC**（只能靠 A.1.5 的插件）

> [!note] 优点/缺点列表的排版位置
> 这两段 BENEFITS / DOWNSIDES 在原文中紧跟在 **A.1.6 Swagger Mock Validator** 之后（p387），从内容判断它们评价的是 **Pact 本体**，而非 Swagger Mock Validator。复习时注意别读串。

#### A.1.7 Spring Cloud Contract（p387）

- Spring 支持 **JVM 应用的 CDC（消费者驱动契约）开发**，覆盖 **HTTP 与 messaging** 两类路由。
- **流程**：消费者创建契约并以多种方式共享 → 用框架的 **stub runner**，由**提供者实现生成 stubs** → stubs 与契约一起校验，确认两者能协同工作。
- **亮点特性**：**自动生成样板测试代码**；生成的 **stubs 可被其他项目复用**。
- **多语言途径**：可用 **YAML 编写契约**，让非 Java 应用也用上 Spring Cloud 的 JVM 实现 —— **不需要懂 Java，但必须能对付 YAML 缩进问题**（作者直言 "which can be tricky at times too with indentation problems"）。

| 维度 | 内容 |
| --- | --- |
| **BENEFITS** | JVM 项目**原生支持**；通过 **YAML 文件实现多语言支持** |
| **DOWNSIDE** | **契约被打包在提供者仓库里**（Contracts packaged in the provider repository） |

> [!question] 为什么"契约放在提供者仓库"是缺点？
> 因为它与 **CDCT 的核心原则相悖**：契约应由**消费者**拥有、随消费者代码演进。契约一旦落在提供者侧，就退化成"提供者自说自话的规范"，失去了"按消费者真实用法驱动"的意义。对照第 3 章的 **消费者驱动契约测试** 生命周期。

#### A.1.8 Postman（p388）

- **用法**：**提供者**产出 **OpenAPI blueprint**；**消费者**构建自己的请求并把 **collection** 共享给提供者。
- 价值 1：**用你已经熟悉的工具**，就能拿到契约测试的一部分收益。
- 价值 2（CDCT 主收益）：**打通分布式团队之间的沟通**；消费者把测试场景交给提供者团队，**消除关于"API 究竟被怎么用"的假设与未知**。
- **也可用于 PDCT**：用**已有的 Postman collections 去对照 OpenAPI 规范做校验**（这正是第 11 章 PDCT 的思路）。

| 维度 | 内容 |
| --- | --- |
| **BENEFITS** | 作为**流行的集成测试工具**，测试/开发**不需要再学一个新工具**；内置 **collections 与 blueprints** 便于跨项目共享契约 |
| **DOWNSIDE** | **契约不与代码放在一起**（Contracts don't live alongside the code） |

### A.2 基于 Schema 的工具（Schema-based tool，p388）

#### A.2.1 JSON Schema（p388）

- **JSON Schema** 是一种用于**注解与校验 JSON 文档**的词汇表（https://json-schema.org）。
- 配合 **Assertible**（用它校验 API 响应是否符合 JSON Schema），即可做一种**schema testing（模式测试）**。
- **schema testing 定义**：验证一个 JSON 响应**是否符合既定 schema** —— 快速确认**实现与定义的 schema 一致**。
- **双向前提**：如果**两个团队都对照同一份 schema 做校验**，就能获得"集成能对得上"的信心。
- **执行时机**：可以在**静态分析阶段**运行。

> [!warning] Schema 测试的两个结构性短板（p389）
> 1. **HTTP 状态码没有被 schema 覆盖**（HTTP codes aren't specifically covered within the schema itself）。
> 2. 提供者**共享完整 schema 定义**，就必须**假设所有字段都被所有消费者使用** —— 这**让变更变得困难**（你要改一个字段，不知道会不会影响谁）。

**PROS / CONS 对照表（p389-390）**

| 类别 | 条目 |
| --- | --- |
| **PROS for schema testing** | ① **易于搭建** ② 能与 **OpenAPI Spec V3** 等其他工具集成 ③ **不依赖环境** |
| **PROS for contract testing** | ① **可视化消费者到底怎么使用服务** ② **契约随应用代码一起生成** ③ **允许随时间演进** |
| **CONS for schema testing** | ① **HTTP 细节（状态码、方法）在 schema 中没有统一的表达方式** ② **无法追踪某个消费者的具体需求**（例：消费者 A 用全部字段，消费者 B 只用子集；但由于代码里把整个对象做了转换，**消费者往往直接使用了完整 schema**） |
| **CONS for contract testing** | ① **判断"能否部署"需要多个步骤**，且**多条 CI 流水线必须同步**才能得出结果 ② **端到端运行契约测试需要基础设施**：既要搭 broker，又要配语言特定实现（例如 **PactNet 用于状态准备的中间件**） |

> [!tip] 这张表是"要不要上契约测试"的决策清单
> 当你向团队/领导论证时，**CONS for contract testing 那两条**（多流水线同步、需要 broker 基础设施）就是**必须提前准备的反对意见**；而 **PROS for contract testing 第 ① 条**（看清消费者的真实用法）是 schema 测试**永远给不了**的独家价值。

### A.3 Pact Broker 托管选项（p390）

Table A.1 列出三种 Pact Broker 形态的 **优点（+）与缺点（–）**。

> [!warning] 表格重建说明
> 原书 Table A.1 是**三列并排**排版（SaaS (PactFlow) / Own Storage Solution / Open Source），抽取出的纯文本**按"列块"顺序铺开**（先整列 SaaS、再整列 Own Storage、再整列 Open Source），且**丢失了行标题**。下表按语义重建为 **4 行 × 3 列**（成本 / 上手 / 安全 / 功能），**条目文字为原书原文，行标题为推断补充**，请以原书第 391 页图表为准。

**表 A.1 三种 Pact Broker 形态优缺点（p391）**

| 对比维度 | **SaaS（PactFlow）** | **自有存储方案（Own Storage Solution）** | **开源自托管（Open Source）** |
| --- | --- | --- | --- |
| **运行成本** | **– 运行成本较高**：PactFlow 按**用户数、集成数、功能**收**年订阅费**（但相比跨浏览器工具，**非常便宜**） | **+ 运行成本低**：**AWS S3** 或 **GitHub Enterprise** 这类存储方案相对便宜 | **+ 运行成本低**：开源 Pact Broker 可**跑在容器里**，很便宜；例如用 **Amazon ECS**，**只为实际用量付费** |
| **上手难度** | **+ 易搭建且有免费账号**：**用户管理**与 **5 个免费集成**让起步很简单 | **+ 没有起步门槛**：**复用现有基础设施**，降低了"新工具审批 / 新基础设施开通"的阻力 | **– 需要开通并配置基础设施**：新工具与新基础设施**往往要走审批流程，可能造成延期** |
| **安全** | **+ 安全认证**：**API token** 提供安全的交互方式，并支持 **SSO（GitHub / Google）** | **+ 能嵌入现有安全基础设施**：可以**跑在已有的安全网络内** | **– 只有用户名/密码一种认证方式** |
| **功能** | **+ 附加功能**：包括 **OpenAPI spec 支持**，团队可**复用已有契约、快速采纳契约测试** | **– 缺少开箱即用的契约测试特性**：需要自己配置 **与 CI 集成**的逻辑，并**自行组织契约的存放结构** | **+ 简洁的 UI 与核心消费者契约测试特性**，提供了把契约测试接入 CI、并对发布微服务建立信心所需的一切 |

> [!info] 建议复习原书图表：第 391 页 - 表 A.1
> **核心结论**：三者不是"好坏"之分，而是**"你愿意用钱换什么"**的权衡 —— **PactFlow = 花钱买功能与省心（SSO、OpenAPI、开箱即用）**；**自有存储 = 省钱且可嵌进现有安全体系，但功能要自己造**；**开源容器 = 最便宜且够用（核心 CDCT 能力齐全），代价是自己运维、且只有 basic auth**。选型时**先看"是否需要 PDCT / SSO / OpenAPI 支持"**，再看审批与运维成本。

> [!note] 与第 9 章呼应
> 第 9 章 9.2 给出的是**"从零搭建 / Docker Compose / Helm"**三种落地路径，本附录给的是**"SaaS / 自有存储 / 开源"**三种**归属形态**。两者维度不同，不要混为一谈：9.2 讲**怎么装**，A.3 讲**装在哪、谁维护**。

## 附录 B 项目环境搭建（Setting up project requirements for consumer contract testing，p392）

> [!abstract] 附录 B 覆盖什么
> 一份**从零开始的手把手环境搭建指南**，面向**基于消费者的契约测试（Web 应用）**：
> **B.1 安装 Node → B.2 安装 pact-js → B.3 Fork 示例项目（推荐）→ B.4 手动下载项目 → B.5 安装 VS Code**。

### B.1 安装 Node（p392）

- **为什么必须装 Node**：要在**本机跑 Pact** 就得先有 Node —— 一个以**非阻塞（nonblocking）与事件驱动（event-driven）**架构著称的 JavaScript 运行时。
- **定义（原书引用 Node 官方文档）**：Node.js 是一个**开源、跨平台的 JavaScript 运行时环境**（https://nodejs.org/en）。
- **意义**：JS 不再只能跑在浏览器里做客户端脚本，也可以做**服务端脚本**；因为 **Node 是异步的**，任务可**并发执行** —— 不用等一个任务完成才能继续，程序可以在等待异步任务时继续跑别的任务。
- **安装**：到 Download 页（https://nodejs.org/en/download）选对应操作系统的安装包。

```bash
node -v
```

- 应返回你安装的版本 —— **作者写书时是 `18.18.0`**。更高版本应当向后兼容，但为保险需查 pact-js 的最新要求（https://mng.bz/DpOw）。

> [!info] 建议复习原书图表：第 393 页 - 图 B.1
> **核心结论**：Node.js 下载页按操作系统选安装包；**装完第一件事是用 `node -v` 验证**，版本号是本附录后续所有步骤的前提（第 10 章 CI 里也固定用 `node-version: 18`）。

### B.2 安装 pact-js（p394）

**npm 心智模型（原书比喻）**：npm = 一个**大超市**，每个 package = 货架上的一件商品，有**唯一名称与条形码**；找到后加进购物车结账，等价于：

```bash
npm install "PACKAGE_NAME"
```

**第一步：先有"购物车"（项目目录）**

```bash
mkdir pact-js-project
cd pact-js-project
```

**第二步：初始化 npm**

```bash
npm init -y
```

生成的 `package.json` 类似：

```json
{
  "name": "pact-js-project",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC"
}
```

**第三步：安装 pact-js（固定版本）**

```bash
npm install --save-dev @pact-foundation/pact@12.1.0
```

- 装到 **devDependencies**。
- **为什么钉版本**：保证书中的代码演示**不会因为 Pact 未来引入破坏性变更而失效**。
- `package.json` 增加：

```json
"devDependencies": {
   "@pact-foundation/pact": "^12.1.0"
}
```

- 想装最新版：

```bash
npm install --save-dev @pact-foundation/pact@latest
```

> [!note] 关键版本号 ↔ 规格版本
> 全书用的是 **`@pact-foundation/pact@12.1.0`**，这正是第 4 章提到 **pact-js 12.1.0 起默认 `pactSpecification 3.0.0`** 的版本节点。复习时把"**库版本**"和"**Pact Specification 版本**"两件事绑定记忆。
>
> 若你**已有项目**，只需 `npm install` pact-js，**不必** `npm init`。

### B.3 Fork 示例项目（推荐方式，p395）

前置条件：

1. **安装 Git**（https://git-scm.com/downloads），验证：`git -v`
2. **有 GitHub 账号**（https://github.com/signup）

**操作路径**：

1. 打开 **https://github.com/mdcruz/pact-js-example**，点击 **Fork**
2. 在新建 fork 页面**保持所有字段默认**，**Owner 应为你的 GitHub 账号名**
3. 点 **Create Fork**
4. 点 **Code** 按钮，可用 **HTTPS** 或 **SSH** 克隆（SSH 步骤见 GitHub 文档 https://mng.bz/lrN8）

```bash
git clone https://github.com/mdcruz/pact-js-example.git
```

5. 安装项目自带的全部依赖：

```bash
npm install
```

> [!info] 建议复习原书图表：第 396-398 页 - 图 B.2 / B.3 / B.4
> **核心结论**：Fork → Create Fork → Code → 复制 URL → `git clone` → `npm install`。**推荐 Fork 而不是下载**，因为下载会**丢失源码版本控制，你的改动不会被跟踪**。

### B.4 手动下载项目（p399）

- **不推荐原因**：**丢失 source control，改动不被跟踪**；作者仍推荐 Fork + Clone。
- 若坚持手动下载：访问 https://github.com/mdcruz/pact-js-example/，**切换到 `Setup-Contract-Tests-Consumer` 分支**（通过 Branches 列表切换）。
- 然后 **Code → Download ZIP**，解压到任意目录，再执行：

```bash
npm install
```

> [!info] 建议复习原书图表：第 400 页 - 图 B.5（切分支）/ 第 403 页 - 图 B.6（Download ZIP）
> **核心结论（极易踩坑）**：**必须切到 `Setup-Contract-Tests-Consumer` 分支** —— 该分支才包含**供你动手搭建契约测试的应用代码**；**`main` 分支已经包含完整的契约测试成品**（等于直接给你答案）。跟书做练习却发现自己"没事可做"，八成是在 `main` 分支上。

### B.5 安装 Visual Studio Code（p403）

- 若机器上还没有可视化文本编辑器，可免费下载 **VS Code**（https://code.visualstudio.com/），按操作系统跟随安装指引。
- VS Code 是 **Microsoft 的免费代码编辑器**；你也可以自由使用 **Sublime Text** 或 **Atom**。
- **唯一硬性要求**：用**你自己顺手的**编辑器。

> [!info] 建议复习原书图表：第 404 页 - 图 B.7
> **核心结论**：VS Code 下载页按 OS 选择安装包；**编辑器不是技术约束**，附录只是给没有编辑器的读者兜底。

## 附录 C 章节练习答案（Answers to chapter exercises，p405）

> [!abstract] 附录 C 覆盖什么
> 本书各章练习的**参考实现答案**：**C.1（第 5 章）/ C.2（第 6 章）/ C.3（第 7 章）/ C.4（第 10 章）**。全部代码**原样保留**，便于与自己做的结果逐行对照。

### C.1 第 5 章练习答案（p406）

加到 `consumer-mobile/app/src/test/java/com/example/movie/MoviesApiPactTest.kt`：

```kotlin
  @Pact(provider = "MoviesAPI", consumer = "MoviesAndroidApp")
  fun addMoviePact(builder: PactDslWithProvider): V4Pact {
      val requestBody: DslPart = PactDslJsonBody()
       .stringType("name")
       .integerType("year", 2004)
   val responseBody: DslPart = PactDslJsonBody()
       .integerType("id", 100)
       .stringType("name", "Shaun of the Dead")
       .integerType("year", 2004)
   return builder
       .given("movie doesn't exist")
       .uponReceiving("a request to add a movie")
       .path("/movies")
       .method("POST")
       .headers(mapOf("Content-type" to "application/json"))
       .body(requestBody)
       .willRespondWith()
       .status(200)
       .headers(mapOf("Content-type" to "application/json"))
       .body(responseBody)
       .toPact(V4Pact::class.java)
  }
  @Test
  @PactTestFor(providerName="MoviesAPI",
  pactMethod = "addMoviePact",
  providerType = ProviderType.SYNCH)
  fun `should add movie`(mockServer: MockServer) {
       var client = MovieClient(mockServer.getUrl())
    val add = Add("Shaun of the Dead", 2004)
    val response = runBlocking { client.addMovie(add)}
    assertEquals(response.name, "Shaun of the Dead")
  }
```

> [!tip] 这段代码值得记住的 5 个点
> 1. **POST 场景必须带 `given("movie doesn't exist")`** —— 用 provider state 保证"不冲突"的前置条件。
> 2. **请求体用 `stringType` / `integerType`**（类型匹配），避免把 `2004` 这类字面值写死进契约。
> 3. **双向都要带 `Content-type: application/json`** header。
> 4. **`.toPact(V4Pact::class.java)`** —— 第 5 章 pact-jvm 4.3.15 对应 **Pact Specification V4**。
> 5. 测试侧 `providerType = ProviderType.SYNCH` 表示**同步 HTTP**（区别于第 8 章的消息契约）。

### C.2 第 6 章练习答案（p407）

**加到 `consumer-web/consumer-contract.spec.js`（加粗部分即需新增代码）：**

```javascript
const path = require('path');
const { addNewMovie, 
        deleteMovie, 
        fetchMovies, 
        fetchSingleMovie } = require('./consumer');
const { PactV3, MatchersV3 } = require('@pact-foundation/pact');
const {
  eachLike,
  integer,
  string,
} = MatchersV3;
const provider = new PactV3({
  dir: path.resolve(process.cwd(), 'pacts'),
  consumer: 'WebConsumer',
  provider: 'MoviesAPI',
});
const EXPECTED_BODY = { id: 1, name: "My movie", year: 1999 };
describe('Movies Service', () => {
  describe('When a GET request is made to /movies', () => {
    test('it should return all movies', async () => {
      provider
        .uponReceiving('a request to all movies')
        .withRequest({
          method: 'GET',
          path: '/movies',
        })
        .willRespondWith({
          status: 200,
          body: eachLike(EXPECTED_BODY),
        });
      await provider.executeTest(async mockProvider => {
        const movies = await fetchMovies(mockProvider.url);
        expect(movies[0]).toEqual(EXPECTED_BODY);
      });
    });
  });
  describe('When a GET request is made to a specific movie ID', () => {
    test('it should return a specific movie', async () => {
      const testId = 100;
      EXPECTED_BODY.id = testId;
      provider
        .given('Has a movie with specific ID', { id: testId })
        .uponReceiving('a request to a specific movie')
        .withRequest({
          method: 'GET',
          path: `/movie/${testId}`,
        })
        .willRespondWith({
          status: 200,
          body: {
            id: integer(testId),
            name: string(EXPECTED_BODY.name),
            year: integer(EXPECTED_BODY.year),
          }
        });
      await provider.executeTest(async mockProvider => {
        const movies = await fetchSingleMovie(mockProvider.url, testId);
        expect(movies).toEqual(EXPECTED_BODY);
      });
    });
  });
  describe('When a POST request is made to /movies', () => {
    test('it should add a new movie', async () => {
      const name = 'Harry Potter and the Philosopher\'s Stone';
      const year = 2001;
      EXPECTED_BODY.name = name;
      EXPECTED_BODY.year = year;
      provider
        .uponReceiving('a request to add a new movie')
        .withRequest({
          method: 'POST',
          body: {
            name,
            year,
          },
          path: '/movies',
        })
        .willRespondWith({
          status: 200,
          body: {
            id: integer(EXPECTED_BODY.id),
            name,
            year,
          }
        });
      await provider.executeTest(async mockProvider => {
        const movies = await addNewMovie(mockProvider.url, name, year);
        expect(movies).toEqual(EXPECTED_BODY);
      });
    });
    test('it should not add a movie that exists already', async () => {
      const name = 'Harry Potter and the Philosopher\'s Stone';
      const year = 2001;
      EXPECTED_BODY.name = name;
      EXPECTED_BODY.year = year;
      provider
        .given('an existing movie exists', { EXPECTED_BODY })
        .uponReceiving('a request to add an existing movie')
        .withRequest({
          method: 'POST',
          body: {
            name,
            year,
          },
          path: '/movies',
        })
        .willRespondWith({
          status: 409,
          body: {
            error: string(`Movie ${name} already exists`)
          }
        });
      await provider.executeTest(async mockProvider => {
        const movies = await addNewMovie(mockProvider.url, name, year);
        expect(movies.error).toEqual(`Movie ${name} already exists`);
      });
    });
  });
  describe('When a DELETE request is made to /movies', () => {
    test('it should throw an error if movie to delete does not exist', async () => 
{
      const testId = 643256;
      provider
        .uponReceiving('a request to delete a movie that does not exists')
        .withRequest({
          method: 'DELETE',
          path: `/movie/${testId}`,
        })
        .willRespondWith({
          status: 404,
          body: {
            error: string(`Movie ${testId} not found`)
          }
        });
      await provider.executeTest(async mockProvider => {
        const movies = await deleteMovie(mockProvider.url, testId);
        expect(movies.error).toEqual(`Movie ${testId} not found`);
      });
    });
    test('it should delete an existing movie successfully', async () => {
      const testId = 100;
      EXPECTED_BODY.id = testId;
      provider
        .given('there is a movie with specific ID', { id: testId })
        .uponReceiving('a request to delete a movie that exists')
        .withRequest({
          method: 'DELETE',
          path: `/movie/${testId}`,
        })
        .willRespondWith({
          status: 200,
          body: {
            message: string(`Movie ${testId} has been deleted`)
          }
        });
      await provider.executeTest(async mockProvider => {
        const movies = await deleteMovie(mockProvider.url, testId);
        expect(movies.message).toEqual(`Movie ${testId} has been deleted`);
      });
    });
  });
});
```

**加到 `provider/provider-contract.spec.js`：**

```javascript
const { Verifier } = require('@pact-foundation/pact');
const { importData, movies, server } = require('./provider')
const port = '3001';
const app = server.listen(port, () => 
console.log(`Listening on port ${port}...`));
importData();
const options = {
  provider: 'MoviesAPI',
  providerBaseUrl: `http://localhost:${port}`,
  pactBrokerUrl: process.env.PACT_BROKER_BASE_URL,
  pactBrokerToken: process.env.PACT_BROKER_TOKEN,
  providerVersion: '1.0.0',
  publishVerificationResult: true,
  consumerVersionTags: ['main'],
  stateHandlers: {
    'Has a movie with specific ID': (parameters) => {
      movies.getFirstMovie().id = parameters.id;
      return Promise.resolve({ 
        description: `Movie with ID ${parameters.id} added!` 
      });
    },
    'an existing movie exists': (parameters) => {
      movies.insertMovie(parameters);
      return Promise.resolve({ 
        description: `Movie with ID ${parameters.id} added!` 
               });
    },
  }
};
const verifier = new Verifier(options);
describe('Pact Verification', () => {
  test('should validate the expectations of movie-consumer', () => {
    return verifier
      .verifyProvider()
      .then(output => {
        console.log('Pact Verification Complete!');
        console.log('Result:', output);
        app.close();
      })
  });
});
```

> [!warning] 官方答案自身存在两处不一致（p410-411）
> 1. **provider state 命名不统一**：GET 用 `'Has a movie with specific ID'`，DELETE 用 `'there is a movie with specific ID'` —— **两条语义几乎相同却写成两个名字**；而下方官方给出的 `stateHandlers` **只实现了 `'Has a movie with specific ID'` 与 `'an existing movie exists'`，没有 `'there is a movie with specific ID'`**。按第 6 章"消费者 `.given()` 与提供者 `stateHandlers` 名称必须一一对应"的规则，**DELETE 成功场景会缺少状态处理**。这是原书答案的**缺口**，照抄时记得补上同名 handler（或统一命名）。
> 2. **参数结构不一致**：`'Has a movie with specific ID'` 传 `{ id: testId }`，而 `'an existing movie exists'` 传 `{ EXPECTED_BODY }`（**简写属性名，实际键名是 `EXPECTED_BODY`**，等价于 `{ EXPECTED_BODY: EXPECTED_BODY }`）。后者在 handler 里却用 `parameters.id` 取 id —— **键名与取值不匹配**。

> [!tip] 答案里可直接迁移的写法
> - **错误场景也要写契约**：`409`（已存在）、`404`（不存在）都要进契约，配合 `string()` 匹配错误文案模板。
> - **`EXPECTED_BODY` 复用 + 就地改字段**：同一份期望体在多个场景里改 `id`/`name`/`year`，避免重复定义。
> - **verifier 用 `app.close()` 收尾**：在 `verifyProvider().then()` 里关闭 server，防止 jest 挂住（第 6 章还用了 `--testTimeout=20000`）。

### C.3 第 7 章练习答案（p412）

加到 `graphql/consumer/graphql-client-contract.spec.js`：

```javascript
const path = require('path');
const { getMovies, getMovieById } = require('./graphql-client.js')
const { Pact, 
        GraphQLInteraction, 
        Matchers } = require('@pact-foundation/pact');
const {
  eachLike,
  integer,
  string,
} = Matchers;
const provider = new Pact({
  port: 4000,
  dir: path.resolve(process.cwd(), 'pacts'),
  consumer: 'GraphQLConsumer',
  provider: 'GraphQLProvider',
});
const EXPECTED_BODY = { id: 1, name: "My GraphQL movie", year: 1999 };
describe('GraphQL example', () => {
  // Set up the provider
  beforeAll(() => provider.setup());
  // Generate contract when all tests done
  afterAll(() => provider.finalize());
  // Verify the consumer expectations
  afterEach(() => provider.verify());
  describe('When a query to list all movies on /graphql is made', () => {
    beforeAll(() => {
      const graphqlQuery = new GraphQLInteraction()
        .uponReceiving('a movies request')
        .withQuery(
          `
          query MoviesQuery {
            movies {
              id
              name
              year
            }
          }
        `
        )
        .withOperation('MoviesQuery')
        .withVariables({})
        .withRequest({
          method: 'POST',
          path: '/graphql',
        })
        .willRespondWith({
          status: 200,
          headers: {
            'Content-Type': 'application/json; charset=utf-8',
          },
          body: {
            data: {
              movies: eachLike(EXPECTED_BODY),
            },
          },
        });
      return provider.addInteraction(graphqlQuery);
    })
    test('returns the correct response', async () => {
      const response = await getMovies();
      expect(response.movies[0]).toEqual(EXPECTED_BODY);
    });
  });
  describe('When a query to list a single movie on /graphql is made', () => {
    beforeAll(() => {
      const graphqlQuery = new GraphQLInteraction()
        .uponReceiving('a single movie request')
        .withQuery(
          `
          query MovieQuery($movieId: Int!) {
            movie(movieId: $movieId) {
              id
              name
              year
            }
          }
        `
        )
        .withOperation('MovieQuery')
        .withVariables({ movieId: 1 })
        .withRequest({
          method: 'POST',
          path: '/graphql',
        })
        .willRespondWith({
          status: 200,
          headers: {
            'Content-Type': 'application/json; charset=utf-8',
          },
          body: {
            data: {
              movie: {
                id: integer(EXPECTED_BODY.id),
                name: string(EXPECTED_BODY.name),
                year: integer(EXPECTED_BODY.year)
              },
            },
          },
        });
      return provider.addInteraction(graphqlQuery);
    })
    test('returns the correct response', async () => {
      const response = await getMovieById(1);
      expect(response.movie).toEqual(EXPECTED_BODY);
    });
  });
});
```

> [!note] 与第 7 章正文一致的三个约束
> 1. **GraphQL 用的是 `new Pact(...)` + `GraphQLInteraction`（V2 风格）**，**不是** `PactV3` —— 与第 4/6 章的 Web 示例写法不同。
> 2. **matchers 从 `Matchers` 取**（`eachLike/integer/string`），而 PactV3 示例是从 **`MatchersV3`** 取。
> 3. **生命周期三件套**：`beforeAll(provider.setup())` / `afterAll(provider.finalize())` / `afterEach(provider.verify())`，并用 **`provider.addInteraction()`** 显式注册交互（V3 的 `executeTest` 会自动注册，这里不能省）。

### C.4 第 10 章练习答案（p415）

**加到 `.github/workflows/contract-test-sample.yml`：**

```yaml
name: Run contract tests
on: push
env:
  PACT_BROKER_BASE_URL: ${{ secrets.PACT_BROKER_BASE_URL }}
  PACT_BROKER_TOKEN: ${{ secrets.PACT_BROKER_TOKEN }}
  GITHUB_SHA: ${{ github.sha }}
  GITHUB_BRANCH: ${{ github.ref_name }}
jobs:
  contract-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 18
      - name: Install dependencies
        run: npm i
      - name: Run web consumer contract tests
        run: npm run test:web:consumer
      - name: Run graphql consumer contract tests
        run: npm run test:graphql:consumer
      - name: Publish contract to Pactflow
        run: npm run publish:pact
      - name: Run provider contract tests
        run: npm run test:provider
      - name: Run graphql provider contract tests
        run: npm run test:graphql:provider
      - name: Can I deploy provider?
        run: npm run can:i:deploy:provider
      - name: Can I deploy GraphQL provider?
        run: npm run can:i:deploy:graphql:provider
      - name: Record provider deployment
        run: npm run record:provider:deployment
      - name: Record GraphQL provider deployment
        run: npm run record:graphql:provider:deployment
      - name: Can I deploy web consumer?
        run: npm run can:i:deploy:consumer
      - name: Can I deploy GraphQL consumer?
        run: npm run can:i:deploy:graphql:consumer
      - name: Record web consumer deployment
        run: npm run record:web:consumer:deployment
      - name: Record GraphQL consumer deployment
        run: npm run record:graphql:consumer:deployment
```

**加到 `graphql/provider/graphql-server-contract.spec.js`：**

```javascript
const { Verifier } = require('@pact-foundation/pact');
const options = {
  provider: 'GraphQLProvider',
  providerBaseUrl: `http://localhost:4000/graphql`,
  pactBrokerUrl: process.env.PACT_BROKER_BASE_URL,
  pactBrokerToken: process.env.PACT_BROKER_TOKEN,
  providerVersion: process.env.GITHUB_SHA,
  publishVerificationResult: true,
  providerVersionBranch: process.env.GITHUB_BRANCH,
  consumerVersionSelectors: [
    { mainBranch: true },
    { matchingBranch: true },
    { deployedOrReleased: true }
  ],
};
const verifier = new Verifier(options);
describe('Pact Verification', () => {
  test('should validate the expectations of GraphQLConsumer', () => {
    return verifier
      .verifyProvider()
      .then(output => {
        console.log('Pact Verification Complete!');
        console.log('Result:', output);
      });
  });
});
```

**加到 `package.json`：**

```json
...
"scripts": {
    "test:web:consumer": "jest consumer-web/consumer-contract.spec.js",
    "can:i:deploy:consumer": "pact-broker can-i-deploy –pacticipant 
    WebConsumer --version=$GITHUB_SHA --to-environment production",
    "record:web:consumer:deployment": "pact-broker record-deployment 
    --pacticipant WebConsumer --version $GITHUB_SHA 
    --environment production",
    "publish:pact": "pact-broker publish ./pacts 
    --consumer-app-version=$GITHUB_SHA --branch=$GITHUB_BRANCH 
    --broker-base-url=$PACT_BROKER_BASE_URL 
    --broker-token=$PACT_BROKER_TOKEN",
    "start:provider": "cross-env PORT=3001 node 
    provider/provider-service.js",
    "test:provider": "jest provider/provider-contract.spec.js 
    --testTimeout=20000 --forceExit",
    "can:i:deploy:provider": "pact-broker can-i-deploy 
    --pacticipant MoviesAPI --version=$GITHUB_SHA 
    --to-environment production",
    "record:provider:deployment": "pact-broker record-deployment 
    --pacticipant MoviesAPI --version $GITHUB_SHA 
    --environment production",
    "start:graphql:server": "npm run start:provider 
    & node graphql/provider/graphql-server.js",
    "test:graphql:consumer": "jest 
    graphql/consumer/graphql-client-contract.spec.js",
    "can:i:deploy:graphql:consumer": "pact-broker can-i-deploy 
    --pacticipant GraphQLConsumer --version=$GITHUB_SHA 
    --to-environment production",
    "record:graphql:consumer:deployment": "pact-broker 
    record-deployment --pacticipant GraphQLConsumer --version $GITHUB_SHA 
    --environment production",
    "test:graphql:provider": "npm run start:graphql:server 
    & jest graphql/provider/graphql-server-contract.spec.js 
    --testTimeout=20000",
    "can:i:deploy:graphql:provider": "pact-broker can-i-deploy 
    --pacticipant GraphQLProvider --version=$GITHUB_SHA 
    --to-environment production",
    "record:graphql:provider:deployment": "pact-broker record-deployment 
    --pacticipant GraphQLProvider --version $GITHUB_SHA 
    --environment production",
    "start:kafka": "docker compose -f ./events/kafka-cluster.yml up -d",
    "produce:kafka:message": "node events/event-producer/index.js",
    "consume:kafka:message": "node events/consumer-event/server.js",
    "test:event:consumer": "jest 
    ./events/consumer-event/src/movies/movie.handler.pact.test.js",
    "test:event:producer": "jest --testTimeout 30000 
    ./events/event-producer/src/movie.event.pact.test.js"
  },
...
```

> [!warning] 抄这段 `package.json` 前必须修的 3 个排版/一致性问题（p417）
> 1. **`can:i:deploy:consumer` 里用的是 `–pacticipant`（一个 en dash `–`，不是两个连字符 `--`）**，其他脚本都是 `--pacticipant`。这是**排版/字符问题**，原样复制会直接报参数错误，**实际使用时必须改成 `--pacticipant`**。
> 2. **`--version` 的写法两种都有**：`can-i-deploy` 用 **`--version=$GITHUB_SHA`**（等号），`record-deployment` 用 **`--version $GITHUB_SHA`**（空格）。pact-broker CLI 两种写法通常都能解析，但**同一份配置里混用容易误导**，建议统一。
> 3. **所有脚本因排版被换行截断**（如 `"start:provider": "cross-env PORT=3001 node \n provider/provider-service.js"`）。放进真实 `package.json` 时**必须还原成单行**，否则会变成含换行的命令。

> [!tip] C.4 揭示的完整 CI 编排顺序（可作为模板背下来）
> `npm i` → **消费者契约测试**（web / graphql）→ **发布契约** `publish:pact` → **提供者验证**（provider / graphql provider）→ **`can-i-deploy` 门禁** → **`record-deployment` 记录部署** → **消费者侧 `can-i-deploy`** → **消费者 `record-deployment`**。
> **顺序不可颠倒的两条铁律**：① **先发布契约，再跑提供者验证**（否则验证拉不到契约）；② **先 `can-i-deploy` 再 `record-deployment`**（门禁通过才允许登记部署）。

> [!note] 脚本命名口径（与第 10 章正文对照）
> 本答案中出现 **`record:web:consumer:deployment`** 与 **`record:provider:deployment`** 两种命名；第 10 章正文曾出现 `record:web:provider:deployment` 的说法。真实仓库中的脚本名以 `package.json` 为准，命名不统一是全书的一个小瑕疵。

## 附录：原书索引（未展开）

- 原书第 418 页起为 **Index（字母序条目索引）**，内容为 `Amazon S3`、`afterAll block`、`asynchronousBodyHandler function`、`Android consumer contract generation`、`ApolloServer class`、`body method` 等**词条 → 页码**的查找表，**不含新的知识增量**，故**不展开**。

## 复习检查清单

> [!tip] 用法
> 遮住答案自问自答；**答不上来就回跳括号里的页码**。全部能口述出来，才算把这本书真正读透了。

### 概念与定位（第 1-3 章）

1. **为什么集成测试在微服务下会失效？** 三个具体症状是什么（p27-46）
2. **契约测试的准确定义**：它验证的是什么、不验证的是什么？为什么说它**不能替代功能测试**（p47-84）
3. **契约测试 在 **测试金字塔** 中的位置**：它填补了哪一层塌陷？与单元测试、集成测试、**E2E测试** 的边界如何切分
4. **消费者驱动契约测试（CDCT）的完整生命周期 5 步是什么？** 每一步谁负责、产出什么（p85-117）
5. **提供者驱动契约测试（PDCT / 双向契约测试）的 5 步是什么？** 与 CDCT 的**根本差别**在哪（谁拥有契约）（p85-117、p341-365）
6. **契约测试的收益与挑战**各 4-5 条，能对着团队讲出来（p85-117）
7. **契约测试与 [[TDD]] 的关系**：为什么说契约测试是"接口层的 TDD"

### Pact 机制（第 3-6 章）

8. **一份 pact 契约文件包含哪些顶层字段？** `consumer / provider / interactions / metadata` 各自作用（p85-117、p152-174）
9. **matchingRules 与 generators 的区别**：`match: type` / `match: integer` / `min: 1` / `combine: AND` 分别解决什么问题？`RandomInt` / `RandomString` 在哪生效
10. **松匹配（loose matcher）清单**：`like` `eachLike` `integer` `string` `integerType` `stringType` `date` `ipAddress` `matchPath` `matchHeader` `matchQuery` —— 各自用在请求/响应/路径/头/查询串的哪一处
11. **provider state 的作用与实现**：消费者侧 `.given(name, params)` 与提供者侧 `stateHandlers[name]` **必须同名**；参数如何传、如何用于数据准备（p175-201）
12. **verifier 的完整配置项**：`providerBaseUrl` / `pactBrokerUrl` / `pactBrokerToken` / `providerVersion` / `providerVersionBranch` / `consumerVersionTags` / `consumerVersionSelectors` / `stateHandlers` —— 每个是干什么的
13. **`pactUrls` 与 `pactBrokerUrl` 的区别**：本地文件校验 vs 从 broker 拉取，各自适用什么场景
14. **Pact Specification 版本差异**：V2 / V3 / V4 分别对应哪些 DSL（`Pact` vs `PactV3` vs `V4Pact`），pact-js 12.1.0 与 pact-jvm 4.3.15 各产出哪个版本

### 多场景落地（第 4-8 章）

15. **Web 应用（pact-js）**：从 `consumer.js` 到 `consumer-contract.spec.js` 到生成契约到 `publish:pact` 的**完整 6 步**
16. **移动端（pact-jvm / Kotlin）**：`@Pact` 方法签名、`PactDslWithProvider`、`@PactTestFor(providerType = ProviderType.SYNCH)`、`MockServer.getUrl()` 怎么写
17. **[[GraphQL]] 契约测试为什么还需要存在？**（有 schema 不等于有契约）它用的是 `GraphQLInteraction` + `withQuery/withOperation/withVariables`，且**停在 V2 DSL**（p202-234）
18. **事件驱动 / 消息契约**：消费者是 subscriber、提供者是 producer 的**角色反转**；`MessageConsumerPact` + `asynchronousBodyHandler` 与 `MessageProviderPact` + `providerWithMetadata` 的写法（p235-262）
19. **消息契约文件**与 HTTP 契约文件的结构差异（无 request/response，只有 contents + metadata）

### Broker 与 CI（第 9-10 章）

20. **Pact Broker 解决什么问题？** 网络图里有哪些角色（p263-295）
21. **matrix（矩阵）是什么**，4 种验证状态分别怎么产生、怎么看
22. **PactFlow 的三种用户角色与两种 token**（Read/Write vs Read Only）如何分配
23. **本地 broker 三种搭建路径**：docker-compose / Helm / **PactFlow** SaaS，各自命令（p263-295）
24. **CI 中的版本策略**：为什么用 `$GITHUB_SHA` 而不是语义化版本号？`GITHUB_BRANCH` / `${{ github.ref_name }}` 用在哪
25. **`consumerVersionSelectors` 三件套**：`mainBranch` / `matchingBranch` / `deployedOrReleased` 各自拉取哪批契约
26. **`create-environment` / `record-deployment` / `record-release` 的区别**（后者会把旧版本标记为 undeployed）（p296-340）
27. **`can-i-deploy` 的输出含义**：成功/失败/"No relationships" 分别意味着什么？`--retry-while-unknown=10` 为什么要加
28. **Webhook 触发机制**：事件名 `contract_requiring_verification_published`、如何配置 URL/headers/body、`repository_dispatch` 如何把两条流水线串起来
29. **完整 CI 编排顺序**（可默写）：消费者测试 → 发布契约 → 提供者验证 → can-i-deploy → record-deployment

### 迁移与反模式（第 11-12 章）

30. **PDCT 的三种缺点**，特别是**"false confidence（虚假信心）"**是怎么产生的（p341-365）
31. **BYO tools 思路**：Cypress adapter / WireMock 各自如何生成契约；Postman+Newman / Dredd 如何产出**提供者侧契约**
32. **`pactflow publish-provider-contract` 做什么**，与 `pact-broker publish` 的区别
33. **哪些集成测试值得迁移成契约测试？** 判定标准（验证数据结构 / 状态码 / 类型而非具体值 / 含错误场景）（p366-384）
34. **E2E 测试的拆分法**：mock 留在 E2E，**用契约测试去验证这些 mock 的正确性**
35. **常见反模式清单**：在契约里断言具体值、provider state 命名不统一、把契约当 schema 全量校验、跳过 can-i-deploy 直接部署、契约与代码分离（**Postman** collections / **Spring Cloud Contract** 放在提供者仓库）

> [!warning] 全书 11 处原书不一致/笔误（复习时对照，别被带偏）
> 1. p72-73：说 can-i-deploy / webhooks / 版本化在"第 8 章" → 实为**第 10 章**
> 2. p117 第 3 章 Summary：把 CDCT 写成 PDCT；并称"Pact 用于实现 PDCT"（PDCT 是 PactFlow 特性）
> 3. p118-151 `consumer.js`：`.cath(...)` → 应为 `.catch`
> 4. p152-174：pactSpecification **4.0** vs 第 4 章 **3.0.0**（版本差异，非矛盾）
> 5. p168：listing 引用编号疑误
> 6. p175-201：provider state 名 `'a movie with specific ID'` vs `'Has a movie with specific ID'` vs 附录 C 的 `'there is a movie with specific ID'`
> 7. p175-201：消费者名 `movies-android-app` vs `MoviesAndroidApp`；脚本名 `test:consumer`/`publish:contract` vs `test:web:consumer`/`publish:pact`
> 8. p235-262：[[Kafka]] 端口 `9092`（消费者侧） vs `29092`（producer / docker-compose）；`PACT_BROKER_URL` vs `PACT_BROKER_BASE_URL`
> 9. p263-295：本地 CLI 发布图示称"无需认证"，但 broker 配了 basic auth
> 10. p296-340：`create-webhook` 命令里的 `[CA]` 残留与 URL 断行；`record:web:provider:deployment` 命名不一致
> 11. p385-391 与 p417：免费额度 "five contracts"/"five free integrations" vs "2 个契约"；`–pacticipant` en dash；Postman 报告文件名 `postman-report.md` vs `newman-report.json`

## 相关笔记

- **消费者驱动契约测试** —— 全书主干：契约由消费者拥有、由消费者代码生成
- **提供者驱动契约测试** —— 第 11 章 PDCT / 双向契约测试，PactFlow 专属能力
- **契约测试** —— 与集成测试、E2E 的边界与取舍（第 2、12 章）
- **Pact** —— 契约测试框架本体，Ruby 核心 + 多语言绑定
- **Pact Specification** —— V2 / V3 / V4 规格与 DSL 对应关系
- **Pact Broker** —— 契约存储、版本化、标签、Webhook、matrix 的中枢
- **PactFlow** —— Pact Broker 的 SaaS 形态，SSO + PDCT + OpenAPI 支持
- **can-i-deploy** —— 部署门禁命令，CI 中的最后一道闸
- **Webhook** —— `contract_requiring_verification_published` 与跨流水线触发
- **Provider State** —— 提供者侧数据准备，消费者 `.given()` 与之同名对应
- **匹配器** —— `like` / `eachLike` / `integer` / `string` / `matchPath` 等松匹配规则
- **消息契约** —— 事件驱动架构下的 Pact（第 8 章，[[Kafka]]）
- [[GraphQL]] —— 第 7 章 `GraphQLInteraction` 与 V2 DSL
- [[Kafka]] —— 第 8 章事件驱动示例的底层传输
- **测试金字塔** —— 契约测试所处的层级定位
- [[TDD]] —— 契约测试作为"接口层 TDD"的方法论渊源
- **集成测试** —— 第 12 章迁移对象与判定标准
- **E2E测试** —— 第 12 章：mock 留 E2E、mock 的正确性交给契约测试
- **CI/CD** —— 第 10 章 GitHub Actions / CircleCI 全流程编排
- **GitHub Actions** —— `${{ github.sha }}` / `${{ github.ref_name }}` / secrets 的实际用法
- [[OpenAPI]] —— PDCT 的提供者侧契约来源（第 11 章 Dredd / 第 12 章）
- **JSON Schema** —— 附录 A.2.1，与契约测试的 PROS/CONS 对照
- **Spring Cloud Contract** —— JVM CDC 方案，缺点：契约放在提供者仓库
- **Postman** —— 既能做 CDCT collection，也能做 PDCT 的提供者契约来源
- **Docker Compose** —— 本地 Pact Broker 与 Kafka 集群的起法（第 8、9 章）
- [[微服务]] —— 契约测试要解决的问题域：分布式集成的验证成本
