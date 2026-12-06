# 大规模生产级 RAG

生产级 RAG 已不再是周末随手搭建的小项目。它是一个复杂的分布式系统，集成了检索流水线、缓存层、路由逻辑、自纠正循环、多租户隔离（Multi-Tenant Isolation）以及成本控制，并且所有组件都必须在严格的延迟 SLA 下运行。当 RAG 在生产环境中失效时，原因通常出在模型的上游：正确的文本片段从未被干净地切分、建立索引或检索出来，因此生成器（Generator）根本没有看到它。正因如此，成功的企业级部署都将知识源（而非模型本身）视为最核心的投资。

## 目录

- [RAG 与长上下文对比](#rag-vs-long-context)
- [查询路由与分类](#query-routing-and-classification)
- [RAG 的语义缓存](#semantic-caching-for-rag)
- [多索引策略](#multi-index-strategies)
- [RAG 流水线优化](#rag-pipeline-optimization)
- [纠错型 RAG：自检式检索](#corrective-rag-self-checking-retrieval)
- [自适应检索](#adaptive-retrieval)
- [成本优化模式](#cost-optimization-patterns)
- [故障模式与调试](#failure-modes-and-debugging)
- [监控与告警](#monitoring-and-alerting)
- [扩展至百万级文档](#scaling-to-millions-of-documents)
- [多租户 RAG 隔离](#multi-tenant-rag-isolation)
- [真实世界架构示例](#real-world-architecture-examples)
- [系统设计面试视角](#system-design-interview-angle)
- [参考文献](#references)

---

## RAG 与长上下文对比 <a id="rag-vs-long-context"></a>

随着大多数前沿模型系列都已支持 1M Token 的上下文窗口（包括 Claude Opus 5.5 与 Sonnet 5.5、1.05M 的 GPT-6 Sol 与 Astra、Gemini 4 Argon 与高速档位的 Gemini 3.8 Flash、Muse Spark 1.3，以及开源模型如 Xiaomi MiMo-V2.6 和 Llama 4 Maverick），如今的核心问题已不再是“选择 RAG 还是长上下文？”，而是“各自在什么场景下胜出？”

### 决策矩阵

```
                    小规模语料库            大规模语料库
                    (<100K tokens)         (>1M tokens)
                 +---------------------+---------------------+
  静态数据        |  长上下文胜出         |  必须使用 RAG        |
  （极少变更）    |  - 全部塞入上下文     |  - 无法装入上下文窗口  |
                 |  - 架构更简单         |  - 需要建立索引与检索 |
                 |  - 无需维护索引       |                     |
                 +---------------------+---------------------+
  动态数据        |  混合方案             |  必须使用 RAG        |
  （频繁更新）    |  - 缓存上下文         |  - 增量索引           |
                 |  - 变更时触发失效     |  - 实时更新           |
                 +---------------------+---------------------+
  多用户场景      |  优先使用 RAG         |  必须使用 RAG        |
  （用户隔离数据） |  - 个性化检索         |  - 租户隔离           |
                 |                     |  - 访问控制           |
                 +---------------------+---------------------+
```

### 正面对比

| 维度 | RAG | 长上下文（1M tokens） |
|------|-----|----------------------|
| **单次查询平均成本** | ~$0.001-0.015（5K 上下文 Token，从 GPT-6 Luna 或 Claude Haiku 5.5 到 Claude Sonnet 5.5） | 命中预热 Claude 缓存时输入约 ~$0.10-0.25（Sonnet 5.5 至 Fable 5.1）；未命中缓存时 $2-4 |
| **平均延迟（p50）** | ~1 秒 | ~30-45 秒 |
| **特定事实准确率** | 高（精准靶向检索） | 上下文中间部分准确率下降 |
| **跨文档综合推理** | 较弱（上下文受限） | 强（能看到全部内容） |
| **语料库规模上限** | 无限制 | ~1M tokens |
| **数据时效性** | 分钟级（增量索引） | 需要全量重新加载；任何编辑都会使后续缓存失效 |
| **每百万次查询成本** | ~$1K-15K | 命中预热缓存时约 ~$200K+；未命中缓存时 $2M-4M |

### “中间迷失”问题

LLM 并不会在上下文窗口的各个位置上均匀分配注意力。与位于上下文开头或结尾的信息相比，处于长上下文中间位置的信息在准确率上会出现 30% 以上的下降（即“中间迷失（Lost in the Middle）”现象）。RAG 通过仅将最相关的文本块放入简短、聚焦的上下文中，从而完全规避了这一问题。

### 缓存读取盈亏平衡点

更低廉的缓存读取（Cache Read）价格改变了**稳定型**语料库的成本边界。在同一模型上，当满足以下条件时，将语料库预热保存在服务商的提示词缓存（Prompt Cache）中，单次查询的输入成本会低于 RAG：

```
语料库 Token 数 x 缓存读取倍率  <  检索召回的上下文 Token 数
```

| 模型（2026 年 11 月 2 日官网标价） | 缓存读取倍率 | 与 5K-token RAG 上下文成本持平的语料库规模 |
|----------------------------------|------------|----------------------------------------|
| Claude Fable 5.1 | 0.025x（每 1M $0.25） | ~200K tokens |
| Claude Opus 5.5 | 0.05x（每 1M $0.20） | ~100K tokens |
| Claude Sonnet 5.5 | 0.05x（自 10 月 7 日起每 1M $0.10） | ~100K tokens |
| GPT-6.1 Sol | 0.05x（每 1M $0.10） | ~100K tokens |
| GPT-6.1 Terra | 0.05x（每 1M $0.05） | ~100K tokens |
| 其余多数 Claude 与 OpenAI 模型（含 Claude Haiku 5.5） | 0.1x | ~50K tokens |

该公式尚未涵盖的因素：
- **缓存写入成本与 TTL。** Claude 对 5 分钟缓存写入收取 1.25x 费用，对 1 小时缓存写入收取 2x 费用（Opus 5.5 分别为每 1M $5 和 $8）；OpenAI 在 GPT-5.6 及后续版本中对 30 分钟缓存收取 1.25x 费用，并对 2026 年 10 月 20 日新增的 12 小时缓存选项收取 2.5x 费用。如果语料库的查询频率低于 TTL，就会反复支付缓存写入费用；只有在短 TTL 原本会过期的时间跨度内持续重读该语料库，12 小时缓存写入才能回本。Gemini 4 Argon 完全不支持显式缓存，仅提供隐式缓存。Gemini 的显式缓存在 Gemini 3.8 Flash 上读取倍率为 0.1x，但还会按小时计收存储费（截至 2026 年 12 月 31 日为每 1M tokens 每小时 $0.50，自 2027 年 1 月 1 日起为 $1.00），因此即使一次都不读取，一个保持预热的 200K-token 语料库每小时也会产生 $0.10 至 $0.20 的存储成本。
- **长上下文附加费。** 一旦输入超过 272K tokens，OpenAI 会按长上下文费率对整个请求计费；xAI 在达到 200K 及以上时会将所有 Token 价格翻倍。Anthropic 在 Claude 4.6 及后续版本上至 1M 内均采用统一费率，但 Claude Haiku 5.5 除外——一旦 Prompt 超过 100K tokens，它会按 5x 费率对整个请求计费（包括缓存读取和写入）。因此，在 Haiku 5.5 上缓存超过 100K 的语料库会让每次查询都触发高价档位，从而可能将盈亏平衡点重新拉回检索方案。
- **质量与延迟。** 廉价的缓存读取既无法解决“中间迷失”问题，也无法消除超长 Prompt 的预填充（Prefill）耗时，而且它只在语料库能装进上下文窗口时才适用。

请针对具体模型重新计算上述阈值，而不要生搬硬套固定数值。实际工程中变化最大的是小规模场景：一份极少变动的 100K-200K Token 手册或制度汇编，如今作为缓存前缀（Cached Prefix）往往比搭建一套索引更便宜、更简单。

### 最佳实践：混合模式

最理想的架构是将两者结合：利用 RAG 从海量语料库中检索出排名前列的候选文档，再将这些候选文档加载到长上下文窗口中进行跨文档推理。

```
  用户查询
      |
      v
+------------------+     +-------------------+
|  RAG 检索         |---->|  长上下文综合推理   |
| （从 1000 万文档中 |     | （跨 20 篇文档进行  |
|   找出 Top 20）   |     |   深度关联推理）    |
+------------------+     +-------------------+
                                  |
                                  v
                          带跨文档引用的
                          最终回答
```

**经验法则**：如果你的语料库能够装入上下文窗口，**并且**你能承受相应的延迟，**同时**你能承担相应的成本，就使用长上下文。否则，请使用 RAG。对于大多数存在成本和延迟约束的生产系统而言，RAG 依然是正确的默认选择。

### 第三种选择：一次性预编译知识

一种较新的产品类别选择在数据摄取（Ingestion）阶段就预先计算好结构化知识，而不是在每次查询时临时检索文本块。最具代表性的例子是 **Pinecone Nexus**（2026 年 8 月 6 日正式发布 GA）：领域专家通过一份 Manifest 描述业务结构（实体、关系、回答形态）；Nexus 将源文档一次性编译为摘要、结构化抽取结果以及实体关系图谱，随后 Agent 可通过 KnowQL 语言在单次调用中完成查询。其数据平面运行在客户自己的 AWS、Google Cloud 或 Azure 账户中。Pinecone 公布的测试结果（厂商自测）显示，在 tau-Knowledge 基准上，接入 Nexus 的 GPT-5.5 得分为 47.4%，未接入为 46.4%，同时单任务成本降低 77%，模型调用次数减少约 35%。

| | 查询时检索（RAG） | 一次性编译 |
|---|---|---|
| **成本发生阶段** | 每次查询 | 数据摄取与重新编译 |
| **错误表现位置** | 检索遗漏，按单次查询显现 | 编译错误，会固化到每次回答中直至重新编译 |
| **处理未预料问题** | 支持 | 仅限于 Manifest 预先覆盖的回答形态 |
| **语料库漂移处理** | 增量重建索引 | 重新编译受影响的产物 |

一次性编译适合内容稳定、高并发且问题形态重复的领域（如规章制度、判例法、产品目录）。对于长尾、探索性问题，仍应保留查询时检索；即便采用了预编译方案，也应保留查询时检索作为兜底（Fallback）。

---

## 查询路由与分类 <a id="query-routing-and-classification"></a>

并非所有查询都需要触发检索。生产系统会对传入的查询进行分类，并将其路由（Routing）到最优的处理路径。

### 四路径路由器

```
                         用户查询
                             |
                             v
                    +------------------+
                    |  查询分类器        |
                    | （LLM 或训练好的   |
                    |   分类模型）       |
                    +--------+---------+
                             |
            +--------+-------+-------+--------+
            |        |               |        |
            v        v               v        v
        +------+ +--------+    +--------+ +--------+
        |直接   | |简单     |    |复杂     | |Agentic |
        | LLM  | |  RAG   |    |  RAG   | |  RAG   |
        +------+ +--------+    +--------+ +--------+
        “2+2   “我们的退      “对比 Q3   “分析这 50
        等于    款政策是       与 Q4 的   份合同中的
        几？”   什么？”        营收趋势”  所有法律风险”
```

### 分类信号

| 信号 | 直接 LLM | 简单 RAG | 复杂 RAG | Agentic RAG |
|------|---------|---------|---------|-------------|
| **需要私有数据** | 否 | 是 | 是 | 是 |
| **单跳即可回答** | 是 | 是 | 否 | 否 |
| **需要多个数据源** | 否 | 否 | 是 | 是 |
| **需要推理链** | 否 | 否 | 可能 | 是 |
| **对数据时效性敏感** | 否 | 可能 | 可能 | 是 |

### 实现方案：轻量级路由器

```python
class QueryRouter:
    """将查询路由到最优的检索策略。"""

    def __init__(self, classifier_model: str = "gpt-6-luna"):
        self.classifier = classifier_model
        self.route_counts = Counter()  # 用于监控统计

    async def classify(self, query: str, user_context: dict) -> str:
        # 第 1 步：基于规则的快速路径
        if self._is_trivial(query):
            return "direct_llm"

        # 第 2 步：检查查询是否涉及私有或组织内部数据
        if not self._needs_retrieval(query, user_context):
            return "direct_llm"

        # 第 3 步：基于 LLM 进行复杂度分类
        complexity = await self._assess_complexity(query)

        if complexity == "simple":
            return "simple_rag"
        elif complexity == "multi_hop":
            return "complex_rag"
        else:
            return "agentic_rag"

    def _is_trivial(self, query: str) -> bool:
        """针对简单寒暄或基础常识查询的快速正则/关键词匹配。"""
        trivial_patterns = [
            r"^(what is|define|explain)\s+\w+$",
            r"^(hi|hello|thanks|bye)",
        ]
        return any(re.match(p, query.lower()) for p in trivial_patterns)

    async def _assess_complexity(self, query: str) -> str:
        """使用小型高速模型判断查询复杂度。"""
        prompt = f"""Classify this query's retrieval complexity:
        - "simple": needs one document lookup
        - "multi_hop": needs 2-3 lookups, comparison, or synthesis
        - "agentic": needs planning, tool use, or iterative search

        Query: {query}
        Classification:"""

        result = await llm_call(self.classifier, prompt, max_tokens=10)
        return result.strip().lower()
```

### 领域专用路由

对于包含多个知识领域的系统，应在检索前先将查询路由至正确的索引。

```python
# 基于规则的领域路由
DOMAIN_RULES = {
    "revenue|sales|quota|ARR":     "financial_index",
    "policy|handbook|PTO|benefits": "hr_index",
    "API|endpoint|SDK|integration": "engineering_index",
    "compliance|GDPR|SOC2|audit":   "legal_index",
}

# 基于 Embedding 的领域路由（用于处理语义模糊的查询）
class DomainRouter:
    def __init__(self):
        self.domain_centroids = {}  # 按领域预先计算好的质心向量

    def route(self, query_embedding: list[float]) -> str:
        similarities = {
            domain: cosine_sim(query_embedding, centroid)
            for domain, centroid in self.domain_centroids.items()
        }
        return max(similarities, key=similarities.get)
```

---

## RAG 的语义缓存 <a id="semantic-caching-for-rag"></a>

语义缓存（Semantic Caching）能够识别新查询何时与历史查询表达实质相同的含义，并直接复用已缓存的结果。据生产系统实践报告，调优良好的语义缓存最高可带来 68% 的成本降低与 65 倍的延迟改善。

### 三层缓存架构

```
  用户查询
      |
      v
+---------------------+
| 第 1 层：精确缓存     |  Hash(query) -> response
| (Redis/Memcached)   |  TTL: 1 小时
| 命中率: ~15-25%      |  延迟: <5ms
+----------+----------+
           | 未命中
           v
+---------------------+
| 第 2 层：语义缓存     |  Embed(query) -> 最近邻检索
| (向量数据库)         |  阈值: cosine > 0.95
| 命中率: ~20-35%      |  延迟: <50ms
+----------+----------+
           | 未命中
           v
+---------------------+
| 第 3 层：文档缓存     |  缓存已检索的文本块
| （节省 Embedding 费用）|  跳过重复向量化
|                     |  TTL: 直至文档发生变更
+----------+----------+
           | 未命中
           v
    完整 RAG 流水线
```

### 语义缓存实现

```python
class SemanticCache:
    """基于查询语义相似度缓存 RAG 响应。"""

    def __init__(self, vector_store, similarity_threshold: float = 0.95):
        self.vector_store = vector_store
        self.threshold = similarity_threshold
        self.response_store = {}  # query_id -> 已缓存响应

    async def get(self, query: str) -> Optional[CachedResponse]:
        # 第 1 步：精确匹配（快速路径）
        exact_key = hashlib.sha256(query.encode()).hexdigest()
        if exact_key in self.response_store:
            return self.response_store[exact_key]

        # 第 2 步：语义匹配
        query_embedding = await embed(query)
        results = self.vector_store.search(
            query_embedding, top_k=1
        )

        if results and results[0].score >= self.threshold:
            cached_id = results[0].metadata["response_id"]
            cached = self.response_store.get(cached_id)
            if cached and not cached.is_expired():
                return cached

        return None

    async def put(
        self, query: str, response: str,
        sources: list[str], ttl_seconds: int = 3600
    ):
        query_embedding = await embed(query)
        response_id = str(uuid4())

        # 存储 Embedding 以便后续相似度检索
        self.vector_store.upsert(
            id=response_id,
            embedding=query_embedding,
            metadata={"response_id": response_id}
        )

        # 存储实际响应内容
        self.response_store[response_id] = CachedResponse(
            response=response,
            sources=sources,
            created_at=time.time(),
            ttl=ttl_seconds,
        )
```

### 缓存失效策略

| 策略 | 触发条件 | 适用场景 |
|------|---------|---------|
| **基于 TTL** | 固定时间过期 | 通用问答、新闻资讯 |
| **事件驱动** | 文档更新 Webhook | 企业知识库 |
| **版本标记** | 文档版本不匹配 | 合规敏感型场景 |
| **置信度门控** | 检索分数过低 | 高波动/易变领域 |

**关键原则**：务必将源文档 ID 与响应内容一并缓存。当任意源文档发生更新时，立即失效所有引用该文档的缓存条目。

```python
# 基于 Webhook 的缓存失效
@app.post("/webhook/document-updated")
async def on_document_updated(doc_id: str):
    # 查找所有使用了该文档的缓存条目
    affected = cache_index.find_by_source(doc_id)
    for entry in affected:
        semantic_cache.invalidate(entry.response_id)
    logger.info(f"Invalidated {len(affected)} cache entries for doc {doc_id}")
```

---

## 多索引策略 <a id="multi-index-strategies"></a>

单一的巨型索引（Monolithic Index）无法随规模扩展。生产系统会按领域、租户或文档类型对向量索引进行分区（Partition），以提升检索精度与运维隔离度。

### 索引分区模式

```
模式 1：按领域分索引（Per-Domain Indexes）
+--------+  +--------+  +--------+  +--------+
|  法务  |  |  人力   |  |  财务   |  |  研发   |
|  索引  |  |  索引   |  |  索引   |  |  索引   |
+--------+  +--------+  +--------+  +--------+
    |            |            |           |
    +------------+-----+------+-----------+
                       |
                  查询路由器
                       |
                   用户查询


模式 2：按租户分索引（独立竖井模型 Silo Model）
+----------+  +----------+  +----------+
|  租户 A   |  |  租户 B   |  |  租户 C   |
|   索引    |  |   索引    |  |   索引    |
|  (Acme)  |  | (Globex) |  | (Wayne)  |
+----------+  +----------+  +----------+


模式 3：共享索引 + 元数据过滤（共享池模型 Pool Model）
+-------------------------------------------+
|               共享向量索引                 |
|  +-------+  +-------+  +-------+          |
|  | doc_1 |  | doc_2 |  | doc_3 |  ...     |
|  | t:A   |  | t:B   |  | t:A   |          |
|  +-------+  +-------+  +-------+          |
|                                           |
|  WHERE tenant_id = "A"  <-- 过滤条件       |
+-------------------------------------------+
```

### 各模式的适用场景

| 模式 | 隔离性 | 成本 | 运维复杂度 | 最适合场景 |
|------|-------|------|-----------|-----------|
| **按领域分索引** | 中 | 中 | 中 | 拥有明确独立知识域的内部工具 |
| **按租户独立竖井（Silo）** | 最强 | 高 | 高 | 企业级 SaaS、强监管行业 |
| **共享池（Pool）** | 最弱 | 低 | 低 | 中小企业 SaaS、成本敏感型产品 |
| **混合桥接（Hybrid Bridge）** | 可配置 | 中 | 高 | 混合客户群（大企业 + 中小企业） |

### 分层索引策略

对于超大规模语料库，可采用双层索引：用粗粒度的“摘要索引（Summary Index）”进行路由，再用细粒度的“文本块索引（Chunk Index）”实现精准召回。

```
  查询：“企业版套餐的退款政策是什么？”
      |
      v
+--------------------+
| 摘要索引            |  包含文档级摘要
| （1 万条记录）      |  快速、宽泛检索
+--------+-----------+
         |
         | 识别出最匹配的 Top 3 文档
         v
+--------------------+
| 文本块索引          |  包含 500-token 文本块
| （200 万条记录）    |  精准、靶向检索
| 限定在这 3 篇文档内  |
+--------+-----------+
         |
         v
   Top 5 文本块 -> LLM
```

---

## RAG 流水线优化 <a id="rag-pipeline-optimization"></a>

朴素的串行 RAG 流水线会在每一个环节累加延迟。生产级流水线通过并行执行、批处理和异步化来满足亚秒级 SLA。

### 串行 vs 优化后的流水线

```
串行（朴素方案）：
查询 -> Embed(200ms) -> 检索(150ms) -> Rerank(300ms) -> 生成(800ms)
总耗时：~1450ms

优化后（并行 + 缓存）：
查询 ----+---> Embed(200ms) ---> 向量检索(150ms) ---+
        |                                         |--> RRF 融合 -> Rerank(300ms) -> 生成(800ms)
        +---> BM25 关键词检索(100ms) --------------+
        |
        +---> 缓存检查(5ms) -- 命中 --> 返回缓存结果（总耗时 5ms）

缓存未命中：~1050ms（Embedding 与关键词检索并行执行）
缓存命中：  ~5ms
```

### 并行检索

```python
async def parallel_retrieve(
    query: str,
    query_embedding: list[float],
    indexes: list[str],
) -> list[Chunk]:
    """并行执行向量检索、关键词检索和图谱遍历。"""

    tasks = [
        vector_search(query_embedding, index="main", top_k=20),
        bm25_search(query, index="main", top_k=20),
        # 可选：针对实体类查询执行基于图谱的检索
        graph_search(query, max_hops=2, top_k=10),
    ]

    # 所有检索策略并发执行
    results = await asyncio.gather(*tasks, return_exceptions=True)

    # 过滤失败任务（实现优雅降级）
    valid_results = [r for r in results if not isinstance(r, Exception)]

    # 使用倒数排名融合（Reciprocal Rank Fusion）合并结果
    merged = reciprocal_rank_fusion(valid_results, k=60)

    return merged[:20]  # 融合后返回 Top 20
```

### 批量 Embedding

在同时处理文档摄取或高并发查询时，将 Embedding 调用合并成批次（Batch），以最大化 GPU 利用率。

```python
class EmbeddingBatcher:
    """批量聚合 Embedding 请求以降低单次调用开销。"""

    def __init__(self, model: str, batch_size: int = 64, max_wait_ms: int = 50):
        self.model = model
        self.batch_size = batch_size
        self.max_wait = max_wait_ms / 1000
        self.queue: asyncio.Queue = asyncio.Queue()
        self._running = True

    async def embed(self, text: str) -> list[float]:
        """提交单条文本并等待其 Embedding 结果。"""
        future = asyncio.Future()
        await self.queue.put((text, future))
        return await future

    async def _batch_loop(self):
        """后台循环：收集并处理请求批次。"""
        while self._running:
            batch = []
            try:
                # 至少等待一个请求进入队列
                item = await asyncio.wait_for(
                    self.queue.get(), timeout=1.0
                )
                batch.append(item)

                # 继续收集更多请求，直至达到 batch_size 或超过最大等待时间
                deadline = time.time() + self.max_wait
                while len(batch) < self.batch_size and time.time() < deadline:
                    try:
                        item = await asyncio.wait_for(
                            self.queue.get(),
                            timeout=max(0, deadline - time.time())
                        )
                        batch.append(item)
                    except asyncio.TimeoutError:
                        break

                # 批量执行向量化
                texts = [t for t, _ in batch]
                embeddings = await embed_batch(self.model, texts)

                for (_, future), emb in zip(batch, embeddings):
                    future.set_result(emb)

            except asyncio.TimeoutError:
                continue
```

### 提前检索结合流式生成

在用户尚未输入完成时（基于输入停顿检测）便提前触发检索，并在生成过程中将 Token 实时流式输出给用户。

```
时间线：
0ms     用户开始输入...
300ms   检测到停顿 -> 投机性触发提前检索
500ms   用户提交查询
        检索已经进行了 200ms -> 于 650ms 完成
650ms   开始 Rerank 重排
950ms   首个生成 Token 流式推送给用户
1800ms  完整响应生成完毕

对比未采用投机性提前检索的方案：
0ms     用户提交查询
200ms   Embedding 向量化
350ms   检索完成
650ms   Rerank 重排
1500ms  首个 Token 输出
2300ms  完整响应生成完毕
```

---

## 纠错式 RAG：自检式检索

纠错式 RAG（Corrective RAG，CRAG）在检索与生成之间增加了一层校验机制。系统会在生成回答前，先评估检索到的文档是否真正能够回答该查询。

### CRAG 决策循环

```
  用户查询 (User Query)
      |
      v
  检索 Top-K (Retrieve Top-K)
      |
      v
+------------------------+
| 相关性评分器            |  "这些文档与查询相关吗？"
| (Relevance Grader)     |
| (LLM 或专用分类器)      |
+-----------+------------+
            |
     +------+------+----------+
     |             |          |
     v             v          v
  CORRECT      AMBIGUOUS    WRONG
  (正确)        (模糊)       (错误)
     |             |          |
     v             v          v
  直接生成      通过网页搜索   丢弃结果，
               补充信息       改写查询后
                             重新检索
```

AMBIGUOUS 分支需要网页搜索后端支持，而如今已有网关开始直接提供这类能力。Cloudflare 的 Web Search API（2026 年 10 月 2 日进入 Beta 测试）运行在 AI Gateway 内部，可从 Ceramic.ai、Exa 和 Linkup 返回结构化的网页片段，按合作方官方目录价计费且无额外加价，并通过网关统一完成计费与日志记录。无论由谁提供搜索结果，都必须将其视为不可信输入：网页内容可能携带提示词注入（Prompt Injection），因此应将其放入独立且带有明确标签的上下文块中，绝不能让它在 Prompt 中的优先级高于租户自身的文档。

### 代码实现

```python
class CorrectiveRAG:
    """Self-correcting RAG pipeline with retrieval quality checks."""

    def __init__(self, max_corrections: int = 2):
        self.max_corrections = max_corrections

    async def answer(self, query: str) -> RAGResponse:
        attempts = 0
        current_query = query
        all_sources = []

        while attempts <= self.max_corrections:
            # 步骤 1：检索
            chunks = await retrieve(current_query, top_k=10)

            # 步骤 2：评估相关性
            grade = await self._grade_relevance(query, chunks)

            if grade.verdict == "correct":
                # 高置信度检索结果，直接生成回答
                return await self._generate(query, chunks, all_sources)

            elif grade.verdict == "ambiguous":
                # 通过额外搜索补充信息
                web_results = await web_search(current_query)
                chunks = self._merge_and_dedupe(chunks, web_results)
                return await self._generate(query, chunks, all_sources)

            else:  # "wrong"（结果错误/不相关）
                # 改写查询并重试
                current_query = await self._reformulate(
                    original_query=query,
                    failed_query=current_query,
                    reason=grade.reason,
                )
                all_sources.extend(chunks)
                attempts += 1

        # 重试次数耗尽：附带免责说明尽力生成回答
        return await self._generate_with_caveat(query, all_sources)

    async def _grade_relevance(
        self, query: str, chunks: list[Chunk]
    ) -> RelevanceGrade:
        """Use LLM to grade whether chunks answer the query."""
        prompt = f"""Given this query and retrieved documents, assess relevance.

Query: {query}

Documents:
{self._format_chunks(chunks)}

Respond with:
- verdict: "correct" (docs clearly answer the query)
- verdict: "ambiguous" (docs partially relevant, need supplementing)
- verdict: "wrong" (docs are irrelevant to the query)
- reason: brief explanation

JSON response:"""

        result = await llm_call(prompt, response_format="json")
        return RelevanceGrade(**json.loads(result))
```

### Self-RAG：评判 Token

自我反思 RAG（Self-RAG）通过内联评判 Token（Critic Tokens）扩展了上述模式，使模型能够在每一步自主评估自身输出：

1. **[Retrieve]**：我需要检索吗？（Yes/No）
2. **[Relevant]**：检索到的信息是否相关？（Yes/No）
3. **[Supported]**：我的回答是否有证据支撑？（Fully/Partially/No）
4. **[Useful]**：这个回答是否真正有用？（评分 1-5）

若任意一项评判检查未通过，模型就会回退到前面的步骤重新执行。

---

## 自适应检索（Adaptive Retrieval）

并非每个查询都能从检索中获益。自适应检索会动态决策是否需要检索、检索多少内容，以及从哪些数据源检索。

### 检索决策树

```
  用户查询
      |
      v
  "该查询是否需要外部知识？"
      |
  +---+---+
  |       |
 否      是
  |       |
  v       v
直接    "检索需求的复杂程度如何？"
LLM       |
作答  +---+--+---------+
      |      |         |
      v      v         v
    单跳    多跳      Agentic
    检索    检索     （需要规划）
      |      |         |
      v      v         v
   1 个索引  2-3 个索引 完整 Agent
   top-5    top-10     执行循环
```

### 查询复杂度评估器

```python
class AdaptiveRetriever:
    """Decides retrieval strategy based on query characteristics."""

    async def retrieve(self, query: str) -> RetrievalPlan:
        # 优先使用快速启发式规则
        if self._is_general_knowledge(query):
            return RetrievalPlan(strategy="none", reason="general knowledge")

        if self._is_simple_lookup(query):
            return RetrievalPlan(
                strategy="single_hop",
                indexes=["primary"],
                top_k=5,
            )

        # 对模糊情况采用基于 LLM 的评估
        plan = await self._plan_retrieval(query)
        return plan

    def _is_general_knowledge(self, query: str) -> bool:
        """Check if query is about widely known facts."""
        general_indicators = [
            "what is", "who is", "define", "explain the concept",
        ]
        has_org_refs = bool(re.search(
            r"(our|my|the company|internal|proprietary)", query.lower()
        ))
        is_general = any(
            query.lower().startswith(g) for g in general_indicators
        )
        return is_general and not has_org_refs

    def _is_simple_lookup(self, query: str) -> bool:
        """Check if query can be answered with a single document."""
        single_hop_patterns = [
            r"what is (the|our) .+ policy",
            r"how (do I|to) .+",
            r"where (can I|do I) find",
        ]
        return any(re.search(p, query.lower()) for p in single_hop_patterns)
```

### 基于 Token 预算感知的检索

根据可用 Token 预算与预期回答复杂度，动态调节检索投入规模。

```python
def plan_retrieval_budget(query: str, max_budget_tokens: int = 4000):
    """Allocate token budget across retrieval and generation."""

    complexity = estimate_complexity(query)  # 1-5 分制

    if complexity <= 2:
        # 简单查询：精简上下文，为生成阶段预留更多 Token
        return {"context_tokens": 1000, "generation_tokens": 3000, "top_k": 3}
    elif complexity <= 4:
        # 中等复杂度：均衡分配
        return {"context_tokens": 2500, "generation_tokens": 1500, "top_k": 8}
    else:
        # 复杂查询：重度检索，精简生成
        return {"context_tokens": 3500, "generation_tokens": 500, "top_k": 15}
```

### 作为托管能力的自适应推理投入

如今，托管检索服务已开始将这种逐级升级模式直接作为配置项提供。Azure AI Search 知识库已在 REST API `2026-04-01` 中正式全面可用（GA，支持抽取式检索；查询规划与答案合成仍处于预览阶段），而 `2026-08-01-preview` API 进一步新增了 `auto` 投入级别（`"retrievalReasoningEffort": {"kind": "auto"}`，需要在知识库上绑定模型，在更早的 API 版本上会返回 400 错误）：系统会先执行一次轻量级检索，仅在事实依据（Grounding）不足时才升级至 LLM 查询规划，最高可升级至中等（medium）投入级别。同一预览版还支持通过服务端推送事件（SSE）流式返回检索结果，并允许按知识源跳过重排序（Reranking）。如果你选择自建路由器，可以沿用这一架构范式：低成本路径必须作为默认选项，而触发升级的依据必须是可度量的事实依据信号，而不是对查询复杂度的主观猜测。

---

## 成本优化模式

在大规模生产环境下，RAG 的成本会在 Embedding、检索、重排序（Reranking）与生成四个环节叠加放大。未经优化的系统花费可能是必要成本的 10 到 50 倍。

### 典型 RAG 查询的成本拆解

```
组件              单次查询成本      总成本占比    优化手段
-----------------------------------------------------------------
Embedding         $0.000005         ~1%           批处理 + 缓存
向量检索          $0.00001          ~2%           索引优化
重排序            $0.0001           ~5-15%        简单查询跳过重排
LLM 生成          $0.0004-0.008     ~80-95%       模型分层路由、缓存
-----------------------------------------------------------------
总计（未优化）    ~$0.001-0.01
总计（已优化）    ~$0.0002-0.002    (降低 5-10 倍)
```

### 分层模型路由策略

```
                查询复杂度
                低          中            高
             +----------+----------+----------+
 生成模型     |  小模型   |  中模型   |  大模型   |
             | (GPT-6   | (Sonnet  | (Opus    |
             |  Luna)   |  5.5)    |  5.5)    |
             | ~$0.0004 | ~$0.008  | ~$0.016  |
             +----------+----------+----------+

 重排序       |  跳过     | 轻量级    | 交叉编码器|
             |          | 重排器    | (Cross-  |
             |          |          | encoder) |
             +----------+----------+----------+
```

上述成本按单次请求 2.6K 输入 Token、300 输出 Token 计算，采用 2026 年 11 月 2 日的官方目录价（自 10 月 1 日以来未作调整），且未计入推理 Token（Reasoning Tokens）。需要注意价格差距的分布位置：Claude Opus 5.5（$4 / $20）仅为 Sonnet 5.5（$2 / $10）的 2 倍，而 Sonnet 5.5 或 GPT-6 Sol 则是 GPT-6 Luna 的 20 倍。因此，如今路由策略的大部分收益集中在「小模型 / 中模型」边界上，应当把分类器的优化精力投入于此；而在「中模型 / 大模型」边界上做路由，其收益几乎难以抵消误判带来的损耗。

### 渐进式精细化模式

先用最小成本的检索尝试作答，仅当用户继续追问或系统置信度较低时，才逐级升级处理策略。

```python
class ProgressiveRAG:
    """Start cheap, escalate only when needed."""

    async def answer(self, query: str, session: Session) -> str:
        # 第 1 级：尝试语义缓存
        cached = await self.cache.get(query)
        if cached:
            return cached.response  # 成本：约 $0

        # 第 2 级：快速检索 + 小模型
        chunks = await retrieve(query, top_k=3)
        response = await generate(
            query, chunks, model="gpt-6-luna"
        )

        # 检查置信度
        if response.confidence > 0.85:
            await self.cache.put(query, response)
            return response.text  # 成本：约 $0.0003

        # 第 3 级：深度检索 + 重排序 + 更大模型
        chunks = await retrieve(query, top_k=15)
        reranked = await rerank(query, chunks, top_k=5)
        response = await generate(
            query, reranked, model="claude-sonnet-5-5"  # 替代将于 2026 年 11 月 30 日退役的 claude-sonnet-4-5
        )

        if response.confidence > 0.7:
            await self.cache.put(query, response)
            return response.text  # 成本：约 $0.008

        # 第 4 级：完整 Agentic 流水线（成本高但最彻底）
        return await self.agentic_pipeline.run(query)  # 成本：约 $0.05
```

### 成本护栏（Cost Guardrails）

```python
class CostGuard:
    """Prevent runaway costs in production RAG."""

    def __init__(self):
        self.daily_budget = 500.0  # 每日上限 $500
        self.per_query_limit = 0.10  # 单次查询上限 $0.10
        self.per_user_hourly = 1.0  # 单用户每小时上限 $1

    async def check(self, user_id: str, estimated_cost: float) -> bool:
        daily_spent = await self.get_daily_spend()
        if daily_spent + estimated_cost > self.daily_budget:
            raise BudgetExceededError("Daily budget exhausted")

        user_spent = await self.get_user_hourly_spend(user_id)
        if user_spent + estimated_cost > self.per_user_hourly:
            raise RateLimitError("User hourly budget exceeded")

        if estimated_cost > self.per_query_limit:
            # 降级至更低成本策略
            return False  # 通知调用方改用低成本路径

        return True
```

### 自建与采购权衡：托管 RAG 单价分析

如今托管检索服务已公布按次查询的明确单价，这使得「自建还是采购」成为一道可以直接核算的算术题。Cloudflare AI Search 于 2026 年 10 月 1 日正式全面可用（GA）：底层基于 Workers AI、Vectorize、R2 与 Browser Run，支持向量检索与关键词检索并行执行并融合排序，提供可选的重排序（Reranking）、面向扫描版 PDF 的可选 OCR，以及基于 Qwen3-VL-Embedding 的图像检索。2026 年 11 月 2 日，Cloudflare 将计费起始日期从 2026 年 11 月 1 日推迟至 12 月 1 日（单价与免费额度不变，此前用量不收费），同时将默认同步间隔从 6 小时调整为 24 小时。如果你的数据时效性 SLO 要求高于一天，请务必显式设置同步间隔（支持 15 分钟至 24 小时），否则新文档在下次同步前将处于不可检索状态。具体计费项如下：

| 计费项 | 价格 | 每月免费额度（所有 Workers 套餐均包含） |
|---|---|---|
| 数据摄取（Ingestion） | 每 100 万 Token $0.75，图像处理另加每 100 万 Token $0.50 | 500 万 Token |
| 存储（Storage） | 每 GB·月 $2.00 | 10 GB |
| 语义查询（向量或混合检索） | 每 1,000 次 $0.75 | 1,000 次 |
| 全文查询（Full-text queries） | 每 1,000 次 $0.10 | 1,000 次 |

按每月 100 万次混合查询计算，检索费用仅为 $750：这远低于维护自建技术栈所需投入的工程人力成本。但若达到 1,000 QPS（每月约 26 亿次查询），仅检索费用就高达每月约 $190 万，这笔预算足以支撑大量自托管向量数据库节点以及专职值班（On-call）轮值团队。两者的盈亏平衡点大致落在每月数千万次查询的量级；建议结合自身的基础设施与人力成本具体核算。其他厂商也在打包提供同类全栈方案：Cohere Compass Cloud（2026 年 9 月 25 日开启内测）将文档解析、稠密加稀疏 Embedding、权限感知检索以及重排序封装在一个 MCP 服务器之后，供 Agent 逐步收窄语料范围。

**生命周期风险是「采购方案」的另一面权衡。** OpenAI 于 2026 年 8 月 26 日下线了 Assistants API。向量存储层得以保留：Responses API 的 `file_search` 工具直接沿用了相同的 `vector_store_ids` 以及 `max_num_results` 和元数据过滤参数，因此索引无需重新摄取；但 Thread 与 Run 的编排代码必须全部重写。务必保持检索存储层与编排层的解耦，使任一层都能独立迁移而不牵连另一层。

---

## 故障模式与调试排查

生产级 RAG 系统的故障概率具有连乘放大效应。如果三个阶段各自的可靠性均为 95%，整体可靠性就会降至 0.95 × 0.95 × 0.95 = 0.86。因此，深入理解各类故障模式至关重要。

### RAG 故障分类体系

```
+------------------------------------------------------------------+
|                    RAG 故障模式 (RAG Failure Modes)                |
+------------------------------------------------------------------+
|                                                                    |
|  检索故障 (RETRIEVAL FAILURES)   生成故障 (GENERATION FAILURES)    |
|  +-------------------------+    +-----------------------------+   |
|  | 文档缺失                 |    | 上下文良好仍产生幻觉         |   |
|  |（未建立索引）            |    |                             |   |
|  +-------------------------+    +-----------------------------+   |
|  | 分块错误                 |    | 忽略检索到的上下文           |   |
|  |（精确率低）              |    |                             |   |
|  +-------------------------+    +-----------------------------+   |
|  | 分块遗漏                 |    | 过度依赖单一信息源           |   |
|  |（召回率低）              |    |                             |   |
|  +-------------------------+    +-----------------------------+   |
|  | Embedding 过期           |    | 伪造引用来源                 |   |
|  |（语义漂移）              |    |                             |   |
|  +-------------------------+    +-----------------------------+   |
|                                                                    |
|  系统故障 (SYSTEM FAILURES)      质量故障 (QUALITY FAILURES)       |
|  +-------------------------+    +-----------------------------+   |
|  | 索引不可用               |    | 分块破坏语义                 |   |
|  +-------------------------+    +-----------------------------+   |
|  | Embedding 服务超时       |    | 上下文窗口溢出               |   |
|  +-------------------------+    +-----------------------------+   |
|  | Reranker 内存溢出 (OOM)  |    | 回答过于含糊                 |   |
|  +-------------------------+    |（过度免责兜底）              |   |
|                                 +-----------------------------+   |
|                                                                    |
+------------------------------------------------------------------+
```

### 许多检索故障本质上是分块故障

检索器只能返回分块器（Chunker）切分出来的文档块。如果一条事实被截断在两个分块之间，或者某个分块被剥离了赋予其语义上下文的章节标题，那么无论 Embedding 和 Reranker 多么优秀，都无法正确检索到它。因此，当下方排查清单指向检索问题时，请先检查分块质量，再考虑更换 Embedding 模型。常见的分块故障包括：

- **分块过小**：丢失上下文。例如“价格为 $200”——到底什么东西价格为 $200？
- **分块过大**：稀释相关性。一个 2000 Token 的分块中只有 1 句话与查询相关。
- **边界切分错误**：表格或列表被从中间截断到两个分块中。
- **元数据缺失**：分块缺少标题、文档名称或章节上下文信息。

### 调试排查清单

```
当 RAG 质量下降时，按以下顺序排查：

1. 检索质量（最常见根因，优先检查）
   [ ] 将查询与检索到的分块并排记录到日志中
   [ ] 针对 20 个失败查询手工计算检索 Precision@K
   [ ] 检查相关文档是否确实存在于索引中
   [ ] 对比 BM25 与向量检索结果：若 BM25 胜出，说明 Embedding 已过期

2. 分块质量（第二顺位检查）
   [ ] 随机抽样 50 个分块：它们在脱离上下文时是否语义完整？
   [ ] 检查表格、列表、代码块的切分边界
   [ ] 验证元数据（title、section、doc_id）是否完整保留

3. 重排序质量（第三顺位检查）
   [ ] 对比重排序前后的结果排序
   [ ] 检查 Reranker 是否把真正相关的结果排到了后面

4. 生成质量（最后检查）
   [ ] 使用完美上下文（人工精选）测试：LLM 是否仍然出错？
   [ ] 检查是否存在上下文窗口溢出（分块被截断）
   [ ] 验证系统 Prompt 是否与检索到的上下文存在指令冲突
```

### Agentic RAG 故障模式

Agentic RAG 会引入三种额外的故障模式：

1. **检索震荡（Retrieval Thrash）**：Agent 反复执行检索却无法收敛到答案。链路追踪中通常会出现高度相似的重复查询和来回摇摆的搜索词。修复方案：将每次任务的检索迭代次数限制在 3-5 次以内，并在会话内跟踪查询去重。

2. **工具风暴（Tool Storms）**：Agent 在单轮对话中过度频繁地调用工具。修复方案：为单次查询设置工具调用次数上限与成本上限。

3. **上下文膨胀（Context Bloat）**：Agent 累积了过多检索到的分块，导致上下文窗口溢出。修复方案：实现滑动窗口机制，在上下文超过阈值时丢弃最早加入的分块。

---

## 监控与告警

生产级 RAG 需要在常规应用指标之外建立专项监控体系。应从第一天起就把系统化评测（Eval）作为刚性要求，而非沿用早期 RAG 时代「先上线、后评测」的做法；关于具体评测指标与裁判分层（Judge Tiers），请参阅 [RAG 评测模式](13-rag-evaluation-patterns.md)。

### RAG 监控技术栈

```
+--------------------------------------------------------------------+
|                RAG 可观测性分层 (RAG Observability Layers)           |
+--------------------------------------------------------------------+
|                                                                    |
|  L1: 基础设施层 (INFRASTRUCTURE)    L2: 流水线层 (PIPELINE)         |
|  +----------------------------+    +----------------------------+  |
|  | 延迟 (p50/p95/p99)          |    | 检索 Precision@K           |  |
|  | 错误率                      |    | 检索 Recall@K              |  |
|  | 吞吐量 (QPS)                |    | Reranker 有效性            |  |
|  | 缓存命中率                  |    | 分块利用率                 |  |
|  | 索引规模 / 增长率           |    | 上下文窗口填充率           |  |
|  +----------------------------+    +----------------------------+  |
|                                                                    |
|  L3: 质量层 (QUALITY)              L4: 业务层 (BUSINESS)            |
|  +----------------------------+    +----------------------------+  |
|  | 忠实度评分 (Faithfulness)   |    | 用户满意度 (点赞/点踩)     |  |
|  | 回答相关性                  |    | 任务完成率                 |  |
|  | 幻觉率                      |    | 转人工率                   |  |
|  | 引用准确率                  |    | 单次成功查询成本           |  |
|  +----------------------------+    +----------------------------+  |
|                                                                    |
+--------------------------------------------------------------------+
```

### 核心指标与告警阈值

| 指标 | 目标值 | 告警阈值 | 应对措施 |
|---|---|---|---|
| **p95 延迟** | <2s | >5s | 扩容检索基础设施 |
| **缓存命中率** | >40% | <20% | 调优相似度阈值 |
| **检索 Precision@5** | >0.7 | <0.5 | 重新评估分块策略 |
| **忠实度（Faithfulness）** | >0.9 | <0.8 | 审查生成 Prompt |
| **幻觉率** | <5% | >10% | 收紧事实依据约束 Prompt |
| **空检索率** | <2% | >5% | 检查索引覆盖率 |
| **单次查询成本** | <$0.005 | >$0.02 | 复核模型分层策略 |

### 端到端链路日志

每次查询都应当生成一条全链路追踪记录（Trace），通过统一的请求 ID 将流水线各阶段串联起来。

```python
@dataclass
class RAGTrace:
    request_id: str
    timestamp: datetime
    query: str
    route: str                    # "simple_rag"、"complex_rag" 等
    cache_hit: bool
    retrieval_latency_ms: float
    chunks_retrieved: int
    chunks_after_rerank: int
    rerank_latency_ms: float
    generation_model: str
    generation_latency_ms: float
    total_latency_ms: float
    input_tokens: int
    output_tokens: int
    estimated_cost: float
    faithfulness_score: float     # 0-1 分制，异步计算
    user_feedback: Optional[str]  # 点赞 / 点踩

    def to_dict(self) -> dict:
        return asdict(self)
```

### 自动化质量抽样评测

对生产环境查询样本定期执行离线评测，在用户察觉之前及时发现质量漂移。

```python
async def nightly_quality_check(sample_size: int = 200):
    """Sample production queries and evaluate RAG quality."""
    traces = await get_recent_traces(limit=sample_size)

    scores = []
    for trace in traces:
        # 对查询重新执行评测
        eval_result = await evaluate_rag_response(
            query=trace.query,
            response=trace.response,
            retrieved_chunks=trace.chunks,
            metrics=["faithfulness", "relevancy", "context_precision"],
        )
        scores.append(eval_result)

    avg_faithfulness = mean([s.faithfulness for s in scores])
    avg_relevancy = mean([s.relevancy for s in scores])

    if avg_faithfulness < 0.85:
        alert("RAG faithfulness degraded", severity="high")
    if avg_relevancy < 0.70:
        alert("RAG relevancy degraded", severity="medium")

    publish_metrics("rag.nightly.faithfulness", avg_faithfulness)
    publish_metrics("rag.nightly.relevancy", avg_relevancy)
```

---

## 扩展至百万级文档

从数千份文档扩展到数百万份文档，会在索引吞吐量、检索延迟以及索引管理方面带来挑战。

### 扩展维度

```
文档量：    1K   -->  100K  -->  1M   -->  100M
            |         |          |         |
分块数：    10K       1M         10M       1B
            |         |          |         |
索引大小：  50MB      5GB        50GB      5TB
            |         |          |         |
策略：      单节点    单节点 +   分片索引  分布式集群 +
                      副本                 分层存储
```

### 大规模数据摄取流水线

```
  文档数据源
  （S3、数据库、API、文件共享）
         |
         v
+-------------------+
| 摄取队列          |  （Kafka / SQS）
| - 去重            |
| - 优先级队列      |
+--------+----------+
         |
    +----+----+----+----+
    |    |    |    |    |     并行工作节点（Workers）
    v    v    v    v    v
  +--+ +--+ +--+ +--+ +--+
  |W1| |W2| |W3| |W4| |W5|  解析 + 分块 + Embedding
  +--+ +--+ +--+ +--+ +--+
    |    |    |    |    |
    +----+----+----+----+
         |
         v
+-------------------+
| 向量数据库集群    |
| （按 doc_type 或  |
|   tenant_id 分片）|
+-------------------+
```

### 分片策略

| 策略 | 工作原理 | 优点 | 缺点 |
|------|----------|------|------|
| **基于哈希（Hash-based）** | shard = hash(doc_id) % N | 分布均匀 | 需要跨分片查询 |
| **基于范围（Range-based）** | 按日期范围分片 | 基于时间的查询速度快 | 各分片大小不均 |
| **基于业务域（Domain-based）** | 按文档类型分片 | 无需跨分片查询 | 各业务域负载不均衡 |
| **基于租户（Tenant-based）** | 按 tenant_id 分片 | 隔离性完美 | 会产生大量小分片 |

### 索引维护

在百万级文档规模下，索引维护会成为一项关键的运维工作。

```python
class IndexMaintenanceScheduler:
    """大规模场景下保障索引健康的定时任务。"""

    async def run_daily(self):
        # 1. 检测并重新生成过期文档的 Embedding
        stale_docs = await find_docs_with_old_embeddings(
            older_than_days=90,
            embedding_model_version="v2"  # 当前版本为 v3
        )
        if stale_docs:
            await enqueue_reembedding(stale_docs)

        # 2. 清理孤立向量（文档已删除但向量仍残留）
        orphans = await find_orphaned_vectors()
        if orphans:
            await delete_vectors(orphans)

        # 3. 压缩并优化索引
        for shard in await list_shards():
            if shard.fragmentation_pct > 20:
                await compact_shard(shard.id)

        # 4. 验证索引健康状态
        for shard in await list_shards():
            health = await check_shard_health(shard.id)
            if not health.ok:
                alert(f"Shard {shard.id} unhealthy: {health.reason}")
```

### 无停机重新生成 Embedding

“更换新的 Embedding 模型就意味着必须全量重建索引”已不再是唯一的选择：

- **共享 Embedding 空间（Shared embedding spaces）。** Voyage 4 系列（voyage-4-large 每 1M Token $0.12、voyage-4 $0.06、voyage-4-lite $0.02，外加开放权重的 voyage-4-nano）共享同一个向量空间，Cohere 的 `embed-v5.0-pro` 与 `-fast`（2026 年 9 月 30 日发布）也是如此。只需用大模型建一次索引，查询时改用小模型即可；你可以随时更换查询侧模型而无需触动现有索引。Qdrant 的 Constella 研究预览版（2026 年 9 月 29 日）将这一思路进一步推进：固定使用 Stella（400M）构建文档索引，搭配可热插拔的查询编码器，其中 34.5M 参数的 Constella Nano 在 CPU 延迟降低 12 倍的情况下，仍保留了 Stella 在 BEIR nDCG@10 上约 91% 的表现（厂商报告数据）。
- **在线回填（Online backfill）。** 当文档侧向量必须变更时，可以新增第二个向量字段，在后台执行回填，在黄金评测集（Golden Set）上对两个字段进行影子查询（Shadow-query）对比，然后再完成切换。Milvus 3.0（2026 年 7 月）支持在线添加、回填与删除列，使其成为覆盖数亿行数据的高频可行路径。
- **数据库内置 Embedding（Embedding inside the database）。** MongoDB Atlas Automated Embedding（2026 年 8 月 13 日正式可用 / GA）与 turbopuffer 原生 Embedding（2026 年 9 月 29 日 GA）省去了同步流水线，但会将索引绑定到厂商选定的模型版本。在采用之前，务必确认模型升级与重新生成 Embedding 的调度及计费方式。

### 内存分层与量化

在 1,536 维 float32 精度下，单条向量占用 6 KB 空间，因此 10 亿个分块仅向量本身（尚未计入图索引开销）就高达约 6 TB。基于旋转的低比特量化（Rotation-based low-bit quantization）是主要的优化手段，且它属于**按需开启（opt-in）或预览特性，而非默认开启**：Qdrant 在 1.18 中加入了基于 Hadamard 旋转的 TurboQuant，在 1.19 中新增了仅保留 4-bit 的 Turbo4 存储类型（由于不再保留原始向量，体积比“float32 原向量 + 4-bit 副本”方案缩小 9 倍，但代价是峰值召回率有所下降），并在 1.20 中增加了 `turbo8` 与 `turbo16` 数据类型；Weaviate 1.39 预览了 4-bit 旋转量化（Rotational Quantization，将 1,536 维向量从 6,144 字节压缩至 784 字节），1.40 则进一步加入了中心化 RQ4 变体。此外，Qdrant 1.19 还用统一的 `memory` 配置（pinned、cached 或 cold）取代了原有的 `on_disk` / `always_ram`，覆盖向量、HNSW、稀疏索引以及载荷（Payload）索引。

生产环境中的标准模式是：将量化后的向量常驻（pinned）于内存以用于候选召回，将全精度原始向量以冷数据形式存放在磁盘上用于对 Top 候选结果进行重评分（Rescoring），并在每次调整量化配置后，以精确 kNN（exact kNN）为基准测量 ANN 召回率（参见[RAG 评测模式](13-rag-evaluation-patterns.md#separate-the-embedder-from-the-index)）。

### 用于检索的只读副本

将读写路径分离，使数据摄取绝不会拖累查询延迟。

```
    摄取流水线                        查询流水线
        |                                |
        v                                v
  +-----------+       数据复制      +-----------+
  |   主节点  | ------------------> |   副本    |
  | （写入）  |                     | （读取）  |
  +-----------+                     +-----------+
                                    |   副本    |
                                    | （读取）  |
                                    +-----------+
                                    |   副本    |
                                    | （读取）  |
                                    +-----------+
```

---

## 多租户 RAG 隔离（Multi-Tenant RAG Isolation）

多租户 RAG 是 SaaS 产品中最常见的生产模式。一旦隔离机制出错，就会导致租户之间的数据泄漏，这是一项严重的安全事故。

### 三种隔离模型

```
孤岛模型 / SILO MODEL（隔离性最强）
+----------+  +----------+  +----------+
|  租户 A  |  |  租户 B  |  |  租户 C  |
| +------+ |  | +------+ |  | +------+ |
| | 索引 | |  | | 索引 | |  | | 索引 | |
| +------+ |  | +------+ |  | +------+ |
| | 缓存 | |  | | 缓存 | |  | | 缓存 | |
| +------+ |  | +------+ |  | +------+ |
+----------+  +----------+  +----------+
成本：$$$$    最适合：大型企业、强监管行业


池化模型 / POOL MODEL（成本效益最高）
+-------------------------------------------+
|                 共享索引                  |
|  [A] [B] [A] [C] [B] [A] [C] [B] [C]     |
|                                           |
|  每次查询均包含：                         |
|  WHERE tenant_id = ? （强制要求）         |
+-------------------------------------------+
成本：$       最适合：中小微企业 SaaS


桥接模型 / BRIDGE MODEL（混合模式）
+------------+  +----------------------------+
|   租户 A   |  |           共享池           |
| （企业级） |  |  [B] [C] [D] [E] [F] [G]   |
| +--------+ |  |                            |
| |独立索引| |  |  WHERE tenant_id = ?       |
| +--------+ |  +----------------------------+
+------------+
成本：$$      最适合：混合型客户群体
```

### 安全性：纵深防御（Defense in Depth）

```python
class TenantIsolatedRetriever:
    """在每一个检索层级强制实施多租户隔离。"""

    async def retrieve(
        self, query: str, tenant_id: str, user_id: str
    ) -> list[Chunk]:
        # 第 1 层：每次查询都必须强制传入租户 ID
        if not tenant_id:
            raise SecurityError("tenant_id required for retrieval")

        # 第 2 层：校验用户是否归属于该租户
        if not await self.authz.user_in_tenant(user_id, tenant_id):
            raise AuthorizationError("User not in tenant")

        # 第 3 层：在数据库层面应用租户过滤条件
        chunks = await self.vector_db.search(
            query_embedding=await embed(query),
            filter={"tenant_id": {"$eq": tenant_id}},  # 始终强制过滤
            top_k=10,
        )

        # 第 4 层：检索后二次校验
        for chunk in chunks:
            assert chunk.metadata["tenant_id"] == tenant_id, \
                f"Cross-tenant leak detected: {chunk.id}"

        # 第 5 层：审计日志记录
        await self.audit_log.record(
            action="retrieve",
            tenant_id=tenant_id,
            user_id=user_id,
            chunk_ids=[c.id for c in chunks],
        )

        return chunks
```

### 租户过滤器无法阻断的泄漏渠道

强制执行的 `tenant_id` 过滤器可以阻断跨租户的**检索结果**，但无法阻断跨租户的**信号泄漏**：

| 渠道 | 泄漏方式 | 缓解措施 |
|------|----------|----------|
| **共享 BM25 统计信息** | 在池化索引中，IDF 是基于所有租户的文档共同计算的，因此某个租户的词汇分布会影响另一个租户的排序，评分也会反映全语料库范围的词频 | 采用每租户独立 IDF（Qdrant 1.19 已在稀疏/BM25 检索中新增支持），或采用孤岛式词法索引 |
| **推理前缀缓存** | 在自建推理引擎上，共享前缀缓存会形成一种时序侧信道（Timing Oracle），可探测其他租户是否发送过相同前缀 | 在每条代码路径上使用每租户独立的缓存盐值（Cache Salt）。vLLM GHSA-935w-9g4m-p28p（已在 0.30.0 修复）就是一条遗漏了该盐值的路径；请运行 vLLM 0.32.0 及以上版本——这是当前的安全基线（同时修复了 CVE-2026-115912 和 CVE-2026-115915） |
| **语义响应缓存（Semantic response cache）** | 基于租户 A 的文档生成的回答，被直接返回给了提出相似查询的租户 B | 缓存键必须包含租户 ID 与 ACL 权限集合，绝不能全局共享 |
| **引擎层漏洞** | 任何被允许构建索引的角色都可能触发的漏洞 | pgvector 0.8.7（2026 年 10 月 1 日）修复了 CVE-2026-103484，该漏洞为 IVFFlat 构建过程中的溢出缺陷，在 0.8.6 及以下版本中可能导致代码执行。切勿向应用角色授予创建索引的权限，并确认你使用的托管 Postgres 已合入该补丁 |

如今，“孤岛（Silo）”也可以指代客户自有的云账号环境：Pinecone BYOC（2026 年 9 月 23 日在 AWS、Google Cloud 与 Azure 上正式可用）将数据平面——包括向量、文档、元数据以及请求载荷——完全运行在客户自己的云环境中，而厂商的控制平面仅通过出站调用对其进行管理。

### 租户感知的数据摄取

从数据摄取到内容生成的每一个流水线阶段，都必须注入租户上下文。

```
文档上传（租户 A）
        |
        v
  +---------------------+
  | 校验文档归属权      |  该文档是否属于租户 A？
  +---------------------+
        |
        v
  +---------------------+
  | 分块 + Embedding    |  为每个分块附加 tenant_id
  +---------------------+
        |
        v
  +---------------------+
  | 带元数据建立索引    |  {"tenant_id": "A", "doc_id": "...", ...}
  +---------------------+
        |
        v
  +---------------------+
  | 失效相关缓存        |  清除租户 A 中受影响文档
  +---------------------+  对应的缓存条目
```

### 防止“吵闹邻居（Noisy Neighbor）”效应

在池化模型中，单个租户的超高负载可能会拖累所有租户的整体性能。

```python
class TenantRateLimiter:
    """按租户维度实施限流与资源配额。"""

    def __init__(self):
        self.tenant_limits = {
            "free":       {"qps": 5,   "daily_queries": 500},
            "pro":        {"qps": 50,  "daily_queries": 10_000},
            "enterprise": {"qps": 200, "daily_queries": 100_000},
        }

    async def check(self, tenant_id: str, tier: str) -> bool:
        limits = self.tenant_limits[tier]

        current_qps = await self.redis.get(f"qps:{tenant_id}")
        if current_qps and int(current_qps) >= limits["qps"]:
            raise RateLimitError(f"QPS limit ({limits['qps']}) exceeded")

        daily_count = await self.redis.get(f"daily:{tenant_id}")
        if daily_count and int(daily_count) >= limits["daily_queries"]:
            raise RateLimitError("Daily query limit exceeded")

        # 递增计数器
        pipe = self.redis.pipeline()
        pipe.incr(f"qps:{tenant_id}")
        pipe.expire(f"qps:{tenant_id}", 1)  # 1 秒时间窗口
        pipe.incr(f"daily:{tenant_id}")
        pipe.expire(f"daily:{tenant_id}", 86400)
        await pipe.execute()

        return True
```

---

## 真实世界架构案例

### 案例一：客户支持 RAG

```
+------------------------------------------------------------------+
|                        客户支持 RAG 系统                         |
+------------------------------------------------------------------+
|                                                                  |
|  客户查询                                                        |
|       |                                                          |
|       v                                                          |
|  +------------+    +---------+    +------------------+           |
|  | 查询       |--->| 语义    |--->| 意图             |           |
|  | 规范化器   |    | 缓存    |    | 分类器           |           |
|  +------------+    +---------+    +--------+---------+           |
|                   （命中则跳过）           |                     |
|                                   +--------+---------+           |
|                                   |                  |           |
|                                   v                  v           |
|                             +-----------+    +-------------+     |
|                             | 知识库    |    | 订单/账户   |     |
|                             | RAG       |    | 数据库      |     |
|                             |（文章、   |    |（SQL 查询） |     |
|                             |  FAQ）    |    +-------------+     |
|                             +-----------+           |            |
|                                   |                 |            |
|                                   +--------+--------+            |
|                                            |                     |
|                                            v                     |
|                                   +------------------+           |
|                                   | 回答生成         |           |
|                                   |（附带引用来源    |           |
|                                   |  + 置信度）      |           |
|                                   +--------+---------+           |
|                                            |                     |
|                                   +--------+---------+           |
|                                   |                  |           |
|                                   v                  v           |
|                             置信度 > 0.8       置信度 < 0.8      |
|                             自动回复           转交人工客服      |
|                                                                  |
+------------------------------------------------------------------+

规模：5 万篇文章，每月 200 万次客户交互
延迟 SLA：p95 < 3 秒
缓存命中率：约 45%
自动解决率：约 60%
```

### 案例二：企业级知识平台

```
+------------------------------------------------------------------+
|                    企业级多租户知识平台                          |
+------------------------------------------------------------------+
|                                                                  |
|  +------------------+                                            |
|  | 鉴权 + 租户      |                                            |
|  | 解析             |                                            |
|  +--------+---------+                                            |
|           |                                                      |
|           v                                                      |
|  +------------------+                                            |
|  | 查询路由器       |                                            |
|  +--+----+----+-----+                                            |
|     |    |    |                                                  |
|     v    v    v                                                  |
|  +----+ +----+ +--------+                                        |
|  |文档| |Wiki| |工单    |  按业务域划分索引                      |
|  |索引| |索引| |索引    |  （全部强制租户过滤）                  |
|  +----+ +----+ +--------+                                        |
|     |    |    |                                                  |
|     +----+----+                                                  |
|          |                                                       |
|          v                                                       |
|  +------------------+                                            |
|  | Cross-Encoder    |                                            |
|  | Reranker         |                                            |
|  +--------+---------+                                            |
|           |                                                      |
|           v                                                      |
|  +------------------+     +-------------------+                  |
|  | 分级 LLM         |<--->| 权限过滤器        |                  |
|  | 生成             |     |（文档级 ACL）     |                  |
|  +------------------+     +-------------------+                  |
|           |                                                      |
|           v                                                      |
|  +------------------+                                            |
|  | 响应 + 审计      |                                            |
|  | 日志             |                                            |
|  +------------------+                                            |
|                                                                  |
+------------------------------------------------------------------+

规模：200 个租户，总计 1,000 万份文档，每日 50 万次查询
隔离方式：桥接模型（5 个企业级孤岛 + 共享池）
数据摄取：通过 Kafka 异步摄取，每日约 5 万份文档
```

### 案例三：法律文档分析

```
  用户：“汇总所有供应商合同中的赔偿条款”
      |
      v
  +---------------------+
  | Agentic RAG 规划器  |
  +---------------------+
      |
      | 计划：1. 查找所有供应商合同
      |       2. 提取赔偿条款
      |       3. 综合生成对比分析
      |
      v
  +---------------------+    +-------------------+
  | 第 1 步：元数据     |--->| 过滤条件：doc_type |
  | 检索                |    | = "vendor_contract"|
  +---------------------+    +-------------------+
      |                            |
      | 找到 47 份合同             |
      v                            v
  +---------------------+    +-------------------+
  | 第 2 步：章节       |--->| 过滤条件：section  |
  | 检索                |    | = "indemnification"|
  +---------------------+    +-------------------+
      |                            |
      | 43 个相关章节              |
      v                            |
  +---------------------+          |
  | 第 3 步：长上下文   |<---------+
  | 综合生成            |
  |（将 43 个章节载入   |
  |  1M 上下文窗口）    |
  +---------------------+
      |
      v
  附带逐份合同引用的
  对比摘要报告
```

---

## 系统设计面试视角

### Q：请设计一个支持 500 个租户、每秒处理 10,000 次查询且 p99 延迟低于 2 秒的 RAG 系统。

**优秀回答：**

我会分四层来设计该系统。

**第一层：路由与缓存。** 查询路由器会对每个传入查询进行分类（直连 LLM、简单 RAG、复杂 RAG）。三级缓存（精确匹配、语义缓存、文档缓存）可拦截约 40%–50% 的流量。这意味着实际穿透到检索流水线的请求只有 5,000–6,000 QPS。

**第二层：检索。** 我会采用桥接隔离模型：排名前 20 的企业级租户使用独立索引（孤岛模式），其余 480 个租户共享池化索引并强制执行 `tenant_id` 过滤。检索阶段并行执行混合检索（向量检索 + BM25），并通过倒数排名融合（Reciprocal Rank Fusion）合并结果。向量数据库集群按租户层级进行分片，并配置只读副本以支撑读吞吐量。

**第三层：生成。** 采用分级模型策略，将简单查询路由至小模型，将复杂查询路由至大模型。这样既能压低平均成本，又能保障复杂查询的回答质量。同时通过按租户维度的限流来防止吵闹邻居效应。

**第四层：可观测性（Observability）。** 每次查询都会生成一条完整链路追踪（Trace），记录各阶段耗时拆解、检索评分以及调用成本。每晚的质检任务会抽样 500 条查询，评测其忠实度（Faithfulness）与相关性（Relevancy）。如果 p95 延迟超过 3 秒或忠实度跌破 0.85，系统就会触发告警。

**成本估算**：10K QPS 相当于每天 8.64 亿次查询，因此单次请求的成本计算会主导整体架构决策。在 50% 缓存命中率下，每天仍有 4.32 亿次生成请求。按每次请求 2.6K 输入 Token 和 300 输出 Token、依据 2026 年 10 月的官方挂牌价计算：若采用 70/30 的流量切分，将 70% 分配给 GPT-6 Luna（每次请求约 $0.0004），30% 分配给 $2 / $10 定价的中档模型如 Claude Sonnet 5.5 或 GPT-6 Sol（每次请求约 $0.008），则每日成本约为 12 万美元加上 106 万美元——在尚未对共享系统提示词启用 Prompt Caching 之前，总计约为**每天 120 万美元（$1.2M）**。这一数字直接决定了核心架构取舍：必须缓存静态提示词前缀（读取成本可降至 0.1x 甚至更低）、尽力提升缓存命中率、与模型厂商谈判承诺用量折扣价，并对小模型层采取自建托管——因为每天约 3 亿次小模型请求已经远远跨过了临界点，此时搭建专用 GPU 集群比按 Token 付费调用 API 划算得多。

### Q：当 RAG 系统检索到不相关的文档，但 LLM 仍然生成了一个听起来很有道理的回答时，你该如何处理？

**优秀回答：**

这是最危险的 RAG 失效模式，因为它会基于真实（但不相关）的文档产出听起来极其自信的幻觉。我会从三个环节入手解决：

首先，在检索阶段，引入相关性评估器（Relevance Grader）——即一个分类器（或轻量级 LLM 调用），对每个检索到的分块与查询之间的相关性进行打分。如果所有分块的得分都低于阈值，系统应当降级触发 Web 搜索（即纠错式 RAG / Corrective RAG 模式），或者直接回复“我掌握的信息不足以回答该问题”，而不是硬着头皮基于弱相关上下文强行生成。

其次，在生成阶段，使用受限提示词（Constrained Prompting），明确指示模型在证据不足时必须如实说明。同时在输出中包含置信度评分，并将低置信度回答路由至人工审核。

第三，在监控环节，持续追踪检索评分与用户反馈之间的相关性。如果用户对某些检索评分很高的查询给出了“点踩（thumbs-down）”反馈，根因通常出在 Reranker 或分块策略上。务必记录完整链路日志（查询、检索到的分块、生成的回答、用户反馈），以便针对具体失效案例进行排查调试。

### Q：你的 RAG 系统在过去一个月里查询量没有任何增长，但成本却翻了三倍。你该如何诊断并解决这个问题？

**优秀回答：**

我会按以下顺序展开排查：

第一，检查**缓存命中率**。如果命中率下降，意味着更多查询穿透到了完整流水线。常见原因包括：语义缓存阈值被改动、数据更新后缓存失效执行得过于激进，或者查询分布发生了漂移导致无法命中已有缓存。

第二，检查**模型路由分布**。如果查询分类器将更多请求路由到了昂贵的大模型，仅这一项就足以让成本翻三倍。需要排查是查询复杂度确实上升了，还是分类器的行为发生了漂移。

第三，排查 Agentic RAG 路径中是否存在**检索抖动（Retrieval Thrash）**。如果 Corrective RAG 循环的重试次数明显增加（可能是因为 Embedding 过期或检索质量退化），单次查询就会触发多次检索与生成调用。查看链路追踪日志即可观察到每次查询的平均迭代次数。

第四，检查**Embedding 流水线**。如果文档被不必要地重复生成 Embedding（例如重复摄取且缺少去重机制），Embedding 成本就会急剧飙升。

具体修复方案取决于根因，但常见的干预手段包括：调优语义缓存阈值、为单次查询设置成本上限以强制触发低成本降级路径、修复 Embedding 过期问题以减少纠错检索循环，以及为数据摄取流水线补齐去重机制。

---

## 参考资料

- Asai et al. "Self-RAG: Learning to Retrieve, Generate, and Critique" (2024)
- Yan et al. "Corrective Retrieval Augmented Generation (CRAG)" (2024)
- Shi et al. "RAGRouter: Learning to Route Queries to Multiple RAL Models" (2025)
- Redis. "RAG at Scale: How to Build Production AI Systems in 2026"
- Anthropic. "1M Token Context Window General Availability" (March 2026)
- RAGAS Framework. "Context Precision, Recall, Faithfulness, and Relevancy Metrics"
- AWS. "Multi-Tenant RAG with Amazon Bedrock Knowledge Bases" (2025)
- Microsoft. "Design a Secure Multitenant RAG Inferencing Solution" (2025)
- Microsoft. "What's new in Azure AI Search" (agentic retrieval, 2026-08-01-preview)
- Cloudflare. "AI Search is now generally available" and AI Search limits and pricing (October 2026)
- Pinecone. "Pinecone Nexus is generally available" (August 2026)
- Qdrant. "Qdrant 1.19" release notes (August 2026)
- pgvector. CHANGELOG, 0.8.7 (October 2026)

---

*上一篇：[RAG 评测模式](13-rag-evaluation-patterns.md) | 下一篇：[AI 数据工程](15-data-engineering-for-ai.md)*
