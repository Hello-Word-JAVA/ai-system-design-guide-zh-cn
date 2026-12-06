# LangGraph 编排

LangGraph 是构建有状态（Stateful）多智能体系统的**事实标准**。它于 2025 年 10 月发布 v1.0，目前已迭代至 1.2.20 版本（2026 年 11 月 5 日，继 10 月发布七个补丁版本之后）；LangGraph 0.4 将持续处于维护模式直至 2026 年 12 月。与简单的链式调用（Chains）不同，LangGraph 支持**循环（Cycles）**、**状态持久化（State Persistence）**以及**人机协同（Human-in-the-Loop，HITL）**干预。

采用率的高低取决于你查看哪项指标。在 GitHub Star 数方面，CrewAI 依然领先（截至 2026 年 11 月 2 日，约为 60.4K，而 `langchain-ai/langgraph` 约为 44.3K）。在下载量方面，LangGraph 则领先一个数量级：截至 11 月 1 日的 30 天内，PyPI 下载量约为 4,480 万次，而 `crewai` 约为 240 万次；此外，`@langchain/langgraph` 在 10 月的 npm 下载量约为 1,400 万次。Star 数衡量的是关注度；下载量衡量的则是实际依赖程度（尽管会受到 CI 构建和传递依赖安装的影响而偏高）。请根据你要论证的观点引用对应的指标。

## 目录

- [图的设计哲学](#the-graph-philosophy)
- [有环与无环工作流](#cyclic-vs-acyclic)
- [LangGraph 中的状态管理](#state-management)
- [持久化与检查点机制](#persistence-and-checkpointing)
- [多智能体编排模式](#multi-agent-patterns)
- [面试高频问题](#interview-questions)
- [参考资料](#references)

---

## 图的设计哲学 <a id="the-graph-philosophy"></a>

2023 年，智能体还是“黑盒（Black Boxes）”。
如今，智能体则是**图（Graphs）**。
一张图由以下部分组成：
- **节点（Nodes）**：Python 函数（可以是 LLM、工具或数据处理逻辑）。
- **边（Edges）**：节点之间的流转路径。
- **条件边（Conditional Edges）**：根据当前**状态（State）**决定流转路径的分支逻辑。

---

## 有环与无环工作流 <a id="cyclic-vs-acyclic"></a>

标准 LangChain 是**无环的（Acyclic）**（即顺序执行）。
而 LangGraph 是**有环的（Cyclic）**。
- **循环的威力**：智能体可以尝试调用某个工具，在看到报错信息后**回环（Cycle back）**到“思考（Thinking）”节点重新尝试。这正是 **ReAct** 模式的基石。

---

## LangGraph 中的状态管理 <a id="state-management"></a>

**状态模式（State Schema）**是整张图的“大脑”。
```python
class GraphState(TypedDict):
    messages: Annotated[list[AnyMessage], add_messages]
    plan: list[str]
    is_secure: bool
```
**细节解析**：将 `Annotated` 与 `add_messages` 配合使用，可以让图向历史记录**追加（Append）**消息而非直接覆盖，从而完整保留推理轨迹（Reasoning Trajectory）。

---

## 持久化与检查点机制 <a id="persistence-and-checkpointing"></a>

当前的 LangGraph 采用**基于线程的持久化（Thread-based Persistence）**。
- **核心概念**：每个会话都有一个 `thread_id`，检查点器（Checkpointer，支持 Postgres、SQLite、Redis，或用于测试的内存存储）会在每个超级步（Super-step）之后保存状态。
- **核心优势**：即便用户在 2 天后才回来，智能体也能精准记住它在多步工作流中所处的具体位置。
- **中断（Interrupts）**：`interrupt()` 可以暂停某个节点以等待人工审批，并在之后从检查点恢复执行，这正是无需轮询即可实现持久化人机协同的工作方式。
- **时间旅行（Time-Travel）**：开发者可以从先前的某个历史状态“重新运行（re-run）”特定线程，从而调试故障。
- **检查点存储是一个可调参数，且默认值会变化**：LangGraph 1.2.18（2026 年 10 月 26 日）将 `DeltaChannel` 修改为每 100 次更新写入一次完整快照（此前为每 1,000 次），这加快了长线程的读取速度，但也增加了存储占用（设置 `snapshot_frequency=1000` 可恢复旧版行为）。升级后不仅要关注延迟，还要注意监控检查点存储的容量增长。
- **恢复响应可能会过期**：LangGraph 1.2.20（2026 年 11 月 5 日）新增了可选的严格恢复模式（通过一个私有可配置键开启），当恢复传入的响应已过期或存在歧义时，会直接抛出 `UnknownInterruptError`，而不会将其盲目应用到当前任意处于挂起状态的中断上。
- **存储命名空间就是租户边界，务必按租户隔离标准对待**：CVE-2026-115883（GHSA-6hmw-9432-67qq，CVSS v4 评分 6.0，2026 年 10 月 21 日）披露了 Postgres 和 SQLite 存储后端使用 `"."` 拼接命名空间标签的问题，导致 `("tenant.bob",)` 会被解析为与 `("tenant", "bob")` 相同的命名空间。虽然 `put` 操作会拒绝包含点号的标签，但 `get`、`search`、`delete`、`list_namespaces` 及其异步版本和批量操作均未校验，因此控制了标签的调用方可以读取、覆盖或删除其他租户的数据项。该漏洞已在 `langgraph-checkpoint-postgres` 3.1.3 和 `langgraph-checkpoint-sqlite` 3.1.2（两者均要求 `langgraph-checkpoint` 4.3.0）以及 Agent Server 0.15.5 和 0.16.2 中修复；新建的 LangSmith Cloud 部署已包含该修复，但存量部署需在下次修订发布时才会生效，因此请务必重新部署。`InMemoryStore` 不受此漏洞影响。租户字段应始终从经过认证的身份信息中派生，绝不能采用用户提供的标签，并在底层保持行级安全（Row-Level Security）策略。

技术护城河已经收窄。CrewAI 在 1.14（2026 年 4 月）加入了检查点机制，Microsoft Agent Framework 内置了工作流检查点功能，Google ADK 2.0 也增加了支持暂停与恢复的图工作流。LangGraph 目前仍保留的优势在于生态成熟度：支持从任意检查点分支（Branch-from-any-checkpoint）进行调试，以及与 LangSmith 链路追踪（Trace）的深度集成。

---

## 多智能体编排模式 <a id="multi-agent-patterns"></a>

| 模式 | 描述 | 典型应用案例 |
|------|------|--------------|
| **主管模式（Supervisor）** | 由一个“管理者（Manager）”协调多个专业化工作节点（Workers）。 | 研究团队 |
| **点对点模式（Peer-to-Peer）** | 智能体之间直接将任务移交（Hand off）给彼此。 | 客户支持 |
| **分层模式（Hierarchical）** | 图中套图（嵌套图，Nested Graphs）。 | 企业级工程研发 |

在这些模式中，工具访问正越来越多地通过 MCP 实现：自 `langchain` 1.4.0（2026 年 9 月 3 日）起，MCP 适配器（Adapter）已纳入核心 `langchain` 包中，因此 LangGraph 节点无需额外引入独立的适配器依赖即可挂载 MCP 服务器。

---

## 面试高频问题 <a id="interview-questions"></a>

### 问：为什么选择 LangGraph，而不是 OpenAI Agents API 或 Claude Managed Agents 等托管智能体运行时？

**高分回答：**
**控制权与可移植性，对比运维托管卸载。** 这个问题过去常常是拿 OpenAI 的 Assistants API 来对比，而后者已于 2026 年 8 月 26 日正式停服，迫使所有基于 Threads 构建的应用不得不重构迁移至 Responses 加 Conversations API。这就是第一点理由：由供应商托管的状态可能会按供应商的时间表随时下线。取代它的新一代托管运行时确实强大得多（OpenAI Agents API 于 2026 年 9 月 10 日开启公测，运行 Codex 运行时框架，提供持久化会话、上下文压缩与故障恢复；Claude Managed Agents 则增加了会话预算控制、服务端评估的权限策略以及 `ant apply` 智能体即代码功能），它们确实帮团队省去了大量实际开发工作。但核心执行循环是运行在供应商那一侧的。LangGraph 是一个**白盒框架（White Box Framework）**：我可以自由选用任意模型（OpenAI、Claude 或开源权重模型），精确控制工具何时被调用，在步骤之间注入校验逻辑，并且支持本地私有化部署（On-prem）。对于受监管的业务负载，决定性因素非常具体：Agents API 公测版仅支持美国数据驻留（US-residency），且不提供零数据留存（Zero Data Retention）。我的默认选型架构是：核心工作流采用 LangGraph（或轻量的自研循环），而对于叶子节点智能体（Leaf Agents），如果托管运行时的上下文压缩和沙箱隔离能力所节省的成本高于厂商锁定（Lock-in）的代价，则会选用托管运行时。

### 问：在包含 20 个以上节点的图中，如何解决“状态过载（State Overload）”问题？

**高分回答：**
我们采用**状态窄化（State Narrowing）**策略。我们不会将完整的全局状态传递给每一个节点，而是为子图（Sub-graphs）定义专用的子状态（Sub-states）。同时，在消息送入 LLM 之前，我们会使用 `trim_messages`（或摘要节点）对消息历史进行裁剪，确保在持久化层完整保留“事实全貌（Truth）”的同时，不浪费宝贵的 Token。体积较大的工具返回结果则会写入外部存储（Store），只在状态中保留一个引用指针——这与 Haystack 3.0 和 Agno 3.0 现已内置的工具结果卸载（Tool-Result Offloading）模式如出一辙。

---

## 参考资料 <a id="references"></a>
- LangChain. "LangGraph: Multi-Agent Workflows" (2024 年 1 月): https://www.langchain.com/blog/langgraph-multi-agent-workflows
- LangGraph 持久化文档: https://docs.langchain.com/oss/python/langgraph/persistence
- LangChain 版本发布策略: https://docs.langchain.com/oss/python/release-policy
- Anthropic. "Building Effective AI Agents" (2024 年 12 月；工作流与智能体对比、编排器-工作者模式、评估器-优化器模式): https://www.anthropic.com/engineering/building-effective-agents

---

*下一节：[LangSmith 可观测性](03-langsmith-observability.md)*
