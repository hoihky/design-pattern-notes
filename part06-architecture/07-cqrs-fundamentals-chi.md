---
title: 命令查询职责分离（CQRS）基础
order: 7
---

# 命令查询职责分离（CQRS）基础

**命令查询职责分离（CQRS，Command Query Responsibility Segregation）** 把**会改变状态的操作**（命令）和**只读取状态的操作**（查询）拆开。拆分可以放在应用层（各写各的处理器），也可以放在数据层（读写各用各的存储），或者两层一起拆。

这样做是因为读和写常常不是同一件事：读要的是一块便于展示的数据，写要的是一次能够提交的修改。两边的流量、一致性要求和模型形状都可以不同。Greg Young 把应用层上的这种拆法推广开来；只要读和写在扩展、一致性或建模上需求不同，这个想法就用得上。

## CQRS 要解开的结

一个服务方法又读又写，复杂度会堆在同一个地方：

```csharp
public async Task<OrderDto> ProcessOrderAndGetSummary(OrderRequest req)
{
    // validate, save, send email, update cache, return summary...
}
```

问题在于：

- **读和写缠在一起**——改邮件策略时，可能把读取时的映射弄坏
- **扩展方式不同**——流量大多是读；写才需要事务
- **测试变重**——查一条数据也得把整条调用链模拟出来
- **API 说不清**——一个 POST 静默返回仪表盘聚合，调用方会困惑

CQRS 的要求是：**一种消息，一个处理器，一件事。**

## 命令与查询

| | 命令 | 查询 |
|---|---------|-------|
| **意图** | 改变系统状态 | 把数据交回来 |
| **副作用** | 本来就会有 | 理想情况下没有 |
| **命名** | `CreateOrderCommand`、`ResizeImageCommand` | `GetOrderSummaryQuery`、`GetImageInfoQuery` |
| **返回** | 结果 DTO，或 `Unit`（相当于 void） | 读模型 / DTO |
| **HTTP 对应** | POST、PUT、DELETE | GET（复杂查询也可以用 POST） |

**严格的 CQRS** 让读和写使用不同的模型（不同的 DTO，有时还是不同的数据库）。**轻量 CQRS**（本书里更常见）共用一套存储，但把**处理器**和**消息类型**分开。

## LightMediator 的消息分类

**LightMediator** 用三种消息实现应用层 CQRS：

### 1. IRequest&lt;TResponse&gt;——带结果的命令或查询

```csharp
public interface IRequest<out TResponse> { }
```

- `CreateOrderCommand : IRequest<CreateOrderResult>`——**命令**（写入）
- `GetOrderSummaryQuery : IRequest<GetOrderSummaryResponse>`——**查询**（读取）

意图靠命名区分；接口本身是同一个。

### 2. IRequest——没有结果的命令

```csharp
public interface IRequest : IRequest<Unit> { }
```

`DeleteOrderCommand : IRequest`——删除成功，或者抛异常；不返回业务载荷。

### 3. INotification——副作用向外扇出

```csharp
public interface INotification { }
```

`OrderCreatedNotification`——可以有多个处理器（记日志、做分析），不必把这些塞进 `CreateOrderHandler`。

**Send 与 Publish：**

| 方法 | 有几个处理器 | 用来做什么 |
|--------|-------------|-----|
| `SendAsync(command)` | 恰好一个 | 命令或查询 |
| `PublishAsync(notification)` | 零个或多个 | 领域事件、副作用 |

## 处理器契约

```csharp
public interface IRequestHandler<in TRequest, TResponse>
    where TRequest : IRequest<TResponse>
{
    Task<TResponse> HandleAsync(TRequest request, CancellationToken cancellationToken);
}
```

**一种请求类型对应一个处理器**——注册时就会卡住违反这条的写法。通知则相反，可以有很多处理器。

处理器要做的事：

1. 校验请求（或者交给管道里的中间件）
2. 执行用例（调用端口，不碰 HTTP / UI）
3. 返回响应 DTO

处理器**不宜**在同一个方法里顺便发邮件、打分析日志、更新缓存——这些改成发布通知。

## 中介者——分发的枢纽

```csharp
public interface IMediator
{
    Task<TResponse> SendAsync<TResponse>(IRequest<TResponse> request, CancellationToken ct);
    Task PublishAsync<TNotification>(TNotification notification, CancellationToken ct)
        where TNotification : INotification;
}
```

控制器和视图模型依赖 `IMediator`，不用各自握住十个处理器接口。**中介者模式**（第 4 部分）在这里负责把 **CQRS** 的消息送到该去的地方。

## 中间件管道

```csharp
public interface IRequestMiddleware<TRequest, TResponse>
    where TRequest : IRequest<TResponse>
{
    Task<TResponse> InvokeAsync(TRequest request, RequestHandlerDelegate<TResponse> next, CancellationToken ct);
}
```

横切关注点像洋葱一样包在处理器外面：

- 记录耗时（`ElapsedRequestLoggingMiddleware`）
- 校验、缓存、授权

业务处理器只留一个用例。

## 读模型与写模型

### 共用存储（LightMediator 示例）

`IOrderStore` 同时服务 `CreateOrderHandler`（写）和 `GetOrderSummaryHandler`（读）。处理器是分开的，存储是共用的。适合先把处理器拆开学会，以后再谈事件溯源。

### 分层模型（ImgKit）

```
HTTP 请求 DTO
  → 命令 / 查询（契约）
    → 规格（领域，经由 LightMapper）
      → ProcessedImageModel（内部）
        → ProcessedImageResult（契约响应）
          → API 响应 DTO
```

每一层的形状都不一样——查询会跳过那些描述「如何修改」的规格。

## CQRS 不是……

| 容易混成 | 差别在哪里 |
|---------------|------------|
| **界面上的 `ICommand`**（模型-视图-视图模型，MVVM） | 那是按钮绑定；CQRS 的消息活在应用边界 |
| **GoF 命令模式** | CQRS 在应用边界使用「命令」这个概念；常见形态是 `record` 类型加上处理器 |
| **流水线**（`IGenerationStep`） | 流水线按顺序改同一份上下文；CQRS 是一次请求对一次响应 |
| **CRUD 仓储** | CQRS 拆开的是读操作和写操作，不只是「怎么访问一张表」 |

模型-视图-视图模型（MVVM）把界面标记、可绑定的表现状态和领域数据分开。SastrugiUI 的 `FilterEditorRelayCommand` 绑的是界面，不是 CQRS。MDWeb 的流水线改的是共享的 `SiteContext`，也不是 CQRS。

## 什么时候采用 CQRS

| 信号 | 要不要考虑 CQRS |
|--------|-------------|
| 处理器里堆着互不相干的读写逻辑 | 要 |
| 读模型和写模型差得很远 | 要 |
| 读需要单独扩展 | 要（有时会单独做读库） |
| 五个端点的简单 CRUD | 多半过重 |
| 无状态的变换 API（ImgKit） | 命令占多数、查询很少——仍然值得 |

## 下一章

[用 LightMediator 与 ImgKit 实践 CQRS →](08-cqrs-practice-chi.md)
