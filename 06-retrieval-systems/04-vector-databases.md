# 向量数据库

向量数据库（Vector Database）是专为存储、索引和检索高维 Embedding 而构建的专用系统。当前市场已分化为**全托管 Serverless（Managed Serverless）**与**专用高性能（Specialized High-Performance）**两大阵营。我们不再问“它是否支持向量检索？”（Postgres、Redis 和 Mongo 都已支持），而是问：**“它能否扩展到 1 亿以上向量，同时保持 P99 延迟低于 100ms 并支持完整的元数据过滤？”**

## 目录

- [什么是向量数据库](#what-is-a-vector-database)
- [向量检索基础](#vector-search-fundamentals)
- [索引算法](#indexing-algorithms)
- [竞争格局](#competitive-landscape)
- [数据库详细对比](#detailed-database-comparison)
- [元数据过滤](#metadata-filtering)
- [查询模式](#query-patterns)
- [生产运维](#production-operations)
- [托管 vs 自建（TCO 分析）](#managed-vs-self-hosted-tco-analysis)
- [选型框架](#selection-framework)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## 什么是向量数据库 <a id="what-is-a-vector-database"></a>

向量数据库用于存储 Embedding（稠密向量），并支持在其上执行高速相似度检索。

```
传统数据库:          SELECT * FROM docs WHERE category = 'tech'
向量数据库:          SELECT * FROM docs ORDER BY similarity(embedding, query_embedding) LIMIT 10
```

### 核心能力

| 能力 | 用途 |
|------------|---------|
| 向量存储 | 持久化高维 Embedding |
| 相似度检索 | 快速查找最近邻 |
| 元数据过滤 | 将向量检索与属性过滤条件相结合 |
| CRUD 操作 | 随着数据变化更新 Embedding |
| 扩展能力 | 处理数百万至数十亿级向量规模 |

### 为什么不用通用数据库？

传统数据库虽然能够存储向量，但缺乏经过优化的检索能力：

| 方案 | 检索复杂度 | 大规模下的实用性 |
|----------|-------------------|-------------------|
| 暴力检索（例如未建 HNSW 或 IVFFlat 索引的 pgvector） | O(n * d) | 约 100 万向量以内尚可 |
| ANN 索引（专用向量数据库） | O(log n) 或 O(1) | 可扩展至数十亿级 |

---

## 向量检索基础 <a id="vector-search-fundamentals"></a>

### 精确检索 vs 近似检索

**精确检索（暴力检索）：**
- 将查询向量与库中每一个存储向量逐一比较
- 单次查询复杂度为 O(n * d)
- 准确率 100%

**近似最近邻（Approximate Nearest Neighbor, ANN）：**
- 利用索引结构对检索空间进行剪枝
- 亚线性时间复杂度
- 召回率略低（通常为 95-99%）

### 距离度量

| 度量方式 | 公式 | 取值范围 | 最适用场景 |
|--------|---------|-------|----------|
| 余弦（Cosine） | 1 - (a . b) / (norm(a) * norm(b)) | [0, 2] | 文本 Embedding |
| 欧氏距离（L2） | sqrt(sum((a - b)^2)) | [0, inf) | 图像 Embedding |
| 点积（Dot product） | a . b | (-inf, inf) | 已归一化的向量 |

**对于文本 Embedding：** 使用余弦相似度（如果向量已预先归一化，则可使用点积）。

### 召回率与延迟的权衡

```
                    ^ 召回率 (Recall)
                    |
               100% | ------------------ 暴力检索
                    |         *          调优良好的 ANN
                    |      *
                    |   *
                95% |*                   高速 ANN
                    |
                    +-----+-------+------> 延迟 (Latency)
                       1ms      10ms
```

ANN 索引通过牺牲少量精度来换取检索速度，应根据业务需求进行调优。

---

## 索引算法 <a id="indexing-algorithms"></a>

### HNSW（分层可导航小世界图，Hierarchical Navigable Small World）

目前生产环境中最流行的**内存型**向量检索算法。

**工作原理：**
1. 构建一张图，其中节点即为向量
2. 将节点连接到邻近的邻居节点
3. 构建多层抽象结构（分层图）
4. 检索时：从顶层开始逐层向下导航，执行贪心最近邻搜索

```
Layer 2:   *--------*--------*
           |        |        |
Layer 1:   *--*--*--*--*--*--*
           |  |  |  |  |  |  |
Layer 0:   ********************  (全部向量)
```

**优点：**
- 极佳的召回率/延迟权衡
- 无需训练阶段
- 原生支持增量更新

**缺点：**
- 内存开销大：全精度向量和图连接关系都常驻 RAM
- 在高维场景下，图结构本身占用的比例较小。OpenSearch 的容量估算公式为每向量 `1.1 x (4 x dims + 8 x M)` 字节——在 1,536 维、M 取 16 到 64 时，仅比原始 float32 向量高出约 12-19%；而低维向量承受的图开销比例则高得多
- 1,000 万个 1,536 维向量在计算副本前，每份拷贝就需要约 70-75 GB RAM（其中 61 GB 为 float32 向量本身）

**核心参数：**
- `M`：每个节点的最大连接数（16-64）
- `ef_construction`：构建索引时的探索深度（100-500）
- `ef_search`：查询时的探索深度（50-200）

### DiskANN（基于 SSD）

专为无法全部装入 RAM 的**十亿级**索引打造。原论文仅用一台配备 64 GB RAM 和 SSD 的工作站就服务了 10 亿个 SIFT 数据点，实现了每秒超过 5,000 次查询、平均延迟低于 3 ms 且 1-recall@1 超过 95% 的性能。

**工作原理：**
- 将全精度向量和图结构保存在 SSD（NVMe）上，仅在 RAM 中保留压缩后的（PQ）编码用于引导检索方向
- 采用 Vamana 算法实现高效的基于磁盘的图遍历

**优点：**
- 在十亿级数据集上成本比 HNSW 低 10 倍，延迟损失不到 5ms
- 相比 HNSW 减少 90-95% 的 RAM 需求

**缺点：**
- 延迟略高于纯内存 HNSW
- 尾延迟（Tail Latency）取决于 NVMe IOPS，因此配置 SSD 时需同时考量查询并发度而不仅仅是存储容量

**示例：** 一个包含 1 亿个 1,536 维向量的索引，若采用 HNSW，每份副本大约需要 700 GB RAM（614 GB float32 向量加上图结构及额外开销）。使用 DiskANN 后，RAM 需求可降低 90-95%，同时仍能保持 10ms 以内的查询延迟。

### IVF（倒排文件索引，Inverted File Index）

将向量划分到不同簇（Cluster）中，检索时仅搜索相关簇。

**工作原理：**
1. 使用 k-means 生成聚类中心（Centroids）
2. 将每个向量分配到最近的聚类中心
3. 查询时：先找到最近的若干聚类中心，再检索这些簇内的向量

**优点：**
- 内存占用低于 HNSW
- 可结合量化技术使用（IVF-PQ）

**缺点：**
- 需要预先训练
- 数据更新需要重新聚类或采用混合方案

**核心参数：**
- `nlist`：聚类簇数量（经验法则为 sqrt(n)）
- `nprobe`：查询时需要探测的簇数量

### 乘积量化（Product Quantization, PQ）

对向量进行压缩以减少内存占用并加速距离比较。

**工作原理：**
1. 将高维向量切分为多个子向量
2. 将每个子向量量化映射到一个码本（Codebook）
3. 存储量化编码而非完整向量

**内存缩减：** 通常为 4-32 倍

**权衡：** 由于存在量化损失，准确率会有所下降

### 低比特与基于旋转的量化 <a id="low-bit-and-rotation-based-quantization"></a>

2026 年 5 月至 10 月间，多家引擎上线或扩展了 1 到 8 比特向量存储，多数作为可选启用（Opt-in）或预览特性而非默认配置。最新的技巧是**先旋转、再量化（rotate first, then quantize）**。Embedding 各维度的方差分布极不均匀，因此逐维标量量化会在波动小的维度上浪费比特，同时截断波动大的维度。通过乘以随机旋转矩阵或 Hadamard 旋转矩阵，可以将能量均匀分散到各个维度上，之后再应用均匀的 4-bit 或 1-bit 网格量化时，信息损失会大幅降低。

| 引擎 | 特性 | 状态 | 存储占用 |
|---|---|---|---|
| Qdrant | 带有 Hadamard 旋转的 TurboQuant（1.18，2026 年 5 月）；Turbo4 存储类型仅保留 4-bit 形态（1.19，2026 年 8 月）；`turbo8` 和 `turbo16` 向量数据类型（1.20，2026 年 10 月） | 可选启用（Opt-in） | 从 1.18 的每坐标 36 比特（float32 原始值加 4-bit 副本）降至 Turbo4 的 4 比特，压缩达九倍 |
| Weaviate | 4-bit 旋转量化（1.39，2026 年 8 月），补充其已有的 8-bit 和 1-bit RQ；1.40（2026 年 10 月）新增“RQ4 中心化量化（RQ4 centered quantization）” | 1.39 中为预览版，仅支持 HNSW；1.40 发布说明未标注状态标签，依赖前需先确认 | 1,536 维向量从 6,144 字节降至 784 字节（7.84 倍） |
| Elasticsearch | DiskBBQ（`bbq_disk`，自 9.2 起 GA）获得对称 1-bit OSQ 评分器与段合并时校准能力（9.5，2026 年 8 月） | GA；在包含该许可的版本（Enterprise）中，自 9.4 起成为浮点向量的默认索引类型 | 每维约 1 比特外加修正项 |
| turbopuffer | 原生 `i8` 向量类型（2026 年 6 月），无旋转 | 已发布上线 | 对于量化感知模型，存储与查询成本较 f32 降低 75%（厂商数据） |

Qdrant 自己公布的数据展示了其中的权衡：在某一数据集上，4-bit TurboQuant 的召回率为 0.9193，8-bit 标量量化为 0.9285，未压缩为 0.9419，而 4-bit TurboQuant 的压缩率达到标量量化的两倍（厂商报告数据）。核心架构决策在于是否**保留原始浮点向量用于重评分（Rescoring）**。将原始向量留在磁盘或对象存储中，并对排名前几百的候选结果进行重评分，可以找回绝大部分损失的召回率；直接丢弃原始向量（Turbo4）是最省钱的选择，但也会限制你的召回率上限。

RAM 的计算方式也随之改变：1 亿个 1,536 维向量在 float32 下约占 614 GB，而在 4-bit 下仅约 77 GB。到了十亿级向量规模，这就是一群大内存节点与几台普通机器配 SSD 之间的成本差异。

### Flat 索引（暴力精确检索）

不做任何近似，执行精确搜索。

**适用场景：**
- 向量数量少于 10 万条
- 对准确率要求极其严苛
- 延迟预算较为宽裕

### 算法对比

| 算法 | 内存占用 | 构建时间 | 查询速度 | 召回率 | 更新支持 |
|-----------|--------|------------|-------------|--------|---------|
| HNSW | 高 | 中 | 极快 | 95-99% | 良好 |
| DiskANN | 低（SSD） | 中 | 快 | 95-99% | 一般 |
| IVF | 中 | 快 | 快 | 90-98% | 一般 |
| IVF-PQ | 低 | 快 | 快 | 85-95% | 一般 |
| Flat | 低 | 无 | 慢 | 100% | 即时 |

---

## 竞争格局 <a id="competitive-landscape"></a>

### 原生专用向量数据库（Vector-Native）

| 数据库 | 类型 | 最适用场景 | 定价模式 |
|----------|------|----------|---------------|
| **Pinecone** | 全托管云服务（Serverless 为标准形态）；BYOC 于 2026 年 9 月 23 日 GA（数据面部署在你的 AWS、GCP 或 Azure 账号中） | 快速上手、弹性扩展、托管 SLA；BM25 全文检索于 2026 年 9 月 9 日 GA | 存储费用加上读写单元费 |
| **Qdrant** | 开源 / 云服务（Rust 编写，高性能） | 自建掌控权、强大的带过滤检索能力；厂商基准测试称 1,000 万向量下 p99 约 12ms；1.20（2026 年 10 月）为全文索引新增 BM25 评分、`code` 分词器以及逐元素嵌套载荷（Payload）索引 | 按 GB 计费（云服务）或免费 |
| **Weaviate** | 开源 / 云服务 | 单次查询原生支持混合检索（BM25 + 稠密向量 + 元数据）、MMR 多样性重排与 Boost API（1.39 GA）、多模态；1.40（2026 年 10 月）将命名空间（Namespaces）作为许可特性转为 GA，不再隐式创建旧版向量索引（auto-schema 会创建名为 `default` 的具名向量），并将默认向量化器设为 none，因此依赖旧默认配置的 Schema 在升级后会发生变化 | 按维度-小时（dimension-hour）计费 |
| **Milvus** | 开源 / 云服务（Zilliz） | 分布式大规模扩展；3.0（2026 年 7 月）新增针对对象存储中 Parquet、Iceberg、Lance 和 Vortex 的 External Collections，以及在线列回填（Online Column Backfill） | 免费（自建）或 Zilliz Cloud 计费 |
| **turbopuffer** | 托管服务，对象存储优先（Object-Storage-First） | 以极低成本承载大量冷命名空间（每租户独立索引）；原生 Embedding 于 2026 年 9 月 29 日 GA | 按实际用量计费 |
| **Chroma** | 开源（Apache 2.0） | 原型验证、本地开发、嵌入式场景，目前仅限自建或嵌入式使用：Chroma 于 2026 年 10 月 23 日发布公告称 Chroma Cloud 将于 2026 年 12 月 7 日停止写入、于 2026 年 12 月 22 日停止读取服务 | 免费（自建） |

### 通用数据库（插件 / 扩展）

| 数据库 | 类型 | 最适用场景 | 定价模式 |
|----------|------|----------|---------------|
| **pgvector (0.8.7)** | PostgreSQL 扩展 | 中小规模、已有 PG 架构（HNSW + IVFFlat）。请升级至 0.8.7 补丁版（2026 年 10 月 1 日）：该版本修复了 CVE-2026-103484，一个任何被允许创建索引的角色都能触发的 IVFFlat 构建溢出漏洞 | 仅计算资源成本 |
| **Elasticsearch (9.5)** | 搜索引擎 | 通过 `rrf` 和 `linear` 检索器实现混合检索，支持 DiskBBQ 量化向量，以及在写入时自动生成 Embedding 的 `semantic_text` 字段 | 基于许可证（License） |
| **MongoDB Atlas Vector Search** | 文档数据库 | 已有 MongoDB 技术栈的团队；Automated Embedding 于 2026 年 8 月 13 日 GA（Atlas 在写入时使用 Voyage 模型自动生成和重新生成文档 Embedding） | Atlas 集群定价 |

### 2026 年的市场演进方向

三个关键转变正在重塑引擎评估标准：

1. **Embedding 能力下沉进数据库内部。** MongoDB Atlas Automated Embedding（GA）、turbopuffer 原生 Embedding（GA；turbopuffer 援引 Readwise 的案例称通过将 Embedding 与查询执行并行化，使中位 Embedding 延迟降低了 8 倍）、Elasticsearch `semantic_text`，以及 Milvus 3.0 的 Hugging Face Inference Providers 集成，都消除了独立的 Embedding 计算与同步流水线。代价是耦合性增加：现在由厂商控制模型版本，因此在采用前务必确认模型变更时如何触发全量重新 Embedding。
2. **索引向湖仓（Lakehouse）靠拢。** Milvus 3.0 External Collections 支持对 Parquet、Iceberg、Lance 和 Vortex 数据执行就地查询（零拷贝、只读），而 turbopuffer 9 月 30 日题为《RIP, vector database》的博文描述了一种 v3 存储设计，其中 ANN 索引退居为二级索引而非主数据布局（已宣布；已通过 CI 但尚未投产，文中规模数据为厂商自测值）。技术争论的核心正从“选哪家向量数据库”转向“在对象存储上就地索引，还是将数据拷贝到专门的服务端存储中”。
3. **低比特量化在各大厂商间全面普及**（见[上文](#low-bit-and-rotation-based-quantization)），直接改写了 HNSW 容量规划中的 RAM 预算。
4. **迁移路径进入 Postgres 内部。** Pinecone 的 `pg_pinecone`（2026 年 10 月 27 日开源，Apache 2.0）是一个面向已有 pgvector 列的表设计的 Postgres 扩展：每张表都可以选择一个可逆的执行引擎——`native`（完全在 Postgres 内运行，无网络调用也不需 Pinecone 账号）、`pgvector`（使用你现有的 HNSW 或 IVFFlat 索引）或 `remote`（在后台同步到 Pinecone Serverless 索引），并直接通过 SQL 执行 BM25、向量或混合检索。“先用 pgvector 起步，以后再迁移”由此变成以 Postgres 为唯一真实数据源（System of Record）的按表切换。代价是需要超级用户权限安装扩展（PostgreSQL 17 或 18，remote 模式还需配置 `shared_preload_libraries`），许多托管 Postgres 套餐并不允许这样做；此外其公布的性能数据来自 Pinecone 自身在单一实例规格和 100 万向量数据集上的测试。

同一个月也带来了截然相反的教训：全托管存储可能会在极短的通知期内退场。Chroma 于 2026 年 10 月 23 日发布的下线公告仅留给 Chroma Cloud 用户约六周时间直到停止写入（12 月 7 日），以及随后两周直到停止读取（12 月 22 日）；开源版 ChromaDB 仍在 Apache 2.0 协议下继续维护，公告称 Replit 将持续为其贡献代码（Dealroom 报道 Replit 正在收购 Chroma；此为媒体报道，未经厂商证实）。因此，必须把数据导出路径以及重新生成 Embedding 和重建索引的成本纳入选型标准，而不能只看功能特性。

---

## 数据库详细对比 <a id="detailed-database-comparison"></a>

### 功能矩阵

| 特性 | Pinecone | Qdrant | Weaviate | Milvus | pgvector |
|---------|----------|--------|----------|--------|----------|
| **开发语言** | 闭源专有 | Rust | Go | Go/C++ | C |
| 托管云方案 | 支持 | 支持 | 支持 | 支持（Zilliz） | 通过云厂商 PG |
| 自建部署 | 仅 BYOC（数据面在你的云上） | 支持 | 支持 | 支持 | 支持 |
| **Serverless** | 支持（最佳） | 支持 | 支持 | 支持（Zilliz） | 不支持 |
| **云原生支持** | 任意云 | 任意云 | 任意云 | 分布式需 K8s；单机版支持 Docker | 任意云 |
| 元数据过滤 | 良好 | 极佳 | 良好 | 良好 | 通过 SQL |
| **混合检索** | 稀疏-稠密混合，或 BM25 全文检索配合客户端融合 | 原生支持 | 原生支持 | 原生支持 | 多阶段实现（能力受限） |
| 最大向量规模 | 十亿级 | 十亿级 | 十亿级 | 十亿级 | 约 1,000 万 |
| HNSW 索引 | 支持 | 支持 | 支持 | 支持 | 支持 |

---

## 元数据过滤 <a id="metadata-filtering"></a>

对于多租户（Multi-Tenant）和带条件过滤的检索场景至关重要。

```python
# Pinecone
results = index.query(
    vector=query_embedding,
    top_k=10,
    filter={"tenant_id": "123", "category": {"$in": ["tech", "science"]}}
)

# Qdrant（Query API；旧版 /search 端点已在 1.19 REST Schema 中移除）
results = client.query_points(
    collection_name="documents",
    query=query_embedding,
    limit=10,
    query_filter=Filter(
        must=[
            FieldCondition(key="tenant_id", match=MatchValue(value="123")),
            FieldCondition(key="category", match=MatchAny(any=["tech", "science"]))
        ]
    )
).points
```

**性能影响：** 过滤是在检索过程中（而非检索之后）发生的。预构建过滤索引速度更快，但灵活性较低。

**为什么元数据过滤常常成为性能瓶颈：** 在朴素的向量检索中，我们先找出“Top K”个最近邻，**然后**再按元数据过滤。如果过滤条件非常严格，过滤之后可能只剩下 0 条结果。现代专用向量数据库普遍采用**结合 HNSW 的预过滤（Pre-Filtering with HNSW）**，在遍历图时仅考虑满足布尔元数据约束条件的节点。这需要借助专用的位图掩码（Bitmask）或硬件加速（SIMD）来维持低延迟。

**磁盘原生元数据（Disk-Native Metadata）：** 现代数据库会按组件维度在 RAM 与磁盘之间分层存储数据。Qdrant 1.19 用统一的 `memory` 配置（pinned、cached 或 cold）取代了旧的 `on_disk` 和 `always_ram` 标志，并同时适用于向量、HNSW 图、稀疏索引和载荷索引，从而使复杂过滤（例如全文 + 地理位置 + 向量）无需把所有载荷索引都常驻内存即可运行。

---

## 查询模式 <a id="query-patterns"></a>

### 模式 1：简单语义检索

```python
def semantic_search(query: str, top_k: int = 5) -> list[Document]:
    query_embedding = embed(query)
    results = vector_db.search(query_embedding, top_k=top_k)
    return [Document(id=r.id, text=r.payload["text"], score=r.score) for r in results]
```

### 模式 2：带过滤条件的检索

```python
def filtered_search(query: str, filters: dict, top_k: int = 5) -> list[Document]:
    query_embedding = embed(query)
    results = vector_db.search(
        query_embedding,
        top_k=top_k,
        filter=filters  # {"tenant_id": "abc", "created_after": "2025-01-01"}
    )
    return results
```

### 模式 3：混合检索（稠密向量 + 稀疏向量）

```python
def hybrid_search(query: str, alpha: float = 0.5, top_k: int = 5) -> list[Document]:
    # 稠密检索（语义）
    dense_embedding = embed(query)
    dense_results = vector_db.search(dense_embedding, top_k=top_k * 2)

    # 稀疏检索（关键词）
    sparse_results = bm25_search(query, top_k=top_k * 2)

    # 使用倒数排名融合（Reciprocal Rank Fusion）合并结果
    combined = reciprocal_rank_fusion(
        [dense_results, sparse_results],
        weights=[alpha, 1 - alpha]
    )

    return combined[:top_k]
```

部分数据库（Weaviate、Qdrant、Milvus、Elasticsearch）原生支持将稠密向量与关键词检索结果融合。Pinecone 的 BM25 全文检索每次请求仅按单一评分类型排序，因此需要分别执行词法检索和向量检索，然后在客户端进行融合（例如使用 RRF）。

```python
# Weaviate 原生混合检索（Python 客户端 v4）
docs = client.collections.use("Document")
results = docs.query.hybrid(
    query=query,
    alpha=0.5,  # 0 = 仅 BM25，1 = 仅向量
    limit=5,
)
```

### 模式 4：多向量查询

适用于父子文档检索（Parent-Child）或多维度检索（Multi-Aspect）：

```python
def multi_vector_search(queries: list[str], top_k: int = 5) -> list[Document]:
    all_results = []

    for query in queries:
        embedding = embed(query)
        results = vector_db.search(embedding, top_k=top_k)
        all_results.extend(results)

    # 去重并重排
    unique = dedupe_by_id(all_results)
    reranked = rerank(queries[0], unique)  # 使用主查询进行重排

    return reranked[:top_k]
```

---

## 生产运维 <a id="production-operations"></a>

### 容量规划

```python
def estimate_resources(
    num_vectors: int,
    dimensions: int,
    metadata_size_bytes: int = 500
) -> dict:
    # 向量存储
    vector_size = dimensions * 4  # float32
    total_vector_storage = num_vectors * vector_size

    # 索引开销（HNSW 约 1.5 倍）
    index_overhead = total_vector_storage * 1.5

    # 元数据
    metadata_storage = num_vectors * metadata_size_bytes

    # 总计
    total_gb = (total_vector_storage + index_overhead + metadata_storage) / 1e9

    # QPS 估算（粗略）
    qps_per_gb = 50  # 很大程度上取决于具体配置
    estimated_qps = total_gb * qps_per_gb

    return {
        "storage_gb": total_gb,
        "estimated_qps": estimated_qps,
        "recommended_replicas": max(1, int(total_gb / 50))  # 每个副本约 50GB
    }
```

### 索引维护

```python
class VectorDBMaintenance:
    def __init__(self, client):
        self.client = client

    def add_documents(self, documents: list[Document]):
        """使用批处理进行文档更新插入（Upsert）。"""
        batch_size = 100
        for i in range(0, len(documents), batch_size):
            batch = documents[i:i + batch_size]
            embeddings = embed_batch([d.text for d in batch])

            self.client.upsert([
                {
                    "id": doc.id,
                    "vector": embedding,
                    "payload": doc.metadata
                }
                for doc, embedding in zip(batch, embeddings)
            ])

    def delete_documents(self, doc_ids: list[str]):
        """按文档 ID 删除。"""
        self.client.delete(ids=doc_ids)

    def update_metadata(self, doc_id: str, metadata: dict):
        """更新元数据而无需重新生成 Embedding。"""
        self.client.set_payload(
            collection_name="documents",
            payload=metadata,
            points=[doc_id]
        )
```

### 高可用架构

```
+-------------------------------------------------------------+
|                   负载均衡器 (Load Balancer)                 |
+----------------------------+--------------------------------+
                             |
            +----------------+----------------+
            v                v                v
     +--------------+ +--------------+ +--------------+
     |   副本 1      | |   副本 2      | |   副本 3      |
     |   (只读)      | |   (只读)      | |   (主节点)    |
     +--------------+ +--------------+ +--------------+
                                             |
                                        (数据复制)
                                             |
                                       +-----v-----+
                                       |   存储层   |
                                       +-----------+
```

**核心模式：**
- 写入采用主从架构（Leader-Follower）
- 查询通过只读副本（Read Replicas）水平扩展
- 异步复制实现高可用（HA）

### 补丁与安全修复

应当像对待 CVE 公告中的其他所有核心数据库一样对待向量存储。pgvector 0.8.7（2026 年 10 月 1 日发布）修复了 CVE-2026-103484——这是 IVFFlat 索引构建过程中的一个缓冲区溢出漏洞，任何被允许创建索引的数据库角色都可能借此实现代码执行；2026 年早些时候的补丁还修复了并行 HNSW 构建溢出（0.8.2）以及 HNSW vacuum 清理期间可能发生的索引损坏（0.8.3）。在托管 Postgres 上，务必确认云厂商已推送 0.8.7，并且在多租户 Schema 中切勿向应用角色授予 `CREATE INDEX` 权限。

对于 Milvus，最低安全基线是 **3.0.5**（2026 年 10 月 30 日）。3.0.5 修复了在启用 CMEK 的集合上执行 Upsert 时，删除部分（主键和时间戳）以明文形式写入 WAL 的问题——该漏洞会在不知不觉中破坏静态加密合规性；3.0.4（10 月 26 日）升级了 Go 和 `golang.org/x/net` 以修复多个 CVE，并在开启鉴权时将客户端遥测管理 API 限制为仅 root 可访问，同时对无 Import 权限的用户隐藏导入任务详情。3.0.3（10 月 14 日）会在 Search 和 HybridSearch 中拒绝格式异常的稀疏向量（此类输入可能导致查询节点发生堆越界写），并阻止 `DescribeCollection` 向无权访问集合的调用方暴露元数据（3.0.1 此前已修复外部代理端口上流式 gRPC 调用的未授权访问漏洞）。在同一次升级中需预留应对 3.0.3 破坏性变更的预算：指标端口上的旧版 `/api/v1/*` 路由已被移除（请将健康探针指向 `/healthz` 或 `/livez`），且 binlog 导入现在需要集群级的 `ImportBinlog` 权限。Qdrant 1.20 则从另一个方向收紧了默认安全配置：只要配置了 API Key，`service.enforce_internal_auth` 现默认开启，因此在上线前务必验证集群内部流量均已携带凭据。

信任库（Trust Store）同样属于补丁覆盖面。2026 年 10 月八个 eMudhra 中间 CA 被发现存在弱私钥后，Mozilla 和 Chrome 取消了对它们的信任并着手移除 emSign ECC Root CA - G3 根证书，Weaviate 也在 10 月 22 日至 28 日期间为其 1.36 至 1.40 版本线发布了修复补丁。请基于更新后的基础镜像重新构建向量存储与客户端镜像，并做好预期：任何仅链接至被移除根证书的端点都会发生 TLS 握手失败。

### 监控

```python
VECTOR_DB_METRICS = [
    "query_latency_p50",
    "query_latency_p99",
    "queries_per_second",
    "index_size_gb",
    "vector_count",
    "filter_latency",
    "upsert_latency",
    "cache_hit_rate"
]

def alert_rules():
    return {
        "query_latency_p99_high": {
            "condition": "query_latency_p99 > 500ms",
            "severity": "warning"
        },
        "query_latency_p99_critical": {
            "condition": "query_latency_p99 > 2000ms",
            "severity": "critical"
        },
        "low_recall": {
            "condition": "bench_recall < 0.90",
            "severity": "warning"
        }
    }
```

---

## 托管与自托管对比（TCO 分析）

### 成本对比

| 维度 | Pinecone（Serverless） | 自托管（Qdrant / Milvus） |
|------|------------------------|---------------------------|
| **运维开销** | 零运维 | 高（需要 Kubernetes + SRE） |
| **扩缩容** | 瞬时响应（可缩容至零） | 手动（需配置节点） |
| **小规模成本** | \$0 - \$100/月 | \$50/月（最小实例） |
| **大规模成本** | 单 Token / 单向量成本较高 | 单位成本较低 |

### 托管服务定价（仅供参考，请务必以服务商官网为准）

| 服务商 | 计费模式 | 示例：1000 万向量，1536 维 |
|--------|----------|----------------------------|
| Pinecone | Serverless（2026 年 9 月至 10 月起，Node.js SDK v9、Go SDK v7 及 Terraform provider v5 已无法创建基于 Pod 的索引；现有 Pod 仍可继续运行，而 Docker 模拟器 Pinecone Local 已于 10 月 7 日停止维护，因此 CI 测试需要单独的项目或 Mock 实现） | 约 \$70–150/月（Serverless） |
| Qdrant Cloud | 按 GB 计费 | 约 \$50/月（20 GB） |
| Weaviate Cloud | 按维度数计费 | 约 \$100/月 |
| Zilliz（Milvus） | 按 CU 计费 | 约 \$75/月 |

### 托管 RAG 流水线（自建 vs. 采购）

一种更新的选择是完全跳过向量数据库选型：采用全托管流水线，由服务商统一完成文档解析、分块（Chunking）、向量化（Embedding）、建索引与检索，按写入 Token 数、存储空间和查询次数计费。Cloudflare AI Search 于 2026 年 10 月 1 日正式发布（GA）；11 月 2 日 Cloudflare 将计费推迟至 2026 年 12 月 1 日（价格不变），并将默认同步间隔从 6 小时提高到 24 小时，因此如果新文档需要更快被检索到，请显式配置同步间隔：

| 计费项 | 价格 | 每月包含额度（Workers 套餐） |
|--------|------|------------------------------|
| 数据写入（Ingestion） | 每 100 万 Token \$0.75（图片额外增加每 100 万 \$0.50） | 500 万 Token |
| 存储 | 每 GB·月 \$2.00 | 10 GB·月 |
| 语义检索、向量检索或混合检索查询 | 每 1,000 次 \$0.75 | 1,000 次 |
| 全文检索查询 | 每 1,000 次 \$0.10 | 1,000 次 |

在规模化场景下，按次计费的查询费用会占据主导地位：每月 1,000 万次混合检索仅查询费就高达约 \$7,500，而自托管索引在完成节点配置后，每次查询的边际成本接近于零。托管流水线在“首次出结果时间（Time-to-First-Answer）”以及低流量或突发流量场景下更具优势；而在持续高 QPS 场景下，则需要将查询计费与“计算节点成本 + Embedding API 开销”进行对比。Pinecone Nexus 和 Cohere Compass Cloud 进一步延续了这种“直接采购流水线”的思路；参见 [Agentic RAG](08-agentic-rag.md#compile-once-knowledge)。

### 自托管成本

```python
def estimate_self_hosted_cost(
    vectors: int,
    dimensions: int,
    cloud: str = "aws"
) -> dict:
    storage_gb = (vectors * dimensions * 4 * 2.5) / 1e9  # 索引占 2.5 倍空间

    # 实例选型：全内存 HNSW 索引必须能装入内存并留有余量
    if storage_gb < 12:
        instance = "r6g.large"  # 16 GB 内存
    elif storage_gb < 25:
        instance = "r6g.xlarge"  # 32 GB 内存
    elif storage_gb < 50:
        instance = "r6g.2xlarge"  # 64 GB 内存
    else:
        instance = "r6g.4xlarge"  # 128 GB 内存；超过约 100 GB 时需分片、量化或改用 DiskANN

    return {
        "storage_gb": storage_gb,
        "instance": instance,
        "monthly_compute": instance_pricing[instance],
        "monthly_storage": storage_gb * 0.10,  # EBS 存储
        "total_monthly": instance_pricing[instance] + storage_gb * 0.10
    }
```

### 决策对比：托管服务 vs. 自托管

| 考量因素 | 托管服务 | 自托管 |
|----------|----------|--------|
| 运维开销 | 低 | 高 |
| 小规模成本 | 较高 | 较低 |
| 大规模成本 | 视情况而定 | 通常更低 |
| 控制力 | 有限 | 完全掌控 |
| 合规性 | 视服务商而定 | 完全可控 |
| 厂商锁定 | 存在 | 无（若采用开源方案） |

**结论**：初期优先采用 Serverless。仅当向量规模超过 5 亿条或存在严格的**本地机房 / 本地 GPU（On-Prem/GPU-Local）**要求时再选择自托管。如果核心诉求是“数据保留在我们自己的云账号内”而非“由我们自己运维”，那么 BYOC（自带云环境，Pinecone 已于 2026 年 9 月正式发布 GA）即可满足需求，同时无需承担运维负担。

---

## 选型框架

### 决策树

```
向量数 < 10 万？
+-- 是 -> pgvector（如果已在使用 PostgreSQL）
|         +-- Chroma（原型验证、自托管或嵌入式部署）
|
+-- 否 -> 需要托管服务？
          +-- 是 -> 云原生优先？
          |         +-- 是 -> Pinecone（最省心）
          |         +-- 否 -> Qdrant Cloud 或 Zilliz
          |
          +-- 否 -> 需要企业级特性？
                    +-- 是 -> Kubernetes 上的 Milvus
                    +-- 否 -> 自托管 Qdrant 或 Weaviate
```

### 评估标准

| 标准 | 权重 | 关键评估问题 |
|------|------|--------------|
| 规模 | 高 | 当前有多少向量？1 年后预计有多少？ |
| 延迟 | 高 | p99 延迟要求是多少？ |
| 运维能力 | 高 | 团队是否具备运维该系统的能力？ |
| 成本 | 中 | 有哪些预算约束？ |
| 功能特性 | 中 | 是否需要混合检索（Hybrid Search）？多模态支持？ |
| 锁定与退出风险 | 中 | 是否偏好开源方案？是否支持批量导出路径？若服务商退出，重新向量化（Re-embed）并重建索引的成本有多高？ |

### 概念验证（PoC）检查清单

在最终确定向量数据库之前：

- [ ] 导入具有代表性的数据量级
- [ ] 在目标 QPS 下，结合真实过滤条件和 top-k 深度压测查询延迟（厂商基准数据很少包含高选择性过滤条件；2026 年 9 月发布的 Qdrant-FineWeb-10B 在 100.7 亿向量规模上提供了精确 top-1,000 真值，可作为生产级公开基准）
- [ ] 测试元数据过滤（Metadata Filtering）性能
- [ ] 验证更新/删除（Update/Delete）性能
- [ ] 测试故障恢复能力
- [ ] 评估监控与可观测性（Observability）能力
- [ ] 核算总拥有成本（TCO）

---

## 面试高频问题

### Q：如何在 Pinecone 与自托管方案之间做选择？

**参考高分回答：**
决策取决于以下几个关键因素：

**以下情况选择 Pinecone：**
- 团队缺乏运维有状态基础设施的人力与经验
- 需要快速上线（按天计而非按周计）
- 数据规模适中（1 亿向量以下）
- 预算能够接受托管服务的溢价
- 合规要求允许依赖云服务商

**以下情况选择自托管（Qdrant、Milvus）：**
- 团队具备 Kubernetes 和运维专业能力
- 大规模场景下对成本高度敏感
- 需要对软件本身而不仅仅是数据位置拥有完全控制权
- 存在特定的合规要求
- 希望避免厂商锁定（Vendor Lock-in）

2026 年的三项变化缩小了两者之间的差距：Pinecone BYOC（9 月 23 日 GA）将数据面运行在你自己的云账号中，且无需来自 Pinecone 的入站访问；Pinecone 的 BM25 全文检索（9 月 9 日 GA）消除了“必须额外引入独立关键词检索引擎”的顾虑，不过仍需在客户端对词法检索与向量检索结果进行融合。此外，Pinecone 的 `pg_pinecone` 扩展（10 月 27 日发布）为以 Postgres 为核心的团队提供了平滑演进路径：平时保留 `pgvector` 表，仅在单张表超出 Postgres 承载能力时，将其迁移到远程 Pinecone 引擎。

对于大多数初创公司，我会建议先用 Pinecone 或 Qdrant Cloud 换取研发速度，等规模增长到成本难以承受时再评估迁移。真正的切换成本在于重新做 Embedding 和重建索引，而不是 API 本身：各家的查询接口非常相似，但数据库内嵌的向量化（In-database Embedding）功能会将你绑定在服务商的模型选择上。

### Q：解释 HNSW 的工作原理，以及什么场景下不应该使用它？

**参考高分回答：**
HNSW 通过构建多层级的向量图结构实现高效检索：

**工作原理：**
1. 将向量作为节点插入一个多层图中
2. 越高的层级节点越少，跳跃步长越大
3. 检索阶段：从顶层出发，采用贪心策略向最近邻移动
4. 逐层向下搜索，直到到达包含全部向量的底层

**优势：**
- 查询复杂度为 O(log n)
- 无需预先训练（No training required）
- 支持实时更新
- 在召回率（Recall）与延迟之间取得了极佳的权衡

**不适用的场景：**
- 极小数据集（< 1 万条）：暴力精确搜索（Brute Force）已经足够
- 内存极其受限：HNSW 需要将所有全精度向量及其图边链接全部保存在内存中
- 需要精确检索：HNSW 本质上是近似最近邻算法
- 高频更新且对延迟要求严苛的场景：频繁更新可能导致性能出现短暂波动退化

替代方案：
- 内存受限场景：IVF-PQ
- 十亿级规模兼顾成本效益：DiskANN
- 需要精确检索：Flat 扁平索引
- 超高维稀疏向量：LSH（局部敏感哈希）

### Q：什么时候应该使用基于磁盘的索引（如 DiskANN），而不是基于内存的索引（HNSW）？

**参考高分回答：**
当索引的内存成本超出预算，或者超过单台大内存节点的容量上限时，我会选择基于磁盘的索引。例如，一个包含 1 亿条 1,536 维向量的索引，若采用 HNSW，每个副本大约需要 700 GB 内存（仅 float32 原始向量就占 614 GB）。使用 DiskANN 时，可以将完整向量与图结构存放在 NVMe SSD 上，仅在内存中保留压缩编码（Compressed Codes），从而在保持 10ms 以内查询延迟的同时，将内存需求降低 90%–95%。对于能够接受单次查询多出几毫秒开销的业务（这覆盖了绝大多数 RAG 流量，因为端到端延迟主要由 LLM 调用主导），这种方案能够大幅降低总拥有成本（TCO）。

### Q：为什么元数据过滤（Metadata Filtering）常常成为向量数据库的性能瓶颈？

**参考高分回答：**
在朴素向量检索中，系统会先找出“Top K”个最近邻，**然后**再按元数据进行过滤（例如“仅限 2024 年的文档”）。如果过滤条件非常严格，过滤后最终可能返回 0 条结果。因此，专用向量数据库现在普遍采用**结合 HNSW 的预过滤（Pre-Filtering with HNSW）**：在遍历图结构的过程中，只考虑满足布尔元数据约束的节点。这种方式计算开销很大，因为它破坏了 HNSW 原有的“短路”提前终止逻辑，需要借助专门的位掩码（Bitmask）或硬件加速（SIMD）来维持低延迟。

### Q：如何在向量数据库中实现多租户隔离（Multi-Tenant Isolation）？

**参考高分回答：**
主要有三种实现方式：

**1. 元数据过滤（最常见）：**
```python
results = db.search(
    vector=query,
    filter={"tenant_id": current_tenant}
)
```
- 优点：简单，只需维护单个索引
- 缺点：所有租户共享底层资源，一旦代码存在 Bug 可能导致数据越权暴露

**2. 按租户划分 Collection：**
```python
results = db.collection(f"tenant_{tenant_id}").search(vector=query)
```
- 优点：隔离性强，支持按租户独立扩缩容
- 缺点：Collection 数量庞大时，运维管理开销高

**3. 按租户划分 Namespace（Pinecone）：**
```python
results = index.query(vector=query, namespace=tenant_id)
```
- 优点：在单个索引内部实现逻辑隔离
- 缺点：属于特定厂商专有特性

**我的选型策略：**
- 大多数场景采用元数据过滤（简单且成本可控）
- 高安全性要求场景采用独立 Collection
- 严禁采用后过滤（先全量召回再过滤），因为存在数据泄露风险

**混合检索（Hybrid Search）中的隐蔽陷阱**：BM25 评分依赖于全局语料库的逆文档频率（IDF）统计信息。在共享 Collection 中，某个大租户的词汇分布会偏移其他所有租户的关键词得分，同时词频统计信息也会跨租户边界泄露。因此，应选择支持按租户独立计算 IDF 的引擎（Qdrant 1.19 已为稀疏向量与 BM25 检索新增该能力），或者直接为大租户分配独立的 Collection。

---

## 参考资料

- Malkov 与 Yashunin. "Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs" (HNSW, 2018)
- Subramanya 等. "DiskANN: Fast Accurate Billion-point Nearest Neighbor Search on a Single Node" (Microsoft Research, NeurIPS 2019)
- [OpenSearch. "k-NN index: HNSW memory estimation"](https://docs.opensearch.org/2.9/search-plugins/knn/knn-index/)
- Pinecone 官方文档：https://docs.pinecone.io/
- Pinecone. "The Managed Architecture of Serverless Vector DBs" (2024)
- Qdrant 官方文档：https://qdrant.tech/documentation/
- Weaviate 官方文档：https://weaviate.io/developers/weaviate
- Milvus 官方文档：https://milvus.io/docs
- pgvector：https://github.com/pgvector/pgvector
- [Milvus 3.0.0 发布说明（2026 年 7 月）](https://github.com/milvus-io/milvus/releases/tag/v3.0.0)
- [Qdrant 1.19 发布公告（2026 年 8 月）](https://qdrant.tech/blog/qdrant-1-19.x/)
- [Weaviate 1.39 发布公告（2026 年 8 月）](https://weaviate.io/blog/weaviate-1-39-release)
- [Qdrant 1.20.0 发布说明（2026 年 10 月）](https://github.com/qdrant/qdrant/releases/tag/v1.20.0)、[Weaviate 1.40.0 发布说明（2026 年 10 月）](https://github.com/weaviate/weaviate/releases/tag/v1.40.0) 以及 [Milvus 发布说明（3.0.3 至 3.0.5，2026 年 10 月）](https://milvus.io/docs/release_notes.md)
- [Chroma Cloud 停服通知（2026 年 10 月）](https://www.trychroma.com/cloud-wind-down)
- [pg_pinecone 代码仓库（2026 年 10 月）](https://github.com/pinecone-io/pg_pinecone) 与 [Pinecone 2026 发布说明](https://docs.pinecone.io/release-notes/2026)
- [Elasticsearch 发布说明](https://www.elastic.co/docs/release-notes/elasticsearch)
- [turbopuffer. "RIP, vector database"（2026 年 9 月）](https://turbopuffer.com/blog/rip-vector-database)
- [Qdrant-FineWeb-10B 基准测试（2026 年 9 月）](https://qdrant.tech/blog/qdrant-fineweb-10b-release/)
- [Cloudflare AI Search 定价文档](https://developers.cloudflare.com/ai-search/platform/limits-pricing/)

---

*上一篇：[Embedding 模型](03-embedding-models.md) | 下一篇：[混合检索](05-hybrid-search.md)*
