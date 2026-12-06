# 多智能体编排

复杂系统很少由单个智能体（Agent）构成，它们通常是由多个专业化智能体组成的团队。编排技术已经从早期的“盲目管理者（Blind Managers）”演进为由 A2A 等互操作协议赋能的**分层监督者（Hierarchical Supervisors）**、**动态蜂群（Dynamic Swarms）**以及**跨厂商智能体网络（Cross-Vendor Agent Networks）**。Gartner 在 2025 年 8 月预测，到 2026 年底，40% 的企业级应用将内置面向特定任务的 AI 智能体，而这一比例在 2025 年还不到 5%。

## 目录

- [为什么需要多智能体？](#why-multi-agent)
- [监督者模式（分层架构）](#the-supervisor-pattern-hierarchical)
- [Swarms（OpenAI 模式）](#swarms-the-openai-pattern)
- [流水线模式（工作流即代码）](#the-pipeline-pattern-workflows-as-code)
- [基于图的编排（2026 年主流模式）](#graph-based-orchestration-2026-dominant-pattern)
- [基于 A2A 的跨厂商智能体编排](#cross-vendor-agent-orchestration-via-a2a)
- [2026 年多智能体框架格局](#the-2026-framework-landscape-for-multi-agent)
- [智能体团队中的状态管理](#state-management)
- [点对点（P2P）辩论](#peer-to-peer-p2p-debate)
- [面试高频问题](#interview-questions)
- [参考资料](#references)

---

## 为什么需要多智能体？ <a id="why-multi-agent"></a>

一个挂载了 50 个工具的单一智能体会面临**认知过载（Cognitive Load）**。
1. **专业化（Specialization）**：“代码智能体（Code Agent）”可以使用针对 Python 优化的模型，而“搜索智能体（Search Agent）”则可以使用针对 RAG 优化的模型。
2. **并行化（Parallelism）**：多个智能体可以同时处理相互独立的子任务。
3. **解耦评测（Decoupled Evaluation）**：你可以将“写作智能体（Writer Agent）”与“研究智能体（Researcher Agent）”分开进行独立评测。

---

## 监督者模式（分层架构） <a id="the-supervisor-pattern-hierarchical"></a>

截至 2026 年最为常见的企业级模式。

- **监督者（Supervisor）**：采用高推理能力模型（如 Claude Opus 5.5 或 Fable 5.1、GPT-6 Astra 或 GPT-6.1 Sol），负责拆解用户的 Prompt 并将其委派给各执行者。
- **执行者（Workers）**：采用响应快、成本效益高的模型（如 Claude Sonnet 5.5 或 Haiku 5.5、GPT-6 Luna 或 GPT-6.1 Terra、Gemini 3.8 Flash）来具体执行任务。
- **审阅者（Reviewer）**：一个独立的智能体，负责对照监督者的原始计划来校验汇总后的输出成果。

**架构实现**：LangGraph 仍然是实现这类状态感知分层循环（state-aware hierarchical loops）的主流框架。截至 2026 年，Claude Agent SDK、Google ADK 和 Microsoft Agent Framework 也均原生支持该模式。

**在为分层架构付费前，请重新核算模型梯队的价差。** 过去“用昂贵监督者调度廉价执行者”的价格差已经收窄：Claude Sonnet 5.5、GPT-6 Sol 和 GPT-6.1 Sol 的官方定价均为每百万 Token \$2/\$10，而 Opus 5.5 也已降至 \$4/\$20，且 Anthropic 自己发布的（厂商报告）智能体评测（agentic evals）显示 Sonnet 5.5 与 Opus 5.5 的得分仅相差几分。如果执行者层级的模型能力几乎相当且价格仅便宜 2 倍，那么监督者树的协调开销所花费的成本可能反而高于它节省的成本。10 月底端梯度的价差再次拉开：Claude Haiku 5.5 对不超过 100K Token 的 Prompt 定价为 \$0.10/\$0.50（超过该长度后整个请求按 5 倍计费），GPT-6.1 Terra 定价为 \$1/\$5，因此窄范围、短上下文的执行者任务再次变得廉价，而长上下文的执行者则可能触及价格悬崖（price cliff）。请在每一代模型更新时重新运行路由评测（routing eval）。

**监督者本身如今也已产品化。** 编程产品和托管运行时（managed runtimes）已经开始直接为你内置协调器（coordinator）：Cursor 的 Projects beta（2026 年 9 月 10 日发布）由一个协调器智能体规划任务，并按需委派给任意数量的并行子智能体（subagents），Cursor 报告称（厂商内部使用数据）使用 Projects 的新用户合并的 PR 数量增加了 30%；OpenAI 的 Agents API 通过 `max_concurrent_subagents`（默认值为 6）限制扇出（fan-out）并发度；Claude Managed Agents 则在多智能体名录（roster）中新增了 `advisor` 角色条目，主线程可在回合中途（mid-turn）向其咨询。平台级的并发上限正是监督者模式一直急需的预算控制手段，因此请结合业务主动设置该值，而不是直接沿用默认配置。

---

## Swarms（OpenAI 模式） <a id="swarms-the-openai-pattern"></a>

由 OpenAI 在 2024 年末发布的实验性 Swarm 库推广开来，并延续至 OpenAI Agents SDK 中的 **Swarms** 模式，其核心聚焦于“**移交（Handoffs）**”。

- 一个智能体将当前对话“移交（Hand off）”给另一个智能体。
- **核心概念**：`Handoff(TargetAgent)`。
- **优势**：消除了中心化“管理者（Manager）”的瓶颈，对话能够在各专业实体之间自然流转。

---

## 流水线模式（工作流即代码） <a id="the-pipeline-pattern-workflows-as-code"></a>

流水线（Pipeline）模式通过代码固化执行阶段，并由智能体填充每个阶段的具体执行：第 1 阶段收集信息，第 2 阶段起草内容，第 3 阶段进行校验，各阶段之间传递结构化结果并设置显式检查点（checkpoints）。模型决定每个阶段*如何*执行；代码则决定运行*哪些*阶段以及以何种顺序运行。

其中最关键的区别在于**由谁掌握控制流（control flow）**：

| 方案 | 控制流归属 | 优势 | 劣势 | 生产级示例（2026） |
|------|-----------|------|------|---------------------|
| **工作流即代码（Workflow as code）** | 你的程序代码 | 阶段具有确定性、可审计、可测试；可在固定节点设置人工检查点 | 当任务形态多变时显得僵化 | GitHub Copilot 动态工作流（10 月 1 日开启公测）：支持顺序或并行阶段、阶段间传递结构化结果、子智能体互相校验，以及暂停等待人工审阅 |
| **模型驱动委派（Model-driven delegation）** | 协调器模型 | 能够适应事前无法预知形态的任务 | 较难限制成本上限且难以审计 | GitHub 的 `/fleet`、Cursor Projects |
| **带质量门控的级联（Cascade with a quality gate）** | 代码控制，配合模型评分门控 | 先由廉价模型生成初稿；仅在未通过门控时才升级至更强模型 | 门控校准（Gate calibration）成为最关键的环节 | GitHub Copilot Fusion 的 Cascade 工作流（10 月 28 日正式发布 GA，由 9 月 30 日的 HydraFusion 研究预览版演进而来） |

当阶段已知且审计追踪（audit trail）至关重要时，使用工作流即代码；当阶段未知时，使用模型驱动委派；而当大多数输入都较为简单时，可在上述任一方案前端叠加级联（Cascade）机制。

---

## 基于图的编排（2026 年主流模式） <a id="graph-based-orchestration-2026-dominant-pattern"></a>

2026 年的架构演进趋势已经决定性地转向**基于图的编排（Graph-Based Orchestration）**，即将智能体工作流建模为带有强类型状态（typed state）的有向图。

### 图编排为何胜出

- **显式控制流（Explicit control flow）**：节点代表智能体或函数；边（edges）定义了状态转移，包括条件分支与循环
- **可视化（Visualizable）**：团队可以将工作流作为图表进行直观检查与调试
- **状态感知（State-aware）**：强类型状态对象在图中流转，从而支持检查点保存（checkpointing）与断点恢复（resumption）

### 框架支持情况

| 框架 | 图模型 | 核心差异点 |
|------|--------|-----------|
| **LangGraph**（约 44.3k stars） | 带强类型状态的命令式有向无环图（Imperative DAG） | 最成熟，社区生态最广泛 |
| **Google ADK**（约 22.1k stars） | 内置 A2A 支持的图工作流（2.x） | 原生深度集成 Google Cloud；ADK TypeScript 2.0 已弃用 Sequential、Parallel 和 Loop 智能体，全面转向图编排 |
| **Microsoft Agent Framework** | 工作流图（顺序、并发、移交） | 统一支持 .NET 与 Python，具备企业级治理能力 |
| **Claude Agent SDK** | 基于监督者的分层树状结构 | 内置工具（bash、editor），达到生产就绪级别 |

### Paperclip 模式（大规模分层智能体）

2026 年一个值得关注的新进展是 **Paperclip**（2026 年 3 月发布后三周内即获得 44,900 个 GitHub stars）。它采用了一种分层模型：由一个 CEO 智能体接收顶层目标，对其进行拆解，然后委派给多个管理者智能体（manager agents），再由管理者派生并协调执行者智能体（worker agents）。该模式展示了深度分层的多智能体树状结构如何应对复杂的现实世界任务。

---

## 基于 A2A 的跨厂商智能体编排 <a id="cross-vendor-agent-orchestration-via-a2a"></a>

**智能体间协议（Agent-to-Agent, A2A）**（参见[工具使用与 MCP](03-tool-use-and-mcp.md#agent-to-agent-protocol-a2a)）催生了一种全新的多智能体模式：**跨厂商编排（Cross-Vendor Orchestration）**。在 A2A 出现之前，多智能体系统要求所有智能体必须共享同一套框架和运行时；而现在：

1. **智能体发现（Agent Discovery）**：编排器通过各专业智能体的 **Agent Cards**（托管在 `/.well-known/agent-card.json` 的描述其能力的 JSON 元数据）发现目标智能体
2. **任务委派（Task Delegation）**：编排器发送一条消息（通过 JSON-RPC、gRPC 或 REST `POST /message:send` 调用 `SendMessage`），远程智能体自行决定是直接作答还是开启一个异步任务
3. **异步进度追踪（Async Progress）**：远程智能体持续流式回传状态更新；与此同时，编排器可以并行地向其他智能体委派任务
4. **结果汇聚（Result Collection）**：最终产物（artifacts）返回并整合进编排器的状态中

**生产案例**：在一个采购系统中，编排器（LangGraph）将合规检查委派给一个专业智能体（Google ADK），将库存查询交由一个通过 MCP 连接的工具处理，并将合同生成交给一个 CrewAI 团队（crew）完成——各方分别通过 A2A 和 MCP 协议进行通信。

**当多个客户端同时操控同一个远程任务时**，更新丢失（lost updates）会成为主要的故障模式。尚未发布的 A2A v1.1 草案新增了一个单调递增的 `Task.generation` 字段，使客户端能够检测遗漏的事件并执行比较并交换（compare-and-set，即 `if_generation_match`，若版本号过期则会返回 HTTP 412 拒绝）。在该版本正式发布之前，请务必通过单一所有者（single owner）来串行化所有操控请求。目前最新的正式规范版本为 A2A v1.0.1（2026 年 5 月 28 日发布）；A2A 已于 2026 年 8 月正式加入 Agentic AI Foundation。

---

## 2026 年多智能体框架格局 <a id="the-2026-framework-landscape-for-multi-agent"></a>

如今每家主流 AI 实验室都推出了自己的智能体框架。截至 2026 年 11 月初的多智能体编排框架格局如下（版本号截至 11 月 6 日，star 数量截至 11 月 2 日）：

| 框架 | 提供方 | 多智能体模型 | 状态 |
|------|--------|-------------|------|
| **LangGraph** | LangChain | 基于图编排，灵活性最高 | 生产就绪；LangGraph 1.2.20（约 44.3k stars） |
| **Claude Agent SDK** | Anthropic | 带内置工具的监督者树（Supervisor trees） | 正式版 GA（Python + TypeScript） |
| **Google ADK** | Google | 原生支持 A2A 的图工作流 | Python 2.13.0、TypeScript 2.4.0、Go 2.7.1、Java 1.14.0（Go 2.7.0 修改了遥测与调用次数限制的默认值；参见[应对框架快速迭代](../09-frameworks-and-tools/12-navigating-framework-churn.md)） |
| **Microsoft Agent Framework** | Microsoft | 工作流 + 群聊模式，支持 A2A 与 MCP 互操作 | 2026 年 4 月 2 日正式发布 GA；Python 1.24.0、.NET 1.27.0；AutoGen 已进入维护模式 |
| **OpenAI Agents SDK** | OpenAI | 带护栏（Guardrails）的基于移交（Handoff）的蜂群模式 | Python 0.24.0、TypeScript 0.21.0（约 30.4k stars）；仍处于 1.0 之前的版本 |
| **CrewAI** | CrewAI Inc. | 基于角色团队（Role-based crews）与 Flows | 1.15.35（约 60.4k stars；厂商宣称覆盖 60% 以上的财富 500 强企业） |
| **Smolagents** | HuggingFace | 轻量级、开源 | 1.26.0（2026 年 5 月 29 日）；此后未再发布新版本 |

**核心趋势**：没有任何单一框架能在所有四种多智能体模式（监督者、蜂群、流水线、辩论）中都做到尽善尽美。团队正越来越多地组合使用不同框架——例如用 LangGraph 处理复杂编排，用 CrewAI 面向业务用户构建自动化流程。另一大趋势是托管运行时（Managed Runtime）：OpenAI 的 Agents API（公测版）、Claude Managed Agents（测试版）以及 Amazon Bedrock Managed Agents（公开预览版）直接托管运行骨架（harness）本身，这将“自建还是租用（build-versus-rent）”的架构决策向上推高了一层（参见[持久化执行](11-durable-execution.md)）。截至 2026 年 11 月初，上述三者均尚未达到正式版（GA），因此在租用前请仔细核查其测试版条款（API 稳定性、数据留存策略、数据驻留地）；AWS 自己的 AgentCore 托管运行骨架是目前唯一的例外，已于 2026 年 6 月 17 日正式发布 GA。

---

## 状态管理 <a id="state-management"></a>

多智能体系统中最大的挑战在于**共享黑板（Shared Blackboard）**的管理。

1. **局部状态（Local State）**：仅对特定单个智能体可见的上下文。
2. **全局状态（Global State）**：对所有智能体可见的共享内存（例如最终文稿）。
3. **写冲突（Write Conflicts）**：当两个智能体同时尝试修改同一份全局状态时发生。
   - **最佳实践**：采用**事务型移交（Transactional Handoffs）**。只有当智能体“持有”锁时，才允许写入全局状态。在锁粒度过粗的场景下，应采用乐观并发控制（Optimistic Concurrency）：为状态附加版本号，并拒绝基于过期版本的写入——这与 A2A v1.1 应用于远程任务的比较并交换（compare-and-set）思路完全一致。

---

## 点对点（P2P）辩论 <a id="peer-to-peer-p2p-debate"></a>

对于高准确率要求的任务（如法律或医疗领域），我们会采用**智能体辩论（Agentic Debate）**。
- **智能体 A**：提出一个初步答案。
- **智能体 B**：尝试找出智能体 A 答案中的漏洞或缺陷。
- **智能体 A**：根据智能体 B 的批评意见对答案进行修正和完善。
- **结果**：收敛出一个比任何单一智能体所能生成的质量都更高的结果。

**审阅者（Critic）应使用不同系列的模型家族。** 同源模型家族的审阅者往往存在相同的盲区。GitHub 的 HydraFusion“批评（critique）”模式（2026 年 9 月 30 日研究预览版）便内置了这一机制：由来自不同模型家族的审阅者审查初稿，随后由起草者进行一次修订。该功能已于 10 月 28 日随 **Copilot Fusion** 正式发布（GA），其 Critique 工作流包含“单一模型起草 -> 只读审阅者评审 -> 原模型修订”三个步骤（与提供 Standard、High 或 Max 推理档位的 Single 和 Cascade 工作流并列）。将交互上限严格限制为一次修订是另一半关键经验；无休止的开放式辩论本质上只是两个智能体在无意义地刷循环（loopmaxxing）。

---

## 面试高频问题 <a id="interview-questions"></a>

### 问：“监督者（Supervisor）”多智能体架构的主要失效模式有哪些？

**高分回答：**
最主要的失效模式是**拆解失败（Decomposition Failure）**。如果监督者智能体将任务拆解为逻辑不一致或存在隐式依赖的子任务，执行者最终只会针对*错误的问题*给出正确的答案。标准的修复方案是**迭代规划（Iterative Planning）**：在执行者正式开始执行之前，监督者必须先从各执行者处获得“子任务可行性确认”。另一种常见失效模式是**上下文稀释（Context Dilution）**，即全局状态中充斥了过多执行者产生的冗余日志，导致监督者迷失对“全局图景（Big Picture）”的把控。

### 问：如何在“链式序列（Sequence of Chains）”和“多智能体图（Multi-Agent Graph）”之间做选型？

**高分回答：**
当任务是线性且具备确定性时（例如：提取 -> 翻译 -> 摘要），我会采用**链式序列**。当任务是**非线性（Non-Linear）**或需要**条件循环（Conditional Loops）**时，我会使用**多智能体图**（例如 LangGraph）。举例来说，如果“翻译”步骤可能失败并需要退回到“提取”步骤以获取更多上下文，静态链条会直接中断，而图编排则可以通过路由回溯到前置节点实现自我纠正。

### 问：何时应当使用 A2A 进行多智能体编排，何时又应将所有智能体保留在单一框架内？

**高分回答：**
当团队拥有全部智能体的控制权、它们共享同一个运行时，且智能体之间的低延迟调用至关重要时，我会将所有智能体保留在单一框架内。而当需要跨越**组织边界或厂商边界**时——例如我的编排器需要委派任务给另一个团队维护的合规智能体，或者需要集成第三方专业智能体（如法务审查服务）时——我会引入 A2A。A2A 会带来一定的 HTTP 通信开销，但它提供了**厂商中立性（vendor neutrality）**、**独立扩缩容能力（independent scaling）**，以及基于 Agent Cards 的**能力发现机制（capability discovery）**。经验法则是：同一团队用同一框架；跨团队或跨厂商则用 A2A。

### 问：何时用代码定义多智能体工作流，何时让协调器模型自行委派任务？

**高分回答：**
这取决于在任务开始之前是否已经明确工作的形态。如果各个阶段是已知的（收集、起草、校验、审批），我会用代码来编写工作流：各阶段按固定顺序执行、传递结构化结果，并在人工检查点暂停，从而让成本可控且每次运行都可审计。GitHub 的动态工作流正是这一模式的产品化体现。如果任务的形态只有在执行过程中才能逐步探明（例如大型重构、开放式研究），我会交给协调器模型去自主委派（如 Cursor Projects 或 GitHub 的 `/fleet`），同时从外部对其加以约束：设置子智能体并发上限、限定扇出的总预算，并配备一个独立于协调器之外的校验器。在实践中，我通常将两者结合：外层采用代码定义的流水线，而其中的“具体执行”阶段则是一个模型驱动的协调器，从而让自适应能力仅发挥在真正需要的地方，其余环节则保持确定性。

---

## 参考资料 <a id="references"></a>
- Significant Gravitas. "AutoGPT"（开源项目，2023）
- Li 等人. "CAMEL: Communicative Agents for 'Mind' Exploration of Large Language Model Society" (2023). https://arxiv.org/abs/2303.17760
- OpenAI. "Swarm"（实验性库，2024），后由 OpenAI Agents SDK（2025）继任
- A2A Project. "Agent2Agent Protocol Specification v1.0.1" (2026). https://github.com/a2aproject/A2A
- Gartner. "Gartner Predicts 40% of Enterprise Apps Will Feature Task-Specific AI Agents by 2026, Up from Less Than 5% in 2025"（新闻稿，2025 年 8 月 26 日）. https://www.gartner.com/en/newsroom/press-releases/2025-08-26-gartner-predicts-40-percent-of-enterprise-apps-will-feature-task-specific-ai-agents-by-2026-up-from-less-than-5-percent-in-2025
- Andrew Ng（吴恩达）. "Agentic Design Patterns"（The Batch，2024）
- GitHub Changelog. "Dynamic workflows in Copilot CLI and the Copilot app"（2026 年 10 月 1 日）. https://github.blog/changelog/2026-10-01-dynamic-workflows-in-copilot-cli-and-the-copilot-app

---

*下一章：[智能体记忆与状态](05-agent-memory-and-state.md)*
