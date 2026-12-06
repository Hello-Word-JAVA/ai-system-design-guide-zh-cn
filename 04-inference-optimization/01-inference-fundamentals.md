# 推理基础

推理（Inference）是指利用训练好的模型生成预测结果的过程。为了应对 Hopper（H100/H200）、Blackwell（B200/B300）以及如今的 Vera Rubin 级别硬件（NVIDIA 已于 2026 年 5 月将其投入全面量产）上的重推理（reasoning-heavy）与智能体（agentic）工作负载，推理优化的重心已经从“单纯提速”转向“架构级效率”。

## 目录

- [推理的两个阶段](#the-two-phases-of-inference)
- [瓶颈：计算受限 vs. 内存受限](#bottlenecks-compute-bound-vs-memory-bound)
- [性能指标：TTFT、TPOT 与 Goodput](#performance-metrics)
- [硬件赋能的优化（FP8 与 FP4）](#hardware-enabled-optimizations-fp8-and-fp4)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## 推理的两个阶段 <a id="the-two-phases-of-inference"></a>

LLM 推理并非单一操作，而是由两个截然不同的计算阶段组成。

### 1. 预填充阶段（Prefill Phase，Prompt 处理）
模型在单次前向传播中处理完整的输入 Prompt。
- **计算特征**：高度并行的矩阵乘法。
- **瓶颈**：**计算受限（Compute-bound）**（受限于 GPU TFLOPS）。
- **时间复杂度**：线性层为 $O(N)$，完整注意力机制为 $O(N^2)$，其中 $N$ 为输入长度（但可高度并行化）。

### 2. 解码阶段（Decode Phase，Token 生成）
模型逐个生成 Token，其中每个 Token 都依赖于此前已生成的 Token。
- **计算特征**：矩阵-向量运算：每一步都必须从显存中读取一次全部模型权重（以及该序列的 KV Cache），才能为每个序列生成一个 Token。
- **瓶颈**：**内存受限（Memory-bound）**（受限于内存带宽）。
- **时间复杂度**：$O(M)$，其中 $M$ 为输出长度（串行执行）。

2026 年的部分模型架构特意为这两个阶段设计了不同的算力预算：DeepSeek V4.1-Flash 在预填充阶段每个 Token 约激活 8B 参数，而在解码阶段则激活 16B 参数。这打破了以往“激活参数量 × Token 数”的常规成本计算公式，也进一步说明了为什么需要分别规划预填充与解码阶段的算力容量。

---

## 瓶颈：计算受限 vs. 内存受限 <a id="bottlenecks-compute-bound-vs-memory-bound"></a>

理解系统的瓶颈所在，是选择正确优化手段的关键。

| 阶段 | 瓶颈 | 原因 | 主要优化手段 |
|-------|------------|------|----------------------|
| **Prefill** | 计算（FLOPs） | 并行处理会打满 GPU 的算术运算单元。 | FlashAttention、FP8/FP4 精度、前缀缓存（Prefix Caching）。 |
| **Decode** | 内存带宽 | *每生成一个 Token*都必须从 HBM 中加载权重。 | 量化（4-bit）、GQA/MLA、批处理（Batching）、投机解码（Speculative Decoding）。 |

**内存墙（Memory Wall）洞察**
内存带宽的增长速度远不及计算能力。一颗 H100 提供约 1 PFLOPS 的稠密 BF16 算力与 3.35 TB/s 的 HBM3 带宽，算力带宽比约为每字节 300 FLOPs。根据 NVIDIA 公布的机柜规格（72 颗 GPU 共计 3,600 PFLOPS NVFP4 算力，每颗 GPU 配备 19.2 TB/s 的 HBM4 带宽），单颗 Vera Rubin GPU 提供约 50 PFLOPS 的 NVFP4 算力与 19.2 TB/s 带宽，算力带宽比高达每字节约 2,600 FLOPs。解码步需要极大的批大小（Batch Size）或投机生成的 Token 才能吃满如此庞大的算力，这使得解码阶段成为生产环境优化的首要目标，也让当前处于供不应求状态的 HBM 容量（据 The Register 报道，Micron 预计直到 2028 年 HBM 需求都将持续高于供应）成为容量规划的核心输入指标。

---

## 性能指标 <a id="performance-metrics"></a>

| 指标 | 全称 | 目标 | 重要性 |
|--------|-----------|------|------------|
| **TTFT** | Time To First Token（首 Token 延迟） | < 200ms | 用户感知到的响应速度。 |
| **TPOT / ITL** | Time Per Output Token / Inter-Token Latency（每输出 Token 耗时 / Token 间延迟） | < 30ms | 阅读速度与对话流畅度。 |
| **吞吐量（Throughput）** | Tokens/Second (Agg)（总 Token/秒） | 最大化 | 决定单次查询的成本。 |
| **有效吞吐量（Goodput）** | **同时**满足 TTFT 与 ITL SLO 的每秒请求数 | 最大化 | 在满足 SLO 前提下你真正能够对外售卖的服务能力。 |
| **延迟（Latency）** | End-to-End Time（端到端时间） | < 2.0s | Agent 单轮执行的总周转耗时。 |

### 在帕累托曲线（Pareto Curve）上衡量，而非仅看 Batch 1

吞吐量与单用户生成速度之间通过批大小（Batch Size）相互权衡，因此任何单一数值都会掩盖实际的工作点（Operating Point）。厂商宣传的“每秒 Token 数”头条数据通常是 Batch 1 下的极限速度，客户在实际负载下几乎不可能跑在这个状态。评估系统时，应当基于你的业务流量特征，在你的 SLO 约束下对比**吞吐量-交互性曲线（throughput-versus-interactivity curve）**。

工作点选择的影响究竟有多大：SemiAnalysis 的 InferenceX AgentX 场景（智能体、多轮对话、高前缀复用率）报告显示，在自有硬件成本（ownership-cost）假设下，当单用户速度为 170 tok/s 时，Vera Rubin NVL72 在 DeepSeek V4 Pro 上的单位 TCO 吞吐量约为 GB300 的 **67 倍**；但在更贴近现实的 80 tok/s P90、3 年期租赁定价模型下，其总 Token 产出仅比 GB300 NVL72 **高出 62%**。同一套硬件、同一个模型，仅因工作点与成本模型的不同，对外宣传的倍率就差了 40 倍。第三方独立评测进一步缩小了这一差距：Artificial Analysis 的 AA-AgentPerf（2026 年 10 月 15 日）实测发现，视具体模型而定，Rubin 的每兆瓦峰值吞吐量仅为 GB300 的 **1.14 倍至 1.45 倍**，仅在极高的单用户速度区间才有更大领先优势。在有人测出完整曲线之前，请将任何厂商或分析机构给出的夸张倍数仅仅视为曲线上的某一个点。MLPerf Inference v6.1（2026 年 9 月）也正是基于同样的原因，新增了智能体与端到端 RAG 测试基准。

---

## 硬件赋能的优化（FP8 与 FP4） <a id="hardware-enabled-optimizations-fp8-and-fp4"></a>

**FP8（8 位浮点数）** 从 Hopper 架构开始获得原生支持，至今仍是模型权重、尤其是 KV Cache 的稳妥默认选择。

- **收益**：相比 FP16/BF16 可获得最高 2 倍的峰值张量吞吐量，且经过校准后精度损失通常极小（<1%）。
- **原理**：FP8 E4M3 将更多比特分配给指数范围而非尾数精度，因此它比 INT8 能更好地覆盖 LLM 激活值的动态范围，所需的校准流程也更简单。

**FP4（NVIDIA Blackwell 与 Rubin 上的 NVFP4，AMD 与 Blackwell 上的 MXFP4）** 是 2026 年最受瞩目的线上推理精度方案：即 FP4 权重搭配 FP8 KV Cache。NVIDIA 对 Vera Rubin NVL72 的标称算力达到每机柜 3,600 PFLOPS NVFP4，MLPerf Inference v6.1 的各家提交结果也普遍从 FP8 转向了 FP4。

**架构师级细节（Principal-level Nuance）**：精度选择如今本质上是算子内核（Kernel）与硬件的联合决策，而不仅仅是比特位宽的决策。NVIDIA 自家的 Nemotron 3.5 Lightning Dynamo 方案实测显示，在使用 Marlin 内核时 BF16 反而比 NVFP4 快 80%，使用 CuTeDSL 内核时也快 12%。推理服务框架通过分块（per-block）与张量级（per-tensor）动态缩放来防止异常值（outliers）破坏模型精度，但 FP4 最终是否更快，完全取决于你实际运行的推理引擎版本与内核后端。详见[量化深度解析](../03-training-and-adaptation/07-quantization-deep-dive.md)。

---

## 面试题 <a id="interview-questions"></a>

### 问：为什么 LLM 生成比分类任务更慢？

**参考高分回答：**
分类属于“仅预填充（Prefill-only）”任务；它在单次并行前向传播中处理全部输入并产生单一输出结果，能够充分吃满计算单元（Compute-optimal）。然而，LLM 生成是**自回归（Auto-regressive）**的。每个新 Token 都依赖前序 Token，这迫使推理进入串行的“解码（Decode）”循环。由于该循环中的每一步都是内存受限的（为了给每个序列生成一个 Token，必须读取数 GB 的权重与 KV Cache），系统绝大多数时间都花在等待内存传输上，而非执行数学计算。

### 问：如何分别优化 TTFT 与 TPOT？

**参考高分回答：**
要优化 **TTFT**，必须优化预填充阶段：采用 FlashAttention-3、提升计算并行度（张量并行，Tensor Parallelism），或者使用前缀缓存（Prefix Caching）直接跳过常见 Prompt 的预填充计算。
要优化 **TPOT**，必须优化解码阶段的内存带宽瓶颈：采用量化（如 4-bit 权重）减少从显存（VRAM）搬运的数据量，使用分组查询注意力（Grouped Query Attention, GQA）压缩 KV Cache 体积，或者使用投机解码（Speculative Decoding）在单次权重读取中同时生成多个 Token。

### 问：某厂商宣传其加速卡性能达到“每秒 3,000 个 Token”，你会如何评估这一指标？

**参考高分回答：**
我会先追问这个数字对应的是性能曲线上的哪一个点。Batch 1 下的单用户峰值速度几乎无法反映真实成本，因为服务成本取决于在产品所需的交互速度下所能达到的聚合吞吐量。因此，我会要求厂商提供——或亲自实测——在我们的目标模型、目标上下文长度以及目标前缀复用模式（智能体流量会大量复用长前缀）下的完整“吞吐量 vs. 单用户速度”曲线，并从中读取满足我们 TTFT 与 ITL SLO 时的有效吞吐量（Goodput）。接着，我会使用真实的租赁价格或采购持有成本（而非厂商标价 TCO）将其折算为每百万 Token 的成本。不同口径下的差异可能极其惊人：2026 年某分析机构基准测试中，同一组 Rubin 对比 GB300 的结果，仅因工作点以及自建/租赁模式的不同，差距就从 67 倍跨度到了 1.6 倍；而首个独立测试（Artificial Analysis 的 AA-AgentPerf）测得的每兆瓦峰值吞吐量差距更是只有 1.14 倍至 1.45 倍。此外，我还会核查长上下文下的显存上限（高 SRAM 占比的芯片设计可能会严重限制最大 Batch Size）、测试时是否开启了投机解码，以及该结果是出自 MLPerf 或 InferenceX 等独立评测套件，还是仅来自厂商自建的测试环境。

---

## 参考资料 <a id="references"></a>
- Pope et al. "Efficiently Scaling Transformer Inference" (2022)
- NVIDIA. "Transformer Engine Documentation" (2024)
- vLLM Blog. "Understanding LLM Inference Latency" (2023)
- SemiAnalysis. ["Vera Rubin NVL72: agentic inference"](https://newsletter.semianalysis.com/p/vera-rubin-nvl72-agentic-inference) (2026)
- Artificial Analysis. ["Vera Rubin NVL72 on AA-AgentPerf"](https://artificialanalysis.ai/articles/vera-rubin-nvl72-agentperf) (2026)
- MLCommons. [MLPerf Inference v6.1 results](https://mlcommons.org/2026/09/mlperf-inference-v6-1-results/) (2026)

---

*下一篇：[KV Cache 与上下文缓存](02-kv-cache-and-context-caching.md)*
