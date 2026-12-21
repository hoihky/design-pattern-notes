---
title: 依赖倒置原则
order: 6
---

# 依赖倒置原则（DIP）

> *高层模块不应当依赖低层模块。双方都应当依赖抽象。抽象不应当依赖细节。*

— Robert C. Martin

依赖倒置原则（DIP）是让**依赖注入**、**可测试性**以及大多数设计模式成为可能的那条原则。应用逻辑依赖接口；基础设施在组合根里实现它们。

## 核心想法

```
没有 DIP：应用层 → Markdig、File.ReadAllText、PuppeteerSharp
有了 DIP：应用层 → IMarkdownRenderer、IContentReader、IDocumentExporter
          基础设施 → 具体实现
```

依赖箭头**朝内**，指向领域抽象，而不是朝外指向框架。

### DIP 的两半

1. **高层模块不应当依赖低层模块**——`RenderMarkdownStep` 不应当引入 Markdig 的类型。
2. **抽象不应当依赖细节**——`IMarkdownRenderer` 住在 `MDWeb.Core` 里；它不引用 Markdig 的 `MarkdownPipeline`。

两边都依赖这份抽象。基础设施通过实现接口来“依赖”它——契约归接口所有，不归框架所有。

## 坏味道：在处理器里直接 new

```csharp
public class RenderMarkdownStep
{
    public void Execute(SiteContext ctx)
    {
        var pipeline = new MarkdownPipelineBuilder().UseAdvancedExtensions().Build();
        foreach (var page in ctx.AllPages)
            page.Html = Markdown.ToHtml(page.RawMarkdown, pipeline);
    }
}
```

测试必须跑 Markdig。要换成微信专用的渲染器，就得改这一步。这一步是**高层编排**，却耦到了**低层库的细节**上。

**为什么这违反 DIP：** 依赖箭头从应用代码直接指向 Markdig——和“抽象朝内”正好相反。

## 重构：注入抽象

MDWeb 的 `RenderMarkdownStep` 接收 `IMarkdownRenderer`。基础设施登记具体的渲染器，并在组合根按发布模式挑选。

### `IMarkdownRenderer`——渲染端口

**它做什么：** 把 Markdown 字符串转成 HTML，并带上标题元数据。**它为什么存在：** 应用管线不该知道转换是 Markdig 做的，还是一个为微信调过的渲染器做的。**在 DIP 里的角色：** 应用依赖这个端口；基础设施去适配 Markdig。

### 组合根里的选择

```csharp
services.AddSingleton<IMarkdownRenderer>(sp =>
    manifest.PublishMode == PublishMode.WeChat
        ? sp.GetRequiredService<WeChatMarkdownRenderer>()
        : sp.GetRequiredService<MarkdigMarkdownRenderer>());
```

**这段接线做什么：** 启动时读一次主题清单，绑定正确的渲染器实现。**它为什么住在基础设施的 DI 里：** 按发布模式做选择，是部署和配置的事，不是管线步骤的事。

应用层从不引入 Markdig 的类型。选择逻辑住在组合根（`MDWeb.Infrastructure/DependencyInjection.cs`）。

**问题 → 方案 → 走读：**

- **问题：** 管线步骤直接实例化基础设施；测试和另一种部署都换不了实现。
- **方案：** 在 Core 里定义抽象；在 Infrastructure 里登记具体类型；通过构造函数注入。
- **走读：**
  1. 命令行调用 `services.AddMDWebApplication()`，再调用 `services.AddMDWebInfrastructure(themeDir)`。
  2. 容器解析出 `SiteGenerationPipeline`，带着全部 `IGenerationStep` 实例。
  3. `RenderMarkdownStep` 收到 `IMarkdownRenderer`——容器提供 Markdig 或微信变体。
  4. 步骤执行时不知道当前是哪一个渲染器。
  5. 测试登记一个假渲染器：`services.AddSingleton<IMarkdownRenderer, FakeRenderer>()`。

**没有这一层会坏掉什么？** 每个管线测试都链接 Markdig。做微信渲染的试验就得改应用代码。应用项目去引用基础设施程序集——分层被倒过来了。

## 例子 1：MDWeb 的抽象栈

MDWeb 的 Core 程序集定义了完整的端口表面。应用负责编排；基础设施负责实现。

| 抽象 | 它抽象掉什么 | 实现 | 谁在用 |
|-------------|------------------|----------------|---------|
| `IContentReader` | 从内容目录加载 Markdown | `FileSystemContentReader` | `ReadContentStep` |
| `IMarkdownRenderer` | Markdown → HTML | `MarkdigMarkdownRenderer`、`WeChatMarkdownRenderer` | `RenderMarkdownStep` |
| `IMarkdownLinkRewriter` | 渲染前的链接规范化 | `MarkdownInternalLinkRewriter` | `NormalizeMarkdownLinksStep` |
| `ILinkRewriter` | 渲染后的 href 改写 | `InternalLinkRewriter` | `RewriteLinksStep` |
| `IHtmlPostProcessor` | 按发布配置变换 HTML | `PassThroughHtmlPostProcessor`、`WeChatHtmlPostProcessor` | `PostProcessHtmlStep` |
| `ITemplateEngine` | HTML → 最终页面 | `ScribanTemplateEngine` | `GeneratePagesStep` |
| `IOutputWriter` | 把文件写到输出目录 | `FileSystemOutputWriter` | `GeneratePagesStep`、`CopyAssetsStep` |
| `IDocumentExporter` | 生成 PDF | `PuppeteerPdfDocumentExporter` | `ExportPdfStep` |
| `IThemeManifestLoader` | 加载主题配置 | `FileSystemThemeManifestLoader` | 组合根 |

**`SiteGenerator`** 编排 `IEnumerable<IGenerationStep>`——它不知道文件系统或 Markdig 的细节。

**DIP 完好时的数据流：**

1. `ReadContentStep` → `IContentReader.ReadAsync` → 填入 `SiteContext`
2. `RenderMarkdownStep` → `IMarkdownRenderer.Render` → 填上 `HtmlContent`
3. `PostProcessHtmlStep` → `IHtmlPostProcessor.Process` → 按模式适配 HTML
4. `GeneratePagesStep` → `ITemplateEngine.Render` + `IOutputWriter.Write`
5. `ExportPdfStep` → `IDocumentExporter.Export` → 磁盘上的 PDF

每一箭都跨过一道抽象边界。把 Markdig 换成另一个引擎，只动基础设施的登记。

## 例子 2：Afire——IEngineContext

游戏和演示代码依赖一份稳定的门面，而不是那个庞大的 `Engine` 类。

### `IEngineContext`——给游戏代码用的引擎门面

**它做什么：** 通过虚方法暴露窗口、帧呈现器、输入、帧缓冲尺寸、场景渲染参数、可选的声音引擎、场景指针，以及 ImGui 层。

**它为什么存在：** 演示和游戏不该去包含 Vulkan、GLFW 或音频后端的头文件。引擎实现会变；游戏代码对着一块窄而稳定的表面来编译。

**它怎样贴合 DIP：** 高层的游戏逻辑依赖 `IEngineContext`；`EngineContext`（在引擎内部）去实现并转发。

```cpp
class IEngineContext {
public:
    virtual ~IEngineContext() = default;
    virtual Window& GetWindow() = 0;
    virtual IFramePresenter& GetFramePresenter() = 0;
    virtual IInput& GetInput() = 0;
    virtual void GetFramebufferSize(int& outWidth, int& outHeight) const = 0;
    virtual SoundEngine* TryGetSoundEngine() noexcept = 0;
    virtual Scene* TryGetScene() noexcept = 0;
    virtual IImGuiLayer* TryGetImGuiLayer() noexcept = 0;
};
```

**配套的抽象：**

- **`IFramePresenter`**——把 Vulkan / OpenGL 的呈现路径抽象掉
- **`IInput`**——键盘、鼠标、手柄，游戏头文件里不出现 GLFW 类型
- **`IUiBackend`** + **`IUiControlsFactory`**——UI 工具包，消费方代码里不出现 Dear ImGui

**问题 → 方案 → 走读：**

- **问题：** 演示代码一旦包含 `Engine.hpp`，就会拖进渲染、音频、ECS 和平台头文件。
- **方案：** 把 `IEngineContext&` 传给演示的 `OnInit` / `OnTick`；引擎启动时创建 `EngineContext`。
- **走读：**
  1. 引擎构造各个子系统（窗口、呈现器、输入、声音）。
  2. `EngineContext` 实现 `IEngineContext`，持有这些引用。
  3. 演示在生命周期挂钩里收到上下文。
  4. 演示调用 `ctx.GetInput()` 做移动，调用 `ctx.TryGetScene()` 访问 ECS。
  5. 渲染参数经 `SetSceneRenderParams` 设置，不出现 Vulkan 类型。

**没有这一层会坏掉什么？** 无头的测试构建会去链接图形驱动。脚本绑定会把引擎内部暴露出去，而不是只暴露门面。换平台时，每个演示都得重写。

## 例子 3：LightMapper 与 ImgKit

LightMapper 把映射从手写的属性拷贝，倒成生成出来的、可注入的映射器。

### `ILightMapper<TSource, TDestination>`——映射端口

**它做什么：** `Map(source)` 创建并填好一个目标；`MapTo(source, destination)` 更新一个已有实例。**它为什么存在：** 处理器和服务不该塞满重复的 DTO 映射代码。**在 DIP 里的角色：** 应用依赖泛型映射器接口；源生成器产出实现。

```csharp
public interface ILightMapper<TSource, TDestination>
    where TDestination : notnull
{
    TDestination Map(TSource source);
    void MapTo(TSource source, TDestination destination);
}
```

**源生成器**发出具体的映射器类（例如源类型上标了 `[LightMapFrom(typeof(TargetDto))]` 时），以及 `AddLightMapperMappers()` 扩展方法，把每一个都登记成 `ILightMapper<TSource,TDestination>` 单例。

ImgKit 使用映射时，不必点名那些生成出来的类型：

```csharp
services.AddLightMapperMappers();
```

处理器依赖 `ILightMapper<SourceDto, TargetModel>`——从内联映射，倒成生成出来的、可测试的映射器。

**问题 → 方案 → 走读：**

- **问题：** `CommandModelMapper` 里的静态辅助方法，让处理器耦到每一种 DTO 形状上；新命令就要改中心的映射代码。
- **方案：** 用特性声明映射配对；生成器发出映射器；DI 登记抽象。
- **走读：**
  1. 开发者在命令类型上加上 `[LightMapFrom(typeof(ResizeImageSpecification))]`。
  2. 构建运行增量生成器 → 发出映射器类，以及一行 DI 登记。
  3. 处理器注入 `ILightMapper<ResizeImageCommand, ResizeImageSpecification>`。
  4. 处理器调用 `_mapper.Map(request)`，不再手工拷贝属性。
  5. 测试可以换上假映射器，也可以把生成出来的映射器单独测。

**没有这一层会坏掉什么？** 每来一条新的 API 命令，都要改共享的映射工具。处理器会引用生成出来的具体类型——编译期耦到生成器输出的名字上。单元测试想替换映射，就得改写处理器。

## 例子 4：CubelythicDB——IExecutionContext

`DefaultQueryExecutor` 依赖的是每次查询传进来的一束抽象，而不是具体的分配器或文件路径。

### `IExecutionContext`——每次查询的资源束

**它做什么：** 向执行引擎提供 `ICatalog`、`IBufferPool`、`IAlignedBufferPool`、`ISpillWriter` 和 `CancellationToken`。**它为什么存在：** 算子（扫描、连接、聚合）需要共享资源，但不该自己到全局去找。**在 DIP 和开闭原则里的角色：** 往上下文里加追踪或指标，不必改算子的签名。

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

**`CubelythicDbExecutionContext`**——`CubelythicDbEngine` 为每次查询创建的具体实现。

算子从不 `new` 具体的分配器。测试通过测试用的上下文，换上 `NoOpSpillWriter.Instance` 和内存中的目录。

**问题 → 方案 → 走读：**

- **问题：** 引擎调用 `ArrayPool.Shared` 和静态目录——测不了，也配置不了。
- **方案：** 把 `IExecutionContext` 传进每一次 `ExecuteAsync` 调用。
- **走读：**
  1. 客户端把 SQL 编译成 `IPhysicalPlan`。
  2. 引擎用目录、缓冲池、溢出写入器创建 `CubelythicDbExecutionContext`。
  3. `DefaultQueryExecutor.ExecuteAsync(plan, context)` 分派到引擎。
  4. `VectorizedScanOperator` 从 `context.AlignedBufferPool` 分配。
  5. 大的连接可能经 `context.SpillWriter` 溢出；测试使用空操作的溢出。

**没有这一层会坏掉什么？** 执行器测试会在磁盘上写临时文件。SIMD 基准测试用不了自定义的池实现。取消也无法传进算子。

## DIP 与组合根

DIP 要起作用，**总得有一个地方**把具体类型接上。那个地方就是组合根：

| 项目 | 组合根 | 接上的是什么 |
|---------|------------------|-----------------|
| MDWeb | `MDWeb.Cli/Program.cs`、`DependencyInjection.cs` | 渲染器、读取器、步骤、导出器 |
| ImgKit | `ImgKit.Web/Program.cs`、`ImgKit.Application/DependencyInjection.cs` | 策略、处理器、映射器登记 |
| CubelythicDB | `CubelythicDbEngine.CreateDefault()` | 目录、编译器、执行器、缓冲池 |
| Afire | 引擎启动 / 编辑器启动 | 上下文门面、UI 后端、快照处理器 |
| LightMediator | `LightMediatorServiceCollectionExtensions` | 中介者、发布器、处理器发现 |
| LightMapper | 生成的 `AddLightMapperMappers()` | 全部 `ILightMapper<,>` 单例 |

业务逻辑的类不应当对基础设施类型调用 `new`。只有组合根来选择：Markdig 还是微信、顺序发布器还是并行发布器、文件系统目录还是内存目录。

## DIP 与 DI 框架

- **DIP** 是一条设计原则（依赖抽象）
- **DI** 是一种手法（构造函数注入、服务定位器、工厂）
- **IoC 容器** 是一个工具（`IServiceCollection`、手工接线）

没有容器也可以遵守 DIP——通过构造函数传入接口，在 `Main` 里把对象图建起来。Afire 在 C++ 里就是这样做的：手工注册表，加上构造函数注入。

## 评审检查清单

- [ ] 高层模块是不是只从 Core / Abstractions 程序集引入抽象？
- [ ] 框架代码（Markdig、PillowNet、Vulkan）是不是被关在 Infrastructure 里？
- [ ] 我能不能用假实现做单元测试，而不碰文件系统或网络？
- [ ] 服务的全部 `new` 调用，是不是都在组合根里？

## 下一章

[实践中的 SOLID →](07-solid-in-practice-chi.md)
