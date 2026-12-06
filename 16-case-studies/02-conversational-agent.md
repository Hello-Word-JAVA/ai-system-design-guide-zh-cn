# 案例研究：客户支持对话式 Agent

本案例研究将完整梳理如何为一家 B2B SaaS 企业设计生产级客户支持（Customer Support）Agent。

## 目录

- [问题描述](#problem-statement)
- [需求分析](#requirements-analysis)
- [架构设计](#architecture-design)
- [核心组件深度剖析](#component-deep-dives)
- [可靠性模式](#reliability-patterns)
- [评测与监控](#evaluation-and-monitoring)
- [成本分析](#cost-analysis)
- [经验教训](#lessons-learned)
- [面试演练](#interview-walkthrough)

---

## 问题描述 <a id="problem-statement"></a>

**公司背景：** 拥有 5 万家企业客户的 B2B SaaS 平台

**当前现状：**
- 每月 50 万份支持工单
- 平均响应时间：4 小时
- 客户满意度（CSAT）：72%
- 支持团队规模：100 名人工坐席

**业务目标：**
- 将常见问题的响应时间缩短至 5 分钟以内
- 将 CSAT 提升至 85% 以上
- 在无需人工介入的情况下处理 60% 的工单
- 保持升级至人工处理工单的服务质量

---

## 需求分析 <a id="requirements-analysis"></a>

### 功能性需求

| 需求项 | 描述 | 优先级 |
|---|---|---|
| 查询理解 | 识别意图分类（Intent Classification）、提取实体 | P0 |
| 知识检索 | 检索产品文档、FAQ 及历史工单 | P0 |
| 账户上下文 | 获取用户的订阅状态与历史记录 | P0 |
| 响应生成 | 生成自然、准确且有帮助的回复 | P0 |
| 对话记忆 | 维护多轮对话上下文 | P0 |
| 动作执行 | 创建工单、触发工作流 | P1 |
| 人工升级（Human Escalation） | 必要时携带完整上下文转交人工坐席 | P0 |
| 账单咨询 | 处理敏感财务数据 | P1 |

### 非功能性需求

| 需求项 | 目标 | 设计依据 |
|---|---|---|
| 延迟（TTFT） | < 1s | 用户对即时对话的响应预期 |
| 延迟（完整响应） | < 5s | 保持用户交互参与度 |
| 可用性 | 99.9% | 核心业务关键链路 |
| 准确率 | > 95% | 维护客户信任 |
| 升级率 | < 40% | 控制服务成本与效率 |
| CSAT | > 85% | 核心业务目标 |

### 安全性需求

- 日志中不得包含个人身份信息（PII）
- 租户隔离（Tenant Isolation）：客户只能访问自身数据
- 所有操作均需具备审计追踪（Audit Trail）
- 符合 SOC 2 合规要求
- 明确告知用户正在与 AI 对话：《欧盟人工智能法案》（EU AI Act）第 50 条的透明度义务已于 2026 年 8 月 2 日生效，欧盟委员会指南明确指出，公众对 AI 的普遍认知并不足以让交互本身被视为“显而易见”

---

## 架构设计 <a id="architecture-design"></a>

### 高层架构

```
┌─────────────────────────────────────────────────────────────────┐
│                        客户支持 AGENT                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────┐     ┌─────────────┐     ┌─────────────┐        │
│  │  Web / App  │────▶│   网关层    │────▶│  鉴权认证   │        │
│  │   客户端    │     │  (Gateway)  │     │  + 租户隔离 │        │
│  └─────────────┘     └──────┬──────┘     └─────────────┘        │
│                             │                                    │
│                             ▼                                    │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                   编排层 (ORCHESTRATION)                  │   │
│  │  ┌────────────────────────────────────────────────────┐  │   │
│  │  │  意图分类器  →  查询路由器  →  响应生成器  →  工作流引擎  │  │   │
│  │  └────────────────────────────────────────────────────┘  │   │
│  └──────────────────────────────────────────────────────────┘   │
│                             │                                    │
│         ┌───────────────────┼───────────────────┐               │
│         ▼                   ▼                   ▼               │
│  ┌─────────────┐     ┌─────────────┐     ┌─────────────┐        │
│  │   知识库    │     │  账户上下文 │     │  动作工具   │        │
│  │   (RAG)     │     │    服务     │     │             │        │
│  └─────────────┘     └─────────────┘     └─────────────┘        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

以上架构可抽象为分层数据流。编排层将请求并行分发至三个上下文数据源，随后在响应生成器中进行汇总组装：

```mermaid
flowchart TD
    Client["Web / App 客户端"] --> GW["网关<br/>认证 + 租户隔离"]
    GW --> ORCH

    subgraph ORCH["编排层"]
        IC["意图分类器"]
        QR["查询路由器"]
        RG["响应生成器"]
        WE["工作流引擎"]
        IC --> QR --> RG --> WE
    end

    QR --> KB[("知识库<br/>RAG")]
    QR --> AC[("账户上下文<br/>服务")]
    QR --> AT["动作工具<br/>退款、工单等"]

    KB --> RG
    AC --> RG
    AT --> RG
```

### 对话流转

```
用户消息
    │
    ▼
┌─────────────────┐
│    意图分类     │─── 账单、技术、账户、通用、请求人工升级
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    查询路由     │─── 检索哪些知识源？调用哪些工具？
└────────┬────────┘
         │
    ┌────┴────┬────────────┐
    ▼         ▼            ▼
┌───────┐ ┌───────┐ ┌──────────┐
│  RAG  │ │ 账户  │ │   动作   │
│ 查询  │ │上下文 │ │ (若需要) │
└───┬───┘ └───┬───┘ └────┬─────┘
    │         │          │
    └────┬────┴──────────┘
         │
         ▼
┌─────────────────┐
│    生成响应     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    安全检查     │─── PII 泄露、有害内容、偏离主题
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   置信度检查    │─── 置信度过低？升级人工
└────────┬────────┘
         │
         ▼
     响应 / 升级人工
```

单轮对话本质上是一个状态机。其中决定成本与用户信任度的两道关键关卡分别是**安全检查**（必须在结果离开系统前通过）和**置信度检查**（决定是升级人工还是自动回复）：

```mermaid
stateDiagram-v2
    state "意图分类" as Classify
    state "查询路由" as Route
    state "RAG 检索" as RAG
    state "账户上下文" as Account
    state "动作调用" as Action
    state "生成响应" as Generate
    state "安全检查" as Safety
    state "拦截" as Block
    state "置信度检查" as Confidence
    state "自动回复" as Reply
    state "升级人工" as Escalate

    [*] --> Classify : 用户消息
    Classify --> Route : 意图 + 实体
    Route --> RAG : 需要知识检索
    Route --> Account : 涉及账户信息
    Route --> Action : 需要工具调用
    RAG --> Generate
    Account --> Generate
    Action --> Generate
    Generate --> Safety : 草稿响应
    Safety --> Confidence : 检查通过
    Safety --> Block : 含 PII 或有害内容
    Confidence --> Reply : 分数高于阈值
    Confidence --> Escalate : 分数低于阈值
    Reply --> [*]
    Escalate --> [*]
    Block --> [*]
```

---

## 核心组件深度剖析 <a id="component-deep-dives"></a>

### 意图分类

```python
INTENT_SCHEMA = {
    "type": "object",
    "properties": {
        "intent": {"type": "string",
                   "enum": ["billing", "technical", "account", "general", "escalation_request"]},
        "entities": {"type": "array", "items": {
            "type": "object",
            "properties": {"type": {"type": "string"}, "value": {"type": "string"}},
            "required": ["type", "value"],
            "additionalProperties": False,
        }},
        "confidence": {"type": "number"},
    },
    "required": ["intent", "entities", "confidence"],
    "additionalProperties": False,
}

class IntentClassifier:
    async def classify(self, message: str, history: list[dict]) -> dict:
        # 最小规格档位：GPT-6 Luna（每百万 Token $0.10 / $0.50）。追踪 p95
        # 延迟，并在保证准确率的前提下使用最低推理强度（reasoning effort）。
        result = await client.responses.create(
            model="gpt-6-luna",
            instructions="Classify the customer's latest message.",
            input=[*history[-4:], {"role": "user", "content": message}],
            text={"format": {"type": "json_schema", "name": "intent",
                             "schema": INTENT_SCHEMA, "strict": True}},
        )
        return json.loads(result.output_text)
```

### 知识库（混合检索加精排）

```python
class SupportKnowledgeBase:
    async def retrieve(self, query: str, tenant_id: str, top_k: int = 8) -> list[dict]:
        # 长上下文模型容易诱使团队跳过 Reranker 阶段直接传入 50 个切片。
        # 但在每月 50 万次对话的规模下，调用 Reranker（每轮约 $0.001）
        # 远比每轮多支付 40 个额外切片的输入成本便宜得多。
        candidates = await self.sources.search(
            query, filters={"tenant_id": tenant_id}, limit=50
        )
        return await self.reranker.rerank(query, candidates, top_k=top_k)
```

### 响应生成（分级路由：Claude Haiku 5.5 与 Sonnet 5.5）

该设计在 2025 年的版本中是在单个模型上按请求切换扩展思考（Extended Thinking）开关。但这一控制旋钮在最新模型上已不复存在：Sonnet 5.5 默认开启自适应思考（Adaptive Thinking），传入 `thinking: {type: "disabled"}` 会直接返回 400 错误，思考深度改为通过 `output_config.effort` 设置。Haiku 5.5 同样默认开启自适应思考，且未显式指定时默认使用 `medium` 强度，因此常规路径必须显式设为 `low`，避免在重置密码等简单问题上也继承默认配置而消耗思考 Token。如今按请求调整的旋钮已经演变为**模型路由 + 推理强度（Model Routing plus Effort）**。

```python
class ResponseGenerator:
    ROUTINE_MODEL = "claude-haiku-5-5"   # 100K Token 以内的 Prompt 定价为每百万 $0.10 / $0.50；开启自适应思考
    COMPLEX_MODEL = "claude-sonnet-5-5"  # 每百万 $2 / $10；默认开启自适应思考

    async def generate(self, query: str, context: list[dict]) -> dict:
        is_complex = self.detect_complexity(query)  # 账单争议、多账户问题
        request = {
            "model": self.COMPLEX_MODEL if is_complex else self.ROUTINE_MODEL,
            "max_tokens": 4096,
            "system": SUPPORT_SYSTEM_PROMPT,
            "messages": [{"role": "user", "content": f"Context: {context}\nQuery: {query}"}],
        }
        request["output_config"] = {"effort": "medium" if is_complex else "low"}
        response = await self.anthropic.messages.create(**request)
        text = "".join(b.text for b in response.content if b.type == "text")
        return {"response": text, "model": request["model"]}
```

按路径而非按整个系统做延迟预算。由于思考 Token 会在首个可见 Token 之前产生，按常规输出速度计算，约 1K 个思考 Token 就会耗费数秒时间，因此复杂路径无法满足 1 秒 TTFT 的目标。应当为复杂账单轮次设定独立的延迟目标，并在模型思考期间向前端流式推送状态提示行；或者在不需要前置推理的路由上发送 `thinking: {type: "between_tools"}`，并实测其回复质量是否达标。

> [!NOTE]
> **生产实践经验：为强制模型迁移预留预算。** 支持团队往往会花费数月时间，围绕特定模型的语气风格和拒答模式调优护栏（Guardrails），而这些调优成果无法零成本迁移。Sonnet 4.5 将于 2026 年 11 月 30 日在 Claude API 和 Foundry 上下线（Bedrock 已于 10 月 8 日将其移至 Legacy 状态，并将于 2027 年 4 月 8 日终止支持）。Haiku 4.5 目前仍处于 Active 状态且暂无弃用通知，按照 Anthropic 至少提前 60 天的通知政策，它最早也不会在 2027 年 1 月前从 Claude API 下线。将本架构中的常规路径迁移至 Haiku 5.5（挂牌价较 Haiku 4.5 低约 90%）后，该项单次对话成本从约 $0.014 降至 $0.002 以下。但这绝非仅仅替换一个模型字符串即可：`temperature`、`top_p`、`top_k`、`budget_tokens` 以及 assistant prefill 均会返回 400 错误，新版分词器对同一段文本统计的 Token 数也会增加约 30%，且模型的语气和拒答行为也会随代际更迭而变化。务必维护一套包含预期语气、升级行为与拒答表现的真实对话回归测试集，并在每次更换模型时完整跑一遍。

---

## 可靠性模式 <a id="reliability-patterns"></a>

### 基于置信度的升级机制

```python
class EscalationHandler:
    def __init__(self, confidence_threshold: float = 0.7):
        self.threshold = confidence_threshold
    
    async def check_escalation(
        self,
        response: dict,
        intent: str,
        user_request: str
    ) -> dict:
        should_escalate = False
        reason = None
        
        # 置信度过低
        if response["confidence"] < self.threshold:
            should_escalate = True
            reason = "low_confidence"
        
        # 用户明确请求转人工
        if intent == "escalation_request":
            should_escalate = True
            reason = "user_requested"
        
        # 敏感话题
        if await self.is_sensitive(user_request):
            should_escalate = True
            reason = "sensitive_topic"
        
        if should_escalate:
            return await self.create_escalation(response, reason)
        
        return {"escalate": False, "response": response}
    
    async def is_sensitive(self, message: str) -> bool:
        sensitive_keywords = [
            "legal", "lawsuit", "lawyer",
            "refund", "cancel subscription",
            "competitor", "data breach"
        ]
        return any(kw in message.lower() for kw in sensitive_keywords)
```

升级决策综合了三个相互独立的信号，其中任意一个满足条件都会触发转人工。将其可视化为决策树，可以清晰体现其中的“或（OR）”逻辑语义，也便于日后扩展第四个判断信号：

```mermaid
flowchart TD
    R["草稿响应"] --> C1{"置信度<br/>低于 0.7"}
    R --> C2{"意图 =<br/>escalation_request"}
    R --> C3{"命中敏感<br/>关键词"}
    C1 -->|是| E["升级至人工客服"]
    C2 -->|是| E
    C3 -->|是| E
    C1 -->|否| K{"全部通过"}
    C2 -->|否| K
    C3 -->|否| K
    K -->|是| A["自动回复"]
    E --> H["进入人工坐席队列<br/>附带上下文数据包"]
```

### 多轮对话记忆

```python
class ConversationMemory:
    def __init__(self, max_turns: int = 10):
        self.max_turns = max_turns
        self.redis = Redis()
    
    async def get_history(self, session_id: str) -> list[dict]:
        key = f"conversation:{session_id}"
        history = await self.redis.get(key)
        if history:
            return json.loads(history)
        return []
    
    async def add_turn(
        self,
        session_id: str,
        user_message: str,
        assistant_message: str
    ):
        history = await self.get_history(session_id)
        
        history.append({"role": "user", "content": user_message})
        history.append({"role": "assistant", "content": assistant_message})
        
        # 裁剪至最大保留轮数
        if len(history) > self.max_turns * 2:
            history = history[-(self.max_turns * 2):]
        
        await self.redis.setex(
            f"conversation:{session_id}",
            3600,  # 1 小时过期时间 (TTL)
            json.dumps(history)
        )
```

---

## 评测与监控 <a id="evaluation-and-monitoring"></a>

### 质量指标

```python
class QualityMonitor:
    def __init__(self, sample_rate: float = 0.05):
        self.sample_rate = sample_rate
        self.judge = LLMJudge()
    
    async def evaluate(self, conversation: dict):
        if random.random() > self.sample_rate:
            return
        
        scores = await self.judge.evaluate(
            query=conversation["user_message"],
            response=conversation["assistant_message"],
            context=conversation["context"],
            criteria={
                "relevance": "Does the response address the user's question?",
                "accuracy": "Is the information correct based on the context?",
                "helpfulness": "Would this response help the user?",
                "tone": "Is the tone professional and empathetic?"
            }
        )
        
        # 记录监控指标
        for criterion, score in scores.items():
            metrics.record(f"quality_{criterion}", score)
```

> [!WARNING]
> **务必确认链路追踪（Trace）仍能捕获到模型调用。** OpenAI Python SDK 3.0（2026 年 8 月 12 日）和 Anthropic Python SDK 1.0（2026 年 8 月 20 日）均已迁移至 `httpx2`。Anthropic 的迁移指南发出警示：除非在任何模块导入 `httpx` 之前调用 `httpx2.alias_httpx()`，否则 OpenTelemetry 的 HTTPX 插桩、Sentry 的 httpx 集成、respx、pytest-httpx 以及 vcrpy 都可能静默漏采 SDK 请求。一旦发生漏采，上述采样监控系统就会在不断缩水的样本量上依然上报看似健康的指标。请成套升级相关 SDK，并在升级前后对比 Span 数量与实际请求数量。

### 监控看板指标

| 指标 | 目标值 | 实际表现 |
|---|---|---|
| 延迟（TTFT） | < 1s | 0.8s |
| 延迟（完整响应） | < 5s | 3.2s |
| 准确率 | > 95% | 94.3% |
| 升级率 | < 40% | 38% |
| CSAT | > 85% | 87% |
| 问题解决率 | > 60% | 62% |

---

## 成本分析 <a id="cost-analysis"></a>

### 单次对话成本拆解（2026 年 11 月挂牌价）

假设每次对话平均 4 轮，每轮约 3K 输入 Token（包含系统 Prompt、检索到的切片、账户上下文与对话历史）。

| 组件 | 成本 | 说明 |
|---|---|---|
| 意图分类 | $0.0003 | GPT-6 Luna（$0.10 / $0.50）：每轮调用 1 次，约 500 输入 / 50 输出 |
| 检索与精排 | $0.0040 | 查询 Embedding 加上每轮对 50 个候选 × 约 400 Token 进行精排（Voyage rerank-3，每百万 Token $0.05）：每轮约 $0.001 |
| 响应生成，常规路径 | $0.0017 | 80% 的对话使用处于 `low` 强度的 Claude Haiku 5.5：4 ×（3K 输入 / 250 输出外加约 200 思考 Token）= $0.0021，按 0.8 加权 |
| 响应生成，复杂路径 | $0.0148 | 20% 的对话使用 Claude Sonnet 5.5：相同轮数外加每轮约 1K 思考 Token = $0.074，按 0.2 加权 |
| 质量抽样评测 | $0.0013 | 对 5% 的对话使用中端裁判模型（LLM-as-a-Judge）评分 |
| **总计** | **~$0.022** | **启用提示词缓存（Prompt Caching）前的单次对话成本** |

复杂路径仅占 20% 的流量，却消耗了约三分之二的模型支出，其中绝大部分是按输出费率计费的思考 Token。对静态系统 Prompt 与工具定义启用提示词缓存可有效压低输入成本占比（Haiku 5.5 的缓存读取按 0.1 倍计费，Sonnet 5.5 按 0.05 倍计费）。此外，每轮常规对话均远低于 Haiku 5.5 的 100K Token 阶梯计费阈值；如果某个设计把完整账户历史一股脑塞进 Prompt，就会跨过该阈值，导致整次请求按 5 倍单价计费。

### 月度成本预测

| 项目 | 计算方式 | 成本 |
|---|---|---|
| 对话模型调用 | 50 万次 × $0.022 | $11,000 |
| 基础设施 | 固定成本 | $2,000 |
| 人工升级处理 | 19 万次 × $5（人工成本） | $950,000 |
| **总计** | | $963,000 |
| **相比纯人工节省** | 50 万次 × $5 - $96.3 万 | 约 $154 万/月 |

模型支出在总成本中占比不足 2%。真正起决定性作用的杠杆是**人工升级率**：每将 1 个百分点的升级工单转化为准确的自动解决，每月就能节省约 $25,000（5,000 次对话 × $5），这笔节省甚至超过了整个系统的全部模型账单。

---

## 经验教训 <a id="lessons-learned"></a>

### 实践证明有效的做法

1. **基于意图的路由**通过将检索范围聚焦于相关知识源，显著降低了延迟
2. **基于置信度的升级**在减少人工负载的同时守住了服务质量底线
3. **账户上下文**让回复更具个性化且更加准确
4. **结构化输出与锁定 Prompt 版本**对一致性的提升远超调整采样参数。`temperature` 已不再是可靠的调控旋钮：在 `2026-10-21` 版 API 下，所有 Claude 模型只要传入任何 `temperature` 值（哪怕是默认值）都会返回 400 错误，而 GPT-6 Astra 同样不再接受该参数

### 初期踩坑的失败尝试

1. **所有任务使用单一模型** —— 按任务复杂度路由至不同模型后，质量与成本均获改善
2. **升级阈值设置过高** —— 最初将置信度阈值设为 0.9，导致过多对话被升级给人工
3. **保留完整对话历史** —— 很快触及上下文窗口上限，后改用历史摘要机制

### 优化建议

1. 初期先设定较高的升级率，随着系统置信度与稳定性提升再逐步下调
2. 按升级原因拆分监控 CSAT，精准定位系统薄弱环节
3. 基于客户支持领域的专属词汇对 Embedding 模型进行微调重训
4. 构建数据飞轮闭环：由人工坐席为升级工单打标，沉淀为后续训练与评测数据

---

## 面试演练 <a id="interview-walkthrough"></a>

**面试官：** “请为一家 SaaS 公司设计一套 AI 客户支持系统。”

**高分回答框架：**

1. **澄清需求**（2 分钟）
   - “工单体量多大？覆盖哪些渠道？当前的 CSAT 是多少？”

2. **明确核心约束**
   - “核心约束条件：准确率优先于响应速度、转人工升级不能丢失上下文、必须保证严格的多租户隔离。”

3. **高层架构**（3 分钟）
   - 画出主链路流程：意图识别 → 路由分发 → RAG 检索 → 回复生成 → 安全校验 → 响应输出 / 升级人工。

4. **关键组件深挖**（5 分钟）
   - “接下来我详细展开基于置信度的人工升级机制……”

5. **阐述可靠性保障**（3 分钟）
   - “在可靠性方面，账单查询类请求我会引入自洽性校验（Self-Consistency），并配置跨厂商的多模型提供商容灾（Fallback）。容灾必须跨越不同供应商：Anthropic 的状态页显示 2026 年 8 月中旬至 9 月下旬至少发生了 12 起重大或严重故障，而 OpenAI 在 9 月 29 日的一次故障也导致其 API 性能降级超过 5 小时，因此 99.9% 的可用性目标绝对不能押注在单一供应商上。”

6. **指标与监控体系**（2 分钟）
   - “核心监控指标包括：CSAT、自动解决率、人工升级率以及准确率抽样评测。”

7. **成本考量**（1 分钟）
   - “在每月 50 万次对话的规模下，单次对话成本至关重要，合理的模型分级路由能有效控制开销。”

---

## 参考资料

- Anthropic 客户支持 Agent 指南：https://platform.claude.com/docs/en/about-claude/use-case-guides/customer-support-chat
- LangChain Agents 文档：https://docs.langchain.com/oss/python/langchain/agents

---

*下一篇：[金融分析案例研究](03-financial-analysis.md)*
