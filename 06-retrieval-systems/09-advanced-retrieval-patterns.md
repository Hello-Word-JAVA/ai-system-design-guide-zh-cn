# 高级检索模式（Advanced Retrieval Patterns）

在基础检索之外，生产级 RAG 系统会采用专门的检索模式来弥合复杂查询与文档之间的语义鸿沟。这些模式是实现高精度搜索的“秘诀”，如今也越来越多地被内置到托管式 RAG 服务中。

## 目录

- [查询分解（Multi-Query）](#query-decomposition-multi-query)
- [假设文档嵌入（Hypothetical Document Embeddings, HyDE）](#hypothetical-document-embeddings-hyde)
- [上下文检索（Anthropic 模式）](#contextual-retrieval-the-anthropic-pattern)
- [迭代式文档增强（Iterative Document Enrichment）](#iterative-document-enrichment)
- [上下文内重排（In-Context Reranking）](#in-context-reranking)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## 查询分解（Multi-Query） <a id="query-decomposition-multi-query"></a>

复杂的用户查询往往属于“复合查询（Compound Queries）”。
- **用户**：“对比我们第三季度（Q3）和第四季度（Q4）的营收，并解释下滑的原因。”
- **分解结果**：
  1. “Q3 营收”
  2. “Q4 营收”
  3. “Q4 营收变动原因”
- **实现方式**：使用 LLM 生成这 3 个子查询，针对**所有**子查询检索数据库，并将结果聚合为上下文。

---

## 假设文档嵌入（Hypothetical Document Embeddings, HyDE） <a id="hypothetical-document-embeddings-hyde"></a>

查询语句很短，而文档篇幅较长。这种“非对称性（Asymmetry）”会导致检索失败。
- **模式**：
  1. 获取用户查询。
  2. 让 LLM 生成回答：“针对该问题写一段假设性的答案。”
  3. **对这段假设性答案进行 Embedding**，而非直接对原始查询做 Embedding。
- **原理**：假设性答案与真实文档处于相同的“向量邻域（Vector Neighborhood）”中，从而显著提高召回率。

---

## 上下文检索（Anthropic 模式） <a id="contextual-retrieval-the-anthropic-pattern"></a>

该模式由 Anthropic 于 2024 年 9 月发布，旨在解决**上下文稀释（Context Dilution）**问题。

- **痛点**：某个文本分块（Chunk）中可能写着“它的售价为 $200”，但如果缺少标题或上文，我们就无法知道“它”指的是“Widget-X”。
- **模式**：在数据摄取（Ingestion）阶段，针对每个 300 Token 的分块，让 LLM 生成一段 50–100 Token 的上下文说明（例如：“本分块介绍了 Widget-X 在北美市场的定价情况”），并将其拼接在分块开头，随后再同时进行 Embedding 和 BM25 索引。
- **收益**：根据 Anthropic 的实测数据，仅使用上下文 Embedding 即可将 Top-20 检索失败率降低 35%；加入上下文 BM25 后可降低 49%；再叠加 Reranker 后更是能降低 67%。
- **2026 年替代方案**：上下文化分块嵌入模型（voyage-context-4）无需逐分块调用 LLM 即可生成感知文档全局语义的分块向量，但仅对稠密检索（Dense）侧有效。完整剖析请参阅[上下文检索](10-contextual-retrieval.md)。

---

## 迭代式文档增强（Iterative Document Enrichment） <a id="iterative-document-enrichment"></a>

我们不再仅仅存储原始文档，而是同时存储经过“增强（Enriched）”的元数据。
- **摘要（Summary）**：为文档存储一段摘要。
- **问答生成（Q&A Generation）**：生成 5 个该文档能够回答的问题，并将这些问题与文档**一同**进行 Embedding。
- **现状**：许多高端 RAG 系统都会将生成的**“问题”**与分块文本一起嵌入，从而让简短的用户提问直接匹配存储的问题，而不是去匹配冗长的答案段落。

---

## 上下文内重排（In-Context Reranking） <a id="in-context-reranking"></a>

随着 1M Token 上下文窗口成为当前主流模型的标配（例如 Claude Opus 5.5 和 Sonnet 5.5、拥有 1.05M 窗口的 GPT-6 和 GPT-6.1 系列、Gemini 4 Argon，甚至在快速轻量级模型中也已普及，如 Gemini 3.8 Flash 和 Claude Haiku 5.5——不过 Haiku 在 Prompt 超过 100K Token 后会按 5 倍费率计费），**基于上下文重排（Rank-by-Context）**已成为一种切实可行的模式。
1. 检索出 Top 100 篇文档。
2. 将这 100 篇文档全部放入上下文窗口。
3. 向模型发出指令：“阅读这 100 篇文档，找出最相关的 5 篇，然后基于这 5 篇文档作答。”
- **优势**：该方案利用模型的**长上下文推理（Long Context Reasoning）**能力完成重排，无需额外引入独立的 Cross-Encoder 模型。
- **成本核查**：100 篇每篇 500 Token 的文档意味着单次查询需要 50K 输入 Token：在单价为 $2/1M Token 的模型（如 Claude Sonnet 5.5 或 GPT-6 Sol）上每次查询约需 $0.10；而在 Voyage rerank-3（$0.05/1M Token）上处理相同数量的 Token 仅需约 $0.0025——尚未计入输出 Token 的成本，两者就已存在 40 倍的差距。因此，应将该模式保留给低并发、强推理型查询，并将 Prompt 长度控制在长上下文计费阶梯阈值（Price Cliffs）以下（Claude Haiku 5.5 为 100K，含缓存 Token；OpenAI 为 272K 输入；xAI 为 200K），或者直接选用 Claude Sonnet 5.5 这类采用统一定价的模型。

---

## 面试题 <a id="interview-questions"></a>

### 问：为什么 HyDE（假设文档嵌入）在某些应用中存在风险？

**高分回答：**
HyDE 依赖于通过“幻觉式生成”一个基准答案来查找真实数据。如果用户的查询描述了某个不存在或逻辑上不可能成立的事物，LLM 仍然会编造出一段假设性答案。这可能会从数据库中拉取出“错误但语义相似”的数据，从而进一步强化模型最初的幻觉。标准的缓解措施是采用**混合策略（Hybrid approach）**：先使用原始查询执行一次检索（关键词检索），再使用 HyDE 查询执行一次检索，最后利用 **RRF（倒数排序融合）** 将两组结果合并。

### 问：什么是“非对称检索（Asymmetric Retrieval）”问题？

**高分回答：**
非对称检索指的是用户查询通常很短（3–10 个词），而文档分块通常很长（300–500 个词）这一现象。两者在向量空间中处于不同的统计分布，从而导致“距离偏差（Distance Bias）”。高性能系统通常采用**非对称编码器（Asymmetric Encoders）**（为查询和文档分别设置不同的前缀或独立模型），或者通过**查询扩展（Query Expansion）**（如 HyDE）将简短查询“扩充”为类似文档的分布，以此解决该问题。

如今，这种非对称性也成了一种成本优化杠杆。Voyage 4 和 Cohere Embed 5 均推出了共享同一向量空间的系列模型，使你可以用大模型为文档建立索引，而用小模型对查询进行编码。Qdrant 的 Constella 研究预览版更进一步：采用固定的 400M 参数 Stella 文档索引搭配 34.5M 参数的查询编码器，在保持约 91% BEIR-15 nDCG@10 指标的同时，将 CPU 延迟降低了 12 倍（厂商实测报告）。在高 QPS 场景下，查询编码位于请求热路径（Hot Path）上，而文档编码不在，因此应当把模型算力预算倾注在文档侧。

---

## 参考资料 <a id="references"></a>
- Gao et al. 《Precise Zero-Shot Dense Retrieval without Relevance Labels》（HyDE，2023/2024）
- [Anthropic. 《Introducing Contextual Retrieval》（2024 年 9 月）](https://www.anthropic.com/news/contextual-retrieval)
- LlamaIndex. 《Query Transformation Cookbook》（2025）

---

*上一篇：[Agentic RAG](08-agentic-rag.md) | 下一篇：[上下文检索](10-contextual-retrieval.md)*
