---
title: CubelythicDB 中的存储层 CQRS
order: 9
---

# CubelythicDB 中的存储层 CQRS

命令查询职责分离（CQRS）拆的是「改状态」和「读状态」，不一定要出现 `IMediator` 或 `IRequestHandler`。CubelythicDB（[github.com/hoihky/CubelythicDB](https://github.com/hoihky/CubelythicDB)）把这件事放在**存储引擎**上：**只追加的写入**，对照**编译好的读取查询**。看清这种变体，就不会误以为 CQRS 必须靠一个 C# 中介者库才能成立。

## 数据库这一层的问题

一个嵌入式分析引擎必须同时做到：

- **灌入**列式批次要快（写路径——追加，锁尽量少）
- **分析**走 SQL 或 LINQ（读路径——扫描、聚合、连接；已经存下的批次不会被就地改掉）
- 编译逻辑和执行逻辑分开（单一职责原则 SRP，第 1 部分）

把「解析 SQL」和「往段文件里追加字节」放进同一个类，缠法与应用层上 CQRS 要解开的结是一样的。

## 写路径——没有中介者的命令

### MemoryTable.AppendBatch

写模型是**列式批次**——`IColumnarBatch` 里面装着带类型的列块。

```csharp
// Conceptual write API
table.AppendBatch(batch);
catalog.Register(table);
```

`MemoryTable` 把批次追加到内存里的段列表。可选的 `ICubelythicDbBatchPersistence.OnBatchAppended` 钩子再序列化到磁盘——这是**写操作上的副作用**，相当于命令成功之后的通知。

### 写路径的特征

| 属性 | 行为 |
|----------|----------|
| 可变性 | 只追加；批次不会就地更新 |
| 模型 | `IColumnarBatch`、`IColumnChunk` |
| 并发 | 由引擎自己规定；追加是很窄的写入面 |
| 持久化 | `CubelythicDbFileDatabase`、`CubelythicDbBatchBinaryCodec` |

教学模型里**没有 SQL UPDATE**——分析型负载更偏向插入和扫描，而不是逐行修改。

### 分析演示里的写入流程

来自 `CubelythicDB.AnalyticsDemo`：

1. 用事件数据构建 `ColumnarBatch`
2. `table.AppendBatch(batch)`
3. `engine.Catalog.Register(table)`

数据随即通过目录元数据，对读路径可见。

## 读路径——查询不碰写 API

### 入口——CubelythicDbEngine.ExecuteSqlAsync

```csharp
public async ValueTask<IQueryResult> ExecuteSqlAsync(string sql, CancellationToken ct = default)
{
    var ctx = CreateSession(ct);
    var plan = await SqlCompiler.CompileAsync(sql, Catalog, ct);
    return await Executor.ExecuteAsync(plan, ctx);
}
```

**两个阶段：**

1. **编译**——`ISqlCompiler` 解析 SQL，绑定到目录里的模式，再降成 `IPhysicalPlan`
2. **执行**——`IQueryExecutor` 运行计划中的算子，返回 `IQueryResult`

读路径从不调用 `AppendBatch`。

### LINQ 这条替代入口

`ILinqCompiler` 接收表达式树——物理计划的产出相同，前端不同。这是**接口隔离原则（ISP）**：SQL 用户和 LINQ 用户各有编译器表面；两边都喂给同一个执行器。

### DefaultQueryExecutor——按算子分发

```csharp
public async ValueTask<IQueryResult> ExecuteAsync(IPhysicalPlan plan, IExecutionContext context)
{
    if (plan is VectorizedScanPhysicalPlan vs)
    {
        var cols = RequireColumnarTable(context, vs.TableId);
        return await _operators.Scan.ExecuteAsync(vs, cols, context);
    }

    if (plan is HashAggregatePhysicalPlan ha)
    {
        var cols = RequireColumnarTable(context, ha.TableId);
        return await _operators.HashAggregate.ExecuteAsync(ha, cols, context);
    }

    if (plan is JoinPhysicalPlan join)
    {
        var probe = RequireColumnarTable(context, join.ProbeTableId);
        var build = RequireColumnarTable(context, join.BuildTableId);
        return await _operators.Join.ExecuteAsync(join, probe, build, context);
    }

    // ...
}
```

每个引擎读取列式数据，产出 `IColumnarQueryResult` 或 `IAggregateQueryResult`。**读模型**是投影，和写入时的那批对象不是同一批实例。

### 读取结果的层次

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

只消费 `RowCount` 的调用方，可以接住任何一种结果（里氏替换原则 LSP，第 1 部分）。

## CQRS 对照——应用层与存储层

| CQRS 概念 | LightMediator（应用层） | CubelythicDB（存储层） |
|--------------|---------------------|------------------|
| 命令 | `CreateOrderCommand` | `AppendBatch` |
| 查询 | `GetOrderSummaryQuery` | `ExecuteSqlAsync` |
| 处理器 | `CreateOrderHandler` | `VectorizedScanOperator` 等 |
| 总线 | `IMediator` | `CubelythicDbEngine` 外观 |
| 读模型 | `GetOrderSummaryResponse` | `IColumnarQueryResult` |
| 写模型 | 存进存储的 `CreateOrderResult` | 存下来的 `IColumnarBatch` 段 |

## 端到端——先写后读

```mermaid
flowchart TB
    subgraph write [写路径]
        B[构建 ColumnarBatch]
        A[MemoryTable.AppendBatch]
        P[可选的持久化钩子]
    end
    subgraph read [读路径]
        SQL[SQL 文本]
        C[DefaultSqlCompiler]
        PL[IPhysicalPlan]
        E[DefaultQueryExecutor]
        R[IQueryResult]
    end
    B --> A --> P
    SQL --> C --> PL --> E --> R
    A -.->|目录元数据| C
```

1. **写：** 把事件批次追加到 `events` 表
2. **读：** `SELECT region, COUNT(*) FROM events GROUP BY region`
3. 编译器把 `events` 解析成 `MemoryTable` 的元数据，再得到扫描计划
4. `HashAggregateOperator` 读取这些批次，不会写回去

`Phase1ReadPathTests` 用追加进去的数据验证扫描、过滤和投影。

## 为什么 CubelythicDB 内部不用中介者？

CubelythicDB 是一个**库**，不是 HTTP API。调用方把引擎嵌进来：

```csharp
var engine = CubelythicDbEngine.CreateDefault(catalog);
await engine.ExecuteSqlAsync("SELECT ...");
```

这里没有 HTTP 控制器，也没有界面上的视图模型。再套一层消息分发，只是多一套手续。**外观 + 编译器 + 执行器**已经把读写分开了。

## 读路径上的原型

哈希聚合时会调用 `CompositeJoinKey.DeepClone()`（第 2 部分）——合并部分聚合结果时，连接键要复制一份。写路径追加的是原始批次；读路径在计算过程中分配独立的键副本。写数据和读数据的生命周期不同。

## 给系统设计者的教训

| 教训 | 说明 |
|--------|--------|
| CQRS 是一条**拆分原则** | CubelythicDB 证明存储层也能拆，不必绑定某个程序包 |
| 读写**不对称**很常见 | 分析场景：读很重，写是只追加 |
| 编译器属于**查询** | 不要混进 `AppendBatch` |
| 外观统一入口 | `CubelythicDbEngine` 不必把每个内部类型都暴露出去 |

## 下一章

[组合 MVVM、整洁架构与 CQRS →](10-combining-architecture-chi.md)
