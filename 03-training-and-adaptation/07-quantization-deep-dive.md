# 量化深度解析

量化（Quantization）是指降低模型权重精度（例如从 16 位降至 4 位）以节省显存并提升推理速度的过程。它是将大模型部署到消费级和单 GPU 硬件上的核心手段；到了 2026 年，它也成为数据中心推理服务的默认方案，其中以 FP4 权重搭配 FP8 KV Cache 作为主流配置。

## 目录

- [精度与性能的权衡](#the-precision-performance-tradeoff)
- [量化方法（NF4、AWQ、FP8、FP4）](#quantization-methods)
- [文件与推理服务格式](#file-and-serving-formats)
- [KV Cache 量化（显存节省利器）](#kv-cache-quantization-the-vram-saver)
- [量化感知训练](#quantization-aware-training-qat)
- [面试题](#interview-questions)
- [参考资料](#references)

---

## 精度与性能的权衡 <a id="the-precision-performance-tradeoff"></a>

传统模型使用 **BF16**（16 位）。量化旨在将其降低至 **8 位（FP8）**、**4 位（Int4、NF4、NVFP4、MXFP4）**，甚至是 **约 1.6 位的三值化（Ternary）**（BitNet b1.58 及其衍生架构）。

| 精度 | 位数 | 权重大小（8B 模型） | 质量损失 | 硬件支持 |
|------|------|---------------------|----------|----------|
| **BF16** | 16 | 16 GB | 0%（基线） | 所有现代硬件 |
| **FP8** | 8 | 8 GB | < 1% | H100 / H200 / B200 / RTX 4090 及更新型号；AMD MI300 及更新型号 |
| **4 位整数（NF4、AWQ、GPTQ）** | 4 | 4.5-5 GB | 1-2% | 所有现代硬件 |
| **4 位浮点（NVFP4 / MXFP4）** | 4 | ~4.5 GB | 在良好校准与 Kernel 支持下损失很小 | NVFP4：Blackwell、Rubin。MXFP4：AMD MI350/MI455X 与 Blackwell |
| **2 位（朴素 PTQ）** | 2 | 2.5 GB | 10-15% | 研究 / 专用场景 |
| **三值化（针对性训练或适配）** | ~1.6-1.7 | ~1.7 GB | 厂商宣称部分 27B 级模型接近 FP16 水平 | 仅限自定义 Kernel |

2 位与三值化这两行说明了为何仅凭“位数”无法预测模型质量：朴素的训练后量化（Post-training Quantization，PTQ）直接压到 2 位会摧毁推理能力，而针对三值权重专门适配的模型则能保持水准。PrismML 的 Ternary Bonsai 2 27B（2026 年 9 月发布，Apache 2.0 协议，基于 Qwen3.8-27B 衍生）在 5.95 GB 的文件大小下平均每权重仅占 1.72 位，在 14 项思考模式（thinking-mode）基准测试中报告取得了 FP16 质量 98.2% 的成绩（厂商公布数据）。它需要 PrismML 修改版的 llama.cpp 和 MLX 分支才能运行；原生 llama.cpp 无法加载该模型，这也是非常规量化格式通常需要付出的代价。

---

## 量化方法 <a id="quantization-methods"></a>

### 1. NF4（NormalFloat4）
微调（QLoRA）的黄金标准。它假设权重服从正态分布，并将其映射到一组包含 16 个取值的数据集中。

### 2. AWQ（激活感知权重量化，Activation-aware Weight Quantization）
AWQ 观察到约 **1% 的权重属于“显著权重（Salient Weights）”**（它们会与较大的激活值相乘），并主导了量化误差。将这些权重保留在更高精度虽能解决该问题，但需要硬件并不友好的混合精度计算；因此 AWQ 转而**在量化前放大显著输入通道的尺度**（并将逆缩放因子折叠进前一层算子中），从而在所有权重最终仍以 4 位存储的同时保护了这些显著权重。
- **优点**：在许多场景下同位宽精度优于 GPTQ，且无需反向传播，仅需少量校准集即可。

### 3. FP8
通过 NVIDIA 的 Transformer Engine 在 Hopper 及更新架构上原生支持（同样也支持 AMD MI300 系列硬件）。
- **胜出原因**：它提供了与 Int8 相当的速度，同时具备大得多的动态范围，使其在训练和推理阶段都很稳定。E4M3 用于权重和激活值，而 E5M2 用于对动态范围要求更高的部分（梯度）。

### 4. FP4：NVFP4 与 MXFP4
2026 年最受瞩目的推理服务精度。两者均属于带有分块缩放（Block Scaling）的 4 位浮点数（E2M1），差异在于块大小与缩放因子格式：

| 格式 | 块大小 | 缩放因子（Scale） | 支持平台 |
|------|--------|-------------------|----------|
| **NVFP4** | 16 个值 | 每块一个 FP8（E4M3）缩放因子，外加每张量一个 FP32 缩放因子 | NVIDIA Blackwell、Rubin |
| **MXFP4**（OCP Microscaling） | 32 个值 | 每块一个 2 的幂次缩放因子（E8M0） | AMD MI350 与 MI455X、NVIDIA Blackwell |

主流化证据：NVIDIA 对一台 Vera Rubin NVL72 机柜给出的推理算力标称为 3,600 PFLOPS NVFP4（稀疏算力指标；稠密训练算力标称为 2,520 PFLOPS）；MLPerf Inference v6.1（2026 年 9 月）中的提交方案已从 FP8 转向 FP4，包括采用 NVFP4 权重搭配 FP8 KV Cache；DeepSeek-V4 的 MoE 专家权重采用 FP4 发布，其余绝大多数参数采用 FP8。模型权重检查点（Checkpoint）的跨厂商可移植性也在不断增强：SGLang v0.5.18 在 AMD 硬件上加载时可将 NVFP4 检查点重量化为 MXFP4，据报告在五个大型 MoE 模型上实现了 97.5% 至 100.2% 的 GSM8K 精度恢复率。

**Kernel 方面的注意事项。** 更低的精度只有在算子（Kernel）路径足够优秀时才能胜出。NVIDIA 自家的 Nemotron 3.5 Lightning 在 B200/GB200 上的 Dynamo 方案实测显示，使用 Marlin Kernel 时 BF16 比 NVFP4 **快 80%**，即使换用 CuTeDSL Kernel，BF16 仍比 NVFP4 快 12%。vLLM v0.30.0 将 SM100/103 架构上默认的 NVFP4 W4A16 路径从 Marlin 切换为 FlashInfer CuTeDSL，因此同一个检查点在不同推理引擎版本下的速度表现也可能发生变化。在迁移之前，务必针对具体的模型、引擎版本和 Kernel 后端进行基准测试。

---

## 文件与推理服务格式 <a id="file-and-serving-formats"></a>

### GGUF（llama.cpp）
- **部署方式**：CPU + GPU 混合卸载（Offloading）；llama.cpp、Ollama 和 LM Studio 使用的本地格式。
- **优点**：跨平台（Mac、Linux、Windows），单文件封装，可移植性极高。
- **缺点**：在高并发场景下比 GPU 原生推理服务格式更慢。

### EXL2 / EXL3（ExLlama）
- **部署方式**：仅限 GPU（NVIDIA），单用户本地推理。
- **优点**：在消费级 NVIDIA GPU 上速度极快，且支持灵活的每权重位数（Bits Per Weight）；ExLlamaV3 的 EXL3 格式是 QTIP 的精简变体。
- **缺点**：仅支持 NVIDIA，且不是面向多租户推理服务的格式。

### 数据中心推理服务格式
- **AWQ / GPTQ** int4 检查点，在 vLLM、SGLang 和 TensorRT-LLM 中配合 Marlin 系列 Kernel 提供服务。
- **FP8、NVFP4、MXFP4** 检查点，通常由 NVIDIA Model Optimizer 或 llm-compressor 等工具生成，并常由模型厂商官方直接发布（例如 IBM 的 Granite 4.2 同时发布了 FP8、MXFP4、NVFP4、GGUF 和 MLX 版本）。
- **bitsandbytes（NF4）** 首先是一种面向训练期的格式：vLLM 在 v0.28.0（2026 年 8 月）中将 bitsandbytes 移至树外插件（Out-of-tree Plugin）。上线生产环境前，应当合并 QLoRA 适配器并重量化为专用的推理服务格式。

---

## KV Cache 量化（显存节省利器） <a id="kv-cache-quantization-the-vram-saver"></a>

在长上下文推理服务中，**KV Cache** 消耗的显存往往超过模型权重本身。以 Llama 3.1 8B（32 层、8 个 KV 头、头维度 128）为例：

- **BF16 KV Cache**：每 Token 占用 128 KiB，因此 128K Token 约占 16 GB（与 BF16 权重相当），1M Token 约占 128 GB。
- **FP8 KV Cache**：减半（每 Token 64 KiB）；**4 位 KV**：减至四分之一。

**细节说明**：推理服务引擎（vLLM、SGLang、TensorRT-LLM）会在写入时对 KV 进行量化，因此 FP8 KV 能以很小的质量代价使单张 GPU 上的长上下文并发请求数大约翻倍，这也是为什么 FP4 权重加 FP8 KV 成为默认组合。2026 年更大的杠杆来自架构而非数据类型：DeepSeek V4.1-Flash 采用 FP4 主 KV 搭配压缩稀疏注意力（Compressed Sparse Attention），全局 KV 每 Token 仅约 890 字节，而 BF16 的 Llama-3.1-70B 每 Token 则高达 320 KiB。参见 [KV Cache 与上下文缓存](../04-inference-optimization/02-kv-cache-and-context-caching.md)。

---

## 量化感知训练（QAT） <a id="quantization-aware-training-qat"></a>

与在模型训练*之后*再进行量化（训练后量化，Post-training Quantization）不同，QAT 会在训练过程*之中*模拟量化操作。
- **效果**：模型学会自行补偿量化带来的精度损失。
- **现状**：对于以 4 位为目标的小模型和端侧模型，QAT 已成为默认做法。Google 发布了 Gemma 的 QAT int4 版本（包括 Gemma 4 12B），Apple 也表示其第三代基础模型使用了量化感知训练。以全精度模型作为教师模型的量化感知蒸馏（Quantization-aware Distillation）采用了相同的思路，但提供了更强的监督信号（参见 [知识蒸馏](05-knowledge-distillation.md#quantization-aware-distillation)）。

---

## 面试题 <a id="interview-questions"></a>

### 问：为什么我们在 QLoRA 中使用 NF4 而不是标准的 Float4？

**高分回答：**
标准的 Float4 具有固定的数值网格，无法很好地匹配 LLM 权重的实际分布——后者通常服从以零为中心的正态分布。NF4（NormalFloat4）是一种经过数学优化的数据类型，它使每个量化分桶（Bin）包含来自正态分布的等量数值。这避免了权重的“聚簇（Clustering）”现象，确保模型尽可能多地保留信息（熵），从而带来显著高于标准 4 位整数的精度。

### 问：AWQ 与 GPTQ 有什么区别？

**高分回答：**
GPTQ 逐层进行量化，并利用来自校准集的近似二阶（Hessian）信息来更新剩余权重，以保证每一层的输出误差维持在较小水平。而 AWQ 是激活感知的：它利用校准激活值找出大约 1% 的显著输入通道，随后在量化前将这些通道按比例放大，从而缩小它们的相对舍入误差，并将逆缩放因子折叠回前序算子中。所有权重最终仍以 4 位存储，从而保持 Kernel 的简洁性；一个常见误区是认为 AWQ 会把显著权重以更高精度单独存储。AWQ 不需要反向传播或权重重构，由于对校准集过拟合较少，跨领域泛化能力很好，且在 4 位及更低位宽下表现往往优于 GPTQ。

### 问：团队希望将推理服务从 FP8 迁移到 NVFP4 以降低成本。你需要检查哪些方面？

**高分回答：**
检查四个方面。第一，硬件支持：NVFP4 需要 Blackwell 或 Rubin 的 Tensor Core；在 AMD 上对应的是 MXFP4，部分推理引擎支持在加载时将 NVFP4 检查点重量化为 MXFP4，因此需要验证这条路径下的质量恢复情况。第二，Kernel 性能：更低精度并不自动意味着更快。NVIDIA 自家的 Dynamo 方案实测显示，在 Marlin Kernel 上 BF16 比 NVFP4 快 80%，在 CuTeDSL 上仍快 12%，因此我会在我们真实的批大小（Batch Size）和上下文长度下，针对具体的模型、引擎版本和 Kernel 后端做基准测试，并观察吞吐量与交互延迟（Interactivity）的权衡曲线，而不是只看单一指标。第三，质量评估：运行我们的业务任务 Eval，而不只是看困惑度（Perplexity），重点关注长上下文和推理类任务，并优先选用厂商官方发布或经过 QAT 的检查点，而非自行做 PTQ。第四，KV Cache：权重体积缩小了 2 倍，但在长上下文场景下 KV Cache 可能主导显存占用，因此需要将 FP4 权重与 FP8 KV Cache 搭配使用，并重新测算单卡能容纳的并发序列数。最终决策依据是在满足我们 SLO 前提下实测的每百万 Token 成本，而非位数本身。

---

## 参考资料 <a id="references"></a>
- Dettmers et al. "QLoRA: Efficient Finetuning of Quantized LLMs" (2023)
- Frantar et al. "GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers" (2022)
- Lin et al. "AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration" (2023)
- Ma et al. "The Era of 1-bit LLMs: All Large Language Models are in 1.58 Bits" (BitNet b1.58, 2024)
- Open Compute Project. "OCP Microscaling Formats (MX) Specification" (2023)
- NVIDIA. [Vera Rubin NVL72](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/)

---

*下一节：[训练推理模型：RLVR 与 GRPO](08-rlvr-and-reasoning-models.md)*
