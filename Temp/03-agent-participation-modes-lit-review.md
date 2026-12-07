# [TEMP] Literature-Grounded Taxonomy: AI Agent Participation Modes & Intensity in Team Collaboration

> **Status:** Exploratory literature synthesis (2026-12-07). Stored in `Temp/` for brainstorming; NOT promoted to `docs/` until confirmed.

---

## 1. 核心洞察：为什么“参与强度”不该硬塞成一条一维线？

在讨论 `Agent as a Team Member` 时，“私信 vs. 群聊”、“被动 vs. 主动”、“只补信息 vs. 拆解问题 vs. 给 Option vs. 提建议 vs. 给指导”实际上混杂了三个**彼此正交（MECE）的维度**：

1. **Where（可见性与空间显著度）**：在私密空间还是公共频道说话？
2. **When（主动性与介入时机）**：等人类叫才动，还是主动举手/直接插话？
3. **What（认知与决策干预深度）**：只搬运事实，还是拆解问题、给选项、提建议，甚至代为执行？

把这三个轴拆开，既满足 **MECE**，又与顶会 HCI / CSCW 文献（2000–2026）严丝合缝地一一对应。

---

## 2. 三维 MECE 框架与对应顶会文献依据

### 轴 1：Where — 可见性与社交显著度（Visibility & Social Prominence）

| 强度等级 | 模式 | 表现形态 | 社交代价与核心权衡 | 文献依据 |
| :--- | :--- | :--- | :--- | :--- |
| **L0** | **Breakout / Private Pull** | 不出现在共享频道，仅在私密空间按需交互 | 最高人类自主权、零公共压力，但容易被忽略或脱节 | Johnson et al. (CHI 2026) *Breakout Mode* |
| **L1** | **Private Individual / Peer-Mediated** | 主动私信特定个体（`@username` in DM），或私下请某位同伴转达 | 显著降低尴尬与打扰，充当 **Social Gateway**（安全试错）与 **Social Buffer**（中立缓冲人际风险）；缺点是缺乏全局透明、易被忽略 | Do et al. (CSCW 2022); SeeSawBot (CHI 2026); Wagner et al. (2022) |
| **L2** | **Peripheral / Raise-Hand** | 位于共享空间边缘（或折叠在线程内），可“举手”提示有补充，需人类邀请才进入主对话 | 在不打断主对话流的前提下保持透明度与可控性 | Johnson et al. (CHI 2026) *Peripheral Mode*; CHI 2025 *Observe-Ask-Intervene* |
| **L3** | **Public Group / Roundtable** | 直接以平等成员身份在公共主频道发言 | 透明度与集体问责最高，但若公开点名个人极易引发尴尬与退缩（Public Group 显著优于 Public Individual） | Johnson et al. (CHI 2026) *Roundtable Mode*; Do et al. (CSCW 2022); IUI 2025 (Koala) |

---

### 轴 2：When — 主动性与介入时机（Initiative & Agency Pattern）

依据 **Zhang, Wang & Yi (2025)**（对 106 篇顶会 HCI 论文的 Scoping Review，沿用 Rammert 2008 分类）、**CHI 2025 OAI 框架**、**IUI 2025 (Koala)** 与 **CHI EA 2026 (*Read the Room*)**：

| 强度等级 | 模式 | 触发机制 | 关键实证结论 |
| :--- | :--- | :--- | :--- |
| **I0** | **Passive / Implicit** | 后台持续静默处理与沉淀，不主动打断对话 | 对应底层 `Data Processing → Data Infra` |
| **I1** | **Reactive（响应型）** | 仅在人类 `@mention` 或明确发问时响应（*Expert* 角色，Bittner et al. 2019） | 打扰最低，但无法主动发现共同盲区（`Aligned + F`） |
| **I2** | **Semi-Active / Ask-Before-Intervene** | 检测到上下文断层、停滞或达到价值阈值后，先“请求许可 / 举手”再介入 | **CHI 2025 (OAI: Observe, Ask, Intervene)** 实证表明：用户显著偏好“先问再介入”胜过完全自主插话 |
| **I3** | **Proactive / Co-operative（主动型）** | 自主判断时机直接发言参与讨论 | **CHI EA 2026 (*Read the Room*)** 发现：当讨论**缺少清晰下一步且信息需求已对齐**时，主动介入最合适；而在**激烈观点交锋期间**主动插话最容易被视为打断 |

---

### 轴 3：What — 认知与决策干预深度（Cognitive & Decision Intervention Depth）

整合经典自动化阶梯 **Parasuraman, Sheridan & Wickens (2000) / O'Neill et al. (2022)**、**DIS 2026 AI Teammate Conflict Support Taxonomy**（整合 23 篇先前研究）、**Yeo et al. (2026) Group Conversational Agents Review** 以及 **Triantafyllopoulos & Kalles (2025)**，按**AI 对人类决策权的介入深度**严格从弱到强分为 6 级（MECE）：

| 强度等级 | 干预层级 | 具体行为例子 | 对应角色定位 | 文献对应术语 |
| :--- | :--- | :--- | :--- | :--- |
| **D1** | **信息补齐与检索（Informational Support）** | 补充缺失事实、历史决策、原消息证据、简明摘要；**不评判、不重组问题** | Assistant / Background Support (Yeo et al. 2026) | `Access speed`, `Referential retrieval`, `Responsive filtering`, `Real-time assistance` (DIS 2026) |
| **D2** | **问题拆解与对话结构化（Structuring & Clarification）** | 拆解复杂问题、澄清歧义、显性化各自前提与评判标准、整理议程与平行立场；**不引入新方案** | Facilitator / Neutral Mediator (Yeo et al. 2026) | `Conversation structuring`, `Decision clarity`, `Proactive framing` (DIS 2026); `ClarifyUnderstanding`, `ReframeQuestion` (Triantafyllopoulos 2025) |
| **D3** | **发散选项与多元视角（Option Generation / Divergence）** | 给出多个可选方案（Options）、补充遗漏视角、扮演 Devil's Advocate 挑战多数意见；**不替团队排序或做选择** | Peer / Sparring Partner / Devil's Advocate (Yeo et al. 2026) | LOA Level 2: *offers a complete set of alternatives* (Parasuraman et al. 2000; O'Neill et al. 2022) |
| **D4** | **选项收敛与权衡折中（Narrowing & Trade-off Synthesis）** | 按团队标准把选项缩窄至少数几个、对比利弊与风险、提出整合/折中方案 | Active Mediator / Decision Support | LOA Level 3: *narrows selection to a few*; `Decision support and guidance` (DIS 2026); `ProposeCompromise` (Triantafyllopoulos 2025) |
| **D5** | **单一建议与操作指导（Recommendation & Operational Guidance）** | 明确推荐某一个方案，或给出具体下一步行动指令、分工与操作步骤 | Directive Advisor / Operational Co-pilot | LOA Level 4: *suggests one alternative*; `Operational guidance` (DIS 2026) |
| **D6** | **代为执行（Delegated / Semi-Autonomous Execution）** | 经人确认后执行，或默认执行并留否决窗口（如自动更新 Data Infra、同步下游成员/Agent） | Executor / Autonomous Teammate | LOA Level 5–6: *executes if human approves / restricted veto time* (Parasuraman et al. 2000; O'Neill et al. 2022) |

---

## 3. 这套文献框架对 Mem（Fact vs. Non-Fact + 中立第三方）的直接启发

1. **`Fact` 与 `Non-Fact` 天然对应不同的“干预深度上限”**：
   - **Fact（消解 Context Debt）**：适合落在 **D1（引用证据）→ D5（建议纠正）→ D6（确认后更新 Data Infra）**；空间轴上，`Misaligned + F` 适合 **L1（私信个体）**，`Aligned + F` 适合 **L2（边缘举手）** 或 **L3（公共群发，避免点名羞辱）**。
   - **Non-Fact（保留 Context Diversity / 中立第三方）**：一旦跨入 **D5（直接给单一推荐）**，AI 的“中立性（Neutrality）”就会被打破，甚至引发过早收敛或偏袒感；中立第三方天然应该停留在 **D1–D4**（补上下文 → 拆解问题与标准 → 铺开平行选项 → 呈现权衡/折中），把最终决策权（`Human decides`）留给人。
2. **SeeSawBot (CHI 2026) 直接验证了“中立第三方 + 跨私密/公共空间”的价值**：
   - 该论文在 8 周真实 Slack 团队部署中发现，参与者明确表达 *"it's better to hear a discrepancy from an unbiased perspective... rather than personal critique"*（从无立场的第三方听到分歧比同事当面批评更容易接受），将其总结为 **Social Buffer（社交缓冲）** 与 **Social Gateway（社交入口）**。
3. **动态切换而非固定人设（Muller 2022 CHA Framework & Shneiderman 2020）**：
   - 人类主动性与 AI 主动性并不是零和博弈（Shneiderman 2020 二维空间），同一套基础设施中的 Agent 应当随任务阶段和上下文状态在 `(Where, When, What)` 三维空间中**动态调节强度**，而非锁死在单一角色。

---

## 4. 关键参考文献索引（均已核验 DOI / 链接）

1. **Yeo, S., Zhang, T., Bateman, S., Hsieh, G., Kim, Y.-H., Perrault, S. T., et al. (2026).** *Group Conversational Agents: A Review of Designs that Support and Shape Group Interaction.* ACM. DOI: `10.1145/3800645.3812934`
2. **SeeSawBot (CHI 2026).** *SeeSawBot: An LLM-Driven Chatbot Mediating Across Private and Shared Slack Channels to Support Team Dynamics.* Proc. CHI 2026. DOI: `10.1145/3772318.3791880`
3. **Johnson, J. G., Huang, R., Nguyen, K. Q., Nam, J. Y., & Nebeling, M. (CHI 2026).** *"I Felt Bad After We Ignored Her": Understanding How Interface-Driven Social Prominence Shapes Group Discussions with GenAI.* Proc. CHI 2026. DOI: `10.1145/3772318.3791881`
4. **Yoo, S. (CHI EA 2026).** *Read the Room: Exploring When LLM Agents Should Participate in Everyday Mixed-Context Group Chats on Mobile Messaging Platforms.* CHI EA 2026. DOI: `10.1145/3772363.3798392`
5. **AI Teammates for Conflict Support (DIS 2026 Companion).** *AI Teammates for Conflict Support: A Taxonomy Refined through Design Fiction in Germany and Japan.* DIS 2026 Companion. DOI: `10.1145/3802974.3809459`
6. **Controlling AI Agent Participation in Group Conversations (IUI 2025).** *Controlling AI Agent Participation in Group Conversations: A Human-Centered Approach.* Proc. IUI 2025. DOI: `10.1145/3708359.3712089`
7. **Observe, Ask, Intervene (CHI 2025).** *Observe, Ask, Intervene: Designing AI Agents for More Inclusive Meetings.* Proc. CHI 2025. DOI: `10.1145/3706598.3713838`
8. **Zhang, S., Wang, H., & Yi, X. (2025).** *Exploring Collaboration Patterns and Strategies in Human-AI Co-creation through the Lens of Agency: A Scoping Review of the Top-tier HCI Literature.* arXiv:2507.06000.
9. **Cho, S., Zachry, M., & McDonald, D. W. (2025).** *A Framework for AI-Supported Mediation in Community-based Online Collaboration.* arXiv:2509.10015.
10. **Do, H. J., Kong, H.-K., Lee, J., & Bailey, B. P. (CSCW 2022).** *How Should the Agent Communicate to the Group? Communication Strategies of a Conversational Agent in Group Chat Discussions.* Proc. ACM Hum.-Comput. Interact., CSCW2. DOI: `10.1145/3555112`
11. **Muller, M. (2022).** *Extending a Human-AI Collaboration Framework with Dynamism and Sociality.* ACM. DOI: `10.1145/3533406.3533407` (integrating Parasuraman, Sheridan & Wickens 2000 & Shneiderman 2020)
12. **O'Neill, T., McNeese, N., Barron, A., & Schelble, B. (2022).** *Human–Autonomy Teaming: A Review and Analysis of the Empirical Literature.* Human Factors. DOI: `10.1177/0018720820960865`
13. **Bittner, E. A. C., Oeste-Reiß, S., & Leimeister, J. M. (HICSS 2019).** *Where is the Bot in our Team? Toward a Taxonomy of Design Option Combinations for Conversational Agents in Collaborative Work.* DOI: `10.24251/hicss.2019.035`
