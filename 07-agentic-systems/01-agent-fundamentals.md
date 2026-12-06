# 智能体基础（Agent Fundamentals）

智能体（Agents）是由 LLM 驱动的系统，它超越了单纯的“对话”模式，迈向“自主问题求解”。其定义已从简单的 ReAct 循环演进为内置“系统 2（System 2）”思考能力的**闭环推理系统（Closed-Loop Reasoning Systems）**：例如 Claude Opus 5.5 和 Fable 5.1 上带有力度调节旋钮（effort dial）的自适应思考、GPT-6 Astra 上的五个推理力度等级（low 到 max），以及 Gemini 3.8 Flash 上的思考等级设置。

## 目录

- [智能体公式](#the-agent-formula)
- [系统 1（LLM）与系统 2（推理模型）](#system-1-vs-system-2-thinking)
- [自主性等级（自主光谱）](#agency-levels)
- [核心组件](#core-components)
- [智能体生命周期](#the-agent-lifecycle)
- [面试题](#interview-questions)
- [参考文献](#references)

---

## 智能体公式 <a id="the-agent-formula"></a>

现代智能体的自主性通常表述为：
`智能体 (Agent) = 推理模型 (Reasoning Model) + 工具使用 (Tool Use) + 持久化记忆 (Persistent Memory) + 环境反馈 (Environment Feedback)`

**细微差别**：在 2023 年，智能体还只是聊天模型外层的“包装器（wrappers）”。如今，智能体正日益走向**原生集成（Integrated）**。前沿模型（Claude Opus 5.5、GPT-6 Astra、Gemini 3.8 Flash）通过强化学习后训练将“思考（Thinking）”过程内化到模型中，并将其交错嵌入到多次工具调用之间，从而使智能体循环更加稳定，更不易出现“卡死（stalling）”现象。

---

## 系统 1 与系统 2 思考 <a id="system-1-vs-system-2-thinking"></a>

架构一个智能体需要选择合适的“思考模式（Thinking Mode）”：

| 模式 | 认知类型 | 类比 | 当前技术栈（2026 年 11 月） |
|------|----------|------|-----------------------------|
| **系统 1（System 1）** | 快速、直觉式、反应式 | 条件反射 | `low` 思考模式下的 Claude Haiku 5.5 / GPT-6 Luna / Gemini 3.8 Flash |
| **系统 2（System 2）** | 缓慢、逻辑化、规划式 | 深思熟虑 | 高思考力度（high effort）的 Claude Opus 5.5 或 Fable 5.1 / 高力度及以上（high effort or above）的 GPT-6 Astra 或 GPT-6.1 Sol |

**设计模式**：将系统 1 模型用于“快速 UI 响应”和“路由（Routing）”，将系统 2 模型用于“决策关口（Decision Gates）”和“复杂规划（Complex Planning）”。

2026 年 10 月出现了第三种形态：**决策模型（decision models）**（有时也被称为“System One 模型”），它不再返回文本，而是直接返回带概率值的类型化答案（例如谓词判断、选项或评分），可通过托管 API（OpenAI 于 10 月 22 日正式发布 GA 的 Decisions API）、vLLM 和 SGLang 提供服务，也可通过 Ollama 在本地运行。它们非常适合用作路由器（routers）和关口（gates），因为其输出无需解析；但相关论文指出其输出的概率存在信心不足（underconfident）的问题，因此在信任这些概率之前，应先在自有标注流量上对阈值进行校准。[研究雷达，主题 16](../RESEARCH-RADAR.md#16-decision-models-typed-answers-with-probabilities) 涵盖了相关方案与失效模式。

**如今的界限是一个连续调节旋钮，而不再是切换模型。** 在最新的前沿模型上，思考能力已无法完全关闭：Opus 5.5 会拒绝禁用思考功能，Sonnet 5.5 的最低设置是 `between_tools`，而 GPT-6 Astra 根本没有 `none` 力度选项。你需要通过 effort 参数按次设置思考深度，这意味着 effort 已成为智能体配置的一部分，必须予以固定（pin）。默认行为会在你不察觉时发生漂移：Opus 5 默认使用 `high` 力度，而 Opus 5.5 默认改为了 `medium` 力度，因此未固定配置的迁移会悄悄改变系统的延迟与质量。

**运行框架（Harness）的默认值也会变动，甚至会直接替换底层模型本身。** OpenAI Agents SDK 0.20.0 将隐式默认模型设为 `gpt-5.6-luna`，Codex CLI 于 9 月 29 日将其默认模型切换为 GPT-6.1 Sol，而 Claude Code 在每个版本发布后的几天内便将默认 Opus 和 Sonnet 升级至 5.5 系列模型（并在 2026 年 10 月的 2.1.293 版本中将默认 Haiku 切换为 Haiku 5.5）。小模型切换同样会带来 API 变更：Haiku 5.5 不再支持 `temperature`、`top_p`、`top_k` 以及 assistant prefill（助手预填充），并且一旦 Prompt 超过 100,000 个 Token，整次请求将按 5 倍费率计费。请同时固定模型 ID 与 effort 参数，并在每次 SDK 或运行框架升级后重新运行 Eval 评测。

---

## 自主性等级 <a id="agency-levels"></a>

并非所有自主系统都能被称为“智能体”。我们按**自主性等级（Level of Agency）**将其划分如下：

1. **L0：脚本化链（Scripted Chains）**：固定执行序列（例如标准的 LangChain 链）。
2. **L1：工具启用型（Tool-Enabled）**：模型会选择工具，但不做规划。
3. **L2：ReAct 智能体（ReAct Agent）**：简单的“思考（Thought）-> 行动（Action）-> 观察（Observation）”循环。
4. **L3：自主规划器（Autonomous Planner）**：将目标拆解为子任务图（graph of sub-tasks）。
5. **L4：环境智能体（Ambient Agent）**：在后台持续运行，仅在必要时主动介入。

L4 在 2026 年 9 月正式成为一个独立的产品品类：OpenAI 的 dots（9 月 29 日发布）全天候运行在专属云端计算机上，并在空闲时仅执行只读研究任务；Meta 的 Muse 运行在专用云端虚拟机中；而微软的 Copilot Autopilot（内测预览版）则在客户租户内部拥有独立的身份、记忆体和计算环境。L4 阶段的核心架构设计问题已从“它能否完成任务”转向了多租户隔离（tenancy）、智能体身份（agent identity）、审批策略（approval policy）以及计费机制（billing）。

---

## 核心组件 <a id="core-components"></a>

### 1. 推理模型（执行大脑 / The Executive）
智能体的 CPU，负责决定“通往成功的路径（Path to Success）”。

### 2. 工具（执行肢体 / The Limbs）
允许智能体影响外部世界的接口（如 API、浏览器、数据库）。
> [!Note]
> **模型上下文协议（Model Context Protocol, MCP）**现已成为工具互操作性的行业标准，获得了 Anthropic、OpenAI、Google、Microsoft 和 AWS 的广泛采用。其治理权已于 2025 年 12 月移交至 Linux 基金会的 Agentic AI 基金会（Agentic AI Foundation）；该基金会自 2026 年 8 月起还同时托管了智能体间通信协议 A2A。

### 3. 记忆（经验系统 / The Experience）
- **短期记忆（Short-term）**：上下文窗口（Context Window，即 KV Cache）。
- **长期记忆（Long-term）**：向量数据库（Vector DBs）、持久化状态存储（如 Mem0），或基于文件的记忆系统（如 Letta 基于 Git 的 MemFS、Claude 的 memory 工具）。

---

## 智能体生命周期 <a id="the-agent-lifecycle"></a>

1. **接收（Intake）**：接收用户目标。
2. **拆解（Decomposition）**：将目标分解为子步骤。
3. **执行（Execution）**：调用工具并处理返回结果。
4. **反思（Reflection）**：评估当前观察结果（observation）是否使智能体更接近目标。
5. **完成（Completion）**：为用户综合生成最终成果与验证依据。

---

## 面试题 <a id="interview-questions"></a>

### 问：为什么“推理模型”（如 Claude Opus 5.5 或 GPT-6 Astra）比标准 LLM 更适合构建智能体？

**高分回答：**
标准 LLM（系统 1）基于模式匹配来预测*下一个 Token*。当工具调用出现错误时，它们往往会编造一个看似合理的修复方案（幻觉），而不是承认失败。推理模型在推理阶段使用**思维链（Chain-of-Thought, CoT）**，且当前这一代模型不仅会在第一次调用前思考，还会在多次工具调用之间进行思考。对于智能体而言，这意味着更高的**路径可靠性（Path Reliability）**：模型在决定下一步行动之前会先对失败原因进行推理，从而不太可能陷入死循环或反复重试同一个必然失败的操作。不过，它并不能替代运行框架（Harness）的防护机制。推理模型仍然可能发生循环，因此无论如何，运行框架都必须保留重复检测器（repetition detectors）与预算限制（参见[循环工程（Loop Engineering）](12-loop-engineering.md)）。

### 问：如何在长周期运行任务中防止“智能体漂移（Agentic Drift）”？

**高分回答：**
当执行多个子步骤使智能体偏离初始目标过远、以致丢失原始上下文时，就会发生智能体漂移。标准解决方案是**目标锚定（Goal Anchoring）**：将“原始目标（Original Objective）”作为一条固定的系统消息（pinned system message）保留在上下文中，并使用一个**辅助观察者模型（Secondary Observer Model）**（更小、更便宜的模型）对照原始目标对智能体的每一步行动进行评分。一旦评分低于设定阈值，就强制智能体从根节点重新规划（re-plan）。

---

## 参考文献 <a id="references"></a>
- Kahneman, D. 《思考，快与慢》（*Thinking, Fast and Slow*，2011），系统 1 / 系统 2 框架的理论来源
- OpenAI. 《Learning to Reason with LLMs》（2024）
- DeepSeek-AI. 《DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning》（2025）

---

*下一节：[推理循环：ReAct 与更进一步](02-reasoning-loops-react-and-beyond.md)*
