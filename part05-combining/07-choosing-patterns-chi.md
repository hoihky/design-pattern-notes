---
title: 为真实问题选择模式
order: 7
---

# 为真实问题选择模式

最后这一章把第一到第五部分收成一套可以拿去用的决策框架，依据是你可以在本地打开的那七个项目。它说明**何时把模式组合起来**，**何时一种模式把工作交给下一种**，以及**何时根本不该用模式**。

设计模式不是目标。**可维护的系统**才是。这本书里的项目表明：模式是从这些地方长出来的。有些变化不能把现有代码弄坏（开闭原则），有些边界必须保持可测试（依赖倒置、单一职责），有些结构必须能支撑新的操作（访问者、组合）。

## 决策流程图

```mermaid
flowchart TD
    START[新功能或重构] --> PAIN{感到痛了吗？}
    PAIN -->|没有| YAGNI[保持代码简单]
    PAIN -->|有| WHAT{是哪一种痛？}
    WHAT -->|创建太复杂| CREATE[创建型：建造者、工厂、原型]
    WHAT -->|结构对不上| STRUCT[结构型：外观、组合、桥接、适配器]
    WHAT -->|行为在变| BEHAVE[行为型：策略、状态、职责链、命令、访问者]
    WHAT -->|一个类里关切太多| SOLID[第一部分：先把职责拆开]
    CREATE --> COMPOSE[尽量少地组合模式]
    STRUCT --> COMPOSE
    BEHAVE --> COMPOSE
    SOLID --> COMPOSE
    COMPOSE --> REVIEW[你能说出作用力吗？去掉它会不会更痛？]
```

流程图的终点是**复查问题**，不是自动选模式。如果你说不出作用力，你可能只是在挂名字。

## 症状到模式的速查表

| 症状 | 可以考虑 | 语料里的例子 | 关键类 |
|---------|----------|-------------------|-----------|
| 参数层层叠加的构造函数，或许多可选参数 | 建造者 | MDWeb 的 CLI 配置 | `SiteBuilder.Build()` |
| 一族相关产品 | 抽象工厂 | Afire 的 UI 控件 | `IUiControlsFactory` |
| 一种产品，多个创建者 | 工厂方法 | Afire 的二维形状 | `ShapeFactory2D` |
| 复制昂贵的可变状态 | 原型 | CubelythicDB 的连接键 | `CompositeJoinKey.DeepClone()` |
| 全局协调者（少用） | 单例 | Afire 的 UI 运行时 | `UiSystem::Get()` |
| 第三方 API 对不上 | 适配器 | MDWeb 的 Markdown | `MarkdigMarkdownRenderer` |
| 两根独立的变化轴 | 桥接 | Afire 的 UI 后端 | `IUiBackend` |
| 领域里的树形结构 | 组合 | MDWeb 文件夹、SastrugiUI 过滤器 | `ContentFolder`、`FilterGroupNode` |
| 简化子系统入口 | 外观 | MDWeb、CubelythicDB、ImgKit 工作室 | `SiteGenerator`、`CubelythicDbEngine` |
| 有序的处理阶段 | 职责链 | MDWeb 流水线、ImgKit 中间件 | `SiteGenerationPipeline`、`IRequestMiddleware` |
| 封装用户动作或 HTTP 动作 | 命令 | ImgKit 的操作 | `ResizeImageCommand` |
| 解开请求路由 | 中介者 | ImgKit + LightMediator | `IMediator.SendAsync` |
| 保存和还原快照 | 备忘录 | Afire 的场景 | `SceneDocument` |
| 把变化通知依赖方 | 观察者 | SastrugiUI 绑定、Afire 信号 | `INotifyPropertyChanged` |
| 带转移的行为模式 | 状态 | Afire 的 AI 状态机 | `FsmStateMachine` |
| 可替换的算法 | 策略 | ImgKit 滤镜、MDWeb 渲染器 | `IImageFilterStrategy`、`IMarkdownRenderer` |
| 外壳固定，步骤可变 | 模板方法 | ImgKit 的处理 | `ImageProcessingHandlerBase.ProcessAsync` |
| 对稳定的树做操作 | 访问者 | SastrugiUI 的 SQL 导出 | `IFilterNodeVisitor<T>` |
| 数据传输对象的映射样板 | 生成的适配器 | LightMapper | `ILightMapper<TSource,TDest>` |

把这张表当作**假设发生器**，不要当作清单。CubelythicDB 执行器的分发类似策略，却有意不是 `IExecutionStrategy`。“可替换的算法”这个症状，只有在算法真的可插拔时才适用。

## 模式怎样组合：几种交互配方

真实系统会重复少数几套**组合配方**。认出配方，你就不必从零开始设计。

### 配方 1：建造，然后外观，然后职责链，然后策略

**MDWeb** 是参考实现：

```
SiteBuilder → SiteConfiguration
SiteGenerator（外观）→ SiteGenerationPipeline（职责链）
每个 IGenerationStep → IMarkdownRenderer / ITemplateEngine（策略）
```

**作用力：** 配置选项多，有序阶段多，渲染可以替换。

**交接对象：** `SiteConfiguration`（不可变输入），`SiteContext`（可变的流水线状态）。

**如果跳过一层：** 跳过建造者，校验就散开。跳过外观，CLI 会把编排复制一遍。跳过职责链，生成器变成巨石。跳过策略，Markdig 的类型就进了应用层。

### 配方 2：命令，然后中介者，然后职责链（中间件），然后模板方法，然后策略

**ImgKit**：

```
ImagesController → ResizeImageCommand
IMediator → ElapsedRequestLoggingMiddleware → ResizeImageHandler
ImageProcessingHandlerBase.ProcessAsync → transform lambda 或 IImageFilterStrategy
```

**作用力：** HTTP 端点多，日志是横切的，输入输出相同而像素不同。

**交接对象：** 命令记录（输入），`ProcessedImageModel`（输出），`Func<Image,Image>` 或策略（变化点）。

**LightMediator** 提供中介者和中间件职责链的基础设施，这样 ImgKit 就可以专注于领域里的模板方法和策略。

### 配方 3：桥接，然后抽象工厂

**Afire 的 UI**：

```
UiSystem.SetActiveBackend → IUiBackend → IUiControlsFactory → IUiButton*、ISlider*……
```

**作用力：** 两根变化轴，后端技术，以及控件产品族。

**规则：** 如果只有一根轴在变，单独用策略就够了。如果**后端和产品族一起变**，桥接加抽象工厂就能防止具体类型混用。

### 配方 4：组合，然后访问者（界面再加观察者）

**SastrugiUI 过滤编辑器**：

```
FilterGroupNode 树（组合）
BasicFilterSqlExporter 经 Accept 访问（访问者）
FilterEditorViewModel 接上 PropertyChanged（观察者）
```

**作用力：** 树结构稳定，树上有多种操作，界面绑定是实时的。

**规则：** 有组合没有访问者，树遍历会被复制。有访问者没有组合，就会在不均匀的结构上做 `is` 检查。

### 配方 5：备忘录，然后策略注册表

**Afire 的场景序列化**：

```
SceneSerializer.Capture → SceneDocument（备忘录）
每个组件：ComponentSnapshotRegistry.Find(kind) → IComponentSnapshotHandler（策略）
```

**作用力：** 快照里的部件是异构的，组件类型可以扩展。

**交接对象：** 捕获与文件 I/O、还原之间的 `SceneDocument`。

### 配方 6：外观，然后单一职责的阶段，然后上下文包（依赖倒置）

**CubelythicDB**：

```
CubelythicDbEngine.ExecuteSqlAsync
DefaultSqlCompiler → IPhysicalPlan
DefaultQueryExecutor → 各个引擎
IExecutionContext → 目录、缓冲池、溢出
```

**作用力：** 编译和执行各自独立地变化；算子需要被注入的资源。

**规则：** 不是每个系统都需要显式的职责链。两个稳定阶段可能就够了。

## 跨库集成

### LightMediator 与 ImgKit

ImgKit 是 LightMediator 的**消费者**：

```
HTTP → 命令 → 中介者 → 中间件 → 处理器 → 模板方法 → 策略
```

LightMediator 提供：

| 能力 | 模式 | 机制 |
|------------|---------|-----------|
| 请求分发 | 中介者 | `Mediator.SendCore` 解析处理器 |
| 请求封装 | 命令 | `IRequest<TResponse>` 记录 |
| 横切包裹 | 职责链 | `IRequestMiddleware<,>` 洋葱 |
| 副作用广播 | 观察者 | `INotification` + `INotificationHandler` |

**类一级的细节：** `Mediator` 按 `(RequestType, ResponseType)` 配对，把编译好的调用器缓存在 `ConcurrentDictionary` 里。分发有性能，又不必对手写的、覆盖全部命令类型的 switch。

ImgKit 依赖注入里的中间件注册：

```csharp
services.AddTransient(typeof(IRequestMiddleware<,>), typeof(ElapsedRequestLoggingMiddleware<,>));
```

一次注册，就把日志用到所有实现 `IRequest<T>` 的请求上。

### LightMapper 与 ImgKit

```
API 的数据传输对象 / 命令记录 --ILightMapper--> 规格 / 结果模型
```

- **LightMapper**：源生成器发出 `ILightMapper<TSource,TDestination>`（类似适配器的映射，经接口做依赖倒置）。
- 数据传输对象上的 `[LightMap]` 触发编译期代码生成。已映射的配对在运行时没有反射。
- 处理器调用 `CommandModelMapper.ToSpecification<ResizeImageCommand, ResizeImageSpecification>(request)`。映射留在 `HandleAsync` 方法体之外。

**为什么用代码生成的适配器：** 手写的映射循环会把命令加模板方法的结构遮住，属性一改名还会漂移。形状对不上时，生成的映射器在编译期就失败。

### MDWeb：自己托管自己

这本电子书的 Markdown 由 MDWeb 处理：

- **建造者**：CLI 组装 `SiteConfiguration`
- **外观**：`SiteGenerator.GenerateAsync`
- **职责链**：九个 `IGenerationStep` 实现
- **组合**：导航来自 `ContentFolder` 树

一边读第五部分，一边浏览 `site-chi/part05-combining/*.html`，就是一个活着的组合例子。

### LightMapper 与 LightMediator 放在一起

ImgKit 的一条完整纵向切片：

```
浏览器 multipart
  → ImagesController（HTTP 适配器）
  → ResizeImageCommand（命令）
  → IMediator（中介者）
  → ElapsedRequestLoggingMiddleware（职责链）
  → ResizeImageHandler（处理器）
      → CommandModelMapper（LightMapper）
      → ImageProcessingHandlerBase（模板方法）
          → PillowNet 缩放（内联策略）
  → ProcessedImageResult（命令）
  → File HTTP 响应
```

每个库拥有一种关切。去掉 LightMediator，控制器会变胖；去掉 LightMapper，每个处理器里都会剩下属性拷贝的噪声。

## 应用模式时的反模式

| 反模式 | 症状 | 修法 | 语料里的反例 |
|--------------|---------|-----|------------------------|
| 每个类都套模式 | 接口只有一个实现，没有变化 | YAGNI：等到第二种作用力 | CubelythicDB 执行器分发，没有 `IExecutionStrategy` |
| 所有共享服务都用单例 | 全局的隐藏状态，无法测试 | C# 里用依赖注入的单例生命周期 | Afire 只对 C++ 协调者使用单例 |
| 上帝中介者（全部逻辑在一个处理器里） | 500 行的 `HandleAsync` | 单一职责：按命令拆处理器 | ImgKit：一个操作一个处理器 |
| 在不稳定的结构上用访问者 | 每周都有新节点类型 | 等到节点类型稳定 | SastrugiUI 的过滤节点是稳定的 AND、OR 和条件 |
| 一种产品也上抽象工厂 | 工厂只创建按钮 | 工厂方法，或直接 `new` | 只有**一族**在变时才用抽象工厂 |
| 没有共享接口的装饰器链 | 互不相干的包装 | 带共同委托的中间件或管线 | LightMediator 的 `RequestHandlerDelegate` |
| 两个字段也用建造者 | `new Config(a, b)` 就够了 | 普通构造函数 | MDWeb 的建造者，理由是十个以上的可选字段 |
| 只有一个实现的策略接口 | 有间接，没有开闭原则的好处 | 具体类，直到出现第二种算法 | 第二种滤镜族出现时再重构 |

## 代码评审问题

在这七个项目的任何一个里评审拉取请求时，可以用这些问题：

1. **我能说出这个模式解决的作用力吗？** “我们用了中介者”不够。“控制器不能引用十一个处理器”才够。

2. **去掉这个模式，复杂度会不会在别处升高？** 如果去掉 `SiteBuilder` 会把校验推进三个调用方，建造者就挣到了自己的位置。

3. **初级开发者能从类型名看懂这个模式吗？** `IGenerationStep`、`IFilterNodeVisitor`、`IImageFilterStrategy` 是自描述的。`IHelper`、`IManager` 不是。

4. **测试覆盖了扩展点吗？** 新的 MDWeb 步骤：在依赖注入里注册，单独测试。新的 ImgKit 滤镜：注册策略，工厂按名称解析。新的 Afire 组件：注册快照处理器。

5. **状态在模式之间从哪里交接？** `SiteContext`、`IExecutionContext`、`SceneDocument`、`FilterDocument`。如果这一点不清楚，边界就需要文档，或者需要重构。

6. **是不是两个模式在解决同一种作用力？** 外观里面再套一个多余的外观，或者策略包着策略，却没有变化轴。

## 项目的模式密度排名

| 名次 | 项目 | 为什么 | 最好的研读文件 |
|------|---------|-----|-----------------|
| 1 | Afire | 种类最宽：UI 的桥接加工厂、备忘录加注册表、状态、物理策略、ECS 观察者 | `include/afire/ui/runtime/UiSystem.hpp` |
| 2 | ImgKit + LightMediator | 完整的应用栈：从命令一直到策略 | `ImageProcessingHandlerBase.cs`、`Mediator.cs` |
| 3 | MDWeb | 干净的流水线加内容树；这本书自己托管自己 | `SiteGenerationPipeline.cs`、`NavigationBuilder.cs` |
| 4 | SastrugiUI | 组合加访问者的展示；MVVM 的命令加观察者 | `FilterNodeBase.cs`、`BasicFilterSqlExporter.cs` |
| 5 | CubelythicDB | SOLID 架构；务实胜过仪式 | `CubelythicDbEngine.cs`、`DefaultQueryExecutor.cs` |
| 6 | LightMapper | 聚焦的代码生成：生成的适配器，依赖注入注册 | `ILightMapper.cs`，以及消费项目里生成的映射器 |
| 7 | LightMediator | 中介者、中间件和通知的基础设施 | `Mediator.cs`、`IRequestMiddleware.cs` |

密度名次不等于重要性。CubelythicDB 在贴了名字的模式数量上排名靠后，但在**何时不该加接口**这件事上，架构教训更重。

## 在相近的模式之间选择

### 外观与中介者

| | 外观 | 中介者 |
|---|--------|----------|
| **意图** | 简化一个子系统 | 把许多请求路由给同事 |
| **耦合** | 客户到外观，再到内部 | 同事彼此不引用 |
| **例子** | `SiteGenerator` 藏起流水线 | `IMediator` 对控制器藏起处理器列表 |

MDWeb 用外观（一个入口 `GenerateAsync`）。ImgKit 用中介者（许多命令，许多处理器）。站点生成器也可以用中介者来处理步骤。MDWeb 选了职责链，因为步骤按顺序共享 `SiteContext`，不是请求与响应的分发。

### 策略与状态

| | 策略 | 状态 |
|---|----------|-------|
| **意图** | 更换算法 | 模式拥有行为；转移是显式的 |
| **谁来切换** | 客户或配置来选 | 机器在事件上转移 |
| **例子** | `IImageFilterStrategy` 按名称选出 | `FsmStateMachine.SendEvent` |

ImgKit 的滤镜是策略：处理器在每次请求里选一次算法。Afire 的 AI 是状态：实体停在追击模式里，直到事件把它转移到攻击。

### 职责链与中介者中间件

两者都把处理器串起来。**职责链（MDWeb 流水线）：** 每一步总是按顺序运行；有共享的累加器。**中间件（ImgKit）：** 包住一个处理器；可以提前短路；委托是洋葱式的。批处理阶段选流水线式的职责链；请求包裹选中间件式的职责链。

### 组合与嵌套的数据传输对象列表

如果界面要渲染层次，而且操作要递归，就用带 `Accept` 的组合。如果 JSON 被摊平成带 `parentId` 的列表，你会把组合重新发明得很糟。应当一开始就用正经的树模型。这是 SastrugiUI 的教训。

## 建议的研读路径

按顺序做。每一步都在积累对组合配方的识别：

1. **MDWeb 流水线**（`MDWeb.Application/Pipeline/`）。跟着 `SiteContext` 走过全部九步。找出组合在哪里结束，扁平的 `AllPages` 遍历从哪里开始。

2. **一条 ImgKit 命令，从头到尾。** 从 `ImagesController.Filter` 开始，穿过中间件，到 `ApplyFilterHandler`，再进 `ImageFilterStrategyFactory.GetStrategy`。时间：一小时。

3. **Afire 的 UI 桥接加工厂。** 打开 `IUiControlsFactory.hpp`、`AfireUiControlsFactory`、`DearImguiControlsFactory`。找一个调用 `CreateTreeView` 的编辑器面板。

4. **SastrugiUI 的过滤树。** 在演示里建一棵树，在 `BasicFilterSqlExporter.Visitor.VisitGroup` 里下断点，看双分派。

5. **CubelythicDB 的执行路径。** 跑分析演示的 SQL，在 `DefaultQueryExecutor.ExecuteAsync` 里下断点，跟着一种计划类型走进引擎。

6. **LightMediator 源码。** 读 `SendCore` 的中间件循环；拿它和 ASP.NET Core 的中间件比一比。作用力相同，领域不同。

7. **LightMapper 生成的代码。** 在 ImgKit 的构建输出里查看生成的 `ILightMapper` 实现，看编译期映射。

## 影响分析模板

在代码评审里评估一个提议中的模式时，把这张表填上：

| 提议的模式 | 声称的作用力 | 受影响的类 | 如果改成去掉它呢？ |
|------------------|---------------|------------------|---------------------|
| 例如建造者 | 12 个可选的 CLI 标志 | `SiteBuilder`、`ISiteBuilder` | 校验散在 CLI、测试和监视服务里 |

如果“如果去掉”那一列是空的，或者后果很轻，就拒绝这个模式。

## 收尾原则

从七个项目合在一起看：

1. **变化**不能把现有代码弄坏，就用策略、抽象工厂、注册表（开闭原则）。
2. **边界**必须保持可测试，就用依赖倒置、外观、接口分层（单一职责、接口隔离）。
3. **结构**需要新的操作，就用访问者加组合。
4. **请求**需要路由和横切，就用命令加中介者加中间件。
5. **阶段**各自独立地变化，就把编译和执行拆开，把读取、变换、写出拆开（CubelythicDB，以及 MDWeb 的职责链）。
6. **仪式**必须挣回它的成本。CubelythicDB 的分发、LightMapper 的代码生成、Afire 的单例协调者，每一项都有一条写得出来的作用力。

把这本书当作回到真实代码的地图。遇到设计问题时：

1. 给痛起个名字（症状表）。
2. 选一套组合配方，或者选择 YAGNI。
3. 打开对应的章节，并在你本地的项目副本里读对应的源文件。
4. 做影响分析。如果去掉这个模式会痛，它就该留在那里。

第六部分接着讲**应用架构**：MVVM、整洁架构和 CQRS。呈现、分层，以及读写分离，在 SastrugiUI、Spark Studio、MDWeb、ImgKit、LightMediator 和 CubelythicDB 里是怎么工作的。

## 下一章

[第六部分：应用架构导论 →](../part06-architecture/01-introduction-chi.md)
