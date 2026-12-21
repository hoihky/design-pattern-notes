---
title: 组合 MVVM、整洁架构与 CQRS
order: 10
---

# 组合 MVVM、整洁架构与 CQRS

单个模式分开学更容易。生产系统会把它们**叠**在一起。本章看三件事怎样配合，又在哪些项目里故意不一起上。

**模型-视图-视图模型（MVVM，Model-View-ViewModel）** 管表现层：界面标记通过绑定读视图模型，点击和校验不必写进 code-behind。**整洁架构（Clean Architecture）** 管依赖方向：用例和端口在内侧，数据库、框架和界面在外侧，源代码依赖指向内侧。**命令查询职责分离（CQRS）** 管应用边界上的消息：改状态的命令和读状态的查询各走各的处理器。

下面用 **ImgKit**、**Spark Studio** 和 **LightMediator** 示例看三者怎样叠；再用 **MDWeb**（流水线，不是 CQRS）和 **SastrugiUI**（有 MVVM，后端没有 CQRS）看缺了哪一层仍然成立。

## 整栈示意图

```mermaid
flowchart TB
    subgraph ui [表现层 - MVVM]
        V[视图 XAML]
        VM[视图模型]
    end
    subgraph app [应用层 - CQRS]
        M[IMediator]
        CH[命令处理器]
        QH[查询处理器]
        NH[通知处理器]
    end
    subgraph ports [核心端口 - 整洁架构]
        P[IOrderStore / ITempImageFileStore / ...]
    end
    subgraph infra [基础设施]
        IMPL[InMemoryOrderStore / PillowNet / 文件系统]
    end
    V <-->|绑定| VM
    VM -->|SendAsync| M
    M --> CH & QH
    CH --> P
    QH --> P
    CH -.->|PublishAsync| NH
    P --> IMPL
```

**依赖规则：** 箭头指向内侧。视图模型不引用 `PillowNet` 或 `InMemoryOrderStore`。

---

## 配方 1：ImgKit——REST API 技术栈

ImgKit 没有 MVVM（只有 API），但把**整洁架构 + CQRS** 走全了。

| 层 | 技术 | 角色 |
|-------|------------|------|
| 表现层 | `ImagesController` | HTTP → 命令 / 查询 |
| 应用层 | 处理器、`ImageProcessingHandlerBase` | 用例 |
| 端口 | `ITempImageFileStore`、策略工厂 | 抽象 |
| 基础设施 | PillowNet 闸门、临时文件 | 适配器 |

**Blazor Web 工作室**（`ImgKit.Web`）在 API 外面加了一层薄 UI——以后可以改成 MVVM；现在用的是服务类。

### 请求旅程——缩放图像

1. 浏览器把 multipart 表单 POST 到 `/api/images/resize`
2. 控制器用表单字段构建 `ResizeImageCommand`
3. `IMediator.SendAsync(command)` 先跑中间件，再进入 `ResizeImageHandler`
4. 处理器使用模板方法基类，加上过滤 / 缩放策略
5. `ProcessedImageResult` 回到控制器，再变成 `File()` 响应

**拆掉 CQRS 之后：** 控制器要注入 `ResizeService`、`CropService`……构造函数会爆掉。**拆掉整洁架构之后：** 处理器直接调用 PillowNet——没有原生运行时就没法测。

---

## 配方 2：LightMediator 示例——只有 API 的 CQRS

最小的教学栈：

```
OrdersController → IMediator → Handlers → IOrderStore
```

没有 MVVM。适合先把命令、查询、通知学清楚，再加界面。

**延伸：** 加一个 Avalonia 客户端，视图模型通过共享的应用层调用同一个中介者——这就是 Spark Studio 的方向。

---

## 配方 3：Spark Studio——MVVM 加服务（以及以后的 CQRS）

当前状态：

| 层 | 实现 |
|-------|----------------|
| 视图 | `MainWindow.axaml` |
| 视图模型 | `MainWindowViewModel`，带有 `HierarchyNodes`、`SelectedEntityId` |
| 应用层 | 注入 `HierarchyService`、`IMediator` |
| 引擎 | `ISparkEngineSession`，适配到原生 Afire |

视图模型里的选中项一变，就去调引擎——表现层通过端口推动基础设施。

**长出来的路径：** 把臃肿的异步方法换成：

```csharp
await _mediator.SendAsync(new SelectEntityCommand(entityId), ct);
await _mediator.SendAsync(new LoadHierarchyQuery(projectId), ct);
```

逻辑从视图模型挪进可测试的应用层。视图模型只保留可绑定的状态。

---

## 配方 4：SastrugiUI——有 MVVM，后端没有 CQRS

SastrugiUI 的演示**只有表现层**：

- `FilterEditorViewModel` 加上 `FilterDocument` 模型
- 没有 `IMediator`，也没有单独的 API 层
- SQL 导出在进程内通过 `IFilterSqlExporter` 完成

**这个范围是合适的：** 控件库交给应用去用，后端由应用自己带。MVVM 让控件可以复用；宿主应用如果需要，再自己加 CQRS。

### 设想中的接入

宿主应用的视图模型：

```csharp
public async Task ApplyFilterAsync()
{
    var sql = _filterViewModel.SqlPreview;
    var rows = await _mediator.SendAsync(new ExecuteReportQuery(sql), ct);
    ReportRows = new ObservableCollection<RowDto>(rows);
}
```

SastrugiUI 控件保持原样——宿主在应用边界把 MVVM 接到 CQRS 上。

---

## 配方 5：MDWeb——有整洁架构，没有 CQRS，也没有 MVVM

MDWeb 用的是**流水线**（责任链），不是 CQRS：

- 共享的 `SiteContext` 被后续步骤依次修改
- 每一步没有自己的 `IRequest`
- 表现层是 CLI，不是 MVVM

它仍然是**整洁架构**——Core 里的端口、Application 里的用例、Infrastructure 里的适配器。

**教训：** 不是每个应用都需要 CQRS。流水线适合带共享累积状态的批处理。

---

## 配方 6：CubelythicDB——存储层 CQRS，没有 MVVM，也没有中介者

可嵌入的引擎——界面和应用层由调用方自己带：

```csharp
table.AppendBatch(batch);           // write
await engine.ExecuteSqlAsync(sql);  // read
```

CubelythicDB 配上 ImgKit 那种 API，就可以用 HTTP 暴露 SQL 分析；配上 Spark Studio，就可以在表格视图模型里显示查询结果。

---

## 决策表——哪种表面用哪些模式

| 面向用户的表面 | 常见搭配 |
|--------------------|------------------|
| 桌面 UI（Avalonia） | MVVM + 整洁架构 + CQRS（可选） |
| REST API | 整洁架构 + CQRS |
| CLI 批处理工具 | 整洁架构 + 流水线 |
| 可嵌入的库 | 整洁架构的端口；若是引擎，CQRS 放在存储层 |
| UI 控件库 | 控件内部用 MVVM；其余由宿主补上 |

## 反模式：视图模型直接调用数据库

```csharp
// Wrong — ViewModel bypasses application layer
public async Task SaveAsync()
{
    await _dbContext.Orders.AddAsync(...);
    await _dbContext.SaveChangesAsync();
}
```

**正确做法：**

```csharp
await _mediator.SendAsync(new CreateOrderCommand(...), ct);
```

视图模型只留表现逻辑；事务和校验归处理器。

## 反模式：CQRS 的消息直接返回视图

```csharp
public sealed record GetDashboardQuery : IRequest<DashboardViewModel>;
```

查询和表现层搅在一起。应返回 DTO；由视图模型再映射成可绑定的属性。

## 测试叠在一起的栈

| 层 | 测试类型 |
|-------|-----------|
| 处理器 | 用假端口做单元测试 |
| 视图模型 | 用假的 `IMediator` 做单元测试 |
| 中介者接线 | 集成测试——启动时调用 `Validate()` |
| 视图 | 界面自动化（少做）；优先测视图模型 |

## 第 6 部分小结

| 模式 | 核心想法 | 主要项目 |
|---------|-----------|----------------|
| **MVVM** | 可绑定的视图模型把界面和逻辑分开 | SastrugiUI、Spark Studio |
| **整洁架构** | 依赖指向内侧 | MDWeb、ImgKit、CubelythicDB、Afire |
| **CQRS** | 读和写分开 | LightMediator、ImgKit、CubelythicDB（存储层） |

合在一起，它们回答的是：

- **MVVM：** 用户怎样交互，同时逻辑不进 XAML？
- **整洁架构：** 数据库和框架怎样替换？
- **CQRS：** 读和写怎样避免缠在一起？

在本地仓库里按这个顺序看：MDWeb（整洁架构）→ LightMediator 示例（CQRS）→ ImgKit（两者都有）→ SastrugiUI 的 FilterEditor（MVVM）→ Spark Studio（叠在一起的方向）→ CubelythicDB（存储层 CQRS）。

---

*第 6 部分完——应用架构。*

[← 返回目录](../index-chi.md)
