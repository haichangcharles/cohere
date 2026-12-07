# [TEMP / EXPLORATORY] Deep Dive: From MemSlack Framework → Core Idea → Features → HCI System

> **Status:** Unconfirmed exploratory draft (2026-12-07). Stored in `Temp/` for discussion and critique; NOT yet promoted to `docs/`.

---

## 0. 推导路线总览

沿着已有的 `Mem` 理论背景与 `MemSlack` 交互框架，本草稿按四步往下拆：

1. **深拆现有框架的 4 个关键张力**（把每个环节推到真实协作边界，补全隐藏分支）
2. **收敛候选 Core Idea**（提出 1 个主推核心机制 + 2 个对比候选，检验解释力）
3. **从 Core Idea 推导 4+1 个连贯 Feature**（与 `MemSlack` 的象限及四种 AI 角色一一对应）
4. **整合成完整的 HCI System 与 3–4 周 Field Study 验证切口**

---

## 1. 顺着 MemSlack 框架继续往深拆：四个容易被忽略的关键缺口

### 缺口 1：`Fact` 分支中，谁握有 Ground Truth？（`Data Infra` 本身也会过时）

在第一版 `Fact` 拆解中，我们隐含了一个前提：`Data Infra` 代表客观事实，因此当 Sender 发出的消息与 `Data Infra` 冲突时，意味着 Sender 是 `F`。

但在真实团队分工（Division of Labor）中，成员在各自独立线程推进工作时，**经常是人类先发现了新事实，而 `Data Infra` 滞后了**。因此，当 `Sender 消息 ≠ Data Infra` 时，实际上存在两种性质完全相反的分支：

| 子场景 | 真实情况 | 传统 AI 的误判风险 | 应有的机制 |
| :--- | :--- | :--- | :--- |
| **F1: Sender 滞后（Infra 较新）** | 他人在别的线程已更新约束/决策，Sender 不知情 | — | **Pre-send Reality Check**：提醒 Sender 已有新 Version，附原始消息证据 |
| **F2: Infra 滞后（Sender 是“新前沿”）** | Sender 在自己线程刚发现新限制/调整了方案，Infra 尚未记录 | AI 强行“纠错”会被视为蠢且冒犯 | **Version Transition Prompt**：确认“这是新变化吗？”，一键将新状态记为 `Proposal` 或新 `Version`，并按 `Relation` 识别受影响的下游成员 |

> **关键设计启发：** AI 在 `Input Box` 做的不是“老师判对错”，而是检测 **State Tension（当前表达与既有上下文版本之间的张力）**，并把**裁决权交还给人类**（是旧假设？还是新版本？）。

---

### 缺口 2：`Receiver` 侧的深拆——尤其是 `Aligned + F` 与 `PM / DM` 的社会交互代价

在 CSCW / HCI 场景里，**“该不该在公共频道说话”**是决定系统生死的关键：

1. **`Aligned + T`（健康对齐）**
   - **铁律：Zero-Noise Baseline。** 绝不为了刷存在感而插话或堆砌摘要。
2. **`Aligned + F`（双方一致但都错了——共同盲区）**
   - 这是 `Mem` 最具差异化价值的场景，但同时也是**社会面子风险（Face-threat）最高**的场景：如果机器人在群里说“你们俩都搞错了”，会引发抵触。
   - **深化触发条件**：并非所有微小事实误差都值得打断。只有当 `Relation` 表明该错误前提**关联到下游活跃任务或跨成员依赖（高 Context Debt）**时，才由 `Agent as a Team Member` 介入；表达上必须**中性、去评判、证据先行**（只呈现 Version 变更与原消息链接，而非说教）。
3. **`Misaligned + F`（Receiver 滞后于 Sender——展开手稿中 `PM` 下方的扩展箭头）**
   - 如果每次 Receiver 漏看背景都发一条独立 `DM`，会导致频繁切窗口、打断阅读流。
   - 建议按**上下文缺口发生的位置**拆成三级渐进式触达（从最轻到最重）：
     - **Level 1 · Inline Ephemeral Margin（线程内仅本人可见的边栏提示）**：在当前消息下方给 Receiver 呈现一行极轻提示（如 *“你漏看了 1 条前置变更：周二已切换至 Postgres”*），其他人完全看不到——**零公共尴尬 + 零切窗口**。
     - **Level 2 · Thread-Scoped Private Whisper（线程内私密追问）**：点击后就地展开私密问答框，Receiver 可以悄悄问 Agent（*“为什么切 Postgres？会影响我写的 auth 模块吗？”*），既补齐了认知，又不打断公共频道节奏。
     - **Level 3 · Async Cross-Thread Impact DM（跨线程依赖私信）**：当 Receiver 根本没在看这个频道，但 `Relation` 发现该变更直接冲击 Receiver 正在推进的任务时，才推送异步私信。
4. **`Misaligned + T`（Sender 过时，Receiver 是对的）**
   - 理想情况在 Sender 的 `Input Box` 就已拦截（归并至 `Sender F`）。
   - **补漏情况**：若 Sender 忽略提示仍发出，Receiver 侧的 `Agent as a Tool` 提供一键 **“Cite Latest Version”** 快捷回复，直接附上 `Data Infra` 中的最新决策与原消息锚点，省去 Receiver 手动翻历史、反复解释的摩擦。

---

### 缺口 3：`Non-Fact` 分支的二级拆解——把“分歧”拆出三种不同根源

手稿中把 `Non-Fact` 统一归为“无单一 T/F（如 Option A vs. Option B），不做纠错，而做协作支持”。顺着 `Mem` 原有的 `Task Context` + `Personal Context` + `Parallel Positions` 思路，我们可以把 `Non-Fact` 下的 Misaligned 拆成**三类完全不同的分歧**：

| Non-Fact 子类型 | 本质原因 | 典型表现 | AI 应该做什么（绝不“判对错”） |
| :--- | :--- | :--- | :--- |
| **NF-1: 伪分歧（Hidden Assumption Gap）** | 表面在争 Option A vs. B，实则各自依赖的 **Task Context 假设/约束不同** | A 以为还要兼容旧接口，B 知道旧接口已废弃 | **先剥离事实层**：用 `Relation` 指出双方隐含的前提差异——往往一语道破，无需继续争论 |
| **NF-2: 跨频道鸡同鸭讲（Implicit Criteria Gap）** | 事实一致，但各自背后的 **Personal Context / 决策标准未显性化** | A 优先系统可靠性，B 优先本周快速上线 | **经授权显性化判断依据**：展示各自关心的维度（用户可编辑/开关授权），让双方“理解彼此为什么这么看”，消除 **Personal Context Debt** |
| **NF-3: 真正的建设性分歧（Genuine Trade-off / Parallel Positions）** | 事实清楚、彼此标准也理解，但依然坚持不同方案 | 双方都认可两种方案各有利弊，尚无定论 | **保留 Productive Disagreement**：绝不强行收敛！将其结构化记录为 `Parallel Positions`，提供轻量协作工具（选项-标准对比、标记“需要什么新证据再决定”、支持选择继续发散或进入收敛） |

> **关键发现：** 这样拆完后，`Non-Fact` 就不再是模糊的“给点协作工具”，而是与 `Task Context`、`Personal Context`、`Parallel Positions` 形成了严丝合缝的闭环！

---

### 缺口 4：重构四种 AI 角色的分层关系，避免“功能拼盘（Kitchen-Sink）”

HCI 系统论文最怕评审指出：“你们往 Slack 里塞了 4 个互不相关的 AI 插件。”
把你拆出来的四个角色重新排布为**严格分层的单一架构**，逻辑会非常紧致：

1. **`Data Infra`（底层共享账本层）**：维护 `Relation`（横向依赖）+ `Version`（纵向状态演化：Proposal / Confirmed / Withdrawal / Parallel Positions）+ 原始消息证据链。**不直接面向用户说话。**
2. **`Agent Harnessing`（个体认知曝光建模层 / Calibration Layer）**：
   - 把“Harnessing”在团队协作中具体化为一个极其有力的概念：**维护每个成员的 Context Exposure Model（曝光模型：谁看过哪条决策、谁参与了哪个线程）与授权的 Personal Context Profile**。
   - 正是因为有这一层，系统才能知道**同一条消息对 A 是已知的，对 B 却是 Context Debt**（实现团队级 Theory of Mind）。
3. **`Agent as a Tool`（私密、个人主导层）**：寄生于 Sender `Input Box` 与 Receiver `Inline Lens`——**高掌控感、零社交压力、保全面子**。
4. **`Agent as a Team Member`（公共、克制介入层）**：只在私密工具无法解决的场景才现身公共频道——主要是 **`Aligned + F` 共同盲区**，或团队主动唤起 **Non-Fact 平行观点框架**。

---

## 2. 从框架推导 Core Idea（1 个主推 + 2 个对比候选）

回顾 `01-research-background.md` 第 8 节的要求：
> Core Idea 必须具有足够解释力，能自然推导出多个相互关联的设计能力。

### 主推候选 A：**Perspective-Aware Context Diffing（视角感知的上下文差分中介）**

- **一句话核心命题：**
  > Mem 不再把团队聊天视为所有人都看到相同画面的扁平消息流，也不试图用统一的群总结把所有人“拉齐”；而是将**每一条消息实时计算为双重 Diff**——（1）与团队共享 `Relation / Version` 状态的差分，（2）与每位参与者个人上下文曝光的差分——再依据差分属于 **Factual Debt（事实债务）** 还是 **Productive Divergence（建设性分歧）**，实施**非对称的私密/公共中介**。

- **检验解释力（看所有能力是否能从这一句话自然推导出来）：**
  - **为什么 Sender 有发送前检查？** → 计算 `Diff(Draft, Data Infra)`，提前捕获 `Sender F`（过时引用）与 `F2`（新版本涌现）。
  - **为什么 Receiver 看到的是“因人而异”的私密边栏？** → 计算 `Diff(Message, Receiver Exposure)`：看过周二讨论的 C 看到一片清净，漏看的 B 看到极简上下文卡片。
  - **为什么 `Aligned + F` 是唯一需要 Team Member 公开介入的事实场景？** → 因为它的形式化条件恰好是 `Diff(Sender, Receiver) = 0`（两人以为一致）**且** `Diff(Dialogue, Data Infra) ≠ 0`（两人共同偏离事实）——私密单边提醒已不够，必须外部破局。
  - **为什么 `Non-Fact` 不做纠错而做拆解？** → 当 Diff 落在无单一真值版本的维度上时，系统不对 Diff 做“归零（纠错）”，而是做**结构化分解**（剥离隐藏事实假设 → 经授权显露个人标准 → 保留平行立场）。
  - **为什么系统越用越准？** → 人类对每次 Diff 的反馈（采纳、标为新版本、修正、驳回）实时回写 `Data Infra` 与 `Exposure Model`。

### 对比候选 B：**Context Debt Ledger & Just-in-Time Reconciliation（上下文债务账本与即时清偿）**
- **侧重点**：把“债务”隐喻做到底——显式展示未清偿的 Context Debt 清单，按下游任务依赖计算“利息/紧迫度”，并在聊天的关键节点触发清偿动作。
- **利弊**：与 `Context Debt` 理论命名绑定极强；但风险在于“债务清单”心智负担略重，可能偏项目管理工具而非自然聊天流。

### 对比候选 C：**Dual-Channel Epistemic Workspace（公共消息流 × 私密认知叠加层）**
- **侧重点**：强调 CSCW 的社会透明性（Social Translucence）与面子保护——公共频道保持人类自然对话的流畅与克制，所有不对称的上下文补齐、私密追问、预检查都发生在个人私密认知层。
- **利弊**：HCI 交互美学极强；其实它与 **候选 A 高度互补**——**A 是底层机制，C 是社会交互范式**，二者可以自然合并成一套完整的系统叙事。

---

## 3. 从 Core Idea 推导具体 Feature（4 个前端能力 + 1 个底层控制面）

下面 4 个核心交互能力与 `MemSlack` 矩阵严丝合缝，且体量完全适合 4–6 人团队连续使用 3–4 周：

### Feature 1 · Pre-Send Tension & Impact Check（Sender 端 · `Input Box` + `Agent as a Tool`）
- **对应分支**：`Fact · Sender F` + 补全的 `F2（Infra 滞后/新前沿）`
- **交互设计**：
  - 在输入框右下角提供一个极轻量、不阻塞发送的状态指示灯（默认静默，仅在检测到高置信度 `State Tension` 时亮起）。
  - 点击展开轻量浮层，区分两种情况：
    - **旧假设冲突（F1）**：*“注意：关于接口鉴权，#backend 在周二已确认为 OAuth2（查看原消息）。”* → 操作：`[按新结论改写]` / `[其实我的消息是最新变更 → 更新版本]` / `[忽略并发送]`。
    - **新决策/约束涌现（F2）**：*“检测到方案调整，可能影响 @B 负责的移动端联调（依赖关系 T-4）。”* → 操作：`[发送并记为 Proposal]` / `[发送并同步提醒 @B]` / `[仅作普通聊天]`。

### Feature 2 · Personalized Epistemic Margin & Whisper（Receiver 端 · `Misaligned + F` · `Tool` + `Harnessing`）
- **对应分支**：`Fact · Receiver Misaligned + F`（替代生硬的单向 DM）+ `Misaligned + T` 快捷引用
- **交互设计**：
  - **因人而异的线程内边栏（Epistemic Margin）**：在消息下方仅对“未曝光过相关前置 Version”的 Receiver 显示折叠标签，例如：`Context diff · 1 个你未参与的背景更新`。
  - 展开后仅展示三样东西：**Before → Now 变化摘要**、**为什么变（原始消息锚点）**、以及**内嵌私密追问框（Whisper）**，允许 Receiver 在不打扰群聊、不切窗口的前提下私下向 Agent 追问影响。
  - **跨线程异步 DM**：仅当 Receiver 不在当前频道，但另一线程中的高依赖任务受到新 Confirmed Decision 冲击时，才触发低频私信提醒。
  - **反向快捷引用（`Misaligned + T`）**：当 Receiver 发现 Sender 发了过时信息时，可一键点击 `[引用最新版本回复]`，自动带出证据卡片。

### Feature 3 · Blind-Spot Interjection（Message Flow 端 · `Aligned + F` · `Agent as a Team Member`）
- **对应分支**：`Fact · Receiver Aligned + F`（双方一致但偏离最新事实）
- **交互设计**：
  - 这是 **Agent 唯一主动在公共频道发言**的场景（严格设置阈值：仅当涉及已确认决策/关键约束且存在下游任务依赖时触发，确保极高信噪比）。
  - 机器人以中性、客观的“上下文核对卡”形式插入线程：
    - *“上下文核对：你们当前的讨论基于超时时间 30s，但 12 月 4 日在 #infra 中已确认为 10s（原消息链接）。”*
    - 卡片底部提供全员可点操作：`[确认对齐到 10s]` · `[我们打算改回 30s（更新版本）]` · `[本次不适用 / 关闭]`。

### Feature 4 · Divergence Framer & Parallel Position Card（双向 · `Non-Fact` · 保留 Context Diversity）
- **对应分支**：`Non-Fact · Misaligned`（NF-1 伪分歧 / NF-2 标准隐性 / NF-3 真实权衡）
- **交互设计**：
  - 当检测到持续多轮的方案分歧（如 Option A vs. Option B），或成员输入 `/frame` 主动唤起时，生成一张**平行立场卡（Parallel Position Card）**——**系统绝不投票、绝不下结论**：
    1. **前置假设自查（处理 NF-1）**：若双方依赖的 Task 事实前提不一致，先在卡片顶部高亮提示，避免伪争论。
    2. **授权视角显露（处理 NF-2）**：若成员授权开启了个人决策偏好，允许以可编辑标签展示各自看重的维度（例如 *“A 侧重可维护性 / B 侧重交付周期”*），成员随时可一键关闭或修改。
    3. **平行立场留存与模式选择（处理 NF-3）**：将 Option A 和 Option B 作为一等公民 `Parallel Positions` 并列记录（附各自理由与原消息链接），并提供协作推进按钮：`[保持发散 · 补充备选]` / `[列出待验证问题]` / `[达成共识 → 转为 Confirmed Decision]`。

### 底层支撑 Feature 5 · Traceable Context Ledger & Personal Consent Drawer（`Data Infra` + `Harnessing` 可视化与纠错面）
- **对应原则**：历史保留、原消息即证据、可追溯、可修正、Personal Context 授权控制。
- **交互设计**：
  - 侧边栏随时可打开的 **Context Ledger**：按任务/主题查看当前的 `Relation` 与 `Version` 演化时间线（清晰区分 `Proposal` / `Confirmed Decision` / `Withdrawal` / `Parallel Positions`），每条记录直连原消息，任何人可一键纠错。
  - **Personal Context 授权面板**：每个成员清楚看到系统从自己历史行为中总结了哪些个人偏好/判断标准，并拥有逐条开关权限（`仅自己可见（用于私密 Lens）` / `允许在讨论分歧时匿名或具名共享` / `删除`）。

---

## 4. 整合成一个完整的 HCI System 与研究验证设计

### 4.1 系统整体架构（落地到轻量工程实现）

完全契合你此前“第一版不引入复杂图数据库”的工程直觉：

```text
[MemSlack Web Client (Channel + Input Box + Epistemic Margin + Context Drawer)]
          │
          ▼
[Message Pool / Event Log (PostgreSQL)]
          │
          ├──► [Relation & Version Maintainer]
          │      • Typed Relations table (member / task / decision / assumption / position)
          │      • Versioned State table (Proposal | Confirmed | Withdrawal | Parallel)
          │      • Raw message provenance pointers + Vector embeddings (pgvector)
          │
          ├──► [Exposure & Personal Context Store (Agent Harnessing)]
          │      • Per-user read/participation cursor & inferred exposure graph
          │      • User-owned Personal Context items with explicit disclosure ACL
          │
          └──► [Differential Mediation Engine (AI Reasoning)]
                 • Classifier: Fact vs. Non-Fact (with confidence + uncertainty fallback)
                 • Diff 1: Utterance vs. Data Infra  → Triggers Feature 1 (Sender) & Feature 3 (Aligned+F)
                 • Diff 2: Utterance vs. User Exposure → Triggers Feature 2 (Receiver Margin / DM)
                 • Diff 3: Multi-turn Divergence → Triggers Feature 4 (Parallel Position Framer)
```

### 4.2 面向 CHI / CSCW / UIST Paper 的核心贡献包装（草案）

1. **Conceptual Framing（概念贡献）**：区分 `Context Gap`、`Context Debt` 与 `Context Diversity`，并提出基于 `Fact (Aligned/Misaligned × T/F)` 与 `Non-Fact (Assumption / Criteria / Trade-off)` 的消息级协作需求分类框架。
2. **System & Interaction Paradigm（系统与交互贡献）**：提出 **MemSlack**，通过 **Perspective-Aware Context Diffing** 将后台的 `Relation + Version` 建模转化为非对称、保全面子的交互介入（统一 `Data Infra`、`Agent Harnessing`、`Agent as a Tool`、`Agent as a Team Member` 四个层次）。
3. **Empirical Insights（实证贡献，对应 4–6 人 × 3–4 周实地部署）**：
   - **日志指标（定量辅助）**：四类 Feature 的触发频次、采纳/忽略/修改率、F1（人滞后）vs. F2（Infra 滞后）的真实比例、Personal Context 授权开关的使用模式。
   - **半结构化访谈聚焦（定性核心）**：
     1. 成员如何体验“公开 Team Member 介入（Feature 3）”与“私密 Epistemic Margin（Feature 2）”的心理与社交边界？
     2. Feature 4（平行立场卡）是否真的减少了“鸡同鸭讲”，同时没有迫使团队过早收敛？
     3. 当 AI 误判（或 Infra 滞后于人类进展）时，可追溯与可修正机制是否足以维持信任？
     4. 3–4 周内，团队自身对 Context Debt 的感知与沟通习惯发生了哪些变化？

---

## 5. 供你挑刺和决策的 4 个关键问题

这份草稿还在 `Temp/` 中，下一步如果你看中其中部分方向，建议我们先一起敲定这 4 个分岔口：

1. **Core Idea 选型**：主推的 **“Perspective-Aware Context Diffing + 私密/公共双通道中介”** 是否足够抓住你心里想表达的 `Mem` 灵魂？还是你更偏好 **“Context Debt Ledger（显式债务账本）”** 方向？
2. **关于 `Agent Harnessing` 的定义**：我这里把 `Agent Harnessing` 解释为“维护个体上下文曝光模型 + 团队语境适配层（让 Agent 更懂每个人的视角）”，这和你在手稿里写 `agent harnessing` 时的原始直觉是否一致？还是你原本更偏向“把消息沉淀成 Agent 可调用的 skills / workflows / tools”？
3. **系统边界裁剪（MVP 聚焦）**：4–6 人用 3–4 周的真实系统，这 4 个 Feature 是全部做轻量化版本，还是应该先围绕其中 2–3 个最核心的交互做深？
4. **个人隐私红线**：`Personal Context` 由系统自动从历史消息归纳后让用户审核开关，还是完全由用户主动填写/勾选？
