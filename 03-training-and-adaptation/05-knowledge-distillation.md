# 知识蒸馏

知识蒸馏（Knowledge Distillation）是将大型复杂模型（“教师模型 / Teacher”）中的智能迁移到更小、更高效模型（“学生模型 / Student”）中的过程。这也是如今许多小规模开放权重（Open-Weight）模型能够发挥出远超其参数规模表现的重要原因。

## 目录

- [师生范式](#the-teacher-student-paradigm)
- [蒸馏的工作原理](#how-distillation-works)
- [特征蒸馏与输出蒸馏](#feature-vs-output-distillation)
- [基于拒绝采样的自蒸馏](#self-distillation-via-rejection-sampling)
- [量化感知蒸馏](#quantization-aware-distillation)
- [作为威胁的蒸馏：通过 API 提取模型](#distillation-as-a-threat-extraction-via-api)
- [面试问题](#interview-questions)
- [参考资料](#references)

---

## 师生范式 <a id="the-teacher-student-paradigm"></a>

许多小模型并非仅在原始网页数据上训练而成，而是基于规模大得多的模型的输出、Logits（对数几率）或推理轨迹（Reasoning Traces）进行训练。目前已公开记录的案例均为开放权重模型：

- **Gemma 2**（2B 和 9B）以及 **Gemma 3 的全部尺寸版本**在预训练阶段均采用了来自更大教师模型的蒸馏技术。
- **Llama 3.2 1B/3B** 在预训练期间融入了来自 Llama 3.1 8B 和 70B 的 Logits；**Llama 4 Maverick** 则是由尚未发布的 Llama 4 Behemoth 协同蒸馏（Codistilled）而来的。
- **DeepSeek-R1 的蒸馏权重版本**是基于 R1 生成的约 80 万（800K）条样本微调得到的 Qwen 和 Llama 模型。
- **NVIDIA 的 Nemotron-Labs 竞赛编程模型**（2026 年 9 月发布，在一次非官方测试中得分超过了 IOI 2026 金牌分数线），使用了从 Z.ai 采用 MIT 许可证开源的 GLM-5.2 中蒸馏出的 477,642 条推理轨迹进行训练。如今教师模型的血缘谱系已经跨越了厂商与国界，因此务必加以记录。

闭源实验室并不会公开其小模型的训练配方。“Claude Haiku 是从 Opus 蒸馏而来”或“Gemini Flash 是从 Pro 蒸馏而来”这类说法在逻辑上合理，但并未获得官方文献证实。

| 模型 | 角色 | 智能来源 |
|------|------|----------|
| **教师模型（Teacher）** | 大型模型（100B+ 参数，通常为 MoE 架构） | 前沿规模预训练（已披露 Token 量达 15T–36T+）及后训练（Post-training） |
| **学生模型（Student）** | 小型模型（1B - 30B 参数） | 教师模型经过筛选的输出、Logits 或推理轨迹 |

---

## 蒸馏的工作原理 <a id="how-distillation-works"></a>

### 1. 硬标签蒸馏（Hard Label Distillation）
学生模型直接从教师模型的最终预测结果（例如某个问题的最终答案）中学习。

### 2. 软标签蒸馏（Soft Label Distillation，温度缩放）
学生模型从教师模型的**概率分布**（Logits）中学习。这种方式包含的信息丰富得多，因为它不仅告诉学生模型哪个是正确答案，还指明了哪些错误答案“几乎”接近正确。

```python
# 蒸馏损失（KL 散度）：
Loss = KL_Div(Teacher_Logits / T, Student_Logits / T)
```
*其中 T 为温度系数（Temperature，通常取 2.0 - 5.0）。*

### 3. 同策略蒸馏（On-Policy Distillation）
学生模型自行采样生成补全结果（Completions），教师模型则对每一个 Token 进行打分，从而将强化学习（RL）的同策略（On-Policy）相关性与监督微调（SFT）的稠密信号结合起来。它在 2025–2026 年成为构建推理模型的一条热门低成本路径，但其作用机制如今存在争议：2026 年 8 月的一篇论文（arXiv:2608.31046，9 月修订，来自单一研究团队）指出，教师信号本身存在噪声，大部分收益其实来源于抑制低概率 Token，而一种无需教师模型（Teacher-Free）的方法就能达到甚至超越这一效果。因此，在为大型教师模型付费之前，请先跑通一个无教师基线（Teacher-Free Baseline）。此外，还需在分布外（OOD）任务上设置准入门槛：2026 年 11 月一项针对强化学习后巩固阶段的同策略蒸馏研究（arXiv:2611.05609，基于 Qwen3 模型）发现，学生模型在分布内（In-Distribution）任务上达到了教师模型 96% 至 103% 的得分，但其 OOD 得分却比初始基础模型低了 2.45% 至 16.25%；而在其实验中，同时覆盖教师能力范围与相应数据即可消除这种遗忘现象。更多细节请参阅[RLVR 与推理模型](08-rlvr-and-reasoning-models.md#distillation-the-cheaper-path)。

---

## 特征蒸馏与输出蒸馏 <a id="feature-vs-output-distillation"></a>

### 输出蒸馏（Output Distillation，标准方式）
学生模型去拟合教师模型的文本回复。
- **优点**：通过 API 即可轻松实现。
- **缺点**：只能学到表层的行为模式。闭源 API 越来越多地返回经过摘要或加密的推理过程，因此通常无法获取原始的思维链（CoT）用于蒸馏。
- **平台风险**：由厂商托管的蒸馏流水线正在缩减。OpenAI 的“存储补全结果转微调（Stored-Completions-to-Fine-Tune）”路径依赖的两款产品均已进入关停流程：Evals 计划于 2026 年 10 月 31 日转为只读状态并于 11 月 30 日正式关闭；自助微调服务将于 2027 年 1 月 6 日停止接收活跃客户的新任务，而 GPT-4o 和 GPT-4.1 的微调模型将于 2027 年 1 月 14 日停止提供服务（参见[微调策略](02-fine-tuning-strategies.md#where-fine-tuning-runs)）。请将数据集、评测套件（Eval Suite）以及学生模型训练部署在你能自主掌控的基础设施上。

### 特征/隐藏状态蒸馏（Feature/Hidden State Distillation）
学生模型去匹配教师模型内部的**隐藏状态（Hidden States）**（即向量表示）。
- **前提条件**：你需要拥有教师模型的权重访问权限（开放权重模型）。
- **优点**：学生模型能够学习教师模型的“内部概念图谱”，从而获得更深层次的推理能力。

---

## 基于拒绝采样的自蒸馏 <a id="self-distillation-via-rejection-sampling"></a>

**一项核心推理训练技术。** 学术文献中也称其为拒绝采样微调（Rejection-Sampling Fine-Tuning）、专家迭代（Expert Iteration）或 STaR。模型无需新增人类标注数据即可实现自我提升：

1. **生成（Generation）**：模型针对一道高难度数学或编程问题生成大量候选解答。
2. **验证（Verification）**：由基于规则的系统（编译器、测试套件、计算器、证明检查器）进行校验，仅保留正确的解答。
3. **蒸馏（Distillation）**：使用通向正确解答的思维链对模型自身进行微调。

**结果**：模型通过仅保留高质量的推理路径完成了“自我蒸馏”。DeepSeek-R1 记录了这一步骤：在其 RL 阶段之后，它通过拒绝采样收集了约 60 万（600K）条经过验证的推理样本（外加约 20 万条非推理样本），用于下一轮 SFT。OpenAI 和 Anthropic 尚未公布其具体训练配方。同一思想的强化学习版本将在[RLVR 与推理模型](08-rlvr-and-reasoning-models.md)中介绍。

---

## 量化感知蒸馏 <a id="quantization-aware-distillation"></a>

标准量化（例如从 16-bit 量化到 4-bit）会导致精度出现一定幅度的下降。
**解决方案**：在量化过程*期间*引入知识蒸馏。由 16-bit 模型充当教师模型，指导 4-bit 模型最小化其误差。结合量化感知训练（QAT），各厂商得以发布质量接近 16-bit 版本的低比特构建产物，例如 Google 的 QAT int4 Gemma 版本。参见[量化深度剖析](07-quantization-deep-dive.md)。

---

## 作为威胁的蒸馏：通过 API 提取模型 <a id="distillation-as-a-threat-extraction-via-api"></a>

只要你通过 API 提供模型服务，就一定会有人试图对其进行蒸馏。这一现象如今已有大规模的公开记录：

- Anthropic 在 2026 年 2 月的披露中指出，约 24,000 个欺诈账号产生了超过 1,600 万（16M）次交互，并将其归因于三家中国实验室发起的蒸馏行动。代理服务运行着“九头蛇集群（Hydra Cluster）”账号网络（其中一个集群同时管理着 20,000+ 个账号），攻击者通过 Prompt 要求 Claude 写出已完成答案背后的推理过程，以此收割思维链训练数据。
- Anthropic 在 2026 年 9 月的威胁报告（9 月 10 日报道）中描述了五起已归因的蒸馏行动，累计涉及近 2 亿（200M）次交互，其中最大的一起在三个月内通过 3,500 多个账号发起了超过 1.51 亿（151M）次交互。
- 8 月，研究人员发现多家厂商的加密推理块（Encrypted Reasoning Blocks）可以在不同模型之间重放，原因是每个模型家族共享了同一个加密密钥；随后各厂商封堵了该漏洞。
- 隐藏推理过程还存在其他泄露途径：2026 年 9 月的一篇论文（arXiv:2609.26637）通过标准 API 功能注册了一个简单的自定义工具，成功从包括 GPT-6 Astra 在内的前沿模型中提取出了隐藏的推理内容。

**对 API 运营方的架构设计启示**：实施速率整形（Rate Shaping）与单账号行为指纹识别（包括 CoT 诱导检测）、加强账号身份核验、开展威胁情报共享，并严格限制对外暴露的推理信息，随后对所有可能透出推理的路径（工具调用、结构化输出、重放块）进行红队测试，而不仅仅检查响应文本本身。这些反制措施也解释了作为 API 调用方你会遇到的几项接口变更：摘要式思考（Summarized Thinking），以及将思考块绑定至生成它的具体模型与会话（如 Claude Fable 5.1、Opus 5.5 与 Sonnet 5.5；其中 Sonnet 5.5 的思考块还会绑定到生成它的账号）。

---

## 面试问题 <a id="interview-questions"></a>

### Q：为什么在相同 Token 数量下，经过蒸馏的 8B 模型优于从头预训练的 8B 模型？

**高分回答：**
在原始网页数据上从头训练（预训练）包含大量噪声，模型会消耗大量容量去学习如何应对这些噪声。而蒸馏模型则是在经过“提纯”的课程数据（Curriculum）上进行训练的。教师模型充当了高质量过滤器，提供了结构化的逻辑、清晰的解释以及更纯净的语言分布。本质上，教师模型通过其 Logit 分布提供“提示（Hints）”，准确地告诉学生模型语言中哪些特征才是最值得学习的。

### Q：将闭源 API 模型蒸馏为开放权重学生模型存在哪些风险？

**高分回答：**
1. **模型坍缩（Model Collapse）**：如果学生模型只能看到教师模型的输出，它可能会丢失具有创造性或多样性的“长尾”知识，从而只学到教师模型狭隘的偏好与偏差。
2. **许可证违规风险**：大多数专有模型（如 OpenAI、Anthropic）的服务条款均明确禁止使用其输出来训练“竞争性”模型。对于希望通过 API 输出蒸馏自有模型的企业而言，这是一项重大的法律风险。
3. **检测与封禁执行**：模型厂商如今会主动检测蒸馏流量。Anthropic 2026 年的报告描述了对 CoT 诱导 Prompt 进行指纹识别并封禁账号网络的做法，因此依赖批量调用教师模型构建的流水线可能会在项目进行到一半时被切断。
4. **实际获得的信号少于预期**：闭源 API 仅暴露经过摘要或加密的推理过程，而非原始思维链或 Logits，因此你实际上只能进行输出蒸馏。
5. **语言拟态（Linguistic Mimicry）**：学生模型可能只是学会了在语气上*听起来*像教师模型那样自信，却并未真正具备同等程度的逻辑深度，从而产生自信满满但实则错误的幻觉。

更稳妥的做法是选用采用宽松开源许可证（MIT 或 Apache 2.0）的开放权重教师模型，并在每条训练数据中记录教师模型的身份标识与许可证信息。

---

## 参考资料 <a id="references"></a>
- Hinton et al. "Distilling the Knowledge in a Neural Network" (2015)
- Gou et al. "Knowledge Distillation: A Survey" (2021)
- DeepSeek. "DeepSeek-R1: Incentivizing Reasoning Capability" (2025)
- Zelikman et al. "STaR: Bootstrapping Reasoning With Reasoning" (2022)
- Ding and Zhang. "Does On-Policy Distillation Really Distill?" arXiv:2608.31046 (2026)
- Anthropic. ["检测与防范蒸馏攻击（Detecting and preventing distillation attacks）"](https://www.anthropic.com/news/detecting-and-preventing-distillation-attacks) (2026)

---

*下一篇：[合成数据生成](06-synthetic-data-generation.md)*
