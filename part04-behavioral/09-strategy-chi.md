---
title: 策略
order: 9
---

# 策略

**意图：** 把一族可以互换的算法各自封进自己的类。调用方只认统一接口，算法本身可以单独换掉。

## 行为问题：算法要变，条件分支却不能炸开

应用程序不断更换**政策**：Markdown 渲染给网站还是给微信；图像做模糊还是锐化；碰撞体烘焙成盒体还是多边形；滤镜树导出成 SQL 还是 JSON。失败的样子是条件越长越大——每个调用方里都是 `if (mode == X) … else if (mode == Y) …`，或者一个 `ProcessImage` 方法写到几千行。

**策略（Strategy）** 把每种算法抽成自己的类，这些类共享同一个接口。**上下文**（处理者、管道步骤、工厂的客户）持有接口引用，委托出去，不必知道具体细节。选择发生在组合根（DI 注册）、配置（`PublishMode`），或运行时（`filterFactory.GetStrategy(name)`）。

和**状态（State，第 8 章）**的关键区别：策略通常为一次操作挑选算法；状态对象在一个长寿的上下文里随时间**转移**。策略回答「这一次请求现在用哪条策略？」；状态回答「我正处于哪一种生命周期模式？」

---

## 四人组参与者 → 仓库中的对应

| GoF 角色 | 一般含义 | 仓库中的例子 |
|----------|----------|--------------|
| **策略** | 算法接口 | `IMarkdownRenderer`、`IImageFilterStrategy`、`IColliderBakeStrategy2D` |
| **具体策略（ConcreteStrategy）** | 一种算法 | `MarkdigMarkdownRenderer`、`BlurFilterStrategy`、`BoxColliderBakeStrategy2D` |
| **上下文（Context）** | 使用策略；未必由它创建 | `RenderMarkdownStep`、`ApplyFilterHandler`、`ColliderBakePipeline2D` |
| **客户（Client）** | 配置上下文 / 注入策略 | DI 宿主、`ImageFilterStrategyFactory`、物理世界重建 |

---

## 示例 1：MDWeb — IMarkdownRenderer 及相关策略

静态站点生成要把 Markdown 转成 HTML、套模板、后处理 HTML，并导出 PDF。每个阶段都有**可替换的策略**，核心抽象里把它们记成策略。

### IMarkdownRenderer

```csharp
/// Strategy: converts markdown to HTML.
public interface IMarkdownRenderer
{
    MarkdownRenderResult Render(string markdown);
}
```

**具体策略：**

| 类 | 策略内容 |
|----|----------|
| `MarkdigMarkdownRenderer` | 标准站点管道——语法高亮、标题 id、Markdig 扩展 |
| `WeChatMarkdownRenderer` | 面向微信的 HTML 约束和排版 |

**上下文：** `RenderMarkdownStep`（责任链（Chain of Responsibility）上的一环——第 2 章）。

```csharp
public Task ExecuteAsync(SiteContext context, ...)
{
    foreach (var page in context.AllPages)
    {
        var result = markdownRenderer.Render(page.RawMarkdown);
        page.HtmlContent = result.Html;
        page.TableOfContents = result.Headings;
    }
}
```

**步骤里的状态：** `IMarkdownRenderer` 引用（启动时选定）、日志器。循环内部**不按渲染器类型分支**。

**谁调用谁：** 宿主运行管道 → `RenderMarkdownStep` → `markdownRenderer.Render` → 具体的 Markdig 或微信实现。

### 在组合根上选择

`PublishMode` 或宿主配置在 DI 里注册一种 `IMarkdownRenderer` 实现。切换发布目标时，改的是**这一处注册**，管道代码保持不动。

### MDWeb 里平行的策略族

同一模式还出现在别处：

- `ITemplateEngine` — 布局渲染策略
- `IHtmlPostProcessor` — HTML 清理与增强
- `IDocumentExporter` — PDF 或其他导出后端

每一处都是一个**策略族**——一个接口、多种算法，注入到管道步骤里。

### 时序：渲染全部页面

```mermaid
sequenceDiagram
    participant Pipe as SiteGenerationPipeline
    participant Step as RenderMarkdownStep
    participant R as IMarkdownRenderer
    participant M as MarkdigMarkdownRenderer
    participant Page as ContentPage

    Pipe->>Step: ExecuteAsync(context)
    loop AllPages 中的每一页
        Step->>R: Render(page.RawMarkdown)
        R->>M: （具体类）Render
        M-->>R: MarkdownRenderResult
        R-->>Step: Html + Headings
        Step->>Page: HtmlContent, TableOfContents
    end
```

### 取舍

| 收益 | 代价 |
|------|------|
| 测试渲染器时不必跑完整条管道 | 每个环境都得注入正确的策略 |
| 加微信渲染时不必改 Markdig | 每个细碎变体都上一个接口的话，接口会泛滥 |

---

## 示例 2：ImgKit — 三个策略族（深入）

ImgKit 把像素**策略**、I/O **工作流**（模板方法（Template Method）——第 10 章）和请求**路由**（命令（Command）——第 3 章）分开。

### 族 A：IImageFilterStrategy

```csharp
public interface IImageFilterStrategy
{
    string Name { get; }
    PillowNet.Image Apply(PillowNet.Image image, FilterStrategyOptions options);
}
```

**具体策略**（`ImageProcessingStrategies.cs`）：

- `BlurFilterStrategy`、`SharpenFilterStrategy`
- `GaussianBlurFilterStrategy` — 使用 `options.Radius`
- `UnsharpMaskFilterStrategy` — 半径、百分比、阈值
- 另外还有在 DI 里注册的具名滤镜

**抽象基类：** `NamedImageFilterStrategy` 持有 `Name`，作为工厂字典的键。

**工厂（负责选择的上下文）：**

```csharp
internal sealed class ImageFilterStrategyFactory : IImageFilterStrategyFactory
{
    private readonly IReadOnlyDictionary<string, IImageFilterStrategy> _strategies;

    public ImageFilterStrategyFactory(IEnumerable<IImageFilterStrategy> strategies) =>
        _strategies = strategies.ToDictionary(s => s.Name, StringComparer.OrdinalIgnoreCase);

    public IImageFilterStrategy GetStrategy(string filterName) =>
        _strategies.TryGetValue(filterName, out var strategy)
            ? strategy
            : throw new ArgumentException($"Unsupported filter '{filterName}'.");
}
```

**工厂里的状态：** 不可变的「名字 → 策略」映射，构造时根据 DI 注册的全部策略建好。

**上下文处理者：** `ApplyFilterHandler`：

```csharp
var strategy = filterFactory.GetStrategy(specification.FilterName);
var model = await ProcessAsync(
    request.Image,
    image => strategy.Apply(image, options),
    cancellationToken: cancellationToken);
```

处理者**不按滤镜名做 switch**——名字未知时由工厂抛出异常。

### 族 B：IImageEnhancementStrategy

亮度、对比度等。`EnhanceImageHandler` 通过 `IImageEnhancementStrategyFactory.GetStrategy(specification.Enhancement)` 来选。

### 族 C：IImageOpsStrategy

按位运算、量化一类的操作。由 `ApplyImageOpsHandler` 来选。

### 为什么是三个接口，而不是一个？

算法的外形相似（都是 `Apply(image, options)`），但**选项类型和语义并不相同**。拆成多个族，类型才诚实，也避免一个什么都装的巨型选项袋。三者都插进同一个模板方法钩子 `Func<Image, Image>`。

### 时序：执行高斯模糊命令

```mermaid
sequenceDiagram
    participant H as ApplyFilterHandler
    participant F as ImageFilterStrategyFactory
    participant S as GaussianBlurFilterStrategy
    participant TM as ImageProcessingHandlerBase

    H->>F: GetStrategy("GaussianBlur")
    F-->>H: IImageFilterStrategy
    H->>TM: ProcessAsync(image, img => strategy.Apply(img, opts))
    TM->>TM: 临时文件、门闩、Task.Run
    TM->>S: Apply(image, options)
    S-->>TM: 模糊后的 Image
    TM-->>H: ProcessedImageModel
```

### 取舍

| 收益 | 代价 |
|------|------|
| 加一种滤镜 = 一个类加一行 DI | 许多小的策略类 |
| 单元测试模糊时不必经过 HTTP | 工厂注册必须和 API 文档保持同步 |
| 处理者保持很薄 | 滤镜名拼错会在运行时报错 |

**替代方案：** 处理者里一个 `switch`（两种滤镜时够用）；用插件程序集动态加载策略（更重）。

---

## 示例 3：Afire — 碰撞体烘焙策略

物理宽相位重建会遍历 ECS 对象，把碰撞体形状**烘焙**进加速结构。每种碰撞体组件的烘焙逻辑不同。

### 策略接口

```cpp
class IColliderBakeStrategy2D {
public:
    virtual bool Contributes(GameObject& object) const noexcept = 0;
    virtual void Bake(GameObject& object, ColliderBakeContext2D& context) const = 0;
};
```

**具体策略**（注册在 `ColliderBakeStrategies2D.cpp`）：

- `TilemapColliderBakeStrategy2D`
- `PolygonColliderBakeStrategy2D`
- `BoxColliderBakeStrategy2D`
- `CircleColliderBakeStrategy2D`

三维管道用 `IColliderBakeStrategy3D` 做同样的事（盒体、胶囊体、网格）。

### 上下文：ColliderBakePipeline2D

```cpp
class ColliderBakePipeline2D {
    void RegisterStrategy(UniquePtr<IColliderBakeStrategy2D> strategy);
    void Rebuild(GameWorld& world, float cellWorldSize,
                 Array<Collider2D>& colliders, BroadPhaseGrid2D& grid);
private:
    Array<UniquePtr<IColliderBakeStrategy2D>> strategies{};
};
```

**Rebuild 的行为：** 对每个相关对象，遍历**全部**策略；若 `Contributes(object)` 为真，就调用 `Bake`。多条策略可以并存——这里是**策略依次认领**：每条策略声明自己能处理的组件。按名字只取一个，是 ImgKit 工厂的做法。

**谁调用谁：** `PhysicsWorld2D`、`BroadPhase2D` 以及各个演示调用 `ColliderBakePipeline2D::GetDefault().Rebuild(...)`。

### 时序：重建宽相位

```mermaid
sequenceDiagram
    participant PW as PhysicsWorld2D
    participant Pipe as ColliderBakePipeline2D
    participant Box as BoxColliderBakeStrategy2D
    participant GO as GameObject

    PW->>Pipe: Rebuild(world, cellSize, colliders, grid)
    loop 每个对象
        loop 每个策略
            Pipe->>Box: Contributes(object)?
            alt 有贡献
                Pipe->>Box: Bake(object, context)
            end
        end
    end
```

### 测试

`ColliderBakePipelineTest` 注册 `NeverContributesStrategy2D`——用来确认管道可以扩展，同时不会烘焙不该出现的形状。

---

## 示例 4：Afire — 组件快照处理者（无状态策略）

`IComponentSnapshotHandler`（第 6 章）在源码里被标成**无状态的策略对象**：

- 每种 `ComponentKind` 一个处理者
- `TryCapture` / `TryRestore` 的算法随组件而变
- `ComponentSnapshotRegistry` 解析处理者——和 ImgKit 滤镜是同一种工厂模式

`SceneSerializer.cpp` 里的捕获顺序数组保证备忘录（Memento）是确定的，不随处理者的注册顺序变化。

---

## 示例 5：LightMediator — 通知发布策略

`INotificationPublisher` 有两种实现：

- `SequentialNotificationPublisher` — 按顺序 await
- `ParallelNotificationPublisher` — `Task.WhenAll`

**上下文：** `Mediator.PublishAsync`。**选择：** DI 的单例或作用域注册。更换扇出**算法**时，不必修改通知处理者。

---

## 示例 6：SastrugiUI — 校验器与 SQL 导出器

`ISastrugiValidator`、`IFilterSqlExporter`（`BasicFilterSqlExporter`）让校验规则和 SQL 方言可以换，`FilterEditorViewModel` 的核心保持不动。导出器内部使用访问者（Visitor）（第 11 章）——模块边界上是策略，树的遍历用访问者。

---

## 示例 7：CubelythicDB — 隐式的策略分发

`DefaultQueryExecutor` 按 `IPhysicalPlan` 的运行时类型做分发，再经 `IQueryOperatorSuite`（`DefaultQueryOperatorSuite`）委托给 `VectorizedScanOperator`、`HashAggregateOperator`、`JoinOperator`。这是**类似策略**的做法，但没有共享的 `IExecutionStrategy` 接口——计划类型封闭、且归引擎所有时，这样很务实。一旦出现第三方计划节点，改成显式策略接口会更合适。

---

## 策略与 if/else — 决策指南

| 改成策略的时机 | 保留 if/else 的时机 |
|----------------|---------------------|
| 第三种变体出现 | 永远只有两个稳定分支 |
| 算法要单独测试 | 分支只有一行 |
| 从配置、DI 或运行时名字来选择 | 编译期常量 |
| 多个调用方需要同一套策略 | 只有一个调用方，逻辑是私有的 |

---

## 策略、模板方法与工厂

| 模式 | 变化的部分 | 固定的部分 |
|------|------------|------------|
| **策略** | 整个算法对象 | 上下文里的委托调用点 |
| **模板方法** | 其中一个钩子步骤 | 基类里的骨架 |
| **工厂（Factory）** | 创建哪一种策略 | 策略接口 |

ImgKit 里：工厂选出滤镜**策略**；**模板方法**在 `Apply` 外围跑 I/O。

---

## 陷阱

- **策略接口泄漏** — 选项结构体膨胀成 40 个可空字段 → 像 ImgKit 那样拆成多个族。
- **一行代码一个策略** — 把两行的分支过度设计了。
- **选错生命周期** — 策略带很重的状态却注册成瞬态，单例就够了（策略通常无状态）。

---

## 下一章

[模板方法 →](10-template-method-chi.md)
