# Prompt 优化（DSPy）

提示词工程（Prompting）已经从“手工调优”时代迈入了“编程化”时代。**DSPy（声明式自改进语言程序，Declarative Self-improving Language Programs）** 是构建由算法自动优化 Prompt 的 LLM 流水线的事实标准。当前发布版本为 DSPy 3.4.0（2026 年 9 月 25 日），3.x 系列已将重心从单纯优化 Prompt 文本（MIPROv2）转向基于反思与程序结构的优化（GEPA，以及 3.3 中的 Flex）。关于该框架的深度剖析请参阅 [DSPy](../09-frameworks-and-tools/05-dspy.md)；本章主要涵盖提示词优化的核心思想。

## 目录

- [DSPy 理念：编程 vs. 提示词编写](#the-dspy-philosophy-programming-vs-prompting)
- [签名（Signatures）与模块（Modules）](#signatures--modules)
- [Teleprompters（优化器 / Optimizers）](#teleprompters-optimizers)
- [“Prompt 即权重”类比](#the-prompt-as-weight-analogy)
- [指标驱动优化（Metric-Driven Optimization）](#metric-driven-optimization)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## DSPy 理念：编程 vs. 提示词编写 <a id="the-dspy-philosophy-programming-vs-prompting"></a>

在传统提示词编写中，更换模型（例如从 GPT-6.1 Sol 切换到 Claude Sonnet 5.5 或 Qwen3.8-27B 等开源权重模型）需要重写全部 Prompt。
**DSPy 将逻辑（Logic）与格式（Formatting）分离。**

- **逻辑**：由**模块（Modules）**定义（例如 `ChainOfThought`、`ReAct`）。
- **优化**：系统会自动为*特定*模型寻找最佳的 Prompt 与示例，以实现该逻辑。

---

## 签名（Signatures）与模块（Modules） <a id="signatures--modules"></a>

你不再直接编写 Prompt，而是定义一个**签名（Signature）**：说明输入是什么以及输出应该是什么。

```python
# 签名模式
class MultiHopQA(dspy.Signature):
    """Answer questions that require multiple context retrievals."""
    context = dspy.InputField()
    question = dspy.InputField()
    answer = dspy.OutputField(desc="A concise 1-sentence answer")

# 逻辑由 Module 处理
qa_system = dspy.ChainOfThought(MultiHopQA)
```

默认情况下，`ChainOfThought` 会在输出前置一个纯文本的 `reasoning` 输出字段，供模型在给出答案前填写。在推理模型（reasoning models）上这属于重复劳动，而在最新的 Claude 模型（Fable 5.1、Opus 5.5、Sonnet 5.5）中，输出里包含 `reasoning` 字段已被列为触发 `reasoning_extraction` 拒答的原因之一。建议将其与固定推理投入等级（effort level）下的原生思考（native thinking）搭配 `dspy.Predict` 进行对比，并交由评测指标（metric）来决定优劣。

---

## Teleprompters（优化器 / Optimizers） <a id="teleprompters-optimizers"></a>

Teleprompters（早期名称；DSPy 文档现已统一称为**优化器（optimizers）**）是能够迭代改进程序以提升准确率的算法。
1. **BootstrapFewShot**：自动为你的 Prompt 寻找高质量的示例。
2. **MIPROv2**：一种贝叶斯优化器（Bayesian optimizer），会尝试不同的指令表述与示例组合，并选出使你的评分最大化的组合。当你拥有几百条标注样本和固定流水线时，它依然是主力选择。
3. **GEPA**（反思式 Prompt 演化，reflective prompt evolution）：由 LLM 读取执行轨迹（execution traces）和指标反馈，提出有针对性的指令修改，并维护一个候选集的帕累托前沿（Pareto frontier）。其论文报告称，它能以少得多的采样推演（rollouts）达到或超越基于 RL 的微调效果，这在每次推演都是长链路 Agent 运行时尤为关键。
4. **Flex**（DSPy 3.3.0，2026 年 8 月 3 日）：利用 GEPA 优化**程序结构**（即存在哪些模块以及它们如何连接），而不仅仅是每条 Prompt 的文本。
5. **ReAnchor**（DSPy 3.4.0）：针对输出为类型化决策（是/否、选项、评分）而非自由文本的程序，依据程序指标校准决策阈值、分数截断线与选项权重。

**为什么这很重要**：你不再需要猜测“Be helpful”还是“Think carefully”哪个更好。优化器会用数据证明答案。

---

## “Prompt 即权重”类比 <a id="the-prompt-as-weight-analogy"></a>

在 DSPy 中，你的 Prompt 就像神经网络中的权重。你不会去“硬编码”权重，而是去训练它们。
- 如果更换了模型，你只需**重新编译（Re-compile）**（即重新训练）你的程序。优化器会找出新模型更容易理解的新 few-shot 示例。
- 将**推理投入等级（effort level）视为模型的一部分**。不同模型的默认值不同（Claude Opus 5.5 默认为 `medium`，Opus 5 默认为 `high`），并且采样参数正在从最新 API 中逐步移除，因此在某一 effort level 下编译的程序在另一 effort level 下并未经过验证。
- 同时锁定 DSPy 版本。3.4.0 移除了 3.3 中实验性的类型化 LM API（typed LM API），而 OpenAI 风格的 `messages=` 调用如今也会触发弃用警告，并将在 3.5 中移除。

---

## 指标驱动优化（Metric-Driven Optimization） <a id="metric-driven-optimization"></a>

优化需要一个**指标（Metric）**（即返回分数的函数）。
- **精确匹配（Exact Match）**：`prediction.answer == target.answer`
- **LLM-as-Judge**：使用更强的模型（Claude Opus 5.5、GPT-6.1 Sol）来为较小的模型（Claude Haiku 5.5、GPT-6 Luna、Gemini 3.8 Flash）的输出打分。务必先用人工标注校准裁判模型（judge）：优化器会利用指标中的任何盲区。
- **裁判成本（Judge cost）**：单次优化运行会对数百到数千个候选输出评分，因此裁判开销往往占总账单的大头。对于二元核对清单（binary checklist）类标准，类型化决策模型（typed-decision models）是更低成本的选择：一项对比研究（arXiv 2609.29769）发现，LLM 评分标准裁判（rubric judges）的成本是 TypeSafe 的 Jev（抢先体验版）的 16 到 325 倍，而在 27 组配对比较中，两者准确率存在显著差异的至多只有 8 组。并且它们往往在相同的地方出错：在 Jev 最自信的错误案例上，约 96% 的 LLM 判定也给出了相同的错误答案，因此单纯替换裁判模型无法替代人工校准集。
- **文本反馈（Textual feedback）**：当指标不仅返回数字，还能返回输出失败的*原因*时，GEPA 的效果最佳。

---

## 面试题 <a id="interview-questions"></a>

### 问：DSPy 如何解决提示词工程的“脆弱性（fragility）”问题？

**参考高分回答：**
DSPy 将“格式编排”和“上下文接地（grounding）”的复杂度从人工手中转移到了编译器里。当我们手写 Prompt 时，实际上是在针对某个特定时间点的某一个特定模型进行“硬编码”（即单点时间调优，point-in-time tuning）。一旦该模型升级或被替换，Prompt 就会失效。DSPy 将 Prompt 视为可学习的参数。通过定义清晰的**签名（Signature）**和**指标（Metric）**，我们让系统在数百至数千次经过评估的推演（rollouts）中自动“搜索”最高效的 Prompt，从而使最终系统在模型变更时具备更强的韧性。当然，脆弱性并没有凭空消失，而是转移到了指标上——因此现在最关键的是把指标设计对。

### 问：在 DSPy 语境下，什么是“Teleprompter”？

**参考高分回答：**
Teleprompter（现称为优化器，optimizer）是一种程序化的优化器。它的职责是接收一个 DSPy 程序（可能是一个复杂的模块链路）和一小批训练样本，然后将其“编译”为一个经过优化的版本。它的工作方式是生成潜在的“思维模式（thinking patterns）”和示例，通过指标进行测试，并选出最有效的结果。简而言之，Teleprompter 就是提示词工程世界里的“梯度下降（Gradient Descent）”。2026 年的进一步演进在于，新一代优化器不仅搜索 Prompt 文本，还会搜索程序结构本身：例如 Flex 可以新增验证步骤或调整模块边界，而不仅仅是改写指令措辞。

---

## 参考资料 <a id="references"></a>
- Khattab et al. "DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines" (2023/2024)
- Agrawal et al. "GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning" (2025)
- [DSPy 版本发布（3.3.0、3.4.0）](https://github.com/stanfordnlp/dspy/releases)
- [Rao and Callison-Burch. "JEV vs. LLMs as Rubric Judges: Cheaper, Faster, and Wrong in the Same Places" (arXiv 2609.29769)](https://arxiv.org/abs/2609.29769)
- Stanford NLP. "DSPy Documentation and Tutorials" (2025)
- [Anthropic. "Refusals and fallback"：将推理保留在思考块（thinking blocks）中](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback#keep-reasoning-in-thinking-blocks)

---

*下一篇：[提示词注入与防御](08-prompt-injection-defense.md)*
