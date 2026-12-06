# 提升 LLM 可靠性的集成方法

集成方法（Ensemble Methods）对于生产环境的可靠性至关重要。本章介绍能够提升准确率并减少幻觉的多模型协同模式。

## 目录

- [为什么集成方法至关重要](#why-ensembles-matter)
- [评测集成](#evaluation-ensembles)
- [生成集成](#generation-ensembles)
- [多智能体模式](#multi-agent-patterns)
- [集成与仲裁对比](#ensemble-vs-arbitration)
- [成本与准确率权衡](#cost-accuracy-tradeoffs)
- [面试问题](#interview-questions)
- [参考资料](#references)

---

## 为什么集成方法至关重要 <a id="why-ensembles-matter"></a>

对于高风险应用，单一模型的输出并不可靠：
- 模型会产生事实性幻觉
- 推理过程可能存在缺陷
- 不同次采样之间的输出存在波动
- 单一裁判（Single-Judge）的评测存在偏见

集成方法通过冗余性（Redundancy）和多样性（Diversity）来提升可靠性。

### 集成方法分类体系

| 类别 | 目的 | 方法 |
|------|------|------|
| 评测（Evaluation） | 减少裁判偏见 | 多模型裁判团（Panel of Judges）、成对比较（Pairwise Comparison） |
| 生成（Generation） | 提升输出质量 | 自一致性（Self-Consistency）、Best-of-N |
| 验证（Verification） | 减少幻觉 | 多智能体辩论（Multi-Agent Debate）、事实验证（Fact Checking） |
| 综合（Synthesis） | 融合多方视角 | 混合智能体（Mixture of Agents） |
| 升级（Escalation） | 仅在必要时消耗强模型算力 | 级联（Cascade）、跨模型家族批判（Cross-Family Critique） |

---

## 评测集成 <a id="evaluation-ensembles"></a>

### 多模型裁判团（Panel of LLM Judges, PoLL）

由多个不同模型对同一输出进行评分：

```python
class PanelOfJudges:
    """
    PoLL 模式的生产级实现。
    核心洞察：裁判的多样性比单个裁判自身的质量更重要。
    """
    def __init__(self, judges: list, aggregation: str = "mean"):
        # 使用不同的模型家族，而不仅仅是不同的模型尺寸
        # 推荐：[Claude Sonnet 5.5, GPT-6.1 Sol, Gemini 3.8 Flash, GLM-5.3]
        # 不推荐：[GPT-6 Astra, GPT-6.1 Sol, GPT-6 Luna] —— 存在同家族偏见
        self.judges = judges
        self.aggregation = aggregation
    
    async def evaluate(self, question: str, answer: str, rubric: str) -> dict:
        # 并行评测以降低延迟
        judgments = await asyncio.gather(*[
            judge.score(question, answer, rubric) 
            for judge in self.judges
        ])
        
        scores = [j["score"] for j in judgments]
        
        # 追踪裁判间一致性作为置信度指标
        agreement = 1 - (np.std(scores) / max(np.mean(scores), 0.01))
        
        if self.aggregation == "mean":
            final_score = np.mean(scores)
        elif self.aggregation == "median":  # 对异常值更稳健
            final_score = np.median(scores)
        elif self.aggregation == "trimmed_mean":  # 去掉最高分和最低分
            final_score = np.mean(sorted(scores)[1:-1])
        
        return {
            "score": final_score,
            "confidence": agreement,
            "individual_scores": scores,
            "needs_review": agreement < 0.7  # 标记需要人工复核
        }
```

**适用场景：** 高风险评测、基准测试集构建，以及无法接受单一裁判偏见的场景。

**一致并不等于准确。** 裁判往往会以相关性错误（Correlated Errors）的方式失效，因此达成一致的裁判团完全可能一起“自信地犯错”。2026 年 9 月的一项研究（arXiv 2609.29769）将 Jev（一种直接返回类型化分数而非文本的决策模型）与基于评分细则（Rubric）的 LLM 裁判进行了对比：LLM 裁判的成本高出 16 至 325 倍，耗时高出 28 至 350 倍，但在 Jev 最自信的错误样本上，约 96% 的 LLM 判决都重复了相同的错误答案，且没有任何级联方案比最佳单一裁判高出超过 2.7 个百分点。裁判团可以降低方差，级联可以削减成本，但两者都无法可靠地捕捉裁判之间共享的盲区。务必保留一份人工标注的黄金数据集（Gold Set），用它来衡量裁判团的表现，而不是用裁判团的内部一致性来自我验证。

### 带位置去偏的成对比较（Pairwise Comparison with Positional Debiasing）

LLM 裁判存在位置偏见（Position Bias），通常会偏爱排在最前面的回答，且偏见幅度因裁判和任务而异（Zheng et al., 2023; Wang et al., 2023）。务必正反两种顺序都运行一次：

```python
async def pairwise_compare_debiased(model, response_a: str, response_b: str, criteria: str) -> dict:
    """
    关键原则：模型存在显著的位置偏见。
    务必运行两种排序并聚合结果。
    """
    # 并行运行两种顺序
    result_ab, result_ba = await asyncio.gather(
        model.compare(first=response_a, second=response_b, criteria=criteria),
        model.compare(first=response_b, second=response_a, criteria=criteria)
    )
    
    # 如果 A 在两个位置上都获胜 -> A 胜出的强信号
    if result_ab["winner"] == "first" and result_ba["winner"] == "second":
        return {"winner": "A", "confidence": "high"}
    
    # 如果 B 在两个位置上都获胜 -> B 胜出的强信号
    elif result_ab["winner"] == "second" and result_ba["winner"] == "first":
        return {"winner": "B", "confidence": "high"}
    
    # 胜者取决于位置 -> 检测到位置偏见
    else:
        return {
            "winner": "tie",
            "confidence": "low",
            "note": "Positional bias detected"
        }
```

---

## 生成集成 <a id="generation-ensembles"></a>

### 自一致性（Self-Consistency / 多数投票 Majority Voting）

生成多条推理路径，然后对最终答案进行投票：

```python
class SelfConsistencyDecoder:
    """
    关键参数：
    - k（采样次数）：大多数任务取 5-10，高难度数学题取 15-20
    - temperature：在 API 仍支持该参数时，推理任务取 0.5-0.8
    
    temperature 过低 = 多样性不足
    temperature 过高 = 噪声过多
    """
    
    def __init__(self, model, k: int = 7, temperature: float | None = 0.7):
        self.model = model
        self.k = k
        self.temperature = temperature  # 对于固定采样的模型设为 None
    
    async def generate_with_consistency(self, prompt: str) -> dict:
        # 仅当目标模型支持时传入 temperature
        sampling = {} if self.temperature is None else {"temperature": self.temperature}
        
        # 并行生成 k 条推理路径
        responses = await asyncio.gather(*[
            self.model.generate(prompt, **sampling)
            for _ in range(self.k)
        ])
        
        # 提取最终答案（与具体任务相关）
        answers = [self.extract_answer(r) for r in responses]
        
        # 多数投票
        answer_counts = Counter(answers)
        majority_answer, majority_count = answer_counts.most_common(1)[0]
        
        # 置信度 = 获胜答案所占的投票比例
        confidence = majority_count / self.k
        
        # 获取得出多数答案的最佳推理路径
        best_reasoning = self.select_best_reasoning(
            responses, answers, majority_answer
        )
        
        return {
            "answer": majority_answer,
            "confidence": confidence,
            "num_paths": self.k,
            "reasoning": best_reasoning,
            "vote_distribution": dict(answer_counts)
        }
    
    def extract_answer(self, response: str) -> str:
        # 与任务相关的答案提取逻辑
        # 数学任务：提取最终数字
        # 代码任务：提取函数
        # 请根据具体任务实现
        pass
```

**最适用于：** 具有可验证答案的数学、逻辑和编程任务。原论文（Wang et al.）报道的相对于贪心思维链（Greedy Chain-of-Thought）的典型增益范围从 +3.9 个百分点（ARC-challenge）到 +17.9 个百分点（GSM8K），但这些数据是在 2022 年时代、不具备内置推理能力的模型上测得的。切勿将这些数字直接套用到当前的推理模型上；在付出 k 倍成本之前，请先在自己的 Eval 数据集上实测增益。

### 采样控制参数正在退出历史舞台

经典做法是通过调节 `temperature` 来获取多样性。但在前沿模型 API 上，这个旋钮正在消失：

| 平台 | 状态（2026 年 11 月） |
|------|-----------------------|
| Claude API | 自 API 版本 `2026-10-21`（2026 年 10 月 21 日）起，`temperature`、`top_p` 和 `top_k` 在所有模型上无论传入何值（包括默认值）都会返回 400 错误；全部八个新版 SDK 和 CLI 主版本（Python、TypeScript、Go、Java、C#、PHP、Ruby 以及 ant CLI；参见[模型分类体系](../02-model-landscape/01-model-taxonomy.md)）均默认发送该版本号。更早的版本已在 Claude 4.7 及后续模型上拒绝非默认值，而 Python SDK 1.0（2026 年 8 月 20 日）已从 Messages 方法中移除了这些参数，传入它们会直接抛出 `TypeError` |
| Gemini API | `temperature`、`top_p` 和 `top_k` 已于 2026 年 7 月 21 日弃用；Gemini 3.8 Flash 改用 `thinking_level` 而非 `thinking_budget` 来控制推理 |
| OpenAI GPT-6 Astra | 不支持自定义 `temperature` 或 `top_p`，也不提供 `logprobs` |

这对集成方法带来了以下变化：

- **多样性需要从其他途径获取。** 这些模型的默认采样本身就是随机的，因此 k 次采样仍然会产生分歧。如果分歧不够大，应通过变换 Prompt、调整推理力度（Reasoning Effort）或切换模型家族来制造多样性，而不是调节 temperature。
- **置信度来自投票，而非 logprobs。** 由于 Astra 不提供 logprobs，多次采样的得票比例（或裁判评分）成为新的置信度信号。
- **不要要求最新的 Claude 模型写出其内部推理过程。** 在 Prompt 中要求输出 `<thinking>` 段落或 JSON 中的 `reasoning` 字段，可能会触发 `reasoning_extraction` 类别的拒答，且自 2026 年 9 月 24 日起此类拒答同样计费。直接对最终答案投票；如果确实需要推理路径，可以要求模型提供简短解释，或者设置 `thinking: {type: "adaptive", display: "summarized"}` 并读取摘要后的思考内容（在默认的 `display: "omitted"` 下，这些模型会返回空的思考块）。

### 基于奖励模型的 Best-of-N 采样（Best-of-N with Reward Model）

生成 N 个候选输出，使用奖励模型（Reward Model, RM）打分并返回最优结果：

```python
class BestOfNSampler:
    """
    核心考量：
    1. N 的选择：交互式场景 N=4-8，批处理场景 N=16-64
    2. 奖励模型集成可以减轻（但无法完全杜绝）奖励劫持（Reward Hacking）
    3. 监控样本多样性 —— 如果样本过于相似，Best-of-N 就是在浪费算力
    """
    
    def __init__(self, generator, reward_models: list, n: int = 8):
        self.generator = generator
        self.reward_models = reward_models  # 使用集成提升鲁棒性
        self.n = n
    
    async def generate_best(self, prompt: str) -> dict:
        # 并行生成 N 个候选输出
        candidates = await asyncio.gather(*[
            self.generator.generate(prompt, temperature=0.8)  # 固定采样模型需去掉此参数
            for _ in range(self.n)
        ])
        
        # 使用奖励模型集成打分
        scored_candidates = []
        for candidate in candidates:
            rm_scores = await asyncio.gather(*[
                rm.score(prompt, candidate) for rm in self.reward_models
            ])
            
            # 保守聚合方式使奖励劫持更难发生
            # 使用第 25 百分位数替代均值
            conservative_score = np.percentile(rm_scores, 25)
            
            scored_candidates.append({
                "response": candidate,
                "score": conservative_score,
                "rm_agreement": 1 - np.std(rm_scores) / np.mean(rm_scores)
            })
        
        # 按保守分数选出最佳候选
        best = max(scored_candidates, key=lambda x: x["score"])
        
        # 计算多样性指标
        diversity = self.compute_diversity(candidates)
        
        return {
            "response": best["response"],
            "score": best["score"],
            "n_sampled": self.n,
            "diversity_score": diversity,
            "low_diversity_warning": diversity < 0.3
        }
    
    def compute_diversity(self, candidates: list) -> float:
        # 对候选输出做 Embedding 并计算平均成对距离
        embeddings = [embed(c) for c in candidates]
        similarities = []
        for i in range(len(embeddings)):
            for j in range(i + 1, len(embeddings)):
                similarities.append(cosine_similarity(embeddings[i], embeddings[j]))
        return 1 - np.mean(similarities)  # 越高表示越多样
```

**最适用于：** 开放式生成、创意任务。收益上限受评分器限制：在代理奖励模型（Proxy Reward Model）上，随着 N 增大，Best-of-N 起初会提升真实质量，但随后可能会使真实质量退化（Gao et al., 2022），因此务必对照人类评分校验筛选结果，并将 N 控制在适度范围内。

---

## 多智能体模式 <a id="multi-agent-patterns"></a>

### 多智能体辩论（Multi-Agent Debate）

多个模型通过多轮迭代相互批判：

```python
class MultiAgentDebate:
    """
    模式：多个模型展开辩论以减少幻觉。
    
    最有效的条件：
    1. 模型具有不同偏见（来自不同模型家族）
    2. 2-3 轮为最佳（轮数过多会出现边际收益递减）
    3. 显式使用“魔鬼代言人（Devil's Advocate）”提示词可提升效果
    """
    
    def __init__(self, debaters: list, rounds: int = 2):
        self.debaters = debaters
        self.rounds = rounds
    
    async def debate(self, question: str) -> dict:
        # 第 0 轮：给出初始立场
        positions = await asyncio.gather(*[
            debater.generate(f"Answer this question with reasoning: {question}")
            for debater in self.debaters
        ])
        
        debate_history = [{"round": 0, "positions": positions}]
        
        # 辩论轮次
        for round_num in range(1, self.rounds + 1):
            new_positions = []
            
            for i, debater in enumerate(self.debaters):
                other_positions = [p for j, p in enumerate(positions) if j != i]
                
                critique_prompt = f"""
Question: {question}

Your previous answer: {positions[i]}

Other perspectives:
{self.format_positions(other_positions)}

Consider the other perspectives. If they raise valid points, update your answer.
If you still disagree, explain why with specific reasoning.
Provide your final answer.
"""
                new_position = await debater.generate(critique_prompt)
                new_positions.append(new_position)
            
            positions = new_positions
            debate_history.append({"round": round_num, "positions": positions})
        
        # 最终综合
        final_answer = await self.synthesize(question, debate_history)
        
        return {
            "answer": final_answer,
            "rounds": self.rounds,
            "consensus_reached": self.check_consensus(positions),
            "debate_history": debate_history
        }
```

**最适用于：** 事实验证、减少复杂回答中的幻觉。

### 混合智能体（Mixture of Agents, MoA）

由多个前置模型汇总输入给聚合器（Aggregator）的分层架构：

```
┌─────────────────────────────────────────────────────────────────┐
│                   混合智能体架构 (MoA)                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  第 1 层（提议者 Proposers）：                                  │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐             │
│  │ Claude  │  │  GPT-6  │  │ Gemini  │  │  Llama  │             │
│  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘             │
│       │            │            │            │                  │
│       └────────────┴─────┬──────┴────────────┘                  │
│                          │                                      │
│  第 2 层（聚合器）：     ▼                                      │
│  ┌──────────────────────────────────────────────────┐           │
│  │  “参考以下各方观点：[R1, R2, R3, R4]             │           │
│  │   综合出最佳答案……”                              │           │
│  └────────────────────────┬─────────────────────────┘           │
│                           │                                     │
│                           ▼                                     │
│                      [最终输出]                                 │
└─────────────────────────────────────────────────────────────────┘
```

```python
class MixtureOfAgents:
    def __init__(self, proposers: list, aggregator):
        self.proposers = proposers
        self.aggregator = aggregator
    
    async def generate(self, prompt: str) -> str:
        # 第 1 层：获取多样化的提议
        proposals = await asyncio.gather(*[
            proposer.generate(prompt) for proposer in self.proposers
        ])
        
        # 第 2 层：聚合
        aggregation_prompt = f"""
Given the following question and multiple expert responses, 
synthesize the best possible answer.

Question: {prompt}

Expert responses:
{self.format_proposals(proposals)}

Synthesize the best answer, combining the strongest elements from each response.
"""
        
        final_answer = await self.aggregator.generate(aggregation_prompt)
        return final_answer
```

**最适用于：** 复杂综合任务、报告生成、跨领域问题。

### 级联与跨模型家族批判（Cascades and Cross-Family Critique）

目前开发者工具中已经落地了两种成本更低的模式。GitHub Copilot Fusion（2026 年 10 月 28 日正式全面可用，此前于 9 月以 HydraFusion 的名义进行研究预览）可在 Standard、High 或 Max 三档推理力度下进行跨模型路由，并运行以下三种工作流之一：

- **Single（单模型）：** 仅使用一个模型，作为基线。
- **Cascade（级联）：** 由高效模型先起草，经质量门控（Quality Gate）判定，仅当未通过门控时才升级（Escalate）给更强的模型。总体成本取决于升级率，而非强模型的单价。
- **Critique（批判）：** 由来自不同模型家族的批判者（Critic）审查初稿，随后起草者进行一次修订。单轮修订使成本可控，且来自另一家族的批判者更不容易与起草者共享相同的盲区。

```mermaid
flowchart LR
    Q["任务"] --> D["高效模型生成初稿"]
    D --> G{"质量门控"}
    G -->|通过| O["输出"]
    G -->|未通过| S["更强模型"]
    S --> O
```

级联系统的效果完全取决于门控的质量。如果门控本身是与起草者同家族的裁判模型，它很可能会放过起草者的典型错误（正如前文提到的相关性错误结论），因此应优先选择能验证客观结果的门控：例如测试通过、Schema 校验通过、引用链接可解析。

---

## 集成与仲裁对比 <a id="ensemble-vs-arbitration"></a>

### 概念区分

| 维度 | 集成学习（Ensemble Learning） | 模型仲裁（Model Arbitration） |
|------|-------------------------------|-------------------------------|
| **目标** | 融合**所有**输出 | **挑选**单个最佳输出 |
| **机制** | 聚合（投票、求平均） | 选择（打分、排序） |
| **关系** | 协作式 | 竞争式 |
| **最终输出** | 来自所有模型的复合结果 | 单个胜出模型的输出 |
| **适用场景** | 追求鲁棒性、降低方差 | 追求最高单次输出质量 |

### 决策框架

```
是否存在单一“正确”的答案格式？
├── 是（分类、数学）
│   └── 使用集成（投票 / 求平均）
│
└── 否（创意写作、开放式问答）
    └── 使用仲裁（Best-of-N）
        └── 是否拥有可靠的评分器？
            ├── 是 → 奖励模型筛选
            └── 否 → LLM-as-a-Judge 或人工筛选
```

---

## 成本与准确率权衡 <a id="cost-accuracy-tradeoffs"></a>

### 集成成本矩阵

| 方法 | 成本倍数 | 延迟 | 预期效果 | 适用场景 |
|------|----------|------|----------|----------|
| 单模型（Single Model） | 1x | 1x | 基线水平 | 低风险、高并发吞吐 |
| 自一致性 k=3 | 3x | 1x（并行） | 有限；三方各执一词时无法形成多数 | 推理任务、对延迟敏感 |
| 自一致性 k=10 | 10x | 1x（并行） | 在可验证答案上提升更显著，随 k 增大收益递减 | 数学、准确率至上 |
| Best-of-N（N=8） | 8x + 评分开销 | 1x（并行） | 上限受评分器制约；面对易被劫持的奖励模型时可能退化 | 创意生成 |
| 多模型裁判团（3 个） | 3x 评测成本 | 1x（并行） | 降低偏见 | 评测任务 |
| 多智能体辩论 | 6x | 3x | 幻觉率下降 | 对事实准确性要求极高 |
| 混合智能体（MoA） | 5-8x | 2x | 更优的综合能力 | 复杂报告 |
| 带质量门控的级联 | 1x + 门控 + (升级率 × 强模型) | 1x，升级时 2x | 若门控可靠，可接近强模型质量 | 拥有可验证门控的高吞吐场景 |
| 跨家族批判（单轮） | ~3x | ~3x（串行） | 捕捉特定模型家族的固有错误 | 代码审查、事实敏感初稿 |

表中的“预期效果”列刻意保持方向性描述。实际增益幅度取决于具体模型与任务，因此在支付多倍成本之前，请务必在自己的 Eval 数据集上对比单模型基线进行实测。

### 何时不应使用集成方法

| 情况 | 原因 | 替代方案 |
|------|------|----------|
| 简单事实查询 | 无法从多样性中获益 | 单次 RAG 调用 |
| 要求延迟 < 500ms | 集成会增加额外延迟 | 单模型 + 缓存 |
| 成本为首要约束 | 集成会使成本成倍上升 | 模型蒸馏（Model Distillation） |
| 各模型高度相关 | 没有多样性就没有收益 | 先引入真正多样化的模型 |

---

## 面试问题 <a id="interview-questions"></a>

### 问：什么时候使用 Self-Consistency，什么时候使用 Best-of-N？

**高分回答：**

“两者服务于不同的目标：

**Self-Consistency** 适用于答案可提取、可验证的任务：
- 数学题：提取最终数字，进行多数投票
- 分类任务：对标签进行投票
- 简答式 QA：对答案进行投票

核心前提是能够对答案进行等价性比较。在 API 开放 `temperature` 时，0.5-0.8 可以在保持连贯性的同时提供多样性；而在固定采样的模型（如 `2026-10-21` API 版本下的所有 Claude 模型、GPT-6 Astra）或已弃用采样参数的模型（如自 2026 年 7 月起的 Gemini）上，我会依赖默认采样，若样本过于容易达成一致，则增加 Prompt 或模型层面的变化。大多数任务中我会取 k=5-10。

**Best-of-N** 适用于没有唯一正确答案的开放式生成任务：
- 创意写作
- 概念解释
- 有多种写法的编程任务

这类场景无法直接做等价比较，因此我需要奖励模型或裁判来为候选结果打分。通常取 N=8-16。难点在于避免奖励劫持，因此我会使用奖励模型集成并搭配保守聚合。

我不会在创意写作中使用 Self-Consistency（没有可提取的标准答案），也不会在数学题中使用 Best-of-N（直接投票更简单）。”

### 问：如何在 Best-of-N 中防止奖励劫持（Reward Hacking）？

**高分回答：**

“奖励劫持指的是模型去钻奖励模型的漏洞，而不是真正提升输出质量。

**我的缓解措施：**

1. **奖励模型集成**：使用 3 个以上多样化的奖励模型。能够钻过某一个 RM 漏洞的样本，不太可能同时骗过所有 RM。

2. **保守聚合**：不使用平均分，而改用第 25 百分位数或最小值。这样选出的是在所有 RM 上都表现良好的样本，而不仅仅是在某一个 RM 上刷高分的样本。

3. **多样性监控**：追踪采样多样性。如果多样性降得过低，说明模型可能正在利用某个狭窄的漏洞进行奖励劫持。我会变换 Prompt 或推理力度，或在 API 仍允许时调整 temperature。

4. **人工校准**：定期抽检，验证 RM 选出的样本是否真正符合人类偏好。

5. **多维度约束**：从多个维度（质量、安全性、相关性）分别打分，并要求所有维度都达标，而非只看总分。简单求和的评分细则会让高分项掩盖某个彻底失败的维度：2026 年 9 月一项关于基于评分细则的强化学习（Rubric-RL）的研究（arXiv 2609.38847）发现，在细则覆盖率上升的同时，样本在留出医生标准上的妥当性（Appropriateness）反而跌破了未训练模型；而只有当某一维度的所有细则全部通过时才计入该维度得分后，妥当性提升了 10.8 个百分点且未损失覆盖率。同样的门控机制也适用于从 N 个样本中做筛选。

核心认知是：任何单一的奖励信号都可能被博弈（Game），而集成机制会让博弈难度大幅增加。”

### 问：你的三个 LLM 裁判组成的裁判团在 95% 的判决上达成了一致，这是好消息吗？

**高分回答：**

“单看这个数字并不能说明是好消息。高一致性只说明裁判团是自洽的，不代表它是正确的。裁判模型往往共享相似的训练数据和盲区，因此它们的错误具有相关性。2026 年 9 月一项将低成本决策模型裁判与 LLM 评分细则裁判对比的研究（arXiv 2609.29769）发现，在低成本裁判最自信的错误样本上，约 96% 的 LLM 判决重复了相同的错误答案，而且级联方案相比最佳单一裁判最多只提升了 2.7 个百分点。

**我会核查以下几点：**
1. **对照人工标注黄金数据集的准确率**，并按关键评判维度分层统计。裁判之间的一致性不能替代准确率。
2. **裁判团集体与人类判断相左的样本**。这些案例暴露了共享的盲区，应当把它们补充进黄金数据集中。
3. **真正的多样性**。选用不同的模型家族；对于二元检查清单（Checklist）类的标准，引入不同类型的裁判（例如类型化决策模型，而不是再加一个 LLM）。来自同一家族的三个裁判，本质上只是以三倍成本运行一个裁判。
4. **位置偏见与长度偏见**，通过交换呈现顺序以及控制文本长度来进行检验。

如果裁判团在黄金数据集上准确率很高，95% 的一致性意味着我可以缩减到一两个裁判来节省成本；如果准确率不高，那么高一致性反而掩盖了真正的问题。”

---

## 参考资料 <a id="references"></a>

- Verga et al. "Replacing Judges with Juries: Evaluating LLM Generations with a Panel of Diverse Models" (2024)
- Wang et al. "Self-Consistency Improves Chain of Thought Reasoning in Language Models" (ICLR 2023): https://arxiv.org/abs/2203.11171
- Gao, Schulman, and Hilton. "Scaling Laws for Reward Model Overoptimization" (2022): https://arxiv.org/abs/2210.10760
- Du et al. "Improving Factuality and Reasoning in Language Models through Multiagent Debate" (2023)
- Wang et al. "Mixture-of-Agents Enhances Large Language Model Capabilities" (2024)
- Zheng et al. "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena" (2023)
- Wang et al. "Large Language Models are not Fair Evaluators" (2023)
- Rao and Callison-Burch. "JEV vs. LLMs as Rubric Judges: Cheaper, Faster, and Wrong in the Same Places" (arXiv 2609.29769, 2026): https://arxiv.org/abs/2609.29769
- GitHub changelog, HydraFusion in VS Code and the GitHub Copilot app (September 30, 2026): https://github.blog/changelog/2026-09-30-hydrafusion-in-vs-code-and-the-github-copilot-app
- GitHub changelog, Copilot Fusion generally available (October 28, 2026): https://github.blog/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/
- Liu et al. "Scoring Higher, Answering Worse: Mitigating Reward Hacking in Rubric-Based RL via Protocol-Level Rubrics" (arXiv 2609.38847, 2026): https://arxiv.org/abs/2609.38847

---

*上一章：[护栏与安全](01-guardrails.md) · 下一章：[可靠性模式](03-reliability-patterns.md)*
