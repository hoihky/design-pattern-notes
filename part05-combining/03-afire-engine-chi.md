---
title: Afire 游戏引擎分层
order: 3
---

# Afire：游戏引擎分层

Afire 是一套 C++ 游戏引擎，带编辑器、物理、UI、音频和脚本。它的架构把模式叠在各个子系统上，因为游戏引擎面对的作用力是同时到来的：要能更换渲染和 UI 后端，要能序列化异构组件，要能驱动 AI 而不让 `switch` 爆炸，还要让游戏代码在庞大的运行时面前保持薄。

这一章跟着开发者的一段旅程：启动一个演示，更换 UI 后端，保存场景，看着 AI 巡逻。旅程穿过 Afire 的各层模式。

## 端到端的用户旅程

```mermaid
sequenceDiagram
    participant Dev as 游戏开发者
    participant Demo as Platformer2DDemo
    participant Ctx as IEngineContext
    participant UI as UiSystem
    participant Backend as IUiBackend
    participant Factory as IUiControlsFactory
    participant Scene as SceneSerializer
    participant Registry as ComponentSnapshotRegistry
    participant FSM as FsmStateMachine

    Dev->>Demo: 启动游戏 / 打开编辑器
    Demo->>Ctx: GetInput()、TryGetScene()
    Note over Ctx: 外观藏起 Engine 这块巨石
    Dev->>UI: SetActiveBackend(AfireNative 或 DearImGui)
    UI->>Backend: GetActiveBackendPtr()
    Backend->>Factory: GetControlsFactory()
    Dev->>Demo: 编辑器面板 CreateButton(…)
    Factory-->>Demo: IUiButton（随后端而异）
    Dev->>Scene: Capture(world) 得到 SceneDocument
    Scene->>Registry: 每个组件 Find(ComponentKind)
    Registry-->>Scene: IComponentSnapshotHandler（策略）
    Note over FSM: AI 实体 Tick，再 SendEvent，然后状态转移
```

**开发者实际经历的是：**

1. **启动。** 游戏代码拿到的是 `IEngineContext&`，不是裸的 `Engine` 指针。输入、场景、音频和帧缓冲尺寸，都从几个小的接口方法进来。

2. **编辑器 UI。** 开发者或演示代码调用 `UiSystem::Get().SetActiveBackend(UiBackendKind::DearImGui)`，再用 `GetContext(frame).GetControlsFactory().CreateButton(…)` 搭面板。控件的外观和行为跟着当前后端走，面板代码里没有 `#ifdef IMGUI`。

3. **保存场景。** 编辑器调用 `SceneSerializer::Capture(world, ctx, includeFilter)`，得到 `SceneDocument`（备忘录）。每种组件类型由已注册的处理器序列化。写文件走 `WriteToFile`。

4. **AI 节拍。** 敌方实体运行 `FsmStateMachine::Tick(timing, blackboard)`。“发现玩家”这类事件触发转移；当前状态的 `OnEnter` / `OnExit` 通过 `IFsmState` 多态执行。

每一段旅程用的模式不同，但主题相同：**边界上是稳定抽象，里面是可插拔的实现**。

## 分层总览：模式怎样相互作用

```mermaid
flowchart TB
    DEMO[游戏 / 演示代码] --> CTX[IEngineContext：外观]
    CTX --> SCENE[Scene / ECS]
    CTX --> UI[UiSystem：外观]
    CTX --> PHYS[PhysicsSubsystem：外观]
    UI --> BRIDGE[IUiBackend：桥接]
    BRIDGE --> AF[IUiControlsFactory：抽象工厂]
    AF --> BTN[IUiButton / ISlider / …]
    SCENE --> MEMENTO[SceneSerializer]
    MEMENTO --> DOC[SceneDocument：备忘录]
    MEMENTO --> REG[ComponentSnapshotRegistry]
    REG --> STRAT[IComponentSnapshotHandler：按种类的策略]
    AI[AI 代理] --> FSM[FsmStateMachine：状态]
    FSM --> ISTATE[IFsmState 的各个实现]
    PHYS --> SHAPE[IShape2D：里氏替换的多态]
```

纵向的分层很要紧：**面向游戏的外观**（`IEngineContext`、`UiSystem`）坐在**变化机制**上面（桥接、抽象工厂、策略注册表、状态机）。游戏代码应当依赖上面那一行；只有引擎内部才碰下面那一行。

## 外观：IEngineContext 与子系统外观

### 作用力

`Engine` 类协调窗口、Vulkan 呈现、ECS、音频、输入，以及可选的 ImGui。游戏代码一旦包含 `Engine.hpp` 并调用内部方法，就会和一切耦在一起，引擎一重构就坏。

### 为什么用外观

`IEngineContext` 露出一块最小的稳定表面：

```cpp
class IEngineContext {
public:
    [[nodiscard]] virtual Window& GetWindow() = 0;
    [[nodiscard]] virtual IInput& GetInput() = 0;
    [[nodiscard]] virtual Scene* TryGetScene() noexcept = 0;
    [[nodiscard]] virtual SoundEngine* TryGetSoundEngine() noexcept = 0;
    virtual void GetFramebufferSize(int& outWidth, int& outHeight) const = 0;
    // …
};
```

**类一级的细节：** 方法返回的是**小的接口类型**（`IInput&`、`Scene*`），不是具体类。这是把接口隔离用在外观内部。`TryGetScene()` 返回可空指针，因为不是每个宿主都绑定 ECS 场景（外壳演示和完整游戏不一样）。`TryGetSoundEngine()` 同样是可选的。

`UiSystem`、`PhysicsSubsystem` 和 `SoundEngine` 是**嵌套的外观**，各自藏起子系统内部的那张图。`UiSystem::Get()` 是保留式 UI 的全局入口；除非是在配置后端，游戏从不直接碰 `AfireUiBackend` 或 `DearImguiUiBackend`。

### 与桥接的交互

游戏代码调用 `UiSystem` 的方法（`ProcessInput`、`Paint`、`GetContext`）。`UiSystem` 再委托给当前的 `IUiBackend*`。游戏不知道面板是 Afire 原生画的还是 ImGui 画的。外观包住了桥接。

### 如果去掉外观

每个演示都会包含引擎内部。重构 `Engine` 会打断所有游戏。单元测试输入处理就得把整台引擎构造起来。外观是引擎团队和游戏团队之间的**契约**。

## 桥接 + 抽象工厂：UI 技术栈

### 作用力

Afire 带两套 UI 后端：**Afire 原生**（保留模式，游戏风格的控件）和 **Dear ImGui**（立即模式，适合编辑器）。编辑器面板必须能创建按钮、滑块、树视图和停靠工作区。控件类型在各后端之间是平行的（每个后端都有*某种*按钮），但实现完全不同。

有两根彼此独立的变化轴：

1. **渲染与输入后端**（Afire 与 ImGui）
2. **控件产品族**（按钮、滑块、树视图……）

### 为什么用桥接

`IUiBackend` 把“UI 工具包”这个抽象和实现分开：

```cpp
class AfireUiBackend final : public IUiBackend {
    [[nodiscard]] UiBackendKind GetKind() const noexcept override;
    [[nodiscard]] IUiControlsFactory& GetControlsFactory() noexcept override;
    void ProcessInput(…);
    void Paint(…);
};
```

`UiSystem::SetActiveBackend(UiBackendKind kind)` 换掉当前后端指针。`ProcessInput` 和 `Paint` 转发到 `activeBackend`。这是典型的桥接结构：抽象（`UiSystem` / `IUiBackend`）在一根轴上，实现（`AfireUiBackend`、`DearImguiUiBackend`）在另一根轴上。

### 为什么用抽象工厂

`IUiControlsFactory` 为某一个后端创建**一整族**相关控件：

```cpp
class IUiControlsFactory {
    virtual UniquePtr<IUiButton> CreateButton(const ButtonDesc& desc) = 0;
    virtual UniquePtr<ISlider> CreateSlider(const SliderDesc& desc) = 0;
    virtual UniquePtr<ITreeView> CreateTreeView(const TreeViewDesc& desc) = 0;
    // …
};
```

`AfireUiControlsFactory` 返回 Afire 原生控件；`DearImguiControlsFactory` 返回 ImGui 支撑的控件。编辑器代码调用 `GetControlsFactory().CreateButton(desc)`，它不会把 Afire 按钮和 ImGui 布局代码混在一起。

**类一级的细节：** `ControlDesc` 结构体（例如 `ButtonDesc`）以与后端无关的方式携带布局和标签数据。每个工厂把描述符解释成后端自己的控件。`HierarchyPanel` 和 `InspectorPanel` 依赖 `IUiButton*`，不依赖 `AfireButton` 或 `ImGui::Button`。

### 桥接与工厂之间的交互

```
UiSystem.SetActiveBackend(DearImGui)
    → activeBackend = dearImguiBackend
    → GetContext(frame).GetControlsFactory()
        → dearImguiBackend.GetControlsFactory()
            → DearImguiControlsFactory.CreateTreeView(…)
```

桥接选定**当前哪一族工厂**在工作。抽象工厂保证**一个面板里的全部控件**来自同一族。只用桥接、不用工厂，面板代码还是得自己挑具体控件类型。只用工厂、不用桥接，面板代码就得在每次调用时自己挑工厂。

### 如果去掉桥接

`#ifdef AFIRE_UI_NATIVE` / `#elif IMGUI` 会散落在各个编辑器面板里。再加第三个后端（例如控制台 UI），就得改每一个面板文件。

### 如果去掉抽象工厂

面板代码会直接调用 `AfireUiBackend::CreateButton` 或 `ImguiControls::Button`，后端就漏出来了。一个面板里混用两套后端会变得可能，而且容易出 bug。

## 备忘录 + 策略：场景的保存与加载

### 作用力

ECS 场景里有几十种组件（`Transform`、`Mesh`、`RigidBody`、`Animator`……）。保存格式必须抓住所有在场的组件，加载时再还原它们。新增一种组件类型，不应当要求重写 `SceneSerializer`。

### 为什么用备忘录

`SceneDocument` 就是备忘录：一份可以序列化的快照，和活着的 `GameWorld` 状态脱开：

```
SceneSerializer::Capture(world, ctx, includeEntity)
    → SceneDocument（实体、组件记录、层次）
SceneSerializer::WriteToFile(document, path)
```

`SceneDeserializer::Apply(document, world, ctx)` 把快照还原进一个活的世界。活场景和已保存的文档是两套独立表示。你可以先捕获，再改文件，以后再应用。

### 为什么用策略（经由注册表）

每种组件都有一个 `IComponentSnapshotHandler`：

```cpp
class IComponentSnapshotHandler {
    [[nodiscard]] virtual ComponentKind GetKind() const noexcept = 0;
    [[nodiscard]] virtual bool TryCapture(const GameObject& owner, …, ComponentRecord& out) const = 0;
    [[nodiscard]] virtual bool TryRestore(GameObject& owner, const ComponentRecord& record, …) const = 0;
};
```

处理器是**无状态的策略对象**，一种组件一个策略。`TransformSnapshotHandler` 知道怎么读写变换数据；`MeshSnapshotHandler` 通过 `SceneCaptureContext` 的回调解析资源路径。

`ComponentSnapshotRegistry` 持有处理器，并提供查找：

```cpp
void Register(UniquePtr<IComponentSnapshotHandler> handler);
[[nodiscard]] const IComponentSnapshotHandler* Find(ComponentKind kind) const noexcept;
[[nodiscard]] static ComponentSnapshotRegistry& Default();
```

**类一级的细节：** `SceneSerializer` 遍历实体，按 `ComponentKind` 向注册表要处理器，再调用 `TryCapture`。不认识的种类被跳过；新种类只要注册一个处理器，不必改序列化器的代码。这是**经由注册表的开闭原则**。

`SceneCaptureContext` 和 `SceneApplyContext` 携带可选的钩子（网格资源路径解析、经 `GameWorldAssetLoader` 的延迟加载），这样处理器可以保持无状态，同时仍然访问引擎服务。

### 交互

备忘录定义**存的是什么**（`SceneDocument`）。策略定义**每种组件类型怎样**在活的 ECS 和记录之间转换。注册表在运行时把两者接上。没有备忘录，处理器会直接写磁盘格式，并和活对象的修改搅在一起。没有策略，`SceneSerializer` 里就会有一个巨大的 `switch(ComponentKind)`。

### 如果去掉备忘录

保存和加载会在捕获过程中直接修改或读取活对象。没有撤销，不能在应用之前检查已保存的文件，也不能把快照拿去做网络复制。

### 如果去掉策略注册表

每加一种组件都要改 `SceneSerializer.cpp`。合并冲突和回归风险会随着组件数量一起涨。

## 状态：AI 与动画

### 作用力

AI 行为（巡逻，然后追击，然后攻击）和动画状态，会在 `OnTick` 里长出 `if (state == Patrol) … else if (state == Chase)` 这样的块。转移越来越多；计时逻辑和进入、退出逻辑缠在一起。

### 为什么用状态

`FsmStateMachine` 持有多态状态，以及一张数据驱动的转移表：

```cpp
struct FsmTransition {
    std::uint32_t fromState = 0;
    std::uint32_t eventId = 0;
    std::uint32_t toState = 0;
};

class FsmStateMachine {
    void AddState(UniquePtr<IFsmState> state);
    void AddTransition(const FsmTransition& rule);
    bool SendEvent(std::uint32_t eventId, AiBlackboard& board);
    void Tick(const FrameTiming& timing, AiBlackboard& board);
};
```

**类一级的细节：** 状态实现 `IFsmState`，带有 `OnEnter`、`OnExit`、`OnTick`。机器在转移时调用 `EnterState_`。进入和退出逻辑住在状态对象里，不住在机器里。`AiBlackboard` 共享数据（玩家最后已知位置、路径路点），状态之间不必互相持有直接引用。

转移是 `(fromState, eventId) → toState` 这样的三元组。设计师可以数据驱动 AI 图，不必重新编译。动画状态机用同一套机器做待机、行走、跳跃的循环。

### 与外观的交互

游戏 AI 代码把 `FsmStateMachine` 当作成员持有；它在碰撞回调里调用 `SendEvent`，在 `GameObject::Update` 里调用 `Tick`。它不和 UI 桥接或场景序列化交互。状态是一种独立的行为型模式，专门处理**有模式的行为**。

### 如果去掉状态

一个 `EnemyAI::Update()` 方法会堆起各种模式、转移守卫和动画标志，既没法测，也很脆。加一个“逃跑”模式就得去改中央那支 switch。

## 策略：物理与碰撞体

### 作用力

二维物理支持多种形状（圆、盒、多边形），烘焙算法和窄相算法各不相同。碰撞配对测试同时取决于两个形状。

### 为什么用策略 + 工厂方法

- `ShapeFactory2D`：工厂方法，从描述符创建 `IShape2D` 产品。
- `IColliderBakeStrategy2D`：烘焙管线里按碰撞体类型的策略（网格变成碰撞几何）。
- `NarrowPhase2D`：在 `(shapeA, shapeB)` 配对上的分发表，调用专门的重叠测试。

**类一级的细节：** 碰撞代码多态地使用 `IShape2D&`，这是**里氏替换**。每种形状都遵守重叠、射线检测和接触生成的契约，所以宽相代码可以统一对待各种形状。

### 交互

物理策略比 AI 的状态**更靠近底层**。它们作用在数据形状上，不作用在实体的行为模式上。两者都是策略，但粒度不同。形状策略不像组件快照那样用注册表，因为形状的数量少，而且是固定的。

## 观察者：ECS 信号

同一个 `GameObject` 上的组件通过 `EmitSignal` / `OnSignal` 通信，不必互相直接引用。这是实体局部的观察者。生命值组件发出 `Damaged`；UI 和声音组件订阅。这样 `HealthComponent` 就不会和 `HealthHud`、`SoundEngine` 耦在一起。

**与外观的交互：** 演示里的 HUD 外观（`HealthHud`）订阅信号，再调用 `IEngineContext` 做呈现。观察者把组件彼此解开；外观把 HUD 和引擎内部解开。

## 单例：协调者

`UiSystem::Get()` 和 `RenderLayerRegistry::Instance()` 提供进程范围的协调者。在 C++ 游戏循环里，依赖注入容器不如 C# 那么惯用。单例（小心使用）给那些必须恰好存在一份的注册表一个全局入口。

**要注意：** 这里的单例是**协调者的访问方式**，不是“把全部游戏状态存成全局”。游戏状态住在 ECS 里；单例拥有的是基础设施注册表。

## 跨语言适配器：ManagedGameBridge

`ManagedGameBridge` 把 C# 脚本回调适配到原生 `Game` 的生命周期上，这样脚本层就不会污染引擎核心。这是跨语言边界的**适配器**：C# 期望的是托管委托；引擎期望的是 C 函数指针或原生虚表。

## 演示外观：Platformer2DDemo

教程演示把战斗、HUD 和生成包在小型外观后面（`PlayerCombat`、`HealthHud`），头文件里把它们记成模式示例。这些是游戏逻辑粒度上的**教学用外观**，和引擎级的 `IEngineContext` 不是一回事。

## 影响分析

| 去掉的模式 | 效果 |
|---------|--------|
| **IEngineContext 外观** | 游戏耦到巨石般的 `Engine` 上；重构会打断所有演示 |
| **桥接（IUiBackend）** | 每个编辑器面板里都是后端 `#ifdef`；不能在运行时更换 UI |
| **抽象工厂** | 后端控件混用；面板知道具体的控件类 |
| **备忘录（SceneDocument）** | 没有可检查的保存格式；捕获和活对象的修改绑在一起 |
| **策略注册表** | 序列化器变成巨石；每改一种组件类型都有回归风险 |
| **状态（有限状态机）** | AI 和动画的 `switch` 在单个 Update 方法里爆炸 |
| **IShape2D 上的里氏替换** | 碰撞代码按类型检查形状；新形状会打断调用方 |

把**桥接和抽象工厂一起去掉**，整段 UI 可扩展性的故事就塌了。这是 Afire 这套代码里最强的一组模式组合。

## 给引擎作者的教训

| 问题 | 模式堆叠 | 锚点类 |
|---------|---------------|--------------|
| 更换 UI 后端 | 桥接 + 抽象工厂 | `UiSystem`、`IUiBackend`、`IUiControlsFactory` |
| 保存任意组件集合 | 备忘录 + 策略注册表 | `SceneSerializer`、`ComponentSnapshotRegistry` |
| AI 行为持续增长 | 状态 | `FsmStateMachine`、`IFsmState` |
| 让游戏代码保持薄 | 外观 | `IEngineContext` |
| 形状算法的变化 | 策略 + 里氏替换 | `IShape2D`、`ShapeFactory2D` |

## 下一章

[ImgKit 全栈 CQRS →](04-imgkit-stack-chi.md)
