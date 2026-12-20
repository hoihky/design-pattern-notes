---
title: 观察者
order: 7
---

# 观察者

**意图：** 一个对象变了，所有盯着它的对象都要跟着更新。把这层一对多的依赖定下来之后，通知和更新会自己发生。

## 行为问题：让依赖方保持同步

对象 **A** 一变，**B**、**C**、**D** 往往都要跟着反应——刷新界面、写日志、更新统计、播放声音。把这些调用嵌进 A，就会形成**通知耦合**：A 必须认识每一个依赖方，依赖它们的接口，还得按正确顺序去调用。新加一个依赖方就要改 A。去掉一个依赖方时，如果忘了退订，会留下失效引用；主题活得够久，还会泄漏内存。

**观察者（Observer）** 把依赖方向倒过来：主题只通知抽象的观察者；观察者自己来订阅（或在依赖注入里注册）。主题发布的是**发生了什么**；观察者决定**如何反应**。

本仓库里的几种变体：

1. **由中介者（Mediator）居中转发的观察者** — LightMediator 的 `INotification` 加上各个处理者（集中分发）。
2. **实体内部的观察者** — Afire 里同一 `GameObject` 上兄弟组件之间的 `EmitSignal` / `OnSignal`。
3. **属性观察者** — .NET 的 `INotifyPropertyChanged`，供 MVVM 数据绑定使用。
4. **轮询式「观察者」** — 演示程序每帧去读模型状态（较弱的形式，仍然依赖模型）。

---

## 四人组参与者 → LightMediator 通知

| GoF 角色 | LightMediator | 持有的状态 |
|----------|---------------|------------|
| **主题（Subject）** | 隐式：调用 `IMediator.PublishAsync` 的代码 | — |
| **观察者** | `INotificationHandler<TNotification>` | 日志器、外部网关 |
| **具体观察者（ConcreteObserver）** | `OrderCreatedLogHandler` | `ILogger` |
| **通知（Notification）** | `INotification` 记录类型 | 不可变的事件载荷 |

```csharp
public interface INotification { }

public interface INotificationHandler<in TNotification>
    where TNotification : INotification
{
    Task HandleAsync(TNotification notification, CancellationToken cancellationToken);
}
```

处理者**不是**在运行时挂到一份手写列表上——发布发生时，DI 容器解析出 `IEnumerable<INotificationHandler<T>>`。这是带**中介者枢纽**的观察者（第 5 章）。

---

## 示例 1：LightMediator — 通知

### 契约

```csharp
public sealed record OrderCreatedNotification(int OrderId, string ProductId, int Quantity) : INotification;
```

### 具体观察者

```csharp
public sealed class OrderCreatedLogHandler(ILogger<OrderCreatedLogHandler> logger)
    : INotificationHandler<OrderCreatedNotification>
{
    public Task HandleAsync(OrderCreatedNotification notification, CancellationToken cancellationToken)
    {
        logger.LogInformation("Order created notification: {OrderId}", notification.OrderId);
        return Task.CompletedTask;
    }
}
```

**谁调用谁：** 命令成功之后，由 `OrdersController` 发布通知。创建订单的那个处理者不负责这次发布。这样 `CreateOrderHandler` 就不必认识日志处理者（命令副作用和事后反应分开）。

### 发布策略（顺序与并发）

**SequentialNotificationPublisher：**

```csharp
foreach (var handler in handlers)
    await handler.HandleAsync(notification, cancellationToken);
```

**ParallelNotificationPublisher：** 对所有处理者做 `Task.WhenAll`。

| 策略 | 观察者得到的保证 | 风险 |
|------|------------------|------|
| 顺序 | 确定的顺序 = DI 注册顺序 | 某一个处理者阻塞时，整体变慢 |
| 并行 | 延迟尽量低 | 处理者必须容忍重排；共享状态要线程安全 |

### 时序：创建成功后再发布

```mermaid
sequenceDiagram
    participant Ctrl as OrdersController
    participant Med as Mediator
    participant Pub as INotificationPublisher
    participant L as OrderCreatedLogHandler
    participant A as 假设的 AnalyticsHandler

    Ctrl->>Med: PublishAsync(OrderCreatedNotification)
    Med->>Pub: PublishAsync
    Pub->>L: HandleAsync
    Pub->>A: HandleAsync
    Note over Pub: 顺序：先 await L 再 A<br/>并行：同时执行
    L-->>Pub: 完成
    A-->>Pub: 完成
    Pub-->>Med: 完成
```

---

## 示例 2：Afire — ECS 信号（实体范围内的观察者）

同一个 **GameObject** 上的 Afire 组件通过信号通信，不必按具体类型互相引用。

### GameObject 作为主题

摘自 `GameObject.hpp`：

> 同一对象上的组件通过 EmitSignal / OnSignal 交换 SignalId 消息（发送者自己除外）。

```cpp
void EmitSignal(SignalId id, const SignalPayload& payload, GameComponent* sender = nullptr);
```

每个 `GameComponent` 都可以重写 `OnSignal(SignalId id, const SignalPayload& payload)`。

**范围：** 这不是全局的发布/订阅，只覆盖**兄弟组件**。局部事情（同一实体上：受伤 → 动画闪一下）就不必把整台引擎的事件总线吵起来。

### HealthComponent 作为具体主题的行为

施加伤害时：

```cpp
owner->EmitSignal(SignalId::DamageApplied, signal, this);
if (current <= 0.0F) {
    owner->EmitSignal(SignalId::Died, death, this);
}
```

**HealthComponent 里的状态：** `current`、`maximum` 这两个生命值浮点数。

**观察者：** 同一 `GameObject` 上任何实现了 `OnSignal` 的其他组件——例如 `AnimationEventReceiverComponent`、UI 桥接组件。

### 时序：伤害通知

```mermaid
sequenceDiagram
    participant Src as 伤害来源
    participant HP as HealthComponent
    participant GO as GameObject
    participant Anim as AnimationEventReceiverComponent

    Src->>HP: ApplyDamage(amount)
    HP->>HP: current -= applied
    HP->>GO: EmitSignal(DamageApplied, payload, this)
    GO->>Anim: OnSignal(DamageApplied, ...)
    Anim->>Anim: 触发受伤动画
```

**排除发送者：** `HealthComponent` 不会收到自己发出的信号——避免意外递归。

### 与 LightMediator 观察者的对照

| Afire 信号 | LightMediator 通知 |
|------------|-------------------|
| 同一实体，同步 | 进程范围，异步 `Task` |
| 不经 DI 注册 | 处理者在 DI 中 |
| 载荷类型为 `SignalPayload` | 类型化的 `INotification` 记录 |
| 玩法耦合的边界 | 应用层边界 |

---

## 示例 3：Afire — HealthHud（视图映出模型）

平台跳跃演示里有显示玩家生命值的 HUD。模式说明把它写成**观察者**：视图读取或订阅模型状态，生命值变化时更新显示。

按帧轮询（每帧读取生命值再设置标签）是一种弱观察者——简单，但浪费。由信号驱动的 HUD 只在 `DamageApplied` 时反应——更贴近观察者的意图。

---

## 示例 4：SastrugiUI — INotifyPropertyChanged

滤镜编辑器的节点继承可观察基类：

```csharp
public abstract class FilterNodeBase : INotifyPropertyChanged
{
    public event PropertyChangedEventHandler? PropertyChanged;
    protected void OnPropertyChanged([CallerMemberName] string? propertyName = null) =>
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
}
```

`FilterConditionNode` 在 `FieldPath`、`Operator` 或 `ValueText` 变化时调用 `OnPropertyChanged()`。Avalonia 绑定是注册在属性网格和树视图上的**观察者**。

**主题：** 每个节点实例。**观察者：** WPF/Avalonia 绑定引擎，以及视图模型的监听方。**通知：** 属性名字符串（细粒度），或者默认通知全部属性。

**状态：** 条件节点上的 `_fieldPath`、`_operator`、`_valueText`；分组节点上的 `_logicalKind`、`_children`。

### 与访问者（Visitor）和命令（Command）的协作

- 用户编辑已绑定的属性 → 节点发出通知 → 界面刷新（观察者）。
- 用户点击导出 → `ICommand` 执行 → `BasicFilterSqlExporter` 遍历树（访问者——第 11 章）。

---

## 观察者与中介者通知

两者都把发布方和订阅方解开。中介者额外提供：

- 集中的 `PublishAsync` 入口（打日志，以及将来加在通知上的中间件）
- 通过 `IServiceProvider` 在作用域内解析处理者（Web 请求作用域）
- 可插拔的扇出策略

领域实体上的原始 C# 事件，是没有中介者的观察者——放在一个聚合内部很合适；LightMediator 则能跨程序集扩展。

---

## 观察者与命令（再访）

| 观察者 | 命令 |
|--------|------|
| 0..N 个处理者 | 1 个处理者 |
| 过去时：「OrderCreated」 | 祈使：「CreateOrder」 |
| 事后反应 | 主工作流 |

控制器常常先 **Send** 再 **Publish**——命令提交状态；通知宣布已经发生的事实。

---

## 陷阱

| 陷阱 | 应对 |
|------|------|
| **内存泄漏** | 在 `Dispose` / `OnDetach` 里退订；对长寿主题使用弱事件 |
| **重入** | 处理者在通知过程中又去改主题——写明重入策略；把通知放进队列 |
| **顺序** | 写明用的是顺序发布还是并行发布；并行模式下不要依赖顺序 |
| **反应缠成一团** | 处理者保持幂等且短小；避免一条通知再触发下一条通知 |

---

## 取舍

| 收益 | 代价 |
|------|------|
| 对新增订阅者开放（开闭原则，Open/Closed） | 因果更难追踪 |
| 主题保持专注 | 用过头会变成通知风暴 |
| LightMediator 里靠 DI 发现处理者 | 注册错误要到运行时才暴露 |

**替代方案：** 轮询（简单，低效）；带显式订阅生命周期的响应式流（Rx）；跨服务事件用事务性发件箱（transactional outbox）。

---

## 下一章

[状态 →](08-state-chi.md)
