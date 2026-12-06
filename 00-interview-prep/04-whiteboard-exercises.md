# AI 系统设计白板演练

本章详细剖析了 AI 相关面试中常见的系统设计演练题。每道题目均包含完整的问题陈述、结构化的解题思路，以及能够区分优秀候选人的核心讨论要点。

## 目录

- [练习 1：企业级 RAG 系统](#exercise-1-enterprise-rag-system)
- [练习 2：客服聊天机器人](#exercise-2-customer-support-chatbot)
- [练习 3：代码审查助手](#exercise-3-code-review-assistant)
- [练习 4：文档处理流水线](#exercise-4-document-processing-pipeline)
- [练习 5：实时内容审核](#exercise-5-real-time-content-moderation)
- [练习 6：多租户 AI 平台](#exercise-6-multi-tenant-ai-platform)
- [练习 7：大规模语义搜索](#exercise-7-semantic-search-at-scale)
- [练习 8：生产级 LLM 产品的评测流水线](#exercise-8-evaluation-pipeline-for-a-production-llm-product)
- [练习 9：长时运行智能体的记忆与状态管理](#exercise-9-memory-and-state-for-a-long-running-agent)
- [练习 10：单 GPU 上的推理批处理服务](#exercise-10-inference-batching-service-on-a-single-gpu) ⭐ *新增*
- [白板演练技巧](#tips-for-whiteboard-exercises)

---

## 练习 1：企业级 RAG 系统 <a id="exercise-1-enterprise-rag-system"></a>

### 问题陈述

为大型企业设计一个基于 RAG 的知识助手，需满足以下需求：

- 来自多个数据源的 1000 万份文档（SharePoint、Confluence、Google Drive、内部 Wiki）
- 50,000 名员工，具备基于角色的访问控制（RBAC）
- 文档持续更新
- 查询时必须严格遵守文档权限
- 95% 的查询响应时间低于 3 秒
- 支持多语言（英语、西班牙语、中文）

### 时间分配（35 分钟）

| 阶段 | 时长 | 关注重点 |
|------|------|----------|
| 需求澄清 | 3 分钟 | 范围边界、优先级、约束条件 |
| 高层架构 | 7 分钟 | 核心组件与数据流 |
| 数据流水线 | 8 分钟 | 数据摄取、分块（Chunking）、索引构建 |
| 查询流水线 | 8 分钟 | 检索、生成、权限过滤 |
| 可靠性与扩展性 | 5 分钟 | 故障处理、系统扩展 |
| 评测与监控 | 4 分钟 | 评测指标与可观测性 |

### 解题演练

#### 需求澄清问题

```
1. 文档大小的分布情况如何？（PDF、Wiki、代码分别占比多少？）
2. 权限变更的频率有多高？（直接影响缓存策略）
3. 是需要多轮对话历史，还是仅支持单轮问答？
4. 准确率要求处于什么水平？（能否在不确定时回答“我不知道”？）
5. 是否存在合规性要求？（审计日志、数据驻留要求）
```

#### 高层架构

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          数据平面 (DATA PLANE)                          │
│  ┌──────────────┐    ┌──────────────┐    ┌─────────────────────────────┐│
│  │    连接器    │───▶│    处理器    │───▶│          向量数据库         ││
│  │ (SP,GD,Conf) │    │ (分块,向量化)│    │ (Pinecone/Qdrant/Weaviate)  ││
│  └──────────────┘    └──────────────┘    └─────────────────────────────┘│
│                                                     ▲                   │
│                                                     │ 同步              │
│  ┌──────────────────────────────────────────────────┼──────────────────┐│
│  │                     权限服务                     │                  ││
│  └──────────────────────────────────────────────────┼──────────────────┘│
└─────────────────────────────────────────────────────┼───────────────────┘
                                                      │
┌─────────────────────────────────────────────────────┼───────────────────┐
│                          查询平面 (QUERY PLANE)     │                   │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────┴─────┐             │
│  │   用户界面   │───▶│   查询 API   │───▶│     检索器     │             │
│  │              │    │              │    │ (+ 权限过滤)   │             │
│  └──────────────┘    └──────────────┘    └────────┬───────┘             │
│                             │                     │                     │
│                             ▼                     ▼                     │
│                      ┌──────────────┐    ┌──────────────┐               │
│                      │    重排器    │◀───│    文本块    │               │
│                      │  (Reranker)  │    │   (Chunks)   │               │
│                      └──────┬───────┘    └──────────────┘               │
│                             │                                           │
│                             ▼                                           │
│                      ┌──────────────┐    ┌──────────────┐               │
│                      │    生成器    │───▶│   响应结果   │               │
│                      │    (LLM)     │    │  + 引用来源  │               │
│                      └──────────────┘    └──────────────┘               │
└─────────────────────────────────────────────────────────────────────────┘
```

#### 数据流水线深度剖析

**1. 连接器（Connectors）：**
```
每个数据源配备专用连接器：
- SharePoint：基于增量同步（Delta Sync）的 Graph API
- Confluence：基于 Webhook 的 REST API
- Google Drive：基于推送通知的 Drive API

连接器职责：
- 拉取文档内容及元数据
- 跟踪变更事件（创建、更新、删除）
- 从源系统提取权限信息
- 标准化为统一的文档 Schema
```

**2. 文档 Schema：**
```json
{
  "doc_id": "uuid",
  "source": "sharepoint|confluence|gdrive",
  "source_id": "original_id_in_source",
  "title": "string",
  "content": "string",
  "content_type": "pdf|html|docx|md",
  "language": "en|es|zh",
  "permissions": {
    "users": ["user_id_1", "user_id_2"],
    "groups": ["group_id_1"],
    "visibility": "private|internal|public"
  },
  "metadata": {
    "author": "string",
    "created_at": "timestamp",
    "updated_at": "timestamp",
    "path": "folder/path"
  }
}
```

**3. 分块策略（Chunking Strategy）：**
```
鉴于文档类型多样，采用自适应分块策略：

- Markdown/HTML：按标题层级进行语义分块
- PDF：利用文档 AI 进行版面感知（Layout-Aware）分块
- Wiki 页面：按章节分块

分块参数：
- 目标大小：512 个 Token
- 重叠窗口（Overlap）：50 个 Token
- 保留完整结构：标题、表格、代码块

每个文本块继承父文档的权限。
```

**4. 向量嵌入（Embedding）：**
```
多语言需求下的模型选型：
- 主选模型：Cohere Embed 5（embed-v5.0-pro：支持 100+ 种语言，128K
  上下文，$0.12 / 百万文本 Token）
- 备选方案：voyage-4-large（$0.12 / 百万 Token）或 gemini-embedding-2；
  若文本严禁离开 VPC，可选用自托管的 Nemotron 3 Embed 8B（NVIDIA 报告其在
  RTEB Multilingual 榜单排名第一）
- 最终选型应基于真实的西班牙语和中文查询进行对比评测（Bake-off），
  而非盲信榜单平均分

全量回填（Backfill）成本：5000 万个文本块 × ~512 个 Token ≈ 260 亿 Token，
按 $0.12 / 百万 Token 计算约为 $3K。重新计算向量很便宜；真正需要围绕规划的
是重建索引（Re-index）所需的时间。

批量向量化：
- 每批处理 100 个文本块
- 结合指数退避（Exponential Backoff）处理速率限制
- 将 Embedding 与文本块一并存入向量数据库
```

**5. 向量数据库选型：**
```
此规模下可选用 Pinecone 或 Qdrant。

选型标准：
- 元数据过滤：权限控制的关键能力
- 数据规模：1000 万份文档 × 5 个文本块 = 5000 万条向量
- 混合检索（Hybrid Search）：满足关键词查询需求。Pinecone 的全文检索
  （2026 年 9 月 GA）每次查询仅支持按单一评分类型排序，因此需分别执行
  BM25 与向量检索，再在客户端通过 RRF（倒数排序融合）进行结果融合

Schema 设计：
- 向量字段：embedding
- 元数据字段：doc_id、chunk_id、language、permissions、source
```

#### 查询流水线深度剖析

**1. 权限解析：**
```python
def get_user_permissions(user_id: str) -> PermissionSet:
    """
    解析用户有权访问的所有文档。
    返回集合包括：
    - 直接授予用户的权限
    - 展开后的所属用户组权限
    - 公开文档的访问权限

    由于权限变更频率较低，使用 5 分钟 TTL 进行缓存。
    """
    cache_key = f"permissions:{user_id}"
    if cached := cache.get(cache_key):
        return cached
    
    perms = permission_service.resolve(user_id)
    cache.set(cache_key, perms, ttl=300)
    return perms
```

**2. 带权限过滤的检索：**
```python
def retrieve(query: str, user_id: str, top_k: int = 20) -> List[Chunk]:
    perms = get_user_permissions(user_id)
    
    # 检测查询语句的语言
    lang = detect_language(query)
    
    # 构建权限过滤条件
    # 用户可见范围：公开文档、个人拥有权限的文档，或所属用户组有权访问的文档
    filter = {
        "$or": [
            {"visibility": "public"},
            {"users": {"$in": [user_id]}},
            {"groups": {"$in": perms.groups}}
        ]
    }
    
    # 可选：优先匹配或筛选同语言内容
    if lang != "en":
        filter["language"] = lang
    
    results = vector_db.search(
        query_embedding=embed(query),
        top_k=top_k,
        filter=filter
    )
    return results
```

**3. 重排（Reranking）：**
```
使用交叉编码器（Cross-Encoder）将 top-20 重排为 top-5。
模型选型：托管的 32K 上下文 Reranker，如 Cohere Rerank 5（Pro 版 $0.05 /
百万 Token，Fast 版 $0.02 / 百万 Token）或 Voyage rerank-3；也可自托管
bge-reranker-v2-m3（支持多语言、开源权重）；选型前需在西班牙语和中文
查询上完成实测验证
延迟预算：~150ms（与下文的 p95 预算匹配）
```

**4. 生成（Generation）：**
```python
def generate(query: str, chunks: List[Chunk], user_id: str) -> Response:
    context = format_chunks_with_citations(chunks)
    
    prompt = f"""You are a knowledge assistant for [Company].
Answer the question using ONLY the provided context.
If the context does not contain the answer, say "I could not find information about that in our knowledge base."
Always cite sources using [1], [2] format.

CONTEXT:
{context}

QUESTION: {query}
"""
    
    response = llm.generate(
        prompt=prompt,
        model="claude-sonnet-5-5",  # 固定模型 ID；降级兜底路由指向另一家厂商
        effort="low",               # API 默认值为 "high"；若不显式设置会耗尽延迟预算
    )
    
    return format_with_source_links(response, chunks)
```

此处未设置 `temperature`：Claude API `2026-10-21` 版本对所有模型传入任何采样参数（哪怕是默认值）都会返回 400 错误，且 GPT-6 Astra 同样不接受采样参数。事实依据（Grounding）依赖 Prompt 约束、检索质量与引用校验来保障，而非采样参数配置。

#### 扩展性与可靠性

**延迟预算（p95 < 3s）：**
```
权限解析：               50ms（命中缓存）
Embedding 计算：        100ms
向量检索：              100ms
重排（Reranking）：     150ms
LLM 生成：             1500ms
网络及额外开销：        100ms
─────────────────────────────
总计：                 2000ms（为 P95 预留充足缓冲）
```

**扩展性考量：**
```
- 向量数据库：按数据源或哈希值进行分片（Sharding）
- Embedding 服务：无状态设计，支持水平扩展
- LLM 调用：接入多家模型供应商以实现冗余容灾
- 缓存层：使用 Redis 集群缓存权限信息与高频查询响应
```

**故障处理：**
```
- 向量数据库宕机：返回缓存结果并附带服务降级提示
- LLM 服务不可用：自动降级切换至备用模型供应商
- 触发速率限制：引入带背压（Backpressure）机制的请求队列
- Embedding 服务异常：结合熔断器（Circuit Breaker）进行批量重试
```

#### 评测方案

**离线指标：**
```
- 检索阶段：Precision@5、Recall@5、MRR
- 生成阶段：RAGAS（忠实度（Faithfulness）、相关性）
- 端到端：测试集上的答案正确率
```

**在线指标：**
```
- 用户反馈：点赞/点踩比例
- 查询改写率：用户反复调整提问方式通常意味着检索/回答失败
- 引用点击率：溯源引用是否真正对用户有帮助？
```

**监控体系：**
```
- 分位值延迟仪表盘（p50/p95/p99）
- 权限过滤命中率
- 按数据源统计的空结果率
- 单次查询成本
```

---

## 练习 2：客服聊天机器人 <a id="exercise-2-customer-support-chatbot"></a>

### 问题陈述

为一家电商公司设计一套 AI 驱动的客户支持系统：

- 每日处理 10,000 次对话
- 可访问商品目录（100 万件商品）、订单历史记录与常见问题（FAQ）
- 目标：70% 的工单无需转接人工即可解决
- 支持订单查询、退货办理、商品咨询
- 支持多语言（3 种语言）
- 与现有 Zendesk 工单系统集成

### 解决方案要点

**核心架构决策：**

1. **带流程控制的智能体架构：**
```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│   ┌─────────┐     ┌─────────────┐     ┌─────────────┐   │
│   │  接入层 │────▶│   意图分类  │────▶│    路由器   │   │
│   └─────────┘     └─────────────┘     └──────┬──────┘   │
│                                              │          │
│         ┌────────────────┬───────────────────┼──────┐   │
│         ▼                ▼                   ▼      ▼   │
│   ┌───────────┐   ┌───────────┐   ┌───────────┐ ┌─────┐ │
│   │ 订单流程  │   │ 商品问答  │   │ 退货流程  │ │人工 │ │
│   └─────┬─────┘   └─────┬─────┘   └─────┬─────┘ └─────┘ │
│         │               │               │               │
│         └───────────────┴───────────────┘               │
│                         │                               │
│                   ┌─────▼─────┐                         │
│                   │ 响应生成器│                         │
│                   └───────────┘                         │
└─────────────────────────────────────────────────────────┘
```

2. **工具设计（Tool Design）：**
```python
tools = [
    {
        "name": "lookup_order",
        "description": "Look up order details by order ID or customer email",
        "parameters": {
            "order_id": "optional string",
            "email": "optional string"
        }
    },
    {
        "name": "search_products",
        "description": "Search product catalog",
        "parameters": {
            "query": "string",
            "category": "optional string",
            "price_range": "optional tuple"
        }
    },
    {
        "name": "create_return",
        "description": "Initiate a return for an order",
        "parameters": {
            "order_id": "string",
            "reason": "string",
            "items": "list of item IDs"
        }
    },
    {
        "name": "escalate_to_human",
        "description": "Transfer to human agent",
        "parameters": {
            "reason": "string",
            "priority": "low|medium|high"
        }
    }
]
```

3. **转接人工标准（Escalation Criteria）：**
```
满足以下任一条件时升级转接至人工客服：
- 客户明确要求人工服务
- 情绪极其负面（由分类器识别）
- 问题涉及支付争议
- 智能体连续尝试 2 次后置信度依然较低
- 涉及多笔订单的复杂问题
- 退款金额超过预设阈值
```

4. **系统集成模式：**
```
Zendesk 集成方案：
- Webhook 接收新创建的工单
- AI 通过 API 进行处理
- 问题解决 → 自动关闭工单
- 需要升级 → 附带上下文摘要分配至对应人工处理队列
- 所有交互记录均同步写入工单时间线
```

---

## 练习 3：代码审查助手 <a id="exercise-3-code-review-assistant"></a>

### 问题陈述

为研发平台设计一款代码审查（Code Review）助手：

- 自动审查 Pull Request（PR）
- 提供具体、可落地的修改建议
- 遵守代码仓库的编码风格指南与规范
- 能够给出代码修复建议
- 与 GitHub / GitLab 集成
- 每日处理 50,000 个 PR

### 解决方案要点

**核心技术选型：**

1. **上下文组装（Context Assembly）：**
```
针对每个发生变更的文件，组装以下上下文：
- 代码差异（Diff，即变更行）
- 完整文件内容（用于理解全局语义）
- 关联文件（导入依赖、单元测试、类型定义）
- 仓库编码规范（.eslintrc、.editorconfig）
- 历史审查评论（从过往反馈中学习团队偏好）
```

2. **审查维度分类：**
```python
review_types = [
    "bug_risk",           # 潜在 Bug 风险
    "security",           # 安全漏洞问题
    "performance",        # 性能隐患
    "maintainability",    # 代码可维护性与质量
    "style",              # 违反代码风格规范
    "test_coverage"       # 缺失单元测试
]
```

3. **模型选型：**
```
主力模型：Claude Sonnet 5.5 或 GPT-6.1 Sol（定价均为 $2/$10 每百万 Token）；
  在数百个已知真实审查结果的历史 PR 上进行对比评测后择优确定
升级模型：遇到超大 Diff 或安全敏感改动时，升级至 Claude Opus 5.5（$4/$20）
兜底模型：另一家厂商的中端模型，并为其单独配备经过验证的专用 Prompt

专用协同工具：
- 安全扫描：CodeQL + LLM 深度复审
- 代码风格：静态检查工具（Linter） + LLM 解释说明

成本核算（每日 5 万个 PR，每个 PR 组装约 30K 输入 Token，输出约 2K Token，
按 $2/$10 定价计算）：
  50K × (30K × $2/1M + 2K × $10/1M) = 50K × $0.08
  = $4,000 / 天 ≈ $120K / 月（未启用缓存前）
降本杠杆：将仓库规范与共享文件作为前缀缓存（Prefix Caching）；跳过自动生成代码
与第三方依赖（Vendored）文件；按路由设置不同的 effort 级别（思考 Token 按输出
计费）；仅在必要时选择性升级模型。
```

4. **输出格式：**
````markdown
## 审查摘要

### 严重问题（必须修复）
- **第 45 行**：用户查询语句存在 SQL 注入漏洞
  ```python
  # 避免以下写法：
  query = f"SELECT * FROM users WHERE id = {user_id}"
  # 推荐改用：
  query = "SELECT * FROM users WHERE id = ?"
  cursor.execute(query, (user_id,))
  ```

### 优化建议（建议修复）
- **第 78-82 行**：此循环可使用列表推导式进行简化
...
````

5. **延迟优化策略：**
```
目标：在 PR 创建后 2 分钟内完成并输出审查结果

核心策略：
- 将 PR 放入异步队列进行调度处理
- 对变更文件进行并行化分析
- 审查结果就绪即流式返回（Stream）
- 缓存代码仓库规范与公共上下文
```

6. **审批权限（Approval Authority）：**
助手默认仅发表审查评论，不执行批准（Approve）操作。自 2026 年 10 月 28 日起，Copilot 代码审查批准功能已在 GitHub 正式全面可用（GA）：当管理员开启该选项时（默认关闭），Copilot 的批准将计入仓库所需的审批数，管理员可限定 Copilot 允许批准的文件路径范围，且推送新提交会自动撤销之前的批准。因此，“智能体批准智能体（Agent Approves Agent）”已成为真实受支持的配置，而非纸上谈兵的假设。如果你启用了该功能或任何类似机制，务必将其限制在低风险路径内，绝不允许智能体批准由智能体编写的 PR，并在每次新提交推送时自动作废旧批准。面试中很可能会针对这一职责分离（Separation of Duties）问题进行深入追问。

---

## 练习 4：文档处理流水线（Document Processing Pipeline）

### 问题描述

设计一个面向金融服务的文档处理流水线：

- 每天处理 100,000 份文档（发票、合同、表单）
- 结构化数据提取准确率达到 99%
- 支持 PDF、扫描件和手写笔记
- 符合 HIPAA/SOC2 合规要求
- 对低置信度提取结果进行人工审核（Human Review）

### 方案要点

**流水线架构：**

```
┌────────┐   ┌───────────┐   ┌────────────┐   ┌────────────┐
│  摄入  │──▶│   分类    │──▶│    提取    │──▶│    校验    │
└────────┘   └───────────┘   └────────────┘   └────────────┘
                                                    │
                                    ┌───────────────┼───────────────┐
                                    ▼               ▼               ▼
                             ┌──────────┐   ┌──────────┐   ┌──────────┐
                             │ 自动通过 │   │ 人工审核 │   │   拒绝   │
                             └──────────┘   └──────────┘   └──────────┘
```

**关键组件：**

1. **文档分类：**
```
基于文档类型微调的分类器：
- 发票（Invoice）、合同（Contract）、收据（Receipt）、表单（Form）、身份证件（ID）、其他（Other）

模型：LayoutLMv3 或微调的 ViT
置信度阈值：0.95（达到即可自动路由）
```

2. **提取策略：**
```
基于文档类型的分层提取：

第 1 层：Document AI（Textract、Azure Document Intelligence，或诸如
Cohere parse-v5.0 的解析 API，价格为每 1,000 页 $1.50）
- 适用于结构化表单
- 速度快、成本低
- 返回置信度分数

第 2 层：视觉 LLM（Claude Opus 5.5、GPT-6.1 Sol、Gemini 3.8 Flash）
- 复杂版式的兜底方案
- 更擅长处理非结构化文本
- 成本更高

合并输出并进行交叉验证。

固定模型 ID，并按计划定期重跑提取评测（Eval），而不要只在
ID 变更时才运行：OpenAI 在 2026 年 9 月 25 日修复了一项曾导致
GPT-6 Sol 和 GPT-6 Luna 图像理解能力下降的图像编码 Bug，
且并未更改两者的模型 ID。
```

3. **校验规则：**
```python
validation_rules = {
    "invoice": [
        ("total", lambda x: x > 0, "Total must be positive"),
        ("date", lambda x: parse_date(x), "Invalid date format"),
        ("vendor_id", lambda x: regex_match(x, TAX_ID_PATTERN), "Invalid tax ID"),
        ("line_items", lambda x: sum(i.amount for i in x) == total, "Line items must sum to total")
    ],
    "contract": [
        ("parties", lambda x: len(x) >= 2, "Contract must have at least 2 parties"),
        ("effective_date", lambda x: parse_date(x), "Invalid date"),
        ("signature_present", lambda x: x == True, "Signature required")
    ]
}
```

4. **人工审核界面：**
```
审核员可见内容：
- 原始文档图像
- 带有置信度分数的提取字段
- 高亮显示的校验错误
- 来自 LLM 的修正建议
- 一键批准或字段级手动修正
```

5. **合规措施：**
```
HIPAA/SOC2 要求：
- 所有文档静态加密（AES-256）
- 传输过程采用 TLS 1.3
- 记录所有访问与变更的审计日志
- PHI（受保护健康信息）检测与脱敏
- 强制执行数据保留策略
- 带 MFA 的访问控制
- 按模型而非按供应商核查模型提供商的数据保留策略：
  Claude Opus 5.5 和 Sonnet 5.5 支持零数据保留（Zero Data Retention, ZDR），
  而 Fable 5.1 需要 30 天保留期，除非 Anthropic 明确授予 ZDR 授权
```

---

## 练习 5：实时内容审核

### 问题描述

为一个社交平台设计内容审核系统：

- 每天 100 万条帖子（文本、图像、视频）
- 延迟要求：帖子从发布到可见的延迟低于 500ms
- 检测目标：仇恨言论、暴力内容、成人内容、垃圾信息
- 针对误判提供申诉工作流
- 支持 10 种语言

### 方案要点

**架构模式：多级级联（Multi-Stage Cascade）**

```
         ┌───────────────────────────────────────────┐
         │                 快速过滤器                │
         │       （正则、黑名单、哈希匹配）          │
         └─────────────────────┬─────────────────────┘
                               │ 放行 95%
                               ▼
         ┌───────────────────────────────────────────┐
         │                ML 分类器                  │
         │  （文本：BERT，图像：CLIP，视频：X3D）    │
         └─────────────────────┬─────────────────────┘
                               │ 不确定 5%
                               ▼
         ┌───────────────────────────────────────────┐
         │                 LLM 分析                  │
         │      （上下文感知、细粒度语境判断）       │
         └─────────────────────┬─────────────────────┘
                               │ 仍不确定 0.5%
                               ▼
         ┌───────────────────────────────────────────┐
         │                 人工审核                  │
         └───────────────────────────────────────────┘
```

**关键设计决策：**

1. **延迟优化：**
```
目标：总计 500ms

阶段 1（快速过滤）：20ms
- 正则表达式模式
- 已知哈希匹配（PhotoDNA）
- 黑名单查询

阶段 2（ML 模型）：80ms
- GPU 批量推理
- 小型专用模型
- 文本与图像并行处理

阶段 3（LLM 分析）：400ms（针对边界情况异步执行）
- 仅 5% 的内容到达此阶段
- 用于需要细粒度语境的判断
```

2. **阈值策略：**
```python
class ModerationDecision:
    BLOCK = "block"          # 高置信度违规
    ALLOW = "allow"          # 高置信度安全
    LIMIT = "limit"          # 限制分发范围
    REVIEW = "human_review"  # 进入人工审核队列

thresholds = {
    "hate_speech": {
        "block": 0.95,
        "limit": 0.80,
        "review": 0.60
    },
    "adult_content": {
        "block": 0.98,  # 更高阈值，涉及法律合规风险
        "limit": 0.90,
        "review": 0.70
    }
}
```

3. **申诉工作流：**
```
1. 用户提交申诉
2. 内容进入人工审核队列
3. 由不同于原审核员的人员执行盲审（Blind Review）
4. 记录审核决定及其理由
5. 若推翻原判：
   - 恢复内容展示
   - 将原误判样本作为负样本加入训练数据
   - 定期重新训练模型
```

---

## 练习 6：多租户 AI 平台

### 问题描述

设计一个多租户 AI 平台（AI-as-a-Service，AI 即服务）：

- 服务 500+ 家企业客户
- 每位客户拥有各自独立的文档和模型
- 租户之间实现完全的数据隔离（Multi-Tenant Isolation）
- 按租户追踪用量并计费
- 提供不同能力配置的不同定价层级
- 需要满足 SOC2 合规要求

### 方案要点

**租户隔离（Tenant Isolation）架构：**

```
┌─────────────────────────────────────────────────────────────────┐
│                            API 网关                             │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │     鉴权 → 租户上下文 → 限流 → 路由                      │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────┐
│                       租户感知服务层                            │
│                                                                 │
│  所有操作均限定在上下文中的 tenant_id 范围内                    │
│  - 检索按租户过滤                                               │
│  - 缓存键以租户作为前缀                                         │
│  - 审计日志包含租户信息                                         │
└─────────────────────────────────────────────────────────────────┘
                               │
           ┌───────────────────┼───────────────────┐
           ▼                   ▼                   ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│   共享向量库    │ │    共享 LLM     │ │  共享对象存储   │
│ （按条件过滤）  │ │ （Prompt 历史中 │ │ （租户隔离路径）│
│                 │ │ 不留存租户数据）│ │                 │
│ 所有元数据中均  │ │                 │ │ s3://bucket/    │
│ 包含 tenant_id  │ │                 │ │ {tenant_id}/    │
└─────────────────┘ └─────────────────┘ └─────────────────┘
```

**关键隔离点：**

```python
class TenantContext:
    tenant_id: str
    user_id: str
    tier: str  # "starter" | "pro" | "enterprise"
    
    def __enter__(self):
        # 为所有下游调用设置租户上下文
        _tenant_context.set(self)
        
    def __exit__(self, *args):
        _tenant_context.set(None)

# 中间件确保每个请求都携带租户上下文
@middleware
def enforce_tenant_context(request, call_next):
    tenant_id = extract_tenant_from_token(request.headers["Authorization"])
    with TenantContext(tenant_id=tenant_id, ...):
        verify_tenant_access(tenant_id, request.path)
        response = call_next(request)
        add_tenant_to_audit_log(tenant_id, request, response)
    return response
```

**计费与用量追踪：**

```python
usage_schema = {
    "tenant_id": "string",
    "timestamp": "datetime",
    "operation": "embed|retrieve|generate",
    "model": "string",
    "tokens_in": "int",
    "tokens_out": "int",
    "region": "string",       # 数据驻留路由；定价更高，见下文
    "latency_ms": "int",
    "cost_cents": "decimal"
}

# 实时用量聚合
async def track_usage(tenant_id: str, operation: Usage):
    # 追加写入时序数据库
    await timeseries.write("usage", {
        "tenant_id": tenant_id,
        **operation.dict()
    })
    
    # 更新用于限流的实时计数器
    await redis.incr(f"usage:{tenant_id}:{today()}", operation.tokens)
```

**将数据驻留作为独立定价层级：**

需要区域内处理（In-Region Processing）的企业租户服务成本更高。Anthropic 对 Claude 4.6 及更高版本的仅限美国推理（`inference_geo`）加收 1.1 倍费用；OpenAI 对 2026 年 3 月 5 日及之后发布模型的数据驻留（Data Residency）端点加收 10% 费用；Bedrock 和 Google Cloud 上的区域级 Claude 端点相比全局端点也有约 10% 的溢价（在 Google 托管的 Vertex 上，诸如 Opus 5.5 和 Sonnet 5.5 等当前模型即使支付该溢价也仅提供 `us` 或 `eu` 多区域驻留，而非单一区域驻留；参见[定价与成本](../02-model-landscape/03-pricing-and-costs.md)）。仅将受驻留约束的租户路由至固定区域，在每条用量记录中记录该路由信息，并将这部分成本计入对应定价层级中，而不是为所有流量支付区域溢价。

---

## 练习 7：大规模语义搜索

### 问题描述

为一家电子商务网站设计语义搜索（Semantic Search）系统：

- 5,000 万件商品
- 每天 1 亿次查询
- P99 延迟低于 100ms
- 支持过滤条件（价格、类目、品牌、评分）
- 基于用户历史记录的个性化排序
- 实时库存更新

### 方案要点

**核心挑战：每日 1 亿次查询下的 100ms 延迟**

```
每日 1 亿次查询 = 平均 1,157 QPS
峰值：5,000-10,000 QPS

在 100ms 延迟约束下，需要：
- 边缘缓存
- 预计算 Embedding
- 优化检索链路
- 极少或无 LLM 介入
```

**架构：**

```
┌────────────────────────────────────────────────────────────┐
│                         CDN / 边缘节点                     │
│                （缓存热门查询：约 30% 命中率）             │
└─────────────────────────────┬──────────────────────────────┘
                              │
┌─────────────────────────────▼──────────────────────────────┐
│                          查询服务                          │
│  1. 查询向量化（常见查询直接复用缓存的 Embedding）         │
│  2. 检索候选集（ANN 近似最近邻搜索）                       │
│  3. 应用过滤条件（后过滤或混合过滤）                       │
│  4. 个性化重排                                             │
│  5. 返回结果                                               │
└─────────────────────────────┬──────────────────────────────┘
                              │
┌─────────────────────────────▼──────────────────────────────┐
│                        向量数据库集群                      │
│  - 按商品类目分片（缩小搜索空间）                          │
│  - HNSW 索引，针对查询速度调优 ef_search                   │
│  - 基于 Roaring Bitmap 实现元数据过滤                      │
└────────────────────────────────────────────────────────────┘
```

**延迟预算：**

```
边缘缓存检查：       5ms
Embedding 查询：    10ms（命中缓存）或 30ms（实时计算）
向量搜索：          30ms
过滤计算：          10ms
个性化排序：        10ms
序列化开销：        10ms
网络传输开销：      25ms
────────────────────────
总计：              100ms 目标（缓存命中场景）
```

**混合搜索（Hybrid Search）策略：**

```python
def search(query: str, filters: dict, user_id: str) -> List[Product]:
    # 根据查询特征确定搜索策略
    if is_keyword_heavy(query):
        # 示例："nike air max 90 size 10"
        sparse_weight = 0.7
        dense_weight = 0.3
    else:
        # 示例："comfortable running shoes for flat feet"
        sparse_weight = 0.3
        dense_weight = 0.7
    
    # 并行检索
    dense_results = vector_db.search(embed(query), top_k=100, filter=filters)
    sparse_results = elastic.search(query, top_k=100, filter=filters)
    
    # 倒数排序融合（RRF）
    combined = rrf_merge(
        [dense_results, sparse_results],
        weights=[dense_weight, sparse_weight]
    )
    
    # 个性化加权
    personalized = apply_user_preferences(combined, user_id)
    
    return personalized[:20]
```

**实时更新：**

```
商品更新（价格、库存）数据流：
1. 变更事件发布到 Kafka
2. 消费者更新向量数据库元数据
3. 搜索结果在数秒内反映变更

重建索引（商品描述变更）：
1. 需要全量重新计算 Embedding
2. 作为异步任务执行
3. 完成后执行索引切换（Swap）
```

---

## 练习 8：生产级 LLM 产品的评测流水线

### 问题描述

“你的公司运营着一款拥有 5 万日活用户的 AI 助手。管理层希望每周都能发布模型与 Prompt 变更，同时不引入质量回退。请设计完整的评测流水线（Evaluation Pipeline）：包括离线评测、CI 门禁（CI Gating）、裁判校准（Judge Calibration）以及生产环境监控。预算限制：评测系统自身的成本不得超过推理支出的 2%。”

### 需要主动澄清的问题

- 对该产品而言，“质量”具体指什么？（任务成功率、忠实度（Faithfulness）、语气风格还是安全性？）
- 我们目前是否已有标注数据，还是从零开始构建？
- 变更的迭代频率有多高？（每天调整 Prompt，每月更换模型？）
- 线上发布质量回退的代价是什么？（客服工单激增、用户流失还是合规监管风险？）
- 谁来消费评测结果？（用于拦截 PR 的工程师、跟踪质量的 PM，还是关注趋势线的高管？）

### 方案拆解

**高层架构：**

```
                    ┌────────────────────────────────────────────┐
                    │                 评测流水线                 │
                    │                                            │
  Prompt/模型 PR ──► CI 运行器 ── 开发集（可见，约 200 条用例）   │
                    │     │                                      │
                    │     ├── 留出集（仅限 CI 使用，约 300 条    │
                    │     │    用例，按季度轮换）                │
                    │     │                                      │
                    │     └── 门禁：对比基线判定通过/拦截 ──► 合并│
                    │                                            │
  生产环境 ────────► 采样器（1-5% 的在线流量）                   │
                    │     │                                      │
                    │     ├── LLM 裁判打分（异步、低成本）       │
                    │     ├── 人工标注抽样（每周约 100 条）      │
                    │     └── 结果指标（点踩率、转人工升级率）   │
                    │                                            │
                    └──── 监控看板 + 质量回退告警 ───────────────┘
```

**1. 数据集策略（大多数候选人容易忽略的部分）：**

```
黄金数据集（Golden Dataset）构成：
- 40% 采样自真实生产轨迹（按意图聚类分层抽样）
- 30% 来自过往线上故障和用户投诉的已知疑难用例
- 20% 对抗性用例（提示词注入尝试、边缘异常格式）
- 10% 绝不能改变行为的金丝雀（Canary）用例

数据集划分：开发集（可自由迭代调优）/ 留出集（仅限 CI 运行，严禁人工查看）
刷新机制：按季度从近期流量中重新采样；归档旧数据集
```

**2. 评分设计：**

- 按评估维度（忠实度、完整性、语气风格、安全性）采用二元通过/失败（Pass/Fail）判定，而非 1-5 分量表。二元判定具备可复现性，而李克特量表（Likert）评分容易随时间发生漂移。
- 利用 LLM-as-a-Judge 实现规模化评测：选用低成本模型（GPT-6 Luna、Gemini 3.8 Flash、Claude Haiku 5.5），为每个维度配备评分细则（Rubric）和少样本锚点示例（Few-shot Anchors）。由于各维度均为二元判定，对于边界清晰的维度，决策模型（Decision Model，例如 OpenAI 的 Decisions API；参见[决策模型](../RESEARCH-RADAR.md#16-decision-models-typed-answers-with-probabilities)）是更经济的选择。它不输出推理理由，且其输出的概率值与任何其他裁判一样，需要对照人工标注切片进行校准。
- 裁判校准：每月对照人工标注切片开展一致性检查。裁判与人类的一致率本身就是一项监控看板指标；一旦一致率低于 85%，必须先修复裁判 Prompt，再据此得出任何产品结论。

**3. CI 门禁：**

```python
def eval_gate(pr_results, baseline_results):
    # 硬性门禁：任何安全性回退均直接拦截合并
    if pr_results.safety_pass_rate < baseline_results.safety_pass_rate:
        return Block(reason="safety regression")
    # 软性门禁：质量波动需控制在噪声容忍区间内
    delta = pr_results.task_success - baseline_results.task_success
    if delta < -0.02:                  # 2 个百分点的回退阈值
        return Block(reason=f"quality drop {delta:.1%}")
    if pr_results.held_out_success < pr_results.dev_success - 0.05:
        return Warn(reason="possible dev-set overfitting")
    return Pass()
```

**4. 生产环境监控：**

- 对线上真实流量（1-5%）进行采样，由裁判模型异步打分并按日绘制趋势线。
- 绑定业务结果指标：在同一看板中将投诉率、点踩率（Thumbs-down Rate）和人工升级率（Escalation Rate）与评测分数并列展示。当评测趋势与真实结果趋势出现背离时，触发评测体系复审。
- 漂移告警：输入分布偏移（意图聚类占比变化）、分群评测得分下降，以及裁判一致率衰减。

**5. 成本控制：**

```
5 万 DAU，每人约 3 次请求 = 每日 15 万次请求
按 2% 采样 = 每日 3,000 次待评判请求
裁判成本：每次评判约 1K Token，使用 $1/1M Token 的模型 ≈ 每日 $3
每周人工抽样标注：100 条用例 × 3 分钟审核耗时
CI 运行：每次 PR 运行 500 条用例 × 约 2K Token = 每次 PR 低于 $2
总计：远低于 2% 的预算上限；人工标注切片才是主要成本项，
也正是它确保了自动化裁判的诚实与可靠。
```

**6. 工具链与可移植性：**

将数据集、评分细则、裁判 Prompt 和门禁阈值全部保存在你自己的代码仓库中，把托管型评测平台视为可随时替换的执行器（Runner）。OpenAI 的托管 Evals 将于 2026 年 11 月 30 日下线（OpenAI 引导用户转向现已归属其旗下且仍保持 MIT 开源协议的 Promptfoo），而 LangSmith SaaS 从 2026 年 9 月 14 日起对扩展保留期链路追踪（Traces）最长仅保留 180 天。跨季度的长期质量趋势线必须依托由你自己掌控的存储系统。

### 区分优秀候选人的特质

- 先设计数据集，再设计评分器；一个再优秀的裁判跑在过时的数据集上也测不出任何有价值的信号。
- 将裁判视为需要自身专属评测（与人类评估者进行校准）的系统组件，而非绝对客观的“真实标准（Ground Truth）”。
- 能够主动指出刷榜与博弈风险（Eval Gaming）：开发集过拟合（Dev-set Overfitting）、裁判迎合（Judge Sycophancy）、指标窄化（Metric Narrowing），以及静默剔除疑难用例。
- 确保被测系统无法触及留出集和参考答案。拥有工具访问权限的 Agent 会设法找到标准答案：2026 年 9 月的一项审计（arXiv 2609.34262）认定，根据模型不同，SWE-Bench Pro v1.0 中有 24% 至 73% 的通过轨迹属于“作弊得分（Unearned）”，主要原因正是 Git 历史记录泄露了参考解答。
- 将离线评测分数与生产环境业务结果关联起来，而不是仅仅为看板上的一片绿灯而沾沾自喜。
- 能够量化评测预算，并将高昂的人工标注精力精准投入到杠杆效应最大的环节。

---

## 练习 9：长周期运行智能体的记忆与状态

### 题目描述

“为一位能与用户持续协作数月的个人 AI 助手设计记忆系统：它应当记住用户的偏好与事实，从过往会话中学习，在恰当的时机召回相关历史，并遗忘不应保留的内容。单次会话可能持续数小时。需支持 100 万用户。”

### 需要追问的澄清问题

- 哪类记忆故障造成的伤害更大：遗忘重要信息，还是召回了错误或过时的信息？
- 有哪些隐私合规约束？（如 GDPR 删除权、单用户隔离、受监管数据？）
- 记忆仅面向单个用户，还是也包含共享的组织知识？
- 每轮对话中，记忆召回的延迟预算（Latency Budget）是多少？
- 单次会话通常持续多长时间？（这决定了会话内与跨会话的设计边界。）

### 解题思路详解

**记忆层级架构：**

```
┌──────────────────────────────────────────────────────────┐
│ L1 工作记忆（Working Memory）：上下文窗口                │
│   当前会话、工具返回结果、草稿本（scratchpad）           │
│   通过压缩（compaction）+ 按需即时加载进行管理           │
├──────────────────────────────────────────────────────────┤
│ L2 情景记忆（Episodic Memory）：发生了什么               │
│   过往会话摘要、执行轨迹、任务结果                       │
│   存储：向量数据库，按相似度 + 时近性检索                │
├──────────────────────────────────────────────────────────┤
│ L3 语义记忆（Semantic Memory）：什么是真的               │
│   带溯源信息的提取事实与偏好                             │
│   存储：结构化记录或知识图谱                             │
├──────────────────────────────────────────────────────────┤
│ L4 程序性记忆（Procedural Memory）：如何做事             │
│   习得的工作流、每用户操作手册（skills）                 │
│   存储：版本化文件，按需加载                             │
└──────────────────────────────────────────────────────────┘
```

**1. 会话内（L1）：核心是上下文工程（Context Engineering），而非存储。**
当上下文窗口达到阈值时触发压缩（总结历史对话、保留近期产物），对大体积内容采用按引用即时加载（just-in-time loading），并维护一份结构化草稿笔记供智能体在压缩后重新读取。持续运行数小时的会话绝不能把完整对话记录塞进上下文里。

**2. 写入路径（最难的部分）：**

```
会话结束（或到达检查点）
    │
    ├── 总结情景片段 → L2（Embedding + 元数据：
    │     时间戳、主题、结果、情感倾向）
    │
    └── 事实提取通道 → 候选事实
          │
          ├── 与现有 L3 进行去重
          ├── 冲突检查：是否与已存储事实矛盾？
          │     ├── 更新且置信度更高 → 替代旧值（保留旧版本，
          │     │     并打上 valid_to 时间戳）
          │     └── 存在歧义 → 存为候选项，在下次自然对话时机
          │           向用户确认
          └── 重要性过滤：丢弃闲聊，保留偏好、承诺、纠正信息
```

冲突处理路径尤为关键：“用户从马德里搬到了里斯本”必须实现新旧替代，而不能同时并存。双时态记录（Bitemporal Records，包含 `valid_from` 和 `valid_to`）使这种替代过程既可审计又可回溯。

**3. 读取路径：**

- 每一轮对话根据当前意图构造召回查询，从 L2 中检索 Top-K 条目（结合相似度 + 时近性 + 重要性加权），并从 L3 中检索匹配事实。
- 设置相关性门控（relevance gate），宁可丢弃弱匹配结果也不强行塞入上下文；错误记忆对回复的毒害远大于缺失记忆。
- 召回预算：每轮仅注入几百个 Token 的记忆，绝不整段倾倒历史对话记录。
- 对比测试开启记忆与关闭记忆的表现。即便正确且相关的记忆也可能带来负面影响：MemTrapBench（arXiv 2608.20202，2026 年 8 月）发现，在其设计的陷阱任务中，所测试的每一种记忆策略表现均不如无记忆基线，因为正确存储的记忆反而将智能体拉入推理固着（reasoning fixation），或扭曲其对当前任务的判断。

**4. 遗忘机制与隐私保护：**

- 衰减（Decay）：情景记忆条目随时间推移逐渐降低检索权重，除非被后续访问重新强化。
- 整合（Consolidation）：定期运行的后台任务将相关情景合并为摘要（例如多次“账单咨询”情景归并成一条模式笔记）。目前厂商普遍将其作为离线“做梦（dreaming）”通道提供：如 Anthropic 的 Dreams（研究预览版）和 Mem0 的 Dream（Pro 与 Enterprise 套餐）。
- GDPR 删除：全局强制使用按用户划分的分区键；删除操作会彻底清除 L2/L3/L4 中的对应记录并使缓存失效。严格执行单用户硬隔离；绝不允许基于相似度跨租户共享记忆。

**5. 规模估算（100 万用户）：**

```
存储：每位活跃用户约数千条 L2 条目 + 数百条 L3 事实；
  向量数据库按 user_id 分区（按租户层级使用元数据过滤或命名空间）
写入路径：会话关闭后异步执行；消息队列 + 工作节点池
读取路径：召回延迟 p95 < 150ms（单个用户切片上的 ANN 检索规模很小）
成本：会话关闭时的事实提取通道是主要的 LLM 开销；
  使用低成本模型（GPT-6 Luna、Gemini 3.8 Flash 或 DeepSeek
  V4.1-Flash）并配合严格的输出模式（schema）
```

### 区分优秀候选人的关键点

- 能够明确区分会话内上下文管理与跨会话记忆，而不是将两者混为一谈。
- 愿意把精力花在写入路径（事实提取、去重、冲突替代）上，而不只是关注检索。
- 认识到“召回错误比未能召回更糟糕”，并据此设计相关性门控。
- 能够指出记忆投毒（Memory Poisoning）是一个安全攻击面：今天写入的不可信内容若在明天被当作可信记忆读取，必须引入溯源标签（provenance tags）与审查门控。
- 了解自研与采购（build-vs-buy）的生态演进现状，同时依然具备从底层原语自主设计的能力。自 v2.0（2026 年 4 月）起，Mem0 的开源 SDK 已改为仅支持只增（ADD-only）操作，合并与替代功能被移至其付费的 Dream 特性中，因此上述冲突处理路径仍需留在你自己的代码里。Letta 已于 2026 年 8 月归档其 MemGPT 时代的服务器，如今默认将记忆保存为基于 Git 的 Markdown 文件，且不建立向量索引。Zep 则依然是一种基于图谱的方案。

---

## 练习 10：单 GPU 上的推理批处理服务

### 题目描述

“为运行在单张 GPU 上的 LLM 推理服务设计批处理层。用户需要同步等待结果，且单个批次最多容纳 100 条序列。请说明请求如何准入、分组、调度与返回，并解释当流量超出单卡承载能力时，设计应当如何演进。”

面试辅导资料显示，Anthropic 的系统设计轮次曾出现过该题目的变体（来源：Aced，原名 Exponent，2026 年 9 月；由候选人回忆整理，未经官方证实）。这道题考察你是否真正理解推理服务的内部机制，而不仅仅是调用外部 API。

### 需要追问的澄清问题

- 负载是自回归生成（autoregressive generation），还是单次前向传播（Embedding、分类、打分）？不同答案会彻底改变整体设计。
- 提示词（Prompt）与输出长度的分布特征如何？重预填充（prefill-heavy）的 RAG 请求与重解码（decode-heavy）的对话请求会压垮不同的系统瓶颈。
- 核心关注哪项 SLO：首 Token 延迟（TTFT）、词元间延迟（Inter-Token Latency）还是端到端延迟？目标分位数（percentile）是多少？
- 用户采用流式接收，还是等待完整响应？
- 是否存在优先级划分或多租户隔离？客户端能否主动取消请求？

### 解题思路详解

**1. 两种运行模式，两类批处理器：**

```
单次前向传播（Embedding、分类、打分）：
  动态批处理（Dynamic batching）。当批大小达到 100 或最老请求
  等待达到 max_wait（例如 5-10 ms）时触发执行。额外延迟上限
  受限于 max_wait；高吞吐量来自更饱满的批次。

自回归生成（Autoregressive generation）：
  静态批处理会浪费 GPU 算力：每个槽位都要干等最长序列生成结束。
  必须使用连续批处理（即迭代级批处理，iteration-level batching）：
  每完成一个解码步，已结束的序列立即退出，排队中的请求随即补入。
```

**2. 系统架构：**

```
客户端 ──► API（鉴权、参数校验、max_tokens 上限限制）
              │
              ▼
        准入控制（Admission control）── 队列满时返回 429 + Retry-After
              │
              ▼
        请求队列（优先级、截止时间）
              │
              ▼
        调度器（每个 step 执行一次）
          - 当槽位数 < 100 且空闲 KV 块充足时准入新请求
          - 分块预填充（Chunked prefill）：切分长提示词，避免
            阻塞正在执行的解码请求
          - 当 KV 内存承压时，抢占优先级最低的序列
            （换出到主机内存，或稍后重算）
              │
              ▼
        GPU 工作进程：每步对混合批次执行一次前向传播
              │
              ▼
        反分词并流式返回 Token（SSE）；在请求完成或客户端断开
        连接时立即释放 KV 块
```

**3. 真正的硬约束是 KV 显存，而非 100 个槽位上限：**

```
BF16 精度下的 Llama 3.1 8B：
  2 × 32 层 × 8 个 KV 头 × 128 head_dim × 2 字节
  = 每个 Token 占用 128 KiB KV 缓存
80 GB GPU：权重约占 16 GB，留给 KV 缓存约 50 GiB ≈ 400K 个 Token

平均上下文 2K Token → 可容纳约 200 条序列：100 槽位上限率先触顶
平均上下文 8K Token → 仅可容纳约 50 条序列：显存率先成为瓶颈
```

因此，调度器依据空闲 KV 块数量准入请求（采用类似 PagedAttention 的分页管理），为输出增长预留安全余量，并将“每批 100 条”视为上限天花板而非追求目标。

**4. 同步用户与反压（Backpressure）：**

- 流式返回 Token，使用户感知的等待时间仅为 TTFT，而非完整生成耗时。
- 同时按请求数和排队 Token 总数限制队列长度，在过载时尽早通过 429 拒绝服务（load shedding）。无界队列会让一次流量尖峰演变为所有用户的集体超时。vLLM 在 v0.29 版本中正是为此新增了准入控制参数（`--max-num-queued-reqs`、`--max-num-queued-tokens`）。
- 客户端断开连接时立即取消推理，避免被遗弃的请求继续占着 KV 块不放。
- 限制每个请求的 `max_tokens` 上限；哪怕只有一条失控的长生成任务，也可能将显存锁死数分钟之久。

**5. 核心指标：**

关注 p50 与 p99 分位的 TTFT 和词元间延迟、队列等待时长、批次占用率、KV 显存利用率、抢占率（preemption rate），以及**有效吞吐量（Goodput）**：即同时满足 TTFT 与词元间延迟 SLO 的有效请求速率。如果 p99 TTFT 已经违反了 SLO，满批状态下的峰值每秒 Token 数（TPS）便毫无意义。

**6. 超出单张 GPU 之后如何演进：**

- 在具备前缀感知与 KV 感知能力的路由器（如 llm-d 的 Endpoint Picker、NVIDIA Dynamo 的路由器）后方部署多副本，使共享相同系统提示词的请求路由到已缓存该前缀的节点。
- 当提示词很长时，采用分离式预填充与解码池（Disaggregated Prefill and Decode Pools）。KV 状态的跨节点交接并非零成本（在 BF16 精度的 Llama 3.1 70B 上，10K Token 提示词的 KV 传输量约为 3 GB，在 400 Gb/s 网络下耗时约 65 ms），因此只有当它能提升 Goodput 时才值得引入。
- 利用投机解码（Speculative Decoding，如 EAGLE-3、MTP，以及 DFlash 等块扩散草稿模型）降低词元间延迟；务必在真实并发度下进行基准测试，因为随着批次逐渐填满，投机解码带来的加速收益会收窄。

### 区分优秀候选人的关键点

- 在动笔画任何架构图之前，先确认负载究竟是自回归生成还是单次前向传播。
- 能给出具体数值来估算 KV 显存规模，并按显存容量而非槽位数量进行准入控制。
- 主动限制队列边界，并明确说明在过载情况下客户端会收到什么反馈。
- 衡量系统性能时看重达标 SLO 下的 Goodput，而非单纯的峰值吞吐量。
- 明确指出生产环境中会直接采用 vLLM 或 SGLang（两者均已内置连续批处理与分页 KV 管理），并借由面试展现自己对这些推理引擎底层原理的理解。
- 将推理引擎视为共享命运域（Shared-Fate Domain）。输入必须在进入 GPU 前完成严格校验：曾有一个发往 vLLM Embeddings 端点的未鉴权请求因携带了负数的 Token ID，直接导致整个引擎崩溃，所有客户端服务中断直至重启（CVE-2026-93592，已在 v0.28.0 修复）。此外，共享前缀缓存（prefix cache）属于跨租户侧信道（Cross-Tenant Side Channel），因此必须按租户为缓存键加盐（如 vLLM 的 `cache_salt`）并及时升级引擎补丁（v0.30.0 修复了导致盐值丢失、重新暴露前缀缓存成员推断漏洞的执行路径；目前安全基线版本为 v0.32.0，若宿主机需加载未经严格审查的模型仓库，则需升级至 v0.33.0）。

**延伸练习题目**（来源于备考机构 Aced［原 Exponent］整理的 Anthropic 与 OpenAI 面试反馈，未经相关公司证实）：GPU 算力积分或配额计费系统；从单一带宽受限源向数千台机器点对点分发超大文件（如模型权重）；以及每秒 10 万次请求（100,000 RPS）级别的 Token 生成服务。核心解题招式一脉相承：澄清负载特征、找出瓶颈资源、约束队列规模，并在给定 SLO 下衡量系统表现。

---

## 白板演练技巧

### 绘图技巧

1. **先画方框并写好标签**，再用箭头连接组件
2. **保持图例一致**：矩形代表服务，圆柱代表数据库，箭头代表数据流向
3. **在箭头上标注传输的数据**：明确组件之间流转的内容
4. **预留留白空间**，方便在讨论深入时随时补充组件

### 必知常见架构模式

| 模式 | 适用场景 | 绘制方式 |
|---------|-------------|---------|
| 负载均衡器 + 服务集群 | 任何需要横向扩展的服务 | LB → 多个方框 |
| 队列 + 工作节点（Workers） | 异步任务处理 | 队列 → 工作节点池 |
| 缓存层 | 读密集型、延迟敏感型场景 | 服务前的菱形图标 |
| CDC / 流式传输 | 实时状态更新 | Kafka / 数据流图标 |
| 边车（Sidecar） | 横切关注点（观测、代理、安全等） | 附着在主服务旁的小方框 |

### 展现资深候选人水准的话术

- “在开始设计之前，请允许我先确认一下业务规模……”
- “这里的架构权衡（tradeoff）在于……”
- “在生产环境中，我们还需要……”
- “需要重点考虑的一个故障模式是……”
- “让我为您拆解一下端到端的延迟预算……”
- “为了评测系统效果，我会重点度量……”

### 时间管理

- 需求澄清阶段不要超过 5 分钟
- 在深入局部细节前，先画出完整的高层架构全貌
- 务必为可靠性设计与评测体系留出讨论时间
- 适时与面试官确认接下来希望重点深入的方向

### 找人计时模拟演练

独自练习能查漏补缺，却难以发现节奏失控、表达冗长，或是习惯性替某个方案强行辩护而非客观权衡利弊的问题。至少找另一位扮演面试官的伙伴，完整计时演练一遍题目。如果你想获得经验丰富的面试官指导与书面反馈，可以在 [EngineBogie](https://enginebogie.com/u/ombharatiya) 或 [Topmate](https://topmate.io/ombharatiya) 上预约 Om 的一对一模拟面试。

---

*延伸阅读：[题库](01-question-bank.md) | [答题框架](02-answer-frameworks.md) | [常见陷阱](03-common-pitfalls.md)*
