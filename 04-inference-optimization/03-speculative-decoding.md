# 投机解码（Speculative Decoding）

投机解码（Speculative Decoding）如今已是一项标准技术，它允许大语言模型（LLM）在单次前向传播中生成多个 Token，从而有效打破顺序解码中的显存带宽瓶颈。到了 2026 年，它越来越多地作为模型发布方随检查点（checkpoint）一同交付的内置能力，而不再只是一个可选的服务端优化技巧。

## 目录

- [核心概念](#the-core-concept)
- [草稿-验证范式](#draft-verify-paradigm)
- [2026 年的草稿器：多头预测、MTP、扩散模型与 DSpark](#drafters-in-2026-heads-mtp-diffusion-dspark)
- [前瞻解码、N-gram 与后缀解码](#lookahead-n-gram-and-suffix-decoding)
- [负载感知投机（自适应验证）](#load-aware-speculation-adaptive-verification)
- [面试问题](#interview-questions)
- [参考资料](#references)

---

## 核心概念 <a id="the-core-concept"></a>

LLM 解码受限于显存带宽（memory-bound）：加载 140GB 的权重（70B 模型）只为生成单个 2 字节的 Token 是极其低效的。
**投机解码**利用更廉价的方法“猜测”接下来的 $N$ 个 Token，并由大模型通过单次并行的“Prefill 风格（Prefill-style）”前向传播对它们进行一次性验证。

---

## 草稿-验证范式 <a id="draft-verify-paradigm"></a>

1. **草稿生成（Drafting）**：一个低成本的草稿器（drafter，可以是小模型、目标模型上的额外预测头，或内置绑定的模块）提出 $K$ 个候选 Token。
2. **验证（Verification）**：庞大的“目标模型（Target Model）”一次性并行处理全部 $K$ 个 Token。
3. **接受（Acceptance）**：利用目标模型输出的 Logits 来决定接受或拒绝候选 Token。如果第 $i$ 个 Token 被拒绝，其后的所有 Token 都会被丢弃。

以下是经典独立草稿模型方案的示例数据：

| 模型 | 规模 | 速度 | 单 Token 延迟 |
|---|---|---|---|
| **草稿模型（Draft）** | 1B | 快 | 5ms |
| **目标模型（Target）** | 70B | 慢 | 50ms |
| **投机解码（Speculative）** | - | **快** | **15ms - 25ms** |

**最终效果**：在低并发下实现 2 倍至 3 倍的端到端墙钟时间（wall-clock time）加速，且**输出质量零损失**。这种无损保证是严格的：采用标准投机采样（speculative sampling）时，输出分布可严格证明与目标模型完全一致；采用贪心解码（greedy decoding）时，输出更是逐 Token 完全相同。真正会变化的是加速比，这取决于**接受长度（acceptance length）**（即每次验证步骤中被接受的 Token 数量）。

上述严格保证仅适用于标准验证策略。如今的推理引擎也开始提供可选的有损策略（lossy policies，例如 vLLM v0.33.0 于 2026 年 11 月新增了 FLy，据报告在 MI355X 和 B300 上可带来 1.04 倍至 1.31 倍的解码吞吐量提升），这类策略会牺牲输出完全一致性以换取速度。因此，请将任何非默认的验证策略视为一次模型变更，并重新运行评测（Eval）。

---

## 2026 年的草稿器：多头预测、MTP、扩散模型与 DSpark <a id="drafters-in-2026-heads-mtp-diffusion-dspark"></a>

业界已经从独立训练的草稿模型（会增加显存占用、引入第二套 KV Cache，并带来 Tokenizer 匹配难题）转向与目标模型深度绑定的草稿器。Medusa 预测头开启了这一演进方向。后来 vLLM 先是停止了对它们的文档维护，随后在 v0.33.0（2026 年 11 月 2 日）中彻底移除了 Medusa 和 MLP 投机器（MLP speculator），并由下述方法取而代之。升级后，仍然配置 `"method":"medusa"` 的配置文件将会报错失败，因此请将其迁移至 EAGLE-3 或模型自身的 MTP 模块。

| 方法 | 草稿生成方式 | 备注 |
|---|---|---|
| **EAGLE-3** | 由目标模型多个层提取的隐藏特征驱动的轻量级预测头 | 论文报告最高可达 6.5 倍加速，在 SGLang 中 batch 为 64 时吞吐提升 1.38 倍；对于没有原生 MTP 的开源模型，它是常见的默认选择 |
| **原生 MTP（Native MTP）** | 随模型一同训练的多 Token 预测头（Multi-token-prediction heads，自 DeepSeek-V3 起采用） | 由 MiMo-V2.6 和 Qwen3.8-Flash-Next（内置一个 4B MTP 模块）出厂自带 |
| **DFlash / DFlash 2** | 一种小型块扩散模型（block-diffusion model），可并行提出整块草稿 Token | DFlash 2（Inco AI，2026 年 8 月 18 日）报告在 Qwen3.8-27B 上实现 2.7 倍至 3.4 倍吞吐量（厂商公布数据）；已于 8 月 19 日至 27 日期间合并入 SGLang、vLLM 和 llama.cpp |
| **DSpark** | DeepSeek 的投机模块，随检查点一同内置发布 | DeepSeek 将该模块直接内置于其检查点中：首批为 V4-Flash-DSpark 和 V4-Pro-DSpark（6 月 27 日，MIT 协议），随后是 V4-Flash-0731、V4-Pro-0813 以及 V4.1-Flash（9 月 10 日，含 10 月 17 日构建版本），均采用 MIT 协议；针对 Kimi K3（RadixArk）和 MiniMax-M3（NVIDIA）也有对应的 DSpark 草稿器，而其他发布方也为 Nemotron 3.5（NVIDIA）和 LFM2.5（Liquid）提供了各自内置的草稿器 |
| **独立草稿模型（Separate draft model）** | 来自同一模型家族的更小模型 | 当上述方案均不可用时仍有价值；PARD（并行草稿）变体可降低草稿生成延迟 |

这对系统设计带来了两项直接影响：
- **私有化部署（Self-host）的资源与性能估算应默认开启发布方自带的草稿器。** 在 vLLM 上启用 DSpark 只需一个参数：`--speculative-config '{"method":"dspark","num_speculative_tokens":7}'`。RadixArk 的 2.25B Kimi-K3-DSpark 草稿模型报告在 GSM8K 和 HumanEval 上的接受长度约为 5.4 到 5.5，这意味着很大比例的解码步都能一次产出多个 Token。
- **评测一致性（Eval parity）必须覆盖投机解码路径。** 理论上投机解码应当保持输出等价，但算子内核（kernels）、采样配置以及引擎 Bug 却未必如此。请按照生产环境的实际运行方式，在开启投机解码的情况下运行评测。行业基准测试也已跟进这一变化：MLPerf Inference v6.1 已允许在 gpt-oss-120b 交互式（Interactive）场景中使用投机解码。

---

## 前瞻解码、N-gram 与后缀解码 <a id="lookahead-n-gram-and-suffix-decoding"></a>

无模型（Model-free）替代方案会从系统已经见过的文本中寻找候选续写内容：前瞻解码（lookahead decoding）利用模型自身近期生成的 n-gram；而 n-gram（提示词查找 / prompt lookup）与后缀解码（suffix decoding）则会与 Prompt 及先前的输出进行匹配。
- **最适用场景**：结构化数据、代码编辑、直接引用上下文的 RAG 回答，以及高度重复的技术文档编写。它们在未命中时几乎没有任何额外开销，这使其成为频繁重写文件的 Agent 循环（agent loops）的理想默认选择。

---

## 负载感知投机（自适应验证） <a id="load-aware-speculation-adaptive-verification"></a>

针对投机解码的经典质疑是：投机解码消耗的是空闲算力，而在高并发批处理（high batch）下并没有空闲算力，因此固定的草稿长度 $K$ 会损害吞吐量。2026 年的答案是：按请求粒度的、负载感知的验证预算（per-request, load-aware verification budgets）。

**vLLM 自适应验证（adaptive verification）**（于 2026 年 8 月 14 日面向 DSpark 引入）会按存活概率（survival probability，即草稿器在各个位置上置信度的连乘积）对每一个 `(request, position)` 草稿槽位进行评分，并仅验证全局前 $B$ 个（top-B）槽位，其中 $B$ 由启动时剖析得到的步长成本模型（step-cost model）决定。实测数据解释了为何固定长度 $K$ 会浪费算力：在 DeepSeek-V4-Pro-0813 上，7-token 草稿的第一个 Token 存活率超过 70%，而最后一个则低于 10%。借助自适应验证，vLLM 报告称投机解码在并发数高达 256 时依然能够保持正向收益，同时在低并发下保留了长草稿带来的加速优势（厂商公布数据）。

需要了解的约束条件：
- 在最初发布时，它仅支持 DSpark，要求开启完整 CUDA 图（full CUDA graphs），且不支持 LoRA 或流水线并行（pipeline parallelism）。
- v0.29.0 在响应中新增了单请求粒度的接受率统计指标（`--per-request-spec-decode-metrics`），建议按租户（tenant）和 Prompt 类型记录这些日志。
- v0.30.0 在 Model Runner V2 下通过在线接受率估计器（online acceptance estimator），将该能力扩展到了所有基于草稿模型的投机器（MTP、EAGLE-3、DFlash），前提是目标模型的注意力后端支持可变长度验证。

硬件层面也在沿同样的思路演进：NVIDIA 在其支持的推理服务模式中列出了将 Groq 3 LPX 机架作为外部投机草稿器与 Vera Rubin GPU 协同运行的方案。

---

## 面试问题 <a id="interview-questions"></a>

### 问：为什么投机解码在高温度（high-temperature）的创意写作场景下效果不好？

**参考高分回答：**
投机解码依赖于“草稿模型”能够准确预测“目标模型”会生成什么内容。在高温度的创意写作中，概率分布会变得更“平坦”，模型被鼓励去采样原本概率较低的 Token。这会导致**接受率（Acceptance Rate）**大幅下降（草稿模型的猜测频繁被拒绝）。虽然被拒绝永远不会影响输出正确性——因为验证步依然能产出一个经过修正的 Token——但在接受率极低时，系统不仅退化为近似顺序解码，还要额外承担草稿器的延迟以及被浪费的验证计算开销，最终整体速度反而比关闭投机解码更慢。

### 问：草稿预测头（Medusa、EAGLE-3、原生 MTP）与独立草稿模型有什么区别？

**参考高分回答：**
独立草稿模型会占用额外的显存（VRAM），需要维护自己独立的 KV Cache，必须与目标模型共享同一个 Tokenizer，并且在目标模型更新时容易出现分布漂移和版本不同步。相比之下，草稿预测头直接附着在目标模型之上：Medusa 通过添加多个预测头，分别基于最终隐藏状态预测固定偏移位置的 Token；EAGLE-3 则在目标模型多个层的隐藏特征上运行一个轻量预测头（接受率高于 Medusa）；而原生 MTP 头是随模型本身一同训练的，因此最贴合目标模型的输出分布。它们全部复用目标模型的前向传播和 KV 状态，从而消除了第二个模型带来的开销。到了 2026 年，二者在工程实践中的关键差异在于归属与交付方式：DeepSeek、Xiaomi 和 Qwen 等发布方已直接将草稿器内置在检查点中，因此默认选型原则应当是“优先使用内置的 MTP 或 DSpark 模块，其次回退到 EAGLE-3 或扩散式草稿器，只有在两者都不存在时才自行训练独立草稿模型”。

### 问：“投机解码在大批量（large batch）下会降低吞吐量，所以在生产环境中应该关闭它。”你同意这种说法吗？

**参考高分回答：**
对于固定长度的静态草稿而言，这种说法过去是对的：在高并发下 GPU 已经处于计算饱和状态，此时为每个请求验证 7 个投机 Token，绝大多数算力都会浪费在最终被拒绝的 Token 上，因为接受率会随着位置后移而急剧下降。但目前的解决方案是让验证预算具备负载感知能力，而不是直接关掉投机解码。vLLM 的自适应验证会根据存活概率为每个草稿位置打分，并在单步预算内仅验证全局最优的槽位；这样在低负载时请求可以获得长草稿加速，而在高负载时只检查高置信度的靠前位置——vLLM 报告称在并发度达到 256 时仍能带来净收益。在引擎支持的情况下我会开启该特性，同时记录每个请求的接受率指标，并核查特性之间的兼容性限制（例如初版不支持 LoRA 或流水线并行）。至于高温度生成等接受率极低的负载，我仍然会按路由（per route）单独关闭它。

---

## 参考资料 <a id="references"></a>
- Leviathan et al. "Fast Inference from Transformers via Speculative Decoding" (2023); Chen et al. "Accelerating Large Language Model Decoding with Speculative Sampling" (2023)
- Cai et al. "Medusa: Simple LLM Acceleration via Multiple Decoding Heads" (2024)
- Li et al. "EAGLE-3: Scaling up Inference Acceleration of Large Language Models via Training-Time Test" arXiv:2503.01840 (2025)
- DeepSeek-AI. "DeepSeek-V3 Technical Report" (multi-token prediction) arXiv:2412.19437
- "DFlash" (block-diffusion drafter) arXiv:2602.06036; DeepSeek, "DSpark" arXiv:2607.05147
- Fu et al. "Lookahead Decoding" (2024)
- vLLM Blog. ["DSpark and adaptive verification"](https://vllm.ai/blog/2026-08-14-dspark-adaptive-verification) (2026)

---

*下一节：[批处理策略（Batching Strategies）](04-batching-strategies.md)*
