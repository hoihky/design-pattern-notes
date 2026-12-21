---
title: SOLID 导论
order: 1
---

# SOLID 导论

SOLID 不是一份设计模式目录，而是五条**设计原则**。它们指导你如何安排类、接口和依赖，让软件仍然看得懂、测得了，并且还留得下改动的余地。

Robert C. Martin（Uncle Bob）把这五条收成一个缩写：

| 字母 | 原则 | 一句话 |
|--------|-----------|------------------|
| **S** | 单一职责原则（SRP） | 每个模块只有一个改变的理由 |
| **O** | 开闭原则（OCP） | 扩展行为，不必去改已有代码 |
| **L** | 里氏替换原则（LSP） | 子类型必须守住基类型的契约 |
| **I** | 接口隔离原则（ISP） | 接口要小，职责要集中 |
| **D** | 依赖倒置原则（DIP） | 依赖抽象，不依赖具体类型 |

## SOLID 实际在约束什么

每个字母都是对**耦合**的一条约束。耦合本身并不恶劣——一行代码去调用另一行，依赖就产生了——让系统变脆的，是那些*碰巧缠上*的耦合。微信 HTML 的清洗规则一改，你就得把 PDF 导出再测一遍，这就是两个互不相关的关注点被意外绑在一起。SOLID 给你一套说法和几条经验，好在这种耦合变硬之前把它认出来、削下去。

这五条不是各管各的。**单一职责**让**开闭**好落地（类越小，越容易往外扩）。**依赖倒置**让**里氏替换**变得可测（你可以塞进假实现）。**接口隔离**挡住那种臃肿抽象：一半方法抛 `NotSupportedException`，里氏替换马上站不住。把 SOLID 当成一套互相咬合的做法，而不是五条互不相干的勾选项。

## 为什么先讲 SOLID，再讲模式

设计模式解决的是**反复出现的结构和行为问题**。SOLID 告诉你一个模式**什么时候**合适，以及模式所靠的那些抽象该**长成什么样**。

看 MDWeb 的站点生成管线。它用了**责任链**（Chain of Responsibility，第 4 部分），但每一步都保持短小，这是**单一职责**的结果。新的发布形态（微信）从**开闭**进来——加一个新的 `IHtmlPostProcessor`，而不是去改管线本身。步骤拿到的是 `IMarkdownRenderer`，这是**依赖倒置**，不是直接抓住 Markdig。

没有 SOLID，模式就变成过场：为一个类造工厂，策略只有一个实现，门面后面什么也没藏。一个 `Strategy` 接口上挂了十二个方法、实现却只有一个，那不是策略，只是改了名字的上帝类。

### 问题 → 方案 → 走读：MDWeb 管线

**问题：** 静态站点生成会碰到文件系统 I/O、YAML 前言解析、Markdown 渲染、链接改写、面向不同发布目标的 HTML 后处理、Scriban 模板、静态资源复制，以及用无头 Chrome 导出 PDF。把这些全塞进一个 `SiteGenerator`，每次功能需求都会在同一个文件里撞在一起。

**方案：** 把管线拆成若干独立的 `IGenerationStep` 实现。每一步只对共享的 `SiteContext` 做一种变换。`SiteGenerationPipeline` 按顺序调度这些步骤，但不了解它们内部怎么做。

**走读——控制流：**

1. **组合根**（`MDWeb.Infrastructure/DependencyInjection.cs`）把具体服务（`FileSystemContentReader`、`MarkdigMarkdownRenderer` 等）登记到抽象上（`IContentReader`、`IMarkdownRenderer` 等）。
2. **应用层**（`MDWeb.Application/DependencyInjection.cs`）按管线顺序登记九个 `IGenerationStep` 实现。
3. **命令行或监视服务**根据配置造出 `SiteContext`，再调用 `SiteGenerationPipeline.ExecuteAsync`。
4. **每一步**都从 `SiteContext` 读，再写回去——例如 `ReadContentStep` 填上 `context.AllPages`，接着 `RenderMarkdownStep` 填上每一页的 `HtmlContent`。
5. **基础设施从不引用应用层**——依赖箭头朝内，指向 `MDWeb.Core.Abstractions`。

**没有这套拆分会怎样？** 一个整块的生成器会让每个单元测试都拖上完整的文件系统、Markdig 和 Puppeteer。加上微信模式，就得改一个两千行的方法，再把整套集成测试重跑一遍。上帝类上的合并冲突会变成每天都有的事。

## SOLID 与模式：一个心里的图

```mermaid
flowchart LR
    SOLID[SOLID 原则] -->|塑造| ABSTR[抽象]
    ABSTR -->|托起| PATTERNS[设计模式]
    PATTERNS -->|拼成| SYSTEMS[真实系统]
```

- **SOLID** 回答的是：“这个类是不是干得太多？实现能不能换掉？子类会不会让调用方出乎意料？”
- **模式** 回答的是：“创建、拼装和协作，结构上该怎么摆？”

把 SOLID 看成**语法**，把模式看成**词汇**。语法要先立住，不然每句话都是一句拖不完的长句。

## 用七个项目当教材

这本书用七个项目，它们的架构口味是一致的：

1. **接口放在前面**——抽象住在核心程序集里，基础设施去实现
2. **依赖注入**——组合根在启动时把具体类型接上
3. **源码里直接标明模式**——不少类型旁边写着 `// Builder pattern` 或 `// Abstract Factory`

| 项目 | SOLID 上最明显的长处 | 值得对着看的抽象 |
|---------|------------------------|---------------------------|
| MDWeb | 管线步骤上的 SRP、后处理器上的 OCP、贯穿各处的 DIP | `IGenerationStep`、`IHtmlPostProcessor`、`IMarkdownRenderer` |
| CubelythicDB | 编译与执行分开的 SRP、分层表接口上的 ISP | `ISqlCompiler`、`IQueryExecutor`、`ITableSource`、`IColumnarTableSource` |
| Afire | UI 控件上的 ISP、物理形状上的 LSP、引擎门面上的 DIP | `IShape2D`、`IEditorPanel`、`IEngineContext`、`IComponentSnapshotHandler` |
| LightMediator | 每个处理器一条 SRP、通知发布器上的 LSP | `IMediator`、`IRequestHandler<T,R>`、`INotificationPublisher` |
| LightMapper | 生成出来的映射器注册所体现的 DIP | `ILightMapper<TSource,TDestination>` |
| ImgKit | 策略族上的 OCP、工厂彼此分开的 ISP | `IImageFilterStrategyFactory`、`IImageEnhancementStrategyFactory` |
| SastrugiUI | 校验器上的 ISP、校验可组合的 OCP | `ISastrugiValidator`、`CompositeSastrugiValidator` |

### 这些项目在分层上怎么对应

七个项目都接近同一层**洋葱**：

```
┌─────────────────────────────────────┐
│  宿主（CLI、API、Demo、编辑器）     │  ← 组合根
├─────────────────────────────────────┤
│  应用 / 编排                        │  ← 用例、处理器、管线
├─────────────────────────────────────┤
│  核心 / 抽象                        │  ← 接口、模型、契约
├─────────────────────────────────────┤
│  基础设施 / 引擎内部                │  ← Markdig、PillowNet、Vulkan……
└─────────────────────────────────────┘
```

MDWeb 的 `MDWeb.Core` 和 CubelythicDB 的 `CubelythicDB.Abstractions` 坐在中心。Afire 用头文件目录在 C++ 里做出同样的分层（`include/afire/engine/` 相对于 `src/afire/`）。原则是同一条：**高层代码除非经过一条窄接口，否则不去包含低层头文件**。

## 这本书里“能用”是什么意思

我们不用课本里的 `Animal` / `Dog` 继承树。每个例子都：

- 来自**已经在交付的代码**，可以到 `https://hoihky.github.io` 对照着读
- 讲清**取舍**（原则被拉扯的时候，或者用依赖注入的生命周期代替单例的时候）
- 接到后面各部分要讲的**模式**

点到一个类时，我们说明**它做什么**、**它为什么要存在**、**抽掉这层抽象会坏掉什么**。只扔一个类名，不算写了文档。

## 第 1 部分怎么读

每条原则的章节都是同一套结构：

1. **定义**——把话说准，并点出常见的误读
2. **坏味道**——违反这条原则时长什么样
3. **重构**——原则怎样把改法指出来
4. **项目实例**——两三处真实片段，带上问题 → 方案 → 走读
5. **没有这一层会坏掉什么？**——具体会怎么失败
6. **检查清单**——评审代码时可以问的问题

五条原则都过完之后，第 7 章看 SOLID 在七个项目里分别落在哪里，并列出常踩的坑（上帝类、漏风的抽象、拆得过碎）。

### 建议的阅读速度

读一章时，把对应项目在编辑器里打开。第 2 章（SRP）打开 `MDWeb/src/MDWeb.Application/Pipeline/`，一节对一个步骤文件。第 4 章（LSP）读完形状接口后，去跑 Afire 的物理测试 `afire/tests/physics/ShapeNarrowPhaseTest.cpp`。顺着调用路径走一遍，比眼睛扫过去有用。

## 关于 C# 和 C++

C# 的例子靠接口、`IServiceCollection`，以及 `async` / `await`。C++ 的例子（Afire）用纯虚接口、`UniquePtr` 和显式的注册表。原则不绑语言；说法和手法会变。

| 概念 | C# 里常见的写法 | C++ 里的写法（Afire） |
|---------|----------|-------------------|
| 抽象 | `interface IMarkdownRenderer` | `class IShape2D { virtual … = 0; }` |
| 组合根 | `DependencyInjection.cs`、`Program.cs` | 引擎启动过程、静态 `Register()` |
| 不改原代码就能扩展 | `services.AddSingleton<IHtmlPostProcessor, …>()` | `ComponentSnapshotRegistry::Register(handler)` |
| 测试替身 | 通过 DI 容器做模拟 | `NoOpSpillWriter.Instance`、放在内存里的目录 |

## 没有 SOLID 会怎样？（横切着看）

七个项目里，一旦把 SOLID 的约束拿掉，症状都很好认：

| 症状 | 被放下的原则 | 例子 |
|---------|----------------------------|---------|
| 四十个方法的上帝类 | SRP | 一个 `SiteGenerator` 什么都做 |
| 每个迭代 `switch (mode)` 都变长 | OCP | 把发布模式的分支写死在 `PostProcessHtmlStep` 里 |
| 到处都是 `is CircleShape` | LSP | 形状层次只实现了一部分 |
| 模拟对象要桩掉 15 个用不到的方法 | ISP | 为一个调整尺寸的端点准备臃肿的 `IImageService` |
| 测试必须用真文件系统 | DIP | 步骤内部直接 `new FileSystemContentReader()` |

这些不是纸上推演。参考项目做成现在的结构，就是为了挡住这类回归。

## 下一章

[单一职责原则 →](02-single-responsibility-chi.md)
