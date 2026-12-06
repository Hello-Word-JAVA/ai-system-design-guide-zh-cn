# 预训练基础

预训练（Pretraining）是构建 LLM 过程中计算开销最大的阶段，模型在此阶段从海量数据集中学习通用知识与语言模式。

## 目录

- [预训练目标](#the-pretraining-objective)
- [数据课程与质量](#data-curriculum-and-quality)
- [缩放定律（推理最优）](#scaling-laws-training-vs-inference-optimal)
- [算力需求](#computational-requirements)
- [训练稳定性](#training-stability)
- [面试问题](#interview-questions)
- [参考文献](#references)

---

## 预训练目标 <a id="the-pretraining-objective"></a>

大多数现代 LLM 均采用**仅解码器（Decoder-only）**架构，并使用**因果语言建模（Causal Language Modeling, CLM）**：

```python
# 目标：最小化交叉熵损失
Loss = -sum(log P(token_i | token_1, ..., token_{i-1}))
```

模型根据给定的上下文预测下一个 Token。这一简单的目标在规模化后能够涌现出推理能力。许多当前模型还会加入一个辅助的**多 Token 预测（Multi-Token Prediction, MTP）**目标（由 DeepSeek-V3 推广普及），这既能增强训练信号，又能留下草稿头（Draft Heads），供推理服务引擎复用于[投机解码（Speculative Decoding）](../04-inference-optimization/03-speculative-decoding.md)。

---

## 数据课程与质量 <a id="data-curriculum-and-quality"></a>

行业重心已从“更多数据”转向“更优课程（Better Curriculum）”。

### 前沿模型的 Token 预算
公开模型披露的预训练预算目前大约在 15T 到 45T Token 之间：Llama 3 使用了约 15T，DeepSeek-V3 为 14.8T，Qwen3 约为 36T，Meta 表示 Llama 4 的混合数据超过 30T，而 Thinking Machines Lab 的 Inkling（2026 年 7 月）则在 45T 多模态 Token 上进行了预训练（厂商报告数据）。闭源实验室（OpenAI、Anthropic、Google）不公布 Token 数量，因此对 GPT、Claude 或 Gemini 的任何具体数字都应视为猜测。在这一规模下，**去重（Deduplication）**与**质量过滤（Quality Filtering）**是核心的差异化因素。

### 数据配比标准
| 组成部分 | 占比 | 用途 |
|-----------|------------|---------|
| 网页（CommonCrawl） | 50-60% | 通用知识、多样化文风 |
| 代码（GitHub、StackOverflow）| 15-20% | **对逻辑与推理至关重要** |
| 书籍（Project Gutenberg） | 10% | 叙事连贯性、长上下文 |
| 学术文献（ArXiv、PubMed） | 10% | 专业技术知识 |
| 合成数据（模型生成） | 5-10% | 数学、逻辑及特定指令路径 |

上述比例只是典型的通用配比，并非金科玉律。专注于推理的小模型在合成数据上走得更远：Microsoft 的 Phi-4 报告将 40% 的预训练 Token 分配给了合成数据（参见[合成数据生成](06-synthetic-data-generation.md)）。

**细节要点：“代码效应（Code Effect）”：**
研究表明，在预训练数据配比中提高代码占比，可以通过培养结构化思维来提升模型在**非编程**推理任务（如数学、逻辑谜题）上的表现。

**数据溯源（Provenance）如今已成为一项设计硬性要求。** 法院正在将“在某作品上训练是否合法”与“该作品是如何获取的”区分开来（Bartz 诉 Anthropic 案裁定训练本身合法，但通过盗版渠道获取数据不合法，该案最终以 15 亿美元（$1.5B）和解）。因此，必须按语料库保留获取记录，而不仅仅记录一个许可协议字段。

---

## 缩放定律：训练最优 vs. 推理最优 <a id="scaling-laws-training-vs-inference-optimal"></a>

### Chinchilla 范式（2022-2024）
`数据 Token 数 (D) ≈ 20 * 参数量 (N)`
对于一个 70B 模型，这意味大约需要 1.4T Token。

### 推理最优（Inference-Optimal）范式
现代模型（Llama 3、Llama 4、Qwen3）相对于 Chinchilla 定律而言都是**严重过训练（Heavily Overtrained）**的。
- **原因？**：训练成本只需支付一次，而推理成本则要支付数十亿次。
- **结果**：小模型（8B）如今也在 15T+ Token 上进行训练，使其能力媲美旧版 70B 模型，但部署服务成本却低得多。

| 策略 | Token/参数比率 | 最适用场景 |
|----------|-------------------|----------|
| Chinchilla | 20:1 | 学术研究 / 概念验证 |
| **推理最优（Inference-Optimal）** | **200:1 至 2,000:1+**| 生产环境部署（Llama 3 8B 在约 15T Token 上训练，比率约为 1,900:1） |

---

## 算力需求 <a id="computational-requirements"></a>

标准的经验估算公式为：**训练 FLOPs ≈ 6 × N × D**，其中 N 为每个 Token 激活的参数量，D 为训练 Token 总数（前向传播占 2ND，反向传播占 4ND）。

| 模型 | N（每 Token） | D | ≈ FLOPs | 报告算力消耗 |
|-------|---------------|---|---------|------------------|
| Llama 3.1 405B（稠密模型） | 405B | 15.6T | 3.8 × 10^25 | 3084 万 H100 GPU 小时（Meta 模型卡） |
| DeepSeek-V3（MoE，总参数 671B） | 37B 激活参数 | 14.8T | ~3.3 × 10^24 | 278.8 万 H800 GPU 小时（DeepSeek 报告） |

面试官常考察的两个经验教训：
- **对于 MoE 模型，应使用激活参数量**，而非总参数量。如果按 DeepSeek-V3 的 671B 总参数计算，会将其算力高估约 18 倍。它每个 Token 仅使用 37B 激活参数，相比之下 Llama 3.1 405B 是 405B 稠密参数，因此在相近的 Token 数量下，其训练 FLOPs 大约只有后者的十分之一。
- **GPU 小时 = FLOPs / (峰值 FLOPs × MFU)**。对于调优良好的大型稠密模型 BF16 训练而言，35-45% 的模型 FLOPs 利用率（Model FLOPs Utilization, MFU）是常见水平；Meta 报告 Llama 4 Behemoth 在 3.2 万张 GPU 上进行 FP8 训练时，单卡达到了 390 TFLOPs。远在 FLOPs 耗尽之前，真正迫使采用 ZeRO/FSDP 分片和流水线并行（Pipeline Parallelism）的，是训练所需的显存开销（分片前混合精度下的权重、梯度与优化器状态合计约占每参数 16 字节）。

---

## 训练稳定性 <a id="training-stability"></a>

在“超大规模”（10 万+ GPU）下进行训练会面临严峻的稳定性问题。

### 1. 损失尖峰（Loss Spikes）
损失值突然飙升，可能会毁掉整轮训练。
- **常规修复**：**定期检查点保存（Periodic Checkpointing）**与**自动回滚（Automatic Rollbacks）**。
- **架构修复**：**残差缩放（Residual Scaling）**（将权重初始化为使残差分支起始输出接近于零）。

### 2. 数值精度：BF16、FP8 与 FP4
- **BF16**：目前仍是大多数团队稳妥的默认选择。
- **FP8 混合精度（Mixed Precision）**：自 DeepSeek-V3 在 671B 规模上验证其可行性以来，已成为前沿规模训练的标准配置（细粒度分块缩放、高精度累加，敏感算子保留在 BF16/FP32）；Meta 也使用 FP8 训练了 Llama 4。FP8 在 H100/B200 上将 Tensor Core 峰值吞吐量翻倍，但由于并非所有算子都能以 FP8 运行，端到端的加速收益会相对小一些。
- **FP4（NVFP4 / MXFP4）**：正在兴起的前沿方向。NVIDIA 使用随机 Hadamard 变换和随机舍入（Stochastic Rounding），在 NVFP4 下对一个 12B 模型训练了 10T Token，取得了与 FP8 基线相当的结果（arXiv:2509.25149）。NVIDIA 标称一台 Vera Rubin NVL72 机柜的 NVFP4 训练算力可达 2,520 PFLOPS，而《The Register》报道称 Meta 的 MTIA 400 作为一款面向训练的芯片，标称 MXFP4 算力为 12 PFLOPS。预计 FP4 预训练配方将在 2027 年逐步普及；但应将其视为一个涉及训练配方与底层内核的工程课题，而非白捡的 2 倍加速。

---

## 面试问题 <a id="interview-questions"></a>

### 问：既然 Chinchilla 定律认为 160B Token 对 8B 模型是最优的，为什么还要用 15T Token 来训练它？

**高分回答：**
Chinchilla 最优性关注的是如何在固定的**训练**算力预算下实现最佳利用。然而在生产环境中，我们更关心由推理成本主导的**总拥有成本（Total Cost of Ownership, TCO）**。通过对小模型进行过训练，我们将更多的智能“压缩烘焙”进了更少的参数中。这使得模型在部署服务时效率大幅提升（更高的 TPS、更低的显存占用 VRAM），同时质量又能媲美按 Chinchilla 点位训练的更大规模模型。不过收益是边际递减的（每额外增加一万亿 Token 带来的提升越来越小），因此何时停止训练是一个成本决策，而非物理定律。

### 问：LLM 预训练中的“课程（Curriculum）”是什么？

**高分回答：**
课程指的是数据的排列顺序与配比组合。一种常见的现代模式如下：
1. **通用知识阶段：** 占 80% 的 Token（网页、书籍）。
2. **推理强化阶段：** 占 15% 的 Token（代码、数学、逻辑）。
3. **高质量“冷却（Cooling）”阶段：** 最后 1-5% 的 Token 采用极高质量的人工精选数据或教科书级数据。这一“冷却”阶段有助于模型在开始任何微调之前减少输出抖动，并更好地遵循指令。

各大实验室越来越多地在 RL 之前，将第 3 阶段拉长并提高推理数据密度，作为一个专门的**中期训练（Mid-Training）**阶段，因为它能抬高基础能力下限，随后再由 RL 进一步打磨锐化（参见 [RLVR 与推理模型](08-rlvr-and-reasoning-models.md)）。

### 问：估算在 15T Token 上预训练一个 70B 稠密模型所需的算力。

**高分回答：**
6 × 70e9 × 15e12 ≈ 6.3 × 10^24 FLOPs。单张 H100 的稠密 BF16 峰值算力约为 1 PFLOPS；在 40% MFU 下，有效算力约为 4 × 10^14 FLOPs/秒，因此大约需要 1.6 × 10^10 GPU 秒，即约 440 万 GPU 小时。在 1.6 万张 GPU 的集群上，这大约需要 11-12 天的纯计算时间，这还不包括重启、Eval 和失败运行——这些通常会额外增加 20-50% 的时间。作为交叉验证，Meta 报告 Llama 3.1 70B 消耗了 700 万 H100 GPU 小时。如果该模型是具有相同激活参数量的 MoE，其 FLOPs 会相同，但显存与通信（专家并行 Expert Parallelism、all-to-all 通信）将成为工程上的主导瓶颈。

---

## 参考文献 <a id="references"></a>
- Kaplan 等，《Scaling Laws for Neural Language Models》（2020）
- Hoffmann 等，《Training Compute-Optimal Large Language Models》（Chinchilla，2022）
- Meta AI，《The Llama 3 Herd of Models》（2024）与《The Llama 4 herd》（博客，2025）
- DeepSeek-AI，《DeepSeek-V3 Technical Report》，arXiv:2412.19437（2024）
- NVIDIA，《Pretraining Large Language Models with NVFP4》，arXiv:2509.25149（2025）

---

*下一篇：[微调策略](02-fine-tuning-strategies.md)*
