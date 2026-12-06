# DSPy：为语言模型编程

**DSPy** 已成为将 Prompt 视为可优化参数的行业标杆。它代表了一种范式转移：从“提示词工程（Prompt Engineering）”（反复试错）转向**提示词编译（Prompt Compilation）**（自动化优化）。已发表的研究结果显示，在某些任务上它相比手工调优的 Prompt 取得了显著提升，但实际增益完全取决于你的评估指标（Metric）与数据集，因此在对外承诺具体提升幅度之前，务必先在自己的 Eval 集上进行实测。

2026 年迎来了第二次范式转移——从优化 **Prompt** 转向优化**程序结构（Program Structure）**：GEPA（反思式提示词演化，DSPy 3.0）让优化过程变为基于执行轨迹（Trace-driven）的驱动模式，而 Flex（DSPy 3.3.0，2026 年 8 月 3 日）则在此基础上进一步搜索模块之间的组合方式，而不再局限于指令文本本身。当前版本：DSPy 3.4.1（2026 年 10 月 12 日）。

## 目录

- [编程范式](#the-programming-paradigm)
- [签名（Signature）：描述任务](#signatures-describing-the-task)
- [优化器（Optimizer）：MIPROv2、GEPA 与 Flex](#optimizers-miprov2-gepa-and-flex)
- [输出约束：Refine 与 BestOfN](#output-constraints-refine-and-bestofn)
- [应对模型漂移](#managing-model-drift)
- [DSPy 3.3 与 3.4 变更](#dspy-33-and-34-changes)
- [面试高频问题](#interview-questions)
- [参考资料](#references)

---

## 编程范式 <a id="the-programming-paradigm"></a>

DSPy 将 LLM 应用视为一个**神经网络（Neural Network）**。
- **模块（Module）**：可复用的逻辑构建块（例如 `ChainOfThought`）。
- **签名（Signature）**：对模块功能的声明式规范（输入 -> 输出）。
- **优化器（Optimizer）**：根据评估指标为模块寻找最佳“权重”（Prompt）的流程。

---

## 签名（Signature）：描述任务 <a id="signatures-describing-the-task"></a>

你无需编写长达 100 行的 Prompt，只需定义一个**签名（Signature）**：
```python
class ResearchAssistant(dspy.Signature):
    """Answer the question by synthesizing the provided web context."""
    context = dspy.InputField(desc="Scraped web content")
    question = dspy.InputField()
    answer = dspy.OutputField(desc="A technical summary with citations")
```
**核心细节（制胜关键）**：签名是**模型无关（Model-Agnostic）**的。你可以将其分别编译适配 Claude Opus 5.5、Claude Sonnet 5.5、GPT-6.1 Sol、Gemini 3.8 Flash 或 Qwen3.8-27B 等开源权重模型，而无需修改哪怕一行程序代码。随模型而变化的只是编译产物（指令与示例 Demo），这也正是每个模型档位都需要独立执行一次编译的原因。

---

## 优化器（Optimizer）：MIPROv2、GEPA 与 Flex <a id="optimizers-miprov2-gepa-and-flex"></a>

**MIPROv2（Multi-stage Instruction PRoposal Optimizer，多阶段指令提议优化器）** 是长期以来的主力优化器。
1. **指令提议（Instruction Proposal）**：由一个“辅助模型（Assistant Model）”针对该任务提出 10–20 种不同的系统 Prompt 写法。
2. **贝叶斯优化（Bayesian Optimization）**：DSPy 在小型训练集上运行这些候选 Prompt，并使用评估指标进行打分。
3. **择优筛选（Selection）**：选择能够最大化你所设定指标（例如事实性得分 Factuality score）的 Prompt。

**GEPA**（反思式提示词演化，`dspy.GEPA`，于 DSPy 3.0 新增）用“反思”取代了纯分数驱动的搜索：由 LLM 读取执行轨迹（Execution Trace）与指标反馈，提出有针对性的指令修改，并维护一个在不同样本上表现最优的候选集帕累托前沿（Pareto Frontier）。它能够利用文本反馈而不仅仅是标量分数；其作者报告称，在他们的测试任务上，GEPA 以远少于强化学习所需的采样推演（Rollout）次数，超越了 RL 微调（GRPO）和 MIPROv2。

**Flex**（DSPy 3.3.0，2026 年 8 月 3 日）利用 GEPA 来优化**程序结构（Program Structure）**：决定存在哪些模块以及它们如何连接，而不仅仅是优化每条 Prompt 的措辞。**ReAnchor**（3.4.0，2026 年 9 月 25 日）则根据程序指标来校准决策阈值、分数截断线以及选择权重。

| 优化器 | 搜索空间 | 适用场景 |
|---|---|---|
| MIPROv2 | 指令与少样本示例（Few-shot Demos） | 流水线结构固定、需要更好的 Prompt，且拥有数百条标注样本 |
| GEPA | 指令（由轨迹反思与文本反馈引导） | 采样推演（Rollout）成本高昂，或评估指标能够解释输出失败原因 |
| Flex | 程序结构（通过 GEPA 搜索） | 你怀疑任务拆解本身存在问题（例如缺少验证步骤、模块边界划分不当） |

---

## 输出约束：Refine 与 BestOfN <a id="output-constraints-refine-and-bestofn"></a>

较早期的教程会教授 `dspy.Assert` 和 `dspy.Suggest`。这两个接口已在 DSPy 2.6 中弃用，并在 3.x 中彻底移除；在当前版本中运行使用它们的代码会直接报错。它们的替代方案不再接收布尔断言，而是接收一个**奖励函数（Reward Function）**：

```python
import dspy

def under_50_words(args, pred) -> float:
    return 1.0 if len(pred.answer.split()) <= 50 else 0.0

qa = dspy.ChainOfThought("question -> answer")

# 携带反馈最多重试 3 次，直到奖励分达到阈值
refined = dspy.Refine(module=qa, N=3, reward_fn=under_50_words, threshold=1.0)

# 或者独立采样 3 次并保留最佳结果
best = dspy.BestOfN(module=qa, N=3, reward_fn=under_50_words, threshold=1.0)
```

- `dspy.Refine` 会将失败的尝试作为提示反馈给下一次执行，适合长度或格式等软约束（Soft Constraints）。
- `dspy.BestOfN` 会进行独立采样并保留奖励分最高的结果，适合输出波动较大的噪声任务。
- **硬约束（Hard Constraints）**（例如“绝对不能包含个人敏感信息 PII”）完全不应依赖重试机制。应在模块之后放置一个确定性校验器，并在校验不通过时采取故障关闭（Fail Closed）策略；奖励函数只能让合规变得“大概率发生”，而无法提供绝对保证。

---

## 应对模型漂移 <a id="managing-model-drift"></a>

每当 OpenAI 或 Anthropic 发布新模型时，手工精心打磨的 Prompt 往往会失效。仅在 2026 年 9 月，Anthropic 就发布了 Fable 5.1、Opus 5.5 和 Sonnet 5.5，而 OpenAI 也发布了 GPT-6 Astra、GPT-6 Sol 与 Luna 以及 GPT-6.1 Sol。
- **DSPy 的解法**：**重新编译（Re-compile）**。优化器会针对同一套评估指标为新模型自动寻找新的指令和示例 Demo，从而把模型迁移变成一项可度量的工程任务，而不是重写 Prompt。
- **需要注意的陷阱**：重新编译的效果完全取决于其背后的 Eval 集和评估指标的质量，而且它会消耗真实的模型调用成本。因此需要在每次切换模型时为此预留预算，并以“编译后的新程序在指标上优于旧版”作为模型上线切换的门禁条件。

---

## DSPy 3.3 与 3.4 变更 <a id="dspy-33-and-34-changes"></a>

DSPy 与其他框架一样迭代变动频繁，因此务必锁定依赖版本：

| 版本 | 发布日期 | 主要变更 |
|---|---|---|
| 3.3.0 | 2026 年 8 月 3 日 | 引入 Flex 结构优化；支持原生工具调用（Native Tool Calling）的 **ReActV2**；启动强类型、供应商中立的 LM 边界设计；NumPy 变为可选依赖 |
| 3.3.1 | 2026 年 8 月 21 日 | 升级 GEPA 0.1.4；加固 `PythonInterpreter`；兼容 MCP Python SDK v2 |
| 3.4.0 | 2026 年 9 月 25 日 | 引入支持自定义 HTTP 提供商的原生 LM 引擎。**破坏性变更**：移除了 3.3 中引入的实验性强类型 LM API。同时新增异步 ReActV2、`LocalInterpreter`（面向受信任代码的持久化 CPython 环境，配合 RLM 和 Flex 使用）、ReAnchor，以及集成了 TypeSafe 的 Jev 决策模型的实验性强类型决策输出（`Noul`、`Choice`、`Score`） |
| 3.4.1 | 2026 年 10 月 12 日 | GEPA 的结构化 `InstructionProposer` 成为默认指令提议器，因此**即使使用相同的随机种子，优化结果也可能与 3.4.0 不同**；`dspy.RLM` 支持从其 REPL 内部构建 DSPy 子智能体（Sub-agents）；支持 Python 3.15；修复了 3.4.0 的一个导入崩溃问题 |

需要提前规划应对的两项弃用（Deprecation）：OpenAI 风格的 `messages=` 调用现已触发警告并计划在 3.5 中移除；自定义的 `BaseLM.forward` 集成将在 3.5 之前持续输出弃用警告。

---

## 面试高频问题 <a id="interview-questions"></a>

### 问：为什么 DSPy 被认为是“反提示词工程（Anti-Prompt Engineering）”？

**高分回答：**
因为它用**优化循环（Optimization Loop）**取代了**人工试错循环（Manual Trial-and-Error Loop）**。在传统提示词工程中，人类充当了优化器的角色；而在 DSPy 中，人类扮演的是**教师（Teacher）**。你只需要定义*目标*（Signature）和*评估标准*（Metric），并提供少量*示例*（Examples），随后框架就会运用数学优化方法（如贝叶斯搜索）找出在统计意义上表现最优的 Token 组合。这使得系统比硬编码字符串构成的 Prompt 库具有高得多的**可移植性（Portable）**和**可扩展性（Scalable）**。

### 问：在生产环境中使用 DSPy 最大的缺点是什么？

**高分回答：**
**编译延迟与成本（Compilation Latency and Cost）**。要编译一个复杂的 DSPy 流水线，你可能需要发起 100–500 次 LLM 调用来测试不同的 Prompt 变体，而且每针对一个目标模型都要重复这一过程。这是一笔可观的前期开销。但对于 Staff 级别的工程师来说，这是一个**架构权衡（Tradeoff）**：你在开发/编译阶段投入更多成本，换取的是在你可控的评估指标下的**可度量可靠性**以及更低的**运行时失败率（Run-time Failure Rates）**。但这并非绝对保证：编译出的程序好坏完全受限于你的 Eval 集。另一个挑战是学习曲线：它要求开发者像机器学习研究员那样思考，而非仅仅停留在传统软件开发思维上。第三个问题是框架版本剧烈变动（Framework Churn）：3.4 移除了 3.3 在不到八周前刚引入的实验性 API，而 3.4.1 补丁又更改了 GEPA 的默认提议器，导致相同的随机种子无法复现 3.4.0 的结果。因此务必锁定版本号、将版本信息连同每次编译产物一起记录归档，并在升级后重新运行完整的 Eval 测试套件。

### 问：什么时候应该使用 GEPA 或 Flex，而不是 MIPROv2？

**高分回答：**
MIPROv2 针对固定流水线搜索指令与示例 Demo，它需要足够多的采样推演（Rollout）才能让贝叶斯搜索发挥作用。GEPA 会基于执行轨迹和文本反馈进行反思，因此当单次采样成本高昂（如长链路 Agent 运行），或者我的评估指标能够说明输出*为什么*失败时，它非常适用。Flex 则更进一步，通过 GEPA 直接改变程序结构——当误差分析表明问题出在任务拆解本身（例如缺少验证步骤）而不是措辞时，我会尝试使用 Flex。在所有情况下，决定性输入都是评估指标：薄弱的指标会让任何优化器产生过拟合（Overfit），因此我还会保留一个优化器全程不可见的留出测试集（Held-out Set）。

---

## 参考资料 <a id="references"></a>
- Khattab et al. "DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines" (arXiv 2310.03714, Oct 2023): https://arxiv.org/abs/2310.03714
- Opsahl-Ong et al. "Optimizing Instructions and Demonstrations for Multi-Stage Language Model Programs" (arXiv 2406.11695, Jun 2024; the MIPRO paper): https://arxiv.org/abs/2406.11695
- Agrawal et al. "GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning" (arXiv 2507.19457, Jul 2025): https://arxiv.org/abs/2507.19457
- DSPy 发布说明（3.4.0，2026 年 9 月 25 日；3.4.1，2026 年 10 月 12 日）：https://github.com/stanfordnlp/dspy/releases
- DSPy 官方文档《Output Refinement: BestOfN and Refine》：https://dspy.ai/tutorials/output_refinement/best-of-n-and-refine/

---

*下一篇：[Semantic Kernel：企业级 AI](06-semantic-kernel.md)*
