---
title: 里氏替换原则
order: 4
---

# 里氏替换原则（LSP）

> *子类型必须能够替换其基类型，而且不改变程序的正确性。*

— Barbara Liskov

里氏替换原则（LSP）讲的是**行为上的契约**。如果一段代码接受 `Base`，任何一个 `Derived` 都必须守住调用方所期待的东西：前置条件、后置条件、不变量，以及出错时的语义。

## 核心想法

只有当用 `B` 换掉 `A` 不会让调用方吃惊时，多态才是安全的。违反往往长这样：

- 重写的方法抛出 `NotSupportedException`
- 子类型把前置条件收紧（“调用方必须传入非空的 X，但基类型允许空”）
- 子类型把后置条件放宽（基类型承诺结果已排序；派生类型返回任意顺序）

LSP 是让 `interface` 和继承值得信任的那条原则。没有它，每个调用点都得做 `is` 判断或防御式编码——多态就成了假话。

### 行为子类型与结构子类型

结构子类型（TypeScript 里很常见）说的是“有这些方法，就能对上”。LSP 再加一条：**这些方法的行为必须兼容**。一个类型能编译通过，但一半方法会抛异常，结构上合格，行为上是坏的。

## 坏味道：正方形 / 矩形问题

课本里的例子：`Square` 继承 `Rectangle`，并重写 `setWidth`，让它同时改高度。期待宽和高各自独立的代码，一旦拿到 `Square` 就坏了。

真实代码库很少拿几何形状做这事——但同一种失败会出现在那些“特殊”实现上：它们并没有完整支持基接口。.NET 里用 `ReadOnlyCollection<T>` 去包 `IList<T>`，却在 `Add` 上抛异常，就是 C# 里最典型的例子。

## 例子 1：Afire——物理形状

Afire 的二维碰撞系统到处接受 `IShape2D&`——窄相位、宽相位、射线检测、接触生成。每一种具体形状都必须实现完整契约。

### `IShape2D`——碰撞几何的契约

**它做什么：** 定义一个二维物理形状必须回答的全部几何查询：包围 AABB、与其他形状 / AABB / 圆的重叠测试、射线检测，以及接触流形的计算。

**它为什么存在：** 碰撞检测的代码（`NarrowPhase2D`、`Collider2D`、瓦片地图烘焙）不该知道自己测的是圆还是凸多边形。多态代替按类型分支。

**它怎样贴合 LSP：** 每一种具体形状——`CircleShape2D`、`BoxShape2D`、`ConvexPolygonShape2D`——都为所有方法提供真正的实现。没有哪种形状对核心查询返回“不支持”。

**它解决的问题：** 碰撞管线保持统一，物理代码里不再散落 `if (type == Circle)`。

```cpp
class IShape2D {
public:
    virtual ~IShape2D() = default;
    virtual ShapeType2D GetType() const noexcept = 0;
    virtual CollisionAabb2 GetBounds() const noexcept = 0;
    virtual bool Overlaps(const IShape2D& other) const = 0;
    virtual bool OverlapsAabb(const CollisionAabb2& aabb) const = 0;
    virtual bool OverlapsCircle(float centerX, float centerY, float radius) const = 0;
    virtual bool Raycast(const Ray2D& ray, float& outDistance) const = 0;
    virtual bool ComputeContact(const IShape2D& other, ContactManifold2D& out) const = 0;
};
```

### 具体形状与窄相位

**`CircleShape2D`**——圆与圆、圆与 AABB 的解析测试。

**`BoxShape2D`**——轴对齐或有朝向的矩形测试，用分离轴定理（SAT）。

**`ConvexPolygonShape2D`**——一般凸多边形的接触，经 `ShapeContact2DDetail` 完成。

**`NarrowPhase2D`**——按形状类型的配对分派（圆对盒、多边形对多边形等），不做空检查，也没有“不支持”的退路。

**问题 → 方案 → 走读：**

- **问题：** 物理代码只支持一部分形状时，热循环里就得做运行时类型判断，还得准备错误路径，循环因此变复杂。
- **方案：** 每种形状都完整实现接口；工厂（`ShapeFactory2D`）创建 `UniquePtr<IShape2D>`。
- **走读：**
  1. 碰撞体持有 `UniquePtr<IShape2D>`。
  2. 宽相位用 `GetBounds()` 收集重叠的配对。
  3. 窄相位调用 `Overlaps(other)` 或 `ComputeContact(other, manifold)`。
  4. 射线查询使用 `Raycast(ray, outDistance)`——没有命中时，距离保持原值。
  5. 接触求解消费 `ContactManifold2D`，不关心两边是什么形状。

**LSP 测试：** 把任意 `IShape2D` 传给 `Overlaps`、`Raycast` 和 `ComputeContact`；行为会因形状而异，但绝不破坏接口上那些没写出来、却被默认保证的事（例如没有命中时，射线检测返回 false，且 `outDistance` 不变）。

**没有这一层会坏掉什么？** 一个在 `ComputeContact` 上抛异常的 `MeshShape2D`，一旦被宽相位配到一个圆，物理步进就会崩溃。调用方就得加上 `dynamic_cast` 守卫——多态被废掉。`afire/tests/physics/ShapeNarrowPhaseTest.cpp` 里的测试假定所有形状都可以完整替换。

## 例子 2：CubelythicDB——查询结果的层次

查询结果是一小组以 `IQueryResult` 为根的层次。只需要行数的调用方可以面对任何子类型；需要列式批次的调用方再选用更丰富的接口。

### 接口分层

**`IQueryResult`**——**它做什么：** 暴露 `RowCount` 和异步释放。**它为什么存在：** 每次查询都返回某种可计数、可释放的东西，不论是列式扫描还是聚合。**在 LSP 里的角色：** 所有结果类型都遵守的基契约。

**`IColumnarQueryResult`**——**它做什么：** 加上 `IReadOnlyList<IColumnarBatch> Batches`。**它为什么存在：** 扫描和连接的结果把列式数据暴露给向量化的消费者。**在 LSP 里的角色：** 在基类型上增加能力，不破坏那些只读 `RowCount` 的调用方。

**`IAggregateQueryResult`**——**它做什么：** 聚合专用的结果表面。**在 LSP 里的角色：** 同一套做法——能力是加上去的。

```csharp
public interface IQueryResult : IAsyncDisposable
{
    long RowCount { get; }
}

public interface IColumnarQueryResult : IQueryResult
{
    IReadOnlyList<IColumnarBatch> Batches { get; }
}
```

**`EmptyQueryResult`**——内部实现，返回零行，释放是空操作。它守住基契约：`RowCount` 有效，`DisposeAsync` 安全。

**问题 → 方案 → 走读：**

- **问题：** 调用方假定所有结果都暴露批次；只有聚合的结果就逼出空检查或异常。
- **方案：** 把接口分层；调用方只有在需要列式数据时才转型或做模式匹配。
- **走读：**
  1. `DefaultQueryExecutor.ExecuteAsync` 返回 `IQueryResult`。
  2. 日志和指标代码只读 `RowCount`，不必知道结果的形状。
  3. 需要批次的客户端检查 `result is IColumnarQueryResult columnar`，再遍历 `Batches`。
  4. `await result.DisposeAsync()` 释放缓冲区，与子类型无关。

**要避开的违反：** 一个在 `Dispose` 上抛异常、或报出负的 `RowCount` 的 `EmptyQueryResult`，可替换性就破了。CubelythicDB 的实现从构造函数给出 `RowCount`，并同步完成释放。

**没有这一层会坏掉什么？** 把所有结果塞进一个臃肿类型、再让 `Batches` 可空，会同时违反接口隔离，还引诱调用方忽略空值语义。在不支持的属性上抛异常，则会违反 LSP。

## 例子 3：LightMediator——通知发布器

LightMediator 把领域通知路由到处理器。扇出策略——顺序还是并行——可以通过 `INotificationPublisher` 换掉。

### `INotificationPublisher`——扇出契约

**它做什么：** 把一条通知分发给所有已登记的 `INotificationHandler<TNotification>` 实例。

**它为什么存在：** 有些领域要求副作用按顺序发生（先写审计日志，再发邮件）。另一些则适合并行 I/O（同时发推送和更新缓存）。中介者不该把其中任何一种策略写死。

**它怎样贴合 LSP：** 两种发布器的方法签名相同。调用方调用 `PublishAsync`；处理器会跑起来。契约是“所有处理器都被调用”——不是“处理器按登记顺序运行”，除非登记的是顺序发布器。

```csharp
public interface INotificationPublisher
{
    Task PublishAsync<TNotification>(
        TNotification notification,
        IServiceProvider serviceProvider,
        CancellationToken cancellationToken)
        where TNotification : INotification;
}
```

### 顺序实现与并行实现

**`SequentialNotificationPublisher`**——从 DI 解析处理器，按登记顺序逐个等待 `HandleAsync`。**适用时机：** 处理器之间有顺序依赖，或者共享非线程安全的状态。

**`ParallelNotificationPublisher`**——解析处理器，把所有 `HandleAsync` 一起启动，再等待 `Task.WhenAll`。**适用时机：** 处理器彼此独立，并且是线程安全的。

**`Mediator`**——通过构造函数注入依赖 `INotificationPublisher`。`PublishAsync` 完全委托给发布器；中介者从不按发布器类型分支。

```csharp
public sealed class SequentialNotificationPublisher : INotificationPublisher
{
    public async Task PublishAsync<TNotification>(...)
    {
        var handlers = serviceProvider.GetServices<INotificationHandler<TNotification>>();
        foreach (var handler in handlers)
            await handler.HandleAsync(notification, cancellationToken);
    }
}
```

**问题 → 方案 → 走读：**

- **问题：** 写死的顺序分派让你无法做并行的通知处理，除非去改 `Mediator`。
- **方案：** 抽出 `INotificationPublisher`；在 DI 里登记你偏好的实现。
- **走读：**
  1. 应用调用 `mediator.PublishAsync(new OrderCreated(...))`。
  2. `Mediator` 转给 `_notificationPublisher.PublishAsync`。
  3. 发布器从 `IServiceProvider` 解析出全部 `INotificationHandler<OrderCreated>`。
  4. 顺序：处理器一个接一个跑。并行：全部启动，`Task.WhenAll` 等待。
  5. 异常按发布器的策略传播（顺序在第一次失败时停下；并行把异常收拢）。

**把差别写进文档：** LSP 允许*性能*特征不同，但登记了并行发布器时，调用方不能假定顺序。契约是“处理器会被调用”，不是“处理器按登记顺序运行”——除非文档写明，并且接上的是顺序发布器。

**没有这一层会坏掉什么？** 一个在异常时悄悄丢掉处理器的并行发布器，会违背顺序行为所建立的预期。用一种发布器写出的测试，预测不了另一种在生产里的行为——这是 LSP 在文档上的缺口，不是代码本身的缺陷。

## LSP 与异常

如果基类型从不抛，子类型却抛了，而调用方没有准备，这就违反 LSP。反模式例如：

```csharp
class ReadOnlyList : IList<T>
{
    public void Add(T item) => throw new NotSupportedException();
}
```

对很多调用方来说，`IList<T>` 意味着可以修改。在抽象边界上更合适的是 `IReadOnlyList<T>`（接口隔离加上里氏替换）。

CubelythicDB 用接口分层避开这一点：只要元数据的消费者用 `ITableSource`，扫描引擎用 `IColumnarTableSource`。元数据的客户端永远看不到自己用不上的批次 API。

## 测试里的 LSP

可替换性让**测试替身**成为可能：

- `NoOpSpillWriter.Instance`（CubelythicDB）在单元测试里替换 `ISpillWriter`——什么都不写，但遵守释放语义
- `PassThroughHtmlPostProcessor` 在管线测试里替换真正的后处理——原样返回输入
- 内存中的 `ICatalog` 在执行器测试里替换基于文件的目录

如果假实现破坏了生产代码所假定的不变量，测试会通过，生产会失败——这是测试设计里的 LSP 坏味道。一个每次写入都抛异常的假 `ISpillWriter`，替换不了生产里的溢出行为。

## 评审检查清单

- [ ] 每一次重写是否守住了基方法文档里写明的契约？
- [ ] 我能不能把任意实现传给按接口编写的代码，而不做 `is` 判断？
- [ ] 子类是否避免在核心操作上抛出 `NotSupportedException`？
- [ ] 更强的前置条件（更严的校验）有没有写进文档，让调用方知道？

## 下一章

[接口隔离原则 →](05-interface-segregation-chi.md)
