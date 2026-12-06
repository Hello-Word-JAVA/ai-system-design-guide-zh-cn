# 合成数据生成（Synthetic Data Generation）

行业已经撞上了“数据墙（Data Wall）”，即互联网上高质量人类文本的枯竭。如今，合成数据（Synthetic Data）已成为模型能力提升的主要引擎，位于每一个现代前沿模型配方的核心位置。

## 目录

- [数据墙与合成数据转型](#after-the-data-wall-the-synthetic-shift)
- [Evol-Instruct 模式](#evol-instruct-pattern)
- [宪法 AI 与基于 AI 反馈的强化学习（RLAIF）](#constitutional-ai--ai-feedback-rlaif)
- [可验证的合成数据（数学/代码）](#verifiable-synthetic-data)
- [去偏与多样性](#de-biasing-and-diversity)
- [来源追踪与许可协议](#provenance-and-licensing)
- [面试真题](#interview-questions)
- [参考文献](#references)

---

## “数据墙”之后：合成数据转型 <a id="after-the-data-wall-the-synthetic-shift"></a>

开源模型公开的预训练预算已达到 15T 至 45T tokens（Llama 4 的混合数据超过 30T，Thinking Machines Lab 的 Inkling 于 2026 年 7 月披露了 45T 多模态 tokens），而高质量、法律合规的人类文本供给并未以同等速度增长。闭源实验室则不公布其总量。
**现实情况：** 如今的后训练数据集大多由模型生成（推理轨迹、改写文本、已验证的解答），并且合成数据在预训练中的占比也在上升：Microsoft 的 Phi-4 报告将 **40% 的预训练 tokens** 分配给了合成数据。大多数实验室不会公开其数据配比，因此应将任何单一的全行业百分比数字视为估算。

| 来源 | 人类数据 | 合成数据 |
|--------|------------|----------------|
| **数据量** | 固定（有限） | 无限 |
| **质量** | 不稳定（含噪声） | 可控（经过净化） |
| **成本** | 高（人工标注员） | 低（推理 / GPU） |
| **偏见** | 互联网的镜像映射 | 可手动平衡 |

---

## Evol-Instruct 模式 <a id="evol-instruct-pattern"></a>

Evol-Instruct 是一个递归过程：由 LLM 接收一条简单指令，并将其演化为更复杂的指令。

**演化方向（源自 WizardLM 论文）：**
1. **深度演化（In-depth）**：增加约束条件、深化问题、使其更具体，或要求更多推理步骤。
2. **广度演化（In-breadth）**：将指令变异为同一领域内一条全新的、更罕见的指令，以拓宽主题覆盖面。
3. **淘汰（Elimination）**：在进入训练集之前，丢弃失败的演化结果（没有新信息、无法回答，或仅仅是对演化 Prompt 的照搬）。

```python
# 简单指令："编写一个将两个数相加的函数。"
# 演化指令："编写一个线程安全的 Python 类来执行
# 矩阵加法，包含错误处理和单元测试，并遵循 PEP8 规范。"
```

---

## 宪法 AI 与基于 AI 反馈的强化学习（RLAIF） <a id="constitutional-ai--ai-feedback-rlaif"></a>

由 Anthropic 提出并在全行业广泛采用的 RLAIF（基于 AI 反馈的强化学习，Reinforcement Learning from AI Feedback），使用一份“宪法（Constitution）”（即一组规则）来引导模型评估并改进自身数据。

**循环流程：**
1. **提议（Propose）**：模型 A 生成一条响应。
2. **批评（Critique）**：同一个模型或一个独立的评判模型，对照宪法原则指出其中的缺陷。
3. **修订（Revise）**：模型 A 根据批评意见生成更优版本。
4. **训练（Train）**：将最终的 `(Prompt, Revise)` 数据对加入 SFT 监督微调数据集。

---

## 可验证的合成数据 <a id="verifiable-synthetic-data"></a>

合成数据最大的风险是**模型坍塌（Model Collapse）**（即模型不断学习自身的错误）。
**标准解决方案**：聚焦于无需借助 LLM 即可验证“真值（Truth）”的领域。

- **数学（Math）**：使用形式化验证（Formal Verification，如 Lean/Isabelle）或 Python 执行来校验答案。如今形式化检查已经可以扩展到极长的机器生成输出：据 Anthropic 报告，其内部模型在 11 天内用 Lean 形式化了费马大定理（约 1300 万行代码），并由 Lean 验证通过（厂商自行报告，经 Kevin Buzzard 审阅）。
- **代码（Code）**：针对测试用例运行生成的代码（单元测试，Unit Tests）。
- **RAG**：使用“黄金上下文（Gold Context）”生成答案明确存在于文本中的问题。

---

## 去偏与多样性 <a id="de-biasing-and-diversity"></a>

合成数据还用于“填补人类数据中的空白”。
- **语种（Languages）**：通过翻译概念模板，在低资源语言（例如斯瓦希里语、马拉地语）中生成高质量文本。
- **逻辑（Logic）**：针对某一特定逻辑谬误生成 1,000,000 个变体，以“强化”模型对该谬误的抵抗力。

---

## 来源追踪与许可协议 <a id="provenance-and-licensing"></a>

每一条合成数据都会继承生成它的模型所附带的义务。

- **教师模型条款**：闭源模型的服务条款通常禁止使用其输出训练竞争模型，且厂商如今会检测大批量的 CoT 采集流量（参见[知识蒸馏](05-knowledge-distillation.md#distillation-as-a-threat-extraction-via-api)）。开源教师模型则各不相同：MIT 和 Apache 2.0 较为干净；自定义许可协议（Kimi K3、Qwen Community 1.0）则会对托管产品附加限制条件。
- **数据血缘跨越边界**：NVIDIA 的竞技编程研究模型（在一次非官方运行中超过了 IOI 2026 金牌分数线）使用了从 Z.ai 的 GLM-5.2 蒸馏而来的 477,642 条轨迹进行训练。GLM-5.2 的 MIT 许可允许这种做法，但你的合规团队仍然会追问数据究竟经过了哪些模型。
- **逐行记录元数据**：生成模型及其版本、对应许可协议、Prompt 模板、通过校验的验证器，以及所衍生自的种子语料库。法院正在将合法训练与非法获取原始素材区分开来，因此种子数据的获取记录与生成器的许可协议同等重要。

---

## 面试真题 <a id="interview-questions"></a>

### Q：使用合成数据训练时，“模型坍塌（Model Collapse）”的风险是什么？

**高分回答：**
模型坍塌发生在模型使用自身早期版本生成的数据进行训练时。由于模型的分布比真实世界更窄（它对某些词汇和模式存在偏好/偏见），训练循环会演变为错误与平庸内容的“正反馈循环”。标准缓解措施包括：
1. 混入 5%–20% 经过人工认证的“黄金（Golden）”真实数据。
2. 使用“可验证（Verifiable）”奖励（数学/代码），确保模型永远不会习得错误。
3. 使用更强大的“教师（Teacher）”模型为“学生（Student）”模型生成数据。

### Q：如何确保一个包含 1000 万行数据的合成数据集的*质量*？

**高分回答：**
我们采用**多阶段过滤流水线（Multi-Stage Filtering Pipeline）**：
1. **语义去重（Semantic Deduplication）**：使用 Embedding 移除高度相似的数据簇。
2. **LLM-as-Judge**：抽样 1% 的数据，让更强的模型对其逻辑性与安全性打分，并先使用一小批人工标注数据集对评判模型进行校准。
3. **困惑度过滤（Perplexity Filtering）**：使用一个小模型计算文本的困惑度（Perplexity）。如果过高（胡言乱语）或过低（重复/过于简单），则予以丢弃。
4. **可验证执行（Verifiable Execution）**：如果数据包含代码或数学内容，必须通过本地编译器/解释器的检查。

---

## 参考文献 <a id="references"></a>
- Xu et al. "WizardLM: Empowering Large Language Models to Follow Complex Instructions" (2023)
- Bai et al. "Constitutional AI: Harmlessness from AI Feedback" (2022)
- OpenAI. "Weak-to-Strong Generalization" (2023)
- Abdin et al. "Phi-4 Technical Report" arXiv:2412.08905 (2024)

---

*下一节：[量化深度解析](07-quantization-deep-dive.md)*
