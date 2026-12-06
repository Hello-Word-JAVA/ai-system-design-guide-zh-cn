# 规划与分解

规划（Planning）是让智能体在不“跑偏”的情况下解决多阶段问题的“系统 2（System 2）”组件。生产级智能体已经从简单的“思维链（Chain-of-Thought）”演进到**递归分解（Recursive Decomposition）**与**树搜索（Tree Search）**，并由原生推理模型（Claude Opus 5.5 与 Fable 5.1、GPT-6 Astra 与 GPT-6.1 Sol）按照你设定的推理投入等级（effort level）在内部完成繁重的规划工作。

## 目录

- [规划谱系](#the-planning-spectrum)
- [静态规划与动态规划](#static-vs-dynamic-planning)
- [先澄清再分解](#clarify-before-you-decompose)
- [思维链（CoT）与推理模型](#cot-and-reasoning-models)
- [递归任务分解](#recursive-task-decomposition)
- [用于智能体路径的树搜索（MCTS）](#tree-search-mcts)
- [面试真题](#interview-questions)
- [参考资料](#references)

---

## 规划谱系 <a id="the-planning-spectrum"></a>

| 方法 | 策略 | 复杂度 | 最适用场景 |
|------|------|--------|------------|
| **线性规划（Linear）** | 每次只推进一个步骤 | 低 | 简单工具调用 |
| **分支规划（Branching）** | If-Then-Else 条件逻辑 | 中 | 条件分支流程 |
| **分层规划（Hierarchical）** | 主计划 -> 子计划 | 高 | 软件工程 |
| **基于搜索的规划（Search-Based）** | 在内部尝试多条路径 | 极高 | 科学研究 |

---

## 静态规划与动态规划 <a id="static-vs-dynamic-planning"></a>

### 静态规划（Plan-and-Solve，先规划后执行）
智能体一次性编写一个包含 10 个步骤的计划，并严格按其执行。
- **优点**：性能高，易于并行化。
- **缺点**：脆弱。如果第 2 步失败，第 3 到第 10 步就会全部失效。

### 动态规划（Adaptive，自适应规划）
智能体先编写一个计划，但在每次工具调用后都会**重新评估（Re-evaluate）**。
- **最佳实践**：使用**检查点规划（Checkpointed Planning）**。强制智能体在每个主要子目标完成后将进度“提交（Commit）”到状态存储中，以便在计划失败时能够恢复并执行“回溯（Backtracking）”。

---

## 先澄清再分解 <a id="clarify-before-you-decompose"></a>

代价最高的规划错误就是去分解一个错误的目标，而 2026 年的测评数据显示智能体很少主动提问。在 Sierra 的 hyper-tau-bench（2026 年 9 月）基准测试中，开发者智能体必须从业务记录和客户访谈中还原需求，然后再构建一个客服智能体；结果 Claude Opus 5 在 Claude Code 中独立工作时仅通过了 23.9% 的留出测试（held-out tests），而同一级别的模型在与拥有深度上下文的工程师搭档时通过率达到了 82.2%。在约 1,700 个可用的银行文件中，开发者智能体打开的文件数不足 80 个，且当客户单方面掌握着 20 到 25 项需求时，智能体最多只问了 4 个客户问题。一句架构建议就让电信场景的得分从 31% 翻倍至 67%。OSWorld 2.0 的失败分析也指出了桌面智能体存在同样的短板：信息缺失，因为智能体很少主动请求澄清。

设计启示：

- **将需求获取设为一个拥有独立预算的显式规划步骤**，而不是让模型自行决定是否跳过。
- **仅在答案会改变计划的地方提问。** OpenAI 将 Codex 中的 GPT-6 Astra 描述为：只针对关键决策提出聚焦的问题，同时继续推进不依赖该答案的工作。这正是正确的交互形态：在每个关键分叉处提一个阻塞性问题，而不是扔出一整份问卷。
- **提前注入架构提示。** 如果人类已经知道正确的架构形态，在规划 Prompt 中写上一句话，比让智能体花再多精力去探索都要划算得多。

---

## CoT 与推理模型 <a id="cot-and-reasoning-models"></a>

模型内部的“思考（Thinking）”窗口（推理时扩展，Inference scaling）充当了**隐藏规划器（Hidden Planner）**。
- 我们不再使用一个独立的“规划器 LLM（Planner LLM）”，而是使用推理模型（Claude Opus 5.5、GPT-6 Astra）来生成一份“心智草稿（Mental Draft）”。
- 这份草稿会被翻译成一个**任务 DAG（有向无环图，Directed Acyclic Graph）**，交由编排器（Orchestrator）执行。
- **推理投入度（Effort）就是规划预算。** 在同一个模型上，用高投入度运行规划调用，用低投入度运行执行步骤，而不是切换模型。务必显式固定 effort 参数：不同版本之间的默认值会发生变化（Opus 5.5 默认为 `medium`，而 Opus 5 默认为 `high`）。

---

## 递归任务分解 <a id="recursive-task-decomposition"></a>

对于庞大复杂的任务（例如“构建一个全栈应用”），我们采用**子智能体派生（Sub-Agent Spawning）**。
1. **主智能体（Master Agent）**：将“项目（Project）”分解为“前端（Frontend）”、“后端（Backend）”和“数据库（DB）”。
2. **子智能体（Sub-Agents）**：每个子智能体接收一个“子目标（Sub-Goal）”，并执行各自的分解。
3. **汇总整合（Consolidation）**：主智能体合并各子智能体的结果。

**关键细节**：每个子智能体只被赋予**最小上下文（Minimal Context）**（仅包含它需要的信息），以防止 Token 膨胀和幻觉。

**在平台层而不是 Prompt 中限制扇出（Fan-out）规模。** 如今的协调器产品已开始大规模派生子智能体（Cursor 的 Projects beta 会根据计划需要委派任意数量的并行子智能体），因此上限必须设置在模型外部：OpenAI 的 Agents API 暴露了 `max_concurrent_subagents` 参数（默认值为 6），而整个任务树的总预算则应该配置在网关（Gateway）层。

---

## 树搜索（MCTS） <a id="tree-search-mcts"></a>

对于高风险决策，我们在智能体循环内部使用**蒙特卡洛树搜索（Monte Carlo Tree Search, MCTS）**。
- 智能体“模拟（Simulate）” 10 种可能的工具调用。
- 由一个**奖励模型（Reward Model）**（或独立的 LLM Prompt）为每次模拟打分。
- 智能体沿着奖励最高的那条路径继续推进。

---

## 面试真题 <a id="interview-questions"></a>

### 问：在任务分解过程中，如何防止智能体陷入“无限递归（Infinite Recursion）”？

**高分回答：**
我们会实施**分解深度限制（Decomposition Depth Limits）**（通常为 3 层）和**粒度检查（Granularity Checks）**。在派生子智能体之前，我们会询问监督者（Supervisor）模型：“这个任务是否已经小到可以通过单次工具调用解决？”如果是，就直接执行；如果否，才继续分解。我们还会使用一个**全局控制器（Global Controller）**来追踪“智能体总数（Agent Count）”，以防止出现可能耗尽 API 预算的递归炸弹（Fork Bomb）。在托管运行时上，我会配置平台自身的并发上限（例如 OpenAI Agents API 中的 `max_concurrent_subagents`）以及会话消费上限（Claude Managed Agents 会在达到上限时以 `budget_reached` 暂停），因为一个模型可以通过自说自话绕过去的限制，根本算不上真正的限制。

### 问：为什么“计划修订（Plan Revision）”往往比“计划生成（Plan Generation）”更昂贵？

**高分回答：**
计划生成是一个“全新开始（Fresh Start）”。而计划修订需要**上下文重新评估（Context Re-evaluation）**：模型必须理解*已经完成了什么*、*上一步为什么失败*，以及如何在不破坏先前成果的前提下修复问题。这需要高得多的“推理密度（Reasoning Density）”。在生产环境中，我们在**修订（Revision）**步骤上投入的成本会高于初始计划：要么使用更强的模型（例如 Claude Opus 5.5 或 GPT-6 Astra），要么——如今更常见的做法是——在同一个模型上提高 effort 设置，这样既能保留原有上下文与缓存（Cache），又能换取更充分的思考深度。

---

## 参考资料 <a id="references"></a>
- Silver 等人，《Mastering the game of Go with deep neural networks and tree search》（Nature，2016），将 MCTS 与学习价值搜索（learned-value search）结合并应用于 LLM 智能体的起源。
- Wang 等人，《Self-Consistency Improves Chain of Thought Reasoning in Language Models》（2022）。https://arxiv.org/abs/2203.11171
- LangGraph，《Multi-Agent Planning Patterns》（2025）
- Sierra，《hyper-tau-bench: evaluating agents that build agents》（2026 年 9 月）。https://sierra.ai/blog/hyper-t-bench-evaluating-agents-that-build-agents

---

*下一篇：[错误处理与恢复](07-error-handling-and-recovery.md)*
