# 少样本学习与上下文内学习（Few-Shot and In-Context Learning, ICL）

上下文内学习（In-Context Learning, ICL）是指 LLM 仅通过在 Prompt 中查看示例就能学习新任务的能力，无需更新任何模型权重。最大化 ICL 效率是提升 Prompt 稳定性的关键杠杆。

## 目录

- [少样本示例的构成](#the-anatomy-of-a-few-shot-example)
- [需要多少个示例？](#how-many-examples)
- [多样本 ICL 与微调对比](#many-shot-icl-vs-fine-tuning)
- [动态示例选择](#dynamic-example-selection)
- [标签细节的重要性](#the-importance-of-labeling-nuance)
- [进阶 ICL：类比提示与“少样本 CoT”](#advanced-icl-analogy-and-few-shot-cot)
- [面试真题](#interview-questions)
- [参考资料](#references)

---

## 少样本示例的构成 <a id="the-anatomy-of-a-few-shot-example"></a>

一个高质量的示例包含三个部分：
1. **输入（Input）**：具有代表性的真实潜在用户数据样本。
2. **推理过程（Reasoning，可选）**：简要解释*为什么*会得出该输出结果。
3. **输出（Output）**：“黄金标准（Gold Standard）”结果。

```markdown
User: "天气还行，但航班延误了。"
Reasoning: 用户对天气持中性态度，但对服务持负面评价。
Sentiment: Mixed
```

---

## 需要多少个示例？ <a id="how-many-examples"></a>

| 模型规模 | 最佳数量区间 | 扩展表现（Scaling Behavior） |
|------------|------------|------------------|
| **小模型（8B）** | 5 - 10 | 直到约 20 个示例前收益仍会持续提升。 |
| **中等模型（70B 级稠密模型，或约 30B 激活参数的 MoE）** | 3 - 5 | 较早进入平台期；更多示例会增加延迟。 |
| **前沿大模型（闭源模型，或 1T 级 MoE）** | 0 - 2 | 能力极强；“指令遵循（Instruction Following）”通常已足够。示例主要用于锁定输出格式。 |

**经验法则**：如果在短上下文预算下需要超过 20 个示例才能获得稳定输出，那么该任务对当前模型而言可能过于复杂。传统的下一步方案是**微调（Fine-Tuning）**；而随着百万 Token 级上下文窗口（1M-token window）以及低廉的缓存读取（Cache Read）的出现，**多样本 ICL（Many-Shot ICL）** 如今已成为一种切实可行的替代方案。

---

## 多样本 ICL 与微调对比 <a id="many-shot-icl-vs-fine-tuning"></a>

多样本 ICL 会在 Prompt 中放入数百甚至数千个示例。Google DeepMind 的研究（Agarwal 等，2024）发现，在许多任务上，性能收益在远超少样本区间后依然持续增长，并且在某些情况下，多样本 Prompt 能够覆盖少样本 Prompt 无法改变的预训练偏见。

2026 年，这一方案的经济性发生了根本变化，因为示例块是一个**稳定前缀（Stable Prefix）**，且缓存读取价格非常低廉：

| 配置方案（按单次请求、官方目录价计算） | 50K Token 示例块的输入成本 |
|----------------------------------|------------------------------------------|
| Claude Sonnet 5.5，未命中缓存（$2/1M） | $0.10 |
| Claude Opus 5.5，缓存读取（$0.20/1M） | $0.01 |
| Claude Sonnet 5.5 或 GPT-6.1 Sol，缓存读取（$0.10/1M） | $0.005 |

在这一价格水平下，多样本 ICL 在迭代速度（只需修改示例，无需重新发起训练任务）和可移植性（可原封不动迁移到下一代模型）方面均优于微调。微调在以下场景中依然占优：对单次请求延迟要求极高、示例总量超出上下文窗口限制，以及需要模型直接内化行为而无需随请求携带示例的情况。此外，平台风险同样不容忽视：OpenAI 正在逐步关停自助微调服务，自 2027 年 1 月 6 日起，现有客户将无法再创建新的微调任务。详见[微调策略](../03-training-and-adaptation/02-fine-tuning-strategies.md)。

---

## 动态示例选择 <a id="dynamic-example-selection"></a>

在生产环境的 RAG 或分类任务中，不要对所有用户使用相同的静态示例。
**动态模式（The Dynamic Pattern）：**
1. 用户提交查询（Query）。
2. 从“黄金示例向量数据库（Vector DB of Gold Examples）”中检索**语义最相似（Semantically Similar）**的 3 个案例。
3. 将这 3 个特定案例注入 Prompt 中。

**效果**：准确率大幅提升，因为模型看到了与当前用户请求直接相关的“局部”模式。

**权衡（Tradeoff）**：动态示例每次请求都会变化，因此无法放入缓存前缀（Cached Prefix）中。应将它们置于最后一个缓存断点（Cache Breakpoint）之后；或者当缓存节省的成本超过按查询检索带来的准确率增益时，改用静态多样本块。

---

## 标签细节的重要性 <a id="the-importance-of-labeling-nuance"></a>

前沿大模型对示例中的**分布偏差（Distribution Bias）**非常敏感。
- 如果你提供了 5 个“Positive（正面）”示例和 1 个“Negative（负面）”示例，模型输出就会偏向“Positive”。
- **解决方案**：始终使用**标签平衡（Label Balancing）**。确保你的少样本示例大致反映预期的输出分布，或保持完全均衡（1:1）。

---

## 进阶 ICL：类比提示与“少样本 CoT” <a id="advanced-icl-analogy-and-few-shot-cot"></a>

**类比提示（Analogy Prompting）**：不要直接说“做 X”，而是提供一个类比。
“请像译者把法语诗翻译成英语那样翻译这段代码：保留灵魂（逻辑），但改变句法。”

**少样本 CoT（Few-Shot CoT）**：提供 2 个包含显式推理过程的示例。这会“引导”模型的注意力聚焦于推理逻辑，而不仅仅是机械模仿输出字符串。对于推理模型（Reasoning Models），这一点的重要性有所降低，因为它们在回答前本就会先进行推理；在这类模型上，应通过完整推演示例（Worked Examples）来展示你希望模型遵循的*决策标准（Decision Criteria）*，而非提供一份思维脚本。示例中的推理过程应保持为简短的依据说明（Rationale）：在最新的 Claude 模型上，要求在输出中返回完整的模型内部推理过程可能会被拒绝（参见[思维链](03-chain-of-thought.md#zero-shot-vs-programmatic-cot)）。

---

## 面试真题 <a id="interview-questions"></a>

### 问：为什么不直接把现有的全部 50 个示例都放进 Prompt 里？

**高分回答：**
主要基于以下三个原因：
1. **上下文窗口延迟（Context Window Latency）**：每一个示例都会增加 Token 数量，从而拉长“预填充（Prefill）”阶段的耗时并提高单次请求成本。
2. **注意力稀释（Attention Dilution）**：即便拥有 1M Token 窗口，如果特定约束被淹没在过多无关数据中，模型依然可能“丢失”这些约束（即“中间迷失（lost-in-the-middle）”效应与上下文腐化（context rot））。
3. **过拟合（Overfitting）**：提供过多狭隘的示例会导致模型过度严格地模仿示例的*格式*，从而丧失处理该集合之外边缘情况（Edge Cases）的泛化能力。

我会补充一个反方视角：如果这 50 个示例是稳定不变的，它们就可以作为缓存前缀；在每 100 万缓存 Token 仅需 $0.10 到 $0.20 的价格下，成本方面的顾虑基本不复存在。此时问题就转化为一个实证问题：分别用 3 个动态示例、全部 50 个示例以及多样本（Many-Shot）方案跑一遍 Eval，然后保留满足质量门槛的最低成本配置。

### 问：什么是上下文内学习中的“标签偏差（Label Bias）”？

**高分回答：**
标签偏差指的是模型更频繁地预测某一个特定标签，仅仅是因为该标签在少样本示例中出现的次数更多，或者出现在列表的末尾（多数标签偏差与近因偏差，Zhao 等，2021）。标准的缓解手段包括：
1. 针对不同请求随机打乱示例顺序（Shuffling）。需要注意的是，逐请求打乱会破坏前缀缓存（Prefix Caching），因此对于启用了缓存的示例块，应在每个 Prompt 版本确定一次平衡的顺序，并改用置换测试（Permutation Testing）来验证效果。
2. 确保正面/负面/中性样本数量相等。
3. 在 Prompt 开发阶段使用“置换测试（Permutation Testing）”，确保模型响应的是示例内容本身，而非排列顺序。
4. 使用无实质内容的输入（如 "N/A"）进行校准，以测量并减去先验偏差（Prior）。

---

## 参考资料 <a id="references"></a>
- Brown 等，"Language Models are Few-Shot Learners"（2020）
- Zhao 等，"Calibrate Before Use: Improving Few-Shot Performance of Language Models"（2021）
- Min 等，"Rethinking the Role of Demonstrations: What Makes In-Context Learning Work?"（2022）
- Agarwal 等，"Many-Shot In-Context Learning"（NeurIPS 2024）
- [OpenAI 弃用说明（微调服务退场）](https://developers.openai.com/api/docs/deprecations)

---

*下一节：[思维链（Chain-of-Thought）](03-chain-of-thought.md)*
