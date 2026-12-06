# LoRA、QLoRA 与 PEFT

参数高效微调（Parameter-Efficient Fine-Tuning，PEFT）是适配 LLM 的行业标准。本章涵盖 LoRA 及其他 PEFT 方法的核心原理与进阶变体。

## 目录

- [PEFT 革命](#the-peft-revolution)
- [LoRA 核心原理](#lora-mechanics)
- [QLoRA：4-bit 微调](#qlora-4-bit-fine-tuning)
- [进阶变体（DoRA、VeRA、RS-LoRA）](#advanced-variants)
- [多 LoRA 服务（适配器）](#multi-lora-serving-adapters)
- [面试高频问题](#interview-questions)
- [参考文献](#references)

---

## PEFT 革命 <a id="the-peft-revolution"></a>

前沿规模开源模型（如 405B 稠密参数的 Llama 3.1、总参数量约 1.6T 的 DeepSeek V4 Pro、总参数量 2.8T / 激活参数量 104B 的 Kimi K3）的全量微调（Full Fine-Tuning）对大多数企业而言遥不可及，而闭源前沿模型更是完全不支持客户进行全量微调。PEFT 能够实现：
1. **显存效率**：借助 QLoRA，在单张 80 GB GPU 上即可训练 70B 模型。
2. **训练速度**：仅更新不到 1% 的权重，训练速度提升 2 倍。
3. **模块化**：无需重新加载权重，即可在共享的基础模型（Base Model）上热切换不同“技能”（适配器，Adapter）。

---

## LoRA 核心原理 <a id="lora-mechanics"></a>

LoRA（低秩适配，Low-Rank Adaptation）将可训练的秩分解矩阵注入到 Transformer 层中。

```python
# 权重矩阵 W 的 LoRA 公式：
h = Wx + (BA)x * (alpha/r)
```
- **W**：预训练权重（冻结，Gradient = None）
- **A、B**：LoRA 适配器（可训练）
- **r**：秩（例如 8、16、64）
- **alpha**：缩放因子（通常为 `2 * rank`）

### 关键细节：目标模块（Target Modules）
过去，我们通常只针对 Query 和 Value 投影层（`q_proj`、`v_proj`）进行微调。
**现代标准做法**：针对**所有**线性层（`q, k, v, o, gate, up, down`）施加 LoRA，即便在较低秩下也能获得最佳稳定性与性能。

---

## QLoRA：4-bit 微调 <a id="qlora-4-bit-fine-tuning"></a>

QLoRA 将基础模型量化至 4-bit（NF4），同时保持 16-bit 梯度计算，从而将显存效率推向极致。

| 优化技术 | 实现方法 | 核心收益 |
|---|---|---|
| **NF4 量化** | Normalized Float 4（归一化 4 位浮点） | 比标准 Int4 具有更高的信息密度 |
| **双重量化（Double Quant）** | 对量化常数本身再进行一次量化 | 每个参数约节省 0.37 bit（在 65B 模型上约节省 3 GB 显存） |
| **分页优化器（Paged Optimizers）** | NVIDIA 统一内存（Unified Memory） | 在显存峰值期间将优化器状态换出至 CPU 内存，避免 OOM |

---

## 进阶变体 <a id="advanced-variants"></a>

### 1. DoRA（权重分解低秩适配，Weight-Decomposed Low-Rank Adaptation）
DoRA 将权重更新分解为**幅度（Magnitude）**和**方向（Direction）**两部分。
- **实测效果**：论文报告在 LLaMA、LLaVA 和 VL-BART 任务上，相同秩下 DoRA 相比 LoRA 取得了一致的性能提升，以很小的额外训练开销缩小了与全量微调之间的部分差距。
- **优势原因**：它使模型能够独立调节“改变多少”（幅度）与“往哪个方向改变”（方向）。

### 2. VeRA（基于向量的随机矩阵适配，Vector-based Random Matrix Adaptation）
与训练低秩矩阵 `A` 和 `B` 不同，VeRA 在各层之间共享一对冻结的随机矩阵，仅训练每层极小的缩放向量。
- **参数效率**：每层仅训练两个小向量，因此 VeRA 所需的可训练参数量仅为 LoRA 的**极小一部分**；具体比例取决于所对比的 LoRA 秩大小（秩越高，差距越大）。
- **适用场景**：超大规模多 LoRA 服务（Multi-LoRA Serving）。

### 3. RS-LoRA（秩稳定 LoRA，Rank-Stabilized LoRA）
采用 `alpha / sqrt(r)` 作为缩放因子。
- **核心收益**：允许将秩提高到 256+ 而不会导致模型训练不稳定或需要调低学习率。

---

## 多 LoRA 服务（适配器） <a id="multi-lora-serving-adapters"></a>

如今的生产系统通常只部署一个基础模型（例如 Llama 3.3 70B 或 Qwen3.8-27B），并在同一个批次（Batch）中动态切换不同的适配器。

```python
# vLLM / SGLang 多 LoRA 模式：
# 请求 1 -> 基础模型 + Finance_Adapter
# 请求 2 -> 基础模型 + Legal_Adapter
# 请求 3 -> 基础模型 + Medical_Adapter
```
**核心技术**：批处理 LoRA 内核（如 Punica 的 SGMV）允许单个解码（Decode）步对同一批次中的不同样本行应用不同的适配器；而 S-LoRA 的**统一分页（Unified Paging）**将适配器权重和 `KV Cache` 纳入同一个分页内存池统一管理，并将空闲适配器存放在主机内存中。S-LoRA 论文（2023 年）报告称其可同时服务数千个适配器，吞吐量最高达到 HuggingFace PEFT 的 30 倍，以及当时 vLLM 的 4 倍。在 vLLM 中，`--enable-lora`、`--max-loras`（单批次常驻适配器数量）和 `--max-lora-rank` 是关键容量控制参数；由于开销会随秩以及单批次内不同适配器数量的增加而增长，因此务必针对自身业务混合负载进行基准测试（Benchmark）。

**上线前务必检查特性交互兼容性。** LoRA 的工程支持往往滞后于其他推理服务特性：例如，vLLM 的自适应投机验证（Adaptive Speculative Verification）在 2026 年 8 月发布时并不支持 LoRA。如果某个租户的适配器静默禁用了投机解码（Speculative Decoding）或高速内核路径，该租户的延迟表现就会与基础模型截然不同。

---

## 面试高频问题 <a id="interview-questions"></a>

### 问：为什么 LoRA 的 alpha 参数通常设为秩（rank）的 2 倍？

**参考高分回答：**
LoRA 的权重更新会乘以缩放系数 `alpha/r`，其中矩阵 `B` 采用全零初始化、`A` 采用随机初始化，因此训练起点完全等价于基础模型。原始 LoRA 论文将 `alpha` 固定（通常等于首次尝试的秩），这样当秩增大时 `alpha/r` 会随之缩小，从而大致归一化更新幅度，使你在调整 `r` 时无需重新调优学习率。`alpha = 2r` 只是社区经验法则而非铁律：它将缩放系数锁定为 2，带来更强的更新幅度，在常见秩（8 到 64）下往往收敛更快。但在高秩场景下存在隐患：rsLoRA 的研究表明，当 `r` 增大时 `alpha/r` 会过度压缩更新幅度，而 `alpha/sqrt(r)` 才是稳定的缩放方式，这也是高秩训练（256+）使用 rsLoRA 的原因。在面试中要抓住的核心点是：`alpha` 与学习率是相互耦合的；选定其中一种缩放约定后，相应调优另一方即可。

### 问：什么是 DoRA，什么场景下会选择它而不是标准 LoRA？

**参考高分回答：**
DoRA（权重分解低秩适配）是 2024 年提出的技术，其思路类似于权重归一化（Weight Normalization）：将预训练权重拆分为幅度（Magnitude）和方向（Direction）两个分量，仅对方向分量应用 LoRA，同时直接训练幅度向量。标准 LoRA 将二者耦合在一起，因此难以在“小幅改变方向的同时大幅改变幅度”（或相反）——而这恰恰是全量微调中常见的更新模式。论文报告在相同秩下，DoRA 仅需适度增加训练算力即可相对 LoRA 取得稳定提升，且幅度向量在推理阶段可以合并回原权重，因此推理服务成本保持不变。在实际工程中，我会把它视为高价值领域适配任务中针对 LoRA 的低成本 A/B 对比选项，而不是无脑使用的默认方案。

---

## 参考文献 <a id="references"></a>
- Hu et al. "LoRA: Low-Rank Adaptation of Large Language Models" (2021)
- Liu et al. "DoRA: Weight-Decomposed Low-Rank Adaptation" (2024)
- Dettmers et al. "QLoRA: Efficient Finetuning of Quantized LLMs" (2023)
- Kopiczko et al. "VeRA: Vector-based Random Matrix Adaptation" (2024)
- Sheng et al. "S-LoRA: Serving Thousands of Concurrent LoRA Adapters" (2023)
- Kalajdzievski. "A Rank Stabilization Scaling Factor for Fine-Tuning with LoRA" (rsLoRA, 2023)

---

*下一章：[RLHF 与 DPO](04-rlhf-and-dpo.md)*
