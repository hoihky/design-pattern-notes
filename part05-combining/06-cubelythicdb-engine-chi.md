---
title: CubelythicDB 查询引擎
order: 6
---

# CubelythicDB：查询引擎的组合

CubelythicDB（[github.com/hoihky/CubelythicDB](https://github.com/hoihky/CubelythicDB)）是一个列式分析数据库。它的架构强调 **SOLID 的分离**，以及务实地使用模式，而不是把 GoF 的名字贴上去。同样的作用力仍然在：用外观藏起复杂度，编译和执行分开，按计划类型分发算法，为哈希表克隆键，通过上下文注入依赖。

这一章跟着分析师在 CubelythicDB 里跑一条 SQL，顺着编译与执行的拆分走一遍，并说明 CubelythicDB 在什么时候**故意不给**一种做法贴上模式的名字。

## 端到端的用户旅程

```mermaid
sequenceDiagram
    participant Analyst as 分析师
    participant Engine as CubelythicDbEngine
    participant SQL as DefaultSqlCompiler
    participant Plan as IPhysicalPlan
    participant Exec as DefaultQueryExecutor
    participant Ctx as IExecutionContext
    participant Scan as VectorizedScanOperator

    Analyst->>Engine: ExecuteSqlAsync("SELECT …")
    Engine->>Engine: CreateSession() 得到 CubelythicDbExecutionContext
    Engine->>SQL: CompileAsync(sql, catalog)
    SQL-->>Engine: IPhysicalPlan（例如 VectorizedScanPhysicalPlan）
    Engine->>Exec: ExecuteAsync(plan, ctx)
    Exec->>Exec: 按计划类型做模式匹配
    Exec->>Scan: ExecuteAsync(plan, columnarTable, ctx)
    Scan->>Ctx: BufferPool、AlignedBufferPool、Catalog
    Scan-->>Analyst: IColumnarQueryResult（批次）
```

**分析师实际经历的是：**

1. `CubelythicDbEngine.CreateDefault()` 或 `OpenPersistent("./data")`。一次调用，不必手工接上目录、缓冲池、编译器和执行器。
2. `await engine.ExecuteSqlAsync("SELECT sum(amount) FROM sales WHERE region = 'EU' GROUP BY product")`。
3. 结果以列式批次到达。这对分析很高效，不是一行一行的 ORM 对象。
4. `CancellationToken` 的取消会穿过 `IExecutionContext` 传播下去。

引擎盖下面：SQL 文本变成逻辑计划，再变成物理计划，再变成引擎专用的向量化执行。每个阶段都是单独一层，接口写得很明确。

## 子系统地图：各层如何交互

```mermaid
flowchart LR
    SQL[SQL 文本] --> COMPILER[ISqlCompiler：DefaultSqlCompiler]
    LINQ[表达式树] --> LCOMP[ILinqCompiler：DefaultLinqCompiler]
    COMPILER --> PLAN[IPhysicalPlan]
    LCOMP --> PLAN
    PLAN --> EXEC[IQueryExecutor：DefaultQueryExecutor]
    EXEC --> ENGINES[执行引擎]
    ENGINES --> CTX[IExecutionContext]
    CTX --> CAT[ICatalog]
    CTX --> POOL[IBufferPool / IAlignedBufferPool]
    CTX --> SPILL[ISpillWriter]
    FACADE[CubelythicDbEngine] --> COMPILER
    FACADE --> EXEC
    FACADE --> CTX
```

**编译路径**从不分配查询缓冲。**执行路径**从不解析 SQL。**外观**把两者都露出来，却不泄漏这张图。**上下文**把每次查询的资源捆在一起，这样引擎就不必自己去构造目录或缓冲池。

## 外观：CubelythicDbEngine

### 作用力

把 CubelythicDB 嵌进去，需要目录、混合缓冲池、对齐的 SIMD 缓冲、SQL 编译器、LINQ 编译器、查询执行器、溢出写入器，以及可选的文件数据库。应用代码不该手工接十个服务，也不该知道构造顺序。

### 为什么用外观

```csharp
public sealed class CubelythicDbEngine
{
    public static CubelythicDbEngine CreateDefault() => CreateDefault(new InMemoryCatalog());
    public static CubelythicDbEngine OpenPersistent(string directoryPath) { … }

    public IExecutionContext CreateSession(CancellationToken cancellationToken = default);
    public async ValueTask<IQueryResult> ExecuteSqlAsync(string sql, …);
    public async ValueTask<IQueryResult> ExecutePhysicalAsync(IPhysicalPlan plan, …);
}
```

**类一级的细节：**

- `CreateDefault()` 构造 `HybridBufferPool`（同时实现 `IBufferPool` 和 `IAlignedBufferPool`）、`DefaultQueryExecutor`、`DefaultSqlCompiler`、`DefaultLinqCompiler`、`NoOpSpillWriter.Instance` 和 `InMemoryCatalog`。
- `OpenPersistent(path)` 打开 `CubelythicDbFileDatabase`，使用它的目录，并保留 `FileDatabase` 引用，这样垃圾回收就不会把底层存储收走。
- `ExecuteSqlAsync` 是**方便路径**：`CreateSession`，然后 `CompileAsync`，然后 `ExecuteAsync`。三行藏起编译与执行的边界。
- `ExecutePhysicalAsync` 绕过 SQL，给测试和那些直接构造计划的高级调用方用。

`CubelythicDbEngine` 自身的构造函数注入，让测试可以替换任意协作者。外观并不是到处硬编码 `new`，工厂才做那件事。

### 与单一职责拆分的交互

外观**协调**，但它既不编译也不执行。`ExecuteSqlAsync` 委托给 `SqlCompiler` 和 `Executor`。外观是薄的编排，不是装着解析器代码的上帝对象。

### 如果去掉外观

每个示例和测试都要重复：

```csharp
var catalog = new InMemoryCatalog();
var buffers = new HybridBufferPool();
var executor = new DefaultQueryExecutor(new DefaultQueryOperatorSuite());
var sql = new DefaultSqlCompiler();
var ctx = new CubelythicDbExecutionContext(catalog, buffers, buffers, NoOpSpillWriter.Instance, ct);
var plan = await sql.CompileAsync(…);
await executor.ExecuteAsync(plan, ctx);
```

默认值一变，构造上的漂移就会把示例弄坏。

## 单一职责：编译与执行

### 作用力

SQL 解析、名称绑定、逻辑计划和物理计划，它们变化的理由，和向量化扫描内核、哈希聚合、连接的探测与构建逻辑不一样。混在一起，就没法用手工打造的计划来测试执行，也没法在不跑内核的情况下测试编译。

### 为什么要严格拆开

| 层 | 项目 | 职责 |
|-------|---------|----------------|
| 解析 + 绑定 + 计划 | `CubelythicDB.Sql`、`CubelythicDB.Linq` | 文本或表达式变成 `IPhysicalPlan` |
| 执行算子 | `CubelythicDB.Query` | `IPhysicalPlan` 加 `IExecutionContext` 变成 `IQueryResult` |
| 存储与类型 | `CubelythicDB.Core` | 目录、列块、持久化 |

`IQueryExecutor` 的文档写明范围只到执行。解析住在别处。

**类一级的细节：** `DefaultSqlCompiler.CompileAsync` 跑词法分析，然后语法分析，然后逻辑绑定器（`LogicalTableScanBinder`、`LogicalJoinBinder`），再由物理计划构建器产出 `VectorizedScanPhysicalPlan`、`HashAggregatePhysicalPlan`、`JoinPhysicalPlan` 等。编译器为了模式而去读 `ICatalog`，但从不分配结果批次。

`DefaultQueryExecutor.ExecuteAsync` 收到的是已经就绪的物理计划。没有 SQL 字符串，重试时也不会重新解析。

### 与外观、上下文的交互

```
ExecuteSqlAsync
    → SqlCompiler.CompileAsync(sql, Catalog)   // 只读目录
    → Executor.ExecuteAsync(plan, session)     // 会话携带可变的缓冲池
```

目录是共享的；缓冲池按会话走，经 `IExecutionContext`。

### 如果去掉这层拆分

优化器实验会在每一次执行迭代里重新解析 SQL。哈希聚合的单元测试就得用 SQL 字符串，而不能用 `HashAggregatePhysicalPlan` 夹具。

## 类似策略的分发：DefaultQueryExecutor

### 作用力

每种物理计划类型跑一种不同的算法：向量化扫描、哈希聚合、哈希连接、排序与 Top-N、分组连接（先连接，再在临时表上聚合）。执行代码必须经 `IQueryOperatorSuite` 把计划路由到算子。

### 为什么用模式匹配来分发（类似策略，但不是正式的策略）

```csharp
public async ValueTask<IQueryResult> ExecuteAsync(IPhysicalPlan plan, IExecutionContext context)
{
    if (plan is VectorizedScanPhysicalPlan vs) { … return await _operators.Scan.ExecuteAsync(vs, cols, context); }
    if (plan is HashAggregatePhysicalPlan ha) { … return await _operators.HashAggregate.ExecuteAsync(ha, cols2, context); }
    if (plan is JoinPhysicalPlan join) { … return await _operators.Join.ExecuteAsync(…); }
    // SortTopNPhysicalPlan, JoinSortTopNPhysicalPlan, GroupedJoinPhysicalPlan …
}
```

`DefaultQueryOperatorSuite` 背后的每个 `*Operator` 类都是一种专门算法。它们是**策略对象，但没有共享的 `IExecutionStrategy` 接口**。

**类一级的细节：**

- 执行器按表标识从 `context.Catalog` 解析 `IColumnarTableSource`。表缺失或不是列式的，就尽快失败。
- `GroupedJoinPhysicalPlan` 先跑连接，把结果包进 `EphemeralColumnarTableSource`，再跑哈希聚合，并在 `finally` 里释放连接结果。这是执行器内部、针对一种计划类型的**算子组合**。
- 不认识的计划返回 `EmptyQueryResult(0)`，给将来的计划类型留个占位。

### 为什么（目前）不用正式的策略接口

今天已经满足的作用力：

- 计划类型是**封闭集合**（大约七种变体），而且稳定。
- 算子套件默认封闭，不需要运行时的插件注册。
- 分发逻辑集中在执行器里，调试时也方便单步。

会触发重构、改成显式策略加注册表的作用力：

- 第三方可插拔算子（用户定义聚合、自定义连接算法）。
- 从序列化的计划文件加载计划节点。

CubelythicDB 把这记成**务实分发**。模式是被满足的作用力，不是徽章。

### 与 IExecutionContext 的交互

每个算子收到同一个 `IExecutionContext`。更换溢出写入器或缓冲池，不必改执行器的分发，也不必改算子的签名。

### 如果去掉分发层

就会有一个 `ExecuteEverything()` 方法，扫描、连接和聚合的逻辑缠在一起。没法测试，加 `SortTopNPhysicalPlan` 时也会违反开闭原则。

## 接口隔离：接口分层

### 作用力

不是每个调用方都需要列式批次或 SIMD 对齐的缓冲。浏览目录的人需要表元数据；向量化内核需要对齐的池；持久化层需要批次编解码器。客户不同，表面也不同。

### 为什么把接口分层

```csharp
ITableSource              // 只有元数据
IColumnarTableSource      // 再加上列式批次
IBufferPool               // 一般的字节缓冲
IAlignedBufferPool        // SIMD 对齐的缓冲（扩展内存方面的关切）
```

**类一级的细节：** `VectorizedScanOperator`（经 `_operators.Scan`）从上下文请求 `IAlignedBufferPool`，给 SIMD 内核用。演示里的目录列表使用 `ICatalog.TryGetTable`，返回 `ITableSource`，不会把列式依赖拉进来。

`HybridBufferPool` 同时实现两种池接口。一个对象，多种角色，但客户只依赖自己需要的那一面。

### 与依赖倒置的交互

`IExecutionContext` 把全部执行依赖捆成一包，是为了**算子用起来方便**。接口隔离则作用在**类型定义**这一层。只读目录的算子，如果用不到 `IAlignedBufferPool`，就不会把它当成单独的参数；它们只是不去用那个属性。

## 依赖倒置：IExecutionContext

### 作用力

执行引擎需要目录、内存池、溢出写入器和取消，但不该在内部 `new InMemoryCatalog()`。否则测试就换不了假对象。

### 为什么用上下文包

```csharp
public interface IExecutionContext
{
    ICatalog Catalog { get; }
    IBufferPool BufferPool { get; }
    IAlignedBufferPool AlignedBufferPool { get; }
    ISpillWriter SpillWriter { get; }
    CancellationToken CancellationToken { get; }
}
```

`CubelythicDbExecutionContext` 是具体实现。`CubelythicDbEngine.CreateSession()` 为每次查询造出一个。

**类一级的细节：** 测试注入 `NoOpSpillWriter.Instance`。这是**空对象**单例，内存中的引擎就可以跳过磁盘溢出，而不必在每个引擎里做空检查。测试使用预装了 `MemoryTable` 数据的 `InMemoryCatalog`。

### 与外观的交互

外观创建会话，把它传给执行器。编译器**不**接收上下文。编译阶段不需要溢出和缓冲。阶段分得很干净。

### 如果去掉上下文包

每个引擎方法都会长出 `(catalog, bufferPool, alignedPool, spill, ct)` 这样的参数列表。再加追踪或内存上限时，签名就会来回折腾。

## 原型：连接聚合的键

### 作用力

哈希聚合和连接的构建阶段使用复合键，里面混着定宽数值和 UTF-8 字符串载荷。合并部分聚合，或插入哈希表时，键必须是**彼此独立的副本**。改动其中一个，不能影响字典桶。

### 为什么用原型（DeepClone）

```csharp
public CompositeJoinKey DeepClone()
{
    var nums = (ulong[])NumericParts.Clone();
    byte[]?[] utf = new byte[Utf8Payloads.Length][];
    for (var i = 0; i < Utf8Payloads.Length; i++)
        utf[i] = Utf8Payloads[i] is { } u ? (byte[])u.Clone() : null;
    return new CompositeJoinKey(NullMask, nums, utf);
}
```

**类一级的细节：** `CompositeJoinKeyFactory.Build` 从列式批次的行构造键：读取空位图，把 UTF-8 载荷区间复制进自己拥有的字节数组。`CompositeJoinKeyComparer` 为排序合并比较这些键。`DeepClone` 保证：批次内存被回收之后，已经存进哈希表的键仍然稳定。

这是**最起码的 GoF 意义上的原型**：克隆昂贵的复合状态，并没有一个公开的 `IPrototype` 接口。

### 与执行引擎的交互

`HashAggregateOperator` 和 `JoinOperator` 在内部使用这些键。原型是执行内部的**值对象关切**，SQL 调用方看不见。

### 如果去掉 DeepClone

批次内存被复用时，会出现隐蔽的哈希损坏。键共享可变的 `byte[]` 底层数组。

## 单例：空对象

```csharp
NoOpSpillWriter.Instance
```

内存中的默认引擎关掉溢出到磁盘，而不必在每个算子里写 `if (spillWriter != null)`。**单例**用来共享唯一一份空操作；**空对象**用来提供那种行为。

## 里氏替换：查询结果

`IColumnarQueryResult` 和 `IAggregateQueryResult` 扩展 `IQueryResult`。只用 `RowCount` 或 `DisposeAsync` 的调用方，可以跟任何结果类型一起工作。测试和演示里的通用结果处理因此具有可替换性。

## CubelythicDB 对模式组合教了什么

不是每个子系统都需要贴上名字的模式。CubelythicDB 优先做这几件事：

1. **清楚的编译与执行边界**（单一职责）。在这里，它比任何单个 GoF 模式都更强。
2. **执行上下文包**（依赖倒置）。算子依赖的是抽象包，不是具体类。
3. **分层的表与内存接口**（接口隔离）。客户只取最小的表面。
4. **务实分发**，而不是仪式。在插件还不是真实作用力之前，用类似策略的想法，却不给它配上策略的类型。

模式是**被满足的作用力**。外观和上下文包是这里最清楚的模式贡献；分发是策略的**思路**，还没有策略的**类型**。

## 与第五部分其他系统的比较

| 方面 | MDWeb | CubelythicDB |
|--------|-------|--------|
| 流水线 | 显式职责链（`IGenerationStep`） | 隐式的编译到执行阶段 |
| 共享状态 | `SiteContext` 可变累加器 | `IExecutionContext` 依赖包 |
| 变化 | 经由依赖注入的策略（渲染器） | 按计划类型对引擎做模式匹配 |
| 扩展 | 注册一个新的依赖注入步骤 | 若要插件，就需要策略注册表 |

两者都用外观当入口。MDWeb 的职责链是显式的，因为阶段多，而且顺序是用户看得见的。CubelythicDB 的阶段是两道稳定的闸门，编译器和执行器，所以再上职责链就是过度设计。

## 扩展路线图（模式的机会）

| 将来的功能 | 可能的模式 | 为什么 |
|----------------|----------------|-----|
| 可插拔的存储后端 | 策略 + 工厂 | 多种 `ITableSource` 实现 |
| 查询优化器规则 | 职责链 | 改写逻辑计划的规则管线 |
| 计划节点插件 | 在计划树上的访问者 | 对稳定的计划中间表示做操作 |
| 自定义聚合函数 | 策略注册表 | 类似 Afire 的 `ComponentSnapshotRegistry` |

## 影响分析

| 去掉的部分 | 效果 |
|---------|--------|
| **CubelythicDbEngine 外观** | 构造样板；默认值一变，示例就坏 |
| **编译与执行的拆分** | 不能用物理计划测试引擎；优化器和 I/O 耦在一起 |
| **IExecutionContext** | 引擎签名爆炸；测试需要真实的文件溢出 |
| **表接口上的接口隔离** | 只要元数据的调用方也被链上列式和 SIMD 依赖 |
| **键上的 DeepClone** | 间歇性的错误聚合结果，这是最糟的一类 bug |
| **NoOpSpillWriter** | 空检查，或在内存模式下意外溢出到磁盘 |

去掉**编译与执行的拆分**，造成的架构损伤最深。它比缺一个外观更难发现，以后修起来也更贵。

## 下一章

[为真实问题选择模式 →](07-choosing-patterns-chi.md)
