# 实战案例：企业知识管理

## 问题描述

一家拥有 **10,000 名员工**的咨询公司积累了数十年的项目报告、方法论文档和专业知识，分散存储在 SharePoint、Confluence 和文件共享中。他们希望构建一个 AI 系统，让顾问可以提问“我们以前是如何为汽车行业客户做供应链优化的？”，并从内部知识中综合得出答案。

**面试中给出的约束条件：**
- 横跨 15 个数据源的 200 万份文档
- 访问控制（Access Control）：初级顾问（Associate）不能看到合伙人（Partner）级别的内容
- 每一项论断都必须标注引用来源
- 陈旧数据处理：旧方法论不应覆盖新方法论
- 应当识别出知识空白（Knowledge Gap），而不是产生幻觉（Hallucination）

---

## 面试问题

> “请设计一个内部知识助手，初级顾问可以向它提问，并且系统只能基于其有权查看的文档来给出答案。”

---

## 解决方案架构

```mermaid
flowchart TB
    subgraph Ingest["多源数据摄取"]
        SP["SharePoint"] --> SYNC["增量同步"]
        CONF["Confluence"] --> SYNC
        FS["文件共享"] --> SYNC
        SYNC --> PROCESS["文档处理器"]
    end

    subgraph Index["安全索引"]
        PROCESS --> CHUNK["分块 + Embedding"]
        CHUNK --> PERMISSIONS["附加权限标签"]
        PERMISSIONS --> VECTOR[("向量数据库<br/>按组织划分命名空间")]
    end

    subgraph Query["带访问控制的查询"]
        USER["用户查询"] --> AUTH["获取用户权限"]
        AUTH --> FILTER["过滤：用户可访问的文档"]
        FILTER --> SEARCH["向量检索"]
        SEARCH --> RERANK["按时效性重排序"]
    end

    subgraph Generate["答案生成"]
        RERANK --> LLM["Claude Sonnet 5.5"]
        LLM --> CITE["添加引用来源"]
        CITE --> GAP{"存在知识空白？"}
        GAP -->|是| ADMIT["坦承：'未找到相关信息'"]
        GAP -->|否| ANSWER["答案 + 引用来源"]
    end
```

---

## 关键设计决策

### 1. 权限感知检索（Permission-Aware Retrieval）

**解答：** 每个文本分块（Chunk）都会携带来自源系统的权限元数据：

```python
chunk = {
    "content": "Our approach to automotive supply chain...",
    "source": "sharepoint://projects/acme-motors/final-report.docx",
    "permissions": {
        "read_groups": ["partners", "managers", "automotive-team"],
        "classification": "confidential"
    },
    "last_modified": "2024-03-15",
    "author": "jane.doe@firm.com"
}
```

在查询时，我们在检索前先进行过滤：

```python
def search(query: str, user: User):
    user_groups = get_user_groups(user.id)
    
    return vector_db.search(
        query=query,
        filter={
            "permissions.read_groups": {"$in": user_groups}
        }
    )
```

### 2. 时效性加权排序（Recency-Weighted Ranking）

**解答：** 针对同一主题，2024 年的方法论文档应当比 2019 年的文档排序更靠前。我们使用一个**衰减函数（Decay Function）**：

```python
def recency_boost(doc_date):
    age_days = (today - doc_date).days
    # 半衰期为 365 天
    return 0.5 ** (age_days / 365)

final_score = semantic_score * 0.7 + recency_boost(doc.date) * 0.3
```

这可以防止过时的实践做法淹没当前的最新指导规范。

### 3. 知识空白检测（Knowledge Gap Detection）

**解答：** 我们必须严格区分“没有找到相关内容”与“我在编造答案”：

```python
def generate_answer(query: str, retrieved_docs: list):
    if len(retrieved_docs) == 0 or max_relevance_score < 0.5:
        return {
            "answer": "I could not find relevant information in our knowledge base for this query.",
            "confidence": "low",
            "suggestion": "Try contacting the Automotive Practice lead directly."
        }
    
    # 基于检索到的内容生成答案
    answer = llm.generate(query, context=retrieved_docs)
    return {"answer": answer, "confidence": "high", "sources": [d.source for d in retrieved_docs]}
```

---

## 多数据源同步

```mermaid
flowchart LR
    subgraph Connectors["数据源连接器"]
        C1["SharePoint 连接器<br/>Graph API"]
        C2["Confluence 连接器<br/>REST API"]
        C3["文件共享连接器<br/>SMB/CIFS"]
    end

    subgraph Sync["同步策略"]
        C1 --> DELTA["增量同步（Delta Sync）<br/>Graph 变更令牌"]
        C2 --> CQL["CQL lastmodified 水位线<br/>或 Webhooks，外加全量扫描"]
        C3 --> HASH["基于哈希的<br/>变更检测"]
    end

    subgraph Queue["处理队列"]
        DELTA --> Q["消息队列"]
        CQL --> Q
        HASH --> Q
        Q --> WORKER["处理工作节点"]
    end
```

**关键洞察：** SharePoint 支持变更令牌（Microsoft Graph 增量查询）。Confluence 不支持该机制，因此需要基于已保存的水位线（Watermark）对 `lastmodified` 执行 CQL 轮询（或订阅 Webhooks），并定期运行全量扫描以捕获删除操作和权限变更。文件共享则需要进行哈希比对。这三类数据源最终都会汇入统一的处理队列。

---

## 处理冲突信息

不同文档之间可能存在相互冲突的指导意见。我们会将这些冲突显式呈现出来：

```python
def detect_conflicts(retrieved_docs):
    # 按主题分组
    topics = cluster_by_topic(retrieved_docs)
    
    for topic, docs in topics.items():
        if has_contradictions(docs):
            return {
                "warning": "Found conflicting guidance",
                "perspectives": [
                    {"source": d.source, "date": d.date, "view": summarize(d)}
                    for d in docs
                ],
                "recommendation": "Defer to most recent document or consult practice lead."
            }
```

---

## 成本分析

| 组件 | 月度成本 |
|------|----------|
| Embedding（200 万份文档 × 更新） | $500 |
| 向量数据库（Pinecone Enterprise） | $2,000 |
| LLM 生成（5 万次查询） | $3,000 |
| 同步基础设施（连接器） | $500 |
| **总计** | **$6,000/月** |

投资回报率（ROI）：顾问每周在检索信息上平均节省 2 小时。按 10,000 名顾问 × $100/小时 × 2 小时 × 4 周计算，每月可释放价值 $800 万的生产力，系统带来的收益是其成本的 1,300 倍以上。

---

## 面试追问环节

**问：如何处理包含混合权限的文档？**

答：我们在章节（Section）粒度上进行分块，每个章节都会继承其所有上级节点中最严格的权限。如果一份整体为“内部（internal）”级别的文档中含有一个“机密（confidential）”章节，该章节下的段落就会被标记为“机密”。

**问：如何处理实时协作文档（如 Google Docs、实时更新的 Confluence 页面）？**

答：我们设有一条独立的“实时文档”流水线，其同步频率更高（每 5 分钟同步一次，而静态文件为每天一次）。在最终定稿前，这些文档在检索结果中会被标记为“草稿（draft）”。

**问：如何防止系统成为未授权数据的“泄漏抽象（Leaky Abstraction）”？**

答：我们绝不会将未授权内容放入 LLM 上下文中，哪怕是为了回复“我无法向您展示该内容”也不允许。系统的表现必须完全如同这些未授权文档根本不存在一样。这能有效防止推断攻击（Inference Attack）——即用户通过试探性提问“你们是否有关于 X 的信息？”来套取机密项目是否存在的事实。

---

## 面试核心要点

1. **权限控制必须在检索阶段强制执行，而非生成阶段**：在 LLM 接触到内容之前完成过滤
2. **时效性加权可防止知识陈旧**：旧文档的相关性随时间衰减
3. **坦承知识空白，切忌产生幻觉**：结合置信度阈值与兜底提示信息
4. **多源同步具有高度复杂性**：不同的 API 需要采用不同的同步策略

---

*相关章节：[RAG 基础](../06-retrieval-systems/01-rag-fundamentals.md)、[多租户隔离](../12-security-and-access/02-access-control.md)*
