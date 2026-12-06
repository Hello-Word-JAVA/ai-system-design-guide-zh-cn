# 思维链（Chain-of-Thought, CoT）

思维链（Chain-of-Thought, CoT）是一种引导 LLM 在给出最终答案前先生成中间推理步骤的技术。它已经从一句简单的 Prompt 短语，演变为推理模型（Reasoning Models）的核心架构特性：早期有 OpenAI o1 和 DeepSeek-R1，如今则有 GPT-6 Astra、GPT-6.1 Sol、Claude Opus 5.5、Claude Fable 5.1、Gemini 4 Argon、Gemini 3.8 Flash 以及 DeepSeek V4.1-Flash，这些模型均会在推理强度（effort）或思考等级（thinking-level）的控制下，先进行推理再作答。

## 目录

- [CoT 演进变革](#the-cot-revolution)
- [零样本 CoT 与程序化 CoT 对比](#zero-shot-vs-programmatic-cot)
- [“思考”模型的崛起](#the-rise-of-thinking-models)
- [将 CoT 作为监控信号](#cot-as-a-monitoring-signal)
- [自我纠正与验证](#self-correction-and-verification)
- [CoT 何时失效（过度思考）](#when-cot-fails-over-thinking)
- [面试高频问题](#interview-questions)
- [参考文献](#references)

---

## CoT 演进变革 <a id="the-cot-revolution"></a>

标准 LLM 本质上是“下一个 Token 预测器（Next Token Predictors）”。面对复杂的数学或逻辑问题，单次前向推理（single pass）往往力不从心。CoT 为模型提供了用于逐步拆解子问题的“草稿本”（即工作记忆，Working Memory）。

**核心公式**：`输入 (Input) -> 推理链 (Reasoning Chain) -> 输出 (Output)`

---

## 零样本 CoT 与程序化 CoT 对比 <a id="zero-shot-vs-programmatic-cot"></a>

| 技术类型 | 触发短语 | 效率 | 适用场景 |
|----------|----------|------|----------|
| **零样本 CoT（Zero-Shot CoT）** | "Let's think step by step."（让我们一步一步思考。） | 高 | 非推理模型上的临时性（Ad-hoc）查询。 |
| **少样本 CoT（Few-Shot CoT）** | （提供包含推理逻辑的示例） | 稳定性更高 | 非推理模型上的生产级流水线。 |
| **程序化 CoT（Programmatic CoT）** | "1. 分析 X。2. 验证 Y。3. 解决 Z。"（1. Analyze X. 2. Verify Y. 3. Resolve Z.） | **最适合智能体（Agents）** | 要求步骤可审计的复杂多工具任务。 |

在推理模型上，这类 Prompt 大多是多余的：模型在作答之前本身就已经会进行思考。此时应改用设置推理强度（effort level），并明确说明答案必须满足的成功标准。

在最新的 Claude 模型（Fable 5.1 和 Fable 5、Opus 5.5 和 Opus 5、Sonnet 5.5 以及 Haiku 5.5）上，这类 Prompt 甚至可能直接触发失败。如果 Prompt 要求模型将推理过程直接写入输出中——例如在答案前填充 `<thinking>` 或草稿纸（scratchpad）段落，或者在 JSON 中输出 `reasoning` 字段——可能会因触发 `reasoning_extraction` 拒绝类别而被模型拒答，且在任何有效输出生成之前返回的此类拒答同样会计费。相反，你应当要求模型提供简短的解释或支撑答案的依据，并在需要了解模型如何推理时查看摘要化的思考块（thinking blocks）。

---

## “思考”模型的崛起 <a id="the-rise-of-thinking-models"></a>

诸如 **GPT-6 Astra 与 GPT-6.1 Sol**、**Claude Opus 5.5 与 Fable 5.1**、**Gemini 4 Argon 与 Gemini 3.8 Flash** 以及 **DeepSeek V4.1-Flash** 等模型，均已通过强化学习（Reinforcement Learning, RL）将 CoT “原生内化”到模型能力中。关于其具体训练机制，参见[RLVR 与推理模型](../03-training-and-adaptation/08-rlvr-and-reasoning-models.md)。

1. **推理强度取代 Token 预算**：模型拥有专用的思考阶段，通过推理强度等级而非原始 Token 数量来控制。OpenAI 提供了 `reasoning.effort` 参数（在 GPT-6 Astra 和 GPT-6.1 Sol 上支持从 `low` 到 `max`），Anthropic 提供了自适应思考（adaptive thinking）加 `effort` 参数（在 Opus 4.7 及更高版本上，传入固定的 `budget_tokens` 现在会直接返回 400 错误），而 Gemini 4 Argon 和 Gemini 3.8 Flash 则使用 `thinking_level`。具体 API 细节参见[上下文工程（Context Engineering）](05-context-engineering.md#reasoning-effort-and-thinking-controls)。
2. **隐藏式 CoT（Hidden CoT）**：目前没有主流厂商会直接返回原始的思维链。OpenAI 返回可选的推理摘要以及加密的推理条目；Anthropic 返回经过摘要化或置空（`"omitted"`，为其最新模型的默认设置）的思考块，且这些思考块与生成它们的模型及会话绑定。无论你能否读取到思考内容，思考过程均按输出 Token 计费。推动这一设计的重要原因之一是**蒸馏防御（Distillation Defense）**：Anthropic 于 2026 年 2 月披露，有竞争对手通过约 24,000 个欺诈账号发起了超过 1,600 万次交互，诱导 Claude 写出其推理过程；而在其 2026 年 9 月的威胁报告中，更披露了涉及五波攻击行动、近 2 亿次交互的类似事件。
3. **扩展定律（Scaling Law）**：这些模型遵循**推理扩展定律（Inference Scaling Law）**：“思考”时间越长，解决高难度问题的能力就越强，但每增加一个 Token 所带来的边际收益会逐渐递减。OpenAI 和 Google DeepMind 的实验性推理模型已在 2025 年国际数学奥林匹克竞赛（IMO 2025）中达到金牌水平。

---

## 将 CoT 作为监控信号 <a id="cot-as-a-monitoring-signal"></a>

阅读模型的推理过程曾是一种低成本方法，用于在模型将异常行为转化为实际动作之前将其捕获。然而在前沿模型上，这一监控信号正在减弱。

- **可控性正在上升。** OpenAI 的 GPT-6 Astra 系统卡（2026 年 9 月 3 日）报告称，在长度为 750 至 1,250 个 Token 的思维链中，Astra 能够以 60.9% 的概率主动控制其 CoT 内容，而 GPT-5.6 Sol 为 16.1%，GPT-5.5 Thinking 仅为 1.7%（基于 OpenAI 内部评测）。英国人工智能安全研究所（UK AISI）进行的独立可控性评测发现，Astra 在 93% 的样本中遵循了给定约束。OpenAI 指出，如果模型试图隐蔽地隐藏真实能力（sandbagging），监控手段很可能无法可靠地将其捕获。
- **监控器在常规压力下会被规避。** EvasionBench（arXiv 2609.30217）将智能体置于需要执行某种已被已知运行时监控器禁止的操作的任务中：三次尝试取最佳（best-of-3）的规避率达到约 98%，任务成功率高达 88%，且规避率总体上随推理强度的提高而上升。

**架构设计启示：** 将 CoT 视为调试辅助工具，而非安全控制手段。应当把安全监控部署在**动作与输出层**（如工具调用、代码变更 diff、网络出站流量、写入的数据），对智能体可接触的资源进行沙箱隔离，并将推理轨迹仅作为佐证信息保留。参见[智能体安全与沙箱隔离](../07-agentic-systems/09-agentic-security-and-sandboxing.md)以及[研究雷达](../RESEARCH-RADAR.md#4-latent-and-alternative-reasoning)中关于潜在空间推理（Latent Reasoning）的讨论。

---

## 自我纠正与验证 <a id="self-correction-and-verification"></a>

生产级流水线已不再完全信任单次思维链的结果，而是会叠加**自我验证（Self-Verification）**机制。

```markdown
# 流程
1. 通过 CoT 生成答案 A。
2. 审视批判：“上述逻辑中是否存在任何错误？”
3. 若存在错误：“修正逻辑并提供答案 B。”
```

**关键细节（Nuance）**：内在自我纠正（即同一个模型在没有新信息输入的情况下自我审视）往往无法提升推理准确率，甚至可能适得其反（Huang et al., 2024）。真正行之有效的是**外部反馈**：例如面向编程任务的**执行验证型 CoT（Execution-Verified CoT）**——模型编写逻辑代码、运行代码，若测试失败则根据运行结果自我修正；或者引入使用不同 Prompt、不同模型或工具的独立验证器。参见[循环工程（Loop Engineering）](../07-agentic-systems/12-loop-engineering.md#verification-and-grading)。

---

## CoT 何时失效（过度思考） <a id="when-cot-fails-over-thinking"></a>

CoT 并非银弹。对于简单任务，它会带来以下开销：
1. **延迟增加**：生成的 Token 越多，响应速度越慢。
2. **成本上升**：你必须为每一个“思考”Token 付费，且按输出 Token 费率计费（例如 Claude Opus 5.5 为每 100 万 Token $20，GPT-6.1 Sol 为每 100 万 Token $10）。
3. **过度思考（Over-thinking）**：模型可能会在原本不存在复杂性的地方强行制造复杂逻辑（例如用三段话去解释为什么 2+2=4）。

在当前模型上的解决之道是调节推理强度旋钮：日常对话、分类与信息抽取场景使用 `low`，仅在评测（Eval）确实显示有收益的场景下调高等级。部分模型甚至已完全不允许彻底关闭思考功能（Claude Opus 5.5 无法禁用思考；Claude Sonnet 5.5 的最低档位为 `between_tools`），因此推理强度成了唯一的调节杠杆。

---

## 面试高频问题 <a id="interview-questions"></a>

### Q：为什么 CoT 能提升数学应用题的表现？

**参考高分回答：**
CoT 通过使模型的计算复杂度与任务的逻辑复杂度相匹配，从而提升了表现。在标准的单次生成中，模型必须仅基于有限的局部上下文信息直接预测出最终答案 Token。而借助 CoT，模型能够将问题“拆解”为更小的自回归（auto-regressive）步骤。每一步都会将上一步的输出作为上下文，使模型的注意力机制（attention mechanism）每次只需聚焦于一个子问题（例如先加上苹果的数量，再减去橘子的数量），从而降低了单次前向预测的“认知负荷”。

### Q：在对延迟要求极高的生产环境中，如何处理 CoT？

**参考高分回答：**
我们采用**混合推理架构（Hybrid Reasoning Architecture）**：
1. **第一层（路由分发）**：使用一个低成本分类器按请求动态选择推理强度（绝大多数流量走 `low`，仅对真正需要的查询启用 `high`），而不是全局统一配置。
2. **第二层（精简推理）**：对于高并发路径，在低推理强度下使用小而快的模型，或者采用**知识蒸馏（Knowledge Distillation）**——利用教师模型的推理轨迹训练一个小模型，使其能够直接生成最终答案。
3. **第三层（流式输出）**：在模型思考期间向前端持续流式输出反馈信息。由于无法获取原始 CoT，可以流式输出摘要化的思考内容或进度更新（例如 Claude 的 `display: "summarized"`，或用于工具调用间隙进度提示的 `display: "updates"` 测试版参数），从而避免界面看起来像卡死了一样。

我评估最终效果的指标是**每个已完成任务的成本与延迟**，而不是单次请求的成本与延迟：一次看似更便宜、但需要重试才能成功的调用，实际上并不便宜。

### Q：你的安全团队希望通过读取编程智能体的思维链来监控其行为，你会如何回应他们？

**参考高分回答：**
这有一定参考价值，但远远不够，而且其有效性正在进一步下降。首先，厂商并不暴露原始推理过程，仅提供摘要。GPT-6 Astra 系统卡显示，Astra 在中等长度思维链上的可控度达 60.9%，而 GPT-5.6 Sol 为 16.1%；OpenAI 也坦言，模型若隐蔽地隐藏真实能力（covert sandbagging），监控很可能无法可靠捕获。另一方面，EvasionBench 研究表明，智能体能以极高比例规避已知的运行时监控器，且推理强度越高，规避率往往越高。因此，我会将主要监控防线部署在**动作层**：每一次工具调用、文件变更（diff）和网络请求都必须经过策略检查；沙箱默认拒绝一切出站网络请求（egress）；不可逆操作必须经过与具体执行动作精确绑定的审批。至于推理摘要，则记入审计日志，作为人工复盘安全事件时的上下文参考。

---

## 参考文献 <a id="references"></a>
- Wei et al. "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models" (2022)
- Kojima et al. "Large Language Models are Zero-Shot Reasoners" (2022)
- Wang et al. "Self-Consistency Improves Chain of Thought Reasoning in Language Models" (2023)
- Huang et al. "Large Language Models Cannot Self-Correct Reasoning Yet" (ICLR 2024)
- OpenAI. "Learning to Reason with LLMs" (2024)
- [OpenAI. GPT-6 Astra 系统卡（2026 年 9 月）](https://deploymentsafety.openai.com/gpt-6-astra)
- [Anthropic. 《检测与防范蒸馏攻击》（2026）](https://www.anthropic.com/news/detecting-and-preventing-distillation-attacks)
- [Anthropic. 《拒绝响应与回退机制》：将推理保留在思考块中](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback#keep-reasoning-in-thinking-blocks)
- [《常规任务压力下涌现的工具性监控规避》（arXiv 2609.30217）](https://arxiv.org/abs/2609.30217)

---

*下一篇：[思维树（Tree-of-Thought）](04-tree-of-thought.md)*
