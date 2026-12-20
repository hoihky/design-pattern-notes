---
title: 模型-视图-视图模型（MVVM）基础
order: 2
---

# 模型-视图-视图模型（MVVM）基础

**模型-视图-视图模型（MVVM）** 是一种表现层的拆法：界面标记、屏幕上的状态与动作、领域数据各放一处。它后来成了 WPF、Xamarin、Avalonia 和 MAUI 的通行做法，因为界面因此**测得到**，设计人员也可以**单独改标记**，不必和逻辑挤在同一个文件里。

## MVVM 要解决的问题

不这样拆的话，逻辑会堆进视图：

```csharp
// Anti-pattern: logic in code-behind
private void SaveButton_Click(object sender, RoutedEventArgs e)
{
    if (string.IsNullOrWhiteSpace(EmailTextBox.Text)) { /* show error */ return; }
    _api.SaveUser(EmailTextBox.Text, NameTextBox.Text);
    StatusLabel.Text = "Saved!";
}
```

问题在于：

- **没法单测**——要测保存逻辑，就得把控件实例化出来
- **耦得太死**——视图认识 API 客户端、校验和格式化
- **设计人员施展不开**——XAML 和 C# 逻辑缠在一起

MVVM 把逻辑挪进**视图模型**。视图用声明式绑定去连它，而不是在事件函数里直接写规则。

## 三个层

```mermaid
flowchart LR
    VIEW[视图 - XAML 与极薄的代码隐藏]
    VM[视图模型 - 表现状态与命令]
    MODEL[模型 - 领域数据 / 服务]
    VIEW -->|绑定| VM
    VM -->|使用| MODEL
```

| 层 | 职责 | 不该做的事 |
|-------|----------------|------------|
| **模型** | 领域实体、服务、普通数据 | 引用界面框架 |
| **视图** | 布局、样式、接住用户输入 | 装进业务规则 |
| **视图模型** | 暴露可绑定的状态；把用户动作翻译出去 | 引用具体控件（`TextBox`） |

**数据怎么走：** 视图绑定到视图模型的属性。用户改动以**双向**方式流进视图模型。视图模型再去调用模型或服务。模型一侧有变化时通知视图模型；视图模型引发 `PropertyChanged`；视图自己刷新。

## INotifyPropertyChanged — 绑定契约

界面框架得知道视图模型里的数据什么时候变了。.NET 提供的是：

```csharp
public interface INotifyPropertyChanged
{
    event PropertyChangedEventHandler? PropertyChanged;
}
```

`Email` 一变，视图模型就这样通知：

```csharp
PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(nameof(Email)));
```

绑了 `TextBox.Text="{Binding Email}"` 之后，不必在代码隐藏里手写 `textBox.Text = ...`。

### SetField 辅助写法

SastrugiUI 和 Spark Studio 都是把一小段辅助代码重复写在各处，而不是抽一个共用基类：

```csharp
private string _email = "";
public string Email
{
    get => _email;
    set
    {
        if (SetField(ref _email, value))
            OnPropertyChanged(nameof(EmailError)); // dependent property
    }
}

private bool SetField<T>(ref T field, T value, [CallerMemberName] string? name = null)
{
    if (EqualityComparer<T>.Default.Equals(field, value)) return false;
    field = value;
    OnPropertyChanged(name);
    return true;
}
```

**为什么没有 ViewModelBase？** 每个演示用的视图模型都自己收着这段逻辑。库也不强迫使用方去继承某个基类。

## ICommand — 把用户动作包起来

按钮需要一个能执行的动作，并且和事件处理函数脱开。WPF 和 Avalonia 露出的是 `ICommand`：

```csharp
public interface ICommand
{
    bool CanExecute(object? parameter);
    void Execute(object? parameter);
    event EventHandler? CanExecuteChanged;
}
```

视图模型把命令做成属性：

```csharp
public ICommand SaveCommand { get; }
```

XAML 这样绑：

```xml
<Button Content="Save" Command="{Binding SaveCommand}" />
```

视图并不知道保存*具体做什么*——它只知道视图模型提供了一个命令。

### RelayCommand — 轻量实现

SastrugiUI 的 `FilterEditorRelayCommand` 包住一个 `Action`：

```csharp
public sealed class FilterEditorRelayCommand : ICommand
{
    private readonly Action _execute;
    private readonly Func<bool>? _canExecute;

    public FilterEditorRelayCommand(Action execute, Func<bool>? canExecute = null)
    {
        _execute = execute ?? throw new ArgumentNullException(nameof(execute));
        _canExecute = canExecute;
    }

    public bool CanExecute(object? parameter) => _canExecute?.Invoke() ?? true;
    public void Execute(object? parameter) => _execute();
    public event EventHandler? CanExecuteChanged;

    public void RaiseCanExecuteChanged() =>
        CanExecuteChanged?.Invoke(this, EventArgs.Empty);
}
```

**CanExecute** 在异步工作进行时把按钮关掉（`IsSaving == true`）。**RaiseCanExecuteChanged** 告诉界面重新判断按钮能不能点。

## 数据绑定的几种方式

| 绑定 | 示例 | 用在哪里 |
|---------|---------|----------|
| 单向 | `Text="{Binding Title}"` | 只显示的标签 |
| 双向 | `Text="{Binding Email}"` | 表单字段 |
| 命令 | `Command="{Binding SaveCommand}"` | 按钮、菜单项 |
| 集合 | `ItemsSource="{Binding Items}"` | 列表、树 |

Avalonia 可以用 `x:DataType` 做编译期绑定——属性名写错，生成时就能抓住。

## 视图怎么接上

**演示页**（SastrugiUI.Demo）在代码隐藏里设置 DataContext：

```csharp
public FormsDemo()
{
    InitializeComponent();
    DataContext = new FormsDemoViewModel();
}
```

**应用程序**（Spark Studio）通过依赖注入拿到视图模型：

```csharp
desktop.MainWindow = new MainWindow
{
    DataContext = Services.GetRequiredService<MainWindowViewModel>(),
};
```

有了依赖注入，测试视图模型时可以换成假的 `IMediator` 和服务。

## MVVM、MVC 与 MVP

| 模式 | 视图何时更新 | 控制器 / 呈现器做什么 |
|---------|-------------------|---------------------------|
| **MVC** | 模型变了；视图也可能自己去拉 | 控制器分发请求 |
| **MVP** | 呈现器把数据推给被动的视图 | 呈现器握着全部逻辑 |
| **MVVM** | 绑定让视图和视图模型保持同步 | 视图模型暴露状态；视图靠绑定自己更新 |

MVVM 最合声明式的 XAML 这一路。

## 控件内部的 MVVM（不只是页面）

可复用控件可以自己带一个视图模型：

- `FilterEditor` 控件在 `Document` 被赋值时创建 `FilterEditorViewModel`
- `CheckedListRowModel` 是虚拟化列表里每一行的微型视图模型

**页面**的视图模型和**控件**的视图模型可以同时在。控件露出可绑定的表面；页面负责把导航编排起来。

## 常见错误

| 错误 | 改法 |
|---------|-----|
| 视图模型直接引用 `TextBox` | 改成暴露 `string Email` 属性 |
| 模型什么都去实现 `INotifyPropertyChanged` | 让视图模型包住模型；简单场合模型可以保持普通对象 |
| 把界面上的 `ICommand` 和命令查询职责分离（CQRS）的 `IRequest` 混为一谈 | 界面命令 = 按钮动作；CQRS 命令 = 应用消息（第 6 部分第 7 章） |
| 一个视图模型堆 50 个属性 | 按屏幕或功能拆开 |

界面上的 `ICommand` 只代表“用户按了这个按钮”。CQRS 里的请求则是穿过应用边界的一条消息，两者名字都叫命令，装的不是同一层的东西。

## 没有 MVVM 会坏在哪里？

- 界面每次改动，都要去改代码隐藏里的事件处理
- 单元测试得备好界面线程和控件树
- 设计人员没法单独改 XAML
- 同一套表现逻辑要在桌面和移动端之间复用时，只能复制粘贴

## 下一章

[SastrugiUI 中的 MVVM →](03-mvvm-sastrugiui-chi.md)
