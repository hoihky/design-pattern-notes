---
title: 整洁架构实践
order: 6
---

# 整洁架构实践

整洁架构（Clean Architecture）把稳定的规则留在内圈，把框架、文件和界面这类会变的细节放在外圈，并且只允许源代码依赖指向内侧。内层说出自己需要什么；外层去接上具体技术。本章走读四个落实方式并不相同的项目——从教科书式四层拆分的 MDWeb，到契约优先的 CubelythicDB，再到用头文件划边界的 Afire。

---

## MDWeb——教科书式的四层拆分

在这套笔记所对照的代码里，MDWeb 把整洁架构摊得最清楚。

### 项目地图

```
MDWeb.Core/              ← 最内层：不引用任何其他项目
  Abstractions/          ← 15 个以上的端口接口
  Models/                ← SiteConfiguration、ContentNode、MarkdownPage
MDWeb.Application/       ← 只有用例 → 引用 Core
  Pipeline/              ← IGenerationStep 的实现
  Generation/            ← SiteGenerator 外观
  Building/              ← SiteBuilder
MDWeb.Infrastructure/    ← 适配器 → 只引用 Core
  Rendering/             ← MarkdigMarkdownRenderer
  Templating/            ← ScribanTemplateEngine
  Content/               ← FileSystemContentReader
MDWeb.Cli/               ← 组合根 → Application + Infrastructure
```

### 依赖图

```
MDWeb.Cli
  ├── MDWeb.Application ──→ MDWeb.Core
  └── MDWeb.Infrastructure ──→ MDWeb.Core
```

Application 和 Infrastructure 是**同级**。Infrastructure 不引用 Application。

### 端口 → 适配器

| 端口（`MDWeb.Core`） | 适配器（`MDWeb.Infrastructure`） | 它藏起了什么 |
|---------------------|----------------------------------|---------------|
| `IContentReader` | `FileSystemContentReader` | 扫描文件系统、解析前置元数据 |
| `IMarkdownRenderer` | `MarkdigMarkdownRenderer`、`WeChatMarkdownRenderer` | Markdig 管线怎么配置 |
| `ITemplateEngine` | `ScribanTemplateEngine` | Scriban 脚本怎么执行 |
| `IOutputWriter` | `FileSystemOutputWriter` | 创建目录、写入文件 |
| `IDocumentExporter` | `PuppeteerPdfDocumentExporter` | 用无头 Chrome 生成 PDF |
| `IHtmlPostProcessor` | `PassThroughHtmlPostProcessor`、`WeChatHtmlPostProcessor` | 按发布模式变换 HTML |

### 用例示例——RenderMarkdownStep

应用层的这一步只依赖端口：

```csharp
public sealed class RenderMarkdownStep(IMarkdownRenderer markdownRenderer) : IGenerationStep
{
    public Task ExecuteAsync(SiteContext context, CancellationToken ct)
    {
        foreach (var page in context.AllPages)
        {
            var result = markdownRenderer.Render(page.RawMarkdown);
            page.HtmlContent = result.Html;
        }
        return Task.CompletedTask;
    }
}
```

Application 里**没有** `using Markdig`。要换渲染器，改 Infrastructure 和组合根即可。

### 组合根——Program.cs

```csharp
services.AddMDWebApplication();
services.AddMDWebInfrastructure(themeDir);
```

Infrastructure 的依赖注入按主题清单挑选渲染器：

```csharp
services.AddSingleton<IMarkdownRenderer>(sp =>
    manifest.PublishMode == PublishMode.WeChat
        ? sp.GetRequiredService<WeChatMarkdownRenderer>()
        : sp.GetRequiredService<MarkdigMarkdownRenderer>());
```

**走一遍：** CLI 解析 `--theme` → 加载清单 → 注册微信版或站点版渲染器 → 流水线步骤拿到对应的策略，步骤内部不用写条件分支。

---

## ImgKit——以应用层为中心的六边形

ImgKit 的布局更务实：端口放在 `ImgKit.Application/Abstractions`，没有再单独拆一个 Core 项目。

### 分层地图

```
ImgKit.Api/           ← REST 控制器（表现层）
ImgKit.Web/           ← Blazor 工作室（表现层）
ImgKit.Application/   ← 用例、处理器、策略、抽象
ImgKit.Infrastructure/← 很薄：负责拉起 PillowNet 运行时
```

### 依赖方向

```
Api → Application、Infrastructure
Application ↛ Api、Web（没有向上的引用）
处理器 → ITempImageFileStore、IImageFilterStrategyFactory（端口定义在 Application）
```

### 瘦控制器——胖处理器

`ImagesController` 把 HTTP 收成命令：

```csharp
[HttpPost("resize")]
public async Task<IActionResult> Resize(IFormFile image, [FromForm] ResizeImageRequest request, ...)
{
    var command = new ResizeImageCommand { Image = await image.ToImageInputAsync(...), ... };
    var result = await mediator.SendAsync(command, cancellationToken);
    return ToFileResult(result);
}
```

控制器认识 HTTP（`IFormFile`）。处理器认识图像处理。**表现层和用例是分开的。**

### 跨库的端口

ImgKit 把 **LightMediator**（负责分发）和 **LightMapper**（负责 DTO 映射）当作应用层可用的基础设施——处理器不必手写属性拷贝，也不必自己解析该调用哪一个处理器。

### 一处务实的渗漏

`TempImageFileStore` 这个具体类注册在 Application 的依赖注入里——文件读写稍微进了「用例」这一圈。小应用可以接受；系统变大以后，再把它挪到 Infrastructure。

---

## CubelythicDB——契约优先的引擎

CubelythicDB 要照顾的是**库的调用方**：把一个分析引擎嵌进别人的程序。

### 程序集的圈层

```
CubelythicDB.Abstractions/   ← ICatalog、IQueryExecutor、IPhysicalPlan、IBufferPool
CubelythicDB.Core/           ← 目录实现、MemoryTable、列式存储
CubelythicDB.Query/          ← 执行引擎、物理算子
CubelythicDB.Sql/            ← SQL 文本 → 物理计划
CubelythicDB.Linq/           ← 表达式树 → 物理计划
CubelythicDB.Driver/           ← CubelythicDbEngine 组合根 + 公开 API
```

### 子系统边界上的单一职责（SRP）

| 编译器 | 职责 |
|----------|----------------|
| `ISqlCompiler` | SQL → `IPhysicalPlan` |
| `ILinqCompiler` | 表达式 → `IPhysicalPlan` |
| `IQueryExecutor` | 运行计划，返回 `IQueryResult` |

`IQueryExecutor` 的 XML 文档写着：*"SRP: parsing/planning live elsewhere."*（解析和计划活在别处。）

### CubelythicDbEngine——外观（Facade）与组合根

```csharp
public sealed class CubelythicDbEngine
{
    public ICatalog Catalog { get; }
    public ISqlCompiler SqlCompiler { get; }
    public ILinqCompiler LinqCompiler { get; }
    public IQueryExecutor Executor { get; }

    public static CubelythicDbEngine CreateDefault(ICatalog catalog)
    {
        var buffers = new HybridBufferPool();
        return new CubelythicDbEngine(catalog, buffers, buffers,
            new DefaultQueryExecutor(new DefaultQueryOperatorSuite()), new DefaultSqlCompiler(), new DefaultLinqCompiler(),
            NoOpSpillWriter.Instance);
    }
}
```

调用方写 `engine.ExecuteSqlAsync("SELECT ...")`，不必自己 `new DefaultSqlCompiler()`。

### IExecutionContext——依赖倒置（DIP）打成一包

算子收到的执行期依赖，收成一个端口：

```csharp
public interface IExecutionContext
{
    ICatalog Catalog { get; }
    IBufferPool BufferPool { get; }
    IAlignedBufferPool AlignedBufferPool { get; }
    ISpillWriter SpillWriter { get; }
    CancellationToken CancellationToken { get; }
}
```

测试可以注入内存目录和 `NoOpSpillWriter.Instance`，算子代码不用改。

---

## Afire——C++ 里的整洁架构

Afire 不用 .NET 程序集，用**头文件充当公开契约**。

### 布局

```
include/afire/     ← 公开 API（IEngineContext、IGame、IShape2D、IUiBackend）
src/afire/         ← Vulkan、GLFW 以及各种实现（游戏不得引用这里）
```

### 给游戏用的依赖倒置

游戏实现 `IGame`，并收到 `IEngineContext`：

```cpp
class IEngineContext {
    virtual Window& GetWindow() = 0;
    virtual IInput& GetInput() = 0;
    virtual Scene* TryGetScene() noexcept = 0;
};
```

演示代码从不 `#include` Vulkan 的头文件。`Engine` 拥有各个子系统；`EngineContext` 实现这层外观。

### 文档里写明的取舍

Afire 的编程指南写着：**游戏依赖 `IGame` / `IEngineContext`，不依赖 `VulkanRenderer`。**

依赖规则相同，只是换成了本地代码的写法。

---

## SastrugiUI——按包分层（不是领域上的整洁架构）

SastrugiUI 是一套 **UI 框架**，不是业务应用。分层是横向的：

```
SastrugiUI.Core → SastrugiUI → SastrugiUI.Data / SastrugiUI.Diagram
```

`ISastrugiColorPalette`、`IVirtualGridDataSource`、`IEdgePathComputer` 是**框架的扩展端口**——给主题和路由留出开闭原则（OCP）的扩展点，不是企业领域模型。

它教的仍然是**模块化的表现层架构**。

---

## 对照

| 项目 | 内圈 | 组合根 | 最适合用来讲什么 |
|---------|-----------|------------------|---------------------|
| MDWeb | `MDWeb.Core` | `MDWeb.Cli/Program.cs` | 严格的四层整洁架构 |
| ImgKit | Application 中的抽象 | `ImgKit.Api/Program.cs` | 命令查询职责分离（CQRS）与务实的六边形 |
| CubelythicDB | `CubelythicDB.Abstractions` | `CubelythicDbEngine.CreateDefault` | 引擎 / 库形态的整洁架构 |
| Afire | `include/afire/` | `main.cpp` / `Engine` 构造函数 | C++ 中的依赖倒置 |
| SastrugiUI | `SastrugiUI.Core` | 演示项目的 `App.axaml` | UI 包怎样模块化 |

命令查询职责分离（CQRS）把「改变状态」和「读取状态」拆成不同的操作。ImgKit 用处理器把这两类操作分开，同时仍保持端口在内、技术细节在外。

## 下一章

[命令查询职责分离（CQRS）基础 →](07-cqrs-fundamentals-chi.md)
