---
title: 组合
order: 4
---

# 组合（Composite）

**意图：** 把对象收成树，用来表达「部分与整体」的层次。调用方用同一套方式对待单个对象和由它们组成的整体。

## 结构问题：部分—整体的层次

真实领域常常是树：

- 文档站点里，文件夹装着页面，也装着子文件夹。
- 筛选编辑器里，AND/OR 分组装着条件，也装着嵌套分组。
- 一张表单可能把好几条校验器当成一条逻辑规则来跑。

没有组合模式时，客户端代码会堆起类型分支：

```csharp
if (node is Folder f) { foreach (var c in f.Children) ... }
else if (node is Page p) { ... }
```

每一种新操作（导航、PDF 导出、SQL 生成、校验）都把遍历逻辑再写一遍。组合模式引入一个**共享的组件接口**，让同一个算法以同样的方式走过叶子和容器。

```mermaid
classDiagram
    class 组件 {
        <<接口>>
        +操作()
    }
    class 叶子
    class 组合节点 {
        +子节点: List~组件~
        +添加(子节点)
        +操作()
    }
    组件 <|.. 叶子
    组件 <|.. 组合节点
    组合节点 o-- 组件
```

## UML 角色——一般映射

| GoF 角色 | 职责 |
|----------|----------------|
| **组件（Component）** | 叶子和组合节点共用的接口 |
| **叶子（Leaf）** | 没有子节点；终端节点 |
| **组合节点** | 存放子节点；把操作递归委托下去 |
| **客户端（Client）** | 操纵 `Component` 引用，不必做 `is` 判断 |

---

## 例子 1：MDWeb — 内容树（很充分）

### 问题

MDWeb 从文件系统上的内容树生成静态站点。生成器必须：

- 走过所有 Markdown 页面以便渲染。
- 建出嵌套的侧栏导航。
- 保留文件夹的顺序和标题。

文件夹和页面共享元数据（`Name`、`RelativePath`、`Title`、`Order`），行为却不同：文件夹**包含**节点；页面**持有 Markdown 源文**。

### 类的角色

| 类 | 模式角色 | 它包含什么 | 为什么 |
|-------|--------------|------------------|-----|
| **`ContentNode`** | 组件（抽象） | 共享：`Name`、`RelativePath`、`Title`、`Order` | 所有遍历入口的统一基类型。源码文档写着：内容树里的基节点，采用的是组合模式。 |
| **`ContentFolder`** | 组合节点 | `List<ContentNode> Children` | 可以装 `MarkdownPage`，也可以装嵌套的 `ContentFolder`。加一个子节点并不改变文件夹的类型。 |
| **`MarkdownPage`** | 叶子 | `RawMarkdown`、`HtmlContent`、`FrontMatter`、`TableOfContents`、路径 | 终端节点——没有子列表。代表一个可渲染的页面。 |
| **`NavigationBuilder`** | 客户端 | 作用在 `ContentNode` 上的静态方法 | 递归整棵树，不关心当前节点是文件夹还是页面。 |
| **`SiteGenerator` / 流水线步骤** | 客户端 | `CollectPages`、渲染步骤 | 对 `ContentFolder` 根节点做统一操作。 |

```csharp
public abstract class ContentNode
{
    public required string Name { get; init; }
    public required string RelativePath { get; init; }
    public string? Title { get; set; }
    public int Order { get; set; }
}

public sealed class ContentFolder : ContentNode
{
    public List<ContentNode> Children { get; } = [];
}

public sealed class MarkdownPage : ContentNode
{
    public required string SourceFilePath { get; init; }
    public string RawMarkdown { get; set; } = string.Empty;
    public string HtmlContent { get; set; } = string.Empty;
    // ...
}
```

### 逐步：构建导航

1. `FileSystemContentReader` 构造一个 `ContentFolder` 根，里面嵌着文件夹和 `MarkdownPage` 叶子。
2. 命令行或流水线调用 `NavigationBuilder.Build(rootFolder, activePagePath)`。
3. `BuildNode` 收到一个 `ContentNode`：
   - 若是 **`MarkdownPage`**：返回一个 `NavigationItem`，`Url = page.OutputRelativePath`，`IsActive` 由当前路径决定。
   - 若是 **`ContentFolder`**：创建一个分组用的 `NavigationItem`（`Url = null`），遍历 `folder.Children`，对每个子节点递归调用 `BuildNode`，把结果加进 `item.Children`。
4. 模板根据得到的 `NavigationItem` 树渲染嵌套的 `<ul>`。
5. `NavigationBuilder.Flatten` 做第二次统一遍历，服务扁平侧栏布局——同一棵组合树，换一种类似访问者的操作。

### 逐步：收集全部页面

1. 流水线步骤调用 `NavigationBuilder.CollectPages(rootNode, pagesList)`。
2. 遇到**叶子**（`MarkdownPage`）：追加到列表，返回。
3. 遇到**组合节点**（`ContentFolder`）：对每个子节点递归。

没有单独的“文件夹遍历器”和“页面遍历器”——一个方法，在共享的 `ContentNode` 类型上分两种情况。

### 组合与继承陷阱

不要把模型建成 `ContentFolder : MarkdownPage`，也不要说“文件夹是一种特殊页面”。MDWeb 建的是**“文件夹拥有子节点”**——这是包含关系，不是行为上的子类型多态。文件夹自己从不渲染成 HTML 页面。

---

## 例子 2：SastrugiUI — CompositeSastrugiValidator

### 问题

表单字段需要多条校验规则（必填、邮箱格式、最小长度）。字段控件应当调用**一个**校验器，收到**一个**结果——不必知道一共有多少条规则。

### 类的角色

| 类 | 模式角色 | 它包装什么 | 为什么 |
|-------|--------------|---------------|-----|
| **`ISastrugiValidator`** | 组件 | `Validate(object?) → SastrugiValidationResult` | 叶子和组合节点共享这个接口。 |
| **`RequiredValidator`、`EmailValidator` 等** | 叶子 | 单条规则的逻辑 | 各自独立校验。 |
| **`CompositeSastrugiValidator`** | 组合节点 | `IReadOnlyList<ISastrugiValidator> _validators` | 按顺序跑子节点；返回**第一处失败**，或判定有效。 |
| **`SastrugiFormField`** | 客户端 | 持有一个 `ISastrugiValidator`（常常是组合节点） | 在失焦或提交时调用一次 `Validate`。 |

```csharp
public sealed class CompositeSastrugiValidator : ISastrugiValidator
{
    private readonly IReadOnlyList<ISastrugiValidator> _validators;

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

### 逐步：校验一个邮箱字段

1. 视图模型构造 `new CompositeSastrugiValidator(new RequiredValidator(), new EmailValidator())`。
2. 赋给 `SastrugiFormField.Validator`。
3. 用户把字段留空 → `RequiredValidator` 失败 → 组合节点立刻返回（短路）。
4. 用户输入 `"not-an-email"` → 必填通过，邮箱失败。
5. 用户输入合法邮箱 → 所有叶子都通过 → `SastrugiValidationResult.Valid`。

字段自己从不循环校验器——组合节点把子节点的顺序和聚合策略封装起来。

**说明：** 这个组合是一条**线性列表**，不是很深的树。GoF 的组合模式两种都允许；教学要点是统一的 `ISastrugiValidator` 接口。

---

## 例子 3：SastrugiUI — 筛选表达式树

### 问题

筛选编辑器构建可视化的查询树：分组带 AND/OR 逻辑，里面有字段条件和嵌套分组。需要的操作包括：

- 把树绑定到层级 UI（子节点是 `ObservableCollection`）。
- 导出 SQL，又不让 `if (group) … else if (condition) …` 散落在代码库各处。

### 类的角色

| 类 | 模式角色 | 子节点 | 为什么 |
|-------|--------------|----------|-----|
| **`FilterNodeBase`** | 组件（抽象） | `abstract ObservableCollection<FilterNodeBase> Children` | 统一节点，带 `Parent`、`Depth`、`Accept(visitor)`。 |
| **`FilterGroupNode`** | 组合节点 | 可变的 `_children` 集合；`LogicalKind`（And/Or） | `AddCondition`、`AddGroup` 工厂方法；集合变化时接上 `Parent`。 |
| **`FilterConditionNode`** | 叶子 | 返回**空的** `_emptyChildren` 集合 | 字段路径、运算符、值——终端谓词。 |
| **`BasicFilterSqlExporter.Visitor`** | 客户端（访问者模式） | — | `VisitGroup` 经 `child.Accept(this)` 递归；`VisitCondition` 发出 SQL 片段。 |

```csharp
public sealed class FilterGroupNode : FilterNodeBase
{
    private readonly ObservableCollection<FilterNodeBase> _children = new();
    public FilterLogicalKind LogicalKind { get; set; }  // And / Or

    public FilterConditionNode AddCondition(string fieldPath, FilterCompareOperator op, ...)
    public FilterGroupNode AddGroup(FilterLogicalKind kind = FilterLogicalKind.And)
}
```

### 逐步：SQL 导出的遍历

1. 用户在 UI 里建树：根 AND 分组 → 条件 `"Name" Contains "foo"`，再加上一个含两个条件的嵌套 OR 分组。
2. 用户点击导出 → `BasicFilterSqlExporter.ToSql(document)`。
3. 导出器调用 `document.Root.Accept(new Visitor())`。
4. **在分组上：** 访问者遍历 `node.Children`，每个 `child.Accept(this)`，用 `" AND "` 或 `" OR "` 连接，并包上括号。
5. **在条件上：** 访问者发出 `"\"FieldPath\" LIKE '%' || 'value' || '%'"`（或相应的运算符）。
6. 客户端收到一条 SQL 字符串——从未查看节点的具体类型。

组合给出**结构**；访问者（Visitor，第 4 部分）给出**操作**，又不必修改节点类。两者合在一起，取代了重复的遍历分支。

---

## 组合操作小结

| 操作 | MDWeb | SastrugiUI 筛选 | SastrugiUI 校验 |
|-----------|-------|--------------|------------------|
| **遍历** | `NavigationBuilder.BuildNode` | `Accept(visitor)` | `CompositeSastrugiValidator.Validate` |
| **添加子节点** | `folder.Children.Add(page)` | `group.AddCondition(...)` | `new CompositeSastrugiValidator(a, b, c)` |
| **一致对待** | 导航里的文件夹或页面 | 导出里的分组或条件 | 单个校验器或组合校验器 |

---

## 什么时候组合模式合适

- 树形的领域模型（文件系统、组织架构、场景图、筛选语法树）。
- 同一棵树上的多种算法（导航、搜索、导出、校验）。
- UI 绑定里，容器和叶子出现在同一个控件中（树视图、筛选设计器）。

**安全性：** 要定下来组合节点是把操作传给所有子节点（校验：遇错即停），还是聚合结果（筛选 SQL：把全部合起来）。把这条策略写在组合类上。

## 下一章

[装饰器（Decorator） →](05-decorator-chi.md)
