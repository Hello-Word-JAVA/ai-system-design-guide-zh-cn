# AI 设计模式

本章系统梳理了构建 AI 系统的常见模式，类似于软件工程中的设计模式。每种模式都包含适用场景、实现指导以及权衡分析。

## 目录

- [RAG 模式](#rag-patterns)
- [Agent 模式](#agent-patterns)
- [优化模式](#optimization-patterns)
- [可靠性模式](#reliability-patterns)
- [成本模式](#cost-patterns)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## RAG 模式 <a id="rag-patterns"></a>

### 模式：朴素 RAG（Naive RAG）

最简单的 RAG 实现方式：

```
查询 → 向量化（Embed） → 检索 → Top K → 填充进 Prompt → 生成
```

**适用场景：**
- MVP 验证与原型开发
- 简单问答任务
- 检索质量已足够满足需求时

**局限性：**
- 没有重排（Reranking）步骤
- 没有查询增强（Query Enhancement）
- 可能检索出不相关的分块（Chunk）

---

### 模式：高级 RAG（Advanced RAG）

包含多个阶段的增强型流水线：

```
查询 → 改写 → 向量化 → 混合检索 → 重排 → 过滤 → 生成
```

```python
class AdvancedRAG:
    async def query(self, user_query: str) -> str:
        # 第 1 步：查询改写
        enhanced_query = await self.rewrite_query(user_query)
        
        # 第 2 步：混合检索
        semantic_results = await self.vector_search(enhanced_query, top_k=50)
        keyword_results = await self.bm25_search(enhanced_query, top_k=50)
        
        # 第 3 步：结果融合
        combined = self.reciprocal_rank_fusion(semantic_results, keyword_results)
        
        # 第 4 步：重排
        reranked = await self.rerank(enhanced_query, combined[:20])
        
        # 第 5 步：基于最相关结果生成回答
        context = self.format_context(reranked[:5])
        return await self.generate(user_query, context)
```

**适用场景：**
- 生产级系统
- 对准确率要求较高的场景
- 结构复杂的文档集合

---

### 模式：父子检索（Parent-Child Retrieval）

基于小分块进行检索，返回更大的父分块作为上下文：

```
文档（Document）
    └── 父分块（Parent chunk，2000 tokens）
            ├── 子分块（Child chunk，200 tokens）← 基于此检索
            ├── 子分块（Child chunk，200 tokens）
            └── 子分块（Child chunk，200 tokens）
```

```python
class ParentChildRetriever:
    def __init__(self, vector_store):
        self.vector_store = vector_store
    
    async def retrieve(self, query: str, top_k: int = 5) -> list[str]:
        # 在子分块集合中检索（匹配更精准）
        child_results = await self.vector_store.search(
            query, 
            collection="child_chunks",
            top_k=top_k * 3
        )
        
        # 获取去重后的父分块 ID
        parent_ids = set(r.metadata["parent_id"] for r in child_results)
        
        # 返回父分块（提供更完整的上下文）
        parents = await self.get_parents(list(parent_ids)[:top_k])
        return parents
```

**适用场景：**
- 需要高精度检索
- 生成阶段需要充足上下文
- 文档本身具有层级结构

---

### 模式：自反思 RAG（Self-RAG）

由模型自主决定何时检索以及检索什么内容：

```python
class SelfRAG:
    async def generate(self, query: str) -> str:
        # 第 1 步：判断是否需要检索
        needs_retrieval = await self.assess_retrieval_need(query)
        
        if needs_retrieval:
            # 第 2 步：执行检索
            context = await self.retrieve(query)
            
            # 第 3 步：评估相关性并过滤
            relevant_context = await self.filter_relevant(query, context)
            
            # 第 4 步：结合上下文生成回答
            response = await self.generate_with_context(query, relevant_context)
            
            # 第 5 步：自我批判与事实支撑检查
            is_supported = await self.check_support(response, relevant_context)
            if not is_supported:
                response = await self.regenerate(query, relevant_context)
        else:
            response = await self.generate_without_context(query)
        
        return response
```

**适用场景：**
- 混合知识来源（参数化知识 + 外部检索知识）
- 希望模型具备选择性检索能力
- 研究与实验探索

---

### 模式：纠错 RAG（Corrective RAG, CRAG）

对检索质量进行评估并在必要时进行纠正：

```python
class CorrectiveRAG:
    async def query(self, user_query: str) -> str:
        # 初始检索
        docs = await self.retrieve(user_query)
        
        # 对每篇文档进行相关性评分
        graded = []
        for doc in docs:
            grade = await self.grade_relevance(user_query, doc)
            graded.append((doc, grade))
        
        # 对结果进行分类
        relevant = [d for d, g in graded if g == "relevant"]
        ambiguous = [d for d, g in graded if g == "ambiguous"]
        
        if len(relevant) >= 3:
            # 相关文档数量充足
            context = relevant
        elif len(relevant) + len(ambiguous) >= 2:
            # 对语义模糊的文档进一步精炼检索
            refined = await self.refine_search(user_query, ambiguous)
            context = relevant + refined
        else:
            # 回退至 Web 搜索
            web_results = await self.web_search(user_query)
            context = relevant + web_results
        
        return await self.generate(user_query, context)
```

**适用场景：**
- 文档语料库质量不稳定
- 对准确率有较高要求
- 能够承受质量检查带来的额外延迟

---

## Agent 模式 <a id="agent-patterns"></a>

### 模式：ReAct

推理（Reasoning）与行动（Acting）交替执行：

```
思考（Thought） → 行动（Action） → 观察（Observation） → 思考（Thought） → 行动（Action） → 观察（Observation） → 回答（Answer）
```

具体实现参见 [Agent 架构](../07-agentic-systems/01-agent-fundamentals.md)。

**适用场景：**
- 通用型 Agent
- 需要可解释决策过程的场景
- 中等复杂度的任务

---

### 模式：规划与执行（Plan-and-Execute）

先制定完整计划，再逐步执行：

```python
class PlanAndExecuteAgent:
    async def run(self, task: str) -> str:
        # 第 1 步：生成执行计划
        plan = await self.create_plan(task)
        
        # 第 2 步：依次执行各个步骤
        results = []
        for step in plan.steps:
            result = await self.execute_step(step, results)
            results.append(result)
            
            # 如有需要则重新规划
            if result.needs_replanning:
                plan = await self.replan(task, results)
        
        # 第 3 步：汇总生成最终答案
        return await self.synthesize(task, results)
    
    async def create_plan(self, task: str) -> Plan:
        prompt = f"""
        Create a step-by-step plan to accomplish this task: {task}
        
        Return as JSON:
        {{
            "steps": [
                {{"id": 1, "description": "...", "tool": "..."}},
                ...
            ]
        }}
        """
        return await self.llm.generate(prompt)
```

**适用场景：**
- 复杂的多步骤任务
- 需要对执行计划有清晰可见性
- 适合进行任务拆解的问题

---

### 模式：批评者/验证者（Critic/Verifier）

由一个 Agent 负责生成，另一个 Agent 负责审校与批评：

```python
class CriticPattern:
    async def generate_with_critique(self, task: str, max_iterations: int = 3) -> str:
        response = await self.generator.generate(task)
        
        for i in range(max_iterations):
            # 对生成结果进行审校
            critique = await self.critic.evaluate(task, response)
            
            if critique.is_acceptable:
                break
            
            # 结合反馈意见重新生成
            response = await self.generator.regenerate(
                task, 
                previous=response, 
                feedback=critique.feedback
            )
        
        return response
```

**适用场景：**
- 对输出质量要求极高
- 能够接受额外的推理延迟
- 任务具备明确的成功验收标准

---

### 模式：层级式 Agent（Hierarchical Agents）

管理者（Manager）将子任务委派给各领域专家型执行者（Worker）：

```python
class ManagerAgent:
    def __init__(self):
        self.workers = {
            "research": ResearchAgent(),
            "coding": CodingAgent(),
            "writing": WritingAgent()
        }
    
    async def run(self, task: str) -> str:
        # 拆解任务
        subtasks = await self.decompose(task)
        
        # 分配给对应的专家 Agent
        results = {}
        for subtask in subtasks:
            worker = self.workers[subtask.worker_type]
            results[subtask.id] = await worker.execute(subtask)
        
        # 汇总整合结果
        return await self.synthesize(task, results)
```

**适用场景：**
- 跨多个领域的复杂任务
- 不同子任务需要使用不同的工具集
- 存在可并行执行的优化空间

---

## 优化模式 <a id="optimization-patterns"></a>

### 模式：模型级联（Cascading Models）

将请求路由至成本最低且能力足够胜任的模型：

```python
class ModelCascade:
    def __init__(self):
        # （模型名，每百万输入 Token 标价（美元），2026 年 10 月）
        self.models = [
            ("gpt-6-luna", 0.10),         # 成本最低
            ("claude-sonnet-5-5", 2.00),  # 中档配置
            ("claude-opus-5-5", 4.00)     # 能力最强
        ]
    
    async def generate(self, query: str) -> str:
        # 对查询复杂度进行分类
        complexity = await self.classify_complexity(query)
        
        if complexity == "simple":
            return await self.call_model("gpt-6-luna", query)
        elif complexity == "medium":
            return await self.call_model("claude-sonnet-5-5", query)
        else:
            return await self.call_model("claude-opus-5-5", query)
```

**适用场景：**
- 高并发查询流量
- 查询复杂度差异较大
- 以成本优化为首要目标

**路由（Routing）与级联（Cascading）的区别。** 上述代码通过分类器在请求前置阶段完成路由。而真正的级联模式会先调用低成本模型，仅当验证器或置信度检查不通过时才逐级升级，这种策略在绝大多数请求较为简单且失败可被检测时最划算。当前实践中存在两个复杂点：第一，需要为每个层级固定推理投入度（reasoning effort），因为不同模型版本的默认值会变化（例如 Claude Opus 5.5 默认为 `medium`，而 Opus 5 默认为 `high`）；第二，每当价格调整时都要重新划分层级，因为价格已不再等同于能力。在 Artificial Analysis Intelligence Index v5.0.1（2026 年 11 月 3 日）榜单中，每百万 Token $4/$20 的 Opus 5.5（max effort）得分为 59，超过了每百万 $10/$50 的 GPT-6 Astra（57 分，max effort）；而在 v5.0 中，每百万 $1/$5 的 GPT-6.1 Terra 在 max effort 下达到 51 分（默认 `medium` 下为 38 分），高于自 2026 年 12 月 1 日起标价 $4/$20 的 Gemini 4 Argon（50 分，high effort）。此外，路由还需结合 Prompt 长度：一旦 Prompt 超过 100K tokens，Claude Haiku 5.5 会对整个请求按 5 倍费率计费，导致低价层级在长输入场景下反而变得昂贵。

---

### 模式：投机执行（Speculative Execution）

用小模型起草（Draft），再用大模型验证（Verify）：

```python
class SpeculativeExecution:
    async def generate(self, prompt: str, n_tokens: int = 5, max_tokens: int = 512) -> str:
        output = []
        
        while len(output) < max_tokens:
            # 使用草稿小模型生成候选 Token
            draft = await self.draft_model.generate(
                prompt + "".join(output),
                n_tokens=n_tokens
            )
            
            # 使用目标大模型进行校验
            verified = await self.target_model.verify(
                prompt + "".join(output),
                draft
            )
            
            # 采纳通过校验的 Token
            output.extend(verified.accepted_tokens)
            
            if verified.is_complete:
                break
        
        return "".join(output)
```

**适用场景：**
- 对延迟极其敏感的应用
- 具备与目标模型对齐的草稿模型
- 生成模式具有较高可预测性

在生产环境中，你很少需要自己编写这段循环逻辑，推理引擎本身已经内置了该机制。vLLM 和 SGLang 均已提供 EAGLE-3、原生多 Token 预测（MTP）头以及 DFlash 块扩散草稿器（block-diffusion drafters，Inco AI 报告称 DFlash 2 在 Qwen3.8-27B 上实现了 2.7 倍至 3.4 倍的吞吐提升），同时 vLLM 也支持运行直接打包在模型检查点中的 DeepSeek DSpark 模块。随着批处理大小（batch size）增大，加速比会逐渐收窄，因此务必在生产并发度下进行实测；vLLM 表示其自适应验证机制可使投机解码在高达 256 的并发度下依然保持收益。在托管 API 中，与之等价的手段是付费高速档位：OpenAI 的 Fast 档位为标准费率的 2 倍，Ultrafast 为 6 倍（支持 GPT-6 Astra，以及自 2026 年 10 月 8 日起支持 GPT-6.1 Sol）；Anthropic 为 Opus 5.5 提供了 2 倍费率的快速模式（$8/$40，已于 2026 年 10 月 15 日结束研究预览，适用于 Claude API、Google Cloud 上由 Anthropic 托管的 Claude 模型，以及 Foundry 的 Azure 托管部署）。参见[投机解码](../04-inference-optimization/03-speculative-decoding.md)。

---

### 模式：多级缓存（Caching Layers）

多层级缓存策略：

```python
class CachingLLM:
    def __init__(self):
        self.exact_cache = ExactMatchCache()
        self.semantic_cache = SemanticCache(threshold=0.95)
    
    async def generate(self, query: str) -> str:
        # 第 1 级：精确匹配缓存
        cached = await self.exact_cache.get(query)
        if cached:
            return cached
        
        # 第 2 级：语义相似度缓存
        similar = await self.semantic_cache.get_similar(query)
        if similar:
            return similar
        
        # 缓存未命中：调用模型生成
        response = await self.llm.generate(query)
        
        # 写入各级缓存
        await self.exact_cache.set(query, response)
        await self.semantic_cache.set(query, response)
        
        return response
```

**适用场景：**
- 存在大量重复或相似的查询
- 优先考虑降低推理成本
- 能够容忍一定程度的数据时效性滞后

**在这两层缓存之下叠加厂商的 Prompt 缓存。** 精确缓存和语义缓存仅在完整问题重复出现时才有效；而 Prompt（前缀）缓存则能惠及每一个共享稳定前缀的请求——在 Agent 循环中，几乎每次调用都符合这一特征：Anthropic 报告称 Claude Code 流量的输入输出 Token 比高达 324:1。在大多数模型上，缓存读取按输入单价的 0.1 倍计费；在 Claude Opus 5.5、Claude Sonnet 5.5、GPT-6.1 Sol 和 GPT-6.1 Terra 上为 0.05 倍；在 Claude Fable 5.1 上低至 0.025 倍；而缓存写入溢价通常为 1.25 倍（Anthropic 的 1 小时缓存为 2 倍；OpenAI GPT-5.6 及后续模型提供 1.25 倍的 30 分钟缓存，并自 2026 年 10 月 20 日起新增 2.5 倍的 12 小时缓存）。Gemini 4 Argon 仅支持隐式缓存，因此显式的缓存控制代码在其中不会生效。编排 Prompt 时应将稳定部分（系统提示词、工具定义、持久性文档）置于最前，并将缓存命中率作为一项服务等级目标（SLO）来监控；OpenAI 和 Anthropic 均已于 2026 年 9 月正式全面开放缓存未命中诊断功能。

---

## 可靠性模式 <a id="reliability-patterns"></a>

### 模式：带回退的重试（Retry with Fallback）

```python
class RetryWithFallback:
    async def generate(self, query: str) -> LLMResponse:
        providers = [
            ("openai", "gpt-6-sol"),
            ("anthropic", "claude-sonnet-5-5"),
            ("google", "gemini-3.8-flash")
        ]
        
        for provider, model in providers:
            try:
                response = await self.call(provider, model, query)
            except (RateLimitError, ServiceError, TimeoutError):
                continue
            
            # 安全拒答属于正常业务结果而非服务故障：Claude 会返回 HTTP 200 且
            # stop_reason 为 "refusal"。应当有针对性地处理（采用厂商自带的兜底方案、
            # 向用户返回提示或转交人工），而不是将该请求转投给另一家厂商。
            if response.stop_reason == "refusal":
                return self.handle_refusal(response)
            return response
        
        # 所有厂商均调用失败
        raise AllProvidersUnavailable()
```

有三个现实因素使得回退机制远比上述循环看起来复杂：

- **回退必须跨厂商进行。** 在 2026 年 8 月 16 日至 9 月 29 日期间，Anthropic 记录了至少 12 起重大或严重故障；而 OpenAI 在 9 月 29 日的一次故障导致其 API、ChatGPT 和 Codex 连续降级约 5 小时 20 分钟。回退到同一家厂商的另一个模型，实际上仍处于同一个故障域（failure domain）中。
- **回退本质上是一次行为变更。** Claude 的思考块（thinking blocks）与生成它的具体模型和会话强绑定，因此会话中途切换厂商必须丢弃这些思考块，并基于可见消息重建上下文。此外，请求格式也存在差异：Opus 5.5、Sonnet 5.5 以及 Fable/Mythos 5.1 对强制指定 `tool_choice` 会返回 400 错误（Haiku 5.5 虽接受该参数但会跳过思考过程）；Claude API 版本 `2026-10-21` 在所有模型上都拒绝接收任何 `temperature` 参数；GPT-6 Astra 同样拒绝自定义 `temperature`。因此应以与厂商无关的中立格式维护对话状态，并针对回退链上的每一个模型运行完整的评测（Eval）套件。
- **拒答（Refusal）不是错误。** 应当依据 `stop_reason` 而非 HTTP 状态码进行路由，并且自 2026 年 9 月 24 日起还需为拒答预留预算：Anthropic 对属于 `bio`、`frontier_llm` 和 `reasoning_extraction` 类别的输出前拒答（pre-output refusals）同样会正常计费。

---

### 模式：熔断器（Circuit Breaker）

```python
class CircuitBreaker:
    def __init__(self, failure_threshold: int = 5, reset_timeout: int = 60):
        self.failures = 0
        self.state = "closed"
        self.last_failure = None
        self.failure_threshold = failure_threshold
        self.reset_timeout = reset_timeout
    
    async def call(self, func, *args):
        if self.state == "open":
            if time.time() - self.last_failure > self.reset_timeout:
                self.state = "half-open"
            else:
                raise CircuitOpenError()
        
        try:
            result = await func(*args)
            self.failures = 0
            self.state = "closed"
            return result
        except Exception as e:
            self.failures += 1
            self.last_failure = time.time()
            if self.failures >= self.failure_threshold:
                self.state = "open"
            raise
```

---

### 模式：舱壁隔离（Bulkhead）

在组件之间隔离故障影响范围：

```python
class BulkheadExecutor:
    def __init__(self, max_concurrent: int = 10):
        self.semaphore = asyncio.Semaphore(max_concurrent)
    
    async def execute(self, func, *args):
        async with self.semaphore:
            return await func(*args)

# 为不同操作配置独立的舱壁隔离池
rag_bulkhead = BulkheadExecutor(max_concurrent=20)
agent_bulkhead = BulkheadExecutor(max_concurrent=5)
```

---

## 成本模式

### 模式：Token 预算（Token Budget）

```python
class TokenBudget:
    def __init__(self, max_input: int, max_output: int):
        self.max_input = max_input
        self.max_output = max_output
    
    def constrain_input(self, messages: list[dict]) -> list[dict]:
        total_tokens = 0
        constrained = []
        
        for msg in reversed(messages):
            tokens = count_tokens(msg["content"])
            if total_tokens + tokens > self.max_input:
                break
            constrained.insert(0, msg)
            total_tokens += tokens
        
        return constrained
```

---

### 模式：成本追踪装饰器（Cost Tracking Decorator）

```python
def track_cost(model: str):
    def decorator(func):
        async def wrapper(*args, **kwargs):
            response = await func(*args, **kwargs)
            
            # 直接从响应对象中读取用量；全局 Token 计数器在并发场景下会出错。
            # 不同提供商的字段名有所差异。
            u = response.usage
            cost = calculate_cost(
                model,
                uncached_input=u.input_tokens,
                cache_writes=u.cache_write_tokens,  # 输入单价的 1.25 倍（1 小时缓存为 2 倍）
                cache_reads=u.cache_read_tokens,    # 输入单价的 0.025 倍至 0.1 倍
                output=u.output_tokens,             # 包含推理 Token
            )
            metrics.record("llm_cost", cost, tags={"model": model})
            
            return response
        return wrapper
    return decorator

@track_cost("gpt-6-sol")
async def generate_response(query: str):
    return await llm.generate(query)
```

必须对每类 Token 分别计价，否则监控面板上的统计数据会出现数倍偏差：缓存读取与缓存写入按不同费率计费，推理 Token 按输出计费，一旦输入超过 272K Token，OpenAI 会对整个请求按长上下文费率计费，而且服务层级（Batch、Fast）和数据驻留要求（Data Residency）还会对总价产生倍乘系数。完整计费公式请参阅[定价与成本](../02-model-landscape/03-pricing-and-costs.md)。

---

## 面试问题

### 问：请描述三种 RAG 模式及其各自的适用场景。

**高分回答：**

"我会介绍朴素 RAG（Naive RAG）、高级 RAG（Advanced RAG）和父子块检索（Parent-Child Retrieval）。

**朴素 RAG**是最简单的实现：对查询进行向量化、执行向量检索、将 Top-K 结果填入 Prompt，然后生成回复。我在构建 MVP 或检索质量本身已经足够理想时使用这种模式。它实现速度很快，但没有重排（Reranking）和查询增强机制。

**高级 RAG**增加了多个处理阶段：查询重写（Query Rewriting）、混合检索（语义检索 + 关键词检索）、重排以及过滤。在生产环境中，当准确率至关重要时我会采用这种模式。虽然重排会带来额外延迟（100–200ms），但换来 10%–15% 的精确率提升是完全值得的。

**父子块检索**对较小的文本块进行向量化以实现精准匹配，但返回更大的父级文本块作为上下文。当文档具有清晰结构，且我既需要高检索精确度，又需要为生成阶段提供充足上下文时，我会使用这种模式。

具体选择哪种模式取决于准确率要求、延迟预算以及文档特征。我通常会先用朴素 RAG 建立基线，然后再迭代演进到高级 RAG。"

### 问：在生产级 LLM 系统中，你会采用哪些可靠性模式？

**高分回答：**

"我会构建多层可靠性保障机制：

针对瞬态故障采用**指数退避重试（Retry with Exponential Backoff）**。速率限制和临时性错误在调用 LLM API 时非常常见。

采用**多提供商降级回退（Multi-Provider Fallback）**，这样当 OpenAI 出现故障时，系统可以自动将流量路由到 Anthropic 或 Google。这需要抽象出一层统一的 LLM 接口、以与提供商无关的格式维护对话状态（Claude 的思考块无法直接回放到其他模型中），并在链路中的每一个模型上运行 Eval 评测套件，以确保故障切换不会在无意中改变输出质量。我会单独处理安全拒答（Safety Refusal）：它们是作为成功响应返回的，只是带有表示拒答的停止原因（Stop Reason），因此我是依据停止原因而非 HTTP 状态码来触发路由切换。

使用**熔断器（Circuit Breaker）**来停止持续请求已经故障的服务。在连续失败 N 次后，我会打开熔断器并立即路由至备用链路，为主服务留出恢复时间。

当所有提供商都不可用时启用**优雅降级（Graceful Degradation）**。返回缓存响应、展示兜底提示信息，或将请求入队等待后续处理，而不是直接向用户报错。

实施**舱壁隔离（Bulkhead Isolation）**以防止单个组件的故障发生级联扩散。为 Agent 工作负载和 RAG 工作负载分配彼此独立的线程池。

在每一个层级设置**超时控制（Timeouts）**。LLM 调用可能会挂起；我会设置严格的超时时间并进行优雅处理。

核心原则是假设故障必然发生并围绕故障进行架构设计，而不是寄希望于故障不会出现。"

---

## 参考资料

- Gao et al. "Retrieval-Augmented Generation for Large Language Models: A Survey" (2024)
- Yao et al. "ReAct: Synergizing Reasoning and Acting in Language Models" (2023)
- Microsoft AI 架构模式：https://learn.microsoft.com/azure/architecture/patterns/

---

*下一篇：[应避免的反模式](02-anti-patterns.md)*
