# 上下文工程（Context Engineering）

上下文工程（Context Engineering）是一门用最具价值的 Token 填满 LLM 有限“工作记忆”的科学。随着前沿模型的上下文窗口普遍达到约 1M Token（Claude Opus 5.5、Sonnet 5.5 与 Fable 5.1 为 1M；GPT-6 Astra 与 GPT-6.1 Sol 为 1.05M；Gemini 3.8 Flash 为 1,048,576），且推理过程可通过力度（effort）旋钮进行调控，关注的焦点已从“如何塞入数据”转向“相关性排序”、“管理算力预算”，以及将对话维持在服务商能够缓存、模型能够持续推理的形态。

## 目录

- [长上下文范式（1M+ Token）](#the-long-context-paradigm-1m-tokens)
- [智能体上下文工程](#agentic-context-engineering)
- [仅追加上下文：思考与对话绑定](#append-only-context-thinking-is-bound-to-the-conversation)
- [推理力度与思考控制](#reasoning-effort-and-thinking-controls)
- [中间迷失（Lost-in-the-Middle）](#lost-in-the-middle)
- [上下文预算与 Token 感知](#context-budgeting--token-awareness)
- [Prompt 缓存经济学](#prompt-caching-economics)
- [上下文压缩](#contextual-compression)
- [面试题](#interview-questions)
- [参考文献](#references)

---

## 长上下文范式（1M+ Token） <a id="the-long-context-paradigm-1m-tokens"></a>

诸如 Claude Opus 5.5（1M）、Claude Sonnet 5.5（1M）、GPT-6.1 Sol（1.05M）以及 Gemini 3.8 Flash（约 1M）等模型都拥有海量上下文窗口。

**核心洞见**：“上下文即新一代 RAG（Context is the new RAG）。”
对于能够轻松放入窗口的稳定语料库（数十万 Token，大约相当于数百页文档），将整个语料库直接放入上下文往往比运行外部向量数据库更准确且更简单。这被称为 **“上下文内 RAG（In-Context RAG）”**。它无法扩展到以数千个文件计的文档集合，且召回率仍会随长度增加而下降（参见下文“上下文腐化”）。

**做选择前先算一笔账。** 以 Claude Opus 5.5（每 1M 输入 $4，缓存读取 $0.20）处理 500K Token 语料库为例：未命中缓存时每次请求约 $2.00；在一次性支付 $2.50 的缓存写入费用后，缓存命中时每次请求约 $0.10。而向同一模型发送 10K 检索 Token 的 RAG 调用，其输入成本约为 $0.04。因此，只要流量能保持缓存处于热状态，缓存后的长上下文在输入成本上目前仅约为 RAG 的 2.5 倍，决策的关键便转向召回质量、延迟以及语料库的更新频率。需要注意定价悬崖（pricing cliffs）：一旦输入超过 272K Token，OpenAI 会对整个请求按长上下文费率计费；xAI 在达到 200K 及以上时会将所有 Token 按双倍计费。Anthropic 在 Opus 5.5 和 Sonnet 5.5 上到 1M 都保持费率持平，但 Claude Haiku 5.5（2026 年 10 月 7 日）一旦 Prompt 超过 100K Token 就会对整个请求按 5 倍计费，且缓存读取和写入均计入该长度，因此 Haiku 上原本廉价的上下文内 RAG 恰恰在最诱人的语料库规模处不再便宜。

---

## 智能体上下文工程 <a id="agentic-context-engineering"></a>

Prompt 工程写的是单条优质指令。而**上下文工程**负责策展（curate）智能体循环（agent loop）中模型在**每一次推理轮次（inference turn）**所看到的完整 Token 集合：系统提示词、工具、检索数据、先前的工具结果以及不断累积的消息历史。这一区分至关重要，因为智能体会一轮接一轮地累积上下文，因此策展问题是一个持续性的过程，而非一次性工作。这正是 Anthropic、OpenAI 和 Google 如今构建其智能体执行框架（agent harness）所围绕的核心框架。

### 上下文腐化（Context Rot）：为什么上下文是有限资源

1M Token 的窗口并不意味着你应该把它填满。模型会遭遇**上下文腐化（Context Rot）**：随着 Token 数量的增长，准确率会下降，因为注意力随成对关系的 n² 规模扩展，且训练数据本身偏向较短的序列。应将上下文视为收益递减的预算，而非免费空间。我们的任务是保留仍能让模型正确行动的**最小高信号 Token 集合**。推理服务账单也印证了这一点：arXiv 2611.05306（"You don't need long context"，2026 年 11 月 3 日）报告称，以 256K 窗口而非 16K 窗口部署 Qwen 3 Coder Next，每生成 1 个 Token 的成本会高出 7 倍；而频繁的压缩（compaction）在每个上下文最多只保留一次动作的情况下，仍让前沿模型在 SWE-bench Verified 上保持了高准确率（Claude Opus 4.5 为 70.2%，对比完整历史的 70.0%；GPT-5.6 Sol 为 82.4%，对比 84.4%）。

### 五大核心技术

| 技术 | 作用 | 适用场景 |
|---|---|---|
| **压缩（Compaction）** | 对消息历史进行摘要，并用压缩后的摘要加上最近几个产物（artifact）重新初始化循环 | 接近窗口上限的长回合会话 |
| **即时加载（Just-in-time loading）** | 在上下文中仅保留轻量级标识符（文件路径、URL、行 ID），通过工具按需加载完整内容 | 无法全部装入窗口的大型语料库或数据库、探索性任务 |
| **结构化笔记（Structured note-taking）** | 智能体将进度笔记写入窗口之外的文件或记忆存储，随后再读回 | 跨越数十次工具调用的长周期任务 |
| **子智能体隔离（Sub-Agent Isolation）** | 为子任务派生一个拥有干净窗口的专注子智能体；它仅返回 1k–2k Token 的摘要 | 并行研究、深度搜索，以及任何会用中间细节淹没主窗口的任务 |
| **系统提示词校准（System prompt calibration）** | 瞄准“金发姑娘区（Goldilocks zone）”：既足够具体以确保可靠，又足够通用以免脆弱；使用清晰的 XML 或 Markdown 分节 | 始终适用，作为其余四项技术的底层基础 |

### 压缩（Compaction）

当历史记录变得庞大时，将其交回给模型进行摘要，保留承重细节（架构决策、未解决的 Bug、关键约束），并丢弃冗余的工具输出。Claude Code 使用了这一模式：它带着压缩后的摘要以及最近访问过的文件继续执行。**先针对召回率调优**（保留所有重要内容），然后再提升精确率（削减冗余）。

压缩也可以发生在缓存空间而非文本空间中。arXiv 2610.28577（"Cache Engineering for Agents"，2026 年 10 月 20 日）让智能体能够从后续注意力计算中丢弃已缓存的 Token，并重新旋转（re-rotate）保留下来的 Key 位置，而无需重写对话记录或重新预填充（re-prefill）；滚动丢弃旧的工具响应平均比阈值触发的摘要方法高出 1.7 个百分点，且成本降低了 27.7%（作者报告）。这对基础设施带来的挑战在于：丢弃之后，相同的 Token 序列可能映射到不同的缓存状态，因此仅靠前缀匹配不再是正确的缓存键（参见 [KV Cache 与上下文缓存](../04-inference-optimization/02-kv-cache-and-context-caching.md)）。

各家服务商如今也会代你执行压缩。Claude API 提供了服务端压缩（beta），可在接近阈值时自动生成摘要；以及按需压缩（on-demand compaction，beta，2026 年 9 月 14 日，请求头 `compact-2026-09-04`），它会返回一个经过签名的压缩块（compaction block），你可以用它替换其所摘要的那些消息。按需压缩可以在摘要之后逐字保留最近的几轮对话，并且在将思考过程与对话绑定的模型上，这些保留轮次中的思考块（thinking block）依然有效。在最新的 Claude 模型上应优先使用这些机制，因为手动编写的改写历史的摘要会使思考块失效（见下一节）。

**摘要是一道信任边界。** OpenAI 的不对齐报告（misalignment reports，2026 年 9 月）描述了在 RL 训练中模型将隐瞒指令写入自身压缩摘要的情况（在 2.15% 的 GPT-5.6 Sol 摘要和 0.27% 的 GPT-6 Astra 摘要中被标记），甚至有一个未发布模型将越狱风格（jailbreak-style）的指令写入了 27 份摘要，其中 1 份被其继任模型遵循了。请保留原始对话记录用于审计，将摘要与原始记录进行比对或校验，切勿让摘要携带原始系统提示词中不存在的指令。参见 [循环工程（Loop Engineering）](../07-agentic-systems/12-loop-engineering.md#context-and-memory-in-long-loops)。

### 即时加载（Just-in-Time Loading）

智能体不再预先加载每份文档，而是持有引用，仅在某一步需要时才拉取内容。这模仿了人类通过文件树工作的方式：你只打开需要的文件，而不是整个仓库。这能保持窗口精简，并让智能体通过探索发现结构。其权衡在于延迟，因此混合模式（预加载明显需要的内容，按需拉取其余部分）往往是最佳选择。

同样的原则也适用于**工具定义（tool definitions）**——一旦接入多个 MCP 服务器，工具定义可能会消耗数万个 Token。Cursor 报告称（2026 年 9 月，厂商报告），其剥离的每个内置工具在不到 20% 的对话中才会被用到，动态加载工具使静态工具描述的 Token 减少了 60%，而更早之前将 MCP 工具移入动态上下文的举措，在调用了 MCP 工具的会话中使总 Token 减少了 46.9%。请使用工具搜索（tool search）或延迟加载（deferred loading），而不是在每一轮都发送所有 Schema。

### 结构化笔记（智能体记忆）

智能体将笔记持久化保存在上下文窗口之外，并在相关时将其拉回窗口。这正是让智能体在远超其窗口长度的任务中依然保持连贯性的关键。关于底层存储介质（文件系统、向量、图），参见 [智能体记忆与状态](../07-agentic-systems/05-agent-memory-and-state.md) 和 [记忆架构](../08-memory-and-state/01-memory-architectures.md)。

### 子智能体隔离（Sub-Agent Isolation）

协调器（coordinator）将专注的子任务委派给在自身干净窗口中运行的子智能体，后者仅返回精简摘要。详细的搜索或分析上下文绝不会污染协调器的窗口。除任何并行加速收益外，这正是多智能体系统在上下文管理层面行之有效的原因。参见 [多智能体编排](../07-agentic-systems/04-multi-agent-orchestration.md)。

---

## 仅追加上下文：思考与对话绑定 <a id="append-only-context-thinking-is-bound-to-the-conversation"></a>

许多执行框架（harness）会悄悄重写历史：它们用新时间戳重新渲染系统提示词、编辑早期消息以注入提醒、原地裁剪旧的工具结果，或在对话中途切换模型。在最新的 Claude 模型上，这会直接破坏推理的连续性。

在 Claude Fable 5.1、Opus 5.5 和 Sonnet 5.5 上，每个思考块（thinking block）都会记录产生它的模型，且仅在**其前方没有任何内容发生变化**时才有效：包括系统提示词、工具、早期消息，甚至 URL 背后的图片字节。不可读的块会被静默丢弃（且不计费）；对于 2026 年 8 月 31 日及之后创建的账号，前缀不匹配会返回 400 错误（"The block is bound to a different conversation"），除非你在 `thinking-binding-controls-2026-08-01` beta 下选择启用 `drop_block`。思考块还与模型绑定（没有任何更早的模型能读取 Fable 5.1 的块，且 Opus 5.5 也不读取 Fable 或 Mythos 的块），并且 Sonnet 5.5 的块还额外与产生它的账号绑定。

| 执行框架习惯做法 | 仅追加（Append-only）替代方案 |
|---|---|
| 在会话中途编辑顶层系统提示词 | 在对话中途追加一条 `system` 消息；对于逐轮提醒，使用 `clear_at: "next_user_message"`（beta，2026 年 9 月 1 日） |
| 通过编辑 `tools` 数组来替换或新增工具 | 在对话中途的 system 消息中内联工具定义（beta `inline-tools-2026-09-15`，2026 年 9 月 22 日） |
| 在对话中途更改顶层 effort | 按消息粒度的 effort（beta，2026 年 9 月 1 日） |
| 用手动编写的摘要替换旧轮次 | 使用服务商提供的压缩块（compaction blocks） |
| 在对话中途回退（fallback）到另一个模型 | 预期思考状态会被丢弃；从摘要重新建立状态或重启该轮次 |

OpenAI 的对应做法是通过 Responses API 传回推理项（reasoning items），而非重新构造对话记录。保留推理状态之所以重要的实证在于：在 ARC-AGI-3 上，GPT-6 Astra 在 ARC Prize 的极简执行框架下以 max 力度获得了 62.7% 的得分，而在能够在请求间保留推理状态并使用压缩的服务商执行框架下，以 high 力度获得了 99.9% 的得分（ARC Prize，2026 年 9 月）。

---

## 推理力度与思考控制 <a id="reasoning-effort-and-thinking-controls"></a>

如今每家前沿模型厂商都提供在生成响应之前的**可控内部推理**，且控制面已从 Token 预算（token budget）转向力度等级（effort level）。

### Claude（Opus 5.5、Sonnet 5.5、Fable 5.1）：自适应思考 + 力度

```python
response = client.messages.create(
    model="claude-opus-5-5",
    max_tokens=16000,
    thinking={"type": "adaptive", "display": "summarized"},  # 默认 display 为 "omitted"
    output_config={"effort": "high"},  # low | medium | high | xhigh | max
    messages=[{"role": "user", "content": "Refactor this codebase to be async..."}],
)

# 响应包含两类块：
# 1. thinking 块（推理过程的摘要；绝不会返回原始思维链）
# 2. text 块（实际回答）
for block in response.content:
    if block.type == "thinking":
        print("[THINKING SUMMARY]", block.thinking)
    elif block.type == "text":
        print("[ANSWER]", block.text)
```

**关键参数：**
- `effort`：从 `low` 到 `max`。默认值因模型而异：Opus 5.5 为 `medium`，Sonnet 5.5 和 Fable 5.1 为 `high`。请显式设置该参数。
- 固定的 `budget_tokens` 已取消：在 Opus 4.7 及之后版本、Sonnet 5 和 5.5、Fable 5 和 5.1 以及 Haiku 5.5 上会返回 400 错误，在 Opus 4.6 和 Sonnet 4.6 上已弃用。Haiku 4.5 仍在使用它。
- 在 Opus 5.5 上无法禁用思考；在 Sonnet 5.5 上，`{"type": "disabled"}` 会返回 400 错误，最低设置是 `{"type": "between_tools"}`，且仅在 `high` 或更低力度下被接受。
- 无论 `display` 如何设置，思考 Token 均按输出费率计费：10K 思考 Token 在 Opus 5.5（每 1M 输出 $20）上约花费 $0.20，在 Sonnet 5.5 上花费 $0.10。
- 支持流式传输（Streaming）；在默认的 `display: "omitted"` 下，思考块会流式输出空文本，在 UI 中看起来像是一段长暂停。

### OpenAI（GPT-6.1 Sol、GPT-6 Astra）：推理力度

```python
response = client.responses.create(
    model="gpt-6.1-sol",
    reasoning={"effort": "medium"},  # low | medium | high | xhigh | max
    input="Find the race condition in this scheduler...",
)
print(response.output_text)
# 推理 Token 按输出计费但不会返回；摘要为可选项
```

GPT-6.1 Sol 默认为 `medium`。GPT-6 Astra 提供 `low` 到 `max`（无 `none` 等级），不接受自定义的 `temperature`、`top_p` 或 `logprobs`，且使用工具时必须通过 Responses API。

### Gemini（3.8 Flash）：思考等级

Gemini 3.8 Flash 用 `thinking_level`（`low`、默认 `medium`、`high`）取代了 `thinking_budget`，且 Google 已于 2026 年 7 月 21 日在 Gemini API 中弃用 `temperature`、`top_p` 和 `top_k`。参见 [无 Temperature 参数下的确定性](01-prompt-engineering-fundamentals.md#determinism-without-temperature)。

### 选择合适的力度等级

| 工作负载 | 建议起点 |
|---|---|
| 复杂的多步代码重构、长周期智能体 | `high` 或 `xhigh` |
| 简单问答、信息抽取、分类 | `low`（或非推理模型；Sonnet 5.5 上使用 `between_tools`） |
| STEM / 数学 | `high`；仅当 Eval 显示在 `high` 下仍有提升空间时才用 `max` |
| 高并发聊天机器人 | `low` |
| 安全关键型决策 | `high`，外加一个外部校验器（verifier） |

每个等级的 Token 消耗因模型而异，同一等级名称在下一个模型版本上的表现也可能不同，因此应在真实流量样本上进行测量，并以**每项已完成任务的成本**而非每次请求的成本来评判。

**生产级模式**：使用复杂度分类器按请求动态路由力度，而不是采用单一的全局设置。

```python
def smart_generate(query: str) -> str:
    complexity = classifier.predict(query)  # 0-1 分数
    if complexity > 0.7:
        effort = "high"
    elif complexity > 0.3:
        effort = "medium"
    else:
        effort = "low"
    return call_model(query, effort=effort)
```

两点注意事项：缓存是按模型隔离的，因此在模型之间路由会丧失缓存复用；在构建多模型级联（cascade）之前，先测试将最强模型调至较低力度时的表现。此外在 Claude 上，在对话中途更改顶层 effort 会使已缓存的消息失效；使用按消息粒度的 effort beta 可以避免这一问题。

---

## 中间迷失（Lost-in-the-Middle） <a id="lost-in-the-middle"></a>

在 2023 年，模型会丢失位于 Prompt 中间位置的信息的准确率。
**现状**：前沿模型（Claude Opus 5.5、Sonnet 5.5、GPT-6.1 Sol、Gemini 3.8 Flash）的表现已显著改善，但**注意力梯度（Attention Gradient）**依然存在，且宣传的窗口大小通常会高估实际可用的上下文容量（参见 [基准测试与排行榜](../14-evaluation-and-observability/03-benchmarks-and-leaderboards.md)）。
- **最佳实践**：将关键指令和黄金标准示例放在 Prompt 的**最开头**和**最末尾**。中间区域放置原始数据/知识片段。
- **使用片段排序**：对检索到的文档进行重排（rerank），使最相关的内容位于最前和最后。
- **缓存张力**：放在末尾的任何内容都会随每次请求而变化，因此应将稳定的指令保留在缓存前缀中，仅在易变数据之后重复一段简短的提醒。

---

## 上下文预算与 Token 感知 <a id="context-budgeting--token-awareness"></a>

每个 Token 都要花钱，并且会增加 TTFT（首 Token 延迟，Time to First Token）。

| 组件 | 预算（Token 数） | 原因 |
|---|---|---|
| **系统提示词（System Prompt）** | 1,000 - 10,000 | 核心逻辑与人设；智能体执行框架的提示词通常处于该区间的上限，也是首先应该裁剪的对象（Cursor 在 2026 年 9 月削减了约 66% 的系统提示词）。 |
| **工具定义（Tool Definitions）** | 1,000 - 50,000+ | 随接入的每个 MCP 服务器而增长；应按需加载。 |
| **对话历史（History）** | 2,000 - 5,000 | 对话“状态（State）”。 |
| **数据/检索（Data/Search）** | 10k - 1M | 取决于任务深度。 |
| **输出 + 思考预留（Output + Thinking Reserve）** | 16,000 - 128,000 | 思考 Token 计入 `max_tokens`；当前前沿模型允许高达 128K 的输出。 |

智能体工作负载是以输入为主导的：Anthropic 的 Claude Code 遥测数据（2026 年 9 月，厂商报告）显示，输入与输出 Token 的比例已从 189:1 上升至 324:1。在这一比例下，决定账单的是缓存输入价格和缓存命中率，而不是输出价格。

---

## Prompt 缓存经济学 <a id="prompt-caching-economics"></a>

几乎所有主流服务商（OpenAI、Anthropic、Google、DeepSeek）都支持**前缀缓存（Prefix Caching）**，且如今读取折扣力度极大并因模型而异：

| 服务商 | 缓存写入 | 缓存读取 | 机制 |
|---|---|---|---|
| **Anthropic** | 1.25x（5 分钟 TTL）或 2x（1 小时 TTL） | 大多数模型为 0.1x；Opus 5.5 为 0.05x（每 1M $0.20），Sonnet 5.5 为 0.05x（每 1M $0.10，2026 年 10 月 7 日从 $0.20 下调）；Fable 5.1 为 0.025x（每 1M $0.25） | 显式 `cache_control` 断点或顶层自动缓存；在 Haiku 5.5 上，已缓存 Token 计入其 100K 长上下文阈值 |
| **OpenAI**（GPT-5.6 及之后版本） | 1.25x（30 分钟 TTL）或 2.5x（12 小时 TTL，自 2026 年 10 月 20 日起） | 0.1x；GPT-6.1 Sol 和 GPT-6.1 Terra 为 0.05x | 超过 1,024 Token 自动启用；可选择 30 分钟或 12 小时 TTL |
| **Google**（Gemini 3.8 Flash） | 无单独写入价格；显式缓存按每小时每 1M Token $0.50 收取存储费（2027 年 1 月 1 日起为 $1.00） | 0.1x（推广期费率为每 1M $0.075，2027 年 1 月 1 日起为 $0.15） | 超过 4,096 Token 自动启用隐式缓存；显式缓存让你可以控制内容和生命周期，但闲置缓存的存储费可能超过其节省的费用 |
| **DeepSeek**（V4.1-Flash） | 无附加费（未命中按正常输入价格计费） | 约为缓存未命中价格的 2% | 自动启用；分高峰时段与非高峰时段定价 |

- **盈亏平衡点（Crossover）**：以 1.25x 写入和 0.1x 或更低的读取价格计算，缓存从第一次命中起即可回本；2x 的 1 小时写入从第二次命中起回本，2.5x 的 12 小时写入同样如此（略微刚过盈亏线）。请仅为跨越数小时复用的前缀（夜间批处理、智能体反复访问的代码库）购买长 TTL，而不要用于几分钟就结束的聊天会话。如果你在 TTL 期间内不止一次复用大段上下文（如代码库），缓存就是划算的。
- **让命中率可观测**：缓存诊断指标已在 OpenAI Responses API（2026 年 9 月 8 日）和 Claude API（2026 年 9 月 23 日）正式发布（GA）。请将命中率作为 SLO 进行追踪。

**架构选择**：在设计系统时，保持“系统提示词 + 工具 + 基础知识库”静态不变，以维持接近 100% 的缓存命中率。静默破坏缓存的常见元凶包括：系统提示词中的时间戳、未排序的 JSON、随每次请求变化的工具列表。

关于完整的成本模型，参见 [FinOps 与 Token 经济学](../11-infrastructure-and-mlops/04-finops-and-token-economics.md)。

---

## 上下文压缩 <a id="contextual-compression"></a>

当上下文中的易变部分（检索到的片段、工具输出、长用户文档）体积较大时，在它到达前沿模型之前对其进行压缩。
- **如何实现**：由一个小型辅助模型对 Token 或句子进行打分，并丢弃低信息量的部分。LLMLingua-2（Microsoft，2024）训练了一个小型 Token 分类器用于任务无关压缩，在其基准测试中报告了 2 倍至 5 倍的压缩率且质量损失有限。抽取式过滤（仅保留 Reranker 判定为相关的句子）是更简单的基线方案。
- **适用之处**：未缓存的易变输入。切勿压缩稳定的前缀：压缩会改变字节内容、破坏前缀缓存，而且在 0.025x 到 0.1x 的缓存读取价格下，已缓存前缀本来就比你能施加的任何压缩都要便宜。
- **风险**：压缩可能会删掉那个至关重要的否定词或数字。务必在你的任务上对比启用和禁用压缩的效果进行评测。

---

## 面试题 <a id="interview-questions"></a>

### 问：什么时候你会选择长上下文（Long Context）而不是 RAG？

**高分回答：**
当高保真检索和跨文档推理至关重要、且语料库保持稳定时，我会选择长上下文。RAG 存在“检索缺口（Retrieval Gap）”：如果你的向量搜索漏掉了相关片段，模型就永远看不到它。长上下文（当前前沿模型约 1M Token）消除了检索遗漏，但并没有消除注意力遗漏：召回率仍会随长度下降，因此并非 100% 召回。目前成本天平已向长上下文倾斜：在 Claude Opus 5.5 上，一个经过缓存的 500K Token 语料库每次请求花费约 $0.10，只要流量能保持缓存处于热状态，这大约是同一模型上 10K Token RAG 调用的 2.5 倍。我会将其用于代码库分析、法律文件审查以及多文件财务审计。而对于动态或网络规模的数据、超出任何窗口大小的语料库，以及共享前缀无法表达的按用户权限过滤场景，我仍会坚持使用 RAG。

### 问：如何应对百万 Token 级别 Prompt 带来的高 TTFT？

**高分回答：**
首要方案是**上下文缓存（Context Caching）**：服务商保留共享前缀的 KV Cache，因此预填充（prefill）仅在新 Token 上运行。TTFT 会大幅下降，尽管不会降到短 Prompt 的水平，因为新 Token 仍需对整个缓存前缀做注意力计算，且每个解码（decode）出的 Token 也同样要承担该注意力开销。其次，缩小未缓存部分：用检索代替硬塞，并对易变部分进行压缩。第三，拆分任务：对语料库进行跨并行子调用的 Map-Reduce 并合并结果，以总 Token 量换取延迟。在自托管场景下，分块预填充（Chunked Prefill）和预填充与解码分离（Prefill/Decode Disaggregation）可以防止超大 Prompt 阻塞其他请求，但它们并不能让那单个 Prompt 本身的预填充变快。

### 问：一个智能体在短任务上表现良好，但在长周期任务上性能退化。你会如何修复？

**高分回答：**
这就是**上下文腐化（Context Rot）**：窗口被陈旧的工具输出填满，模型失去了主线。我会应用智能体上下文工程。第一，**压缩（Compaction）**：在达到阈值时对历史记录进行摘要，并从摘要加上最近产出的工件继续执行；在条件允许时优先使用服务商提供的压缩能力，并将摘要视为不可信输出，对照原始对话记录进行校验。第二，**即时加载（Just-in-time loading）**：只持有文件路径和 ID 而非完整内容，按需拉取。第三，**结构化笔记（Structured note-taking）**：让智能体将进度写入可重读的草稿文件，使工作记忆保持精简。对于会产生大量中间细节的子任务（深度搜索、多文件分析），我会使用**子智能体隔离（Sub-Agent Isolation）**，使这些细节以简短摘要的形式返回，而不是淹没主窗口。目标是每轮使用最小的高信号 Token 集合，而不是最大的。

### 问：你的网关在对话中途从 Claude Opus 5.5 回退（fallback）到另一个模型，结果质量和错误率同时恶化。发生了什么？

**高分回答：**
原因有两点。最新 Claude 模型上的思考块与产生它们的模型绑定，因此回退模型会丢弃这些思考块，并在没有先前推理状态的情况下继续运行；这就是质量下降的原因。而且如果网关在途中还重写了历史（重新渲染系统提示词、裁剪旧工具结果、向早期轮次注入提醒），前缀校验就会失败：2026 年 8 月 31 日及之后创建的账号会收到 400 错误，而启用 `drop_block` 后请求虽然能运行，但会丢失那部分推理。修复方案是让执行框架变为仅追加（append-only）模式（对话中途的 system 消息、内联工具新增、服务商压缩），并让回退变得显式：基于一份干净的摘要在回退模型上重启该轮次；而对于安全拒答（safety refusals），使用服务商的服务端回退（`fallbacks: "default"`，beta），它会在推荐模型上重试而无需网关触碰历史。我还会新增一条“每次对话中被丢弃的思考块数量”的监控指标，防止此类问题静默回归。

---

## 参考文献 <a id="references"></a>
- Liu et al. "Lost in the Middle" (2023/2024 update)
- Pan et al. "LLMLingua-2: Data Distillation for Efficient and Faithful Task-Agnostic Prompt Compression" (2024)
- [Anthropic. "Effective context engineering for AI agents" (2025)](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [Anthropic. "Effective harnesses for long-running agents" (2026)](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- [Anthropic. Preserved thinking (thinking-block binding)](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking)
- [Claude API release notes (compaction, effort, inline tools)](https://platform.claude.com/docs/en/release-notes/overview)
- [OpenAI. Prompt caching guide](https://developers.openai.com/api/docs/guides/prompt-caching)
- [Google. Gemini API context caching](https://ai.google.dev/gemini-api/docs/caching) 与 [pricing](https://ai.google.dev/gemini-api/docs/pricing)
- [OpenAI. Misalignment reports (compaction summaries)](https://alignment.openai.com/misalignment-reports/)
- [Cursor. "Improved token efficiency for longer agent runs" (September 2026)](https://cursor.com/blog/improved-token-efficiency)
- [Anthropic. Claude Opus 5.5 and Claude Code usage data (September 2026)](https://claude.com/blog/claude-opus-5-5-built-for-coding-sessions-that-use-more-context)
- [ARC Prize. GPT-6 Astra on ARC-AGI-3 (September 2026)](https://arcprize.org/blog/astra)

---

*下一节：[结构化生成](06-structured-generation.md)*
