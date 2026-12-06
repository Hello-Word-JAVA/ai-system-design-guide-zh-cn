# 长期记忆

长期记忆（L2 与 L3）提供跨会话的持久化能力。生产级技术栈已从简单的“历史 RAG（History RAG）”演进为**多表征存储（Multi-Representation Stores）**，将向量、图、关系型以及基于文件的数据结合起来。目前专用的记忆服务呈现出三种截然不同的形态：构建在向量数据库之上的事实存储（Mem0）、时序知识图谱（Temporal Knowledge Graphs，如 Zep/Graphiti、Cognee），以及基于 Git 管理的记忆文件（Letta MemFS、Claude memory 工具）。

## 目录

- [情景记忆：个人日志](#episodic-memory-the-personal-log)
- [语义记忆：事实存储](#semantic-memory-the-fact-store)
- [向量-图混合存储](#hybrid-vector-graph-storage)
- [记忆裁剪与衰减](#memory-pruning-and-decay)
- [隐私与多租户隔离](#privacy-and-multi-tenancy)
- [面试问题](#interview-questions)
- [参考资料](#references)

---

## 情景记忆：个人日志 <a id="episodic-memory-the-personal-log"></a>

情景记忆（Episodic Memory）存储的是**轨迹（Trajectories）**：即一系列事件及其结果。
- **数据结构**：`(Timestamp, Interaction_ID, Trajectory_Summary, Embedding)`。
- **核心逻辑**：如果一个智能体上个月使用特定的工具调用序列成功构建了一个 React 组件，那么当今天被要求构建另一个组件时，它应该能够“召回”那次成功经验。
- **实现说明**：我们将*摘要（Summary）*存储用于检索，而将*原始日志（Raw Logs）*保存在冷存储（S3/GCS）中用于事后追溯分析。保留原始日志还使得**读取时策展（Read-Time Curation）**成为可能：Just-in-Time Memory（arXiv 2609.27334）在读取时针对当前任务对原始轨迹进行筛选与整理，在 ALFWorld、WebShop 和 tau2-bench 上击败了最强的写入时记忆基线方法。

---

## 语义记忆：事实存储 <a id="semantic-memory-the-fact-store"></a>

语义记忆（Semantic Memory）存储关于实体的**已发现事实（Discovered Facts）**。
- **实体识别**：使用“事实提取智能体（Fact Extraction Agent）”来解析每一轮用户对话。
- **三元组示例**：
  - `(User_1, HAS_PREFERENCE, Dark_Mode)`
  - `(Company_X, USES_SDK, Stripe)`
- **技术选型**：结合关系型标签的知识图谱（Neo4j、AWS Neptune），或者在向量数据库内部配合实体索引构建的事实存储（Mem0 v2）。

---

## 向量-图混合存储 <a id="hybrid-vector-graph-storage"></a>

资深工程师会采用 **GraphRAG 风格的记忆（GraphRAG-style Memory）**，其中实体间的关系本身就承载着核心价值。
- **向量检索（Vector Search）**用于查找“语义相关”的节点。
- **图遍历（Graph Traversal）**用于查找“结构相连”的节点。
- **核心收益**：如果我搜索“Project Alpha”，向量检索可以找到该项目名称节点，但图遍历能够进一步顺藤摸瓜找到参与该项目的 10 名开发人员、截止日期以及关联的代码仓库。

**反对独立图数据库的论点在 2026 年变得更具说服力。** Mem0 v2.0.0（2026 年 4 月）移除了其 Neo4j、Memgraph、Kuzu 和 Apache AGE 驱动（约 4,000 行代码），转而将实体链接存储在现有向量数据库内的一个并行集合中，并将语义相似度、BM25 和实体加权（Entity Boosting）融合为单一检索评分。其背后的赌注是：对于用户偏好记忆而言，实体感知检索（Entity-Aware Retrieval）无需运维第二套数据库即可获得图结构的大部分收益。仅当你需要多跳遍历（Multi-Hop Traversal）或**时序有效性（Temporal Validity）**（例如“3 月 12 日那天什么是真实的？”）时，才应使用真正的图数据库——这正是 Zep/Graphiti 的强项：每条边都带有 `valid_at` / `invalid_at`（该事实在现实世界中何时成立）以及 `created_at` / `expired_at`（系统何时学到并废弃该事实）。

---

## 记忆裁剪与衰减 <a id="memory-pruning-and-decay"></a>

如果放任记忆无节制地增长，它就会变成一种技术负债。
- **时间衰减（Temporal Decay）**：较早的记忆除非被频繁访问，否则其“相关性得分”会随时间逐步降低。
- **记忆整合（Consolidation）**：将关于“计费（billing）”的 10 次零散交互合并为一个高质量的摘要节点。这一过程越来越多地运行在**请求路径之外（off the request path）**：Anthropic 的 Dreams 研究预览版会读取记忆存储及历史对话记录，并写回一个重新组织后的记忆存储；Mem0 的 Dream 功能也在其付费方案中提供记忆合并与覆盖更新能力。
- **显式遗忘（Explicit Forgetting）**：遵循 GDPR 的“被遗忘权（Right to be Forgotten）”，删除与特定用户 ID 关联的所有情景和语义记忆簇，包括衍生摘要、备份以及基于文件记忆的 Git 历史记录。
- **门控注入（Gated Injection）**：检索相关性并不等同于有用性。在专门用于触发记忆陷阱的 MemTrapBench（arXiv 2608.20202）任务上，即使检索到的是正确且语义相关的记忆，仍会导致推理固着（Reasoning Fixation）与信念扭曲（Belief Distortion），且其测试的所有记忆策略表现均不如完全不使用记忆。因此，应当针对每次请求单独判断是否需要将记忆注入上下文。

---

## 隐私与多租户隔离 <a id="privacy-and-multi-tenancy"></a>

> [!CAUTION]
> **跨会话泄漏（Cross-Session Leakage）**是全局记忆中的头号安全风险。
> 请确保 `user_id` 是向量数据库元数据中的硬性分区键（Hard Partition Key）。绝不要依赖 LLM 来按用户过滤检索结果。

另外两项控制措施：
- **共享记忆的写入门控（Write-Gate）。** 允许多个用户写入的记忆极易成为记忆投毒的目标。Asana（2026 年 9 月）允许任何人就某项任务向智能体提供反馈，但只有管理员和编辑才能将其提交到永久共享记忆或从中删除内容；其他所有人的反馈仅对当前任务生效。
- **在需要时采用对运营商盲化的存储（Operator-Blind Storage）。** 对于连服务提供商自身都不得读取的记忆，参考架构是采用客户端持有密钥、可信执行环境（Enclave）处理以及经过公开远程证明（Publicly Attested）的服务端软件。Google 在 2026 年 9 月 23 日将其描述为 Private AI Compute 的一项规划，但尚未公布具体产品发布日期。

关于记忆投毒（Memory Poisoning）和多租户隔离（Multi-Tenant Isolation）的面试问题，请参阅[智能体记忆与状态](../07-agentic-systems/05-agent-memory-and-state.md)。

---

## 面试问题 <a id="interview-questions"></a>

### Q：在长期记忆架构中，如何在向量数据库与知识图谱之间做选型？

**高分回答：**
对于**情景上下文**（非结构化日志、历史对话），我使用**向量数据库**，因为我需要基于语义的“模糊”匹配；对于**结构化语义知识**（实体关系、属性、层级结构），我使用**知识图谱**，因为我需要“确定性”的图遍历。生产级系统通常采用**混合（Hybrid）**方案：向量索引指向图节点 ID，使系统能够先定位正确的“起始节点”，随后通过图遍历获取高精度上下文。不过，在引入图数据库之前，我会先评估向量库内的实体感知检索是否已经足够；Mem0 在 v2 中放弃图数据库正是基于这一判断。只有当查询涉及多跳推理或限定时间范围时，图数据库才真正值得其运维成本。

### Q：在可学习的智能体记忆语境下，什么是“灾难性遗忘（Catastrophic Forgetting）”？

**高分回答：**
在经过微调的智能体中，灾难性遗忘指的是新的训练数据覆盖并抹除了旧知识。而在**基于 RAG 的智能体记忆（Agentic Memory）**中，它指的是**索引过载（Index Overload）**。如果一个智能体向其记忆中新增了 1,000 条低质量的“事实”，检索精度就会下降，旧的、高质量的事实会被淹没在噪声中，从而在效果上导致智能体“遗忘”它们。除非后续有整合机制介入，否则仅追加（ADD-only）的写入路径（Mem0 v2 没有更新或删除阶段）会更容易引发这一问题。我们通过**质量加权检索（Quality-Weighted Retrieval）**（来自监督器的高“验证得分”记忆在检索权重上高于原始日志）以及定时执行的记忆整合任务（合并重复项并替换过时事实）来缓解这一问题。

---

## 参考资料 <a id="references"></a>
- [Zep：面向智能体记忆的时序知识图谱架构 (arXiv 2501.13956)](https://arxiv.org/abs/2501.13956)
- [Mem0：构建具有可扩展长期记忆的生产级 AI 智能体 (arXiv 2504.19413)](https://arxiv.org/abs/2504.19413)
- [Mem0 v2.0.0 发布说明](https://github.com/mem0ai/mem0/releases/tag/v2.0.0)
- Edge 等人，《From Local to Global: A Graph RAG Approach to Query-Focused Summarization》（2024）
- [MemTrapBench (arXiv 2608.20202)](https://arxiv.org/abs/2608.20202)
- [Just-in-Time Memory (arXiv 2609.27334)](https://arxiv.org/abs/2609.27334)
- [Anthropic，《Agents you can coach: how Asana builds human-agent teams with Claude》（2026 年 9 月）](https://claude.com/blog/agents-you-can-coach-how-asana-builds-human-agent-teams-with-claude)

---

*下一节：[基于 Mem0 的智能体记忆](04-agentic-memory-mem0.md)*
