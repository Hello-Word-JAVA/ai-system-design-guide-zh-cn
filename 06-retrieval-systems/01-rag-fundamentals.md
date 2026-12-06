# RAG 基础

探讨 RAG 如何从朴素的向量检索演进为基于智能体（Agentic）和图谱（Graph-based）的检索。阐述何时选择 RAG 与长上下文（Long Context），以及导致生产环境故障的三大检索鸿沟（Retrieval Gaps）。

检索增强生成（Retrieval-Augmented Generation，RAG）是一种架构模式，旨在为 LLM 提供外部、可验证的上下文，使其回答有据可依（Grounding）。它已从“简单的向量检索”演进为多阶段推理流水线：混合检索（Hybrid Retrieval）、重排序（Reranking）、上下文分块（Contextual Chunking）以及 Agentic 循环如今已成为生产环境的标配。更深入的内容参见[分块策略](02-chunking-strategies.md)、[向量数据库](04-vector-databases.md)、[重排序策略](06-reranking-strategies.md)、[上下文检索](10-contextual-retrieval.md)、[ColBERT 延迟交互](11-late-interaction-colbert.md)以及 [GraphRAG 重构解析](07-graph-rag.md)。

## 目录

- [核心哲学：事实锚定 vs. 模型训练](#the-core-philosophy-grounding-vs-training)
- [RAG 分类体系](#the-rag-taxonomy)
- [RAG vs. 长上下文（混合时代）](#rag-vs-long-context-the-hybrid-era)
- [检索质量鸿沟](#the-retrieval-quality-gap)
- [投毒数据源](#poisoned-sources)
- [面试题](#interview-questions)
- [核心要点](#key-takeaways)
- [参考资料](#references)

---

## 核心哲学：事实锚定 vs. 模型训练 <a id="the-core-philosophy-grounding-vs-training"></a>

| 维度 | 微调（Fine-Tuning） | RAG |
| :--- | :--- | :--- |
| **知识类型** | 内化（权重） | 外置（上下文） |
| **更新周期** | 成本高（重新训练） | 成本低（对变更文档重新生成 Embedding） |
| **溯源能力** | 无（黑盒） | 明确（可提供引用来源） |
| **隐私合规** | 难以“遗忘”（Unlearn） | 易于过滤与删除 |

**经验法则**：微调用于塑造**形式（Form）**（风格、语气、句法）；RAG 用于提供**事实（Fact）**（知识、数据、事实锚定）。

---

## RAG 分类体系 <a id="the-rag-taxonomy"></a>

生产级 RAG 系统按其“智能体深度（Agentic Depth）”进行分类：

### 1. Naive RAG（先检索后生成）
- **流程**：用户查询 -> 向量检索 -> Top-K -> LLM。
- **状态**：由于存在“检索鸿沟”且精确率低，已在生产环境中淘汰。

### 2. Advanced RAG（多阶段）
- **流程**：查询转换（Query Transformation）-> 混合检索（Hybrid Search）-> 重排序（Reranking）-> LLM。
- **核心细节**：使用 **RRF（倒数排序融合，Reciprocal Rank Fusion）** 将关键词检索结果与语义检索结果结合。

### 3. Agentic RAG（基于循环）
- **流程**：Agent 分析查询 -> 决定检索哪些工具或索引 -> 评估结果 -> 若信息缺失则重新检索。
- **代表技术**：Self-RAG、Corrective RAG（CRAG）。

### 4. GraphRAG（结构化上下文）
- **流程**：提取实体/关系 -> 构建知识图谱（Knowledge Graph）-> 遍历图谱以发现“关联知识”。
- **优势**：解决“聚合类问题（Aggregative Questions）”（例如，“汇总 50 份文档中的所有法律风险”）。

按智能体深度划分的四种变体：

```mermaid
flowchart TD
    A["用户查询"] --> B{"RAG 变体"}
    B -->|Naive| C["向量检索"]
    C --> CG["LLM 生成"]
    B -->|Advanced| D["查询改写"]
    D --> E["混合检索"]
    E --> F["重排序"]
    F --> FG["LLM 生成"]
    B -->|Agentic| G["Agent 分析查询"]
    G --> H["选择索引或工具"]
    H --> I["检索"]
    I --> J{"是否充足"}
    J -->|否| G
    J -->|是| JG["LLM 生成"]
    B -->|GraphRAG| K["提取实体"]
    K --> L["遍历知识图谱 (KG)"]
    L --> LG["LLM 生成"]
```

---

## RAG vs. 长上下文（“混合时代”） <a id="rag-vs-long-context-the-hybrid-era"></a>

前沿模型的上下文窗口（Context Window）已稳定在约 **1M tokens**：Claude Opus 5.5、Sonnet 5.5 和 Fable 5.1 为 1M，GPT-6 系列为 1.05M，Gemini 4 Argon 为 1M（与输出共享），甚至快速档的 Gemini 3.8 Flash 也达到 1,048,576 输入 tokens。Gemini 1.5 时代的 2M 窗口并未成为行业常态。2026 年发生改变的不是窗口大小，而是**重复读取上下文的价格**。

- **上下文内 RAG（In-Context RAG，ICR）**：对于规模较小、内容稳定的语料库，跳过向量数据库，直接将所有内容放入已缓存的 Prompt 前缀中。
- **Prompt 缓存（Prompt Caching）** 对重复读取的 tokens 提供折扣，但如今不同模型的折扣差异显著：多数模型的缓存读取价格为输入价格的 0.1x，Claude Opus 5.5、Claude Sonnet 5.5（于 2026 年 10 月 7 日从 0.1x 下调）、GPT-6.1 Sol 和 GPT-6.1 Terra 为 0.05x，而 Claude Fable 5.1 低至 0.025x（每 1M tokens $0.25，对比标价 $10）。但你仍需支付缓存写入费用：OpenAI 在 GPT-5.6 及更高版本上的 30 分钟缓存以及 Anthropic 的 5 分钟 TTL 均为 1.25x，Anthropic 的 1 小时 TTL 为 2x，OpenAI 的 12 小时选项（于 2026 年 10 月 20 日新增）为 2.5x。只有当语料库被重复读取的频率高到足以摊销昂贵的写入成本时，更长的 TTL 才划算。
- **长上下文阶梯计价悬崖（Long-context cliffs）**：一旦输入超过 272K tokens，OpenAI 会对**整个请求**按长上下文费率计费（输入与缓存为 2x，输出为 1.5x；GPT-6 Sol 从 $2/$10 跳涨至 $4/$15）；一旦 Grok Prompt 达到 200K，xAI 会对每个 token 翻倍计费；Gemini 3.1 Pro Preview 在超过 200K 后从 $2/$12 上调至 $4/$18。Anthropic Claude 4.6 及更新版本在 1M 以内保持费率平坦，但有一个例外：一旦 Prompt 超过 100K tokens，Claude Haiku 5.5 会对整个请求按 $0.50/$2.50 计费，而非 $0.10/$0.50，且缓存读取与写入均计入该长度。在 GPT-6 Sol 上，273K tokens 的 Prompt 成本大约是 272K 的两倍；在 Haiku 5.5 上，101K tokens 的 Prompt 成本大约是 100K 的五倍，因此务必将上下文控制在阈值以下，或改用检索。

### 盈亏平衡点已发生移动

若忽略缓存写入、输出 tokens 与延迟，将 **N** tokens 的已缓存语料库直接塞入上下文，其单次查询成本与发送 **k** 个新检索出的 tokens 相当的条件为：

```
N x cache_read_multiplier = k        =>        N_break_even = k / multiplier
```

以检索上下文为 5K tokens 为例（与[大规模生产级 RAG](14-production-rag-at-scale.md#the-cache-read-break-even) 采用相同假设）：

| 缓存读取倍率 | 示例模型（2026 年 11 月清单） | 盈亏平衡缓存语料规模 |
|---|---|---|
| 0.1x | Haiku 5.5、GPT-6 Sol 及大多数其他模型 | ~50K tokens |
| 0.05x | Opus 5.5、Sonnet 5.5、GPT-6.1 Sol、GPT-6.1 Terra | ~100K tokens |
| 0.025x | Fable 5.1 | ~200K tokens |

若检索上下文翻倍（即 10K tokens 的分块），所有盈亏平衡点也随之翻倍。

低于盈亏平衡点时，上下文内方案的单次查询成本更低，且消除了检索漏召回这一故障模式。高于该点时，检索方案在成本上胜出，且差距随语料库规模扩大而拉大。有三项因素会把实际盈亏平衡点拉得比公式更低：前缀每次变更或过期时的缓存写入成本（查询频率低于缓存 TTL 的语料库会反复支付写入费用）、数十万 tokens 即使命中缓存依然存在的 Prefill 延迟，以及长上下文在“大海捞针（Needle-style）”问题上依然会出现的召回退化。请针对每个模型重新计算该平衡点，而不要套用固定 token 阈值；即使标价相同，更换模型也会改变这一数值。

**架构决策**：
- 语料库规模低于所用模型的盈亏平衡点、内容稳定且对所有用户可见：采用带缓存的**上下文内 RAG（In-Context RAG）**。
- 语料库规模高于盈亏平衡点、每小时变更或按用户进行权限控制：采用**标准 RAG（Standard RAG）**。仅凭每用户访问控制（Per-user ACL）就必须使用检索，因为共享的缓存前缀不能包含部分用户无权查看的文档。

在标准 RAG 与上下文内 RAG 之间做选择的决策树：

```mermaid
flowchart TD
    A["语料库规模 vs 盈亏平衡点<br/>k / 缓存读取倍率"] --> B{"处于什么区间"}
    B -->|远低于| C["上下文内 RAG<br/>使用 Prompt 缓存"]
    B -->|接近| D{"更新频率与访问控制列表 (ACL)"}
    D -->|稳定且共享| C
    D -->|每小时更新或每用户 ACL| E["标准 RAG"]
    B -->|高于，或超过 1M| E
    E --> F{"需要跨文档聚合"}
    F -->|是| G["GraphRAG"]
    F -->|否| H["Advanced 或 Agentic RAG"]
```

---

## 检索质量鸿沟 <a id="the-retrieval-quality-gap"></a>

“检索鸿沟（Retrieval Gap）”是导致 RAG 失败的首要原因。
- **鸿沟 1：语义失配（Semantic Mismatch）**：查询写的是“快车（fast cars）”，数据库里存的是“保时捷 911（Porsche 911）”。通过更优质的 Embedding 以及**交叉编码器重排序（Cross-Encoder Reranking）**来解决。
- **鸿沟 2：上下文缺失（Missing Context）**：相关信息确实在数据库中，但检索器（Retriever）漏掉了它。通过**混合检索（Hybrid Search）**来解决。
- **鸿沟 3：迷失在中间（Lost-in-the-Middle）**：信息已在 Prompt 中，但 LLM 忽略了它。通过**上下文压缩（Context Compression）**并将最强证据置于最前（或两端）来解决。

---

## 投毒数据源 <a id="poisoned-sources"></a>

上述三大鸿沟都假设语料库是可信的。但对于基于互联网搜索的 Web-grounded RAG，情况并非如此。2026 年 9 月，研究人员 Ariel Simon（Vigilance Security）披露了一场攻击行动：攻击者在网上大量发布伪造的客服页面、帖子和 PDF，致使 ChatGPT、Gemini 和 Google AI Overviews 为达美航空（Delta）、汉莎航空（Lufthansa）、大通银行（Chase）和美国银行（Bank of America）等航空公司和银行返回钓鱼电话号码与虚假登录入口。整个过程没有任何“越狱（Jailbreak）”行为：检索器只是按部就班地完成了工作，把攻击者的页面排到了前面。

属于检索层而非 Prompt 层的防御手段包括：
- **将来源信誉作为排序特征**：对于同一实体，赋予官方域名和知名出版方比新近出现的低权威页面更高的权重。
- **面向高风险回答类型的已验证联系方式白名单**：对于客服电话、支付入口、登录 URL 等高风险信息，仅从经过审核的注册表中作答，否则拒绝回答并给出官网链接。
- **回答中的来源溯源**：在任何联系方式旁标明域名，以便用户识别是否匹配。

关于通过检索内容实施的间接提示词注入（Indirect Prompt Injection），参见 [LLM 安全](../12-security-and-access/01-llm-security.md)。

---

## 面试题 <a id="interview-questions"></a>

### Q：如果前沿模型已经支持 1M tokens 的上下文，为什么还要使用 RAG？

**高分回答：**
主要有四个原因：
1. **成本与延迟**：即使使用 Prompt 缓存，每次查询重读庞大语料库的成本仍为 `N x 缓存读取费率`，且数十万 tokens 的 Prefill 依然会增加 TTFT（首 Token 延迟，Time to First Token）。盈亏平衡的语料库规模大致等于检索 tokens 数除以缓存读取倍率：按 5K tokens 检索上下文计算，常见的 0.1x 倍率下约为 50K tokens，Claude Fable 5.1 的 0.025x 倍率下约为 200K tokens。超过这一规模，检索分块会更便宜。在 OpenAI 上，输入超过 272K 还会导致整个请求按 2x 输入和 1.5x 输出计费。
2. **时效性（Freshness）**：RAG 可以接入实时 API（股价、新闻）和已变更的文档，而无需重写并重新缓存一个庞大的前缀。
3. **规模（Scale）**：企业级数据集（如 SharePoint、TB 级日志）远超任何上下文窗口。RAG 充当过滤器，精准找出*应当*放入窗口的那 0.01% 相关数据。
4. **访问控制（Access control）**：缓存前缀会在所有命中它的用户之间共享。如果文档带有每用户粒度的权限，你无论如何都必须在检索阶段进行权限过滤。

### Q：什么是“Agentic RAG”？它与“Advanced RAG”有什么区别？

**高分回答：**
Advanced RAG 是一条**确定性流水线（Deterministic Pipeline）**（线性流程：改写 -> 检索 -> 重排序）。而 Agentic RAG 是一个**随机循环（Stochastic Loop）**。在 Agentic RAG 中，模型被赋予工具来自主决定*如何*检索。例如，如果 Agent 发现检索到的文档不相关，它可以决定转而“搜索 Google”或“查询 SQL 数据库”。本质上，它在检索前后增加了“推理步骤（Reasoning Step）”，以确保上下文足以回答该 Prompt。

---

## 核心要点 <a id="key-takeaways"></a>

- Naive RAG（向量检索 + Top-K + LLM）已在生产环境中淘汰；应以 Advanced RAG（混合检索 + RRF + 重排序）作为新的基线方案。
- 长上下文窗口并不会终结 RAG：即便在 1M 上下文下，成本、延迟、时效性、每用户权限和语料规模仍会迫使你回归检索方案。
- 根据盈亏平衡点而非固定阈值做选择：当语料低于“检索 tokens / 缓存读取倍率”（按 5K 检索上下文算，0.1x 时约 50K tokens，0.025x 时约 200K tokens）时，带缓存的上下文内方案胜出；高于该值时采用标准 RAG；聚合类问题则交由 GraphRAG。
- Web-grounded RAG 必须为客服电话等高风险回答配置来源信誉加权与白名单；投毒攻击瞄准的是排序机制，而非模型本身。
- 大多数 RAG 失败是检索失败，而非生成失败；在调优 Prompt 之前，请先排查三大检索鸿沟（语义失配、上下文缺失、迷失在中间）。
- Agentic RAG 与 Advanced RAG 的取舍本质上是随机循环与确定性流水线的取舍；仅当查询模式过于多样、固定流水线无法应对时，才采用 Agentic 方案。

---

## 参考资料 <a id="references"></a>
- Gao 等. "Retrieval-Augmented Generation for LLMs: A Survey" (2024 年更新版)
- [Edge 等. "From Local to Global: A Graph RAG Approach to Query-Focused Summarization" (Microsoft Research, 2024)](https://arxiv.org/abs/2404.16130)
- [Lee 等. "Can Long-Context Language Models Subsume Retrieval, RAG, SQL, and More?" (Google DeepMind, 2024)](https://arxiv.org/abs/2406.13121)
- [Anthropic. "Introducing Contextual Retrieval" (2024 年 9 月)](https://www.anthropic.com/news/contextual-retrieval)

---

*上一篇：[提示词注入防御](../05-prompting-and-context/08-prompt-injection-defense.md) | 下一篇：[分块策略](02-chunking-strategies.md)*
