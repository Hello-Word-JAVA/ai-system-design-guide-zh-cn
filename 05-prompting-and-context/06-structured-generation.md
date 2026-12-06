# 结构化生成（Structured Generation）

结构化生成（Structured Generation）是指强制 LLM 以机器可读格式（JSON、YAML、CSV）输出内容，并实现 100% 语法可靠性的过程。该领域已从“基于 Prompt 的请求”演进为“引擎级约束”，并且在 2026 年，Prompt 时代的最后一个技巧（通过强制工具调用来获取 JSON）也在最新的 Claude 模型上停止工作。

## 目录

- [JSON 模式革命](#the-json-mode-revolution)
- [函数调用与工具使用](#function-calling--tool-use)
- [受限解码（CFG 与正则表达式）](#constrained-decoding-cfg--regex)
- [多阶段提取模式](#multi-stage-extraction-pattern)
- [校验与格式化错误](#validation--formatting-errors)
- [面试问题](#interview-questions)
- [参考资料](#references)

---

## JSON 模式革命 <a id="the-json-mode-revolution"></a>

在过去，获取 JSON 输出往往是一场“只返回 JSON，不要输出其他文本”的拉锯战。
**标准做法**：使用模型提供商原生的 JSON Schema 输出功能。

| 提供商 | 原生结构化输出 |
|----------|--------------------------|
| **OpenAI** | Chat Completions 中使用带 `json_schema` 的 `response_format`，或 Responses API 中使用 `text.format`；在函数工具上设置 `strict: true` |
| **Anthropic** | 使用带 JSON Schema 的 `output_config.format`（旧的 `output_format` 参数已弃用）；在工具定义上设置 `strict: true` |
| **Google** | 配合 JSON 响应 MIME 类型使用响应 Schema（response schema） |

- **优势**：100% 语法有效性。模型从根本上无法输出非合法 JSON 的字符串。
- **底层机制**：推理服务引擎在每一步都会对词表进行掩码（mask），确保下一步只能选择合法的 JSON 字符（例如 `{`、`"`、`:`、`[`）。
- **需要检查的两个例外情况**：输出因达到 `max_tokens` 而被截断，以及触发安全拒绝（Claude 会返回 `stop_reason: "refusal"`）。在解析之前务必先检查停止原因（stop reason）。

---

## 函数调用与工具使用 <a id="function-calling--tool-use"></a>

函数调用（Function Calling）是一种结构化生成形式，LLM 会从中“选择”一个函数并填充其参数。

```json
// 工具调用示例
{
  "name": "get_stock_price",
  "arguments": { "symbol": "AAPL", "interval": "1d" }
}
```

**细节差异**：**并行函数调用（Parallel Function Calling）**如今已成为标准能力。模型可以决定同时调用 5 个不同的工具（例如查询账户余额、查询信用评分、查询贷款利率），并聚合其结果。

**强制工具调用技巧在最新 Claude 模型上已退役。** 在过去两年中，从 Claude 获取 JSON 的标准方式是定义一个携带目标 Schema 的工具，并通过 `tool_choice` 强制调用它。Claude Fable 5.1（2026 年 9 月 1 日）、Opus 5.5（9 月 22 日）和 Sonnet 5.5（9 月 28 日）会对 `any` 和 `tool` 类型的 `tool_choice` 返回 400 错误；`auto` 和 `none` 仍然可用。Haiku 5.5（10 月 7 日）仍接受强制工具选择，但响应会直接以工具调用开始且不包含思考块（thinking block），因此结构化输出在那里同样是更好的选择。助手预填充（Assistant Prefill，即以 `{` 开头预填回复）在 Claude 4.6 及更高版本模型上早已返回 400 错误。替代方案如下：

| 旧模式 | 替代方案 |
|-------------|-------------|
| 仅为了拿回 JSON 而强制一次工具调用 | 使用带 JSON Schema 的 `output_config.format` |
| 在 Agent 步骤中强制调用特定工具 | 使用 `tool_choice: auto`，在 Prompt 指令中点名该工具，并设置 `strict: true` 以保证参数符合 Schema |
| 预填充 `{` 来开启 JSON 输出 | 使用结构化输出（Structured outputs） |

各大框架也正在底层自动切换路由：langchain-anthropic 1.7.3（2026 年 9 月 22 日）针对 Fable 和 Opus 5.5 将 `with_structured_output` 路由至 JSON-schema 路径，1.7.5 版本则补充了对 Sonnet 5.5 的支持。如果你在自己的封装层中硬编码了 `tool_choice`，升级后就会报错中断。在 OpenAI 方面，GPT-6 Astra 要求使用 Responses API 进行工具调用。

---

## 受限解码（CFG 与正则表达式） <a id="constrained-decoding-cfg--regex"></a>

对于自托管（self-hosted）模型，我们使用**上下文无关文法（Context-Free Grammars, CFG）**或**正则表达式（Regex）**。vLLM 和 SGLang 在其结构化输出选项背后内置了语法后端（XGrammar、llguidance），llama.cpp 使用 GBNF 语法，而 Outlines 则直接与 Hugging Face 模型协同工作。

```python
# Outlines 模式（1.x API）
import outlines
from outlines.types import Regex
from transformers import AutoModelForCausalLM, AutoTokenizer

MODEL = "Qwen/Qwen3-8B"  # 任意 Hugging Face 因果语言模型
model = outlines.from_transformers(
    AutoModelForCausalLM.from_pretrained(MODEL, device_map="auto"),
    AutoTokenizer.from_pretrained(MODEL),
)
phone = model("Extract the phone number: call me at 415-555-0199", Regex(r"\d{3}-\d{3}-\d{4}"))
# 结果：模型只能输出电话号码。
```

语法编译并非没有开销：庞大的 Schema 或语法规则可能会带来明显的首请求延迟，因此应对已编译的语法进行缓存，并尽可能保持 Schema 扁平。

---

## 多阶段提取模式 <a id="multi-stage-extraction-pattern"></a>

对于复杂的数据提取任务（例如从病历中提取 50 个字段），不要试图在单次调用中完成。
- **阶段 1（Text-to-Text）**：以自然语言形式提取出一套“杂乱”但完整的事实集合。
- **阶段 2（Text-to-JSON）**：使用一个更小、成本更低的模型，将这些自然语言事实转换为严格的 JSON Schema。
- **优势**：降低“高压下的幻觉（hallucination under pressure）”：当大模型被迫同时进行推理并严格遵守语法约束时，表现往往会下降。在推理模型（reasoning models）上这一问题影响较小，因为其思考阶段不受约束，只有最终答案受 Schema 绑定。
- **在最新的 Claude 模型中移除 `reasoning` 字段。** 一个常见技巧是在 Schema 开头放置一个 `reasoning` 字符串字段，让模型在填充答案字段之前先“思考”。但在 Claude Fable 5.1、Opus 5.5、Sonnet 5.5 和 Haiku 5.5 上，JSON 输出或工具输入中的 `reasoning`、`thinking` 或 `trace` 字段已被列为触发 `reasoning_extraction` 拒绝的原因。请让原生的思考机制完成这项工作；如果你确实需要用于审计的理由说明，请改用简短的 `explanation` 或 `evidence` 字段。

---

## 校验与格式化错误 <a id="validation--formatting-errors"></a>

即便启用了“JSON 模式”，JSON 内部的**逻辑**仍可能出错（例如缺失字段或日期格式错误）。

**恢复模式**：
1. 在解析之前检查停止原因（`max_tokens`、`refusal`）。
2. 使用 **Pydantic/Zod** 对输出进行校验。
3. 如果校验失败，将**错误堆栈（Traceback）**发回给模型：
   "Error: Field 'age' must be an integer, got 'twenty'. Fix and re-generate."
4. 大多数模型会在第一次重试时修复该错误。

务必使用 JSON 解析器来解析工具参数，切勿使用字符串匹配：较新的 Claude 模型在工具输入中可能会以不同方式转义 Unicode 或正斜杠。

---

## 面试问题 <a id="interview-questions"></a>

### 问：为什么“JSON 模式”比基于 Prompt 的 JSON 请求更可靠？

**参考高分回答：**
基于 Prompt 的请求依赖的是模型遵循指令的*意愿*；而“JSON 模式”（或受限解码）依赖的是推理服务引擎无法偏离约束的*必然性*。通过在推理层面应用“Logit 偏置（Logit Bias）”或“语法掩码（Grammar Mask）”，引擎会将下一个 Token 的选择范围限制在仅符合 Schema 规则的合法 Token 内。这消除了“开场白”（例如 "Sure, here is your JSON..."），并确保采样随机性绝不会导致畸形字符串。但它不能保证*内容*本身的正确性，也不能保证在被 `max_tokens` 截断时响应是完整的，或在模型拒绝回答时有任何输出，因此校验逻辑和停止原因检查仍必须保留在流水线中。

### 问：一次性向 LLM 请求过多结构化字段有什么风险？

**参考高分回答：**
在 **Schema 复杂度（Schema Complexity）** 与 **信息完整性（Information Integrity）** 之间存在权衡。随着 Schema 规模增大（例如包含 20 多个层级字段），模型的注意力会被维持 JSON 结构（括号、键名、引号）所消耗，而不是用于核实数据的准确性。这往往会导致“省略幻觉（Omission Hallucinations）”，即模型跳过某些字段或用占位符数据填充它们。缓解策略是将提取任务拆分为多个更小的并行子 Schema，或者先用自然语言提取再在第二阶段进行结构化，并将 "unknown" 作为显式允许的值，以免迫使模型编造数据。

### 问：你的提取流水线原本通过强制工具调用从 Claude 获取 JSON，迁移到 Opus 5.5 后每次请求都返回 400。你会做哪些调整？

**参考高分回答：**
Opus 5.5、Sonnet 5.5 和 Fable 5.1 拒绝 `any` 和 `tool` 类型的 `tool_choice`，因此强制工具调用的技巧已不可用。如果该工具原本只是用来承载 Schema，我会将其替换为原生结构化输出（使用相同 JSON Schema 的 `output_config.format`），这本身也是更干净的契约。如果该步骤确实需要模型调用某个特定工具，我会改用 `tool_choice: auto`，在指令中明确写出该工具的名称，并设置 `strict: true` 以确保其调用时的参数符合 Schema；随后我会统计它跳过工具调用的频率，并为这种情况添加重试机制。我还会用 grep 搜索代码库和框架版本，排查同一时期的其他硬编码假设（如采样参数、助手预填充、`budget_tokens`、Schema 中的 `reasoning` 字段），因为这些假设在同一批模型上同样会报错或被拒绝。

---

## 参考资料 <a id="references"></a>
- OpenAI. "Structured Outputs Documentation"（2024 年 8 月更新）
- [Anthropic. 严格工具使用与结构化输出](https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use)
- [Claude API 发布说明（移除强制工具使用）](https://platform.claude.com/docs/en/release-notes/overview)
- [Anthropic. "Refusals and fallback"：将推理保留在思考块中](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback#keep-reasoning-in-thinking-blocks)
- Outlines Project. "Output types: Regex, CFG, JSON"（Outlines 1.x 文档）
- Willard and Louf. "Efficient Guided Generation for Large Language Models" (2023)
- Dong et al. "XGrammar: Flexible and Efficient Structured Generation Engine for Large Language Models" (2024)

---

*下一节：[Prompt 优化（DSPy）](07-prompt-optimization-dspy.md)*
