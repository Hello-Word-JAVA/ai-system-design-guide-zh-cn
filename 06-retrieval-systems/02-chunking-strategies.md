# 切分策略（Chunking Strategies）

切分（Chunking）是将文档拆分为离散片段以供检索的过程。生产级流水线已经超越了盲目的固定长度切分，转向**结构感知和语义化的片段（structure-aware and semantic segments）**，如今延迟切分（Late Chunking）和上下文前置（Contextual Prepending）等较新技术也已纳入主流工具箱。

## 目录

- [检索与上下文的张力](#the-retrieval-context-tension)
- [递归结构切分](#recursive-structure-splitting)
- [语义切分](#semantic-chunking)
- [层级（父子）切分](#hierarchical-parent-child-chunking)
- [延迟切分与上下文化块向量](#late-chunking-and-contextualized-chunk-embeddings)
- [特定内容策略（代码、PDF、表格）](#content-specific-strategies)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## 检索与上下文的张力 <a id="the-retrieval-context-tension"></a>

| 维度 | 小切片（100t） | 大切片（1000t） |
|------|----------------|-----------------|
| **精确度（Precision）** | 高（精确匹配） | 低（语义被稀释） |
| **上下文（Context）** | 差（句子被截断） | 丰富（包含周边信息） |
| **存储开销（Storage）** | 高（向量数量更多） | 低（向量数量更少） |
| **延迟（Latency）** | 低（搜索更快） | 高（检索负载重） |

**黄金法则**：切片越小越有利于*查找（finding）*，切片越大越有利于*思考（thinking）*。使用**层级切分（Hierarchical Chunking）**即可兼得两者。

---

## 递归结构切分 <a id="recursive-structure-splitting"></a>

与其每 500 个字符机械切分一次，不如在逻辑边界处切分：
`[双换行符] > [单换行符] > [句号] > [空格]`。

**最佳实践**：使用 **Markdown 感知切分（Markdown-Aware Splitting）**。如果文档包含 `#` 标题，请确保将该标题前置（prepend）到*每一个*子切片（child chunk）中，以保留上下文（上下文切分，Contextual Chunking）。

---

## 语义切分 <a id="semantic-chunking"></a>

语义切分（Semantic Chunking）使用 Embedding 模型来检测“主题切换（topic shifts）”。

1. 将文本拆分为独立的句子。
2. 只要相邻句子的 Embedding 相似度保持在阈值（例如 0.82）以上，就将它们归为同一组。
3. 一旦相似度下降，便开启一个新的切片。

**细节权衡**：部分流水线会用**可学习的分割器（Learned Segmenter）**来替代固定阈值——即用一个小型模型扫描文本，并在每个语义断点处预测分隔符。这种方式无需针对每个语料库手动调优余弦相似度截断值，但已发表的切分基准测试结果显示，固定长度、递归切分和语义切分策略的表现波动很大，因此在为额外模型付费之前，务必先在自己的文档集上测量召回率（Recall）。

---

## 层级（父子）切分 <a id="hierarchical-parent-child-chunking"></a>

这是生产级 RAG 的行业标准方案。

- **流程**：
  1. 创建 1,500 个 Token 的“父切片（Parent chunks）”。
  2. 将每个父切片进一步拆分为 5 个 300 Token 的“子切片（Child chunks）”。
  3. **仅对子切片建立索引**。
  4. 检索时，若某个子切片命中，则将**完整的父切片上下文返回**给 LLM。
- **原因**：子切片体积小，向量数据库更容易实现精确匹配；而父切片能够提供充足的上下文，使 LLM 得以正确推理，避免因“上下文残缺（Broken Context）”引发幻觉。

---

## 延迟切分与上下文化块向量 <a id="late-chunking-and-contextualized-chunk-embeddings"></a>

层级切分是在*读取（read）*阶段修复上下文；另一种思路则是在*嵌入（embed）*阶段解决上下文问题，使每个切片向量从一开始就“知道”自己来自哪篇文档。

- **延迟切分（Late Chunking）**（Jina，2024）：先让长上下文 Embedding 模型处理整篇文档，再按每个切片的文本跨度（span）对 Token 向量进行池化（pool）。这样每个切片向量都以全文为条件生成，且无需额外的 LLM 调用。
- **上下文化块向量模型（Contextualized Chunk Embedding Models）**将这一能力封装成了 API。**voyage-context-4**（2026 年 6 月 29 日正式发布 GA；每百万 Token $0.12，32K 上下文窗口，内置自动切分）会为每个切片返回一个具备文档感知能力的向量；据 Voyage 官方报告，相比 voyage-context-3，其切片级检索提升了 +2.08%，文档级检索提升了 +1.4%（厂商自测数据）。Perplexity 的 **pplx-embed-v2-context** 系列（9B 和 0.6B 参数，MIT 协议，技术报告发布于 2026 年 10 月 28 日）会将同一文档的多个切片联合编码，且两个尺寸共享同一个 1024 维向量空间，因此你可以用 9B 模型建库索引、用 0.6B 模型进行查询。该版本取代了 9 月 25 日的预览版，而模型卡片明确指出预览版向量不得与后续正式版混用，因此如果你之前基于预览版构建了索引，请务必重新生成 Embedding。

与 Anthropic 风格的上下文前缀方案相比，其权衡在于：Embedding 侧的上下文感知无需按切片调用 LLM，但它仅对稠密检索（Dense Retrieval）有效。BM25 看到的仍然是裸切片文本，因此稀疏索引（Sparse Index）侧仍需保留标题前置策略。完整的成本对比请参阅[上下文检索](10-contextual-retrieval.md)。

---

## 特定内容策略 <a id="content-specific-strategies"></a>

### 1. 代码切分
- **策略**：使用 AST（抽象语法树，Abstract Syntax Tree）解析。
- **原则**：切勿在函数体中间截断。将 import 语句和类声明与其所属方法保留在一起。

### 2. 表格切分
- **策略**：使用 Markdown 格式表示表格。
- **现代模式**：“摘要化表格（Summarized Tables）”。在向量数据库中存储表格的自然语言摘要用于检索匹配，但返回给 LLM 的是完整的 Markdown 表格。

### 3. PDF / 版面切分
- **策略 A，先解析再切分**：使用具备版面感知能力（layout-aware）的解析器（Docling、MinerU、Cohere Parse 或开源文档解析 VLM），按阅读顺序输出文本块，并将表格、图表和侧边栏作为独立的类型化元素输出。沿着这些块边界进行切分，确保图表和侧边栏绝不会混入正文之中。
- **策略 B，跳过文本切分**：直接使用晚期交互模型（Late-Interaction Model，如 ColPali 系列）对每页图像进行向量化。由于页面本身*就是*基本单元，版面结构得以完整保留。参见[多模态 RAG](12-multimodal-rag.md)。
- **面向 Agent 的模式**：对于 Agentic RAG，可以考虑为 Agent 提供稳定的块定位符（block locators），而不是预先切好的固定切片。MinerU 4.0（2026 年 9 月 16 日发布）会返回形如 `doc:{id}/tier:{tier}/page:{page}/block:{block}` 的定位符，并采用渐进式方式读取长文档（先读前 10 页，再附带续读入口），从而让 Agent 自主导航整篇文档，并使引用能够精确指向可验证的具体内容块。

---

## 面试题 <a id="interview-questions"></a>

### Q：为什么带重叠（Overlap）的固定长度切分在生产系统中存在问题？

**高分回答：**
固定长度切分是“内容盲视（content-blind）”的。它经常在语义尚未结束时截断句子、破坏数学公式，并将标题与其正文描述拆散。虽然“重叠（Overlap）”（例如 10%）通过在相邻切片间复制 10% 的文本来缓解这一问题，但它并未解决核心缺陷：模型的注意力机制仍被迫从支离破碎的字符串中重构语义。现代流水线更倾向于使用**语义切分或逻辑切分（Semantic or Logical Chunking）**，因为它们能确保每个向量都代表一个“完整的语义单元（Complete Semantic Unit）”，从而显著提高检索精确度。

### Q：什么是“上下文检索（Contextual Retrieval）”（Anthropic 模式）？

**高分回答：**
上下文检索是指在生成 Embedding 和建立 BM25 索引之前，先为每个切片前置一段由 LLM 编写的简短上下文说明。例如，如果某个切片讨论的是“电池续航”，但它出自一份“2025 款 Model X 无人机”的用户手册，就会在该切片前加上类似 `本切片摘自 Model X 无人机手册的电池章节：` 的说明。这能确保“电池续航”对应的向量受到“无人机”上下文的影响，从而防止它在面对“手机电池”查询时被误检索出来。Anthropic 实测表明，仅靠上下文 Embedding 即可使 Top-20 检索失败率下降 35%，叠加上下文 BM25 后下降 49%，再结合重排（Reranking）则可下降 67%。

其代价是在数据摄取（ingestion）阶段需要为每个切片调用一次 LLM（借助对源文档的提示词缓存 Prompt Caching，成本其实很低）。2026 年的替代方案是采用上下文化块向量模型（如 voyage-context-4），它无需调用 LLM 就能获得文档感知向量，但对 BM25 没有任何帮助。我的默认选型方案是：对两类索引均采用标题前置，稠密检索使用 Embedding 侧上下文模型，仅针对在黄金评测集（golden set）上依然失败的文档类型启用 LLM 上下文化处理。

---

## 参考资料 <a id="references"></a>
- [Anthropic. "Introducing Contextual Retrieval"（2024 年 9 月）](https://www.anthropic.com/news/contextual-retrieval)
- [Günther 等. "Late Chunking: Contextual Chunk Embeddings Using Long-Context Embedding Models"（2024 年）](https://arxiv.org/abs/2409.04701)
- [Voyage AI. "voyage-context-4"（2026 年 6 月）](https://blog.voyageai.com/2026/06/29/voyage-context-4/)
- [MinerU 4.0 发布说明（2026 年 9 月）](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.0.0-released)
- [Smith 与 Troynikov. "Evaluating Chunking Strategies for Retrieval"（Chroma，2024 年 7 月）](https://www.trychroma.com/research/evaluating-chunking)
- [LangChain. "Text splitter integrations"（文档）](https://docs.langchain.com/oss/python/integrations/splitters)
- [LlamaIndex. "Node Parser Modules"（文档，语义与层级解析器）](https://developers.llamaindex.ai/python/framework/module_guides/loading/node_parsers/modules/)

---

*上一篇：[RAG 基础](01-rag-fundamentals.md) | 下一篇：[Embedding 模型](03-embedding-models.md)*
