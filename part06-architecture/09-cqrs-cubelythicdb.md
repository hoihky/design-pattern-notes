---
title: Storage-Layer CQRS in CubelythicDB
order: 9
---

# Storage-Layer CQRS in CubelythicDB

CubelythicDB ([github.com/hoihky/CubelythicDB](https://github.com/hoihky/CubelythicDB)) does not use `IMediator` or `IRequestHandler`. Instead, it applies **CQRS at the storage engine level**: **append-only writes** vs **compiled read queries**. Understanding this variant prevents the mistake of thinking CQRS requires a C# mediator library.

## The Problem at Database Layer

An embedded analytics engine must:

- **Ingest** columnar batches quickly (write path — append, minimal locking)
- **Analyze** with SQL or LINQ (read path — scan, aggregate, join — never mutates stored batches in place)
- Keep compile logic separate from execution (SRP, Part 1)

Mixing "parse SQL" and "append bytes to segment file" in one class creates the same entanglement CQRS solves at the application layer.

## Write Path — Commands Without a Mediator

### MemoryTable.AppendBatch

The write model is **columnar batches** — `IColumnarBatch` containing typed column chunks.

```csharp
// Conceptual write API
table.AppendBatch(batch);
catalog.Register(table);
```

`MemoryTable` appends batches to an in-memory segment list. Optional `ICubelythicDbBatchPersistence.OnBatchAppended` hook serializes to disk — **side effect on write**, analogous to notification after command.

### Write Characteristics

| Property | Behavior |
|----------|----------|
| Mutability | Append-only; batches are not updated in place |
| Model | `IColumnarBatch`, `IColumnChunk` |
| Concurrency | Engine-specific; append is the narrow write surface |
| Persistence | `CubelythicDbFileDatabase`, `CubelythicDbBatchBinaryCodec` |

**No SQL UPDATE** in the pedagogical model — analytics workloads favor inserts and scans over row-by-row mutation.

### Analytics Demo Write Flow

From `CubelythicDB.AnalyticsDemo`:

1. Build `ColumnarBatch` with event data
2. `table.AppendBatch(batch)`
3. `engine.Catalog.Register(table)`

Data is now visible to the read path via catalog metadata.

## Read Path — Queries Without Touching Write API

### Entry Point — CubelythicDbEngine.ExecuteSqlAsync

```csharp
public async ValueTask<IQueryResult> ExecuteSqlAsync(string sql, CancellationToken ct = default)
{
    var ctx = CreateSession(ct);
    var plan = await SqlCompiler.CompileAsync(sql, Catalog, ct);
    return await Executor.ExecuteAsync(plan, ctx);
}
```

**Two phases:**

1. **Compile** — `ISqlCompiler` parses SQL, binds to catalog schema, lowers to `IPhysicalPlan`
2. **Execute** — `IQueryExecutor` runs plan operators, returns `IQueryResult`

Read path never calls `AppendBatch`.

### LINQ Alternative

`ILinqCompiler` accepts expression trees — same physical plan output, different front-end. **ISP** — SQL users and LINQ users get separate compiler surfaces; both feed the same executor.

### DefaultQueryExecutor — Operator Dispatch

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

Each engine reads columnar data, produces `IColumnarQueryResult` or `IAggregateQueryResult`. **Read models** are projections — not the same objects as write batches.

### Read Result Hierarchy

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

Callers consuming only `RowCount` work with any result type (LSP, Part 1).

## CQRS Mapping — Application vs Storage

| CQRS concept | LightMediator (app) | CubelythicDB (storage) |
|--------------|---------------------|------------------|
| Command | `CreateOrderCommand` | `AppendBatch` |
| Query | `GetOrderSummaryQuery` | `ExecuteSqlAsync` |
| Handler | `CreateOrderHandler` | `VectorizedScanOperator`, etc. |
| Bus | `IMediator` | `CubelythicDbEngine` facade |
| Read model | `GetOrderSummaryResponse` | `IColumnarQueryResult` |
| Write model | `CreateOrderResult` in store | Stored `IColumnarBatch` segments |

## End-to-End — Write Then Read

```mermaid
flowchart TB
    subgraph write [Write Path]
        B[Build ColumnarBatch]
        A[MemoryTable.AppendBatch]
        P[Optional persistence hook]
    end
    subgraph read [Read Path]
        SQL[SQL text]
        C[DefaultSqlCompiler]
        PL[IPhysicalPlan]
        E[DefaultQueryExecutor]
        R[IQueryResult]
    end
    B --> A --> P
    SQL --> C --> PL --> E --> R
    A -.->|catalog metadata| C
```

1. **Write:** append events batch to `events` table
2. **Read:** `SELECT region, COUNT(*) FROM events GROUP BY region`
3. Compiler resolves `events` → `MemoryTable` metadata → scan plan
4. `HashAggregateOperator` reads batches, never writes back

Tests in `Phase1ReadPathTests` validate scan/filter/project over appended data.

## Why Not Mediator Inside CubelythicDB?

CubelythicDB is a **library**, not an HTTP API. Callers embed the engine:

```csharp
var engine = CubelythicDbEngine.CreateDefault(catalog);
await engine.ExecuteSqlAsync("SELECT ...");
```

Message dispatch would add ceremony without HTTP controllers or UI ViewModels. The **facade + compiler + executor** split achieves the same separation of concerns.

## Prototype on Read Path

`CompositeJoinKey.DeepClone()` during hash aggregation (Part 2) — join keys copied when merging partial aggregates. Write path appends raw batches; read path allocates independent key copies during computation. Different lifecycles for write vs read data structures.

## Lessons for System Designers

| Lesson | Detail |
|--------|--------|
| CQRS is a **separation principle**, not a NuGet package | CubelythicDB proves storage-level split |
| Read/write **asymmetry** is normal | Analytics: heavy reads, append-only writes |
| Compilers are **query** concern | Never mixed into `AppendBatch` |
| Facade unifies entry points | `CubelythicDbEngine` without exposing every internal type |

## Next

[Combining MVVM, Clean Architecture, and CQRS →](10-combining-architecture.md)
