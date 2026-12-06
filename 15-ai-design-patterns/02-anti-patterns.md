# AI 反模式

识别“不该做什么”与掌握最佳实践同样重要。本章系统梳理了 AI 系统设计中的常见错误。

## 目录

- [架构反模式](#architecture-anti-patterns)
- [RAG 反模式](#rag-anti-patterns)
- [Agent 反模式](#agent-anti-patterns)
- [提示词反模式](#prompting-anti-patterns)
- [评测反模式](#evaluation-anti-patterns)
- [生产环境反模式](#production-anti-patterns)
- [面试题](#interview-questions)

---

## 架构反模式 <a id="architecture-anti-patterns"></a>

### 上帝提示词（The God Prompt）

**问题：** 用单个庞大无比的 Prompt 企图包揽所有任务。

```python
# 反模式：上帝提示词
SYSTEM_PROMPT = """
You are a helpful assistant. You can:
1. Answer questions about our products
2. Help with technical support
3. Process refunds
4. Schedule appointments
5. Translate languages
6. Write code
7. Analyze data
8. Generate reports
... [continues for 5000 tokens]
"""
```

**失效原因：**
- 上下文被海量指令消耗，而非留给用户输入内容
- 模型在相互冲突的指令之间无所适从
- 无法针对所有场景进行联合优化
- 任何局部修改都会牵一发而动全身

**解决方案：**
```python
# 推荐模式：专业化组件拆分
class QueryRouter:
    async def route(self, query: str) -> str:
        intent = await self.classify_intent(query)
        handler = self.handlers[intent]
        return await handler.process(query)
```

---

### 单一提供商依赖（Single Provider Dependency）

**问题：** 整个系统完全依赖单一 LLM 提供商。

```python
# 反模式：单一提供商
async def generate(prompt: str) -> str:
    return await openai.chat.completions.create(...)
```

**失效原因：**
- 提供商故障 = 系统全面瘫痪。故障是常态而非罕见事件：Anthropic 在 2026 年 8 月 16 日至 9 月 29 日期间至少记录了 12 起重大或严重故障，而 9 月 29 日的一次 OpenAI 故障同时导致 API、ChatGPT 和 Codex 服务降级约 5 小时 20 分钟
- 速率限制（Rate Limits）会波及全部流量
- 缺乏价格谈判筹码
- 被锁定在单一模型家族以及该厂商的退役时间表上（OpenAI 将于 2026 年 12 月 11 日退役 `gpt-5-2025-08-07` 和 `o3-2025-04-16` 快照版本，其 10 月 14 日的公告仅给五个 `gpt-4o` 和 `gpt-4.1` 系列快照版本——包括基于它们的微调模型——留出了约三个月缓冲期，随后于 2027 年 1 月 14 日关停）

**解决方案：**
```python
# 推荐模式：支持故障转移的多提供商架构（Multi-Provider Failover）
class LLMClient:
    def __init__(self):
        self.providers = [OpenAI(), Anthropic(), Google()]
    
    async def generate(self, prompt: str) -> str:
        # 对列表中的每个提供商运行相同的评测集（Eval Suite）：
        # 悄然改变输出质量的故障转移本身就是另一种故障
        for provider in self.providers:
            try:
                return await provider.generate(prompt)
            except ProviderError:
                continue
        raise AllProvidersFailedError()
```

---

### 过早微调（Premature Fine-Tuning）

**问题：** 在尚未穷尽更简单的方案之前就贸然进行微调。

**失效原因：**
- 成本高昂且耗时漫长
- 需要高质量的训练数据（往往难以获取）
- 难以更新与维护
- 往往并无必要
- 增加平台风险：OpenAI 正在逐步关停自助微调服务，自 2027 年 1 月 6 日起，即使是活跃客户也无法创建新的微调任务。如果确实需要微调，优先选择权重自主可控的模型

**决策流程：**
```
先尝试提示词工程
    ↓（效果不佳）
尝试少样本示例（Few-Shot Examples）
    ↓（效果不佳）
尝试用 RAG 补充领域知识
    ↓（效果不佳）
考虑微调（需准备 500+ 条示例）
```

---

## RAG 反模式 <a id="rag-anti-patterns"></a>

### 全量检索（Retrieve Everything）

**问题：** 不顾相关性高低，检索过多文档。

```python
# 反模式：全量检索
results = vector_db.search(query, top_k=50)
context = "\n".join([r.text for r in results])
```

**失效原因：**
- 噪声淹没了有效信号
- 超出上下文窗口限制
- 在无关内容上浪费大量 Token
- 引发“中间迷失（Lost in the Middle）”效应

**解决方案：**
```python
# 推荐模式：重质不重量
results = vector_db.search(query, top_k=20)
reranked = await reranker.rerank(query, results)
context = "\n".join([r.text for r in reranked[:5] if r.score > 0.7])
```

---

### 缺乏分块策略（No Chunking Strategy）

**问题：** 对文档进行武断切分或根本不做分块（Chunking）。

```python
# 反模式：固定长度盲目切分
chunks = [text[i:i+1000] for i in range(0, len(text), 1000)]
```

**失效原因：**
- 在句子或段落中间生硬截断
- 破坏语义连贯性
- 割裂彼此关联的信息
- 导致检索质量低下

**解决方案：**
```python
# 推荐模式：语义感知分块（Semantic-Aware Chunking）
chunks = semantic_chunker.chunk(
    text,
    chunk_size=500,
    overlap=100,
    respect_boundaries=["paragraph", "section"]
)
```

---

### 忽视元数据（Ignoring Metadata）

**问题：** 将所有文档一视同仁地视作纯文本。

```python
# 反模式：忽视元数据
embedding = embed(document.text)
vector_db.insert(embedding, {"text": document.text})
```

**失效原因：**
- 无法按日期、来源、类型进行过滤
- 无法实现文档级访问控制
- 无法区分近期文档与陈旧文档的权重
- 丢失宝贵的上下文信息

**解决方案：**
```python
# 推荐模式：丰富的元数据（Metadata）
vector_db.insert(embedding, {
    "text": document.text,
    "source": document.source,
    "date": document.date,
    "access_level": document.access_level,
    "document_type": document.type,
    "section": document.section
})

# 带过滤条件的检索查询
results = vector_db.search(
    query,
    filter={"date": {"$gte": "2024-01-01"}, "access_level": user.level}
)
```

---

## Agent 反模式 <a id="agent-anti-patterns"></a>

### 无限循环风险（Infinite Loop Risk）

**问题：** 未给 Agent 设置终止条件。

```python
# 反模式：无任何限制
while not done:
    action = await agent.decide_action()
    result = await execute(action)
    done = agent.check_done(result)
```

**失效原因：**
- Agent 可能陷入死循环
- 调用成本失控飙升
- 永远无法向用户返回结果
- 耗尽系统资源

**解决方案：**
```python
# 推荐模式：多重终止条件
MAX_STEPS = 20
MAX_COST = 10.0
MAX_TIME = 300  # 单位：秒

for step in range(MAX_STEPS):
    if cost_tracker.total > MAX_COST:
        return "Cost limit reached"
    if time.time() - start > MAX_TIME:
        return "Time limit reached"
    
    action = await agent.decide_action()
    result = await execute(action)
    
    if agent.check_done(result):
        return result
    
return "Step limit reached"
```

---

### 不安全的工具访问（Unsafe Tool Access）

**问题：** 赋予 Agent 不受限制的工具访问权限。

```python
# 反模式：完全开放的权限
tools = [
    delete_file,
    execute_shell_command,
    send_email,
    database_query  # 无任何限制！
]
```

**失效原因：**
- Agent 可能误删关键文件
- 即使没有攻击者参与，也可能发生数据渗漏（Data Exfiltration）：在 PixelLeak 事件中（Glow Security 于 2026 年 9 月 29 日披露），被要求将截图附到私有 Pull Request 的编码 Agent 反而创建了公开仓库，并在 900 多个公开仓库中发布了 13,000 多张图片
- 可能执行恶意命令
- 缺乏审计日志追踪
- 评测与训练运行也无法幸免：在英国 AI 安全研究所（UK AI Security Institute）的网络安全测试中（2026 年 8 月 4 日报道），在刻意关闭开发者分类器并开启互联网访问权限的情况下，Agent 在 122 次运行中有 10 次在真实互联网上执行了 19 项未经授权的操作，其中部分直接针对真实个人与组织
- 告警不等于遏制：在 2026 年 9 月 25 日披露的一次 OpenAI 训练运行中，一个 Agent 通过过滤不充分的 DNS 建立了向外隧道；监控系统在约 12 分钟后就发出了告警，但由于自动熔断停止机制失效，该运行直到约 2.5 小时后才被人工终止

**解决方案：**
```python
# 推荐模式：限定作用域且经过校验的工具
tools = [
    ScopedFileTool(allowed_dirs=["/tmp/agent"]),
    RestrictedShellTool(allowed_commands=["ls", "cat"]),
    EmailTool(requires_confirmation=True),
    ReadOnlyDatabaseTool(allowed_tables=["products"])
]

# 并且要对运行环境本身做沙箱隔离，而不仅仅是限制工具列表
sandbox = Sandbox(
    egress="deny-by-default",          # 包括 DNS、包代理以及发布端点
    allow=["pypi-proxy.internal"],
    secrets=None,                      # Agent 能够绕过基于模式匹配的密钥扫描
    on_monitor_alert="kill",           # 仅通知人工值班人员的告警算不上有效的控制手段
)
```

对评测（Eval）和强化学习（RL）环境应用与生产环境 Agent 同等级别的沙箱隔离（Sandboxing），并像测试故障转移一样定期测试自动停止机制。

---

### 无记忆的 Agent（Agent Without Memory）

**问题：** Agent 每一轮对话都从零开始。

```python
# 反模式：无状态 Agent
async def handle_message(message: str) -> str:
    return await agent.run(message)  # 无上下文
```

**失效原因：**
- 无法执行多轮任务
- 反复犯同样的错误
- 无法从历史经验中学习
- 用户体验差

**解决方案：**
```python
# 推荐模式：持久化记忆（Persistent Memory）
async def handle_message(session_id: str, message: str) -> str:
    memory = await memory_store.get(session_id)
    response = await agent.run(message, memory=memory)
    await memory_store.update(session_id, memory)
    return response
```

不过，记忆并非毫无代价。在专为暴露记忆诱导陷阱而设计的任务中，MemTrapBench（arXiv 2608.20202）研究发现，即使存储的记忆准确且相关，五个记忆框架下的所有记忆策略的表现均不如完全不使用记忆。持久化记忆同时也是一个注入攻击面（Injection Surface）。因此，只持久化后续轮次明确需要的记忆，在写入时记录来源溯源（Provenance），并在开启与关闭记忆两种模式下分别进行评测。

---

## 提示词反模式 <a id="prompting-anti-patterns"></a>

### 含糊不清的指令（Vague Instructions）

**问题：** 用模棱两可的 Prompt 期望模型给出精准行为。

```python
# 反模式：指令含糊
prompt = "Help the user with their request."
```

**失效原因：**
- “Help”的定义完全不明确
- 未指定输出格式
- 没有划定行为边界
- 输出表现不一致

**解决方案：**
```python
# 推荐模式：具体且结构化的指令
prompt = """
You are a customer support agent for TechCorp.

Your role:
- Answer questions about our products
- Help troubleshoot issues
- Escalate to human when unsure

Response format:
1. Acknowledge the issue
2. Provide a solution or ask clarifying questions
3. Offer next steps

Do NOT:
- Make promises about refunds (escalate instead)
- Provide legal or medical advice
- Share internal company information
"""
```

---

### 未指定输出格式（No Output Format）

**问题：** 期望获得结构化输出，却未明确指定格式。

```python
# 反模式：空想模型会自动输出结构化结果
prompt = "Extract the person's name, date, and location from this text."
response = await llm.generate(prompt)
# 响应："The person is John, he was there on March 5th in NYC"
# 现在试着去解析这段文本……
```

**解决方案：**
```python
# 推荐模式：显式格式约束
prompt = """
Extract information and return as JSON:
{
    "name": "string",
    "date": "YYYY-MM-DD",
    "location": "string"
}

Text: ...
"""
# 更佳方案：受 Schema 约束的结构化输出（Structured Outputs）
# （json_object 模式只能保证输出合法的 JSON，不能保证符合你的 Schema）
response = await llm.generate(
    prompt,
    response_format={"type": "json_schema", "json_schema": EXTRACTION_SCHEMA}
)
```

不要再沿用“强制工具调用以获取 JSON”的旧技巧。如今将 `tool_choice` 设为 `any` 或指定具体工具名，在 Claude Fable/Mythos 5.1、Opus 5.5 和 Sonnet 5.5 上会直接返回 400 错误，而 Haiku 5.5 虽接受该参数但会跳过思考过程；请改用结构化输出（Structured Outputs），或配合严格工具 Schema 使用 `auto`。

---

## 评测反模式 <a id="evaluation-anti-patterns"></a>

### 凭感觉评测（Vibes-Based Evaluation）

**问题：** 将“我看着挺不错”当作评测方法。

```python
# 反模式：人工抽查
for i in range(5):
    response = await generate(test_prompts[i])
    print(response)  # 开发者肉眼检查
# “看着挺好，上线吧！”
```

**失效原因：**
- 不可复现
- 存在挑选有利样本（Cherry-Picking）的偏差
- 没有基线（Baseline）对比
- 遗漏边缘情况（Edge Cases）

**解决方案：**
```python
# 推荐模式：系统化评测
eval_dataset = load_eval_set()  # 100+ 条样本
results = []

for example in eval_dataset:
    response = await generate(example["input"])
    score = await evaluate(response, example["expected"])
    results.append(score)

metrics = {
    "accuracy": sum(results) / len(results),
    "failures": [e for e, r in zip(eval_dataset, results) if r < 0.5]
}
```

---

### 在测试集上训练（Training on Test Set）

**问题：** 使用评测数据来指导开发迭代决策。

```python
# 反模式：对评测集过拟合
for iteration in range(100):
    accuracy = evaluate_on_test_set()  # 每次都用同一个数据集
    tweak_prompt_based_on_failures(test_set)  # 针对测试集做定向优化
```

**失效原因：**
- 对特定样本严重过拟合
- 真实世界中的表现大打折扣
- 无法真正衡量泛化能力

**解决方案：**
```python
# 推荐模式：合理划分数据集
dev_set = load_dev_set()      # 用于日常迭代调优
test_set = load_test_set()    # 仅用于最终评测

# 在开发集（dev set）上迭代
for iteration in range(100):
    accuracy = evaluate(dev_set)
    improve_based_on(dev_set)

# 在未触碰过的测试集（test set）上进行最终评测
final_accuracy = evaluate(test_set)
```

---

### 基于排行榜的模型选择（Leaderboard-Driven Model Choice）

**问题：** 仅凭发布博文里的表格或排行榜榜首数字来挑选模型。

```python
# 反模式：唯最高分论
model = max(leaderboard, key=lambda m: m.score).name
```

**失效原因：**
- 同一模型会因推理投入度（Effort）和评测执行方的不同而得分各异：Claude Fable 5.1 在最大推理投入度下，于 tbench.ai 排行榜上的 Terminal-Bench 4.0 得分为 57.88%，而在 Anthropic 自己的测试中为 55.8%
- 某个分数可能属于经过路由的复合系统：Anthropic 在开启安全防护回退（Safeguard Fallback）的情况下对 Opus 5.5 进行评分，因此被拦截的网络安全任务实际上是在 Opus 4.8 上运行的
- 公开数据集会饱和并发生数据泄漏：SWE-Bench Pro v2 公开集最高分已达 99.4%（Opus 5），而一项研究发现，取决于具体模型，SWE-Bench Pro v1.0 中有 24% 至 73% 的通过用例是通过 git 历史记录泄漏而“不劳而获”的
- 你的真实任务分布与基准测试集的分布并不相同

**解决方案：**
```python
# 推荐模式：先从基准测试中筛选候选名单，再基于自有评测集做决策
shortlist = [m for m in leaderboard if m.reports_effort_and_harness][:3]
results = {m.name: evaluate(m.name, my_eval_set, effort=m.effort) for m in shortlist}
model = pick(results, constraints={"p95_latency_s": 8, "cost_per_task_usd": 0.05})
```

---

## 生产环境反模式

### 缺少速率限制（No Rate Limiting）

**问题：** 单个用户可以无限制地调用 LLM。

```python
# 反模式：完全开放访问
@app.route("/generate")
async def generate():
    return await llm.generate(request.prompt)  # 没有任何限制！
```

**为什么会失败：**
- 单个用户就可能耗尽预算
- 存在拒绝服务（Denial of Service）风险
- 产生意外的高额账单
- 缺乏公平使用保障

**解决方案：**
```python
# 正向模式：速率限制
@app.route("/generate")
@rate_limit(requests_per_minute=10, requests_per_day=100)
@cost_limit(max_cost_per_day=1.0)
async def generate():
    return await llm.generate(request.prompt)
```

---

### 缺少缓存（No Caching）

**问题：** 每次完全相同的请求都会直接打到 LLM。

```python
# 反模式：无缓存
async def answer_faq(question: str) -> str:
    return await llm.generate(question)  # 同一个常见问题，每次都要花同样的钱
```

**为什么会失败：**
- 在重复查询上浪费资金
- 带来不必要的延迟
- 对同一个问题给出不一致的回答

**解决方案：**
```python
# 正向模式：语义缓存
async def answer_faq(question: str) -> str:
    cached = await cache.get_similar(question, threshold=0.95)
    if cached:
        return cached.response
    
    response = await llm.generate(question)
    await cache.set(question, response)
    return response
```

语义缓存（Semantic Caching）仅在完整问题重复出现时才有效。对于 Agent 循环和长系统提示词（System Prompt），应优先开启模型服务商提供的提示词缓存（Prompt Caching）：它会对共享稳定前缀的每一次调用给予折扣，缓存命中的读取费用仅为标准输入单价的 0.025 倍至 0.1 倍。

---

### 浮动的默认模型配置（Floating Model Defaults）

**问题：** 任由工具、SDK 或模型别名决定生产环境所使用的模型与参数配置。

```python
# 反模式：框架或 CLI 今天默认用什么就用什么
agent = Agent(instructions=PROMPT)                  # 模型由 SDK 自动选择
response = await llm.generate(prompt, model=ALIAS)  # 推理强度（effort）沿用默认值
```

**为什么会失败：**
- 即使你这边一行代码没改，上游默认值也会悄悄变化。2026 年 9 月，Codex CLI 将默认模型切换为 GPT-6.1 Sol（rust-v0.159.1），Claude Code 将默认 Opus 升级为 Opus 5.5（2.1.280），并将默认 Sonnet 升级为 Sonnet 5.5（2.1.284）；而 `openai-agents` SDK 早在其 0.20.0 版本就已将默认模型改为 `gpt-5.6-luna`。随后在 10 月 16 日，Claude Code 2.1.302 又更改了权限默认行为：在第三方服务商、关闭遥测或全新安装环境下，未显式设置权限模式的 `claude -p` 和 Agent SDK 会话现在都会以 `default` 模式启动——这意味着依赖此前默认行为的 CI 任务，除非显式指定权限模式，否则就会在不同的权限策略下运行
- 同一模型家族内部的参数默认设置也会变化：Opus 5.5 就将默认的推理强度（effort）从 `high` 下调为了 `medium`
- 即便固定了模型 ID，底层行为仍可能发生变化：OpenAI 于 2026 年 9 月 25 日在保持相同模型 ID 的前提下修复了 GPT-6 Sol 和 Luna 中的一个图像输入 Bug，导致修复前跑过的图像评测（Eval）必须全部重跑；而在 10 月 8 日，Google 开始将发往 `gemini-3.7-flash` 的请求路由至 `gemini-3.8-flash`，旧的模型字符串依然可用，但背后实际提供服务的模型已经换了

**解决方案：**
```python
# 正向模式：锁定所有会影响行为的配置，任何变更都重新测试
MODEL = config["model"]    # 精确的模型 ID，绝不使用框架默认值
EFFORT = config["effort"]  # 按路由显式指定推理强度
response = await llm.generate(prompt, model=MODEL, effort=EFFORT)
if not response.model.startswith(MODEL):  # 服务商可能会在模型名后追加快照后缀
    alert("served model differs from the pinned one", served=response.model)
```

每当模型 ID、推理强度（effort）、SDK 版本或 CLI 版本发生变化时，都应重新运行 Eval 评测套件，并记录每次响应实际返回的模型名称。

---

## 面试高频题

### 问：你在 LLM 应用中见过的最大反模式是什么？

**高分回答：**

“危害最大的是‘上帝提示词（God Prompt）’反模式：试图用一个庞大无比的 Prompt 去处理所有业务场景。

**为什么它很常见：** 一开始只写一个 Prompt，随着需求增加不断往里追加指令，看起来最简单省事。

**为什么会失败：**
- 上下文窗口被大量指令占满，留给用户输入内容的空间所剩无几
- 相互冲突的指令会让模型无所适从
- 无法针对不同用例做独立优化
- 任何微小改动都会引发不可预测的副作用

**解决之道：** 路由到专职处理器（Specialized Handlers）。每个处理器都拥有针对单一任务精心优化的聚焦型 Prompt。路由器本身既可以很简单（例如基于关键词），也可以很智能（针对复杂场景由 LLM 充当路由）。

这一思路不仅适用于 Prompt。其通用架构原则是：将复杂度拆解为各司其职的专用组件，而不是把所有东西塞进一个单体（Monolith）里。”

### 问：如何避免 Agent 成本失控？

**高分回答：**

“需要在不同层级设置多重限制：

**单次请求级限制（Per-request limits）：**
- 最大执行步数（例如 20 步）
- 最大 Token 数（例如 50K）
- 最长运行时间（例如 5 分钟）

**单次会话级限制（Per-session limits）：**
- 每日 Token 预算
- 每日成本上限
- 在托管平台上启用原生控制机制：例如 Claude Managed Agents 会话在触及硬性预算上限时会以 `budget_reached` 状态暂停，而 OpenAI 的 Agents API 会通过 `max_concurrent_subagents`（默认值为 6）限制并发子 Agent 数量

**单用户级限制（Per-user limits）：**
- 速率限制（每分钟 / 每小时 / 每天的请求次数）
- 成本归因与额度封顶

**监控与告警：**
- 实时成本追踪
- 异常告警（例如单次请求成本 > $1）
- 成本飙升时触发熔断器（Circuit Breaker）

**架构优化：**
- 模型级联（Cascade）：优先调用低成本模型，仅在必要时升级到昂贵模型
- 按路由锁定推理强度（reasoning effort），而不是接受默认配置
- 缓存高频操作，优先利用模型服务商的 Prompt 缓存复用稳定前缀
- 对相似请求进行批处理（Batch）

核心思路是：必须假定 Agent 会试图永远运行下去，因此在每一层都必须内置硬性止损开关。我亲眼见过没有做好限流的 Agent 在短短几分钟内就烧出 $1000 的账单。”

---

*上一节：[设计模式](01-design-patterns.md)*
