---
title: MDWeb 流水线架构
order: 2
---

# MDWeb：流水线架构

MDWeb 从 Markdown 文件夹生成静态站点。一条 CLI 命令背后，是若干模式在**协同工作**。作者并不是为了堆模式密度才这样写，而是因为站点生成天然会拆成四件事：组装配置、多步处理、树形内容，以及可替换的渲染后端。

这一章跟着一次完整的生成过程，从作者敲下命令，一直走到每一层模式。它说明每个类为什么存在，也分析抽掉任意一种模式之后会坏成什么样。

## 用户看到的流程

维护文档的作者运行：

```bash
dotnet run --project MDWeb.Cli -- -s ./docs -o ./site -t ./themes/default --title "My Book"
```

在作者眼里：Markdown 进去，HTML 出来，导航照着文件夹结构长出来，语法高亮能用，可选的 PDF 导出落在站点旁边。引擎盖下面，`Program.cs` 解析标志，`SiteBuilder` 校验配置，`SiteGenerator` 编排九个流水线步骤，基础设施适配器再去跟 Markdig、Scriban 和文件系统说话。

**这本书就是用 MDWeb 做出来的。** 你正在读的 `design-pattern-notes` 仓库，正是同一条流水线处理过的 Markdown。`part05-combining/` 变成 HTML，靠的就是这里描述的那些模式。这是一个反过来说明自己的例子。

## 端到端的用户旅程

```mermaid
sequenceDiagram
    participant Author as 作者
    participant CLI as Program.cs
    participant Builder as SiteBuilder
    participant Facade as SiteGenerator
    participant Chain as SiteGenerationPipeline
    participant Steps as IGenerationStep 共九个
    participant FS as FileSystem

    Author->>CLI: mdweb -s ./docs -o ./site
    CLI->>Builder: WithSource().WithOutput().Build()
    Note over Builder: 加载 ThemeManifest，校验路径
    CLI->>Facade: GenerateAsync(config)
    Facade->>FS: CleanOutputDirectory()
    Facade->>Chain: ExecuteAsync(SiteContext)
    loop 按依赖注入的顺序执行每一步
        Chain->>Steps: ExecuteAsync(context)
        Steps->>FS: 读取、写入、变换
    end
    Facade-->>Author: GenerationResult（页数、耗时）
```

**顺着代码一步一步看：**

1. **`Program.Main`** 把 `--source`、`--output`、`--theme` 等解析成一个 `CliOptions` 对象。它建好通用主机，注册 `AddMDWebApplication()` 和 `AddMDWebInfrastructure(themeDir)`，解析出 `ISiteBuilder`，再用流畅接口把它配置好。

2. **`SiteBuilder.Build()`** 是闸门。源目录、输出目录或主题缺了，它就抛异常；它解析出完整路径，调用 `IThemeManifestLoader.Load()` 读取 `theme.json`，再经 `SiteFooterResolver` 解析页脚 HTML。产出是一份可以视为不可变的 `SiteConfiguration`，下游步骤需要的东西都在上面。

3. **`SiteGenerator.GenerateAsync()`** 创建 `SiteContext { Configuration = config }`，按需要清理输出目录，然后等待 `pipeline.ExecuteAsync(context)`。成功之后，它读取 `context.AllPages.Count`，以及可能存在的 `PdfOutputPath`。

4. **`SiteGenerationPipeline.ExecuteAsync()`** 按注册顺序遍历 `IEnumerable<IGenerationStep>`。除了共享的 `SiteContext`，没有任何一步知道自己的邻居是谁。

5. 各步按顺序改写 `SiteContext`：建起组合树，规范化链接，把 Markdown 渲染成 HTML，改写输出里的链接，对 HTML 做后处理，加载 Scriban 模板，生成套好布局的页面，复制资源，并按需导出 PDF。

作者看到的是每一步一行进度日志（`Running step: Read Content`、`Running step: Render Markdown`，以此类推），最后是一条带页数的成功消息。

## 模式地图：看交互，不看孤立的盒子

```mermaid
flowchart TB
    CLI[Program.cs：组合根] --> BUILD[SiteBuilder：建造者]
    BUILD --> CONFIG[SiteConfiguration]
    CONFIG --> FACADE[SiteGenerator：外观]
    FACADE --> CTX[SiteContext：共享状态]
    FACADE --> CHAIN[SiteGenerationPipeline：职责链]
    CHAIN --> READ[ReadContentStep]
    READ --> COMP[ContentFolder / MarkdownPage：组合]
    READ --> NAV[NavigationBuilder：遍历树]
    CHAIN --> RENDER[RenderMarkdownStep]
    RENDER --> ADAPT[IMarkdownRenderer：策略 + 适配器]
    CHAIN --> POST[PostProcessHtmlStep]
    POST --> POSTSTRAT[IHtmlPostProcessor：策略]
    CHAIN --> GEN[GeneratePagesStep]
    GEN --> TMPL[ITemplateEngine：策略]
    GEN --> NAV
    DI[DependencyInjection.cs] --> CHAIN
    DI --> ADAPT
```

图上的箭头表示**数据怎么流**，不只是谁包含谁。建造者产出的 `SiteConfiguration` 流入外观，外观创建 `SiteContext`。职责链读写 `SiteContext`。`ContentFolder` 里的组合结构在第 1 步建好，到第 7 步才被消费（`GeneratePagesStep` 调用 `NavigationBuilder.Build(context.Root, …)`）。策略的选择发生在 `AddMDWebInfrastructure` 的依赖注入注册时刻，任何步骤开始跑之前就已经定下来了。

## 1. 建造者：把配置装起来

### 作用力

站点生成接受很多可选参数：源路径和输出路径、主题、标题、描述、PDF 导出模式、页脚 HTML 或页脚文件，以及是否把 Markdown 链接直接改写回磁盘。十二个参数的构造函数很脆；带公开 setter 的 `SiteConfiguration` 又会放出半初始化的对象。

### 为什么用建造者

`SiteBuilder` 用流畅接口收集选项，再在 `Build()` 里一次性校验：

```csharp
public sealed class SiteBuilder(IThemeManifestLoader themeManifestLoader) : ISiteBuilder
{
    // private fields for each option…

    public ISiteBuilder WithSource(string sourceDirectory) { … return this; }
    public ISiteBuilder WithPdfExport(string? outputFilePath, bool pdfOnly = false) { … return this; }

    public SiteConfiguration Build()
    {
        if (string.IsNullOrWhiteSpace(_sourceDirectory))
            throw new InvalidOperationException("Source directory is required.");
        // …
        var themeManifest = themeManifestLoader.Load(themeDirectory);
        return new SiteConfiguration { … ThemeManifest = themeManifest, … };
    }
}
```

**类一级的细节：** 只有 `Build()` 会碰到 `IThemeManifestLoader`。CLI 代码从不直接加载主题，它调用 `WithTheme()`，让建造者去解析清单。这样，主题解析（文件系统布局、`PublishMode` 枚举）就不会漏进 `Program.cs`。`SiteFooterResolver.Resolve()` 在这里把内联页脚 HTML 和页脚文件路径合并，流水线步骤收到的是单独一个 `FooterHtml` 字符串。

### 与外观、职责链的交互

建造者产出的是 **`SiteConfiguration`**，它是整条流水线的**只读输入**。步骤不会再回调建造者。你要加一个新的 CLI 标志，就扩展 `ISiteBuilder`、`SiteBuilder`，必要时再加一个新步骤。你不用去改 `SiteGenerator`。

### 如果去掉建造者

没有建造者，`Program.cs` 就得手工构造 `SiteConfiguration`，校验和主题加载会被复制出去。每多一个选项，就会同时摊到 CLI 解析、校验，以及每一个构造配置的测试里。建造者把“一份合法配置”收成一个概念。

## 2. 外观：SiteGenerator

### 作用力

调用方（CLI、监视服务、测试）想要的是“生成这个站点”，不是“先跑 ReadContent，再跑 NormalizeMarkdownLinks，然后再……”。那九个步骤是实现细节。

### 为什么用外观

`SiteGenerator` 实现 `ISiteGenerator`，真正有意义的方法只有一个：

```csharp
public async Task<GenerationResult> GenerateAsync(SiteConfiguration configuration, …)
{
    outputWriter.SetOutputDirectory(configuration.OutputDirectory);
    // clean or create output directory based on PDF mode…
    var context = new SiteContext { Configuration = configuration };
    await pipeline.ExecuteAsync(context, cancellationToken);
    return GenerationResult.Ok(…, context.AllPages.Count, …, context.PdfOutputPath);
}
```

**类一级的细节：** 外观拥有**编排层面的关切**，这些不该落到任何单个步骤头上：按 `PdfExportOptions` 决定是 `CleanOutputDirectory` 还是 `CreateDirectory`，用秒表计时，把异常翻译成 `GenerationResult.Fail`，以及把页数写成结构化日志。它注入的是 `SiteGenerationPipeline`、`IOutputWriter` 和 `ILogger<SiteGenerator>`，它不注入单个步骤。

### 与职责链的交互

外观创建 `SiteContext`，然后把工作全部交给流水线。它从不挑选渲染器或模板引擎。那件事在依赖注入注册时，已经根据 `ThemeManifest.PublishMode` 决定了。

### 如果去掉外观

CLI 会直接调用 `SiteGenerationPipeline.ExecuteAsync`，并把清理输出、错误处理和结果打包再写一遍。监视模式和测试会把这段逻辑复制走。外观是“生成”这个动作稳定的**应用入口**。

## 3. 组合：内容树

### 作用力

文档住在嵌套文件夹里。侧边栏导航必须照着这层层次来。页面发现必须找出所有 `.md` 文件，不管嵌套多深。系统不该再维护一份会和文件系统逐渐走样的 `navigation.yaml`。

### 为什么用组合

```csharp
public abstract class ContentNode
{
    public required string Name { get; init; }
    public required string RelativePath { get; init; }
    public string? Title { get; set; }
    public int Order { get; set; }
}

public sealed class ContentFolder : ContentNode
{
    public List<ContentNode> Children { get; } = [];
}

public sealed class MarkdownPage : ContentNode
{
    public required string SourceFilePath { get; init; }
    public string RawMarkdown { get; set; } = string.Empty;
    public string HtmlContent { get; set; } = string.Empty;
    // …
}
```

**类一级的细节：** `ContentFolder` 是组合节点，它持有异构的 `ContentNode` 子节点（文件夹或页面）。`MarkdownPage` 是叶子，它带着流水线会改写的可变状态（`RawMarkdown` 变成 `HtmlContent`）。两者共享 `Name`、`RelativePath`、`Title`、`Order`，所以导航和排序可以统一处理。

`ReadContentStep` 通过 `IContentReader.ReadAsync()` 设置 `context.Root`（基础设施去走文件系统），再调用 `NavigationBuilder.CollectPages(context.Root, context.AllPages)`，把叶子摊平成一份列表，给那些不必递归树、只要遍历全部页面的步骤用。

`NavigationBuilder.Build()` 递归地把组合映射成 `NavigationItem`：文件夹变成分组节点（`Url = null`），页面变成链接（`Url = page.OutputRelativePath`）。`GeneratePagesStep` 对每一页调用它，用来高亮当前导航项。

### 与职责链的交互

组合结构在**第 1 步**建好，在**第 7 步**被消费。中间步骤（`RenderMarkdownStep`、`RewriteLinksStep`）遍历的是 `context.AllPages` 这份扁平列表，为的是效率。树的形状对导航有意义，对 Markdown 渲染没有意义。

### 如果去掉组合

你得同时维护两套结构：一份文件列表，外加一份导航配置。加一个文件夹就要改两个地方。组合让**文件系统的层次成为结构的唯一事实来源**。

## 4. 职责链：流水线步骤

### 作用力

生成有九个有序阶段，职责各不相同。阶段应当可以单独测试、单独注册、单独扩展（例如加一个站点地图步骤），而且不用去改编排者。

### 为什么用职责链

```csharp
public sealed class SiteGenerationPipeline(IEnumerable<IGenerationStep> steps, …)
{
    public async Task ExecuteAsync(SiteContext context, …)
    {
        foreach (var step in steps)
        {
            logger.LogInformation("Running step: {StepName}", step.Name);
            await step.ExecuteAsync(context, cancellationToken);
        }
    }
}
```

每一步实现 `IGenerationStep`，带有 `Name` 和 `ExecuteAsync(SiteContext, CancellationToken)`。`DependencyInjection.AddMDWebApplication()` 里的注册顺序**就是**执行顺序：

| 顺序 | 类 | 职责 |
|-------|-------|----------------|
| 1 | `ReadContentStep` | 扫描文件系统，建成组合树，收集页面，识别首页 |
| 2 | `NormalizeMarkdownLinksStep` | 修正源文件里的 `.md` 链接目标（可选写回磁盘） |
| 3 | `RenderMarkdownStep` | 经 `IMarkdownRenderer` 把 Markdown 变成 HTML |
| 4 | `RewriteLinksStep` | 在渲染结果里把 `.md` 改成 `.html` |
| 5 | `PostProcessHtmlStep` | 经 `IHtmlPostProcessor` 按发布模式变换 HTML |
| 6 | `LoadThemeStep` | 从主题目录加载 Scriban 模板 |
| 7 | `GeneratePagesStep` | 用布局包住内容，写出 HTML 文件 |
| 8 | `CopyAssetsStep` | 复制 CSS、JS、字体 |
| 9 | `ExportPdfStep` | 可选的 Puppeteer PDF 导出 |

**类一级的细节：** `SiteContext` 是**共享的可变累加器**。`ReadContentStep` 写入 `Root` 和 `AllPages`。`RenderMarkdownStep` 改写每个 `MarkdownPage.HtmlContent`。`GeneratePagesStep` 读入全部状态，再经 `IOutputWriter` 写出。步骤之间只通过 `SiteContext` 通信。这是职责链的共享状态变体，不是链表那种“处理或传递”的变体，但作用力相同：由单一职责的处理器做顺序处理。

`GeneratePagesStep` 和其他步骤里的 `SiteGenerationGuard.ShouldGenerateSite(context)` 会尊重 `PdfExportOptions.PdfOnly`。用户只要 PDF 时，HTML 生成会被跳过。

### 与策略、适配器的交互

单个步骤把**变化**委托给注入进来的策略：

- `RenderMarkdownStep` 遍历页面，调用 `markdownRenderer.Render(page.RawMarkdown)`。它不知道 Markdig 的存在。
- `PostProcessHtmlStep` 按发布模式选择后处理器。
- `GeneratePagesStep` 调用 `templateEngine.RenderAsync(templateName, model)`。Scriban 藏在 `ITemplateEngine` 后面。

### 如果去掉职责链

全部生成逻辑会掉进 `SiteGenerator`，或者掉进一个 `GenerateEverything()` 方法里：几百行，无法单独测试，也违反开闭原则。加一个站点地图步骤就得去改那块巨石。职责链让**每个阶段都成为一个类**，你可以用一份伪造的 `SiteContext` 对它做单元测试。

## 5. 策略 + 适配器：渲染与模板

### 作用力

发布模式有两种：标准文档站，以及微信公众号文章。它们需要不同的 Markdown 管线（语法高亮与内联样式）、不同的 HTML 后处理，链接行为也可能不同。第三方库（Markdig、Scriban）不能漏进 `MDWeb.Application`。

### 为什么用策略

核心抽象住在 `MDWeb.Core`：

- `IMarkdownRenderer`：Markdown 字符串变成 HTML 加标题列表
- `IHtmlPostProcessor`：HTML 字符串变成变换后的 HTML
- `ITemplateEngine`：模板名加模型变成最终 HTML

基础设施提供具体策略：

- `MarkdigMarkdownRenderer`：使用 `MarkdownPipelineFactory.CreateSitePipeline()`，并抽出标题供目录使用
- `WeChatMarkdownRenderer`：给可直接粘贴的文章用的另一套管线
- `PassThroughHtmlPostProcessor` 与 `WeChatHtmlPostProcessor`
- `ScribanTemplateEngine`：包住 Scriban 模板引擎

**适配器这一面：** `MarkdigMarkdownRenderer` 把 Markdig 的 `Markdown.Parse` / `Markdown.ToHtml` API 适配成 MDWeb 的 `MarkdownRenderResult`。应用代码依赖 `IMarkdownRenderer`，不依赖 Markdig 的类型。

### 为什么由依赖注入来选策略

```csharp
services.AddSingleton<IMarkdownRenderer>(sp =>
    manifest.PublishMode == PublishMode.WeChat
        ? sp.GetRequiredService<WeChatMarkdownRenderer>()
        : sp.GetRequiredService<MarkdigMarkdownRenderer>());
```

组合根在**启动时读一次** `ThemeManifest.PublishMode`，把正确的渲染器绑上去。流水线步骤注入 `IMarkdownRenderer`，它们从不按发布模式分支。这是**经由依赖注入的策略**，不是运行时的 `switch`。

### 与建造者、职责链的交互

`SiteBuilder.Build()` 把 `ThemeManifest` 装进 `SiteConfiguration`。基础设施的依赖注入在注册服务时读的是同一份清单。`RenderMarkdownStep` 和 `PostProcessHtmlStep` 消费已经绑定好的策略，并不知道它是怎么被选中的。

### 如果去掉策略和适配器

`RenderMarkdownStep` 会直接引用 Markdig。要换成微信模式，就得在每一步里写 `if (weChat)`。测试渲染就得把 Markdig 拉起来，而不能注入一个假的 `IMarkdownRenderer`。第三方 API 一变，就会波及应用层，这违反依赖倒置。

## 6. 依赖倒置：分层

```
MDWeb.Core          → 抽象（IGenerationStep、IMarkdownRenderer），模型（ContentNode、SiteContext）
MDWeb.Application   → 流水线步骤、SiteGenerator、SiteBuilder、NavigationBuilder
MDWeb.Infrastructure → Markdig、Scriban、文件系统 I/O、Puppeteer PDF
MDWeb.Cli           → 组合根（Host + 依赖注入注册）
```

**这层拆分对模式组合为什么重要：** 模式住在不同的层。建造者和外观是应用层的协调。组合模型在核心层。适配器在基础设施层。职责链的接口在核心层，步骤实现在应用层。有了这层划分，你可以用测试代码里定义的假渲染器来测试 `RenderMarkdownStep`，不必引用 Infrastructure。

## 模式交互小结

| 从 | 到 | 交接物 |
|------|-----|---------|
| 建造者 | 外观 | `SiteConfiguration` |
| 外观 | 职责链 | 带配置的 `SiteContext` |
| ReadContentStep | 组合 | `context.Root`、`context.AllPages` |
| RenderMarkdownStep | 策略 | 每一页的 `HtmlContent` |
| GeneratePagesStep | 组合 + 策略 | 导航来自树，布局来自模板 |
| 依赖注入组合根 | 策略 | 在启动时绑定渲染器与后处理器 |

## 影响分析：去掉一种模式

| 去掉的模式 | 立刻的效果 | 向下游的连锁反应 |
|---------|------------------|-------------------|
| **建造者** | CLI 手工构造配置 | 校验被复制；主题加载散落各处 |
| **外观** | CLI 直接调用流水线 | 输出准备和错误处理在监视模式和测试里被复制 |
| **组合** | 只剩扁平文件列表 | 导航配置和文件夹逐渐走样；没有层次化目录 |
| **职责链** | 生成器变成巨石 | 违反开闭原则；不能独立添加或测试步骤 |
| **策略** | Markdig 类型进入 Application | 发布模式变成每一步里的 `if/else`；测试和 Markdig 耦在一起 |
| **适配器** | 与去掉策略相同 | 第三方 API 跨层泄漏 |
| **依赖倒置的分层** | 核心层引用 Markdig | 不能替换基础设施，也不能单独测试应用层 |

日常维护里，去掉**职责链**伤得最重。它是脊柱，其他模式都通过 `SiteContext` 接在它上面。

## 教训

| 作用力 | 选用的模式 | 关键类 |
|-------|----------------|-----------|
| 许多可选的配置字段 | 建造者 | `SiteBuilder` |
| 藏起多步生成 | 外观 | `SiteGenerator` |
| 文件系统即导航 | 组合 | `ContentFolder`、`MarkdownPage` |
| 彼此独立的生成阶段 | 职责链 | `SiteGenerationPipeline`、`IGenerationStep` |
| 多种发布目标 | 策略 | `IMarkdownRenderer`、`IHtmlPostProcessor` |
| 第三方 Markdown 库 | 适配器 | `MarkdigMarkdownRenderer` |
| 可测试的边界 | 依赖倒置 | 四个项目的拆分 |

## 下一章

[Spark 游戏引擎分层 →](03-spark-engine-chi.md)
