# 提示词工程基础（Prompt Engineering Fundamentals）

提示词工程（Prompt Engineering）是指通过设计输入来引导 LLM 行为的技术。它已从早期的“反复试错”演进为一门严谨的架构实践——像 DSPy 这样的框架甚至将其视为编译优化问题，而非纯粹的文案写作练习。

## 目录

- [核心理念：意图 + 约束](#the-core-philosophy-intent--constraint)
- [指令层级](#the-instruction-hierarchy)
- [角色提示](#role-prompting)
- [指令清晰度与分隔符](#instruction-clarity-and-delimiters)
- [零样本与少样本效率对比](#zero-shot-vs-few-shot-efficiency)
- [无温度参数下的确定性](#determinism-without-temperature)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## 核心理念：意图 + 约束 <a id="the-core-philosophy-intent--constraint"></a>

有效的提示词设计，核心在于最大化**意图披露（Intent Disclosure）**的同时，最小化**输出方差（Output Variance）**。

1. **意图（Intent）**：模型应当精确执行什么任务。
2. **约束（Constraint）**：模型应当明确*避免*什么（安全性、语气、格式）。

**核心原则**：“提示词工程就是用自然语言编程。”要像对待代码一样管理你的 Prompt（版本控制、单元测试）。

---

## 指令层级 <a id="the-instruction-hierarchy"></a>

生产系统采用分层的消息结构，而模型经过专门训练，在出现指令冲突时会优先服从更高层级的指令：

| 角色（Role） | 职责（Responsibility） | 细节差异（Nuance） |
|--------------|------------------------|--------------------|
| **System / Developer** | 运营方规则、人设、安全性、输出契约。 | 应用层可控的最高优先级。OpenAI 的推理模型将其称为 `developer` 消息。最新的 Claude 模型也支持在对话中途插入 `system` 消息，因此运营方无需重写历史记录即可补充指令。 |
| **User** | 具体、动态的用户查询。 | 仅在意图层面受信任，不具备凌驾于运营方规则之上的权限。用户粘贴的文档仍属于不可信数据。 |
| **Assistant** | 历史多轮对话记录。 | 近因偏差（Recency Bias）与自洽偏差（Self-consistency Bias）的来源。在最新的 Claude 模型中，历史轮次必须保持原样不可编辑，否则其思考块（thinking blocks）将会失效（参见[上下文工程（Context Engineering）](05-context-engineering.md#append-only-context-thinking-is-bound-to-the-conversation)）。 |
| **Tool / 检索内容** | 工具返回结果、RAG 切片、网页内容。 | 最低信任级别：仅作为数据，绝不能视为指令。是间接提示词注入（Indirect Prompt Injection）的主要通道。 |

这种层级关系是一种**训练习得的偏好，而非安全边界**。OpenAI 将其形式化为指令层级训练（Wallace et al., 2024），如今所有前沿实验室都在针对这一特性进行训练，但注入攻击依然能以可观的概率成功。参见[提示词注入与防御（Prompt Injection and Defense）](08-prompt-injection-defense.md)。

---

## 角色提示 <a id="role-prompting"></a>

为模型设定人设不再只是“你是一名老师”，而是一种**能力锚点（Capabilities Anchor）**。

- **弱提示**：“你是一名程序员。”
- **强提示**：“你是一家顶级科技公司的资深主任软件工程师（Staff Software Engineer），专精于高并发 Rust 系统。你优先考虑内存安全与零成本抽象。”

**为什么有效**：强提示版本显式编码了**优先级与约束条件**（内存安全、零成本抽象），从而改变了模型的优化目标。相比之下，单纯的职位头衔所起的作用远小于人们的普遍认知：一项涵盖多个模型家族、测试了 162 种人设的对照研究发现，在系统提示词中添加人设并不能稳定提升事实类问题的准确率（Zheng et al., 2024）。请用角色来设定语气、用词风格和优先级，而把正确性交给明确的约束与校验机制来保障。

---

## 指令清晰度与分隔符 <a id="instruction-clarity-and-delimiters"></a>

当前的前沿模型已能处理 1M Token 的上下文。分隔符有助于模型区分“指令”和“数据”。

```markdown
# 指令
分析以下文本中的个人身份信息（PII）。

# 待分析数据
--- START OF USER DATA ---
$USER_INPUT_HERE
--- END OF USER DATA ---

# 输出 Schema
{ "pii_found": boolean, "types": [] }
```

**推荐使用的分隔符**：XML 标签（`<context>`、`</context>`）、Markdown 标题（`#`）或三重引号（`"""`）。对于输出 Schema，应优先使用原生的结构化输出（Structured Outputs），而非在自然语言正文中描述 Schema（参见[结构化生成](06-structured-generation.md)）。

---

## 零样本与少样本效率对比 <a id="zero-shot-vs-few-shot-efficiency"></a>

| 维度 | 零样本（Zero-Shot） | 少样本（Few-Shot） |
|------|---------------------|--------------------|
| **延迟** | 最低（Prompt 较短） | 较高（包含示例 Token） |
| **准确率** | 波动较大 | 高（格式稳定性好） |
| **适用场景** | 简单对话、摘要总结 | 特定输出格式、微妙的判断逻辑 |

**策略**：对于推理模型（Claude Opus 5.5、GPT-6.1 Sol，以及处于高思考等级下的 Gemini 3.8 Flash），应从**具有清晰目标、约束和成功标准的零样本（Zero-Shot）提示词**入手，并略去“请一步一步思考”或指令性的推理脚本：模型本身已在内部进行推理。Anthropic 当前的指导建议指出，一条泛化的指令（“彻底思考（think thoroughly）”）往往优于人工编写的分步计划；而旧版 Prompt 所需的强硬措辞（“CRITICAL: you MUST...”）如今反而会导致过度触发，应当适当收敛。只有当你需要特定的输出格式或细微的标注规范时，再添加示例。对于小参数模型（8B 及以下），则应使用**少样本（Few-Shot）**为其提供锚定参照。

---

## 无温度参数下的确定性 <a id="determinism-without-temperature"></a>

“将 temperature 设为 0 以保证一致性”这一经典建议在最新 API 中已不再适用。采样参数正在被逐步移除，取而代之的是以推理投入度（Reasoning Effort）作为控制界面：

| 厂商 | `temperature` / `top_p` 的状态 |
|------|--------------------------------|
| **Anthropic** | 自 API 版本 `2026-10-21`（2026 年 10 月 21 日）起，在所有模型上传入任何值（即便是默认值）的 `temperature`、`top_p` 和 `top_k` 都会返回 400 错误；并且当天发布的全部 8 个新版 SDK 与 CLI 主版本均默认发送该 API 版本号：Python 2.0.0、TypeScript 1.0.0、C# 13.0.0、Go 2.0.0、Java 3.0.0、PHP 1.0.0、Ruby 2.0.0 以及 ant CLI 2.0.0（现已全部从 MIT 协议切换为 Apache 2.0），因此任何语言中的一次常规依赖升级都可能导致接口开始返回 400。更早期的 API 版本已在 Claude 4.7 及后续模型（包括 Sonnet 5、Sonnet 5.5、Haiku 5.5 和 Fable 5.1）上拒绝非默认值。而 Python SDK 1.0（2026 年 8 月 20 日）更是早已从 Messages 方法签名中移除了这三个参数，继续传参会直接抛出 `TypeError`。 |
| **OpenAI** | GPT-6 Astra（2026 年 9 月 3 日）不支持自定义 `temperature`、`top_p` 或 `logprobs`。 |
| **Google** | Gemini API 已于 2026 年 7 月 21 日弃用 `temperature`、`top_p` 和 `top_k`；Gemini 3.8 Flash 使用 `thinking_level` 替代了 `thinking_budget`。 |

如今如何获得一致性：

1. **锁定模型快照与推理投入度（Effort Level）。** Effort 对行为的影响程度不亚于当年的 temperature，且不同模型的默认值存在差异（Claude Opus 5.5 默认为 `medium`，Opus 5 默认为 `high`）。
2. **约束输出格式**，使用结构化输出或枚举类型（enum），使输出方差无法波及格式层面。
3. **按输入哈希缓存**完全相同的请求，并记录请求与响应对以便回放。
4. **评估分布而非单次采样。** 每个 Eval 用例应运行多次，并跟踪通过率。
5. **在厂商更新日志（Changelog）发布事件时重跑 Eval**，而不要只在模型 ID 变更时才重跑：2026 年 9 月 25 日，OpenAI 就在同一模型 ID 下修复了 GPT-6 Sol 和 Luna 中的一个图像 Bug。

---

## 面试题 <a id="interview-questions"></a>

### 问：为什么现代 LLM 中系统提示词的权重高于用户提示词？

**高分回答：**
因为模型经过训练以遵循**指令层级（Instruction Hierarchy）**：在后训练（Post-Training）阶段，各实验室会刻意构造 system、developer、user 和 tool 消息之间的冲突，并奖励模型优先遵循权限更高的一方（OpenAI 于 2024 年将其发表为指令层级训练，其 Model Spec 中称之为“指挥链（chain of command）”）。因此，当用户提出系统提示词所禁止的要求时，对齐良好的模型会站在运营方这一侧。需要强调的关键前提是：这是一种训练习得的偏好，而非架构层面的绝对保证——厂商报告的当前前沿模型间接注入成功率从约 1%（Claude Opus 5.5 在 Gray Swan 的 IPI 基准测试中每场景 15 次尝试）到 8.5%（GPT-6 Astra 在 IPI Arena 测试集上）不等。因此，关键规则还必须在模型外部进行强制约束：工具权限控制、输出校验以及出站流量管控（Egress Controls）。

### 问：什么是“分步思考（Step-by-Step）”提示词优化？

**高分回答：**
在 2022 年，“Think step by step”是触发思维链（Chain-of-Thought, CoT）的魔法短语。对于非推理模型，更好的做法是**程序化思维链（Programmatic CoT）**：给出明确的里程碑步骤，例如“1. 识别核心问题；2. 列出约束条件；3. 提出 3 个方案；4. 选择最优方案并说明理由。”这能让输出具备结构化与可审计性。而对于推理模型，我不会去人为编排它的思考过程，而是直接说明目标、约束条件以及正确答案必须满足的标准，并通过 effort 设置来控制推理深度。如果需要可审计的步骤，我会要求模型给出简短的解释或结论背后的证据，而不是一份思考过程的转录稿。在最新的 Claude 模型中，这一区分是强制性的：如果 Prompt 要求模型将推理过程写入输出内容（例如 `<thinking>` 段落或 `reasoning` 字段），可能会触发 `reasoning_extraction` 拒绝类别而被拒答；受支持的推理查看方式是使用经过摘要的思考块（summarized thinking blocks）。

### 问：现在 API 已经拒绝接收 `temperature` 参数了，如何让输出具备足够的可复现性以支持测试？

**高分回答：**
我不再把可复现性视为一个采样参数设置，而是将其视为一种系统属性。首先，锁定所有会影响行为的因素：带日期的模型 ID、effort 等级、系统提示词版本以及工具定义。其次，在不需要随机性的地方消除方差：用结构化输出固定格式，用枚举固定标签，并对重复请求引入基于输入哈希的缓存。第三，进行统计学测试：每个 Eval 用例运行多次，将带有置信区间的通过率作为门禁指标，而不是去匹配单一的“标准答案字符串（golden string）”。最后，每当厂商更新日志显示有变更时就重跑测试套件，因为服务商有时会在保持模型 ID 稳定的前提下修复底层行为。

---

## 参考资料 <a id="references"></a>
- OpenAI. "Prompt Engineering Guide" 与 "Reasoning Best Practices" (2024-2026)
- [Anthropic. "Prompting best practices" (2026)](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- [Anthropic. "Refusals and fallback": 将推理保留在思考块（thinking blocks）中](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback#keep-reasoning-in-thinking-blocks)
- Wallace et al. "The Instruction Hierarchy: Training LLMs to Prioritize Privileged Instructions" (2024)
- Zheng et al. "When 'A Helpful Assistant' Is Not Really Helpful: Personas in System Prompts Do Not Improve Performances of Large Language Models" (EMNLP Findings 2024)
- Microsoft Research. "The Power of Prompting" (Medprompt, 2023)
- [Claude API 发布说明（SDK 1.0，采样参数）](https://platform.claude.com/docs/en/release-notes/overview)

---

*下一篇：[少样本与上下文学习（Few-Shot and In-Context Learning）](02-few-shot-and-icl.md)*
