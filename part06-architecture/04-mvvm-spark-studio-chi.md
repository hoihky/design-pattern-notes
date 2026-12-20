---
title: 应用规模的模型-视图-视图模型（MVVM）
order: 4
---

# 应用规模的模型-视图-视图模型（MVVM）—— Spark Studio

**Spark Studio** 是 Afire 游戏引擎的 Avalonia 桌面编辑器。**模型-视图-视图模型（MVVM）** 在这里超出了演示页：界面标记归视图，屏幕状态和用户动作归视图模型，于是外壳可以单独测。它有独立的 **ViewModels 项目**、依赖注入、异步加载层级，并用 **LightMediator** 把用例派发出去。

## 放到应用规模上会遇到什么

游戏编辑器的外壳必须：

- 显示项目标题、层级树和选中状态
- 从引擎会话里异步加载实体层级
- 把用户动作（选中实体、刷新）送走，别把 `MainWindow.axaml.cs` 撑大
- 保持可测——视图模型的单元测试不必把 Avalonia 拉起来

每个窗口里写 `new ViewModel()` 的演示写法撑不住。应用需要**组合根**，也需要**注入进来的服务**。

## 项目结构

```
spark-studio/
├── src/SparkStudio/              # 视图（MainWindow.axaml）、应用启动
├── src/SparkStudio.ViewModels/     # 只有视图模型——理想情况下不引用 Avalonia
└── src/SparkStudio.Application/  # 服务、DTO（若有）
```

把视图模型放进自己的程序集，是为了卡住一件事：**表现逻辑不引用 XAML 类型**。

## 组合根 — App.axaml.cs

Spark Studio 注册服务，再从依赖注入里解析出 `MainWindowViewModel`：

```csharp
services.AddSingleton<MainWindowViewModel>();
Services = services.BuildServiceProvider();

desktop.MainWindow = new MainWindow
{
    DataContext = Services.GetRequiredService<MainWindowViewModel>(),
};
```

**为什么主窗口的视图模型用单例？** 一个进程只有一个编辑器外壳；层级状态要在一次次交互之间留着。用作用域或瞬态的话，每次解析都会把树清掉重来。

## MainWindowViewModel 负责什么

`MainWindowViewModel` 是编辑器外壳的表现层大脑：

| 关注点 | 视图模型怎么处理 |
|---------|--------------------------|
| 项目标题 | 可绑定的 `ProjectTitle` 属性 |
| 层级数据 | `ObservableCollection<HierarchyNodeDto> HierarchyNodes` |
| 选中 | `SelectedEntityId`——setter 触发异步的 `SelectEntityAsync` |
| 引擎访问 | 注入的 `ISparkEngineSession`、`HierarchyService` |
| 用例分发 | 注入的 `IMediator`，用来发送命令（命令查询职责分离（CQRS），第 8 章） |

CQRS 在这里的意思是：用户的一次操作收成一条应用消息，经 `IMediator` 送出去，而不是在窗口代码里直接改引擎。

### INotifyPropertyChanged — SetField 写法

和 SastrugiUI 演示里同一套习惯：

```csharp
private bool SetField<T>(ref T field, T value, [CallerMemberName] string? propertyName = null)
{
    if (EqualityComparer<T>.Default.Equals(field, value)) return false;
    field = value;
    OnPropertyChanged(propertyName);
    return true;
}
```

### 属性 setter 里的异步副作用

用户选中层级里的一个节点时：

```csharp
public string? SelectedEntityId
{
    get => _selectedEntityId;
    set
    {
        if (!SetField(ref _selectedEntityId, value)) return;
        _ = SelectEntityAsync(value); // fire-and-forget with error handling inside
    }
}
```

**这个设计是这样选的：** 选中本身是可绑定状态；副作用（告诉引擎当前选的是哪个实体）跟着自动发生。另一种做法是显式的 `SelectEntityCommand`——更好测，手续也更多。

Spark Studio 用的是**混合**：有些按钮仍在 XAML 里写 `Click=`，再转到视图模型的方法——正在往完整的命令绑定迁，还没迁完。

## 视图绑定 — MainWindow.axaml

```xml
<TextBlock Text="{Binding ProjectTitle}" />
<ListBox ItemsSource="{Binding HierarchyNodes}"
         SelectedValue="{Binding SelectedEntityId}"
         SelectedValueBinding="{Binding Id}" />
```

视图里**只有布局和样式**。基本的选中同步不需要 `ListBox.SelectionChanged` 处理函数——双向绑定会把 `SelectedEntityId` 传过去。

## 视图模型的依赖 — 整洁架构（Clean Architecture）的边界

整洁架构要求源码依赖朝内：内层不认识窗口、数据库或引擎动态库。`MainWindowViewModel` 的构造函数拿到的是抽象：

- `IMediator`——应用消息（不是 `HttpClient`，也不是直接引用引擎 DLL）
- `HierarchyService`——加载树的 DTO
- `ISparkEngineSession`——通向原生引擎的桥

视图模型**从不**引用 `MainWindow`、`ListBox` 或 Vulkan。它只暴露视图能绑的字符串和集合。

这是 MVVM **加上**依赖倒置（第 1 部分）：视图模型依赖端口，组合根把具体类型接上。

## 测试策略

有了依赖注入，测试可以用替身把视图模型造出来：

```csharp
var vm = new MainWindowViewModel(fakeMediator, fakeHierarchy, fakeSession);
vm.SelectedEntityId = "entity-1";
// assert fakeSession.SelectedId == "entity-1"
```

没有 MVVM 的话，测试就得靠界面自动化去驱动控件。

## MVVM 与 CQRS 的预告

编辑器动作变多以后（保存场景、导入资源），视图模型的方法会变薄：

```csharp
await _mediator.SendAsync(new SaveSceneCommand(_currentSceneId), ct);
```

视图模型继续只管表现；用例逻辑放在处理器里。完整流程见第 8 章。

## 混合写法 — 如实说

Spark Studio 并不是百分之百纯粹的 MVVM：

| 纯粹的 MVVM | Spark Studio 目前 |
|-----------|-------------------|
| 所有动作都走 `ICommand` | 代码隐藏里还有一些 `Click` 处理 |
| 视图里零逻辑 | `MainWindow.axaml.cs` 里只剩极少的接线 |
| 视图模型的 setter 里不做异步 | `SelectedEntityId` 会触发异步选中 |

**要记住的是：** 生产应用是一点点迁过去的。MVVM 是一个方向，不是纯度考试。

## 对照：SastrugiUI 演示与 Spark Studio

| 方面 | SastrugiUI.Demo | Spark Studio |
|--------|------------|--------------|
| 视图模型怎么创建 | 代码隐藏里 `new` | 依赖注入的单例 |
| 服务 | 没有（演示自包含） | 中介者、引擎会话、层级 |
| 范围 | 控件展廊 | 完整的应用外壳 |
| 可测试性 | 演示级别 | 视图模型的单元测试做得成 |

## 下一章

[整洁架构基础 →](05-clean-architecture-chi.md)
