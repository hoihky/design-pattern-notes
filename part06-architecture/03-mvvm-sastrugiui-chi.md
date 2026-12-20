---
title: SastrugiUI 中的模型-视图-视图模型（MVVM）
order: 3
---

# SastrugiUI 中的模型-视图-视图模型（MVVM）

SastrugiUI 是一套 Avalonia 界面工具包。**模型-视图-视图模型（MVVM）** 在这里把标记、可绑定状态和命令分开，于是界面可以不靠事件函数堆逻辑。它的 **SastrugiUI.Demo** 展廊和 **SastrugiUI.Data** 控件，把这种拆法放在两个尺度上：演示页用 `Models/`、`ViewModels/`、`Views/` 三个文件夹摆开；可复用控件则把视图模型嵌在控件里面。

## 项目布局 — MVVM 的典型文件夹

```
sastrugiui/src/SastrugiUI.Demo/
├── Models/           # 演示用的数据对象（DemoCheckedListNode、DemoTreeData）
├── ViewModels/       # 每个演示页一个视图模型
└── Views/Demos/      # XAML + 极薄的代码隐藏
```

这三个文件夹就是 MVVM 的教学布局：**模型**放数据的形状，**视图模型**放表现状态和命令，**视图**放标记。

---

## 例 1：筛选编辑器 — 产品级控件里的 MVVM

筛选编辑器是 SastrugiUI 里最完整的 MVVM 例子——一个可复用控件，自带视图模型、命令、实时 SQL 预览，以及树绑定。

### 要解决的问题

用户要搭出嵌套的 AND/OR 筛选树（条件放在分组里面）。界面必须：

- 用工具栏按钮添加、删除分组和条件
- 把树视图绑到文档结构上
- 用户一边改，一边看到实时 SQL
- 换一个应用还能复用，不必把逻辑抄进每一个页面

### 各层怎么分

| 层 | 类型 | 角色 |
|-------|------|------|
| **模型** | `FilterDocument` | 普通文档：根分组、字段列表——没有 Avalonia 类型 |
| **模型（树）** | `FilterGroupNode`、`FilterConditionNode` | 可绑定的树节点，带 `INotifyPropertyChanged` |
| **视图模型** | `FilterEditorViewModel` | 命令、选中项、SQL 预览，并接上树的变更事件 |
| **视图** | `FilterEditor` 控件 + `FilterEditor.axaml` 主题 | 设置 `DataContext`，承载绑定 |

### FilterEditorViewModel 做什么

源码把自己的角色写得很明白：*“FilterEditor 的 MVVM 表面：命令、选中项、SQL 预览，以及和文档树的实时接线。”*

构造时它会：

1. 记下 `FilterDocument` 和 `IFilterSqlExporter`（SQL 方言上的策略）
2. 用 `FilterEditorRelayCommand` 建出五个 `ICommand`
3. 订阅 `Fields.CollectionChanged`，并递归地给树上每个节点接上 `PropertyChanged`
4. 调用 `RefreshSql()`，把 `SqlPreview` 填上

```csharp
AddAndGroupCommand = new FilterEditorRelayCommand(() => AddGroup(FilterLogicalKind.And));
AddOrGroupCommand = new FilterEditorRelayCommand(() => AddGroup(FilterLogicalKind.Or));
AddConditionCommand = new FilterEditorRelayCommand(AddCondition);
RemoveSelectedCommand = new FilterEditorRelayCommand(RemoveSelected, CanRemoveSelected);
RemoveNodeCommand = new FilterEditorNodeCommand(RemoveNode);
```

**`SqlPreview`** 是只读的可绑定属性。任一节点的属性一变，`OnNodePropertyChanged` 就调用 `RefreshSql()`，跑基于访问者的导出器（第 4 部分），再更新预览字符串。

**`SelectedNode`** 记着树上的选中项，删除时才知道动哪一个节点。

### FilterEditor 控件 — 视图负责什么

`FilterEditor` 控件（视图）**不含**筛选逻辑。`Document` 属性变化时：

1. 丢掉旧的视图模型（退订树上的事件——免得泄漏）
2. 创建 `new FilterEditorViewModel(document)`
3. 把控件根上的 `DataContext` 设过去

主题里的 XAML 把工具栏按钮绑上：

```xml
<Button Content="+ AND group" Command="{Binding AddAndGroupCommand}" />
<Button Content="Remove selected" Command="{Binding RemoveSelectedCommand}" />
```

树绑到 `Document.Root.Children`。条件编辑器绑到选中项上的节点属性。

### 走一遍：用户点击 “+ AND group”

1. 按钮的 `Command` 调用 `AddAndGroupCommand.Execute`
2. 视图模型的 `AddGroup(And)` 创建 `FilterGroupNode`，加进父节点的子级
3. `WireFilterGroup` 订阅新节点的事件
4. `RefreshSql()` 执行 `IFilterSqlExporter.Export(document.Root)`
5. `SqlPreview` 的 setter 引发 `PropertyChanged`
6. 视图里绑定的 `TextBlock` 更新 SQL 文本

**代码隐藏里没有点击处理函数**——走的是纯粹的 MVVM 命令流。

---

## 例 2：表单演示 — 双向绑定与校验

`FormsDemoViewModel` 把表单字段做成可绑定属性：

- `Email`、`EmailError`、`SearchQuery`、`Password`、`Theme`、`Volume`
- `ValidateEmailCommand`、`ClearErrorsCommand`
- `EmailValidator`，类型是 `ISastrugiValidator`，给自定义的 `SastrugiFormField` 控件用

XAML 做双向绑定：

```xml
<TextBox Text="{Binding Email}" />
<sky:SastrugiFormField ErrorMessage="{Binding EmailError}" Validator="{Binding EmailValidator}">
```

**视图模型负责：** 在命令里跑校验，把 `EmailError` 字符串设上。**视图负责：** `EmailError` 非空时画出错误样式。

这样，*校验策略*（视图模型 + `SastrugiValidators` 工厂）和*错误怎么显示*（控件模板）就分开了。

---

## 例 3：基础控件演示 — CanExecute 与异步命令

`PrimitivesDemoViewModel` 演示怎样把命令闸住：

```csharp
SaveCommand = new RelayCommand(ExecuteSave, () => !IsSaving);

// In IsSaving setter:
((RelayCommand)SaveCommand).RaiseCanExecuteChanged();
```

`IsSaving` 为真时，保存按钮不可用。XAML 还把进度指示上的 `IsLoading="{Binding IsSaving}"` 绑上。

**要记住的一点：** 异步的界面工作在忙碌状态变化时必须更新 `CanExecute`，不然用户连点，会发出重复请求。

---

## 例 4：CheckedListRowModel — 每一行一个微型视图模型

虚拟化列表会回收可视元素。每个看得见的行都需要能活过回收的可绑定状态（`IsChecked`、`IsExpanded`、`IsSelected`）。

`CheckedListRowModel` 是**行这一级的视图模型**：

- 持有显示文本和展开状态
- 暴露惰性的 `ToggleExpandCommand`（只有这一行有子项时才创建）
- `CheckedListBox` 通过 `ICheckedListItemAdapter` 生成行模型（适配器模式，第 3 部分）

控件把 CheckBox 的 `IsChecked` 绑到行模型，而不是直接绑领域对象。领域对象留在页面视图模型（`ListDemoViewModel`）的 `ObservableCollection` 里。

---

## 例 5：选择器演示 — 没有命令的 MVVM

不是每个屏幕都需要 `ICommand`。`PickersDemoViewModel` 暴露的是计算出来的只读属性：

```csharp
public string FormattedDate => SastrugiPickerFormat.FormatDate(SelectedDate, Culture);
```

`SelectedDate` 或 `Culture` 一变，setter 就调用 `Notify(nameof(FormattedDate), nameof(FormattedLongDate), ...)`。

**这里要学的是：** MVVM 首先是**可绑定的表现状态**。命令负责动作；计算属性负责格式化之后的显示。

---

## SastrugiUI 的 MVVM 和其他模式

| 模式 | 在 SastrugiUI 的 MVVM 里出现在哪 |
|---------|---------------------|
| **命令**（GoF） | `FilterEditorRelayCommand`、演示里的 `RelayCommand` |
| **观察者** | `INotifyPropertyChanged`、`CollectionChanged` |
| **策略** | 视图模型里可替换的 `IFilterSqlExporter` |
| **组合 + 访问者** | 筛选树模型；SQL 导出（第 4 部分、第 5 部分） |
| **适配器** | 列表绑定用的 `ICheckedListItemAdapter` |

---

## 这里如果没有 MVVM 会坏在哪里？

- 每个需要筛选的应用都得把 `FilterEditor` 的逻辑再抄一遍
- SQL 预览要更新的话，每个字段编辑器都得手写 `TextChanged` 处理
- 虚拟化列表的勾选状态会在行被回收时弄乱
- 演示展廊没法再当控件使用方的复制参考

## 下一章

[应用规模的 MVVM →](04-mvvm-spark-studio-chi.md)
