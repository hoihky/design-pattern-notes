---
title: ImgKit 全栈 CQRS
order: 4
---

# ImgKit：全栈 CQRS

ImgKit 是一套图像处理 Web API，外加一个工作室界面。它在各层之间组合了**命令**、**中介者**、**职责链**、**模板方法**和**策略**。这不是一份模式清单，而是因为 HTTP 图像操作共享同一套输入输出编排，像素逻辑却各不相同。

这一章跟着一次缩放请求，从浏览器点击，穿过中间件、处理器外壳，直到 PillowNet 变换。它也说明 LightMediator 和 LightMapper 怎样接在边界上。

## 端到端的用户旅程

**API 客户端这条路：**

```mermaid
sequenceDiagram
    participant Browser as 浏览器
    participant Ctrl as ImagesController
    participant Med as IMediator
    participant MW as ElapsedRequestLoggingMiddleware
    participant Handler as ResizeImageHandler
    participant Base as ImageProcessingHandlerBase
    participant Pillow as PillowNet Image

    Browser->>Ctrl: POST /api/images/resize（multipart）
    Ctrl->>Ctrl: IFormFile 变成 ImageInput
    Ctrl->>Med: SendAsync(ResizeImageCommand)
    Med->>MW: InvokeAsync（最外层中间件）
    MW->>Handler: HandleAsync（经委托链）
    Handler->>Handler: CommandModelMapper.ToSpecification
    Handler->>Base: ProcessAsync(input, transform lambda)
    Base->>Base: 校验、临时文件、获取门闩
    Base->>Pillow: Open，然后 Resize，然后 Save
    Base-->>Handler: ProcessedImageModel
    Handler-->>Ctrl: ProcessedImageResult
    Ctrl-->>Browser: File（图像字节 + X-Image-* 响应头）
```

**工作室界面这条路：** 用户在 Web 工作室里选好操作，然后 `ProcessingStudioService.ProcessAsync()` 接手。`ImageProcessingApiClient` 用 `IImageOperationRequestBuilder`（建造者）拼出 multipart 表单，打到同一个 API 端点，服务器上再走同一套中介者栈。

用户看到的是：上传图片，设置宽高，点击处理，下载结果。这套模式保证每一次操作都有日志、校验、临时文件清理，以及原生库的串行化，而这套代码不会在十一个处理器里各写一遍。

## 请求流：模式分层

```mermaid
flowchart TB
    HTTP[ImagesController] --> CMD[ResizeImageCommand：命令]
    CMD --> MED[IMediator.SendAsync：中介者]
    MED --> CHAIN[中间件管线：职责链]
    CHAIN --> LOG[ElapsedRequestLoggingMiddleware]
    CHAIN --> H[ResizeImageHandler：IRequestHandler]
    H --> MAP[CommandModelMapper：LightMapper 风格]
    H --> TMPL[ImageProcessingHandlerBase.ProcessAsync：模板方法]
    TMPL --> VAL[ImageOperationValidator]
    TMPL --> GATE[IPillowNetProcessingGate]
    TMPL --> TEMP[ITempImageFileStore]
    TMPL --> PIX[transform lambda：策略或内联操作]
    WEB[ProcessingStudioService：外观] --> BUILDER[ResizeRequestBuilder：建造者]
    BUILDER --> HTTP
```

每一层只解决一种作用力。抽掉任何一层，要么是代码被复制（去掉模板方法），要么是 HTTP 和像素耦在一起（去掉中介者）。

## 命令 + 中介者：应用核心

### 作用力

ImgKit 露出许多端点（`/resize`、`/crop`、`/filter`、`/enhance`……）。控制器的形状相似，参数和像素操作却不同。控制器不该装业务逻辑。横切关切（日志，以及将来的认证和缓存）不该要求去改每一个处理器。

### 为什么用命令

每个操作都是一条不可变的请求记录：

```csharp
public sealed record ApplyFilterCommand(ImageInput Input, string FilterName, string? Format)
    : IRequest<ProcessedImageResult>;
```

命令携带一个用例所需的**全部输入**。`ResizeImageCommand` 包含 `Image`、`Width`、`Height`、`Resampling`。处理器收到的是一份已经成形的意图，不是控制器方法签名上七个松散的参数。

**类一级的细节：** 记录类型给出值语义和简短的写法。命令住在 `ImgKit.Contracts` 里，API、Application 和测试可以共享它们，不必引用处理器。

### 为什么用中介者

控制器保持薄：

```csharp
var result = await mediator.SendAsync(new ResizeImageCommand { … }, cancellationToken);
return ToFileResult(result);
```

`IMediator.SendAsync` 从依赖注入里解析出 `IRequestHandler<ResizeImageCommand, ProcessedImageResult>`。控制器不知道 `ResizeImageHandler` 的存在。这是 HTTP 层和应用层之间的**依赖倒置**。

LightMediator 的 `Mediator.SendCore` 建起一层中间件洋葱：

```csharp
RequestHandlerDelegate<TResponse> next = ct => handler.HandleAsync(request, ct);
for (var i = middlewares.Length - 1; i >= 0; i--)
{
    var inner = next;
    next = ct => middlewares[i].InvokeAsync(request, inner, ct);
}
return await next(cancellationToken);
```

处理器是最里面的核；中间件向外包裹。注册顺序决定包裹顺序。

### 与模板方法的交互

中介者把命令交给恰好一个处理器。处理器的 `HandleAsync` 很薄：把命令映射成规格，再带着一个变换去调用 `ProcessAsync`。**命令标明用例；模板方法定义处理外壳；lambda 或策略定义像素。**

### 如果去掉命令

控制器会直接调用 `PillowNet.Image.Open`。没法测试，没有统一的请求日志，控制器会变胖。

### 如果去掉中介者

控制器会注入十一个处理器，或者按操作名做 switch。控制器知道全部处理器；要加中间件，就得改每一个控制器动作。

## 职责链：中间件

### 作用力

所有图像操作都应当记录耗时。将来可能还要加校验中间件、限流或缓存，而且不用修改 `ResizeImageHandler`、`ApplyFilterHandler` 等等。

### 为什么用职责链

```csharp
public sealed class ElapsedRequestLoggingMiddleware<TRequest, TResponse>(…)
    : IRequestMiddleware<TRequest, TResponse>
    where TRequest : IRequest<TResponse>
{
    public async Task<TResponse> InvokeAsync(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken)
    {
        var sw = Stopwatch.StartNew();
        try { return await next(cancellationToken); }
        finally
        {
            logger.LogInformation("Handled {RequestType} in {ElapsedMs}ms", …);
        }
    }
}
```

泛型中间件适用于**所有** `IRequest<TResponse>` 配对。一次注册就覆盖缩放、裁剪、滤镜和信息查询。

### 与中介者的交互

中介者在分发时，从 `GetServices<IRequestMiddleware<TRequest,TResponse>>()` 构造委托链。中间件和处理器共享同一组泛型参数。给 `ResizeImageCommand` 用的日志中间件，不会跑到无关请求上，除非你把它注册得很宽。

### 如果去掉职责链

就得把日志的 `try/finally` 复制进每一个处理器：十一份拷贝，日志格式不一致，加新操作时还会漏掉某个处理器。

## 模板方法：处理外壳

### 作用力

每一个会改像素的处理器都必须：校验输入，独占访问原生 PillowNet（它不是线程安全的），写出临时输入文件，在带超时的后台线程上跑变换，读出输出字节，删掉临时文件。只有变换本身不同。

### 为什么用模板方法

`ImageProcessingHandlerBase.ProcessAsync` 定义不变的算法：

```csharp
protected async Task<ProcessedImageModel> ProcessAsync(
    ImageInput input,
    Func<Image, Image> transform,
    string? outputFormat = null,
    CancellationToken cancellationToken = default)
{
    ImageOperationValidator.ValidateInput(input);
    using var processingScope = await processingGate.AcquireAsync(cancellationToken);
    using var timeoutSource = CreateTimeoutSource(cancellationToken);

    var inputPath = await tempFiles.WriteAsync(input.Data, input.FileName, …);
    var (outputPath, format, contentType) = ImageOutputHelper.ResolveOutput(…);

    try
    {
        return await Task.Run(
            () => ProcessOnBackgroundThread(inputPath, outputPath, format, contentType, transform),
            timeoutSource.Token);
    }
    finally
    {
        tempFiles.Delete(inputPath);
        tempFiles.Delete(outputPath);
    }
}
```

**类一级的细节：**

- `ImageOperationValidator.ValidateInput`：空数据和超大文件的共享守卫。
- `IPillowNetProcessingGate.AcquireAsync`：在并发的 HTTP 请求之间把原生库访问串行化（SemaphoreSlim 那种风格）。
- `CreateTimeoutSource`：把调用方的取消和 `MaxProcessingSeconds` 超时连在一起。
- `ProcessOnBackgroundThread`：打开图像，应用 `transform` 委托，保存，再把字节读进 `ProcessedImageModel`。
- `finally`：即使抛异常，临时文件也会被清掉。

处理器只提供 **`transform` 这个钩子**：

```csharp
// ResizeImageHandler
var model = await ProcessAsync(
    request.Image,
    image => image.Resize((specification.Width, specification.Height), resampling),
    cancellationToken: cancellationToken);
```

`InspectAsync` 是只读信息查询的姊妹模板：门闩和临时文件的模式相同，后台做的事不同。

### 与策略的交互

当变换逻辑不简单、而且可以替换时（滤镜、增强、运算），处理器把 `image => strategy.Apply(image, options)` 当作变换传进去。模板方法拥有策略**何时**运行；策略拥有**哪些**像素会变。

### 如果去掉模板方法

十一个处理器各自复制校验、门闩、临时文件、超时和清理。一处的 bug 不会在别处被修好。图像服务里这种事历史上很常见。

## 策略：像素操作

### 作用力

滤镜（Blur、GaussianBlur、Sharpen……）、增强（Brightness、Contrast……）和运算（Grayscale、Posterize、Flip……）必须能够添加，而不新增处理器类，也不新增控制器端点。

### 为什么用策略 + 工厂

三族策略，各有一个在依赖注入里注册的工厂：

| 工厂 | 接口 | 策略示例 |
|---------|-----------|-------------------|
| `ImageFilterStrategyFactory` | `IImageFilterStrategy` | `BlurFilterStrategy`、`GaussianBlurFilterStrategy` |
| `ImageEnhancementStrategyFactory` | `IImageEnhancementStrategy` | `BrightnessEnhancementStrategy`、`ContrastEnhancementStrategy` |
| `ImageOpsStrategyFactory` | `IImageOpsStrategy` | `GrayscaleOpsStrategy`、`PosterizeOpsStrategy` |

工厂在启动时建好字典：

```csharp
public ImageFilterStrategyFactory(IEnumerable<IImageFilterStrategy> strategies) =>
    _strategies = strategies.ToDictionary(s => s.Name, StringComparer.OrdinalIgnoreCase);

public IImageFilterStrategy GetStrategy(string filterName) =>
    _strategies.TryGetValue(filterName, out var strategy)
        ? strategy
        : throw new ArgumentException($"Unsupported filter '{filterName}'.");
```

**类一级的细节：** `ApplyFilterHandler` 按命令里的名称解析策略，用半径、百分比、阈值、尺寸这些参数建出 `FilterStrategyOptions`，再传给 `ProcessAsync`。要加 `SepiaFilterStrategy`，就实现 `IImageFilterStrategy` 并在依赖注入里注册。这是**开闭原则**。处理器不用改。

具名基类（`NamedImageFilterStrategy`）把 `Name` 属性集中起来，当作字典的键。

### 与命令、模板方法的交互

```
ApplyFilterCommand.FilterName
    → ApplyFilterHandler.HandleAsync
        → filterFactory.GetStrategy(name)
            → ProcessAsync(input, image => strategy.Apply(image, options))
```

命令携带**哪一种**滤镜；工厂选出**怎么做**；模板方法负责**基础设施**。

### 如果去掉策略

`ApplyFilterHandler` 会变成带着 PillowNet 调用的 `switch(filterName)`。每加一种滤镜它就长大一截，也无法单独测试。

## 适配器 + 依赖倒置：基础设施

### 作用力

应用层不能依赖临时文件路径、磁盘布局，或 PillowNet 的线程约束。API 的数据传输对象和处理器的领域模型也不一样。

### 为什么要这些抽象

- `ITempImageFileStore`：写和删临时文件（Infrastructure 用安全路径来实现）。
- `IPillowNetProcessingGate`：`PillowNetProcessingGate` 把原生访问串行化。
- `CommandModelMapper`：在命令、规格和契约结果之间做映射（LightMapper 生成的，或手工维护的映射面）。

**LightMapper 的接入：** 数据传输对象上的 `[LightMap]` 特性会生成 `ILightMapper<T,T>` 实现。处理器调用 `CommandModelMapper.ToSpecification<ResizeImageCommand, ResizeImageSpecification>(request)`，处理器方法体里没有属性拷贝循环。

### 交互

基础设施适配器坐在模板方法**下面**。处理器依赖经构造函数注入的抽象。这是第一部分里那种经典的依赖倒置。

## 外观：Web 工作室

`ProcessingStudioService` 编排上传界面、操作目录查找和 API 调用：

```csharp
public async Task<ProcessingResult> ProcessAsync(
    ImageUpload upload, string operationId, IReadOnlyDictionary<string, string> parameters, …)
{
    var operation = catalog.GetById(operationId);
    return await apiClient.ProcessAsync(operation, upload, parameters, …);
}
```

**类一级的细节：** 界面的视图模型依赖 `IProcessingStudioService`，不依赖 `HttpClient`，也不依赖 multipart 的拼装。`ImageProcessingApiClient` 藏起 HTTP 细节；`ImageOperationCatalog` 汇集 `IImageOperationRequestBuilder` 的描述符，给操作选择器用。

## 建造者：请求建造者

`ResizeRequestBuilder`、`CropRequestBuilder` 等实现 `IImageOperationRequestBuilder`：

- 露出 `Descriptor`（标识、显示名、API 端点、参数模式）。
- `AppendParameters(MultipartFormDataContent, parameters)` 添加表单字段。

**这里为什么是建造者的一种变体：** multipart 请求对每种操作都有规定的字段顺序和命名约定。建造者拼出正确的表单形状。这和 `SiteBuilder` 组装站点配置是平行的，只是落在 HTTP 客户端这一层。

## LightMediator + LightMapper：跨库集成

```
HTTP DTO --LightMapper/CommandModelMapper--> Specification --Command--> Handler
                                                      ↓
                                              模板方法 → 策略
```

- **LightMediator** 提供 `IMediator`、`IRequest<T>`、`IRequestHandler<,>`、`IRequestMiddleware<,>`，以及通知发布。
- **LightMapper** 提供编译期生成的映射器，在 API 契约和应用模型之间做类似适配器的翻译。

ImgKit 是这两个库的**消费者**。不把这一点说清楚，模式故事就是不完整的：中介者取代手写的处理器分发；LightMapper 取代手写的映射。两者都减少了样板代码，那些样板本来会把命令、模板方法和策略的结构遮住。

## 模式决策记录

| 作用力 | 选择 | 关键类 |
|-------|--------|-----------|
| 许多 HTTP 端点，流程共享 | 命令 + 中介者 | `ImagesController`、`IMediator` |
| 记录全部请求 | 中间件链 | `ElapsedRequestLoggingMiddleware` |
| 输入输出相同，像素不同 | 模板方法 + 策略 | `ImageProcessingHandlerBase`、`IImageFilterStrategy` |
| 新滤镜不必改处理器 | 策略工厂 | `ImageFilterStrategyFactory` |
| 界面发出的复杂 multipart | 请求建造者 | `IImageOperationRequestBuilder` |
| 对工作室界面藏起 HTTP | 外观 | `ProcessingStudioService` |
| 原生库的线程安全 | 适配器 / 门闩 | `IPillowNetProcessingGate` |

## 影响分析

| 去掉的模式 | 效果 |
|---------|--------|
| **命令** | 控制器变胖；测试没有统一的请求对象 |
| **中介者** | 控制器注入全部处理器；中间件无法存在 |
| **中间件链** | 日志被复制；横切功能会碰到每一个处理器 |
| **模板方法** | 临时文件、门闩、超时、清理的逻辑复制成十一份 |
| **策略 + 工厂** | 滤镜处理器里出现巨型 switch；违反开闭原则 |
| **外观（工作室）** | 视图模型手工构造 HttpClient 的 multipart |
| **建造者（请求）** | 每种操作的表单字段出错；界面和 API 耦在一起 |

生产环境里，去掉**模板方法**造成的 bug 最多：原生资源泄漏，以及 PillowNet 上的竞态。

## 下一章

[SastrugiUI 过滤编辑器 →](05-sastrugiui-filter-editor-chi.md)
