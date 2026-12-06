# 混合检索（Hybrid Search）

混合检索（Hybrid Search）将稠密（语义）检索与稀疏（关键词）检索结合起来，以兼得二者之长。它是生产级 RAG 的基线方案：Elasticsearch 的 `rrf` 和 `linear` 检索器、OpenSearch 混合检索、Weaviate、Qdrant、Milvus 以及 Azure AI Search 均开箱即用地提供原生混合检索流水线。Pinecone 新增了 BM25 全文检索（已于 2026 年 9 月 9 日正式发布 GA），但每次请求仅按单一评分类型排序，因此需要在客户端融合词法检索与向量检索的结果。

## 目录

- [为什么需要混合检索](#why-hybrid-search)
- [稠密检索与稀疏检索对比](#dense-vs-sparse-retrieval)
- [混合检索架构](#hybrid-search-architectures)
- [融合方法](#fusion-methods)
- [学习型稀疏 Embedding（SPLADE）](#learned-sparse-embeddings-splade)
- [实现模式](#implementation-patterns)
- [调优与优化](#tuning-and-optimization)
- [生产环境考量](#production-considerations)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## 为什么需要混合检索 <a id="why-hybrid-search"></a>

稠密检索与稀疏检索都不存在绝对的通用优势，二者各自擅长不同类型的查询。

### 查询类型分析

| 查询类型 | 示例 | 更优的检索方式 |
|---------|------|----------------|
| 概念类 | “Transformer 是如何学习的？” | 稠密检索 |
| 特定关键词 | “GPT-4 API 速率限制” | 稀疏检索 |
| 命名实体 | “John Smith 关于 BERT 的研究” | 稀疏检索 |
| 缩写/错误码 | “HTTP 429 是什么意思？” | 稀疏检索 |
| 改写/同义表达 | “如何让 AI 更快” vs “LLM 优化” | 稠密检索 |
| 混合类 | “GPT-4o API 的费用是多少？” | 混合检索 |

**关键细节**：在特定版本号与函数名承载了 90% 信息价值的技术文档场景中，仅靠稠密检索往往会失效。

### 检索鸿沟问题

稠密检索可能会漏掉精确匹配：

```
查询（Query）："Configure NVIDIA_VISIBLE_DEVICES"
文档（Document）："Set the NVIDIA_VISIBLE_DEVICES environment variable..."

稠密检索可能会漏掉该文档，原因如下：
- "NVIDIA_VISIBLE_DEVICES" 的分词效果可能不佳
- 语义 Embedding 无法捕获精确的字符串匹配
- 训练数据中可能不包含这一特定术语
```

而稀疏检索（BM25）由于具备精确 Token 匹配能力，能够立即命中该文档。

---

## 稠密检索与稀疏检索对比 <a id="dense-vs-sparse-retrieval"></a>

### 稠密（语义）检索

使用神经网络 Embedding 来匹配语义。

```python
def dense_search(query: str, top_k: int = 10) -> list[Result]:
    query_embedding = embedding_model.encode(query)
    results = vector_db.search(query_embedding, top_k=top_k)
    return results
```

**优势：**
- 理解改写表达与同义词
- 捕获概念层面的相似性
- 支持跨语言检索（配合多语言模型）

**劣势：**
- 可能漏掉精确关键词匹配
- 对实体、代码、缩写词的处理能力较弱
- 依赖 Embedding 模型

### 稀疏（关键词）检索

基于词频与统计特征进行匹配（BM25、TF-IDF）。

```python
def sparse_search(query: str, top_k: int = 10) -> list[Result]:
    tokens = tokenize(query)
    results = bm25_index.search(tokens, top_k=top_k)
    return results
```

**优势：**
- 精确匹配能力极强
- 擅长处理罕见词、代码与命名实体
- 速度快且可解释性强
- 无需训练即可使用

**劣势：**
- 无法捕获语义相似性
- 不具备同义词理解能力
- 对词表不匹配（Vocabulary Mismatch）敏感

### 正面对比

| 维度 | 稠密检索 | 稀疏检索 | 混合检索 |
|------|----------|----------|----------|
| 语义匹配 | 最优 | 较差 | 最优 |
| 精确匹配 | 较差 | 最优 | 最优 |
| 罕见词 | 较差 | 最优 | 很好 |
| 零样本领域 | 很好 | 最优 | 最优 |
| 延迟 | 中等 | 快 | 中等 |
| 实现复杂度 | 中等 | 简单 | 复杂 |

---

## 混合检索架构 <a id="hybrid-search-architectures"></a>

### 架构 1：并行检索 + 结果融合

```
                    +------------------+
                    |   查询 (Query)   |
                    +--------+---------+
                             |
              +--------------+--------------+
              v                             v
    +-------------------+         +-------------------+
    | 稠密检索 (Dense)  |         | 稀疏检索 (Sparse) |
    |   (向量数据库)    |         |    (BM25 / ES)    |
    +---------+---------+         +---------+---------+
              |                             |
              +--------------+--------------+
                             v
                    +-------------------+
                    |    融合 (Fusion)  |
                    |   (RRF、加权等)   |
                    +---------+---------+
                              |
                              v
                    +-------------------+
                    |     最终结果      |
                    +-------------------+
```

**优点：** 职责边界清晰，每路均可采用各自领域的最佳方案（例如 Pinecone + Algolia），且可独立调优
**缺点：** 需要维护两套独立系统，延迟较高（必须等待较慢的引擎返回）

### 架构 2：原生混合检索（单系统）

部分向量数据库原生支持混合检索：

```python
# Weaviate（Python 客户端 v4）
docs = client.collections.use("Document")
results = docs.query.hybrid(
    query="Configure NVIDIA_VISIBLE_DEVICES",
    alpha=0.5,  # 0 = 仅稀疏检索，1 = 仅稠密检索
)

# Qdrant（Query API：同时预取两路，在服务端完成融合）
from qdrant_client import models

results = client.query_points(
    collection_name="docs",
    prefetch=[
        models.Prefetch(query=dense_embedding, using="dense", limit=40),
        models.Prefetch(
            query=models.SparseVector(indices=sparse_indices, values=sparse_values),
            using="sparse",
            limit=40,
        ),
    ],
    query=models.FusionQuery(fusion=models.Fusion.RRF),
    limit=10,
).points
```

**优点：** 单一系统，运维更简单，延迟更低
**缺点：** 融合定制能力有限，对关键词与向量基础设施的独立扩缩容灵活性较低

### 架构 3：分阶段检索

```
查询 (Query) --> 稀疏检索（快速、广召回） --> Top 1000
                           |
                           v
                  稠密重排（Dense Reranking） --> Top 100
                           |
                           v
                  交叉编码器（Cross-encoder） --> Top 10
```

**优点：** 计算高效，每一阶段逐步精排提纯
**缺点：** 链路更复杂，存在早期阶段漏召回的风险

---

## 融合方法 <a id="fusion-methods"></a>

### 倒数排名融合（Reciprocal Rank Fusion，RRF）

RRF 是合并两个不同搜索引擎结果的黄金标准。它不依赖*原始分数*（不同引擎间的分数往往不可直接比较），而是只看**排名（Rank）**。

```python
def reciprocal_rank_fusion(
    rankings: list[list[str]],  # 由 doc_id 列表组成的各路排序结果
    k: int = 60
) -> list[tuple[str, float]]:
    scores = defaultdict(float)

    for ranking in rankings:
        for rank, doc_id in enumerate(ranking):
            scores[doc_id] += 1 / (k + rank + 1)

    sorted_docs = sorted(scores.items(), key=lambda x: x[1], reverse=True)
    return sorted_docs
```

**特性：**
- 基于位置计算，忽略原始分数
- 对分数尺度差异鲁棒：防止单一引擎仅因数值分值偏高而“主导”最终排序
- 参数 `k` 控制对排名的敏感度（`k` 越大，对头部位置的敏感度越低）
- 实现简单，除 `k` 外无需额外调参

**典型 `k` 值：** 60（原论文取值），实践中常在 10-100 之间

### 加权分数融合（Weighted Score Fusion）

将归一化后的分数进行加权合并：

```python
def weighted_fusion(
    dense_results: list[Result],
    sparse_results: list[Result],
    alpha: float = 0.5  # 稠密检索的权重
) -> list[Result]:
    # 将分数归一化到 [0, 1]
    dense_normalized = normalize_scores(dense_results)
    sparse_normalized = normalize_scores(sparse_results)

    # 合并分数
    combined = {}
    for r in dense_normalized:
        combined[r.id] = alpha * r.score
    for r in sparse_normalized:
        combined[r.id] = combined.get(r.id, 0) + (1 - alpha) * r.score

    sorted_docs = sorted(combined.items(), key=lambda x: x[1], reverse=True)
    return sorted_docs

def normalize_scores(results: list[Result]) -> list[Result]:
    if not results:
        return []
    min_score = min(r.score for r in results)
    max_score = max(r.score for r in results)
    range_score = max_score - min_score + 1e-6

    return [
        Result(id=r.id, score=(r.score - min_score) / range_score)
        for r in results
    ]
```

**特性：**
- 利用实际分数值（比纯排名包含更多信息）
- 需要进行分数归一化
- `alpha` 控制稠密检索与稀疏检索之间的平衡

### 相对分数融合（Relative Score Fusion）

考虑分数的整体分布特征：

```python
def relative_score_fusion(
    dense_results: list[Result],
    sparse_results: list[Result]
) -> list[Result]:
    # 使用 z-score 标准化
    dense_normalized = z_score_normalize(dense_results)
    sparse_normalized = z_score_normalize(sparse_results)

    # 合并分数
    combined = {}
    for r in dense_normalized:
        combined[r.id] = r.score
    for r in sparse_normalized:
        combined[r.id] = combined.get(r.id, 0) + r.score

    return sorted(combined.items(), key=lambda x: x[1], reverse=True)

def z_score_normalize(results: list[Result]) -> list[Result]:
    scores = [r.score for r in results]
    mean = sum(scores) / len(scores)
    std = (sum((s - mean) ** 2 for s in scores) / len(scores)) ** 0.5 + 1e-6

    return [Result(id=r.id, score=(r.score - mean) / std) for r in results]
```

### 融合方法对比

| 方法 | 是否使用分数 | 是否查询自适应 | 复杂度 |
|------|--------------|----------------|--------|
| RRF | 否（仅用排名） | 否 | 低 |
| 加权 RRF | 否（仅用排名，按路加权） | 否 | 低 |
| 加权融合 | 是 | 否 | 低 |
| 相对分数融合 | 是 | 部分支持 | 中 |
| 学习型融合 | 是 | 是 | 高 |

**主流引擎支持现状：** Elasticsearch 使用 `rrf` 检索器或基于分数的 `linear` 检索器进行融合；Weaviate 默认采用相对分数融合；Qdrant 在 Query API 中同时提供 RRF 与基于分布的分数融合；Milvus 3.0.1 新增了加权 RRF，在保留 RRF 尺度无关性的同时，允许你为其中一路赋予更高偏好。

---

## 学习型稀疏 Embedding（SPLADE） <a id="learned-sparse-embeddings-splade"></a>

生产级技术栈在混合检索的稀疏召回分支上，已逐渐从 BM25（简单词频统计）演进到**学习型稀疏 Embedding（Learned Sparse Embeddings）**。

**技术原理**：诸如 **SPLADE v3** 等模型会为词表中的每一个词预测“重要性权重”。

**核心优势**：SPLADE 能够自动“扩展”查询。如果你搜索 “CPU”，它可能会自动为 “processor”（处理器）一词赋予一个小权重，即使你的查询中根本没有出现 “processor”。它以单一存储格式同时兼顾了稀疏检索的精确匹配能力与稠密检索的概念理解能力。

### SPLADE 实现

```python
from sentence_transformers import SparseEncoder  # 需要 sentence-transformers >= 5.0

class SpladeEncoder:
    def __init__(self, model_name="naver/splade-v3"):
        self.model = SparseEncoder(model_name)

    def encode_query(self, text: str) -> dict[str, float]:
        emb = self.model.encode_query([text])
        return dict(self.model.decode(emb)[0])

    def encode_document(self, text: str) -> dict[str, float]:
        emb = self.model.encode_document([text])
        return dict(self.model.decode(emb)[0])
```

`naver/splade-v3` 为受限访问模型（gated），采用 CC BY-NC-SA 4.0（非商用）许可协议，早期的 SPLADE++ 权重亦是如此，因此在上线前务必核查许可协议，或选用支持商用的学习型稀疏模型。

**何时选择 SPLADE 替代“BM25 + 稠密”混合方案：** SPLADE 生成的是稀疏向量，可以直接与稠密向量一同存入现代向量数据库（如 Milvus 或 Qdrant），从而在单次检索中完成混合检索，无需额外部署 Elasticsearch 或独立的 BM25 索引。但如果你的数据集中包含大量极其罕见的非自然语言 Token（例如唯一序列号），而神经网络模型在训练阶段可能从未见过这些词，则仍应坚持使用 BM25。

**稀疏索引性能已迎头赶上。** 学习型稀疏向量在每个文档中的非零项数量远多于 BM25，过去这曾导致其在面向传统关键词检索设计的倒排索引上查询缓慢。Milvus 3.0 基于 SINDI、Block-Max WAND 与 Block-Max MaxScore 重构了稀疏索引；据 Milvus 官方基准测试报告，压缩后的 BM25 索引体积约为 2.6 版本的三分之一，而 SINDI 在学习型稀疏向量上的 QPS 最高可达 MaxScore 的约 10 倍（厂商基准测试数据）。

---

## 实现模式 <a id="implementation-patterns"></a>

### 模式 1：Elasticsearch + 向量数据库

```python
import asyncio

class HybridSearcher:
    def __init__(self, es_client, vector_db, embedding_model):
        self.es = es_client
        self.vector_db = vector_db
        self.embedding_model = embedding_model

    async def search(self, query: str, top_k: int = 10) -> list[Result]:
        # 并行检索
        dense_results, sparse_results = await asyncio.gather(
            self.dense_search(query, top_k * 3),
            self.sparse_search(query, top_k * 3),
        )

        # 结果融合
        combined = reciprocal_rank_fusion([
            [r.id for r in dense_results],
            [r.id for r in sparse_results]
        ])

        return combined[:top_k]

    async def dense_search(self, query: str, top_k: int) -> list[Result]:
        embedding = self.embedding_model.encode(query)
        return await self.vector_db.search(embedding, top_k=top_k)

    async def sparse_search(self, query: str, top_k: int) -> list[Result]:
        # es_client 为 AsyncElasticsearch 实例
        response = await self.es.search(
            index="documents",
            query={"match": {"content": query}},
            size=top_k,
        )
        return [
            Result(id=hit["_id"], score=hit["_score"])
            for hit in response["hits"]["hits"]
        ]
```

### 模式 2：使用 Weaviate 原生混合检索

```python
import weaviate
from weaviate.classes.query import HybridFusion

def hybrid_search_weaviate(
    client: weaviate.WeaviateClient,
    query: str,
    alpha: float = 0.5,
    top_k: int = 10
) -> list[dict]:
    docs = client.collections.use("Document")
    response = docs.query.hybrid(
        query=query,
        alpha=alpha,  # 0 = 仅 BM25，1 = 仅向量检索
        fusion_type=HybridFusion.RELATIVE_SCORE,
        limit=top_k,
    )

    return [obj.properties for obj in response.objects]
```

---

## 调优与优化 <a id="tuning-and-optimization"></a>

### Alpha 调优

`alpha` 参数用于平衡稠密检索与稀疏检索的比重：

```python
def find_optimal_alpha(
    test_queries: list[tuple[str, list[str]]],  # (查询, 相关文档 ID 列表)
    alpha_range: list[float] = [0.0, 0.3, 0.5, 0.7, 1.0]
) -> float:
    best_alpha = 0.5
    best_ndcg = 0

    for alpha in alpha_range:
        ndcg_scores = []
        for query, relevant in test_queries:
            results = hybrid_search(query, alpha=alpha)
            ndcg = compute_ndcg(results, relevant)
            ndcg_scores.append(ndcg)

        avg_ndcg = sum(ndcg_scores) / len(ndcg_scores)
        if avg_ndcg > best_ndcg:
            best_ndcg = avg_ndcg
            best_alpha = alpha

    return best_alpha
```

**最佳实践 / 常见经验值：**
- 技术文档与代码：`alpha` 取 0.3-0.4（偏重关键词）
- 通用文本：`alpha` 取 0.5（均衡）
- 对话与创意探索：`alpha` 取 0.7-0.9（偏重语义）

### 查询自适应 Alpha

针对每条查询动态预测最优 `alpha`：

```python
def predict_alpha(query: str) -> float:
    # 基于启发式规则
    has_quotes = '"' in query
    has_code = any(c in query for c in ['_', '()', '{}', '[]'])
    has_numbers = any(c.isdigit() for c in query)

    # 精确匹配类查询提高稀疏检索权重
    if has_quotes or has_code:
        return 0.3
    if has_numbers:
        return 0.4

    # 自然语言长查询提高语义检索权重
    if len(query.split()) > 5:
        return 0.7

    return 0.5  # 默认均衡权重
```

### 多样性与业务规则

融合算法只针对单个文档优化相关性，因此来自同一文档源的近似重复切片可能会挤占 Top-K 位置。过去通常需要在应用层代码中实现的两种控制能力，如今在 Weaviate 1.39（2026 年 8 月）中已成为正式可用的引擎原生特性：
- **最大边际相关性（Maximal Marginal Relevance，MMR）**：同时支持混合检索与向量检索，通过 0.0 到 1.0 之间的平衡参数在相关性与多样性之间进行权衡（混合检索需 Python 客户端 4.23.0+）。
- **Boost API**：查询时重评分机制，可根据过滤条件匹配、属性值、时间衰减或数值衰减来提升或降权特定结果，而不会将任何文档直接过滤掉。适合用于实现时效性偏好或“优先官方资料”等业务规则，避免硬过滤导致结果集为空。

### 召回深度

融合前应从各路召回多少候选结果：

```python
# 经验法则：每路多召回 3-5 倍候选结果
def hybrid_search(query: str, final_k: int = 10):
    fetch_k = final_k * 4

    dense_results = dense_search(query, top_k=fetch_k)
    sparse_results = sparse_search(query, top_k=fetch_k)

    fused = rrf([dense_results, sparse_results])
    return fused[:final_k]
```

---

## 生产环境考量 <a id="production-considerations"></a>

### 延迟预算

```
典型混合检索延迟分解：

稠密 Embedding 编码：       30-50ms
稠密检索：                  30-50ms
稀疏检索：                  20-40ms（与稠密检索并行）
融合：                       1-5ms
总计：                      60-100ms
```

**优化手段：**
- 并行执行稠密检索与稀疏检索
- 为高频查询预计算 Embedding
- 两路检索均采用近似搜索（Approximate Search）
- 对重复查询缓存融合结果

### 多租户关键词评分

BM25 高度依赖语料库统计信息（IDF）。在共享的多租户集合（Multi-Tenant Collection）中，某个大租户的词表分布会影响其他所有租户的关键词评分，导致同一查询与同一批文档的排序结果随索引中其他租户的数据变化而漂移，同时词项统计信息也会在不同租户间发生泄漏。Qdrant 1.19 已为稀疏检索与 BM25 新增了按租户隔离的 IDF（Per-Tenant IDF）；而在尚未支持该特性的系统中，建议为大租户分配独立索引，或接受评分漂移并按租户维度分别评测效果。

### 缓存策略

```python
class HybridSearchCache:
    def __init__(self, ttl_seconds: int = 300):
        self.cache = TTLCache(ttl=ttl_seconds)

    def search(self, query: str, **kwargs) -> list[Result]:
        cache_key = self._make_key(query, kwargs)

        if cache_key in self.cache:
            return self.cache[cache_key]

        results = self._do_search(query, **kwargs)
        self.cache[cache_key] = results
        return results

    def _make_key(self, query: str, kwargs: dict) -> str:
        return hashlib.sha256(
            f"{query}:{sorted(kwargs.items())}".encode()
        ).hexdigest()
```

### 降级策略

```python
def hybrid_search_with_fallback(query: str, top_k: int = 10) -> list[Result]:
    try:
        return hybrid_search(query, top_k=top_k)
    except DenseSearchError:
        # 降级为仅稀疏检索
        return sparse_search(query, top_k=top_k)
    except SparseSearchError:
        # 降级为仅稠密检索
        return dense_search(query, top_k=top_k)
```

---

## 面试真题

### Q：什么时候你会选择混合检索（Hybrid Search），而不是纯稠密检索（Dense Search）？

**高分回答：**
在以下场景中，我会选择使用混合检索：

1. **查询包含特定专有词汇：** 产品编号、API 名称、错误码等。稠密检索可能会遗漏精确匹配。

2. **领域具有专业术语词表：** 技术文档、法律、医疗等领域。稀疏检索（Sparse Retrieval）能够捕获特定术语。

3. **零样本检索（Zero-shot Retrieval）：** 在没有经过微调的 Embedding 模型的新领域中，稀疏检索能够提供稳健的基线效果。

4. **检索质量至关重要：** 以增加系统复杂度为代价，混合检索的表现极少劣于单独使用其中任何一种检索方式。

**在以下场景中，我会坚持使用纯稠密检索：**
- 查询完全属于概念性或语义层面
- 延迟预算非常紧张
- 架构简洁性是首要优先级
- Embedding 模型已针对当前领域进行了充分微调

这一决策最终取决于实证结果。我会在真实查询分布上对混合检索与纯稠密检索进行 A/B 测试。

### Q：为什么倒数排名融合（Reciprocal Rank Fusion, RRF）比“简单分数相加”更安全？

**高分回答：**
简单分数相加存在很大风险，因为向量分数与关键词分数采用了完全不同的量纲尺度。余弦相似度（Cosine Similarity）的值域限制在 -1 到 1 之间，而许多文本 Embedding 模型还会将其压缩到一个较窄的正区间内；BM25 分数则是无界的，并且会随着语料库统计特征和查询长度而变化。某次碰巧命中的关键词匹配若获得极高的 BM25 分数，就可能“淹没”10 个高度相关的语义匹配结果。RRF 忽略绝对分数，只关心相对顺序（排名）。这使得它对异常值以及不同检索引擎之间的分数漂移（Score Drift）不敏感。

### Q：什么时候你会选择 SPLADE，而不是标准的 BM25 + 稠密检索混合方案？

**高分回答：**
当我希望简化基础设施时，我会选择 SPLADE。SPLADE 会生成一个稀疏向量（Sparse Vector），可与稠密向量一起存储在许多现代向量数据库（如 Milvus 或 Qdrant）中。这使得数据库能够在单次查询中完成“混合检索”，而无需额外维护独立的 Elasticsearch 或 BM25 索引。不过，如果我的数据集中包含极其罕见的非自然语言 Token（例如唯一序列号），而神经模型在训练过程中可能从未见过这些词汇，那么我仍会坚持使用 BM25。

### Q：在混合检索中如何平衡稠密检索与稀疏检索的权重？

**高分回答：**
由 alpha 参数控制两者之间的平衡（通常 alpha 表示稠密检索的权重）：

**调优方法：**
1. 从 alpha=0.5（等权重）开始
2. 构建包含查询及相关性标注的评测集
3. 在 [0.1, 0.3, 0.5, 0.7, 0.9] 范围内对 alpha 进行网格搜索（Grid Search）
4. 测量每组配置下的 NDCG 或 MRR 指标
5. 选择使评测指标最大化的 alpha 值

**查询自适应调优（Query-adaptive Tuning）：**
- 识别查询类型（关键词主导型、概念型、混合型）
- 针对每条查询动态调整 alpha
- 可采用简单启发式规则或训练好的分类器

**经验法则：**
- 技术类/代码类查询：alpha 0.3-0.4
- 通用文本查询：alpha 0.5
- 对话式查询：alpha 0.7-0.8

---

## 参考资料

- Cormack 等，《Reciprocal Rank Fusion outperforms Condorcet and individual Rank Learning Methods》（2009）
- Formal 等，《SPLADE: Sparse Lexical and Expansion Model for First Stage Ranking》（2021/2025）
- Weaviate 混合检索：https://weaviate.io/developers/weaviate/search/hybrid
- Qdrant 混合检索：https://qdrant.tech/documentation/concepts/hybrid-queries/
- [Elasticsearch 发布说明（9.5）](https://www.elastic.co/docs/release-notes/elasticsearch)
- [Pinecone 全文检索正式发布（GA，2026 年 9 月）](https://www.pinecone.io/blog/full-text-search-generally-available/)
- [Milvus 3.0.0 发布说明（2026 年 7 月）](https://github.com/milvus-io/milvus/releases/tag/v3.0.0)

---

*上一篇：[向量数据库](04-vector-databases.md) | 下一篇：[重排策略](06-reranking-strategies.md)*
