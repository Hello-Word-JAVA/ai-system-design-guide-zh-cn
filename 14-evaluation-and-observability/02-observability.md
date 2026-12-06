# LLM 可观测性

LLM 系统的可观测性（Observability）需要针对 AI 应用的独特特性，对日志（Logs）、指标（Metrics）与链路追踪（Traces）这三大支柱进行适配改造。

## 目录

- [为什么 LLM 可观测性有所不同](#why-llm-observability-is-different)
- [三大支柱](#the-three-pillars)
  - [追踪 LLM 流水线](#traces)
  - [当埋点静默失效时](#when-instrumentation-goes-silent)
- [核心指标](#key-metrics)
- [质量监控](#quality-monitoring)
- [成本追踪](#cost-tracking)
- [告警策略](#alerting-strategy)
- [可观测性工具](#observability-tools)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## 为什么 LLM 可观测性有所不同 <a id="why-llm-observability-is-different"></a>

传统可观测性关注：
- 请求/响应模式
- 延迟与吞吐量
- 错误率
- 资源利用率

LLM 系统在此基础上增加了：
- **质量是一等指标**：一个响应迅速、高可用但输出糟糕的系统同样是故障
- **非确定性（Non-determinism）**：相同的输入可能产生不同的输出
- **Token 经济学（Token Economics）**：成本会以复杂的方式随使用量扩展
- **多组件流水线**：RAG 包含检索、重排序（Reranking）、生成等步骤
- **主观正确性**：通常没有标准答案（Ground Truth）可供比对

---

## 三大支柱 <a id="the-three-pillars"></a>

### 日志（Logging）

```python
class LLMLogger:
    def log_request(
        self,
        request_id: str,
        model: str,
        messages: list[dict],
        parameters: dict
    ):
        log_entry = {
            "timestamp": datetime.utcnow().isoformat(),
            "request_id": request_id,
            "type": "llm_request",
            "model": model,
            "parameters": parameters,
            "input_tokens": self.count_tokens(messages),
            # 为保护隐私进行哈希处理，完整内容存入安全存储
            "content_hash": self.hash_content(messages)
        }
        self.logger.info(json.dumps(log_entry))
    
    def log_response(
        self,
        request_id: str,
        response: str,
        latency_ms: float,
        tokens: dict
    ):
        log_entry = {
            "timestamp": datetime.utcnow().isoformat(),
            "request_id": request_id,
            "type": "llm_response",
            "latency_ms": latency_ms,
            "input_tokens": tokens["input"],
            "output_tokens": tokens["output"],
            "ttft_ms": tokens.get("ttft_ms"),
            "content_hash": self.hash_content(response)
        }
        self.logger.info(json.dumps(log_entry))
```

**需要记录的内容：**
- 用于关联追踪的请求 ID
- 模型与参数，包括推理力度等级（effort level），以及响应中声明实际提供服务的模型 ID（默认配置与底层路由可能会在不知不觉中发生变化）
- Token 计数，拆分为未缓存输入（uncached input）、缓存读取（cache reads）、缓存写入（cache writes）、输出（output）以及推理 Token（reasoning tokens，推理按输出计费，但在响应文本中通常不可见）
- 延迟（TTFT 与总延迟）
- SDK 与 Prompt 版本，以便将回退（regression）关联到具体变更
- 请求/响应内容（如涉及隐私敏感则进行哈希处理）

### 指标（Metrics）

```python
from prometheus_client import Counter, Histogram, Gauge

# 请求指标
llm_requests_total = Counter(
    "llm_requests_total",
    "Total LLM requests",
    ["model", "status"]
)

llm_latency_seconds = Histogram(
    "llm_latency_seconds",
    "LLM request latency",
    ["model"],
    buckets=[0.1, 0.5, 1.0, 2.0, 5.0, 10.0, 30.0]
)

llm_ttft_seconds = Histogram(
    "llm_ttft_seconds",
    "Time to first token",
    ["model"],
    buckets=[0.05, 0.1, 0.2, 0.5, 1.0, 2.0]
)

# Token 指标
tokens_used_total = Counter(
    "tokens_used_total",
    "Total tokens consumed",
    ["model", "direction"]  # direction：uncached_input、cache_read、cache_write、output
)

# 成本指标
llm_cost_dollars = Counter(
    "llm_cost_dollars",
    "LLM cost in dollars",
    ["model"]
)

# 质量指标（抽样）
quality_score = Gauge(
    "llm_quality_score",
    "Sampled quality score",
    ["model", "criterion"]
)
```

### 链路追踪（Traces） <a id="traces"></a>

RAG 流水线的端到端链路追踪：

```python
from opentelemetry import trace

tracer = trace.get_tracer("rag_pipeline")

async def rag_query(query: str) -> str:
    with tracer.start_as_current_span("rag_query") as span:
        span.set_attribute("query", query)
        
        # Embedding 步骤
        with tracer.start_as_current_span("embed_query") as embed_span:
            query_embedding = await embed(query)
            embed_span.set_attribute("embedding_dim", len(query_embedding))
        
        # 检索步骤
        with tracer.start_as_current_span("vector_search") as search_span:
            results = await vector_db.search(query_embedding, top_k=10)
            search_span.set_attribute("results_count", len(results))
            search_span.set_attribute("top_score", results[0].score if results else 0)
        
        # 重排序步骤
        with tracer.start_as_current_span("rerank") as rerank_span:
            reranked = await reranker.rerank(query, results)
            rerank_span.set_attribute("reranked_count", len(reranked))
        
        # 生成步骤
        with tracer.start_as_current_span("generate") as gen_span:
            response = await llm.generate(query, context=reranked[:5])
            gen_span.set_attribute("model", llm.model)
            gen_span.set_attribute("output_tokens", count_tokens(response))
        
        return response
```

对于属性名称，应遵循 OpenTelemetry GenAI 语义约定（Semantic Conventions，即 `gen_ai.*`），而不要自行发明命名；LLM 专用后端会基于这些属性构建视图，并且 Langfuse 的 v4 和 v5 SDK 默认仅导出 Langfuse、`gen_ai.*` 以及已知 LLM 埋点 Span（v5 的过滤器要求必须包含带点号的 `gen_ai.` 前缀）。

### 当埋点静默失效时 <a id="when-instrumentation-goes-silent"></a>

最危险的可观测性故障，莫过于一个表面看起来风平浪静、一切健康的监控面板。2026 年 8 月，两大主流 Python 模型厂商 SDK 均更改了链路追踪与测试工具所挂载的 HTTP 层：OpenAI Python SDK 3.0.0（8 月 12 日）将 `httpx2` 设为默认客户端并停止安装 `httpx`，Anthropic Python SDK 1.0.0（8 月 20 日）也迁移到了 `httpx2`。Anthropic 的迁移指南警告称，除非在任何代码导入 `httpx` 之前先运行 `httpx2.alias_httpx()`，否则 OpenTelemetry 的 HTTPX 埋点器、Sentry 的 httpx 集成、`respx`、`pytest-httpx` 以及 `vcrpy` 都可能静默漏掉 SDK 请求。其后果是生产环境中 Span 缺失，测试中则会发起未经 Mock 的真实线上调用，且全程没有任何报错。

两项控制措施可以捕获此类故障：

- **在 CI 中设置遥测金丝雀测试（Telemetry Canary）。** 编写一条测试，通过生产客户端发起一次真实（或录制回放）的模型调用，并断言预期的 Span、Token 计数和成本指标均已发出。每次升级依赖时都运行该测试。
- **每日对账。** 将遥测数据中的 Token 数和美元费用与模型厂商的用量或账单导出数据进行比对。如果偏差超过几个百分点，就说明某些链路已经停止上报。

---

## 核心指标 <a id="key-metrics"></a>

### 运维指标

| 指标 | 说明 | 典型告警阈值 |
|--------|-------------|------------------------|
| 请求速率 | 每秒请求数 | 异常检测 |
| 错误率 | 失败请求数 / 总请求数 | > 5% |
| 延迟 p50 | 响应时间中位数 | > 2s |
| 延迟 p95 | 第 95 百分位延迟 | > 5s |
| 延迟 p99 | 第 99 百分位延迟 | > 10s |
| TTFT | 首 Token 延迟（Time to first token） | > 1s |
| Token 吞吐量 | 每秒生成/处理 Token 数 | < 基线 |

### 质量指标

| 指标 | 说明 | 采集方式 |
|--------|-------------|-------------------|
| 质量评分 | LLM-as-a-Judge 评分 | 抽样（1–5%） |
| 忠实度（Faithfulness） | RAG 回答是否有上下文依据 | 抽样 |
| 相关性 | 回答是否切中问题 | 抽样 |
| 用户满意度 | 点赞/点踩、评分 | 用户反馈 |
| 任务完成度 | 用户是否达成目标？ | 隐式信号 |

### 成本指标

| 指标 | 说明 | 粒度 |
|--------|-------------|-------------|
| 单次请求成本 | 平均成本 | 按模型 |
| 每日成本 | 每日总支出 | 整体 + 按模型 |
| 单次用户操作成本 | 完成用户目标的成本 | 按任务类型 |
| 单次已解决任务成本 | 总支出除以实际成功的任务数 | 按 Agent 和模型 |
| 缓存命中率（Cache Hit Rate） | 已缓存输入 Token / 总输入 Token | 按模型和 Prompt 模板 |
| Token 效率 | 每 Token 交付的价值 | 按业务场景 |

---

## 质量监控 <a id="quality-monitoring"></a>

### 抽样策略

```python
class QualitySampler:
    def __init__(self, model: str, sample_rate: float = 0.05):
        self.model = model
        self.sample_rate = sample_rate
        self.judge = LLMJudge()
    
    async def maybe_evaluate(
        self,
        request_id: str,
        query: str,
        context: list[str],
        response: str
    ):
        # 随机抽样
        if random.random() > self.sample_rate:
            return
        
        # 评估质量
        scores = await self.judge.evaluate(
            query=query,
            context=context,
            response=response,
            criteria=["relevance", "faithfulness", "helpfulness"]
        )
        
        # 记录指标
        for criterion, score in scores.items():
            quality_score.labels(
                model=self.model,
                criterion=criterion
            ).set(score)
        
        # 存储以便后续分析
        await self.store_evaluation(request_id, scores)
```

### 漂移检测（Drift Detection）

```python
class QualityDriftDetector:
    def __init__(self, window_size: int = 1000):
        self.window_size = window_size
        self.baseline_scores = []
        self.current_scores = []
    
    def add_score(self, score: float):
        self.current_scores.append(score)
        
        if len(self.current_scores) >= self.window_size:
            self.check_drift()
            self.current_scores = []
    
    def check_drift(self):
        if not self.baseline_scores:
            self.baseline_scores = self.current_scores.copy()
            return
        
        # 漂移统计检验
        baseline_mean = np.mean(self.baseline_scores)
        current_mean = np.mean(self.current_scores)
        
        # 基于简单阈值的检测
        drift_threshold = 0.1  # 下降 10%
        if (baseline_mean - current_mean) / baseline_mean > drift_threshold:
            self.alert_drift(baseline_mean, current_mean)
    
    def alert_drift(self, baseline: float, current: float):
        alert = {
            "type": "quality_drift",
            "baseline_score": baseline,
            "current_score": current,
            "degradation_pct": (baseline - current) / baseline * 100
        }
        self.send_alert(alert)
```

---

## 成本追踪 <a id="cost-tracking"></a>

### 实时成本计算

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Rate:
    """USD per 1M tokens."""
    input: float        # 未缓存输入
    output: float       # 输出，包含推理 Token
    cache_read: float   # 从 Prompt 缓存命中的输入
    cache_write: float  # 写入缓存的输入（Anthropic 5 分钟档位；OpenAI 30 分钟缓存为 1.25 倍，12 小时选项为 2.5 倍）

class CostTracker:
    # 2026 年 11 月标准档位目录价。生产环境中请从配置加载：
    # 促销优惠、长上下文阶梯、速度档位及数据驻留溢价每月都会变动。
    # claude-haiku-5-5（$0.10/$0.50，缓存读取 $0.01）仅适用于不超过 100K Token 的 Prompt；
    # 超过该阈值后整次请求按 $0.50/$2.50 计费，因此需要阶梯费率，而非单一 Rate。
    PRICING = {
        "claude-opus-5-5":   Rate(input=4.00, output=20.00, cache_read=0.20, cache_write=5.00),
        "claude-sonnet-5-5": Rate(input=2.00, output=10.00, cache_read=0.10, cache_write=2.50),
        "gpt-6-sol":         Rate(input=2.00, output=10.00, cache_read=0.20, cache_write=2.50),
        "gpt-6-luna":        Rate(input=0.10, output=0.50,  cache_read=0.01, cache_write=0.125),
    }

    BUCKETS = ("uncached_input", "cache_read", "cache_write", "output")

    def track(self, model: str, usage: dict, request_id: str) -> float:
        # `usage` 必须已拆分为四个互不重叠的 BUCKETS。不同厂商对于已缓存 Token
        # 是否计入输入总量存在分歧，因此请在上游按厂商做归一化，否则会出现重复计算。
        rate = self.PRICING.get(model)
        if rate is None:
            # 切勿将未知模型定价为 $0：这会掩盖最昂贵的计费失误。
            raise KeyError(f"No price configured for {model!r}")

        total_cost = (
            usage["uncached_input"] * rate.input
            + usage["cache_read"] * rate.cache_read
            + usage["cache_write"] * rate.cache_write
            + usage["output"] * rate.output
        ) / 1_000_000

        # 记录指标
        llm_cost_dollars.labels(model=model).inc(total_cost)
        for bucket in self.BUCKETS:
            tokens_used_total.labels(model=model, direction=bucket).inc(usage[bucket])

        # 记录日志以供分析
        self.log_cost(request_id, model, usage, total_cost)

        return total_cost
```

四条计费规则会让朴素的按 Token 单价乘法计算失效：

- **缓存读取主导 Agent 账单。** Anthropic 的 Claude Code 汇总使用数据（2026 年 9 月 24 日发布，厂商报告）显示，输入与输出 Token 之比达到 324:1，高于 3 月份的 189:1。在此比例下，缓存输入价格与你的缓存命中率对成本的影响远超输出价格。不同模型的缓存读取折扣也各不相同：大多数 Claude 模型按输入价的 0.1 倍计费，Opus 5.5 和 Sonnet 5.5 为 0.05 倍（Sonnet 自 2026 年 10 月 7 日起从 0.1 倍下调），Fable 5.1 为 0.025 倍。写入倍率同样存在差异：OpenAI 的 12 小时缓存选项（2026 年 10 月 20 日）按输入价的 2.5 倍收取写入费用。
- **长上下文阶梯（Long-context tiers）会对整次请求重新定价。** 一旦输入超过 272K Token，OpenAI 会对整次请求按长上下文费率计费（GPT-6 Sol 从 $2/$10 升至 $4/$15）；xAI 则对 200K Token 及以上的 Grok 4.7 Prompt 的每个 Token 按 2 倍计费。Anthropic 的 4.6 及更新模型在 1M 以内采用统一费率，但有一个例外：Claude Haiku 5.5 在 Prompt 长度不超过 100K Token 时收费 $0.10/$0.50，超过该阈值后整次请求按 $0.50/$2.50 计费，且 Prompt 长度计入缓存读取和写入。务必记录每次请求的 Prompt 长度，否则廉价模型的账单会在流量毫无变化的情况下暴涨 5 倍。
- **速度与数据驻留（Residency）阶梯会乘算费率。** OpenAI 的 Fast 档位为 2 倍（GPT-6 Astra 的 Ultrafast 档位为 6 倍，且自 2026 年 10 月 8 日起，GPT-6.1 Sol Ultrafast 对所有 API 用户统一定价为 $12/$60），数据驻留选项通常比目录价高约 10%（Anthropic 的 `inference_geo: "us"` 为 1.1 倍）。
- **促销活动会到期。** Gemini 4 Argon 的 $2/$10 优惠价持续至 2026 年 11 月 30 日，12 月 1 日起恢复为 $4/$20；Gemini 3.8 Flash 的 $0.75/$3.75 首发价持续至 2026 年 12 月 31 日，2027 年 1 月 1 日起调整为 $1.50/$7.50。制定预算时请以目录价为准。

因此，务必为每条成本记录打上服务档位、区域和缓存分桶标签，并将缓存命中率与支出放在同一张监控面板上。

### 成本归因（Cost Attribution）

```python
class CostAttributor:
    def attribute_cost(
        self,
        request_id: str,
        user_id: str,
        team: str,
        use_case: str,
        cost: float
    ):
        # 存储用于计费与分析
        attribution = {
            "request_id": request_id,
            "user_id": user_id,
            "team": team,
            "use_case": use_case,
            "cost": cost,
            "timestamp": datetime.utcnow()
        }
        
        self.store(attribution)
        
        # 更新累计总额
        self.update_user_total(user_id, cost)
        self.update_team_total(team, cost)
        
        # 检查预算
        if self.exceeds_budget(team):
            self.alert_budget_exceeded(team)
```

---

## 告警策略 <a id="alerting-strategy"></a>

### 告警配置

```yaml
alerts:
  # 可用性
  - name: high_error_rate
    condition: error_rate > 0.05
    for: 5m
    severity: critical
    runbook: "Check provider status, verify API keys, review recent changes, fail over to a different vendor"
    
  # 延迟
  - name: high_latency_p95
    condition: latency_p95 > 10s
    for: 5m
    severity: warning
    runbook: "Check model, reduce context size, verify provider status"
    
  # 成本
  - name: cost_spike
    condition: hourly_cost > 2 * rolling_avg_hourly_cost
    for: 1h
    severity: warning
    runbook: "Check for traffic spike, review recent deployments, verify caching"

  - name: cache_hit_rate_drop
    condition: cache_hit_rate < baseline_cache_hit_rate - 0.15
    for: 1h
    severity: warning
    runbook: "Diff the prompt prefix (tool order, timestamps, injected IDs), check for a model or SDK change"

  - name: served_model_changed
    condition: served_model != pinned_model
    for: 5m
    severity: warning
    runbook: "Check provider changelog and gateway routing; re-run the regression suite before accepting"
    
  # 质量
  - name: quality_degradation
    condition: avg_quality_score < 3.5 over 1h
    for: 30m
    severity: warning
    runbook: "Review recent changes, check model performance, sample responses"
    
  # 资源
  - name: rate_limit_approaching
    condition: rate_limit_usage > 0.8
    for: 15m
    severity: warning
    runbook: "Consider model routing, implement backpressure"
```

### 告警优先级划分

| 严重级别 | 响应时间 | 示例 |
|----------|---------------|----------|
| Critical | < 15 分钟 | 服务宕机、错误率 > 50% |
| High | < 1 小时 | 错误率 > 10%、P99 > 30s |
| Warning | < 4 小时 | 质量下降、成本激增 |
| Info | 下一个工作日 | 趋势变化、容量规划 |

围绕厂商级全局中断（vendor-wide outages）而非单模型故障来规划 Critical 级别告警。在 2026 年 8 月 16 日至 9 月 29 日期间，Anthropic 的状态订阅源至少记录了 12 起重大或严重故障，而 OpenAI 在 9 月 29 日的故障导致 API、ChatGPT 和 Codex 同时降级约 5 小时 20 分钟。当一次中断同时瘫痪某厂商的 API 及其编程 Agent 时，仅留在单一厂商内部的降级链条无济于事；应当进行跨厂商路由，并对降级率（fallback rate）设置告警，以便随时知晓系统是否正在依靠备用线路运行。

---

## 可观测性工具 <a id="observability-tools"></a>

### LLM 专用工具

| 工具 | 核心侧重 | 最适用场景 | 注意事项 |
|------|-------|----------|-------|
| LangSmith | 链路追踪与评测（Eval）；自 2026 年 9 月 24 日起 trace-to-fine-tune 进入公测 | LangChain 和 LangGraph 应用 | 2026 年 10 月 1 日起，基于用量的 LangChain Standard Units（1 LSU = $1）计费替代了按运行次数和在线时长的计费模式，因此需重新预测 Trace 体量；自 2026 年 9 月 14 日起，带扩展保留期的 SaaS Trace 最多保留 180 天（自托管与 BYOC 不受影响） |
| Langfuse | 开源、基于 OpenTelemetry 的链路追踪与评测；AI Gateway 自 2026 年 11 月 4 日起进入公测 | 自托管、隐私优先 | 自 2026 年 1 月起成为 ClickHouse 旗下产品；`pip install langfuse` 现在默认安装的是 Python SDK v5（2026 年 10 月 14 日发布），会破坏 v4 代码路径（见下文）。该网关使用存储在 Langfuse 中的模型厂商密钥转发原生 OpenAI 和 Anthropic 请求并追踪每次调用：成本归因更简单，但密钥托管权以及每一条 Prompt 如今都存放在你的追踪服务商处 |
| Weights & Biases | 实验跟踪；提供 Weave 用于 LLM 链路追踪与评测 | 同时需要跟踪训练与微调任务的 ML 团队 | 自 2025 年起成为 CoreWeave 旗下产品 |
| Arize Phoenix | LLM 链路追踪与评测 | 生产环境监控 | 采用 Elastic-2.0 许可证（源码可用，而非 OSI 认证开源）；Dynatrace 于 2026 年 10 月 1 日完成对 Arize 价值 9.15 亿美元的收购，并表示 Phoenix 仍将继续提供 |
| Helicone | API 代理日志记录 | 简单集成 | 已被 Mintlify 收购（2026 年 3 月宣布）；采用前请先确认其产品路线图 |

**选型时要为“退出机制”做打算，而不仅仅是看功能。** 这一技术层正在快速整合，因此厂商风险也是选型标准之一。从你自己的代码中直接发出带有 `gen_ai.*` 属性的 OpenTelemetry 数据，以便随时切换后端；将审计或合规所需的 Trace 保存在你可控的存储中（设有 180 天上限的 SaaS 追踪存储不能当作审计日志）；并以你自主掌控的格式导出评测数据集和裁判 Prompt。

### 集成示例：Langfuse（Python SDK v4）

Langfuse Python SDK 自 v3 重写（2025 年 6 月）起便一直基于 OpenTelemetry。下方示例为 v4 代码，因此若要按原样运行请锁定 `langfuse>=4,<5`：v5 已于 2026 年 10 月 14 日发布，如今在 Python 3.11 及更高版本上执行 `pip install langfuse` 会解析到 v5（11 月 5 日为 5.2.0）。v5 需要 Langfuse Cloud 或 v4.59.0 及以上版本的自托管服务端（不支持自托管 v3），移除了 `api.scores_v3.get_many_v3()` 且不设别名（请改用 `api.scores.get_many()`），同时移除了 `api.trace.get/list`、`api.sessions`、`api.legacy.*`、`api.ingestion.batch`、`set_current_trace_io()` 与 `span.set_trace_io()`，会对 Span 属性中的元数据值进行 JSON 编码，并对 Span 批次进行 gzip 压缩。迁移前请阅读 [v4 到 v5 升级指南](https://langfuse.com/docs/observability/sdk/upgrade-path/python-v4-to-v5)。旧教程中的 v2 模式（`langfuse.trace()`、`trace.span()`、`trace.generation()`、`span.end()`）已废弃；请使用 `@observe()` 装饰器和 `start_as_current_observation()`：

```python
# pip install "langfuse>=4,<5"（v4 API；参见上文 v5 说明）
from langfuse import get_client, observe, propagate_attributes

langfuse = get_client()  # 从 LANGFUSE_* 环境变量读取凭证

@observe(name="rag_query")  # 根观测节点；捕获输入参数与返回值
async def traced_rag_query(query: str, user_id: str, session_id: str) -> str:
    with propagate_attributes(user_id=user_id, session_id=session_id):
        with langfuse.start_as_current_observation(as_type="span", name="retrieve") as span:
            embedding = await embed(query)
            results = await vector_db.search(embedding, top_k=10)
            span.update(output={"count": len(results), "ids": [r.id for r in results]})

        context = results[:5]
        with langfuse.start_as_current_observation(
            as_type="generation",
            name="generate",
            model="claude-sonnet-5-5",
            input={"query": query, "context": [r.text for r in context]},
        ) as gen:
            response = await llm.generate(query, context=context)
            gen.update(
                output=response.text,
                usage_details={  # Langfuse 自有字段键名；扁平分桶之间不得重叠
                    "input": response.usage.input_tokens,
                    "output": response.usage.output_tokens,
                },
            )

    return response.text
```

需要注意两项 v4 行为特性。被装饰的函数会记录其输入参数与返回值，因此请勿将 Embedding、原始文档和敏感字段放入被观测的函数签名中，或对其进行脱敏处理。此外，v4 默认仅导出 Langfuse、`gen_ai.*` 以及已知 LLM 埋点 Span，因此同一进程中的数据库与 HTTP Span 不会自动出现，除非你放宽过滤器范围。

---

## 面试题

### Q：在生产环境的 LLM 系统中，你会追踪哪些指标？

**高分回答：**

“我将指标分为三大类：

**运维指标（Operational Metrics）：** 这是任何服务的基本门槛。
- 请求率与错误率
- 延迟分位数：p50、p95、p99
- 流式输出的首字延迟（TTFT）
- 可用性

**质量指标（Quality Metrics）：** 这是 LLM 可观测性区别于传统系统的核心所在。
- 使用 LLM-as-a-Judge 进行抽样质量评分（1-5% 抽样率）
- 使用蒸馏模型或决策模型评判器对全量流量进行二元检查（策略违规、引用缺失），目前其成本已足够低，可实现 100% 全量覆盖
- 针对 RAG 系统：忠实度（Faithfulness）与相关性（Relevance）评分
- 用户反馈：点赞/点踩、显式评分
- 在可衡量场景下的任务完成率

**成本指标（Cost Metrics）：**
- 按模型统计的单次请求成本
- 每日/每周成本趋势
- 单次成功用户操作的成本
- Token 效率

我会为运维问题（错误率 > 5%、P95 > SLA）和质量漂移（Quality Drift，平均分较基线下降 10%）设置告警。针对成本激增的告警则有助于及时发现失控的用量消耗。

核心认知在于：一个响应迅速、高可用但产出劣质结果的 LLM 系统依然是失败的。质量必须作为一等指标。”

### Q：如何在生产环境中检测质量退化？

**高分回答：**

“我会综合采用以下几种方法：

**持续抽样：** 我使用 LLM-as-a-Judge 对 1-5% 的请求进行评测。这无需对全量请求进行评估即可提供质量信号。

**漂移检测（Drift Detection）：** 我会维护一个基线质量分布，并使用统计检验来检测当前评分是否发生显著漂移。当质量下降 10% 时会触发警告。

**用户反馈：** 点赞/点踩，以及（若可用的话）显式评分。这是衡量用户满意度的真实基准（Ground Truth）。

**隐式信号：** 任务完成情况、重试率、人工升级率（Escalation Rate）、会话时长。如果用户反复受挫或操作受阻，说明质量可能已经下降。

**检测到质量退化后的应对步骤：**
1. 检查近期是否有发布部署或 Prompt 变更
2. 抽样查看具体响应以诊断问题
3. 排查问题是特定于某个模型（模型提供商侧的问题）还是全局性问题
4. 必要时立即回滚，随后再展开调查

此外，我还维护着一套带有预期行为的黄金测试集（Golden Test Set），在每次部署时都会运行，以便在进入生产环境前捕获回归问题。”

### Q：在一次常规依赖升级后，你的 LLM 监控仪表盘突然变“安静”了：Span 数量减少，Token 计数下降，但流量和模型提供商的账单却毫无变化。发生了什么，又该如何防止类似情况再次发生？

**高分回答：**

“账单未变而遥测（Telemetry）数据下降，意味着问题出在插桩（Instrumentation）损坏，而非流量减少。我的第一怀疑对象是 HTTP 传输层。2026 年 8 月，OpenAI Python SDK 3.0 与 Anthropic Python SDK 1.0 均迁移到了 `httpx2`；除非在任何模块导入 `httpx` 之前先运行 `httpx2.alias_httpx()`，否则挂钩 `httpx` 的插桩工具（如 OpenTelemetry HTTPX 插桩器、Sentry 集成，以及 `respx`、`vcrpy` 等 Mock 库）可能会静默地停止捕获 SDK 调用。具有相同症状的其他怀疑对象还包括：更改了 API 或默认 Span 过滤器的追踪 SDK 主版本升级，或是随升级一并带入的采样配置变更。

为了确认原因，我会将一天的模型提供商用量导出数据与我的 Token 指标进行比对，然后在预发（Staging）环境中发起一次调用，检查对应的 Span 是否正常上报。

为防止再次发生：
1. **在 CI 中设置遥测金丝雀测试（Telemetry Canary）**：编写一条测试用例，通过生产客户端发起一次模型调用，并断言 Span、Token 计数和成本指标均已正常发出。每次依赖升级时都运行该测试。
2. **每日对账**：将遥测记录的 Token 数和费用金额与模型提供商的账单导出数据进行核对，一旦偏差超过几个百分点即触发告警。
3. **成组升级**：将提供商 SDK、HTTP 客户端以及插桩包绑定在一起锁定版本并同步升级。

由此得出的通用经验是：可观测性系统本身也需要测试来保障。一个没有报错的仪表盘，只有当你验证过它确实能把错误显示出来时，才算得上是好消息。”

---

## 参考资料

- OpenTelemetry: https://opentelemetry.io/
- OpenTelemetry GenAI 语义约定: https://opentelemetry.io/docs/specs/semconv/gen-ai/
- Langfuse: https://langfuse.com/docs
- Langfuse Python SDK v3 至 v4 升级指南: https://langfuse.com/docs/observability/sdk/upgrade-path/python-v3-to-v4
- Langfuse Python SDK v4 至 v5 升级指南: https://langfuse.com/docs/observability/sdk/upgrade-path/python-v4-to-v5
- Langfuse. "AI Gateway public beta"（2026 年 11 月 4 日）: https://langfuse.com/changelog/2026-11-04-ai-gateway-public-beta
- LangSmith: https://docs.smith.langchain.com/
- OpenAI Python SDK `httpx2` 说明: https://github.com/openai/openai-python/blob/main/httpx2.md

---

*下一节：[基准测试与排行榜](03-benchmarks-and-leaderboards.md)*
