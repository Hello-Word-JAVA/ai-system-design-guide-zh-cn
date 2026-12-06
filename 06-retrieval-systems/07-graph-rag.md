# GraphRAG

GraphRAG 是**知识图谱（Knowledge Graphs, KG）**与**检索增强生成（Retrieval-Augmented Generation, RAG）**的结合。向量 RAG 擅长“查找特定文本块”，而 GraphRAG 则专为跨整个数据集的**全局推理（Global Reasoning）**而设计。

## 目录

- [GraphRAG 何时真正胜出（以及何时不适用）](#when-graphrag-actually-wins-and-when-it-doesnt)
- [图作为重排器模式](#graph-as-reranker-pattern)
- [向量 RAG 的局限性](#the-limitations-of-vector-rag)
- [GraphRAG 架构（抽取-构建-查询）](#graphrag-architecture)
- [社区摘要（Microsoft 模式）](#community-summarization)
- [实体-关系检索](#entity-relationship-retrieval)
- [何时使用 GraphRAG](#when-to-use-graphrag)
- [面试高频题](#interview-questions)
- [参考文献](#references)

---

## GraphRAG 何时真正胜出（以及何时不适用） <a id="when-graphrag-actually-wins-and-when-it-doesnt"></a>

GraphRAG 是针对图结构类问题的专用工具，而非向量 RAG 的默认升级版。对于大约 80% 的生产级检索负载而言，采用 BM25 与稠密检索结合的混合检索器，再配合交叉编码器（Cross-Encoder）Reranker，不仅构建成本更低、运维开销更小，回答质量也极具竞争力。只有当问题真正需要向量相似度无法覆盖的多跳遍历（Multi-hop Traversal）时，图谱才值得构建。

这项决策应当由数据驱动，而非主观偏好。从现有 RAG 系统中抽取 100 条检索失败案例，将每条失败归入以下三类之一，让分布结果来做决定：

1. **词法或分块失败（Lexical or chunking failures）**：答案就在语料库中，但检索器未能将其召回。应优化检索器（使用更好的 Embedding、混合打分、增大 top-k、引入 Reranker，或采用上下文检索（Contextual Retrieval））。
2. **综合生成失败（Synthesis failures）**：检索器召回了正确的文本块，但生成器未能很好地将其整合。应优化 Prompt、Reranker 或更换模型。
3. **图结构类失败（Graph-shaped failures）**：回答问题需要跨越表面文本毫无交集的多个文档，沿着关系链进行追踪。这正是 GraphRAG 的用武之地。

如果第三类失败占比低于 30%，就不要构建图谱——其构建与维护成本无法回本。如果达到或超过 30%，那么 GraphRAG（或下文介绍的“图作为重排器”混合模式）就是下一步的正确投入方向。

### 适合使用 GraphRAG 的工作负载

这些场景的共同特征是：问题需要关联从未在任何单个文本块中共现的实体，且关系本身承载了表层 Embedding 无法捕捉的语义权重。

- **药物研发与生物医学研究**：跨基因、蛋白质、化合物和疾病追踪生物通路。基于 UMLS（统一医学语言系统）对齐的变体（如 GraLC-RAG）正是针对这一领域调优的。
- **金融欺诈团伙识别**：跨彼此从未相互提及的文档，关联账户、设备、地理位置和交易记录。
- **法律判例链条**：跨越多个司法管辖层级追踪案例引用关系，其中每个判例通常只引用其直接前序判例。
- **企业组织架构与制度归属**：诸如“Y 区域中谁有权审批 X 制度的例外申请”这类问题，需要沿着汇报关系线和制度归属边进行图遍历。
- **仓库级代码智能**：调用图、类型继承层次与依赖关系天然呈图状结构；仅对源码文本块计算向量相似度会丢失使答案可检索的结构信息。

### 决策流程

```mermaid
flowchart TD
    A["现有 RAG 检索失败"] --> B["抽取 100 条失败检索案例"]
    B --> C["对每条失败案例分类打标"]
    C --> D{"图结构类失败占比 >= 30%?"}
    D -->|否| E{"属于检索失败还是生成失败?"}
    E -->|检索失败| F["混合检索 + Reranker"]
    E -->|生成失败| G["上下文检索 + 更强的生成器"]
    D -->|是| H{"语料库规模小且稳定?"}
    H -->|是| I["带社区摘要的完整 GraphRAG"]
    H -->|否| J["图作为重排器模式"]
    F --> K["指标评估与迭代"]
    G --> K
    I --> K
    J --> K
```

### 运维长尾成本

GraphRAG 的隐性成本不在抽取，而在长期维护。语料库会随时间漂移：新文档不断涌入、实体名称变更、关系被改写。1 月构建的图谱，到了 4 月就可能出现实质性错误。务必规划好季度刷新机制，对变更文档重新执行抽取，并在增量差异中完成实体身份对齐（Reconciliation）。事先为这一刷新流程预留 LLM 调用预算与工程人力，否则就不要构建图谱。跳过这一步的团队，最终往往会得到一个“自信地给出错误检索结果”的图谱——这比完全没有图谱更糟糕。

独立图数据库的运维成本极其真实，甚至连主流 Agent 记忆库都选择放弃了它：Mem0 v2.0.0（2026 年 4 月）移除了约 4,000 行针对 Neo4j、Memgraph、Kuzu 和 Apache AGE 的驱动代码，转而将实体关联存放在现有向量库的一个并行集合（Collection）中，并与语义信号及 BM25 信号融合为单一评分。如果你的“图”主要用于实体共现加权，在向量旁维护一个实体集合或许就已足够；请将真正的图数据库留给基于强类型关系的多跳遍历场景。

---

## 图作为重排器模式 <a id="graph-as-reranker-pattern"></a>

完整的 GraphRAG 很少是首次落地的最佳选择。成本更低的混合方案是“图作为重排器（Graph-as-Reranker）”，它旨在以极小部分的构建成本，获取大部分多跳检索收益。其核心直觉在于：你并不需要覆盖全量语料库的图索引；你只需要一张覆盖 top-k 向量检索结果中出现实体的局部图，并适度扩展以找到关联证据即可。

具体流程如下：

1. 使用你现有的混合打分机制，通过向量检索为用户查询召回 top-50 文本块。
2. 实体抽取器（微调后的小模型或带结构化输出的 LLM 调用）从这 50 个文本块中提取命名实体。
3. 从这些实体出发进行 1 到 2 跳的图遍历，返回关联实体及其所在文本块。
4. 将扩展后的候选集（原始 50 个文本块加上图扩展召回的文本块）送入交叉编码器 Reranker 进行重排。
5. 将重排后的 top-k 文本块输入生成器以生成答案。

你只需按需惰性构建查询所触及的图谱切片，而非构建全局图索引。构建成本可降低一个数量级，同时因为无需对未触及区域重新建索引，维护长尾成本也大幅缩减。工程实践报告（非受控基准测试）表明，该模式能以约 20% 的前期成本，达到完整 GraphRAG 约 70%–80% 的质量提升；建议直接在你自己的失败案例集上实测评估。

### 模式流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant V as 向量索引
    participant E as 实体抽取器
    participant G as 图存储
    participant R as Reranker
    participant L as 生成器

    U->>V: 发起查询
    V-->>U: 返回 top 50 文本块
    U->>E: 从 top K 中抽取实体
    E-->>U: 返回实体集合
    U->>G: 从实体出发遍历 1 到 2 跳
    G-->>U: 返回扩展文本块
    U->>R: 对原始与扩展文本块联合重排
    R-->>U: 返回 top 8 文本块
    U->>L: 结合引用生成回答
    L-->>U: 返回响应
```

### 近期演进变体（2024 至 2026 年）

以下是值得了解的主要变体概览：

- **HippoRAG 与 HippoRAG 2**（普林斯顿大学，2024 与 2025 年）：将检索建模为记忆图上的个性化 PageRank（Personalized PageRank）问题，在多跳基准测试中取得了优异成绩，且索引成本低于 Microsoft GraphRAG。
- **LightRAG**（香港大学，2024 年）：以实体为中心的检索方案，索引流水线更为简洁；以牺牲部分全局问题召回率为代价，换取了显著更快的图谱构建与更新速度。
- **GraLC-RAG**（2026 年 3 月）：面向生物医学场景，将图感知延迟分块（Graph-aware Late Chunking）与 UMLS 对齐相结合，在多跳生物医学问答上发表了强劲的实验结果。
- **Microsoft GraphRAG**（2025 年 2.x 系列，2026 年 3.x 系列）：最早提出社区摘要（Community Summarization）的方案，经重构后已支持增量更新且大幅降低了抽取成本；如果你真正需要的是全局摘要而非局部多跳检索，它仍是首选。3.x 系列属于工程维护迭代而非方法论革新（2026 年 1 月发布的 3.0.0 进行了 Monorepo 结构重组；2026 年 9 月的 3.2.0 新增了并发安全的 SQLite 缓存；10 月 8 日的 3.3.0 修复了一项 SQLite 性能问题）。

这四个变体的整体演进方向高度一致：减少单体全量建索引，转向更增量、更惰性的图谱构建，并更清晰地划分“全局摘要”负载（Microsoft 社区模式依然占优）与“局部多跳”负载（HippoRAG 式遍历成本更低且效果极具竞争力）。

2026 年还出现了一类相关产品形态：将语料库一次性编译为结构化产物（摘要、精炼抽取物、实体-关系图），供 Agent 直接查询，而非每次查询都现去检索文本块。Pinecone Nexus（2026 年 8 月 6 日正式发布 GA）是最具代表性的例子；有关其架构权衡，请参阅 [Agentic RAG](08-agentic-rag.md#compile-once-knowledge)。

**参考来源：**
- [Microsoft GraphRAG](https://microsoft.github.io/graphrag)
- [HippoRAG：受神经生物学启发的长时记忆（Neurobiologically Inspired Long-Term Memory）](https://arxiv.org/abs/2405.14831)
- [Edge 等，从局部到全局：一种 GraphRAG 方法（From Local to Global: A GraphRAG Approach）](https://arxiv.org/abs/2404.16130)
- [图感知延迟分块（Graph-aware late chunking, arXiv 2603.22633）](https://arxiv.org/html/2603.22633v1)
- [Anthropic 上下文检索（Contextual Retrieval，2024 年 9 月）](https://www.anthropic.com/news/contextual-retrieval)

---

## 向量 RAG 的局限性 <a id="the-limitations-of-vector-rag"></a>

向量 RAG 操作的是向量空间中的“点”。面对如下问题时，它会失效：
- *“全部 500 份员工绩效评估中的核心主题有哪些？”*
- *“列出 Alpha 项目与第三季度预算削减之间的所有关联。”*

**核心问题**：向量检索能找到“相似文本”，但它无法理解“相互关联的实体”。

---

## GraphRAG 架构 <a id="graphrag-architecture"></a>

现代 GraphRAG 流水线包含三个阶段：

1. **抽取（Extraction）**：LLM 扫描文本，抽取出**实体（Entities）**（如人物、项目、日期）和**关系（Relationships）**（例如“人员 A *参与* 项目 B”）。
2. **图谱构建（Graph Construction）**：将实体作为节点、关系作为边存入图数据库（如 Neo4j、Memgraph）。
3. **查询（Querying）**：
   - **局部搜索（Local Search）**：定位目标节点及其邻接节点。
   - **全局搜索（Global Search）**：利用**社区摘要（Community Summaries）**回答宏观层面的问题。

---

## 社区摘要 <a id="community-summarization"></a>

这项由 Microsoft 推广普及的技术包含以下步骤：
1. 使用图算法（如 Leiden 算法）识别关联节点的聚类（即社区，Communities）。
2. 为*每个*社区生成一段自然语言摘要。
3. 在查询时检索这些**摘要**，而非原始文本块。

**核心收益**：这使得模型无需通读 1M 个 Token，即可回答“全局概览”类问题。

---

## 实体-关系检索 <a id="entity-relationship-retrieval"></a>

生产级技术栈通常采用**混合图向量检索（Hybrid Graph-Vector Search）**。
- **稠密检索阶段（Dense Pass）**：通过 Embedding 找到语义最相似的节点。
- **图遍历阶段（Graph Pass）**：沿这些节点的边进行遍历，寻找在语义上未必与查询相似、但在逻辑上紧密相连的相关“支撑”信息。

---

## 何时使用 GraphRAG <a id="when-to-use-graphrag"></a>

| 特性 | 向量 RAG | GraphRAG |
|---------|------------|----------|
| **数据类型** | 非结构化文本 | 高度互联的数据 |
| **查询类型** | “查找 X” | “解释 X 与 Y 之间的关系” |
| **规模** | PB 级 | 百万级实体 |
| **成本** | 低 | 高（抽取阶段开销大） |

**选型建议**：当文档之间的关联关系与文本内容本身同样重要时，请为**内部知识库**（如 Wiki、代码库、法律文档库）采用 GraphRAG。

---

## 面试高频题 <a id="interview-questions"></a>

### 问：为什么“抽取”阶段会成为 GraphRAG 的瓶颈？

**高分回答：**
知识图谱抽取是高度 Token 密集型的任务：每个文本块都必须经过 LLM 处理，且通常不止一次（初次抽取外加用于补全遗漏实体的“拾遗（Gleaning）”轮次），输出还是体积庞大的结构化 JSON。如今 Token 单价已大幅下降，纯粹的 API 账单很少再成为阻碍：一份 10,000 页的语料库约合 6M 输入 Token；使用 GPT-6 Luna（每 1M Token 输入 $0.10 / 输出 $0.50）跑一轮仅需几美元，而使用诸如 Claude Opus 5.5 这样的前沿推理模型（$4 / $20，其中思考过程按输出计费），算上输出与重复轮次后成本也就在几百美元出头。真正的瓶颈在于**吞吐量**（重跑大规模语料抽取时的速率限制）、**实体消歧（Entity Resolution）质量**，以及**每次语料变更后的重新抽取**。标准的缓解方案是采用**基于小语言模型（SLM）的抽取**完成首轮处理，将大模型保留给重叠实体之间的“冲突消解（Conflict Resolution）”。Microsoft 的 LazyGraphRAG 则更进一步，将社区摘要的生成推迟到查询阶段，从而延后了这部分开销。

### 问：GraphRAG 如何解决聚合类问题的“上下文窗口”限制？

**高分回答：**
对于聚合类问题（例如“总结 1,000 份文档的整体情感倾向”），标准 RAG 系统必须把 1,000 个文本块全部塞进上下文窗口，这在技术上不可行或成本高到难以承受。GraphRAG 通过**预摘要（Pre-Summarization）**解决了这一难题：它会分层级地对图谱中的信息聚类（即社区）生成摘要。当用户提出全局性问题时，系统只需检索这些高层次的社区摘要——它们既紧凑又富含信息密度，让模型能够透过“浓缩透镜”纵览整个数据集。

---

## 参考文献 <a id="references"></a>
- Edge 等.《从局部到全局：一种 GraphRAG 方法》（From Local to Global: A GraphRAG Approach, Microsoft Research, 2024）
- Neo4j.《生成式 AI 与图数据库》（Generative AI and Graph Databases, 2025）
- WhyHow AI.《基于知识图谱的确定性 RAG》（Deterministic RAG with Knowledge Graphs, 2024）

---

*上一篇：[重排策略](06-reranking-strategies.md) | 下一篇：[Agentic RAG](08-agentic-rag.md)*
