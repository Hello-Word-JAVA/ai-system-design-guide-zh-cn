# 案例研究：多租户 AI SaaS 平台

## 问题描述

一家 B2B 初创公司正在构建一个**AI 驱动的文档分析平台**，每位客户都会上传自己的合同，并由 AI 针对合同内容回答问题。客户群体中包含彼此存在竞争关系的企业，他们绝不能看到彼此的数据。

**面试中给出的约束条件：**
- 500 家企业客户，每家拥有 10,000-100,000 份文档
- 绝对的数据隔离（Data Isolation）：客户 A 的数据绝不能泄露给客户 B
- 共享基础设施以实现成本效益
- 合规要求：SOC 2 Type II、GDPR
- 查询延迟低于 2 秒

---

## 面试问题

> “设计一个多租户 RAG 系统，使可口可乐和百事可乐都能成为客户，且跨租户数据泄露的风险为零。”

---

## 解决方案架构

```mermaid
flowchart TB
    subgraph Gateway["API 网关层"]
        REQ["用户请求"] --> AUTH["认证服务"]
        AUTH --> TENANT_ID["提取租户 ID"]
        TENANT_ID --> VALIDATE["校验租户访问权限"]
    end

    subgraph Isolation["租户隔离层"]
        VALIDATE --> ROUTER{"隔离策略"}
        ROUTER -->|"小型租户"| SHARED[("共享向量数据库<br/>命名空间隔离")]
        ROUTER -->|"大型租户"| DEDICATED[("独立 Pod<br/>物理隔离")]
    end

    subgraph Query["查询执行层"]
        SHARED --> FILTER["租户过滤<br/>WHERE tenant_id = X"]
        DEDICATED --> DIRECT["直接查询"]
        FILTER --> LLM["带租户上下文的 LLM"]
        DIRECT --> LLM
    end

    subgraph Audit["审计层"]
        LLM --> RESPONSE["响应"]
        LLM --> LOG[("审计日志<br/>不可变")]
    end
```

---

## 关键设计决策

### 1. 混合隔离：命名空间 vs 物理隔离

**解答：** 纯物理隔离（每个租户一个独立数据库）成本高昂；纯命名空间隔离（共享数据库配合 tenant_id 过滤）一旦过滤逻辑出现 Bug 就有数据泄露风险。因此我们采用**分层隔离方案**：

| 层级 | 租户规模 | 隔离方式 | 原因 |
|------|----------|----------|------|
| 标准版（Standard） | <50K 文档 | 共享 Qdrant 中的命名空间（Namespace） | 成本效益高 |
| 高级版（Premium） | 50K-500K 文档 | 独立 Qdrant 集合（Collection） | 性能隔离 |
| 企业版（Enterprise） | >500K 文档 | 独立 Qdrant Pod，或部署在客户自有云中的数据平面 | 物理隔离 + 监管合规 |

在共享层级中有两个细节至关重要。关键词检索是基于语料库统计信息进行打分的，因此在共享集合中，一个租户的文档会偏移另一个租户的 BM25 排序；Qdrant 1.19 为稀疏检索与 BM25 检索新增了按租户隔离的 IDF 统计信息，正是为了解决这一问题。此外，客户自有云（BYOC）选项如今已成为标准化产品而非定制项目：Pinecone 的 BYOC 已于 2026 年 9 月 23 日在 AWS、Google Cloud 和 Azure 上正式全面可用（GA），向量、文档以及请求载荷均保留在客户自己的账户内。

命名空间隔离不仅会在遗漏过滤条件时失效（Fail Open），编码 Bug 同样会导致越权访问：LangGraph 的 Postgres 和 SQLite 存储曾允许带点号的标签别名为另一个租户的命名空间（CVE-2026-115883，2026 年 10 月 21 日；具体机制与修复版本参见 [LangGraph 编排](../09-frameworks-and-tools/02-langgraph-orchestration.md#persistence-and-checkpointing)）。租户分段必须从已认证的身份凭证中推导，绝不能使用调用方传入的字符串，并在底层始终保留行级安全（RLS）。

### 2. 数据隔离的纵深防御（Defense in Depth）

**解答：** 我们从不信任单一防护层。我们的多租户隔离（Multi-Tenant Isolation）技术栈如下：

1. **API 网关**：从 JWT 中校验 tenant_id，拒绝跨租户请求
2. **数据库层**：通过行级安全（Row-Level Security, RLS）在数据库层面强制执行 tenant_id 过滤
3. **应用层**：ORM 封装自动注入租户过滤条件
4. **LLM 层**：System Prompt 明确声明“你仅针对租户 X 进行回答”。这仅用于限定回答语境，并非安全控制手段，数据隔离绝不能依赖它
5. **输出层**：生成后过滤器扫描输出中是否包含任何不属于当前租户的文档 ID
6. **推理层**：如果你自托管模型，前缀缓存（Prefix Cache）属于共享状态。vLLM 通过按请求传入的 `cache_salt` 隔离租户，但在 2026 年 9 月，一条丢弃该盐值的代码路径在 0.30.0 之前的版本中重新引发了跨租户前缀缓存成员推断攻击（Membership Oracle，漏洞编号 GHSA-935w-9g4m-p28p）。请锁定 vLLM >= 0.32.0（当前安全基线版本），并对暴露的每个端点测试该盐值是否生效。缓存隔离细节参见 [访问控制](../12-security-and-access/02-access-control.md)
7. **模型提供商账户层**：所有租户的流量都通过你的同一个组织账号发送给模型供应商，因此一个滥用服务的租户就可能导致全部 500 个租户被限流或封禁。自 2026 年 10 月 20 日起，Anthropic 允许平台方为每位终端客户注册画像（`POST /v1/user_profiles`），并在每次请求中附带画像 ID（通过 `anthropic-user-profile-id` 请求头，或在 Bedrock 上使用请求体字段 `user_profile_id`），从而将安全限制或封禁精确隔离到该客户而非波及整个组织；Anthropic 文档明确警告，若不使用该机制，单个终端客户就可能触发对整个组织的风控处罚。应在网关层为每个租户绑定独立画像，并订阅组织级 Webhook（测试版，需申请开通）以在限制开启或解除时触发告警。需注意，画像仅在 Anthropic 自营平台（Claude API、AWS 上的 Claude Platform、Anthropic 托管的 Foundry 以及 Google Cloud 上由 Anthropic 托管的 Claude）上创建，在 Bedrock 与 Google 托管的 Vertex 上仅执行格式校验

### 3. 为什么不给每个租户分配一个向量数据库？

**解答：** 500 个租户 × 每个托管实例 $100/月 = 仅数据库一项就高达 $50K/月。通过对 80% 的租户采用命名空间隔离，我们将该成本降至 $8K/月。其余 20% 使用专属基础设施的租户则支付高级版或企业版价格。

---

## 数据摄取流水线

```mermaid
flowchart LR
    subgraph Upload["文档上传"]
        DOC["客户文档"] --> VALIDATE["校验格式"]
        VALIDATE --> TAG["标记租户 ID"]
    end

    subgraph Process["处理流水线"]
        TAG --> PARSE["解析文档"]
        PARSE --> CHUNK["分块 + 向量化 (Chunk + Embed)"]
        CHUNK --> ENCRYPT["加密元数据"]
    end

    subgraph Store["存储"]
        ENCRYPT --> VECTOR[("向量数据库")]
        ENCRYPT --> BLOB[("对象存储")]
        ENCRYPT --> AUDIT[("审计日志")]
    end
```

**关键原则：** tenant_id 在**尽可能早的节点**（上传校验阶段）即被绑定，并随文档贯穿后续每一个处理阶段，而不是在后期再推导或回查。

---

## 满足合规要求

### SOC 2 Type II

| 控制项 | 实现方式 |
|--------|----------|
| 访问日志 | 每次查询均记录 tenant_id、user_id 与时间戳 |
| 静态加密 | 对象存储采用 AES-256，向量数据库采用数据库原生加密 |
| 传输加密 | 全链路强制使用 TLS 1.3 |
| 访问审计 | 基于审计日志自动生成季度审计报告 |

### GDPR 被遗忘权（删除权）

```python
async def delete_tenant_data(tenant_id: str):
    # 1. 从向量数据库中删除
    await vector_db.delete(filter={"tenant_id": tenant_id})
    
    # 2. 从对象存储中删除
    await blob_storage.delete_prefix(f"tenants/{tenant_id}/")
    
    # 3. 匿名化审计日志（因合规要求不可直接删除）
    await audit_log.anonymize(tenant_id=tenant_id)
    
    # 4. 生成删除证明
    return generate_deletion_certificate(tenant_id)
```

### 数据驻留（Data Residency）

欧盟租户通常会在合同中要求区域内处理，而模型供应商如今普遍将其作为独立计费项，按每 Token 约 +10% 加价：Bedrock 与 Google Cloud 上的区域级 Claude 端点、OpenAI 的数据驻留端点以及 Mistral 的欧盟推理服务均包含大致相同幅度的溢价，Anthropic 的仅限美国（US-only）`inference_geo` 配置则按 1.1 倍计费。务必核实“区域级（regional）”在不同模型和平台上的具体含义：在 Google 托管的 Vertex 上，单区域端点仅支持 Claude Sonnet 4.6 及更早版本，因此 Opus 5.5、Sonnet 5.5、Haiku 5.5 和 Fable 5.1 必须使用全局端点或 `us` / `eu` 多区域端点（地理区域级驻留，而非单一区域），其价格同样比全局端点高出 10%，且该平台上的预置吞吐量（Provisioned Throughput）仍要求使用单区域端点。应在网关层按租户固定地理区域，并将该溢价计入有此需求的套餐层级，而不是为所有租户的流量统一支付 10% 的额外费用。

---

## 成本分析（500 个租户）

| 组件 | 月度成本 |
|------|----------|
| 共享向量数据库（Qdrant Cloud） | $2,500 |
| 独立 Pod（20 家企业级租户） | $4,000 |
| LLM 成本（资源池共享；默认使用 GPT-6 Luna，复杂问题路由至 $2 / $10 档位模型；随调用量浮动） | $8,000 |
| 对象存储（S3） | $1,500 |
| 审计日志（CloudWatch） | $500 |
| **总计** | **$16,500/月** |
| **单租户平均成本** | **$33/月** |

---

## 面试追问环节

**问：如果 ORM 中出现 Bug 绕过了租户过滤条件怎么办？**

答：依靠纵深防御。即使 ORM 失效，数据库依然会强制执行行级安全（RLS）。查询 `SELECT * FROM documents` 在数据库内部会自动改写为 `SELECT * FROM documents WHERE tenant_id = current_tenant()`。这一约束在 Postgres 层面强制生效，而非依赖应用层。

**问：如果租户要求导出其全部数据，如何处理？**

答：我们提供数据可移植性 API（Data Portability API），以流式方式导出所有文档及其 Embedding 和元数据。导出操作由管理员触发，完整记录在审计追踪中，并直接投递至客户自控的 S3 存储桶（而非存放在我们的基础设施上）。

**问：如果 LLM 从预训练数据中产生幻觉，恰好输出了与竞争对手机密信息吻合的内容怎么办？**

答：这是一个真实存在的风险。我们通过以下方式缓解：（1）严格采用基于检索的生成（Retrieval-Grounded Generation，即没有检索到相关文档时 LLM 禁止作答）。（2）对输出进行过滤，剔除任何无法溯源至该租户已上传文档的内容。（3）提供“私有模型”层级，仅基于该租户的数据微调专属模型。构建该层级应基于开源权重模型（在共享基座模型上为每个租户挂载一个 LoRA 适配器）或云厂商的微调服务，而不要依赖 OpenAI 的自助微调服务——该服务将于 2027 年 1 月 6 日起停止接收新任务。

**问：有客户询问他们的用户是否可以使用自己的 ChatGPT 订阅方案来支付 AI 用量。你们是否支持？**

答：OpenAI 于 2026 年 9 月 29 日的 DevDay 上发布了“Sign in with ChatGPT”，作为面向选定合作伙伴的有限试用功能：它采用 OAuth 2.0（配合 PKCE）与 OpenID Connect，并提供一个可选权限范围（Scope），允许符合条件的 ChatGPT Plus 和 Pro 用户使用自己的订阅额度执行符合要求的 Responses API 请求。官方文档将该权限范围主要面向开源应用和特定私有客户端开放，因此托管型 SaaS 平台必须单独申请。虽然这种方式能将推理成本从我们的账面上剥离，但对于当前这款产品，我不会将其设为默认选项：租户的合同数据将在个人用户的 ChatGPT 协议关系下被处理，脱离租户管理员的管控；速率限制也会变成按个人订阅方案计算而非按租户统一配额；且此类请求会被绑定到单一供应商的模型上。即便最终提供该能力，也必须按租户维度配置、默认关闭、仅由租户管理员手动开启，并像其他模型路由一样纳入完整审计日志。

---

## 面试核心要点

1. **多租户的核心在于分层防护**：绝不能依赖单一的隔离机制
2. **分层隔离平衡成本与安全性**：并非所有租户都需要独立基础设施
3. **租户 ID 必须不可变且尽早绑定**：在上传时打标，而非查询时再关联
4. **合规是架构设计问题**：从第一天起就要围绕审计、删除权与数据可移植性进行设计
5. **共享推理即共享状态**：除非按租户进行分区隔离，否则前缀缓存（Prefix Cache）和排序统计信息都会在租户之间发生信息泄露

---

*相关章节：[LLM 安全](../12-security-and-access/01-llm-security.md)、[访问控制与多租户隔离](../12-security-and-access/02-access-control.md)*
