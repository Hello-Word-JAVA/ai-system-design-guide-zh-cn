# 案例研究：企业级 RAG 系统

本案例研究将完整梳理如何设计一个用于企业文档检索的生产级 RAG 系统，涵盖需求收集、架构决策与具体实现细节。

## 目录

- [问题陈述](#problem-statement)
- [需求分析](#requirements-analysis)
- [系统架构](#system-architecture)
- [核心组件深度剖析](#component-deep-dives)
- [扩展性考量](#scaling-considerations)
- [成本分析](#cost-analysis)
- [经验教训](#lessons-learned)
- [面试演练](#interview-walkthrough)

---

## 问题陈述 <a id="problem-statement"></a>

### 业务场景

一家金融服务公司希望为其内部文档构建一套 AI 驱动的检索系统：
- 50 万份文档（制度政策、操作规程、研究报告）
- 跨多个部门共 5,000 名员工
- 文档每日更新
- 严格的合规与审计要求
- 回答问题时必须附带引用来源

### 当前痛点

- 员工每天花费 2 小时以上查找信息
- 关键词检索返回过多不相关结果
- 知识分散在各个部门的信息孤岛中
- 新员工需要数月才能熟练上手工作

---

## 需求分析 <a id="requirements-analysis"></a>

### 功能性需求

| 需求 | 优先级 | 说明 |
|------|--------|------|
| 自然语言问答 | P0 | 核心功能 |
| 来源引用 | P0 | 合规要求 |
| 多文档推理 | P1 | 关联跨文档信息 |
| 追问与多轮对话 | P1 | 对话上下文支持 |
| 文档摘要 | P2 | 长文档快速概览 |

### 非功能性需求

| 需求 | 目标指标 | 依据 |
|------|----------|------|
| 延迟（P95） | < 5 秒 | 用户体验 |
| 准确率 | > 90% | 信任度与采纳率 |
| 可用性 | 99.9% | 核心业务关键系统 |
| 并发用户数 | 500 | 峰值负载 |
| 文档新鲜度 | < 1 小时 | 制度政策及时更新 |

### 安全性需求

- 基于角色的访问控制（Role-Based Access Control，RBAC）
- 全量查询的审计日志记录
- 数据不出企业云边界：模型调用通过零数据保留（Zero Data Retention）策略下的私有端点（Bedrock、Google Cloud 或 Foundry）完成，并在合规要求下限定仅在美国境内处理（约增加 10% 溢价；参见[成本分析](#cost-analysis)）
- 个人身份信息（PII）检测与脱敏处理

---

## 系统架构 <a id="system-architecture"></a>

### 高层架构

```
┌─────────────────────────────────────────────────────────────────────────┐
│                              用户界面                                   │
│  （Web 应用、Slack 机器人、API）                                        │
└─────────────────────────────┬───────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                              API 网关                                   │
│  • 身份认证        • 限流             • 请求路由                        │
└─────────────────────────────┬───────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                              查询服务                                   │
│  • 查询理解          • 权限校验           • 流程编排                    │
└─────────────────────────────┬───────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
        ▼                     ▼                     ▼
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│   检索服务    │   │   重排服务    │   │   生成服务    │
│               │   │               │   │               │
│ • 混合检索    │   │ • 交叉编码器  │   │ • LLM         │
│ • 权限过滤    │   │ • 相关性打分  │   │ • Prompt 构建 │
└───────┬───────┘   └───────────────┘   └───────────────┘
        │
        ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                               数据层                                    │
│                                                                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐   │
│  │ 向量数据库  │  │  检索索引   │  │  文档存储   │  │   元数据    │   │
│  │  (Qdrant)   │  │  (Elastic)  │  │    (S3)     │  │ (Postgres)  │   │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│                            数据摄取流水线                               │
│  文档上传 → 解析 → 分块 → Embed → 索引 → 存储元数据                     │
└─────────────────────────────────────────────────────────────────────────┘
```

以流程图形式呈现（分层系统在查询流水线中扇出处理，并在数据层汇聚）：

```mermaid
flowchart TD
    UI["用户界面<br/>Web / Slack / API"]
    GW["API 网关<br/>身份认证 + 限流"]
    QS["查询服务<br/>权限校验 + 流程编排"]

    UI --> GW --> QS

    subgraph PIPELINE["查询流水线"]
        RS["检索服务<br/>混合检索"]
        RR["重排器 (Reranker)<br/>交叉编码器"]
        GS["生成服务<br/>Claude Sonnet 5.5"]
        RS --> RR --> GS
    end

    QS --> PIPELINE

    subgraph DATA["数据层"]
        VDB[("Vector DB")]
        ES[("检索索引")]
        DOC[("文档存储")]
        META[("元数据")]
    end

    RS -.语义检索.-> VDB
    RS -.关键词检索.-> ES
    GS -.全文读取.-> DOC
    QS -.ACL 权限.-> META

    GS --> UI
```

### 技术选型（2026 年 11 月）

| 组件 | 选型 | 理由 |
|------|------|------|
| **主力 LLM** | Claude Sonnet 5.5（$2 / $10 每百万 Token） | 1M Token 内采用统一费率，多文档上下文无长文本附加费；支持零数据保留；可通过 Bedrock、Google Cloud 和 Foundry 私有端点访问；退役时间不早于 2027 年 9 月 28 日 |
| **高难度跨文档分析** | Claude Opus 5.5（$4 / $20）或 GPT-6.1 Sol（$2 / $10） | 作为升级通道，处理少数需要跨越大量文档进行多步推理的复杂查询。使用 GPT-6.1 Sol 时需将 Prompt 控制在 272K 输入 Token 以内，超出后 OpenAI 会按 $4 / $15 对整次请求计费 |
| **摘要与批量处理层** | Gemini 3.8 Flash（优惠期 $0.75 / $3.75；2027 年 1 月 1 日起 $1.50 / $7.50） | 性价比极高的 1M Token 上下文，适合文档摘要和摄取期（Ingestion-Time）增强。做预算时需按 2027 年价格计算 |
| **Embedding** | text-embedding-3-large（$0.13 每百万 Token） | 经过验证且稳定。如果预期未来会切换模型，Cohere Embed 5（Pro 与 Fast）和 Voyage 4 系列在同一家族内不同尺寸模型共享同一个向量空间，因此可用大模型建索引、用低成本模型做查询而无需重建索引 |
| **向量数据库（Vector DB）** | Qdrant 1.19 及以上（自托管） | 性能优异、支持 Payload 过滤并满足本地合规要求。新增的 `memory` 配置项（pinned、cached、cold）取代了原有的 `on_disk` 和 `always_ram` 用于分层存储 |
| **Reranker** | Qwen3-Reranker-8B（自托管，Apache 2.0）或 API 重排器：Cohere Rerank 5（Pro $0.05，Fast $0.02 每百万 Token）或 Voyage rerank-3 | 两者均支持单篇文档 32K Token，消除了以往 512 Token 对长分块的截断问题；替换为更新的模型前务必核对长度上限 |

> [!NOTE]
> **范式转移：更大的检索单元，需审慎计价。** 随着主流前沿模型具备 1M Token 上下文窗口，团队在面对多文档问题时倾向于直接检索完整文档章节（10K 到 50K Token），而不是费力寻找完美的 512 Token 分块。账单也随之水涨船高：按每月 150 万次查询计算，每次查询每增加 10K 输入 Token，Sonnet 5.5 的月成本就会增加约 $30,000。应按查询类型进行路由：简单事实查找使用小分块，仅在综合分析类问题时才拉取大段章节。计价规则因模型而异，而非仅仅因厂商而异：Sonnet 5.5 和 Opus 5.5 在 1M 以内保持统一费率；Claude Haiku 5.5 一旦 Prompt 超过 100K Token，整次请求按 5 倍费率计费；而 OpenAI 在输入超过 272K Token 后会对整次请求重新按高价档计费。

---

## 核心组件深度剖析 <a id="component-deep-dives"></a>

### 文档摄取流水线

```python
class IngestionPipeline:
    def __init__(self):
        self.parser = DocumentParser()
        self.chunker = SemanticChunker(
            chunk_size=512,
            chunk_overlap=50
        )
        self.embedder = OpenAIEmbedder(model="text-embedding-3-large")
        self.vector_db = QdrantClient()
        self.metadata_db = PostgresClient()
    
    async def ingest(self, document: Document, user_context: UserContext):
        # 1. 解析文档
        parsed = self.parser.parse(document)
        
        # 2. 提取元数据
        metadata = self.extract_metadata(parsed, document)
        
        # 3. 文本分块
        chunks = self.chunker.chunk(parsed.text)
        
        # 4. 批量生成 Embedding
        embeddings = await self.embedder.embed_batch([c.text for c in chunks])
        
        # 5. 连同元数据一起写入向量数据库
        points = [
            {
                "id": f"{document.id}_{i}",
                "vector": embedding,
                "payload": {
                    "document_id": document.id,
                    "chunk_index": i,
                    "text": chunk.text,
                    "department": metadata.department,
                    "access_level": metadata.access_level,
                    "created_at": metadata.created_at.isoformat()
                }
            }
            for i, (chunk, embedding) in enumerate(zip(chunks, embeddings))
        ]
        
        await self.vector_db.upsert(collection_name="documents", points=points)
        
        # 6. 存储完整文档
        await self.doc_store.put(document.id, parsed.text)
        
        # 7. 存储元数据
        await self.metadata_db.insert_document(document.id, metadata)
        
        # 8. 在 Elasticsearch 中建立索引以支持关键词检索
        await self.es_client.index(
            index="documents",
            id=document.id,
            body={"text": parsed.text, **metadata.to_dict()}
        )
```

上述代码读起来像是线性顺序执行，但在实际架构中四项写入操作是并行完成的。时序图清晰地展示了这种扇出（Fanout）过程，这对于理解部分失败（Partial-Failure）模式至关重要：

```mermaid
sequenceDiagram
    participant U as 上传事件
    participant P as 解析器
    participant C as 分块器
    participant E as 向量化器
    participant V as Vector DB
    participant S as 检索索引
    participant D as 文档存储
    participant M as 元数据数据库

    U->>P: 文档
    P->>C: 解析后的文本 + 元数据
    C->>E: 文档分块
    par 并行写入
        E->>V: 分块向量 + Payload
        P->>S: 全文 + 元数据
        P->>D: 完整文档对象
        P->>M: 文档元数据 + ACL
    end
    Note over V,M: 仅当四项写入全部提交后<br/>文档才可被查询
```

### 查询处理

```python
class QueryService:
    def __init__(self):
        self.retriever = HybridRetriever()
        self.reranker = CrossEncoderReranker()  # 自托管 Qwen3-Reranker 或 API 重排器
        self.generator = LLMGenerator()
        self.guardrails = GuardrailPipeline()
    
    async def process_query(
        self,
        query: str,
        user_context: UserContext,
        conversation_history: list[Message] = None
    ) -> QueryResponse:
        
        # 1. 输入安全护栏（Guardrails）检查
        guardrail_result = self.guardrails.check_input(query)
        if not guardrail_result.passed:
            return QueryResponse(
                answer="I cannot help with that request.",
                blocked=True,
                reason=guardrail_result.reason
            )
        
        # 2. 查询理解（可选：改写查询）
        processed_query = await self.understand_query(query, conversation_history)
        
        # 3. 带权限过滤的候选文档检索
        candidates = await self.retriever.search(
            query=processed_query,
            filters=self.build_permission_filter(user_context),
            top_k=50
        )
        
        # 4. 重排序
        reranked = await self.reranker.rerank(
            query=processed_query,
            documents=candidates,
            top_k=10
        )
        
        # 5. 构建上下文
        context = self.build_context(reranked)
        
        # 6. 生成回答
        answer = await self.generator.generate(
            query=query,
            context=context,
            conversation_history=conversation_history
        )
        
        # 7. 输出安全护栏检查
        guardrail_result = self.guardrails.check_output(answer, context)
        if not guardrail_result.passed:
            answer = self.fallback_response()
        
        # 8. 构建带引用来源的响应
        return QueryResponse(
            answer=answer,
            sources=[self.format_source(doc) for doc in reranked[:5]],
            confidence=self.calculate_confidence(reranked)
        )
    
    def build_permission_filter(self, user_context: UserContext) -> dict:
        return {
            "should": [
                {"key": "access_level", "match": {"value": "public"}},
                {"key": "department", "match": {"value": user_context.department}},
                {"key": "access_list", "match": {"any": [user_context.user_id]}}
            ]
        }
```

### 混合检索（Hybrid Retrieval）

```python
class HybridRetriever:
    def __init__(self, vector_weight: float = 0.7, keyword_weight: float = 0.3):
        self.vector_db = QdrantClient()
        self.es_client = ElasticsearchClient()
        self.embedder = OpenAIEmbedder()
        self.vector_weight = vector_weight
        self.keyword_weight = keyword_weight
    
    async def search(
        self,
        query: str,
        filters: dict,
        top_k: int = 50
    ) -> list[Document]:
        
        # 并行检索
        vector_results, keyword_results = await asyncio.gather(
            self.vector_search(query, filters, top_k * 2),
            self.keyword_search(query, filters, top_k * 2)
        )
        
        # 倒数排名融合（Reciprocal Rank Fusion，RRF）
        fused = self.rrf_fusion(
            [vector_results, keyword_results],
            weights=[self.vector_weight, self.keyword_weight],
            k=60
        )
        
        return fused[:top_k]
    
    async def vector_search(self, query: str, filters: dict, top_k: int):
        query_embedding = await self.embedder.embed(query)
        
        # 查询接口：Qdrant 1.19 已从 REST Schema 中移除了旧版 /search 端点
        response = await self.vector_db.query_points(
            collection_name="documents",
            query=query_embedding,
            query_filter=filters,
            limit=top_k
        )
        results = response.points
        
        return [
            Document(
                id=r.payload["document_id"],
                chunk_id=r.id,
                text=r.payload["text"],
                score=r.score,
                metadata=r.payload
            )
            for r in results
        ]
    
    def rrf_fusion(self, result_lists: list, weights: list, k: int = 60) -> list:
        scores = defaultdict(float)
        docs = {}
        
        for results, weight in zip(result_lists, weights):
            for rank, doc in enumerate(results):
                rrf_score = weight / (k + rank + 1)
                scores[doc.chunk_id] += rrf_score
                docs[doc.chunk_id] = doc
        
        sorted_ids = sorted(scores.keys(), key=lambda x: scores[x], reverse=True)
        return [docs[id] for id in sorted_ids]
```

混合检索流程一览：两路并行检索后，由 RRF 按权重融合排名，再通过交叉编码器（Cross-Encoder）对靠前的候选结果进行重排，最后格式化为上下文送入生成模型：

```mermaid
flowchart LR
    Q["用户查询"] --> EMB["查询向量化"]
    Q --> KW["提取关键词"]

    EMB --> VS["向量检索<br/>top 100"]
    KW --> KS["关键词检索<br/>BM25 top 100"]

    VS --> RRF["倒数排名融合 (RRF)<br/>0.7 语义 / 0.3 关键词"]
    KS --> RRF

    RRF --> RR["交叉编码器重排<br/>top 50 精排至 top 10"]
    RR --> CTX["上下文格式化<br/>附带引用标识"]
    CTX --> LLM["回答生成<br/>Claude Sonnet 5.5, 1M 上下文"]
```

### 基于长上下文的生成

```python
import anthropic

class LongContextGenerator:
    """
    基于 Claude Sonnet 5.5 处理完整文档章节。文档放置在 system prompt 中、
    位于对话历史之前，因此针对同一批文档的追问可以命中提示词缓存（Prompt Cache）
    （Sonnet 5.5 的缓存读取价格为 $0.10 / 百万 Token，仅为输入价格的 0.05 倍）。
    """
    def __init__(self):
        # 改用 AsyncAnthropicBedrockMantle、AsyncAnthropicVertex 或 AsyncAnthropicFoundry
        # 可将流量保留在私有云端点内
        self.client = anthropic.AsyncAnthropic()

    async def generate(
        self,
        query: str,
        context_docs: list[Document],
        conversation_history: list[dict] | None = None
    ) -> str:
        instructions = (
            "You are an enterprise knowledge assistant. "
            "Answer only from the provided documents. "
            "Cite every claim using [[DocName:PageNumber]] format."
        )
        doc_blocks = [
            {"type": "text", "text": f"<document name='{d.name}'>\n{d.text}\n</document>"}
            for d in context_docs
        ]
        doc_blocks[-1]["cache_control"] = {"type": "ephemeral"}  # 缓存截至最后一篇文档的整个前缀

        # 不传 temperature：API 版本 2026-10-21（Python SDK 2.x 的默认版本）
        # 会拒绝任何采样参数，即使传入的是默认值
        response = await self.client.messages.create(
            model="claude-sonnet-5-5",
            max_tokens=4096,
            system=[{"type": "text", "text": instructions}, *doc_blocks],
            output_config={"effort": "medium"},
            messages=[
                # 历史记录仅保存此前的问答，绝不包含文档内容，
                # 以确保缓存的 system + documents 前缀保持逐字节一致
                *(conversation_history or []),
                {"role": "user", "content": f"Question: {query}"},
            ],
        )
        # 自适应思考（Adaptive Thinking）默认开启，因此只保留纯文本块
        return "".join(b.text for b in response.content if b.type == "text")
```

> [!TIP]
> **生产稳定性选型与最新发布版本的权衡**
> Sonnet 5.5 于 2026 年 9 月 28 日发布。已在 Sonnet 5 或 Sonnet 4.6 上调优过 Prompt 和 Guardrails 的团队，在切换前应先运行评测集（Eval Set），因为此次升级并非无缝兼容：
> - **请求格式**：强制指定 `tool_choice`（`any` 或 `tool`）会返回 400；设置 `thinking: {type: "disabled"}` 会返回 400（最低档位为 `between_tools`）；传入非默认 `temperature` 会返回 400（Sonnet 5 上已如此）；而在新主版本 SDK 默认发送的 `2026-10-21` API 版本下，任何 `temperature`、`top_p` 或 `top_k` 参数（哪怕是默认值）在所有模型上都会返回 400。
> - **模型行为**：推理投入等级（effort levels）已重新校准，因此应重新运行 effort 扫描测试，而非直接沿用旧配置。
> - **下线期限**：仍锁定在 Sonnet 4.5 上的服务无论如何都必须迁移；该模型将于 2026 年 11 月 30 日在 Claude API 与 Foundry 上正式退役。
> - **SDK 变更**：Anthropic Python SDK 1.0（2026 年 8 月 20 日）迁移至 `httpx2`，导致基于 httpx 的链路追踪（Tracing）和测试 Mock 可能静默漏掉调用；随后的 Python SDK 2.0.0 将默认 API 版本切换为 `2026-10-21` 并将开源协议变更为 Apache 2.0。升级后请务必校验 Span 数量及请求体结构。

---

## 扩展性考量 <a id="scaling-considerations"></a>

### 应对 50 万份文档

```python
# Qdrant 分片策略
qdrant_config = {
    "collection": "documents",
    "vectors": {
        "size": 3072,  # text-embedding-3-large
        "distance": "Cosine"
    },
    "optimizers": {
        "indexing_threshold": 20000  # 超过 20K 个向量点后构建索引
    },
    "replication_factor": 2,  # 高可用副本数
    "shard_number": 4  # 跨节点分布分片
}
```

### 应对 500 并发用户

```
负载均衡器
     │
     ├──► Query Service（副本 1）
     ├──► Query Service（副本 2）
     ├──► Query Service（副本 3）
     └──► Query Service（副本 4）
            │
            ├──► Vector DB（3 节点集群）
            ├──► LLM API（带重试 / 降级回退）
            └──► Elasticsearch（3 节点集群）
```

### 缓存策略

```python
class QueryCache:
    def __init__(self):
        self.exact_cache = Redis(ttl=3600)  # 1 小时
        self.semantic_cache = SemanticCache(threshold=0.95, ttl=1800)
    
    async def get_or_compute(self, query: str, user_context: UserContext) -> QueryResponse:
        # 检查精确缓存
        cache_key = self.make_key(query, user_context.permissions)
        cached = await self.exact_cache.get(cache_key)
        if cached:
            return cached
        
        # 检查语义缓存（Semantic Cache）
        similar = await self.semantic_cache.find_similar(query, user_context.permissions)
        if similar:
            return similar
        
        # 执行计算
        response = await self.query_service.process_query(query, user_context)
        
        # 写入缓存
        await self.exact_cache.set(cache_key, response)
        await self.semantic_cache.add(query, user_context.permissions, response)
        
        return response
```

---

## 成本分析 <a id="cost-analysis"></a>

### 月度成本估算（500 名用户、每人每天 100 次查询、2026 年 11 月官方目录价）

| 组件 | 计算方式 | 月度成本 |
|------|----------|----------|
| LLM（Claude Sonnet 5.5，仅限美国境内处理，费率 1.1 倍） | 150 万次查询 ×（2K 输入 Token × $2.20/1M + 500 输出 Token × $11/1M） | ~$14,850 |
| Embeddings | 约 7,500 万查询 Token 加上每日重算约 2% 语料（约 5,000 万 Token/天，约 15 亿/月），按 $0.13/1M 计费 | ~$200 |
| Reranking（Voyage rerank-3） | 150 万次查询 × 50 个候选 × 约 400 Token × $0.05/1M | ~$1,500 |
| Vector DB（Qdrant） | 3 节点集群 | ~$1,500 |
| Elasticsearch | 3 节点集群 | ~$2,000 |
| 计算资源（Query Service） | 4 个实例 | ~$1,000 |
| **总计** | | **~$21,000/月** |

模型费用按 Claude API 目录价计算；Bedrock 和 Google Cloud 对 Claude 有各自的价目表，因此请务必以实际部署平台的区域费率为准。Embedding 和 Reranking 环节同样会将文档文本发送给第三方厂商，因此也受云边界合规要求约束：需通过云内私有端点访问或采用自托管方案。上述估算基于两项假设。第一，2K Token 上下文：若 20% 的查询需要拉取 20K Token 的章节进行综合分析，则每月需额外增加约 $12,000（30 万次查询 × 额外 18K Token × $2.20/1M）。第二，500 输出 Token：Sonnet 5.5 默认开启自适应思考，而思考过程按输出 Token 计费，因此在采信 LLM 预算行之前，务必先实测每次查询的实际输出消耗。

### 成本优化空间

1. **响应缓存**：30% 的缓存命中率 → LLM 成本节省约 ~$4,500
2. **提示词缓存（Prompt Caching）**：缓存静态系统 Prompt 与指令；自 2026 年 10 月 7 日起，Sonnet 5.5 的缓存读取按输入价格的 0.05 倍计费
3. **模型路由**：将简单事实查询路由到更低价层级的模型（Claude Haiku 5.5，定价 $0.10 / $0.50，或 Gemini 3.8 Flash）→ LLM 成本最高可节省 40%。务必将 Haiku 5.5 限制在短上下文查找场景：一旦 Prompt 超过 100K Token，整次请求将按 $0.50 / $2.50 计费，且它不支持 `temperature` 与助手消息预填（assistant prefill），切流前需先跑通评测集
4. **仅在必需场景启用数据驻留**：仅对有合规要求的部门锁定美国境内处理，其余部门使用全球端点 → 最多可挽回 ~$1,350（即 10% 的溢价）
5. **批量重算 Embedding**：通过 OpenAI 的 Batch API 在夜间执行重算 → 该项费用降低 50%
6. **自托管 Reranker**：用 Qwen3-Reranker 替换 API 重排器 → 可省去 ~$1,500 的 API 开支，但按 11 月 1 日 Silicon Data 指数（每 GPU 小时 $2.93），一台专用 H100 的月租金约为 $2,100，因此只有当企业已有空闲 GPU 算力时才算省钱。此外，若合规条款禁止将候选文档片段发送至外部重排 API，自托管也是默认必选方案

---

## 经验教训

### 成功经验

1. **混合检索（Hybrid Search）**：结合语义检索与关键词检索，显著提升了召回率（Recall）
2. **重排（Reranking）**：Top-5 精确率（Precision）提升了 15%
3. **清晰的引用溯源**：有效建立了用户信任
4. **检索阶段权限过滤**：无需再进行事后过滤（Post-hoc Filtering）

### 遇到的挑战

1. **表格提取**：包含复杂表格的 PDF 需要定制化的解析方案
2. **专业缩略词**：特定领域的缩略词需要进行扩展解析
3. **数据新鲜度**：1 小时级别的数据新鲜度要求引入了流式摄取（Streaming Ingestion）
4. **长文档处理**：超过 100 页的长文档需要采用层级分块（Hierarchical Chunking）

### 如果重来会做哪些改进

1. 更早着手构建更高质量的文档解析能力
2. 在大规模扩展之前先搭建好评测流水线（Evaluation Pipeline）
3. 从第一天起就落地查询日志记录
4. 更早建立起与用户的反馈闭环

---

## 面试演练

### 如何在面试中呈现该方案

**开场（2 分钟）：**
“我将设计一个用于内部文档搜索的企业级 RAG 系统。让我先澄清几个需求……”

**需求澄清（3 分钟）：**
- 询问规模、延迟与准确率目标
- 明确安全性要求
- 了解文档类型与更新频率

**高层架构设计（5 分钟）：**
- 绘制系统架构图
- 阐述核心组件
- 论证技术选型的合理性

**深入剖析（10 分钟）：**
- 检索策略（混合检索及其原因）
- 安全性（查询阶段的权限过滤）
- 生成阶段（提示词工程 / Prompt Engineering、引用溯源）
- 扩展性（分片、缓存、副本）

**架构权衡（5 分钟）：**
- 成本 vs 延迟（模型选型）
- 上下文大小 vs 成本（传入完整章节有助于综合归纳，但会成倍增加输入开销）
- 准确率 vs 延迟（重排会增加额外耗时）
- 新鲜度 vs 成本（流式处理 vs 批处理）

**监控（2 分钟）：**
- 关键指标（延迟、准确率、用户反馈）
- 如何及时发现异常问题
- 持续改进闭环

---

*下一篇：[案例研究：对话式 AI Agent](02-conversational-agent.md)*
