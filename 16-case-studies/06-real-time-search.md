# 案例研究：实时 AI 搜索引擎

## 问题描述

一家金融科技初创公司需要构建一个**实时市场情报平台（Real-Time Market Intelligence Platform）**，让分析师能够使用自然语言针对实时市场数据、新闻和公司申报文件提问。

**面试给出的约束条件：**
- 数据新鲜度：查询必须反映最近 5 分钟内的信息
- 规模：10,000 名并发用户，每小时 50,000 次查询
- 准确性：金融数据绝不能出现幻觉
- 延迟：p95 响应时间低于 3 秒

---

## 面试问题

> “设计一个系统，让用户可以提问‘过去一小时关于特斯拉（Tesla）的市场情绪如何？’，并在 3 秒内获得准确且附带信息出处的回答。”

---

## 解决方案架构

```mermaid
flowchart TB
    subgraph Ingestion["实时接入层 (Real-Time Ingestion Layer)"]
        NEWS[新闻源] --> KAFKA[Kafka 流]
        FILINGS[SEC 申报文件] --> KAFKA
        SOCIAL["X/Reddit API"] --> KAFKA
        KAFKA --> PROCESSOR[流处理器]
    end

    subgraph Index["双索引层 (Dual-Index Layer)"]
        PROCESSOR --> VECTOR_DB[("向量数据库<br/>Qdrant")]
        PROCESSOR --> SEARCH_IDX[("全文索引<br/>Elasticsearch")]
    end

    subgraph Query["查询层 (Query Layer)"]
        USER[用户查询] --> ROUTER{查询路由器}
        ROUTER -->|语义| VECTOR_DB
        ROUTER -->|关键词| SEARCH_IDX
        VECTOR_DB --> FUSION[RRF 融合]
        SEARCH_IDX --> FUSION
    end

    subgraph Generation["答案生成 (Answer Generation)"]
        FUSION --> RERANK["交叉编码器重排序 (Cross-Encoder Rerank)"]
        RERANK --> LLM[GPT-6 Luna]
        LLM --> RESPONSE[带出处的答案]
    end
```

---

## 核心设计决策

### 1. 为什么选择 Kafka 进行数据接入？

面试官希望考察你是否理解**流式处理与批处理（Streaming vs Batch）**的差异。

**回答：** Kafka 提供具备持久性和可重放能力的事件流，并支持独立的消费者组。我们可以部署一个消费者写入向量数据库，另一个消费者写入 Elasticsearch。即使向量索引构建出现延迟，全文索引依然可以正常响应查询。这就是用于提升系统弹性的**双写模式（Dual-Write Pattern）**。Kafka 的精确一次语义（Exactly-Once Semantics）仅覆盖 Kafka 到 Kafka 的处理链路，而不涵盖向外部存储的写入；因此，每个下游接收端（Sink）消费者都将投递视为至少一次（At-Least-Once），并通过以文档 ID 为键的幂等更新插入（Idempotent Upsert）实现有效一次（Effectively-Once）写入。

### 2. 为什么采用混合检索（向量检索 + 全文检索）？

**回答：** 金融领域的查询往往将语义查询（例如“特斯拉的市场情绪”）与关键词查询（例如“TSLA 10-K 申报文件”）混合在一起。纯向量检索很容易漏掉股票代码的精确匹配。我们采用**倒数排名融合（Reciprocal Rank Fusion, RRF）**来合并两路检索结果。

### 3. 为什么选择小模型而不是前沿大模型？

**回答：** 为了在每小时 5 万次查询的规模下达到 p95 低于 3 秒的延迟目标，我们需要快速且低成本的答案合成能力。GPT-6 Luna（每百万 Token 输入 $0.10 / 输出 $0.50）完全能够胜任：准确性由 Reranker 负责把关，而 LLM 只负责对已经过验证的内容进行综合整理。低思考档位（low thinking）下的 Gemini 3.8 Flash 可以作为跨厂商的备选方案，但在此之前必须先核算成本：按其首发优惠价每百万 Token $0.75 / $3.75 计算，下文成本表中的生成费用将从每月约 $6K 飙升至约 $45K；而按 2027 年 1 月 1 日生效的 $1.50 / $7.50 目录价计算，更是会达到约 $91K——这还没有计入思考过程消耗的 Token，而这些思考 Token 是按输出计费的。此外有两点需要注意：首先，这两款模型在作答前都可能消耗 Token 进行思考，因此务必检查默认配置，并将推理强度（reasoning effort）或思考级别（thinking level）设为能保证质量的最低档，否则思考耗时就会挤占延迟预算；其次，应在你自己的真实 Prompt 上实测首字延迟（TTFT）和每秒生成 Token 数（tokens per second），不要直接照搬厂商公布的数据。如果在流量高峰期 p95 延迟依然不达标，可以将付费高速档位（例如在支持该模型的场景下按 2 倍计费的 OpenAI Fast 层级）与其他方案进行成本对比——这往往比把所有查询都切换到更大的模型更省钱。

---

## 应对数据新鲜度要求

这道题最困难的部分在于确保索引能够反映最近 5 分钟内的数据。

**解决方案：基于 TTL 的索引（TTL-Based Indexing）**

```python
# 每篇文档都会附带一个时间戳字段
doc = {
    "content": "Tesla announces new factory...",
    "timestamp": datetime.now(UTC).isoformat(),
    "source": "Reuters",
    "ttl_hours": 24  # 清道夫任务会删除超过该时长的向量点
}

# 将查询过滤为最近 N 分钟（Qdrant Query API；
# 自 Qdrant 1.19 起，旧版 search 端点已从 REST schema 中移除）
def search_recent(query: str, minutes: int = 60, limit: int = 50):
    cutoff = datetime.now(UTC) - timedelta(minutes=minutes)
    return qdrant.query_points(
        collection_name="market_docs",
        query=embed(query),
        query_filter=models.Filter(must=[
            models.FieldCondition(key="timestamp", range=models.DatetimeRange(gte=cutoff))
        ]),
        limit=limit,
    ).points
```

请务必在 `timestamp` 字段上创建日期时间负载索引（datetime payload index）；如果不创建索引，Qdrant 就必须逐条读取负载（payload）来计算范围过滤条件，随着集合规模增大，带时间过滤的查询会越来越慢。

---

## 成本分析

假设在开市时段每小时处理 5 万次查询（每天约 10 小时，每月 22 个交易日），即每月约 1,100 万次查询，每次查询约 4K 输入 Token 和 300 输出 Token。

| 组件 | 月度成本（每小时 5 万次查询） |
|------|------------------------------|
| Kafka (MSK) | $2,500 |
| Qdrant（托管版） | $1,800 |
| Elasticsearch | $2,000 |
| GPT-6 Luna（生成）：440 亿输入 × $0.10/百万 + 33 亿输出 × $0.50/百万 | $6,050 |
| Cross-Encoder 重排序 | $800 |
| **总计** | **$13,150/月** |

上述生成费用按目录价且未启用 Prompt Caching 计算。如果以相同查询速率全天候运行（每月 3,600 万次查询），仅生成部分的费用就将达到约 $19,800。

---

## 面试追问环节

**问：如何防止金融数据出现幻觉？**

答：采用三层防护：（1）LLM 仅对检索到的内容进行汇总，绝不凭空生成事实；（2）每一条结论都必须标注来源文档引用；（3）生成后校验器（post-generation validator）会核查响应中出现的每一个数字是否在源文档中逐字存在。

**问：如果突发新闻高峰期间 Kafka 出现消费积压怎么办？**

答：我们通过消费者延迟（consumer lag）监控实现背压机制（backpressure）。一旦延迟超过 2 分钟，就在接入侧通过采样进行降载（load shedding）。实时查询会命中仅包含最近一小时数据的“近期”索引（recent index），再由批处理任务回填完整索引。

**问：如果有人在 X 和 Reddit 上大量发布虚假帖子来操纵你的市场情绪回答，如何阻止？**

答：必须将检索链路视为攻击面，因为“答案投毒（answer poisoning）”已经在现实中发生：2026 年 9 月，一名安全研究人员披露了一起钓鱼攻击活动——攻击者在互联网上大肆散布帖子、PDF 和伪造客服页面，诱导 ChatGPT、Gemini 和 Google AI Overviews 为航空公司和银行展示欺诈电话号码。防御措施包括：（1）在数据接入阶段评估信息源信誉分（账号注册时长、关注者关系图谱、近似重复帖子的突发爆发检测），并将其存储为可过滤字段；（2）限制任意回答中来自低信誉社交媒体的内容占比，并向用户展示来源构成比例；（3）绝不允许将社交媒体帖子作为数字、申报日期或联系方式的引用依据，此类关键事实只能由 SEC 申报文件和通讯社电讯稿等一手权威信源（primary sources）提供。

---

## 面试核心要点

1. **实时 AI 搜索需要流式基础设施**，而非批处理 ETL
2. 在结构化领域中，**混合检索（语义 + 关键词）优于纯向量检索**
3. **延迟预算决定模型选型**：使用快速模型完成答案合成，将昂贵的大模型留给复杂推理
4. **新鲜度是过滤条件，而不是附加功能**：应在索引层实现，而非 Prompt 层
5. **高时效性信源最容易被投毒**：按信源信誉度加权，并将核心事实严格绑定到一手权威信源

---

*相关章节：[混合检索](../06-retrieval-systems/05-hybrid-search.md)、[服务基础设施](../04-inference-optimization/06-serving-infrastructure.md)*
