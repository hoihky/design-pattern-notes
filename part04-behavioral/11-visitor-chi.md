---
title: 访问者
order: 11
---

# 访问者

**意图：** 把「在一棵对象结构上要做的那件事」从节点类里拿出来单独表示。以后要加一种新做法，写一个新的访问者就够了，节点类保持原样。

## 行为问题：操作与结构

组合结构（滤镜树、AST、场景图）里，**节点类型**往往比其上的**操作**更早稳定下来。反模式是把操作做成每个节点上的方法：

```csharp
class FilterGroupNode {
    public string ToSql() { ... }
    public string ToJson() { ... }
    public ValidationResult Validate() { ... }
}
```

每一种新的导出格式都要改每一个节点类——违反开闭原则。更糟的是，节点类吸进了互不相干的关注点（UI 状态 + SQL + JSON）。

**访问者（Visitor）** 把**结构**（带 `Accept` 的节点）和**操作**（带 `VisitGroup`、`VisitCondition` 的访问者）分开。要加第二种 SQL 方言，就加一个新的访问者类；节点类保持不动。

代价：新增一种**节点类型**时，**每一个**访问者接口方法都要更新——访问者适合结构稳定、操作还在演进的场合。

---

## 双分派

单分派：`node.Render()`——由变量的编译期类型选定方法。

访问者需要的是**运行时的节点类型**加上**运行时的访问者操作**：

```csharp
// 1. Client calls Accept on node
document.Root.Accept(visitor);

// 2. Node calls visitor with concrete type — overload resolution
public override T Accept<T>(IFilterNodeVisitor<T> visitor) => visitor.VisitGroup(this);

// 3. Visitor method runs operation for that node type
public string VisitGroup(FilterGroupNode node) { ... }
```

这就是**双分派**：`Accept` 和 `VisitGroup` 合在一起，选出正确的那份操作实现。

```mermaid
sequenceDiagram
    participant Client as BasicFilterSqlExporter
    participant Root as FilterGroupNode
    participant V as Visitor
    participant Cond as FilterConditionNode

    Client->>Root: Accept(visitor)
    Root->>V: VisitGroup(this)
    loop 每个子节点
        V->>Cond: child.Accept(this)
        Cond->>V: VisitCondition(this)
    end
    V-->>Client: SQL 字符串
```

---

## 四人组参与者 → SastrugiUI 滤镜编辑器

| GoF 角色 | SastrugiUI 类 | 状态 |
|----------|----------|------|
| **访问者** | `IFilterNodeVisitor<T>` | 操作逻辑在具体访问者里 |
| **具体访问者（ConcreteVisitor）** | `BasicFilterSqlExporter.Visitor` | 遍历期间的 `StringBuilder` |
| **元素（Element）** | `FilterNodeBase` | `Parent`、`Children`、`INotifyPropertyChanged` |
| **具体元素（ConcreteElement）** | `FilterGroupNode`、`FilterConditionNode` | 分组：逻辑种类 + 子节点；条件：字段、运算符、值 |
| **对象结构（ObjectStructure）** | 以 `FilterGroupNode` 为根的 `FilterDocument` | 树的形状 |
| **客户（Client）** | `BasicFilterSqlExporter.ToSql(document)` | 创建访问者，从根开始 `Accept` |

---

## 示例 1：SastrugiUI —— 滤镜树 → SQL（主要例子）

滤镜编辑器建的是一棵**组合（Composite）**树（第 3 部分）：分组里放条件，也可以嵌套分组。导出 SQL 是树上的一种**操作**——很适合访问者。

### 元素层次

**FilterNodeBase** — 抽象元素：

```csharp
public abstract class FilterNodeBase : INotifyPropertyChanged
{
    public FilterGroupNode? Parent { get; internal set; }
    public abstract ObservableCollection<FilterNodeBase> Children { get; }
    public abstract T Accept<T>(IFilterNodeVisitor<T> visitor);
}
```

**状态：** 父指针，以及给 MVVM 绑定用的属性变更通知（观察者（Observer）——第 7 章）。

**FilterGroupNode** — 组合元素：

- `_children` — `ObservableCollection<FilterNodeBase>`
- `_logicalKind` — `And` 或 `Or`
- `Accept` → `visitor.VisitGroup(this)`
- 变更方法：`AddCondition`、`AddGroup` — UI / 命令（Command）层使用它们；导出时访问者只读

**FilterConditionNode** — 叶子元素：

- `_fieldPath`、`_operator`、`_valueText`
- 空的 `Children` 集合（叶子标记）
- `Accept` → `visitor.VisitCondition(this)`

### 访问者接口

```csharp
public interface IFilterNodeVisitor<out T>
{
    T VisitGroup(FilterGroupNode node);
    T VisitCondition(FilterConditionNode node);
}
```

泛型 `T` 让同一次遍历可以产出 `string`（SQL）、`ValidationResult`、AST 等。

### 具体访问者：BasicFilterSqlExporter

对外的门面：

```csharp
public sealed class BasicFilterSqlExporter : IFilterSqlExporter
{
    public string ToSql(FilterDocument document) => document.Root.Accept(new Visitor());
```

私有的 `Visitor : IFilterNodeVisitor<string>`：

**VisitGroup：**

1. 空分组 → `"(1 = 1)"` 永真式（匹配全部的 SQL 片段）。
2. 按 `node.LogicalKind` 选择分隔符 ` AND ` 或 ` OR `。
3. 对每个子节点：`child.Accept(this)` — 递归的双分派。
4. 跳过只含空白的片段；非空结果用括号包起来。

**VisitCondition：**

- 把 `FilterCompareOperator` 映射成 SQL：`=`、`<>`，以及用 `||` 拼接的 `LIKE` 模式，偏向 ANSI 风格的方言。
- 给标识符加引号：`"field.path"`，引号本身要转义。
- 字面量：`'value'`，其中的 `'` 要加倍。

**遍历期间的状态：** `StringBuilder` 局部于递归调用——每次 `ToSql` 调用，访问者实例都在栈上。

### 走读：(A AND B) OR C

树：

```
根（OR）
├── 分组（AND）
│   ├── 条件：Name Contains "foo"
│   └── 条件：Age >= 18
└── 条件：Status = Active
```

用散文把遍历走一遍：

1. `ToSql` 调用 `Root.Accept(visitor)`。
2. `VisitGroup(Root OR)` 分配 builder，写下 `(`。
3. 第一个子节点：嵌套分组 `Accept` → `VisitGroup(AND)`。
4. AND 分组访问 Name Contains → `VisitCondition` → `"Name" LIKE '%' || 'foo' || '%'`。
5. AND 先接上 ` AND `，再接上 Age >= 18。
6. OR 分组接上第一段，然后是 ` OR `，然后是 Status 条件。
7. 闭合括号；返回最终字符串。

导出器里没有 `switch (node.GetType())`——访问者接口一扩展，编译器就会要求把对应实现补上。

### 新增一种操作（开闭原则上的收益）

| 任务 | 要改的地方 |
|------|------------|
| JSON 导出 | 新的 `FilterJsonExporter`，加上 `IFilterNodeVisitor<string 或 JsonNode>` |
| 校验字段 | `FilterValidationVisitor : IFilterNodeVisitor<ValidationResult>` |
| 美化打印 | 新的访问者 |

新的导出**不要去改** `FilterGroupNode` 或 `FilterConditionNode`。

### 新增一种节点类型（访问者的代价）

如果加上 `FilterInConditionNode`（SQL 的 `IN (...)`）：

1. 新的节点类，带 `Accept`。
2. 给**每一个**访问者接口实现加上 `VisitIn(...)`。
3. 更新 UI，使它能创建 IN 节点。

访问者拿**操作可扩展**换**结构稳定**。

---

## SastrugiUI 里的访问者、组合与观察者

| 模式 | 在滤镜编辑器里的角色 |
|------|------------------------|
| **组合** | `FilterGroupNode` 树 |
| **访问者** | SQL 导出，以及将来的分析器 |
| **观察者** | `INotifyPropertyChanged` 在编辑时刷新 UI |
| **命令** | `FilterEditorRelayCommand`，用于添加、移除、导出按钮 |

第 5 部分（`05-sastrugiui-filter-editor-chi.md`）把这些合在一起讲——访问者这一章把行为层补齐。

---

## 访问者与按类型 switch

反模式：

```csharp
string Export(FilterNodeBase node) => node switch
{
    FilterGroupNode g => ExportGroup(g),
    FilterConditionNode c => ExportCondition(c),
    _ => throw new ...
};
```

一种操作时这样能工作。第三种操作会在另一个方法里把 switch 再抄一遍。访问者把所有分组逻辑放在 `VisitGroup`，所有条件逻辑放在 `VisitCondition`——每个访问者类是一个内聚的操作模块。

| 做法 | 新操作 | 新节点类型 |
|------|--------|------------|
| 每种操作一个 switch | 新的 switch 方法 | 改每一处 switch |
| 访问者 | 新的访问者类 | 改每一个访问者接口 |

操作在变多，就选访问者；节点类型在变多、而且只有一种操作，就选 switch。

---

## 访问者会碍事的时候

- 结构每个迭代周期都在变——访问者接口也跟着反复改。
- 只有一种简单操作——`Accept` 这套仪式只是多了一层间接。
- 横切在节点上的行为（赋值时校验）属于节点，不属于访问者。

SastrugiUI 的滤镜编辑器：**稳定**的节点种类（分组、条件），**多个**导出和分析目标——访问者合适。

---

## 迭代器（Iterator）与访问者（再访）

| 迭代器 | 访问者 |
|--------|--------|
| 「把下一个节点给我」 | 「按节点类型做一件有类型的事」 |
| 所有元素共用同一段循环体 | 每种元素类型一个不同的方法 |
| 把条件摊成一份列表 | 带分组语义的递归 SQL |

也可以用迭代器遍历树，再按类型 switch——那样就失去编译器对访问者方法的强制检查。

---

## 第 4 部分小结

| 模式 | 最主要的例子 | 行为上的焦点 |
|------|--------------|--------------|
| 责任链（Chain of Responsibility） | MDWeb 管道、LightMediator 中间件 | 把发送方和处理链解开 |
| 命令 | LightMediator + ImgKit 命令 | 把请求封装成对象 |
| 迭代器 | Afire 的 `LinkedList::Iterator` | 遍历时不暴露存储 |
| 中介者（Mediator） | `LightMediator.Mediator` | 在同事之间做枢纽路由 |
| 备忘录（Memento） | Afire 场景序列化 | 不透明快照，加上保管快照的一方 |
| 观察者 | 通知、ECS 信号、MVVM | 一对多的更新传播 |
| 状态（State） | Afire 的 `FsmStateMachine` | 多态的生命周期模式 |
| 策略（Strategy） | ImgKit 滤镜、MDWeb 渲染器 | 可互换的算法 |
| 模板方法（Template Method） | `ImageProcessingHandlerBase` | 固定骨架，用钩子容纳变化 |
| 访问者 | SastrugiUI 的 `IFilterNodeVisitor` | 在稳定的组合结构上添加操作 |

行为模式放在一起回答的是：**谁和谁说话、谁拥有哪段算法、变化怎样保持可扩展**，同时避免上帝类。

---

## 下一章

[第 5 部分：模式组合简介 →](../part05-combining/01-introduction-chi.md)
