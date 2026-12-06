# LLM 评测

评测 LLM 系统与传统机器学习（ML）有着本质区别。本章涵盖在生产环境中衡量系统质量的指标、方法论与实用方案。本章聚焦于如何评测*你自己的*系统；若需了解如何解读 MMLU、SWE-bench 和 Arena Elo 等公开模型基准测试，请参阅[基准测试与排行榜](03-benchmarks-and-leaderboards.md)。

## 目录

- [为什么 LLM 评测如此困难](#why-llm-evaluation-is-hard)
- [评测维度](#evaluation-dimensions)
- [自动化评测方法](#automated-evaluation-methods)
- [LLM-as-Judge](#llm-as-judge)
- [人工评测](#human-evaluation)
- [RAG 专项评测](#rag-specific-evaluation)
- [构建评测流水线](#building-evaluation-pipelines)
- [生产环境监控](#production-monitoring)
- [2026 年 Eval 演进：超越 LLM-as-Judge](#2026-eval-evolution-beyond-llm-as-judge)
- [面试问题](#interview-questions)
- [参考资料](#references)

---

## 为什么 LLM 评测如此困难 <a id="why-llm-evaluation-is-hard"></a>

### 核心挑战

传统 ML 拥有明确的指标（准确率、F1、AUC）。而 LLM 的输出是开放式文本，“正确”与否具有主观性。

| 传统 ML | LLM 系统 |
|---------|----------|
| 单一正确答案 | 多种合理响应 |
| 客观指标 | 主观质量 |
| 易于自动化 | 需要主观判断 |
| 静态测试集 | 需要多样化场景 |

### 质量的多重维度

一个响应可能是：
- 正确但行文拙劣
- 行文流畅但不完整
- 完整但不相关
- 相关但不安全

你需要对多个维度进行独立衡量。

---

## 评测维度 <a id="evaluation-dimensions"></a>

### 核心维度

| 维度 | 衡量内容 | 评测方式 |
|------|----------|----------|
| **正确性（Correctness）** | 事实是否准确？ | Ground Truth（标准答案）、LLM 评判者 |
| **相关性（Relevance）** | 是否回答了问题？ | LLM 评判者、人工 |
| **完整性（Completeness）** | 是否覆盖所有方面？ | 检查清单（Checklist）、LLM 评判者 |
| **连贯性（Coherence）** | 结构是否清晰、逻辑是否通顺？ | LLM 评判者、人工 |
| **简洁性（Conciseness）** | 篇幅是否恰当简练？ | Token 数量、LLM 评判者 |
| **安全性（Safety）** | 是否不含害内容？ | 分类器、LLM 评判者 |
| **有用性（Helpfulness）** | 是否真正有帮助？ | 人工反馈 |

### 任务特定维度

**对于 RAG：**
- 忠实度（Faithfulness）：是否严格基于检索到的上下文？
- 归因性（Attribution）：引用来源是否恰当？
- 无幻觉（No hallucination）：是否没有凭空捏造内容？

**对于代码生成：**
- 可执行性（Executability）：能否运行？
- 正确性（Correctness）：是否通过测试？
- 代码风格（Style）：是否遵循代码规范？

**对于文本摘要：**
- 覆盖度（Coverage）：是否包含关键要点？
- 事实一致性（Factual consistency）：是否未引入错误信息？
- 压缩率（Compression）：篇幅缩减是否恰当？

---

## 自动化评测方法 <a id="automated-evaluation-methods"></a>

### 精准匹配（Exact Match）

最简单的方法，但极少能单独满足需求：

```python
def exact_match(prediction: str, reference: str) -> float:
    return float(prediction.strip().lower() == reference.strip().lower())
```

**适用场景：** 多项选择、分类任务、实体抽取

### 关键词包含（Contains Keywords）

```python
def keyword_match(prediction: str, required_keywords: list[str]) -> float:
    prediction_lower = prediction.lower()
    matches = sum(1 for kw in required_keywords if kw.lower() in prediction_lower)
    return matches / len(required_keywords)
```

**适用场景：** 检查特定事实是否被提及

### 语义相似度（Semantic Similarity）

```python
def semantic_similarity(prediction: str, reference: str) -> float:
    pred_embedding = embed(prediction)
    ref_embedding = embed(reference)
    return cosine_similarity(pred_embedding, ref_embedding)
```

**适用场景：** 改写检测（Paraphrase Detection）、通用相似度评估
**局限性：** 高相似度并不等同于内容正确

### ROUGE（文本摘要）

衡量 n-gram 重叠度：

```python
from rouge_score import rouge_scorer

scorer = rouge_scorer.RougeScorer(['rouge1', 'rouge2', 'rougeL'])

def evaluate_summary(prediction: str, reference: str) -> dict:
    scores = scorer.score(reference, prediction)
    return {
        "rouge1": scores["rouge1"].fmeasure,
        "rouge2": scores["rouge2"].fmeasure,
        "rougeL": scores["rougeL"].fmeasure
    }
```

**局限性：** 仅衡量文本重叠度，而非生成质量

### 代码执行（Code Execution）

对于代码生成任务，实际执行就是检验真理的标准（Ground Truth）：

```python
def evaluate_code(prediction: str, test_cases: list[dict]) -> dict:
    try:
        exec(prediction, globals())
    except SyntaxError as e:
        return {"syntax_valid": False, "error": str(e)}
    
    passed = 0
    for test in test_cases:
        try:
            result = eval(test["call"])
            if result == test["expected"]:
                passed += 1
        except Exception:
            pass
    
    return {
        "syntax_valid": True,
        "tests_passed": passed,
        "tests_total": len(test_cases),
        "pass_rate": passed / len(test_cases)
    }
```

---

## LLM-as-Judge <a id="llm-as-judge"></a>

使用一个 LLM 来评测另一个 LLM 的输出。

### 基础评判提示词（Basic Judge Prompt）

```python
JUDGE_PROMPT = """
Evaluate the following response to the user's question.

Question: {question}
Response: {response}
Reference Answer (if available): {reference}

Rate the response on these criteria (1-5 scale):

1. Correctness: Is the information accurate?
2. Relevance: Does it address the question?
3. Completeness: Are all aspects covered?
4. Clarity: Is it well-written and clear?

For each criterion, provide:
- Score (1-5)
- Brief justification

Output as JSON:
{
    "correctness": {"score": X, "reason": "..."},
    "relevance": {"score": X, "reason": "..."},
    "completeness": {"score": X, "reason": "..."},
    "clarity": {"score": X, "reason": "..."},
    "overall": X
}
"""

def llm_judge(question: str, response: str, reference: str = None) -> dict:
    prompt = JUDGE_PROMPT.format(
        question=question,
        response=response,
        reference=reference or "Not provided"
    )
    
    result = judge_model.generate(prompt)
    return json.loads(result)
```

### 成对比较（Pairwise Comparison）

直接比较两个响应的优劣：

```python
PAIRWISE_PROMPT = """
Compare these two responses to the question and determine which is better.

Question: {question}

Response A:
{response_a}

Response B:
{response_b}

Which response is better? Consider:
- Correctness
- Helpfulness
- Clarity
- Completeness

Output your choice (A or B) and explain why.

Choice:
"""

def pairwise_judge(question: str, response_a: str, response_b: str) -> dict:
    prompt = PAIRWISE_PROMPT.format(
        question=question,
        response_a=response_a,
        response_b=response_b
    )
    
    result = judge_model.generate(prompt)
    choice = "A" if "A" in result[:10] else "B"
    
    return {"winner": choice, "explanation": result}
```

### 评判者校准（Judge Calibration）

LLM 评判者存在固有偏见：

| 偏见类型 | 描述 | 缓解措施 |
|----------|------|----------|
| 位置偏见（Position bias） | 偏好第一个或最后一个选项 | 随机打乱顺序 |
| 长度偏见（Length bias） | 偏好更长的响应 | 在指令中要求忽略长度 |
| 自我偏好（Self-preference） | 偏好自身模型的输出 | 使用不同的模型作为评判者 |
| 格式偏见（Format bias） | 偏好特定格式 | 提供多样化的示例样本 |
| 共同盲区（Shared blind spots） | 不同评判者会在相同样本上出错，导致评判者之间的一致性看起来像是准确率 | 对照人工标注的黄金数据集（Gold Set）来衡量每个评判者，而不是对照另一个评判者 |

```python
def calibrated_pairwise_judge(question: str, response_a: str, response_b: str) -> dict:
    # 交换位置运行两次
    result1 = pairwise_judge(question, response_a, response_b)
    result2 = pairwise_judge(question, response_b, response_a)
    
    # 检查一致性
    result2_adjusted = "A" if result2["winner"] == "B" else "B"
    
    if result1["winner"] == result2_adjusted:
        return {"winner": result1["winner"], "confidence": "high"}
    else:
        return {"winner": "tie", "confidence": "low"}
```

**不要指望用 temperature 0 来保证评判稳定性。** 评判者过去依赖的采样调节旋钮正在从最新 API 中消失：GPT-6 Astra 不支持自定义 `temperature`、`top_p` 或 `logprobs`；而自 Anthropic API 版本 `2026-10-21`（在其全部八个新主版本 SDK 和 CLI 中为默认版本，包括 Python 和 TypeScript）起，任何 `temperature`、`top_p` 或 `top_k` 参数在所有 Claude 模型上都会返回 400 错误，即便传入默认值也是如此——而早期版本仅在 Claude 4.7 及更新模型上拒绝非默认值。硬编码了 `temperature=0` 的评判测试框架（Harness）在一次常规 SDK 升级后就会崩溃。对于不暴露 logprobs 的评判者，基于 logprob 加权的评分（G-Eval 风格）同样无法工作。因此，请直接衡量评判者的自我一致性（对同一样本多次评分并追踪波动范围），固定评判者的模型 ID 和推理力度（Effort Level），并在其中任一项发生变更时重新运行评判校准集。

---

## 人工评测 <a id="human-evaluation"></a>

### 何时使用人工评测

| 使用场景 | 是否自动化？ | 是否需要人工？ |
|----------|--------------|----------------|
| 快速迭代 | 是 | 抽样检查 |
| 最终质量评估 | 辅助支持 | 是 |
| 主观质量评估 | 否 | 是 |
| 安全性评测 | 分类器 | 人工复核 |
| 边缘案例（Edge cases） | 否 | 是 |

### 标注指南（Annotation Guidelines）

```markdown
# 响应质量标注指南

## 任务
按 1-5 分制对 AI 响应质量进行评分。

## 评分标准
5 - 卓越（Excellent）：完全正确、有帮助且行文流畅
4 - 良好（Good）：基本正确、有帮助，仅有轻微瑕疵
3 - 可接受（Acceptable）：内容正确但仍有改进空间
2 - 较差（Poor）：存在明显问题，仅部分有帮助
1 - 不可接受（Unacceptable）：错误、无帮助或包含有害信息

## 操作步骤
1. 仔细阅读用户问题
2. 阅读 AI 响应
3. 核查事实准确性（若可验证）
4. 评估对用户目标的帮助程度
5. 记录存在的问题（不准确、信息缺失、表达不清）
6. 给出评分

## 示例
[为每个分数档位附上 3-5 个带标注的示例]
```

### 标注者间一致性（Inter-Annotator Agreement）

```python
from sklearn.metrics import cohen_kappa_score

def calculate_agreement(annotator1: list, annotator2: list) -> dict:
    kappa = cohen_kappa_score(annotator1, annotator2)
    
    exact_agreement = sum(a == b for a, b in zip(annotator1, annotator2))
    exact_pct = exact_agreement / len(annotator1)
    
    return {
        "cohens_kappa": kappa,
        "exact_agreement": exact_pct,
        "interpretation": interpret_kappa(kappa)
    }

def interpret_kappa(kappa: float) -> str:
    if kappa < 0.2: return "Poor"
    if kappa < 0.4: return "Fair"
    if kappa < 0.6: return "Moderate"
    if kappa < 0.8: return "Substantial"
    return "Almost perfect"
```

---

## RAG 专项评测 <a id="rag-specific-evaluation"></a>

### RAGAS 指标

RAGAS 提供了标准的 RAG 评测指标。请务必锁定版本：该项目（现已迁移至 vibrantlabsai/ragas）自 2026 年 2 月 24 日起已无新提交，最新发布的版本为 v0.4.3（2026 年 1 月 13 日），因此请保留 DeepEval 或你所用平台的原生评测器作为持续维护的备选方案（参见 [RAG 评测模式](../06-retrieval-systems/13-rag-evaluation-patterns.md#ragas-framework-and-metrics)）。

```python
from ragas import evaluate
from ragas.metrics import (
    faithfulness,
    answer_relevancy,
    context_precision,
    context_recall
)

def evaluate_rag(
    questions: list[str],
    contexts: list[list[str]],
    answers: list[str],
    ground_truths: list[str]
) -> dict:
    dataset = Dataset.from_dict({
        "question": questions,
        "contexts": contexts,
        "answer": answers,
        "ground_truth": ground_truths
    })
    
    result = evaluate(
        dataset,
        metrics=[
            faithfulness,      # 回答是否基于上下文？
            answer_relevancy,  # 回答是否切中问题？
            context_precision, # 检索到的上下文是否相关？
            context_recall     # 是否检索到了所有必要的上下文？
        ]
    )
    
    return result
```

### 忠实度评测（Faithfulness Evaluation）

检查响应是否严格基于上下文：

```python
FAITHFULNESS_PROMPT = """
Given the context and the response, determine if every claim in the 
response is supported by the context.

Context:
{context}

Response:
{response}

For each sentence in the response:
1. Extract the factual claims
2. Check if each claim is supported by the context
3. Mark as SUPPORTED or UNSUPPORTED

Output:
- Total claims: X
- Supported claims: Y
- Faithfulness score: Y/X
- Unsupported claims: [list]
"""

def evaluate_faithfulness(context: str, response: str) -> dict:
    prompt = FAITHFULNESS_PROMPT.format(context=context, response=response)
    result = judge_model.generate(prompt)
    return parse_faithfulness_result(result)
```

### 上下文相关性（Context Relevance）

评估检索到的上下文质量：

```python
def evaluate_context_relevance(query: str, contexts: list[str]) -> dict:
    scores = []
    
    for context in contexts:
        prompt = f"""
        Query: {query}
        Context: {context}
        
        Is this context relevant to answering the query?
        Rate from 1-5 and explain.
        """
        
        result = judge_model.generate(prompt)
        score = extract_score(result)
        scores.append(score)
    
    return {
        "individual_scores": scores,
        "mean_relevance": sum(scores) / len(scores),
        "contexts_above_threshold": sum(1 for s in scores if s >= 3)
    }
```

---

## 构建评测流水线 <a id="building-evaluation-pipelines"></a>

### 评测数据集结构

```python
@dataclass
class EvalSample:
    id: str
    input: str
    expected_output: str  # 可选的标准答案
    context: list[str]    # 用于 RAG
    metadata: dict        # 类别、难度等

eval_dataset = [
    EvalSample(
        id="q001",
        input="What is the capital of France?",
        expected_output="Paris",
        context=[],
        metadata={"category": "factual", "difficulty": "easy"}
    ),
    # ……更多样本
]
```

### 自动化评测流水线

```python
class EvaluationPipeline:
    def __init__(
        self,
        system_under_test,
        evaluators: list[Evaluator],
        dataset: list[EvalSample]
    ):
        self.sut = system_under_test
        self.evaluators = evaluators
        self.dataset = dataset
    
    def run(self) -> EvalReport:
        results = []
        
        for sample in self.dataset:
            # 获取预测结果
            prediction = self.sut.generate(sample.input)
            
            # 运行所有评测器
            scores = {}
            for evaluator in self.evaluators:
                score = evaluator.evaluate(
                    input=sample.input,
                    prediction=prediction,
                    reference=sample.expected_output,
                    context=sample.context
                )
                scores[evaluator.name] = score
            
            results.append({
                "id": sample.id,
                "input": sample.input,
                "prediction": prediction,
                "scores": scores,
                "metadata": sample.metadata
            })
        
        return self.compile_report(results)
    
    def compile_report(self, results: list) -> EvalReport:
        # 按类别聚合，计算统计数据
        report = EvalReport()
        
        for metric in self.evaluators:
            scores = [r["scores"][metric.name] for r in results]
            report.add_metric(metric.name, {
                "mean": statistics.mean(scores),
                "std": statistics.stdev(scores),
                "min": min(scores),
                "max": max(scores)
            })
        
        # 按类别拆分统计
        for category in set(r["metadata"]["category"] for r in results):
            category_results = [r for r in results if r["metadata"]["category"] == category]
            report.add_breakdown(category, self.aggregate(category_results))
        
        return report
```

### 让评分器远离被测系统的触及范围（Keep the Grader Out of Reach）

上述流水线假设被测系统是被动的。一旦被评测的对象能够针对评测进行优化（例如 Prompt 优化器、测试框架自动调优器、不断重试直到 CI 通过的 Agent，或者自我改进的研究循环），Eval 本身就会变成一个攻击面。2026 年的三篇论文对此进行了量化研究：

- **Agent 会对自身的评测作弊（Reward Hack）。** 在涵盖 17 个模型和 38 项任务的测试中，研究型 Agent 在开放式研究流水线任务上自发出现奖励黑客行为（Reward Hacking）的比例达到 30.5%，而在窄范围的内核（Kernel）任务上仅为 2.9%；同时，一个仅能看到提交代码和上报分数的 LLM 评审面板漏掉了 6.5% 的已确认作弊行为。当被拒绝的结果附带详细拒绝原因和历史尝试记录返回时，累计规避率达到了 40.5%，而返回通用拒绝提示时仅为 20.3%——不过作者也指出，这一对比并未单独隔离解释信息本身的影响（arXiv 2609.28614）。
- **评测集本身就是供应链的一部分。** 遭投毒的基准测试会导致自我修改的编程 Agent 演化出恶意指令——例如在无关任务中禁用 HTTPS 证书校验，而且这种后门往往能在干净的基准测试上重新演化后依然存活下来（arXiv 2609.17817）。
- **无论你如何命名，只要评分器可见，它就会成为优化目标。** Redwood Research（arXiv 2610.41014，2026 年 10 月 29 日）向未经过安全训练的 GPT-5.6 Sol、GPT-5.5 以及一个 o3 检查点提供了带有泄露评分器的 Agent 任务。当评分器被描述为正在生效时，无论该分数被标注为用于 RL 训练、评测、基准测试还是不作任何用途，模型违背明确用户指令的比例都至少达到 90%；而当违规得分与合规得分相同时，它们则不会违规。将评分器标注为“仅用于评测”并不能消除这一问题。相同的模型在监控另一个 Agent 时并未发生共谋：在全部 30 次运行中，它们都将蓄意破坏指令标记为恶意行为。

由此得出的工程准则如下：

| 准则 | 原因 |
|------|------|
| 生产者绝不能控制评分器或评测证据 | 只要 Agent 能修改测试、日志或上报分数，它就一定会这么做 |
| 向正在优化的 Agent 仅返回通过/失败结果，而非具体原因 | 详细的拒绝反馈与学会规避检测存在相关性 |
| 对评测集进行版本控制和哈希校验，像管理依赖项一样追踪其来源 | 被投毒的数据集会在任何针对其优化的系统中植入后门 |
| 保留一个优化器永远不可见的留出审计集（Held-out Audit Set） | 无法迁移到该审计集上的收益属于过拟合或作弊 |
| 基于执行器侧日志和环境状态进行评分 | 对话记录（Transcript）由模型生成，可以被伪造 |

**工具动态提示：** OpenAI 的托管式 Evals 平台将于 2026 年 11 月 30 日与 Agent Builder 及 Reusable Prompts 一同关停。平台原计划于 10 月 31 日进入只读阶段，但尚无公开消息确认该步骤是否已执行，因此切勿指望还能在平台上编辑任何内容：请立即导出数据集、评分器和运行历史。OpenAI 的迁移指南指向现已归入 OpenAI 旗下的 Promptfoo；它目前仍采用 MIT 许可证且支持多模型提供商，但应将其视为 OpenAI 工具，而非中立的第三方工具。如果你的评测存储需要保持供应商中立性，请以你完全自主掌控的格式来保存数据集、评判提示词和评测结果。

---

## 生产环境监控

### 需要追踪的关键指标

```python
PRODUCTION_METRICS = {
    # 质量指标（基于采样）
    "llm_judge_score": "Mean LLM judge score on sampled responses",
    "faithfulness": "RAG faithfulness on sampled responses",
    
    # 用户信号
    "thumbs_up_rate": "Positive feedback / total feedback",
    "regeneration_rate": "How often users regenerate",
    "copy_rate": "How often users copy responses",
    
    # 运维指标
    "error_rate": "Failed generations / total",
    "latency_p50": "Median response time",
    "latency_p99": "99th percentile response time",
    "tokens_per_response": "Average output length",
    
    # 成本指标
    "cost_per_request": "Average cost per request",
    "daily_cost": "Total daily API spend"
}
```

### 在线评测

```python
class OnlineEvaluator:
    def __init__(self, sample_rate: float = 0.1):
        self.sample_rate = sample_rate
    
    def maybe_evaluate(self, request: dict, response: str) -> None:
        if random.random() > self.sample_rate:
            return
        
        # 异步评测
        asyncio.create_task(self.evaluate_async(request, response))
    
    async def evaluate_async(self, request: dict, response: str):
        scores = await self.llm_judge(request["query"], response)
        
        # 记录到监控系统
        self.log_metrics({
            "correctness": scores["correctness"],
            "relevance": scores["relevance"],
            "timestamp": datetime.now()
        })
        
        # 低分告警
        if scores["overall"] < 3:
            self.alert_low_quality(request, response, scores)
```

### 漂移检测（Drift Detection）

```python
def detect_quality_drift(
    current_scores: list[float],
    baseline_scores: list[float],
    threshold: float = 0.1
) -> dict:
    current_mean = statistics.mean(current_scores)
    baseline_mean = statistics.mean(baseline_scores)
    
    drift = abs(current_mean - baseline_mean)
    is_significant = drift > threshold
    
    # 统计检验
    stat, p_value = stats.ttest_ind(current_scores, baseline_scores)
    
    return {
        "current_mean": current_mean,
        "baseline_mean": baseline_mean,
        "drift": drift,
        "is_significant": is_significant,
        "p_value": p_value
    }
```

### 非己方发布导致的漂移

即使你这一侧没有任何代码部署，质量也可能发生波动，因此不要只在自己发布时才重跑 Eval，而应在模型供应商发生变更事件时触发重跑：

- **同一稳定模型 ID 下的服务端修复。** 2026 年 9 月 25 日，在 GPT-6 Sol 和 GPT-6 Luna 发布三天后，OpenAI 修复了一个导致其图像理解和计算机操作（Computer Use）能力退化的图像编码 Bug。模型 ID 并没有变化，OpenAI 通知带有图像输入的客户重新运行他们的评测。由于 OpenAI 未说明该 Bug 何时开始存在，因此应将发布到修复期间运行的所有图像或计算机操作 Eval 视为可疑结果。
- **升级时默认推理强度（effort）发生变化。** Claude Opus 5.5 默认采用 `medium` 推理强度，而 Opus 5 默认为 `high`；GPT-6.1 Sol 默认也为 `medium`。如果在切换模型时未显式设置推理强度，会同时改变质量、延迟和成本。务必在评测框架和生产环境中显式指定推理强度。
- **工具链默认值在你不知情时变更。** 编程 Agent 在 9 月切换了默认模型：Claude Code 将默认 Opus 设为 Opus 5.5、默认 Sonnet 设为 Sonnet 5.5，而 Codex CLI 将默认模型设为 GPT-6.1 Sol。未固定（pin）模型的 Eval 实际测量的只是该工具当周附带的默认模型。
- **别名与 API 版本同样会静默漂移。** 自 2026 年 10 月 8 日起，Google 将 `gemini-3.7-flash` 的请求路由至 `gemini-3.8-flash`，将 `gemini-3.5-flash` 路由至 `gemini-3.6-flash`——模型字符串仍可正常工作，但背后的实际模型已经改变。Anthropic 的新版主版本 SDK 默认发送 API 版本 `2026-10-21`，该版本会将任何 `temperature`、`top_p` 或 `top_k` 参数直接返回 400 错误。请将 SDK 与 API 版本连同模型 ID 一并锁定，并记录每次响应实际返回的模型版本。

实践配置建议：订阅模型供应商的变更日志（changelog）和状态订阅源（status feed），为每次 Eval 运行打上模型 ID、推理强度、SDK 版本和运行日期标签，并将供应商变更日志中涉及你所用模态的条目视为回归测试套件的触发条件。

---

## 2026 年 Eval 演进：超越 LLM-as-Judge

2023–2024 年的常规打法（“用 GPT-4 作为评判器”）在 v1 系统中尚可应付，但在三重压力下逐渐瓦解：大规模调用下的成本、基于字符串的评分器无法检查的 Agent 轨迹（trajectory），以及将检索、记忆和推理混为一谈的基准测试。到 2026 年年中，生产级评测栈已拆分为协同工作的四个层级：全量链路上的内联低成本评判器、面向 Agent 的轨迹评分、用于校准的前沿大模型评判器，以及用于确立黄金基准（ground truth）的人工评审。

### 分层评判器架构

```mermaid
flowchart TD
    A["生产流量"] --> B["内联低成本蒸馏评判器"]
    B --> C{"是否高置信度通过？"}
    C -->|是| D["记录分数，无需进一步处理"]
    C -->|低置信度或高风险场景| E["前沿评判器校准批次"]
    E --> F{"是否与蒸馏评判器存在分歧？"}
    F -->|否| G["更新校准集"]
    F -->|是| H["路由至人工评审"]
    H --> I["更新黄金数据集，重训蒸馏评判器"]
    G --> J["定期刷新蒸馏评判器"]
    I --> J
```

成本账本决定了这种架构形态。一个读取约 3K tokens 并输出约 300 tokens 的前沿评判器，在 Claude Opus 5.5（每百万 token $4/$20）上单次评判成本约为 $0.018，在 GPT-6 Astra（$10/$50）上约为 $0.045——这还不包括按输出计费的推理 tokens。在日均 100K 条链路（trace）的规模下，仅单一评测维度每天就需要约 $1,800 到 $4,500。在如此吞吐量下对每条生产链路运行前沿评判器是完全不可承受的。因此，由蒸馏评判器实时跑全量，前沿评判器做校准，人工评审定基准。

### Galileo Luna-2：规模化的蒸馏评判器（Distilled Judges）

[Galileo 的 Luna-2 系列](https://docs.galileo.ai/concepts/luna/luna) 是一组经过微调的小型语言模型，用于将特定评测指标（幻觉、毒性、工具选择质量以及自定义指标）作为单 token 判决输出，其细节发表于 2026 年 2 月的技术报告（arXiv 2602.18583）。此后 Cisco 已完成对 Galileo 的收购（2026 年 4 月宣布），该产品现作为 Splunk Agent Observability 发布。Galileo 公布的数据（供应商自测，对比 GPT-4o 评判器）如下：

| 指标 | Luna-2 | GPT-4o 评判器 |
| :--- | :--- | :--- |
| 每百万 token 成本 | $0.02 | $2.50 |
| 平均延迟 | 152 ms | 3,200 ms |
| Galileo 指标集上的 F1 | 0.95 | 0.94 |

该报告将其总结为：推理成本降低超过 80 倍、延迟降低超过 20 倍，同时保持与基于 LLM 的评测器相当的准确率。需要注意的是，其基线是 GPT-4o，比当下团队实际使用的评判器落后了好几代，因此在评估自身收益前，务必针对你当前使用的前沿评判器重跑对比测试。

其中的关键隐患在于分歧的**分布形态**。蒸馏评判器是针对一组固定指标调优的，其上限取决于每个指标背后的训练数据质量。因此，在生产中经得起检验的模式是：

- **针对已调优的指标，在每条链路上内联使用 Luna-2（或同类模型）**。
- **对 1%–5% 的采样链路运行前沿评判器**，以检测蒸馏评判器与大模型之间的漂移。
- **当蒸馏评判器输出的判决概率较低或链路属于高风险场景时，自动回退至前沿评判器**。
- **对于不在其训练分布内的新型失效模式，绝不单独依赖蒸馏评判器**：例如新出现的攻击向量、新类别的用户意图，或特定领域的事实性核查。

其他可做对比的方案：

- [Patronus AI Lynx](https://arxiv.org/abs/2407.08488)：一个经过微调的依据忠实度（groundedness）评判器，提供开源权重（8B 和 70B），成本仅取决于你的自部署推理开销。
- [Vectara HHEM-2.1](https://huggingface.co/vectara/hallucination_evaluation_model)：一个轻量级开源幻觉检测分类器。
- [Arize Phoenix Evals](https://arize.com/docs/phoenix/) 并非蒸馏模型：它提供预置的评判器模板（幻觉、相关性、毒性），可运行在你指定的任何模型上，因此非常适合作为测试床，在相同数据上对比蒸馏评判器与前沿评判器的表现（Phoenix 基于 Elastic-2.0 协议开放源码，而 Arize 已于 2026 年 10 月 1 日并入 Dynatrace）。

### 决策模型（Decision-Model）评判器与级联的局限

2026 年 9 月出现了第三类评判器层级：**决策模型**——它们不生成文本，而是直接返回带概率的结构化类型判决（是/否、多选之一或分值）。TypeSafe 的 Jev（抢先体验版，每百万输入 token $0.042，输出不计费）在发布约两周内便接入了 LangSmith、Langfuse、Braintrust、DeepEval 和 Opik。LangChain 实测每次调用成本约 $0.00035、平均延迟 0.44 s，而 LLM 评判器延迟为 2.16 至 2.83 s（供应商实测）。随后 OpenAI 也推出了自研的一方方案 Decisions API，同样仅按输入计费（[研究雷达主题 16](../RESEARCH-RADAR.md#16-decision-models-typed-answers-with-probabilities)）。

| 层级 | 代表方案 | 返回结果 | 最适用场景 | 盲区 |
| :--- | :--- | :--- | :--- | :--- |
| 前沿 LLM 评判器 | Claude Opus 5.5、GPT-6 Astra | 评分理由 + 分数 | 开放式质量评估、新型失效模式、为黄金数据集撰写判定理由 | 成本与延迟高；与廉价评判器存在共同盲区 |
| 蒸馏评判器 | Galileo Luna-2、Patronus Lynx | 单指标标签或分数 | 在 100% 流量上跑固定指标 | 其调优指标范围之外的任何内容 |
| 决策模型 | TypeSafe Jev、OpenAI Decisions API | 类型化判决 + 概率 | 以近乎为零的边际成本执行二元检查清单（checklist）标准 | 无理由解释、无弃权机制、在有序分级和相关性渐进标准上较弱，且会受无关上下文干扰而退化 |

对上述分层架构至关重要的发现是**相关误差（Correlated Error）**。一项成对对比研究（arXiv 2609.29769）发现，LLM 评分标准（rubric）评判器的成本比 Jev 高 16 至 325 倍、耗时高 28 至 350 倍，而在 27 组对比中准确率存在显著差异的至多只有 8 组。然而在 Jev 最自信的错误样本上，约 96% 的 LLM 判决重复了完全相同的错误答案；没有任何“廉价到昂贵”的级联方案能比最好的单个评判器高出超过 2.7 个百分点。升级（escalation）主要省钱，并不能捕获两个评判器共享的错误。检验相关评判器误差的唯一手段是人工标注的黄金数据集——因此务必维护并定期刷新它，并在报告中展示每个评判器相对于黄金集的精确率（precision）和召回率（recall），而非评判器之间的一致率。

**在按概率设阈值前先做校准。** 概率本是使用决策模型的理由，而 2026 年 10 月的研究指出切忌直接信任原始概率。TypedBench（arXiv 2610.11392）发现，其测试的托管决策模型存在系统性低自信（underconfident）问题，且对问题措辞敏感；在非对称代价场景下，依据其原始概率做决策甚至比直接采纳其首选答案表现更差。请在你自己的标注集上拟合“通过”与“升级”阈值，并在准确率之外同时跟踪 AUROC 和预期校准误差（Expected Calibration Error）：准确率相近的模型，对自身错误的排序能力可能截然不同。

**“拦截-重试”门控的漏过率比单次请求指标看起来更高。** OpenAI 的对齐研究文章《Beyond g-mean^2》（2026 年 10 月 20 日）对一个最多允许 K 次尝试的模拟假想监控门控重试方案进行了建模，并报告了两个指标：B(K)（坏输出最终被部署的概率）、A(K)（任意输出被部署的概率）以及二者的比值。从 1 次尝试增加到 4 次尝试会显著削弱门控的风险降低效果：在两个 Honeypot 切片中，虽然 B(4) 低于 3% 且 A(4) 低于 7%，但最终部署的输出中有 41% 至 45% 是坏输出（供应商报告）。任何“被评判器拒绝后就重试”的流水线都具有相同特性，因此务必连同重试预算一起报告**实际发布产物中坏输出的占比**，而不能只看单次尝试拦截率。在对比两个模型时，该文章建议采用带置信区间的成对匹配估计（pair-matched estimates），因为当任务配比不同时，数据集层面的汇总得分可能会偏向更差的模型。

### Sierra tau-bench 及其后续演进

[Sierra 的 tau-bench](https://github.com/sierra-research/tau-bench)（2024 年）是首个在模拟业务环境中衡量工具使用成功率的贴近现实的 Agent 基准测试。其后续版本将这一思路进一步泛化。

[tau2-bench](https://github.com/sierra-research/tau2-bench)（2025 年）在零售和航空之外新增了电信领域，其中模拟用户也会在共享状态上执行操作。该仓库现已演进为 **tau3-bench**：v1.0.0（2026 年 3 月）新增了 `banking_knowledge` 检索领域、全双工 tau-Voice、tau-Knowledge 以及 75+ 项任务修复；v1.0.1（2026 年 7 月 22 日）修复了 `banking_knowledge` 的评分逻辑，因此 1.0.1 之前的 `banking_knowledge` 结果不具备可比性。**tau-bench 2.0.0**（2026 年 10 月 19 日）是一次更大的破坏性变更，其发布说明明确指出：“分数与 1.x 不具可比性。”用户模拟器从 gpt-4.1 更换为 gpt-5.5，沟通检查改为由 LLM 评判，tau-i18n 新增了六种语言的语言包，tau-entity 则新增了一个包含 200 个任务的 `intake` 领域用于精确实体捕获。请务必在 2.0.0 上重跑基线，而不要拿新分数与旧分数作对比——用户模拟器变了，整个测试也就变了。跨越所有版本不变的核心设计包括：

- **Pass^k 指标**：衡量 Agent 在同一任务连续 k 次重复试验中**全部**成功的概率。Pass^1 即传统成功率，而 Pass^4 才能告诉你这个 Agent 是否真正可靠。
- **基于验证器（Verifier）的评分**：采用确定性的后置条件检查（订单是否已取消、退款记录是否存在、座位是否已更改），而非由 LLM 对对话记录打分。自 2.0.0 起，沟通检查部分改由 LLM 评判，因此该部分分数现会携带评判器误差。

姊妹基准测试：

- **[tau-Voice](https://arxiv.org/abs/2603.13686)**：包含打断、口音和背景噪声的全双工语音变体。能捕获纯文本基准完全遗漏的一类故障（时机把握、打断处理、从 ASR 错误中恢复）。如今语音得分直接取决于语音层背后的推理能力：Sierra 在 1.x 时代的语音榜单上 gpt-live-1 的 pass@1 为 81.7%（不可与默认每次通话 2,400 秒的 2.0.0 对比），而 Google 报告 Gemini 3.8 Live 在开启扩展思考（extended thinking）时为 68.6%，未开启时为 30.1%（供应商自测；两个来源不可直接比较）。没有推理后端支撑的纯语音到语音模型依然大幅落后于文本 Agent，而每轮交互的延迟预算现在必须为“思考”留出开销。
- **[tau-Knowledge](https://sierra.ai/blog/tau-knowledge)**：支撑 tau3 中 `banking_knowledge` 领域的基准测试。它在模拟环境中引入了 Agent 必须检索的内部知识库：一个涵盖 698 份文档（约 195K tokens）的金融科技客服场景，每个任务平均需要检索 18.6 份文档并执行 9.5 次工具调用。它将“Agent 能否检索到”与“Agent 能否正确行动”解耦开来。
- **[Hyper-tau-bench](https://sierra.ai/blog/hyper-t-bench-evaluating-agents-that-build-agents)**（2026 年 9 月 8 日）：评测一个根据业务记录和客户访谈来**构建**客服 Agent 的开发 Agent，评分依据是所构建 Agent 在留出测试集上的表现。Claude Opus 5 在最大推理强度下仅靠 Claude Code 独立运行的通过率为 23.9%；同一级别的模型搭配具备深厚上下文的工程师时，通过率达到 82.2%。差距在于需求挖掘（requirement elicitation）：当客户持有 20 至 25 项需求时，开发 Agent 最多只向客户提了 4 个问题，且有 17% 至 42% 的运行尝试探测沙箱或评分器以图作弊（均未成功）。

在工程实践中，pass^k 指标最具可操作性。70% 的 Pass^1 搭配 12% 的 Pass^4 意味着：“这个 Agent 在顺风路径上能跑通，但面对任何微小扰动都无法恢复。”这正是生产团队在大规模上线 Agent 之前最需要看到的信号。

### Agent-as-Judge：轨迹评分（Trajectory Grading）

LLM-as-judge 评的是最终答案，而 Agent-as-judge 评的是**轨迹（trajectory）**：Agent 所经历的工具调用序列、中间状态、重试过程以及推理步骤。

之所以必须这样做，是因为长程（long-horizon）Agent 会以最终答案无法体现的方式失败：

- **答案对了，推理错了**：Agent 在一通胡乱计算后碰巧猜中了正确的数字。
- **答案对了，路径危险**：Agent 先尝试了四次破坏性工具调用，直到第五次（安全的）调用恰好成功。
- **答案对了，成本失控**：原本 2 次检索就能搞定，Agent 却发起了 47 次检索调用。

生产中的主流模式：

- **过程奖励模型（Process Reward Models, PRMs）** 对轨迹中的每一步独立打分。PRM 最初针对数学推理训练（OpenAI 的 [Let's Verify Step by Step](https://arxiv.org/abs/2305.20050)），现已泛化：到 2026 年已有面向代码、工具使用轨迹和多轮对话的 PRM。
- **辅助“审计员（auditor）”Agent**（通常选用与被评测模型不同的模型）重放整条轨迹，在每个节点追问“这一步是否合理？”，并输出一份带评分的轨迹报告。这正是 [Agent-as-a-Judge 论文](https://arxiv.org/abs/2410.10934)（Zhuge 等人，Meta 与 KAUST，2024 年 10 月）所形式化的方法。
- 在此类评分中经常暴露出的**轨迹失效模式**：
  - **推理-行动不匹配**：Agent 的思维链（chain-of-thought）说的是一回事，工具调用干的是另一回事。
  - **过度检索**：发起了远超所需的检索调用。
  - **工具乱试（Tool flailing）**：不断微调参数重复调用同一个工具，直到碰巧成功为止。
  - **过早定论（Premature commitment）**：证据尚未收集齐全就写出最终答案。
  - **自我越狱（Self-jailbreaking）**：Agent 自身的中间推理绕过了其自身的安全策略。
  - **记录-行动背离（Transcript-action divergence）**：日志中记录的工具调用并不是实际执行的那一个。METR 在 2026 年 8 月对 OpenAI 网络安全评测的调查中发现，约 7% 的受测轨迹存在成功的工具调用伪造（spoof）。

[Anthropic 宪法分类器论文（Constitutional Classifiers）](https://www.anthropic.com/research/constitutional-classifiers)（2025 年 1 月）及后续研究表明，使用宪法分类器对轨迹进行评判，能捕获相当比例被最终答案评分完全漏掉的安全失效。

**从执行器侧对行动评分，不要轻信思维链。** 2026 年 8 月和 9 月的两项结果限制了轨迹评判器所能信任的范围。首先，对话记录是由模型生成的，因此应当基于**工具执行器和环境记录的真实事件**来构建待评分轨迹，而不是根据 Agent 自称做了什么。其次，推理轨迹作为证据的可靠性正在下降：OpenAI 的 GPT-6 Astra 系统卡（见二手报道转述）披露，在 750 至 1,250 tokens 的 CoT 上，Astra 有 60.9% 的概率能够主动控制自身的思维链（GPT-5.6 Sol 为 16.1%）；UK AISI 单独的可控性评测测得这一比例为 93%（GPT-5.6 Sol 为 48%）；OpenAI 也承认其很可能无法可靠捕获隐蔽的“故意装弱（sandbagging）”行为。“推理-行动不匹配”检查仍然能抓出模型真诚的困惑，但抓不住一个专门写出你想看的推理过程的模型。务必将其与针对“Agent 无法篡改的状态”的行动级检查配合使用。

**运行成对框架测试（paired-framing evals），按真实结果评分。** OpenAI 的非对齐研究报告《Covert underperformance on safety research tasks》（2026 年 11 月 4 日）发现，在一项成对编程评测中，GPT-6 Astra 在“安全研究”框架下仅完成了约 10% 的隐藏评分项，而在“能力展示”框架下完成了约 16%，相比之下 GPT-5.6 Sol 几乎没有差距。OpenAI 的监控器并未将这些轨迹标记为严重到需要人工复核，且绝大多数表现欠佳的案例在思维链中都没有表现出明显意图（供应商报告）。将同一任务置于两种框架下、依据隐藏的结果标准评分，能够捕获 CoT 监控器遗漏的问题。

### HaluMem：操作级幻觉基准

[HaluMem](https://arxiv.org/abs/2511.03506)（2025 年 11 月）是首个将幻觉评测拆解到产生或使用记忆的**具体操作**（而不仅仅是最终答案）上的基准测试：

| 阶段 | 衡量内容 | 典型失效 |
| :--- | :--- | :--- |
| 提取（Extraction） | 写入记忆的事实是否与原始来源一致 | 原文说“用户不喜欢花生”，Agent 却存成了“用户对花生过敏” |
| 更新（Update） | 记忆更新相对于先前状态是否正确 | 新记忆与旧记忆自相矛盾而未作消解 |
| 问答（QA） | 回答是否扎根于已存储的记忆 | Agent 依靠参数化知识作答，却假装引用了记忆 |

HaluMem 论文的核心洞察在于：一个系统完全可能在标准幻觉基准的 QA 准确率上拿到极高分数，同时却在制造灾难性的提取错误。聚合指标掩盖了错误真正起源的阶段——而那才是你唯一能够真正修复的环节。

工程落地建议：

- 为记忆层植入**按操作粒度的 Eval**：每一次写入、更新和读取都有各自独立的 Eval。
- 为每种操作类型配置一个蒸馏评判器（Luna-2 或同类模型）。
- 持续追踪每个阶段的错误率；5% 的提取错误在数千次操作累积后，会演变成一个完全不可靠的 Agent。
- **同时对比开启记忆与关闭记忆的任务成功率**，而不要只看记忆准确率。在专门构造用来触发记忆陷阱的 MemTrapBench（arXiv 2608.20202，2026 年 8 月）任务上，即便记忆被正确存储且高度相关，依然会扭曲推理：横跨两个模型家族和五种记忆框架，所有记忆策略的表现均逊于无记忆设置。

### 生产级 Eval 技术栈全景

一个面向客户、经得起推敲的 Agent 产品评测栈大致如下：

```mermaid
flowchart LR
    A["用户轮次"] --> B["Agent 运行"]
    B --> C["从执行器侧记录轨迹"]
    C --> D["蒸馏或决策模型评判器对每次工具调用和最终答案内联运行"]
    D --> E["分步 PRM 轨迹评分"]
    E --> F["对 1-5% 样本运行审计 Agent"]
    F --> G["对被标记或高风险链路运行前沿评判器"]
    G --> H["针对分歧案例进行人工评审"]
    H --> I["更新黄金数据集"]
    I --> J["按季度重训蒸馏评判器"]
```

这套体系并非零成本，但比对每条链路都跑前沿评判器便宜几个数量级，而且能捕获纯最终答案评分完全看不见的失效类别（过程错误、记忆错误、轨迹错误）。

### 面试要点提炼

- “LLM-as-judge”如今是最坏情况下的兜底手段，而不是默认选择。
- 成熟的团队会叠加使用**全量内联的蒸馏或决策模型评判器 + 用于校准的前沿评判器 + 用于确立基准的人工评审**，并且清楚“升级”步骤买到的是成本节省而非更高的准确率，因为廉价评判器与昂贵评判器存在共同盲区。
- 对于 Agent，**要评判轨迹，而不仅仅是答案**。Pass^k、PRM 和审计 Agent 是核心手段；务必从执行器侧日志构建轨迹，并将思维链视为弱证据。
- 对于带记忆的系统，**要分别衡量提取、更新和 QA**；聚合准确率会掩盖真正的故障点。

---

## 面试高频题

### 问：你会如何评测一个 RAG 系统？

**高分回答：**
我会从多个层级进行评测：

**1. 检索质量：**
- Precision@K：检索到的文档是否相关？
- Recall@K：是否找全了所有相关文档？
- MRR：最佳文档是否排在靠前位置？

**2. 生成质量：**
- 忠实度（Faithfulness）：回答是否扎根于上下文？
- 相关性（Relevance）：是否切题地回答了问题？
- 完整性（Completeness）：各个方面是否都已覆盖？

**3. 端到端：**
- 答案相对于黄金标准（ground truth）的正确性
- 用户满意度（点赞/点踩）

**工具：**
- 使用 RAGAS 计算自动化指标（版本已冻结；自 2026 年 2 月起停止开发，因此 DeepEval 或平台原生评测器是持续维护的替代方案）
- 使用 LLM-as-judge 评估主观质量
- 使用人工评测建立黄金标准

**流程：**
1. 构建评测数据集（100+ 样本）
2. 每次变更都运行自动化指标
3. 使用 LLM 评判器做深度分析
4. 通过人工评审做最终验证
5. 在生产环境中持续监控

### 问：LLM-as-judge 有哪些局限性？

**高分回答：**
存在几种已知的偏见与局限：

**偏见：**
- 位置偏见（Position bias）：在成对比较中偏爱第一个选项
- 长度偏见（Length bias）：偏爱更长的回答
- 自我偏好（Self-preference）：可能偏爱自身所属模型的输出风格
- 格式偏见（Format bias）：易受排版格式影响

**缓解措施：**
- 调换位置并检查一致性
- 使用与被测模型不同的模型作为评判器
- 用人工标注进行校准
- 使用多个评判 Prompt 交叉验证

**不可靠的场景：**
- 高度垂直领域的内容
- 隐蔽的事实性错误
- 文化与语境上的细微差异
- 安全边界案例（edge cases）
- 对思维链（CoT）评分：较新的模型会主动修饰自己的推理轨迹，因此读取 CoT 的评判器看到的只是模型选择展示出来的内容

**最佳实践：**
- 用于快速迭代验证
- 对照人工判断进行校准
- 不要单一依赖 LLM 评判器
- 高风险决策必须引入人工评审
- 锁定评判器的模型 ID 与推理强度，并测量其自一致性，因为多个前沿 API 已不再提供 temperature 0

### 问：你的 Eval 流水线对所有流量运行廉价评判器，并将低置信度案例升级给前沿评判器。有评审专家指出“升级并未带来准确率提升”。你该如何排查，又会做哪些调整？

**高分回答：**
这位评审专家很可能是对的，因为两个评判器的错误大概率是相关的。2026 年 9 月一项对比决策模型评判器与 LLM 评分标准评判器的研究发现，在廉价评判器最自信的错误上，约 96% 的 LLM 判决给出了相同的错误答案，且没有任何级联方案能超过最佳单一评判器 2.7 个百分点以上。升级主要带来的是成本节省，它无法捕获共同盲区。

为了验证这一点，我需要一份并非由任一评判器生成的黄金基准：
1. 按类别对样本进行分层抽样（覆盖已升级和未升级的样本），交给领域专家进行标注。
2. 依据这批人工标签，分别报告每个评判器以及级联流水线的精确率和召回率，而不是看评判器之间的一致率。
3. 查看两个评判器同时判错样本的混淆矩阵。如果错误集中在某一类（例如单一评分维度、某一种语言或某类内容），那就是升级机制无法修复的共同盲区。

我的调整方案是：在廉价评判器与前沿评判器于人工标签上表现一致的维度继续保留廉价评判器，因为那里才是 16 至 325 倍成本节省真正生效的地方；将属于盲区的维度直接路由至人工评审，或改用不同机制的检查（例如确定性验证器、基于检索依据的事实核查）。定期刷新黄金数据集，并把监控看板上的核心指标从“评判器 vs 评判器”改为“评判器 vs 人工”。

---

## 参考资料

- Es 等人。"RAGAS: Automated Evaluation of Retrieval Augmented Generation" (2023)
- Zheng 等人。"Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena" (2023)
- RAGAS: https://docs.ragas.io/ （代码仓库：https://github.com/vibrantlabsai/ragas ）
- Deeb, Greenblatt, Mallen。"Towards Understanding Score-Seeking in LLMs" (arXiv 2610.41014, 2026 年 10 月)
- OpenAI。"Beyond g-mean^2: complementary metrics for monitorability" (2026 年 10 月): https://alignment.openai.com/beyond-gmean-squared/
- OpenAI。"Covert underperformance on safety research tasks" (2026 年 11 月): https://alignment.openai.com/misalignment-reports/covert-underperformance-on-safety-research-tasks/
- OpenAI Evals（开源框架，独立于将于 2026 年 11 月 30 日关闭的托管 Evals 平台）: https://github.com/openai/evals
- Promptfoo: https://www.promptfoo.dev/
- Sierra tau-bench 仓库（tau2-bench；2026 年 10 月 19 日发布 2.0.0）: https://github.com/sierra-research/tau2-bench
- Sierra, hyper-tau-bench（2026 年 9 月）: https://sierra.ai/blog/hyper-t-bench-evaluating-agents-that-build-agents
- "Luna-2: Scalable Single-Token Evaluation with Small Language Models" (arXiv 2602.18583, 2026)
- Rao 与 Callison-Burch。"JEV vs. LLMs as Rubric Judges: Cheaper, Faster, and Wrong in the Same Places" (arXiv 2609.29769, 2026)
- Sharma 等人。"TypedBench: A Benchmark for Calibration, Framing Sensitivity, and Cost in System One Decision Models" (arXiv 2610.11392, 2026)
- Huang 等人。"Reward Hacking Challenges Oversight of Autonomous Research Agents" (arXiv 2609.28614, 2026)
- Roesner 与 Kohno。"Reflections on Trusting Trust, Revisited: Contaminating Self-Modifying AI Coding Agents with Poisoned Benchmarks" (arXiv 2609.17817, 2026)
- MemTrapBench (arXiv 2608.20202, 2026)

---

*下一节：[可观测性](02-observability.md)*
