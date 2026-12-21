---
title: 整洁架构（Clean Architecture）基础
order: 5
---

# 整洁架构（Clean Architecture）基础

**整洁架构（Clean Architecture）** 是 Robert C. Martin 的分法：代码收成**同心环**，只定一条规则：**源码依赖朝内**。内环不认识外环。稳定的业务规则坐在中心，数据库、界面、第三方库待在边上；换掉边上的细节时，中心不用跟着改。

## 它要解决的问题

应用会在这些情况下烂掉：

- 业务规则去引用 Entity Framework、HTTP 或界面框架
- 每个测试用例都要数据库和文件系统
- 把 Markdig 换成另一套 Markdown 引擎时，用例也得改写
- 随手写的 `using` 把基础设施漏进领域逻辑

整洁架构画一条边界：**领域和用例在中心**，**细节在边缘**。

## 依赖规则

```mermaid
flowchart TB
    subgraph outer [外环 - 框架与驱动]
        WEB[Web / 命令行 / 界面]
        DB[(数据库 / 文件系统)]
        FW[第三方库]
    end
    subgraph middle [应用 / 用例]
        UC[用例编排]
    end
    subgraph inner [企业级 / 领域]
        ENT[实体与业务规则]
        PORTS[端口接口]
    end
    WEB --> UC
    UC --> ENT
    UC --> PORTS
    DB -.->|实现| PORTS
    FW -.->|实现| PORTS
```

**箭头是编译期依赖。** `MDWeb.Application` 引用的是 `MDWeb.Core` 的接口——从不引用 Markdig 的类型。

## 每一环里有什么

| 环 | 里面放什么 | MDWeb 里的例子 |
|------|----------|-------------------|
| **实体** | 企业范围内的业务对象 | `SiteConfiguration`、`MarkdownPage`、`ContentFolder` |
| **用例** | 跟这个应用有关的规则 | `SiteGenerator`、`RenderMarkdownStep`、管道 |
| **接口适配器** | 控制器、呈现器、网关 | `MarkdigMarkdownRenderer` 实现 `IMarkdownRenderer` |
| **框架与驱动** | 数据库、Web 框架、文件系统 | Markdig、Scriban、PuppeteerSharp、`FileSystemContentReader` |

落到 .NET 项目上，常常对应成：

```
MyApp.Core           → 实体 + 端口接口（最内层）
MyApp.Application    → 用例
MyApp.Infrastructure → 适配器
MyApp.Web / .Cli     → 组合根 + 表现层
```

## 端口与适配器（六边形的看法）

整洁架构和 **端口与适配器**（Alistair Cockburn）是对齐的。端口是应用声明自己需要的能力，适配器是某一种技术把这个能力做出来：

- **端口**——应用需要的接口（`IContentReader`、`IQueryExecutor`）
- **适配器**——跟具体技术绑在一起的实现（`FileSystemContentReader`、`DefaultQueryExecutor`）

应用层喊的是：*“我需要从某处读到内容”*——而不是*“用 `Directory.GetFiles` 去读文件”*。

## 组合根

外层外壳把接口**接到**实现上：

```csharp
services.AddMDWebApplication();
services.AddMDWebInfrastructure(themeDir);
```

只有 `Program.cs`（或者被它调用的 `DependencyInjection.cs`）才应该在 `MarkdigMarkdownRenderer` 和 `WeChatMarkdownRenderer` 之间做选择。内层通过构造函数注入拿到的是 `IMarkdownRenderer`。

**CubelythicDbEngine.CreateDefault()** 是另一个组合根——工厂方法把目录、池、编译器、执行器装到一起。

## 什么归 Core，什么归 Application，什么归 Infrastructure

| 问自己 | 若是，就放在 |
|----------|----------|
| 它是不依赖界面 / 数据库的业务规则吗？ | Core（实体）或 Application（用例） |
| 它是用例需要的接口吗？ | Core 里的抽象 |
| 它会调用 Markdig、SQL、HTTP、Avalonia 吗？ | Infrastructure 或表现层 |
| 它编排步骤，但并不认识 Markdig 吗？ | Application |

### MDWeb 的例子

**Core**——`IGenerationStep`、`IMarkdownRenderer`、`ContentNode` 树模型

**Application**——`SiteGenerationPipeline`、`RenderMarkdownStep`（调用 `IMarkdownRenderer`，不调用 Markdig）

**Infrastructure**——`MarkdigMarkdownRenderer`、`FileSystemContentReader`

**Cli**——解析参数，建出 `SiteConfiguration`，跑生成器

## 兄弟层

严格的整洁架构常常让 **Application** 和 **Infrastructure** 做兄弟，而不是父子：

```
Cli → Application → Core
Cli → Infrastructure → Core
```

Application 和 Infrastructure 互不引用。两边都实现或使用 Core 里的端口。接线发生在 Cli。

MDWeb 就是这样做的——`MDWeb.Infrastructure.csproj` 只引用 `MDWeb.Core`，不引用 `MDWeb.Application`。

## 本书项目里的务实变体

| 项目 | 变体 |
|---------|-----------|
| **MDWeb** | 按标准拆成四个项目 |
| **ImgKit** | 抽象放在 `Application` 里；`Infrastructure` 很薄 |
| **CubelythicDB** | `Abstractions` 这一环，加上按功能分的程序集（`Query`、`Sql`、`Linq`） |
| **Afire（C++）** | `include/afire/` 的公开 API 对上 `src/afire/` 的实现 |
| **SastrugiUI** | 包的分层（界面框架），不是领域上的整洁架构 |

不是每个仓库都要四个 .csproj。**依赖规则**比文件夹名字更要紧。

## 整洁架构和分层架构

| 分层（传统） | 整洁架构 |
|-----------------------|-------|
| 界面 → 业务 → 数据（自上而下） | 全部朝内依赖抽象 |
| 业务层常常引用数据层 | 业务层定义 `IRepository`；数据层去实现 |
| 数据库表结构推动设计 | 用例推动端口 |

## 常见错误

| 错误 | 后果 |
|---------|-------------|
| Core 引用 Infrastructure | 依赖规则破了；测试得要数据库 |
| 贫血的 Core——只有 DTO，逻辑在控制器里 | 用例散落在表现层 |
| 每个类都配一个接口 | 空有仪式，却没有变化点 |
| 一个庞大的 `Application` 服务 | 环内就违反了单一职责 |

## 和 SOLID 的关系（第 1 部分）

| 原则 | 在整洁架构里怎么体现 |
|-----------|------------------------------|
| **依赖倒置原则（DIP）** | 依赖规则*就是*系统尺度上的 DIP |
| **单一职责原则（SRP）** | 每一环只有一个变化的理由 |
| **开闭原则（OCP）** | 加新适配器，不去改已有用例 |
| **接口隔离原则（ISP）** | 端口接口保持小（`ITableSource` 对上 `IColumnarTableSource`） |

## 下一章

[整洁架构实践 →](06-clean-architecture-projects-chi.md)
