---
title: 状态
order: 8
---

# 状态

**意图：** 内部状态一变，对象的行为就跟着变。从外面看，它像是换了一个类。

## 行为问题：用状态驱动行为，避开 switch 地狱

很多对象的行为取决于当前**模式**：AI 智能体在巡逻、追击、攻击之间切换；UI 控件在禁用、编辑中、提交中之间切换；动画有限状态机在待机、奔跑、跳跃之间切换。反模式是一个类里放一个枚举，再加一个 switch：

```cpp
switch (_state) {
    case Patrol:  /* 50 lines */ break;
    case Chase:   /* 50 lines */ break;
    case Attack:  /* 50 lines */ break;
}
```

每增加一种状态都要改同一个类。进入/退出的副作用（进入攻击时播放音效）散落在各个分支里。转移规则重复出现。测试时得把整个上帝对象都模拟出来。

**状态（State）** 让每种模式拥有自己的类，这些类实现同一接口。**上下文**（`FsmStateMachine`）持有指向当前状态的指针或下标，把 tick 和事件委托出去。转移时换掉当前活动的状态对象，并调用 `OnExit` / `OnEnter`。行为上的多态取代条件分支。

---

## 四人组参与者 → Afire 的 FsmStateMachine

| GoF 角色 | Afire 类 | 持有的状态 |
|----------|----------|------------|
| **上下文（Context）** | `FsmStateMachine` | 当前状态 id、`initial`、`booted`，以及状态数组和转移数组 |
| **状态** | `IFsmState` | 通常没有（只负责行为）；可以读取 `AiBlackboard` |
| **具体状态（ConcreteState）** | `PatrolState`、`ChaseState` 等（玩法子类） | 黑板键、计时器 |
| **客户（Client）** | AI 系统、`SpriteAnimationFsmComponent` | — |

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Running: Start 事件
    Running --> Paused: Pause 事件
    Paused --> Running: Resume 事件
    Running --> Idle: Stop 事件
```

多态的状态对象取代枚举 switch；转移**表**取代事件路由里嵌套的 if 链。

---

## 示例 1：Afire — FiniteStateMachine

### IFsmState（状态接口）

```cpp
class IFsmState {
public:
    virtual ~IFsmState() = default;
    virtual void OnEnter(AiBlackboard& board) { }
    virtual void OnExit(AiBlackboard& board) { }
    virtual void OnTick(const FrameTiming& timing, AiBlackboard& board) = 0;
};
```

**带一点模板方法（Template Method）的味道：** 状态机按固定顺序调用生命周期钩子；具体状态填上 `OnTick`（以及可选的进入/退出）。

**AiBlackboard** 是共享内存：各个状态读写追击目标、最后看见的位置、计时器——数据放在状态对象外面，跨转移仍然共享。

### FsmStateMachine（上下文）

头文件承担的职责：

```cpp
class FsmStateMachine {
    void AddState(UniquePtr<IFsmState> state);
    void AddTransition(const FsmTransition& rule);
    void SetInitialState(std::uint32_t stateId);
    bool SendEvent(std::uint32_t eventId, AiBlackboard& board);
    void Tick(const FrameTiming& timing, AiBlackboard& board);
    std::uint32_t GetCurrentState() const;
};
```

**持有的状态：**

- `Array<UniquePtr<IFsmState>> states` — 下标即状态 id
- `Array<FsmTransition> transitions` — `(fromState, eventId) → toState`
- `current`、`initial`、`booted`

**FsmTransition** 是纯数据——行为由数据驱动：

```cpp
struct FsmTransition {
    std::uint32_t fromState = 0;
    std::uint32_t eventId = 0;
    std::uint32_t toState = 0;
};
```

### 转移的实现

```cpp
bool FsmStateMachine::SendEvent(const std::uint32_t eventId, AiBlackboard& board) {
    for (const FsmTransition& t : transitions) {
        if (t.fromState == current && t.eventId == eventId) {
            EnterState_(t.toState, board);
            return true;
        }
    }
    return false;
}

void FsmStateMachine::EnterState_(const std::uint32_t next, AiBlackboard& board) {
    if (IFsmState* prev = StateAt_(current))
        prev->OnExit(board);
    current = next;
    if (IFsmState* s = StateAt_(current))
        s->OnEnter(board);
}
```

**谁调用谁：**

- 玩法代码在受到伤害、获得视线、计时器到期时调用 `SendEvent`。
- AI 系统每帧调用 `Tick`。
- 状态机调用当前状态的 `OnTick`；不会去调用未激活的状态。

第一次 `Tick` 且 `!booted` 时，对初始状态调用 `OnEnter`，并不经过一次转移——用这种方式把进入逻辑启动起来。

### 时序：事件引发转移

```mermaid
sequenceDiagram
    participant AI as AI 系统
    participant FSM as FsmStateMachine
    participant S0 as PatrolState
    participant S1 as ChaseState
    participant BB as AiBlackboard

    AI->>FSM: Tick(timing, board)
    FSM->>S0: OnTick(timing, board)
    Note over S0: 发现玩家进入范围
    AI->>FSM: SendEvent(SpotPlayer, board)
    FSM->>S0: OnExit(board)
    FSM->>FSM: current = Chase
    FSM->>S1: OnEnter(board)
    AI->>FSM: Tick(timing, board)
    FSM->>S1: OnTick(timing, board)
```

### Afire 中的用法

- **AI 智能体** — 巡逻 → 追击 → 攻击 → 逃离
- **SpriteAnimationFsmComponent** — 由玩法事件驱动的动画状态
- 编程指南 `4-ai/03-fsm.md` 里有记载

每种新行为 = 一个新的 `IFsmState` 子类，加上若干转移行——状态机这个类本身符合**开闭原则**。

---

## 状态与策略

| 状态 | 策略（Strategy） |
|------|------------------|
| 对象随时间**更换**当前行为 | 客户端在某一时刻**选定**算法 |
| 转移是领域规则（事件） | 常常在构造或配置时就固定 |
| `SendEvent` 改写当前状态 | `GetStrategy(name)` 返回一份策略 |
| `FsmStateMachine` | `IImageFilterStrategy`、`IMarkdownRenderer` |

两者都用多态，所以容易混。可以问：**对象会不会因为事件在模式之间移动？** 会，就是状态。**调用方是不是为这一次操作挑选算法？** 是，就是策略。

`SpriteAnimationFsmComponent` 是状态；`ApplyFilterHandler` 在模糊和锐化之间挑选，是策略。

---

## 名叫 “State” 却不是四人组状态模式的枚举

Afire 的资源加载枚举、UI 的指针捕获状态——它们是**标志或阶段**，背后没有多态的状态对象。一个方法里两个分支，并不需要状态模式。下面这些情况才适合用状态：

- 多种行为，并且带进入/退出/tick 的生命周期
- 转移表或规则在变长
- 测试需要彼此隔离的状态类

---

## 测试有限状态机

不渲染也能做单元测试：

1. 用 2–3 个假状态搭一台状态机，记录 `OnEnter` / `OnExit` / `OnTick` 的调用。
2. `SetInitialState(0)`；`Tick` → 期望初始的 `OnEnter` 只发生一次。
3. `SendEvent(valid)` → 期望退出状态 0、进入状态 1，并且 `GetCurrentState() == 1`。
4. `SendEvent(invalid)` → 返回 false；状态保持不变。
5. 确认 tick 只打到当前激活的状态。

表驱动测试可以从数据文件加载转移——和生产环境用的是同一套结构。

---

## 取舍

| 收益 | 代价 |
|------|------|
| 去掉巨大的 switch | 许多小类 |
| 进入/退出写得很明确 | 事件一多，转移表可能重复 |
| 各个状态可以单独测试 | 调试时多一层间接 |
| 转移由数据驱动 | 非法的表要到运行时才失败 |

**替代方案：**

- **枚举 + switch** — 两种稳定模式时够用。
- **行为树 / GOAP** — AI 更丰富，工具更重。
- **状态图（层次状态）** — 状态之间还共享子状态时，用嵌套的有限状态机。

Afire 的有限状态机故意做得很小——一张表加上多态状态——适合教学，也够动画和中等复杂度的 AI 用。

---

## 边界：IFsmState 与模板方法

`OnEnter` / `OnTick` / `OnExit` 这条骨架由状态机的调用顺序定下来；子类重写钩子。在由生命周期驱动的领域里，状态和模板方法经常一起出现。

---

## 下一章

[策略 →](09-strategy-chi.md)
