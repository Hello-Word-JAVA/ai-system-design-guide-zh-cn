# Embedding 模型

Embedding 模型将文本转换为高维向量。当前技术前沿已经超越了静态的单向量表示，演进至**多分辨率（multi-resolution）、晚期交互（late-interaction）与多模态（multimodal）**嵌入，并在 2026 年进一步发展为**共享嵌入空间（shared embedding spaces）**——允许你使用一个模型构建索引，并用另一个模型执行查询。

## 目录

- [Embedding 前沿（Matryoshka）](#the-embedding-frontier-matryoshka-embeddings)
- [晚期交互（ColBERT v2）](#late-interaction-colbert-v2)
- [二值量化与 Int8 量化](#binary-and-int8-quantization)
- [模型选型标准](#model-selection-criteria)
- [共享与非对称嵌入空间](#shared-and-asymmetric-embedding-spaces)
- [多模态 Embedding（视觉 + 文本）](#multimodal-embeddings)
- [面试问题](#interview-questions)
- [参考资料](#references)

---

## Embedding 前沿：Matryoshka Embeddings <a id="the-embedding-frontier-matryoshka-embeddings"></a>

传统上，如果你将文本嵌入为 1,536 维向量，那么在检索时就必须使用全部 1,536 个维度。

**俄罗斯套娃表示学习（Matryoshka Representation Learning, MRL）**
- 模型在训练时会被引导将最重要的信息“存储”在最前面的几个维度中。
- **核心收益**：你可以按 1,536 维生成 Embedding，但仅索引一个较短的前缀（64 至 256 维）用于“快速初筛”阶段，随后再用完整的 1,536 维向量对 Top 结果进行精细重算。
- **效率表现**：初筛阶段的索引体积可缩小一个数量级。召回率损失取决于具体模型与截断维度（OpenAI 报告称 text-embedding-3-large 截断至 256 维时，表现仍优于 1,536 维的 ada-002），因此在确定前缀长度前，务必在自己的查询集上实测评估。

目前大多数主流 API 模型均经过了 Matryoshka 训练：Cohere Embed 5（256 至 2,048 维）、voyage-code-4（256 至 2,048 维）、gemini-embedding-2（128 至 3,072 维），以及通过 `dimensions` 参数控制的 OpenAI text-embedding-3 系列。

---

## 晚期交互：ColBERT v2 <a id="late-interaction-colbert-v2"></a>

标准 Embedding 属于“双编码器（Bi-Encoders）”（每个分块对应一个向量）。而 **ColBERT**（Contextualized Late Interaction over BERT，基于 BERT 的上下文晚期交互）采用了“Token 级”的方法。

- **原理**：ColBERT 并非为每个分块只存储 1 个向量，而是为**每个 Token** 存储 1 个向量。
- **交互方式**：在查询时，模型会将查询中的每个 Token 与文档中的每个 Token 进行比对（即“MaxSim”操作）。
- **现状**：ColBERT v2（以及面向文档和“页面即图像”场景的后续模型，如 ColPali、ColQwen2.5、ColNomic）通过 PLAID 索引实现了大幅压缩，使其具备了生产落地的可行性。它在“大海捞针”式的技术类精确查询中能够达到显著更高的准确率。
- **2026 年服务化路径**：通用向量引擎如今已可直接对多向量（multi-vector）数据建立索引，通常借助固定维度的 MUVERA 编码实现：例如 Milvus 3.0（EmbList 结合 DiskANN，2026 年 7 月）与 Weaviate（面向多向量集合的 MUVERA，并在 2026 年 10 月 7 日发布的 1.40.0 版本中扩展至基于磁盘的 HFresh 索引；其发行说明未给 HFresh 标注 GA 或 preview 标签，因此在生产依赖前请先确认其成熟度状态）。现在你不再需要专门搭建独立的 ColBERT 服务就能体验晚期交互。详见[晚期交互与 ColBERT](11-late-interaction-colbert.md)。

---

## 二值量化与 Int8 量化 <a id="binary-and-int8-quantization"></a>

直接存储 `float32` 向量的成本非常高昂。生产级索引高度依赖**量化（quantization）**，既可以由模型直接输出量化向量，也可以在数据库侧完成量化。

- **二值嵌入（Binary Embeddings）**：将向量转换为由 1 和 0 组成的比特序列。
  - **内存占用**：减少为原来的 1/32（降低 32 倍）。
  - **计算速度**：在现代 CPU 上，汉明距离（Hamming distance，基于异或 XOR 运算）的计算速度比余弦相似度（Cosine similarity）快 10 倍。
- **模型直出 Int8 与二值向量**：Cohere Embed 5（float、int8、binary）、voyage-code-4（float32、int8、uint8、binary）以及 Perplexity 的 pplx-embed-v2 preview（原生 int8）可直接返回量化后的向量，这些模型在设计之初就面向低比特量化使用，而非事后简单舍入。OpenAI 的 text-embedding-3 系列仅返回浮点数，因此需要在数据库侧进行量化。
- **数据库侧的低比特量化**：Qdrant TurboQuant 与 Turbo4、以及 Weaviate 4-bit Rotational Quantization 均会在标量量化（scalar quantization）前先施加随机旋转或哈达玛旋转（Hadamard rotation）；这两者均于 2026 年作为可选开启（opt-in）或预览特性发布，而非默认选项。Elasticsearch 的 BBQ 系列是个例外：它平均每个维度仅存储约 1 比特，并且从 9.4 版本起（在包含该特性的许可证下），DiskBBQ（`bbq_disk`）已成为浮点向量的默认索引类型。其底层原理与内存计算详见[向量数据库](04-vector-databases.md#low-bit-and-rotation-based-quantization)。

---

## 模型选型标准 <a id="model-selection-criteria"></a>

| 模型 | 提供方 | 特性 | 上下文长度 |
|------|--------|------|------------|
| **gemini-embedding-2** | Google | 原生多模态：支持文本、最多 6 张图像、最长 120 秒视频、音频、最多 6 页 PDF 及图文交错输入；128 至 3,072 维。自 2026 年 4 月起进入稳定版；用于替代纯文本模型 gemini-embedding-001（将于 2028 年 5 月 14 日下线） | 8,192 文本 Tokens |
| **Cohere Embed 5**（`embed-v5.0-pro` / `-fast`） | Cohere | 2026 年 9 月 30 日发布。支持文本、图像以及图文融合输入；Pro 与 Fast 共享同一向量空间；支持 float/int8/binary；每 100 万文本 Tokens 收费 $0.12 / $0.08 | 128K |
| **Voyage 4**（`voyage-4-large` / `voyage-4` / `voyage-4-lite`） | Voyage AI (MongoDB) | 2026 年 1 月 15 日发布。不同规格模型共享同一向量空间；每 100 万 Tokens 收费 $0.12 / $0.06 / $0.02；提供开源权重版 `voyage-4-nano` | 32K |
| **voyage-code-4** | Voyage AI | 2026 年 8 月 13 日发布。基于从 Pull Request 中挖掘的自然语言-代码配对数据训练，专为从 Bug 现象出发检索代码的 Agent 设计；每 100 万 Tokens 收费 $0.12 | 32K |
| **voyage-multimodal-3.5** | Voyage AI | 2026 年 1 月 15 日发布。支持文本、图像与视频交错输入；256 至 2,048 维；支持 float、int8 与 binary 输出 | 32K |
| **EmbeddingGemma 2** | Google（开源权重，Apache 2.0） | 2026 年 10 月发布。7.4 亿参数（2.7 亿文本编码器、1.7 亿视觉编码器、3.0 亿音频编码器）；将文本、代码、图像、视频与音频映射到同一个 768 维空间，支持 Matryoshka 截断至 512、256 或 128 维（在多模态数据上使用 128 维前需仔细验证）；MTEB multilingual v2 得分 61.36，MTEB code 得分 78.68（厂商自报数据；尚无 RTEB 评测得分） | 8K |
| **Nemotron 3 Embed 8B / 1B** | NVIDIA（开源权重，OpenMDW-1.1） | 2026 年 7 月 16 日发布。8B 版：支持可切片的 4,096 维，RTEB Multilingual 排名第一，得分 78.5（厂商自报数据）；1B 版：2,048 维，提供 NVFP4 量化变体 | 32,768 (8B) |
| **Qwen3-Embedding-8B** | 开源权重 | 经过指令微调，长文档表现出色；MTEB Multilingual 平均分 70.58，但目前榜首位置已易主 | 32K |
| **Llama-Embed-Nemotron-8B** | NVIDIA | 2025 年 10 月发布。多语言评测表现强劲，4,096 维；模型权重仅限非商业及科研用途许可 | 32K |
| **Cohere Embed v4** | Cohere | 多模态（文本 + 图像），支持 Matryoshka 与二值量化；目前仍可用，尚未宣布弃用 | 128k |
| **OpenAI text-embedding-3-large** | OpenAI | 通过 `dimensions` 支持 Matryoshka，3,072 维，每 100 万 Tokens 收费 $0.13，仅支持浮点输出。OpenAI 尚未发布更新的 Embedding 模型；目前并不存在所谓“text-embedding-4” | 8,192 |
| **BGE-M3** | 开源 | 多语言、多粒度（稠密向量 + 稀疏向量 + 晚期交互） | 8k |
| **Jina-Embeddings-v3** | Jina AI | 支持任务专属 LoRA 适配器与 Matryoshka；可搭配 Jina ColBERT 模型实现晚期交互 | 8k |

在公开基准测试上，开源权重模型（Nemotron 3 Embed、Qwen3、BGE）如今已能追平甚至超越商业 API。如果你需要托管基础设施和 SLA 保障，选择商业 API；如果在高并发体量下单次查询成本比最低延迟下限更重要，则选择开源权重模型。

**如何解读排行榜：**
- **优先参考 RTEB，而非仅看 MTEB 榜单。** RTEB（由 MTEB 团队于 2025 年 10 月推出）将公开数据集与维护者评估的私有留出集（held-out sets）混合使用，从而防范针对测试集刷榜（training on the test）。MTEB Multilingual 榜首已数次易主（先后为 Qwen3-Embedding-8B、llama-embed-nemotron-8b，以及自宣榜单中的 KaLM-Embedding-Gemma3-12B），因此应查看实时榜单，而非直接引用某个静态第一名。
- **不要用 LLM 替代 Embedding 模型。** 《The Embedder's Dilemma》（arXiv 2608.12875，2026 年 8 月）在 37 项类 MTEB 任务上对比了 10 个 LLM 与 26 个 Embedding 模型。二者在总体均值上几乎打平（最佳 LLM 为 77.6，最佳 Embedding 模型为 77.2），但为了达到同等效果，LLM 单轮基准测试的算力成本最高贵出 1,431 倍，且开源 LLM 在同一块 GPU 上的运行速度慢 2.5 倍至 736 倍。LLM 仅在重推理型检索上领先，而 Embedding 模型在分类任务上占优。这明确指出了 LLM 的正确定位：作为处理复杂查询的后期重排器（Reranker），而非第一阶段检索器。
- **面向 Agent 的代码检索是一个独立品类。** Agent 发出的查询往往像模糊的 Bug 报告，而不是精确的标识符。Voyage 报告称，在基于留出代码仓库构建的 19 项 Agentic 代码检索基准测试套件上，voyage-code-4 相比 voyage-code-3 提升了 +27.54%（厂商自报数据；独立 RTEB 评测结果尚待公布）。

---

## 共享与非对称嵌入空间 <a id="shared-and-asymmetric-embedding-spaces"></a>

过去的经典铁律是“更换新 Embedding 模型就意味着全量重建索引”。2026 年出现的两种模式打破了这一限制：

- **同一共享空间下的模型家族。** Voyage 4 系列与 Cohere Embed 5 Pro/Fast 经过联合训练，其输出向量可以互相兼容。你可以用大模型一次性为语料库建立索引（获得最佳文档表示），再用小模型服务在线查询（实现最低查询延迟与成本），或者在不改动索引的前提下在不同规格模型间迁移查询流量。
- **可替换的查询编码器（Swappable query encoders）。** Qdrant 的 Constella 研究预览版（2026 年 9 月 29 日）保持 Stella（400M）文档索引固定不变，仅替换查询编码器。Constella Nano（3,450 万参数）保留了 Stella 在 BEIR-15 上约 91% 的 nDCG@10 表现（0.5081 对比 0.5614），而 CPU 延迟降低了 12 倍（3.1 ms 对比 39.0 ms）；不含 Transformer 的纯 Token 查找编码器 Constella Zero 得分 0.4572，延迟仅 0.081 ms（厂商自报的研究预览数据）。

其约束在于：共享空间是由厂商定义的。你不能把 Voyage 索引与 Cohere 查询编码器混用，而且预览版模型通常会声明其向量与后续正式版不兼容（例如 Perplexity 在 2026 年 9 月推出的 pplx-embed-v2-context-9b-preview 就明确提示不兼容；10 月替代它的正式版 9B 与 0.6B 模型彼此共享同一空间，因此凡是用预览版建过索引的数据都必须重新生成 Embedding）。

---

## 多模态 Embedding <a id="multimodal-embeddings"></a>

纯文本 RAG 会静默丢弃图表、表格、架构图以及版面布局信号，而正确答案往往就藏在其中。现代技术栈将页面、截图和插图视为一等检索对象：

- **统一视觉-文本 Embedding**：Cohere Embed 5、voyage-multimodal-3.5 和 gemini-embedding-2 都能将图像与文本映射到同一个向量空间中，因此你可以直接用自然语言“紧急切断阀在哪里？”去检索工程原理图。在 ViDoRe V3 基准上，Cohere 报告称 Embed 5 Pro 得分为 85.8、Fast 为 84.5、voyage-4-large 为 83.7、Gemini Embedding 2 为 83.2，而 text-embedding-3-large 为 75.5（厂商自报数据）。voyage-multimodal-3.5 与 gemini-embedding-2 还支持在同一空间中处理视频，gemini-embedding-2 更进一步加入了音频支持。EmbeddingGemma 2（2026 年 10 月）以 7.4 亿参数、Apache 2.0 协议将全部四种模态带入了开源权重阵营，使无法将音频或视频发送至外部 API 的团队也能自托管一套共享向量空间。与云端托管模型相比，它的 8K 上下文和 768 维规格相对克制，切勿默认二者能力持平，务必在自有媒体数据上完成基准测试。
- **“页面即图像”结合晚期交互**：ColPali、ColQwen2.5 与 ColNomic 直接对每一页的渲染图像进行嵌入，绕过脆弱的 OCR 环节并完整保留视觉层级结构。
- **CLIP 系列模型**：在以图像为主的目录检索场景（如电商、媒体库）中依然实用，这类场景的核心信号正是图文对齐。

---

## 面试问题 <a id="interview-questions"></a>

### 问：Embedding 中的“词表失配（Vocabulary Mismatch）”问题是什么？

**高分回答：**
Embedding 依赖于训练阶段学到的语义空间。如果用户查询中包含较新的术语（例如在 Embedding 模型知识截止日期之后才发布的模型名称），而该词未出现在训练集里，模型可能会为其分配一个泛化的“AI”向量，从而丢失关键的细粒度语义。标准解法是采用**混合检索（Hybrid Search）**（利用 BM25 精准捕获特定关键词）搭配**交叉编码器重排（Cross-Encoder Reranking）**，后者通过同时审视查询与文档的 Token，能够更好地应对分布外（out-of-distribution）词汇。

### 问：为什么在 10 亿级向量索引中会选择 Matryoshka 模型？

**高分回答：**
如果用标准的 `float32` 1,536 维 Embedding 扩展到 10 亿条向量，HNSW 索引大约需要约 6TB 的高速内存，成本高到难以承受。借助 Matryoshka 模型，我可以先用前 128 维（并做二值量化）进行初筛检索。这能将内存占用降低 90% 以上，从而在便宜得多的硬件上召回“Top 1,000”候选集。接着，我只需读取这 1,000 个候选向量的全分辨率版本，即可完成最终的精排。

### 问：你需要升级一个 5 亿向量索引背后的 Embedding 模型，如何做到零停机平滑迁移？

**高分回答：**
首先，判断这次升级是否真的需要全量重算 Embedding：
1. **同一共享空间模型家族**（如 Voyage 4 不同规格之间、Cohere Embed 5 Pro 与 Fast 之间）：无需重建索引。直接将查询流量切换至新规格并进行 A/B 测试即可。
2. **跨模型升级**：必须全量重算 Embedding。按 5 亿个分块、每块约 500 Tokens 计算，总计达 2,500 亿 Tokens；按每 100 万 Tokens $0.12 估算，在批处理折扣前约需 $30,000，此外还要承受索引写入负载。请将其作为一项正式的数据迁移工程来做预算，而不要当成一次简单的配置变更。

针对全量重算迁移本身，我会执行**双写（dual-write）、回填（backfill）、影子读（shadow-read）、切流（cut over）**四步策略：新写入的数据同时写入新旧两个向量字段；后台任务按从旧到新的顺序回填新字段；影子链路并行查询新字段，并在黄金评测集上记录 recall@k；当新字段的效果追平或超越旧字段后，按租户逐步切换线上流量。如今的向量引擎也让这一流程更容易实现：例如 Milvus 3.0 支持在线新增列与回填，新 Embedding 只需作为新增字段即可。我还会保留旧字段，直到回滚窗口期结束。

如果由数据库代为生成 Embedding（如 MongoDB Atlas Automated Embedding、turbopuffer 原生 Embedding、Elasticsearch `semantic_text`），虽然省去了同步管道的维护，但模型版本控制权转移到了厂商手中，因此在选型敲定前，我会先核实厂商在模型变更时是如何处理重算与迁移的。

---

## 参考资料 <a id="references"></a>
- Kusupati 等. "Matryoshka Representation Learning"（2022 年 / 2024 年更新版）
- Khattab 与 Zaharia. "ColBERT: Efficient and Effective Passage Search via Contextualized Late Interaction over BERT"（2020）；Santhanam 等. "ColBERTv2: Effective and Efficient Retrieval via Lightweight Late Interaction"（2022）
- OpenAI. "New embedding models and API updates"（2024 年 1 月）
- [Google. Gemini Embedding 2 模型主页](https://ai.google.dev/gemini-api/docs/models/gemini-embedding-2)
- [Cohere. "Embed 5"（2026 年 9 月）](https://cohere.com/blog/embed-5)
- [Voyage AI. "voyage-4"（2026 年 1 月）](https://blog.voyageai.com/2026/01/15/voyage-4/) 与 ["voyage-code-4"（2026 年 8 月）](https://blog.voyageai.com/2026/08/13/voyage-code-4/)
- [NVIDIA. Nemotron 3 Embed 8B 模型卡片](https://huggingface.co/nvidia/Nemotron-3-Embed-8B-BF16)
- [Google. EmbeddingGemma 2 模型卡片](https://huggingface.co/google/embeddinggemma-2)
- ["The Embedder's Dilemma"（arXiv 2608.12875，2026 年 8 月）](https://arxiv.org/abs/2608.12875)

---

*上一篇：[分块策略](02-chunking-strategies.md) | 下一篇：[向量数据库](04-vector-databases.md)*
