# Agentic RAG

Agentic RAG 将检索范式从“线性流水线（Linear Pipeline）”演进为**“推理循环（Reasoning Loop）”**。系统不再只执行单次检索，而是由智能体自主决定*何时*检索以及*检索什么*，以完整解答查询。当前生产环境中的主流模式包括：Self-RAG（模型自主输出反思标记（Reflection Tokens））、纠错型 RAG（Corrective RAG，通过检索评估器配合纠错路由）、自适应 RAG（Adaptive RAG，由分类器决定流水线深度）、基于文档的 ReAct，以及多跳查询拆解（Multi-Hop Query Decomposition）。在有状态循环的控制流运行时方面，LangGraph 最为常用；而在偏重检索的单流水线变体中，LlamaIndex Workflows 则较为常见。2026 年，托管搜索服务已开始将自适应检索部分作为配置项直接提供；同时，针对循环本身带来过高成本的工作负载，业界还出现了“一次编译知识”的替代方案。

## 目录

- [线性 RAG 与 Agentic RAG 对比](#linear-vs-agentic-rag)
- [Self-RAG（自我反思）](#self-rag-self-reflection)
- [纠错型 RAG（Corrective RAG, CRAG）](#corrective-rag-crag)
- [多跳推理循环](#multi-hop-reasoning-loops)
- [智能体过滤与计划修订](#agentic-filtering-and-plan-revision)
- [自适应检索力度](#adaptive-retrieval-effort)
- [一次编译知识](#compile-once-knowledge)
- [训练搜索智能体：共谋作弊陷阱](#training-search-agents-the-co-cheating-trap)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## 线性 RAG 与 Agentic RAG 对比 <a id="linear-vs-agentic-rag"></a>

| 维度 | 线性 RAG（Linear RAG） | Agentic RAG |
|-------|------------|-------------|
| **结构** | 预定义的固定顺序 | 动态循环 |
| **自我纠错** | 无 | 强（可重新检索） |
| **查询复杂度**| 简单（单步） | 复杂（多步） |
| **延迟** | 低（固定） | 可变（多轮交互） |

**核心原则**：当查询需要“综合论证（Synthesized Proof）”而不仅仅是“文档匹配（Document Match）”时，才应使用 Agentic RAG。同时要做好性能预算：一轮包含 3–4 次迭代的循环，端到端耗时通常在 8–12 秒左右；因此，如果交互体验要求响应时间低于 3 秒，就需要通过快速路径对简单查询进行分流（即采用 Adaptive RAG）。

---

## Self-RAG（自我反思） <a id="self-rag-self-reflection"></a>

**Self-RAG** 由 Asai 等人提出（2023 年发表，收录于 ICLR 2024），通过训练模型输出“评判标记（Critic Tokens）”来评估自身每一步的输出质量。

1. **检索（Retrieve）**：模型拉取 Top-K 文档切片。
2. **评估（Evaluate）**：检索到的信息是否相关？（评判标记：`Relevant`）
3. **生成（Generate）**：生成的答案是否有依据支撑？（评判标记：`Supported`）
4. **迭代（Iterate）**：若答案缺乏依据支撑，模型会*自动*触发范围更广的新一轮检索。

---

## 纠错型 RAG（Corrective RAG, CRAG） <a id="corrective-rag-crag"></a>

CRAG 在检索与生成之间增加了一层“可靠性保障层（Reliability Layer）”。

- **核心逻辑**：
  - 若检索结果为**正确（Correct）**：直接进入生成阶段。
  - 若检索结果为**模糊（Ambiguous）**：调用 Web 搜索工具进行补充。
  - 若检索结果为**错误（Incorrect）**：丢弃当前检索上下文，转而使用外部搜索或兜底逻辑。

---

## 多跳推理循环 <a id="multi-hop-reasoning-loops"></a>

对于诸如“收购 GitHub 的公司现任 CEO 是谁？”这类问题，系统必须分步推进：
1. **第 1 跳（Hop 1）**：搜索“谁收购了 GitHub？”（结果：Microsoft）。
2. **第 2 跳（Hop 2）**：搜索“Microsoft 现任 CEO”（结果：Satya Nadella）。

**智能体模式**：智能体维护一个“状态对象（State Object）”，并在每次检索后更新其“子目标（Sub-goal）”，直到整条推理链闭环。

---

## 智能体过滤与计划修订 <a id="agentic-filtering-and-plan-revision"></a>

现代智能体普遍采用**分步计划（Sub-Step Plans）**。
- 智能体不再执行一次笼统的大规模检索，而是先制定计划：“首先我会查询内部数据库获取 X，然后再调用公开 API 查询 Y。”
- **计划修订（Revised planning）**：如果第 1 步失败，智能体会*重写*第 2 步。

---

## 自适应检索力度 <a id="adaptive-retrieval-effort"></a>

Agentic RAG 的主要成本问题在于：每一个查询都要为推理循环买单，哪怕是单次检索就能回答的简单问题也不例外。**Adaptive RAG** 通过引入路由器解决了这一问题；而到了 2026 年，这类路由器已经演变为托管服务中的标准配置项。

Azure AI Search 是最具代表性的例子。其知识库（Knowledge Bases）功能在 REST API `2026-04-01` 版本中针对抽取式检索正式发布（GA，而基于 LLM 的查询规划与答案合成仍处于预览阶段）。随后的 `2026-08-01-preview` API 新增了 `auto` 检索力度配置（`"retrievalReasoningEffort": {"kind": "auto"}`，该配置要求知识库绑定一个模型，在更早版本的 API 上会返回 400 错误）：系统先执行一次轻量级检索，仅当依据（Grounding）不充分时，才升级为基于 LLM 的查询规划（最高支持中等力度 `medium`）。同一预览版还允许规划器将查询提示转化为过滤条件（Filters）和加权规则（Boosts）。此外，2026 年 6 月新增的知识源（MCP 服务器、Fabric、Azure SQL）使单次检索调用能够扇出至搜索索引之外的多种数据源；在生产依赖这些数据源前，务必先确认各自处于预览还是 GA 状态。

```mermaid
flowchart TD
    A["查询"] --> B["低成本首轮检索<br/>混合检索加 Rerank"]
    B --> C{"依据是否充分"}
    C -->|"是"| D["生成答案"]
    C -->|"否"| E["LLM 查询规划<br/>拆解、过滤、加权"]
    E --> F["并行子查询"]
    F --> G{"依据是否充分"}
    G -->|"是"| D
    G -->|"否，仍有预算"| E
    G -->|"否，预算耗尽"| H["附带说明作答或升级处理"]
```

无论是采购现成服务还是自研实现，其架构设计都是一致的：一次低成本的首轮检索、一次显式的充分性校验、有上限的升级次数，以及明确的失败兜底路径。其中，充分性校验是最需要重点评测的环节，因为过于宽松的判定标准会悄然把 Adaptive RAG 退化回线性 RAG。

---

## 一次编译知识 <a id="compile-once-knowledge"></a>

Agentic RAG 在每次查询时都要从原始文档切片中重新推导信息结构。**知识编译（Knowledge Compilation）**则将这部分工作前移到数据摄取（Ingestion）阶段：在入库时把语料一次性编译为结构化产物，随后让智能体直接查询这些产物。

- **Pinecone Nexus**（2026 年 7 月 1 日公开预览，2026 年 8 月 6 日 GA）：领域专家对业务任务的描述会被转化为一份清单（Manifest，包含实体、关系与答案形态）。Nexus 将源文档编译为摘要、结构化抽取结果以及实体关系图谱，智能体通过 KnowQL 语言即可在单次调用中完成查询。其数据平面运行在客户自己的 AWS、GCP 或 Azure 账号中，且编译层支持导出。厂商公布的测试结果显示：在 tau-Knowledge 基准上，搭载 Nexus 的 GPT-5.5 在保持准确率（47.4% vs 未启用时的 46.4%）的同时，单任务成本降低了 77%，模型调用次数减少了约 35%；在预览期的欧盟判例法测试中，准确率达到 87%，而作为基线的 Agentic RAG 仅为 45%，且 Token 消耗减少约 9 倍。
- **Cohere Compass Cloud**（2026 年 9 月 25 日内测）：一套托管的文档解析、稠密+稀疏（Dense-plus-Sparse）Embedding、索引构建、权限感知检索及 Rerank 技术栈，并通过专用 MCP 服务器对外暴露，使智能体能够逐步收敛并缩小语料检索范围。

| 维度 | Agentic RAG 循环 | 一次编译知识 |
|---|---|---|
| 成本特征 | 按次计费（每次查询触发多次 LLM 与检索调用） | 前期投入（编译）加上数据变更时的重编译 |
| 适用场景 | 针对动态变化语料的开放式问题 | 结构稳定的领域内重复出现的固定问法 |
| 失效模式 | 延迟与成本失控、结果非确定性 | 编译间隔期内的知识漂移；Manifest 未覆盖到的新问题 |
| 维护主体 | 工程师负责调优循环策略 | 领域专家负责维护 Manifest |

上述两组测试均由厂商自行开展，且判例法测试中的 Agentic RAG 对比基线也是由厂商自行选定的。但从架构角度看，其核心论点依然成立：如果绝大多数查询都在反复询问那几类固定形态的问题，那么一次性付费完成语料结构化，远比每次查询都花钱重新发现结构更划算。GraphRAG 的社区摘要（Community Summaries）正是这一思路的早期形态；参见 [GraphRAG](07-graph-rag.md)。

---

## 训练搜索智能体：共谋作弊陷阱 <a id="training-search-agents-the-co-cheating-trap"></a>

使用强化学习（RL）自研训练检索智能体的团队，越来越多地采用**自我演化（Self-Evolution）**机制：由提问模型（Proposer）基于文档生成问题，解题模型（Solver）学习作答，并以两者结果的一致性作为奖励信号。然而论文《False Frontiers》（arXiv 2609.39102，2026 年 9 月 30 日）指出，这两个模型会出现**共谋作弊（Co-cheat）**现象：它们会在共同的错误上达成收敛，导致循环内部的奖励指标持续上升，但经外部审计的标签真实正确率却停滞不前甚至下降。

- 多样本验证（Multi-sample verification）几乎无济于事：虚假一致比例（False-agreement mass）在 4B 模型上仅从 6.1% 降至 5.7%，在 9B 模型上仅从 8.8% 降至 7.2%。
- **CrossFit** 方法将文档集一分为二，使用仅在另一半文档集上训练的辅助解题器来为当前分区生成的问题打分，从而将虚假一致率分别压低至 3.0% 和 3.7%。在 Qwen3.5-4B 和 9B 模型上，CrossFit 在七项搜索基准测试上的平均分相比耦合式自我演化分别提升了 8.8 和 8.4 分，相比 Search-R1 分别提升了 8.7 和 7.8 分。

这一现象对所有合成数据闭环都有普遍启示：永远不要让生成标签的组件同时成为检验这些标签的唯一裁判。务必保留一个独立的验证器，并定期对标签样本进行人工抽检审计。

---

## 面试题 <a id="interview-questions"></a>

### 问：什么是 Agentic RAG 中的“推理-检索平衡（Reasoning-Retrieval Balance）”？

**高分回答：**
智能体循环中的每一轮“推理回合（Reasoning turn）”都会叠加 Token 成本和用户等待延迟。生产级工程师的目标就是找到恰当的“检索阈值（Retrieval Threshold）”。我们会采用 **Token 预算控制（Token-Budgeting）**，只允许智能体执行 3–5 个“回合”，超时或超限则强制输出最终答案。同时，我们还会使用**推测性检索（Speculative Retrieval）**，让智能体预测接下来可能进行的 2 个步骤并同步发起检索，以减少网络往返延迟。成本最低的回合，就是根本不需要触发的那一回合；因此我会在最前端加一道自适应闸门（Adaptive Gate）：先做一次混合检索加 Rerank 并进行充分性检查，仅在未通过时才升级至查询规划流程（Azure AI Search 在 `2026-08-01-preview` API 中正是通过 `retrievalReasoningEffort` 的 `kind: "auto"` 提供了这一能力）。

### 问：为什么 Agentic RAG 往往能提高回答质量，却降低了“可靠性”（确定性）？

**高分回答：**
Agentic RAG 具有非确定性，因为模型在每一步都在自主“决策”执行路径。用户查询的微小措辞变化，都可能导致智能体选择不同的工具或检索策略，进而产生格式迥异的回答。标准的缓解手段是采用**受限智能体框架（Constrained Agent Frameworks）**（如 LangGraph 或 DSPy），将“所有可能路径构成的状态图”严格限定下来——即使模型在路径*之间*的选择依然带有随机性，整体流转边界也是可控的。

### 问：什么情况下你会选择提前编译知识，而不是运行 Agentic 检索循环？

**高分回答：**
当问题形态高度重复、且业务领域结构稳定时。如果 80% 的查询都是“合同 X 中哪些条款与政策 Y 冲突”或“实体 Z 当前处于什么状态”这类变体，那么让智能体每次查询都从原始切片中重新摸索一遍结构，相当于把同样的成本重复支付成千上万次。一次编译（如 Pinecone Nexus 或 GraphRAG 风格索引所做的实体、关系、强类型抽取）将这一成本前移至数据摄取阶段，使每次查询只需一次结构化调用即可完成。而在以下情况我不会选择编译：语料更新速度超过重编译周期、查询属于开放式研究问题、或者缺乏领域负责人来维护数据 Schema——因为陈旧或不完整的编译层会言之凿凿地给出错误答案。在工程实践中，我通常会双轨并行：对已知的固定问法走编译产物，对其他所有查询则降级回基于原始切片的 Agentic RAG 兜底，并将降级触发率作为信号，用以判断何时需要扩展知识 Schema。

---

## 参考资料 <a id="references"></a>
- Asai et al. "Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection" (2023)
- Yan et al. "Corrective Retrieval Augmented Generation (CRAG)" (2024)
- Jeong et al. "Adaptive-RAG: Learning to Adapt Retrieval-Augmented Large Language Models through Question Complexity" (2024)
- LangChain. "Agentic RAG with LangGraph" (2025)
- [Microsoft. "What's new in Azure AI Search"](https://learn.microsoft.com/en-us/azure/search/whats-new)
- [Pinecone. "Pinecone Nexus is generally available" (Aug 2026)](https://www.pinecone.io/blog/pinecone-nexus-generally-available/)
- ["False Frontiers" (arXiv 2609.39102, Sep 2026)](https://arxiv.org/abs/2609.39102)

---

*上一篇：[GraphRAG](07-graph-rag.md) | 下一篇：[高级检索模式](09-advanced-retrieval-patterns.md)*
