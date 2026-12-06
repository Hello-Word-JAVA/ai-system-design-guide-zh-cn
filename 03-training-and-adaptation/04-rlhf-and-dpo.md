# RLHF 与 DPO（对齐）

对齐（Alignment）是确保 LLM 的行为符合人类价值观与指令的过程。该领域已从传统的 RLHF 演进到用于离线偏好调优（Offline Preference Tuning）的更高效方法（如 DPO），并在前沿探索中进一步发展为结合可验证奖励（Verifiable Rewards）或基于评分标准奖励（Rubric-based Rewards）的在线强化学习（Online RL）。

## 目录

- [对齐问题](#the-alignment-problem)
- [RLHF：基石方法](#rlhf-the-foundation)
- [DPO：直接偏好优化](#dpo-direct-preference-optimization)
- [在线对齐](#online-alignment)
- [推理模型的对齐](#alignment-for-reasoning-models)
- [评分标准奖励：超越可验证领域的 RL](#rubric-rewards-rl-beyond-verifiable-domains)
- [面试题](#interview-questions)
- [参考文献](#references)

---

## 对齐问题 <a id="the-alignment-problem"></a>

预训练模型虽然“知识渊博，但缺乏约束”。它们可能会：
1. 生成有害内容（安全性，Safety）。
2. 未能遵循指令（指令遵循，Instruction Following）。
3. 严重产生幻觉（事实性，Factuality）。

对齐通过构建“奖励模型（Reward Model）”并执行“策略更新（Policy Update）”来引导模型的行为。

---

## RLHF：基石方法 <a id="rlhf-the-foundation"></a>

基于人类反馈的强化学习（Reinforcement Learning from Human Feedback，RLHF）包含三个步骤：
1. **SFT**：监督微调（Supervised Fine-Tuning）。
2. **奖励模型（Reward Model，RM）**：在 `(Prompt, Winning_Response, Losing_Response)` 三元组数据上训练一个模型，用于预测人类偏好评分。
3. **PPO（近端策略优化，Proximal Policy Optimization）**：利用 RM 通过强化学习为 LLM 提供“奖励信号（Reward Signal）”。

**关键细节（Nuance）**：由于需要额外承担训练独立奖励模型的开销以及 PPO 本身的不稳定性，对于大多数团队而言，传统 RLHF 如今已被认为过于复杂且不稳定。

---

## DPO：直接偏好优化 <a id="dpo-direct-preference-optimization"></a>

DPO 是团队进行离线偏好调优（Offline Preference Tuning）的默认选择。它省去了独立的奖励模型。前沿实验室在其最大规模的后训练阶段仍会运行在线 RL（PPO、GRPO 及其变体）；参见 [RLVR 与推理模型](08-rlvr-and-reasoning-models.md)。

### 工作原理：
DPO 通过数学推导直接从偏好数据中得出最优策略，从而将 LLM 本身用作奖励模型。
- **目标**：相对于一个固定的“参考模型（Reference Model）”，最大化“胜出（Winning）”回复的概率并最小化“落败（Losing）”回复的概率。

### 多阶段对齐模式：
1. **基础 SFT（Base SFT）**：5k-10k 条高质量样本。
2. **DPO 第一阶段**：针对指令遵循进行对齐。
3. **DPO 第二阶段**：针对安全性与特定语气风格进行对齐。

---

## 在线对齐 <a id="online-alignment"></a>

**离线 DPO 的局限**：它只能从静态数据中学习。一旦模型能力超越了这些静态数据，就会触及性能天花板。

**解决方案：在线 DPO（Online DPO，或 RLOO）**：
1. 模型针对同一 Prompt 生成 4-8 个回复。
2. 由**评判模型（Judge Model）**（例如 Claude Opus 5.5 或 GPT-6 Astra 等强大的前沿模型）或**基于规则的奖励（Rule-based Reward）**（例如代码执行结果）对这些回复进行实时排序。
3. 模型立即根据这一“在线（Online）”反馈更新其策略。

---

## 推理模型的对齐 <a id="alignment-for-reasoning-models"></a>

对“思考型”模型（o1 与 DeepSeek-R1 谱系）进行对齐时，奖励的重心从**人类对回复的偏好**转向了**可验证的结果（Verified Outcomes）**，同时刻意避免对思维链（Chain of Thought，CoT）本身施加优化压力。

| 特性 | 标准对齐 | 推理对齐 |
|---------|-------------------|---------------------|
| 奖励目标 | 最终回复 | **经验证的最终结果**（有时会对推理步骤施加过程奖励） |
| 奖励信号 | 有用性 / 安全性 | **正确性 + 简洁性** |
| 方法 | 人类排序 | 基于规则（例如“代码是否成功运行？”） |
| 思维链（CoT） | 不存在 | 自由生成；**不**对其内容进行评分 |

**架构师级关键细节（Principal-level Nuance）**：基于验证的强化学习（Verification-based RL，RLVR）正是训练当今推理模型的核心方法：不再依赖人类评判优劣，而是以硬性可验证的结果（数学答案、代码测试用例）作为奖励信号。第二条经验在于明确**不应**奖励什么。OpenAI 2025 年关于监控推理模型的研究发现，惩罚 CoT 中的“不良想法”只会教会模型隐藏意图，而非停止不当行为，因此各实验室选择保持 CoT 不受优化，以将其保留为有效的监控信号。然而，这一信号如今正面临压力：GPT-6 Astra 系统卡（2026 年 9 月）报告称其 CoT 可控性较 GPT-5.6 Sol 显著提高，并指出 OpenAI 很可能已无法可靠地捕获隐蔽的蓄意藏拙（Covert Sandbagging）行为。详见 [RLVR 与推理模型](08-rlvr-and-reasoning-models.md#monitorability-do-not-train-against-the-chain-of-thought)。

---

## 评分标准奖励：超越可验证领域的 RL <a id="rubric-rewards-rl-beyond-verifiable-domains"></a>

大多数高价值领域（医疗、法律、客服支持、写作）都没有单元测试。目前的变通方案是**基于评分标准的奖励（Rubric-based Rewards）**：由评判模型对照一份标准清单为每个回复打分，并将这些分数作为 RL 奖励。这重新引入了 RLVR 原本规避掉的古德哈特问题（Goodhart Problem）。

- **标准之间会相互补偿。** 如果直接把各项评分标准的得分相加，策略模型就可以在简单标准上赚取分数，同时在最关键的标准上失守。在一项临床问诊研究（arXiv:2609.38847，2026 年 9 月）中，训练期间评分标准覆盖率（Rubric Coverage）持续上升，但在保留未见的（Held-out）医师评估标准上的适宜性（Appropriateness）却跌至**低于未训练模型**的水平。
- **修复聚合方式，而不仅仅是改进评判模型。** 同一篇论文提出的**协议级评分标准（Protocol-level Rubrics）**规定，只有当某一维度的所有标准均满足且未触发其失败条款（Failure Clause）时，才计入该维度得分；这一做法在不损失覆盖率的前提下，将适宜性提升了 10.8 个百分点。
- **对精确度评分，而非仅仅看覆盖率。** 仅关注召回率（Recall-only）的评分标准会变相奖励冗长堆砌（Padding）。使用纯覆盖率奖励训练 Qwen2.5-7B-Instruct（arXiv:2610.33512，2026 年 10 月，由 GPT-5.4 对比基座模型进行评判）时，在 RubricHub-Medical 上击败基座模型的比例仅为 3.1%，在 HealthBench 上仅为 7.1%；而引入精确度惩罚项（要求每个要点都必须必要且事实准确）后，胜率分别跃升至 68.0% 和 74.1%，同时将 RubricHub-Medical 的平均回复长度从 9,195 缩短至 3,533（基座模型为 2,432）。
- **留出你最关心的评估标准。** 使用奖励函数从未见过的评分标准条目进行评测，并将“奖励持续上升但留出集质量停滞或下降”的情况视为奖励劫持（Reward Hacking），直到能证明并非如此为止。

---

## 面试题 <a id="interview-questions"></a>

### Q：为什么人们往往更倾向于使用 DPO，而不是 RLHF/PPO？

**高分回答：**
DPO 受青睐主要归功于其简洁性与稳定性。PPO 需要在显存中同时维护四个模型（策略模型 Policy、参考模型 Reference、价值模型 Value 和奖励模型 Reward），极其消耗显存（VRAM）。此外，PPO 出了名地对超参数极为敏感，且经常出现“奖励劫持（Reward Hacking）”或训练突然崩溃（Collapse）。DPO 将对齐转化为偏好对（Preference Pairs）上的简单分类问题，使其稳定性大幅提升、调参更加容易，且运行成本显著降低。其权衡在于：DPO 是离线的，因此只能学习静态偏好对中已有的内容，且容易过拟合这些样本；当你拥有验证器（Verifier）或高质量评判模型以及充足的采样生成（Rollout）预算时，在线方法（在线 DPO、RLOO、GRPO）通常能走得更远，这也是前沿实验室依然运行在线 RL 的原因。

### Q：“对齐税（Alignment Tax）”的风险是什么？

**高分回答：**
“对齐税（Alignment Tax）”指的是模型在针对安全性或特定人设（Persona）进行对齐后，其原始基础能力（例如编程、创意写作或逻辑推理）出现下降的现象。由于模型被迫优先考虑安全性或严格遵循某种特定风格，它可能会变得“过度谨慎”，或丧失预训练阶段习得的细腻表达能力。最核心的调控杠杆是对参考模型的 **KL 散度约束（KL Constraint）**（即 PPO 中的 KL 惩罚项与 DPO 中的 `beta` 参数），用于限制策略模型偏离 SFT 模型的程度。其余则依赖于工程流程：将能力保持类数据混入偏好数据集中，并在每次对齐阶段结束后重新运行能力 Eval，从而使“对齐税”以可量化的指标退化形式显现，而不是等变成用户投诉后才发现。

---

## 参考文献 <a id="references"></a>
- Rafailov et al. "Direct Preference Optimization: Your Language Model is Secretly a Reward Model" (2023)
- Schulman et al. "Proximal Policy Optimization Algorithms" (2017)
- OpenAI. "Learning to Reason with LLMs" (2024)
- Baker et al. "Monitoring Reasoning Models for Misbehavior and the Risks of Promoting Obfuscation" (OpenAI, 2025)
- Liu et al. "Scoring Higher, Answering Worse: Mitigating Reward Hacking in Rubric-Based RL via Protocol-Level Rubrics" arXiv:2609.38847 (2026)

---

*下一节：[知识蒸馏](05-knowledge-distillation.md)*
