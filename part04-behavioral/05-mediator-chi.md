---
title: 中介者
order: 5
---

# 中介者

**意图：** 一组对象怎样互相配合，交给一个专门的对象去规定。参与者不再互相握着引用，耦合因此变松；要改配合方式时，只改这个专门对象。

## 行为问题：同事之间的 N² 条引用

想象一条订单流：控制器调用订单处理者，处理者调用邮件服务，邮件服务调用分析，控制器在成功时*也*去调用分析。每一种新反应（短信、库存同步）都在各层之间增加 import 和方法调用。处理者开始「就为这一次通知」而知道彼此。依赖之网按 N 个参与者之间 **O(N²)** 条潜在边生长。

**中介者（Mediator）**放进一个枢纽：同事对中介者说话；中介者负责路由消息。同事不持有兄弟处理者的引用。增加 `OrderCreatedSmsHandler`，就是注册一个 `INotificationHandler<OrderCreatedNotification>`——不必改 `CreateOrderHandler`，也不必改 `OrdersController`，顶多是一处可选的发布调用。

这是行为上的**协调**。它不是外观（Facade）（为一个客户把 API 简化掉），也不只是观察者（Observer）（中介者常常*既*做观察者分发，*又*做命令（Command）路由）。

## 四人组（GoF）参与者 → LightMediator

| GoF 角色 | LightMediator 的类 | 状态 | 协作 |
|----------|---------------------|-------|---------------|
| **中介者** | `IMediator`、`Mediator` | `IServiceProvider`、`INotificationPublisher` | 接收全部 Send / Publish；自身不含业务规则 |
| **同事（Colleague）** | `IRequestHandler`、`INotificationHandler`、`IRequestMiddleware` | 领域依赖 | 在依赖注入（DI）里注册；按类型解析 |
| **具体同事（ConcreteColleague）** | `CreateOrderHandler`、`OrderCreatedLogHandler`…… | 存储、日志器 | 处理一种消息类型 |
| **客户（Client）** | `OrdersController`、`ImagesController` | 只有 `IMediator` | 发送命令；可以发布通知 |

同事**从不互相引用**。唯一共享的知识，是契约程序集里的消息类型名。

---

## 示例 1：LightMediator —— Mediator 类

### 中介者的职责

除了服务提供者，以及通知发布所用的那份方案之外，`Mediator` 没有别的状态：

```csharp
public sealed class Mediator : IMediator
{
    private readonly IServiceProvider _serviceProvider;
    private readonly INotificationPublisher _notificationPublisher;

    public Task<TResponse> SendAsync<TResponse>(IRequest<TResponse> request, ...)
    {
        // Resolve cached invoker per (requestType, responseType)
        // Delegate to SendCore → handler + middleware chain
    }

    public Task PublishAsync<TNotification>(TNotification notification, ...)
        where TNotification : INotification
    {
        return _notificationPublisher.PublishAsync(notification, _serviceProvider, cancellationToken);
    }
}
```

**SendAsync** 这条路径（命令 + 责任链（Chain of Responsibility）——第 3 章和第 2 章）：

1. 按运行时的请求类型，查找或构建封闭泛型调用者。
2. `SendCore` 解析 `IRequestHandler<TRequest,TResponse>`。
3. 用全部 `IRequestMiddleware<TRequest,TResponse>` 实例把处理者包起来。
4. 等待组合好的委托。

**PublishAsync** 这条路径（观察者分发）：

1. 委托给 `INotificationPublisher` 的实现。
2. 发布者从 DI 解析全部 `INotificationHandler<TNotification>`。
3. 按发布者选定的方案，顺序调用，或并行调用。

### 架构图

```mermaid
flowchart TB
    subgraph Clients["客户"]
        OC[OrdersController]
        IC[ImagesController]
    end

    subgraph MediatorHub["Mediator（枢纽）"]
        M[Mediator]
        SP[IServiceProvider]
        NP[INotificationPublisher]
    end

    subgraph Colleagues["同事（各处理者）"]
        CO[CreateOrderHandler]
        GO[GetOrderSummaryHandler]
        OL[OrderCreatedLogHandler]
        RF[ApplyFilterHandler]
    end

    OC -->|SendAsync| M
    OC -->|PublishAsync| M
    IC -->|SendAsync| M
    M --> SP
    M --> NP
    SP --> CO
    SP --> GO
    SP --> RF
    NP --> OL
```

### 时序：创建订单并通知

```mermaid
sequenceDiagram
    participant Ctrl as OrdersController
    participant Med as Mediator
    participant Pub as SequentialNotificationPublisher
    participant H as CreateOrderHandler
    participant Log as OrderCreatedLogHandler

    Ctrl->>Med: SendAsync(CreateOrderCommand)
    Med->>H: HandleAsync（经由中间件）
    H-->>Med: CreateOrderResult
    Med-->>Ctrl: result

    Ctrl->>Med: PublishAsync(OrderCreatedNotification)
    Med->>Pub: PublishAsync(notification, sp)
    Pub->>Log: HandleAsync(notification)
    Log-->>Pub: 完成
    Pub-->>Med: 完成
    Med-->>Ctrl: 完成
```

控制器编排**两次中介者操作**——先命令，后通知——但仍然不知道任何处理者类型。

---

## 发送与发布——中介者的两条通道

| | **发送（Send，命令）** | **发布（Publish，通知）** |
|--|-------------------|---------------------------|
| 契约 | `IRequest<TResponse>` | `INotification` |
| 处理者 | 一个 `IRequestHandler<,>` | 多个 `INotificationHandler<>` |
| 返回 | 把 `TResponse` 交回调用方 | 只有 `Task` |
| 缺少处理者 | `HandlerNotFoundException` | 静默的空操作 |
| 何时使用 | 请求 / 响应工作流 | 「某事已经发生」的扇出 |

行为上，**发送**是确定的路由；**发布**是经由枢纽的观察者。两者都放在 `IMediator` 上，客户就只有一个依赖，语义上的区别仍然保留。

---

## 通知发布者策略（Strategy）

扇出政策本身是可插拔的（策略——第 9 章）：

```csharp
public interface INotificationPublisher
{
    Task PublishAsync<TNotification>(TNotification notification, IServiceProvider sp, CancellationToken ct);
}
```

### SequentialNotificationPublisher

- 经 `GetServices<INotificationHandler<TNotification>>()` 解析处理者。
- `foreach` —— 一个接一个 `await handler.HandleAsync`。
- **状态：** 无（无状态）。
- **保证：** 注册顺序就是调用顺序——日志必须先于副作用时，这一点有用。

### ParallelNotificationPublisher

- 把处理者复制到数组里。
- 启动全部 `HandleAsync` 任务，然后 `await Task.WhenAll`。
- **取舍：** 处理者受 I/O 约束时更快；处理者不得假设顺序；共享的可变状态需要同步。

**换发布者时，中介者本身不用改**——改的只是 `INotificationPublisher` 实现在 DI 里的注册。这是行为策略上的里氏替换（Liskov substitution）。

---

## 示例 2：ImgKit 集成

ImgKit 在应用程序集上注册中介者：

```csharp
services.AddLightMediator(typeof(ImgKit.Application.AssemblyMarker).Assembly);
services.AddOpenRequestMiddleware(typeof(ElapsedRequestLoggingMiddleware<,>));
```

全部图像处理者（`ResizeImageHandler`、`ApplyFilterHandler`……）成为由程序集扫描发现的**同事**。`ImagesController` 是进入这个枢纽的唯一 HTTP 入口。

**行为上的收获：** 增加 `CompositeImageCommand`，就是增加处理者加命令记录；控制器增加一个端点；已有的处理者和中间件都不用改。

---

## 中介者与外观

| 中介者 | 外观 |
|----------|--------|
| 同事知道中介者存在（处理者实现中介者的接口） | 子系统里的类常常不知道外观 |
| 路由多对多的消息 | 通常简化的是客户通向子系统的那一条路 |
| 处理者经由枢纽成为对等方 | 外观为一个调用方包住复杂 API |
| LightMediator | 假设的 `ImageProcessingFacade`，上面有 `Resize()`、`Crop()` 方法 |

外观可以把 ImgKit 的处理者藏在一个类后面——但每加一种操作，仍然要改这个外观。中介者加命令避开了那个中心类。

---

## 中介者与事件总线

| LightMediator | 分布式事件总线 |
|---------------|----------------------|
| 进程内，同一个 `IServiceProvider` 作用域 | 跨进程，要序列化 |
| 类型安全的 `IRequest<T>` / `INotification` | 字符串主题名，消息结构要做版本管理 |
| 中间件只加在命令上 | 代理一侧的重试、死信队列（DLQ） |
| ImgKit / 示例 API | Kafka、RabbitMQ、Azure Service Bus |

不要把 LightMediator 当成网络总线——失败模式和一致性模型都不一样。

---

## 中介者与原始的观察者

原始的观察者：主题（Subject）自己维护 `List<IObserver>`，并调用 `Update()`。同事仍可能引用这个主题。

中介者加通知：担任主题（发布方）的是 **`IMediator.PublishAsync`**；中介者从 DI 解析订阅者。处理者不在运行时订阅——注册发生在组合根（composition root）。这对 ASP.NET 的作用域生命周期和测试替身更合适。

---

## 取舍

| 收益 | 代价 |
|---------|------|
| 同事被解开 | 若把业务逻辑塞进来滥用，中介者会变成「上帝枢纽」 |
| 分发方式统一 | 泛型 Send 带来间接，以及反射 |
| 中间件和通知放在同一个包里 | 团队必须守住发送与发布各自的语义 |
| 增加处理者容易 | 没有工具时，更难追完一整条流 |

**替代做法：** 把许多处理者直接 DI 进控制器（简单应用）；用源码生成来分发（编译期路由）；用消息队列做跨服务的工作流。

**中介者合适的时候：** 应用层有许多用例，有横切的中间件，并且领域事件要引出多种反应——正是 LightMediator 和 ImgKit 的情况。

---

## 下一章

[备忘录（Memento） →](06-memento-chi.md)
