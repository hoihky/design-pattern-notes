---
title: 实践中的 SOLID
order: 7
---

# 实践中的 SOLID——陷阱与项目纵览

这一章把 SOLID 在七个参考项目里的样子收拢到一处，并列出把这些原则用到生产代码时常见的失误。它把前面各条原则的章节接起来，带上跨项目的模式、具体的走读，以及你在代码评审里认得出的失败方式。

## 跨项目的 SOLID 地图

| 项目 | S | O | L | I | D |
|---------|---|---|---|---|---|
| MDWeb | 管线步骤 | `IHtmlPostProcessor` | 渲染器可替换 | 每一步的依赖都很窄 | Core ↔ Infrastructure |
| CubelythicDB | 编译 / 执行分开 | 物理计划算子 | 结果类型的层次 | 表与缓冲接口 | `IExecutionContext` |
| Afire | 编辑器面板、子系统 | 快照处理器、烘焙策略 | 物理形状 | UI 控件接口 | `IEngineContext`、`IUiBackend` |
| LightMediator | 每个处理器一个类 | 中间件链 | 发布器可替换 | 小的处理器接口 | `IMediator` + DI |
| LightMapper | 生成器与运行时分开 | 用代码生成增加映射配对 | 映射器契约 | `ILightMapper<T,T>` | 生成出来的 DI 登记 |
| ImgKit | 每条命令一个处理器 | 滤镜 / 增强 / 操作策略 | 策略可替换 | 工厂彼此分开 | 处理器 → 抽象 |
| SastrugiUI | 每条规则一个校验器 | `CompositeSastrugiValidator` | 校验器可替换 | `ISastrugiValidator` | MVVM + 服务 |

这张表是地图，不是记分卡。没有哪个项目“把五条都实现得完美”——每个项目都按自己的领域做了取舍。MDWeb 把力气放在管线的单一职责和依赖倒置上；Afire 把力气放在 UI 的接口隔离和物理的里氏替换上；LightMapper 用代码生成把开闭推到构建期。

## 项目深读

### MDWeb——把 SOLID 做成静态站点管线

**架构：** `MDWeb.Core`（抽象 + 模型）← `MDWeb.Application`（管线、构建）← `MDWeb.Infrastructure`（Markdig、Scriban、Puppeteer、文件系统）。

**问题 → 方案 → 走读（一次完整生成）：**

1. **问题：** 静态站点生成横跨内容 I/O、渲染、套模板和导出——放在一个类里就维护不了。
2. **方案：** 用 `IGenerationStep` 做责任链；用 Core 里的抽象做依赖倒置；用 `IHtmlPostProcessor` 做开闭。
3. **走读：**
   - 命令行根据主题目录和内容路径造出 `SiteContext`。
   - `SiteGenerationPipeline` 按 DI 顺序跑步骤：读取 → 规范化链接 → 渲染 → 改写链接 → 后处理 → 加载主题 → 生成页面 → 复制资源 → 导出 PDF。
   - 每一步都改写 `SiteContext`；应用层没有任何一步去引入 Infrastructure 的类型。
   - 组合根选出 `IMarkdownRenderer`，并登记全部 `IHtmlPostProcessor` 实现。

**没有 SOLID 会坏掉什么？** 监视模式下，Markdown 里一个错字也会把 Puppeteer 再跑一遍。微信的试验会把整个生成器分叉出去。PDF 导出的缺陷会挡住 Markdown 渲染的合并。

**值得对着看的文件：** `MDWeb.Application/Pipeline/SiteGenerationPipeline.cs`、`MDWeb.Infrastructure/DependencyInjection.cs`、`WeChatHtmlPostProcessor.cs`。

---

### CubelythicDB——把 SOLID 做成查询引擎

**架构：** `CubelythicDB.Abstractions` ← `CubelythicDB.Sql` + `CubelythicDB.Linq`（编译器）← `CubelythicDB.Query`（执行器、引擎）← `CubelythicDB.Core`（列式、目录、持久化）。

**SRP 边界：** `ISqlCompiler` 停在 `IPhysicalPlan`；`IQueryExecutor` 从那里开始。解析从不分配扫描缓冲区；执行从不对 SQL 做分词。

**ISP 边界：** 元数据用 `ITableSource`；扫描用 `IColumnarTableSource`。溢出用 `IBufferPool`，SIMD 用 `IAlignedBufferPool`。

**DIP 边界：** `IExecutionContext` 把目录、缓冲池、溢出写入器捆在一起——算子收到上下文，从不 `new CubelythicDbFileDatabase()`。

**问题 → 方案 → 走读（一条 SQL）：**

1. 客户端：`engine.ExecuteAsync("SELECT id, name FROM users WHERE age > 18")`。
2. `DefaultSqlCompiler` 解析、绑定表，发出 `VectorizedScanPhysicalPlan`。
3. `DefaultQueryExecutor` 匹配计划类型，解析出 `IColumnarTableSource`，调用 `VectorizedScanOperator`。
4. 引擎经 `SelectionEvaluator` 读取批次，返回 `IColumnarQueryResult`。
5. 客户端释放结果；缓冲区经上下文归还到池里。

**没有 SOLID 会坏掉什么？** 调向量化内核就得改 SQL 解析器。测试没法直接注入计划。元数据 API 会拖进列式批次类型。

**关键文件：** `CubelythicDB.Abstractions/Execution/IQueryExecutor.cs`、`CubelythicDB.Query/Execution/DefaultQueryExecutor.cs`、`CubelythicDB.Abstractions/Catalog/ITableSource.cs`。

---

### Afire——C++ 游戏引擎里的 SOLID

**SRP：** 每个停靠区域一个 `IEditorPanel`；物理子系统和渲染子系统分开；场景序列化拆在多个处理器文件里。

**OCP：** `IComponentSnapshotHandler` 加上注册表——新的 ECS 组件可以扩展序列化，不必改 `SceneSerializer`。碰撞体烘焙策略在 `ColliderBakeStrategies2D.cpp` 里走同一套做法。

**LSP：** `IShape2D`——每种形状都实现完整的碰撞契约。`NarrowPhase2D` 从不处理“不支持的形状”。

**ISP：** `IUiButton`、`ISlider`、`ILabel` 把控件 API 隔开；布局代码只用 `IUiElement` 基类。

**DIP：** 演示用 `IEngineContext` 门面；工具包用 `IUiBackend`；游戏从不包含 Vulkan / GLFW 头文件。

**问题 → 方案 → 走读（保存场景）：**

1. 编辑器对当前的 `GameWorld` 触发场景保存。
2. `SceneSerializer` 遍历实体和组件。
3. 对每个组件，`ComponentSnapshotRegistry` 按 `ComponentKind` 找到处理器。
4. 处理器的 `TryCapture` 写出 `ComponentRecord`，带上种类标签和载荷字段。
5. 文档写到磁盘；加载时经 `TryRestore` 反过来做，并用 `SceneApplyContext` 解析资源。

**没有 SOLID 会坏掉什么？** 新的瓦片地图组件会去改一个整块的序列化器。物理演示会链接 Vulkan。无关的控件 API 一变，UI 演示就得重新编译。

**关键文件：** `include/afire/scene/serialization/IComponentSnapshotHandler.hpp`、`include/afire/physics/shapes/IShape2D.hpp`、`include/afire/engine/IEngineContext.hpp`。

---

### LightMediator——把 SOLID 做成请求与通知的分派

**SRP：** 每个 `IRequestHandler<TRequest,TResponse>` 一个类——`CreateOrderHandler`、`GetOrderSummaryHandler`，各自处理一条命令。

**OCP：** `IRequestMiddleware<TRequest,TResponse>` 链包住处理器，不必改处理器的函数体。新中间件 = 新类 + DI 登记。

**LSP：** `SequentialNotificationPublisher` 与 `ParallelNotificationPublisher`——扇出语义可以互换。

**DIP：** `Mediator` 依赖 `IServiceProvider` 和 `INotificationPublisher`，不依赖具体处理器。处理器靠程序集扫描来登记。

**问题 → 方案 → 走读（一条命令）：**

1. API 控制器经 `IMediator.SendAsync` 送出 `CreateOrder` 命令。
2. `Mediator` 从 DI 解析出 `IRequestHandler<CreateOrder, OrderId>`。
3. 中间件管线包住处理器（校验、日志、事务）。
4. 处理器执行，返回响应。
5. 可选：`PublishAsync(OrderCreated)` 经配置好的发布器通知订阅者。

**没有 SOLID 会坏掉什么？** 横切关注点会在每个处理器里复制一份。并行还是顺序的通知，就得在 `Mediator` 里写 `if`。处理器会自己 `new` 仓储实现。

**关键文件：** `LightMediator/Mediator.cs`、`INotificationPublisher.cs`，以及 `LightMediator.Samples.Application/Handlers.cs` 里的示例处理器。

---

### LightMapper——用源生成落实 SOLID

**SRP：** 运行时库（`ILightMapper`、特性）和编译期生成器（`LightMapperIncrementalGenerator`、各个发射器）分开。

**OCP：** 新的 `[LightMapFrom]` 配对会生成新的映射器和一行 DI——运行时基础设施不变。

**DIP：** 处理器注入 `ILightMapper<TSource,TDestination>`；生成器为组合根发出 `AddLightMapperMappers()`。

**问题 → 方案 → 走读：**

1. 开发者在源类型上标注映射特性，指向目标 DTO。
2. 生成器收集声明，发出带属性赋值的映射器类。
3. `DependencyInjectionEmitter` 为这一对接口加上单例登记。
4. 应用在启动时调用 `services.AddLightMapperMappers()`。
5. 处理器经构造函数收到映射器，调用 `Map` 或 `MapTo`。

**没有 SOLID 会坏掉什么？** 映射一变，生成的代码和手写的代码会挤在同一批文件里改。测试会引用具体的映射器类型。加一对 DTO 就得手工做 DI 接线。

**关键文件：** `LightMapper/ILightMapper.cs`、`LightMapper.SourceGenerators/DependencyInjectionEmitter.cs`。

---

### ImgKit——把 SOLID 做成图像处理 API

**SRP：** 每条命令一个处理器（`ResizeImageHandler`、`ApplyFilterHandler` 等）。共享基类 `ImageProcessingHandlerBase` 管临时文件的生命周期——这是一个收得拢的辅助，不是上帝处理器。

**OCP：** 三个策略族（滤镜、增强、操作），各自有工厂注册表。新的模糊变体 = 一个新的策略类。

**ISP：** 处理器只注入自己需要的工厂——滤镜处理器永远看不到操作工厂。

**DIP：** 处理器依赖 `ITempImageFileStore`、`IPillowNetProcessingGate` 和策略工厂——控制器不直接调用 PillowNet 的静态 API。

**问题 → 方案 → 走读（一次滤镜请求）：**

1. `ImagesController` 接受带滤镜名和参数的 multipart 表单。
2. 映射成 `ApplyFilterCommand`，经 LightMediator 送出。
3. `ApplyFilterHandler` 做校验，通过处理门闩加载图像。
4. `IImageFilterStrategyFactory.GetStrategy(name)` 解析出实现。
5. 策略施加 PillowNet 滤镜；处理器保存临时输出，返回结果契约。

**没有 SOLID 会坏掉什么？** 控制器会直接调用 PillowNet——测不了，也没有门闩去限制并发。新滤镜会去改控制器里的 switch。

**关键文件：** `ImgKit.Application/Processing/ImageProcessingStrategies.cs`、`ImgKit.Application/Handlers/ImageHandlers.cs`。

---

### SastrugiUI——Avalonia 表单控件里的 SOLID

**SRP：** 每条规则一个校验器类（经工厂得到的 `RequiredValidator`、`EmailValidator` 等）。

**OCP：** `CompositeSastrugiValidator` 用组合来加规则——新的校验器类型，追加到组合体上，已有校验器不用改。

**ISP：** `ISastrugiValidator` 只有一个方法——表单字段从不依赖一个带着无关规则方法的校验服务。

**LSP：** 任何一个 `ISastrugiValidator` 都返回一致的 `SastrugiValidationResult`——组合体、委托支撑的，或具体的校验器，都可以干净地替换。

**问题 → 方案 → 走读（表单字段校验）：**

1. 视图模型用 `Required()` + `Email()` 定义 `CompositeSastrugiValidator`。
2. `SastrugiFormField` 绑到输入控件和校验器上。
3. 值变化或失去焦点时，字段调用 `validator.Validate(value)`。
4. 第一次失败把错误消息设到字段上；成功则清掉错误。
5. 表单提交时检查所有字段——每个字段用自己组合好的校验器。

**没有 SOLID 会坏掉什么？** 新的校验规则会去改 `SastrugiFormField` 的内部。字段只需要必填检查时，也会耦到邮箱正则上。

**关键文件：** `SastrugiUI/Controls/Forms/Validation/ISastrugiValidator.cs`、`CompositeSastrugiValidator.cs`、`SastrugiValidators.cs`。

---

## 陷阱 1：把 SOLID 当成教条

对每个类都套上每一条原则，会得到：

- 两百行的程序配上两百个接口
- 只有一个产品族的抽象工厂
- 在 `List<T>` 外面套一层叫 “Repository” 的包装

**怎么把握：** 当你感到**痛**的时候，再朝 SOLID 重构——重复的条件分支、测不了的上帝类、热点文件上的合并冲突。

**参考项目里的具体信号：** MDWeb 并不是一开始就有九个管线步骤——管线是随着发布形态和导出功能积起来的。ImgKit 的三个策略工厂，是在滤镜、增强、操作的数量让一个 switch 维护不了之后才出现的。LightMapper 如果过早抽象，就会为单独一对 DTO 去生成映射器——生成器要到规模上来才划算。

## 陷阱 2：把 DI 的生命周期和单例模式搞混

```csharp
services.AddSingleton<IMarkdownRenderer, MarkdigMarkdownRenderer>();
```

这是为了性能而**每个容器一个实例**——不是 GoF 单例（Singleton，第 2 部分）。差别在于：

| DI 的 Singleton | GoF 单例 |
|--------------|---------------|
| 作用范围是应用或容器 | 整个进程都能直接拿到 |
| 经构造函数解析 | `Instance` 静态属性 |
| 可测试（换掉登记即可） | 没有接缝就很难模拟 |

讲单例时，用 Afire 的静态子系统，或 CubelythicDB 的 `NoOpSpillWriter.Instance`——这些是写明了测试用途的、明确的单实例类型——不要从 `AddSingleton` 讲起。

**搞混了会坏掉什么？** 开发者把 `AddSingleton` 当成反模式而躲开，转去造静态全局变量，那比容器管着的单例更难测。

## 陷阱 3：在“只读”实现里无视 LSP

实现了完整的 `IList<T>`，却在修改方法上抛异常，可替换性就破了。在 API 边界上更合适的是 `IReadOnlyList<T>`。

CubelythicDB 的接口分层（`ITableSource` 与 `IColumnarTableSource`）避开了这一点：不把列式概念强加给只需要元数据的客户端。SastrugiUI 的 `ISastrugiValidator` 只有一个方法——不存在“用不到的方法上抛异常”这个问题。

**会坏掉什么？** 调用方把只读列表传给会调用 `.Add()` 的代码，以为 `IList` 的契约仍然成立。生产环境里就会冒出运行时的 `NotSupportedException`。

## 陷阱 4：ISP 拆得太碎

把 `IUserService` 拆成 `IUserReader`、`IUserWriter`、`IUserDeleter`、`IUserSearcher`，而每个处理器又都需要这四个，注入就会让人疲劳。

**规则：** 当**不同的模块**需要**不同的子集**时再隔离。如果一个服务类什么都实现，而且每个客户端什么都用，就保留一个接口。

ImgKit 之所以隔离，是因为**滤镜处理器确实从不调用操作工厂**。CubelythicDB 之所以隔离，是因为**目录的元数据客户端确实从不读批次**。没有不同的客户端角色就去拆，只是给登记增加噪音。

## 陷阱 5：有 DIP，却没有组合根

即便某处已经有接口，步骤里面仍然散落着 `new MarkdigMarkdownRenderer()`，倒置就被废掉了。**所有**具体类型的选择都属于 `Program.cs` / `DependencyInjection.cs` / `CubelythicDbEngine.CreateDefault()`。

**坏味道：** 应用项目引用了 Infrastructure。**改法：** 把 `new` 挪到组合根；应用只引用 Core 里的抽象。

**MDWeb 是这样守住的：** `MDWeb.Application` 里没有任何 Markdig 的 using。`MDWeb.Infrastructure/DependencyInjection.cs` 拥有全部具体绑定，包括按发布模式选择渲染器。

## 陷阱 6：有 OCP，却没有 SRP

往一个仍然拥有无关逻辑的上帝类上加新的策略类，实践里并没有做到 OCP。这个类仍然是变更磁铁；你只是把一个 switch 挪进了工厂，其他 switch 还留在原地。

**先把 SRP 修好：** 把变化轴抽到它自己的类里，再对那条轴用 OCP。MDWeb 的 `PostProcessHtmlStep` 本身很小，*并且*把变化委托给 `IHtmlPostProcessor`——两条原则一起在起作用。

## SOLID 怎样托起后面各部分的模式

```mermaid
flowchart TB
    SRP[SRP：小的单元] --> CHAIN[责任链]
    OCP[OCP：扩展点] --> STRAT[策略 / 抽象工厂]
    LSP[LSP：安全的多态] --> STATE[状态 / 策略]
    ISP[ISP：窄端口] --> ADAPT[适配器 / 门面]
    DIP[DIP：抽象] --> ALL[所有模式]
```

| 原则 | 它托起的模式 | 项目里的例子 |
|-----------|----------------|-----------------|
| SRP | 责任链（Chain of Responsibility） | MDWeb 的 `IGenerationStep` 管线 |
| OCP | 策略（Strategy） | ImgKit 的滤镜策略、MDWeb 的后处理器 |
| OCP | 抽象工厂（Abstract Factory） | Afire 的 `IUiControlsFactory` |
| LSP | 策略（可以安全地换） | Afire 的 `IShape2D`、LightMediator 的发布器 |
| ISP | 适配器（Adapter） | Afire 里隔开的 UI 控件 |
| ISP | 组合（Composite） | SastrugiUI 的 `CompositeSastrugiValidator` |
| DIP | 所有模式 | 每个项目的 Core / Abstractions 层 |

模式不是 SOLID 的替代品——它们是 SOLID 这些约束在反复出现的情境里的**落实方式**。

## 代码评审时的一轮 SOLID

对任何一个 PR，先问五个快问题：

1. **S：** 我能不能说出这个类可能改变的两个互不相关的理由？
2. **O：** 我是不是在改一个本该变成新类型的 switch？
3. **L：** 一个假实现会不会破坏调用方的假定？
4. **I：** 这个接口是不是把用不到的方法强加给实现者？
5. **D：** 这个类有没有 `new` 一个具体的基础设施类型？

任何一题答案是“是”，就展开走读：

- **S 为是：** 指出两条变化轴；提议拆分边界。
- **O 为是：** 点出变化轴；草拟接口和登记方式。
- **L 为是：** 把契约缺口写进文档，或把接口收窄。
- **I 为是：** 列出客户端角色；提议怎样隔离。
- **D 为是：** 把实例化挪到组合根。

## 和模式一起读的建议顺序

| 读完 SOLID 的哪一章 | 接着读哪一章模式 | 靠什么接上 |
|--------------------|----------------------|-------------|
| OCP | 策略、抽象工厂 | ImgKit 的策略、Afire 的 UI 工厂 |
| SRP + DIP | 责任链、门面 | MDWeb 管线、Afire 的 `IEngineContext` |
| ISP | 适配器、组合 | Afire 的 UI 控件、SastrugiUI 的校验器 |
| LSP | 状态、策略 | Afire 的形状、LightMediator 的发布器 |
| 全部 | 第 5 部分——模式如何组合 | 跨项目的拼装 |

## 第 1 部分小结

SOLID 是可维护的面向对象里的**语法**。七个项目用得相当一致：

- **抽象在核心**，实现在边缘
- **用新类型来扩展**，不去改条件分支
- **窄接口**对齐客户端角色
- 实现**可以替换**，方便测试，也方便部署时换变体

每条原则对付一种不同的失败：SRP 挡住变更磁铁；OCP 挡住一连串回归；LSP 挡住虚假的多态；ISP 挡住模拟对象膨胀；DIP 挡住被框架锁死。合在一起，后面各部分的设计模式才值得学——因为那些模式要用的抽象，形状已经对了。

第 2 部分开始讲**创建型模式**——对象怎样诞生，以及 SOLID 怎样塑造工厂和建造者。

## 下一章

[第 2 部分：创建型模式导论 →](../part02-creational/01-introduction-chi.md)
