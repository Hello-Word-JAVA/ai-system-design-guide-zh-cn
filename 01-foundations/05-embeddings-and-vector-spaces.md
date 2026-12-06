# Embedding 与向量空间

Embedding 是能够捕获文本语义的稠密向量表示（Dense Vector Representation）。它是 RAG 系统、语义检索（Semantic Search）以及众多 AI 应用的核心基石。

## 目录

- [什么是 Embedding](#what-are-embeddings)
- [Embedding 模型架构](#embedding-model-architectures)
- [训练目标](#training-objectives)
- [距离度量](#distance-metrics)
- [Embedding 模型对比](#embedding-model-comparison)
- [Matryoshka 与自适应维度](#matryoshka-and-adaptive-dimensions)
- [延迟分块与延迟交互](#late-chunking-and-late-interaction)
- [面向大规模场景的量化](#quantization-for-scale)
- [工程实践考量（批处理、缓存）](#practical-considerations)
- [Embedding 漂移与版本管理](#embedding-drift-and-versioning)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## 什么是 Embedding <a id="what-are-embeddings"></a>

Embedding 将离散文本（词、句子、文档）映射到连续向量空间中，在这个空间里，语义上的相似性对应着几何空间中的邻近性。

**核心特性：**
- 语义相近的文本在空间中彼此靠近
- 语义关系可以通过向量运算来编码（`king - man + woman = queen`）
- 能够通过近似最近邻（Approximate Nearest Neighbor, ANN）算法实现高效的相似度检索

**思维模型：**
可以把 Embedding 想象成超高维空间中的坐标点。维度大小（512 到 4096 维）决定了表达能力。每个维度都会捕获某种语义侧面，但单个维度本身并不具备可解释性。

---

## Embedding 模型架构 <a id="embedding-model-architectures"></a>

### 词 Embedding（历史演进）

早期方法对单个词进行向量化：

| 模型 | 年份 | 方法 | 局限性 |
|-------|------|----------|------------|
| Word2Vec | 2013 | Skip-gram、CBOW | 静态表示：`"bank"` 在所有上下文中都相同 |
| GloVe | 2014 | 共现矩阵（Co-occurrence matrix） | 静态表示 |
| FastText | 2017 | 子词 Embedding（Subword embeddings） | 静态表示，但可处理未登录词（OOV） |

**核心局限性：** 同一个词无论处于何种上下文，得到的 Embedding 都完全相同。

### 上下文 Embedding（Contextual Embeddings）

基于 Transformer 的模型能够生成上下文相关的 Embedding：

```python
# 静态 Embedding（Word2Vec）
embed("bank") = [0.1, 0.3, ...]  # 始终为同一向量

# 上下文 Embedding（BERT）
embed("river bank") = [0.1, 0.3, ...]   # 地理含义（河岸）
embed("bank account") = [0.5, 0.2, ...]  # 金融含义（银行账户）
```

### 句子/文档 Embedding

在检索场景中，我们需要对整段文本进行向量化：

| 方法 | 实现方式 | 优点 | 缺点 |
|----------|--------|------|------|
| 均值池化（Mean pooling） | 对所有 Token 的 Embedding 取平均 | 简单直接 | 会丢失部分信息 |
| CLS Token | 使用 `[CLS]` Token 的 Embedding | BERT 的标准做法 | 可能无法充分捕获全文语义 |
| 末位 Token（Last token） | 使用最后一个 Token | 适用于解码器（Decoder）模型 | 存在位置偏置（Position bias） |
| 可训练池化（Trained pooling） | 学习池化权重 | 质量更高 | 需要额外训练 |

现代 Embedding 模型是专门针对句子/文档向量化进行训练的，而不仅仅是从语言模型简单改造而来。

### 双编码器架构（Bi-Encoder）

标准的检索 Embedding 架构：

```
文档 -> 编码器 (Encoder) -> 文档 Embedding
查询 -> 编码器 (Encoder) -> 查询 Embedding

相似度 = cosine(doc_embedding, query_embedding)
```

**特性：**
- 文档可以预先计算并建立索引
- 查询 Embedding 在查询时实时计算
- 配合 ANN 算法，每个文档的相似度计算复杂度为 O(1)

### 交叉编码器架构（Cross-Encoder）

另一种将查询与文档放在一起处理的架构：

```
[查询, 文档] -> 编码器 (Encoder) -> 相关性分数
```

**特性：**
- 精度更高（能够同时看到查询和文档）
- 无法预先计算：对 n 个文档进行推理的复杂度为 O(n)
- 用于重排序（Reranking），而非初筛检索（Retrieval）

当前的 Reranker 支持高达 32K Token 的输入，因此候选对象可以是长章节或短文档，而不必局限于 512 Token 的段落：代表模型包括 Cohere Rerank 5（Pro 每百万 Token $0.05，Fast 每百万 Token $0.02）、Voyage rerank-3 与 rerank-3-lite（同样为 $0.05 与 $0.02），以及开源权重的 Qwen3-Reranker-8B 和 Qwen3-VL-Reranker（Apache 2.0 协议，支持多模态）。参见[重排序策略](../06-retrieval-systems/06-reranking-strategies.md)。

---

## 训练目标 <a id="training-objectives"></a>

### 对比学习（Contrastive Learning）

大多数现代 Embedding 模型都采用对比学习进行训练：

```python
# 简化的对比损失
def contrastive_loss(anchor, positive, negatives):
    pos_sim = cosine_similarity(anchor, positive)
    neg_sims = [cosine_similarity(anchor, neg) for neg in negatives]
    
    # 拉近正样本距离，推远负样本距离
    loss = -log(exp(pos_sim / tau) / 
                (exp(pos_sim / tau) + sum(exp(neg_sim / tau) for neg_sim in neg_sims)))
    return loss
```

**关键要素：**
- **正样本对（Positive pairs）：** 语义相似的文本（平行句对、查询-文档对）
- **难负样本（Hard negatives）：** 表面相似但实际不匹配的文本（例如 BM25 检索出的不相关文档）
- **批内负样本（In-batch negatives）：** 将同一批次（Batch）中的其他样本作为负样本（高效省算力）

### 训练数据来源

| 来源 | 正样本对 | 质量 | 规模 |
|--------|---------------|---------|-------|
| 平行句对（Parallel sentences） | 翻译句对 | 高 | 中等 |
| 查询-文档（Query-document） | 搜索日志 | 高 | 中等 |
| 标题-正文（Title-body） | 文档结构 | 中等 | 大 |
| 释义复述（Paraphrase） | NLI 数据集 | 高 | 小 |
| 合成生成（Generated） | 由 LLM 生成样本对 | 参差不齐 | 大 |

### 指令微调 Embedding（Instruction-Tuned Embeddings）

近年来的模型支持接收任务指令：

```python
# 指令微调模型（例如 E5、BGE）
query_embedding = embed("Represent this query for retrieval: What is RAG?")
doc_embedding = embed("Represent this document for retrieval: RAG combines...")
```

通过明确指定预期用途，这种方法可以显著提升模型表现。

---

## 距离度量 <a id="distance-metrics"></a>

### 余弦相似度（Cosine Similarity）

文本 Embedding 最常用的度量方式：

```python
def cosine_similarity(a, b):
    return np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b))
```

**特性：**
- 取值范围：`[-1, 1]`（当所有分量均为非负时为 `[0, 1]`）
- 度量的是向量夹角，而非向量长度（模长）
- 对向量长度具有尺度不变性

**适用场景：** 文本 Embedding 的默认选择。

### 点积（Dot Product）

```python
def dot_product(a, b):
    return np.dot(a, b)
```

**特性：**
- 受向量模长影响
- 取值范围无界
- 对于已归一化的向量，等价于余弦相似度

**适用场景：** 当 Embedding 已完成归一化，或者向量模长本身具有业务含义时。

### 欧氏距离（Euclidean Distance）

```python
def euclidean_distance(a, b):
    return np.linalg.norm(a - b)
```

**特性：**
- 度量绝对差异
- 受向量模长影响
- 对于归一化向量：$\sqrt{2 - 2 \times \text{cosine}}$

**适用场景：** 很少用于文本；更常用于图像 Embedding。

### 度量指标选型

| 度量指标 | 支持的向量数据库 | 常见用途 |
|--------|------------------|------------|
| 余弦相似度（Cosine） | Pinecone、Qdrant、Weaviate | 文本 Embedding |
| 点积（Dot Product） | 所有主流向量数据库 | 已归一化的 Embedding |
| 欧氏距离（Euclidean） | 所有主流向量数据库 | 图像、多模态 |

---

## Embedding 模型对比 <a id="embedding-model-comparison"></a>

### 托管模型（2026 年 10 月）

| 模型 | 维度 | 最大输入 | 模态 | 成本 / 1M Token | 备注 |
|-------|------------|-----------|------------|------------------|-------|
| OpenAI text-embedding-3-large | 3072（Matryoshka） | 8,192 | 文本 | $0.13 | OpenAI 尚未发布更新的 Embedding 模型 |
| OpenAI text-embedding-3-small | 1536（Matryoshka） | 8,192 | 文本 | $0.02 | 低成本基线模型 |
| Google gemini-embedding-2 | 128-3,072（推荐 768 / 1,536 / 3,072） | 8,192 文本 Token；最多 6 张图片、120 秒视频、音频、6 页 PDF | 多模态、交错输入 | 文本 $0.20（Google 定价页面） | 自 2026 年 4 月起进入稳定版；取代 text-embedding-004（已下线）和纯文本模型 gemini-embedding-001（将于 2028 年 5 月 14 日下线） |
| Cohere embed-v5.0-pro / -fast | 256-2,048（Matryoshka） | 128K | 文本、图像、图文融合 | 文本 $0.12 / $0.08；图像 $0.40 | 2026 年 9 月 30 日发布；Pro 与 Fast 共享同一向量空间 |
| Voyage voyage-4-large / voyage-4 / voyage-4-lite | 默认 1024（256-2,048） | 32K | 文本 | $0.12 / $0.06 / $0.02 | 2026 年 1 月发布；该系列共享同一向量空间 |
| Voyage voyage-code-4 | 默认 1024（256-2,048） | 32K | 代码 | $0.12 | 2026 年 8 月 13 日发布；基于从 Pull Request 中挖掘的自然语言查询进行训练，面向 Agent 风格的代码检索 |
| Voyage voyage-context-4 | - | 32K 窗口；支持处理更长文档 | 文本、上下文化分块（Contextualized chunks） | $0.12 | 每个分块生成一个编码了全篇文档上下文的向量 |

**如何解读基准测试声明：**
- **优先看 RTEB**（由 MTEB 团队于 2025 年 10 月推出），而非仅看 MTEB 榜单。RTEB 将公开数据集与由维护者评测的私有留出集（Held-out sets）结合在一起，因此模型无法针对全部测试集进行过拟合调优。NVIDIA 报告称 Nemotron 3 Embed 8B 在 RTEB Multilingual 上以 78.5 分位列第一（截至 2026 年 7 月 15 日）。
- **MTEB 榜首之争存在争议。** Qwen3-Embedding-8B（MTEB Multilingual 均分 70.58）此后在声称的榜单排名中已被 llama-embed-nemotron-8b 和 KaLM-Embedding-Gemma3-12B-2511（72.32）超越。具体请以实时排行榜为准。
- **在获得独立复现前，厂商数据仅作营销参考。** 针对视觉富文本（Visually rich）文档，Cohere 报告的 ViDoRe V3 分数为：embed-v5.0-pro 85.8、fast 84.5、voyage-4-large 83.7、gemini-embedding-2 83.2、text-embedding-3-large 75.5。而在其自建的 Agent 代码检索测试集上，Voyage 报告 voyage-code-4 领先 voyage-code-3 达 27.54%，仍有待独立验证。上述两组数据均为厂商自行报告。

### 开源模型

| 模型 | 维度 | 最大 Token 数 | 开源协议 | 备注 |
|-------|------------|------------|---------|-------|
| Nemotron 3 Embed 8B | 4096（可切片） | 32,768 | OpenMDW-1.1 | 2026 年 7 月 16 日发布；RTEB Multilingual 第一名，78.5 分（NVIDIA 报告）；需使用 `query:` / `passage:` 前缀 |
| Nemotron 3 Embed 1B | 2048 | - | OpenMDW-1.1 | RTEB Multilingual 72.4 分（NVIDIA 报告）；提供低成本部署的 NVFP4 变体 |
| Qwen3-Embedding-8B | 最高 4096（Matryoshka） | 32K | Apache 2.0 | MTEB Multilingual 均分 70.58 |
| BGE-large-en-v1.5 | 1024 | 512 | MIT | 较早的强力英文基线模型 |
| E5-large-v2 | 1024 | 512 | MIT | 指令微调模型 |
| Nomic-embed-text-v1.5 | 768（Matryoshka） | 8192 | Apache 2.0 | 体积小巧、支持长上下文 |

### 选型标准

| 考量因素 | 具体权衡 |
|--------|----------------|
| 质量（RTEB、MTEB） | 分数越高越好，但在你自己的业务查询集上进行 Eval 更为重要；私有留出集基准测试优于纯公开榜单 |
| 维度 | 维度越高 = 表达能力越强，但存储和计算开销也越大 |
| 最大 Token 数 | 必须能容纳你的文档长度 |
| 成本 | API 调用与自建托管之间的权衡 |
| 延迟 | 生成 Embedding 所需的时间 |
| 多语言能力 | 如果需要服务非英文内容 |
| 模态支持 | 图像、PDF、视频或代码需要专门针对这些模态训练的模型（如 gemini-embedding-2、Cohere Embed 5、voyage-code-4） |
| 共享空间 | 同一家族若共享向量空间，允许你在不重新构建索引的情况下更换查询侧模型 |

---

## Matryoshka 与自适应维度 <a id="matryoshka-and-adaptive-dimensions"></a>

### 核心思想

套娃表示学习（Matryoshka Representation Learning, MRL）在训练 Embedding 时，使完整向量的前缀部分同样包含有效语义：

```python
full_embedding = model.encode(text)  # 1024 维

# 这些截断前缀均为有效 Embedding，质量依次递减
dim_512 = full_embedding[:512]  
dim_256 = full_embedding[:256]
dim_128 = full_embedding[:128]
dim_64 = full_embedding[:64]
```

### 重要意义

| 使用场景 | 维度 | 权衡取舍 |
|----------|-----------|----------|
| 全量检索 | 1024-3072 | 最高精度 |
| **两阶段检索（Two-Stage Retrieval）** | 128 -> 1024 | **生产环境标准方案**：先用 128 维粗召回 Top 1000，再用 1024 维精排 Top 100。 |
| 成本敏感场景 | 256 | 相比 3,072 维节省 12 倍存储；OpenAI 报告称 256 维的 text-embedding-3-large 在 MTEB 上仍优于全尺寸的 ada-002 |
| 边缘端 / 移动端 | 64 | 极致速度，可处理简单意图识别 |

### 支持 Matryoshka 的模型

- OpenAI text-embedding-3-*（原生支持）
- Google gemini-embedding-2（128 至 3,072）
- Cohere Embed 5（256 至 2,048）以及 Voyage 4 系列，包括 voyage-code-4（256 至 2,048）
- 开源权重模型：Nemotron 3 Embed、Qwen3-Embedding、Nomic-embed-text-v1.5
- 部分经过微调的模型

### 使用 Matryoshka Embedding

```python
from openai import OpenAI
client = OpenAI()

# 请求更小的维度
response = client.embeddings.create(
    model="text-embedding-3-large",
    input="Your text here",
    dimensions=256  # 请求 256 维而非完整的 3072 维
)
```

---

## 延迟分块与延迟交互 <a id="late-chunking-and-late-interaction"></a>

### 延迟分块（Late Chunking）

**传统分块：**
`文档 -> 切分为分块 (Chunks) -> 逐个对分块进行向量化`
- **问题**：第 2 个分块丢失了来自第 1 个分块的上下文。

**延迟分块（由 Jina AI 于 2024 年提出）：**
`完整文档 -> 模型编码器 -> Token 级 Embedding -> 按分块边界进行池化 (Pool)`
- **优势**：每个分块的 Embedding 都包含了来自**整篇文档**的信息，因为 Transformer 的自注意力机制是在池化之前作用于完整序列的。
- **前提条件**：需要具备长上下文支持能力的模型（至少 8k+ Token）。

**上下文化分块 Embedding 模型（Contextualized chunk embedding models）**现已将该思路封装为开箱即用的产品，让你无需为每个分块调用 LLM 即可获得具备文档感知能力的分块向量：
- **voyage-context-4**（2026 年 6 月 29 日正式上线 GA，每百万 Token $0.12）：每个分块生成一个编码了全篇文档上下文的向量，内置自动分块功能，并可透明处理超出 32K 窗口的文档。Voyage 报告称其在 39 个数据集上相比 voyage-context-3 实现了 2.08% 的分块级指标提升。
- **pplx-embed-v2-context-9b-preview**（Perplexity，2026 年 9 月 25 日发布）：以 2048 维联合编码文档的各个分块。该模型目前为预览版，其生成的 Embedding 不得与后续正式版本的向量混用。

这彻底改变了与“调用 LLM 为每个分块撰写上下文摘要前缀（Contextual-prefix）”方案之间的成本对比。

### 延迟交互（ColBERT）

ColBERT 为每个 Token 保留一个 Embedding，而不是整篇文档只保留一个向量，并在查询时使用 MaxSim（每个查询 Token 匹配文档中得分最高的 Token）计算相关性得分。

**何时使用 ColBERT：**
- 对检索精度要求极高
- 能够承担较高的存储开销
- 查询延迟预算大于 50ms

**代码实现：**

```python
# 使用 RAGatouille
from ragatouille import RAGPretrainedModel

model = RAGPretrainedModel.from_pretrained("colbert-ir/colbertv2.0")

# 构建文档索引
model.index(
    collection=documents,
    index_name="my_index"
)

# 检索
results = model.search(query="What is RAG?", k=10)
```

---

## 面向大规模场景的量化 <a id="quantization-for-scale"></a>

为了支撑数十亿级别的向量规模，**二值量化（Binary Quantization）**与**标量量化（Scalar Quantization, Int8）**已成为标准配置，而基于旋转的 1 至 4-bit 量化方案则是 2026 年的新增主流技术。

| 类型 | 数据大小 | 内存节省 | 质量损失 | 获取途径 |
|------|-----------|----------------|--------------|------------------|
| Float32 | 4 字节/维 | 基线 | 0% | 全部支持 |
| Int8 | 1 字节/维 | 4 倍 | <1% | 模型直接输出（Cohere Embed 4/5、Voyage 4 系列）、绝大多数向量数据库 |
| 4-bit 旋转量化（RaBitQ、TurboQuant、RQ） | 0.5 字节/维 | 8 倍 | 配合重打分（Rescoring）后损失极小（厂商声明） | Qdrant Turbo4（可选开启）、Weaviate 4-bit RQ（预览版）、LanceDB RaBitQ |
| **二值量化（Binary）** | **1 bit/维** | **32 倍** | ~5-10% | 模型直接输出（Cohere、Voyage）、绝大多数向量数据库 |

**为什么旋转（Rotation）有效：** 随机旋转或 Hadamard 旋转可以将每个向量的能量均匀分散到各个维度上，从而使均匀的逐维量化器不再把比特位浪费在少数离群维度（Outlier dimensions）上。这正是让每维 1 至 4 bit 具备实用价值的关键原因。截至 2026 年 10 月，这些模式仍多为可选开启（Opt-in）或预览特性，而非默认配置：Qdrant 在 1.18 版本中加入了基于 Hadamard 旋转的 TurboQuant，在 1.19 版本中引入了可选的 4-bit Turbo4 存储类型，并在 1.20 版本（10 月 22 日）新增了 `turbo8` 与 `turbo16` 数据类型；Weaviate 在 1.39 版本中预览了 4-bit 旋转量化（压缩比 7.84 倍）；LanceDB 报告称多比特 RaBitQ 在无需精排阶段（Refine step）的情况下即可达到 96% 的召回率（厂商声明）。Elasticsearch 是个例外：自 9.1 版本起，BBQ（约每维 1 bit）已成为 384 维及以上浮点 `dense_vector` 字段的默认配置；自 9.4 版本起（在许可证包含的范围内），DiskBBQ（`bbq_disk`）成为默认配置；9.5 版本则新增了对称 1-bit OSQ 评分器。

**二值量化经典模式**（适用于任何低比特量化方案）：
1. 使用二值化（Binary）Embedding 召回 Top 1000（极致速度）。
2. 使用保存在磁盘上的 Float32（或 Int8 原始向量）或 Cross-Encoder 对 Top 50 进行重排序（极致精度）。

---

## 工程实践考量 <a id="practical-considerations"></a>

### 批处理（Batch Processing）

```python
# 低效：每篇文档发起一次 API 调用
embeddings = [embed(doc) for doc in documents]

# 高效：批量发起 API 调用
batch_size = 100
embeddings = []
for i in range(0, len(documents), batch_size):
    batch = documents[i:i + batch_size]
    batch_embeddings = embed_batch(batch)
    embeddings.extend(batch_embeddings)
```

### 面向向量化的文档分块（Chunking）

长文档在向量化之前必须进行分块：

```python
def embed_document(document: str, max_tokens: int = 512) -> list[np.array]:
    chunks = chunk_document(document, max_tokens=max_tokens)
    embeddings = []
    for chunk in chunks:
        embedding = embed(chunk)
        embeddings.append(embedding)
    return embeddings
```

**注意事项：**
- 分块大小应小于模型的最大 Token 限制
- 设置重叠（Overlap）有助于跨分块边界保留上下文
- 保存分块到原文档的映射关系以便检索溯源

### 归一化（Normalization）

许多系统要求输入已归一化的 Embedding：

```python
def normalize(embedding):
    norm = np.linalg.norm(embedding)
    return embedding / norm

# 归一化向量的余弦相似度 = 点积
similarity = np.dot(normalize(a), normalize(b))
```

绝大多数向量数据库和 Embedding API 会自动处理归一化，但上线前务必核实确认。

### 缓存（Caching）

Embedding 计算开销高昂，应积极进行缓存：

```python
import hashlib

def get_embedding(text: str, cache: dict) -> np.array:
    key = hashlib.sha256(text.encode()).hexdigest()
    
    if key in cache:
        return cache[key]
    
    embedding = compute_embedding(text)
    cache[key] = embedding
    return embedding
```

---

## Embedding 漂移与版本管理 <a id="embedding-drift-and-versioning"></a>

### 问题所在

在以下情况之间，Embedding 不具有可比性：
- 不同的模型之间
- 同一模型的不同版本之间
- 有时甚至在不同的 API 调用之间（部分 API 存在非确定性）

### 影响与后果

如果你升级了 Embedding 模型：
- 所有存量 Embedding 都会失效且不再兼容
- 必须对整个语料库重新生成 Embedding
- 迁移期间检索结果会出现不一致

### 缓解策略

**1. 为 Embedding 标记版本：**
```python
embedding_metadata = {
    "model": "text-embedding-3-large",
    "model_version": "2024-01",
    "dimensions": 3072,
    "created_at": "2025-12-16"
}
```

**2. 提前规划全量重算（Re-embedding）：**
- 估算全量重算的成本与耗时
- 构建能够在后台运行的异步流水线
- 在正式切换前充分测试新版 Embedding

**3. 蓝绿部署（Blue-green deployment）：**
```
索引 A (Index A)：当前 Embedding
索引 B (Index B)：新 Embedding（构建中）

查询 -> 两个索引 -> 合并或切换
```

**4. 持续追踪 Embedding 质量：**
- 持续监控检索指标
- 检测 Embedding 分布的漂移情况
- 对质量退化配置告警

**5. 在可用场景下使用共享向量空间：**
Voyage 4 系列（large、base、lite）共享同一向量空间，Cohere Embed 5 Pro 与 Fast 也共享同一空间，因此你可以用大模型构建索引、用小模型处理查询，或者后续在不重建索引的情况下直接替换查询模型。Qdrant 的 Constella 研究预览版（2026 年 9 月 29 日发布）将这一思路推进得更远：在固定 Stella 文档索引的同时，支持热插拔极轻量级的查询编码器；Qdrant 报告称 Constella Nano（3450 万参数）能在 CPU 查询编码速度提升 12 倍的情况下，保留 Stella 约 91% 的 BEIR nDCG@10 得分。共享空间仅在同一模型家族内有效；若跨厂商迁移，仍然需要全量重建索引。

**6. 明确 Embedder 的归属权：**
数据库内置向量化功能（如 MongoDB Atlas Automated Embedding，2026 年 8 月 13 日正式上线 GA；turbopuffer 原生向量化，2026 年 9 月 29 日正式上线 GA；Elasticsearch `semantic_text`）虽然省去了数据同步流水线，但会将你的索引耦合到厂商选定的模型版本上。务必锁定模型版本，并提前摸清厂商如何处理模型升级以及全量重算的费用由谁承担。

---

## 面试问题

### Q: Embedding 模型是如何学习语义相似度的？

**高分回答：**
Embedding 模型通过对比学习（Contrastive Learning）进行训练，其目标是让语义相近文本的 Embedding 彼此靠近，而语义不相关文本的 Embedding 相互远离。

训练流程如下：
1. 正样本对（Positive Pairs）：应当相似的文本（如查询-文档对、同义改写、翻译文本）
2. 负样本对（Negative Pairs）：应当不相似的文本（通常来自同一训练批次，或通过 BM25 挖掘的难负例（Hard Negatives））
3. 损失函数（Loss Function）：将正样本对拉近，将负样本对推远

模型借此学会将文本映射到高维空间中，使空间距离与语义相似度保持一致。这为检索奠定了基础：对查询（Query）生成 Embedding，并在文档 Embedding 空间中查找最近邻。

E5、BGE 和 Qwen3-Embedding 等现代模型还经过了指令微调（Instruction-Tuned），需要你在文本前加上任务指令前缀以针对特定任务定制 Embedding；而 Nemotron 3 Embed 等模型则使用固定的 `query:` 和 `passage:` 前缀。如果使用错误的前缀，检索质量会悄无声息地退化。

### Q: 什么时候应该选择 ColBERT 而不是双编码器（Bi-Encoder）？

**高分回答：**
ColBERT 采用延迟交互（Late Interaction）机制：它不为每篇文档生成单个向量，而是保留每个 Token 的 Embedding，并在查询时计算 Token 级别的相似度。

在以下情况选择 ColBERT：
- 对检索精度要求极高（如法律、医疗等高风险场景）
- 能够承受每篇文档 10–100 倍的存储开销
- 查询延迟预算在 50ms 以上（略慢于双编码器）
- 查询受益于词面匹配（如专业技术术语）

在以下情况选择双编码器（Bi-Encoder）：
- 存储空间受限
- 需要低于 20ms 的低延迟
- 双编码器的检索精度已足够满足需求
- 需要频繁重建索引（ColBERT 重建索引成本高昂）

在工程实践中，一种常见架构是：第一阶段使用双编码器进行初筛召回（Top 100），第二阶段再使用交叉编码器（Cross-Encoder）或 ColBERT 进行重排（Reranking）。

### Q: 在更新模型时，如何处理 Embedding 漂移（Embedding Drift）？

**高分回答：**
Embedding 模型生成的向量仅在同一个模型内部才具有可比性。一旦升级或更换模型，所有旧的 Embedding 都会变得不兼容。

我的处理方案是：
1. **绝不原地更新。** 使用新模型生成的 Embedding 创建一个并行索引。
2. **切换前充分测试。** 在测试集上分别用新旧 Embedding 对比检索质量。
3. **后台全量重建。** 在后台使用新模型对整个语料库重新生成 Embedding。
4. **原子化切换。** 待新索引构建完成并通过验证后，原子化切换线上流量。
5. **制定回滚预案。** 保留旧索引一段时间，以便出现异常时快速回滚。

成本估算参考：如果你有 1,000 万份文档，平均每份 500 个 Token，以 `text-embedding-3-large` 每百万 Token $0.13 的价格计算，全量重算 Embedding 的成本约为 $650。在评估模型升级方案时应提前规划这笔开销。事实上，API 费用往往只是小头；索引重建耗时、双索引并发期的存储开销以及评测运行的成本通常更高。

有一个值得提及的例外：在共享空间模型家族（Shared-Space Family，如 Voyage 4、Cohere Embed 5 Pro 和 Fast）内部，我可以单独更换查询侧（Query-Side）模型而无需改动文档索引。但如果要更换文档侧（Document-Side）模型，依然需要全量重建索引。

### Q: 如何为 Embedding 选择合适的向量维度？

**高分回答：**
更高的维度能保留更多信息，但也会带来更高的存储和计算成本。

需要权衡的因素：
- **存储：** 1024 维的 `float32` 向量每个占用 4 KB。1,000 万份文档仅 Embedding 就需要 40 GB 存储空间。
- **检索速度：** 维度越高，最近邻搜索（Nearest Neighbor Search）越慢。
- **效果质量：** 对大多数任务而言，超过一定维度后收益会明显递减。

实践步骤：
1. 首先从模型推荐的默认维度开始。
2. 如果使用的是支持套娃表征学习的模型（Matryoshka Models，如 `text-embedding-3`），可以在你的任务上尝试截断为更低维度。
3. 在你自己的真实查询集上对各维度的效果进行基准测试。OpenAI 公布的数据提供了一个参考基准：`text-embedding-3-large` 截断至 256 维时在 MTEB 上的表现依然优于全尺寸的 `ada-002`（平均分 61.0），而其完整 3,072 维得分为 64.6，即在该基准上保留了超过 94% 的性能。不过在垂直细分领域，降维带来的精度损失可能会更大。
4. 对于两阶段检索：第一阶段召回使用低维向量，第二阶段重排再使用全维向量。

对于绝大多数应用，768–1024 维能够提供良好的性价比平衡。例外情况是极高精度要求的核心场景，此时 2048–4096 维可能会带来进一步提升。

### Q: 为什么不直接让 LLM 判断相关性，而要使用 Embedding？

**高分回答：**
因为在达到同等效果的前提下，LLM 的成本要高出几个数量级。《The Embedder's Dilemma》（arXiv 2608.12875，2026 年 8 月）在 37 项任务上对比了 10 个 LLM 与 26 个 Embedding 模型。从整体平均分看双方打成平手：表现最好的 LLM（Gemini 3.1 Pro）得分为 77.6，而表现最好的 Embedding 模型为 77.2。但要达到与 Embedding 模型相当的效果，LLM 的算力花费最高多出 1,431 倍（单次基准评测成本分别为 154 美元与 0.11 美元）；在同款 GPU 上，开源 LLM 的运行速度慢 2.5 倍到 736 倍；并且推理 Token（Reasoning Tokens）占到了 LLM 总成本的 28% 至 81%。

由此衍生的合理分工架构是：
- **Embedding** 负责全语料库的第一阶段相似度召回：可预先计算、成本低廉、毫秒级查表检索。
- **交叉编码器（Cross-Encoder）或列表级重排器（Listwise Reranker）** 负责对 Top 50–100 候选进行精细排序。
- **LLM 裁判（LLM-as-a-Judge）仅放在最后环节**，只处理极少数候选结果，且仅用于该论文中发现 LLM 确实占优的强推理型查询。研究表明降低推理预算通常仍能维持检索质量，因此将该裁判模型设置为低推理力度（Low Effort）运行即可。

---

## 参考资料

- Reimers 和 Gurevych. "Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks" (2019)
- Khattab 和 Zaharia. "ColBERT: Efficient and Effective Passage Search via Contextualized Late Interaction over BERT" (2020)
- Wang 等. "Text Embeddings by Weakly-Supervised Contrastive Pre-training" (E5, 2022)
- Xiao 等. "C-Pack: Packaged Resources To Advance General Chinese Embedding" (BGE, 2023)
- Kusupati 等. "Matryoshka Representation Learning" (MRL, 2022)
- Günther 等. "Late Chunking: Contextual Chunk Embeddings Using Long-Context Embedding Models" (2024)
- "The Embedder's Dilemma" (arXiv 2608.12875, 2026)
- MTEB 榜单（含 RTEB）：https://huggingface.co/spaces/mteb/leaderboard
- OpenAI Embeddings 指南：https://platform.openai.com/docs/guides/embeddings

---

*上一篇：[Transformer 架构](04-transformer-architecture.md) | 下一篇：[推理流水线](06-inference-pipeline.md)*
