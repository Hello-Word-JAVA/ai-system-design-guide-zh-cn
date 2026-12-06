# 可靠性模式

生产级 LLM 系统需要超越基础重试逻辑的可靠性模式。本章探讨用于构建高弹性 AI 应用的进阶可靠性模式。

## 目录

- [可靠性挑战](#reliability-challenges)
- [重试模式](#retry-patterns)
- [熔断器](#circuit-breaker)
- [舱壁模式](#bulkhead-pattern)
- [超时策略](#timeout-strategies)
- [优雅降级](#graceful-degradation)
- [多供应商故障转移](#multi-provider-failover)
- [面试问题](#interview-questions)
- [参考资料](#references)

---

## 可靠性挑战 <a id="reliability-challenges"></a>

### LLM 特有的故障模式

| 故障模式 | 原因 | 影响 |
|----------|------|------|
| 速率限制（Rate Limiting） | 配额耗尽、流量爬坡过快 | 请求被拒绝 |
| 消费上限（Spend Cap） | 达到月度预算上限 | 返回 429 错误，在上限重置或调高前任何重试都无法恢复 |
| 超时（Timeouts） | 生成耗时过长、网络问题 | 响应缓慢或失败 |
| 供应商宕机（Provider Outage） | 基础设施故障 | 服务完全不可用 |
| 质量退化（Quality Degradation） | 模型更新（有时在同一模型 ID 下静默进行）、SDK 默认模型变更、高负载 | 输出质量下降但无报错 |
| 模型下线（Model Retirement） | 某个模型 ID 的计划内关停（例如 `claude-sonnet-4-5-20250929` 于 2026 年 11 月 30 日下线） | 在提前公告的日期后出现硬性失败（Anthropic 至少提前 60 天通知；OpenAI 对正式版模型提前 6 个月，对预览版模型最短仅提前两周） |
| 安全拒答（Safety Refusal） | 供应商安全分类器拒绝该请求 | 返回 HTTP 200 但内容为空，表面看似请求成功 |
| 上下文溢出（Context Overflow） | 输入过大 | 请求失败 |
| 格式错误输出（Malformed Output） | 生成过程出错 | 解析失败 |

上述表格中有两类情况极易被忽视，因为它们不会抛出任何异常。**静默质量变化**会发生在稳定的模型 ID 之下：GPT-6 Sol 和 GPT-6 Luna 于 2026 年 9 月 22 日上线时存在一个图像编码缺陷，导致图像理解与计算机操控（Computer Use）能力下降；OpenAI 于 9 月 25 日在不发布新快照的情况下修复了该问题，并通知涉及图像输入的客户重新运行其 Eval。固定模型 ID 只是固定了名称，并没有固定底层的推理服务栈。默认配置也会发生漂移：`openai-agents` 0.20.0（2026 年 8 月 11 日）将 `gpt-5.6-luna` 设为了隐式默认模型，因此未显式指定模型的 Agent 仅在一次常规依赖升级后就更换了底层模型。务必在所有地方显式指定模型名称。最新款 Claude 模型上的**安全拒答**会以成功响应的形式返回，其 `stop_reason: "refusal"`，因此依赖异常捕获的重试逻辑根本无法感知到它们（参见[处理安全拒答](#handling-safety-refusals)）。

### 可靠性目标

| 等级 | 可用性 | p99 延迟 | 示例 |
|------|--------|----------|------|
| 核心级（Critical） | 99.99% | < 3s | 支付处理 |
| 标准级（Standard） | 99.9% | < 10s | 客户支持 |
| 尽力而为级（Best Effort） | 99% | < 30s | 后台任务 |

---

## 重试模式 <a id="retry-patterns"></a>

### 带抖动的指数退避（Exponential Backoff with Jitter）

```python
import random
import asyncio
from typing import TypeVar, Callable

T = TypeVar("T")

class RetryConfig:
    def __init__(
        self,
        max_retries: int = 3,
        base_delay: float = 1.0,
        max_delay: float = 60.0,
        exponential_base: float = 2.0,
        jitter: float = 0.5
    ):
        self.max_retries = max_retries
        self.base_delay = base_delay
        self.max_delay = max_delay
        self.exponential_base = exponential_base
        self.jitter = jitter
    
    def get_delay(self, attempt: int) -> float:
        delay = min(
            self.base_delay * (self.exponential_base ** attempt),
            self.max_delay
        )
        # 添加抖动以防止惊群效应
        jitter_range = delay * self.jitter
        delay += random.uniform(-jitter_range, jitter_range)
        return max(0, delay)


async def retry_with_backoff(
    func: Callable[[], T],
    config: RetryConfig,
    retryable_exceptions: tuple = (Exception,)
) -> T:
    last_exception = None
    
    for attempt in range(config.max_retries + 1):
        try:
            return await func()
        except retryable_exceptions as e:
            last_exception = e
            
            if attempt == config.max_retries:
                break
            
            delay = config.get_delay(attempt)
            await asyncio.sleep(delay)
    
    raise last_exception
```

### 可重试错误与不可重试错误

按状态码**和**错误码进行分类。如今相同的状态码可能代表截然不同的含义：自 2026 年 9 月 2 日起，OpenAI 在流量爬坡过快时返回状态码 429 及错误码 `slow_down`，在模型临时过载时返回 503，两者均可能附带 `Retry-After` 响应头。Anthropic 对速率爬坡限制同样返回 429，但其月度消费上限返回的是带有 `error_code: enforced_spend_limit_reached` 且不含 `retry-after` 的 429，在限额重置或管理员调高之前没有任何方法能自行恢复。你自行设置的较低消费限额又有所不同：它会返回 400 `invalid_request_error`，并在错误信息中提示已达到你指定的使用限额，因此像下面这样的分类器会把整个组织范围的停服归类为错误请求。不仅要对 429 和 5xx 告警，也要对 400 错误的突增设置告警。

```python
from enum import Enum

class RetryAction(Enum):
    BACKOFF = "backoff"                      # 同一供应商，采用指数退避 + 抖动
    FAILOVER = "failover"                    # 切换至链路中的下一个供应商
    FAILOVER_AND_PAGE = "failover_and_page"  # 无法自行恢复；必须人工介入
    DO_NOT_RETRY = "do_not_retry"            # 修复请求本身

class LLMRetryPolicy:
    @staticmethod
    def classify(status: int, code: str | None) -> RetryAction:
        if status == 429 and code == "enforced_spend_limit_reached":
            return RetryAction.FAILOVER_AND_PAGE   # Anthropic 消费上限
        if status == 429:
            return RetryAction.BACKOFF             # 包含 OpenAI "slow_down"：平缓爬坡
        if status in (500, 502, 503, 504, 529):
            return RetryAction.BACKOFF             # 过载或服务端错误；若持续则故障转移
        if status == 404:
            return RetryAction.FAILOVER            # 模型 ID 已下线或错误；随后修复注册表
        return RetryAction.DO_NOT_RETRY            # 鉴权失败、错误请求、上下文过长

    @staticmethod
    def delay(retry_after_header: str | None, computed_backoff: float) -> float:
        # 绝不早于供应商要求的时间进行重试
        if retry_after_header:
            return max(float(retry_after_header), computed_backoff)
        return computed_backoff
```

超时和连接错误映射为 `BACKOFF`。忽略 `Retry-After` 是退避逻辑中最常见的缺陷；把所有 429 一视同仁则是第二大常见缺陷。

### 处理安全拒答 <a id="handling-safety-refusals"></a>

拒答并非传输层错误，因此上述重试机制完全不会捕获它。在 Claude Fable 5.1 与 5、Opus 5.5 与 5 以及 Sonnet 5.5 上，安全分类器拒答会返回 HTTP 200，同时携带 `stop_reason: "refusal"`、空内容以及 `stop_details.category`（取值为 `cyber`、`bio`、`frontier_llm`、`reasoning_extraction`、`general_harms` 或 `null`）。在同一模型上重试相同的请求纯粹是浪费开销，应改为进行路由处理：

- **服务端回退（Server-side fallback）**（Beta 功能，Claude API）：携带 `server-side-fallback-2026-07-01` 请求头并设置 `fallbacks: "default"`，会在 Anthropic 针对该类别推荐的模型上重试；或者你也可以从该模型的允许列表中指定最多三个目标模型（Fable 5.1 允许的目标为 Opus 4.8 和 Opus 5）。该机制仅在分类器拒答时触发；速率限制和过载仍按原样返回。Bedrock、Google Cloud 和 Foundry 不提供此服务端能力，在这些平台上需要由 Anthropic SDK 的拒答回退中间件在客户端完成重试；此外，Message Batches 任务项若设置了 `fallbacks` 会以错误结果返回，因此需要由你自行重试被拒答的批处理任务项。
- **合理规划回退模型的速率限制。** 如果回退模型触发速率限制或过载，API 会跳过该次尝试并返回原始拒答，同时在 `stop_details.recommended_model` 中给出用于直接重试的提示。每次尝试都会计入各自模型的限额，因此拒答流量最终会落到回退模型的配额上。
- **做好粘性路由（Sticky Routing）的预期。** 一旦某段对话触发了回退，后续包含 `fallbacks` 参数的该对话请求会直接路由到回退模型（该路由状态大约保留一小时，且属于尽力而为机制，因此仍可能随时重新尝试请求原模型）。各模型的流量与质量监控面板会随之偏移，因此应当读取响应中的 `model` 字段和 `usage.iterations`，而不要想当然地认为应答来自最初请求的模型。
- **`reasoning_extraction` 没有推荐的回退模型。** 当 Prompt 要求模型输出其推理过程（例如 `<thinking>` 段落或 JSON 中的 `reasoning` 字段）时就会触发该类别。此时应修改 Prompt，不要重试。
- **拒答同样消耗资金与配额。** 自 2026 年 9 月 24 日起，`bio`、`frontier_llm` 和 `reasoning_extraction` 类别的输出前拒答开始计费，且每一次拒答都会计入速率限制。

拒答不能反映供应商的健康状态，因此不应触发熔断器。应按类别将其作为独立指标进行跟踪；拒答率突增通常意味着 Prompt 变更、流量构成变化或供应商安全策略调整，而非服务宕机。[Guardrails](01-guardrails.md#provider-safeguards-and-refusals) 一章涵盖了护栏侧的内容，而[网关章节](../11-infrastructure-and-mlops/03-ai-gateways-and-model-routing.md#fallback-and-reliability)则提供了完整的响应分类流程。

---

## 熔断器 <a id="circuit-breaker"></a>

### 实现

```python
from enum import Enum
from dataclasses import dataclass
from datetime import datetime, timedelta

class CircuitState(Enum):
    CLOSED = "closed"        # 正常运行
    OPEN = "open"            # 处于故障状态，拒绝请求
    HALF_OPEN = "half_open"  # 正在探测恢复状态

@dataclass
class CircuitBreakerConfig:
    failure_threshold: int = 5
    recovery_timeout: timedelta = timedelta(seconds=30)
    half_open_max_calls: int = 3
    success_threshold: int = 2  # 关闭熔断所需的连续成功次数

class CircuitBreaker:
    def __init__(self, name: str, config: CircuitBreakerConfig):
        self.name = name
        self.config = config
        self.state = CircuitState.CLOSED
        self.failure_count = 0
        self.success_count = 0
        self.last_failure_time: datetime | None = None
        self.half_open_calls = 0
    
    def can_execute(self) -> bool:
        if self.state == CircuitState.CLOSED:
            return True
        
        if self.state == CircuitState.OPEN:
            # 检查恢复超时是否已过
            if self._recovery_timeout_elapsed():
                self._transition_to_half_open()
                self.half_open_calls += 1
                return True
            return False
        
        if self.state == CircuitState.HALF_OPEN:
            # 在半开状态下仅允许有限次数的探测调用
            if self.half_open_calls < self.config.half_open_max_calls:
                self.half_open_calls += 1
                return True
            return False
        
        return False
    
    def record_success(self):
        if self.state == CircuitState.HALF_OPEN:
            self.success_count += 1
            if self.success_count >= self.config.success_threshold:
                self._transition_to_closed()
        else:
            self.failure_count = 0
    
    def record_failure(self):
        self.failure_count += 1
        self.last_failure_time = datetime.now()
        
        if self.state == CircuitState.HALF_OPEN:
            self._transition_to_open()
        elif self.failure_count >= self.config.failure_threshold:
            self._transition_to_open()
    
    def _transition_to_open(self):
        self.state = CircuitState.OPEN
        self.success_count = 0
    
    def _transition_to_half_open(self):
        self.state = CircuitState.HALF_OPEN
        self.half_open_calls = 0
        self.success_count = 0
    
    def _transition_to_closed(self):
        self.state = CircuitState.CLOSED
        self.failure_count = 0
        self.success_count = 0
    
    def _recovery_timeout_elapsed(self) -> bool:
        if self.last_failure_time is None:
            return True
        return datetime.now() - self.last_failure_time >= self.config.recovery_timeout
```

### 在 LLM 客户端中使用

```python
class ResilientLLMClient:
    def __init__(self):
        self.circuit_breakers = {
            "openai": CircuitBreaker("openai", CircuitBreakerConfig()),
            "anthropic": CircuitBreaker("anthropic", CircuitBreakerConfig()),
        }
    
    async def generate(self, prompt: str, provider: str = "openai") -> str:
        cb = self.circuit_breakers[provider]
        
        if not cb.can_execute():
            raise CircuitOpenError(f"Circuit breaker open for {provider}")
        
        try:
            result = await self._call_provider(provider, prompt)
            cb.record_success()
            return result
        except RetryableError as e:
            cb.record_failure()
            raise
```

**明确哪些情况计入失败。** 应当统计 5xx 错误、过载、超时以及经过退避重试后仍持续出现的 429。不要将 400 类错误或安全拒答计入失败：它们反映的是请求本身的问题，而非供应商的健康状况；如果把它们计入失败，一个写坏的 Prompt 模板就可能把所有用户的熔断器全部打断。消费上限触发的 429 则是反向特例：应当强制将熔断器保持在打开状态，直到上限重置或调高，而不是每 30 秒就去探测一次。

---

## 舱壁模式 <a id="bulkhead-pattern"></a>

### 隔离资源

```python
import asyncio
from contextlib import asynccontextmanager

class Bulkhead:
    """
    隔离资源以防止级联故障。
    """
    
    def __init__(
        self,
        name: str,
        max_concurrent: int,
        max_queued: int = 100
    ):
        self.name = name
        self.semaphore = asyncio.Semaphore(max_concurrent)
        self.queue_semaphore = asyncio.Semaphore(max_queued)
    
    @asynccontextmanager
    async def acquire(self, timeout: float = 30.0):
        # 检查队列容量
        if not self.queue_semaphore.locked():
            await self.queue_semaphore.acquire()
        else:
            raise BulkheadFullError(f"Bulkhead {self.name} queue full")
        
        try:
            # 等待执行槽位
            acquired = await asyncio.wait_for(
                self.semaphore.acquire(),
                timeout=timeout
            )
            self.queue_semaphore.release()
            
            try:
                yield
            finally:
                self.semaphore.release()
        except asyncio.TimeoutError:
            self.queue_semaphore.release()
            raise BulkheadTimeoutError(f"Bulkhead {self.name} timeout")


class BulkheadedLLMClient:
    def __init__(self):
        # 为不同工作负载划分独立的舱壁
        self.bulkheads = {
            "realtime": Bulkhead("realtime", max_concurrent=50),
            "batch": Bulkhead("batch", max_concurrent=200),
            "critical": Bulkhead("critical", max_concurrent=10)
        }
    
    async def generate(
        self,
        prompt: str,
        priority: str = "realtime"
    ) -> str:
        bulkhead = self.bulkheads[priority]
        
        async with bulkhead.acquire():
            return await self._call_llm(prompt)
```

---

## 超时策略 <a id="timeout-strategies"></a>

### 分层超时

```python
class TimeoutConfig:
    def __init__(
        self,
        connection_timeout: float = 5.0,
        first_token_timeout: float = 15.0,  # 按模型和推理强度（effort）级别设置
        read_timeout: float = 30.0,
        total_timeout: float = 60.0
    ):
        self.connection_timeout = connection_timeout
        self.first_token_timeout = first_token_timeout
        self.read_timeout = read_timeout
        self.total_timeout = total_timeout


class TimeoutManager:
    def __init__(self, config: TimeoutConfig):
        self.config = config
    
    async def execute_with_timeout(self, func, *args, **kwargs):
        try:
            return await asyncio.wait_for(
                func(*args, **kwargs),
                timeout=self.config.total_timeout
            )
        except asyncio.TimeoutError:
            raise LLMTimeoutError(
                f"Request timed out after {self.config.total_timeout}s"
            )
```

**首 Token 延迟（TTFT）应作为独立的超时维度。** 对于流式输出而言，决定能否顺利故障转移的关键正是首 Token 截止时间：在收到第一个 Token 之前，你可以干净地切换到另一个后端；一旦首 Token 已经发出，你就只能从头重放请求或直接暴露错误。如今的网关已直接原生暴露了这一能力（Envoy AI Gateway 1.1 新增了 `streamIdleTimeout`，当流在首 Token 到达前停滞时可故障转移至下一个后端，而在流输出中途停滞时则返回 504）。请根据模型和推理强度（effort）级别分别设置该阈值：高推理强度的请求在一段较长时间内没有任何可见流输出是完全正常的，如果套用为快速模型调优的 TTFT 截止时间，就会无故触发故障转移。

### 自适应超时（Adaptive Timeouts）

```python
class AdaptiveTimeout:
    """
    根据观测到的延迟动态调整超时时间。
    """
    
    def __init__(
        self,
        initial_timeout: float = 30.0,
        min_timeout: float = 10.0,
        max_timeout: float = 120.0,
        percentile: float = 0.99
    ):
        self.min_timeout = min_timeout
        self.max_timeout = max_timeout
        self.percentile = percentile
        self.latencies: list[float] = []
        self.current_timeout = initial_timeout
    
    def record_latency(self, latency: float):
        self.latencies.append(latency)
        
        # 仅保留最近 1000 条观测样本
        if len(self.latencies) > 1000:
            self.latencies = self.latencies[-1000:]
        
        # 将超时更新为分位数延迟 + 缓冲余量
        if len(self.latencies) >= 10:
            sorted_latencies = sorted(self.latencies)
            idx = int(len(sorted_latencies) * self.percentile)
            p99_latency = sorted_latencies[idx]
            
            # 增加 20% 缓冲余量
            new_timeout = p99_latency * 1.2
            self.current_timeout = max(
                self.min_timeout,
                min(self.max_timeout, new_timeout)
            )
    
    def get_timeout(self) -> float:
        return self.current_timeout
```

---

## 优雅降级 <a id="graceful-degradation"></a>

### 降级级别

```python
class DegradationLevel(Enum):
    FULL = "full"           # 完整功能
    REDUCED = "reduced"     # 精简部分功能
    MINIMAL = "minimal"     # 仅保留核心功能
    CACHED = "cached"       # 仅返回缓存响应
    OFFLINE = "offline"     # 返回错误提示

class GracefulDegrader:
    def __init__(self):
        self.current_level = DegradationLevel.FULL
        self.health_checker = HealthChecker()
    
    async def get_response(self, query: str) -> str:
        level = await self.health_checker.get_degradation_level()
        
        if level == DegradationLevel.FULL:
            return await self.full_pipeline(query)
        
        elif level == DegradationLevel.REDUCED:
            # 跳过高开销操作
            return await self.reduced_pipeline(query)
        
        elif level == DegradationLevel.MINIMAL:
            # 使用更轻量的模型，跳过检索步骤
            return await self.minimal_pipeline(query)
        
        elif level == DegradationLevel.CACHED:
            # 仅返回缓存中的响应
            cached = await self.cache.get_similar(query)
            if cached:
                return cached
            return "I'm experiencing issues. Please try again later."
        
        else:
            return "Service temporarily unavailable."
    
    async def full_pipeline(self, query: str) -> str:
        # RAG + 主力模型 + 集成校验
        context = await self.retrieve(query)
        response = await self.generate(query, context, model="gpt-6.1-sol")
        verified = await self.verify(response)
        return verified
    
    async def reduced_pipeline(self, query: str) -> str:
        # RAG + 更小模型，跳过校验
        context = await self.retrieve(query)
        return await self.generate(query, context, model="gpt-6-luna")
    
    async def minimal_pipeline(self, query: str) -> str:
        # 使用最小模型直接生成，跳过检索
        return await self.generate(query, None, model="gpt-6-luna")
```

---

## 多提供商故障转移（Multi-Provider Failover）

**跨厂商进行故障转移，而非跨同厂商的姊妹模型。** 故障中断往往会一次性波及同一家厂商的整个服务面。Anthropic 的状态订阅源记录了在 2026 年 8 月 16 日至 9 月 29 日期间至少发生过 12 起重大或严重故障，其中多起同时影响 API、Claude Code 和 claude.ai。OpenAI 在 9 月 29 日的故障使 API（包括 Agents API）、ChatGPT 和 Codex 的服务质量下降了约 5 小时 20 分钟。云厂商同样会出故障：8 月 20 日 Google Cloud `us-west1` 区域的一起故障对客户造成了 2 小时 22 分钟的影响。如果容灾链路只是在同一提供商的不同模型之间切换，面对上述任何一种情况都无法幸免。

**故障转移并非即插即用。** 备选链路必须能够接收请求、承接对话状态、满足相同的数据条款，并胜任具体任务：

| 失效点 | 示例（2026 年 11 月） | 修复方案 |
|---|---|---|
| 请求结构（Request shape） | Claude Fable 5.1、Opus 5.5 和 Sonnet 5.5 在强制指定 `tool_choice` 时会返回 400；Claude API 版本 `2026-10-21` 对所有模型都会拒绝任意取值的 `temperature`、`top_p` 和 `top_k`；GPT-6 Astra 会拒绝自定义的 `temperature`、`top_p` 和 `logprobs` | 基于能力画像（capability profile）按目标模型转换请求；切勿盲目透传参数 |
| 对话状态（Conversation state） | 最新款 Claude 模型会将思考块（thinking blocks）绑定到特定模型和对话 | 在对话轮次边界（turn boundaries）执行故障转移；仅发送可见的对话记录（transcript）和工具结果 |
| 数据条款（Data terms） | 除非获得零数据保留（ZDR）授权，否则 Fable 5.1 要求保留 30 天数据；OpenAI 的 Agents API 测试版不提供 ZDR | 在模型注册表中按模型存储数据保留策略和驻留地要求，并在路由时强制执行 |
| 输出质量（Output quality） | 备选模型从未在你的业务任务上接受过评测 | 按计划在每一条回退链路上定期运行评测套件（eval suite） |

[网关章节](../11-infrastructure-and-mlops/03-ai-gateways-and-model-routing.md#fallback-and-reliability)详细介绍了路由机制；下面的代码展示了核心调度循环。

### 提供商管理器

```python
class ProviderManager:
    def __init__(self):
        self.providers = {
            "primary": OpenAIProvider(),
            "secondary": AnthropicProvider(),
            "tertiary": GoogleProvider()
        }
        self.health = {name: True for name in self.providers}
        self.priority_order = ["primary", "secondary", "tertiary"]
    
    async def generate(self, request: dict) -> str:
        for provider_name in self.priority_order:
            if not self.health[provider_name]:
                continue
            
            provider = self.providers[provider_name]
            
            try:
                result = await provider.generate(request)
                return result
            except RetryableError as e:
                # 标记为不健康，但继续尝试下一个提供商
                self.health[provider_name] = False
                asyncio.create_task(
                    self._health_check_later(provider_name)
                )
                continue
        
        raise AllProvidersUnavailableError()
    
    async def _health_check_later(self, provider_name: str):
        await asyncio.sleep(30)  # 重试前等待
        try:
            await self.providers[provider_name].health_check()
            self.health[provider_name] = True
        except:
            # 调度下一次检查
            asyncio.create_task(self._health_check_later(provider_name))
```

### 请求对冲（Request Hedging）

```python
class HedgedRequest:
    """
    启动主提供商；如果其响应缓慢或失败，则让其他提供商
    与其竞速，并保留第一个成功的响应。
    """
    
    def __init__(self, providers: list, hedge_delay: float = 2.0):
        self.providers = providers
        self.hedge_delay = hedge_delay
    
    async def generate(self, request: dict) -> str:
        primary = asyncio.create_task(self.providers[0].generate(request))
        
        # 与 wait_for 不同，asyncio.wait 在超时时不会取消主任务
        done, _ = await asyncio.wait({primary}, timeout=self.hedge_delay)
        if primary in done and primary.exception() is None:
            return primary.result()
        
        # 主提供商响应慢或已失败：向其他提供商发起对冲请求，同时让慢主任务继续参与竞速
        pending = set() if primary in done else {primary}
        pending |= {
            asyncio.create_task(provider.generate(request))
            for provider in self.providers[1:]
        }
        
        try:
            while pending:
                done, pending = await asyncio.wait(
                    pending, return_when=asyncio.FIRST_COMPLETED
                )
                for task in done:
                    if task.exception() is None:
                        return task.result()  # 最先成功者胜出，而非最先完成者
            raise AllProvidersFailedError()
        finally:
            for task in pending:
                task.cancel()  # 停止为落败请求继续付费
```

仅对幂等请求（不包含有副作用的工具调用）使用请求对冲，将 `hedge_delay` 设置在主提供商针对该模型和推理强度（effort level）的 p95 延迟附近（如果对流式输出做对冲，则为首 Token 时间 / TTFT），并为此做好成本预算：一次对冲请求同样需要为落败的分支付费，至少会消耗其输入 Token，且往往更多，因为客户端取消请求并不能保证提供商停止生成。

---

## 面试题

### 问：如何在 LLM 系统中设计高可用性？

**参考高分回答：**

“我会采用多层可靠性保障措施：

**带退避的重试（Retry with backoff）：** 针对瞬时故障采用带抖动（jitter）的指数退避，并遵循 `Retry-After` 响应头。关键在于区分可重试错误（大多数限流、过载、超时）与不可重试错误（鉴权失败、错误请求），并且要根据错误码而非仅凭状态码来分支处理：预算上限导致的 429 错误看似限流，但实际上需要故障转移和人工介入，而不是退避重试。

**熔断器（Circuit breaker）：** 如果某个提供商连续失败，则在冷却期内停止向其发起请求。这能避免在已宕机的提供商上浪费延迟，并为其留出恢复时间。

**多提供商故障转移：** 绝不依赖单一提供商。我会在不同厂商之间配置主/备/第三顺位（primary/secondary/tertiary）链路，因为一次厂商级故障通常会波及该厂商提供的所有模型。每个提供商都有独立的熔断器，且每条备选链路都会在我们的业务任务上接受评测，因为未经测试的备选方案无异于一颗随时引爆的二次故障炸弹。

**拒绝响应处理（Refusal handling）：** 最新款 Claude 模型的安全拒答会以 HTTP 200 状态码返回，并带有 `stop_reason: "refusal"`，因此我会将其路由到经过批准的备选模型，而不是将其计为错误或成功。

**优雅降级（Graceful degradation）：** 明确当所有提供商均不可用时的应对策略。返回降级响应（如更简单的模型、缓存结果）要好过彻底失败。

**舱壁隔离（Bulkheading）：** 隔离不同的工作负载。批处理任务的流量激增不应拖垮实时查询。

核心理念是‘假设必然会失败’。LLM API 的可靠性低于传统 API。在架构设计时就要假定提供商一定会宕机，因为这在现实中必然会发生。”

### 问：熔断器和重试有什么区别？

**参考高分回答：**

“它们解决的是不同层面的问题：

**重试**用于处理瞬时故障。如果单个请求失败，就再试一次。它假设故障是相互独立的，下一次尝试可能会成功。

**熔断器**用于处理系统性故障。如果大量请求持续失败，就完全停止尝试。它假设下游系统处于不健康状态，反复重试只会浪费资源并拖慢恢复速度。

**两者如何协同工作：**
1. 请求失败 → 带退避的重试（第 1、2、3 次尝试）
2. 若所有重试均失败 → 熔断器记录一次失败
3. 达到 N 次失败后 → 熔断器断开（open），立即拒绝后续请求
4. 超过冷却时间后 → 熔断器进入半开（half-open）状态，放行有限数量的探测请求
5. 若探测请求成功 → 熔断器闭合（close），恢复正常运行

没有熔断器时：在故障期间，每个请求都要耗尽所有重试次数后才失败，导致延迟飙升、资源耗尽。

有熔断器时：一旦检测到故障，请求会快速失败（fail fast）。系统保持响应能力，并能及时故障转移到备选方案。”

### 问：模型提供商在相同的模型 ID 下发布了修复补丁，导致你的质量指标发生波动。如何检测并应对静默模型变更？

**参考高分回答：**

“我会假定同一个模型 ID 背后的实际模型是可能发生变化的，因为现实确实如此。GPT-6 Sol 和 Luna 于 2026 年 9 月 22 日发布时存在图像编码漏洞；OpenAI 于 9 月 25 日在相同的模型 ID 下修复了该问题，并通知涉及图像输入的客户重新运行评测。任何在发布周根据当时数据敲定图像或计算机使用（computer-use）迁移决策的人，测量的可能都是存在缺陷的旧路径。

**检测手段：**
- 建立小型金丝雀评测套件（canary eval suite），按计划针对生产环境端点定时运行（关键路径每小时一次），而非仅在 CI 阶段运行。
- 对低成本信号建立分布监控：输出长度、按类别统计的拒答率、工具调用率、Schema 校验失败率，以及流量抽样的评判模型打分（judge scores）。
- 将提供商的变更日志（changelogs）和状态页接入与我们自身发布部署相同的告警通道。

**应对措施：**
- 在提供商提供带日期后缀的快照版本时优先锁定快照，同时清楚这锁定的只是模型名称，而非底层服务栈。
- 将模型迁移的最终放行条件设在发布一到两周后的第二次评测之后，并在新模型稳定前保持旧模型处于预热（warm）可用状态。
- 当提供商宣布修复问题时，对受影响的评测切片重新运行测试，并与最近一次已知良好的基线进行对比，然后再采信任何一方的指标数据。

核心原则是：模型行为是一种无需升级版本号就会发生变更的外部依赖，因此它需要与任何外部服务同等级别的持续验证。”

---

## 参考资料

- Microsoft 弹性模式（Resilience Patterns）：https://learn.microsoft.com/en-us/azure/architecture/patterns/
- Netflix Hystrix：https://github.com/Netflix/Hystrix
- OpenAI API 变更日志（2026 年 9 月 2 日 `slow_down` 429 与 503 过载；2026 年 9 月 25 日 GPT-6 Sol/Luna 图像编码修复）：https://developers.openai.com/api/docs/changelog
- Anthropic，拒答与回退机制（refusals and fallback）：https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback
- Anthropic，速率限制（rate limits）：https://platform.claude.com/docs/en/api/rate-limits
- Anthropic 状态历史记录：https://status.claude.com/history

---

*上一篇：[集成方法](02-ensemble-methods.md) · 下一篇：[AI 治理与合规](04-ai-governance-and-compliance.md)*
