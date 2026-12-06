# 重排序（Reranking）策略

重排序（Reranking）是检索的第二阶段，它使用高精度模型对少量候选结果（Top 50–100）进行重新打分。它是连接“高效搜索”与“精准溯源（Grounding）”的桥梁：第一阶段检索旨在优化召回率（Recall），而重排序则旨在优化精确率（Precision）。生产环境中常见的选择包括托管服务 Cohere Rerank 5（Fast 与 Pro 版，于 2026 年 10 月正式发布 GA）和 Voyage rerank-3 / rerank-3-lite（二者定价完全一致，分别为每 100 万 Token $0.02 与 $0.05），以及开源权重模型 Qwen3-Reranker 和 bge-reranker-v2-m3。具体选型取决于成本模型、尾延迟（Latency Tail）、上下文长度、语言覆盖范围、开源协议，以及是否需要可自托管的模型权重。

## 目录

- [为什么需要重排序](#why-reranking)
- [重排序架构](#reranking-architectures)
- [重排序模型](#reranking-models)
- [实现模式](#implementation-patterns)
- [何时使用重排序](#when-to-rerank)
- [基于 LLM 的重排序](#llm-based-reranking)
- [SLM 蒸馏](#slm-distillation)
- [生产环境考量](#production-considerations)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## 为什么需要重排序 <a id="why-reranking"></a>

### 质量差距

| 阶段 | 模型 | 速度 | 质量 |
|------|------|------|------|
| Embedding 检索 | 双编码器（Bi-encoder） | 快（毫秒级） | 良好 |
| 重排序（Reranking） | 交叉编码器（Cross-encoder） | 慢（10–100ms） | 更优 |

**存在差距的原因：**
- 双编码器分别独立地对查询（Query）和文档（Document）进行编码（Embedding）
- 交叉编码器联合处理查询和文档
- 联合处理能够捕捉双编码器所遗漏的细粒度交互信息

### 示例

```
查询（Query）: "How to configure CUDA memory"

文档 1: "Configure GPU memory using CUDA_VISIBLE_DEVICES..."
文档 2: "Memory management in CUDA applications..."
文档 3: "Configure RAM allocation for machine learning..."

双编码器得分（余弦相似度）:
- 文档 1: 0.72
- 文档 2: 0.75  <-- 排在第一（错误）
- 文档 3: 0.71

交叉编码器得分（相关性）:
- 文档 1: 0.91  <-- 排在第一（正确）
- 文档 2: 0.67
- 文档 3: 0.42
```

交叉编码器能够识别出查询中的“CUDA memory”与文档 1 中的“GPU memory...CUDA”存在语义关联。

---

## 重排序架构 <a id="reranking-architectures"></a>

### 双编码器（Bi-Encoder）与交叉编码器（Cross-Encoder）对比

**双编码器（第一阶段）：**
```
查询（Query）    --> 编码器 --> 查询 Embedding -+
                                                +-> 相似度
文档（Document） --> 编码器 --> 文档 Embedding -+
```
- 每个文档的计算复杂度为 O(1)（Embedding 已预先计算）
- 无法看到查询与文档之间的交互信息

**交叉编码器（重排序）：**
```
[查询, 文档] --> 编码器 --> 相关性得分
```
- 每次查询的计算复杂度为 O(n)（需逐一处理每个候选文档）
- 能够看到完整的查询-文档上下文
- 利用**注意力机制（Attention Mechanism）**比较查询中的特定词元如何改变文档中词元的语义（即完整的早期交互；ColBERT 的“延迟交互（Late Interaction）”则介于交叉编码器与双编码器之间）

### 两阶段流水线

生产级检索通常采用两阶段漏斗架构：

```
+----------------------------------------------------------------+
|  第一阶段：检索（双编码器 Bi-Encoder）                           |
|                                                                 |
|  查询 --> 编码 --> Top-K 候选集（K=100）                         |
|  规模：检索 10 亿级文档。开销：低（毫秒级）。                    |
+----------------------------+-----------------------------------+
                             |
                             v
+----------------------------------------------------------------+
|  第二阶段：重排序（交叉编码器 Cross-Encoder）                    |
|                                                                 |
|  针对每个候选文档：                                              |
|    score = reranker([query, candidate])                         |
|  规模：重排 Top 100 文档。开销：高（10-100ms）。                 |
|                                                                 |
|  按 Reranker 得分返回 Top-N（N=5-10）                            |
+----------------------------------------------------------------+
```

### 多阶段流水线

针对超大规模语料库：

```
第一阶段：稀疏检索（BM25）        -> Top 1000
第二阶段：稠密检索（双编码器）    -> Top 100
第三阶段：交叉编码器（重排序）    -> Top 10
```

每个阶段都在用速度换取精度。

---

## 重排序模型 <a id="reranking-models"></a>

### 交叉编码器模型

| 模型 | 参数规模 / 获取方式 | 上下文窗口 | 协议或定价 | 备注 |
|------|-------------------|-----------|-----------|------|
| ms-marco-MiniLM-L-6 | 22M，开源 | 512 | Apache 2.0 | 仅英文；对 CPU 友好的基线模型 |
| bge-reranker-base | 278M，开源 | 512 | MIT | 英文 |
| **bge-reranker-v2-m3** | 568M，开源 | 模型卡示例中为 512（底层支持 8K） | Apache 2.0 | 多语言主力模型 |
| **Cohere Rerank 5** (`rerank-v5.0-pro` / `-fast`) | API，仅文本 | 32K | 每 100 万 Token $0.05 (Pro) / $0.02 (Fast) | 2026 年 10 月 21 日 GA。得分经过校准，可直接解读为文档有用的概率；Context Focus 可返回每个文档内部带得分的片段（Span）。Rerank 4 (`rerank-v4.0-pro` / `-fast`, 32K) 与 Rerank 3.5 (4K) 仍在列 |
| **Voyage rerank-3 / rerank-3-lite** | API | 32K | 每 100 万 Token $0.05 / $0.02 | 2026 年 9 月 30 日发布；定价与 API 与 rerank-2.5 相同，且基于 2.5 调优的得分阈值依然适用 |
| **Qwen3-Reranker-8B** | 8B，开源 | 32K | Apache 2.0 | 强大的开源文本 Reranker（2025 年 6 月） |
| **Qwen3-VL-Reranker-2B / 8B** | 开源 | 32K | Apache 2.0 | 多模态（文本、图像、页面截图），2026 年 1 月 |
| jina-reranker-v3.5 | 0.6B，开源 | 长文本 | CC BY-NC 4.0（非商业） | 基于 Qwen3-0.6B 的列表式（Listwise）Reranker；商业用途需通过 Jina API 或单独授权 |
| LightOn-rerank | 0.8B / 2B / 4B，开源 | 长文本 | 需查看模型卡 | 基于 Qwen3.5 骨干网络的逐点式（Pointwise）和列表式（Listwise）变体（2026 年 7 月） |

据 Voyage 报告，rerank-3 在整体表现上比 rerank-2.5 提升了 0.96%，在长文档上提升了 3.35%；比 Cohere Rerank v4.0 Pro 整体高出 2.72%，在长文档上高出 13.84%（厂商自测数据，覆盖 95 个数据集及 MAIR）。三周后，Cohere 报告称 Rerank 5 Pro 在 BRIGHT 基准测试上达到了 82.2 分，比 Voyage rerank-3 高出 5.8 分，比自家的 Rerank 4 Pro 高出 12.4 分（厂商自测数据）。各家厂商都在自己的榜单上胜出。建议将这两组数据视为当前技术收益主要集中方向（长文档、偏重推理以及遵循指令的相关性判断）的信号，而非中立的横向排名。

**校准后的得分（Calibrated Scores）改变了列表截断方式。** Cohere 报告 Rerank 5 的预期校准误差（Expected Calibration Error）约为 0.06，而 Rerank 4 Pro 为 0.38，Voyage rerank-3 为 0.23（厂商自测数据），并建议将 0.50（Pro）和 0.45（Fast）作为“有用”的截断阈值。如果这一特性在你的数据上同样成立，就可以用得分阈值替代固定的 Top-K，从而让简单查询只传入 2 个分块（Chunk），复杂查询传入 10 个。这里有两点需要注意：基于 Rerank 4 调优的阈值无法直接沿用，因为得分尺度已经改变；此外，在 Cohere 测试集上完成校准并不等于在你的数据上也完成校准，因此务必在自己的黄金评测集（Golden Set）上重新拟合截断阈值。上下文聚焦（Context Focus）将同一思路延伸到了文档内部，通过返回带得分的文本片段（Span）来实现精简；Cohere 报告称，在移除一半上下文的情况下仍能保留 96% 的回答质量。建议将片段裁剪视为一种上下文预算控制杠杆，并在裁剪后评测忠实度（Faithfulness），因为删掉一个限定词就可能彻底反转答案的含义。

**如果你需要自行微调，请训练 Reranker，而非二元（是/否）裁判模型。** 论文 arXiv 2610.32318（《System One models Are Not Better Rerankers》，2026 年 10 月 23 日）将参数量从 0.6B 到 27B 的六个 Qwen 骨干网络分别微调为 Reranker 或决策模型（Decision Model），并在十个 TREC DL 和 BEIR 数据集上进行了测试。在 0.6B 到 9B 规模范围内，Reranker 微调在所有骨干网络上均以 5 到 29 个 nDCG@10 分数的优势全面超越决策模型微调（包括零样本数据集），而决策微调相比直接询问未微调模型几乎没有增益；直到 27B 规模时，两者才打成平手。决策模型在 4B 及以上规模呈现出的校准优势，在问题采用较宽松的相关性定义时便会消失，这与 Cohere 截断阈值的教训如出一辙：校准属性仅依附于特定数据分布下的特定问题，因此每当问题定义或数据分布发生变化时，都必须重新拟合阈值。

**解决“中间迷失（Lost in the Middle）”问题**：Reranker 经过专门训练，无论相关信息位于分块中的哪个位置都能予以优先识别，确保“中间部分”的关键数据在送入最终的 LLM 之前获得准确打分。

### 使用交叉编码器

```python
from sentence_transformers import CrossEncoder

# 加载模型
reranker = CrossEncoder('BAAI/bge-reranker-base')

def rerank(query: str, documents: list[str], top_k: int = 5) -> list[tuple[str, float]]:
    # 构建查询-文档对
    pairs = [[query, doc] for doc in documents]

    # 对所有查询-文档对进行打分
    scores = reranker.predict(pairs)

    # 按得分排序
    scored_docs = sorted(
        zip(documents, scores),
        key=lambda x: x[1],
        reverse=True
    )

    return scored_docs[:top_k]
```

### Cohere Rerank

```python
import cohere

co = cohere.ClientV2()  # 从环境变量读取 CO_API_KEY

def cohere_rerank(
    query: str,
    documents: list[str],
    top_k: int = 5
) -> list[dict]:
    response = co.rerank(
        model="rerank-v5.0-pro",  # 或使用 "rerank-v5.0-fast" 以获得更低延迟
        query=query,
        documents=documents,
        top_n=top_k,
    )

    # v2 返回结果包含 index 和 relevance_score；映射回原始输入列表
    return [
        {
            "text": documents[result.index],
            "score": result.relevance_score,
            "index": result.index
        }
        for result in response.results
    ]
```

### 模型选型指南

| 使用场景 | 推荐模型 | 备注 |
|---------|---------|------|
| 英文、自托管、CPU | bge-reranker-base 或 MiniLM-L-6 | MiniLM 速度快约 4 倍，但质量较低 |
| 多语言、自托管 | bge-reranker-v2-m3 或 Qwen3-Reranker | 若具备 GPU 资源且输入较长，可选 Qwen3 |
| 最高质量、托管服务 | Cohere Rerank 5 Pro 或 Voyage rerank-3 | 均价为每 100 万 Token $0.05；由于各厂商自测数据存在分歧，请在自有数据上对两者分别进行基准测试 |
| 成本敏感型托管服务 | Voyage rerank-3-lite 或 Cohere Rerank 5 Fast | 均价为每 100 万 Token $0.02 |
| 长文档或工具输出（8K+） | 任意 32K Reranker（Cohere Rerank 5、Voyage rerank-3、Qwen3） | 截断不再是瓶颈；每对查询-文档的 Token 数量成为主要成本 |
| 页面截图、图表 | Qwen3-VL-Reranker | Apache 2.0 协议，支持多模态 |

**成本估算：** 对 50 个约 500 Token 的候选文档进行重排序，每次查询约消耗 25K Token。按每 100 万 Token $0.05 计算（Voyage rerank-3 或 Cohere Rerank 5 Pro），单次查询成本约为 $0.00125，即每天 100 万次查询约合 $1,250。按 Token 计费意味着较长的分块和较深的候选列表会导致成本呈线性上升，因此候选数量深度与分块长度不仅是延迟杠杆，更是直接的成本杠杆。

---

## 实现模式 <a id="implementation-patterns"></a>

### 模式 1：基础重排序

```python
class RerankedRetriever:
    def __init__(
        self,
        vector_db,
        embedding_model,
        reranker,
        retrieval_k: int = 50,
        rerank_k: int = 5
    ):
        self.vector_db = vector_db
        self.embedding_model = embedding_model
        self.reranker = reranker
        self.retrieval_k = retrieval_k
        self.rerank_k = rerank_k

    def search(self, query: str) -> list[Document]:
        # 第一阶段：检索候选文档
        query_embedding = self.embedding_model.encode(query)
        candidates = self.vector_db.search(
            query_embedding,
            top_k=self.retrieval_k
        )

        # 第二阶段：重排序
        pairs = [[query, c.text] for c in candidates]
        scores = self.reranker.predict(pairs)

        # 合并得分并排序
        for candidate, score in zip(candidates, scores):
            candidate.rerank_score = score

        reranked = sorted(candidates, key=lambda x: x.rerank_score, reverse=True)
        return reranked[:self.rerank_k]
```

### 模式 2：批量重排序

```python
def batch_rerank(
    queries: list[str],
    candidates_per_query: list[list[str]],
    reranker,
    batch_size: int = 32
) -> list[list[tuple[str, float]]]:
    # 展平所有查询-文档对
    all_pairs = []
    pair_mapping = []  # (query_idx, doc_idx)

    for q_idx, (query, candidates) in enumerate(zip(queries, candidates_per_query)):
        for d_idx, doc in enumerate(candidates):
            all_pairs.append([query, doc])
            pair_mapping.append((q_idx, d_idx))

    # 批量打分
    all_scores = []
    for i in range(0, len(all_pairs), batch_size):
        batch = all_pairs[i:i + batch_size]
        scores = reranker.predict(batch)
        all_scores.extend(scores)

    # 重建每个查询的结果列表
    results = [[] for _ in queries]
    for (q_idx, d_idx), score in zip(pair_mapping, all_scores):
        results[q_idx].append((candidates_per_query[q_idx][d_idx], score))

    # 对每个查询的结果分别排序
    for i in range(len(results)):
        results[i].sort(key=lambda x: x[1], reverse=True)

    return results
```

### 模式 3：异步重排序

```python
import asyncio

class AsyncReranker:
    def __init__(self, reranker, max_concurrent: int = 5):
        self.reranker = reranker
        self.semaphore = asyncio.Semaphore(max_concurrent)

    async def rerank_async(
        self,
        query: str,
        documents: list[str]
    ) -> list[tuple[str, float]]:
        async with self.semaphore:
            # 在线程池中运行重排序
            loop = asyncio.get_event_loop()
            scores = await loop.run_in_executor(
                None,
                lambda: self.reranker.predict([[query, doc] for doc in documents])
            )
            return sorted(zip(documents, scores), key=lambda x: x[1], reverse=True)
```

---

## 何时使用重排序 <a id="when-to-rerank"></a>

### 成本效益分析

| 考量因素 | 不使用重排序 | 使用重排序 |
|---------|-------------|-----------|
| 延迟 | 50–100ms | 150–300ms |
| 质量（NDCG） | 0.65 | 0.78 |
| 复杂度 | 简单 | 中等 |
| 成本 | 基线水平 | +API 费用或 +算力成本 |

### 决策框架

**在以下情况务必使用重排序：**
- 质量至关重要（面向客户、高风险场景）
- 检索出的候选文档得分相近
- 查询复杂或包含多个子问题
- 延迟预算允许适度增加耗时

**在以下情况可跳过重排序：**
- 延迟预算极其紧张（总耗时 <100ms）
- 检索出的候选文档排序区分度已经非常明显
- 简单查询（单词条精确查找）
- 大规模场景下成本受限

### 推理时间权衡

| 档位 | 检索数 (K) | 重排保留数 (N) | 延迟 | 质量 |
|------|-----------|--------------|------|------|
| **基础版（Naive）** | 5 | 0 | 50ms | 低 |
| **标准版（Standard）** | 50 | 5 | 150ms | 高 |
| **企业版（Enterprise）** | 200 | 20 | 500ms | 最高 |

**核心原则**：如果你有 200ms 的预算，应分配 50ms 给检索，150ms 给重排序。对 Top 50 的结果进行重排序，其投资回报率（ROI）远高于直接从向量数据库中检索更多分块。

### 最优候选数量

重排序前应检索多少个候选文档：

```python
def optimize_candidate_count(test_set, retriever, reranker):
    """寻找用于重排序的最优 retrieval_k。"""
    results = {}

    for retrieval_k in [10, 20, 50, 100, 200]:
        ndcg_scores = []
        latencies = []

        for query, relevant_docs in test_set:
            start = time.time()

            # 检索
            candidates = retriever.search(query, top_k=retrieval_k)

            # 重排序并取前 5 名
            reranked = reranker.rerank(query, candidates, top_k=5)

            latency = time.time() - start
            latencies.append(latency)

            ndcg = compute_ndcg(reranked, relevant_docs)
            ndcg_scores.append(ndcg)

        results[retrieval_k] = {
            "ndcg": mean(ndcg_scores),
            "latency_p99": percentile(latencies, 99)
        }

    return results

# 典型测试结果：
# K=20:  NDCG 0.72, 延迟 120ms
# K=50:  NDCG 0.76, 延迟 180ms  <-- 通常是最佳平衡点（Sweet Spot）
# K=100: NDCG 0.77, 延迟 280ms  <-- 边际收益递减
```

---

## 基于 LLM 的重排序 <a id="llm-based-reranking"></a>

### 使用 LLM 作为 Reranker

LLM 可以对相关性进行打分，但成本高昂：

```python
def llm_rerank(
    query: str,
    documents: list[str],
    model: str = "gpt-6-luna"
) -> list[tuple[str, float]]:
    prompt = f"""Rate the relevance of each document to the query.
Query: {query}

Documents:
{format_documents(documents)}

For each document, output a relevance score from 0-10.
Format: DOC_NUM: SCORE
"""

    response = llm.generate(prompt)
    scores = parse_scores(response)

    return sorted(zip(documents, scores), key=lambda x: x[1], reverse=True)
```

**优点：**
- 能够处理复杂的关系与相关性判断
- 理解细微语义差异和上下文
- 无需维护单独的模型

**缺点：**
- 大规模应用成本高昂（比交叉编码器高 10–100 倍）
- 速度较慢（1–3 秒 vs 100ms）
- 具有非确定性（输出结果可能波动）

**实验数据对比：** 论文《The Embedder's Dilemma》（arXiv 2608.12875，2026 年 8 月）在 37 项类似 MTEB 的任务上，将 10 个 LLM 与 26 个 Embedding 模型进行了对比评测。表现最佳的 LLM 在综合得分上与最佳 Embedding 模型基本持平（77.6 vs 77.2），但成本却高达后者的 1,431 倍；LLM 在重推理检索任务上领先，而 Embedding 模型则在分类任务上占优。推理 Token（Reasoning Tokens）占 LLM 总成本的 28% 至 81%，而降低推理预算通常仍能维持检索质量。由此可得出两条实践准则：仅针对需要深度推理的查询，在最后少数几个候选文档上使用 LLM；并在你的评测集（Eval Set）能够保持质量的前提下，采用最低的推理工作量（Effort）配置运行。

### 列表式（Listwise）vs 逐点式（Pointwise）LLM 重排序

**逐点式（Pointwise）：** 独立对每个文档进行打分
```
针对文档: [文档文本]
查询: [查询内容]
请对相关性打分 0-10: _
```

**列表式（Listwise）：** 将所有文档放在一起排序
```
查询: [查询内容]
请按相关性对以下文档排序:
A: [文档 1]
B: [文档 2]
C: [文档 3]
输出顺序: _
```

**列表式通常表现更好**，因为 LLM 可以直接对文档进行横向比较。当前的小型模型（GPT-6 Luna、Claude Haiku 5.5）使得在低推理开销（Low Effort）下尝试列表式排序的成本变得足够低廉，但仍需在你的评测集上验证质量，且它依然会增加 1–2 秒的延迟，因此建议将其保留用于高风险的企业级搜索场景（如法律、医疗）。专用的列表式 Reranker（如 jina-reranker-v3.5、LightOn-rerank 的列表式变体）则能在交叉编码器的延迟水平上为你提供跨文档比较能力。

### 面向海量文档的滑动窗口策略

```python
def sliding_window_rerank(
    query: str,
    documents: list[str],
    window_size: int = 10,
    step: int = 5
) -> list[str]:
    """使用滑动窗口配合 LLM 对大量文档进行重排序。"""
    ranked = list(range(len(documents)))

    for start in range(0, len(documents), step):
        window = ranked[start:start + window_size]

        # LLM 对当前窗口内的文档进行排序
        window_docs = [documents[i] for i in window]
        window_order = llm_listwise_rank(query, window_docs)

        # 更新全局排序位置
        for new_pos, old_idx in enumerate(window_order):
            ranked[start + new_pos] = window[old_idx]

    return [documents[i] for i in ranked]
```

---

## SLM 蒸馏 <a id="slm-distillation"></a>

为了降低基于 LLM 的重排序延迟，可以将 LLM 的相关性判断蒸馏到一个**小型交叉编码器（SLM）**中。

- **流程**：选用一个前沿大模型，让其对 100 万对查询-文档进行重排序，然后利用这些标注结果“蒸馏”出一个极小的 0.1B 参数量模型。如果使用商业 API 执行此操作，请务必先查阅服务商条款中关于能否使用其输出结果训练模型的规定。
- **效果**：学生模型以交叉编码器的延迟运行（按本章预算，50 个候选文档耗时 100–200ms，而 LLM 单次调用需 1–3 秒），并在领域内查询（In-domain Queries）上保留了教师模型绝大部分的排序质量。具体保留比例取决于语料特性，且在跨领域（Out-of-domain）场景下差距会拉大，因此在下线 LLM 路径之前，请务必在你的黄金评测集上对比两者的 NDCG@10。
- **生产模式**：常规情况下使用交叉编码器，仅当重排序得分置信度较低时才回退（Fallback）至 LLM。

---

## 生产环境考量 <a id="production-considerations"></a>

### 延迟优化

```python
class OptimizedReranker:
    def __init__(self, model_name: str, device: str = "cuda"):
        self.model = CrossEncoder(model_name, device=device)
        # 启用优化
        self.model.model.half()  # FP16

    def rerank(self, query: str, documents: list[str]) -> list[tuple[str, float]]:
        with torch.inference_mode():
            pairs = [[query, doc] for doc in documents]
            scores = self.model.predict(
                pairs,
                batch_size=32,
                show_progress_bar=False
            )
        return sorted(zip(documents, scores), key=lambda x: x[1], reverse=True)
```

**优化技术：**
- FP16 推理：2 倍加速
- 批处理（Batching）：分摊调用开销
- ONNX 导出：1.5–2 倍加速
- TensorRT：2–3 倍加速（NVIDIA）
- 模型蒸馏：4 倍加速（伴随一定质量权衡）

### 重排序之后：多样性与业务规则

Reranker 会独立地对每个候选文档打分，因此来自同一信息源的三个高度相似的分块可能会霸占前三个席位。请务必在相关性打分**之后**再应用多样性策略（MMR）和业务规则（如时效性衰减、“优先官方文档”），而不是在打分之前应用，否则 Reranker 会把这些调整重新打乱。部分检索引擎现已支持在数据库内部完成此类操作：Weaviate 1.39 已正式发布（GA）MMR 及 Boost API（支持按过滤条件、属性、时间衰减或数值衰减进行提权或降权），而 Milvus 3.0 的 Function Chain 也支持在服务端编排重打分（Rescoring）与重排序阶段。

### 缓存 Reranker 结果

```python
class CachedReranker:
    def __init__(self, reranker, cache_ttl: int = 3600):
        self.reranker = reranker
        self.cache = TTLCache(maxsize=10000, ttl=cache_ttl)

    def rerank(self, query: str, documents: list[str]) -> list[tuple[str, float]]:
        # 缓存键包含查询和文档的哈希值
        key = self._make_key(query, documents)

        if key in self.cache:
            return self.cache[key]

        result = self.reranker.rerank(query, documents)
        self.cache[key] = result
        return result

    def _make_key(self, query: str, documents: list[str]) -> str:
        doc_hash = hashlib.sha256(
            "".join(sorted(documents)).encode()
        ).hexdigest()[:16]
        query_hash = hashlib.sha256(query.encode()).hexdigest()[:16]
        return f"{query_hash}:{doc_hash}"
```

### 回退策略

```python
def rerank_with_fallback(
    query: str,
    candidates: list[Document],
    primary_reranker,
    timeout: float = 2.0
) -> list[Document]:
    try:
        # 尝试带超时控制的异步/同步重排序调用
        result = timeout_call(
            primary_reranker.rerank,
            args=(query, candidates),
            timeout=timeout
        )
        return result
    except TimeoutError:
        # 回退：直接返回原始排序
        logger.warning("Reranker timeout, using original order")
        return candidates
    except Exception as e:
        logger.error(f"Reranker error: {e}")
        return candidates
```

---

## 面试问题

### 问：为什么交叉编码器（Cross-Encoder）在根本上比双编码器（Bi-Encoder）更准确？

**高分回答：**
双编码器（Bi-Encoder）会在任何查询未知*之前*，就为文档生成一个单一的静态向量表示。这会丢失文本不同部分之间的特定关系。而交叉编码器（Cross-Encoder）将查询和文档作为单个输入对同时传入，并利用**注意力机制（Attention Mechanism）**对两者进行比对。它能够在每一层观察查询中的特定词汇如何改变文档中词汇的含义（即全交叉注意力（Full Cross-Attention），而非 ColBERT 式的晚期交互（Late Interaction）），从而实现比两个固定向量之间简单数学相似度精细得多的相关性评分。

**实践建议：** 第一阶段检索使用 Bi-Encoder（追求速度），重排序（Reranking）阶段使用 Cross-Encoder（保证质量）。这样可以兼得两者的优势。

### 问：如何决定要对多少个候选文档进行重排序？

**高分回答：**
这需要在质量与延迟之间做权衡：

**考量因素：**
- Reranker 处理单个文档的延迟
- 总延迟预算
- 质量提升曲线（通常呈现边际收益递减）
- 第一阶段检索质量

**决策流程：**
1. 基准测试（Benchmark）Reranker 处理单个文档的延迟
2. 计算延迟预算内允许的最大候选数
3. 在不同 K 值下测试检索质量
4. 找到拐点（质量与延迟的最佳平衡点）

**常见经验结论：**
- K=20-50 通常是最优区间
- 超过 K=100 后，质量提升微乎其微
- 根据第一阶段检索质量进行动态调整

若重排序延迟预算为 200ms、单文档耗时为 4ms，我会选择对约 50 个候选文档进行重排序。

### 问：什么情况下会使用基于 LLM 的重排序？

**高分回答：**
在以下场景中，使用 LLM 进行重排序是合理的选择：

1. **复杂的相关性判断：** 查询需要理解细微语义差别、上下文语境或多跳推理（Multi-hop Reasoning）
2. **请求量较低：** 业务体量不足以支撑专门训练或托管 Cross-Encoder 的成本
3. **要求极高质量：** 法律、医疗或安全关键（Safety-Critical）等高敏感领域
4. **流水线中已接入 LLM：** 边际成本更低

**注意事项：**
- 大规模应用时成本高昂（约为 Cross-Encoder 的 10-100 倍）
- 延迟较高（1-3 秒 vs 100 毫秒）
- 输出具有非确定性
- 可能需要精细的提示词工程（Prompt Engineering）

**生产环境模式：** 常规情况下使用 Cross-Encoder，当重排序得分置信度较低时，再回退（Fallback）至 LLM 进行兜底。

### 问：如何处理超长查询（例如一整段话）的重排序？

**高分回答：**
经典的 BERT 量级 Cross-Encoder（如 MiniLM、bge-reranker-base）上限为 512 个 Token，因此长查询和长文本块（Chunk）都会被截断。过去的解决办法是采用**滑动窗口重排序（Sliding Window Reranking）**或**查询摘要（Query Summarization）**。新一代 Reranker 改变了这一限制：Cohere Rerank 5、Voyage rerank-3 以及 Qwen3 系列 Reranker 均支持 32K Token，因此如今的核心瓶颈已从截断问题转变为单对输入的成本与延迟，因为按 Token 计费的开销与注意力计算成本都会随输入长度增长。我的实践模式是：第一轮先用截断后的文本块对 50 个候选文档进行快速粗排重排序，第二轮再使用支持 32K 上下文的 Reranker 对前 5 到 10 个候选的完整全文进行精排。这在 Agentic RAG 中尤为关键——在此类场景下，“文档”通常是冗长的工具调用输出，而查询则是一段描述自然语言相关性标准的完整段落，这也正是 Voyage 官方报告中 rerank-3 收益最显著的场景（长文档以及 MAIR 指令遵循评测集，厂商报告数据）。

---

## 参考资料

- Nogueira 与 Cho. "Passage Re-ranking with BERT" (2019)
- Nogueira 等. "Multi-Stage Document Ranking with BERT" (2019 / 2025 更新)
- BAAI BGE Reranker: https://huggingface.co/BAAI/bge-reranker-base
- Cohere Rerank: https://docs.cohere.com/docs/rerank
- [Voyage AI. "rerank-3" (2026 年 9 月)](https://blog.voyageai.com/2026/09/30/rerank-3/)
- [Cohere. "Rerank 5" (2026 年 10 月)](https://cohere.com/blog/rerank-5)
- [Dinzinger, Ghosh Dastidar, Granitzer. "System One models Are Not Better Rerankers" (arXiv 2610.32318, 2026 年 10 月)](https://arxiv.org/abs/2610.32318)
- ["The Embedder's Dilemma" (arXiv 2608.12875, 2026 年 8 月)](https://arxiv.org/abs/2608.12875)
- Sun 等. "Is ChatGPT Good at Search? Investigating Large Language Models as Re-Ranking Agents" (2023)

---

*上一章：[混合检索](05-hybrid-search.md) | 下一章：[GraphRAG](07-graph-rag.md)*
