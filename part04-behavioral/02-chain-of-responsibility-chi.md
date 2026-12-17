---
title: 责任链
order: 2
---

# 责任链

**意图：** 发出请求的代码不该被焊死在某一个接收者上。多准备几个可能接手的对象，把它们串成一条链，请求沿着链往下传，直到有对象把这件事接住。

## 行为问题：这个请求到底归谁处理？

没有责任链（Chain of Responsibility）时，协调者常常变成一个**上帝方法**：一个函数认识每一个处理者、每一种顺序、每一项横切关注点（日志、校验、认证）。加一个功能就要改这个协调者。更糟的是，*发送者*（HTTP 控制器、命令行入口）可能还得知道下游哪一个对象该跑——系统边缘和核心之间的紧耦合。

责任链的解法，是给每个处理者统一的接口，以及一条**向前委托**的路。发送者只和链（或管道）的头部说话。每一环自己决定：接手、传下去、包住，还是给请求做增补。本仓库里这个模式有两种味道：

- **经典责任链** —— 第一个接下这份工作的处理者就让链停下来（也可以选择继续传）。
- **管道式责任链** —— 每一段都按顺序跑，改写共享上下文（MDWeb），或者包住终端处理者（LightMediator 的中间件）。

两者都避开位于中心的 switch，也让发送者不必知道整张处理者图。

## 四人组（GoF）参与者 → 真实的类

| GoF 角色 | 职责 | MDWeb 对应 | LightMediator 对应 |
|----------|----------------|---------------|----------------------|
| **处理者（Handler）** | 定义后继接口；可选的默认传递 | `IGenerationStep` | `IRequestMiddleware<TRequest,TResponse>` |
| **具体处理者（ConcreteHandler）** | 处理，或转发 | `ReadContentStep`、`RenderMarkdownStep`…… | `ElapsedRequestLoggingMiddleware<,>` |
| **客户（Client）** | 在链上发起请求 | 宿主应用调用 `SiteGenerationPipeline.ExecuteAsync` | `OrdersController` / `ImagesController` 调用 `IMediator.SendAsync` |
| **接收者（Receiver）**（常常是隐含的） | 终端处理者 | 管道的最后一步 | 位于链中心的 `IRequestHandler<TRequest,TResponse>` |

LightMediator 的中间件链是责任链的一种：*每一个*中间件都会跑；最内层那一环永远是请求处理者。MDWeb 的管道也是责任链的一种：*每一个*步骤都会跑；除非某一步抛出异常，否则没有「第一个处理者获胜」这种提前退出。

---

## 示例 1：MDWeb —— 站点生成管道

MDWeb 用 Markdown 构建静态站点。生成不是一个巨石函数，而是**一串阶段**。每一段负责一种变换，全部共享同一个 `SiteContext`。

### 概念上的流向

每一页一开始是磁盘上的原始 Markdown。沿着管道，它变成规范化的链接、HTML、改写后的 URL、后处理过的 HTML、生成出来的文件、复制的资源，以及可选的 PDF 导出。后面的阶段依赖前面的阶段已经把 `SiteContext` 填好（内容树、渲染出的 HTML、主题路径）。行为上的收获是：**增加一个阶段，不必去改已有的阶段**。

### 关键类与协作

| 类 | 角色 | 持有的状态 | 被谁调用 / 调用谁 |
|-------|------|------------|-------------------|
| `IGenerationStep` | 处理者契约：`Name`、`ExecuteAsync(context)` | 无（只有行为） | 由每个步骤实现 |
| `SiteGenerationPipeline` | 面向客户的编排者 | `IEnumerable<IGenerationStep>`、`ILogger` | 由应用宿主调用；按依赖注入（DI）的注册顺序遍历步骤 |
| `SiteContext` | 沿链传递的共享可变上下文 | `Root`、`AllPages`、`HomePage`、配置、主题、输出路径 | 每一步都读 / 写 |
| `ReadContentStep` | 第一段：加载文件、建树 | `IContentReader`、日志器 | 从上下文读配置；写入 `Root`、`AllPages`、`HomePage` |
| `RenderMarkdownStep` | 把每页的 Markdown 转成 HTML | `IMarkdownRenderer`（策略（Strategy）） | 读 `AllPages[].RawMarkdown`；写 `HtmlContent`、`TableOfContents` |
| `GeneratePagesStep`、`CopyAssetsStep`…… | 更后面的阶段 | 步骤自己的服务 | 改写上下文或文件系统 |

源码里把 `IGenerationStep` 记成责任链：

```csharp
/// Chain of Responsibility: a single step in the site generation pipeline.
public interface IGenerationStep
{
    string Name { get; }
    Task ExecuteAsync(SiteContext context, CancellationToken cancellationToken = default);
}
```

`SiteGenerationPipeline` 是沿着链走的**客户**：

```csharp
public async Task ExecuteAsync(SiteContext context, CancellationToken cancellationToken = default)
{
    foreach (var step in steps)
    {
        logger.LogInformation("Running step: {StepName}", step.Name);
        await step.ExecuteAsync(context, cancellationToken);
    }
}
```

这里没有 `next` 委托——顺序是**外在的**（DI 注册顺序），而不是每个处理者自己握着后继指针。这是一种成立的责任链变体：链在组合根（composition root）装配，而不是在运行时一环环链起来。

### 时序走读：一次构建

```mermaid
sequenceDiagram
    participant Host as 构建宿主
    participant Pipe as SiteGenerationPipeline
    participant Read as ReadContentStep
    participant Render as RenderMarkdownStep
    participant Gen as GeneratePagesStep
    participant Ctx as SiteContext

    Host->>Pipe: ExecuteAsync(context)
    Pipe->>Read: ExecuteAsync(context)
    Read->>Ctx: Root, AllPages, HomePage
    Pipe->>Render: ExecuteAsync(context)
    loop 每一页
        Render->>Ctx: page.HtmlContent, TableOfContents
    end
    Pipe->>Gen: ExecuteAsync(context)
    Gen->>Ctx: 写入输出文件
```

1. 宿主根据配置构造 `SiteContext`，然后调用管道。
2. `ReadContentStep` 调用 `IContentReader.ReadAsync`，赋 `context.Root`，经 `NavigationBuilder.CollectPages` 收集页面，再选出主页。
3. `RenderMarkdownStep` 遍历 `context.AllPages`，调用 `IMarkdownRenderer.Render`（策略——见第 9 章），把 HTML 和标题存到每一页上。
4. 后续步骤（规范化链接、改写、后处理、生成、复制资源、导出 PDF）各自假定先前的字段已经存在。缺了某一步，表现出来的是空引用或空输出，而不是编译错误——管道契约是**隐含的**，靠步骤顺序来说明。

### 增加一个步骤（开闭原则，Open/Closed）

要增加 `ValidateFrontMatterStep`，就实现 `IGenerationStep`。如果校验必须看见原始 Markdown，就在 DI 里把它注册到渲染*之前*；如果它只检查前置元数据（front matter），就注册到读取*之后*。不必改 `RenderMarkdownStep`，也不必改 `SiteGenerationPipeline` 的循环体。

### 取舍

| 收益 | 代价 |
|---------|------|
| 阶段是小而可测的单元 | 步骤顺序靠约定加 DI——顺序错了要到运行时才失败 |
| 共享的 `SiteContext` 避免复制大树 | 纪律一松，上下文就变成什么都往里塞的「上帝口袋」 |
| 阶段容易增删 | 没有内建的「处理过就跳过」——所有步骤都会跑 |

**替代做法：** 单独一个 `BuildSite()` 方法（站点很小时最简单）；带显式有向无环图的工作流引擎（步骤依赖变复杂时更好）；中介者（Mediator）风格的分发（顺序严格线性时过重）。

---

## 示例 2：LightMediator —— 请求中间件链

LightMediator 用责任链做**横切的请求处理**。业务逻辑住在 `IRequestHandler` 里；日志、校验、缓存和认证住在 `IRequestMiddleware` 包装器里。

### 行为问题

控制器不该在每个处理者外面手写计时日志。如果这项关注点是普遍的，处理者也不该依赖日志抽象。中间件链让**正交的关注点**包住终端处理者，而不必给每个处理者派生子类。

### 关键类

| 类 | 角色 | 持有的状态 | 被谁调用 / 调用谁 |
|-------|------|------------|-------------------|
| `IMediator` | 客户 API | — | `SendAsync` → `Mediator` |
| `Mediator` | 按请求类型建链 | `IServiceProvider`、`INotificationPublisher` | 解析处理者与中间件；调用组合好的委托 |
| `IRequestHandler<TRequest,TResponse>` | 终端接收者 | 处理者的依赖（存储、日志器） | `HandleAsync`——客户从不直接调用 |
| `IRequestMiddleware<TRequest,TResponse>` | 责任链的一环 | 中间件的依赖 | `InvokeAsync(request, next, ct)`——要继续就必须调用 `next` |
| `RequestHandlerDelegate<TResponse>` | 续延 | 闭包包住内层链 | 传给每一个中间件 |

`Mediator.SendCore` 里建链的核心：

```csharp
var handler = serviceProvider.GetService<IRequestHandler<TRequest, TResponse>>();
var middlewares = serviceProvider.GetServices<IRequestMiddleware<TRequest, TResponse>>().ToArray();

RequestHandlerDelegate<TResponse> next = cancellationToken => handler.HandleAsync(request, cancellationToken);
for (var i = middlewares.Length - 1; i >= 0; i--)
{
    var middleware = middlewares[i];
    var inner = next;
    next = cancellationToken => middleware.InvokeAsync(request, inner, cancellationToken);
}
return await next(cancellationToken);
```

循环**倒着**走，于是**最先注册的中间件在最外层**——进来时它最先执行，出去时它最后执行（经典的 ASP.NET Core 洋葱）。

### 时序走读：带日志中间件的 CreateOrder

```mermaid
sequenceDiagram
    participant Ctrl as OrdersController
    participant Med as Mediator
    participant Log as ElapsedRequestLoggingMiddleware
    participant H as CreateOrderHandler
    participant Store as IOrderStore

    Ctrl->>Med: SendAsync(CreateOrderCommand)
    Med->>Log: InvokeAsync(request, next)
    Log->>Log: Stopwatch.Start()
    Log->>H: next() → HandleAsync
    H->>Store: Save(result)
    H-->>Log: CreateOrderResult
    Log->>Log: 记录经过的毫秒数
    Log-->>Med: result
    Med-->>Ctrl: result
```

1. `OrdersController` 构建 `CreateOrderCommand` 并调用 `mediator.SendAsync`——它对中间件一无所知。
2. `Mediator` 解析 `CreateOrderHandler`，以及任何 `IRequestMiddleware<CreateOrderCommand, CreateOrderResult>`。
3. 外层中间件启动秒表，等待 `next`。
4. `CreateOrderHandler` 经 `IOrderStore` 持久化，返回 `CreateOrderResult`。
5. 中间件的 `finally` 块记下请求类型和耗时，把响应交回上游。

示例中间件（`LightMediator.Samples.Application.ElapsedRequestLoggingMiddleware`）和 ImgKit 的副本（`ImgKit.Application.Middleware.ElapsedRequestLoggingMiddleware`）结构相同——开放泛型 `TRequest,TResponse`，注册一次就覆盖全部命令（Command）。

### GoF 对应

- **处理者：** `IRequestMiddleware`
- **具体处理者：** `ElapsedRequestLoggingMiddleware<,>`
- **接收者：** `CreateOrderHandler`、`ApplyFilterHandler`……
- **客户：** 调用 `IMediator` 的一方

### 取舍

| 收益 | 代价 |
|---------|------|
| 横切逻辑集中在一处 | 中间件顺序要紧；栈深了不好调试 |
| 处理者保持专注于领域 | 中间件层太多会把流向遮住 |
| 按请求 / 响应做到类型安全 | 开放泛型会让 DI 注册容易看混 |

**替代做法：** 每个处理者外面套装饰器（Decorator）（N 个装饰器）；面向切面编程（AOP）/ 织入；在 Mediator 里内联 `try/finally`（可扩展性就没了）。若关注点只属于 HTTP，ASP.NET 中间件管道在传输层把这件事又做了一遍——LightMediator 在**应用消息**层再做一遍，所以 ImgKit 两层都用。

---

## 示例 3：ImgKit —— 图像命令上的日志中间件

ImgKit 用开放中间件注册 LightMediator：

```csharp
services.AddLightMediator(typeof(ImgKit.Application.AssemblyMarker).Assembly);
services.AddOpenRequestMiddleware(typeof(ElapsedRequestLoggingMiddleware<,>));
```

每一个图像命令（`ResizeImageCommand`、`ApplyFilterCommand`……）在到达 `ImageHandlers.cs` 里的处理者之前，都先经过耗时日志。**发送者**是 `ImagesController`；它只构建命令并调用 `SendAsync`。它从不引用 `ElapsedRequestLoggingMiddleware`。

从行为上看，ImgKit 的链是：

```
ImagesController → IMediator → [LoggingMiddleware → … → ImageHandler] → ProcessedImageResult
```

处理者接着委托给 `ImageProcessingHandlerBase.ProcessAsync`（模板方法（Template Method）——第 10 章）。责任链在进入处理者时结束；像素工作不是一条中间件链。

---

## 链与管道——选择指南

| 方面 | 经典责任链 | MDWeb / LightMediator 管道 |
|--------|-------------|--------------------------------|
| 典型结果 | 一个处理者处理 | 所有环节都跑 |
| 停止方式 | 处理者省略 `next`，或直接返回 | 异常中止管道 |
| 共享状态 | 常常是每个请求一个消息对象 | `SiteContext`，或包住的委托 |
| 组合方式 | 链表或构建器 | 按 DI 排序的可枚举对象 / 倒序叠起来的委托栈 |
| 最适合 | 可选的处理者（认证、缓存命中） | 固定的多阶段变换，或普遍适用的包装器 |

两种做法都让**发送者与接收者拓扑脱开**。阶段是可选的、或彼此竞争时，选经典责任链；每一段都必须跑，或者要包住单一的终端处理者时，选管道式责任链。

## 易错点

- **静默的顺序缺陷** —— MDWeb 的步骤依赖隐含的上下文字段；在 DI 模块里把注册顺序写下来。
- **忘记 `next`** —— 从不调用 `next` 的中间件会把处理者短路掉（有时是故意的，通常是缺陷）。
- **过重的上下文** —— `SiteContext` 越长越大，就会招来去读无关字段的步骤；让每个步骤保持内聚。

## 下一章

[命令 →](03-command-chi.md)
