# MemSlack — Interaction Chain & Demand Taxonomy Framework

> **Session Date:** 2026-12-07  
> **Source Artifacts:** Handwritten notebook sketch ([`docs/assets/sketch-memslack-2026-12-07.jpg`](assets/sketch-memslack-2026-12-07.jpg)) + verbal walkthrough  
> **Vector Framework Figure:** [`docs/figures/memslack-framework.svg`](figures/memslack-framework.svg)

![MemSlack Conceptual Framework](figures/memslack-framework.svg)

---

## 1. 框架定位：为什么从交互链条切入？

在 `Mem` 的大背景下，我们已经明确了核心原则 **Minimize Context Debt while Preserving Productive Context Diversity**，以及 **Relation / Version** 两条上下文建模路径。

**MemSlack** 的拆解尝试将抽象的上下文问题落地到**具体的团队消息交互流程**中，从两个正交维度打开设计空间：

1. **交互链条与 AI 介入面（Where & in what role does AI sit?）**：把一次消息流转拆为 `Sender → Message Flow → Receiver → Sender` 闭环，显式区分 AI 的四种不同角色。
2. **需求判定矩阵（When & how should AI intervene?）**：先区分 **Fact（存在事实对错）** 与 **Non-Fact（无单一事实对错）**，再依据双方视角下的真假（T/F）与对齐状态（Aligned / Misaligned）拆解 Sender 与 Receiver 各自的真实需求。

---

## 2. 第一层拆解：消息交互链条与 AI 的四种角色

```mermaid
flowchart TB
    S[Sender] --> MF[Message Flow]
    MF --> R[Receiver]
    R -.->|Next Turn / Reply| S

    S --> IB[Input Box]
    IB --> DI1[(Data Infra: Read / Check)]
    IB --> AT1[Agent as a Tool: Pre-send Fast Check]
    IB --> IBI[Input Box Itself: Authoring Affordances]

    MF --> ATM[Agent as a Team Member<br/>Special Receiver]
    ATM -.->|Proactive Reminder / DM| R

    R --> DP[Data Processing] --> DI2[(Data Infra: Write / Update)]
    R --> AT2[Agent as a Tool: Message Ops / Quick Actions]
    R --> AH[Agent Harnessing: Runtime Context & Components]

    DI2 -.->|Shared Closed-Loop Backbone| DI1
```

### 2.1 Sender 侧（以 `Input Box` 为核心交互面）

Sender 发送消息前的主要交互对象是 `input box`，对应三个切入方向：

1. **`Data Infra`（读取与对照）**：将输入框中正在起草的内容与底层共享上下文基础设施对照（与 Receiver 端沉淀的 `data infra` 为同一闭环）。
2. **`Agent as a Tool`（发送前辅助工具）**：例如提供 *fast check*，在消息发出前快速校验内容是否存在事实偏差、过时假设或信息遗漏。
3. **`Input Box Itself`（输入框本身的交互设计）**：输入框原生的交互机制与界面形态，承接轻量化提示与上下文引用。

### 2.2 Message Flow（消息流转层）与特例角色

消息发送后进入 `Message Flow`，流向人类 `Receiver`。

- **特例：`Agent as a Team Member`** 本身也作为一类特殊的 `Receiver` 接入 `Message Flow`。
- 与被动触发的工具不同，`Agent as a Team Member` 具备主动性，可以在合适时机反向触达人类 `Receiver`（例如主动提醒、私信/DM 补充上下文）。

### 2.3 Receiver 侧（消息接收后的三层处理）

消息到达 `Receiver` 后，分化为三个处理方向：

1. **`Data Processing → Data Infra`（数据沉淀层）**：对进入的消息流进行持续解析、结构化与状态更新，写回底层 `data infra`，从而闭环反哺下一次 Sender 的发送检查与后续检索。
2. **`Agent as a Tool`（面向个人的工具层）**：对收到的消息作业进行处理，向 Receiver 提供面向个人的快捷操作与轻量辅助。
3. **`Agent Harnessing`（Agent 能力增强层）**：将消息与交互中浮现的信息沉淀为帮助 Agent 更好运行的组件或上下文支撑（harness），持续提升 Agent 对团队语境的适配能力。

### 2.4 小结：AI 在 MemSlack 中的四种角色区分

| AI 角色 | 所处环节 | 核心职责 | 面向的对象 |
| :--- | :--- | :--- | :--- |
| **`Data Infra`** | 贯穿 Receiver（写入）→ Sender（读取） | 持续维护团队共享的 Relation / Version 上下文底座 | 系统底层（同时支撑 Tool 与 Team Member） |
| **`Agent as a Tool`** | Sender 端 & Receiver 端 | 被动/轻量触发的快捷检查、消息处理与个人操作 | 单个用户（Sender 或 Receiver 各自视角） |
| **`Agent Harnessing`** | Receiver 端沉淀 | 将协作信息转化为提升 Agent 自身运行质量的组件/上下文 | Agent 运行时本身 |
| **`Agent as a Team Member`** | 作为特殊 Receiver 接入 Message Flow | 具备社交存在感与主动介入能力（如共同盲区提醒、私信同步） | 团队或特定成员 |

---

## 3. 第二层拆解：Fact vs. Non-Fact 需求判定框架

本层先按**是否存在客观事实性对错**将交互内容划分为两大类：

### 3.1 事实性场景（`Fact`）

> **重要约定：** 下表中的 `T`（True）与 `F`（False）均是从**对应角色自身视角下的信息/认知状态**出发，相对于真实事实而言是否正确。

#### A. Sender's Need（发送者需求）

| Sender 状态 | 含义 | 系统动作 / 需求 |
| :--- | :--- | :--- |
| **T** | Sender 发送的事实信息正确 | **`Continue`**（正常流转，无需打断） |
| **F** | Sender 发送的事实信息有误或已过时 | **`Correction` → `Reminder`**（纠正并提醒），并触发 **`Update Data Infra`** |

#### B. Receiver's Need（接收者需求：2 × 2 判定矩阵）

Receiver 侧首先判断**收到的消息与自身当前认知/Context 是否 `Aligned`**，再看 **Receiver 自身认知相对于事实是 `T` 还是 `F`**：

| 对齐状态 | Receiver 自身认知 | 实际客观情况 | 对应机制与介入方向 |
| :--- | :--- | :--- | :--- |
| **Aligned** | **T** | 双方一致，且双方都正确 | **`Continue`**（健康协作，不打扰） |
| **Aligned** | **F** | 双方一致，但**双方都错了**（隐性共同盲区，无人察觉偏差） | **必须靠外部打破盲区：**<br>1. `Agent as a Team Member` 主动提醒或私信（聚焦个人相关部分）<br>2. `Agent as a Tool` 提供快捷修复/核对操作<br>3. 触发 **`Update`**（同步更新认知与基础设施） |
| **Misaligned** | **T** | 双方不一致，Receiver 是对的 → **意味着 Sender 发错/过时了** | **等效于 `Sender's F`**（归并至 Sender 侧的 Correction / Reminder / Update Data Infra 链路） |
| **Misaligned** | **F** | 双方不一致，Receiver 是错的 → Sender 带来的是更新/正确事实 | 通过 **`PM / DM`** 私下提醒 Receiver 补齐认知差异（原手稿在 `PM` 下方保留了扩展箭头，后续可细化更多非打扰式同步动作） |

```mermaid
flowchart LR
    FACT[Fact: Objective Truth Exists] --> RN[Receiver's Need]
    FACT --> SN[Sender's Need]

    RN --> AL[Aligned]
    RN --> MIS[Misaligned]

    AL --> ALT[T] --> C1[Continue]
    AL --> ALF[F: Shared Blind Spot] --> A1[Agent as Team Member / Tool + Update]

    MIS --> MIST[T: Sender is Wrong] -.->|Equivalent to| SNF
    MIS --> MISF[F: Receiver is Outdated] --> DM[PM / DM Receiver + Extensible Actions]

    SN --> SNT[T] --> C2[Continue]
    SN --> SNF[F] --> CORR[Correction → Reminder]
    CORR --> UP[Update Data Infra]
```

> **洞察要点：**
> 1. **`Misaligned + T` 与 `Sender's F` 的等价归并**：避免了 Sender/Receiver 视角下的逻辑重复，使事实纠错闭环在数学结构上非常干净。
> 2. **`Aligned + F` 是传统协作工具最难发现的高危场景**：双方在聊天中一拍即合，表面毫无冲突，但实际上共同基于过时约束或错误前提推进——这恰恰是具备 `Data Infra`（Relation + Version）视野的 AI 最具差异化价值的介入点。

---

### 3.2 非事实性场景（`Non-Fact`）

当讨论内容涉及**方案选择（例如 Option A vs. Option B）、权重取舍、个人偏好、风险态度或设计判断**时：

- **不存在单一的 True / False**（或者从各自立场看双方都是 True），双方表现为 **Misaligned**。
- 这属于**正常的协作行为**，并非错误。
- **AI 的目标不是“纠错”或“做事实裁判”**，而是转向协作赋能：
  1. **提供 Context**：揭示不同观点背后的任务假设、历史脉络以及（经授权的）Personal Context 判断依据。
  2. **提供协作工具**：辅助结构化对比、追踪 Parallel Positions、沉淀权衡维度。
  3. **促进 Collaboration Process**：视阶段需要帮助团队**更快收敛**、**保持有价值的发散**，或提供过程指导（具体机制留待后续深化）。

---

## 4. 与 Mem 顶层理论框架的映射关系

| MemSlack 拆解元素 | 对应的 Mem 研究概念 | 说明 |
| :--- | :--- | :--- |
| `Fact` 中的 `Sender F` / `Aligned + F` / `Misaligned + F` | **Task-related Context Debt** | 均指向因任务事实、约束、状态变更未同步导致的协调与返工成本，应当最小化 |
| `Non-Fact` 中的 `Misaligned (Option A vs. B)` | **Context Diversity / Productive Disagreement** (+ **Personal Context**) | 属于有价值的视角差异，应当保留并通过补齐理解前提（而非消除分歧）降低沟通摩擦 |
| `Data Processing → Data Infra → Input Box Check` | **Relation + Version Modeling** + 工程闭环 | `Data Infra` 承载横向关系与纵向版本演化，是判断 T/F 与提供背景依据的底座 |
| `Agent as a Team Member` vs. `Agent as a Tool` vs. `Agent Harnessing` | **交互机制与 AI 角色边界（开放探索区）** | 为后续收敛统一的 **Core Idea** 提供了清晰的设计维度对照 |

---

## 5. 留待继续展开的开放点

1. **`PM / DM` 下方的扩展分支**：在 `Receiver Misaligned + F` 场景中，除了私信提醒，还可以有哪些更低打扰、更贴合工作流的交互形式？
2. **`Non-Fact` 场景的细化拆解**：是否可以像 `Fact` 一样，进一步按协作阶段（发散 / 辩论 / 收敛）或差异来源（Task 假设差异 vs. Personal 标准差异）建立二级判定矩阵？
3. **四种 AI 角色的边界与主次**：在最终的 Mem 系统中，`Tool`、`Team Member`、`Harnessing` 是并存的层次，还是应围绕某一个核心机制（Core Idea）统一起来？
4. **事实判定的可靠性与可修正性**：现实协作中如何判断某条消息是 `Fact` 还是 `Non-Fact`？当 `Data Infra` 本身滞后于人类最新线下进展（即“人是对的，Infra 是旧的”）时，`Update Data Infra` 如何反向闭环？

---

## 附录：原始手绘草稿存档

![Original MemSlack Sketch 2026-12-07](assets/sketch-memslack-2026-12-07.jpg)
