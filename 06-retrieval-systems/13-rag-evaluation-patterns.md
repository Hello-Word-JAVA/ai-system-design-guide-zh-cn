# RAG 评测模式

评测是 RAG 中最难解决的未解难题。你可以在一天内搭好一条检索流水线；但要搞清楚它是否真的有效，却需要数周时间。业界已收敛出一套分层的评测策略：用 RAG 三元组（RAG Triad）检验正确性，用组件级指标定位调试，再用自动化回归测试保障生产安全。Langfuse、LangWatch、Braintrust 和 Arize Phoenix 均内置了原生的 RAG 评测方案；选型时主要取决于部署模式（自托管还是 SaaS）以及是否需要在 CI/CD 中配置基于评测结果的阻断门禁（eval-gated blocking）。

## 目录

- [RAG 三元组（The RAG Triad）](#the-rag-triad)
- [RAGAS 框架与指标](#ragas-framework-and-metrics)
- [组件级评测](#component-level-evaluation)
- [面向 RAG 的 LLM-as-Judge](#llm-as-judge-for-rag)
- [构建黄金测试集](#building-golden-test-sets)
- [自动化回归测试](#automated-regression-testing)
- [生产环境监控](#production-monitoring)
- [大规模评测成本](#cost-of-evaluation-at-scale)
- [工具对比](#tools-comparison)
- [系统设计面试视角](#system-design-interview-angle)
- [参考资料](#references)

---

## RAG 三元组（The RAG Triad） <a id="the-rag-triad"></a>

RAG 三元组是评测 RAG 系统的基础框架。它将正确性拆解为三个相互独立的维度，每个维度负责捕获一类不同的失效模式。

```
                          用户查询 (User Query)
                                   |
                                   v
                    +-----------------------------+
                    |       检索器 (RETRIEVER)      |
                    +-----------------------------+
                                   |
                         (1) 上下文相关性
                       “我们是否检索到了
                          正确的文档？”
                                   |
                                   v
                    +-----------------------------+
                    |       生成器 (GENERATOR)      |
                    +-----------------------------+
                             /           \
           (2) 事实依据性 (Groundedness)    (3) 答案相关性 (Answer Relevance)
           “答案是否完全                   “答案是否真正回应了
            由上下文支撑？”                  用户的实际问题？”
                  |                               |
                  v                               v
               无幻觉                          不答非所问
```

### 维度 1：上下文相关性（Context Relevance）

**核心问题**：检索出的每一个文本块（chunk）是否都与用户查询真正相关？

**捕获的问题**：糟糕的检索。向量检索返回了主题错误的文档，或者查询本身存在歧义而检索器猜错了方向。

**度量方式**：
- 针对每个检索到的文本块，判断：“该文本块对于回答此查询是否相关？”
- 得分 =（相关文本块数量）/（检索出的总文本块数量）
- 得分为 0.3 意味着 70% 的检索上下文都是噪声，迫使 LLM 在大量无关干草中大海捞针。

**重要意义**：上下文相关性低是绝大多数 RAG 失败的根本原因。即使生成器再完美，也无法从不相关的上下文中生成高质量答案。

### 维度 2：事实依据性（Groundedness）/ 忠实度（Faithfulness）

**核心问题**：生成答案中的每一项陈述是否都有检索到的上下文作为支撑？

**捕获的问题**：幻觉（Hallucination）。LLM 生成了听起来合理、但并未出现在检索文档中的论断。

**度量方式**：
- 将答案拆解为独立的论断/陈述（claims/statements）。
- 针对每一项陈述，在检索到的上下文中查找支持证据。
- 得分 =（有依据支持的陈述数量）/（总陈述数量）
- 得分为 0.7 意味着答案中有 30% 的内容属于幻觉。

**重要意义**：这是企业级客户最关心的指标。一个不忠实（unfaithful）的 RAG 系统比完全不用 RAG 更糟糕，因为它会带着虚假引用输出听起来无比自信的错误答案。

### 维度 3：答案相关性（Answer Relevance）

**核心问题**：最终生成的答案是否真正回应了用户所问的问题？

**捕获的问题**：答非所问（Tangential answers）。检索本身没问题，答案也有上下文依据，但它并没有回答用户的问题。当检索器找到了主题相关但并未精准匹配问题的内容时，这种情况尤为常见。

**度量方式**：
- 生成 $N$ 个该答案能够作为优质回答的假设性问题（hypothetical questions）。
- 计算这些假设性问题与原始用户查询之间的语义相似度。
- 相似度越高，说明答案越切题。

**重要意义**：系统完全可能检索出相关上下文并忠实地加以总结，但依然偏离了问题的核心。答案相关性指标正是用来捕获这类问题。

### 三元组失效模式

| 失效模式 | 上下文相关性 | 事实依据性（忠实度） | 答案相关性 | 根本原因 |
|----------------|-------------------|-------------|-----------------|------------|
| 优质 RAG | 高 | 高 | 高 | 系统工作正常 |
| 检索失败（Bad Retrieval） | **低** | 高 | 低 | Embedding 或检索配置有误 |
| 产生幻觉（Hallucination） | 高 | **低** | 高 | LLM 忽略了上下文，或 Prompt 存在问题 |
| 答非所问（Tangential Answer） | 高 | 高 | **低** | 查询存在歧义，或选错了索引 |
| 全面失效（Total Failure） | **低** | **低** | **低** | 流水线存在根本性问题 |

---

## RAGAS 框架与指标 <a id="ragas-framework-and-metrics"></a>

RAGAS（Retrieval Augmented Generation Assessment）是目前业界采用最广泛的开源 RAG 评测框架，它提供了一套无需参考答案（reference-free）即可计算的指标，不强依赖人工标注的真值答案（ground-truth answers）。

**维护状态提示**：截至 2026 年 11 月，该代码仓库（现为 `vibrantlabsai/ragas`）自 2026 年 2 月 24 日起已无新提交，最新发布版本为 v0.4.3（2026 年 1 月 13 日）。虽然项目尚未归档，且下文中的指标定义依然有效，但建议锁定具体版本号、将所依赖的 Prompt 纳入本地代码库（vendor）管理，并提前备好仍在活跃维护的替代方案（如 DeepEval 或你所用追踪平台的原生评测器），以防模型 SDK 变更导致其失效。

### 核心 RAGAS 指标体系

```
  RAGAS 指标套件 (v0.2+)
  |
  +-- 检索指标 (Retrieval Metrics)
  |     +-- Context Precision（上下文精确率）：相关文档是否排在更靠前的位置？
  |     +-- Context Recall（上下文召回率）：是否找全了所有相关文档？
  |     +-- Context Entities Recall（上下文实体召回率）：是否覆盖了关键实体？
  |     +-- Context Relevance（上下文相关性）：检索到的上下文是否切题？
  |
  +-- 生成指标 (Generation Metrics)
  |     +-- Faithfulness（忠实度）：论断是否都有上下文支撑？
  |     +-- Answer Relevance（答案相关性）：答案是否切中用户查询？
  |     +-- Answer Correctness（答案正确性）：答案是否与标准答案一致？
  |     +-- Answer Similarity（答案相似度）：与参考答案的语义重合度
  |
  +-- 噪声与鲁棒性 (Noise & Robustness)
  |     +-- Noise Sensitivity（噪声敏感度）：无关上下文会对结果造成多大干扰？
  |
  +-- 多模态 (Multi-Modal, 2025+)
        +-- Multimodal Faithfulness（多模态忠实度）：论断是否由图像 + 文本共同支撑？
        +-- Multimodal Relevance（多模态相关性）：检索到的图像是否相关？
```

### RAGAS 忠实度（Faithfulness）底层工作原理

```
步骤 1：论断抽取 (Claim Extraction)
  答案："Revenue grew 15% in Q3, driven by APAC expansion
        and the new enterprise tier launched in July."
        （“第三季度营收增长 15%，主要受亚太区扩张以及 7 月推出的全新企业版推动。”）

  抽取出的论断：
    c1: "Revenue grew 15% in Q3"（第三季度营收增长 15%）
    c2: "Growth was driven by APAC expansion"（增长受亚太区扩张推动）
    c3: "Growth was driven by the new enterprise tier"（增长受新企业版推动）
    c4: "The enterprise tier was launched in July"（企业版于 7 月推出）

步骤 2：证据匹配（逐条论断核验）
  c1: 在上下文片段 3 中找到依据 --> SUPPORTED（有支撑）
  c2: 在上下文片段 1 中找到依据 --> SUPPORTED（有支撑）
  c3: 未在任何上下文中找到    --> UNSUPPORTED（无支撑）
  c4: 上下文写的是“8 月”而非“7 月” --> CONTRADICTED（相矛盾）

步骤 3：得分计算
  Faithfulness = 有支撑的论断数 / 总论断数 = 2 / 4 = 0.50
```

### RAGAS 上下文精确率（Context Precision）工作原理

```
  按检索器打分排序后的检索片段：
    排名 1：关于 Q3 营收的片段    --> 相关 (v_1 = 1)
    排名 2：关于公司历史的片段    --> 不相关 (v_2 = 0)
    排名 3：关于 Q3 支出的片段    --> 相关 (v_3 = 1)
    排名 4：关于办公地点的片段    --> 不相关 (v_4 = 0)

  Context Precision@K：
    Precision@1 = 1/1 = 1.0
    Precision@2 = 1/2 = 0.5
    Precision@3 = 2/3 = 0.67
    Precision@4 = 2/4 = 0.5

  平均精确率 (Average Precision) = (1.0*1 + 0.5*0 + 0.67*1 + 0.5*0) / 2
                                 = (1.0 + 0.67) / 2 = 0.835
```

### RAGAS 无参考指标 vs. 真值（Ground-Truth）指标

| 指标 | 是否需要真值（Ground Truth）？ | 度量内容 |
|--------|-------------------|------------------|
| Faithfulness（忠实度） | 否 | 论断是否由上下文支撑 |
| Context Relevance（上下文相关性） | 否 | 检索片段的相关性 |
| Answer Relevance（答案相关性） | 否 | 答案是否切中查询 |
| Context Recall（上下文召回率） | **是** | 对参考答案所需信息的覆盖程度 |
| Answer Correctness（答案正确性） | **是** | 与参考答案的匹配程度 |
| Answer Similarity（答案相似度） | **是** | 与参考答案的语义重合度 |

**核心洞察**：在快速迭代阶段，优先使用无参考指标（忠实度、上下文相关性、答案相关性）。一旦构建起黄金测试集（Golden Test Set），再引入基于真值的指标用于回归测试。

---

## 组件级评测 <a id="component-level-evaluation"></a>

RAG 三元组用于对系统进行端到端评测，而组件级评测（Component-Level Evaluation）则将各个阶段隔离出来，以便精准定位故障点。

### 检索器评测（Retriever Evaluation）

```
  查询集（100+ 条已知相关文档的查询）
        |
        v
  运行检索器 --> 输出每条查询的检索文档列表
        |
        v
  与真值相关性标签（Ground Truth）进行对比
        |
        v
  评测指标：
    +-- Recall@K：相关文档中有多大比例进入了前 K 名？
    +-- MRR（Mean Reciprocal Rank，平均倒数排名）：第一个相关文档排在多靠前的位置？
    +-- NDCG@K（归一化折损累计增益）：按相关性质量加权的排序指标
    +-- Precision@K：前 K 名结果中有多大比例是相关的？
```

**关键检索器基准线**：

| 指标 | 最低门槛 | 良好 | 优秀 |
|--------|------------------|------|-----------|
| Recall@10 | 0.70 | 0.85 | 0.95+ |
| MRR | 0.50 | 0.70 | 0.85+ |
| NDCG@10 | 0.50 | 0.70 | 0.85+ |
| Precision@5 | 0.40 | 0.60 | 0.80+ |

### 将 Embedding 模型与索引（Index）解耦评测

一次检索漏召（retrieval miss）可能有两个不同的责任方，它们需要截然不同的测试方法：

| 排查问题 | 评测指标 | 所需真值（Ground truth） | 失败后的修复方向 |
|----------|--------|--------------|-----------------|
| **Embedding 模型**是否把正确的文本块排在了前面？ | 基于**精确（暴力）kNN** 的 Recall@K | 人工标注的相关性标签 | 更换模型、调整分块策略（chunking）、上下文增强（contextualization） |
| **ANN 索引**是否返回了与精确 kNN 一致的结果？ | ANN Recall@K 对比精确 kNN | 精确近邻结果，无需人工标签 | 调整索引参数（`ef`、`probes`）、量化策略、重打分（rescoring） |

在同一组查询上同时运行这两项测试。如果精确 kNN 的召回率表现良好，而 ANN 召回率只有 0.85，那么升级 Embedding 模型于事无补。向量量化（Quantization）更是让这项对比测试成为必选项：2026 年各大向量数据库新增的 1 至 4-bit 基于旋转的量化方案（如 Qdrant TurboQuant 与 Turbo4、Weaviate 4-bit RQ 预览版）均是以召回率换取内存占用，目前大多作为可选开启或预览特性，而非默认配置。

对于规模庞大到无法人工标注的索引行为测试，可以使用自带精确真值的开源基准数据集。Qdrant-FineWeb-10B（2026 年 9 月 1 日发布）包含 100.7 亿条稠密向量（dense vectors）、100.7 亿条稀疏向量（sparse vectors）以及 10 万条带有精确 Top-1,000 近邻真值的查询；其配套的 PubMed-Multi-Vector 数据集则在同一语料库上对比了稠密检索、稀疏检索和 ColBERT 风格检索。向量数据库厂商在 1000 万向量、浅层 top-k 且无过滤条件下的延迟宣传，几乎无法反映十亿级规模下带过滤条件的 top-100 查询的真实表现。

**公开榜单只是先验参考，而非最终选型结论。** 当模型训练数据与公开测试集存在重叠时，MTEB 分数容易虚高。由 MTEB 团队于 2025 年 10 月推出的 RTEB 将公开数据集与维护者持有且不公开的留出集（private held-out sets）混合评测，因而更适合作为初筛过滤器；据 NVIDIA 报告，其开源权重模型 Nemotron 3 Embed 8B（采用 OpenMDW-1.1 协议）在 RTEB 多语言榜单中以 78.5 分位列第一（厂商于 2026 年 7 月公布）。正确的做法是从 RTEB 中筛选候选名单，再放到你自己的黄金测试集上拍板决定。

### 生成器评测（Generator Evaluation）

通过固定检索上下文、仅改变生成环节，从而隔离评测生成器本身的表现。

```
  固定上下文（已知相关的文本块）
  + 用户查询
        |
        v
  运行生成器 --> 生成答案
        |
        v
  评测指标：
    +-- Faithfulness（忠实度，RAGAS）：是否严格立足于上下文？
    +-- Completeness（完整性）：是否覆盖了上下文中的所有相关信息？
    +-- Conciseness（简洁性）：表达是否足够精炼？
    +-- Format Compliance（格式遵循度）：是否符合预期的输出格式？
    +-- Citation Accuracy（引用准确性）：标注的引用是否指向了正确的文本块？
```

### 重排器评测（Reranker Evaluation）

```
  用户查询 + 初始检索结果（例如 BM25 返回的 Top 100）
        |
        v
  运行 Reranker --> 重排后的结果
        |
        v
  评测指标：
    +-- NDCG 提升幅度：重排是否把相关文档推到了更靠前的位置？
    +-- 召回保留率（Recall preservation）：重排是否误删或遗漏了相关文档？
    +-- 延迟开销（Latency）：重排给单次查询增加了多少耗时？
```

---

## 面向 RAG 的 LLM-as-Judge <a id="llm-as-judge-for-rag"></a>

使用一个 LLM 来评测另一个 LLM 的输出，是当前主流的评测范式。它能够在人工评测无法企及的规模上扩展，但也存在已知的固有偏见。

### 工作机制

```
  评测 Prompt 模板：
  +------------------------------------------------------------------+
  | 你正在评测一个 RAG 系统。已知以下信息：                               |
  | - 用户查询 (User Query): {query}                                  |
  | - 检索上下文 (Retrieved Context): {context}                        |
  | - 生成答案 (Generated Answer): {answer}                           |
  |                                                                    |
  | 请按 1-5 分制对以下维度进行评分：                                     |
  | 1. 忠实度 (Faithfulness)：答案中的所有论断是否均由上下文支撑？          |
  |    （1=完全幻觉，5=完全有据可依）                                      |
  | 2. 相关性 (Relevance)：答案是否回应了用户的提问？                      |
  |    （1=完全跑题，5=直接切中问题）                                      |
  | 3. 完整性 (Completeness)：答案是否涵盖了上下文中的所有相关信息？       |
  |    （1=遗漏关键信息，5=全面详尽）                                      |
  |                                                                    |
  | 请以 JSON 格式输出各项分数及简短的打分理由。                           |
  +------------------------------------------------------------------+
```

### 已知偏见与缓解策略

| 偏见类型 | 具体表现 | 缓解策略 |
|------|-------------|------------|
| **冗余偏见（Verbosity）** | LLM 评委倾向于给更长的答案打高分 | 按答案长度对分数进行归一化；增加简洁度惩罚项 |
| **自我偏好（Self-preference）** | GPT-4 会给 GPT-4 生成的答案打更高分 | 使用与生成器不同的模型作为评委（Judge） |
| **位置偏见（Position）** | 在 A/B 对比中倾向于给靠前的选项打高分 | 随机打乱候选答案的呈现顺序 |
| **迎合偏见（Sycophancy）** | 评委倾向于迁就或认同被测系统的输出 | 使用带有明确细则的结构化评分标准（rubrics） |
| **宽松偏见（Leniency）** | LLM 很少打出低于 3/5 的低分 | 用二元判定（通过/不通过）替代李克特量表（Likert scales） |

### LLM-as-Judge 最佳实践

1. **优先使用二元判定而非连续打分**：相较于“请按 1-5 分评价支撑程度”，“该论断是否有上下文支撑？是/否（YES/NO）”的可靠性要高得多。
2. **拆解为原子化评测**：每次只评测一条单独的论断或一个独立的维度。
3. **强制要求给出证据**：要求评委引用支撑或反驳每条论断的具体上下文段落。
4. **与人工判断进行校准**：抽取 100+ 条样本同时交由 LLM 和人类评审员打分，计算 Cohen's Kappa 一致性系数，目标应大于 0.7。
5. **用强模型做校准，用小模型扛流量**：用前沿大模型（如 Claude Opus 5.5、GPT-6 Sol）跑人工一致性校准集与 CI 评测；待小模型在该校准集上的判定结果与前沿评委一致后，再将其用于线上抽样流量的评测。切勿使用与生成答案相同的模型来担任评委。
6. **锁定并版本化评委模型**：更换评委模型等同于更改评测指标定义。Claude Sonnet 4.5 将于 2026 年 11 月 30 日退役（涵盖 Claude API 与 Foundry），Claude Haiku 4.5 也将于 11 月 15 日在 Foundry 上退役，因此正在使用这两款模型做评测的团队本季度必须完成切换。最直接的小模型替代品 Claude Haiku 5.5（已于 10 月 7 日全面可用）同样会改变指标口径：它会拒绝 `temperature`、`top_p`、`top_k` 以及 assistant prefill 参数并直接返回 400 错误，且其分词器（tokenizer）对相同文本计算出的 Token 数约多出 30%。在跨模型切换对比分数之前，务必重新运行人工一致性校准并重新确立基线阈值。

### 第三类评委层级：类型化决策模型（Typed Decision Models）

许多 RAG 检查本质上是二元判断（“该论断是否有依据？YES/NO”），2026 年兴起的一类新模型无需生成文本即可直接返回这类结果。TypeSafe 推出的 **Jev**（自 2026 年 9 月起开启抢先体验）能够以每百万输入 Token $0.042 的价格（输出不计费）直接返回带概率值的类型化决策（yes/no、多选或数值打分），并在发布两周内即被集成进 LangSmith、Langfuse、Braintrust、Opik 和 DeepEval。OpenAI 的 Decisions API 则是其官方第一方等价实现，同样仅按输入计费（详见 [Research Radar 主题 16](../RESEARCH-RADAR.md#16-decision-models-typed-answers-with-probabilities)）。

| | 前沿 LLM 评委 | 小型 LLM 评委 | 决策模型评委（Decision-model judge） |
|---|---|---|---|
| **代表模型** | Claude Opus 5.5、GPT-6 Sol | GPT-6 Luna、Claude Haiku 5.5 | Jev、OpenAI Decisions API |
| **输出形式** | 判定结论 + 书面理由 | 判定结论 + 理由 | 带概率的类型化决策；无解释理由，不支持弃权 |
| **适用场景** | 校准集、CI 评测、边界模糊样本 | 生产环境抽样流量 | 对 100% 全量流量执行二元论断核验 |
| **不适用场景** | 低成本大吞吐 | 最棘手的边缘案例 | 论断抽取、问题生成、开放式批判分析 |

比价格更重要的是独立性检验。2026 年 9 月的一项研究（Rao 与 Callison-Burch，arXiv 2609.29769）发现，基于评分细则的 LLM 评委成本是 Jev 的 16 至 325 倍，而在 27 组对比中两者的准确率至多只有 8 组存在显著差异；然而在 Jev 置信度最高却判断出错的样本上，约 96% 的 LLM 评委也重复了完全相同的错误答案，且没有任何级联方案（cascade）能比最佳单评委高出 2.7 个百分点以上。**从廉价评委升级到昂贵评委只能省钱（或权衡成本），并不能捕捉到相关性错误（correlated errors）。** 唯有人工标注的样本切片才能发现这类问题。此外，已报道的两项局限直接击中 RAG 场景：当输入包含无关上下文时准确率会下降（而长篇检索上下文恰恰充满无关片段），且某独立基准测试发现它在分级相关性（graded relevance）任务上表现较弱。在将其用于忠实度或上下文相关性打分前，务必在你自己的真实上下文长度下进行测试，并基于自身标注数据校准概率阈值：2026 年 10 月的一项基准测试（TypedBench，arXiv 2610.11392）发现，其测试的托管版决策模型存在系统性的置信度偏低（underconfident）现象。

---

## 构建黄金测试集（Golden Test Sets） <a id="building-golden-test-sets"></a>

黄金测试集是一套经过精心筛选、具备版本控制的 `(query, expected_context, expected_answer)` 三元组集合，是自动化回归测试的基准真值（ground truth）。

### 构建流程

```
  第 1 步：种子采集 (Seed Collection)
  +-------------------------------------------------------+
  | 从生产查询中获取源数据（日志、客服工单）                   |
  | 目标规模：200-500 条多样化查询                           |
  | 覆盖范围：涵盖全部主题、问题类型与难度等级                  |
  +-------------------------------------------------------+
            |
            v
  第 2 步：合成数据增强 (Synthetic Augmentation)
  +-------------------------------------------------------+
  | 使用 RAGAS 或 DataMorgana 基于语料库生成补充查询：        |
  |   - 简单事实类问题 (40%)                                |
  |   - 多跳推理类问题 (25%)                                |
  |   - 条件/对比类问题 (20%)                               |
  |   - 对抗/边缘测试案例 (15%)                             |
  +-------------------------------------------------------+
            |
            v
  第 3 步：人工标注 (Human Annotation)
  +-------------------------------------------------------+
  | 为每条查询标注：                                        |
  |   - 预期相关的文档 ID（用于检索评测）                     |
  |   - 参考答案（用于生成评测）                             |
  |   - 难度标签 (easy / medium / hard)                    |
  |   - 分类标签（主题、问题类型）                            |
  +-------------------------------------------------------+
            |
            v
  第 4 步：版本控制与冻结 (Versioning and Freezing)
  +-------------------------------------------------------+
  | 纳入版本控制管理 (golden_set_v3.json)                    |
  | 在每个评测周期内冻结（FREEZE）该测试集                    |
  | 严禁直接修改已冻结的测试集；如需更新请创建新版本            |
  +-------------------------------------------------------+
```

### 黄金测试集构成比例建议

| 问题类型 | 占比 | 评测目的 |
|--------------|-----------|---------|
| 简单事实类（Simple factual） | 40% | 基础基线：应当始终通过 |
| 多跳推理类（Multi-hop reasoning） | 25% | 测试跨文档检索与综合能力 |
| 对比分析类（Comparative） | 15% | 测试同时召回多个相关文档的能力 |
| 时效性相关（Temporal） | 10% | 测试对带版本号或日期的内容的处理能力 |
| 对抗性测试（Adversarial） | 10% | 测试鲁棒性（不可回答、超出知识库范围的问题） |

### 使用 RAGAS 生成合成测试集

```python
# 基于语料库生成合成测试查询（RAGAS 0.2+ API；
# 0.1 时代的 ragas.testset.generator / evolutions 导入路径已不复存在）
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from ragas.llms import LangchainLLMWrapper
from ragas.embeddings import LangchainEmbeddingsWrapper
from ragas.testset import TestsetGenerator
from ragas.testset.synthesizers import (
    SingleHopSpecificQuerySynthesizer,
    MultiHopSpecificQuerySynthesizer,
    MultiHopAbstractQuerySynthesizer,
)

generator_llm = LangchainLLMWrapper(ChatOpenAI(model="gpt-4o"))
generator_embeddings = LangchainEmbeddingsWrapper(
    OpenAIEmbeddings(model="text-embedding-3-large")
)
generator = TestsetGenerator(llm=generator_llm, embedding_model=generator_embeddings)

query_distribution = [
    (SingleHopSpecificQuerySynthesizer(llm=generator_llm), 0.40),
    (MultiHopSpecificQuerySynthesizer(llm=generator_llm), 0.35),
    (MultiHopAbstractQuerySynthesizer(llm=generator_llm), 0.25),
]
testset = generator.generate_with_langchain_docs(
    load_documents("./knowledge_base/"),
    testset_size=200,
    query_distribution=query_distribution,
)
# 关键原则：在将合成数据用作真值前，必须经过人工审核
testset.to_pandas().to_csv("golden_set_draft_v4.csv")
```

**警告**：合成测试集只是起点，而非终点。务必通过人工审核进行校验，避免沦为对生成模型自身固有模式（artifacts）的自我测试。

---

## 自动化回归测试（Automated Regression Testing） <a id="automated-regression-testing"></a>

每次对 RAG 流水线做出变更（更换 Embedding 模型、调整分块大小、修改 Prompt、替换 Reranker），都必须在部署前执行自动化回归测试。

### CI/CD 集成

```
  PR（RAG 变更）--> CI：加载黄金测试集 --> 运行流水线 --> 计算各项指标
                      --> 与基线对比 --> 跌幅 > 5% 则 FAIL（失败），> 2% 则 WARN（告警）
                      --> 将指标对比表格作为评论发布到 PR 下
```

### 质量门禁（Quality Gates）

| 指标 | 绝对最低阈值 | 回归退化告警阈值 |
|--------|-----------------|---------------------|
| Recall@10 | 0.85 | 较基线下降 5% |
| MRR | 0.70 | 下降 5% |
| Faithfulness（忠实度） | 0.80 | 下降 3% |
| Answer Relevance（答案相关性） | 0.75 | 下降 5% |
| Answer Correctness（答案正确性） | 0.70 | 下降 5% |

任何指标低于绝对最低阈值都会直接阻断 PR 合并；任何退化幅度超过回归阈值都会触发告警，并标记出具体发生退化的查询样本。

除了针对自身 PR 运行之外，还应定时对生产环境调度运行同一套评测套件。**锁定模型 ID 并不等于锁定模型行为**：2026 年 9 月 25 日，OpenAI 在保持模型 ID 不变的情况下修复了 GPT-6 Sol 和 GPT-6 Luna 中的一个图像编码 Bug，并通知客户重新运行图像相关评测。在此修复之前测得的依赖图像的 RAG 分数，反映的可能是模型缺陷而非你自身流水线的真实水平。模型别名（Aliases）同样会悄悄迁移：自 2026 年 10 月 8 日起，Google 将 `gemini-3.7-flash` 请求路由至 `gemini-3.8-flash`，并将 `gemini-3.5-flash` 路由至 `gemini-3.6-flash`——因此即便评测字符串配置依然正常运行，背后的实际模型早已更换。务必记录响应报文中所返回的实际模型版本号，而不仅仅是你请求时传入的模型名称。

---

## 生产环境监控 <a id="production-monitoring"></a>

离线评测必不可少，但远远不够。生产环境的用户查询往往与测试集存在差异，且随着语料库的演变，检索质量也可能随时间推移而退化。

### 关键生产信号

| 监控信号 | 检测目标 | 度量方式 |
|--------|----------------|----------------|
| **空检索率（Empty Retrieval Rate）** | 未检索到相关结果的查询 | Top-1 相似度低于阈值的查询占比 |
| **相似度得分漂移（Similarity Score Drift）** | Embedding 或语料库质量退化 | 持续追踪平均相似度趋势；出现下降时告警 |
| **忠实度抽样监控（Faithfulness Sampling）** | 生产环境中的幻觉率 | 对 5%-10% 的随机抽样请求运行 LLM-as-Judge |
| **用户反馈相关性（User Feedback Correlation）** | 离线/自动化指标是否贴合真实体验 | 将点赞/点踩数据与自动化评测得分进行对比 |
| **P99 延迟（Latency P99）** | 系统性能退化 | 追踪检索阶段 + 生成阶段的端到端延迟 |
| **Token 消耗量（Token Usage）** | 成本漂移 | 监控单次查询的平均上下文 Token 消耗 |

### 检索质量漂移（Retrieval Quality Drift）

当语料库发生变化而 Embedding、分块策略或 Prompt 未同步跟进时，就会出现漂移。四种常见场景包括：（1）新增文档使用了不同词汇体系，导致 Embedding 空间失配（修复方法：对受影响的文档集合重新生成 Embedding）；（2）用户查询模式迁移到了知识库尚未覆盖的新主题（通过监控空检索率即可及时发现）；（3）陈旧内容导致系统输出过时答案（应添加时效性元数据并在检索排序中优先倾斜近期文档）；（4）升级 Embedding 模型改变了相似度得分分布（模型变更后必须重新校准所有过滤与判定阈值）。

---

## 大规模评测成本 <a id="cost-of-evaluation-at-scale"></a>

LLM-as-Judge 评测能力强大，但开销高昂。理解其成本结构对于合理制定预算至关重要。

### 单次查询评测成本（完整 RAG 三元组）

按 2026 年 11 月 2 日公布的目录价格计算，假设 90% 为输入 Token、10% 为输出 Token（未计入推理 Token 消耗）：

| 指标 | LLM 调用次数 | Token 消耗 | Claude Opus 5.5 ($4 / $20) | Claude Sonnet 5.5 或 GPT-6 Sol ($2 / $10) | GPT-6 Luna 或 Claude Haiku 5.5 ($0.10 / $0.50) |
|--------|-----------|--------|----------------------------|-------------------------------------------|------------------------------------------------|
| Faithfulness（忠实度） | ~3 次（抽取 + 核验） | ~3k | $0.017 | $0.0084 | $0.00042 |
| Context Relevance（上下文相关性） | ~5 次（按片段逐一判断） | ~2.5k | $0.014 | $0.0070 | $0.00035 |
| Answer Relevance（答案相关性） | ~2 次（假设问题生成） | ~1.6k | $0.009 | $0.0045 | $0.00022 |
| **完整三元组** | **~10 次** | **~7k** | **~$0.04** | **~$0.02** | **~$0.001** |

Haiku 5.5 的上述定价仅适用于单条 Prompt（含缓存读写）不超过 100K Token 的情况。虽然评测 Prompt 远低于该上限，但它的分词器对同一段文本统计出的 Token 数量比 Haiku 4.5 多出约 30%，因此必须实测其 Token 消耗，不要想当然认为它与 Luna 持平。

还有两个因素会显著改变实际账单：首先，Claude Opus 5.5 无法关闭思考模式（thinking，默认强度为 `medium`），因此调用评委时应将其思考强度设为 `low`，并把推理 Token 计入统计；其次，二元核验类调用可以迁移到决策模型评委上（按 Jev 每百万输入 Token $0.042 计算，单次查询仅约 $0.0003），只将论断抽取与问题生成保留在生成式模型上运行。

### 规模化扩展策略

| 评测类型 | 执行频率 | 样本规模 | 评委模型 | 月度成本（按日均 1 万次查询计） |
|----------------|-----------|--------|-------------|-------------------------------|
| **CI 回归测试** | 每次 PR | 黄金测试集（500 条查询） | 前沿模型（Claude Opus 5.5 / GPT-6 Sol） | ~$20/次 |
| **夜间批处理** | 每日 | 随机抽取 1,000 条生产查询 | 小模型（GPT-6 Luna），Batch API | ~$15/月 |
| **生产抽样监控** | 实时 | 5% 流量（500 条/天） | 小模型（GPT-6 Luna） | ~$15/月 |
| **深度审计** | 每周 | 完整黄金测试集 + 归因分析 | 前沿模型，Batch API | ~$45/月 |

注：表中前沿模型行按 Claude Opus 5.5 价格计算；若采用 $2 / $10 定价的 GPT-6 Sol，对应成本大约减半。

**核心洞察**：与人工标注的开销相比，评委模型的调用账单微不足道；真正昂贵的错误，是放任一个与你的人工标注员判断不一致的廉价评委在线上跑。应当仅在确认小模型（GPT-6 Luna、Claude Haiku 5.5）在校准集上的结果与前沿评委一致后，才将其用于高吞吐的生产抽样；同时将 Claude Opus 5.5 或 GPT-6 Sol 留给 CI 门禁与深度审计。夜间和每周任务对实时性要求不高，完全可以走半价（50% 折扣）的 Batch API。

---

## 工具对比 <a id="tools-comparison"></a>

### 框架全景概览

| 工具 | 最适用场景 | 是否开源 | 核心优势 | 主要短板 |
|------|----------|------------|--------------|--------------|
| **RAGAS** | 快速开展 RAG 评测、合成测试数据 | 是 | 丰富的无参考指标，社区采用率高 | 指标打分缺乏解释理由；自 2026 年 2 月起无新提交（最新为 v0.4.3），需锁定版本 |
| **DeepEval** | CI/CD 集成、面向 LLM 的测试驱动开发（TDD） | 是 | 兼容 pytest，打分自带解释说明 | 初始配置与搭建较重 |
| **TruLens** | RAG 三元组评测、可观测性 | 是 | RAG 三元组概念的首创者，链路追踪体验好 | 社区迭代活跃度有所下降 |
| **UpTrain** | 生产环境监控、漂移检测 | 是 | 混合评测机制（LLM + 启发式规则），支持漂移告警 | 排序类指标精度相对偏低 |
| **Braintrust** | 团队协作、实验追踪对比 | 商业化 | 顶尖的 UI/UX 体验，实验对比功能强 | 高级特性需付费 |
| **LangSmith** | 链路追踪、评测、Trace 到微调的闭环 | 商业化 | 与 LangChain/LangGraph 深度集成；支持面向其他技术栈的 SDK 与 OTel 接入 | 自 2026 年 10 月 1 日起采用按用量计费的 LSU 定价（1 LSU = $1）；SaaS 扩展保留期 Trace 上限为 180 天（自 2026 年 9 月 14 日起）：不可替代审计日志 |
| **Langfuse** | 自托管链路追踪 + 评测 | 是 | 原生支持 OTel，数据可自由导出；Python SDK v5（2026 年 10 月 14 日发布；在 Python 3.11+ 上 `pip install langfuse` 现默认解析为 5.x，要求服务端版本 ≥ v4.59.0，且移除了 `api.scores_v3`、`set_current_trace_io()` 等 v4 接口，需锁定 `langfuse<5` 或迁移旧版代码） | 自托管需在 Postgres 之外额外运维 ClickHouse、Redis 和对象存储 |
| **Arize Phoenix** | 自托管链路追踪 + RAG 评测 | 源码可用（Elastic-2.0） | 原生支持 OTel，检索视图分析能力强 | 自 2026 年 10 月 1 日起并入 Dynatrace：需关注后续路线图与协议变化 |
| **Promptfoo** | CI 断言测试、红队安全测试（red-teaming） | 是（MIT） | 声明式测试套件；OpenAI 官方指定的 OpenAI Evals 迁移目标（后者将于 2026 年 11 月 30 日关停） | 现已归属 OpenAI（仍保持 MIT 协议）：需权衡供应商中立性 |

### 选型决策指南

```
  刚启动一个新的 RAG 项目？
    --> 选用 RAGAS 快速建立基线指标 + 生成合成测试集

  需要将 RAG 评测接入 CI/CD？
    --> 选用 DeepEval（无缝集成 pytest，将质量门禁写为测试断言）

  需要生产环境监控？
    --> 选用 UpTrain 或 Braintrust（漂移检测与告警）

  需要端到端可观测性？
    --> LangSmith 或 Braintrust（SaaS），Langfuse 或 Arize Phoenix（自托管、OTel）

  仍在依赖 OpenAI Evals？
    --> 该服务将于 2026 年 11 月 30 日正式关停：立即导出数据集、评分器与历史结果，
        并迁移至 Promptfoo 或自建评测框架

  需要构建高度定制化的评测流水线？
    --> 基于 LLM-as-Judge + RAG 三元组结构自行搭建
```

### 自定义评测器实现模式

自定义评测器的核心模式非常简洁：针对三元组的每个维度，执行二元 LLM-as-Judge 调用并汇总计算结果。

```python
# 伪代码：核心忠实度评测器（其余维度遵循完全相同的模式）

def evaluate_faithfulness(answer: str, context: str, judge) -> float:
    # 第 1 步：从答案中抽取出原子化的事实论断
    claims = judge.generate(f"List every factual claim as a JSON array:\n{answer}")

    # 第 2 步：对照上下文逐条核验每项论断（二元 YES/NO 判断）
    supported = sum(
        1 for claim in json.loads(claims)
        if "YES" in judge.generate(
            f"Is this claim supported by the context? YES or NO.\n"
            f"Claim: {claim}\nContext: {context}"
        ).upper()
    )
    return supported / max(len(json.loads(claims)), 1)
```

将同样的“先拆解、再判定（decompose-then-judge）”模式套用到上下文相关性（逐个文本块判断：“该片段是否与查询相关？”）和答案相关性（生成假设性问题，再计算其与原始查询的相似度）上即可。

---

## 系统设计面试视角

### 问：你部署了一个 RAG 系统，用户反馈回答有时会出错。你如何系统性地诊断并解决这一问题？

**高分回答：**

我会使用 RAG 三元组（RAG Triad）来定位并隔离失败模式：

1. **抽样失败查询**：收集 50-100 条用户标记为回答不佳的查询，并按失败类型进行分类。

2. **运行三元组评估**：
   - **上下文相关性（Context Relevance）低？** --> 检索问题。系统获取了错误的文档。修复方法：检查 Embedding 相似度得分，确认查询语言与文档语言是否一致，尝试混合检索（BM25 + 稠密检索），并添加 Reranker。
   - **扎根性（Groundedness）低？** --> 幻觉问题。尽管获得了优质的上下文，LLM 仍在编造内容。修复方法：强化系统提示词（“仅根据提供的上下文作答”），要求引用分块 ID（chunk ID）并对其进行校验，或切换至指令遵循能力更强的模型。降低 `temperature` 已不再是通用的调节手段：GPT-6 Astra 会拒绝传入 `temperature`，而最新的 Claude 模型也会拒绝非默认的采样参数。
   - **答案相关性（Answer Relevance）低？** --> 系统检索到了相关内容并忠实地进行了总结，但没有回答到实际问题。修复方法：改进查询理解（查询重写、HyDE），增加查询分类以路由到正确的索引。

3. **构建回归测试**：选取这 50 条失败查询，标注预期答案，并将其加入黄金测试集（Golden Test Set）。未来每一次流水线变更都必须通过这些测试用例。

4. **建立持续监控**：抽样 5% 的生产流量进行自动化评测。当忠实度（Faithfulness）降至 0.80 以下或上下文相关性降至 0.60 以下时触发告警。

核心洞察在于，“回答出错”并不是诊断结论，而只是一种表象。RAG 三元组能够将模糊的用户抱怨转化为具体、可落地的根因定位。

### 问：在没有标准参考答案（Ground Truth）的情况下，如何评测 RAG 系统？

**高分回答：**

这是真实业务中最常见的场景。我采用三层评测方法：

**第一层：无参考答案指标（第 1 天）**。RAGAS 的忠实度和上下文相关性指标不需要标准答案。它们能告诉你系统是否产生幻觉以及检索是否有效。你可以在任意查询上立即运行这些指标。

**第二层：合成黄金测试集（第 1 周）**。使用 RAGAS TestsetGenerator 基于你的语料库生成合成的 `(query, answer)` 对。这能为你提供答案正确性（Answer Correctness）和上下文召回率（Context Recall）的近似标准答案。随后对样本进行人工抽检以验证质量。

**第三层：基于生产流量构建的黄金测试集（第 1 个月）**。从生产日志中挖掘用户满意度高的查询（点赞、无追问），交由标注人员标注参考答案。由此构建的黄金测试集能够反映真实的使用模式，而非合成数据的分布。

其中的权衡在于准确性与速度。第一层能在数小时内给出反馈信号，但属于近似估计；第三层能提供真实的标准答案，但耗时数周。三层应并行推进，从第一层入手以获取即时反馈。

### 问：你的 RAG 评测流水线每天在 LLM 裁判（LLM Judge）调用上花费 500 美元。如何降低这一成本？

**高分回答：**

按降本效果排序，共有五项策略：

1. **分级裁判模型**：在验证小模型于校准集上与前沿裁判模型结论一致后，使用轻量级裁判模型（如 GPT-6 Luna，完整三元组评测约 $0.001/次查询）负责生产环境抽样评测（占总量的 90%）。将 Claude Opus 5.5（约 $0.04/次查询）或 GPT-6 Sol（约 $0.02/次查询）保留给 CI 回归测试和每周深度审计。凭借 20-40 倍的价格差，仅这一项就能削减远超 80% 的成本。

2. **智能抽样**：不要评测每一条查询。按查询类型和用户分群进行分层抽样，抽取 5% 的生产流量。在 CI 阶段，只运行黄金测试集（500 条查询），而不是全量合成测试集。

3. **结果缓存**：许多生产查询高度相似。对 `(query, context, answer)` 三元组做哈希并缓存评测结果。完全相同或高度近似的输入直接复用缓存得分。

4. **启发式预过滤**：在调用 LLM 裁判之前，先运行低成本的启发式检查。如果回答中包含“我不知道”（I don't know）或与上下文几乎无重叠（ROUGE-L < 0.1），则跳过昂贵的忠实度评测并直接赋值。

5. **批处理与决策模型**：将夜间和每周定时任务迁移至 Batch API（享 5 折优惠），并将二元论断校验（binary claim verification）迁移至类型化决策模型裁判（如 Jev 或 OpenAI 的 Decisions API）。不过不要指望决策模型能提升准确率：2026 年 9 月的一项研究发现，决策模型高置信度犯错的样本与 LLM 裁判高度重合，因此级联方案虽然省钱，但人工标注切片依然是验证质量的真正基准。

核心目标是将评测预算花在信号价值最高的地方：即需要 LLM 裁判进行细致推理的模糊边界案例，以及确保所有裁判模型保持可靠的人工标注基准。

---

## 参考文献

- Es et al. "RAGAS: Automated Evaluation of Retrieval Augmented Generation" (2023, arXiv:2309.15217)
- TruLens. "The RAG Triad" (2024)
- DeepEval. "Using the RAG Triad for RAG Evaluation" (2025)
- Confident AI. "RAG Evaluation Metrics" (2025)
- Microsoft. "The Path to a Golden Dataset" (2025)
- Prem AI. "RAG Evaluation: Metrics, Frameworks & Testing" (2026)
- Rao and Callison-Burch. "JEV vs. LLMs as Rubric Judges: Cheaper, Faster, and Wrong in the Same Places" (arXiv 2609.29769, 2026)
- MTEB 团队. "RTEB: Retrieval Embedding Benchmark" (2025 年 10 月)
- Qdrant. "Qdrant-FineWeb-10B" (2026 年 9 月)
- RAGAS 文档. "Testset Generation for RAG" (docs.ragas.io)

---

*上一篇：[多模态 RAG](12-multimodal-rag.md) | 下一篇：[大规模生产级 RAG](14-production-rag-at-scale.md)*
