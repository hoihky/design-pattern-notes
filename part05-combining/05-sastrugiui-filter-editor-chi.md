---
title: SastrugiUI 过滤编辑器
order: 5
---

# SastrugiUI：过滤编辑器（组合 + 访问者）

SastrugiUI 的数据网格过滤编辑器，展示**组合**和**访问者**怎样从两个角度解决同一个问题：**结构**与**操作**。用户搭建嵌套的 AND/OR 过滤表达式；界面交互式地编辑它们，导出 SQL，校验字段，并让 Avalonia 绑定保持同步。不需要一个什么都知道的上帝类。

这一章跟着用户搭一个过滤器，看着 SQL 实时更新，并说明为什么在这里组合和访问者拆不开。

## 端到端的用户旅程

```mermaid
sequenceDiagram
    participant User as 用户
    participant View as FilterEditor.axaml
    participant VM as FilterEditorViewModel
    participant Tree as FilterGroupNode / FilterConditionNode
    participant Exp as BasicFilterSqlExporter
    participant Val as CompositeSastrugiValidator

    User->>View: 点击「添加 AND 分组」
    View->>VM: AddAndGroupCommand.Execute()
    VM->>Tree: TargetGroup.AddGroup(And)
    Tree->>Tree: Children.CollectionChanged
    VM->>VM: WireNode(新分组)
    VM->>Exp: ToSql(document)
    Exp->>Tree: root.Accept(visitor)
    Exp-->>VM: SQL 字符串
    VM->>View: SqlPreview 更新（观察者）
    User->>View: 设置 Field = "Price"，Operator = ">"，Value = "100"
    Tree->>VM: PropertyChanged
    VM->>Exp: ToSql(document)
    VM->>View: SqlPreview = "(\"Price\" > '100')"
    User->>View: 提交表单字段
    View->>Val: Validate(value)
```

**用户实际经历的是：**

1. 在一组数据网格列上打开过滤编辑器。
2. 点击**添加条件**。出现一行，带字段选择器、运算符下拉框和值文本框。
3. 点击**添加 AND 分组**。出现一个嵌套的分组容器；里面的条件用 AND 组合。
4. **SQL 预览**窗格在每次编辑时更新，不需要“导出”按钮。
5. 别处的表单字段使用校验器（`Required`、`Range`），经 `CompositeSastrugiValidator` 组合起来。

引擎盖下面，树是组合；SQL 生成是访问者；命令改写树；观察者让界面保持同步。

## 问题的作用力

用户搭建嵌套的过滤表达式（带字段条件的 AND/OR 分组）。界面必须做到四件事：

1. **交互式地编辑这棵树**：添加和删除分组与条件，选中节点。
2. **导出成 SQL**（以及将来可能的 JSON、OData 等）。输出格式会变；节点类型不该跟着变。
3. **校验节点**。表单字段使用可组合的校验规则。
4. **绑定到 MVVM 视图**。Avalonia 绑定需要 `INotifyPropertyChanged`。

作用力 (1) 指向组合。作用力 (2) 指向访问者。作用力 (3) 再次指向组合（校验器的组合）。作用力 (4) 指向观察者。这些是**同一棵树上的不同作用力**。这是本章的中心教训。

## 组合：表达式树

### 作用力

过滤结构天生是层次化的：`(A AND B) OR (C AND (D OR E))`。扁平的条件列表没法表示优先级，除非接受有损的序列化。

### 为什么用组合

```csharp
public abstract class FilterNodeBase : INotifyPropertyChanged
{
    public FilterGroupNode? Parent { get; internal set; }
    public int Depth { get; }  // computed from parent chain
    public abstract ObservableCollection<FilterNodeBase> Children { get; }
    public abstract T Accept<T>(IFilterNodeVisitor<T> visitor);
    public void RemoveFromParent() { … }
}

public sealed class FilterGroupNode : FilterNodeBase
{
    public FilterLogicalKind LogicalKind { get; set; }  // And / Or
    public override ObservableCollection<FilterNodeBase> Children => _children;

    public FilterConditionNode AddCondition(string fieldPath, FilterCompareOperator op, string? valueText);
    public FilterGroupNode AddGroup(FilterLogicalKind kind);
}

public sealed class FilterConditionNode : FilterNodeBase
{
    public string FieldPath { get; set; }
    public FilterCompareOperator Operator { get; set; }
    public string? ValueText { get; set; }
    public override ObservableCollection<FilterNodeBase> Children => Empty;  // leaf
}
```

**类一级的细节：**

- **`FilterGroupNode`** 是组合节点，持有异构的子节点（分组或条件）。子节点在分组之间移动时，`OnChildrenChanged` 维护父指针。
- **`FilterConditionNode`** 是叶子。`Children` 返回空集合，这样界面的树控件可以统一绑定，不必写 `if (is group)`。
- **`Accept<T>`** 委托给访问者。组合提供结构；访问者提供操作（见下一节）。
- **`Depth`** 是计算属性，支持缩进的界面渲染，不必在视图模型里另记一份深度。
- 基类上的 **`INotifyPropertyChanged`**：当 `LogicalKind`、`FieldPath` 或 `ValueText` 变化时，视图模型刷新 SQL。

`FilterDocument` 包住根分组，以及可用的字段元数据：

```csharp
public sealed class FilterDocument
{
    public FilterGroupNode Root { get; }
    public ObservableCollection<FilterFieldDescriptor> Fields { get; }
}
```

### 与视图模型的交互

`FilterEditorViewModel` 把树接上线：

- 订阅每个分组上的 `Children.CollectionChanged`。新节点会得到 `PropertyChanged` 处理器。
- `TargetGroup` 属性决定添加命令把节点插到哪里（选中的分组、选中条件的父节点，或根）。
- 任何结构变化或属性变化都会调用 `RefreshSql()`。

视图模型**不**包含拼 SQL 字符串的逻辑。它委托给 `IFilterSqlExporter`。

### 如果去掉组合

带手工分组标志的扁平 `List<FilterCondition>` 会丢掉优先级语义。界面树控件到处都要特判“这一行是不是分组标题”。

## 访问者：SQL 导出

### 作用力

多种操作走同一棵树：今天是 SQL 导出，明天是 JSON 导出，还有“统计条件数量”的分析，以及校验遍历。靠修改 `FilterGroupNode` 和 `FilterConditionNode` 来加操作，会违反开闭原则。

### 为什么用访问者

```csharp
public interface IFilterNodeVisitor<out T>
{
    T VisitGroup(FilterGroupNode node);
    T VisitCondition(FilterConditionNode node);
}
```

`BasicFilterSqlExporter` 用一个私有的嵌套访问者实现导出：

```csharp
public string ToSql(FilterDocument document) => document.Root.Accept(new Visitor());

private sealed class Visitor : IFilterNodeVisitor<string>
{
    public string VisitGroup(FilterGroupNode node)
    {
        if (node.Children.Count == 0) return "(1 = 1)";
        var sep = node.LogicalKind == FilterLogicalKind.And ? " AND " : " OR ";
        // parenthesize, join child.Accept(this) results
    }

    public string VisitCondition(FilterConditionNode node)
    {
        var col = QuoteIdentifier(node.FieldPath);
        return node.Operator switch
        {
            FilterCompareOperator.Equal => $"{col} = {SqlLiteral(node.ValueText)}",
            FilterCompareOperator.Contains => $"{col} LIKE '%' || {SqlLiteral(node.ValueText)} || '%'",
            FilterCompareOperator.IsNull => $"{col} IS NULL",
            // …
        };
    }
}
```

**类一级的细节：**

- **双分派：** `node.Accept(visitor)` 调用 `visitor.VisitGroup(this)` 或 `VisitCondition(this)`。正确的重载被选中，导出器里没有 `is` 检查。
- **空分组**返回 `(1 = 1)`。这是“没有约束”的合法 SQL，而不是空字符串把外层 AND 弄坏。
- **运算符的 switch** 只住在访问者里。节点类保持只含数据。
- **方言隔离：** `BasicFilterSqlExporter` 使用双引号标识符和 `||` 拼接。一个 PostgreSQL 专用的导出器实现同一个接口，写法可以不同。

### 与组合的交互

组合**要求**所有节点上都有统一的 `Accept`。访问者**要求**节点类型稳定。两者合在一起：

- 新的导出格式等于一个新的 `IFilterNodeVisitor<string>` 实现（或一个调用 Accept 的新导出器类）。
- 新的节点类型（例如 `FilterNotNode`）等于加一个类，并更新**全部**访问者。只有节点类型稳定时，这才划算。SastrugiUI 的节点类型是稳定的。

`FilterEditorViewModel.SetSqlExporter(IFilterSqlExporter exporter)` 在运行时更换方言。这是**导出器上的策略**，访问者住在它里面。

### 如果去掉访问者

```csharp
class FilterEditor {
    string ToSql(FilterNode node) {
        if (node is FilterGroupNode g) { /* recurse */ }
        else if (node is FilterConditionNode c) { /* emit */ }
    }
    string ToJson(FilterNode node) { /* duplicate structure walk */ }
}
```

每一种新的输出格式都会把树遍历和类型 switch 再复制一遍。SQL 分组括号上的 bug，修不到 JSON 导出。

## 组合与访问者的交互图

```mermaid
flowchart LR
    subgraph structure [组合：树是什么]
        ROOT[FilterGroupNode 根]
        G1[FilterGroupNode AND]
        C1[FilterConditionNode]
        C2[FilterConditionNode]
        ROOT --> G1
        G1 --> C1
        G1 --> C2
    end
    subgraph operations [访问者：我们对树做什么]
        SQL[BasicFilterSqlExporter.Visitor]
        FUTURE[JsonFilterExporter：将来]
    end
    ROOT -->|Accept| SQL
    ROOT -->|Accept| FUTURE
```

**结构稳定，操作变化。** 这正是 GoF 原本设想的组合与访问者协作。

## 命令：界面动作

### 作用力

XAML 按钮（“添加分组”“移除”“删除节点”）不该去调用代码后置方法，直接改写界面专有的状态。MVVM 需要可绑定的 `ICommand` 对象。

### 为什么用命令

```csharp
AddAndGroupCommand = new FilterEditorRelayCommand(() => AddGroup(FilterLogicalKind.And));
RemoveSelectedCommand = new FilterEditorRelayCommand(RemoveSelected, CanRemoveSelected);
RemoveNodeCommand = new FilterEditorNodeCommand(RemoveNode);
```

**类一级的细节：**

- `FilterEditorRelayCommand`：标准的中继命令，移除操作带 `CanExecute`（不能删除根）。
- `FilterEditorNodeCommand`：带参数的命令，目标节点来自树视图的项模板。
- 命令调用视图模型方法，那些方法再去改组合树。命令把**手势**和**领域变更**解开。

### 交互

命令，然后视图模型，然后组合树，然后 CollectionChanged 或 PropertyChanged，然后观察者，然后视图刷新，再加上访问者刷新 SQL。命令不直接调用访问者。

### 如果去掉命令

逻辑会落到 `FilterEditor.axaml.cs` 的代码后置里。没法测试，也破坏 SastrugiUI 演示里的 MVVM 绑定约定。

## 观察者：属性通知

### 作用力

Avalonia 对 `LogicalKind`、`FieldPath`、`ValueText`、`SqlPreview`、`SelectedNode` 的绑定需要变更通知。

### 为什么用观察者

`FilterNodeBase` 实现 `INotifyPropertyChanged`。`FilterEditorViewModel` 也为 `SqlPreview` 和 `SelectedNode` 实现它。视图模型订阅：

- `node.PropertyChanged`：任何条件编辑都会触发 SQL 刷新。
- `Children.CollectionChanged`：结构编辑会触发 SQL 刷新，并重新接线。

**类一级的细节：** `WireFilterGroup` / `UnwireFilterGroup` 在节点被移除时防止内存泄漏，处理器会在移除时卸下。视图模型的 `Dispose()` 把整棵树的接线拆掉。

### 与访问者的交互

观察者决定**何时**重新导出；访问者定义**怎样**导出。分开之后，SQL 逻辑就不会进属性设置器。

## 策略：SQL 方言（扩展点）

`IFilterSqlExporter` 接口，默认实现是 `BasicFilterSqlExporter`。换掉导出器就换了 SQL 方言，不必碰界面树或节点类：

```csharp
public void SetSqlExporter(IFilterSqlExporter exporter)
{
    _exporter = exporter;
    RefreshSql();
}
```

这是导出器这一层的**策略**，包住遍历这一层的**访问者**。两个模式，两种作用力：方言，以及操作的结构。

## 组合校验器：表单字段

这和过滤树是分开的，但用的是同一种组合模式：

```csharp
public sealed class CompositeSastrugiValidator : ISastrugiValidator
{
    public SastrugiValidationResult Validate(object? value)
    {
        foreach (var validator in _validators)
        {
            var result = validator.Validate(value);
            if (!result.IsValid) return result;
        }
        return SastrugiValidationResult.Valid;
    }
}
```

`SastrugiValidators.Required()`、`SastrugiValidators.Range(min, max)` 是工厂方法，返回校验器叶子，再放进 `new CompositeSastrugiValidator(required, range)` 里组合。

过滤编辑器的**字段选择器**和网格的**表单字段**共享校验基础设施。过滤**树**用访问者；过滤**表单值**用组合校验器。模式名字相同，领域对象不同。

## 架构图

```mermaid
flowchart TB
    UI[FilterEditor 视图] --> VM[FilterEditorViewModel]
    VM --> CMD[FilterEditorRelayCommand]
    VM --> TREE[FilterDocument.Root：组合]
    TREE --> OBS[INotifyPropertyChanged]
    VM --> EXP[IFilterSqlExporter：策略]
    EXP --> VIS[BasicFilterSqlExporter.Visitor]
    FORM[表单字段] --> COMPV[CompositeSastrugiValidator]
```

## 为什么不是一个大类？

反模式长这样：

```csharp
class FilterEditor {
    string ToSql(FilterNode node) {
        if (node is FilterGroupNode g) { /* recurse */ }
        else if (node is FilterConditionNode c) { /* emit */ }
    }
    string ToJson(FilterNode node) { /* duplicate structure walk */ }
    void AddAndGroup() { /* UI + tree + sql */ }
}
```

问题在于：

- SQL 和 JSON 的遍历把遍历逻辑复制了两份。括号 bug 只修得了一处。
- 界面命令、校验和导出缠在一起。没有 UI 线程就没法单元测试 SQL。
- 新的节点类型要求去改这块巨石类。

**访问者**把按类型的**操作**集中起来。**组合**把**结构**集中起来。**命令**把**手势**集中起来。**观察者**把**同步**集中起来。

## 测试

`CompositeSastrugiValidatorTests` 验证校验器的组合顺序（第一个失败的获胜）。过滤 SQL 的测试用程序构造 `FilterDocument`，调用 `BasicFilterSqlExporter.ToSql`，再断言字符串。**不需要界面。** 结构与操作分开，单元测试才做得成：

```csharp
var doc = new FilterDocument(…);
doc.Root.AddCondition("Price", FilterCompareOperator.GreaterThan, "100");
var sql = new BasicFilterSqlExporter().ToSql(doc);
Assert.Contains("\"Price\" > '100'", sql);
```

## 影响分析

| 去掉的模式 | 效果 |
|---------|--------|
| **组合** | 无法表示嵌套的 AND/OR；界面用缩进层级打补丁 |
| **访问者** | 每种导出格式都复制一遍树遍历；违反开闭原则 |
| **命令** | 代码后置；界面变更无法测试 |
| **观察者** | 手工刷新视图；SQL 预览过期 |
| **策略（导出器）** | 方言硬编码在视图模型里 |
| **组合校验器** | 每个表单一套巨石般的校验函数 |

留下组合、去掉**访问者**，在要加第二种输出格式时伤得最重。这正是过滤编辑器在生产里会遇到的情形：SQL、OData，再加上 Elasticsearch 的 JSON。

## 教训

| 作用力 | 模式 | 关键类 |
|-------|---------|-----------|
| 嵌套的布尔逻辑 | 组合 | `FilterGroupNode`、`FilterConditionNode` |
| 树上的多种操作 | 访问者 | `IFilterNodeVisitor<T>`、`BasicFilterSqlExporter` |
| MVVM 按钮绑定 | 命令 | `FilterEditorRelayCommand` |
| 界面实时同步 | 观察者 | `FilterNodeBase` 上的 `INotifyPropertyChanged` |
| SQL 方言的变化 | 策略 | `IFilterSqlExporter` |
| 可组合的字段规则 | 组合 | `CompositeSastrugiValidator` |

## 下一章

[CubelythicDB 查询引擎 →](06-cubelythicdb-engine-chi.md)
