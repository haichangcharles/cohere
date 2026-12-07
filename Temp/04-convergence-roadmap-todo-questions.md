# [TEMP] Brainstorming Checkpoint: Diverge vs. Converge & Key TODO Questions

> **Status:** Working strategic checkpoint (2026-12-07). Stored in `Temp/` for discussion; NOT merged into `docs/mem-research-handoff.html`.

---

## 1. 阶段判断：该发散还是该收敛？

**建议：先对“关键战略分岔口”做结构性收敛，再在收敛后的主切口内做局部设计发散。**

- **为什么不宜再大面积无边界发散：**
  - 问题观察、理论概念（Context Gap / Debt / Diversity）、建模路径（Relation / Version）、两类真实场景（Human–Human 与 Human + Multi-Agent）、基础设施定位、流转拆解（Fact / Non-Fact）以及三维介入强度的文献依据（Where × When × What）都已基本到位。
  - 继续横向加概念或加场景，容易稀释焦点，也让接手的新人在多个方向间反复摇摆。
- **收敛的目标不是立刻定死 UI 细节，而是先划定 5 个核心决策边界**，好让 Core Idea 能在一个清晰的靶点上自然生长出来。

---

## 2. 接下来最值得放进 TODO 的 5 个关键问题（按优先级排序）

### TODO-1【主战场选型】第一版系统与 3–4 周实地研究的落点在哪里？
- 底层范式面向纯人类、纯 Agent 与人机混合团队（这是很强的 Vision）。
- 但落到 **4–6 人 × 3–4 周** 的首个可运行系统与实证论文时，需要明确主阵地：
  - **选项 A：人类团队协作（如飞书/Slack 类消息流）** — 强在 CSCW 社会动态、Context Debt vs. Diversity、中立第三方协调。
  - **选项 B：Human + Multi-Agent（如 Claude Code / Codex / Cursor + 人类）** — 强在解放人类“Narrator”负担、跨 Agent 上下文基础设施（新颖度高，但需重新审视 4–6 人团队研究设计与 Personal Context 的意义）。
  - **选项 C：人机混合团队（4–6 人小团队，且各自携带 Agent 接入同一套基础设施）** — 最贴合长期愿景，但工程与实验变量最多。

### TODO-2【学术差异化】面对 2025–2026 顶会工作，Mem 的不可替代 Delta 是什么？
- 文献调研表明：跨私信/群聊调解的 Slack LLM 机器人（*SeeSawBot*, CHI 2026）、群聊参与控制（*Koala*, IUI 2025）与先问再介入框架（*OAI*, CHI 2025）均已发表。
- Mem 的差异化潜力目前明显落在三条更深的轴上：
  1. **跨线程、跨时间的 `Relation + Version` 分布式上下文建模**（而非只看单一群聊的近期几句话）；
  2. **`Context Debt` 与 `Context Diversity` 的显式区分与对称处理**（不止做活跃度平衡或通用总结）；
  3. **基础设施层（Data Infra / Harnessing）与具体协作媒介（Slack/飞书/无 UI Agent）解耦**。
- **待答问题：** 能否用一句清晰的 Core Idea 把 Mem 与上述 2025–2026 群聊机器人工作彻底拉开代差？

### TODO-3【真值与更新难题】如何界定 `Fact` vs. `Non-Fact`，以及当 `Data Infra` 滞后于人类时怎么办？
- 真实协作中，新发现往往先出现在某位成员（如售前、工程）的新发言里，而不是先存在于 `Data Infra` 中。
- **待答问题：** 当新发言与 `Data Infra` 冲突时，系统如何区分“发言者沿用了过时假设（Sender F）”与“发言者带来了最新变化（Infra 过时）”？判定机制是 AI 裁决真假，还是检测状态张力（Tension）并将确认权交给人？

### TODO-4【可操作化边界】Context Debt 的触发阈值是什么？Personal Context 的隐私与采集边界在哪？
- **触发阈值（防噪音）：** 如果任何微小 Context Gap 都提醒，团队很快就会关闭系统；需要定义什么样的 Gap 才构成“高成本、值得介入的 Context Debt”。
- **Personal Context 边界：** 个人偏好与判断标准是由系统自动归纳后经用户审批，还是完全由用户显式声明？在第一版系统中它是核心主角还是克制的辅助层？

### TODO-5【角色收束】四个 AI 角色与三维强度如何收拢成连贯的心智模型？
- 目前已有四个角色（`Data Infra`、`Agent as a Tool`、`Agent Harnessing`、`Agent as a Team Member`）和三维介入强度（`Where × When × What`）。
- **待答问题：**
  1. 对用户而言，Mem 的主心智模型更偏向“安静的底层基础设施 + 少量精准触点”，还是“具备中立人格的 Team Member”？
  2. `Agent Harnessing` 的准确定义需要拍板：是指把消息沉淀成提升 Agent 执行力的规则/技能/上下文，还是指维护每个参与者的认知盲区模型？
