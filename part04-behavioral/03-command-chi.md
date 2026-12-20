---
title: 命令
order: 3
---

# 命令

**意图：** 请求不再是当场的一次调用，而是一份可以拿着走的对象。客户用不同的请求对象来区分要做的事；这份对象也能进队列、写进日志，或者为撤销留出位置。

## 行为问题：动作是过程，还是动作是对象

朴素设计把**方法**铺得到处都是：`orderService.Create(...)`、`imageService.Resize(...)`、`filterEditor.AddGroup()`。调用方依赖的服务接口无界增长。测试需要沉重的模拟对象。横切行为（日志、事务、校验）在每个调用点的包法都不一样。你很难**记录**、**重放**或**路由**一个动作，因为动作不是数据——它是冻在源码里的一次函数调用。

命令（Command）把这件事反过来：请求**就是一个对象**。对象携带参数（数据传输对象（DTO）的载荷）。另一样东西——调用者——决定何时、何地执行。处理者变成按请求类型注册的、单一用途的协作者。这种分离，就是「做某件事」这类工作流在行为上解耦的核心。

本仓库里的命令有三种不同味道：

1. **LightMediator / ImgKit** —— `IRequest<TResponse>` + `IRequestHandler`（带类型化响应的应用命令）。
2. **SastrugiUI** —— `System.Windows.Input.ICommand`（绑到按钮上的 UI 动作）。
3. **四人组（GoF）教科书** —— 调用者持有命令引用；命令持有接收者引用（ImgKit 的处理者继承 `ImageProcessingHandlerBase`，把接收者和执行合在一起）。

## 四人组结构（参照）

```mermaid
classDiagram
    class Command {
        <<interface>>
        +execute()
    }
    class ConcreteCommand {
        -receiver
        +execute()
    }
    class Invoker {
        -command: Command
        +setCommand(c)
        +execute()
    }
    class Receiver {
        +action()
    }
    Invoker --> Command
    ConcreteCommand --> Receiver
    ConcreteCommand ..|> Command
```

在 LightMediator 里，**具体命令（ConcreteCommand）**是那条请求记录；**execute** 是 `HandleAsync`；**调用者（Invoker）**是 `IMediator`；**接收者（Receiver）**是处理者（常常还注入了服务）。

---

## 示例 1：LightMediator —— 作为命令的 IRequest（主要例子）

LightMediator 有意做成一个**命令 + 中介者（Mediator）**库。每一条期望恰好一个处理者的应用消息，都实现 `IRequest<TResponse>`。

### 接口与角色

| 类型 | GoF 角色 | 状态 | 谁调用谁 |
|------|----------|-------|----------------|
| `IRequest<TResponse>` | 命令（标记接口 + 响应类型参数） | 具体类型上的不可变记录字段 | 由客户创建；传给 `IMediator.SendAsync` |
| `IRequest` | 以 `Unit` 为响应的命令 | 同上 | 空返回风格的命令 |
| `IRequestHandler<TRequest,TResponse>` | 接收者 + 执行逻辑 | `IOrderStore`、日志器等 | 由 `Mediator` 解析；控制器从不引用 |
| `IMediator` | 调用者接口 | — | 控制器、其他处理者调用 `SendAsync` |
| `Mediator` | 具体调用者 | `IServiceProvider`、`INotificationPublisher` | 建中间件链，分发给处理者 |
| `IRequestMiddleware<,>` | 可选的责任链（Chain of Responsibility）包装（第 2 章） | 日志器等 | 包住对处理者的调用 |

```csharp
public interface IRequest<out TResponse> { }

public interface IRequestHandler<in TRequest, TResponse>
    where TRequest : IRequest<TResponse>
{
    Task<TResponse> HandleAsync(TRequest request, CancellationToken cancellationToken);
}
```

### 示例命令定义

契约放在一个薄程序集（`LightMediator.Samples.Contracts`）里：

```csharp
public sealed record CreateOrderCommand(string ProductId, int Quantity) : IRequest<CreateOrderResult>;

public sealed record CreateOrderResult(int OrderId, string ProductId, int Quantity);

public sealed record OrderCreatedNotification(int OrderId, string ProductId, int Quantity) : INotification;
```

这条命令是**纯 DTO**：没有行为，容易序列化、校验和记日志。响应类型编在接口里（`IRequest<CreateOrderResult>`），所以 `SendAsync` 返回 `CreateOrderResult`，不必转型。

### 处理者（接收者）

`CreateOrderHandler` 持有 **`IOrderStore`**（订单的持久状态）和 **`ILogger`**。它是唯一知道怎样从命令载荷创建订单的类：

```csharp
public sealed class CreateOrderHandler(IOrderStore orders, ILogger<CreateOrderHandler> logger)
    : IRequestHandler<CreateOrderCommand, CreateOrderResult>
{
    public Task<CreateOrderResult> HandleAsync(CreateOrderCommand request, CancellationToken cancellationToken)
    {
        var id = 1; // sample assigns fixed id
        var result = new CreateOrderResult(id, request.ProductId, request.Quantity);
        orders.Save(result);
        logger.LogInformation("Created order {OrderId} for {ProductId}", id, request.ProductId);
        return Task.FromResult(result);
    }
}
```

**谁调用谁：** `OrdersController` 从不直接调用 `CreateOrderHandler`。`Mediator.SendAsync` 按封闭泛型 `IRequestHandler<CreateOrderCommand, CreateOrderResult>`，从依赖注入（DI）里解析处理者。

### 调用者路径：控制器 → 中介者 → 处理者

```csharp
[HttpPost]
public async Task<ActionResult<CreateOrderResult>> Create([FromBody] CreateOrderRequest body, CancellationToken cancellationToken)
{
    var command = new CreateOrderCommand(body.ProductId, body.Quantity);
    var result = await mediator.SendAsync(command, cancellationToken);

    await mediator.PublishAsync(
        new OrderCreatedNotification(result.OrderId, result.ProductId, result.Quantity),
        cancellationToken);

    return Ok(result);
}
```

注意**命令与通知的分离**：创建订单是命令（恰好一个处理者，类型化的结果）。宣布成功是观察者（Observer）/ 中介者的发布（零个或多个处理者）——第 5 章和第 7 章会讲。

### 时序走读：POST /api/orders

```mermaid
sequenceDiagram
    participant Client as HTTP 客户端
    participant Ctrl as OrdersController
    participant Med as Mediator
    participant MW as 中间件链
    participant H as CreateOrderHandler
    participant Store as InMemoryOrderStore

    Client->>Ctrl: POST { productId, quantity }
    Ctrl->>Ctrl: new CreateOrderCommand(...)
    Ctrl->>Med: SendAsync(command)
    Med->>MW: 组合好的 next()
    MW->>H: HandleAsync(command)
    H->>Store: Save(result)
    H-->>MW: CreateOrderResult
    MW-->>Med: result
    Med-->>Ctrl: result
    Ctrl->>Med: PublishAsync(OrderCreatedNotification)
    Ctrl-->>Client: 200 + JSON 正文
```

### 空返回命令

`DeleteOrderCommand` 实现 `IRequest<Unit>`。`Unit` 用来占住「没有有意义的返回值」这个位置，同时让 `SendAsync` 保持泛型。处理者在副作用完成之后返回 `Task.FromResult(Unit.Value)`。

### 为什么这是命令（不只是依赖注入）

- **参数化：** 控制器只依赖 `IMediator`——一次注入覆盖全部操作。
- **单一职责：** 每个处理者是一个用例；没有带着十二个方法的臃肿 `IOrderService`。
- **可扩展：** 新命令 = 新记录 + 新处理者 + DI 注册；除非要暴露新端点，否则不用改控制器。
- **管道：** 中间件统一对待所有请求（日志、校验）。
- **将来的撤销：** 命令对象可以压进历史栈；处理者逻辑已经隔离在 `HandleAsync` 里。

### 取舍

| 收益 | 代价 |
|---------|------|
| 薄控制器、可测试的处理者 | 类型更多（每个用例一条命令加一个处理者） |
| 类型安全的分发 | `Mediator` 里用反射做封闭泛型分发 |
| 统一的横切中间件 | 调试时多一层间接 |

**替代做法：** 直接注入服务（增删改查 CRUD 应用更简单）；只用领域事件（没有请求 / 响应）；各自一条总线的命令查询职责分离（CQRS）（更重）。LightMediator 瞄准的是进程内的应用层，中介者加命令正好落在这个区间。

---

## 示例 2：ImgKit —— 端到端的图像命令

ImgKit 把同一套 LightMediator 命令模型用到**二进制图像操作**上。每个 HTTP 端点对应一种命令类型和一个处理者。

### 命令层

命令放在 `ImgKit.Contracts.Images`，实现 `IRequest<ProcessedImageResult>`（查询则是 `IRequest<ImageInfoResult>`）：

```csharp
public sealed partial class ResizeImageCommand : IRequest<ProcessedImageResult>
{
    public ImageInput Image { get; init; } = null!;
    public int Width { get; init; }
    public int Height { get; init; }
    public string Resampling { get; init; } = "Bicubic";
}

public sealed partial class ApplyFilterCommand : IRequest<ProcessedImageResult>
{
    public ImageInput Image { get; init; } = null!;
    public string FilterName { get; init; } = string.Empty;
    public double? Radius { get; init; }
    // ...
}
```

命令类是带 LightMapper 特性的 **partial**：映射到内部规格，又不把领域类型暴露在 API 边界上。`ImageInput` 持有上传的字节和文件名；它跟命令对象一起走。

### 处理者层（接收者 + 模板方法，Template Method）

`ResizeImageHandler` **就是**接收者。它继承 `ImageProcessingHandlerBase`（模板方法），并实现 `IRequestHandler<ResizeImageCommand, ProcessedImageResult>`：

```csharp
public sealed class ResizeImageHandler(...) 
    : ImageProcessingHandlerBase(tempFiles, processingGate),
      IRequestHandler<ResizeImageCommand, ProcessedImageResult>
{
    public async Task<ProcessedImageResult> HandleAsync(ResizeImageCommand request, CancellationToken cancellationToken)
    {
        var specification = CommandModelMapper.ToSpecification<...>(request);
        ImageOperationValidator.ValidateDimensions(specification.Width, specification.Height);

        var model = await ProcessAsync(
            request.Image,
            image => image.Resize((specification.Width, specification.Height), resampling),
            cancellationToken: cancellationToken);

        return CommandModelMapper.ToContract(model);
    }
}
```

**处理者里的状态：** `ITempImageFileStore`、`IPillowNetProcessingGate`（经基类），以及滤镜 / 增强处理者上的策略（Strategy）工厂。

**协作：** `ApplyFilterHandler` 从 `IImageFilterStrategyFactory` 解析 `IImageFilterStrategy`（策略——第 9 章），把 `strategy.Apply` 当作 `transform` 钩子传给 `ProcessAsync`。

### 控制器（客户 / 调用者的调用方）

`ImagesController` 只依赖 `IMediator`：

```csharp
public sealed class ImagesController(IMediator mediator) : ControllerBase
{
    [HttpPost("resize")]
    public async Task<IActionResult> Resize(IFormFile image, [FromForm] ResizeImageRequest request, ...)
    {
        var input = await image.ToImageInputAsync(cancellationToken);
        var command = new ResizeImageCommand { Image = input, Width = request.Width, ... };
        var result = await mediator.SendAsync(command, cancellationToken);
        return ToFileResult(result);
    }
}
```

控制器从 HTTP 原语**构造**命令；它并不缩放图像。

### 全栈时序：POST /api/images/apply-filter

```mermaid
sequenceDiagram
    participant API as ImagesController
    participant Med as IMediator
    participant Log as ElapsedRequestLoggingMiddleware
    participant H as ApplyFilterHandler
    participant Base as ImageProcessingHandlerBase
    participant Strat as IImageFilterStrategy

    API->>API: 从表单和文件构建 ApplyFilterCommand
    API->>Med: SendAsync(command)
    Med->>Log: InvokeAsync
    Log->>H: HandleAsync
    H->>H: filterFactory.GetStrategy(FilterName)
    H->>Base: ProcessAsync(image, img => strategy.Apply(...))
    Base->>Base: 校验、临时文件、门闩、Task.Run
    Base->>Str: transform(image)
    Strat-->>Base: 处理后的 Image
    Base-->>H: ProcessedImageModel
    H-->>API: ProcessedImageResult
```

### 命令目录（ImgKit）

| 命令 | 处理者 | 变化的钩子 |
|---------|---------|--------------|
| `ResizeImageCommand` | `ResizeImageHandler` | `image.Resize(...)` |
| `CropImageCommand` | `CropImageHandler` | `image.Crop(...)` |
| `ApplyFilterCommand` | `ApplyFilterHandler` | `IImageFilterStrategy.Apply` |
| `EnhanceImageCommand` | `EnhanceImageHandler` | `IImageEnhancementStrategy.Apply` |
| `GetImageInfoQuery` | `GetImageInfoHandler` | `InspectAsync`（查询，形状仍是命令） |

查询做成 `IRequest<T>` 仍然是命令模式——「取信息」是一条封装好的请求，对应一个处理者。

### 取舍

ImgKit 叠了**命令 + 中介者 + 责任链 + 模板方法 + 策略**。命令层换来的是稳定的、从 HTTP 到领域的边界；没有它，控制器会直接调用 PillowNet，并把临时文件和超时逻辑复制一遍。

---

## 示例 3：SastrugiUI —— 模型-视图-视图模型（MVVM）的 ICommand

桌面 UI 用的是另一种命令接口——**`System.Windows.Input.ICommand`**——但行为上的想法一致：**把用户动作封装起来**，让视图声明式绑定，而不必由代码隐藏（code-behind）按名字去调视图模型的方法。

### FilterEditorRelayCommand

```csharp
internal sealed class FilterEditorRelayCommand : ICommand
{
    private readonly Action _execute;
    private readonly Func<bool>? _canExecute;

    public bool CanExecute(object? parameter) => _canExecute?.Invoke() ?? true;
    public void Execute(object? parameter) => _execute();
}
```

| 角色 | 对应 |
|------|---------|
| 命令 | `FilterEditorRelayCommand` 持有 `_execute` 闭包 |
| 调用者 | 用户点击时的 Avalonia / WPF 按钮或链接 |
| 接收者 | 指向视图模型方法的 lambda（添加分组、导出 SQL） |

`FilterEditorNodeCommand` 用 `FilterNodeBase?` 做参数化——只有参数是节点时 Execute 才跑，用来支持树上各项的上下文菜单。

**状态：** 只有委托；除了可选的 `parameter`，没有载荷对象。这比 LightMediator 的记录更轻，但更不容易序列化。

**CanExecute：** 不用另做绑定就能启用或禁用 UI；`CanExecuteChanged` 会刷新按钮（这份最小的中继命令没有接上——生产应用常用 CommunityToolkit 的 `RelayCommand`，会自动重新查询）。

### UI 时序

1. 用户在滤镜编辑器上点击「添加条件」。
2. 按钮的 `Command` 绑定调用 `FilterEditorRelayCommand.Execute`。
3. 命令运行视图模型的 lambda，改写 `FilterDocument` 树（`FilterGroupNode.AddCondition`）。
4. 节点上的 `INotifyPropertyChanged`（观察者——第 7 章）刷新已经绑定的 UI。

### 撤销

这些例子都没有实现撤销栈。命令**使撤销成为可能**：每次 Execute 时，把 `(command, inverseCommand)` 或备忘录（Memento）快照压上栈。Afire 的场景编辑器可以在滤镜编辑器的命令改树时，压入 `SceneDocument` 备忘录（第 6 章）。

---

## 命令与事件 / 通知

| 方面 | 命令（`SendAsync`） | 通知（`PublishAsync`） |
|--------|----------------------|-------------------------------|
| 处理者 | 期望恰好一个 | 零个或多个 |
| 返回值 | `TResponse` | `Task`（聚合起来没有返回值） |
| 语义 | 「做这件事」 | 「这件事发生了」 |
| 失败 | 缺少处理者就抛出 | 没有处理者也可以 |
| 示例 | `CreateOrderCommand` | `OrderCreatedNotification` |

副作用走命令、反应走通知，**写路径**就保持确定，同时仍允许可选的邮件、分析和日志订阅者。

---

## 何时使用命令

在这些情况下使用命令：

- 许多操作共享一个入口（中介者、消息总线、撤销栈）。
- 你希望请求是数据（API 契约、审计日志、校验管道）。
- 处理者应当保持小，并能单独测试。

在这些情况下跳过命令：

- 一个只有两个方法的服务就够，而且不会再长大。
- 操作本质上是多播的（更适合观察者 / 通知）。
- 对延迟敏感的热点路径负担不起每次请求一次分配（应用层里很少见）。

---

## 下一章

[迭代器（Iterator） →](04-iterator-chi.md)
