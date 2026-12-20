---
title: 桥接
order: 3
---

# 桥接（Bridge）

**意图：** 把抽象和它的实现拆开，使两边都能各自变化，不必绑在同一条时间线上。

## 结构问题：抽象被锁在实现上

高层模块一旦直接包含具体的低层类型，每一次改动都会向上荡开：

- 用保留模式的控件树换掉 Dear ImGui → 每个编辑器面板都要重写。
- 改变 Vulkan 的录制策略 → 既要动 ImGui 集成，也要动主渲染器。
- 不带 GPU 去测 UI 逻辑 → 不做很重的模拟就做不到。

**桥接**把设计拆成两套层次：

1. **抽象**——客户端对着写程序的那一面（UI 系统、文档编辑器 API）。
2. **实现者**——这套 API 如何落地（原生控件，或立即模式的 ImGui）。

抽象持有实现者的引用，把与平台相关的工作**委托**出去。两边可以按各自的节奏演进。

```mermaid
flowchart TB
    subgraph abstraction [抽象层次]
        CLIENT[UiSystem / 编辑器面板]
        ABSTR[IUiBackend 接口]
    end
    subgraph implementor [实现者层次]
        IMPL1[AfireUiBackend]
        IMPL2[DearImguiUiBackend]
    end
    CLIENT --> ABSTR
    ABSTR --> IMPL1
    ABSTR --> IMPL2
```

## 适配器（Adapter）与桥接

| | 适配器（Adapter） | 桥接 |
|---|---------|--------|
| **目的** | 事后补上不兼容 | 事先就把两边分开 |
| **典型触发** | “这个库和我们的接口不合” | “我们知道会交付多套后端” |
| **结构** | 一个适配器包住一个被适配者 | 抽象层次 + 实现者层次 |
| **本章例子** | `MarkdigMarkdownRenderer` | `IUiBackend` + `AfireUiBackend` / `DearImguiUiBackend` |

Afire 里的 `ManagedGameBridge` 是**适配器**（托管回调 → 原生 `Game`），尽管名字里有 “bridge” 这个词。

## UML 角色 → Afire 的 UI

| GoF 角色 | Afire 类型 | 职责 |
|----------|------------|----------------|
| **抽象（Abstraction）** | `UiSystem`，以及使用 `IUiControlsFactory` 的编辑器代码 | 帧循环、面板布局、输入路由策略 |
| **实现者（Implementor）** | `IUiBackend` | 与后端相关的输入、绘制、工厂访问 |
| **具体实现者 A** | `AfireUiBackend` | 保留模式的原生控件树 + `AfireUiControlsFactory` |
| **具体实现者 B** | `DearImguiUiBackend` | 立即模式的 ImGui + `DearImguiControlsFactory` |
| **细化抽象（RefinedAbstraction）** | （可选）专门化的编辑器 | 可以扩展 UI 行为，而不必新增后端 |

---

## 例子 1：Afire — IUiBackend（很充分）

### 为什么桥接合适

Afire 带了两套 UI 栈：

- **Afire 原生**——保留模式的控件树，`AfireUiControlsFactory`，`UiInputRouter`。
- **Dear ImGui**——立即模式面板，`DearImguiControlsFactory`，绑在 `IImGuiLayer` 上。

编辑器示例和工具应当对着**同一套**面板 API 编译，无论当前激活的是哪一栈。这是有意设计的双重层次——桥接，而不是一次性的包装。

### 类的角色

| 类 | 模式角色 | 它包含什么 | 为什么 |
|-------|--------------|------------------|-----|
| **`IUiBackend`** | 实现者接口 | 纯虚函数：`GetKind`、`GetControlsFactory`、`ProcessInput`、`Paint`、捕获标志 | UI 策略和后端机制之间的稳定接缝。头文件注释写的是 “Strategy”——两种模式都靠委托；**平行的层次**让桥接成为更清楚的标签。 |
| **`AfireUiBackend`** | 具体实现者 | `AfireUiControlsFactory controlsFactory`、`UiInputRouter inputRouter` | 原生保留式 UI：输入经 `UiInputRouter` 路由，绘制走 Afire 的控件树。 |
| **`DearImguiUiBackend`** | 具体实现者 | `DearImguiControlsFactory`、`ImguiUiRenderer`、指向 `IImGuiLayer*` 的指针 | 立即模式路径：`ProcessInput` 喂给 ImGui；`Paint` 把绘制列表录进场景参数。 |
| **`UiSystem`** | 抽象 / 上下文 | 当前的 `IUiBackend*`（经 `SetActiveBackend`） | 客户端代码询问 `GetActiveBackend().GetControlsFactory()`——不必在每个面板里写 `#ifdef IMGUI`。 |
| **`IUiControlsFactory`** | 相关的抽象工厂（Abstract Factory） | 各后端的按钮、标签、面板构造器 | 每个实现者返回**配套的控件族**——桥接和工厂一起工作。 |

### IUiBackend 的表面

```cpp
class IUiBackend {
public:
    virtual UiBackendKind GetKind() const noexcept = 0;
    virtual IUiControlsFactory& GetControlsFactory() noexcept = 0;
    virtual void ProcessInput(GameWorld& world, IInput& input, ...) = 0;
    virtual void Paint(const GameWorld& world, SceneRenderParams& params, ...) = 0;
    virtual bool WantsCaptureMouse() const noexcept = 0;
    virtual bool WantsCaptureKeyboard() const noexcept = 0;
};
```

`AfireUiBackend` 返回 `UiBackendKind::AfireNative`；`DearImguiUiBackend` 返回 `UiBackendKind::DearImGui`。查询种类可以让诊断界面和设置界面显示当前是哪一栈，而不必 `dynamic_cast`。

### 逐步：桥接下的一帧

1. 引擎调用 `UiSystem::Get().GetActiveBackend()`——得到 `AfireUiBackend` 或 `DearImguiUiBackend`。
2. **输入阶段：** 引擎把 `GameWorld`、`IInput`、帧缓冲尺寸传给 `ProcessInput`。
   - 原生后端：`UiInputRouter` 对保留控件做命中测试。
   - ImGui 后端：把输入翻译进 ImGui 的 IO，更新焦点和悬停。
3. 游戏模拟运行。
4. **绘制阶段：** 执行 `Paint(world, sceneRenderParams, ...)`。
   - 原生后端：遍历控件树，生成绘制命令。
   - ImGui 后端：构建 ImGui 绘制列表；渲染器稍后消费它们。
5. 通过 `GetControlsFactory()` 创建按钮的面板代码，从不按后端分支——工厂来自当前的实现者。

运行时切换后端（`SetActiveBackend(UiBackendKind::DearImGui)`）会换掉实现，**不必重新编译**面板源码，只要它们使用共享的工厂接口。

---

## 例子 2：Afire — 渲染 / ImGui 集成

GPU 边界上还有第二处桥接：`IImGuiVulkanBackend`（以及 `ImGuiVulkanLayer`）让 Vulkan 渲染器的核心头文件不出现 ImGui 类型，同时仍能在每一帧录制 ImGui 的绘制数据。

| 角色 | 类型 |
|------|------|
| 抽象 | 主渲染器 / 帧呈现器 |
| 实现者 | `IImGuiVulkanBackend` |
| 具体实现者 | 面向 Vulkan 的 ImGui 层实现 |

**桥接带来的好处：** 渲染引擎和 ImGui 的版本与集成可以按不同节奏交付。升级 ImGui 不应要求重写场景图的渲染。

---

## 例子 3：SastrugiUI — ListVirtualGridDataSource（轻量桥接）

`ListVirtualGridDataSource` 把 `IList` 适配到 `IVirtualGridDataSource`。它比 Afire 那套完整的双重层次更简单——一个适配器类，没有很深的实现者树——但**拆开两边的意图**与桥接一致：

- **抽象一侧：** 虚拟网格期望行数、随机按行访问，以及结构变化事件。
- **实现者一侧：** 任意的内存列表，包括 `ObservableCollection`。

网格控件依赖 `IVirtualGridDataSource`；视图模型继续使用 `IList`。只有这个桥接类同时认识两套协议。

---

## 桥接与策略——标签撞在一起时

Afire 的 `IUiBackend` 头文件写着 “Strategy”。两种模式都使用**对象组合和委托**：

| | 桥接 | 策略（Strategy） |
|---|--------|----------|
| **侧重** | 两套一起演进的层次 | 一个算法槽，运行时换掉 |
| **典型形状** | 抽象 + 实现者接口 | 上下文 + 策略接口 |
| **要问的问题** | “两边是不是都有*族*？” | “是不是只是一个可替换的算法？” |

对 UI 来说：抽象 = “编辑器 UI API + 帧集成”；实现者 = “原生栈还是 ImGui 栈”——这是**桥接**。对 Markdown 渲染（`IMarkdownRenderer`）来说：一个可替换的渲染器，没有平行层次——这是**策略**。

---

## SceneSerializer——外观（Facade），不是桥接

`SceneSerializer` 把 ECS 世界捕捉成 `SceneDocument` 文本；`SceneDeserializer` 再还原它们。它**编排**注册表查找、实体遍历和文件 I/O——是序列化子系统之上的**外观（Facade）**（见外观一章）。它并没有把抽象层次和实现者层次分开；不要把它归成桥接。

---

## 设计核对清单

在这些情况下使用桥接：

- 你能说出**两个独立的变化维度**（UI API 与渲染后端；文档模型与存储格式）。
- 多个具体实现者是**计划中的**，不是偶然冒出来的。
- 客户端应当长期对着抽象编译。

当一个策略接口（`IMarkdownRenderer`）已经够用时，不要硬套桥接——多出来的层次只增加噪音，换不来灵活性。

## 下一章

[组合（Composite） →](04-composite-chi.md)
