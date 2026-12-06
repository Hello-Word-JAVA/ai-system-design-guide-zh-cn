# LLM 基础设施

构建生产级 LLM 系统需要深入理解部署方案、扩缩容模式以及运维考量。本章涵盖基础设施层的核心内容。

## 目录

- [部署选项](#deployment-options)
- [服务架构](#serving-architecture)
- [扩缩容模式](#scaling-patterns)
- [成本管理](#cost-management)
- [监控与告警](#monitoring-and-alerting)
- [灾难恢复](#disaster-recovery)
- [AI 加速器全景](#ai-accelerator-landscape)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## 部署选项 <a id="deployment-options"></a>

### API 调用 vs 自托管

| 考量因素 | API 提供商 | 自托管 |
|----------|------------|--------|
| 部署准备时间 | 分钟级 | 数天至数周 |
| 运维负担 | 无 | 显著 |
| 低流量下的成本 | 较低 | 较高（存在固定成本） |
| 高流量下的成本 | 较高 | 较低（具备规模经济） |
| 延迟控制 | 有限 | 完全可控 |
| 数据隐私 | 数据离开自有基础设施 | 数据留存本地 |
| 模型选择 | 仅限提供商提供的模型 | 任意开放模型 |
| 定制化能力 | 通过 API 进行微调 | 完全可控 |

### 何时选择 API 提供商

```python
# 决策框架
def should_use_api(requirements: dict) -> bool:
    # 倾向于使用 API 的强信号
    if requirements["time_to_market"] == "urgent":
        return True
    if requirements["query_volume"] < 100_000_per_month:
        return True
    if requirements["team_ml_expertise"] == "low":
        return True
    
    # 倾向于自托管的强信号
    if requirements["data_residency"] == "strict":
        return False
    if requirements["latency_p99_ms"] < 100:
        return False
    if requirements["query_volume"] > 10_000_000_per_month:
        return False
    
    # 出于简洁性默认选择 API
    return True
```

### 自托管引擎选型

| 选项 | 复杂度 | 性能 | 适用场景 |
|------|--------|------|----------|
| vLLM | 中 | 优异 | 默认的开源生产级推理引擎 |
| SGLang | 中 | 优异 | 前缀密集型与 Agent 流量（Radix Cache）、结构化输出 |
| TensorRT-LLM | 中高 | 最佳（NVIDIA 平台） | NVIDIA 硬件上的峰值吞吐；自 1.0 起已默认采用 PyTorch 后端，无需按模型单独构建引擎 |
| NVIDIA Dynamo / llm-d | 高 | 集群级 | 引擎上层的编排调度：KV 感知路由（KV-aware Routing）、预填充与解码分离（Disaggregated Prefill and Decode） |
| TGI (Hugging Face) | 中 | 非常好 | 已进入维护模式（代码仓库于 2026 年 3 月归档）；Hugging Face 现推荐新部署采用 vLLM 或 SGLang |
| Ollama | 低 | 良好 | 本地开发、小规模场景 |
| llama.cpp | 低 | 良好 | CPU 推理、边缘端 |

**锁定并及时修补推理引擎版本。** 推理服务引擎如今已成为高危漏洞（CVE）密集的依赖组件。vLLM 在 2026 年 8 月 11 日至 9 月 28 日期间发布了 20 多份安全公告，其中包括一个在 `trust_remote_code=False` 时仍会执行恶意仓库处理器代码的模型加载远程代码执行漏洞（CVE-2026-90553），以及一个只需单个未认证请求即可导致所有租户的引擎崩溃的漏洞（CVE-2026-93592），两者均在 0.28.0 中修复；10 月又新增了一批漏洞，包括可触及 Ghostscript 的图像解码漏洞（CVE-2026-115915）。生产基线应升级至 vLLM 0.32.0 或更高版本（需先确认其破坏性默认变更：默认关闭 CORS、要求 Python 3.11、`max_tokens` 作为上限值）；对于任何加载第三方模型仓库的主机，则需升级至 0.33.0（11 月 2 日发布），因为该版本修复了恶意构造仓库导致的目录读取漏洞（GHSA-qrj2-j723-m6w8）。需要注意 0.33.0 仅提供 CUDA 13.0 构建版本，因此旧集群需先升级至 580 或更高版本的驱动。SGLang 存在尚无已修补版本记录的严重漏洞，其中包括 10 月份的两个漏洞（CVE-2026-111391 与 CVE-2026-93034），而当前的 v0.5.23（11 月 2 日发布）均未修复这两个漏洞；因此请运行 0.5.23 版本，配置其新增的 `SGLANG_ZMQ_ALLOWED_PEERS` 白名单，保持 `DUMPER_SERVER_PORT` 未设置状态，并将 ZMQ、dist-init 及调试端点严格限制在 Pod 内部。Ollama 仅应部署在开发者本机上，且需使用修复了可导致 root 代码执行的 `/api/pull` 路径穿越漏洞（CVE-2026-103663）的 0.35.0 或更高版本；无论如何切勿将该端点暴露到外部网络。有关版本与特性的详细信息请参阅[服务基础设施](../04-inference-optimization/06-serving-infrastructure.md)；安全视角详见[LLM 安全](../12-security-and-access/01-llm-security.md#securing-the-ai-stack-itself)。

**对所服务的模型权重进行镜像托管。** 大多数开放权重（Open-weight）流水线都从 Hugging Face 拉取检查点（Checkpoint），NVIDIA 已于 2026 年 9 月 3 日确认以 129.3 亿美元收购 Hugging Face（尚未披露交易完成日期）。无论该笔交易最终如何交割，从经过审核的内部镜像仓库提供模型服务都能消除供应链与可用性依赖，同时也是抵御类似 CVE-2026-90553 这类恶意仓库攻击的核心控制手段。

---

## 服务架构 <a id="serving-architecture"></a>

### 单模型服务

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   客户端    │────▶│    网关     │────▶│ LLM 服务器  │
└─────────────┘     └─────────────┘     └─────────────┘
                           │
                           ▼
                    ┌─────────────┐
                    │    缓存     │
                    └─────────────┘
```

### 多模型服务

```
                    ┌────────────────────────────────┐
                    │          负载均衡器            │
                    └───────────────┬────────────────┘
                                    │
            ┌───────────────────────┼───────────────────────┐
            │                       │                       │
            ▼                       ▼                       ▼
    ┌───────────────┐       ┌───────────────┐       ┌───────────────┐
    │ OpenAI 资源池 │       │ Claude 资源池 │       │   开放权重    │
    │  (API 调用)   │       │  (API 调用)   │       │   (自托管)    │
    └───────────────┘       └───────────────┘       └───────────────┘
```

### 模型路由模式

```python
class ModelRouter:
    def __init__(self):
        self.models = {
            "simple": GPT6Luna(),
            "complex": ClaudeOpus55(),
            "code": ClaudeSonnet55(),
            "long_context": Gemini38Flash(),
            "vision": GPT6Sol()
        }
        self.classifier = QueryClassifier()
    
    async def route(self, request: Request) -> Response:
        # 对请求类型进行分类
        request_type = self.classifier.classify(request)
        
        # 路由至对应的模型
        model = self.models[request_type]
        
        # 带回退机制执行请求
        try:
            return await model.generate(request)
        except RateLimitError:
            return await self.fallback(request, request_type)
    
    async def fallback(self, request: Request, original_type: str) -> Response:
        # 定义回退顺序
        fallbacks = {
            "simple": ["complex", "long_context"],
            "complex": ["simple"],
            "code": ["complex"]
        }
        
        for fallback_type in fallbacks.get(original_type, []):
            try:
                return await self.models[fallback_type].generate(request)
            except Exception:
                continue
        
        raise ServiceUnavailableError("All models unavailable")
```

---

## 扩缩容模式 <a id="scaling-patterns"></a>

### 水平扩展

```python
# LLM 服务的 Kubernetes HPA 配置
hpa_config = """
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: llm-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: llm-service
  minReplicas: 2
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Pods
    pods:
      metric:
        name: requests_per_second
      target:
        type: AverageValue
        averageValue: 100
"""
```

CPU 利用率对于无状态 API 代理而言是不错的扩缩容信号，但对于 GPU 服务 Pod 则是糟糕的指标——在 GPU 服务中，往往出现 GPU 已饱和而 CPU 仍处于空闲的状态。GPU Pod 应当依据队列深度、KV Cache 利用率或相对于 SLO 的 TTFT 来进行扩缩容，并让推理引擎主动执行负载削减（Load Shedding），而不是无界排队：vLLM 0.29 正是为此新增了 `--max-num-queued-reqs` 和 `--max-num-queued-tokens` 准入控制（Admission Control）参数。

**冷启动（Cold Start）限制了你的扩容速度。** 无论扩缩容信号有多精准，一个需要花费数分钟加载权重的 GPU Pod 都无法吸收突发流量尖峰。如今推理引擎已直接针对加载时间进行优化：vLLM 0.30 引入了快速启动（Fast Start，`--load-format ipc_cache`），这是一种每张 GPU 上的常驻守护进程，可保持已完成量化并按张量并行（Tensor Parallel）切分的权重常驻，并通过 CUDA IPC 将其直接映射给重启后的引擎。托管式 Agent 运行时则采用快照机制：AWS 的 AgentCore Runtime V2（于 2026 年 9 月 18 日发布）从已完成初始化的 Agent 快照恢复每个实例，其 P75 冷启动时间约为 2 秒，而初代运行时大约需要 5.4 秒至 30 秒（厂商报告数据），虽然单价更高但消耗的 GB-小时数大幅减少。请务必度量「就绪耗时（time-to-ready）」而非「调度耗时（time-to-schedule）」，并保留足够的预热容量（Warm Capacity）以覆盖这一启动窗口差距。

### 自托管的 GPU 扩展规模

| 规模 | GPU 数量 | 推荐配置 |
|------|----------|----------|
| 开发/测试 | 1 | 单张 L4 或 L40S |
| 小规模生产 | 2-4 | H100 或 H200（配合张量并行） |
| 中等规模生产 | 4-8 | 8x H200 或 B200（配合张量并行） |
| 大规模生产 | 8+ | 多节点部署，或针对大型 MoE 模型采用机架级 NVL72（GB300、Vera Rubin） |

按显存容量而非算力（FLOPS）来评估硬件规模：在目标并发度与上下文长度下，模型权重加上 KV Cache 决定了所需 GPU 数量，且 MoE 模型必须让所有专家（Expert）常驻显存。

### 基于队列的架构

适用于高吞吐量的异步工作负载：

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   生产者    │────▶│    队列     │────▶│   消费者    │
└─────────────┘     │   (Redis/   │     │    (LLM     │
                    │    SQS)     │     │   Workers)  │
                    └─────────────┘     └─────────────┘
                                               │
                                               ▼
                                        ┌─────────────┐
                                        │    结果     │
                                        │    存储     │
                                        └─────────────┘
```

```python
class AsyncLLMProcessor:
    def __init__(self):
        self.queue = RedisQueue("llm_requests")
        self.results = RedisResults("llm_results")
    
    async def submit(self, request: Request) -> str:
        request_id = generate_id()
        await self.queue.enqueue({
            "id": request_id,
            "request": request.to_dict()
        })
        return request_id
    
    async def get_result(self, request_id: str, timeout: int = 300) -> Response:
        return await self.results.wait_for(request_id, timeout)
    
    # Worker 处理进程
    async def worker_loop(self):
        while True:
            job = await self.queue.dequeue()
            try:
                result = await self.llm.generate(job["request"])
                await self.results.store(job["id"], result)
            except Exception as e:
                await self.results.store_error(job["id"], str(e))
```

---

## 成本管理 <a id="cost-management"></a>

### 成本追踪

```python
class CostTracker:
    # 单位：美元 / 每百万 tokens，截至 2026 年 11 月的标准层目录价。
    # 生产环境请从配置加载：费率、缓存乘数和服务层级经常变动。
    PRICING = {
        "claude-opus-5-5": {"input": 4.00, "cached_input": 0.20, "output": 20.00},
        "claude-sonnet-5-5": {"input": 2.00, "cached_input": 0.10, "output": 10.00},
        "claude-haiku-5-5": {"input": 0.10, "cached_input": 0.01, "output": 0.50},
        "gpt-6-sol": {"input": 2.00, "cached_input": 0.20, "output": 10.00},
        "gpt-6.1-terra": {"input": 1.00, "cached_input": 0.05, "output": 5.00},
        "gpt-6-luna": {"input": 0.10, "cached_input": 0.01, "output": 0.50},
    }
    
    # 当 Prompt（含已缓存 token）超过阈值时触发整次请求重新定价：
    # (阈值, 输入与缓存价格乘数, 输出价格乘数)。
    LONG_CONTEXT = {
        "claude-haiku-5-5": (100_000, 5.0, 5.0),  # 超过 100K 后为 $0.50 / $2.50
        "gpt-6-sol": (272_000, 2.0, 1.5),         # 超过 272K 后为 $4 / $15
        "gpt-6.1-terra": (272_000, 2.0, 1.5),     # 超过 272K 后为 $2 / $7.50
        "gpt-6-luna": (272_000, 2.0, 1.5),        # 超过 272K 后为 $0.20 / $0.75
    }
    
    def calculate_cost(
        self,
        model: str,
        uncached_tokens: int,
        output_tokens: int,
        cached_tokens: int = 0
    ) -> float:
        # 要求传入经 normalize_usage 处理后的互斥计数，切勿直接传提供商原始总数。
        # 为简洁起见此处省略：缓存写入溢价与服务层级乘数。
        pricing = self.PRICING[model]
        in_mult, out_mult = 1.0, 1.0
        if model in self.LONG_CONTEXT:
            threshold, lc_in, lc_out = self.LONG_CONTEXT[model]
            if uncached_tokens + cached_tokens > threshold:
                in_mult, out_mult = lc_in, lc_out
        input_cost = in_mult * (
            uncached_tokens * pricing["input"] + cached_tokens * pricing["cached_input"]
        ) / 1_000_000
        output_cost = out_mult * (output_tokens / 1_000_000) * pricing["output"]
        return input_cost + output_cost
    
    @staticmethod
    def normalize_usage(provider: str, usage: dict) -> dict:
        # 各提供商对于缓存 token 是否计入 input 总数并不一致；
        # 若直接从 Anthropic 的总数中减去缓存 token，会低估实际支出，甚至算出负数。
        if provider == "anthropic":
            # input_tokens 已排除缓存读取与缓存写入。
            # 此处缓存写入按基础输入费率计价（上面省略了写入溢价）。
            return {
                "uncached": usage["input_tokens"]
                + usage.get("cache_creation_input_tokens", 0),
                "cached": usage.get("cache_read_input_tokens", 0),
                "output": usage["output_tokens"],
            }
        if provider == "openai":
            # input_tokens 包含已缓存 token，因此需要减去
            cached = usage.get("input_tokens_details", {}).get("cached_tokens", 0)
            return {
                "uncached": usage["input_tokens"] - cached,
                "cached": cached,
                "output": usage["output_tokens"],
            }
        raise ValueError(f"No usage normalizer for provider {provider!r}")
    
    def track(self, request_id: str, provider: str, model: str, usage: dict):
        tokens = self.normalize_usage(provider, usage)
        cost = self.calculate_cost(
            model,
            tokens["uncached"],
            tokens["output"],
            tokens["cached"]
        )
        
        self.metrics.record(
            "llm_cost",
            cost,
            tags={"model": model, "request_id": request_id}
        )
        
        return cost
```

### 成本优化策略

| 策略 | 节省比例 | 实现方式 |
|------|----------|----------|
| 模型路由（Model Routing） | 50-80% | 将简单查询路由至低成本模型 |
| 提示词缓存（Prompt Caching） | 缓存前缀部分节省 75-98%（多数模型为 90%） | 保持前缀稳定；多数模型的缓存读取费率为输入价的 0.1x，范围约从 0.02x（DeepSeek V4.1-Flash）到 0.25x（xAI Grok 4.7） |
| 响应缓存（Response Caching） | 重复度高的流量可节省 30-70% | 精确匹配缓存与语义缓存 |
| Prompt 优化 | 10-30% | 精简 Prompt、采用结构化输出 |
| Batch 与 Flex 层级 | 50% | 异步任务使用批处理端点（Batch）或弹性层级（Flex Tier） |
| 自托管 | 视情况而定 | 大规模场景下可能更省钱；但 2026 年 GPU 租赁价格有所上涨 |

这些成本杠杆背后的定价结构（缓存写入溢价、长上下文悬崖式涨价、服务层级、数据驻留附加费）详见 [FinOps 与 Token 经济学](04-finops-and-token-economics.md)。

### 预算告警

```python
class BudgetManager:
    def __init__(self, daily_budget: float, alert_threshold: float = 0.8):
        self.daily_budget = daily_budget
        self.alert_threshold = alert_threshold
    
    async def check_and_alert(self):
        today_cost = await self.get_today_cost()
        utilization = today_cost / self.daily_budget
        
        if utilization >= 1.0:
            await self.alert("CRITICAL: Daily budget exceeded", today_cost)
            # 考虑启用成本控制措施
            await self.enable_rate_limiting()
        elif utilization >= self.alert_threshold:
            await self.alert("WARNING: Approaching daily budget", today_cost)
    
    async def enable_rate_limiting(self):
        # 降低吞吐量以控制成本在预算范围内
        self.rate_limiter.set_rate(
            requests_per_minute=self.calculate_safe_rate()
        )
```

务必将自有预算上限设置得远低于提供商侧的硬性配额，因为提供商配额一旦触发会对整个组织执行「故障关闭（Fail Closed）」阻断。Anthropic 的用量层级设有严格的月度消费上限，触发后会返回 HTTP 429 与 `enforced_spend_limit_reached` 错误，且直到次月 1 日（UTC）前均不返回 `retry-after`。你的告警必须在提供商切断所有业务功能之前早早触发。

---

## 监控与告警 <a id="monitoring-and-alerting"></a>

### 关键指标

```python
LLM_METRICS = {
    # 延迟
    "ttft_seconds": "Time to first token",
    "total_latency_seconds": "Total request time",
    
    # 吞吐量
    "requests_per_second": "Request rate",
    "tokens_per_second": "Token generation rate",
    
    # 资源利用率
    "gpu_utilization": "GPU compute usage",
    "gpu_memory_utilization": "GPU memory usage",
    "kv_cache_utilization": "KV cache usage",
    
    # 质量（采样评估）
    "quality_score": "LLM-as-judge score",
    "faithfulness_score": "RAG faithfulness",
    
    # 错误
    "error_rate": "Failed requests percentage",
    "rate_limit_hits": "Rate limit rejections",
    "refusal_rate": "Safety refusals by category (some are billed)",
    
    # 缓存
    "cache_hit_rate": "Share of input tokens read from the prompt cache",
    
    # 成本
    "cost_per_request": "Average cost per request",
    "daily_cost": "Total daily spend"
}
```

### 告警配置

```yaml
alerts:
  - name: high_error_rate
    condition: error_rate > 0.05
    for: 5m
    severity: critical
    
  - name: high_latency
    condition: p99_latency > 10s
    for: 5m
    severity: warning
    
  - name: cost_spike
    condition: hourly_cost > 2 * avg_hourly_cost
    for: 1h
    severity: warning
    
  - name: quality_degradation
    condition: avg_quality_score < 3.5
    for: 30m
    severity: warning
    
  - name: gpu_memory_pressure
    condition: gpu_memory_utilization > 0.95
    for: 5m
    severity: warning

  - name: generation_probe_failing
    condition: synthetic_generation_success_rate < 1.0
    for: 2m
    severity: critical
```

最后一条告警往往被团队忽略。推理引擎的 `/health` 端点只能证明 HTTP 进程还活着，并不能证明它能正常生成内容：在 0.31.0 中修复的一条 vLLM 安全公告（GHSA-4xqp-c3mv-qff7）就曾导致单个请求即可杀死引擎的输入线程，而 `/health` 仍持续返回 200，但所有生成请求全部挂死。应定期对每个副本执行带硬超时限制的合成小 Token 生成探测（Synthetic Few-token Generation），将其接入就绪探针（Readiness）以便负载均衡器摘除挂死副本，并在连续失败时触发重启。

---

## 灾难恢复 <a id="disaster-recovery"></a>

### 多提供商故障转移

```python
class MultiProviderClient:
    def __init__(self):
        self.providers = [
            OpenAIClient(),
            AnthropicClient(),
            GoogleClient()
        ]
        self.primary = 0
    
    async def generate(self, request: Request) -> Response:
        # 优先尝试主提供商
        try:
            return await self.providers[self.primary].generate(request)
        except (RateLimitError, ServiceError) as e:
            return await self.failover(request, e)
    
    async def failover(self, request: Request, original_error: Exception) -> Response:
        for i, provider in enumerate(self.providers):
            if i == self.primary:
                continue
            try:
                response = await provider.generate(request)
                # 记录故障转移事件以便监控
                self.log_failover(self.primary, i, original_error)
                return response
            except Exception:
                continue
        
        raise AllProvidersUnavailable("All LLM providers failed")
```

故障转移（Failover）的目标必须是不同的厂商，因为故障往往会同时波及同一厂商的整个服务面。OpenAI 于 2026 年 9 月 29 日发生的故障导致其 API（包括 Agents API）、ChatGPT 与 Codex 持续降级约 5 小时 20 分钟；Anthropic 的状态订阅源在 2026 年 8 月 16 日至 9 月 29 日期间也记录了至少 12 起重大或严重故障。关于错误分类、流式故障转移及对话状态陷阱，详见 [AI 网关与模型路由](03-ai-gateways-and-model-routing.md#fallback-and-reliability)。

### 模型生命周期同样是灾难恢复考量

按计划下线的模型是一种可预见的中断，而如今各平台的退役时间表既密集又互不一致：

| 风险 | 2026 年实际案例 | 控制措施 |
|------|-----------------|----------|
| 同一模型在不同平台的退役日期不同 | Claude Sonnet 4.5 于 2026 年 11 月 30 日在 Claude API 和 Foundry 退役，而 Bedrock 在 10 月 8 日将其移至 Legacy 状态并于 2027 年 4 月 8 日终止生命周期；Claude Opus 4.1 已于 8 月 5 日在 Claude API 退役，但在 Bedrock 上可运行至 2027 年 1 月 8 日，且自 10 月 8 日起适用更高的延长访问定价。相同的 Gemini ID 也存在差异：Vertex AI 将于 2026 年 11 月 19 日退役 `gemini-3.6-flash`、于 2027 年 1 月 28 日退役 `gemini-3.7-flash`（替代模型为 `gemini-3.8-flash`，未说明自动路由），而 `gemini-3.5-flash` 在 Vertex 上将保留至「2027 年 5 月 19 日或更晚」 | 模型注册表应以 `(model, platform)` 复合键索引，而非仅以模型名作为主键 |
| 闲置备援访问失效 | Bedrock 上处于 Legacy 状态的模型会禁止新客户接入，且现有客户若连续 15 天无活动也可能失去访问权限 | 按计划定期演练 DR 与季节性模型调用，而非等到故障发生时才启用 |
| 较短的通知窗口期 | 2026 年 9 月 7 日起在 Bedrock 上线的模型，其 Legacy 通知期为 6 个月或 45 天；Anthropic 提供 60 天通知期；OpenAI 宣称对 GA 模型提供 6 个月通知期，但其在 10 月 14 日的通知中仅给 GPT-4o、GPT-4o mini、GPT-4.1、GPT-4.1 mini 快照及其微调模型留出了约 3 个月时间（2027 年 1 月 14 日关停），并于 10 月 1 日以仅 20 天的通知期退役了 `gpt-5.4-cyber` | 按模型追踪通知级别；切勿按平台声明的最短保障做规划；始终备好经过验证的回退模型 |
| 开放权重托管方下线模型 | Groq 于 8 月 16 日以 60 天通知期针对免费层和开发者层退役了 Llama 3.3 70B 与 Llama 3.1 8B | 开放权重模型至少跨两家托管平台进行路由 |
| 别名静默重路由 | 自 10 月 8 日起，Google 将 `gemini-3.7-flash` 请求路由至 `gemini-3.8-flash`，将 `gemini-3.5-flash` 请求路由至 `gemini-3.6-flash`，导致请求字符串看似仍可用但底层模型已发生变更；DeepSeek 在 9 月宣布随后又撤回了一次 `deepseek-v4-pro` 重路由 | 固定带日期后缀的模型快照；当响应返回的模型 ID 发生变化时触发告警 |

### 优雅降级

```python
class GracefulDegradation:
    def __init__(self):
        self.cache = ResponseCache()
        self.fallback_responses = FallbackResponses()
    
    async def handle_outage(self, request: Request) -> Response:
        # 第 1 级：尝试命中缓存
        cached = await self.cache.get_similar(request.query)
        if cached and cached.similarity > 0.9:
            return Response(
                content=cached.response,
                metadata={"source": "cache", "degraded": True}
            )
        
        # 第 2 级：尝试返回预设兜底响应
        fallback = self.fallback_responses.get(request.intent)
        if fallback:
            return Response(
                content=fallback,
                metadata={"source": "fallback", "degraded": True}
            )
        
        # 第 3 级：优雅报错
        return Response(
            content="I am currently experiencing issues. Please try again later or contact support.",
            metadata={"source": "error", "degraded": True}
        )
```

---

## AI 加速器格局

2026 年硬件格局的演进速度超过了 AI 基础设施建设史上的任何时期。各家公布的算力建设计划累计已达**超过一万亿美元的云支出承诺**，供应链不再由单一厂商主导，最大的买家正在自研推理专用芯片，而截至 10 月，真正的刚性瓶颈已不再是芯片设计，而是内存与电力。本节为资深架构师提供一份可用于容量规划讨论的现况快照；文中的时间节点非常关键，因为这个市场每个季度都会重新定价。

### NVIDIA：Vera Rubin NVL72 与 Blackwell Ultra

**Vera Rubin NVL72** 是新一代旗舰产品。NVIDIA 于 2026 年 5 月 31 日宣布全面量产爬坡；到 8 月 26 日财报发布时，Rubin 机架已在 CoreWeave、Google Cloud、Microsoft Azure、OCI 和 Nebius 上线运行（[NVIDIA Vera Rubin NVL72](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/)）；10 月 27 日，Oracle Cloud Infrastructure 正式全面开放 Vera Rubin NVL72 与 Vera CPU 实例（[NVIDIA 与 Oracle](https://nvidianews.nvidia.com/news/nvidia-and-oracle-expand-nvidia-vera-rubin-to-multi-gigawatt-scale-and-bring-nvidia-vera-cpu-to-oracle-cloud-infrastructure)）。**B300**（“Blackwell Ultra”）于 2025 年 3 月发布，合作伙伴系统自 2025 年下半年起陆续交付（[NVIDIA 新闻稿](https://nvidianews.nvidia.com/news/nvidia-blackwell-ultra-ai-factory-platform-paves-way-for-age-of-ai-reasoning)），NVIDIA 在截至 2025 年 10 月 26 日的财季中将其称为跨越所有客户类别的主力架构（[2026 财年第三季度 CFO 评论](https://s201.q4cdn.com/141608511/files/doc_financials/2026/Q326/Q3FY26-CFO-Commentary.pdf)）。它目前已是大规模部署的主力机型。

| 规格 | Vera Rubin NVL72 | B300 / GB300 NVL72 |
|------|------------------|---------------------|
| 单 GPU HBM 容量 | 288 GB HBM4，带宽 19.2 TB/s | 288 GB HBM3e，带宽约 8 TB/s |
| 整机架配置 | 72 颗 Rubin GPU + 36 颗 Vera CPU | 72 颗 Blackwell Ultra GPU + 36 颗 Grace CPU |
| 单机架总 HBM | 20.7 TB，总带宽约 1,400 TB/s | 约 20 TB，总带宽最高 576 TB/s |
| 单机架 NVLink 聚合带宽 | 216 TB/s | 约 130 TB/s |
| 单机架峰值 FP4 算力 | 3,600 PFLOPS NVFP4 推理算力（单 GPU 50 PFLOPS） | 1,440 PFLOPS 稀疏，1,080 PFLOPS 稠密（单 GPU 稠密约 15 PFLOPS） |
| 交付状态 | 2026 年 5 月 31 日起全面量产爬坡；2026 年 10 月 27 日起在 OCI 正式全面可用（GA） | 2025 年下半年起出货；截至 2025 年 10 月财季已成为 NVIDIA 的主力架构 |

同样是每颗 GPU 288 GB 显存，但带宽大幅跃升：Rubin 的优势主要体现在解码密集型（Decode-heavy）与长上下文（Long-Context）服务中，而非单 GPU 的模型容量提升。

其战略定位是“AI 工厂（AI Factories）”：NVL72 作为一个连贯的 NVLink 域推理与训练单元的最小交付单位进行销售，而不是以单卡形式出售。对于前沿模型训练以及规模最大的推理模型工作负载，NVL72 级别机架（当前是 GB300，随着爬坡推进将过渡到 Rubin）是默认选择。

解读成本数据时必须结合其工作负载运行点（Operating Point）。NVIDIA 宣称 Rubin 的每百万 Token 成本仅为 GB200 NVL72 的十分之一（厂商数据）。SemiAnalysis 在 DeepSeek V4 Pro 上进行的 AgentX 基准测试表明，答案在很大程度上取决于 SLO 与持有模式：在自有采购成本模型下，当单用户速度要求为 170 tok/s 时，Rubin 的单位总拥有成本（TCO）吞吐量约为 GB300 的 67 倍；但在 3 年租赁成本模型下，当 P90 目标为 80 tok/s 时，同等成本仅比 GB300 多产出约 62% 的 Token（分析机构数据）。首批独立评测结果则更加冷静：Artificial Analysis 的 AA-AgentPerf Agent 基准测试（10 月 15 日）显示，视模型不同，Rubin 的每兆瓦峰值吞吐量仅为 GB300 的 **1.14 倍至 1.45 倍**（DeepSeek V4 Pro 为 1.14 倍，DeepSeek V4.1 Flash 为 1.45 倍），大幅领先仅出现在极高单用户输出速度的场景下。请将任何惊人的倍数都视为曲线上的某一个点。务必在你的目标 SLO 下，基于吞吐量与交互性（Throughput-versus-Interactivity）帕累托曲线（Pareto Curve）对比加速器，绝不能只看 batch-1 的宣传峰值。

权衡取舍依然如故：最高的绝对性能、最高的绝对价格，以及最深的软件锁定。CUDA、NCCL 和 TensorRT-LLM 全部以 NVIDIA 为前提。一旦围绕它们进行架构设计，你就做出了长期绑定。

### 跨芯片预填充与解码（Cross-Chip Prefill and Decode）

2026 年追求极致低延迟的主流模式是将单个请求拆分到两类芯片上执行：计算密集型的预填充（Prefill）阶段使用 HBM 容量充裕的 GPU 或加速器，解码（Decode）阶段则交由带宽优化型芯片处理。

- **NVIDIA Groq 3 LPX** 于 2026 年 8 月 24 日进入全面量产：每个机架包含 256 颗 LPU 和 128 GB SRAM，Nebius 为首发云厂商。与 Vera Rubin 搭配时，NVIDIA 支持 Rubin 负责 Prefill 加 LPX 负责 Decode、Attention-FFN 拆分，以及将 LPX 用作投机采样草稿模型（Speculative Drafter）。局限在于容量：据 The Register 估算，由于 SRAM 容量较小，单个 LPX 机架在 100K Token 输入下的上限约为 batch 12，这也是极致低延迟层级需要单独定价的原因。该技术源于 NVIDIA 与 Groq 签署的非独家授权协议（2025 年 12 月 24 日；条款未公开，据报道金额约 170 亿至 200 亿美元，且有报道称美国司法部已介入调查）。GroqCloud 仍保持独立运营，并于 2026 年 8 月 17 日以 35 亿美元估值完成了 3.5 亿美元 A 轮融资。
- **AWS Trainium + Cerebras**（2026 年 3 月 13 日公布）：使用 Trainium 服务器执行 Prefill，Cerebras CS-3 系统执行 Decode，两者通过 EFA 互联，并仅通过 Amazon Bedrock 提供服务。
- **AMD Helios + Cerebras**（2026 年 7 月 23 日公布）：Helios 机架负责 Prefill，晶圆级引擎（Wafer-Scale Engine）负责 Decode，计划于 2026 年下半年率先通过 Cerebras Cloud 提供（已公布计划）。
- **Intel + SambaNova**（2026 年 4 月 8 日发布架构蓝图）：GPU 负责 Prefill，SambaNova RDU 负责 Decode，Xeon 6 负责 Agent 工具执行。SambaNova 并未被收购；其于 2026 年 7 月 8 日以 110 亿美元估值完成了 10 亿美元首轮交割融资。

```mermaid
flowchart LR
    R["请求"] --> P["Prefill 池<br/>HBM 加速器：Rubin、Helios、Blackwell、Trainium"]
    P -->|"KV Cache 传输<br/>70B BF16 模型 10K Token 约需 3 GB"| D["Decode 池<br/>带宽优化：LPX、Cerebras WSE、SambaNova RDU"]
    D --> S["流式输出 Token"]
```

核心设计问题在于 KV 传输开销是否会抵消收益。BF16 精度下的 Llama-3.1-70B 每个 Token 需存储 320 KiB 的 KV 数据，因此一个 10K Token 的 Prompt 需要向 Decode 传输约 3 GB 数据，在 400 Gb/s 网络下会给 TTFT 增加大约 65 ms 的延迟。只有当拆分架构能够提升**有效吞吐（Goodput）**（即同时满足 TTFT 与 Token 间延迟 SLO 的请求速率）而非单纯的峰值吞吐量时，分离式部署才真正划算。

### AMD MI455X 与 Helios 机架

[AMD MI400 系列](https://www.amd.com/en/products/accelerators/instinct/mi400.html)是当下具备可信度的第二选择；主力量产型号为 **MI455X**，集成于 72 颗 GPU 的 **Helios** 机架中。

| 规格 | MI455X / Helios |
|------|-----------------|
| 显存 | HBM4，单 GPU **432 GB** |
| 显存带宽 | 单 GPU 23.3 TB/s |
| 峰值 FP4 算力 | 单 GPU 约 40 PFLOPS MXFP4；单 Helios 机架 2.9 exaFLOPS |
| 整机架方案 | **Helios**：72 颗 MI455X GPU、18 颗 EPYC Venice CPU、Pensando 网络 |
| 软件栈 | ROCm 10.x（2026 年 8 月 26 日发布 10.0.0；10 月 5 日发布支持 PyTorch 2.14.0 的 10.1.0），支持 PyTorch / vLLM / SGLang；vLLM 0.33.0 默认基于 ROCm 10.0 构建。请查阅 AMD 兼容性矩阵确认 MI455X 支持状态，因为 10.0 硬件列表仅列出了 MI355X |

单 GPU 432 GB 显存是最核心的亮点：比 B300 和 Rubin 的 288 GB 高出 50%，同时显存带宽与 FP4 算力也与 Rubin 基本持平。对于 MoE 服务（核心瓶颈在于将专家权重常驻显存）以及 KV Cache 占比较高的长上下文负载而言，这一显存优势实打实有效。AMD 也已补齐了大部分软件短板；ROCm（在 2026 年 8 月从 7.14 跃升至如今的 10.x）已不再像 2023 年那样成为一票否决项，量化权重检查点（Checkpoint）如今也能跨厂商迁移（在 AMD 上加载时，SGLang 会将 NVFP4 检查点重量化为 MXFP4）。

前沿实验室已经下单押注。AMD 表示 Helios 已投入生产（2026 年 7 月 23 日），Anthropic 于 7 月 22 日达成协议，计划部署最高 2 GW 的 MI450 系列 GPU，其中首个吉瓦将从 2027 年上半年起上线。在 2026 年第三季度财报说明（11 月 3 日）中，AMD 表示已在当季开始大批量出货 MI455X，包括 Anthropic、Meta、Microsoft、OpenAI 和 Oracle 在内的首批客户迅速完成了首批 Helios 机架的上线运行；数据中心营收创下 85 亿美元的新高，AMD 预计随着 HPE、Dell、Lenovo、Supermicro 及其他 OEM 和 ODM 合作伙伴开始交付系统，第四季度 Helios 部署量将大幅增长（公司披露数据）。目前的主要制约因素仍是**大规模部署成熟度**：少数头部客户手里的首批机架并不等同于面向所有人的充沛现货，因此规划时应将 OEM 供应的 AMD 算力预期放在 2026 年底，而真正的大规模放量则在 2027 年。超大规模云厂商（Meta、Microsoft、Oracle Cloud）目前均在运行混合异构集群。

### Google TPU 与定制推理芯片

Google、OpenAI 和 Meta 现已将训练芯片与推理芯片拆分开来，而 AMD 则通过收购切入固化模型（Fixed-Model）推理市场：

| 归属方 | 芯片型号 | 状态 | 备注 |
|-------|---------|------|------|
| Google | TPU7x (Ironwood) | 2026 年 3 月 31 日正式全面可用（GA） | TPU 8t（训练）与 8i（推理）于 2026 年 4 月发布。2026 年 10 月 27 日，Oracle 与 Google 宣布 OCI 将于 2027 自然年起提供这两款芯片（已排期），使其成为 Google 之外首个提供 TPU 的超大规模云平台；价格与可用区尚未披露 |
| OpenAI（与 Broadcom 合作） | Jalapeño | 2026 年底出货，2027 年放量（已公布） | 仅用于推理；单芯片 13.4 PFLOPS MXFP4 算力与 216 GB HBM4（数据来源：The Register、Hot Chips） |
| Meta | MTIA 400 | 2026 年 8 月于 Hot Chips 披露 | 主打训练；12 PFLOPS MXFP4 算力、288 GB HBM3e（数据来源：The Register）；面向推理的 MTIA 450 预计 2027 年推出 |
| AMD (Taalas) | 硬件固化模型 ASIC（Hardwired-model ASICs） | 2026 年 8 月 6 日宣布收购；预计第四季度完成交割（尚待监管批准） | 将权重直接蚀刻进硅片：Taalas HC1 运行 Llama 3.1 8B 达到约 17,000 tok/s（厂商数据）；任何超出 LoRA 规模的改动都需要重新流片 |

Taalas 代表了灵活性与效率权衡的极端一端：它仅适用于单一、长期稳定且调用量极高的模型。

### AWS Trainium3 与 Anthropic 超千亿美元协议

2026 年 4 月 20 日，Anthropic 与 Amazon 宣布了一项**最高 5 吉瓦（GW）**算力容量的合作协议，用于训练和服务 Claude，底层依托 Trainium：Anthropic 承诺在**十年内向 AWS 支出超过 1,000 亿美元**，Amazon 则投资 50 亿美元并计划后续追加最高 200 亿美元。Anthropic 表示，到 2026 年底将有接近 1 GW 的 Trainium2 与 Trainium3 算力上线（[Anthropic 官方公告](https://www.anthropic.com/news/anthropic-amazon-compute)）。

关键参数：

| 规格 | Trainium3 |
|------|-----------|
| 制程工艺 | 3nm |
| 系统配置 | **Trn3 UltraServer**，单系统 **144 颗芯片** |
| 相对 T2 峰值性能 | 目标工作负载下 **约 4.4 倍** |
| 显存 | HBM3e |
| 互联网络 | UltraServer 内部采用 NeuronLink；集群间采用 EFA |

战略意义在于：AWS 如今拥有了一套具备可信度的全栈垂直整合 AI 基础设施（Trainium 芯片 + Annapurna 网络 + EC2 + Bedrock）。对于基于 Anthropic 模型的推理密集型工作负载，其性价比可与 H200 级别的 NVIDIA 硬件相抗衡。

约束条件在于：Trainium 运行的是 **AWS Neuron SDK**，而非 CUDA。迁移技术栈意味着需要重写算子核（Kernel）、重新验证数值精度并重新调优批处理策略。在大规模场景下物有所值，但在小规模场景下改造成本较高。

### Cerebras IPO（2026 年 5 月）

Cerebras 于 2026 年 5 月 13 日将 IPO 发行价定为 **每股 185 美元**，募资约 **55 亿美元**。5 月 14 日开盘报 350 美元，公司估值一度突破 1,000 亿美元，首日收盘价为 311.07 美元，对应估值约 **670 亿美元**（[SiliconANGLE](https://siliconangle.com/2026/05/13/cerebras-stock-almost-doubles-initial-offering-price-biggest-tech-ipo-years-raised-55b/)）。

围绕其发生的市场格局变化：

- **AWS 与 Cerebras 达成合作**，发生在 IPO 前两个月（[Amazon 官方公告](https://press.aboutamazon.com/aws/2026/3/aws-and-cerebras-collaboration-aims-to-set-a-new-standard-for-ai-inference-speed-and-performance-in-the-cloud)）。公布的方案是通过 Bedrock 销售的跨芯片拆分服务（Trainium 负责 Prefill，CS-3 负责 Decode），承诺“在未来几个月内”上线，AWS 还表示开源权重模型与 Amazon Nova 将于 2026 年晚些时候登陆 Cerebras 硬件。在基于该方案进行架构设计前，请先核实当前 Bedrock 的实际可用性。
- 对于主技术栈基于 GPU、希望在不迁移代码的情况下获得延迟优势的团队而言，Cerebras Cloud API 已被广泛用作快速接入的第二供应商。

IPO 之后，晶圆级芯片已不再是实现极高单用户输出速度的唯一路径。OpenAI 曾在 Cerebras 上为部分客户预览过 **GPT-5.6 Sol Ultrafast**，输出速度最高达 750 tok/s（按层边界在多台 CS-3 系统间进行流水线并行），但 NVIDIA 表示 GPT-6 Astra 的 Ultrafast 层级运行在 Blackwell GPU 上（目前 Ultrafast 已在 GPT-6.1 Sol 上向所有 API 用户开放）；此外，在 Artificial Analysis 的一次测试中，NVIDIA LPX 在 100K 上下文下运行 Gemma 4 31B 达到约 3,400 output tok/s，而 Cerebras 为 882 tok/s（据 The Register 报道）。Cerebras 于 2026 年 8 月 18 日发布了 **CS-4**（每套系统搭载三颗 WSE-3 Turbo 处理器），并表示首批交付将于 2026 年第三季度启动；同时还公布了将于 2027 年推出的 CS-5。在围绕这两款硬件制定规划前，请先确认实际交付进度。应将“最快单用户 Token 生成速度”视为一个竞争激烈、单独定价的细分层级，而非单一厂商垄断的利基市场。

这次 IPO 具有深远的结构性意义，因为它改变了行业融资逻辑：非 NVIDIA 推理芯片厂商如今拥有了通往公开资本市场的清晰路径，这将降低后续入局者的融资成本。

### Tenstorrent Galaxy Blackhole

[Tenstorrent Galaxy](https://tenstorrent.com/hardware/galaxy) 于 **2026 年 4 月 28 日** 正式全面可用（GA）（[Tenstorrent 官方公告](https://tenstorrent.com/newsroom/tenstorrent-enables-ai-at-scale-with-industry-leading-performance)）。

| 规格 | Galaxy Blackhole |
|------|------------------|
| 单服务器配置 | **32 颗 Blackhole 芯片** |
| 单芯片架构 | RISC-V 核心与 Tensix 计算单元（Tiles） |
| 峰值 BlockFP8 算力 | 单服务器 **约 23 PFLOPS** |
| 显存 | 1 TB GDDR6（带宽 16 TB/s），外加 6.2 GB 片上 SRAM |
| 目录价格 | 2026 年 10 月 Tenstorrent 产品页显示 32 芯片服务器起售价为 **$160,000**；4 月发布公告中同一 32 芯片、23 PFLOPS 配置的起售价曾列为 $110,000 |
| 架构特性 | 全开放 RISC-V 控制面、开源固件、开源编译器 |

开源 RISC-V 方案对两类受众尤为关键：

- **超大规模云厂商与主权云（Sovereign Clouds）**：希望拥有一套非 CUDA 技术栈，并对固件和工具链具备完全可见性。
- **研究实验室**：需要编写定制算子核，却受困于 CUDA 闭源底层限制的团队。

即便以 16 万美元计算，一台 Galaxy 服务器的成本也只是 NVL72 级别机架的一小部分。它并非前沿大模型训练的竞争者，而是推理与轻量微调领域的有力竞争者——只要模型能装入其显存，它就能凭借硬件成本优势胜出。

### Stargate 与云算力承诺的规模

算力格局的竞争已不再仅仅关乎芯片本身，更关乎承载它们的机房建筑与基础设施。

- **Stargate**（OpenAI 与 Oracle、SoftBank 合作的基础设施平台）在 2025 年 9 月新增五个美国站点并入德克萨斯州阿比林（Abilene）旗舰园区后，规划容量已接近 **7 GW**、规划投资超过 **4,000 亿美元**，整体目标为 **5,000 亿美元、10 GW**（[OpenAI 官方公告](https://openai.com/index/five-new-stargate-sites/)）。
- 汇总所有合作伙伴在内，Sam Altman 披露 OpenAI 在未来八年内的数据中心总承诺支出约为 **1.4 万亿美元**（2025 年 11 月，[TechCrunch](https://techcrunch.com/2025/11/06/sam-altman-says-openai-has-20b-arr-and-about-1-4-trillion-in-data-center-commitments/)）。

给资深工程师的架构启示：**已公布的吉瓦（GW）数并不等于可交付的吉瓦数**。Jefferies 的一份估算（由 The Register 于 2026 年 9 月 30 日转引）指出，2026 年美国数据中心实际部署规模约为 16–18 GW，2027 年的现实上限仅在 20 GW 出头，受限于先进封装产能与电力供应。Micron 表示 HBM 与 DRAM 的需求直到 2028 年都将持续超过供给（据 The Register 报道），因此真正卡住加速器供应脖子的是内存而非逻辑芯片，这同时推高了使用主机 DRAM 进行 KV Cache 卸载（Offload）层级的成本。地方政治如今也成为一项制约因素：2026 年 11 月 3 日，全美 10 个州共有 41 次地方公投涉及 AI 数据中心建设，选民仅支持了其中 1 次（Scientific American 统计），其中缅因州 Wells 市通过了溯及既往的 180 天暂停令，堪萨斯州 Emporia 市则通过了建设禁令。如果你计划自建 GPU 算力集群，选址审批必须列入项目关键路径。

供需挤压已直接体现在租赁价格上。Silicon Data 的 B200 价格指数截至 9 月初年内累计上涨 27.6%，随后在 2026 年 11 月 1 日报每 GPU 小时 $6.50，11 月 5 日升至 $6.70，较 10 月 7 日的 $5.88 上涨约 14%（11 月 5 日其他型号报价：B300 持平于 $7.56，H200 为 $3.51，H100 为 $2.97；请查阅每日报价表，因为指数页面 FAQ 中展示的是未及时更新的“当前”价格）。同期，按 Token 计费的 API 价格却在持续下跌（GPT-6 Sol 于 9 月 22 日发布，定价为每百万 Token $2/$10，低于 GPT-5.6 Sol 目录价 $5/$30；10 月 Claude Haiku 5.5 上线定价 $0.10/$0.50，GPT-6.1 Terra 定价 $1/$5）。因此，2026 年租卡自托管的盈亏平衡点进一步向 API 倾斜。与 GPU 价格每季度都在下跌的时代相比，多厂商、多区域的算力容量合约如今变得前所未有地重要。

### 三层集群算力策略

```mermaid
flowchart TD
    A["生产环境 AI 工作负载"] --> B{"主导约束是什么？"}
    B -->|"前沿训练、最大 FLOPS、NVLink 一致性"| C["Tier 1：训练与重型计算"]
    B -->|"每 Token 成本、吞吐量、MoE 服务"| D["Tier 2：高吞吐推理"]
    B -->|"边缘侧、低延迟、主权合规、开放技术栈"| E["Tier 3：边缘与专用场景"]

    C --> C1["Vera Rubin 与 GB300 NVL72 机架"]
    C --> C2["用于 MoE 训练的 MI455X Helios 机架"]
    C --> C3["Google Cloud 上的 TPU7x Ironwood"]

    D --> D1["用于 Anthropic 负载的 Trainium3 UltraServer"]
    D --> D2["用于显存受限型推理的 MI455X"]
    D --> D3["极致低延迟场景采用 GPU/Trainium Prefill + LPX/Cerebras Decode"]

    E --> E1["用于低成本推理的 Tenstorrent Galaxy"]
    E --> E2["端侧采用 Apple Silicon / 消费级 GPU"]
    E --> E3["针对单一稳定高并发模型采用硬件固化 ASIC"]
```

| 层级 | 适用工作负载 | 默认硬件选型 | 选型原因 |
|------|-------------|-------------|---------|
| **Tier 1：训练与重型计算** | 前沿模型训练、重度推理模型服务、数万亿参数 MoE | **Vera Rubin NVL72**、**GB300 NVL72**、**MI455X Helios**、**TPU7x** | 需要 NVLink 级别的一致性互联与最大规模的 HBM 显存池 |
| **Tier 2：高吞吐推理** | API 产品、RAG 后端、Agent 平台 | **Trainium3**、**MI455X**、**B300**，极致低延迟切片采用跨芯片 Prefill/Decode（**Rubin + LPX**，以及已公布的 **Trainium + Cerebras** 与 **Helios + Cerebras**） | 针对 SLO 下的有效吞吐（Goodput）与可预测的 P99 延迟进行优化，通常需针对 MoE 特性调优 |
| **Tier 3：边缘与专用场景** | 延迟敏感型、主权合规要求、强制开源固件、极低总支出 | **Tenstorrent Galaxy**、**Apple Silicon**、消费级 GPU、硬件固化模型 ASIC | 追求性价比（$/perf）、开放技术栈、数据与算力合规本地化 |

2026 年最核心的架构认知：**如今没有任何资深架构师会再围绕单一厂商设计严肃的 AI 产品**。算力供给争夺过于激烈，价格变化过于迅速，而且单一厂商技术栈内部的故障模式具有极强的相关性。多厂商（Multi-Vendor）已成为新的默认准则。

### 容量规划核心要点

- 像重视 FLOPS 算力一样，围绕**单加速器显存容量**进行规划。MoE 推理的瓶颈在于专家权重常驻显存，同时显存如今也是供应链的刚性约束。
- 将 **CUDA 锁定视为一项真实成本**。ROCm 10.x 已足以胜任大多数生产环境推理；Neuron 足以支撑 Anthropic 及愿意投入迁移工作的团队；开放式 RISC-V 足以满足成本敏感型推理场景。
- 如今云厂商选择在很大程度上反向决定了芯片选择。AWS = Trainium + NVIDIA，外加已公布的 Cerebras 方案。Microsoft = NVIDIA + Maia。Google = TPU7x + NVIDIA（首批上线 Vera Rubin 的云厂商之一）。Oracle = 大规模 NVIDIA 集群（10 月 27 日起全面开放 Vera Rubin NVL72），外加自 2027 年起提供的 Google TPU 8t 与 8i（已排期）——因此从 2027 年起，使用 TPU 不再必然绑定 Google Cloud。各大实验室也在自研芯片：OpenAI 使用 NVIDIA，已上线首批 AMD Helios 机架（据 AMD 11 月 3 日披露），并计划自 2026 年底起部署自研的 Jalapeño（已公布）。
- **API 每 Token 成本仍在持续下降**（在同等能力水平下，a16z 的 [LLMflation 分析](https://a16z.com/llmflation-llm-inference-cost/)测算截至 2024 年每年约下降 10 倍），但 **2026 年 GPU 每小时租赁价格却在上涨**。9 月 7 日的数据显示，B200 的 12 个月长约价为每 GPU 小时 $5.39，低于 3 个月短约价的 $5.73（Silicon Data），因此签订长约如今成了更便宜的租赁方式，这与过去“等待竞价实例（Spot）降价”的传统假设完全相反。
- 在你的交互性 SLO 下，**基于 Agent 真实流量特征的帕累托曲线评估硬件**（多轮对话、长上下文、高前缀复用率）。出于同样的原因，MLPerf Inference v6.1（2026 年 9 月 16 日）也新增了端到端 RAG 与边缘 Agent 基准测试。

---

## 面试高频题

### 问：如何为每日 100 万次 LLM 查询设计基础设施？

**高分回答：**

“每日 100 万次查询折合平均约每秒 12 次查询（QPS），峰值可能高出 3–5 倍。我的设计方案如下：

**系统架构：**
- 负载均衡器：将流量分发至多个 API 端点
- 模型路由（Model Router）：用于成本优化（将简单查询路由到更便宜的模型）
- Redis 缓存：缓存高频查询结果
- 基于队列的处理机制：承接异步工作负载

**在此规模下，成本优化至关重要：**
- 将 60–70% 的简单查询路由至小模型（例如 GPT-6 Luna，或将 Prompt 控制在 100K Token 定价阈值以内的 Claude Haiku 5.5）
- 保持静态前缀稳定以命中模型厂商的 Prompt 缓存（Prompt Caching），并叠加语义缓存（Semantic Caching，目标命中率 30% 以上）
- 对非紧急请求使用 Batch 或 Flex 层级（享 50% 折扣）
- 在这一体量下，针对高并发、窄领域的任务，自托管已具备成本竞争力

**可靠性保障：**
- 多供应商架构，支持跨厂商的自动故障转移（Failover），而不仅仅是跨模型切换
- 按用户维度进行限流（Rate Limiting），防止滥用
- 基于队列的架构，用于削峰填谷、应对流量突增
- 当供应商不可用时执行优雅降级（Graceful Degradation）

**可观测性与监控：**
- 实时成本追踪与预算告警
- 延迟分位数监控（P50、P95、P99）
- 持续抽样评估输出质量指标
- 错误率与限流触发率追踪

按每日 100 万次查询、每次 2K 输入 Token 和 2K 输出 Token 估算，使用定价 $2/$10 的中端模型（GPT-6 Sol 或 Claude Sonnet 5.5 目录价）每日成本约为 2.4 万美元：其中输入 4,000 美元、输出 2 万美元。若将 65% 流量路由至 GPT-6 Luna（$0.10/$0.50），日成本可降至约 9,000 美元；稳定静态前缀命中缓存还能进一步压低输入费用占比。在这里，输出费用占据账单大头，因此限制输出长度是下一个关键优化杠杆。”

### 问：什么时候选择自托管，什么时候使用 API 供应商？

**高分回答：**

“我的决策框架综合考量以下几项因素：

**以下情况选择 API 供应商：**
- 业务体量低于每月 100 万次查询（成本拐点之下）
- 上线时间（Time-to-Market）至关重要
- 团队缺乏 GPU 基础设施运维专业能力
- 希望第一时间用上最新前沿模型
- 工作负载波动大且难以预测

**以下情况选择自托管：**
- 数据不允许离开自有基础设施（合规与安全要求）
- 业务体量超过每月 1,000 万次查询（具备显著成本节约空间）
- 需要 P99 延迟低于 100 ms
- 需要定制模型权重或进行深度微调
- 希望对模型行为拥有完全控制权

**混合架构往往效果最佳：**
- 高并发且可预测的工作负载采用自托管
- 流量峰值与专项能力需求调用外部 API
- 将外部 API 作为自托管故障时的兜底降级方案

自托管的隐性成本包括：GPU 采购或租赁费用、运维工程人力投入、模型版本更新、监控基础设施建设，以及为推理引擎打补丁——如今推理引擎每隔几周就会发布安全公告。基础设施层面至少需要按 1–2 名专职工程师来核算成本。此外，2026 年的市场行情也对租卡自建并不友好：GPU 小时租金上涨，而小尺寸 API 模型价格已降至每百万 Token $0.10/$0.50（GPT-6 Luna、Claude Haiku 5.5），在路由与分类等场景下比大多数自托管开源权重模型还要便宜。如今，选择自托管更多是出于数据合规控制、低延迟或深度定制需求，而非单纯为了省钱。”

### 问：如何为现有集群评估一款新的加速器或推理服务平台？

**高分回答：**

“我不会从厂商宣传的峰值吞吐（Tokens per second）入手，那通常是生产环境中根本不会出现的 batch-1 数据。我会按以下步骤评估：

1. **回放真实的业务流量特征。** Agent 工作负载具有多轮交互、长上下文和高前缀复用率的特点，因此我会采用线上轨迹回放（Trace Replay）或类似 SemiAnalysis AgentX 的 Agent 基准测试，而不是合成的单轮压测负载。
2. **绘制帕累托曲线（Pareto Curve）。** 绘制总吞吐量与单用户交互速度之间的关系曲线，并在我的目标 SLO 处读取指标。同样是 Rubin 对比 GB300，在自有成本模型、单用户 170 tok/s 下可达约 67 倍单位 TCO 吞吐，而在 3 年租赁、80 tok/s P90 目标下仅约 1.6 倍（分析机构数据），Artificial Analysis 的独立 AA-AgentPerf 实测每兆瓦峰值吞吐更只有 1.14 至 1.45 倍。工作负载运行点与成本核算口径决定了最终结论。
3. **优先核查显存约束：** 核算目标并发下的模型权重加 KV Cache 占用、MoE 架构的专家常驻显存需求；若采用分离式部署，还需计算池间 KV Cache 传输开销（70B BF16 模型每 10K Token Prompt 约需传输 3 GB）。
4. **评估软件栈的真实开销。** 算子核（Kernel）成熟度足以颠覆硬件对比结果：NVIDIA 自家的 Dynamo 配方在某个模型上曾出现 BF16 比运行在 Marlin 核上的 NVFP4 快 80% 的情况。我一定会用生产环境实际打算部署的引擎版本进行测试。
5. **评估供应链与厂商锁定风险：** 考察交付排期、租赁合约期限结构、第二供应商备选方案，以及需要绑定的 CUDA 专有代码比例。

最后，在做出任何算力容量采购承诺之前，我会先切出一小部分生产环境的影子流量（Shadow Traffic）跑实测验证。”

---

## 参考资料

- vLLM： https://docs.vllm.ai/
- SGLang： https://github.com/sgl-project/sglang
- TensorRT-LLM： https://github.com/NVIDIA/TensorRT-LLM
- NVIDIA Dynamo： https://github.com/ai-dynamo/dynamo
- Text Generation Inference（已进入维护模式）： https://github.com/huggingface/text-generation-inference
- NVIDIA Vera Rubin NVL72： https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/
- NVIDIA Groq 3 LPX： https://nvidianews.nvidia.com/news/nvidia-groq-3-lpx-now-in-full-production-with-world-class-speed-for-agentic-ai
- SemiAnalysis，《Vera Rubin NVL72 agentic inference》： https://newsletter.semianalysis.com/p/vera-rubin-nvl72-agentic-inference
- Artificial Analysis，《Vera Rubin NVL72 on AA-AgentPerf》： https://artificialanalysis.ai/articles/vera-rubin-nvl72-agentperf
- vLLM 安全公告 GHSA-4xqp-c3mv-qff7（`/health` 返回健康但推理引擎挂起）： https://github.com/vllm-project/vllm/security/advisories/GHSA-4xqp-c3mv-qff7
- Amazon Bedrock 模型生命周期： https://docs.aws.amazon.com/bedrock/latest/userguide/model-lifecycle.html
- Vertex AI 模型版本与下线日期： https://docs.cloud.google.com/vertex-ai/generative-ai/docs/learn/model-versions
- AMD ROCm 发布说明： https://rocm.docs.amd.com/en/latest/about/release-notes.html
- AMD 2026 年第三季度准备发言稿（2026 年 11 月 3 日）： https://newsroom.amd.com/documents/2026/11/84f4476b-f064-4f0f-957c-fe484853e178.pdf?download=1
- Oracle 与 Google，Oracle Cloud Infrastructure 上线 TPU（2026 年 10 月 27 日）： https://www.googlecloudpresscorner.com/2026-10-27-Oracle-Brings-Google-TPUs-to-Oracle-Cloud-Infrastructure
- Scientific American，2026 年数据中心地方公投结果： https://www.scientificamerican.com/article/2026-election-results-show-widespread-opposition-to-ai-data-centers/
- Silicon Data 租赁价格指数： https://www.silicondata.com/products/silicon-index/b200 （另有 /b300、/h200、/h100）
- OpenAI 定价： https://developers.openai.com/api/docs/pricing
- Anthropic 定价： https://platform.claude.com/docs/en/about-claude/pricing

---

*下一节：[LLM 应用的 CI/CD](02-cicd.md)*
