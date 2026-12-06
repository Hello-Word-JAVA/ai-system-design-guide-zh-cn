# 短期上下文管理

短期上下文（L1 记忆）是推理发生的高速交互界面。对其进行良好管理已不再只是维护“消息列表”，而是关乎 **KV Cache 优化（KV Cache Optimization）**、**动态上下文分配（Dynamic Context Allocation）**，以及将对话维持在服务商能够缓存、模型能够持续推理的形态。

## 目录

- [上下文生命周期](#the-context-lifecycle)
- [KV Cache 分块与 PagedAttention](#kv-cache-tiling)
- [前缀缓存（系统 Prompt 保留）](#prefix-caching)
- [滑动窗口 vs. 摘要压缩](#sliding-windows-vs-summarization)
- [上下文压缩（选择性丢弃）](#contextual-compression)
- [面试真题](#interview-questions)
- [参考资料](#references)

---

## 上下文生命周期 <a id="the-context-lifecycle"></a>

上下文会经历三个阶段：
1. **摄入（Intake）**：用户查询 + 最近对话历史 + 系统指令。
2. **处理（Processing）**：GPU 为新增的 Token 计算 KV Cache。
3. **驱逐（Eviction）**：一旦达到上限，移除旧 Token 以为新 Token 腾出空间。

在托管 API 上，你无法直接控制驱逐机制，但可以控制发送的内容。在最新的 Claude 模型上这存在一个约束：不能修改早期轮次，否则其后的思考块（Thinking Blocks）会失效。在这种情况下，驱逐是通过服务商侧的压缩（Compaction）或上下文编辑（Context Editing）来完成的，而不是通过重写消息列表（参见[上下文工程](../05-prompting-and-context/05-context-engineering.md#append-only-context-thinking-is-bound-to-the-conversation)）。

---

## KV Cache 分块（Tiling） <a id="kv-cache-tiling"></a>

现代推理引擎（vLLM、SGLang、TensorRT-LLM）使用 **PagedAttention** 或等效的基于块的分配器。
- **核心思想**：不再为上下文分配连续的 GPU 显存块，而是将显存拆分为多个**块（Blocks）**（即内存页）。
- **效率**：vLLM 论文实测显示，早期服务系统因碎片化和过度预留浪费了 60%-80% 的 KV Cache 显存；分页机制将浪费降至 4% 以下，从而能在相同硬件上支持显著更大的批处理规模（Batch Size）和更长的上下文窗口。
- **分层存储（Tiers）**：如今 KV Cache 会从 GPU HBM 溢出到主机 DRAM，再进一步溢出到本地磁盘、对象存储或对等节点（vLLM 在 v0.28.0 中增加了磁盘层；SGLang 的 HiCache 横跨 GPU、CPU 与存储），因此长会话的前缀即使从 GPU 中被驱逐也能得以保留。参见 [PagedAttention](../04-inference-optimization/05-paged-attention.md) 与 [KV Cache 与上下文缓存](../04-inference-optimization/02-kv-cache-and-context-caching.md)。

---

## 前缀缓存（Prefix Caching） <a id="prefix-caching"></a>

这是任何生产级 LLM 技术栈追求**延迟优化的终极圣杯**。
- **痛点**：每当智能体调用 LLM 时，都会发送相同的 2,000 个 Token 的系统 Prompt + 50 个工具模式（Tool Schemas）。这会造成巨大的算力浪费。
- **解决方案**：**持久化前缀缓存（Persistent Prefix Caching）**。服务端将 Prompt 中“静态”部分（即前缀）的 KV Cache 保存在内存中。
- **效果**：你只需为消息中*新增*部分支付全额计算费用（并等待其计算耗时）。如今托管服务的缓存读取成本约为输入价格的 0.02x 至 0.25x，具体取决于模型（多数模型为 0.1x）。
- **多租户注意事项（自托管）**：共享前缀缓存会构成时序侧信道（Timing Side Channel），因为缓存命中时的响应速度明显更快。vLLM 的控制手段是为每个请求设置 `cache_salt`，使缓存条目仅在同一租户内共享；只要 Prompt 包含私有数据，就务必设置该参数。该盐值（Salt）必须贯穿所有代码路径：vLLM v0.30.0 修复了 GHSA-935w-9g4m-p28p 漏洞，此前某条 Responses API 路径上的工具续接轮次丢弃了 `cache_salt`，从而重新暴露了跨租户探测风险（Cross-Tenant Oracle）。当前的安全基线版本为 v0.32.0（2026 年 10 月 18 日发布），该版本还修复了 CVE-2026-115912 与 CVE-2026-115915，因此请运行该版本或更高版本。

---

## 滑动窗口 vs. 摘要压缩 <a id="sliding-windows-vs-summarization"></a>

| 方法 | 机制 | 优点 | 缺点 |
|------|------|------|------|
| **滑动窗口（Sliding Window）** | 原封不动保留最近 N 个 Token。 | 近期上下文保真度高。 | “多莉效应”（遗忘开头信息）。 |
| **摘要压缩（Summarization）** | 将早期轮次压缩为文本摘要。 | 保留“关键事实”。 | 丢失细节与格式信息。 |
| **混合方案（Hybrid）** | 保留最近 10 轮 + 1 份摘要。 | 兼顾两者优势。 | 复杂度略高。 |
| **服务商压缩（Provider Compaction）** | API 将早期轮次总结并返回一个压缩块供后续回传（Claude API，Beta 版；按需模式于 2026 年 9 月 14 日上线）。 | 保持前缀缓存与思考块规则完整有效。 | 对保留内容的控制力较弱；摘要属于信任边界，因此仍需保存原始对话记录。 |

---

## 上下文压缩（Contextual Compression） <a id="contextual-compression"></a>

当前前沿技术栈支持多种形式的**选择性丢弃（Selective Dropping）**：
- **清理过期工具结果**：服务商侧的上下文编辑（例如 Anthropic 的 `clear_tool_uses` 策略）会在服务端移除旧的工具输出与思考块，而无需你从消息列表中手动删除它们。
- **卸载大体积输出**：将包含 20K Token 的检索结果持久化到文件中，并在上下文中仅保留一行引用。
- **Token 剪枝（Token Pruning）**：使用更小的模型（如 LLMLingua-2 风格）在长检索文档或用户消息送达“推理（Reasoning）”模型之前先进行压缩。该技术仅应用于易变的、未缓存的内容。

---

## 面试真题 <a id="interview-questions"></a>

### Q: “模型上下文窗口（Model Context Window）”与“应用上下文窗口（Application Context Window）”有什么区别？

**高分回答：**
**模型上下文窗口**是由模型架构决定的硬性上限（例如 GPT-4o 为 128K，GPT-6.1 Sol 为 1.05M）。**应用上下文窗口**则是由工程师设置的运行配置（例如限制为 64K），用于管理**延迟与成本**。在生产环境中，我们很少在每一轮都用满整个模型窗口，因为注意力计算开销会随上下文长度增加而上升，导致生成变慢，而且生成质量在远未达到上限之前就会开始退化（上下文腐化，Context Rot）。我们会预留一个**缓冲区（Buffer Zone）**为模型回复留出空间；在推理模型上，该空间还必须包含思考 Token（Thinking Tokens），因为它们也会计入 `max_tokens`。

### Q: “前缀缓存（Prefix Caching）”如何改变你设计系统 Prompt 的方式？

**高分回答：**
它迫使我将**静态内容前置**、**动态内容后置**。早期的 LLM 模式常常把用户名或日期放在最顶部，这会直接破坏前缀缓存。我会把“不可变规则（Immutable Rules）”和“工具模式（Tool Schemas）”放在开头，而把每轮都会变化的“用户上下文（User Context）”放在末尾。这能确保前 5,000 个 Token 在所有用户间完全一致，从而最大化推理服务器上的缓存命中率。当工具或指令必须在会话中途变更时，我会采用追加方式（例如插入会话中段系统消息，或在 Claude 上采用内联工具追加）而非修改前缀；并且鉴于 OpenAI 和 Anthropic 如今都公开了缓存诊断指标，我还会将缓存命中率作为 SLO 进行持续追踪。

---

## 参考资料 <a id="references"></a>
- Kwon 等人，《Efficient Memory Management for Large Language Model Serving with PagedAttention》（SOSP 2023）
- Zheng 等人，《SGLang: Efficient Execution of Structured Language Model Programs》（RadixAttention，2024）
- NVIDIA，《Optimizing Inference with TensorRT-LLM》（2025）
- Anthropic，《Prompt Caching: Scale while reducing costs》（2024/2025）
- [Claude API 发布说明（压缩与上下文编辑）](https://platform.claude.com/docs/en/release-notes/overview)

---

*下一篇：[长期记忆](03-long-term-memory.md)*
