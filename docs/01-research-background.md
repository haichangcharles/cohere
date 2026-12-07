# Mem — Research Background & Thought Record

> **Status:** Living research note (initial record captured 2026-12-07).  
> **Note on openness:** All unconfirmed directions remain explicitly open and should not be prematurely constrained by familiar solutions.

---

## 1. 最初的观察：团队协作中的分工与相互依赖

团队通常围绕一个共同目标开展工作，但成员并不会始终一起行动。团队会进行 **Division of Labor**：不同成员承担不同的工作，在各自的工作线程中独立推进，并在适当的时候同步进展、交换信息、协调依赖，最后整合成果。

Thompson (1967) 在 *Organizations in Action* 中提出了三种 **Task Interdependence**：

- **Pooled Interdependence**：成员独立完成各自的工作，最后汇集成果。
- **Sequential Interdependence**：不同成员之间存在先后依赖。
- **Reciprocal Interdependence**：成员之间反复交换成果并相互调整。

真实团队通常同时包含这几种关系。

**核心起点问题：** 当团队成员各自独立工作时，每个人掌握的信息是什么？这些信息如何影响整个团队的协作？

---

## 2. 每个人都在形成自己的 Context

在独立推进工作的过程中，每个人都会不断积累和更新自己的上下文，目前分为两类：

### 2.1 Task Context

与共同任务直接相关的信息，且随工作推进持续变化：

- 当前任务状态和进度
- 历史决策及其原因
- 技术约束和假设
- 方案和计划的变化
- 不同工作之间的依赖关系
- 历史讨论和相关信息

> **典型例子：** A 在自己的工作线程中发现了新的技术限制并调整了原方案；B 没有及时获得该信息，仍按旧方案继续推进——此时双方对同一任务的理解已出现差异。

### 2.2 Personal Context

相对独立于具体任务、但深刻影响问题理解、方案评价与决策参与的个人上下文：

- 个人经验和专业背景
- 工作习惯
- 个人偏好
- 沟通方式
- 决策标准
- 过去形成的判断依据

> **典型例子：** A 更关注技术可靠性，B 更关注快速迭代；二人对同一方案做出不同判断，源于其判断依据存在差异。

因此，团队的 Context 本质上是**分布在不同成员、不同工作线程和不同时间节点中**的。

---

## 3. Context Gap 不一定是问题

成员之间存在不同的 Context 是团队协作的正常现象，这些差异可以带来：

- 知识互补
- 不同的专业视角
- 新的解决方案
- 更充分的探索
- 不同的风险判断

即使两人充分理解彼此理由，也可能继续坚持不同观点（**Productive Disagreement**），这种差异应当得到保留。

**关键认识：** 团队不需要让所有人拥有完全相同的 Context，也不需要消除所有 Context Gap。真正值得关注的，是**与当前协作相关、且会带来额外理解、沟通、协调或返工成本的 Context Gap**。

---

## 4. Context Debt 是如何出现的？

**工作定义：**

> **Context Debt** refers to the accumulated coordination burden arising from unresolved, collaboration-relevant context gaps.

### 两个来源

1. **Task-related Context Debt**：成员在各自工作线程中独立推进，任务事实、计划、假设、决策与约束持续变化，但相关成员未能及时理解这些变化。
2. **Personal Context Debt**：成员的个人经验、偏好、判断标准与背景知识影响了协作，但其他相关成员缺少理解这些依据所需的信息。

### 核心概念区分

| 概念 | 含义 |
| :--- | :--- |
| **Context Gap** | 描述上下文之间存在差异或缺失（中性事实） |
| **Context Debt** | 强调尚未处理的相关上下文差异所带来的协调负担（待消解） |
| **Context Diversity** | 不同知识、经验和观点可能具有的积极价值（应保留） |

### 几个重要判断与核心原则

- Context Difference 不一定意味着 Context Debt。
- 理解另一个人的观点不意味着必须认同。
- Productive Disagreement 应当得到保留。
- Context Debt 应当根据协作相关性及其实际负担进行判断。
- **核心原则：** `Minimize Context Debt while Preserving Productive Context Diversity.`

> 注：Context Debt 是本项目提出的工作性概念，其理论边界与经验有效性仍需进一步探索。

---

## 5. AI 为什么可能有机会解决这个问题？

传统协作环境中虽已保存大量消息、讨论与历史记录，但“被保存”不等于成员能在需要时**找到它、理解它、知道它与当前工作有什么关系**。常见困境包括：

- 缺少某项决策背后的历史背景
- 仍在依据已经变化的信息开展工作
- 某些判断依据仅存在于特定成员的个人经验中
- 不同成员对同一问题持有不同理解与假设

如果 AI 能够理解团队成员、任务、消息和历史信息之间的关系，并理解这些信息如何随时间变化，就可能利用其对分布式信息的理解、关联与推理能力帮助团队处理 Context Debt。具体如何转化为协作中的帮助，仍处于开放探索中。

---

## 6. Relation 和 Version：两条 Context Modeling 路径

这两个概念属于较高层次的方法论思路，作为 Mem 的研究背景保留：

| 维度 | **Relation** | **Version** |
| :--- | :--- | :--- |
| **方向** | Horizontal（横向） | Vertical（纵向） |
| **视角** | External（外部关联） | Internal（内部演化） |
| **关注点** | 不同 Context 之间的联系（成员-事件、成员-决策、任务-决策、任务依赖、决策-假设、观点关联） | 单个 Context 自身随时间的变化（初始状态、变更内容与原因、触发信息、当前状态、历史有效性） |
| **核心问题** | *What is connected to what, and why?* | *What changed, when, and why?* |

### 建模层面需保留的判断

- 新消息不一定意味着新决策。
- 应当区分 **Proposal**、**Confirmed Decision**、**Withdrawal** 与 **Parallel Positions**。
- 历史信息应当保留。
- 原始消息应当作为上下文判断的证据来源（Provenance）。
- Relation 和 Version 应当具备**可追溯、可修正**的性质。

---

## 7. 之前考虑过的初步工程方向

```text
Message Pool → Relation / Version Maintenance → Context Retrieval → AI Reasoning
```

- **Message Pool**：经过授权的消息和历史信息来源。
- **Relation**：维护不同上下文实体之间的关系。
- **Version**：维护上下文的历史演化。
- **Context Retrieval**：在需要时获取相关信息。
- **AI Reasoning**：基于这些上下文进行理解和推理。

**技术选型初步想法（可调整）：** PostgreSQL、Event Log、Vector Retrieval、Typed Relations；第一版不必直接引入复杂图数据库。

**隐私与控制约束：** Personal Context 的使用与披露必须受到用户授权控制。

---

## 8. Core Idea：仍然开放

希望 Mem 最终拥有一个**统一的 Core Idea**——具有足够解释力，能自然推导出多个相互关联的设计能力。

- 曾讨论过的候选方向（未确认）：将当前交流与跨成员、跨时间的上下文建立动态关联。
- **核心开放问题：**
  - AI 理解分布式 Context 后，究竟能够创造什么新的能力？
  - 什么样的机制能够真正减少 Context Debt？
  - 如何保留有价值的 Context Diversity？
  - 如何让多个设计能力围绕同一个核心机制展开？
  - AI 在团队协作中的价值究竟体现在哪里？

> Relation 和 Version 是已形成的方法论思路，但不预设 Core Idea 的最终形态。

---

## 9. 研究实施的初步设想

倾向构建一个完整的 **AI-enabled System**，让小团队持续使用，通过真实使用记录与访谈理解系统作用：

- **规模与周期**：4–6 人小团队，持续使用约 3–4 周。
- **数据收集**：系统交互日志、AI 相关记录、用户采纳/拒绝行为、上下文修正记录。
- **评估方式**：以定性分析为主，结束时开展 Semi-structured Interviews，辅以 SUS 作为可用性参考指标。
- **暂不计划**：不单独开展 Formative Study，不单独构建 Dataset 或 Benchmark（后续可调整）。

---

## 10. 当前思考状态总览

### 已经形成的认识

1. 团队协作具有 Division of Labor 和 Task Interdependence。
2. 成员独立推进工作时，会形成分布式、持续演化的 Context。
3. Context 包括 Task Context 和 Personal Context。
4. Context Gap 是正常现象，部分差异具有积极价值。
5. Context Debt 描述与协作负担相关的未解决 Context Gap。
6. Relation 和 Version 是两条值得保留的高层 Context Modeling 路径。
7. AI 可能利用对关系和时间演化的理解，帮助团队处理 Context Debt。

### 仍然开放的问题

1. Context Debt 的理论边界。
2. 最终的 Core Idea。
3. 具体的交互机制。
4. 从 Core Idea 推导出的设计能力。
5. 最终系统的功能范围。

### 当前最值得继续思考的问题

> **Relation 和 Version 所提供的 Context Understanding，究竟能够让 AI 在团队协作中实现什么能力？**
