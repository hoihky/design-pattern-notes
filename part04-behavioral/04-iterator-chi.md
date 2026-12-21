---
title: 迭代器
order: 4
---

# 迭代器

**意图：** 给聚合对象配一条按顺序取出元素的路。调用方走这条路即可，不必知道元素在对象内部如何排布。

## 行为问题：遍历与结构

集合把**存储**（数组、链表、树、列式批次）藏在 API 后面。调用方常常需要**顺序访问**——处理每一页、每一个节点、每一行——却不必知道背后是连续内存、指针链，还是惰性的文件 I/O。

没有迭代器（Iterator）时有两种失败：

1. **抽象泄漏** —— 暴露 `Node*`、内部数组或 `Children` 列表；调用方耦合到结构上，存储一变就坏。
2. **遍历被复制** —— 每种算法都重写一遍行走逻辑（递归下树、UTF-8 解码、按批分页）。

迭代器把**遍历协议**和**容器实现**分开。客户要的是 `Begin` / `End` 或 `foreach`；聚合提供一个知道如何前进的迭代器。多个迭代器可以同时遍历同一结构（失效规则要定义清楚）。

这从根本上是一种**行为型**模式：它把「怎么走」的职责交给一个协作者，而不是交给每一个消费者。

## 四人组（GoF）参与者 → 真实的类

| GoF 角色 | Afire 的 `LinkedList` | C# 的 `foreach` / LINQ | MDWeb 导航 |
|----------|-------------------|----------------------|------------------|
| **迭代器** | `LinkedList<T>::Iterator` | `IEnumerator<T>` | （`NavigationBuilder` 里的隐式递归） |
| **具体迭代器（ConcreteIterator）** | 持有 `LinkedListNode<T>* current` | 集合上的枚举器 | — |
| **聚合（Aggregate）** | `LinkedList<T>` | `IEnumerable<T>` | `ContentFolder` / 内容树 |
| **客户（Client）** | range-for 的循环体 | 管道代码 | `NavigationBuilder.CollectPages` |

---

## 示例 1：Afire —— LinkedList::Iterator（经典外部迭代器）

Afire 的标准库包含一份双向链表，用在可能出现 `std::list` 的地方，并带有显式迭代器，以便兼容 C++ 的 range-for。

### 聚合的状态

`LinkedList<T>` 持有：

- `head`、`tail` —— 指向第一个 / 最后一个 `LinkedListNode<T>` 的指针
- `num` —— 元素个数

节点存放 `value`、`prev`、`next`。除了通过迭代器，链表**不**把节点指针公开出去。

### 迭代器的状态与行为

```cpp
class Iterator {
    LinkedListNode<T>* current = nullptr;
public:
    explicit Iterator(LinkedListNode<T>* node) : current(node) {}
    T& operator*() const { return current->value; }
    Iterator& operator++() { current = current->next; return *this; }
    bool operator==(Iterator other) const { return current == other.current; }
};
```

| 方法 | 角色 |
|--------|------|
| `Begin()` | 返回位于 `head` 的迭代器 |
| `End()` | 返回位于 `nullptr` 的迭代器（哨兵） |
| `operator++` | 让 `current` 沿 `next` 前进 |
| `operator*` | 解引用的是**值**，不是节点 |

**谁调用谁：** 客户代码（或 range-for 被编译器展开之后）把迭代器和 `End()` 比较、递增、读取 `*it`。`LinkedList` 从不运行循环体——它只负责把迭代器造出来。

### 时序走读

```mermaid
sequenceDiagram
    participant Client as for 循环
    participant List as LinkedList
    participant It as Iterator
    participant Node as LinkedListNode

    Client->>List: Begin()
    List-->>It: Iterator(head)
    loop 当 It != End()
        Client->>It: operator*
        It->>Node: 读取 value
        Client->>It: operator++
        It->>It: current = current->next
    end
```

### 失效规则（源码里写了）

跨过 `PushBack` 时迭代器仍然有效，**除非**迭代器所指的那个节点被擦除。这份契约符合典型的链表迭代器语义——调用方不应在自己控制不了的修改操作之间继续握着迭代器。

### ConstIterator

平行的 `ConstIterator` 和 `Begin() const` 允许只读遍历，而不交出可变的 `T&`——与 STL 里的 `const_iterator` 是同一种做法。

### 取舍

| 收益 | 代价 |
|---------|------|
| 两端插入是 O(1) | 不能按索引随机访问 |
| range-for 用起来顺手 | 指针追逐，对比数组的缓存局部性 |
| 有封装 | 外部迭代器比内部迭代器啰嗦 |

**替代做法：** 容器若支持随机访问，用基于索引的 `for (i < size)`；内部迭代器（C++20 协程）；回调 `ForEach(fn)`（不能同时进行多次遍历）。

---

## 示例 2：Afire —— Utf8String::ConstIterator（把遍历逻辑做成迭代器）

UTF-8 字符串**不是**一个字节对应一个码点。朴素的 `for (i = 0; i < length; i++)` 会在多字节序列上出错。

`Utf8String::ConstIterator`（引擎文档里提到）通过 `NextCodepoint()`，按**解码后的码点宽度**前进。这个迭代器封装了：

- 字符串里当前的字节偏移
- UTF-8 前导字节和后续字节的解码规则

**行为上的要点：** **聚合**看起来仍是一块字节缓冲区；**迭代器**拥有「一个元素是什么」的算法。客户迭代的是**字符**，不必在每个循环里自己去调解码辅助函数。

CubelythicDB 扫描列式批次时是同一种做法：逻辑上的「行」迭代可以跳过内部的列布局——语言层面对抽象做 `foreach`，把物理存储藏起来。

---

## 示例 3：MDWeb —— 树遍历（隐式迭代器）

MDWeb 的内容模型是文件夹和 Markdown 页面组成的**树**。`ReadContentStep` 把树载入 `SiteContext.Root`。`NavigationBuilder.CollectPages` 递归走这棵树，把页面摊平进 `context.AllPages`：

```csharp
// Conceptual: recursive descent over ContentFolder.Children
private static NavigationNode BuildNode(ContentNode node) { ... }
```

没有名叫 `IEnumerator<ContentNode>` 的类型，但行为对得上迭代器：

- 对组合而成的结构做**顺序访问**
- 管道里的每一步都**不必**看见内部子节点存储的细节
- 每一页最终出现在 `AllPages` 里，供 `RenderMarkdownStep` 做 foreach

### 可以改成显式的

重构出 `IEnumerable<ContentPage> EnumeratePages(ContentNode root)` 将能够：

- 把行走顺序集中起来（深度优先，或广度优先）
- 树变得巨大时做惰性求值
- 给管道步骤一个统一的 `foreach (var page in ...)`

今天，`RenderMarkdownStep` 里**先摊平再循环**，是集合层面上的迭代器：

```csharp
foreach (var page in context.AllPages)
{
    var result = markdownRenderer.Render(page.RawMarkdown);
    page.HtmlContent = result.Html;
}
```

这个迭代器由 C# 编译器在 `List<T>` 上生成——经由 `IEnumerable`，仍然是迭代器模式。

---

## 示例 4：C# 的 foreach 与 IEnumerable

.NET 把迭代器做成主流，靠的是：

- `IEnumerable<T>` —— 聚合暴露 `GetEnumerator()`
- `IEnumerator<T>` —— `MoveNext()`、`Current`、`Dispose()`
- `foreach` —— 语法糖

SastrugiUI 的 `FilterGroupNode.Children` 是 `ObservableCollection<FilterNodeBase>`。UI 和访问者（Visitor）用 `foreach` 迭代子节点——每个子节点可能是 `FilterConditionNode`，也可能是嵌套的 `FilterGroupNode`（组合（Composite）加上遍历）。

CubelythicDB 的执行引擎迭代 `IColumnarBatch` 的行，而不暴露列缓冲区——同一份解耦，发生在数据面这个尺度上。

---

## 外部迭代器与内部迭代器

| 外部（Afire 的 C++） | 内部（C# 的 foreach） |
|---------------------|------------------------|
| 客户驱动 `++` | 枚举器驱动 `MoveNext` |
| 可以有多种遍历策略 | 每个 `GetEnumerator` 只有一套协议 |
| 显式的结束哨兵 | `MoveNext` 返回 false |
| Afire 的 `LinkedList::Iterator` | MDWeb 的 `foreach (var page in ...)` |

四人组的目录强调外部迭代器；现代 C# 偏向内部迭代器。两者都满足「遍历，而不把表示暴露出去」。

---

## 迭代器与访问者

两者都在结构上行走；职责不一样：

| 迭代器 | 访问者 |
|----------|---------|
| **问题：**「下一个元素是什么？」 | **问题：**「对每一种元素类型施加什么操作？」 |
| 一种遍历机制 | 多种操作（`VisitGroup`、`VisitCondition`） |
| Afire 的链表行走 | SastrugiUI 的滤镜树导出 SQL |
| 客户提供循环体 | 访问者提供按类型划分的方法 |

SastrugiUI 的滤镜编辑器用**访问者**做 SQL 导出，也可以用迭代器做「列出全部条件」——二者互补。

---

## 易错点

- **并发修改** —— 迭代的同时修改集合，会使枚举器失效（.NET 里抛出 `InvalidOperationException`）。
- **在链式结构上暴露原始索引** —— 把迭代器抽象的目的抵消掉。
- **巨大的惰性序列** —— 不用迭代器的话，对巨大的树急切调用 `ToList()` 会浪费内存。

---

## 取舍小结

| 在这些情况下用迭代器 | 在这些情况下考虑别的做法 |
|-------------------|---------------------------|
| 多种算法共享同一种行走顺序 | 一个 `ForEach` 回调就够 |
| 表示以后可能会变 | 公开的只读索引访问会永远稳定 |
| 需要惰性或分页的访问 | LINQ 表达的已经是查询，而不是行走 |

---

## 下一章

[中介者（Mediator） →](05-mediator-chi.md)
