---
title: 用 LightMediator 与 ImgKit 实践 CQRS
order: 8
---

# 用 LightMediator 与 ImgKit 实践 CQRS

命令查询职责分离（CQRS）在应用层的做法，是让一次请求对应一种消息、一个处理器。本章顺着完整的请求把这条路径走通：从 LightMediator 的示例 API，到 ImgKit 的图像服务，看 HTTP / 控制器怎样进到处理器，再怎样返回。

---

## LightMediator 示例——把 CQRS 从头走到尾

`lightmediator/samples/` 这个解决方案是一个很小的 API，用来演示命令、查询、通知和中间件。

### 项目分层

| 项目 | 在整洁架构中的角色 |
|---------|------------------------|
| `LightMediator.Samples.Contracts` | DTO：命令、查询、通知、结果 |
| `LightMediator.Samples.Application` | 处理器、`IOrderStore` 端口、中间件 |
| `LightMediator.Samples.Api` | 控制器、依赖注入的组合根 |

整洁架构（Clean Architecture）要求内层不依赖外层的框架。契约里**没有**处理器逻辑。Application **不**引用 ASP.NET。

### 写侧——CreateOrderCommand

**契约：**

```csharp
public sealed record CreateOrderCommand(string ProductId, int Quantity) : IRequest<CreateOrderResult>;
public sealed record CreateOrderResult(int OrderId, string ProductId, int Quantity);
public sealed record OrderCreatedNotification(int OrderId, string ProductId, int Quantity) : INotification;
```

**处理器**（`CreateOrderHandler`）：

```csharp
public sealed class CreateOrderHandler(ILogger<CreateOrderHandler> logger, IOrderStore orders)
    : IRequestHandler<CreateOrderCommand, CreateOrderResult>
{
    public Task<CreateOrderResult> HandleAsync(CreateOrderCommand request, CancellationToken cancellationToken)
    {
        var result = new CreateOrderResult(1, request.ProductId, request.Quantity);
        orders.Save(result);
        logger.LogInformation("Created order {OrderId}", result.OrderId);
        return Task.FromResult(result);
    }
}
```

**处理器做了这些事：**

1. 用命令里的数据构造 `CreateOrderResult`
2. 通过 `IOrderStore` 端口持久化（依赖倒置——存储是注入进来的，处理器里不直接拿一个 `Dictionary`）
3. 记下「已创建」
4. 把结果交回中介者

**它有意留在外面的事：** 发送分析数据、让缓存失效、给客户发邮件——那些属于通知处理器。

### 读侧——GetOrderSummaryQuery

**契约**（XML 注释写着：*"read-side query for CQRS-style GET flows"*，也就是给 CQRS 风格的 GET 用的读侧查询）：

```csharp
public sealed record GetOrderSummaryQuery(int OrderId) : IRequest<GetOrderSummaryResponse>;
public sealed record GetOrderSummaryResponse(bool Found, CreateOrderResult? Order);
```

**处理器**（`GetOrderSummaryHandler`）：

```csharp
public Task<GetOrderSummaryResponse> HandleAsync(GetOrderSummaryQuery request, CancellationToken cancellationToken)
{
    var order = orders.Get(request.OrderId);
    return Task.FromResult(new GetOrderSummaryResponse(order != null, order));
}
```

**只读**——没有 `Save`，也没有通知。`IOrderStore` 还是同一个，处理器和消息类型换了。

### 返回 Unit 的命令——DeleteOrderCommand

```csharp
public sealed record DeleteOrderCommand(int OrderId) : IRequest;
```

返回值是 `Unit`——没有抛异常就算成功。订单不存在时，`DeleteOrderHandler` 抛出 `KeyNotFoundException`。

### 通知——成功之后的副作用

**控制器**在命令成功之后发布通知：

```csharp
var result = await mediator.SendAsync(command, cancellationToken);

await mediator.PublishAsync(
    new OrderCreatedNotification(result.OrderId, result.ProductId, result.Quantity),
    cancellationToken);
```

`OrderCreatedLogHandler` 实现 `INotificationHandler<OrderCreatedNotification>`——日志和创建逻辑分开。

**为什么从控制器发布，而不是从处理器里发布？** 这是示例自己的选择，好让处理器保持单纯。另一种做法是处理器自己发布，控制器更薄。两种都可以，团队选定一种约定即可。

### 中间件——ElapsedRequestLoggingMiddleware

每一笔请求都会被包一层：

```csharp
public async Task<TResponse> InvokeAsync(TRequest request, RequestHandlerDelegate<TResponse> next, CancellationToken ct)
{
    var sw = Stopwatch.StartNew();
    try { return await next(ct); }
    finally { logger.LogInformation("Handled {Request} in {Elapsed}ms", typeof(TRequest).Name, sw.ElapsedMilliseconds); }
}
```

注册成开放泛型：`AddOpenRequestMiddleware(typeof(ElapsedRequestLoggingMiddleware<,>))`。

### 时序——创建订单

```mermaid
sequenceDiagram
    participant API as OrdersController
    participant Med as Mediator
    participant MW as LoggingMiddleware
    participant CH as CreateOrderHandler
    participant Store as IOrderStore
    participant NH as OrderCreatedLogHandler

    API->>Med: SendAsync(CreateOrderCommand)
    Med->>MW: InvokeAsync
    MW->>CH: HandleAsync
    CH->>Store: Save(result)
    CH-->>API: CreateOrderResult
    API->>Med: PublishAsync(OrderCreatedNotification)
    Med->>NH: HandleAsync
```

### 依赖注入注册

```csharp
builder.Services.AddSingleton<IOrderStore, InMemoryOrderStore>();
builder.Services.AddLightMediator(registration =>
{
    registration
        .RegisterHandlersFromAssemblies(typeof(CreateOrderHandler).Assembly)
        .AddOpenRequestMiddleware(typeof(ElapsedRequestLoggingMiddleware<,>))
        .Validate();
});
```

`.Validate()` 会尽早失败：某条命令没有处理器时，启动阶段就报出来，接线错误不会拖到运行时。

---

## ImgKit——生产代码里的 CQRS 调用方

ImgKit 通过 HTTP API 处理图像，所有用例都走 LightMediator。

### 命令目录

`ImageCommands.cs` 定义了九个**命令**（修改或变换图像）和一个**查询**（读取元数据）：

| 消息 | 类型 | 返回 |
|---------|------|---------|
| `ResizeImageCommand` | 命令 | `ProcessedImageResult` |
| `CropImageCommand` | 命令 | `ProcessedImageResult` |
| `ApplyFilterCommand` | 命令 | `ProcessedImageResult` |
| …（另外 6 个） | 命令 | `ProcessedImageResult` |
| **`GetImageInfoQuery`** | **查询** | **`ImageInfoResult`** |

只有 `GetImageInfoQuery` 是只读的——查看尺寸和格式，不改像素。

### 处理器——ResizeImageHandler 走读

```csharp
public sealed class ResizeImageHandler(...)
    : ImageProcessingHandlerBase(...), IRequestHandler<ResizeImageCommand, ProcessedImageResult>
{
    public async Task<ProcessedImageResult> HandleAsync(ResizeImageCommand request, CancellationToken ct)
    {
        var spec = CommandModelMapper.ToSpecification<ResizeImageCommand, ResizeImageSpecification>(request);
        var model = await ProcessAsync(request.Image, img => PillowNetResize(img, spec), request.OutputFormat, ct);
        return CommandModelMapper.ToContract(model);
    }
}
```

**步骤说明：**

1. **命令映射成规格**——映射由 LightMapper 生成；处理器不用手抄 `Width` / `Height`
2. **ProcessAsync**（基类里的模板方法）——校验，取得 `IPillowNetProcessingGate`，写下临时文件，在后台线程做变换，读出结果，再清掉临时文件
3. **变换用的 lambda**——这一步的缩放策略由 PillowNet 执行
4. **模型映射成契约结果**——给 API 层用的边界 DTO

### 查询处理器——GetImageInfoHandler

```csharp
public async Task<ImageInfoResult> HandleAsync(GetImageInfoQuery request, CancellationToken ct)
{
    var model = await InspectAsync(request.Image, ct);
    return CommandModelMapper.ToContract(model);
}
```

这里没有 `ProcessAsync` 那种变换——`InspectAsync` 只读元数据。**查询路径更短**，因为不会产出图像字节。

### 控制器——薄的 HTTP 适配器

```csharp
[HttpPost("resize")]
public async Task<IActionResult> Resize(IFormFile image, [FromForm] ResizeImageRequest request, ...)
{
    var input = await image.ToImageInputAsync(ct);
    var command = new ResizeImageCommand { Image = input, Width = request.Width, Height = request.Height, ... };
    var result = await mediator.SendAsync(command, ct);
    return ToFileResult(result);
}

[HttpPost("info")]
public async Task<ActionResult<ImageInfoApiResponse>> Info(IFormFile image, ...)
{
    var input = await image.ToImageInputAsync(ct);
    var result = await mediator.SendAsync(new GetImageInfoQuery(input), ct);
    return Ok(CommandModelMapper.ToResponse(result));
}
```

**表现层**把 `IFormFile` 转成 `ImageInput`。**应用层**从不引用 `IFormFile`。

### ImgKit 为什么没有通知？

图像处理是**无状态**的——缩放之后没有领域事件。没有「订单已创建」，也没有缓存要失效。这里的 CQRS 是**命令处理器和查询处理器分开**，不是事件驱动架构。

### 三层模型映射

`CommandModelMapper` 接起这三层：

- **契约**——对 API 稳定的 record（`ResizeImageCommand`、`ProcessedImageResult`）
- **领域规格**——`ResizeImageSpecification`，尺寸已经校验过
- **内部模型**——`ProcessedImageModel`，带着字节数组和内容类型

没有变换参数时，查询会跳过规格这一层。

---

## 示例与 ImgKit 对照

| 方面 | LightMediator 示例 | ImgKit |
|--------|---------------------|--------|
| 存储 | 共用的 `IOrderStore` | 无状态（没有存储） |
| 通知 | 有 | 没有 |
| 命令与查询 | 2 个命令 + 1 个查询 | 9 个命令 + 1 个查询 |
| 中间件 | 记日志 | 记日志（同一类中间件） |
| 映射 | 处理器里手写 | LightMapper 的 `CommandModelMapper` |
| 表现层 | REST JSON | multipart 文件上传 |

## 下一章

[CubelythicDB 中的存储层 CQRS →](09-cqrs-cubelythicdb-chi.md)
