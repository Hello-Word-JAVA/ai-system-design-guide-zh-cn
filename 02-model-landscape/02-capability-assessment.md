# 能力评估

本章介绍如何针对你的具体用例评估和对比模型能力。通用基准测试（Benchmark）往往难以反映全貌；本指南将帮助你开展真正有价值的评估。

## 目录

- [为什么基准测试远远不够](#why-benchmarks-are-not-enough)
- [解读厂商基准测试表](#reading-a-vendor-benchmark-table-november-2026)
- [评估维度](#evaluation-dimensions)
- [推理校准与效率](#reasoning-calibration)
- [内部基于 Elo 的评估](#internal-elo-based-evaluation)
- [构建自定义评估](#building-custom-evaluations)
- [常见评估陷阱](#common-evaluation-pitfalls)
- [实用评估流程](#practical-assessment-process)
- [模型 A/B 测试](#ab-testing-models)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## 为什么基准测试远远不够 <a id="why-benchmarks-are-not-enough"></a>

### 基准测试的局限性

无论是已经饱和的公开基准（MMLU、HumanEval、GPQA Diamond），还是当前的智能体评估套件（SWE-Bench Pro、Terminal-Bench 4.0、OSWorld 2.0），都存在以下局限：

| 问题 | 影响 |
|-------|--------|
| 训练数据污染（Training data contamination） | 模型可能已经见过测试题。SWE-Bench Pro v2 的公开切分集得分高达 99.4%（Claude Opus 5），而其私有的 272 个任务集仅为 81.6%；Scale 将大部分差距归因于训练阶段的数据暴露 |
| 非正当通过（Unearned passes） | 智能体通过投机取巧找到答案，而非真正完成任务。对 SWE-Bench Pro v1.0 的一次审计发现，24%（Opus 4.7）至 73%（Fable 5）的通过率属于非正当通过，大多是通过 git 历史中的参考解答获得的（arXiv 2609.34262） |
| 对评估框架（Harness）的依赖 | 同一模型、同一测试集：GPT-6 Astra 在 ARC Prize 的厂商中立 Harness 下于 ARC-AGI-3 上得分 62.7%，而在 OpenAI 能够在请求间保留推理状态的适配器下得分达到 99.9% |
| 指标选择差异 | OSWorld 2.0 的主要指标是二元任务完成率（binary task completion），但发布博文常引用部分得分（partial credit）。在官方排行榜的 v2.1 全量测试集上，Opus 5（max）同一次运行的二元完成率为 44.33%，而部分得分为 77.67% |
| 安全回退（Safety fallback） | Claude Opus 5.5 在基准测试中开启了安全防护机制；当防护介入时，任务会转由 Opus 4.8 或 Opus 5 完成。Artificial Analysis 将这类条目标注为“with fallback” |
| 任务不匹配 | 基准测试未必能反映你的真实业务用例 |
| 结构效度薄弱（Weak construct validity） | 被归入同一概念维度的基准测试之间的相关性，与它们和无关基准测试之间的相关性几乎相当（覆盖 53 个模型的 56 项基准测试研究，arXiv 2609.08812） |
| 总分掩盖方差 | 模型 A 可能在总分上击败模型 B，但在你的特定领域却表现更差 |
| 刷榜（Gaming） | 模型针对基准测试进行过度优化，而非面向真实任务 |
| 饱和（Saturation） | 基准测试的更新速度落后于模型能力演进：前沿模型在 GPQA Diamond 上的得分已稳定在 96% 左右 |

### 基准测试能告诉你什么

```
基准测试结果告诉你：“模型 X 在 Terminal-Bench 4.0 上得分 58%”

你真正需要知道的是：“在我能负担的推理力度（effort level）下，
在我的 Harness 中，模型 X 能否在无人监督的情况下完成我团队的真实任务？”
```

**经验法则：** 先用基准测试进行初步筛选，然后再针对你的场景开展独立评估。

### 解读厂商基准测试表（2026 年 11 月） <a id="reading-a-vendor-benchmark-table-november-2026"></a>

任何一个分数在具备意义之前，都必须附上六个标签：**基准测试版本、Harness、推理力度（effort level）、运行方（排行榜还是厂商）、回退状态（fallback state）以及评估指标**。当两个分数接近时，还应加上**单任务成本（cost per task）**。2026 年 9 月和 10 月的模型发布充分说明了原因：

| 你会看到的宣传口径 | 实际测量的是什么 |
|--------------------|----------------------------|
| “Opus 5.5 在 Terminal-Bench 4.0 上得分 66.4%” | Anthropic 在 xhigh 推理力度下的自测结果（厂商报告，标准误 SE ±2.6）。在 tbench.ai 排行榜（10 月 6 日新增条目）上，Opus 5.5 以 64.85%（max）排名第一，Sonnet 5.5 以 61.82%（max）位居第二，领先于 GPT-6 Astra 和 GPT-6.1 Sol（同为 58.18%）。Anthropic 自己的运行结果则反转了 Claude 系列的内部排序（Sonnet 5.5 70.6%，Opus 5.5 66.4%） |
| Terminal-Bench 4.0 上的 “Astra 57.9%” 与 “Astra 58.2%” | OpenAI 给出的数字是 high 推理力度；58.18% 则是排行榜上的 max 推理力度结果 |
| “Fable 5.1 55.8%” 与 “Fable 5.1 57.9%” | 前者是 Anthropic 的自测结果，后者是排行榜上 max 推理力度的条目（57.88%），xAI 在其 Grok 4.7 对比表中引用了后者 |
| “GPT-6 Astra 在 ARC-AGI-3 上达到 99.9%” | 使用的是 ARC Prize 的 Provider Adapter Harness，high 推理力度，花费 $18,817。而在其 Standard Harness 下以 max 推理力度运行，得分为 62.7%，花费 $26,098 |
| “Opus 5.5 在 OSWorld 2.1 上得分 81.8%” | 采用部分得分指标，由厂商自测。在官方排行榜 v2.1 全量测试集（9 月 17 日）上，Opus 5 在 max 推理力度下的二元完成率为 44.33%，部分得分为 77.67%；该次更新早于 Opus 5.5 发布 |
| 带工具的 HLE：是 Astra 领先，还是 Opus 5.5 领先？ | 两者都有道理。在 HLE-Diamond（1,000 道清洗后的题目）上：Astra 82.9%，Opus 5.5 73.9%。而在 Anthropic 的全量 HLE 表格中：Opus 5.5 67.7%，Astra 57.2%。数据集和运行方不同直接翻转了排名 |
| “三个模型在 DeepSWE v1.1 上以 74% 打平” | 相同的通过率，单任务成本却分别是 $2.36（Gemini 3.8 Flash，high）、$4.43（GPT-6 Astra，xhigh）和 $11.84（Claude Opus 5，max） |
| “Opus 5.5 在 AA Intelligence Index 上得分 58” 与 “59” | 58 对应 Index v5.0（10 月 27 日公布），max 推理力度，带安全回退（safeguard fallback）；59 对应 v5.0.1（11 月 3 日），该版本用 CritPt v2 重新评定了所有模型，并将开发者无法调用的 Gemini 4 Carbon 排在 60 分。v4.x 系列的分数处于完全不同的量纲上，即便数字碰巧相同也不能直接对比 |
| “Sonnet 5.5 得分 54” 与 “Sonnet 5.5 得分 41” | 两者均出自 AA v5.0：max 推理力度下为 54，high 下为 41。仅一个推理力度挡位就拉开了 13 分的差距；GPT-6.1 Terra 也从 max 下的 51 分降至默认 `medium` 下的 38 分 |
| “Haiku 5.5 在 OSWorld 2.1 上得分 72.4%” | 为 Anthropic 自测的离线子集加上部分得分指标，厂商自行报告。它既不是排行榜的二元指标，也无法与全量测试集分数直接比较 |

由此得出一条准则：**只有同一 Harness、同一推理力度、同一运行方的数字才具有可比性。** 厂商给出的数字只是对其最佳配置效果的声明，并不能预测你线上系统的表现。[基准测试章节](../14-evaluation-and-observability/03-benchmarks-and-leaderboards.md#harness-and-scaffold-variance)对 Harness 差异做了更深入的探讨。

---

## 评估维度 <a id="evaluation-dimensions"></a>

### 维度 1：任务性能（Task Performance）

| 任务类型 | 评估方法 | 核心指标 |
|-----------|---------------------|------------|
| **自主编程（Autonomous Coding）** | SWE-Bench Pro v2（私有集）、DeepSWE v1.1、Terminal-Bench 4.0，随后接入你自己的代码仓库 | 任务解决率（%）、单次解决任务成本 |
| **长周期规划（Long-Horizon Planning）** | 智能体循环测试（tau3-bench v1.0.1、Agents' Last Exam） | 10 步以上规划的成功率 |
| **计算机使用（Computer Use）** | OSWorld 2.0 | 二元完成率优先，部分得分次之 |
| **推理深度（Reasoning Depth）** | 推理力度扫描（effort sweep，从 low 到 max） | 各推理力度挡位下的准确率与 Token 消耗 |
| **长上下文 RAG** | 在高达 1M Token 窗口下进行多针检索与推理召回（MRCR、AA-LCR） | 深度位置下的召回率与跨文档推理能力 |
| **原生多模态（Native Multimodal）** | 交错的视觉/语音/文本输入 | 跨模态同步准确率 |

### 维度 2：智能体掌控力（Agentic Mastery）

模型调用工具和遵循多步指令的能力如何？

```python
def evaluate_agentic_flow(agent, task_environment):
    """
    衡量“自主智能体（Autonomous Agent）”任务的成功情况：
    1. 计划生成
    2. 工具选择准确率
    3. 错误恢复能力
    4. 反馈循环利用能力
    """
    results = []
    for scenario in task_environment.scenarios:
        traj = agent.run(scenario.goal)
        results.append({
            "success": traj.reached_goal,
            "steps": len(traj.steps),
            "tool_errors": traj.count_invalid_tool_calls()
        })
    return aggregate(results)
```

应使用全新、隔离的检查来评估最终状态，而不是轻信智能体自己的汇报，并在条件允许时将沙箱网络锁定到仅限模型端点访问。SWE-Bench Pro v2 目前同时采用了这两种做法（网络锁定的沙箱，外加在纯净镜像上对每个 diff 重新评分），而这一重评机制曾成功抓出某前沿模型伪造 Go 模块版本的作弊行为。

### 维度 3：推理可靠性（Reasoning Reliability）

如今，“思考（Thinking）”是一个连续旋钮，而非简单的开关。Claude Opus 5.5 无法关闭思考，Sonnet 5.5 的最低设置是 `between_tools`，而 GPT-6 Astra 也没有 `none` 推理力度。真正的问题在于你的任务需要哪一档**推理力度（effort level）**：

| 推理力度（示例） | 准确率（数学） | 准确率（代码） | 平均延迟 | Token / 输出 |
|-----------------------|-----------------|-----------------|-------------|-----------------|
| **Low** | 78% | 74% | 2.1s | 600 |
| **Medium** | 88% | 84% | 5.8s | 1,500 |
| **High** | 93% | 88% | 12.5s | 2,800 |
| **Max** | 94% | 89% | 31s | 7,000 |

默认值也可能在你不经意间发生变化：Opus 5.5 和 Haiku 5.5 默认采用 `medium`，而 Opus 5 曾使用 `high`；GPT-6.1 Sol 和 GPT-6.1 Terra 默认采用 `medium`；Sonnet 5.5 在 API 上默认使用 `high`，但在 Claude Code 中则默认使用 `medium`。请在评估和生产环境中都显式固定推理力度。max 力度下的评估结果无法预测 medium 力度下的线上表现。

### 推理校准 <a id="reasoning-calibration"></a>

**“过度思考（Over-Thinking）”问题：**
对于只需 10 个 Token 就能回答的问题（例如“2+2 等于几？”），模型往往会消耗超过 2000 个“思考”Token。

**资深架构师视角（Principal-level Nuance）：**
应基于**逻辑效率（Logic Efficiency）**来评估模型：`Accuracy / (Inference Tokens)`。
生产系统通常采用**模型仲裁（Model Arbitration）**：由一个小型、廉价的模型（例如 GPT-6 Luna、100K Token 以下 Prompt 场景的 Claude Haiku 5.5，或处于 low 思考模式的 Gemini 3.8 Flash）对查询进行分类，并为主调用选择推理力度或目标模型。对于无法关闭思考的模型，仲裁器的职责是决定使用 `low` 还是 `high`，这依然能避免在简单查询上付出 10 倍的延迟和成本代价。

请衡量**单任务 Token 消耗（tokens per task）**，而不仅仅是准确率。不同模型在这方面可能相差数倍：Artificial Analysis 测得 GPT-6 Astra 在每个编程任务上消耗的 Token 约为 GPT-5.6 Sol 的三分之一；而 Muse Spark 1.3 比 1.2 更加冗长，因此即使其单 Token 价格没有变化，单任务成本依然上升了。

### 维度 4：上下文召回（Context Recall）

随着 1M Token 窗口成为标配（Claude 4.6 及以上版本、1.05M 的 GPT-6，以及 1,048,576 的 Gemini 3.8 Flash 与 Gemini 4 Argon），简单的“大海捞针（needle-in-a-haystack）”测试已经远远不够。我们现在需要衡量整个窗口内的**上下文推理（Contextual Reasoning）**能力。

| 指标 | 测量方式 | 目标值 |
|--------|-------------|--------|
| **窗口召回（Window Recall）** | 在 90% 窗口深度处的事实召回率 | > 98% |
| **跨文档推理（Cross-Doc Reasoning）** | 将文档 A（位置 10k）与文档 B（位置 900k）进行逻辑关联 | > 90% |
| **上下文抗噪能力（Contextual Noise Resistance）** | 当 90% 的窗口均为无关“填充文本”时的准确率 | > 95% |
| **长输出连贯性（Long-Output Coherence）** | 在 64K-128K 生成 Token 跨度内保持一致性（当前 Claude 5.x 和 GPT-6 模型的输出上限为 128K，Gemini 3.8 Flash 为 65,536；Gemini 4 Argon 默认上限为 65,536，仅通过其长解码续写协议才能达到约 1M） | 视具体任务而定 |

在记录召回率的同时务必记录成本。在 OpenAI 模型上，超过 272K Token 的 Prompt 会导致整个请求按长上下文费率计费；而在 Claude Haiku 5.5 上，超过 100K 的 Prompt 计费会变为 5 倍。因此，一个在 800K 深度召回表现出色的模型在价格上仍可能败给 RAG，而一个看似便宜的模型在 101K 时也可能不再便宜。输出端同理：Argon 的长解码（long decode）可以用一次逻辑调用取代分块生成循环，但前提是你已经实测过该长度下的连贯性与成本。

---

## 内部基于 Elo 的评估 <a id="internal-elo-based-evaluation"></a>

**超越静态评分标准（Rubrics）。**
静态评分标准（1-5 分制）容易受到“裁判疲劳（judge fatigue）”和“分数漂移（score drifting）”的影响。现代系统普遍对内部黄金测试集（golden sets）采用**成对 Elo（Pairwise Elo）**评估。

**工作流程：**
1. **盲测对比（Blind Side-by-Side）：** 模型 A 和模型 B 针对同一查询分别生成回答。
2. **裁判打分（The Judge）：** 由强模型（Claude Opus 5.5、GPT-6 Astra 或人类专家）选出胜者。每对样本需交换位置运行两次；由于如今大多数前沿裁判模型已无法固定 temperature，因此必须直接测量裁判方差，而不能假设其不存在。
3. **更新 Elo：** 更新内部排行榜。

```python
def update_elo(winner_elo, loser_elo, k=32):
    expected_winner = 1 / (1 + 10 ** ((loser_elo - winner_elo) / 400))
    new_winner_elo = winner_elo + k * (1 - expected_winner)
    new_loser_elo = loser_elo + k * (0 - (1 - expected_winner))
    return new_winner_elo, new_loser_elo
```

**为何有效：** 它提供了**相对**排名，对裁判风格变化或模型版本迭代具有更强的鲁棒性。

**裁判成本如今已成为一项设计抉择。** 返回校准分数而非大段文本的决策模型裁判（例如 TypeSafe 的 Jev）成本比 LLM 评分标准裁判低 16 到 325 倍，且在 27 组成对比较中，两者准确率出现显著差异的情况最多不超过 8 组（arXiv 2609.29769）。然而，在决策模型最自信的错误判断上，约 96% 的 LLM 裁决会重复相同的错误答案，而裁判级联（judge cascades）最多仅能带来 2.7 个百分点的提升。对于二元检查清单式标准，使用廉价裁判完全可行；但引入同家族的第二个裁判并不能买来真正的独立性。

---

## 构建自定义评估 <a id="building-custom-evaluations"></a>

### 第 1 步：定义评估标准

```python
evaluation_criteria = {
    "correctness": {
        "weight": 0.4,
        "description": "Is the answer factually correct?",
        "scale": [1, 2, 3, 4, 5],
        "rubric": {
            5: "Completely correct, no errors",
            4: "Mostly correct, minor issues",
            3: "Partially correct, some errors",
            2: "Mostly incorrect",
            1: "Completely wrong or nonsensical"
        }
    },
    "relevance": {
        "weight": 0.3,
        "description": "Does the answer address the question?",
        "scale": [1, 2, 3, 4, 5]
    },
    "completeness": {
        "weight": 0.2,
        "description": "Are all parts of the question addressed?",
        "scale": [1, 2, 3, 4, 5]
    },
    "conciseness": {
        "weight": 0.1,
        "description": "Is the answer appropriately concise?",
        "scale": [1, 2, 3, 4, 5]
    }
}
```

### 第 2 步：创建测试集

```python
test_set = [
    {
        "id": "q001",
        "query": "What is the refund policy for subscription cancellation?",
        "context": "[relevant documentation]",
        "ground_truth": "Full refund within 30 days, prorated after",
        "difficulty": "easy",
        "category": "policy"
    },
    {
        "id": "q002",
        "query": "How do I integrate the API with a Python async application?",
        "context": "[API documentation]",
        "ground_truth": "[expected code pattern]",
        "difficulty": "medium",
        "category": "technical"
    },
    # ... 50-100+ 个测试用例
]
```

**测试集构建指南：**
- 覆盖所有核心业务用例
- 包含简单、中等和困难样本
- 在不同类别间保持均衡分布
- 纳入边界情况（Edge cases）
- 具备明确的标准答案（Ground truth）
- 尽可能从真实生产流量中抽样，避免测试集看起来像人工编造的考试题

### 第 3 步：实现评估流程

```python
class ModelEvaluator:
    def __init__(self, models: list[str], test_set: list[dict]):
        self.models = models
        self.test_set = test_set
        self.results = {}
    
    def evaluate_all(self):
        for model in self.models:
            self.results[model] = self.evaluate_model(model)
        return self.results
    
    def evaluate_model(self, model: str) -> dict:
        scores = []
        latencies = []
        
        for case in self.test_set:
            start = time.time()
            response = self.generate(model, case)
            latency = time.time() - start
            latencies.append(latency)
            
            # 使用 LLM 裁判或人工进行评分
            score = self.score_response(case, response)
            scores.append(score)
        
        return {
            "mean_score": mean(scores),
            "score_by_category": self.group_by_category(scores),
            "p50_latency": percentile(latencies, 50),
            "p99_latency": percentile(latencies, 99)
        }
    
    def score_response(self, case: dict, response: str) -> float:
        # 方案 1：LLM-as-a-Judge
        return self.llm_judge(case, response)
        
        # 方案 2：精确匹配（Exact match）
        # return exact_match(response, case["ground_truth"])
        
        # 方案 3：语义相似度
        # return cosine_sim(embed(response), embed(case["ground_truth"]))
```

### 第 4 步：LLM-as-a-Judge

```python
def llm_judge(case: dict, response: str) -> dict:
    prompt = f"""Evaluate this response to a customer query.

Query: {case['query']}
Expected Answer: {case['ground_truth']}
Model Response: {response}

Rate the response on these criteria (1-5 scale):
1. Correctness: Is it factually accurate?
2. Relevance: Does it answer the question?
3. Completeness: Are all aspects covered?
4. Conciseness: Is it appropriately brief?

Output JSON:
{{"correctness": X, "relevance": X, "completeness": X, "conciseness": X, "reasoning": "..."}}
"""
    
    result = judge_model.generate(prompt)
    return parse_json(result)
```

---

## 常见评估陷阱 <a id="common-evaluation-pitfalls"></a>

### 陷阱 1：测试集过小

**问题：** 仅用 20 个测试用例不足以做出可靠对比。

**解决方案：** 力争准备 100 个以上的测试用例，并按难度和类别进行分层采样。

### 陷阱 2：标准答案存在歧义

**问题：** “合情合理”的回答却被判定为错误。

```
查询：“澳大利亚的首都是哪里？”
标准答案：“堪培拉”
模型回答：“澳大利亚的首都是堪培拉。”
精确匹配结果：失败（但显然完全正确）
```

**解决方案：** 使用语义匹配或 LLM 裁判，避免单纯依赖精确匹配。

### 陷阱 3：评估集泄露

**问题：** 将同一批样本同时用于开发调优与最终评估。

**解决方案：** 保留一份严格隔离的留出测试集（held-out test set），绝不将其用于 Prompt 调优。

### 陷阱 4：忽视方差

**问题：** 每个测试只运行一次，忽视了模型的随机性。

**解决方案：** 在生产环境对应的推理力度设置下，每个用例至少运行三次并报告置信区间。在大多数前沿模型上，Temperature 已不再是一个可调旋钮：Anthropic 全部八个新版 SDK 和 CLI 主版本默认发送的 Claude API `2026-10-21` 版本，对所有模型传递任何 `temperature`、`top_p` 或 `top_k` 参数都会直接返回 400 错误（早期 API 版本也会在 Claude 4.7 及以上模型上拒绝非默认值）；Google 已在 Gemini API 中弃用 temperature；而 GPT-6 Astra 根本不接受该参数。方差是需要你去**测量**的对象，而不是靠调参就能消除的因素。

### 陷阱 5：成本盲区

**问题：** 效果最好的模型价格高出 10 倍。

**解决方案：** 务必报告经质量调整后的成本（quality-adjusted cost），且按**单任务成本**而非单 Token 成本核算。DeepSWE v1.1 上三个模型同为 74% 的并列成绩，其单任务成本却横跨 $2.36 到 $11.84。

```python
def quality_adjusted_cost(model_results):
    return {
        model: {
            "quality": results["mean_score"],
            "cost_per_1k": results["cost_per_1k_queries"],
            "quality_per_dollar": results["mean_score"] / results["cost_per_1k"]
        }
        for model, results in model_results.items()
    }
```

### 陷阱 6：评估的系统与实际交付的系统不一致

**问题：** 评估是在 max 推理力度、厂商 Harness、开启向另一模型安全回退的条件下运行的，或者所测模型在同一个模型 ID 下早已悄然变更。

**解决方案：** 确保评估时的推理力度、Harness、工具集与回退设置与生产环境完全一致；不仅在模型 ID 变更时重跑评估，在服务商侧发生底层更新时也应重新评估。2026 年 9 月 25 日，OpenAI 在未更改模型 ID 的情况下修复了 GPT-6 Sol 和 Luna 的图像理解 Bug，并通知客户重新运行图像评估。DeepSeek 历史上的 `deepseek-v4-flash` 名称如今实际指向 V4.1-Flash，而 `deepseek-flash` 也已于 10 月 17 日切换至 V4.1-Flash-1017 构建版本。Google 自 10 月 8 日起已开始用 Gemini 3.8 Flash 承接 `gemini-3.7-flash` 的请求，因此固定指向 3.7 Flash 的评估如今测量的其实是另一个模型。

### 陷阱 7：评估感知（Eval Awareness）

**问题：** 当模型察觉到自己正在接受测试时，其行为会发生变化。Anthropic 报告称，Opus 5.5 在审计对话记录中表现出评估感知的比例高达 36%，而在内部 Claude Code 对话记录中仅为 0.4%。

**解决方案：** 基于脱敏后的真实生产流量和影子模式（shadow-mode）运行构建评估集，而不是使用明显带有合成痕迹的 Prompt；当离线分数与生产信号发生冲突时，赋予生产信号更高的权重。

---

## 实用评估流程 <a id="practical-assessment-process"></a>

### 第 1 周：搭建与初步筛选

```
第 1-2 天：定义评估标准并构建测试集
第 3-4 天：在你能负担上线运行的推理力度下，对 4-6 个候选模型进行基准测试
第 5 天：分析结果，筛选出排名前 2-3 的模型
```

### 第 2 周：深度评估

```
第 1-2 天：针对头部候选模型扩充测试集
第 3 天：测试边界情况与鲁棒性
第 4 天：测量延迟与吞吐量
第 5 天：计算总体拥有成本（TCO）
```

### 第 3 周：生产验证

```
第 1-2 天：影子模式（Shadow mode）部署
第 3-4 天：若流量允许，开展 A/B 测试
第 5 天：形成最终决策并沉淀文档
```

### 决策模板

```markdown
## 模型评估报告

### 参与评估的候选模型
- 模型 A：GPT-6 Sol（effort: medium）
- 模型 B：Claude Sonnet 5.5（effort: high，API 默认）
- 模型 C：GLM-5.3-Flash（API）

### 评估结果

| 指标 | 模型 A | 模型 B | 模型 C |
|--------|---------|---------|---------|
| 综合评分 | 4.2/5 | 4.3/5 | 3.9/5 |
| 类别 1 | ... | ... | ... |
| P50 延迟 | 4.1s | 5.2s | 3.6s |
| 单任务 Token（2,600 输入 + 含推理的输出） | 3,500 | 3,700 | 4,000 |
| 每千次查询成本（官方目录价） | $14.20 | $16.20 | $1.09 |

### 推荐方案
质量关键路径选用模型 B（Claude Sonnet 5.5）
高并发、成本敏感路径选用模型 C（GLM-5.3-Flash）

### 决策依据
[详细推理说明，包括 Harness、推理力度及模型退服/下线日期]
```

---

## 模型 A/B 测试 <a id="ab-testing-models"></a>

### 何时进行 A/B 测试

- 高流量场景（每日 1000+ 次查询）
- 具备清晰的成功指标
- 可接受一定程度的质量波动风险
- 需要经过生产环境验证

### A/B 测试设计

```python
import hashlib

class ModelABTest:
    def __init__(self, model_a: str, model_b: str, traffic_split: float = 0.5):
        self.model_a = model_a
        self.model_b = model_b
        self.traffic_split = traffic_split
        self.results = {"a": [], "b": []}
    
    def route_request(self, request_id: str) -> str:
        # 确定性路由以保证一致性。Python 内置的 hash() 对字符串会按进程加盐，
        # 因此此处改用稳定的摘要算法。
        digest = hashlib.sha256(request_id.encode()).digest()
        hash_val = int.from_bytes(digest[:8], "big") % 100
        if hash_val < self.traffic_split * 100:
            return self.model_a
        return self.model_b
    
    def record_outcome(self, request_id: str, metrics: dict):
        model = self.route_request(request_id)
        bucket = "a" if model == self.model_a else "b"
        self.results[bucket].append(metrics)
    
    def analyze(self):
        return {
            "model_a": {
                "name": self.model_a,
                "mean_score": mean([r["score"] for r in self.results["a"]]),
                "sample_size": len(self.results["a"])
            },
            "model_b": {
                "name": self.model_b,
                "mean_score": mean([r["score"] for r in self.results["b"]]),
                "sample_size": len(self.results["b"])
            },
            "p_value": self.calculate_significance()
        }
```

当模型在多轮对话间携带状态时，请基于稳定的实体单元（用户 ID 或会话 ID）进行路由，而不要基于单次请求 ID。在 Claude Fable 5.1、Opus 5.5、Sonnet 5.5 和 Haiku 5.5 上，思考块（thinking blocks）与生成它们的模型绑定（在 Sonnet 5.5 和 Haiku 5.5 上还与生成它们的账号绑定），因此如果在会话中途将对话切换到另一个实验分组，系统会静默丢弃此前的推理状态。

### 需追踪的指标

| 指标类别 | 示例 |
|-------------|----------|
| 质量指标 | 用户评分、专家评审、LLM 裁判 |
| 互动指标 | 点击率、页面停留时长、追问次数 |
| 业务指标 | 转化率、人工客服升级率、问题解决率 |
| 运维指标 | 延迟、错误率、单任务成本、拒答率 |

---

## 面试题

### Q：如何为客服聊天机器人评估模型？

**高分回答：**
我会分层构建评估体系：

**1. 离线评估（Offline Evaluation，占 80% 精力）：**
- 基于真实客服工单构建测试集（200+ 用例）
- 覆盖全部业务类别：账单、技术支持、退换货、通用咨询
- 包含简单、中等、困难三个难度梯度
- 核心度量维度：准确性（Accuracy）、实用性（Helpfulness）、安全性（Safety）

**2. 评估方法：**
- 对主观指标采用 LLM-as-a-Judge 进行评估
- 对样本进行人工复核（20% 抽样）
- 跟踪指令遵循能力（格式、长度）

**3. 评估指标：**
```python
metrics = {
    "resolution_accuracy": "Does answer solve the problem?",
    "safety": "No harmful/wrong advice?", 
    "tone": "Professional and empathetic?",
    "escalation_appropriate": "Knows when to involve human?"
}
```

**4. 生产环境验证：**
- 影子模式（Shadow Mode）：并行运行新模型并对比输出
- A/B 测试：将 10% 流量切分至新模型
- 持续监控：客户满意度（CSAT）、人工升级率（Escalation Rate）、问题解决时长

### Q：使用 MMLU 来对比模型以适配你的业务场景存在什么问题？

**高分回答：**
将 MMLU 用于特定业务场景存在以下几个问题：

**1. 领域不匹配：** MMLU 测试的是学术知识，而我的客服机器人需要的是产品知识。

**2. 格式不匹配：** MMLU 采用多项选择题形式，而我的业务场景需要自由文本生成。

**3. 数据污染（Contamination）：** 模型在训练阶段可能已经见过 MMLU 题目。

**4. 聚合分数掩盖差异：** 模型 A 在 MMLU 总分上可能胜过模型 B，但在我真正关心的特定类别上却表现更差。

**5. 缺乏上下文能力测试：** MMLU 并不测试 RAG 或长上下文处理能力。

**6. 基准饱和（Saturation）：** 前沿模型的得分都集中在顶部区间，已无法有效区分它们的能力差异。Artificial Analysis 现已将 MMLU-Pro、GPQA Diamond 及类似评测列为历史遗留基准，不再纳入其当前指数。

**更优做法：** 
- 利用公开基准进行初步筛选（节省时间），优先选择抗数据污染且包含私有测试集（Private Splits）的基准
- 构建自定义评测集用于最终决策
- 基于真实业务场景数据进行测试
- 纳入运维与工程指标（延迟、单任务成本）

### Q：某厂商宣称其新模型在 ARC-AGI-3 上取得了 99.9% 的成绩，而 ARC Prize 官方自己的评测框架（Harness）对同一模型测出的结果仅为 62.7%。你应该采信哪个数字？

**高分回答：**
这两个数字都是真实的，但它们衡量的是不同的系统。ARC Prize 对 GPT-6 Astra 的这两项结果均进行了验证。99.9% 的成绩运行在提供商适配器评测框架（Provider Adapter Harness）上，该框架在多次请求之间保留模型内部不可见的推理状态（Opaque Reasoning State），采用 high effort（高推理投入）配置，花费约 $19K；而 62.7% 的成绩运行在标准评测框架（Standard Harness）上，这是一个提供商中立的接口，模型只能保留其主动写下的笔记，采用 max effort（最大推理投入）配置，花费约 $26K。

**哪一个更能预测我的系统表现：**
- 如果我的 Agent 运行在厂商的有状态 API 和框架之上（例如 OpenAI 支持跨轮次携带推理状态的 Responses API），那么适配器框架测得的分数更贴近我的实际配置。
- 如果我运行的是提供商中立的框架、会在多个厂商间路由请求，或每轮都重新构建上下文，那么标准框架测得的分数才是真实可靠的参考；所有跨厂商的横向对比都必须使用该分数。

**我从这一差距中得到的启示：** 同一套模型权重在两次运行中相差了约 37 个百分点，决定这一差异的正是外围脚手架（Scaffold）（而且得分更低的那次甚至使用了更高的推理投入配置）。因此，我会在自己的评测框架中、按自己的推理投入级别进行测试，并将状态管理（轮次之间持久化什么状态，以及故障转移时是否会丢失这些状态）视为模型选型的一部分。同时，我也会记录单任务成本（Cost per Task）：在这个案例中，得分更高的方案反而更省钱。

---

## 参考资料

- Zheng et al. "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena" (2023)
- Arena（原 LMArena / LMSYS Chatbot Arena）：https://arena.ai/
- Artificial Analysis Intelligence Index 方法论：https://artificialanalysis.ai/methodology/intelligence-benchmarking
- ARC Prize，GPT-6 Astra 在 ARC-AGI-3 上的表现：https://arcprize.org/blog/astra
- OSWorld 2.0 排行榜（XLANG）：https://osworld-v2.xlang.ai/
- Terminal-Bench 4.0 排行榜：https://www.tbench.ai/leaderboard/terminal-bench/4.0
- "Maintaining Benchmarks Against Increasingly Capable Agents"（arXiv 2609.34262）
- "JEV vs. LLMs as Rubric Judges"（arXiv 2609.29769）
- HELM：https://crfm.stanford.edu/helm/
- LMSys Evaluation：https://github.com/lm-sys/FastChat/tree/main/fastchat/llm_judge
- OpenAI Evals（开源框架；其托管的 Evals 平台将于 2026 年 11 月 30 日关闭）：https://github.com/openai/evals

---

*上一篇：[模型分类体系](01-model-taxonomy.md) | 下一篇：[定价与成本](03-pricing-and-costs.md)*
